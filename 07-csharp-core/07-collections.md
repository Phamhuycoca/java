# Bài 7: Collections ⭐

> Giai đoạn C#-1: C# Core · [← Bài trước](06-exception.md) · [Roadmap](ROADMAP.md) · [Bài sau →](08-generics.md)

## 🎯 Mục tiêu

Sau bài này bạn sẽ:

- Nắm **cây interface** của `System.Collections.Generic`: `IEnumerable<T>`, `ICollection<T>`, `IList<T>`, `IDictionary<K,V>` và nhóm `IReadOnly*`.
- Chọn đúng cấu trúc: array, `List<T>`, `Dictionary<K,V>`, `HashSet<T>`, `Queue<T>`/`Stack<T>`, `PriorityQueue`, `Sorted*`.
- Hiểu cơ chế bên trong `List<T>` (mảng + capacity) và `Dictionary<K,V>` (bucket + entries).
- Viết đúng `Equals`/`GetHashCode`, dùng `IEqualityComparer<T>`, `IComparer<T>`/`IComparable<T>`.
- Dùng **collection expression** `[...]` (C# 12+), **immutable** và **frozen** collections.
- Biết nên **nhận và trả về** kiểu collection nào trong API.

## 🧰 Chuẩn bị

- [Bài 2: Cú pháp & hệ thống kiểu](02-syntax-types.md) (value type vs reference type), [Bài 4: struct, record, enum](04-struct-record-enum.md) (record equality).
- Generics mới dùng ở mức "`List<Book>` là danh sách Book" — chi tiết ở [Bài 8](08-generics.md).

Dữ liệu mẫu dùng xuyên suốt bài:

```csharp
namespace Bookstore.Domain;

public record Author(int Id, string Name);
public record Book(string Isbn, string Title, int AuthorId, decimal Price, int Year);
```

## 📚 Lý thuyết

### Bức tranh tổng thể

**Là gì?** Namespace `System.Collections.Generic` chứa các cấu trúc dữ liệu **generic, type-safe**. (Namespace `System.Collections` cũ — `ArrayList`, `Hashtable` — chứa `object`, phải ép kiểu và boxing: **đừng dùng** trong code mới.)

```
                          IEnumerable<T>            ← chỉ duyệt được (foreach, LINQ)
                 ┌──────────────┼──────────────────────────┐
         ICollection<T>   IReadOnlyCollection<T>      (LINQ chạy trên mọi IEnumerable)
     (Count, Add, Remove,   (Count)
      Contains, Clear)          │
     ┌──────┼──────────┐    ┌───┴──────────────┬─────────────────────┐
  IList<T> ISet<T>  IDictionary<K,V>  IReadOnlyList<T>  IReadOnlyDictionary<K,V>  IReadOnlySet<T>
  (index)   │        (key→value)      (index, chỉ đọc)
     │      │             │
  T[]     HashSet<T>   Dictionary<K,V>         List<T> implement CẢ IList<T> và IReadOnlyList<T>
  List<T> SortedSet<T> SortedDictionary<K,V>   Dictionary implement CẢ IDictionary và IReadOnlyDictionary
                       SortedList<K,V>

  Không thuộc ICollection<T>: Queue<T>, Stack<T>, PriorityQueue<TElement,TPriority>
  (chỉ IEnumerable + IReadOnlyCollection) · LinkedList<T> (ICollection<T>)
```

> ☕ **So với Java:** Ý tưởng giống [Collections Framework](../01-java-core/07-collections.md) nhưng tên khác: `ArrayList` → `List<T>`, `HashMap` → `Dictionary<K,V>`, `TreeMap` → `SortedDictionary<K,V>`, `ArrayDeque` → `Queue<T>`/`Stack<T>`. Khác biệt lớn: C# tách **read-only interface** (`IReadOnlyList<T>`) ra khỏi interface ghi, thay vì để `add()` ném `UnsupportedOperationException` lúc runtime. Generic trong C# là **reified** nên `List<int>` lưu `int` thật, **không boxing** như `List<Integer>`.

### Array

Kích thước **cố định**, liên tục trong bộ nhớ, truy cập O(1). Là nền tảng của gần như mọi collection khác.

```csharp
int[] stock = new int[3];                  // [0, 0, 0] — giá trị mặc định
string[] titles = ["Clean Code", "DDD"];   // collection expression (C# 12+)
int[,] grid = new int[2, 3];               // mảng 2 chiều (rectangular)
int[][] jagged = [[1, 2], [3, 4, 5]];      // mảng của mảng

Console.WriteLine(titles.Length);          // 2
Console.WriteLine(titles[^1]);             // DDD   — index từ cuối (C# 8+)
Console.WriteLine(string.Join(",", stock[1..])); // 0,0 — range, tạo mảng MỚI

Array.Sort(titles);
Array.Resize(ref stock, 5);                // thực chất tạo mảng mới rồi copy
```

Dùng array khi kích thước biết trước và không đổi, hoặc trong code hiệu năng cao (kết hợp `Span<T>` — [Bài 14](14-performance-memory.md)). Còn lại: `List<T>`.

### List&lt;T&gt;

**Bên trong** là một mảng `T[] _items` + `int _size`. Khi đầy, cấp mảng mới **gấp đôi** và copy sang.

```
Count = 4, Capacity = 4          Add("E") → Capacity 8, copy 4 phần tử cũ
[ A | B | C | D ]          ──►   [ A | B | C | D | E | _ | _ | _ ]
```

| Thao tác | Độ phức tạp |
|---|---|
| `list[i]`, gán `list[i] = x` | O(1) |
| `Add(x)` | O(1) amortized |
| `Insert(0, x)`, `RemoveAt(0)` | O(n) — dịch phần tử |
| `Contains(x)`, `IndexOf(x)`, `Remove(x)` | O(n) — duyệt tuyến tính |
| `Sort()` | O(n log n) — introsort, **không stable** |

```csharp
using Bookstore.Domain;

List<Book> books =
[
    new("978-0132350884", "Clean Code", 1, 350_000m, 2008),
    new("978-0321125217", "Domain-Driven Design", 2, 520_000m, 2003),
];

books.Add(new("978-1617294549", "Microservices Patterns", 3, 480_000m, 2018));
books.Insert(0, new("978-0201633610", "Design Patterns", 4, 400_000m, 1994));

Console.WriteLine(books.Count);                         // 4
Console.WriteLine(books[^1].Title);                     // Microservices Patterns

Book? cheap = books.Find(b => b.Price < 400_000m);       // phần tử đầu tiên khớp, hoặc null
int removed = books.RemoveAll(b => b.Year < 2000);      // xóa theo điều kiện, trả số đã xóa
books.Sort((a, b) => a.Price.CompareTo(b.Price));       // sắp xếp tại chỗ
bool hasDdd = books.Exists(b => b.Title.Contains("Design"));

var big = new List<Book>(capacity: 10_000);             // biết trước kích thước → tránh resize nhiều lần
```

> 💡 Khi biết trước số phần tử (đọc từ DB, map từ list khác), truyền `capacity` để tránh ~log₂(n) lần cấp phát + copy.

### Dictionary&lt;TKey, TValue&gt;

Bảng băm key → value, `get/add/remove` trung bình **O(1)**. Cấu trúc bên trong khác `HashMap` của Java: **hai mảng** — `buckets` (chỉ số) và `entries` (dữ liệu, xử lý collision bằng **chaining qua chỉ số `next`** ngay trong mảng, không tạo node object).

```
key "978-1" ─► GetHashCode() = 0x5A3F ─► bucket = hash % buckets.Length = 2

buckets:  [ -1 | -1 |  3 | -1 | 0 ]          (chỉ số vào entries, 1-based trong code thật)
                       │
entries:  [0] {hash, next=-1, key "978-9", value ...}
          [1] {...}
          [2] {...}
          [3] {hash 0x5A3F, next=1, key "978-1", value ...} ──next──► entries[1] (cùng bucket)
```

- Tìm key: tính hash → bucket → đi theo chuỗi `next`, so sánh **hash rồi `Equals`**.
- Khi đầy: resize lên **số nguyên tố** kế tiếp ≥ 2×, rehash toàn bộ.
- **Thứ tự duyệt không được đảm bảo** (thực tế thường theo thứ tự chèn nếu chưa từng `Remove`, nhưng **đừng dựa vào**).
- Key **không được `null`**; value thì được.

```csharp
var stock = new Dictionary<string, int>
{
    ["978-0132350884"] = 12,
    ["978-0321125217"] = 3,
};

stock["978-1617294549"] = 7;            // thêm hoặc ghi đè
stock.Add("978-0201633610", 1);         // Add ném ArgumentException nếu key đã có
bool added = stock.TryAdd("978-0201633610", 99);   // false, không ném

// ❌ stock["không-có"] → KeyNotFoundException
// ✅ TryGetValue: một lần tra cứu, không ném
if (stock.TryGetValue("978-0321125217", out var qty))
    Console.WriteLine($"Còn {qty} cuốn");

int unknown = stock.GetValueOrDefault("không-có");    // 0

foreach (var (isbn, count) in stock)                  // deconstruct KeyValuePair
    Console.WriteLine($"{isbn}: {count}");

stock.Remove("978-0201633610");
```

Đếm tần suất / gom nhóm — kiểu code viết hằng ngày:

```csharp
using System.Runtime.InteropServices;
using Bookstore.Domain;

static Dictionary<int, int> CountBooksByAuthor(IEnumerable<Book> books)
{
    var counts = new Dictionary<int, int>();
    foreach (var b in books)
    {
        // Cách 1 — dễ đọc, 2 lần tra cứu:
        // counts[b.AuthorId] = counts.GetValueOrDefault(b.AuthorId) + 1;

        // Cách 2 — 1 lần tra cứu, trả ref tới ô value (nhanh nhất)
        ref int slot = ref CollectionsMarshal.GetValueRefOrAddDefault(counts, b.AuthorId, out _);
        slot++;
    }
    return counts;
}
```

> 💡 Thực tế LINQ `GroupBy`/`CountBy` (.NET 9+) viết gọn hơn — xem [Bài 10](10-linq.md). Dùng vòng lặp tay khi cần hiệu năng.

**Dictionary với key là string không phân biệt hoa thường:** truyền comparer.

```csharp
var categories = new Dictionary<string, int>(StringComparer.OrdinalIgnoreCase)
{
    ["Programming"] = 10,
};
Console.WriteLine(categories["PROGRAMMING"]);  // 10
```

### HashSet&lt;T&gt;

Tập hợp **không trùng**, `Add/Contains/Remove` O(1). Bên trong giống `Dictionary` nhưng chỉ có key.

```csharp
var tags = new HashSet<string>(StringComparer.OrdinalIgnoreCase) { "csharp", "dotnet" };
Console.WriteLine(tags.Add("CSharp"));   // false — đã có (không phân biệt hoa thường)

var a = new HashSet<int> { 1, 2, 3, 4 };
var b = new HashSet<int> { 3, 4, 5 };
a.IntersectWith(b);                      // a = {3, 4}   (giao — sửa tại chỗ)
a.UnionWith([7, 8]);                     // a = {3, 4, 7, 8}
Console.WriteLine(a.IsSupersetOf([3, 4])); // True
```

> ⚠️ `list.Contains(x)` trong vòng lặp là O(n²). Cần kiểm tra tồn tại nhiều lần → chuyển sang `HashSet` trước (`list.ToHashSet()`).

### Queue, Stack, PriorityQueue, LinkedList

```csharp
// FIFO — hàng đợi đơn cần xử lý
var pending = new Queue<string>();
pending.Enqueue("ORD-1");
pending.Enqueue("ORD-2");
Console.WriteLine(pending.Dequeue());                  // ORD-1
if (pending.TryDequeue(out var next)) Console.WriteLine(next); // ORD-2, không ném khi rỗng

// LIFO — undo, duyệt cây
var history = new Stack<string>();
history.Push("Thêm sách");
history.Push("Đổi giá");
Console.WriteLine(history.Pop());                      // Đổi giá
Console.WriteLine(history.Peek());                     // Thêm sách

// Min-heap theo priority (.NET 6+) — đơn VIP (priority nhỏ) xử lý trước
var orders = new PriorityQueue<string, int>();
orders.Enqueue("ORD-thường", 5);
orders.Enqueue("ORD-VIP", 1);
orders.Enqueue("ORD-gấp", 2);
while (orders.TryDequeue(out var id, out var priority))
    Console.WriteLine($"{id} ({priority})");           // VIP(1), gấp(2), thường(5)

// Max-heap: đảo comparer
var maxHeap = new PriorityQueue<string, int>(Comparer<int>.Create((x, y) => y.CompareTo(x)));
```

| Cấu trúc | Đặc điểm | Dùng khi |
|---|---|---|
| `Queue<T>` | FIFO, circular array | BFS, hàng đợi xử lý (một thread) |
| `Stack<T>` | LIFO, array | Undo, parse biểu thức, DFS |
| `PriorityQueue<TElement, TPriority>` | Binary heap (thực ra 4-ary), không FIFO khi cùng priority | Top-K, lập lịch, Dijkstra |
| `LinkedList<T>` | Danh sách liên kết đôi, `LinkedListNode<T>` | Hiếm — LRU cache (kèm Dictionary trỏ tới node) |

Đa luồng → **không** dùng các class trên; dùng `ConcurrentQueue<T>`, `ConcurrentDictionary<K,V>`, `Channel<T>` ở [Bài 13: Concurrency](13-concurrency.md).

### Sorted collections

| | `SortedDictionary<K,V>` | `SortedList<K,V>` | `SortedSet<T>` |
|---|---|---|---|
| Cấu trúc | Red-Black tree | **Hai mảng** đã sắp xếp | Red-Black tree |
| Tra cứu | O(log n) | O(log n) (binary search) | O(log n) |
| Chèn/xóa | O(log n) | O(n) — dịch mảng | O(log n) |
| Bộ nhớ | Nhiều node | Gọn | Nhiều node |
| Dùng khi | Thêm/xóa nhiều | Dữ liệu ít thay đổi, cần index | Tập có thứ tự, range query |

```csharp
// Bảng giảm giá theo ngưỡng tổng tiền
var discountTiers = new SortedSet<decimal> { 0m, 500_000m, 1_000_000m, 2_000_000m };
decimal total = 1_250_000m;
decimal tier = discountTiers.GetViewBetween(0m, total).Max;    // 1_000_000 — ngưỡng lớn nhất ≤ total
Console.WriteLine(tier);
```

> 💡 .NET 9+ có thêm `OrderedDictionary<TKey,TValue>` generic: giữ **thứ tự chèn** và truy cập được theo index — tương đương `LinkedHashMap` của Java.

### Collection expression (C# 12+) và spread

Một cú pháp `[...]` cho mọi loại collection — compiler chọn cách khởi tạo tối ưu cho kiểu đích:

```csharp
int[] ids = [1, 2, 3];
List<string> names = ["An", "Bình"];
HashSet<int> set = [1, 2, 2, 3];                  // {1, 2, 3}
IReadOnlyList<int> readOnly = [4, 5];             // compiler chọn implementation phù hợp
Span<byte> buffer = [0x01, 0x02];
List<int> empty = [];                             // thay cho new List<int>()

int[] merged = [.. ids, 99, .. readOnly];         // spread: 1, 2, 3, 99, 4, 5
```

Giới hạn: phải có **kiểu đích** (`var x = [1, 2];` **lỗi** — compiler không biết tạo gì). `Dictionary` chưa có cú pháp `[k: v]` (tính tới C# 14 vẫn chỉ là đề xuất); hiện vẫn dùng collection initializer `new() { [k] = v }`.

C# 13+ còn cho `params` nhận **mọi kiểu collection**, không chỉ array:

```csharp
// C# 13+: params với ReadOnlySpan → không cấp phát mảng khi gọi
static decimal Sum(params ReadOnlySpan<decimal> prices)
{
    decimal total = 0;
    foreach (var p in prices) total += p;
    return total;
}
Console.WriteLine(Sum(100m, 200m, 300m));
```

### Equals & GetHashCode

`Dictionary`, `HashSet`, `Contains`, `Distinct` đều dựa trên **equality**:

1. Tính `GetHashCode()` để tìm bucket.
2. So `Equals()` để xác nhận.

**Hợp đồng:** `a.Equals(b)` ⟹ `a.GetHashCode() == b.GetHashCode()`. Ngược lại không cần.

Mặc định:

| Kiểu | `Equals` mặc định |
|---|---|
| `class` | **Reference equality** — cùng object mới bằng |
| `record` / `record struct` | **Value equality** — so tất cả property (compiler sinh code) |
| `struct` | So từng field bằng reflection — **chậm**, nên override hoặc dùng `record struct` |
| `string` | So nội dung (ordinal) |

```csharp
namespace Bookstore.Domain;

// Class: tự override — identity theo ISBN
public sealed class BookEntity(string isbn, string title) : IEquatable<BookEntity>
{
    public string Isbn { get; } = isbn;
    public string Title { get; set; } = title;      // mutable, KHÔNG tham gia equality

    public bool Equals(BookEntity? other) =>
        other is not null && Isbn == other.Isbn;

    public override bool Equals(object? obj) => Equals(obj as BookEntity);
    public override int GetHashCode() => Isbn.GetHashCode();
}
```

```csharp
using Bookstore.Domain;

var set = new HashSet<BookEntity> { new("978-1", "Clean Code") };
Console.WriteLine(set.Contains(new BookEntity("978-1", "Tên khác")));   // True — cùng ISBN

// record: equality có sẵn, nhiều field → dùng HashCode.Combine nếu tự viết
var b1 = new Book("978-1", "Clean Code", 1, 350_000m, 2008);
var b2 = b1 with { };                                                  // bản sao
Console.WriteLine(b1 == b2);                                            // True
```

Khi muốn **so sánh theo cách khác** mà không sửa class → `IEqualityComparer<T>`:

```csharp
using Bookstore.Domain;

public sealed class BookByTitleComparer : IEqualityComparer<Book>
{
    public bool Equals(Book? x, Book? y) =>
        string.Equals(x?.Title, y?.Title, StringComparison.OrdinalIgnoreCase);

    public int GetHashCode(Book obj) =>
        StringComparer.OrdinalIgnoreCase.GetHashCode(obj.Title);
}

// var uniqueTitles = new HashSet<Book>(books, new BookByTitleComparer());
```

> ⚠️ Không dùng object **mutable** làm key rồi sửa field tham gia `GetHashCode` — object "lạc" khỏi bucket, `ContainsKey` trả `false` dù object vẫn nằm trong đó. Record khai báo property `{ get; set; }` cũng gặp đúng vấn đề này — record làm key nên là bất biến.

### Sắp xếp: IComparable vs IComparer

- **`IComparable<T>`**: thứ tự **tự nhiên** trong chính class (`CompareTo`).
- **`IComparer<T>`**: thứ tự **bên ngoài**, tạo được nhiều cách so sánh.

Quy ước: âm (x < y), 0 (bằng), dương (x > y).

```csharp
using Bookstore.Domain;

List<Book> books =
[
    new("1", "DDD", 2, 520_000m, 2003),
    new("2", "Clean Code", 1, 350_000m, 2008),
    new("3", "Refactoring", 5, 350_000m, 2018),
];

// Comparison<T> lambda — nhanh gọn cho List.Sort
books.Sort((x, y) => x.Price.CompareTo(y.Price));

// Comparer đa tiêu chí: giá tăng dần, cùng giá thì năm giảm dần
var byPriceThenYearDesc = Comparer<Book>.Create((x, y) =>
{
    int c = x.Price.CompareTo(y.Price);
    return c != 0 ? c : y.Year.CompareTo(x.Year);
});
books.Sort(byPriceThenYearDesc);
books.ForEach(b => Console.WriteLine($"{b.Price} {b.Year} {b.Title}"));
// 350000 2018 Refactoring
// 350000 2008 Clean Code
// 520000 2003 DDD

var sortedByTitle = new SortedSet<Book>(books, Comparer<Book>.Create(
    (x, y) => string.Compare(x.Title, y.Title, StringComparison.Ordinal)));
```

> 💡 Trong code nghiệp vụ, thường dùng LINQ `OrderBy(...).ThenByDescending(...)` (stable, không sửa list gốc) thay vì `Comparer` tự viết — xem [Bài 10](10-linq.md). `List.Sort` hữu ích khi cần sắp xếp **tại chỗ** cho hiệu năng.

> ☕ **So với Java:** Không có `Comparator.comparing(...).thenComparing(...)` dựng sẵn trên `IComparer`; thay vào đó LINQ `OrderBy/ThenBy` đảm nhiệm vai trò này. `string.Compare` mặc định **phụ thuộc culture** — với key kỹ thuật (mã, ISBN) hãy dùng `StringComparison.Ordinal`.

### Read-only, Immutable, Frozen

Ba khái niệm **dễ nhầm**:

```
List<T> ──AsReadOnly()──► ReadOnlyCollection<T>   VIEW chỉ đọc: người giữ view không sửa được,
   │                                               nhưng ai giữ List gốc sửa → view thay đổi theo
   │
   ├──ToImmutableList()──► ImmutableList<T>         BẤT BIẾN thật: "sửa" trả về bản MỚI,
   │                                                bản cũ giữ nguyên (persistent, chia sẻ cấu trúc)
   │
   └──ToFrozenSet()/ToFrozenDictionary()──►         BẤT BIẾN + tối ưu ĐỌC (.NET 8+):
                                                    tạo chậm hơn, tra cứu nhanh hơn Dictionary
```

```csharp
using System.Collections.Frozen;
using System.Collections.Immutable;

var source = new List<string> { "a", "b" };

IReadOnlyList<string> view = source.AsReadOnly();
source.Add("c");
Console.WriteLine(view.Count);                 // 3 — view thấy thay đổi

ImmutableList<string> imm = [.. source];       // collection expression hỗ trợ Immutable*
ImmutableList<string> imm2 = imm.Add("d");     // bản mới
Console.WriteLine($"{imm.Count} {imm2.Count}"); // 3 4

// Dữ liệu tra cứu nạp một lần lúc khởi động, đọc hàng triệu lần → Frozen
FrozenDictionary<string, decimal> vatRates = new Dictionary<string, decimal>
{
    ["book"] = 0.05m,
    ["ebook"] = 0.10m,
}.ToFrozenDictionary();
Console.WriteLine(vatRates["book"]);           // 0.05
```

| Nhu cầu | Chọn |
|---|---|
| Trả về cho người gọi, không muốn họ sửa | `IReadOnlyList<T>` / `IReadOnlyDictionary<K,V>` |
| Chia sẻ giữa nhiều thread, cần "sửa" tạo bản mới (snapshot) | `ImmutableList<T>`, `ImmutableDictionary<K,V>` |
| Bảng tra cứu cố định (config, mapping, danh mục) đọc rất nhiều | `FrozenDictionary<K,V>`, `FrozenSet<T>` |

> ⚠️ `ImmutableList<T>` là **cây cân bằng**, `list[i]` là O(log n) và chậm hơn `List<T>` đáng kể. Cần mảng bất biến truy cập nhanh → `ImmutableArray<T>`.

### Chọn kiểu nào cho tham số và giá trị trả về?

Nguyên tắc: **nhận kiểu rộng nhất đủ dùng, trả kiểu cụ thể nhất bạn sẵn sàng cam kết.**

```csharp
using Bookstore.Domain;

public class Catalog
{
    private readonly List<Book> _books = [];

    // ✅ Trả read-only: người gọi không Add/Remove lén được vào state nội bộ
    public IReadOnlyList<Book> Books => _books;

    // ✅ Nhận IEnumerable nếu chỉ duyệt một lần
    public void AddRange(IEnumerable<Book> books) => _books.AddRange(books);

    // ✅ Nhận IReadOnlyCollection/IReadOnlyList nếu cần Count hoặc index
    public static decimal AveragePrice(IReadOnlyCollection<Book> books) =>
        books.Count == 0 ? 0 : books.Sum(b => b.Price) / books.Count;
}
```

> ⚠️ Trả `IReadOnlyList<T>` trỏ thẳng vào `_books` vẫn có thể bị ép kiểu ngược `(List<Book>)catalog.Books`. Muốn chặn tuyệt đối thì trả `_books.AsReadOnly()`. Trong đa số code nghiệp vụ, interface read-only là đủ.

### Tóm tắt chọn collection

```
Cần key → value? ── Có ──► Cần thứ tự key? ─ Có ─► SortedDictionary (hay sửa) / SortedList (ít sửa)
      │                       │ Không
      │                       ├─ Chỉ đọc sau khởi tạo? ─ Có ─► FrozenDictionary
      │                       ├─ Đa luồng? ─ Có ─► ConcurrentDictionary (Bài 13)
      │                       └─ Còn lại ─► Dictionary
      Không
      ▼
Không trùng / kiểm tra tồn tại nhanh? ── Có ──► HashSet (cần thứ tự → SortedSet)
      │ Không
      ▼
FIFO / LIFO / ưu tiên? ── Có ──► Queue / Stack / PriorityQueue
      │ Không
      ▼
Kích thước cố định, cần tối đa hiệu năng? ── Có ──► T[]  ── Không ──► List<T>
```

## ⚠️ Lỗi thường gặp & Best practices

1. **Sửa collection trong lúc `foreach`** → `InvalidOperationException: Collection was modified`.
   ```csharp
   foreach (var b in books) if (b.Price == 0) books.Remove(b);   // ❌
   books.RemoveAll(b => b.Price == 0);                           // ✅
   ```
   (Riêng `Dictionary`, từ .NET Core 3.0 được phép `Remove` trong lúc duyệt; nhưng `Add` thì không.)
2. **`dict[key]` khi không chắc key tồn tại** → `KeyNotFoundException`. Dùng `TryGetValue`.
3. **`ContainsKey` rồi `dict[key]`** → tra cứu hai lần. Dùng `TryGetValue`.
4. **`List.Contains` trong vòng lặp** → O(n²). Chuyển sang `HashSet`/`Dictionary`.
5. **Class làm key mà không override `Equals`/`GetHashCode`** → mỗi instance là một key riêng. Dùng `record` hoặc implement `IEquatable<T>`.
6. **So sánh string không chỉ định comparer** → bug hoa/thường, bug culture (vd. chữ "i" tiếng Thổ Nhĩ Kỳ). Key kỹ thuật dùng `StringComparer.Ordinal`/`OrdinalIgnoreCase`.
7. **Trả `List<T>` public từ class** → người ngoài sửa state nội bộ. Trả `IReadOnlyList<T>`.
8. **Dùng `ArrayList`, `Hashtable`** (non-generic) → boxing, ép kiểu, mất type safety.
9. **Dùng `Dictionary`/`List` từ nhiều thread** khi có ghi → hỏng cấu trúc bên trong (có thể vòng lặp vô hạn). Dùng concurrent collections hoặc lock.
10. **Dựa vào thứ tự duyệt của `Dictionary`/`HashSet`** → cần thứ tự thì sắp xếp, dùng `SortedDictionary` hoặc `OrderedDictionary` (.NET 9+).

## 💼 Câu hỏi phỏng vấn

**1. `List<T>` hoạt động bên trong thế nào? `Count` khác `Capacity`?**
<details><summary>Đáp án</summary>

`List<T>` bọc một mảng `T[]`. `Count` là số phần tử đang có, `Capacity` là độ dài mảng bên trong. Khi `Add` mà `Count == Capacity`, list cấp mảng mới gấp đôi và copy sang → `Add` O(1) amortized. Chèn/xóa ở đầu O(n) do dịch phần tử. Truyền `capacity` vào constructor khi biết trước kích thước để tránh resize.
</details>

**2. `Dictionary<K,V>` xử lý collision thế nào?**
<details><summary>Đáp án</summary>

Dùng hai mảng: `buckets` chứa chỉ số entry đầu tiên của mỗi bucket, `entries` chứa `{hashCode, next, key, value}`. Các entry cùng bucket nối với nhau qua trường `next` (chaining trong mảng, không tạo node object). Tìm key: hash → bucket → duyệt chuỗi, so hash trước rồi `Equals`. Khi đầy, resize lên số nguyên tố ≥ 2× và rehash.
</details>

**3. Vì sao override `Equals` phải override `GetHashCode`?**
<details><summary>Đáp án</summary>

Collection dạng hash dùng `GetHashCode` để chọn bucket trước, rồi mới gọi `Equals`. Nếu hai object bằng nhau theo `Equals` nhưng hash khác nhau, chúng rơi vào bucket khác nhau → `Contains`/`TryGetValue` trả sai, `HashSet` chứa bản trùng. Compiler cảnh báo CS0659 khi override `Equals` mà thiếu `GetHashCode`. `record` tự sinh cả hai.
</details>

**4. `IEnumerable<T>`, `ICollection<T>`, `IList<T>`, `IReadOnlyList<T>` khác nhau thế nào? Nên dùng cái nào làm tham số?**
<details><summary>Đáp án</summary>

`IEnumerable<T>`: chỉ duyệt tuần tự. `ICollection<T>`: thêm `Count`, `Add`, `Remove`, `Contains`. `IList<T>`: thêm truy cập theo index, `Insert`. `IReadOnlyList<T>`: `Count` + index nhưng không có phương thức ghi. Tham số: nhận kiểu rộng nhất đủ dùng (`IEnumerable<T>` nếu duyệt một lần, `IReadOnlyCollection/List` nếu cần Count/index — tránh enumerate nhiều lần). Trả về: kiểu read-only để không lộ state.
</details>

**5. `ReadOnlyCollection`, `ImmutableList` và `FrozenSet` khác nhau ra sao?**
<details><summary>Đáp án</summary>

`ReadOnlyCollection<T>` (từ `AsReadOnly()`) là **view** chỉ đọc trên list gốc — list gốc đổi thì view đổi. `ImmutableList<T>` bất biến thật, mỗi lần "sửa" trả bản mới và chia sẻ cấu trúc với bản cũ, an toàn đa luồng nhưng truy cập chậm hơn. `FrozenSet/FrozenDictionary` (.NET 8+) bất biến, tốn công khi tạo để tối ưu tốc độ đọc — hợp với dữ liệu tra cứu nạp một lần.
</details>

**6. `SortedDictionary` và `SortedList` khác nhau thế nào?**
<details><summary>Đáp án</summary>

Cả hai giữ key có thứ tự và tra cứu O(log n). `SortedDictionary` là cây Red-Black: chèn/xóa O(log n), tốn bộ nhớ cho node. `SortedList` là hai mảng sắp xếp: chèn/xóa O(n) do dịch mảng nhưng gọn bộ nhớ và truy cập theo index được. Dữ liệu ít thay đổi → `SortedList`; hay thêm/xóa → `SortedDictionary`.
</details>

**7. Vì sao `foreach` trên `List` mà gọi `Remove` lại ném exception?**
<details><summary>Đáp án</summary>

`List<T>` giữ một trường `_version` tăng mỗi khi sửa cấu trúc. Enumerator lưu version lúc bắt đầu và kiểm tra ở mỗi `MoveNext`; khác nhau → ném `InvalidOperationException` (fail-fast) để tránh hành vi khó đoán. Cách đúng: `RemoveAll(predicate)`, duyệt ngược bằng `for`, hoặc tạo list mới.
</details>

**8. Collection expression `[...]` có lợi gì so với `new List<int> { ... }`?**
<details><summary>Đáp án</summary>

Một cú pháp chung cho array, `List`, `Span`, `ImmutableArray`, interface như `IReadOnlyList<T>`...; compiler chọn cách khởi tạo tối ưu (biết trước kích thước, có thể không cấp phát với `Span`), hỗ trợ spread `..` để ghép collection. Cần kiểu đích rõ ràng (không dùng với `var`). Có từ C# 12.
</details>

## 🏋️ Bài tập

**Cơ bản**
1. Cho `List<Book>`, viết method trả `Dictionary<int, List<Book>>` gom sách theo `AuthorId` (không dùng LINQ). Sau đó in số sách của từng tác giả.
2. Cho chuỗi văn bản, đếm tần suất từng từ (không phân biệt hoa thường) bằng `Dictionary<string, int>` với `StringComparer.OrdinalIgnoreCase`; in theo thứ tự alphabet (`SortedDictionary`).

**Trung bình**
3. Viết class `Cart` giữ `Dictionary<string, int>` (ISBN → số lượng), có `Add`, `Remove`, `ChangeQuantity`, và property `Items` trả `IReadOnlyDictionary`. Đảm bảo không ai sửa được giỏ từ bên ngoài.
4. Viết `IEqualityComparer<Book>` coi hai sách là trùng nếu cùng `Title` + `Year` (không phân biệt hoa thường). Dùng nó với `HashSet<Book>` để loại trùng.
5. Kiểm tra chuỗi ngoặc `"{[()]}"` hợp lệ bằng `Stack<char>`.

**Nâng cao**
6. Cài **LRU cache** `LruCache<TKey, TValue>(int capacity)` với `Get`/`Put` O(1) bằng `Dictionary<TKey, LinkedListNode<...>>` + `LinkedList<...>`.
7. Tìm **top-K sách bán chạy** trong 1 triệu dòng đơn hàng bằng `Dictionary` + `PriorityQueue` kích thước K. So sánh thời gian với cách sort toàn bộ.
8. Benchmark (`Stopwatch`, 10 triệu lần tra cứu) `Dictionary<string,int>` vs `FrozenDictionary<string,int>` vs `ImmutableDictionary<string,int>` với 100 key. Giải thích kết quả.

## 🔗 Tài liệu tham khảo

- [Collections and data structures](https://learn.microsoft.com/dotnet/standard/collections/)
- [Selecting a collection class](https://learn.microsoft.com/dotnet/standard/collections/selecting-a-collection-class)
- [Collection expressions (C# 12)](https://learn.microsoft.com/dotnet/csharp/language-reference/operators/collection-expressions)
- [System.Collections.Frozen namespace](https://learn.microsoft.com/dotnet/api/system.collections.frozen)
- [System.Collections.Immutable namespace](https://learn.microsoft.com/dotnet/api/system.collections.immutable)
- [Object.GetHashCode — notes to implementers](https://learn.microsoft.com/dotnet/api/system.object.gethashcode)
- [Equality comparisons (C# guide)](https://learn.microsoft.com/dotnet/csharp/programming-guide/statements-expressions-operators/equality-comparisons)
- [Source code: Dictionary.cs (dotnet/runtime)](https://github.com/dotnet/runtime/blob/main/src/libraries/System.Private.CoreLib/src/System/Collections/Generic/Dictionary.cs)
