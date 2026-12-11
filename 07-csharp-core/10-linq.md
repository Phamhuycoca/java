# Bài 10: LINQ ⭐

> Giai đoạn C#-1: C# Core · [← Bài trước](09-delegate-lambda-event.md) · [Roadmap](ROADMAP.md) · [Bài sau →](11-nullable-pattern-matching.md)

## 🎯 Mục tiêu

Sau bài này bạn sẽ:

- Hiểu **LINQ** là gì: một bộ extension method trên `IEnumerable<T>` + cú pháp query tích hợp ngôn ngữ.
- Viết được cả **method syntax** và **query syntax**, biết khi nào dùng cái nào.
- Hiểu **deferred execution** (thực thi trễ), phân biệt operator streaming / buffering / immediate.
- Thành thạo nhóm operator chính: lọc, chiếu, sắp xếp, phần tử, tổng hợp, gom nhóm, join, tập hợp, phân trang.
- Tránh lỗi **multiple enumeration** và các bẫy khi kết hợp closure với thực thi trễ.
- Phân biệt **`IEnumerable<T>` vs `IQueryable<T>`** — nền tảng để dùng EF Core đúng cách.

## 🧰 Chuẩn bị

- [Bài 7: Collections](07-collections.md), [Bài 8: Generics](08-generics.md).
- [Bài 9: Delegate, Lambda & Event](09-delegate-lambda-event.md) — đặc biệt phần `Func<>` và **expression tree**.

Dữ liệu mẫu dùng cho cả bài:

```csharp
namespace Bookstore.Domain;

public record Author(int Id, string Name, string Country);
public record Book(int Id, string Title, int AuthorId, string Category, decimal Price, int Year);
public record OrderLine(int BookId, int Quantity, decimal UnitPrice);
public record Order(int Id, string Customer, DateOnly Date, List<OrderLine> Lines);

public static class SampleData
{
    public static readonly List<Author> Authors =
    [
        new(1, "Robert C. Martin", "US"),
        new(2, "Eric Evans", "US"),
        new(3, "Martin Fowler", "UK"),
        new(4, "Nguyễn Nhật Ánh", "VN"),
    ];

    public static readonly List<Book> Books =
    [
        new(1, "Clean Code", 1, "Programming", 350_000m, 2008),
        new(2, "Clean Architecture", 1, "Programming", 380_000m, 2017),
        new(3, "Domain-Driven Design", 2, "Architecture", 520_000m, 2003),
        new(4, "Refactoring", 3, "Programming", 400_000m, 2018),
        new(5, "Patterns of Enterprise Application Architecture", 3, "Architecture", 450_000m, 2002),
        new(6, "Mắt biếc", 4, "Novel", 110_000m, 1990),
    ];

    public static readonly List<Order> Orders =
    [
        new(1, "an", new(2026, 1, 5),  [new(1, 2, 350_000m), new(6, 1, 110_000m)]),
        new(2, "binh", new(2026, 1, 20), [new(3, 1, 520_000m)]),
        new(3, "an", new(2026, 2, 2),  [new(4, 1, 400_000m), new(1, 1, 350_000m)]),
        new(4, "chi", new(2026, 2, 14), [new(6, 3, 110_000m)]),
    ];
}
```

Các ví dụ bên dưới giả định đã có `using Bookstore.Domain;` và `using static Bookstore.Domain.SampleData;`.

## 📚 Lý thuyết

### LINQ là gì?

**Là gì?** **L**anguage **IN**tegrated **Q**uery: một tập **extension method** trong namespace `System.Linq` (`Where`, `Select`, `OrderBy`, `GroupBy`...) áp dụng cho **mọi** `IEnumerable<T>` — array, `List`, `Dictionary`, `HashSet`, kết quả `yield return`... — cộng thêm cú pháp query giống SQL được tích hợp vào ngôn ngữ.

**Tại sao?** Một cách viết **thống nhất, khai báo (declarative)** cho mọi nguồn dữ liệu: collection trong bộ nhớ (LINQ to Objects), database (EF Core — LINQ to Entities), XML (LINQ to XML)...

```csharp
// Imperative: tên sách Programming giá ≤ 400k, sắp xếp theo giá
var result1 = new List<string>();
foreach (var b in Books)
    if (b.Category == "Programming" && b.Price <= 400_000m)
        result1.Add(b.Title);
// ... rồi còn phải tự sort theo giá — cần giữ cả object, viết thêm Comparison...

// Declarative với LINQ
List<string> result2 = Books
    .Where(b => b.Category == "Programming" && b.Price <= 400_000m)
    .OrderBy(b => b.Price)
    .Select(b => b.Title)
    .ToList();
// [Clean Code, Clean Architecture, Refactoring]
```

> ☕ **So với Java:** LINQ ≈ [Stream API](../01-java-core/10-stream-api.md) nhưng có vài khác biệt quan trọng:
> - **Không cần `.stream()`/`collect()`**: operator gọi thẳng trên collection; kết thúc bằng `ToList()`, `ToArray()`, `ToDictionary()`...
> - **`IEnumerable` duyệt lại được**: query LINQ là một "công thức", mỗi lần duyệt chạy lại từ đầu (Java stream chỉ dùng được một lần — nhưng xem phần *multiple enumeration* để biết đây cũng là bẫy).
> - Tên khác: `filter` → `Where`, `map` → `Select`, `flatMap` → `SelectMany`, `reduce` → `Aggregate`, `collect(groupingBy)` → `GroupBy`/`ToLookup`, `findFirst` → `First`/`FirstOrDefault`, `anyMatch` → `Any`.
> - Có **query syntax** kiểu SQL, và quan trọng nhất là **`IQueryable<T>`**: cùng cú pháp nhưng dịch sang SQL — Java không có tương đương trong JDK (gần nhất là Criteria API/QueryDSL/jOOQ).

### Method syntax vs Query syntax

```csharp
// Method syntax (fluent) — phổ biến nhất
var q1 = Books
    .Where(b => b.Year >= 2010)
    .OrderByDescending(b => b.Price)
    .Select(b => new { b.Title, b.Price });

// Query syntax — compiler dịch về đúng các lời gọi method ở trên
var q2 = from b in Books
         where b.Year >= 2010
         orderby b.Price descending
         select new { b.Title, b.Price };
```

Query syntax **dễ đọc hơn** khi có `join` nhiều nguồn, `let` (biến trung gian), hoặc `group ... into`:

```csharp
var report =
    from o in Orders
    from line in o.Lines                                  // = SelectMany
    join b in Books on line.BookId equals b.Id
    let revenue = line.Quantity * line.UnitPrice          // biến trung gian
    where revenue >= 300_000m
    orderby revenue descending
    select new { o.Customer, b.Title, revenue };

foreach (var r in report)
    Console.WriteLine($"{r.Customer,-5} {r.Title,-22} {r.revenue:N0}");
// an    Clean Code             700,000
// binh  Domain-Driven Design   520,000
// an    Refactoring            400,000
// an    Clean Code             350,000
// chi   Mắt biếc               330,000
```

Nhiều operator (`Count`, `First`, `Distinct`, `Take`, `ToList`, `Any`...) **không có** từ khóa query → phải trộn: `(from b in Books where ... select b).Count()`. Vì vậy đa số team dùng **method syntax** làm mặc định.

> 💡 `new { b.Title, b.Price }` là **anonymous type**: compiler sinh class bất biến có property, equality theo giá trị. Chỉ dùng **trong một method**; cần trả ra ngoài thì khai báo `record`.

### Deferred execution — thực thi trễ

Đây là khái niệm **quan trọng nhất** của LINQ. Phần lớn operator **không chạy gì cả** khi bạn gọi; chúng chỉ dựng một pipeline. Pipeline chỉ chạy khi bạn **duyệt** (`foreach`, `ToList`, `Count`, `First`...).

```csharp
var numbers = new List<int> { 1, 2, 3 };

var query = numbers.Where(n =>
{
    Console.WriteLine($"  kiểm tra {n}");
    return n > 1;
});
Console.WriteLine("Đã tạo query — chưa có dòng 'kiểm tra' nào");

numbers.Add(4);                         // sửa nguồn SAU khi tạo query

Console.WriteLine($"Count = {query.Count()}");
//   kiểm tra 1
//   kiểm tra 2
//   kiểm tra 3
//   kiểm tra 4          ← phần tử thêm sau vẫn được tính!
// Count = 3
```

Bên trong, `Where` được viết bằng iterator (`yield return`), đại ý:

```csharp
public static IEnumerable<T> MyWhere<T>(this IEnumerable<T> source, Func<T, bool> predicate)
{
    foreach (var item in source)
        if (predicate(item))
            yield return item;       // trả từng phần tử khi được hỏi
}
```

Mỗi phần tử đi **dọc** qua cả pipeline (không phải chạy hết `Where` rồi mới tới `Select`):

```
foreach / ToList() gọi MoveNext() ──► Take(2) ──► Select ──► Where ──► Books
                                         ▲           │          │        │
  phần tử 1: ────────────────────────────┴───────────┴──────────┴────────┘ (đi hết pipeline)
  phần tử 2: ...
  Take đủ 2 phần tử → DỪNG, không đọc tiếp nguồn (short-circuit)
```

Ba nhóm operator:

| Nhóm | Ví dụ | Hành vi |
|---|---|---|
| **Deferred – streaming** | `Where`, `Select`, `SelectMany`, `Take`, `Skip`, `Concat`, `Chunk` | Trễ, xử lý từng phần tử, không giữ toàn bộ |
| **Deferred – buffering** | `OrderBy`, `GroupBy`, `Reverse`, `Distinct`, `Join` (phía inner) | Trễ, nhưng khi bắt đầu duyệt phải **đọc hết nguồn** vào bộ nhớ |
| **Immediate** | `ToList`, `ToArray`, `ToDictionary`, `Count`, `Sum`, `First`, `Any`, `Max`, `Aggregate` | Chạy **ngay**, trả kết quả cụ thể |

> 💡 Gọi `ToList()`/`ToArray()` để **"chốt" (materialize)** kết quả khi bạn cần dùng nhiều lần, hoặc cần snapshot không bị ảnh hưởng bởi thay đổi nguồn.

### Các operator chính

#### Lọc & chiếu: Where, Select, SelectMany, OfType

```csharp
// Where có overload với index
var everyOther = Books.Where((b, i) => i % 2 == 0);

// Select: 1 → 1
var titles = Books.Select(b => b.Title.ToUpperInvariant());

// SelectMany: 1 → nhiều, rồi làm phẳng
IEnumerable<OrderLine> allLines = Orders.SelectMany(o => o.Lines);
int totalQty = allLines.Sum(l => l.Quantity);                    // 9

// SelectMany với result selector: giữ được cả cha lẫn con
var customerBooks = Orders.SelectMany(o => o.Lines, (o, l) => new { o.Customer, l.BookId });

// OfType: lọc theo kiểu (an toàn hơn Cast)
object[] mixed = [1, "two", 3, null!, 4.0];
IEnumerable<int> ints = mixed.OfType<int>();                     // 1, 3
```

#### Sắp xếp: OrderBy, ThenBy, Order

```csharp
var sorted = Books
    .OrderBy(b => b.Category)                 // tăng dần
    .ThenByDescending(b => b.Price)           // tiêu chí phụ
    .ThenBy(b => b.Title, StringComparer.OrdinalIgnoreCase);

int[] nums = [5, 1, 4];
var asc = nums.Order();                       // .NET 7+: không cần b => b
var desc = nums.OrderDescending();
```

`OrderBy` là **stable** (giữ thứ tự gốc khi bằng nhau), không sửa nguồn — khác `List.Sort`. Gọi `OrderBy` hai lần liên tiếp sẽ **bỏ** tiêu chí đầu: muốn nhiều tiêu chí phải dùng `ThenBy`.

#### Lấy phần tử: First, Single, Last, ElementAt

| Method | Không có phần tử | Nhiều hơn 1 phần tử |
|---|---|---|
| `First()` | ném `InvalidOperationException` | lấy cái đầu |
| `FirstOrDefault()` | trả `default` (null/0) | lấy cái đầu |
| `Single()` | ném | **ném** |
| `SingleOrDefault()` | trả `default` | **ném** |
| `Last()` / `LastOrDefault()` | như First nhưng lấy cuối | |

```csharp
Book clean = Books.First(b => b.Title.StartsWith("Clean"));
Book? none = Books.FirstOrDefault(b => b.Price > 1_000_000m);              // null
Book fallback = Books.FirstOrDefault(b => b.Year > 2030, Books[0]);        // .NET 6+: default tùy chỉnh
Book byId = Books.Single(b => b.Id == 3);       // khẳng định "đúng một" — dữ liệu sai thì ném
```

> 💡 Dùng `Single` khi tra theo **khóa duy nhất** — nó vừa lấy dữ liệu vừa **kiểm tra giả định**. Dùng `First` khi chỉ cần "một cái bất kỳ khớp" (và thường kèm `OrderBy`).

#### Định lượng & tổng hợp: Any, All, Count, Sum, Min/Max, MinBy/MaxBy, Aggregate

```csharp
bool hasNovel = Books.Any(b => b.Category == "Novel");                   // True
bool allPositive = Books.All(b => b.Price > 0);                          // True
int programming = Books.Count(b => b.Category == "Programming");         // 3
decimal avg = Books.Average(b => b.Price);
decimal maxPrice = Books.Max(b => b.Price);                              // 520000 (giá trị)
Book mostExpensive = Books.MaxBy(b => b.Price)!;                         // .NET 6+: cả object
Book oldest = Books.MinBy(b => b.Year)!;                                 // Mắt biếc

// Aggregate = reduce: nối tiêu đề thành chuỗi
string joined = Books.Take(3).Aggregate("", (acc, b) => acc == "" ? b.Title : $"{acc}; {b.Title}");
```

> ⚠️ `Count() > 0` để kiểm tra "có phần tử không" → có thể duyệt **toàn bộ** nguồn. Dùng `Any()` — dừng ngay ở phần tử đầu tiên.

#### Gom nhóm: GroupBy, ToLookup, CountBy, AggregateBy

```csharp
var byCategory = Books
    .GroupBy(b => b.Category)
    .Select(g => new
    {
        Category = g.Key,
        Count = g.Count(),
        AvgPrice = g.Average(b => b.Price),
        Titles = g.Select(b => b.Title).ToList(),
    })
    .OrderByDescending(x => x.Count);

foreach (var g in byCategory)
    Console.WriteLine($"{g.Category}: {g.Count} cuốn, TB {g.AvgPrice:N0}");
// Programming: 3 cuốn, TB 376,667
// Architecture: 2 cuốn, TB 485,000
// Novel: 1 cuốn, TB 110,000

// Doanh thu theo tháng
var revenueByMonth = Orders
    .GroupBy(o => new { o.Date.Year, o.Date.Month })            // key ghép bằng anonymous type
    .Select(g => new { g.Key.Year, g.Key.Month, Revenue = g.SelectMany(o => o.Lines).Sum(l => l.Quantity * l.UnitPrice) });

// .NET 9+: CountBy / AggregateBy — không tạo nhóm trung gian, trả KeyValuePair
foreach (var (category, count) in Books.CountBy(b => b.Category))
    Console.WriteLine($"{category}: {count}");

var spendByCustomer = Orders.AggregateBy(
    o => o.Customer,
    seed: 0m,
    (total, o) => total + o.Lines.Sum(l => l.Quantity * l.UnitPrice));
```

`GroupBy` là **deferred**; `ToLookup` là **immediate** và trả `ILookup<TKey, T>` tra cứu nhanh như dictionary (key không tồn tại trả nhóm rỗng, không ném):

```csharp
ILookup<int, Book> booksByAuthor = Books.ToLookup(b => b.AuthorId);
Console.WriteLine(booksByAuthor[3].Count());     // 2
Console.WriteLine(booksByAuthor[99].Count());    // 0 — không ném
```

#### Chuyển đổi: ToList, ToArray, ToDictionary, ToHashSet

```csharp
Dictionary<int, Book> bookById = Books.ToDictionary(b => b.Id);           // trùng key → ném ArgumentException
Dictionary<int, string> titleById = Books.ToDictionary(b => b.Id, b => b.Title);
HashSet<string> categories = Books.Select(b => b.Category).ToHashSet();
```

#### Join

```csharp
// Inner join: sách kèm tên tác giả
var booksWithAuthor = Books.Join(
    Authors,
    book => book.AuthorId,           // khóa bên ngoài
    author => author.Id,             // khóa bên trong
    (book, author) => new { book.Title, Author = author.Name });

// Group join: mỗi tác giả kèm danh sách sách (kể cả tác giả không có sách)
var authorsWithBooks = Authors.GroupJoin(
    Books,
    a => a.Id,
    b => b.AuthorId,
    (a, books) => new { a.Name, Count = books.Count() });

// Left join kiểu cổ điển (trước .NET 10): GroupJoin + SelectMany + DefaultIfEmpty
var left =
    from a in Authors
    join b in Books on a.Id equals b.AuthorId into ab
    from b in ab.DefaultIfEmpty()
    select new { a.Name, Title = b?.Title ?? "(chưa có sách)" };

// .NET 10+: có sẵn LeftJoin / RightJoin
// var left2 = Authors.LeftJoin(Books, a => a.Id, b => b.AuthorId,
//                              (a, b) => new { a.Name, Title = b?.Title ?? "(chưa có sách)" });
```

`Join` dựng hash table từ nguồn **inner** → O(n + m), không phải O(n × m) như hai vòng `for` lồng nhau.

#### Tập hợp: Distinct, Union, Intersect, Except (+ phiên bản `By`)

```csharp
var customers = Orders.Select(o => o.Customer).Distinct();                // an, binh, chi
var oneBookPerAuthor = Books.DistinctBy(b => b.AuthorId);                  // .NET 6+
var boughtIds = Orders.SelectMany(o => o.Lines).Select(l => l.BookId).ToHashSet();
var neverSold = Books.ExceptBy(boughtIds, b => b.Id);                      // Clean Architecture, PoEAA
```

#### Phân trang & chia khối: Skip, Take, Chunk, Index

```csharp
int page = 2, pageSize = 2;
var pageItems = Books.OrderBy(b => b.Id).Skip((page - 1) * pageSize).Take(pageSize);   // Id 3, 4

var lastTwo = Books.TakeLast(2);
var firstAfterExpensive = Books.SkipWhile(b => b.Price < 500_000m);      // từ DDD trở đi

foreach (Book[] batch in Books.Chunk(4))                                  // .NET 6+: lô 4 phần tử
    Console.WriteLine($"Lô {batch.Length} cuốn");                         // 4, rồi 2

foreach (var (index, book) in Books.Index())                              // .NET 9+: kèm chỉ số
    Console.WriteLine($"{index + 1}. {book.Title}");
```

> 💡 Phân trang **luôn đi kèm `OrderBy`** — không có thứ tự thì "trang 2" không có nghĩa (đặc biệt với database). Với bảng lớn, `Skip` càng sâu càng chậm → phân trang keyset ở [Data Access nâng cao](../08-aspnet-core/07-data-access-advanced.md).

### Bẫy: multiple enumeration

Vì query là "công thức", **mỗi lần duyệt chạy lại toàn bộ** — kể cả phần tốn kém:

```csharp
IEnumerable<Book> LoadBooks()
{
    Console.WriteLine("  >> Gọi DB/đọc file (tốn kém)");
    foreach (var b in Books) yield return b;
}

IEnumerable<Book> expensive = LoadBooks().Where(b => b.Price > 400_000m);

if (expensive.Any())                                   // lần duyệt 1
{
    Console.WriteLine($"Có {expensive.Count()} cuốn"); // lần duyệt 2
    foreach (var b in expensive) { }                   // lần duyệt 3
}
// ">> Gọi DB/đọc file" in ra 3 LẦN

// ✅ Materialize một lần
List<Book> expensiveList = LoadBooks().Where(b => b.Price > 400_000m).ToList();
if (expensiveList.Count > 0)
    Console.WriteLine($"Có {expensiveList.Count} cuốn");
```

Hậu quả thực tế: gọi DB/API nhiều lần, kết quả **không nhất quán** giữa các lần (dữ liệu đổi giữa chừng), hoặc với nguồn chỉ đọc được một lần (stream mạng, `IAsyncEnumerable` từ reader) thì lần sau trả rỗng/ném. Rider/ReSharper cảnh báo "Possible multiple enumeration".

**Quy tắc thiết kế API:** method cần duyệt nhiều lần thì **nhận `IReadOnlyCollection<T>`/`IReadOnlyList<T>`** thay vì `IEnumerable<T>` — đẩy việc materialize về người gọi một cách rõ ràng.

### Bẫy: closure + deferred execution

```csharp
decimal threshold = 300_000m;
var query = Books.Where(b => b.Price > threshold);   // capture BIẾN threshold

threshold = 500_000m;                                // đổi sau khi tạo query
Console.WriteLine(query.Count());                    // 1 (chỉ DDD) — dùng giá trị LÚC CHẠY, không phải lúc tạo
```

Kết hợp với sửa nguồn trong lúc duyệt:

```csharp
var list = new List<int> { 1, 2, 3 };
// foreach (var x in list.Where(n => n > 1)) list.Remove(x);  // 💥 InvalidOperationException
foreach (var x in list.Where(n => n > 1).ToList()) list.Remove(x);   // ✅ ToList tạo bản sao trước
```

### IEnumerable&lt;T&gt; vs IQueryable&lt;T&gt; — cầu nối sang EF Core

Cùng một đoạn code LINQ có thể chạy theo **hai cách hoàn toàn khác nhau** tùy kiểu của nguồn:

```
IEnumerable<T>  (LINQ to Objects — System.Linq.Enumerable)
  Where(Func<T,bool>)          ← nhận DELEGATE = code đã biên dịch
  → chạy trong process, từng phần tử trong bộ nhớ

IQueryable<T>   (LINQ provider — System.Linq.Queryable)
  Where(Expression<Func<T,bool>>)   ← nhận EXPRESSION TREE = dữ liệu mô tả lambda
  → provider (EF Core) đọc cây, DỊCH sang SQL, gửi cho database
```

```
  C# code                          EF Core provider                  PostgreSQL
db.Books                         ┌────────────────────┐
  .Where(b => b.Price > 400000)  │ đọc Expression tree │   SELECT b.id, b.title
  .OrderBy(b => b.Title)    ───► │ dịch sang SQL       │──► FROM books b
  .Select(b => b.Title)          │                     │   WHERE b.price > 400000
  .ToListAsync()  ← chạy ở đây   └────────────────────┘   ORDER BY b.title
```

Nhìn thấy sự khác biệt ngay trong bộ nhớ bằng `AsQueryable()` (dùng provider in-memory có sẵn):

```csharp
using System.Linq.Expressions;

IQueryable<Book> q = Books.AsQueryable()
    .Where(b => b.Price > 400_000m)
    .OrderBy(b => b.Title);

Console.WriteLine(q.Expression);
// System.Collections.Generic.List`1[Bookstore.Domain.Book].Where(b => (b.Price > 400000)).OrderBy(b => b.Title)
//   ↑ đây là DỮ LIỆU — EF Core sẽ dịch chính cây này sang SQL
```

Cùng là `Where(b => b.Price > 400_000m)`, compiler chọn overload tùy kiểu nguồn: nguồn là `IQueryable<T>` → lambda thành `Expression<Func<...>>`; nguồn là `IEnumerable<T>` → lambda thành `Func<...>`.

| | `IEnumerable<T>` | `IQueryable<T>` |
|---|---|---|
| Namespace extension | `System.Linq.Enumerable` | `System.Linq.Queryable` |
| Tham số lambda | `Func<T, bool>` (delegate) | `Expression<Func<T, bool>>` (cây) |
| Chạy ở đâu | Trong bộ nhớ của app | Provider dịch (vd. thành SQL chạy ở DB) |
| Dùng được mọi method C# trong lambda | Có | **Không** — chỉ những gì provider dịch được |
| Ghép thêm `Where`/`OrderBy` sau | Lọc trong bộ nhớ | **Vẫn được dịch vào cùng câu SQL** |

**Bẫy lớn nhất — vô tình chuyển sang `IEnumerable` quá sớm** (ví dụ dạng EF Core, chưa chạy — học kỹ ở [EF Core](../08-aspnet-core/06-ef-core.md)):

```csharp
// ❌ Repository trả IEnumerable → mọi thứ phía sau chạy TRONG BỘ NHỚ
public IEnumerable<Book> GetAll() => _db.Books;               // IQueryable bị "hạ cấp" thành IEnumerable

var cheap = repo.GetAll()
    .Where(b => b.Price < 200_000m)    // Enumerable.Where → SELECT * FROM books (tải CẢ BẢNG)
    .Take(10);                         //                    rồi lọc và lấy 10 trong RAM

// ✅ Giữ IQueryable tới khi lọc xong, materialize ở cuối
var cheap2 = await _db.Books
    .Where(b => b.Price < 200_000m)    // Queryable.Where → WHERE price < 200000
    .OrderBy(b => b.Id)
    .Take(10)                          // LIMIT 10
    .ToListAsync();                    // chạy SQL ở đây
```

**Method C# không dịch được sang SQL:**

```csharp
static bool IsBestseller(Book b) => b.Price > 400_000m && b.Year > 2010;

// ❌ EF Core không biết IsBestseller là gì → ném InvalidOperationException "could not be translated"
// var q = _db.Books.Where(b => IsBestseller(b)).ToList();

// ✅ Cách 1: viết biểu thức trực tiếp (dịch được)
// var q = _db.Books.Where(b => b.Price > 400_000m && b.Year > 2010).ToList();

// ✅ Cách 2: lọc phần dịch được ở DB, CHỦ ĐỘNG chuyển sang bộ nhớ bằng AsEnumerable() cho phần còn lại
// var q = _db.Books.Where(b => b.Year > 2010)   // SQL
//                  .AsEnumerable()                // từ đây: LINQ to Objects
//                  .Where(IsBestseller)           // C# thuần
//                  .ToList();
```

> 💡 EF Core 3.0+ **ném lỗi** thay vì âm thầm tải cả bảng khi gặp biểu thức không dịch được (trừ ở `Select` cuối cùng). Đó là thiết kế có chủ ý để bạn thấy vấn đề sớm.

**Quy tắc thực hành với EF Core:**

1. Giữ `IQueryable<T>` trong khi còn **lọc, sắp xếp, phân trang, chiếu (`Select`)**.
2. **Chiếu sớm** (`Select` chỉ cột cần) → SQL chỉ lấy cột đó.
3. Materialize **một lần** ở cuối bằng `ToListAsync()`/`FirstOrDefaultAsync()`...
4. Dùng `AsEnumerable()` **có chủ đích** khi cần logic C# mà DB không làm được — và chỉ sau khi đã lọc bớt dữ liệu.
5. Không trả `IQueryable<T>` ra khỏi tầng data access nếu không muốn tầng trên tự ghép query (tranh luận "repository có/không" ở [Data Access nâng cao](../08-aspnet-core/07-data-access-advanced.md)).

### Hiệu năng LINQ

- LINQ to Objects có **chi phí nhỏ**: cấp phát iterator, gọi delegate cho mỗi phần tử. Với đa số code nghiệp vụ, không đáng kể; .NET 8–10 đã tối ưu mạnh (vectorize `Sum`/`Min`/`Max` trên array, tránh cấp phát khi nguồn là `List`/array).
- Trong **vòng lặp nóng** (hàng triệu lần/giây), vòng `for`/`foreach` tay hoặc `Span<T>` vẫn nhanh hơn — đo bằng BenchmarkDotNet ([Bài 14](14-performance-memory.md)) trước khi tối ưu.
- Lỗi hiệu năng thật sự thường là **thuật toán**: `Where` bên trong vòng lặp (O(n²)) thay vì `ToDictionary`/`ToLookup` một lần; `Count()` thay `Any()`; multiple enumeration.

```csharp
// ❌ O(n × m): với mỗi line, duyệt lại toàn bộ Books
var titles1 = Orders.SelectMany(o => o.Lines).Select(l => Books.First(b => b.Id == l.BookId).Title);

// ✅ O(n + m): dựng dictionary một lần
var bookById = Books.ToDictionary(b => b.Id);
var titles2 = Orders.SelectMany(o => o.Lines).Select(l => bookById[l.BookId].Title);
```

> 💡 **PLINQ** (`.AsParallel()`) chia việc cho nhiều core — chỉ có lợi với tác vụ **CPU-bound, dữ liệu lớn**. Không dùng cho I/O hay trong ASP.NET Core request (tranh thread pool). Chi tiết ở [Bài 13](13-concurrency.md).

## ⚠️ Lỗi thường gặp & Best practices

1. **Multiple enumeration** của query tốn kém → `ToList()` một lần, hoặc nhận `IReadOnlyCollection<T>`.
2. **`Count() > 0`** thay vì `Any()`.
3. **`First()` khi có thể không có phần tử** → `InvalidOperationException: Sequence contains no elements`. Dùng `FirstOrDefault()` + kiểm tra null.
4. **`Single()` dùng như `First()`** → ném khi dữ liệu có nhiều hơn một phần tử khớp. Chỉ dùng `Single` khi thật sự kỳ vọng đúng một.
5. **`OrderBy(...).OrderBy(...)`** → tiêu chí đầu bị bỏ. Dùng `ThenBy`.
6. **Gọi `ToList()` quá sớm** trên `IQueryable` (hoặc trả `IEnumerable` từ repository) → tải cả bảng rồi lọc trong RAM.
7. **Dùng method C# tự viết trong query EF Core** → lỗi "could not be translated".
8. **Side effect trong `Select`/`Where`** (ghi log, sửa state) → chạy lại mỗi lần duyệt, hoặc không chạy nếu không ai duyệt. LINQ dành cho truy vấn; việc có side effect dùng `foreach`.
9. **Lookup trong vòng lặp bằng `Where`/`First`** → O(n²). Dựng `ToDictionary`/`ToLookup` trước.
10. **Query syntax lẫn method syntax rối rắm** → chọn một phong cách chủ đạo (thường là method syntax), dùng query syntax cho join/let phức tạp.

## 💼 Câu hỏi phỏng vấn

**1. Deferred execution là gì? Operator nào chạy ngay?**
<details><summary>Đáp án</summary>

Phần lớn operator (`Where`, `Select`, `OrderBy`, `GroupBy`...) chỉ dựng pipeline, không chạy cho tới khi kết quả được duyệt. Mỗi lần duyệt chạy lại từ nguồn với dữ liệu và giá trị biến capture tại thời điểm đó. Các operator trả về giá trị cụ thể chạy ngay: `ToList`, `ToArray`, `ToDictionary`, `ToLookup`, `Count`, `Sum`, `Any`, `First`, `Single`, `Max`, `Aggregate`...
</details>

**2. Multiple enumeration là gì, gây hại thế nào?**
<details><summary>Đáp án</summary>

Duyệt cùng một `IEnumerable` (chưa materialize) nhiều lần → toàn bộ pipeline chạy lại mỗi lần: gọi DB/API/đọc file lặp lại, tốn CPU, kết quả có thể khác nhau giữa các lần, hoặc nguồn chỉ đọc một lần sẽ trả rỗng/ném. Cách xử lý: materialize một lần bằng `ToList()`/`ToArray()`, hoặc thiết kế method nhận `IReadOnlyCollection<T>`.
</details>

**3. `IEnumerable<T>` khác `IQueryable<T>` thế nào?**
<details><summary>Đáp án</summary>

`IEnumerable<T>` dùng extension của `Enumerable`, nhận delegate `Func<>`, chạy trong bộ nhớ. `IQueryable<T>` dùng extension của `Queryable`, nhận `Expression<Func<>>` — cây biểu thức mà provider (EF Core) dịch sang ngôn ngữ khác (SQL) và chạy ở nguồn dữ liệu. Ghép thêm operator lên `IQueryable` vẫn được dịch vào cùng truy vấn; một khi đã chuyển sang `IEnumerable` (vd. qua `AsEnumerable()` hoặc kiểu trả về), mọi operator sau chạy trong RAM.
</details>

**4. `First`, `FirstOrDefault`, `Single`, `SingleOrDefault` khác nhau ra sao?**
<details><summary>Đáp án</summary>

`First`: phần tử đầu, ném nếu rỗng. `FirstOrDefault`: phần tử đầu hoặc `default` nếu rỗng. `Single`: ném nếu rỗng **hoặc** có nhiều hơn một. `SingleOrDefault`: `default` nếu rỗng, ném nếu nhiều hơn một. `Single` dùng khi tra theo khóa duy nhất (vừa lấy vừa kiểm tra dữ liệu); với EF Core, `Single` sinh `LIMIT 2` còn `First` sinh `LIMIT 1`.
</details>

**5. `GroupBy` khác `ToLookup` thế nào?**
<details><summary>Đáp án</summary>

`GroupBy` deferred: trả `IEnumerable<IGrouping<K,T>>`, chạy khi duyệt và chạy lại mỗi lần duyệt. `ToLookup` immediate: chạy ngay, trả `ILookup<K,T>` tra cứu O(1) theo key, key không tồn tại trả nhóm rỗng thay vì ném. Dùng `ToLookup` khi cần tra cứu nhiều lần theo key.
</details>

**6. Vì sao EF Core báo lỗi "could not be translated"? Xử lý thế nào?**
<details><summary>Đáp án</summary>

Lambda trong `IQueryable` là expression tree; EF Core chỉ dịch được các member/method nó biết (property được map, toán tử, một số method của `string`, `Math`, `DateTime`, `EF.Functions`...). Gọi method C# tự viết hoặc API không hỗ trợ thì không dịch được sang SQL. Xử lý: viết lại biểu thức bằng phần dịch được, hoặc lọc trước ở DB rồi gọi `AsEnumerable()` có chủ đích để chạy phần còn lại trong bộ nhớ.
</details>

**7. LINQ khác Java Stream API ở điểm nào?**
<details><summary>Đáp án</summary>

LINQ là extension method trên mọi `IEnumerable<T>`, không cần `.stream()`/`collect()`; query có thể duyệt lại (chạy lại từ đầu), còn Java stream chỉ dùng một lần. LINQ có query syntax kiểu SQL và `IQueryable<T>` để dịch sang ngôn ngữ truy vấn khác nhờ expression tree. Tên operator khác: `Where`/`Select`/`SelectMany`/`Aggregate` ↔ `filter`/`map`/`flatMap`/`reduce`.
</details>

**8. `Select` khác `SelectMany`?**
<details><summary>Đáp án</summary>

`Select` biến mỗi phần tử thành đúng một phần tử (1 → 1). `SelectMany` biến mỗi phần tử thành một chuỗi rồi làm phẳng tất cả (1 → nhiều) — dùng cho dữ liệu lồng nhau như `Orders → Lines`; tương đương `from ... from ...` trong query syntax và `flatMap` trong Java.
</details>

## 🏋️ Bài tập

Dùng `SampleData` ở đầu bài (có thể thêm dữ liệu).

**Cơ bản**
1. Lấy tiêu đề các sách xuất bản sau 2005, sắp xếp theo năm giảm dần rồi theo tiêu đề; viết bằng cả method syntax và query syntax.
2. Tính: tổng số sách đã bán, khách hàng có nhiều đơn nhất, cuốn sách rẻ nhất (`MinBy`), có sách nào giá trên 500k không (`Any`).

**Trung bình**
3. Doanh thu theo từng `Category` (join `Orders → Lines → Books`), sắp xếp giảm dần, in dạng bảng.
4. Top 3 sách bán chạy theo tổng số lượng, kèm tên tác giả.
5. Liệt kê **mọi** tác giả và số đơn hàng có sách của họ (kể cả tác giả 0 đơn) — dùng `GroupJoin` hoặc left join.
6. Viết method `PagedResult<Book> GetPage(IEnumerable<Book> source, int page, int size, string? sortBy)` hỗ trợ sắp xếp theo `title`/`price`/`year`.

**Nâng cao**
7. Viết extension method `WhereIf<T>(this IEnumerable<T> source, bool condition, Func<T, bool> predicate)` và phiên bản cho `IQueryable<T>` nhận `Expression<Func<T, bool>>`. Giải thích vì sao cần hai phiên bản.
8. Tự viết `MyWhere`, `MySelect`, `MyTake` bằng `yield return`; chứng minh (bằng `Console.WriteLine` trong lambda) tính lazy và short-circuit khi ghép `MyWhere(...).MySelect(...).MyTake(2)`.
9. Dùng `AsQueryable()` tạo query có `Where` + `OrderBy` + `Select`, in `query.Expression`, rồi viết một `ExpressionVisitor` đếm số `MethodCallExpression` trong cây. Đây là bước đầu để hiểu EF Core dịch query thế nào.

## 🔗 Tài liệu tham khảo

- [Language Integrated Query (LINQ) overview](https://learn.microsoft.com/dotnet/csharp/linq/)
- [Standard query operators overview](https://learn.microsoft.com/dotnet/csharp/linq/standard-query-operators/)
- [Classification of standard query operators by manner of execution](https://learn.microsoft.com/dotnet/csharp/linq/get-started/introduction-to-linq-queries#classification-of-standard-query-operators-by-manner-of-execution)
- [Query syntax and method syntax in LINQ](https://learn.microsoft.com/dotnet/csharp/linq/get-started/write-linq-queries)
- [System.Linq.Enumerable](https://learn.microsoft.com/dotnet/api/system.linq.enumerable) · [System.Linq.Queryable](https://learn.microsoft.com/dotnet/api/system.linq.queryable)
- [EF Core — Client vs. Server evaluation](https://learn.microsoft.com/ef/core/querying/client-eval)
- [EF Core — How queries work](https://learn.microsoft.com/ef/core/querying/how-query-works)
- [What's new in .NET 10 — LINQ (LeftJoin/RightJoin)](https://learn.microsoft.com/dotnet/core/whats-new/dotnet-10/libraries)
