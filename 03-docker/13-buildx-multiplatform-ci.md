# Bài 13: Buildx, Multi-platform & CI

> Giai đoạn 3: Docker · Cấp độ: 🔴 Nâng cao · [← Bài trước](12-docker-java-spring.md) · [Roadmap](ROADMAP.md) · [Bài sau →](14-orchestration.md)

> **Project xuyên suốt – bookstore-api:** team có người dùng MacBook Apple Silicon (arm64), server production là AWS Graviton (arm64) còn CI và staging chạy x86 (amd64). Image chỉ build cho amd64 sẽ chạy giả lập rất chậm hoặc báo `exec format error`. Bài này dựng pipeline GitHub Actions build **một tag cho nhiều kiến trúc**, có cache, scan lỗ hổng trước khi push, và ký image.

## 🎯 Mục tiêu

- Hiểu **BuildKit** và **Buildx**, quản lý **builder instances** và các driver.
- Build **multi-platform** (`linux/amd64`, `linux/arm64`) bằng QEMU, native node hoặc cross-compile; hiểu **manifest list / image index**.
- Dùng **cache** hiệu quả trong CI: registry cache, GitHub Actions cache (`type=gha`), `mode=min` vs `mode=max`.
- Viết workflow hoàn chỉnh: **build → test → scan → push → sign**.

## 🧰 Chuẩn bị

- Docker Engine v25+ hoặc Docker Desktop (Buildx có sẵn): `docker buildx version`.
- Repo GitHub chứa `bookstore-api` với Dockerfile multi-stage (Bài 6, Bài 12).
- Kiến thức registry/tag/digest ([Bài 8](08-registry.md)), scan/SBOM/cosign ([Bài 11](11-security.md)).
- Liên quan: [CI/CD – Giai đoạn 2, Bài 16](../02-spring-boot/16-ci-cd.md).

## 📚 Lý thuyết

### `docker buildx`, builder instances

**BuildKit** là engine build thế hệ mới (mặc định từ Engine 23): build song song các stage độc lập, cache mount, secret mount, xuất nhiều định dạng. **Buildx** là CLI plugin điều khiển BuildKit; từ Engine 23, `docker build` thực chất là alias của `docker buildx build` với builder mặc định.

**Builder instance** = một BuildKit đang chạy ở đâu đó, với một **driver**:

| Driver | BuildKit chạy ở | Multi-platform | Cache export (registry/gha/local) | Ghi chú |
|-------|-----------------|---------------|----------------------------------|---------|
| `docker` | Nhúng trong dockerd | Chỉ khi bật containerd image store | Hạn chế (chỉ inline) | Builder mặc định; image có ngay trong `docker images` |
| `docker-container` | Container `moby/buildkit` | Có | Có | Phổ biến nhất cho CI và multi-arch |
| `kubernetes` | Pod trong cluster | Có (có thể dùng node arm64 thật) | Có | Build farm |
| `remote` | BuildKit daemon bạn tự quản lý | Có | Có | Kết nối qua TCP/socket |

```bash
docker buildx ls                                    # liệt kê builder và platform hỗ trợ
docker buildx create --name multi --driver docker-container --use --bootstrap
docker buildx inspect multi
docker buildx du                                    # dung lượng cache của builder
docker buildx prune --filter until=72h              # dọn cache cũ
docker buildx use default                           # quay về builder mặc định
docker buildx rm multi
```

Output mẫu `docker buildx ls`:

```
NAME/NODE       DRIVER/ENDPOINT                   STATUS    BUILDKIT   PLATFORMS
multi*          docker-container
 \_ multi0       \_ unix:///var/run/docker.sock   running   v0.16.0    linux/amd64, linux/amd64/v2, linux/arm64, linux/riscv64, ...
default         docker
 \_ default      \_ default                       running   v0.15.2    linux/amd64, linux/386
```

**Lưu ý với driver `docker-container`:** kết quả build **không** tự nằm trong `docker images`. Phải chỉ định output:
- `--load`: nạp vào Docker local (với image store cổ điển: chỉ **một** platform).
- `--push`: đẩy lên registry (hỗ trợ multi-platform).
- `--output type=local,dest=out/` hoặc `type=tar`, `type=oci`.

**Bake** — khai báo nhiều target build trong file (`docker-bake.hcl`) thay vì lệnh dài:

```hcl
group "default" {
  targets = ["api"]
}

target "api" {
  context   = "."
  platforms = ["linux/amd64", "linux/arm64"]
  tags      = ["ghcr.io/myorg/bookstore-api:dev"]
}
```

```bash
docker buildx bake --push
```

### Build multi-arch (amd64 / arm64)

#### Image index (manifest list)

```
ghcr.io/myorg/bookstore-api:1.4.2  ──►  Image index  sha256:aaa...
                                         ├── linux/amd64 manifest  sha256:bbb...  → layers
                                         ├── linux/arm64 manifest  sha256:ccc...  → layers
                                         └── attestation manifests (SBOM, provenance)
```

Client pull tag → registry trả index → Docker chọn manifest khớp platform của máy. Một tag, nhiều kiến trúc.

```bash
docker buildx imagetools inspect ghcr.io/myorg/bookstore-api:1.4.2
docker pull --platform linux/arm64 ghcr.io/myorg/bookstore-api:1.4.2
docker image inspect --format '{{.Os}}/{{.Architecture}}' ghcr.io/myorg/bookstore-api:1.4.2
```

#### Ba chiến lược

| Chiến lược | Cách hoạt động | Tốc độ | Khi nào |
|-----------|---------------|-------|---------|
| QEMU emulation | Kernel dùng binfmt_misc chạy binary arm64 trên CPU amd64 qua QEMU | Chậm (nhiều lần) cho bước nặng | Dễ nhất, đủ cho build nhẹ |
| Native nodes | Builder có nhiều node, mỗi node một kiến trúc thật | Nhanh | Có máy/runner arm64 |
| Cross-compile | Stage build chạy trên `$BUILDPLATFORM`, sinh output cho `$TARGETPLATFORM` | Nhanh | Ngôn ngữ hỗ trợ cross-compile (Go, Rust) — **và Java!** |

Cài QEMU (Docker Desktop đã có sẵn):

```bash
docker run --privileged --rm tonistiigi/binfmt --install all
```

Native nodes:

```bash
docker buildx create --name farm --node amd64-node --platform linux/amd64 ssh://ci@amd64-host
docker buildx create --name farm --append --node arm64-node --platform linux/arm64 ssh://ci@arm64-host
```

#### Java: tận dụng bytecode độc lập nền tảng

File `.jar` chạy giống nhau trên mọi kiến trúc → **chỉ cần build Maven một lần** trên platform của máy build (nhanh, không qua QEMU), rồi copy vào image runtime của từng kiến trúc. Chỉ bước runtime (vốn rất nhẹ: chủ yếu là `COPY`) chạy cho từng platform.

```dockerfile
# syntax=docker/dockerfile:1

# --platform=$BUILDPLATFORM: stage build luôn chạy native trên máy build
FROM --platform=$BUILDPLATFORM eclipse-temurin:21-jdk AS build
WORKDIR /workspace
COPY mvnw pom.xml ./
COPY .mvn .mvn
RUN --mount=type=cache,target=/root/.m2 ./mvnw -B dependency:go-offline
COPY src src
RUN --mount=type=cache,target=/root/.m2 ./mvnw -B package -DskipTests \
 && java -Djarmode=tools -jar target/bookstore-api.jar extract --layers --destination extracted

# Stage runtime: không có --platform → dùng $TARGETPLATFORM (amd64 hoặc arm64)
FROM eclipse-temurin:21-jre
ARG TARGETPLATFORM
ARG BUILDPLATFORM
LABEL org.opencontainers.image.source="https://github.com/myorg/bookstore-api"
RUN groupadd --system --gid 10001 spring && useradd --system --uid 10001 --gid spring spring
WORKDIR /app
COPY --from=build /workspace/extracted/dependencies/ ./
COPY --from=build /workspace/extracted/spring-boot-loader/ ./
COPY --from=build /workspace/extracted/snapshot-dependencies/ ./
COPY --from=build /workspace/extracted/application/ ./
USER 10001:10001
EXPOSE 8080
ENV JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=75 -XX:+ExitOnOutOfMemoryError"
ENTRYPOINT ["java", "-jar", "bookstore-api.jar"]
```

Các build arg tự động có sẵn: `BUILDPLATFORM`, `BUILDOS`, `BUILDARCH`, `TARGETPLATFORM`, `TARGETOS`, `TARGETARCH`, `TARGETVARIANT` (phải khai báo `ARG` trong stage mới dùng được trong `RUN`).

> Image `eclipse-temurin:21-jre` là multi-arch nên stage runtime tự lấy đúng biến thể. Base image **không** hỗ trợ arm64 → build fail `no match for platform in manifest`. Nếu dependency có thư viện native (JNI: Netty native transport, RocksDB, SQLite...), kiểm tra có bản cho arm64.

```bash
docker buildx build --platform linux/amd64,linux/arm64 \
  -t ghcr.io/myorg/bookstore-api:1.4.2 --push .
```

### Cache trong CI (registry cache, GitHub Actions cache)

**Vấn đề:** runner CI là máy mới mỗi lần → không có layer cache → mỗi lần build tải lại hàng trăm MB dependency Maven.

BuildKit hỗ trợ **xuất/nhập cache** ra nơi lưu trữ bên ngoài:

| Backend | Cú pháp | Ưu | Nhược |
|---------|--------|----|-------|
| `inline` | `--cache-to type=inline` | Cache nằm trong chính image | Chỉ `mode=min`, tăng metadata image |
| `registry` | `--cache-to type=registry,ref=ghcr.io/myorg/bookstore-api:buildcache,mode=max` | Dùng chung giữa mọi CI/dev, không giới hạn bởi CI | Tốn dung lượng registry |
| `gha` | `--cache-to type=gha,mode=max` | Tích hợp GitHub Actions, không cần registry | Giới hạn dung lượng cache của repo (GitHub cấu hình theo repo, mặc định ~10GB), chỉ trong GitHub Actions |
| `local` | `--cache-to type=local,dest=/tmp/cache` | Đơn giản | Phải tự lưu/khôi phục thư mục |
| `s3`, `azblob` | `type=s3,...` | Dùng storage cloud | Cấu hình credential |

- `mode=min` (mặc định): chỉ cache layer của **image cuối**.
- `mode=max`: cache layer của **mọi stage** (kể cả stage build Maven) → hiệu quả hơn nhiều với multi-stage. Gần như luôn dùng `mode=max`.

```bash
docker buildx build \
  --cache-from type=registry,ref=ghcr.io/myorg/bookstore-api:buildcache \
  --cache-to type=registry,ref=ghcr.io/myorg/bookstore-api:buildcache,mode=max \
  -t ghcr.io/myorg/bookstore-api:1.4.2 --push .
```

> **Cache mount (`--mount=type=cache`) không được export** cùng layer cache. Trên CI, thư mục `/root/.m2` trong cache mount sẽ trống ở runner mới; vì vậy thứ tự `COPY pom.xml` → `dependency:go-offline` (một layer thường) vẫn rất quan trọng: layer đó được cache qua `gha`/registry. Muốn giữ cache mount giữa các job cần thủ thuật riêng (ví dụ action `reproducible-containers/buildkit-cache-dance`) — ngoài phạm vi bài.

### Pipeline build → scan → push

Nguyên tắc: **không push image chưa qua kiểm tra** lên tag mà môi trường deploy dùng.

```
 push/PR ─► checkout ─► test (mvn verify) ─► build amd64 + --load ─► Trivy scan ─┐
                                                                                 │ fail nếu CRITICAL
                         (chỉ trên main/tag) ◄───────────────────────────────────┘
                              │
                              ▼
                 build multi-arch + push (dùng lại cache) ─► SBOM + provenance ─► cosign sign (digest)
```

`.github/workflows/docker.yml`:

```yaml
name: docker

on:
  push:
    branches: [main]
    tags: ["v*.*.*"]
  pull_request:
    branches: [main]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}     # ví dụ myorg/bookstore-api (phải viết thường)

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write        # push lên GHCR bằng GITHUB_TOKEN
      id-token: write        # cosign keyless (OIDC)
      security-events: write # upload kết quả scan (nếu dùng SARIF)

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up JDK 21
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "21"
          cache: maven

      - name: Unit & integration tests
        run: ./mvnw -B verify

      - name: Set up QEMU
        uses: docker/setup-qemu-action@v3

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Log in to GHCR
        if: github.event_name != 'pull_request'
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Docker metadata (tags, labels)
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=ref,event=branch
            type=ref,event=pr
            type=semver,pattern={{version}}
            type=semver,pattern={{major}}.{{minor}}
            type=sha,prefix=sha-

      # 1) Build một platform, nạp vào Docker local để scan
      - name: Build for scan (amd64, load)
        uses: docker/build-push-action@v6
        with:
          context: .
          platforms: linux/amd64
          load: true
          tags: bookstore-api:scan
          cache-from: type=gha
          cache-to: type=gha,mode=max

      # 2) Scan: fail pipeline nếu có lỗ hổng CRITICAL đã có bản vá
      - name: Trivy scan
        uses: aquasecurity/trivy-action@v0.36.0
        with:
          image-ref: bookstore-api:scan
          severity: CRITICAL
          ignore-unfixed: true
          exit-code: "1"

      # 3) Build multi-arch và push (chỉ khi không phải PR); stage Maven lấy lại từ cache
      - name: Build and push (multi-arch)
        id: push
        if: github.event_name != 'pull_request'
        uses: docker/build-push-action@v6
        with:
          context: .
          platforms: linux/amd64,linux/arm64
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
          sbom: true
          provenance: mode=max

      # 4) Ký theo digest (keyless, OIDC của GitHub)
      - name: Install cosign
        if: github.event_name != 'pull_request'
        uses: sigstore/cosign-installer@v3

      - name: Sign image
        if: github.event_name != 'pull_request'
        env:
          DIGEST: ${{ steps.push.outputs.digest }}
          TAGS: ${{ steps.meta.outputs.tags }}
        run: |
          images=""
          for tag in ${TAGS}; do
            images+="${tag}@${DIGEST} "
          done
          cosign sign --yes ${images}
```

Giải thích các điểm quan trọng:

| Thành phần | Vai trò |
|-----------|--------|
| `permissions` | Cấp quyền tối thiểu cho `GITHUB_TOKEN`; `packages: write` để push GHCR, `id-token: write` cho cosign keyless |
| `setup-qemu-action` | Cài binfmt để builder chạy được stage arm64 (ở đây stage runtime chỉ COPY/`useradd` nên rất nhẹ) |
| `setup-buildx-action` | Tạo builder driver `docker-container` → hỗ trợ multi-platform và cache `gha` |
| `login-action` | Đăng nhập GHCR bằng `GITHUB_TOKEN`, không cần PAT |
| `metadata-action` | Sinh tag từ git: branch `main`, PR `pr-12`, tag `v1.4.2` → `1.4.2` và `1.4`, `sha-3f2a1bc`; thêm OCI labels |
| `build-push-action` lần 1 | `load: true` một platform để Trivy quét image local |
| `cache-from/to: type=gha` | Lần build thứ hai dùng lại toàn bộ cache của lần đầu (stage Maven chạy trên `BUILDPLATFORM` nên giống hệt) |
| `sbom`, `provenance` | Gắn attestation SBOM và SLSA provenance vào image index |
| `outputs.digest` | Digest của image index → ký theo digest, không ký theo tag |

> PR từ fork không có quyền ghi package và không có secret → các bước push/sign đã chặn bằng `if: github.event_name != 'pull_request'`. Phiên bản action (`@v3`, `@v5`, `@v6`, `trivy-action@v0.36.0`) có thể đã có bản mới hơn khi bạn đọc; kiểm tra trang GitHub của từng action. Tag của action có thể bị trỏ sang mã khác: tháng 3/2026, gần như mọi tag cũ của `trivy-action` đã bị chiếm trong khoảng 12 giờ. Vì vậy hãy khóa phiên bản bằng lockfile hoặc **commit SHA**, xem [CI/CD bài 8](../11-ci-cd/08-pipeline-security.md).

Quy tắc tag điển hình mà workflow trên tạo ra:

| Sự kiện | Tag sinh ra |
|--------|-------------|
| Push lên `main` (commit `3f2a1bc`) | `main`, `sha-3f2a1bc` |
| Push tag git `v1.4.2` | `1.4.2`, `1.4`, `sha-3f2a1bc` (và `latest` theo mặc định của `metadata-action` khi có semver) |
| Pull request #12 | `pr-12` (không push, chỉ build + scan) |

## 🧪 Thực hành (Lab)

**Mục tiêu:** build `bookstore-api` cho amd64 + arm64 ở local, quan sát image index, rồi chạy pipeline trên GitHub.

**Bước 1 — Tạo builder:**

```bash
docker buildx create --name multi --driver docker-container --use --bootstrap
docker buildx inspect --bootstrap | grep -i platforms
```

Kết quả: danh sách platform có `linux/amd64` và `linux/arm64` (nếu thiếu arm64 trên Linux, chạy lệnh cài `tonistiigi/binfmt` ở trên).

**Bước 2 — Build multi-arch vào registry local** (dùng `registry:2` từ [Bài 8](08-registry.md)). Builder `docker-container` chạy trong mạng riêng nên `localhost` của nó không phải host; tạo builder dùng mạng host:

```bash
docker run -d --name registry -p 5000:5000 registry:2
docker buildx create --name multi-host --driver docker-container \
  --driver-opt network=host --use --bootstrap
time docker buildx build --platform linux/amd64,linux/arm64 \
  -t localhost:5000/bookstore-api:multi --push .
```

Kết quả: log build cho thấy stage `build` chạy **một lần** (`[linux/amd64 build ...]` hoặc theo platform của máy bạn), stage runtime chạy cho hai platform.

**Bước 3 — Xem image index:**

```bash
docker buildx imagetools inspect localhost:5000/bookstore-api:multi
```

Kết quả mong đợi (rút gọn):

```
Name:      localhost:5000/bookstore-api:multi
MediaType: application/vnd.oci.image.index.v1+json
Digest:    sha256:...

Manifests:
  Name:      localhost:5000/bookstore-api:multi@sha256:...
  Platform:  linux/amd64

  Name:      localhost:5000/bookstore-api:multi@sha256:...
  Platform:  linux/arm64

  Name:      localhost:5000/bookstore-api:multi@sha256:...
  Platform:  unknown/unknown
  Annotations:
    vnd.docker.reference.type: attestation-manifest
```

**Bước 4 — Chạy bản arm64 trên máy amd64 (qua QEMU).** Image có `ENTRYPOINT ["java","-jar",...]`, nên ghi đè bằng `--entrypoint java` để in thông tin JVM:

```bash
docker run --rm --platform linux/arm64 --entrypoint java localhost:5000/bookstore-api:multi \
  -XshowSettings:properties -version 2>&1 | grep os.arch
```

Kết quả: `os.arch = aarch64` (đổi `linux/amd64` → `os.arch = amd64`).

**Bước 5 — So sánh với cache:** chạy lại lệnh build ở bước 2 với `--cache-to type=registry,ref=localhost:5000/bookstore-api:buildcache,mode=max --cache-from type=registry,ref=localhost:5000/bookstore-api:buildcache`, sau đó `docker buildx prune -af` (xoá cache local) và build lại: các bước Maven hiện `CACHED`.

**Bước 6 — GitHub Actions:** commit `.github/workflows/docker.yml`, push lên `main`. Kết quả: tab *Actions* chạy xanh; tab *Packages* của repo có image với tag `main`, `sha-xxxxxxx`; lần chạy thứ hai nhanh hơn rõ rệt nhờ `type=gha`. Tạo tag `git tag v1.0.0 && git push --tags` → có thêm tag `1.0.0`, `1.0`. Verify chữ ký:

```bash
cosign verify ghcr.io/myorg/bookstore-api:1.0.0 \
  --certificate-identity-regexp '^https://github.com/myorg/bookstore-api/' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

Dọn dẹp: `docker buildx rm multi multi-host; docker rm -f registry`.

## ⚠️ Lỗi thường gặp & Best practices

- **`exec format error`** khi chạy container → image không đúng kiến trúc máy. Build multi-arch hoặc `--platform`.
- **`docker exporter does not currently support exporting manifest lists`** → `--load` với nhiều platform trên image store cổ điển. Dùng `--push`, hoặc bật containerd image store, hoặc `--load` từng platform.
- **Build arm64 qua QEMU cực chậm** → đưa bước nặng (Maven) lên `--platform=$BUILDPLATFORM`, hoặc dùng runner arm64 native.
- **Không thấy image sau `buildx build`** với builder `docker-container` → quên `--load`/`--push`.
- **Cache `gha` không hiệu quả** → quên `mode=max` (stage build không được cache) hoặc thứ tự COPY làm vô hiệu hoá layer dependency.
- **Push trước rồi mới scan** → image lỗi đã lên registry. Scan bản `--load` trước, push sau.
- **Ký theo tag** → luôn ký `@digest` từ `outputs.digest`.
- **Dùng PAT cá nhân cho GHCR trong CI** → dùng `GITHUB_TOKEN` với `permissions` tối thiểu; với AWS/GCP dùng OIDC thay vì access key.
- Best practice: ghim version action (tốt nhất theo SHA) và bật Dependabot cho `github-actions`.
- Best practice: dọn cache registry/gha định kỳ; đặt retention cho tag `pr-*`, `sha-*`.

## 💼 Câu hỏi phỏng vấn

1. BuildKit và Buildx là gì? Quan hệ với `docker build`?
<details><summary>Đáp án</summary>

BuildKit là engine build (song song stage, cache mount, secret, nhiều output). Buildx là CLI plugin giao tiếp với BuildKit, quản lý builder instances và tính năng nâng cao (multi-platform, cache export, bake). Từ Engine 23, `docker build` mặc định dùng BuildKit qua Buildx với builder `default` (driver `docker`).
</details>

2. Image multi-platform được lưu trên registry như thế nào?
<details><summary>Đáp án</summary>

Dưới dạng image index (OCI) hay manifest list (Docker): một tag trỏ tới index chứa danh sách manifest, mỗi manifest gắn với một platform (os/arch/variant) và trỏ tới layer riêng. Client pull tag sẽ chọn manifest khớp platform của mình. Attestation (SBOM, provenance) cũng được đính kèm trong index.
</details>

3. Nêu ba cách build multi-arch và ưu nhược điểm.
<details><summary>Đáp án</summary>

QEMU emulation: đơn giản, không cần hạ tầng, nhưng chậm với bước nặng. Native nodes: mỗi kiến trúc có máy thật, nhanh, nhưng phải quản lý nhiều node. Cross-compile: stage build chạy trên `$BUILDPLATFORM` và sinh output cho `$TARGETPLATFORM`, nhanh, nhưng chỉ áp dụng khi toolchain hỗ trợ (Go, Rust, Java bytecode).
</details>

4. Vì sao với Java nên dùng `FROM --platform=$BUILDPLATFORM` ở stage build?
<details><summary>Đáp án</summary>

Bytecode/JAR độc lập kiến trúc nên chỉ cần build Maven một lần, native trên máy build, tránh chạy Maven/javac qua QEMU (rất chậm). Stage runtime dùng base JRE theo `TARGETPLATFORM` và chỉ copy JAR, nên phần chạy theo từng platform rất nhẹ. Ngoại lệ: dependency có thư viện native cần kiểm tra bản cho từng kiến trúc.
</details>

5. `mode=min` và `mode=max` của cache export khác nhau thế nào?
<details><summary>Đáp án</summary>

`min` chỉ export cache cho các layer có trong image kết quả. `max` export cả layer của các stage trung gian (stage build Maven, test...). Với multi-stage, `max` giúp CI bỏ qua bước tải dependency/compile khi không đổi; đổi lại cache lớn hơn.
</details>

6. Cache `type=gha` và `type=registry` nên chọn khi nào?
<details><summary>Đáp án</summary>

`gha` tiện khi build hoàn toàn trên GitHub Actions: không cần registry, scope theo branch, nhưng bị giới hạn dung lượng cache của repo và chỉ dùng trong Actions. `registry` dùng được ở mọi nơi (CI khác, máy dev, nhiều repo), không giới hạn bởi CI nhưng tốn dung lượng registry và cần quyền push.
</details>

7. Tại sao pipeline nên scan trước khi push?
<details><summary>Đáp án</summary>

Một khi image đã nằm trên tag mà hệ thống deploy theo dõi (ví dụ `main` với auto-deploy hoặc GitOps), image lỗi có thể bị triển khai ngay. Scan bản build local trước, gate theo severity, rồi mới push đảm bảo chỉ image đạt chuẩn được phân phối. Vẫn cần scan định kỳ sau đó vì CVE mới xuất hiện liên tục.
</details>

8. Workflow GitHub Actions push GHCR mà không cần lưu secret nào — làm thế nào?
<details><summary>Đáp án</summary>

Dùng `GITHUB_TOKEN` tự động cấp cho mỗi job, khai báo `permissions: packages: write`, đăng nhập bằng `docker/login-action` với username `github.actor`. Ký image keyless bằng cosign với `id-token: write` (OIDC). Không có credential dài hạn nào cần lưu.
</details>

## 🏋️ Bài tập

**Cơ bản**
- Tạo builder `docker-container`, build `bookstore-api` cho `linux/arm64` với `--load` (một platform) và kiểm tra `docker image inspect --format '{{.Architecture}}'`.

**Trung bình**
- Đo thời gian build multi-arch khi stage Maven **không** có `--platform=$BUILDPLATFORM` so với có. Giải thích chênh lệch.
- Viết `docker-bake.hcl` có hai target `api` và `api-debug` (debug dùng base JDK để có `jcmd`), build cả hai bằng `docker buildx bake`.

**Nâng cao**
- Hoàn thiện workflow: upload kết quả Trivy dạng SARIF vào tab *Security* (`format: sarif`, action `github/codeql-action/upload-sarif`), thêm job deploy staging chỉ chạy khi push `main` và dùng **digest** từ output.
- Thêm job verify: sau khi push, chạy `cosign verify` và `docker buildx imagetools inspect --format '{{ json .Provenance }}'` để kiểm tra provenance.
- Chuyển cache sang `type=registry` trên GHCR, so sánh thời gian với `type=gha`.

## 🔗 Tài liệu tham khảo

- [Docker Docs – Buildx / Builders](https://docs.docker.com/build/builders/)
- [Docker Docs – Build drivers](https://docs.docker.com/build/builders/drivers/)
- [Docker Docs – Multi-platform builds](https://docs.docker.com/build/building/multi-platform/)
- [Docker Docs – Cache storage backends](https://docs.docker.com/build/cache/backends/)
- [Docker Docs – GitHub Actions cache backend](https://docs.docker.com/build/cache/backends/gha/)
- [Docker Docs – GitHub Actions with Docker](https://docs.docker.com/build/ci/github-actions/)
- [Docker Docs – Bake](https://docs.docker.com/build/bake/)
- [docker/setup-buildx-action](https://github.com/docker/setup-buildx-action)
- [docker/login-action](https://github.com/docker/login-action)
- [docker/metadata-action](https://github.com/docker/metadata-action)
- [docker/build-push-action](https://github.com/docker/build-push-action)
- [aquasecurity/trivy-action](https://github.com/aquasecurity/trivy-action)
- [sigstore/cosign-installer](https://github.com/sigstore/cosign-installer)
