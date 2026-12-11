# Bài 3b: SOLID: 5 nguyên lý thiết kế hướng đối tượng ⭐

> Giai đoạn C#-1: C# Core · [← Bài trước](03-oop.md) · [Roadmap](ROADMAP.md) · [Bài sau →](04-struct-record-enum.md)

> Bài này đào sâu mục "SOLID cơ bản" của [bài 3](03-oop.md). Mỗi ví dụ có **hai phiên bản: C# và Java**, nên người học nhánh Java ([Java bài 2](../01-java-core/02-oop.md)) cũng dùng được. Tất cả ví dụ lấy từ miền **bookstore**: sách, đơn hàng, giảm giá, phí ship, thông báo.

## 🎯 Mục tiêu

- Hiểu **vì sao** SOLID tồn tại: giảm chi phí thay đổi code, chứ không phải để code "đẹp".
- Với từng nguyên lý: phát biểu được, **nhận ra code vi phạm** (code smell), refactor được, và biết khi nào **không nên** áp dụng.
- Phân biệt các cặp dễ nhầm: SRP với "class nhỏ", OCP với "không bao giờ sửa code", DIP với Dependency Injection.
- Thấy SOLID xuất hiện ở đâu trong .NET/JDK và trong project BookstoreApi của [giai đoạn C#-2](../08-aspnet-core/ROADMAP.md).

## 🧰 Chuẩn bị

- Đã học [bài 3: OOP](03-oop.md): class, interface, abstract class, kế thừa, composition over inheritance.
- Bên Java: [Java bài 2: OOP](../01-java-core/02-oop.md).
- Code C# dùng .NET 10 / C# 12+ (primary constructor, collection expression). Code Java dùng Java 21 (record, sealed, switch pattern matching).

---

## 📚 Lý thuyết

### 0. SOLID giải quyết vấn đề gì?

Code ít khi chết vì chạy sai ngay từ đầu. Nó chết vì **mỗi lần sửa lại khó hơn lần trước**:

```
 Chi phí thêm 1 tính năng
   ▲
   │                                   ╱  code "chạy được là được"
   │                                ╱
   │                            ╱
   │                       ╱
   │                ╱
   │        ╱ ─────────────────────────────  code có thiết kế tốt
   │   ╱ ──
   └──────────────────────────────────────► thời gian / số tính năng
```

Năm nguyên lý SOLID (Robert C. Martin tổng hợp, khoảng năm 2000) là năm **heuristic** giúp giữ đường cong đó phẳng. Chúng chống lại bốn triệu chứng:

| Triệu chứng | Biểu hiện | Nguyên lý chính |
|---|---|---|
| **Rigidity** (cứng) | Sửa một chỗ kéo theo sửa hàng loạt chỗ khác | SRP, DIP |
| **Fragility** (giòn) | Sửa chỗ này, hỏng chỗ không liên quan | SRP, LSP |
| **Immobility** (bất động) | Không tái sử dụng được vì dính chặt vào hạ tầng | DIP, ISP |
| **Viscosity** (nhớt) | Làm đúng khó hơn làm tắt (`if` thêm một nhánh cho nhanh) | OCP |

| | Nguyên lý | Một câu |
|---|---|---|
| **S** | Single Responsibility | Một module chỉ có **một lý do để thay đổi** |
| **O** | Open/Closed | **Mở** để mở rộng, **đóng** với sửa đổi |
| **L** | Liskov Substitution | Kiểu con phải **thay thế được** kiểu cha mà không làm sai chương trình |
| **I** | Interface Segregation | Client không bị ép phụ thuộc vào method **nó không dùng** |
| **D** | Dependency Inversion | Module cấp cao và cấp thấp cùng phụ thuộc vào **abstraction** |

---

### 1. S: Single Responsibility Principle

> *"A module should be responsible to one, and only one, actor."* (Robert C. Martin)

"Một lý do để thay đổi" thường bị hiểu sai thành "một class chỉ làm một việc" hay "class phải nhỏ". Ý đúng là: **một class chỉ nên phục vụ một nhóm người (actor) có thể yêu cầu thay đổi nó**. Nếu phòng kế toán và phòng marketing đều có thể yêu cầu sửa cùng một class, sớm muộn thay đổi của bên này sẽ làm hỏng bên kia.

**❌ Vi phạm: `OrderProcessor` biết quá nhiều**

```csharp
// C#
public class OrderProcessor
{
    public void Process(Order order)
    {
        // 1. Kiểm tra (quy tắc nghiệp vụ: phòng bán hàng quyết định)
        if (order.Items.Count == 0) throw new InvalidOperationException("Empty order");

        // 2. Tính tiền (quy tắc giá: phòng kế toán / marketing quyết định)
        decimal total = 0;
        foreach (var item in order.Items) total += item.UnitPrice * item.Quantity;
        if (order.CustomerType == "VIP") total *= 0.9m;
        order.Total = total;

        // 3. Lưu DB (quyết định kỹ thuật: đội backend)
        using var conn = new NpgsqlConnection("Host=localhost;Database=bookstore;...");
        conn.Open();
        // INSERT INTO orders ...

        // 4. Gửi email (nội dung: marketing; hạ tầng: đội vận hành)
        var smtp = new SmtpClient("smtp.bookstore.vn");
        smtp.Send("no-reply@bookstore.vn", order.CustomerEmail, "Đặt hàng thành công", $"Tổng: {total:N0}đ");
    }
}
```

```java
// Java
public class OrderProcessor {
    public void process(Order order) throws SQLException {
        if (order.getItems().isEmpty()) throw new IllegalStateException("Empty order");

        BigDecimal total = BigDecimal.ZERO;
        for (OrderItem item : order.getItems())
            total = total.add(item.unitPrice().multiply(BigDecimal.valueOf(item.quantity())));
        if ("VIP".equals(order.getCustomerType())) total = total.multiply(new BigDecimal("0.9"));
        order.setTotal(total);

        try (Connection conn = DriverManager.getConnection("jdbc:postgresql://localhost/bookstore")) {
            // INSERT INTO orders ...
        }

        JavaMailSender mail = new JavaMailSenderImpl();          // tự tạo hạ tầng
        // mail.send(...)
    }
}
```

Bốn lý do để thay đổi trong một method: quy tắc hợp lệ, công thức giá, cách lưu trữ, nội dung và kênh thông báo. Hệ quả:
- Đổi chính sách giảm giá VIP thì phải sửa (và test lại) class chứa code SQL và SMTP.
- Không viết được unit test cho công thức giá mà không có database và SMTP server.
- Hai developer sửa hai tính năng khác nhau nhưng cùng đụng một file, dễ conflict.

**✅ Tách theo actor**

```
                     ┌────────────────────┐
                     │   OrderService     │  điều phối use case "đặt hàng"
                     └─────────┬──────────┘
        ┌──────────────┬───────┴────────┬──────────────────┐
        ▼              ▼                ▼                  ▼
 OrderValidator   PriceCalculator   IOrderRepository   IOrderNotifier
 (bán hàng)       (kế toán)         (backend/DB)       (marketing/vận hành)
```

```csharp
// C#
public sealed class OrderValidator
{
    public void Validate(Order order)
    {
        if (order.Items.Count == 0) throw new InvalidOperationException("Empty order");
    }
}

public sealed class PriceCalculator
{
    public decimal Calculate(Order order)
    {
        var subtotal = order.Items.Sum(i => i.UnitPrice * i.Quantity);
        return order.CustomerType == "VIP" ? subtotal * 0.9m : subtotal;
    }
}

public interface IOrderRepository { Task SaveAsync(Order order, CancellationToken ct); }
public interface IOrderNotifier   { Task OrderPlacedAsync(Order order, CancellationToken ct); }

public sealed class OrderService(
    OrderValidator validator, PriceCalculator pricing,
    IOrderRepository orders, IOrderNotifier notifier)
{
    public async Task PlaceAsync(Order order, CancellationToken ct)
    {
        validator.Validate(order);
        order.Total = pricing.Calculate(order);
        await orders.SaveAsync(order, ct);
        await notifier.OrderPlacedAsync(order, ct);
    }
}
```

```java
// Java
public final class OrderValidator {
    public void validate(Order order) {
        if (order.getItems().isEmpty()) throw new IllegalStateException("Empty order");
    }
}

public final class PriceCalculator {
    public BigDecimal calculate(Order order) {
        BigDecimal subtotal = order.getItems().stream()
            .map(i -> i.unitPrice().multiply(BigDecimal.valueOf(i.quantity())))
            .reduce(BigDecimal.ZERO, BigDecimal::add);
        return "VIP".equals(order.getCustomerType()) ? subtotal.multiply(new BigDecimal("0.9")) : subtotal;
    }
}

public interface OrderRepository { void save(Order order); }
public interface OrderNotifier   { void orderPlaced(Order order); }

public final class OrderService {
    private final OrderValidator validator;
    private final PriceCalculator pricing;
    private final OrderRepository orders;
    private final OrderNotifier notifier;

    public OrderService(OrderValidator validator, PriceCalculator pricing,
                        OrderRepository orders, OrderNotifier notifier) {
        this.validator = validator; this.pricing = pricing; this.orders = orders; this.notifier = notifier;
    }

    public void place(Order order) {
        validator.validate(order);
        order.setTotal(pricing.calculate(order));
        orders.save(order);
        notifier.orderPlaced(order);
    }
}
```

`OrderService` vẫn "làm nhiều việc" theo nghĩa gọi bốn thứ. Nhưng nó chỉ có **một** lý do để thay đổi: **quy trình** đặt hàng thay đổi. Công thức giá đổi thì chỉ `PriceCalculator` đổi.

**Dấu hiệu vi phạm SRP:**
- Tên class chứa "And", "Manager", "Helper", "Utils", "Processor" chung chung.
- Một file có `using`/`import` cả SQL, HTTP, SMTP lẫn logic nghiệp vụ.
- Mô tả class mà phải dùng chữ "và" nhiều lần.
- Lịch sử git: class bị sửa vì những lý do không liên quan đến nhau.

**Đừng quá tay:** tách mỗi method thành một class (`OrderTotalAdder`, `OrderTotalMultiplier`…) không làm code dễ đổi hơn mà chỉ làm khó tìm code hơn. Tách theo **lý do thay đổi**, không theo số dòng.

---

### 2. O: Open/Closed Principle

> *"Software entities should be open for extension, but closed for modification."* (Bertrand Meyer, 1988)

Thêm hành vi mới bằng cách **thêm code mới** (class mới, implementation mới), không phải **sửa code cũ** đã chạy ổn và đã được test.

**❌ Vi phạm: mỗi loại giảm giá mới là một nhánh `switch`**

```csharp
// C#
public decimal ApplyDiscount(string code, decimal subtotal) => code switch
{
    "VIP10"      => subtotal * 0.9m,
    "FREESHIP"   => subtotal,                        // xử lý ở chỗ khác... (lại một switch nữa)
    "BLACKFRIDAY"=> subtotal > 500_000 ? subtotal * 0.7m : subtotal * 0.85m,
    _            => subtotal
};
```

```java
// Java
public BigDecimal applyDiscount(String code, BigDecimal subtotal) {
    return switch (code) {
        case "VIP10"       -> subtotal.multiply(new BigDecimal("0.9"));
        case "BLACKFRIDAY" -> subtotal.compareTo(new BigDecimal("500000")) > 0
                                  ? subtotal.multiply(new BigDecimal("0.7"))
                                  : subtotal.multiply(new BigDecimal("0.85"));
        default            -> subtotal;
    };
}
```

Marketing mỗi tháng nghĩ ra một chương trình mới, và mỗi lần đều phải sửa method này, test lại mọi nhánh cũ, deploy lại. `switch` trên cùng một "loại" thường bị lặp ở nhiều nơi (tính giá, hiển thị, báo cáo), nên quên sửa một chỗ là có bug.

**✅ Strategy: mỗi chính sách một class**

```
            «interface»
         IDiscountPolicy
       ┌─────────────────┐
       │ Code            │
       │ Apply(subtotal) │
       └────────┬────────┘
      ┌─────────┼──────────────┐
 PercentOff  BlackFriday   (tháng sau: BuyTwoGetOne)  ← chỉ THÊM class
```

```csharp
// C#
public interface IDiscountPolicy
{
    string Code { get; }
    decimal Apply(decimal subtotal);
}

public sealed class PercentOff(string code, decimal percent) : IDiscountPolicy
{
    public string Code => code;
    public decimal Apply(decimal subtotal) => subtotal * (1 - percent);
}

public sealed class BlackFriday : IDiscountPolicy
{
    public string Code => "BLACKFRIDAY";
    public decimal Apply(decimal subtotal) => subtotal * (subtotal > 500_000m ? 0.7m : 0.85m);
}

public sealed class DiscountService(IEnumerable<IDiscountPolicy> policies)
{
    private readonly Dictionary<string, IDiscountPolicy> _byCode = policies.ToDictionary(p => p.Code);

    public decimal Apply(string? code, decimal subtotal) =>
        code is not null && _byCode.TryGetValue(code, out var policy) ? policy.Apply(subtotal) : subtotal;
}

// Đăng ký (ASP.NET Core): thêm chương trình mới = thêm MỘT dòng, DiscountService không đổi
// services.AddSingleton<IDiscountPolicy>(new PercentOff("VIP10", 0.10m));
// services.AddSingleton<IDiscountPolicy, BlackFriday>();
```

```java
// Java
public interface DiscountPolicy {
    String code();
    BigDecimal apply(BigDecimal subtotal);
}

public record PercentOff(String code, BigDecimal percent) implements DiscountPolicy {
    public BigDecimal apply(BigDecimal subtotal) { return subtotal.multiply(BigDecimal.ONE.subtract(percent)); }
}

@Component
public class BlackFriday implements DiscountPolicy {
    public String code() { return "BLACKFRIDAY"; }
    public BigDecimal apply(BigDecimal subtotal) {
        var rate = subtotal.compareTo(new BigDecimal("500000")) > 0 ? "0.7" : "0.85";
        return subtotal.multiply(new BigDecimal(rate));
    }
}

@Service
public class DiscountService {
    private final Map<String, DiscountPolicy> byCode;

    public DiscountService(List<DiscountPolicy> policies) {        // Spring inject mọi bean implement interface
        this.byCode = policies.stream().collect(Collectors.toMap(DiscountPolicy::code, p -> p));
    }

    public BigDecimal apply(String code, BigDecimal subtotal) {
        var policy = code == null ? null : byCode.get(code);
        return policy == null ? subtotal : policy.apply(subtotal);
    }
}
```

> ☕ **So với Java:** Spring inject `List<DiscountPolicy>` (hoặc `Map<String, DiscountPolicy>` theo tên bean) cho mọi bean implement interface. ASP.NET Core làm điều tương tự bằng `IEnumerable<IDiscountPolicy>`: đăng ký nhiều implementation cho cùng interface, inject `IEnumerable<T>` sẽ nhận tất cả. Chi tiết DI ở [ASP.NET Core bài 2](../08-aspnet-core/02-dependency-injection.md).

**Các cơ chế "mở rộng không sửa" khác:** kế thừa + `virtual` (Template Method), delegate/lambda (`Func<decimal, decimal>`), **decorator** (bọc thêm hành vi: cache, log, retry quanh một service), middleware pipeline, event.

**Khi nào `switch` vẫn đúng?** Khi tập lựa chọn **đóng và ổn định**. Ví dụ trạng thái đơn hàng `Pending → Paid → Shipped → Delivered / Cancelled` hiếm khi thêm mới. Khi đó sealed hierarchy + switch pattern matching rõ ràng hơn, và compiler còn **cảnh báo khi thiếu case**:

```csharp
// C#: enum đóng → switch expression; thiếu case → warning CS8509
public static string Label(OrderStatus s) => s switch
{
    OrderStatus.Pending   => "Chờ thanh toán",
    OrderStatus.Paid      => "Đã thanh toán",
    OrderStatus.Shipped   => "Đang giao",
    OrderStatus.Delivered => "Đã giao",
    OrderStatus.Cancelled => "Đã hủy",
};
```

```java
// Java 21: sealed interface + switch pattern matching, thiếu case → LỖI biên dịch
public sealed interface Payment permits Cod, Card, EWallet {}
public record Cod() implements Payment {}
public record Card(String last4) implements Payment {}
public record EWallet(String provider) implements Payment {}

static String describe(Payment p) {
    return switch (p) {
        case Cod c      -> "Thanh toán khi nhận hàng";
        case Card c     -> "Thẻ ****" + c.last4();
        case EWallet e  -> "Ví " + e.provider();
    };
}
```

Đây là **expression problem**: polymorphism (OCP kiểu class) dễ thêm **loại mới** nhưng khó thêm **thao tác mới**; switch trên tập đóng thì ngược lại. Chọn theo chiều nào hay thay đổi hơn.

---

### 3. L: Liskov Substitution Principle

> *"Nếu S là kiểu con của T, thì object kiểu T trong chương trình có thể thay bằng object kiểu S mà không làm thay đổi tính đúng đắn của chương trình."* (Barbara Liskov, 1987)

Kế thừa không chỉ là "**is-a**" về mặt ngôn ngữ đời thường ("ebook là một cuốn sách"), mà là "**hành xử như**" theo **hợp đồng** của lớp cha. Một lớp con vi phạm LSP khi nó:

| Quy tắc | Vi phạm điển hình |
|---|---|
| Không **tăng** tiền điều kiện (precondition) | Lớp cha nhận mọi `quantity > 0`, lớp con chỉ nhận `quantity <= 5` |
| Không **giảm** hậu điều kiện (postcondition) | Lớp cha đảm bảo trả về danh sách không null, lớp con trả `null` |
| Giữ **bất biến** (invariant) của lớp cha | Lớp cha đảm bảo `Stock >= 0`, lớp con cho phép âm |
| Không ném **exception mới** mà client không lường | Override bằng `throw new NotSupportedException()` |

**❌ Vi phạm: `Ebook` kế thừa `Book` có tồn kho và vận chuyển**

```csharp
// C#
public class Book
{
    public string Title { get; init; } = "";
    public int Stock { get; protected set; }
    public virtual int WeightGrams => 400;

    public virtual void Reserve(int quantity)
    {
        if (quantity > Stock) throw new InvalidOperationException("Out of stock");
        Stock -= quantity;
    }
}

public class Ebook : Book
{
    public override int WeightGrams => throw new NotSupportedException("Ebook has no weight");
    public override void Reserve(int quantity) { /* không làm gì: ebook không có tồn kho */ }
}

// Code client viết đúng với Book, nhưng sai khi nhận Ebook:
int totalWeight = cart.Sum(b => b.WeightGrams);   // 💥 NotSupportedException khi giỏ có ebook
```

```java
// Java
public class Book {
    protected int stock;
    public int weightGrams() { return 400; }
    public void reserve(int quantity) {
        if (quantity > stock) throw new IllegalStateException("Out of stock");
        stock -= quantity;
    }
}

public class Ebook extends Book {
    @Override public int weightGrams() { throw new UnsupportedOperationException("Ebook has no weight"); }
    @Override public void reserve(int quantity) { /* no-op */ }
}

int totalWeight = cart.stream().mapToInt(Book::weightGrams).sum();   // 💥
```

Dấu hiệu nhận biết: `throw new NotSupportedException()` / `UnsupportedOperationException` trong override, override rỗng, hoặc client phải viết `if (book is Ebook)` / `instanceof` để né.

**✅ Sửa: mô hình hóa theo hành vi, không theo phân loại đời thường**

```
            «interface» IProduct         (Title, Price — cái MỌI sản phẩm đều có)
              ┌────────┴────────┐
   «interface» IShippable    «interface» IDownloadable
   (WeightGrams, Stock,      (DownloadUrl)
    Reserve)
         │                         │
     PrintedBook                 Ebook
```

```csharp
// C#
public interface IProduct      { string Title { get; } decimal Price { get; } }
public interface IShippable    : IProduct { int WeightGrams { get; } void Reserve(int quantity); }
public interface IDownloadable : IProduct { Uri DownloadUrl { get; } }

public sealed class PrintedBook(string title, decimal price, int stock) : IShippable
{
    public string Title => title;
    public decimal Price => price;
    public int Stock { get; private set; } = stock;
    public int WeightGrams => 400;
    public void Reserve(int quantity)
    {
        if (quantity > Stock) throw new InvalidOperationException("Out of stock");
        Stock -= quantity;
    }
}

public sealed class Ebook(string title, decimal price, Uri url) : IDownloadable
{
    public string Title => title;
    public decimal Price => price;
    public Uri DownloadUrl => url;
}

// Client chỉ tính cân nặng trên thứ THỰC SỰ vận chuyển được — compiler đảm bảo
int totalWeight = cart.OfType<IShippable>().Sum(p => p.WeightGrams);
```

```java
// Java
public interface Product      { String title(); BigDecimal price(); }
public interface Shippable    extends Product { int weightGrams(); void reserve(int quantity); }
public interface Downloadable extends Product { URI downloadUrl(); }

public final class PrintedBook implements Shippable { /* như trên */ }
public record Ebook(String title, BigDecimal price, URI downloadUrl) implements Downloadable {}

int totalWeight = cart.stream()
    .filter(Shippable.class::isInstance).map(Shippable.class::cast)
    .mapToInt(Shippable::weightGrams).sum();
```

**Ví dụ kinh điển ngay trong thư viện chuẩn:** `ReadOnlyCollection<T>` của .NET implement `IList<T>`, và `Collections.unmodifiableList()` của Java trả về `List<T>`. Gọi `Add`/`add` trên chúng đều ném exception. Cả hai thư viện đều chấp nhận vi phạm LSP này vì lý do lịch sử. .NET về sau bổ sung `IReadOnlyList<T>`/`IReadOnlyCollection<T>` để có kiểu "chỉ đọc" đúng nghĩa (xem [bài 7](07-collections.md)). Bài học: khi thiết kế API của mình, trả về `IReadOnlyList<T>` nếu client không được sửa.

```csharp
IList<string> titles = new List<string> { "Clean Code" }.AsReadOnly();
titles.Add("Refactoring");             // 💥 NotSupportedException lúc runtime: compile vẫn qua

IReadOnlyList<string> safe = new List<string> { "Clean Code" };
// safe.Add(...)                       // ✅ không compile được: lỗi lộ ra sớm
```

**LSP và `record`/`equals`:** lớp con thêm field mà không xử lý đúng `Equals` có thể phá tính đối xứng (`a.Equals(b) != b.Equals(a)`). C# `record` giải quyết bằng `EqualityContract`; Java `record` là `final` nên không gặp vấn đề này.

---

### 4. I: Interface Segregation Principle

> *"Clients should not be forced to depend upon interfaces that they do not use."*

**❌ Vi phạm: interface "béo"**

```csharp
// C#
public interface IBookRepository
{
    Task<Book?> GetByIdAsync(int id);
    Task<IReadOnlyList<Book>> SearchAsync(string keyword);
    Task AddAsync(Book book);
    Task UpdateAsync(Book book);
    Task DeleteAsync(int id);
    Task<int> BulkImportAsync(Stream csv);
    Task<SalesReport> GetMonthlyReportAsync(int year, int month);
    Task RebuildSearchIndexAsync();
}
```

```java
// Java
public interface BookRepository {
    Optional<Book> findById(long id);
    List<Book> search(String keyword);
    void add(Book book);
    void update(Book book);
    void delete(long id);
    int bulkImport(InputStream csv);
    SalesReport monthlyReport(int year, int month);
    void rebuildSearchIndex();
}
```

Hậu quả:
- Trang chi tiết sách chỉ cần `GetByIdAsync`, nhưng phụ thuộc vào cả báo cáo và import. Thêm một method vào interface thì **mọi** implementation (kể cả fake trong test) phải sửa theo.
- Muốn có một implementation đọc từ cache hoặc từ read-replica thì phải "implement" cả `DeleteAsync` bằng `throw`. Đó chính là vi phạm LSP ở mục 3.
- Mock trong unit test phải dựng cả interface 8 method.

**✅ Tách theo nhu cầu của client (role interface)**

```
   BookDetailsPage ──► IBookReader      (GetById, Search)
   AdminBookPage   ──► IBookWriter      (Add, Update, Delete)
   ImportJob       ──► IBookImporter    (BulkImport)
   ReportPage      ──► ISalesReports    (GetMonthlyReport)

   EfBookRepository : IBookReader, IBookWriter, IBookImporter   ← một class vẫn có thể implement nhiều
   CachedBookReader : IBookReader                               ← chỉ cần đọc, không phải giả vờ ghi
```

```csharp
// C#
public interface IBookReader
{
    Task<Book?> GetByIdAsync(int id, CancellationToken ct = default);
    Task<IReadOnlyList<Book>> SearchAsync(string keyword, CancellationToken ct = default);
}

public interface IBookWriter
{
    Task AddAsync(Book book, CancellationToken ct = default);
    Task UpdateAsync(Book book, CancellationToken ct = default);
    Task DeleteAsync(int id, CancellationToken ct = default);
}

public sealed class EfBookRepository(BookstoreDbContext db) : IBookReader, IBookWriter { /* ... */ }

// DI: cùng MỘT instance phục vụ hai interface trong một scope
// services.AddScoped<EfBookRepository>();
// services.AddScoped<IBookReader>(sp => sp.GetRequiredService<EfBookRepository>());
// services.AddScoped<IBookWriter>(sp => sp.GetRequiredService<EfBookRepository>());
```

```java
// Java
public interface BookReader {
    Optional<Book> findById(long id);
    List<Book> search(String keyword);
}

public interface BookWriter {
    void add(Book book);
    void update(Book book);
    void delete(long id);
}

@Repository
public class JpaBookRepository implements BookReader, BookWriter { /* ... */ }
// Spring: inject BookReader ở chỗ chỉ cần đọc; bean JpaBookRepository thỏa mãn cả hai kiểu
```

**ISP trong thư viện chuẩn:**
- .NET: `IEnumerable<T>` (chỉ duyệt) ⊂ `IReadOnlyCollection<T>` (+ `Count`) ⊂ `IReadOnlyList<T>` (+ indexer); `IDisposable`, `IAsyncDisposable` chỉ một method. Method nhận tham số nên đòi kiểu **hẹp nhất** đủ dùng: nhận `IEnumerable<Book>` thay vì `List<Book>`.
- Java: `Iterable`, `Comparable`, `AutoCloseable`, `Runnable` đều là interface một method.

**Đừng quá tay:** một interface cho mỗi method (`IBookGetter`, `IBookSearcher`…) làm DI rối và khó đọc. Tách khi có **client thực sự khác nhau** dùng các phần khác nhau.

---

### 5. D: Dependency Inversion Principle

> *"High-level modules should not depend on low-level modules. Both should depend on abstractions. Abstractions should not depend on details. Details should depend on abstractions."*

**Cấp cao** là chính sách nghiệp vụ (đặt hàng, tính giá). **Cấp thấp** là chi tiết kỹ thuật (PostgreSQL, SMTP, HTTP). Không có DIP, mũi tên phụ thuộc đi từ nghiệp vụ xuống hạ tầng. Đổi nhà cung cấp email thì phải sửa code đặt hàng.

```
 ❌ Không có DIP                              ✅ Có DIP
                                              ┌─────────────── tầng nghiệp vụ ───────────────┐
 OrderService ──────► SmtpEmailSender         │ OrderService ──────► «interface» IEmailSender │
   (cấp cao)            (cấp thấp)            └──────────────────────────────▲───────────────┘
                                                                             │ implement
                                              ┌──────────── tầng hạ tầng ────┴───────────────┐
                                              │ SmtpEmailSender      SendGridEmailSender     │
                                              └───────────────────────────────────────────────┘
```

Điểm mấu chốt là chữ "**inversion**": interface `IEmailSender` **thuộc về** tầng nghiệp vụ, được định nghĩa theo nhu cầu của `OrderService` ("gửi email xác nhận đơn"), không phải theo API của SMTP. Hạ tầng phụ thuộc ngược lên nghiệp vụ để implement nó.

**❌ Vi phạm**

```csharp
// C#
public class OrderService
{
    private readonly SmtpEmailSender _email = new("smtp.bookstore.vn", 587);   // new trực tiếp lớp cụ thể
    private readonly BookstoreDbContext _db = new();

    public async Task PlaceAsync(Order order)
    {
        _db.Orders.Add(order);
        await _db.SaveChangesAsync();
        await _email.SendAsync(order.CustomerEmail, "Đặt hàng thành công", "...");
    }
}
```

```java
// Java
public class OrderService {
    private final SmtpEmailSender email = new SmtpEmailSender("smtp.bookstore.vn", 587);
    private final OrderDao dao = new OrderDao(DataSourceHolder.get());   // static, toàn cục

    public void place(Order order) {
        dao.insert(order);
        email.send(order.getCustomerEmail(), "Đặt hàng thành công", "...");
    }
}
```

- Không test được `PlaceAsync` mà không có SMTP server và database thật.
- Đổi sang SendGrid thì phải sửa `OrderService`.
- Cấu hình (host, port) bị chôn trong code nghiệp vụ.

**✅ Tuân thủ DIP + Dependency Injection**

```csharp
// C#: tầng nghiệp vụ định nghĩa abstraction theo nhu cầu của nó
public interface IEmailSender
{
    Task SendAsync(string to, string subject, string body, CancellationToken ct = default);
}

public interface IOrderRepository
{
    Task AddAsync(Order order, CancellationToken ct = default);
}

public sealed class OrderService(IOrderRepository orders, IEmailSender email)
{
    public async Task PlaceAsync(Order order, CancellationToken ct = default)
    {
        await orders.AddAsync(order, ct);
        await email.SendAsync(order.CustomerEmail, "Đặt hàng thành công", "...", ct);
    }
}

// Tầng hạ tầng implement
public sealed class SmtpEmailSender(IOptions<SmtpOptions> options) : IEmailSender { /* MailKit ... */ }

// Composition root (Program.cs) là nơi DUY NHẤT biết lớp cụ thể
// builder.Services.AddScoped<IOrderRepository, EfOrderRepository>();
// builder.Services.AddSingleton<IEmailSender, SmtpEmailSender>();
```

```java
// Java
public interface EmailSender { void send(String to, String subject, String body); }
public interface OrderRepository { void add(Order order); }

@Service
public class OrderService {
    private final OrderRepository orders;
    private final EmailSender email;

    public OrderService(OrderRepository orders, EmailSender email) {   // constructor injection
        this.orders = orders;
        this.email = email;
    }

    public void place(Order order) {
        orders.add(order);
        email.send(order.getCustomerEmail(), "Đặt hàng thành công", "...");
    }
}

@Component
public class SmtpEmailSender implements EmailSender { /* JavaMailSender ... */ }
```

Unit test giờ chỉ cần fake:

```csharp
// C# (xUnit)
public sealed class FakeEmailSender : IEmailSender
{
    public List<string> SentTo { get; } = [];
    public Task SendAsync(string to, string subject, string body, CancellationToken ct = default)
    {
        SentTo.Add(to);
        return Task.CompletedTask;
    }
}

[Fact]
public async Task PlaceAsync_sends_confirmation_email()
{
    var email = new FakeEmailSender();
    var service = new OrderService(new InMemoryOrderRepository(), email);

    await service.PlaceAsync(new Order { CustomerEmail = "an@example.com" });

    Assert.Equal("an@example.com", Assert.Single(email.SentTo));
}
```

```java
// Java (JUnit 5)
class FakeEmailSender implements EmailSender {
    final List<String> sentTo = new ArrayList<>();
    public void send(String to, String subject, String body) { sentTo.add(to); }
}

@Test
void placeSendsConfirmationEmail() {
    var email = new FakeEmailSender();
    var service = new OrderService(new InMemoryOrderRepository(), email);

    service.place(new Order("an@example.com"));

    assertEquals(List.of("an@example.com"), email.sentTo);
}
```

**DIP, DI và IoC: ba khái niệm khác nhau**

| | Là gì | Ví dụ |
|---|---|---|
| **DIP** (nguyên lý) | Hướng phụ thuộc: cả hai tầng phụ thuộc abstraction | `OrderService` → `IEmailSender` ← `SmtpEmailSender` |
| **DI** (kỹ thuật) | Đưa dependency vào từ bên ngoài (constructor, property, tham số) | `new OrderService(repo, email)` |
| **IoC container** (công cụ) | Tự động tạo và nối dependency | ASP.NET Core `IServiceCollection`, Spring `ApplicationContext` |

Có thể dùng DI mà **không** tuân thủ DIP: inject thẳng `SmtpEmailSender` (lớp cụ thể). Cũng có thể tuân thủ DIP mà **không** cần container: tự `new` ở `Main`. Container chỉ là công cụ cho tiện.

> ☕ **So với Java:** trong Spring, constructor injection là chuẩn và `@Autowired` trên field bị khuyến cáo tránh. ASP.NET Core **chỉ hỗ trợ** constructor injection (và tham số của Minimal API endpoint), không có field injection. Primary constructor C# 12 (`class OrderService(IEmailSender email)`) làm constructor injection gọn như Lombok `@RequiredArgsConstructor`.

**Đừng quá tay:**
- Không cần interface cho **mọi** class. `PriceCalculator` là logic thuần, không có I/O, test trực tiếp được; tạo `IPriceCalculator` chỉ có một implementation là thêm thủ tục mà không thêm giá trị.
- Interface nên có khi: ranh giới với **hạ tầng** (DB, HTTP, email, file, thời gian `TimeProvider`/`Clock`), cần **nhiều implementation**, hoặc cần **thay thế trong test**.

---

### 6. Kết hợp cả năm: refactor `CheckoutService`

```
 TRƯỚC: CheckoutService (500 dòng)
   ├─ validate giỏ hàng
   ├─ switch giảm giá theo mã (12 nhánh)           ← vi phạm O
   ├─ if (book is Ebook) bỏ qua phí ship            ← dấu hiệu vi phạm L
   ├─ new HttpClient() gọi API phí ship            ← vi phạm D
   ├─ new NpgsqlConnection(...) INSERT             ← vi phạm D, S
   └─ new SmtpClient(...) gửi mail                 ← vi phạm D, S
   phụ thuộc IBookRepository 20 method              ← vi phạm I

 SAU:
   CheckoutService ─┬─► CartValidator                         (S)
                    ├─► DiscountService ─► IDiscountPolicy[]   (O)
                    ├─► IShippingFeeCalculator(IShippable[])   (L: chỉ hàng vật lý mới có phí ship)
                    ├─► IBookReader                            (I)
                    ├─► IOrderRepository                       (D)
                    └─► IOrderNotifier                         (D)
```

Một thay đổi thực tế để kiểm tra thiết kế: *"Thêm chương trình giảm 20% cho sinh viên, và gửi thêm thông báo Zalo khi đặt hàng."*
- Trước: sửa `CheckoutService` ở hai chỗ, test lại toàn bộ 500 dòng.
- Sau: thêm class `StudentDiscount : IDiscountPolicy`, thêm class `ZaloNotifier : IOrderNotifier` (hoặc composite gửi cả email lẫn Zalo), đăng ký trong DI. `CheckoutService` **không đổi một dòng**.

---

### 7. Khi nào SOLID trở thành over-engineering?

SOLID là **heuristic để giảm chi phí thay đổi**, không phải luật. Áp dụng máy móc sinh ra code "enterprise" khó đọc:

| Triệu chứng over-engineering | Nguyên tắc đối trọng |
|---|---|
| `IOrderService` / `OrderService` cho mọi class, chỉ có một implementation | **YAGNI**: You Aren't Gonna Need It |
| 6 tầng gián tiếp để cộng hai số | **KISS**: Keep It Simple |
| Strategy cho thứ chưa từng thay đổi | Rule of Three: tách khi thấy lặp/đổi **lần thứ ba** |
| Mỗi class 5 dòng, phải mở 12 file để hiểu một luồng | Cohesion: thứ thay đổi cùng nhau nên nằm cùng nhau |

Cách làm thực tế: viết code đơn giản trước. Khi một thay đổi **thực sự** đến và bạn thấy đau (sửa nhiều chỗ, khó test), hãy dùng SOLID để refactor đúng chỗ đau. Test tự động là thứ cho phép refactor an toàn.

---

## 🛠️ SOLID trong BookstoreApi (giai đoạn C#-2)

Khi học [ASP.NET Core](../08-aspnet-core/ROADMAP.md), bạn sẽ gặp lại từng nguyên lý trong project thật:

| Nguyên lý | Ở đâu trong BookstoreApi |
|---|---|
| **S** | Feature folder: `BookService` lo dữ liệu sách, `BookEndpoints` lo HTTP, validator riêng ([bài 3](../08-aspnet-core/03-web-api.md), [bài 4](../08-aspnet-core/04-validation.md)); `GlobalExceptionHandler` lo việc map lỗi thành ProblemDetails ([bài 5](../08-aspnet-core/05-error-handling.md)) |
| **O** | `CachedBookService` là **decorator** thêm cache mà không sửa `BookService` ([bài 9](../08-aspnet-core/09-caching-rate-limit.md)); middleware và endpoint filter thêm hành vi vào pipeline |
| **L** | `InMemoryBookService` (bài 2) và `BookService` dùng EF Core (bài 6) cùng thay được cho `IBookService` mà endpoint không cần đổi |
| **I** | Endpoint chỉ phụ thuộc `IBookService`, không phụ thuộc `DbContext`; báo cáo Dapper là `SalesReportQuery` riêng ([bài 7](../08-aspnet-core/07-data-access-advanced.md)) |
| **D** | `IShippingClient` ([bài 10](../08-aspnet-core/10-httpclient-resilience.md)), `IEmailSender`, `IFileStorage` ([bài 12](../08-aspnet-core/12-files-email.md)), `TimeProvider`: nghiệp vụ không biết HTTP, SMTP, S3 hay đồng hồ hệ thống; `Program.cs` là composition root |

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Vì sao sai | Cách đúng |
|---|---|---|
| Hiểu SRP là "class chỉ có một method" | Tách vụn, mất cohesion | Tách theo **lý do thay đổi / actor** |
| Hiểu OCP là "không bao giờ sửa code cũ" | Sửa bug, đổi yêu cầu cốt lõi vẫn phải sửa | OCP áp dụng cho **điểm hay biến đổi**; tạo điểm mở rộng khi đã thấy biến đổi |
| Kế thừa vì "trông giống" (Ebook *là* Book) | Vi phạm LSP, override bằng `throw` | Kế thừa theo **hành vi/hợp đồng**; ưu tiên composition và interface nhỏ |
| `throw new NotSupportedException()` trong implementation | Dấu hiệu interface quá béo hoặc kế thừa sai | Tách interface (ISP) hoặc đổi mô hình (LSP) |
| Interface do tầng hạ tầng định nghĩa (`ISmtpClient` với `Connect`, `Authenticate`) | Nghiệp vụ vẫn bị dính chi tiết SMTP | Interface theo nhu cầu nghiệp vụ (`IOrderNotifier.OrderPlacedAsync`) |
| Interface cho mọi class "cho chuẩn" | Thêm thủ tục, không thêm giá trị | Interface ở ranh giới I/O hoặc khi có nhiều implementation |
| Service Locator (`serviceProvider.GetService<T>()` rải trong code) | Ẩn dependency, khó test | Constructor injection; chỉ resolve ở composition root |
| Dùng `static` / singleton toàn cục cho DB, clock, config | Không thay được trong test, vi phạm DIP | Inject `DbContext`, `TimeProvider`/`Clock`, `IOptions<T>` |

---

## 💼 Câu hỏi phỏng vấn

**1. "Single Responsibility" có nghĩa là một class chỉ làm một việc không?**
<details><summary>Đáp án</summary>

Không hẳn. Định nghĩa của Robert C. Martin là "một module chỉ chịu trách nhiệm trước **một actor**", tức chỉ có một lý do để thay đổi. `OrderService` có thể gọi validator, tính giá, lưu và gửi thông báo, nhưng nếu nó chỉ thay đổi khi **quy trình đặt hàng** thay đổi thì vẫn đúng SRP. Ngược lại, một class nhỏ chứa cả công thức giá (kế toán quyết định) và định dạng email (marketing quyết định) vi phạm SRP dù chỉ 30 dòng.
</details>

**2. Cho ví dụ vi phạm OCP và cách sửa. Có phải mọi `switch` đều vi phạm OCP?**
<details><summary>Đáp án</summary>

Ví dụ: `switch (discountCode)` có thêm nhánh mỗi khi marketing ra chương trình mới. Sửa bằng Strategy: `IDiscountPolicy` với mỗi chương trình một class, inject `IEnumerable<IDiscountPolicy>`, thêm chương trình = thêm class + đăng ký DI. Không phải mọi `switch` đều xấu: với tập giá trị **đóng và ổn định** (trạng thái đơn hàng, sealed hierarchy), switch expression / pattern matching rõ ràng hơn và compiler kiểm tra thiếu case. OCP đáng áp dụng ở chiều **hay biến đổi** của hệ thống.
</details>

**3. Giải thích LSP bằng một ví dụ thực tế. Làm sao phát hiện vi phạm?**
<details><summary>Đáp án</summary>

`Ebook : Book` mà override `WeightGrams` bằng `throw NotSupportedException` thì code tính phí ship viết đúng cho `Book` sẽ crash khi giỏ có ebook. Ví dụ trong thư viện chuẩn: `ReadOnlyCollection<T>` implement `IList<T>` nhưng `Add` ném exception; Java `Collections.unmodifiableList` cũng vậy. Dấu hiệu: override ném `NotSupported`/`UnsupportedOperation`, override rỗng, client phải kiểm tra `is`/`instanceof` để né, lớp con siết precondition hoặc nới postcondition. Sửa bằng cách mô hình hóa theo hành vi (`IShippable`, `IDownloadable`) thay vì theo phân loại đời thường.
</details>

**4. ISP và SRP khác nhau thế nào?**
<details><summary>Đáp án</summary>

SRP nhìn từ phía **implementation**: một class có bao nhiêu lý do để thay đổi. ISP nhìn từ phía **client**: client có bị ép phụ thuộc vào method nó không dùng không. Một class có thể đúng SRP (chỉ lo truy cập sách) nhưng expose một interface béo khiến trang chi tiết sách phụ thuộc cả import CSV. Cách sửa của ISP là tách interface theo vai trò (`IBookReader`, `IBookWriter`), và cùng một class vẫn implement được nhiều interface.
</details>

**5. Phân biệt Dependency Inversion, Dependency Injection và IoC container.**
<details><summary>Đáp án</summary>

DIP là **nguyên lý thiết kế** về hướng phụ thuộc: nghiệp vụ và hạ tầng cùng phụ thuộc abstraction, và abstraction thuộc về phía nghiệp vụ. DI là **kỹ thuật**: dependency được truyền vào từ bên ngoài (thường qua constructor) thay vì tự `new`. IoC container (ASP.NET Core DI, Spring) là **công cụ** tự động tạo và nối các dependency. Có thể dùng DI mà vẫn vi phạm DIP (inject lớp cụ thể `SmtpEmailSender`), và có thể theo DIP mà không cần container (tự nối trong `Main`).
</details>

**6. Có nên tạo interface cho mọi service không?**
<details><summary>Đáp án</summary>

Không. Interface có giá trị khi: ở ranh giới với hạ tầng/I/O (DB, HTTP, email, file, thời gian) để thay được trong test và đổi được nhà cung cấp; khi có hoặc chắc chắn sẽ có nhiều implementation; khi cần decorator. Logic thuần không I/O (tính giá, validate) test trực tiếp được, thêm interface chỉ có một implementation là thủ tục thừa (YAGNI). Có thể trích interface sau khi thật sự cần, IDE làm việc đó trong vài giây.
</details>

**7. Trong ASP.NET Core / Spring Boot, bạn thấy SOLID ở những đâu trong chính framework?**
<details><summary>Đáp án</summary>

OCP: middleware pipeline / servlet filter, endpoint filter, `IExceptionHandler`, `DelegatingHandler` cho HttpClient: thêm hành vi bằng cách thêm thành phần, không sửa framework. DIP: framework định nghĩa abstraction (`ILogger<T>`, `IDistributedCache`, `IOptions<T>`; `DataSource`, `CacheManager` bên Spring), app và nhà cung cấp implement. ISP: `IReadOnlyList<T>`, `IHostedService` chỉ 2 method, `IDisposable` 1 method. LSP: mọi `ILogger` provider (console, Serilog, OpenTelemetry) thay thế được cho nhau.
</details>

---

## 🏋️ Bài tập

Làm bằng C# hoặc Java (hoặc cả hai để so sánh).

**Cơ bản**
1. Cho class `InvoicePrinter` vừa tính thuế VAT, vừa định dạng HTML, vừa ghi file PDF. Liệt kê các actor và tách thành các class theo SRP.
2. Viết `IShippingFeePolicy` với ba implementation: nội thành (cố định 20.000đ), liên tỉnh (theo cân nặng), miễn phí cho đơn trên 500.000đ. Thêm policy thứ tư mà không sửa code chọn policy.

**Trung bình**
3. Cho hierarchy `Account` → `SavingsAccount` với `Withdraw` ném exception nếu chưa đến kỳ hạn. Chỉ ra vi phạm LSP và thiết kế lại (gợi ý: tách khả năng rút tiền thành interface riêng).
4. Tách interface `IBookRepository` 8 method ở mục 4 thành các role interface. Viết `CachedBookReader : IBookReader` dạng decorator bọc `EfBookRepository`, kèm cấu hình DI (C#) hoặc `@Primary`/`@Qualifier` (Spring).
5. Refactor `OrderService` dùng `DateTime.Now` để kiểm tra "không cho đặt hàng sau 23:00" sao cho test được mà không phải chờ đến 23:00 (C#: `TimeProvider` + `FakeTimeProvider`; Java: `java.time.Clock`).

**Nâng cao**
6. Viết `CheckoutService` "TRƯỚC" ở mục 6 (một class 150–200 dòng) rồi refactor từng bước sang "SAU". Mỗi bước một commit, kèm unit test chứng minh hành vi không đổi.
7. Tìm trong một project thật (công ty hoặc mã nguồn mở) một ví dụ vi phạm mỗi nguyên lý SOLID. Với mỗi ví dụ, đánh giá: có **nên** sửa không, chi phí và lợi ích là gì. Viết 1–2 đoạn cho mỗi ví dụ.

---

## 🔗 Tài liệu tham khảo

- Robert C. Martin: *Clean Architecture* (2017), phần III "Design Principles"; *Agile Software Development, Principles, Patterns, and Practices* (2002)
- Barbara Liskov & Jeannette Wing: *A Behavioral Notion of Subtyping* (1994)
- [Architectural principles (.NET)](https://learn.microsoft.com/dotnet/architecture/modern-web-apps-azure/architectural-principles)
- [Dependency injection guidelines (.NET)](https://learn.microsoft.com/dotnet/core/extensions/dependency-injection-guidelines)
- [Baeldung: SOLID Principles in Java](https://www.baeldung.com/solid-principles)
- Liên quan trong repo: [C# bài 3: OOP](03-oop.md) · [Java bài 2: OOP](../01-java-core/02-oop.md) · [ASP.NET Core bài 2: Dependency Injection](../08-aspnet-core/02-dependency-injection.md) · [Spring Core](../02-spring-boot/01-spring-core.md)
