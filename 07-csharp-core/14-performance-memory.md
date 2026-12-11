# Bài 14: Hiệu năng & Bộ nhớ 🏆

> Giai đoạn C#-1: C# Core · [← Bài trước](13-concurrency.md) · [Roadmap](ROADMAP.md) · [Giai đoạn C#-2 →](../08-aspnet-core/01-aspnet-core-hosting.md)

> 🏆 **Bài cuối giai đoạn C#-1.** Bài này khép lại phần ngôn ngữ bằng hiểu biết về bộ nhớ, hiệu năng, đọc/ghi file và JSON, kèm một **mini project tổng hợp** dùng lại kiến thức của cả 14 bài. Sau bài này bạn sẵn sàng sang **Giai đoạn C#-2: ASP.NET Core**.

## 🎯 Mục tiêu

- Hiểu **GC của .NET**: heap được quản lý, các generation 0/1/2, LOH/POH, Workstation vs Server GC.
- Dùng đúng `IDisposable`, `IAsyncDisposable`; biết khi nào (hiếm khi) cần **finalizer** và vì sao `SafeHandle` tốt hơn.
- Dùng `Span<T>`, `ReadOnlySpan<T>`, `Memory<T>`, `stackalloc`, `ArrayPool<T>` để **giảm allocation** ở đường nóng.
- **Đo trước khi tối ưu** với `Stopwatch`, `GC.GetAllocatedBytesForCurrentThread`, BenchmarkDotNet, `dotnet-counters`.
- Đọc/ghi file đúng cách (async, streaming) và dùng **`System.Text.Json`** cơ bản: options, attribute, stream, source generator.

## 🧰 Chuẩn bị

- Đã học [Bài 2](02-syntax-types.md) (value vs reference type, boxing), [Bài 6](06-exception.md) (`using`), [Bài 12](12-async-await.md) và [Bài 13](13-concurrency.md).
- Chạy thử benchmark luôn ở cấu hình **Release**: `dotnet run -c Release`.

---

## 📚 Lý thuyết

### Bộ nhớ trong .NET: stack, heap và GC

- **Stack**: biến cục bộ kiểu value type, tham số, địa chỉ trả về. Cấp phát/giải phóng gần như miễn phí, tự dọn khi method kết thúc.
- **Managed heap**: mọi object kiểu reference (`new Book(...)`, `string`, mảng, closure, boxing...). Cấp phát cũng rất nhanh (chỉ tăng con trỏ), nhưng **dọn dẹp** là việc của **Garbage Collector (GC)**.

GC dựa trên giả thuyết thế hệ: *phần lớn object chết trẻ*. Heap chia thành các generation:

```
 new object ──► ┌────────┐  sống sót  ┌────────┐  sống sót  ┌──────────────────┐
                │ Gen 0  │ ─────────► │ Gen 1  │ ─────────► │      Gen 2       │
                │ nhỏ,   │            │ đệm    │            │ object sống lâu  │
                │ GC rất │            │        │            │ (cache, singleton│
                │ thường │            │        │            │  static...)      │
                └────────┘            └────────┘            └──────────────────┘
                 GC gen0: ~vài trăm µs, rất hay xảy ra        GC gen2 (full): đắt nhất

 ┌──────────────────────────────┐   ┌───────────────────────────────────────┐
 │ LOH - Large Object Heap      │   │ POH - Pinned Object Heap (.NET 5+)    │
 │ object >= 85.000 byte        │   │ buffer cần "ghim" địa chỉ cố định     │
 │ (mảng lớn, chuỗi rất dài)    │   │ cho native I/O                        │
 │ chỉ được dọn khi GC gen2     │   │                                       │
 └──────────────────────────────┘   └───────────────────────────────────────┘
```

Hệ quả thực tế cho backend:

- Object **tạm thời** (DTO trong một request, chuỗi trung gian) chết ở gen0, rẻ. Vấn đề là **tần suất**: hàng triệu allocation mỗi giây → GC gen0 liên tục → CPU và latency tăng.
- Object **sống vừa đủ lâu** để lên gen2 rồi mới chết (cache không giới hạn, buffer giữ qua nhiều request) → full GC, đắt.
- **Mảng lớn tạo liên tục** (đọc file vào `byte[]` 1 MB mỗi request) → LOH phình, full GC. Giải pháp: streaming hoặc `ArrayPool`.

| Chế độ GC | Đặc điểm | Mặc định cho |
|---|---|---|
| Workstation | Một heap, ít bộ nhớ, latency thấp | Console, desktop |
| Server | Mỗi core một heap và một thread GC, throughput cao, tốn RAM hơn | **ASP.NET Core** |
| Background (concurrent) | Gen2 chạy song song với ứng dụng | Bật mặc định ở cả hai |

**DATAS** (Dynamic Adaptation To Application Sizes) giúp Server GC tự co giãn số heap theo tải thực, giảm mạnh bộ nhớ khi chạy container: có từ .NET 8 (phải bật), **bật mặc định từ .NET 9** khi dùng Server GC.

> ⚠️ Đừng gọi `GC.Collect()` trong code ứng dụng. GC tự điều chỉnh tốt hơn; ép collect thường làm object bị đẩy lên gen cao hơn và chậm đi.

> ☕ **So với Java:** Ý tưởng generational giống JVM (young/old). Khác biệt: .NET có **value type** (`struct`, `Span<T>`) nên tránh được nhiều allocation mà Java phải boxing; .NET ít "núm vặn" hơn (không chọn G1/ZGC/Shenandoah, chủ yếu Workstation vs Server và vài cấu hình như `GCHeapHardLimit`, DATAS). Tối ưu .NET tập trung vào **giảm allocation** hơn là tune GC.

### IDisposable, finalizer và SafeHandle

GC chỉ quản lý **bộ nhớ managed**. Tài nguyên ngoài như file handle, socket, kết nối DB, bộ nhớ native thì GC **không biết** khi nào cần trả, nên phải giải phóng tường minh qua `IDisposable` ([Bài 6](06-exception.md)).

```csharp
namespace Bookstore;

// Trường hợp phổ biến nhất: class GIỮ object disposable khác → chỉ cần Dispose, KHÔNG cần finalizer
public sealed class ReportWriter : IDisposable, IAsyncDisposable
{
    private readonly StreamWriter _writer;
    private bool _disposed;

    public ReportWriter(string path) => _writer = new StreamWriter(path);

    public Task WriteLineAsync(string line)
    {
        ObjectDisposedException.ThrowIf(_disposed, this);   // .NET 7+
        return _writer.WriteLineAsync(line);
    }

    public void Dispose()
    {
        if (_disposed) return;            // Dispose phải gọi nhiều lần được
        _writer.Dispose();
        _disposed = true;
    }

    public async ValueTask DisposeAsync()
    {
        if (_disposed) return;
        await _writer.DisposeAsync();     // flush bất đồng bộ
        _disposed = true;
    }
}
```

```csharp
await using (var report = new ReportWriter("report.txt"))
{
    await report.WriteLineAsync("Báo cáo tồn kho");
}   // DisposeAsync() được gọi ở đây, kể cả khi có exception
```

**Finalizer** (`~ClassName()`) được GC gọi trước khi thu hồi object, như lưới an toàn khi quên `Dispose`. Nhưng nó đắt: object có finalizer sống thêm ít nhất một lần GC (bị đẩy lên gen cao hơn), finalizer chạy trên một thread riêng, không biết thứ tự, không đảm bảo thời điểm.

- Chỉ cần finalizer khi class **trực tiếp** giữ handle native (`IntPtr`). Thực tế hầu như không bao giờ: hãy bọc handle trong một lớp con của **`SafeHandle`** (đã có finalizer chuẩn), và class của bạn chỉ cần `Dispose`.
- Class `sealed` như ví dụ trên không cần "Dispose pattern" đầy đủ (`Dispose(bool disposing)` + `GC.SuppressFinalize`); pattern đó dành cho class cho phép kế thừa.

> ☕ **So với Java:** `IDisposable` + `using` ≈ `AutoCloseable` + try-with-resources. Finalizer C# tương tự `finalize()` đã bị deprecate trong Java; cả hai hệ sinh thái đều khuyên không dùng (Java dùng `Cleaner`, .NET dùng `SafeHandle`).

### Span\<T> và Memory\<T>: làm việc với bộ nhớ không cấp phát

`Span<T>` là một "cửa sổ" (con trỏ + độ dài) nhìn vào một vùng bộ nhớ liên tục: mảng, chuỗi, `stackalloc`, bộ nhớ native. **Cắt (slice) Span không sao chép, không cấp phát.**

```
 string line = "42,Clean Code,350000"
              ┌──┬─┬──────────┬─┬──────┐
              │42│,│Clean Code│,│350000│      (một vùng nhớ duy nhất)
              └──┴─┴──────────┴─┴──────┘
 line.Split(',')  → tạo mảng + 3 string mới (4 allocation)
 span[..2]        → chỉ là "nhìn" vào 2 ký tự đầu (0 allocation)
```

```csharp
using System.Globalization;

namespace Bookstore;

public static class CsvParser
{
    // Cách quen thuộc: dễ đọc nhưng cấp phát mảng + chuỗi con cho mỗi dòng
    public static (int Id, decimal Price) ParseWithSplit(string line)
    {
        string[] parts = line.Split(',');
        return (int.Parse(parts[0]), decimal.Parse(parts[^1], CultureInfo.InvariantCulture));
    }

    // Dùng ReadOnlySpan<char>: không cấp phát
    public static bool TryParse(ReadOnlySpan<char> line, out int id, out decimal price)
    {
        id = 0; price = 0;
        int first = line.IndexOf(',');
        int last = line.LastIndexOf(',');
        if (first <= 0 || last <= first) return false;

        return int.TryParse(line[..first], out id)
            && decimal.TryParse(line[(last + 1)..], NumberStyles.Number, CultureInfo.InvariantCulture, out price);
    }
}
```

Đo thử lượng bộ nhớ cấp phát (chạy Release):

```csharp
using Bookstore;

string line = "42,Clean Code,350000";
const int N = 100_000;

long before = GC.GetAllocatedBytesForCurrentThread();
for (int i = 0; i < N; i++) CsvParser.ParseWithSplit(line);
long splitBytes = GC.GetAllocatedBytesForCurrentThread() - before;

before = GC.GetAllocatedBytesForCurrentThread();
for (int i = 0; i < N; i++) CsvParser.TryParse(line, out _, out _);
long spanBytes = GC.GetAllocatedBytesForCurrentThread() - before;

Console.WriteLine($"Split: {splitBytes / N} byte/dòng, Span: {spanBytes / N} byte/dòng");
// Split: ~170 byte/dòng, Span: 0 byte/dòng
```

Giới hạn của `Span<T>`: nó là **`ref struct`**, chỉ sống trên stack.
- Không làm field của class, không bị boxing, không dùng trong lambda capture.
- Không giữ qua `await` (từ C# 13 được khai báo trong method `async`, nhưng vẫn không được dùng vắt qua `await`).
- Cần lưu lại hoặc dùng trong async → dùng **`Memory<T>` / `ReadOnlyMemory<T>`** (struct thường), khi cần xử lý thì lấy `.Span`.

`stackalloc` cấp phát bộ đệm nhỏ trên stack, kết hợp với Span:

```csharp
Span<char> buffer = stackalloc char[32];                 // không cấp phát heap
bool ok = 350_000m.TryFormat(buffer, out int written, "N0", CultureInfo.InvariantCulture);
Console.WriteLine(buffer[..written].ToString());         // "350,000"
```

> ⚠️ Chỉ `stackalloc` kích thước **nhỏ và cố định** (vài trăm byte). Kích thước lấy từ input người dùng → nguy cơ `StackOverflowException` (không bắt được, sập process).

**C# 14** thêm chuyển đổi ngầm "first-class span": mảng tự chuyển thành `Span<T>`/`ReadOnlySpan<T>` trong nhiều ngữ cảnh hơn (kể cả gọi extension method), nên API nhận Span dùng tự nhiên hơn.

### ArrayPool\<T>: tái sử dụng mảng

Cần buffer lớn tạm thời (đọc stream, nén, mã hóa)? Thay vì `new byte[81920]` mỗi lần (vào LOH nếu ≥ 85.000 byte), **mượn** từ pool rồi **trả lại**:

```csharp
using System.Buffers;

static async Task<long> CountBytesAsync(Stream input, CancellationToken ct = default)
{
    byte[] buffer = ArrayPool<byte>.Shared.Rent(81_920);   // có thể nhận mảng LỚN hơn yêu cầu
    try
    {
        long total = 0;
        int read;
        while ((read = await input.ReadAsync(buffer.AsMemory(0, 81_920), ct)) > 0)
            total += read;
        return total;
    }
    finally
    {
        ArrayPool<byte>.Shared.Return(buffer);             // LUÔN trả trong finally
    }
}
```

Quy tắc: chỉ dùng phần `[0..độ dài cần]` vì mảng có thể dài hơn; mảng có thể còn dữ liệu cũ (truyền `clearArray: true` khi trả nếu chứa dữ liệu nhạy cảm); **không dùng mảng sau khi đã trả**.

### Mẹo giảm allocation thường gặp

| Tình huống | ❌ Cấp phát nhiều | ✅ Tốt hơn |
|---|---|---|
| Nối chuỗi trong vòng lặp | `s += x` | `StringBuilder`, `string.Join`, `string.Create` |
| Biết trước số phần tử | `new List<T>()` rồi `Add` dần | `new List<T>(capacity)` |
| Đường nóng chạy hàng triệu lần | Chuỗi LINQ (`Where().Select().ToList()`) | Vòng `for`/`foreach` thường |
| Truyền value type vào `object` | Boxing (`object o = 42`, `ArrayList`) | Generic (`List<int>`) |
| Lambda dùng biến ngoài | Closure cấp phát mỗi lần gọi | `static` lambda, truyền state qua tham số |
| Tìm nhiều ký tự trong chuỗi | `IndexOfAny(new[] {...})` mỗi lần | `SearchValues<char>` tạo một lần (.NET 8+) |
| Dictionary chỉ đọc, tra cứu liên tục | `Dictionary` | `FrozenDictionary` (.NET 8+, [Bài 7](07-collections.md)) |
| Đọc file lớn | `File.ReadAllText` → một chuỗi khổng lồ | Đọc từng dòng / stream |
| `JsonSerializerOptions` | `new` mỗi lần serialize | Tạo **một lần**, dùng lại (static) |

> 💡 Quy tắc vàng: **đo trước, tối ưu sau**. 95% code backend bị chậm vì I/O (N+1 query, thiếu index, gọi API tuần tự), không phải vì allocation. Chỉ áp dụng các kỹ thuật Span/pool ở đường nóng đã được profiler chỉ ra.

### Đo hiệu năng: BenchmarkDotNet và công cụ chẩn đoán

`Stopwatch` đủ cho đo thô. So sánh hai cách viết một cách nghiêm túc (warm-up JIT, chạy nhiều lần, thống kê, đo allocation) thì dùng **BenchmarkDotNet** (package NuGet `BenchmarkDotNet`, MIT):

```csharp
// dotnet add package BenchmarkDotNet
// dotnet run -c Release
using BenchmarkDotNet.Attributes;
using BenchmarkDotNet.Running;
using Bookstore;

BenchmarkRunner.Run<CsvBenchmarks>();

[MemoryDiagnoser]                       // thêm cột Allocated, Gen0
public class CsvBenchmarks
{
    private const string Line = "42,Clean Code,350000";

    [Benchmark(Baseline = true)]
    public (int, decimal) Split() => CsvParser.ParseWithSplit(Line);

    [Benchmark]
    public bool Span() => CsvParser.TryParse(Line, out _, out _);
}
```

Kết quả có dạng (số liệu minh họa, phụ thuộc máy):

```
| Method | Mean      | Ratio | Gen0   | Allocated |
|------- |----------:|------:|-------:|----------:|
| Split  | 120.0 ns  |  1.00 | 0.0300 |     200 B |
| Span   |  45.0 ns  |  0.38 |      - |         - |
```

Theo dõi app đang chạy (cài một lần bằng `dotnet tool install -g dotnet-counters`):
- `dotnet-counters monitor -n Bookstore`: GC heap size, số lần GC từng gen, allocation rate, thread pool.
- `dotnet-trace` / `dotnet-dump` / `dotnet-gcdump`: trace CPU, dump bộ nhớ để tìm leak.

### File I/O cơ bản

Namespace `System.IO`. Với backend, ưu tiên API **async** và **streaming**:

```csharp
string dir = Path.Combine(AppContext.BaseDirectory, "data");   // không tự nối "/" hay "\\"
Directory.CreateDirectory(dir);                                // đã tồn tại thì không lỗi
string path = Path.Combine(dir, "books.csv");

// File nhỏ: đọc/ghi một lần
await File.WriteAllLinesAsync(path, ["Id,Title,Price", "1,Clean Code,350000", "2,Refactoring,420000"]);
string all = await File.ReadAllTextAsync(path);

// File lớn: đọc từng dòng, bộ nhớ không phụ thuộc kích thước file (.NET 7+)
decimal sum = 0;
await foreach (string line in File.ReadLinesAsync(path))
{
    if (CsvParser.TryParse(line, out _, out decimal price)) sum += price;   // dòng tiêu đề tự bị bỏ
}
Console.WriteLine($"Tổng giá: {sum:N0}");

// Ghi nối thêm
await File.AppendAllTextAsync(path, "3,DDD,500000" + Environment.NewLine);
Console.WriteLine(File.Exists(path) ? new FileInfo(path).Length : 0);
```

- `File.ReadAllText/Bytes` nạp **toàn bộ** file vào RAM: chỉ dùng cho file nhỏ (config, template).
- Luôn dùng `Path.Combine`, `Path.GetExtension`... thay vì tự nối chuỗi (khác biệt `/` và `\` giữa Linux container và Windows).
- File người dùng upload: không bao giờ dùng tên file người dùng gửi làm đường dẫn (path traversal). Giai đoạn 2, Bài 12 sẽ nói kỹ.

### System.Text.Json cơ bản

`System.Text.Json` là thư viện JSON có sẵn của .NET, nhanh, ít cấp phát, là mặc định của ASP.NET Core.

```csharp
using System.Text.Encodings.Web;
using System.Text.Json;
using System.Text.Json.Serialization;
using System.Text.Unicode;

namespace Bookstore;

public enum BookFormat { Paperback, Hardcover, Ebook }

public record CatalogBook(
    int Id,
    string Title,
    decimal Price,
    BookFormat Format,
    string? Isbn,                                   // có thể null/thiếu trong JSON
    [property: JsonPropertyName("author_name")] string AuthorName,
    [property: JsonIgnore] string? InternalNote = null);

public static class Json
{
    // Tạo MỘT lần và dùng lại: options cache metadata, tạo mới mỗi lần rất tốn
    public static readonly JsonSerializerOptions Options = new(JsonSerializerDefaults.Web)
    {
        WriteIndented = true,
        Converters = { new JsonStringEnumConverter() },   // enum ↔ "Paperback" thay vì 0
        // Mặc định ký tự ngoài ASCII bị escape: "Bình dân" → "Bình dân".
        // Cho phép giữ nguyên tiếng Việt (ký tự nhạy cảm HTML như < > & vẫn được escape):
        Encoder = JavaScriptEncoder.Create(UnicodeRanges.All),
    };
}
```

```csharp
using System.Text.Json;
using Bookstore;

var book = new CatalogBook(1, "Clean Code", 350_000m, BookFormat.Paperback, null, "Robert C. Martin");

string json = JsonSerializer.Serialize(book, Json.Options);
Console.WriteLine(json);
// { "id": 1, "title": "Clean Code", "price": 350000, "format": "Paperback",
//   "isbn": null, "author_name": "Robert C. Martin" }

CatalogBook? back = JsonSerializer.Deserialize<CatalogBook>(json, Json.Options);
Console.WriteLine(back == book);   // True (record so sánh theo giá trị)

// Stream: không tạo chuỗi trung gian, hợp với file/HTTP body lớn
await using (FileStream fs = File.Create("catalog.json"))
    await JsonSerializer.SerializeAsync(fs, new[] { book }, Json.Options);

await using (FileStream fs = File.OpenRead("catalog.json"))
{
    // Đọc mảng JSON lớn từng phần tử một (.NET 6+)
    await foreach (CatalogBook? b in JsonSerializer.DeserializeAsyncEnumerable<CatalogBook>(fs, Json.Options))
        Console.WriteLine(b?.Title);
}
```

Những điều cần biết:

- `JsonSerializerDefaults.Web`: tên property **camelCase**, đọc không phân biệt hoa thường, cho phép số dạng chuỗi. Đây là cấu hình ASP.NET Core dùng. Từ .NET 9 có sẵn instance `JsonSerializerOptions.Web` (chỉ đọc).
- **Nullable không được kiểm tra mặc định**: JSON thiếu `"title"` vẫn deserialize ra `Title = null` dù kiểu là `string`. Dùng `required` cho property, hoặc bật `RespectNullableAnnotations = true` (.NET 9+), và luôn validate DTO ở biên (giai đoạn 2, Bài 4).
- JSON không biết trước cấu trúc: `JsonDocument` (đọc nhanh, chỉ đọc) hoặc `JsonNode` (sửa được).
- **Source generator** sinh sẵn code serialize lúc biên dịch: nhanh khởi động hơn, bắt buộc khi dùng Native AOT/trimming (giai đoạn 2, Bài 15):

```csharp
using System.Text.Json;
using System.Text.Json.Serialization;

namespace Bookstore;

[JsonSourceGenerationOptions(JsonSerializerDefaults.Web, UseStringEnumConverter = true)]
[JsonSerializable(typeof(List<CatalogBook>))]
public partial class CatalogJsonContext : JsonSerializerContext;

// Dùng: JsonSerializer.Serialize(books, CatalogJsonContext.Default.ListCatalogBook);
```

> ☕ **So với Java:** `System.Text.Json` đóng vai trò như Jackson nhưng có sẵn trong runtime. Khác biệt dễ vấp: mặc định **phân biệt hoa thường** và giữ nguyên tên PascalCase (trừ khi dùng `JsonSerializerDefaults.Web`); không có `ObjectMapper` stateful mà dùng static `JsonSerializer` + `JsonSerializerOptions` dùng lại.

---

## 🏆 Mini project tổng hợp: Catalog Report

Viết một console app đọc file `catalog.json` (hàng nghìn cuốn sách), tính thống kê và ghi `report.json`. Mỗi phần dùng lại kiến thức một bài:

| Phần | Kiến thức |
|---|---|
| `record`, `enum`, DTO bất biến | Bài 3, 4 |
| `string?`, `required`, pattern matching phân loại giá | Bài 11 |
| LINQ group/aggregate | Bài 10 |
| Đọc/ghi JSON bằng stream, `await foreach`, `CancellationToken` | Bài 12, bài này |
| Xử lý song song có giới hạn (phần mở rộng ở Bài tập) | Bài 13 |
| Đo thời gian và allocation | Bài này |

Khung chương trình:

```csharp
using System.Diagnostics;
using System.Text.Json;
using Bookstore;

using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(30));
var sw = Stopwatch.StartNew();
long allocBefore = GC.GetTotalAllocatedBytes();

// 1. Tạo dữ liệu mẫu (lần đầu)
if (!File.Exists("catalog.json"))
{
    var sample = Enumerable.Range(1, 5_000).Select(i => new CatalogBook(
        i, $"Book {i}", 50_000m + i % 50 * 10_000m, (BookFormat)(i % 3),
        i % 7 == 0 ? null : $"978-{i:D10}", $"Author {i % 120}"));
    await using var output = File.Create("catalog.json");
    await JsonSerializer.SerializeAsync(output, sample, Json.Options, cts.Token);
}

// 2. Đọc streaming + phân loại bằng pattern matching
var books = new List<CatalogBook>();
int missingIsbn = 0;
await using (var input = File.OpenRead("catalog.json"))
{
    await foreach (var b in JsonSerializer.DeserializeAsyncEnumerable<CatalogBook>(input, Json.Options, cts.Token))
    {
        if (b is null) continue;
        if (b.Isbn is null) missingIsbn++;
        books.Add(b);
    }
}

static string PriceBand(decimal price) => price switch
{
    < 100_000 => "Bình dân",
    >= 100_000 and < 300_000 => "Phổ thông",
    _ => "Cao cấp",
};

// 3. Thống kê bằng LINQ
var report = new
{
    Total = books.Count,
    MissingIsbn = missingIsbn,
    ByFormat = books.GroupBy(b => b.Format).ToDictionary(g => g.Key.ToString(), g => g.Count()),
    ByPriceBand = books.GroupBy(b => PriceBand(b.Price)).ToDictionary(g => g.Key, g => g.Count()),
    TopAuthors = books.GroupBy(b => b.AuthorName)
        .OrderByDescending(g => g.Sum(b => b.Price))
        .Take(3)
        .Select(g => new { Author = g.Key, Revenue = g.Sum(b => b.Price) }),
};

// 4. Ghi báo cáo + số liệu hiệu năng
await using (var output = File.Create("report.json"))
    await JsonSerializer.SerializeAsync(output, report, Json.Options, cts.Token);

Console.WriteLine($"{books.Count} cuốn, {sw.ElapsedMilliseconds} ms, " +
                  $"{(GC.GetTotalAllocatedBytes() - allocBefore) / 1024} KB cấp phát, " +
                  $"GC gen0/1/2: {GC.CollectionCount(0)}/{GC.CollectionCount(1)}/{GC.CollectionCount(2)}");
```

Yêu cầu mở rộng nằm ở phần Bài tập Nâng cao bên dưới.

---

## ⚠️ Lỗi thường gặp & Best practices

1. **Tối ưu khi chưa đo**: viết code Span/pool khó đọc ở chỗ không phải nút cổ chai. Đo bằng BenchmarkDotNet/profiler trước.
2. **Benchmark ở chế độ Debug** hoặc chỉ chạy một lần với `Stopwatch` → kết quả vô nghĩa (chưa JIT tối ưu, nhiễu).
3. **Gọi `GC.Collect()`** để "giải phóng RAM" → thường làm chậm hơn.
4. **Quên `Dispose`** stream, `HttpResponseMessage`, `CancellationTokenSource`... → rò rỉ handle. Dùng `using`/`await using`.
5. **Viết finalizer khi không giữ handle native** → object sống lâu hơn, GC chậm hơn.
6. **Cache không giới hạn** (`static Dictionary` lớn dần) → object lên gen2, bộ nhớ tăng mãi (memory leak kiểu managed). Dùng cache có giới hạn/hết hạn (giai đoạn 2, Bài 9).
7. **Event handler không gỡ** (`publisher.Event += handler` với publisher sống lâu) → giữ subscriber không cho GC thu hồi.
8. **Dùng `ArrayPool` sai**: quên trả, trả hai lần, dùng sau khi trả, hoặc dùng cả mảng dù chỉ cần một phần.
9. **`new JsonSerializerOptions()` mỗi lần serialize** → tốn CPU, cấp phát nhiều. Tạo một lần dùng lại.
10. **`File.ReadAllText` file hàng trăm MB** → LOH, OutOfMemory. Đọc theo stream/dòng.
11. **Tin rằng `string` không null sau khi deserialize JSON** → validate hoặc `required`/`RespectNullableAnnotations`.

| ✅ Nên | ❌ Không nên |
|---|---|
| Đo bằng BenchmarkDotNet, `dotnet-counters` | Đoán chỗ chậm |
| `using`/`await using` cho mọi `IDisposable` | Chờ GC "tự dọn" tài nguyên ngoài |
| `SafeHandle` cho handle native | Tự viết finalizer |
| Span/`ArrayPool` ở đường nóng đã đo | Span hóa toàn bộ codebase |
| Streaming file/JSON lớn | Nạp toàn bộ vào RAM |
| `JsonSerializerOptions` static dùng lại | Tạo options mới mỗi lần |

---

## 💼 Câu hỏi phỏng vấn

**1. GC của .NET hoạt động thế nào? Vì sao chia generation?**
<details><summary>Đáp án</summary>

GC là generational, mark-and-compact: tìm object còn được tham chiếu từ các root (biến stack, static, handle), dọn object chết và dồn bộ nhớ. Heap chia gen0 (object mới), gen1 (đệm), gen2 (sống lâu), cộng LOH cho object ≥ 85.000 byte và POH cho object ghim. Vì phần lớn object chết trẻ, GC gen0 chỉ quét vùng nhỏ nên rất nhanh và chạy thường xuyên; gen2 (full GC) đắt nên hiếm. Object sống sót được đẩy lên gen cao hơn.
</details>

**2. `Dispose` và finalizer khác nhau thế nào? Khi nào cần finalizer?**
<details><summary>Đáp án</summary>

`Dispose` là giải phóng tài nguyên **tường minh, xác định thời điểm**, do code gọi (qua `using`). Finalizer do GC gọi ở thời điểm không xác định, trên thread finalizer, làm object sống lâu hơn. Chỉ cần finalizer khi class trực tiếp giữ tài nguyên native không được bọc; thực tế nên bọc bằng `SafeHandle` (đã có finalizer) nên class thường không cần finalizer. Nếu có finalizer thì `Dispose` gọi `GC.SuppressFinalize(this)`.
</details>

**3. `Span<T>` là gì? Vì sao không dùng được trong method async qua `await`?**
<details><summary>Đáp án</summary>

`Span<T>` là `ref struct` biểu diễn một vùng nhớ liên tục (mảng, chuỗi, stack, native) cho phép đọc/ghi, cắt lát mà không cấp phát. Là `ref struct` nên nó chỉ được sống trên stack: không làm field của class, không boxing, không capture trong lambda. Qua `await`, biến cục bộ bị chuyển thành field của state machine trên heap, điều này vi phạm ràng buộc trên, nên compiler cấm. Dùng `Memory<T>` khi cần lưu hoặc vắt qua `await`, rồi lấy `.Span` trong đoạn đồng bộ.
</details>

**4. LOH là gì và vì sao cần quan tâm?**
<details><summary>Đáp án</summary>

Large Object Heap chứa object ≥ 85.000 byte (thường là mảng lớn). LOH chỉ được dọn khi GC gen2 và mặc định không compact (tránh chi phí sao chép), nên cấp phát mảng lớn liên tục gây full GC thường xuyên và phân mảnh bộ nhớ. Giải pháp: tái sử dụng buffer (`ArrayPool`), xử lý dạng streaming, tránh đọc cả file/response lớn vào một mảng.
</details>

**5. Workstation GC và Server GC khác nhau thế nào? ASP.NET Core dùng loại nào?**
<details><summary>Đáp án</summary>

Workstation GC dùng một heap, tối ưu cho latency và bộ nhớ thấp (app desktop/console). Server GC dùng một heap và một thread GC cho mỗi core, throughput cao hơn nhưng tốn bộ nhớ hơn. ASP.NET Core mặc định Server GC. Từ .NET 9, DATAS bật mặc định với Server GC, tự điều chỉnh số heap theo tải để giảm bộ nhớ (đặc biệt có ích trong container).
</details>

**6. Khi deserialize JSON vào `record Book(string Title)`, nếu JSON thiếu `title` thì sao?**
<details><summary>Đáp án</summary>

Mặc định `System.Text.Json` không kiểm tra nullable annotation nên `Title` nhận `null` dù khai báo không-null, và lỗi chỉ lộ ra sau đó (NRE). Cách phòng: dùng `required` cho property (thiếu → `JsonException`), bật `RespectNullableAnnotations`/`RespectRequiredConstructorParameters` (.NET 9+), và validate DTO ở biên hệ thống.
</details>

**7. Bạn sẽ làm gì khi một API .NET dùng RAM tăng dần theo thời gian?**
<details><summary>Đáp án</summary>

Theo dõi bằng `dotnet-counters` (GC heap size, gen2 size, LOH size, allocation rate) để phân biệt rò rỉ thật hay chỉ là GC chưa chạy. Chụp hai bản `dotnet-gcdump`/`dotnet-dump` cách nhau một khoảng thời gian, so sánh xem kiểu object nào tăng và ai giữ tham chiếu (root). Nghi phạm phổ biến: cache/static collection không giới hạn, event handler không gỡ, `IDisposable` không dispose, `HttpClient` tạo mới liên tục, timer không dừng.
</details>

---

## 🏋️ Bài tập

### Cơ bản
1. Viết class `TempFile : IDisposable` tạo file tạm khi khởi tạo và xóa file khi `Dispose`. Kiểm tra bằng `using`, kể cả khi có exception trong khối.
2. Đọc một file CSV sách bằng `File.ReadLinesAsync`, đếm số dòng hợp lệ dùng `CsvParser.TryParse`, ghi kết quả ra `summary.json` bằng `System.Text.Json`.
3. Dùng `GC.GetAllocatedBytesForCurrentThread()` so sánh lượng cấp phát khi nối 10.000 chuỗi bằng `+=` và bằng `StringBuilder`.

### Trung bình
1. Cài BenchmarkDotNet, benchmark 3 cách tính tổng giá từ chuỗi CSV 10.000 dòng: `Split` + LINQ, `Split` + vòng lặp, `ReadOnlySpan<char>`. Báo cáo Mean và Allocated, giải thích kết quả.
2. Viết `JsonSerializerContext` bằng source generator cho `List<CatalogBook>`, so sánh thời gian serialize lần đầu (cold start) với cách dùng reflection.
3. Viết `CopyLargeFileAsync(string src, string dst, IProgress<double> progress, CancellationToken ct)` dùng buffer từ `ArrayPool<byte>`, báo tiến độ phần trăm, hủy được giữa chừng và dọn file dở dang.

### Nâng cao
1. **Hoàn thiện mini project Catalog Report:**
   - Tách code thành các class (`CatalogReader`, `CatalogAnalyzer`, `ReportWriter`), file-scoped namespace, nullable bật, không có cảnh báo.
   - Thêm validate từng cuốn bằng pattern matching (giá âm, tiêu đề rỗng, ISBN sai định dạng), ghi danh sách lỗi vào `errors.json` thay vì dừng chương trình.
   - Giả lập "tra giá khuyến mãi" cho mỗi cuốn qua một API chậm (`Task.Delay(20)`), chạy bằng `Parallel.ForEachAsync` tối đa 16 đồng thời, hỗ trợ Ctrl+C hủy (`Console.CancelKeyPress` + `CancellationTokenSource`).
   - In thời gian, tổng allocation và số lần GC; thử với 100.000 cuốn và tối ưu sao cho bộ nhớ đỉnh không tăng tuyến tính theo kích thước file (gợi ý: không giữ toàn bộ `List`, tính thống kê dần).
2. Viết một bộ nhớ đệm LRU giới hạn số phần tử, thread-safe, và dùng `dotnet-counters` để chứng minh bộ nhớ ổn định khi chạy 10 phút với khóa ngẫu nhiên, so với phiên bản `static Dictionary` không giới hạn.

---

## 🔗 Tài liệu tham khảo

- [Fundamentals of garbage collection](https://learn.microsoft.com/dotnet/standard/garbage-collection/fundamentals)
- [Workstation and server GC](https://learn.microsoft.com/dotnet/standard/garbage-collection/workstation-server-gc)
- [Dynamic adaptation to application sizes (DATAS)](https://learn.microsoft.com/dotnet/standard/garbage-collection/datas)
- [Implement a Dispose method](https://learn.microsoft.com/dotnet/standard/garbage-collection/implementing-dispose)
- [Implement a DisposeAsync method](https://learn.microsoft.com/dotnet/standard/garbage-collection/implementing-disposeasync)
- [Memory\<T> and Span\<T> usage guidelines](https://learn.microsoft.com/dotnet/standard/memory-and-spans/memory-t-usage-guidelines)
- [ArrayPool\<T> API](https://learn.microsoft.com/dotnet/api/system.buffers.arraypool-1)
- [File and stream I/O](https://learn.microsoft.com/dotnet/standard/io/)
- [JSON serialization and deserialization in .NET](https://learn.microsoft.com/dotnet/standard/serialization/system-text-json/overview)
- [Source generation in System.Text.Json](https://learn.microsoft.com/dotnet/standard/serialization/system-text-json/source-generation)
- [Respect nullable annotations / required properties](https://learn.microsoft.com/dotnet/standard/serialization/system-text-json/nullable-annotations)
- [dotnet-counters](https://learn.microsoft.com/dotnet/core/diagnostics/dotnet-counters)
- [BenchmarkDotNet](https://benchmarkdotnet.org/)

---

➡️ **Tiếp theo:** [Giai đoạn C#-2: ASP.NET Core, Bài 1: ASP.NET Core & Hosting](../08-aspnet-core/01-aspnet-core-hosting.md), nơi bạn bắt đầu xây `BookstoreApi`.
