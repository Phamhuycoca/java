# Bài 12: Async/Await & Task ⭐

> Giai đoạn C#-1: C# Core · [← Bài trước](11-nullable-pattern-matching.md) · [Roadmap](ROADMAP.md) · [Bài sau →](13-concurrency.md)

## 🎯 Mục tiêu

- Hiểu **vì sao** backend cần bất đồng bộ: I/O-bound vs CPU-bound, thread bị chặn khi chờ DB/HTTP.
- Dùng đúng `Task`, `Task<T>`, `ValueTask<T>`, `async`/`await`; biết compiler biến method `async` thành **state machine** ra sao.
- Hiểu `SynchronizationContext`, `ConfigureAwait(false)`, và vì sao **ASP.NET Core không có SynchronizationContext**.
- Chạy nhiều tác vụ đồng thời bằng `Task.WhenAll`/`WhenAny`/`WhenEach`, hủy tác vụ bằng `CancellationToken`.
- Stream dữ liệu bất đồng bộ với `IAsyncEnumerable<T>` và `await foreach`; giải phóng tài nguyên với `await using`.
- Nhận ra và sửa **các lỗi kinh điển**: `async void`, `.Result`/`.Wait()` gây deadlock & thread pool starvation, fire-and-forget, thiếu `CancellationToken`, `ConfigureAwait` trong thư viện.

## 🧰 Chuẩn bị

- Đã học [Bài 6: Exception](06-exception.md) (`using`, `IDisposable`), [Bài 9: Delegate, Lambda & Event](09-delegate-lambda-event.md) (lambda, `Func`), [Bài 11](11-nullable-pattern-matching.md).
- Nếu đã biết Java: đọc lại [Java Virtual Thread](../01-java-core/12-virtual-thread.md) để so sánh hai triết lý.
- Project console .NET 10. Top-level statements hỗ trợ `await` trực tiếp (không cần viết `Main`).

---

## 📚 Lý thuyết

### Vì sao cần bất đồng bộ?

Một request "lấy chi tiết đơn hàng" trong backend điển hình: 2 ms tính toán, 40 ms chờ PostgreSQL, 60 ms chờ API thanh toán. Hơn 95% thời gian là **chờ I/O**. Nếu code đồng bộ, thread xử lý request **ngồi chờ không làm gì** suốt 100 ms đó.

```
Đồng bộ (blocking): mỗi request giữ 1 thread suốt vòng đời
Thread 1: [CPU]░░░░░░░ chờ DB ░░░░░░░[CPU]░░░░░░ chờ HTTP ░░░░░░[CPU]  → request A
Thread 2: [CPU]░░░░░░░ chờ DB ░░░░░░░[CPU]░░░░░░ chờ HTTP ░░░░░░[CPU]  → request B
          (100 request đồng thời ≈ 100 thread, phần lớn đang ngủ)

Bất đồng bộ (async): thread trả về pool trong lúc chờ I/O
Thread 1: [A:CPU][B:CPU][C:CPU]   [A:CPU][C:CPU]   [B:CPU][A:CPU] ...
             │      │      │         ▲      ▲        ▲
             └──────┴──────┴─ I/O ───┴──────┴────────┘  OS báo "xong" → tiếp tục
          (vài thread phục vụ hàng nghìn request đang chờ I/O)
```

- **I/O-bound** (DB, HTTP, file, message queue): dùng `async`/`await`. Không tốn thread nào trong lúc chờ; hệ điều hành báo khi I/O xong (IOCP trên Windows, epoll trên Linux).
- **CPU-bound** (tính toán, nén ảnh, hash mật khẩu): async **không** làm nhanh hơn; cần song song hóa (xem [Bài 13](13-concurrency.md)).

> 💡 Async không làm **một** request nhanh hơn. Nó giúp server phục vụ **nhiều** request hơn với cùng số thread (throughput, khả năng mở rộng).

### Task, async, await cơ bản

- `Task`: đại diện cho một tác vụ **sẽ hoàn thành trong tương lai**, không trả giá trị (như `void`).
- `Task<T>`: tác vụ tương lai trả về `T`.
- `async`: đánh dấu method có dùng `await`; compiler sẽ viết lại method.
- `await t`: "nếu `t` chưa xong thì **tạm dừng** method này, trả thread về cho người khác; khi `t` xong thì chạy tiếp từ đây". `await` **không** chặn thread.

```csharp
namespace Bookstore;

public record Book(int Id, string Title, decimal Price);

public class BookRepository
{
    // Quy ước: method async trả Task/Task<T> và có hậu tố "Async"
    public async Task<Book?> GetByIdAsync(int id, CancellationToken ct = default)
    {
        await Task.Delay(100, ct);     // giả lập truy vấn DB 100 ms (KHÔNG dùng Thread.Sleep)
        return id > 0 ? new Book(id, $"Book #{id}", 100_000m) : null;
    }

    public async Task<int> CountStockAsync(int bookId, CancellationToken ct = default)
    {
        await Task.Delay(80, ct);
        return bookId * 3;
    }
}
```

```csharp
// Program.cs (top-level statements cho phép await trực tiếp)
using Bookstore;

var repo = new BookRepository();

Book? book = await repo.GetByIdAsync(1);     // kiểu của "await Task<Book?>" là Book?
Console.WriteLine(book?.Title);

Task<int> pending = repo.CountStockAsync(1); // gọi nhưng chưa await: task đã BẮT ĐẦU chạy
Console.WriteLine("Làm việc khác trong lúc chờ...");
int stock = await pending;                   // giờ mới lấy kết quả
Console.WriteLine($"Tồn kho: {stock}");
```

Điểm cần nắm:

1. Task trong .NET là **"hot"**: gọi `CountStockAsync()` là tác vụ bắt đầu ngay, `await` chỉ là chờ kết quả.
2. Method `async` chạy **đồng bộ** cho tới `await` đầu tiên gặp task chưa xong. Nếu task đã xong sẵn (cache hit), không có chuyển đổi nào, chạy thẳng.
3. Exception trong method async được **lưu vào Task**, và ném lại khi `await`. Vì vậy `try/catch` quanh `await` hoạt động tự nhiên như code đồng bộ.
4. "**Async all the way**": khi một method gọi I/O async, caller của nó cũng nên async, lan dần lên tới controller/endpoint. Đây là cái giá của mô hình này (gọi là *function coloring*).

### Bên trong: async state machine

Compiler không tạo thread mới cho `await`. Nó biến method thành một **state machine**: các biến cục bộ thành field, mỗi `await` là một trạng thái, phần code sau `await` thành **continuation** (đoạn chạy tiếp).

```csharp
public async Task<decimal> GetTotalAsync(int bookId, int qty)
{
    var book = await repo.GetByIdAsync(bookId);        // state 0 → 1
    var stock = await repo.CountStockAsync(bookId);    // state 1 → 2
    return stock >= qty ? book!.Price * qty : 0;
}
```

```
 Gọi GetTotalAsync(1, 2)
   │
   ▼  MoveNext() lần 1 (state = -1), chạy trên thread của caller
   ├─ gọi GetByIdAsync → nhận Task chưa xong
   ├─ lưu state = 0, đăng ký continuation "gọi lại MoveNext khi xong"
   └─ RETURN ngay một Task<decimal> chưa xong cho caller ──► thread được giải phóng

      ... 100 ms sau, DB trả kết quả ...

   ▼  MoveNext() lần 2 (state = 0), chạy trên thread pool
   ├─ lấy kết quả book, gọi CountStockAsync → Task chưa xong
   ├─ lưu state = 1, đăng ký continuation, RETURN

   ▼  MoveNext() lần 3 (state = 1)
   └─ lấy stock, tính kết quả, SetResult(...) → Task<decimal> hoàn thành
                                               → continuation của caller được chạy
```

Hệ quả thực tế:
- Code trước và sau `await` **có thể chạy trên hai thread khác nhau**. Đừng dựa vào `ThreadLocal`/thread id (dùng `AsyncLocal<T>` nếu thật sự cần dữ liệu "theo luồng logic").
- Mỗi method async có chi phí nhỏ (state machine, có thể cấp phát Task). Không đáng kể so với I/O, nhưng là lý do có `ValueTask` (xem dưới).

### SynchronizationContext và ConfigureAwait

Khi `await` một task chưa xong, mặc định continuation sẽ được **đưa về "ngữ cảnh" ban đầu**: nếu có `SynchronizationContext.Current` thì post về đó, nếu không thì chạy trên thread pool.

| Môi trường | `SynchronizationContext` | Continuation chạy ở đâu |
|---|---|---|
| WinForms / WPF / MAUI | Có, gắn với **UI thread** | Quay về UI thread (để cập nhật control an toàn) |
| ASP.NET classic (.NET Framework) | Có, `AspNetSynchronizationContext`, mỗi request một lúc một thread | Quay về ngữ cảnh request |
| **ASP.NET Core**, console, worker service | **Không có** | Bất kỳ thread nào trong thread pool |

ASP.NET Core bỏ hẳn `SynchronizationContext` (từ phiên bản đầu tiên) để tránh chi phí chuyển ngữ cảnh và loại bỏ cả một lớp deadlock. Dữ liệu theo request lấy qua `HttpContext`/DI chứ không qua thread.

`task.ConfigureAwait(false)` nói: "không cần quay về ngữ cảnh ban đầu, chạy tiếp ở đâu cũng được".

- **Code ứng dụng ASP.NET Core**: không có ngữ cảnh để quay về, nên `ConfigureAwait(false)` không đổi gì. Không cần viết.
- **Thư viện dùng chung** (NuGet package, SDK nội bộ có thể được gọi từ WPF/WinForms/ASP.NET classic): **nên** viết `ConfigureAwait(false)` ở **mọi** `await`. Lý do: thư viện không biết caller chạy ở đâu; nếu caller có UI context và (sai lầm) chặn bằng `.Result`, `ConfigureAwait(false)` giúp tránh deadlock, đồng thời giảm việc chuyển về UI thread không cần thiết.

```csharp
// Trong thư viện Bookstore.Client (NuGet nội bộ)
public async Task<Book?> GetBookAsync(int id, CancellationToken ct = default)
{
    using var response = await _http.GetAsync($"books/{id}", ct).ConfigureAwait(false);
    response.EnsureSuccessStatusCode();
    return await response.Content.ReadFromJsonAsync<Book>(ct).ConfigureAwait(false);
}
```

.NET 8 thêm `ConfigureAwaitOptions` cho `Task` (không generic): ví dụ `await task.ConfigureAwait(ConfigureAwaitOptions.SuppressThrowing)` chờ task kết thúc mà không ném exception (hay dùng khi chờ một task nền dừng lại lúc shutdown).

### Chạy đồng thời: Task.WhenAll, WhenAny, WhenEach

Lỗi rất hay gặp: `await` lần lượt những việc **không phụ thuộc nhau**.

```csharp
using System.Diagnostics;
using Bookstore;

var repo = new BookRepository();
var sw = Stopwatch.StartNew();

// ❌ Tuần tự: 100 + 80 = ~180 ms
var b1 = await repo.GetByIdAsync(1);
var s1 = await repo.CountStockAsync(1);
Console.WriteLine($"Tuần tự: {sw.ElapsedMilliseconds} ms");

// ✅ Đồng thời: khởi động cả hai rồi mới await → ~100 ms
sw.Restart();
Task<Book?> bookTask = repo.GetByIdAsync(1);
Task<int> stockTask = repo.CountStockAsync(1);
await Task.WhenAll(bookTask, stockTask);
Console.WriteLine($"Đồng thời: {sw.ElapsedMilliseconds} ms → {bookTask.Result?.Title}, {stockTask.Result}");
// .Result ở đây an toàn: task chắc chắn đã xong sau WhenAll

// Nhiều task cùng kiểu: WhenAll trả về mảng kết quả theo đúng thứ tự đầu vào
int[] ids = [1, 2, 3, 4, 5];
Book?[] books = await Task.WhenAll(ids.Select(id => repo.GetByIdAsync(id)));
Console.WriteLine(string.Join(", ", books.Select(b => b?.Title)));
```

> ⚠️ `ids.Select(...)` với 10.000 phần tử sẽ bắn 10.000 truy vấn cùng lúc. Với tài nguyên giới hạn (connection pool, API có rate limit), hãy giới hạn mức đồng thời bằng `SemaphoreSlim` hoặc `Parallel.ForEachAsync` ([Bài 13](13-concurrency.md)).

**Exception với `WhenAll`:** nếu nhiều task lỗi, `await Task.WhenAll(...)` chỉ ném **exception đầu tiên**. Muốn xem tất cả, giữ lại task tổng và đọc `Exception.InnerExceptions`:

```csharp
Task all = Task.WhenAll(FailAsync("A"), FailAsync("B"));
try
{
    await all;
}
catch (Exception first)
{
    Console.WriteLine($"await ném: {first.Message}");                  // A lỗi
    foreach (var e in all.Exception!.InnerExceptions)                  // AggregateException
        Console.WriteLine($"  - {e.Message}");                         // A lỗi, B lỗi
}

static async Task FailAsync(string name)
{
    await Task.Delay(10);
    throw new InvalidOperationException($"{name} lỗi");
}
```

**`Task.WhenAny`**: lấy task **xong đầu tiên**, hữu ích cho "gọi 2 mirror, lấy cái nhanh hơn" hoặc tự làm timeout. Nhớ hủy những task còn lại.

**`Task.WhenEach` (.NET 9+)**: duyệt các task **theo thứ tự hoàn thành** bằng `await foreach`, thay cho vòng lặp `WhenAny` + `Remove` kinh điển:

```csharp
// .NET 9+
List<Task<Book?>> tasks = [repo.GetByIdAsync(3), repo.GetByIdAsync(1), repo.GetByIdAsync(2)];
await foreach (Task<Book?> done in Task.WhenEach(tasks))
{
    Console.WriteLine($"Xong: {(await done)?.Title}");
}
```

### CancellationToken: hủy tác vụ

Client đóng tab, request timeout, app đang shutdown: tiếp tục chạy truy vấn 30 giây là lãng phí DB và thread. .NET dùng mô hình **hủy hợp tác** (cooperative cancellation):

```
 CancellationTokenSource (người RA LỆNH hủy)
        │  .Cancel() / .CancelAfter(timeout)
        ▼
 CancellationToken (người NHẬN, chỉ đọc được) ──► truyền xuống mọi method async
        │
        ├─ API I/O (.NET, EF Core, HttpClient) tự kiểm tra → ném OperationCanceledException
        └─ Code của bạn: ct.ThrowIfCancellationRequested() trong vòng lặp dài
```

```csharp
namespace Bookstore;

public class ReportService(BookRepository repo)
{
    public async Task<decimal> InventoryValueAsync(IEnumerable<int> ids, CancellationToken ct)
    {
        decimal total = 0;
        foreach (var id in ids)
        {
            ct.ThrowIfCancellationRequested();                 // điểm kiểm tra cho vòng lặp
            var book = await repo.GetByIdAsync(id, ct);        // truyền tiếp xuống
            var stock = await repo.CountStockAsync(id, ct);
            total += (book?.Price ?? 0) * stock;
        }
        return total;
    }
}
```

```csharp
var service = new ReportService(new BookRepository());

using var cts = new CancellationTokenSource(TimeSpan.FromMilliseconds(500)); // tự hủy sau 500 ms
try
{
    decimal value = await service.InventoryValueAsync(Enumerable.Range(1, 100), cts.Token);
    Console.WriteLine(value);
}
catch (OperationCanceledException)   // bắt cả TaskCanceledException (lớp con)
{
    Console.WriteLine("Báo cáo bị hủy do quá thời gian");
}
```

Các kỹ thuật hay dùng:

| Nhu cầu | Cách làm |
|---|---|
| Timeout | `new CancellationTokenSource(TimeSpan)` hoặc `cts.CancelAfter(...)` |
| Kết hợp "client hủy" **hoặc** "timeout" | `CancellationTokenSource.CreateLinkedTokenSource(ct1, ct2)` |
| Chờ một task không nhận token, nhưng muốn bỏ chờ | `await task.WaitAsync(TimeSpan.FromSeconds(2), ct)` (.NET 6+) |
| Hủy từ code async | `await cts.CancelAsync()` (.NET 8+) |
| Tham số trong API | `CancellationToken ct = default` ở **cuối** danh sách tham số |

Trong ASP.NET Core, chỉ cần khai báo tham số `CancellationToken` ở endpoint: framework tự gắn `HttpContext.RequestAborted` (bị hủy khi client ngắt kết nối). Việc của bạn là **truyền nó xuống** tới EF Core, `HttpClient`...

> 💡 `OperationCanceledException` do client hủy không phải là "lỗi hệ thống": đừng log ở mức Error, đừng retry.

### ValueTask\<T>: khi nào dùng

`Task<T>` là class, mỗi lần trả về thường phải cấp phát trên heap. `ValueTask<T>` là struct, **không cấp phát** khi kết quả có sẵn ngay (đường đi đồng bộ), ví dụ đọc từ cache:

```csharp
public class CachedPriceService(BookRepository repo)
{
    private readonly Dictionary<int, decimal> _cache = new();

    public ValueTask<decimal> GetPriceAsync(int id, CancellationToken ct = default)
    {
        if (_cache.TryGetValue(id, out var price))
            return ValueTask.FromResult(price);        // hit: không cấp phát Task
        return new ValueTask<decimal>(LoadAsync(id, ct));   // miss: bọc Task thật

        async Task<decimal> LoadAsync(int id, CancellationToken ct)
        {
            var book = await repo.GetByIdAsync(id, ct);
            return _cache[id] = book?.Price ?? 0;
        }
    }
}
```

**Quy tắc khi tiêu thụ `ValueTask`:** chỉ `await` **đúng một lần**; không `await` đồng thời từ nhiều nơi; không gọi `.Result` khi chưa xong. Cần dùng nhiều lần → `.AsTask()`. **Mặc định hãy dùng `Task<T>`**; chỉ chọn `ValueTask<T>` cho đường nóng (hot path) có tỉ lệ hoàn thành đồng bộ cao và đã đo được lợi ích.

### IAsyncEnumerable\<T> và await foreach

Khi dữ liệu đến **từng phần** (đọc file lớn theo dòng, phân trang API, stream từ DB), `Task<List<T>>` buộc phải chờ đủ hết mới trả. `IAsyncEnumerable<T>` (C# 8) cho phép `yield return` từng phần tử, mỗi phần tử có thể `await`:

```csharp
using System.Runtime.CompilerServices;

namespace Bookstore;

public class BookExporter(BookRepository repo)
{
    // Đọc lần lượt từng "trang" từ nguồn, trả về từng cuốn ngay khi có
    public async IAsyncEnumerable<Book> StreamAllAsync(
        int pageCount,
        [EnumeratorCancellation] CancellationToken ct = default)
    {
        for (int page = 1; page <= pageCount; page++)
        {
            await Task.Delay(50, ct);                      // giả lập tải 1 trang
            for (int i = 1; i <= 3; i++)
            {
                var book = await repo.GetByIdAsync((page - 1) * 3 + i, ct);
                if (book is not null)
                    yield return book;
            }
        }
    }
}
```

```csharp
var exporter = new BookExporter(new BookRepository());
using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(5));

await foreach (Book b in exporter.StreamAllAsync(pageCount: 2).WithCancellation(cts.Token))
{
    Console.WriteLine(b.Title);   // in ra dần dần, không chờ đủ 6 cuốn
}
```

- `[EnumeratorCancellation]` cho phép token truyền qua `.WithCancellation(...)` đi vào method.
- LINQ trên `IAsyncEnumerable` (`Where`, `Select`, `ToListAsync`...) có sẵn trong .NET 10 (`System.Linq.AsyncEnumerable`); dự án .NET 8/9 dùng package `System.Linq.Async`.
- Ở giai đoạn 2: EF Core trả `IAsyncEnumerable` qua `AsAsyncEnumerable()`, và ASP.NET Core stream được `IAsyncEnumerable<T>` thẳng ra JSON response.

**`await using`** dành cho object implement `IAsyncDisposable` (dọn dẹp cần I/O như flush stream, đóng kết nối DB):

```csharp
await using var stream = new FileStream("report.csv", FileMode.Create, FileAccess.Write,
    FileShare.None, bufferSize: 4096, useAsync: true);
await using var writer = new StreamWriter(stream);
await writer.WriteLineAsync("Id,Title,Price");
// ra khỏi scope: await writer.DisposeAsync() rồi await stream.DisposeAsync()
```

### Task.Run: chỉ cho CPU-bound

`Task.Run(() => ...)` đưa một đoạn code lên **thread pool**. Nó **không** biến I/O đồng bộ thành bất đồng bộ thật sự: thread pool vẫn có một thread bị chặn.

- ✅ App desktop/console: đẩy việc CPU nặng ra khỏi UI thread, `await Task.Run(() => ResizeImage(bytes))`.
- ❌ ASP.NET Core: request đã chạy trên thread pool rồi; `await Task.Run(...)` chỉ đổi thread này lấy thread khác, thêm chi phí. Gọi thẳng method là xong.
- ❌ Thư viện: đừng bọc method đồng bộ thành `XxxAsync` bằng `Task.Run` ("async over sync"). Để caller quyết định.

### So sánh với Java virtual thread

> ☕ **So với Java:** Java 21 chọn **virtual thread**: giữ code chặn (blocking) bình thường, JVM tự unmount thread khi chờ I/O, nên không cần `async` lan khắp call stack, và `future.get()` trên virtual thread là chuyện bình thường. C# chọn **async/await**: compiler biến method thành state machine, không cần runtime đặc biệt, nhưng phải "async all the way" và **chặn bằng `.Result` là lỗi**. Đội .NET từng thử nghiệm green thread (2023) rồi quyết định giữ async/await.
>
> | Java | C# |
> |---|---|
> | `CompletableFuture<T>` | `Task<T>` |
> | `thenApply` / `thenCompose` | `await` (viết như code tuần tự) |
> | `CompletableFuture.allOf` / `anyOf` | `Task.WhenAll` / `Task.WhenAny` |
> | `future.cancel(true)` + interrupt | `CancellationToken` (tường minh, truyền qua tham số) |
> | `get()` / `join()` | `.Result` / `.Wait()` (tránh dùng!) |

---

## ⚠️ Lỗi thường gặp & Best practices

Năm lỗi kinh điển dưới đây chiếm phần lớn sự cố async trong backend .NET thực tế. Hãy thuộc lòng.

### 1. `async void`

```csharp
// ❌ async void: caller không có Task để await, không biết khi nào xong, không bắt được lỗi
async void SaveOrder(Order order)
{
    await _db.SaveChangesAsync();
    throw new InvalidOperationException("Lỗi!");   // 💥 crash cả process (không có SyncContext)
}

try { SaveOrder(order); }       // try/catch này VÔ DỤNG: exception không đi qua đây
catch (Exception) { }
```

Exception trong `async void` được ném trực tiếp lên `SynchronizationContext` lúc bắt đầu, hoặc lên thread pool nếu không có. Trong ASP.NET Core / worker service, unhandled exception trên thread pool **làm sập process**.

**Quy tắc:** luôn trả `Task`. `async void` **chỉ** dùng cho event handler UI (`button.Click += async (s, e) => ...`) vì chữ ký event bắt buộc `void`, và khi đó phải tự `try/catch` bên trong.

Biến thể khó thấy: truyền **async lambda** vào tham số kiểu `Action` sẽ tạo `async void`:

```csharp
var ids = new List<int> { 1, 2, 3 };
ids.ForEach(async id => await repo.GetByIdAsync(id));  // ❌ List.ForEach nhận Action<int> → async void
                                                       // vòng lặp xong ngay, các task chạy "mồ côi"
foreach (var id in ids) await repo.GetByIdAsync(id);   // ✅
```

### 2. `.Result` / `.Wait()`: deadlock và thread pool starvation

"Sync over async" là chặn thread để chờ một task: `task.Result`, `task.Wait()`, `task.GetAwaiter().GetResult()`.

**Deadlock khi có SynchronizationContext** (WPF, WinForms, ASP.NET classic):

```csharp
// Code trong WPF button handler (UI thread)
var book = repo.GetByIdAsync(1).Result;   // ❌ treo vĩnh viễn

// Trong GetByIdAsync: await Task.Delay(100);  (không ConfigureAwait(false))
```

```
 UI thread                                    Task.Delay xong
   │ gọi GetByIdAsync                               │
   │ ◄── nhận Task chưa xong                        │
   │ .Result → CHẶN UI thread, chờ Task xong        │
   │      ▲                                         ▼
   │      │                     continuation muốn quay về UI thread
   │      │                     (vì đã capture SynchronizationContext)
   │      └──── chờ ────────── nhưng UI thread đang bị chặn bởi .Result
   ▼
 💀 DEADLOCK: UI chờ Task, Task chờ UI
```

**ASP.NET Core thì sao?** Không có `SynchronizationContext`, nên continuation chạy trên bất kỳ thread pool nào và kiểu deadlock trên **không xảy ra**. Nhưng `.Result` vẫn là lỗi nghiêm trọng vì gây **thread pool starvation**:

```
 Tải tăng: 200 request cùng gọi .Result
   → 200 thread pool thread bị CHẶN chờ I/O
   → continuation của chính các I/O đó cần thread pool thread để chạy tiếp... nhưng hết thread
   → thread pool chỉ bơm thêm thread từ từ (thuật toán hill-climbing)
   → latency tăng vọt từ 50 ms lên vài chục giây, CPU thấp, request timeout hàng loạt
```

Triệu chứng kinh điển: CPU thấp, latency rất cao, số thread tăng dần; `dotnet-counters` cho thấy `ThreadPool Queue Length` cao. **Cách sửa: async all the way**, đổi caller thành `async` và `await`.

Nếu thật sự kẹt ở chỗ bắt buộc đồng bộ (constructor, `Dispose()` cũ, interface không đổi được), thứ tự ưu tiên: (1) thiết kế lại để có điểm async (factory method `CreateAsync`, `IAsyncDisposable`); (2) dùng API đồng bộ thật của thư viện nếu có; (3) cuối cùng mới `GetAwaiter().GetResult()` (ném exception gốc thay vì `AggregateException` như `.Result`) và ghi chú rõ lý do.

### 3. Fire-and-forget

```csharp
// ❌ Trong endpoint: "gửi email cho nhanh, không cần chờ"
app.MapPost("/orders", async (CreateOrder cmd, AppDbContext db, IEmailSender email) =>
{
    var order = await SaveAsync(db, cmd);
    _ = email.SendConfirmationAsync(order);    // không await
    // hoặc: Task.Run(() => email.SendConfirmationAsync(order));
    return Results.Created($"/orders/{order.Id}", order);
});
```

Những gì có thể xảy ra:
- **Exception bị nuốt**: task lỗi không ai quan sát; chỉ sinh event `TaskScheduler.UnobservedTaskException` khi GC thu gom, gần như không ai thấy.
- **Dùng object đã bị dispose**: response trả về xong, DI scope của request bị dispose (kéo theo `DbContext`, scoped service), task nền vẫn đang dùng → `ObjectDisposedException`.
- **Mất việc khi app tắt/redeploy**: không ai chờ task đó hoàn thành.
- Không giới hạn số lượng: tải cao sinh hàng nghìn task nền tranh tài nguyên.

**Cách đúng:**
- Phần lớn trường hợp: cứ `await`. Vài chục ms gửi email thường chấp nhận được.
- Cần trả response ngay: đẩy công việc vào **hàng đợi** (`Channel<T>`, [Bài 13](13-concurrency.md)) và xử lý bởi `BackgroundService` có scope DI riêng; việc quan trọng thì dùng message broker/outbox ([giai đoạn 2, Bài 11](../08-aspnet-core/11-background-messaging.md)).
- Nếu buộc phải fire-and-forget: tự `try/catch` + log bên trong task, không chạm vào scoped service của request.

### 4. Không truyền CancellationToken

```csharp
// ❌ Nhận token nhưng không truyền xuống: hủy không có tác dụng
public async Task<List<Book>> SearchAsync(string q, CancellationToken ct)
{
    var json = await _http.GetStringAsync($"search?q={q}");     // thiếu ct
    await Task.Delay(1000);                                     // thiếu ct
    return Parse(json);
}
```

Client đã đóng kết nối nhưng server vẫn chạy hết truy vấn, giữ connection DB, tốn tài nguyên. Với endpoint nặng (báo cáo, export) và lúc tải cao, đây là khác biệt giữa "hệ thống chậm lại" và "hệ thống sập". **Quy tắc:** method async public nhận `CancellationToken` (tham số cuối, `= default`) và truyền tới **mọi** lời gọi async bên trong. Analyzer **CA2016** cảnh báo khi quên truyền token.

### 5. ConfigureAwait trong thư viện, và các lỗi nhỏ khác

- **Thư viện thiếu `ConfigureAwait(false)`** → caller WPF/WinForms/ASP.NET classic dùng `.Result` sẽ deadlock (đã giải thích ở trên). Ngược lại, rải `ConfigureAwait(false)` trong code ASP.NET Core ứng dụng là thừa (không sai).
- **Quên `await`**: gọi `SaveAsync()` mà không await → compiler cảnh báo **CS4014**. Đừng bỏ qua cảnh báo này.
- **Bỏ `async`/`await` để "tối ưu" rồi trả task thẳng** trong `using`/`try`:

```csharp
// ❌ using dispose client NGAY khi return Task, trước khi request xong
public Task<string> LoadAsync()
{
    using var client = new HttpClient();
    return client.GetStringAsync("https://example.com");
}

// ✅ Có await thì dispose sau khi xong
public async Task<string> LoadOkAsync()
{
    using var client = new HttpClient();   // (bài 10 giai đoạn 2: dùng IHttpClientFactory)
    return await client.GetStringAsync("https://example.com");
}
```

- **`Thread.Sleep` trong code async** → chặn thread; dùng `await Task.Delay(...)`.
- **`lock` quanh `await`** → compiler báo lỗi CS1996; dùng `SemaphoreSlim.WaitAsync` ([Bài 13](13-concurrency.md)).
- **`TaskCompletionSource` không có `TaskCreationOptions.RunContinuationsAsynchronously`** → continuation của người chờ chạy đồng bộ ngay trong lời gọi `SetResult`, có thể gây deadlock/re-entrancy khó hiểu.


### Best practices tổng hợp

| ✅ Nên | ❌ Không nên |
|---|---|
| Async all the way, từ endpoint xuống DB | Trộn `.Result`/`.Wait()` vào giữa chuỗi async |
| Trả `Task`/`Task<T>` | `async void` (trừ event handler UI) |
| Nhận và truyền `CancellationToken` tới mọi lời gọi I/O | Nhận token rồi bỏ đó |
| `Task.WhenAll` cho các việc độc lập | `await` tuần tự những việc không phụ thuộc nhau |
| Giới hạn đồng thời khi fan-out lớn | `WhenAll` 10.000 truy vấn cùng lúc |
| `ConfigureAwait(false)` trong thư viện dùng chung | Lo `ConfigureAwait` trong code ASP.NET Core ứng dụng |
| Hàng đợi + `BackgroundService` cho việc nền | `_ = DoAsync()` / `Task.Run` fire-and-forget trong request |
| `Task<T>` mặc định, `ValueTask<T>` khi đo được lợi ích | `ValueTask` khắp nơi rồi await hai lần |
| `await Task.Delay` | `Thread.Sleep` trong method async |
| `Task.Run` cho CPU-bound ở app UI/console | `Task.Run` bọc I/O hoặc dùng trong ASP.NET Core |

---

## 💼 Câu hỏi phỏng vấn

**1. `await` có tạo thread mới không? Điều gì xảy ra khi gặp `await`?**
<details><summary>Đáp án</summary>

Không. Compiler biến method async thành state machine. Khi gặp `await` một task chưa xong, method lưu trạng thái (biến cục bộ thành field), đăng ký continuation lên task, rồi **trả về** ngay cho caller một task chưa xong, thread được giải phóng. Khi task hoàn thành, continuation gọi lại `MoveNext()` để chạy tiếp từ điểm dừng, trên `SynchronizationContext` đã capture nếu có, nếu không thì trên thread pool. Nếu task đã xong sẵn thì method chạy tiếp đồng bộ, không dừng.
</details>

**2. Vì sao `async void` nguy hiểm? Khi nào được dùng?**
<details><summary>Đáp án</summary>

Caller không có `Task` để await nên không biết khi nào method xong và không bắt được exception; exception được ném thẳng lên `SynchronizationContext` hoặc thread pool, thường làm sập process. Unit test cũng không chờ được. Chỉ dùng cho event handler (chữ ký bắt buộc `void`), và khi đó phải `try/catch` bên trong. Cẩn thận async lambda truyền vào `Action` (vd. `List.ForEach`) cũng thành `async void`.
</details>

**3. Giải thích deadlock khi gọi `.Result` trên UI thread. Vì sao ASP.NET Core không bị, nhưng vẫn không nên dùng?**
<details><summary>Đáp án</summary>

UI thread gọi `.Result` và bị chặn chờ task. Bên trong task, `await` đã capture `SynchronizationContext` của UI nên continuation phải chạy trên UI thread, mà UI thread đang bị chặn → chờ nhau mãi. ASP.NET Core không có `SynchronizationContext`, continuation chạy trên thread pool nên không deadlock kiểu này. Nhưng `.Result` vẫn chặn một thread pool thread trong suốt thời gian I/O; dưới tải cao gây **thread pool starvation**: hết thread, continuation phải xếp hàng, latency tăng vọt dù CPU thấp. Cách sửa là async all the way.
</details>

**4. Khi nào cần `ConfigureAwait(false)`?**
<details><summary>Đáp án</summary>

Trong **thư viện dùng chung** không biết sẽ được gọi từ môi trường nào: nó tránh quay về `SynchronizationContext` của caller (giảm chi phí, tránh deadlock nếu caller chặn bằng `.Result`). Trong code ứng dụng ASP.NET Core thì không cần vì không có context. Trong app UI, code cần cập nhật control sau `await` thì **không** được dùng (phải quay về UI thread).
</details>

**5. Fire-and-forget trong một request ASP.NET Core có vấn đề gì? Làm thế nào thay thế?**
<details><summary>Đáp án</summary>

Exception không ai quan sát (bị nuốt), task có thể dùng `DbContext`/scoped service đã bị dispose khi request kết thúc, việc bị mất khi app shutdown/redeploy, và không giới hạn số task nền dưới tải cao. Thay bằng: `await` luôn nếu chấp nhận được; hoặc đẩy vào hàng đợi (`Channel<T>`) xử lý bởi `BackgroundService` tự tạo scope DI; việc quan trọng dùng message broker + outbox.
</details>

**6. `Task` và `ValueTask` khác nhau thế nào? Khi nào dùng `ValueTask`?**
<details><summary>Đáp án</summary>

`Task` là class (cấp phát heap), await được nhiều lần, an toàn để lưu và dùng lại. `ValueTask` là struct, tránh cấp phát khi kết quả có sẵn đồng bộ (cache hit, buffer có dữ liệu), nhưng chỉ được await **một lần**, không await đồng thời, không `.Result` khi chưa xong. Dùng `ValueTask` cho hot path có tỉ lệ hoàn thành đồng bộ cao và đã đo được lợi ích; mặc định dùng `Task`.
</details>

**7. `Task.WhenAll` xử lý exception thế nào?**
<details><summary>Đáp án</summary>

Task tổng chờ **tất cả** task con kết thúc (kể cả khi có task lỗi sớm). Nếu có lỗi, task tổng ở trạng thái Faulted với `AggregateException` chứa mọi exception. `await` chỉ ném exception **đầu tiên**; muốn xem tất cả thì giữ biến task tổng và đọc `task.Exception.InnerExceptions`. Nếu muốn dừng các task khác khi một task lỗi, phải tự dùng `CancellationTokenSource` chung và hủy khi bắt lỗi.
</details>

**8. So sánh async/await của C# với virtual thread của Java.**
<details><summary>Đáp án</summary>

Cả hai cùng mục tiêu: phục vụ nhiều tác vụ I/O đồng thời mà không tốn một OS thread cho mỗi tác vụ đang chờ. Java virtual thread làm ở **runtime**: code chặn bình thường, JVM tự unmount khi chờ I/O; không cần đổi chữ ký method, nhưng có các vấn đề riêng (pinning, ThreadLocal). C# làm ở **compiler**: method `async` thành state machine, hiệu quả và tường minh, có `CancellationToken` chuẩn hóa, nhưng phải async all the way (function coloring) và chặn bằng `.Result` là lỗi. Đội .NET đã thử green thread và quyết định giữ async/await.
</details>

---

## 🏋️ Bài tập

### Cơ bản
1. Viết `FakeBookApi` với `GetBookAsync(int id)` (delay ngẫu nhiên 50–200 ms) và `GetReviewsAsync(int id)`. Lấy dữ liệu của 1 cuốn sách theo 2 cách: tuần tự và `Task.WhenAll`. Đo thời gian bằng `Stopwatch`.
2. Thêm `CancellationToken` vào cả hai method, gọi với timeout 100 ms, bắt `OperationCanceledException` và in thông báo thân thiện.
3. Viết lại đoạn `ids.ForEach(async id => ...)` cho đúng, rồi giải thích vì sao bản cũ in "Xong" trước khi các task chạy xong.

### Trung bình
1. Viết `async IAsyncEnumerable<string> ReadLinesAsync(string path, [EnumeratorCancellation] CancellationToken ct)` đọc file CSV sách từng dòng (`StreamReader.ReadLineAsync(ct)`), bỏ dòng tiêu đề, và một consumer dùng `await foreach` dừng lại sau 100 dòng hợp lệ.
2. Gọi 50 "API" giả lập nhưng giới hạn **tối đa 5 lời gọi đồng thời** bằng `SemaphoreSlim`. In thời gian tổng và chứng minh không lúc nào quá 5 lời gọi chạy cùng lúc (dùng `Interlocked` đếm).
3. Viết `GetFastestMirrorAsync(string[] urls, CancellationToken ct)`: gọi giả lập tất cả mirror, trả về kết quả đầu tiên bằng `Task.WhenAny`, rồi **hủy** các lời gọi còn lại bằng linked `CancellationTokenSource`.

### Nâng cao
1. Tái hiện deadlock: viết một `SynchronizationContext` đơn luồng tối giản (một thread + `BlockingCollection<(SendOrPostCallback, object?)>`), chạy code `.Result` trong đó để thấy treo. Sau đó sửa bằng (a) `ConfigureAwait(false)` trong method được gọi, (b) async all the way. Giải thích vì sao (a) chỉ là chữa cháy.
2. Viết `CachedBookService` với `ValueTask<Book?> GetAsync(int id)` có cache trong `ConcurrentDictionary`, và đảm bảo nhiều lời gọi đồng thời cho **cùng** id chỉ tải đúng 1 lần (gợi ý: cache `Task<Book?>` hoặc `Lazy<Task<Book?>>`). Viết test gọi 100 lần đồng thời và đếm số lần tải thật.

---

## 🔗 Tài liệu tham khảo

- [Asynchronous programming with async and await](https://learn.microsoft.com/dotnet/csharp/asynchronous-programming/)
- [Task-based asynchronous pattern (TAP)](https://learn.microsoft.com/dotnet/standard/asynchronous-programming-patterns/task-based-asynchronous-pattern-tap)
- [Cancellation in managed threads](https://learn.microsoft.com/dotnet/standard/threading/cancellation-in-managed-threads)
- [Generate and consume async streams](https://learn.microsoft.com/dotnet/csharp/asynchronous-programming/generate-consume-asynchronous-stream)
- [ASP.NET Core Best Practices: avoid blocking calls](https://learn.microsoft.com/aspnet/core/fundamentals/best-practices#avoid-blocking-calls)
- [Debug ThreadPool starvation](https://learn.microsoft.com/dotnet/core/diagnostics/debug-threadpool-starvation)
- [CA2016: Forward the CancellationToken parameter](https://learn.microsoft.com/dotnet/fundamentals/code-analysis/quality-rules/ca2016)
- [Stephen Toub — ConfigureAwait FAQ (.NET Blog)](https://devblogs.microsoft.com/dotnet/configureawait-faq/)
- [Stephen Toub — How async/await really works in C# (.NET Blog)](https://devblogs.microsoft.com/dotnet/how-async-await-really-works/)
- [David Fowler — Async Guidance (GitHub)](https://github.com/davidfowl/AspNetCoreDiagnosticScenarios/blob/master/AsyncGuidance.md)
- [Java Virtual Thread (bài trong repo)](../01-java-core/12-virtual-thread.md)
