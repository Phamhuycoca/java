# Bài 11: Container Security ⭐

> Giai đoạn 3: Docker · Cấp độ: 🔴 Nâng cao · [← Bài trước](10-logging-monitoring-debug.md) · [Roadmap](ROADMAP.md) · [Bài sau →](12-docker-java-spring.md)

> **Project xuyên suốt – bookstore-api:** đội security yêu cầu trước khi lên production, image `bookstore-api` phải: chạy non-root, filesystem read-only, không có lỗ hổng CRITICAL, có SBOM và được ký. Bài này đi qua từng yêu cầu — **defense in depth**: nhiều lớp bảo vệ, lớp này hở thì lớp khác chặn.

## 🎯 Mục tiêu

- Hiểu mô hình mối đe doạ của container: container **không phải** ranh giới bảo mật tuyệt đối như VM.
- Hardening runtime: **non-root**, `--read-only`, **drop capabilities**, `no-new-privileges`, seccomp, AppArmor.
- Quét lỗ hổng với **Docker Scout** và **Trivy**, đưa vào quy trình.
- Tạo **SBOM**, **ký image** bằng cosign và verify.
- Biết **Rootless Docker** và vì sao `docker.sock` = quyền root trên host.

## 🧰 Chuẩn bị

- Docker Engine v25+ (Linux hoặc Docker Desktop), Buildx.
- Image `bookstore-api:1.4.2` từ các bài trước.
- Cài thêm: [Trivy](https://github.com/aquasecurity/trivy), [cosign](https://github.com/sigstore/cosign), (tuỳ chọn) [Syft](https://github.com/anchore/syft). Docker Scout CLI có sẵn trong Docker Desktop.

## 📚 Lý thuyết

**Mô hình mối đe doạ** — container dùng chung **kernel** với host. Lớp bảo vệ:

```
┌──────────────────────────── Host kernel ─────────────────────────────┐
│  namespaces (cô lập view)  cgroups (giới hạn tài nguyên)              │
│  capabilities (chia nhỏ quyền root)  seccomp (lọc syscall)            │
│  AppArmor/SELinux (MAC)  user namespace (root trong ≠ root ngoài)     │
│   ┌──────────── container ────────────┐                              │
│   │ USER non-root · read-only rootfs  │  ← image: ít package, vá CVE  │
│   │ app bookstore-api                 │  ← supply chain: SBOM, ký     │
│   └───────────────────────────────────┘                              │
└──────────────────────────────────────────────────────────────────────┘
```

Một lỗ hổng kernel hoặc một cấu hình sai (`--privileged`, mount `docker.sock`) là đủ để **container escape**. Mục tiêu: giảm khả năng bị khai thác và giảm thiệt hại khi bị khai thác.

### Chạy non-root, `--read-only`, drop capabilities

#### Non-root

Mặc định process trong container chạy với **UID 0**. Nếu không dùng user namespace, đó là cùng UID 0 với root của host — chỉ bị giới hạn bởi capabilities/seccomp/AppArmor.

```dockerfile
FROM eclipse-temurin:21-jre
RUN groupadd --system --gid 10001 spring \
 && useradd --system --uid 10001 --gid spring --no-create-home spring
WORKDIR /app
COPY --chown=spring:spring app/ ./
USER 10001:10001          # dùng UID số: Kubernetes runAsNonRoot kiểm tra được
ENTRYPOINT ["java", "-jar", "bookstore-api.jar"]
```

Ghi đè lúc chạy: `docker run --user 10001:10001 ...`. Kiểm tra: `docker exec bookstore-api id` → `uid=10001(spring) gid=10001(spring)`.

> Non-root không cho bind port < 1024 (trừ khi có `CAP_NET_BIND_SERVICE`). Spring Boot dùng 8080 nên không sao.

#### Read-only root filesystem

```bash
docker run -d --name bookstore-api \
  --read-only \
  --tmpfs /tmp:rw,noexec,nosuid,size=64m \
  bookstore-api:1.4.2
```

Kẻ tấn công không thể ghi webshell, sửa binary, cài tool. Spring Boot cần ghi vào `/tmp` (Tomcat work dir, multipart upload) → cấp `tmpfs`. Dữ liệu cần lưu → volume.

#### Linux capabilities

Root được chia thành ~40 **capabilities** (`CAP_NET_ADMIN`, `CAP_SYS_ADMIN`, `CAP_CHOWN`...). Docker mặc định cấp khoảng 14 cap (ví dụ `CHOWN`, `DAC_OVERRIDE`, `FOWNER`, `KILL`, `SETUID`, `SETGID`, `NET_BIND_SERVICE`, `NET_RAW`, `SYS_CHROOT`, `MKNOD`, `AUDIT_WRITE`, `SETPCAP`, `SETFCAP`, `FSETID`). Ứng dụng Java web **không cần cap nào**:

```bash
docker run --cap-drop ALL bookstore-api:1.4.2
# Nếu thực sự cần, thêm từng cái:
docker run --cap-drop ALL --cap-add NET_BIND_SERVICE nginx-custom
```

Xem cap của process: `docker exec bookstore-api grep Cap /proc/1/status` (giải mã bằng `capsh --decode=<hex>` trên host).

> **`--privileged`** cấp **mọi** capability, tắt seccomp/AppArmor, cho truy cập mọi device → gần như root trên host. Chỉ dùng cho trường hợp đặc biệt (Docker-in-Docker, một số agent hạ tầng), không bao giờ cho app.

### `no-new-privileges`, seccomp, AppArmor

#### `no-new-privileges`

Chặn process **tăng quyền** qua binary setuid/setgid (ví dụ `sudo`, `su`, `ping` cũ) hoặc file capabilities:

```bash
docker run --security-opt no-new-privileges:true bookstore-api:1.4.2
```

Có thể bật mặc định toàn daemon: `"no-new-privileges": true` trong `daemon.json`.

#### seccomp

**Lọc system call** mà container được gọi. Docker có **default seccomp profile** chặn ~40+ syscall nguy hiểm (`mount`, `reboot`, `kexec_load`, `ptrace` trên kernel cũ, `unshare` trong nhiều trường hợp...). Profile mặc định đã bật sẵn — đừng tắt:

```bash
docker info --format '{{.SecurityOptions}}'
# [name=apparmor name=seccomp,profile=builtin name=cgroupns]

docker run --security-opt seccomp=unconfined ...     # ❌ tắt seccomp, chỉ để debug
docker run --security-opt seccomp=./bookstore-seccomp.json ...  # profile tuỳ biến chặt hơn
```

#### AppArmor / SELinux

**Mandatory Access Control** — giới hạn file/network/capability theo profile, kể cả với root.
- Ubuntu/Debian: AppArmor, Docker tự áp profile `docker-default`. Tuỳ biến: `--security-opt apparmor=my-profile` (profile phải được nạp bằng `apparmor_parser` trước).
- RHEL/Fedora: SELinux; bật `"selinux-enabled": true` và dùng hậu tố `:z` / `:Z` khi bind mount.

#### Tổng hợp trong `compose.yaml`

```yaml
services:
  api:
    image: ghcr.io/myorg/bookstore-api:1.4.2
    user: "10001:10001"
    read_only: true
    tmpfs:
      - /tmp:size=64m,noexec,nosuid
    cap_drop:
      - ALL
    security_opt:
      - no-new-privileges:true
    deploy:
      resources:
        limits:
          memory: 768M
          pids: 300
    ports:
      - "127.0.0.1:8080:8080"   # chỉ bind localhost, đặt reverse proxy phía trước
```

| Biện pháp | Chặn được gì |
|----------|-------------|
| `USER` non-root | Ghi file hệ thống, nhiều hướng escape cần root |
| `read_only` | Ghi đè binary, tải tool, persistence |
| `cap_drop: ALL` | Raw socket (ARP spoofing qua `NET_RAW`), chown, mknod... |
| `no-new-privileges` | Leo thang qua setuid |
| seccomp/AppArmor | Syscall/hành vi nguy hiểm kể cả khi đã là root |
| `pids` limit | Fork bomb |
| Bind `127.0.0.1` | Lộ port ra Internet (Docker **bỏ qua** firewall `ufw` khi publish port!) |

> Lưu ý quan trọng: `-p 8080:8080` publish trên **mọi interface** và Docker tự thêm rule iptables, vượt qua `ufw`. Nhiều DB bị lộ ra Internet vì lý do này.

### Scan lỗ hổng: Docker Scout, Trivy

Image chứa hàng trăm package OS + thư viện Java; mỗi tuần có CVE mới. **Scan = so danh sách package với cơ sở dữ liệu lỗ hổng**.

#### Docker Scout

> Docker Scout tích hợp trong Docker Desktop (4.17+) và có CLI plugin `docker scout`. Một số tính năng (nhiều repository, policy) phụ thuộc gói Docker; lệnh và output có thể thay đổi theo phiên bản.

```bash
docker scout quickview bookstore-api:1.4.2
docker scout cves bookstore-api:1.4.2
docker scout cves --only-severity critical,high bookstore-api:1.4.2
docker scout recommendations bookstore-api:1.4.2     # gợi ý base image tốt hơn
docker scout compare bookstore-api:1.4.2 --to bookstore-api:1.4.1
```

Output mẫu (rút gọn):

```
    i New version 1.x available ...
  Target     │  bookstore-api:1.4.2   │    0C     2H     7M    18L
    digest   │  2b7e9c1d4f3a          │
  Base image │  eclipse-temurin:21-jre│    0C     1H     5M    18L
```

#### Trivy

Open-source (Aqua Security), chạy được offline, rất phổ biến trong CI. Quét được image, filesystem, repo, IaC, secret, license.

```bash
trivy image bookstore-api:1.4.2
trivy image --severity HIGH,CRITICAL --ignore-unfixed bookstore-api:1.4.2
trivy image --exit-code 1 --severity CRITICAL bookstore-api:1.4.2   # fail CI nếu có CRITICAL
trivy image --scanners secret bookstore-api:1.4.2                   # tìm secret lỡ đóng gói
trivy config .                                                      # quét Dockerfile/compose misconfig

# Chạy Trivy bằng container
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy:latest image bookstore-api:1.4.2
```

Output mẫu:

```
bookstore-api:1.4.2 (ubuntu 24.04)
Total: 2 (HIGH: 2, CRITICAL: 0)

Java (jar)
Total: 1 (HIGH: 1, CRITICAL: 0)
┌──────────────────────────────┬────────────────┬──────────┬────────┬───────────────────┬───────────────┐
│           Library            │ Vulnerability  │ Severity │ Status │ Installed Version │ Fixed Version │
├──────────────────────────────┼────────────────┼──────────┼────────┼───────────────────┼───────────────┤
│ org.example:some-lib         │ CVE-XXXX-YYYY  │ HIGH     │ fixed  │ 2.1.0             │ 2.1.3         │
└──────────────────────────────┴────────────────┴──────────┴────────┴───────────────────┴───────────────┘
```

| | Docker Scout | Trivy |
|--|-------------|-------|
| Giấy phép | Dịch vụ của Docker (free tier giới hạn) | Open-source Apache-2.0 |
| Tích hợp | Docker Desktop, Docker Hub, CLI | CLI, GitHub Action, K8s operator |
| Đặc biệt | Gợi ý base image, so sánh image, policy | Quét IaC, secret, license, SBOM |

**Xử lý kết quả:** cập nhật base image (rebuild định kỳ kể cả khi code không đổi), nâng version dependency (Spring Boot BOM), chuyển sang base nhỏ hơn (JRE → distroless), ghi nhận ngoại lệ có lý do (`.trivyignore` kèm ngày hết hạn).

### SBOM, ký image (cosign)

#### SBOM

**Software Bill of Materials**: danh sách mọi thành phần (package, version, license) trong image. Khi CVE mới (như Log4Shell) xuất hiện, bạn trả lời được ngay "service nào đang dùng log4j-core 2.14?" mà không cần scan lại.

Định dạng chuẩn: **SPDX**, **CycloneDX**.

```bash
# BuildKit sinh SBOM và provenance, gắn vào image dưới dạng attestation (cần push lên registry)
docker buildx build --sbom=true --provenance=mode=max \
  -t ghcr.io/myorg/bookstore-api:1.4.2 --push .

# Xem SBOM đã gắn
docker buildx imagetools inspect ghcr.io/myorg/bookstore-api:1.4.2 --format '{{ json .SBOM }}'

# Hoặc sinh file SBOM bằng tool
docker scout sbom --format spdx --output sbom.spdx.json bookstore-api:1.4.2
syft bookstore-api:1.4.2 -o cyclonedx-json > sbom.cdx.json
trivy image --format cyclonedx --output sbom.cdx.json bookstore-api:1.4.2

# Scan lại từ SBOM (nhanh, không cần image)
trivy sbom sbom.cdx.json
```

> Image store mặc định (classic) không giữ attestation khi `--load`; SBOM/provenance được lưu khi `--push` lên registry hoặc khi bật **containerd image store**.

#### Ký image với cosign (Sigstore)

**Tại sao?** Digest đảm bảo **toàn vẹn** nhưng không chứng minh **ai** tạo ra image. Chữ ký giúp môi trường deploy chỉ chấp nhận image do CI của bạn build.

Hai cách:

**1. Key-pair:**

```bash
cosign generate-key-pair                 # tạo cosign.key (mã hoá bằng password) + cosign.pub
cosign sign --key cosign.key ghcr.io/myorg/bookstore-api@sha256:<digest>
cosign verify --key cosign.pub ghcr.io/myorg/bookstore-api@sha256:<digest>
```

**2. Keyless (khuyến nghị trong CI):** dùng danh tính OIDC (GitHub Actions) — Fulcio cấp chứng chỉ ngắn hạn, chữ ký ghi vào transparency log Rekor:

```bash
cosign sign --yes ghcr.io/myorg/bookstore-api@sha256:<digest>      # trong GitHub Actions với permissions id-token: write

cosign verify ghcr.io/myorg/bookstore-api@sha256:<digest> \
  --certificate-identity-regexp '^https://github.com/myorg/bookstore-api/' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

Gắn SBOM làm attestation có chữ ký:

```bash
cosign attest --yes --type cyclonedx --predicate sbom.cdx.json ghcr.io/myorg/bookstore-api@sha256:<digest>
```

> Luôn **ký theo digest**, không ký theo tag (tag có thể bị trỏ sang image khác). Phía Kubernetes, policy engine như Kyverno hoặc Sigstore policy-controller sẽ chặn image chưa ký.

### Rootless Docker, bảo vệ `docker.sock`

#### `docker.sock` = root

`/var/run/docker.sock` là API của daemon chạy bằng root. Ai gọi được API này có thể:

```bash
docker run --rm -it -v /:/host alpine chroot /host sh    # → shell root trên HOST
```

Hệ quả:
- **Thêm user vào group `docker` = cho user đó quyền root.**
- **Mount `docker.sock` vào container** (Portainer, Traefik, CI runner, Watchtower) = container đó có quyền root trên host. Nếu bắt buộc: mount read-only **không** giúp gì (API vẫn ghi được); dùng **socket proxy** chỉ cho phép endpoint cần thiết (ví dụ chỉ GET `/containers`).
- **Không expose** daemon qua TCP `2375` (không TLS). Nếu cần remote: `2376` + mutual TLS, hoặc dùng `DOCKER_HOST=ssh://user@host`.

#### Rootless Docker

Chạy **cả daemon** và container bằng user thường, dùng user namespace. Root trong container map sang UID không đặc quyền trên host.

```bash
# Trên Linux (Ubuntu), cài gói docker-ce-rootless-extras, rồi với user thường:
dockerd-rootless-setuptool.sh install
export DOCKER_HOST=unix://$XDG_RUNTIME_DIR/docker.sock
docker info --format '{{.SecurityOptions}}'
# [... name=rootless ...]
```

| | Rootful (mặc định) | `userns-remap` | Rootless |
|--|-------------------|---------------|---------|
| Daemon chạy bằng | root | root | user thường |
| Root trong container | root host (bị giới hạn bởi cap/seccomp) | UID cao trên host | UID của user trên host |
| Hạn chế | — | Một số tính năng volume/network phức tạp hơn | Không bind port < 1024 mặc định, network chậm hơn (slirp4netns/pasta), một số storage/cgroup cần cấu hình |

Lựa chọn khác: **Podman** (rootless, daemonless) cũng tương thích phần lớn CLI Docker.

## 🧪 Thực hành (Lab)

**Mục tiêu:** hardening `bookstore-api`, scan, sinh SBOM và chứng minh từng biện pháp có tác dụng.

**Bước 1 — Baseline (chưa hardening):**

```bash
docker run -d --name api-weak -p 8081:8080 bookstore-api:1.4.2-naive   # bản build từ Dockerfile chạy root
docker exec api-weak id
docker exec api-weak sh -c 'touch /usr/bin/pwned && echo WRITE_OK'
docker exec api-weak grep CapEff /proc/1/status
```

Kết quả: `uid=0(root)`, `WRITE_OK`, `CapEff: 00000000a80425fb` (tập cap mặc định).

**Bước 2 — Chạy bản hardening:**

```bash
docker run -d --name api-hard -p 127.0.0.1:8082:8080 \
  --user 10001:10001 --read-only --tmpfs /tmp:size=64m \
  --cap-drop ALL --security-opt no-new-privileges:true \
  --pids-limit 300 -m 768m \
  bookstore-api:1.4.2
```

**Bước 3 — Kiểm chứng:**

```bash
docker exec api-hard id
docker exec api-hard sh -c 'touch /usr/bin/pwned' ; echo "exit=$?"
docker exec api-hard sh -c 'touch /tmp/ok && echo TMP_OK'
docker exec api-hard grep CapEff /proc/1/status
curl -s localhost:8082/actuator/health
```

Kết quả mong đợi:
- `uid=10001(spring) gid=10001(spring)`
- `touch: cannot touch '/usr/bin/pwned': Read-only file system` → `exit=1` (thử thêm với `--user 0` để thấy read-only chặn được cả root)
- `TMP_OK`
- `CapEff: 0000000000000000`
- `{"status":"UP"}` (app vẫn chạy bình thường)

**Bước 4 — Scan:**

```bash
trivy image --severity HIGH,CRITICAL bookstore-api:1.4.2-naive
trivy image --severity HIGH,CRITICAL bookstore-api:1.4.2
```

So sánh số lỗ hổng: bản dùng JDK full thường có nhiều hơn rõ rệt so với bản JRE multi-stage. Ghi lại bảng.

**Bước 5 — SBOM và tra cứu:**

```bash
trivy image --format cyclonedx --output sbom.cdx.json bookstore-api:1.4.2
jq -r '.components[] | select(.name | test("log4j|logback")) | "\(.name) \(.version)"' sbom.cdx.json
```

Kết quả: liệt kê `logback-classic`, `logback-core`, `log4j-api` (log4j-to-slf4j) cùng version — đây là cách trả lời nhanh "có dính Log4Shell không?".

**Bước 6 — Dọn dẹp:** `docker rm -f api-weak api-hard`.

## ⚠️ Lỗi thường gặp & Best practices

- **Chạy root vì "lười"** → luôn có `USER` với UID số trong Dockerfile.
- **`--privileged` để "cho nó chạy được"** → tìm đúng capability/device cần thiết thay vì mở toàn bộ.
- **Mount `docker.sock` vào container ứng dụng** → tương đương trao root host.
- **`seccomp=unconfined` để vượt lỗi** → tìm syscall bị chặn và viết profile tuỳ biến.
- **Publish port DB ra `0.0.0.0`** và tin `ufw` sẽ chặn → Docker bỏ qua ufw. Không publish port DB; nếu cần thì bind `127.0.0.1`.
- **Scan một lần lúc build rồi thôi** → CVE mới xuất hiện hằng ngày; scan định kỳ image đang chạy, rebuild để nhận bản vá base image.
- **Ký theo tag** → ký và verify theo digest.
- Best practice: base image tối giản (JRE slim, distroless), ghim version/digest, cập nhật bằng Dependabot/Renovate.
- Best practice: CIS Docker Benchmark — chạy `docker/docker-bench-security` để audit host.
- Best practice: phân quyền registry (push chỉ từ CI), bật tag immutability, verify chữ ký khi deploy.

## 💼 Câu hỏi phỏng vấn

1. Container có an toàn như VM không?
<details><summary>Đáp án</summary>

Không. Container dùng chung kernel với host; cô lập dựa trên namespaces, cgroups, capabilities, seccomp, LSM. Một lỗ hổng kernel hoặc cấu hình sai có thể dẫn tới container escape. VM có hypervisor và kernel riêng nên ranh giới mạnh hơn. Workload không tin cậy (multi-tenant) nên dùng sandbox như gVisor, Kata Containers hoặc VM.
</details>

2. Tại sao không nên chạy container bằng root dù nó "đã được cô lập"?
<details><summary>Đáp án</summary>

Nếu không có user namespace, UID 0 trong container là UID 0 trên host, chỉ bị hạn chế bởi capabilities/seccomp/AppArmor. Kết hợp với một lỗ hổng kernel hoặc mount nhạy cảm, root trong container dễ leo thang thành root host. Non-root áp dụng least privilege; nhiều nền tảng (Kubernetes `runAsNonRoot`, OpenShift) còn bắt buộc.
</details>

3. Linux capabilities là gì? Vì sao `--cap-drop ALL`?
<details><summary>Đáp án</summary>

Capabilities chia quyền root thành các đơn vị nhỏ (`NET_ADMIN`, `SYS_ADMIN`, `CHOWN`...). Docker cấp sẵn một tập mặc định. Ứng dụng web thường không cần cap nào; drop tất cả rồi thêm đúng cái cần giảm bề mặt tấn công (ví dụ `NET_RAW` cho phép ARP/DNS spoofing trong mạng bridge).
</details>

4. `no-new-privileges` chặn điều gì?
<details><summary>Đáp án</summary>

Đặt cờ kernel `PR_SET_NO_NEW_PRIVS` cho process, khiến `execve` không thể tăng quyền qua binary setuid/setgid hoặc file capabilities. Dù trong image còn sót `sudo` hay binary setuid, kẻ tấn công không dùng được để leo thang.
</details>

5. Seccomp và AppArmor khác nhau thế nào?
<details><summary>Đáp án</summary>

Seccomp lọc ở mức system call (cho phép/chặn syscall và tham số). AppArmor (hoặc SELinux) là Mandatory Access Control theo profile: giới hạn truy cập file, mount, network, capability theo đường dẫn/nhãn. Docker bật cả hai với profile mặc định; chúng bổ sung cho nhau.
</details>

6. Vì sao truy cập `docker.sock` tương đương quyền root?
<details><summary>Đáp án</summary>

Socket là API của daemon chạy bằng root. Có API là có thể chạy container `--privileged` hoặc mount `/` của host vào container rồi `chroot` → shell root trên host. Vì vậy group `docker` tương đương root; mount socket vào container cần hết sức thận trọng (dùng socket proxy giới hạn API, hoặc rootless).
</details>

7. SBOM là gì và giúp gì khi có CVE như Log4Shell?
<details><summary>Đáp án</summary>

SBOM là danh sách đầy đủ thành phần phần mềm (tên, version, license, hash) trong artifact, định dạng SPDX hoặc CycloneDX. Khi CVE mới công bố, truy vấn kho SBOM để biết ngay image/service nào chứa thư viện bị ảnh hưởng, ưu tiên vá, thay vì phải tìm thủ công hoặc scan lại toàn bộ.
</details>

8. Cosign keyless signing hoạt động thế nào?
<details><summary>Đáp án</summary>

CI lấy OIDC token (ví dụ GitHub Actions), Fulcio xác minh token và cấp chứng chỉ ký ngắn hạn gắn với danh tính workflow; cosign ký digest image, chữ ký và chứng chỉ được ghi vào transparency log Rekor và lưu cạnh image trên registry. Khi verify, kiểm tra chứng chỉ có identity/issuer mong đợi. Không phải quản lý private key dài hạn.
</details>

9. Docker Scout và Trivy: chọn cái nào cho CI?
<details><summary>Đáp án</summary>

Trivy open-source, chạy offline, quét được nhiều loại (image, IaC, secret, license), có GitHub Action chính thức — phổ biến cho CI đa nền tảng. Docker Scout tích hợp sâu với Docker Desktop/Hub, gợi ý base image, so sánh image, policy; một số tính năng phụ thuộc gói trả phí. Có thể dùng cả hai; quan trọng là gate theo severity và scan định kỳ.
</details>

10. Rootless Docker khác `userns-remap` ra sao?
<details><summary>Đáp án</summary>

`userns-remap` vẫn chạy daemon bằng root nhưng map root trong container sang dải UID không đặc quyền. Rootless chạy cả daemon và container bằng user thường, nên kể cả daemon bị khai thác cũng không có root host. Đổi lại rootless có hạn chế về network (port thấp, hiệu năng), một số storage driver và cgroup.
</details>

## 🏋️ Bài tập

**Cơ bản**
- Thêm `USER 10001:10001` vào Dockerfile `bookstore-api`, build và xác nhận bằng `docker exec ... id`.
- Chạy `trivy image` cho `bookstore-api`, `postgres:16-alpine`, `redis:7-alpine`, so sánh số CVE HIGH/CRITICAL.

**Trung bình**
- Viết `compose.yaml` hardening đầy đủ cho cả `api`, `db`, `redis` (db/redis cần những capability nào? thử `cap_drop: ALL` và quan sát lỗi, thêm lại tối thiểu).
- Sinh SBOM CycloneDX, dùng `trivy sbom` để scan từ SBOM. Thêm `.trivyignore` cho một CVE "won't fix" kèm comment lý do.

**Nâng cao**
- Push image lên GHCR, ký bằng cosign key-pair, verify; sau đó thay đổi tag trỏ tới image khác và chứng minh verify theo digest phát hiện được.
- Cài rootless Docker trên một VM Ubuntu, chạy `bookstore-api` và so sánh `ps -o user,pid,cmd -C java` trên host giữa rootful và rootless.
- Chạy `docker/docker-bench-security` trên host lab, sửa ít nhất 3 cảnh báo.

## 🔗 Tài liệu tham khảo

- [Docker Docs – Docker Engine security](https://docs.docker.com/engine/security/)
- [Docker Docs – Seccomp security profiles](https://docs.docker.com/engine/security/seccomp/)
- [Docker Docs – AppArmor security profiles](https://docs.docker.com/engine/security/apparmor/)
- [Docker Docs – Rootless mode](https://docs.docker.com/engine/security/rootless/)
- [Docker Docs – Isolate containers with a user namespace](https://docs.docker.com/engine/security/userns-remap/)
- [Docker Docs – Docker Scout](https://docs.docker.com/scout/)
- [Docker Docs – Build attestations (SBOM, provenance)](https://docs.docker.com/build/metadata/attestations/)
- [Trivy (GitHub)](https://github.com/aquasecurity/trivy)
- [Sigstore cosign (GitHub)](https://github.com/sigstore/cosign)
- [Syft (GitHub)](https://github.com/anchore/syft)
- [docker-bench-security (GitHub)](https://github.com/docker/docker-bench-security)
- [Kubernetes – Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/)
