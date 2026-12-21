# Bài 8: Các mẫu messaging

> Chuyên đề: RabbitMQ · [← Bài trước](07-retry-dead-letter.md) · [Roadmap](ROADMAP.md) · [Bài sau →](09-message-design.md)

> **Bối cảnh:** Đến đây bookstore đã có sự kiện tin cậy giữa các service. Nhưng mỗi nhu cầu mới lại làm team phân vân: tạo hóa đơn PDF cho 5.000 đơn cuối tháng thì chia việc thế nào? Trang thanh toán cần **phí ship** từ `ShippingService` ngay lập tức: gọi HTTP hay gửi qua RabbitMQ? Muốn lấy báo giá từ **ba** hãng vận chuyển rồi chọn rẻ nhất thì sao? Email quảng cáo gửi hàng loạt làm email xác nhận đơn bị chậm thì xử lý ra sao? Mỗi câu hỏi tương ứng với một **mẫu messaging** đã có tên trong *Enterprise Integration Patterns*. Bài này đi qua các mẫu hay dùng nhất với RabbitMQ.

## 🎯 Mục tiêu

- Nhận ra và cài được các mẫu: **work queue (competing consumers)**, **publish/subscribe**, **request/reply (RPC)**, **scatter-gather**, **claim check**, **tách queue theo mức ưu tiên**.
- Dùng **direct reply-to** cho RPC qua RabbitMQ ở cả C# và Java (Spring).
- Biết khi nào **không** nên dùng RPC qua broker.
- Có bảng tra: nhu cầu → mẫu → cấu hình RabbitMQ.

## 🧰 Chuẩn bị

- Exchange ([bài 3](03-exchanges-routing.md)), queue ([bài 4](04-queues.md)), prefetch và idempotent ([bài 6](06-reliable-consuming.md)).

---

## 📚 Các mẫu

### 1. Work queue (competing consumers)

**Vấn đề:** nhiều việc nặng, độc lập, cần chia cho nhiều worker và scale theo tải.

```
Producer ──▶ invoice.generate (queue) ──▶ Worker 1 ┐
                                       ──▶ Worker 2 ├─ mỗi việc chỉ một worker làm
                                       ──▶ Worker 3 ┘
```

Cấu hình then chốt:
- **Một queue**, nhiều consumer.
- **Prefetch nhỏ** (1–5) vì mỗi việc lâu và không đều ([bài 6](06-reliable-consuming.md)), để việc được chia đều.
- Ack sau khi làm xong; việc **idempotent** (tạo lại PDF cho cùng một hóa đơn ghi đè cùng một file).
- Scale bằng cách thêm worker; với Kubernetes có thể tự scale theo độ dài queue (KEDA RabbitMQ scaler).

### 2. Publish/subscribe

**Vấn đề:** một sự kiện, nhiều bên quan tâm, mỗi bên xử lý độc lập.

Đã học ở [bài 1](01-broker-amqp-fundamentals.md) và [bài 3](03-exchanges-routing.md): exchange topic/fanout, **mỗi subscriber một queue**; trong mỗi queue lại có thể có nhiều consumer cạnh tranh (kết hợp với mẫu 1).

```
                      ┌──▶ notification.sales-order-placed ──▶ 2 instance NotificationService (cạnh tranh)
sales.events ─────────┼──▶ loyalty.sales-order-placed      ──▶ 3 instance LoyaltyService (cạnh tranh)
   order.placed       └──▶ analytics.orders                ──▶ 1 instance AnalyticsService
```

### 3. Request/reply (RPC qua broker)

**Vấn đề:** cần **kết quả** từ service khác, nhưng muốn đi qua broker (cân bằng tải tự nhiên, service gọi không cần biết địa chỉ service bị gọi).

Hai property chuẩn của AMQP:
- **`reply_to`**: tên queue mà bên trả lời sẽ gửi kết quả về.
- **`correlation_id`**: ID để bên gọi ghép câu trả lời với câu hỏi.

```mermaid
sequenceDiagram
    participant C as Checkout (client)
    participant X as bookstore.rpc (direct)
    participant S as ShippingQuote (server)
    C->>X: publish key=shipping.quote, reply_to=amq.rabbitmq.reply-to, correlation_id=abc
    X->>S: queue shipping.quote
    S->>S: tính phí
    S->>C: publish (default exchange) tới reply_to, correlation_id=abc
    Note over C: ghép abc → hoàn thành Task / Future
```

**Direct reply-to**: thay vì mỗi client tạo một queue trả lời, client dùng **pseudo-queue `amq.rabbitmq.reply-to`**. Broker gửi câu trả lời thẳng về channel của client, không tạo queue thật. Quy tắc:
- Client phải **consume** `amq.rabbitmq.reply-to` ở chế độ **no-ack** (autoAck) **trên cùng channel** sẽ dùng để publish request, và phải bắt đầu consume **trước** khi publish.
- Nếu client mất kết nối trước khi câu trả lời về, câu trả lời bị bỏ.

**Timeout là bắt buộc:**
- Bên gọi chờ có giới hạn (ví dụ 2–3 giây), hết giờ thì báo lỗi/dùng giá trị dự phòng.
- Đặt `expiration` cho request bằng đúng timeout: request đã quá hạn (bên gọi bỏ cuộc rồi) sẽ bị broker loại, server không phí công xử lý.

> ⚠️ **RPC qua broker vẫn là gọi đồng bộ**: bên gọi chờ, và nếu không có server nào sống thì vẫn lỗi (chỉ là lỗi timeout thay vì connection refused). Nó **không** mang lại tách rời về thời gian như sự kiện. Với hầu hết trường hợp "cần kết quả ngay", **HTTP/gRPC đơn giản hơn**: dễ debug, có sẵn công cụ (tracing, retry, circuit breaker, OpenAPI). Chỉ chọn RPC qua RabbitMQ khi đã có hạ tầng RabbitMQ và có lý do cụ thể: worker nằm sau tường lửa chỉ mở kết nối ra ngoài, cần cân bằng tải theo độ bận thực (prefetch 1), hoặc muốn hàng đợi hấp thụ đỉnh tải với timeout dài.

### 4. Scatter-gather

**Vấn đề:** hỏi **nhiều** bên cùng lúc, gom câu trả lời trong một khoảng thời gian, rồi chọn/tổng hợp.

```
                                      ┌──▶ quote.ghn   ──▶ GHN adapter   ──┐
Checkout ── publish (fanout) ─────────┼──▶ quote.ghtk  ──▶ GHTK adapter  ──┼──▶ reply queue của Checkout
 reply_to = queue tạm của Checkout    └──▶ quote.vtp   ──▶ VTP adapter   ──┘
                                      gom trong 1,5 giây, chọn giá rẻ nhất trong các câu trả lời đã có
```

- Gửi một request vào exchange **fanout** (hoặc topic), mỗi bên trả lời một queue riêng.
- Bên gọi dùng một queue trả lời (direct reply-to hoặc queue exclusive), gom các câu trả lời có cùng `correlation_id` cho tới khi **đủ số** hoặc **hết thời gian**.
- Thiết kế cho trường hợp thiếu câu trả lời: hãng nào chậm thì bỏ qua.

### 5. Claim check

**Vấn đề:** payload lớn (PDF hóa đơn, ảnh bìa, file import 20 MB) không nên đi qua broker ([bài 1](01-broker-amqp-fundamentals.md)): tốn RAM, chậm cả queue.

**Cách làm:** lưu payload vào object storage (S3, MinIO, Azure Blob), message chỉ mang **tham chiếu** ("phiếu gửi đồ"):

```json
{ "invoiceId": 88123, "orderId": 1042, "pdf": { "bucket": "invoices", "key": "2026/12/88123.pdf", "sha256": "9b1c..." } }
```

- Consumer tải payload khi cần. Đặt quyền đọc phù hợp (URL ký có hạn, hoặc consumer tự có quyền đọc bucket).
- Vòng đời payload: ai xóa và khi nào (lifecycle rule của bucket, ví dụ 30 ngày).

### 6. Tách queue theo mức ưu tiên

**Vấn đề:** chiến dịch email quảng cáo đẩy 200.000 message vào queue email, email **xác nhận đơn hàng** phải xếp hàng sau đó.

Hai cách:

| | Priority queue ([bài 4](04-queues.md)) | **Hai queue riêng** (khuyến nghị) |
|---|---|---|
| Cách làm | Một queue, message có `priority` | `email.transactional` và `email.marketing`, consumer riêng |
| Ưu tiên được đảm bảo | Phụ thuộc prefetch và tồn đọng | Rõ ràng: mỗi queue có consumer và tài nguyên riêng |
| Theo dõi, cảnh báo, scale | Chung | Riêng biệt (marketing dồn cũng không sao; transactional dồn là sự cố) |

### 7. Các mẫu liên quan khác (gặp ở bài sau)

| Mẫu | Ý tưởng | Bài |
|---|---|---|
| **Dead letter channel / parking lot** | Nơi chứa message không xử lý được | [7](07-retry-dead-letter.md) |
| **Idempotent consumer / inbox** | Xử lý trùng an toàn | [6](06-reliable-consuming.md), [12](12-outbox-inbox.md) |
| **Transactional outbox** | Ghi DB và publish nhất quán | [12](12-outbox-inbox.md) |
| **Competing consumers có thứ tự theo khóa** | Consistent hash exchange + single active consumer | [3](03-exchanges-routing.md), [4](04-queues.md) |
| **Saga (choreography)** | Chuỗi bước giữa nhiều service bằng sự kiện, có bước bù trừ | [17](17-case-study-bookstore.md) |

---

## 💻 Code

### Work queue: tạo hóa đơn PDF

**Java (consumer, Spring)**

```java
@RabbitListener(queues = "invoice.generate", concurrency = "4")
public void generate(GenerateInvoice cmd) {
    byte[] pdf = renderer.render(invoiceRepository.load(cmd.invoiceId()));
    storage.put("invoices", "%d.pdf".formatted(cmd.invoiceId()), pdf);   // ghi đè cùng key: idempotent
}
```

```yaml
spring.rabbitmq.listener.simple.prefetch: 1    # việc nặng: mỗi consumer chỉ giữ 1 message
```

**C# (producer)**: gửi command qua exchange `bookstore.commands` (direct) cho từng hóa đơn của tháng, theo lô có confirm ([bài 5](05-reliable-publishing.md)):

```csharp
foreach (var invoiceId in invoiceIds)
{
    var props = new BasicProperties { DeliveryMode = DeliveryModes.Persistent, MessageId = $"invoice-{invoiceId}-2026-12" };
    pending.Add(channel.BasicPublishAsync("bookstore.commands", "invoice.generate", mandatory: true, props,
        JsonSerializer.SerializeToUtf8Bytes(new GenerateInvoice(invoiceId))));
}
```

`MessageId` sinh **theo nghiệp vụ** (`invoice-{id}-{tháng}`) chứ không phải GUID ngẫu nhiên: chạy lại job tháng 12 lần hai sẽ tạo cùng ID, consumer nhận ra trùng.

### Request/reply với direct reply-to

**C# (client)**

```csharp
public sealed class RpcClient : IAsyncDisposable
{
    private const string ReplyTo = "amq.rabbitmq.reply-to";
    private readonly IChannel _channel;
    private readonly ConcurrentDictionary<string, TaskCompletionSource<ReadOnlyMemory<byte>>> _pending = new();
    private readonly SemaphoreSlim _publishLock = new(1, 1);

    private RpcClient(IChannel channel) => _channel = channel;

    public static async Task<RpcClient> CreateAsync(IConnection connection, CancellationToken ct = default)
    {
        var channel = await connection.CreateChannelAsync(cancellationToken: ct);
        var client = new RpcClient(channel);

        var consumer = new AsyncEventingBasicConsumer(channel);
        consumer.ReceivedAsync += (_, ea) =>
        {
            if (ea.BasicProperties.CorrelationId is { } id && client._pending.TryRemove(id, out var tcs))
                tcs.TrySetResult(ea.Body.ToArray());          // copy: Body chỉ hợp lệ trong handler
            return Task.CompletedTask;
        };
        // phải consume TRƯỚC khi publish, chế độ autoAck, trên cùng channel
        await channel.BasicConsumeAsync(ReplyTo, autoAck: true, consumer, ct);
        return client;
    }

    public async Task<TResponse> CallAsync<TRequest, TResponse>(string routingKey, TRequest request,
                                                               TimeSpan timeout, CancellationToken ct = default)
    {
        var correlationId = Guid.NewGuid().ToString("N");
        var tcs = new TaskCompletionSource<ReadOnlyMemory<byte>>(TaskCreationOptions.RunContinuationsAsynchronously);
        _pending[correlationId] = tcs;

        var props = new BasicProperties
        {
            CorrelationId = correlationId,
            ReplyTo = ReplyTo,
            ContentType = "application/json",
            Expiration = ((long)timeout.TotalMilliseconds).ToString(),   // request quá hạn thì broker bỏ
        };

        try
        {
            await _publishLock.WaitAsync(ct);
            try { await _channel.BasicPublishAsync("bookstore.rpc", routingKey, mandatory: false, props,
                      JsonSerializer.SerializeToUtf8Bytes(request), ct); }
            finally { _publishLock.Release(); }

            var body = await tcs.Task.WaitAsync(timeout, ct);              // TimeoutException nếu quá giờ
            return JsonSerializer.Deserialize<TResponse>(body.Span)!;
        }
        finally { _pending.TryRemove(correlationId, out _); }
    }

    public async ValueTask DisposeAsync() => await _channel.CloseAsync();
}

// Dùng trong trang thanh toán
var quote = await rpc.CallAsync<QuoteRequest, ShippingQuote>("shipping.quote",
    new QuoteRequest(ProvinceCode: "HN", WeightGrams: 1500), TimeSpan.FromSeconds(2));
```

**Java (server, amqp-client)**

```java
channel.queueDeclare("shipping.quote", true, false, false, Map.of("x-queue-type", "quorum"));
channel.queueBind("shipping.quote", "bookstore.rpc", "shipping.quote");
channel.basicQos(1);

DeliverCallback onRequest = (tag, d) -> {
    var reply = new AMQP.BasicProperties.Builder()
        .correlationId(d.getProperties().getCorrelationId())
        .contentType("application/json")
        .build();
    try {
        QuoteRequest req = json.readValue(d.getBody(), QuoteRequest.class);
        byte[] body = json.writeValueAsBytes(calculator.quote(req));
        channel.basicPublish("", d.getProperties().getReplyTo(), reply, body);   // default exchange → reply_to
    } finally {
        channel.basicAck(d.getEnvelope().getDeliveryTag(), false);
    }
};
channel.basicConsume("shipping.quote", false, onRequest, tag -> {});
```

**Java (Spring)**: cả hai phía gọn hơn nhiều:

```java
// Server: giá trị trả về được gửi tự động tới reply_to, kèm correlation_id
@RabbitListener(queues = "shipping.quote")
public ShippingQuote quote(QuoteRequest request) {
    return calculator.quote(request);
}

// Client: RabbitTemplate dùng direct reply-to mặc định
ShippingQuote quote = rabbitTemplate.convertSendAndReceiveAsType(
        "bookstore.rpc", "shipping.quote", new QuoteRequest("HN", 1500),
        new ParameterizedTypeReference<ShippingQuote>() {});
if (quote == null) throw new QuoteTimeoutException();       // null = hết reply-timeout
```

```yaml
spring.rabbitmq.template.reply-timeout: 2s
```

### Scatter-gather: báo giá từ nhiều hãng

**C#** (phần gom kết quả; queue trả lời là queue exclusive riêng của instance Checkout):

```csharp
public async Task<IReadOnlyList<CarrierQuote>> GatherQuotesAsync(QuoteRequest req, TimeSpan window, int expected, CancellationToken ct)
{
    var correlationId = Guid.NewGuid().ToString("N");
    var replies = Channel.CreateUnbounded<CarrierQuote>();       // System.Threading.Channels
    _gatherers[correlationId] = replies.Writer;                  // consumer của reply queue ghi vào đây theo correlation_id

    try
    {
        var props = new BasicProperties { CorrelationId = correlationId, ReplyTo = _replyQueue,
                                          Expiration = ((long)window.TotalMilliseconds).ToString() };
        await PublishAsync("shipping.quote-requests", routingKey: "", props, req, ct);   // fanout tới mọi hãng

        var results = new List<CarrierQuote>();
        using var cts = CancellationTokenSource.CreateLinkedTokenSource(ct);
        cts.CancelAfter(window);
        try
        {
            while (results.Count < expected && await replies.Reader.WaitToReadAsync(cts.Token))
                while (replies.Reader.TryRead(out var q)) results.Add(q);
        }
        catch (OperationCanceledException) when (!ct.IsCancellationRequested) { /* hết thời gian: dùng những gì đã có */ }
        return results;
    }
    finally { _gatherers.TryRemove(correlationId, out _); }
}

// var best = (await GatherQuotesAsync(req, TimeSpan.FromSeconds(1.5), expected: 3, ct)).MinBy(q => q.Fee);
```

---

## 🛒 Áp dụng vào bookstore: chọn mẫu cho từng nhu cầu

| Nhu cầu | Mẫu | Cấu hình RabbitMQ | Ghi chú |
|---|---|---|---|
| Tạo 5.000 hóa đơn PDF cuối tháng | Work queue | `bookstore.commands` → `invoice.generate`, prefetch 1, nhiều worker | `MessageId` theo nghiệp vụ để chạy lại an toàn |
| Báo cho nhiều service khi có đơn | Publish/subscribe | `sales.events` (topic), mỗi service một queue | Mẫu chủ đạo của hệ thống |
| Phí ship cho trang thanh toán | **HTTP/gRPC** (ưu tiên) hoặc RPC qua broker | `bookstore.rpc` → `shipping.quote`, direct reply-to, timeout 2 s | Chọn RPC qua broker chỉ khi có lý do cụ thể (mục 3) |
| Báo giá từ ba hãng, chọn rẻ nhất | Scatter-gather | fanout `shipping.quote-requests`, mỗi hãng một queue, gom trong 1,5 s | Thiếu câu trả lời thì bỏ qua hãng đó |
| Gửi PDF hóa đơn cho email service | Claim check | Message chứa `bucket/key`; PDF ở MinIO/S3 | Không đưa file vào message |
| Email xác nhận đơn bị chậm do email quảng cáo | Tách queue theo mức ưu tiên | `email.transactional`, `email.marketing` riêng consumer | Cảnh báo chỉ đặt chặt cho transactional |
| Xóa cache mọi instance Catalog | Publish/subscribe (broadcast) | fanout + queue exclusive mỗi instance ([bài 3](03-exchanges-routing.md)) | |

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Work queue với prefetch lớn cho việc nặng | Một worker ôm nhiều việc, worker khác rảnh | Prefetch 1–5 |
| Dùng RPC qua broker cho mọi lời gọi đồng bộ | Phức tạp, khó debug, không lợi gì về độ sẵn sàng | HTTP/gRPC; RPC qua broker khi có lý do cụ thể |
| RPC không timeout | Bên gọi treo khi không có server | Timeout + `expiration` cho request |
| Direct reply-to: publish trước rồi mới consume, hoặc consume trên channel khác | Lỗi kênh / không nhận được trả lời | Consume `amq.rabbitmq.reply-to` (autoAck) trên **cùng channel**, **trước** khi publish |
| Mỗi request RPC tạo một queue trả lời mới | Tạo/xóa queue liên tục, broker quá tải | Direct reply-to hoặc một queue trả lời cho mỗi instance |
| Scatter-gather chờ đủ mọi câu trả lời | Một bên chậm làm cả request chậm | Gom theo cửa sổ thời gian, chấp nhận thiếu |
| Gửi file lớn trong message | RAM broker tăng, queue chậm | Claim check |
| Một queue cho cả việc khẩn và việc hàng loạt | Việc khẩn bị chặn sau việc hàng loạt | Tách queue |

---

## 💼 Câu hỏi phỏng vấn

**1. Competing consumers và publish/subscribe khác nhau thế nào? Kết hợp ra sao?**
<details><summary>Đáp án</summary>

Competing consumers: nhiều consumer đọc một queue, mỗi message chỉ một consumer xử lý; dùng để chia việc và scale. Publish/subscribe: exchange copy message vào nhiều queue, mỗi subscriber nhận một bản. Kết hợp: mỗi service subscriber có một queue, và nhiều instance của service đó cạnh tranh trên queue của mình.
</details>

**2. Cài request/reply qua RabbitMQ thế nào? Direct reply-to là gì?**
<details><summary>Đáp án</summary>

Request mang `reply_to` (queue trả lời) và `correlation_id`; server xử lý rồi publish kết quả qua default exchange tới `reply_to` kèm cùng `correlation_id`; client ghép theo `correlation_id`. Direct reply-to là pseudo-queue `amq.rabbitmq.reply-to`: client consume nó (no-ack, trên cùng channel, trước khi publish), broker gửi trả lời thẳng về channel đó mà không tạo queue thật.
</details>

**3. Khi nào nên và không nên dùng RPC qua message broker?**
<details><summary>Đáp án</summary>

Không nên khi HTTP/gRPC đáp ứng được: RPC qua broker vẫn đồng bộ, không tách rời thời gian, khó debug hơn. Có thể dùng khi đã có RabbitMQ và cần: worker chỉ mở kết nối ra ngoài (sau tường lửa), cân bằng tải theo độ bận thực bằng prefetch, hấp thụ đỉnh tải. Luôn có timeout và expiration cho request.
</details>

**4. Scatter-gather là gì? Cần lưu ý gì?**
<details><summary>Đáp án</summary>

Gửi một request tới nhiều bên (qua fanout/topic), gom các câu trả lời theo `correlation_id` vào một queue trả lời, kết thúc khi đủ số câu trả lời hoặc hết thời gian, rồi tổng hợp/chọn. Cần thiết kế cho trường hợp thiếu hoặc trả lời muộn (bỏ qua), đặt expiration cho request, và giới hạn thời gian chờ.
</details>

**5. Claim check là gì, giải quyết vấn đề gì?**
<details><summary>Đáp án</summary>

Lưu payload lớn ở kho bên ngoài (object storage), message chỉ chứa tham chiếu. Tránh làm tốn bộ nhớ broker và chậm queue vì message lớn. Cần quản lý quyền truy cập và vòng đời của payload.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Dựng work queue `invoice.generate` với 3 worker (mỗi việc `Thread.Sleep` ngẫu nhiên 0,5–3 s), so sánh phân bố việc với prefetch 1 và prefetch 50.
2. Cài RPC `shipping.quote` bằng Spring (server + client), đặt `reply-timeout` 2 s; tắt server và quan sát client nhận `null`.

**Trung bình**
3. Cài `RpcClient` C# như bài, gọi server Java. Đo độ trễ trung bình của 1.000 lời gọi tuần tự; so với một endpoint HTTP làm cùng việc.
4. Cài claim check cho hóa đơn: worker lưu PDF vào MinIO (chạy bằng Docker), publish `invoice.generated` chứa `bucket/key`; email service tải file và đính kèm.

**Nâng cao**
5. Cài scatter-gather báo giá 3 hãng (3 adapter giả lập với độ trễ 200 ms, 800 ms, 3 s). Với cửa sổ 1,5 s, xác nhận chỉ nhận 2 báo giá và chọn đúng giá rẻ nhất trong số đó.
6. Tách `email` thành `email.transactional` và `email.marketing`. Giả lập chiến dịch 50.000 email marketing và chứng minh email xác nhận đơn vẫn được gửi trong vài giây.

---

## 🔗 Tài liệu tham khảo

- Gregor Hohpe, Bobby Woolf: *Enterprise Integration Patterns* (2003): Competing Consumers, Publish-Subscribe Channel, Request-Reply, Correlation Identifier, Scatter-Gather, Claim Check · [enterpriseintegrationpatterns.com](https://www.enterpriseintegrationpatterns.com/patterns/messaging/)
- [RabbitMQ Tutorials 2 (Work Queues) và 6 (RPC)](https://www.rabbitmq.com/tutorials)
- [RabbitMQ: Direct Reply-to](https://www.rabbitmq.com/docs/direct-reply-to)
- [Spring AMQP: Request/Reply Messaging](https://docs.spring.io/spring-amqp/reference/amqp/request-reply.html)
- [KEDA: RabbitMQ Queue scaler](https://keda.sh/docs/latest/scalers/rabbitmq-queue/)
- Liên quan trong repo: [Bài 3](03-exchanges-routing.md) · [Bài 6](06-reliable-consuming.md) · [Bài 7](07-retry-dead-letter.md) · [Mediator pattern](../06-design-patterns/17-mediator.md)
