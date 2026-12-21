# Bài 6: Consumer tin cậy ⭐

> Chuyên đề: RabbitMQ · [← Bài trước](05-reliable-publishing.md) · [Roadmap](ROADMAP.md) · [Bài sau →](07-retry-dead-letter.md)

> **Bối cảnh:** Sau bài 5, `OrderService` không còn làm mất sự kiện. Nhưng bên phía nhận lại có ba sự cố mới. (1) `LoyaltyService` bị OOM-kill lúc cao điểm, và khi khởi động lại thì **một số khách được cộng điểm hai lần**. (2) Một message có JSON sai định dạng làm `NotificationService` ném exception, message được trả lại queue, giao lại, ném exception... **hàng nghìn lần mỗi giây**, CPU 100%, các email khác không được gửi. (3) Một consumer chậm nhận về **toàn bộ** 80.000 message trong queue vào RAM, trong khi 3 consumer khác ngồi chơi. Bài này về phía consumer: ack đúng lúc, prefetch đúng mức, xử lý trùng và phân loại lỗi.

## 🎯 Mục tiêu

- Dùng đúng **ack / nack / reject** và cờ `requeue`; hiểu điều gì xảy ra khi consumer chết.
- Chọn **prefetch** (QoS) và **concurrency** phù hợp.
- Hiểu ngữ nghĩa **at-least-once** và viết consumer **idempotent** (xử lý trùng an toàn).
- Phân loại lỗi **tạm thời** và **vĩnh viễn**; không bao giờ requeue vô điều kiện.
- Hiểu giới hạn về **thứ tự** message và **consumer timeout**.
- Tắt consumer **êm** (graceful shutdown).

## 🧰 Chuẩn bị

- Publisher tin cậy ở [bài 5](05-reliable-publishing.md), queue quorum ở [bài 4](04-queues.md).
- C#: `BackgroundService` ([ASP.NET Core bài 11](../08-aspnet-core/11-background-messaging.md)), EF Core. Java: Spring Boot, `JdbcTemplate`.

---

## 📚 Lý thuyết

### 1. Ack thủ công và vòng đời một delivery

Mỗi lần broker giao message, nó gắn một **delivery tag** (số tăng dần, **theo channel**). Consumer dùng tag đó để trả lời trên **đúng channel đã nhận**.

| Lệnh | Ý nghĩa | Message đi đâu |
|---|---|---|
| `basic.ack(tag, multiple)` | Đã xử lý xong | Bị xóa khỏi queue |
| `basic.nack(tag, multiple, requeue=true)` | Chưa xử lý được, thử lại | Quay lại queue, sẽ được giao lại (có thể ngay lập tức) |
| `basic.nack(tag, multiple, requeue=false)` | Không xử lý được | **Dead-letter** nếu queue có DLX, nếu không thì **bị bỏ** |
| `basic.reject(tag, requeue)` | Như nack nhưng chỉ một message (có trong AMQP gốc) | Như trên |

- `multiple = true`: áp cho mọi delivery có tag ≤ `tag` chưa trả lời. Tiện cho xử lý theo lô, nhưng dễ ack nhầm khi xử lý song song; mặc định dùng `false`.
- Ack bằng tag trên **channel khác** hoặc ack **hai lần** cùng tag → broker đóng channel với lỗi `PRECONDITION_FAILED - unknown delivery tag`. Các message unacked trên channel đó quay lại queue.

**Consumer chết thì sao?** Khi channel hoặc connection đóng (crash, mất mạng, bị kill), mọi message **chưa ack** của channel đó quay lại queue và được giao cho consumer khác. Message giao lại có cờ **`redelivered = true`**; quorum queue thêm header **`x-delivery-count`** cho biết đã giao bao nhiêu lần.

> ⚠️ `redelivered = true` **không** có nghĩa message đã được xử lý trước đó: có thể consumer trước chết **trước** khi kịp xử lý. Chỉ dùng nó như một gợi ý; chống trùng phải dựa vào `message_id` (mục 4).

### 2. Consumer timeout

Broker có giới hạn thời gian một delivery được phép ở trạng thái unacked: `consumer_timeout`, mặc định **30 phút**. Quá hạn, broker **đóng channel** (`PRECONDITION_FAILED - delivery acknowledgement timed out`), message quay lại queue và được giao lại, thường cho chính job dài đó → vòng lặp.

- Job vài giây/phút: không bị ảnh hưởng.
- Job thật sự dài (xuất báo cáo 45 phút): đừng giữ message suốt thời gian chạy. Ack sớm sau khi **ghi nhận job vào DB** (trạng thái `pending`), rồi chạy job theo DB; hoặc tăng `consumer_timeout` cho queue đó (đặt được theo queue qua policy/argument ở các bản 3.12+) nếu thật sự cần.

### 3. Prefetch (QoS) và concurrency

Mặc định (prefetch = 0, không giới hạn), broker đẩy cho consumer **mọi** message nó có thể nhận. Đó là sự cố (3) ở phần Bối cảnh: một consumer ôm 80.000 message trong RAM, các consumer khác không có gì để làm, và nếu consumer đó chết thì 80.000 message lại quay về queue.

`basic.qos(prefetchCount)`: tối đa N message **chưa ack** trên mỗi consumer. Đủ N thì broker dừng giao tới khi consumer ack bớt.

```
prefetch = 3, hai consumer, queue có 10 message

queue: [4][5][6][7][8][9][10]
C1 đang giữ: [1][2][3]  ── ack 1 ──▶ broker giao 4 cho C1
C2 đang giữ: (chờ)         C2 nhận ngay 4, 5, 6 nếu C1 chưa lấy
```

Chọn prefetch:

| Tình huống | Prefetch gợi ý | Lý do |
|---|---|---|
| Mỗi message xử lý lâu và không đều (tạo PDF, gọi API ngoài chậm) | 1–5 | Chia việc đều giữa consumer; không ôm việc khi đang bận |
| Message xử lý nhanh (ghi DB đơn giản, vài ms) | 20–200 | Giảm thời gian chờ round-trip giữa ack và giao tiếp |
| Xử lý theo lô (gom 100 message rồi ghi DB) | ≥ kích thước lô | Đủ message để tạo lô |

Ước lượng: prefetch ≈ (thời gian round-trip mạng ÷ thời gian xử lý một message) + một chút dư. Bắt đầu với 10–50, đo bằng PerfTest hoặc metric thực, rồi điều chỉnh.

Mặc định của các thư viện khác nhau, nên luôn đặt tường minh:

| | Prefetch mặc định | Concurrency mặc định |
|---|---|---|
| RabbitMQ.Client (.NET) | 0 (không giới hạn) | 1 handler chạy tại một thời điểm trên mỗi channel (`ConsumerDispatchConcurrency = 1`) |
| amqp-client (Java) | 0 (không giới hạn) | Callback của một channel chạy tuần tự |
| Spring AMQP | 250 | 1 consumer mỗi listener container (`concurrency`) |

**Scale consumer** theo hai chiều: nhiều consumer trong một process (concurrency), và nhiều instance của service. Tất cả cùng đọc **một** queue (competing consumers). Lưu ý: concurrency lớn hơn số kết nối DB trong pool chỉ làm các handler chờ nhau.

### 4. At-least-once và consumer idempotent

Với ack thủ công, RabbitMQ đảm bảo **at-least-once**: mỗi message được xử lý **ít nhất một lần**, có thể **nhiều lần**. Bản trùng đến từ:
- Consumer xử lý xong nhưng chết (hoặc mất kết nối) **trước khi ack** → giao lại.
- Producer gửi lại sau khi không nhận được confirm ([bài 5](05-reliable-publishing.md)).
- Relay của outbox gửi lại sau sự cố ([bài 12](12-outbox-inbox.md)).

"Exactly-once" end-to-end qua mạng không tồn tại; cái ta làm được là **at-least-once + xử lý idempotent = hiệu quả như exactly-once**.

Các kỹ thuật idempotent, từ đơn giản đến tổng quát:

| Kỹ thuật | Ví dụ bookstore | Ghi chú |
|---|---|---|
| **Thao tác tự nhiên idempotent** | `UPDATE orders SET status = 'Paid' WHERE id = 1042` | Chạy lại kết quả như cũ. Ưu tiên khi được |
| **Ràng buộc unique** trên dữ liệu nghiệp vụ | Bảng `loyalty_transactions` có unique `(order_id, type)` | Insert lần hai bị lỗi unique → coi như đã xử lý |
| **Bảng message đã xử lý** (inbox/dedup) | `processed_messages(consumer, message_id)` là khóa chính, insert **cùng transaction** với thay đổi nghiệp vụ | Tổng quát nhất; dọn bản ghi cũ định kỳ |
| **Idempotency key** cho lời gọi ra ngoài | Gửi email qua nhà cung cấp hỗ trợ `Idempotency-Key = message_id` | Khi tác vụ không nằm trong DB của bạn |
| **Kiểm tra phiên bản/thứ tự** | Chỉ áp `book.price-changed` nếu `version` mới hơn bản đang lưu | Chống cả trùng lẫn đến sai thứ tự |

Thứ tự đúng: **xử lý → commit DB → ack**. Xét các điểm crash:

```
nhận message ──▶ BEGIN; insert processed_messages; cộng điểm; COMMIT ──▶ ack
        ▲                     ▲                                  ▲
 crash ở đây:          crash trước COMMIT:              crash sau COMMIT, trước ack:
 message giao lại,     transaction rollback,            message giao lại, insert
 xử lý bình thường     giao lại, xử lý lại sạch sẽ      processed_messages trùng khóa
                                                        → bỏ qua, ack. Không cộng điểm 2 lần ✅
```

Ack **trước** khi xử lý (hoặc `autoAck`) đổi thành **at-most-once**: không bao giờ trùng nhưng có thể mất. Chỉ hợp với dữ liệu không quan trọng (xóa cache, metric).

> 💡 Với tác vụ không nằm trong DB (gửi email, gọi API thanh toán), không thể gói chung một transaction. Cách thường dùng: trong transaction, ghi một bản ghi "cần gửi email cho đơn 1042" với unique `(order_id, loại_email)`; một worker khác gửi email từ bảng đó và đánh dấu đã gửi. Bản trùng của message chỉ va vào unique constraint.

### 5. Phân loại lỗi: đừng requeue vô điều kiện

Sự cố (2) ở phần Bối cảnh là kiểu **poison message**: message không bao giờ xử lý được, nhưng consumer cứ `nack(requeue = true)`, tạo vòng lặp nóng.

| Loại lỗi | Ví dụ | Xử lý |
|---|---|---|
| **Vĩnh viễn** (thử lại cũng vậy) | JSON sai, thiếu trường bắt buộc, đơn hàng không tồn tại, vi phạm quy tắc nghiệp vụ | `nack(requeue = false)` → dead letter để người xem ([bài 7](07-retry-dead-letter.md)) |
| **Tạm thời** (thử lại có thể được) | DB timeout, deadlock, dịch vụ ngoài trả 503, mất mạng | Retry có **delay** và **giới hạn số lần** ([bài 7](07-retry-dead-letter.md)), hết lượt thì dead letter |
| **Lỗi lập trình** | `NullReferenceException` do bug | Thường coi như vĩnh viễn (dead letter), sửa code rồi xử lý lại từ DLQ |

Lưới an toàn của quorum queue: **delivery limit** (mặc định 20 từ RabbitMQ 4.0). Message bị giao lại quá số lần sẽ được dead-letter (nếu có DLX) hoặc **bị bỏ**. Hãy cấu hình DLX để không mất message, và đặt delivery limit nhỏ hơn (ví dụ 5–10) cho phù hợp ([bài 4](04-queues.md)).

### 6. Thứ tự message

- Một queue, **một** consumer, không có giao lại: message được xử lý theo thứ tự publish (từ cùng một publisher trên cùng một channel).
- **Nhiều** consumer hoặc concurrency > 1: thứ tự **không** được đảm bảo (message 2 có thể xong trước message 1).
- Giao lại (nack requeue, consumer chết): message quay lại và có thể được xử lý **sau** các message đến sau nó.

Khi thứ tự quan trọng:
- **Thiết kế để không phụ thuộc thứ tự**: mang `version`/`occurredAt` trong message và bỏ qua bản cũ hơn dữ liệu hiện có. Đây là cách bền vững nhất.
- **Single active consumer** ([bài 4](04-queues.md)): một consumer tại một thời điểm, có failover.
- **Chia theo khóa** (consistent hash exchange, [bài 3](03-exchanges-routing.md)): mọi message của cùng một đơn vào cùng một queue, mỗi queue một consumer tuần tự.

### 7. Tắt consumer êm (graceful shutdown)

Khi deploy, instance cũ bị dừng. Tắt đúng cách:
1. **Hủy đăng ký consumer** (`basic.cancel`): broker ngừng giao message mới.
2. **Chờ các message đang xử lý xong** và ack (có giới hạn thời gian).
3. Đóng channel, đóng connection.

Tắt đột ngột không làm mất message (unacked quay lại queue), nhưng gây xử lý dở dang và **trùng** nhiều hơn. Spring AMQP làm các bước này sẵn (`shutdownTimeout`); với .NET bạn tự làm trong `StopAsync`.

---

## 💻 Code

### C#: consumer trong `BackgroundService`

```csharp
public sealed class LoyaltyOrderPaidConsumer(
    IConnection connection,                               // connection dành cho consume (bài 5: tách khỏi publisher)
    IServiceScopeFactory scopes,
    ILogger<LoyaltyOrderPaidConsumer> log) : BackgroundService
{
    private const string Queue = "loyalty.sales-order-paid";
    private IChannel? _channel;
    private string? _consumerTag;
    private int _inFlight;

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        _channel = await connection.CreateChannelAsync(cancellationToken: stoppingToken);
        await _channel.BasicQosAsync(prefetchSize: 0, prefetchCount: 20, global: false, stoppingToken);

        var consumer = new AsyncEventingBasicConsumer(_channel);
        consumer.ReceivedAsync += HandleAsync;
        _consumerTag = await _channel.BasicConsumeAsync(Queue, autoAck: false, consumer, stoppingToken);
    }

    private async Task HandleAsync(object sender, BasicDeliverEventArgs ea)
    {
        Interlocked.Increment(ref _inFlight);
        try
        {
            var messageId = ea.BasicProperties.MessageId;
            if (string.IsNullOrEmpty(messageId)) throw new PermanentMessageException("Thiếu message_id");

            var evt = JsonSerializer.Deserialize<OrderPaid>(ea.Body.Span)
                      ?? throw new PermanentMessageException("Body rỗng");

            await using var scope = scopes.CreateAsyncScope();
            var handler = scope.ServiceProvider.GetRequiredService<OrderPaidHandler>();
            await handler.HandleAsync(messageId, evt, CancellationToken.None);   // không hủy giữa chừng: để xử lý xong rồi ack

            await _channel!.BasicAckAsync(ea.DeliveryTag, multiple: false);
        }
        catch (Exception ex) when (ex is PermanentMessageException or JsonException)
        {
            log.LogError(ex, "Message lỗi vĩnh viễn {Id}, chuyển dead letter", ea.BasicProperties.MessageId);
            await _channel!.BasicNackAsync(ea.DeliveryTag, multiple: false, requeue: false);
        }
        catch (Exception ex)
        {
            // lỗi tạm thời: bài 7 thay dòng này bằng retry có delay; tạm thời requeue và dựa vào delivery-limit
            log.LogWarning(ex, "Lỗi tạm thời {Id}, lần giao {Count}", ea.BasicProperties.MessageId,
                ea.BasicProperties.Headers?.TryGetValue("x-delivery-count", out var c) == true ? c : 0);
            await _channel!.BasicNackAsync(ea.DeliveryTag, multiple: false, requeue: true);
        }
        finally { Interlocked.Decrement(ref _inFlight); }
    }

    public override async Task StopAsync(CancellationToken cancellationToken)
    {
        if (_channel is { IsOpen: true } && _consumerTag is not null)
            await _channel.BasicCancelAsync(_consumerTag, cancellationToken: cancellationToken);   // 1. ngừng nhận mới

        while (Volatile.Read(ref _inFlight) > 0 && !cancellationToken.IsCancellationRequested)  // 2. chờ việc dở
            await Task.Delay(100, CancellationToken.None);

        if (_channel is not null) await _channel.CloseAsync(CancellationToken.None);             // 3. đóng
        await base.StopAsync(cancellationToken);
    }
}
```

Handler idempotent với bảng `processed_messages` (EF Core):

```csharp
public sealed class OrderPaidHandler(LoyaltyDb db)
{
    public async Task HandleAsync(string messageId, OrderPaid evt, CancellationToken ct)
    {
        await using var tx = await db.Database.BeginTransactionAsync(ct);

        var inserted = await db.Database.ExecuteSqlInterpolatedAsync($"""
            INSERT INTO processed_messages (consumer, message_id, processed_at)
            VALUES ('loyalty.order-paid', {messageId}, now())
            ON CONFLICT DO NOTHING
            """, ct);
        if (inserted == 0) return;                          // bản trùng: đã xử lý, không làm gì (transaction tự rollback)

        var points = (int)(evt.Total / 10_000);             // 10.000đ = 1 điểm
        db.PointTransactions.Add(new PointTransaction(evt.CustomerId, evt.OrderId, points));
        await db.SaveChangesAsync(ct);
        await tx.CommitAsync(ct);
    }
}
```

Bảng (PostgreSQL):

```sql
CREATE TABLE processed_messages (
    consumer     text        NOT NULL,
    message_id   text        NOT NULL,
    processed_at timestamptz NOT NULL,
    PRIMARY KEY (consumer, message_id)
);
-- dọn định kỳ: bản trùng thường đến trong vài phút/giờ, giữ 7–30 ngày là dư
DELETE FROM processed_messages WHERE processed_at < now() - interval '14 days';
```

Muốn chạy nhiều handler song song trên một channel, đặt `ConsumerDispatchConcurrency` khi tạo connection:

```csharp
var factory = new ConnectionFactory { Uri = ..., ConsumerDispatchConcurrency = 4 };   // tối đa 4 HandleAsync chạy cùng lúc
```

### Java: Spring AMQP `@RabbitListener`

```yaml
spring:
  rabbitmq:
    listener:
      simple:
        acknowledge-mode: auto            # container ack khi method trả về bình thường, nack khi ném exception
        prefetch: 20
        concurrency: 2
        max-concurrency: 4
        default-requeue-rejected: false   # ⚠️ quan trọng: exception → KHÔNG requeue (mặc định là true!)
```

```java
@Component
public class LoyaltyOrderPaidListener {
    private final JdbcTemplate jdbc;
    private final PointService points;

    public LoyaltyOrderPaidListener(JdbcTemplate jdbc, PointService points) {
        this.jdbc = jdbc;
        this.points = points;
    }

    @RabbitListener(queues = "loyalty.sales-order-paid")
    @Transactional                                  // commit DB trước, container ack sau khi method trả về
    public void onOrderPaid(OrderPaid event, @Header(AmqpHeaders.MESSAGE_ID) String messageId) {
        if (messageId == null) throw new AmqpRejectAndDontRequeueException("Thiếu message_id");

        int inserted = jdbc.update("""
            INSERT INTO processed_messages (consumer, message_id, processed_at)
            VALUES ('loyalty.order-paid', ?, now())
            ON CONFLICT DO NOTHING
            """, messageId);
        if (inserted == 0) return;                  // bản trùng

        points.addForOrder(event.customerId(), event.orderId(), event.total());
    }
}
```

- `acknowledge-mode: auto` của Spring **không** phải `autoAck` của AMQP: container vẫn dùng ack thủ công ở tầng giao thức, và ack **sau** khi method chạy xong. Đây là chế độ nên dùng.
- Với mặc định `default-requeue-rejected: true`, mọi exception đều làm message quay lại queue, chính là vòng lặp poison message. Đặt `false`, hoặc ném `AmqpRejectAndDontRequeueException` cho lỗi vĩnh viễn. Retry có delay ở [bài 7](07-retry-dead-letter.md).
- Lỗi chuyển đổi message (JSON sai) được Spring coi là lỗi nghiêm trọng (fatal) và không requeue, kể cả khi `default-requeue-rejected: true`.
- Tắt êm: container gửi `basic.cancel` và chờ tối đa `shutdownTimeout` (mặc định 5 giây) cho việc đang dở.

> ☕ **So với Java:** Spring cho bạn ack/nack, prefetch, concurrency, graceful shutdown chỉ bằng cấu hình. Bên .NET với RabbitMQ.Client thuần, bạn tự viết phần đó như ví dụ trên; MassTransit ([bài 11](11-dotnet-client-masstransit.md)) cung cấp mức trừu tượng tương đương Spring.

---

## 🛒 Áp dụng vào bookstore: sửa ba sự cố

| Sự cố | Nguyên nhân | Sửa |
|---|---|---|
| Cộng điểm hai lần sau khi `LoyaltyService` bị kill | Đã commit DB nhưng chưa ack → giao lại → xử lý lại | Bảng `processed_messages` insert cùng transaction; hoặc unique `(order_id, type)` trên `point_transactions` |
| Vòng lặp nóng vì JSON sai | `nack(requeue: true)` cho mọi exception | Phân loại lỗi: lỗi vĩnh viễn → `requeue: false` → DLQ; quorum queue với delivery-limit làm lưới an toàn; Spring: `default-requeue-rejected: false` |
| Một consumer ôm 80.000 message | Prefetch mặc định không giới hạn | `BasicQos(prefetchCount: 20)`; Spring đặt `prefetch` tường minh |

Kiểm tra nhanh sau khi sửa:
- Gửi một message JSON sai → xuất hiện trong DLQ ([bài 7](07-retry-dead-letter.md)), các message khác vẫn được xử lý.
- Kill consumer (`docker kill`) giữa lúc xử lý 1.000 message, khởi động lại → tổng điểm đúng, `processed_messages` không trùng.
- Chạy 4 consumer: tab **Channels** của Management UI cho thấy mỗi consumer có tối đa 20 unacked.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| `autoAck = true` cho dữ liệu quan trọng | Consumer chết là mất message | Ack thủ công sau khi commit |
| Ack trước khi xử lý | At-most-once, mất khi lỗi | Xử lý → commit → ack |
| `nack(requeue = true)` cho mọi lỗi | Vòng lặp nóng với poison message | Phân loại lỗi; lỗi vĩnh viễn → dead letter |
| Spring để mặc định `default-requeue-rejected: true` | Như trên | `false` + retry có kiểm soát |
| Prefetch không giới hạn | Một consumer ôm hết, RAM tăng, chia việc lệch | Đặt prefetch tường minh |
| Không chống trùng | Cộng điểm/gửi email/trừ kho hai lần | Idempotent: unique constraint, `processed_messages`, idempotency key |
| Dựa vào `redelivered` để chống trùng | Bỏ qua message chưa hề được xử lý | Dựa vào `message_id` + bảng dedup |
| Ack trên channel khác / ack hai lần | Channel bị đóng, message giao lại | Ack đúng channel, đúng một lần |
| Giữ message unacked hàng giờ cho job dài | Consumer timeout đóng channel, job chạy lại | Ack sau khi ghi job vào DB, xử lý job ngoài message |
| Giả định message đến đúng thứ tự | Ghi đè dữ liệu mới bằng dữ liệu cũ | Mang version/thời điểm; single active consumer khi thật sự cần |

---

## 💼 Câu hỏi phỏng vấn

**1. ack, nack và reject khác nhau thế nào? `requeue = false` thì message đi đâu?**
<details><summary>Đáp án</summary>

Ack: xử lý xong, broker xóa message. Nack: từ chối, hỗ trợ `multiple` (mở rộng của RabbitMQ). Reject: từ chối một message (AMQP gốc). Với `requeue = true` message quay lại queue; `requeue = false` thì message được dead-letter nếu queue có DLX, nếu không thì bị bỏ.
</details>

**2. Consumer crash khi đang xử lý thì message thế nào?**
<details><summary>Đáp án</summary>

Message chưa ack của channel đó quay lại queue khi channel/connection đóng và được giao cho consumer khác với `redelivered = true` (quorum queue tăng `x-delivery-count`). Nếu consumer đã thực hiện tác dụng phụ (ghi DB, gửi email) trước khi crash, việc giao lại gây xử lý trùng, nên consumer phải idempotent.
</details>

**3. Prefetch là gì? Đặt bao nhiêu?**
<details><summary>Đáp án</summary>

Số message tối đa chưa ack mà broker giao cho một consumer. Không giới hạn thì một consumer ôm hết message, tốn RAM và chia việc không đều. Việc chậm/không đều: prefetch nhỏ (1–5). Việc nhanh: lớn hơn (20–200) để không chờ round-trip. Bắt đầu 10–50, đo rồi chỉnh. Spring mặc định 250, client .NET/Java thuần mặc định không giới hạn.
</details>

**4. RabbitMQ có đảm bảo exactly-once không? Làm sao đạt được hiệu quả tương đương?**
<details><summary>Đáp án</summary>

Không; với ack thủ công là at-least-once. Hiệu quả exactly-once = at-least-once + xử lý idempotent: thao tác tự nhiên idempotent, unique constraint, bảng processed_messages insert cùng transaction với thay đổi nghiệp vụ, idempotency key cho lời gọi ra ngoài, kiểm tra version.
</details>

**5. Vì sao `redelivered = true` không đủ để chống trùng?**
<details><summary>Đáp án</summary>

Cờ chỉ cho biết message đã từng được giao, không cho biết đã được xử lý. Consumer trước có thể chết trước khi xử lý. Ngược lại, bản trùng do producer gửi lại có `redelivered = false`. Chống trùng phải dựa vào message ID và trạng thái đã lưu.
</details>

**6. Spring AMQP `acknowledge-mode: auto` có giống `autoAck` không? `default-requeue-rejected` ảnh hưởng gì?**
<details><summary>Đáp án</summary>

Không. `auto` của Spring vẫn dùng ack thủ công ở tầng AMQP, container ack sau khi listener chạy xong và nack khi ném exception. `default-requeue-rejected` (mặc định true) quyết định nack có requeue không; để true thì exception lặp lại gây vòng lặp poison message, nên đặt false hoặc ném `AmqpRejectAndDontRequeueException` cho lỗi vĩnh viễn.
</details>

**7. RabbitMQ có giữ thứ tự message không?**
<details><summary>Đáp án</summary>

Trong một queue với một consumer và không có giao lại thì có (theo thứ tự publish từ một channel). Nhiều consumer, concurrency > 1, hoặc requeue/giao lại thì không. Giải pháp: thiết kế không phụ thuộc thứ tự (version), single active consumer, hoặc chia queue theo khóa.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Đặt prefetch 1 và không giới hạn, chạy 2 consumer (một consumer có `Task.Delay(500)` mỗi message), gửi 100 message. So sánh số message mỗi consumer xử lý.
2. Gửi message JSON sai tới consumer requeue mọi lỗi, quan sát tốc độ giao lại trên Management UI. Sửa thành `requeue: false` và cấu hình delivery-limit 5.

**Trung bình**
3. Cài `OrderPaidHandler` idempotent (C# hoặc Java). Viết test: gọi handler hai lần cùng `messageId`, kiểm tra chỉ một giao dịch điểm.
4. Chạy consumer, gửi 1.000 message, `docker kill` consumer giữa chừng rồi bật lại. So sánh tổng điểm với kỳ vọng, và đếm số lần bản trùng bị chặn (log).

**Nâng cao**
5. Cài graceful shutdown cho consumer .NET như mẫu; kiểm tra bằng cách gửi message xử lý 3 giây rồi `docker stop` (SIGTERM). Xác nhận không có message bị xử lý dở hoặc bị trùng.
6. Thiết kế consumer `catalog.book-price-changed` chịu được message đến sai thứ tự: dùng `version` trong message và `UPDATE ... WHERE version < @version`. Viết test gửi version 3 trước version 2.

---

## 🔗 Tài liệu tham khảo

- [RabbitMQ: Consumer Acknowledgements and Publisher Confirms](https://www.rabbitmq.com/docs/confirms)
- [RabbitMQ: Consumers (prefetch, timeout, cancel, single active consumer)](https://www.rabbitmq.com/docs/consumers)
- [RabbitMQ: Consumer Prefetch](https://www.rabbitmq.com/docs/consumer-prefetch)
- [RabbitMQ: Quorum Queues, poison message handling](https://www.rabbitmq.com/docs/quorum-queues#poison-message-handling)
- [Spring AMQP: Message Listener Container Configuration](https://docs.spring.io/spring-amqp/reference/amqp/containerAttributes.html) · [Exception Handling](https://docs.spring.io/spring-amqp/reference/amqp/exception-handling.html)
- Chris Richardson: [Pattern: Idempotent Consumer](https://microservices.io/patterns/communication-style/idempotent-consumer.html)
- Liên quan trong repo: [Bài 5](05-reliable-publishing.md) · [ASP.NET Core bài 11](../08-aspnet-core/11-background-messaging.md) · [Spring bài 10](../02-spring-boot/10-async-messaging.md)
