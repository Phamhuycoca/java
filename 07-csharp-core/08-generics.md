# Bài 8: Generics

> Giai đoạn C#-1: C# Core · [← Bài trước](07-collections.md) · [Roadmap](ROADMAP.md) · [Bài sau →](09-delegate-lambda-event.md)

## 🎯 Mục tiêu

Sau bài này bạn sẽ:

- Hiểu **vì sao** cần generics: type safety + không boxing + tái sử dụng code.
- Viết generic class, generic interface, generic method; hiểu type inference.
- Dùng **constraint** (`where T : ...`) để gọi được member của `T`.
- Hiểu **covariance** (`out`) và **contravariance** (`in`) — vì sao `IEnumerable<Book>` gán được cho `IEnumerable<object>` mà `List<Book>` thì không.
- Hiểu **reified generics** trong .NET: `typeof(T)`, `new T()`, static field riêng cho từng kiểu, và khác biệt với type erasure của Java.
- Biết tới **generic math** (`INumber<T>`) cho thư viện tính toán.

## 🧰 Chuẩn bị

- [Bài 3: OOP](03-oop.md) (interface, kế thừa), [Bài 7: Collections](07-collections.md) (đã dùng `List<T>`, `Dictionary<K,V>`).

## 📚 Lý thuyết

### Vì sao cần generics?

Trước .NET 2.0, collection lưu `object`:

```csharp
using System.Collections;

var list = new ArrayList();
list.Add(42);          // boxing: int → object trên heap
list.Add("hello");     // không ai ngăn — trộn kiểu thoải mái
int x = (int)list[0]!; // unboxing + ép kiểu thủ công
int y = (int)list[1]!; // 💥 InvalidCastException lúc RUNTIME
```

Với generics:

```csharp
var list = new List<int>();
list.Add(42);          // lưu int trực tiếp trong int[] — không boxing
// list.Add("hello");  // ❌ lỗi COMPILE
int x = list[0];       // không ép kiểu
```

| | `ArrayList` (object) | `List<T>` (generic) |
|---|---|---|
| Kiểm tra kiểu | Runtime (ép kiểu) | **Compile time** |
| Value type | Boxing mỗi phần tử | **Không boxing** |
| Đọc code | Không biết chứa gì | Rõ ràng: `List<Book>` |

### Generic class & interface

```csharp
namespace Bookstore.Common;

// Kết quả phân trang dùng chung cho mọi loại entity
public sealed class PagedResult<T>
{
    public IReadOnlyList<T> Items { get; }
    public int Page { get; }
    public int PageSize { get; }
    public int TotalCount { get; }
    public int TotalPages => (int)Math.Ceiling(TotalCount / (double)PageSize);

    public PagedResult(IReadOnlyList<T> items, int page, int pageSize, int totalCount)
    {
        Items = items;
        Page = page;
        PageSize = pageSize;
        TotalCount = totalCount;
    }
}

// Generic interface với hai tham số kiểu
public interface IRepository<TEntity, TKey>
{
    TEntity? GetById(TKey id);
    IReadOnlyList<TEntity> GetAll();
    void Add(TEntity entity);
}
```

Cách gọi kiểu với `record` cho gọn:

```csharp
public record Pair<TFirst, TSecond>(TFirst First, TSecond Second);

var p = new Pair<string, int>("Clean Code", 2008);
```

Quy ước đặt tên: `T` khi chỉ có một tham số; nhiều tham số thì `TKey`, `TValue`, `TEntity`, `TResult`...

### Generic method & type inference

```csharp
namespace Bookstore.Common;

public static class Guard
{
    public static T NotNull<T>(T? value, string name) where T : class =>
        value ?? throw new ArgumentNullException(name);
}

public static class CollectionUtils
{
    public static void Swap<T>(ref T a, ref T b) => (a, b) = (b, a);

    public static T? FirstOrNull<T>(IEnumerable<T> source, Func<T, bool> predicate) where T : class
    {
        foreach (var item in source)
            if (predicate(item)) return item;
        return null;
    }

    public static Dictionary<TKey, List<T>> GroupInto<T, TKey>(IEnumerable<T> source, Func<T, TKey> keySelector)
        where TKey : notnull
    {
        var result = new Dictionary<TKey, List<T>>();
        foreach (var item in source)
        {
            var key = keySelector(item);
            if (!result.TryGetValue(key, out var bucket))
                result[key] = bucket = [];
            bucket.Add(item);
        }
        return result;
    }
}
```

```csharp
int a = 1, b = 2;
CollectionUtils.Swap(ref a, ref b);              // compiler suy ra T = int
CollectionUtils.Swap<int>(ref a, ref b);         // ghi rõ cũng được

string[] titles = ["DDD", "Clean Code", "CLR via C#"];
var byFirstLetter = CollectionUtils.GroupInto(titles, t => t[0]);  // T = string, TKey = char
```

Compiler suy ra kiểu từ **tham số**, không suy ra từ kiểu trả về. `var x = Create<Book>();` phải ghi rõ vì không có tham số nào để suy.

### default(T)

Khi chưa biết `T` là value hay reference type, `default` cho giá trị mặc định tương ứng: `null` cho reference type, `0` cho `int`, `false` cho `bool`...

```csharp
static T FirstOrFallback<T>(IReadOnlyList<T> items, T fallback = default!) =>
    items.Count > 0 ? items[0] : fallback;
```

> ⚠️ Với nullable reference types, `T?` trên một `T` **không ràng buộc** có nghĩa "có thể là default" — với `int` thì `T?` vẫn là `int` (không phải `int?`). Muốn `Nullable<T>` thật thì cần `where T : struct`. Chi tiết nullable ở [Bài 11](11-nullable-pattern-matching.md).

### Constraint: `where T : ...`

Không có constraint, bên trong method bạn chỉ dùng được những gì `object` có. Constraint **cho phép** gọi member của `T` và **giới hạn** kiểu được truyền vào.

| Constraint | Ý nghĩa |
|---|---|
| `where T : class` | Reference type (non-nullable trong nullable context) |
| `where T : class?` | Reference type, có thể nullable |
| `where T : struct` | Value type non-nullable |
| `where T : notnull` | Bất kỳ kiểu non-nullable nào (hay dùng cho key) |
| `where T : unmanaged` | Value type không chứa reference (dùng với pointer, `Span` byte) |
| `where T : new()` | Có constructor public không tham số — phải đặt **cuối** |
| `where T : BaseClass` | Là / kế thừa `BaseClass` |
| `where T : IInterface` | Implement interface |
| `where T : U` | `T` là / kế thừa tham số kiểu khác `U` |
| `where T : allows ref struct` | **C# 13+** — "anti-constraint": cho phép `T` là `ref struct` như `Span<T>` |

```csharp
namespace Bookstore.Domain;

public interface IEntity<TKey> where TKey : notnull
{
    TKey Id { get; }
}

public record Book(Guid Id, string Title, decimal Price) : IEntity<Guid>;
public record Author(int Id, string Name) : IEntity<int>;

// Repository in-memory dùng cho mọi entity có Id
public class InMemoryRepository<TEntity, TKey>
    where TEntity : class, IEntity<TKey>
    where TKey : notnull
{
    private readonly Dictionary<TKey, TEntity> _store = [];

    public void Add(TEntity entity) => _store[entity.Id] = entity;   // gọi được .Id nhờ constraint

    public TEntity? GetById(TKey id) => _store.GetValueOrDefault(id);

    public IReadOnlyList<TEntity> GetAll() => [.. _store.Values];
}
```

```csharp
using Bookstore.Domain;

var books = new InMemoryRepository<Book, Guid>();
var id = Guid.NewGuid();
books.Add(new Book(id, "Clean Code", 350_000m));
Console.WriteLine(books.GetById(id)?.Title);    // Clean Code

// var bad = new InMemoryRepository<string, int>(); // ❌ string không implement IEntity<int>
```

Constraint với `IComparable<T>` — tìm max cho mọi kiểu so sánh được:

```csharp
static T Max<T>(IEnumerable<T> items) where T : IComparable<T>
{
    using var e = items.GetEnumerator();
    if (!e.MoveNext()) throw new InvalidOperationException("Danh sách rỗng");
    T max = e.Current;
    while (e.MoveNext())
        if (e.Current.CompareTo(max) > 0) max = e.Current;
    return max;
}

Console.WriteLine(Max([3, 9, 4]));                 // 9
Console.WriteLine(Max(["b", "a", "c"]));           // c
```

Constraint `new()` — factory đơn giản:

```csharp
static T CreateAndInit<T>(Action<T> init) where T : new()
{
    var obj = new T();
    init(obj);
    return obj;
}
```

### Reified generics: generic "thật" lúc runtime

Trong .NET, thông tin kiểu generic **tồn tại lúc runtime**. `List<int>` và `List<string>` là **hai kiểu khác nhau** trong CLR:

```
            Code IL: List<T>  (một bản duy nhất trong DLL)
                     │
          JIT tạo code máy khi dùng lần đầu:
     ┌───────────────┼──────────────────────────┐
 List<int>      List<double>          List<string>, List<Book>, List<object>...
 (code riêng)   (code riêng)          (DÙNG CHUNG một bản code cho mọi reference type,
  lưu int[]      lưu double[]          vì reference đều là con trỏ cùng kích thước)
```

- **Value type**: mỗi kiểu một bản code chuyên biệt → không boxing, nhanh như viết tay.
- **Reference type**: dùng chung code (tiết kiệm bộ nhớ), nhưng runtime vẫn biết `T` thật là gì.

Hệ quả thực tế:

```csharp
namespace Bookstore.Common;

public static class TypeInfo<T>
{
    // Static field RIÊNG cho mỗi closed type: TypeInfo<int>.Name khác TypeInfo<string>.Name
    public static readonly string Name = typeof(T).Name;
    public static int Counter;
}

public static class ReifiedDemo
{
    public static void Run()
    {
        Console.WriteLine(typeof(List<int>) == typeof(List<string>));   // False
        Console.WriteLine(typeof(List<int>).GetGenericArguments()[0]);  // System.Int32

        TypeInfo<int>.Counter++;
        TypeInfo<int>.Counter++;
        TypeInfo<string>.Counter++;
        Console.WriteLine($"{TypeInfo<int>.Counter} {TypeInfo<string>.Counter}");  // 2 1

        object o = new List<int>();
        Console.WriteLine(o is List<int>);      // True
        Console.WriteLine(o is List<string>);   // False — runtime phân biệt được

        Console.WriteLine(DescribeType<decimal>());   // Decimal là value type
    }

    static string DescribeType<T>() =>
        $"{typeof(T).Name} là {(typeof(T).IsValueType ? "value" : "reference")} type";
}
```

Kỹ thuật **generic static cache** dựa vào việc mỗi `T` có static field riêng — được dùng rất nhiều trong thư viện (serializer, mapper):

```csharp
// Mỗi T tính một lần duy nhất, các lần sau đọc field — không cần Dictionary<Type, ...>
static class PropertyNamesCache<T>
{
    public static readonly string[] Names = typeof(T).GetProperties().Select(p => p.Name).ToArray();
}
```

> ☕ **So với Java:** Java dùng **type erasure** — lúc runtime `List<Integer>` và `List<String>` đều chỉ là `List`. Vì vậy Java **không** làm được `new T()`, `T.class`, `instanceof List<String>`, `List<int>` (phải `List<Integer>` boxing), và không overload được `f(List<String>)` với `f(List<Integer>)`. C# làm được tất cả những điều đó. Đổi lại, Java có wildcard `? extends T` / `? super T` linh hoạt ở **chỗ dùng**, còn C# khai báo variance ở **chỗ định nghĩa** interface (`out T` / `in T`) — xem phần dưới. Đối chiếu [Generic bên Java](../01-java-core/08-generic.md).

### Covariance & Contravariance

Câu hỏi: `Book` là `object`, vậy `List<Book>` có phải là `List<object>` không?

```csharp
List<Book> books = [];
// List<object> objs = books;      // ❌ lỗi compile
// Nếu được phép: objs.Add("chuỗi") → nhét string vào list Book → phá type safety
```

**Không**, vì `List<T>` vừa **đọc** vừa **ghi** `T` → **invariant**. Nhưng nếu interface chỉ **xuất** `T` ra (đọc), thì việc gán là an toàn → **covariance**, đánh dấu `out T`:

```csharp
IEnumerable<Book> bookSeq = books;
IEnumerable<object> objSeq = bookSeq;   // ✅ IEnumerable<out T> — chỉ đọc ra T, an toàn
```

Ngược lại, interface chỉ **nhận** `T` vào → **contravariance**, đánh dấu `in T`:

```csharp
IComparer<object> byHash = Comparer<object>.Create((x, y) => x.GetHashCode().CompareTo(y.GetHashCode()));
IComparer<Book> bookComparer = byHash;  // ✅ IComparer<in T>: so sánh được object thì so được Book
```

```
         Covariance (out) — chiều gán CÙNG chiều kế thừa
   Book ──► object
   IEnumerable<Book> ──► IEnumerable<object>      Func<Book> ──► Func<object>

         Contravariance (in) — chiều gán NGƯỢC chiều kế thừa
   Book ──► object
   IComparer<Book> ◄── IComparer<object>          Action<Book> ◄── Action<object>
```

| Interface / delegate | Variance |
|---|---|
| `IEnumerable<out T>`, `IEnumerator<out T>`, `IReadOnlyList<out T>`, `IReadOnlyCollection<out T>` | Covariant |
| `IComparer<in T>`, `IEqualityComparer<in T>`, `IComparable<in T>`, `Action<in T>` | Contravariant |
| `Func<in T, out TResult>` | Cả hai |
| `List<T>`, `IList<T>`, `ICollection<T>`, `Dictionary<K,V>` | **Invariant** |

Tự khai báo variance (chỉ cho **interface** và **delegate**, không cho class):

```csharp
namespace Bookstore.Common;

public interface IReader<out T>        // T chỉ xuất hiện ở vị trí output
{
    T Read();
    // void Write(T item);             // ❌ lỗi compile: T là out, không được làm tham số
}

public interface IHandler<in T>        // T chỉ xuất hiện ở vị trí input
{
    void Handle(T message);
}
```

Ví dụ thực tế — một handler cho mọi sự kiện dùng được ở chỗ cần handler cho sự kiện cụ thể:

```csharp
using Bookstore.Common;

public record DomainEvent(DateTimeOffset OccurredAt);
public record OrderPlaced(Guid OrderId, DateTimeOffset OccurredAt) : DomainEvent(OccurredAt);

public class AuditHandler : IHandler<DomainEvent>
{
    public void Handle(DomainEvent e) => Console.WriteLine($"[AUDIT] {e.GetType().Name} lúc {e.OccurredAt:t}");
}

// IHandler<DomainEvent> → IHandler<OrderPlaced> nhờ "in T"
// IHandler<OrderPlaced> h = new AuditHandler();
// h.Handle(new OrderPlaced(Guid.NewGuid(), DateTimeOffset.UtcNow));
```

> ⚠️ **Array covariance** là "di sản" từ .NET 1.0 và **không an toàn**: `object[] arr = new string[1]; arr[0] = 42;` compile được nhưng ném `ArrayTypeMismatchException` lúc runtime. Đó cũng là lý do mỗi lần ghi vào mảng reference type, runtime phải kiểm tra kiểu. Variance của generic interface thì an toàn tuyệt đối vì compiler kiểm tra.

> 💡 Variance chỉ áp dụng cho **reference type**: `IEnumerable<int>` **không** gán được cho `IEnumerable<object>` (cần boxing, đổi biểu diễn bộ nhớ).

### Generic math (C# 11+, .NET 7+)

Trước đây không viết được `Sum<T>` cho mọi kiểu số vì không có constraint "có toán tử `+`". C# 11 thêm **static abstract member trong interface**, và .NET 7 dùng nó để định nghĩa `INumber<T>`, `IAdditionOperators<...>`...

```csharp
using System.Numerics;

static T SumAll<T>(IEnumerable<T> values) where T : INumber<T>
{
    T total = T.Zero;                 // gọi static member qua T
    foreach (var v in values)
        total += v;                   // toán tử + từ interface
    return total;
}

Console.WriteLine(SumAll([1, 2, 3]));                  // 6
Console.WriteLine(SumAll([1.5m, 2.25m]));              // 3.75
Console.WriteLine(SumAll([0.1, 0.2]));                 // 0.30000000000000004
```

Code nghiệp vụ backend hiếm khi cần tự viết generic math, nhưng nên biết vì LINQ `Sum`/`Average` và nhiều thư viện đã chuyển sang dùng nó.

### Một vài lưu ý thiết kế

- **Đừng generic hóa sớm.** `IRepository<T>` "cho mọi entity" nghe hay nhưng thường thành lớp trừu tượng rò rỉ khi dùng EF Core — sẽ bàn lại ở [Data Access nâng cao](../08-aspnet-core/07-data-access-advanced.md).
- **Static member trong generic class** được nhân bản cho từng `T` — có ích (cache) nhưng gây bất ngờ nếu bạn nghĩ nó dùng chung.
- **Overload theo generic**: `void Print(List<int>)` và `void Print(List<string>)` là hai overload hợp lệ trong C# (khác Java).
- **`nameof` với generic chưa đóng** — C# 14+ cho phép `nameof(List<>)` → `"List"`; trước đó phải viết `nameof(List<int>)`.

## ⚠️ Lỗi thường gặp & Best practices

1. **Dùng `ArrayList`/`Hashtable`/`object`** thay vì generic → boxing, lỗi runtime.
2. **So sánh `T` bằng `==`** khi không có constraint → lỗi compile (CS0019). Dùng `EqualityComparer<T>.Default.Equals(a, b)` — đúng cho cả value type, reference type, `IEquatable<T>`, không boxing.
   ```csharp
   static bool Same<T>(T a, T b) => EqualityComparer<T>.Default.Equals(a, b);
   ```
3. **Kiểm tra `value == null` với `T` không ràng buộc** → hợp lệ, nhưng luôn `false` khi `T` là value type non-nullable. Đó là hành vi đúng, chỉ cần biết.
4. **Quên `where TKey : notnull`** khi dùng `TKey` làm key của `Dictionary` → cảnh báo nullable.
5. **Lạm dụng `new()` constraint** để tạo object → khó test, bỏ qua DI. Ưu tiên truyền factory `Func<T>`.
6. **Mong đợi `List<Derived>` gán được cho `List<Base>`** → không được (invariant). Dùng `IEnumerable<Base>`/`IReadOnlyList<Base>` ở tham số.
7. **Gán mảng covariant rồi ghi** → `ArrayTypeMismatchException`.
8. **Static mutable field trong generic class** tưởng dùng chung → mỗi `T` một bản.

## 💼 Câu hỏi phỏng vấn

**1. Generics mang lại lợi ích gì?**
<details><summary>Đáp án</summary>

Type safety lúc compile (không ép kiểu, không lỗi `InvalidCastException` lúc runtime), hiệu năng (không boxing với value type nhờ JIT sinh code riêng), tái sử dụng code cho nhiều kiểu, và code tự mô tả (`List<Book>` rõ hơn `ArrayList`).
</details>

**2. Reified generics là gì? Khác type erasure của Java thế nào?**
<details><summary>Đáp án</summary>

Trong .NET, tham số kiểu tồn tại lúc runtime: `List<int>` và `List<string>` là hai kiểu khác nhau; `typeof(T)`, `new T()`, `is List<string>`, static field riêng cho từng `T` đều hoạt động. JIT sinh code riêng cho từng value type (không boxing) và dùng chung code cho reference type. Java xóa thông tin kiểu lúc compile (erasure), runtime chỉ thấy `List` thô, nên không làm được những điều trên và phải boxing `List<Integer>`.
</details>

**3. Covariance và contravariance là gì? Cho ví dụ.**
<details><summary>Đáp án</summary>

Covariance (`out T`): cho phép gán `I<Derived>` vào `I<Base>` khi `T` chỉ xuất hiện ở vị trí output — vd. `IEnumerable<Book>` → `IEnumerable<object>`, `Func<Book>` → `Func<object>`. Contravariance (`in T`): cho phép gán `I<Base>` vào `I<Derived>` khi `T` chỉ ở vị trí input — vd. `IComparer<object>` → `IComparer<Book>`, `Action<object>` → `Action<Book>`. Chỉ áp dụng cho interface/delegate và reference type.
</details>

**4. Vì sao `List<string>` không gán được cho `List<object>`?**
<details><summary>Đáp án</summary>

`List<T>` vừa đọc vừa ghi `T` nên invariant. Nếu cho phép, ta có thể `Add(42)` qua biến `List<object>` vào một list thực chất là `List<string>`, phá vỡ type safety. Muốn chỉ đọc thì dùng `IEnumerable<object>` hoặc `IReadOnlyList<object>` (covariant).
</details>

**5. Kể các loại constraint. `where T : class` khác `where T : notnull` thế nào?**
<details><summary>Đáp án</summary>

`class`, `class?`, `struct`, `notnull`, `unmanaged`, `new()`, base class, interface, tham số kiểu khác, và `allows ref struct` (C# 13+). `class` yêu cầu reference type (non-nullable); `notnull` cho phép cả value type lẫn reference type, miễn không nullable — phù hợp cho key của Dictionary.
</details>

**6. Làm sao so sánh bằng hai giá trị kiểu `T` trong generic method?**
<details><summary>Đáp án</summary>

Dùng `EqualityComparer<T>.Default.Equals(a, b)`: tự chọn `IEquatable<T>` nếu có (không boxing với struct), xử lý null. Không dùng `==` được vì compiler không biết `T` có toán tử `==` hay không; `object.Equals(a, b)` thì gây boxing với value type.
</details>

**7. Static field trong generic class hoạt động thế nào?**
<details><summary>Đáp án</summary>

Mỗi closed type (`Cache<int>`, `Cache<string>`) có bản static field riêng, được khởi tạo độc lập. Đây là nền tảng của kỹ thuật "generic static cache": tính toán một lần cho mỗi `T` (vd. reflection metadata) mà không cần `Dictionary<Type, ...>` và không cần lock.
</details>

## 🏋️ Bài tập

**Cơ bản**
1. Viết `Pair<TFirst, TSecond>` (dạng record) và generic method `Swap<TFirst, TSecond>(Pair<TFirst, TSecond>)` trả về `Pair<TSecond, TFirst>`.
2. Viết `Max<T>(params T[] items) where T : IComparable<T>` và thử với `int`, `string`, `DateOnly`.

**Trung bình**
3. Viết `InMemoryRepository<TEntity, TKey>` như bài học, thêm `Update`, `Delete`, `Find(Func<TEntity, bool>)`, và `GetPage(int page, int size)` trả `PagedResult<TEntity>`.
4. Viết `Result<T>` generic (ôn lại [Bài 6](06-exception.md)) và method `Map<TOut>(Func<T, TOut>)`, `Bind<TOut>(Func<T, Result<TOut>>)`.
5. Viết interface `IValidator<in T>` với `bool Validate(T item)`. Viết `NotNullValidator : IValidator<object>` và chứng minh nó dùng được như `IValidator<Book>`.

**Nâng cao**
6. Viết generic static cache `CsvHeader<T>` sinh dòng header CSV từ tên property của `T` (reflection chạy đúng một lần cho mỗi `T`). Đo thời gian gọi 1 triệu lần so với gọi reflection trực tiếp.
7. Dùng generic math viết `Average<T>(IEnumerable<T>) where T : INumber<T>` và `Clamp<T>(T value, T min, T max)`. Thử với `int`, `decimal`, `double`.
8. Viết `EventBus` đơn giản: `Subscribe<TEvent>(IHandler<TEvent>)`, `Publish<TEvent>(TEvent e)`; đảm bảo handler đăng ký cho `DomainEvent` cũng nhận được `OrderPlaced` (gợi ý: duyệt các handler và kiểm tra `is IHandler<TEvent>`).

## 🔗 Tài liệu tham khảo

- [Generic classes and methods](https://learn.microsoft.com/dotnet/csharp/fundamentals/types/generics)
- [Constraints on type parameters](https://learn.microsoft.com/dotnet/csharp/programming-guide/generics/constraints-on-type-parameters)
- [Covariance and contravariance in generics](https://learn.microsoft.com/dotnet/standard/generics/covariance-and-contravariance)
- [Generics in the runtime](https://learn.microsoft.com/dotnet/csharp/programming-guide/generics/generics-in-the-run-time)
- [Generic math](https://learn.microsoft.com/dotnet/standard/generics/math)
- [Differences between C++ templates and C# generics](https://learn.microsoft.com/dotnet/csharp/programming-guide/generics/differences-between-cpp-templates-and-csharp-generics)
