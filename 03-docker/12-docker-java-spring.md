# Bài 12: Docker cho Java/Spring Boot

> Giai đoạn 3: Docker · Cấp độ: 🔴 Nâng cao · [← Bài trước](11-security.md) · [Roadmap](ROADMAP.md) · [Bài sau →](13-buildx-multiplatform-ci.md)

> **Project xuyên suốt – bookstore-api:** ở Giai đoạn 2, [Bài 15: Packaging & Container](../02-spring-boot/15-packaging-container.md) đã có Dockerfile multi-stage + layered jar + compose cơ bản. Bài này **không lặp lại** những phần đó mà đi sâu vào những thứ hay gây sự cố thật: JVM tính bộ nhớ/CPU ra sao trong container, chọn giữa Dockerfile / Buildpacks / Jib, tăng tốc khởi động, và tắt máy "êm" (graceful shutdown) đúng cách.

## 🎯 Mục tiêu

- Hiểu **container awareness** của JVM: cách JVM đọc cgroup để tính heap, số CPU, GC.
- Lập **ngân sách bộ nhớ** JVM (heap + non-heap) phù hợp memory limit.
- Hiểu sâu **layered JAR** (tuỳ biến layer) và **CDS** để giảm thời gian khởi động.
- So sánh và dùng **Buildpacks** (`bootBuildImage` / `spring-boot:build-image`) và **Jib**.
- Viết compose Spring Boot + Postgres + Redis chuẩn production-like; cấu hình **graceful shutdown** và **health probes** (liveness/readiness).

## 🧰 Chuẩn bị

- JDK 21, project `bookstore-api` (Spring Boot 3.4+, package `com.example.bookstore`) có Actuator.
- Docker Engine v25+, Compose v2.
- Đã đọc [Bài 15 Giai đoạn 2](../02-spring-boot/15-packaging-container.md) (Dockerfile layered jar), [Bài 10](10-logging-monitoring-debug.md) (memory limit, OOM) và [Bài 11](11-security.md) (non-root).

## 📚 Lý thuyết

### JVM trong container: `MaxRAMPercentage`, container awareness

#### Lịch sử ngắn

Trước JDK 8u191/JDK 10, JVM đọc `/proc/meminfo` và số CPU **của host**: container limit 1GB trên host 64GB → JVM đặt heap mặc định 16GB (1/4 RAM host) → bị OOMKilled. Từ JDK 10 (backport 8u191), cờ `-XX:+UseContainerSupport` (bật mặc định) khiến JVM đọc **cgroup limits**. Hỗ trợ **cgroup v2** có từ JDK 15 và được backport vào 11.0.16, 8u372 — host đời mới (Ubuntu 22.04+, Docker Desktop) dùng cgroup v2 nên **JDK cũ hơn sẽ không nhận limit**.

Kiểm tra JVM "nhìn thấy" gì:

```bash
docker run --rm -m 1g --cpus 2 eclipse-temurin:21-jre java -XshowSettings:system -version
```

Output mẫu (rút gọn):

```
Operating System Metrics:
    Provider: cgroupv2
    Effective CPU Count: 2
    CPU Period: 100000us
    CPU Quota: 200000us
    Memory Limit: 1.00G
...
openjdk version "21.0.5" 2024-10-15 LTS
```

```bash
docker run --rm -m 1g eclipse-temurin:21-jre \
  java -XX:+PrintFlagsFinal -version | grep -E 'MaxHeapSize|MaxRAMPercentage|UseSerialGC|UseG1GC'
```

Mặc định `MaxRAMPercentage=25` → heap tối đa ~256MB với limit 1GB. Quá **thấp** cho app Spring Boot!

#### Các cờ quan trọng

| Cờ | Ý nghĩa | Gợi ý |
|----|--------|-------|
| `-XX:MaxRAMPercentage` | Heap tối đa = % memory limit | 70–80 với limit ≥ 1GB; 50–60 với limit nhỏ |
| `-XX:InitialRAMPercentage` | Heap khởi tạo | Đặt bằng Max để tránh resize (đổi lại chiếm RAM sớm) |
| `-XX:ActiveProcessorCount=N` | Ghi đè số CPU JVM nhận | Khi dùng `--cpu-shares` (JVM mới không suy ra CPU từ shares) |
| `-XX:+ExitOnOutOfMemoryError` | Thoát ngay khi OOM heap | Để orchestrator restart thay vì chạy "dở sống dở chết" |
| `-XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/dumps` | Dump heap khi OOM | Mount volume cho `/dumps` |
| `-Xss` | Stack mỗi thread (mặc định 1MB) | Giảm nếu có rất nhiều thread |
| `-XX:MaxMetaspaceSize` | Giới hạn metaspace | Đặt để lỗi rõ ràng thay vì OOMKilled |

> Không đặt cùng lúc `-Xmx` và `MaxRAMPercentage`: `-Xmx` thắng. Dùng `JAVA_TOOL_OPTIONS` để ghi đè được lúc chạy mà không sửa `ENTRYPOINT`.

#### GC ergonomics

JVM chỉ coi máy là "server class" khi có **≥ 2 CPU và ≥ 1792MB RAM**; nếu không, nó chọn **SerialGC** thay vì G1. Container `--cpus 1` hoặc `-m 1g` → SerialGC (stop-the-world đơn luồng) → latency tăng mà bạn không hay biết. Chủ động chọn GC:

```bash
JAVA_TOOL_OPTIONS="-XX:+UseG1GC -XX:MaxRAMPercentage=75"     # đa số app web
JAVA_TOOL_OPTIONS="-XX:+UseZGC -XX:+ZGenerational"           # heap lớn, cần latency thấp (JDK 21)
```

#### Ngân sách bộ nhớ

Footprint JVM = heap + metaspace + code cache + thread stacks + direct buffers + GC overhead + native (malloc).

```
memory limit 1024 MiB
├── heap (MaxRAMPercentage=70)          ~717 MiB
├── metaspace (Spring Boot cỡ vừa)      ~100–150 MiB
├── code cache                          ~ 30–50 MiB
├── thread stacks (200 thread × 1 MiB)  ~200 MiB (chỉ phần đã dùng, thường ít hơn)
├── direct buffers (Netty/NIO)          ~ vài chục MiB
└── GC + native                         ~ 30–80 MiB
```

Đo thực tế bằng **Native Memory Tracking**:

```bash
docker run -d --name nmt -m 1g -e JAVA_TOOL_OPTIONS="-XX:NativeMemoryTracking=summary -XX:MaxRAMPercentage=70" bookstore-api:1.4.2-jdk
docker exec nmt jcmd 1 VM.native_memory summary
```

(`jcmd` có trong image JDK, không có trong JRE; dùng một tag debug riêng.)

### Layered JAR, Spring Boot Buildpacks (`bootBuildImage`)

#### Layered JAR — tuỳ biến layer

Bài 15 GĐ2 dùng 4 layer mặc định. Với nhiều service nội bộ dùng chung thư viện công ty thay đổi thường xuyên (`com.example:common-*`), tách chúng thành layer riêng để layer `dependencies` (lớn) ít bị vô hiệu hoá:

`src/layers.xml`:

```xml
<layers xmlns="http://www.springframework.org/schema/boot/layers"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xsi:schemaLocation="http://www.springframework.org/schema/boot/layers
                            https://www.springframework.org/schema/boot/layers/layers-3.4.xsd">
    <application>
        <into layer="spring-boot-loader">
            <include>org/springframework/boot/loader/**</include>
        </into>
        <into layer="application" />
    </application>
    <dependencies>
        <into layer="snapshot-dependencies">
            <include>*:*:*SNAPSHOT</include>
        </into>
        <into layer="company-dependencies">
            <include>com.example:*</include>
        </into>
        <into layer="dependencies" />
    </dependencies>
    <layerOrder>
        <layer>dependencies</layer>
        <layer>spring-boot-loader</layer>
        <layer>snapshot-dependencies</layer>
        <layer>company-dependencies</layer>
        <layer>application</layer>
    </layerOrder>
</layers>
```

`pom.xml`:

```xml
<plugin>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-maven-plugin</artifactId>
    <configuration>
        <layers>
            <configuration>${project.basedir}/src/layers.xml</configuration>
        </layers>
    </configuration>
</plugin>
```

Dockerfile thêm một dòng `COPY --from=build /workspace/extracted/company-dependencies/ ./` đúng thứ tự `layerOrder`.

#### CDS — khởi động nhanh hơn

**Class Data Sharing** lưu sẵn metadata của class đã nạp vào file archive; lần chạy sau JVM map file đó thay vì parse lại class. Spring Boot 3.3+ hỗ trợ trực tiếp qua `jarmode=tools extract` + training run:

```dockerfile
# syntax=docker/dockerfile:1
FROM eclipse-temurin:21-jdk AS build
WORKDIR /workspace
COPY . .
RUN --mount=type=cache,target=/root/.m2 ./mvnw -B package -DskipTests \
 && java -Djarmode=tools -jar target/bookstore-api.jar extract --destination /extracted

FROM eclipse-temurin:21-jre
RUN groupadd --system --gid 10001 spring && useradd --system --uid 10001 --gid spring spring
WORKDIR /app
COPY --from=build /extracted/ ./
# Training run (chạy trước USER vì /app thuộc root): khởi động context rồi thoát ngay, ghi CDS archive
RUN java -XX:ArchiveClassesAtExit=app.jsa -Dspring.context.exit=onRefresh -jar bookstore-api.jar
USER 10001:10001
ENTRYPOINT ["java", "-XX:SharedArchiveFile=app.jsa", "-jar", "bookstore-api.jar"]
```

> Training run khởi động Spring context **lúc build** → bean cần DB có thể fail. Cấu hình để không kết nối DB khi refresh (ví dụ profile riêng, lazy datasource) hoặc dùng Buildpacks với `BP_JVM_CDS_ENABLED=true`. Phải dùng **cùng JVM** lúc build và lúc chạy. Kết hợp được với layered (bỏ `--layers` ở đây cho gọn).

#### Cloud Native Buildpacks

**Là gì:** builder (mặc định của Spring Boot là **Paketo**) phân tích project và tự tạo image OCI — không cần Dockerfile. Đặc điểm: layered, **non-root** (user `cnb`), có **memory calculator** tự tính `-Xmx`, `-XX:MaxMetaspaceSize`, `-Xss` theo memory limit lúc **chạy**, hỗ trợ CDS, SBOM sẵn.

```bash
./mvnw spring-boot:build-image -Dspring-boot.build-image.imageName=ghcr.io/myorg/bookstore-api:1.4.2
./gradlew bootBuildImage --imageName=ghcr.io/myorg/bookstore-api:1.4.2
```

Cấu hình trong `pom.xml`:

```xml
<plugin>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-maven-plugin</artifactId>
    <configuration>
        <image>
            <name>ghcr.io/myorg/bookstore-api:${project.version}</name>
            <env>
                <BP_JVM_VERSION>21</BP_JVM_VERSION>
                <BP_JVM_CDS_ENABLED>true</BP_JVM_CDS_ENABLED>
                <BPE_DELIM_JAVA_TOOL_OPTIONS xml:space="preserve"> </BPE_DELIM_JAVA_TOOL_OPTIONS>
                <BPE_APPEND_JAVA_TOOL_OPTIONS>-XX:+ExitOnOutOfMemoryError</BPE_APPEND_JAVA_TOOL_OPTIONS>
            </env>
        </image>
    </configuration>
</plugin>
```

Gradle (Kotlin DSL):

```kotlin
tasks.named<org.springframework.boot.gradle.tasks.bundling.BootBuildImage>("bootBuildImage") {
    imageName.set("ghcr.io/myorg/bookstore-api:${project.version}")
    environment.set(mapOf("BP_JVM_VERSION" to "21"))
}
```

Khi chạy, memory calculator in ra:

```
Calculating JVM memory based on 7.2G available memory
Calculated JVM Memory Configuration: -XX:MaxDirectMemorySize=10M -Xmx6.6G -XX:MaxMetaspaceSize=120M -XX:ReservedCodeCacheSize=240M -Xss1M (Total Memory: 7.2G, Thread Count: 250, Loaded Class Count: 18000, Headroom: 0%)
```

(con số minh hoạ). Với `-m 768m` nó sẽ tính lại; nếu quá nhỏ cho thread count mặc định 250 thì container **fail ngay khi start** với thông báo rõ ràng — giảm thread bằng `BPL_JVM_THREAD_COUNT`.

### Jib (build không cần Dockerfile)

**Jib** (Google) build image trực tiếp từ Maven/Gradle **không cần Docker daemon**, tự tách layer (dependencies / snapshot / resources / classes), build **tái lập** (reproducible: timestamp cố định).

```xml
<plugin>
    <groupId>com.google.cloud.tools</groupId>
    <artifactId>jib-maven-plugin</artifactId>
    <version>3.4.4</version>
    <configuration>
        <from>
            <image>eclipse-temurin:21-jre</image>
        </from>
        <to>
            <image>ghcr.io/myorg/bookstore-api</image>
            <tags>
                <tag>${project.version}</tag>
            </tags>
        </to>
        <container>
            <user>10001:10001</user>
            <ports><port>8080</port></ports>
            <jvmFlags>
                <jvmFlag>-XX:MaxRAMPercentage=75</jvmFlag>
                <jvmFlag>-XX:+ExitOnOutOfMemoryError</jvmFlag>
            </jvmFlags>
            <mainClass>com.example.bookstore.BookstoreApiApplication</mainClass>
        </container>
    </configuration>
</plugin>
```

```bash
./mvnw compile jib:build          # build và push thẳng lên registry (không cần Docker)
./mvnw compile jib:dockerBuild    # build vào Docker daemon local
./mvnw package jib:buildTar       # xuất file tar
```

Jib không chạy `java -jar`; nó chạy bằng classpath exploded (`java -cp /app/resources:/app/classes:/app/libs/* <mainClass>`).

#### So sánh

| Tiêu chí | Dockerfile multi-stage | Buildpacks | Jib |
|---------|----------------------|-----------|-----|
| Cần Docker daemon | Có (hoặc BuildKit) | Có (chạy builder trong container) | **Không** |
| Cần viết Dockerfile | Có | Không | Không |
| Kiểm soát | Toàn quyền (apt install, CDS tuỳ ý...) | Thấp–trung bình (qua env `BP_*`) | Trung bình (qua plugin) |
| Memory tuning tự động | Tự làm | **Có** (memory calculator) | Tự làm |
| Tốc độ build lại | Nhanh với cache | Lần đầu chậm (tải builder) | Rất nhanh |
| Vá base image | Rebuild | `pack rebase` (không cần build lại app) | Rebuild |
| Hợp với | Cần tuỳ biến, nhiều ngôn ngữ chung pipeline | Chuẩn hoá cho nhiều team Java | CI không có Docker, build nhanh |

### Compose cho Spring Boot + Postgres + Redis

Bài 15 GĐ2 đã có compose cơ bản. Phiên bản dưới đây kết hợp những gì học ở Giai đoạn 3: secret (Bài 9), limits + logging (Bài 10), hardening (Bài 11), probe + grace period (mục tiếp theo).

```yaml
name: bookstore

services:
  api:
    image: ghcr.io/myorg/bookstore-api:${TAG:-1.4.2}
    build:
      context: .
    environment:
      SPRING_PROFILES_ACTIVE: prod
      SPRING_DATASOURCE_URL: jdbc:postgresql://db:5432/bookstore
      SPRING_DATASOURCE_USERNAME: bookstore
      SPRING_DATA_REDIS_HOST: redis
      SPRING_CONFIG_IMPORT: "optional:configtree:/run/secrets/"
      JAVA_TOOL_OPTIONS: "-XX:MaxRAMPercentage=70 -XX:+UseG1GC -XX:+ExitOnOutOfMemoryError"
    secrets:
      - source: db_password
        target: spring.datasource.password
    ports:
      - "127.0.0.1:8080:8080"
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
    healthcheck:
      test: ["CMD", "curl", "-fsS", "http://localhost:8080/actuator/health/readiness"]
      interval: 10s
      timeout: 3s
      retries: 5
      start_period: 60s
    stop_grace_period: 40s
    read_only: true
    tmpfs: [/tmp]
    cap_drop: [ALL]
    security_opt: ["no-new-privileges:true"]
    deploy:
      resources:
        limits: { cpus: "2", memory: 1G }
    logging:
      driver: json-file
      options: { max-size: "10m", max-file: "3" }
    restart: unless-stopped

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: bookstore
      POSTGRES_USER: bookstore
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    secrets: [db_password]
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U bookstore -d bookstore"]
      interval: 5s
      timeout: 3s
      retries: 10
    restart: unless-stopped

  redis:
    image: redis:7-alpine
    command: ["redis-server", "--appendonly", "yes"]
    volumes:
      - redisdata:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 10
    restart: unless-stopped

secrets:
  db_password:
    file: ./secrets/db_password.txt

volumes:
  pgdata:
  redisdata:
```

> Healthcheck dùng `curl` → image phải có curl. Image `eclipse-temurin` (Ubuntu) **không đảm bảo** có sẵn curl ở mọi tag; hãy cài tường minh trong Dockerfile (`apt-get install -y --no-install-recommends curl`) hoặc chấp nhận không có HEALTHCHECK trong Docker và để Kubernetes dùng `httpGet` probe (không cần tool trong image). Image distroless/Buildpacks không có shell/curl.

Dev local: thêm dependency `spring-boot-docker-compose` (scope `developmentOnly`/`optional`) — khi chạy app từ IDE, Spring Boot tự `docker compose up` các service `db`, `redis` và tạo `ServiceConnection` (không cần khai báo URL).

### Graceful shutdown & health probes

#### Chuỗi tắt máy

```
docker stop (hoặc K8s xoá pod)
   │ SIGTERM → PID 1
   ▼
JVM shutdown hook → Spring: readiness = REFUSING_TRAFFIC
   │ Tomcat ngừng nhận request mới, chờ request đang xử lý
   │ (tối đa spring.lifecycle.timeout-per-shutdown-phase)
   ▼
đóng bean: HikariCP, Redis, consumer...  → JVM exit 143/0
   │
   └── nếu quá stop timeout (mặc định Docker 10s) → SIGKILL (exit 137), request bị cắt
```

Ba điều kiện để graceful shutdown hoạt động:

1. **Java là PID 1 và nhận SIGTERM**: `ENTRYPOINT` **exec form**. Nếu dùng script wrapper, script phải `exec java ...`. Nếu app sinh process con, dùng `docker run --init` (tini) để reap zombie và chuyển tiếp signal.
2. **Spring bật graceful**: từ Spring Boot 3.4, `server.shutdown=graceful` là **mặc định**; bản cũ hơn phải tự bật.
3. **Timeout khớp nhau**: `timeout-per-shutdown-phase` < `stop_grace_period` (compose) / `docker stop -t` / `terminationGracePeriodSeconds` (K8s).

```yaml
# application.yml
server:
  shutdown: graceful
spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s
management:
  endpoint:
    health:
      probes:
        enabled: true          # tự bật khi chạy trên Kubernetes; bật tay cho Docker/Compose
  endpoints:
    web:
      exposure:
        include: health,info,prometheus
```

#### Liveness vs Readiness

| Probe | Endpoint | Hỏi gì | Nếu fail |
|------|---------|-------|---------|
| Liveness | `/actuator/health/liveness` | App còn "sống" (không deadlock, không hỏng trạng thái)? | Restart container |
| Readiness | `/actuator/health/readiness` | App sẵn sàng nhận traffic? | Ngừng gửi traffic, **không** restart |
| Startup (K8s) | thường dùng liveness | App đã khởi động xong chưa? | Hoãn liveness đến khi startup OK |

> **Không** đưa kiểm tra DB vào liveness: DB chập chờn → mọi pod bị restart hàng loạt (cascading failure). Nếu muốn, thêm `db` vào **readiness**: `management.endpoint.health.group.readiness.include=readinessState,db`.

Docker chỉ có **một** `HEALTHCHECK` và nó **không tự restart** container unhealthy (chỉ đánh dấu trạng thái; Swarm thì có thay task). Compose dùng nó cho `depends_on: condition: service_healthy`. Kubernetes thì có probe riêng (xem [Bài 14](14-orchestration.md)).

## 🧪 Thực hành (Lab)

**Mục tiêu:** quan sát JVM ergonomics trong container và chứng minh graceful shutdown hoạt động (và không hoạt động khi cấu hình sai).

**Bước 1 — JVM nhìn thấy gì:**

```bash
for m in 512m 1g 2g; do
  echo "== limit $m, 1 CPU"
  docker run --rm -m $m --cpus 1 eclipse-temurin:21-jre \
    java -XX:+PrintFlagsFinal -version 2>/dev/null | grep -E ' MaxHeapSize | UseSerialGC | UseG1GC '
done
```

Kết quả mong đợi: `MaxHeapSize` ≈ 25% limit; `UseSerialGC = true` (vì 1 CPU). Thử lại với `--cpus 2 -m 2g` → `UseG1GC = true`.

**Bước 2 — Thêm endpoint chậm** vào `bookstore-api`:

```java
package com.example.bookstore.web;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
class SlowController {
    @GetMapping("/api/slow")
    String slow() throws InterruptedException {
        Thread.sleep(8_000);
        return "done";
    }
}
```

Build lại image `bookstore-api:lab12`.

**Bước 3 — Graceful shutdown đúng:**

```bash
docker run -d --name g1 -p 8080:8080 -e SPRING_PROFILES_ACTIVE=dev bookstore-api:lab12
# đợi app khởi động xong
curl -s localhost:8080/api/slow &      # request mất 8s
sleep 1; docker stop -t 30 g1
wait
docker logs g1 | tail -5
docker inspect -f '{{.State.ExitCode}}' g1
```

Kết quả: `curl` in `done`; log có `Commencing graceful shutdown. Waiting for active requests to complete` và `Graceful shutdown complete`; exit code `143` hoặc `0` (không phải 137).

**Bước 4 — Phá vỡ có chủ đích (shell wrapper không `exec`):** tạo `Dockerfile.shellform` giống Dockerfile chính nhưng dòng cuối là một "script khởi động" kiểu hay gặp:

```dockerfile
ENTRYPOINT ["sh", "-c", "echo 'starting bookstore-api'; java -jar bookstore-api.jar; echo 'stopped'"]
```

Vì sau `java` còn lệnh khác, shell không thể thay thế mình bằng java → shell là PID 1, java là process con. (Shell form đơn giản `ENTRYPOINT java -jar app.jar` cũng gây ra vấn đề tương tự, nhưng một số shell tự `exec` lệnh duy nhất nên khó tái hiện ổn định.)

```bash
docker build -f Dockerfile.shellform -t bookstore-api:lab12-shell .
docker run -d --name g2 -p 8080:8080 -e SPRING_PROFILES_ACTIVE=dev bookstore-api:lab12-shell
docker top g2                     # PID nhỏ nhất là sh, java là con của nó
curl -s localhost:8080/api/slow & sleep 1; time docker stop g2; wait
docker inspect -f '{{.State.ExitCode}}' g2
```

Kết quả: `docker stop` mất ~10 giây (sh là PID 1 không có handler SIGTERM nên kernel bỏ qua signal, Docker chờ hết timeout); exit code `137`; `curl` lỗi `Empty reply from server`; log **không** có `Commencing graceful shutdown`. Sửa: `exec java -jar ...` trong script, hoặc dùng exec form.

**Bước 5 — Probes:**

```bash
docker run -d --name g3 -p 8080:8080 -e MANAGEMENT_ENDPOINT_HEALTH_PROBES_ENABLED=true bookstore-api:lab12
curl -s localhost:8080/actuator/health/liveness     # {"status":"UP"}
curl -s localhost:8080/actuator/health/readiness    # {"status":"UP"}
```

Dọn dẹp: `docker rm -f g1 g2 g3`.

## ⚠️ Lỗi thường gặp & Best practices

- **JDK cũ trên host cgroup v2** → JVM không thấy limit, heap theo RAM host. Dùng JDK 17/21 mới.
- **Giữ `MaxRAMPercentage` mặc định 25%** → lãng phí RAM, GC liên tục. Đặt 60–80% tuỳ limit.
- **`-Xmx` = memory limit** → OOMKilled. Chừa chỗ cho non-heap.
- **Container 1 CPU vô tình dùng SerialGC** → chọn GC tường minh hoặc cấp ≥ 2 CPU.
- **Shell form / script không `exec`** → không graceful shutdown, exit 137.
- **`timeout-per-shutdown-phase` ≥ stop timeout** → bị SIGKILL giữa chừng.
- **Liveness kiểm tra DB** → restart hàng loạt khi DB chậm.
- **Healthcheck dùng tool không có trong image** → container mãi `unhealthy`.
- **Training run CDS cần DB** → build fail; cấu hình cho context refresh không cần kết nối ngoài.
- Best practice: một image, cấu hình JVM qua `JAVA_TOOL_OPTIONS`; ghi lại JVM flags trong README của service.
- Best practice: đo footprint thật (NMT, metric `jvm_memory_*`) trước khi chốt limit.
- Best practice: cân nhắc Buildpacks nếu tổ chức có nhiều service Java để chuẩn hoá.

## 💼 Câu hỏi phỏng vấn

1. JVM nhận biết memory limit của container như thế nào?
<details><summary>Đáp án</summary>

Với `UseContainerSupport` (mặc định từ JDK 10, backport 8u191), JVM đọc giới hạn từ cgroup (v1 hoặc v2 — v2 từ JDK 15, backport 11.0.16/8u372) thay vì RAM host. Heap mặc định tính theo `MaxRAMPercentage` (25%) của limit đó; số CPU tính theo CPU quota/cpuset.
</details>

2. Tại sao dùng `MaxRAMPercentage` thay vì `-Xmx`?
<details><summary>Đáp án</summary>

Heap tự co giãn theo memory limit của container, nên cùng image chạy được ở nhiều kích cỡ (dev 512MB, prod 2GB) mà không sửa cấu hình. `-Xmx` cứng dễ lệch khi đổi limit và gây OOMKilled hoặc lãng phí.
</details>

3. Container limit 1GB, đặt heap bao nhiêu? Tại sao không 1GB?
<details><summary>Đáp án</summary>

Khoảng 60–75% (600–750MB) tuỳ app. JVM còn cần metaspace, code cache, thread stack, direct buffer, GC structures và native memory; tổng footprint vượt limit thì kernel OOM kill (exit 137, không log). Đo bằng NMT để tinh chỉnh.
</details>

4. Vì sao container 1 CPU có thể làm latency tăng dù CPU không cao?
<details><summary>Đáp án</summary>

JVM ergonomics coi máy dưới 2 CPU hoặc dưới 1792MB là không phải server class và chọn SerialGC; GC đơn luồng stop-the-world lâu hơn. Ngoài ra thread pool (ForkJoin common pool, Tomcat...) tính theo số CPU nhỏ. Cách xử lý: chỉ định GC, cấp đủ CPU, hoặc `ActiveProcessorCount`.
</details>

5. So sánh Dockerfile, Buildpacks và Jib.
<details><summary>Đáp án</summary>

Dockerfile: kiểm soát toàn bộ, cần daemon/BuildKit, tự lo best practices. Buildpacks: không cần Dockerfile, tự layered, non-root, memory calculator, SBOM, rebase base image; ít tuỳ biến. Jib: plugin Maven/Gradle, không cần daemon, build nhanh và tái lập, layer tự động; ít linh hoạt khi cần cài package OS.
</details>

6. Graceful shutdown trong container Spring Boot cần những gì?
<details><summary>Đáp án</summary>

JVM phải nhận SIGTERM (exec form ENTRYPOINT, java là PID 1 hoặc dùng init chuyển tiếp signal); `server.shutdown=graceful` (mặc định từ Boot 3.4); `spring.lifecycle.timeout-per-shutdown-phase` nhỏ hơn thời gian chờ của nền tảng (`docker stop -t`, `stop_grace_period`, `terminationGracePeriodSeconds`). Trên Kubernetes thường thêm `preStop` sleep ngắn để endpoint kịp bị gỡ khỏi Service.
</details>

7. Liveness và readiness probe khác nhau thế nào? Có nên kiểm tra DB trong liveness?
<details><summary>Đáp án</summary>

Liveness: app còn hoạt động không — fail thì restart. Readiness: app sẵn sàng nhận traffic không — fail thì ngừng route traffic, không restart. Không nên đưa DB vào liveness vì sự cố DB sẽ làm mọi instance restart liên tục mà không giải quyết được gì; có thể đưa vào readiness.
</details>

8. CDS giúp gì và có hạn chế gì trong container?
<details><summary>Đáp án</summary>

CDS lưu metadata class đã nạp vào archive, JVM map lại khi khởi động → giảm thời gian start và một phần memory. Hạn chế: cần training run lúc build (khởi động context Spring, có thể cần cấu hình tránh kết nối ngoài), archive gắn với đúng JVM và classpath, image lớn hơn chút.
</details>

## 🏋️ Bài tập

**Cơ bản**
- Chạy `java -XshowSettings:system -version` trong container với các limit khác nhau, ghi lại bảng limit → heap mặc định → GC.
- Thêm `JAVA_TOOL_OPTIONS` với `MaxRAMPercentage=70` vào compose `bookstore-api` và xác nhận bằng `PrintFlagsFinal`.

**Trung bình**
- Build `bookstore-api` theo 3 cách (Dockerfile, `spring-boot:build-image`, Jib). So sánh: kích thước, số layer (`docker history`), user chạy, thời gian build lần 2 sau khi sửa 1 dòng code.
- Cấu hình readiness group gồm `db` và `redis`; dừng container redis và quan sát `/actuator/health/readiness` chuyển `OUT_OF_SERVICE` trong khi liveness vẫn `UP`.

**Nâng cao**
- Thêm CDS vào Dockerfile, đo thời gian khởi động (`Started BookstoreApiApplication in X seconds`) trước và sau.
- Dùng NMT đo footprint `bookstore-api` dưới tải (ví dụ với `hey` hoặc `k6`), đề xuất memory limit và `MaxRAMPercentage` có số liệu.
- Tạo `layers.xml` với layer `company-dependencies`, chứng minh khi chỉ đổi version thư viện công ty thì layer `dependencies` vẫn được cache.

## 🔗 Tài liệu tham khảo

- [Spring Boot – Container Images (Dockerfiles, CDS)](https://docs.spring.io/spring-boot/reference/packaging/container-images/index.html)
- [Spring Boot – Maven Plugin: Packaging OCI Images](https://docs.spring.io/spring-boot/maven-plugin/build-image.html)
- [Spring Boot – Gradle Plugin: Packaging OCI Images](https://docs.spring.io/spring-boot/gradle-plugin/packaging-oci-image.html)
- [Spring Boot – Graceful Shutdown](https://docs.spring.io/spring-boot/reference/web/graceful-shutdown.html)
- [Spring Boot – Kubernetes Probes (Actuator)](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html)
- [Spring Boot – Docker Compose Support](https://docs.spring.io/spring-boot/reference/features/dev-services.html)
- [Jib (GitHub)](https://github.com/GoogleContainerTools/jib)
- [Paketo Buildpacks – Java](https://paketo.io/docs/howto/java/)
- [Docker Docs – `docker container stop`](https://docs.docker.com/reference/cli/docker/container/stop/)
- [Bài 15 Giai đoạn 2 – Packaging & Container](../02-spring-boot/15-packaging-container.md)
