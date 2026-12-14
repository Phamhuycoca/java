# Bài 20: State ⭐

> Chuyên đề: Design Pattern · [← Bài trước](19-observer.md) · [Roadmap](ROADMAP.md) · [Bài sau →](21-strategy.md)

> **Bối cảnh:** Đơn hàng của bookstore đi qua các trạng thái **NEW → PAID → SHIPPING → DELIVERED**, và có thể **CANCELLED** ở vài bước. Class `Order` có các method `Pay()`, `Ship()`, `Deliver()`, `Cancel()`, method nào cũng bắt đầu bằng một `switch (Status)` dài. Rồi bug xuất hiện: đơn **đã giao** vẫn bị hủy (và hoàn tiền), đơn **đã hủy** vẫn được tạo vận đơn, vì có người thêm trạng thái `RETURNED` mà quên cập nhật hai trong bốn `switch`. State giúp mỗi trạng thái **tự biết** nó cho phép làm gì, và gom các quy tắc chuyển trạng thái về một chỗ.

## 🎯 Mục tiêu

- Phát biểu được ý định của State: object **đổi hành vi** khi trạng thái nội bộ thay đổi.
- Refactor vòng đời đơn hàng từ `switch` rải rác sang State pattern và sang **bảng chuyển trạng thái**.
- Lưu trạng thái vào DB đúng cách và chống **chuyển trạng thái đồng thời** (hai request cùng hủy và giao một đơn).
- Biết dùng thư viện state machine: **Stateless** (.NET), Spring State Machine (Java), và biết khi nào `enum` + `switch` là đủ.
- Phân biệt State với Strategy.

## 🧰 Chuẩn bị

- enum, switch expression, pattern matching: [C# bài 4](../07-csharp-core/04-struct-record-enum.md), [C# bài 11](../07-csharp-core/11-nullable-pattern-matching.md); enum Java: [Java OOP](../01-java-core/02-oop.md).
- Optimistic concurrency: [ASP.NET Core bài 7](../08-aspnet-core/07-data-access-advanced.md), [Spring Data JPA](../02-spring-boot/06-spring-data-jpa.md).
- Đã học [Observer](19-observer.md) (phát event khi đổi trạng thái).

---

## 📚 Lý thuyết

### Vấn đề & ý tưởng

GoF: *"Cho phép một object thay đổi hành vi khi trạng thái nội bộ của nó thay đổi. Object sẽ trông như đã đổi class."*

Vòng đời đơn hàng là một **máy trạng thái hữu hạn** (finite state machine):

```mermaid
stateDiagram-v2
    [*] --> New
    New --> Paid : Pay
    New --> Cancelled : Cancel
    Paid --> Shipping : Ship
    Paid --> Cancelled : Cancel (hoàn tiền)
    Shipping --> Delivered : Deliver
    Shipping --> Returned : Return
    Delivered --> [*]
    Cancelled --> [*]
    Returned --> [*]
```

Câu hỏi "được phép làm X không, và làm X thì sang trạng thái nào?" có câu trả lời **phụ thuộc trạng thái hiện tại**. Có hai cách tổ chức code:

| | Theo **thao tác** (code "trước") | Theo **trạng thái** (State pattern) |
|---|---|---|
| Đơn vị code | Mỗi method (`Pay`, `Cancel`...) chứa `switch` qua mọi trạng thái | Mỗi trạng thái là một class chứa mọi thao tác |
| Thêm trạng thái | Sửa **mọi** method | Thêm **một** class |
| Thêm thao tác | Thêm một method | Sửa mọi class trạng thái |
| Đọc "đơn PAID làm được gì" | Phải đọc mọi method | Đọc một class |

### Cấu trúc

```mermaid
classDiagram
    class Order {
        <<context>>
        -state: IOrderState
        +Pay()
        +Ship()
        +Deliver()
        +Cancel()
        ~TransitionTo(IOrderState)
    }
    class IOrderState {
        <<interface>>
        +Pay(Order)
        +Ship(Order)
        +Deliver(Order)
        +Cancel(Order)
    }
    class NewState
    class PaidState
    class ShippingState
    class FinalState
    Order o--> IOrderState
    IOrderState <|.. NewState
    IOrderState <|.. PaidState
    IOrderState <|.. ShippingState
    IOrderState <|.. FinalState
```

| Thành phần | Vai trò |
|---|---|
| Context | Object nghiệp vụ (`Order`); giữ trạng thái hiện tại, **ủy quyền** thao tác cho nó |
| State | Interface khai báo mọi thao tác phụ thuộc trạng thái |
| Concrete State | Hành vi ứng với một trạng thái; tự quyết định chuyển sang trạng thái nào |

### Ví dụ tối giản

**C#**

```csharp
public enum OrderStatus { New, Paid, Shipping, Delivered, Cancelled }

public sealed class Order
{
    private IOrderState _state = States.New;
    public int Id { get; }
    public OrderStatus Status => _state.Status;
    public List<string> History { get; } = [];

    public Order(int id) => Id = id;

    public void Pay()     => _state.Pay(this);
    public void Ship()    => _state.Ship(this);
    public void Deliver() => _state.Deliver(this);
    public void Cancel()  => _state.Cancel(this);

    internal void TransitionTo(IOrderState next)
    {
        History.Add($"{_state.Status} → {next.Status}");
        _state = next;
    }
}

public interface IOrderState
{
    OrderStatus Status { get; }
    void Pay(Order o)     => throw Invalid("thanh toán");
    void Ship(Order o)    => throw Invalid("giao cho vận chuyển");
    void Deliver(Order o) => throw Invalid("xác nhận đã giao");
    void Cancel(Order o)  => throw Invalid("hủy");

    // Mặc định: thao tác không hợp lệ ở trạng thái này
    private InvalidOperationException Invalid(string action) =>
        new($"Không thể {action} đơn ở trạng thái {Status}");
}

// State không giữ dữ liệu riêng → dùng chung một instance (Flyweight)
public static class States
{
    public static readonly IOrderState New = new NewState();
    public static readonly IOrderState Paid = new PaidState();
    public static readonly IOrderState Shipping = new ShippingState();
    public static readonly IOrderState Delivered = new FinalState(OrderStatus.Delivered);
    public static readonly IOrderState Cancelled = new FinalState(OrderStatus.Cancelled);
}

file sealed class NewState : IOrderState
{
    public OrderStatus Status => OrderStatus.New;
    public void Pay(Order o)    => o.TransitionTo(States.Paid);
    public void Cancel(Order o) => o.TransitionTo(States.Cancelled);
}

file sealed class PaidState : IOrderState
{
    public OrderStatus Status => OrderStatus.Paid;
    public void Ship(Order o)   => o.TransitionTo(States.Shipping);
    public void Cancel(Order o) => o.TransitionTo(States.Cancelled);   // thực tế: kèm hoàn tiền
}

file sealed class ShippingState : IOrderState
{
    public OrderStatus Status => OrderStatus.Shipping;
    public void Deliver(Order o) => o.TransitionTo(States.Delivered);
    // Cancel: dùng mặc định → ném lỗi. Đang giao thì không hủy được.
}

file sealed class FinalState(OrderStatus status) : IOrderState
{
    public OrderStatus Status => status;    // mọi thao tác đều không hợp lệ
}

// Dùng
var order = new Order(1001);
order.Pay();
order.Ship();
try { order.Cancel(); } catch (InvalidOperationException ex) { Console.WriteLine(ex.Message); }
// Không thể hủy đơn ở trạng thái Shipping
order.Deliver();
Console.WriteLine(string.Join(", ", order.History));
// New → Paid, Paid → Shipping, Shipping → Delivered
```

(Ví dụ dùng **default interface method** của C# 8+ để mọi thao tác mặc định là "không hợp lệ", và từ khóa `file` (C# 11) để class trạng thái chỉ thấy được trong file này.)

**Java**: enum với method trừu tượng/override theo từng hằng là cách cài State rất gọn.

```java
public enum OrderState {
    NEW {
        @Override OrderState pay()    { return PAID; }
        @Override OrderState cancel() { return CANCELLED; }
    },
    PAID {
        @Override OrderState ship()   { return SHIPPING; }
        @Override OrderState cancel() { return CANCELLED; }
    },
    SHIPPING {
        @Override OrderState deliver() { return DELIVERED; }
    },
    DELIVERED, CANCELLED;

    // Mặc định: không hợp lệ
    OrderState pay()     { throw invalid("thanh toán"); }
    OrderState ship()    { throw invalid("giao cho vận chuyển"); }
    OrderState deliver() { throw invalid("xác nhận đã giao"); }
    OrderState cancel()  { throw invalid("hủy"); }

    private IllegalStateException invalid(String action) {
        return new IllegalStateException("Không thể " + action + " đơn ở trạng thái " + this);
    }
}

public final class Order {
    private final long id;
    private OrderState state = OrderState.NEW;
    private final List<String> history = new ArrayList<>();

    public Order(long id) { this.id = id; }

    public void pay()     { transition(state.pay()); }
    public void ship()    { transition(state.ship()); }
    public void deliver() { transition(state.deliver()); }
    public void cancel()  { transition(state.cancel()); }

    private void transition(OrderState next) {
        history.add(state + " → " + next);
        state = next;
    }

    public OrderState state() { return state; }
}
```

> ☕ **So với Java:** enum Java là class thật: mỗi hằng có thể override method, nên State pattern với trạng thái **không giữ dữ liệu** chỉ là một enum. Enum C# chỉ là số nguyên, không có method riêng cho từng giá trị; phải dùng class + instance `static readonly` (như trên), hoặc giữ enum và đặt logic vào `switch` expression / bảng chuyển trạng thái.

### Các biến thể

**1. Bảng chuyển trạng thái (transition table).** Khi các trạng thái chủ yếu chỉ khác nhau ở "được chuyển đi đâu", một bảng dữ liệu rõ ràng hơn cả cây class:

**C#**

```csharp
public enum OrderTrigger { Pay, Ship, Deliver, Cancel, Return }

public static class OrderTransitions
{
    private static readonly FrozenDictionary<(OrderStatus, OrderTrigger), OrderStatus> Table =
        new Dictionary<(OrderStatus, OrderTrigger), OrderStatus>
        {
            [(OrderStatus.New, OrderTrigger.Pay)]          = OrderStatus.Paid,
            [(OrderStatus.New, OrderTrigger.Cancel)]       = OrderStatus.Cancelled,
            [(OrderStatus.Paid, OrderTrigger.Ship)]        = OrderStatus.Shipping,
            [(OrderStatus.Paid, OrderTrigger.Cancel)]      = OrderStatus.Cancelled,
            [(OrderStatus.Shipping, OrderTrigger.Deliver)] = OrderStatus.Delivered,
        }.ToFrozenDictionary();

    public static OrderStatus Next(OrderStatus from, OrderTrigger trigger) =>
        Table.TryGetValue((from, trigger), out var to)
            ? to
            : throw new InvalidOperationException($"Không thể {trigger} khi đơn đang {from}");

    public static IEnumerable<OrderTrigger> Allowed(OrderStatus from) =>
        Table.Keys.Where(k => k.Item1 == from).Select(k => k.Item2);   // để UI hiện đúng các nút
}
```

**Java**

```java
public enum Trigger { PAY, SHIP, DELIVER, CANCEL }

public final class OrderTransitions {
    private static final Map<OrderStatus, Map<Trigger, OrderStatus>> TABLE = Map.of(
            OrderStatus.NEW,      Map.of(Trigger.PAY, OrderStatus.PAID, Trigger.CANCEL, OrderStatus.CANCELLED),
            OrderStatus.PAID,     Map.of(Trigger.SHIP, OrderStatus.SHIPPING, Trigger.CANCEL, OrderStatus.CANCELLED),
            OrderStatus.SHIPPING, Map.of(Trigger.DELIVER, OrderStatus.DELIVERED));

    public static OrderStatus next(OrderStatus from, Trigger trigger) {
        var to = TABLE.getOrDefault(from, Map.of()).get(trigger);
        if (to == null) throw new IllegalStateException("Không thể " + trigger + " khi đơn đang " + from);
        return to;
    }

    public static Set<Trigger> allowed(OrderStatus from) { return TABLE.getOrDefault(from, Map.of()).keySet(); }
}
```

Ưu điểm lớn: bảng **là tài liệu**. Có thể sinh sơ đồ từ bảng, viết test duyệt bảng, và API trả về `Allowed(...)` cho frontend biết nút nào được bật.

**2. `switch` expression trên `(trạng thái, thao tác)`.** Với 4–5 trạng thái, một `switch` **duy nhất** (không phải rải ở mọi method) cũng là một bảng chuyển trạng thái dễ đọc:

```csharp
public static OrderStatus Next(OrderStatus s, OrderTrigger t) => (s, t) switch
{
    (OrderStatus.New, OrderTrigger.Pay)          => OrderStatus.Paid,
    (OrderStatus.New or OrderStatus.Paid, OrderTrigger.Cancel) => OrderStatus.Cancelled,
    (OrderStatus.Paid, OrderTrigger.Ship)        => OrderStatus.Shipping,
    (OrderStatus.Shipping, OrderTrigger.Deliver) => OrderStatus.Delivered,
    _ => throw new InvalidOperationException($"Không thể {t} khi đơn đang {s}")
};
```

**3. State có dữ liệu riêng.** Đôi khi mỗi trạng thái mang dữ liệu khác nhau: `Shipping` có mã vận đơn, `Cancelled` có lý do hủy. Mô hình hóa bằng `sealed` hierarchy / record để **không thể** có đơn `Shipping` thiếu mã vận đơn:

```java
public sealed interface OrderPhase {
    record New() implements OrderPhase {}
    record Paid(String paymentRef) implements OrderPhase {}
    record Shipping(String paymentRef, String trackingCode) implements OrderPhase {}
    record Cancelled(String reason, Instant at) implements OrderPhase {}
}
```

---

## 🛒 Áp dụng vào dự án

### Code "trước": mùi code

**C#**

```csharp
public class Order
{
    public OrderStatus Status { get; set; }       // ai cũng gán được: order.Status = Delivered

    public void Cancel()
    {
        switch (Status)
        {
            case OrderStatus.New: Status = OrderStatus.Cancelled; break;
            case OrderStatus.Paid: Status = OrderStatus.Cancelled; /* hoàn tiền */ break;
            case OrderStatus.Shipping: throw new InvalidOperationException("Đang giao");
            // 🐛 thiếu Delivered, Cancelled, Returned → rơi xuống không làm gì, hoặc...
        }
    }

    public void Ship()
    {
        if (Status == OrderStatus.Paid || Status == OrderStatus.New)   // 🐛 New cũng được ship?
            Status = OrderStatus.Shipping;
    }
    // Pay(), Deliver(), Return()... mỗi cái một bộ if/switch riêng
}

// Và ở controller:
order.Status = OrderStatus.Delivered;   // bỏ qua mọi quy tắc
```

**Java**: tương tự với `setStatus(...)` public và `if/else` trong từng method.

Mùi code:
- Quy tắc chuyển trạng thái **rải ở nhiều method**, không có nơi nào cho thấy toàn bộ vòng đời.
- Thêm trạng thái = sửa mọi method; quên một chỗ là bug.
- **Setter public** cho phép bỏ qua mọi quy tắc.
- Thao tác không hợp lệ bị **lặng lẽ bỏ qua** thay vì báo lỗi.

### Refactor bằng pattern

Trong backend, trạng thái phải **lưu được vào DB**. Cách thực dụng: entity giữ `Status` dạng enum (cột trong bảng), setter `private`; mọi thay đổi đi qua method nghiệp vụ dùng **bảng chuyển trạng thái**; mỗi lần chuyển phát một domain event.

**C# (EF Core)**

```csharp
public class Order
{
    public int Id { get; private set; }
    public OrderStatus Status { get; private set; } = OrderStatus.New;   // không gán từ ngoài
    public string? TrackingCode { get; private set; }
    public string? CancelReason { get; private set; }
    public uint Version { get; private set; }                            // concurrency token (xmin của PostgreSQL)

    private readonly List<object> _events = [];
    public IReadOnlyList<object> DomainEvents => _events;

    public IEnumerable<OrderTrigger> AllowedActions => OrderTransitions.Allowed(Status);

    public void Pay(string paymentRef) => Fire(OrderTrigger.Pay, () => _events.Add(new OrderPaid(Id, paymentRef)));

    public void Ship(string trackingCode)
    {
        ArgumentException.ThrowIfNullOrWhiteSpace(trackingCode);
        Fire(OrderTrigger.Ship, () => TrackingCode = trackingCode);
    }

    public void Cancel(string reason) => Fire(OrderTrigger.Cancel, () =>
    {
        var wasPaid = Status == OrderStatus.Paid;     // đọc trước khi đổi
        CancelReason = reason;
        _events.Add(new OrderCancelled(Id, reason, RefundNeeded: wasPaid));
    });

    private void Fire(OrderTrigger trigger, Action onTransition)
    {
        var next = OrderTransitions.Next(Status, trigger);   // ném lỗi nếu không hợp lệ
        onTransition();
        Status = next;
    }
}

public sealed record OrderPaid(int OrderId, string PaymentRef);
public sealed record OrderCancelled(int OrderId, string Reason, bool RefundNeeded);

// Lưu enum dạng chuỗi cho dễ đọc trong DB; dùng xmin làm concurrency token
modelBuilder.Entity<Order>(e =>
{
    e.Property(o => o.Status).HasConversion<string>().HasMaxLength(20);
    e.Property(o => o.Version).IsRowVersion();     // Npgsql: ánh xạ uint IsRowVersion sang cột hệ thống xmin
});
```

**Java (JPA)**

```java
@Entity
@Table(name = "orders")
public class Order {
    @Id @GeneratedValue private Long id;

    @Enumerated(EnumType.STRING)                       // lưu "PAID", không lưu số thứ tự
    private OrderStatus status = OrderStatus.NEW;

    private String trackingCode;
    private String cancelReason;

    @Version private long version;                     // optimistic locking

    @Transient private final List<Object> events = new ArrayList<>();

    protected Order() {}                               // cho JPA

    public void pay(String paymentRef) {
        fire(Trigger.PAY);
        events.add(new OrderPaid(id, paymentRef));
    }

    public void ship(String trackingCode) {
        if (trackingCode == null || trackingCode.isBlank()) throw new IllegalArgumentException("trackingCode");
        fire(Trigger.SHIP);
        this.trackingCode = trackingCode;
    }

    public void cancel(String reason) {
        boolean wasPaid = status == OrderStatus.PAID;
        fire(Trigger.CANCEL);
        this.cancelReason = reason;
        events.add(new OrderCancelled(id, reason, wasPaid));
    }

    public Set<Trigger> allowedActions() { return OrderTransitions.allowed(status); }

    private void fire(Trigger trigger) { this.status = OrderTransitions.next(status, trigger); }

    public OrderStatus status() { return status; }
    public List<Object> pullEvents() { var copy = List.copyOf(events); events.clear(); return copy; }
}
```

> ⚠️ Lưu enum Java bằng `EnumType.ORDINAL` (mặc định!) là bẫy kinh điển: chèn thêm hằng `RETURNED` vào giữa danh sách làm mọi dữ liệu cũ bị hiểu sai. Luôn dùng `EnumType.STRING`. Bên EF Core, enum mặc định lưu dạng **số**; `HasConversion<string>()` cho dữ liệu dễ đọc và an toàn khi sắp xếp lại enum.

### Chuyển trạng thái đồng thời

Khách bấm "Hủy" đúng lúc webhook của nhà vận chuyển báo "đã lấy hàng". Hai request cùng đọc đơn ở `Paid`, cùng thấy chuyển trạng thái hợp lệ, cùng ghi. Kết quả: đơn bị hủy, tiền được hoàn, nhưng hàng vẫn đang đi giao.

Hai cách chặn:

1. **Optimistic concurrency** (đã cấu hình ở trên): request thứ hai lưu thì version không khớp → `DbUpdateConcurrencyException` / `OptimisticLockException` → đọc lại và thử lại (lúc này đơn đã `Shipping`, hủy không hợp lệ → báo lỗi đúng).
2. **UPDATE có điều kiện** cho thao tác đơn giản: điều kiện trạng thái nằm ngay trong câu SQL, DB đảm bảo chỉ một request thắng.

```csharp
var affected = await db.Orders
    .Where(o => o.Id == id && o.Status == OrderStatus.Paid)
    .ExecuteUpdateAsync(s => s.SetProperty(o => o.Status, OrderStatus.Shipping), ct);
if (affected == 0) return Results.Conflict("Đơn không còn ở trạng thái Paid");
```

```java
@Modifying
@Query("update Order o set o.status = 'SHIPPING' where o.id = :id and o.status = 'PAID'")
int markShipping(@Param("id") long id);
```

### Phiên bản Spring Boot & ASP.NET Core

**ASP.NET Core:**

```csharp
app.MapPost("/orders/{id:int}/cancel", async (int id, CancelRequest req, BookstoreDb db, IEventDispatcher events, CancellationToken ct) =>
{
    var order = await db.Orders.FindAsync([id], ct);
    if (order is null) return Results.NotFound();

    try { order.Cancel(req.Reason); }
    catch (InvalidOperationException ex) { return Results.Conflict(new { error = ex.Message, allowed = order.AllowedActions }); }

    try { await db.SaveChangesAsync(ct); }
    catch (DbUpdateConcurrencyException) { return Results.Conflict(new { error = "Đơn vừa được cập nhật, vui lòng tải lại" }); }

    await events.DispatchAsync(order.DomainEvents, ct);     // hoàn tiền, gửi mail... (Observer)
    return Results.NoContent();
});

app.MapGet("/orders/{id:int}", async (int id, BookstoreDb db) =>
    await db.Orders.FindAsync(id) is { } o
        ? Results.Ok(new { o.Id, Status = o.Status.ToString(), Actions = o.AllowedActions.Select(a => a.ToString()) })
        : Results.NotFound());
```

Trả `Actions` trong API giúp frontend **không phải tự lặp lại** quy tắc trạng thái: nút "Hủy" chỉ hiện khi `Cancel` có trong danh sách.

**Spring Boot:**

```java
@PostMapping("/orders/{id}/cancel")
@Transactional
public ResponseEntity<?> cancel(@PathVariable long id, @RequestBody CancelRequest req) {
    var order = orders.findById(id).orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND));
    try {
        order.cancel(req.reason());
    } catch (IllegalStateException e) {
        return ResponseEntity.status(HttpStatus.CONFLICT).body(Map.of("error", e.getMessage(), "allowed", order.allowedActions()));
    }
    order.pullEvents().forEach(publisher::publishEvent);    // @TransactionalEventListener xử lý sau commit
    return ResponseEntity.noContent().build();
}
// OptimisticLockingFailureException → map thành 409 trong @RestControllerAdvice
```

**Thư viện state machine.** Khi vòng đời phức tạp hơn (guard có điều kiện, hành động khi vào/ra trạng thái, trạng thái lồng nhau):

```csharp
// Stateless (.NET, Apache-2.0)
var machine = new StateMachine<OrderStatus, OrderTrigger>(() => order.Status, s => order.Status = s);

machine.Configure(OrderStatus.New)
    .Permit(OrderTrigger.Pay, OrderStatus.Paid)
    .Permit(OrderTrigger.Cancel, OrderStatus.Cancelled);

machine.Configure(OrderStatus.Paid)
    .PermitIf(OrderTrigger.Ship, OrderStatus.Shipping, () => order.HasAddress, "Cần địa chỉ giao hàng")
    .Permit(OrderTrigger.Cancel, OrderStatus.Cancelled)
    .OnExit(t => Console.WriteLine($"Rời Paid qua {t.Trigger}"));

machine.Configure(OrderStatus.Shipping).Permit(OrderTrigger.Deliver, OrderStatus.Delivered);

if (machine.CanFire(OrderTrigger.Cancel)) machine.Fire(OrderTrigger.Cancel);
string dot = UmlDotGraph.Format(machine.GetInfo());   // xuất sơ đồ Graphviz từ cấu hình
```

Bên Java có **Spring State Machine** (cấu hình bằng `StateMachineConfigurerAdapter`, hỗ trợ trạng thái lồng, persist). Nó mạnh nhưng nặng và nhiều khái niệm; với vòng đời đơn hàng cỡ vài trạng thái, enum + bảng chuyển trạng thái như trên thường đủ và dễ bảo trì hơn.

---

## 🔍 Gặp ở đâu trong JDK/Spring & .NET

| Nền tảng | Ví dụ |
|---|---|
| JDK | `Thread.State`, vòng đời `Future` / `CompletableFuture` (pending → completed/exceptionally/cancelled) |
| JDK | `java.util.Iterator`: `remove()` hợp lệ hay không tùy trạng thái (đã gọi `next()` chưa) |
| Spring | Spring State Machine; vòng đời `SmartLifecycle`; `JobExecution` của Spring Batch (STARTING, STARTED, COMPLETED, FAILED...) |
| .NET | `Task.Status`, `CancellationTokenSource`, vòng đời `IHostedService` |
| .NET | `HttpClient` / `SqlConnection.State`; thư viện Stateless |
| Hạ tầng | Circuit breaker (Closed → Open → Half-Open) trong Polly / Resilience4j: State pattern kinh điển |

Circuit breaker là ví dụ đáng học: **cùng một lời gọi** cư xử khác hẳn tùy trạng thái. Closed: cho qua và đếm lỗi. Open: từ chối ngay. Half-Open: cho thử vài lời gọi.

---

## ⚖️ Khi nào dùng / Khi nào KHÔNG dùng

**Dùng khi:**
- Object có **vòng đời rõ ràng** với quy tắc chuyển trạng thái nghiệp vụ: đơn hàng, thanh toán, vận đơn, yêu cầu hoàn tiền, tài khoản (chờ xác minh → hoạt động → khóa).
- Cùng thao tác cư xử **khác nhau** theo trạng thái, và bạn thấy `switch (Status)` lặp ở nhiều method.
- Cần trả lời "ở trạng thái này được làm gì" cho UI/API.

**Chọn cách cài:**
- Ít trạng thái, chủ yếu khác nhau ở "được chuyển đi đâu" → **bảng chuyển trạng thái** / một `switch` duy nhất.
- Mỗi trạng thái có **hành vi khác nhau đáng kể** (tính phí, validate, side effect riêng) → **class State** (GoF) / enum Java có method.
- Guard phức tạp, hành động vào/ra, trạng thái lồng, cần sơ đồ → **thư viện** (Stateless, Spring State Machine).

**KHÔNG dùng khi:**
- Chỉ có một cờ boolean (`IsActive`): State pattern là quá mức.
- Trạng thái không có quy tắc chuyển (giá trị tự do, chuyển qua lại thoải mái): enum + setter là đủ.
- Quy trình dài, nhiều bên, chạy nhiều ngày, cần retry và bù trừ: đó là **workflow/saga** (Temporal, MassTransit saga, Camunda...), lớn hơn State pattern.

---

## 🔄 So sánh với pattern dễ nhầm

| | State | Strategy ([bài 21](21-strategy.md)) |
|---|---|---|
| Ai chọn đối tượng hành vi | **Chính các state** tự chuyển sang nhau | **Client** chọn từ bên ngoài |
| Các implementation biết nhau không | Có (`PaidState` biết sẽ sang `ShippingState`) | Không, độc lập hoàn toàn |
| Thay đổi theo thời gian | Thường xuyên, theo vòng đời object | Thường cố định sau khi chọn |
| Câu hỏi | "Object **đang ở đâu** trong vòng đời?" | "Dùng **cách nào** để làm việc này?" |

Về cấu trúc class, hai pattern gần như giống nhau (context giữ một interface, ủy quyền cho nó). Khác biệt hoàn toàn nằm ở **ai** và **khi nào** đổi implementation.

- **Observer** ([bài 19](19-observer.md)): phát event khi chuyển trạng thái để các phần khác phản ứng (gửi mail khi `Paid`, hoàn tiền khi `Cancelled`).
- **Flyweight** ([bài 11](11-flyweight.md)): state không giữ dữ liệu riêng được dùng chung (`States.Paid`, hằng enum).
- **Command** ([bài 14](14-command.md)): trigger (`Pay`, `Cancel`) đến từ ngoài thường là command.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Vì sao sai | Cách đúng |
|---|---|---|
| Setter `Status` public | Bỏ qua mọi quy tắc | Setter private; chỉ đổi qua method nghiệp vụ |
| Thao tác không hợp lệ bị bỏ qua lặng lẽ | Bug ẩn, dữ liệu sai | Ném lỗi rõ ràng → API trả 409 Conflict |
| `@Enumerated(ORDINAL)` / lưu enum dạng số rồi chèn giá trị mới giữa danh sách | Dữ liệu cũ bị hiểu sai | `EnumType.STRING` / `HasConversion<string>()`; hoặc gán số tường minh |
| Không xử lý chuyển trạng thái đồng thời | Hai chuyển trạng thái mâu thuẫn cùng thành công | Optimistic concurrency hoặc `UPDATE ... WHERE status = ...` |
| Side effect (hoàn tiền, gửi mail) chạy ngay trong method chuyển trạng thái | Chạy rồi mà transaction rollback | Phát domain event, xử lý sau commit / qua outbox |
| Frontend tự lặp lại quy tắc "nút nào được bật" | Lệch với backend | API trả danh sách thao tác được phép |
| State class giữ tham chiếu tới context làm field | Không dùng chung được, dễ rò rỉ | Truyền context vào method (`Pay(Order o)`) |
| Không có test cho toàn bộ bảng chuyển trạng thái | Thêm trạng thái mới làm hỏng ngầm | Test dạng bảng: mọi cặp (trạng thái, thao tác) → kết quả mong đợi |

---

## 💼 Câu hỏi phỏng vấn

**1. State pattern giải quyết vấn đề gì?**
<details><summary>Đáp án</summary>

Loại bỏ các `switch`/`if` theo trạng thái lặp ở nhiều method. Mỗi trạng thái là một object chứa hành vi của mọi thao tác ở trạng thái đó và tự quyết định chuyển sang trạng thái nào. Thêm trạng thái chỉ cần thêm class, đọc một class là biết trạng thái đó làm được gì.
</details>

**2. State khác Strategy thế nào?**
<details><summary>Đáp án</summary>

Cấu trúc giống nhau (context ủy quyền cho một interface). State: các state tự chuyển sang nhau theo vòng đời, biết về nhau, client thường không chọn trực tiếp. Strategy: client chọn thuật toán từ bên ngoài, các strategy độc lập, thường không đổi sau khi chọn.
</details>

**3. Lưu trạng thái đơn hàng vào database thế nào?**
<details><summary>Đáp án</summary>

Lưu enum dạng chuỗi (`EnumType.STRING`, `HasConversion<string>()`) để dễ đọc và an toàn khi thêm giá trị. Entity giữ setter private, chuyển trạng thái qua method nghiệp vụ dùng bảng chuyển trạng thái hoặc state object được dựng lại từ enum khi nạp. Thêm concurrency token (`@Version`, `xmin`/rowversion) để chống ghi đè đồng thời.
</details>

**4. Làm sao tránh hai request chuyển trạng thái mâu thuẫn cùng lúc?**
<details><summary>Đáp án</summary>

Optimistic concurrency: cột version được kiểm tra khi update; request đến sau thất bại, đọc lại và đánh giá lại tính hợp lệ. Hoặc update có điều kiện: `UPDATE orders SET status = 'SHIPPING' WHERE id = @id AND status = 'PAID'` rồi kiểm tra số dòng bị ảnh hưởng. Pessimistic lock (`SELECT ... FOR UPDATE`) cũng được nhưng giữ khóa lâu hơn.
</details>

**5. Khi nào dùng bảng chuyển trạng thái thay vì class State?**
<details><summary>Đáp án</summary>

Khi các trạng thái chủ yếu khác nhau ở việc "được chuyển sang đâu", ít hành vi riêng. Bảng gọn, là tài liệu, dễ test và dễ trả về cho UI danh sách thao tác được phép. Class State hợp khi mỗi trạng thái có hành vi riêng đáng kể (tính toán, validate, side effect khác nhau).
</details>

**6. Circuit breaker liên quan gì tới State pattern?**
<details><summary>Đáp án</summary>

Circuit breaker là một máy trạng thái: Closed (cho qua, đếm lỗi), Open (từ chối ngay, chờ hết thời gian), Half-Open (cho vài lời gọi thử, thành công thì về Closed, lỗi thì về Open). Cùng một lời gọi được xử lý khác nhau tùy trạng thái, đúng tinh thần State pattern.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Chạy ví dụ tối giản (C# và Java), thêm trạng thái `Returned` (từ `Delivered` trong 7 ngày, hoặc từ `Shipping` khi khách từ chối nhận). Đếm số chỗ phải sửa.
2. Viết test dạng bảng (xUnit `[Theory]` / JUnit `@ParameterizedTest`) cho **mọi** cặp (trạng thái, trigger), kiểm tra kết quả hoặc lỗi.

**Trung bình**
3. Cài entity `Order` với bảng chuyển trạng thái, lưu enum dạng chuỗi và concurrency token, ở cả EF Core và JPA. Viết test tích hợp chứng minh hai lần hủy/giao đồng thời chỉ một lần thành công.
4. Thêm endpoint `GET /orders/{id}` trả `allowedActions`, và endpoint `POST /orders/{id}/{action}` trả 409 kèm danh sách thao tác hợp lệ khi thao tác không được phép.

**Nâng cao**
5. Cài lại vòng đời bằng thư viện Stateless (.NET): thêm guard "chỉ ship khi có địa chỉ", hành động `OnEntry` phát domain event, xuất sơ đồ Graphviz từ cấu hình. Làm tương tự bằng Spring State Machine và so sánh lượng code.
6. Mô hình hóa trạng thái có dữ liệu riêng bằng `sealed` hierarchy (Java) / record hierarchy (C#): `Shipping` bắt buộc có `TrackingCode`, `Cancelled` bắt buộc có `Reason`. Lưu vào DB thế nào (một bảng nhiều cột nullable, hay JSON)? Viết và so sánh.

---

## 🔗 Tài liệu tham khảo

- Gamma, Helm, Johnson, Vlissides: *Design Patterns* (1994), chương State
- [Refactoring.Guru: State](https://refactoring.guru/design-patterns/state)
- [Stateless (GitHub)](https://github.com/dotnet-state-machine/stateless)
- [Spring State Machine](https://spring.io/projects/spring-statemachine)
- [Microsoft Learn: EF Core value conversions (enum → string)](https://learn.microsoft.com/ef/core/modeling/value-conversions)
- [Microsoft Learn: Handling concurrency conflicts](https://learn.microsoft.com/ef/core/saving/concurrency)
- [Npgsql EF Core: Concurrency tokens (xmin)](https://www.npgsql.org/efcore/modeling/concurrency.html)
- Liên quan trong repo: [Strategy](21-strategy.md) · [Observer](19-observer.md) · [ASP.NET Core bài 7](../08-aspnet-core/07-data-access-advanced.md) · [ASP.NET Core bài 10: Resilience](../08-aspnet-core/10-httpclient-resilience.md)
