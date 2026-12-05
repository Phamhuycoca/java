# Bài 7: Docker Compose ⭐

> Giai đoạn 3: Docker · Cấp độ: 🟡 Trung cấp · [← Bài trước](06-image-optimization.md) · [Roadmap](ROADMAP.md) · [Bài sau →](08-registry.md)

> **Bối cảnh:** ở Bài 5, để chạy bookstore stack ta gõ hơn chục lệnh `docker network create`, `docker run -e ... --network ...` theo đúng thứ tự. Dễ sai, khó chia sẻ với đồng đội. **Docker Compose** mô tả toàn bộ stack — **api** (bookstore-api), **db** (PostgreSQL), **cache** (Redis), **web** (Nginx), **hello** (hello-node) — trong một file `compose.yaml` và dựng lên bằng **một lệnh**.

## 🎯 Mục tiêu

- Viết `compose.yaml` theo **Compose Specification** hiện tại: `services`, `networks`, `volumes`.
- Điều khiển thứ tự khởi động bằng `depends_on` + **healthcheck condition**.
- Quản lý cấu hình: `environment`, file `.env` (interpolation), `env_file`.
- Dùng **profiles**, **override file**, và **`docker compose watch`** cho vòng lặp dev nhanh.
- Thành thạo các lệnh: `up`, `down`, `ps`, `logs`, `exec`, `build`, `config`.

## 🧰 Chuẩn bị

- Docker Compose **v2** (plugin, gõ `docker compose` — có dấu cách). Kiểm tra:

```bash
docker compose version
# Docker Compose version v2.x.x
```

> **Compose v1** (`docker-compose`, viết bằng Python, có dấu gạch) đã ngừng hỗ trợ từ 2023. Khoá `version: "3.8"` ở đầu file là **lỗi thời** theo Compose Specification — Compose v2 bỏ qua và in cảnh báo `the attribute 'version' is obsolete`. Bài này **không** dùng khoá đó. Một số tính năng ghi chú phiên bản Compose tối thiểu; nên dùng bản v2 mới (đi kèm Docker Desktop hiện tại hoặc gói `docker-compose-plugin`).

- Kết quả từ các bài trước: Dockerfile multi-stage của **bookstore-api** (Bài 6) và **hello-node** (Bài 3).

## 📚 Lý thuyết

### `compose.yaml`: services, networks, volumes

Compose tìm file theo thứ tự: `compose.yaml` (khuyến nghị), `compose.yml`, rồi tên cũ `docker-compose.yaml`, `docker-compose.yml`. Cấu trúc thư mục cho bài:

```
bookstore-stack/
├── compose.yaml
├── compose.override.yaml      # tự động merge khi dev
├── .env                       # biến cho interpolation (KHÔNG commit nếu chứa secret)
├── bookstore-api/             # project Spring Boot + Dockerfile (Bài 6)
├── hello-node/                # Bài 3
└── web/
    ├── default.conf           # cấu hình Nginx
    └── html/index.html
```

`compose.yaml` đầy đủ:

```yaml
name: bookstore                       # tên project (mặc định = tên thư mục)

services:
  api:
    build:
      context: ./bookstore-api        # build context
      dockerfile: Dockerfile          # mặc định là Dockerfile
    image: bookstore-api:dev          # tag cho image được build
    environment:
      SPRING_PROFILES_ACTIVE: ${SPRING_PROFILES_ACTIVE:-dev}
      SPRING_DATASOURCE_URL: jdbc:postgresql://db:5432/${POSTGRES_DB}
      SPRING_DATASOURCE_USERNAME: ${POSTGRES_USER}
      SPRING_DATASOURCE_PASSWORD: ${POSTGRES_PASSWORD}
      SPRING_DATA_REDIS_HOST: cache
      JAVA_TOOL_OPTIONS: -XX:MaxRAMPercentage=75
    depends_on:
      db:
        condition: service_healthy
      cache:
        condition: service_healthy
    networks: [frontend, backend]
    restart: unless-stopped
    # healthcheck kế thừa từ HEALTHCHECK trong Dockerfile (Bài 6)

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 5s
      timeout: 3s
      retries: 10
      start_period: 10s
    networks: [backend]
    restart: unless-stopped

  cache:
    image: redis:7-alpine
    command: ["redis-server", "--appendonly", "yes"]
    volumes:
      - redisdata:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 5
    networks: [backend]
    restart: unless-stopped

  hello:
    build: ./hello-node               # dạng ngắn: chỉ context
    networks: [frontend]

  web:
    image: nginx:1.27-alpine
    ports:
      - "8080:80"
    volumes:
      - ./web/default.conf:/etc/nginx/conf.d/default.conf:ro
      - ./web/html:/usr/share/nginx/html:ro
    depends_on:
      api:
        condition: service_healthy
      hello:
        condition: service_started
    networks: [frontend]

  adminer:                            # công cụ quản trị DB, chỉ bật khi cần
    image: adminer:4
    profiles: [tools]
    ports:
      - "127.0.0.1:8081:8080"
    networks: [backend]

networks:
  frontend:
  backend:

volumes:
  pgdata:
  redisdata:
```

**Các khối chính:** mỗi `services.<tên>` tương ứng một (hoặc nhiều bản sao) `docker run`: `image`/`build` ≈ `docker build -t`, `ports` ≈ `-p`, `environment`/`env_file` ≈ `-e`/`--env-file`, `volumes` ≈ `-v`/`--mount`, `networks` ≈ `--network`, `command`/`entrypoint` ≈ COMMAND/`--entrypoint`, `restart` ≈ `--restart`. Khối `networks`/`volumes` ở **top-level** khai báo tài nguyên do Compose tạo và quản lý (≈ `docker network/volume create`). Khi service có cả `build` và `image`, Compose build rồi tag image bằng tên trong `image`.

Những điều Compose làm sẵn:
- Tạo network mặc định `<project>_default` nếu service không khai báo `networks`. Ở đây ta khai báo `frontend`, `backend` → Compose tạo `bookstore_frontend`, `bookstore_backend`.
- **Tên service là DNS name**: `api` gọi `db:5432`, `cache:6379`; Nginx gọi `api:8080`, `hello:3000` (Bài 5).
- Đặt tên tài nguyên: container `bookstore-db-1`, volume `bookstore_pgdata`, network `bookstore_backend`.
- Gắn label `com.docker.compose.project`, `com.docker.compose.service` để quản lý.

Lưu ý cú pháp:
- `$${POSTGRES_USER}`: `$$` là **escape** → Compose không thay thế, container nhận `${POSTGRES_USER}` và shell bên trong container mở rộng biến.
- `ports` nên để trong **dấu ngoặc kép** (`"8080:80"`) — tránh YAML hiểu nhầm một số dạng `xx:yy` thành số hệ 60.
- `healthcheck.test`: `CMD` (exec form) hoặc `CMD-SHELL` (chạy qua `/bin/sh -c`).

`web/default.conf`:

```nginx
server {
    listen 80;
    root /usr/share/nginx/html;

    location /api/ {
        proxy_pass http://api:8080;       # giữ nguyên path /api/...
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    location /hello/ {
        proxy_pass http://hello:3000/;    # có "/" cuối → bỏ tiền tố /hello/
    }
}
```

### `depends_on` + healthcheck condition

`depends_on` quyết định **thứ tự khởi động** (và thứ tự dừng ngược lại).

```yaml
depends_on:
  db:
    condition: service_healthy              # chờ db healthy
    restart: true                           # (Compose 2.17+) restart api khi db bị restart bởi lệnh compose
  cache:
    condition: service_started              # chỉ chờ container start (mặc định)
  migrate:
    condition: service_completed_successfully   # chờ job chạy xong exit 0
```

| Condition | Chờ đến khi |
|-----------|------------|
| `service_started` (mặc định, cũng là ý nghĩa của dạng list `depends_on: [db]`) | Container dependency đã **start** — chưa chắc app sẵn sàng |
| `service_healthy` | Dependency có healthcheck và ở trạng thái **healthy** |
| `service_completed_successfully` | Dependency **chạy xong** với exit code 0 (migration, seed data) |

Lưu ý:
- Chỉ dạng list (`depends_on: [db]`) **không** đợi Postgres sẵn sàng nhận kết nối → api có thể crash với `Connection refused` lúc khởi động. Dùng `service_healthy`.
- `depends_on` chỉ có tác dụng khi Compose **khởi động** stack. Nếu DB chết lúc đang chạy, ứng dụng vẫn phải tự **retry/kết nối lại** (HikariCP, Spring Retry). Đừng coi `depends_on` là cơ chế resilience.
- `docker compose up --wait` chờ mọi service running/healthy rồi mới trả về — tiện cho CI.
- `required: false` (Compose 2.20+) cho phép dependency là tuỳ chọn (ví dụ service nằm trong profile chưa bật).

### Biến môi trường, `.env`, `env_file`

Có **hai khái niệm khác nhau**, người mới rất hay nhầm:

1. **Interpolation** — Compose thay `${VAR}` **trong file compose.yaml** lúc đọc file. Nguồn giá trị: biến môi trường của shell và file **`.env`** trong project directory.
2. **Biến môi trường của container** — những gì process trong container nhìn thấy: khai báo qua `environment` và `env_file`.

File `.env` (cạnh `compose.yaml`):

```dotenv
# .env — dùng cho interpolation, KHÔNG tự động vào container
POSTGRES_DB=bookstore
POSTGRES_USER=bookstore
POSTGRES_PASSWORD=change-me
SPRING_PROFILES_ACTIVE=dev
COMPOSE_PROFILES=
```

Cú pháp interpolation:

| Cú pháp | Ý nghĩa |
|---------|--------|
| `${VAR}` | Giá trị của VAR (rỗng nếu chưa đặt, kèm cảnh báo) |
| `${VAR:-default}` | `default` nếu VAR chưa đặt **hoặc rỗng** |
| `${VAR-default}` | `default` nếu VAR chưa đặt |
| `${VAR:?thông báo lỗi}` | **Báo lỗi và dừng** nếu VAR chưa đặt hoặc rỗng |
| `$$` | Ký tự `$` literal |

```yaml
environment:
  POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?Cần đặt POSTGRES_PASSWORD trong .env}
```

`env_file` — nạp **thẳng vào container** từ file:

```yaml
services:
  api:
    env_file:
      - ./config/api.env                  # bắt buộc tồn tại
      - path: ./config/api.local.env      # (Compose 2.24+) cú pháp dài
        required: false                   # không có file cũng không lỗi
```

**Thứ tự ưu tiên** biến trong container (cao → thấp):
1. `docker compose run -e KEY=...` trên dòng lệnh.
2. `environment` trong compose file (đã qua interpolation).
3. `env_file`.
4. `ENV` trong Dockerfile của image.

Kiểm tra kết quả sau interpolation và merge:

```bash
docker compose config                  # in file compose "đã giải" — kiểm tra trước khi up
docker compose --env-file .env.staging config   # dùng file biến khác thay cho .env
docker compose exec api env | grep SPRING      # biến thực tế trong container
```

> ⚠️ `docker compose config` in ra **giá trị thật** của password — cẩn thận khi chụp màn hình/log CI. Thêm `.env` vào `.gitignore`, commit `.env.example` không có secret. Với secret thật dùng Compose `secrets` (Bài 9).

### Profiles, override file, `watch` (dev)

#### Profiles — bật/tắt nhóm service

Service có `profiles` **chỉ chạy khi profile đó được bật**; service không có `profiles` luôn chạy.

```bash
docker compose up -d                         # api, db, cache, hello, web (không có adminer)
docker compose --profile tools up -d         # thêm adminer
COMPOSE_PROFILES=tools docker compose up -d  # tương đương qua biến môi trường (hoặc đặt trong .env)
docker compose run --rm adminer              # chạy trực tiếp service trong profile → profile tự bật
```

Ví dụ hay dùng: `tools` (adminer, pgadmin), `monitoring` (Prometheus, Grafana), `test` (container chạy integration test).

#### Override file — một nền tảng, nhiều môi trường

Mặc định `docker compose` đọc `compose.yaml` **và tự merge** `compose.override.yaml` nếu có. Thường dùng override cho **dev**:

```yaml
# compose.override.yaml — tự động áp dụng khi dev
services:
  db:
    ports:
      - "127.0.0.1:5432:5432"            # mở DB cho IDE/DBeaver trên máy
  api:
    environment:
      LOGGING_LEVEL_COM_EXAMPLE: DEBUG
    ports:
      - "127.0.0.1:8090:8080"            # gọi API trực tiếp không qua Nginx (8080 của host đã dành cho web)
```

Cho môi trường khác, chỉ định file rõ ràng (khi dùng `-f`, `compose.override.yaml` **không** tự động nạp nữa):

```bash
docker compose -f compose.yaml -f compose.prod.yaml up -d
docker compose -f compose.yaml -f compose.prod.yaml config    # xem kết quả merge
```

```yaml
# compose.prod.yaml
services:
  api:
    image: ghcr.io/acme/bookstore-api:1.4.2   # image đã build sẵn trên registry (Bài 8)
    environment: { SPRING_PROFILES_ACTIVE: prod }
    deploy: { resources: { limits: { cpus: "1.0", memory: 768M } } }
```

Quy tắc merge chính: giá trị đơn (image, command) → file sau **ghi đè**; `environment`, `labels` → merge theo key; `ports`, `expose`, `volumes` → **gộp** (file sau thêm vào). Muốn xoá/thay hẳn một giá trị đã gộp, Compose 2.24+ hỗ trợ tag YAML `!reset` và `!override`:

```yaml
services:
  db:
    ports: !reset []          # bỏ hết ports kế thừa từ file trước
```

Lựa chọn khác để tách cấu hình: `include` (Compose 2.20+, nhúng một compose file khác như một module) và `extends` (kế thừa cấu hình một service).

#### `docker compose watch` — đồng bộ code khi dev (Compose 2.22+)

Thay vì bind mount cả source (chậm trên Docker Desktop, lẫn `node_modules` giữa host và container), `watch` theo dõi file trên host và thực hiện **action** tương ứng:

| Action | Hành vi | Ví dụ |
|--------|---------|-------|
| `sync` | Copy file thay đổi vào container | Source có hot reload (nodemon, Vite, Spring DevTools) |
| `sync+restart` (Compose 2.23+) | Copy file rồi **restart** container | File cấu hình, app không có hot reload |
| `rebuild` | **Build lại image** và thay container | `package.json`, `pom.xml` thay đổi |

```yaml
# thêm vào service hello (trong compose.override.yaml hoặc compose.yaml)
services:
  hello:
    build: ./hello-node
    develop:
      watch:
        - action: sync+restart
          path: ./hello-node/server.js
          target: /app/server.js
        - action: rebuild
          path: ./hello-node/package.json
```

```bash
docker compose watch            # build, start và theo dõi (log watch trên terminal)
docker compose up --watch       # (Compose bản mới) up + watch, hiển thị log các service
```

Yêu cầu và lưu ý:
- Service phải có khối `build` (watch rebuild từ source).
- Với `sync`, **user trong container phải có quyền ghi** vào `target`. Dockerfile của hello-node (Bài 3) `COPY . .` bằng root rồi `USER node` → cần đổi thành `COPY --chown=node:node . .` để `sync` hoạt động.
- Dùng `ignore:` để bỏ qua file (ví dụ `node_modules/`); file trong `.dockerignore` cũng được bỏ qua.
- Watch dành cho **dev**, không dùng ở production.

### Lệnh: `up`, `down`, `logs`, `exec`, `build`

| Lệnh | Tác dụng |
|------|---------|
| `docker compose up -d` | Tạo network/volume, build (nếu chưa có image), start mọi service ở chế độ nền |
| `docker compose up -d --build` | Build lại image trước khi up |
| `docker compose up -d --wait` | Chờ service running/healthy rồi mới trả về |
| `docker compose up -d api` | Chỉ start `api` (và các dependency của nó) |
| `docker compose ps` / `ps -a` | Trạng thái service (kèm health) |
| `docker compose logs -f api` | Theo dõi log một service; `--tail 100`, `--since 5m` |
| `docker compose exec db psql -U bookstore` | Chạy lệnh trong container **đang chạy** (TTY mặc định bật) |
| `docker compose run --rm api sh` | Tạo container **mới** từ cấu hình service để chạy lệnh một lần |
| `docker compose build [--no-cache] [service]` | Build image |
| `docker compose pull` / `restart` / `stop` / `start` | Pull image mới; điều khiển vòng đời |
| `docker compose down` | Dừng và **xoá container + network** (giữ volume) |
| `docker compose down -v` | Xoá thêm **named volume** khai báo trong file — **mất dữ liệu DB** |
| `docker compose down --rmi local` | Xoá thêm image được build bởi compose |
| `docker compose config` | Kiểm tra/in file sau interpolation + merge |
| `docker compose up -d --scale hello=3` | Chạy 3 bản sao `hello` (service không được có `container_name` hay port host cố định) |

Output mẫu `docker compose ps`:

```
NAME              IMAGE                COMMAND                  SERVICE   CREATED         STATUS                   PORTS
bookstore-api-1   bookstore-api:dev    "java -jar app.jar"      api       1 minute ago    Up 40 seconds (healthy)  8080/tcp
bookstore-db-1    postgres:16-alpine   "docker-entrypoint.s…"   db        1 minute ago    Up 1 minute (healthy)    5432/tcp
bookstore-web-1   nginx:1.27-alpine    "/docker-entrypoint.…"   web       1 minute ago    Up 10 seconds            0.0.0.0:8080->80/tcp
```

`-p <tên>` (hoặc `COMPOSE_PROJECT_NAME`) chạy nhiều bản của cùng stack song song (ví dụ mỗi branch một project trong CI).

## 🧪 Thực hành (Lab)

**Mục tiêu lab:** dựng toàn bộ bookstore stack bằng Compose, kiểm tra thứ tự khởi động theo healthcheck, dùng profile, override, watch, và dọn dẹp đúng cách.

> Nếu chưa có bookstore-api, bạn vẫn làm được lab bằng cách tạm comment service `api` và khối `location /api/` trong `default.conf`, cùng dòng `api` trong `depends_on` của `web`.

**Bước 1 — Chuẩn bị thư mục**

```bash
mkdir -p ~/docker-lab/bookstore-stack/web/html && cd ~/docker-lab/bookstore-stack
cp -r ~/docker-lab/hello-node ./hello-node
cp -r /duong-dan/toi/bookstore-api ./bookstore-api      # có Dockerfile multi-stage (Bài 6)
echo '<h1>Bookstore</h1><p><a href="/api/books">/api/books</a> | <a href="/hello/">/hello/</a></p>' > web/html/index.html
```

Tạo `compose.yaml`, `web/default.conf` như phần Lý thuyết; tạo `.env` như mẫu ở mục "Biến môi trường, `.env`, `env_file`", và `.gitignore` chứa dòng `.env`.

**Bước 2 — Kiểm tra cấu hình trước khi chạy**

```bash
docker compose config --services
docker compose config | grep -A3 "SPRING_DATASOURCE_URL"
```

Kết quả mong đợi: liệt kê `api cache db hello web` (không có `adminer` vì profile `tools` chưa bật); URL đã được thay thành `jdbc:postgresql://db:5432/bookstore`.

**Bước 3 — Dựng stack và quan sát thứ tự**

```bash
docker compose up -d --build --wait
docker compose ps
```

Kết quả mong đợi: lệnh chỉ trả về khi mọi service đã sẵn sàng; `db`, `cache`, `api` ở trạng thái `(healthy)`. (Tuỳ chọn) mở terminal thứ hai chạy `docker compose events`; ở terminal ban đầu chạy `docker compose down` rồi `docker compose up -d` để thấy chuỗi sự kiện `create`/`start`/`health_status` theo thứ tự.

**Bước 4 — Gọi qua Nginx**

```bash
curl -s http://localhost:8080/
curl -s http://localhost:8080/hello/
curl -s http://localhost:8080/api/books
```

Kết quả mong đợi: trang HTML; JSON của hello-node; JSON danh sách sách (có thể là `[]`).

**Bước 5 — `exec`, `logs`, DNS theo tên service**

```bash
docker compose exec db psql -U bookstore -d bookstore -c '\dt'
docker compose exec cache redis-cli ping
docker compose exec web nslookup api
docker compose logs -f --tail 20 web      # gọi lại curl ở terminal khác rồi Ctrl+C
```

Kết quả mong đợi: danh sách bảng do JPA/Flyway tạo; `PONG`; `api` phân giải ra IP trong mạng `bookstore_frontend`.

**Bước 6 — Profile `tools`:** chạy `docker compose --profile tools up -d` rồi `docker compose ps --services --status running` (có thêm `adminer`). Mở `http://localhost:8081` (Adminer): System `PostgreSQL`, Server `db`, user/pass/db theo `.env`. Kết quả mong đợi: đăng nhập được và thấy bảng của bookstore.

**Bước 7 — Override cho dev**

Tạo `compose.override.yaml` như mẫu, rồi chạy `docker compose up -d` và `docker compose port db 5432`. Kết quả mong đợi: `127.0.0.1:5432` — giờ IDE/DBeaver trên máy kết nối được tới DB. So sánh phần service `db` trong `docker compose config` và `docker compose -f compose.yaml config`: ở lệnh sau, `db` không còn khối `ports` — khi chỉ định `-f`, override không còn được tự động áp dụng.

**Bước 8 — `watch` cho hello-node**

Sửa `hello-node/Dockerfile`: `COPY . .` → `COPY --chown=node:node . .`. Thêm khối `develop.watch` vào service `hello` trong `compose.override.yaml` như mẫu, rồi chạy `docker compose watch`. Ở terminal khác, sửa thông điệp trong `hello-node/server.js`, lưu, rồi `curl -s http://localhost:8080/hello/`.

Kết quả mong đợi: terminal watch log việc sync và restart service `hello`; response mới xuất hiện sau vài giây mà không phải `build` thủ công. `Ctrl+C` để dừng watch (các container vẫn chạy).

**Bước 9 — Dữ liệu và `down`**

```bash
docker compose down
docker volume ls --filter label=com.docker.compose.project=bookstore
docker compose up -d --wait
curl -s http://localhost:8080/api/books          # dữ liệu cũ vẫn còn
docker compose --profile tools down -v           # xoá cả volume → mất dữ liệu (kèm container adminer)
docker volume ls --filter label=com.docker.compose.project=bookstore
```

Kết quả mong đợi: sau `down`, volume `bookstore_pgdata`, `bookstore_redisdata` vẫn còn; sau `down -v` không còn volume nào của project.

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Nguyên nhân | Cách xử lý |
|-----|-------------|-----------|
| `the attribute 'version' is obsolete` | Dùng khoá `version:` cũ | Xoá dòng `version:` |
| API crash `Connection refused` tới DB lúc khởi động | `depends_on` dạng list, không chờ healthy | `condition: service_healthy` + healthcheck cho db; app có retry |
| `dependency failed to start: container ... is unhealthy` | Healthcheck của dependency sai hoặc thời gian quá ngắn | `docker inspect` xem log health, tăng `start_period`/`retries` |
| `The "POSTGRES_PASSWORD" variable is not set` | Thiếu `.env` hoặc chạy compose ở thư mục khác | Tạo `.env` cạnh compose file, hoặc `--env-file`, `--project-directory` |
| Đổi `POSTGRES_PASSWORD` không có tác dụng | DB đã khởi tạo trong volume | Đổi bằng SQL hoặc `down -v` (mất dữ liệu) |
| Mất dữ liệu bất ngờ | Chạy `down -v` | Chỉ dùng `-v` khi chủ ý reset; backup trước (Bài 4) |
| Sửa code nhưng container chạy bản cũ | `up` không build lại khi image đã tồn tại | `up --build`, hoặc `watch` |
| Watch sync lỗi permission | User container không ghi được vào target | `COPY --chown=<user>` trong Dockerfile |

**Best practices:**
- Tên file `compose.yaml`, **không** khoá `version`; chạy `docker compose config` trước khi `up` khi thay đổi lớn.
- Dùng tên service làm hostname; tránh `container_name` (cản trở scale/nhiều project). `depends_on` + `service_healthy`, nhưng app vẫn phải tự retry.
- Tách cấu hình theo môi trường: `compose.yaml` (chung) + `compose.override.yaml` (dev) + `compose.prod.yaml`; tính năng tuỳ chọn để trong `profiles`.
- Không commit `.env` chứa secret; dùng `${VAR:?}` để bắt buộc biến quan trọng. Ghim tag image, named volume cho dữ liệu.
- Chỉ publish port của entrypoint (`web`); DB/Redis không publish, hoặc chỉ `127.0.0.1` khi dev.
- Compose phù hợp cho dev, CI, và production **một host** nhỏ; cần HA/nhiều host → orchestration (Bài 14).

## 💼 Câu hỏi phỏng vấn

1. Docker Compose giải quyết vấn đề gì? Khác gì `docker run`?
<details><summary>Đáp án</summary>

Compose mô tả khai báo (declarative) toàn bộ ứng dụng nhiều container — service, network, volume, biến môi trường, thứ tự phụ thuộc — trong một file YAML có thể version control, rồi dựng/xoá bằng một lệnh. `docker run` là mệnh lệnh cho từng container, phải tự tạo network/volume và nhớ thứ tự, dễ sai và khó chia sẻ.
</details>

2. Compose v1 và v2 khác nhau thế nào? Khoá `version` còn cần không?
<details><summary>Đáp án</summary>

v1 là `docker-compose` viết bằng Python, đã ngừng hỗ trợ. v2 là plugin CLI viết bằng Go, gọi bằng `docker compose`, triển khai Compose Specification. Khoá `version` lỗi thời: Compose v2 bỏ qua và cảnh báo; schema được xác định bởi Compose Specification mới nhất.
</details>

3. `depends_on` có đảm bảo database sẵn sàng không?
<details><summary>Đáp án</summary>

Dạng ngắn chỉ đảm bảo container dependency đã start. Muốn chờ sẵn sàng phải định nghĩa healthcheck cho dependency và dùng `condition: service_healthy`. Kể cả vậy, nó chỉ áp dụng lúc khởi động; ứng dụng vẫn cần retry/reconnect khi dependency gặp sự cố lúc runtime.
</details>

4. Phân biệt `.env`, `env_file` và `environment`.
<details><summary>Đáp án</summary>

`.env` ở project directory dùng cho **interpolation** `${VAR}` trong compose file, không tự vào container. `env_file` nạp các biến từ file vào **container**. `environment` khai báo biến cho container trực tiếp trong YAML và ưu tiên cao hơn `env_file`; `docker compose run -e` ưu tiên cao nhất, `ENV` của image thấp nhất.
</details>

5. Các service trong Compose tìm thấy nhau bằng cách nào?
<details><summary>Đáp án</summary>

Compose tạo user-defined network (mặc định `<project>_default`), gắn mỗi container vào và đặt alias bằng tên service. Embedded DNS của Docker phân giải tên service thành IP container (nhiều replica thì trả nhiều IP). Vì vậy cấu hình dùng `db:5432` thay vì localhost hay IP.
</details>

6. `docker compose down` và `down -v` khác nhau thế nào?
<details><summary>Đáp án</summary>

`down` dừng và xoá container cùng network do Compose tạo, giữ named volume nên dữ liệu còn. `down -v` xoá thêm named volume khai báo trong file và anonymous volume gắn với container → mất dữ liệu. `--rmi local` xoá thêm image do compose build.
</details>

7. Override file và profiles dùng khi nào?
<details><summary>Đáp án</summary>

Override (`compose.override.yaml` tự merge, hoặc `-f a.yaml -f b.yaml`) để thay đổi cấu hình theo môi trường: dev mở port DB, debug; prod dùng image từ registry, giới hạn tài nguyên. Profiles để bật/tắt **nhóm service** tuỳ chọn (tools, monitoring, test) trong cùng file mà không phải tách file.
</details>

8. `docker compose watch` khác bind mount source code thế nào?
<details><summary>Đáp án</summary>

Bind mount chia sẻ cả thư mục hai chiều, chậm trên Docker Desktop và dễ lẫn file nền tảng (như `node_modules`). Watch theo dõi file được chỉ định và chủ động `sync` vào container, `sync+restart`, hoặc `rebuild` image khi file dependency thay đổi; tôn trọng `.dockerignore`/`ignore`. Yêu cầu service có `build` và user container có quyền ghi target.
</details>

9. `docker compose exec` và `docker compose run` khác nhau thế nào?
<details><summary>Đáp án</summary>

`exec` chạy lệnh trong container **đang chạy** của service. `run` tạo **container mới** theo cấu hình service (mặc định không publish port của service, khởi động dependency nếu cần), hợp cho tác vụ một lần như migration, test; thường kèm `--rm`.
</details>

## 🏋️ Bài tập

**Cơ bản**
- Viết `compose.yaml` cho hello-node + Redis (đếm số lượt truy cập bằng `INCR`), Redis có named volume và healthcheck; hello-node `depends_on` Redis `service_healthy`.
- Chạy stack bookstore, dùng `docker compose logs`, `exec`, `ps` để chứng minh `api` chỉ start sau khi `db` healthy (so sánh timestamp trong log).

**Trung bình**
- Thêm service `migrate` chạy Flyway (`flyway/flyway` image) với `profiles: [migrate]` hoặc `depends_on` cho `api` với `condition: service_completed_successfully`.
- Tạo `compose.prod.yaml`: không publish port DB, `restart: always`, giới hạn `memory` cho api, logging driver `json-file` có `max-size`/`max-file`. Kiểm tra bằng `docker compose -f compose.yaml -f compose.prod.yaml config`.
- Chạy hai bản stack song song bằng `-p bookstore-a` và `-p bookstore-b` (đổi port `web` qua biến `${WEB_PORT:-8080}`).

**Nâng cao**
- Thêm profile `monitoring` gồm Prometheus scrape `api:8080/actuator/prometheus` và Grafana; dùng `configs` hoặc bind mount cho `prometheus.yml`.
- Scale `hello` lên 3 bản (`--scale hello=3`), cấu hình Nginx dùng `resolver 127.0.0.11 valid=10s;` và biến trong `proxy_pass` để phân phối request; chứng minh bằng log từng replica.
- Thiết lập `develop.watch` cho bookstore-api: `rebuild` khi `pom.xml` hoặc `src/**` thay đổi; đo thời gian vòng lặp sửa code → thấy kết quả, so với chạy trong IDE.

## 🔗 Tài liệu tham khảo

- [Docker Compose overview](https://docs.docker.com/compose/)
- [Compose file reference (Compose Specification)](https://docs.docker.com/reference/compose-file/)
- [Control startup and shutdown order](https://docs.docker.com/compose/how-tos/startup-order/)
- [Environment variables in Compose](https://docs.docker.com/compose/how-tos/environment-variables/)
- [Using profiles with Compose](https://docs.docker.com/compose/how-tos/profiles/)
- [Merge Compose files](https://docs.docker.com/compose/how-tos/multiple-compose-files/merge/)
- [Use Compose Watch](https://docs.docker.com/compose/how-tos/file-watch/)
- [docker compose CLI reference](https://docs.docker.com/reference/cli/docker/compose/)
- [Compose Specification (GitHub)](https://github.com/compose-spec/compose-spec)
