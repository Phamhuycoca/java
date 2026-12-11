# Bài 4: struct, record, enum

> Giai đoạn C#-1: C# Core · [← Bài trước](03b-solid.md) · [Roadmap](ROADMAP.md) · [Bài sau →](05-string-datetime.md)

## 🎯 Mục tiêu

- Biết khi nào tự định nghĩa **`struct`**, vì sao nên dùng `readonly struct`, và những bẫy của value type tự định nghĩa.
- Dùng **`record`** / **`record struct`** cho dữ liệu bất biến: positional syntax, biểu thức **`with`**, **value equality**.
- Hiểu equality của record hoạt động thế nào và chỗ nó "không như mong đợi" (collection bên trong record).
- Dùng **`enum`** và **`[Flags]`** đúng cách, parse/validate an toàn.
- Dùng **tuple** (`ValueTuple`) và deconstruction, biết khi nào thay tuple bằng record.
- Chọn đúng giữa `class`, `struct`, `record`, `record struct`, tuple.

---

## 🧰 Chuẩn bị

- [Bài 2](02-syntax-types.md): value type vs reference type, boxing.
- [Bài 3](03-oop.md): property, `init`, primary constructor.

---

## 📚 Lý thuyết

### 1. `struct` — value type tự định nghĩa

`struct` khai báo giống class nhưng là **value type**: gán/truyền tham số là copy, không cần GC dọn khi là biến local, không kế thừa được (nhưng implement được interface).

```csharp
public readonly struct Money
{
    public decimal Amount { get; }
    public string Currency { get; }

    public Money(decimal amount, string currency)
    {
        ArgumentOutOfRangeException.ThrowIfNegative(amount);
        Amount = amount;
        Currency = currency;
    }

    public Money Add(Money other)
    {
        if (other.Currency != Currency)
            throw new InvalidOperationException("Currency mismatch");
        return new Money(Amount + other.Amount, Currency);   // trả về giá trị mới, không sửa this
    }

    public override string ToString() => $"{Amount:N0} {Currency}";
}
```

```csharp
var price = new Money(350_000m, "VND");
var shipping = new Money(30_000m, "VND");
Console.WriteLine(price.Add(shipping));      // 380,000 VND

Money empty = default;                       // mọi field = 0/null — KHÔNG qua constructor!
Console.WriteLine(empty.Currency is null);   // True
```

**`readonly struct`**: compiler bảo đảm mọi field đều readonly → struct bất biến. Lợi ích:

- Không bị bẫy "sửa bản copy" (xem bên dưới).
- Truyền bằng `in` không phải tạo *defensive copy*.

**Bẫy của struct mutable:**

```csharp
var items = new List<Counter> { new() };
// items[0].Value++;            // ❌ CS1612: indexer trả về BẢN COPY, sửa nó vô nghĩa

var arr = new Counter[1];
arr[0].Value++;                 // ✅ mảng trả về chính phần tử (by reference)
Console.WriteLine(arr[0].Value); // 1

public struct Counter { public int Value; }
```

**Khi nào tự viết struct?** Hiếm ở code nghiệp vụ. Hướng dẫn của Microsoft: chỉ khi **tất cả** đúng:

- Biểu diễn **một giá trị** logic (như `int`, `DateTime`, `Money`, tọa độ).
- Kích thước nhỏ (≈ ≤ 16 byte; lớn hơn thì copy tốn hơn cấp phát).
- Bất biến.
- Không phải boxing thường xuyên.

Ngoài ra luôn nhớ: `default(T)` của struct bỏ qua constructor, nên struct phải "hợp lệ" kể cả khi mọi field bằng 0/null.

> ☕ **So với Java:** Java (tới Java 25) chưa có value type do người dùng định nghĩa (Project Valhalla vẫn đang phát triển). Struct của C# là thứ Java chưa có.

---

### 2. `record` — kiểu dữ liệu với value equality

**`record`** (C# 9+) là class (reference type) được compiler sinh sẵn: constructor, property `init`, `Equals`/`GetHashCode` theo **giá trị**, `ToString` đẹp, `Deconstruct`, và hỗ trợ `with`.

```csharp
// Positional record: một dòng
public record BookDto(string Isbn, string Title, decimal Price);

// Compiler sinh ra (đại ý):
// public class BookDto : IEquatable<BookDto>
// {
//     public string Isbn { get; init; }  ... Title, Price
//     public BookDto(string Isbn, string Title, decimal Price) { ... }
//     public void Deconstruct(out string Isbn, out string Title, out decimal Price) { ... }
//     public virtual bool Equals(BookDto? other) { ...so sánh từng property... }
//     public override int GetHashCode() { ... }
//     public override string ToString() => "BookDto { Isbn = ..., Title = ..., Price = ... }";
//     public static bool operator ==(BookDto? l, BookDto? r) ...
//     protected virtual BookDto <Clone>$() ...   // dùng cho with
// }
```

```csharp
var a = new BookDto("978-0132350884", "Clean Code", 350_000m);
var b = new BookDto("978-0132350884", "Clean Code", 350_000m);

Console.WriteLine(a == b);                    // True  — so sánh theo giá trị
Console.WriteLine(ReferenceEquals(a, b));     // False — hai object khác nhau
Console.WriteLine(a);                         // BookDto { Isbn = 978-0132350884, Title = Clean Code, Price = 350000 }

var discounted = a with { Price = 280_000m }; // with: copy rồi đổi vài property
Console.WriteLine(discounted.Price);          // 280000
Console.WriteLine(a.Price);                   // 350000 — bản gốc không đổi

var (isbn, title, _) = a;                     // deconstruction
Console.WriteLine($"{isbn} - {title}");
```

**Record với thân, validate và member bổ sung:**

```csharp
public record Author(string Name, string? Email)
{
    public string Name { get; init; } = !string.IsNullOrWhiteSpace(Name)
        ? Name.Trim()
        : throw new ArgumentException("Name is required", nameof(Name));

    public string Initials => string.Concat(Name.Split(' ').Select(w => w[0]));
}

// Record dạng "nominal" (không positional), dùng required + init
public record CreateOrderRequest
{
    public required string CustomerEmail { get; init; }
    public required IReadOnlyList<string> Isbns { get; init; }
    public string? CouponCode { get; init; }
}
```

**Record và kế thừa:** record chỉ kế thừa được record. Equality kiểm tra cả kiểu runtime (`EqualityContract`), nên `Employee` và `Manager` có cùng dữ liệu vẫn **không** bằng nhau.

#### ⚠️ Bẫy equality: collection bên trong record

Value equality của record chỉ gọi `Equals` của từng property. `List<T>`, mảng là reference type **không** override `Equals` → so sánh theo tham chiếu:

```csharp
var r1 = new Cart("u1", ["A", "B"]);
var r2 = new Cart("u1", ["A", "B"]);
Console.WriteLine(r1 == r2);                                 // False! hai List khác nhau
Console.WriteLine(r1.Items.SequenceEqual(r2.Items));         // True

public record Cart(string UserId, List<string> Items);
```

Thêm nữa, `with` là **shallow copy**: `r1 with { UserId = "u2" }` vẫn dùng chung cùng `List` với `r1` → sửa list ở bản này thấy ở bản kia. Giải pháp: dùng collection bất biến (`ImmutableArray<T>`, `IReadOnlyList<T>` không bị sửa) và tự override `Equals` nếu cần so sánh nội dung.

> ☕ **So với Java:** Java `record` (Java 16+) cũng sinh accessor/`equals`/`hashCode`/`toString`, nhưng **luôn bất biến và final**, không có `with`, không kế thừa. C# record linh hoạt hơn: có `with`, kế thừa giữa record, có thể có property mutable (không nên), và có cả `record struct`. Xem [OOP Java](../01-java-core/02-oop.md).

---

### 3. `record struct` và `readonly record struct`

`record struct` (C# 10+) = struct + những gì compiler sinh cho record (equality, `ToString`, `with`, deconstruct).

```csharp
var isbn = Isbn.Parse("978-0-13-235088-4");
Console.WriteLine(isbn);                                    // Isbn { Value = 9780132350884 }
Console.WriteLine(new GeoPoint(21.03, 105.85) with { Lng = 106 });

public readonly record struct Isbn(string Value)
{
    public static Isbn Parse(string raw)
    {
        var digits = raw.Replace("-", "");
        return digits.Length == 13 ? new Isbn(digits) : throw new FormatException($"Invalid ISBN: {raw}");
    }
}

public readonly record struct GeoPoint(double Lat, double Lng);
```

| | `record` (= `record class`) | `record struct` | `readonly record struct` |
|---|---|---|---|
| Loại | Reference | Value | Value |
| Property positional | `init` (bất biến) | `get; set;` (**mutable!**) | `init` (bất biến) |
| Có thể `null` | Có | Không (trừ `T?`) | Không |
| Kế thừa | Giữa record với nhau | Không | Không |
| Dùng cho | DTO, command, event, value object | Hiếm khi nên chọn | Value object nhỏ: `Isbn`, `Money`, id có kiểu (`OrderId`) |

> Mẹo: dùng `readonly record struct OrderId(Guid Value)` làm **strongly-typed id** để compiler chặn việc truyền nhầm `BookId` vào chỗ cần `OrderId`.

---

### 4. `enum`

`enum` là tập hằng số có tên, nền tảng là số nguyên (mặc định `int`).

```csharp
public enum OrderStatus
{
    Pending = 0,          // nên gán giá trị tường minh khi lưu DB / trả API
    Paid = 1,
    Shipped = 2,
    Delivered = 3,
    Cancelled = 9
}
```

```csharp
var status = OrderStatus.Paid;
Console.WriteLine(status);                    // Paid
Console.WriteLine((int)status);               // 1
Console.WriteLine(status.ToString());         // "Paid"

// Parse an toàn
if (Enum.TryParse<OrderStatus>("shipped", ignoreCase: true, out var parsed))
    Console.WriteLine(parsed);                // Shipped

// ⚠️ enum KHÔNG được kiểm tra phạm vi: số nào cũng ép được
var weird = (OrderStatus)42;
Console.WriteLine(weird);                     // 42
Console.WriteLine(Enum.IsDefined(weird));     // False → luôn validate input từ ngoài

foreach (var s in Enum.GetValues<OrderStatus>())
    Console.Write($"{s} ");
```

Kết hợp với switch expression để gắn hành vi:

```csharp
static bool CanCancel(OrderStatus status) => status switch
{
    OrderStatus.Pending or OrderStatus.Paid => true,
    OrderStatus.Shipped or OrderStatus.Delivered or OrderStatus.Cancelled => false,
    _ => throw new ArgumentOutOfRangeException(nameof(status), status, null)
};
```

> Với switch trên enum, compiler **không** coi là phủ hết dù bạn liệt kê đủ (vì `(OrderStatus)42` hợp lệ), nên luôn có nhánh `_`.

**`[Flags]`** — enum biểu diễn **tổ hợp** nhiều lựa chọn bằng bit:

```csharp
[Flags]
public enum Permission
{
    None = 0,
    ReadBooks = 1 << 0,     // 1
    EditBooks = 1 << 1,     // 2
    ManageOrders = 1 << 2,  // 4
    Admin = ReadBooks | EditBooks | ManageOrders   // 7
}
```

```csharp
var perms = Permission.ReadBooks | Permission.ManageOrders;
Console.WriteLine(perms);                                   // ReadBooks, ManageOrders
Console.WriteLine(perms.HasFlag(Permission.EditBooks));     // False
Console.WriteLine((perms & Permission.ManageOrders) != 0);  // True — cách nhanh nhất

perms |= Permission.EditBooks;      // bật bit
perms &= ~Permission.ReadBooks;     // tắt bit
Console.WriteLine(perms);           // EditBooks, ManageOrders
```

Quy tắc `[Flags]`: giá trị là lũy thừa của 2, có `None = 0`, đặt tên số nhiều hoặc dạng tổ hợp.

> ☕ **So với Java:** enum Java là **class** đầy đủ (field, constructor, method, `values()`), mỗi hằng là một object singleton, và không thể có giá trị ngoài danh sách. Enum C# chỉ là **số nguyên có tên**: không có field/method riêng (dùng extension method hoặc switch để gắn hành vi), ép được mọi số nguyên. Cần enum "giàu hành vi" kiểu Java thì dùng class/record với các instance `static readonly` (smart enum pattern).

**Enum ra JSON:** mặc định `System.Text.Json` ghi enum thành **số**. Với API công khai nên ghi chuỗi để dễ đọc và an toàn khi thêm giá trị:

```csharp
using System.Text.Json;
using System.Text.Json.Serialization;

var options = new JsonSerializerOptions { Converters = { new JsonStringEnumConverter() } };
Console.WriteLine(JsonSerializer.Serialize(new { Status = OrderStatus.Shipped }, options));
// {"Status":"Shipped"}
```

---

### 5. Tuple

**`ValueTuple`** (cú pháp `(T1, T2, ...)`) là struct gom nhóm vài giá trị nhanh, không cần khai báo type.

```csharp
static (decimal Subtotal, decimal Tax, decimal Total) CalculateTotals(decimal subtotal, decimal taxRate)
{
    var tax = subtotal * taxRate;
    return (subtotal, tax, subtotal + tax);
}

var totals = CalculateTotals(500_000m, 0.08m);
Console.WriteLine(totals.Total);               // 540000.00

var (sub, tax, total) = CalculateTotals(100m, 0.1m);   // deconstruction
Console.WriteLine($"{sub} + {tax} = {total}");

// Hoán đổi giá trị không cần biến tạm
int x = 1, y = 2;
(x, y) = (y, x);

// Tuple so sánh theo giá trị và dùng được làm key / trong switch
var key = ("VN", "GOLD");
Console.WriteLine(key == ("VN", "GOLD"));      // True
```

Tên phần tử (`Subtotal`, `Tax`) chỉ tồn tại lúc compile; runtime là `Item1`, `Item2`… Vì vậy:

- ✅ Dùng tuple cho giá trị trả về **nội bộ**, private method, LINQ trung gian.
- ❌ Không dùng tuple trong **API công khai**, DTO, JSON response: dùng `record` có tên rõ ràng.

> Cũ hơn còn có `System.Tuple<T1,T2>` (class, `Item1`/`Item2`, bất biến). Trong code mới luôn dùng `ValueTuple`.

---

### 6. Chọn kiểu nào?

```
Dữ liệu cần định danh (identity), vòng đời, thay đổi trạng thái?   ──► class   (Entity: Order, Customer)
Dữ liệu bất biến, bằng nhau khi cùng giá trị?                       ──► record  (DTO, Command, Event)
Giá trị nhỏ (≤ 16 byte), bất biến, tạo rất nhiều?                    ──► readonly record struct / readonly struct
Tập hằng số rời rạc?                                                  ──► enum   ([Flags] nếu là tổ hợp)
Gom vài giá trị tạm thời, phạm vi hẹp?                                ──► tuple
```

| | `class` | `record` | `struct` | `readonly record struct` | tuple |
|---|---|---|---|---|---|
| Value/Reference | Ref | Ref | Value | Value | Value |
| Equality mặc định | Tham chiếu | Giá trị | Giá trị (reflection, chậm) | Giá trị (sinh sẵn, nhanh) | Giá trị |
| Bất biến mặc định | Không | Có (positional) | Không | Có | Không |
| `with` | Không | Có | Có (C# 10+) | Có | Có |
| Ví dụ bookstore | `Order`, `OrderService` | `BookDto`, `OrderPlaced` | `Counter` nội bộ | `Isbn`, `OrderId`, `Money` | `(subtotal, tax)` |

> Entity của EF Core nên là **class** (có identity, change tracking cần tham chiếu ổn định), không phải record. Record hợp với DTO, request/response, message.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Khắc phục |
|---|---|
| Struct mutable, sửa phần tử trong `List<struct>` không được | Làm struct `readonly`; thay phần tử bằng giá trị mới |
| Struct lớn (nhiều field) truyền khắp nơi → copy tốn kém | Dùng class, hoặc `in`/`ref readonly` |
| Struct không override `Equals` → so sánh bằng reflection, boxing | Dùng `record struct` hoặc implement `IEquatable<T>` |
| Quên rằng `default(MyStruct)` bỏ qua constructor | Thiết kế để trạng thái 0/null hợp lệ hoặc kiểm tra |
| Record chứa `List<T>` rồi mong `==` so sánh nội dung | Dùng `SequenceEqual` hoặc tự override `Equals` |
| Nghĩ `with` là deep copy | `with` là shallow copy |
| Dùng record cho entity EF Core | Entity dùng class |
| Không validate enum nhận từ input (`(OrderStatus)42`) | `Enum.IsDefined`, validator, hoặc switch có nhánh `_` |
| Đổi thứ tự/giá trị enum đã lưu DB | Gán giá trị tường minh, không đổi số đã dùng |
| `[Flags]` dùng giá trị 1,2,3,4 | Lũy thừa của 2: `1 << n` |
| Tuple trong public API | `record` có tên |

---

## 💼 Câu hỏi phỏng vấn

**1. `struct` và `class` khác nhau thế nào? Khi nào chọn struct?**
<details><summary>Đáp án</summary>

Struct là value type: copy khi gán/truyền, lưu inline, không kế thừa, không null (trừ `Nullable<T>`), `default` có mọi field bằng 0. Class là reference type: chia sẻ qua tham chiếu, có kế thừa, có thể null, object trên heap do GC quản lý. Chọn struct khi kiểu biểu diễn một giá trị nhỏ (≈ ≤ 16 byte), bất biến, được tạo rất nhiều và ít boxing; còn lại dùng class.
</details>

**2. `record` khác `class` ở điểm nào?**
<details><summary>Đáp án</summary>

Record là class được compiler sinh thêm: value equality (`Equals`, `GetHashCode`, `==` theo giá trị các property và cả kiểu runtime), `ToString` liệt kê property, `Deconstruct` (với positional record), hỗ trợ `with` qua method clone. Positional record mặc định có property `init` nên bất biến. Record vẫn là reference type.
</details>

**3. Biểu thức `with` hoạt động thế nào? Có phải deep copy?**
<details><summary>Đáp án</summary>

`with` gọi method clone sinh sẵn (copy constructor) để tạo bản sao, rồi gán các property được chỉ định (dùng `init` accessor). Đây là shallow copy: property kiểu reference (như `List<T>`) vẫn trỏ cùng object ở cả bản gốc và bản sao.
</details>

**4. `record struct` khác `readonly record struct` thế nào?**
<details><summary>Đáp án</summary>

Cả hai là value type có equality, `ToString`, `with` sinh sẵn. Với `record struct`, property positional là `get; set;` nên mutable. Với `readonly record struct`, property là `init` và mọi field readonly nên bất biến, tránh defensive copy. Thường nên dùng `readonly record struct`.
</details>

**5. Enum trong C# khác enum trong Java thế nào?**
<details><summary>Đáp án</summary>

Enum C# là tập hằng số nguyên có tên (mặc định `int`), là value type, không có field/method riêng, và ép được mọi giá trị số kể cả không khai báo (nên phải validate bằng `Enum.IsDefined`). Enum Java là class: mỗi hằng là một object, có field, constructor, method, không thể có giá trị ngoài danh sách. C# gắn hành vi cho enum bằng extension method/switch, hoặc dùng smart enum pattern.
</details>

**6. `[Flags]` dùng khi nào và có quy tắc gì?**
<details><summary>Đáp án</summary>

Khi một giá trị là tổ hợp nhiều lựa chọn độc lập (quyền, tùy chọn). Giá trị phải là lũy thừa của 2 để mỗi lựa chọn chiếm một bit, có `None = 0`; tổ hợp bằng `|`, kiểm tra bằng `&` hoặc `HasFlag`, tắt bằng `& ~`. Attribute `[Flags]` làm `ToString`/`Parse` hiển thị dạng `"A, B"`.
</details>

**7. Tại sao không nên dùng tuple trong public API?**
<details><summary>Đáp án</summary>

Tên phần tử tuple chỉ là metadata lúc compile, runtime chỉ có `Item1`, `Item2`. Serializer JSON và các ngôn ngữ/assembly khác không thấy tên, đổi tên/thứ tự dễ gây lỗi âm thầm, và khó mở rộng thêm field. Record có tên kiểu và property rõ ràng, dễ tiến hóa.
</details>

---

## 🏋️ Bài tập

### Cơ bản
1. Tạo `public record BookDto(string Isbn, string Title, decimal Price, IReadOnlyList<string> Authors)`. Tạo hai instance cùng dữ liệu và kiểm tra `==`. Giải thích kết quả rồi sửa để hai DTO cùng nội dung được coi là bằng nhau.
2. Viết `enum OrderStatus` và hàm `NextStatuses(OrderStatus)` trả về các trạng thái được phép chuyển tới (dùng switch expression).

### Trung bình
1. Viết `readonly record struct Money(decimal Amount, string Currency)` có toán tử `+` (ném lỗi khi khác currency), `*` với số lượng, và `ToString()` dạng `"350,000 VND"`. Viết `readonly record struct OrderId(Guid Value)` với `static OrderId New()`.
2. Viết `[Flags] enum Permission` cho bookstore; viết hàm `string Describe(Permission p)` liệt kê quyền bằng tiếng Việt, và hàm kiểm tra user có **đủ** một tập quyền yêu cầu.
3. Serialize một `Order` có `OrderStatus` ra JSON bằng `System.Text.Json`: lần đầu mặc định, lần sau với `JsonStringEnumConverter`. So sánh output.

### Nâng cao
1. Viết benchmark đơn giản (hoặc BenchmarkDotNet nếu đã cài): tạo 10 triệu `Point` dạng `class`, `struct` và `readonly record struct`, cộng tổng tọa độ. So sánh thời gian và số lần GC (`GC.CollectionCount(0)`).
2. Cài đặt **smart enum** `PaymentMethod` (class có `static readonly` instance `Cash`, `Card`, `EWallet`, mỗi cái có `Name`, `Fee(decimal amount)`), kèm `FromName(string)`. So sánh với enum + switch về khả năng mở rộng.

---

## 🔗 Tài liệu tham khảo

- [Structure types](https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/struct)
- [Choosing between class and struct](https://learn.microsoft.com/dotnet/standard/design-guidelines/choosing-between-class-and-struct)
- [Records](https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/record)
- [Nondestructive mutation (`with` expression)](https://learn.microsoft.com/dotnet/csharp/language-reference/operators/with-expression)
- [Enumeration types](https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/enum)
- [Tuple types](https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/value-tuples)
- [Use enumeration classes instead of enum types (smart enum)](https://learn.microsoft.com/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/enumeration-classes-over-enum-types)
