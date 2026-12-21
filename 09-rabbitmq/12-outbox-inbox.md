# Bài 12: Transactional Outbox & Inbox ⭐

> Chuyên đề: RabbitMQ · [← Bài trước](11-dotnet-client-masstransit.md) · [Roadmap](ROADMAP.md) · [Bài sau →](13-testing.md)

> **Bối cảnh:** Từ bài 1 tới giờ, `OrderService` vẫn mang một lỗ hổng đã được nhắc nhiều lần: **lưu đơn vào DB rồi mới publish `OrderPlaced`**. Pod bị OOM-kill đúng giữa hai bước: đơn đã có trong DB, khách đã thấy "Đặt hàng thành công", nhưng sự kiện không bao giờ được gửi. Kho không giữ hàng, email không đi, giao hàng không biết. Đảo thứ tự (publish trước, commit sau) còn tệ hơn: commit lỗi (vi phạm ràng buộc, deadlock) thì một sự kiện "ma" về đơn hàng **không tồn tại** đã bay đi. Publisher confirms ([bài 5](05-reliable-publishing.md)) không giải quyết được chuyện này, vì vấn đề nằm ở chỗ **hai hệ thống (DB và broker) không cùng một transaction**. Bài này giải bằng **Transactional Outbox** ở phía gửi và **Inbox** ở phía nhận.

## 🎯 Mục tiêu

- Giải thích **dual write** và vì sao không giải bằng transaction phân tán (2PC).
- Cài **Transactional Outbox**: bảng outbox, ghi cùng transaction nghiệp vụ, **relay** đẩy sang RabbitMQ.
- So sánh các cách relay: polling, polling + tín hiệu, CDC (Debezium).
- Cài **Inbox** ở phía consumer: chống trùng trong transaction, và biến thể "lưu trước, xử lý sau".
- Hiểu vì sao outbox + at-least-once + inbox = **hiệu quả exactly-once**; xử lý thứ tự và dọn dẹp.
- Biết các lựa chọn có sẵn: MassTransit / Wolverine outbox (.NET), Spring Modulith (Java).

## 🧰 Chuẩn bị

- Publisher confirms ([bài 5](05-reliable-publishing.md)), consumer idempotent ([bài 6](06-reliable-consuming.md)), phong bì message ([bài 9](09-message-design.md)).
- PostgreSQL; EF Core (C#), Spring Data JPA / `JdbcTemplate` (Java). Index: [Database Index](../05-database-index/ROADMAP.md).

---

## 📚 Lý thuyết

### 1. Dual write

```
Cách A: commit rồi publish                    Cách B: publish rồi commit
BEGIN; INSERT orders; COMMIT  ✅               publish OrderPlaced          ✅
   💥 crash / broker lỗi                       BEGIN; INSERT orders; COMMIT ❌ (deadlock, unique...)
publish OrderPlaced           ❌ không bao giờ
→ đơn có trong DB, không ai biết               → sự kiện về đơn không tồn tại ("sự kiện ma")
```

Mọi biến thể "thử thật kỹ" (retry publish, publish trong `finally`, `@TransactionalEventListener(AFTER_COMMIT)`) đều vẫn hở: process có thể chết **giữa** hai bước, và bộ nhớ của process chết theo.

**Vì sao không dùng transaction phân tán (2PC/XA)?** RabbitMQ không tham gia XA; kể cả với broker hỗ trợ, 2PC làm chậm, giữ khóa lâu, phụ thuộc vào coordinator, và hầu như không ai dùng cho microservice hiện đại.

### 2. Transactional Outbox

Ý tưởng: **chỉ ghi vào một hệ thống** (DB) trong transaction nghiệp vụ. Sự kiện được ghi vào bảng **outbox** cùng transaction; một tiến trình khác (**relay**) đọc outbox và publish sang RabbitMQ.

```
┌──────────── OrderService ────────────┐
│ BEGIN                                │
│   INSERT INTO orders ...             │       ┌─────────── Relay ────────────┐
│   INSERT INTO outbox_messages ...    │──────▶│ đọc outbox chưa gửi          │── publish (confirm) ──▶ RabbitMQ
│ COMMIT  (cả hai, hoặc không gì cả)   │  DB   │ đánh dấu published_at        │
└──────────────────────────────────────┘       └──────────────────────────────┘
```

Tính chất:
- Đơn được lưu ⇔ sự kiện được lưu (cùng transaction). Không còn "mất" hay "ma".
- Relay publish **ít nhất một lần**: nếu relay chết sau khi publish nhưng trước khi đánh dấu, nó sẽ publish lại → **trùng**. Consumer phải idempotent (inbox).
- **Tăng độ sẵn sàng**: RabbitMQ sập một giờ, `OrderService` **vẫn nhận đơn** bình thường; sự kiện nằm trong outbox và được gửi bù khi broker sống lại.

Bảng outbox (PostgreSQL):

```sql
CREATE TABLE outbox_messages (
    id             uuid        PRIMARY KEY,           -- cũng là message_id (ổn định qua mọi lần gửi lại)
    aggregate_type text        NOT NULL,              -- 'order'
    aggregate_id   text        NOT NULL,              -- '1042'
    type           text        NOT NULL,              -- 'sales.order-placed.v1'
    exchange       text        NOT NULL,              -- 'sales.events'
    routing_key    text        NOT NULL,              -- 'order.placed'
    payload        jsonb       NOT NULL,
    headers        jsonb,                             -- correlation_id, traceparent...
    occurred_at    timestamptz NOT NULL,
    published_at   timestamptz,
    attempts       int         NOT NULL DEFAULT 0,
    last_error     text
);

-- relay chỉ quét các dòng chưa gửi: partial index nhỏ và nhanh
CREATE INDEX ix_outbox_unpublished ON outbox_messages (occurred_at) WHERE published_at IS NULL;
```

Lưu `traceparent` trong `headers` để trace của request đặt hàng nối tiếp sang consumer, dù sự kiện được relay gửi đi sau đó.

### 3. Relay: ba cách

| Cách | Hoạt động | Độ trễ | Ghi chú |
|---|---|---|---|
| **Polling** | Mỗi N ms: lấy một lô dòng chưa gửi, publish (có confirm), đánh dấu | ≈ chu kỳ poll (vài trăm ms) | Đơn giản, dùng được với mọi DB; tải DB tăng theo tần suất poll |
| **Polling + tín hiệu** | Sau khi commit, báo cho relay "có việc" (tín hiệu trong process, hoặc PostgreSQL `LISTEN/NOTIFY`); poll chậm làm dự phòng | Vài ms | Cách thực dụng nhất cho phần lớn hệ thống |
| **CDC (Change Data Capture)** | Debezium đọc **transaction log** của DB (PostgreSQL WAL) và đẩy các dòng outbox ra broker (Debezium Server có sink RabbitMQ; phổ biến hơn với Kafka) | Thấp | Không poll DB, thứ tự theo log; nhưng thêm hạ tầng (Debezium, cấu hình replication slot) |

**Nhiều instance relay chạy cùng lúc** (mỗi pod `OrderService` một relay): dùng `SELECT ... FOR UPDATE SKIP LOCKED` để mỗi relay lấy một lô **khác nhau** mà không chặn nhau.

```sql
SELECT * FROM outbox_messages
WHERE published_at IS NULL
ORDER BY occurred_at
LIMIT 100
FOR UPDATE SKIP LOCKED;
```

> ⚠️ **Thứ tự:** nhiều relay song song + `SKIP LOCKED` có thể publish `order.paid` của đơn 1042 **trước** `order.placed` của cùng đơn. Nếu consumer cần thứ tự theo aggregate: hoặc chỉ chạy **một** relay (leader election, hoặc advisory lock của PostgreSQL), hoặc chia relay theo `hash(aggregate_id)`, hoặc (bền vững nhất) consumer tự xử lý sai thứ tự bằng `version` ([bài 6](06-reliable-consuming.md)).

**Dọn outbox:** xóa dòng đã gửi sau N ngày (giữ lại một thời gian để điều tra và replay), hoặc partition bảng theo thời gian rồi drop partition cũ. Bảng outbox phình to làm chậm cả transaction nghiệp vụ.

**Giám sát:** metric quan trọng nhất là **tuổi của dòng chưa gửi lâu nhất** (`now() - min(occurred_at) WHERE published_at IS NULL`). Tăng dần nghĩa là relay chết hoặc broker không nhận; cảnh báo khi vượt vài phút.

### 4. Inbox ở phía consumer

Inbox là tên gọi cho việc **ghi nhận message đã nhận/đã xử lý** trong DB của consumer. Có hai kiểu:

**Kiểu 1: chống trùng trong transaction nghiệp vụ** (đã làm ở [bài 6](06-reliable-consuming.md)):

```
nhận → BEGIN; INSERT inbox(consumer, message_id) ON CONFLICT DO NOTHING;
              nếu trùng → ROLLBACK, ack
              xử lý nghiệp vụ; COMMIT → ack
```

**Kiểu 2: lưu trước, xử lý sau (store-then-process):**

```
nhận → INSERT inbox(message_id, type, payload, status='received') ON CONFLICT DO NOTHING → ack ngay
worker khác: lấy dòng 'received' (SKIP LOCKED) → xử lý trong transaction → status='processed'
```

| | Kiểu 1 | Kiểu 2 |
|---|---|---|
| Độ phức tạp | Thấp | Cao hơn (thêm worker, trạng thái) |
| Message rời broker | Sau khi xử lý xong | Ngay khi đã lưu vào DB |
| Retry | Qua broker (bài 7) | Qua DB: lịch retry, trạng thái, truy vấn được bằng SQL |
| Xử lý theo thứ tự aggregate | Khó | Dễ hơn: worker lấy theo `aggregate_id`, `ORDER BY` |
| Hợp với | Hầu hết consumer | Xử lý dài/phức tạp, cần thứ tự, hoặc muốn tách hẳn tốc độ nhận và tốc độ xử lý |

### 5. Ghép lại: "exactly-once về hiệu quả"

```
Producer DB transaction            Relay                    RabbitMQ           Consumer DB transaction
[orders + outbox] ── at-least-once publish (confirm) ──▶ [queue] ── at-least-once ──▶ [inbox dedup + nghiệp vụ]
   không mất                 có thể trùng                  quorum              trùng bị loại
```

Mỗi bước riêng lẻ chỉ là at-least-once; chuỗi **outbox → confirm → quorum queue → ack sau commit → inbox** cho kết quả nghiệp vụ như thể mỗi sự kiện được xử lý **đúng một lần**.

### 6. Đừng nhầm với `@TransactionalEventListener`

Spring `@TransactionalEventListener(phase = AFTER_COMMIT)` (đã gặp ở [Spring bài 10](../02-spring-boot/10-async-messaging.md)) chạy listener **sau khi commit**, trong cùng process. Nó loại được "sự kiện ma" (cách B), nhưng **không** loại được "mất sự kiện" (cách A): process chết sau commit, trước khi listener publish xong, thì sự kiện mất. Nó **không phải** outbox. Tương tự cho domain event dispatch sau `SaveChanges` của EF Core.

---

## 💻 Code

### C#: ghi outbox cùng transaction (EF Core)

```csharp
public sealed class OutboxMessage
{
    public Guid Id { get; init; }
    public required string AggregateType { get; init; }
    public required string AggregateId { get; init; }
    public required string Type { get; init; }
    public required string Exchange { get; init; }
    public required string RoutingKey { get; init; }
    public required string Payload { get; init; }        // jsonb
    public string? Headers { get; init; }                // jsonb
    public DateTimeOffset OccurredAt { get; init; }
    public DateTimeOffset? PublishedAt { get; set; }
    public int Attempts { get; set; }
    public string? LastError { get; set; }

    public static OutboxMessage For<T>(string aggregateType, string aggregateId, string type,
                                       string exchange, string routingKey, T payload) => new()
    {
        Id = Guid.CreateVersion7(),                      // UUID v7: tăng theo thời gian, tốt cho index
        AggregateType = aggregateType, AggregateId = aggregateId, Type = type,
        Exchange = exchange, RoutingKey = routingKey,
        Payload = JsonSerializer.Serialize(payload, MessageJson.Options),
        Headers = JsonSerializer.Serialize(new Dictionary<string, string?> { ["traceparent"] = Activity.Current?.Id }),
        OccurredAt = DateTimeOffset.UtcNow,
    };
}

public sealed class OrderService(SalesDb db, IOutboxSignal signal)
{
    public async Task<long> PlaceOrderAsync(PlaceOrder cmd, CancellationToken ct)
    {
        await using var tx = await db.Database.BeginTransactionAsync(ct);

        var order = Order.Create(cmd);
        db.Orders.Add(order);
        await db.SaveChangesAsync(ct);                   // cần Id (identity) của đơn

        db.OutboxMessages.Add(OutboxMessage.For("order", order.Id.ToString(), MessageTypes.OrderPlacedV1,
            "sales.events", "order.placed", OrderPlacedV1.From(order)));
        await db.SaveChangesAsync(ct);

        await tx.CommitAsync(ct);                        // đơn và outbox cùng commit, hoặc cùng rollback
        signal.Notify();                                 // đánh thức relay (tùy chọn, mục 3)
        return order.Id;
    }
}
```

> ⚠️ Hai lần `SaveChangesAsync` phải nằm trong **cùng một** transaction như trên; thiếu `BeginTransactionAsync` thì đó lại là dual write giữa hai transaction. Cách gọn hơn: sinh ID phía ứng dụng (UUID v7, HiLo) để chỉ cần **một** `SaveChangesAsync`, vì bản thân một lần `SaveChangesAsync` đã chạy trong một transaction.

### C#: relay polling + tín hiệu

```csharp
public interface IOutboxSignal { void Notify(); ValueTask WaitAsync(TimeSpan timeout, CancellationToken ct); }

public sealed class OutboxSignal : IOutboxSignal
{
    private readonly Channel<bool> _channel = Channel.CreateBounded<bool>(
        new BoundedChannelOptions(1) { FullMode = BoundedChannelFullMode.DropWrite });

    public void Notify() => _channel.Writer.TryWrite(true);

    public async ValueTask WaitAsync(TimeSpan timeout, CancellationToken ct)
    {
        using var cts = CancellationTokenSource.CreateLinkedTokenSource(ct);
        cts.CancelAfter(timeout);
        try { await _channel.Reader.ReadAsync(cts.Token); }
        catch (OperationCanceledException) when (!ct.IsCancellationRequested) { /* hết giờ: poll dự phòng */ }
    }
}

public sealed class OutboxRelay(IServiceScopeFactory scopes, RabbitPublisher publisher, IOutboxSignal signal,
                                ILogger<OutboxRelay> log) : BackgroundService
{
    private const int BatchSize = 100;

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            int sent;
            try { sent = await PublishBatchAsync(stoppingToken); }
            catch (Exception ex) when (ex is not OperationCanceledException)
            {
                log.LogError(ex, "Relay outbox lỗi");
                sent = 0;
            }
            if (sent < BatchSize)                                  // hết việc: chờ tín hiệu hoặc 2 giây
                await signal.WaitAsync(TimeSpan.FromSeconds(2), stoppingToken);
        }
    }

    private async Task<int> PublishBatchAsync(CancellationToken ct)
    {
        await using var scope = scopes.CreateAsyncScope();
        var db = scope.ServiceProvider.GetRequiredService<SalesDb>();
        await using var tx = await db.Database.BeginTransactionAsync(ct);

        var batch = await db.OutboxMessages
            .FromSql($"""
                SELECT * FROM outbox_messages
                WHERE published_at IS NULL
                ORDER BY occurred_at
                LIMIT {BatchSize}
                FOR UPDATE SKIP LOCKED
                """)
            .ToListAsync(ct);
        if (batch.Count == 0) return 0;

        // publish song song (pool channel, bài 11), mỗi task chờ confirm
        var results = await Task.WhenAll(batch.Select(async m =>
        {
            try
            {
                var props = new BasicProperties
                {
                    MessageId = m.Id.ToString(), Type = m.Type, ContentType = "application/json",
                    DeliveryMode = DeliveryModes.Persistent, AppId = "order-service",
                    Timestamp = new AmqpTimestamp(m.OccurredAt.ToUnixTimeSeconds()),
                    Headers = OutboxHeaders.Parse(m.Headers),
                };
                await publisher.PublishAsync(m.Exchange, m.RoutingKey, props, Encoding.UTF8.GetBytes(m.Payload), ct);
                return (Message: m, Error: (string?)null);
            }
            catch (Exception ex) { return (Message: m, Error: ex.Message); }
        }));

        var now = DateTimeOffset.UtcNow;
        foreach (var (m, error) in results)
        {
            m.Attempts++;
            if (error is null) m.PublishedAt = now;
            else m.LastError = error[..Math.Min(error.Length, 1000)];
        }
        await db.SaveChangesAsync(ct);
        await tx.CommitAsync(ct);

        var failed = results.Count(r => r.Error is not null);
        if (failed > 0) log.LogWarning("Outbox: {Failed}/{Total} message publish thất bại, sẽ thử lại", failed, batch.Count);
        return batch.Count - failed;
    }
}
```

- Transaction giữ khóa trên lô trong lúc publish: giữ **lô nhỏ** (50–200) để transaction ngắn (publish có confirm trong mạng nội bộ thường vài ms).
- Message publish lỗi vẫn `published_at IS NULL`, lần quét sau thử lại. Thêm điều kiện `attempts < N` và cảnh báo cho dòng vượt quá, để một message hỏng (ví dụ không định tuyến được) không chặn hệ thống mà cũng không bị lờ đi.

Dọn dẹp định kỳ:

```sql
DELETE FROM outbox_messages WHERE published_at < now() - interval '7 days';
```

### Java: Spring Boot

Ghi outbox cùng transaction:

```java
@Service
public class OrderService {
    private final OrderRepository orders;
    private final OutboxRepository outbox;
    private final ObjectMapper json;

    // constructor ...

    @Transactional
    public long placeOrder(PlaceOrder cmd) throws JsonProcessingException {
        var order = orders.save(Order.create(cmd));
        outbox.save(OutboxMessage.of("order", String.valueOf(order.getId()), "sales.order-placed.v1",
                "sales.events", "order.placed", json.writeValueAsString(OrderPlacedV1.from(order))));
        return order.getId();                            // order + outbox commit cùng lúc
    }
}
```

Relay với `JdbcTemplate` + `TransactionTemplate`:

```java
@Component
public class OutboxRelay {
    private final JdbcTemplate jdbc;
    private final TransactionTemplate tx;
    private final RabbitTemplate rabbit;                 // publisher-confirm-type: correlated, mandatory (bài 5)

    // constructor ...

    @Scheduled(fixedDelay = 500)
    public void relay() {
        tx.executeWithoutResult(status -> {
            List<OutboxRow> batch = jdbc.query("""
                SELECT id, type, exchange, routing_key, payload::text AS payload
                FROM outbox_messages
                WHERE published_at IS NULL AND attempts < 20
                ORDER BY occurred_at
                LIMIT 100
                FOR UPDATE SKIP LOCKED
                """, (rs, i) -> new OutboxRow(rs.getObject("id", UUID.class), rs.getString("type"),
                    rs.getString("exchange"), rs.getString("routing_key"), rs.getString("payload")));

            // gửi cả lô, sau đó chờ confirm
            var pending = new ArrayList<Map.Entry<OutboxRow, CorrelationData>>();
            for (var row : batch) {
                var correlation = new CorrelationData(row.id().toString());
                rabbit.send(row.exchange(), row.routingKey(), toMessage(row), correlation);
                pending.add(Map.entry(row, correlation));
            }
            for (var p : pending) {
                boolean ok;
                try {
                    var confirm = p.getValue().getFuture().get(5, TimeUnit.SECONDS);
                    ok = confirm.isAck() && p.getValue().getReturned() == null;
                } catch (Exception e) { ok = false; }

                if (ok) jdbc.update("UPDATE outbox_messages SET published_at = now(), attempts = attempts + 1 WHERE id = ?", p.getKey().id());
                else    jdbc.update("UPDATE outbox_messages SET attempts = attempts + 1, last_error = 'publish thất bại' WHERE id = ?", p.getKey().id());
            }
        });
    }

    private static Message toMessage(OutboxRow row) {
        var props = new MessageProperties();
        props.setMessageId(row.id().toString());
        props.setType(row.type());
        props.setContentType(MessageProperties.CONTENT_TYPE_JSON);
        props.setDeliveryMode(MessageDeliveryMode.PERSISTENT);
        props.setAppId("order-service");
        return new Message(row.payload().getBytes(StandardCharsets.UTF_8), props);
    }

    record OutboxRow(UUID id, String type, String exchange, String routingKey, String payload) {}
}
```

> 💡 `@Scheduled` cần `@EnableScheduling`. Mỗi instance ứng dụng đều chạy relay; `SKIP LOCKED` giúp chúng không giành nhau, nhưng nhớ vấn đề thứ tự ở mục 3.

**Spring Modulith** (tùy chọn): module `spring-modulith-events` lưu sự kiện của `ApplicationEventPublisher` vào một bảng "event publication registry" cùng transaction, và có thể **externalize** sự kiện sang broker (Kafka, AMQP, JMS...). Đánh dấu sự kiện bằng `@Externalized("sales.events::order.placed")` (đích `::` routing key) và thêm module AMQP tương ứng; Spring Modulith lo phần ghi bền và gửi lại sự kiện chưa hoàn tất khi khởi động. Kiểm tra tài liệu Spring Modulith cho phiên bản bạn dùng trước khi áp dụng.

### Có sẵn trong framework .NET

| Framework | Outbox / Inbox |
|---|---|
| MassTransit | `AddEntityFrameworkOutbox<TDbContext>(o => { o.UsePostgres(); o.UseBusOutbox(); })`: bus outbox (publish trong transaction EF Core), consumer outbox + inbox (chống trùng) |
| Wolverine | Durable outbox/inbox với EF Core hoặc Marten |
| NServiceBus | Outbox (thương mại) |

Dùng framework giúp tránh tự viết, nhưng cùng cân nhắc giấy phép và tương tác ở [bài 11](11-dotnet-client-masstransit.md).

---

## 🛒 Áp dụng vào bookstore

**Luồng đặt hàng sau khi có outbox:**

```
POST /orders
  └─ BEGIN
       INSERT orders (1042)
       INSERT outbox_messages (OrderPlaced, id = 0193f2...)
     COMMIT                                   ← trả 201 cho khách ngay ở đây
  └─ signal.Notify()

OutboxRelay (≈ vài ms sau)
  └─ SELECT ... FOR UPDATE SKIP LOCKED → publish (confirm) → published_at = now()

NotificationService / LoyaltyService ...
  └─ inbox dedup theo message_id = 0193f2... → xử lý → ack
```

**Kịch bản sự cố và kết quả:**

| Sự cố | Trước (publish trực tiếp) | Sau (outbox + inbox) |
|---|---|---|
| Pod chết giữa commit và publish | Mất sự kiện | Relay của pod khác (hoặc pod mới) gửi |
| Commit thất bại | Có thể có "sự kiện ma" | Không có sự kiện (rollback cùng đơn) |
| RabbitMQ sập 30 phút | Đặt hàng lỗi hoặc mất sự kiện | Đặt hàng **vẫn chạy**; outbox dồn rồi gửi bù |
| Relay publish xong, chết trước khi đánh dấu | (không áp dụng) | Gửi lại → consumer bỏ bản trùng nhờ inbox |

**Giám sát cần thêm:**

| Metric | Truy vấn | Cảnh báo khi |
|---|---|---|
| Tuổi dòng chưa gửi lâu nhất | `SELECT now() - min(occurred_at) FROM outbox_messages WHERE published_at IS NULL` | > 2 phút |
| Số dòng chưa gửi | `count(*) WHERE published_at IS NULL` | Tăng liên tục |
| Dòng vượt số lần thử | `count(*) WHERE published_at IS NULL AND attempts >= 20` | > 0 |
| Kích thước bảng outbox | `pg_total_relation_size('outbox_messages')` | Dọn dẹp không chạy |

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Publish trực tiếp sau commit (kể cả `AFTER_COMMIT` listener) và coi là đủ | Mất sự kiện khi process chết | Outbox |
| Ghi outbox ở transaction khác với dữ liệu nghiệp vụ | Lại là dual write | Cùng một transaction |
| Sinh `message_id` mới mỗi lần relay gửi lại | Consumer không chống trùng được | `message_id` = ID dòng outbox |
| Relay giữ transaction quá lâu (lô lớn, publish không timeout) | Khóa kéo dài, ảnh hưởng ghi outbox | Lô nhỏ, timeout cho confirm |
| Nhiều relay không có `SKIP LOCKED` | Publish trùng hàng loạt hoặc chặn nhau | `FOR UPDATE SKIP LOCKED` |
| Giả định relay song song giữ thứ tự | Consumer nhận `paid` trước `placed` | Một relay / chia theo aggregate / consumer xử lý theo version |
| Không dọn outbox | Bảng phình, transaction nghiệp vụ chậm | Xóa định kỳ hoặc partition theo thời gian |
| Không giám sát outbox | Relay chết âm thầm, sự kiện dồn hàng giờ | Cảnh báo tuổi dòng chưa gửi |
| Message hỏng retry vô hạn trong outbox | Tốn tài nguyên, che vấn đề | Giới hạn `attempts`, cảnh báo, xử lý tay |
| Consumer không có inbox/idempotent | Trùng do relay gửi lại | Inbox ([bài 6](06-reliable-consuming.md)) |

---

## 💼 Câu hỏi phỏng vấn

**1. Dual write là gì? Vì sao publisher confirms không giải quyết được?**
<details><summary>Đáp án</summary>

Ghi vào hai hệ thống (DB và broker) không cùng một transaction: process có thể chết giữa hai bước, gây mất sự kiện (commit rồi chưa publish) hoặc sự kiện ma (publish rồi commit thất bại). Publisher confirms chỉ đảm bảo broker nhận message khi đã publish; nó không làm hai thao tác trở thành nguyên tử.
</details>

**2. Transactional Outbox hoạt động thế nào? Đảm bảo gì và không đảm bảo gì?**
<details><summary>Đáp án</summary>

Sự kiện được ghi vào bảng outbox cùng transaction với dữ liệu nghiệp vụ; relay đọc outbox, publish (có confirm) rồi đánh dấu đã gửi. Đảm bảo: dữ liệu lưu ⇔ sự kiện lưu, sự kiện sẽ được gửi ít nhất một lần, broker sập không chặn nghiệp vụ. Không đảm bảo: không trùng (relay có thể gửi lại), thứ tự khi relay chạy song song. Consumer phải idempotent.
</details>

**3. So sánh relay polling và CDC.**
<details><summary>Đáp án</summary>

Polling: truy vấn định kỳ các dòng chưa gửi (`FOR UPDATE SKIP LOCKED` khi nhiều instance), đơn giản, mọi DB đều làm được, độ trễ theo chu kỳ poll (giảm bằng tín hiệu/LISTEN-NOTIFY), tạo tải truy vấn. CDC (Debezium): đọc transaction log, không poll, độ trễ thấp, thứ tự theo log, nhưng thêm hạ tầng và cấu hình replication.
</details>

**4. Inbox là gì? Hai kiểu inbox khác nhau thế nào?**
<details><summary>Đáp án</summary>

Ghi nhận message đã nhận/xử lý trong DB của consumer để chống trùng. Kiểu 1: insert message_id vào bảng dedup trong cùng transaction với xử lý nghiệp vụ, trùng thì bỏ qua; ack sau commit. Kiểu 2: lưu cả message vào inbox rồi ack ngay, worker khác xử lý từ DB; phức tạp hơn nhưng retry và thứ tự kiểm soát được bằng DB.
</details>

**5. `@TransactionalEventListener(AFTER_COMMIT)` có phải outbox không?**
<details><summary>Đáp án</summary>

Không. Nó chạy sau commit trong cùng process nên tránh được sự kiện ma, nhưng nếu process chết sau commit và trước khi publish xong thì sự kiện mất, vì không có gì được lưu bền để gửi lại. Outbox lưu sự kiện vào DB trong transaction.
</details>

**6. Làm sao đạt "exactly-once" trong hệ thống dùng RabbitMQ?**
<details><summary>Đáp án</summary>

Không đạt được exactly-once ở tầng truyền tin; đạt hiệu quả tương đương bằng: outbox (không mất ở phía gửi) + publisher confirms + queue bền (quorum) + ack sau commit (không mất ở phía nhận) + inbox/idempotent (loại bản trùng phát sinh từ mọi lần gửi lại).
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Tạo bảng `outbox_messages` và partial index; ghi đơn + outbox trong một transaction (C# hoặc Java). Kiểm tra rollback đơn thì không có dòng outbox.
2. Cài relay polling đơn giản (một instance, không `SKIP LOCKED`), xác nhận sự kiện tới queue và `published_at` được cập nhật.

**Trung bình**
3. Chạy 3 instance relay với `FOR UPDATE SKIP LOCKED`, sinh 10.000 dòng outbox; đếm số message trong queue (phải ≥ 10.000) và số bản trùng.
4. Tắt RabbitMQ 2 phút trong lúc tạo đơn liên tục: xác nhận API vẫn trả thành công, outbox dồn, và mọi sự kiện được gửi bù sau khi broker sống lại. Vẽ biểu đồ "tuổi dòng chưa gửi" trong thời gian đó.

**Nâng cao**
5. Thêm tín hiệu: C# dùng `OutboxSignal` trong process; Java dùng PostgreSQL `LISTEN/NOTIFY` (trigger `pg_notify` khi insert outbox). Đo độ trễ từ lúc commit đến lúc consumer nhận, so với polling 500 ms.
6. Cài inbox kiểu 2 cho `ShippingService`: lưu message vào `inbox_messages`, ack ngay; worker xử lý theo `aggregate_id` đúng thứ tự với lịch retry lưu trong DB. So sánh với retry qua broker ở [bài 7](07-retry-dead-letter.md).

---

## 🔗 Tài liệu tham khảo

- Chris Richardson: [Pattern: Transactional outbox](https://microservices.io/patterns/data/transactional-outbox.html) · [Polling publisher](https://microservices.io/patterns/data/polling-publisher.html) · [Transaction log tailing](https://microservices.io/patterns/data/transaction-log-tailing.html)
- [Debezium: Outbox Event Router](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html) · [Debezium Server (sinks)](https://debezium.io/documentation/reference/stable/operations/debezium-server.html)
- [PostgreSQL: SELECT ... FOR UPDATE SKIP LOCKED](https://www.postgresql.org/docs/current/sql-select.html#SQL-FOR-UPDATE-SHARE) · [LISTEN/NOTIFY](https://www.postgresql.org/docs/current/sql-notify.html)
- [Spring Modulith: Working with Application Events (event publication registry, externalization)](https://docs.spring.io/spring-modulith/reference/events.html)
- [MassTransit: Transactional Outbox](https://masstransit.io/documentation/patterns/transactional-outbox) · [Wolverine: Durable messaging](https://wolverinefx.net/guide/durability/)
- Liên quan trong repo: [Bài 5](05-reliable-publishing.md) · [Bài 6](06-reliable-consuming.md) · [Spring bài 10 (Outbox sơ lược)](../02-spring-boot/10-async-messaging.md) · [ASP.NET Core bài 11](../08-aspnet-core/11-background-messaging.md)
