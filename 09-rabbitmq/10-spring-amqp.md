# Bài 10: Spring Boot với Spring AMQP ⭐

> Chuyên đề: RabbitMQ · [← Bài trước](09-message-design.md) · [Roadmap](ROADMAP.md) · [Bài sau →](11-dotnet-client-masstransit.md)

> **Bối cảnh:** Các bài trước rải rác những mẩu Spring AMQP: `RabbitTemplate` ở bài 5, `@RabbitListener` ở bài 6, retry ở bài 7, message converter ở bài 9. Team Notification (Java) giờ cần dựng **một service hoàn chỉnh**: nhận `order.placed` và `order.paid`, gửi email, publish `notification.email-sent`, có retry/DLQ, chống trùng, tracing, health check. Họ cũng muốn hiểu Spring làm gì **bên dưới** các annotation, để khi có sự cố (consumer im lặng, channel bị đóng, message lặp vô hạn) biết nhìn vào đâu. Bài này gom tất cả thành một bức tranh: kiến trúc Spring AMQP, cấu hình, khai báo topology, gửi, nhận, xử lý lỗi, quan sát và kiểm thử.

## 🎯 Mục tiêu

- Nắm các thành phần: `CachingConnectionFactory`, `RabbitTemplate`, `RabbitAdmin`, listener container, `MessageConverter`.
- Cấu hình `application.yml` đầy đủ cho production: confirms, returns, prefetch, concurrency, requeue, retry.
- Khai báo topology bằng bean (`Declarables`) và biết khi nào **tắt** tự khai báo.
- Gửi với `RabbitTemplate` (confirm, return), nhận với `@RabbitListener` (nhiều kiểu chữ ký, ack thủ công, trả lời).
- Xử lý lỗi đúng tầng: error handler, fatal exception, retry, recoverer.
- Bật tracing/metrics với Micrometer, health check với Actuator, chạy listener trên virtual thread.

## 🧰 Chuẩn bị

- Spring Boot 3.x, Java 21: [Spring Boot roadmap](../02-spring-boot/ROADMAP.md), [Spring bài 10](../02-spring-boot/10-async-messaging.md).
- Bài [5](05-reliable-publishing.md), [6](06-reliable-consuming.md), [7](07-retry-dead-letter.md), [9](09-message-design.md) của chuyên đề này.

```xml
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-amqp</artifactId>
</dependency>
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

---

## 📚 Lý thuyết

### 1. Kiến trúc Spring AMQP

```
                    ┌────────────────────────── ứng dụng Spring Boot ──────────────────────────┐
                    │                                                                          │
 @Service ──send──▶ │ RabbitTemplate ──▶ MessageConverter (object → Message)                   │
                    │        │                                                                 │
                    │        ▼                                                                 │
                    │ CachingConnectionFactory ── cache channel ── 1 connection (hoặc 2:       │──▶ RabbitMQ
                    │        ▲                                      publisher / consumer)      │
                    │        │                                                                 │
                    │ RabbitAdmin: khi connection mở → declare mọi bean Exchange/Queue/Binding │
                    │        │                                                                 │
                    │ Listener container (Simple/Direct) ── consumer, prefetch, ack, retry     │
 @RabbitListener ◀──│        └──▶ MessageConverter (Message → object) ──▶ gọi method của bạn   │
                    └──────────────────────────────────────────────────────────────────────────┘
```

| Thành phần | Vai trò | Ghi nhớ |
|---|---|---|
| `CachingConnectionFactory` | Một connection dùng chung, **cache channel** (mặc định 25) để không mở/đóng channel liên tục | Có thể dùng connection riêng cho publisher (`setUsePublisherConnection`) |
| `RabbitTemplate` | Gửi/nhận, chuyển đổi object, confirm/return, request-reply | **Thread-safe**: một bean dùng chung |
| `RabbitAdmin` (`AmqpAdmin`) | Khai báo mọi bean `Exchange`, `Queue`, `Binding`, `Declarables` mỗi khi connection được mở (kể cả sau khi kết nối lại) | Tắt được bằng `spring.rabbitmq.dynamic: false` |
| Listener container | Quản lý consumer, thread, prefetch, ack/nack, retry advice, khởi động lại khi lỗi | `@RabbitListener` tạo container qua container factory |
| `MessageConverter` | Object ↔ `Message` (body + properties) | Dùng `Jackson2JsonMessageConverter` với ánh xạ type ([bài 9](09-message-design.md)) |

**Hai loại listener container:**

| | `SimpleMessageListenerContainer` (mặc định) | `DirectMessageListenerContainer` |
|---|---|---|
| Cách gọi listener | Thread riêng của container, nhận từ hàng đợi nội bộ | Gọi trực tiếp trên thread của client RabbitMQ |
| Concurrency | `concurrency` / `max-concurrency`: tự tăng/giảm số consumer theo tải | `consumers-per-queue` cố định |
| Gom lô (batch listener) | Hỗ trợ tốt | Hạn chế |
| Chi phí | Thêm một bước chuyển thread | Ít overhead hơn |
| Chọn khi | Mặc định, cần tự co giãn hoặc batch | Nhiều queue, cần độ trễ thấp, đơn giản |

### 2. Cấu hình `application.yml` cho production

```yaml
spring:
  application:
    name: notification-service                  # dùng làm tên connection trên Management UI
  threads:
    virtual:
      enabled: true                              # Boot 3.2+: listener chạy trên virtual thread
  rabbitmq:
    addresses: ${RABBITMQ_ADDRESSES:amqp://localhost:5672}
    username: notification-service
    password: ${RABBITMQ_PASSWORD}
    virtual-host: bookstore
    connection-timeout: 5s
    dynamic: true                                # false khi hạ tầng đã tạo sẵn topology (mục 3)

    # --- gửi (bài 5) ---
    publisher-confirm-type: correlated
    publisher-returns: true
    template:
      mandatory: true
      reply-timeout: 2s
      observation-enabled: true                  # tracing khi gửi

    # --- nhận (bài 6, 7) ---
    listener:
      type: simple
      simple:
        acknowledge-mode: auto                   # container ack sau khi method trả về
        prefetch: 20
        concurrency: 2
        max-concurrency: 8
        default-requeue-rejected: false          # ⚠️ exception → không requeue (mặc định true)
        missing-queues-fatal: false              # queue chưa có thì chờ, không làm app chết lúc khởi động
        observation-enabled: true                # tracing khi nhận
        retry:
          enabled: true                          # retry trong process (bài 7)
          max-attempts: 3
          initial-interval: 500ms
          multiplier: 2
          max-interval: 2s

management:
  endpoints.web.exposure.include: health,info,prometheus
  endpoint.health.show-details: when-authorized
```

> 💡 `spring.rabbitmq.listener.simple.retry.*` chỉ cho retry **trong process**. Khi hết lượt mà không có recoverer, message bị reject và đi theo DLX của queue. Retry có delay dài dùng topology ở [bài 7](07-retry-dead-letter.md).

### 3. Khai báo topology

**Bean thông thường:** `RabbitAdmin` khai báo mọi bean `Exchange`/`Queue`/`Binding` khi connection mở.

```java
@Configuration
public class NotificationTopology {

    static final String Q_ORDER_PLACED = "notification.sales-order-placed";

    @Bean
    Declarables notificationDeclarables() {
        var salesEvents = ExchangeBuilder.topicExchange("sales.events").durable(true).build();
        var notificationEvents = ExchangeBuilder.topicExchange("notification.events").durable(true).build();

        var dlq = QueueBuilder.durable(Q_ORDER_PLACED + ".dlq").quorum().build();
        var main = QueueBuilder.durable(Q_ORDER_PLACED).quorum()
                .deliveryLimit(10)
                .deadLetterExchange("").deadLetterRoutingKey(Q_ORDER_PLACED + ".dlq")
                .build();

        return new Declarables(
                salesEvents, notificationEvents, dlq, main,
                BindingBuilder.bind(main).to((TopicExchange) salesEvents).with("order.placed"));
    }
}
```

**Khai báo ngay trên listener** (tiện cho topology đơn giản):

```java
@RabbitListener(bindings = @QueueBinding(
        value = @Queue(value = "notification.sales-order-paid", durable = "true",
                       arguments = @Argument(name = "x-queue-type", value = "quorum")),
        exchange = @Exchange(value = "sales.events", type = ExchangeTypes.TOPIC),
        key = "order.paid"))
public void onOrderPaid(OrderPaidV1 event) { ... }
```

Những điều cần biết:
- `RabbitAdmin` khai báo **lại** mỗi lần kết nối lại: nếu ai đó xóa nhầm queue, nó được tạo lại tự động.
- Khai báo **khác thuộc tính** với đối tượng đã có → `PRECONDITION_FAILED`, `RabbitAdmin` ghi log lỗi (đặt `ignoreDeclarationExceptions` nếu muốn bỏ qua có chủ đích).
- Không tự khai báo exchange của **service khác** (ở ví dụ trên `sales.events` thuộc team Order). Ở đây khai báo lại để dev local chạy được độc lập; trên môi trường có phân quyền ([bài 2](02-setup-tools.md)), bỏ bean đó hoặc đặt `spring.rabbitmq.dynamic: false` và để hạ tầng tạo topology.

### 4. Gửi message

```java
@Component
public class EmailSentPublisher {
    private final RabbitTemplate rabbit;

    public EmailSentPublisher(RabbitTemplate rabbit) { this.rabbit = rabbit; }

    public void publish(EmailSentV1 event) {
        String messageId = event.emailId();                          // ID nghiệp vụ, ổn định
        var correlation = new CorrelationData(messageId);
        rabbit.convertAndSend("notification.events", "email.sent", event, m -> {
            var p = m.getMessageProperties();
            p.setMessageId(messageId);
            p.setType("notification.email-sent.v1");
            p.setAppId("notification-service");
            return m;
        }, correlation);

        try {
            var confirm = correlation.getFuture().get(5, TimeUnit.SECONDS);
            if (correlation.getReturned() != null) throw new IllegalStateException("Không định tuyến được " + messageId);
            if (!confirm.isAck()) throw new IllegalStateException("Broker nack " + messageId + ": " + confirm.getReason());
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new IllegalStateException(e);
        } catch (ExecutionException | TimeoutException e) {
            throw new IllegalStateException("Không có confirm cho " + messageId, e);
        }
    }
}
```

Một số API hữu ích khác của `RabbitTemplate`:

| API | Dùng khi |
|---|---|
| `convertAndSend(exchange, key, obj, postProcessor, correlation)` | Gửi thông thường |
| `setReturnsCallback(returned -> ...)` | Xử lý return tập trung (log, metric) thay vì từng lần gửi |
| `setConfirmCallback((correlation, ack, cause) -> ...)` | Xử lý confirm tập trung, bất đồng bộ |
| `invoke(ops -> { ...; ops.waitForConfirmsOrDie(10_000); return null; })` | Gửi một lô trên **cùng một channel** rồi chờ confirm cả lô (cần `publisher-confirm-type: simple`) |
| `convertSendAndReceiveAsType(...)` | Request/reply ([bài 8](08-messaging-patterns.md)) |
| `receiveAndConvert(queue, timeoutMs)` | Kéo một message (công cụ, test); không dùng thay listener |

> ⚠️ `rabbitTemplate.setChannelTransacted(true)` dùng transaction AMQP: chậm và **không** làm DB và RabbitMQ nhất quán với nhau. Muốn nhất quán DB + message: Transactional Outbox ([bài 12](12-outbox-inbox.md)).

### 5. Nhận message với `@RabbitListener`

Các kiểu chữ ký method thường dùng:

```java
// 1. Chỉ payload (converter chuyển body thành object)
@RabbitListener(queues = "notification.sales-order-placed")
public void on(OrderPlacedV1 event) { ... }

// 2. Payload + header
@RabbitListener(queues = "notification.sales-order-placed")
public void on(OrderPlacedV1 event,
               @Header(AmqpHeaders.MESSAGE_ID) String messageId,
               @Header(name = "x-retry-count", required = false) Integer retryCount) { ... }

// 3. Message gốc (cần body thô, mọi property)
@RabbitListener(queues = "audit.raw")
public void on(org.springframework.amqp.core.Message message) { ... }

// 4. Ack thủ công: chỉ khi thật sự cần (ví dụ ack sau một bước bất đồng bộ)
@RabbitListener(queues = "erp.inventory-changes", ackMode = "MANUAL")
public void on(InventoryChangedV1 event, Channel channel,
               @Header(AmqpHeaders.DELIVERY_TAG) long tag) throws IOException {
    erp.push(event);
    channel.basicAck(tag, false);
}

// 5. Một class nghe nhiều loại message trên cùng queue
@Component
@RabbitListener(queues = "notification.sales-all")
public class SalesEventsListener {
    @RabbitHandler public void on(OrderPlacedV1 e) { ... }
    @RabbitHandler public void on(OrderPaidV1 e) { ... }
    @RabbitHandler(isDefault = true) public void unknown(Object o) { log.warn("Bỏ qua {}", o.getClass()); }
}

// 6. Request/reply: giá trị trả về được gửi tới reply_to
@RabbitListener(queues = "shipping.quote")
public ShippingQuote quote(QuoteRequest request) { ... }
```

Thuộc tính hữu ích của `@RabbitListener`: `id` (để điều khiển container: dừng/chạy qua `RabbitListenerEndpointRegistry`), `concurrency` (ghi đè cấu hình chung, ví dụ `"1"` cho queue cần tuần tự), `autoStartup = "false"` (bật bằng tay, ví dụ sau khi warm-up cache), `containerFactory` (dùng factory khác: prefetch/retry khác).

### 6. Xử lý lỗi: lỗi đi qua những tầng nào?

```
method listener ném exception
   │
   ▼
Retry advice (nếu bật): thử lại N lần trong process ─── hết lượt ──▶ MessageRecoverer
   │                                                                (RepublishMessageRecoverer → DLQ, bài 7)
   ▼ (không có recoverer)
ErrorHandler của container (ConditionalRejectingErrorHandler)
   │  exception "fatal" (JSON sai, MessageConversionException...) → reject, KHÔNG requeue
   │  exception khác → requeue theo default-requeue-rejected
   ▼
Broker: requeue, hoặc dead-letter theo DLX của queue
```

Công cụ ở từng tầng:

| Muốn | Dùng |
|---|---|
| Lỗi nghiệp vụ vĩnh viễn: không retry, vào DLQ ngay | Ném `AmqpRejectAndDontRequeueException`. Nếu bật retry advice, cấu hình retry policy để **không** thử lại exception này (retry policy mặc định thử lại mọi exception) |
| Đánh dấu thêm exception của bạn là "fatal" | `ConditionalRejectingErrorHandler` với `DefaultExceptionStrategy` tùy biến (bên dưới) |
| Biến exception thành phản hồi (request/reply), hoặc log/metric theo listener | `RabbitListenerErrorHandler` đặt qua `@RabbitListener(errorHandler = "beanName")` |
| Retry trong process + đưa vào DLQ khi hết lượt | Retry advice + `RepublishMessageRecoverer` ([bài 7](07-retry-dead-letter.md)) |
| Buộc requeue ngay (hiếm) | Ném `ImmediateRequeueAmqpException` |

```java
@Bean
SimpleRabbitListenerContainerFactory rabbitListenerContainerFactory(
        SimpleRabbitListenerContainerFactoryConfigurer configurer, ConnectionFactory cf) {
    var factory = new SimpleRabbitListenerContainerFactory();
    configurer.configure(factory, cf);                         // giữ mọi cấu hình từ application.yml
    factory.setErrorHandler(new ConditionalRejectingErrorHandler(
            new ConditionalRejectingErrorHandler.DefaultExceptionStrategy() {
                @Override
                protected boolean isUserCauseFatal(Throwable cause) {
                    return cause instanceof InvalidOrderException
                        || cause instanceof jakarta.validation.ValidationException;
                }
            }));
    return factory;
}
```

> ⚠️ Khi bạn tự khai báo bean `rabbitListenerContainerFactory`, hãy dùng `SimpleRabbitListenerContainerFactoryConfigurer` như trên; nếu `new` factory trần, mọi cấu hình `spring.rabbitmq.listener.simple.*` trong YAML (prefetch, retry...) **bị bỏ qua** một cách âm thầm.

### 7. Quan sát: tracing, metrics, health

- **Tracing**: `observation-enabled: true` (template và listener) + Micrometer Tracing (OpenTelemetry bridge). Khi gửi, Spring thêm header `traceparent`; khi nhận, listener tiếp tục cùng trace. Một đơn hàng hiện thành **một trace** đi qua `OrderService` → RabbitMQ → `NotificationService` trên Jaeger/Tempo.
- **Metrics**: Actuator xuất metric của client RabbitMQ (`rabbitmq.connections`, `rabbitmq.published`, `rabbitmq.consumed`, `rabbitmq.acknowledged`, `rabbitmq.rejected`...) và metric observation của listener (thời gian xử lý, số lỗi) qua `/actuator/prometheus`. Metric phía broker (độ dài queue) lấy từ Prometheus plugin của RabbitMQ ([bài 16](16-operations-security.md)).
- **Health**: `RabbitHealthIndicator` kiểm tra kết nối tới broker, hiện trong `/actuator/health`. Lưu ý: dùng cho **readiness** hợp lý hơn **liveness** (broker chập chờn không nên khiến Kubernetes giết pod liên tục).

### 8. Virtual threads

Với Spring Boot 3.2+ và `spring.threads.virtual.enabled: true`, listener container dùng virtual thread. Lợi ích rõ nhất khi listener **chờ I/O** (gọi API gửi email, DB): tăng `concurrency` mà không tốn thread hệ điều hành. Giới hạn thật lúc này là **tài nguyên bên dưới** (pool kết nối DB, giới hạn rate của nhà cung cấp email), nên vẫn đặt `max-concurrency` hợp lý. Xem thêm [Java bài 12: Virtual threads](../01-java-core/12-virtual-thread.md).

### 9. Spring Cloud Stream (biết là có)

**Spring Cloud Stream** trừu tượng hóa broker thành "binder": viết `Consumer<OrderPlacedV1>` / `Supplier`/`Function`, cấu hình binding trong YAML, đổi RabbitMQ ↔ Kafka mà ít đổi code. Đổi lại: thêm một lớp trừu tượng, một số tính năng riêng của RabbitMQ phải cấu hình qua thuộc tính của binder, debug khó hơn. Hợp khi tổ chức dùng nhiều broker; nếu chỉ dùng RabbitMQ, Spring AMQP trực tiếp rõ ràng hơn.

---

## 🛒 Áp dụng vào bookstore: `NotificationService` hoàn chỉnh

```
notification-service/
├── src/main/java/com/bookstore/notification/
│   ├── NotificationApplication.java
│   ├── messaging/
│   │   ├── NotificationTopology.java          ← Declarables: queue chính, retry, dlq (bài 7)
│   │   ├── RabbitConfig.java                  ← MessageConverter có type mapping (bài 9), container factory, error handler
│   │   ├── SalesEventsListener.java           ← @RabbitListener order.placed / order.paid
│   │   └── EmailSentPublisher.java            ← RabbitTemplate + confirm
│   ├── email/EmailService.java                ← gửi qua nhà cung cấp, idempotency key = message_id
│   └── persistence/ProcessedMessageRepository.java
└── src/main/resources/application.yml
```

Listener chính:

```java
@Component
public class SalesEventsListener {
    private static final Logger log = LoggerFactory.getLogger(SalesEventsListener.class);
    private final ProcessedMessageRepository processed;
    private final EmailService email;
    private final EmailSentPublisher publisher;

    public SalesEventsListener(ProcessedMessageRepository processed, EmailService email, EmailSentPublisher publisher) {
        this.processed = processed;
        this.email = email;
        this.publisher = publisher;
    }

    @RabbitListener(id = "order-placed-email", queues = NotificationTopology.Q_ORDER_PLACED)
    @Transactional
    public void onOrderPlaced(OrderPlacedV1 event, @Header(AmqpHeaders.MESSAGE_ID) String messageId) {
        if (!processed.tryMark("notification.order-placed", messageId)) {     // INSERT ... ON CONFLICT DO NOTHING
            log.info("Bỏ qua bản trùng {}", messageId);
            return;
        }
        if (event.lines() == null || event.lines().isEmpty())
            throw new AmqpRejectAndDontRequeueException("Đơn " + event.orderId() + " không có dòng hàng");

        var sent = email.sendOrderConfirmation(event, /* idempotencyKey */ messageId);
        publisher.publish(new EmailSentV1(sent.emailId(), event.orderId(), "order-confirmation"));
    }
}
```

Kiểm tra từng yêu cầu:

| Yêu cầu | Đã làm |
|---|---|
| Không mất message khi service chết | Ack sau khi method xong (`acknowledge-mode: auto`), quorum queue |
| Không gửi email hai lần | `processed_messages` + idempotency key ở nhà cung cấp email |
| Lỗi vĩnh viễn không lặp | `AmqpRejectAndDontRequeueException`, `default-requeue-rejected: false`, fatal exception strategy |
| Lỗi tạm thời được thử lại | Retry trong process 3 lần; topology retry có delay ([bài 7](07-retry-dead-letter.md)) cho lỗi kéo dài |
| Biết message nào chết | DLQ + header lỗi + cảnh báo |
| Theo dõi được | Trace xuyên service, metric listener, `/actuator/health` |
| Đa ngôn ngữ | Type mapping tên logic, tolerant reader ([bài 9](09-message-design.md)) |

> ⚠️ Gửi email (tác dụng phụ bên ngoài) nằm **trong** `@Transactional`: nếu commit DB lỗi sau khi email đã gửi, message được giao lại, nhưng `tryMark` đã rollback nên email có thể gửi lại. Idempotency key ở nhà cung cấp email chặn trường hợp này. Publish `EmailSentV1` cũng nằm trong cùng đoạn: muốn chặt chẽ tuyệt đối, ghi sự kiện vào outbox thay vì publish trực tiếp ([bài 12](12-outbox-inbox.md)).

> ☕ **So với .NET:** Spring AMQP tương ứng với **MassTransit** hơn là với RabbitMQ.Client thuần: container, retry, error queue, serializer, tracing có sẵn. Bảng đối chiếu ở [bài 11](11-dotnet-client-masstransit.md).

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Để mặc định `default-requeue-rejected: true` | Vòng lặp poison message | `false` + retry có kiểm soát |
| Tự `new SimpleRabbitListenerContainerFactory()` không qua configurer | Cấu hình YAML bị bỏ qua âm thầm | Dùng `SimpleRabbitListenerContainerFactoryConfigurer` |
| Dùng `SimpleMessageConverter` / tên class trong `__TypeId__` | Không tương tác được với service ngôn ngữ khác | `Jackson2JsonMessageConverter` + type mapping |
| Mỗi service khai báo exchange của service khác với thuộc tính khác | `PRECONDITION_FAILED` khi khởi động | Chỉ khai báo đối tượng mình sở hữu; `dynamic: false` khi hạ tầng quản lý |
| Để `missing-queues-fatal` mặc định (`true`) khi queue do hạ tầng tạo chậm | App chết lúc khởi động | `false`, hoặc đảm bảo thứ tự triển khai |
| `channelTransacted` để "nhất quán với DB" | Chậm, không nhất quán thật | Outbox |
| Retry trong process với thời gian dài | Giữ consumer, vượt consumer timeout | Retry ngắn trong process; delay dài dùng queue TTL |
| Health check RabbitMQ dùng làm liveness | Pod bị restart hàng loạt khi broker chập chờn | Dùng cho readiness |
| Ack thủ công nhưng quên ack ở một nhánh | Message unacked mãi, consumer kẹt khi đủ prefetch | Ưu tiên `auto`; nếu `MANUAL` thì `try/finally` rõ ràng |

---

## 💼 Câu hỏi phỏng vấn

**1. Kể các thành phần chính của Spring AMQP và vai trò của chúng.**
<details><summary>Đáp án</summary>

`CachingConnectionFactory` (connection dùng chung, cache channel), `RabbitTemplate` (gửi/nhận, chuyển đổi, confirm/return, request-reply; thread-safe), `RabbitAdmin` (khai báo bean exchange/queue/binding khi connection mở), listener container (consumer, thread, prefetch, ack, retry, khởi động lại), `MessageConverter` (object ↔ message).
</details>

**2. `SimpleMessageListenerContainer` và `DirectMessageListenerContainer` khác nhau thế nào?**
<details><summary>Đáp án</summary>

Simple: listener chạy trên thread riêng của container, hỗ trợ tự co giãn số consumer (`concurrency`/`max-concurrency`) và batch tốt; là mặc định. Direct: listener chạy trực tiếp trên thread của client RabbitMQ, số consumer mỗi queue cố định, ít overhead, hợp khi nhiều queue và cần độ trễ thấp.
</details>

**3. Exception trong `@RabbitListener` đi qua những tầng xử lý nào?**
<details><summary>Đáp án</summary>

Retry advice (nếu bật) thử lại trong process; hết lượt thì `MessageRecoverer` (ví dụ republish sang DLQ hoặc reject). Nếu không có retry/recoverer, `ErrorHandler` của container (`ConditionalRejectingErrorHandler`) quyết định: exception fatal (lỗi chuyển đổi message, hoặc do bạn đánh dấu) thì reject không requeue; còn lại theo `default-requeue-rejected`. Cuối cùng broker requeue hoặc dead-letter theo DLX. `AmqpRejectAndDontRequeueException` buộc không requeue.
</details>

**4. `RabbitAdmin` khai báo topology khi nào? Khi nào nên tắt?**
<details><summary>Đáp án</summary>

Mỗi khi connection được mở (lần đầu và sau khi kết nối lại), khai báo mọi bean Exchange/Queue/Binding/Declarables trong context. Nên tắt (`spring.rabbitmq.dynamic: false`, hoặc không khai báo bean) khi topology do hạ tầng quản lý và ứng dụng chạy với quyền hạn chế không có `configure`.
</details>

**5. Làm sao tracing xuyên qua RabbitMQ trong Spring Boot?**
<details><summary>Đáp án</summary>

Bật Micrometer Observation cho template và listener (`spring.rabbitmq.template.observation-enabled`, `spring.rabbitmq.listener.simple.observation-enabled`) cùng Micrometer Tracing (OpenTelemetry/Brave). Khi gửi, ngữ cảnh trace được đưa vào header (`traceparent`); listener đọc header và tiếp tục cùng trace.
</details>

**6. Có những cách gửi tin cậy nào với `RabbitTemplate`?**
<details><summary>Đáp án</summary>

`publisher-confirm-type: correlated` + `CorrelationData` (chờ `getFuture()` hoặc callback tập trung `setConfirmCallback`), `publisher-returns` + `mandatory` để nhận return (`getReturned()` hoặc `setReturnsCallback`). `publisher-confirm-type: simple` + `invoke(... waitForConfirmsOrDie)` để gửi một lô trên cùng channel. Tránh `channelTransacted`.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Dựng `NotificationService` tối thiểu: YAML như mục 2, `Declarables`, một `@RabbitListener` in ra sự kiện. Mở Management UI xem tên connection và số consumer.
2. Thêm `@RabbitHandler` cho hai loại sự kiện trên cùng queue, gửi thêm một loại lạ để xem handler mặc định.

**Trung bình**
3. Tạo bean `rabbitListenerContainerFactory` hai cách: `new` trần và qua configurer; chứng minh cách thứ nhất làm mất `prefetch` trong YAML (xem tab Channels).
4. Bật tracing với OpenTelemetry + Jaeger (Docker), gửi một đơn từ `OrderService` (Spring), xem trace đi qua cả hai service.

**Nâng cao**
5. Hoàn thiện `NotificationService` theo bảng yêu cầu: retry trong process + topology retry có delay ([bài 7](07-retry-dead-letter.md)) bằng `MessageRecoverer` tùy biến, DLQ, idempotent, publish `EmailSentV1` có confirm.
6. Đổi sang `listener.type: direct`, đo thông lượng và độ trễ xử lý với PerfTest làm producer, so với `simple`. Thử thêm virtual threads với listener có `Thread.sleep(200)` giả lập I/O.

---

## 🔗 Tài liệu tham khảo

- [Spring AMQP Reference](https://docs.spring.io/spring-amqp/reference/)
- [Spring Boot: Messaging, AMQP](https://docs.spring.io/spring-boot/reference/messaging/amqp.html) · [Application properties: spring.rabbitmq.*](https://docs.spring.io/spring-boot/appendix/application-properties/index.html#appendix.application-properties.integration)
- [Spring AMQP: Choosing a Container](https://docs.spring.io/spring-amqp/reference/amqp/receiving-messages/choose-container.html)
- [Spring AMQP: Exception Handling](https://docs.spring.io/spring-amqp/reference/amqp/exception-handling.html) · [Annotation-driven Listener Endpoints](https://docs.spring.io/spring-amqp/reference/amqp/receiving-messages/async-annotation-driven.html)
- [Spring AMQP: Micrometer Observation](https://docs.spring.io/spring-amqp/reference/amqp/receiving-messages/micrometer-observation.html)
- [Spring Cloud Stream RabbitMQ Binder](https://docs.spring.io/spring-cloud-stream/reference/rabbit/rabbit_overview.html)
- Liên quan trong repo: [Spring bài 10](../02-spring-boot/10-async-messaging.md) · [Bài 5](05-reliable-publishing.md) · [Bài 6](06-reliable-consuming.md) · [Bài 7](07-retry-dead-letter.md) · [Bài 9](09-message-design.md)
