# Bài 8: Registry & Phân phối Image

> Giai đoạn 3: Docker · Cấp độ: 🟡 Trung cấp · [← Bài trước](07-docker-compose.md) · [Roadmap](ROADMAP.md) · [Bài sau →](09-config-secrets.md)

> **Project xuyên suốt – bookstore-api:** ở các bài trước, image `bookstore-api` chỉ nằm trên máy bạn. Muốn server staging, đồng nghiệp hay pipeline CI dùng được image đó, ta phải **đẩy (push) nó lên registry** và đặt tag sao cho truy vết được chính xác phiên bản nào đang chạy.

## 🎯 Mục tiêu

- Hiểu registry, repository, tag, digest là gì và quan hệ giữa chúng.
- So sánh Docker Hub, GitHub Container Registry (GHCR), AWS ECR và registry tự host.
- Xây dựng **chiến lược tag**: semver, git SHA, tránh `latest` khi deploy.
- Thành thạo `docker login`, `tag`, `push`, `pull`, ghim image bằng **digest**.
- Tự host registry bằng image `registry:2` (có volume, có xác thực cơ bản).

## 🧰 Chuẩn bị

- Docker Engine v25+ / Docker Desktop, đã có image `bookstore-api:1.0.0` từ [Bài 6](06-image-optimization.md).
- Tài khoản Docker Hub (miễn phí) và/hoặc tài khoản GitHub (để dùng GHCR).
- (Tuỳ chọn) AWS CLI v2 nếu muốn thử ECR.

```bash
docker version
docker image ls bookstore-api
```

## 📚 Lý thuyết

### Docker Hub, GHCR, AWS ECR, private registry

**Registry là gì?** Một server lưu trữ và phân phối image theo chuẩn **OCI Distribution Spec** (HTTP API). Khi bạn `docker pull postgres:16`, Docker thực chất gọi API của registry `docker.io`.

Các khái niệm:

```
registry host        namespace/repository        tag     digest
─────────────  ────────────────────────────  ───────  ──────────────────
ghcr.io       / myorg/bookstore-api         : 1.2.0   @sha256:9f86d0...
docker.io     / library/postgres            : 16
localhost:5000/ bookstore-api               : dev
```

- **Registry**: server (`docker.io`, `ghcr.io`, `123456789012.dkr.ecr.ap-southeast-1.amazonaws.com`).
- **Repository**: tập các phiên bản của một image (`myorg/bookstore-api`).
- **Tag**: nhãn **có thể di chuyển** (mutable) trỏ tới một manifest.
- **Digest**: hash SHA-256 của manifest, **bất biến** (immutable). Cùng digest = cùng nội dung tuyệt đối.

Nếu không ghi registry host, Docker mặc định dùng `docker.io`; nếu không ghi namespace với Docker Hub thì là `library/` (image chính thức). Nên `postgres:16` = `docker.io/library/postgres:16`.

So sánh các registry phổ biến:

| Registry | Địa chỉ | Xác thực | Điểm mạnh | Lưu ý |
|---------|---------|---------|-----------|-------|
| Docker Hub | `docker.io` | Username + Personal Access Token | Mặc định, nhiều image chính thức | Giới hạn pull (rate limit) cho tài khoản ẩn danh/miễn phí |
| GHCR | `ghcr.io` | GitHub PAT hoặc `GITHUB_TOKEN` trong Actions | Gắn liền repo GitHub, quyền theo org | Package mặc định private khi tạo lần đầu |
| AWS ECR | `<account>.dkr.ecr.<region>.amazonaws.com` | Token tạm thời qua IAM (`aws ecr get-login-password`) | Tích hợp ECS/EKS, IAM, scan, lifecycle policy | Phải tạo repository trước khi push |
| Google Artifact Registry | `<region>-docker.pkg.dev` | gcloud credential helper | Tích hợp GKE/Cloud Run | — |
| Tự host (`registry:2`, Harbor) | Tuỳ bạn | Tự cấu hình | Toàn quyền, mạng nội bộ | Tự lo TLS, backup, GC, bảo mật |

**Khi nào dùng gì?**
- Open-source, image công khai → Docker Hub hoặc GHCR.
- Code trên GitHub, CI bằng GitHub Actions → GHCR (dùng luôn `GITHUB_TOKEN`).
- Hạ tầng chạy trên AWS → ECR (pull nhanh trong cùng region, không cần lưu password).
- Môi trường air-gapped / yêu cầu compliance → Harbor hoặc `registry:2` nội bộ.

### Chiến lược tag: semver, git SHA, tránh `latest`

**Vấn đề của `latest`:** `latest` chỉ là một tag bình thường, được gán mặc định khi bạn không ghi tag. Nó **không** có nghĩa là "mới nhất". Hai server cùng chạy `bookstore-api:latest` có thể chạy hai phiên bản khác nhau tuỳ thời điểm pull, và rollback gần như không thể.

Chiến lược phổ biến: **gắn nhiều tag cho cùng một image**.

| Tag | Ví dụ | Mutable? | Dùng để |
|-----|-------|---------|---------|
| Semver đầy đủ | `1.4.2` | Không nên đổi | Release, deploy production |
| Semver rút gọn | `1.4`, `1` | Có (trỏ bản patch mới nhất) | Người dùng muốn nhận bản vá tự động |
| Git SHA | `sha-3f2a1bc` | Không | Truy vết chính xác commit; deploy từ CI |
| Branch | `main`, `develop` | Có | Môi trường dev/staging tự cập nhật |
| `latest` | `latest` | Có | Chỉ tiện cho local/demo |

```
            ┌──────────── cùng một image (digest sha256:9f86d0...) ────────────┐
  tags:     1.4.2        1.4         1          sha-3f2a1bc        latest
  (bất biến)  ✔                                   ✔
```

Quy tắc thực tế:
1. Production deploy bằng tag **bất biến** (`1.4.2` hoặc `sha-3f2a1bc`), tốt nhất là ghim **digest**.
2. Bật **tag immutability** nếu registry hỗ trợ (ECR có `imageTagMutability=IMMUTABLE`, Harbor có tag immutability rules).
3. Thêm OCI labels để truy vết ngược từ image về source:

```dockerfile
LABEL org.opencontainers.image.source="https://github.com/myorg/bookstore-api" \
      org.opencontainers.image.version="1.4.2" \
      org.opencontainers.image.revision="3f2a1bc"
```

> Trong [Bài 13](13-buildx-multiplatform-ci.md), action `docker/metadata-action` sẽ tự sinh các tag và label này từ git.

### `login`, `push`, `pull`, digest

#### Đăng nhập

```bash
# Docker Hub: dùng Personal Access Token thay vì mật khẩu
echo "$DOCKERHUB_TOKEN" | docker login -u myuser --password-stdin

# GHCR: token cần scope write:packages
echo "$GHCR_TOKEN" | docker login ghcr.io -u my-github-user --password-stdin

# AWS ECR: token tạm thời (hết hạn sau 12 giờ)
aws ecr get-login-password --region ap-southeast-1 \
  | docker login --username AWS --password-stdin 123456789012.dkr.ecr.ap-southeast-1.amazonaws.com

docker logout ghcr.io
```

Output mẫu:

```
Login Succeeded
```

> **Credential lưu ở đâu?** Mặc định trong `~/.docker/config.json`. Nếu không cấu hình **credential helper** (`credsStore`: `desktop`, `osxkeychain`, `wincred`, `pass`...), token được lưu dưới dạng **base64 — không phải mã hoá**. Docker sẽ cảnh báo `WARNING! Your password will be stored unencrypted`. Trên server CI, luôn `docker logout` sau khi xong hoặc dùng helper.

Ví dụ `~/.docker/config.json` dùng helper:

```json
{
  "credsStore": "desktop",
  "credHelpers": {
    "123456789012.dkr.ecr.ap-southeast-1.amazonaws.com": "ecr-login"
  }
}
```

(`ecr-login` là [amazon-ecr-credential-helper](https://github.com/awslabs/amazon-ecr-credential-helper), cần cài riêng.)

#### Tag và push

Image phải được đặt tên theo **địa chỉ registry** trước khi push:

```bash
docker tag bookstore-api:1.0.0 ghcr.io/myorg/bookstore-api:1.0.0
docker tag bookstore-api:1.0.0 ghcr.io/myorg/bookstore-api:sha-3f2a1bc

docker push ghcr.io/myorg/bookstore-api:1.0.0
docker push --all-tags ghcr.io/myorg/bookstore-api   # đẩy mọi tag của repository
```

Output mẫu:

```
The push refers to repository [ghcr.io/myorg/bookstore-api]
5f70bf18a086: Pushed
a3b5c80a4eba: Pushed
7c3b88808835: Layer already exists
1.0.0: digest: sha256:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08 size: 1786
```

Chú ý dòng `Layer already exists`: registry lưu theo **layer** (content-addressable), layer nào đã có thì không upload lại. Đây là lý do layer `dependencies` của Spring Boot nên tách riêng.

#### Pull và digest

```bash
docker pull ghcr.io/myorg/bookstore-api:1.0.0

# Xem digest của image đã pull
docker image ls --digests ghcr.io/myorg/bookstore-api
docker image inspect --format '{{index .RepoDigests 0}}' ghcr.io/myorg/bookstore-api:1.0.0

# Pull/chạy theo digest: đảm bảo đúng từng byte
docker pull ghcr.io/myorg/bookstore-api@sha256:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08
```

Output mẫu của `docker image ls --digests`:

```
REPOSITORY                    TAG     DIGEST                                                                    IMAGE ID       CREATED        SIZE
ghcr.io/myorg/bookstore-api   1.0.0   sha256:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08   2b7e9c1d4f3a   2 hours ago    312MB
```

> **Image ID ≠ digest.** Image ID là hash của image config (local), digest là hash của manifest trên registry. Image multi-platform có một **index digest** chung và mỗi platform có manifest digest riêng (xem [Bài 13](13-buildx-multiplatform-ci.md)).

Xem manifest trên registry mà không cần pull:

```bash
docker buildx imagetools inspect ghcr.io/myorg/bookstore-api:1.0.0
docker manifest inspect ghcr.io/myorg/bookstore-api:1.0.0   # lệnh cũ hơn, vẫn dùng được
```

Ghim digest trong Dockerfile và compose:

```dockerfile
FROM eclipse-temurin:21-jre@sha256:<digest>   # tag chỉ để đọc cho dễ, digest mới là thứ được dùng
```

```yaml
services:
  api:
    image: ghcr.io/myorg/bookstore-api:1.0.0@sha256:<digest>
```

### Tự host registry (`registry:2`)

**Khi nào?** Lab nội bộ, mạng không ra Internet, cache pull-through để tránh rate limit Docker Hub, hoặc làm registry tạm trong CI. Production nghiêm túc nên cân nhắc **Harbor** (có UI, RBAC, scan, replication) — Harbor cũng dùng distribution registry bên dưới.

> Image `registry` (dự án [distribution/distribution](https://github.com/distribution/distribution)) đã có bản v3; tag `registry:2` vẫn phổ biến và ổn định. Bài này dùng `registry:2`.

Chạy nhanh:

```bash
docker run -d --name registry -p 5000:5000 \
  -v registry-data:/var/lib/registry \
  --restart unless-stopped \
  registry:2
```

Docker coi `localhost:5000` (và `127.0.0.0/8`) là **insecure registry được phép** sẵn, nên push không cần TLS. Với host khác (ví dụ `192.168.1.10:5000`), bạn phải cấu hình TLS hoặc khai báo trong `/etc/docker/daemon.json`:

```json
{
  "insecure-registries": ["192.168.1.10:5000"]
}
```

(Chỉ dùng cho lab — HTTP không mã hoá.)

Registry có HTTP API để kiểm tra:

```bash
curl http://localhost:5000/v2/_catalog
# {"repositories":["bookstore-api"]}
curl http://localhost:5000/v2/bookstore-api/tags/list
# {"name":"bookstore-api","tags":["1.0.0","dev"]}
```

Bật xác thực htpasswd bằng compose (`compose.yaml`):

```yaml
services:
  registry:
    image: registry:2
    ports:
      - "5000:5000"
    environment:
      REGISTRY_AUTH: htpasswd
      REGISTRY_AUTH_HTPASSWD_REALM: "Registry Realm"
      REGISTRY_AUTH_HTPASSWD_PATH: /auth/htpasswd
      REGISTRY_STORAGE_DELETE_ENABLED: "true"
    volumes:
      - registry-data:/var/lib/registry
      - ./auth:/auth:ro
    restart: unless-stopped

volumes:
  registry-data:
```

Tạo file htpasswd (bcrypt là bắt buộc):

```bash
mkdir -p auth
docker run --rm --entrypoint htpasswd httpd:2 -Bbn admin S3cret! > auth/htpasswd
```

**Pull-through cache** cho Docker Hub (giảm rate limit):

```yaml
    environment:
      REGISTRY_PROXY_REMOTEURL: https://registry-1.docker.io
```

Rồi cấu hình daemon: `"registry-mirrors": ["http://my-mirror:5000"]` trong `daemon.json` (mirror chỉ áp dụng cho Docker Hub).

**Dọn dung lượng:** xoá tag qua API chỉ xoá tham chiếu; phải chạy garbage collection để giải phóng blob:

```bash
docker exec registry bin/registry garbage-collect /etc/docker/registry/config.yml
```

## 🧪 Thực hành (Lab)

**Mục tiêu:** dựng registry local, push `bookstore-api` với nhiều tag, chứng minh tag di động còn digest thì không.

**Bước 1 — Chạy registry:**

```bash
docker run -d --name registry -p 5000:5000 -v registry-data:/var/lib/registry registry:2
curl http://localhost:5000/v2/
```

Kết quả mong đợi: `{}` (HTTP 200).

**Bước 2 — Gắn tag theo chiến lược semver + SHA:**

```bash
GIT_SHA=$(git rev-parse --short HEAD)       # trong thư mục bookstore-api
docker tag bookstore-api:1.0.0 localhost:5000/bookstore-api:1.0.0
docker tag bookstore-api:1.0.0 localhost:5000/bookstore-api:sha-$GIT_SHA
docker image ls localhost:5000/bookstore-api
```

Kết quả: hai dòng, **cùng IMAGE ID**.

**Bước 3 — Push và ghi lại digest:**

```bash
docker push --all-tags localhost:5000/bookstore-api
curl -s http://localhost:5000/v2/bookstore-api/tags/list
```

Kết quả: `{"name":"bookstore-api","tags":["1.0.0","sha-3f2a1bc"]}` (SHA của bạn sẽ khác). Ghi lại dòng `digest: sha256:...` từ output push.

**Bước 4 — Mô phỏng "tag bị ghi đè":** sửa một dòng log trong `BookController`, build lại và push đè tag `1.0.0`:

```bash
docker build -t localhost:5000/bookstore-api:1.0.0 .
docker push localhost:5000/bookstore-api:1.0.0
```

Kết quả: digest **khác** bước 3. Ai deploy theo `:1.0.0` sẽ nhận bản mới mà không hay biết.

**Bước 5 — Pull theo digest cũ:**

```bash
docker image rm localhost:5000/bookstore-api:1.0.0
docker pull localhost:5000/bookstore-api@sha256:<digest-ở-bước-3>
docker run --rm -p 8080:8080 localhost:5000/bookstore-api@sha256:<digest-ở-bước-3>
```

Kết quả: chạy đúng bản cũ (log không có dòng bạn vừa sửa). Bài học: **digest mới là định danh tin cậy**.

**Bước 6 — Dọn dẹp:**

```bash
docker rm -f registry
docker volume rm registry-data
```

## ⚠️ Lỗi thường gặp & Best practices

- **`denied: requested access to the resource is denied`** → chưa `login`, sai namespace (push `bookstore-api:1.0` lên Docker Hub mà không có `myuser/`), hoặc token thiếu quyền (GHCR cần `write:packages`).
- **`http: server gave HTTP response to HTTPS client`** → registry không TLS và host không nằm trong `insecure-registries`.
- **`toomanyrequests: You have reached your pull rate limit`** → đăng nhập Docker Hub, dùng mirror/pull-through cache, hoặc chuyển image base sang registry khác.
- **ECR `no basic auth credentials`** → token ECR hết hạn (12 giờ); chạy lại `get-login-password` hoặc dùng `ecr-login` helper.
- **Deploy bằng `latest`** → không biết phiên bản, rollback khó, các node chạy lệch nhau.
- **Ghi đè tag release** → phá vỡ tính tái lập. Bật tag immutability.
- **Dùng mật khẩu thật để login** → dùng access token có scope tối thiểu, xoay vòng định kỳ.
- Best practice: production ghim **digest**; dùng tag semver + SHA; thêm OCI labels.
- Best practice: đặt **lifecycle/retention policy** (ECR lifecycle policy, GHCR cleanup) để registry không phình vô hạn.
- Best practice: tách repository theo môi trường hoặc dùng promotion (copy cùng digest từ `staging` sang `prod`) thay vì build lại.

## 💼 Câu hỏi phỏng vấn

1. Tag và digest khác nhau thế nào?
<details><summary>Đáp án</summary>

Tag là nhãn do người dùng đặt, có thể được gán lại cho image khác (mutable). Digest là SHA-256 của manifest, được tính từ nội dung nên bất biến: cùng digest đảm bảo cùng nội dung. Deploy production nên ghim digest (hoặc ít nhất là tag bất biến) để tái lập và chống bị thay image.
</details>

2. Tại sao không nên deploy bằng tag `latest`?
<details><summary>Đáp án</summary>

`latest` chỉ là tag mặc định, không đảm bảo là bản mới nhất. Nó mutable nên các node pull ở thời điểm khác nhau có thể chạy phiên bản khác nhau; không biết đang chạy commit nào; rollback không có "bản trước" rõ ràng; Kubernetes với `latest` mặc định `imagePullPolicy: Always` gây pull thừa.
</details>

3. Image ID và digest khác nhau ra sao?
<details><summary>Đáp án</summary>

Image ID là hash của file config image (cục bộ, không phụ thuộc registry). Digest (RepoDigest) là hash của manifest được lưu trên registry. Cùng image push lên hai registry vẫn có cùng digest nếu manifest giống nhau; image multi-platform có index digest khác với từng manifest digest con.
</details>

4. Khi push, tại sao có layer báo `Layer already exists`?
<details><summary>Đáp án</summary>

Registry lưu blob theo hash nội dung (content-addressable). Trước khi upload, client hỏi registry đã có blob đó chưa; nếu có thì bỏ qua. Vì vậy tách layer ít thay đổi (base image, dependencies) giúp push/pull nhanh và tiết kiệm dung lượng.
</details>

5. Docker lưu credential sau `docker login` ở đâu và có an toàn không?
<details><summary>Đáp án</summary>

Trong `~/.docker/config.json`. Nếu không có credential helper, token được mã hoá base64 (không phải encryption) — ai đọc được file là lấy được. Nên dùng credential store (`desktop`, `osxkeychain`, `wincred`, `pass`) hoặc credential helper như `ecr-login`, và dùng access token có phạm vi hẹp thay vì mật khẩu.
</details>

6. So sánh GHCR và ECR khi chọn registry cho dự án.
<details><summary>Đáp án</summary>

GHCR: gắn với GitHub, xác thực bằng `GITHUB_TOKEN` trong Actions, quyền theo repo/org, phù hợp dự án trên GitHub. ECR: xác thực qua IAM (token tạm), không lưu password lâu dài, tích hợp ECS/EKS, có lifecycle policy, scan, tag immutability, pull nhanh trong cùng region. Chọn theo nơi chạy workload và nơi quản lý quyền.
</details>

7. Muốn tránh rate limit Docker Hub trong công ty bạn làm gì?
<details><summary>Đáp án</summary>

Đăng nhập (giới hạn cao hơn ẩn danh), dựng pull-through cache (`registry:2` với `REGISTRY_PROXY_REMOTEURL` hoặc Harbor proxy cache) và khai báo `registry-mirrors`, hoặc mirror các base image cần dùng sang registry nội bộ/ECR/GHCR.
</details>

8. Xoá tag trong `registry:2` có giải phóng dung lượng không?
<details><summary>Đáp án</summary>

Không ngay. Xoá manifest (cần `REGISTRY_STORAGE_DELETE_ENABLED=true`) chỉ bỏ tham chiếu; blob vẫn trên đĩa đến khi chạy `registry garbage-collect`. GC nên chạy khi registry ở chế độ read-only hoặc không có push để tránh hỏng dữ liệu.
</details>

## 🏋️ Bài tập

**Cơ bản**
- Tạo Personal Access Token trên Docker Hub, login bằng `--password-stdin`, push `bookstore-api` thành `myuser/bookstore-api:1.0.0`. Xem digest trên giao diện Docker Hub và so sánh với `docker image ls --digests`.

**Trung bình**
- Push cùng image lên GHCR với ba tag: `1.0.0`, `1.0`, `sha-<git short sha>`. Dùng `docker buildx imagetools inspect` chứng minh ba tag cùng digest.
- Sửa `compose.yaml` của Bài 7 để service `api` dùng image từ GHCR ghim theo digest.

**Nâng cao**
- Dựng `registry:2` có htpasswd + TLS (chứng chỉ tự ký, mount vào `/certs`, đặt `REGISTRY_HTTP_TLS_CERTIFICATE` và `REGISTRY_HTTP_TLS_KEY`), cài CA vào `/etc/docker/certs.d/<host>:5000/ca.crt` trên một máy khác và push thành công.
- Dựng pull-through cache cho Docker Hub, cấu hình `registry-mirrors`, pull `postgres:16` hai lần và quan sát `/v2/_catalog` của mirror.

## 🔗 Tài liệu tham khảo

- [Docker Docs – Registry overview](https://docs.docker.com/registry/)
- [Docker Docs – `docker login`](https://docs.docker.com/reference/cli/docker/login/)
- [Docker Docs – `docker image push`](https://docs.docker.com/reference/cli/docker/image/push/)
- [Docker Docs – Docker Hub usage and limits](https://docs.docker.com/docker-hub/usage/)
- [GitHub Docs – Working with the Container registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)
- [AWS – Amazon ECR User Guide](https://docs.aws.amazon.com/AmazonECR/latest/userguide/what-is-ecr.html)
- [distribution/distribution (registry)](https://github.com/distribution/distribution)
- [amazon-ecr-credential-helper](https://github.com/awslabs/amazon-ecr-credential-helper)
- [OCI Image Spec – Annotations](https://github.com/opencontainers/image-spec/blob/main/annotations.md)
