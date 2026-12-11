# Bài 2: Cú pháp & hệ thống kiểu ⭐

> Giai đoạn C#-1: C# Core · [← Bài trước](01-dotnet-platform.md) · [Roadmap](ROADMAP.md) · [Bài sau →](03-oop.md)

## 🎯 Mục tiêu

- Viết được chương trình C# hiện đại: **top-level statements**, `namespace` dạng file-scoped, `global using`.
- Khai báo biến, dùng `var` đúng chỗ, nắm các **kiểu dựng sẵn** (`int`, `long`, `decimal`, `bool`, `char`, `string`…) và khi nào chọn kiểu nào.
- Hiểu sâu **value type vs reference type**: lưu ở đâu, gán/truyền tham số thì chuyện gì xảy ra, **boxing/unboxing** tốn kém thế nào.
- Phân biệt `const`, `readonly`, `static readonly`.
- Dùng thành thạo toán tử (kể cả `??`, `?.`, `is`, `checked`), ép kiểu, `Parse`/`TryParse`.
- Viết control flow: `if`, vòng lặp, `switch` statement và **switch expression**.
- Truyền tham số `ref`/`out`/`in`, tham số tùy chọn và named argument.

---

## 🧰 Chuẩn bị

- Đã cài .NET 10 SDK và tạo được app console ([bài 1](01-dotnet-platform.md)).
- Tạo project thử: `dotnet new console -n Playground`, dán code từng mục vào `Program.cs` rồi `dotnet run`.

---

## 📚 Lý thuyết

### 1. Cấu trúc chương trình

**Top-level statements** (C# 9+): file `Program.cs` chứa thẳng câu lệnh, compiler tự bọc vào method `Main`.

```csharp
// Program.cs
using Bookstore.Domain;                     // using đặt đầu file

var book = new Book("Clean Code", 350_000m);
Console.WriteLine(book.Describe());

static void PrintLine() => Console.WriteLine(new string('-', 20));   // local function
PrintLine();
```

```csharp
// Book.cs — mọi type khác nằm ở file riêng, trong namespace
namespace Bookstore.Domain;                 // file-scoped namespace (C# 10+): áp cho cả file, bớt 1 cấp thụt lề

public class Book(string title, decimal price)   // primary constructor (C# 12+), học ở bài 3
{
    public string Describe() => $"{title} - {price:N0} đ";
}
```

| Khái niệm | Ghi chú |
|---|---|
| `namespace X;` | File-scoped (C# 10+). Dạng cũ `namespace X { ... }` vẫn hợp lệ nhưng thêm thụt lề |
| `using X;` | Import namespace cho file hiện tại |
| `global using X;` | Import cho **toàn project** (C# 10+); `ImplicitUsings` tự sinh các `global using` phổ biến |
| `using static System.Math;` | Gọi `Sqrt(2)` thay vì `Math.Sqrt(2)` |
| `using Money = decimal;` | Alias; từ C# 12 alias được cho **mọi kiểu** (tuple, array…) |
| Tên file | Không bắt buộc trùng tên class, nhưng nên một type chính một file, tên trùng nhau |

**Quy ước đặt tên** (theo Microsoft):

| Thành phần | Kiểu | Ví dụ |
|---|---|---|
| Class, struct, record, enum, method, property, namespace | `PascalCase` | `OrderService`, `GetTotal()`, `Title` |
| Interface | `I` + PascalCase | `IBookRepository` |
| Biến local, tham số | `camelCase` | `totalPrice`, `bookId` |
| Field private | `_camelCase` | `_repository` |
| Hằng số | `PascalCase` | `MaxPageSize` |

> ☕ **So với Java:** method viết **PascalCase** (`GetTotal()`, không phải `getTotal()`), không có checked exception trong chữ ký, và một file có thể chứa nhiều public type (nhưng không nên).

---

### 2. Biến và `var`

```csharp
int quantity = 3;              // khai báo tường minh
var title = "Domain-Driven Design";   // var: compiler suy ra kiểu string
var prices = new List<decimal> { 120_000m, 95_000m };
List<string> tags = new();     // target-typed new (C# 9+): kiểu lấy từ vế trái
List<string> authors = [];     // collection expression (C# 12+)

const int MaxItems = 100;      // hằng số compile-time
```

- `var` vẫn là **kiểu tĩnh**: `title` là `string` mãi mãi, gán `title = 5;` là lỗi biên dịch. Không giống `var` của JavaScript.
- `var` bắt buộc phải khởi tạo: `var x;` lỗi.
- Biến local phải được gán trước khi đọc (*definite assignment*), nếu không compiler báo lỗi.

**Khi nào dùng `var`:** khi kiểu đã hiển nhiên ở vế phải (`new`, ép kiểu, literal) hoặc tên kiểu quá dài. **Khi nào không:** khi vế phải là lời gọi method không rõ kiểu trả về (`var x = service.Process();` → người đọc phải đoán).

---

### 3. Các kiểu dựng sẵn

Mỗi từ khóa kiểu chỉ là **alias** của một type trong namespace `System`:

| Từ khóa | Kiểu .NET | Kích thước | Ghi chú / dùng khi |
|---|---|---|---|
| `bool` | `System.Boolean` | 1 byte | `true`/`false`, **không** chuyển ngầm từ số |
| `byte` / `sbyte` | `Byte` / `SByte` | 1 byte | `byte` là **không dấu** (0..255) |
| `short` / `ushort` | `Int16` / `UInt16` | 2 byte | |
| `int` / `uint` | `Int32` / `UInt32` | 4 byte | Mặc định cho số nguyên |
| `long` / `ulong` | `Int64` / `UInt64` | 8 byte | Id lớn, timestamp; literal `10L` |
| `float` | `Single` | 4 byte | Literal `1.5f`; ít dùng ở backend |
| `double` | `Double` | 8 byte | Tính toán khoa học, mặc định cho số thực |
| `decimal` | `Decimal` | 16 byte | **Tiền tệ**, literal `9.99m`, cơ số 10 chính xác |
| `char` | `Char` | 2 byte | Một UTF-16 code unit: `'A'` |
| `string` | `String` | reference | Chuỗi bất biến (bài 5) |
| `object` | `Object` | reference | Gốc của mọi kiểu |
| `nint` / `nuint` | `IntPtr` / `UIntPtr` | 4/8 byte | Kích thước theo nền tảng, dùng cho interop |

```csharp
Console.WriteLine(0.1 + 0.2 == 0.3);     // False  (double: sai số nhị phân)
Console.WriteLine(0.1m + 0.2m == 0.3m);  // True   (decimal: cơ số 10)

int a = 7, b = 2;
Console.WriteLine(a / b);                // 3      (chia nguyên, bỏ phần dư)
Console.WriteLine(a % b);                // 1
Console.WriteLine((double)a / b);        // 3.5

int max = int.MaxValue;
Console.WriteLine(max + 1);              // -2147483648 (tràn số, không báo lỗi!)
Console.WriteLine(1_000_000);            // dấu _ phân tách cho dễ đọc
Console.WriteLine(0xFF + 0b1010);        // hex + binary literal = 265
```

**Tràn số:** mặc định C# **không kiểm tra** tràn số nguyên (vì hiệu năng). Dùng `checked` khi tính tiền, số lượng:

```csharp
int stock = int.MaxValue;
try
{
    int next = checked(stock + 1);       // ném OverflowException
}
catch (OverflowException ex)
{
    Console.WriteLine(ex.Message);
}
// Hoặc bật cho cả project: <CheckForOverflowUnderflow>true</CheckForOverflowUnderflow>
```

> Quy tắc vàng ở backend: **tiền dùng `decimal`**, không bao giờ `double`/`float`. Khi lưu DB dùng `numeric(18,2)` (PostgreSQL) tương ứng.

> ☕ **So với Java:** C# có kiểu **không dấu** (`uint`, `ulong`, `byte` 0..255 trong khi Java `byte` có dấu); có `decimal` dựng sẵn thay cho `BigDecimal` (nhanh và tiện hơn nhiều, nhưng giới hạn 28–29 chữ số). Và quan trọng nhất: **không có primitive wrapper** như `Integer`, `int` chính là `System.Int32`, có method (`42.ToString()`), dùng thẳng trong generic `List<int>` mà không boxing.

---

### 4. Value type vs Reference type

Đây là khái niệm quan trọng nhất của bài. Mọi kiểu trong C# thuộc một trong hai nhóm:

| | **Value type** | **Reference type** |
|---|---|---|
| Gồm | Số, `bool`, `char`, `struct`, `enum`, `DateTime`, `decimal`, tuple `(int, string)` | `class`, `record`, `string`, `interface`, `delegate`, mảng `int[]`, `object` |
| Biến chứa | **Chính dữ liệu** | **Tham chiếu** (địa chỉ) tới object trên heap |
| Phép gán `a = b` | **Sao chép toàn bộ** giá trị | Sao chép tham chiếu → hai biến trỏ **cùng một object** |
| Giá trị mặc định | `0`, `false`, struct với mọi field = 0 | `null` |
| Kế thừa | Không (ngầm kế thừa `ValueType`) | Có |
| Nằm ở đâu | Inline nơi khai báo: stack (biến local) **hoặc** bên trong object trên heap (field) | Object luôn trên **heap**, GC quản lý |

```csharp
// Value type: copy giá trị
var p1 = new Point(1, 2);
var p2 = p1;            // copy
p2.X = 100;
Console.WriteLine(p1.X); // 1   ← p1 không bị ảnh hưởng

// Reference type: copy tham chiếu
var c1 = new Cart { Total = 10 };
var c2 = c1;            // c2 và c1 trỏ cùng object
c2.Total = 999;
Console.WriteLine(c1.Total); // 999 ← thay đổi qua c2 thấy ở c1

struct Point(int x, int y)
{
    public int X = x;
    public int Y = y;
}

class Cart
{
    public decimal Total;
}
```

```
        STACK (method hiện tại)                 HEAP
   ┌─────────────────────────────┐
   │ p1 │ X=1   Y=2              │
   │ p2 │ X=100 Y=2   (bản sao)  │
   │ c1 │ ref ──────────────────────────────►┌──────────────┐
   │ c2 │ ref ──────────────────────────────►│ Cart         │
   └─────────────────────────────┘           │ Total = 999  │
                                             └──────────────┘
```

> ⚠️ "Value type nằm trên stack" chỉ đúng với **biến local**. Một field `int` bên trong class nằm trên heap cùng object đó; một `int` bị lambda capture cũng lên heap. Phát biểu chính xác: value type được lưu **inline** tại nơi khai báo.

**Truyền tham số** mặc định là **by value**, tức copy *nội dung biến*:

```csharp
void Reset(int n, Cart cart)
{
    n = 0;               // chỉ sửa bản copy của số
    cart.Total = 0;      // sửa object mà tham chiếu trỏ tới → bên ngoài thấy
    cart = new Cart();   // chỉ đổi bản copy của tham chiếu → bên ngoài KHÔNG thấy
}

int count = 5;
var cart = new Cart { Total = 50 };
Reset(count, cart);
Console.WriteLine($"{count} {cart.Total}");   // 5 0
```

**Equality mặc định** cũng khác nhau: value type (struct) so sánh theo **giá trị** các field; class so sánh theo **tham chiếu** (cùng object hay không), trừ khi override (như `string`, `record`).

---

### 5. Boxing và Unboxing

**Boxing:** đưa một value type vào biến kiểu `object` (hoặc interface) → CLR **cấp phát một object trên heap** và copy giá trị vào. **Unboxing:** lấy giá trị ra, phải ép đúng kiểu gốc.

```csharp
int price = 42;
object boxed = price;          // boxing: cấp phát heap
int unboxed = (int)boxed;      // unboxing: kiểm tra kiểu + copy

// long l = (long)boxed;       // ❌ InvalidCastException: box chứa int, không phải long
long ok = (int)boxed;          // ✅ unbox về int rồi mới chuyển sang long

price = 100;
Console.WriteLine(boxed);      // 42 — box là một BẢN SAO độc lập
```

```
 stack                     heap
 price │ 42 │ ──box──►  ┌─────────────────────┐
 boxed │ ref│ ────────► │ [header][Int32] 42  │   ← object mới, GC phải dọn
                        └─────────────────────┘
```

Boxing ẩn thường gặp:

```csharp
using System.Collections;

var list = new ArrayList();      // collection cũ, lưu object
list.Add(1);                     // boxing mỗi lần Add  ❌
var good = new List<int> { 1 };  // generic: lưu int thật, không boxing ✅

IComparable c = 5;               // gán struct vào interface → boxing
object o = DayOfWeek.Monday;     // enum cũng là value type → boxing
```

**Tại sao quan trọng:** boxing trong vòng lặp nóng tạo hàng triệu object rác → GC chạy nhiều → độ trễ tăng. Generic của .NET (khác Java) giải quyết triệt để vấn đề này.

> ☕ **So với Java:** Java "autoboxing" `int → Integer` xảy ra **mỗi khi** bỏ số vào collection vì generic Java chỉ làm việc với object (type erasure). C# `List<int>` lưu `int` trực tiếp nhờ **reified generics** (bài 8). Boxing trong C# chỉ xảy ra khi bạn thật sự đưa value type vào `object`/interface.

---

### 6. Nullable value type

Value type không thể `null`. Muốn biểu diễn "không có giá trị" (cột DB nullable, field tùy chọn) dùng `T?` = `Nullable<T>`:

```csharp
int? discount = null;            // Nullable<int>
decimal? rating = 4.5m;

if (discount.HasValue)
    Console.WriteLine(discount.Value);

int applied = discount ?? 0;                 // ?? : lấy 0 nếu null
int alt = discount.GetValueOrDefault();      // 0
Console.WriteLine(discount + 10);            // in dòng trống: null + 10 vẫn là null
```

Với reference type, từ C# 8 có **nullable reference types**: `string?` nghĩa là "có thể null", `string` nghĩa là "không được null", compiler cảnh báo khi vi phạm. Đây là phân tích tĩnh, không đổi kiểu runtime. Chi tiết ở [bài 11](11-nullable-pattern-matching.md); từ giờ mọi code đều giả định `<Nullable>enable</Nullable>`.

```csharp
string title = "Refactoring";
string? subtitle = null;              // OK
// string isbn = null;                // ⚠️ warning CS8600
Console.WriteLine(subtitle?.Length);  // ?. : null nếu subtitle null, không ném lỗi
Console.WriteLine(subtitle?.Length ?? 0);
```

---

### 7. `const`, `readonly`, `static readonly`

```csharp
public class PricingRules
{
    public const int MaxPageSize = 100;                      // compile-time, ngầm static
    public static readonly TimeSpan CacheTtl = TimeSpan.FromMinutes(5);   // runtime, một lần
    private readonly decimal _vatRate;                       // gán trong constructor, theo instance

    public PricingRules(decimal vatRate)
    {
        _vatRate = vatRate;          // ✅ chỉ gán được ở đây hoặc ở initializer
    }

    public decimal WithVat(decimal price) => price * (1 + _vatRate);
    // public void Change() => _vatRate = 0;   // ❌ lỗi biên dịch
}
```

| | `const` | `static readonly` | `readonly` (instance) |
|---|---|---|---|
| Giá trị biết lúc | Compile-time | Runtime (khi type khởi tạo) | Runtime (trong constructor) |
| Kiểu cho phép | Số, `bool`, `char`, `string`, enum, `null` | Mọi kiểu | Mọi kiểu |
| Theo | Type (ngầm static) | Type | Từng object |
| Ví dụ | `MaxPageSize = 100` | `TimeSpan`, `Regex`, `HttpClient` dùng chung | Dependency được inject |

> ⚠️ `const` được **chép thẳng giá trị** vào assembly gọi nó. Nếu thư viện A đổi `public const int Version = 2` mà assembly B không build lại, B vẫn thấy `1`. Với giá trị public có thể đổi, dùng `static readonly`.

> `readonly` chỉ khóa **biến**, không khóa object: `readonly List<Book> _books` vẫn `Add` được. Muốn bất biến thật dùng `IReadOnlyList<T>`, `ImmutableArray<T>` (bài 7).

---

### 8. Toán tử

| Nhóm | Toán tử | Ghi chú |
|---|---|---|
| Số học | `+ - * / % ++ --` | `/` giữa hai số nguyên là chia nguyên |
| So sánh | `== != < > <= >=` | `==` với `string` so sánh **nội dung** |
| Logic | `&& \|\| !` | short-circuit |
| Bit | `& \| ^ ~ << >> >>>` | `>>>` (C# 11+) dịch phải không dấu |
| Null | `?.  ?[]  ??  ??=` | xem ví dụ |
| Kiểu | `is  as  typeof  sizeof  nameof` | |
| Gán | `= += -= *= /= ??=` … | |
| Điều kiện | `cond ? a : b` | |
| Range/Index | `^1  1..3` | phần tử cuối, lát cắt |

```csharp
string? coupon = null;
coupon ??= "NONE";                       // gán nếu đang null
Console.WriteLine(coupon);               // NONE

int[] scores = [5, 8, 2, 9, 7];
Console.WriteLine(scores[^1]);           // 7  (phần tử cuối)
Console.WriteLine(string.Join(",", scores[1..3]));   // 8,2 (từ index 1 đến trước 3)

object item = 42;
if (item is int n && n > 10)             // type pattern: kiểm tra + gán biến
    Console.WriteLine($"int lớn: {n}");

string? s = item as string;              // as: ép kiểu, trả null nếu không được (chỉ cho reference/nullable)
Console.WriteLine(s is null);            // True — luôn dùng "is null" thay vì "== null"
Console.WriteLine(nameof(scores));       // "scores" — an toàn khi đổi tên biến
```

---

### 9. Ép kiểu, Parse và TryParse

```csharp
int i = 10;
long l = i;                  // implicit: an toàn, không mất dữ liệu
double d = 9.99;
int truncated = (int)d;      // explicit: 9 (cắt phần thập phân, KHÔNG làm tròn)
int rounded = (int)Math.Round(d);           // 10
decimal money = (decimal)d;                 // double → decimal phải ép tường minh

// Chuỗi → số
int qty = int.Parse("12");                  // ném FormatException nếu sai định dạng
if (int.TryParse("12a", out int parsed))    // không ném, trả bool
    Console.WriteLine(parsed);
else
    Console.WriteLine("Số lượng không hợp lệ");

// Số → chuỗi
Console.WriteLine(qty.ToString());
Console.WriteLine(Convert.ToInt32("42"));   // Convert.* xử lý cả null → 0
```

Với dữ liệu đầu vào từ người dùng/file luôn dùng `TryParse`: không tốn chi phí exception. Chú ý **culture** khi parse số thập phân (`"1,5"` hay `"1.5"`) → [bài 5](05-string-datetime.md).

---

### 10. Control flow

```csharp
int stock = 3;

// if / else if / else — điều kiện bắt buộc là bool (không có "if (stock)")
if (stock == 0) Console.WriteLine("Hết hàng");
else if (stock < 5) Console.WriteLine("Sắp hết");
else Console.WriteLine("Còn hàng");

// for
for (int i = 0; i < 3; i++)
    Console.Write($"{i} ");

// foreach — duyệt mọi IEnumerable
string[] titles = ["SICP", "CLRS", "TAOCP"];
foreach (var t in titles)
{
    if (t == "CLRS") continue;
    Console.WriteLine(t);
}

// while / do-while
int retries = 0;
while (retries < 3) retries++;
do { retries--; } while (retries > 0);
```

**`switch` statement:** mỗi `case` phải kết thúc bằng `break`/`return`/`throw`/`goto` (không "rơi" xuống case dưới như C/Java). Có thể gộp nhiều nhãn và dùng pattern:

```csharp
static string Shipping(string country, decimal total)
{
    switch (country)
    {
        case "VN" when total >= 500_000m:     // case guard
            return "Miễn phí";
        case "VN":
            return "30.000 đ";
        case "US":
        case "CA":                            // gộp nhãn
            return "15 USD";
        default:
            return "Liên hệ";
    }
}
```

**Switch expression** (C# 8+): ngắn gọn, trả về giá trị, là cách viết ưu tiên khi "map giá trị → giá trị":

```csharp
static decimal DiscountRate(string? tier, int yearsAsMember) => tier switch
{
    "GOLD" => 0.15m,
    "SILVER" when yearsAsMember >= 3 => 0.10m,
    "SILVER" => 0.07m,
    null => 0m,
    _ => 0.02m                               // _ : discard, khớp mọi thứ còn lại
};

static string Classify(int quantity) => quantity switch
{
    < 0 => throw new ArgumentOutOfRangeException(nameof(quantity)),
    0 => "Không có",
    >= 1 and <= 10 => "Lẻ",                  // relational + logical pattern (C# 9+)
    > 10 => "Sỉ"
};

Console.WriteLine(DiscountRate("SILVER", 4));   // 0.10
Console.WriteLine(Classify(25));                // Sỉ
```

Nếu switch expression không bao phủ hết giá trị, compiler cảnh báo; lúc runtime gặp giá trị không khớp sẽ ném `SwitchExpressionException`. Pattern matching nâng cao (property, list, type pattern) ở [bài 11](11-nullable-pattern-matching.md).

> ☕ **So với Java:** switch expression của C# dùng `=>` và `_` thay cho `->` và `default`; không có fall-through ngầm ở cả hai dạng.

---

### 11. Method: tham số `ref`, `out`, `in`, optional, named

```csharp
// Optional + named argument
static decimal Total(decimal price, int quantity = 1, decimal discount = 0m)
    => price * quantity * (1 - discount);

Console.WriteLine(Total(100m));                        // 100
Console.WriteLine(Total(100m, discount: 0.1m));        // 90.0 — bỏ qua quantity bằng named arg

// out: method trả thêm giá trị (TryXxx pattern)
static bool TryParseIsbn(string input, out string normalized)
{
    normalized = input.Replace("-", "");
    return normalized.Length is 10 or 13;
}

if (TryParseIsbn("978-0-13-235088-4", out var isbn))
    Console.WriteLine(isbn);                           // 9780132350884

// ref: truyền chính biến (không copy), method sửa được biến của người gọi
static void AddStock(ref int stock, int amount) => stock += amount;
int current = 5;
AddStock(ref current, 3);
Console.WriteLine(current);                            // 8

// in: truyền tham chiếu chỉ đọc — tránh copy struct lớn
static double Length(in Vector3D v) => Math.Sqrt(v.X * v.X + v.Y * v.Y + v.Z * v.Z);
Console.WriteLine(Length(new Vector3D(1, 2, 2)));      // 3

// params: số lượng tham số tùy ý
static int Sum(params int[] values) => values.Sum();
Console.WriteLine(Sum(1, 2, 3));                       // 6

readonly record struct Vector3D(double X, double Y, double Z);
```

| Modifier | Người gọi phải gán trước? | Method phải gán? | Method sửa được biến gốc? |
|---|:-:|:-:|:-:|
| *(không)* | ✅ | ❌ | ❌ (chỉ sửa bản copy) |
| `ref` | ✅ | ❌ | ✅ |
| `out` | ❌ | ✅ trước khi return | ✅ |
| `in` | ✅ | ❌ | ❌ (chỉ đọc) |

Từ **C# 13**, `params` nhận được cả collection khác ngoài mảng, ví dụ `params ReadOnlySpan<int> values` (không cấp phát mảng) hoặc `params IEnumerable<string> items`.

> ☕ **So với Java:** Java chỉ có pass-by-value; C# có thêm `ref`/`out`/`in` để truyền chính biến. Ở backend, chủ yếu bạn gặp `out` trong pattern `TryParse`/`TryGetValue`; hạn chế tự viết `ref`.

---

### 12. Mảng cơ bản

```csharp
int[] quantities = new int[3];              // [0, 0, 0] — giá trị mặc định
string[] genres = ["Fiction", "Science"];  // collection expression (C# 12+)
int[,] grid = new int[2, 3];                // mảng 2 chiều (hình chữ nhật)
int[][] jagged = [[1], [2, 3]];             // mảng của mảng

Console.WriteLine(genres.Length);           // 2
Array.Sort(genres);
// genres[5] = "x";                         // ❌ IndexOutOfRangeException
```

Mảng là **reference type** có kích thước cố định. Ở backend bạn chủ yếu dùng `List<T>` và các collection khác (bài 7).

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Khắc phục |
|---|---|
| Dùng `double` cho tiền → `0.1 + 0.2 != 0.3` | `decimal` cho tiền tệ |
| Chia nguyên ngoài ý muốn: `5 / 2 == 2` | Ép một vế sang `decimal`/`double` |
| Tràn số im lặng khi cộng dồn số lượng | `checked(...)` hoặc bật `CheckForOverflowUnderflow` |
| Tưởng gán struct là chia sẻ, sửa bản copy rồi thắc mắc sao không đổi | Nhớ value type copy khi gán/truyền/trả về |
| Boxing trong vòng lặp (`ArrayList`, `object`, struct qua interface) | Dùng generic `List<T>`, constraint generic |
| Unbox sai kiểu: `(long)(object)42` | Unbox về đúng kiểu gốc rồi mới convert |
| `int.Parse` với input người dùng → exception tốn kém | `int.TryParse` |
| `public const` cho giá trị có thể đổi giữa các version | `public static readonly` |
| `var` mọi nơi làm code khó đọc | `var` khi kiểu hiển nhiên ở vế phải |
| `x == null` với type có overload `==` | `x is null` / `x is not null` |

Best practices:

- ✅ Bật `<Nullable>enable</Nullable>` và coi warning là lỗi.
- ✅ File-scoped namespace, một type một file, tên file trùng tên type.
- ✅ Ưu tiên switch expression khi ánh xạ giá trị; `switch` statement khi mỗi nhánh làm nhiều việc.
- ✅ `TryXxx` + `out var` cho thao tác có thể thất bại mà không phải lỗi bất thường.

---

## 💼 Câu hỏi phỏng vấn

**1. Value type và reference type khác nhau thế nào?**
<details><summary>Đáp án</summary>

Biến value type chứa chính dữ liệu; gán/truyền tham số là copy toàn bộ giá trị; mặc định không null; gồm số, `bool`, `char`, `struct`, `enum`. Biến reference type chứa tham chiếu tới object trên heap; gán là copy tham chiếu nên hai biến cùng trỏ một object; mặc định `null`; gồm `class`, `record`, `string`, mảng, interface, delegate. Value type được lưu inline nơi khai báo (stack nếu là biến local, trong object nếu là field), không phải "luôn ở stack".
</details>

**2. Boxing là gì? Tại sao nên tránh?**
<details><summary>Đáp án</summary>

Boxing là chuyển value type sang `object` hoặc interface: CLR cấp phát một object trên heap và copy giá trị vào. Unboxing là lấy giá trị ra, phải ép đúng kiểu gốc. Mỗi lần boxing là một allocation → tăng áp lực GC, chậm trong vòng lặp nóng. Tránh bằng generic (`List<int>` thay `ArrayList`), generic constraint thay vì truyền struct qua interface.
</details>

**3. `const` và `readonly` khác nhau thế nào?**
<details><summary>Đáp án</summary>

`const` là hằng compile-time, ngầm static, chỉ cho kiểu nguyên thủy/string/enum, giá trị được nhúng thẳng vào assembly gọi (đổi giá trị phải build lại mọi nơi dùng). `readonly` được gán lúc runtime, trong initializer hoặc constructor, dùng được với mọi kiểu, có thể theo instance hoặc `static readonly`. `readonly` chỉ khóa biến, không khóa trạng thái của object được tham chiếu.
</details>

**4. `ref`, `out`, `in` khác nhau thế nào?**
<details><summary>Đáp án</summary>

Cả ba đều truyền tham chiếu tới biến thay vì copy. `ref`: biến phải được gán trước, method đọc và sửa được. `out`: biến không cần gán trước, method bắt buộc gán trước khi return, dùng để trả thêm kết quả (`TryParse`). `in`: tham chiếu chỉ đọc, dùng để tránh copy struct lớn.
</details>

**5. `var` có phải dynamic typing không?**
<details><summary>Đáp án</summary>

Không. `var` là suy luận kiểu lúc compile: kiểu được xác định từ biểu thức khởi tạo và không đổi. Dynamic typing trong C# là từ khóa `dynamic`, bỏ qua kiểm tra kiểu lúc compile và resolve lúc runtime (hiếm dùng ở backend).
</details>

**6. Tại sao nên dùng `decimal` thay `double` cho tiền?**
<details><summary>Đáp án</summary>

`double` là số thực nhị phân (IEEE 754), không biểu diễn chính xác các số như 0.1 → sai số tích lũy khi cộng dồn. `decimal` dùng cơ số 10 với 28–29 chữ số có nghĩa, biểu diễn chính xác số thập phân, phù hợp tiền tệ. Đổi lại `decimal` chậm hơn và phạm vi nhỏ hơn `double`.
</details>

**7. Điều gì xảy ra khi cộng `int.MaxValue + 1`?**
<details><summary>Đáp án</summary>

Mặc định (unchecked) kết quả quấn vòng thành `int.MinValue` (-2147483648) mà không báo lỗi. Trong ngữ cảnh `checked` (từ khóa hoặc option `CheckForOverflowUnderflow`) sẽ ném `OverflowException`. Riêng biểu thức hằng số tràn sẽ bị compiler báo lỗi ngay.
</details>

**8. Switch expression khác switch statement ra sao?**
<details><summary>Đáp án</summary>

Switch expression là biểu thức trả về giá trị, cú pháp `x switch { pattern => value, _ => ... }`, mỗi nhánh là một biểu thức, compiler cảnh báo nếu không bao phủ hết và runtime ném `SwitchExpressionException` khi không khớp. Switch statement là câu lệnh, mỗi `case` chứa nhiều lệnh và phải kết thúc bằng `break`/`return`/`throw`. Cả hai đều hỗ trợ pattern và `when` guard.
</details>

---

## 🏋️ Bài tập

### Cơ bản
1. Viết chương trình đọc giá sách và số lượng từ console (`Console.ReadLine()`), dùng `decimal.TryParse`/`int.TryParse`, in tổng tiền định dạng `N0`. Nhập sai thì báo lỗi và hỏi lại.
2. Viết `static string Grade(double score)` dùng switch expression với relational pattern: `>= 8.5` → "Giỏi", `>= 7` → "Khá", `>= 5` → "Trung bình", còn lại "Yếu"; ném `ArgumentOutOfRangeException` nếu ngoài [0, 10].

### Trung bình
1. Viết đoạn code chứng minh khác biệt value/reference: một `struct BookStock { int Quantity; }` và `class BookStockRef`, truyền vào method sửa `Quantity`, in kết quả trước/sau. Thêm phiên bản dùng `ref` và giải thích.
2. Viết `static bool TryParseOrderCode(string input, out string prefix, out int number)` tách mã đơn dạng `"ORD-2026-00042"` thành `prefix = "ORD-2026"` và `number = 42`. Dùng index/range (`^`, `..`).
3. Viết hàm tính phí ship theo bảng: nội thành/ngoại thành × khối lượng × hạng thành viên, dùng switch expression trên **tuple** `(zone, tier) switch { ("HN", "GOLD") => ..., _ => ... }`.

### Nâng cao
1. Viết vòng lặp cộng 10 triệu số vào `ArrayList` và vào `List<int>`, đo thời gian bằng `Stopwatch` và đếm số lần GC bằng `GC.CollectionCount(0)` trước/sau. Giải thích kết quả bằng boxing.
2. Tạo thư viện `Bookstore.Constants` có `public const int ApiVersion = 1;` và một console app tham chiếu nó. Đổi thành `2`, chỉ build lại thư viện (copy dll thủ công), chạy app → quan sát. Lặp lại với `static readonly` và giải thích.

---

## 🔗 Tài liệu tham khảo

- [A tour of C#](https://learn.microsoft.com/dotnet/csharp/tour-of-csharp/)
- [Top-level statements](https://learn.microsoft.com/dotnet/csharp/fundamentals/program-structure/top-level-statements)
- [Built-in types](https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/built-in-types)
- [Value types](https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/value-types) · [Reference types](https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/reference-types)
- [Boxing and unboxing](https://learn.microsoft.com/dotnet/csharp/programming-guide/types/boxing-and-unboxing)
- [Switch expression](https://learn.microsoft.com/dotnet/csharp/language-reference/operators/switch-expression)
- [Method parameters (ref, out, in, params)](https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/method-parameters)
- [C# identifier naming rules and conventions](https://learn.microsoft.com/dotnet/csharp/fundamentals/coding-style/identifier-names)
