# Bài 10: Logging, Monitoring & Debug

> Giai đoạn 3: Docker · Cấp độ: 🔴 Nâng cao · [← Bài trước](09-config-secrets.md) · [Roadmap](ROADMAP.md) · [Bài sau →](11-security.md)

> **Project xuyên suốt – bookstore-api:** container `bookstore-api` trên staging thỉnh thoảng "tự restart" và ổ đĩa server đầy dần. Không có log rotation, không có giới hạn bộ nhớ, không có metric. Bài này trang bị cho bạn công cụ để **nhìn thấy** container đang làm gì và **tìm nguyên nhân** khi nó chết.

## 🎯 Mục tiêu

- Hiểu cơ chế log của Docker, chọn **logging driver** và cấu hình **log rotation**.
- Đặt **resource limits** (CPU, memory, PIDs) và hiểu **OOM killer**.
- Theo dõi container bằng `docker stats`, **cAdvisor**, **Prometheus + Grafana**.
- Debug có hệ thống: `inspect`, `events`, `docker debug`, sidecar debug, đọc **exit code**.

## 🧰 Chuẩn bị

- Docker Engine v25+, Compose v2.
- `bookstore-api` có Actuator + Micrometer Prometheus (`micrometer-registry-prometheus`) như Giai đoạn 2, Bài 14 ([Logging & Monitoring](../02-spring-boot/14-logging-monitoring.md)).
- `curl`, (tuỳ chọn) `jq`.

## 📚 Lý thuyết

### Logging drivers, log rotation

**Cơ chế:** Docker thu **stdout/stderr** của process chính (PID 1) trong container và chuyển cho **logging driver**. Vì vậy app trong container nên **log ra stdout**, không ghi file (12-Factor: logs là event stream).

```
┌─────────── container ───────────┐
│ java (PID 1) ── stdout/stderr ──┼──► dockerd ──► logging driver ──► json-file trên đĩa
└─────────────────────────────────┘                               ├─► journald / syslog
                                                                  ├─► fluentd / gelf
                                                                  └─► awslogs / gcplogs
```

Các driver phổ biến:

| Driver | Lưu ở đâu | `docker logs` đọc được? | Ghi chú |
|--------|----------|----------------------|---------|
| `json-file` | `/var/lib/docker/containers/<id>/<id>-json.log` | Có | **Mặc định**. Không rotate nếu không cấu hình! |
| `local` | File nhị phân nén, có rotate mặc định | Có | Được Docker khuyến nghị thay `json-file` |
| `journald` | systemd journal | Có | Tiện trên host dùng systemd |
| `syslog`, `gelf`, `fluentd`, `awslogs`, `gcplogs`, `splunk` | Hệ thống bên ngoài | Có nhờ **dual logging** (Engine 20.10+), trừ khi tắt | Đẩy log tập trung |
| `none` | Không lưu | Không | Container cực "ồn" không cần log |

Xem driver hiện tại:

```bash
docker info --format '{{.LoggingDriver}}'
docker inspect --format '{{.HostConfig.LogConfig.Type}}' bookstore-api
```

**Log rotation** — vấn đề kinh điển: `json-file` mặc định **không giới hạn dung lượng**, một container log nhiều có thể làm đầy `/var/lib/docker`.

Cấu hình cho từng container:

```bash
docker run -d --name bookstore-api \
  --log-driver json-file \
  --log-opt max-size=10m --log-opt max-file=3 \
  bookstore-api:1.4.2
```

Cấu hình mặc định cho toàn daemon (`/etc/docker/daemon.json`, sau đó `sudo systemctl restart docker`):

```json
{
  "log-driver": "local",
  "log-opts": {
    "max-size": "20m",
    "max-file": "5"
  }
}
```

> Thay đổi `daemon.json` **chỉ áp dụng cho container tạo mới**; container cũ giữ cấu hình log lúc tạo. Phải `docker compose up -d --force-recreate` hoặc tạo lại container.

Trong `compose.yaml`:

```yaml
services:
  api:
    image: ghcr.io/myorg/bookstore-api:1.4.2
    logging:
      driver: json-file
      options:
        max-size: "10m"
        max-file: "3"
```

Đọc log:

```bash
docker logs -f --tail 100 bookstore-api
docker logs --since 15m --timestamps bookstore-api
docker compose logs -f api db
```

**Log có cấu trúc (JSON):** Spring Boot 3.4+ hỗ trợ structured logging sẵn — `logging.structured.format.console=ecs` (hoặc `logstash`, `gelf`). Log JSON một dòng mỗi event giúp Loki/ELK parse dễ dàng.

```yaml
services:
  api:
    environment:
      LOGGING_STRUCTURED_FORMAT_CONSOLE: ecs
```

### Resource limits: CPU, memory, OOM killer

**Tại sao?** Mặc định container **không có giới hạn** — một container rò rỉ bộ nhớ có thể làm cả host bị kernel OOM killer "xử" ngẫu nhiên process khác (kể cả `dockerd`). Limits dựa trên **cgroups**.

| Flag `docker run` | Ý nghĩa |
|------------------|---------|
| `--memory=768m` (`-m`) | Hard limit RAM; vượt → OOM kill |
| `--memory-reservation=512m` | Soft limit, áp dụng khi host thiếu RAM |
| `--memory-swap=768m` | Tổng RAM + swap; bằng `--memory` = không cho swap |
| `--cpus=1.5` | Tối đa 1.5 CPU (CFS quota) |
| `--cpu-shares=512` | Trọng số tương đối khi tranh chấp (mặc định 1024) |
| `--cpuset-cpus=0,1` | Ghim vào CPU cụ thể |
| `--pids-limit=200` | Giới hạn số process/thread (chống fork bomb) |

```bash
docker run -d --name bookstore-api -m 768m --memory-swap 768m --cpus 1.5 --pids-limit 300 \
  bookstore-api:1.4.2

# Đổi limit khi đang chạy
docker update --memory 1g --memory-swap 1g --cpus 2 bookstore-api
```

Trong Compose v2 (áp dụng cả khi không dùng Swarm):

```yaml
services:
  api:
    deploy:
      resources:
        limits:
          cpus: "1.5"
          memory: 768M
          pids: 300
        reservations:
          memory: 512M
```

**OOM killer:** khi process trong cgroup vượt memory limit, kernel gửi **SIGKILL** → container thoát với **exit code 137** và `OOMKilled: true`.

```bash
docker inspect --format '{{.State.ExitCode}} OOMKilled={{.State.OOMKilled}}' bookstore-api
# 137 OOMKilled=true
```

> Exit 137 **không phải lúc nào cũng là OOM**: `docker kill` hoặc `docker stop` quá timeout cũng gửi SIGKILL. Luôn kiểm tra thêm `OOMKilled`.

**JVM và memory limit:** heap không phải toàn bộ bộ nhớ của JVM (còn metaspace, thread stack, code cache, direct buffer). Đặt `-XX:MaxRAMPercentage=75` để heap co theo limit (chi tiết ở [Bài 12](12-docker-java-spring.md)). Phân biệt:
- **`java.lang.OutOfMemoryError`** trong log: heap đầy, JVM tự báo (container có thể vẫn sống nếu không có `-XX:+ExitOnOutOfMemoryError`).
- **Exit 137 + OOMKilled**: tổng bộ nhớ process vượt cgroup limit, kernel giết, **không có** stack trace.

### `docker stats`, cAdvisor, Prometheus + Grafana

#### `docker stats`

```bash
docker stats                       # realtime, mọi container đang chạy
docker stats --no-stream --format "table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}\t{{.MemPerc}}\t{{.PIDs}}"
```

Output mẫu:

```
NAME             CPU %     MEM USAGE / LIMIT     MEM %     PIDS
bookstore-api    3.12%     412.6MiB / 768MiB     53.72%    41
bookstore-db     0.45%     58.3MiB / 15.5GiB     0.37%     9
```

`LIMIT` bằng RAM của host nghĩa là container **chưa đặt limit**. `docker stats` chỉ là ảnh chụp tức thời, không lưu lịch sử, không cảnh báo.

#### Kiến trúc monitoring

```
┌──────────────┐  /actuator/prometheus   ┌────────────┐      ┌─────────┐
│ bookstore-api│◄────────────────────────│            │      │         │
└──────────────┘     (metric ứng dụng)   │ Prometheus │◄─────│ Grafana │
┌──────────────┐  :8080/metrics          │  (scrape,  │query │(dashboard,│
│   cAdvisor   │◄────────────────────────│   lưu TSDB)│      │ alert)  │
└──────┬───────┘   (metric container)    └────────────┘      └─────────┘
       │ đọc cgroups, /var/lib/docker
     host
```

- **cAdvisor** (Google): thu CPU/memory/network/disk **theo từng container** từ cgroups, expose định dạng Prometheus.
- **Actuator/Micrometer**: metric **bên trong** app (JVM heap, GC, HTTP latency, HikariCP).
- **Prometheus**: scrape theo chu kỳ, lưu time series, rule cảnh báo.
- **Grafana**: dashboard.

`compose.monitoring.yaml`:

```yaml
services:
  cadvisor:
    image: gcr.io/cadvisor/cadvisor:v0.49.1
    privileged: true
    devices:
      - /dev/kmsg
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro
    ports:
      - "8081:8080"

  prometheus:
    image: prom/prometheus:v2.53.0
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus-data:/prometheus
    ports:
      - "9090:9090"

  grafana:
    image: grafana/grafana:11.1.0
    environment:
      GF_SECURITY_ADMIN_PASSWORD: admin
    volumes:
      - grafana-data:/var/lib/grafana
    ports:
      - "3000:3000"
    depends_on:
      - prometheus

volumes:
  prometheus-data:
  grafana-data:
```

`monitoring/prometheus.yml`:

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: cadvisor
    static_configs:
      - targets: ["cadvisor:8080"]

  - job_name: bookstore-api
    metrics_path: /actuator/prometheus
    static_configs:
      - targets: ["api:8080"]
```

Chạy cùng compose chính: `docker compose -f compose.yaml -f compose.monitoring.yaml up -d`.

Một số PromQL hữu ích:

```promql
# CPU (số core) theo container
rate(container_cpu_usage_seconds_total{name="bookstore-api"}[1m])
# Memory working set so với limit
container_memory_working_set_bytes{name="bookstore-api"} / container_spec_memory_limit_bytes{name="bookstore-api"}
# Heap JVM đã dùng
sum(jvm_memory_used_bytes{area="heap"})
```

> Trên Docker Desktop (Windows/macOS), cAdvisor chạy trong VM Linux nên một số mount có thể không đầy đủ; tốt nhất thử trên host Linux. Dockerd cũng có thể tự expose metric engine qua `"metrics-addr": "127.0.0.1:9323"` trong `daemon.json`.

### Debug: `inspect`, `events`, `docker debug`, exit codes

**Quy trình debug một container lỗi:**

```
1. docker ps -a                → trạng thái? Exited (137)? Restarting?
2. docker logs --tail 200      → app nói gì trước khi chết?
3. docker inspect              → ExitCode, OOMKilled, Health, Mounts, Env, Networks
4. docker events               → chuỗi sự kiện: oom, die, kill, health_status
5. Vào trong: exec / docker debug / sidecar netshoot
```

#### `docker inspect` với Go template

```bash
docker inspect --format '{{json .State}}' bookstore-api | jq
docker inspect --format '{{.State.Status}} exit={{.State.ExitCode}} restarts={{.RestartCount}}' bookstore-api
docker inspect --format '{{range .State.Health.Log}}{{.ExitCode}} {{.Output}}{{end}}' bookstore-api
docker inspect --format '{{range $k, $v := .NetworkSettings.Networks}}{{$k}}={{$v.IPAddress}} {{end}}' bookstore-api
```

#### `docker events`

Stream sự kiện realtime từ daemon:

```bash
docker events --filter container=bookstore-api
docker events --since 30m --filter type=container --filter event=oom --filter event=die
```

Output mẫu:

```
2026-12-05T10:15:02.112Z container oom 3c1f... (image=bookstore-api:1.4.2, name=bookstore-api)
2026-12-05T10:15:02.240Z container die 3c1f... (exitCode=137, image=bookstore-api:1.4.2, name=bookstore-api)
2026-12-05T10:15:02.701Z container start 3c1f... (image=bookstore-api:1.4.2, name=bookstore-api)
```

→ Chuỗi `oom → die(137) → start` giải thích ngay "tự restart" (do restart policy).

#### Vào trong container

```bash
docker exec -it bookstore-api sh          # cần image có shell
docker exec bookstore-api jcmd 1 VM.flags # cần JDK tools (image JRE thường không có jcmd)
docker cp bookstore-api:/tmp/heap.hprof . # lấy file ra
```

Vấn đề: image tối giản (distroless, scratch, JRE slim) **không có shell/curl/ps**. Hai cách:

**1. `docker debug`** — mở shell debug có sẵn bộ công cụ (vim, curl, htop...) gắn vào container, kể cả container không có shell hoặc đã dừng, mà không sửa image:

```bash
docker debug bookstore-api
```

> ⚠️ `docker debug` là tính năng của **Docker Desktop** (xuất hiện từ 4.27, ban đầu yêu cầu gói trả phí Pro/Team/Business). Không có trong Docker Engine thuần trên Linux server. Kiểm tra tài liệu hiện tại về điều kiện license trước khi dùng.

**2. Sidecar debug dùng chung namespace** — chạy được ở mọi nơi:

```bash
# Dùng chung network namespace: thấy cùng localhost, cùng port
docker run --rm -it --network container:bookstore-api nicolaka/netshoot \
  curl -s localhost:8080/actuator/health

# Dùng chung PID namespace: thấy process của container
docker run --rm -it --pid container:bookstore-api --network container:bookstore-api nicolaka/netshoot
#   bên trong: ps aux, ss -tlnp, tcpdump -i eth0 port 5432
```

#### Exit codes

| Exit code | Ý nghĩa thường gặp | Kiểm tra |
|-----------|-------------------|---------|
| `0` | Kết thúc bình thường | Container chạy job xong? CMD sai khiến thoát ngay? |
| `1` | Lỗi ứng dụng chung | `docker logs` (Spring: `APPLICATION FAILED TO START`) |
| `125` | Lỗi của chính `docker run` (flag sai, conflict tên) | Output của lệnh docker |
| `126` | Lệnh không thực thi được (thiếu quyền `x`) | `chmod +x`, `USER` có quyền? |
| `127` | Không tìm thấy lệnh | Sai `ENTRYPOINT`, thiếu binary trong image (alpine/distroless) |
| `130` | SIGINT (Ctrl+C) = 128+2 | — |
| `137` | SIGKILL = 128+9: OOM, `docker kill`, stop quá timeout | `OOMKilled`, `docker events` |
| `139` | SIGSEGV = 128+11: segfault | Native lib, glibc vs musl |
| `143` | SIGTERM = 128+15: bị stop, app không tự bắt | Thường bình thường khi `docker stop` |

Quy tắc: exit code > 128 → bị signal `N = code - 128` giết.

## 🧪 Thực hành (Lab)

**Mục tiêu:** tái hiện sự cố "bookstore-api tự restart", chẩn đoán bằng events/inspect, rồi sửa bằng limit + JVM flag + log rotation.

**Bước 1 — Mở terminal theo dõi sự kiện:**

```bash
docker events --filter container=bookstore-api
```

**Bước 2 — Chạy với memory quá nhỏ và heap cứng lớn hơn limit:**

```bash
docker run -d --name bookstore-api --restart on-failure:3 \
  -m 256m --memory-swap 256m \
  -e JAVA_TOOL_OPTIONS="-Xms512m -Xmx512m -XX:+AlwaysPreTouch" \
  -e SPRING_PROFILES_ACTIVE=dev \
  bookstore-api:1.4.2
```

`-XX:+AlwaysPreTouch` buộc JVM chạm toàn bộ heap ngay khi khởi động → vượt 256m gần như chắc chắn.

Kết quả mong đợi ở terminal events: các dòng `oom`, `die` (exitCode=137), `start` lặp lại tối đa 3 lần.

**Bước 3 — Chẩn đoán:**

```bash
docker ps -a --filter name=bookstore-api
docker inspect --format 'exit={{.State.ExitCode}} oom={{.State.OOMKilled}} restarts={{.RestartCount}}' bookstore-api
docker logs --tail 20 bookstore-api
```

Kết quả: `exit=137 oom=true restarts=3`; log dừng đột ngột, **không** có `OutOfMemoryError` → bằng chứng kernel giết chứ không phải JVM.

**Bước 4 — Sửa:**

```bash
docker rm -f bookstore-api
docker run -d --name bookstore-api --restart on-failure:3 \
  -m 768m --memory-swap 768m --cpus 1.5 \
  --log-opt max-size=10m --log-opt max-file=3 \
  -e JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=75 -XX:+ExitOnOutOfMemoryError" \
  -e SPRING_PROFILES_ACTIVE=dev \
  -p 8080:8080 bookstore-api:1.4.2
```

**Bước 5 — Xác nhận:**

```bash
docker stats --no-stream bookstore-api
docker inspect --format '{{.HostConfig.LogConfig}}' bookstore-api
docker exec bookstore-api sh -c 'java -XX:+PrintFlagsFinal -version 2>/dev/null | grep -E "MaxHeapSize|UseContainerSupport"'
```

Kết quả: MEM LIMIT `768MiB`; LogConfig `{json-file map[max-file:3 max-size:10m]}`; `MaxHeapSize` ≈ 576MB (75% × 768MB), `UseContainerSupport = true`.

**Bước 6 (tuỳ chọn):** chạy stack monitoring ở trên, mở Grafana `localhost:3000`, thêm data source Prometheus `http://prometheus:9090`, import dashboard JVM (Micrometer) và vẽ `container_memory_working_set_bytes{name="bookstore-api"}`.

## ⚠️ Lỗi thường gặp & Best practices

- **Không cấu hình log rotation** → đầy đĩa `/var/lib/docker`. Đặt mặc định trong `daemon.json` (driver `local` hoặc `json-file` + `max-size`).
- **App ghi log ra file trong container** → `docker logs` trống, file phình trong writable layer, mất khi xoá container. Log ra stdout.
- **Sửa `daemon.json` rồi tưởng container cũ được áp dụng** → phải tạo lại container.
- **Không đặt memory limit** → một container kéo sập cả host.
- **`-Xmx` bằng hoặc lớn hơn memory limit** → OOMKilled không có log. Chừa 25–30% cho non-heap.
- **Kết luận "137 = OOM" vội vàng** → kiểm tra `OOMKilled` và `docker events`.
- **Cài `curl`, `vim` vào image production để debug** → tăng bề mặt tấn công. Dùng sidecar `netshoot` hoặc `docker debug`.
- **Healthcheck dùng `curl` trong image không có curl** → luôn unhealthy. Kiểm tra `docker inspect ... .State.Health.Log`.
- Best practice: log JSON có cấu trúc + correlation/trace ID; tập trung log (Loki, ELK, CloudWatch).
- Best practice: dashboard theo **USE** (Utilization, Saturation, Errors) cho container và **RED** (Rate, Errors, Duration) cho API; cảnh báo khi memory > 90% limit, restart count tăng.

## 💼 Câu hỏi phỏng vấn

1. Docker thu log của container như thế nào? Vì sao nên log ra stdout?
<details><summary>Đáp án</summary>

Docker đọc stdout/stderr của process chính và chuyển cho logging driver (mặc định `json-file`). Log ra stdout giúp nền tảng (Docker, Kubernetes) thu thập thống nhất, rotate, chuyển tiếp tới hệ thống tập trung; không phải quản lý file log trong container, không mất log khi container bị xoá (nếu đã đẩy đi).
</details>

2. Driver `json-file` có rủi ro gì? Cách khắc phục?
<details><summary>Đáp án</summary>

Mặc định không giới hạn dung lượng → có thể đầy đĩa. Đặt `max-size`/`max-file` qua `--log-opt`, `logging.options` trong compose hoặc `log-opts` trong `daemon.json`; hoặc dùng driver `local` (có rotate và nén mặc định).
</details>

3. Container thoát với exit code 137, bạn điều tra thế nào?
<details><summary>Đáp án</summary>

137 = 128 + 9 (SIGKILL). Kiểm tra `docker inspect` trường `State.OOMKilled`; xem `docker events` có sự kiện `oom` không; xem có ai `docker kill`/`docker stop` (quá timeout) không. Nếu OOM: so sánh memory limit với cấu hình heap/non-heap, xem metric memory theo thời gian, tăng limit hoặc giảm `MaxRAMPercentage`, tìm memory leak.
</details>

4. `--memory` và `--memory-reservation` khác nhau thế nào?
<details><summary>Đáp án</summary>

`--memory` là hard limit; vượt quá thì kernel OOM kill process trong cgroup. `--memory-reservation` là soft limit, chỉ có hiệu lực khi host thiếu bộ nhớ: kernel cố thu hồi bộ nhớ về mức reservation. Reservation phải nhỏ hơn hard limit.
</details>

5. `--cpus` và `--cpu-shares` khác nhau ra sao?
<details><summary>Đáp án</summary>

`--cpus` là giới hạn tuyệt đối (CFS quota), container không bao giờ dùng quá số core đó dù host rảnh. `--cpu-shares` là trọng số tương đối, chỉ có tác dụng khi các container tranh chấp CPU; khi host rảnh container có thể dùng hết CPU.
</details>

6. `docker stats` khác cAdvisor + Prometheus thế nào?
<details><summary>Đáp án</summary>

`docker stats` hiển thị số liệu tức thời trên một host, không lưu lịch sử, không cảnh báo. cAdvisor xuất metric chi tiết theo container dạng Prometheus; Prometheus lưu time series, cho truy vấn PromQL, rule cảnh báo; Grafana dựng dashboard. Kết hợp với metric ứng dụng từ Actuator để có bức tranh đầy đủ.
</details>

7. Làm sao debug một container distroless không có shell?
<details><summary>Đáp án</summary>

Dùng `docker debug` (Docker Desktop) để gắn shell có công cụ vào container; hoặc chạy container debug (ví dụ `nicolaka/netshoot`) dùng chung namespace `--network container:<id>` và `--pid container:<id>` để xem process, socket, bắt gói tin; dùng `docker cp` để lấy file ra; xem `docker logs`, `inspect`. Không nên thêm shell vào image production.
</details>

8. Phân biệt `OutOfMemoryError` của JVM và container bị OOMKilled.
<details><summary>Đáp án</summary>

`OutOfMemoryError` do JVM ném khi heap (hoặc metaspace/direct memory) hết theo giới hạn của JVM; có stack trace trong log, process có thể tiếp tục chạy. OOMKilled là kernel giết process vì tổng bộ nhớ của cgroup vượt limit; không có log, exit 137. Cách sửa khác nhau: một bên chỉnh heap/tìm leak, một bên cân đối limit container với tổng footprint JVM.
</details>

9. `docker events` hữu ích khi nào?
<details><summary>Đáp án</summary>

Khi cần dòng thời gian sự kiện từ daemon: container create/start/die/oom/kill, health_status, network connect, image pull... Giúp giải thích restart loop, tìm ai/cái gì đã dừng container, hoặc làm nguồn cho script tự động (hook khi container chết).
</details>

## 🏋️ Bài tập

**Cơ bản**
- Cấu hình `daemon.json` dùng driver `local` với `max-size=10m`, tạo lại container `bookstore-api`, xác nhận bằng `docker inspect`.
- Viết lệnh `docker stats --no-stream --format` in bảng gồm tên, CPU%, memory usage, PIDs cho mọi container.

**Trung bình**
- Bật structured logging (`ecs`) cho `bookstore-api`, dùng `docker logs bookstore-api | jq 'select(.["log.level"]=="ERROR")'` lọc log lỗi.
- Tạo container exit 127 (ENTRYPOINT sai tên binary) và exit 126 (file không có quyền thực thi), giải thích từng trường hợp.

**Nâng cao**
- Dựng stack cAdvisor + Prometheus + Grafana, tạo alert rule Prometheus: `container_memory_working_set_bytes / container_spec_memory_limit_bytes > 0.9` trong 5 phút.
- Thêm Loki + Promtail (hoặc Grafana Alloy) để thu log container và xem log cùng metric trong Grafana.
- Dùng `--pid container:` với một container có JDK để chạy `jcmd 1 GC.heap_info` lên JVM của `bookstore-api` (gợi ý: cần cùng user và attach mechanism; ghi lại các trở ngại gặp phải).

## 🔗 Tài liệu tham khảo

- [Docker Docs – Configure logging drivers](https://docs.docker.com/engine/logging/configure/)
- [Docker Docs – Local file logging driver](https://docs.docker.com/engine/logging/drivers/local/)
- [Docker Docs – Resource constraints](https://docs.docker.com/engine/containers/resource_constraints/)
- [Docker Docs – `docker stats`](https://docs.docker.com/reference/cli/docker/container/stats/)
- [Docker Docs – `docker events`](https://docs.docker.com/reference/cli/docker/system/events/)
- [Docker Docs – Docker Debug](https://docs.docker.com/reference/cli/docker/debug/)
- [Docker Docs – Collect Docker metrics with Prometheus](https://docs.docker.com/engine/daemon/prometheus/)
- [cAdvisor (GitHub)](https://github.com/google/cadvisor)
- [nicolaka/netshoot (GitHub)](https://github.com/nicolaka/netshoot)
- [Spring Boot – Structured Logging](https://docs.spring.io/spring-boot/reference/features/logging.html)
