# Bài 19: Observer (Người quan sát) ⭐

> Chuyên đề: Design Pattern · [← Bài trước](18-memento.md) · [Roadmap](ROADMAP.md) · [Bài sau →](20-state.md)

> **Bối cảnh:** Lúc đầu `OrderService.PlaceOrder` chỉ lưu đơn hàng. Rồi marketing muốn gửi email xác nhận, phòng CSKH muốn cộng điểm thành viên, team data muốn ghi thống kê doanh thu theo giờ, kho muốn giữ hàng. Sau sáu tháng, method đặt hàng inject chín dependency, mỗi lần thêm "việc cần làm sau khi đặt hàng" là sửa lại đúng method quan trọng nhất hệ thống, và chỉ cần SMTP chậm 5 giây là khách phải chờ 5 giây mới thấy "Đặt hàng thành công". Observer tách "việc chính" khỏi "những ai quan tâm đến việc đó".

## 🎯 Mục tiêu

- Hiểu Observer giải quyết vấn đề gì: **một thay đổi ở một nơi, nhiều nơi khác cần phản ứng**, mà nơi phát không phải biết họ là ai.
- Tự viết Observer bằng interface, bằng `event`/delegate (C#) và bằng listener (Java); biết cách hủy đăng ký để tránh memory leak.
- Dùng đúng cơ chế event trong framework: `ApplicationEventPublisher` + `@EventListener` / `@TransactionalEventListener` (Spring), `IEnumerable<IHandler>` / MediatR `INotification` / `Channel<T>` (ASP.NET Core).
- Phân biệt **đồng bộ vs bất đồng bộ**, **trong tiến trình vs qua message broker**, và biết các bẫy: exception của listener, transaction chưa commit, thứ tự thực thi.
- Phân biệt Observer với Mediator, Pub/Sub qua broker, Chain of Responsibility.

## 🧰 Chuẩn bị

- Interface, composition: [C# bài 3b: SOLID](../07-csharp-core/03b-solid.md) (OCP, DIP), [Java bài 2: OOP](../01-java-core/02-oop.md).
- Delegate, lambda, `event`: [C# bài 9](../07-csharp-core/09-delegate-lambda-event.md); lambda Java: [Java bài 9](../01-java-core/09-lambda.md).
- DI: [ASP.NET Core bài 2](../08-aspnet-core/02-dependency-injection.md), [Spring Core](../02-spring-boot/01-spring-core.md).
- Bất đồng bộ và message: [Spring bài 10: Async & Messaging](../02-spring-boot/10-async-messaging.md), [ASP.NET Core bài 11: Background & Messaging](../08-aspnet-core/11-background-messaging.md).
- Liên quan: [Bài 17: Mediator](17-mediator.md).

---

## 📚 Lý thuyết

### Vấn đề & ý tưởng

> *"Define a one-to-many dependency between objects so that when one object changes state, all its dependents are notified and updated automatically."* (GoF)

Không có Observer, đối tượng phát sinh sự kiện (**subject**) phải gọi trực tiếp từng bên quan tâm:

```
OrderService ──► EmailSender
             ──► LoyaltyService
             ──► AnalyticsService
             ──► InventoryService      (mỗi bên mới = sửa OrderService)
```

Với Observer, subject chỉ biết một **interface** chung và một **danh sách** người đăng ký. Ai quan tâm thì tự đăng ký:

```
                          ┌──► EmailOnOrderPlaced
OrderService ──publish──► │──► LoyaltyOnOrderPlaced
   (subject)   OrderPlaced│──► AnalyticsOnOrderPlaced
                          └──► (thêm mới: chỉ đăng ký, không sửa OrderService)
```

Ý tưởng cốt lõi là **đảo chiều phụ thuộc**: thay vì `OrderService` phụ thuộc vào bốn service, bốn service phụ thuộc vào **sự kiện** `OrderPlaced` mà `OrderService` công bố. Đây chính là OCP và DIP của SOLID áp vào luồng "sau khi X xảy ra".

Hai mô hình truyền dữ liệu:

| Mô hình | Cách làm | Ưu | Nhược |
|---|---|---|---|
| **Push** | Subject gửi kèm dữ liệu sự kiện (`OrderPlaced(orderId, total, email)`) | Observer không cần gọi ngược subject | Phải đoán observer cần gì; event to dần |
| **Pull** | Subject chỉ báo "có thay đổi", observer tự hỏi lại subject | Event nhỏ | Observer phụ thuộc subject; dữ liệu có thể đã đổi khi hỏi |

Trong backend hiện đại gần như luôn dùng **push với event bất biến** (record): sự kiện là một sự thật đã xảy ra, không ai được sửa nó.

### Cấu trúc

```mermaid
classDiagram
    class Subject {
        -observers: List~Observer~
        +subscribe(o: Observer)
        +unsubscribe(o: Observer)
        #notify(event)
    }
    class Observer {
        <<interface>>
        +update(event)
    }
    class OrderService {
        +placeOrder(cmd)
    }
    class EmailOnOrderPlaced
    class LoyaltyOnOrderPlaced
    Subject <|-- OrderService
    Subject o--> Observer : notifies
    Observer <|.. EmailOnOrderPlaced
    Observer <|.. LoyaltyOnOrderPlaced
```

| Thành phần | Vai trò | Trong bookstore |
|---|---|---|
| **Subject** (Publisher) | Giữ danh sách observer, có `subscribe`/`unsubscribe`, gọi `notify` khi có sự kiện | `OrderService`, hoặc một `EventBus` tách riêng |
| **Observer** (Subscriber, Listener, Handler) | Interface có một method nhận sự kiện | `IOrderPlacedHandler`, `OrderPlacedListener` |
| **Concrete Observer** | Phản ứng với sự kiện | gửi mail, cộng điểm, ghi thống kê |
| **Event** | Dữ liệu mô tả điều đã xảy ra | `record OrderPlaced(...)` |

Trong thực tế, phần "giữ danh sách và phát" thường được tách khỏi subject thành một **event bus/dispatcher** (Spring `ApplicationEventPublisher`, MediatR `IPublisher`). Khi đó subject chỉ còn gọi `publish(event)`.

### Ví dụ tối giản

Một "bus" nhỏ cho sự kiện đặt hàng, có đăng ký, hủy đăng ký và phát.

**C#**

```csharp
public record OrderPlaced(Guid OrderId, string CustomerEmail, decimal Total);

public interface IOrderPlacedObserver
{
    void OnOrderPlaced(OrderPlaced e);
}

public sealed class OrderEvents
{
    private readonly List<IOrderPlacedObserver> _observers = [];
    private readonly Lock _gate = new();          // .NET 9+; trên .NET 8 dùng object

    public IDisposable Subscribe(IOrderPlacedObserver observer)
    {
        lock (_gate) _observers.Add(observer);
        return new Subscription(() => { lock (_gate) _observers.Remove(observer); });
    }

    public void Publish(OrderPlaced e)
    {
        IOrderPlacedObserver[] snapshot;
        lock (_gate) snapshot = [.. _observers];   // copy: observer được phép hủy đăng ký trong lúc nhận
        foreach (var o in snapshot) o.OnOrderPlaced(e);
    }

    private sealed class Subscription(Action dispose) : IDisposable
    {
        public void Dispose() => dispose();
    }
}

public sealed class EmailOnOrderPlaced : IOrderPlacedObserver
{
    public void OnOrderPlaced(OrderPlaced e) =>
        Console.WriteLine($"[email] Gửi xác nhận đơn {e.OrderId} tới {e.CustomerEmail}");
}

public sealed class LoyaltyOnOrderPlaced : IOrderPlacedObserver
{
    public void OnOrderPlaced(OrderPlaced e) =>
        Console.WriteLine($"[loyalty] +{(int)(e.Total / 10_000)} điểm");
}

// Sử dụng
var events = new OrderEvents();
using var emailSub = events.Subscribe(new EmailOnOrderPlaced());
var loyaltySub = events.Subscribe(new LoyaltyOnOrderPlaced());

events.Publish(new OrderPlaced(Guid.NewGuid(), "an@example.com", 350_000m)); // cả hai nhận
loyaltySub.Dispose();
events.Publish(new OrderPlaced(Guid.NewGuid(), "binh@example.com", 120_000m)); // chỉ email nhận
```

**Java**

```java
public record OrderPlaced(UUID orderId, String customerEmail, BigDecimal total) {}

@FunctionalInterface
public interface OrderPlacedObserver {
    void onOrderPlaced(OrderPlaced e);
}

public final class OrderEvents {
    // CopyOnWriteArrayList: duyệt trên snapshot, an toàn khi có thread khác subscribe/unsubscribe
    private final List<OrderPlacedObserver> observers = new CopyOnWriteArrayList<>();

    public AutoCloseable subscribe(OrderPlacedObserver observer) {
        observers.add(observer);
        return () -> observers.remove(observer);
    }

    public void publish(OrderPlaced e) {
        for (var o : observers) o.onOrderPlaced(e);
    }
}

// Sử dụng: observer là lambda vì interface chỉ có một method
var events = new OrderEvents();
AutoCloseable emailSub = events.subscribe(
        e -> System.out.println("[email] Gửi xác nhận đơn " + e.orderId() + " tới " + e.customerEmail()));
AutoCloseable loyaltySub = events.subscribe(
        e -> System.out.println("[loyalty] +" + e.total().divide(BigDecimal.valueOf(10_000)).intValue() + " điểm"));

events.publish(new OrderPlaced(UUID.randomUUID(), "an@example.com", new BigDecimal("350000")));
loyaltySub.close();
events.publish(new OrderPlaced(UUID.randomUUID(), "binh@example.com", new BigDecimal("120000")));
```

Ba chi tiết đáng chú ý, cả hai ngôn ngữ đều có:
1. **`subscribe` trả về một handle để hủy** (`IDisposable` / `AutoCloseable`). Đây là cách Rx và nhiều thư viện hiện đại làm, tiện hơn `unsubscribe(observer)` vì không cần giữ tham chiếu observer.
2. **Duyệt trên bản sao** danh sách. Nếu duyệt trực tiếp `List` và một observer hủy đăng ký trong lúc nhận sự kiện, C# ném `InvalidOperationException`, Java ném `ConcurrentModificationException`.
3. **Event là record bất biến**: observer A không thể sửa dữ liệu mà observer B sắp đọc.

> ☕ **So với Java:** `Lock` (`System.Threading.Lock`) là kiểu mới của .NET 9; trên .NET 8 dùng `private readonly object _gate = new();`, cú pháp `lock` giữ nguyên. Java không có `using`/`IDisposable` nhưng có `try-with-resources` với `AutoCloseable`, lưu ý `AutoCloseable.close()` khai báo `throws Exception` nên lambda ở trên buộc caller xử lý checked exception; nếu muốn gọn, tự định nghĩa `interface Subscription { void cancel(); }`.

### Các biến thể

**1. C# `event` + delegate: Observer có sẵn trong ngôn ngữ**

C# là một trong số ít ngôn ngữ đưa Observer vào cú pháp. `event` là danh sách delegate, `+=` là subscribe, `-=` là unsubscribe, và chỉ class khai báo mới được raise.

**C#**

```csharp
public sealed class OrderService
{
    public event EventHandler<OrderPlaced>? OrderPlaced;   // chỉ OrderService được Invoke

    public void PlaceOrder(string email, decimal total)
    {
        var e = new OrderPlaced(Guid.NewGuid(), email, total);
        // ... lưu đơn ...
        OrderPlaced?.Invoke(this, e);                        // ?. : không ai đăng ký thì bỏ qua
    }
}

var service = new OrderService();
EventHandler<OrderPlaced> onPlaced = (_, e) => Console.WriteLine($"[stats] +{e.Total:N0}đ");
service.OrderPlaced += onPlaced;
service.PlaceOrder("an@example.com", 200_000m);
service.OrderPlaced -= onPlaced;          // phải giữ biến để hủy: -= một lambda mới viết lại sẽ KHÔNG hủy được
```

**Java**

```java
// Java không có từ khóa event; tương đương gần nhất là tự quản lý danh sách listener
public final class OrderService {
    private final List<Consumer<OrderPlaced>> listeners = new CopyOnWriteArrayList<>();

    public void addOrderPlacedListener(Consumer<OrderPlaced> l)    { listeners.add(l); }
    public void removeOrderPlacedListener(Consumer<OrderPlaced> l) { listeners.remove(l); }

    public void placeOrder(String email, BigDecimal total) {
        var e = new OrderPlaced(UUID.randomUUID(), email, total);
        // ... lưu đơn ...
        listeners.forEach(l -> l.accept(e));
    }
}
```

> ☕ **So với Java:** quy ước `addXxxListener`/`removeXxxListener` có từ JavaBeans/Swing (`java.beans.PropertyChangeSupport` vẫn dùng được). `java.util.Observer`/`Observable` đã bị **deprecated từ Java 9** vì thiết kế kém (`Observable` là class, phải kế thừa; event là `Object` không kiểu). Đừng dùng trong code mới.

**2. Reactive streams: `IObservable<T>` / `Flow.Publisher<T>`**

Khi sự kiện là **một dòng chảy liên tục** (giá thay đổi, tồn kho realtime) và cần lọc, gộp, giới hạn tần suất, dùng giao diện reactive:
- .NET: `IObservable<T>`/`IObserver<T>` có sẵn trong namespace `System` (`OnNext`, `OnError`, `OnCompleted`); các toán tử `Where`, `Throttle`, `Buffer` nằm trong thư viện **Rx.NET** (package `System.Reactive`).
- Java: `java.util.concurrent.Flow` (Java 9) định nghĩa `Publisher`, `Subscriber`, `Subscription`, `Processor` theo chuẩn Reactive Streams, có **backpressure** (`subscription.request(n)`: subscriber chỉ nhận số phần tử nó xin). `SubmissionPublisher` là implementation có sẵn; toán tử phong phú nằm ở Project Reactor (`Flux`/`Mono`, nền của Spring WebFlux) hoặc RxJava.

**3. Đồng bộ vs bất đồng bộ, trong tiến trình vs qua broker**

| | Trong tiến trình (in-process) | Qua message broker |
|---|---|---|
| **Đồng bộ** | `event`, `@EventListener`, `IEnumerable<IHandler>`: listener chạy trên cùng thread, cùng transaction | (không áp dụng) |
| **Bất đồng bộ** | `@Async`, `Channel<T>` + `BackgroundService`: chạy thread khác, mất khi app chết | RabbitMQ, Kafka, Azure Service Bus: bền, nhiều service khác nhau nhận |

Cùng một ý tưởng Observer, chỉ khác "đường dây" giữa subject và observer. Khi observer nằm ở **service khác** (microservice), đó là Pub/Sub qua broker và thường dùng kèm **transactional outbox** để không mất sự kiện.

---

## 🛒 Áp dụng vào dự án

### Code "trước": mùi code

**C#**

```csharp
public sealed class OrderService(
    IOrderRepository orders,
    IEmailSender email,
    ILoyaltyService loyalty,
    IAnalyticsClient analytics,
    IInventoryService inventory,
    ILogger<OrderService> log)
{
    public async Task<Guid> PlaceOrderAsync(PlaceOrderCommand cmd, CancellationToken ct)
    {
        var order = Order.Create(cmd);
        await orders.AddAsync(order, ct);

        await inventory.ReserveAsync(order.Id, order.Lines, ct);
        await email.SendAsync(cmd.Email, "Đặt hàng thành công", $"Mã đơn {order.Id}", ct); // SMTP chậm → API chậm
        await loyalty.AddPointsAsync(cmd.CustomerId, (int)(order.Total / 10_000), ct);   // lỗi ở đây → khách thấy 500
        try { await analytics.TrackAsync("order_placed", order.Total, ct); }
        catch (Exception ex) { log.LogWarning(ex, "analytics failed"); }                // mỗi chỗ một kiểu bắt lỗi
        return order.Id;
    }
}
```

**Java**

```java
@Service
@RequiredArgsConstructor
public class OrderService {
    private final OrderRepository orders;
    private final EmailSender email;
    private final LoyaltyService loyalty;
    private final AnalyticsClient analytics;
    private final InventoryService inventory;

    @Transactional
    public UUID placeOrder(PlaceOrderCommand cmd) {
        var order = orders.save(Order.create(cmd));
        inventory.reserve(order.getId(), order.getLines());
        email.send(cmd.email(), "Đặt hàng thành công", "Mã đơn " + order.getId()); // gửi mail TRƯỚC khi commit!
        loyalty.addPoints(cmd.customerId(), order.getTotal().intValue() / 10_000);
        analytics.track("order_placed", order.getTotal());
        return order.getId();
    }
}
```

Mùi code:
- **Shotgun surgery ngược**: mọi tính năng "sau khi đặt hàng" đều đổ vào một method; constructor phình to (dấu hiệu vi phạm SRP).
- **Ghép thời gian chạy**: độ trễ của API đặt hàng = tổng độ trễ mọi bên phụ. Lỗi ở bên phụ (cộng điểm) làm hỏng việc chính (đặt hàng).
- **Ghép transaction sai**: bản Java gửi email bên trong `@Transactional`. Nếu commit thất bại ở cuối, khách đã nhận mail "thành công" cho một đơn không tồn tại.
- **Khó test**: muốn test logic tạo đơn phải mock năm dependency không liên quan.

Lưu ý: không phải bước nào cũng nên tách. **Giữ hàng trong kho** là một phần của việc đặt hàng (hết hàng thì không được đặt), nên để nó đồng bộ trong use case. Email, điểm, thống kê là **phản ứng** sau khi đơn đã đặt xong, đó mới là ứng viên cho Observer.

### Refactor bằng pattern

Bước 1: định nghĩa sự kiện và interface handler. Bước 2: `OrderService` chỉ phát sự kiện. Bước 3: mỗi phản ứng là một handler riêng.

**C#**

```csharp
public record OrderPlaced(Guid OrderId, Guid CustomerId, string Email, decimal Total, DateTimeOffset At);

public interface IEventHandler<in TEvent>
{
    Task HandleAsync(TEvent e, CancellationToken ct);
}

public interface IEventPublisher
{
    Task PublishAsync<TEvent>(TEvent e, CancellationToken ct);
}

// Dispatcher đơn giản: gọi lần lượt, lỗi của một handler không chặn handler khác
public sealed class InProcessEventPublisher(IServiceProvider sp, ILogger<InProcessEventPublisher> log)
    : IEventPublisher
{
    public async Task PublishAsync<TEvent>(TEvent e, CancellationToken ct)
    {
        foreach (var handler in sp.GetServices<IEventHandler<TEvent>>())
        {
            try { await handler.HandleAsync(e, ct); }
            catch (Exception ex)
            {
                log.LogError(ex, "Handler {Handler} failed for {Event}", handler.GetType().Name, typeof(TEvent).Name);
            }
        }
    }
}

public sealed class OrderService(IOrderRepository orders, IInventoryService inventory, IEventPublisher events)
{
    public async Task<Guid> PlaceOrderAsync(PlaceOrderCommand cmd, CancellationToken ct)
    {
        var order = Order.Create(cmd);
        await inventory.ReserveAsync(order.Id, order.Lines, ct);   // vẫn đồng bộ: là một phần của use case
        await orders.AddAsync(order, ct);                          // SaveChanges bên trong

        await events.PublishAsync(
            new OrderPlaced(order.Id, cmd.CustomerId, cmd.Email, order.Total, DateTimeOffset.UtcNow), ct);
        return order.Id;
    }
}

public sealed class SendConfirmationEmail(IEmailSender email) : IEventHandler<OrderPlaced>
{
    public Task HandleAsync(OrderPlaced e, CancellationToken ct) =>
        email.SendAsync(e.Email, "Đặt hàng thành công", $"Mã đơn {e.OrderId}", ct);
}

public sealed class AddLoyaltyPoints(ILoyaltyService loyalty) : IEventHandler<OrderPlaced>
{
    public Task HandleAsync(OrderPlaced e, CancellationToken ct) =>
        loyalty.AddPointsAsync(e.CustomerId, (int)(e.Total / 10_000), ct);
}
```

**Java**

```java
public record OrderPlaced(UUID orderId, UUID customerId, String email, BigDecimal total, Instant at) {}

public interface EventHandler<E> {
    void handle(E event);
}

public final class InProcessEventPublisher {
    private final Map<Class<?>, List<EventHandler<?>>> handlers = new ConcurrentHashMap<>();

    public <E> void register(Class<E> type, EventHandler<E> handler) {
        handlers.computeIfAbsent(type, k -> new CopyOnWriteArrayList<>()).add(handler);
    }

    @SuppressWarnings("unchecked")
    public <E> void publish(E event) {
        for (var h : handlers.getOrDefault(event.getClass(), List.of())) {
            try { ((EventHandler<E>) h).handle(event); }
            catch (RuntimeException ex) {
                System.err.println("Handler " + h.getClass().getSimpleName() + " failed: " + ex.getMessage());
            }
        }
    }
}

public class OrderService {
    private final OrderRepository orders;
    private final InventoryService inventory;
    private final InProcessEventPublisher events;

    public OrderService(OrderRepository orders, InventoryService inventory, InProcessEventPublisher events) {
        this.orders = orders; this.inventory = inventory; this.events = events;
    }

    public UUID placeOrder(PlaceOrderCommand cmd) {
        var order = Order.create(cmd);
        inventory.reserve(order.id(), order.lines());
        orders.save(order);
        events.publish(new OrderPlaced(order.id(), cmd.customerId(), cmd.email(), order.total(), Instant.now()));
        return order.id();
    }
}
```

`OrderService` giờ chỉ có ba dependency và **không biết** có bao nhiêu bên quan tâm. Thêm "gửi voucher cho đơn đầu tiên" = thêm một class handler + một dòng đăng ký.

Viết tay dispatcher như trên để hiểu cơ chế. Trong dự án, dùng cơ chế của framework ở mục sau.

### Phiên bản Spring Boot & ASP.NET Core

**Spring Boot: `ApplicationEventPublisher` + `@EventListener`**

Spring có sẵn event bus trong `ApplicationContext`. Từ Spring 4.2, event có thể là **bất kỳ object nào** (không cần kế thừa `ApplicationEvent`), listener chỉ cần annotation.

**Java**

```java
@Service
@RequiredArgsConstructor
public class OrderService {
    private final OrderRepository orders;
    private final InventoryService inventory;
    private final ApplicationEventPublisher events;

    @Transactional
    public UUID placeOrder(PlaceOrderCommand cmd) {
        var order = orders.save(Order.create(cmd));
        inventory.reserve(order.getId(), order.getLines());
        events.publishEvent(new OrderPlaced(order.getId(), cmd.customerId(), cmd.email(),
                                            order.getTotal(), Instant.now()));
        return order.getId();
    }
}

@Component
@RequiredArgsConstructor
class SendConfirmationEmail {
    private final EmailSender email;

    // Chỉ chạy SAU KHI transaction commit thành công; rollback thì không gửi
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    @Async                                   // chạy trên thread pool riêng, API không chờ SMTP
    public void on(OrderPlaced e) {
        email.send(e.email(), "Đặt hàng thành công", "Mã đơn " + e.orderId());
    }
}

@Component
@RequiredArgsConstructor
class AddLoyaltyPoints {
    private final LoyaltyService loyalty;

    @TransactionalEventListener              // mặc định phase = AFTER_COMMIT
    @Async
    public void on(OrderPlaced e) {
        loyalty.addPoints(e.customerId(), e.total().intValue() / 10_000);
    }
}

@Component
class OrderAuditListener {
    @EventListener                           // đồng bộ, cùng thread, cùng transaction với publisher
    @Order(1)                                // thứ tự giữa các listener đồng bộ
    public void on(OrderPlaced e) { /* ghi audit log vào cùng DB, rollback cùng đơn hàng */ }
}
```

Nhớ bật `@EnableAsync` ở một class `@Configuration` để `@Async` có tác dụng.

Bảng chọn listener trong Spring:

| Annotation | Chạy khi nào | Exception của listener | Dùng cho |
|---|---|---|---|
| `@EventListener` | Ngay lúc `publishEvent`, cùng thread | **Lan ra publisher**, có thể làm rollback | Việc phải nhất quán với transaction (audit cùng DB) |
| `@TransactionalEventListener` (AFTER_COMMIT) | Sau khi commit; không có transaction thì mặc định **không chạy** (trừ khi `fallbackExecution = true`) | Không ảnh hưởng đơn đã commit | Email, gọi API ngoài, cache invalidation |
| `+ @Async` | Trên thread pool | Chỉ log (qua `AsyncUncaughtExceptionHandler`) | Việc chậm, không cần kết quả |

> ⚠️ Trong listener AFTER_COMMIT, transaction cũ đã kết thúc. Nếu listener **ghi DB** mà không có `@Async`, cần `@Transactional(propagation = Propagation.REQUIRES_NEW)` để mở transaction mới, nếu không thay đổi có thể không được commit.

**ASP.NET Core: `IEnumerable<IEventHandler<T>>` qua DI**

ASP.NET Core không có event bus dựng sẵn như Spring. Ba lựa chọn phổ biến:

1. **Tự viết** dispatcher như mục refactor, đăng ký handler bằng DI (DI hỗ trợ open generic và trả về mọi implementation khi resolve `IEnumerable<T>`).
2. **MediatR**: `INotification` + `INotificationHandler<T>`, phát bằng `IPublisher.Publish`. Lưu ý MediatR chuyển sang **license thương mại từ v13** (có gói miễn phí cho tổ chức nhỏ, xem điều khoản hiện hành); nhiều team chọn tự viết vài chục dòng như trên.
3. **Bất đồng bộ in-process**: handler ghi sự kiện vào `Channel<T>`, một `BackgroundService` đọc ra xử lý. API trả về ngay.

**C#**

```csharp
// Program.cs
builder.Services.AddScoped<IEventPublisher, InProcessEventPublisher>();
builder.Services.AddScoped<IEventHandler<OrderPlaced>, AddLoyaltyPoints>();
builder.Services.AddScoped<IEventHandler<OrderPlaced>, EnqueueConfirmationEmail>();
builder.Services.AddScoped<OrderService>();

// Hàng đợi email bất đồng bộ
builder.Services.AddSingleton(Channel.CreateBounded<OrderPlaced>(new BoundedChannelOptions(1_000)
{
    FullMode = BoundedChannelFullMode.Wait
}));
builder.Services.AddHostedService<EmailWorker>();

app.MapPost("/orders", async (PlaceOrderCommand cmd, OrderService svc, CancellationToken ct) =>
    Results.Created($"/orders/{await svc.PlaceOrderAsync(cmd, ct)}", null));

// Handler chỉ đẩy vào channel, trả về gần như tức thì
public sealed class EnqueueConfirmationEmail(Channel<OrderPlaced> queue) : IEventHandler<OrderPlaced>
{
    public Task HandleAsync(OrderPlaced e, CancellationToken ct) => queue.Writer.WriteAsync(e, ct).AsTask();
}

public sealed class EmailWorker(Channel<OrderPlaced> queue, IServiceScopeFactory scopes, ILogger<EmailWorker> log)
    : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        await foreach (var e in queue.Reader.ReadAllAsync(stoppingToken))
        {
            using var scope = scopes.CreateScope();             // IEmailSender có thể là scoped
            var email = scope.ServiceProvider.GetRequiredService<IEmailSender>();
            try { await email.SendAsync(e.Email, "Đặt hàng thành công", $"Mã đơn {e.OrderId}", stoppingToken); }
            catch (Exception ex) { log.LogError(ex, "Gửi mail đơn {OrderId} thất bại", e.OrderId); }
        }
    }
}
```

Với MediatR, phần tương ứng trông như sau (cùng ý tưởng, khác tên):

```csharp
public record OrderPlaced(Guid OrderId, Guid CustomerId, string Email, decimal Total) : INotification;

public sealed class AddLoyaltyPoints(ILoyaltyService loyalty) : INotificationHandler<OrderPlaced>
{
    public Task Handle(OrderPlaced e, CancellationToken ct) =>
        loyalty.AddPointsAsync(e.CustomerId, (int)(e.Total / 10_000), ct);
}

// Trong OrderService: inject IPublisher publisher; await publisher.Publish(new OrderPlaced(...), ct);
```

> ☕ **So với Spring:** Spring có `@TransactionalEventListener` gắn listener vào vòng đời transaction; EF Core không có tương đương có sẵn. Cách thường làm trong .NET: gom domain event trong entity, phát **sau** `SaveChangesAsync` (override `SaveChangesAsync` của `DbContext` hoặc dùng `SaveChangesInterceptor`), hoặc dùng outbox. Ngược lại, `@Async` của Spring mất sự kiện khi app tắt giữa chừng, y như `Channel<T>` in-memory: cả hai chỉ phù hợp với việc **mất cũng chấp nhận được** (thống kê) hoặc có cơ chế bù.

**Khi nào phải lên message broker + outbox?** Khi mất sự kiện là không chấp nhận được (cộng điểm, xuất hóa đơn) hoặc observer nằm ở service khác. Outbox: trong **cùng transaction** với đơn hàng, ghi một dòng vào bảng `outbox_events`; một tiến trình nền đọc bảng và đẩy lên broker, đánh dấu đã gửi. Như vậy "đơn được lưu" và "sự kiện được ghi nhận" cùng thành công hoặc cùng thất bại. Chi tiết: [Spring bài 10](../02-spring-boot/10-async-messaging.md), [ASP.NET Core bài 11](../08-aspnet-core/11-background-messaging.md).

---

## 🔍 Gặp ở đâu trong JDK/Spring & .NET

| Nền tảng | API | Ghi chú |
|---|---|---|
| JDK | `java.beans.PropertyChangeListener` / `PropertyChangeSupport` | Observer kiểu JavaBeans, push tên thuộc tính + giá trị cũ/mới |
| JDK | `java.util.concurrent.Flow` + `SubmissionPublisher` | Reactive Streams có backpressure |
| JDK | `java.util.Observer` / `Observable` | **Deprecated** từ Java 9, chỉ để nhận diện code cũ |
| Spring | `ApplicationEventPublisher`, `@EventListener`, `@TransactionalEventListener` | Event bus trong container |
| Spring | `ContextRefreshedEvent`, `ApplicationReadyEvent` | Chính framework phát sự kiện vòng đời, app lắng nghe |
| Spring | Project Reactor `Flux`/`Mono` (WebFlux) | Observer + toán tử + backpressure |
| .NET | `event` / `EventHandler<T>` | Observer trong cú pháp ngôn ngữ |
| .NET | `IObservable<T>` / `IObserver<T>`, Rx.NET | Reactive, `Subscribe` trả về `IDisposable` |
| .NET | `IOptionsMonitor<T>.OnChange`, `IChangeToken` | Báo khi file cấu hình thay đổi |
| .NET | `IHostApplicationLifetime.ApplicationStarted/ApplicationStopping` | `CancellationToken` dùng như sự kiện vòng đời; `token.Register(callback)` là subscribe |
| .NET | `INotifyPropertyChanged` | Data binding trong WPF/MAUI |

---

## ⚖️ Khi nào dùng / Khi nào KHÔNG dùng

**Nên dùng khi:**
- Một hành động có **nhiều phản ứng phụ độc lập** và danh sách đó còn dài thêm (sau khi đặt hàng, sau khi đăng ký tài khoản, sau khi sách hết hàng).
- Subject **không nên biết** về observer vì chúng thuộc module khác (module đơn hàng không được phụ thuộc module marketing).
- Cần **tách thời gian chạy**: phản ứng chậm hoặc dễ lỗi không được làm chậm/hỏng việc chính (kết hợp async).
- Framework/thư viện cần cho người dùng "móc" vào vòng đời (sự kiện khởi động app, sự kiện thay đổi cấu hình).

**KHÔNG nên dùng khi:**
- **Chỉ có một phản ứng và nó là một phần của nghiệp vụ.** Đặt hàng thì phải trừ kho: gọi `inventory.Reserve(...)` trực tiếp. Biến nó thành event khiến luồng chính khó đọc ("ai trừ kho? tìm trong 40 listener") và khó đảm bảo "hết hàng thì không đặt được".
- **Caller cần kết quả** của bên kia (tính phí ship để trả về tổng tiền). Event là "báo tin", không phải "hỏi". Gọi method/Strategy.
- Hai bên **cùng module, cùng team, không có kế hoạch mở rộng**: một lời gọi method rõ ràng hơn. Nếu chỉ cần cho phép tùy biến một chỗ, nhận một `Action<OrderPlaced>`/`Consumer<OrderPlaced>` qua constructor là đủ, không cần cả hạ tầng event.
- Cần **thứ tự chặt chẽ và rollback** giữa các bước (A xong mới B, B lỗi thì hoàn tác A): đó là workflow/saga hoặc đơn giản là code tuần tự trong transaction, không phải Observer.

Cái giá của Observer: luồng điều khiển bị **ẩn**. Đọc `OrderService` không còn biết sau khi đặt hàng có gì xảy ra; debug phải tìm mọi handler. Bù lại bằng: đặt tên event rõ ràng (thì quá khứ: `OrderPlaced`, `BookOutOfStock`), gom handler theo thư mục/feature, và log khi phát/nhận.

---

## 🔄 So sánh với pattern dễ nhầm

| | Observer | Mediator ([bài 17](17-mediator.md)) | Pub/Sub qua broker | Chain of Responsibility ([bài 13](13-chain-of-responsibility.md)) |
|---|---|---|---|---|
| Hướng | 1 → nhiều, một chiều | nhiều ↔ nhiều qua trung tâm | 1 → nhiều, qua hạ tầng | 1 → chuỗi |
| Ai biết ai | Subject biết interface observer (hoặc bus) | Các bên chỉ biết mediator; mediator biết tất cả và **điều phối** | Publisher và subscriber **không biết nhau**, chỉ biết topic | Mỗi handler biết handler kế |
| Mọi bên đều nhận? | Có | Mediator quyết định ai làm gì | Có (mỗi subscription) | Không: có thể dừng giữa chừng |
| Trả kết quả | Không | Thường có (request/response) | Không | Có thể |

- **Observer vs Mediator**: MediatR gây nhầm vì có cả hai. `Send(request)` → đúng **một** handler, trả kết quả: dạng Mediator/Command. `Publish(notification)` → **mọi** handler, không trả kết quả: dạng Observer.
- **Observer vs Pub/Sub**: Pub/Sub là Observer được "tách rời hoàn toàn" bằng một kênh trung gian (topic). Khác biệt thực tế quan trọng nhất là **độ bền** (broker lưu lại khi subscriber chết) và **ranh giới tiến trình**.
- **Observer vs Callback**: một callback (`onSuccess`) là Observer với đúng một observer cố định. Khi chỉ có một bên, callback/lambda đơn giản hơn.

---

## ⚠️ Lỗi thường gặp & Best practices

1. **Memory leak do quên hủy đăng ký (C# `event`).** Publisher sống lâu (singleton) giữ tham chiếu tới delegate, delegate giữ tham chiếu tới subscriber, nên subscriber (một scoped service, một ViewModel) không bao giờ được GC. Luôn `-=` trong `Dispose`, hoặc dùng `Subscribe` trả về `IDisposable`. Java gặp cùng lỗi với `addListener` không `removeListener`.
2. **`-=` một lambda viết lại không hủy được.** `e.Placed -= (s, x) => Log(x);` tạo delegate mới, khác delegate đã đăng ký. Giữ delegate trong biến/field.
3. **Một observer ném exception làm các observer sau không chạy.** Multicast delegate của C# và vòng `for` tự viết đều dừng ở exception đầu tiên; `@EventListener` của Spring ném ngược exception vào publisher (có thể rollback cả đơn hàng). Bọc từng handler trong try/catch (như `InProcessEventPublisher`), hoặc dùng AFTER_COMMIT + async cho việc phụ.
4. **Gửi tác động bên ngoài trước khi commit.** Email/gọi API ngoài trong `@EventListener` đồng bộ hoặc trước `SaveChanges` → transaction rollback nhưng mail đã đi. Dùng `@TransactionalEventListener(AFTER_COMMIT)`, phát sau `SaveChangesAsync`, hoặc outbox.
5. **Phụ thuộc thứ tự ngầm.** Handler B đọc dữ liệu do handler A ghi. Thứ tự đăng ký DI/bean thay đổi là hỏng. Handler phải độc lập; nếu thật sự có thứ tự thì đó là một bước của use case, không phải observer. (`@Order` có tồn tại nhưng nên là ngoại lệ.)
6. **Observer sửa event hoặc gọi ngược subject để phát sự kiện mới** gây vòng lặp vô hạn hoặc thay đổi khó lần. Event là record bất biến; tránh "event dây chuyền" dài.
7. **Dùng scoped service trong handler chạy nền.** `@Async`/`BackgroundService` chạy ngoài request: `DbContext` của request đã dispose. Trong .NET tạo scope mới bằng `IServiceScopeFactory`; trong Spring, listener async nhận dữ liệu qua event (id, giá trị), không nhận entity đã detached rồi lazy-load.
8. **Event chứa entity thay vì dữ liệu.** Đưa nguyên `Order` (entity JPA/EF) vào event dẫn đến lazy-loading ngoài session, lộ thay đổi. Đưa những trường cần thiết, kiểu bất biến.
9. **Handler không idempotent.** Với broker/outbox, sự kiện có thể được giao **ít nhất một lần** (at-least-once). Handler cộng điểm phải kiểm tra "đơn này đã cộng chưa" (lưu `orderId` đã xử lý).

**Best practices:** đặt tên event ở thì quá khứ; event chỉ chứa dữ liệu, bất biến, có `OccurredAt`; một handler một trách nhiệm; log khi phát và khi handler lỗi kèm id tương quan; quyết định rõ cho từng handler: đồng bộ hay async, mất được hay không.

---

## 💼 Câu hỏi phỏng vấn

**1. Observer pattern là gì? Cho một ví dụ trong backend bạn đã làm.**
<details><summary>Đáp án</summary>

Observer định nghĩa quan hệ một-nhiều: khi subject có sự kiện, mọi observer đã đăng ký được thông báo mà subject không cần biết cụ thể chúng là ai. Ví dụ: sau khi đặt hàng, `OrderService` phát `OrderPlaced`; các handler gửi email, cộng điểm, ghi thống kê lắng nghe. Thêm phản ứng mới chỉ cần thêm handler, không sửa `OrderService` (OCP), và `OrderService` không phụ thuộc module email/marketing (DIP).
</details>

**2. `@EventListener` và `@TransactionalEventListener` khác nhau thế nào? Khi nào dùng cái nào?**
<details><summary>Đáp án</summary>

`@EventListener` chạy đồng bộ ngay lúc `publishEvent`, trên cùng thread và trong cùng transaction; exception lan về publisher và có thể làm rollback. `@TransactionalEventListener` gắn với vòng đời transaction, mặc định chạy ở `AFTER_COMMIT`, nên chỉ chạy khi dữ liệu đã commit; nếu không có transaction, mặc định listener không chạy (trừ `fallbackExecution = true`). Dùng `@EventListener` cho việc phải nhất quán với transaction (ghi audit cùng DB); dùng `@TransactionalEventListener` (thường kèm `@Async`) cho tác động ra ngoài như email, gọi API, xóa cache. Listener AFTER_COMMIT muốn ghi DB thì cần `REQUIRES_NEW`.
</details>

**3. Vì sao C# `event` có thể gây memory leak? Cách phòng tránh?**
<details><summary>Đáp án</summary>

Khi subscriber đăng ký `publisher.Evt += handler`, delegate giữ tham chiếu tới subscriber (qua `this` của instance method hoặc closure), và publisher giữ delegate. Nếu publisher sống lâu hơn (singleton, static) và subscriber không `-=`, subscriber không bao giờ được GC. Phòng tránh: hủy đăng ký trong `Dispose`; dùng API `Subscribe` trả về `IDisposable`; tránh event static; với UI có weak event pattern. Nhớ giữ delegate trong biến vì `-=` một lambda mới không hủy được.
</details>

**4. Nếu một listener ném exception, các listener khác có chạy không?**
<details><summary>Đáp án</summary>

Phụ thuộc cơ chế. Multicast delegate C# gọi tuần tự và dừng ở exception đầu tiên, exception lan ra người gọi `Invoke`. `@EventListener` đồng bộ của Spring cũng dừng và ném về publisher. MediatR mặc định `ForeachAwaitPublisher` cũng dừng ở handler lỗi đầu tiên. Với `@Async` hoặc broker, mỗi listener độc lập. Nên bọc từng handler (try/catch + log) trong dispatcher, hoặc tách việc phụ ra async để lỗi phụ không ảnh hưởng việc chính.
</details>

**5. Phân biệt Observer và Pub/Sub qua message broker. Khi nào cần nâng cấp từ event in-process lên broker?**
<details><summary>Đáp án</summary>

Cùng ý tưởng một-nhiều; Pub/Sub có kênh trung gian (topic/queue) nên publisher và subscriber không biết nhau, có thể khác tiến trình, khác ngôn ngữ, và broker lưu message bền vững. Event in-process (Spring event, `Channel<T>`) mất khi app crash và chỉ phục vụ code cùng tiến trình. Nâng cấp khi: subscriber ở service khác; mất sự kiện là không chấp nhận được; cần retry/dead-letter; cần scale consumer độc lập. Đi kèm thường là transactional outbox để đảm bảo lưu dữ liệu và phát sự kiện nhất quán, và handler idempotent vì giao ít nhất một lần.
</details>

**6. Tại sao gửi email trong `@EventListener` đồng bộ bên trong `@Transactional` là lỗi?**
<details><summary>Đáp án</summary>

Listener chạy trước khi transaction commit. Nếu sau đó commit thất bại (vi phạm constraint, deadlock, lỗi ở bước sau), dữ liệu bị rollback nhưng email đã gửi đi, không thu hồi được: khách nhận "đặt hàng thành công" cho đơn không tồn tại. Ngoài ra SMTP chậm làm transaction giữ lock lâu hơn. Sửa bằng `@TransactionalEventListener(phase = AFTER_COMMIT)` (thêm `@Async` để không chặn request), hoặc outbox nếu cần chắc chắn gửi.
</details>

**7. Observer có nhược điểm gì? Khi nào bạn sẽ không dùng?**
<details><summary>Đáp án</summary>

Luồng điều khiển bị ẩn, khó đọc và debug; khó biết thứ tự và tổng thời gian; lỗi ở listener có thể bị nuốt; dễ leak khi quên hủy đăng ký; dễ tạo chuỗi event dây chuyền. Không dùng khi chỉ có một phản ứng thuộc chính nghiệp vụ (trừ kho khi đặt hàng), khi caller cần kết quả trả về, khi các bước cần thứ tự và rollback chung, hoặc khi một callback/lambda là đủ.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Viết `StockEvents` với sự kiện `BookOutOfStock(string Isbn, string Title)`. Hai observer: một ghi log, một thêm sách vào danh sách "cần nhập". `Subscribe` trả về handle hủy được. Viết test chứng minh sau khi hủy, observer không còn nhận sự kiện.
2. Viết lại bài 1 bằng C# `event EventHandler<BookOutOfStock>`. Cố tình `-=` bằng một lambda viết lại và quan sát handler vẫn được gọi; sửa cho đúng.

**Trung bình**
3. Trong dispatcher tự viết, cho handler thứ hai ném exception. Chứng minh handler thứ ba vẫn chạy và lỗi được log. Sau đó thêm tùy chọn chạy các handler song song (`Task.WhenAll` / `CompletableFuture.allOf`) và thảo luận ưu nhược.
4. Spring Boot: refactor `OrderService` "trước" sang `ApplicationEventPublisher`. Viết integration test chứng minh: khi transaction rollback (ném exception sau `publishEvent`), listener `@TransactionalEventListener` **không** chạy nhưng `@EventListener` thì có.

**Nâng cao**
5. ASP.NET Core: cài đặt domain events: entity `Order` có `List<object> DomainEvents`; override `SaveChangesAsync` của `DbContext` để sau khi lưu thành công thì phát các event qua `IEventPublisher`. Kiểm tra trường hợp lưu thất bại không phát.
6. Cài đặt transactional outbox tối giản (C# hoặc Java): bảng `outbox_events(id, type, payload, created_at, processed_at)`, ghi trong cùng transaction với đơn hàng; một worker định kỳ đọc dòng chưa xử lý, gọi handler, đánh dấu đã xử lý. Làm handler cộng điểm idempotent.

---

## 🔗 Tài liệu tham khảo

- Gamma, Helm, Johnson, Vlissides: *Design Patterns: Elements of Reusable Object-Oriented Software* (1994), chương Observer
- [Refactoring.Guru: Observer](https://refactoring.guru/design-patterns/observer)
- [Microsoft Learn: Observer design pattern (.NET)](https://learn.microsoft.com/dotnet/standard/events/observer-design-pattern)
- [Microsoft Learn: Events (C#)](https://learn.microsoft.com/dotnet/csharp/programming-guide/events/)
- [Microsoft Learn: Channels](https://learn.microsoft.com/dotnet/core/extensions/channels)
- [Spring Framework: Standard and Custom Events](https://docs.spring.io/spring-framework/reference/core/beans/context-introduction.html#context-functionality-events)
- [Spring Framework: Transaction-bound Events](https://docs.spring.io/spring-framework/reference/data-access/transaction/event.html)
- [microservices.io: Transactional outbox](https://microservices.io/patterns/data/transactional-outbox.html)
- Liên quan trong repo: [Bài 17: Mediator](17-mediator.md) · [C# bài 9: Delegate, Lambda, Event](../07-csharp-core/09-delegate-lambda-event.md) · [Spring bài 10](../02-spring-boot/10-async-messaging.md) · [ASP.NET Core bài 11](../08-aspnet-core/11-background-messaging.md)
