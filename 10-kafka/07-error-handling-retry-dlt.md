# Bài 7: Xử lý lỗi, retry & dead letter topic ⭐

> Chuyên đề: Kafka · [← Bài trước](06-consumer-groups.md) · [Roadmap](ROADMAP.md) · [Bài sau →](08-exactly-once-transactions.md)

> **Bối cảnh:** ShippingService đọc `order.paid` và gọi API hãng vận chuyển để tạo vận đơn. **Phiên bản 1** bắt mọi exception, ghi log rồi đọc tiếp: mỗi lần API hãng trả `503`, đơn đó **không bao giờ** có vận đơn. **Phiên bản 2** ném exception ra ngoài để "Spring tự retry": Spring Kafka thử lại 10 lần liền trong chưa tới một giây, rồi... ghi log và **bỏ qua** bản ghi (hành vi mặc định của `DefaultErrorHandler`), mất đơn y như cũ. **Phiên bản 3** ở nhánh C# retry vô hạn tại chỗ: một đơn có mã bưu chính sai (lỗi `400`, thử bao nhiêu lần cũng vậy) làm **cả partition đứng** suốt 3 tiếng, 4.000 đơn phía sau chờ theo. Lần khác, một bản ghi JSON hỏng (poison pill) làm consumer ném lỗi deserialize liên tục. Kafka không có DLX, TTL hay `nack` như RabbitMQ; bài này xây những thứ đó ở tầng ứng dụng.

## 🎯 Mục tiêu

- **Phân loại lỗi**: tạm thời, vĩnh viễn, poison pill, lỗi do bug; mỗi loại một cách xử lý.
- Hiểu vì sao xử lý lỗi trên Kafka khó hơn RabbitMQ: **lỗi một bản ghi chặn cả partition**.
- Chọn giữa **blocking retry**, **non-blocking retry topic**, **DLT**, và **dừng consumer**.
- Thiết kế retry topic có delay và **dead letter topic (DLT)** với đủ header để điều tra.
- Xử lý **lỗi deserialize** (poison pill) ở C# và Java.
- Đưa bản ghi từ DLT về xử lý lại (redrive) mà không ảnh hưởng consumer khác.
- Cài đặt bằng C# (tự xây) và Spring Kafka (`DefaultErrorHandler`, `@RetryableTopic`).

## 🧰 Chuẩn bị

- Consumer at-least-once và idempotent ở [bài 6](06-consumer-groups.md).
- So sánh với cách làm của RabbitMQ: [RabbitMQ bài 7](../09-rabbitmq/07-retry-dead-letter.md).

---

## 📚 Lý thuyết

### 1. Phân loại lỗi

| Loại | Ví dụ | Thử lại có ích? | Xử lý |
|---|---|---|---|
| **Tạm thời** | `503`, `429`, timeout, DB deadlock, mất kết nối | Có, sau một khoảng chờ | Retry có backoff; hết lượt → DLT |
| **Vĩnh viễn (dữ liệu)** | `400`, mã bưu chính sai, sách không tồn tại, vi phạm ràng buộc nghiệp vụ | Không | DLT ngay (hoặc phát sự kiện thất bại nghiệp vụ) |
| **Poison pill** | JSON hỏng, sai schema, không deserialize được | Không | DLT với **dữ liệu thô** |
| **Bug** | `NullReferenceException`, `NullPointerException` | Không, cho tới khi sửa code | DLT + cảnh báo; sau khi deploy bản sửa thì redrive |
| **Hạ tầng của chính consumer** | DB của service sập hoàn toàn | Có, nhưng mọi bản ghi đều lỗi | **Dừng/tạm dừng** consumer thay vì đẩy hàng nghìn bản ghi vào DLT |

Hàng cuối hay bị bỏ qua: khi DB của consumer chết, retry topic và DLT sẽ đầy **mọi** bản ghi trong vài phút. Cần circuit breaker: lỗi hệ thống liên tiếp → `pause` mọi partition, đợi phụ thuộc hồi phục rồi `resume`.

### 2. Vì sao khó hơn RabbitMQ?

```
partition 4:  [100 ok][101 ok][102 LỖI][103][104][105] ...
                               ▲
              offset chỉ commit được tới 102 ("mọi thứ trước 102 đã xong")
              muốn xử lý 103 trở đi → phải "giải quyết" 102 trước: thành công, hoặc chuyển đi nơi khác
```

RabbitMQ: `nack` message 102, các message khác vẫn được giao; broker lo DLX, TTL. Kafka: chỉ có **vị trí đọc**. Để đi tiếp, ứng dụng phải hoặc **thử lại tại chỗ** (chặn partition), hoặc **sao chép bản ghi sang topic khác** (retry/DLT) rồi commit đi tiếp.

### 3. Bốn chiến lược

| Chiến lược | Cách làm | Thứ tự | Chặn partition? | Hợp với |
|---|---|---|---|---|
| **Blocking retry** | Thử lại tại chỗ với backoff ngắn (vài lần, tổng vài giây) | Giữ nguyên | Có, trong lúc retry | Lỗi rất ngắn (deadlock, mạng chập chờn); dữ liệu bắt buộc theo thứ tự |
| **Non-blocking retry topic** | Chuyển bản ghi sang `retry-10s`, `retry-1m`, `retry-10m`; consumer riêng xử lý sau delay; hết lượt → DLT | **Mất** thứ tự cho bản ghi bị retry | Không | Lỗi tạm thời kéo dài (API ngoài sập vài phút) |
| **DLT ngay** | Chuyển sang DLT, đi tiếp | Mất | Không | Lỗi vĩnh viễn, poison pill |
| **Dừng consumer** | Không commit, `pause`, báo động | Giữ nguyên | Có, tới khi người xử lý | Dữ liệu tuyệt đối không được bỏ qua và không được đảo thứ tự (sổ cái tài chính) |

Cách phổ biến nhất là **kết hợp**: blocking retry ngắn (2–3 lần trong 1–2 giây) cho lỗi chập chờn → nếu vẫn lỗi tạm thời: retry topic → hết lượt hoặc lỗi vĩnh viễn: DLT.

### 4. Retry topic: delay hoạt động thế nào?

Kafka không có "giao message sau 1 phút". Consumer của retry topic **tự chờ**:

```
sales.order-events.v2 ──▶ [shipping-service] lỗi 503
                                 │ ghi sang retry-1m, header retry-not-before = now + 1 phút, commit
                                 ▼
sales.order-events.v2.shipping-service.retry-1m ──▶ [shipping-service-retry-1m]
     đọc bản ghi: chưa tới giờ? → pause partition, seek lại offset đó, chờ tới giờ rồi resume
     tới giờ → xử lý: thành công → commit
                       lỗi tạm thời → ghi sang retry-10m
                       lỗi vĩnh viễn / hết lượt → ghi sang .dlt
```

Vì sao chờ ở **đầu hàng** mà không chặn sai? Mỗi retry topic có **một mức delay cố định**, nên bản ghi đứng sau luôn có `retry-not-before` muộn hơn hoặc bằng bản ghi đứng trước. Bản ghi đầu chưa tới giờ thì các bản sau cũng chưa. Đây là lý do dùng **nhiều topic, mỗi topic một mức delay**, thay vì một topic với delay khác nhau.

Không được `sleep` dài trong vòng poll: vượt `max.poll.interval.ms` sẽ bị đá khỏi group ([bài 6](06-consumer-groups.md)). Dùng `pause` + `seek` + `resume` và vẫn gọi `poll`/`Consume` đều đặn.

### 5. Retry topic và thứ tự

Bản ghi `order.paid` của đơn #1001 vào retry; ngay sau đó `order.cancelled` của đơn #1001 tới topic chính và được xử lý **trước**. Các cách xử lý:

| Cách | Mô tả |
|---|---|
| Consumer chịu được sai thứ tự | State machine / kiểm tra version: `paid` tới sau `cancelled` thì không tạo vận đơn ([bài 6](06-consumer-groups.md), mục 6). Cách khuyến nghị |
| "Khóa" theo key | Khi một key có bản ghi đang retry, mọi bản ghi sau của key đó cũng đi thẳng vào retry (cần lưu tập key đang retry, ví dụ trong DB/Redis) |
| Blocking retry | Giữ thứ tự nhưng chặn partition |

### 6. Thiết kế DLT

**Mỗi consumer group một bộ retry/DLT.** Lỗi là của consumer, không phải của sự kiện: email lỗi không có nghĩa analytics cũng lỗi. Nếu đưa bản ghi lỗi về **topic gốc**, mọi group khác sẽ nhận trùng.

```
<topic gốc>.<group>.retry-10s
<topic gốc>.<group>.retry-1m
<topic gốc>.<group>.retry-10m
<topic gốc>.<group>.dlt
```

Bản ghi trong retry/DLT giữ **nguyên key và value (dạng byte)**, kèm header:

| Header | Ý nghĩa |
|---|---|
| `x-original-topic`, `x-original-partition`, `x-original-offset`, `x-original-timestamp` | Truy vết về bản ghi gốc |
| `x-exception-class`, `x-exception-message`, `x-exception-stacktrace` (rút gọn) | Điều tra nguyên nhân |
| `x-attempt` | Đã thử bao nhiêu lần |
| `x-retry-not-before` | (retry topic) thời điểm sớm nhất được xử lý lại |
| `x-consumer-group` | Group nào thất bại |
| Mọi header gốc (`event-id`, `event-type`, `traceparent`) | Giữ nguyên để idempotency và tracing vẫn hoạt động |

Cấu hình topic: cùng số partition với topic gốc (giữ phân bố theo key), retention đủ dài để điều tra (DLT: 14–30 ngày), cảnh báo khi DLT có bản ghi mới.

> Giữ value dạng **byte thô** trong DLT. Nếu bạn deserialize rồi serialize lại, bản ghi poison pill sẽ không thể chuyển sang DLT, và bản ghi hợp lệ có thể bị thay đổi định dạng.

### 7. Poison pill: lỗi deserialize

| Client | Hành vi khi không deserialize được | Cách xử lý |
|---|---|---|
| Java `KafkaConsumer` | `poll()` ném `RecordDeserializationException` (có `topicPartition()`, `offset()`); lần `poll` sau lại ném ở **cùng offset** | Bắt lỗi, gửi byte thô sang DLT, `seek(offset + 1)` |
| Spring Kafka | Như trên nếu dùng deserializer thường | `ErrorHandlingDeserializer` bọc deserializer thật: lỗi được chuyển thành exception trong listener, `DefaultErrorHandler` đưa sang DLT |
| Confluent.Kafka | `Consume()` ném `ConsumeException` | Đơn giản nhất: **consume dạng `byte[]`** và tự deserialize trong code xử lý; mọi lỗi (deserialize hay nghiệp vụ) đi chung một đường |

### 8. Redrive: xử lý lại từ DLT

Sau khi sửa nguyên nhân (deploy bản vá, sửa dữ liệu, hãng vận chuyển hoạt động lại):
1. Xem DLT, nhóm theo `x-exception-class`.
2. Chọn bản ghi cần xử lý lại (theo khoảng offset, theo loại lỗi, hoặc tất cả).
3. Ghi chúng vào **retry topic đầu tiên của chính group đó** (không phải topic gốc), reset `x-attempt`.
4. Bản ghi không cần xử lý nữa thì để hết hạn, hoặc ghi nhận "đã bỏ qua" có lý do.

Vì consumer idempotent ([bài 6](06-consumer-groups.md)), redrive nhầm bản ghi đã xử lý cũng không gây tác dụng phụ trùng.

> ☕ **So với RabbitMQ:** RabbitMQ làm retry/DLQ bằng DLX + TTL + delivery-limit ngay trong broker ([RabbitMQ bài 7](../09-rabbitmq/07-retry-dead-letter.md)). Trên Kafka, cùng ý tưởng (các tầng delay, nơi chứa bản ghi chết, header ghi nguyên nhân) nhưng do **ứng dụng** tự làm bằng topic và consumer.

---

## 💻 Code

### C#: phân loại lỗi và router

```csharp
public enum FailureKind { Transient, Permanent }

public static class FailureClassifier
{
    public static FailureKind Classify(Exception ex) => ex switch
    {
        HttpRequestException { StatusCode: >= HttpStatusCode.InternalServerError or HttpStatusCode.TooManyRequests } => FailureKind.Transient,
        HttpRequestException { StatusCode: null } => FailureKind.Transient,          // lỗi mạng
        TimeoutException or TaskCanceledException => FailureKind.Transient,
        NpgsqlException { IsTransient: true } => FailureKind.Transient,
        _ => FailureKind.Permanent,                                                   // 4xx, JSON hỏng, bug...
    };
}

public sealed class RetryRouter(IProducer<string, byte[]> producer, string group)
{
    private static readonly (string Suffix, TimeSpan Delay)[] Levels =
        [("retry-10s", TimeSpan.FromSeconds(10)), ("retry-1m", TimeSpan.FromMinutes(1)), ("retry-10m", TimeSpan.FromMinutes(10))];

    public async Task RouteAsync(ConsumeResult<string, byte[]> r, Exception ex, CancellationToken ct)
    {
        var originalTopic = Header(r, "x-original-topic") ?? r.Topic;
        var attempt = int.TryParse(Header(r, "x-attempt"), out var a) ? a : 0;

        string target;
        var headers = CopyHeaders(r.Message.Headers);
        if (FailureClassifier.Classify(ex) == FailureKind.Transient && attempt < Levels.Length)
        {
            var level = Levels[attempt];
            target = $"{originalTopic}.{group}.{level.Suffix}";
            Set(headers, "x-retry-not-before", DateTimeOffset.UtcNow.Add(level.Delay).ToUnixTimeMilliseconds().ToString());
        }
        else
        {
            target = $"{originalTopic}.{group}.dlt";
        }

        Set(headers, "x-attempt", (attempt + 1).ToString());
        Set(headers, "x-consumer-group", group);
        Set(headers, "x-exception-class", ex.GetType().FullName!);
        Set(headers, "x-exception-message", Truncate(ex.Message, 1000));
        if (Header(r, "x-original-topic") is null)            // lần đầu rời topic gốc: ghi lại vị trí gốc
        {
            Set(headers, "x-original-topic", r.Topic);
            Set(headers, "x-original-partition", r.Partition.Value.ToString());
            Set(headers, "x-original-offset", r.Offset.Value.ToString());
        }

        // Giữ nguyên key và value dạng byte; chờ xác nhận trước khi commit bản ghi gốc
        await producer.ProduceAsync(target, new Message<string, byte[]> { Key = r.Message.Key, Value = r.Message.Value, Headers = headers }, ct);
    }

    private static string? Header(ConsumeResult<string, byte[]> r, string key) =>
        r.Message.Headers.TryGetLastBytes(key, out var b) ? Encoding.UTF8.GetString(b) : null;

    private static Headers CopyHeaders(Headers source)
    {
        var h = new Headers();
        foreach (var x in source) h.Add(x.Key, x.GetValueBytes());
        return h;
    }

    private static void Set(Headers h, string key, string value) { h.Remove(key); h.Add(key, Encoding.UTF8.GetBytes(value)); }
    private static string Truncate(string s, int max) => s.Length <= max ? s : s[..max];
}
```

### C#: vòng xử lý dùng chung cho topic chính và retry topic

```csharp
// consumer: IConsumer<string, byte[]>; tự deserialize trong handler → lỗi JSON cũng đi qua router
var resumeAt = new Dictionary<TopicPartition, DateTimeOffset>();

while (!ct.IsCancellationRequested)
{
    // Mở lại các partition đã tới giờ
    foreach (var (tp, at) in resumeAt.Where(x => x.Value <= DateTimeOffset.UtcNow).ToList())
    {
        consumer.Resume([tp]);
        resumeAt.Remove(tp);
    }

    var r = consumer.Consume(TimeSpan.FromSeconds(1));       // timeout ngắn để vòng lặp chạy đều
    if (r is null) continue;

    // Chỉ có ở retry topic: chưa tới giờ → quay lại offset này, tạm dừng partition
    if (r.Message.Headers.TryGetLastBytes("x-retry-not-before", out var nb))
    {
        var notBefore = DateTimeOffset.FromUnixTimeMilliseconds(long.Parse(Encoding.UTF8.GetString(nb)));
        if (notBefore > DateTimeOffset.UtcNow)
        {
            consumer.Seek(r.TopicPartitionOffset);
            consumer.Pause([r.TopicPartition]);
            resumeAt[r.TopicPartition] = notBefore;
            continue;
        }
    }

    try
    {
        await RetryPolicies.ShortBlocking.ExecuteAsync(c => handler.HandleAsync(r, c), ct);  // Polly: 2 lần trong ~1 s
    }
    catch (Exception ex) when (ex is not OperationCanceledException)
    {
        await router.RouteAsync(r, ex, ct);                  // sang retry/DLT; nếu chính bước này lỗi → không store, xử lý lại
    }

    consumer.StoreOffset(r);                                 // thành công HOẶC đã chuyển đi an toàn
}
```

Cùng đoạn code này chạy cho:
- Group `shipping-service` trên `sales.order-events.v2`.
- Group `shipping-service-retry` trên ba retry topic (`Subscribe` cả ba). Mỗi partition được pause độc lập nên topic 10 giây không bị topic 10 phút chặn.

> Tách group cho retry topic để lag của topic chính và của retry được theo dõi riêng; có thể chạy trong cùng một process.

### C#: redrive từ DLT

```csharp
// Đọc DLT từ đầu, chỉ lấy bản ghi theo điều kiện, ghi vào retry đầu tiên của cùng group
public async Task<int> RedriveAsync(string originalTopic, string group, Func<ConsumeResult<string, byte[]>, bool> filter, CancellationToken ct)
{
    var dlt = $"{originalTopic}.{group}.dlt";
    var target = $"{originalTopic}.{group}.retry-10s";
    var count = 0;

    using var consumer = new ConsumerBuilder<string, byte[]>(new ConsumerConfig
    {
        BootstrapServers = bootstrapServers,
        GroupId = $"{group}-redrive",          // group riêng: nhớ được đã redrive tới đâu
        AutoOffsetReset = AutoOffsetReset.Earliest,
        EnableAutoCommit = false,
    }).Build();
    consumer.Subscribe(dlt);

    while (consumer.Consume(TimeSpan.FromSeconds(5)) is { } r)   // hết bản ghi trong 5 s → dừng
    {
        if (filter(r))
        {
            var headers = new Headers();
            foreach (var h in r.Message.Headers.Where(h => h.Key is not ("x-attempt" or "x-retry-not-before")))
                headers.Add(h.Key, h.GetValueBytes());
            headers.Add("x-attempt", "0"u8.ToArray());
            headers.Add("x-redriven-at", Encoding.UTF8.GetBytes(DateTimeOffset.UtcNow.ToString("O")));

            await producer.ProduceAsync(target, new Message<string, byte[]> { Key = r.Message.Key, Value = r.Message.Value, Headers = headers }, ct);
            count++;
        }
        consumer.Commit(r);
    }
    return count;
}
```

### Java: Spring Kafka với `DefaultErrorHandler` (blocking retry + DLT)

```yaml
spring:
  kafka:
    consumer:
      key-deserializer: org.springframework.kafka.support.serializer.ErrorHandlingDeserializer
      value-deserializer: org.springframework.kafka.support.serializer.ErrorHandlingDeserializer
      properties:
        spring.deserializer.key.delegate.class: org.apache.kafka.common.serialization.StringDeserializer
        spring.deserializer.value.delegate.class: org.springframework.kafka.support.serializer.JsonDeserializer
        spring.json.trusted.packages: "com.bookstore.events"
```

```java
@Bean
DefaultErrorHandler errorHandler(KafkaTemplate<Object, Object> template) {
    // DLT theo group: <topic>.<group>.dlt, cùng partition với bản ghi gốc
    var recoverer = new DeadLetterPublishingRecoverer(template, (record, ex) ->
            new TopicPartition(record.topic() + ".shipping-service.dlt", record.partition()));

    var backOff = new ExponentialBackOffWithMaxRetries(2);   // blocking retry ngắn: 2 lần
    backOff.setInitialInterval(300);
    backOff.setMultiplier(2.0);

    var handler = new DefaultErrorHandler(recoverer, backOff);
    // Lỗi vĩnh viễn: không retry, sang DLT ngay
    handler.addNotRetryableExceptions(InvalidAddressException.class, BookNotFoundException.class,
            DeserializationException.class);
    return handler;
}
```

- Mặc định, nếu **không** cấu hình recoverer, `DefaultErrorHandler` thử lại 10 lần rồi **ghi log và bỏ qua** bản ghi. Đó là sự cố "phiên bản 2" trong Bối cảnh. Luôn cấu hình `DeadLetterPublishingRecoverer`.
- `DeadLetterPublishingRecoverer` tự thêm header `kafka_dlt-original-topic`, `kafka_dlt-original-offset`, `kafka_dlt-exception-fqcn`, `kafka_dlt-exception-message`, stacktrace...
- Blocking retry của `DefaultErrorHandler` dùng `seek` để đọc lại bản ghi lỗi ở lần poll sau, nên không vi phạm `max.poll.interval.ms` dù tổng thời gian backoff dài (miễn là từng lần xử lý không quá dài).
- Vì value được ghi sang DLT bằng `KafkaTemplate<Object, Object>`, hãy dùng serializer phù hợp (byte[] cho bản ghi lỗi deserialize; Spring tự xử lý khi dùng `ErrorHandlingDeserializer`).

### Java: Spring Kafka `@RetryableTopic` (non-blocking retry)

```java
@Component
public class ShippingListener {

    @RetryableTopic(
        attempts = "4",                                   // 1 lần đầu + 3 lần retry
        backoff = @Backoff(delay = 10_000, multiplier = 6.0, maxDelay = 600_000),   // 10 s, 60 s, 360 s
        retryTopicSuffix = ".shipping-service.retry",
        dltTopicSuffix = ".shipping-service.dlt",
        exclude = { InvalidAddressException.class, BookNotFoundException.class },   // vào DLT ngay
        autoCreateTopics = "false")                       // topic được tạo bởi hạ tầng (bài 2)
    @KafkaListener(topics = "sales.order-events.v2", groupId = "shipping-service")
    public void on(OrderPaid evt, @Header(KafkaHeaders.RECEIVED_KEY) String orderId) {
        shipmentService.createShipment(evt);              // lỗi tạm thời → ném exception
    }

    @DltHandler
    public void onDlt(OrderPaid evt, @Header(KafkaHeaders.EXCEPTION_MESSAGE) String error) {
        alerts.shipmentFailed(evt.orderId(), error);      // ghi nhận, báo động; KHÔNG ném lỗi ở đây
    }
}
```

Spring tạo listener cho từng retry topic, tự chờ tới thời điểm hợp lệ (dùng pause/resume partition), chuyển tiếp giữa các tầng và sang DLT. Với delay tăng dần, mỗi mức delay là một topic riêng, theo đúng lý do ở mục 4.

> Đặt `retryTopicSuffix`/`dltTopicSuffix` có tên group như trên để mỗi group có bộ retry/DLT riêng. Tên topic thực tế Spring tạo ra (hậu tố theo chỉ số hoặc theo giá trị delay) phụ thuộc cấu hình và phiên bản Spring Kafka; kiểm tra danh sách topic và tạo trước chúng khi `autoCreateTopics = "false"`.

### Java client thuần: bắt poison pill

```java
while (running) {
    ConsumerRecords<String, String> records;
    try {
        records = consumer.poll(Duration.ofMillis(500));
    } catch (RecordDeserializationException e) {
        dltPublisher.publishRaw(e.topicPartition(), e.offset(), e);     // gửi thông tin/byte thô sang DLT
        consumer.seek(e.topicPartition(), e.offset() + 1);              // bỏ qua bản ghi hỏng
        continue;
    }
    // ... xử lý records
}
```

---

## 🛒 Áp dụng vào bookstore

**Chính sách lỗi của ShippingService:**

| Lỗi | Phân loại | Đường đi |
|---|---|---|
| `503`, `429`, timeout từ API hãng vận chuyển | Tạm thời | Blocking 2 lần (~1 s) → `retry-10s` → `retry-1m` → `retry-10m` → DLT |
| `400` (địa chỉ sai, mã bưu chính sai) | Vĩnh viễn | DLT ngay + phát sự kiện `shipment.failed` để CSKH liên hệ khách |
| JSON hỏng / sai schema | Poison pill | DLT ngay (byte thô) + cảnh báo team phát sự kiện |
| DB của ShippingService không kết nối được | Hạ tầng | Circuit breaker: pause mọi partition, thử lại mỗi 30 s, báo động; **không** đẩy vào retry |
| `NullReferenceException` | Bug | DLT + cảnh báo; deploy bản vá rồi redrive theo `x-exception-class` |

**Topic tạo sẵn** (`topics.md`):

| Topic | Partition | Retention |
|---|---|---|
| `sales.order-events.v2.shipping-service.retry-10s` / `retry-1m` / `retry-10m` | 24 (như topic gốc) | 7 ngày |
| `sales.order-events.v2.shipping-service.dlt` | 24 | 30 ngày |

**Giám sát** ([bài 16](16-operations-security.md)):
- DLT có bản ghi mới → cảnh báo team Shipping kèm `x-exception-class`.
- Lag của group `shipping-service-retry` tăng đều → hãng vận chuyển có thể đang sập.
- Tỉ lệ bản ghi chuyển sang retry / tổng bản ghi > 5% → điều tra.

**Kết quả:** đợt API hãng vận chuyển sập 25 phút sau đó: topic chính không bị chặn, 1.900 đơn đi qua các tầng retry, 1.870 đơn tự hoàn tất khi API hồi phục, 30 đơn vào DLT và được redrive bằng một lệnh. Đơn có địa chỉ sai vào DLT ngay, không chặn ai.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Bắt exception, ghi log, đi tiếp | Mất dữ liệu âm thầm | Retry/DLT; không bao giờ "nuốt" lỗi |
| Spring `DefaultErrorHandler` không có recoverer | Thử 10 lần rồi bỏ qua bản ghi | Luôn cấu hình `DeadLetterPublishingRecoverer` |
| Retry vô hạn tại chỗ | Một bản ghi chặn cả partition hàng giờ | Giới hạn blocking retry; lỗi vĩnh viễn → DLT ngay |
| `sleep` dài trong vòng poll để chờ retry | Vượt `max.poll.interval.ms`, bị đá khỏi group | `pause` + `seek` + `resume` |
| Một retry topic với nhiều mức delay | Bản ghi chờ lâu chặn bản ghi chờ ngắn | Mỗi mức delay một topic |
| Đưa bản ghi lỗi về topic gốc | Mọi consumer group khác nhận trùng | Retry/DLT theo từng group |
| Deserialize rồi serialize lại khi ghi DLT | Không ghi được poison pill; đổi định dạng dữ liệu | Giữ key/value byte thô |
| DLT thiếu header nguyên nhân và vị trí gốc | Không điều tra được | Header `x-original-*`, `x-exception-*`, `x-attempt` |
| Đẩy mọi bản ghi vào retry khi DB của consumer sập | Retry/DLT đầy hàng nghìn bản ghi | Circuit breaker, pause consumer |
| Không ai theo dõi DLT | DLT thành "nghĩa địa" | Cảnh báo, chủ sở hữu rõ ràng, quy trình redrive |

---

## 💼 Câu hỏi phỏng vấn

**1. Vì sao xử lý lỗi trên Kafka phức tạp hơn RabbitMQ?**
<details><summary>Đáp án</summary>

Kafka chỉ có vị trí đọc (offset) theo partition, không có ack/nack từng message, không có DLX, TTL hay delivery-limit trong broker. Bản ghi lỗi chặn mọi bản ghi phía sau trong partition vì offset chỉ commit được tới trước nó. Muốn đi tiếp, ứng dụng phải xử lý thành công hoặc sao chép bản ghi sang topic khác (retry/DLT) rồi commit.
</details>

**2. So sánh blocking retry và non-blocking retry topic.**
<details><summary>Đáp án</summary>

Blocking retry thử lại tại chỗ: giữ thứ tự nhưng chặn cả partition trong lúc chờ, chỉ hợp với lỗi rất ngắn. Non-blocking retry chuyển bản ghi sang retry topic có delay, consumer chính đi tiếp ngay: không chặn partition nhưng bản ghi bị retry mất thứ tự so với các bản ghi sau cùng key. Thực tế thường kết hợp: blocking vài lần ngắn, rồi retry topic, cuối cùng DLT.
</details>

**3. Làm sao cài delay cho retry topic khi Kafka không hỗ trợ delayed message?**
<details><summary>Đáp án</summary>

Ghi thời điểm sớm nhất được xử lý vào header (hoặc dùng timestamp bản ghi + delay của topic). Consumer của retry topic đọc bản ghi, nếu chưa tới giờ thì seek lại offset đó, pause partition và resume khi tới giờ, trong khi vẫn poll đều để giữ chỗ trong group. Mỗi retry topic dùng một mức delay cố định nên bản ghi đầu hàng chưa tới giờ thì các bản sau cũng chưa.
</details>

**4. Vì sao retry/DLT nên tách theo consumer group?**
<details><summary>Đáp án</summary>

Lỗi là của consumer cụ thể (email lỗi không có nghĩa analytics lỗi). Nếu đưa bản ghi lỗi về topic gốc hoặc dùng chung retry topic, các group khác sẽ nhận trùng hoặc xử lý thay. Tách theo group giúp redrive, theo dõi lag và quyền truy cập rõ ràng.
</details>

**5. Poison pill là gì? Xử lý thế nào trong Spring Kafka và Confluent.Kafka?**
<details><summary>Đáp án</summary>

Là bản ghi không deserialize được (JSON hỏng, sai schema), khiến consumer lỗi ở cùng offset mãi. Spring: dùng `ErrorHandlingDeserializer` bọc deserializer thật, lỗi trở thành exception trong listener và `DefaultErrorHandler` + `DeadLetterPublishingRecoverer` đưa byte thô sang DLT. Java client thuần: bắt `RecordDeserializationException`, ghi DLT rồi `seek(offset + 1)`. Confluent.Kafka: consume dạng `byte[]` và tự deserialize trong handler để mọi lỗi đi chung đường retry/DLT.
</details>

**6. Hành vi mặc định của `DefaultErrorHandler` trong Spring Kafka là gì? Có rủi ro gì?**
<details><summary>Đáp án</summary>

Mặc định thử lại tổng cộng 10 lần không chờ (FixedBackOff 0 ms, 9 lần retry), sau đó ghi log và bỏ qua bản ghi, commit đi tiếp. Rủi ro là mất dữ liệu âm thầm với lỗi tạm thời kéo dài. Cần cấu hình backoff phù hợp, `DeadLetterPublishingRecoverer`, và danh sách exception không retry.
</details>

**7. Khi DB của consumer sập hoàn toàn, có nên đẩy bản ghi vào retry topic?**
<details><summary>Đáp án</summary>

Không. Mọi bản ghi đều sẽ lỗi, retry topic và DLT nhanh chóng đầy và thứ tự bị xáo trộn vô ích. Nên dùng circuit breaker: phát hiện lỗi hạ tầng liên tiếp, pause mọi partition (vẫn poll để giữ chỗ trong group), thử lại định kỳ và báo động; khi phụ thuộc hồi phục thì resume và xử lý tiếp từ offset đã commit.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Viết consumer Spring Kafka ném exception với một bản ghi cụ thể, không cấu hình error handler; quan sát log và xác nhận bản ghi bị bỏ qua. Thêm `DeadLetterPublishingRecoverer` và kiểm tra bản ghi trong DLT kèm header.
2. Gửi một chuỗi không phải JSON vào topic; quan sát hành vi consumer Java thuần và Spring (có/không `ErrorHandlingDeserializer`).

**Trung bình**
3. Cài đặt C# `RetryRouter` và vòng xử lý ở trên; dùng WireMock (hoặc một API giả) trả `503` trong 2 phút rồi `200`; chứng minh bản ghi đi qua các tầng retry và hoàn tất mà topic chính không bị chặn.
4. Cài `@RetryableTopic` cho ShippingService, liệt kê các topic Spring cần; tạo trước chúng với cấu hình đúng; viết `@DltHandler` gửi cảnh báo.

**Nâng cao**
5. Viết công cụ redrive (CLI C# hoặc Java) có các tùy chọn: lọc theo `x-exception-class`, theo khoảng thời gian, chạy thử (dry-run) in ra số lượng; kiểm tra idempotency khi redrive hai lần.
6. Cài circuit breaker cho consumer: 10 lỗi hạ tầng liên tiếp → pause mọi partition, thử lại mỗi 30 giây, resume khi thành công; viết test với Testcontainers ([bài 13](13-testing.md)) dừng và bật lại PostgreSQL.

---

## 🔗 Tài liệu tham khảo

- [Spring for Apache Kafka: Container error handlers (DefaultErrorHandler)](https://docs.spring.io/spring-kafka/reference/kafka/annotation-error-handling.html) · [Non-blocking retries (@RetryableTopic)](https://docs.spring.io/spring-kafka/reference/retrytopic.html) · [ErrorHandlingDeserializer](https://docs.spring.io/spring-kafka/reference/kafka/serdes.html)
- Confluent: [Error handling patterns for Apache Kafka applications](https://www.confluent.io/blog/error-handling-patterns-in-kafka/)
- Uber Engineering: [Building Reliable Reprocessing and Dead Letter Queues with Apache Kafka](https://www.uber.com/blog/reliable-reprocessing/)
- [KafkaConsumer: RecordDeserializationException](https://kafka.apache.org/documentation/#consumerapi)
- Liên quan trong repo: [RabbitMQ bài 7: Retry & Dead Letter](../09-rabbitmq/07-retry-dead-letter.md) · [ASP.NET Core bài 10: HttpClient & Resilience (Polly)](../08-aspnet-core/10-httpclient-resilience.md)
