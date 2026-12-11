# Bài 6: Exception ⭐

> Giai đoạn C#-1: C# Core · [← Bài trước](05-string-datetime.md) · [Roadmap](ROADMAP.md) · [Bài sau →](07-collections.md)

## 🎯 Mục tiêu

Sau bài này bạn sẽ:

- Hiểu **cây phân cấp exception** trong .NET và cách CLR tìm `catch` phù hợp (stack unwinding).
- Viết đúng `try`/`catch`/`finally`, dùng **exception filter `when`** và `throw` expression.
- Phân biệt `throw;` với `throw ex;` (giữ hay mất stack trace) — câu hỏi phỏng vấn kinh điển.
- Thiết kế **custom exception** đúng chuẩn và dùng các guard helper như `ArgumentNullException.ThrowIfNull`.
- Giải phóng tài nguyên bằng `using` / `IDisposable` / `IAsyncDisposable`.
- Biết **khi nào KHÔNG dùng exception**: `TryXxx` pattern và **Result pattern**.

## 🧰 Chuẩn bị

- Đã học [Bài 3: OOP](03-oop.md) (kế thừa, interface) và [Bài 4: struct, record, enum](04-struct-record-enum.md) (record dùng cho Result).
- Một project console .NET 10 (`dotnet new console`), `<Nullable>enable</Nullable>` bật sẵn.

## 📚 Lý thuyết

### Exception là gì? Cây phân cấp

**Là gì?** Exception là một **object** (kế thừa `System.Exception`) mô tả một tình huống lỗi mà code hiện tại **không thể tiếp tục bình thường**. Khi `throw`, CLR dừng luồng chạy hiện tại và đi ngược call stack tìm `catch` phù hợp.

**Tại sao?** So với trả mã lỗi (`-1`, `null`), exception **không thể bị lờ đi một cách im lặng**: nếu không ai bắt, chương trình dừng và in rõ lỗi ở đâu.

```
                         System.Object
                               │
                        System.Exception          ← Message, StackTrace, InnerException, Data
               ┌───────────────┴────────────────────┐
       SystemException                     (exception của bạn nên kế thừa thẳng Exception)
   ┌───────┬──────────┬───────────────┬──────────────────┬───────────────────┐
Argument  InvalidOp  NullReference  IndexOutOfRange   IOException       OperationCanceled
Exception Exception  Exception      Exception          ├ FileNotFound    Exception
 ├ ArgumentNullException            (lỗi lập trình —   └ DirectoryNotFound └ TaskCanceledException
 └ ArgumentOutOfRangeException       đừng catch)
 NotSupportedException · NotImplementedException · FormatException · KeyNotFoundException
 TimeoutException · UnauthorizedAccessException · ObjectDisposedException (← InvalidOperation)
```

Các exception hay gặp và **ý nghĩa** của chúng:

| Exception | Khi nào ném | Ai sai? |
|---|---|---|
| `ArgumentNullException` / `ArgumentException` / `ArgumentOutOfRangeException` | Tham số đầu vào không hợp lệ | Người gọi |
| `InvalidOperationException` | Object đang ở trạng thái không cho phép thao tác (vd. hủy đơn đã giao) | Người gọi / luồng nghiệp vụ |
| `NotSupportedException` | Thao tác không được hỗ trợ (vd. `Add` vào collection read-only) | Thiết kế |
| `KeyNotFoundException` | `dict[key]` khi key không tồn tại | Người gọi |
| `NullReferenceException`, `IndexOutOfRangeException` | **Bug** — CLR tự ném | Lập trình viên (sửa code, đừng catch) |
| `OperationCanceledException` | Tác vụ bị hủy qua `CancellationToken` | Không phải lỗi — là tín hiệu |
| `IOException`, `HttpRequestException`, `TimeoutException` | Lỗi môi trường (file, mạng) | Bên ngoài — có thể retry |

> ☕ **So với Java:** C# **không có checked exception**. Không có từ khóa `throws` trong chữ ký method, compiler không bắt bạn `catch` hay khai báo gì. Hệ quả: bạn phải **đọc tài liệu** (thẻ `<exception>` trong XML doc) để biết method ném gì, và chỉ catch ở nơi thật sự xử lý được. Không có phân biệt `Error` vs `Exception` như Java; `OutOfMemoryException`, `StackOverflowException` vẫn là `Exception` (riêng stack overflow thì không catch được, process chết luôn). Xem lại [Exception bên Java](../01-java-core/06-exception.md).

### try / catch / finally

```csharp
namespace Bookstore.Errors;

public static class PriceParser
{
    public static decimal ParsePrice(string input)
    {
        try
        {
            Console.WriteLine("Bắt đầu parse");
            return decimal.Parse(input);          // có thể ném FormatException / OverflowException
        }
        catch (FormatException ex)                 // catch cụ thể trước
        {
            Console.WriteLine($"Sai định dạng: {ex.Message}");
            return 0m;
        }
        catch (OverflowException)                  // không cần biến nếu không dùng
        {
            Console.WriteLine("Số quá lớn");
            return decimal.MaxValue;
        }
        finally
        {
            Console.WriteLine("finally luôn chạy, kể cả khi đã return");
        }
    }
}
```

Quy tắc:

- **Thứ tự catch**: cụ thể → tổng quát. Đặt `catch (Exception)` trước `catch (FormatException)` → **lỗi compile CS0160** (catch phía sau không bao giờ tới được).
- **`finally`** chạy dù try kết thúc bình thường, `return`, hay ném exception. Dùng để dọn dẹp. **Không được `return` trong `finally`** (C# cấm — lỗi CS0157), nên không có kiểu bug "finally nuốt exception" như Java.
- `catch { }` (không kiểu) bắt **mọi thứ** — gần như không bao giờ nên dùng.

Luồng chạy khi có exception (**stack unwinding**):

```
Main()                       ← có catch (InvalidOperationException) → xử lý ở đây
 └─ OrderService.Checkout()  ← không có catch phù hợp → chạy finally (nếu có), thoát frame
     └─ Inventory.Reserve()  ← throw new InvalidOperationException("Hết hàng")
```

CLR làm **hai pha**: pha 1 đi ngược stack tìm `catch` (và **chạy exception filter**), pha 2 mới unwind — chạy các `finally` rồi nhảy vào `catch` đã chọn. Điều này giải thích vì sao filter `when` đặc biệt hữu ích (xem dưới).

### Exception filter `when`

```csharp
using System.Net;

namespace Bookstore.Errors;

public class CatalogClient(HttpClient http)
{
    public async Task<string?> GetBookJsonAsync(int id)
    {
        try
        {
            return await http.GetStringAsync($"/books/{id}");
        }
        catch (HttpRequestException ex) when (ex.StatusCode == HttpStatusCode.NotFound)
        {
            return null;                           // 404 → "không có sách", không phải lỗi
        }
        // HttpRequestException với status khác (500, 503...) → KHÔNG bị bắt, bay lên trên
    }
}
```

Tại sao `when` tốt hơn `catch` rồi `if (...) throw;`?

1. **Không unwind stack** khi điều kiện sai → debugger/crash dump giữ nguyên trạng thái tại chỗ ném.
2. Code gọn, mỗi `catch` diễn đạt đúng một tình huống.

Mẹo kinh điển — **log mà không bắt**:

```csharp
try
{
    ProcessOrder();
}
catch (Exception ex) when (LogAndReturnFalse(ex))
{
    // không bao giờ vào đây
}

static bool LogAndReturnFalse(Exception ex)
{
    Console.Error.WriteLine($"[LOG] {ex.GetType().Name}: {ex.Message}");
    return false;                                  // false → exception tiếp tục bay lên
}
```

### `throw;` vs `throw ex;` vs wrap

```csharp
namespace Bookstore.Errors;

public static class RethrowDemo
{
    public static void Run()
    {
        try { Level1(); }
        catch (Exception ex) { Console.WriteLine(ex.StackTrace); }
    }

    static void Level1()
    {
        try
        {
            Level2();
        }
        catch (InvalidOperationException ex)
        {
            Console.WriteLine($"Log: {ex.Message}");
            throw;          // ✅ giữ nguyên stack trace gốc (vẫn thấy Level2)
            // throw ex;    // ❌ reset stack trace → dòng ném trở thành Level1, mất dấu Level2
        }
    }

    static void Level2() => throw new InvalidOperationException("Sách đã hết hàng");
}
```

| Cách | Stack trace | Khi nào dùng |
|---|---|---|
| `throw;` | **Giữ nguyên** | Log/dọn dẹp rồi cho lỗi bay tiếp |
| `throw ex;` | **Bị reset** tại dòng này | Gần như không bao giờ (analyzer CA2200 cảnh báo) |
| `throw new XxxException("...", ex);` | Lỗi mới, lỗi cũ nằm trong `InnerException` | Đổi tầng trừu tượng: `SqlException` → `RepositoryException` |
| `ExceptionDispatchInfo.Capture(ex).Throw();` | Giữ nguyên, ném lại **ở chỗ khác** (vd. thread khác) | Code hạ tầng, hiếm khi cần |

> 💡 Khi wrap, **luôn truyền `inner`**. Mất inner exception là mất nguyên nhân gốc — debug production sẽ rất khổ.

### throw expression & guard clause

Từ C# 7, `throw` là **expression**, dùng được trong `??`, `?:`, lambda body:

```csharp
namespace Bookstore.Domain;

public class Book
{
    public string Title { get; }
    public decimal Price { get; private set; }

    public Book(string title, decimal price)
    {
        // Guard helper dựng sẵn (.NET 6–8+): ngắn, message chuẩn, tự lấy tên tham số
        ArgumentException.ThrowIfNullOrWhiteSpace(title);         // .NET 8+
        ArgumentOutOfRangeException.ThrowIfNegative(price);       // .NET 8+
        Title = title;
        Price = price;
    }

    public void ChangePrice(decimal? newPrice) =>
        Price = newPrice ?? throw new ArgumentNullException(nameof(newPrice));
}
```

Các guard helper hay dùng: `ArgumentNullException.ThrowIfNull(x)`, `ArgumentException.ThrowIfNullOrEmpty(s)`, `ArgumentOutOfRangeException.ThrowIfNegativeOrZero(n)`, `ThrowIfGreaterThan(a, b)`, `ObjectDisposedException.ThrowIf(_disposed, this)`. Chúng dùng `[CallerArgumentExpression]` nên message có sẵn tên biến.

### Custom exception

**Khi nào tạo?** Khi người gọi cần **phân biệt** lỗi đó để xử lý riêng (catch theo kiểu), hoặc cần mang thêm dữ liệu (mã sách, mã đơn). Nếu chỉ để "có tên đẹp" thì dùng exception dựng sẵn.

```csharp
namespace Bookstore.Domain;

// Base cho lỗi nghiệp vụ của app → tầng API có thể map chung sang HTTP 4xx
public abstract class DomainException : Exception
{
    protected DomainException(string message, Exception? inner = null) : base(message, inner) { }
}

public sealed class OutOfStockException : DomainException
{
    public string Isbn { get; }
    public int Requested { get; }
    public int Available { get; }

    public OutOfStockException(string isbn, int requested, int available)
        : base($"Sách {isbn}: yêu cầu {requested}, chỉ còn {available}.")
    {
        Isbn = isbn;
        Requested = requested;
        Available = available;
    }
}

public sealed class OrderNotFoundException(Guid orderId)
    : DomainException($"Không tìm thấy đơn hàng {orderId}.")       // primary constructor (C# 12+)
{
    public Guid OrderId { get; } = orderId;
}
```

Quy ước:

- Tên kết thúc bằng `Exception`; kế thừa `Exception` (hoặc base riêng của app), **không** kế thừa `ApplicationException` (lỗi thời).
- Có constructor nhận `message` và `inner` nếu là exception tổng quát.
- **Không** cần `[Serializable]` + constructor `SerializationInfo` nữa — `BinaryFormatter` đã bị loại bỏ từ .NET 9, constructor đó bị đánh dấu obsolete.
- Đặt dữ liệu vào **property có kiểu**, đừng nhét vào chuỗi message rồi bắt người khác parse.

Ở giai đoạn ASP.NET Core, ta sẽ map `DomainException` → `ProblemDetails` (HTTP 404/409/422) bằng `IExceptionHandler` — xem [Error Handling](../08-aspnet-core/05-error-handling.md).

### using / IDisposable / IAsyncDisposable

**Vấn đề:** GC chỉ dọn **bộ nhớ managed**. Tài nguyên như file handle, socket, DB connection phải được **đóng chủ động**, nếu không sẽ cạn tài nguyên trước khi GC kịp chạy.

**Giải pháp:** type giữ tài nguyên implement `IDisposable` (`void Dispose()`), và người dùng bọc trong `using` — compiler sinh ra `try/finally` gọi `Dispose()`.

```csharp
namespace Bookstore.Infrastructure;

public static class ReportWriter
{
    public static void WriteReport(string path, IEnumerable<string> lines)
    {
        // using declaration (C# 8+): Dispose khi biến ra khỏi scope (cuối method)
        using var writer = new StreamWriter(path);
        foreach (var line in lines)
            writer.WriteLine(line);
    }   // ← writer.Dispose() chạy ở đây, kể cả khi có exception

    public static string ReadFirstLine(string path)
    {
        // using statement: scope rõ ràng
        using (var reader = new StreamReader(path))
        {
            return reader.ReadLine() ?? "";
        }
    }

    public static async Task CopyAsync(string from, string to)
    {
        // await using cho IAsyncDisposable (Stream, DbContext, DbConnection...)
        await using var src = File.OpenRead(from);
        await using var dst = File.Create(to);
        await src.CopyToAsync(dst);
    }
}
```

Compiler dịch `using var x = ...;` thành:

```csharp
var x = new StreamWriter(path);
try
{
    // ... phần còn lại của scope
}
finally
{
    x?.Dispose();
}
```

Tự viết type disposable (trường hợp phổ biến: **bọc** một disposable khác, không giữ unmanaged handle trực tiếp):

```csharp
namespace Bookstore.Infrastructure;

public sealed class AuditLog : IDisposable
{
    private readonly StreamWriter _writer;
    private bool _disposed;

    public AuditLog(string path) => _writer = new StreamWriter(path, append: true);

    public void Write(string message)
    {
        ObjectDisposedException.ThrowIf(_disposed, this);   // .NET 7+
        _writer.WriteLine($"{DateTimeOffset.UtcNow:O} {message}");
    }

    public void Dispose()
    {
        if (_disposed) return;      // Dispose phải gọi được nhiều lần an toàn
        _writer.Dispose();
        _disposed = true;
    }
}
```

> 💡 Class `sealed` chỉ bọc managed resource → **không cần finalizer** và không cần full "Dispose pattern" `Dispose(bool)`. Finalizer, `SafeHandle` và GC sẽ học kỹ ở [Bài 14: Hiệu năng & Bộ nhớ](14-performance-memory.md).

> ☕ **So với Java:** `using` tương đương **try-with-resources**, `IDisposable` ≈ `AutoCloseable`. Khác biệt: C# có `using var` không cần khối lồng, và có `await using` cho dọn dẹp bất đồng bộ.

### Exception trong code async

Exception trong method `async` được **gói vào `Task`** và ném lại khi bạn `await`:

```csharp
namespace Bookstore.Errors;

public static class AsyncErrors
{
    public static async Task RunAsync()
    {
        try
        {
            await LoadAsync();                       // exception ném ra tại await
        }
        catch (InvalidOperationException ex)
        {
            Console.WriteLine($"Bắt được: {ex.Message}");
        }

        // Task.WhenAll: await chỉ ném exception ĐẦU TIÊN; muốn đủ thì xem task.Exception
        var all = Task.WhenAll(FailAsync("A"), FailAsync("B"));
        try { await all; }
        catch
        {
            foreach (var inner in all.Exception!.InnerExceptions)
                Console.WriteLine($"Lỗi: {inner.Message}");   // in cả A và B
        }
    }

    static async Task LoadAsync()
    {
        await Task.Delay(10);
        throw new InvalidOperationException("Không tải được catalog");
    }

    static async Task FailAsync(string name)
    {
        await Task.Delay(10);
        throw new InvalidOperationException(name);
    }
}
```

- `.Result` / `.Wait()` bọc lỗi trong **`AggregateException`**; `await` thì "mở gói" ra exception gốc → thêm một lý do dùng `await`.
- **`async void`**: exception không có `Task` nào để gói → ném thẳng lên `SynchronizationContext`/thread pool → **crash process**. Chỉ dùng `async void` cho event handler. Chi tiết ở [Bài 12: Async/Await](12-async-await.md).
- `OperationCanceledException` khi hủy là **bình thường** — đừng log nó như lỗi:

```csharp
catch (OperationCanceledException) when (cancellationToken.IsCancellationRequested)
{
    // người dùng hủy request → bỏ qua
}
```

### Chi phí của exception & khi nào KHÔNG dùng

Ném exception **đắt**: tạo object, chụp stack trace, hai pha tìm handler. Một lần `throw`/`catch` tốn cỡ **micro giây**, gấp hàng nghìn lần một lệnh `if`. Không đáng kể khi hiếm, nhưng thảm họa nếu nằm trong vòng lặp nóng hoặc dùng cho luồng nghiệp vụ bình thường.

**Nguyên tắc:** exception cho tình huống **bất thường** (*exceptional*). Thứ gì **dự đoán được và xảy ra thường xuyên** — người dùng nhập sai, sách không tồn tại, hết hàng — thì nên là **giá trị trả về**.

#### TryXxx pattern

```csharp
// ❌ Dùng exception làm control flow
int qty;
try { qty = int.Parse(input); }
catch (FormatException) { qty = 1; }

// ✅ TryParse: không ném, trả bool + out
if (!int.TryParse(input, out var qty2)) qty2 = 1;

// Tương tự: dict.TryGetValue, queue.TryDequeue, Enum.TryParse, Guid.TryParse...
```

#### Result pattern

Khi một thao tác nghiệp vụ có thể thất bại theo **nhiều lý do đã biết**, trả về một kiểu `Result` mô tả rõ thành công/thất bại:

```csharp
namespace Bookstore.Domain;

public sealed record Error(string Code, string Message);

public readonly record struct Result<T>
{
    public T? Value { get; }
    public Error? Error { get; }
    public bool IsSuccess => Error is null;

    private Result(T? value, Error? error) => (Value, Error) = (value, error);

    public static Result<T> Success(T value) => new(value, null);
    public static Result<T> Failure(Error error) => new(default, error);

    // Cho phép viết "return book;" hoặc "return Errors.NotFound;"
    public static implicit operator Result<T>(T value) => Success(value);
    public static implicit operator Result<T>(Error error) => Failure(error);
}

public static class OrderErrors
{
    public static Error BookNotFound(string isbn) => new("Order.BookNotFound", $"Không có sách {isbn}.");
    public static Error OutOfStock(string isbn) => new("Order.OutOfStock", $"Sách {isbn} đã hết.");
}

public record OrderLine(string Isbn, int Quantity, decimal UnitPrice);

public class OrderService(Dictionary<string, (decimal Price, int Stock)> inventory)
{
    public Result<OrderLine> AddLine(string isbn, int quantity)
    {
        if (!inventory.TryGetValue(isbn, out var item))
            return OrderErrors.BookNotFound(isbn);
        if (item.Stock < quantity)
            return OrderErrors.OutOfStock(isbn);

        return new OrderLine(isbn, quantity, item.Price);
    }
}
```

Người gọi **bắt buộc nhìn thấy** khả năng thất bại trong kiểu trả về:

```csharp
var service = new OrderService(new() { ["978-1"] = (120_000m, 3) });

var result = service.AddLine("978-1", 5);
var message = result.IsSuccess
    ? $"Đã thêm {result.Value!.Quantity} cuốn"
    : $"Lỗi {result.Error!.Code}: {result.Error.Message}";
Console.WriteLine(message);   // Lỗi Order.OutOfStock: Sách 978-1 đã hết.
```

| | Exception | Result / TryXxx |
|---|---|---|
| Dùng cho | Lỗi bất thường, bug, lỗi hạ tầng (DB sập, mạng) | Lỗi nghiệp vụ dự đoán được (validation, không tìm thấy, hết hàng) |
| Hiển thị trong chữ ký | Không | **Có** — compiler buộc xử lý |
| Chi phí | Cao (stack trace) | Gần như bằng 0 |
| Lan truyền | Tự động qua nhiều tầng | Phải trả tay từng tầng |

> 💡 Không có "phe nào đúng". Thực tế nhiều team dùng **cả hai**: Result cho lỗi nghiệp vụ ở tầng service, exception cho mọi thứ khác, và một global handler ở tầng API bắt exception còn sót. Có thư viện sẵn (`ErrorOr`, `FluentResults`, `OneOf`) nhưng một `Result<T>` tự viết 30 dòng như trên là đủ cho đa số dự án.

### Exception không bắt được (unhandled)

```
throw ──► không có catch nào trong toàn bộ stack
            │
            ├─ Console app: in exception ra stderr, process kết thúc với exit code ≠ 0
            ├─ ASP.NET Core: middleware bắt, trả HTTP 500 (request khác không bị ảnh hưởng)
            └─ Thread nền / async void: CRASH toàn bộ process
```

`AppDomain.CurrentDomain.UnhandledException` cho phép **log** lần cuối trước khi chết, nhưng **không cứu** được process. Đừng dựa vào nó như cơ chế xử lý lỗi.

## ⚠️ Lỗi thường gặp & Best practices

1. **Nuốt exception**:
   ```csharp
   try { SaveOrder(); } catch { }                    // ❌ lỗi biến mất không dấu vết
   try { SaveOrder(); } catch (Exception ex) { logger.LogError(ex, "..."); throw; } // ✅
   ```
2. **`throw ex;`** thay vì `throw;` → mất stack trace gốc.
3. **Catch `Exception` ở tầng thấp** (repository, service) rồi trả `null`/`false` → che bug. Chỉ catch tổng quát ở **biên** của hệ thống (global handler, vòng lặp worker).
4. **Catch `NullReferenceException` / `IndexOutOfRangeException`** → đây là bug, hãy sửa code (kiểm tra null, nullable reference types — [Bài 11](11-nullable-pattern-matching.md)).
5. **Dùng exception cho luồng nghiệp vụ bình thường** (validation, không tìm thấy) trong code nóng → chậm và khó đọc. Dùng `TryXxx`/Result.
6. **Quên `using`** với `FileStream`, `HttpResponseMessage`, `DbConnection`... → rò rỉ handle/connection. (Ngoại lệ đáng nhớ: **`HttpClient` không nên `using` mỗi request** — xem [HttpClient & Resilience](../08-aspnet-core/10-httpclient-resilience.md).)
7. **Wrap mà mất inner**: `throw new RepositoryException("DB lỗi");` → phải truyền `ex` làm inner.
8. **Ném `Exception`/`SystemException` trần** → người gọi không catch riêng được. Ném kiểu cụ thể.
9. **Log rồi rethrow ở mọi tầng** → một lỗi bị log 5 lần. Log **một lần** ở nơi xử lý cuối cùng.
10. **Message lộ dữ liệu nhạy cảm** (connection string, password) rồi trả thẳng ra client. Message exception dành cho dev/log; client nhận ProblemDetails đã lọc.

## 💼 Câu hỏi phỏng vấn

**1. `throw;` khác `throw ex;` thế nào?**
<details><summary>Đáp án</summary>

`throw;` ném lại exception đang bắt và **giữ nguyên stack trace** gốc. `throw ex;` ném lại cùng object nhưng **reset stack trace** về dòng hiện tại, mất thông tin nơi lỗi thực sự xảy ra. Luôn dùng `throw;` khi rethrow; nếu cần thêm ngữ cảnh thì wrap: `throw new XxxException("...", ex)`.
</details>

**2. Exception filter `when` có lợi gì so với catch rồi kiểm tra `if`?**
<details><summary>Đáp án</summary>

Filter được đánh giá ở **pha tìm handler**, trước khi unwind stack. Nếu điều kiện `false`, exception tiếp tục bay lên như chưa từng bị chạm vào — stack và trạng thái local còn nguyên cho debugger/crash dump. Code cũng gọn hơn. Ngoài ra có thể dùng filter trả `false` để log mà không bắt.
</details>

**3. C# có checked exception không? Ưu/nhược điểm?**
<details><summary>Đáp án</summary>

Không. Ưu: không phải khai báo `throws` lan khắp code, không có kiểu `catch` rỗng chỉ để compile được, dễ dùng với lambda/LINQ. Nhược: chữ ký method không cho biết lỗi nào có thể xảy ra — phải dựa vào tài liệu. Đó là một lý do nhiều team dùng Result pattern cho lỗi nghiệp vụ: đưa khả năng thất bại vào kiểu trả về.
</details>

**4. `finally` có luôn chạy không?**
<details><summary>Đáp án</summary>

Gần như luôn: khi try kết thúc bình thường, khi `return`, khi có exception (dù được bắt hay không, miễn là có handler ở đâu đó hoặc runtime unwind). Không chạy khi: process bị kill, `Environment.FailFast`, `StackOverflowException`, hoặc exception không được bắt ở đâu cả và runtime chấm dứt process trước khi unwind (hành vi phụ thuộc nền tảng). C# cấm `return` trong `finally`.
</details>

**5. `using` hoạt động thế nào? `IDisposable` khác finalizer ra sao?**
<details><summary>Đáp án</summary>

`using` là cú pháp rút gọn của `try/finally` gọi `Dispose()` — dọn dẹp **chủ động, xác định thời điểm**. Finalizer (`~ClassName`) do GC gọi vào thời điểm không xác định, chỉ là lưới an toàn cho unmanaged resource khi người dùng quên Dispose, và làm object sống lâu hơn (thêm một chu kỳ GC). Code thường chỉ cần `IDisposable`, không cần finalizer.
</details>

**6. Khi nào dùng exception, khi nào dùng Result pattern?**
<details><summary>Đáp án</summary>

Exception: tình huống bất thường, không dự đoán được hoặc người gọi gần đó không xử lý được (DB mất kết nối, bug, cấu hình sai). Result/TryXxx: thất bại **dự đoán được và là một phần của nghiệp vụ** (validation, không tìm thấy, hết hàng) — rẻ hơn, hiện rõ trong chữ ký, buộc người gọi xử lý. Exception đắt vì chụp stack trace, không nên nằm trong luồng chạy thường xuyên.
</details>

**7. Exception trong `async void` khác `async Task` thế nào?**
<details><summary>Đáp án</summary>

Với `async Task`, exception được lưu trong Task và ném lại khi `await` → người gọi bắt được. Với `async void` không có Task để giữ lỗi, exception bị ném lên `SynchronizationContext` hoặc thread pool → thường làm **crash process** và người gọi không thể catch. Chỉ dùng `async void` cho event handler.
</details>

**8. Vì sao `Task.Result` ném `AggregateException` còn `await` thì không?**
<details><summary>Đáp án</summary>

Một Task có thể chứa nhiều lỗi (vd. `WhenAll`), nên API đồng bộ `.Result`/`.Wait()` bọc tất cả trong `AggregateException`. `await` được thiết kế để code async giống code đồng bộ: nó mở gói và ném exception **đầu tiên** với stack trace được bảo toàn (`ExceptionDispatchInfo`). Muốn xem đủ lỗi thì đọc `task.Exception.InnerExceptions`.
</details>

## 🏋️ Bài tập

**Cơ bản**
1. Viết `ParseQuantity(string input)` trả `int`: dùng `int.TryParse`, nếu sai định dạng hoặc ≤ 0 thì ném `ArgumentOutOfRangeException` bằng guard helper. Viết thêm phiên bản `TryParseQuantity(string, out int)` không ném.
2. Viết một method đọc file `books.csv` bằng `using var`, in từng dòng. Thử xóa file để thấy `FileNotFoundException` và bắt nó riêng.

**Trung bình**
3. Tạo `DomainException` + 3 exception con: `BookNotFoundException`, `OutOfStockException`, `InvalidOrderStateException` (mang `OrderId`, `CurrentState`). Viết `Order.Cancel()` ném `InvalidOrderStateException` nếu đơn đã giao.
4. Viết một hàm gọi `HttpClient.GetStringAsync` tới URL bất kỳ; dùng exception filter để: 404 → trả `null`, 5xx → retry tối đa 3 lần, lỗi khác → bay lên.
5. Chứng minh khác biệt `throw;` và `throw ex;`: in `StackTrace` của hai trường hợp, chỉ ra dòng nào biến mất.

**Nâng cao**
6. Viết lại `OrderService.PlaceOrder(...)` bằng `Result<Order>` với ít nhất 4 lỗi nghiệp vụ. Thêm method `Match<TOut>(Func<T, TOut> ok, Func<Error, TOut> fail)` cho `Result<T>`.
7. Benchmark (vòng lặp 1 triệu lần, `Stopwatch`) chi phí `int.Parse` + `catch` so với `int.TryParse` khi 50% input sai. Giải thích kết quả.
8. Viết class `TempFile : IDisposable, IAsyncDisposable` tạo file tạm khi khởi tạo và xóa file khi dispose. Đảm bảo gọi Dispose nhiều lần an toàn, và mọi method ném `ObjectDisposedException` sau khi đã dispose.

## 🔗 Tài liệu tham khảo

- [Exceptions and exception handling (C# guide)](https://learn.microsoft.com/dotnet/csharp/fundamentals/exceptions/)
- [Exception-handling statements: throw, try-catch, try-finally](https://learn.microsoft.com/dotnet/csharp/language-reference/statements/exception-handling-statements)
- [Best practices for exceptions](https://learn.microsoft.com/dotnet/standard/exceptions/best-practices-for-exceptions)
- [How to create user-defined exceptions](https://learn.microsoft.com/dotnet/standard/exceptions/how-to-create-user-defined-exceptions)
- [The using statement](https://learn.microsoft.com/dotnet/csharp/language-reference/statements/using)
- [Implement a Dispose method](https://learn.microsoft.com/dotnet/standard/garbage-collection/implementing-dispose)
- [CA2200: Rethrow to preserve stack details](https://learn.microsoft.com/dotnet/fundamentals/code-analysis/quality-rules/ca2200)
