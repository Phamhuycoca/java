# Bài 5: Producer tin cậy ⭐

> Chuyên đề: RabbitMQ · [← Bài trước](04-queues.md) · [Roadmap](ROADMAP.md) · [Bài sau →](06-reliable-consuming.md)

> **Bối cảnh:** Đợt deploy tối thứ Ba, đội vận hành restart RabbitMQ để nâng cấp. Trong khoảng 40 giây đó, `OrderService` vẫn nhận đơn và gọi `BasicPublish` như thường: không exception, log ghi "đã publish". Sáng hôm sau, 37 khách phàn nàn không nhận được email xác nhận và đơn của họ không được chuyển sang kho. Không có lỗi nào trong log. Code publish ở bài 1 là kiểu **"bắn rồi quên" (fire-and-forget)**: `BasicPublish` trả về chỉ có nghĩa là bytes đã được ghi vào socket, **không** có nghĩa broker đã nhận, đã ghi đĩa, hay đã đưa vào queue nào. Bài này lấp từng lỗ hổng đó.

## 🎯 Mục tiêu

- Liệt kê được các điểm message có thể mất ở phía producer.
- Dùng **persistent message** + **durable/quorum queue** để message sống sót khi broker restart.
- Dùng **publisher confirms** để biết chắc broker đã nhận: đồng bộ, theo lô, bất đồng bộ.
- Dùng cờ **`mandatory`** và xử lý **return** cho message không định tuyến được.
- Hiểu **automatic recovery**, **blocked connection**, và vì sao vẫn cần consumer idempotent.
- Viết một publisher tin cậy bằng RabbitMQ.Client 7 (C#), amqp-client và Spring AMQP (Java).

## 🧰 Chuẩn bị

- Exchange, queue, policy, alternate exchange ở [bài 3](03-exchanges-routing.md), [bài 4](04-queues.md).
- Môi trường Docker Compose ở [bài 2](02-setup-tools.md) (cần restart container để thử).

---

## 📚 Lý thuyết

### 1. Message có thể mất ở đâu?

```
 OrderService                         mạng                     RabbitMQ                        queue
┌─────────────────────┐                                ┌───────────────────┐
│ ① commit DB xong,   │                                │ ④ nhận nhưng chưa  │
│   app crash trước   │── ② socket buffer, mạng đứt ──▶│   ghi đĩa, crash   │── ⑤ không queue nào khớp (bị bỏ)
│   khi publish       │                                │ ⑥ queue đầy,       │
│ ③ broker đang chặn  │                                │   reject-publish   │
│   (memory alarm)    │                                └───────────────────┘
└─────────────────────┘
```

| # | Tình huống | Cơ chế bảo vệ | Bài |
|---|---|---|---|
| ① | App lưu DB xong nhưng crash trước khi publish (dual write) | Transactional Outbox | [12](12-outbox-inbox.md) |
| ② | Mạng đứt khi bytes còn trong buffer | Publisher confirms + gửi lại | bài này |
| ③ | Broker chặn publish do thiếu RAM/đĩa, lời gọi publish bị treo | Theo dõi blocked connection, timeout | bài này |
| ④ | Broker nhận nhưng chưa ghi đĩa thì crash | Persistent message + durable/quorum queue + confirms | bài này |
| ⑤ | Không queue nào khớp routing key | `mandatory` + return, hoặc alternate exchange | bài này, [3](03-exchanges-routing.md) |
| ⑥ | Queue đầy với `reject-publish` | Confirms (nhận nack) | bài này, [4](04-queues.md) |

### 2. Persistent message

Property `delivery_mode`: `1` = transient (chỉ trong RAM nếu có thể), `2` = **persistent** (ghi xuống đĩa).

| Queue \ Message | Transient | Persistent |
|---|---|---|
| Classic, non-durable | Mất khi restart | Mất khi restart (queue mất) |
| Classic, durable | **Mất** khi restart | Còn |
| Quorum | Còn (quorum queue luôn ghi đĩa và nhân bản) | Còn |

Với classic queue, cần **cả hai**: durable queue **và** persistent message. Với quorum queue, mọi message đều được ghi bền, nhưng vẫn nên đặt persistent để code đúng với mọi loại queue (và khi message được dead-letter sang queue khác).

Persistent chưa đủ: broker ghi đĩa **sau** khi nhận, và có một khoảng thời gian ngắn message chỉ nằm trong bộ nhớ. Muốn biết chắc message đã an toàn, cần publisher confirms.

### 3. Publisher confirms

Bật chế độ confirm trên channel (`confirm.select`). Từ đó, mỗi message publish trên channel được đánh **số thứ tự** (1, 2, 3...), và broker gửi lại:
- **`basic.ack`**: broker đã nhận trách nhiệm với message.
- **`basic.nack`**: broker không nhận được (lỗi nội bộ, queue từ chối do `reject-publish`). Producer nên gửi lại hoặc xử lý lỗi.

Khi nào broker gửi ack?

| Message được định tuyến tới | Ack khi |
|---|---|
| Quorum queue | **Đa số** bản sao đã ghi đĩa |
| Classic durable queue, message persistent | Đã ghi đĩa (hoặc đã được consumer ack trước đó) |
| Không queue nào (unroutable) | Ngay sau khi xác định không định tuyến được (nếu có `mandatory` thì **return** được gửi **trước** ack) |
| Nhiều queue | Khi **tất cả** queue đã nhận |

> 💡 Ack có cờ `multiple = true` nghĩa là "xác nhận mọi message có số thứ tự ≤ N". Code xử lý confirm phải xử lý cả hai trường hợp.

Không có **nack** không có nghĩa là có ack: nếu connection đứt trước khi nhận confirm, những message đang chờ (outstanding) ở trạng thái **không rõ**: có thể broker đã nhận, có thể chưa. Cách an toàn duy nhất là **gửi lại**, chấp nhận khả năng trùng. Vì vậy producer tin cậy luôn đi kèm consumer idempotent ([bài 6](06-reliable-consuming.md)).

**Ba chiến lược chờ confirm:**

| Chiến lược | Cách làm | Thông lượng | Độ phức tạp |
|---|---|---|---|
| Đồng bộ từng message | Publish, chờ confirm, publish tiếp | Thấp: bị giới hạn bởi round-trip mạng | Đơn giản nhất |
| Theo lô | Publish N message, chờ tất cả confirm | Cao hơn nhiều | Nack trong lô: không biết message nào, phải gửi lại cả lô |
| Bất đồng bộ | Publish liên tục, xử lý ack/nack qua callback, giữ bảng message đang chờ | Cao nhất | Cần quản lý bảng outstanding, giới hạn số message đang chờ |

Chọn thế nào: request web publish **một** sự kiện thì chờ đồng bộ (vài ms) là hợp lý và dễ hiểu. Job/outbox relay gửi hàng nghìn message thì dùng lô hoặc bất đồng bộ. Đo bằng PerfTest ([bài 2](02-setup-tools.md)) trên môi trường của bạn trước khi tối ưu.

> ⚠️ **Transaction AMQP** (`tx.select` / `tx.commit`) cũng đảm bảo broker nhận message, nhưng chậm hơn nhiều (mỗi commit là một lần đồng bộ đĩa). Dùng publisher confirms thay thế; transaction AMQP **không** liên quan gì đến transaction của database.

### 4. `mandatory` và return

Publish với `mandatory = true`: nếu message **không định tuyến tới queue nào**, broker trả nó về producer qua `basic.return` (kèm mã lỗi `312 NO_ROUTE`), rồi mới gửi ack.

| | Không `mandatory`, không AE | `mandatory = true` | Có alternate exchange |
|---|---|---|---|
| Message không khớp | Bị bỏ âm thầm, producer **vẫn nhận ack** | Producer nhận return + ack | Vào AE, producer nhận ack |
| Producer biết ngay | Không | **Có** | Không (vận hành biết qua cảnh báo) |

> ⚠️ Chỉ có confirms mà không có `mandatory`/AE: message không khớp vẫn được **ack**. Ack nghĩa là "broker đã xử lý xong trách nhiệm", không có nghĩa "đã vào queue".

Return xảy ra khi nào trong thực tế: publisher đổi routing key, consumer chưa kịp tạo queue/binding (deploy sai thứ tự), queue bị xóa nhầm. Với sự kiện, có thể chấp nhận "chưa ai nghe" và chỉ ghi log; với **command** (phải có người xử lý), return là lỗi nghiêm trọng.

### 5. Kết nối lại tự động (automatic recovery)

Cả RabbitMQ.Client (.NET) và amqp-client (Java, từ 4.0) mặc định bật **automatic recovery**: mạng đứt hoặc broker restart thì client tự kết nối lại, mở lại channel, khai báo lại topology (exchange, queue, binding đã khai báo qua connection đó) và đăng ký lại consumer.

Những gì recovery **không** làm:
- **Không gửi lại** message đã publish nhưng chưa nhận confirm. Ứng dụng phải tự gửi lại.
- Publish **trong lúc** đang mất kết nối sẽ ném exception (hoặc treo tới timeout): ứng dụng phải bắt và xử lý (retry có backoff, hoặc dựa vào outbox).
- Recovery có thể mất vài giây; mặc định thử lại mỗi 5 giây (`NetworkRecoveryInterval`).

> ☕ **So với Spring:** Spring AMQP (`CachingConnectionFactory`) có cơ chế phục hồi kết nối **riêng**: tự tạo lại connection khi cần, listener container tự khởi động lại consumer, `RabbitAdmin` khai báo lại topology từ các bean. Bạn ít khi phải quan tâm tới automatic recovery của client gốc khi dùng Spring.

### 6. Blocked connection và tách connection publish / consume

Khi broker chạm ngưỡng bộ nhớ hoặc đĩa ([bài 16](16-operations-security.md)), nó **chặn mọi connection đang publish**: lời gọi publish bị treo (socket không được đọc). Hai hệ quả:

1. **Publish có thể treo vô thời hạn**. Luôn đặt timeout/`CancellationToken` cho thao tác publish, và lắng nghe sự kiện blocked/unblocked để ghi log, báo health check "degraded".
2. Nếu ứng dụng dùng **cùng một connection** để publish và consume, khi connection bị chặn thì **ack của consumer cũng bị kẹt** → queue không được giải phóng → broker càng không thoát khỏi alarm. Vì vậy: **tách connection publish và connection consume**.

```
OrderService
├── Connection "order-service-publisher"  → chỉ publish (có thể bị chặn)
└── Connection "order-service-consumer"   → chỉ consume + ack (vẫn chạy, giúp xả queue)
```

Spring AMQP: `rabbitTemplate.setUsePublisherConnection(true)` để `RabbitTemplate` dùng connection riêng.

### 7. Message ID ổn định để chống trùng

Mọi cơ chế gửi lại (retry khi nack, khi timeout, khi mất kết nối) đều có thể tạo **bản trùng**. Hãy gán `message_id` **một lần** khi tạo sự kiện (thường là ID của bản ghi outbox, hoặc GUID tạo cùng lúc với sự kiện), và giữ nguyên qua mọi lần gửi lại. Consumer dựa vào `message_id` để bỏ bản trùng ([bài 6](06-reliable-consuming.md), [bài 12](12-outbox-inbox.md)).

---

## 💻 Code

### C#: RabbitMQ.Client 7 với confirm tracking

Client 7 tích hợp sẵn theo dõi confirm: khi tạo channel với `publisherConfirmationTrackingEnabled: true`, `await BasicPublishAsync(...)` **chỉ hoàn thành khi nhận ack**, và ném `PublishException` khi nhận nack hoặc return.

```csharp
using RabbitMQ.Client;
using RabbitMQ.Client.Exceptions;

var factory = new ConnectionFactory { Uri = new Uri("amqp://admin:admin-dev-pass@localhost:5672/bookstore") };
await using var connection = await factory.CreateConnectionAsync("order-service-publisher");

var channelOptions = new CreateChannelOptions(
    publisherConfirmationsEnabled: true,
    publisherConfirmationTrackingEnabled: true,
    outstandingPublisherConfirmationsRateLimiter: new ThrottlingRateLimiter(256));   // tối đa 256 message chờ confirm
await using var channel = await connection.CreateChannelAsync(channelOptions);

var props = new BasicProperties
{
    ContentType = "application/json",
    DeliveryMode = DeliveryModes.Persistent,
    MessageId = Guid.NewGuid().ToString(),
};

// 1. Đồng bộ từng message
try
{
    using var timeout = new CancellationTokenSource(TimeSpan.FromSeconds(5));
    await channel.BasicPublishAsync("sales.events", "order.placed", mandatory: true, props, body, timeout.Token);
    // tới đây: broker đã ack, và message đã vào ít nhất một queue
}
catch (PublishException ex) when (ex.IsReturn)
{
    // mandatory: không queue nào khớp routing key
    logger.LogError("Message {Id} không định tuyến được", props.MessageId);
}
catch (PublishException)
{
    // nack: broker không nhận, có thể gửi lại
}
catch (OperationCanceledException)
{
    // quá 5 giây chưa có confirm (mất kết nối, broker bị chặn): trạng thái KHÔNG RÕ → gửi lại với cùng MessageId
}

// 2. Theo lô / bất đồng bộ: bắt đầu nhiều publish rồi chờ tất cả
var pending = new List<ValueTask>();
foreach (var evt in events)
{
    var p = new BasicProperties { ContentType = "application/json", DeliveryMode = DeliveryModes.Persistent, MessageId = evt.Id };
    pending.Add(channel.BasicPublishAsync("sales.events", evt.RoutingKey, mandatory: true, p, evt.Body));
}
foreach (var task in pending)
{
    try { await task; }
    catch (PublishException ex) { logger.LogWarning("Publish thất bại, seq {Seq}, return={Return}", ex.PublishSequenceNumber, ex.IsReturn); }
}
```

- `ThrottlingRateLimiter` giới hạn số message chưa có confirm: quá 256 thì publish tiếp theo tự chờ, tránh dồn bộ nhớ khi broker chậm.
- Vòng `foreach` gọi `BasicPublishAsync` **từ một luồng, tuần tự** rồi mới chờ confirm, nên vẫn tuân thủ "không publish đồng thời trên cùng channel" ([bài 1](01-broker-amqp-fundamentals.md)).

Theo dõi blocked connection:

```csharp
connection.ConnectionBlockedAsync += (_, e) =>
{
    logger.LogWarning("RabbitMQ chặn publish: {Reason}", e.Reason);
    publisherHealth.MarkBlocked();
    return Task.CompletedTask;
};
connection.ConnectionUnblockedAsync += (_, _) => { publisherHealth.MarkUnblocked(); return Task.CompletedTask; };
connection.RecoverySucceededAsync += (_, _) => { logger.LogInformation("Đã kết nối lại RabbitMQ"); return Task.CompletedTask; };
```

### Java: amqp-client với confirm bất đồng bộ

```java
channel.confirmSelect();                                           // bật publisher confirms trên channel

// bảng message đang chờ confirm: số thứ tự → message (để gửi lại khi nack)
ConcurrentNavigableMap<Long, OutgoingMessage> outstanding = new ConcurrentSkipListMap<>();

ConfirmCallback onAck = (seq, multiple) -> {
    if (multiple) outstanding.headMap(seq, true).clear();
    else outstanding.remove(seq);
};
ConfirmCallback onNack = (seq, multiple) -> {
    var failed = multiple ? List.copyOf(outstanding.headMap(seq, true).values())
                          : Optional.ofNullable(outstanding.get(seq)).map(List::of).orElse(List.of());
    failed.forEach(retryQueue::offer);                             // gửi lại sau, giữ nguyên messageId
    onAck.handle(seq, multiple);                                   // xóa khỏi bảng
};
channel.addConfirmListener(onAck, onNack);

channel.addReturnListener(returned ->
    log.error("Không định tuyến được: key={}, id={}, lý do={}",
        returned.getRoutingKey(), returned.getProperties().getMessageId(), returned.getReplyText()));

for (var msg : messages) {
    var props = new AMQP.BasicProperties.Builder()
        .contentType("application/json")
        .deliveryMode(2)                                           // persistent
        .messageId(msg.id())
        .build();
    long seq = channel.getNextPublishSeqNo();
    outstanding.put(seq, msg);
    channel.basicPublish("sales.events", msg.routingKey(), true, props, msg.body());   // mandatory = true
}
```

Cách đơn giản hơn (đồng bộ / theo lô): `channel.basicPublish(...)` rồi `channel.waitForConfirmsOrDie(5_000)`: ném exception nếu có nack hoặc quá thời gian.

Theo dõi blocked: `connection.addBlockedListener(reason -> log.warn("Bị chặn: {}", reason), () -> log.info("Hết chặn"));`

### Java: Spring AMQP

```yaml
spring:
  rabbitmq:
    publisher-confirm-type: correlated   # confirm bất đồng bộ, gắn với CorrelationData
    publisher-returns: true
    template:
      mandatory: true
```

```java
@Service
public class OrderEventPublisher {
    private final RabbitTemplate rabbit;

    public OrderEventPublisher(RabbitTemplate rabbit) {
        this.rabbit = rabbit;
        rabbit.setUsePublisherConnection(true);                    // tách connection publish
    }

    public void publish(OrderPlaced event, String messageId) throws Exception {
        var correlation = new CorrelationData(messageId);
        rabbit.convertAndSend("sales.events", "order.placed", event, m -> {
            m.getMessageProperties().setMessageId(messageId);
            m.getMessageProperties().setDeliveryMode(MessageDeliveryMode.PERSISTENT);   // mặc định đã là PERSISTENT
            return m;
        }, correlation);

        Confirm confirm = correlation.getFuture().get(5, TimeUnit.SECONDS);   // chờ confirm tối đa 5 giây
        if (correlation.getReturned() != null)
            throw new UnroutableMessageException(messageId, correlation.getReturned().getReplyText());
        if (!confirm.isAck())
            throw new PublishNackedException(messageId, confirm.getReason());
    }
}
```

Return luôn tới **trước** confirm, nên kiểm tra `getReturned()` sau khi đã có confirm là an toàn. Chi tiết `RabbitTemplate` ở [bài 10](10-spring-amqp.md).

---

## 🛒 Áp dụng vào bookstore

### Code "trước"

```csharp
public async Task PublishAsync<T>(string routingKey, T evt, CancellationToken ct)
{
    var body = JsonSerializer.SerializeToUtf8Bytes(evt);
    await _channel.BasicPublishAsync("sales.events", routingKey, body);   // không persistent, không confirm, không mandatory
    _logger.LogInformation("Đã publish {Key}", routingKey);              // dòng log "nói dối"
}
```

### Sau: `ReliableEventPublisher`

```csharp
public sealed class ReliableEventPublisher(IChannel channel, ILogger<ReliableEventPublisher> log)
{
    private readonly SemaphoreSlim _gate = new(1, 1);    // web request đến từ nhiều thread: tuần tự hóa trên một channel

    public async Task PublishAsync(EventEnvelope evt, CancellationToken ct)
    {
        var props = new BasicProperties
        {
            ContentType = "application/json",
            DeliveryMode = DeliveryModes.Persistent,
            MessageId = evt.MessageId,                   // tạo một lần cùng sự kiện, giữ nguyên khi gửi lại
            Type = evt.Type,
            CorrelationId = evt.CorrelationId,
            Timestamp = new AmqpTimestamp(evt.OccurredAt.ToUnixTimeSeconds()),
        };

        var delay = TimeSpan.FromMilliseconds(200);
        for (var attempt = 1; ; attempt++)
        {
            using var timeout = CancellationTokenSource.CreateLinkedTokenSource(ct);
            timeout.CancelAfter(TimeSpan.FromSeconds(5));
            await _gate.WaitAsync(timeout.Token);
            try
            {
                await channel.BasicPublishAsync(evt.Exchange, evt.RoutingKey, mandatory: true, props, evt.Body, timeout.Token);
                return;
            }
            catch (PublishException ex) when (ex.IsReturn)
            {
                log.LogError("Không định tuyến được {Type} ({Key}), id {Id}", evt.Type, evt.RoutingKey, evt.MessageId);
                throw new UnroutableMessageException(evt.MessageId);   // không retry: retry cũng không khớp
            }
            catch (Exception ex) when (ex is PublishException or OperationCanceledException or AlreadyClosedException
                                       && attempt < 3 && !ct.IsCancellationRequested)
            {
                log.LogWarning(ex, "Publish {Id} thất bại lần {Attempt}, thử lại", evt.MessageId, attempt);
            }
            finally { _gate.Release(); }

            await Task.Delay(delay, ct);
            delay *= 2;
        }
    }
}
```

- Lỗi tạm thời (nack, timeout, mất kết nối) → retry tối đa 3 lần với backoff, **cùng `MessageId`**. Hết lượt thì exception đi ra ngoài: caller quyết định (trả lỗi, hoặc chuyển sang outbox).
- Return (không định tuyến được) → không retry, ném lỗi rõ ràng.
- Khóa `_gate` làm các publish **tuần tự** trên một channel: đủ cho vài trăm đến vài nghìn sự kiện mỗi giây trong mạng nội bộ. Cần hơn thì dùng **pool channel** hoặc gom gửi theo lô qua outbox relay ([bài 12](12-outbox-inbox.md)).

> ⚠️ Kể cả với publisher này, kịch bản ① (DB commit xong, app crash trước khi publish) vẫn mất sự kiện. Đó là việc của Transactional Outbox ở [bài 12](12-outbox-inbox.md).

### Tổng kết các lớp bảo đảm

| Muốn đảm bảo | Cần | Thiếu thì |
|---|---|---|
| Message sống qua broker restart | Durable/quorum queue + persistent message | Mất khi restart |
| Broker đã thật sự nhận | Publisher confirms | Mất khi mạng/broker lỗi mà không biết |
| Message vào ít nhất một queue | `mandatory` (producer biết) và/hoặc alternate exchange (vận hành biết) | Bị bỏ âm thầm khi sai routing key |
| Không treo khi broker quá tải | Timeout + lắng nghe blocked + tách connection | Request treo, consumer không ack được |
| Gửi lại an toàn | `message_id` ổn định + consumer idempotent | Xử lý trùng (gửi 2 email, trừ kho 2 lần) |
| Không mất khi app crash giữa DB và publish | Transactional Outbox | Dữ liệu DB và message lệch nhau |

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Coi `BasicPublish` trả về là "đã gửi thành công" | Mất message không dấu vết | Publisher confirms |
| Confirms nhưng không `mandatory`/AE | Message sai routing key vẫn được ack | `mandatory = true` hoặc alternate exchange |
| Message transient vào classic durable queue | Mất khi restart | `DeliveryMode = Persistent` |
| Sinh `MessageId` mới mỗi lần retry | Consumer không nhận ra bản trùng | Sinh một lần cùng sự kiện |
| Publish không timeout | Request treo khi broker bị chặn | `CancellationToken` với timeout / `waitForConfirmsOrDie(timeout)` |
| Dùng chung connection cho publish và consume | Khi bị chặn, ack cũng kẹt | Connection riêng cho publisher |
| Dùng `tx.select` cho độ tin cậy | Rất chậm | Publisher confirms |
| Retry vô hạn khi return | Vòng lặp vô ích | Return là lỗi cấu hình: báo lỗi, không retry |
| Không giới hạn số message chờ confirm | Dồn bộ nhớ khi broker chậm | `ThrottlingRateLimiter` / giới hạn kích thước bảng outstanding |

---

## 💼 Câu hỏi phỏng vấn

**1. Publisher confirms là gì? Broker ack khi nào?**
<details><summary>Đáp án</summary>

Chế độ trên channel cho phép broker xác nhận (ack) hoặc từ chối (nack) từng message đã publish, theo số thứ tự. Ack khi broker đã nhận trách nhiệm: với quorum queue là khi đa số bản sao ghi đĩa; với classic durable + persistent là khi ghi đĩa; với message không định tuyến được là ngay sau khi xác định (return gửi trước nếu có `mandatory`); với nhiều queue là khi tất cả đã nhận.
</details>

**2. Ack của publisher confirm có nghĩa là message đã vào queue không?**
<details><summary>Đáp án</summary>

Không nhất thiết. Message không định tuyến được vẫn được ack. Muốn biết message đã vào ít nhất một queue, phải publish với `mandatory = true` (nhận return nếu không khớp) hoặc dùng alternate exchange.
</details>

**3. Connection đứt khi còn message chưa nhận confirm thì sao?**
<details><summary>Đáp án</summary>

Trạng thái các message đó không xác định: broker có thể đã nhận hoặc chưa. Automatic recovery không gửi lại chúng. Producer phải gửi lại (với cùng message ID), chấp nhận khả năng trùng; consumer phải idempotent để xử lý trùng.
</details>

**4. So sánh publisher confirms và transaction AMQP.**
<details><summary>Đáp án</summary>

Cả hai đảm bảo broker đã nhận message. Transaction (`tx.select/commit`) là đồng bộ, mỗi commit chờ đồng bộ đĩa, rất chậm. Confirms nhẹ hơn, cho phép bất đồng bộ và theo lô, nên là cách được khuyến nghị. Transaction AMQP không liên quan đến transaction database.
</details>

**5. Vì sao nên tách connection publish và connection consume?**
<details><summary>Đáp án</summary>

Khi broker chạm ngưỡng bộ nhớ/đĩa, nó chặn các connection đang publish. Nếu consumer dùng chung connection đó, ack cũng bị kẹt, queue không được xả, broker khó thoát khỏi alarm. Tách connection để consumer vẫn hoạt động.
</details>

**6. Có những chiến lược chờ confirm nào? Chọn thế nào?**
<details><summary>Đáp án</summary>

Đồng bộ từng message (đơn giản, thông lượng thấp, hợp với request web publish một sự kiện), theo lô (nhanh hơn, nack thì phải gửi lại cả lô), bất đồng bộ với bảng outstanding và callback (nhanh nhất, phức tạp hơn, hợp với relay/job gửi nhiều message). Giới hạn số message chờ confirm để tránh dồn bộ nhớ.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Gửi 1.000 message transient vào classic durable queue, restart broker, đếm còn bao nhiêu. Lặp lại với persistent.
2. Publish với `mandatory = true` tới routing key không có binding; bắt được return ở cả C# và Java.

**Trung bình**
3. Đo thời gian gửi 10.000 message theo ba cách: không confirm, confirm đồng bộ từng message, confirm bất đồng bộ (C# chờ theo lô / Java `ConfirmListener`). Ghi bảng kết quả.
4. Trong lúc producer đang gửi liên tục có confirm, `docker restart` broker. Đếm số message producer cho là thành công, số message thực có trong queue, và số bị trùng sau khi producer gửi lại.

**Nâng cao**
5. Giảm `vm_memory_high_watermark` để broker chặn publish. Xác nhận: publish không timeout sẽ treo; publish có timeout báo lỗi; consumer trên connection riêng vẫn ack được.
6. Viết `ReliableEventPublisher` bản Java thuần (amqp-client) với confirm bất đồng bộ, giới hạn 500 message outstanding, gửi lại khi nack, và test bằng cách đặt queue `x-max-length` + `reject-publish`.

---

## 🔗 Tài liệu tham khảo

- [RabbitMQ: Consumer Acknowledgements and Publisher Confirms](https://www.rabbitmq.com/docs/confirms)
- [RabbitMQ Tutorial 7: Publisher Confirms (.NET, Java)](https://www.rabbitmq.com/tutorials)
- [RabbitMQ: Reliability Guide](https://www.rabbitmq.com/docs/reliability)
- [RabbitMQ: Blocked Connection Notifications](https://www.rabbitmq.com/docs/connection-blocked)
- [RabbitMQ .NET Client: Automatic Recovery](https://www.rabbitmq.com/client-libraries/dotnet-api-guide#recovery) · [Java Client: Automatic Recovery](https://www.rabbitmq.com/client-libraries/java-api-guide#recovery)
- [Spring AMQP: Publisher Confirms and Returns](https://docs.spring.io/spring-amqp/reference/amqp/template.html#template-confirms)
- Liên quan trong repo: [Bài 3: Alternate exchange](03-exchanges-routing.md) · [Bài 4: Overflow](04-queues.md)
