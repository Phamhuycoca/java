# Bài 7: Bridge 🔵

> Chuyên đề: Design Pattern · [← Bài trước](06-adapter.md) · [Roadmap](ROADMAP.md) · [Bài sau →](08-composite.md)

> **Bối cảnh:** Trang admin của bookstore có báo cáo **doanh thu** và **tồn kho**, xuất ra **Excel** và **PDF**. Lập trình viên đầu tiên viết bốn class: `RevenueExcelReport`, `RevenuePdfReport`, `InventoryExcelReport`, `InventoryPdfReport`. Sau đó có thêm báo cáo "sách bán chạy" và định dạng CSV: số class nhảy lên 3 × 3 = 9, và mỗi lần sửa cách vẽ bảng PDF phải sửa ba chỗ. Vấn đề là hai chiều thay đổi độc lập (**loại báo cáo** và **định dạng xuất**) bị nhốt chung trong một cây kế thừa. Bridge tách chúng thành hai cây và nối bằng composition.

## 🎯 Mục tiêu

- Nhận ra dấu hiệu cần Bridge: **bùng nổ lớp con** do hai (hoặc nhiều) chiều biến đổi bị ghép bằng kế thừa.
- Phân biệt **Abstraction** và **Implementor** trong Bridge, và biết đây chỉ là "composition over inheritance" có tên gọi.
- Cài báo cáo × định dạng xuất bằng Bridge, đăng ký trong Spring Boot và ASP.NET Core.
- Nhận ra Bridge trong JDBC, SLF4J, `ILogger`.

## 🧰 Chuẩn bị

- Composition over inheritance: [C# OOP](../07-csharp-core/03-oop.md), [Java OOP](../01-java-core/02-oop.md).
- [SOLID](../07-csharp-core/03b-solid.md): SRP, OCP, DIP.
- Đã học [Adapter](06-adapter.md) (để so sánh).

---

## 📚 Lý thuyết

### Vấn đề & ý tưởng

GoF: *"Tách một abstraction khỏi implementation của nó để hai phần có thể thay đổi độc lập."*

"Abstraction" và "implementation" ở đây **không** có nghĩa là interface và class implement nó. Chúng là hai **tầng** trách nhiệm:

- **Abstraction:** phần nghiệp vụ cấp cao mà client dùng. Ở đây là *báo cáo gì*: doanh thu lấy dữ liệu nào, cột nào, tổng ra sao.
- **Implementor:** phần cấp thấp làm việc thật. Ở đây là *vẽ ra định dạng nào*: ghi ô Excel, vẽ bảng PDF, nối chuỗi CSV.

Thay vì kế thừa (`RevenuePdfReport : RevenueReport`), abstraction **giữ một tham chiếu** tới implementor:

```
Kế thừa (bùng nổ):                    Bridge (cộng thay vì nhân):

Report                                Report ─────────────► IReportRenderer
├── RevenueReport                     ├── RevenueReport      ├── ExcelRenderer
│   ├── RevenueExcelReport            ├── InventoryReport    ├── PdfRenderer
│   ├── RevenuePdfReport              └── BestSellerReport   └── CsvRenderer
│   └── RevenueCsvReport
├── InventoryReport                   3 báo cáo + 3 định dạng = 6 class
│   ├── ... (3 class)                 (thay vì 3 × 3 = 9, và tăng theo cấp số cộng)
└── BestSellerReport
    └── ... (3 class)
```

### Cấu trúc

```mermaid
classDiagram
    class Report {
        <<abstract>>
        #renderer: IReportRenderer
        +ExportAsync() byte[]
        #BuildAsync()* ReportData
    }
    class RevenueReport
    class InventoryReport
    class IReportRenderer {
        <<interface>>
        +Render(ReportData) byte[]
        +ContentType
        +Extension
    }
    class ExcelRenderer
    class PdfRenderer
    class CsvRenderer
    Report <|-- RevenueReport
    Report <|-- InventoryReport
    Report o--> IReportRenderer : bridge
    IReportRenderer <|.. ExcelRenderer
    IReportRenderer <|.. PdfRenderer
    IReportRenderer <|.. CsvRenderer
```

| Thành phần | Vai trò | Trong ví dụ |
|---|---|---|
| Abstraction | Interface cấp cao cho client, giữ tham chiếu tới Implementor | `Report` |
| Refined Abstraction | Biến thể của abstraction | `RevenueReport`, `InventoryReport` |
| Implementor | Interface cấp thấp, các thao tác "nguyên thủy" | `IReportRenderer` |
| Concrete Implementor | Cài đặt cụ thể | `ExcelRenderer`, `PdfRenderer`, `CsvRenderer` |

Mấu chốt là **mô hình dữ liệu trung gian** (`ReportData`: tiêu đề, cột, dòng, tổng). Báo cáo chỉ sinh ra `ReportData`; renderer chỉ biết vẽ `ReportData`. Hai bên không biết gì về nhau.

### Ví dụ tối giản

**C#**

```csharp
public sealed record ReportData(string Title, IReadOnlyList<string> Columns, IReadOnlyList<object[]> Rows);

// Implementor
public interface IReportRenderer
{
    string ContentType { get; }
    string Extension { get; }
    byte[] Render(ReportData data);
}

public sealed class CsvRenderer : IReportRenderer
{
    public string ContentType => "text/csv";
    public string Extension => "csv";

    public byte[] Render(ReportData data)
    {
        var sb = new StringBuilder();
        sb.AppendLine(string.Join(',', data.Columns));
        foreach (var row in data.Rows)
            sb.AppendLine(string.Join(',', row.Select(v => Escape(Convert.ToString(v, CultureInfo.InvariantCulture)))));
        return Encoding.UTF8.GetPreamble().Concat(Encoding.UTF8.GetBytes(sb.ToString())).ToArray(); // BOM để Excel đọc đúng tiếng Việt
    }

    private static string Escape(string? s) =>
        s is null ? "" : s.Contains(',') || s.Contains('"') ? $"\"{s.Replace("\"", "\"\"")}\"" : s;
}

public sealed class MarkdownRenderer : IReportRenderer   // ví dụ thứ hai cho gọn; thực tế là Excel/PDF
{
    public string ContentType => "text/markdown";
    public string Extension => "md";

    public byte[] Render(ReportData data)
    {
        var sb = new StringBuilder($"# {data.Title}\n\n| {string.Join(" | ", data.Columns)} |\n");
        sb.AppendLine($"|{string.Concat(Enumerable.Repeat("---|", data.Columns.Count))}");
        foreach (var row in data.Rows) sb.AppendLine($"| {string.Join(" | ", row)} |");
        return Encoding.UTF8.GetBytes(sb.ToString());
    }
}

// Abstraction
public abstract class Report(IReportRenderer renderer)
{
    protected abstract ReportData Build();

    public (byte[] Content, string ContentType, string FileName) Export()
    {
        var data = Build();
        return (renderer.Render(data), renderer.ContentType, $"{data.Title}.{renderer.Extension}");
    }
}

// Refined abstractions
public sealed class RevenueReport(IReportRenderer renderer, IReadOnlyList<(DateOnly Day, decimal Total)> sales)
    : Report(renderer)
{
    protected override ReportData Build() => new(
        "doanh-thu",
        ["Ngày", "Doanh thu"],
        [.. sales.Select(s => new object[] { s.Day.ToString("dd/MM/yyyy"), s.Total })]);
}

public sealed class InventoryReport(IReportRenderer renderer, IReadOnlyList<(string Title, int Stock)> books)
    : Report(renderer)
{
    protected override ReportData Build() => new(
        "ton-kho",
        ["Sách", "Tồn"],
        [.. books.Where(b => b.Stock < 10).Select(b => new object[] { b.Title, b.Stock })]);
}

// Ghép bất kỳ báo cáo nào với bất kỳ định dạng nào
var report = new InventoryReport(new CsvRenderer(), [("Clean Code", 3), ("Refactoring", 25)]);
var (bytes, type, name) = report.Export();   // ton-kho.csv, chỉ có dòng "Clean Code,3"
```

**Java**

```java
public record ReportData(String title, List<String> columns, List<List<Object>> rows) {}

// Implementor
public interface ReportRenderer {
    String contentType();
    String extension();
    byte[] render(ReportData data);
}

public final class CsvRenderer implements ReportRenderer {
    public String contentType() { return "text/csv"; }
    public String extension() { return "csv"; }

    public byte[] render(ReportData data) {
        var sb = new StringBuilder("﻿");   // BOM
        sb.append(String.join(",", data.columns())).append('\n');
        for (var row : data.rows())
            sb.append(row.stream().map(v -> escape(String.valueOf(v))).collect(Collectors.joining(","))).append('\n');
        return sb.toString().getBytes(StandardCharsets.UTF_8);
    }

    private static String escape(String s) {
        return s.contains(",") || s.contains("\"") ? "\"" + s.replace("\"", "\"\"") + "\"" : s;
    }
}

// Abstraction
public abstract class Report {
    protected final ReportRenderer renderer;
    protected Report(ReportRenderer renderer) { this.renderer = renderer; }

    protected abstract ReportData build();

    public record Exported(byte[] content, String contentType, String fileName) {}

    public Exported export() {
        var data = build();
        return new Exported(renderer.render(data), renderer.contentType(), data.title() + "." + renderer.extension());
    }
}

// Refined abstraction
public final class InventoryReport extends Report {
    public record Item(String title, int stock) {}
    private final List<Item> books;

    public InventoryReport(ReportRenderer renderer, List<Item> books) { super(renderer); this.books = books; }

    @Override protected ReportData build() {
        var rows = books.stream().filter(b -> b.stock() < 10)
                .map(b -> List.<Object>of(b.title(), b.stock())).toList();
        return new ReportData("ton-kho", List.of("Sách", "Tồn"), rows);
    }
}

var exported = new InventoryReport(new CsvRenderer(), List.of(new InventoryReport.Item("Clean Code", 3))).export();
```

---

## 🛒 Áp dụng vào dự án

### Code "trước": mùi code

```csharp
public class RevenueExcelReport(BookstoreDb db)
{
    public async Task<byte[]> ExportAsync(DateOnly from, DateOnly to)
    {
        var sales = await QueryRevenue(db, from, to);          // truy vấn: lặp lại ở RevenuePdfReport
        using var wb = new XLWorkbook();
        var ws = wb.AddWorksheet("Doanh thu");
        ws.Cell(1, 1).Value = "Ngày"; ws.Cell(1, 2).Value = "Doanh thu";   // vẽ header: lặp ở InventoryExcelReport
        // ...
    }
}
public class RevenuePdfReport(BookstoreDb db) { /* copy truy vấn, vẽ bảng PDF */ }
public class InventoryExcelReport(BookstoreDb db) { /* copy cách vẽ Excel, truy vấn khác */ }
public class InventoryPdfReport(BookstoreDb db) { /* ... */ }

// Controller
return format switch
{
    "xlsx" => report == "revenue" ? await revenueExcel.ExportAsync(...) : await inventoryExcel.ExportAsync(...),
    "pdf"  => report == "revenue" ? await revenuePdf.ExportAsync(...)   : await inventoryPdf.ExportAsync(...),
    _ => throw ...
};
```

Mùi code:
- **Số class = số báo cáo × số định dạng.** Thêm một định dạng phải viết thêm một class cho **mỗi** báo cáo.
- **Lặp code theo cả hai chiều:** truy vấn doanh thu lặp ở mọi định dạng; cách vẽ Excel lặp ở mọi báo cáo.
- Controller có `switch` lồng `switch`.

(Bên Java, cấu trúc tương tự với Apache POI / OpenPDF.)

### Refactor bằng pattern

Báo cáo lấy dữ liệu **bất đồng bộ** từ DB và trả `ReportData`; renderer chỉ lo định dạng. Trong ứng dụng có DI, thay vì kế thừa `Report(renderer)`, thường tách thành **hai interface** và ghép ở một service: vẫn là Bridge, chỉ là "cây abstraction" phẳng hơn.

**C#**

```csharp
public interface IReport
{
    string Key { get; }   // "revenue", "inventory"
    Task<ReportData> BuildAsync(ReportFilter filter, CancellationToken ct);
}

public sealed class RevenueReport(BookstoreDb db) : IReport
{
    public string Key => "revenue";

    public async Task<ReportData> BuildAsync(ReportFilter f, CancellationToken ct)
    {
        var rows = await db.Orders
            .Where(o => o.Status == OrderStatus.Paid && o.PaidAt >= f.From && o.PaidAt < f.To)
            .GroupBy(o => o.PaidAt.Date)
            .Select(g => new object[] { g.Key, g.Sum(o => o.Total) })
            .ToListAsync(ct);
        return new ReportData("doanh-thu", ["Ngày", "Doanh thu"], rows);
    }
}

public sealed class ExcelRenderer : IReportRenderer   // dùng ClosedXML (MIT)
{
    public string ContentType => "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet";
    public string Extension => "xlsx";

    public byte[] Render(ReportData data)
    {
        using var wb = new XLWorkbook();
        var ws = wb.AddWorksheet(data.Title);
        for (var c = 0; c < data.Columns.Count; c++) ws.Cell(1, c + 1).Value = data.Columns[c];
        for (var r = 0; r < data.Rows.Count; r++)
            for (var c = 0; c < data.Rows[r].Length; c++)
                ws.Cell(r + 2, c + 1).Value = XLCellValue.FromObject(data.Rows[r][c]);
        ws.Columns().AdjustToContents();
        using var ms = new MemoryStream();
        wb.SaveAs(ms);
        return ms.ToArray();
    }
}

// Cây cầu: ghép báo cáo × định dạng lúc chạy
public sealed class ReportExporter(IEnumerable<IReport> reports, IEnumerable<IReportRenderer> renderers)
{
    private readonly Dictionary<string, IReport> _reports = reports.ToDictionary(r => r.Key);
    private readonly Dictionary<string, IReportRenderer> _renderers = renderers.ToDictionary(r => r.Extension);

    public async Task<ExportedFile> ExportAsync(string reportKey, string format, ReportFilter filter, CancellationToken ct)
    {
        if (!_reports.TryGetValue(reportKey, out var report)) throw new KeyNotFoundException($"Báo cáo {reportKey}");
        if (!_renderers.TryGetValue(format, out var renderer)) throw new NotSupportedException($"Định dạng {format}");

        var data = await report.BuildAsync(filter, ct);
        return new ExportedFile(renderer.Render(data), renderer.ContentType, $"{data.Title}.{renderer.Extension}");
    }
}
```

**Java**

```java
public interface Report {
    String key();
    ReportData build(ReportFilter filter);
}

@Component
public class RevenueReport implements Report {
    private final OrderRepository orders;
    public RevenueReport(OrderRepository orders) { this.orders = orders; }

    public String key() { return "revenue"; }

    public ReportData build(ReportFilter f) {
        var rows = orders.revenueByDay(f.from(), f.to()).stream()     // query JPQL/native trả projection
                .map(r -> List.<Object>of(r.day(), r.total())).toList();
        return new ReportData("doanh-thu", List.of("Ngày", "Doanh thu"), rows);
    }
}

@Component
public class ExcelRenderer implements ReportRenderer {   // Apache POI
    public String contentType() { return "application/vnd.openxmlformats-officedocument.spreadsheetml.sheet"; }
    public String extension() { return "xlsx"; }

    public byte[] render(ReportData data) {
        try (var wb = new XSSFWorkbook(); var out = new ByteArrayOutputStream()) {
            var sheet = wb.createSheet(data.title());
            var header = sheet.createRow(0);
            for (int c = 0; c < data.columns().size(); c++) header.createCell(c).setCellValue(data.columns().get(c));
            for (int r = 0; r < data.rows().size(); r++) {
                var row = sheet.createRow(r + 1);
                var values = data.rows().get(r);
                for (int c = 0; c < values.size(); c++) {
                    var cell = row.createCell(c);
                    if (values.get(c) instanceof Number n) cell.setCellValue(n.doubleValue());
                    else cell.setCellValue(String.valueOf(values.get(c)));
                }
            }
            wb.write(out);
            return out.toByteArray();
        } catch (IOException e) {
            throw new UncheckedIOException(e);
        }
    }
}

@Service
public class ReportExporter {
    private final Map<String, Report> reports;
    private final Map<String, ReportRenderer> renderers;

    public ReportExporter(List<Report> reports, List<ReportRenderer> renderers) {
        this.reports = reports.stream().collect(Collectors.toUnmodifiableMap(Report::key, Function.identity()));
        this.renderers = renderers.stream().collect(Collectors.toUnmodifiableMap(ReportRenderer::extension, Function.identity()));
    }

    @Transactional(readOnly = true)
    public Report.Exported export(String reportKey, String format, ReportFilter filter) {
        var report = Optional.ofNullable(reports.get(reportKey)).orElseThrow(() -> new NoSuchElementException(reportKey));
        var renderer = Optional.ofNullable(renderers.get(format)).orElseThrow(() -> new UnsupportedOperationException(format));
        var data = report.build(filter);
        return new Report.Exported(renderer.render(data), renderer.contentType(), data.title() + "." + renderer.extension());
    }
}
```

Thêm định dạng PDF: một class `PdfRenderer`. Thêm báo cáo "sách bán chạy": một class `BestSellerReport`. Không class nào khác thay đổi, và số class tăng theo **tổng** chứ không theo **tích**.

### Phiên bản Spring Boot & ASP.NET Core

**ASP.NET Core**

```csharp
builder.Services.AddScoped<IReport, RevenueReport>();
builder.Services.AddScoped<IReport, InventoryReport>();
builder.Services.AddSingleton<IReportRenderer, ExcelRenderer>();   // renderer stateless → singleton
builder.Services.AddSingleton<IReportRenderer, CsvRenderer>();
builder.Services.AddScoped<ReportExporter>();

app.MapGet("/admin/reports/{key}.{format}",
    async (string key, string format, [AsParameters] ReportFilter filter, ReportExporter exporter, CancellationToken ct) =>
    {
        var file = await exporter.ExportAsync(key, format, filter, ct);
        return Results.File(file.Content, file.ContentType, file.FileName);
    }).RequireAuthorization("Admin");
```

**Spring Boot**

```java
@GetMapping("/admin/reports/{key}.{format}")
public ResponseEntity<byte[]> export(@PathVariable String key, @PathVariable String format, ReportFilter filter) {
    var file = exporter.export(key, format, filter);
    return ResponseEntity.ok()
            .header(HttpHeaders.CONTENT_DISPOSITION, ContentDisposition.attachment().filename(file.fileName(), StandardCharsets.UTF_8).build().toString())
            .contentType(MediaType.parseMediaType(file.contentType()))
            .body(file.content());
}
```

> ☕ **So với Spring:** cả hai framework làm Bridge theo cùng một cách: hai nhóm bean cùng interface, inject dưới dạng danh sách (`List<T>` / `IEnumerable<T>`), ghép lúc chạy. Khác biệt nhỏ: ASP.NET Core bắt bạn chọn lifetime cho từng phía. Báo cáo cần `DbContext` nên **scoped**; renderer không trạng thái nên **singleton**. Spring mặc định mọi bean là singleton, an toàn vì `EntityManager` được inject qua proxy.

Thư viện xuất file gợi ý: .NET dùng **ClosedXML** (MIT) cho Excel và **QuestPDF** cho PDF (Community License miễn phí cho cá nhân và doanh nghiệp doanh thu dưới 1 triệu USD/năm; xem điều khoản trước khi dùng). Java dùng **Apache POI** cho Excel và **OpenPDF** cho PDF. Báo cáo lớn (hàng trăm nghìn dòng) nên ghi **stream** (`SXSSFWorkbook` bên POI, ghi thẳng ra response) thay vì dựng `byte[]` trong RAM; khi đó `Render(ReportData)` đổi thành `Render(IAsyncEnumerable<object[]>, Stream)`.

---

## 🔍 Gặp ở đâu trong JDK/Spring & .NET

| Nền tảng | Abstraction | Implementor |
|---|---|---|
| JDK | JDBC API (`Connection`, `Statement`) dùng qua `DriverManager` | `Driver` của từng database (PostgreSQL, MySQL) |
| Java | SLF4J `Logger` | Logback, Log4j2 (binding) |
| Spring | `JdbcTemplate`, `RestClient` | `DataSource`, `ClientHttpRequestFactory` (JDK HttpClient, Apache, Jetty...) |
| .NET | `ILogger<T>` | `ILoggerProvider`: Console, Debug, Serilog, OpenTelemetry |
| .NET | `Stream` + `StreamReader`/`StreamWriter`, `Encoding` | `FileStream`, `MemoryStream`, `NetworkStream` |
| .NET | `IDistributedCache` dùng ở app | Redis, SQL Server, in-memory |

Logging là ví dụ dễ thấy nhất: code ứng dụng gọi `logger.LogInformation(...)` (abstraction), còn log đi tới console, file hay Seq là do provider (implementor). Hai bên đổi độc lập.

---

## ⚖️ Khi nào dùng / Khi nào KHÔNG dùng

**Dùng khi:**
- Có **hai chiều thay đổi độc lập** và bạn thấy (hoặc sắp thấy) tên class dạng `<Chiều1><Chiều2>`: `RevenuePdfReport`, `EmailOrderNotification`, `SqlServerUserRepository`.
- Muốn đổi implementation **lúc chạy** (người dùng chọn định dạng xuất).
- Viết thư viện có phần API ổn định cho người dùng và phần "driver" cho nhà cung cấp cắm vào (JDBC, logging).

**KHÔNG dùng khi:**
- Chỉ có **một** chiều thay đổi: một interface + vài implementation (Strategy) là đủ.
- Chiều thứ hai chỉ có một implementation và không có kế hoạch thêm.
- Hai chiều **không thật sự độc lập** (định dạng PDF của báo cáo doanh thu cần biểu đồ, Excel thì cần công thức): ép vào mô hình trung gian chung sẽ làm `ReportData` phình to. Khi đó chấp nhận một vài class riêng.

---

## 🔄 So sánh với pattern dễ nhầm

| | Bridge | Adapter ([bài 6](06-adapter.md)) | Strategy ([bài 21](21-strategy.md)) |
|---|---|---|---|
| Khi nào nghĩ tới | **Lúc thiết kế**, trước khi cây kế thừa bùng nổ | **Sau khi** đã có hai interface không khớp | Cần thay **một** thuật toán |
| Mục đích | Cho hai tầng phát triển độc lập | Làm cho thứ có sẵn khớp với interface mong muốn | Chọn hành vi lúc chạy |
| Cấu trúc | Abstraction (có thể có cây con) giữ Implementor | Wrapper bọc một object | Context giữ một strategy |

Về mặt code, Bridge và Strategy trông gần như giống hệt (một object giữ tham chiếu tới interface). Khác biệt nằm ở **ý định**: Bridge nhấn mạnh việc phía abstraction **cũng có cây biến thể riêng** (nhiều loại báo cáo), còn Strategy chỉ có một context.

- **Abstract Factory** ([bài 3](03-abstract-factory.md)) có thể dùng để tạo đúng implementor cho một abstraction.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Vì sao sai | Cách đúng |
|---|---|---|
| Implementor biết về abstraction cụ thể (`if (report is RevenueReport)` trong renderer) | Hai cây lại dính nhau, mất ý nghĩa Bridge | Mọi thứ renderer cần phải nằm trong mô hình trung gian (`ReportData`) |
| Mô hình trung gian quá nghèo (chỉ `string[][]`) | Mất kiểu dữ liệu: số thành chuỗi, Excel không tính tổng được | Giữ kiểu (`object` có số/ngày, hoặc kiểu cột rõ ràng) |
| Mô hình trung gian quá giàu (mọi tính năng của mọi định dạng) | Phình to, renderer nào cũng phải xử lý thứ không dùng | Chỉ giữ phần chung; tính năng riêng để renderer tự quyết (style mặc định) |
| Dựng cả file lớn trong `byte[]` | Hết bộ nhớ với báo cáo lớn | Ghi stream ra response |
| Bridge cho bài toán chỉ có một chiều | Thêm tầng gián tiếp không cần thiết | Interface + implementation là đủ |

---

## 💼 Câu hỏi phỏng vấn

**1. Bridge giải quyết vấn đề gì?**
<details><summary>Đáp án</summary>

Bùng nổ lớp con khi hai chiều thay đổi độc lập bị ghép bằng kế thừa (n loại × m implementation = n × m class). Bridge tách thành hai cây, abstraction giữ tham chiếu tới implementor, nên số class là n + m và hai chiều phát triển độc lập, có thể ghép lúc chạy.
</details>

**2. "Abstraction" và "Implementation" trong Bridge có phải là interface và class implement nó không?**
<details><summary>Đáp án</summary>

Không. Đó là hai **tầng** trách nhiệm: abstraction là phần cấp cao client dùng (báo cáo gì, logic nghiệp vụ), implementation là phần cấp thấp làm việc thật (vẽ định dạng nào, driver nào). Mỗi tầng có thể có interface và nhiều class của riêng nó.
</details>

**3. Bridge khác Adapter thế nào?**
<details><summary>Đáp án</summary>

Adapter được áp dụng **sau**, để làm cho thứ có sẵn khớp với interface mong muốn. Bridge được thiết kế **trước**, để hai tầng phát triển độc lập ngay từ đầu. Cấu trúc khác: Adapter bọc một object; Bridge có hai cây (abstraction và implementor) nối bằng composition.
</details>

**4. Kể ví dụ Bridge trong JDK hoặc .NET.**
<details><summary>Đáp án</summary>

JDBC: API `Connection`/`Statement` là abstraction, `Driver` của từng database là implementor. SLF4J với Logback/Log4j2. .NET: `ILogger` với các `ILoggerProvider`; `IDistributedCache` với Redis/SQL Server; `StreamReader` trên các loại `Stream`.
</details>

**5. Bridge và Strategy trông giống nhau, phân biệt thế nào?**
<details><summary>Đáp án</summary>

Code gần giống nhau (giữ tham chiếu tới một interface), khác ở ý định. Strategy thay thế một thuật toán trong một context duy nhất. Bridge tách hai tầng mà **cả hai** đều có nhiều biến thể (nhiều loại báo cáo × nhiều định dạng) và mục tiêu là tránh bùng nổ tổ hợp.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Chạy ví dụ tối giản, thêm `BestSellerReport` (top 10 sách bán chạy) mà không sửa renderer nào.
2. Thêm `JsonRenderer` mà không sửa báo cáo nào. Đếm số class bạn đã thêm ở bài 1 và bài 2.

**Trung bình**
3. Cài `ExcelRenderer` thật (ClosedXML / Apache POI) có định dạng tiền tệ cho cột số và dòng tổng ở cuối. Mô hình `ReportData` cần thêm gì để renderer biết cột nào là tiền?
4. Viết endpoint `/admin/reports/{key}.{format}` ở cả hai framework, trả 404 cho báo cáo không tồn tại và 400 cho định dạng không hỗ trợ.

**Nâng cao**
5. Báo cáo tồn kho có 500.000 dòng. Đổi interface sang dạng stream (`IAsyncEnumerable<object[]>` + `Stream` bên C#, `Stream<List<Object>>` + `OutputStream` bên Java) và cài `CsvRenderer` ghi thẳng ra response. Đo bộ nhớ trước và sau.

---

## 🔗 Tài liệu tham khảo

- Gamma, Helm, Johnson, Vlissides: *Design Patterns* (1994), chương Bridge
- [Refactoring.Guru: Bridge](https://refactoring.guru/design-patterns/bridge)
- [Microsoft Learn: Logging providers](https://learn.microsoft.com/dotnet/core/extensions/logging-providers)
- [SLF4J manual](https://www.slf4j.org/manual.html)
- [ClosedXML](https://github.com/ClosedXML/ClosedXML) · [QuestPDF license](https://www.questpdf.com/license/) · [Apache POI](https://poi.apache.org/) · [OpenPDF](https://github.com/LibrePDF/OpenPDF)
- Liên quan trong repo: [Adapter](06-adapter.md) · [Strategy](21-strategy.md) · [ASP.NET Core bài 12: File](../08-aspnet-core/12-files-email.md) · [Spring bài 12: File](../02-spring-boot/12-file-handling.md)
