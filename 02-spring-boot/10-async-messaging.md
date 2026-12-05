# Bài 10: Async & Messaging

> Giai đoạn 2: Spring Boot Backend · [← Bài trước](09-rate-limiter.md) · [Roadmap](ROADMAP.md) · [Bài sau →](11-mail-notification.md)

> **Project xuyên suốt – BookStore API:** khi khách đặt hàng (`POST /api/orders`), hệ thống phải: lưu đơn, gửi email xác nhận, trừ tồn kho, thông báo cho bộ phận giao hàng, cập nhật thống kê. Làm tất cả **đồng bộ** trong một request là chậm và dễ lỗi dây chuyền. Bài này tách các việc đó ra chạy bất đồng bộ.

## 🎯 Mục tiêu

- Dùng `@Async` đúng cách, cấu hình thread pool, bật **virtual threads**.
- Lập lịch công việc định kỳ với `@Scheduled`.
- Gửi/nhận message qua **Kafka** (`spring-kafka`) và **RabbitMQ** (`spring-amqp`), biết khi nào chọn cái nào.
- Thiết kế **event-driven** trong một ứng dụng: `ApplicationEvent`, `@TransactionalEventListener`, và hiểu **Outbox pattern**.

## 🧰 Chuẩn bị

```xml
<dependency>
    <groupId>org.springframework.kafka</groupId>
    <artifactId>spring-kafka</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-amqp</artifactId>
</dependency>
```

(Version do Spring Boot quản lý, không cần ghi.) `@Async`, `@Scheduled`, `ApplicationEvent` có sẵn trong Spring Core.

Chạy broker bằng Docker:

```bash
# Kafka (KRaft mode, không cần ZooKeeper)
docker run -d --name kafka -p 9092:9092 apache/kafka:3.8.0

# RabbitMQ kèm giao diện quản trị http://localhost:15672 (guest/guest)
docker run -d --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:3-management
```

## 📚 Lý thuyết

### Đồng bộ vs bất đồng bộ

```
Đồng bộ:   Client ─▶ [lưu đơn 50ms][gửi mail 800ms][trừ kho 100ms] ─▶ response sau ~950ms

Bất đồng bộ: Client ─▶ [lưu đơn 50ms] ─▶ response sau ~50ms
                           └─▶ (thread khác / message broker) gửi mail, trừ kho...
```

| Cách | Phạm vi | Bền vững khi app crash? | Ví dụ |
|------|---------|------------------------|-------|
| `@Async` | Trong 1 JVM | Không (task trong RAM mất) | Gửi email không quan trọng |
| `ApplicationEvent` | Trong 1 JVM | Không | Tách module trong monolith |
| Kafka / RabbitMQ | Giữa các service | Có (message lưu ở broker) | Đơn hàng → kho, giao hàng |

### @Async

**Là gì:** đánh dấu method sẽ chạy trên một thread khác (lấy từ `TaskExecutor`), caller trả về ngay.

**Khi nào dùng:** tác vụ phụ, không cần kết quả ngay, chấp nhận mất nếu app crash (gửi email, ghi log audit, gọi webhook).

```java
@SpringBootApplication
@EnableAsync
public class BookstoreApplication { ... }
```

```java
@Service
@Slf4j
public class NotificationService {

    @Async
    public void sendOrderConfirmation(Long orderId) {
        log.info("Gửi email cho đơn {} trên thread {}", orderId, Thread.currentThread());
        // gọi MailService (Bài 11)
    }

    @Async
    public CompletableFuture<Integer> recalculateStats() {
        int total = ...;
        return CompletableFuture.completedFuture(total);
    }
}
```

Kiểu trả về hợp lệ: `void`, `Future`, `CompletableFuture` (khuyên dùng).

#### Cấu hình executor

Spring Boot tự tạo bean `applicationTaskExecutor` (`ThreadPoolTaskExecutor`). Tinh chỉnh bằng yml:

```yaml
spring:
  task:
    execution:
      thread-name-prefix: bookstore-async-
      pool:
        core-size: 4
        max-size: 16
        queue-capacity: 500
        keep-alive: 60s
      shutdown:
        await-termination: true
        await-termination-period: 30s
```

> Thread pool chỉ tạo thêm thread vượt `core-size` khi **queue đã đầy**. Nếu `queue-capacity` không giới hạn thì `max-size` vô nghĩa.

Executor riêng cho từng loại việc + xử lý exception của method `void`:

```java
@Configuration
@EnableAsync
public class AsyncConfig implements AsyncConfigurer {

    @Bean(name = "mailExecutor")
    public ThreadPoolTaskExecutor mailExecutor() {
        ThreadPoolTaskExecutor ex = new ThreadPoolTaskExecutor();
        ex.setCorePoolSize(2);
        ex.setMaxPoolSize(4);
        ex.setQueueCapacity(200);
        ex.setThreadNamePrefix("mail-");
        ex.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());
        ex.initialize();
        return ex;
    }

    @Override
    public AsyncUncaughtExceptionHandler getAsyncUncaughtExceptionHandler() {
        return (ex, method, params) ->
                LoggerFactory.getLogger(method.getDeclaringClass())
                        .error("Lỗi @Async ở {}: {}", method.getName(), ex.getMessage(), ex);
    }
}
```

```java
@Async("mailExecutor")
public void sendOrderConfirmation(Long orderId) { ... }
```

#### Virtual threads (Java 21 + Spring Boot 3.2+)

```yaml
spring:
  threads:
    virtual:
      enabled: true
```

Khi bật:
- Tomcat xử lý mỗi request trên một virtual thread.
- `applicationTaskExecutor` trở thành `SimpleAsyncTaskExecutor` dùng virtual thread (mỗi task một virtual thread, không còn pool), áp dụng cho `@Async`.
- Scheduler cho `@Scheduled` cũng dùng virtual threads.
- Listener của Kafka/RabbitMQ cũng có thể chạy trên virtual threads.

| | Platform thread pool | Virtual threads |
|---|---|---|
| Phù hợp | CPU-bound, cần giới hạn song song | I/O-bound (gọi DB, HTTP, mail) |
| Giới hạn đồng thời | Theo `max-size` | Gần như không giới hạn → cần tự giới hạn (Semaphore, connection pool) |
| Lưu ý | | Tránh `synchronized` bọc I/O dài trên JDK 21 (pinning, đã cải thiện ở JDK 24); không pool virtual thread |

> Virtual threads không làm DB nhanh hơn: nếu HikariCP có 10 connection thì 10.000 virtual thread vẫn phải chờ 10 connection đó.

#### Bẫy self-invocation

`@Async` hoạt động qua **proxy** (giống `@Transactional`). Gọi từ method khác **trong cùng class** sẽ không qua proxy → chạy đồng bộ.

```java
@Service
public class OrderService {
    public void place(...) {
        this.sendMail();      // ❌ KHÔNG async
    }
    @Async public void sendMail() { ... }
}
```

Giải pháp: tách sang bean khác (`NotificationService`) và inject vào.

### @Scheduled

**Là gì:** chạy method theo lịch (định kỳ hoặc cron).

**Khi nào dùng:** dọn dữ liệu, huỷ đơn quá hạn thanh toán, gửi báo cáo hằng ngày, poll outbox.

```java
@Configuration
@EnableScheduling
public class SchedulingConfig { }
```

```java
@Component
@RequiredArgsConstructor
@Slf4j
public class OrderJobs {

    private final OrderRepository orderRepository;

    // Cách nhau 5 phút tính từ khi lần trước KẾT THÚC
    @Scheduled(fixedDelay = 5, timeUnit = TimeUnit.MINUTES)
    @Transactional
    public void cancelUnpaidOrders() {
        int n = orderRepository.cancelUnpaidBefore(Instant.now().minus(Duration.ofMinutes(30)));
        log.info("Đã huỷ {} đơn quá hạn thanh toán", n);
    }

    // Cách nhau 10s tính từ khi lần trước BẮT ĐẦU, chờ 30s sau khi app khởi động
    @Scheduled(fixedRate = 10_000, initialDelay = 30_000)
    public void heartbeat() { ... }

    // Cron 6 trường: giây phút giờ ngày tháng thứ  → 7h sáng mỗi ngày
    @Scheduled(cron = "0 0 7 * * *", zone = "Asia/Ho_Chi_Minh")
    public void dailySalesReport() { ... }

    // Lấy từ cấu hình
    @Scheduled(cron = "${bookstore.jobs.cleanup-cron}")
    public void cleanup() { ... }
}
```

Mặc định scheduler chỉ có **1 thread** → job chậm sẽ làm trễ job khác:

```yaml
spring:
  task:
    scheduling:
      pool:
        size: 4
      thread-name-prefix: bookstore-sched-
```

| Thuộc tính | Ý nghĩa |
|-----------|---------|
| `fixedRate` | Chu kỳ tính từ lúc bắt đầu lần trước |
| `fixedDelay` | Khoảng nghỉ tính từ lúc kết thúc lần trước |
| `initialDelay` | Chờ trước lần chạy đầu |
| `cron` | Biểu thức cron 6 trường (có giây), hỗ trợ macro `@daily`, `@hourly` |

**Nhiều instance:** mỗi instance đều chạy job → job chạy N lần. Giải pháp: thư viện **ShedLock** (lock qua DB/Redis), hoặc chạy job ở một service riêng, hoặc dùng Quartz cluster.

### Kafka / RabbitMQ

#### Khái niệm

```
Kafka:     Producer ─▶ Topic "orders" [P0][P1][P2] (log lưu theo retention)
                                     │
                     Consumer group "inventory" (mỗi partition ↔ 1 consumer)
                     Consumer group "shipping"  (đọc độc lập, offset riêng)

RabbitMQ:  Producer ─▶ Exchange ──(routing key / binding)──▶ Queue ─▶ Consumer
                       (direct / topic / fanout / headers)     (message xoá sau khi ack)
```

| Tiêu chí | Kafka | RabbitMQ |
|---------|-------|----------|
| Mô hình | Distributed commit log | Message broker (queue) |
| Lưu message | Giữ theo thời gian, đọc lại được (replay) | Xoá sau khi consumer ack |
| Thông lượng | Rất cao (hàng trăm nghìn msg/s) | Cao, thấp hơn Kafka |
| Thứ tự | Đảm bảo trong 1 partition | Trong 1 queue với 1 consumer |
| Routing | Đơn giản (topic, key → partition) | Rất linh hoạt (exchange types) |
| Phù hợp | Event streaming, log, analytics, event sourcing | Task queue, RPC, routing phức tạp |

#### Spring Kafka

```yaml
spring:
  kafka:
    bootstrap-servers: localhost:9092
    producer:
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.springframework.kafka.support.serializer.JsonSerializer
      acks: all
    consumer:
      group-id: bookstore-inventory
      auto-offset-reset: earliest
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.springframework.kafka.support.serializer.JsonDeserializer
      properties:
        spring.json.trusted.packages: "com.example.bookstore.*"
```

```java
public record OrderPlacedEvent(Long orderId, Long userId, List<Item> items, BigDecimal total) {
    public record Item(Long bookId, int quantity) {}
}
```

```java
@Configuration
public class KafkaTopicConfig {
    @Bean
    public NewTopic ordersTopic() {
        return TopicBuilder.name("bookstore.orders").partitions(3).replicas(1).build();
    }
}
```

Producer:

```java
@Component
@RequiredArgsConstructor
@Slf4j
public class OrderEventProducer {

    private final KafkaTemplate<String, OrderPlacedEvent> kafkaTemplate;

    public void publish(OrderPlacedEvent event) {
        // key = orderId → mọi event của cùng 1 đơn vào cùng partition → giữ thứ tự
        kafkaTemplate.send("bookstore.orders", event.orderId().toString(), event)
                .whenComplete((result, ex) -> {
                    if (ex != null) {
                        log.error("Gửi event đơn {} thất bại", event.orderId(), ex);
                    } else {
                        log.info("Đã gửi đơn {} vào partition {} offset {}", event.orderId(),
                                result.getRecordMetadata().partition(),
                                result.getRecordMetadata().offset());
                    }
                });
    }
}
```

(Từ spring-kafka 3.0, `send()` trả về `CompletableFuture<SendResult<K,V>>`.)

Consumer:

```java
@Component
@RequiredArgsConstructor
@Slf4j
public class InventoryListener {

    private final InventoryService inventoryService;

    @KafkaListener(topics = "bookstore.orders", groupId = "bookstore-inventory", concurrency = "3")
    public void onOrderPlaced(OrderPlacedEvent event) {
        log.info("Trừ kho cho đơn {}", event.orderId());
        inventoryService.reserve(event.items());   // nên idempotent: có thể nhận trùng
    }
}
```

Retry + Dead Letter Topic khi xử lý lỗi:

```java
@Bean
public DefaultErrorHandler kafkaErrorHandler(KafkaTemplate<Object, Object> template) {
    var recoverer = new DeadLetterPublishingRecoverer(template); // gửi sang topic "<topic>-dlt"
    return new DefaultErrorHandler(recoverer, new FixedBackOff(1000L, 3)); // thử lại 3 lần, cách 1s
}
```

Spring Boot tự gắn bean `CommonErrorHandler` này vào listener container factory mặc định.

#### Spring AMQP (RabbitMQ)

```yaml
spring:
  rabbitmq:
    host: localhost
    port: 5672
    username: guest
    password: guest
    listener:
      simple:
        retry:
          enabled: true
          max-attempts: 3
          initial-interval: 1s
```

```java
@Configuration
public class RabbitConfig {

    public static final String EXCHANGE = "bookstore.exchange";
    public static final String SHIPPING_QUEUE = "bookstore.shipping";

    @Bean
    TopicExchange bookstoreExchange() {
        return new TopicExchange(EXCHANGE);
    }

    @Bean
    Queue shippingQueue() {
        return QueueBuilder.durable(SHIPPING_QUEUE)
                .deadLetterExchange("bookstore.dlx")
                .build();
    }

    @Bean
    Binding shippingBinding(Queue shippingQueue, TopicExchange bookstoreExchange) {
        return BindingBuilder.bind(shippingQueue).to(bookstoreExchange).with("order.*");
    }

    // Gửi/nhận object dưới dạng JSON thay vì Java serialization
    @Bean
    MessageConverter jsonMessageConverter() {
        return new Jackson2JsonMessageConverter();
    }
}
```

```java
@Component
@RequiredArgsConstructor
public class ShippingPublisher {
    private final RabbitTemplate rabbitTemplate;

    public void orderPaid(OrderPlacedEvent event) {
        rabbitTemplate.convertAndSend(RabbitConfig.EXCHANGE, "order.paid", event);
    }
}

@Component
@Slf4j
public class ShippingListener {
    @RabbitListener(queues = RabbitConfig.SHIPPING_QUEUE)
    public void handle(OrderPlacedEvent event) {
        log.info("Tạo vận đơn cho đơn {}", event.orderId());
    }
}
```

Spring Boot tự áp `MessageConverter` bean cho cả `RabbitTemplate` và listener.

#### Delivery semantics

| Mức | Ý nghĩa | Cách đạt |
|-----|---------|---------|
| At-most-once | Có thể mất, không trùng | Ack trước khi xử lý |
| At-least-once | Không mất, có thể trùng | Ack sau khi xử lý (mặc định phổ biến) |
| Exactly-once | Không mất, không trùng | Rất khó; thực tế = at-least-once + **consumer idempotent** |

Consumer idempotent: lưu `eventId` đã xử lý vào bảng `processed_events` (unique key), gặp lại thì bỏ qua.

### Event-driven trong ứng dụng

#### ApplicationEvent

Giúp `OrderService` không phụ thuộc trực tiếp vào `NotificationService`, `InventoryService`... (loose coupling).

```java
public record OrderPlaced(Long orderId, String customerEmail) {}   // từ Spring 4.2 event có thể là POJO/record
```

```java
@Service
@RequiredArgsConstructor
public class OrderService {
    private final OrderRepository orderRepository;
    private final ApplicationEventPublisher events;

    @Transactional
    public OrderResponse placeOrder(CreateOrderRequest req) {
        Order order = orderRepository.save(Order.from(req));
        events.publishEvent(new OrderPlaced(order.getId(), req.email()));
        return OrderResponse.from(order);
    }
}
```

```java
@Component
public class OrderEventHandlers {

    @EventListener                    // chạy ĐỒNG BỘ, cùng thread và cùng transaction với publisher
    public void audit(OrderPlaced e) { ... }
}
```

#### @TransactionalEventListener

Vấn đề: nếu gửi email ngay trong `@EventListener` mà sau đó transaction **rollback** → khách nhận email cho đơn không tồn tại.

```java
@Component
@RequiredArgsConstructor
public class OrderPlacedNotifier {

    private final MailService mailService;

    @Async
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void sendConfirmation(OrderPlaced e) {
        mailService.sendOrderConfirmation(e.orderId(), e.customerEmail());
    }
}
```

| Phase | Khi nào chạy |
|-------|--------------|
| `BEFORE_COMMIT` | Ngay trước commit (còn trong transaction) |
| `AFTER_COMMIT` (mặc định) | Sau khi commit thành công |
| `AFTER_ROLLBACK` | Sau khi rollback |
| `AFTER_COMPLETION` | Sau commit hoặc rollback |

Lưu ý:
- Nếu publish khi **không có transaction**, listener mặc định **không chạy** (trừ khi `fallbackExecution = true`).
- Trong `AFTER_COMMIT`, transaction cũ đã commit; muốn ghi DB thì method listener cần `@Transactional(propagation = Propagation.REQUIRES_NEW)`.

#### Outbox pattern (sơ lược)

Vấn đề **dual write**: lưu đơn vào DB **và** gửi message lên Kafka là 2 hệ thống khác nhau, không có transaction chung.
- Lưu DB OK, gửi Kafka lỗi → service khác không bao giờ biết đơn mới.
- Gửi Kafka OK, DB rollback → service khác xử lý đơn "ma".

Giải pháp: ghi event vào bảng `outbox` **trong cùng transaction** với dữ liệu nghiệp vụ, sau đó một tiến trình khác đọc outbox và publish.

```
┌──────────── 1 DB transaction ────────────┐
│ INSERT INTO orders ...                   │
│ INSERT INTO outbox(id, aggregate_id,     │
│        type, payload, created_at) ...    │
└──────────────────────────────────────────┘
                │
   Relay: @Scheduled poller  hoặc  CDC (Debezium đọc WAL)
                │
                ▼
           Kafka topic ──▶ consumers (idempotent)
```

```java
@Scheduled(fixedDelay = 2000)
@Transactional
public void relayOutbox() {
    List<OutboxEvent> batch = outboxRepository.findTop100ByPublishedAtIsNullOrderByCreatedAt();
    for (OutboxEvent e : batch) {
        kafkaTemplate.send(e.getTopic(), e.getAggregateId(), e.getPayload()).join(); // chờ ack
        e.markPublished(Instant.now());
    }
}
```

Outbox đảm bảo **at-least-once** → consumer vẫn phải idempotent. Khi chạy nhiều instance, poller cần lock (`SELECT ... FOR UPDATE SKIP LOCKED` hoặc ShedLock).

## ⚠️ Lỗi thường gặp & Best practices

- **Quên `@EnableAsync` / `@EnableScheduling`** → annotation không có tác dụng, không báo lỗi.
- **Self-invocation** với `@Async` → chạy đồng bộ.
- **`@Async` trên method `private`** hoặc class không phải bean → không có proxy.
- **Exception trong `@Async void` bị "nuốt"** → cấu hình `AsyncUncaughtExceptionHandler`, hoặc trả `CompletableFuture`.
- **Mất context**: `SecurityContext`, MDC (traceId), transaction không tự truyền sang thread mới. Dùng `TaskDecorator` để copy MDC; dùng `DelegatingSecurityContextAsyncTaskExecutor` nếu cần security context.
- **Lazy loading trong @Async**: truyền entity JPA sang thread khác → `LazyInitializationException`. Truyền **ID** hoặc DTO.
- **Job `@Scheduled` chạy trùng** khi scale nhiều instance → ShedLock.
- **Consumer không idempotent** → trừ kho 2 lần khi message bị gửi lại.
- **Tin tưởng mọi class khi deserialize JSON** (`trusted.packages: "*"`) → rủi ro bảo mật; chỉ liệt kê package của bạn.
- Best practice: message nên có `eventId`, `occurredAt`, `version` để hỗ trợ idempotency và tiến hoá schema.
- Best practice: luôn có Dead Letter Queue/Topic và cảnh báo khi DLQ có message.

## 💼 Câu hỏi phỏng vấn

1. `@Async` hoạt động như thế nào? Vì sao gọi trong cùng class không async?
<details><summary>Đáp án</summary>

Spring tạo proxy (AOP) bao quanh bean; khi gọi method qua proxy, interceptor submit lời gọi vào `TaskExecutor`. Gọi `this.method()` bỏ qua proxy nên chạy trực tiếp, đồng bộ.
</details>

2. `fixedRate` khác `fixedDelay` thế nào?
<details><summary>Đáp án</summary>

`fixedRate` đo từ thời điểm bắt đầu lần chạy trước; `fixedDelay` đo từ lúc lần trước kết thúc. Với scheduler mặc định, các lần chạy của cùng một method không chồng lên nhau; nếu job chạy lâu hơn rate thì lần sau chạy ngay khi lần trước xong.
</details>

3. Bật `spring.threads.virtual.enabled=true` thay đổi gì?
<details><summary>Đáp án</summary>

Tomcat/Jetty xử lý request trên virtual threads; `applicationTaskExecutor` thành `SimpleAsyncTaskExecutor` dùng virtual threads cho `@Async`; scheduling cũng dùng virtual threads. Hợp với workload I/O-bound. Cần Java 21+ và Spring Boot 3.2+.
</details>

4. Kafka và RabbitMQ khác nhau cơ bản ở đâu?
<details><summary>Đáp án</summary>

Kafka là log phân tán: message được giữ theo retention, nhiều consumer group đọc độc lập và có thể replay; thứ tự theo partition; throughput rất cao. RabbitMQ là broker với exchange/queue, routing linh hoạt, message bị xoá sau khi ack; phù hợp task queue, work distribution.
</details>

5. Làm sao đảm bảo thứ tự message trong Kafka?
<details><summary>Đáp án</summary>

Thứ tự chỉ đảm bảo trong một partition. Dùng cùng message key (ví dụ orderId) để các message liên quan vào cùng partition; producer bật idempotence (mặc định ở Kafka client mới) để retry không làm đảo thứ tự.
</details>

6. `@TransactionalEventListener` khác `@EventListener` ra sao?
<details><summary>Đáp án</summary>

`@EventListener` chạy ngay khi publish, trong cùng transaction. `@TransactionalEventListener` được hoãn đến một phase của transaction (mặc định AFTER_COMMIT), tránh tác dụng phụ (gửi mail, gửi message) khi transaction rollback. Không có transaction thì mặc định không chạy.
</details>

7. Outbox pattern giải quyết vấn đề gì?
<details><summary>Đáp án</summary>

Vấn đề dual write: cập nhật DB và gửi message không atomic. Outbox ghi event vào bảng trong cùng transaction với dữ liệu, một relay (poller hoặc CDC như Debezium) đọc bảng và publish lên broker. Kết quả là at-least-once, consumer cần idempotent.
</details>

8. Exactly-once trong thực tế đạt được như thế nào?
<details><summary>Đáp án</summary>

Hầu hết hệ thống dùng at-least-once kết hợp consumer idempotent (dedupe bằng eventId, unique constraint, upsert). Kafka có transactions cho luồng consume-transform-produce trong Kafka, nhưng khi có side effect ra hệ thống ngoài vẫn cần idempotency.
</details>

9. Job `@Scheduled` chạy trên 3 instance thì sao?
<details><summary>Đáp án</summary>

Mỗi instance chạy độc lập → job chạy 3 lần. Dùng distributed lock (ShedLock với JDBC/Redis), Quartz clustered, hoặc tách job ra một worker duy nhất / Kubernetes CronJob.
</details>

## 🏋️ Bài tập

**Cơ bản**
- Bật `@EnableAsync`, chuyển việc gửi email xác nhận đơn sang `@Async("mailExecutor")`. Log tên thread để kiểm chứng. Thử bật virtual threads và so sánh tên thread.
- Viết job `@Scheduled` huỷ đơn `PENDING_PAYMENT` quá 30 phút.

**Trung bình**
- Publish `OrderPlaced` bằng `ApplicationEventPublisher`; dùng `@TransactionalEventListener(AFTER_COMMIT)` để gửi mail. Viết test chứng minh khi transaction rollback thì không có mail nào được gửi.
- Gửi `OrderPlacedEvent` lên Kafka topic `bookstore.orders`, viết consumer trừ tồn kho, cấu hình `DefaultErrorHandler` + DLT.

**Nâng cao**
- Cài đặt Outbox: bảng `outbox_event` (Flyway migration), ghi trong `placeOrder`, poller dùng `SELECT ... FOR UPDATE SKIP LOCKED` publish lên Kafka. Consumer idempotent bằng bảng `processed_event`.
- Làm phiên bản RabbitMQ: exchange `bookstore.exchange`, queue `shipping` và `analytics` (topic routing `order.*`), có DLX.

## 🔗 Tài liệu tham khảo

- [Spring Boot – Task Execution and Scheduling](https://docs.spring.io/spring-boot/reference/features/task-execution-and-scheduling.html)
- [Spring Framework – Task Execution and Scheduling](https://docs.spring.io/spring-framework/reference/integration/scheduling.html)
- [Spring for Apache Kafka – Reference](https://docs.spring.io/spring-kafka/reference/)
- [Spring AMQP – Reference](https://docs.spring.io/spring-amqp/reference/)
- [Spring Framework – Transaction-bound Events](https://docs.spring.io/spring-framework/reference/data-access/transaction/event.html)
- [Apache Kafka – Documentation](https://kafka.apache.org/documentation/)
- [RabbitMQ – Tutorials](https://www.rabbitmq.com/tutorials)
- [microservices.io – Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html)
- [Baeldung – How To Do @Async in Spring](https://www.baeldung.com/spring-async)
