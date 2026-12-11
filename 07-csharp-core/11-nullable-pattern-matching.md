# Bài 11: Nullable & Pattern Matching ⭐

> Giai đoạn C#-1: C# Core · [← Bài trước](10-linq.md) · [Roadmap](ROADMAP.md) · [Bài sau →](12-async-await.md)

## 🎯 Mục tiêu

- Phân biệt **nullable value type** (`int?` = `Nullable<T>`) và **nullable reference type** (`string?`, C# 8+).
- Bật và đọc hiểu cảnh báo nullable (CS8600, CS8602, CS8618...), biết **flow analysis** của compiler hoạt động thế nào.
- Dùng thành thạo các toán tử `?.`, `?[]`, `??`, `??=`, `!` và **null-conditional assignment** (C# 14).
- Biết các attribute `[NotNullWhen]`, `[MaybeNullWhen]`, `[MemberNotNull]` để "dạy" compiler về API của mình.
- Nắm các loại **pattern**: type, constant, relational, logical, property, positional, list; viết **switch expression** gọn và an toàn.
- Mô hình hóa trạng thái nghiệp vụ bằng `record` + pattern matching thay cho chuỗi `if/else` và `null` khắp nơi.

## 🧰 Chuẩn bị

- Đã học [Bài 2: Cú pháp & hệ thống kiểu](02-syntax-types.md) (value type vs reference type, switch expression cơ bản), [Bài 4: struct, record, enum](04-struct-record-enum.md) (record, deconstruct) và [Bài 10: LINQ](10-linq.md).
- Project console .NET 10 (`dotnet new console`). Template mặc định đã có `<Nullable>enable</Nullable>` trong `.csproj`.

---

## 📚 Lý thuyết

### Vấn đề null

`null` nghĩa là "không trỏ tới object nào". Truy cập member trên `null` → `NullReferenceException` (NRE), lỗi runtime phổ biến nhất trong code .NET. Cái khó không phải là `null` tồn tại, mà là **kiểu dữ liệu không nói cho bạn biết** biến có thể là `null` hay không.

```csharp
string FindTitle(int id) => id == 1 ? "Clean Code" : null; // trả null nhưng chữ ký nói "string"

var title = FindTitle(2);
Console.WriteLine(title.Length); // 💥 NullReferenceException lúc chạy
```

C# giải quyết theo hai tầng:

```
                    ┌────────────────────────────────────────────┐
 Value type         │ int, decimal, DateTime, struct...          │
 (luôn có giá trị)  │ Muốn "có thể trống" → int? = Nullable<int> │  ← kiểu RUNTIME thật
                    └────────────────────────────────────────────┘
                    ┌────────────────────────────────────────────┐
 Reference type     │ string, Book, List<T>... vốn có thể null   │
                    │ C# 8+: string  = "không null"              │  ← chỉ là chú thích
                    │        string? = "có thể null"             │    cho COMPILER
                    └────────────────────────────────────────────┘
```

### Nullable value type: `int?`

`int?` là cú pháp rút gọn của struct `Nullable<int>`, gồm `HasValue` và `Value`.

```csharp
int? stock = null;

Console.WriteLine(stock.HasValue);              // False
Console.WriteLine(stock.GetValueOrDefault());   // 0
Console.WriteLine(stock ?? -1);                 // -1
// Console.WriteLine(stock.Value);              // 💥 InvalidOperationException

int? discount = 10;
int? total = stock + discount;                  // "lifted operator": null + 10 = null
Console.WriteLine(total is null);               // True
Console.WriteLine(stock > 5);                   // False (so sánh với null luôn false)
Console.WriteLine(stock <= 5);                  // False (cũng false!)

if (discount is int d)                          // pattern: lấy giá trị nếu có
    Console.WriteLine($"Giảm {d}%");
```

> 💡 Dùng `int?` cho dữ liệu "không bắt buộc" thật sự, ví dụ cột `NULL` trong DB (`PublishedYear`), query string không truyền. Đừng dùng `0` hay `-1` làm "giá trị ma thuật".

### Nullable reference types (NRT)

Từ **C# 8**, bật `<Nullable>enable</Nullable>` (mặc định trong mọi template từ .NET 6) thì:

| Khai báo | Ý nghĩa với compiler |
|---|---|
| `string name` | Không bao giờ null. Gán `null` → cảnh báo |
| `string? note` | Có thể null. Dereference khi chưa kiểm tra → cảnh báo |
| `List<string?>` | List không null, phần tử có thể null |
| `List<string>?` | List có thể null, phần tử không null |

```xml
<!-- Bookstore.csproj -->
<PropertyGroup>
  <TargetFramework>net10.0</TargetFramework>
  <Nullable>enable</Nullable>
  <!-- Khuyến nghị cho project mới: biến cảnh báo nullable thành lỗi -->
  <WarningsAsErrors>Nullable</WarningsAsErrors>
</PropertyGroup>
```

Có thể bật/tắt cục bộ trong file bằng directive `#nullable enable` / `#nullable disable` / `#nullable restore` (hữu ích khi migrate dự án cũ từng file một).

**Quan trọng:** NRT **chỉ là phân tích tĩnh**. Ở runtime `string` và `string?` là cùng một kiểu `System.String`; không có kiểm tra nào được chèn vào. Dữ liệu từ JSON, DB, reflection, code thư viện chưa bật nullable vẫn có thể mang `null` vào biến kiểu `string`.

**Flow analysis**: compiler theo dõi trạng thái *null-state* (`not-null` / `maybe-null`) của từng biến qua từng nhánh code:

```csharp
string? note = GetNote();           // maybe-null

Console.WriteLine(note.Length);     // ⚠️ CS8602: Dereference of a possibly null reference

if (note is not null)
{
    Console.WriteLine(note.Length); // ✅ trong nhánh này: not-null
}

note ??= "(trống)";                 // sau dòng này: not-null
Console.WriteLine(note.Length);     // ✅

static string? GetNote() => DateTime.Now.Second % 2 == 0 ? "ghi chú" : null;
```

```
 string? note = GetNote()       ── maybe-null
        │
        ├── if (note is not null) ──► nhánh true:  not-null  → note.Length OK
        │                          └► nhánh false: maybe-null
        ▼
 note ??= "(trống)"             ── not-null từ đây trở đi
```

Các cảnh báo hay gặp:

| Mã | Nghĩa | Cách sửa thường dùng |
|---|---|---|
| CS8600 | Gán giá trị có thể null vào biến không-null | Đổi biến thành `T?` hoặc xử lý null |
| CS8602 | Dereference biến có thể null | Kiểm tra `is not null`, dùng `?.` |
| CS8603 | Return null cho kiểu trả về không-null | Đổi kiểu trả về thành `T?` |
| CS8604 | Truyền giá trị có thể null vào tham số không-null | Kiểm tra trước, hoặc đổi tham số |
| CS8618 | Property/field không-null chưa được gán khi constructor kết thúc | Constructor, `required`, giá trị mặc định |
| CS8625 | Gán literal `null` cho kiểu không-null | Đổi kiểu thành `T?` |

> ☕ **So với Java:** Java không có nullability ở mức kiểu (chỉ annotation như `@Nullable` của JSpecify, công cụ ngoài như NullAway). `Optional<T>` là một **object bọc** ở runtime và chủ yếu dành cho kiểu trả về. C# dùng chú thích ngay trên kiểu (`string?`) cho **mọi chỗ**: field, tham số, property, phần tử collection, và compiler kiểm tra sẵn. Trong C# hầu như không ai viết `Optional<T>`; trả về `Book?` là cách tự nhiên.

### Các toán tử làm việc với null

```csharp
namespace Bookstore;

public record Author(string Name, string? Email);
public record Book(string Title, Author? Author, decimal Price, string[]? Tags);

public static class NullOperators
{
    public static void Demo(Book? book)
    {
        // ?.  : nếu vế trái null thì cả biểu thức là null (short-circuit), không gọi tiếp
        string? authorName = book?.Author?.Name;

        // ?[] : null-conditional cho indexer
        string? firstTag = book?.Tags?[0];

        // ??  : giá trị thay thế khi vế trái null
        string display = book?.Author?.Email ?? "không có email";

        // ?. trả về value type → kết quả thành nullable: decimal?
        decimal? price = book?.Price;
        decimal priceOrZero = book?.Price ?? 0m;

        // ??= : chỉ gán khi đang null
        string[] tags = book?.Tags ?? [];

        // ?? throw : fail fast (C# 7+)
        Book b = book ?? throw new ArgumentNullException(nameof(book));

        Console.WriteLine($"{authorName} | {firstTag} | {display} | {price} | {priceOrZero} | {tags.Length} | {b.Title}");
    }
}
```

**Toán tử `!` (null-forgiving)** nói với compiler "tôi chắc chắn không null, đừng cảnh báo". Nó **không làm gì ở runtime**: nếu bạn sai, vẫn NRE.

```csharp
string? fromConfig = Environment.GetEnvironmentVariable("BOOKSTORE_DB");
int len = fromConfig!.Length;  // tắt cảnh báo, nhưng biến môi trường không có → 💥 NRE
```

> ⚠️ Mỗi dấu `!` là một lời hứa không được kiểm chứng. Chỉ dùng khi bạn biết điều compiler không biết (ví dụ ngay sau một assert, trong test) và nên kèm comment giải thích.

**Null-conditional assignment (C# 14):** trước C# 14, `?.` chỉ dùng ở vế phải. Từ C# 14 có thể đặt ở **vế trái** của phép gán: nếu object null thì bỏ qua phép gán, và vế phải **không được tính**.

```csharp
// C# 14+
order?.ShippingNote = BuildNote();   // order null → không gán, BuildNote() không được gọi
cart?.Discount += 5;                 // compound assignment cũng được; ++ và -- thì không

// Trước C# 14 phải viết:
if (order is not null)
    order.ShippingNote = BuildNote();
```

**Kiểm tra null: `is null` hay `== null`?** `==` có thể bị **overload** bởi class, nên `x == null` có thể chạy code tùy ý. `is null` / `is not null` (C# 9) luôn so sánh tham chiếu thật, và đọc tự nhiên hơn. Dùng `is null` làm mặc định.

**Guard clause** ở đầu method public (vì caller có thể chưa bật nullable, hoặc dùng `!`):

```csharp
public void AddBook(Book book, string isbn)
{
    ArgumentNullException.ThrowIfNull(book);            // .NET 6+
    ArgumentException.ThrowIfNullOrWhiteSpace(isbn);    // .NET 8+
    // ... từ đây book và isbn chắc chắn hợp lệ
}
```

### Constructor, `required` và cảnh báo CS8618

Property kiểu không-null phải có giá trị khi object khởi tạo xong. Các cách hợp lệ:

```csharp
namespace Bookstore;

// 1. Gán trong constructor (hoặc primary constructor của record/class)
public class Customer(string name)
{
    public string Name { get; } = name;
    public string? Phone { get; set; }               // thật sự tùy chọn → để nullable
}

// 2. required (C# 11): bắt buộc caller gán trong object initializer
public class CreateBookRequest
{
    public required string Title { get; init; }
    public required decimal Price { get; init; }
    public string? Description { get; init; }
    public List<string> Tags { get; init; } = [];    // 3. Giá trị mặc định
}

// var req = new CreateBookRequest { Price = 10 }; // ❌ lỗi CS9035: thiếu Title
```

> ❌ Tránh `public string Title { get; set; } = null!;` hay `default!` để "dập" CS8618. Nó chỉ chuyển lỗi từ compile time sang runtime. Ngoại lệ thường thấy là entity EF Core (gán bởi framework); ngay cả ở đó `required` hoặc constructor cũng là lựa chọn tốt hơn (sẽ gặp lại ở giai đoạn 2).

### Attribute phân tích null cho API của bạn

Compiler chỉ nhìn chữ ký method. Với pattern `TryXxx`, `out` param có thể null khi trả `false` nhưng chắc chắn có khi trả `true`. Ta "dạy" compiler bằng attribute trong `System.Diagnostics.CodeAnalysis`:

```csharp
using System.Diagnostics.CodeAnalysis;

namespace Bookstore;

public class BookCatalog
{
    private readonly Dictionary<string, Book> _byIsbn = new();
    private string? _cachedSummary;

    public void Add(string isbn, Book book) => _byIsbn[isbn] = book;

    // true → book chắc chắn không null
    public bool TryFind(string isbn, [NotNullWhen(true)] out Book? book)
        => _byIsbn.TryGetValue(isbn, out book);

    // Sau khi gọi method này, _cachedSummary không null
    [MemberNotNull(nameof(_cachedSummary))]
    private void EnsureSummary() => _cachedSummary ??= $"{_byIsbn.Count} cuốn";

    public string Summary()
    {
        EnsureSummary();
        return _cachedSummary;   // ✅ không cảnh báo nhờ [MemberNotNull]
    }
}

// Sử dụng:
// if (catalog.TryFind("978-0132350884", out var book))
//     Console.WriteLine(book.Title);   // ✅ không cần book!
```

| Attribute | Ý nghĩa |
|---|---|
| `[NotNullWhen(true/false)]` | `out`/tham số không null khi method trả về true/false |
| `[MaybeNullWhen(false)]` | `out T` có thể null khi trả false (dùng với generic `T` không ràng buộc) |
| `[NotNull]` | Sau khi method trả về, tham số chắc chắn không null (vd. hàm guard) |
| `[MemberNotNull(nameof(x))]` | Sau khi method chạy, field/property `x` không null |
| `[AllowNull]` / `[DisallowNull]` | Setter chấp nhận / không chấp nhận null khác với getter |
| `[return: NotNullIfNotNull(nameof(p))]` | Trả về không null nếu tham số `p` không null |

Thư viện chuẩn đã dùng sẵn: `string.IsNullOrEmpty(s)` có `[NotNullWhen(false)]`, nên sau `if (!string.IsNullOrEmpty(s))` compiler biết `s` không null.

---

### Pattern matching

**Pattern** là một "khuôn" để kiểm tra giá trị có khớp hình dạng nào đó không, đồng thời **trích xuất** dữ liệu ra biến. Pattern dùng được trong `is`, `switch` statement, `switch` expression.

| Pattern | Ví dụ | Từ |
|---|---|---|
| Type / declaration | `obj is Book b` | C# 7 |
| Constant | `status is OrderStatus.Paid`, `x is null` | C# 7 |
| `var` | `GetBook() is var b && b.Price > 0` | C# 7 |
| Discard | `_` | C# 8 |
| Property | `book is { Price: > 100, Author: not null }` | C# 8 |
| Positional | `point is (0, 0)` (dùng `Deconstruct`) | C# 8 |
| Relational | `price is > 0 and <= 1_000` | C# 9 |
| Logical | `and`, `or`, `not` | C# 9 |
| Extended property | `book is { Author.Name: "Martin" }` | C# 10 |
| List / slice | `args is ["add", var isbn, ..]` | C# 11 |

#### Type pattern và property pattern

```csharp
object payload = new Book("Refactoring", new Author("Martin Fowler", null), 45m, ["classic"]);

if (payload is Book { Price: > 40, Author.Name: var who } expensive)
{
    Console.WriteLine($"{expensive.Title} của {who} khá đắt");
}

// Kết hợp not / null
if (payload is not Book { Author: not null })
    Console.WriteLine("Không phải sách hoặc sách không có tác giả");
```

`{ }` (property pattern rỗng) nghĩa là "khác null". Ví dụ `if (book?.Author is { } author)` vừa kiểm tra vừa lấy biến.

#### Relational & logical pattern

```csharp
static string ShippingTier(decimal weightKg) => weightKg switch
{
    <= 0 => throw new ArgumentOutOfRangeException(nameof(weightKg)),
    < 1 => "Nhẹ",
    >= 1 and < 5 => "Trung bình",
    _ => "Nặng",
};

static bool IsIsbnChar(char c) => c is (>= '0' and <= '9') or 'X' or '-';
```

#### Switch expression: thay chuỗi if/else

Switch expression (C# 8) là **biểu thức** trả giá trị; từng nhánh là `pattern => kết quả`, có thể thêm điều kiện `when`.

```csharp
namespace Bookstore;

public enum CustomerTier { Regular, Silver, Gold }
public enum OrderStatus { Pending, Paid, Shipped, Cancelled }

public record Order(int Id, CustomerTier Tier, decimal Subtotal, OrderStatus Status, string? Coupon);

public static class Pricing
{
    public static decimal DiscountPercent(Order order) => order switch
    {
        { Status: OrderStatus.Cancelled } => 0,
        { Coupon: "FREESHIP" } => 0,                          // coupon riêng, xử lý ở nơi khác
        { Coupon: { Length: > 0 } code } when code.StartsWith("VIP") => 20,
        { Tier: CustomerTier.Gold, Subtotal: >= 500_000 } => 15,
        { Tier: CustomerTier.Gold } => 10,
        { Tier: CustomerTier.Silver, Subtotal: >= 500_000 } => 7,
        { Subtotal: >= 1_000_000 } => 5,
        _ => 0,
    };

    // Switch trên tuple: rất hợp cho bảng trạng thái (state machine)
    public static OrderStatus Next(OrderStatus current, string action) => (current, action) switch
    {
        (OrderStatus.Pending, "pay") => OrderStatus.Paid,
        (OrderStatus.Pending or OrderStatus.Paid, "cancel") => OrderStatus.Cancelled,
        (OrderStatus.Paid, "ship") => OrderStatus.Shipped,
        _ => throw new InvalidOperationException($"Không thể '{action}' khi đơn đang {current}"),
    };
}
```

Quy tắc cần nhớ:

- Các nhánh được thử **từ trên xuống**, nhánh đầu tiên khớp thắng → đặt trường hợp cụ thể lên trước. Nhánh không bao giờ khớp được (bị che bởi nhánh trước) là **lỗi biên dịch** CS8510.
- Nếu các nhánh không phủ hết mọi giá trị, compiler cảnh báo **CS8509** (non-exhaustive) và runtime ném `SwitchExpressionException` khi không khớp. Với `enum`, dù đã liệt kê đủ mọi tên, compiler vẫn cảnh báo **CS8524** vì enum có thể mang giá trị ngoài danh sách (`(OrderStatus)42`), nên cần nhánh `_`.

#### Positional pattern với record

Record tự sinh `Deconstruct`, nên khớp theo vị trí được:

```csharp
public record Point(int X, int Y);

static string Quadrant(Point p) => p switch
{
    (0, 0) => "Gốc tọa độ",
    (> 0, > 0) => "Góc phần tư I",
    (< 0, > 0) => "Góc phần tư II",
    (_, 0) or (0, _) => "Nằm trên trục",
    _ => "Góc phần tư III/IV",
};
```

> 💡 Positional pattern phụ thuộc **thứ tự** tham số. Với record nhiều trường, property pattern (`{ X: 0 }`) rõ nghĩa hơn và không vỡ khi đổi thứ tự.

#### List pattern (C# 11)

Khớp mảng, `List<T>`, `Span<T>`... theo từng phần tử; `..` là **slice** (khớp 0 hoặc nhiều phần tử), có thể gán biến cho slice.

```csharp
static string Handle(string[] args) => args switch
{
    [] => "Thiếu lệnh. Dùng: add <isbn> | list | remove <isbn>...",
    ["list"] => "Liệt kê sách",
    ["add", var isbn] => $"Thêm {isbn}",
    ["add", _, ..] => "add chỉ nhận đúng 1 ISBN",
    ["remove", .. var isbns] when isbns.Length > 0 => $"Xóa {isbns.Length} cuốn: {string.Join(", ", isbns)}",
    [var cmd, ..] => $"Lệnh lạ: {cmd}",
};

int[] ratings = [5, 4, 4, 1];
if (ratings is [5, .., var last])
    Console.WriteLine($"Mở đầu 5 sao, kết thúc {last} sao");   // last = 1
```

### Mô hình hóa kết quả bằng record + switch

Thay vì trả `null` hoặc ném exception cho những kết quả **dự đoán được**, khai báo một "họ" record cho các trường hợp, rồi dùng switch để xử lý từng trường hợp. (Đây cũng là nền cho Result pattern ở [Bài 6](06-exception.md) và tầng service ở giai đoạn 2.)

```csharp
namespace Bookstore;

public abstract record PaymentResult
{
    private PaymentResult() { }   // chặn kế thừa từ bên ngoài: chỉ có đúng 3 trường hợp dưới

    public sealed record Success(string TransactionId, decimal Amount) : PaymentResult;
    public sealed record Declined(string Reason) : PaymentResult;
    public sealed record RequiresAction(Uri RedirectUrl) : PaymentResult;
}

public static class Checkout
{
    public static string Describe(PaymentResult result) => result switch
    {
        PaymentResult.Success { Amount: > 10_000_000 } s => $"Thành công (đơn lớn, cần duyệt): {s.TransactionId}",
        PaymentResult.Success s => $"Thành công: {s.TransactionId}",
        PaymentResult.Declined { Reason: var r } => $"Bị từ chối: {r}",
        PaymentResult.RequiresAction a => $"Chuyển hướng tới {a.RedirectUrl}",
        _ => throw new UnreachableException(),   // System.Diagnostics, .NET 7+
    };
}
```

Constructor `private` trong record cha nghĩa là chỉ các nested record mới kế thừa được, nên hệ phân cấp "đóng". Tuy vậy compiler C# 14 **chưa** hiểu hệ phân cấp đóng: vẫn cảnh báo CS8509 nếu thiếu nhánh `_`. Discriminated union (`union` type) đang được thiết kế cho các bản C# sau, nhưng chưa có trong C# 14.

> ☕ **So với Java:** Java 21 có `sealed interface ... permits` + record pattern trong `switch`, và compiler **kiểm tra exhaustive** cho hệ sealed (không cần `default`). C# chưa có `sealed` hierarchy theo nghĩa đó (`sealed` của C# chỉ là "không cho kế thừa class này"), nên luôn cần nhánh `_`. Ngược lại C# có sẵn relational/logical/list pattern mà Java chưa có.

### Pattern matching kết hợp nullable

Pattern là cách "sạch" nhất để vừa kiểm tra null vừa lấy giá trị:

```csharp
static string AuthorLine(Book? book) => book switch
{
    null => "(không có sách)",
    { Author: null } => $"{book.Title}: khuyết danh",
    { Author: { Email: not null } a } => $"{book.Title}: {a.Name} <{a.Email}>",
    { Author.Name: var name } => $"{book.Title}: {name}",
};
```

Compiler hiểu rằng sau nhánh `null`, `book` không null, nên `book.Title` không cảnh báo, và vì 4 nhánh đã phủ hết nên không cần `_`.

---

## ⚠️ Lỗi thường gặp & Best practices

1. **Rải `!` để tắt cảnh báo.** Mỗi `!` là một NRE tiềm năng. Sửa gốc: đổi kiểu thành `T?`, thêm kiểm tra, dùng `required`.
2. **Tưởng NRT kiểm tra ở runtime.** Dữ liệu từ JSON deserialize, DB, thư viện cũ vẫn có thể là null dù kiểu là `string`. Validate ở **biên** hệ thống (request DTO, config).
3. **Tắt nullable cho "đỡ phiền".** Mất công cụ bắt bug tốt nhất của C# hiện đại. Project mới: bật và cân nhắc `WarningsAsErrors=Nullable`.
4. **`= null!` / `default!` cho property** để im CS8618 → dùng `required` hoặc constructor.
5. **Dùng `== null` với kiểu có overload `==`** → dùng `is null` / `is not null`.
6. **`.Value` trên `int?` không kiểm tra** → `InvalidOperationException`. Dùng `??`, `GetValueOrDefault()` hoặc `is int x`.
7. **Quên `?.` trả về nullable**: `book?.Price` có kiểu `decimal?`, cộng trừ tiếp sẽ ra null một cách âm thầm.
8. **Thứ tự nhánh switch sai**: nhánh tổng quát (`{ Tier: Gold }`) đặt trước nhánh cụ thể (`{ Tier: Gold, Subtotal: >= 500_000 }`) → compiler báo lỗi CS8510, hãy đảo lại.
9. **Bỏ qua cảnh báo CS8509/CS8524** → `SwitchExpressionException` lúc chạy. Luôn có nhánh `_` (ném exception rõ nghĩa nếu "không thể xảy ra").
10. **Lạm dụng pattern lồng quá sâu** đến mức khó đọc: tách thành method có tên rõ nghĩa hoặc dùng `when`.

| ✅ Nên | ❌ Không nên |
|---|---|
| Trả về `Book?` khi "có thể không tìm thấy" | Trả `null` với kiểu `Book` |
| `TryXxx(out T? x)` + `[NotNullWhen(true)]` | `out` param không chú thích, caller phải dùng `!` |
| `ArgumentNullException.ThrowIfNull` ở API public | Tin tuyệt đối vào chú thích nullable của caller |
| Switch expression cho mapping/giá trị | Chuỗi `if/else if` dài lặp lại cùng biến |
| Record + switch cho kết quả nghiệp vụ dự đoán được | Exception cho luồng nghiệp vụ bình thường |

---

## 💼 Câu hỏi phỏng vấn

**1. `int?` và `string?` khác nhau thế nào về bản chất?**
<details><summary>Đáp án</summary>

`int?` là `Nullable<int>`, một struct thật ở runtime có `HasValue`/`Value`; đây là kiểu khác hẳn `int`. `string?` (nullable reference type, C# 8+) chỉ là **chú thích cho compiler**: ở runtime `string?` và `string` là cùng kiểu `System.String`, không có object bọc, không có kiểm tra runtime nào. Compiler dùng chú thích để phân tích luồng và phát cảnh báo.
</details>

**2. Bật nullable reference types rồi thì còn NullReferenceException không?**
<details><summary>Đáp án</summary>

Còn. NRT chỉ cảnh báo lúc biên dịch. NRE vẫn xảy ra khi: dùng `!` sai, bỏ qua cảnh báo, dữ liệu từ deserialization/DB/reflection mang null vào, gọi từ code chưa bật nullable, mảng mới tạo (`new string[10]` chứa toàn null), hoặc struct chứa field reference ở giá trị `default`. Vì vậy vẫn cần guard clause ở API public và validate ở biên hệ thống.
</details>

**3. Toán tử `!` (null-forgiving) làm gì? Khi nào được phép dùng?**
<details><summary>Đáp án</summary>

Nó chỉ tắt cảnh báo nullable cho biểu thức đó, không sinh code gì ở runtime. Dùng khi bạn có thông tin mà compiler không suy ra được, ví dụ ngay sau một hàm assert không có attribute, trong unit test, hoặc khi làm việc với API cũ thiếu chú thích. Tốt hơn hết là sửa gốc bằng attribute (`[NotNullWhen]`, `[MemberNotNull]`) hoặc đổi kiểu.
</details>

**4. `x is null` khác `x == null` thế nào?**
<details><summary>Đáp án</summary>

`==` có thể bị class overload (`operator ==`), nên `x == null` có thể gọi code tùy ý, thậm chí trả kết quả sai. `is null` luôn so sánh tham chiếu với null, không gọi overload. Ngoài ra `is not null` (C# 9) đọc tự nhiên và dùng được trong pattern phức hợp.
</details>

**5. Switch expression khác switch statement ở điểm nào?**
<details><summary>Đáp án</summary>

Switch expression là **biểu thức** trả về giá trị (dùng được sau `=>`, trong `return`, gán biến), mỗi nhánh là `pattern => biểu thức`, không có `case`/`break`, không fall-through. Compiler kiểm tra tính exhaustive (CS8509) và ném `SwitchExpressionException` nếu runtime không khớp nhánh nào. Switch statement là câu lệnh, mỗi `case` chứa nhiều lệnh, phải `break`/`return`.
</details>

**6. Kể các loại pattern trong C# và cho ví dụ property pattern lồng nhau.**
<details><summary>Đáp án</summary>

Type/declaration (`o is Book b`), constant (`is null`, `is 0`), var, discard `_`, property (`{ Price: > 0 }`), extended property (`{ Author.Name: "X" }`, C# 10), positional (`(0, 0)`, dùng `Deconstruct`), relational (`> 5`, C# 9), logical (`and`/`or`/`not`, C# 9), list/slice (`[1, .., var last]`, C# 11). Ví dụ lồng: `order is { Customer: { Tier: CustomerTier.Gold }, Items: [_, _, ..] }` khớp đơn của khách Gold có ít nhất 2 món.
</details>

**7. Vì sao switch trên `enum` đã liệt kê đủ giá trị vẫn bị cảnh báo thiếu nhánh?**
<details><summary>Đáp án</summary>

Enum trong C# chỉ là số nguyên có tên; có thể ép kiểu bất kỳ số nào thành enum (`(OrderStatus)42`) kể cả khi không khai báo. Do đó compiler không coi danh sách tên là đầy đủ và cảnh báo CS8524, yêu cầu nhánh `_` (thường ném exception) để xử lý giá trị ngoài danh sách.
</details>

**8. `[NotNullWhen(true)]` dùng để làm gì? Cho ví dụ trong thư viện chuẩn.**
<details><summary>Đáp án</summary>

Báo cho compiler rằng tham số (thường là `out`) sẽ không null khi method trả về `true`. Ví dụ `Dictionary<TKey,TValue>.TryGetValue` (dùng `[MaybeNullWhen(false)]`, cùng ý), `string.IsNullOrEmpty` (`[NotNullWhen(false)]` trên tham số). Nhờ đó trong nhánh `if (dict.TryGetValue(k, out var v))` ta dùng `v` không cần `!`.
</details>

---

## 🏋️ Bài tập

### Cơ bản
1. Tạo project console, viết `Book? FindByIsbn(string isbn)` trên một `List<Book>`. Gọi nó và in tên tác giả bằng `?.` và `??` sao cho không có cảnh báo nào. Thử xóa `?` ở kiểu trả về và đọc cảnh báo compiler.
2. Viết `string Classify(int? rating)` bằng switch expression: null → "Chưa đánh giá", 1–2 → "Tệ", 3 → "Tạm", 4–5 → "Tốt", còn lại ném `ArgumentOutOfRangeException`.
3. Viết `bool IsValidIsbn13(string s)` dùng list pattern cho trường hợp đặc biệt (chuỗi rỗng, bắt đầu bằng "978"/"979") và relational pattern cho từng ký tự số.

### Trung bình
1. Viết `bool TryParseMoney(string? input, [NotNullWhen(true)] out Money? money)` với `record Money(decimal Amount, string Currency)`, nhận định dạng `"120000 VND"`/`"12.5 USD"`. Viết caller chứng minh không cần `!`.
2. Bật `<WarningsAsErrors>Nullable</WarningsAsErrors>` trên một project cũ của bạn (hoặc đoạn code có sẵn), sửa toàn bộ lỗi **không dùng** `!` hay `null!`. Ghi lại mỗi lỗi bạn đã sửa bằng cách nào.
3. Viết state machine cho đơn hàng (`Pending → Paid → Shipped → Delivered`, có `Cancelled`, `Refunded`) bằng switch trên tuple `(state, event)`. Viết bảng test in mọi tổ hợp hợp lệ/không hợp lệ.

### Nâng cao
1. Thiết kế `abstract record Command` với các case `AddBook`, `RemoveBook`, `ApplyDiscount(decimal Percent)`, `Batch(Command[] Items)`. Viết parser từ `string[] args` dùng list pattern, và `Execute(Command)` dùng switch đệ quy cho `Batch`. Đảm bảo `ApplyDiscount` chỉ hợp lệ với `Percent is > 0 and <= 50`.
2. Viết một generic `Result<T>` (record `Ok(T Value)` / `Error(string Code, string Message)`) cùng các method `Map`, `Bind`, `Match`. So sánh với việc trả `T?` và ném exception: ưu, nhược từng cách khi dùng ở tầng service.

---

## 🔗 Tài liệu tham khảo

- [Nullable reference types (Microsoft Learn)](https://learn.microsoft.com/dotnet/csharp/nullable-references)
- [Nullable value types](https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/nullable-value-types)
- [Attributes for null-state static analysis](https://learn.microsoft.com/dotnet/csharp/language-reference/attributes/nullable-analysis)
- [Resolve nullable warnings](https://learn.microsoft.com/dotnet/csharp/language-reference/compiler-messages/nullable-warnings)
- [Member access operators: `?.`, `?[]`](https://learn.microsoft.com/dotnet/csharp/language-reference/operators/member-access-operators)
- [Pattern matching overview](https://learn.microsoft.com/dotnet/csharp/fundamentals/functional/pattern-matching)
- [Patterns (C# reference)](https://learn.microsoft.com/dotnet/csharp/language-reference/operators/patterns)
- [switch expression](https://learn.microsoft.com/dotnet/csharp/language-reference/operators/switch-expression)
- [What's new in C# 14](https://learn.microsoft.com/dotnet/csharp/whats-new/csharp-14)
