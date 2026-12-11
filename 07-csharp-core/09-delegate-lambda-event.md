# Bài 9: Delegate, Lambda & Event

> Giai đoạn C#-1: C# Core · [← Bài trước](08-generics.md) · [Roadmap](ROADMAP.md) · [Bài sau →](10-linq.md)

## 🎯 Mục tiêu

Sau bài này bạn sẽ:

- Hiểu **delegate** là gì: một kiểu đại diện cho "tham chiếu tới method", và multicast delegate.
- Dùng thành thạo các delegate dựng sẵn `Func<>`, `Action<>`, `Predicate<T>`.
- Viết **lambda** (expression/statement), hiểu **closure** và cái bẫy capture biến.
- Biết khi nào dùng **local function** thay lambda.
- Dùng **`event`** theo chuẩn .NET (`EventHandler<TEventArgs>`), tránh memory leak do quên hủy đăng ký.
- Biết sự tồn tại của `Expression<Func<...>>` — nền tảng để LINQ dịch sang SQL ở [Bài 10](10-linq.md).

## 🧰 Chuẩn bị

- [Bài 3: OOP](03-oop.md), [Bài 8: Generics](08-generics.md) (đọc hiểu `Func<T, TResult>`, `in`/`out`).

## 📚 Lý thuyết

### Delegate là gì?

**Là gì?** Delegate là một **kiểu** (type) mô tả chữ ký method: tham số nào, trả về gì. Một biến delegate giữ **tham chiếu tới một (hoặc nhiều) method** khớp chữ ký đó và có thể gọi nó như gọi hàm.

**Tại sao?** Để **truyền hành vi như dữ liệu**: method sắp xếp nhận "cách so sánh", service nhận "cách tính giảm giá", button nhận "việc cần làm khi click".

```csharp
namespace Bookstore.Pricing;

// 1. Khai báo kiểu delegate
public delegate decimal DiscountRule(decimal price, int quantity);

public static class Discounts
{
    // 2. Các method khớp chữ ký
    public static decimal None(decimal price, int qty) => price * qty;
    public static decimal Bulk(decimal price, int qty) => qty >= 10 ? price * qty * 0.9m : price * qty;
}

public class Checkout
{
    // 3. Nhận delegate như tham số
    public decimal Total(decimal price, int qty, DiscountRule rule) => rule(price, qty);
}
```

```csharp
using Bookstore.Pricing;

var checkout = new Checkout();
DiscountRule rule = Discounts.Bulk;                 // method group → delegate
Console.WriteLine(checkout.Total(100_000m, 12, rule));                       // 1080000.0
Console.WriteLine(checkout.Total(100_000m, 12, Discounts.None));             // 1200000
Console.WriteLine(checkout.Total(100_000m, 12, (p, q) => p * q - 50_000m));  // lambda: 1150000
```

Bên dưới, delegate là một **class** do compiler sinh (kế thừa `System.MulticastDelegate`), chứa `Target` (object, `null` nếu method static) và `Method`. Gọi `rule(a, b)` thực chất là `rule.Invoke(a, b)`.

### Multicast delegate

Delegate có thể giữ **danh sách** method (invocation list). Dùng `+=` / `-=`:

```csharp
Action<string> notify = msg => Console.WriteLine($"[Email] {msg}");
notify += msg => Console.WriteLine($"[SMS] {msg}");
notify += msg => Console.WriteLine($"[Log] {msg}");

notify("Đơn ORD-1 đã giao");       // gọi cả 3 theo thứ tự đăng ký
Console.WriteLine(notify.GetInvocationList().Length);   // 3
```

Lưu ý:

- Delegate **bất biến**: `+=` tạo delegate mới (giống string).
- Nếu delegate có giá trị trả về, multicast chỉ trả kết quả của method **cuối cùng**.
- Một method ném exception → các method sau **không chạy**.

### Func, Action, Predicate

Thay vì tự khai báo `delegate` cho mọi chữ ký, .NET có sẵn các delegate generic:

| Delegate | Chữ ký | Ví dụ |
|---|---|---|
| `Action` | `() → void` | `Action log = () => Console.WriteLine("hi");` |
| `Action<T1..T16>` | `(T1..) → void` | `Action<Book> print = b => Console.WriteLine(b.Title);` |
| `Func<TResult>` | `() → TResult` | `Func<DateTime> now = () => DateTime.UtcNow;` |
| `Func<T1..T16, TResult>` | `(T1..) → TResult` | `Func<Book, decimal> priceOf = b => b.Price;` |
| `Predicate<T>` | `T → bool` | `Predicate<Book> isCheap = b => b.Price < 100_000m;` |

```csharp
public record Book(string Title, decimal Price, int Year);

public static class BookFilters
{
    // Higher-order function: nhận và trả về function
    public static Func<Book, bool> PublishedAfter(int year) => b => b.Year > year;

    public static Func<Book, bool> And(Func<Book, bool> a, Func<Book, bool> b) => x => a(x) && b(x);

    public static List<Book> Where(IEnumerable<Book> books, Func<Book, bool> predicate)
    {
        var result = new List<Book>();
        foreach (var book in books)
            if (predicate(book)) result.Add(book);
        return result;
    }
}
```

```csharp
List<Book> books =
[
    new("Clean Code", 350_000m, 2008),
    new("DDD", 520_000m, 2003),
    new("Refactoring 2nd", 400_000m, 2018),
];

var modernAndCheap = BookFilters.And(BookFilters.PublishedAfter(2005), b => b.Price <= 400_000m);
foreach (var b in BookFilters.Where(books, modernAndCheap))
    Console.WriteLine(b.Title);     // Clean Code, Refactoring 2nd
```

> 💡 Quy ước hiện đại: dùng `Func`/`Action` trong API. Chỉ tự khai báo `delegate` khi muốn **tên có nghĩa** trong domain, cần tham số `ref`/`out`/`params`, hoặc cho event cũ. `Predicate<T>` chỉ còn trong API cũ (`List.Find`, `RemoveAll`); LINQ dùng `Func<T, bool>`. Hai kiểu này **không** tự chuyển đổi cho nhau dù cùng chữ ký.

> ☕ **So với Java:** Java dùng **functional interface** (`Function<T,R>`, `Consumer<T>`, `Supplier<T>`, `Predicate<T>`, `BiFunction`...) — mỗi chữ ký một interface có tên riêng, và lambda gán được cho bất kỳ interface một-method nào. C# có kiểu riêng là **delegate**: `Func<...>`/`Action<...>` phủ hết mọi số lượng tham số (tới 16), có multicast, và là nền tảng của `event`. Xem [Lambda bên Java](../01-java-core/09-lambda.md).

### Lambda expression

```csharp
// Expression lambda: một biểu thức, tự return
Func<int, int> square = x => x * x;

// Nhiều tham số / không tham số
Func<decimal, int, decimal> lineTotal = (price, qty) => price * qty;
Action hello = () => Console.WriteLine("Hello");

// Statement lambda: khối lệnh
Func<string, string> slug = title =>
{
    var lower = title.Trim().ToLowerInvariant();
    return string.Join('-', lower.Split(' ', StringSplitOptions.RemoveEmptyEntries));
};

// Ghi rõ kiểu tham số khi compiler không suy được
Func<object, string> describe = (object o) => o.ToString() ?? "";

// Discard tham số không dùng
Func<int, int, int> first = (a, _) => a;

// Natural type (C# 10+): var suy ra Func<string, int>
var length = (string s) => s.Length;

// Default parameter cho lambda (C# 12+)
var greet = (string name = "bạn") => $"Xin chào {name}";
Console.WriteLine(greet());                // Xin chào bạn

// static lambda (C# 9+): cấm capture biến bên ngoài → chắc chắn không cấp phát closure
Func<int, int> twice = static x => x * 2;

// Async lambda
Func<Task<string>> load = async () =>
{
    await Task.Delay(10);
    return "done";
};
```

C# 14+ cho phép dùng modifier (`ref`, `out`, `in`, `scoped`) trên tham số lambda **mà không cần ghi kiểu**:

```csharp
delegate bool TryParser<T>(string text, out T result);

// Trước C# 14: phải ghi đủ kiểu khi có out
TryParser<int> p1 = (string text, out int result) => int.TryParse(text, out result);
// C# 14+:
TryParser<int> p2 = (text, out result) => int.TryParse(text, out result);
```

### Closure: lambda "bắt" biến bên ngoài

Lambda có thể dùng biến local của method bao quanh. Compiler **chuyển biến đó ra một class ẩn** (display class) để nó sống tiếp sau khi method kết thúc.

```csharp
static Func<int> MakeCounter()
{
    int count = 0;                 // biến bị capture
    return () => ++count;          // lambda giữ tham chiếu tới BIẾN, không phải giá trị
}

var counter = MakeCounter();
Console.WriteLine(counter());      // 1
Console.WriteLine(counter());      // 2  — count vẫn sống
```

Compiler sinh ra đại khái:

```
class <>c__DisplayClass0      ← object trên heap
{
    public int count;
    public int <MakeCounter>b__0() => ++this.count;
}
MakeCounter(): var d = new <>c__DisplayClass0(); d.count = 0; return d.<MakeCounter>b__0;
```

Hai hệ quả quan trọng:

1. **Capture biến, không capture giá trị** — biến đổi sau đó thì lambda thấy giá trị mới.
2. **Cấp phát heap** — mỗi lần tạo closure là một object. Trong code nóng (hàng triệu lần/giây), dùng `static` lambda hoặc truyền state qua tham số.

**Cái bẫy kinh điển — vòng lặp `for`:**

```csharp
var actions = new List<Action>();
for (int i = 0; i < 3; i++)
    actions.Add(() => Console.Write(i + " "));
actions.ForEach(a => a());          // 3 3 3   ← cả 3 lambda dùng CHUNG một biến i

var fixedActions = new List<Action>();
for (int i = 0; i < 3; i++)
{
    int copy = i;                   // biến mới cho mỗi vòng
    fixedActions.Add(() => Console.Write(copy + " "));
}
fixedActions.ForEach(a => a());     // 0 1 2

var foreachActions = new List<Action>();
foreach (var n in new[] { 0, 1, 2 })
    foreachActions.Add(() => Console.Write(n + " "));
foreachActions.ForEach(a => a());   // 0 1 2   ← từ C# 5, foreach tạo biến mới mỗi vòng
```

### Local function

Hàm khai báo **bên trong** method. Khi nào dùng thay lambda?

```csharp
namespace Bookstore.Pricing;

public static class OrderCalculator
{
    public static decimal Total(IReadOnlyList<(decimal Price, int Qty)> lines, decimal vatRate)
    {
        ArgumentOutOfRangeException.ThrowIfNegative(vatRate);

        decimal subtotal = 0;
        foreach (var line in lines)
            subtotal += LineTotal(line.Price, line.Qty);

        return WithVat(subtotal);

        // Local function: gọi được trước khi khai báo, có tên rõ ràng
        static decimal LineTotal(decimal price, int qty) => price * qty;   // static: không capture
        decimal WithVat(decimal amount) => amount * (1 + vatRate);           // capture vatRate
    }
}
```

| | Lambda | Local function |
|---|---|---|
| Có tên, gọi trước khi khai báo | Không | **Có** |
| Đệ quy | Phải khai báo biến trước | Tự nhiên |
| Capture biến | Luôn cấp phát display **class** (heap) | Nếu không bị chuyển thành delegate → dùng **struct**, không cấp phát |
| Generic, `yield`, `params` | Hạn chế | **Có** |
| Truyền như giá trị (`Func<>`) | Tự nhiên | Được (method group) |

Mẫu hay dùng: **validate sớm cho iterator/async** — tham số được kiểm tra ngay khi gọi, thay vì lúc bắt đầu duyệt:

```csharp
static IEnumerable<int> Range(int start, int count)
{
    ArgumentOutOfRangeException.ThrowIfNegative(count);   // chạy NGAY khi gọi Range(...)
    return Iterate();

    IEnumerable<int> Iterate()
    {
        for (int i = 0; i < count; i++) yield return start + i;
    }
}
```

### Event

**Vấn đề:** nếu `Order` công khai một field `public Action<Order>? StatusChanged;`, code bên ngoài có thể:
- Gán đè `order.StatusChanged = null;` → xóa mất subscriber của người khác.
- Tự gọi `order.StatusChanged(order)` → giả mạo sự kiện.

**Giải pháp:** từ khóa `event` bọc delegate, bên ngoài **chỉ được `+=` và `-=`**; chỉ class khai báo mới **raise** được.

Chuẩn .NET cho event: delegate `EventHandler<TEventArgs>` với chữ ký `(object? sender, TEventArgs e)`.

```csharp
namespace Bookstore.Domain;

public enum OrderStatus { Pending, Paid, Shipped, Cancelled }

public sealed class OrderStatusChangedEventArgs(OrderStatus oldStatus, OrderStatus newStatus) : EventArgs
{
    public OrderStatus OldStatus { get; } = oldStatus;
    public OrderStatus NewStatus { get; } = newStatus;
}

public class Order(string id)
{
    public string Id { get; } = id;
    public OrderStatus Status { get; private set; } = OrderStatus.Pending;

    // Khai báo event
    public event EventHandler<OrderStatusChangedEventArgs>? StatusChanged;

    public void ChangeStatus(OrderStatus newStatus)
    {
        if (newStatus == Status) return;
        var old = Status;
        Status = newStatus;
        OnStatusChanged(new OrderStatusChangedEventArgs(old, newStatus));
    }

    // Quy ước: protected virtual OnXxx để lớp con can thiệp
    protected virtual void OnStatusChanged(OrderStatusChangedEventArgs e) =>
        StatusChanged?.Invoke(this, e);       // ?. : không ai đăng ký thì bỏ qua (thread-safe snapshot)
}
```

```csharp
using Bookstore.Domain;

var order = new Order("ORD-42");

EventHandler<OrderStatusChangedEventArgs> emailHandler = (sender, e) =>
    Console.WriteLine($"[Email] {((Order)sender!).Id}: {e.OldStatus} → {e.NewStatus}");

order.StatusChanged += emailHandler;
order.StatusChanged += (_, e) => Console.WriteLine($"[Audit] {e.NewStatus}");

order.ChangeStatus(OrderStatus.Paid);
// [Email] ORD-42: Pending → Paid
// [Audit] Paid

order.StatusChanged -= emailHandler;        // hủy đăng ký — cần giữ tham chiếu handler
order.ChangeStatus(OrderStatus.Shipped);    // chỉ còn [Audit] Shipped

// order.StatusChanged = null;              // ❌ lỗi compile: bên ngoài chỉ được += / -=
// order.StatusChanged?.Invoke(...);        // ❌ lỗi compile
```

```
         Publisher (Order)                     Subscribers
   ┌──────────────────────────┐        ┌─────────────────────┐
   │ event StatusChanged ─────┼──ref──►│ EmailNotifier       │
   │   (invocation list)  ────┼──ref──►│ AuditLogger         │
   └──────────────────────────┘        └─────────────────────┘
   Publisher GIỮ tham chiếu tới subscriber → subscriber không được GC
   chừng nào publisher còn sống và chưa -=
```

> ⚠️ **Memory leak kinh điển:** object sống ngắn (vd. một view, một scoped service) đăng ký vào event của object sống lâu (singleton, static) mà không `-=` → không bao giờ được GC. Luôn hủy đăng ký trong `Dispose()`. Lambda ẩn danh không giữ tham chiếu thì **không thể** `-=` — hãy lưu vào biến.

**Event trong backend hiện đại?** Event C# hợp với **thông báo trong cùng process, đồng bộ** (UI, plugin, hook của thư viện). Trong ASP.NET Core, phần lớn nhu cầu "khi A xảy ra thì làm B" được giải quyết bằng DI + interface (`IOrderPlacedHandler`), domain event dispatcher, hoặc message queue ([Background & Messaging](../08-aspnet-core/11-background-messaging.md)) — vì event handler đồng bộ, khó test, và không chạy được `async` đúng cách (handler `async void` nuốt lỗi — xem [Bài 6](06-exception.md)).

### Expression tree: lambda dạng dữ liệu

Cùng một lambda có thể biên dịch thành **hai thứ khác nhau** tùy kiểu đích:

```csharp
using System.Linq.Expressions;

Func<Book, bool> asCode = b => b.Price > 300_000m;              // code IL, chạy được
Expression<Func<Book, bool>> asData = b => b.Price > 300_000m;  // CÂY dữ liệu mô tả biểu thức

Console.WriteLine(asData);              // b => (b.Price > 300000)
Console.WriteLine(asData.Body.NodeType); // GreaterThan

var compiled = asData.Compile();        // biến cây thành delegate để chạy
Console.WriteLine(compiled(new Book("DDD", 520_000m, 2003)));   // True
```

```
      Expression<Func<Book,bool>>
               Lambda
          ┌──────┴──────┐
     Parameter b    GreaterThan
                    ┌─────┴─────┐
              Member .Price   Constant 300000
```

Vì là **dữ liệu**, thư viện như EF Core có thể đọc cây này và **dịch sang SQL** `WHERE Price > 300000`. Đây chính là khác biệt giữa `IEnumerable<T>` (nhận `Func`) và `IQueryable<T>` (nhận `Expression<Func>`) mà [Bài 10: LINQ](10-linq.md) sẽ giải thích.

## ⚠️ Lỗi thường gặp & Best practices

1. **Gọi event/delegate null** → `NullReferenceException`. Luôn dùng `handler?.Invoke(...)`.
2. **Quên `-=`** handler của object sống ngắn trên publisher sống lâu → memory leak.
3. **`-=` một lambda viết lại** (`order.StatusChanged -= (s, e) => ...`) → không gỡ được gì vì là delegate khác. Lưu handler vào biến/method.
4. **Capture biến vòng lặp `for`** → mọi lambda thấy giá trị cuối. Copy ra biến local trong thân vòng lặp.
5. **Capture `this` hoặc object lớn ngoài ý muốn** trong lambda sống lâu (cache, timer) → giữ cả object graph trong bộ nhớ.
6. **Closure trong code nóng** → cấp phát liên tục. Dùng `static` lambda, truyền state qua tham số (nhiều API có overload `(state, ...)`).
7. **`async void` event handler** ném exception → crash process. Bọc `try/catch` toàn bộ thân handler.
8. **Dùng multicast `Func<T>`** rồi mong lấy kết quả của tất cả → chỉ nhận kết quả cuối. Duyệt `GetInvocationList()` nếu thật sự cần.
9. **Public field delegate thay vì `event`** → bên ngoài gán đè/gọi trộm được.

## 💼 Câu hỏi phỏng vấn

**1. Delegate là gì? Khác gì con trỏ hàm trong C/C++?**
<details><summary>Đáp án</summary>

Delegate là một kiểu tham chiếu type-safe đại diện cho method có chữ ký xác định; một instance giữ `Target` (object, hoặc null với static method) và `Method`, có thể giữ nhiều method (multicast). Khác con trỏ hàm: kiểm tra kiểu lúc compile, giữ được cả instance (bound method), là object được GC quản lý, hỗ trợ multicast và variance.
</details>

**2. `Func`, `Action`, `Predicate` khác nhau thế nào?**
<details><summary>Đáp án</summary>

`Action<...>`: không trả giá trị. `Func<..., TResult>`: trả `TResult` (tham số kiểu cuối cùng là kiểu trả về). `Predicate<T>`: nhận `T` trả `bool` — cùng chữ ký với `Func<T, bool>` nhưng là kiểu khác, không gán trực tiếp cho nhau; chủ yếu xuất hiện trong API cũ của `List<T>`.
</details>

**3. Closure là gì? Compiler hiện thực thế nào?**
<details><summary>Đáp án</summary>

Closure là lambda/local function dùng biến của scope bao quanh. Compiler chuyển các biến bị capture thành field của một class ẩn (display class), cả method chứa và lambda cùng truy cập field đó → lambda capture **biến** (thấy thay đổi), và biến sống lâu hơn method. Tạo closure cấp phát một object trên heap.
</details>

**4. Vì sao lambda trong vòng lặp `for` in ra cùng một giá trị?**
<details><summary>Đáp án</summary>

Biến `i` của `for` được khai báo một lần cho cả vòng lặp; mọi lambda capture cùng một biến, nên khi chạy (sau vòng lặp) đều thấy giá trị cuối. Sửa bằng cách copy sang biến local khai báo trong thân vòng lặp. `foreach` từ C# 5 đã tạo biến mới cho mỗi vòng nên không bị.
</details>

**5. `event` khác một field delegate public thế nào?**
<details><summary>Đáp án</summary>

`event` chỉ cho code bên ngoài `+=`/`-=`; chỉ class khai báo mới gán và gọi (raise) được. Field delegate public cho phép bên ngoài gán đè (xóa subscriber khác) hoặc tự gọi (giả mạo sự kiện). `event` cũng cho phép tùy biến `add`/`remove` accessor.
</details>

**6. Event có thể gây memory leak như thế nào?**
<details><summary>Đáp án</summary>

Publisher giữ tham chiếu tới subscriber qua invocation list. Nếu publisher sống lâu (singleton, static) và subscriber sống ngắn mà không `-=`, subscriber không bao giờ được GC. Phòng tránh: hủy đăng ký trong `Dispose`, tránh lambda ẩn danh khi cần gỡ, hoặc dùng weak event pattern.
</details>

**7. `Func<T, bool>` khác `Expression<Func<T, bool>>` thế nào?**
<details><summary>Đáp án</summary>

`Func<T,bool>` là delegate — code đã biên dịch, chỉ gọi được. `Expression<Func<T,bool>>` là cây biểu thức — dữ liệu mô tả lambda, có thể duyệt, phân tích, dịch sang ngôn ngữ khác (SQL) hoặc `Compile()` thành delegate. `IQueryable<T>` (EF Core) nhận expression để sinh SQL; `IEnumerable<T>` nhận delegate để chạy trong bộ nhớ.
</details>

**8. Khi nào dùng local function thay vì lambda?**
<details><summary>Đáp án</summary>

Khi logic phụ chỉ dùng trong một method và cần tên rõ ràng, đệ quy, generic, `yield`, hoặc muốn tránh cấp phát (local function capture biến bằng struct nếu không bị chuyển thành delegate; `static` local function không capture gì). Mẫu phổ biến: validate tham số ngay lập tức rồi trả về iterator/async local function.
</details>

## 🏋️ Bài tập

**Cơ bản**
1. Viết `delegate decimal ShippingFee(decimal orderTotal)` và 3 chiến lược: miễn phí trên 500k, phí cố định 30k, 5% tổng đơn. Viết method `Checkout(decimal total, ShippingFee fee)`.
2. Viết lại bài 1 dùng `Func<decimal, decimal>`. Lưu các chiến lược vào `Dictionary<string, Func<decimal, decimal>>` và chọn theo tên.

**Trung bình**
3. Viết `Compose<A, B, C>(Func<A, B> f, Func<B, C> g)` trả `Func<A, C>`; dùng nó ghép `Trim → ToLower → Slugify` cho tiêu đề sách.
4. Viết `Memoize<TIn, TOut>(Func<TIn, TOut> f) where TIn : notnull` trả về hàm có cache kết quả (closure giữ `Dictionary`). Thử với hàm tính phí chậm (`Thread.Sleep`).
5. Tạo class `Inventory` có event `LowStock` (`EventHandler<LowStockEventArgs>` mang ISBN và số lượng còn). Raise khi tồn kho < 5. Viết 2 subscriber và một subscriber tự hủy đăng ký sau lần nhận đầu tiên.

**Nâng cao**
6. Viết class `OrderMonitor : IDisposable` đăng ký vào event của một `Order` singleton; chứng minh (bằng `WeakReference` + `GC.Collect()`) rằng không gọi `Dispose` thì monitor không được thu hồi, gọi `Dispose` (có `-=`) thì được.
7. Viết method `Where(IEnumerable<Book>, Expression<Func<Book, bool>>)` in ra cây biểu thức (`NodeType` từng nút) trước khi `Compile()` và lọc. Thử với `b => b.Price > 100 && b.Year < 2010`.
8. Viết `Retry(Func<Task> action, int maxAttempts, Func<Exception, bool> shouldRetry)` dùng async lambda, chờ tăng dần giữa các lần thử.

## 🔗 Tài liệu tham khảo

- [Delegates (C# programming guide)](https://learn.microsoft.com/dotnet/csharp/programming-guide/delegates/)
- [Lambda expressions and anonymous functions](https://learn.microsoft.com/dotnet/csharp/language-reference/operators/lambda-expressions)
- [Local functions](https://learn.microsoft.com/dotnet/csharp/programming-guide/classes-and-structs/local-functions)
- [Events (C# programming guide)](https://learn.microsoft.com/dotnet/csharp/programming-guide/events/)
- [Standard .NET event patterns](https://learn.microsoft.com/dotnet/csharp/event-pattern)
- [Expression trees](https://learn.microsoft.com/dotnet/csharp/advanced-topics/expression-trees/)
- [What's new in C# 14](https://learn.microsoft.com/dotnet/csharp/whats-new/csharp-14)
