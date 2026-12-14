# Bài 8: Composite

> Chuyên đề: Design Pattern · [← Bài trước](07-bridge.md) · [Roadmap](ROADMAP.md) · [Bài sau →](09-decorator.md)

> **Bối cảnh:** Bookstore bắt đầu bán **combo**: "Bộ Harry Potter 7 tập" giảm 15%, rồi "Combo lập trình" gồm *Clean Code*, *Refactoring* và **cả bộ** "Design Patterns kinh điển" (bản thân nó là một combo 2 cuốn). Code tính giá giỏ hàng có `if (item is Book) ... else if (item is Bundle) foreach ...`, và combo lồng combo thì cần thêm một vòng `foreach` nữa. Tương tự với **cây thể loại**: Sách → Công nghệ → Lập trình → .NET. Composite cho phép **đối xử với một phần tử đơn lẻ và một nhóm phần tử theo cùng một cách**, dù nhóm lồng nhau bao nhiêu cấp.

## 🎯 Mục tiêu

- Nhận ra cấu trúc **cây phần–toàn thể** (part-whole) và mùi code `if (x is Group) foreach ...` lặp lại.
- Cài Composite cho combo sách (tính giá, kiểm tồn kho) và cây thể loại.
- Lưu và đọc cây trong DB bằng EF Core và JPA; biết các cách tránh N+1 khi nạp cây.
- So sánh Composite cổ điển với `sealed` + `switch` pattern matching.

## 🧰 Chuẩn bị

- Interface, đa hình, đệ quy: [C# OOP](../07-csharp-core/03-oop.md), [Java OOP](../01-java-core/02-oop.md).
- Pattern matching: [C# bài 11](../07-csharp-core/11-nullable-pattern-matching.md).
- Quan hệ tự tham chiếu trong ORM: [EF Core](../08-aspnet-core/06-ef-core.md), [Spring Data JPA](../02-spring-boot/06-spring-data-jpa.md).

---

## 📚 Lý thuyết

### Vấn đề & ý tưởng

GoF: *"Kết hợp các object thành cấu trúc cây để biểu diễn quan hệ phần–toàn thể. Composite cho phép client đối xử với object đơn lẻ và tổ hợp object một cách thống nhất."*

```
 Combo lập trình (giảm 10%)                    ← Composite
 ├── Clean Code              250.000đ          ← Leaf
 ├── Refactoring             320.000đ          ← Leaf
 └── Design Patterns kinh điển (giảm 5%)       ← Composite (lồng)
     ├── GoF Design Patterns 450.000đ          ← Leaf
     └── Head First DP       380.000đ          ← Leaf
```

Client chỉ gọi `item.Price()`. Nếu `item` là sách, trả giá sách. Nếu là combo, combo **tự** cộng giá các phần tử con (mỗi phần tử con lại tự tính theo cách của nó) rồi trừ giảm giá. Đệ quy nằm **bên trong** cấu trúc, không nằm ở client.

### Cấu trúc

```mermaid
classDiagram
    class IProduct {
        <<interface>>
        +Name
        +Price() decimal
        +IsAvailable(stock) bool
    }
    class Book {
        +Price() decimal
    }
    class Bundle {
        -children: List~IProduct~
        +Add(IProduct)
        +Price() decimal
    }
    IProduct <|.. Book
    IProduct <|.. Bundle
    Bundle o--> "1..*" IProduct : children
```

| Thành phần | Vai trò | Trong ví dụ |
|---|---|---|
| Component | Interface chung cho cả lá và nhóm | `IProduct` |
| Leaf | Phần tử không có con, làm việc thật | `Book` |
| Composite | Chứa danh sách Component con, **ủy quyền** cho con rồi tổng hợp kết quả | `Bundle` |
| Client | Chỉ làm việc với Component | Giỏ hàng, trang chi tiết sản phẩm |

### Ví dụ tối giản

**C#**

```csharp
public interface IProduct
{
    string Name { get; }
    decimal Price();
    bool IsAvailable(IReadOnlyDictionary<string, int> stock);
    IEnumerable<Book> Books();          // trải phẳng ra các cuốn sách thật
}

public sealed record Book(string Isbn, string Name, decimal UnitPrice) : IProduct
{
    public decimal Price() => UnitPrice;
    public bool IsAvailable(IReadOnlyDictionary<string, int> stock) => stock.GetValueOrDefault(Isbn) > 0;
    public IEnumerable<Book> Books() { yield return this; }
}

public sealed class Bundle(string name, decimal percentOff) : IProduct
{
    private readonly List<IProduct> _children = [];

    public string Name => name;
    public IReadOnlyList<IProduct> Children => _children;

    public Bundle Add(IProduct item) { _children.Add(item); return this; }

    public decimal Price() =>
        decimal.Round(_children.Sum(c => c.Price()) * (1 - percentOff / 100m), 0);

    public bool IsAvailable(IReadOnlyDictionary<string, int> stock) =>
        _children.All(c => c.IsAvailable(stock));        // combo còn hàng khi MỌI phần tử còn hàng

    public IEnumerable<Book> Books() => _children.SelectMany(c => c.Books());
}

// Dùng
var dp = new Bundle("Design Patterns kinh điển", 5)
    .Add(new Book("9780201633610", "GoF Design Patterns", 450_000))
    .Add(new Book("9781492078005", "Head First DP", 380_000));

var combo = new Bundle("Combo lập trình", 10)
    .Add(new Book("9780132350884", "Clean Code", 250_000))
    .Add(new Book("9780134757599", "Refactoring", 320_000))
    .Add(dp);

Console.WriteLine(combo.Price());                     // (250k + 320k + 788.500) × 0.9 = 1.222.650
Console.WriteLine(combo.Books().Count());             // 4
```

**Java**

```java
public interface Product {
    String name();
    BigDecimal price();
    boolean isAvailable(Map<String, Integer> stock);
    Stream<Book> books();
}

public record Book(String isbn, String name, BigDecimal unitPrice) implements Product {
    public BigDecimal price() { return unitPrice; }
    public boolean isAvailable(Map<String, Integer> stock) { return stock.getOrDefault(isbn, 0) > 0; }
    public Stream<Book> books() { return Stream.of(this); }
}

public final class Bundle implements Product {
    private final String name;
    private final BigDecimal percentOff;
    private final List<Product> children = new ArrayList<>();

    public Bundle(String name, BigDecimal percentOff) { this.name = name; this.percentOff = percentOff; }

    public Bundle add(Product item) { children.add(item); return this; }
    public List<Product> children() { return List.copyOf(children); }

    public String name() { return name; }

    public BigDecimal price() {
        var sum = children.stream().map(Product::price).reduce(BigDecimal.ZERO, BigDecimal::add);
        var factor = BigDecimal.ONE.subtract(percentOff.movePointLeft(2));
        return sum.multiply(factor).setScale(0, RoundingMode.HALF_EVEN);
    }

    public boolean isAvailable(Map<String, Integer> stock) {
        return children.stream().allMatch(c -> c.isAvailable(stock));
    }

    public Stream<Book> books() { return children.stream().flatMap(Product::books); }
}
```

> 💡 Mọi thao tác "tổng hợp" của Composite đều theo một khuôn: **hỏi từng con, rồi gộp kết quả** (`Sum`, `All`, `SelectMany`, `Max`). Nhận ra khuôn này thì viết thêm thao tác mới rất nhanh.

### Các biến thể

**1. Transparent vs Safe Composite.** `Add`/`Remove` đặt ở đâu?

| | Transparent | Safe |
|---|---|---|
| `Add()` khai báo ở | Component (`IProduct`) | Chỉ Composite (`Bundle`) |
| Client | Không cần phân biệt lá/nhóm | Phải biết là `Bundle` mới gọi `Add` |
| Nhược điểm | `Book.Add()` vô nghĩa, phải ném lỗi → vi phạm LSP | Mất một chút "thống nhất" |

Ví dụ trên dùng **Safe**, và đó là lựa chọn nên dùng trong code nghiệp vụ. GoF chọn Transparent vì thời đó ưu tiên tính thống nhất cho UI toolkit.

**2. Composite với `sealed` + pattern matching.** Nếu cây chỉ có vài loại nút **cố định** và các thao tác thường được thêm mới, đặt logic ra ngoài bằng `switch` có thể gọn hơn (đây là ý tưởng của Visitor, [bài 23](23-visitor.md)):

**C#**

```csharp
public abstract record Item;
public sealed record BookItem(string Isbn, decimal Price) : Item;
public sealed record BundleItem(decimal PercentOff, IReadOnlyList<Item> Children) : Item;

static decimal PriceOf(Item item) => item switch
{
    BookItem b   => b.Price,
    BundleItem g => decimal.Round(g.Children.Sum(PriceOf) * (1 - g.PercentOff / 100m), 0),
    _ => throw new UnreachableException()
};
```

**Java**

```java
public sealed interface Item permits BookItem, BundleItem {}
public record BookItem(String isbn, BigDecimal price) implements Item {}
public record BundleItem(BigDecimal percentOff, List<Item> children) implements Item {}

static BigDecimal priceOf(Item item) {
    return switch (item) {                     // sealed: không cần default
        case BookItem b -> b.price();
        case BundleItem g -> g.children().stream().map(Main::priceOf).reduce(BigDecimal.ZERO, BigDecimal::add)
                .multiply(BigDecimal.ONE.subtract(g.percentOff().movePointLeft(2)))
                .setScale(0, RoundingMode.HALF_EVEN);
    };
}
```

> ☕ **So với Java:** Java 21 kiểm tra **đủ case** với `sealed interface`, nên thêm loại nút mới là lỗi biên dịch ở mọi `switch`. C# chưa có `sealed` hierarchy kiểu này cho record (C# 14 vẫn chưa có discriminated union), nên cần nhánh `_` và chỉ được cảnh báo khi thiếu case với enum, không phải với kiểu.

**3. Nút có tham chiếu cha (`Parent`).** Cây thể loại cần đi **lên** (breadcrumb "Sách > Công nghệ > Lập trình"), nên mỗi nút giữ `Parent`. Hữu ích nhưng phải giữ hai chiều đồng bộ khi di chuyển nút.

---

## 🛒 Áp dụng vào dự án

### Code "trước": mùi code

**C#**

```csharp
public decimal CartTotal(IEnumerable<CartLine> lines)
{
    decimal total = 0;
    foreach (var line in lines)
    {
        if (line.Book is not null)
            total += line.Book.Price * line.Quantity;
        else if (line.Bundle is not null)
        {
            decimal sub = 0;
            foreach (var b in line.Bundle.Books) sub += b.Price;
            foreach (var inner in line.Bundle.InnerBundles)            // combo lồng 1 cấp
            {
                decimal innerSub = 0;
                foreach (var b in inner.Books) innerSub += b.Price;
                sub += innerSub * (1 - inner.PercentOff / 100m);
            }                                                          // lồng 2 cấp? viết thêm vòng nữa...
            total += sub * (1 - line.Bundle.PercentOff / 100m) * line.Quantity;
        }
    }
    return total;
}
```

**Java**

```java
public BigDecimal cartTotal(List<CartLine> lines) {
    var total = BigDecimal.ZERO;
    for (var line : lines) {
        if (line.book() != null) {
            total = total.add(line.book().price().multiply(BigDecimal.valueOf(line.quantity())));
        } else if (line.bundle() != null) {
            var sub = line.bundle().books().stream().map(Book::price).reduce(BigDecimal.ZERO, BigDecimal::add);
            for (var inner : line.bundle().innerBundles()) { /* lặp lại logic... */ }
            // ...
        }
    }
    return total;
}
```

Mùi code:
- `CartLine` có hai field loại trừ nhau (`Book` hoặc `Bundle`), luôn phải kiểm tra `null`.
- Logic "tính giá combo" **lặp** ở mỗi cấp lồng, và chỉ chạy đúng tới độ sâu được viết sẵn.
- Logic tương tự (kiểm tồn kho, trừ kho khi đặt hàng, đếm số cuốn) lại phải viết các vòng lồng nhau y hệt ở chỗ khác.

### Refactor bằng pattern

Dòng giỏ hàng chỉ trỏ tới **một** `IProduct`. Mọi thao tác đi qua interface.

**C#**

```csharp
public sealed record CartLine(IProduct Product, int Quantity)
{
    public decimal Subtotal => Product.Price() * Quantity;
}

public sealed class Cart
{
    private readonly List<CartLine> _lines = [];
    public void Add(IProduct product, int qty = 1) => _lines.Add(new(product, qty));

    public decimal Total => _lines.Sum(l => l.Subtotal);

    public bool CanCheckout(IReadOnlyDictionary<string, int> stock) => _lines.All(l => l.Product.IsAvailable(stock));

    // Trừ kho: trải phẳng combo thành từng cuốn
    public IReadOnlyDictionary<string, int> RequiredStock() =>
        _lines.SelectMany(l => l.Product.Books().Select(b => (b.Isbn, l.Quantity)))
              .GroupBy(x => x.Isbn)
              .ToDictionary(g => g.Key, g => g.Sum(x => x.Quantity));
}
```

**Java**

```java
public record CartLine(Product product, int quantity) {
    public BigDecimal subtotal() { return product.price().multiply(BigDecimal.valueOf(quantity)); }
}

public final class Cart {
    private final List<CartLine> lines = new ArrayList<>();

    public void add(Product product, int qty) { lines.add(new CartLine(product, qty)); }

    public BigDecimal total() {
        return lines.stream().map(CartLine::subtotal).reduce(BigDecimal.ZERO, BigDecimal::add);
    }

    public boolean canCheckout(Map<String, Integer> stock) {
        return lines.stream().allMatch(l -> l.product().isAvailable(stock));
    }

    public Map<String, Integer> requiredStock() {
        return lines.stream()
                .flatMap(l -> l.product().books().map(b -> Map.entry(b.isbn(), l.quantity())))
                .collect(Collectors.groupingBy(Map.Entry::getKey, Collectors.summingInt(Map.Entry::getValue)));
    }
}
```

Combo lồng bao nhiêu cấp cũng chạy đúng. Thêm loại sản phẩm mới (ví dụ `GiftCard`) chỉ cần implement `IProduct`.

**Cây thể loại**: cùng ý tưởng, phổ biến nhất trong backend.

**C#**

```csharp
public class Category
{
    public int Id { get; private set; }
    public string Name { get; private set; } = default!;
    public string Slug { get; private set; } = default!;
    public int? ParentId { get; private set; }
    public Category? Parent { get; private set; }
    public List<Category> Children { get; } = [];

    public IEnumerable<Category> SelfAndDescendants() =>
        Children.SelectMany(c => c.SelfAndDescendants()).Prepend(this);

    public IEnumerable<Category> Breadcrumb()          // từ gốc tới nút hiện tại
    {
        var path = new Stack<Category>();
        for (var c = this; c is not null; c = c.Parent) path.Push(c);
        return path;
    }
}

// EF Core: quan hệ tự tham chiếu
modelBuilder.Entity<Category>()
    .HasOne(c => c.Parent).WithMany(c => c.Children).HasForeignKey(c => c.ParentId)
    .OnDelete(DeleteBehavior.Restrict);
```

**Java**

```java
@Entity
public class Category {
    @Id @GeneratedValue private Long id;
    private String name;
    private String slug;

    @ManyToOne(fetch = FetchType.LAZY)
    private Category parent;

    @OneToMany(mappedBy = "parent")
    private List<Category> children = new ArrayList<>();

    public Stream<Category> selfAndDescendants() {
        return Stream.concat(Stream.of(this), children.stream().flatMap(Category::selfAndDescendants));
    }

    public List<Category> breadcrumb() {
        var path = new ArrayDeque<Category>();
        for (var c = this; c != null; c = c.parent) path.push(c);
        return List.copyOf(path);
    }
}
```

### Phiên bản Spring Boot & ASP.NET Core

**Bẫy lớn nhất khi lưu cây trong DB: N+1.** Gọi `SelfAndDescendants()` trên entity với lazy loading sẽ bắn một truy vấn **cho mỗi nút**. Ba cách nạp cây hiệu quả:

1. **Nạp tất cả rồi dựng cây trong bộ nhớ** (cây thể loại thường chỉ vài trăm nút, phù hợp nhất):

```csharp
// EF Core: một truy vấn; change tracker tự nối Parent/Children cho các entity đã nạp
var all = await db.Categories.ToListAsync(ct);
var roots = all.Where(c => c.ParentId is null).ToList();
```

```java
// JPA: cũng một truy vấn; tự dựng cây từ DTO để tránh lazy loading
var all = categoryRepo.findAll();
var byParent = all.stream().filter(c -> c.getParent() != null)
        .collect(Collectors.groupingBy(c -> c.getParent().getId()));
// dựng CategoryNode(id, name, children) đệ quy từ byParent
```

Cây thể loại ít đổi, nên nạp một lần rồi **cache** (xem [ASP.NET Core bài 9](../08-aspnet-core/09-caching-rate-limit.md), [Spring bài 8](../02-spring-boot/08-caching.md)).

2. **Recursive CTE** khi cây lớn và chỉ cần một nhánh (PostgreSQL):

```sql
WITH RECURSIVE sub AS (
    SELECT id, name, parent_id FROM categories WHERE slug = 'lap-trinh'
    UNION ALL
    SELECT c.id, c.name, c.parent_id FROM categories c JOIN sub ON c.parent_id = sub.id
)
SELECT * FROM sub;
```

Gọi bằng `FromSql` (EF Core) hoặc `@Query(nativeQuery = true)` (Spring Data).

3. **Lưu đường dẫn** (materialized path `"/1/4/9/"`, hoặc kiểu `ltree` của PostgreSQL / `hierarchyid` của SQL Server): lấy cả nhánh bằng `LIKE '/1/4/%'`, đánh index được. Đổi lại, di chuyển nút phải cập nhật đường dẫn của cả nhánh.

**Trả cây qua API:** đừng serialize entity (vòng lặp `Parent ↔ Children`). Map sang DTO đệ quy:

```csharp
public sealed record CategoryNode(string Name, string Slug, IReadOnlyList<CategoryNode> Children)
{
    public static CategoryNode From(Category c) => new(c.Name, c.Slug, [.. c.Children.Select(From)]);
}

app.MapGet("/categories/tree", async (BookstoreDb db, CancellationToken ct) =>
{
    var all = await db.Categories.AsNoTracking().ToListAsync(ct);
    var children = all.ToLookup(c => c.ParentId);
    CategoryNode Build(Category c) => new(c.Name, c.Slug, [.. children[c.Id].Select(Build)]);
    return children[null].Select(Build).ToList();
});
```

```java
public record CategoryNode(String name, String slug, List<CategoryNode> children) {}

@GetMapping("/categories/tree")
public List<CategoryNode> tree() {
    var all = categoryRepo.findAllFlat();   // projection: id, name, slug, parentId
    var byParent = all.stream().collect(Collectors.groupingBy(c -> Optional.ofNullable(c.parentId())));
    Function<CategoryFlat, CategoryNode>[] build = new Function[1];
    build[0] = c -> new CategoryNode(c.name(), c.slug(),
            byParent.getOrDefault(Optional.of(c.id()), List.of()).stream().map(build[0]).toList());
    return byParent.getOrDefault(Optional.empty(), List.of()).stream().map(build[0]).toList();
}
```

> 📝 Mẹo `Function[] build = new Function[1]` là cách viết lambda đệ quy trong Java; viết thành một method private đệ quy thì dễ đọc hơn. C# cho phép local function đệ quy trực tiếp.

---

## 🔍 Gặp ở đâu trong JDK/Spring & .NET

| Nền tảng | Ví dụ | Ghi chú |
|---|---|---|
| JDK | `java.awt.Container` chứa `Component` | Composite kinh điển của UI |
| JDK | `java.nio.file.Path` / `Files.walk` | Duyệt cây thư mục |
| Spring | `CompositeCacheManager`, `CompositePropertySource` | Nhiều cache manager / nguồn cấu hình gộp làm một |
| .NET | `CompositeFileProvider` | Nhiều `IFileProvider` gộp làm một |
| .NET | `CompositeChangeToken` | Nhiều `IChangeToken` gộp: một cái đổi là cả nhóm đổi |
| .NET | `IConfiguration` / `IConfigurationSection` | Section chứa section con, cùng một interface |
| Cả hai | JSON DOM: `JsonNode` / Jackson `JsonNode` | Object/array chứa node con, value là lá |

`CompositeChangeToken` và `CompositeCacheManager` cho thấy một dạng Composite khác: không phải cây sâu, mà là **gộp nhiều object cùng interface thành một**, để client không phải lặp qua danh sách.

---

## ⚖️ Khi nào dùng / Khi nào KHÔNG dùng

**Dùng khi:**
- Dữ liệu có cấu trúc **cây phần–toàn thể** thật sự: combo/bundle, thể loại, menu, sơ đồ tổ chức, bình luận lồng nhau, quyền theo nhóm.
- Client muốn xử lý **một phần tử và một nhóm theo cùng một cách** (tính giá, render, kiểm quyền).
- Độ sâu lồng không cố định.

**KHÔNG dùng khi:**
- Cấu trúc chỉ có **một cấp** (đơn hàng có nhiều dòng, không lồng): một `List` là đủ.
- Lá và nhóm có hành vi **rất khác nhau**, interface chung chỉ còn vài method vô nghĩa với một bên.
- Thao tác trên cây thay đổi thường xuyên còn loại nút thì cố định: đặt logic ngoài cây bằng `switch` pattern matching / Visitor.
- Chỉ cần lưu và hiển thị cây (không có hành vi đệ quy): DTO đệ quy là đủ, không cần interface chung.

---

## 🔄 So sánh với pattern dễ nhầm

| | Composite | Decorator ([bài 9](09-decorator.md)) |
|---|---|---|
| Số object được bọc | **Nhiều** con | **Một** object bên trong |
| Mục đích | Gộp kết quả của các con | Thêm hành vi cho một object |
| Hình dạng | Cây | Chuỗi |

Hai pattern có cấu trúc gần nhau (cùng implement interface của thứ mình chứa) và hay dùng cùng nhau: một combo được "bọc" thêm giảm giá theo mùa.

- **Iterator** ([bài 16](16-iterator.md)): duyệt cây Composite (`Books()`, `SelfAndDescendants()` dùng `yield return` / `Stream`).
- **Visitor** ([bài 23](23-visitor.md)): thêm thao tác mới trên cây mà không sửa các class nút.
- **Chain of Responsibility** ([bài 13](13-chain-of-responsibility.md)): yêu cầu đi **lên** theo `Parent` (ví dụ tìm cấu hình phí ship ở thể loại gần nhất có cấu hình).

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Vì sao sai | Cách đúng |
|---|---|---|
| Duyệt cây entity với lazy loading | N+1: một truy vấn mỗi nút | Nạp tất cả rồi dựng cây, recursive CTE, hoặc materialized path |
| Serialize entity có `Parent` và `Children` | Vòng lặp vô hạn / lỗi serialize | DTO đệ quy chỉ có `Children` |
| Không chặn vòng (A là con của B, B là con của A) | Đệ quy vô hạn, `StackOverflowException` | Kiểm tra khi di chuyển nút: đích không được là con cháu của nút |
| `Add()` trên Component, `Book.Add()` ném lỗi | Vi phạm LSP | Safe Composite: `Add` chỉ có ở `Bundle` |
| Cây rất sâu + đệ quy | Tràn stack | Duyệt bằng vòng lặp với `Stack`/`Queue`; giới hạn độ sâu nghiệp vụ |
| Tính lại giá combo lớn mỗi request | Lãng phí CPU | Cache giá theo version của combo |
| Xóa nút cha kéo theo xóa cả nhánh (cascade) ngoài ý muốn | Mất dữ liệu | `DeleteBehavior.Restrict` / không đặt `CascadeType.REMOVE`; xử lý rõ ràng |

---

## 💼 Câu hỏi phỏng vấn

**1. Composite giải quyết vấn đề gì?**
<details><summary>Đáp án</summary>

Cho phép client đối xử thống nhất với phần tử đơn lẻ và nhóm phần tử trong cấu trúc cây phần–toàn thể. Client gọi cùng một method (`Price()`), lá tự trả kết quả, nhóm ủy quyền cho các con rồi gộp lại. Đệ quy nằm trong cấu trúc, client không cần `if (x is Group)` và không phụ thuộc độ sâu.
</details>

**2. Transparent Composite và Safe Composite khác nhau thế nào? Nên chọn cái nào?**
<details><summary>Đáp án</summary>

Transparent khai báo `Add`/`Remove` ở interface chung, nên client không phân biệt lá và nhóm, nhưng lá phải ném lỗi khi bị gọi `Add` (vi phạm LSP). Safe chỉ khai báo `Add` ở class nhóm, an toàn kiểu hơn nhưng client phải biết mình đang làm việc với nhóm. Code nghiệp vụ nên chọn Safe.
</details>

**3. Lưu cây thể loại trong DB quan hệ thế nào? Làm sao tránh N+1?**
<details><summary>Đáp án</summary>

Phổ biến nhất là adjacency list (cột `parent_id`). Để tránh N+1: nạp toàn bộ rồi dựng cây trong bộ nhớ (cây nhỏ, có thể cache), dùng recursive CTE khi chỉ cần một nhánh, hoặc dùng materialized path / `ltree` / `hierarchyid` / nested set khi cần truy vấn nhánh nhanh. Mỗi cách có đánh đổi khi ghi (di chuyển nút).
</details>

**4. Composite khác Decorator thế nào?**
<details><summary>Đáp án</summary>

Cả hai cùng implement interface của thứ chúng chứa. Composite chứa **nhiều** con và gộp kết quả (cây). Decorator bọc **một** object để thêm hành vi (chuỗi). Ý định khác nhau: tổ chức cấu trúc với mở rộng hành vi.
</details>

**5. Khi nào dùng `sealed` + `switch` thay vì Composite cổ điển?**
<details><summary>Đáp án</summary>

Khi tập loại nút cố định nhưng thao tác trên cây hay được thêm mới. Composite cổ điển đặt mỗi thao tác thành method trên mọi class nút (thêm thao tác = sửa mọi class). `sealed` + `switch` đặt thao tác thành hàm bên ngoài (thêm thao tác = thêm một hàm; Java kiểm tra đủ case). Đây là bài toán "expression problem", cũng là lý do Visitor tồn tại.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Chạy ví dụ combo, thêm thao tác `TotalWeightGram()` để tính phí ship. Chỉ cần sửa `IProduct`, `Book`, `Bundle`.
2. Viết `Breadcrumb()` cho thể loại và trả về chuỗi `"Sách > Công nghệ > Lập trình"`.

**Trung bình**
3. Viết endpoint `/categories/tree` ở cả hai framework, đảm bảo đúng **một** truy vấn SQL (bật log SQL để kiểm tra), có cache 10 phút.
4. Viết endpoint `/categories/{slug}/books` trả sách thuộc thể loại đó **và mọi thể loại con**, dùng recursive CTE.

**Nâng cao**
5. Viết API di chuyển thể loại sang cha mới, chặn tạo vòng. Viết test cho trường hợp di chuyển nút vào chính con cháu của nó.
6. Combo có thể chứa sách **hoặc** combo khác. Chặn trường hợp combo chứa chính nó (trực tiếp hoặc gián tiếp) khi admin chỉnh sửa, và giới hạn độ sâu tối đa 3.

---

## 🔗 Tài liệu tham khảo

- Gamma, Helm, Johnson, Vlissides: *Design Patterns* (1994), chương Composite
- [Refactoring.Guru: Composite](https://refactoring.guru/design-patterns/composite)
- [PostgreSQL: WITH Queries (recursive)](https://www.postgresql.org/docs/current/queries-with.html) · [ltree](https://www.postgresql.org/docs/current/ltree.html)
- [Microsoft Learn: EF Core self-referencing relationships](https://learn.microsoft.com/ef/core/modeling/relationships/one-to-many#self-referencing-one-to-many)
- Bill Karwin: *SQL Antipatterns*, chương "Naive Trees"
- Liên quan trong repo: [Decorator](09-decorator.md) · [Visitor](23-visitor.md) · [Database Index](../05-database-index/ROADMAP.md) · [EF Core](../08-aspnet-core/06-ef-core.md)
