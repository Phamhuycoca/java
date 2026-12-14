# Bài 4: Builder ⭐

> Chuyên đề: Design Pattern · [← Bài trước](03-abstract-factory.md) · [Roadmap](ROADMAP.md) · [Bài sau →](05-prototype.md)

> **Bối cảnh:** Trang tìm kiếm sách của bookstore có rất nhiều bộ lọc: từ khóa, thể loại, tác giả, khoảng giá, năm xuất bản, chỉ sách còn hàng, sắp xếp, phân trang. Hàm tìm kiếm có 11 tham số, gọi thì thành `Search("java", null, null, 100000, null, null, true, null, "price", false, 2)`: không ai biết `true` hay `false` nghĩa là gì, và đổi thứ tự hai tham số `decimal?` thì code vẫn biên dịch nhưng lọc sai. Test thì mỗi lần cần một `Order` lại phải dựng 15 trường. Builder giúp **tạo object nhiều tham số một cách dễ đọc, an toàn và hợp lệ**.

## 🎯 Mục tiêu

- Nhận ra mùi code **telescoping constructor** và "hàm nhiều tham số cùng kiểu".
- Viết Builder thủ công đúng cách (có kiểm tra hợp lệ khi `Build()`), và biết các cách thay thế trong ngôn ngữ: C# object initializer + `required` + `with`, Java Lombok `@Builder`.
- Dùng Builder cho ba tình huống backend thường gặp: **query tìm kiếm**, **object domain phức tạp**, **test data builder**.
- Nhận ra Builder trong framework: `WebApplication.CreateBuilder`, `HttpRequest.newBuilder()`, `UriComponentsBuilder`.

## 🧰 Chuẩn bị

- record, `init`, `required`: [C# bài 4: struct, record, enum](../07-csharp-core/04-struct-record-enum.md); record Java: [Java OOP](../01-java-core/02-oop.md).
- Đã học [bài 2: Factory Method](02-factory-method.md) (để so sánh).

---

## 📚 Lý thuyết

### Vấn đề & ý tưởng

GoF: *"Tách việc xây dựng một object phức tạp khỏi biểu diễn của nó, để cùng một quá trình xây dựng có thể tạo ra các biểu diễn khác nhau."*

Định nghĩa GoF nhấn mạnh phần "cùng quy trình, nhiều biểu diễn" (có **Director**). Trong code backend hiện đại, Builder được dùng chủ yếu cho mục đích thực dụng hơn (Joshua Bloch, *Effective Java* Item 2):

1. **Đọc rõ:** mỗi giá trị đi kèm tên (`.MinPrice(100_000)`), không phải đếm vị trí tham số.
2. **Tham số tùy chọn:** chỉ đặt những gì cần, phần còn lại có mặc định.
3. **Kiểm tra hợp lệ tập trung:** `Build()` kiểm tra ràng buộc **giữa các trường** (`MinPrice <= MaxPrice`) trước khi tạo object.
4. **Object bất biến:** builder thì thay đổi được, còn object tạo ra thì bất biến.

Mùi code dẫn tới Builder là **telescoping constructor**:

```java
new Order(customerId);
new Order(customerId, items);
new Order(customerId, items, address);
new Order(customerId, items, address, voucher);
new Order(customerId, items, address, voucher, note, giftWrap, ...);   // 😵
```

### Cấu trúc

```mermaid
classDiagram
    class BookSearchQuery {
        +Keyword
        +Category
        +MinPrice
        +MaxPrice
        +InStockOnly
        +SortBy
        +Page
    }
    class Builder {
        -keyword
        -minPrice
        -...
        +Keyword(string) Builder
        +PriceBetween(min, max) Builder
        +InStockOnly() Builder
        +Build() BookSearchQuery
    }
    class Director {
        +BestSellersUnder(price, builder)
    }
    Builder ..> BookSearchQuery : Build()
    Director --> Builder : gọi các bước
```

| Thành phần | Vai trò |
|---|---|
| Product | Object cần tạo, thường bất biến (`BookSearchQuery`) |
| Builder | Giữ trạng thái tạm, có các method **fluent** trả về chính nó, và `Build()` kiểm tra rồi tạo Product |
| Director (tùy chọn) | Biết **trình tự** gọi các bước để tạo một cấu hình hay dùng; trong backend thường là một static method/preset |

### Ví dụ tối giản

**C#**

```csharp
public enum BookSort { Relevance, PriceAsc, PriceDesc, Newest }

public sealed record BookSearchQuery
{
    public string? Keyword { get; init; }
    public string? Category { get; init; }
    public decimal? MinPrice { get; init; }
    public decimal? MaxPrice { get; init; }
    public bool InStockOnly { get; init; }
    public BookSort Sort { get; init; } = BookSort.Relevance;
    public int Page { get; init; } = 1;
    public int PageSize { get; init; } = 20;

    private BookSearchQuery() { }                       // chỉ Builder tạo được
    public static Builder Create() => new();

    public sealed class Builder
    {
        private string? _keyword, _category;
        private decimal? _min, _max;
        private bool _inStock;
        private BookSort _sort = BookSort.Relevance;
        private int _page = 1, _pageSize = 20;

        public Builder Keyword(string keyword) { _keyword = keyword.Trim(); return this; }
        public Builder Category(string category) { _category = category; return this; }
        public Builder PriceBetween(decimal? min, decimal? max) { _min = min; _max = max; return this; }
        public Builder InStockOnly() { _inStock = true; return this; }
        public Builder SortBy(BookSort sort) { _sort = sort; return this; }
        public Builder Page(int page, int size = 20) { _page = page; _pageSize = size; return this; }

        public BookSearchQuery Build()
        {
            if (_min > _max) throw new ArgumentException("MinPrice phải <= MaxPrice");
            if (_page < 1) throw new ArgumentOutOfRangeException(nameof(_page));
            if (_pageSize is < 1 or > 100) throw new ArgumentOutOfRangeException(nameof(_pageSize), "1..100");

            return new BookSearchQuery
            {
                Keyword = string.IsNullOrWhiteSpace(_keyword) ? null : _keyword,
                Category = _category, MinPrice = _min, MaxPrice = _max,
                InStockOnly = _inStock, Sort = _sort, Page = _page, PageSize = _pageSize
            };
        }
    }
}

// Dùng: đọc như một câu
var query = BookSearchQuery.Create()
    .Keyword("clean code")
    .PriceBetween(100_000, 300_000)
    .InStockOnly()
    .SortBy(BookSort.PriceAsc)
    .Build();
```

**Java**

```java
public enum BookSort { RELEVANCE, PRICE_ASC, PRICE_DESC, NEWEST }

public record BookSearchQuery(String keyword, String category, BigDecimal minPrice, BigDecimal maxPrice,
                              boolean inStockOnly, BookSort sort, int page, int pageSize) {

    public static Builder builder() { return new Builder(); }

    public static final class Builder {
        private String keyword, category;
        private BigDecimal minPrice, maxPrice;
        private boolean inStockOnly;
        private BookSort sort = BookSort.RELEVANCE;
        private int page = 1, pageSize = 20;

        private Builder() {}

        public Builder keyword(String keyword) { this.keyword = keyword.strip(); return this; }
        public Builder category(String category) { this.category = category; return this; }
        public Builder priceBetween(BigDecimal min, BigDecimal max) { this.minPrice = min; this.maxPrice = max; return this; }
        public Builder inStockOnly() { this.inStockOnly = true; return this; }
        public Builder sortBy(BookSort sort) { this.sort = Objects.requireNonNull(sort); return this; }
        public Builder page(int page, int size) { this.page = page; this.pageSize = size; return this; }

        public BookSearchQuery build() {
            if (minPrice != null && maxPrice != null && minPrice.compareTo(maxPrice) > 0)
                throw new IllegalArgumentException("minPrice phải <= maxPrice");
            if (page < 1) throw new IllegalArgumentException("page >= 1");
            if (pageSize < 1 || pageSize > 100) throw new IllegalArgumentException("pageSize 1..100");
            var kw = keyword == null || keyword.isBlank() ? null : keyword;
            return new BookSearchQuery(kw, category, minPrice, maxPrice, inStockOnly, sort, page, pageSize);
        }
    }
}

var query = BookSearchQuery.builder()
        .keyword("clean code")
        .priceBetween(new BigDecimal("100000"), new BigDecimal("300000"))
        .inStockOnly()
        .sortBy(BookSort.PRICE_ASC)
        .build();
```

> 💡 `Build()` là nơi duy nhất kiểm tra ràng buộc **giữa các trường**. Setter từng trường không làm được việc này, vì lúc gọi `MinPrice` chưa biết `MaxPrice`.

### Các biến thể

**1. C#: không cần class Builder, dùng object initializer + `required` + `init`.** C# có sẵn cú pháp "đặt tham số theo tên", nên với object đơn giản thì Builder thủ công là thừa:

```csharp
public sealed record CreateOrderCommand
{
    public required Guid CustomerId { get; init; }
    public required IReadOnlyList<OrderLine> Lines { get; init; }
    public string? VoucherCode { get; init; }
    public string? Note { get; init; }
    public bool GiftWrap { get; init; }
}

var cmd = new CreateOrderCommand
{
    CustomerId = customerId,
    Lines = [new OrderLine(bookId, 2)],
    GiftWrap = true,
};   // thiếu CustomerId hoặc Lines → lỗi biên dịch CS9035
```

Còn **named arguments** cho method: `Search(keyword: "java", inStockOnly: true)` cũng giải quyết vấn đề "đếm vị trí". Nhược điểm của cả hai cách: không có chỗ kiểm tra ràng buộc giữa các trường lúc tạo (phải tự gọi `Validate()` hoặc dùng FluentValidation).

**2. Java: Lombok `@Builder`.** Java không có named arguments, nên Builder phổ biến hơn hẳn bên C#. Lombok sinh code builder:

```java
@Builder(toBuilder = true)
public record CreateOrderCommand(
        @NonNull UUID customerId,
        @Singular List<OrderLine> lines,          // .line(x).line(y) hoặc .lines(list)
        String voucherCode,
        String note,
        boolean giftWrap) {}

var cmd = CreateOrderCommand.builder()
        .customerId(customerId)
        .line(new OrderLine(bookId, 2))
        .giftWrap(true)
        .build();
```

Lombok `@Builder` **không** kiểm tra ràng buộc nghiệp vụ (ngoài `@NonNull`). Cần kiểm tra thì đặt trong compact constructor của record, vì `build()` gọi constructor.

**3. "Wither" / sao chép có sửa đổi:** C# record `with`, Lombok `toBuilder()` / `@With`.

```csharp
var page2 = query with { Page = 2 };   // object mới, query cũ giữ nguyên
```

```java
var page2 = cmd.toBuilder().note("Giao giờ hành chính").build();
```

**4. Step builder (builder có thứ tự bắt buộc):** mỗi bước trả về một interface khác nhau, nên trình biên dịch ép gọi đủ trường bắt buộc theo thứ tự. Mạnh nhưng nhiều code; chỉ đáng dùng cho API thư viện công khai.

```java
Shipment.from(warehouse)      // trả FromStep
        .to(address)          // trả ToStep
        .weight(1200)         // trả OptionalStep
        .insured()
        .build();
```

**5. Director:** preset hay dùng, gom vào một chỗ.

```csharp
public static class BookQueries
{
    public static BookSearchQuery.Builder CheapInStock(decimal maxPrice) =>
        BookSearchQuery.Create().PriceBetween(null, maxPrice).InStockOnly().SortBy(BookSort.PriceAsc);
}

var q = BookQueries.CheapInStock(100_000).Category("thieu-nhi").Build();
```

---

## 🛒 Áp dụng vào dự án

### Code "trước": mùi code

**C#**

```csharp
public Task<PagedResult<BookDto>> SearchAsync(
    string? keyword, string? category, string? author,
    decimal? minPrice, decimal? maxPrice,
    int? yearFrom, int? yearTo,
    bool inStockOnly, string? sort, bool desc,
    int page, int pageSize = 20) { /* 12 tham số */ }

// Gọi: ai đọc nổi?
await books.SearchAsync("java", null, null, 300_000, 100_000, null, null, true, "price", false, 1);
//                                           ^^^^^^^  ^^^^^^^ đảo min/max: vẫn biên dịch, kết quả rỗng
```

**Java**

```java
public Page<BookDto> search(String keyword, String category, String author,
                            BigDecimal minPrice, BigDecimal maxPrice,
                            Integer yearFrom, Integer yearTo,
                            boolean inStockOnly, String sort, boolean desc,
                            int page, int pageSize) { /* ... */ }

books.search("java", null, null, null, null, null, null, true, "price", false, 0, 20);
```

Mùi code:
- Quá nhiều tham số, nhiều tham số **cùng kiểu** đứng cạnh nhau (`decimal?, decimal?`, `int?, int?`, `bool, ... bool`): đổi chỗ không bị phát hiện.
- `null, null, null` làm nhiễu; boolean trần (`true, false`) không nói lên ý nghĩa.
- Thêm một bộ lọc = sửa chữ ký hàm + mọi chỗ gọi.
- Kiểm tra hợp lệ (min <= max, pageSize <= 100) bị rải ở controller, service, hoặc không có.

### Refactor bằng pattern

Gom tham số thành **object query** được tạo bằng Builder (Introduce Parameter Object + Builder). Repository nhận object đó và **dựng câu truy vấn từng bước**: bản thân `IQueryable` / Spring Data `Specification` cũng là builder.

**C# (EF Core)**

```csharp
public interface IBookRepository
{
    Task<PagedResult<BookDto>> SearchAsync(BookSearchQuery q, CancellationToken ct);
}

public sealed class BookRepository(BookstoreDb db) : IBookRepository
{
    public async Task<PagedResult<BookDto>> SearchAsync(BookSearchQuery q, CancellationToken ct)
    {
        IQueryable<Book> books = db.Books.AsNoTracking();

        // Dựng query từng bước: chỉ thêm điều kiện khi có giá trị
        if (q.Keyword is not null)  books = books.Where(b => EF.Functions.ILike(b.Title, $"%{q.Keyword}%"));
        if (q.Category is not null) books = books.Where(b => b.Category.Slug == q.Category);
        if (q.MinPrice is not null) books = books.Where(b => b.Price >= q.MinPrice);
        if (q.MaxPrice is not null) books = books.Where(b => b.Price <= q.MaxPrice);
        if (q.InStockOnly)          books = books.Where(b => b.Stock > 0);

        books = q.Sort switch
        {
            BookSort.PriceAsc  => books.OrderBy(b => b.Price),
            BookSort.PriceDesc => books.OrderByDescending(b => b.Price),
            BookSort.Newest    => books.OrderByDescending(b => b.PublishedAt),
            _                  => books.OrderBy(b => b.Title),
        };

        var total = await books.CountAsync(ct);
        var items = await books.Skip((q.Page - 1) * q.PageSize).Take(q.PageSize)
            .Select(b => new BookDto(b.Id, b.Title, b.Price)).ToListAsync(ct);
        return new PagedResult<BookDto>(items, total, q.Page, q.PageSize);
    }
}
```

(`EF.Functions.ILike` là của provider Npgsql/PostgreSQL. Xem [ASP.NET Core bài 6](../08-aspnet-core/06-ef-core.md).)

**Java (Spring Data JPA)**

```java
public final class BookSpecs {
    private BookSpecs() {}

    public static Specification<Book> from(BookSearchQuery q) {
        Specification<Book> spec = (root, cq, cb) -> cb.conjunction();   // "luôn đúng"
        if (q.keyword() != null)
            spec = spec.and((root, cq, cb) -> cb.like(cb.lower(root.get("title")), "%" + q.keyword().toLowerCase() + "%"));
        if (q.category() != null)
            spec = spec.and((root, cq, cb) -> cb.equal(root.get("category").get("slug"), q.category()));
        if (q.minPrice() != null)
            spec = spec.and((root, cq, cb) -> cb.greaterThanOrEqualTo(root.get("price"), q.minPrice()));
        if (q.maxPrice() != null)
            spec = spec.and((root, cq, cb) -> cb.lessThanOrEqualTo(root.get("price"), q.maxPrice()));
        if (q.inStockOnly())
            spec = spec.and((root, cq, cb) -> cb.greaterThan(root.get("stock"), 0));
        return spec;
    }

    public static Sort sortOf(BookSort sort) {
        return switch (sort) {
            case PRICE_ASC  -> Sort.by("price").ascending();
            case PRICE_DESC -> Sort.by("price").descending();
            case NEWEST     -> Sort.by("publishedAt").descending();
            case RELEVANCE  -> Sort.by("title");
        };
    }
}

public interface BookRepository extends JpaRepository<Book, Long>, JpaSpecificationExecutor<Book> {}

@Service
public class BookSearchService {
    private final BookRepository repo;
    public BookSearchService(BookRepository repo) { this.repo = repo; }

    public Page<BookDto> search(BookSearchQuery q) {
        var pageable = PageRequest.of(q.page() - 1, q.pageSize(), BookSpecs.sortOf(q.sort()));
        return repo.findAll(BookSpecs.from(q), pageable).map(BookDto::from);
    }
}
```

Thêm bộ lọc "tác giả" bây giờ: thêm một trường vào query + builder, thêm một dòng `if`. Chữ ký `SearchAsync`/`search` không đổi.

### Phiên bản Spring Boot & ASP.NET Core

Ở tầng HTTP, query string đã có tên (`?keyword=java&minPrice=100000`), nên **không cần Builder để nhận request**: framework bind thẳng vào một object. Builder phát huy ở **bên trong** (tạo object hợp lệ, dựng query) và trong **test**.

**ASP.NET Core:** bind query string vào record bằng `[AsParameters]`, rồi chuyển sang `BookSearchQuery` qua builder để kiểm tra hợp lệ.

```csharp
public sealed record BookSearchRequest(
    string? Keyword, string? Category, decimal? MinPrice, decimal? MaxPrice,
    bool InStockOnly = false, BookSort Sort = BookSort.Relevance, int Page = 1, int PageSize = 20)
{
    public BookSearchQuery ToQuery()
    {
        var b = BookSearchQuery.Create()
            .PriceBetween(MinPrice, MaxPrice)
            .SortBy(Sort)
            .Page(Page, PageSize);
        if (Keyword is not null) b.Keyword(Keyword);
        if (Category is not null) b.Category(Category);
        if (InStockOnly) b.InStockOnly();
        return b.Build();   // ném ArgumentException nếu không hợp lệ → middleware đổi thành 400
    }
}

app.MapGet("/books", ([AsParameters] BookSearchRequest req, IBookRepository repo, CancellationToken ct) =>
    repo.SearchAsync(req.ToQuery(), ct));
```

Cách đổi exception thành 400 ProblemDetails ở [ASP.NET Core bài 5](../08-aspnet-core/05-error-handling.md).

**Spring Boot:** `@ModelAttribute` (mặc định với tham số object trong `@GetMapping`) bind query string vào record.

```java
public record BookSearchRequest(String keyword, String category, BigDecimal minPrice, BigDecimal maxPrice,
                                Boolean inStockOnly, BookSort sort, Integer page, Integer pageSize) {
    public BookSearchQuery toQuery() {
        var b = BookSearchQuery.builder()
                .priceBetween(minPrice, maxPrice)
                .sortBy(sort != null ? sort : BookSort.RELEVANCE)
                .page(page != null ? page : 1, pageSize != null ? pageSize : 20);
        if (keyword != null) b.keyword(keyword);
        if (category != null) b.category(category);
        if (Boolean.TRUE.equals(inStockOnly)) b.inStockOnly();
        return b.build();
    }
}

@GetMapping("/books")
public Page<BookDto> search(BookSearchRequest req) {
    return service.search(req.toQuery());
}
```

**Test data builder** là ứng dụng Builder đáng giá nhất trong dự án thật. Test chỉ ghi rõ **điều nó quan tâm**, phần còn lại lấy mặc định hợp lệ:

**C#**

```csharp
public sealed class OrderBuilder
{
    private Guid _customerId = Guid.NewGuid();
    private readonly List<OrderLine> _lines = [new(BookId: Guid.NewGuid(), Quantity: 1, UnitPrice: 100_000m)];
    private OrderStatus _status = OrderStatus.New;
    private string? _voucher;

    public static OrderBuilder AnOrder() => new();

    public OrderBuilder ForCustomer(Guid id) { _customerId = id; return this; }
    public OrderBuilder WithLine(decimal unitPrice, int qty = 1)
    { _lines.Clear(); _lines.Add(new(Guid.NewGuid(), qty, unitPrice)); return this; }
    public OrderBuilder Paid() { _status = OrderStatus.Paid; return this; }
    public OrderBuilder WithVoucher(string code) { _voucher = code; return this; }

    public Order Build() => new(_customerId, _lines, _status, _voucher);
}

[Fact]
public void Paid_order_cannot_change_voucher()
{
    var order = OrderBuilder.AnOrder().Paid().Build();       // chỉ nói điều test cần
    Assert.Throws<InvalidOperationException>(() => order.ApplyVoucher("SALE10"));
}
```

**Java**

```java
public final class OrderBuilder {
    private UUID customerId = UUID.randomUUID();
    private List<OrderLine> lines = List.of(new OrderLine(UUID.randomUUID(), 1, new BigDecimal("100000")));
    private OrderStatus status = OrderStatus.NEW;
    private String voucher;

    public static OrderBuilder anOrder() { return new OrderBuilder(); }

    public OrderBuilder forCustomer(UUID id) { this.customerId = id; return this; }
    public OrderBuilder withLine(BigDecimal unitPrice, int qty) { this.lines = List.of(new OrderLine(UUID.randomUUID(), qty, unitPrice)); return this; }
    public OrderBuilder paid() { this.status = OrderStatus.PAID; return this; }
    public OrderBuilder withVoucher(String code) { this.voucher = code; return this; }

    public Order build() { return new Order(customerId, lines, status, voucher); }
}

@Test
void paidOrderCannotChangeVoucher() {
    var order = OrderBuilder.anOrder().paid().build();
    assertThrows(IllegalStateException.class, () -> order.applyVoucher("SALE10"));
}
```

Khi `Order` thêm trường bắt buộc mới, chỉ phải sửa **một** chỗ (builder), không phải hàng trăm test.

> ☕ **So với Java:** bên Java, Builder gần như là cách duy nhất để có "tham số có tên", nên Lombok `@Builder` có mặt ở hầu hết dự án Spring. Bên C#, object initializer, `required`, `init`, named arguments và `with` đã che phần lớn nhu cầu; Builder thủ công chỉ đáng viết khi cần **kiểm tra ràng buộc giữa các trường**, **API fluent dựng từng bước**, hoặc **test data builder**.

---

## 🔍 Gặp ở đâu trong JDK/Spring & .NET

| Nền tảng | Ví dụ | Ghi chú |
|---|---|---|
| JDK | `StringBuilder` | Dựng chuỗi từng bước, `toString()` là `Build()` |
| JDK | `HttpRequest.newBuilder().uri(...).header(...).GET().build()` | Builder kinh điển, object tạo ra bất biến |
| JDK | `Stream.builder()`, `Locale.Builder` | |
| Spring | `UriComponentsBuilder`, `ResponseEntity.ok().header(...).body(...)` | |
| Spring | `RestClient.builder()`, `WebClient.builder()`, `MockMvcRequestBuilders` | |
| Spring | `Specification.and(...)` | Dựng query từng bước |
| .NET | `StringBuilder`, `UriBuilder` | |
| .NET | `WebApplication.CreateBuilder(args)` → `builder.Build()` | Builder cấu hình cả ứng dụng |
| .NET | `SqlConnectionStringBuilder`, `NpgsqlConnectionStringBuilder` | Dựng connection string an toàn, không nối chuỗi |
| .NET | `IQueryable<T>` + LINQ | Mỗi `.Where()` thêm một bước, `ToListAsync()` mới thực thi |
| .NET | `ImmutableList<T>.CreateBuilder()` | Builder cho collection bất biến |

---

## ⚖️ Khi nào dùng / Khi nào KHÔNG dùng

**Dùng khi:**
- Object có **nhiều tham số tùy chọn** (khoảng từ 4–5 trở lên), nhất là nhiều tham số cùng kiểu.
- Cần **kiểm tra ràng buộc giữa các trường** trước khi object tồn tại.
- Object **bất biến** nhưng phải dựng qua nhiều bước (query, request HTTP, cấu hình).
- **Test data:** gần như luôn đáng dùng cho các entity chính.
- Java: bất cứ khi nào cần "tham số có tên" (Lombok `@Builder`).

**KHÔNG dùng khi:**
- Object có 2–3 trường bắt buộc: constructor / record là đủ.
- C#: object initializer + `required` + `init` đã đủ và không cần kiểm tra chéo giữa các trường.
- DTO bind từ HTTP/JSON: framework đã bind theo tên, Builder chỉ thêm code thừa.
- Entity JPA/EF Core có vòng đời và hành vi nghiệp vụ: dùng constructor/static factory thể hiện **ý định nghiệp vụ** (`Order.Place(customer, lines)`) thay vì builder cho phép đặt mọi trường tùy ý (`.status(PAID)` khi chưa thanh toán).

---

## 🔄 So sánh với pattern dễ nhầm

| | Builder | Factory Method / Abstract Factory |
|---|---|---|
| Câu hỏi | "Lắp object **thế nào**?" | "Tạo class **nào**?" |
| Số bước | Nhiều bước, client điều khiển | Một lời gọi |
| Kết quả | Thường **một** class cụ thể, nhiều cấu hình | Một trong nhiều class cùng interface |

- **Prototype** ([bài 5](05-prototype.md)): tạo object mới bằng cách sao chép rồi sửa; `with` / `toBuilder()` là giao điểm của hai pattern.
- **Fluent interface** không đồng nghĩa với Builder: LINQ, `Stream` là fluent nhưng xử lý dữ liệu, không lắp object. Builder thường dùng fluent interface làm cú pháp.
- **Parameter Object** (refactoring của Fowler): gom tham số thành một object; Builder là cách tạo object đó cho dễ đọc.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Vì sao sai | Cách đúng |
|---|---|---|
| `Build()` không kiểm tra gì | Builder chỉ còn là cú pháp, object không hợp lệ vẫn được tạo | Kiểm tra ràng buộc trong `Build()` hoặc constructor của product |
| Product có setter public | Builder dựng xong, ai đó sửa lại; mất tính bất biến | Product dùng `init` / `final` / record |
| Tái sử dụng một instance builder cho nhiều object | Trạng thái lần trước rò sang lần sau (list `_lines` dùng chung) | Mỗi object một builder mới; `Build()` sao chép collection |
| Lombok `@Builder` trên entity JPA | Cần no-args constructor, dễ tạo entity sai trạng thái | Builder cho DTO/command; entity dùng constructor/factory nghiệp vụ |
| Lombok `@Builder` bỏ qua giá trị khởi tạo của field | Field có `= 20` vẫn thành `0` khi không gọi setter | Thêm `@Builder.Default` |
| Builder cho class 2 trường | Thêm code, không thêm giá trị | Constructor / record |
| Test data builder sinh dữ liệu ngẫu nhiên không cố định | Test flaky khó tái hiện | Giá trị mặc định cố định, hoặc seed cố định |

**Best practices:**
- Trường bắt buộc đưa vào tham số của `Create(...)`/`builder(...)`, trường tùy chọn mới đặt bằng method fluent.
- Đặt tên method theo **ý nghĩa nghiệp vụ** (`InStockOnly()`, `Paid()`, `PriceBetween(a, b)`) thay vì chỉ lặp tên trường.
- Collection trong product phải là bản sao bất biến (`List.copyOf`, `ToArray()`/`AsReadOnly()`).

---

## 💼 Câu hỏi phỏng vấn

**1. Builder giải quyết vấn đề gì so với constructor nhiều tham số?**
<details><summary>Đáp án</summary>

Telescoping constructor: nhiều overload, khó đọc, dễ đổi chỗ nhầm các tham số cùng kiểu. Builder cho phép đặt giá trị theo tên, bỏ qua tham số tùy chọn, kiểm tra ràng buộc giữa các trường tập trung ở `build()`, và tạo object bất biến. JavaBeans (constructor rỗng + setter) cũng đọc rõ nhưng object có thể ở trạng thái dở dang và không bất biến.
</details>

**2. Trong C# có cần Builder không, khi đã có object initializer?**
<details><summary>Đáp án</summary>

Ít cần hơn Java. Object initializer + `required` + `init` + named arguments + `with` cho phép tạo object bất biến với tham số có tên, và trình biên dịch ép trường bắt buộc. Builder vẫn đáng dùng khi: cần kiểm tra ràng buộc giữa các trường lúc tạo, cần API fluent dựng từng bước (query, cấu hình), hoặc viết test data builder có giá trị mặc định hợp lệ.
</details>

**3. Builder khác Factory thế nào?**
<details><summary>Đáp án</summary>

Factory trả lời "tạo class nào", thường một lời gọi, trả về một trong nhiều implementation. Builder trả lời "lắp object thế nào", qua nhiều bước do client điều khiển, thường tạo một class cụ thể với nhiều cấu hình khác nhau.
</details>

**4. Test data builder là gì, vì sao hữu ích?**
<details><summary>Đáp án</summary>

Builder dành cho test, có sẵn giá trị mặc định hợp lệ cho mọi trường. Mỗi test chỉ ghi rõ những gì nó quan tâm (`anOrder().paid().build()`), nên test ngắn, ý định rõ, và khi domain thêm trường bắt buộc chỉ cần sửa builder thay vì mọi test.
</details>

**5. Lưu ý gì khi dùng Lombok `@Builder`?**
<details><summary>Đáp án</summary>

Giá trị khởi tạo field bị bỏ qua nếu không có `@Builder.Default`; `@Builder` không kiểm tra ràng buộc nghiệp vụ (đặt kiểm tra trong constructor/compact constructor); dùng `@Singular` cho collection; `toBuilder = true` để sao chép có sửa đổi; tránh dùng trên entity JPA vì cho phép tạo entity ở trạng thái tùy ý và xung đột với yêu cầu no-args constructor.
</details>

**6. Kể vài Builder trong framework bạn dùng.**
<details><summary>Đáp án</summary>

Java: `StringBuilder`, `HttpRequest.newBuilder()`, `UriComponentsBuilder`, `RestClient.builder()`, `ResponseEntity.ok().body()`, `MockMvcRequestBuilders`. .NET: `StringBuilder`, `UriBuilder`, `WebApplication.CreateBuilder`, `SqlConnectionStringBuilder`, `ImmutableList.CreateBuilder()`, và `IQueryable` dựng query từng bước.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Viết Builder cho `ShippingAddress` (người nhận, SĐT, tỉnh, quận, phường, địa chỉ chi tiết, ghi chú) với kiểm tra: SĐT 10 số, bắt buộc có tỉnh và địa chỉ chi tiết. Làm cả C# và Java.
2. Viết lại `ShippingAddress` bên C# bằng record + `required` + `init`, không có Builder. So sánh: kiểm tra hợp lệ đặt ở đâu?

**Trung bình**
3. Thêm bộ lọc `Author` và `YearFrom`/`YearTo` vào `BookSearchQuery`, kiểm tra `YearFrom <= YearTo`, rồi cập nhật cả repository EF Core và `Specification`.
4. Viết `OrderBuilder` cho test và dùng nó viết lại ít nhất 3 test có sẵn trong project. Đếm số dòng trước/sau.

**Nâng cao**
5. Viết step builder bên Java cho `Shipment` sao cho thiếu `from` hoặc `to` là **lỗi biên dịch**. Làm tương tự bên C# và so sánh với cách dùng `required`.
6. Viết `EmailMessageBuilder` (to, cc, subject, body HTML hoặc text, đính kèm) mà `Build()` từ chối email không có người nhận và tự sinh phần text từ HTML nếu thiếu. Dùng nó trong service gửi mail ở [ASP.NET Core bài 12](../08-aspnet-core/12-files-email.md) / [Spring bài 11](../02-spring-boot/11-mail-notification.md).

---

## 🔗 Tài liệu tham khảo

- Gamma, Helm, Johnson, Vlissides: *Design Patterns* (1994), chương Builder
- Joshua Bloch: *Effective Java* (3rd ed.), Item 2 "Consider a builder when faced with many constructor parameters"
- Nat Pryce: *Test Data Builders* (bài viết gốc về test data builder)
- [Refactoring.Guru: Builder](https://refactoring.guru/design-patterns/builder)
- [Microsoft Learn: required modifier](https://learn.microsoft.com/dotnet/csharp/language-reference/keywords/required), [`with` expression](https://learn.microsoft.com/dotnet/csharp/language-reference/operators/with-expression)
- [Project Lombok: @Builder](https://projectlombok.org/features/Builder)
- [Spring Data JPA: Specifications](https://docs.spring.io/spring-data/jpa/reference/jpa/specifications.html)
- Liên quan trong repo: [Factory Method](02-factory-method.md) · [Prototype](05-prototype.md) · [ASP.NET Core bài 6: EF Core](../08-aspnet-core/06-ef-core.md) · [Spring Data JPA](../02-spring-boot/06-spring-data-jpa.md)
