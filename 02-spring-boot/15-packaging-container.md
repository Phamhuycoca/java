# Bài 15: Packaging & Container ⭐

> Giai đoạn 2: Spring Boot Backend · [← Bài trước](14-logging-monitoring.md) · [Roadmap](ROADMAP.md) · [Bài sau →](16-ci-cd.md)

> **Project xuyên suốt – BookStore API:** đến giờ BookStore chỉ chạy được bằng nút "Run" trong IDE và cần PostgreSQL + Redis cài trên máy. Bài này đóng gói BookStore thành **JAR thực thi**, rồi thành **Docker image** nhỏ, an toàn, build nhanh, và chạy cả hệ thống (app + Postgres + Redis) bằng **một lệnh** `docker compose up`.

## 🎯 Mục tiêu

- Hiểu vòng đời build với **Maven** và **Gradle**, dùng wrapper (`mvnw`, `gradlew`).
- Hiểu cấu trúc **executable (fat) JAR** của Spring Boot và cách chạy với profile, biến môi trường, JVM options.
- Viết **Dockerfile multi-stage**, tận dụng **layered jar** để build nhanh, chạy với **non-root user**.
- Viết **Docker Compose** cho app + PostgreSQL + Redis với healthcheck, volume, biến môi trường.
- Biết các lựa chọn khác: Cloud Native Buildpacks (`spring-boot:build-image`), Jib.

## 🧰 Chuẩn bị

- JDK 21, Maven 3.9+ hoặc Gradle 8.x (hoặc chỉ cần wrapper có sẵn trong project).
- Docker Desktop (Windows/macOS) hoặc Docker Engine + Compose plugin (Linux). Kiểm tra:

```bash
java -version
./mvnw -v
docker version
docker compose version
```

- Project BookStore dùng `spring-boot-starter-parent` 3.x, có Actuator (Bài 14) để làm healthcheck.

## 📚 Lý thuyết

### Maven / Gradle

**Là gì:** công cụ build: quản lý dependency, compile, chạy test, đóng gói. Spring Boot hỗ trợ cả hai bằng plugin chính thức.

| Tiêu chí | Maven | Gradle |
|---------|-------|--------|
| File cấu hình | `pom.xml` (XML, khai báo) | `build.gradle.kts` / `build.gradle` (Kotlin/Groovy DSL) |
| Tính linh hoạt | Theo quy ước, ít "phép thuật" | Rất linh hoạt, có thể lập trình |
| Tốc độ | Ổn | Nhanh hơn nhờ incremental build, build cache, daemon |
| Độ phổ biến trong doanh nghiệp Java | Rất cao | Cao (bắt buộc với Android) |
| Lệnh đóng gói Spring Boot | `./mvnw package` | `./gradlew bootJar` (hoặc `build`) |

#### Maven

`pom.xml` tối thiểu của BookStore:

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>3.4.1</version>
        <relativePath/>
    </parent>

    <groupId>com.example</groupId>
    <artifactId>bookstore-api</artifactId>
    <version>1.0.0</version>

    <properties>
        <java.version>21</java.version>
    </properties>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
        </dependency>
        <!-- ... data-jpa, security, actuator, redis ... -->
    </dependencies>

    <build>
        <finalName>bookstore-api</finalName>   <!-- target/bookstore-api.jar thay vì bookstore-api-1.0.0.jar -->
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

- `spring-boot-starter-parent` quản lý version dependency, cấu hình compiler, resource filtering (`@..@`), cấu hình mặc định cho `spring-boot-maven-plugin` (goal `repackage`).
- Vòng đời Maven: `validate → compile → test → package → verify → install → deploy`. Gọi một phase sẽ chạy mọi phase trước nó.

Lệnh hay dùng:

```bash
./mvnw clean package                 # compile + test + đóng gói → target/bookstore-api.jar
./mvnw clean package -DskipTests     # bỏ chạy test (vẫn compile test)
./mvnw verify                        # chạy cả integration test (Failsafe)
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
./mvnw dependency:tree               # xem cây dependency, tìm xung đột version
./mvnw versions:display-dependency-updates   # (plugin versions) kiểm tra bản mới
```

> Luôn commit **Maven Wrapper** (`mvnw`, `mvnw.cmd`, `.mvn/wrapper/`) → mọi người và CI dùng đúng một version Maven. Trên Windows dùng `mvnw.cmd`.

#### Gradle (Kotlin DSL)

`build.gradle.kts`:

```kotlin
plugins {
    java
    id("org.springframework.boot") version "3.4.1"
    id("io.spring.dependency-management") version "1.1.7"
}

group = "com.example"
version = "1.0.0"

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}

repositories {
    mavenCentral()
}

dependencies {
    implementation("org.springframework.boot:spring-boot-starter-web")
    implementation("org.springframework.boot:spring-boot-starter-data-jpa")
    runtimeOnly("org.postgresql:postgresql")
    testImplementation("org.springframework.boot:spring-boot-starter-test")
    testRuntimeOnly("org.junit.platform:junit-platform-launcher")
}

tasks.withType<Test> {
    useJUnitPlatform()
}

tasks.bootJar {
    archiveFileName.set("bookstore-api.jar")
}
```

```bash
./gradlew clean build          # compile + test + bootJar → build/libs/
./gradlew bootJar -x test      # bỏ test
./gradlew bootRun --args='--spring.profiles.active=dev'
./gradlew dependencies         # cây dependency
```

> Gradle tạo thêm một file `*-plain.jar` (task `jar`, không chứa dependency). File chạy được là file từ `bootJar`. Có thể tắt plain jar bằng `tasks.jar { enabled = false }`.

### Executable JAR

**Là gì:** Spring Boot đóng gói **toàn bộ** code + dependency + launcher vào một file JAR duy nhất ("fat/uber jar") chạy bằng `java -jar`. Không cần cài Tomcat riêng — Tomcat nhúng sẵn bên trong.

#### Cấu trúc bên trong

```bash
jar tf target/bookstore-api.jar | head -30
```

```
bookstore-api.jar
├── META-INF/
│   └── MANIFEST.MF            ← Main-Class: org.springframework.boot.loader.launch.JarLauncher
│                                 Start-Class: com.example.bookstore.BookstoreApplication
├── org/springframework/boot/loader/   ← launcher biết cách đọc "jar lồng jar"
└── BOOT-INF/
    ├── classes/               ← code + application.yml của bạn
    ├── lib/                   ← tất cả dependency (*.jar)
    ├── classpath.idx          ← thứ tự classpath
    └── layers.idx             ← định nghĩa layer (dùng cho Docker)
```

- JVM chuẩn không đọc được JAR lồng trong JAR. `JarLauncher` (từ Spring Boot 3.2 nằm ở package `org.springframework.boot.loader.launch`) tạo classloader đặc biệt để làm việc đó, rồi gọi `main` của `Start-Class`.
- Plugin `repackage` đổi tên jar gốc thành `*.jar.original`.

#### Chạy JAR

```bash
java -jar target/bookstore-api.jar

# Chọn profile
java -jar target/bookstore-api.jar --spring.profiles.active=prod

# Hoặc qua biến môi trường (cách chuẩn trong container)
SPRING_PROFILES_ACTIVE=prod \
SPRING_DATASOURCE_URL=jdbc:postgresql://db:5432/bookstore \
SPRING_DATASOURCE_USERNAME=bookstore \
SPRING_DATASOURCE_PASSWORD=secret \
java -jar target/bookstore-api.jar

# JVM options đặt TRƯỚC -jar, tham số Spring đặt SAU tên jar
java -Xms256m -XX:MaxRAMPercentage=75.0 -jar target/bookstore-api.jar --server.port=9090
```

Thứ tự ưu tiên cấu hình (cao → thấp, rút gọn): tham số dòng lệnh `--x=y` → biến môi trường `SPRING_*` → `application-{profile}.yml` → `application.yml`. Quy tắc **relaxed binding**: `spring.datasource.url` ↔ `SPRING_DATASOURCE_URL`.

#### Graceful shutdown

Khi container bị dừng (SIGTERM), app nên xử lý xong request đang chạy:

```yaml
server:
  shutdown: graceful          # mặc định đã là graceful từ Spring Boot 3.4
spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s
```

#### WAR?

Chỉ cần khi bắt buộc deploy vào application server có sẵn (Tomcat/WildFly ngoài). Với container và cloud, **JAR là lựa chọn chuẩn**.

### Dockerfile (multi-stage, layered jar, non-root user)

#### Vì sao cần container?

```
"Chạy trên máy em thì được mà!"
   máy dev: JDK 21.0.2, Windows, Postgres 15
   server : JDK 17, Ubuntu, Postgres 16     → lỗi

Container: đóng gói app + runtime (JRE) + OS libs thành IMAGE bất biến
   → build một lần, chạy giống nhau ở dev / CI / staging / production
```

Thuật ngữ: **image** (khuôn, bất biến, gồm nhiều layer) → **container** (instance đang chạy của image) → **registry** (kho image: Docker Hub, GHCR, ECR...).

#### Dockerfile "ngây thơ" và vấn đề

```dockerfile
# ❌ Không nên
FROM eclipse-temurin:21-jdk
COPY target/bookstore-api.jar app.jar
ENTRYPOINT ["java", "-jar", "app.jar"]
```

Vấn đề:
- Dùng **JDK** (~400MB+) thay vì **JRE** → image to, nhiều công cụ thừa (tăng bề mặt tấn công).
- Cần build JAR **bên ngoài** trước → môi trường build không nhất quán.
- Fat jar là **một layer duy nhất** (~60–100MB): sửa 1 dòng code → push/pull lại toàn bộ.
- Chạy bằng **root** trong container.

#### Layered jar

Spring Boot chia nội dung jar thành các layer theo tần suất thay đổi (định nghĩa trong `BOOT-INF/layers.idx`):

| Layer | Nội dung | Tần suất thay đổi |
|------|---------|------------------|
| `dependencies` | Thư viện bản release | Hiếm |
| `spring-boot-loader` | Launcher | Rất hiếm |
| `snapshot-dependencies` | Thư viện `-SNAPSHOT` | Thỉnh thoảng |
| `application` | Code + resources của bạn | Mỗi lần build |

Docker cache theo layer: nếu chỉ `application` thay đổi, các layer dependency (lớn) được dùng lại → build và push nhanh hơn rất nhiều.

Xem và giải nén layer (Spring Boot 3.3+ dùng `jarmode=tools`):

```bash
java -Djarmode=tools -jar target/bookstore-api.jar list-layers
java -Djarmode=tools -jar target/bookstore-api.jar extract --layers --destination extracted
```

Kết quả: `extracted/dependencies/lib/...`, `extracted/application/bookstore-api.jar`... Chạy bằng `java -jar extracted/<layer>/bookstore-api.jar` sau khi gom các layer vào cùng một thư mục (Dockerfile bên dưới làm việc này).

> Spring Boot < 3.3 dùng cú pháp cũ: `java -Djarmode=layertools -jar app.jar extract` và chạy bằng `org.springframework.boot.loader.launch.JarLauncher`.

#### Dockerfile multi-stage hoàn chỉnh cho BookStore

`Dockerfile`:

```dockerfile
# syntax=docker/dockerfile:1

############################
# Stage 1: build bằng Maven
############################
FROM eclipse-temurin:21-jdk AS build
WORKDIR /workspace

# 1) Copy file build trước → layer tải dependency được cache nếu pom.xml không đổi
COPY mvnw pom.xml ./
COPY .mvn .mvn
RUN chmod +x mvnw
RUN --mount=type=cache,target=/root/.m2 ./mvnw -B dependency:go-offline

# 2) Copy source sau
COPY src src
RUN --mount=type=cache,target=/root/.m2 ./mvnw -B package -DskipTests

# 3) Tách jar thành các layer
RUN java -Djarmode=tools -jar target/bookstore-api.jar extract --layers --destination extracted

############################
# Stage 2: runtime chỉ có JRE
############################
FROM eclipse-temurin:21-jre AS runtime

# Tạo user không phải root (image temurin dựa trên Ubuntu)
RUN groupadd --system spring && useradd --system --gid spring --no-create-home spring

WORKDIR /app

# Copy theo thứ tự ít thay đổi → hay thay đổi để tối ưu cache
COPY --from=build --chown=spring:spring /workspace/extracted/dependencies/ ./
COPY --from=build --chown=spring:spring /workspace/extracted/spring-boot-loader/ ./
COPY --from=build --chown=spring:spring /workspace/extracted/snapshot-dependencies/ ./
COPY --from=build --chown=spring:spring /workspace/extracted/application/ ./

USER spring:spring

EXPOSE 8080

# JAVA_TOOL_OPTIONS được JVM tự đọc → dễ ghi đè lúc chạy
ENV JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=75.0 -XX:+ExitOnOutOfMemoryError"

# Exec form (mảng JSON) → java là PID 1, nhận SIGTERM để graceful shutdown
ENTRYPOINT ["java", "-jar", "bookstore-api.jar"]
```

Giải thích các điểm quan trọng:

| Kỹ thuật | Lợi ích |
|---------|---------|
| Multi-stage | Image cuối không chứa JDK, Maven, source code → nhỏ và an toàn hơn |
| Copy `pom.xml` trước `src` | Sửa code không làm tải lại dependency |
| `--mount=type=cache` (BuildKit) | Cache `~/.m2` giữa các lần build |
| Layered jar | Thay đổi code chỉ tạo lại layer `application` vài trăm KB |
| `USER spring` | Container bị chiếm quyền cũng không có root |
| `MaxRAMPercentage` | JVM (container-aware từ JDK 10+) đặt heap theo memory limit của container |
| Exec form `ENTRYPOINT [...]` | Signal đến thẳng JVM; shell form `ENTRYPOINT java -jar` bọc trong `/bin/sh` và có thể không nhận SIGTERM |

> Muốn image nhỏ hơn nữa: `eclipse-temurin:21-jre-alpine` (dùng `addgroup -S spring && adduser -S spring -G spring`), hoặc image distroless. Nhớ kiểm tra tương thích (musl libc với Alpine).

`.dockerignore` — loại file thừa khỏi build context (nhanh hơn, tránh lộ secret):

```
target/
build/
.gradle/
.idea/
.vscode/
*.iml
.git/
.env
logs/
Dockerfile
docker-compose*.yml
```

> Không đưa `.mvn/` vào `.dockerignore` vì Dockerfile cần nó.

Build và chạy:

```bash
docker build -t bookstore-api:1.0.0 .
docker images bookstore-api                    # xem kích thước
docker history bookstore-api:1.0.0             # xem từng layer

docker run --rm -p 8080:8080 \
  -e SPRING_PROFILES_ACTIVE=prod \
  -e SPRING_DATASOURCE_URL=jdbc:postgresql://host.docker.internal:5432/bookstore \
  -e SPRING_DATASOURCE_USERNAME=bookstore \
  -e SPRING_DATASOURCE_PASSWORD=secret \
  --memory=768m \
  bookstore-api:1.0.0

docker exec -it <container_id> whoami          # → spring (không phải root)
```

Gắn tag cho image:

| Tag | Dùng khi |
|-----|---------|
| `1.0.0` (semver) | Release chính thức |
| `sha-3f2a1bc` (git commit) | Truy vết chính xác code nào đang chạy (CI dùng) |
| `latest` | Chỉ cho tiện local; **không** dùng để deploy production |

#### Cách khác: Buildpacks & Jib

```bash
# Cloud Native Buildpacks: không cần Dockerfile, tự tạo image layered + non-root
./mvnw spring-boot:build-image -Dspring-boot.build-image.imageName=bookstore-api:1.0.0
./gradlew bootBuildImage --imageName=bookstore-api:1.0.0
```

| Cách | Ưu | Nhược |
|-----|----|-------|
| Dockerfile tự viết | Kiểm soát hoàn toàn, dễ hiểu | Tự lo best practices |
| Buildpacks | Không cần Dockerfile, chuẩn hoá, vá lỗi base image dễ | Ít kiểm soát, build lần đầu chậm |
| Jib (Google) | Không cần Docker daemon, nhanh | Plugin riêng, ít linh hoạt cho bước tuỳ biến |

### Docker Compose (app + Postgres + Redis)

**Là gì:** công cụ định nghĩa và chạy **nhiều container** cùng lúc bằng một file YAML: service, network, volume, biến môi trường, thứ tự khởi động.

**Khi nào dùng:** môi trường dev local, demo, test thủ công, server nhỏ một máy. (Production quy mô lớn → Kubernetes / ECS / Cloud Run, xem [Bài 17](17-deploy-to-cloud.md).)

```
                 docker network "bookstore-net"
 ┌──────────────────────────────────────────────────────────┐
 │  app (bookstore-api:8080) ──▶ postgres:5432              │
 │           │                    (volume pgdata)           │
 │           └────────────────▶ redis:6379                  │
 └──────────────────────────────────────────────────────────┘
       ▲ port 8080 publish ra máy host
```

`.env` (không commit; commit file mẫu `.env.example`):

```dotenv
POSTGRES_DB=bookstore
POSTGRES_USER=bookstore
POSTGRES_PASSWORD=change-me
JWT_SECRET=change-me-too
APP_VERSION=1.0.0
```

`docker-compose.yml`:

```yaml
name: bookstore

services:
  app:
    build:
      context: .
      dockerfile: Dockerfile
    image: bookstore-api:${APP_VERSION:-local}
    container_name: bookstore-app
    ports:
      - "8080:8080"
    environment:
      SPRING_PROFILES_ACTIVE: prod
      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/${POSTGRES_DB}
      SPRING_DATASOURCE_USERNAME: ${POSTGRES_USER}
      SPRING_DATASOURCE_PASSWORD: ${POSTGRES_PASSWORD}
      SPRING_DATA_REDIS_HOST: redis
      SPRING_DATA_REDIS_PORT: 6379
      BOOKSTORE_JWT_SECRET: ${JWT_SECRET}
      JAVA_TOOL_OPTIONS: "-XX:MaxRAMPercentage=75.0"
    depends_on:
      postgres:
        condition: service_healthy
      redis:
        condition: service_healthy
    restart: unless-stopped
    deploy:
      resources:
        limits:
          memory: 768M
    networks:
      - bookstore-net

  postgres:
    image: postgres:16-alpine
    container_name: bookstore-postgres
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    ports:
      - "5432:5432"            # chỉ để dev kết nối bằng DBeaver; production nên bỏ
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 5s
      timeout: 5s
      retries: 10
    restart: unless-stopped
    networks:
      - bookstore-net

  redis:
    image: redis:7-alpine
    container_name: bookstore-redis
    command: ["redis-server", "--appendonly", "yes"]
    volumes:
      - redisdata:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 10
    restart: unless-stopped
    networks:
      - bookstore-net

volumes:
  pgdata:
  redisdata:

networks:
  bookstore-net:
```

Điểm cần nhớ:
- Trong cùng network, các service gọi nhau bằng **tên service** (`postgres`, `redis`), **không** phải `localhost` (localhost trong container app là chính container app).
- `depends_on` + `condition: service_healthy` → app chỉ khởi động khi DB đã sẵn sàng nhận kết nối (không chỉ "container đã start").
- **Named volume** (`pgdata`) giữ dữ liệu khi container bị xoá. `docker compose down -v` mới xoá volume.
- Biến `${...}` được thay từ file `.env` cùng thư mục hoặc biến môi trường shell.
- Healthcheck cho `app`: image `eclipse-temurin` có thể không có `curl`/`wget` tuỳ phiên bản; nếu cần, cài thêm trong Dockerfile hoặc để orchestrator (Kubernetes, ECS) gọi `/actuator/health/readiness`.

Lệnh thường dùng:

```bash
docker compose up -d --build        # build image và chạy nền
docker compose ps                   # trạng thái, health
docker compose logs -f app          # xem log app
docker compose exec postgres psql -U bookstore -d bookstore
docker compose restart app
docker compose down                 # dừng và xoá container (giữ volume)
docker compose down -v              # xoá luôn volume (MẤT DỮ LIỆU)
```

Kiểm tra:

```bash
curl http://localhost:8080/actuator/health
curl http://localhost:8080/api/books
```

#### Tách file cho dev và prod

```bash
# compose.override.yml (tự động được merge khi chạy `docker compose up`) → cấu hình dev:
#   mở port DB, bật debug, mount thư mục...
# compose.prod.yml → cấu hình production
docker compose -f docker-compose.yml -f compose.prod.yml up -d
```

#### Spring Boot Docker Compose support (dev)

Từ Spring Boot 3.1, thêm dependency sau thì khi chạy app trong IDE, Spring Boot tự `docker compose up` các service hạ tầng và tự cấu hình kết nối (giống `@ServiceConnection` ở [Bài 13](13-testing.md)):

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-docker-compose</artifactId>
    <scope>runtime</scope>
    <optional>true</optional>
</dependency>
```

Thường dùng một file `compose.yaml` riêng chỉ chứa `postgres` + `redis` cho dev (không có service `app`).

## ⚠️ Lỗi thường gặp & Best practices

- **Dùng `localhost` để kết nối DB trong container** → `Connection refused`. Dùng tên service.
- **App khởi động trước DB** → lỗi kết nối, crash loop. Dùng healthcheck + `condition: service_healthy` (và vẫn nên có retry/timeout hợp lý).
- **Image dùng JDK + chạy root** → to và kém an toàn. Multi-stage + JRE + `USER`.
- **Copy `src` trước `pom.xml`** → mỗi lần sửa code lại tải toàn bộ dependency.
- **Shell form `ENTRYPOINT java -jar ...`** → JVM không phải PID 1, không nhận SIGTERM, không graceful shutdown.
- **Đặt `-Xmx` cứng** lớn hơn memory limit → container bị OOMKilled. Dùng `MaxRAMPercentage` và nhớ JVM còn dùng bộ nhớ ngoài heap (metaspace, thread stack, direct buffer).
- **Đưa secret vào image** (`COPY .env`, `ENV PASSWORD=...` trong Dockerfile) → ai pull image cũng đọc được. Truyền lúc chạy qua env/secret manager.
- **Dùng tag `latest`** khi deploy → không biết version nào đang chạy, rollback khó.
- **`docker compose down -v` nhầm** → mất dữ liệu Postgres.
- **Quên `.dockerignore`** → build context hàng trăm MB, có thể lộ `.git`, `.env`.
- Best practice: quét lỗ hổng image (`docker scout cves`, Trivy) trong CI; cập nhật base image định kỳ.
- Best practice: một process mỗi container; log ra stdout; cấu hình qua biến môi trường (12-factor app).
- Best practice: ghim version base image (`eclipse-temurin:21-jre`, `postgres:16-alpine`) thay vì `latest`.

## 💼 Câu hỏi phỏng vấn

1. Executable JAR của Spring Boot khác JAR thông thường thế nào?
<details><summary>Đáp án</summary>

JAR thường chỉ chứa class của project, cần classpath chứa dependency để chạy. Executable JAR của Spring Boot chứa cả dependency trong `BOOT-INF/lib`, code trong `BOOT-INF/classes`, và launcher (`JarLauncher`) với classloader đặc biệt đọc được JAR lồng nhau; `MANIFEST.MF` có `Main-Class` là launcher và `Start-Class` là class `main` của bạn. Server (Tomcat) được nhúng sẵn.
</details>

2. Multi-stage build là gì, lợi ích?
<details><summary>Đáp án</summary>

Một Dockerfile có nhiều `FROM`; stage build dùng image có JDK/Maven để biên dịch, stage cuối chỉ copy artifact cần thiết vào image runtime nhỏ (JRE). Image cuối nhỏ hơn, ít công cụ thừa (an toàn hơn), quá trình build tái lập được mà không cần cài Maven/JDK trên máy build.
</details>

3. Layered jar giúp gì cho Docker?
<details><summary>Đáp án</summary>

Chia nội dung jar thành các layer theo tần suất thay đổi (dependencies, spring-boot-loader, snapshot-dependencies, application). Mỗi layer copy thành một Docker layer riêng; khi chỉ code thay đổi, Docker dùng lại cache các layer dependency lớn → build, push, pull nhanh và tiết kiệm dung lượng registry.
</details>

4. Tại sao không nên chạy container bằng root?
<details><summary>Đáp án</summary>

Nếu ứng dụng bị khai thác (RCE), kẻ tấn công có quyền root trong container, dễ leo thang ra host (nhất là khi có cấu hình mount/privileged sai), sửa file hệ thống. Chạy bằng user không đặc quyền giảm thiểu thiệt hại (nguyên tắc least privilege). Nhiều nền tảng (OpenShift, Kubernetes PodSecurity) còn bắt buộc non-root.
</details>

5. JVM trong container cấu hình bộ nhớ thế nào cho đúng?
<details><summary>Đáp án</summary>

JDK 10+ nhận biết giới hạn cgroup của container. Nên dùng `-XX:MaxRAMPercentage` (ví dụ 75%) thay vì `-Xmx` cứng, để chừa phần cho bộ nhớ non-heap (metaspace, thread stacks, code cache, direct buffers). Đặt memory limit cho container và theo dõi metric JVM để điều chỉnh.
</details>

6. `ENTRYPOINT` exec form và shell form khác nhau thế nào?
<details><summary>Đáp án</summary>

Exec form `["java","-jar","app.jar"]` chạy java trực tiếp làm PID 1, nhận được SIGTERM khi `docker stop` → graceful shutdown. Shell form `java -jar app.jar` chạy qua `/bin/sh -c`, shell là PID 1 và có thể không chuyển tiếp signal, container bị kill sau timeout.
</details>

7. `depends_on` trong Docker Compose có đảm bảo DB sẵn sàng không?
<details><summary>Đáp án</summary>

Dạng đơn giản chỉ đảm bảo thứ tự **khởi động container**, không đảm bảo service bên trong đã sẵn sàng. Cần khai báo `healthcheck` cho DB và dùng `condition: service_healthy`. Ứng dụng vẫn nên có khả năng retry vì DB có thể restart trong lúc chạy.
</details>

8. Maven và Gradle: chọn cái nào?
<details><summary>Đáp án</summary>

Maven: khai báo, theo quy ước, phổ biến, dễ đọc, hệ sinh thái plugin ổn định — phù hợp đa số dự án doanh nghiệp. Gradle: linh hoạt, nhanh hơn với build lớn/multi-module nhờ incremental build và build cache. Cả hai đều được Spring Boot hỗ trợ đầy đủ; quan trọng là thống nhất trong team và dùng wrapper.
</details>

9. Làm sao truyền cấu hình và secret vào container Spring Boot?
<details><summary>Đáp án</summary>

Qua biến môi trường (relaxed binding `SPRING_DATASOURCE_URL`), tham số dòng lệnh, file cấu hình mount vào (`spring.config.import`, configtree cho Kubernetes secret), hoặc secret manager (AWS Secrets Manager, Vault). Không đóng gói secret vào image hay commit vào Git.
</details>

10. Buildpacks (`spring-boot:build-image`) khác Dockerfile thế nào?
<details><summary>Đáp án</summary>

Buildpacks tự phát hiện ứng dụng Java, chọn JRE, tạo image layered, non-root, có memory calculator, không cần viết Dockerfile; vá base image dễ (rebase). Dockerfile cho kiểm soát chi tiết từng bước. Buildpacks hợp khi muốn chuẩn hoá cho nhiều service; Dockerfile hợp khi cần tuỳ biến.
</details>

## 🏋️ Bài tập

**Cơ bản**
- Build BookStore bằng `./mvnw clean package`, xem cấu trúc jar bằng `jar tf`, đọc `MANIFEST.MF`, chạy với `--spring.profiles.active=prod` và biến môi trường cho datasource.
- (Tuỳ chọn) Chuyển project sang Gradle Kotlin DSL và so sánh thời gian build lần 2.

**Trung bình**
- Viết Dockerfile multi-stage + layered jar + non-root như bài. So sánh kích thước image với bản "ngây thơ" (JDK, 1 stage). Sửa một dòng trong controller, build lại và quan sát layer nào được cache (`docker build` output, `docker history`).
- Viết `docker-compose.yml` cho app + Postgres + Redis với healthcheck; chạy `docker compose up -d --build`, gọi `GET /api/books` và kiểm tra cache Redis hoạt động (`docker compose exec redis redis-cli keys '*'`).

**Nâng cao**
- Thêm Prometheus + Grafana (Bài 14) vào compose, Prometheus scrape `app:8080`.
- Dùng `compose.override.yml` cho dev (mở port DB, bật DEBUG) và `compose.prod.yml` cho prod (không mở port DB, giới hạn memory/CPU).
- Quét image bằng Trivy hoặc `docker scout cves`, xử lý ít nhất một lỗ hổng (đổi base image/cập nhật dependency).
- Tạo image bằng `spring-boot:build-image` và so sánh kích thước, thời gian khởi động, user chạy với image từ Dockerfile.

## 🔗 Tài liệu tham khảo

- [Spring Boot – Maven Plugin](https://docs.spring.io/spring-boot/maven-plugin/index.html)
- [Spring Boot – Gradle Plugin](https://docs.spring.io/spring-boot/gradle-plugin/index.html)
- [Spring Boot – The Executable Jar Format](https://docs.spring.io/spring-boot/specification/executable-jar/index.html)
- [Spring Boot – Efficient Container Images / Dockerfiles](https://docs.spring.io/spring-boot/reference/packaging/container-images/index.html)
- [Spring Boot – Docker Compose Support](https://docs.spring.io/spring-boot/reference/features/dev-services.html)
- [Spring Guides – Spring Boot with Docker](https://spring.io/guides/gs/spring-boot-docker)
- [Docker – Multi-stage builds](https://docs.docker.com/build/building/multi-stage/)
- [Docker – Dockerfile best practices](https://docs.docker.com/build/building/best-practices/)
- [Docker Compose – Documentation](https://docs.docker.com/compose/)
- [Eclipse Temurin images (Docker Hub)](https://hub.docker.com/_/eclipse-temurin)
