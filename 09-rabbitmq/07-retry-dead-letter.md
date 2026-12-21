# Bài 7: Retry, Dead Letter & poison message ⭐

> Chuyên đề: RabbitMQ · [← Bài trước](06-reliable-consuming.md) · [Roadmap](ROADMAP.md) · [Bài sau →](08-messaging-patterns.md)

> **Bối cảnh:** `ShippingService` nhận `order.paid` và gọi API của hãng vận chuyển để tạo vận đơn. Hãng này thỉnh thoảng trả `503` trong vài phút. Với code ở bài 6, lỗi tạm thời → `nack(requeue: true)` → message được giao lại **ngay**, gọi API lại **ngay**, thất bại lại ngay... 20 lần trong chưa đầy một giây, rồi chạm delivery-limit và bị dead-letter, trong khi hãng vận chuyển chỉ cần 2 phút để hồi phục. Ngược lại, đơn có địa chỉ sai (`400`) thì có thử bao nhiêu lần cũng vô ích. Bài này xây cơ chế **retry có delay, có giới hạn**, và nơi chứa message "chết" (**dead letter queue**) để con người xem xét và xử lý lại.

## 🎯 Mục tiêu

- Hiểu **dead lettering**: khi nào message bị dead-letter, đi đâu, mang theo thông tin gì.
- So sánh các chiến lược retry: requeue ngay, retry trong process, retry có delay bằng **TTL + DLX**, plugin delayed message.
- Xây topology **retry nhiều mức** (10 giây → 1 phút → 10 phút) và **parking lot** (DLQ) cho mỗi queue.
- Cài retry router bằng C# và Java (amqp-client, Spring AMQP).
- Vận hành DLQ: cảnh báo, xem nguyên nhân, xử lý lại (replay) an toàn.

## 🧰 Chuẩn bị

- Ack/nack, phân loại lỗi, idempotent ở [bài 6](06-reliable-consuming.md).
- TTL, policy, delivery-limit ở [bài 4](04-queues.md); publisher confirms ở [bài 5](05-reliable-publishing.md).

---

## 📚 Lý thuyết

### 1. Dead lettering

Một queue có cấu hình **dead letter exchange (DLX)** sẽ chuyển message sang DLX (thay vì bỏ) khi:

| Lý do (`reason`) | Khi nào |
|---|---|
| `rejected` | Consumer `nack`/`reject` với `requeue = false` |
| `expired` | Message hết TTL (TTL theo queue hoặc theo message) |
| `maxlen` | Queue vượt `max-length` / `max-length-bytes` với overflow `drop-head` hoặc `reject-publish-dlx` |
| `delivery_limit` | (Quorum) message bị giao lại quá `delivery-limit` lần |

Cấu hình bằng policy hoặc argument:

| Khóa | Ý nghĩa |
|---|---|
| `dead-letter-exchange` / `x-dead-letter-exchange` | Exchange nhận message chết. Có thể là `""` (default exchange) |
| `dead-letter-routing-key` / `x-dead-letter-routing-key` | Routing key dùng khi dead-letter. Không đặt thì giữ **routing key gốc** |

Broker thêm header **`x-death`** vào message: một mảng, mỗi phần tử ghi `queue`, `reason`, `count`, `exchange`, `routing-keys`, `time` cho mỗi lần message bị dead-letter từ một queue với một lý do. Ngoài ra có `x-first-death-queue`, `x-first-death-reason`, `x-first-death-exchange` cho lần đầu tiên.

> ⚠️ Không đặt `dead-letter-routing-key` thì message mang routing key gốc (ví dụ `order.paid`). Nếu nhiều queue cùng dead-letter vào một DLX với cùng routing key gốc, bạn không phân biệt được message chết của queue nào. Hãy đặt `dead-letter-routing-key` riêng cho mỗi queue (thường là tên queue).

> 💡 Dead lettering mặc định là **at-most-once**: nếu việc chuyển sang DLX gặp sự cố (DLX không định tuyến được, queue đích lỗi), message có thể mất. Quorum queue hỗ trợ `dead-letter-strategy: at-least-once` (cần overflow `reject-publish`) cho trường hợp không chấp nhận mất message chết.

### 2. Các chiến lược retry

| Chiến lược | Cách làm | Ưu | Nhược |
|---|---|---|---|
| **Requeue ngay** | `nack(requeue = true)` | Đơn giản | Vòng lặp nóng; không có delay; dễ thành poison message |
| **Retry trong process** | Polly (.NET) / Spring Retry: thử lại 2–3 lần, cách nhau vài trăm ms, **trong khi vẫn giữ message** | Nhanh với lỗi chớp nhoáng (deadlock, timeout mạng ngắn) | Giữ slot consumer suốt thời gian chờ; không hợp với delay dài; consumer chết là mất đếm |
| **Retry có delay bằng TTL + DLX** | Gửi message sang một "queue chờ" có TTL, hết TTL thì dead-letter **về lại queue chính** | Delay dài (giây → giờ) mà không giữ consumer; message nằm an toàn trong broker | Thêm queue cho mỗi mức delay; cần thiết kế topology |
| **Plugin delayed message exchange** | Publish vào exchange `x-delayed-message` với header `x-delay` | Một exchange cho mọi mức delay | Message chờ được lưu trên **một node**, không nhân bản; không hợp khối lượng lớn/delay dài; là plugin ngoài |
| **Delivery limit của quorum queue** | Broker tự đếm lần giao, quá giới hạn thì dead-letter | Lưới an toàn không cần code | Không có delay; chỉ là chốt chặn cuối |

Kết hợp thường dùng trong thực tế:
1. **Retry trong process** 2–3 lần, delay ngắn (100 ms → 1 s) cho lỗi chớp nhoáng.
2. Vẫn lỗi → **retry có delay** qua các queue TTL: 10 giây → 1 phút → 10 phút.
3. Hết lượt, hoặc lỗi **vĩnh viễn** ngay từ đầu → **parking lot** (`<queue>.dlq`) + cảnh báo.
4. **Delivery limit** (5–10) + DLX trên queue chính làm lưới an toàn nếu consumer bị crash lặp lại trên cùng message.

### 3. Topology retry nhiều mức

Cho mỗi queue nghiệp vụ `Q`:

```
                         order.paid
sales.events (topic) ───────────────▶ Q = shipping.sales-order-paid  (quorum, delivery-limit 10, DLX → Q.dlq)
                                           │ consumer: lỗi tạm thời, lần thứ n
                                           │ publish (default exchange) tới Q.retry.n rồi ack bản gốc
                                           ▼
                       ┌──────────────────────────────────────────────────────────────┐
                       │ Q.retry.1  TTL 10s  ─┐                                       │
                       │ Q.retry.2  TTL 1m   ─┼─ hết TTL: dead-letter qua exchange ""  │
                       │ Q.retry.3  TTL 10m  ─┘   với routing key = "Q"  ──────────────┼──▶ quay lại Q
                       └──────────────────────────────────────────────────────────────┘
                                           │ hết 3 lần, hoặc lỗi vĩnh viễn
                                           ▼
                                       Q.dlq  (parking lot, không TTL, có cảnh báo)
```

Vì sao thiết kế như vậy:
- **Mỗi mức delay một queue** với TTL **theo queue**: tránh bẫy TTL theo message (message TTL ngắn kẹt sau message TTL dài, [bài 4](04-queues.md)).
- Retry queue dead-letter qua **default exchange** với routing key = tên queue `Q`: message quay về **đúng** queue `Q`. Nếu quay về qua `sales.events`, mọi subscriber khác (notification, loyalty...) sẽ nhận **thêm một bản**.
- Consumer **tự đếm** số lần retry bằng header của mình (`x-retry-count`) thay vì phân tích `x-death`: rõ ràng, không phụ thuộc chi tiết header của broker giữa các phiên bản.
- Retry queue **không có consumer**: chỉ là nơi chờ.
- Thứ tự thao tác: publish sang retry/dlq **có confirm** → rồi mới **ack** bản gốc. Ngược lại (ack trước) có thể mất message nếu publish thất bại. Nếu crash giữa hai bước, message gốc được giao lại và có thể có một bản trùng trong retry queue: consumer idempotent ([bài 6](06-reliable-consuming.md)) xử lý được.

Chọn mức delay: dựa vào **thời gian hồi phục điển hình** của thứ bạn phụ thuộc. Đối tác hay chết vài phút → 30 s, 2 m, 10 m. Thêm một chút ngẫu nhiên (jitter) nếu nhiều message cùng thất bại cùng lúc, để chúng không quay lại cùng lúc.

### 4. Parking lot (DLQ): vận hành thế nào?

DLQ không phải "thùng rác". Mỗi message trong DLQ là một việc nghiệp vụ chưa xong (một đơn chưa được tạo vận đơn).

| Việc | Cách làm |
|---|---|
| **Cảnh báo** | `messages_ready` của `*.dlq` > 0 (hoặc tăng) → cảnh báo cho team sở hữu ([bài 16](16-operations-security.md)) |
| **Biết vì sao chết** | Khi publish vào DLQ, thêm header: `x-exception-type`, `x-exception-message`, `x-original-exchange`, `x-original-routing-key`, `x-retry-count`, thời điểm |
| **Xem** | Management UI → queue → Get messages (chế độ *Nack message requeue true*) hoặc script đọc qua HTTP API |
| **Xử lý lại (replay)** | Sau khi sửa nguyên nhân: chuyển message từ `Q.dlq` về `Q` (nút **Move messages** cần plugin Shovel, hoặc script/công cụ nội bộ). Xóa header `x-retry-count` để được đủ lượt retry |
| **Bỏ** | Message thật sự vô giá trị (test, dữ liệu rác): ghi lại lý do rồi xóa |

Replay an toàn vì consumer idempotent: message nào đã thực sự được xử lý trước đó sẽ bị bỏ qua.

---

## 💻 Code

### Khai báo topology

**C#**

```csharp
public static async Task DeclareWithRetryAsync(IChannel ch, string queue, string exchange, string routingKey,
                                               TimeSpan[] delays, int deliveryLimit = 10)
{
    // Parking lot
    await ch.QueueDeclareAsync($"{queue}.dlq", durable: true, exclusive: false, autoDelete: false,
        arguments: new Dictionary<string, object?> { ["x-queue-type"] = "quorum" });

    // Queue chính: lưới an toàn delivery-limit, chết thì về DLQ qua default exchange
    await ch.QueueDeclareAsync(queue, durable: true, exclusive: false, autoDelete: false,
        arguments: new Dictionary<string, object?>
        {
            ["x-queue-type"] = "quorum",
            ["x-delivery-limit"] = deliveryLimit,
            ["x-dead-letter-exchange"] = "",
            ["x-dead-letter-routing-key"] = $"{queue}.dlq",
        });
    await ch.QueueBindAsync(queue, exchange, routingKey);

    // Các queue chờ: hết TTL thì quay về queue chính
    for (var i = 0; i < delays.Length; i++)
    {
        await ch.QueueDeclareAsync($"{queue}.retry.{i + 1}", durable: true, exclusive: false, autoDelete: false,
            arguments: new Dictionary<string, object?>
            {
                ["x-queue-type"] = "quorum",
                ["x-message-ttl"] = (int)delays[i].TotalMilliseconds,
                ["x-dead-letter-exchange"] = "",
                ["x-dead-letter-routing-key"] = queue,
            });
    }
}

await DeclareWithRetryAsync(channel, "shipping.sales-order-paid", "sales.events", "order.paid",
    [TimeSpan.FromSeconds(10), TimeSpan.FromMinutes(1), TimeSpan.FromMinutes(10)]);
```

> Ở đây dùng argument vì giá trị **khác nhau theo từng queue** (routing key của DLQ, TTL). Nếu hạ tầng quản lý topology, có thể sinh mỗi queue một policy tương ứng thay cho argument ([bài 4](04-queues.md)).

**Java (Spring AMQP)**

```java
@Bean
Declarables shippingOrderPaidTopology() {
    String q = "shipping.sales-order-paid";
    long[] delaysMs = {10_000, 60_000, 600_000};

    var list = new ArrayList<Declarable>();
    list.add(QueueBuilder.durable(q + ".dlq").quorum().build());

    Queue main = QueueBuilder.durable(q).quorum()
            .deliveryLimit(10)
            .deadLetterExchange("")
            .deadLetterRoutingKey(q + ".dlq")
            .build();
    list.add(main);
    list.add(BindingBuilder.bind(main).to(new TopicExchange("sales.events")).with("order.paid"));

    for (int i = 0; i < delaysMs.length; i++) {
        list.add(QueueBuilder.durable(q + ".retry." + (i + 1)).quorum()
                .ttl((int) delaysMs[i])
                .deadLetterExchange("")
                .deadLetterRoutingKey(q)
                .build());
    }
    return new Declarables(list);
}
```

### Retry router

Consumer bắt lỗi tạm thời, gọi router để chuyển message sang mức retry kế tiếp (hoặc DLQ), rồi ack bản gốc.

**C#**

```csharp
public sealed class RetryRouter(IChannel publishChannel, int maxRetries, ILogger<RetryRouter> log)
{
    // publishChannel: channel riêng, bật publisher confirm tracking (bài 5)

    public async Task RetryAsync(BasicDeliverEventArgs ea, string queue, Exception error, CancellationToken ct)
    {
        var retryCount = ReadInt(ea.BasicProperties.Headers, "x-retry-count") + 1;
        var target = retryCount <= maxRetries ? $"{queue}.retry.{retryCount}" : $"{queue}.dlq";
        await ForwardAsync(ea, target, retryCount, error, ct);
        log.LogWarning("Message {Id} lỗi lần {Count}, chuyển tới {Target}", ea.BasicProperties.MessageId, retryCount, target);
    }

    public Task ParkAsync(BasicDeliverEventArgs ea, string queue, Exception error, CancellationToken ct) =>
        ForwardAsync(ea, $"{queue}.dlq", ReadInt(ea.BasicProperties.Headers, "x-retry-count"), error, ct);

    private async Task ForwardAsync(BasicDeliverEventArgs ea, string target, int retryCount, Exception error, CancellationToken ct)
    {
        var props = new BasicProperties(ea.BasicProperties)          // giữ MessageId, ContentType, CorrelationId...
        {
            Headers = new Dictionary<string, object?>(ea.BasicProperties.Headers ?? new Dictionary<string, object?>()),
            DeliveryMode = DeliveryModes.Persistent,
        };
        props.Headers["x-retry-count"] = retryCount;
        props.Headers["x-exception-type"] = error.GetType().Name;
        props.Headers["x-exception-message"] = Truncate(error.Message, 500);
        props.Headers["x-original-exchange"] = ea.Exchange;
        props.Headers["x-original-routing-key"] = ea.RoutingKey;

        // default exchange: routing key = tên queue đích; await = chờ confirm (ném PublishException nếu nack/return)
        await publishChannel.BasicPublishAsync("", target, mandatory: true, props, ea.Body, ct);
    }

    private static int ReadInt(IDictionary<string, object?>? headers, string key) =>
        headers is not null && headers.TryGetValue(key, out var v) && v is not null ? Convert.ToInt32(v) : 0;

    private static string Truncate(string s, int max) => s.Length <= max ? s : s[..max];
}
```

Trong consumer của [bài 6](06-reliable-consuming.md), thay nhánh `catch` bằng:

```csharp
catch (Exception ex) when (ex is PermanentMessageException or JsonException or InvalidAddressException)
{
    await router.ParkAsync(ea, Queue, ex, CancellationToken.None);         // lỗi vĩnh viễn: thẳng vào DLQ
    await _channel!.BasicAckAsync(ea.DeliveryTag, multiple: false);
}
catch (Exception ex)
{
    try
    {
        await router.RetryAsync(ea, Queue, ex, CancellationToken.None);    // lỗi tạm thời: sang mức retry kế
        await _channel!.BasicAckAsync(ea.DeliveryTag, multiple: false);
    }
    catch (Exception routeEx)
    {
        log.LogError(routeEx, "Không chuyển được message sang retry, trả lại queue");
        await _channel!.BasicNackAsync(ea.DeliveryTag, multiple: false, requeue: true);   // delivery-limit là chốt chặn
    }
}
```

> ⚠️ Header kiểu chuỗi do client gửi đi sẽ được nhận lại dưới dạng **`byte[]`** ở client .NET (AMQP lưu chuỗi dạng "long string"). Đọc header chuỗi phải `Encoding.UTF8.GetString((byte[])value)`. Header số nguyên thì nhận lại là số (`int`/`long`), nên dùng `Convert.ToInt32` như trên.

**Java (amqp-client)**: ý tưởng tương tự:

```java
void retry(Channel publishChannel, Delivery d, String queue, Exception error, int maxRetries) throws Exception {
    Map<String, Object> headers = new HashMap<>(
        Optional.ofNullable(d.getProperties().getHeaders()).orElse(Map.of()));
    int count = headers.get("x-retry-count") instanceof Number n ? n.intValue() + 1 : 1;
    String target = count <= maxRetries ? queue + ".retry." + count : queue + ".dlq";

    headers.put("x-retry-count", count);
    headers.put("x-exception-type", error.getClass().getSimpleName());
    headers.put("x-exception-message", truncate(String.valueOf(error.getMessage()), 500));
    headers.put("x-original-routing-key", d.getEnvelope().getRoutingKey());

    var props = d.getProperties().builder().headers(headers).deliveryMode(2).build();
    publishChannel.basicPublish("", target, true, props, d.getBody());
    publishChannel.waitForConfirmsOrDie(5_000);              // publishChannel đã confirmSelect()
}
```

(Bên Java, header chuỗi nhận lại có kiểu `LongString`; gọi `toString()` để lấy chuỗi.)

### Spring AMQP: retry trong process + đưa vào DLQ

Spring có sẵn retry **trong process** (giữ message, thử lại với backoff) và "recoverer" chạy khi hết lượt:

```java
@Bean
SimpleRabbitListenerContainerFactory rabbitListenerContainerFactory(
        SimpleRabbitListenerContainerFactoryConfigurer configurer, ConnectionFactory cf, RabbitTemplate template) {
    var factory = new SimpleRabbitListenerContainerFactory();
    configurer.configure(factory, cf);
    factory.setAdviceChain(RetryInterceptorBuilder.stateless()
            .maxAttempts(3)                                     // 1 lần đầu + 2 lần thử lại
            .backOffOptions(500, 2.0, 2_000)                    // 500ms, 1s (tối đa 2s)
            .recoverer(new RepublishMessageRecoverer(template)) // hết lượt → publish sang nơi khác, kèm header lỗi
            .build());
    return factory;
}
```

`RepublishMessageRecoverer(template)` (không chỉ định exchange) publish lại vào **default exchange** với routing key `error.<routing key gốc>`; nên dùng constructor `RepublishMessageRecoverer(template, exchange, routingKey)` để chỉ đích cụ thể. Nó tự thêm header `x-exception-message`, `x-exception-stacktrace`, `x-original-exchange`, `x-original-routingKey`.

Muốn delay dài theo các mức như mục 3, thay recoverer bằng một recoverer tự viết gọi logic `retry(...)` ở trên (publish sang `Q.retry.n`). Spring Boot cũng có cấu hình nhanh `spring.rabbitmq.listener.simple.retry.*` (enabled, max-attempts, initial-interval, multiplier); khi hết lượt mà không có recoverer, message bị reject và đi theo DLX của queue.

> 💡 Spring Boot 4 / Spring AMQP 4 có thay đổi về hạ tầng retry; các ví dụ trên dùng API của Spring Boot 3 / Spring AMQP 3. Kiểm tra tài liệu phiên bản bạn dùng.

> ☕ **So với Java:** Spring cho retry trong process và đưa vào DLQ chỉ bằng vài dòng cấu hình. Bên .NET với RabbitMQ.Client thuần, bạn tự viết như `RetryRouter`; retry trong process ngắn có thể dùng **Polly** (`ResiliencePipeline` với `AddRetry`). MassTransit có sẵn cả retry trong process (`UseMessageRetry`) lẫn retry có delay (`UseDelayedRedelivery`) ([bài 11](11-dotnet-client-masstransit.md)).

---

## 🛒 Áp dụng vào bookstore: `ShippingService`

| Kết quả gọi API hãng vận chuyển | Loại lỗi | Xử lý |
|---|---|---|
| `201 Created` | Thành công | Lưu mã vận đơn (idempotent theo `orderId`), ack |
| `409 Conflict` (đã có vận đơn cho đơn này) | Trùng | Coi như thành công, ack |
| `503`, `429`, timeout | Tạm thời | Polly thử lại 2 lần trong 1 giây; vẫn lỗi → `retry.1` (10 s) → `retry.2` (1 m) → `retry.3` (10 m) → DLQ |
| `400` (địa chỉ sai, thiếu số điện thoại) | Vĩnh viễn | Thẳng vào DLQ, kèm `x-exception-message`; tạo ticket cho CSKH liên hệ khách |
| `NullReferenceException` (bug) | Lập trình | Vào DLQ sau hết lượt retry; sửa code, deploy, replay |

Dòng thời gian khi hãng vận chuyển sập 4 phút:

```
00:00  message đến, gọi API → 503, Polly thử 2 lần → vẫn 503 → retry.1
00:10  quay lại, 503 → retry.2
01:10  quay lại, 503 → retry.3
11:10  quay lại, API đã hồi phục từ 04:00 → 201 ✅  (chậm 11 phút, nhưng không mất đơn, không cần người can thiệp)
```

Nếu muốn nhanh hơn, giảm mức delay (10 s → 30 s → 2 m). Đây là đánh đổi giữa độ trễ và việc "dội bom" một dịch vụ đang hồi phục.

Vận hành:
- Cảnh báo `shipping.sales-order-paid.dlq` > 0 gửi cho team Shipping; cảnh báo `retry.3` tăng nhanh nghĩa là đối tác sập kéo dài.
- Runbook replay: sửa nguyên nhân → dùng **Move messages** từ `.dlq` về queue chính (hoặc script xóa `x-retry-count` rồi publish lại) → theo dõi DLQ về 0.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Requeue ngay cho lỗi tạm thời | Vòng lặp nóng, "dội bom" dịch vụ đang lỗi | Retry có delay qua queue TTL |
| Retry vô hạn | Message lỗi vĩnh viễn chạy mãi, che lỗi thật | Giới hạn số lần, hết lượt → DLQ |
| Retry cả lỗi vĩnh viễn (400, JSON sai) | Phí tài nguyên, chậm phát hiện | Phân loại: lỗi vĩnh viễn thẳng vào DLQ |
| Retry quay về qua exchange gốc | Các subscriber khác nhận thêm bản | Quay về đúng queue qua default exchange |
| TTL theo message khác nhau trong một retry queue | Message kẹt sau message TTL dài | Mỗi mức delay một queue, TTL theo queue |
| Ack bản gốc trước khi publish sang retry/DLQ được confirm | Mất message nếu publish lỗi | Publish (có confirm) → ack |
| Không đặt `dead-letter-routing-key` riêng | Không biết message chết của queue nào | DLQ riêng cho mỗi queue |
| DLQ không ai theo dõi | Đơn hàng "chết" âm thầm hàng tuần | Cảnh báo DLQ > 0, có người sở hữu, có runbook replay |
| Retry trong process với delay dài (phút) | Giữ consumer, vướng consumer timeout | Delay dài dùng queue TTL |
| Đọc header chuỗi ở .NET như `string` | Ép kiểu lỗi (nhận `byte[]`) | `Encoding.UTF8.GetString((byte[])v)` |

---

## 💼 Câu hỏi phỏng vấn

**1. Message bị dead-letter trong những trường hợp nào?**
<details><summary>Đáp án</summary>

Bị nack/reject với `requeue = false`; hết TTL; queue vượt giới hạn độ dài (drop-head hoặc reject-publish-dlx); quorum queue vượt delivery-limit. Queue phải có DLX, nếu không message bị bỏ. Broker thêm header `x-death` ghi queue, lý do, số lần, thời điểm.
</details>

**2. Làm retry có delay trong RabbitMQ thế nào khi không dùng plugin?**
<details><summary>Đáp án</summary>

Dùng queue chờ có TTL theo queue và DLX trỏ về queue chính (thường qua default exchange với routing key = tên queue chính). Consumer gặp lỗi tạm thời thì publish message sang queue chờ (có confirm) rồi ack bản gốc; hết TTL, message tự quay về queue chính. Nhiều mức delay thì mỗi mức một queue. Đếm số lần bằng header để biết khi nào chuyển vào DLQ.
</details>

**3. Vì sao không dùng một retry queue với TTL theo message khác nhau cho các mức delay?**
<details><summary>Đáp án</summary>

Message hết hạn chỉ bị loại khi ở đầu queue. Message delay 10 giây nằm sau message delay 10 phút sẽ phải chờ 10 phút. Mỗi mức delay một queue với TTL theo queue thì mọi message trong queue có cùng thời hạn, hết hạn đúng thứ tự.
</details>

**4. Vì sao retry nên quay về queue chính qua default exchange thay vì exchange gốc?**
<details><summary>Đáp án</summary>

Exchange gốc (topic/fanout) sẽ định tuyến lại message tới mọi queue đã bind, nên các subscriber khác (đã xử lý thành công) nhận thêm một bản. Default exchange với routing key = tên queue đưa message về đúng một queue cần retry.
</details>

**5. Plugin delayed message exchange có nhược điểm gì?**
<details><summary>Đáp án</summary>

Message đang chờ được lưu trên một node, không được nhân bản, nên mất node có thể mất message chờ; không phù hợp khối lượng lớn hoặc delay rất dài; là plugin ngoài cần cài và theo dõi tương thích phiên bản. Với hệ thống cần độ bền cao, queue TTL + DLX (quorum) an toàn hơn.
</details>

**6. DLQ cần được vận hành thế nào?**
<details><summary>Đáp án</summary>

Có người sở hữu; cảnh báo khi có message; message mang đủ thông tin lỗi (loại exception, thông điệp, exchange/routing key gốc, số lần retry); có công cụ và runbook để xem, sửa nguyên nhân, replay về queue chính (consumer idempotent nên replay an toàn), hoặc loại bỏ có ghi nhận.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Tạo queue có DLX, nack một message với `requeue = false`, xem header `x-death` và `x-first-death-*` trên Management UI.
2. Tạo topology retry 3 mức (5 s, 15 s, 30 s cho dễ quan sát) bằng code C# hoặc Spring `Declarables`.

**Trung bình**
3. Viết consumer giả lập API lỗi `503` trong 40 giây đầu rồi hồi phục. Gửi 10 message, xác nhận tất cả được xử lý thành công sau khoảng 50 giây và không message nào vào DLQ.
4. Gửi một message mà consumer ném `InvalidAddressException`: nó phải vào DLQ ngay, kèm header lỗi; các message khác không bị ảnh hưởng.

**Nâng cao**
5. Viết công cụ replay (C# hoặc Java): đọc N message từ `Q.dlq`, xóa `x-retry-count`, publish về `Q` (có confirm), ack khỏi DLQ. Có chế độ `--dry-run` chỉ in ra.
6. Spring: viết `MessageRecoverer` tùy biến chuyển message sang `Q.retry.n` theo header đếm, thay cho `RepublishMessageRecoverer`, kết hợp với retry trong process 2 lần.

---

## 🔗 Tài liệu tham khảo

- [RabbitMQ: Dead Letter Exchanges](https://www.rabbitmq.com/docs/dlx)
- [RabbitMQ: TTL](https://www.rabbitmq.com/docs/ttl) · [Quorum Queues: poison message handling, at-least-once dead lettering](https://www.rabbitmq.com/docs/quorum-queues)
- [rabbitmq-delayed-message-exchange plugin](https://github.com/rabbitmq/rabbitmq-delayed-message-exchange)
- [Spring AMQP: Retry and message recovery](https://docs.spring.io/spring-amqp/reference/amqp/resilience-recovering-from-errors-and-broker-failures.html)
- [Polly: Retry strategy](https://www.pollydocs.org/strategies/retry.html) · [MassTransit: Exceptions & Redelivery](https://masstransit.io/documentation/concepts/exceptions)
- Gregor Hohpe, Bobby Woolf: *Enterprise Integration Patterns*: Dead Letter Channel, Invalid Message Channel
- Liên quan trong repo: [Bài 4: Queue](04-queues.md) · [Bài 5](05-reliable-publishing.md) · [Bài 6](06-reliable-consuming.md)
