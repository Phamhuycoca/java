# Bài 14: Logging & Monitoring

> Giai đoạn 2: Spring Boot Backend · [← Bài trước](13-testing.md) · [Roadmap](ROADMAP.md) · [Bài sau →](15-packaging-container.md)

> **Project xuyên suốt – BookStore API:** khi khách phàn nàn "đặt hàng lỗi lúc 21h", ta phải tìm được đúng log của request đó; khi API chậm, phải biết endpoint nào chậm, JVM có thiếu heap không, bao nhiêu đơn được tạo mỗi phút. Bài này xây "đôi mắt" cho BookStore.

## 🎯 Mục tiêu

- Ghi log đúng cách với **SLF4J/Logback**: level, `logback-spring.xml`, rolling file, **MDC**, **JSON log**.
- Dùng **Spring Boot Actuator**: health (liveness/readiness), info, metrics; bảo mật endpoint.
- Thu thập metric bằng **Micrometer** và **Prometheus**, viết metric nghiệp vụ.
- Dựng dashboard và cảnh báo với **Grafana**.

## 🧰 Chuẩn bị

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
    <scope>runtime</scope>
</dependency>
<!-- Cần cho @Timed / @Counted trên method bất kỳ -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aop</artifactId>
</dependency>
```

Logback và SLF4J đã có sẵn qua `spring-boot-starter` (`spring-boot-starter-logging`).

Docker để chạy Prometheus + Grafana (file compose ở cuối phần lý thuyết).

## 📚 Lý thuyết

### Ba trụ cột Observability

```
            ┌────────────── Observability ──────────────┐
            │                                           │
         Logs                    Metrics                 Traces
  "chuyện gì đã xảy ra"     "hệ thống đang thế nào"   "request đi qua đâu, chậm ở đâu"
   SLF4J/Logback → Loki/ELK  Micrometer → Prometheus   Micrometer Tracing → Zipkin/Tempo
            └──────────────── Grafana (hiển thị chung) ──┘
```

### SLF4J / Logback

**SLF4J** là *facade* (API chung), **Logback** là *implementation* mặc định của Spring Boot. Code chỉ phụ thuộc SLF4J → đổi sang Log4j2 không phải sửa code.

```java
@Service
@Slf4j   // Lombok: tạo private static final Logger log = LoggerFactory.getLogger(OrderService.class);
public class OrderService {

    public OrderResponse placeOrder(CreateOrderRequest req) {
        log.debug("Nhận yêu cầu đặt hàng: {} sản phẩm", req.items().size());
        try {
            ...
            log.info("Tạo đơn thành công orderId={} total={}", order.getId(), order.getTotal());
        } catch (OutOfStockException e) {
            log.warn("Hết hàng bookId={}", e.getBookId());
            throw e;
        } catch (Exception e) {
            log.error("Lỗi không mong muốn khi tạo đơn", e);   // exception là tham số CUỐI, không có {}
            throw e;
        }
    }
}
```

| Level | Khi nào dùng |
|-------|-------------|
| `ERROR` | Lỗi cần người can thiệp (không xử lý được) |
| `WARN` | Bất thường nhưng hệ thống vẫn chạy (retry, dữ liệu lạ) |
| `INFO` | Sự kiện nghiệp vụ quan trọng (tạo đơn, khởi động) |
| `DEBUG` | Chi tiết để debug, tắt trên production |
| `TRACE` | Rất chi tiết (SQL binding...) |

> Luôn dùng placeholder `{}` thay vì nối chuỗi: `log.debug("x=" + x)` vẫn tốn chi phí tạo chuỗi dù DEBUG đang tắt.

#### Cấu hình nhanh bằng application.yml

```yaml
logging:
  level:
    root: INFO
    com.example.bookstore: DEBUG
    org.hibernate.SQL: DEBUG                         # in câu SQL
    org.hibernate.orm.jdbc.bind: TRACE               # in giá trị tham số (Hibernate 6)
  file:
    name: logs/bookstore.log
  logback:
    rollingpolicy:
      max-file-size: 10MB
      max-history: 14
      total-size-cap: 1GB
```

Đổi log level lúc runtime (không restart) qua Actuator:

```bash
curl -X POST http://localhost:8080/actuator/loggers/com.example.bookstore \
  -H "Content-Type: application/json" -d '{"configuredLevel":"TRACE"}'
```

#### logback-spring.xml

Khi cần cấu hình phức tạp, tạo `src/main/resources/logback-spring.xml` (dùng tên `-spring` để có các extension `<springProfile>`, `<springProperty>`):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>
    <include resource="org/springframework/boot/logging/logback/defaults.xml"/>
    <springProperty scope="context" name="APP_NAME" source="spring.application.name" defaultValue="bookstore"/>

    <property name="LOG_PATTERN"
              value="%d{yyyy-MM-dd HH:mm:ss.SSS} %-5level [%thread] [%X{requestId:-}] %logger{36} - %msg%n"/>

    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>${LOG_PATTERN}</pattern>
        </encoder>
    </appender>

    <appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>logs/${APP_NAME}.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
            <fileNamePattern>logs/${APP_NAME}.%d{yyyy-MM-dd}.%i.log.gz</fileNamePattern>
            <maxFileSize>10MB</maxFileSize>
            <maxHistory>14</maxHistory>
            <totalSizeCap>1GB</totalSizeCap>
        </rollingPolicy>
        <encoder>
            <pattern>${LOG_PATTERN}</pattern>
        </encoder>
    </appender>

    <!-- Ghi file bất đồng bộ để không chặn thread xử lý request -->
    <appender name="ASYNC_FILE" class="ch.qos.logback.classic.AsyncAppender">
        <appender-ref ref="FILE"/>
        <queueSize>1024</queueSize>
        <discardingThreshold>0</discardingThreshold>
    </appender>

    <springProfile name="dev">
        <logger name="com.example.bookstore" level="DEBUG"/>
        <root level="INFO">
            <appender-ref ref="CONSOLE"/>
        </root>
    </springProfile>

    <springProfile name="prod">
        <root level="INFO">
            <appender-ref ref="CONSOLE"/>
            <appender-ref ref="ASYNC_FILE"/>
        </root>
    </springProfile>
</configuration>
```

> Trong container, thường chỉ cần log ra **stdout** (console); Docker/Kubernetes và agent (Promtail, Fluent Bit) sẽ thu thập. Ghi file trong container ít khi cần.

#### MDC – gắn ngữ cảnh cho mọi dòng log

**MDC (Mapped Diagnostic Context)** là map gắn với thread hiện tại; mọi dòng log trong thread đó có thể in giá trị MDC (`%X{requestId}`). Nhờ vậy lọc được toàn bộ log của **một request**.

```java
@Component
@Order(Ordered.HIGHEST_PRECEDENCE)
public class RequestIdFilter extends OncePerRequestFilter {

    private static final String HEADER = "X-Request-Id";

    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res, FilterChain chain)
            throws ServletException, IOException {
        String requestId = Optional.ofNullable(req.getHeader(HEADER))
                .filter(s -> s.matches("[A-Za-z0-9-]{1,64}"))    // không tin tuyệt đối input
                .orElse(UUID.randomUUID().toString());
        MDC.put("requestId", requestId);
        res.setHeader(HEADER, requestId);
        try {
            chain.doFilter(req, res);
        } finally {
            MDC.clear();     // BẮT BUỘC: thread của pool sẽ được dùng lại cho request khác
        }
    }
}
```

Có thể thêm `userId` sau khi xác thực. Với `@Async`, MDC **không tự truyền** sang thread mới → dùng `TaskDecorator`:

```java
@Bean
public TaskDecorator mdcTaskDecorator() {
    return runnable -> {
        Map<String, String> context = MDC.getCopyOfContextMap();
        return () -> {
            if (context != null) MDC.setContextMap(context);
            try { runnable.run(); } finally { MDC.clear(); }
        };
    };
}
```

Spring Boot tự gắn bean `TaskDecorator` vào executor auto-configured.

> Khi dùng **Micrometer Tracing** (`micrometer-tracing-bridge-otel` hoặc `-brave`), Spring Boot tự đưa `traceId`/`spanId` vào MDC và log pattern mặc định, đồng thời lan truyền trace qua HTTP/Kafka giữa các service.

#### JSON log (structured logging)

Log dạng text khó cho máy phân tích. Log JSON giúp Loki/Elasticsearch lọc theo trường (`level`, `requestId`, `orderId`).

**Spring Boot 3.4+** hỗ trợ sẵn, không cần thư viện:

```yaml
logging:
  structured:
    format:
      console: ecs        # ecs | logstash | gelf
      # file: logstash
```

Thêm trường nghiệp vụ bằng MDC hoặc fluent API của SLF4J 2:

```java
log.atInfo()
   .setMessage("Order placed")
   .addKeyValue("orderId", order.getId())
   .addKeyValue("total", order.getTotal())
   .log();
```

Kết quả (rút gọn):

```json
{"@timestamp":"2025-01-10T14:03:12.511Z","log.level":"INFO","message":"Order placed",
 "process.thread.name":"http-nio-8080-exec-3","log.logger":"com.example.bookstore.order.OrderService",
 "requestId":"8f2c...","orderId":101,"total":400000,"ecs.version":"8.11"}
```

Với Spring Boot < 3.4: dùng thư viện `net.logstash.logback:logstash-logback-encoder` với `<encoder class="net.logstash.logback.encoder.LogstashEncoder"/>`.

### Actuator

**Là gì:** module cung cấp các endpoint quản trị/giám sát: health, info, metrics, loggers, env, threaddump, heapdump, prometheus...

```yaml
spring:
  application:
    name: bookstore-api

management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus,loggers   # mặc định chỉ có "health"
  endpoint:
    health:
      show-details: when-authorized
      probes:
        enabled: true          # /actuator/health/liveness và /readiness
  info:
    env:
      enabled: true
    git:
      mode: simple
  metrics:
    tags:
      application: ${spring.application.name}
  # Tuỳ chọn: tách cổng quản trị, không mở ra internet
  server:
    port: 8081

info:
  app:
    name: BookStore API
    version: "@project.version@"     # Maven resource filtering (spring-boot-starter-parent bật sẵn với @..@)
```

| Endpoint | Công dụng |
|---------|-----------|
| `/actuator/health` | Trạng thái UP/DOWN (DB, Redis, disk...) |
| `/actuator/health/liveness` | App còn "sống"? (fail → restart container) |
| `/actuator/health/readiness` | Sẵn sàng nhận traffic? (fail → ngừng route traffic) |
| `/actuator/info` | Version, git commit, build time |
| `/actuator/metrics` | Danh sách metric, xem từng metric |
| `/actuator/prometheus` | Metric định dạng Prometheus |
| `/actuator/loggers` | Xem/đổi log level |
| `/actuator/threaddump`, `/heapdump` | Chẩn đoán (rất nhạy cảm!) |

Custom health indicator — kiểm tra dịch vụ thanh toán:

```java
@Component
@RequiredArgsConstructor
public class PaymentGatewayHealthIndicator implements HealthIndicator {

    private final PaymentClient paymentClient;

    @Override
    public Health health() {
        try {
            long ms = paymentClient.ping();
            return Health.up().withDetail("latencyMs", ms).build();
        } catch (Exception e) {
            return Health.down(e).build();
        }
    }
}
```

> Cẩn thận: đừng đưa dependency bên ngoài vào **liveness** — dịch vụ thanh toán chết không có nghĩa là phải restart BookStore. Chỉ đưa vào readiness nếu thật sự không phục vụ được khi thiếu nó.

Bảo mật Actuator (Spring Security, [Bài 7](07-spring-security.md)):

```java
@Bean
@Order(1)
SecurityFilterChain actuatorChain(HttpSecurity http) throws Exception {
    http.securityMatcher(EndpointRequest.toAnyEndpoint())
        .authorizeHttpRequests(auth -> auth
                .requestMatchers(EndpointRequest.to(HealthEndpoint.class, InfoEndpoint.class)).permitAll()
                .anyRequest().hasRole("OPS"))
        .httpBasic(Customizer.withDefaults());
    return http.build();
}
```

Nếu Prometheus cần scrape `/actuator/prometheus`, hoặc cho phép theo mạng nội bộ (cổng quản trị riêng `management.server.port` không mở ra ngoài), hoặc cấu hình basic auth trong Prometheus.

### Prometheus (Micrometer)

**Micrometer** là "SLF4J cho metrics": API chung, đẩy ra nhiều backend (Prometheus, Datadog, CloudWatch...). **Prometheus** là hệ thống time-series **pull** (định kỳ gọi `/actuator/prometheus` để lấy số liệu).

```
 BookStore ──/actuator/prometheus──◀── scrape mỗi 15s ── Prometheus (TSDB) ◀── PromQL ── Grafana
```

Spring Boot tự cung cấp sẵn rất nhiều metric: `http.server.requests`, `jvm.memory.used`, `jvm.gc.pause`, `hikaricp.connections.active`, `process.cpu.usage`, `tomcat.threads.busy`, `cache.gets`...

#### Các loại metric

| Loại | Ý nghĩa | Ví dụ |
|-----|---------|-------|
| Counter | Chỉ tăng | Số đơn đã tạo |
| Gauge | Giá trị hiện tại, lên xuống | Số đơn đang chờ xử lý, kích thước queue |
| Timer | Thời gian + số lần | Thời gian gọi payment gateway |
| DistributionSummary | Phân bố giá trị (không phải thời gian) | Giá trị đơn hàng |

#### Metric nghiệp vụ

```java
@Service
public class OrderMetrics {

    private final Counter ordersCreated;
    private final DistributionSummary orderAmount;
    private final MeterRegistry registry;

    public OrderMetrics(MeterRegistry registry, OrderRepository orderRepository) {
        this.registry = registry;
        this.ordersCreated = Counter.builder("bookstore.orders.created")
                .description("Số đơn hàng được tạo")
                .register(registry);
        this.orderAmount = DistributionSummary.builder("bookstore.orders.amount")
                .baseUnit("vnd")
                .register(registry);
        Gauge.builder("bookstore.orders.pending", orderRepository, OrderRepository::countPending)
                .register(registry);
    }

    public void orderCreated(BigDecimal total, String paymentMethod) {
        ordersCreated.increment();
        orderAmount.record(total.doubleValue());
        // tag động: chỉ dùng giá trị có số lượng ít (low cardinality)
        registry.counter("bookstore.orders.by_payment", "method", paymentMethod).increment();
    }
}
```

Đo thời gian bằng annotation (cần bean `TimedAspect` và AOP):

```java
@Configuration
public class MetricsConfig {
    @Bean
    TimedAspect timedAspect(MeterRegistry registry) {
        return new TimedAspect(registry);
    }
}

@Timed(value = "bookstore.payment.charge", histogram = true)
public PaymentResult charge(PaymentRequest req) { ... }
```

Bật histogram để tính percentile (p95, p99) phía Prometheus:

```yaml
management:
  metrics:
    distribution:
      percentiles-histogram:
        http.server.requests: true
      slo:
        http.server.requests: 100ms,300ms,1s
```

Trên endpoint Prometheus, tên metric được đổi dấu `.` thành `_` và thêm hậu tố: `bookstore_orders_created_total`, `http_server_requests_seconds_count`, `http_server_requests_seconds_bucket`.

#### Cấu hình Prometheus

`monitoring/prometheus.yml`:

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: bookstore-api
    metrics_path: /actuator/prometheus
    static_configs:
      - targets: ["host.docker.internal:8080"]   # app chạy trên máy host
```

> Trên Linux, `host.docker.internal` cần thêm `extra_hosts: ["host.docker.internal:host-gateway"]` trong compose. Khi app chạy chung compose thì dùng tên service, ví dụ `app:8080`.

PromQL hay dùng:

```promql
# Số request/giây theo URI
sum by (uri) (rate(http_server_requests_seconds_count[1m]))

# Tỉ lệ lỗi 5xx
sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m]))
  / sum(rate(http_server_requests_seconds_count[5m]))

# p95 latency theo URI (cần percentiles-histogram)
histogram_quantile(0.95, sum by (le, uri) (rate(http_server_requests_seconds_bucket[5m])))

# Số đơn tạo mỗi phút
increase(bookstore_orders_created_total[1m])

# Heap đang dùng
sum(jvm_memory_used_bytes{area="heap"})
```

### Grafana

**Là gì:** công cụ dashboard và alerting, đọc dữ liệu từ nhiều nguồn (Prometheus, Loki, Elasticsearch, Tempo...).

`monitoring/docker-compose.yml`:

```yaml
services:
  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
    extra_hosts:
      - "host.docker.internal:host-gateway"

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    environment:
      GF_SECURITY_ADMIN_USER: admin
      GF_SECURITY_ADMIN_PASSWORD: admin   # chỉ dùng cho local
    volumes:
      - ./grafana/provisioning:/etc/grafana/provisioning:ro
      - grafana-data:/var/lib/grafana
    depends_on:
      - prometheus

volumes:
  grafana-data:
```

> Production nên ghim version cụ thể thay vì `latest`.

Tự động thêm datasource — `monitoring/grafana/provisioning/datasources/prometheus.yml`:

```yaml
apiVersion: 1
datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true
```

Các bước:
1. `docker compose up -d`, mở `http://localhost:3000` (admin/admin).
2. **Dashboards → New → Import**: nhập ID dashboard cộng đồng (ví dụ *JVM (Micrometer)*) từ grafana.com/grafana/dashboards, chọn datasource Prometheus.
3. Tạo dashboard riêng cho BookStore: panel "Đơn/phút", "Tỉ lệ lỗi 5xx", "p95 latency", "HikariCP active connections".
4. **Alerting**: tạo alert rule, ví dụ tỉ lệ 5xx > 5% trong 5 phút → gửi Slack/Email/Telegram.

Dashboard gợi ý cho BookStore:

| Panel | Query |
|-------|-------|
| Request rate | `sum(rate(http_server_requests_seconds_count[1m]))` |
| Error rate | công thức 5xx ở trên |
| p95 latency | `histogram_quantile(0.95, ...)` |
| Đơn hàng/phút | `increase(bookstore_orders_created_total[1m])` |
| DB pool | `hikaricp_connections_active`, `hikaricp_connections_pending` |
| JVM heap / GC | `jvm_memory_used_bytes`, `rate(jvm_gc_pause_seconds_sum[1m])` |

Mở rộng: **Loki** (log) + **Tempo** (trace) để trong Grafana nhảy từ một điểm metric bất thường → trace → log của cùng `traceId`.

## ⚠️ Lỗi thường gặp & Best practices

- **Log dữ liệu nhạy cảm** (mật khẩu, JWT, số thẻ, OTP) → vi phạm bảo mật. Mask hoặc không log.
- **Nối chuỗi trong log** thay vì `{}` → tốn CPU; **`e.getMessage()` thay vì truyền `e`** → mất stack trace.
- **Log-and-throw** ở mọi tầng → một lỗi in ra 5 lần. Log ở nơi xử lý (thường là `@RestControllerAdvice`).
- **Quên `MDC.clear()`** → requestId của request trước "rò" sang request sau.
- **Expose tất cả actuator endpoint** (`include: "*"`) ra internet → lộ `env`, `heapdump` (chứa secret). Chỉ expose cần thiết, bảo vệ bằng security hoặc cổng nội bộ.
- **Tag có cardinality cao** (userId, orderId, URL chứa ID) trong metric → bùng nổ số time series, Prometheus hết RAM. Spring dùng URI template (`/api/books/{id}`) là đúng.
- **Liveness probe kiểm tra DB** → DB chập chờn làm Kubernetes restart toàn bộ pod.
- Best practice: log JSON ra stdout trên production; mức INFO mặc định; DEBUG bật tạm thời qua `/actuator/loggers`.
- Best practice: đặt cảnh báo theo triệu chứng người dùng cảm nhận (error rate, latency) thay vì chỉ CPU.

## 💼 Câu hỏi phỏng vấn

1. SLF4J và Logback khác nhau thế nào?
<details><summary>Đáp án</summary>

SLF4J là facade (API), Logback là implementation. Code gọi SLF4J; có thể thay implementation (Log4j2) mà không sửa code. Spring Boot mặc định dùng Logback.
</details>

2. Vì sao dùng `logback-spring.xml` thay vì `logback.xml`?
<details><summary>Đáp án</summary>

`logback.xml` được Logback nạp quá sớm, trước khi Spring khởi tạo. `logback-spring.xml` được Spring Boot nạp nên hỗ trợ `<springProfile>` và `<springProperty>` (đọc giá trị từ Environment).
</details>

3. MDC là gì? Ứng dụng?
<details><summary>Đáp án</summary>

Mapped Diagnostic Context: map key-value gắn với thread hiện tại, được in vào mọi dòng log qua `%X{key}` hoặc thành trường trong JSON log. Dùng để gắn requestId/traceId/userId, giúp lọc log theo request. Phải clear sau mỗi request và truyền thủ công sang thread khác.
</details>

4. Liveness và readiness probe khác nhau thế nào?
<details><summary>Đáp án</summary>

Liveness: app có bị treo/hỏng không thể tự hồi phục không → fail thì restart. Readiness: app có sẵn sàng nhận traffic không (đang khởi động, đang tải cache, dependency thiết yếu chưa sẵn sàng) → fail thì ngừng route traffic nhưng không restart.
</details>

5. Counter, Gauge, Timer khác nhau thế nào?
<details><summary>Đáp án</summary>

Counter chỉ tăng (tổng số sự kiện, dùng `rate()` để ra tốc độ). Gauge là giá trị tức thời có thể lên xuống (kích thước queue, số kết nối). Timer đo thời gian và số lần của sự kiện, có thể kèm histogram để tính percentile.
</details>

6. Prometheus thu thập metric theo cơ chế nào?
<details><summary>Đáp án</summary>

Pull: Prometheus định kỳ gọi HTTP tới endpoint metrics của target (`/actuator/prometheus`) theo `scrape_interval`. Với job ngắn hạn không kịp scrape thì dùng Pushgateway.
</details>

7. "High cardinality" trong metric là gì, vì sao nguy hiểm?
<details><summary>Đáp án</summary>

Mỗi tổ hợp giá trị tag tạo một time series riêng. Tag có nhiều giá trị (userId, orderId, email, URL thô) tạo ra hàng triệu series, làm Prometheus tốn RAM/CPU và chậm. Chỉ dùng tag có tập giá trị nhỏ, cố định.
</details>

8. Làm sao tính p95 latency của API?
<details><summary>Đáp án</summary>

Bật `management.metrics.distribution.percentiles-histogram.http.server.requests=true` để xuất histogram bucket, rồi dùng PromQL `histogram_quantile(0.95, sum by (le, uri) (rate(http_server_requests_seconds_bucket[5m])))`. Percentile tính phía client (`percentiles`) không aggregate được giữa nhiều instance.
</details>

9. Những actuator endpoint nào nguy hiểm nếu public?
<details><summary>Đáp án</summary>

`env`, `configprops` (lộ cấu hình, có thể có secret), `heapdump` (chứa toàn bộ bộ nhớ, có password/token), `threaddump`, `loggers` (cho phép đổi log level), `shutdown`. Chỉ expose `health`/`info` công khai, còn lại bảo vệ hoặc chạy ở cổng nội bộ.
</details>

## 🏋️ Bài tập

**Cơ bản**
- Thêm `RequestIdFilter` với MDC, in `requestId` trong log pattern; trả header `X-Request-Id`.
- Bật Actuator, expose `health,info,metrics,prometheus`, hiển thị version app trong `/actuator/info`.

**Trung bình**
- Viết `logback-spring.xml`: profile `dev` log text màu ra console, profile `prod` log JSON (structured logging) ra console.
- Thêm metric `bookstore.orders.created` (Counter), `bookstore.orders.pending` (Gauge), `@Timed` cho `PaymentClient.charge`.

**Nâng cao**
- Dựng Prometheus + Grafana bằng compose, provisioning datasource, tạo dashboard BookStore 6 panel như bảng trên và một alert rule tỉ lệ 5xx > 5%.
- Thêm Micrometer Tracing (OpenTelemetry bridge) + Zipkin/Tempo; kiểm chứng `traceId` xuất hiện trong log và lan truyền qua Kafka ([Bài 10](10-async-messaging.md)).

## 🔗 Tài liệu tham khảo

- [Spring Boot – Logging](https://docs.spring.io/spring-boot/reference/features/logging.html)
- [Spring Boot – Actuator](https://docs.spring.io/spring-boot/reference/actuator/index.html)
- [Spring Boot – Metrics](https://docs.spring.io/spring-boot/reference/actuator/metrics.html)
- [Logback – Manual](https://logback.qos.ch/manual/index.html)
- [SLF4J – Manual](https://www.slf4j.org/manual.html)
- [Micrometer – Documentation](https://docs.micrometer.io/micrometer/reference/)
- [Prometheus – Documentation](https://prometheus.io/docs/introduction/overview/)
- [Grafana – Documentation](https://grafana.com/docs/grafana/latest/)
