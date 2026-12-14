# Bài 10: Facade (Mặt tiền) ⭐

> Chuyên đề: Design Pattern · [← Bài trước](09-decorator.md) · [Roadmap](ROADMAP.md) · [Bài sau →](11-flyweight.md)

> **Bối cảnh:** Đặt một đơn sách ở bookstore cần bốn hệ thống con: **kho** (giữ hàng), **thanh toán** (trừ tiền qua cổng VNPay/MoMo), **giao hàng** (tạo vận đơn GHN) và **thông báo** (gửi email xác nhận). Ban đầu `OrderController` gọi thẳng cả bốn. Rồi app mobile cần endpoint riêng, rồi admin cần "tạo đơn hộ khách" từ trang quản trị: cùng một chuỗi gọi được copy sang ba nơi, mỗi nơi xử lý lỗi một kiểu. Một lần cổng thanh toán timeout, bản copy ở app mobile quên trả hàng về kho, và 200 cuốn sách "bị giữ" vĩnh viễn. **Facade** gom quy trình đó về **một cửa duy nhất**: `CheckoutFacade.PlaceOrder(...)`.

## 🎯 Mục tiêu

- Hiểu Facade giải quyết vấn đề gì: **giảm độ phức tạp phía client** khi phải làm việc với nhiều thành phần của một hệ thống con.
- Viết được Facade bằng C# và Java, kèm xử lý lỗi/bù trừ (compensation) đúng chỗ.
- Nhận ra Facade trong JDK/Spring (`JdbcTemplate`, SLF4J) và .NET (`WebApplication.CreateBuilder`, `File.ReadAllText`).
- Phân biệt Facade với Adapter, Mediator, Proxy và với "Application Service" trong kiến trúc phân lớp.
- Biết dấu hiệu Facade biến thành **God object** và cách tránh.

## 🧰 Chuẩn bị

- SOLID, đặc biệt SRP và DIP: [C# bài 3b: SOLID](../07-csharp-core/03b-solid.md).
- Dependency Injection: [ASP.NET Core bài 2](../08-aspnet-core/02-dependency-injection.md), [Spring Core](../02-spring-boot/01-spring-core.md).
- Nên đọc trước [bài 6: Adapter](06-adapter.md) (bọc SDK thanh toán) vì Facade trong bài này dùng lại interface `PaymentGateway` theo tinh thần đó.

---

## 📚 Lý thuyết

### Vấn đề & ý tưởng

Một hệ thống con (subsystem) càng mạnh thì càng nhiều "nút bấm". Client chỉ muốn làm **một việc** ("đặt hàng", "đọc file", "khởi động web app") nhưng phải biết:

- gọi những class nào, **theo thứ tự nào**;
- tham số nào lấy từ kết quả bước trước;
- bước nào thất bại thì phải **hoàn tác** bước nào.

Kiến thức đó bị rải ra mọi client. Sửa quy trình (thêm bước tính điểm thưởng chẳng hạn) là phải đi tìm và sửa mọi nơi.

> *"Provide a unified interface to a set of interfaces in a subsystem. Facade defines a higher-level interface that makes the subsystem easier to use."* (GoF)

Ý tưởng: tạo một class đứng trước subsystem, cung cấp **vài method ở mức use case**. Client chỉ nói chuyện với Facade. Subsystem **vẫn dùng trực tiếp được** khi cần, Facade không khóa chúng lại; nó chỉ là lối đi tắt cho trường hợp phổ biến.

```
   Trước                                   Sau
 ┌────────────┐                         ┌────────────┐
 │ Controller │──┬──► Inventory         │ Controller │
 └────────────┘  ├──► Payment           └─────┬──────┘
 ┌────────────┐  ├──► Shipping                │
 │ MobileApi  │──┤──► Notification      ┌─────▼──────────┐
 └────────────┘  │                      │ CheckoutFacade │──┬──► Inventory
 ┌────────────┐  │                      └─────▲──────────┘  ├──► Payment
 │ AdminTool  │──┘                            │             ├──► Shipping
 └────────────┘                         MobileApi, AdminTool└──► Notification
  3 client × 4 subsystem = 12 phụ thuộc  3 client × 1 facade + 4 = 7 phụ thuộc
```

### Cấu trúc

```mermaid
classDiagram
    class Client
    class CheckoutFacade {
        +PlaceOrder(request) CheckoutResult
    }
    class InventoryService {
        +Reserve(lines) string
        +Release(reservationId)
    }
    class PaymentService {
        +Charge(customerId, amount) string
        +Refund(paymentId)
    }
    class ShippingService {
        +CreateShipment(orderId, address) string
    }
    class NotificationService {
        +SendOrderConfirmation(email, orderId)
    }
    Client --> CheckoutFacade
    CheckoutFacade --> InventoryService
    CheckoutFacade --> PaymentService
    CheckoutFacade --> ShippingService
    CheckoutFacade --> NotificationService
```

| Thành phần | Vai trò |
|---|---|
| **Facade** (`CheckoutFacade`) | Biết subsystem nào lo việc gì, gọi theo đúng thứ tự, gom kết quả, xử lý lỗi xuyên bước. Không tự chứa logic nghiệp vụ của từng bước. |
| **Subsystem classes** (`InventoryService`, `PaymentService`...) | Làm việc thật. **Không biết** Facade tồn tại (không tham chiếu ngược). |
| **Client** | Gọi Facade cho trường hợp phổ biến; vẫn có thể gọi thẳng subsystem cho trường hợp đặc biệt. |

Hai điểm quan trọng:
1. Phụ thuộc chỉ đi **một chiều**: Facade → subsystem. Subsystem gọi ngược Facade là dấu hiệu thiết kế sai.
2. Facade **không thêm khả năng mới**, chỉ đơn giản hóa cách dùng khả năng có sẵn. Nếu bạn thấy mình viết thuật toán tính giá trong Facade, thuật toán đó đang ở sai chỗ.

### Ví dụ tối giản

**C#**

```csharp
public record OrderLine(string Isbn, int Quantity, decimal UnitPrice);
public record CheckoutRequest(string CustomerId, string Email, string Address, List<OrderLine> Lines);
public record CheckoutResult(string OrderId, string PaymentId, string TrackingCode);

// ── Subsystem: mỗi class một việc, không biết Facade ──
public class InventoryService
{
    public string Reserve(List<OrderLine> lines)
    {
        Console.WriteLine($"[Kho] Giữ {lines.Sum(l => l.Quantity)} cuốn");
        return $"RSV-{Guid.NewGuid():N}"[..12];
    }
    public void Release(string reservationId) => Console.WriteLine($"[Kho] Trả lại {reservationId}");
}

public class PaymentService
{
    public string Charge(string customerId, decimal amount)
    {
        Console.WriteLine($"[Thanh toán] Trừ {amount:N0}đ của {customerId}");
        return "PAY-001";
    }
}

public class ShippingService
{
    public string CreateShipment(string orderId, string address) => $"GHN-{orderId}";
}

public class NotificationService
{
    public void SendOrderConfirmation(string email, string orderId) =>
        Console.WriteLine($"[Email] Gửi xác nhận {orderId} tới {email}");
}

// ── Facade: một method ở mức use case ──
public class CheckoutFacade(
    InventoryService inventory, PaymentService payment,
    ShippingService shipping, NotificationService notification)
{
    public CheckoutResult PlaceOrder(CheckoutRequest req)
    {
        var orderId = $"ORD-{DateTime.UtcNow:yyyyMMddHHmmss}";
        var total = req.Lines.Sum(l => l.UnitPrice * l.Quantity);

        inventory.Reserve(req.Lines);
        var paymentId = payment.Charge(req.CustomerId, total);
        var tracking = shipping.CreateShipment(orderId, req.Address);
        notification.SendOrderConfirmation(req.Email, orderId);

        return new CheckoutResult(orderId, paymentId, tracking);
    }
}
```

```csharp
// Client: chỉ biết Facade
var facade = new CheckoutFacade(new InventoryService(), new PaymentService(),
                                new ShippingService(), new NotificationService());
var result = facade.PlaceOrder(new CheckoutRequest(
    "C42", "an@example.com", "12 Lý Thường Kiệt, Hà Nội",
    [new OrderLine("978-604-1", 2, 120_000m), new OrderLine("978-604-2", 1, 85_000m)]));
Console.WriteLine(result);
```

**Java**

```java
import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.util.List;
import java.util.UUID;

record OrderLine(String isbn, int quantity, BigDecimal unitPrice) {}
record CheckoutRequest(String customerId, String email, String address, List<OrderLine> lines) {}
record CheckoutResult(String orderId, String paymentId, String trackingCode) {}

class InventoryService {
    String reserve(List<OrderLine> lines) {
        int count = lines.stream().mapToInt(OrderLine::quantity).sum();
        System.out.println("[Kho] Giữ " + count + " cuốn");
        return "RSV-" + UUID.randomUUID().toString().substring(0, 8);
    }
    void release(String reservationId) { System.out.println("[Kho] Trả lại " + reservationId); }
}

class PaymentService {
    String charge(String customerId, BigDecimal amount) {
        System.out.println("[Thanh toán] Trừ " + amount + "đ của " + customerId);
        return "PAY-001";
    }
}

class ShippingService {
    String createShipment(String orderId, String address) { return "GHN-" + orderId; }
}

class NotificationService {
    void sendOrderConfirmation(String email, String orderId) {
        System.out.println("[Email] Gửi xác nhận " + orderId + " tới " + email);
    }
}

class CheckoutFacade {
    private final InventoryService inventory;
    private final PaymentService payment;
    private final ShippingService shipping;
    private final NotificationService notification;

    CheckoutFacade(InventoryService inventory, PaymentService payment,
                   ShippingService shipping, NotificationService notification) {
        this.inventory = inventory; this.payment = payment;
        this.shipping = shipping; this.notification = notification;
    }

    CheckoutResult placeOrder(CheckoutRequest req) {
        String orderId = "ORD-" + LocalDateTime.now().format(DateTimeFormatter.ofPattern("yyyyMMddHHmmss"));
        BigDecimal total = req.lines().stream()
            .map(l -> l.unitPrice().multiply(BigDecimal.valueOf(l.quantity())))
            .reduce(BigDecimal.ZERO, BigDecimal::add);

        inventory.reserve(req.lines());
        String paymentId = payment.charge(req.customerId(), total);
        String tracking = shipping.createShipment(orderId, req.address());
        notification.sendOrderConfirmation(req.email(), orderId);

        return new CheckoutResult(orderId, paymentId, tracking);
    }
}
```

Ví dụ này cố tình **chưa** xử lý lỗi: nếu `Charge` ném exception thì hàng đã giữ không được trả. Phần "Áp dụng vào dự án" sẽ sửa điều đó, và đó chính là lý do quan trọng nhất để có Facade: **logic xuyên bước nằm ở một chỗ**.

> ☕ **So với Java:** primary constructor C# 12 (`class CheckoutFacade(InventoryService inventory, ...)`) thay cho bốn field `final` + constructor gán tay. Bên Java, Lombok `@RequiredArgsConstructor` cho kết quả tương tự. Record hai bên gần như tương đương; khác biệt là `decimal` của C# là kiểu số có sẵn, còn Java phải dùng `BigDecimal` với `multiply`/`add`.

### Các biến thể

| Biến thể | Mô tả | Khi nào dùng |
|---|---|---|
| **Facade đơn giản** | Một class, vài method use case, phụ thuộc trực tiếp vào class cụ thể của subsystem | Script, công cụ nội bộ, subsystem ổn định |
| **Facade có interface** (`ICheckoutFacade`) | Client phụ thuộc interface; test client bằng fake | Khi client có logic đáng test riêng (controller hiếm khi cần) |
| **Nhiều Facade cho một subsystem** | `CheckoutFacade`, `ReturnFacade`, `OrderQueryFacade` thay vì một `OrderFacade` khổng lồ | Khi Facade bắt đầu phình (> 7–10 method, nhiều dependency) |
| **Module Facade / Public API** | Trong modular monolith, mỗi module chỉ lộ một Facade; mọi class khác là `internal` (C#) / package-private (Java) | Giữ ranh giới module, chuẩn bị tách microservice |
| **Facade ở mức kiến trúc** | API Gateway, Backend-for-Frontend (BFF) gom nhiều service thành một endpoint | Frontend không nên gọi 5 microservice để vẽ một trang |

---

## 🛒 Áp dụng vào dự án

### Code "trước": mùi code

**C#**

```csharp
app.MapPost("/orders", async (CheckoutRequest req, IInventoryService inventory,
    IPaymentGateway payment, IShippingClient shipping, IEmailSender email,
    AppDbContext db, CancellationToken ct) =>
{
    var reservationId = await inventory.ReserveAsync(req.Lines, ct);
    var total = req.Lines.Sum(l => l.UnitPrice * l.Quantity);
    if (req.VoucherCode == "FREESHIP") total -= 0;              // logic giá lọt vào endpoint
    string paymentId;
    try
    {
        paymentId = await payment.ChargeAsync(req.CustomerId, total, ct);
    }
    catch (PaymentFailedException)
    {
        await inventory.ReleaseAsync(reservationId, ct);
        return Results.Problem("Thanh toán thất bại", statusCode: 402);
    }
    var order = new Order { /* ... 15 dòng map ... */ };
    db.Orders.Add(order);
    await db.SaveChangesAsync(ct);
    var tracking = await shipping.CreateShipmentAsync(order.Id, req.Address, ct);
    await email.SendAsync(req.Email, "Đặt hàng thành công", $"Mã vận đơn {tracking}", ct);
    return Results.Ok(new { order.Id, tracking });
});

// Admin "tạo đơn hộ khách": copy gần y hệt, nhưng quên Release khi thanh toán lỗi
// MobileApi: copy lần nữa, gửi email TRƯỚC khi lưu DB → khách nhận mail cho đơn không tồn tại
```

**Java**

```java
@RestController
@RequiredArgsConstructor
class OrderController {
    private final InventoryClient inventory;
    private final PaymentGateway payment;
    private final ShippingClient shipping;
    private final MailSender mail;
    private final OrderRepository orders;

    @PostMapping("/orders")
    ResponseEntity<?> place(@RequestBody CheckoutRequest req) {
        String reservationId = inventory.reserve(req.lines());
        BigDecimal total = /* tính tổng... */ BigDecimal.ZERO;
        String paymentId;
        try {
            paymentId = payment.charge(req.customerId(), total);
        } catch (PaymentFailedException e) {
            inventory.release(reservationId);
            return ResponseEntity.status(402).body("Thanh toán thất bại");
        }
        Order order = orders.save(Order.from(req, paymentId));
        String tracking = shipping.createShipment(order.getId(), req.address());
        mail.send(/* ... */);
        return ResponseEntity.ok(Map.of("id", order.getId(), "tracking", tracking));
    }
}
// AdminOrderController, MobileOrderController: copy-paste với sai khác nhỏ
```

Mùi code:
- **Controller biết quá nhiều**: 6 dependency, thứ tự gọi, cách bù trừ. Controller lẽ ra chỉ lo HTTP (parse request, trả status code).
- **Shotgun surgery**: thêm bước "cộng điểm thành viên" phải sửa 3 controller.
- **Xử lý lỗi không nhất quán**: mỗi bản copy bù trừ một kiểu, bug chỉ lộ ra khi cổng thanh toán chập chờn.
- **Khó test**: muốn test quy trình đặt hàng phải dựng cả HTTP pipeline.

### Refactor bằng pattern

Gom toàn bộ quy trình vào `CheckoutFacade`. Các subsystem được truy cập qua interface (DIP) để Facade test được bằng fake. Facade chịu trách nhiệm **bù trừ** khi bước sau thất bại.

```
PlaceOrderAsync
  1. Reserve kho ─────────────── lỗi → ném OutOfStock (chưa có gì để hoàn tác)
  2. Charge thanh toán ───────── lỗi → Release kho, ném
  3. Lưu Order (DB) ──────────── lỗi → Refund + Release, ném
  4. Tạo vận đơn ─────────────── lỗi → KHÔNG hoàn tác; đánh dấu đơn "chờ tạo vận đơn", job retry sau
  5. Gửi email ───────────────── lỗi → log, bỏ qua (không làm hỏng đơn đã thanh toán)
```

Quyết định "lỗi ở bước nào thì hoàn tác gì" là **quy tắc nghiệp vụ**; giờ nó nằm ở đúng một chỗ, đọc từ trên xuống là hiểu.

**C#**

```csharp
public record OrderLine(string Isbn, int Quantity, decimal UnitPrice);
public record CheckoutRequest(string CustomerId, string Email, string Address, List<OrderLine> Lines);
public record CheckoutResult(Guid OrderId, string? TrackingCode);

public interface IInventoryService
{
    Task<string> ReserveAsync(IReadOnlyList<OrderLine> lines, CancellationToken ct);
    Task ReleaseAsync(string reservationId, CancellationToken ct);
}
public interface IPaymentGateway
{
    Task<string> ChargeAsync(string customerId, decimal amount, CancellationToken ct);
    Task RefundAsync(string paymentId, CancellationToken ct);
}
public interface IShippingClient
{
    Task<string> CreateShipmentAsync(Guid orderId, string address, CancellationToken ct);
}
public interface IOrderNotifier
{
    Task OrderPlacedAsync(string email, Guid orderId, CancellationToken ct);
}
public interface IOrderStore
{
    Task SaveAsync(Guid orderId, CheckoutRequest req, string paymentId, CancellationToken ct);
    Task MarkPendingShipmentAsync(Guid orderId, CancellationToken ct);
}

public sealed class CheckoutFacade(
    IInventoryService inventory, IPaymentGateway payment, IOrderStore orders,
    IShippingClient shipping, IOrderNotifier notifier, ILogger<CheckoutFacade> logger)
{
    public async Task<CheckoutResult> PlaceOrderAsync(CheckoutRequest req, CancellationToken ct = default)
    {
        var orderId = Guid.NewGuid();
        var total = req.Lines.Sum(l => l.UnitPrice * l.Quantity);

        var reservationId = await inventory.ReserveAsync(req.Lines, ct);

        string paymentId;
        try
        {
            paymentId = await payment.ChargeAsync(req.CustomerId, total, ct);
        }
        catch
        {
            await inventory.ReleaseAsync(reservationId, CancellationToken.None);
            throw;
        }

        try
        {
            await orders.SaveAsync(orderId, req, paymentId, ct);
        }
        catch
        {
            await payment.RefundAsync(paymentId, CancellationToken.None);
            await inventory.ReleaseAsync(reservationId, CancellationToken.None);
            throw;
        }

        string? tracking = null;
        try
        {
            tracking = await shipping.CreateShipmentAsync(orderId, req.Address, ct);
        }
        catch (Exception ex)
        {
            logger.LogWarning(ex, "Tạo vận đơn thất bại cho {OrderId}, sẽ retry", orderId);
            await orders.MarkPendingShipmentAsync(orderId, ct);
        }

        try
        {
            await notifier.OrderPlacedAsync(req.Email, orderId, ct);
        }
        catch (Exception ex)
        {
            logger.LogWarning(ex, "Gửi email xác nhận thất bại cho {OrderId}", orderId);
        }

        return new CheckoutResult(orderId, tracking);
    }
}
```

Chú ý `CancellationToken.None` trong nhánh bù trừ: nếu client đã hủy request thì `ct` đã bị cancel, truyền `ct` vào `ReleaseAsync` sẽ khiến **chính bước hoàn tác bị hủy**, để lại đúng bug "200 cuốn bị giữ" ở đầu bài.

**Java**

```java
public record OrderLine(String isbn, int quantity, BigDecimal unitPrice) {}
public record CheckoutRequest(String customerId, String email, String address, List<OrderLine> lines) {}
public record CheckoutResult(UUID orderId, String trackingCode) {}

public interface InventoryService {
    String reserve(List<OrderLine> lines);
    void release(String reservationId);
}
public interface PaymentGateway {
    String charge(String customerId, BigDecimal amount);
    void refund(String paymentId);
}
public interface ShippingClient { String createShipment(UUID orderId, String address); }
public interface OrderNotifier  { void orderPlaced(String email, UUID orderId); }
public interface OrderStore {
    void save(UUID orderId, CheckoutRequest req, String paymentId);
    void markPendingShipment(UUID orderId);
}

public final class CheckoutFacade {
    private static final Logger log = LoggerFactory.getLogger(CheckoutFacade.class);

    private final InventoryService inventory;
    private final PaymentGateway payment;
    private final OrderStore orders;
    private final ShippingClient shipping;
    private final OrderNotifier notifier;

    public CheckoutFacade(InventoryService inventory, PaymentGateway payment, OrderStore orders,
                          ShippingClient shipping, OrderNotifier notifier) {
        this.inventory = inventory; this.payment = payment; this.orders = orders;
        this.shipping = shipping; this.notifier = notifier;
    }

    public CheckoutResult placeOrder(CheckoutRequest req) {
        UUID orderId = UUID.randomUUID();
        BigDecimal total = req.lines().stream()
            .map(l -> l.unitPrice().multiply(BigDecimal.valueOf(l.quantity())))
            .reduce(BigDecimal.ZERO, BigDecimal::add);

        String reservationId = inventory.reserve(req.lines());

        String paymentId;
        try {
            paymentId = payment.charge(req.customerId(), total);
        } catch (RuntimeException e) {
            inventory.release(reservationId);
            throw e;
        }

        try {
            orders.save(orderId, req, paymentId);
        } catch (RuntimeException e) {
            payment.refund(paymentId);
            inventory.release(reservationId);
            throw e;
        }

        String tracking = null;
        try {
            tracking = shipping.createShipment(orderId, req.address());
        } catch (RuntimeException e) {
            log.warn("Tạo vận đơn thất bại cho {}, sẽ retry", orderId, e);
            orders.markPendingShipment(orderId);
        }

        try {
            notifier.orderPlaced(req.email(), orderId);
        } catch (RuntimeException e) {
            log.warn("Gửi email xác nhận thất bại cho {}", orderId, e);
        }

        return new CheckoutResult(orderId, tracking);
    }
}
```

Giờ ba client (web, mobile, admin) chỉ còn một dòng gọi Facade. Unit test Facade bằng fake cho từng interface, kiểm tra kịch bản "thanh toán lỗi thì kho được trả" mà không cần HTTP hay database.

> ⚠️ Bù trừ trong-process như trên **không chịu được crash**: nếu server chết giữa bước 2 và bước 3, không ai gọi `Refund`. Hệ thống thật thường bổ sung **outbox pattern** hoặc **saga** (bước nào cũng ghi trạng thái, job nền dọn dẹp). Facade vẫn là nơi đúng để khởi động saga; chỉ là phần "nhớ phải hoàn tác" chuyển từ `try/catch` sang dữ liệu bền vững. Xem [ASP.NET Core bài 11](../08-aspnet-core/11-background-messaging.md) và [Spring bài 10](../02-spring-boot/10-async-messaging.md).

### Phiên bản Spring Boot & ASP.NET Core

**C# (ASP.NET Core Minimal API)**

```csharp
// Program.cs: composition root
builder.Services.AddScoped<IInventoryService, InventoryService>();
builder.Services.AddScoped<IOrderStore, EfOrderStore>();
builder.Services.AddScoped<IOrderNotifier, EmailOrderNotifier>();
builder.Services.AddHttpClient<IPaymentGateway, VnPayGateway>();
builder.Services.AddHttpClient<IShippingClient, GhnShippingClient>();
builder.Services.AddScoped<CheckoutFacade>();               // Facade không cần interface

// Endpoint chỉ còn lo HTTP
app.MapPost("/orders", async (CheckoutRequest req, CheckoutFacade checkout, CancellationToken ct) =>
{
    var result = await checkout.PlaceOrderAsync(req, ct);
    return Results.Created($"/orders/{result.OrderId}", result);
});

app.MapPost("/admin/orders", async (CheckoutRequest req, CheckoutFacade checkout, CancellationToken ct) =>
    Results.Ok(await checkout.PlaceOrderAsync(req, ct)))
   .RequireAuthorization("Admin");
```

Map exception (`OutOfStockException` → 409, `PaymentFailedException` → 402) bằng `IExceptionHandler` toàn cục, không lặp `try/catch` trong từng endpoint.

Vòng đời: Facade là **Scoped** vì nó phụ thuộc `IOrderStore` (bọc `DbContext`, Scoped). Đăng ký Facade là Singleton sẽ dính lỗi captive dependency, xem [ASP.NET Core bài 2](../08-aspnet-core/02-dependency-injection.md).

**Java (Spring Boot)**

```java
@Service
@RequiredArgsConstructor
public class CheckoutFacade {
    private final InventoryService inventory;
    private final PaymentGateway payment;
    private final OrderStore orders;
    private final ShippingClient shipping;
    private final OrderNotifier notifier;

    public CheckoutResult placeOrder(CheckoutRequest req) { /* như trên */ }
}

@RestController
@RequiredArgsConstructor
class OrderController {
    private final CheckoutFacade checkout;

    @PostMapping("/orders")
    ResponseEntity<CheckoutResult> place(@Valid @RequestBody CheckoutRequest req) {
        CheckoutResult result = checkout.placeOrder(req);
        return ResponseEntity.created(URI.create("/orders/" + result.orderId())).body(result);
    }
}
```

> ☕ **So với Spring:** đừng đặt `@Transactional` lên **cả** `placeOrder`. Transaction DB sẽ bị giữ mở trong lúc gọi HTTP sang cổng thanh toán và GHN (vài giây), chiếm connection pool; và rollback DB không hoàn tác được tiền đã trừ. Đặt `@Transactional` ở `OrderStore.save` (chỉ bao phần DB), còn Facade điều phối các bước bên ngoài transaction. Bên ASP.NET Core cũng vậy: `SaveChangesAsync` tự là một transaction, đừng mở `BeginTransactionAsync` bao quanh lời gọi HTTP.

**Facade và "Application Service"**: trong kiến trúc phân lớp/Clean Architecture, class kiểu `CheckoutFacade` thường được gọi là *application service* hoặc *use case handler* (`PlaceOrderHandler`). Về bản chất đó là Facade: một điểm vào cho một use case, điều phối domain + hạ tầng. Tên gọi không quan trọng, nguyên tắc giữ nguyên: **mỏng, chỉ điều phối, không chứa quy tắc nghiệp vụ chi tiết**.

---

## 🔍 Gặp ở đâu trong JDK/Spring & .NET

| Nơi | Facade che giấu cái gì |
|---|---|
| **SLF4J** (*Simple Logging Facade for Java*) | Tên đã nói lên tất cả: một API logging thống nhất đứng trước Logback, Log4j2, JUL. Code gọi `LoggerFactory.getLogger(...)`, không biết backend nào. |
| **Spring `JdbcTemplate`** | Mở/đóng `Connection`, tạo `PreparedStatement`, duyệt `ResultSet`, dịch `SQLException` sang `DataAccessException`. Bạn chỉ viết `jdbcTemplate.query(sql, rowMapper, args)`. (Nó đồng thời là Template Method, xem [bài 22](22-template-method.md).) |
| **Spring Boot `SpringApplication.run(...)`** | Tạo `ApplicationContext`, nạp cấu hình, auto-configuration, khởi động web server: hàng chục bước sau một lời gọi. |
| **Spring `RestClient` / `RestTemplate`** | Tạo request, chọn `HttpMessageConverter`, đọc body, map lỗi HTTP. |
| **.NET `WebApplication.CreateBuilder(args)`** | Thiết lập configuration (appsettings, env vars, command line), logging, DI container, Kestrel, host lifetime. Xem [ASP.NET Core bài 1](../08-aspnet-core/01-aspnet-core-hosting.md). |
| **.NET `File.ReadAllText` / `File.WriteAllText`** | Mở `FileStream`, tạo `StreamReader`, dò encoding, đọc hết, đóng file. |
| **.NET `HttpClient.GetFromJsonAsync<T>`** | Gửi request, kiểm tra status, đọc stream, deserialize bằng `System.Text.Json`. |
| **.NET `ILogger` / `LoggerFactory`** | Một API logging trước nhiều provider (console, Serilog, OpenTelemetry), cùng tinh thần SLF4J. |

Điểm chung: tất cả đều **không khóa** subsystem. Cần kiểm soát chi tiết? Bạn vẫn dùng `FileStream`, `Connection`, `HostBuilder` thủ công được.

---

## ⚖️ Khi nào dùng / Khi nào KHÔNG dùng

**Nên dùng khi:**
- Có **từ hai client trở lên** lặp lại cùng chuỗi gọi nhiều thành phần.
- Quy trình có **logic xuyên bước** (thứ tự, bù trừ, retry) cần nhất quán.
- Muốn đặt **ranh giới module**: module khác chỉ được gọi qua Facade, nội bộ tự do thay đổi.
- Bọc một thư viện/SDK phức tạp mà project chỉ dùng 10% tính năng (vd. SDK lưu trữ đám mây chỉ cần `Upload`/`GetUrl`).

**KHÔNG nên dùng khi:**
- **Chỉ có một client** và chuỗi gọi ngắn (2–3 dòng). Một private method trong chính service đó là đủ; tạo class Facade chỉ thêm một file để nhảy qua.
- Facade chỉ **chuyển tiếp 1:1** (`facade.GetBook(id) => bookService.GetBook(id)`). Đó là lớp gián tiếp vô ích, không đơn giản hóa gì. Để client gọi thẳng `BookService`.
- Bạn định dùng Facade để **giấu một thiết kế tồi** bên dưới (subsystem rối, vòng phụ thuộc). Facade chỉ dời chỗ đau; sửa subsystem trước.
- Subsystem là **một class duy nhất** có interface xấu: đó là việc của Adapter (đổi interface), không phải Facade (gom nhiều thứ).

Ví dụ "đủ đơn giản": một `ReportService` cần lấy dữ liệu từ repository rồi xuất CSV, chỉ endpoint báo cáo dùng. Viết thẳng trong `ReportService.ExportAsync`, không cần `ReportFacade`.

---

## 🔄 So sánh với pattern dễ nhầm

| | **Facade** | **Adapter** ([bài 6](06-adapter.md)) | **Mediator** ([bài 17](17-mediator.md)) | **Proxy** ([bài 12](12-proxy.md)) |
|---|---|---|---|---|
| Mục đích | Đơn giản hóa cách dùng **nhiều** thành phần | Đổi interface của **một** thành phần cho khớp interface mong đợi | Điều phối giao tiếp **giữa** các thành phần ngang hàng | Kiểm soát truy cập tới **một** đối tượng, cùng interface |
| Interface mới? | Có, mức cao hơn | Có, theo interface client đã định nghĩa | Có | **Không**, giữ nguyên interface |
| Hướng phụ thuộc | Facade → subsystem; subsystem không biết Facade | Adapter → adaptee | Hai chiều: colleague ↔ mediator | Proxy → real subject |
| Ví dụ bookstore | `CheckoutFacade` gói kho + tiền + ship + mail | `VnPayAdapter : IPaymentGateway` bọc SDK VNPay | Các bước checkout báo sự kiện cho một điều phối viên thay vì gọi nhau | `LazyBookCover` chỉ tải ảnh khi cần |

Câu thần chú: **Adapter làm cho thứ không vừa thành vừa; Facade làm cho thứ phức tạp thành đơn giản.** Một Facade thường *dùng* nhiều Adapter bên dưới (`CheckoutFacade` gọi `IPaymentGateway`, phía sau là `VnPayAdapter`).

Facade và Mediator dễ nhầm nhất vì cả hai đều "đứng giữa". Khác biệt: trong Facade, subsystem **không biết** Facade, giao tiếp một chiều. Trong Mediator, các colleague **gửi thông điệp cho** mediator và nhận lại, mediator là kênh liên lạc hai chiều giữa chúng.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Vì sao sai | Cách đúng |
|---|---|---|
| **God Facade**: `OrderFacade` có 30 method, 12 dependency | Vi phạm SRP, mọi thay đổi đụng một file, test dựng 12 mock | Tách theo use case: `CheckoutFacade`, `ReturnFacade`, `OrderQueryService` |
| Nhét logic nghiệp vụ vào Facade (tính giá, tính thuế) | Facade thành nơi chứa mọi thứ; quy tắc không tái dùng được | Facade **điều phối**, quy tắc nằm ở domain/service chuyên trách (`PriceCalculator`) |
| Facade "pass-through" 1:1 | Thêm lớp gián tiếp không giá trị | Xóa; cho client gọi thẳng |
| Subsystem gọi ngược Facade | Vòng phụ thuộc, khó hiểu luồng | Phụ thuộc một chiều; cần báo ngược thì dùng event/Observer ([bài 19](19-observer.md)) |
| `@Transactional` / transaction DB bao cả lời gọi HTTP ra ngoài | Giữ connection lâu; rollback không hoàn tác được tiền | Transaction chỉ bao phần DB; bước ngoài dùng bù trừ / saga |
| Dùng `ct` (đã cancel) cho bước bù trừ | Bước hoàn tác bị hủy theo | `CancellationToken.None` hoặc token riêng có timeout cho compensation |
| Bắt mọi exception rồi nuốt | Lỗi thanh toán bị giấu, khách mất tiền mà không có đơn | Chỉ "nuốt" bước không thiết yếu (email); bước thiết yếu bù trừ rồi ném lại |
| Cấm hoàn toàn truy cập subsystem | Trường hợp đặc biệt phải sửa Facade, Facade phình | Facade là lối tắt, không phải cổng bắt buộc (trừ khi cố ý làm module boundary) |

**Best practices:**
- Đặt tên Facade theo **use case** (`Checkout`, `ImportBooks`), không theo kỹ thuật (`OrderManager`, `ServiceHelper`).
- Method Facade nhận/trả **DTO/record của use case**, không lộ kiểu nội bộ của subsystem (`GhnShipmentResponse`).
- Viết unit test cho các nhánh bù trừ, đây là phần dễ hỏng nhất và khó phát hiện nhất trên production.
- Trong modular monolith: C# dùng `internal` cho class trong module + `InternalsVisibleTo` cho project test; Java dùng package-private hoặc JPMS `exports` chỉ package chứa Facade.

---

## 💼 Câu hỏi phỏng vấn

**1. Facade pattern là gì? Cho ví dụ trong dự án bạn từng làm.**
<details><summary>Đáp án</summary>

Facade cung cấp một interface mức cao, thống nhất cho một tập thành phần của subsystem để client dùng dễ hơn. Ví dụ: `CheckoutFacade.PlaceOrder` gói bốn bước giữ kho, thanh toán, tạo vận đơn, gửi email; controller web, API mobile và trang admin đều gọi một method này. Lợi ích chính: logic thứ tự và bù trừ nằm một chỗ, client giảm phụ thuộc, test quy trình không cần HTTP.
</details>

**2. Facade khác Adapter thế nào?**
<details><summary>Đáp án</summary>

Adapter **chuyển đổi interface** của một đối tượng có sẵn sang interface client mong đợi (bọc SDK VNPay thành `IPaymentGateway`); số lượng đối tượng thường là một và mục tiêu là "cắm vừa". Facade **đơn giản hóa** việc dùng nhiều đối tượng bằng cách định nghĩa interface mới mức cao; mục tiêu là "dùng dễ". Facade thường dùng Adapter bên dưới.
</details>

**3. Facade khác Mediator thế nào?**
<details><summary>Đáp án</summary>

Facade: giao tiếp một chiều, client → Facade → subsystem; subsystem không biết Facade và không giao tiếp với nhau qua nó. Mediator: các colleague ngang hàng gửi thông điệp qua mediator, mediator điều phối và có thể gọi ngược lại colleague; mục tiêu là cắt liên kết chéo giữa các colleague. Nói gọn: Facade đơn giản hóa **cách dùng**, Mediator đơn giản hóa **cách các thành phần nói chuyện với nhau**.
</details>

**4. Làm sao tránh Facade trở thành God object?**
<details><summary>Đáp án</summary>

Tách Facade theo use case thay vì theo thực thể (`CheckoutFacade`, `ReturnFacade` thay vì `OrderFacade`). Giữ Facade chỉ điều phối; quy tắc nghiệp vụ nằm ở domain service. Theo dõi số dependency (quá 5–6 là cảnh báo) và số method. Phần đọc dữ liệu (query) có thể tách riêng khỏi phần ghi (command), tinh thần CQRS.
</details>

**5. Trong Facade checkout, nếu bước tạo vận đơn thất bại sau khi đã trừ tiền thì xử lý thế nào?**
<details><summary>Đáp án</summary>

Tùy quy tắc nghiệp vụ. Thường không hoàn tiền vì tạo vận đơn có thể làm lại: đánh dấu đơn "chờ tạo vận đơn" và để job nền retry. Với bước thiết yếu (lưu đơn), thất bại thì bù trừ ngược: refund rồi release kho, sau đó ném lỗi. Bù trừ trong `try/catch` không chịu được crash giữa chừng; hệ thống thật cần outbox/saga lưu trạng thái từng bước. Bước bù trừ không nên dùng `CancellationToken` của request đã bị hủy.
</details>

**6. Có nên đặt `@Transactional` lên method của Facade không?**
<details><summary>Đáp án</summary>

Chỉ khi Facade **chỉ** làm việc với database. Nếu nó gọi HTTP ra ngoài (thanh toán, vận chuyển), transaction sẽ giữ connection DB trong suốt thời gian chờ mạng, dễ cạn connection pool; và rollback DB không hoàn tác được tác dụng phụ bên ngoài (tiền đã trừ, vận đơn đã tạo). Nên để transaction bao hẹp quanh thao tác DB và xử lý phần ngoài bằng bù trừ hoặc outbox.
</details>

**7. Kể vài Facade trong JDK/Spring hoặc .NET.**
<details><summary>Đáp án</summary>

Java/Spring: SLF4J (tên có chữ Facade), `JdbcTemplate` (che JDBC), `SpringApplication.run`, `RestClient`. .NET: `WebApplication.CreateBuilder` (che configuration, logging, DI, Kestrel), `File.ReadAllText` (che `FileStream` + `StreamReader`), `HttpClient.GetFromJsonAsync<T>`, `ILogger`/`LoggerFactory` trước các logging provider.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Viết `BookImportFacade.ImportAsync(Stream csv)` gói ba thành phần: `CsvBookParser`, `BookValidator`, `IBookRepository`. Trả về số dòng thành công và danh sách lỗi theo dòng.
2. Cho đoạn code controller gọi `CoverStorage.Upload`, `ImageResizer.CreateThumbnail`, `BookRepository.UpdateCoverUrl`. Viết `BookCoverFacade` và chuyển controller sang dùng nó.

**Trung bình**
3. Thêm bước "cộng điểm thành viên" (`ILoyaltyService.AddPoints`) vào `CheckoutFacade`. Quyết định: bước này lỗi thì có hoàn tác thanh toán không? Viết unit test (xUnit hoặc JUnit 5) cho ba kịch bản: thanh toán lỗi, lưu đơn lỗi, gửi email lỗi; kiểm tra đúng bước bù trừ được gọi.
4. `OrderFacade` hiện có 14 method (đặt hàng, hủy, đổi trả, tra cứu, xuất hóa đơn...). Đề xuất cách tách thành các Facade/service nhỏ theo use case, vẽ sơ đồ phụ thuộc trước và sau.

**Nâng cao**
5. Biến module "Order" thành module có ranh giới: chỉ `CheckoutFacade` và các DTO là `public`, mọi thứ khác `internal` (C#) hoặc package-private (Java). Viết một test kiến trúc (ArchUnit cho Java hoặc NetArchTest cho C#) đảm bảo module khác không tham chiếu class nội bộ.
6. Thay bù trừ `try/catch` bằng saga đơn giản: mỗi bước ghi trạng thái vào bảng `checkout_steps`; một `BackgroundService` / `@Scheduled` job quét đơn kẹt quá 5 phút và chạy bù trừ. Mô phỏng crash giữa bước 2 và 3 để kiểm tra.

---

## 🔗 Tài liệu tham khảo

- Gamma, Helm, Johnson, Vlissides: *Design Patterns: Elements of Reusable Object-Oriented Software* (1994), chương Facade
- [Refactoring.Guru: Facade](https://refactoring.guru/design-patterns/facade)
- [SLF4J User Manual](https://www.slf4j.org/manual.html)
- [Spring Framework: JdbcTemplate](https://docs.spring.io/spring-framework/reference/data-access/jdbc/core.html)
- [Microsoft Learn: Compensating Transaction pattern](https://learn.microsoft.com/azure/architecture/patterns/compensating-transaction)
- [Microsoft Learn: Saga pattern](https://learn.microsoft.com/azure/architecture/reference-architectures/saga/saga)
- Liên quan trong repo: [bài 6: Adapter](06-adapter.md) · [bài 17: Mediator](17-mediator.md) · [C# bài 3b: SOLID](../07-csharp-core/03b-solid.md) · [ASP.NET Core bài 2: DI](../08-aspnet-core/02-dependency-injection.md) · [Spring Core](../02-spring-boot/01-spring-core.md)
