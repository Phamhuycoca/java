# Bài 5: String & Date/Time

> Giai đoạn C#-1: C# Core · [← Bài trước](04-struct-record-enum.md) · [Roadmap](ROADMAP.md) · [Bài sau →](06-exception.md)

## 🎯 Mục tiêu

- Hiểu `string` là **reference type bất biến** nhưng so sánh theo **nội dung**; biết interning.
- Dùng thành thạo **string interpolation**, format specifier, verbatim string và **raw string literal** (C# 11+).
- So sánh chuỗi đúng cách với `StringComparison` và hiểu vì sao **culture** gây bug.
- Biết khi nào cần `StringBuilder`, và `Span<char>` để làm gì (mức giới thiệu).
- Phân biệt `DateTime`, `DateTimeOffset`, `DateOnly`, `TimeOnly`, `TimeSpan`; xử lý **múi giờ** bằng `TimeZoneInfo`.
- Dùng **`TimeProvider`** (.NET 8+) để code phụ thuộc thời gian test được.
- Format và parse ngày giờ, số an toàn với `CultureInfo`.

---

## 🧰 Chuẩn bị

- [Bài 2](02-syntax-types.md) (kiểu dựng sẵn, value vs reference) và [bài 4](04-struct-record-enum.md) (struct).
- Nếu đã học Java: [String](../01-java-core/04-string.md) và [java.time](../01-java-core/05-java-time.md).

---

## 📚 Lý thuyết

### 1. `string`: bất biến, so sánh theo nội dung

`string` (= `System.String`) là chuỗi các ký tự UTF-16, **reference type** nhưng:

- **Bất biến (immutable):** mọi method "sửa" (`Replace`, `ToUpper`, `Trim`, `+`) đều trả về **chuỗi mới**.
- **`==` so sánh nội dung**, không so tham chiếu (operator đã được overload).

```csharp
string title = "clean code";
title.ToUpper();                       // ❌ vô nghĩa: kết quả bị bỏ đi
title = title.ToUpper();               // ✅ gán lại
Console.WriteLine(title);              // CLEAN CODE

string a = "book";
string b = new string(['b', 'o', 'o', 'k']);
Console.WriteLine(a == b);                       // True  — nội dung giống nhau
Console.WriteLine(ReferenceEquals(a, b));        // False — hai object khác nhau
Console.WriteLine(ReferenceEquals(a, "book"));   // True  — literal được intern (dùng chung)
```

**Interning:** mọi string literal giống nhau trong chương trình được dùng chung một object (*intern pool*). Chuỗi tạo lúc runtime thì không, trừ khi gọi `string.Intern(...)` (hiếm khi cần).

**Tại sao bất biến?** An toàn khi chia sẻ giữa nhiều thread, dùng làm key của `Dictionary` (hash không đổi), interning được, và tránh bị sửa ngầm khi truyền qua method.

> ☕ **So với Java:** Java `==` trên `String` so **tham chiếu** (phải dùng `.equals()`); C# `==` so **nội dung**. Đây là lỗi kinh điển khi chuyển qua lại giữa hai ngôn ngữ.

---

### 2. Các thao tác thường dùng

```csharp
string raw = "  Clean Code: A Handbook  ";

Console.WriteLine(raw.Trim());                          // "Clean Code: A Handbook"
Console.WriteLine(raw.Length);                          // 26
Console.WriteLine(raw.Trim().Split(':')[0]);            // "Clean Code"
Console.WriteLine(raw.Contains("code", StringComparison.OrdinalIgnoreCase)); // True
Console.WriteLine(raw.Trim().StartsWith("Clean", StringComparison.Ordinal)); // True
Console.WriteLine(raw.Replace(" ", ""));                // "CleanCode:AHandbook"
Console.WriteLine(raw.Trim()[..10]);                    // "Clean Code" (range, như Substring(0, 10))
Console.WriteLine(raw.IndexOf(':'));                    // 12

string? input = "   ";
Console.WriteLine(string.IsNullOrEmpty(input));         // False
Console.WriteLine(string.IsNullOrWhiteSpace(input));    // True ← dùng cái này để validate

string[] tags = ["csharp", "dotnet", "backend"];
Console.WriteLine(string.Join(", ", tags));             // "csharp, dotnet, backend"
Console.WriteLine("x".PadLeft(5, '.'));                 // "....x"
Console.WriteLine(string.Concat("ISBN-", 42));          // "ISBN-42"

var parts = "a,,b, c".Split(',', StringSplitOptions.RemoveEmptyEntries | StringSplitOptions.TrimEntries);
Console.WriteLine(string.Join("|", parts));             // "a|b|c"
```

---

### 3. Interpolation, format, verbatim, raw string

```csharp
var book = (Title: "Refactoring", Price: 420_000m, Stock: 3, Rating: 0.925);

Console.WriteLine($"{book.Title} giá {book.Price:N0} đ");          // Refactoring giá 420,000 đ
Console.WriteLine($"Rating: {book.Rating:P1}");                     // Rating: 92.5%
Console.WriteLine($"|{book.Title,-15}|{book.Stock,5}|");            // căn trái 15, căn phải 5
Console.WriteLine($"Mã: {42:D6}");                                  // Mã: 000042
Console.WriteLine($"{book.Price:C0}");                              // tiền tệ theo culture hiện tại
Console.WriteLine($"{(book.Stock > 0 ? "Còn hàng" : "Hết")}");      // biểu thức điều kiện cần ngoặc
Console.WriteLine($"{{literal braces}}");                          // {literal braces}
```

| Specifier | Ý nghĩa | Ví dụ (`en-US`) |
|---|---|---|
| `N0`, `N2` | Số có phân tách hàng nghìn | `420,000` |
| `C`, `C0` | Tiền tệ theo culture | `$420,000` |
| `P1` | Phần trăm (nhân 100) | `92.5%` |
| `D6` | Số nguyên đệm 0 | `000042` |
| `F2` | Cố định 2 chữ số thập phân | `3.14` |
| `X` | Hex | `FF` |

**Verbatim string** `@"..."`: không xử lý escape `\`, hợp cho đường dẫn Windows và regex:

```csharp
var path = @"C:\data\books.csv";       // thay vì "C:\\data\\books.csv"
var regex = @"^\d{3}-\d{10}$";
```

**Raw string literal (C# 11+)** `"""..."""`: viết JSON, SQL, HTML nhiều dòng mà không cần escape gì. Thụt lề tính theo vị trí dấu `"""` đóng:

```csharp
var isbn = "9780132350884";

var sql = """
    SELECT b.id, b.title, b.price
    FROM books b
    WHERE b.isbn = @isbn
    ORDER BY b.title
    """;

// Interpolated raw string: số dấu $ = số dấu { cần để mở biểu thức
// → $$ cho phép viết { } của JSON như ký tự thường, còn {{...}} là biểu thức
var json = $$"""
    {
      "isbn": "{{isbn}}",
      "tags": ["csharp", "clean-code"]
    }
    """;

Console.WriteLine(sql);
Console.WriteLine(json);
```

> ⚠️ Raw string giúp **viết** SQL dễ, nhưng đừng nối giá trị người dùng vào SQL bằng interpolation (SQL injection). Luôn dùng tham số (`@isbn`), sẽ học ở giai đoạn EF Core/Dapper.

> ☕ **So với Java:** raw string literal ≈ text block `"""` (Java 15+), nhưng C# có thêm interpolation ngay trong đó. Java không có string interpolation dựng sẵn (phải `formatted()`/`String.format`).

---

### 4. So sánh chuỗi và culture

So sánh chuỗi có hai loại:

| Loại | Cách so | Dùng khi |
|---|---|---|
| **Ordinal** | So từng mã UTF-16, nhanh, có thể đoán trước | Định danh, key, mã ISBN, email, header, path, so sánh kỹ thuật |
| **Culture-sensitive** | Theo quy tắc ngôn ngữ (dấu, thứ tự chữ cái) | Sắp xếp/hiển thị cho người dùng |

```csharp
string a = "dotnet", b = "DOTNET";

Console.WriteLine(a.Equals(b, StringComparison.OrdinalIgnoreCase));   // True ✅
Console.WriteLine(string.Equals(a, b, StringComparison.Ordinal));     // False
Console.WriteLine(a.ToLower() == b.ToLower());                        // True nhưng ❌: cấp phát 2 chuỗi, phụ thuộc culture

// Dictionary không phân biệt hoa thường
var stockByIsbn = new Dictionary<string, int>(StringComparer.OrdinalIgnoreCase)
{
    ["ABC-1"] = 5
};
Console.WriteLine(stockByIsbn["abc-1"]);   // 5
```

**Bẫy culture kinh điển:** "Turkish i": trong culture `tr-TR`, `"i".ToUpper()` là `"İ"` (có chấm), nên `"file".ToUpper() == "FILE"` sai. Với so sánh kỹ thuật, dùng `Ordinal*` hoặc `ToUpperInvariant()`.

**Parse/format số phụ thuộc culture:**

```csharp
using System.Globalization;

var vi = CultureInfo.GetCultureInfo("vi-VN");
var us = CultureInfo.GetCultureInfo("en-US");

Console.WriteLine(1234.5m.ToString("N1", vi));              // 1.234,5
Console.WriteLine(1234.5m.ToString("N1", us));              // 1,234.5

Console.WriteLine(decimal.Parse("1,5", vi));                // 1.5
Console.WriteLine(decimal.Parse("1,5", us));                // 15  ← dấu phẩy bị hiểu là phân tách nghìn!
Console.WriteLine(decimal.Parse("1.5", CultureInfo.InvariantCulture));   // 1.5 ✅ cho dữ liệu máy đọc
```

Quy tắc:

- Dữ liệu **cho máy** (file CSV, config, log, API): `CultureInfo.InvariantCulture`.
- Dữ liệu **cho người** (UI, email): culture của người dùng.
- Server/container có thể có culture khác máy dev → bug chỉ xuất hiện trên production. Image Linux nhỏ thường bật `InvariantGlobalization`; tránh phụ thuộc culture ngầm định.

---

### 5. `StringBuilder` và `Span<char>`

Vì string bất biến, nối chuỗi trong vòng lặp tạo ra rất nhiều chuỗi trung gian (O(n²) byte copy):

```csharp
using System.Text;

var titles = Enumerable.Range(1, 1000).Select(i => $"Book {i}");

// ❌ Mỗi vòng tạo một chuỗi mới
string slow = "";
foreach (var t in titles) slow += t + ";";

// ✅ StringBuilder: buffer có thể giãn, chỉ tạo string cuối cùng
var sb = new StringBuilder(capacity: 16_000);
foreach (var t in titles) sb.Append(t).Append(';');
string fast = sb.ToString();

// ✅ Thường gọn nhất: dùng API có sẵn
string joined = string.Join(';', titles);
Console.WriteLine(fast.Length == slow.Length);   // True
```

| Trường hợp | Dùng |
|---|---|
| Nối vài chuỗi cố định | `+` hoặc interpolation (compiler tối ưu sẵn) |
| Nối trong vòng lặp, số lần không biết trước | `StringBuilder` |
| Nối một collection với dấu phân cách | `string.Join` |

**`Span<char>` / `ReadOnlySpan<char>`** — "cửa sổ" nhìn vào một vùng bộ nhớ có sẵn, **không cấp phát** chuỗi con:

```csharp
ReadOnlySpan<char> code = "ORD-2026-00042".AsSpan();
ReadOnlySpan<char> numberPart = code[^5..];          // "00042", không tạo string mới
int orderNumber = int.Parse(numberPart);             // Parse nhận span trực tiếp
Console.WriteLine(orderNumber);                       // 42
```

Ở giai đoạn này chỉ cần biết: span giúp xử lý chuỗi ở code nóng (parser, middleware) mà không tạo rác. Chi tiết `Span<T>`, `Memory<T>`, `string.Create` ở [bài 14](14-performance-memory.md).

---

### 6. Ngày giờ: chọn đúng kiểu

```
Thời điểm tuyệt đối (khi nào sự kiện xảy ra)  ──► DateTimeOffset (hoặc DateTime UTC)
Ngày theo lịch, không có giờ (ngày sinh, ngày phát hành)  ──► DateOnly
Giờ trong ngày, không có ngày (giờ mở cửa)   ──► TimeOnly
Khoảng thời gian (30 phút, 2 ngày)           ──► TimeSpan
Quy tắc múi giờ (Asia/Ho_Chi_Minh)            ──► TimeZoneInfo
```

| Kiểu | Chứa | Ví dụ bookstore |
|---|---|---|
| `DateTime` | Ngày + giờ + `Kind` (`Utc`/`Local`/`Unspecified`) | Code cũ; dùng được nếu **luôn UTC** |
| `DateTimeOffset` | Ngày + giờ + **độ lệch** so với UTC | `Order.CreatedAt`, `PaidAt` |
| `DateOnly` (.NET 6+) | Chỉ ngày | `Book.PublishedOn`, `Author.BirthDate` |
| `TimeOnly` (.NET 6+) | Chỉ giờ | Giờ mở cửa cửa hàng |
| `TimeSpan` | Khoảng thời gian | Thời hạn giữ hàng 15 phút |

**Vấn đề của `DateTime`:** `Kind` dễ bị mất hoặc hiểu sai. `DateTime.Now` là giờ local của **server** (server ở Singapore, container ở UTC…), và một `DateTime` đọc từ DB/JSON thường thành `Unspecified` → không ai biết đó là giờ nào.

```csharp
var nowLocal = DateTime.Now;              // ❌ ở backend: phụ thuộc múi giờ server
var nowUtc = DateTime.UtcNow;             // ✅ nếu dùng DateTime thì luôn UTC
var now = DateTimeOffset.UtcNow;          // ✅ rõ ràng nhất: 2026-12-11T03:15:00+00:00

Console.WriteLine(nowUtc.Kind);           // Utc
Console.WriteLine(now.Offset);            // 00:00:00

var publishedOn = new DateOnly(2008, 8, 1);
var openAt = new TimeOnly(8, 30);
var holdFor = TimeSpan.FromMinutes(15);

Console.WriteLine(publishedOn.AddYears(1));            // 8/1/2009 (định dạng theo culture)
Console.WriteLine(now + holdFor > now);                // True
Console.WriteLine((new DateOnly(2026, 12, 31).DayNumber - publishedOn.DayNumber) + " ngày");
```

> 💡 Với PostgreSQL + Npgsql (giai đoạn 2): cột `timestamp with time zone` chỉ nhận `DateTime` có `Kind = Utc` hoặc `DateTimeOffset` offset 0; `date` map sang `DateOnly`. Lưu UTC, chỉ đổi sang giờ địa phương khi **hiển thị**.

---

### 7. Múi giờ với `TimeZoneInfo`

Offset (+07:00) **không phải** múi giờ: một múi giờ có thể đổi offset theo mùa (daylight saving). Muốn đổi giờ đúng phải dùng `TimeZoneInfo`.

```csharp
// Từ .NET 6, ID IANA ("Asia/Ho_Chi_Minh") dùng được cả trên Windows lẫn Linux
var vnZone = TimeZoneInfo.FindSystemTimeZoneById("Asia/Ho_Chi_Minh");
var nyZone = TimeZoneInfo.FindSystemTimeZoneById("America/New_York");

var orderPlaced = new DateTimeOffset(2026, 12, 11, 3, 0, 0, TimeSpan.Zero);   // 03:00 UTC

var vnTime = TimeZoneInfo.ConvertTime(orderPlaced, vnZone);
var nyTime = TimeZoneInfo.ConvertTime(orderPlaced, nyZone);
Console.WriteLine(vnTime);   // 12/11/2026 10:00:00 AM +07:00
Console.WriteLine(nyTime);   // 12/10/2026 10:00:00 PM -05:00 (mùa đông, EST)

// "Hôm nay" theo giờ Việt Nam — đừng dùng ngày theo UTC cho báo cáo doanh thu ngày
var todayVn = DateOnly.FromDateTime(TimeZoneInfo.ConvertTime(DateTimeOffset.UtcNow, vnZone).DateTime);
Console.WriteLine(todayVn);
```

> ☕ **So với Java:** `DateTimeOffset` ≈ `OffsetDateTime`/`Instant`, `DateOnly` ≈ `LocalDate`, `TimeOnly` ≈ `LocalTime`, `TimeSpan` ≈ `Duration`, `TimeZoneInfo` ≈ `ZoneId`. .NET **không có** kiểu tương đương `ZonedDateTime` (thời điểm + vùng IANA) và `Period` (khoảng theo lịch: "1 tháng"). Cần mô hình hóa lịch phức tạp có thể dùng thư viện **NodaTime** (thiết kế giống `java.time`). Xem [java.time](../01-java-core/05-java-time.md).

---

### 8. Format và parse ngày giờ

```csharp
using System.Globalization;

var paidAt = new DateTimeOffset(2026, 12, 11, 10, 5, 30, TimeSpan.FromHours(7));

Console.WriteLine(paidAt.ToString("O"));                                       // 2026-12-11T10:05:30.0000000+07:00 (ISO 8601, round-trip)
Console.WriteLine(paidAt.ToString("yyyy-MM-dd HH:mm", CultureInfo.InvariantCulture));   // 2026-12-11 10:05
Console.WriteLine(paidAt.ToString("dddd, dd/MM/yyyy", CultureInfo.GetCultureInfo("vi-VN"))); // Thứ Sáu, 11/12/2026

// Parse định dạng cố định: dùng ParseExact / TryParseExact + InvariantCulture
if (DateOnly.TryParseExact("11/12/2026", "dd/MM/yyyy", CultureInfo.InvariantCulture,
        DateTimeStyles.None, out var deliveryDate))
{
    Console.WriteLine(deliveryDate.ToString("yyyy-MM-dd"));                    // 2026-12-11
}

var parsed = DateTimeOffset.Parse("2026-12-11T03:05:30Z", CultureInfo.InvariantCulture);
Console.WriteLine(parsed.Offset);                                              // 00:00:00
```

- Giao tiếp giữa hệ thống (JSON, log, DB dạng text): **ISO 8601** (`"O"`), `System.Text.Json` mặc định đã dùng định dạng này.
- Chú ý `MM` (tháng) khác `mm` (phút), `HH` (24h) khác `hh` (12h).

---

### 9. `TimeProvider` — thời gian có thể test

Code gọi thẳng `DateTimeOffset.UtcNow` không test được: "đơn hàng hết hạn sau 15 phút" phải chờ 15 phút thật? **`TimeProvider`** (.NET 8+) là abstraction của đồng hồ, inject qua constructor:

```csharp
public sealed class ReservationService(TimeProvider clock)
{
    private static readonly TimeSpan HoldDuration = TimeSpan.FromMinutes(15);

    public DateTimeOffset Reserve() => clock.GetUtcNow() + HoldDuration;

    public bool IsExpired(DateTimeOffset expiresAt) => clock.GetUtcNow() >= expiresAt;
}
```

```csharp
// Production: đồng hồ thật (ở ASP.NET Core: services.AddSingleton(TimeProvider.System))
var service = new ReservationService(TimeProvider.System);
var expiresAt = service.Reserve();
Console.WriteLine(service.IsExpired(expiresAt));   // False
```

```csharp
// Test: package Microsoft.Extensions.TimeProvider.Testing
using Microsoft.Extensions.Time.Testing;

var fake = new FakeTimeProvider(new DateTimeOffset(2026, 12, 11, 3, 0, 0, TimeSpan.Zero));
var sut = new ReservationService(fake);

var expiry = sut.Reserve();
fake.Advance(TimeSpan.FromMinutes(16));            // "tua" đồng hồ, không cần chờ
Console.WriteLine(sut.IsExpired(expiry));          // True
```

`TimeProvider` còn cung cấp `GetLocalNow()`, `LocalTimeZone`, `CreateTimer`, `GetTimestamp()`; `Task.Delay` và `CancellationTokenSource` cũng có overload nhận `TimeProvider` (.NET 8+).

> ☕ **So với Java:** `TimeProvider` ≈ `java.time.Clock` (`Clock.systemUTC()` / `Clock.fixed(...)`).

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Khắc phục |
|---|---|
| Gọi `s.Trim()`/`s.Replace()` mà không gán lại | String bất biến: `s = s.Trim()` |
| `+=` chuỗi trong vòng lặp lớn | `StringBuilder` hoặc `string.Join` |
| So sánh không phân biệt hoa thường bằng `ToLower()` | `StringComparison.OrdinalIgnoreCase`, `StringComparer.OrdinalIgnoreCase` |
| `decimal.Parse`/`ToString` không truyền culture cho dữ liệu máy đọc | `CultureInfo.InvariantCulture` |
| Nối giá trị người dùng vào SQL bằng interpolation | Tham số hóa query |
| `DateTime.Now` ở backend | `DateTimeOffset.UtcNow` hoặc `TimeProvider.GetUtcNow()` |
| Lưu giờ local vào DB | Lưu UTC, đổi múi giờ khi hiển thị |
| Dùng `DateTime` cho ngày sinh → lệch 1 ngày khi đổi múi giờ | `DateOnly` |
| Coi offset `+07:00` là múi giờ | `TimeZoneInfo` với ID IANA |
| Nhầm `mm` và `MM` trong format | `MM` = tháng, `mm` = phút |
| Gọi thẳng `UtcNow` trong logic nghiệp vụ → không test được | Inject `TimeProvider` |

Best practices:

- ✅ `string.IsNullOrWhiteSpace` để validate input chuỗi.
- ✅ Raw string literal cho SQL/JSON mẫu trong code và test.
- ✅ Mọi thời điểm trong hệ thống là UTC (`DateTimeOffset`), `DateOnly` cho ngày theo lịch.
- ✅ Ghi rõ culture ở mọi chỗ parse/format: invariant cho máy, culture người dùng cho hiển thị.

---

## 💼 Câu hỏi phỏng vấn

**1. Tại sao `string` là reference type nhưng `==` lại so sánh nội dung?**
<details><summary>Đáp án</summary>

`string` là class nên là reference type, nhưng lớp `String` overload toán tử `==`/`!=` và override `Equals` để so sánh theo từng ký tự. Vì string bất biến nên hành vi giống value type là an toàn. Muốn so tham chiếu phải dùng `ReferenceEquals`. Khác Java, nơi `==` trên String so tham chiếu.
</details>

**2. Khi nào dùng `StringBuilder`?**
<details><summary>Đáp án</summary>

Khi nối chuỗi nhiều lần với số lần không biết trước (vòng lặp), vì mỗi lần `+` tạo string mới và copy toàn bộ nội dung cũ (tổng chi phí O(n²)). `StringBuilder` dùng buffer có thể giãn và chỉ tạo string ở `ToString()`. Với vài phép nối cố định, `+`/interpolation đủ tốt; với collection, `string.Join` gọn hơn.
</details>

**3. `StringComparison.Ordinal` và `CurrentCulture` khác nhau thế nào? Mặc định nên dùng gì?**
<details><summary>Đáp án</summary>

Ordinal so sánh giá trị mã UTF-16 từng ký tự: nhanh, kết quả không phụ thuộc máy chạy. CurrentCulture so theo quy tắc ngôn ngữ của culture hiện tại (dấu, thứ tự chữ cái, Turkish i) nên kết quả đổi theo môi trường. Với định danh, key, so sánh kỹ thuật dùng `Ordinal`/`OrdinalIgnoreCase`; chỉ dùng culture khi sắp xếp/hiển thị cho người dùng.
</details>

**4. `DateTime` và `DateTimeOffset` khác nhau thế nào? Backend nên dùng cái nào?**
<details><summary>Đáp án</summary>

`DateTime` chỉ có ngày giờ và cờ `Kind` (Utc/Local/Unspecified), dễ mất thông tin múi giờ khi serialize hoặc đọc từ DB. `DateTimeOffset` lưu thêm độ lệch so với UTC nên luôn xác định đúng một thời điểm tuyệt đối. Backend nên dùng `DateTimeOffset` (hoặc `DateTime` nhưng nhất quán là UTC) và lưu UTC vào DB.
</details>

**5. Khi nào dùng `DateOnly`/`TimeOnly`?**
<details><summary>Đáp án</summary>

`DateOnly` cho ngày theo lịch không gắn giờ/múi giờ: ngày sinh, ngày phát hành, ngày hiệu lực. Dùng `DateTime` cho các giá trị này dễ gây lệch một ngày khi chuyển múi giờ. `TimeOnly` cho giờ trong ngày lặp lại (giờ mở cửa). Cả hai có từ .NET 6 và map sang `date`/`time` trong PostgreSQL.
</details>

**6. `TimeProvider` giải quyết vấn đề gì?**
<details><summary>Đáp án</summary>

Code gọi trực tiếp `DateTime.UtcNow` phụ thuộc đồng hồ hệ thống nên không test được logic theo thời gian (hết hạn, lịch). `TimeProvider` (.NET 8) là abstraction của đồng hồ và timer: production inject `TimeProvider.System`, test dùng `FakeTimeProvider` để đặt và tua thời gian một cách tất định.
</details>

**7. Raw string literal là gì? `$$"""` nghĩa là gì?**
<details><summary>Đáp án</summary>

Raw string literal (C# 11) bắt đầu và kết thúc bằng ít nhất ba dấu `"`, không xử lý escape, hỗ trợ nhiều dòng và tự bỏ phần thụt lề theo vị trí dấu đóng. Khi kèm interpolation, số dấu `$` cho biết cần bao nhiêu dấu `{` liên tiếp để mở một biểu thức: với `$$`, `{` đơn là ký tự thường (tiện viết JSON) còn `{{expr}}` là biểu thức.
</details>

---

## 🏋️ Bài tập

### Cơ bản
1. Viết `static string Slugify(string title)`: `"Clean Code: A Handbook!"` → `"clean-code-a-handbook"` (bỏ ký tự đặc biệt, gộp khoảng trắng, chữ thường invariant). Mở rộng: bỏ dấu tiếng Việt (`"Lập trình C#"` → `"lap-trinh-c"`) bằng `string.Normalize(NormalizationForm.FormD)`.
2. In bảng 5 cuốn sách dạng cột thẳng hàng (tên căn trái 25 ký tự, giá căn phải định dạng `N0`) bằng interpolation alignment.

### Trung bình
1. Đọc một chuỗi CSV nhiều dòng (viết bằng raw string literal) dạng `isbn;title;price;publishedOn` với giá kiểu `"350000.50"` và ngày `"2008-08-01"`. Parse sang `record Book(string Isbn, string Title, decimal Price, DateOnly PublishedOn)` dùng `InvariantCulture`, bỏ qua dòng lỗi và báo lại số dòng lỗi.
2. Viết hàm `DailyRevenue(IEnumerable<(DateTimeOffset PaidAt, decimal Amount)> payments, TimeZoneInfo zone)` trả về doanh thu theo **ngày địa phương** (`DateOnly`). Kiểm tra với một giao dịch lúc 20:00 UTC (đã là ngày hôm sau ở Việt Nam).

### Nâng cao
1. Viết `ReservationService` giữ sách 15 phút dùng `TimeProvider`; viết test (xUnit hoặc chỉ `Program.cs`) với `FakeTimeProvider` cho các trường hợp: còn hạn, vừa hết hạn đúng 15:00, gia hạn thêm 5 phút.
2. So sánh hiệu năng ba cách nối 100.000 chuỗi: `+=`, `StringBuilder`, `string.Join` (dùng `Stopwatch` hoặc BenchmarkDotNet), kèm số byte cấp phát (`GC.GetAllocatedBytesForCurrentThread()`). Viết hàm tách mã đơn `"ORD-2026-00042"` bằng `ReadOnlySpan<char>` không cấp phát chuỗi con.

---

## 🔗 Tài liệu tham khảo

- [Strings (C# programming guide)](https://learn.microsoft.com/dotnet/csharp/programming-guide/strings/)
- [String interpolation](https://learn.microsoft.com/dotnet/csharp/language-reference/tokens/interpolated) · [Raw string literals](https://learn.microsoft.com/dotnet/csharp/language-reference/tokens/raw-string)
- [Best practices for comparing strings](https://learn.microsoft.com/dotnet/standard/base-types/best-practices-strings)
- [Standard numeric format strings](https://learn.microsoft.com/dotnet/standard/base-types/standard-numeric-format-strings)
- [Choose between DateTime, DateOnly, DateTimeOffset, TimeSpan, TimeOnly, and TimeZoneInfo](https://learn.microsoft.com/dotnet/standard/datetime/choosing-between-datetime)
- [Custom date and time format strings](https://learn.microsoft.com/dotnet/standard/base-types/custom-date-and-time-format-strings)
- [What is TimeProvider?](https://learn.microsoft.com/dotnet/standard/datetime/timeprovider-overview)
- [NodaTime](https://nodatime.org/)
