# Bài 16: Iterator 🔵

> Chuyên đề: Design Pattern · [← Bài trước](15-interpreter.md) · [Roadmap](ROADMAP.md) · [Bài sau →](17-mediator.md)

> **Bối cảnh:** Kế toán cần file CSV **toàn bộ đơn hàng năm nay**, khoảng 1,2 triệu dòng. Phiên bản đầu `ToListAsync()` cả bảng rồi ghi file: container ngốn 3 GB RAM rồi bị kill. Phiên bản hai phân trang `OFFSET/LIMIT`, nhưng code ghi CSV bị trộn với vòng lặp phân trang và càng về các trang sau càng chậm. Đồng thời, job đồng bộ trạng thái vận đơn phải đọc API của nhà vận chuyển trả về từng trang 100 bản ghi. Cả hai bài toán đều cần cùng một thứ: **duyệt qua một chuỗi phần tử rất dài mà không cần biết nó được lấy về thế nào**. Đó là Iterator.

## 🎯 Mục tiêu

- Phát biểu được ý định của Iterator: duyệt phần tử của một tập hợp mà không lộ cấu trúc bên trong.
- Viết iterator **lười (lazy)** bằng `yield return` / `IAsyncEnumerable<T>` (C#) và `Iterator` / `Stream` (Java).
- Duyệt dữ liệu lớn theo lô bằng **keyset pagination**, và stream kết quả ra HTTP response.
- Tránh các bẫy: liệt kê nhiều lần, thực thi trì hoãn, sửa collection khi đang duyệt, quên đóng stream.

## 🧰 Chuẩn bị

- Collections, LINQ: [C# bài 7](../07-csharp-core/07-collections.md), [C# bài 10](../07-csharp-core/10-linq.md); [Java bài 7](../01-java-core/07-collections.md), [Java bài 10: Stream](../01-java-core/10-stream-api.md).
- Async: [C# bài 12](../07-csharp-core/12-async-await.md).
- Phân trang trong DB: [Database Index](../05-database-index/ROADMAP.md), [ASP.NET Core bài 7](../08-aspnet-core/07-data-access-advanced.md).

---

## 📚 Lý thuyết

### Vấn đề & ý tưởng

GoF: *"Cung cấp cách truy cập tuần tự các phần tử của một object tổng hợp mà không làm lộ biểu diễn bên dưới của nó."*

Người dùng tập hợp chỉ cần hai thao tác: **"còn phần tử không?"** và **"lấy phần tử kế tiếp"**. Dữ liệu nằm trong mảng, cây, nhiều trang DB hay nhiều lần gọi HTTP là chuyện **bên trong** iterator:

```
 Client: foreach (var order in orders) WriteCsv(order);
                         │
                         ▼  MoveNext() / Current
 ┌────────────────────────────────────────────────────────┐
 │ Iterator: "trang hiện tại hết chưa? hết thì lấy trang  │
 │ kế tiếp (WHERE id > lastId LIMIT 1000)"                 │
 └────────────────────────────────────────────────────────┘
                         │
                         ▼
               DB / API / file / cây
```

Ngày nay Iterator nằm sẵn trong ngôn ngữ (`foreach`, `IEnumerable<T>`, `Iterable<T>`), nên hiếm khi phải cài từ đầu. Giá trị của bài này nằm ở việc **viết iterator lười** cho nguồn dữ liệu riêng của bạn, và hiểu hành vi của nó.

### Cấu trúc

```mermaid
classDiagram
    class IEnumerable~T~ {
        <<interface>>
        +GetEnumerator() IEnumerator~T~
    }
    class IEnumerator~T~ {
        <<interface>>
        +MoveNext() bool
        +Current T
    }
    class OrderSource {
        +GetEnumerator()
    }
    class PagedOrderEnumerator {
        -buffer
        -lastId
        +MoveNext() bool
        +Current
    }
    IEnumerable <|.. OrderSource
    IEnumerator <|.. PagedOrderEnumerator
    OrderSource ..> PagedOrderEnumerator : tạo
```

| Thành phần GoF | C# | Java |
|---|---|---|
| Aggregate | `IEnumerable<T>` / `IAsyncEnumerable<T>` | `Iterable<T>` |
| `CreateIterator()` | `GetEnumerator()` | `iterator()` |
| Iterator | `IEnumerator<T>` (`MoveNext`, `Current`) | `Iterator<T>` (`hasNext`, `next`) |
| Cú pháp duyệt | `foreach`, `await foreach` | for-each, `Stream` |

`GetEnumerator()` / `iterator()` chính là **Factory Method** ([bài 2](02-factory-method.md)): mỗi collection tự quyết định iterator của mình.

### Ví dụ tối giản

Duyệt một API trả về từng trang, như thể đó là một danh sách liền mạch.

**C#**

```csharp
public sealed record Page<T>(IReadOnlyList<T> Items, string? NextCursor);

public interface IShipmentApi
{
    Task<Page<Shipment>> ListAsync(string? cursor, int pageSize, CancellationToken ct);
}

public static class ShipmentApiExtensions
{
    // Iterator lười: chỉ gọi trang kế tiếp khi người dùng duyệt tới
    public static async IAsyncEnumerable<Shipment> ListAllAsync(
        this IShipmentApi api, int pageSize = 100, [EnumeratorCancellation] CancellationToken ct = default)
    {
        string? cursor = null;
        do
        {
            var page = await api.ListAsync(cursor, pageSize, ct);
            foreach (var item in page.Items) yield return item;
            cursor = page.NextCursor;
        } while (cursor is not null);
    }
}

// Client không biết gì về phân trang
await foreach (var s in api.ListAllAsync(ct: ct))
{
    if (s.Status == "delivered") await MarkDeliveredAsync(s.OrderId, ct);
}

// Dừng sớm: chỉ gọi đúng số trang cần thiết
var first5Late = await api.ListAllAsync(ct: ct).Where(s => s.IsLate).Take(5).ToListAsync(ct);
```

(`Where`/`Take`/`ToListAsync` trên `IAsyncEnumerable<T>` có sẵn trong .NET 10 (`System.Linq.AsyncEnumerable`); với .NET 8/9 dùng package `System.Linq.Async`.)

**Java**

```java
public record Page<T>(List<T> items, String nextCursor) {}

public interface ShipmentApi {
    Page<Shipment> list(String cursor, int pageSize);
}

public final class PagedIterator<T> implements Iterator<T> {
    private final BiFunction<String, Integer, Page<T>> fetch;
    private final int pageSize;
    private Iterator<T> current = Collections.emptyIterator();
    private String cursor;
    private boolean lastPage;

    public PagedIterator(BiFunction<String, Integer, Page<T>> fetch, int pageSize) {
        this.fetch = fetch;
        this.pageSize = pageSize;
    }

    @Override
    public boolean hasNext() {
        while (!current.hasNext() && !lastPage) {          // trang hiện tại hết → lấy trang kế
            var page = fetch.apply(cursor, pageSize);
            current = page.items().iterator();
            cursor = page.nextCursor();
            lastPage = cursor == null;
        }
        return current.hasNext();
    }

    @Override
    public T next() {
        if (!hasNext()) throw new NoSuchElementException();
        return current.next();
    }

    public static <T> Stream<T> stream(BiFunction<String, Integer, Page<T>> fetch, int pageSize) {
        var it = new PagedIterator<>(fetch, pageSize);
        return StreamSupport.stream(Spliterators.spliteratorUnknownSize(it, Spliterator.ORDERED), false);
    }
}

// Dùng
PagedIterator.stream(api::list, 100)
        .filter(Shipment::isLate)
        .limit(5)                                    // dừng sớm: chỉ gọi đủ số trang cần
        .forEach(System.out::println);
```

So sánh độ dài: C# có `yield return` nên compiler tự sinh state machine; Java phải tự giữ trạng thái (`current`, `cursor`, `lastPage`) trong class. Kết quả dùng như nhau.

### Các biến thể

**1. Iterator nội (internal) và ngoại (external).**

| | External iterator | Internal iterator |
|---|---|---|
| Ai điều khiển vòng lặp | Client (`foreach`, `MoveNext`) | Collection (`forEach(lambda)`, `List<T>.ForEach`) |
| Dừng sớm, duyệt song song hai tập | Dễ | Khó |
| Ví dụ | `foreach`, `Iterator` | `Iterable.forEach`, `Stream` pipeline |

**2. Iterator cho cây** (xem [Composite](08-composite.md)): duyệt theo chiều sâu bằng `yield return` đệ quy, hoặc bằng `Stack` để tránh tràn stack với cây sâu.

```csharp
public static IEnumerable<Category> DepthFirst(Category root)
{
    var stack = new Stack<Category>([root]);
    while (stack.TryPop(out var node))
    {
        yield return node;
        foreach (var child in node.Children.AsEnumerable().Reverse()) stack.Push(child);
    }
}
```

**3. Chia lô (batching):** gom phần tử thành nhóm để xử lý theo lô (ghi DB, gọi API bulk).

```csharp
await foreach (var batch in orders.Chunk(500))        // .NET 10 có Chunk cho IAsyncEnumerable; .NET 6+ có cho IEnumerable
    await bulkApi.SendAsync(batch, ct);
```

```java
// Java 22+: stream.gather(Gatherers.windowFixed(500)); với Java 21 tự gom bằng list tạm
```

---

## 🛒 Áp dụng vào dự án

### Code "trước": mùi code

**C#**

```csharp
app.MapGet("/admin/orders/export", async (BookstoreDb db) =>
{
    var orders = await db.Orders.Include(o => o.Lines).Where(o => o.CreatedAt.Year == 2026).ToListAsync(); // 1,2 triệu dòng vào RAM
    var sb = new StringBuilder();
    foreach (var o in orders) sb.AppendLine($"{o.Id},{o.Total},{o.Status}");
    return Results.File(Encoding.UTF8.GetBytes(sb.ToString()), "text/csv", "orders.csv");                 // thêm 1 bản sao nữa
});

// Phiên bản "phân trang": logic CSV trộn với logic phân trang, OFFSET càng lớn càng chậm
for (var page = 0; ; page++)
{
    var batch = await db.Orders.OrderBy(o => o.Id).Skip(page * 1000).Take(1000).ToListAsync();
    if (batch.Count == 0) break;
    foreach (var o in batch) await writer.WriteLineAsync($"{o.Id},{o.Total}");
}
```

**Java**

```java
@GetMapping("/admin/orders/export")
public ResponseEntity<byte[]> export() {
    var orders = orderRepo.findAll();                        // toàn bộ bảng vào bộ nhớ
    var csv = orders.stream().map(o -> o.getId() + "," + o.getTotal()).collect(Collectors.joining("\n"));
    return ResponseEntity.ok().body(csv.getBytes(StandardCharsets.UTF_8));
}
```

Mùi code:
- **Nạp hết vào bộ nhớ** dữ liệu không giới hạn.
- **Dựng cả file trong RAM** trước khi gửi.
- Phân trang **OFFSET**: DB vẫn phải đọc và bỏ qua mọi dòng trước đó, trang càng sau càng chậm.
- Logic "lấy dữ liệu" và "xử lý dữ liệu" trộn lẫn.

### Refactor bằng pattern

Tách thành: (1) một iterator lười lấy đơn hàng theo **keyset pagination**, (2) phần ghi CSV chỉ biết duyệt, (3) ghi thẳng ra response stream.

**C#**

```csharp
public sealed record OrderRow(long Id, DateTime CreatedAt, decimal Total, string Status);

public sealed class OrderExportSource(BookstoreDb db)
{
    public async IAsyncEnumerable<OrderRow> ReadAsync(DateTime from, DateTime to,
        [EnumeratorCancellation] CancellationToken ct = default)
    {
        const int batchSize = 2_000;
        long lastId = 0;
        while (true)
        {
            // Keyset: WHERE id > lastId ORDER BY id LIMIT n → dùng index khóa chính, tốc độ đều mọi trang
            var batch = await db.Orders.AsNoTracking()
                .Where(o => o.CreatedAt >= from && o.CreatedAt < to && o.Id > lastId)
                .OrderBy(o => o.Id)
                .Take(batchSize)
                .Select(o => new OrderRow(o.Id, o.CreatedAt, o.Total, o.Status.ToString()))
                .ToListAsync(ct);

            foreach (var row in batch) yield return row;
            if (batch.Count < batchSize) yield break;
            lastId = batch[^1].Id;
        }
    }
}

app.MapGet("/admin/orders/export", async (HttpContext http, OrderExportSource source, CancellationToken ct) =>
{
    http.Response.ContentType = "text/csv; charset=utf-8";
    http.Response.Headers.ContentDisposition = "attachment; filename=orders-2026.csv";

    await using var writer = new StreamWriter(http.Response.Body, new UTF8Encoding(encoderShouldEmitUTF8Identifier: true));
    await writer.WriteLineAsync("id,created_at,total,status");

    await foreach (var o in source.ReadAsync(new(2026, 1, 1), new(2027, 1, 1), ct))
        await writer.WriteLineAsync($"{o.Id},{o.CreatedAt:O},{o.Total.ToString(CultureInfo.InvariantCulture)},{o.Status}");
});
```

Bộ nhớ dùng cố định ở mức **một lô** (2.000 dòng), bất kể bảng có bao nhiêu dòng; người dùng bắt đầu nhận file ngay.

> 📝 EF Core còn có `AsAsyncEnumerable()` để stream **một** truy vấn duy nhất từ DB (giữ kết nối mở suốt quá trình đọc). Cách đó đơn giản hơn, nhưng giữ một transaction/kết nối dài; keyset theo lô thì mỗi lô là một truy vấn ngắn, dễ tiếp tục lại nếu bị ngắt (nhớ `lastId`).

**Java**

```java
public record OrderRow(long id, Instant createdAt, BigDecimal total, String status) {}

@Component
public class OrderExportSource {
    private static final int BATCH = 2_000;
    private final JdbcClient jdbc;
    public OrderExportSource(JdbcClient jdbc) { this.jdbc = jdbc; }

    public Stream<OrderRow> read(Instant from, Instant to) {
        var it = new PagedIterator<OrderRow>((cursor, size) -> {
            long lastId = cursor == null ? 0 : Long.parseLong(cursor);
            var rows = jdbc.sql("""
                    SELECT id, created_at, total, status FROM orders
                    WHERE created_at >= :from AND created_at < :to AND id > :lastId
                    ORDER BY id LIMIT :size
                    """)
                    .param("from", Timestamp.from(from)).param("to", Timestamp.from(to))
                    .param("lastId", lastId).param("size", size)
                    .query((rs, i) -> new OrderRow(rs.getLong(1), rs.getTimestamp(2).toInstant(), rs.getBigDecimal(3), rs.getString(4)))
                    .list();
            var next = rows.size() < size ? null : String.valueOf(rows.getLast().id());
            return new Page<>(rows, next);
        }, BATCH);
        return StreamSupport.stream(Spliterators.spliteratorUnknownSize(it, Spliterator.ORDERED), false);
    }
}

@GetMapping(value = "/admin/orders/export", produces = "text/csv")
public ResponseEntity<StreamingResponseBody> export() {
    StreamingResponseBody body = out -> {
        try (var writer = new BufferedWriter(new OutputStreamWriter(out, StandardCharsets.UTF_8));
             var rows = source.read(Instant.parse("2026-01-01T00:00:00Z"), Instant.parse("2027-01-01T00:00:00Z"))) {
            writer.write("id,created_at,total,status\n");
            for (var it = rows.iterator(); it.hasNext(); ) {
                var o = it.next();
                writer.write(o.id() + "," + o.createdAt() + "," + o.total().toPlainString() + "," + o.status() + "\n");
            }
        }
    };
    return ResponseEntity.ok()
            .header(HttpHeaders.CONTENT_DISPOSITION, "attachment; filename=orders-2026.csv")
            .body(body);
}
```

### Phiên bản Spring Boot & ASP.NET Core

**Spring Data 3.1+: `Window` + `WindowIterator`** cho keyset pagination có sẵn:

```java
public interface OrderRepository extends JpaRepository<Order, Long> {
    Window<Order> findFirst1000ByCreatedAtBetweenOrderByIdAsc(Instant from, Instant to, ScrollPosition position);
}

var orders = WindowIterator.of(pos -> repo.findFirst1000ByCreatedAtBetweenOrderByIdAsc(from, to, pos))
        .startingAt(ScrollPosition.keyset());

while (orders.hasNext()) {
    var order = orders.next();       // tự lấy "cửa sổ" kế tiếp khi hết
}
```

Hoặc trả `Stream<T>` trực tiếp từ repository (`Stream<Order> streamAllBy()`), dùng trong `@Transactional(readOnly = true)` và **phải đóng stream** (try-with-resources).

**ASP.NET Core: trả `IAsyncEnumerable<T>` từ endpoint.** System.Text.Json serialize **dần dần** ra response (JSON array), không cần dựng cả danh sách:

```csharp
app.MapGet("/admin/orders/stream", (OrderExportSource source, CancellationToken ct) =>
    source.ReadAsync(new(2026, 1, 1), new(2027, 1, 1), ct));   // trả về IAsyncEnumerable<OrderRow>
```

> ☕ **So với Java:** `yield return` và `IAsyncEnumerable<T>` + `await foreach` là tính năng ngôn ngữ của C#: compiler sinh state machine, kể cả cho iterator bất đồng bộ. Java không có `yield` cho iterator, nên phải tự viết class `Iterator` giữ trạng thái (như `PagedIterator`), hoặc dùng `Stream.iterate`/`Stream.generate`, `Spliterator`. Với virtual thread (Java 21), code đồng bộ chặn I/O trong iterator không còn tốn thread hệ điều hành, nên Java ít cần "async iterator" hơn trước.

---

## 🔍 Gặp ở đâu trong JDK/Spring & .NET

| Nền tảng | Ví dụ |
|---|---|
| JDK | `Iterable`, `Iterator`, `ListIterator`, `Spliterator`, `Stream` |
| JDK | `Scanner`, `BufferedReader.lines()`, `Files.lines()` (duyệt file lười) |
| JDK | `ResultSet.next()`: iterator trên kết quả SQL |
| Spring | `Slice`, `Window` + `WindowIterator`, `JdbcTemplate.queryForStream`, repository trả `Stream<T>` |
| .NET | `IEnumerable<T>` / `IEnumerator<T>`, `yield return`, LINQ (toàn bộ dựa trên iterator lười) |
| .NET | `IAsyncEnumerable<T>`, `await foreach`, EF Core `AsAsyncEnumerable()` |
| .NET | `DbDataReader.Read()`, `File.ReadLines()`, `Directory.EnumerateFiles()` |
| .NET | Azure SDK `AsyncPageable<T>`, `ChannelReader<T>.ReadAllAsync()` |

Phân biệt `File.ReadLines` (lười, iterator) với `File.ReadAllLines` (đọc hết vào mảng), hay `Directory.EnumerateFiles` với `GetFiles`: cùng kết quả, khác hẳn về bộ nhớ.

---

## ⚖️ Khi nào dùng / Khi nào KHÔNG dùng

**Dùng (tự viết iterator) khi:**
- Dữ liệu **lớn hoặc không giới hạn**: export, đồng bộ, xử lý lô.
- Nguồn dữ liệu **phân trang** (DB, API) mà người dùng nên thấy như một chuỗi liền mạch.
- Muốn **dừng sớm** mà không lấy dư (tìm 5 phần tử đầu thỏa điều kiện).
- Cấu trúc đặc biệt (cây, đồ thị) cần cách duyệt riêng.

**KHÔNG dùng khi:**
- Dữ liệu nhỏ, đã nằm trong bộ nhớ: `List<T>` + `foreach` là đủ.
- Cần **truy cập ngẫu nhiên** (`items[i]`) hoặc biết tổng số trước: iterator chỉ đi một chiều.
- Có thể làm ngay trong DB: tổng hợp, đếm, cập nhật hàng loạt bằng `GROUP BY` / `ExecuteUpdateAsync` / `UPDATE ... WHERE` nhanh hơn nhiều so với kéo từng dòng về rồi xử lý.

---

## 🔄 So sánh với pattern dễ nhầm

- **Composite** ([bài 8](08-composite.md)): iterator thường dùng để duyệt cây Composite.
- **Visitor** ([bài 23](23-visitor.md)): iterator quyết định **thứ tự** đi qua các phần tử; visitor quyết định **làm gì** ở mỗi phần tử.
- **Observer** ([bài 19](19-observer.md)): iterator là mô hình **pull** (client hỏi "cho tôi phần tử kế"); `IObservable<T>` / Reactive Streams là mô hình **push** (nguồn đẩy phần tử tới khi có). Hai mô hình đối xứng nhau.
- **Factory Method** ([bài 2](02-factory-method.md)): `GetEnumerator()` / `iterator()` là factory method.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Vì sao sai | Cách đúng |
|---|---|---|
| Liệt kê một `IEnumerable` lười **nhiều lần** (`Count()` rồi `foreach`) | Truy vấn DB / gọi API chạy lại mỗi lần | Liệt kê một lần; cần dùng lại thì `ToList()` (nếu nhỏ) |
| Quên rằng LINQ / Stream là **thực thi trì hoãn** | Truy vấn chạy sau khi `DbContext` đã dispose, hoặc chạy ở nơi không ngờ | Hiểu điểm "vật chất hóa" (`ToList`, `ToListAsync`, `collect`) |
| Sửa collection khi đang duyệt | `InvalidOperationException` (C#), `ConcurrentModificationException` (Java) | Duyệt bản sao, gom thay đổi rồi áp sau, hoặc `Iterator.remove()` / `RemoveAll` |
| Quên đóng `Stream` từ repository / `Files.lines` | Rò kết nối DB / file handle | try-with-resources; `await using` / `using` với enumerator |
| Phân trang OFFSET cho dữ liệu lớn | Trang càng sau càng chậm; dữ liệu thêm/xóa giữa chừng làm trùng/sót | Keyset pagination (`WHERE id > last ORDER BY id`) |
| Keyset trên cột không duy nhất (`created_at`) | Bỏ sót/trùng các dòng cùng giá trị | Thêm cột phá hòa: `(created_at, id) > (@t, @id)` |
| Không truyền `CancellationToken` vào async iterator | Người dùng hủy tải xuống nhưng server vẫn đọc tiếp | `[EnumeratorCancellation]` + truyền tiếp vào mọi lời gọi |

---

## 💼 Câu hỏi phỏng vấn

**1. Iterator pattern giải quyết vấn đề gì? Ngôn ngữ hiện đại hỗ trợ nó thế nào?**
<details><summary>Đáp án</summary>

Cho phép duyệt tuần tự phần tử của một tập hợp mà không lộ cấu trúc bên trong (mảng, cây, nhiều trang DB...). C# có `IEnumerable<T>`/`IEnumerator<T>`, `foreach`, `yield return` (compiler sinh state machine), `IAsyncEnumerable<T>` + `await foreach`. Java có `Iterable`/`Iterator`, for-each, `Spliterator`, `Stream`.
</details>

**2. `yield return` hoạt động thế nào?**
<details><summary>Đáp án</summary>

Compiler biến method thành một class state machine implement `IEnumerable<T>`/`IEnumerator<T>`. Mỗi lần `MoveNext()`, code chạy tiếp từ chỗ dừng trước tới `yield return` kế tiếp rồi tạm dừng. Code không chạy cho tới khi bắt đầu duyệt (lười), và chạy lại từ đầu nếu duyệt lần nữa.
</details>

**3. Vì sao keyset pagination tốt hơn OFFSET cho dữ liệu lớn?**
<details><summary>Đáp án</summary>

OFFSET buộc DB đọc rồi bỏ qua mọi dòng trước vị trí cần lấy, nên chi phí tăng theo số trang; dữ liệu thêm/xóa giữa các lần lấy còn gây trùng hoặc sót. Keyset (`WHERE id > @lastId ORDER BY id LIMIT n`) dùng index để nhảy thẳng tới vị trí, chi phí đều cho mọi trang và ổn định khi dữ liệu thay đổi. Nhược điểm: không nhảy tới "trang 57" được.
</details>

**4. Liệt kê nhiều lần một `IEnumerable` có vấn đề gì?**
<details><summary>Đáp án</summary>

Nếu là iterator lười (LINQ to Entities, `yield`, gọi API), mỗi lần liệt kê chạy lại toàn bộ: truy vấn DB lại, gọi API lại, và kết quả có thể khác nhau giữa hai lần. Công cụ phân tích (CA1851, ReSharper) cảnh báo "possible multiple enumeration". Liệt kê một lần, hoặc vật chất hóa bằng `ToList()` khi dữ liệu nhỏ.
</details>

**5. Iterator (pull) khác Observable/Reactive Streams (push) thế nào?**
<details><summary>Đáp án</summary>

Iterator: người tiêu thụ chủ động hỏi phần tử kế tiếp, tự kiểm soát tốc độ. Observable: nguồn chủ động đẩy phần tử khi có, người tiêu thụ phản ứng; cần cơ chế backpressure nếu nguồn nhanh hơn. `IAsyncEnumerable<T>` là pull nhưng bất đồng bộ, nên vừa có backpressure tự nhiên vừa không chặn thread.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Viết iterator `yield return` sinh ngày làm việc (bỏ thứ Bảy, Chủ Nhật) từ ngày A tới ngày B. Làm bản Java bằng `Stream.iterate(seed, hasNext, next)`.
2. Chứng minh "liệt kê nhiều lần" bằng một iterator in ra mỗi khi bắt đầu chạy, rồi gọi `Count()` và `foreach` trên nó.

**Trung bình**
3. Cài endpoint export CSV đơn hàng bằng keyset pagination ở cả hai framework. Đo bộ nhớ khi export 1 triệu dòng (sinh dữ liệu bằng `generate_series`) so với bản `ToList()`.
4. Chuyển keyset sang khóa ghép `(created_at, id)` để export theo thứ tự thời gian mà không sót dòng.

**Nâng cao**
5. Viết `ListAllAsync` cho API vận chuyển có **giới hạn tốc độ** (tối đa 5 request/giây) và retry khi gặp 429, mà client duyệt vẫn chỉ thấy `await foreach`. Bên Java dùng `PagedIterator` + virtual thread.
6. Viết job đồng bộ dùng iterator theo lô, lưu `lastId` đã xử lý vào DB sau mỗi lô, để khi job bị dừng có thể **tiếp tục** từ chỗ cũ thay vì chạy lại từ đầu.

---

## 🔗 Tài liệu tham khảo

- Gamma, Helm, Johnson, Vlissides: *Design Patterns* (1994), chương Iterator
- [Refactoring.Guru: Iterator](https://refactoring.guru/design-patterns/iterator)
- [Microsoft Learn: Iterators (`yield`)](https://learn.microsoft.com/dotnet/csharp/iterators)
- [Microsoft Learn: Generate and consume async streams](https://learn.microsoft.com/dotnet/csharp/asynchronous-programming/generate-consume-asynchronous-stream)
- [Spring Data: Scrolling (Window, keyset)](https://docs.spring.io/spring-data/jpa/reference/repositories/query-methods-details.html#repositories.scrolling)
- Markus Winand: *Use The Index, Luke*, chương "Paging Through Results" (keyset / seek method)
- Liên quan trong repo: [Composite](08-composite.md) · [C# bài 10: LINQ](../07-csharp-core/10-linq.md) · [Java bài 10: Stream API](../01-java-core/10-stream-api.md) · [ASP.NET Core bài 7: Data Access nâng cao](../08-aspnet-core/07-data-access-advanced.md)
