# Bài 10: Spring Boot với Spring Kafka ⭐

> Chuyên đề: Kafka · [← Bài trước](09-schema-event-design.md) · [Roadmap](ROADMAP.md) · [Bài sau →](11-dotnet-confluent-kafka.md)

> **Bối cảnh:** Bốn service Java của bookstore (Shipping, Analytics, Notification, Payment) đều dùng Spring Kafka, nhưng mỗi team cấu hình một kiểu. Shipping đặt `concurrency = 50` cho topic 24 partition: 26 thread ngồi không. Analytics dùng `JsonSerializer` mặc định, gửi header `__TypeId__` với tên class Java; consumer .NET không hiểu header này, còn consumer Java của team khác thì lỗi vì không có class đó trên classpath. Payment tự gọi `consumer.commitSync()` trong listener và xung đột với cơ chế commit của container. Notification không cấu hình error handler nên bản ghi lỗi bị bỏ qua sau 10 lần thử ([bài 7](07-error-handling-retry-dlt.md)). Bài này hệ thống lại Spring Kafka: kiến trúc, cấu hình Spring Boot, gửi, nhận, ack mode, batch, error handling, transaction, observability, và cách gom tất cả thành một **starter dùng chung**.

## 🎯 Mục tiêu

- Nắm kiến trúc: `ProducerFactory`/`KafkaTemplate`, `ConsumerFactory`, **listener container** (concurrent, message listener container), `KafkaAdmin`.
- Cấu hình Spring Boot `spring.kafka.*` đầy đủ, hiểu từng nhóm khóa.
- Gửi bằng `KafkaTemplate` có header, xử lý kết quả, `ProducerListener`.
- Viết `@KafkaListener` với các chữ ký phương thức khác nhau, `@KafkaHandler`, batch listener.
- Chọn **`AckMode`** và `concurrency` đúng; pause/resume listener lúc chạy.
- Tránh bẫy **type header** của `JsonSerializer` khi giao tiếp với service không phải Java.
- Bật observability (Micrometer, tracing), dùng virtual threads; xem trước cách test.

## 🧰 Chuẩn bị

- Spring Boot 3.x, `org.springframework.kafka:spring-kafka`. Kiến thức Spring Boot: [Spring bài 10: Async & Messaging](../02-spring-boot/10-async-messaging.md).
- Producer, consumer, lỗi, transaction, schema ở bài 5–9 của chuyên đề này.

> Spring Boot 4 / Spring Kafka 4 chuyển sang Jackson 3 và có lớp JSON serializer mới (`JacksonJsonSerializer`/`JacksonJsonDeserializer`), lớp cũ được đánh dấu deprecated. Ý tưởng trong bài không đổi; kiểm tra tên lớp theo phiên bản bạn dùng.

---

## 📚 Lý thuyết

### 1. Kiến trúc

```
Gửi:
  KafkaTemplate ──▶ ProducerFactory (DefaultKafkaProducerFactory) ──▶ KafkaProducer (dùng chung, thread-safe)
                    └─ transaction-id-prefix → mỗi transaction một producer từ pool

Nhận:
  @KafkaListener ──đăng ký──▶ KafkaListenerEndpointRegistry
                               └─ ConcurrentKafkaListenerContainerFactory (cấu hình chung)
                                   └─ ConcurrentMessageListenerContainer (concurrency = N)
                                       ├─ KafkaMessageListenerContainer #1 ── 1 KafkaConsumer, 1 thread poll
                                       ├─ KafkaMessageListenerContainer #2 ── ...
                                       └─ ...  mỗi container con: poll → gọi listener → commit theo AckMode
                                           lỗi → CommonErrorHandler (DefaultErrorHandler) → retry / recoverer (DLT)

Quản trị:
  KafkaAdmin ── tạo các bean NewTopic khi khởi động
```

Hệ quả:
- **`concurrency` = số consumer (số thread)** trong một instance. Tổng số consumer của group = `concurrency × số instance`; lớn hơn số partition thì phần dư ngồi không.
- Listener của một container con chạy **tuần tự** trên thread của nó: thứ tự theo partition được giữ, và listener chậm làm chậm cả các partition của container đó.
- Container **tự commit** offset theo `AckMode`. Đừng gọi `commitSync` trên consumer trong listener (lỗi của team Payment).

### 2. Cấu hình Spring Boot

```yaml
spring:
  kafka:
    bootstrap-servers: ${KAFKA_BOOTSTRAP:localhost:9092}
    client-id: shipping-service
    properties:                                   # áp dụng cho cả producer, consumer, admin
      schema.registry.url: ${SCHEMA_REGISTRY:http://localhost:8081}

    producer:
      acks: all
      compression-type: zstd
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.apache.kafka.common.serialization.StringSerializer
      properties:
        enable.idempotence: true
        delivery.timeout.ms: 120000
        linger.ms: 10
      # transaction-id-prefix: shipping-${POD_NAME:local}-   # bật transaction (bài 8)

    consumer:
      group-id: shipping-service
      auto-offset-reset: earliest
      enable-auto-commit: false                   # để container quản lý commit
      max-poll-records: 100
      isolation-level: read_committed
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.springframework.kafka.support.serializer.ErrorHandlingDeserializer
      properties:
        spring.deserializer.value.delegate.class: org.apache.kafka.common.serialization.StringDeserializer
        group.protocol: consumer                  # giao thức rebalance mới (bài 6)

    listener:
      ack-mode: record                            # mặc định: batch
      concurrency: 3
      observation-enabled: true                   # Micrometer observation cho listener
      missing-topics-fatal: false

    template:
      observation-enabled: true                   # observation cho KafkaTemplate

    admin:
      fail-fast: true                             # không kết nối được broker khi khởi động → dừng ứng dụng
```

| Nhóm | Ghi chú |
|---|---|
| `spring.kafka.properties.*` | Khóa Kafka gốc dùng chung; khóa không có thuộc tính Spring Boot riêng thì đặt ở `producer.properties` / `consumer.properties` |
| `producer.*` | Xem [bài 5](05-reliable-producer.md) |
| `consumer.*` | Xem [bài 6](06-consumer-groups.md); `enable-auto-commit: false` (mặc định khi dùng container) |
| `listener.*` | Cấu hình container: `ack-mode`, `concurrency`, `type` (`single`/`batch`), `poll-timeout`, `idle-event-interval` |
| `template.*` | `default-topic`, `observation-enabled`, `transaction-id-prefix` riêng cho template |

### 3. Gửi bằng `KafkaTemplate`

| Cách gọi | Ghi chú |
|---|---|
| `send(topic, key, value)` | Phổ biến nhất |
| `send(ProducerRecord)` | Khi cần header, partition, timestamp |
| `send(Message<?>)` | Dùng header Spring: `KafkaHeaders.TOPIC`, `KafkaHeaders.KEY` |
| `executeInTransaction(ops -> ...)` | Transaction cục bộ không cần `@Transactional` |

Mọi `send` trả về `CompletableFuture<SendResult<K, V>>`. Xử lý bằng `whenComplete` hoặc chờ bằng `get(timeout)` khi cần biết kết quả ngay ([bài 5](05-reliable-producer.md), mục 6). Để ghi log/metric cho **mọi** lần gửi, đăng ký một `ProducerListener`.

### 4. Bẫy type header của `JsonSerializer`

`JsonSerializer` của Spring mặc định thêm header **`__TypeId__`** chứa tên class Java đầy đủ (`com.bookstore.shipping.ShipmentCreated`). `JsonDeserializer` ở phía nhận mặc định **dùng header này** để chọn class. Vấn đề:
- Consumer Java ở service khác không có class cùng tên → lỗi deserialize.
- Consumer .NET không quan tâm header này, nhưng hợp đồng bị gắn vào tên class nội bộ của producer.

| Cách | Cấu hình |
|---|---|
| Producer không gửi type header | `spring.json.add.type.headers: false` |
| Consumer không dùng type header, chỉ định kiểu mặc định | `spring.json.use.type.headers: false`, `spring.json.value.default.type: com.bookstore.events.ShipmentCreated` |
| Ánh xạ tên logic ↔ class | `spring.json.type.mapping: shipmentCreated:com.bookstore.events.ShipmentCreated` ở cả hai phía |
| Tốt nhất cho topic dùng chung | Schema + registry (Protobuf/Avro, [bài 9](09-schema-event-design.md)); `event-type` header do bạn định nghĩa |

Bookstore: topic dùng chung giữa nhiều team → Protobuf; topic nội bộ một team dùng JSON → tắt type header, chỉ định kiểu tường minh.

### 5. Chữ ký phương thức listener

| Tham số | Ý nghĩa |
|---|---|
| `OrderEvent evt` (payload đã chuyển đổi) | Kiểu do deserializer / message converter tạo |
| `ConsumerRecord<K, V> record` | Toàn bộ bản ghi: key, partition, offset, headers, timestamp |
| `@Header(KafkaHeaders.RECEIVED_KEY) String key` | Key |
| `@Header(KafkaHeaders.RECEIVED_PARTITION) int partition`, `@Header(KafkaHeaders.OFFSET) long offset` | Vị trí |
| `@Header("event-id") String eventId` | Header tự định nghĩa (dạng byte được chuyển thành String nếu có thể) |
| `@Payload(required = false)` | Cho phép value null (tombstone, [bài 4](04-storage-retention-compaction.md)) |
| `Acknowledgment ack` | Ack thủ công (`MANUAL`, `MANUAL_IMMEDIATE`) |
| `List<OrderEvent>` / `List<ConsumerRecord<K, V>>` / `ConsumerRecords<K, V>` | Batch listener |
| `Consumer<?, ?> consumer` | Truy cập consumer (chỉ đọc thông tin, `pause`/`resume`; **không** commit thủ công) |

Thuộc tính `@KafkaListener` hay dùng: `id` (để điều khiển qua registry), `topics` / `topicPattern`, `groupId`, `concurrency`, `containerFactory`, `batch`, `properties` (ghi đè cấu hình consumer cho riêng listener), `autoStartup`.

**`@KafkaHandler`**: đặt `@KafkaListener` ở **lớp**, mỗi phương thức `@KafkaHandler` nhận một kiểu payload; Spring chọn phương thức theo kiểu sau khi deserialize. Hợp với topic chứa nhiều loại event khi dùng JSON có ánh xạ kiểu; với Protobuf `oneof` ([bài 9](09-schema-event-design.md)) thì `switch` trên `getPayloadCase()` rõ ràng hơn.

### 6. AckMode

| AckMode | Commit khi nào | Dùng khi |
|---|---|---|
| `BATCH` (mặc định) | Sau khi listener xử lý xong **toàn bộ** lô của một lần poll | Thông lượng cao; chấp nhận xử lý lại cả lô khi crash |
| `RECORD` | Sau **mỗi** bản ghi | Xử lý chậm, mỗi bản ghi có tác dụng phụ đắt (email, API) |
| `TIME` / `COUNT` / `COUNT_TIME` | Định kỳ theo thời gian và/hoặc số bản ghi | Cân bằng giữa hai loại trên |
| `MANUAL` | Bạn gọi `ack.acknowledge()`; commit được gom lại như `BATCH` | Cần quyết định commit trong code |
| `MANUAL_IMMEDIATE` | Commit ngay khi gọi `ack.acknowledge()` | Như trên, commit tức thì |

Với mọi AckMode, container chỉ commit những bản ghi listener đã trả về **không lỗi** (hoặc đã được error handler xử lý xong, ví dụ đã gửi sang DLT). `Acknowledgment.nack(Duration)` yêu cầu container tạm dừng rồi giao lại bản ghi hiện tại và các bản ghi sau nó.

### 7. Batch listener

```java
@KafkaListener(topics = "analytics.page-views", groupId = "analytics-ingest", batch = "true")
public void onBatch(List<ConsumerRecord<String, String>> records) {
    for (int i = 0; i < records.size(); i++) {
        try {
            buffer.add(parse(records.get(i)));
        } catch (Exception e) {
            // Báo cho DefaultErrorHandler biết bản ghi THỨ i lỗi:
            // các bản ghi trước i được commit, retry/DLT bắt đầu từ i
            throw new BatchListenerFailedException("parse failed", e, i);
        }
    }
    clickhouse.insertBatch(buffer.drain());    // một lần ghi cho cả lô
}
```

Batch listener phù hợp khi đích ghi theo lô (ClickHouse, Elasticsearch bulk, `COPY` vào PostgreSQL). Nếu listener ném exception thường (không phải `BatchListenerFailedException`), error handler không biết bản ghi nào lỗi và sẽ retry **cả lô**.

### 8. Điều khiển listener lúc chạy

```java
@Service
@RequiredArgsConstructor
public class CarrierOutageSwitch {
    private final KafkaListenerEndpointRegistry registry;

    public void pauseShipping()  { registry.getListenerContainer("shipping").pause(); }   // ngừng fetch, vẫn ở trong group
    public void resumeShipping() { registry.getListenerContainer("shipping").resume(); }
}
```

`pause()` không gây rebalance (consumer vẫn poll để giữ chỗ). Dùng cho circuit breaker ([bài 7](07-error-handling-retry-dlt.md), mục 1), hoặc endpoint quản trị khi hãng vận chuyển báo bảo trì. `stop()`/`start()` thì rời và vào lại group.

### 9. Observability

- `spring.kafka.template.observation-enabled` và `spring.kafka.listener.observation-enabled`: Micrometer Observation tạo **span** cho mỗi lần gửi và mỗi lần xử lý; trace context được truyền qua header `traceparent`, nên trace nối liền giữa producer và consumer, kể cả với service .NET dùng OpenTelemetry ([bài 11](11-dotnet-confluent-kafka.md)).
- Spring Boot Actuator tự đăng ký metric của client Kafka (`kafka.consumer.*`, `kafka.producer.*`) qua `MicrometerConsumerListener`/`MicrometerProducerListener`: `records-lag-max`, `records-consumed-rate`, `record-error-rate`...
- Lag theo group nên đo **từ bên ngoài** (Kafka exporter, [bài 16](16-operations-security.md)): consumer chết thì không còn tự báo metric.

### 10. Virtual threads

Với `spring.threads.virtual.enabled=true` (Spring Boot 3.2+, Java 21), Spring Boot cấu hình thread của listener container bằng virtual thread. Lợi ích chính: listener làm I/O chặn (gọi HTTP, JDBC) không giữ platform thread. **Không** làm tăng song song: mỗi container con vẫn xử lý tuần tự; số consumer vẫn do `concurrency` và số partition quyết định. Xem thêm [Java Core bài 12: Virtual Thread](../01-java-core/12-virtual-thread.md).

### 11. Khi nào dùng lớp trừu tượng cao hơn?

| Lựa chọn | Ghi chú |
|---|---|
| **Spring Kafka** (bài này) | Kiểm soát đầy đủ, gần với khái niệm Kafka; lựa chọn mặc định |
| Spring Cloud Stream (Kafka binder) | Lập trình hàm (`Function`, `Consumer`), đổi broker bằng cấu hình; thêm một lớp khái niệm (binding, binder), khó tinh chỉnh hơn |
| Kafka Streams (`@EnableKafkaStreams`) | Xử lý luồng có trạng thái ([bài 14](14-kafka-streams.md)) |
| Spring Modulith event externalization | Phát domain event ra Kafka với bảng publication (gần outbox) ([bài 12](12-outbox-cdc-connect.md)) |

> ☕ **So với .NET:** Spring Kafka tương đương "Confluent.Kafka + `BackgroundService` + Polly + phần tự viết cho retry/DLT" ở [bài 11](11-dotnet-confluent-kafka.md). Phía .NET không có thư viện chính thức đầy đủ cỡ Spring Kafka; các lựa chọn là tự xây, KafkaFlow, hoặc MassTransit Rider.

---

## 💻 Code

### Cấu hình chung: error handler, DLT, ProducerListener

```java
@Configuration
public class KafkaCommonConfig {

    @Bean
    DefaultErrorHandler kafkaErrorHandler(KafkaTemplate<Object, Object> template,
                                          @Value("${spring.kafka.consumer.group-id}") String group) {
        var recoverer = new DeadLetterPublishingRecoverer(template,
                (record, ex) -> new TopicPartition(record.topic() + "." + group + ".dlt", record.partition()));
        var backOff = new ExponentialBackOffWithMaxRetries(2);
        backOff.setInitialInterval(300);
        backOff.setMultiplier(2.0);

        var handler = new DefaultErrorHandler(recoverer, backOff);
        handler.addNotRetryableExceptions(ValidationException.class, DeserializationException.class);
        return handler;   // Spring Boot tự gắn CommonErrorHandler bean này vào container factory mặc định
    }

    @Bean
    ProducerListener<Object, Object> loggingProducerListener(MeterRegistry meters) {
        return new ProducerListener<>() {
            @Override
            public void onError(ProducerRecord<Object, Object> record, RecordMetadata md, Exception ex) {
                meters.counter("bookstore.kafka.publish.failed", "topic", record.topic()).increment();
                LoggerFactory.getLogger("kafka.publish").error("publish failed topic={} key={}", record.topic(), record.key(), ex);
            }
        };
    }

    @Bean
    NewTopic shippingDlt() {
        return TopicBuilder.name("sales.order-events.v2.shipping-service.dlt").partitions(24).replicas(3)
                .config(TopicConfig.RETENTION_MS_CONFIG, String.valueOf(Duration.ofDays(30).toMillis()))
                .build();
    }
}
```

> Spring Boot gắn `ProducerListener` bean vào `KafkaTemplate` tự cấu hình, và gắn `CommonErrorHandler` bean vào `ConcurrentKafkaListenerContainerFactory` mặc định. Nếu bạn tự khai báo factory, phải tự gắn hai thứ này.

### ShippingService: listener theo bản ghi

```java
@Component
@RequiredArgsConstructor
public class OrderPaidListener {
    private final ShipmentService shipments;

    @KafkaListener(id = "shipping", topics = "sales.order-events.v2", groupId = "shipping-service", concurrency = "4")
    public void on(OrderEvent evt,
                   @Header(KafkaHeaders.RECEIVED_PARTITION) int partition,
                   @Header(KafkaHeaders.OFFSET) long offset,
                   @Header("event-id") String eventId) {
        if (evt.getPayloadCase() != OrderEvent.PayloadCase.PAID) return;   // chỉ quan tâm order.paid
        shipments.createFor(evt.getOrderId(), eventId);                     // idempotent theo eventId (bài 6)
    }
}
```

`concurrency = "4"` × 6 pod = 24 consumer cho 24 partition: không thừa, không thiếu.

### PaymentResultsListener: ack thủ công

```java
@KafkaListener(topics = "payment.payment-events", groupId = "order-service",
               containerFactory = "manualAckFactory",                       // AckMode.MANUAL_IMMEDIATE (bên dưới)
               properties = "max.poll.records=20")                          // ghi đè riêng listener này
public void on(ConsumerRecord<String, byte[]> record, Acknowledgment ack) {
    var result = PaymentEvent.parseFrom(record.value());
    if (orders.isLocked(result.getOrderId())) {
        ack.nack(Duration.ofSeconds(2));   // đơn đang bị khóa bởi thao tác khác: thử lại bản ghi này sau 2 s
        return;
    }
    orders.apply(result);
    ack.acknowledge();
}
```

Container factory cho listener này đặt `AckMode.MANUAL_IMMEDIATE`:

```java
@Bean
ConcurrentKafkaListenerContainerFactory<Object, Object> manualAckFactory(
        ConcurrentKafkaListenerContainerFactoryConfigurer configurer, ConsumerFactory<Object, Object> cf) {
    var factory = new ConcurrentKafkaListenerContainerFactory<Object, Object>();
    configurer.configure(factory, cf);          // nhận mọi cấu hình Boot: error handler, observation...
    factory.getContainerProperties().setAckMode(ContainerProperties.AckMode.MANUAL_IMMEDIATE);
    return factory;
}
```

Dùng `ConcurrentKafkaListenerContainerFactoryConfigurer` để factory tự tạo vẫn kế thừa cấu hình Spring Boot, thay vì cấu hình lại từ đầu.

### JSON cho topic nội bộ (tắt type header)

```yaml
spring:
  kafka:
    producer:
      value-serializer: org.springframework.kafka.support.serializer.JsonSerializer
      properties:
        spring.json.add.type.headers: false
    consumer:
      value-deserializer: org.springframework.kafka.support.serializer.ErrorHandlingDeserializer
      properties:
        spring.deserializer.value.delegate.class: org.springframework.kafka.support.serializer.JsonDeserializer
        spring.json.use.type.headers: false
        spring.json.value.default.type: com.bookstore.shipping.internal.ShipmentStatusChanged
        spring.json.trusted.packages: com.bookstore.shipping.internal
```

### Gửi với header và chờ kết quả có giới hạn

```java
public void publishShipmentCreated(ShipmentCreated evt) {
    var record = new ProducerRecord<String, String>("shipping.shipment-events", evt.orderId(), json.write(evt));
    record.headers()
          .add("event-id", evt.eventId().getBytes(StandardCharsets.UTF_8))
          .add("event-type", "bookstore.shipping.shipment.created.v1".getBytes(StandardCharsets.UTF_8));
    try {
        kafka.send(record).get(10, TimeUnit.SECONDS);       // request cần biết chắc trước khi trả lời
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
        throw new PublishFailedException(evt.eventId(), e);
    } catch (ExecutionException | TimeoutException e) {
        throw new PublishFailedException(evt.eventId(), e);
    }
}
```

Trong bookstore, sự kiện nghiệp vụ đi qua outbox ([bài 12](12-outbox-cdc-connect.md)); đoạn trên dùng cho sự kiện không gắn với transaction DB.

### Xem trước: test với `@EmbeddedKafka`

```java
@SpringBootTest
@EmbeddedKafka(partitions = 3, topics = {"sales.order-events.v2"})
class OrderPaidListenerTest {
    @Autowired KafkaTemplate<String, OrderEvent> kafka;
    @MockitoBean ShipmentService shipments;

    @Test
    void createsShipmentForPaidOrder() {
        kafka.send("sales.order-events.v2", "order-1", paidEvent("order-1"));
        verify(shipments, timeout(5_000)).createFor(eq("order-1"), anyString());
    }
}
```

`@EmbeddedKafka` chạy broker trong JVM của test; Testcontainers với broker thật và Schema Registry ở [bài 13](13-testing.md). (`@MockitoBean` thay cho `@MockBean` từ Spring Boot 3.4.)

---

## 🛒 Áp dụng vào bookstore

Bốn team gom cấu hình vào một **starter nội bộ** `bookstore-kafka-spring-boot-starter`:

| Thành phần | Nội dung |
|---|---|
| `application-kafka.yml` mặc định | Producer an toàn (bài 5), consumer `read_committed`, `group.protocol: consumer`, `ack-mode: record`, observation bật |
| `DefaultErrorHandler` | Blocking retry ngắn + DLT theo group `<topic>.<group>.dlt`; danh sách exception không retry dùng chung |
| `ProducerListener` | Metric `bookstore.kafka.publish.failed` |
| Header | `EventHeaders` (`event-id`, `event-type`, `traceparent`) và helper đọc/ghi |
| Serde | Protobuf + Schema Registry, `auto.register.schemas: false` |
| Kiểm tra lúc khởi động | Cảnh báo nếu `concurrency × replicas` (lấy từ biến môi trường) > số partition của topic |

Sửa từng vấn đề ở phần Bối cảnh:
- Shipping: `concurrency` 50 → 4 (× 6 pod = 24).
- Analytics: bỏ `JsonSerializer` có type header, chuyển sang Protobuf.
- Payment: bỏ `commitSync` thủ công, dùng `Acknowledgment` với `MANUAL_IMMEDIATE`.
- Notification: nhận `DefaultErrorHandler` + DLT từ starter.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| `concurrency × instance` > số partition | Thread/consumer ngồi không | Tính theo số partition |
| `JsonSerializer` với type header trên topic dùng chung | Consumer khác ngôn ngữ / khác service lỗi | Tắt type header, hoặc Protobuf/Avro |
| Gọi `commitSync` trên consumer trong listener | Xung đột với container, commit sai | Dùng `AckMode` + `Acknowledgment` |
| Không cấu hình error handler | Bỏ qua bản ghi sau 10 lần thử | `DefaultErrorHandler` + `DeadLetterPublishingRecoverer` |
| Tự khai báo container factory mà quên gắn error handler/observation | Mất các cấu hình Boot | `ConcurrentKafkaListenerContainerFactoryConfigurer` |
| Batch listener ném exception thường | Retry cả lô | `BatchListenerFailedException` với chỉ số |
| `ack-mode: batch` cho listener có tác dụng phụ đắt | Crash → làm lại cả lô (nhiều email) | `record` hoặc idempotency chặt |
| Dùng `stop()` thay vì `pause()` khi tạm ngừng | Rebalance không cần thiết | `pause()`/`resume()` |
| `send()` không xử lý kết quả | Mất sự kiện âm thầm | `whenComplete`/`get(timeout)` + `ProducerListener` |
| Kỳ vọng virtual threads tăng song song | Không nhanh hơn | Song song do partition và `concurrency` |

---

## 💼 Câu hỏi phỏng vấn

**1. Mô tả kiến trúc listener container của Spring Kafka.**
<details><summary>Đáp án</summary>

Mỗi `@KafkaListener` được đăng ký trong `KafkaListenerEndpointRegistry` và tạo một `ConcurrentMessageListenerContainer` từ container factory. Container này chứa N `KafkaMessageListenerContainer` (N = concurrency), mỗi cái có một `KafkaConsumer` và một thread: poll, gọi listener tuần tự, commit offset theo AckMode, và chuyển lỗi cho `CommonErrorHandler`.
</details>

**2. Các AckMode khác nhau thế nào? Chọn cái nào?**
<details><summary>Đáp án</summary>

`BATCH` (mặc định) commit sau khi xử lý hết lô của một lần poll; `RECORD` commit sau mỗi bản ghi; `TIME`/`COUNT`/`COUNT_TIME` commit định kỳ; `MANUAL` và `MANUAL_IMMEDIATE` commit khi code gọi `acknowledge()` (gom lại hoặc ngay lập tức). Chọn `RECORD` khi mỗi bản ghi có tác dụng phụ đắt và xử lý chậm; `BATCH` khi thông lượng quan trọng và consumer idempotent; `MANUAL` khi cần quyết định commit trong code.
</details>

**3. Vì sao `JsonSerializer` của Spring có thể gây lỗi khi giao tiếp với service khác?**
<details><summary>Đáp án</summary>

Mặc định nó thêm header `__TypeId__` chứa tên class Java, và `JsonDeserializer` phía nhận dùng header này để chọn class. Service khác không có class cùng tên sẽ lỗi, và hợp đồng bị gắn vào tên class nội bộ. Cách sửa: tắt `spring.json.add.type.headers`, phía nhận tắt `use.type.headers` và chỉ định kiểu mặc định, hoặc dùng type mapping; tốt hơn cả là dùng schema (Protobuf/Avro) với registry.
</details>

**4. `concurrency` trong `@KafkaListener` nghĩa là gì? Đặt bao nhiêu?**
<details><summary>Đáp án</summary>

Số consumer (mỗi consumer một thread) mà container tạo trong một instance ứng dụng. Tổng consumer của group là concurrency nhân số instance; không nên vượt số partition vì phần dư không được giao partition. Đặt sao cho tổng xấp xỉ số partition, hoặc ít hơn nếu mỗi consumer đủ nhanh.
</details>

**5. Xử lý lỗi trong batch listener thế nào?**
<details><summary>Đáp án</summary>

Ném `BatchListenerFailedException` kèm chỉ số (hoặc bản ghi) lỗi. `DefaultErrorHandler` commit các bản ghi trước đó, rồi retry/recover từ bản ghi lỗi. Nếu ném exception thường, handler không biết bản ghi nào lỗi nên retry cả lô, dễ gây trùng tác dụng phụ.
</details>

**6. Làm sao tạm ngừng tiêu thụ một topic khi phụ thuộc bên ngoài bị sập?**
<details><summary>Đáp án</summary>

Lấy container qua `KafkaListenerEndpointRegistry.getListenerContainer(id)` và gọi `pause()`: consumer ngừng fetch nhưng vẫn poll nên giữ chỗ trong group, không gây rebalance. Khi phụ thuộc hồi phục thì `resume()`. Có thể tự động hóa bằng circuit breaker hoặc endpoint quản trị.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Viết service Spring Boot có producer và listener cho `sales.order-events.v2` theo cấu hình ở mục 2; bật observation và xem trace trong Zipkin/Jaeger.
2. Gửi bản ghi bằng `JsonSerializer` mặc định và đọc bằng consumer Java ở package khác; quan sát lỗi, rồi sửa bằng ba cách ở mục 4.

**Trung bình**
3. Viết batch listener ghi vào PostgreSQL bằng một câu `INSERT ... VALUES (...), (...)` mỗi lô; ném `BatchListenerFailedException` cho bản ghi lỗi và kiểm tra commit đúng.
4. Thêm endpoint `/admin/kafka/{listenerId}/pause|resume`; kiểm tra không có rebalance khi pause (log của consumer, `kafka-consumer-groups --describe`).

**Nâng cao**
5. Viết `bookstore-kafka-spring-boot-starter` với auto-configuration: error handler + DLT theo group, `ProducerListener`, helper header, kiểm tra `concurrency` khi khởi động; dùng nó trong hai service.
6. So sánh `ack-mode: record` và `batch` khi kill pod giữa chừng với 10.000 bản ghi: đếm số bản ghi được xử lý lại; đo thông lượng hai chế độ.

---

## 🔗 Tài liệu tham khảo

- [Spring for Apache Kafka Reference](https://docs.spring.io/spring-kafka/reference/) · [Receiving messages](https://docs.spring.io/spring-kafka/reference/kafka/receiving-messages.html) · [Sending messages](https://docs.spring.io/spring-kafka/reference/kafka/sending-messages.html)
- [Spring Kafka: Serialization, Deserialization, and Message Conversion](https://docs.spring.io/spring-kafka/reference/kafka/serdes.html)
- [Spring Kafka: Micrometer observation](https://docs.spring.io/spring-kafka/reference/kafka/micrometer.html)
- [Spring Boot: Apache Kafka support](https://docs.spring.io/spring-boot/reference/messaging/kafka.html) · [Application properties (spring.kafka.*)](https://docs.spring.io/spring-boot/appendix/application-properties/index.html#appendix.application-properties.integration)
- Liên quan trong repo: [Spring bài 10: Async & Messaging](../02-spring-boot/10-async-messaging.md) · [RabbitMQ bài 10: Spring AMQP](../09-rabbitmq/10-spring-amqp.md) · [Java Core bài 12: Virtual Thread](../01-java-core/12-virtual-thread.md)
