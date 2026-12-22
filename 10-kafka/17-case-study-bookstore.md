# Bài 17: Case study – Nền tảng sự kiện bookstore 🏆

> Chuyên đề: Kafka · [← Bài trước](16-operations-security.md) · [Roadmap](ROADMAP.md)

> **Bối cảnh:** Mười sáu bài trước, mỗi bài sửa một mảnh của bookstore. Bây giờ ghép lại. Yêu cầu từ ban giám đốc: khách đặt hàng phải nhận phản hồi trong 300 ms kể cả khi cổng thanh toán chậm; không đơn nào bị trừ tiền mà không có hàng; dashboard doanh thu trễ không quá một phút; và khi team Web cần một trang "lịch sử đơn hàng" mới, họ phải dựng được dữ liệu **từ các sự kiện đã có** mà không xin team Sales mở thêm API. Yêu cầu cuối là thứ chỉ một log giữ lại lịch sử mới làm được. Bài này đi qua thiết kế toàn cảnh, những chỗ khó của luồng, code cho các điểm mấu chốt, một lần **replay** có quy trình, và năm sự cố.

Các con số và sự cố trong bài là tình huống minh họa cho bookstore giả định của chuyên đề.

## 🎯 Mục tiêu

- Đọc và giải thích được **toàn bộ luồng** đặt hàng qua Kafka, gồm cả đường thất bại và bù trừ.
- Nhận ra lỗi sai thứ tự do **retry topic** gây ra, và thiết kế handler chịu được nó.
- **Dựng lại read model** bằng replay mà không gửi lại email hay trừ tiền lần nữa.
- Quyết định việc gì dùng Kafka, việc gì để lại RabbitMQ hoặc HTTP.
- Lập luận về từng lựa chọn như trong một buổi phỏng vấn thiết kế hệ thống.

## 🧰 Chuẩn bị

Bài này dùng kiến thức của cả chuyên đề; bảng "Bản đồ kiến thức" ở gần cuối chỉ về từng bài. Phiên bản RabbitMQ của cùng bài toán: [RabbitMQ bài 17](../09-rabbitmq/17-case-study-bookstore.md).

---

## 📚 1. Toàn cảnh

```
Khách ─POST /orders─▶ OrderService ─(orders + outbox, 1 transaction)─▶ 202 Accepted
                           │ Debezium đọc WAL
                           ▼
              sales.order-events.v2  (placed, paid, cancelled, shipped)      key = orderId
        ┌──────────────┬───┴──────────┬──────────────┬───────────────┐
        ▼              ▼              ▼              ▼               ▼
  InventoryService  ShippingService  Analytics    order-view      NotificationService
   giữ / nhả kho    tạo vận đơn     (Streams)    (read model)      └─▶ RabbitMQ email.send
        │              │              ▼
        ▼              ▼         analytics.revenue-per-minute
 inventory.reservation-events   shipping.shipment-events                     key = orderId
        │ reserved                    │ dispatched
        ▼                             └────────▶ OrderService (→ shipped)
  PaymentService ──▶ payment.payment-events ──▶ OrderService (→ paid / cancelled)
        └─ gọi cổng thanh toán          key = orderId
```

| Topic | Chủ sở hữu | Key | Partition | Lưu giữ |
|---|---|---|---|---|
| `sales.order-events.v2` | Sales | `orderId` | 24 | 90 ngày, tiered |
| `inventory.reservation-events` | Inventory | `orderId` | 24 | 90 ngày |
| `inventory.stock-events` | Inventory | `bookId` | 12 | 7 ngày |
| `payment.payment-events` | Payment | `orderId` | 24 | 90 ngày |
| `shipping.shipment-events` | Shipping | `orderId` | 24 | 90 ngày |
| `catalog.books` | Catalog | `bookId` | 6 | compact |
| `<topic>.<group>.retry-*`, `.dlt` | Consumer | như topic gốc | như topic gốc | 7 / 30 ngày |

**Vì sao thêm `inventory.reservation-events`?** Ví dụ rút gọn ở [bài 11](11-dotnet-confluent-kafka.md) ghi kết quả giữ kho vào `inventory.stock-events`. Ở quy mô đầy đủ, đó là hai luồng khác nhau: "tồn kho của cuốn sách X thay đổi" cần thứ tự theo `bookId`, còn "đơn Y giữ được hàng" cần thứ tự theo `orderId`. **Một topic chỉ có một ý nghĩa cho key.** Trộn hai loại key vào một topic là mất thứ tự của cả hai.

### Vì sao giữ kho trước, thanh toán sau?

| Thứ tự | Khi bước hai thất bại | Chi phí bù trừ |
|---|---|---|
| Thanh toán → giữ kho | Hết hàng sau khi đã trừ tiền | Hoàn tiền: chậm, có phí, khách khó chịu |
| **Giữ kho → thanh toán** | Thanh toán lỗi sau khi đã giữ hàng | Nhả kho: một câu `UPDATE` |

Nguyên tắc chung cho saga: đặt bước **khó hoàn tác nhất càng muộn càng tốt**.

---

## 📚 2. Các đường đi của một đơn

| Bước | Thành công | Thất bại | Bù trừ |
|---|---|---|---|
| Đặt đơn | `placed` | Lỗi DB → trả lỗi cho khách, không có sự kiện | Không cần |
| Giữ kho | `reserved` | `rejected` → OrderService phát `cancelled` | Không cần |
| Thanh toán | `succeeded` → OrderService phát `paid` | `failed` → `cancelled` | InventoryService nhả kho |
| Quá 30 phút chưa thanh toán | | OrderService phát `cancelled` | Nhả kho; tiền về muộn thì hoàn |
| Tạo vận đơn | `dispatched` → `shipped` | Retry, rồi DLT + CSKH | Người xử lý |

Chỉ OrderService được phát sự kiện vào topic đơn hàng, và chỉ nó quyết định trạng thái đơn. Các service khác báo **kết quả của mình**, không ra lệnh "hãy chuyển đơn sang PAID".

Hết hạn thanh toán dùng job quét `orders` mỗi phút trong OrderService. Kafka không có message hẹn giờ, còn cửa sổ của Kafka Streams chỉ đóng khi có dữ liệu mới ([bài 14](14-kafka-streams.md)).

### Khi một thành phần chết, khách thấy gì?

| Thành phần dừng | Ảnh hưởng tới khách | Dữ liệu |
|---|---|---|
| Kafka (toàn cluster) | Vẫn đặt được đơn; trạng thái dừng ở "đang xử lý" | Sự kiện nằm trong outbox và WAL |
| Debezium | Như trên | WAL tích lại: có giới hạn thời gian! |
| InventoryService, PaymentService | Đơn chờ ở `PENDING` | Lag tăng, không mất |
| Cổng thanh toán | Đơn chờ, có thể quá hạn | Retry topic |
| Analytics | Không ảnh hưởng | Dashboard trễ |
| PostgreSQL của OrderService | **Không đặt được đơn** | |

Bảng này là lý do chính để dùng kiến trúc sự kiện: chỉ còn **một** phụ thuộc có thể chặn việc đặt hàng.

---

## 💻 3. Điểm khó thứ nhất: hủy đến trước đặt

`placed` và `cancelled` của một đơn nằm cùng partition nên luôn đúng thứ tự. Trừ khi có retry:

```
topic chính:    placed(#1001) ──lỗi DB tạm thời──▶ retry-10s
                cancelled(#1001) ──xử lý ngay──▶ "nhả kho": chưa giữ gì, bỏ qua ✔
retry-10s:      placed(#1001) ──thành công──▶ GIỮ 2 cuốn cho một đơn đã hủy ✘  không ai nhả nữa
```

Idempotency theo `event-id` không giúp được: đây là hai sự kiện khác nhau, mỗi cái chỉ xử lý một lần. Cách sửa: **ghi nhớ việc hủy**, kể cả khi chưa có gì để hủy.

```sql
CREATE TABLE reservations (
    order_id   text PRIMARY KEY,
    status     text NOT NULL CHECK (status IN ('RESERVED', 'REJECTED', 'CANCELLED')),
    lines      jsonb NOT NULL DEFAULT '[]',
    updated_at timestamptz NOT NULL DEFAULT now()
);
```

```csharp
public sealed class OrderEventsInventoryHandler(InventoryDb db, InventoryOutbox outbox) : IKafkaMessageHandler<OrderEvent>
{
    public Task HandleAsync(OrderEvent evt, KafkaMessageContext ctx, CancellationToken ct) => evt.PayloadCase switch
    {
        OrderEvent.PayloadOneofCase.Placed => ReserveAsync(evt, ct),
        OrderEvent.PayloadOneofCase.Cancelled => ReleaseAsync(evt.OrderId, ct),
        _ => Task.CompletedTask,                              // bỏ qua loại không quan tâm
    };

    private async Task ReserveAsync(OrderEvent evt, CancellationToken ct)
    {
        var lines = evt.Placed.Lines
            .GroupBy(l => l.BookId)
            .Select(g => new ReservedLine(g.Key, g.Sum(l => l.Quantity)))
            .OrderBy(l => l.BookId, StringComparer.Ordinal)   // thứ tự khóa cố định, tránh deadlock
            .ToList();
        var json = JsonSerializer.Serialize(lines);

        await using var tx = await db.Database.BeginTransactionAsync(ct);

        // Khóa chính order_id vừa chống trùng, vừa chặn "placed" đến sau "cancelled"
        var inserted = await db.Database.ExecuteSqlAsync($"""
            INSERT INTO reservations (order_id, status, lines)
            VALUES ({evt.OrderId}, 'RESERVED', {json}::jsonb) ON CONFLICT (order_id) DO NOTHING
            """, ct);
        if (inserted == 0) return;

        await tx.CreateSavepointAsync("before_stock", ct);
        var enough = true;
        foreach (var line in lines)
        {
            // Điều kiện nằm ngay trong UPDATE: không có khe hở giữa "kiểm tra" và "trừ"
            var updated = await db.Database.ExecuteSqlAsync($"""
                UPDATE stocks SET reserved = reserved + {line.Quantity}
                WHERE book_id = {line.BookId} AND on_hand - reserved >= {line.Quantity}
                """, ct);
            if (updated == 0) { enough = false; break; }
        }

        if (!enough)
        {
            await tx.RollbackToSavepointAsync("before_stock", ct);   // trả lại các dòng đã giữ
            await db.Database.ExecuteSqlAsync(
                $"UPDATE reservations SET status = 'REJECTED' WHERE order_id = {evt.OrderId}", ct);
        }

        // Thiếu hàng là KẾT QUẢ nghiệp vụ, không phải exception: không retry, không DLT
        await outbox.AddReservationResultAsync(db, evt.OrderId, enough, evt.Placed.TotalVnd, ct);
        await db.SaveChangesAsync(ct);
        await tx.CommitAsync(ct);
    }

    private async Task ReleaseAsync(string orderId, CancellationToken ct)
    {
        await using var tx = await db.Database.BeginTransactionAsync(ct);

        // Chưa có dòng nào: để lại dấu CANCELLED cho "placed" đến muộn nhìn thấy
        await db.Database.ExecuteSqlAsync($"""
            INSERT INTO reservations (order_id, status) VALUES ({orderId}, 'CANCELLED')
            ON CONFLICT (order_id) DO NOTHING
            """, ct);

        // Chỉ nhả khi đang RESERVED: gọi lại lần hai không nhả hai lần
        var released = await db.Database.ExecuteSqlAsync($"""
            UPDATE reservations SET status = 'CANCELLED', updated_at = now()
            WHERE order_id = {orderId} AND status = 'RESERVED'
            """, ct);
        if (released > 0)
            await db.Database.ExecuteSqlAsync($"""
                UPDATE stocks s SET reserved = s.reserved - (l->>'Quantity')::int
                FROM reservations r, jsonb_array_elements(r.lines) l
                WHERE r.order_id = {orderId} AND s.book_id = l->>'BookId'
                """, ct);

        await tx.CommitAsync(ct);
    }

    private sealed record ReservedLine(string BookId, int Quantity);
}
```

`InventoryOutbox` ghi một dòng outbox cho `inventory.reservation-events`, key `orderId`, giống `OutboxWriter` ở [bài 12](12-outbox-cdc-connect.md).

Handler này không cần bảng `processed_events`: khóa chính `order_id` cộng với trạng thái đã đủ. Idempotency tốt nhất thường nằm **trong mô hình nghiệp vụ**, không phải một bảng phụ.

---

## 💻 4. Điểm khó thứ hai: tiền về sau khi đơn đã hủy

`payment.payment-events` và đồng hồ hết hạn của OrderService không có thứ tự chung. Mọi tổ hợp đều sẽ xảy ra, nên state machine phải trả lời cho từng ô:

| Trạng thái hiện tại | `succeeded` | `failed` | Hết hạn | `dispatched` |
|---|---|---|---|---|
| `PENDING` | → PAID, phát `paid` | → CANCELLED, phát `cancelled` | → CANCELLED | Bất thường: cảnh báo |
| `PAID` | Bỏ qua | Bất thường: cảnh báo | Bỏ qua | → SHIPPED, phát `shipped` |
| `CANCELLED` | **Yêu cầu hoàn tiền** | Bỏ qua | Bỏ qua | Bất thường: cảnh báo |

```java
@Component
@RequiredArgsConstructor
public class PaymentEventsListener {
    private static final String GROUP = "order-service";
    private final OrderRepository orders;
    private final ProcessedEvents processedEvents;      // INSERT ... ON CONFLICT DO NOTHING (bài 6)
    private final OrderOutbox outbox;

    @KafkaListener(topics = "payment.payment-events", groupId = GROUP)
    @Transactional                                       // inbox + đơn + outbox: một transaction DB
    public void on(PaymentEvent evt) {
        if (!processedEvents.markIfNew(GROUP, evt.getEventId())) return;

        Order order = orders.findByIdForUpdate(evt.getOrderId())
                .orElseThrow(() -> new OrderNotFoundException(evt.getOrderId()));   // không retry → DLT

        switch (evt.getPayloadCase()) {
            case SUCCEEDED -> {
                switch (order.status()) {
                    case PENDING -> { order.markPaid(evt.getSucceeded().getPaymentId()); outbox.orderPaid(order); }
                    case CANCELLED -> outbox.refundRequested(order, evt.getSucceeded());
                    default -> { }                       // PAID, SHIPPED: đã ghi nhận trước đó
                }
            }
            case FAILED -> {
                if (order.status() == OrderStatus.PENDING) {
                    order.cancel("payment_failed");
                    outbox.orderCancelled(order);
                } else if (order.status() != OrderStatus.CANCELLED) {
                    log.error("payment.failed cho đơn {} đang {}", order.getId(), order.status());
                }
            }
            default -> { }                               // loại mới chưa biết: bỏ qua (bài 9)
        }
    }
}
```

`refundRequested` là một **command** (chỉ PaymentService thực hiện, cần retry riêng từng việc), nên nó đi vào RabbitMQ chứ không vào topic sự kiện. Outbox có thêm cột đích để relay biết gửi đi đâu.

**Phía PaymentService**, bước gọi cổng thanh toán nằm ngoài mọi transaction. Ba quy tắc:
1. Gửi `orderId` làm **idempotency key** cho cổng thanh toán, để gọi lại không trừ tiền hai lần.
2. **Timeout không có nghĩa là thất bại.** Tiền có thể đã bị trừ. Hỏi lại cổng bằng cùng khóa, không phát `failed` ngay.
3. Không giữ transaction DB mở trong lúc chờ cổng.

---

## 💻 5. Replay: dựng trang lịch sử đơn hàng từ sự kiện

Team Web cần bảng `order_view` gồm trạng thái, tổng tiền, mốc thời gian. Họ tạo consumer group mới và đọc `sales.order-events.v2` từ đầu.

```csharp
public sealed class OrderViewProjection(WebDb db) : IKafkaMessageHandler<OrderEvent>
{
    public async Task HandleAsync(OrderEvent e, KafkaMessageContext ctx, CancellationToken ct)
    {
        var at = e.OccurredAt.ToDateTimeOffset();
        // Mọi UPDATE đều có điều kiện version: chạy lại bao nhiêu lần cũng ra cùng kết quả
        _ = e.PayloadCase switch
        {
            OrderEvent.PayloadOneofCase.Placed => await db.Database.ExecuteSqlAsync($"""
                INSERT INTO order_view_v2 (order_id, customer_id, total_vnd, status, placed_at, version)
                VALUES ({e.OrderId}, {e.Placed.CustomerId}, {e.Placed.TotalVnd}, 'PENDING', {at}, {e.OrderVersion})
                ON CONFLICT (order_id) DO NOTHING
                """, ct),
            OrderEvent.PayloadOneofCase.Paid => await db.Database.ExecuteSqlAsync($"""
                UPDATE order_view_v2 SET status = 'PAID', paid_at = {at}, version = {e.OrderVersion}
                WHERE order_id = {e.OrderId} AND version < {e.OrderVersion}
                """, ct),
            OrderEvent.PayloadOneofCase.Shipped => await db.Database.ExecuteSqlAsync($"""
                UPDATE order_view_v2 SET status = 'SHIPPED', shipped_at = {at}, version = {e.OrderVersion}
                WHERE order_id = {e.OrderId} AND version < {e.OrderVersion}
                """, ct),
            OrderEvent.PayloadOneofCase.Cancelled => await db.Database.ExecuteSqlAsync($"""
                UPDATE order_view_v2 SET status = 'CANCELLED', version = {e.OrderVersion}
                WHERE order_id = {e.OrderId} AND version < {e.OrderVersion}
                """, ct),
            _ => 0,
        };
    }
}
```

> Projection **không dùng retry topic**. Bỏ qua `placed` rồi xử lý `paid` thì `UPDATE` không chạm dòng nào và bước đó mất luôn. Với read model, gặp lỗi thì thử lại tại chỗ hoặc dừng và cảnh báo: lag vài phút tốt hơn dữ liệu sai vĩnh viễn ([bài 7](07-error-handling-retry-dlt.md), mục 3).

### Quy trình đổi phiên bản read model

```
1. Tạo bảng order_view_v2. Bản v1 (nếu có) vẫn phục vụ người dùng
2. Đơn cũ hơn 90 ngày KHÔNG còn trên Kafka: nạp một lần từ bản xuất dữ liệu của Sales, có kèm version
3. Deploy projection mới với group order-view-v2, auto.offset.reset=earliest, đặt quota đọc (bài 15)
4. Chờ lag về gần 0
5. Đối chiếu v1 và v2: số đơn theo ngày, tổng tiền, 1.000 đơn ngẫu nhiên
6. Chuyển đường đọc sang v2 bằng feature flag; giữ v1 thêm một tuần để quay lui
7. Xóa group cũ, bảng cũ
```

Bước 2 là giới hạn hay bị quên: Kafka chỉ phát lại được những gì **còn được giữ**.

### Consumer nào được phép replay?

| Loại | Replay? |
|---|---|
| Projection, search index, analytics | ✅ Kết quả ghi đè được |
| Kho, điểm thưởng | ⚠️ Chỉ khi idempotent, và phải thử trước |
| Email, thanh toán, hãng vận chuyển | ❌ Tác dụng phụ ra thế giới thật |

Chốt chặn cho nhóm cuối: bỏ qua sự kiện quá cũ. Dòng này không thay cho idempotency, nhưng nó biến một lần reset offset nhầm từ thảm họa thành chuyện nhỏ.

```csharp
if (clock.GetUtcNow() - evt.OccurredAt.ToDateTimeOffset() > TimeSpan.FromHours(24))
{
    log.LogWarning("Bỏ qua sự kiện cũ {EventId} ({At})", evt.EventId, evt.OccurredAt);
    return;
}
```

Cái giá: nếu service ngừng thật quá 24 giờ, các email trong khoảng đó cũng bị bỏ. Hãy chọn ngưỡng có chủ đích và đếm số sự kiện bị bỏ bằng metric.

---

## 📚 6. Kafka, RabbitMQ hay HTTP?

| Việc | Chọn | Vì sao |
|---|---|---|
| Sự kiện vòng đời đơn hàng | Kafka | Nhiều bên đọc, cần thứ tự theo đơn, cần đọc lại |
| CDC, catalog, analytics | Kafka | Debezium, compaction, Streams |
| Gửi email, xuất hóa đơn PDF, hoàn tiền | RabbitMQ | Một bên thực hiện; retry và delay cho từng việc |
| Kiểm tra giá lúc xem giỏ hàng | HTTP/gRPC | Khách đang chờ câu trả lời |

Hệ thống nhỏ hơn thì nên chọn **một** broker. Bookstore giữ cả hai vì RabbitMQ đã có sẵn và chạy ổn, không phải vì hai broker là kiến trúc lý tưởng.

---

## 🏆 7. Năm sự cố

### Sự cố 1: 40.000 email "đã nhận đơn" gửi lại

- **Diễn biến:** một kỹ sư muốn đọc lại một giờ dữ liệu cho `analytics`, nhưng gõ nhầm `--group notification-service --to-earliest --execute`. Khi đó service đang dừng để deploy, nên Kafka chấp nhận lệnh.
- **Vì sao idempotency không chặn hết:** job dọn dẹp xóa `processed_events` cũ hơn 7 ngày, trong khi topic giữ 90 ngày.
- **Sửa:** chốt chặn sự kiện cũ (mục 5); `processed_events` giữ lâu **ít nhất bằng retention** của topic; reset offset qua một script bắt buộc chạy `--dry-run` và có người thứ hai duyệt.
- **Bài học:** thời gian nhớ của cơ chế chống trùng phải dài hơn thời gian dữ liệu có thể quay lại.

### Sự cố 2: Kho bị giữ cho đơn đã hủy

- **Diễn biến:** DB của InventoryService chập chờn 5 phút. Vài trăm `placed` đi vào retry, `cancelled` của chúng được xử lý trước. Một tuần sau, kho thực tế nhiều hơn hệ thống 600 cuốn.
- **Sửa:** ghi dấu `CANCELLED` (mục 3); job đối soát hằng đêm so `reserved` với tổng các đơn còn hiệu lực.
- **Bài học:** đưa retry topic vào là **bỏ** đảm bảo thứ tự. Mọi handler có retry phải được test với thứ tự đảo.

### Sự cố 3: Cuộc đua giữa hai cách băm key

- **Diễn biến:** một service .NET mới phát `payment.payment-events` bằng producer cấu hình riêng, không dùng package chung. Join trong Kafka Streams giữa đơn hàng và thanh toán tụt từ gần 100% xuống khoảng 4% số cặp khớp, và không có lỗi nào trong log.
- **Chẩn đoán:** khớp ngẫu nhiên giữa 24 partition là khoảng 1/24 ≈ 4%. Con số đó chỉ thẳng vào partitioner.
- **Sửa:** `Murmur2Random` trong package bắt buộc `Bookstore.Kafka`; test hợp đồng kiểm tra bản ghi có key X nằm đúng partition kỳ vọng.
- **Bài học:** partitioner là một phần của **hợp đồng topic**, cùng với key và schema.

### Sự cố 4: Đĩa database đầy vì Debezium

- **Diễn biến:** tối thứ Sáu, mật khẩu của user `debezium` hết hạn, connector chuyển `FAILED`. Đơn vẫn đặt được nên không ai để ý. Sáng Chủ nhật, WAL chiếm 92% đĩa.
- **Quyết định khó:** `max_slot_wal_keep_size` cứu được DB nhưng làm slot mất hiệu lực, nghĩa là Debezium mất vị trí. Nhóm chọn đặt giới hạn đó, vì outbox vẫn còn dòng trong bảng để phát lại.
- **Sửa:** cảnh báo P1 khi task `FAILED` quá 5 phút và khi "tuổi đơn PENDING" vượt ngưỡng; quy trình phát lại từ bảng outbox; giữ dòng outbox 7 ngày thay vì 3 để qua được kỳ nghỉ dài.
- **Bài học:** outbox biến "mất sự kiện" thành "trễ sự kiện". Trễ thì vẫn phải có người biết.

### Sự cố 5: Replay làm chậm cả hệ thống

- **Diễn biến:** team Web replay 90 ngày giữa giờ cao điểm. Dữ liệu cũ đọc từ đĩa đẩy dữ liệu mới khỏi page cache, độ trễ gửi của mọi service tăng gấp nhiều lần.
- **Sửa:** quota cho group replay; tiered storage để dữ liệu cũ đọc từ object storage; chạy ngoài giờ cao điểm.
- **Bài học:** "consumer độc lập với nhau" đúng về logic, không đúng về tài nguyên.

---

## 📚 8. Biết hệ thống đang khỏe

| Chỉ số nghiệp vụ | Ngưỡng |
|---|---|
| p95 `placed` → `paid` (thanh toán tự động) | < 30 s |
| Đơn `PENDING` quá 35 phút | 0 |
| Độ trễ outbox → Kafka | < 5 s |
| Chênh lệch `reserved` với các đơn còn hiệu lực | 0 sau đối soát |
| Bản ghi mới trong mọi DLT | 0 |
| Doanh thu Streams so với tổng trong DB cuối ngày | Lệch < 0,1% |

Dòng cuối là một thói quen tốt: hai đường tính độc lập cho cùng một con số. Chúng lệch nhau thì một trong hai đang sai, và bạn biết trước ban giám đốc.

---

## 🗺️ Bản đồ kiến thức

| Quyết định | Bài |
|---|---|
| Log thay vì queue; key = `orderId`; murmur2 | [1](01-kafka-fundamentals.md) |
| Môi trường dev, tạo topic chủ động | [2](02-setup-tools.md) |
| 24 partition, RF 3, `min.insync.replicas` 2 | [3](03-topics-partitions-replication.md) |
| Retention 90 ngày, compaction, dữ liệu cá nhân | [4](04-storage-retention-compaction.md) |
| `acks=all`, idempotence, batching | [5](05-reliable-producer.md) |
| Commit sau xử lý, idempotency, rebalance | [6](06-consumer-groups.md) |
| Retry topic, DLT, khi nào dừng thay vì retry | [7](07-error-handling-retry-dlt.md) |
| Transaction cho điểm thưởng | [8](08-exactly-once-transactions.md) |
| Protobuf, `oneof`, `order_version` | [9](09-schema-event-design.md) |
| Service Java / service .NET | [10](10-spring-kafka.md), [11](11-dotnet-confluent-kafka.md) |
| Outbox + Debezium | [12](12-outbox-cdc-connect.md) |
| Test trùng, đảo thứ tự, DLT | [13](13-testing.md) |
| Doanh thu theo phút | [14](14-kafka-streams.md) |
| Sáu broker ba zone, quota, MM2 | [15](15-cluster-performance.md) |
| Cảnh báo, runbook, ACL | [16](16-operations-security.md) |

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Hai loại key trong một topic | Mất thứ tự | Tách topic theo ý nghĩa của key |
| Tin rằng cùng key là luôn đúng thứ tự | Sai khi có retry topic | Handler chịu được đảo thứ tự, có test |
| Coi "hết hàng" là exception | Retry vô ích, DLT đầy | Phát sự kiện kết quả |
| Timeout cổng thanh toán = thất bại | Trừ tiền nhưng hủy đơn | Hỏi lại bằng idempotency key |
| `processed_events` dọn sớm hơn retention | Replay vượt qua chống trùng | Giữ lâu hơn retention |
| Replay consumer có tác dụng phụ | Gửi lại email, trừ tiền lại | Tách projection khỏi tác dụng phụ; chặn sự kiện cũ |
| Nghĩ Kafka giữ mọi lịch sử | Read model thiếu đơn cũ | Nạp ban đầu từ nguồn |
| Không đối soát | Sai lệch tích lũy âm thầm | Job đối soát hằng đêm |
| Ai cũng phát được vào topic đơn hàng | Không còn nguồn sự thật | Một chủ sở hữu, ACL |

---

## 💼 Câu hỏi phỏng vấn

**1. Thiết kế luồng đặt hàng bằng Kafka. Bắt đầu từ đâu?**
<details><summary>Đáp án</summary>

Từ các thực thể và yêu cầu thứ tự: vòng đời đơn hàng cần thứ tự theo đơn nên một topic với key orderId. Xác định chủ sở hữu từng topic và ai được phát. Đặt hàng ghi DB và outbox trong một transaction, trả 202. Các bước tiếp theo là saga: giữ kho, thanh toán, giao hàng, mỗi bước có bù trừ, bước khó hoàn tác đặt sau. Mọi consumer idempotent và chịu được đảo thứ tự, có retry và DLT. Cuối cùng là schema, giám sát theo nghiệp vụ và đối soát.
</details>

**2. Hai sự kiện cùng key vẫn có thể bị xử lý sai thứ tự không?**
<details><summary>Đáp án</summary>

Có: khi một bản ghi đi vào retry topic còn bản sau được xử lý ngay; khi tăng số partition; khi các producer dùng partitioner khác nhau; khi consumer xử lý song song trong một partition; hoặc khi producer tắt idempotence. Xử lý bằng state machine, version của thực thể, hoặc ghi lại dấu vết của thao tác đến sớm.
</details>

**3. Làm sao dựng một read model mới từ Kafka mà không gián đoạn?**
<details><summary>Đáp án</summary>

Tạo bảng mới và consumer group mới đọc từ earliest, song song với bản cũ. Nạp trước phần dữ liệu cũ hơn retention từ hệ thống nguồn. Projection phải idempotent, có điều kiện version. Chờ lag về gần không, đối chiếu số liệu, chuyển đường đọc bằng feature flag, giữ bản cũ để quay lui. Đặt quota để replay không ảnh hưởng các consumer khác.
</details>

**4. `payment.succeeded` đến khi đơn đã hủy vì quá hạn. Xử lý thế nào?**
<details><summary>Đáp án</summary>

Không đưa đơn về PAID vì kho đã nhả. State machine nhận ra tổ hợp này và phát yêu cầu hoàn tiền trong cùng transaction qua outbox, thông báo cho khách, và đếm bằng metric. Yêu cầu hoàn tiền phải idempotent theo mã thanh toán.
</details>

**5. Nếu cả cluster Kafka ngừng một giờ thì sao?**
<details><summary>Đáp án</summary>

Khách vẫn đặt được đơn vì OrderService chỉ ghi DB và outbox. Sự kiện nằm trong bảng outbox và WAL; đơn dừng ở PENDING. Khi Kafka trở lại, Debezium đọc tiếp từ vị trí đã lưu, các consumer xử lý phần tồn đọng. Cần đủ đĩa cho WAL, và nên tạm ngừng tính hạn thanh toán để không hủy hàng loạt đơn không có lỗi.
</details>

**6. Khi nào kiến trúc này là quá mức cần thiết?**
<details><summary>Đáp án</summary>

Khi chỉ có một team, một ứng dụng và một database. Lúc đó một modular monolith với transaction DB cho cả đơn hàng và kho đơn giản hơn, nhất quán ngay, dễ gỡ lỗi. Có thể bắt đầu bằng module và domain event nội bộ, thêm outbox và broker khi thật sự có nhiều consumer độc lập, nhu cầu đọc lại lịch sử, hoặc cần cô lập lỗi giữa các team.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Vẽ sequence diagram cho ba đường đi: thành công, hết hàng, thanh toán lỗi. Ghi topic, key và group ở mỗi mũi tên.
2. Viết unit test cho mọi ô của bảng state machine ở mục 4.

**Trung bình**
3. Viết test cho `OrderEventsInventoryHandler` với ba kịch bản: `placed` lặp lại, `cancelled` đến trước `placed`, và `cancelled` lặp lại. Kiểm tra `reserved` về đúng 0.
4. Dựng `order_view_v2` bằng replay theo quy trình ở mục 5, gồm cả bước nạp dữ liệu cũ và đối chiếu.

**Nâng cao: dự án tổng hợp**
5. Dựng luồng đầy đủ bằng Docker Compose: OrderService (Java), InventoryService và PaymentService (.NET), Debezium, Schema Registry, dashboard doanh thu. Tiêu chí hoàn thành:
   - Gửi 10.000 đơn, trong đó 5% hết hàng và 5% thanh toán lỗi.
   - Trong lúc chạy, kill ngẫu nhiên consumer và pause Kafka 60 giây.
   - Kết thúc: không đơn nào kẹt ở `PENDING`, tồn kho đối soát khớp, doanh thu trong Streams bằng doanh thu trong DB.
6. Viết post-mortem cho một sự cố bạn tự gây ra trong bài 5: dòng thời gian, nguyên nhân gốc, vì sao chưa phát hiện sớm hơn, và hành động khắc phục.

---

## 🔗 Tài liệu tham khảo

- Chris Richardson: [Pattern: Saga](https://microservices.io/patterns/data/saga.html) · [Pattern: CQRS](https://microservices.io/patterns/data/cqrs.html)
- Martin Kleppmann: [Turning the database inside-out](https://martin.kleppmann.com/2015/03/04/turning-the-database-inside-out.html)
- Ben Stopford: *Designing Event-Driven Systems* (O'Reilly / Confluent, 2018)
- Adam Bellemare: *Building Event-Driven Microservices* (O'Reilly, 2020)
- Pat Helland: [Life beyond Distributed Transactions](https://queue.acm.org/detail.cfm?id=3025012)
- Liên quan trong repo: [RabbitMQ bài 17: Case study](../09-rabbitmq/17-case-study-bookstore.md) · [Design Pattern: State](../06-design-patterns/20-state.md)

---

🎉 **Hết chuyên đề Kafka.** Quay lại [ROADMAP](ROADMAP.md) để ôn theo lộ trình, hoặc làm dự án tổng hợp ở bài tập 5.
