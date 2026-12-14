# Bài 23: Visitor 🔵

> Chuyên đề: Design Pattern · [← Bài trước](22-template-method.md) · [Roadmap](ROADMAP.md)

> **Bối cảnh:** Danh mục bookstore có ba loại sản phẩm: **sách in** (`Book`), **ebook** (`Ebook`) và **combo** (`Bundle`, chứa sách khác, có giảm giá). Cấu trúc này hầu như **không đổi** trong nhiều năm. Thứ thay đổi liên tục là các **phép tính trên nó**: tính thuế, tính cân nặng giao hàng, xuất file cho sàn thương mại điện tử, đẩy dữ liệu sang search index, tính hoa hồng cho nhà phát hành... Nếu mỗi phép tính lại thêm một method vào cả ba class, model sản phẩm sẽ phình thành "thùng rác". Visitor tách **phép tính** ra khỏi **cấu trúc dữ liệu**.

## 🎯 Mục tiêu

- Phát biểu được ý định của Visitor và cơ chế **double dispatch**.
- Cài Visitor cổ điển (`Accept`/`Visit`) cho cây sản phẩm ở cả C# và Java.
- Hiểu **expression problem**: Visitor dễ thêm phép tính, khó thêm kiểu mới.
- Thay Visitor bằng `sealed` + `switch` pattern matching (Java 21, C#) và biết giới hạn của từng ngôn ngữ.
- Dùng được Visitor có sẵn: `ExpressionVisitor` (.NET), `Files.walkFileTree` (Java).

## 🧰 Chuẩn bị

- [Composite](08-composite.md): Visitor thường duyệt trên cây Composite.
- [Interpreter](15-interpreter.md): AST là "khách hàng" quen thuộc của Visitor.
- Pattern matching: [C# bài 11](../07-csharp-core/11-nullable-pattern-matching.md); `sealed`/`record` bên Java: [Java OOP](../01-java-core/02-oop.md).

---

## 📚 Lý thuyết

### Vấn đề & ý tưởng

GoF: *"Biểu diễn một phép toán thực hiện trên các phần tử của một cấu trúc object. Visitor cho phép định nghĩa phép toán mới mà không thay đổi class của các phần tử."*

Khó khăn nằm ở chỗ: khi có biến `Product p`, ta muốn gọi đúng hàm theo **kiểu thật** của `p` *và* theo **loại phép tính**. C# và Java chỉ có **single dispatch**: method `virtual` chọn theo kiểu thật của object nhận lời gọi, còn overload chọn theo kiểu **khai báo** của tham số (lúc compile). Visitor dùng hai lần gọi để có **double dispatch**:

```
product.Accept(taxVisitor)          ← lần 1: virtual, chọn theo kiểu thật của product (Book)
   └── visitor.VisitBook(this)      ← lần 2: virtual, chọn theo kiểu thật của visitor (TaxVisitor)
         → TaxVisitor.VisitBook(Book)
```

### Cấu trúc

```mermaid
classDiagram
    class IProductVisitor~T~ {
        <<interface>>
        +VisitBook(Book) T
        +VisitEbook(Ebook) T
        +VisitBundle(Bundle) T
    }
    class Product {
        <<abstract>>
        +Accept(IProductVisitor~T~) T
    }
    class Book
    class Ebook
    class Bundle {
        +Items
        +DiscountRate
    }
    class TaxVisitor
    class WeightVisitor
    Product <|-- Book
    Product <|-- Ebook
    Product <|-- Bundle
    Bundle o-- Product
    IProductVisitor <|.. TaxVisitor
    IProductVisitor <|.. WeightVisitor
```

| Thành phần | Vai trò |
|---|---|
| Visitor | Interface có một method `Visit` cho **mỗi** kiểu phần tử |
| Concrete Visitor | Một phép tính (`TaxVisitor`, `WeightVisitor`) |
| Element | Khai báo `Accept(visitor)` |
| Concrete Element | Cài `Accept` bằng cách gọi `visitor.VisitXxx(this)` |
| Object Structure | Tập hợp/cây phần tử (ở đây là `Bundle`, xem Composite) |

### Ví dụ tối giản

Giả sử thuế suất minh họa: sách in 5%, ebook 10% (con số giả định cho ví dụ, không phải quy định thuế thực tế).

**C#**

```csharp
public interface IProductVisitor<out T>
{
    T VisitBook(Book book);
    T VisitEbook(Ebook ebook);
    T VisitBundle(Bundle bundle);
}

public abstract record Product(string Title)
{
    public abstract T Accept<T>(IProductVisitor<T> visitor);
}

public sealed record Book(string Title, decimal Price, decimal WeightKg) : Product(Title)
{
    public override T Accept<T>(IProductVisitor<T> v) => v.VisitBook(this);
}

public sealed record Ebook(string Title, decimal Price) : Product(Title)
{
    public override T Accept<T>(IProductVisitor<T> v) => v.VisitEbook(this);
}

public sealed record Bundle(string Title, decimal DiscountRate, IReadOnlyList<Product> Items) : Product(Title)
{
    public override T Accept<T>(IProductVisitor<T> v) => v.VisitBundle(this);
}

// Phép tính 1: thuế
public sealed class TaxVisitor : IProductVisitor<decimal>
{
    public decimal VisitBook(Book b) => b.Price * 0.05m;
    public decimal VisitEbook(Ebook e) => e.Price * 0.10m;
    public decimal VisitBundle(Bundle bundle) =>
        bundle.Items.Sum(p => p.Accept(this)) * (1 - bundle.DiscountRate);   // giảm giá áp lên cả combo
}

// Phép tính 2: cân nặng giao hàng
public sealed class WeightVisitor : IProductVisitor<decimal>
{
    public decimal VisitBook(Book b) => b.WeightKg;
    public decimal VisitEbook(Ebook e) => 0;
    public decimal VisitBundle(Bundle bundle) => bundle.Items.Sum(p => p.Accept(this));
}

// Dùng
Product[] cart =
[
    new Book("Clean Code", 250_000, 0.6m),
    new Ebook("Refactoring", 200_000),
    new Bundle("Combo kiến trúc", 0.10m,
    [
        new Book("Domain-Driven Design", 400_000, 0.9m),
        new Ebook("Design Patterns", 150_000),
    ]),
];

var tax = cart.Sum(p => p.Accept(new TaxVisitor()));       // 12.500 + 20.000 + (20.000 + 15.000) × 0,9 = 64.000
var weight = cart.Sum(p => p.Accept(new WeightVisitor())); // 0,6 + 0 + 0,9 = 1,5 kg
```

**Java**

```java
public interface ProductVisitor<T> {
    T visitBook(Book book);
    T visitEbook(Ebook ebook);
    T visitBundle(Bundle bundle);
}

public sealed interface Product permits Book, Ebook, Bundle {
    String title();
    <T> T accept(ProductVisitor<T> visitor);
}

public record Book(String title, BigDecimal price, BigDecimal weightKg) implements Product {
    public <T> T accept(ProductVisitor<T> v) { return v.visitBook(this); }
}

public record Ebook(String title, BigDecimal price) implements Product {
    public <T> T accept(ProductVisitor<T> v) { return v.visitEbook(this); }
}

public record Bundle(String title, BigDecimal discountRate, List<Product> items) implements Product {
    public <T> T accept(ProductVisitor<T> v) { return v.visitBundle(this); }
}

public final class TaxVisitor implements ProductVisitor<BigDecimal> {
    public BigDecimal visitBook(Book b)   { return b.price().multiply(new BigDecimal("0.05")); }
    public BigDecimal visitEbook(Ebook e) { return e.price().multiply(new BigDecimal("0.10")); }
    public BigDecimal visitBundle(Bundle bundle) {
        var sum = bundle.items().stream().map(p -> p.accept(this)).reduce(BigDecimal.ZERO, BigDecimal::add);
        return sum.multiply(BigDecimal.ONE.subtract(bundle.discountRate()));
    }
}
```

> 💡 Thêm phép tính mới (ví dụ `ExportVisitor`) = viết **một class mới**, không chạm vào `Book`/`Ebook`/`Bundle`. Nhưng thêm kiểu mới (ví dụ `Audiobook`) = sửa **interface visitor và mọi visitor**. Đó là đánh đổi cốt lõi của pattern (expression problem).

### Các biến thể

**1. Pattern matching thay cho Visitor (cách hiện đại).** Với `sealed` + `switch`, ta không cần `Accept` nữa: phép tính là một hàm `switch` theo kiểu.

**Java 21**: `switch` trên `sealed interface` được compiler kiểm tra **đầy đủ (exhaustive)**. Thêm `Audiobook` vào `permits` mà quên xử lý là **lỗi compile**, đúng như Visitor cổ điển, nhưng ít code hơn nhiều:

```java
// trong class Pricing
public static BigDecimal tax(Product p) {
    return switch (p) {
        case Book b   -> b.price().multiply(new BigDecimal("0.05"));
        case Ebook e  -> e.price().multiply(new BigDecimal("0.10"));
        case Bundle bundle -> bundle.items().stream().map(Pricing::tax)
                .reduce(BigDecimal.ZERO, BigDecimal::add)
                .multiply(BigDecimal.ONE.subtract(bundle.discountRate()));
        // không cần default: compiler biết chỉ có 3 kiểu
    };
}
```

**C#**: `switch` expression cũng gọn, nhưng C# **chưa có** hierarchy đóng cho class, nên compiler không biết đã đủ trường hợp. Phải có nhánh `_` (nếu thiếu, compiler cảnh báo CS8509), và thêm kiểu mới sẽ **không** bị báo lỗi lúc compile:

```csharp
public static decimal Tax(Product p) => p switch
{
    Book b => b.Price * 0.05m,
    Ebook e => e.Price * 0.10m,
    Bundle bundle => bundle.Items.Sum(Tax) * (1 - bundle.DiscountRate),
    _ => throw new UnreachableException($"Chưa hỗ trợ {p.GetType().Name}")   // thêm Audiobook → lỗi lúc chạy
};
```

> ☕ **So với Java:** Đây là điểm Java 21 hơn C# rõ rệt. Bên Java, `sealed` + `switch` gần như thay thế hoàn toàn Visitor cổ điển. Bên C#, nếu bạn **cần** compiler bắt lỗi khi thêm kiểu, Visitor cổ điển vẫn là cách an toàn hơn; còn nếu chấp nhận lỗi lúc chạy (có test bao phủ), `switch` dễ đọc hơn. (Union types cho C# đang được đề xuất; khi có, tình hình sẽ khác.)

**2. Visitor có trạng thái / visitor duyệt cây.** Visitor có thể tích lũy kết quả trong field thay vì trả về giá trị (như `CSharpSyntaxWalker`, `SimpleFileVisitor`). Lớp cơ sở cung cấp cách duyệt mặc định, lớp con override đúng nút quan tâm.

**3. Acyclic / reflective visitor.** Dispatch bằng reflection hoặc `dynamic` (C#: `Visit((dynamic)node)`) để không cần `Accept`. Mất kiểm tra lúc compile và chậm hơn; hiếm khi đáng dùng.

---

## 🛒 Áp dụng vào dự án

### Code "trước": mùi code

```csharp
public sealed class Book : Product
{
    public decimal CalculateTax() => Price * 0.05m;
    public decimal ShippingWeight() => WeightKg;
    public string ToShopeeCsv() => $"{Isbn},{Title},{Price}";
    public object ToSearchDocument() => new { Isbn, Title, Authors };
    public decimal PublisherCommission() => ...;      // thêm tuần trước
    // ... mỗi tính năng mới lại thêm một method vào cả Book, Ebook, Bundle
}

// hoặc ở tầng service: chuỗi if-else theo kiểu, rải ở nhiều nơi
public decimal Commission(Product p)
{
    if (p is Book b) return b.Price * 0.08m;
    if (p is Ebook e) return e.Price * 0.15m;
    if (p is Bundle bundle) return bundle.Items.Sum(Commission);
    return 0;                                         // 🐛 thêm Audiobook → âm thầm trả 0
}
```

(Bên Java: entity `Book`/`Ebook` mang cả logic xuất file, gọi sang thư viện CSV/JSON; hoặc chuỗi `instanceof` trong service.)

Mùi code:
- Model sản phẩm phụ thuộc vào đủ thứ: định dạng sàn TMĐT, search engine, quy tắc hoa hồng.
- Logic của **một** tính năng (xuất file) rải trên ba class; logic của **một** class trộn nhiều tính năng.
- Chuỗi `if is` có nhánh mặc định `return 0` che giấu kiểu chưa được xử lý.

### Refactor bằng pattern

Giữ model gọn (`Accept` là method duy nhất thêm vào), mỗi tính năng là một visitor đặt trong module của nó, có thể nhận dependency qua DI.

**C#**

```csharp
// Module Marketplace: xuất dữ liệu cho sàn, không đụng vào model
public sealed class MarketplaceExportVisitor(IOptions<MarketplaceOptions> options)
    : IProductVisitor<IEnumerable<string>>
{
    public IEnumerable<string> VisitBook(Book b) => [$"{Csv(b.Title)},PRINT,{b.Price},{b.WeightKg}"];
    public IEnumerable<string> VisitEbook(Ebook e) => [$"{Csv(e.Title)},DIGITAL,{e.Price},0"];

    public IEnumerable<string> VisitBundle(Bundle bundle) =>
        options.Value.FlattenBundles
            ? bundle.Items.SelectMany(p => p.Accept(this))                       // sàn A: tách combo
            : [$"{Csv(bundle.Title)},BUNDLE,{bundle.Accept(new PriceVisitor())},{bundle.Accept(new WeightVisitor())}"];
            // PriceVisitor: tổng giá sau giảm giá combo, xem bài tập 1

    private static string Csv(string s) => $"\"{s.Replace("\"", "\"\"")}\"";
}

builder.Services.AddScoped<MarketplaceExportVisitor>();

app.MapGet("/admin/export/marketplace", async (BookstoreDb db, MarketplaceExportVisitor visitor, CancellationToken ct) =>
{
    var products = await db.Products.Include(p => ((Bundle)p).Items).AsNoTracking().ToListAsync(ct);
    var lines = products.SelectMany(p => p.Accept(visitor)).Prepend("title,type,price,weight_kg");
    return Results.Text(string.Join('\n', lines), "text/csv");
}).RequireAuthorization("Admin");
```

**Java (Spring Boot, dùng `switch` thay cho visitor cổ điển)**

```java
@Service
public class CommissionCalculator {
    private final PublisherRateProvider rates;

    public CommissionCalculator(PublisherRateProvider rates) { this.rates = rates; }

    public BigDecimal commission(Product p) {
        return switch (p) {
            case Book b    -> b.price().multiply(rates.printRate());
            case Ebook e   -> e.price().multiply(rates.digitalRate());
            case Bundle bundle -> bundle.items().stream().map(this::commission)
                    .reduce(BigDecimal.ZERO, BigDecimal::add);
        };   // thêm Audiobook vào permits → class này không compile được → không thể quên
    }
}
```

Lưu trữ: entity JPA/EF dùng kế thừa (TPH: một bảng có cột `product_type`) vẫn trả về đúng kiểu con khi truy vấn, nên `Accept`/`switch` hoạt động bình thường. Hai lưu ý thực tế:
- **Hibernate lazy proxy**: nếu `Product` là association lazy, object có thể là proxy của lớp **cha**, nên `switch (p)` / `instanceof Book` trả về sai. Visitor cổ điển an toàn hơn ở đây vì `accept` được gọi qua proxy tới object thật (xem [Proxy](12-proxy.md)). Với `switch`, hãy fetch join hoặc `Hibernate.unproxy(p)` trước.
- Entity JPA không phải `record` và `sealed` trên entity cần Hibernate 6.x trở lên; nhiều team dùng `sealed` cho DTO/domain model tách riêng khỏi entity.

### Phiên bản Spring Boot & ASP.NET Core

**.NET: `ExpressionVisitor`** là Visitor bạn sẽ gặp nhiều nhất, vì EF Core dịch LINQ sang SQL bằng chuỗi visitor trên cây expression. Ví dụ hữu ích: ghép hai điều kiện lọc thành một (cần thay tham số của biểu thức thứ hai):

```csharp
file sealed class ReplaceParameter(ParameterExpression from, ParameterExpression to) : ExpressionVisitor
{
    protected override Expression VisitParameter(ParameterExpression node) =>
        node == from ? to : base.VisitParameter(node);        // chỉ override đúng loại nút quan tâm
}

public static class PredicateExtensions
{
    public static Expression<Func<T, bool>> And<T>(this Expression<Func<T, bool>> a, Expression<Func<T, bool>> b)
    {
        var p = a.Parameters[0];
        var bBody = new ReplaceParameter(b.Parameters[0], p).Visit(b.Body);
        return Expression.Lambda<Func<T, bool>>(Expression.AndAlso(a.Body, bBody), p);
    }
}

Expression<Func<Book, bool>> inStock = b => b.Stock > 0;
Expression<Func<Book, bool>> cheap = x => x.Price < 200_000;
var books = await db.Books.Where(inStock.And(cheap)).ToListAsync(ct);   // EF dịch thành một WHERE ... AND ...
```

**Java: `Files.walkFileTree`** nhận một `FileVisitor` (có lớp cơ sở `SimpleFileVisitor`). Ví dụ job dọn file xuất cũ hơn 7 ngày:

```java
@Scheduled(cron = "0 0 3 * * *")
public void cleanOldExports() throws IOException {
    var cutoff = Instant.now().minus(Duration.ofDays(7));
    Files.walkFileTree(exportDir, new SimpleFileVisitor<>() {
        @Override
        public FileVisitResult visitFile(Path file, BasicFileAttributes attrs) throws IOException {
            if (attrs.lastModifiedTime().toInstant().isBefore(cutoff)) Files.delete(file);
            return FileVisitResult.CONTINUE;
        }
        @Override
        public FileVisitResult visitFileFailed(Path file, IOException e) {
            log.warn("Bỏ qua {}: {}", file, e.getMessage());
            return FileVisitResult.CONTINUE;
        }
    });
}
```

---

## 🔍 Gặp ở đâu trong JDK/Spring & .NET

| Nền tảng | Ví dụ |
|---|---|
| JDK | `java.nio.file.FileVisitor` / `SimpleFileVisitor` với `Files.walkFileTree` |
| JDK | `javax.lang.model.element.ElementVisitor`, `TypeVisitor` (annotation processor) |
| Thư viện Java | ASM `ClassVisitor`/`MethodVisitor` (Spring, Hibernate dùng để đọc/sinh bytecode) |
| Spring | `BeanDefinitionVisitor` (thay placeholder `${...}` trong bean definition) |
| .NET | `System.Linq.Expressions.ExpressionVisitor` (EF Core, các LINQ provider) |
| .NET | Roslyn `CSharpSyntaxVisitor<T>`, `CSharpSyntaxWalker` (analyzer, source generator) |
| .NET | `System.Text.RegularExpressions` và các AST compiler nội bộ |

Điểm chung: tất cả đều là **cây có tập kiểu nút ổn định** (file/thư mục, phần tử ngôn ngữ, nút expression) và **rất nhiều phép xử lý** khác nhau trên đó. Đó chính là điều kiện để Visitor phát huy.

---

## ⚖️ Khi nào dùng / Khi nào KHÔNG dùng

**Dùng khi:**
- Cấu trúc (tập kiểu) **ổn định**, phép tính trên nó **thay đổi thường xuyên**.
- Phép tính cần **dependency** mà model không nên biết (cấu hình sàn, bảng thuế, search client).
- Duyệt AST/cây expression: compiler, rule engine ([Interpreter](15-interpreter.md)), bộ dịch truy vấn.
- Bên C#, bạn cần compiler bắt lỗi khi thêm kiểu mới.

**KHÔNG dùng khi:**
- Tập kiểu **hay thay đổi**: mỗi kiểu mới phải sửa mọi visitor. Đặt method trong class (đa hình thường) phù hợp hơn.
- Bên Java 21+: `sealed` + `switch` cho cùng sự an toàn với ít code hơn.
- Chỉ có một, hai phép tính: method đa hình bình thường là đủ.
- Phép tính cần truy cập trạng thái `private` của phần tử: Visitor buộc bạn mở `public` những thứ lẽ ra nên ẩn (phá đóng gói).

---

## 🔄 So sánh với pattern dễ nhầm

| | Visitor | Đa hình thường (method trong class) | `switch` pattern matching |
|---|---|---|---|
| Thêm phép tính | Dễ (class mới) | Khó (sửa mọi class) | Dễ (hàm mới) |
| Thêm kiểu | Khó (sửa mọi visitor) | Dễ (class mới) | Khó (sửa mọi `switch`) |
| Compiler bắt thiếu trường hợp | Có | Có (`abstract`) | Java: có (sealed); C#: không |
| Lượng code nghi thức | Nhiều (`Accept`, interface) | Ít | Ít |

- **[Iterator](16-iterator.md)**: duyệt phần tử cùng kiểu, không quan tâm kiểu cụ thể. Visitor xử lý **khác nhau theo kiểu**. Hai pattern thường đi cùng: iterator duyệt, visitor xử lý.
- **[Interpreter](15-interpreter.md)**: định nghĩa ngữ pháp và cách đánh giá đặt **trong** các nút. Khi cần nhiều phép xử lý trên cùng AST (đánh giá, in ra, tối ưu, dịch sang SQL), chuyển các phép đó ra visitor.
- **[Strategy](21-strategy.md)**: một thuật toán thay thế được, áp lên dữ liệu không phân biệt kiểu. Visitor là một **họ** hàm, mỗi kiểu phần tử một hàm.
- **[Composite](08-composite.md)**: cung cấp cấu trúc cây; Visitor cung cấp phép tính trên cây đó.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Vì sao sai | Cách đúng |
|---|---|---|
| Dùng overload `Visit(Product p)` mà không có `Accept` | Overload chọn theo kiểu khai báo lúc compile, luôn gọi bản `Product` | Có `Accept` để dispatch lần 1 theo kiểu thật, hoặc dùng `switch` |
| Nhánh `default`/`_` trả giá trị "an toàn" (0, null) | Kiểu mới bị xử lý sai âm thầm | Java: bỏ `default` để compiler kiểm tra; C#: `throw new UnreachableException` + test |
| Dùng Visitor khi tập kiểu thay đổi liên tục | Mỗi kiểu mới sửa N visitor | Đa hình thường |
| `switch`/`instanceof` trên Hibernate lazy proxy | Proxy là lớp cha, không khớp nhánh nào | Fetch join, `Hibernate.unproxy`, hoặc visitor cổ điển |
| Visitor có trạng thái được đăng ký Singleton | Hai request dùng chung field tích lũy | Visitor có trạng thái: tạo mới mỗi lần hoặc Scoped/Transient; ưu tiên visitor trả giá trị (không trạng thái) |
| Mở `public` dữ liệu nội bộ chỉ để visitor đọc | Phá đóng gói | Chỉ mở dữ liệu thực sự là một phần "hình dạng" công khai của phần tử |

---

## 💼 Câu hỏi phỏng vấn

**1. Visitor giải quyết vấn đề gì? Double dispatch là gì?**
<details><summary>Đáp án</summary>

Thêm phép tính mới lên một cấu trúc object mà không sửa class của các phần tử. Double dispatch: chọn hàm thực thi dựa trên kiểu thật của **hai** object (phần tử và visitor). C#/Java chỉ có single dispatch, nên Visitor dùng hai lần gọi virtual: `element.Accept(visitor)` chọn theo kiểu phần tử, rồi `visitor.VisitXxx(this)` chọn theo kiểu visitor.
</details>

**2. "Expression problem" là gì, liên quan gì đến Visitor?**
<details><summary>Đáp án</summary>

Bài toán mở rộng theo hai chiều: thêm kiểu mới và thêm phép tính mới, mà không sửa code cũ. Đa hình hướng đối tượng dễ thêm kiểu, khó thêm phép tính. Visitor (và `switch` theo kiểu) dễ thêm phép tính, khó thêm kiểu. Chọn theo chiều nào thay đổi nhiều hơn.
</details>

**3. Java 21 có còn cần Visitor không?**
<details><summary>Đáp án</summary>

Phần lớn trường hợp thì không: `sealed interface` + `record` + `switch` pattern matching cho cùng tính chất (compiler kiểm tra đủ trường hợp khi thêm kiểu) mà không cần `accept`. Visitor cổ điển vẫn có ích khi cây có lớp cơ sở duyệt mặc định (walker), khi làm việc với proxy (Hibernate), hoặc khi API công khai cho bên ngoài mở rộng.
</details>

**4. Trong C#, `switch` expression có thay được Visitor không?**
<details><summary>Đáp án</summary>

Về độ gọn thì có, nhưng C# chưa có hierarchy class đóng, nên compiler không biết `switch` đã đủ trường hợp: cần nhánh `_`, và thêm kiểu mới chỉ lộ lỗi lúc chạy. Nếu cần compiler bắt lỗi, dùng Visitor cổ điển; nếu không, `switch` + `UnreachableException` + test.
</details>

**5. Kể vài Visitor trong .NET / JDK.**
<details><summary>Đáp án</summary>

.NET: `ExpressionVisitor` (EF Core dịch LINQ sang SQL), Roslyn `CSharpSyntaxWalker`/`CSharpSyntaxVisitor<T>`. JDK: `FileVisitor` với `Files.walkFileTree`, `ElementVisitor` trong annotation processing. Thư viện: ASM `ClassVisitor`, Spring `BeanDefinitionVisitor`.
</details>

**6. Nhược điểm của Visitor?**
<details><summary>Đáp án</summary>

Thêm kiểu phần tử phải sửa interface và mọi visitor; nhiều code nghi thức (`Accept`, interface); có thể buộc phần tử mở dữ liệu nội bộ; luồng điều khiển khó theo dõi hơn (nhảy qua lại `Accept`/`Visit`).
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Chạy ví dụ tối giản ở cả hai ngôn ngữ, kiểm tra tổng thuế 64.000 và cân nặng 1,5 kg. Thêm `PriceVisitor` tính tổng tiền sau giảm giá combo.
2. Viết lại `TaxVisitor` bằng `switch` (C# và Java). Thêm `Audiobook` vào cả hai bản và ghi lại: chỗ nào compiler báo lỗi, chỗ nào chỉ lỗi lúc chạy.

**Trung bình**
3. Viết `SearchDocumentVisitor` đổi sản phẩm thành tài liệu cho search index (combo → một tài liệu chứa tên các sách con). Đăng ký qua DI, nhận cấu hình index từ `IOptions`/`@ConfigurationProperties`.
4. Dùng `ExpressionVisitor` viết thêm `Or<T>` và `Not<T>` cho `PredicateExtensions`; xây bộ lọc sách động từ query string và xem SQL EF Core sinh ra.

**Nâng cao**
5. Với AST luật khuyến mãi ở [Interpreter](15-interpreter.md), tách ba phép xử lý ra visitor: đánh giá, in luật thành chuỗi dễ đọc, và dịch luật sang `Expression<Func<Order, bool>>` để lọc bằng EF Core.
6. Viết một Roslyn analyzer nhỏ (C#) dùng `CSharpSyntaxWalker` cảnh báo khi gọi `.Result` trên `Task`; hoặc một annotation processor (Java) dùng `ElementVisitor` cảnh báo `@Transactional` trên method `private`.

---

## 🔗 Tài liệu tham khảo

- Gamma, Helm, Johnson, Vlissides: *Design Patterns* (1994), chương Visitor
- [Refactoring.Guru: Visitor](https://refactoring.guru/design-patterns/visitor)
- [JEP 441: Pattern Matching for switch](https://openjdk.org/jeps/441) · [JEP 409: Sealed Classes](https://openjdk.org/jeps/409)
- [Microsoft Learn: Pattern matching (C#)](https://learn.microsoft.com/dotnet/csharp/fundamentals/functional/pattern-matching)
- [Microsoft Learn: `ExpressionVisitor` class](https://learn.microsoft.com/dotnet/api/system.linq.expressions.expressionvisitor)
- [Java SE API: `Files.walkFileTree`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/file/Files.html)
- Liên quan trong repo: [Composite](08-composite.md) · [Interpreter](15-interpreter.md) · [Iterator](16-iterator.md) · [Proxy](12-proxy.md) · [C# bài 11: Pattern matching](../07-csharp-core/11-nullable-pattern-matching.md) · [Roadmap chuyên đề](ROADMAP.md)
