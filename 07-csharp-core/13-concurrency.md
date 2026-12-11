# Bài 13: Concurrency & Parallel

> Giai đoạn C#-1: C# Core · [← Bài trước](12-async-await.md) · [Roadmap](ROADMAP.md) · [Bài sau →](14-performance-memory.md)

## 🎯 Mục tiêu

- Phân biệt **concurrency** (nhiều việc đan xen) và **parallelism** (nhiều việc chạy cùng lúc trên nhiều core); chọn đúng công cụ cho I/O-bound và CPU-bound.
- Hiểu **thread pool** của .NET hoạt động thế nào và vì sao hiếm khi cần `new Thread`.
- Nhận diện **race condition**; bảo vệ dữ liệu chung bằng `lock`, kiểu `Lock` mới (**.NET 9+ / C# 13**), `Interlocked`.
- Dùng `SemaphoreSlim` làm **async lock** và để **giới hạn mức đồng thời**.
- Dùng đúng **concurrent collections** (`ConcurrentDictionary`...) và **`Channel<T>`** cho mô hình producer/consumer.
- Song song hóa với `Parallel.For/ForEach` (CPU) và `Parallel.ForEachAsync` (I/O có giới hạn).

## 🧰 Chuẩn bị

- Bắt buộc: [Bài 12: Async/Await & Task](12-async-await.md). Bài này giả định bạn đã nắm `Task`, `await`, `CancellationToken`.
- Máy nhiều core để thấy rõ khác biệt khi chạy song song (`Environment.ProcessorCount`).

---

## 📚 Lý thuyết

### Concurrency vs Parallelism: chọn công cụ nào?

```
Concurrency (đồng thời)         Parallelism (song song)
1 người phục vụ nhiều bàn       Nhiều đầu bếp cùng nấu một lúc
  bàn A ──┐  ┌── bàn A            core 1: ████████
  bàn B ──┼──┼── bàn B            core 2: ████████
  bàn C ──┘  └── bàn C            core 3: ████████
  (đan xen trong lúc chờ)         (thật sự cùng lúc)
```

| Bài toán | Công cụ |
|---|---|
| Chờ I/O (DB, HTTP, file) | `async`/`await` ([Bài 12](12-async-await.md)) |
| Nhiều lời gọi I/O, cần giới hạn số lượng đồng thời | `SemaphoreSlim`, `Parallel.ForEachAsync` |
| Tính toán nặng trên tập dữ liệu lớn | `Parallel.For/ForEach`, PLINQ |
| Nhiều thread đọc/ghi chung dữ liệu | `lock`/`Lock`, `Interlocked`, concurrent collections |
| Một bên sinh việc, một bên xử lý | `Channel<T>` |
| Chỉ cần đẩy việc CPU ra khỏi UI thread | `Task.Run` |

### Thread và Thread pool

Tạo `new Thread(...)` tốn kém (stack riêng, khoảng 1 MB dự trữ, system call) và bạn phải tự quản lý vòng đời. Hầu như mọi thứ trong .NET hiện đại (`Task.Run`, continuation của `await`, ASP.NET Core xử lý request, `Parallel`) đều chạy trên **thread pool**: một nhóm thread được tái sử dụng.

```
              ┌──────────────── Thread Pool ─────────────────┐
 Task.Run ──► │ Global queue  [t][t][t]                      │
 await cont.─►│                                              │
 Request ───► │ Worker 1 [local queue] ◄── work stealing ──► │
              │ Worker 2 [local queue]                       │
              │ ...                                          │
              │ Hill-climbing: tự tăng/giảm số worker        │
              │ theo throughput đo được                      │
              └──────────────────────────────────────────────┘
```

- Số worker tối thiểu mặc định = số core. Vượt quá mức đó, pool **thêm thread từ từ** để tránh tạo thread ồ ạt. Đó là lý do chặn thread (`.Result`, `Thread.Sleep`) dưới tải cao gây **starvation** ([Bài 12](12-async-await.md#2-result--wait-deadlock-và-thread-pool-starvation)).
- Chỉ tạo `Thread` riêng khi cần một thread **sống lâu, chuyên trách** (vòng lặp đọc phần cứng, thread ưu tiên cao). Với việc nền trong backend, dùng `BackgroundService` (giai đoạn 2).

> ⚠️ Tăng `ThreadPool.SetMinThreads` để "chữa" starvation chỉ là giảm triệu chứng. Gốc rễ là code đang chặn thread, hãy sửa thành async.

### Race condition

Khi nhiều thread cùng **đọc-sửa-ghi** một biến chung mà không đồng bộ, kết quả sai một cách ngẫu nhiên:

```csharp
int unsafeCount = 0;
Parallel.For(0, 1_000_000, _ => unsafeCount++);   // ++ = đọc, cộng, ghi: 3 bước, không atomic
Console.WriteLine(unsafeCount);                   // ví dụ: 412_337, mỗi lần chạy một khác
```

```
 Thread A: đọc 41 ──────────► cộng → 42 ──► ghi 42
 Thread B:      đọc 41 ──► cộng → 42 ─────────────► ghi 42
 Kết quả: 42 (mất một lần tăng)
```

Ba cách sửa, từ nhẹ tới nặng: `Interlocked` (một phép toán đơn), `lock` (một đoạn code nhiều bước), hoặc **không chia sẻ** (mỗi thread tính cục bộ rồi gộp kết quả). Cách thứ ba thường nhanh nhất.

### `Interlocked`: phép toán atomic

```csharp
long sold = 0;
Parallel.For(0, 1_000_000, _ => Interlocked.Increment(ref sold));
Console.WriteLine(sold);   // 1_000_000

// Các thao tác khác
long total = 0;
Interlocked.Add(ref total, 150_000);                 // cộng atomic
long old = Interlocked.Exchange(ref total, 0);       // gán, trả giá trị cũ
// CompareExchange: "nếu giá trị hiện tại vẫn là expected thì gán newValue" (CAS)
int state = 0;
bool started = Interlocked.CompareExchange(ref state, 1, 0) == 0;   // chỉ 1 thread thắng
```

`Interlocked` nhanh nhất nhưng chỉ cho **một biến, một phép toán**. Cần cập nhật nhiều biến nhất quán với nhau → `lock`.

### `lock` và kiểu `Lock` (.NET 9+)

`lock (obj) { ... }` đảm bảo tại mỗi thời điểm chỉ một thread chạy trong khối. Truyền thống `obj` là một `object` riêng (compiler dịch thành `Monitor.Enter/Exit` trong `try/finally`).

```csharp
namespace Bookstore;

public class Inventory
{
    private readonly object _gate = new();         // .NET 8 trở về trước
    private readonly Dictionary<string, int> _stock = new();
    private long _version;

    public bool TryReserve(string isbn, int qty)
    {
        lock (_gate)                                // kiểm tra và trừ phải nằm trong CÙNG một lock
        {
            if (_stock.GetValueOrDefault(isbn) < qty) return false;
            _stock[isbn] -= qty;
            _version++;
            return true;
        }
    }

    public void Restock(string isbn, int qty)
    {
        lock (_gate)
        {
            _stock[isbn] = _stock.GetValueOrDefault(isbn) + qty;
            _version++;
        }
    }
}
```

**.NET 9 / C# 13** thêm kiểu chuyên dụng `System.Threading.Lock`. Chỉ cần đổi kiểu field, câu lệnh `lock` giữ nguyên; compiler nhận ra kiểu `Lock` và sinh code dùng `Lock.EnterScope()` thay cho `Monitor`, nhanh hơn và ý đồ rõ ràng hơn:

```csharp
// .NET 9+ / C# 13+
private readonly Lock _gate = new();

public void Restock(string isbn, int qty)
{
    lock (_gate)                       // compiler: using (_gate.EnterScope()) { ... }
    {
        _stock[isbn] = _stock.GetValueOrDefault(isbn) + qty;
    }
}
```

> ⚠️ Đừng ép `Lock` về `object` (`object o = _gate; lock (o)`): khi đó compiler quay lại dùng `Monitor` và cảnh báo **CS9216**. Project mới trên .NET 10 nên dùng `Lock` cho mọi chỗ lock đồng bộ.

Quy tắc với `lock`:
- Lock trên field **`private readonly`** của riêng class. Không `lock (this)`, `lock (typeof(X))`, `lock ("chuỗi")`: code bên ngoài có thể lock cùng object → deadlock khó tìm.
- Giữ khối lock **ngắn**: không I/O, không gọi callback/event của người khác trong lock.
- **Không `await` trong `lock`** (lỗi CS1996), vì continuation có thể chạy trên thread khác với thread đang giữ lock.
- Nhiều lock: luôn lấy theo **cùng một thứ tự** ở mọi nơi để tránh deadlock.

### `SemaphoreSlim`: async lock và giới hạn đồng thời

`SemaphoreSlim(n)` cho tối đa `n` "người" vào cùng lúc, và có `WaitAsync()` nên dùng được với `await`. Hai cách dùng chính:

**1. Async lock** (`n = 1`): bảo vệ đoạn code có `await` bên trong.

```csharp
namespace Bookstore;

public class TokenProvider(Func<CancellationToken, Task<string>> fetchToken)
{
    private readonly SemaphoreSlim _mutex = new(1, 1);
    private string? _token;
    private DateTime _expiresAt;

    public async Task<string> GetAsync(CancellationToken ct = default)
    {
        if (_token is not null && DateTime.UtcNow < _expiresAt) return _token;   // fast path

        await _mutex.WaitAsync(ct);
        try
        {
            // double-check: có thể thread khác đã làm mới trong lúc ta chờ
            if (_token is null || DateTime.UtcNow >= _expiresAt)
            {
                _token = await fetchToken(ct);           // await trong vùng bảo vệ: OK với SemaphoreSlim
                _expiresAt = DateTime.UtcNow.AddMinutes(5);
            }
            return _token;
        }
        finally
        {
            _mutex.Release();                            // LUÔN release trong finally
        }
    }
}
```

**2. Throttling** (`n > 1`): giới hạn số lời gọi đồng thời tới tài nguyên có hạn (API đối tác chỉ cho 5 kết nối):

```csharp
var throttle = new SemaphoreSlim(5);
int running = 0, maxSeen = 0;

var tasks = Enumerable.Range(1, 50).Select(async id =>
{
    await throttle.WaitAsync();
    try
    {
        int now = Interlocked.Increment(ref running);
        InterlockedMax(ref maxSeen, now);
        await Task.Delay(100);                         // giả lập gọi API
    }
    finally
    {
        Interlocked.Decrement(ref running);
        throttle.Release();
    }
});
await Task.WhenAll(tasks);
Console.WriteLine($"Tối đa đồng thời: {maxSeen}");      // 5

static void InterlockedMax(ref int target, int value)
{
    int current;
    do { current = target; if (value <= current) return; }
    while (Interlocked.CompareExchange(ref target, value, current) != current);
}
```

> ☕ **So với Java:** `lock` ≈ `synchronized`, `Lock`/`Monitor` ≈ `ReentrantLock`, `Interlocked` ≈ `AtomicInteger`/`AtomicLong`, `SemaphoreSlim` ≈ `Semaphore`, `ConcurrentDictionary` ≈ `ConcurrentHashMap`, `Channel<T>` ≈ `BlockingQueue` nhưng **async** (không chặn thread), `Parallel.ForEach`/PLINQ ≈ parallel stream. Khác biệt lớn: trong C# async, "lock có await" phải dùng `SemaphoreSlim`; trong Java virtual thread thì `ReentrantLock` chặn bình thường.

### Concurrent collections

`List<T>`, `Dictionary<K,V>` **không** an toàn khi có thread ghi đồng thời (có thể hỏng cấu trúc nội bộ, không chỉ sai số liệu). Namespace `System.Collections.Concurrent` có:

| Kiểu | Dùng cho |
|---|---|
| `ConcurrentDictionary<K,V>` | Cache, bộ đếm theo key, registry dùng chung |
| `ConcurrentQueue<T>` / `ConcurrentStack<T>` | Hàng đợi FIFO/LIFO không chặn |
| `ConcurrentBag<T>` | Gom kết quả, thứ tự không quan trọng |
| `BlockingCollection<T>` | Producer/consumer kiểu cũ (chặn thread); code mới dùng `Channel<T>` |

```csharp
using System.Collections.Concurrent;

var viewsByIsbn = new ConcurrentDictionary<string, int>();
string[] events = ["978-1", "978-2", "978-1", "978-1"];

Parallel.ForEach(events, isbn =>
    viewsByIsbn.AddOrUpdate(isbn, addValue: 1, updateValueFactory: (_, old) => old + 1));

Console.WriteLine(viewsByIsbn["978-1"]);   // 3
```

**Bẫy check-then-act:** mỗi method của `ConcurrentDictionary` là atomic, nhưng **chuỗi** hai lời gọi thì không:

```csharp
// ❌ Hai thread có thể cùng thấy "chưa có" rồi cùng thêm
if (!cache.ContainsKey(isbn)) cache[isbn] = LoadBook(isbn);

// ✅ Một lời gọi atomic
var book = cache.GetOrAdd(isbn, key => LoadBook(key));
```

Lưu ý tiếp: `GetOrAdd(key, factory)` đảm bảo chỉ **một giá trị được lưu**, nhưng `factory` **có thể chạy nhiều lần** khi nhiều thread tranh nhau. Nếu factory đắt (gọi DB) hoặc có side effect, bọc trong `Lazy<T>`:

```csharp
var cache = new ConcurrentDictionary<string, Lazy<Task<string>>>();

Task<string> GetTitleAsync(string isbn) =>
    cache.GetOrAdd(isbn, key => new Lazy<Task<string>>(() => LoadTitleAsync(key))).Value;
// Nhiều Lazy có thể được tạo, nhưng chỉ Lazy được lưu mới được .Value → LoadTitleAsync chạy đúng 1 lần
```

### `Channel<T>`: producer/consumer bất đồng bộ

`System.Threading.Channels` là hàng đợi **thread-safe và async**: producer `await WriteAsync`, consumer `await foreach (ReadAllAsync)`, không thread nào bị chặn. Đây là nền tảng cho hàng đợi việc nền trong ASP.NET Core (giai đoạn 2, Bài 11).

```
 Producer(s)                    Channel (bounded 100)                 Consumer(s)
 API nhận đơn ──WriteAsync──►  [o][o][o][o] ... [ ]  ──ReadAllAsync──► xử lý: gửi mail,
                               đầy → WriteAsync CHỜ                    trừ kho, xuất hóa đơn
                               (backpressure)
 Complete() ─────────────────► báo "hết việc" ──────────────────────► vòng await foreach kết thúc
```

```csharp
using System.Threading.Channels;

namespace Bookstore;

public record OrderPlaced(int OrderId, string Email);

public static class OrderPipeline
{
    public static async Task RunAsync(CancellationToken ct = default)
    {
        var channel = Channel.CreateBounded<OrderPlaced>(new BoundedChannelOptions(capacity: 100)
        {
            FullMode = BoundedChannelFullMode.Wait,   // đầy thì producer chờ (backpressure)
            SingleWriter = false,
            SingleReader = false,
        });

        // 2 consumer chạy song song
        Task[] consumers = Enumerable.Range(1, 2)
            .Select(n => ConsumeAsync(n, channel.Reader, ct))
            .ToArray();

        // Producer
        for (int i = 1; i <= 10; i++)
            await channel.Writer.WriteAsync(new OrderPlaced(i, $"user{i}@mail.com"), ct);

        channel.Writer.Complete();          // báo không còn dữ liệu
        await Task.WhenAll(consumers);      // chờ consumer xử lý hết phần còn lại
    }

    private static async Task ConsumeAsync(int worker, ChannelReader<OrderPlaced> reader, CancellationToken ct)
    {
        await foreach (var order in reader.ReadAllAsync(ct))
        {
            await Task.Delay(50, ct);       // giả lập gửi email xác nhận
            Console.WriteLine($"[worker {worker}] Đã gửi mail đơn #{order.OrderId}");
        }
    }
}
```

- **Bounded** (có giới hạn) cho production: không để hàng đợi phình vô hạn khi consumer chậm. `FullMode` còn có `DropOldest`, `DropNewest`, `DropWrite` cho dữ liệu "mất cũng được" (telemetry).
- **Unbounded** (`Channel.CreateUnbounded<T>()`) chỉ khi chắc chắn producer không vượt consumer lâu dài.
- `Complete()` là bắt buộc để consumer biết lúc dừng; quên nó thì `await foreach` chờ mãi.

### Song song hóa: Parallel và PLINQ

**CPU-bound**: `Parallel.For` / `Parallel.ForEach` chia việc cho các thread trong pool, mặc định dùng hết core.

```csharp
using System.Security.Cryptography;
using System.Text;

string[] isbns = Enumerable.Range(1, 2_000).Select(i => $"978-{i:D9}").ToArray();
var hashes = new string[isbns.Length];

Parallel.For(0, isbns.Length, i =>
{
    // mỗi i chỉ ghi vào ô riêng của mảng → không cần lock
    byte[] digest = SHA256.HashData(Encoding.UTF8.GetBytes(isbns[i]));
    hashes[i] = Convert.ToHexString(digest)[..8];
});

// PLINQ: thêm AsParallel() vào truy vấn LINQ
long heavyCount = isbns.AsParallel().Count(s => s.EndsWith('7'));
```

**I/O-bound có giới hạn**: `Parallel.ForEachAsync` (.NET 6+) nhận lambda async và giới hạn số việc đồng thời, gọn hơn tự viết `SemaphoreSlim`:

```csharp
var ids = Enumerable.Range(1, 40);
var results = new ConcurrentBag<string>();

await Parallel.ForEachAsync(ids,
    new ParallelOptions { MaxDegreeOfParallelism = 8, CancellationToken = CancellationToken.None },
    async (id, ct) =>
    {
        await Task.Delay(100, ct);               // giả lập gọi API giá sách
        results.Add($"book-{id}");
    });

Console.WriteLine(results.Count);                // 40, mất khoảng 5 x 100 ms
```

| | `Task.WhenAll` | `Parallel.ForEachAsync` | `Parallel.ForEach` |
|---|---|---|---|
| Loại việc | I/O | I/O | CPU |
| Giới hạn đồng thời | Không (tự thêm semaphore) | `MaxDegreeOfParallelism` | `MaxDegreeOfParallelism` |
| Lấy kết quả | Mảng kết quả theo thứ tự | Tự gom (concurrent collection) | Tự gom |
| Trong ASP.NET Core request | ✅ | ✅ (giới hạn nhỏ) | ⚠️ Chiếm nhiều thread pool của các request khác |

> ⚠️ Song song hóa không miễn phí: chia việc, đồng bộ, cạnh tranh cache CPU. Với vòng lặp nhỏ hoặc thân vòng lặp rất nhẹ, bản tuần tự thường **nhanh hơn**. Luôn đo (Bài 14: BenchmarkDotNet).

### Vài tiện ích thread-safe nên biết

- `Random` instance **không** thread-safe → dùng `Random.Shared` (.NET 6+).
- `Lazy<T>` (mặc định `ExecutionAndPublication`): khởi tạo một lần, an toàn đa luồng.
- `ReaderWriterLockSlim`: nhiều reader cùng lúc, writer độc quyền; chỉ đáng dùng khi đọc rất nhiều, ghi rất ít và đã đo thấy `lock` là nút cổ chai.
- Dữ liệu bất biến (`record`, `ImmutableArray`, `FrozenDictionary` ở [Bài 7](07-collections.md)) không cần lock khi đọc; cập nhật bằng cách tạo bản mới rồi gán tham chiếu (atomic).
- `ThreadLocal<T>` gắn với **thread**, không đi theo `await`; `AsyncLocal<T>` đi theo **luồng logic async** (đây là cơ chế dưới `Activity.Current`, logging scope).

---

## ⚠️ Lỗi thường gặp & Best practices

1. **Dùng `List<T>`/`Dictionary` chung giữa các thread** không lock → dữ liệu sai hoặc exception kiểu "Collection was modified", thậm chí vòng lặp vô hạn trong `Dictionary` bị hỏng.
2. **Check-then-act không atomic**: `if (!dict.ContainsKey(k)) dict[k] = ...` kể cả với `ConcurrentDictionary`. Dùng `GetOrAdd`/`AddOrUpdate`/`TryAdd`.
3. **`lock (this)` / lock trên string / typeof** → người ngoài lock cùng object, deadlock.
4. **`await` trong `lock`** (CS1996) → dùng `SemaphoreSlim.WaitAsync` + `try/finally Release`.
5. **Quên `Release()`** khi exception (không đặt trong `finally`) → semaphore cạn dần, hệ thống treo.
6. **Lấy nhiều lock theo thứ tự khác nhau** ở các nơi → deadlock.
7. **`Parallel.ForEach` với lambda async** (`Parallel.ForEach(items, async x => ...)`) → lambda thành `async void`, `ForEach` trả về khi các task còn đang chạy. Dùng `Parallel.ForEachAsync`.
8. **Fan-out không giới hạn** (`WhenAll` 10.000 HTTP call) → cạn connection, bị đối tác chặn. Dùng semaphore/`ForEachAsync`.
9. **Chặn thread trong thread pool** (`.Result`, `Thread.Sleep`) → starvation.
10. **Quên `Complete()`** trên `ChannelWriter` → consumer chờ mãi, app không tắt được.

| ✅ Nên | ❌ Không nên |
|---|---|
| Tránh chia sẻ trạng thái; mỗi thread tính cục bộ rồi gộp | Lock khắp nơi "cho chắc" |
| `Interlocked` cho bộ đếm đơn | `lock` chỉ để tăng một biến |
| `Lock` (.NET 9+) hoặc `object` private readonly | `lock (this)`, `lock ("key")` |
| `SemaphoreSlim` cho vùng có `await` | `Monitor`/`lock` với `await` |
| `Channel<T>` bounded cho producer/consumer | `BlockingCollection` trong code async |
| `Parallel.ForEachAsync` cho I/O có giới hạn | `Parallel.ForEach` + async lambda |

---

## 💼 Câu hỏi phỏng vấn

**1. Concurrency và parallelism khác nhau thế nào? Trong .NET dùng công cụ gì cho mỗi loại?**
<details><summary>Đáp án</summary>

Concurrency là xử lý nhiều việc **đan xen** trong cùng khoảng thời gian (có thể chỉ một core), điển hình là chờ I/O: dùng `async`/`await`, `Task.WhenAll`. Parallelism là nhiều việc **thật sự chạy cùng lúc** trên nhiều core, cho CPU-bound: `Parallel.For/ForEach`, PLINQ. Backend web chủ yếu cần concurrency.
</details>

**2. Kiểu `Lock` của .NET 9 khác gì `lock (object)`?**
<details><summary>Đáp án</summary>

`System.Threading.Lock` là kiểu chuyên dùng để loại trừ lẫn nhau. Khi câu lệnh `lock` nhận một `Lock`, compiler C# 13 sinh code gọi `EnterScope()` (trả về `Lock.Scope`, dispose để thoát) thay vì `Monitor.Enter/Exit` trên object bất kỳ. Kết quả: nhanh hơn, rõ ý đồ, không dính các tính năng thừa của `Monitor` (`Wait/Pulse`, object header). Nếu ép `Lock` về `object` rồi lock, compiler quay lại dùng `Monitor` và cảnh báo CS9216.
</details>

**3. Vì sao không `await` được trong `lock`? Thay bằng gì?**
<details><summary>Đáp án</summary>

`Monitor` gắn quyền sở hữu lock với **thread**. Sau `await`, phần code còn lại có thể chạy trên thread khác, khi đó thread mới gọi `Exit` một lock nó không sở hữu, và thread cũ vẫn "giữ" lock. Compiler chặn bằng lỗi CS1996. Thay bằng `SemaphoreSlim(1, 1)` với `await WaitAsync()` và `Release()` trong `finally`; semaphore không gắn với thread.
</details>

**4. `ConcurrentDictionary.GetOrAdd` có đảm bảo factory chỉ chạy một lần không?**
<details><summary>Đáp án</summary>

Không. Nó đảm bảo chỉ **một giá trị** được lưu và mọi thread nhận cùng giá trị đó, nhưng khi nhiều thread cùng gọi với key chưa có, factory có thể chạy nhiều lần (các kết quả thừa bị bỏ). Nếu factory đắt hoặc có side effect, lưu `Lazy<T>` (hoặc `Lazy<Task<T>>`) làm value để phần việc thật chỉ chạy khi gọi `.Value` trên Lazy được lưu.
</details>

**5. `Channel<T>` dùng để làm gì? Bounded khác unbounded ra sao?**
<details><summary>Đáp án</summary>

Là hàng đợi thread-safe hỗ trợ async cho mô hình producer/consumer: producer `WriteAsync`, consumer `ReadAllAsync`, không chặn thread. Bounded có sức chứa tối đa; khi đầy, tùy `FullMode` mà producer chờ (backpressure) hoặc bỏ phần tử. Unbounded không giới hạn, nhanh hơn chút nhưng có thể ăn hết bộ nhớ nếu consumer chậm. Production nên dùng bounded.
</details>

**6. `Parallel.ForEach` và `Parallel.ForEachAsync` khác nhau thế nào? Vì sao không truyền async lambda vào `Parallel.ForEach`?**
<details><summary>Đáp án</summary>

`Parallel.ForEach` dành cho việc đồng bộ CPU-bound, chặn thread gọi cho tới khi xong. `Parallel.ForEachAsync` (.NET 6+) nhận `Func<T, CancellationToken, ValueTask>`, chạy việc async với `MaxDegreeOfParallelism` giới hạn và trả về `Task` để await. `Parallel.ForEach` nhận `Action<T>`; async lambda thành `async void`, nên `ForEach` coi mỗi phần tử là xong ngay ở `await` đầu tiên, trả về trước khi việc thật hoàn tất và exception bị mất.
</details>

**7. Thread pool starvation là gì? Phát hiện và xử lý thế nào?**
<details><summary>Đáp án</summary>

Là khi mọi thread trong pool đều bị chặn (thường do sync-over-async `.Result`, `Wait()`, `Thread.Sleep`, lock tranh chấp lâu) nên việc mới (kể cả continuation cần để giải phóng chính các thread đó) phải xếp hàng; pool chỉ thêm thread từ từ. Triệu chứng: latency tăng vọt, CPU thấp, số thread tăng dần. Phát hiện bằng `dotnet-counters` (ThreadPool Queue Length, Thread Count), `dotnet-stack`/dump. Xử lý: bỏ chặn, chuyển sang async all the way; `SetMinThreads` chỉ là chữa cháy tạm.
</details>

---

## 🏋️ Bài tập

### Cơ bản
1. Viết chương trình tăng một bộ đếm 1.000.000 lần bằng `Parallel.For` theo 4 cách: không đồng bộ, `lock`, `Interlocked.Increment`, và tính cục bộ theo thread rồi gộp (overload `Parallel.For` có `localInit`/`localFinally`). So sánh kết quả và thời gian.
2. Sửa class `Inventory` trong bài để dùng `Lock` nếu bạn có SDK .NET 9+, và giải thích vì sao `TryReserve` phải kiểm tra và trừ trong cùng một khối lock.

### Trung bình
1. Viết `RateLimitedPriceClient` gọi một API giá sách giả lập (delay 100–300 ms), cho phép tối đa 3 lời gọi đồng thời bằng `SemaphoreSlim`. Gọi 30 ISBN và in thời gian tổng. Làm lại bằng `Parallel.ForEachAsync` và so sánh độ dài code.
2. Viết cache `BookCache` dùng `ConcurrentDictionary<int, Lazy<Task<Book>>>`, đảm bảo 100 lời gọi đồng thời cho cùng id chỉ tải 1 lần. Thêm khả năng hết hạn sau 1 phút.

### Nâng cao
1. Xây pipeline xử lý đơn hàng 3 tầng bằng `Channel<T>`: `Validate` → `ReserveStock` → `SendEmail`, mỗi tầng có số worker riêng (1, 4, 2), channel bounded giữa các tầng. Đảm bảo khi producer `Complete()` thì toàn bộ pipeline tắt sạch sẽ, và hỗ trợ `CancellationToken`. In thống kê số đơn mỗi tầng xử lý.
2. Tái hiện thread pool starvation: một vòng lặp 200 task mỗi task gọi `Task.Delay(100).Wait()`; đo thời gian và quan sát bằng `dotnet-counters monitor -n <tên process> System.Runtime`. Sửa thành `await` và so sánh.

---

## 🔗 Tài liệu tham khảo

- [Managed threading best practices](https://learn.microsoft.com/dotnet/standard/threading/managed-threading-best-practices)
- [The managed thread pool](https://learn.microsoft.com/dotnet/standard/threading/the-managed-thread-pool)
- [lock statement (C# reference)](https://learn.microsoft.com/dotnet/csharp/language-reference/statements/lock)
- [System.Threading.Lock API](https://learn.microsoft.com/dotnet/api/system.threading.lock)
- [Overview of synchronization primitives](https://learn.microsoft.com/dotnet/standard/threading/overview-of-synchronization-primitives)
- [Thread-safe collections](https://learn.microsoft.com/dotnet/standard/collections/thread-safe/)
- [System.Threading.Channels library](https://learn.microsoft.com/dotnet/core/extensions/channels)
- [Task Parallel Library (TPL)](https://learn.microsoft.com/dotnet/standard/parallel-programming/task-parallel-library-tpl)
- [Parallel.ForEachAsync API](https://learn.microsoft.com/dotnet/api/system.threading.tasks.parallel.foreachasync)
- [Debug ThreadPool starvation](https://learn.microsoft.com/dotnet/core/diagnostics/debug-threadpool-starvation)
