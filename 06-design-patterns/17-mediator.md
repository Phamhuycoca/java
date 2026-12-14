# Bài 17: Mediator 🔵

> Chuyên đề: Design Pattern · [← Bài trước](16-iterator.md) · [Roadmap](ROADMAP.md) · [Bài sau →](18-memento.md)

> **Bối cảnh:** Khi thanh toán thành công, `PaymentService` gọi `InventoryService` để chốt hàng đã giữ. Khi thanh toán thất bại, nó gọi `InventoryService` để nhả hàng, rồi gọi `OrderService` để hủy đơn. Nhưng `OrderService` cũng gọi `PaymentService` để hoàn tiền khi khách hủy, và `InventoryService` gọi `OrderService` khi kiểm kho phát hiện thiếu hàng. Một ngày, Spring Boot từ chối khởi động với lỗi **"The dependencies of some of the beans in the application context form a cycle"**, còn bên .NET thì DI báo *"A circular dependency was detected"*. Các service đang **gọi chéo nhau** thành một mạng rối. Mediator gom việc điều phối về **một chỗ**: các service chỉ nói chuyện với người điều phối, không nói chuyện với nhau.

## 🎯 Mục tiêu

- Phát biểu được ý định của Mediator: giảm phụ thuộc nhiều–nhiều giữa các object bằng một object trung gian.
- Nhận ra mùi code: service gọi chéo, phụ thuộc vòng tròn, logic quy trình bị rải ở nhiều service.
- Cài một mediator điều phối quy trình sau thanh toán.
- Phân biệt Mediator kiểu GoF (điều phối colleague) với "mediator" kiểu MediatR (gửi request tới handler).
- Biết khi nào Mediator biến thành "God object", và khi nào dùng event (Observer) thay thế.

## 🧰 Chuẩn bị

- DI, lifetime: [ASP.NET Core bài 2](../08-aspnet-core/02-dependency-injection.md), [Spring Core](../02-spring-boot/01-spring-core.md).
- Đã học [Facade](10-facade.md), [Command](14-command.md); nên đọc trước [Observer](19-observer.md) để so sánh (hoặc quay lại sau).

---

## 📚 Lý thuyết

### Vấn đề & ý tưởng

GoF: *"Định nghĩa một object đóng gói cách một tập object tương tác với nhau. Mediator thúc đẩy loose coupling bằng cách giữ các object không tham chiếu trực tiếp tới nhau, và cho phép thay đổi cách chúng tương tác một cách độc lập."*

```
 Không có Mediator: n service → tới n×(n-1) đường gọi       Có Mediator: n đường

   Order ◄────────► Payment                                   Order     Payment
     ▲  ╲          ╱  ▲                                          ╲       ╱
     │    ╲      ╱    │                                           ▼     ▼
     │      ╲  ╱      │                                        ┌──────────────┐
     │      ╱  ╲      │                                        │ OrderWorkflow │
     ▼    ╱      ╲    ▼                                        │  (Mediator)   │
 Inventory ◄────► Shipping                                     └──────────────┘
                                                                  ▲       ▲
                                                                 ╱         ╲
                                                         Inventory       Shipping
```

Mỗi service (GoF gọi là **colleague**) chỉ biết mediator. Khi có chuyện xảy ra, nó **báo cho mediator**; mediator quyết định ai cần làm gì tiếp theo. Quy trình nghiệp vụ ("thanh toán xong thì chốt kho, tạo vận đơn, gửi mail") nằm **gọn ở một chỗ**, đọc là hiểu.

### Cấu trúc

```mermaid
classDiagram
    class IOrderWorkflow {
        <<interface>>
        +PaymentSucceeded(orderId)
        +PaymentFailed(orderId, reason)
        +StockShortage(orderId)
    }
    class OrderWorkflow
    class PaymentService
    class InventoryService
    class ShippingService
    class OrderService
    IOrderWorkflow <|.. OrderWorkflow
    PaymentService --> IOrderWorkflow : báo sự việc
    InventoryService --> IOrderWorkflow : báo sự việc
    OrderWorkflow --> InventoryService : điều phối
    OrderWorkflow --> ShippingService : điều phối
    OrderWorkflow --> OrderService : điều phối
```

| Thành phần | Vai trò |
|---|---|
| Mediator | Interface để colleague báo sự việc |
| Concrete Mediator | Biết mọi colleague, chứa logic phối hợp |
| Colleague | Làm việc của mình; khi cần phối hợp thì báo mediator, **không** gọi colleague khác |

### Ví dụ tối giản

**C#**

```csharp
public interface IOrderWorkflow
{
    void PaymentSucceeded(int orderId);
    void PaymentFailed(int orderId, string reason);
}

// Colleagues: mỗi service chỉ làm việc của mình
public sealed class InventoryService
{
    public void Commit(int orderId)  => Console.WriteLine($"[Kho] Chốt hàng đơn {orderId}");
    public void Release(int orderId) => Console.WriteLine($"[Kho] Nhả hàng đơn {orderId}");
}

public sealed class ShippingService
{
    public void CreateShipment(int orderId) => Console.WriteLine($"[Ship] Tạo vận đơn {orderId}");
}

public sealed class OrderService
{
    public void MarkPaid(int orderId)                  => Console.WriteLine($"[Đơn] {orderId} → PAID");
    public void Cancel(int orderId, string reason)     => Console.WriteLine($"[Đơn] {orderId} → CANCELLED ({reason})");
}

public sealed class PaymentService(IOrderWorkflow workflow)      // chỉ biết mediator
{
    public void HandleGatewayCallback(int orderId, bool success, string? error)
    {
        if (success) workflow.PaymentSucceeded(orderId);
        else workflow.PaymentFailed(orderId, error ?? "unknown");
    }
}

// Mediator: quy trình nằm ở đây, một chỗ duy nhất
public sealed class OrderWorkflow(OrderService orders, InventoryService inventory, ShippingService shipping)
    : IOrderWorkflow
{
    public void PaymentSucceeded(int orderId)
    {
        orders.MarkPaid(orderId);
        inventory.Commit(orderId);
        shipping.CreateShipment(orderId);
    }

    public void PaymentFailed(int orderId, string reason)
    {
        inventory.Release(orderId);
        orders.Cancel(orderId, $"Thanh toán lỗi: {reason}");
    }
}

// Dựng
var workflow = new OrderWorkflow(new OrderService(), new InventoryService(), new ShippingService());
var payment = new PaymentService(workflow);
payment.HandleGatewayCallback(1001, success: true, error: null);
// [Đơn] 1001 → PAID
// [Kho] Chốt hàng đơn 1001
// [Ship] Tạo vận đơn 1001
```

**Java**

```java
public interface OrderWorkflow {
    void paymentSucceeded(long orderId);
    void paymentFailed(long orderId, String reason);
}

public final class InventoryService {
    public void commit(long orderId)  { System.out.println("[Kho] Chốt hàng đơn " + orderId); }
    public void release(long orderId) { System.out.println("[Kho] Nhả hàng đơn " + orderId); }
}

public final class PaymentService {
    private final OrderWorkflow workflow;                 // chỉ biết mediator
    public PaymentService(OrderWorkflow workflow) { this.workflow = workflow; }

    public void handleGatewayCallback(long orderId, boolean success, String error) {
        if (success) workflow.paymentSucceeded(orderId);
        else workflow.paymentFailed(orderId, error == null ? "unknown" : error);
    }
}

public final class DefaultOrderWorkflow implements OrderWorkflow {
    private final OrderService orders;
    private final InventoryService inventory;
    private final ShippingService shipping;

    public DefaultOrderWorkflow(OrderService orders, InventoryService inventory, ShippingService shipping) {
        this.orders = orders; this.inventory = inventory; this.shipping = shipping;
    }

    public void paymentSucceeded(long orderId) {
        orders.markPaid(orderId);
        inventory.commit(orderId);
        shipping.createShipment(orderId);
    }

    public void paymentFailed(long orderId, String reason) {
        inventory.release(orderId);
        orders.cancel(orderId, "Thanh toán lỗi: " + reason);
    }
}
```

Muốn thêm bước "cộng điểm thành viên khi thanh toán xong": sửa **một** method trong `OrderWorkflow`. `PaymentService` không đổi, không biết gì về điểm thành viên.

### Các biến thể

**1. Mediator dạng request/handler (kiểu MediatR).** Trong cộng đồng .NET, "mediator" thường chỉ một **bộ chuyển phát**: controller gửi một request object, mediator tìm đúng handler và gọi nó (kèm pipeline behavior). Đây gần với Command + dispatcher ([bài 14](14-command.md)) hơn là Mediator GoF: nó không điều phối các colleague, mà **tách người gửi khỏi handler**.

```csharp
public interface IRequest<TResponse>;
public interface IRequestHandler<in TRequest, TResponse> where TRequest : IRequest<TResponse>
{
    Task<TResponse> Handle(TRequest request, CancellationToken ct);
}

public sealed class Mediator(IServiceProvider sp)
{
    public Task<TResponse> Send<TRequest, TResponse>(TRequest request, CancellationToken ct)
        where TRequest : IRequest<TResponse> =>
        sp.GetRequiredService<IRequestHandler<TRequest, TResponse>>().Handle(request, ct);
}
```

> 📝 **MediatR** chuyển sang license thương mại từ v13 (2025); v12 trở về trước vẫn là Apache-2.0. Một bộ chuyển phát như trên chỉ vài chục dòng, và có các thư viện thay thế mã nguồn mở. Trước khi thêm thư viện, hãy hỏi: có thật cần không? Gọi thẳng `IOrderService` từ endpoint thường dễ đọc và dễ "Go to definition" hơn.

**2. Mediator dựa trên event.** Colleague **phát sự kiện** (`PaymentSucceeded`) thay vì gọi method của mediator; mediator đăng ký nghe và điều phối. Đây là điểm giao giữa Mediator và [Observer](19-observer.md). Spring `ApplicationEventPublisher` thường được dùng theo cách này.

**3. Mediator hướng giao diện (GoF gốc).** Ví dụ kinh điển của GoF là hộp thoại UI: chọn checkbox thì bật/tắt ô nhập, đổi dropdown thì cập nhật danh sách. Các control không biết nhau, hộp thoại (mediator) điều phối. Trên frontend, store (Redux, Pinia) đóng vai trò tương tự.

---

## 🛒 Áp dụng vào dự án

### Code "trước": mùi code

**Java**

```java
@Service
public class PaymentService {
    private final InventoryService inventory;
    private final OrderService orders;            // PaymentService → OrderService
    // ...
    public void onFailed(long orderId) {
        inventory.release(orderId);
        orders.cancel(orderId);
    }
}

@Service
public class OrderService {
    private final PaymentService payments;        // OrderService → PaymentService  ⟲ vòng tròn
    public void customerCancel(long orderId) {
        payments.refund(orderId);
        // ...
    }
}

@Service
public class InventoryService {
    private final OrderService orders;            // InventoryService → OrderService
    public void onStockShortage(long orderId) { orders.cancel(orderId); }
}
```

```
***************************
APPLICATION FAILED TO START
***************************
The dependencies of some of the beans in the application context form a cycle:
   orderService → paymentService → orderService
```

(Spring Boot 2.6+ cấm phụ thuộc vòng tròn mặc định. Bật lại bằng `spring.main.allow-circular-references=true` chỉ là giấu bệnh.)

**C#**: cấu trúc tương tự, và container .NET ném `InvalidOperationException: A circular dependency was detected for the service of type 'OrderService'` khi resolve.

Mùi code:
- **Phụ thuộc vòng tròn**: dấu hiệu rõ nhất các service đang biết quá nhiều về nhau.
- Quy trình "thanh toán lỗi thì làm gì" bị **rải** trong `PaymentService`, "khách hủy thì làm gì" nằm trong `OrderService`... không chỗ nào cho thấy bức tranh toàn cảnh.
- Thay đổi quy trình phải sửa nhiều service cùng lúc.

### Refactor bằng pattern

Các service trở thành colleague **không phụ thuộc nhau**; quy trình nằm trong `OrderWorkflow`. Thêm transaction và xử lý lỗi ở đúng một chỗ.

**C#**

```csharp
public sealed class OrderWorkflow(
    BookstoreDb db, IOrderService orders, IInventoryService inventory,
    IShippingService shipping, IPaymentGateway payments, ILogger<OrderWorkflow> log) : IOrderWorkflow
{
    public async Task PaymentSucceededAsync(int orderId, CancellationToken ct)
    {
        await using var tx = await db.Database.BeginTransactionAsync(ct);
        await orders.MarkPaidAsync(orderId, ct);
        await inventory.CommitReservationAsync(orderId, ct);
        await db.SaveChangesAsync(ct);
        await tx.CommitAsync(ct);

        // Gọi hệ thống ngoài SAU khi commit; lỗi ở đây không được làm mất trạng thái đã thanh toán
        try { await shipping.CreateShipmentAsync(orderId, ct); }
        catch (Exception ex) { log.LogError(ex, "Tạo vận đơn {OrderId} lỗi, sẽ thử lại bằng job", orderId); }
    }

    public async Task PaymentFailedAsync(int orderId, string reason, CancellationToken ct)
    {
        await inventory.ReleaseAsync(orderId, ct);
        await orders.CancelAsync(orderId, $"Thanh toán lỗi: {reason}", ct);
        await db.SaveChangesAsync(ct);
    }

    public async Task CustomerCancelledAsync(int orderId, CancellationToken ct)
    {
        await orders.CancelAsync(orderId, "Khách hủy", ct);
        await inventory.ReleaseAsync(orderId, ct);
        await payments.RefundAsync(orderId, ct);
        await db.SaveChangesAsync(ct);
    }

    public async Task StockShortageAsync(int orderId, CancellationToken ct)
    {
        await orders.CancelAsync(orderId, "Thiếu hàng", ct);
        await payments.RefundAsync(orderId, ct);
        await db.SaveChangesAsync(ct);
    }
}
```

**Java**

```java
@Service
public class OrderWorkflow {
    private final OrderService orders;
    private final InventoryService inventory;
    private final PaymentGateway payments;
    private final ShipmentScheduler shipments;
    // constructor...

    @Transactional
    public void paymentSucceeded(long orderId) {
        orders.markPaid(orderId);
        inventory.commitReservation(orderId);
        shipments.scheduleAfterCommit(orderId);   // tạo vận đơn sau khi transaction commit
    }

    @Transactional
    public void customerCancelled(long orderId) {
        orders.cancel(orderId, "Khách hủy");
        inventory.release(orderId);
        payments.refund(orderId);
    }

    @Transactional
    public void stockShortage(long orderId) {
        orders.cancel(orderId, "Thiếu hàng");
        payments.refund(orderId);
    }
}
```

Đồ thị phụ thuộc giờ là một **cây**: `OrderWorkflow` phụ thuộc các service; các service không phụ thuộc nhau, cũng không phụ thuộc `OrderWorkflow`. Vòng tròn biến mất. Người gọi workflow là các **điểm vào**: endpoint callback của cổng thanh toán, endpoint khách hủy đơn, job kiểm kho.

> ⚠️ Gọi hoàn tiền / tạo vận đơn (hệ thống **ngoài**) bên trong transaction DB là rủi ro: transaction rollback nhưng tiền đã hoàn. Cách đúng cho production là **outbox**: ghi "cần hoàn tiền đơn X" vào DB cùng transaction, worker xử lý sau. Xem [ASP.NET Core bài 11](../08-aspnet-core/11-background-messaging.md), [Spring bài 10](../02-spring-boot/10-async-messaging.md).

### Phiên bản Spring Boot & ASP.NET Core

**ASP.NET Core:**

```csharp
builder.Services.AddScoped<IOrderService, OrderService>();
builder.Services.AddScoped<IInventoryService, InventoryService>();
builder.Services.AddScoped<IShippingService, ShippingService>();
builder.Services.AddScoped<IOrderWorkflow, OrderWorkflow>();

app.MapPost("/webhooks/payment", async (PaymentCallback cb, IOrderWorkflow workflow, CancellationToken ct) =>
{
    if (cb.Success) await workflow.PaymentSucceededAsync(cb.OrderId, ct);
    else await workflow.PaymentFailedAsync(cb.OrderId, cb.Error ?? "unknown", ct);
    return Results.Ok();
});
```

**Spring Boot, biến thể event:** colleague phát event, workflow lắng nghe và điều phối.

```java
public record PaymentSucceeded(long orderId) {}

@Service
public class PaymentService {
    private final ApplicationEventPublisher events;
    public PaymentService(ApplicationEventPublisher events) { this.events = events; }

    public void handleCallback(long orderId, boolean success) {
        if (success) events.publishEvent(new PaymentSucceeded(orderId));   // không biết ai xử lý
    }
}

@Component
public class OrderWorkflowListener {
    private final OrderWorkflow workflow;
    public OrderWorkflowListener(OrderWorkflow workflow) { this.workflow = workflow; }

    @EventListener
    public void on(PaymentSucceeded e) { workflow.paymentSucceeded(e.orderId()); }
}
```

> ☕ **So với Spring:** Spring có sẵn bus sự kiện trong process (`ApplicationEventPublisher` + `@EventListener`, `@TransactionalEventListener`), nên biến thể "mediator dựa trên event" rất tự nhiên. ASP.NET Core không có bus sự kiện tích hợp; ta tự viết interface mediator như trên, tự dispatch event tới `IEnumerable<IHandler<T>>`, hoặc dùng thư viện. Cũng vì vậy mà MediatR trở nên rất phổ biến trong .NET.

---

## 🔍 Gặp ở đâu trong JDK/Spring & .NET

| Nền tảng | Ví dụ | Ghi chú |
|---|---|---|
| JDK | `java.util.concurrent.Executor` / `ExecutorService` | Người gửi task không biết thread nào chạy nó |
| JDK | `java.util.Timer`, Swing dialog/`ButtonGroup` | Điều phối giữa các component |
| Spring | `DispatcherServlet` | Trung gian giữa request, handler mapping, controller, view resolver |
| Spring | `ApplicationEventPublisher` | Bus sự kiện trong process |
| .NET | MediatR, `IMediator` | "Mediator" dạng request/handler |
| .NET | ASP.NET Core routing / `EndpointMiddleware` | Trung gian giữa request và endpoint |
| Hạ tầng | Message broker (RabbitMQ, Kafka) | Mediator giữa các service ở mức hệ thống |

---

## ⚖️ Khi nào dùng / Khi nào KHÔNG dùng

**Dùng khi:**
- Nhiều service **gọi chéo nhau**, có hoặc sắp có phụ thuộc vòng tròn.
- Có một **quy trình nghiệp vụ** liên quan nhiều thành phần mà hiện bị rải khắp nơi, và bạn muốn nó nằm ở một chỗ đọc được.
- Muốn tái sử dụng từng colleague ở ngữ cảnh khác mà không kéo theo cả mạng phụ thuộc.

**KHÔNG dùng khi:**
- Chỉ có hai object nói chuyện với nhau: gọi trực tiếp.
- Mediator bắt đầu chứa **logic nghiệp vụ của từng colleague** (tính giá, kiểm kho) thay vì chỉ điều phối: nó đang thành **God object**. Đẩy logic về colleague, hoặc tách thành nhiều mediator theo quy trình (`CheckoutWorkflow`, `RefundWorkflow`).
- Các phản ứng **độc lập** với nhau, không cần thứ tự hay kết quả của nhau (gửi mail, cộng điểm, cập nhật thống kê): phát event cho nhiều subscriber (Observer) lỏng lẻo hơn.
- Dùng thư viện mediator (MediatR) chỉ để "controller không gọi service trực tiếp": thêm một tầng gián tiếp mà không giải quyết vấn đề phụ thuộc nào.

---

## 🔄 So sánh với pattern dễ nhầm

| | Mediator | Facade ([bài 10](10-facade.md)) | Observer ([bài 19](19-observer.md)) |
|---|---|---|---|
| Hướng giao tiếp | **Hai chiều**: colleague báo mediator, mediator điều khiển colleague | **Một chiều**: client → facade → hệ thống con | **Một chiều**: subject → observer |
| Các thành phần biết trung gian không | Có (colleague giữ tham chiếu mediator) | Không (hệ thống con không biết facade) | Subject biết danh sách observer (qua interface) |
| Mục đích | Bỏ phụ thuộc chéo giữa các thành phần ngang hàng | Đơn giản hóa cách dùng một hệ thống con | Thông báo thay đổi cho nhiều bên |

- **Command** ([bài 14](14-command.md)): mediator dạng MediatR thực chất là command bus.
- **Chain of Responsibility** ([bài 13](13-chain-of-responsibility.md)): pipeline behavior của MediatR là CoR bọc quanh handler.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Vì sao sai | Cách đúng |
|---|---|---|
| Một `ApplicationMediator` điều phối mọi thứ | God object, thay đổi nào cũng đụng nó | Một mediator cho mỗi quy trình nghiệp vụ |
| Mediator chứa logic chi tiết của colleague | Colleague thành vỏ rỗng, logic dồn vào một chỗ | Mediator chỉ quyết định **ai làm gì, theo thứ tự nào** |
| Colleague vẫn gọi trực tiếp nhau "cho nhanh" | Phụ thuộc chéo quay lại | Review đồ thị phụ thuộc; test kiến trúc (ArchUnit, NetArchTest) |
| `allow-circular-references=true` / `@Lazy` để "sửa" vòng tròn | Giấu vấn đề thiết kế | Tách quy trình ra mediator hoặc dùng event |
| Gọi hệ thống ngoài trong transaction DB | Không nhất quán khi một bên lỗi | Outbox, hoặc gọi sau khi commit kèm cơ chế bù trừ |
| Dùng MediatR khắp nơi, không thể "Go to definition" | Khó lần theo luồng code | Chỉ dùng khi cần pipeline chung; ưu tiên gọi trực tiếp |

---

## 💼 Câu hỏi phỏng vấn

**1. Mediator pattern giải quyết vấn đề gì?**
<details><summary>Đáp án</summary>

Giảm phụ thuộc nhiều–nhiều giữa các object ngang hàng: thay vì gọi chéo nhau (n×(n-1) đường), mỗi object chỉ nói chuyện với một mediator, mediator chứa logic phối hợp. Kết quả: hết phụ thuộc vòng tròn, quy trình nằm một chỗ, các colleague tái sử dụng được.
</details>

**2. Mediator khác Facade thế nào?**
<details><summary>Đáp án</summary>

Facade đơn giản hóa cách client dùng một hệ thống con, giao tiếp một chiều, hệ thống con không biết facade tồn tại. Mediator điều phối giữa các thành phần ngang hàng, giao tiếp hai chiều: colleague báo sự việc cho mediator, mediator ra lệnh cho colleague khác.
</details>

**3. MediatR có phải là Mediator pattern của GoF không?**
<details><summary>Đáp án</summary>

Không hoàn toàn. MediatR là bộ chuyển phát request tới handler (gần Command + dispatcher), kèm pipeline behavior (Chain of Responsibility) và notification (Observer). Nó tách người gửi khỏi handler, nhưng không điều phối tương tác giữa các colleague như Mediator GoF.
</details>

**4. Làm sao xử lý phụ thuộc vòng tròn giữa hai service?**
<details><summary>Đáp án</summary>

Xem đó là dấu hiệu thiết kế: tách phần quy trình liên quan cả hai ra một mediator/workflow phụ thuộc vào cả hai; hoặc đảo một chiều phụ thuộc bằng event (service A phát event, B lắng nghe); hoặc tách phần logic dùng chung ra service thứ ba. Tránh "sửa" bằng `@Lazy`, setter injection hay `allow-circular-references`.
</details>

**5. Khi nào Mediator trở thành anti-pattern?**
<details><summary>Đáp án</summary>

Khi một mediator điều phối mọi thứ trong hệ thống (God object), khi nó chứa logic chi tiết thay vì chỉ điều phối, hoặc khi được thêm vào chỉ như một tầng gián tiếp không giải quyết phụ thuộc nào (gửi mọi lời gọi qua `mediator.Send` thay vì gọi service trực tiếp).
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Chạy ví dụ tối giản, thêm `LoyaltyService.AddPoints` vào quy trình thanh toán thành công mà không sửa `PaymentService`.
2. Tạo cố ý phụ thuộc vòng tròn giữa hai service ở cả Spring Boot và ASP.NET Core, đọc thông báo lỗi, rồi sửa bằng mediator.

**Trung bình**
3. Viết `OrderWorkflow` với ba quy trình (thanh toán thành công, khách hủy, thiếu hàng) và unit test dùng fake cho các colleague, kiểm tra đúng thứ tự các lời gọi.
4. Viết test kiến trúc bằng ArchUnit (Java) / NetArchTest (.NET) khẳng định các class trong package `services` không phụ thuộc lẫn nhau, chỉ `workflows` được phụ thuộc vào `services`.

**Nâng cao**
5. Chuyển bước "tạo vận đơn" và "hoàn tiền" sang outbox: workflow ghi bản ghi outbox trong cùng transaction, worker xử lý và retry. Giải thích vì sao đây vẫn là Mediator.

---

## 🔗 Tài liệu tham khảo

- Gamma, Helm, Johnson, Vlissides: *Design Patterns* (1994), chương Mediator
- [Refactoring.Guru: Mediator](https://refactoring.guru/design-patterns/mediator)
- [Spring Boot 2.6 Release Notes: Circular References Prohibited by Default](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-2.6-Release-Notes)
- [Spring Framework: Application Events](https://docs.spring.io/spring-framework/reference/core/beans/context-introduction.html#context-functionality-events)
- [ArchUnit](https://www.archunit.org/) · [NetArchTest](https://github.com/BenMorris/NetArchTest)
- Liên quan trong repo: [Facade](10-facade.md) · [Command](14-command.md) · [Observer](19-observer.md) · [ASP.NET Core bài 11](../08-aspnet-core/11-background-messaging.md)
