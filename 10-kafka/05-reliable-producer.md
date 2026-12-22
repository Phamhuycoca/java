# Bài 5: Producer tin cậy ⭐

> Chuyên đề: Kafka · [← Bài trước](04-storage-retention-compaction.md) · [Roadmap](ROADMAP.md) · [Bài sau →](06-consumer-groups.md)

> **Bối cảnh:** OrderService gửi sự kiện bằng `producer.Produce(topic, message)` của Confluent.Kafka rồi trả `201 Created` ngay, không đăng ký delivery handler: "Kafka nhanh và bền mà". Một lần nâng cấp broker, leader của vài partition đổi chỗ; producer retry tới hết `message.timeout.ms` rồi bỏ cuộc. Không ai biết, vì lỗi chỉ được báo trong delivery report mà code không đọc. 1.800 sự kiện `order.placed` biến mất, kho không được giữ, khách nhận email "đơn bị hủy". Team sửa bằng cách đổi sang `await ProduceAsync` cho từng sự kiện, thì job đồng bộ dữ liệu cũ chỉ đạt 3.000 bản ghi/giây thay vì vài trăm nghìn. Bài này giải thích bên trong producer, cấu hình để **không mất**, **không trùng do retry**, **giữ thứ tự**, và vẫn đạt **thông lượng cao**.

## 🎯 Mục tiêu

- Hiểu kiến trúc producer: serializer, partitioner, accumulator (batch), sender thread.
- Liệt kê các điểm có thể **mất** bản ghi ở phía producer và cấu hình chặn từng điểm.
- Hiểu `acks`, retries, **`delivery.timeout.ms`**, lỗi có thể retry và không thể retry.
- Hiểu **idempotent producer**: chống trùng và giữ thứ tự khi retry; và giới hạn của nó.
- Tối ưu thông lượng bằng **batching và nén** (`linger.ms`, `batch.size`, `compression.type`).
- Gửi đồng bộ và bất đồng bộ đúng cách trong C# và Java; xử lý lỗi gửi; tắt producer không mất dữ liệu.

## 🧰 Chuẩn bị

- Cluster ba node ở [bài 2](02-setup-tools.md); `acks` và `min.insync.replicas` ở [bài 3](03-topics-partitions-replication.md).

---

## 📚 Lý thuyết

### 1. Bên trong producer

```
 ứng dụng gọi send / Produce
        │
        ▼
 ┌──────────────────────────────────────────────── producer (một instance, thread-safe) ───┐
 │ serializer (key, value) → partitioner → RecordAccumulator                              │
 │                                          ├─ P0: [batch đang gom...]                     │
 │                                          ├─ P1: [batch đầy] [batch đang gom]            │
 │                                          └─ P2: [batch đang gom...]                     │
 │                                                  │ đủ batch.size hoặc hết linger.ms     │
 │                              sender thread (nền) ▼                                      │
 │                      gom các batch cùng broker → ProduceRequest → chờ phản hồi          │
 │                      lỗi có thể retry → đưa batch lại hàng đợi, thử lại                 │
 └────────────────────────────────────────────────────────────────────────────────────────┘
        │ kết quả (offset hoặc lỗi) → callback / delivery report / Task / Future
```

Hệ quả quan trọng:
- `send` / `Produce` **trả về ngay** sau khi bản ghi vào accumulator, **chưa** tới broker. Kết quả thật chỉ có trong callback/Task.
- Bộ đệm có giới hạn (`buffer.memory` mặc định 32 MB ở Java; `queue.buffering.max.messages`/`kbytes` ở librdkafka). Đầy thì `send` **bị chặn** tối đa `max.block.ms` (Java) hoặc ném lỗi `Local_QueueFull` (C#).
- Producer **thread-safe** và tốn kém khi tạo: dùng **một instance** cho cả ứng dụng.

### 2. Các điểm có thể mất bản ghi

| Điểm mất | Nguyên nhân | Cách chặn |
|---|---|---|
| Ứng dụng chết khi bản ghi còn trong bộ đệm | Chưa gửi đi | `Flush`/`close` khi tắt; dữ liệu quan trọng thì dùng outbox ([bài 12](12-outbox-cdc-connect.md)) |
| Lỗi gửi không ai đọc | Bỏ qua callback / delivery report | **Luôn** xử lý kết quả gửi |
| Hết thời gian retry | Broker/ISR không sẵn sàng quá `delivery.timeout.ms` | Theo dõi lỗi, có nơi giữ lại để gửi sau (outbox) |
| Leader nhận rồi chết trước khi follower sao chép | `acks=1` | `acks=all` |
| ISR co còn mình leader | `min.insync.replicas=1` | `min.insync.replicas=2` |
| Lỗi serialize / bản ghi quá lớn | Không retry được | Validate trước khi gửi; claim check cho payload lớn |

### 3. `acks`, retries, timeout

| Cấu hình | Java (mặc định) | librdkafka / C# (mặc định) | Khuyến nghị |
|---|---|---|---|
| `acks` | `all` (từ Kafka 3.0) | `all` (`-1`) | `all` |
| `enable.idempotence` | `true` (từ Kafka 3.0) | **`false`** | `true` (đặt tường minh ở C#) |
| `retries` | rất lớn (`Integer.MAX_VALUE`) | rất lớn | Để mặc định; giới hạn bằng `delivery.timeout.ms` |
| `delivery.timeout.ms` | 120.000 (2 phút) | `message.timeout.ms` = 300.000 (5 phút) | Tổng thời gian tối đa cho một bản ghi, gồm cả chờ trong bộ đệm và mọi lần retry |
| `request.timeout.ms` | 30.000 | `request.timeout.ms` = 30.000 | Thời gian chờ phản hồi cho **một** request |
| `retry.backoff.ms` | 100 (tăng dần tới `retry.backoff.max.ms`) | 100 | Mặc định |
| `max.in.flight.requests.per.connection` | 5 | 1.000.000 (tự giới hạn 5 khi bật idempotence) | ≤ 5 khi bật idempotence |

**Nghĩ theo `delivery.timeout.ms`, không theo số lần retry:** "bản ghi này được phép mất tối đa 2 phút để tới broker; quá thời gian đó thì báo lỗi cho tôi". Chọn giá trị đủ dài để vượt qua một lần bầu lại leader hoặc rolling restart (vài chục giây), nhưng không quá dài so với SLA của request.

**Lỗi có thể retry và không thể retry:**

| Có thể retry (producer tự thử lại) | Không thể retry (báo lỗi ngay) |
|---|---|
| `NOT_LEADER_OR_FOLLOWER`, `LEADER_NOT_AVAILABLE` (đang đổi leader) | `RecordTooLarge` / `MSG_SIZE_TOO_LARGE` |
| `NOT_ENOUGH_REPLICAS` (ISR < min ISR) | Lỗi serialize |
| Timeout request, lỗi mạng tạm thời | `TopicAuthorizationFailed`, xác thực thất bại |
| | `UNKNOWN_TOPIC_OR_PARTITION` kéo dài (topic không tồn tại, auto-create tắt) |
| | Lỗi **fatal** của idempotent/transactional producer (ví dụ bị fence): phải tạo producer mới |

### 4. Idempotent producer

Không có idempotence, retry có thể gây **trùng** và **đảo thứ tự**:

```
Trùng:      gửi batch B1 → broker ghi xong → phản hồi bị mất trên mạng → producer retry B1 → B1 bị ghi HAI lần
Đảo thứ tự: B1 lỗi tạm thời, B2 (gửi song song) thành công → B1 retry thành công sau → thứ tự B2, B1
```

Với `enable.idempotence=true`:
- Broker cấp cho producer một **producer id (PID)** và epoch; mỗi batch mang **sequence number** theo từng partition.
- Broker nhận batch có sequence đã thấy → bỏ qua (trả thành công), **không ghi trùng**.
- Sequence nhảy cóc → từ chối, giúp giữ đúng thứ tự dù có tới 5 request đang bay.

Điều kiện: `acks=all`, `retries > 0`, `max.in.flight.requests.per.connection ≤ 5`. Chi phí gần như không đáng kể, nên **luôn bật**.

**Giới hạn quan trọng:** idempotence chỉ chống trùng do **retry nội bộ của một phiên producer**. Nó **không** chống trùng khi:
- Ứng dụng tự gửi lại (ví dụ request HTTP bị retry, hoặc code `catch` rồi `send` lại): producer coi đó là bản ghi mới.
- Producer restart: PID mới, sequence mới.
- Outbox relay gửi lại sau khi crash ([bài 12](12-outbox-cdc-connect.md)).

Vì thế, mọi sự kiện vẫn cần một **`event-id` ổn định** trong header, và consumer vẫn phải idempotent ([bài 6](06-consumer-groups.md)). Muốn "exactly-once" giữa nhiều partition/topic thì cần **transaction** ([bài 8](08-exactly-once-transactions.md)).

### 5. Thông lượng: batching và nén

| Cấu hình | Ý nghĩa | Đánh đổi |
|---|---|---|
| `linger.ms` | Chờ tối đa bấy nhiêu ms để gom thêm bản ghi vào batch (Java: mặc định 5 từ Kafka 4.0, trước đó 0; librdkafka: 5) | Tăng độ trễ, tăng thông lượng và tỉ lệ nén |
| `batch.size` | Kích thước tối đa một batch theo partition (Java: 16 KB; librdkafka: 1 MB) | Lớn hơn → batch to hơn khi lưu lượng cao |
| `compression.type` | `none`, `gzip`, `snappy`, `lz4`, `zstd` | `lz4`: nhanh; `zstd`: nén tốt nhất, CPU vừa phải; JSON thường nén 4–10 lần |
| `buffer.memory` (Java) | Tổng bộ đệm | Lưu lượng đột biến lớn cần bộ đệm lớn hơn |

Kết quả điển hình khi chạy `kafka-producer-perf-test` ([bài 2](02-setup-tools.md), bài tập 5): từ `linger.ms=0, none` lên `linger.ms=10–20, lz4/zstd`, thông lượng có thể tăng vài lần, đồng thời dung lượng đĩa và băng thông giữa các broker giảm mạnh. Nén được thực hiện ở producer, broker lưu nguyên batch nén, consumer giải nén: CPU nén do client gánh.

### 6. Gửi đồng bộ hay bất đồng bộ?

| Cách | C# | Java | Khi nào |
|---|---|---|---|
| Chờ từng bản ghi | `await producer.ProduceAsync(...)` tuần tự | `producer.send(r).get()` | Request đơn lẻ cần biết kết quả trước khi trả lời (ít bản ghi) |
| Gửi nhiều, chờ cả nhóm | Tạo nhiều `ProduceAsync` rồi `await Task.WhenAll` | Gom các `Future`, rồi `get()` | Batch vừa phải, cần biết tất cả thành công |
| Callback | `producer.Produce(topic, msg, deliveryHandler)` | `producer.send(r, callback)` | Thông lượng cao (đồng bộ dữ liệu, analytics) |

Gọi `ProduceAsync` tuần tự giới hạn thông lượng ở mức "1 bản ghi / một lượt mạng". Đó là nguyên nhân job chỉ đạt 3.000 bản ghi/s trong phần Bối cảnh: batching không có cơ hội hoạt động.

### 7. Xử lý khi gửi thất bại

Khi callback/Task báo lỗi (đã hết `delivery.timeout.ms` hoặc lỗi không retry được), ứng dụng phải quyết định:

| Ngữ cảnh | Hành động |
|---|---|
| Sự kiện nghiệp vụ, gửi trong request | Đừng trả "thành công" khi chưa chắc sự kiện đã gửi. Tốt nhất: **outbox** (sự kiện đã nằm trong DB cùng transaction, relay gửi lại sau) |
| Job đồng bộ / analytics | Ghi log + metric, đưa bản ghi lỗi vào bảng/tệp "cần gửi lại", hoặc dừng job để điều tra |
| Lỗi **fatal** (producer bị fence, lỗi xác thực) | Đóng và tạo lại producer; báo động |
| `RecordTooLarge`, lỗi serialize | Không retry; sửa dữ liệu hoặc dùng claim check |

**Đừng** tự viết vòng `while (!ok) send(...)` quanh producer: retry nội bộ đã có, vòng lặp thủ công chỉ thêm trùng lặp.

### 8. Tắt producer

- C#: `producer.Flush(timeout)` rồi `Dispose()`. `Dispose` **không** tự flush toàn bộ một cách đáng tin cậy theo mọi phiên bản; gọi `Flush` tường minh.
- Java: `producer.close(Duration)`: flush và chờ tối đa thời gian cho phép.
- Spring Boot và ASP.NET Core: đặt thời gian graceful shutdown đủ dài, và flush trong `StopAsync` / `@PreDestroy` (Spring Kafka tự lo khi context đóng).

> ☕ **So với RabbitMQ:** publisher confirms + `mandatory` của RabbitMQ ([RabbitMQ bài 5](../09-rabbitmq/05-reliable-publishing.md)) tương ứng với `acks=all` + delivery report của Kafka. Khác biệt: Kafka không có "unroutable" (gửi vào topic là có partition), nhưng có idempotence ở mức broker mà RabbitMQ không có.

---

## 💻 Code

### C#: cấu hình producer tin cậy

```csharp
var config = new ProducerConfig
{
    BootstrapServers = "localhost:9092,localhost:9094,localhost:9096",
    ClientId = "order-service",

    // Độ bền và chống trùng
    Acks = Acks.All,
    EnableIdempotence = true,                // librdkafka mặc định false: đặt tường minh
    MessageTimeoutMs = 120_000,              // = delivery.timeout.ms của Java: tối đa 2 phút cho một bản ghi

    // Thông lượng
    LingerMs = 10,
    CompressionType = CompressionType.Zstd,

    // Thứ tự giống Java khi băm key (bài 1, 3)
    Partitioner = Partitioner.Murmur2Random,
};

var producer = new ProducerBuilder<string, string>(config)
    .SetErrorHandler((_, e) =>
    {
        // Lỗi cấp client (mất kết nối, xác thực...). Đa số tự phục hồi; IsFatal thì phải tạo producer mới
        if (e.IsFatal) logger.LogCritical("Kafka producer fatal error: {Reason}", e.Reason);
        else logger.LogWarning("Kafka producer error: {Code} {Reason}", e.Code, e.Reason);
    })
    .Build();
```

### C#: gửi một sự kiện và xử lý kết quả

```csharp
public sealed class ReliableKafkaPublisher(IProducer<string, string> producer, ILogger<ReliableKafkaPublisher> log)
{
    public async Task PublishAsync(string topic, string key, string eventType, string eventId, string json, CancellationToken ct)
    {
        var message = new Message<string, string>
        {
            Key = key,
            Value = json,
            Headers = new Headers
            {
                { "event-type", Encoding.UTF8.GetBytes(eventType) },
                { "event-id", Encoding.UTF8.GetBytes(eventId) },      // ổn định: consumer dùng để chống trùng
            },
        };

        try
        {
            var result = await producer.ProduceAsync(topic, message, ct);
            // result.Status: Persisted (chắc chắn), PossiblyPersisted (không chắc), NotPersisted
            if (result.Status != PersistenceStatus.Persisted)
                log.LogWarning("Delivery status {Status} for {EventId}", result.Status, eventId);
        }
        catch (ProduceException<string, string> ex)
        {
            // Đã hết MessageTimeoutMs hoặc lỗi không retry được
            log.LogError(ex, "Failed to publish {EventType} {EventId}: {Code}", eventType, eventId, ex.Error.Code);
            throw;   // để tầng trên quyết định (ví dụ outbox giữ lại, bài 12)
        }
    }
}
```

> Hủy `ct` chỉ ngừng **chờ** kết quả; bản ghi đã vào bộ đệm vẫn có thể được gửi. Đừng coi `OperationCanceledException` là "chắc chắn chưa gửi".

### C#: gửi số lượng lớn với delivery handler

```csharp
public async Task<(int ok, int failed)> PublishAllAsync(IEnumerable<BookSnapshot> books, CancellationToken ct)
{
    int ok = 0, failed = 0;

    foreach (var book in books)
    {
        ct.ThrowIfCancellationRequested();
        var msg = new Message<string, string> { Key = book.BookId, Value = JsonSerializer.Serialize(book) };

        while (true)
        {
            try
            {
                producer.Produce("catalog.books", msg, report =>
                {
                    // Chạy trên thread nền của producer: chỉ làm việc nhẹ
                    if (report.Error.IsError) { Interlocked.Increment(ref failed); log.LogError("{Key}: {Reason}", report.Key, report.Error.Reason); }
                    else Interlocked.Increment(ref ok);
                });
                break;
            }
            catch (ProduceException<string, string> ex) when (ex.Error.Code == ErrorCode.Local_QueueFull)
            {
                producer.Poll(TimeSpan.FromMilliseconds(100));   // bộ đệm đầy: chờ bớt rồi thử lại
            }
        }
    }

    // Chờ mọi bản ghi được gửi (hoặc báo lỗi) trước khi kết thúc
    await Task.Run(() => producer.Flush(TimeSpan.FromMinutes(2)), ct);
    return (ok, failed);
}
```

### Java: gửi với callback

```java
Properties props = new Properties();
props.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, "localhost:9092,localhost:9094,localhost:9096");
props.put(ProducerConfig.CLIENT_ID_CONFIG, "order-service");
props.put(ProducerConfig.ACKS_CONFIG, "all");
props.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, true);          // mặc định true, đặt tường minh cho rõ
props.put(ProducerConfig.DELIVERY_TIMEOUT_MS_CONFIG, 120_000);
props.put(ProducerConfig.LINGER_MS_CONFIG, 10);
props.put(ProducerConfig.COMPRESSION_TYPE_CONFIG, "zstd");
props.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class);
props.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, StringSerializer.class);

KafkaProducer<String, String> producer = new KafkaProducer<>(props);

var record = new ProducerRecord<>("sales.order-events", orderId, json);
record.headers()
      .add("event-type", "order.placed.v1".getBytes(StandardCharsets.UTF_8))
      .add("event-id", eventId.getBytes(StandardCharsets.UTF_8));

producer.send(record, (metadata, ex) -> {
    // Chạy trên I/O thread của producer: không làm việc nặng, không gọi send().get() ở đây
    if (ex == null) {
        log.debug("sent p{} @{}", metadata.partition(), metadata.offset());
    } else if (ex instanceof RetriableException) {
        // Đã retry tới hết delivery.timeout.ms mà vẫn lỗi tạm thời (ví dụ TimeoutException, NotEnoughReplicasException)
        log.error("gave up after retries: {}", eventId, ex);
    } else {
        // RecordTooLargeException, SerializationException, AuthorizationException...
        log.error("non-retriable failure: {}", eventId, ex);
    }
});
```

Lỗi fatal (`ProducerFencedException`, `OutOfOrderSequenceException`, `AuthenticationException`) làm producer không dùng được nữa: đóng và tạo producer mới.

### Java: Spring Kafka

```yaml
spring:
  kafka:
    producer:
      acks: all
      compression-type: zstd
      properties:
        enable.idempotence: true
        delivery.timeout.ms: 120000
        linger.ms: 10
```

```java
@Service
@RequiredArgsConstructor
public class OrderEventPublisher {
    private final KafkaTemplate<String, String> kafka;

    public CompletableFuture<SendResult<String, String>> publish(String orderId, String eventType, String eventId, String json) {
        var record = new ProducerRecord<>("sales.order-events", orderId, json);
        record.headers().add("event-type", eventType.getBytes(StandardCharsets.UTF_8));
        record.headers().add("event-id", eventId.getBytes(StandardCharsets.UTF_8));

        return kafka.send(record).whenComplete((result, ex) -> {
            if (ex != null) log.error("publish failed {}", eventId, ex);
            else log.debug("published p{} @{}", result.getRecordMetadata().partition(), result.getRecordMetadata().offset());
        });
    }
}
```

Gọi `publish(...).join()` (hoặc `.get(timeout)`) nếu request cần biết chắc trước khi trả lời; còn lại thì để bất đồng bộ. Spring Kafka cũng cho đăng ký `ProducerListener` để ghi log/metric chung cho mọi lần gửi ([bài 10](10-spring-kafka.md)).

---

## 🛒 Áp dụng vào bookstore

**Cấu hình producer chuẩn** (ghi vào thư viện dùng chung của hai nhánh):

| Nhóm topic | `acks` | Idempotence | `delivery.timeout.ms` | `linger.ms` | Nén | Cách gửi |
|---|---|---|---|---|---|---|
| Sự kiện nghiệp vụ (`sales.*`, `payment.*`) | all | bật | 120 s | 5–10 | zstd | Qua outbox relay ([bài 12](12-outbox-cdc-connect.md)); relay dùng callback + chờ cả nhóm |
| Trạng thái (`catalog.books`) | all | bật | 120 s | 20 | zstd | Callback, `Flush` cuối job |
| Analytics (`analytics.page-views`) | all | bật | 30 s | 50 | lz4 | Callback; lỗi chỉ đếm metric, không chặn request |

Kết quả sau khi sửa:
- **Sự cố mất 1.800 sự kiện:** OrderService ghi sự kiện vào outbox cùng transaction với đơn hàng; relay đọc kết quả gửi, chỉ đánh dấu "đã gửi" khi `Persisted`. Đợt nâng cấp broker sau đó: relay chậm 40 giây, không mất bản ghi nào.
- **Job đồng bộ catalog:** chuyển từ `await ProduceAsync` tuần tự sang `Produce` + delivery handler, `linger.ms=20`, `zstd`: từ 3.000 lên khoảng 150.000 bản ghi/s trên môi trường test (con số phụ thuộc phần cứng; hãy đo trên hệ thống của bạn).

**Metric producer cần theo dõi** (Micrometer cho Java, `statistics.interval.ms` + OpenTelemetry cho C#, [bài 16](16-operations-security.md)): `record-error-rate`, `record-retry-rate`, `request-latency-avg`, `buffer-available-bytes`, `batch-size-avg`, `compression-rate-avg`.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| `Produce`/`send` không xử lý kết quả | Mất bản ghi mà không ai biết | Luôn đọc delivery report / callback / Task |
| C# không bật `EnableIdempotence` | Retry gây trùng, đảo thứ tự | `EnableIdempotence = true` tường minh |
| `acks=1` cho sự kiện nghiệp vụ | Mất khi leader chết | `acks=all` + `min.insync.replicas=2` |
| `await ProduceAsync` tuần tự cho khối lượng lớn | Thông lượng thấp | `Produce` + handler, hoặc `Task.WhenAll` theo nhóm |
| Tự viết vòng retry quanh `send` | Trùng lặp, đảo thứ tự | Dựa vào retry nội bộ + `delivery.timeout.ms`; lỗi cuối cùng thì đưa vào outbox |
| Tạo producer mỗi request | Chậm, tốn kết nối | Một producer singleton |
| Không `Flush`/`close` khi tắt | Mất bản ghi trong bộ đệm | Flush trong shutdown hook / `StopAsync` |
| Làm việc nặng hoặc gọi `send().get()` trong callback | Chặn I/O thread, producer đứng | Callback chỉ ghi log/metric, chuyển việc nặng sang thread khác |
| Nghĩ idempotence = exactly-once đầu-cuối | Trùng khi ứng dụng gửi lại hoặc restart | `event-id` + consumer idempotent; transaction khi cần ([bài 8](08-exactly-once-transactions.md)) |

---

## 💼 Câu hỏi phỏng vấn

**1. Làm sao cấu hình producer để không mất dữ liệu?**
<details><summary>Đáp án</summary>

`acks=all` kết hợp topic RF=3 và `min.insync.replicas=2`; bật idempotence; để retry mặc định và đặt `delivery.timeout.ms` phù hợp; luôn xử lý kết quả gửi (callback/delivery report) và có phương án khi thất bại (outbox); flush/close khi tắt ứng dụng; validate kích thước và serialize trước khi gửi.
</details>

**2. Idempotent producer hoạt động thế nào? Nó không đảm bảo điều gì?**
<details><summary>Đáp án</summary>

Broker cấp producer id và epoch; mỗi batch có sequence number theo partition. Broker bỏ qua batch có sequence đã ghi, nên retry không tạo bản trùng, và từ chối sequence nhảy cóc để giữ thứ tự với tối đa 5 request đang bay. Nó không chống trùng khi ứng dụng tự gửi lại bản ghi, khi producer restart (PID mới), và không bao trùm nhiều partition hay việc đọc–xử lý–ghi; những trường hợp đó cần event-id + consumer idempotent hoặc transaction.
</details>

**3. `delivery.timeout.ms`, `request.timeout.ms` và `retries` liên quan thế nào?**
<details><summary>Đáp án</summary>

`request.timeout.ms` là thời gian chờ phản hồi cho một request tới broker. `retries` là số lần thử lại tối đa (mặc định rất lớn). `delivery.timeout.ms` là giới hạn tổng thời gian cho một bản ghi, tính từ lúc `send` trả về, gồm thời gian chờ trong bộ đệm, linger và mọi lần retry. Thực tế nên điều khiển bằng `delivery.timeout.ms`; nó phải ≥ `linger.ms` + `request.timeout.ms`.
</details>

**4. `linger.ms` và `batch.size` ảnh hưởng thế nào tới hiệu năng?**
<details><summary>Đáp án</summary>

Producer gom bản ghi theo partition thành batch; batch được gửi khi đạt `batch.size` hoặc khi hết `linger.ms`. Tăng `linger.ms` cho batch lớn hơn, ít request hơn, nén tốt hơn nên thông lượng cao hơn, đổi lại độ trễ tăng thêm vài ms. Batch lớn còn giảm tải cho broker. Kết hợp với nén (lz4/zstd) thường cho thông lượng tăng vài lần.
</details>

**5. Vì sao retry có thể làm đảo thứ tự, và làm sao tránh?**
<details><summary>Đáp án</summary>

Khi có nhiều request đang bay tới cùng partition, batch đầu có thể lỗi tạm thời trong khi batch sau thành công; batch đầu retry thành công sau đó nên nằm sau. Bật idempotence (sequence number giúp broker từ chối ghi sai thứ tự, với `max.in.flight` ≤ 5) là cách chuẩn; cách cũ là `max.in.flight.requests.per.connection=1`, nhưng giảm thông lượng.
</details>

**6. Khi producer báo gửi thất bại sau khi hết thời gian retry, bạn xử lý thế nào?**
<details><summary>Đáp án</summary>

Không tự retry vô hạn trong code. Với sự kiện nghiệp vụ: dùng outbox để sự kiện đã nằm an toàn trong DB và relay gửi lại sau; không trả thành công cho client khi chưa chắc. Với dữ liệu ít quan trọng: ghi log, metric, lưu lại để gửi sau. Lỗi không retry được (bản ghi quá lớn, serialize) thì sửa dữ liệu. Lỗi fatal thì tạo lại producer và báo động.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Viết producer C# không bật idempotence và một producer bật; dùng Toxiproxy hoặc dừng/bật broker để gây retry; đếm số bản ghi trùng ở phía consumer cho từng trường hợp.
2. Gửi 100.000 bản ghi bằng `await ProduceAsync` tuần tự, bằng `Task.WhenAll` theo nhóm 1.000, và bằng `Produce` + handler; so sánh thời gian.

**Trung bình**
3. Đặt `MessageTimeoutMs`/`delivery.timeout.ms` = 10 giây, dừng hai trong ba broker (topic `min.insync.replicas=2`), gửi bản ghi; quan sát lỗi nhận được, rồi bật lại broker và giải thích.
4. Chạy `kafka-producer-perf-test` (hoặc chương trình của bạn) với `linger.ms` 0/5/20/50 và nén none/lz4/zstd; vẽ bảng thông lượng, độ trễ p99, dung lượng đĩa trên broker.

**Nâng cao**
5. Viết `ReliableKafkaPublisher` dùng chung (C# hoặc Java) có: cấu hình chuẩn, header `event-id`/`event-type`/`traceparent`, metric thành công/thất bại, xử lý lỗi fatal bằng cách tạo lại producer, flush khi tắt; kèm test tích hợp với Testcontainers ([bài 13](13-testing.md)).
6. Chứng minh giới hạn của idempotence: gửi bản ghi, giả lập ứng dụng crash trước khi nhận kết quả rồi gửi lại khi khởi động; quan sát trùng lặp ở topic và đề xuất cách xử lý ở consumer.

---

## 🔗 Tài liệu tham khảo

- [Kafka Documentation: Producer configs](https://kafka.apache.org/documentation/#producerconfigs) · [Idempotent producer / message delivery semantics](https://kafka.apache.org/documentation/#semantics)
- [KIP-98: Exactly Once Delivery and Transactional Messaging](https://cwiki.apache.org/confluence/display/KAFKA/KIP-98+-+Exactly+Once+Delivery+and+Transactional+Messaging)
- [KIP-91: Provide Intuitive User Timeouts in The Producer (delivery.timeout.ms)](https://cwiki.apache.org/confluence/display/KAFKA/KIP-91+Provide+Intuitive+User+Timeouts+in+The+Producer)
- [KIP-1030: Change constraints and default values for various configurations (Kafka 4.0)](https://cwiki.apache.org/confluence/display/KAFKA/KIP-1030%3A+Change+constraints+and+default+values+for+various+configurations)
- [librdkafka CONFIGURATION.md](https://github.com/confluentinc/librdkafka/blob/master/CONFIGURATION.md) · [Confluent.Kafka producer](https://docs.confluent.io/kafka-clients/dotnet/current/overview.html)
- [Spring for Apache Kafka: Sending messages](https://docs.spring.io/spring-kafka/reference/kafka/sending-messages.html)
- *Kafka: The Definitive Guide*, 2nd ed., chương 3 (Kafka Producers)
- Liên quan trong repo: [RabbitMQ bài 5: Producer tin cậy](../09-rabbitmq/05-reliable-publishing.md)
