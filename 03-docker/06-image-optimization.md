# Bài 6: Image Optimization & Multi-stage ⭐

> Giai đoạn 3: Docker · Cấp độ: 🟡 Trung cấp · [← Bài trước](05-networking.md) · [Roadmap](ROADMAP.md) · [Bài sau →](07-docker-compose.md)

> **Bối cảnh:** ở Bài 3, bookstore-api được build JAR **trên máy** rồi mới `COPY` vào image — CI phải cài sẵn JDK/Maven, mỗi máy build có thể ra kết quả khác. Nếu build ngay trong một image có JDK + Maven thì image cuối lại chứa cả công cụ build, nặng gần 1 GB. Bài này giải quyết cả hai bằng **multi-stage build**, chọn **base image** hợp lý, tối ưu **layer cache**, dùng **BuildKit cache/secret mount**, và **phân tích** image để biết dung lượng đang đi đâu.

## 🎯 Mục tiêu

- Viết **multi-stage Dockerfile** cho bookstore-api (Java), hello-node (Node.js) và frontend tĩnh (Nginx).
- Chọn base image phù hợp: **full / slim / alpine / distroless / scratch**, hiểu đánh đổi.
- Sắp xếp layer để **tận dụng cache** tối đa.
- Dùng **BuildKit**: `RUN --mount=type=cache` (tăng tốc tải dependency) và `RUN --mount=type=secret` (dùng secret lúc build mà không lọt vào image).
- Phân tích image bằng `docker history`, `docker image inspect`, **dive**.

## 🧰 Chuẩn bị

- Docker Engine 25+ / Docker Desktop gần đây (BuildKit mặc định).
- Project **bookstore-api** (Maven, `pom.xml` có `<finalName>bookstore-api</finalName>` như Giai đoạn 2) — **không cần** cài JDK/Maven trên máy vì sẽ build trong container.
- Thư mục `hello-node` từ Bài 3.
- (Tuỳ chọn) Công cụ **dive** — chạy bằng Docker, không cần cài.

## 📚 Lý thuyết

### Multi-stage build

**Ý tưởng:** một Dockerfile có **nhiều `FROM`**, mỗi `FROM` mở một **stage**. Stage trước làm việc nặng (cài công cụ, compile, test); stage cuối chỉ `COPY --from=<stage>` **đúng những artifact cần để chạy**. Mọi thứ của stage trung gian (JDK, Maven, `~/.m2`, source code) **không** nằm trong image cuối.

```
  Stage "build" (maven + JDK, ~ hàng trăm MB)          Stage "runtime" (JRE alpine)
 ┌──────────────────────────────────────────┐        ┌───────────────────────────────┐
 │ pom.xml, src/, ~/.m2, mvn, javac          │        │ app.jar                       │
 │   └─▶ target/bookstore-api.jar ───────────┼──COPY──▶ JRE                          │
 └──────────────────────────────────────────┘ --from └───────────────────────────────┘
          bị bỏ lại, không push                              image cuối được push
```

#### bookstore-api (Java / Maven)

```dockerfile
# syntax=docker/dockerfile:1

############ Stage 1: build ############
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /src

# 1) Chỉ copy pom.xml trước → layer dependency được cache khi chỉ sửa code
COPY pom.xml .
RUN --mount=type=cache,target=/root/.m2 \
    mvn -B -q dependency:go-offline

# 2) Copy source và build
COPY src ./src
RUN --mount=type=cache,target=/root/.m2 \
    mvn -B -q package -DskipTests

############ Stage 2: runtime ############
FROM eclipse-temurin:21-jre-alpine AS runtime
WORKDIR /app
RUN addgroup -S app && adduser -S -G app app
COPY --from=build /src/target/bookstore-api.jar app.jar
USER app
EXPOSE 8080
HEALTHCHECK --interval=15s --timeout=3s --start-period=60s --retries=3 \
  CMD wget -qO- http://localhost:8080/actuator/health || exit 1
ENTRYPOINT ["java", "-jar", "app.jar"]
```

```bash
docker build -t bookstore-api:1.1.0 .
docker build --target build -t bookstore-api:build .   # chỉ build tới stage "build" (debug, chạy test...)
```

Ghi chú:
- `dependency:go-offline` không phải lúc nào cũng tải **mọi** plugin/dependency (một số được resolve muộn), nhưng tải phần lớn → bước `package` sau nhanh hơn. Nhờ cache mount, phần còn thiếu cũng chỉ tải một lần.
- BuildKit chỉ build những stage **cần thiết** cho target; stage không được tham chiếu sẽ bị bỏ qua, các stage độc lập được build **song song**.
- Có thể `COPY --from=<image>` từ một image bất kỳ, ví dụ `COPY --from=busybox:1.36 /bin/busybox /busybox`.

**Biến thể layered JAR** (Spring Boot 3.3+, dùng `jarmode=tools`): tách JAR thành các thư mục `dependencies`, `spring-boot-loader`, `snapshot-dependencies`, `application` → mỗi thư mục một layer; sửa code chỉ thay layer `application` (vài trăm KB) thay vì cả JAR (vài chục MB). Bài 12 sẽ đi sâu; khung cơ bản:

```dockerfile
FROM eclipse-temurin:21-jre-alpine AS extract
WORKDIR /x
COPY --from=build /src/target/bookstore-api.jar app.jar
RUN java -Djarmode=tools -jar app.jar extract --layers --launcher --destination extracted

FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
RUN addgroup -S app && adduser -S -G app app
COPY --from=extract /x/extracted/dependencies/ ./
COPY --from=extract /x/extracted/spring-boot-loader/ ./
COPY --from=extract /x/extracted/snapshot-dependencies/ ./
COPY --from=extract /x/extracted/application/ ./
USER app
ENTRYPOINT ["java", "org.springframework.boot.loader.launch.JarLauncher"]
```

> Spring Boot **3.2 trở về trước** chưa có `jarmode=tools`; dùng cú pháp cũ `java -Djarmode=layertools -jar app.jar extract`. Launcher class `org.springframework.boot.loader.launch.JarLauncher` có từ Boot 3.2; Boot 2.x đến 3.1 dùng `org.springframework.boot.loader.JarLauncher`. Kiểm tra đúng phiên bản Spring Boot của bạn.

#### hello-node (Node.js) — runtime distroless

```dockerfile
# syntax=docker/dockerfile:1
FROM node:22-bookworm-slim AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm \
    npm ci --omit=dev

FROM gcr.io/distroless/nodejs22-debian12:nonroot
WORKDIR /app
ENV NODE_ENV=production
COPY --from=deps /app/node_modules ./node_modules
COPY package.json server.js ./
EXPOSE 3000
# distroless không có shell/wget → healthcheck bằng chính node (exec form)
HEALTHCHECK --interval=15s --timeout=3s --retries=3 \
  CMD ["/nodejs/bin/node", "-e", "require('http').get('http://localhost:3000/health', r => process.exit(r.statusCode === 200 ? 0 : 1)).on('error', () => process.exit(1))"]
CMD ["server.js"]
```

- Image distroless Node có sẵn `ENTRYPOINT ["/nodejs/bin/node"]` → `CMD` chỉ cần tên file.
- Tag `:nonroot` chạy bằng user `nonroot` (UID 65532).
- Stage `deps` dùng `bookworm-slim` (Debian, **glibc**) để khớp với runtime distroless Debian 12. Nếu build bằng `node:22-alpine` (**musl**) rồi copy sang image glibc, các **native module** (bcrypt, sharp...) sẽ lỗi.

#### Frontend tĩnh — build bằng Node, phục vụ bằng Nginx

```dockerfile
# syntax=docker/dockerfile:1
FROM node:22-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN --mount=type=cache,target=/root/.npm npm ci
COPY . .
RUN npm run build              # ví dụ Vite/React → /app/dist

FROM nginx:1.27-alpine
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/dist /usr/share/nginx/html
```

Image cuối chỉ có Nginx + file HTML/JS/CSS, không có Node và `node_modules`.

### Chọn base image: full / slim / alpine / distroless / scratch

| Loại | Ví dụ | Kích thước (tương đối) | Có shell / package manager | Ưu | Nhược |
|------|-------|------------------------|----------------------------|----|-------|
| **Full** | `node:22`, `maven:3.9-eclipse-temurin-21`, `eclipse-temurin:21-jdk` | Lớn nhất (hàng trăm MB → ~1GB) | ✅ / ✅ | Đầy đủ công cụ, dễ build native module | Nặng, nhiều CVE |
| **Slim** | `node:22-bookworm-slim`, `python:3.13-slim` | Trung bình | ✅ / ✅ | glibc, tương thích cao, nhỏ hơn nhiều | Vẫn có shell, apt |
| **Alpine** | `node:22-alpine`, `eclipse-temurin:21-jre-alpine` | Nhỏ | ✅ (BusyBox `sh`) / ✅ (`apk`) | Rất nhỏ, ít package | **musl libc**: khác biệt với glibc (native lib, DNS, hiệu năng một số workload) |
| **Distroless** | `gcr.io/distroless/java21-debian12`, `.../nodejs22-debian12` | Nhỏ | ❌ / ❌ | Chỉ runtime + thư viện cần thiết, bề mặt tấn công nhỏ, có biến thể `:nonroot` | Khó debug (không shell), healthcheck phải tự viết |
| **Scratch** | `scratch` | ~0 (chỉ binary của bạn) | ❌ / ❌ | Nhỏ nhất | Chỉ cho **binary tĩnh** (Go, Rust); phải tự thêm CA cert, timezone, user |

Với Java, quan trọng nhất là **JRE thay vì JDK** ở runtime: JDK chứa `javac`, `jshell`, công cụ debug không cần lúc chạy. (Tuỳ chọn nâng cao: `jlink` tạo JRE tối giản chỉ gồm module cần dùng.)

Ví dụ `scratch` cho một binary Go (minh hoạ đa ngôn ngữ):

```dockerfile
FROM golang:1.23 AS build
WORKDIR /src
COPY . .
RUN CGO_ENABLED=0 go build -o /out/app .

FROM scratch
COPY --from=build /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/
COPY --from=build /out/app /app
USER 65532:65532
ENTRYPOINT ["/app"]
```

**Cách chọn:**
1. Bắt đầu với **image chính thức** (Docker Official Images / Verified Publisher) và **tag cụ thể**.
2. Production: ưu tiên **slim** hoặc **distroless**; **alpine** nếu team quen và app không phụ thuộc glibc.
3. Ghim phiên bản (ví dụ `21-jre-alpine`, `22-bookworm-slim`); cập nhật base image định kỳ để nhận bản vá bảo mật (`docker build --pull`).

> Kích thước image thay đổi theo từng bản phát hành; luôn tự đo bằng `docker images` thay vì tin con số cố định.

### Sắp xếp layer để tận dụng cache

Nhắc lại quy tắc (Bài 3): một bước miss cache → **mọi bước sau** chạy lại. Các kỹ thuật:

| Kỹ thuật | Ví dụ |
|---------|-------|
| Copy **manifest dependency** trước source | `COPY pom.xml .` → `mvn dependency:go-offline` → `COPY src` |
| Gộp lệnh liên quan, dọn rác **trong cùng** `RUN` | `apt-get update && apt-get install ... && rm -rf /var/lib/apt/lists/*` |
| Cài package hệ thống **trước** dependency ứng dụng | Package hệ thống hầu như không đổi |
| Tách layer theo tần suất thay đổi | Layered JAR: dependencies → loader → snapshot → application |
| `.dockerignore` chặt | Tránh `COPY . .` miss cache vì `.git`, `target/`, log thay đổi |
| `ARG` thay đổi thường xuyên đặt **càng muộn càng tốt** | `ARG GIT_SHA` ngay trước `LABEL` cuối cùng |
| `COPY --link` (Dockerfile 1.4+) | Layer copy độc lập với layer trước → rebase base image không phải copy lại |

Ví dụ `ARG` đặt sai chỗ:

```dockerfile
# ❌ GIT_SHA đổi mỗi commit → mọi RUN phía sau miss cache
ARG GIT_SHA
RUN apt-get update && apt-get install -y ...
# ✅ Đặt ở cuối
RUN apt-get update && apt-get install -y ...
ARG GIT_SHA
LABEL org.opencontainers.image.revision=$GIT_SHA
```

> Lưu ý: khi giá trị `ARG` thay đổi, cache miss xảy ra ở **lần sử dụng đầu tiên**, không phải ở dòng khai báo. Nhưng mọi `RUN` phía sau một `ARG` đều **ngầm** dùng nó (như biến môi trường), nên `RUN` đầu tiên sau `ARG` sẽ miss — kéo theo mọi bước sau. Đặt `ARG` hay đổi ở cuối là cách an toàn.

**Giảm số và kích thước layer:**
- Không cần ép mọi thứ vào một `RUN` khổng lồ — ưu tiên **cache tốt** và **dễ đọc**; multi-stage đã loại bỏ phần lớn rác.
- Xoá file ở layer sau **không** giảm kích thước layer trước. Muốn file tạm không vào image: tạo và xoá **trong cùng `RUN`**, hoặc ở stage build.

### BuildKit: cache mount, secret mount

BuildKit là build engine mặc định của Docker (Engine 23+, Docker Desktop). Nó hỗ trợ `RUN --mount=...` — mount tạm thời **chỉ trong lúc chạy lệnh RUN**, không nằm trong layer.

#### Cache mount — tái sử dụng thư mục cache giữa các lần build

```dockerfile
# Maven
RUN --mount=type=cache,target=/root/.m2 mvn -B package -DskipTests
# Gradle
RUN --mount=type=cache,target=/root/.gradle ./gradlew bootJar --no-daemon
# npm
RUN --mount=type=cache,target=/root/.npm npm ci
# apt (Debian/Ubuntu) – cần bỏ file docker-clean để apt giữ lại cache
RUN rm -f /etc/apt/apt.conf.d/docker-clean
RUN --mount=type=cache,target=/var/cache/apt,sharing=locked \
    --mount=type=cache,target=/var/lib/apt,sharing=locked \
    apt-get update && apt-get install -y --no-install-recommends curl
```

- Khác với layer cache (all-or-nothing): khi `pom.xml` đổi một dependency, layer cache miss nhưng **cache mount vẫn còn** → Maven chỉ tải phần mới.
- Cache mount nằm trên builder (máy build), **không** vào image, không push lên registry.
- `sharing=locked` tránh hai build song song cùng ghi (apt cần khoá).
- Trong CI, runner thường mới tinh → cache mount trống; cần chiến lược cache khác (Bài 13).
- Xoá: `docker builder prune`.

#### Secret mount — dùng secret lúc build mà không để lại dấu vết

Use case: token tải package private (npm registry, Maven repo nội bộ), credential tải file.

```dockerfile
# npm private registry
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc \
    npm ci

# Maven settings.xml chứa password của repo nội bộ (mặc định mount ở /run/secrets/<id>)
RUN --mount=type=secret,id=maven_settings \
    --mount=type=cache,target=/root/.m2 \
    mvn -B -s /run/secrets/maven_settings package -DskipTests
```

```bash
docker build --secret id=npmrc,src=$HOME/.npmrc -t hello-node:secure .
docker build --secret id=maven_settings,src=$HOME/.m2/settings.xml -t bookstore-api:secure .
docker build --secret id=api_token,env=API_TOKEN -t demo .        # lấy giá trị từ biến môi trường
```

- Secret chỉ tồn tại trong RUN đó, **không** có trong layer, history hay metadata.
- Thêm `required=true` để build lỗi khi thiếu secret: `--mount=type=secret,id=npmrc,required=true`.
- Dockerfile frontend bản mới còn hỗ trợ mount secret thành **biến môi trường**: `--mount=type=secret,id=API_TOKEN,env=API_TOKEN` (cần Dockerfile 1.10+, dùng `# syntax=docker/dockerfile:1` là có).

| Cách | Lộ trong image? |
|------|----------------|
| `ARG TOKEN` + `--build-arg TOKEN=...` | ⚠️ Có thể lộ qua `docker history` / metadata |
| `COPY .npmrc` rồi `RUN rm .npmrc` | ⚠️ **Có** — vẫn nằm trong layer của `COPY` |
| `RUN --mount=type=secret` | ✅ Không |

(Chi tiết về quản lý secret lúc **chạy**: Bài 9.)

Các loại mount khác: `type=bind` (mount file từ context/stage khác mà không tạo layer), `type=ssh` (forward SSH agent để clone repo private).

### Phân tích image (`docker history`, dive)

#### `docker images`, `docker image inspect`

```bash
docker images bookstore-api
docker image inspect -f '{{.Size}}' bookstore-api:1.1.0            # bytes
docker image inspect -f '{{json .Config.User}} {{json .Config.Entrypoint}}' bookstore-api:1.1.0
docker image inspect -f '{{len .RootFS.Layers}} layers' bookstore-api:1.1.0
```

#### `docker history` — layer nào tạo bởi lệnh nào, nặng bao nhiêu

```bash
docker history bookstore-api:1.1.0
docker history --no-trunc --format '{{.Size}}\t{{.CreatedBy}}' bookstore-api:1.1.0
```

Output mẫu (rút gọn):

```
IMAGE          CREATED         CREATED BY                                        SIZE
4f3e2d1c0b9a   2 minutes ago   ENTRYPOINT ["java" "-jar" "app.jar"]              0B
<missing>      2 minutes ago   USER app                                          0B
<missing>      2 minutes ago   COPY /src/target/bookstore-api.jar app.jar # b…   ~50MB
<missing>      2 minutes ago   RUN /bin/sh -c addgroup -S app && adduser -S …    ~5kB
<missing>      2 minutes ago   WORKDIR /app                                      0B
<missing>      10 days ago     ... (các layer của eclipse-temurin:21-jre-alpine)
```

Với multi-stage, history chỉ hiển thị layer của **stage cuối** — các bước Maven không xuất hiện.

#### dive — duyệt từng layer, tìm file lãng phí

[dive](https://github.com/wagoodman/dive) hiển thị cây file của từng layer và chấm điểm "efficiency" (dung lượng bị lãng phí do file bị ghi đè/xoá ở layer sau).

```bash
# Chạy dive bằng Docker (Linux / WSL2 / Docker Desktop)
docker run --rm -it -v /var/run/docker.sock:/var/run/docker.sock \
  wagoodman/dive:latest bookstore-api:1.1.0

# Chế độ CI: không giao diện, fail nếu hiệu quả thấp
docker run --rm -e CI=true -v /var/run/docker.sock:/var/run/docker.sock \
  wagoodman/dive:latest bookstore-api:1.1.0 --lowestEfficiency=0.95
```

Trong dive: `Tab` chuyển giữa danh sách layer và cây file; thanh phím tắt ở cuối màn hình liệt kê các bộ lọc (ẩn/hiện file thêm, sửa, xoá, không đổi).

Công cụ khác: `docker scout quickview` / `docker scout cves` (lỗ hổng, Bài 11), `docker buildx du` (dung lượng build cache), `docker system df -v`.

## 🧪 Thực hành (Lab)

**Mục tiêu lab:** so sánh image "ngây thơ" và image multi-stage cho bookstore-api; đo hiệu quả cache mount; chuyển hello-node sang distroless; chứng minh secret mount không lộ secret.

**Bước 1 — Image "ngây thơ" (một stage, chứa cả Maven + JDK)**

Trong thư mục bookstore-api, tạo `Dockerfile.naive`:

```dockerfile
FROM maven:3.9-eclipse-temurin-21
WORKDIR /src
COPY . .
RUN mvn -B -q package -DskipTests
EXPOSE 8080
CMD ["java", "-jar", "target/bookstore-api.jar"]
```

`.dockerignore`:

```gitignore
.git
.idea
target
*.iml
.env
```

```bash
docker build -f Dockerfile.naive -t bookstore-api:naive .
```

**Bước 2 — Image multi-stage**

Tạo `Dockerfile` như mẫu **bookstore-api** ở phần Multi-stage build.

```bash
docker build -t bookstore-api:multi .
docker images bookstore-api
```

Kết quả mong đợi: `bookstore-api:multi` nhỏ hơn `naive` **nhiều lần** (naive chứa Maven, JDK, `~/.m2` với toàn bộ dependency, source code). Ghi lại hai con số.

**Bước 3 — So sánh nội dung**

```bash
docker run --rm --entrypoint sh bookstore-api:naive -c "which mvn javac; du -sh /root/.m2"
docker run --rm --entrypoint sh bookstore-api:multi -c "which mvn javac; ls -la /app; id app"
```

Kết quả mong đợi: image naive có `mvn`, `javac`, `.m2` vài trăm MB; image multi không có `mvn`/`javac`, `/app` chỉ có `app.jar`.

**Bước 4 — Đo hiệu quả của cache mount**

1. Sửa một dòng trong một class Java → `docker build -t bookstore-api:multi .` → ghi thời gian: bước `dependency:go-offline` là `CACHED`, chỉ `package` chạy lại.
2. Thêm một dependency mới vào `pom.xml` (ví dụ `org.apache.commons:commons-lang3`) → build lại. Bước `dependency:go-offline` chạy lại nhưng **chỉ tải dependency mới** (nhờ cache mount `/root/.m2`), xem bằng `--progress=plain`:

```bash
docker build --progress=plain -t bookstore-api:multi . 2>&1 | grep -i "Downloaded" | head
```

3. So sánh: xoá cache `docker builder prune -f` rồi build lại → mọi dependency phải tải lại, thời gian tăng rõ rệt.

**Bước 5 — hello-node trên distroless**

Trong `hello-node`, tạo `Dockerfile.distroless` như mẫu, rồi:

```bash
docker build -f Dockerfile.distroless -t hello-node:distroless .
docker images hello-node
docker run -d --name hello-dl -p 3000:3000 hello-node:distroless
curl -s http://localhost:3000/health
docker exec hello-dl sh
```

Kết quả mong đợi: `{"status":"UP"}`; `docker exec ... sh` báo lỗi kiểu `exec: "sh": executable file not found in $PATH` (distroless không có shell); sau ~15s `docker ps` hiện `(healthy)`. So sánh kích thước với `hello-node:1.0.0` (alpine, Bài 3).

**Bước 6 — Secret mount không lộ secret**

Tạo `Dockerfile.secret`:

```dockerfile
# syntax=docker/dockerfile:1
FROM alpine:3.20
ARG LEAKY_TOKEN
RUN echo "dùng token qua ARG (xấu)" && test -n "$LEAKY_TOKEN"
RUN --mount=type=secret,id=api_token,required=true \
    echo "độ dài secret: $(wc -c < /run/secrets/api_token)"
```

```bash
echo -n "s3cr3t-token-123" > token.txt
docker build -f Dockerfile.secret --build-arg LEAKY_TOKEN=s3cr3t-token-123 \
  --secret id=api_token,src=token.txt --progress=plain -t secret-demo .
docker history --no-trunc secret-demo | grep -c "s3cr3t" || true
docker image inspect secret-demo | grep -c "s3cr3t" || true
rm token.txt
```

Quan sát: build in `độ dài secret: 16`. Kiểm tra kết quả `grep` — nếu giá trị của `LEAKY_TOKEN` xuất hiện trong history/metadata, bạn đã thấy tận mắt vì sao **không dùng ARG cho secret**. Giá trị secret mount không bao giờ xuất hiện. (Với Dockerfile frontend/Buildx đủ mới, build còn có thể in cảnh báo build check `SecretsUsedInArgOrEnv` cho các ARG/ENV có tên giống secret như `*_TOKEN`, `*_PASSWORD`.)

**Bước 7 — Phân tích bằng history và dive**

```bash
docker history bookstore-api:multi
docker run --rm -it -v /var/run/docker.sock:/var/run/docker.sock wagoodman/dive:latest bookstore-api:naive
```

Trong dive, tìm layer lớn nhất của image naive và giải thích nó chứa gì (gợi ý: `/root/.m2` và `/src/target`).

**Dọn dẹp**

```bash
docker rm -f hello-dl
docker image rm bookstore-api:naive secret-demo
```

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Nguyên nhân | Cách xử lý |
|-----|-------------|-----------|
| `COPY --from=build ... not found` | Sai đường dẫn artifact (tên JAR có version, `finalName` khác) | Kiểm tra bằng `docker build --target build` rồi `docker run --rm ... ls target` |
| Native module lỗi `Error relocating` / `GLIBC not found` | Build trên alpine (musl), chạy trên glibc hoặc ngược lại | Stage build và runtime cùng họ libc |
| Distroless: healthcheck/entrypoint shell form không chạy | Không có `/bin/sh` | Exec form, healthcheck bằng chính runtime |
| Build luôn tải lại toàn bộ dependency | Copy source trước manifest, không có cache mount | Sắp xếp lại layer, thêm `--mount=type=cache` |
| `the --mount option requires BuildKit` | Builder cũ (`DOCKER_BUILDKIT=0`) | Bật BuildKit (mặc định từ Engine 23) |
| Secret lộ trong image | Dùng `ARG`/`ENV`/`COPY` rồi xoá | `RUN --mount=type=secret` |
| Image vẫn to dù multi-stage | Copy cả thư mục build thay vì artifact; base runtime là JDK/full | Copy đúng file cần, dùng JRE/slim/distroless |
| Khó debug image distroless | Không có shell | Dùng tag `:debug` của distroless (có BusyBox) cho môi trường dev, `docker debug` (Bài 10), hoặc netshoot (Bài 5) |

**Best practices:**
- Luôn **multi-stage** cho ngôn ngữ cần compile/build (Java, Go, frontend). Stage runtime chỉ chứa artifact + runtime.
- Base image: chính thức, tag cụ thể, **JRE không phải JDK**, ưu tiên slim/distroless cho production, rebuild định kỳ với `--pull`.
- Thứ tự layer: base → package hệ thống → manifest dependency → dependency → source → build → metadata hay đổi (`ARG GIT_SHA`, `LABEL`).
- Dùng **cache mount** cho package manager; **secret mount** cho credential.
- Theo dõi kích thước image trong CI (dive CI mode, so sánh với lần build trước); quét lỗ hổng (Bài 11).
- Thêm label OCI chuẩn: `org.opencontainers.image.source`, `.revision`, `.version`.

## 💼 Câu hỏi phỏng vấn

1. Multi-stage build là gì và lợi ích?
<details><summary>Đáp án</summary>

Dockerfile nhiều `FROM`, mỗi `FROM` là một stage; stage cuối chỉ copy artifact cần thiết từ stage trước bằng `COPY --from`. Lợi ích: image cuối nhỏ (không có compiler, công cụ build, source), an toàn hơn (ít package, ít CVE), build tái lập được không cần cài toolchain trên máy build, một Dockerfile thay cho script build riêng; stage độc lập build song song, có thể build target trung gian (`--target`) cho test.
</details>

2. So sánh alpine, slim, distroless, scratch.
<details><summary>Đáp án</summary>

Alpine: rất nhỏ, có `sh`/`apk`, dùng musl libc (có thể gây vấn đề tương thích native lib). Slim: Debian rút gọn, glibc, tương thích tốt, lớn hơn alpine một chút. Distroless: chỉ runtime và thư viện cần thiết, không shell/package manager, bề mặt tấn công nhỏ nhưng khó debug. Scratch: rỗng hoàn toàn, chỉ dùng cho binary tĩnh (Go/Rust), phải tự thêm CA cert/user.
</details>

3. Tại sao image Java nên dùng JRE thay vì JDK ở runtime?
<details><summary>Đáp án</summary>

Lúc chạy chỉ cần JVM và thư viện chuẩn; JDK thêm compiler (`javac`), công cụ dev (`jshell`, `jdeps`...) làm image to hơn và tăng bề mặt tấn công. Có thể tối ưu thêm bằng `jlink` tạo runtime chỉ chứa module cần dùng.
</details>

4. Cache mount khác layer cache thế nào?
<details><summary>Đáp án</summary>

Layer cache là all-or-nothing theo bước: input thay đổi thì bước đó chạy lại từ đầu. Cache mount (`RUN --mount=type=cache`) là thư mục bền vững trên builder được mount vào mỗi lần chạy lệnh; khi layer cache miss, package manager vẫn dùng lại các file đã tải → chỉ tải phần mới. Cache mount không nằm trong image.
</details>

5. Làm sao dùng token private registry lúc build mà không lộ trong image?
<details><summary>Đáp án</summary>

Dùng BuildKit secret: `RUN --mount=type=secret,id=npmrc,target=/root/.npmrc npm ci` và `docker build --secret id=npmrc,src=$HOME/.npmrc`. Secret chỉ mount trong lệnh RUN đó, không được ghi vào layer/history. Không dùng `ARG`/`ENV`/`COPY` rồi xoá vì vẫn để lại dấu vết.
</details>

6. Xoá file trong một `RUN` sau có làm image nhỏ đi không? Vì sao?
<details><summary>Đáp án</summary>

Không. Layer là bất biến và cộng dồn; xoá ở layer sau chỉ tạo "whiteout" che file, dữ liệu vẫn nằm trong layer trước và vẫn được tải về. Phải tạo và xoá trong cùng một `RUN`, hoặc làm ở stage build rồi chỉ copy kết quả.
</details>

7. Làm sao biết image nặng vì đâu?
<details><summary>Đáp án</summary>

`docker history` (size từng layer và lệnh tạo ra nó), `docker image inspect` (config, số layer), dive (duyệt cây file từng layer, phát hiện file trùng/bị xoá ở layer sau, điểm efficiency), `docker scout` để xem package và lỗ hổng.
</details>

8. Build trên alpine rồi copy `node_modules` sang image Debian có vấn đề gì?
<details><summary>Đáp án</summary>

Native module được biên dịch cho musl libc (alpine) sẽ không chạy trên glibc (Debian/distroless) và ngược lại, gây lỗi lúc load module. Stage build và runtime phải cùng họ libc và cùng kiến trúc CPU.
</details>

9. Đặt `ARG GIT_SHA` ở đầu Dockerfile ảnh hưởng gì?
<details><summary>Đáp án</summary>

Giá trị đổi mỗi commit; ARG được đưa vào môi trường các `RUN` phía sau nên chúng miss cache → rebuild toàn bộ mỗi lần. Đặt ARG hay đổi ở cuối, ngay trước instruction dùng nó (thường là `LABEL`).
</details>

## 🏋️ Bài tập

**Cơ bản**
- Viết multi-stage Dockerfile cho bookstore-api như bài, so sánh kích thước với image "ngây thơ"; ghi bảng: tên tag, kích thước, số layer (`docker image inspect -f '{{len .RootFS.Layers}}'`).
- Build hello-node với ba base runtime: `node:22`, `node:22-alpine`, `gcr.io/distroless/nodejs22-debian12:nonroot`; lập bảng kích thước.

**Trung bình**
- Chuyển bookstore-api sang **layered JAR** (`jarmode=tools`, đúng phiên bản Spring Boot của bạn). Sửa một controller, build lại và dùng `docker history` chứng minh chỉ layer `application` thay đổi.
- Thêm một stage `test` chạy `mvn test` (dùng cache mount) và build bằng `docker build --target test .`; stage runtime không phụ thuộc stage test.

**Nâng cao**
- Dùng `jlink` trong một stage để tạo JRE tối giản cho bookstore-api (xác định module bằng `jdeps --print-module-deps`), chạy trên `debian:bookworm-slim` hoặc distroless `base`; so sánh kích thước và thời gian khởi động.
- Đưa dive vào một script CI giả lập: build image, chạy dive `CI=true` với ngưỡng `--lowestEfficiency=0.95` và `--highestUserWastedPercent=0.05`, làm image cố ý lãng phí để thấy script fail.
- Viết Dockerfile frontend (Vite/React đơn giản) build bằng Node, chạy bằng `nginxinc/nginx-unprivileged` (non-root, port 8080).

## 🔗 Tài liệu tham khảo

- [Multi-stage builds](https://docs.docker.com/build/building/multi-stage/)
- [Building best practices](https://docs.docker.com/build/building/best-practices/)
- [Optimize cache usage in builds](https://docs.docker.com/build/cache/optimize/)
- [BuildKit](https://docs.docker.com/build/buildkit/)
- [Build secrets](https://docs.docker.com/build/building/secrets/)
- [Dockerfile reference – RUN --mount](https://docs.docker.com/reference/dockerfile/#run---mount)
- [docker image history](https://docs.docker.com/reference/cli/docker/image/history/)
- [Distroless images (GitHub)](https://github.com/GoogleContainerTools/distroless)
- [dive (GitHub)](https://github.com/wagoodman/dive)
- [Spring Boot – Efficient Container Images](https://docs.spring.io/spring-boot/reference/packaging/container-images/index.html)
