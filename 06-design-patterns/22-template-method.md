# Bài 22: Template Method ⭐

> Chuyên đề: Design Pattern · [← Bài trước](21-strategy.md) · [Roadmap](ROADMAP.md) · [Bài sau →](23-visitor.md)

> **Bối cảnh:** Bookstore nhập sách từ ba nguồn: file **CSV** của nhà phát hành A, file **Excel** của nhà phát hành B, và **API JSON** của nhà phân phối C. Ba class importer được viết bởi ba người, mỗi class **lặp lại** cùng quy trình: đọc dữ liệu → kiểm tra hợp lệ → bỏ qua sách đã có → lưu theo lô → ghi báo cáo. Nhưng mỗi bản lặp lại có một chút khác: importer CSV quên kiểm tra ISBN trùng, importer Excel lưu từng dòng một (chậm 50 lần), importer JSON không ghi báo cáo lỗi. Template Method giữ **khung quy trình ở một chỗ**, chỉ để lớp con điền vào **những bước thật sự khác nhau**.

## 🎯 Mục tiêu

- Phát biểu được ý định của Template Method: khung thuật toán cố định ở lớp cha, các bước cụ thể ở lớp con.
- Phân biệt **bước trừu tượng** (bắt buộc override) và **hook** (tùy chọn override).
- Refactor ba importer thành một lớp cơ sở + ba lớp con.
- Nhận ra Template Method trong framework: `BackgroundService`, `OncePerRequestFilter`, `HttpServlet`, `AuthenticationHandler`, `JsonConverter`.
- Biết khi nào nên thay kế thừa bằng **composition** (Strategy, delegate) để tránh "fragile base class".

## 🧰 Chuẩn bị

- abstract class, `virtual`/`override`, `final`/`sealed`: [C# OOP](../07-csharp-core/03-oop.md), [Java OOP](../01-java-core/02-oop.md).
- Đã học [Strategy](21-strategy.md) (để so sánh) và [Factory Method](02-factory-method.md) (thường là một bước trong Template Method).
- File: [ASP.NET Core bài 12](../08-aspnet-core/12-files-email.md), [Spring bài 12](../02-spring-boot/12-file-handling.md).

---

## 📚 Lý thuyết

### Vấn đề & ý tưởng

GoF: *"Định nghĩa khung của một thuật toán trong một method, hoãn một số bước sang lớp con. Template Method cho phép lớp con định nghĩa lại một số bước của thuật toán mà không thay đổi cấu trúc của nó."*

```
 BookImporter.ImportAsync()            ← template method: KHÔNG override được
 ├── 1. ReadRowsAsync()                ← abstract: mỗi nguồn đọc khác nhau
 ├── 2. Validate(row)                  ← chung, lớp con có thể bổ sung qua hook
 │      └── ValidateExtra(row)         ← hook: mặc định không làm gì
 ├── 3. bỏ sách đã có (theo ISBN)      ← chung
 ├── 4. lưu theo lô 500 dòng           ← chung
 └── 5. OnCompletedAsync(report)       ← hook: mặc định không làm gì
```

Nguyên tắc **Hollywood**: *"Đừng gọi chúng tôi, chúng tôi sẽ gọi bạn."* Lớp con không điều khiển luồng; lớp cha gọi xuống các bước của lớp con đúng lúc.

### Cấu trúc

```mermaid
classDiagram
    class BookImporter {
        <<abstract>>
        +ImportAsync(source) ImportReport
        #ReadRowsAsync(source)* IAsyncEnumerable~BookRow~
        #ValidateExtra(row) IEnumerable~string~
        #OnCompletedAsync(report)
    }
    class CsvBookImporter {
        #ReadRowsAsync(source)
    }
    class ExcelBookImporter {
        #ReadRowsAsync(source)
        #ValidateExtra(row)
    }
    class SupplierApiImporter {
        #ReadRowsAsync(source)
        #OnCompletedAsync(report)
    }
    BookImporter <|-- CsvBookImporter
    BookImporter <|-- ExcelBookImporter
    BookImporter <|-- SupplierApiImporter
```

| Thành phần | Vai trò |
|---|---|
| Abstract Class | Chứa **template method** (khung, không cho override) và khai báo các bước |
| Bước trừu tượng (primitive operation) | `abstract`: lớp con **bắt buộc** cài |
| Hook | `virtual` có cài đặt mặc định (thường rỗng): lớp con **có thể** override |
| Concrete Class | Cài các bước riêng của mình |

### Ví dụ tối giản

**C#**

```csharp
public sealed record BookRow(int Line, string Isbn, string Title, decimal Price);
public sealed record ImportReport(int Imported, int Skipped, IReadOnlyList<string> Errors);

public abstract class BookImporter
{
    // Template method: không virtual → lớp con không đổi được khung
    public ImportReport Import(string source)
    {
        var errors = new List<string>();
        var valid = new List<BookRow>();

        foreach (var row in ReadRows(source))                       // bước 1: lớp con
        {
            var problems = ValidateCommon(row).Concat(ValidateExtra(row)).ToList();   // bước 2: chung + hook
            if (problems.Count == 0) valid.Add(row);
            else errors.AddRange(problems.Select(p => $"Dòng {row.Line}: {p}"));
        }

        var fresh = valid.DistinctBy(r => r.Isbn).ToList();         // bước 3: chung
        Save(fresh);                                                 // bước 4: chung

        var report = new ImportReport(fresh.Count, valid.Count - fresh.Count, errors);
        OnCompleted(report);                                         // bước 5: hook
        return report;
    }

    protected abstract IEnumerable<BookRow> ReadRows(string source);           // bắt buộc
    protected virtual IEnumerable<string> ValidateExtra(BookRow row) => [];    // hook
    protected virtual void OnCompleted(ImportReport report) { }                // hook

    private static IEnumerable<string> ValidateCommon(BookRow row)
    {
        if (row.Isbn.Length != 13 || !row.Isbn.All(char.IsDigit)) yield return $"ISBN '{row.Isbn}' không hợp lệ";
        if (string.IsNullOrWhiteSpace(row.Title)) yield return "Thiếu tên sách";
        if (row.Price <= 0) yield return "Giá phải > 0";
    }

    private static void Save(IReadOnlyList<BookRow> rows) => Console.WriteLine($"Lưu {rows.Count} sách");
}

public sealed class CsvBookImporter : BookImporter
{
    protected override IEnumerable<BookRow> ReadRows(string csv) =>
        csv.Split('\n', StringSplitOptions.RemoveEmptyEntries)
           .Skip(1)                                                  // bỏ dòng tiêu đề
           .Select((line, i) => line.Split(','))
           .Select((p, i) => new BookRow(i + 2, p[0].Trim(), p[1].Trim(),
                                         decimal.Parse(p[2], CultureInfo.InvariantCulture)));
}

public sealed class PublisherBImporter : BookImporter
{
    protected override IEnumerable<BookRow> ReadRows(string source) => [/* đọc Excel ... */];

    // Nhà phát hành B có quy định riêng: giá không vượt 2 triệu
    protected override IEnumerable<string> ValidateExtra(BookRow row)
    {
        if (row.Price > 2_000_000) yield return "Giá vượt mức trần của NPH B";
    }

    protected override void OnCompleted(ImportReport report) =>
        Console.WriteLine($"Gửi email báo cáo cho NPH B: {report.Errors.Count} lỗi");
}

// Dùng
var csv = """
    isbn,title,price
    9780132350884,Clean Code,250000
    123,Sách lỗi,100000
    9780134757599,Refactoring,320000
    9780132350884,Clean Code (trùng),250000
    """;
var report = new CsvBookImporter().Import(csv);
// Lưu 2 sách
// report: Imported = 2, Skipped = 1, Errors = ["Dòng 3: ISBN '123' không hợp lệ"]
```

**Java**

```java
public record BookRow(int line, String isbn, String title, BigDecimal price) {}
public record ImportReport(int imported, int skipped, List<String> errors) {}

public abstract class BookImporter {

    // final: lớp con không override được khung
    public final ImportReport importFrom(String source) {
        var errors = new ArrayList<String>();
        var valid = new ArrayList<BookRow>();

        for (var row : readRows(source)) {
            var problems = new ArrayList<>(validateCommon(row));
            problems.addAll(validateExtra(row));
            if (problems.isEmpty()) valid.add(row);
            else problems.forEach(p -> errors.add("Dòng " + row.line() + ": " + p));
        }

        var seen = new HashSet<String>();
        var fresh = valid.stream().filter(r -> seen.add(r.isbn())).toList();
        save(fresh);

        var report = new ImportReport(fresh.size(), valid.size() - fresh.size(), List.copyOf(errors));
        onCompleted(report);
        return report;
    }

    protected abstract List<BookRow> readRows(String source);           // bắt buộc
    protected List<String> validateExtra(BookRow row) { return List.of(); }   // hook
    protected void onCompleted(ImportReport report) {}                   // hook

    private static List<String> validateCommon(BookRow row) {
        var errs = new ArrayList<String>();
        if (!row.isbn().matches("\\d{13}")) errs.add("ISBN '" + row.isbn() + "' không hợp lệ");
        if (row.title() == null || row.title().isBlank()) errs.add("Thiếu tên sách");
        if (row.price().signum() <= 0) errs.add("Giá phải > 0");
        return errs;
    }

    private static void save(List<BookRow> rows) { System.out.println("Lưu " + rows.size() + " sách"); }
}

public final class CsvBookImporter extends BookImporter {
    @Override
    protected List<BookRow> readRows(String csv) {
        var lines = csv.lines().skip(1).toList();
        var rows = new ArrayList<BookRow>();
        for (int i = 0; i < lines.size(); i++) {
            var p = lines.get(i).split(",");
            rows.add(new BookRow(i + 2, p[0].strip(), p[1].strip(), new BigDecimal(p[2].strip())));
        }
        return rows;
    }
}
```

> 💡 Template method phải **không override được**: `final` (Java), không `virtual` (C#). Nếu lớp con đổi được khung, khung không còn là đảm bảo nữa: một importer có thể "quên" bước kiểm tra trùng như ở đầu bài.

### Các biến thể

**1. Template Method bằng composition (delegate/Strategy).** Thay vì kế thừa, lớp "khung" nhận các bước thay đổi qua constructor. Cùng kết quả, không có cây kế thừa:

**C#**

```csharp
public sealed class BookImportPipeline(
    Func<string, IEnumerable<BookRow>> readRows,
    Func<BookRow, IEnumerable<string>>? validateExtra = null,
    Action<ImportReport>? onCompleted = null)
{
    public ImportReport Import(string source) { /* cùng khung như trên, gọi readRows(...), validateExtra?.Invoke(...) */ }
}

var importerB = new BookImportPipeline(
    readRows: ExcelReader.Read,
    validateExtra: r => r.Price > 2_000_000 ? ["Giá vượt mức trần của NPH B"] : [],
    onCompleted: rep => mailer.SendReport("nph-b@example.com", rep));
```

**Java**

```java
public final class BookImportPipeline {
    private final Function<String, List<BookRow>> readRows;
    private final Function<BookRow, List<String>> validateExtra;

    public BookImportPipeline(Function<String, List<BookRow>> readRows, Function<BookRow, List<String>> validateExtra) {
        this.readRows = readRows;
        this.validateExtra = validateExtra;
    }
    // importFrom(...) giữ nguyên khung
}
```

Khi nào chọn cách nào được bàn ở mục "Khi nào dùng".

**2. Callback "template" của Spring.** `JdbcTemplate`, `RestTemplate`, `TransactionTemplate` mang tên "template" vì chúng giữ khung cố định (mở kết nối → chạy → đóng → dịch exception) và nhận **phần thay đổi qua callback** (`RowMapper`, `TransactionCallback`). Đây chính là biến thể composition ở trên, không dùng kế thừa.

```java
List<Book> books = jdbc.query("SELECT id, title FROM books", (rs, i) -> new Book(rs.getLong(1), rs.getString(2)));
//                                                            └─ phần thay đổi; khung (connection, statement, close) do JdbcTemplate lo
```

---

## 🛒 Áp dụng vào dự án

### Code "trước": mùi code

```csharp
public sealed class CsvImporter(BookstoreDb db)
{
    public async Task<int> ImportAsync(Stream file, CancellationToken ct)
    {
        using var reader = new StreamReader(file);
        await reader.ReadLineAsync(ct);
        var count = 0;
        while (await reader.ReadLineAsync(ct) is { } line)
        {
            var p = line.Split(',');
            if (p[0].Length != 13) continue;                       // kiểm tra kiểu A
            db.Books.Add(new Book(p[0], p[1], decimal.Parse(p[2])));
            count++;
        }                                                          // 🐛 không kiểm tra ISBN đã có trong DB
        await db.SaveChangesAsync(ct);
        return count;
    }
}

public sealed class ExcelImporter(BookstoreDb db)
{
    public async Task<int> ImportAsync(Stream file, CancellationToken ct)
    {
        foreach (var row in ReadExcel(file))
        {
            if (string.IsNullOrEmpty(row.Isbn)) continue;           // kiểm tra kiểu B, khác kiểu A
            if (await db.Books.AnyAsync(b => b.Isbn == row.Isbn, ct)) continue;   // 1 truy vấn mỗi dòng
            db.Books.Add(new Book(row.Isbn, row.Title, row.Price));
            await db.SaveChangesAsync(ct);                         // 🐛 lưu từng dòng: rất chậm
        }
        return 0;                                                  // 🐛 quên đếm
    }
}

public sealed class SupplierApiImporter(...) { /* bản sao thứ ba, khác thêm vài chỗ */ }
```

(Bên Java: ba class `@Service` với cùng kiểu trùng lặp.)

Mùi code:
- **Quy trình bị sao chép** ba lần, và ba bản sao **trôi dần** khỏi nhau (kiểm tra khác nhau, cách lưu khác nhau).
- Sửa một lỗi chung (lưu theo lô, kiểm tra trùng) phải sửa ba chỗ, và thường chỉ nhớ sửa một.
- Không có báo cáo lỗi thống nhất cho người dùng.

### Refactor bằng pattern

Lớp cơ sở giữ quy trình bất đồng bộ, lưu theo lô, kiểm tra trùng với DB bằng **một** truy vấn mỗi lô. Lớp con chỉ còn phần đọc dữ liệu và quy định riêng.

**C#**

```csharp
public abstract class BookImporter(BookstoreDb db, ILogger logger)
{
    private const int BatchSize = 500;

    public async Task<ImportReport> ImportAsync(Stream source, CancellationToken ct)
    {
        var errors = new List<string>();
        int imported = 0, skipped = 0;
        var batch = new List<BookRow>(BatchSize);

        await foreach (var row in ReadRowsAsync(source, ct))
        {
            var problems = ValidateCommon(row).Concat(ValidateExtra(row)).ToList();
            if (problems.Count > 0) { errors.AddRange(problems.Select(p => $"Dòng {row.Line}: {p}")); continue; }

            batch.Add(row);
            if (batch.Count == BatchSize) (imported, skipped) = Add(await SaveBatchAsync(batch, ct), (imported, skipped));
        }
        if (batch.Count > 0) (imported, skipped) = Add(await SaveBatchAsync(batch, ct), (imported, skipped));

        var report = new ImportReport(imported, skipped, errors);
        logger.LogInformation("{Importer}: nhập {Imported}, bỏ qua {Skipped}, lỗi {Errors}",
            GetType().Name, imported, skipped, errors.Count);
        await OnCompletedAsync(report, ct);
        return report;
    }

    // ---- các bước cho lớp con ----
    protected abstract IAsyncEnumerable<BookRow> ReadRowsAsync(Stream source, CancellationToken ct);
    protected virtual IEnumerable<string> ValidateExtra(BookRow row) => [];
    protected virtual Task OnCompletedAsync(ImportReport report, CancellationToken ct) => Task.CompletedTask;

    // ---- phần chung, private ----
    private async Task<(int Imported, int Skipped)> SaveBatchAsync(List<BookRow> batch, CancellationToken ct)
    {
        var isbns = batch.Select(r => r.Isbn).Distinct().ToList();
        var existing = await db.Books.Where(b => isbns.Contains(b.Isbn)).Select(b => b.Isbn).ToHashSetAsync(ct);  // 1 truy vấn/lô
        var fresh = batch.Where(r => !existing.Contains(r.Isbn)).DistinctBy(r => r.Isbn).ToList();

        db.Books.AddRange(fresh.Select(r => new Book(r.Isbn, r.Title, r.Price)));
        await db.SaveChangesAsync(ct);
        db.ChangeTracker.Clear();                                    // tránh change tracker phình to qua nhiều lô

        var result = (fresh.Count, batch.Count - fresh.Count);
        batch.Clear();
        return result;
    }

    private static (int, int) Add((int, int) a, (int, int) b) => (a.Item1 + b.Item1, a.Item2 + b.Item2);

    private static IEnumerable<string> ValidateCommon(BookRow row) { /* như ví dụ tối giản */ yield break; }
}

public sealed class CsvBookImporter(BookstoreDb db, ILogger<CsvBookImporter> log) : BookImporter(db, log)
{
    protected override async IAsyncEnumerable<BookRow> ReadRowsAsync(Stream source, [EnumeratorCancellation] CancellationToken ct)
    {
        using var reader = new StreamReader(source);
        await reader.ReadLineAsync(ct);                              // tiêu đề
        var line = 1;
        while (await reader.ReadLineAsync(ct) is { } text)
        {
            line++;
            var p = text.Split(',');
            if (p.Length < 3 || !decimal.TryParse(p[2], NumberStyles.Number, CultureInfo.InvariantCulture, out var price))
            { yield return new BookRow(line, p.ElementAtOrDefault(0) ?? "", "", 0); continue; }   // để validate báo lỗi
            yield return new BookRow(line, p[0].Trim(), p[1].Trim(), price);
        }
    }
}

public sealed class PublisherBImporter(BookstoreDb db, ILogger<PublisherBImporter> log, IEmailSender mail)
    : BookImporter(db, log)
{
    protected override IAsyncEnumerable<BookRow> ReadRowsAsync(Stream source, CancellationToken ct) =>
        ExcelRows.ReadAsync(source, ct);                             // dùng ClosedXML

    protected override IEnumerable<string> ValidateExtra(BookRow row)
    {
        if (row.Price > 2_000_000) yield return "Giá vượt mức trần của NPH B";
    }

    protected override Task OnCompletedAsync(ImportReport report, CancellationToken ct) =>
        mail.SendAsync("nph-b@example.com", "Kết quả nhập sách", $"{report.Imported} sách, {report.Errors.Count} lỗi", ct);
}
```

**Java**

```java
public abstract class BookImporter {
    private static final int BATCH = 500;
    private final BookRepository books;

    protected BookImporter(BookRepository books) { this.books = books; }

    @Transactional
    public final ImportReport importFrom(InputStream source) {
        var errors = new ArrayList<String>();
        int imported = 0, skipped = 0;
        var batch = new ArrayList<BookRow>(BATCH);

        try (Stream<BookRow> rows = readRows(source)) {
            for (var it = rows.iterator(); it.hasNext(); ) {
                var row = it.next();
                var problems = new ArrayList<>(validateCommon(row));
                problems.addAll(validateExtra(row));
                if (!problems.isEmpty()) { problems.forEach(p -> errors.add("Dòng " + row.line() + ": " + p)); continue; }
                batch.add(row);
                if (batch.size() == BATCH) { var r = saveBatch(batch); imported += r[0]; skipped += r[1]; }
            }
        }
        if (!batch.isEmpty()) { var r = saveBatch(batch); imported += r[0]; skipped += r[1]; }

        var report = new ImportReport(imported, skipped, List.copyOf(errors));
        onCompleted(report);
        return report;
    }

    protected abstract Stream<BookRow> readRows(InputStream source);
    protected List<String> validateExtra(BookRow row) { return List.of(); }
    protected void onCompleted(ImportReport report) {}

    private int[] saveBatch(List<BookRow> batch) {
        var isbns = batch.stream().map(BookRow::isbn).collect(Collectors.toSet());
        var existing = books.findExistingIsbns(isbns);           // @Query("select b.isbn from Book b where b.isbn in :isbns")
        var seen = new HashSet<String>(existing);
        var fresh = batch.stream().filter(r -> seen.add(r.isbn())).map(r -> new Book(r.isbn(), r.title(), r.price())).toList();
        books.saveAll(fresh);
        var result = new int[]{fresh.size(), batch.size() - fresh.size()};
        batch.clear();
        return result;
    }

    private static List<String> validateCommon(BookRow row) { /* như ví dụ tối giản */ return List.of(); }
}

@Component
public class CsvBookImporter extends BookImporter {
    public CsvBookImporter(BookRepository books) { super(books); }

    @Override
    protected Stream<BookRow> readRows(InputStream source) {
        var reader = new BufferedReader(new InputStreamReader(source, StandardCharsets.UTF_8));
        var counter = new AtomicInteger(1);
        return reader.lines().skip(1).map(text -> {
            int line = counter.incrementAndGet();
            var p = text.split(",");
            return new BookRow(line, p[0].strip(), p[1].strip(), new BigDecimal(p[2].strip()));
        }).onClose(() -> { try { reader.close(); } catch (IOException e) { throw new UncheckedIOException(e); } });
    }
}
```

> ⚠️ Bên Spring, `@Transactional` trên method `final` của lớp cha **không có tác dụng** khi bean được proxy bằng CGLIB (CGLIB không override được method `final`, xem [Proxy](12-proxy.md)). Có hai cách: bỏ `final` (chấp nhận khung có thể bị override, ghi chú rõ), hoặc để transaction ở tầng gọi (service điều phối gọi `importer.importFrom(...)` bên trong `TransactionTemplate`). Ví dụ trên cần chọn một trong hai; cách thứ hai giữ được `final`.

### Phiên bản Spring Boot & ASP.NET Core

**Chọn importer theo nguồn:** mỗi importer là một bean/service, chọn theo khóa như ở [Strategy](21-strategy.md):

```csharp
builder.Services.AddKeyedScoped<BookImporter, CsvBookImporter>("csv");
builder.Services.AddKeyedScoped<BookImporter, PublisherBImporter>("publisher-b");

app.MapPost("/admin/books/import/{source}", async (string source, IFormFile file, IServiceProvider sp, CancellationToken ct) =>
{
    var importer = sp.GetKeyedService<BookImporter>(source);
    if (importer is null) return Results.BadRequest($"Nguồn {source} không hỗ trợ");
    await using var stream = file.OpenReadStream();
    return Results.Ok(await importer.ImportAsync(stream, ct));
}).DisableAntiforgery().RequireAuthorization("Admin");
```

**Template Method có sẵn mà bạn đang dùng:** khi viết `BackgroundService`, bạn chỉ override **một bước** (`ExecuteAsync`); khung `StartAsync` / `StopAsync` / hủy đúng cách nằm ở lớp cha:

```csharp
public sealed class PriceSyncWorker(IServiceScopeFactory scopes) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)   // bước duy nhất phải viết
    {
        using var timer = new PeriodicTimer(TimeSpan.FromMinutes(15));
        while (await timer.WaitForNextTickAsync(stoppingToken)) { /* đồng bộ giá */ }
    }
}
```

Bên Spring, `OncePerRequestFilter` là ví dụ tương tự: lớp cha lo việc "chỉ chạy một lần mỗi request", bạn override `doFilterInternal` (bước bắt buộc) và tùy chọn `shouldNotFilter` (hook).

```java
@Component
public class RequestIdFilter extends OncePerRequestFilter {
    @Override
    protected boolean shouldNotFilter(HttpServletRequest req) { return req.getRequestURI().startsWith("/actuator"); }  // hook

    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res, FilterChain chain)
            throws ServletException, IOException {                                                             // bước bắt buộc
        MDC.put("requestId", Optional.ofNullable(req.getHeader("X-Request-Id")).orElse(UUID.randomUUID().toString()));
        try { chain.doFilter(req, res); } finally { MDC.remove("requestId"); }
    }
}
```

> ☕ **So với Java:** C# mặc định method **không** `virtual`, nên template method tự nhiên "đóng"; chỉ những bước được đánh dấu `abstract`/`virtual` mới mở cho lớp con. Java ngược lại: mọi method public/protected mặc định override được, nên phải nhớ đánh dấu template method là `final`. Lưu ý xung đột với CGLIB proxy của Spring như cảnh báo ở trên.

---

## 🔍 Gặp ở đâu trong JDK/Spring & .NET

| Nền tảng | Template method (khung) | Bước bạn override |
|---|---|---|
| Jakarta Servlet | `HttpServlet.service()` | `doGet`, `doPost`... |
| JDK | `AbstractList` (`iterator()`, `indexOf`, `contains` dựa trên `get`/`size`) | `get(int)`, `size()` |
| JDK | `InputStream.read(byte[], int, int)` | `read()` |
| Spring | `OncePerRequestFilter.doFilter` | `doFilterInternal`, hook `shouldNotFilter` |
| Spring | `AbstractRoutingDataSource` | `determineCurrentLookupKey()` |
| Spring | `JdbcTemplate`, `TransactionTemplate`, `RestTemplate` | Callback (biến thể composition) |
| .NET | `BackgroundService` (`StartAsync`/`StopAsync`) | `ExecuteAsync` |
| .NET | `AuthenticationHandler<TOptions>.AuthenticateAsync` | `HandleAuthenticateAsync`, hook `HandleChallengeAsync` |
| .NET | `Stream.ReadAsync`/`CopyTo` (dựa trên `Read`), `DelegatingHandler` | `Read`, `Write`, `SendAsync` |
| .NET | `JsonConverter<T>`, `ValidationAttribute`, `ActionFilterAttribute` | `Read`/`Write`, `IsValid`, `OnActionExecuting` (hook) |

`AbstractList` cho thấy lợi ích lớn nhất của Template Method trong thư viện: cài **hai** method (`get`, `size`) là có cả một `List` đầy đủ (`iterator`, `contains`, `indexOf`, `subList`...).

---

## ⚖️ Khi nào dùng / Khi nào KHÔNG dùng

**Dùng khi:**
- Nhiều class có **cùng quy trình**, chỉ khác vài bước, và quy trình đó **phải được tuân thủ** (validate, lưu theo lô, log, báo cáo).
- Bạn thấy code **sao chép rồi sửa nhẹ** giữa các class, và các bản sao bắt đầu lệch nhau.
- Viết framework/lớp cơ sở cho người khác mở rộng (như `BackgroundService`): khung đúng được đảm bảo, người dùng chỉ điền phần của họ.

**Kế thừa hay composition?**

| Chọn **kế thừa** (Template Method cổ điển) khi | Chọn **composition** (delegate/Strategy) khi |
|---|---|
| Các bước thay đổi **liên quan chặt** với nhau (đọc Excel và quy định của NPH B đi cùng nhau) | Các bước thay đổi **độc lập** (cách đọc × cách validate × cách báo cáo ghép tự do) |
| Lớp con cần dùng chung dependency, trạng thái của lớp cha | Muốn đổi bước lúc chạy, hoặc ghép từ cấu hình |
| Số biến thể ít, ổn định | Số tổ hợp lớn (sẽ bùng nổ lớp con) |

**KHÔNG dùng khi:**
- Chỉ có **một** biến thể: viết một class.
- Lớp con phải override **hầu hết** các bước: khung không còn giá trị.
- Cây kế thừa đã sâu (lớp cha của lớp cha...): mỗi tầng thêm hook là thêm một chỗ "lớp con có thể phá" (fragile base class). Chuyển sang composition.

---

## 🔄 So sánh với pattern dễ nhầm

| | Template Method | Strategy ([bài 21](21-strategy.md)) |
|---|---|---|
| Cơ chế | Kế thừa | Composition |
| Thay đổi | Một vài **bước** | Cả **thuật toán** |
| Đổi lúc chạy | Không (chọn lớp con lúc tạo) | Có |
| Ai điều khiển luồng | Lớp cha (Hollywood principle) | Context gọi strategy |

- **Factory Method** ([bài 2](02-factory-method.md)): thường là **một bước** trong Template Method (lớp cha gọi `CreateSender()` do lớp con cung cấp).
- **Builder** ([bài 4](04-builder.md)) với Director: Director cố định trình tự các bước dựng, builder cụ thể cài từng bước, rất giống Template Method nhưng bằng composition.
- **Hook** trong Template Method và **event** ([Observer](19-observer.md)): hook là một điểm mở rộng được gọi đồng bộ cho **một** lớp con; event có thể có nhiều subscriber.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Vì sao sai | Cách đúng |
|---|---|---|
| Template method `virtual` / không `final` | Lớp con đổi khung, bỏ qua bước bắt buộc | C#: không `virtual`; Java: `final` (chú ý CGLIB proxy) |
| Quá nhiều bước `abstract` | Lớp con mới phải cài cả chục method, kể cả thứ không cần | Ít bước bắt buộc, nhiều hook có mặc định hợp lý |
| Hook yêu cầu lớp con **nhớ gọi** `base.Method()` | Quên gọi là hỏng khung | Thiết kế để không cần gọi base: lớp cha tự làm phần chung rồi gọi hook |
| Lớp con truy cập/sửa trạng thái `protected` của lớp cha tùy ý | Ràng buộc chặt, khó đổi lớp cha | Giữ trạng thái `private`, chỉ mở những gì lớp con cần qua tham số |
| Gọi method `virtual` trong constructor của lớp cha | Lớp con chưa khởi tạo xong; field của lớp con là null/mặc định | Không gọi bước có thể override từ constructor |
| Cây kế thừa nhiều tầng | Fragile base class, khó theo dõi luồng | Một tầng; nhiều hơn thì chuyển sang composition |

---

## 💼 Câu hỏi phỏng vấn

**1. Template Method là gì? "Hook" khác bước trừu tượng thế nào?**
<details><summary>Đáp án</summary>

Lớp cha định nghĩa khung thuật toán trong một method (template method, không cho override), các bước cụ thể để lớp con cài. Bước trừu tượng (`abstract`) bắt buộc lớp con cài. Hook là method `virtual` có cài đặt mặc định (thường rỗng), lớp con có thể override nếu cần mở rộng.
</details>

**2. "Hollywood principle" là gì?**
<details><summary>Đáp án</summary>

"Đừng gọi chúng tôi, chúng tôi sẽ gọi bạn": thành phần cấp thấp (lớp con, plugin) không điều khiển luồng, mà được thành phần cấp cao (lớp cha, framework) gọi đúng lúc. Template Method, callback, và IoC container đều theo nguyên tắc này.
</details>

**3. Template Method khác Strategy thế nào? Khi nào chọn cái nào?**
<details><summary>Đáp án</summary>

Template Method dùng kế thừa, thay một vài bước trong khung cố định, lựa chọn cố định theo lớp con. Strategy dùng composition, thay cả thuật toán, đổi được lúc chạy. Chọn Template Method khi các bước thay đổi gắn chặt với nhau và số biến thể ít; chọn composition khi các bước thay đổi độc lập, cần ghép/đổi lúc chạy, hoặc tránh cây kế thừa.
</details>

**4. Vì sao template method nên `final` (Java) / không `virtual` (C#)? Có xung đột gì với Spring?**
<details><summary>Đáp án</summary>

Để lớp con không thay đổi được khung, bảo đảm các bước bắt buộc luôn chạy. Xung đột: Spring dùng CGLIB tạo lớp con để proxy; method `final` không override được nên annotation như `@Transactional` trên nó không có tác dụng. Giải pháp: đặt transaction ở tầng gọi, hoặc bỏ `final` có chủ đích.
</details>

**5. Kể vài Template Method trong framework.**
<details><summary>Đáp án</summary>

`HttpServlet.service` gọi `doGet`/`doPost`; `AbstractList` (cài `get` + `size`); `OncePerRequestFilter.doFilterInternal`; `AbstractRoutingDataSource.determineCurrentLookupKey`; `BackgroundService.ExecuteAsync`; `AuthenticationHandler.HandleAuthenticateAsync`; `Stream` (cài `Read`/`Write`); `JsonConverter<T>`. Các `JdbcTemplate`/`TransactionTemplate` là biến thể callback.
</details>

**6. Vì sao không nên gọi method `virtual` trong constructor của lớp cha?**
<details><summary>Đáp án</summary>

Constructor lớp cha chạy trước constructor lớp con, nên khi lớp cha gọi method bị override, method của lớp con chạy trên object mà field của lớp con chưa được khởi tạo (null/giá trị mặc định), gây lỗi khó hiểu. Template method nên được gọi sau khi object tạo xong.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Chạy ví dụ tối giản (C# và Java), thêm `JsonBookImporter` đọc mảng JSON. Đếm số dòng code cần viết cho importer mới.
2. Thêm hook `OnRowSkipped(BookRow row, string reason)` mặc định không làm gì, và dùng nó trong một importer để ghi log chi tiết.

**Trung bình**
3. Refactor ba importer "trước" thành `BookImporter` + ba lớp con ở cả hai framework, lưu theo lô với một truy vấn kiểm tra trùng mỗi lô. Bật log SQL, so sánh số truy vấn trước/sau với file 5.000 dòng.
4. Viết lại cùng bài toán bằng composition (`BookImportPipeline` nhận delegate/function). So sánh: dễ test hơn ở đâu, khó đọc hơn ở đâu?

**Nâng cao**
5. Viết `ExportTemplate` cho xuất báo cáo: khung "truy vấn theo lô → định dạng từng dòng → ghi ra stream → ghi chân trang tổng", với lớp con cho CSV và Excel. So sánh với cách làm ở [Bridge](07-bridge.md): khi nào chọn cái nào?
6. Viết một `AuthenticationHandler<ApiKeyOptions>` (ASP.NET Core) và một `OncePerRequestFilter` (Spring) xác thực bằng header `X-Api-Key`. Chỉ ra đâu là template method của framework, đâu là bước bạn cài, đâu là hook.

---

## 🔗 Tài liệu tham khảo

- Gamma, Helm, Johnson, Vlissides: *Design Patterns* (1994), chương Template Method
- [Refactoring.Guru: Template Method](https://refactoring.guru/design-patterns/template-method)
- [Microsoft Learn: Background tasks with hosted services (`BackgroundService`)](https://learn.microsoft.com/aspnet/core/fundamentals/host/hosted-services)
- [Spring Framework: `OncePerRequestFilter` API](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/web/filter/OncePerRequestFilter.html)
- [Spring Framework: JdbcTemplate](https://docs.spring.io/spring-framework/reference/data-access/jdbc/core.html)
- Joshua Bloch: *Effective Java* (3rd ed.), Item 19 "Design and document for inheritance or else prohibit it"
- Liên quan trong repo: [Strategy](21-strategy.md) · [Factory Method](02-factory-method.md) · [Proxy](12-proxy.md) · [ASP.NET Core bài 12: File](../08-aspnet-core/12-files-email.md) · [Spring bài 12: File](../02-spring-boot/12-file-handling.md)
