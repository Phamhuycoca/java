# Bài 2: Dependency Injection ⭐

> Giai đoạn C#-2: ASP.NET Core Backend · [← Bài trước](01-aspnet-core-hosting.md) · [Roadmap](ROADMAP.md) · [Bài sau →](03-web-api.md)

## 🎯 Mục tiêu

Sau bài này bạn sẽ:

- Hiểu DI container có sẵn của .NET: `IServiceCollection` (đăng ký) và `IServiceProvider` (resolve).
- Chọn đúng **lifetime**: Singleton, Scoped, Transient — và biết hậu quả của việc chọn sai.
- Nhận diện và sửa **captive dependency** (singleton giữ service scoped/transient).
- Xử lý nhiều implementation cho một interface: "last wins", `IEnumerable<T>`, **keyed services** (.NET 8+).
- Đăng ký bằng **factory**, dùng `TimeProvider` để code dễ test, dùng `IServiceScopeFactory` đúng cách.
- Thêm `IBookService` + `InMemoryBookService` vào `BookstoreApi`.

## 🧰 Chuẩn bị

**Kiến thức cần trước:** [Bài 1](01-aspnet-core-hosting.md); [OOP — interface, primary constructor](../07-csharp-core/03-oop.md); [Generics](../07-csharp-core/08-generics.md).

**Trạng thái BookstoreApi trước bài này:** project Web API vừa tạo, có `Program.cs` với `BookstoreOptions` (bind section `Bookstore`, validate khi start) và endpoint `GET /health`. Chưa có entity hay service nào.

## 📚 Lý thuyết

### 1. DI container của .NET

**Là gì?** Như bên Spring, *Dependency Injection* nghĩa là class không tự `new` dependency mà nhận chúng từ bên ngoài (qua constructor). Ai tạo và lắp ráp object? **DI container** có sẵn trong `Microsoft.Extensions.DependencyInjection`.

```
Pha cấu hình (builder)                         Pha chạy (app)
──────────────────────                         ─────────────────────────────────
IServiceCollection                             IServiceProvider (root)
 ├─ ServiceDescriptor(IBookService,              │
 │     InMemoryBookService, Singleton)           ├─ request 1 → scope 1 ─┐
 ├─ ServiceDescriptor(TimeProvider,     Build()  │                       ├─ resolve IBookService
 │     instance, Singleton)            ───────►  │                       │   → cần TimeProvider
 └─ ...                                          ├─ request 2 → scope 2  │   → tạo & inject
                                                 └─ ...                  └─ hết request: Dispose scope
```

**Ba cách đăng ký cơ bản:**

```csharp
// 1. Interface → implementation (container tự gọi constructor, tự inject tham số)
builder.Services.AddScoped<IBookService, BookService>();

// 2. Instance có sẵn (luôn là singleton)
builder.Services.AddSingleton(TimeProvider.System);

// 3. Factory — khi cần logic khởi tạo, đọc options, chọn implementation theo config
builder.Services.AddSingleton<IClockLabel>(sp =>
{
    var opts = sp.GetRequiredService<IOptions<BookstoreOptions>>().Value;
    return new ClockLabel(opts.StoreName, sp.GetRequiredService<TimeProvider>());
});
```

Và các biến thể hữu ích:

| API | Ý nghĩa |
|---|---|
| `TryAddScoped<IX, X>()` | Chỉ đăng ký nếu `IX` chưa có — dùng trong thư viện để không ghi đè lựa chọn của app |
| `AddScoped(typeof(IRepository<>), typeof(Repository<>))` | **Open generic**: một dòng cho mọi `IRepository<T>` |
| `Replace(ServiceDescriptor.Singleton<IX, Y>())` | Thay đăng ký cũ (hay dùng trong test) |
| `services.Configure<T>(...)` / `AddOptions<T>()` | Options pattern ([Bài 1](01-aspnet-core-hosting.md)) |

**Constructor injection** — với **primary constructor** (C# 12+) code rất gọn:

```csharp
public sealed class OrderService(IBookService books, TimeProvider time, ILogger<OrderService> logger)
{
    public async Task PlaceAsync(int bookId, CancellationToken ct)
    {
        var book = await books.GetByIdAsync(bookId, ct);
        logger.LogInformation("Đặt sách {BookId} lúc {Now}", bookId, time.GetUtcNow());
    }
}
```

Trong **Minimal API**, tham số handler có kiểu đã đăng ký trong DI được inject tự động (không cần `[FromServices]`):

```csharp
app.MapGet("/api/books/{id:int}", async (int id, IBookService books, CancellationToken ct) => ...);
//                                         ↑ route   ↑ DI           ↑ đặc biệt: RequestAborted
```

> ☕ **So với Spring:** .NET **không có component scanning** — mọi service phải đăng ký tường minh (hoặc dùng thư viện quét như Scrutor). Không có field injection hay `@Autowired`; constructor injection là cách duy nhất được container hỗ trợ (cộng thêm inject vào tham số handler/action). Xem [Spring Core](../02-spring-boot/01-spring-core.md) để đối chiếu.

### 2. Lifetime: Singleton, Scoped, Transient

| Lifetime | Tạo khi nào | Dispose khi nào | Ví dụ điển hình |
|---|---|---|---|
| **Singleton** | Lần đầu resolve (hoặc instance truyền vào) | Khi app tắt | `TimeProvider`, cache trong RAM, `HttpClient` handler, config đã parse |
| **Scoped** | Một lần **mỗi scope** — trong web, mỗi HTTP request là một scope | Khi request kết thúc | `DbContext` (EF Core), unit of work, thông tin user hiện tại |
| **Transient** | **Mỗi lần** resolve | Khi scope chứa nó kết thúc | Service nhẹ, không trạng thái |

```
App lifetime ═══════════════════════════════════════════════════════════════════►
 Singleton S  ●━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

 Request 1   ├──────────────────┤          Request 2   ├────────────────────┤
 Scoped A     ●━━━━━━━━━━━━━━━━━●(dispose)  Scoped A'   ●━━━━━━━━━━━━━━━━━━━●
 Transient T   ●  ●  ●  (mỗi lần inject một object mới, dispose cuối request)
```

Thử nghiệm nhỏ để "thấy" lifetime:

```csharp
public sealed class Operation { public Guid Id { get; } = Guid.NewGuid(); }
public sealed class SingletonOp : Operation;  public sealed class ScopedOp : Operation;
public sealed class TransientOp : Operation;

builder.Services.AddSingleton<SingletonOp>();
builder.Services.AddScoped<ScopedOp>();
builder.Services.AddTransient<TransientOp>();

app.MapGet("/lifetimes", (SingletonOp s, ScopedOp sc1, ScopedOp sc2, TransientOp t1, TransientOp t2) => new
{
    Singleton = s.Id,                    // giống nhau ở mọi request
    ScopedSame = sc1.Id == sc2.Id,       // true: cùng request → cùng object
    TransientSame = t1.Id == t2.Id       // false: mỗi lần inject một object
});
```

**Quy tắc chọn lifetime:**

- Service **không trạng thái** → Singleton là rẻ nhất, *nếu* mọi dependency của nó cũng là singleton và nó thread-safe.
- Phụ thuộc vào thứ scoped (`DbContext`) → Scoped.
- Có trạng thái riêng cho mỗi lần dùng, nhẹ → Transient.
- Singleton bị **nhiều thread dùng cùng lúc** → bắt buộc thread-safe (`lock`, `ConcurrentDictionary`, immutable).

> ⚠️ Transient implement `IDisposable` được resolve từ **root provider** (ngoài scope) sẽ bị container giữ tham chiếu tới khi app tắt → rò rỉ bộ nhớ. Luôn resolve trong một scope.

> ☕ **So với Spring:** Singleton ~ `singleton` scope (mặc định của Spring), Scoped ~ `request` scope, Transient ~ `prototype`. Khác: Spring mặc định singleton cho mọi bean; .NET bắt bạn chọn mỗi lần đăng ký.

### 3. Captive dependency — lỗi kinh điển

**Captive dependency**: service có lifetime **dài** giữ một service có lifetime **ngắn** hơn. Service ngắn bị "giam" sống lâu hơn dự định.

```
Singleton CatalogCache ──giữ──► Scoped AppDbContext (của request #1)
        (sống cả đời app)              │
                                       ├─ request #1 kết thúc → DbContext bị Dispose
                                       └─ request #2, #3... vẫn dùng DbContext đã chết
                                          → ObjectDisposedException, hoặc tệ hơn: dữ liệu
                                            của user A lọt sang request của user B,
                                            DbContext bị nhiều thread dùng song song.
```

```csharp
// ❌ Sai: singleton inject trực tiếp service scoped
public sealed class CatalogCache(AppDbContext db) { ... }
builder.Services.AddSingleton<CatalogCache>();
```

Ở môi trường **Development**, `WebApplication` bật `ValidateScopes` và `ValidateOnBuild`, nên app **nổ ngay khi khởi động**:

```
System.InvalidOperationException: Cannot consume scoped service 'AppDbContext'
from singleton 'CatalogCache'.
```

Ở Production hai cờ này **tắt** (để khởi động nhanh) — lỗi lọt qua và biểu hiện thất thường. Muốn bật mọi nơi:

```csharp
builder.Host.UseDefaultServiceProvider(o =>
{
    o.ValidateScopes = true;
    o.ValidateOnBuild = true;
});
```

**Cách sửa:**

| Cách | Khi nào |
|---|---|
| Hạ lifetime của service ngoài xuống Scoped | Thường là đúng nhất |
| Inject `IServiceScopeFactory`, tự tạo scope mỗi lần làm việc | Singleton/`BackgroundService` thật sự cần dùng service scoped |
| Inject `Func<T>`/factory tự viết | Ít dùng, container .NET không tự hỗ trợ `Func<T>` |

```csharp
// ✅ Singleton dùng service scoped bằng cách tự mở scope
public sealed class CatalogCache(IServiceScopeFactory scopeFactory)
{
    public async Task RefreshAsync(CancellationToken ct)
    {
        await using var scope = scopeFactory.CreateAsyncScope();
        var books = scope.ServiceProvider.GetRequiredService<IBookService>();
        var all = await books.GetAllAsync(1, 100, ct);
        // ... cập nhật cache; hết khối using → scope và mọi thứ trong nó được Dispose
    }
}
```

Bảng "ai được inject ai":

| Service ↓ \ inject → | Singleton | Scoped | Transient |
|---|:-:|:-:|:-:|
| **Singleton** | ✅ | ❌ captive | ⚠️ thành singleton thực tế |
| **Scoped** | ✅ | ✅ | ✅ |
| **Transient** | ✅ | ✅ | ✅ |

### 4. Nhiều implementation cho một interface

```csharp
builder.Services.AddSingleton<INotificationSender, EmailSender>();
builder.Services.AddSingleton<INotificationSender, SmsSender>();

public sealed class A(INotificationSender sender) { }            // nhận SmsSender — đăng ký SAU CÙNG thắng
public sealed class B(IEnumerable<INotificationSender> all) { }  // nhận cả hai, theo thứ tự đăng ký
```

**Keyed services (.NET 8+)** — chọn implementation theo key:

```csharp
builder.Services.AddKeyedSingleton<INotificationSender, EmailSender>("email");
builder.Services.AddKeyedSingleton<INotificationSender, SmsSender>("sms");

// Constructor
public sealed class OrderNotifier([FromKeyedServices("sms")] INotificationSender sms)
{
    public Task NotifyAsync(string phone) => sms.SendAsync(phone, "Đơn hàng đã giao");
}

// Minimal API handler
app.MapGet("/k", ([FromKeyedServices("email")] INotificationSender email) => "ok");

// Chọn lúc runtime theo dữ liệu
app.MapPost("/notify/{channel}", async (string channel, IServiceProvider sp) =>
{
    var sender = sp.GetRequiredKeyedService<INotificationSender>(channel);
    await sender.SendAsync("user@example.com", "Xin chào");
    return TypedResults.Accepted((string?)null);
});
```

> ☕ **So với Spring:** "last wins" gần với `@Primary` (nhưng ngầm định theo thứ tự); `IEnumerable<T>` ~ `List<T>` injection; keyed services ~ `@Qualifier("sms")`.

> 💡 Dùng keyed services khi số implementation **cố định** và chọn theo cấu hình. Nếu cần chọn theo dữ liệu runtime phức tạp, một strategy/factory tự viết (`INotificationSenderFactory`) thường rõ ràng hơn gọi `IServiceProvider` trực tiếp.

### 5. `TimeProvider` — inject cả thời gian

Gọi `DateTimeOffset.UtcNow` trực tiếp khiến code khó test (không "đóng băng" được thời gian). Từ .NET 8 có lớp trừu tượng **`TimeProvider`**:

```csharp
builder.Services.AddSingleton(TimeProvider.System);

public sealed class InvoiceService(TimeProvider time)
{
    public bool IsOverdue(DateTimeOffset dueAt) => time.GetUtcNow() > dueAt;
}

// Test: package Microsoft.Extensions.TimeProvider.Testing
var fake = new FakeTimeProvider(new DateTimeOffset(2026, 1, 1, 0, 0, 0, TimeSpan.Zero));
var sut = new InvoiceService(fake);
fake.Advance(TimeSpan.FromDays(31));
```

> ☕ **So với Java:** giống inject `java.time.Clock` thay vì gọi `LocalDateTime.now()`.

### 6. Service locator & các anti-pattern

```csharp
// ❌ Service locator: che giấu dependency, khó test, dễ captive
public sealed class BadService(IServiceProvider sp)
{
    public void Do() => sp.GetRequiredService<IBookService>().GetAllAsync(1, 10);
}
```

- ❌ Inject `IServiceProvider` vào service nghiệp vụ → dùng constructor injection.
- ❌ Constructor 8–10 tham số → class làm quá nhiều việc, tách ra.
- ❌ `BuildServiceProvider()` trong `Program.cs` để lấy service sớm → tạo **container thứ hai**, singleton bị nhân đôi. Dùng overload factory `(sp => ...)` hoặc Options pattern.
- ❌ Logic nặng (gọi DB/HTTP) trong constructor → constructor chỉ gán field; việc khởi tạo nặng đưa vào `IHostedService` hoặc lazy.

### 7. Tổ chức đăng ký theo feature

Khi app lớn, `Program.cs` dài hàng trăm dòng `Add...`. Quy ước phổ biến: mỗi feature một extension method.

```csharp
namespace BookstoreApi.Features.Books;

public static class BooksServiceCollectionExtensions
{
    public static IServiceCollection AddBooks(this IServiceCollection services)
    {
        services.AddSingleton<IBookService, InMemoryBookService>();
        return services;
    }
}

// Program.cs
builder.Services.AddBooks();
```

> 💡 Container có sẵn đủ cho đa số dự án. Autofac/Lamar chỉ cần khi muốn tính năng nâng cao (decorator, module, interception). **Scrutor** bổ sung assembly scanning và decorator cho container có sẵn.

## 🛠️ Áp dụng vào BookstoreApi

Mục tiêu: thêm entity `Book`/`Author`, DTO, `IBookService` và một implementation lưu trong RAM để có dữ liệu chạy thử. Bài 6 sẽ thay bằng EF Core + PostgreSQL mà **không phải sửa endpoint**, nhờ endpoint chỉ phụ thuộc vào interface.

**1. `Features/Authors/Author.cs`**

```csharp
using BookstoreApi.Features.Books;

namespace BookstoreApi.Features.Authors;

public class Author
{
    public int Id { get; set; }
    public string Name { get; set; } = string.Empty;
    public List<Book> Books { get; set; } = [];
}
```

**2. `Features/Books/Book.cs`** — entity (class có setter, sẵn sàng cho EF Core ở Bài 6):

```csharp
using BookstoreApi.Features.Authors;

namespace BookstoreApi.Features.Books;

public class Book
{
    public int Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public string Isbn { get; set; } = string.Empty;
    public decimal Price { get; set; }
    public int Stock { get; set; }
    public int AuthorId { get; set; }
    public Author Author { get; set; } = null!;   // navigation, EF Core nạp ở Bài 6
    public DateTimeOffset CreatedAt { get; set; }
}
```

**3. `Features/Books/BookDtos.cs`** — DTO là `record`, tách khỏi entity:

```csharp
namespace BookstoreApi.Features.Books;

public sealed record CreateBookRequest(string Title, string Isbn, decimal Price, int Stock, int AuthorId);

public sealed record UpdateBookRequest(string Title, string Isbn, decimal Price, int Stock, int AuthorId);

public sealed record BookResponse(int Id, string Title, string Isbn, decimal Price, int Stock, string AuthorName);

public static class BookMappings
{
    public static BookResponse ToResponse(this Book book) =>
        new(book.Id, book.Title, book.Isbn, book.Price, book.Stock, book.Author.Name);
}
```

**4. `Features/Books/IBookService.cs`** — mọi method async, nhận `CancellationToken` (implementation thật sẽ gọi DB):

```csharp
namespace BookstoreApi.Features.Books;

public interface IBookService
{
    Task<IReadOnlyList<BookResponse>> GetAllAsync(int page, int pageSize, CancellationToken ct = default);
    Task<BookResponse?> GetByIdAsync(int id, CancellationToken ct = default);
    Task<BookResponse> CreateAsync(CreateBookRequest request, CancellationToken ct = default);
    Task<BookResponse?> UpdateAsync(int id, UpdateBookRequest request, CancellationToken ct = default);
    Task<bool> DeleteAsync(int id, CancellationToken ct = default);
}
```

> 💡 Tạm thời "không tìm thấy" được biểu diễn bằng `null`/`false`. [Bài 5](05-error-handling.md) sẽ đổi sang `NotFoundException` và xem lại lựa chọn này.

**5. `Features/Books/InMemoryBookService.cs`**

```csharp
using BookstoreApi.Features.Authors;

namespace BookstoreApi.Features.Books;

// Lưu dữ liệu trong RAM → phải đăng ký Singleton. Bài 6 thay bằng BookService dùng EF Core (Scoped).
public sealed class InMemoryBookService : IBookService
{
    private readonly Lock _gate = new();                 // System.Threading.Lock: .NET 9+ (.NET 8: dùng object)
    private readonly Dictionary<int, Book> _books = [];
    private readonly Dictionary<int, Author> _authors = new()
    {
        [1] = new Author { Id = 1, Name = "Robert C. Martin" },
        [2] = new Author { Id = 2, Name = "Martin Fowler" },
    };
    private readonly TimeProvider _time;
    private int _nextId;

    public InMemoryBookService(TimeProvider time)
    {
        _time = time;
        Add("Clean Code", "9780132350884", 32.5m, 10, authorId: 1);
        Add("Refactoring", "9780134757599", 41.0m, 5, authorId: 2);
    }

    public Task<IReadOnlyList<BookResponse>> GetAllAsync(int page, int pageSize, CancellationToken ct = default)
    {
        lock (_gate)
        {
            IReadOnlyList<BookResponse> result = _books.Values
                .OrderBy(b => b.Id)
                .Skip((page - 1) * pageSize)
                .Take(pageSize)
                .Select(b => b.ToResponse())
                .ToList();
            return Task.FromResult(result);
        }
    }

    public Task<BookResponse?> GetByIdAsync(int id, CancellationToken ct = default)
    {
        lock (_gate)
        {
            return Task.FromResult(_books.TryGetValue(id, out var book) ? book.ToResponse() : null);
        }
    }

    public Task<BookResponse> CreateAsync(CreateBookRequest request, CancellationToken ct = default)
    {
        lock (_gate)
        {
            var book = Add(request.Title, request.Isbn, request.Price, request.Stock, request.AuthorId);
            return Task.FromResult(book.ToResponse());
        }
    }

    public Task<BookResponse?> UpdateAsync(int id, UpdateBookRequest request, CancellationToken ct = default)
    {
        lock (_gate)
        {
            if (!_books.TryGetValue(id, out var book))
                return Task.FromResult<BookResponse?>(null);

            var author = GetAuthor(request.AuthorId);      // kiểm tra trước khi sửa, tránh cập nhật dở dang
            book.Title = request.Title;
            book.Isbn = request.Isbn;
            book.Price = request.Price;
            book.Stock = request.Stock;
            book.AuthorId = request.AuthorId;
            book.Author = author;
            return Task.FromResult<BookResponse?>(book.ToResponse());
        }
    }

    public Task<bool> DeleteAsync(int id, CancellationToken ct = default)
    {
        lock (_gate)
        {
            return Task.FromResult(_books.Remove(id));
        }
    }

    private Book Add(string title, string isbn, decimal price, int stock, int authorId)
    {
        var book = new Book
        {
            Id = ++_nextId,
            Title = title,
            Isbn = isbn,
            Price = price,
            Stock = stock,
            AuthorId = authorId,
            Author = GetAuthor(authorId),
            CreatedAt = _time.GetUtcNow()
        };
        _books.Add(book.Id, book);
        return book;
    }

    // Tạm thời: AuthorId sai → ArgumentException → 500. Bài 5 đổi sang NotFoundException → 404.
    private Author GetAuthor(int authorId) =>
        _authors.TryGetValue(authorId, out var author)
            ? author
            : throw new ArgumentException($"Author {authorId} không tồn tại.", nameof(authorId));
}
```

Vài điểm đáng chú ý:

- Service phụ thuộc `TimeProvider` qua constructor, không gọi `DateTimeOffset.UtcNow` → test được.
- Dùng `lock` vì singleton bị nhiều request (nhiều thread) gọi đồng thời; `Dictionary` không thread-safe.
- Method trả `Task` dù không có I/O (`Task.FromResult`) để **giữ đúng hợp đồng async** cho implementation EF Core sau này.

**6. `Program.cs`** — đăng ký service và thêm hai endpoint tạm để thấy DI hoạt động:

```csharp
using BookstoreApi.Common.Options;
using BookstoreApi.Features.Books;
using Microsoft.Extensions.Options;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddOptions<BookstoreOptions>()
    .BindConfiguration(BookstoreOptions.SectionName)
    .ValidateDataAnnotations()
    .ValidateOnStart();

builder.Services.AddOpenApi();

builder.Services.AddSingleton(TimeProvider.System);
builder.Services.AddSingleton<IBookService, InMemoryBookService>();

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.MapOpenApi();
}

app.UseHttpsRedirection();

app.MapGet("/health", (IOptions<BookstoreOptions> options, IHostEnvironment env) =>
    TypedResults.Ok(new { Status = "Healthy", Store = options.Value.StoreName, Environment = env.EnvironmentName }));

// Endpoint tạm — Bài 3 chuyển sang BookEndpoints với route group
app.MapGet("/api/books", (IBookService books, CancellationToken ct) => books.GetAllAsync(1, 20, ct));
app.MapGet("/api/books/{id:int}", async (int id, IBookService books, CancellationToken ct) =>
    await books.GetByIdAsync(id, ct) is { } book ? Results.Ok(book) : Results.NotFound());

app.Run();
```

**7. Thảo luận: Singleton hay Scoped cho `InMemoryBookService`?**

| | `AddSingleton` (đang dùng) | `AddScoped` |
|---|---|---|
| Số instance | 1 cho cả app | 1 mỗi request |
| Dữ liệu | Giữ qua các request ✅ | Mỗi request tạo lại → seed lại 2 cuốn, sách vừa tạo **biến mất** ở request sau ❌ |
| Thread-safety | **Bắt buộc** (`lock`) | Không cần (một request một instance) |
| Dependency được phép | Chỉ singleton (`TimeProvider` ✅) | Bất kỳ |

Thử đổi sang `AddScoped` sau khi có endpoint POST ở Bài 3 để tự thấy dữ liệu mất. Bài 6, `BookService` dùng `AppDbContext` (Scoped) nên **phải** là Scoped — dữ liệu khi đó nằm ở PostgreSQL chứ không trong object.

**Trạng thái BookstoreApi sau bài này:**

```
BookstoreApi/
├── Program.cs
├── Common/Options/BookstoreOptions.cs
└── Features/
    ├── Authors/Author.cs
    └── Books/
        ├── Book.cs
        ├── BookDtos.cs
        ├── IBookService.cs
        └── InMemoryBookService.cs
```

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Khắc phục |
|-----|-----------|
| `Unable to resolve service for type 'IBookService'` | Quên đăng ký, hoặc đăng ký class nhưng inject interface (và ngược lại) |
| Singleton inject `DbContext`/service scoped (captive) | Hạ xuống Scoped hoặc dùng `IServiceScopeFactory` |
| Singleton có state dùng `List`/`Dictionary` không lock | `lock`, `ConcurrentDictionary`, hoặc dữ liệu immutable |
| Resolve service scoped từ `app.Services` (root) lúc khởi động → lỗi "Cannot resolve scoped service from root provider" | `using var scope = app.Services.CreateScope();` rồi resolve từ `scope.ServiceProvider` |
| Gọi `builder.Services.BuildServiceProvider()` | Dùng factory `sp => ...`; cảnh báo ASP0000 sẽ nhắc |
| Đăng ký hai lần cùng interface, bất ngờ nhận implementation sau | Dùng `TryAdd...` hoặc keyed services |
| Tưởng Production cũng validate scope | Bật `ValidateScopes`/`ValidateOnBuild` trong test integration hoặc mọi môi trường |

Best practices:

- ✅ Phụ thuộc vào **interface** ở ranh giới hạ tầng (DB, email, HTTP), không cần interface cho mọi class.
- ✅ Constructor injection + primary constructor; ít tham số.
- ✅ Mặc định chọn **Scoped** cho service nghiệp vụ dùng DB; Singleton cho thứ không trạng thái/thread-safe.
- ✅ Inject `TimeProvider`, `IOptions<T>`, `ILogger<T>` thay vì gọi static.
- ✅ Gom đăng ký theo feature bằng extension method.

## 💼 Câu hỏi phỏng vấn

**1. Phân biệt Singleton, Scoped, Transient. Trong web, "scope" là gì?**
<details><summary>Đáp án</summary>

Singleton: một instance cho toàn app. Scoped: một instance mỗi scope; ASP.NET Core tạo một scope cho mỗi HTTP request (`HttpContext.RequestServices`), dispose khi request kết thúc. Transient: instance mới mỗi lần resolve, được dispose khi scope chứa nó kết thúc. Ngoài request (background service), scope phải tự tạo bằng `IServiceScopeFactory`.
</details>

**2. Captive dependency là gì? Làm sao phát hiện và sửa?**
<details><summary>Đáp án</summary>

Là khi service lifetime dài (singleton) giữ dependency lifetime ngắn hơn (scoped/transient), khiến dependency sống quá lâu: `DbContext` bị dùng sau khi dispose, bị nhiều thread dùng chung, lẫn dữ liệu giữa user. Phát hiện bằng `ValidateScopes`/`ValidateOnBuild` (mặc định bật ở Development) → lỗi "Cannot consume scoped service ... from singleton". Sửa bằng cách hạ lifetime service ngoài, hoặc inject `IServiceScopeFactory` và tạo scope khi cần.
</details>

**3. Đăng ký hai implementation cho một interface thì inject nhận cái nào? Làm sao lấy cái cụ thể?**
<details><summary>Đáp án</summary>

Inject `IX` nhận implementation đăng ký **sau cùng**. Inject `IEnumerable<IX>` nhận tất cả theo thứ tự đăng ký. Muốn chọn cụ thể: keyed services (.NET 8+) với `AddKeyedX(key)` + `[FromKeyedServices(key)]` hoặc `GetRequiredKeyedService`, hoặc tự viết factory/strategy.
</details>

**4. Vì sao không nên dùng service locator (`IServiceProvider.GetService`) trong code nghiệp vụ?**
<details><summary>Đáp án</summary>

Dependency bị che giấu (không thấy ở constructor), khó test (phải mock cả provider), lỗi thiếu đăng ký chỉ lộ ra lúc runtime ở đúng nhánh code đó, dễ tạo captive dependency hoặc resolve scoped từ root. Chỉ chấp nhận ở tầng hạ tầng: factory, middleware, `BackgroundService` tạo scope.
</details>

**5. Middleware theo convention inject service Scoped thế nào?**
<details><summary>Đáp án</summary>

Middleware convention được tạo một lần (singleton thực tế), nên không inject scoped qua constructor. Khai báo service scoped làm tham số của `InvokeAsync(HttpContext context, AppDbContext db)` — được resolve từ `RequestServices` mỗi request. Hoặc implement `IMiddleware` và đăng ký middleware với lifetime Scoped/Transient.
</details>

**6. `AddScoped` khác `TryAddScoped` thế nào? Khi nào dùng cái sau?**
<details><summary>Đáp án</summary>

`AddScoped` luôn thêm descriptor mới (đăng ký sau thắng khi resolve đơn). `TryAddScoped` chỉ thêm nếu service type chưa được đăng ký. Thư viện dùng `TryAdd` để cung cấp mặc định nhưng cho phép app ghi đè bằng cách đăng ký trước.
</details>

**7. Vì sao `DbContext` là Scoped mà không phải Singleton?**
<details><summary>Đáp án</summary>

`DbContext` không thread-safe, giữ change tracker và connection; nó được thiết kế cho một unit of work ngắn. Singleton sẽ bị nhiều request dùng đồng thời (lỗi "A second operation was started on this context"), change tracker phình to mãi, lẫn dữ liệu giữa request. Scoped cho mỗi request một context riêng, dispose cuối request.
</details>

## 🏋️ Bài tập

**Cơ bản**
1. Làm theo phần Áp dụng; gọi `GET /api/books` và `GET /api/books/1`.
2. Viết endpoint `/lifetimes` như ví dụ ở mục 2, gọi nhiều lần và giải thích kết quả.

**Trung bình**
3. Tạo `CatalogCache` singleton inject thẳng một service Scoped. Chạy ở Development rồi ở Production (`ASPNETCORE_ENVIRONMENT=Production`), so sánh hành vi. Sửa bằng `IServiceScopeFactory`.
4. Viết `INotificationSender` với `EmailSender` và `SmsSender` (chỉ log ra console). Đăng ký keyed, tạo endpoint `POST /notify/{channel}` chọn sender theo `channel`; trả 400 nếu channel không tồn tại (gợi ý: `GetKeyedService` trả `null`).

**Nâng cao**
5. Viết unit test cho `InMemoryBookService` dùng `FakeTimeProvider`: tạo sách và kiểm tra `CreatedAt` đúng thời điểm giả lập (đọc trước [Bài 13](13-testing.md) nếu cần).
6. Implement decorator `LoggingBookService : IBookService` bọc `InMemoryBookService`, log thời gian mỗi method — không dùng Scrutor (gợi ý: đăng ký `InMemoryBookService` là chính nó, rồi `AddSingleton<IBookService>(sp => new LoggingBookService(sp.GetRequiredService<InMemoryBookService>(), ...))`).

## 🔗 Tài liệu tham khảo

- [Dependency injection in ASP.NET Core](https://learn.microsoft.com/aspnet/core/fundamentals/dependency-injection)
- [.NET dependency injection](https://learn.microsoft.com/dotnet/core/extensions/dependency-injection)
- [Dependency injection guidelines](https://learn.microsoft.com/dotnet/core/extensions/dependency-injection-guidelines)
- [Service lifetimes](https://learn.microsoft.com/dotnet/core/extensions/dependency-injection#service-lifetimes)
- [Keyed services](https://learn.microsoft.com/dotnet/core/extensions/dependency-injection#keyed-services)
- [TimeProvider](https://learn.microsoft.com/dotnet/standard/datetime/timeprovider-overview)
- [Write custom ASP.NET Core middleware](https://learn.microsoft.com/aspnet/core/fundamentals/middleware/write)
