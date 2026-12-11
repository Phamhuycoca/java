# Bài 15: Container & CI/CD ⭐

> Giai đoạn C#-2: ASP.NET Core Backend · [← Bài trước](14-logging-observability.md) · [Roadmap](ROADMAP.md) · [Bài sau →](16-deploy-cloud.md)

> **Project xuyên suốt – BookstoreApi:** BookstoreApi giờ đã có đủ tính năng, có test và quan sát được, nhưng vẫn chỉ chạy bằng `dotnet run` trên máy dev, còn Postgres, RabbitMQ, Mailpit, Aspire Dashboard thì mỗi cái một lệnh `docker run`. Bài này đóng gói API thành **Docker image** nhỏ, chạy non-root, build nhanh nhờ cache. Migration EF Core được đóng thành **migration bundle** trong một image riêng. Cả hệ thống chạy bằng **một lệnh** `docker compose up`, và một pipeline **GitHub Actions** build → test (gồm Testcontainers) → đẩy image lên **GHCR**.

## 🎯 Mục tiêu

- Viết **Dockerfile multi-stage** cho .NET (`sdk` → `aspnet`), tách bước `restore` để tận dụng layer cache, chạy **non-root**.
- Chọn base image: `aspnet:10.0` (Ubuntu Noble), **chiseled**, `-extra`, Alpine. Biết chúng đánh đổi gì.
- Build image **không cần Dockerfile** bằng `dotnet publish -t:PublishContainer`.
- Đánh giá **trimming / Native AOT / ReadyToRun** cho một API dùng EF Core.
- Áp migration bằng **migration bundle** thay vì `Database.Migrate()` lúc khởi động.
- Viết `compose.yaml` cho api + Postgres + RabbitMQ + Mailpit + Aspire Dashboard, có healthcheck và thứ tự khởi động.
- Viết workflow **GitHub Actions**: restore/build/test → build & push image đa kiến trúc lên GHCR với tag hợp lý.

## 🧰 Chuẩn bị

**Trạng thái BookstoreApi trước bài này:** solution `BookstoreApi.sln` gồm `src/BookstoreApi` (Minimal API, EF Core + PostgreSQL, JWT, outbox + RabbitMQ consumer, Hangfire, upload ảnh qua `IFileStorage`, email MailKit) và `tests/BookstoreApi.Tests` (xUnit v3 + Testcontainers, [Bài 13](13-testing.md)). [Bài 14](14-logging-observability.md) thêm Serilog JSON, `/health/live` + `/health/ready`, OpenTelemetry gửi OTLP tới Aspire Dashboard. Cấu hình đọc từ `ConnectionStrings:Bookstore`, `RabbitMq:Uri`, `Smtp:*`, `Storage:*`, `Jwt:*`. `Jwt:SigningKey` nằm trong user-secrets nên trong container phải truyền bằng biến môi trường.

Cần có: .NET SDK 10, Docker Desktop / Docker Engine có BuildKit (mặc định từ Docker 23), một repo GitHub.

```bash
dotnet --version            # 10.0.x
docker buildx version
docker compose version
```

Kiến thức Docker nên ôn: [Dockerfile](../03-docker/03-dockerfile.md), [tối ưu image](../03-docker/06-image-optimization.md), [Docker Compose](../03-docker/07-docker-compose.md), [Buildx & CI](../03-docker/13-buildx-multiplatform-ci.md).

## 📚 Lý thuyết

### 1. Từ `dotnet publish` đến image

```
 dotnet restore ──► dotnet build ──► dotnet publish -c Release -o out/
                                          │
                     out/: BookstoreApi.dll + *.dll dependency + appsettings*.json
                                          │  (framework-dependent: cần ASP.NET Core runtime)
                                          ▼
      image = base image có ASP.NET Core runtime + thư mục out/ + ENTRYPOINT ["dotnet","BookstoreApi.dll"]
```

Các kiểu publish:

| Kiểu | Lệnh / property | Kết quả | Base image runtime |
|---|---|---|---|
| Framework-dependent (mặc định) | `dotnet publish -c Release` | IL, cần runtime cài sẵn | `aspnet:10.0` |
| Self-contained | `--self-contained -r linux-x64` | Kèm runtime, to hơn | `runtime-deps:10.0` |
| ReadyToRun | `-p:PublishReadyToRun=true -r linux-x64` | IL + mã máy biên dịch trước, khởi động nhanh hơn, file to hơn | `aspnet:10.0` |
| Trimmed | `-p:PublishTrimmed=true` (chỉ self-contained) | Cắt code không dùng | `runtime-deps:10.0` |
| Native AOT | `-p:PublishAot=true` | Một file thực thi native, không JIT | `runtime-deps:10.0` |

Với BookstoreApi, **framework-dependent trên image `aspnet`** là lựa chọn mặc định: các layer runtime dùng chung giữa các image .NET, build đơn giản, không vướng giới hạn của trimming/AOT (mục 5).

### 2. Chọn base image .NET 10

Image chính thức nằm ở `mcr.microsoft.com/dotnet/*`. Từ .NET 10, tag mặc định dựa trên **Ubuntu 24.04 "Noble"**.

| Tag runtime | Nền | Shell / package manager | ICU, tzdata | Ghi chú |
|---|---|---|---|---|
| `aspnet:10.0` | Ubuntu Noble | Có (`bash`, `apt`) | Có | Dễ debug, lớn nhất |
| `aspnet:10.0-alpine` | Alpine (musl) | `sh`, `apk` | Không có ICU mặc định | Nhỏ; khác biệt musl đôi khi gây lỗi native lib |
| `aspnet:10.0-noble-chiseled` | Ubuntu "chiseled" (distroless) | **Không** | **Không** | Nhỏ, ít CVE, **non-root mặc định** |
| `aspnet:10.0-noble-chiseled-extra` | như trên | **Không** | **Có** | Cho app cần culture/timezone |
| `runtime-deps:10.0-noble-chiseled` | như trên | Không | Không | Cho self-contained / AOT / migration bundle |

**Chiseled** chỉ chứa đúng các file runtime cần: không shell, không `apt`, không `curl`. Vì thế bề mặt tấn công nhỏ và ít CVE phải vá. Đổi lại, bạn không `docker exec ... bash` vào được, và **lệnh `HEALTHCHECK` dùng `curl` không chạy được** (xem mục 6).

BookstoreApi format tiền VND theo culture `vi-VN` trong email và dùng múi giờ, nên chọn **`noble-chiseled-extra`**. Bản chiseled thường không có ICU nên chạy ở chế độ globalization invariant: `CultureInfo("vi-VN")` không còn format đúng kiểu Việt Nam.

Mọi image .NET từ bản 8 đều có sẵn user **`app`** (UID `1654`, biến `APP_UID`) và mặc định lắng nghe **cổng 8080** (`ASPNETCORE_HTTP_PORTS=8080`). Port dưới 1024 cần quyền root, nên app non-root không thể nghe cổng 80. Chi tiết port xem [Bài 1](01-aspnet-core-hosting.md).

### 3. Dockerfile multi-stage và layer cache

```
 Stage build (sdk:10.0, ~800MB)                    Stage final (aspnet chiseled-extra)
 ┌───────────────────────────────────┐             ┌────────────────────────────┐
 │ COPY *.csproj         ← ít thay đổi│             │ /app: BookstoreApi.dll ... │
 │ RUN dotnet restore    ← cache!     │  COPY out ► │ USER 1654                  │
 │ COPY src/             ← hay đổi    │             │ ENTRYPOINT dotnet ...      │
 │ RUN dotnet publish                 │             └────────────────────────────┘
 └───────────────────────────────────┘              SDK, source code, obj/ KHÔNG vào image cuối
```

Docker cache theo từng instruction. Nếu `COPY . .` đứng trước `restore` thì mỗi lần sửa một dòng code, toàn bộ NuGet bị tải lại. Ta copy **chỉ file `.csproj`** (và `Directory.Build.props`, `Directory.Packages.props`, `NuGet.config` nếu có) rồi restore. Layer restore chỉ bị build lại khi dependency đổi.

Thêm hai kỹ thuật của BuildKit:

- `RUN --mount=type=cache,target=/root/.nuget/packages`: thư mục NuGet được giữ giữa các lần build trên cùng máy, kể cả khi layer restore bị build lại.
- `FROM --platform=$BUILDPLATFORM` + `dotnet publish -a $TARGETARCH`: SDK chạy native trên máy build và **cross-compile** cho arm64/amd64. Không cần emulation QEMU, nhanh hơn nhiều so với chạy SDK giả lập ([Docker Bài 13](../03-docker/13-buildx-multiplatform-ci.md)).

> ☕ **So với Spring:** Spring tách layer bằng *layered jar* (dependencies / spring-boot-loader / application) để layer dependency được cache. .NET không cần bước extract đó: tách `COPY *.csproj` + `restore` là đủ cho cache phía build. Ở image cuối, phần dependency vẫn nằm chung thư mục publish. Xem [Spring Bài 15](../02-spring-boot/15-packaging-container.md).

### 4. Build image không cần Dockerfile: `PublishContainer`

Từ .NET 8, SDK tự build được OCI image: `dotnet publish /t:PublishContainer` (viết `-t:` cũng được). Cách này không cần Dockerfile, và **không cần Docker daemon** nếu đẩy thẳng lên registry.

```bash
dotnet publish src/BookstoreApi -c Release --os linux --arch x64 /t:PublishContainer \
  -p ContainerFamily=noble-chiseled-extra \
  -p ContainerRepository=bookstore-api \
  -p ContainerImageTag=dev
# → image bookstore-api:dev trong Docker local, base mcr.microsoft.com/dotnet/aspnet:10.0-noble-chiseled-extra
```

Hoặc khai báo trong `.csproj`:

```xml
<PropertyGroup>
  <ContainerRepository>bookstore-api</ContainerRepository>
  <ContainerFamily>noble-chiseled-extra</ContainerFamily>
  <ContainerImageTags>1.4.0;latest</ContainerImageTags>
  <!-- <ContainerRegistry>ghcr.io</ContainerRegistry> → push thẳng, dùng credential của `docker login` -->
</PropertyGroup>
```

| | Dockerfile | `PublishContainer` |
|---|---|---|
| Cần Docker để build | Có | Không (khi push thẳng registry) |
| Tùy biến (thêm file, nhiều stage, stage migrator) | Toàn quyền | Hạn chế: label, env, port, user, base image |
| Non-root, port 8080 | Tự viết | Mặc định |
| Đa kiến trúc | Buildx | `ContainerRuntimeIdentifiers` (SDK mới) |
| Người đọc không biết .NET | Dễ hiểu | Phải biết MSBuild |

BookstoreApi dùng **Dockerfile** vì cần thêm stage migration bundle và thư mục `uploads` có quyền ghi. `PublishContainer` rất hợp với service đơn giản và với CI không có Docker.

> ☕ **So với Spring:** `PublishContainer` có vai trò giống **Jib** / `spring-boot:build-image` (Buildpacks): build image từ công cụ build, không cần Dockerfile.

### 5. Trimming, Native AOT, ReadyToRun: có nên dùng cho BookstoreApi?

**Native AOT** biên dịch cả app thành mã máy lúc publish. App khởi động trong vài chục ms, RAM thấp, image `runtime-deps` chỉ vài chục MB. Điều kiện là mọi code phải **trim-safe**, tức không dùng reflection động mà trình biên dịch không phân tích được.

| Thành phần BookstoreApi | Tương thích AOT/trim? |
|---|---|
| Minimal API | ✅ qua Request Delegate Generator; dùng `WebApplication.CreateSlimBuilder` |
| `System.Text.Json` | ⚠️ phải khai báo `JsonSerializerContext` (source generation) cho mọi DTO |
| MVC Controller | ❌ không hỗ trợ |
| **EF Core** | ⚠️ mới ở mức **experimental** (compiled model + precompiled queries, `dotnet ef dbcontext optimize --precompile-queries --nativeaot`), còn nhiều giới hạn với LINQ động |
| Serilog `ReadFrom.Configuration`, FluentValidation, Hangfire, AWSSDK | ❌ / ⚠️ dùng reflection, phát cảnh báo trim (IL2026, IL3050) |

**Kết luận cho BookstoreApi: không dùng Native AOT hay trimming.** Lợi ích chính của AOT là cold start và bộ nhớ. Lợi ích đó rất đáng giá cho function/serverless hoặc sidecar nhỏ, nhưng ít giá trị với một API chạy lâu dài, 2–3 replica. Rủi ro lỗi runtime do trim thì lại lớn. Nếu cần khởi động nhanh hơn một chút, thử **ReadyToRun** (`<PublishReadyToRun>true</PublishReadyToRun>` + RID). Nó không bắt buộc code trim-safe, chỉ làm image to hơn. Đo trước khi quyết định.

Khi nào AOT hợp lý: service mới, nhỏ, Minimal API + Dapper (không EF), chạy trên Lambda/Container Apps scale-to-zero. Tạo thử bằng `dotnet new webapiaot`. Build AOT trong Docker cần `clang` và `zlib1g-dev` ở stage build.

### 6. Healthcheck trong container

`/health/live` và `/health/ready` ([Bài 14](14-logging-observability.md)) là HTTP endpoint. Ai gọi chúng?

| Môi trường | Cơ chế | Cần gì trong image |
|---|---|---|
| Kubernetes | `httpGet` probe do kubelet gọi | **Không cần gì** ([Bài 16](16-deploy-cloud.md)) |
| Azure Container Apps / App Service | Probe/health check của nền tảng | Không cần gì |
| Docker / Compose | `HEALTHCHECK` / `healthcheck:` chạy **lệnh bên trong container** | Cần `curl`/`wget`, mà chiseled không có |

Với image chiseled, có ba cách: (1) bỏ healthcheck cho service API trong compose và chỉ healthcheck các dependency; (2) dùng image `aspnet:10.0` có shell cho môi trường compose; (3) copy vào image một binary probe nhỏ, ví dụ một console app AOT gọi `/health/live`. BookstoreApi chọn (1): compose chủ yếu cho dev và demo, còn production dùng probe HTTP của nền tảng.

### 7. Migration khi chạy trong container: migration bundle

[Bài 6](06-ef-core.md) đã chỉ ra `Database.MigrateAsync()` lúc khởi động chỉ hợp với dev: nhiều replica sẽ tranh nhau migrate, và app cần quyền DDL. Cách cho production là **migration bundle**: một file thực thi độc lập chứa các migration, chạy **một lần**, như một bước riêng **trước khi** phiên bản mới nhận traffic.

```bash
dotnet new tool-manifest                      # tạo .config/dotnet-tools.json (commit file này)
dotnet tool install dotnet-ef                 # dotnet-ef thành local tool, CI/Docker dùng cùng version
dotnet ef migrations bundle --project src/BookstoreApi -o efbundle --self-contained -r linux-x64
ConnectionStrings__Bookstore="Host=...;Password=..." ./efbundle   # áp các migration còn thiếu
```

| Cách | Cần SDK lúc deploy | Idempotent | Dùng khi |
|---|---|---|---|
| `MigrateAsync()` lúc startup | Không | Có (có lock từ EF 9) | Dev, demo, một instance |
| `dotnet ef database update` | **Có** | Có | Máy dev |
| SQL script `--idempotent` | Không | Có | Có DBA review/chạy tay |
| **Migration bundle** | Không | Có | ✅ CI/CD, K8s Job, Container Apps Job |

Bundle chạy `Program.cs` của bạn tới đoạn `builder.Build()` để lấy `DbContext`. Vì vậy nó đọc cấu hình y như app: truyền `ConnectionStrings__Bookstore` bằng biến môi trường là đủ. Nhờ thế bundle không vướng dòng `?? throw new InvalidOperationException("Missing connection string 'Bookstore'")` trong `Program.cs`. Đây cũng là lý do [Bài 14](14-logging-observability.md) bỏ qua `HostAbortedException` trong khối `catch`.

### 8. CI/CD cho .NET với GitHub Actions

```
 push / PR ──► job build-test (ubuntu-latest, có Docker)
               restore → build → ef has-pending-model-changes → test (unit + Testcontainers)
                   │ pass, và là push lên main hoặc tag v*
                   ▼
              job image: buildx (amd64 + arm64, cache gha) → push ghcr.io/<owner>/bookstore-api
                                                            → push ghcr.io/<owner>/bookstore-api-migrator
                   ▼
              (Bài 16) deploy: chạy migrator → rollout API
```

Tag image theo quy ước:

| Sự kiện | Tag sinh ra | Dùng để |
|---|---|---|
| Push `main` | `main`, `sha-3f2c1ab` | Deploy staging; `sha-*` là tag bất biến, truy được về commit |
| Push tag `v1.4.0` | `1.4.0`, `1.4`, `latest` | Release production |
| Pull request | Không push | Chỉ build + test |

Production nên deploy bằng tag bất biến (`1.4.0`, `sha-…`) hoặc digest, **không** dùng `latest`.

> ☕ **So với Spring:** pipeline giống hệt [Spring Bài 16](../02-spring-boot/16-ci-cd.md): `setup-java` + `mvn verify` đổi thành `setup-dotnet` + `dotnet test`, còn phần `docker/*-action` giữ nguyên. Testcontainers chạy trên runner `ubuntu-latest` mà không cần cấu hình thêm, ở cả hai bên.

## 🛠️ Áp dụng vào BookstoreApi

| File | Thay đổi |
|---|---|
| `Dockerfile` | **Mới** – multi-stage: `build` → `final` (API) và `migrator` (bundle) |
| `.dockerignore` | **Mới** |
| `.config/dotnet-tools.json` | **Mới** – `dotnet-ef` dạng local tool |
| `global.json` | **Mới** – ghim SDK 10 cho dev, CI, Docker |
| `compose.yaml`, `.env.example` | **Mới** – api + migrate + Postgres + RabbitMQ + Mailpit + Aspire Dashboard |
| `.github/workflows/ci.yml` | **Mới** – build/test → push GHCR |
| `.gitignore` | **Sửa** – thêm `.env`, `efbundle` |

### Bước 1 – `global.json` và local tool

```json
// global.json – mọi nơi build bằng cùng một SDK feature band
{ "sdk": { "version": "10.0.100", "rollForward": "latestFeature" } }
```

```bash
dotnet new tool-manifest
dotnet tool install dotnet-ef        # ghi version vào .config/dotnet-tools.json
dotnet tool restore                  # máy khác / CI / Docker chỉ cần lệnh này
```

### Bước 2 – `.dockerignore`

```gitignore
# Build context chỉ cần src/; loại bin/obj để không lẫn file restore của Windows/macOS vào Linux
**/bin/
**/obj/
**/.vs/
**/.idea/
**/*.user
**/uploads/
tests/
.git/
.github/
.env
efbundle
```

Nếu quên loại `obj/`, file `project.assets.json` từ máy Windows bị copy vào image và đè kết quả restore trong container. Lỗi build lúc đó rất khó hiểu.

### Bước 3 – Dockerfile

```dockerfile
# syntax=docker/dockerfile:1

############################################
# Stage 1: restore + publish (chạy native trên máy build, cross-compile cho TARGETARCH)
############################################
FROM --platform=$BUILDPLATFORM mcr.microsoft.com/dotnet/sdk:10.0 AS build
ARG TARGETARCH
ARG CONFIGURATION=Release
WORKDIR /src

# 1) Chỉ file khai báo dependency → layer restore được cache khi chỉ sửa code
#    (có Directory.Build.props / Directory.Packages.props / NuGet.config thì COPY thêm ở đây)
COPY global.json ./
COPY src/BookstoreApi/BookstoreApi.csproj src/BookstoreApi/
RUN --mount=type=cache,id=nuget,target=/root/.nuget/packages \
    dotnet restore src/BookstoreApi/BookstoreApi.csproj -a $TARGETARCH

# 2) Source code
COPY src/ src/
RUN --mount=type=cache,id=nuget,target=/root/.nuget/packages \
    dotnet publish src/BookstoreApi/BookstoreApi.csproj -c $CONFIGURATION -a $TARGETARCH \
        --no-restore -o /app/publish -p:UseAppHost=false \
 && mkdir -p /app/uploads

############################################
# Stage 2: migration bundle (file thực thi self-contained)
############################################
FROM build AS migrator-build
ARG TARGETARCH
COPY .config/dotnet-tools.json .config/
RUN dotnet tool restore
RUN --mount=type=cache,id=nuget,target=/root/.nuget/packages \
    RID=$([ "$TARGETARCH" = "arm64" ] && echo linux-arm64 || echo linux-x64) \
 && dotnet ef migrations bundle --project src/BookstoreApi/BookstoreApi.csproj \
        --configuration Release --self-contained -r $RID -o /app/efbundle --force

FROM mcr.microsoft.com/dotnet/runtime-deps:10.0-noble-chiseled-extra AS migrator
WORKDIR /app
COPY --from=migrator-build /app/efbundle .
USER $APP_UID
ENTRYPOINT ["./efbundle"]

############################################
# Stage 3: runtime API (đặt cuối → `docker build .` không chỉ --target vẫn ra image API)
############################################
FROM mcr.microsoft.com/dotnet/aspnet:10.0-noble-chiseled-extra AS final
WORKDIR /app
# File app thuộc root, user app chỉ đọc được → không tự sửa được binary của chính mình
COPY --from=build /app/publish .
# Riêng thư mục uploads (LocalFileStorage) thuộc user app (1654 = $APP_UID) để ghi được
COPY --from=build --chown=1654:1654 /app/uploads ./uploads
USER $APP_UID
EXPOSE 8080
# Exec form: dotnet là PID 1, nhận SIGTERM trực tiếp → graceful shutdown (Bài 16)
ENTRYPOINT ["dotnet", "BookstoreApi.dll"]
```

Giải thích các điểm dễ sai:

- `-a $TARGETARCH`: SDK nhận được cả `amd64` lẫn `x64`, nên truyền thẳng biến của Buildx vào được. Lệnh `ef migrations bundle` cần RID chuẩn (`linux-x64`), vì thế mới có dòng đổi tên ở stage 2.
- `-p:UseAppHost=false`: không sinh file thực thi `BookstoreApi` (apphost), vì ta chạy bằng `dotnet BookstoreApi.dll`.
- Stage `final` và `migrator` **không có lệnh `RUN`**, nên build arm64 trên máy amd64 không cần QEMU.
- `USER $APP_UID` là **UID số**. Kubernetes cần UID dạng số để kiểm tra `runAsNonRoot` ([Bài 16](16-deploy-cloud.md)).

```bash
docker build -t bookstore-api:dev .                              # image API (stage cuối)
docker build --target migrator -t bookstore-api-migrator:dev .   # image migration
docker images | grep bookstore                                    # so kích thước với image sdk
docker run --rm bookstore-api:dev --version 2>/dev/null; docker inspect bookstore-api:dev --format '{{.Config.User}}'   # → 1654
```

Sửa một dòng trong `BookService.cs` rồi build lại: output báo `CACHED` ở bước `dotnet restore`, chỉ bước `publish` chạy lại.

### Bước 4 – `compose.yaml`

```yaml
# compose.yaml – chạy cả hệ thống: docker compose up --build
name: bookstore

services:
  db:
    image: postgres:17
    environment:
      POSTGRES_DB: bookstore
      POSTGRES_USER: bookstore
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?set POSTGRES_PASSWORD in .env}
    volumes:
      - pgdata:/var/lib/postgresql/data
    ports: ["5432:5432"]                       # chỉ để dev kết nối bằng tool; bỏ ở môi trường thật
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U bookstore -d bookstore"]
      interval: 5s
      timeout: 3s
      retries: 10

  rabbitmq:
    image: rabbitmq:4-management
    environment:
      RABBITMQ_DEFAULT_USER: bookstore
      RABBITMQ_DEFAULT_PASS: ${RABBITMQ_PASSWORD:?set RABBITMQ_PASSWORD in .env}
    ports: ["15672:15672"]                     # management UI
    healthcheck:
      test: ["CMD", "rabbitmq-diagnostics", "-q", "ping"]
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 20s

  mailpit:
    image: axllent/mailpit
    ports: ["8025:8025"]                       # web UI xem email

  aspire-dashboard:
    image: mcr.microsoft.com/dotnet/aspire-dashboard:latest   # ghim version cụ thể khi dùng lâu dài
    environment:
      ASPIRE_DASHBOARD_UNSECURED_ALLOW_ANONYMOUS: "true"
    ports: ["18888:18888"]                     # UI; OTLP gRPC trong mạng compose: aspire-dashboard:18889

  migrate:
    build: { context: ., target: migrator }
    image: bookstore-api-migrator:dev
    environment:
      ConnectionStrings__Bookstore: Host=db;Port=5432;Database=bookstore;Username=bookstore;Password=${POSTGRES_PASSWORD}
    depends_on:
      db: { condition: service_healthy }
    restart: "no"

  api:
    build: { context: ., target: final }
    image: bookstore-api:dev
    ports: ["8080:8080"]
    environment:
      ASPNETCORE_ENVIRONMENT: Production
      ConnectionStrings__Bookstore: Host=db;Port=5432;Database=bookstore;Username=bookstore;Password=${POSTGRES_PASSWORD}
      RabbitMq__Uri: amqp://bookstore:${RABBITMQ_PASSWORD}@rabbitmq:5672
      Smtp__Host: mailpit
      Smtp__Port: "1025"
      Storage__Provider: Local
      Jwt__SigningKey: ${JWT_SIGNING_KEY:?set JWT_SIGNING_KEY in .env}
      OTEL_EXPORTER_OTLP_ENDPOINT: http://aspire-dashboard:18889
      OTEL_SERVICE_NAME: bookstore-api
      OTEL_RESOURCE_ATTRIBUTES: deployment.environment=compose
    volumes:
      - uploads:/app/uploads                   # volume mới nhận owner 1654 từ thư mục trong image
    depends_on:
      migrate: { condition: service_completed_successfully }   # chỉ chạy khi migrate thành công
      rabbitmq: { condition: service_healthy }
      mailpit: { condition: service_started }
      aspire-dashboard: { condition: service_started }
    restart: unless-stopped

volumes:
  pgdata:
  uploads:
```

```bash
# .env.example – commit file này; copy thành .env (đã gitignore) rồi điền giá trị
POSTGRES_PASSWORD=secret
RABBITMQ_PASSWORD=secret
JWT_SIGNING_KEY=thay-bang-chuoi-ngau-nhien-it-nhat-32-byte
```

Các điểm cần chú ý:

- Bên trong mạng compose, service gọi nhau bằng **tên service** (`db`, `rabbitmq`, `mailpit`), không phải `localhost`. Đây là lỗi số một khi chuyển từ `dotnet run` sang compose.
- `${VAR:?message}` làm `docker compose` dừng ngay với thông báo rõ ràng khi thiếu biến, thay vì chạy với giá trị rỗng.
- Mật khẩu đặt trong URI `amqp://` phải được URL-encode nếu có ký tự `@ : / %`.
- API không có `healthcheck:` vì image chiseled không có `curl` (mục 6). Thứ tự khởi động được đảm bảo bằng `depends_on` + `condition`.
- `ASPNETCORE_ENVIRONMENT: Production` giúp thấy app chạy giống production: không có trang lỗi chi tiết, không user-secrets. Nếu `Program.cs` chỉ map OpenAPI ở Development thì sẽ không có `/openapi`.

```bash
cp .env.example .env
docker compose up --build -d
docker compose ps                         # migrate: Exited (0); api: Up
docker compose logs migrate               # "Applying migration '2026..._InitialCreate'" hoặc "No migrations were applied"
curl -s localhost:8080/health/ready       # {"status":"Healthy","checks":[{"name":"postgres",...},{"name":"rabbitmq",...}]}
# Đăng nhập + đặt đơn → email ở http://localhost:8025, trace ở http://localhost:18888
docker compose down                       # giữ volume; thêm -v để xóa dữ liệu
```

### Bước 5 – GitHub Actions: build, test, push GHCR

```yaml
# .github/workflows/ci.yml
name: ci

on:
  push:
    branches: [main]
    tags: ["v*.*.*"]
  pull_request:
    branches: [main]

concurrency:                                  # commit mới hủy run cũ của cùng ref
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

env:
  DOTNET_NOLOGO: true
  DOTNET_CLI_TELEMETRY_OPTOUT: true

jobs:
  build-test:
    runs-on: ubuntu-latest                    # có sẵn Docker → Testcontainers chạy được
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-dotnet@v4
        with:
          global-json-file: global.json       # cùng SDK với dev và Dockerfile

      - uses: actions/cache@v4
        with:
          path: ~/.nuget/packages
          key: nuget-${{ runner.os }}-${{ hashFiles('**/*.csproj', 'global.json') }}
          restore-keys: nuget-${{ runner.os }}-

      - run: dotnet tool restore
      - run: dotnet restore BookstoreApi.sln
      - run: dotnet build BookstoreApi.sln -c Release --no-restore

      - name: Fail nếu model EF đổi mà quên tạo migration
        run: dotnet ef migrations has-pending-model-changes --project src/BookstoreApi --no-build --configuration Release

      - name: Test (unit + integration với Testcontainers PostgreSQL)
        run: dotnet test BookstoreApi.sln -c Release --no-build --logger trx --results-directory TestResults

      - uses: actions/upload-artifact@v4
        if: always()                          # giữ kết quả cả khi test fail
        with:
          name: test-results
          path: TestResults

  image:
    needs: build-test
    if: github.event_name == 'push'           # PR chỉ build + test, không push
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write                         # GITHUB_TOKEN được push lên GHCR của repo
    steps:
      - uses: actions/checkout@v4

      # Không cần setup-qemu-action: Dockerfile cross-compile bằng $BUILDPLATFORM
      - uses: docker/setup-buildx-action@v3

      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - id: meta
        uses: docker/metadata-action@v5
        with:
          images: ghcr.io/${{ github.repository_owner }}/bookstore-api
          tags: |
            type=ref,event=branch
            type=semver,pattern={{version}}
            type=semver,pattern={{major}}.{{minor}}
            type=sha

      - name: Build & push API image
        uses: docker/build-push-action@v6
        with:
          context: .
          target: final
          platforms: linux/amd64,linux/arm64
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha,scope=api
          cache-to: type=gha,mode=max,scope=api

      - id: meta-migrator
        uses: docker/metadata-action@v5
        with:
          images: ghcr.io/${{ github.repository_owner }}/bookstore-api-migrator
          tags: |
            type=ref,event=branch
            type=semver,pattern={{version}}
            type=sha

      - name: Build & push migrator image
        uses: docker/build-push-action@v6
        with:
          context: .
          target: migrator
          platforms: linux/amd64,linux/arm64
          push: true
          tags: ${{ steps.meta-migrator.outputs.tags }}
          labels: ${{ steps.meta-migrator.outputs.labels }}
          cache-from: type=gha,scope=api      # dùng chung cache stage build với image API
          cache-to: type=gha,mode=max,scope=migrator
```

Ghi chú:

- **Tên image trên GHCR phải viết thường.** `metadata-action` tự chuyển `images` về chữ thường. Nếu tự ghép tag bằng tay từ `github.repository_owner` có chữ hoa thì push sẽ lỗi.
- `type=sha` sinh tag `sha-<7 ký tự>`. Khi push tag `v1.4.0`, `metadata-action` (mặc định `flavor: latest=auto`) tự thêm `latest`.
- API và migrator **cùng tag** (`1.4.0`, `sha-…`), nên bước deploy ở [Bài 16](16-deploy-cloud.md) chạy migrator đúng phiên bản trước khi rollout API.
- Package GHCR mới tạo mặc định ở chế độ **private**. Cluster muốn pull thì cần `imagePullSecret`, hoặc bạn chuyển package sang public trong phần Settings của package.
- Nên thêm bước quét lỗ hổng (Trivy) và ký image (cosign), sinh SBOM/provenance (`sbom: true`, `provenance: mode=max` trong `build-push-action`). Xem [Docker Bài 13](../03-docker/13-buildx-multiplatform-ci.md).

Muốn dùng `PublishContainer` thay Dockerfile trong CI, thay hai bước build-push bằng:

```bash
dotnet publish src/BookstoreApi -c Release --os linux --arch x64 /t:PublishContainer \
  -p ContainerRegistry=ghcr.io -p ContainerRepository=${OWNER_LOWER}/bookstore-api \
  -p ContainerImageTags='"1.4.0;sha-3f2c1ab"'     # nhiều tag: bọc trong nháy kép để MSBuild không tách ở dấu ;
```

## ⚠️ Lỗi thường gặp & Best practices

- **`COPY . .` trước `dotnet restore`**: mỗi lần sửa code là tải lại toàn bộ NuGet. Copy `.csproj` trước, restore, rồi mới copy source.
- **Thiếu `.dockerignore`**: `bin/`, `obj/` từ máy dev lọt vào context. Build lỗi khó hiểu, context nặng hàng trăm MB, có thể lộ cả `.env`.
- **Dùng image `sdk` để chạy production**: image ~800MB, có compiler và các công cụ, nhiều CVE. Luôn dùng multi-stage và runtime image.
- **Hard-code `ASPNETCORE_URLS=http://+:80`** khi đang chạy non-root: app không bind được cổng 80 (permission denied). Giữ 8080 mặc định.
- **Chiseled + culture**: format tiền hoặc ngày sai, hoặc lỗi `CultureNotFoundException` khi tạo culture. Dùng `-extra` hoặc chủ động bật `InvariantGlobalization`.
- **`UseHttpsRedirection` trong container chỉ có HTTP**: log cảnh báo "Failed to determine the https port", hoặc redirect vòng lặp phía sau proxy. TLS kết thúc ở ingress/load balancer, nên app chỉ cần biết scheme gốc qua forwarded headers ([Bài 16](16-deploy-cloud.md)).
- **Gọi `MigrateAsync()` khi start ở production** với nhiều replica: tranh chấp, và app phải có quyền DDL. Dùng migration bundle như một bước riêng.
- **Lưu file upload vào filesystem của container**: dữ liệu mất khi container bị tạo lại, và các replica không thấy file của nhau. Compose dùng named volume cho dev, production dùng S3/Blob ([Bài 12](12-files-email.md)).
- **Secret trong `Dockerfile` (`ENV Jwt__SigningKey=...`) hoặc `compose.yaml`**: secret nằm vĩnh viễn trong layer và trong git. Truyền lúc chạy bằng `.env` (gitignore), secret của CI, hoặc secret store.
- **Tag `latest` cho deploy**: không biết đang chạy phiên bản nào, rollback không được. Deploy bằng `1.4.0`, `sha-…` hoặc digest.
- Best practice: ghim SDK bằng `global.json`, ghim base image theo minor/digest và để Dependabot/Renovate cập nhật. Image .NET được vá bảo mật hằng tháng (Patch Tuesday), nên rebuild định kỳ kể cả khi code không đổi.
- Best practice: CI chạy `dotnet ef migrations has-pending-model-changes` để chặn trường hợp sửa entity mà quên tạo migration.

## 💼 Câu hỏi phỏng vấn

1. Vì sao Dockerfile .NET thường copy `.csproj` rồi `dotnet restore` trước khi copy source?
<details><summary>Đáp án</summary>

Docker cache theo từng instruction, và một layer bị build lại khi input của nó đổi. File `.csproj` (và các file props, `NuGet.config`) chỉ đổi khi dependency đổi, còn source đổi liên tục. Tách ra thì layer `restore`, vốn tốn thời gian tải NuGet, được dùng lại từ cache ở hầu hết các lần build. Có thể dùng thêm `RUN --mount=type=cache` cho `~/.nuget/packages` để kể cả khi phải restore lại cũng không tải lại toàn bộ.
</details>

2. Image chiseled là gì? Đổi lại những gì?
<details><summary>Đáp án</summary>

Là image Ubuntu được "đẽo" chỉ còn các file runtime cần (kiểu distroless): không shell, không package manager, không công cụ, mặc định chạy user non-root `app` (UID 1654). Lợi ích: nhỏ, ít CVE, bề mặt tấn công thấp, kẻ tấn công có RCE cũng không có shell để dùng. Đổi lại: không `exec` vào debug được (phải dùng `kubectl debug` với ephemeral container hoặc `dotnet-monitor`), không dùng được `HEALTHCHECK` dạng `curl`, không cài thêm gói lúc build ở stage cuối được. Bản thường không có ICU/tzdata, nên app cần culture hoặc múi giờ phải dùng `-extra`.
</details>

3. `dotnet publish /t:PublishContainer` khác Dockerfile thế nào? Khi nào chọn cái nào?
<details><summary>Đáp án</summary>

`PublishContainer` cho SDK tự tạo OCI image từ output publish: không cần Dockerfile, không cần Docker daemon nếu push thẳng registry, mặc định non-root và port 8080, cấu hình qua MSBuild property (`ContainerFamily`, `ContainerRepository`, `ContainerImageTags`...). Dockerfile linh hoạt hơn: nhiều stage, thêm file, quyền thư mục, stage phụ (migration bundle), cài native dependency, và quen thuộc với người không làm .NET. Chọn `PublishContainer` cho service đơn giản hoặc khi CI không có Docker. Chọn Dockerfile khi cần tùy biến hoặc muốn thống nhất cách build với các service ngôn ngữ khác.
</details>

4. Có nên publish Native AOT cho một Web API dùng EF Core không?
<details><summary>Đáp án</summary>

Thường là không. Native AOT đòi hỏi toàn bộ code trim-safe: Minimal API với `CreateSlimBuilder`, JSON source generation, không MVC controller. EF Core mới hỗ trợ AOT ở mức experimental (compiled model, precompiled queries), và nhiều thư viện phổ biến (Serilog đọc config, FluentValidation, Hangfire) dùng reflection. Lợi ích chính là khởi động nhanh và RAM thấp, rất quan trọng với serverless/scale-to-zero nhưng ít giá trị với API chạy lâu dài. Lựa chọn trung gian là ReadyToRun (biên dịch trước một phần, vẫn có JIT), không yêu cầu trim-safe. Quyết định nên dựa trên số đo.
</details>

5. Migration bundle là gì và vì sao tốt hơn gọi `Database.Migrate()` lúc app khởi động?
<details><summary>Đáp án</summary>

Bundle là file thực thi (có thể self-contained) do `dotnet ef migrations bundle` sinh ra, chứa các migration và logic áp chúng. Nó không cần SDK hay source khi chạy, và nhận connection string qua cấu hình. Nó chạy như một bước riêng trong pipeline hoặc K8s Job, một lần, trước khi phiên bản mới nhận traffic. Gọi `Migrate()` lúc start thì mọi replica đều cố migrate (tranh chấp, startup chậm, probe fail), tài khoản DB của app phải có quyền DDL, và lỗi migration làm mọi pod crash-loop thay vì dừng deploy từ sớm.
</details>

6. Làm sao để image đa kiến trúc (amd64 + arm64) cho .NET build nhanh trong CI?
<details><summary>Đáp án</summary>

Cho stage build chạy trên kiến trúc của máy build (`FROM --platform=$BUILDPLATFORM ...sdk`) và cross-compile bằng `dotnet restore/publish -a $TARGETARCH`. IL vốn độc lập kiến trúc nên việc này an toàn. Stage runtime chỉ `COPY`, không `RUN`, nên không cần QEMU emulation. Nếu chạy SDK dưới emulation arm64 thì build có thể chậm gấp nhiều lần. Kết hợp thêm cache `type=gha` của Buildx.
</details>

7. Trong CI, tag image thế nào là hợp lý? Vì sao không deploy bằng `latest`?
<details><summary>Đáp án</summary>

Mỗi build từ `main` gắn tag bất biến theo commit (`sha-3f2c1ab`), kèm tên nhánh cho tiện. Release gắn semver (`1.4.0`, `1.4`) và có thể thêm `latest` cho người dùng thủ công. Deploy luôn trỏ tới tag bất biến hoặc digest, nhờ đó biết chính xác phiên bản đang chạy, rollback bằng cách trỏ lại tag cũ, và node không pull nhầm phiên bản khác. `latest` là tag di động: cùng manifest K8s nhưng mỗi node có thể chạy image khác nhau tùy thời điểm pull.
</details>

## 🏋️ Bài tập

**Cơ bản**
- Viết Dockerfile và `.dockerignore` như Bước 2–3. So kích thước image khi base là `aspnet:10.0`, `aspnet:10.0-noble-chiseled-extra`, `aspnet:10.0-alpine` (`docker images`).
- Sửa một file `.cs` rồi build lại, xác nhận bước restore báo `CACHED`. Thử đổi thứ tự để `COPY src/` đứng trước restore và đo lại thời gian.
- Chạy `docker compose up --build`, đặt một đơn hàng, kiểm tra email trên Mailpit và trace trên Aspire Dashboard.

**Trung bình**
- Build image bằng `dotnet publish /t:PublishContainer` với `ContainerFamily=noble-chiseled-extra`, rồi so sánh layer với image từ Dockerfile bằng `docker history`.
- Đổi `ConnectionStrings__Bookstore` trong compose sang mật khẩu sai: quan sát `migrate` thoát mã khác 0 và `api` không được khởi động.
- Đẩy workflow lên một repo GitHub, mở PR (chỉ build + test), merge vào `main` (push `main`, `sha-…`), tạo tag `v0.1.0` (push `0.1.0`, `0.1`, `latest`). Xem package trên GHCR.

**Nâng cao**
- Tạo project console `HealthProbe` publish Native AOT (gọi `http://localhost:8080/health/live`, thoát 0/1), copy vào image chiseled và thêm `HEALTHCHECK CMD ["/app/healthprobe"]`. So sánh với việc không có healthcheck.
- Thử publish BookstoreApi với `PublishAot=true` (trên một nhánh riêng): liệt kê các cảnh báo IL2026/IL3050, phân loại theo thư viện, và viết vài dòng kết luận có nên đi tiếp không.
- Thêm vào workflow bước quét image bằng Trivy (fail khi có CVE `CRITICAL`) và ký image bằng cosign keyless.

## 🔗 Tài liệu tham khảo

- [Containerize a .NET app (Dockerfile)](https://learn.microsoft.com/dotnet/core/docker/build-container)
- [Containerize a .NET app with dotnet publish](https://learn.microsoft.com/dotnet/core/containers/sdk-publish) · [Container image customization](https://learn.microsoft.com/dotnet/core/containers/publish-configuration)
- [.NET container images (tags, chiseled, non-root)](https://learn.microsoft.com/dotnet/core/docker/container-images) · [dotnet/dotnet-docker samples](https://github.com/dotnet/dotnet-docker/tree/main/samples)
- [Native AOT deployment](https://learn.microsoft.com/dotnet/core/deploying/native-aot/) · [ASP.NET Core support for Native AOT](https://learn.microsoft.com/aspnet/core/fundamentals/native-aot) · [EF Core NativeAOT and precompiled queries](https://learn.microsoft.com/ef/core/performance/nativeaot-and-precompiled-queries)
- [Applying migrations – bundles](https://learn.microsoft.com/ef/core/managing-schemas/migrations/applying#bundles)
- [Building and testing .NET with GitHub Actions](https://docs.github.com/actions/use-cases-and-examples/building-and-testing/building-and-testing-net) · [Working with the Container registry (GHCR)](https://docs.github.com/packages/working-with-a-github-packages-registry/working-with-the-container-registry)
- [docker/metadata-action](https://github.com/docker/metadata-action) · [docker/build-push-action](https://github.com/docker/build-push-action)
- Docker: [Bài 3 – Dockerfile](../03-docker/03-dockerfile.md) · [Bài 6 – Tối ưu image](../03-docker/06-image-optimization.md) · [Bài 7 – Compose](../03-docker/07-docker-compose.md) · [Bài 13 – Buildx & CI](../03-docker/13-buildx-multiplatform-ci.md)
