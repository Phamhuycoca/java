# Bài 3: OOP — Lập trình hướng đối tượng trong C# ⭐

> Giai đoạn C#-1: C# Core · [← Bài trước](02-syntax-types.md) · [Roadmap](ROADMAP.md) · [Bài sau →](03b-solid.md)

## 🎯 Mục tiêu

- Viết class đúng phong cách C# hiện đại: **property** (auto, `init`, `required`, computed), constructor, **primary constructor** (C# 12+), object initializer.
- Dùng đúng **access modifier**, đặc biệt `internal`, `protected internal`, `private protected`.
- Nắm cơ chế kế thừa: `base`, `virtual`/`override`/`sealed`, **`new` (method hiding)**, `abstract`; hiểu vì sao method C# **mặc định không virtual**.
- Thiết kế bằng **interface** (kể cả default interface method), chọn đúng giữa interface và abstract class.
- Dùng `static class`, **extension method** và extension members (C# 14+).
- Áp dụng **SOLID** cơ bản và "composition over inheritance" trong miền bookstore.

---

## 🧰 Chuẩn bị

- [Bài 2: Cú pháp & hệ thống kiểu](02-syntax-types.md), đặc biệt phần value type vs reference type.
- Nếu đã học [OOP trong Java](../01-java-core/02-oop.md): 4 trụ cột OOP giống hệt, bài này tập trung vào **cách C# hiện thực** chúng.

---

## 📚 Lý thuyết

### 1. Class, object và 4 trụ cột

**Class** là bản thiết kế mô tả trạng thái (field/property) và hành vi (method). **Object** là thực thể tạo từ class bằng `new`, nằm trên heap.

| Trụ cột | Ý tưởng | Trong C# |
|---|---|---|
| **Encapsulation** | Ẩn trạng thái, chỉ cho thay đổi qua hành vi có kiểm soát | `private` field, property với setter hạn chế |
| **Inheritance** | Tái sử dụng và mở rộng (is-a) | `class Ebook : Book`, `base` |
| **Polymorphism** | Cùng lời gọi, hành vi theo kiểu thật | `virtual`/`override`, interface |
| **Abstraction** | Phơi bày hợp đồng, ẩn cài đặt | `interface`, `abstract class` |

```
          class Book (blueprint)
        ┌─────────────────────────┐
        │ Title, Price, Stock     │  ← property
        │ Sell(qty), Restock(qty) │  ← method
        └───────────┬─────────────┘
           new      │      new
      ┌─────────────┴─────────────┐
      ▼                           ▼
┌────────────────────┐   ┌────────────────────┐
│ Title="Clean Code" │   │ Title="Refactoring"│
│ Price=350000       │   │ Price=420000       │
│ Stock=12           │   │ Stock=0            │
└────────────────────┘   └────────────────────┘
```

---

### 2. Field và Property

Trong C#, dữ liệu công khai của object được phơi bày qua **property**, không phải field public hay cặp `getX()/setX()`. Property trông như field khi dùng nhưng thực chất là cặp method `get`/`set`.

```csharp
namespace Bookstore.Domain;

public class Book
{
    private int _stock;                             // field: luôn private

    public Guid Id { get; } = Guid.NewGuid();      // get-only auto-property: chỉ gán trong constructor/initializer
    public string Title { get; set; } = "";         // auto-property đọc/ghi
    public decimal Price { get; private set; }      // ngoài class chỉ đọc

    public int Stock                                // property có backing field tự viết: để validate
    {
        get => _stock;
        set
        {
            ArgumentOutOfRangeException.ThrowIfNegative(value);
            _stock = value;
        }
    }

    public bool InStock => Stock > 0;               // computed property (expression-bodied), không lưu trữ

    public void ChangePrice(decimal newPrice)        // hành vi có nghĩa thay vì setter tùy tiện
    {
        ArgumentOutOfRangeException.ThrowIfNegativeOrZero(newPrice);
        Price = newPrice;
    }
}
```

```csharp
var book = new Book { Title = "Clean Code", Stock = 5 };   // object initializer: gọi setter sau constructor
book.ChangePrice(350_000m);
// book.Price = 0;                    // ❌ lỗi biên dịch: setter là private
Console.WriteLine($"{book.Title} {book.Price:N0} in stock: {book.InStock}");
```

**`init` và `required`** — dành cho object chỉ gán một lần khi tạo (DTO, config, value object):

```csharp
public class Author
{
    public required string Name { get; init; }      // required (C# 11+): bắt buộc gán khi khởi tạo
    public string? Bio { get; init; }               // init (C# 9+): chỉ gán trong object initializer/constructor
    public DateOnly? BirthDate { get; init; }
}
```

```csharp
var author = new Author { Name = "Robert C. Martin" };   // ✅
// var a2 = new Author { Bio = "..." };                  // ❌ CS9035: thiếu Name
// author.Name = "Uncle Bob";                            // ❌ init-only
```

**Từ khóa `field` (C# 14+)** — thêm logic vào property mà không cần tự khai báo backing field:

```csharp
public class Book
{
    public string Title
    {
        get;
        set => field = string.IsNullOrWhiteSpace(value)
            ? throw new ArgumentException("Title is required", nameof(value))
            : value.Trim();
    } = "";
}
```

| Dạng property | Cú pháp | Dùng khi |
|---|---|---|
| Auto read/write | `{ get; set; }` | DTO đơn giản, entity EF Core |
| Get-only | `{ get; }` | Gán một lần trong constructor |
| Private setter | `{ get; private set; }` | Chỉ class tự thay đổi qua method |
| Init-only | `{ get; init; }` | Bất biến sau khi tạo, vẫn dùng object initializer |
| Required | `required ... { get; init; }` | Bắt buộc phải gán khi tạo |
| Computed | `=> biểu thức` | Giá trị suy ra từ property khác |

> ☕ **So với Java:** C# không viết `getTitle()/setTitle()`; property là tính năng ngôn ngữ, gọi `book.Title`. Thư viện (EF Core, System.Text.Json, model binding ASP.NET Core) đều làm việc với property, **không** với field public. Lombok `@Getter/@Setter` là không cần thiết.

---

### 3. Constructor

```csharp
public class Order
{
    private readonly List<OrderLine> _lines = [];

    public string Code { get; }
    public string CustomerEmail { get; }
    public DateTimeOffset CreatedAt { get; }
    public IReadOnlyList<OrderLine> Lines => _lines;
    public decimal Total => _lines.Sum(l => l.UnitPrice * l.Quantity);

    public Order(string code, string customerEmail, DateTimeOffset createdAt)
    {
        ArgumentException.ThrowIfNullOrWhiteSpace(code);
        Code = code;
        CustomerEmail = customerEmail;
        CreatedAt = createdAt;
    }

    public Order(string code, string customerEmail)
        : this(code, customerEmail, DateTimeOffset.UtcNow)     // constructor chaining
    { }

    public void AddLine(string isbn, decimal unitPrice, int quantity)
    {
        ArgumentOutOfRangeException.ThrowIfNegativeOrZero(quantity);
        _lines.Add(new OrderLine(isbn, unitPrice, quantity));
    }
}

public record OrderLine(string Isbn, decimal UnitPrice, int Quantity);   // record: bài 4
```

- Không khai báo constructor nào → compiler sinh constructor không tham số.
- Gọi constructor khác cùng class bằng `: this(...)`, của lớp cha bằng `: base(...)`, đặt **trước** thân constructor.
- Có thể kết hợp constructor + object initializer: `new Order("A1", "x@y.z") { ... }`.

**Primary constructor (C# 12+)** — tham số khai báo ngay trên dòng class, dùng được trong toàn bộ thân class. Rất hợp với class nhận dependency (service):

```csharp
public interface IBookRepository
{
    Book? FindByIsbn(string isbn);
}

public interface INotifier
{
    void Send(string to, string message);
}

public class OrderService(IBookRepository books, INotifier notifier)
{
    public void Place(Order order)
    {
        foreach (var line in order.Lines)
        {
            var book = books.FindByIsbn(line.Isbn)
                ?? throw new InvalidOperationException($"Book {line.Isbn} not found");
            book.Stock -= line.Quantity;
        }
        notifier.Send(order.CustomerEmail, $"Order {order.Code} placed");
    }
}
```

Những điều cần biết về primary constructor của **class**:

1. Tham số **không** tự trở thành property public (khác `record`). Muốn phơi bày, khai báo property: `public string Name { get; } = name;`
2. Tham số được compiler "capture" thành field ẩn và **có thể bị gán lại** (không readonly). Nếu cần readonly, gán vào field `private readonly IBookRepository _books = books;`
3. Mọi constructor khác phải gọi về primary constructor bằng `: this(...)`.
4. Đừng vừa capture tham số vừa gán nó vào property (compiler cảnh báo CS9124): sẽ có hai bản lưu trữ dễ lệch nhau.

> ☕ **So với Java:** primary constructor giống tham số của Java `record` nhưng dùng được cho class thường và không sinh accessor. Thay thế phần lớn nhu cầu `@RequiredArgsConstructor` của Lombok.

---

### 4. Access modifier

| Modifier | Cùng class | Class con (cùng assembly) | Cùng assembly | Class con (assembly khác) | Mọi nơi |
|---|:-:|:-:|:-:|:-:|:-:|
| `private` | ✅ | ❌ | ❌ | ❌ | ❌ |
| `private protected` | ✅ | ✅ | ❌ | ❌ | ❌ |
| `protected` | ✅ | ✅ | ❌ | ✅ | ❌ |
| `internal` | ✅ | ✅ | ✅ | ❌ | ❌ |
| `protected internal` | ✅ | ✅ | ✅ | ✅ | ❌ |
| `public` | ✅ | ✅ | ✅ | ✅ | ✅ |

- `file` (C# 11+): type chỉ thấy trong **file** khai báo, hữu ích cho helper và source generator.
- Mặc định: **member** của class là `private`; **type** top-level là `internal`.
- **Assembly** = một project (`.dll`). `internal` là công cụ chính để ẩn chi tiết cài đặt khỏi project khác. Muốn project test thấy được: `<InternalsVisibleTo Include="Bookstore.Tests" />` trong `.csproj`.

> ☕ **So với Java:** Java có *package-private* (theo package); C# không có khái niệm tương đương theo namespace mà dùng `internal` (theo assembly). `protected` của C# **không** cho class cùng namespace truy cập như Java.

---

### 5. Kế thừa: `base`, `virtual`, `override`, `sealed`

C# chỉ cho **đơn kế thừa class**, nhưng implement được nhiều interface. Mọi class ngầm kế thừa `object`.

```csharp
public abstract class Product(string sku, string name, decimal basePrice)
{
    public string Sku { get; } = sku;
    public string Name { get; } = name;
    public decimal BasePrice { get; } = basePrice;

    public virtual decimal ShippingFee => 30_000m;          // virtual: cho phép override
    public abstract string Category { get; }                // abstract: bắt buộc override

    public decimal FinalPrice() => BasePrice + ShippingFee; // không virtual: không override được

    public override string ToString() => $"[{Category}] {Name} - {FinalPrice():N0} đ";
}

public class PrintedBook(string sku, string name, decimal basePrice, int pages)
    : Product(sku, name, basePrice)                         // gọi constructor cha
{
    public int Pages { get; } = pages;
    public override string Category => "Sách in";
    public override decimal ShippingFee => Pages > 500 ? 45_000m : base.ShippingFee;   // base: gọi bản của cha
}

public sealed class Ebook(string sku, string name, decimal basePrice)   // sealed: không ai kế thừa được nữa
    : Product(sku, name, basePrice)
{
    public override string Category => "Ebook";
    public sealed override decimal ShippingFee => 0m;      // sealed override: chặn override tiếp
}
```

```csharp
List<Product> cart =
[
    new PrintedBook("B01", "Clean Architecture", 380_000m, 432),
    new PrintedBook("B02", "CLRS", 1_200_000m, 1312),
    new Ebook("E01", "C# in Depth (PDF)", 250_000m),
];

foreach (var p in cart)
    Console.WriteLine(p);          // polymorphism: ToString/ShippingFee theo kiểu thật
// [Sách in] Clean Architecture - 410,000 đ
// [Sách in] CLRS - 1,245,000 đ
// [Ebook] C# in Depth (PDF) - 250,000 đ
```

```
                object
                  ▲
          Product (abstract)
           ▲              ▲
     PrintedBook     Ebook (sealed)
```

**Method mặc định KHÔNG virtual.** Muốn cho override phải ghi `virtual` ở lớp cha và `override` ở lớp con. Nếu lớp con khai báo method trùng tên mà không `override`, đó là **method hiding** (compiler cảnh báo, thêm `new` để xác nhận cố ý):

```csharp
class Base
{
    public void Hello() => Console.WriteLine("Base.Hello");
    public virtual void Greet() => Console.WriteLine("Base.Greet");
}

class Derived : Base
{
    public new void Hello() => Console.WriteLine("Derived.Hello");   // hiding
    public override void Greet() => Console.WriteLine("Derived.Greet");
}
```

```csharp
Base b = new Derived();
b.Hello();   // Base.Hello     ← hiding: chọn theo KIỂU KHAI BÁO (compile-time)
b.Greet();   // Derived.Greet  ← override: chọn theo KIỂU THẬT (runtime)
```

| Từ khóa | Ý nghĩa |
|---|---|
| `virtual` | Cho phép lớp con override |
| `override` | Ghi đè method virtual/abstract của cha |
| `abstract` | Không có thân, lớp con (không abstract) bắt buộc override; class chứa nó phải `abstract` |
| `sealed` (class) | Không cho kế thừa |
| `sealed override` | Không cho override tiếp ở lớp cháu |
| `new` (member) | Che (hide) member của cha, không phải override |
| `base.X` | Gọi bản của lớp cha |

**Tại sao C# chọn non-virtual mặc định?** Lớp cha phải *chủ động thiết kế* điểm mở rộng; mỗi method virtual là một hợp đồng phải giữ (fragile base class). Ngoài ra lời gọi non-virtual nhanh hơn (không qua vtable, dễ inline). Nhiều team còn để class `sealed` mặc định, chỉ bỏ `sealed` khi thật sự cần kế thừa.

> ☕ **So với Java:** Java mọi method instance đều virtual, `@Override` là tùy chọn. C# ngược lại: phải `virtual` + `override` rõ ràng. `sealed` ≈ `final` (class), `base` ≈ `super`, `: Base` ≈ `extends`/`implements`.

**Thứ tự khởi tạo** khi `new Derived()`:

```
1. Static field initializer + static constructor của Derived, rồi của Base (một lần, khi type dùng lần đầu)
2. Instance field initializer của Derived     ← chạy TRƯỚC constructor cha!
3. Instance field initializer của Base
4. Thân constructor Base
5. Thân constructor Derived
```

Hệ quả: gọi method virtual trong constructor cha thì bản override của con chạy khi **thân** constructor con chưa chạy. Field initializer của con thì đã có giá trị (khác Java, nơi field con còn là `null`/`0`). Dù vậy, tránh gọi virtual method trong constructor.

---

### 6. Abstract class và Interface

```csharp
public interface IDiscountPolicy
{
    string Name { get; }                                // property trong interface
    decimal Apply(decimal price);

    // Default interface method (C# 8+): cài đặt sẵn, class implement không bắt buộc override
    string Describe(decimal price) => $"{Name}: {price:N0} → {Apply(price):N0}";
}

public sealed class NoDiscount : IDiscountPolicy
{
    public string Name => "Không giảm";
    public decimal Apply(decimal price) => price;
}

public sealed class PercentageDiscount(decimal percent) : IDiscountPolicy
{
    public string Name => $"Giảm {percent:P0}";
    public decimal Apply(decimal price) => price * (1 - percent);
}
```

```csharp
IDiscountPolicy policy = new PercentageDiscount(0.2m);
Console.WriteLine(policy.Describe(500_000m));   // Giảm 20%: 500,000 → 400,000
```

> Default interface method chỉ gọi được qua biến kiểu **interface** (`policy.Describe`), không qua biến kiểu class (`new NoDiscount().Describe(...)` lỗi), trừ khi class tự cài đặt lại.

**Explicit interface implementation** — khi hai interface trùng tên member, hoặc muốn ẩn member khỏi API công khai của class:

```csharp
public interface IExportable { string Export(); }

public class Invoice : IExportable
{
    string IExportable.Export() => "invoice.pdf";   // chỉ gọi được qua IExportable
}
```

```csharp
IExportable e = new Invoice();
Console.WriteLine(e.Export());
```

| Tiêu chí | **Interface** | **Abstract class** |
|---|---|---|
| Số lượng một class dùng | Nhiều | Một |
| State (field instance) | Không | Có |
| Constructor | Không | Có |
| Member có cài đặt | Default method, static member | Mọi loại |
| Access modifier mặc định | `public` | `private` |
| Thể hiện | "can-do", hợp đồng | "is-a" cùng họ, chia sẻ state/logic |

**Quy tắc thực tế:** mặc định chọn **interface** (dễ mock khi test, dễ đăng ký DI). Dùng abstract class khi các lớp con thật sự chia sẻ state và logic (template method). Ở backend .NET, gần như mọi service đều có interface `IXxxService` để inject qua DI.

> Interface còn có **static abstract member** (C# 11+), nền tảng của generic math (`INumber<T>`); bạn sẽ gặp lại ở [bài 8](08-generics.md).

---

### 7. Static class và static member

```csharp
public static class Isbn
{
    private static readonly char[] Separators = ['-', ' '];

    public static string Normalize(string raw) =>
        string.Concat(raw.Split(Separators, StringSplitOptions.RemoveEmptyEntries));

    public static bool IsValid13(string raw)
    {
        var s = Normalize(raw);
        if (s.Length != 13 || !s.All(char.IsDigit)) return false;
        var sum = s.Select((c, i) => (c - '0') * (i % 2 == 0 ? 1 : 3)).Sum();
        return sum % 10 == 0;
    }
}
```

```csharp
Console.WriteLine(Isbn.IsValid13("978-0-13-235088-4"));   // True
```

- `static class`: không tạo instance, không kế thừa, chỉ chứa member static. Dùng cho **hàm tiện ích thuần** (pure function) và extension method.
- **Static constructor** `static Isbn() { ... }`: chạy một lần trước lần dùng đầu tiên, thread-safe.
- Tránh **static mutable state** (biến static có thể đổi): khó test, không thread-safe. Ở ASP.NET Core, thứ "dùng chung" nên đăng ký **singleton** trong DI thay vì static.

---

### 8. Extension method và extension members

**Extension method** cho phép "thêm" method vào type có sẵn (kể cả type bạn không sở hữu như `string`, interface) mà không sửa hay kế thừa nó. Đây chính là cách LINQ (`Where`, `Select`) gắn vào mọi `IEnumerable<T>`.

```csharp
namespace Bookstore.Domain.Extensions;

public static class StringExtensions
{
    // "this" trước tham số đầu: gọi được như method của string
    public static string Truncate(this string value, int maxLength) =>
        value.Length <= maxLength ? value : value[..maxLength] + "…";
}

public static class ProductExtensions
{
    public static decimal TotalPrice(this IEnumerable<Product> products) =>
        products.Sum(p => p.FinalPrice());
}
```

```csharp
using Bookstore.Domain.Extensions;           // phải import namespace chứa extension

Console.WriteLine("Domain-Driven Design: Tackling Complexity".Truncate(20));
Console.WriteLine(cart.TotalPrice());
// Compiler dịch thành: StringExtensions.Truncate("...", 20) — chỉ là static method
```

**Extension members (C# 14+)** — cú pháp `extension` block, thêm được cả **extension property** và static member:

```csharp
public static class ProductExtensions
{
    extension(Product product)
    {
        public bool IsFreeShipping => product.ShippingFee == 0;          // extension property
        public string Label(string currency) => $"{product.Name} ({product.FinalPrice():N0} {currency})";
    }

    extension(IEnumerable<Product> products)
    {
        public decimal TotalPrice => products.Sum(p => p.FinalPrice());
    }
}

// Dùng: ebook.IsFreeShipping, cart.TotalPrice (không có dấu ngoặc)
```

Lưu ý:

- Extension **không** truy cập được member `private` của type gốc.
- Nếu type đã có method cùng chữ ký, method gốc luôn thắng.
- Đừng lạm dụng: logic nghiệp vụ quan trọng nên nằm trong chính class. Extension hợp cho tiện ích chung, mapping (`book.ToResponse()`), cấu hình DI (`services.AddBookstore()`).

> ☕ **So với Java:** Java không có extension method; phải viết `StringUtils.truncate(s, 20)`. Kotlin có extension function tương tự C#.

---

### 9. Các method kế thừa từ `object`

| Method | Mặc định | Khi nào override |
|---|---|---|
| `ToString()` | Tên type đầy đủ | Luôn nên có cho log/debug |
| `Equals(object?)` | So sánh tham chiếu (class) | Khi object là *value object* (bằng nhau theo dữ liệu) |
| `GetHashCode()` | Theo tham chiếu | **Luôn override cùng `Equals`** |
| `GetType()` | Kiểu runtime | Không override được |

Viết tay `Equals`/`GetHashCode` dễ sai; với object mang dữ liệu, dùng **`record`** để compiler sinh sẵn ([bài 4](04-struct-record-enum.md)). Quy tắc chi tiết khi dùng làm key của `Dictionary`/`HashSet` ở [bài 7](07-collections.md).

---

### 10. Composition over inheritance

Kế thừa tạo coupling mạnh: đổi lớp cha có thể làm vỡ mọi lớp con. Khi chỉ muốn **tái sử dụng hành vi**, hãy chứa một object khác (has-a) và ủy quyền:

```csharp
// ❌ Kế thừa để "mượn" chức năng: OrderService KHÔNG phải là một EmailSender
public class EmailSender { public void Send(string to, string msg) { } }
public class OrderServiceBad : EmailSender { }

// ✅ Composition: nhận qua constructor, phụ thuộc vào abstraction
public class CheckoutService(INotifier notifier, IDiscountPolicy discount)
{
    public decimal Checkout(Order order)
    {
        var total = discount.Apply(order.Total);
        notifier.Send(order.CustomerEmail, $"Tổng thanh toán: {total:N0} đ");
        return total;
    }
}
```

Muốn đổi cách giảm giá hay gửi thông báo → truyền cài đặt khác, không sửa `CheckoutService`. Đây cũng là nền tảng của **Dependency Injection** trong ASP.NET Core.

---

### 11. SOLID cơ bản

> 📖 Mục này chỉ tóm tắt. Phân tích đầy đủ từng nguyên lý, ví dụ trước/sau bằng C# và Java, cùng các trường hợp không nên áp dụng: xem [Bài 3b: SOLID](03b-solid.md).

| | Nguyên lý | Ý tưởng | Trong ví dụ bookstore |
|---|---|---|---|
| **S** | Single Responsibility | Một lý do để thay đổi | `OrderService` không tự gửi email, không tự query SQL |
| **O** | Open/Closed | Mở để mở rộng, đóng với sửa đổi | Thêm `BlackFridayDiscount : IDiscountPolicy`, không sửa `CheckoutService` |
| **L** | Liskov Substitution | Lớp con thay được lớp cha | `Ebook` dùng được ở mọi chỗ nhận `Product` mà không vỡ logic |
| **I** | Interface Segregation | Interface nhỏ, chuyên biệt | Tách `IBookReader` / `IBookWriter` thay vì một `IBookRepository` 20 method |
| **D** | Dependency Inversion | Phụ thuộc abstraction | `CheckoutService` nhận `INotifier`, không `new SmtpNotifier()` |

**Vi phạm OCP và cách sửa:**

```csharp
// ❌ Mỗi loại khách mới phải sửa method này
static decimal PriceFor(string customerType, decimal price) => customerType switch
{
    "VIP" => price * 0.8m,
    "STUDENT" => price * 0.9m,
    _ => price
};

// ✅ Mỗi chính sách một class; thêm loại mới = thêm class
IDiscountPolicy[] policies = [new NoDiscount(), new PercentageDiscount(0.1m), new PercentageDiscount(0.2m)];
foreach (var p in policies)
    Console.WriteLine(p.Describe(200_000m));
```

> Switch expression không xấu: với tập giá trị **đóng** và ổn định (trạng thái đơn hàng), switch rõ ràng hơn hàng loạt class. OCP quan trọng khi tập lựa chọn **mở** và hay thay đổi.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Khắc phục |
|---|---|
| Field `public` thay vì property | Luôn dùng property; serializer/EF Core/binding đều làm việc với property |
| `{ get; set; }` cho mọi thứ → object ở trạng thái không hợp lệ | `private set`/`init`/`required` + method nghiệp vụ có validate |
| Quên `virtual` ở lớp cha rồi thắc mắc sao override không chạy (thực ra là hiding) | Đọc cảnh báo CS0108/CS0114; dùng `virtual` + `override` |
| Dùng `new` để "override" | `new` chỉ che, gọi qua biến kiểu cha vẫn chạy bản cha |
| Gọi virtual method trong constructor | Tránh; khởi tạo xong mới gọi, hoặc dùng factory method |
| Kế thừa sâu nhiều tầng chỉ để tái sử dụng code | Composition + interface |
| Primary constructor: gán tham số vào property **và** dùng tham số trong method | Chọn một: hoặc capture tham số, hoặc gán vào property/field rồi chỉ dùng property/field |
| Static mutable state (cache static, counter static) | Singleton qua DI, có xử lý thread-safety |
| Override `Equals` mà quên `GetHashCode` | Override cả hai, hoặc dùng `record` |
| Extension method cho logic nghiệp vụ cốt lõi | Đặt logic trong class; extension cho tiện ích/mapping |

Best practices:

- ✅ Class `sealed` mặc định nếu không thiết kế cho kế thừa.
- ✅ Constructor validate đầu vào bằng các guard có sẵn: `ArgumentNullException.ThrowIfNull`, `ArgumentException.ThrowIfNullOrWhiteSpace`, `ArgumentOutOfRangeException.ThrowIfNegative`…
- ✅ Service nhận dependency qua constructor (primary constructor rất gọn), phụ thuộc interface.
- ✅ `required` + `init` cho DTO/options; `record` cho value object.

---

## 💼 Câu hỏi phỏng vấn

**1. Property khác field thế nào? Tại sao không dùng field public?**
<details><summary>Đáp án</summary>

Field là biến lưu trữ trực tiếp. Property là cặp accessor `get`/`set` (method) có thể có backing field, validate, tính toán, phân quyền khác nhau cho get/set (`private set`, `init`). Field public phá vỡ encapsulation, không thêm validate được mà không đổi API (đổi field thành property là breaking change ở mức binary), và nhiều thư viện (EF Core, System.Text.Json, data binding) mặc định chỉ làm việc với property.
</details>

**2. `virtual`/`override` khác `new` thế nào?**
<details><summary>Đáp án</summary>

`override` thay thế cài đặt của method `virtual`/`abstract` của cha; lời gọi được quyết định lúc runtime theo kiểu thật của object (qua vtable). `new` tạo một member mới che (hide) member của cha; lời gọi được quyết định lúc compile theo kiểu khai báo của biến, nên gọi qua biến kiểu cha vẫn chạy bản của cha.
</details>

**3. Tại sao method trong C# mặc định không virtual?**
<details><summary>Đáp án</summary>

Để lớp cha chủ động thiết kế điểm mở rộng: mỗi method virtual là một hợp đồng với lớp con, mở bừa dễ gây fragile base class problem và versioning khó khăn. Lời gọi non-virtual cũng nhanh hơn (gọi trực tiếp, dễ inline). Java chọn ngược lại (virtual mặc định, `final` để chặn).
</details>

**4. `init` khác `private set` và `readonly` thế nào? `required` dùng để làm gì?**
<details><summary>Đáp án</summary>

`private set`: chỉ code bên trong class gán được, bất kỳ lúc nào. `init`: bất kỳ ai cũng gán được nhưng chỉ trong lúc khởi tạo (constructor, object initializer, `with`), sau đó bất biến. `readonly` áp cho field, chỉ gán trong constructor/initializer. `required` (C# 11) bắt người tạo object phải gán member đó trong object initializer, nếu không compiler báo lỗi; thường dùng cùng `init`.
</details>

**5. Primary constructor của class khác của record thế nào?**
<details><summary>Đáp án</summary>

Với `record`, tham số primary constructor sinh ra property public (`init`), `Deconstruct`, và tham gia equality. Với `class`/`struct` (C# 12+), tham số chỉ là biến trong scope của class: không sinh property, được capture thành field ẩn khi dùng trong method và có thể bị gán lại (không readonly). Muốn phơi bày phải khai báo property tường minh.
</details>

**6. Interface và abstract class khác nhau thế nào trong C# hiện đại?**
<details><summary>Đáp án</summary>

Interface: một class implement nhiều interface, không có state instance và constructor, member mặc định public, từ C# 8 có default method và static member, từ C# 11 có static abstract. Abstract class: đơn kế thừa, có field, constructor, mọi access modifier, chứa logic dùng chung. Chọn interface cho hợp đồng/khả năng (dễ mock, dễ DI); abstract class khi các lớp con cùng họ chia sẻ state và logic.
</details>

**7. Extension method hoạt động thế nào? Có hạn chế gì?**
<details><summary>Đáp án</summary>

Là static method trong static class, tham số đầu có `this`. Compiler dịch `x.Method()` thành `Class.Method(x)` khi namespace chứa extension được import. Hạn chế: không truy cập member private, không override được method có sẵn (method gốc luôn được ưu tiên), dựa vào kiểu compile-time nên không đa hình. C# 14 mở rộng thành extension members: extension property và static extension member.
</details>

**8. `internal` và `protected internal` là gì?**
<details><summary>Đáp án</summary>

`internal`: truy cập được trong cùng assembly (project). `protected internal`: cùng assembly **hoặc** lớp con ở assembly khác (phép hợp). `private protected` (C# 7.2): lớp con **và** phải cùng assembly (phép giao). `InternalsVisibleTo` cho phép assembly khác (thường là project test) thấy member `internal`.
</details>

---

## 🏋️ Bài tập

### Cơ bản
1. Viết class `Book` với `Isbn` (required, init), `Title` (không rỗng, tự `Trim`), `Price` (`private set`, đổi qua `ChangePrice` có validate > 0), `Stock` và các method `Sell(int qty)`, `Restock(int qty)` ném exception phù hợp khi không hợp lệ. Override `ToString`.
2. Viết `static class Money` có `Format(decimal amount, string currency = "VND")` và extension method `ToVnd(this decimal amount)` trả về chuỗi `"350.000 ₫"`.

### Trung bình
1. Xây dựng phân cấp `Product` (abstract) → `PrintedBook`, `Ebook`, `AudioBook` (thời lượng phút). Mỗi loại có `ShippingFee` và `Category` riêng. Tính tổng tiền giỏ hàng `List<Product>` bằng polymorphism.
2. Viết ví dụ chứng minh khác biệt `override` và `new`: gọi qua biến kiểu cha và kiểu con, in kết quả, giải thích.
3. Chuyển `OrderService` có `new SmtpNotifier()` bên trong thành nhận `INotifier` qua primary constructor. Viết `FakeNotifier` lưu lại các tin nhắn để kiểm tra trong `Program.cs`.

### Nâng cao
1. Có class `PriceCalculator` với chuỗi `if (customerType == "VIP") ... else if (...)` và `if (season == "TET") ...`. Refactor theo OCP + DIP: interface `IPricingRule`, các rule riêng, `PriceCalculator` nhận `IEnumerable<IPricingRule>` và áp dụng tuần tự. Thêm rule "mua từ 3 cuốn giảm 5%" không sửa code cũ.
2. Viết ví dụ cho thấy thứ tự khởi tạo của C#: lớp cha gọi method virtual trong constructor, lớp con override method đó và in ra một field có **initializer** và một field gán trong **thân constructor**. Giải thích kết quả và so sánh với Java.
3. (C# 14, nếu có .NET 10 SDK) Viết lại `ProductExtensions` bằng `extension` block có extension property `IsFreeShipping` và `TotalPrice` cho `IEnumerable<Product>`.

---

## 🔗 Tài liệu tham khảo

- [Object-oriented programming (C#)](https://learn.microsoft.com/dotnet/csharp/fundamentals/tutorials/oop)
- [Properties](https://learn.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/properties)
- [required modifier](https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/required)
- [Primary constructors tutorial](https://learn.microsoft.com/dotnet/csharp/whats-new/tutorials/primary-constructors)
- [Access modifiers](https://learn.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/access-modifiers)
- [Knowing when to use override and new keywords](https://learn.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/knowing-when-to-use-override-and-new-keywords)
- [Interfaces (default interface methods)](https://learn.microsoft.com/dotnet/csharp/fundamentals/types/interfaces)
- [Extension members (C# 14)](https://learn.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/extension-methods)
- [What's new in C# 14](https://learn.microsoft.com/dotnet/csharp/whats-new/csharp-14)
