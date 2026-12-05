# Bài 3: Dockerfile ⭐

> Giai đoạn 3: Docker · Cấp độ: 🟢 Cơ bản · [← Bài trước](02-image-container-cli.md) · [Roadmap](ROADMAP.md) · [Bài sau →](04-volumes-storage.md)

> **Bối cảnh:** đến giờ ta chỉ dùng image người khác build sẵn. Bài này tự viết **Dockerfile** — "công thức" để build image — cho hai ứng dụng: **hello-node** (Node.js/Express) và **bookstore-api** (Spring Boot, JAR đã build ở Giai đoạn 2). Đây là kỹ năng bị hỏi nhiều nhất trong phỏng vấn Docker.

## 🎯 Mục tiêu

- Viết được Dockerfile đúng với các instruction: `FROM`, `RUN`, `COPY`/`ADD`, `WORKDIR`, `ENV`, `ARG`, `EXPOSE`, `USER`.
- Phân biệt **CMD vs ENTRYPOINT**, **exec form vs shell form**, và hệ quả với tín hiệu (SIGTERM).
- Hiểu **build context**, dùng `.dockerignore` để build nhanh và an toàn.
- Hiểu **layer & build cache**, sắp xếp instruction để rebuild nhanh.
- Khai báo **HEALTHCHECK** và đọc trạng thái health của container.

## 🧰 Chuẩn bị

- Docker Engine 25+ / Docker Desktop bản gần đây (BuildKit là builder mặc định từ Docker Engine 23).
- Thư mục làm việc trống, ví dụ `~/docker-lab/hello-node`.
- (Tuỳ chọn) Project **bookstore-api** từ Giai đoạn 2, đã build được `target/bookstore-api.jar` (`./mvnw clean package -DskipTests`) và có Spring Boot Actuator.
- Không cần cài Node.js trên máy — ta sẽ dùng chính container Node để sinh `package-lock.json`.

## 📚 Lý thuyết

Một Dockerfile mẫu hoàn chỉnh cho **hello-node** — các phần dưới sẽ giải thích từng dòng:

```dockerfile
# syntax=docker/dockerfile:1
FROM node:22-alpine
ARG APP_VERSION=dev
ENV NODE_ENV=production APP_VERSION=$APP_VERSION
WORKDIR /app
# 1) Copy file khai báo dependency trước → tận dụng cache
COPY package.json package-lock.json ./
RUN npm ci --omit=dev
# 2) Copy source sau
COPY . .
USER node
EXPOSE 3000
HEALTHCHECK --interval=10s --timeout=3s --start-period=5s --retries=3 \
  CMD wget -qO- http://localhost:3000/health || exit 1
CMD ["node", "server.js"]
```

> Dòng `# syntax=docker/dockerfile:1` (parser directive, phải ở **dòng đầu tiên**) yêu cầu BuildKit dùng bản Dockerfile frontend ổn định mới nhất của nhánh 1.x → có các tính năng mới (`RUN --mount`, `COPY --chmod`, build checks...) mà không phải nâng cấp Docker Engine.

### FROM, RUN, COPY vs ADD, WORKDIR, ENV, ARG, EXPOSE, USER

#### `FROM` — chọn base image

```dockerfile
FROM eclipse-temurin:21-jre-alpine
FROM node:22-alpine AS build          # đặt tên stage (dùng ở multi-stage, Bài 6)
FROM nginx:1.27-alpine@sha256:<digest>   # ghim digest: tái lập tuyệt đối
FROM scratch                          # image rỗng (cho binary tĩnh, Bài 6)
```

Mọi Dockerfile bắt đầu bằng `FROM` (chỉ `ARG` và parser directive/comment được đứng trước). Luôn dùng **tag cụ thể**, không dùng `latest`.

#### `RUN` — chạy lệnh lúc build, tạo layer mới

```dockerfile
# Shell form: chạy qua /bin/sh -c → dùng được &&, biến $VAR, pipe
RUN apk add --no-cache curl
# Debian/Ubuntu: update + install + dọn cache trong CÙNG một RUN
RUN apt-get update \
 && apt-get install -y --no-install-recommends curl ca-certificates \
 && rm -rf /var/lib/apt/lists/*
# Exec form: không qua shell
RUN ["npm", "ci", "--omit=dev"]
```

Tại sao gộp `apt-get update` với `install`? Nếu tách thành hai `RUN`, layer `apt-get update` được cache mãi → lần sau thêm package sẽ cài từ danh sách package **cũ**. Và file xoá ở layer sau **không** làm nhỏ layer trước (layer chỉ cộng dồn).

#### `COPY` vs `ADD`

| | `COPY` | `ADD` |
|---|--------|-------|
| Copy file/thư mục từ build context | ✅ | ✅ |
| Tải file từ URL | ❌ | ✅ (không tự giải nén) |
| Tự **giải nén** file tar **local** (`.tar`, `.tar.gz`...) | ❌ | ✅ |
| Clone Git repository | ❌ | ✅ (cú pháp Dockerfile mới) |
| Rõ ràng, dễ đoán | ✅ | Ít hơn (hành vi "ma thuật") |

**Quy tắc:** mặc định dùng `COPY`. Chỉ dùng `ADD` khi thật sự cần giải nén tar local hoặc tải file từ URL kèm kiểm tra checksum:

```dockerfile
COPY package.json package-lock.json ./
COPY --chown=node:node src/ ./src/       # đặt owner luôn, khỏi RUN chown (tạo layer trùng lặp)
COPY --chmod=755 docker-entrypoint.sh /usr/local/bin/
ADD rootfs.tar.gz /                      # tự giải nén
ADD --checksum=sha256:<hash> https://example.com/tool.tar.gz /tmp/   # kiểm tra integrity
```

> `COPY --chmod` cần BuildKit (mặc định hiện nay). `ADD --checksum` và `ADD <git-url>` cần Dockerfile frontend mới — dùng `# syntax=docker/dockerfile:1` để chắc chắn có.

Lưu ý đường dẫn: nguồn luôn **tương đối với build context**; không thể `COPY ../secret.txt`. Đích kết thúc bằng `/` thì được hiểu là thư mục.

#### `WORKDIR` — thư mục làm việc

`WORKDIR /app` tự tạo thư mục nếu chưa có và áp dụng cho `RUN`, `CMD`, `ENTRYPOINT`, `COPY`, `ADD` phía sau. Dùng `WORKDIR` thay cho `RUN cd /app && ...` (mỗi `RUN` là một shell mới, `cd` không "nhớ" sang dòng sau).

#### `ENV` — biến môi trường (có ở cả lúc build lẫn lúc chạy)

```dockerfile
ENV NODE_ENV=production \
    PORT=3000
ENV JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=75"
```

Ghi đè lúc chạy: `docker run -e PORT=4000 ...`. Dạng cũ `ENV KEY value` (không dấu `=`) vẫn chạy nhưng bị build check cảnh báo `LegacyKeyValueFormat` — dùng dạng `KEY=value`.

#### `ARG` — biến chỉ tồn tại lúc build

```dockerfile
ARG NODE_VERSION=22                 # ARG trước FROM: chỉ dùng được trong dòng FROM
FROM node:${NODE_VERSION}-alpine
ARG APP_VERSION=dev                 # ARG sau FROM: dùng trong các instruction của stage này
LABEL org.opencontainers.image.version=$APP_VERSION
ENV APP_VERSION=$APP_VERSION        # muốn có lúc chạy thì "chuyển" sang ENV
```

```bash
docker build --build-arg NODE_VERSION=20 --build-arg APP_VERSION=1.2.0 -t hello-node:1.2.0 .
```

| | `ARG` | `ENV` |
|---|-------|-------|
| Có lúc build | ✅ | ✅ |
| Có trong container lúc chạy | ❌ | ✅ |
| Đặt từ bên ngoài | `--build-arg` | `docker run -e` |
| Phạm vi | Từ dòng khai báo đến hết stage | Kế thừa sang image con |

> ⚠️ **Không truyền secret bằng `ARG`/`ENV`**: giá trị có thể lộ qua `docker history`/metadata image. Dùng BuildKit secret mount (Bài 6, Bài 9).

ARG khai báo trước `FROM` **mất hiệu lực sau `FROM`**; muốn dùng tiếp phải khai báo lại `ARG NODE_VERSION` (không cần giá trị) trong stage.

#### `EXPOSE` — tài liệu hoá port

`EXPOSE 3000` (hoặc `EXPOSE 8080/tcp`, `EXPOSE 53/udp`) **không mở/publish port** ra host. Nó chỉ là metadata cho người đọc và cho `docker run -P` (publish tất cả port được EXPOSE ra port ngẫu nhiên). Muốn truy cập từ host vẫn cần `-p` (Bài 5).

#### `USER` — chạy với user không phải root

```dockerfile
# Alpine
RUN addgroup -S app && adduser -S -G app app
USER app
# Debian/Ubuntu
RUN groupadd --system app && useradd --system --gid app --no-create-home app
USER app
# Dùng UID:GID số (Kubernetes runAsNonRoot kiểm tra được UID số)
USER 10001:10001
```

Mặc định container chạy bằng **root**. Nếu ứng dụng bị khai thác, root trong container gần root host hơn nhiều so với user thường. Image `node` có sẵn user `node` (UID 1000); image `nginx` chính thức cần root để bind port 80 (có biến thể `nginxinc/nginx-unprivileged` chạy non-root ở port 8080).

Đặt `USER` **sau** các bước cần root (cài package), **trước** `CMD`/`ENTRYPOINT`.

Instruction khác hay gặp: `LABEL` (metadata, ví dụ `org.opencontainers.image.source`), `VOLUME` (khai báo điểm mount — Bài 4), `STOPSIGNAL` (đổi signal của `docker stop`), `SHELL` (đổi shell cho shell form), `ONBUILD` (trigger khi image được dùng làm base, ít dùng).

### CMD vs ENTRYPOINT (exec form vs shell form)

Cả hai xác định **lệnh chạy khi container start**:

- `ENTRYPOINT`: **chương trình chính** — khó bị ghi đè (phải dùng `docker run --entrypoint`).
- `CMD`: **lệnh/tham số mặc định** — bị ghi đè hoàn toàn bởi phần COMMAND sau tên image trong `docker run`.
- Khi có cả hai: `CMD` trở thành **tham số mặc định** cho `ENTRYPOINT`.

| Dockerfile | `docker run img` chạy | `docker run img --debug` chạy |
|-----------|------------------------|-------------------------------|
| `CMD ["node","server.js"]` | `node server.js` | `--debug` (lỗi: không phải lệnh) |
| `ENTRYPOINT ["node","server.js"]` | `node server.js` | `node server.js --debug` |
| `ENTRYPOINT ["java","-jar","app.jar"]` + `CMD ["--spring.profiles.active=prod"]` | `java -jar app.jar --spring.profiles.active=prod` | `java -jar app.jar --debug` |

#### Exec form vs shell form

```dockerfile
CMD ["node", "server.js"]        # exec form (JSON array): chạy trực tiếp, node là PID 1
CMD node server.js               # shell form: thực chất là /bin/sh -c "node server.js"
```

| | Exec form `["a","b"]` | Shell form `a b` |
|---|----------------------|------------------|
| Process PID 1 | Chính ứng dụng | `/bin/sh` (shell bọc ngoài) |
| Nhận SIGTERM từ `docker stop` | ✅ trực tiếp | Signal tới shell; nhiều shell **không chuyển tiếp** → app không tắt gọn, bị SIGKILL sau 10s |
| Mở rộng biến `$VAR` | ❌ (không có shell) | ✅ |
| Cần shell trong image | ❌ (chạy được trên distroless/scratch) | ✅ |
| Nối tham số từ `CMD`/`docker run` vào `ENTRYPOINT` | ✅ | ❌ (ENTRYPOINT shell form bỏ qua CMD và tham số) |

**Khuyến nghị:** luôn dùng **exec form** cho `CMD` và `ENTRYPOINT`. Nếu cần biến môi trường hoặc logic khởi động, dùng script entrypoint và kết thúc bằng `exec`:

```sh
#!/bin/sh
# docker-entrypoint.sh
set -e
echo "Starting with profile=${SPRING_PROFILES_ACTIVE:-default}"
exec java $JAVA_OPTS -jar /app/app.jar "$@"     # exec: java thay thế shell, trở thành PID 1
```

```dockerfile
COPY --chmod=755 docker-entrypoint.sh /usr/local/bin/docker-entrypoint.sh
ENTRYPOINT ["docker-entrypoint.sh"]
CMD []
```

> Với Java có cách gọn hơn: JVM tự đọc biến **`JAVA_TOOL_OPTIONS`**, nên giữ `ENTRYPOINT ["java","-jar","app.jar"]` và truyền `-e JAVA_TOOL_OPTIONS="-Xss512k"` khi chạy — không cần shell.

### Build context & `.dockerignore`

```bash
docker build -t hello-node:1.0 .
#                              ^ build context = thư mục hiện tại
docker build -t bookstore-api:1.0 -f docker/Dockerfile .     # Dockerfile ở chỗ khác, context vẫn là "."
```

**Build context** là tập file được gửi cho builder (BuildKit). `COPY`/`ADD` chỉ đọc được file **bên trong** context. Context càng lớn (`node_modules`, `target/`, `.git`) → build càng chậm, và có nguy cơ copy nhầm file nhạy cảm (`.env`, key) vào image bằng `COPY . .`.

`.dockerignore` (đặt ở **gốc build context**) loại trừ file khỏi context, cú pháp giống `.gitignore`:

```gitignore
# .dockerignore cho hello-node
node_modules
npm-debug.log
.git
.gitignore
.env
*.md
Dockerfile
.dockerignore
```

- `**` khớp mọi cấp thư mục (`**/*.log`); `!` để **ngoại lệ** (giữ lại). Ví dụ bookstore-api ở Lab Bước 8 dùng kiểu "chặn tất cả, chỉ cho phép JAR": `*` rồi `!target/bookstore-api.jar`.
- BuildKit hỗ trợ file ignore riêng theo Dockerfile: `Dockerfile.dev` → `Dockerfile.dev.dockerignore` (ưu tiên hơn `.dockerignore` chung).

Dấu hiệu context quá lớn trong output build:

```
 => [internal] load build context                                  12.4s
 => => transferring context: 412.35MB                              12.3s
```

### Layer & build cache

Mỗi instruction tạo một bước build; `RUN`, `COPY`, `ADD` tạo **layer filesystem**, các instruction khác (`ENV`, `CMD`, `EXPOSE`...) chỉ sửa metadata.

**Quy tắc cache của BuildKit:**
1. Một bước dùng lại cache nếu **bước cha giống hệt** và **instruction giống hệt**.
2. Với `COPY`/`ADD`: so **checksum nội dung file** được copy (không phải thời gian sửa).
3. Với `RUN`: chỉ so **chuỗi lệnh** — Docker không biết `apt-get update` hôm nay khác hôm qua.
4. **Một bước miss cache → mọi bước sau đều build lại.**

```
 Thứ tự TỐT                                   Thứ tự XẤU
 ┌───────────────────────────────┐            ┌───────────────────────────────┐
 │ FROM node:22-alpine     CACHED│            │ FROM node:22-alpine     CACHED│
 │ COPY package*.json      CACHED│            │ COPY . .        ✗ (sửa 1 file)│
 │ RUN npm ci              CACHED│ ← chậm     │ RUN npm ci      ✗ chạy lại!   │ ← mất 1-2 phút
 │ COPY . .        ✗ (sửa 1 file)│            │ ...                           │
 └───────────────────────────────┘            └───────────────────────────────┘
```

Nguyên tắc: **cái ít thay đổi đặt trên, cái hay thay đổi đặt dưới** — base image → package hệ thống → dependency (`package.json`, `pom.xml`) → source code.

Output build lần 2 sau khi chỉ sửa `server.js`:

```
[+] Building 1.6s (11/11) FINISHED
 => [internal] load build context                                   0.0s
 => => transferring context: 412B                                   0.0s
 => CACHED [2/5] WORKDIR /app                                       0.0s
 => CACHED [3/5] COPY package.json package-lock.json ./             0.0s
 => CACHED [4/5] RUN npm ci --omit=dev                              0.0s
 => [5/5] COPY . .                                                  0.1s
 => exporting to image                                              0.1s
```

Điều khiển cache:

```bash
docker build --no-cache -t hello-node:1.0 .     # bỏ qua toàn bộ cache
docker build --pull -t hello-node:1.0 .         # luôn kiểm tra base image mới hơn trên registry
docker build --progress=plain -t hello-node:1.0 .   # in đầy đủ output của RUN (debug)
docker builder prune                             # xoá build cache
```

> Build checks (Dockerfile frontend 1.8+ / Buildx 0.15+): `docker build --check .` kiểm tra Dockerfile theo các rule (ví dụ `JSONArgsRecommended` cảnh báo CMD shell form) mà không build.

### HEALTHCHECK

Container "đang chạy" (`Up`) không có nghĩa là ứng dụng **khoẻ** (có thể deadlock, mất kết nối DB, đang khởi động). `HEALTHCHECK` cho Docker một lệnh để kiểm tra định kỳ.

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --start-period=30s --retries=3 \
  CMD wget -qO- http://localhost:8080/actuator/health || exit 1
```

| Option | Mặc định | Ý nghĩa |
|--------|----------|---------|
| `--interval` | 30s | Khoảng cách giữa các lần check |
| `--timeout` | 30s | Quá thời gian → tính là fail |
| `--start-period` | 0s | Thời gian "ân hạn" khởi động: fail trong giai đoạn này không bị tính |
| `--start-interval` | 5s | Khoảng cách check **trong** start period (cần Docker Engine **25+**) |
| `--retries` | 3 | Fail liên tiếp bao nhiêu lần thì chuyển `unhealthy` |

Lệnh phải trả exit code: `0` = healthy, `1` = unhealthy (đừng trả các mã khác — vì vậy có `|| exit 1`).

Trạng thái: `starting` → `healthy` / `unhealthy`, hiện trong `docker ps`:

```
NAMES        STATUS
hello-node   Up 2 minutes (healthy)
bookstore    Up 20 seconds (health: starting)
```

```bash
docker inspect -f '{{.State.Health.Status}}' hello-node
docker inspect -f '{{json .State.Health}}' hello-node     # có log 5 lần check gần nhất
```

Lưu ý quan trọng:
- **Docker Engine đơn thuần không tự restart container `unhealthy`.** Health được dùng bởi Compose (`depends_on: condition: service_healthy`, Bài 7), Swarm (thay container), hoặc công cụ giám sát. Kubernetes **bỏ qua** HEALTHCHECK của image và dùng liveness/readiness probe riêng.
- Lệnh check chạy **bên trong** container → công cụ (`curl`, `wget`) phải có trong image. Alpine có `wget` (BusyBox); image distroless không có shell/curl → dùng check viết bằng chính ngôn ngữ app hoặc dựa vào probe của orchestrator.
- `HEALTHCHECK NONE` tắt healthcheck kế thừa từ base image.

## 🧪 Thực hành (Lab)

**Mục tiêu lab:** viết Dockerfile cho hello-node và bookstore-api, quan sát build cache, so sánh exec/shell form, kiểm tra healthcheck.

**Bước 1 — Tạo source hello-node** trong `~/docker-lab/hello-node` (`mkdir -p ~/docker-lab/hello-node && cd ~/docker-lab/hello-node`).

`package.json`:

```json
{ "name": "hello-node", "version": "1.0.0", "main": "server.js",
  "dependencies": { "express": "^4.21.0" } }
```

`server.js`:

```js
const express = require("express");
const app = express();
const port = process.env.PORT || 3000;
app.get("/", (req, res) => res.json({ message: "Hello from hello-node", version: process.env.APP_VERSION || "dev" }));
app.get("/health", (req, res) => res.json({ status: "UP" }));
const server = app.listen(port, () => console.log(`hello-node listening on ${port}`));
process.on("SIGTERM", () => {
  console.log("SIGTERM received, shutting down gracefully");
  server.close(() => process.exit(0));
});
```

Sinh `package-lock.json` **bằng container** (không cần cài Node trên máy):

```bash
docker run --rm -v "$PWD":/app -w /app node:22-alpine npm install --package-lock-only
ls     # package.json  package-lock.json  server.js
```

(PowerShell: thay `"$PWD"` bằng `"${PWD}"`.)

**Bước 2 — Viết `.dockerignore` và `Dockerfile`**

Tạo `Dockerfile` đúng như mẫu ở đầu phần Lý thuyết và `.dockerignore` như mẫu ở mục "Build context & `.dockerignore`".

**Bước 3 — Build và chạy**

```bash
docker build --build-arg APP_VERSION=1.0.0 -t hello-node:1.0.0 .
docker run -d --name hello -p 3000:3000 hello-node:1.0.0
curl -s http://localhost:3000
```

Kết quả mong đợi: `{"message":"Hello from hello-node","version":"1.0.0"}`.

**Bước 4 — Kiểm tra non-root và healthcheck**

```bash
docker exec hello id
# uid=1000(node) gid=1000(node) groups=1000(node)
docker ps --filter name=hello --format '{{.Names}}: {{.Status}}'
# (sau ~10s) hello: Up 15 seconds (healthy)
```

**Bước 5 — Quan sát build cache**

Sửa thông điệp trong `server.js` rồi build lại:

```bash
docker build -t hello-node:1.0.1 .
```

Kết quả mong đợi: các bước `WORKDIR`, `COPY package.json...`, `RUN npm ci` hiện `CACHED`; chỉ `COPY . .` chạy lại; tổng thời gian vài giây.

Giờ thêm dependency (sửa `package.json`, ví dụ thêm `"dayjs": "^1.11.0"`), sinh lại lock như Bước 1 và build lại → `RUN npm ci` chạy lại. Tự giải thích vì sao.

**Bước 6 — Exec form vs shell form với SIGTERM**

```bash
time docker stop hello          # exec form: log có "SIGTERM received", dừng < 1s
docker logs --tail 2 hello
```

Tạo `Dockerfile.shell` chỉ khác dòng cuối: `CMD node server.js`, build `hello-node:shell` (`docker build -f Dockerfile.shell -t hello-node:shell .`), chạy rồi `time docker stop`. Quan sát: so sánh thời gian dừng và log có hay không có `SIGTERM received`; xem PID 1 bằng `docker exec <name> ps` (`ps` có sẵn trong BusyBox). Ghi lại kết quả — tuỳ shell của base image, shell form có thể khiến app không nhận SIGTERM và phải chờ đủ 10 giây.

**Bước 7 — Ghi đè CMD và khám phá context**

```bash
docker run --rm hello-node:1.0.0 node -e "console.log(require('express/package.json').version)"
docker run --rm hello-node:1.0.0 ls -a /app
```

Kết quả mong đợi: in version express; `/app` **không** chứa `node_modules` từ host hay `.git` (nhờ `.dockerignore`), chỉ có `node_modules` do `npm ci` cài.

**Bước 8 — (Tuỳ chọn) Dockerfile cho bookstore-api**

Trong thư mục bookstore-api (đã có `target/bookstore-api.jar`), tạo `Dockerfile`:

```dockerfile
# syntax=docker/dockerfile:1
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
RUN addgroup -S app && adduser -S -G app app
COPY target/bookstore-api.jar app.jar
USER app
EXPOSE 8080
HEALTHCHECK --interval=15s --timeout=3s --start-period=60s --retries=3 \
  CMD wget -qO- http://localhost:8080/actuator/health || exit 1
ENTRYPOINT ["java", "-jar", "app.jar"]
```

và `.dockerignore` (chỉ cần JAR):

```gitignore
*
!target/bookstore-api.jar
```

```bash
./mvnw clean package -DskipTests
docker build -t bookstore-api:1.0.0 .
docker run --rm -p 8080:8080 -e SPRING_PROFILES_ACTIVE=dev \
  -e JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=75" bookstore-api:1.0.0
```

Kết quả mong đợi: log có `Picked up JAVA_TOOL_OPTIONS: -XX:MaxRAMPercentage=75` và Spring Boot khởi động. (Nếu app cần PostgreSQL, ta sẽ nối mạng app ↔ DB ở Bài 5 và Bài 7; tạm thời có thể dùng profile với H2 nếu project có.) Bài 6 sẽ chuyển sang **multi-stage** để build JAR ngay trong Docker.

**Dọn dẹp**

```bash
docker rm -f hello 2>/dev/null; docker image rm hello-node:1.0.1 hello-node:shell
```

> Giữ lại image `hello-node:1.0.0` — Bài 4 và Bài 5 sẽ dùng.

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Nguyên nhân | Cách xử lý |
|-----|-------------|-----------|
| `COPY failed: ... not found` / `"/target/app.jar": not found` | File nằm ngoài context hoặc bị `.dockerignore` loại | Kiểm tra đường dẫn tương đối với context, kiểm tra `!` ngoại lệ trong `.dockerignore` |
| Mỗi lần sửa code đều chạy lại `npm ci`/`mvn dependency` | `COPY . .` đặt trước bước cài dependency | Copy file manifest trước, cài dependency, rồi mới copy source |
| Container dừng mất 10 giây | Shell form / PID 1 không xử lý SIGTERM | Exec form, `exec` trong script, `--init` |
| `exec ./entrypoint.sh: no such file or directory` dù file có | Script có line ending **CRLF** (soạn trên Windows) hoặc shebang trỏ `/bin/bash` không có trong Alpine | Chuyển LF (`.gitattributes`: `*.sh text eol=lf`), dùng `#!/bin/sh` |
| `permission denied` khi chạy script | Thiếu quyền thực thi | `COPY --chmod=755` hoặc `chmod +x` trước khi commit |
| Healthcheck luôn `unhealthy` | Image không có `curl`/`wget`; app chưa kịp start | Dùng công cụ có sẵn, tăng `--start-period` |
| Image chứa `.env`, `.git` | Thiếu `.dockerignore` + `COPY . .` | Thêm `.dockerignore`, copy có chọn lọc |

**Best practices:**
- Một Dockerfile rõ ràng: `# syntax=docker/dockerfile:1`, base image có tag cụ thể, `WORKDIR`, `COPY` chọn lọc.
- Sắp xếp layer theo tần suất thay đổi; luôn có `.dockerignore`.
- `USER` non-root; exec form cho `CMD`/`ENTRYPOINT`.
- Dọn cache package manager trong **cùng** `RUN` (`--no-cache` với apk, `rm -rf /var/lib/apt/lists/*` với apt).
- Không đưa secret vào `ARG`, `ENV`, hay file được `COPY`.
- Có `HEALTHCHECK` (hoặc probe ở orchestrator) và `EXPOSE` đúng port để tài liệu hoá.
- Thử `docker init` (Docker Desktop/CLI hiện đại) để sinh Dockerfile, `.dockerignore`, `compose.yaml` khởi đầu cho nhiều ngôn ngữ — rồi đọc hiểu và chỉnh lại.

## 💼 Câu hỏi phỏng vấn

1. `CMD` và `ENTRYPOINT` khác nhau thế nào? Khi nào dùng cả hai?
<details><summary>Đáp án</summary>

`ENTRYPOINT` định nghĩa chương trình chính, chỉ ghi đè được bằng `--entrypoint`. `CMD` là lệnh/tham số mặc định, bị ghi đè bởi phần COMMAND trong `docker run`. Dùng cả hai khi image là "một công cụ" với tham số mặc định: `ENTRYPOINT ["java","-jar","app.jar"]` + `CMD ["--spring.profiles.active=prod"]` → người dùng chỉ cần truyền tham số khác.
</details>

2. Exec form và shell form khác nhau thế nào? Tại sao exec form được khuyến nghị?
<details><summary>Đáp án</summary>

Shell form chạy qua `/bin/sh -c`, nên PID 1 là shell; signal từ `docker stop` có thể không tới ứng dụng → không graceful shutdown và bị SIGKILL sau grace period. Exec form chạy trực tiếp binary làm PID 1, nhận signal đúng, không cần shell trong image. Shell form chỉ có lợi khi cần mở rộng biến/pipe — khi đó dùng script kết thúc bằng `exec`.
</details>

3. `COPY` và `ADD` khác nhau thế nào?
<details><summary>Đáp án</summary>

Cả hai copy từ build context. `ADD` thêm khả năng tải URL, tự giải nén tar local, clone Git. Do hành vi ngầm khó đoán, best practice là dùng `COPY` mặc định, `ADD` chỉ khi cần giải nén tar hoặc tải URL có `--checksum`.
</details>

4. `ARG` và `ENV` khác nhau thế nào? Có nên truyền password qua `--build-arg` không?
<details><summary>Đáp án</summary>

`ARG` chỉ tồn tại lúc build, đặt qua `--build-arg`; `ENV` tồn tại cả lúc build và trong container khi chạy. Không nên truyền secret qua ARG/ENV vì giá trị có thể nằm trong metadata/history image. Dùng `RUN --mount=type=secret` của BuildKit.
</details>

5. Build cache hoạt động thế nào? Làm sao tối ưu thứ tự instruction?
<details><summary>Đáp án</summary>

Mỗi bước được cache theo bước cha + nội dung instruction (với COPY/ADD là checksum file). Một bước miss thì mọi bước sau build lại. Đặt phần ít thay đổi lên trên: base → package hệ thống → copy manifest dependency → cài dependency → copy source → build. Thêm `.dockerignore` để file không liên quan không làm thay đổi checksum của `COPY . .`.
</details>

6. Build context là gì? `.dockerignore` giải quyết vấn đề gì?
<details><summary>Đáp án</summary>

Build context là tập file (thường là thư mục chỉ định cuối lệnh `docker build`) gửi cho builder; `COPY` chỉ đọc được từ đây. `.dockerignore` loại `node_modules`, `target`, `.git`, `.env`... → gửi ít dữ liệu, build nhanh, cache ổn định hơn, tránh lộ secret vào image.
</details>

7. `EXPOSE` có mở port không?
<details><summary>Đáp án</summary>

Không. `EXPOSE` chỉ là metadata/tài liệu, và được dùng bởi `docker run -P`. Muốn truy cập từ host phải publish bằng `-p host:container`. Container trong cùng network vẫn truy cập nhau qua mọi port mà không cần EXPOSE.
</details>

8. HEALTHCHECK làm gì? Container `unhealthy` có tự restart không?
<details><summary>Đáp án</summary>

HEALTHCHECK chạy lệnh định kỳ trong container, exit 0 = healthy, 1 = unhealthy, cấu hình bằng interval/timeout/start-period/retries. Docker Engine standalone chỉ đánh dấu trạng thái, không restart. Compose dùng nó cho `depends_on` condition, Swarm thay container unhealthy, Kubernetes bỏ qua và dùng probe riêng.
</details>

9. Tại sao nên chạy container bằng user không phải root?
<details><summary>Đáp án</summary>

Giảm thiệt hại khi bị khai thác: root trong container có UID 0 giống root host (nếu không dùng user namespace), lỗ hổng escape container hoặc mount nhầm sẽ nguy hiểm hơn nhiều. Non-root cũng là yêu cầu của nhiều chính sách (Kubernetes Pod Security, OpenShift).
</details>

## 🏋️ Bài tập

**Cơ bản**
- Viết Dockerfile cho một trang web tĩnh: `FROM nginx:1.27-alpine`, `COPY site/ /usr/share/nginx/html/`. Build, chạy với `-p 8081:80`, mở trình duyệt.
- Với hello-node, đổi `CMD` thành `ENTRYPOINT ["node"]` + `CMD ["server.js"]`. Thử `docker run --rm hello-node -v` — chuyện gì xảy ra? Giải thích.

**Trung bình**
- Viết `docker-entrypoint.sh` cho bookstore-api in ra profile đang dùng, đợi biến `DB_HOST` có giá trị (nếu thiếu thì thoát với exit 1), rồi `exec java -jar ...`. Kiểm chứng `docker stop` vẫn graceful (log Spring có dòng shutdown).
- Cố tình đặt `COPY . .` trước `RUN npm ci`, đo thời gian build lại sau khi sửa một dòng `server.js`, so với thứ tự đúng.

**Nâng cao**
- Viết HEALTHCHECK cho hello-node **không dùng wget/curl** (dùng `node -e` gọi `http.get`) để chuẩn bị chuyển sang image không có BusyBox. Kiểm tra trạng thái `healthy`.
- Chạy `docker build --check .` trên một Dockerfile có lỗi cố ý (shell form CMD, `ENV KEY value`), đọc cảnh báo và sửa hết.
- So sánh `docker image history hello-node:1.0.0` trước và sau khi thêm `LABEL`, `ENV` — instruction nào tạo layer có size > 0?

## 🔗 Tài liệu tham khảo

- [Dockerfile reference](https://docs.docker.com/reference/dockerfile/)
- [Building best practices](https://docs.docker.com/build/building/best-practices/)
- [Build context](https://docs.docker.com/build/concepts/context/)
- [Docker build cache](https://docs.docker.com/build/cache/)
- [Build checks](https://docs.docker.com/build/checks/)
- [docker init](https://docs.docker.com/reference/cli/docker/init/)
- [Node.js Docker Official Image](https://hub.docker.com/_/node)
- [Eclipse Temurin Docker Official Image](https://hub.docker.com/_/eclipse-temurin)
