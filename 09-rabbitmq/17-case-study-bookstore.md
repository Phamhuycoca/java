# Bài 17: Case study – Luồng đặt hàng bookstore 🏆

> Chuyên đề: RabbitMQ · [← Bài trước](16-operations-security.md) · [Roadmap](ROADMAP.md)

> **Bối cảnh:** Bookstore lúc đầu xử lý đặt hàng trong một HTTP request: ghi đơn, gọi Inventory, gọi cổng thanh toán, gửi email, gọi hãng vận chuyển. Request trung bình mất 4 giây. Mỗi khi cổng thanh toán chậm hay SMTP lỗi, khách nhận `500` dù tiền có thể đã bị trừ. Đội kỹ thuật quyết định tách thành các service giao tiếp qua RabbitMQ. Bài này ghép toàn bộ những gì đã học (topology, publish/consume tin cậy, retry/DLQ, outbox/inbox, thiết kế message, kiểm thử, cluster, giám sát) thành **một luồng hoàn chỉnh**: đặt hàng → giữ kho → thanh toán → email → giao hàng. Phần cuối là năm sự cố thật và cách hệ thống được sửa sau mỗi lần.

## 🎯 Mục tiêu

- Thiết kế luồng nghiệp vụ nhiều bước dạng **saga choreography**: mỗi service phản ứng với sự kiện, có **bước bù trừ** (compensation) khi thất bại.
- Xây **topology hoàn chỉnh** cho bookstore: exchange, queue, retry, DLQ, policy, quyền.
- Viết handler điển hình: **inbox + nghiệp vụ + outbox trong một transaction** (C# và Java).
- Xử lý **sự kiện đến sai thứ tự, trùng lặp, đến muộn** bằng state machine của đơn hàng.
- So sánh choreography với **orchestration**, biết khi nào nên đổi.
- Rút kinh nghiệm từ các sự cố: email trùng, thanh toán sau khi đơn bị hủy, poison message, tồn đọng ngày sale, node chết khi deploy.

## 🧰 Chuẩn bị

Bài này dùng kiến thức của **tất cả** các bài trước. Bảng ở cuối bài ("Bản đồ kiến thức") cho biết mỗi quyết định thiết kế đến từ bài nào.

---

## 📚 1. Luồng nghiệp vụ

```
Khách ──POST /orders──▶ OrderService
                         │ đơn PENDING + outbox(order.placed)          ──── 202 Accepted (orderId)
                         ▼
                    sales.events: order.placed
          ┌──────────────┼───────────────────────────┐
          ▼              ▼                           ▼
   InventoryService   NotificationService       (reporting, recommendation...)
   giữ kho            email "đã nhận đơn"
          │
          ├─ đủ hàng ──▶ inventory.events: stock.reserved
          │                     ▼
          │              PaymentService: trừ tiền
          │                ├─ OK  ──▶ payment.events: payment.succeeded ─┐
          │                └─ lỗi ──▶ payment.events: payment.failed ────┤
          │                                                             ▼
          └─ thiếu hàng ─▶ inventory.events: stock.rejected ───▶ OrderService (cập nhật trạng thái)
                                                                 ├─ PAID      ──▶ sales.events: order.paid
                                                                 └─ CANCELLED ──▶ sales.events: order.cancelled
   order.paid      ──▶ ShippingService (tạo vận đơn) ──▶ shipping.events: shipment.dispatched
                   ──▶ NotificationService (email "đã thanh toán"), LoyaltyService (cộng điểm)
   order.cancelled ──▶ InventoryService (nhả kho: bù trừ), PaymentService (hoàn tiền nếu đã trừ),
                       NotificationService (email "đơn bị hủy")
   shipment.dispatched ──▶ NotificationService (email "đang giao"), OrderService (SHIPPED)
```

### State machine của đơn hàng

```
           stock.rejected / payment.failed / hết hạn thanh toán
   PENDING ─────────────────────────────────────────────▶ CANCELLED
      │ payment.succeeded                                     ▲
      ▼                                                      │ (không bao giờ đi ngược)
     PAID ──shipment.dispatched──▶ SHIPPED ──▶ DELIVERED      │
      │                                                      │
      └── payment.succeeded đến khi đơn đã CANCELLED ─────────┘
          → không chuyển trạng thái; phát refund.requested (bù trừ)
```

Mọi chuyển trạng thái đi qua **một chỗ** (`Order.Apply(...)`), có kiểm tra trạng thái hiện tại. Đây là lớp bảo vệ trước các sự kiện đến sai thứ tự hoặc trùng ([bài 6](06-reliable-consuming.md)).

### Vì sao choreography?

| | Choreography (dùng ở đây) | Orchestration |
|---|---|---|
| Cách làm | Mỗi service nghe sự kiện và tự quyết định bước tiếp | Một orchestrator (OrderSaga) gửi **command** tới từng service, chờ kết quả |
| Ưu | Ít coupling, dễ thêm consumer mới (loyalty, recommendation) | Luồng nằm ở một chỗ, dễ đọc, dễ thêm timeout và bù trừ phức tạp |
| Nhược | Luồng rải ở nhiều service, khó thấy toàn cảnh | Orchestrator thành điểm trung tâm cần thiết kế kỹ |
| Bookstore | 4 bước, bù trừ đơn giản → choreography đủ dùng | Nếu thêm voucher, trả góp, chia đơn nhiều kho → cân nhắc chuyển sang orchestration (MassTransit saga state machine ở [bài 11](11-dotnet-client-masstransit.md), hoặc Temporal/Camunda) |

Để bù nhược điểm "khó thấy toàn cảnh": **tracing** (traceparent đi qua mọi message, [bài 9](09-message-design.md)) và **bảng `order_timeline`** do OrderService ghi lại mọi sự kiện liên quan tới đơn.

---

## 📚 2. Topology hoàn chỉnh

```
Exchange (publisher sở hữu)       Queue (consumer sở hữu)                       Binding
─────────────────────────────     ───────────────────────────────────────────   ──────────────────────
sales.events (topic)              inventory.sales-order-placed                  order.placed
  order.placed                    inventory.sales-order-cancelled               order.cancelled
  order.paid                      payment.sales-order-cancelled                 order.cancelled
  order.cancelled                 notification.sales-order-events               order.*
  refund.requested                shipping.sales-order-paid                     order.paid
                                  loyalty.sales-order-paid                      order.paid
                                  payment.sales-refund-requested                refund.requested
inventory.events (topic)          payment.inventory-stock-reserved              stock.reserved
  stock.reserved / stock.rejected sales.inventory-results                       stock.rejected
payment.events (topic)            sales.payment-results                         payment.*
  payment.succeeded / .failed
shipping.events (topic)           sales.shipping-events                         shipment.*
  shipment.dispatched / .delivered notification.shipping-shipment-dispatched    shipment.dispatched
sales.history (stream)            ← exchange-to-exchange từ sales.events (#), cho reporting và replay (bài 14)
AE của mọi *.events               bookstore.unrouted
Mỗi queue nghiệp vụ Q             Q.retry.1 (10s) · Q.retry.2 (1m) · Q.retry.3 (10m) · Q.dlq
```

Một số quyết định:
- **`notification.sales-order-events` bind `order.*`** thay vì ba queue riêng: NotificationService xử lý cùng một kiểu việc (gửi email), giữ thứ tự tương đối giữa các email của một đơn. Ngược lại, InventoryService tách `order-placed` và `order-cancelled` thành hai queue vì hai việc có tải và mức ưu tiên khác nhau (nhả kho phải chạy cả khi giữ kho đang dồn).
- **Mọi queue là quorum**, `x-delivery-limit = 20` qua policy, DLX trỏ tới `Q.dlq` ([bài 4](04-queues.md), [bài 7](07-retry-dead-letter.md)).
- **Operator policy** đặt trần `max-length-bytes` cho mọi queue trong vhost `bookstore`, để một consumer chết không kéo cả broker vào memory alarm ([bài 16](16-operations-security.md)).
- **Quyền**: mỗi service chỉ write vào exchange của miền mình, topic permissions giới hạn routing key; chỉ read các queue có tiền tố tên service.

Policy chung (đưa vào definitions trong Git, [bài 2](02-setup-tools.md)):

```bash
rabbitmqctl set_policy -p bookstore --apply-to quorum_queues business-queues \
  '^(inventory|payment|sales|notification|shipping|loyalty)\.[a-z-]+$' \
  '{"delivery-limit": 20, "dead-letter-strategy": "at-least-once", "overflow": "reject-publish"}' --priority 10

rabbitmqctl set_operator_policy -p bookstore --apply-to queues queue-cap '.*' \
  '{"max-length-bytes": 2147483648}' --priority 0
```

> DLX trỏ tới `Q.dlq` riêng của từng queue nên được khai báo bằng argument khi tạo queue (code ở bài 7), hoặc bằng policy riêng cho từng queue. `dead-letter-strategy: at-least-once` của quorum queue yêu cầu `overflow: reject-publish`.

---

## 💻 3. Handler điển hình: inbox + nghiệp vụ + outbox

Mọi consumer trong bookstore theo cùng một khuôn:

```
nhận message
  └─ BEGIN
       INSERT processed_messages (consumer, message_id) ON CONFLICT DO NOTHING
         └─ 0 dòng → đã xử lý → COMMIT, ack, xong
       nghiệp vụ (cập nhật bảng của service)
       INSERT outbox_messages (sự kiện kết quả)
     COMMIT
  └─ ack
lỗi tạm thời → retry queue; lỗi vĩnh viễn → DLQ (bài 7)
```

### C#: InventoryService giữ kho khi có `order.placed`

```csharp
public sealed class ReserveStockOnOrderPlaced(InventoryDb db, IOutboxSignal signal, TimeProvider clock)
    : IMessageHandler<OrderPlacedV1>
{
    private const string Consumer = "inventory.sales-order-placed";

    public async Task HandleAsync(OrderPlacedV1 evt, MessageContext ctx, CancellationToken ct)
    {
        await using var tx = await db.Database.BeginTransactionAsync(ct);

        // Inbox: chặn xử lý trùng (bài 6, bài 12)
        var inserted = await db.Database.ExecuteSqlAsync($"""
            INSERT INTO processed_messages (consumer, message_id, processed_at)
            VALUES ({Consumer}, {ctx.MessageId}, now())
            ON CONFLICT DO NOTHING
            """, ct);
        if (inserted == 0) return;                      // đã xử lý; rollback rỗng, consumer sẽ ack

        // Nghiệp vụ: giữ từng dòng hàng, khóa theo thứ tự book_id để tránh deadlock
        var bookIds = evt.Lines.Select(l => l.BookId).Order().ToArray();
        var stocks = await db.Stocks
            .FromSql($"SELECT * FROM stocks WHERE book_id = ANY({bookIds}) ORDER BY book_id FOR UPDATE")
            .ToDictionaryAsync(s => s.BookId, ct);

        var missing = evt.Lines.Where(l => !stocks.TryGetValue(l.BookId, out var s) || s.Available < l.Quantity)
                               .Select(l => l.BookId).ToList();

        if (missing.Count > 0)
        {
            db.OutboxMessages.Add(OutboxMessage.For("order", evt.OrderId, MessageTypes.StockRejectedV1,
                "inventory.events", "stock.rejected",
                new StockRejectedV1(evt.OrderId, missing, clock.GetUtcNow())));
        }
        else
        {
            foreach (var line in evt.Lines)
                stocks[line.BookId].Reserve(line.Quantity);
            db.Reservations.Add(Reservation.Create(evt.OrderId, evt.Lines,
                expiresAt: clock.GetUtcNow().AddMinutes(30)));  // hết hạn nếu không thanh toán

            db.OutboxMessages.Add(OutboxMessage.For("order", evt.OrderId, MessageTypes.StockReservedV1,
                "inventory.events", "stock.reserved",
                new StockReservedV1(evt.OrderId, evt.CustomerId, evt.TotalVnd, clock.GetUtcNow())));
        }

        await db.SaveChangesAsync(ct);
        await tx.CommitAsync(ct);                       // inbox + kho + outbox: cùng commit hoặc cùng rollback
        signal.Notify();
    }
}
```

Điểm cần chú ý:
- **Thiếu hàng là kết quả nghiệp vụ, không phải lỗi**: phát `stock.rejected` rồi ack. Chỉ lỗi kỹ thuật (DB timeout...) mới đi retry.
- `StockReservedV1` mang sẵn `CustomerId`, `TotalVnd` để PaymentService **không phải gọi ngược** OrderService (fat event vừa đủ, [bài 9](09-message-design.md)).
- `ExecuteSqlAsync` với chuỗi nội suy được EF Core chuyển thành **tham số**, không phải nối chuỗi SQL.

### Java: OrderService cập nhật đơn theo kết quả thanh toán

```java
@Component
@RequiredArgsConstructor
public class PaymentResultListener {
    private static final String CONSUMER = "sales.payment-results";

    private final JdbcTemplate jdbc;
    private final OrderRepository orders;
    private final OutboxRepository outbox;

    @RabbitListener(queues = CONSUMER)
    @Transactional                                   // một transaction DB cho inbox + đơn + outbox
    public void on(PaymentResultV1 evt, @Header(AmqpHeaders.MESSAGE_ID) String messageId) {
        int inserted = jdbc.update("""
                INSERT INTO processed_messages (consumer, message_id, processed_at)
                VALUES (?, ?, now()) ON CONFLICT DO NOTHING
                """, CONSUMER, messageId);
        if (inserted == 0) return;                   // trùng: bỏ qua, container sẽ ack

        Order order = orders.findByIdForUpdate(evt.orderId())   // SELECT ... FOR UPDATE
                .orElseThrow(() -> new OrderNotFoundException(evt.orderId()));

        switch (order.apply(evt)) {                  // state machine quyết định, không if/else rải rác
            case Transition.Paid paid -> outbox.save(OutboxMessage.of("order", order.getId(),
                    "sales.order-paid.v1", "sales.events", "order.paid", OrderPaidV1.from(order)));
            case Transition.Cancelled c -> outbox.save(OutboxMessage.of("order", order.getId(),
                    "sales.order-cancelled.v1", "sales.events", "order.cancelled",
                    OrderCancelledV1.from(order, c.reason())));
            case Transition.RefundNeeded r -> outbox.save(OutboxMessage.of("order", order.getId(),
                    "sales.refund-requested.v1", "sales.events", "refund.requested",
                    new RefundRequestedV1(order.getId(), evt.paymentId(), evt.amountVnd())));
            case Transition.Ignored i -> { }         // ví dụ payment.succeeded trùng khi đã PAID
        }
        orders.save(order);
    }
}
```

```java
// Trong Order (aggregate): một chỗ duy nhất quyết định chuyển trạng thái
public Transition apply(PaymentResultV1 evt) {
    return switch (status) {
        case PENDING -> evt.succeeded()
                ? transitionTo(OrderStatus.PAID, new Transition.Paid())
                : transitionTo(OrderStatus.CANCELLED, new Transition.Cancelled("payment_failed"));
        case CANCELLED -> evt.succeeded()
                ? new Transition.RefundNeeded()      // tiền về sau khi đơn đã hủy (sự cố 2)
                : new Transition.Ignored();
        case PAID, SHIPPED, DELIVERED -> new Transition.Ignored();
    };
}
```

`OrderNotFoundException` là lỗi **vĩnh viễn** đối với message này: cấu hình classifier để nó đi thẳng DLQ ([bài 7](07-retry-dead-letter.md), [bài 10](10-spring-amqp.md)). Riêng trường hợp "kết quả thanh toán tới trước khi đơn kịp commit" thì không xảy ra ở đây, vì PaymentService chỉ chạy sau `stock.reserved`, mà sự kiện đó chỉ có sau khi đơn đã commit (outbox).

### Hết hạn thanh toán: delayed message bằng TTL

Đơn ở `PENDING` quá 30 phút (khách bỏ trang thanh toán) phải bị hủy và nhả kho. Cách làm dùng chính RabbitMQ:

```
OrderService, khi tạo đơn: outbox → bookstore.commands / "order.expire-check"  (TTL message 30 phút)
   → queue sales.order-expiry.wait (không consumer, x-dead-letter-exchange = "", x-dead-letter-routing-key = sales.order-expiry)
   → hết TTL → dead-letter sang sales.order-expiry
   → OrderService: nếu đơn vẫn PENDING → CANCELLED + order.cancelled ("payment_timeout"); nếu không → bỏ qua
```

Queue chờ chỉ chứa message cùng một TTL (30 phút), nên không gặp vấn đề message TTL khác nhau chặn nhau ở đầu queue ([bài 4](04-queues.md)). Phương án thay thế: job định kỳ quét `orders WHERE status = 'PENDING' AND created_at < now() - interval '30 minutes'`, đơn giản và cũng đúng; nhóm chọn TTL vì muốn hủy đúng thời điểm mà không phải chạy job dày đặc.

---

## 📚 4. Ghép mọi lớp tin cậy

| Rủi ro | Lớp bảo vệ | Bài |
|---|---|---|
| Ghi đơn xong nhưng chưa kịp publish | Transactional outbox + relay | [12](12-outbox-inbox.md) |
| Broker nhận nhưng mất khi node chết | Quorum queue (3 node), persistent message, publisher confirms | [4](04-queues.md), [5](05-reliable-publishing.md), [15](15-cluster-ha.md) |
| Routing key sai, message rơi mất | `mandatory` + returns, alternate exchange `bookstore.unrouted` | [3](03-exchanges-routing.md), [5](05-reliable-publishing.md) |
| Consumer chết giữa chừng | Ack thủ công sau khi commit | [6](06-reliable-consuming.md) |
| Message bị giao lại (trùng) | Inbox `processed_messages` + state machine | [6](06-reliable-consuming.md), [12](12-outbox-inbox.md) |
| Lỗi tạm thời (API hãng vận chuyển 503) | Retry có delay: `retry.1/2/3` | [7](07-retry-dead-letter.md) |
| Poison message | Delivery-limit + DLQ + cảnh báo + replay | [7](07-retry-dead-letter.md) |
| Đổi schema làm vỡ consumer | Envelope, version trong `type`, thêm field tương thích, contract test | [9](09-message-design.md), [13](13-testing.md) |
| Consumer chậm làm broker đầy | Prefetch, scale consumer, operator policy `max-length-bytes`, cảnh báo | [6](06-reliable-consuming.md), [16](16-operations-security.md) |
| Cần dựng lại báo cáo / replay lịch sử | Stream `sales.history` | [14](14-streams.md) |

---

## 🏆 5. Năm sự cố và bài học

### Sự cố 1: Khách nhận 3 email "Đã nhận đơn"

- **Diễn biến:** NotificationService gọi SMTP thành công, rồi pod bị Kubernetes kill (OOM) **trước khi ack**. Message được giao lại cho pod khác, email gửi lần hai. Lặp lại hai lần trong lúc pod liên tục OOM.
- **Nguyên nhân gốc:** gửi email là tác dụng phụ ra bên ngoài, không nằm trong transaction DB; inbox ghi **sau** khi gửi.
- **Sửa:** ghi inbox (trạng thái `sending`) trước khi gọi SMTP, dùng `message_id` làm khóa idempotency của nhà cung cấp email (nhiều dịch vụ email hỗ trợ header/khóa idempotency); tăng memory limit, prefetch từ 200 xuống 20 để pod không giữ quá nhiều email chưa ack.
- **Bài học:** at-least-once + tác dụng phụ bên ngoài ⇒ cần idempotency **ở phía bên ngoài** hoặc chấp nhận trùng hiếm ([bài 12](12-outbox-inbox.md), mục exactly-once).

### Sự cố 2: Đơn bị hủy nhưng tiền vẫn bị trừ

- **Diễn biến:** Cổng thanh toán xử lý chậm 35 phút. Message hết hạn thanh toán (30 phút) đã hủy đơn và nhả kho. Rồi `payment.succeeded` tới.
- **Phiên bản đầu của code:** `if (evt.succeeded()) order.markPaid()` → đơn chuyển từ CANCELLED sang PAID, kho đã bị nhả, giao hàng thất bại.
- **Sửa:** state machine (mục 3): CANCELLED + `payment.succeeded` ⇒ `refund.requested`; PaymentService hoàn tiền; email xin lỗi. Thêm cảnh báo khi số `refund.requested` vì lý do này tăng.
- **Bài học:** trong hệ thống phân tán, **mọi tổ hợp thứ tự sự kiện đều xảy ra**; trạng thái chỉ được chuyển qua một hàm có kiểm tra trạng thái hiện tại.

### Sự cố 3: Một message làm ShippingService đứng 20 phút

- **Diễn biến:** Một đơn có địa chỉ chứa ký tự làm thư viện tạo vận đơn ném `NullPointerException`. Cấu hình ban đầu `default-requeue-rejected: true` ⇒ message quay lại đầu queue liên tục, consumer xử lý mãi một message, các đơn khác chờ.
- **Sửa:** `default-requeue-rejected: false`, retry interceptor + `RepublishMessageRecoverer`, delivery-limit 20 trên quorum queue như lưới an toàn cuối; NPE xếp loại vĩnh viễn ⇒ DLQ ngay. Cảnh báo `shipping.sales-order-paid.dlq > 0` gửi team Shipping kèm header `x-exception-message`.
- **Bài học:** **không bao giờ requeue vô hạn**; phân loại lỗi tạm thời/vĩnh viễn ([bài 6](06-reliable-consuming.md), [bài 7](07-retry-dead-letter.md)).

### Sự cố 4: Ngày sale 11/11, broker chặn publisher

- **Diễn biến:** Lượng đơn gấp 15 lần. `notification.sales-order-events` dồn 2 triệu message vì SMTP giới hạn tốc độ. Bộ nhớ broker tăng, chạm memory alarm, **mọi publisher bị chặn**, kể cả relay outbox của OrderService. Đặt hàng vẫn ghi vào DB (nhờ outbox nên khách không lỗi), nhưng thanh toán và giao hàng trễ 25 phút.
- **Xử lý tại chỗ:** tăng consumer Notification không giúp (SMTP là nút cổ chai); áp policy tạm `max-length` + `overflow: reject-publish-dlx` cho queue email khuyến mại; email xác nhận đơn được ưu tiên.
- **Sửa lâu dài:**
  - Tách queue email **giao dịch** (`notification.sales-order-events`) khỏi email **marketing**; marketing dùng queue riêng với trần độ dài.
  - Operator policy `max-length-bytes` cho mọi queue (mục 2); quorum queue chỉ giữ ít message trong bộ nhớ nên áp lực RAM giảm.
  - Cảnh báo sớm theo độ dài từng queue và bộ nhớ > 80% ([bài 16](16-operations-security.md)).
  - Load test với PerfTest + kịch bản 15× trước mùa sale ([bài 2](02-setup-tools.md), [bài 13](13-testing.md)).
- **Bài học:** một consumer chậm có thể làm dừng **toàn bộ** luồng publish; cần cô lập theo mức độ quan trọng.

### Sự cố 5: Deploy RabbitMQ làm mất 2 phút đơn hàng

- **Diễn biến:** Nâng cấp phiên bản RabbitMQ bằng cách xóa đồng thời 2/3 pod. Quorum queue mất đa số, không nhận ghi; client .NET cấu hình **một** hostname nên không kết nối lại được tới node còn sống.
- **Sửa:** rolling upgrade **từng node**, chờ `rabbitmq-queues check_if_node_is_quorum_critical` báo an toàn rồi mới sang node tiếp; PodDisruptionBudget `maxUnavailable: 1` (Cluster Operator làm sẵn); client dùng Service DNS và automatic recovery; relay outbox tự thử lại nên **không mất đơn**, chỉ trễ.
- **Bài học:** quorum queue chịu được lỗi của thiểu số node, không chịu được thao tác sai của con người; quy trình nâng cấp phải được viết và diễn tập ([bài 15](15-cluster-ha.md)).

---

## 📚 6. Giám sát luồng nghiệp vụ

Metric hạ tầng ([bài 16](16-operations-security.md)) chưa đủ; cần metric **theo luồng**:

| Chỉ số | Cách đo | Ngưỡng |
|---|---|---|
| Thời gian từ `order.placed` → `order.paid` (p95) | OrderService ghi `order_timeline`; histogram | > 5 phút |
| Đơn kẹt ở `PENDING` > 35 phút | SQL định kỳ | > 0 (message hết hạn bị mất?) |
| Tỉ lệ `stock.rejected` / `order.placed` | Counter | Tăng đột biến: lỗi đồng bộ kho |
| Số `refund.requested` do thanh toán muộn | Counter | > 0 mỗi giờ: báo team Payment |
| Tuổi outbox chưa gửi (mỗi service) | [Bài 12](12-outbox-inbox.md) | > 2 phút |
| Message trong mọi `*.dlq`, `bookstore.unrouted` | [Bài 16](16-operations-security.md) | > 0 |

Trace đầy đủ một đơn: `POST /orders` → outbox relay → InventoryService → PaymentService → OrderService → ShippingService, nhờ `traceparent` lưu trong cột `headers` của outbox và truyền qua header AMQP ([bài 9](09-message-design.md), [bài 11](11-dotnet-client-masstransit.md)).

---

## 📚 7. Kiểm thử luồng

| Mức | Nội dung |
|---|---|
| Unit | `Order.apply(...)` với **mọi** tổ hợp trạng thái × sự kiện (bảng quyết định); classifier lỗi tạm thời/vĩnh viễn |
| Integration (Testcontainers) | Mỗi handler: message trùng chỉ xử lý một lần; rollback DB ⇒ không có outbox; lỗi vĩnh viễn ⇒ vào DLQ |
| Contract | Schema `order.placed.v1`, `stock.reserved.v1`, `payment.*.v1` giữa producer và mọi consumer |
| End-to-end | Docker Compose toàn bộ service: đặt hàng ⇒ chờ đơn `PAID` và có vận đơn (polling có timeout, [bài 13](13-testing.md)) |
| Chaos | Kill consumer giữa chừng, ngắt mạng tới broker (Toxiproxy), xóa một node RabbitMQ: không mất đơn, không trừ tiền hai lần |

---

## 🗺️ Bản đồ kiến thức

| Quyết định trong case study | Bài |
|---|---|
| Tách service bằng broker, AMQP model, connection/channel sống lâu | [1](01-broker-amqp-fundamentals.md) |
| Vhost `bookstore`, user riêng, definitions trong Git | [2](02-setup-tools.md) |
| Exchange theo miền, topic routing, AE | [3](03-exchanges-routing.md) |
| Quorum queue, policy, TTL cho hết hạn thanh toán | [4](04-queues.md) |
| Publisher confirms, mandatory | [5](05-reliable-publishing.md) |
| Ack thủ công, prefetch, idempotency | [6](06-reliable-consuming.md) |
| Retry có delay, DLQ | [7](07-retry-dead-letter.md) |
| Pub/sub, work queue | [8](08-messaging-patterns.md) |
| Event vs command, envelope, versioning | [9](09-message-design.md) |
| Spring AMQP cho Order/Shipping/Notification | [10](10-spring-amqp.md) |
| .NET client cho Inventory/Payment, MassTransit khi cần saga | [11](11-dotnet-client-masstransit.md) |
| Outbox, inbox | [12](12-outbox-inbox.md) |
| Testcontainers, contract, chaos | [13](13-testing.md) |
| Stream `sales.history` | [14](14-streams.md) |
| Cluster 3 node, nâng cấp an toàn | [15](15-cluster-ha.md) |
| Alarm, giám sát, runbook, bảo mật | [16](16-operations-security.md) |

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Xử lý cả luồng trong một HTTP request | Chậm, lỗi một bước làm hỏng cả request | 202 Accepted + luồng bất đồng bộ qua sự kiện |
| Chuyển trạng thái bằng `if` rải rác ở các listener | Sự kiện sai thứ tự làm đơn quay lui trạng thái | State machine trong aggregate |
| Coi "thiếu hàng", "thanh toán thất bại" là exception | Message đi retry/DLQ thay vì chạy bước bù trừ | Kết quả nghiệp vụ ⇒ phát sự kiện thất bại |
| Không có bước bù trừ | Kho bị giữ mãi, tiền bị trừ cho đơn đã hủy | Mỗi bước có thao tác ngược: nhả kho, hoàn tiền |
| Consumer gọi ngược producer để lấy dữ liệu | Coupling, tải dồn về OrderService | Sự kiện mang đủ dữ liệu cho consumer chính |
| Một queue chung cho email giao dịch và marketing | Marketing làm trễ email xác nhận | Tách queue theo mức quan trọng |
| Không có timeout cho bước chờ | Đơn kẹt `PENDING` mãi | Delayed message (TTL + DLX) hoặc job quét |
| Không đo theo luồng nghiệp vụ | Hạ tầng xanh nhưng đơn kẹt | Metric `order_timeline`, trace đầu-cuối |

---

## 💼 Câu hỏi phỏng vấn

**1. Thiết kế luồng đặt hàng gồm giữ kho, thanh toán, giao hàng với RabbitMQ như thế nào?**
<details><summary>Đáp án</summary>

OrderService ghi đơn `PENDING` và sự kiện `order.placed` vào outbox trong cùng transaction, trả 202. InventoryService giữ kho rồi phát `stock.reserved` hoặc `stock.rejected`. PaymentService trừ tiền sau `stock.reserved` rồi phát `payment.succeeded` hoặc `payment.failed`. OrderService cập nhật trạng thái qua state machine và phát `order.paid` hoặc `order.cancelled`. Shipping, Notification, Loyalty nghe `order.paid`. Khi hủy thì có bù trừ: nhả kho, hoàn tiền. Mỗi consumer dùng inbox + outbox, ack thủ công, retry có delay, DLQ, quorum queue.
</details>

**2. Saga choreography và orchestration khác nhau thế nào? Khi nào chọn cái nào?**
<details><summary>Đáp án</summary>

Choreography: các service phản ứng với sự kiện, không có điều phối trung tâm. Ít coupling, nhưng luồng rải rác nên khó thấy toàn cảnh. Orchestration: một orchestrator gửi command và theo dõi trạng thái saga. Luồng tập trung, dễ thêm timeout và bù trừ phức tạp, nhưng có thêm thành phần trung tâm. Luồng ngắn, ít nhánh thì chọn choreography. Luồng nhiều bước, nhiều điều kiện, cần trạng thái rõ ràng thì chọn orchestration (MassTransit saga, Temporal, Camunda).
</details>

**3. `payment.succeeded` đến sau khi đơn đã bị hủy vì quá hạn. Xử lý thế nào?**
<details><summary>Đáp án</summary>

Không chuyển đơn sang PAID. State machine nhận ra tổ hợp CANCELLED + payment.succeeded và phát `refund.requested` để PaymentService hoàn tiền, kèm thông báo cho khách. Thêm metric và cảnh báo cho tình huống này. Có thể cân nhắc kéo dài thời hạn, hoặc kiểm tra trạng thái thanh toán với cổng trước khi hủy.
</details>

**4. Làm sao đảm bảo không mất đơn và không xử lý trùng trong luồng này?**
<details><summary>Đáp án</summary>

Không mất: outbox (ghi đơn và sự kiện cùng transaction); relay dùng publisher confirms và mandatory; persistent message trong quorum queue trên cluster 3 node; ack thủ công sau khi commit; DLQ thay vì drop. Không trùng hiệu lực: inbox `processed_messages` theo `(consumer, message_id)` trong cùng transaction với nghiệp vụ và outbox; state machine bỏ qua sự kiện đã áp dụng; với tác dụng phụ bên ngoài (email, cổng thanh toán) thì dùng khóa idempotency của bên đó.
</details>

**5. Làm sao hủy đơn chưa thanh toán sau 30 phút bằng RabbitMQ?**
<details><summary>Đáp án</summary>

Gửi một message (qua outbox) vào queue chờ có TTL 30 phút, không có consumer. Queue này có DLX trỏ tới queue xử lý. Hết TTL, message bị dead-letter sang queue xử lý; OrderService kiểm tra nếu đơn vẫn `PENDING` thì hủy và phát `order.cancelled`. Queue chờ chỉ chứa một mức TTL nên không bị message đầu queue chặn. Phương án khác: job quét DB định kỳ, hoặc plugin delayed message (cần cân nhắc vì plugin này không phù hợp cho dữ liệu lớn và không nhân bản).
</details>

**6. Ngày sale, broker chạm memory alarm. Bạn phân tích và phòng ngừa thế nào?**
<details><summary>Đáp án</summary>

Tìm queue lớn nhất và nguyên nhân (consumer bị giới hạn bởi phụ thuộc như SMTP). Xử lý tại chỗ: giới hạn hoặc tách bớt luồng ít quan trọng, ưu tiên luồng giao dịch. Lâu dài: tách queue theo mức quan trọng; operator policy `max-length-bytes`; cảnh báo sớm theo độ dài queue và bộ nhớ; outbox để phía người dùng không lỗi khi publisher bị chặn; load test theo kịch bản cao điểm trước mùa sale.
</details>

**7. Khi nào bookstore nên cân nhắc thay RabbitMQ (hoặc thêm Kafka)?**
<details><summary>Đáp án</summary>

Khi cần lưu lịch sử sự kiện rất lâu để nhiều hệ thống đọc lại (event sourcing, data platform), throughput rất lớn theo partition, hoặc xử lý stream phức tạp. Khi đó Kafka phù hợp hơn cho phần đó. RabbitMQ vẫn hợp với routing linh hoạt, command và work queue, retry/DLQ theo từng message. Stream của RabbitMQ ([bài 14](14-streams.md)) đáp ứng được nhu cầu replay ở mức vừa phải mà không cần thêm hệ thống mới.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Vẽ sequence diagram cho ba kịch bản: đặt hàng thành công; thiếu hàng; thanh toán thất bại. Ghi rõ exchange, routing key, queue ở mỗi bước.
2. Viết bảng quyết định cho `Order.apply` với mọi tổ hợp (trạng thái × sự kiện: `stock.rejected`, `payment.succeeded`, `payment.failed`, `expire-check`, `shipment.dispatched`) và viết unit test cho từng ô.

**Trung bình**
3. Khai báo toàn bộ topology ở mục 2 bằng file definitions (JSON) và import vào broker ở [bài 2](02-setup-tools.md); viết test kiểm tra mọi queue nghiệp vụ có DLQ và là quorum.
4. Cài hai service tối thiểu (Order bằng Spring, Inventory bằng .NET) với outbox + inbox; chạy kịch bản kill consumer giữa chừng và chứng minh không giữ kho hai lần.

**Nâng cao**
5. Tái hiện sự cố 2 (thanh toán đến muộn) trong test end-to-end và chứng minh hệ thống phát `refund.requested`.
6. Viết lại luồng bằng orchestration (MassTransit saga state machine hoặc Spring State Machine + command qua `bookstore.commands`); so sánh độ phức tạp code, khả năng quan sát và cách xử lý timeout với bản choreography.
7. Tái hiện sự cố 4 bằng PerfTest (15× tải, consumer Notification giới hạn tốc độ); đo thời gian tới memory alarm trước và sau khi áp dụng tách queue + operator policy; viết post-mortem.

---

## 🔗 Tài liệu tham khảo

- Chris Richardson: [Pattern: Saga](https://microservices.io/patterns/data/saga.html) · [Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html)
- Hector Garcia-Molina, Kenneth Salem: *Sagas* (1987)
- Gregor Hohpe, Bobby Woolf: *Enterprise Integration Patterns* (2003)
- Chris Richardson: *Microservices Patterns* (2018), chương 4 (Sagas)
- [MassTransit: Saga State Machines](https://masstransit.io/documentation/patterns/saga/state-machine)
- [RabbitMQ: Reliability Guide](https://www.rabbitmq.com/docs/reliability) · [Production Checklist](https://www.rabbitmq.com/docs/production-checklist)
- Liên quan trong repo: [Design Pattern: State](../06-design-patterns/20-state.md) · [ROADMAP chuyên đề](ROADMAP.md)

---

🎉 **Hết chuyên đề RabbitMQ.** Quay lại [ROADMAP](ROADMAP.md) để ôn theo lộ trình, hoặc làm bài tập nâng cao của bài này như một dự án tổng hợp.
