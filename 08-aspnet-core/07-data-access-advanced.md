# Bài 7: Data Access nâng cao

> Giai đoạn C#-2: ASP.NET Core Backend · [← Bài trước](06-ef-core.md) · [Roadmap](ROADMAP.md) · [Bài sau →](08-auth.md)

## 🎯 Mục tiêu

- Biết khi nào **ra khỏi LINQ**: raw SQL trong EF Core (`FromSql`, `SqlQuery`, `ExecuteSql`) và **Dapper**.
- Viết raw SQL **không bị SQL injection** (interpolated string → parameter).
- Dùng **compiled query** đúng chỗ, hiểu EF đã cache query plan sẵn.
- Cập nhật/xóa hàng loạt bằng **`ExecuteUpdate`/`ExecuteDelete`** và hiểu chúng bỏ qua những gì.
- Thay phân trang `OFFSET` bằng **keyset pagination** cho `/api/books`.
- Có quan điểm rõ về **Repository pattern** trên EF Core.

## 🧰 Chuẩn bị

**Trạng thái BookstoreApi trước bài này** (sau bài 6): `BookstoreDbContext` + PostgreSQL (snake_case), migration `InitialCreate`; `BookService` dùng EF Core; `OrderService.PlaceOrderAsync` đặt hàng trong một `SaveChanges`, chống bán vượt kho bằng `xmin`; `GET /api/books?page=&size=` phân trang **OFFSET** (`GetAllAsync(page, pageSize)` từ bài 3, dịch sang `Skip`/`Take`) — trang càng sâu càng chậm khi có 1 triệu cuốn.

```bash
dotnet add package Dapper
```

Nên ôn: [Bài 6 — EF Core](06-ef-core.md), [chuyên đề Index — composite index](../05-database-index/04-composite-index.md).

## 📚 Lý thuyết

### 1. Chọn công cụ truy cập dữ liệu

```
Mức trừu tượng cao ─────────────────────────────────────────► Kiểm soát cao
 EF Core LINQ        EF raw SQL               Dapper              ADO.NET (NpgsqlCommand)
 (tracking, migration) (FromSql, SqlQuery)    (SQL tay → object)  (DataReader, COPY)
```

| Công cụ | Dùng khi | Không dùng khi |
|---------|----------|----------------|
| EF Core LINQ | CRUD, aggregate, phần lớn query | Báo cáo phức tạp (CTE, window function), SQL đặc thù DB |
| EF raw SQL | Cần SQL tay nhưng vẫn muốn entity/`Include`/cùng `DbContext` | Kết quả hoàn toàn không phải entity và query phức tạp |
| **Dapper** | Báo cáo, read model, query hot path cần SQL tối ưu | Ghi aggregate có quan hệ (mất change tracking, cascade) |
| ADO.NET / Npgsql | Bulk insert (`COPY`), streaming cực lớn | Code nghiệp vụ hằng ngày |

Thực tế phổ biến: **EF Core cho ghi + đọc đơn giản, Dapper cho báo cáo** — cùng chia sẻ một `NpgsqlDataSource` (một connection pool).

> ☕ **So với Spring:** Dapper ≈ `JdbcTemplate`/`JdbcClient` + `RowMapper` tự động; EF raw SQL ≈ native query của JPA. Kết hợp JPA + JdbcTemplate trong một app là pattern quen thuộc — ở .NET là EF Core + Dapper.

### 2. Raw SQL trong EF Core

```csharp
// 1) Trả entity — có thể nối tiếp LINQ (Include, Where, OrderBy)
var books = await db.Books
    .FromSql($"SELECT * FROM books WHERE isbn = {isbn}")      // {isbn} → tham số @p0
    .Include(b => b.Author)
    .ToListAsync(ct);

// 2) Trả kiểu bất kỳ (EF Core 8+), không cần là entity
var titles = await db.Database
    .SqlQuery<string>($"SELECT title AS \"Value\" FROM books WHERE stock = 0")
    .ToListAsync(ct);

// 3) Lệnh không trả dữ liệu
var affected = await db.Database.ExecuteSqlAsync(
    $"UPDATE books SET stock = 0 WHERE isbn = {isbn}", ct);
```

**SQL injection — điểm hay nhầm:**

| API | Tham số | An toàn? |
|-----|---------|----------|
| `FromSql($"... {x}")`, `ExecuteSqlAsync($"...")`, `SqlQuery<T>($"...")` | `FormattableString` → EF tạo `DbParameter` | ✅ |
| `FromSqlRaw("... {0}", x)` | Placeholder → parameter | ✅ |
| `FromSqlRaw($"... {x}")` | Chuỗi đã nối **trước** khi tới EF | ❌ **Injection** |
| `FromSqlRaw("... " + x)` | Nối chuỗi | ❌ |

> Tham số chỉ thay được **giá trị**, không thay được tên bảng/cột/`ORDER BY`. Sort động → dùng whitelist (`switch` từ tên cột client gửi sang biểu thức LINQ), không nối chuỗi.

`SqlQuery<T>` với kiểu scalar yêu cầu cột tên `Value`; với kiểu DTO thì tên cột khớp tên property (sau naming convention).

### 3. Dapper

Dapper là bộ **extension method trên `IDbConnection`**: bạn viết SQL, Dapper map cột → property/constructor parameter (không phân biệt hoa thường). Không tracking, không migration, rất nhanh.

```csharp
// Program.cs — một data source (connection pool) dùng chung cho EF Core và Dapper
builder.Services.AddSingleton(_ => NpgsqlDataSource.Create(connectionString));
builder.Services.AddDbContext<BookstoreDbContext>((sp, options) =>
    options.UseNpgsql(sp.GetRequiredService<NpgsqlDataSource>(),
                      npgsql => npgsql.EnableRetryOnFailure(3))
           .UseSnakeCaseNamingConvention());
```

> `NpgsqlDataSource` (Npgsql 7+) là cách hiện đại để quản lý pool + cấu hình (type mapping, logging). Package `Npgsql.DependencyInjection` có sẵn `builder.Services.AddNpgsqlDataSource(connectionString)` làm đúng việc trên.

```csharp
await using var conn = await dataSource.OpenConnectionAsync(ct);

// Query nhiều dòng
var rows = await conn.QueryAsync<BookRow>(new CommandDefinition(
    "SELECT id, title, price FROM books WHERE author_id = @AuthorId",
    new { AuthorId = authorId },
    cancellationToken: ct));                       // ⭐ CommandDefinition để truyền CancellationToken

// Một dòng / scalar / lệnh
var book  = await conn.QuerySingleOrDefaultAsync<BookRow>("SELECT ... WHERE id = @Id", new { Id = id });
var count = await conn.ExecuteScalarAsync<long>("SELECT count(*) FROM books");
var n     = await conn.ExecuteAsync("UPDATE books SET price = @Price WHERE id = @Id", new { Price = 10m, Id = 1 });

// Nhiều result set trong một round-trip
using var multi = await conn.QueryMultipleAsync(
    "SELECT count(*) FROM books; SELECT count(*) FROM orders WHERE status = 'Pending'");
var totalBooks    = await multi.ReadSingleAsync<long>();
var pendingOrders = await multi.ReadSingleAsync<long>();
```

**Dapper trong cùng transaction với EF Core** — dùng chung connection và transaction của `DbContext`:

```csharp
await using var tx = await db.Database.BeginTransactionAsync(ct);
var conn = db.Database.GetDbConnection();
await conn.ExecuteAsync("UPDATE books SET stock = stock - @Qty WHERE id = @Id",
    new { Qty = 1, Id = bookId }, transaction: tx.GetDbTransaction());   // Microsoft.EntityFrameworkCore.Storage
// ... db.SaveChangesAsync(ct) ...
await tx.CommitAsync(ct);
```

**Lưu ý với PostgreSQL:** alias không đặt trong ngoặc kép bị hạ thành chữ thường (`AS BookId` → `bookid`) — Dapper vẫn map được vì so khớp không phân biệt hoa thường. Với record positional, **kiểu** cột phải khớp kiểu tham số constructor: `SUM(int)` trả `bigint` → dùng `long`; `SUM(numeric)` → `decimal`.

### 4. Compiled query

EF Core đã **cache** bản dịch LINQ → SQL theo "hình dạng" expression tree, nên lần chạy thứ hai không dịch lại. Nhưng mỗi lần vẫn phải tính hash expression tree để tra cache. `EF.CompileAsyncQuery` bỏ luôn bước đó:

```csharp
private static readonly Func<BookstoreDbContext, int, CancellationToken, Task<BookResponse?>> GetByIdQuery =
    EF.CompileAsyncQuery((BookstoreDbContext db, int id, CancellationToken ct) =>
        db.Books.Where(b => b.Id == id)
          .Select(b => new BookResponse(b.Id, b.Title, b.Isbn, b.Price, b.Stock, b.Author.Name))
          .FirstOrDefault());

public Task<BookResponse?> FindAsync(int id, CancellationToken ct) => GetByIdQuery(db, id, ct);
```

Chỉ đáng dùng cho query **cực nóng** (hàng nghìn lần/giây) đã đo bằng benchmark — lợi ích thường vài micro-giây. Đừng nhầm với "query chậm vì SQL kém": compiled query không làm SQL nhanh hơn. Lưu ý: luôn dùng **tham số** (biến), đừng nhét hằng số khác nhau vào expression — mỗi hằng số mới là một entry cache mới.

### 5. Bulk update/delete: `ExecuteUpdate`/`ExecuteDelete` (EF Core 7+)

Cách cũ: load N entity → sửa → `SaveChanges` → N câu `UPDATE` (EF gom batch nhưng vẫn phải load hết). Cách mới: **một câu SQL**, không load gì:

```csharp
// Giảm giá 10% mọi sách của một tác giả
var factor = 0.9m;
var updated = await db.Books
    .Where(b => b.AuthorId == authorId)
    .ExecuteUpdateAsync(s => s
        .SetProperty(b => b.Price, b => Math.Round(b.Price * factor, 2)), ct);
// UPDATE books SET price = round(price * @factor, 2) WHERE author_id = @authorId

// Xóa đơn đã hủy quá 90 ngày
var deleted = await db.Orders
    .Where(o => o.Status == OrderStatus.Cancelled && o.CreatedAt < cutoff)
    .ExecuteDeleteAsync(ct);
```

> **EF Core 10:** `ExecuteUpdateAsync` nhận cả **lambda thường** (không chỉ expression), cho phép `if` bên trong để set cột có điều kiện:
> ```csharp
> await db.Books.Where(...).ExecuteUpdateAsync(s =>
> {
>     s.SetProperty(b => b.Price, newPrice);
>     if (newStock is not null) s.SetProperty(b => b.Stock, newStock.Value);
> }, ct);
> ```
> Trên EF Core 8/9 phải tự dựng expression tree hoặc viết hai nhánh.

**`ExecuteUpdate`/`ExecuteDelete` bỏ qua:**

| Thứ bị bỏ qua | Hậu quả | Cách xử lý |
|---------------|---------|------------|
| Change tracker | Entity đã load trong context **vẫn giữ giá trị cũ** | Chạy trước khi load, hoặc dùng context mới |
| Concurrency token | Không kiểm tra `xmin` | Đưa điều kiện vào `Where` (ví dụ `Stock >= qty`) |
| `SaveChanges` interceptor, audit tự động | Không ghi `UpdatedAt`/audit log | Set tường minh trong `SetProperty` |
| Cascade phía client | Chỉ cascade nếu DB có `ON DELETE CASCADE` | Cấu hình FK ở DB (bài 6 đã làm cho `order_items`) |
| Transaction chung với `SaveChanges` | Chạy ngay, transaction riêng | Bọc `BeginTransactionAsync` nếu cần cùng commit |

**Insert hàng loạt:** `AddRange` + `SaveChanges` đã gom nhiều lệnh vào một round-trip (chỉnh bằng `MaxBatchSize`). Hàng trăm nghìn dòng → dùng `COPY` của PostgreSQL qua `NpgsqlConnection.BeginBinaryImportAsync`. Các thư viện bulk bên thứ ba cho EF tồn tại nhưng nhiều cái có license thương mại — kiểm tra trước khi dùng.

> ☕ **So với Spring:** `ExecuteUpdate` ≈ `@Modifying @Query("update ...")` — và giống hệt bẫy `clearAutomatically`: persistence context/change tracker không biết dữ liệu đã đổi.

### 6. Keyset pagination

**OFFSET chậm dần:**

```
SELECT ... ORDER BY title, id LIMIT 20 OFFSET 200000;
   DB vẫn phải đọc & bỏ qua 200 000 dòng → trang càng sau càng chậm
   Dữ liệu chèn/xóa giữa hai lần gọi → trùng hoặc sót dòng
```

**Keyset (seek method):** nhớ khóa sắp xếp của dòng cuối trang trước, lấy các dòng "sau" nó:

```
Trang 1: ORDER BY title, id LIMIT 21                        → dòng cuối ("Dế Mèn", 42)
Trang 2: WHERE (title, id) > ('Dế Mèn', 42) ORDER BY title, id LIMIT 21
         → index (title, id) seek thẳng tới vị trí, chi phí như trang 1
```

| | OFFSET | Keyset |
|--|--------|--------|
| Hiệu năng trang sâu | O(offset + limit) | O(limit) với index phù hợp |
| Nhảy tới trang bất kỳ | ✅ | ❌ chỉ "trang sau" (hoặc "trang trước") |
| Ổn định khi dữ liệu đổi | ❌ trùng/sót | ✅ |
| Tổng số trang | `COUNT(*)` (đắt) | Thường bỏ |
| Hợp với | Admin table nhỏ | ✅ Feed, infinite scroll, API công khai, export |

Yêu cầu: khóa sắp xếp **duy nhất** (thêm `id` làm tie-breaker) và có **composite index** đúng thứ tự (`ix_books_title_id` đã tạo ở bài 6). Xem thêm [composite index](../05-database-index/04-composite-index.md).

Hai cách viết điều kiện trong EF Core + Npgsql:

```csharp
// 1) Biểu thức OR — chạy trên mọi provider
query.Where(b => b.Title.CompareTo(t) > 0 || (b.Title == t && b.Id > id));
// SQL: WHERE b.title > @t OR (b.title = @t AND b.id > @id)

// 2) Row value comparison — Npgsql, dễ đọc và planner dùng index tốt nhất
query.Where(b => EF.Functions.GreaterThan(ValueTuple.Create(b.Title, b.Id), ValueTuple.Create(t, id)));
// SQL: WHERE (b.title, b.id) > (@t, @id)
```

**Cursor** gửi cho client nên là chuỗi **opaque** (Base64Url của JSON — Base64 thường có `+`, `/`, `=` phải URL-encode) — client không tự ghép, server đổi được cấu trúc sau này.

### 7. Repository pattern: có hay không?

`DbContext` **đã là** Unit of Work, `DbSet<T>` **đã là** repository. Bọc thêm `IRepository<T>` generic thường chỉ thêm lớp mỏng và làm mất `Include`, projection, `AsNoTracking`.

| Cách | Ưu | Nhược |
|------|----|-------|
| Generic `IRepository<T>` (`GetById`, `GetAll`, `Add`) | Quen thuộc | ❌ Hoặc lộ `IQueryable` (leaky), hoặc thiếu linh hoạt → N+1, over-fetch |
| Repository **theo aggregate** (`IOrderRepository.GetWithItemsAsync`) | Đóng gói query phức tạp, dễ mock | Thêm code; có lý khi domain phức tạp (DDD) |
| ✅ Service dùng `DbContext` trực tiếp (BookstoreApi) | Ít lớp, tận dụng hết EF | Test service cần DB thật → Testcontainers (bài 13) |
| Query object (`SalesReportQuery`) | Mỗi query phức tạp một class | Nhiều class nhỏ |

BookstoreApi chọn: service dùng `DbContext` trực tiếp; query báo cáo tách thành **query object** riêng. Đổi DB sau này hiếm khi xảy ra — không phải lý do đủ mạnh để thêm repository.

## 🛠️ Áp dụng vào BookstoreApi

| File | Thay đổi |
|------|----------|
| `Program.cs` | Đăng ký `NpgsqlDataSource` dùng chung; `AddDbContext` dùng data source; `AddScoped<SalesReportQuery>()`; `MapReportEndpoints()` |
| `Features/Reports/SalesReportQuery.cs` | **Mới** — Dapper, báo cáo sách bán chạy |
| `Features/Reports/ReportEndpoints.cs` | **Mới** — `GET /api/reports/best-sellers` |
| `Features/Books/BookDtos.cs` | + `BookPage`, `BookCursor` |
| `Features/Books/IBookService.cs`, `BookService.cs` | `GetAllAsync` → `GetPageAsync(cursor, pageSize)` |
| `Features/Books/BookEndpoints.cs` | `GET /api/books?cursor=&pageSize=` |
| `Features/Orders/OrderService.cs` | + `CancelStalePendingOrdersAsync`, `DeleteOldCancelledOrdersAsync` (bài 11 sẽ chạy định kỳ) |

**Báo cáo sách bán chạy với Dapper:**

```csharp
// Features/Reports/SalesReportQuery.cs
using Dapper;
using Npgsql;

namespace BookstoreApi.Features.Reports;

public record BestSellerRow(int BookId, string Title, string AuthorName, long UnitsSold, decimal Revenue);

public class SalesReportQuery(NpgsqlDataSource dataSource)
{
    private const string Sql = """
        SELECT b.id   AS BookId,
               b.title AS Title,
               a.name  AS AuthorName,
               SUM(oi.quantity)                 AS UnitsSold,
               SUM(oi.quantity * oi.unit_price) AS Revenue
        FROM order_items oi
        JOIN orders  o ON o.id = oi.order_id
        JOIN books   b ON b.id = oi.book_id
        JOIN authors a ON a.id = b.author_id
        WHERE o.status <> 'Cancelled'
          AND o.created_at >= @From AND o.created_at < @To
        GROUP BY b.id, b.title, a.name
        ORDER BY Revenue DESC
        LIMIT @Top
        """;

    public async Task<IReadOnlyList<BestSellerRow>> GetBestSellersAsync(
        DateTimeOffset from, DateTimeOffset to, int top, CancellationToken ct)
    {
        await using var conn = await dataSource.OpenConnectionAsync(ct);
        var cmd = new CommandDefinition(Sql,
            new { From = from.ToUniversalTime(), To = to.ToUniversalTime(), Top = top },   // Npgsql: timestamptz cần UTC
            cancellationToken: ct);
        var rows = await conn.QueryAsync<BestSellerRow>(cmd);
        return rows.AsList();
    }
}
```

```csharp
// Features/Reports/ReportEndpoints.cs
namespace BookstoreApi.Features.Reports;

public static class ReportEndpoints
{
    public static IEndpointRouteBuilder MapReportEndpoints(this IEndpointRouteBuilder app)
    {
        var group = app.MapGroup("/api/reports").WithTags("Reports");   // bài 8: + RequireAuthorization("AdminOnly")

        group.MapGet("/best-sellers", async (DateTimeOffset from, DateTimeOffset to, int? top,
            SalesReportQuery query, CancellationToken ct) =>
            TypedResults.Ok(await query.GetBestSellersAsync(from, to, Math.Clamp(top ?? 10, 1, 100), ct)));

        return app;
    }
}
```

**Keyset pagination cho `/api/books`:**

```csharp
// Features/Books/BookDtos.cs (bổ sung)
using System.Text.Json;
using Microsoft.AspNetCore.WebUtilities;   // Base64Url: cursor an toàn trong query string

public record BookPage(IReadOnlyList<BookResponse> Items, string? NextCursor);

internal sealed record BookCursor(string Title, int Id)
{
    public string Encode() => WebEncoders.Base64UrlEncode(JsonSerializer.SerializeToUtf8Bytes(this));

    public static BookCursor? Decode(string? value)
    {
        if (string.IsNullOrEmpty(value)) return null;
        try { return JsonSerializer.Deserialize<BookCursor>(WebEncoders.Base64UrlDecode(value)); }
        catch (Exception e) when (e is FormatException or JsonException) { return null; }  // cursor rác → trang đầu
    }
}
```

```csharp
// Features/Books/BookService.cs — thay GetAllAsync
public async Task<BookPage> GetPageAsync(string? cursor, int pageSize, CancellationToken ct = default)
{
    pageSize = Math.Clamp(pageSize, 1, 100);
    var query = db.Books.AsNoTracking();

    if (BookCursor.Decode(cursor) is { } after)
    {
        query = query.Where(b => b.Title.CompareTo(after.Title) > 0
                              || (b.Title == after.Title && b.Id > after.Id));
    }

    var items = await query
        .OrderBy(b => b.Title).ThenBy(b => b.Id)
        .Take(pageSize + 1)                                  // lấy dư 1 để biết còn trang sau không
        .Select(b => new BookResponse(b.Id, b.Title, b.Isbn, b.Price, b.Stock, b.Author.Name))
        .ToListAsync(ct);

    string? next = null;
    if (items.Count > pageSize)
    {
        items.RemoveAt(pageSize);
        next = new BookCursor(items[^1].Title, items[^1].Id).Encode();
    }
    return new BookPage(items, next);
}
```

```csharp
// Features/Books/BookEndpoints.cs
group.MapGet("/", async (string? cursor, int? pageSize, IBookService service, CancellationToken ct) =>
    TypedResults.Ok(await service.GetPageAsync(cursor, pageSize ?? 20, ct)));
```

**Bảo trì đơn hàng bằng bulk update:**

```csharp
// Features/Orders/OrderService.cs (bổ sung)
public Task<int> CancelStalePendingOrdersAsync(TimeSpan olderThan, CancellationToken ct)
{
    var cutoff = clock.GetUtcNow() - olderThan;
    return db.Orders
        .Where(o => o.Status == OrderStatus.Pending && o.CreatedAt < cutoff)
        .ExecuteUpdateAsync(s => s.SetProperty(o => o.Status, OrderStatus.Cancelled), ct);
}

public Task<int> DeleteOldCancelledOrdersAsync(TimeSpan olderThan, CancellationToken ct)
{
    var cutoff = clock.GetUtcNow() - olderThan;
    return db.Orders
        .Where(o => o.Status == OrderStatus.Cancelled && o.CreatedAt < cutoff)
        .ExecuteDeleteAsync(ct);                 // order_items xóa nhờ ON DELETE CASCADE ở DB
}
```

> `CancelStalePendingOrdersAsync` hủy đơn nhưng **chưa hoàn tồn kho** — bài tập 4 yêu cầu làm đúng việc này trong một transaction.

```bash
curl "localhost:5000/api/books?pageSize=2"
# {"items":[...],"nextCursor":"eyJUaXRsZSI6..."}
curl "localhost:5000/api/books?pageSize=2&cursor=<nextCursor của trang trước>"
curl "localhost:5000/api/reports/best-sellers?from=2026-01-01T00:00:00Z&to=2027-01-01T00:00:00Z&top=5"
```

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Nguyên nhân | Khắc phục |
|-----|-------------|-----------|
| SQL injection với `FromSqlRaw($"...")` | Interpolate trước khi tới EF | `FromSql($"...")` hoặc `FromSqlRaw` + placeholder |
| Dapper không truyền `CancellationToken` | Dùng overload `(sql, param)` | `CommandDefinition(..., cancellationToken: ct)` |
| `InvalidCastException` khi Dapper map record | `SUM(int)` là `bigint`, `COUNT` là `bigint` | Kiểu C# khớp kiểu DB (`long`), hoặc `CAST` trong SQL |
| Entity cũ sau `ExecuteUpdate` | Change tracker không biết | `ExecuteUpdate` trước khi load, hoặc reload |
| Keyset trả trùng/sót | Khóa sắp xếp không duy nhất | Thêm `id` làm tie-breaker, index `(title, id)` |
| Keyset vẫn chậm | Thiếu index khớp thứ tự `ORDER BY` | Composite index đúng thứ tự, kiểm tra `EXPLAIN` |
| Hai connection pool riêng cho EF và Dapper | Tạo `NpgsqlConnection(connString)` rải rác | Một `NpgsqlDataSource` singleton |
| `pageSize` không giới hạn | Client gửi `pageSize=1000000` | `Math.Clamp` |

**Best practices:**

- ✅ Mặc định LINQ; xuống raw SQL/Dapper khi có lý do đo được (báo cáo, SQL đặc thù, hot path).
- ✅ SQL tay đặt trong **query object** có tên rõ, viết bằng raw string literal `"""`, luôn có test tích hợp với DB thật.
- ✅ Bulk thao tác bằng `ExecuteUpdate/Delete`; nhớ chúng không qua change tracker và audit.
- ✅ API danh sách công khai dùng keyset; trả `nextCursor` opaque.

## 💼 Câu hỏi phỏng vấn

**1. Khi nào bạn chọn Dapper thay vì EF Core?**
<details><summary>Đáp án</summary>

Khi cần SQL tay tối ưu hoặc đặc thù DB (CTE, window function, `LATERAL`), báo cáo/read model trả DTO phẳng, hoặc hot path mà overhead của EF đáng kể sau khi đo. EF Core vẫn tốt hơn cho ghi aggregate (change tracking, cascade, concurrency token) và migration. Hai cái dùng chung một connection pool (`NpgsqlDataSource`) và có thể chung transaction qua `GetDbConnection()`/`GetDbTransaction()`.
</details>

**2. `FromSql` và `FromSqlRaw` khác nhau thế nào về bảo mật?**
<details><summary>Đáp án</summary>

`FromSql` nhận `FormattableString`: mỗi giá trị nội suy được EF biến thành `DbParameter` → an toàn. `FromSqlRaw` nhận chuỗi thường: an toàn nếu dùng placeholder `{0}` + tham số, nhưng nếu truyền chuỗi đã nội suy/nối sẵn thì giá trị đi thẳng vào SQL → SQL injection. Tên bảng/cột không parameter hóa được, phải whitelist.
</details>

**3. `ExecuteUpdate` khác load entity + `SaveChanges` thế nào?**
<details><summary>Đáp án</summary>

`ExecuteUpdate` sinh một câu `UPDATE ... WHERE ...` chạy ngay trên DB, không load entity, không qua change tracker → nhanh với nhiều dòng. Đổi lại nó bỏ qua concurrency token, interceptor/audit của `SaveChanges`, không cập nhật entity đang track, và chạy ngoài transaction của `SaveChanges` sau đó trừ khi mở transaction tường minh.
</details>

**4. Vì sao phân trang OFFSET chậm ở trang sâu? Keyset giải quyết thế nào?**
<details><summary>Đáp án</summary>

`OFFSET n` buộc DB đọc rồi bỏ n dòng — chi phí tăng tuyến tính theo số trang, và kết quả lệch khi dữ liệu chèn/xóa giữa các lần gọi. Keyset nhớ giá trị khóa sắp xếp của dòng cuối (`title`, `id`) và lọc `WHERE (title, id) > (...)`; với composite index phù hợp, DB seek thẳng tới vị trí → mỗi trang chi phí như nhau. Nhược điểm: không nhảy tới trang N, khóa sắp xếp phải duy nhất.
</details>

**5. Compiled query có làm query nhanh hơn không?**
<details><summary>Đáp án</summary>

Chỉ giảm chi phí phía .NET: bỏ bước tính hash expression tree để tra query cache của EF. SQL gửi xuống DB y hệt. Lợi ích nhỏ (micro-giây), chỉ đáng với query rất nóng đã được benchmark. Query chậm do SQL/index thì phải sửa SQL/index.
</details>

**6. Có nên bọc EF Core bằng generic repository không?**
<details><summary>Đáp án</summary>

Thường là không: `DbContext` đã là Unit of Work và `DbSet` đã là repository. Generic repository hoặc trả `IQueryable` (abstraction rò rỉ) hoặc che mất `Include`/projection/`AsNoTracking` gây N+1, over-fetching. Repository theo aggregate có giá trị khi domain phức tạp hoặc muốn tách hẳn persistence; với API CRUD vừa phải, dùng `DbContext` trong service và query object cho query phức tạp.
</details>

## 🏋️ Bài tập

**Cơ bản**
1. Thêm `GET /api/books/search?q=` dùng `FromSql` với `ILIKE` (PostgreSQL). Thử truyền `q = "'; DROP TABLE books; --"` và kiểm tra log SQL thấy tham số.
2. Viết `GET /api/reports/summary` dùng `QueryMultipleAsync` trả tổng số sách, số đơn theo trạng thái, doanh thu tháng này.

**Trung bình**
3. Thêm `previousCursor` cho keyset pagination (đảo chiều sắp xếp rồi đảo lại kết quả). Viết lại điều kiện bằng `EF.Functions.GreaterThan(ValueTuple...)` và so sánh SQL.
4. Sửa `CancelStalePendingOrdersAsync` để hoàn tồn kho: trong một transaction, `ExecuteUpdate` cộng stock theo `order_items` (gợi ý: một câu `UPDATE books ... FROM (SELECT book_id, SUM(quantity) ...)` bằng `ExecuteSqlAsync`) rồi hủy đơn.

**Nâng cao**
5. Seed 1 triệu sách (dùng `BeginBinaryImportAsync`/`COPY`). Đo thời gian `OFFSET 900000` vs keyset ở cùng vị trí, chụp `EXPLAIN ANALYZE` của cả hai.
6. Viết benchmark (BenchmarkDotNet) so sánh `GetByIdAsync` bằng: LINQ thường, compiled query, Dapper. Giải thích kết quả.

## 🔗 Tài liệu tham khảo

- [SQL queries in EF Core](https://learn.microsoft.com/ef/core/querying/sql-queries)
- [ExecuteUpdate and ExecuteDelete](https://learn.microsoft.com/ef/core/saving/execute-insert-update-delete)
- [Advanced performance topics — compiled queries](https://learn.microsoft.com/ef/core/performance/advanced-performance-topics#compiled-queries)
- [Pagination (keyset)](https://learn.microsoft.com/ef/core/querying/pagination)
- [What's new in EF Core 10](https://learn.microsoft.com/ef/core/what-is-new/ef-core-10.0/whatsnew)
- [Npgsql — Basic usage & NpgsqlDataSource](https://www.npgsql.org/doc/basic-usage.html) · [Row value comparisons](https://www.npgsql.org/efcore/mapping/translations.html)
- [Dapper (GitHub)](https://github.com/DapperLib/Dapper)
- [Use the Index, Luke — Paging through results](https://use-the-index-luke.com/no-offset)
