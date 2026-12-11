# Bài 5: Error Handling ⭐

> Giai đoạn C#-2: ASP.NET Core Backend · [← Bài trước](04-validation.md) · [Roadmap](ROADMAP.md) · [Bài sau →](06-ef-core.md)

## 🎯 Mục tiêu

Sau bài này bạn sẽ:

- Hiểu ASP.NET Core xử lý exception mặc định thế nào ở Development và Production.
- Dùng middleware `UseExceptionHandler` với **`IExceptionHandler`** (.NET 8+) để xử lý lỗi tập trung.
- Trả mọi lỗi theo chuẩn **ProblemDetails (RFC 9457)** với `AddProblemDetails`, `IProblemDetailsService`, `UseStatusCodePages`.
- Thiết kế **exception nghiệp vụ** (`NotFoundException`, `ConflictException`) và ánh xạ sang HTTP status code.
- So sánh **exception** với **Result pattern** ở tầng service và biết khi nào dùng cái nào.
- Log lỗi đúng mức, không lộ thông tin nội bộ ra ngoài.

## 🧰 Chuẩn bị

**Kiến thức cần trước:** [Bài 4 — Validation](04-validation.md); [Exception trong C#](../07-csharp-core/06-exception.md) (custom exception, exception filter `when`, Result pattern sơ lược); [Pattern matching](../07-csharp-core/11-nullable-pattern-matching.md).

**Trạng thái BookstoreApi trước bài này:** CRUD `/api/books` (Minimal API, route group, `TypedResults`), OpenAPI + Scalar, `BookstoreOptions`, `InMemoryBookService` (Singleton), validation FluentValidation qua `ValidationFilter<T>` trả `ValidationProblem`. Vấn đề còn lại:

- `POST` với `authorId` không tồn tại → `ArgumentException` → **500**, Development hiện cả stack trace.
- Tạo hai sách cùng ISBN vẫn được.
- "Không tìm thấy" được truyền bằng `null`/`false` qua mọi tầng, endpoint phải `if` khắp nơi.
- Lỗi 404 của route không tồn tại, JSON hỏng... trả body rỗng hoặc text, không thống nhất với lỗi validation.

## 📚 Lý thuyết

### Bức tranh tổng thể

```
Service ném NotFoundException("Book", 99)
   │ (exception nổi lên qua endpoint, filter, middleware...)
   ▼
┌───────────────────────────── ExceptionHandlerMiddleware (UseExceptionHandler) ─┐
│  bắt exception, xóa response dở dang, rồi lần lượt hỏi các IExceptionHandler:  │
│                                                                                │
│   IExceptionHandler #1 ──false──► IExceptionHandler #2 ──false──► mặc định     │
│          │ true                          │ true                  (ProblemDetails│
│          ▼                               ▼                        500 nếu có    │
│   đã ghi response                  đã ghi response                AddProblem-  │
│                                                                   Details)     │
└──────────────────────────────────────┬─────────────────────────────────────────┘
                                       ▼
                IProblemDetailsService.TryWriteAsync(...)
                  └─ CustomizeProblemDetails: thêm traceId, instance...
                                       ▼
          HTTP/1.1 404  Content-Type: application/problem+json
          { "type": "...", "title": "...", "status": 404, "detail": "...", "traceId": "..." }
```

### 1. Hành vi mặc định

| Môi trường | Exception không được xử lý |
|---|---|
| Development | **Developer Exception Page** (tự bật bởi `WebApplication`): HTML/text với stack trace, header, route... |
| Production | `500 Internal Server Error`, **body rỗng**, exception được log |

Body rỗng thì client không biết chuyện gì xảy ra; stack trace thì không bao giờ được lộ ra ngoài production. Ta cần một chỗ **tập trung**: bắt mọi exception → log → trả response chuẩn.

> ☕ **So với Spring:** Spring Boot mặc định trả JSON `{timestamp, status, error, path}` qua `BasicErrorController`; ASP.NET Core mặc định không trả body gì ở production cho đến khi bạn bật ProblemDetails.

### 2. `UseExceptionHandler` và `IExceptionHandler`

Middleware `ExceptionHandlerMiddleware` bọc toàn bộ phần pipeline phía sau nó. Có ba cách cấu hình, từ cũ đến mới:

```csharp
// (a) Re-execute tới một path lỗi (kiểu MVC cũ)
app.UseExceptionHandler("/error");

// (b) Lambda
app.UseExceptionHandler(errorApp => errorApp.Run(async context =>
{
    var feature = context.Features.Get<IExceptionHandlerFeature>();
    context.Response.StatusCode = 500;
    await context.Response.WriteAsJsonAsync(new { error = "Lỗi hệ thống" });
}));

// (c) .NET 8+: IExceptionHandler — class riêng, inject được service, test được, xâu chuỗi được
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();
app.UseExceptionHandler();
```

```csharp
public interface IExceptionHandler
{
    ValueTask<bool> TryHandleAsync(HttpContext httpContext, Exception exception, CancellationToken cancellationToken);
}
```

- Trả `true` → "tôi đã xử lý, đã ghi response", dừng.
- Trả `false` → chuyển cho handler đăng ký **kế tiếp** (thứ tự = thứ tự `AddExceptionHandler`). Hết handler → hành vi mặc định.
- Handler được đăng ký **Singleton** → chỉ inject service singleton (hoặc tự lấy scoped từ `httpContext.RequestServices`).

Ví dụ xâu chuỗi: `ValidationExceptionHandler` (chỉ xử lý `FluentValidation.ValidationException`) → `GlobalExceptionHandler` (mọi thứ còn lại).

> ⚠️ `app.UseExceptionHandler()` không tham số **bắt buộc** phải có `AddExceptionHandler<T>()` hoặc `AddProblemDetails()`; nếu không app ném `InvalidOperationException` lúc khởi động.

> 💡 **.NET 9+**: `ExceptionHandlerOptions.StatusCodeSelector` cho phép ánh xạ exception → status code nhanh mà không cần viết handler:
> `app.UseExceptionHandler(new ExceptionHandlerOptions { StatusCodeSelector = ex => ex is NotFoundException ? 404 : 500 });`

### 3. ProblemDetails (RFC 9457)

RFC 9457 (thay RFC 7807) định nghĩa format JSON chuẩn cho lỗi HTTP API, media type `application/problem+json`:

| Field | Ý nghĩa | Ví dụ |
|---|---|---|
| `type` | URI định danh **loại** lỗi (có thể là link tài liệu) | `https://tools.ietf.org/html/rfc9110#section-15.5.5` |
| `title` | Mô tả ngắn của loại lỗi, không đổi giữa các lần | `"Không tìm thấy tài nguyên"` |
| `status` | HTTP status code | `404` |
| `detail` | Mô tả cụ thể **lần lỗi này** | `"Book với khóa '99' không tồn tại."` |
| `instance` | URI định danh lần xảy ra | `"GET /api/books/99"` |
| *extension* | Field tùy ý | `traceId`, `errors` (validation), `code` |

**`AddProblemDetails()`** đăng ký `IProblemDetailsService`, nhờ đó các thành phần sau tự sinh ProblemDetails:

- `ExceptionHandlerMiddleware` (khi không handler nào xử lý),
- `StatusCodePagesMiddleware` (`app.UseStatusCodePages()`) — response 4xx/5xx **không có body** (404 route không tồn tại, 405, 400 binding ở Production...),
- `DeveloperExceptionPageMiddleware` khi client yêu cầu JSON.

```csharp
builder.Services.AddProblemDetails(options =>
{
    options.CustomizeProblemDetails = ctx =>
    {
        var http = ctx.HttpContext;
        ctx.ProblemDetails.Instance ??= $"{http.Request.Method} {http.Request.Path}";
        ctx.ProblemDetails.Extensions.TryAdd("traceId", Activity.Current?.Id ?? http.TraceIdentifier);
    };
});
```

`traceId` giúp đối chiếu một lỗi phía client với log phía server ([Bài 14](14-logging-observability.md) dùng nó với OpenTelemetry).

> 💡 `TypedResults.Problem(...)` và `TypedResults.ValidationProblem(...)` ghi JSON **trực tiếp**, không qua `IProblemDetailsService`, nên `CustomizeProblemDetails` không áp dụng cho chúng (đã kiểm chứng trên .NET 8: lỗi validation từ Bài 4 không có `traceId`). Muốn đồng nhất, truyền `extensions` khi tạo kết quả (bài tập Trung bình).

> ☕ **So với Spring:** Spring 6 có `ProblemDetail` + `ErrorResponse` và `spring.mvc.problemdetails.enabled=true` — cùng chuẩn RFC. `IExceptionHandler` ~ `@ExceptionHandler` trong `@RestControllerAdvice`. Xem [Exception Handling bên Spring](../02-spring-boot/05-exception-handling.md).

### 4. Ánh xạ lỗi → status code

| Tình huống | Exception gợi ý | Status |
|---|---|---|
| Input sai format | (validation filter, không cần exception) | 400 |
| JSON hỏng, thiếu tham số bắt buộc | `BadHttpRequestException` (framework) | 400 |
| Chưa đăng nhập / không có quyền | (authentication/authorization middleware) | 401 / 403 |
| Không tìm thấy resource | `NotFoundException` | 404 |
| Trùng dữ liệu, xung đột phiên bản | `ConflictException`, `DbUpdateConcurrencyException` | 409 |
| Vi phạm business rule (hết hàng, trạng thái không hợp lệ) | `BusinessRuleException` | 422 (hoặc 409/400 tùy quy ước team) |
| Client hủy request | `OperationCanceledException` + `RequestAborted` | không log error; 499 (quy ước Nginx) hoặc bỏ qua |
| Mọi thứ khác | bất kỳ | 500, **không** lộ message |

**Thiết kế exception nghiệp vụ** — một base class giúp handler phân biệt "lỗi dự kiến" với "bug":

```csharp
public abstract class AppException(string message) : Exception(message);

public sealed class NotFoundException : AppException
{
    public NotFoundException(string message) : base(message) { }
    public NotFoundException(string resource, object key)
        : base($"{resource} với khóa '{key}' không tồn tại.") { }
}

public sealed class ConflictException(string message) : AppException(message);
```

Handler dùng **switch expression + type pattern** để ánh xạ gọn:

```csharp
var (status, title) = exception switch
{
    NotFoundException => (StatusCodes.Status404NotFound, "Không tìm thấy tài nguyên"),
    ConflictException => (StatusCodes.Status409Conflict, "Xung đột dữ liệu"),
    BadHttpRequestException bad => (bad.StatusCode, "Request không hợp lệ"),
    _ => (StatusCodes.Status500InternalServerError, "Lỗi hệ thống")
};
```

### 5. Logging lỗi

- **4xx** do client (not found, conflict, validation): log `Information`/`Warning`, không cần stack trace.
- **5xx** (bug, DB sập): log `Error` **kèm exception** để có stack trace.
- Không đưa `exception.Message` của lỗi 5xx vào response — có thể chứa connection string, SQL, đường dẫn file.
- `ExceptionHandlerMiddleware` tự log mọi exception ở mức Error. Trên .NET 8/9 bạn sẽ thấy **hai** dòng log cho một lỗi (một của middleware, một của handler); có thể tắt category `Microsoft.AspNetCore.Diagnostics.ExceptionHandlerMiddleware` trong `appsettings.json`. Từ **.NET 10**, khi `IExceptionHandler` trả `true`, middleware mặc định **không** ghi diagnostic nữa (điều chỉnh qua `ExceptionHandlerOptions.SuppressDiagnosticsCallback`).

### 6. Exception hay Result pattern?

Ném exception cho lỗi nghiệp vụ "dự kiến được" (không tìm thấy, hết hàng) bị nhiều người phê phán: exception tốn chi phí (capture stack trace), và chữ ký method không cho biết nó có thể thất bại thế nào. **Result pattern** trả lỗi như một giá trị:

```csharp
public enum ErrorType { Validation, NotFound, Conflict }

public sealed record Error(string Code, string Message, ErrorType Type)
{
    public static Error NotFound(string code, string message) => new(code, message, ErrorType.NotFound);
    public static Error Conflict(string code, string message) => new(code, message, ErrorType.Conflict);
}

public sealed class Result<T>
{
    private Result(T? value, Error? error) { Value = value; Error = error; }

    public T? Value { get; }
    public Error? Error { get; }
    public bool IsSuccess => Error is null;

    public static Result<T> Success(T value) => new(value, null);
    public static Result<T> Failure(Error error) => new(default, error);

    public static implicit operator Result<T>(T value) => Success(value);
    public static implicit operator Result<T>(Error error) => Failure(error);

    public TOut Match<TOut>(Func<T, TOut> onSuccess, Func<Error, TOut> onFailure) =>
        IsSuccess ? onSuccess(Value!) : onFailure(Error!);
}
```

Dùng ở service và endpoint:

```csharp
public Result<int> PlaceOrder(int bookId, int quantity, int stock)
{
    if (quantity > stock)
        return Error.Conflict("Order.OutOfStock", $"Sách {bookId} chỉ còn {stock} cuốn.");  // implicit
    return 42;                                                                             // implicit
}

public static IResult ToProblem(this Error error) => error.Type switch
{
    ErrorType.NotFound => TypedResults.Problem(error.Message, statusCode: 404, title: error.Code),
    ErrorType.Conflict => TypedResults.Problem(error.Message, statusCode: 409, title: error.Code),
    _                  => TypedResults.Problem(error.Message, statusCode: 400, title: error.Code)
};

// Endpoint
orderService.PlaceOrder(id, qty, stock).Match(orderId => TypedResults.Ok(orderId), e => e.ToProblem());
```

| | Exception | Result pattern |
|---|---|---|
| Code service | Gọn, đường "happy path" thẳng | Phải kiểm tra/propagate kết quả ở mỗi tầng |
| Chữ ký method nói rõ có thể lỗi | ❌ | ✅ |
| Hiệu năng khi lỗi xảy ra **thường xuyên** | Kém (stack trace) | Tốt |
| Quên xử lý lỗi | Vẫn bị handler toàn cục bắt → an toàn | Có thể bỏ qua `IsSuccess` nếu không cẩn thận |
| Hợp với | CRUD, lỗi hiếm, team quen exception | Domain phức tạp nhiều nhánh lỗi, luồng xử lý hàng loạt |

**Lựa chọn của BookstoreApi:** dùng **exception nghiệp vụ + handler toàn cục** cho CRUD (đơn giản, lỗi hiếm). Result pattern là lựa chọn hợp lý cho luồng đặt hàng sau này (nhiều nhánh lỗi: hết hàng, sai trạng thái...). Quan trọng nhất là **nhất quán trong một codebase**. Dù chọn gì, lỗi *bất ngờ* (bug, DB sập) vẫn là exception và vẫn đi qua `GlobalExceptionHandler`.

> 💡 Thư viện có sẵn: `ErrorOr`, `FluentResults`, `Ardalis.Result`. Tự viết như trên (~30 dòng) cũng đủ cho đa số dự án.

## 🛠️ Áp dụng vào BookstoreApi

**1. `Common/Errors/AppException.cs`, `NotFoundException.cs`, `ConflictException.cs`** (file mới):

```csharp
// AppException.cs
namespace BookstoreApi.Common.Errors;

/// <summary>Lỗi nghiệp vụ dự kiến được → 4xx. Mọi exception khác coi là bug → 500.</summary>
public abstract class AppException(string message) : Exception(message);
```

```csharp
// NotFoundException.cs
namespace BookstoreApi.Common.Errors;

public sealed class NotFoundException : AppException
{
    // Message tự do: throw new NotFoundException($"Order {id} not found");
    public NotFoundException(string message) : base(message) { }

    // Message chuẩn: throw new NotFoundException("Book", id) → "Book với khóa '5' không tồn tại."
    public NotFoundException(string resource, object key)
        : base($"{resource} với khóa '{key}' không tồn tại.") { }
}
```

```csharp
// ConflictException.cs
namespace BookstoreApi.Common.Errors;

public sealed class ConflictException(string message) : AppException(message);
```

**2. `Common/Errors/GlobalExceptionHandler.cs`** (file mới):

```csharp
using Microsoft.AspNetCore.Diagnostics;
using Microsoft.AspNetCore.Mvc;

namespace BookstoreApi.Common.Errors;

public sealed class GlobalExceptionHandler(
    IProblemDetailsService problemDetailsService,
    ILogger<GlobalExceptionHandler> logger) : IExceptionHandler
{
    public async ValueTask<bool> TryHandleAsync(
        HttpContext httpContext, Exception exception, CancellationToken cancellationToken)
    {
        var (status, title) = exception switch
        {
            NotFoundException => (StatusCodes.Status404NotFound, "Không tìm thấy tài nguyên"),
            ConflictException => (StatusCodes.Status409Conflict, "Xung đột dữ liệu"),
            BadHttpRequestException bad => (bad.StatusCode, "Request không hợp lệ"),
            _ => (StatusCodes.Status500InternalServerError, "Lỗi hệ thống")
        };

        if (status >= 500)
            logger.LogError(exception, "Unhandled exception khi xử lý {Method} {Path}",
                httpContext.Request.Method, httpContext.Request.Path);
        else
            logger.LogInformation("Lỗi nghiệp vụ {Status}: {Message}", status, exception.Message);

        httpContext.Response.StatusCode = status;

        return await problemDetailsService.TryWriteAsync(new ProblemDetailsContext
        {
            HttpContext = httpContext,
            Exception = exception,
            ProblemDetails = new ProblemDetails
            {
                Status = status,
                Title = title,
                // Không lộ chi tiết lỗi 5xx ra ngoài
                Detail = status < 500 ? exception.Message : "Đã có lỗi xảy ra, vui lòng thử lại sau."
            }
        });
    }
}
```

> 💡 `ProblemDetails` nằm trong namespace `Microsoft.AspNetCore.Mvc` dù ta không dùng MVC — đây là lý do lịch sử. `type` không cần đặt: `IProblemDetailsService` tự điền link RFC 9110 theo status.

**3. `Common/Errors/ProblemDetailsSetup.cs`** (file mới) — gom đăng ký:

```csharp
using System.Diagnostics;

namespace BookstoreApi.Common.Errors;

public static class ProblemDetailsSetup
{
    public static IServiceCollection AddBookstoreProblemDetails(this IServiceCollection services)
    {
        services.AddProblemDetails(options =>
        {
            options.CustomizeProblemDetails = ctx =>
            {
                var http = ctx.HttpContext;
                ctx.ProblemDetails.Instance ??= $"{http.Request.Method} {http.Request.Path}";
                ctx.ProblemDetails.Extensions.TryAdd("traceId",
                    Activity.Current?.Id ?? http.TraceIdentifier);
            };
        });
        services.AddExceptionHandler<GlobalExceptionHandler>();
        return services;
    }
}
```

**4. `Features/Books/IBookService.cs`** — bỏ `null`/`bool`, lỗi đi bằng exception:

```csharp
namespace BookstoreApi.Features.Books;

public interface IBookService
{
    Task<IReadOnlyList<BookResponse>> GetAllAsync(int page, int pageSize, CancellationToken ct = default);
    Task<BookResponse> GetByIdAsync(int id, CancellationToken ct = default);                     // NotFoundException
    Task<BookResponse> CreateAsync(CreateBookRequest request, CancellationToken ct = default);   // NotFound (author), Conflict (ISBN)
    Task<BookResponse> UpdateAsync(int id, UpdateBookRequest request, CancellationToken ct = default);
    Task DeleteAsync(int id, CancellationToken ct = default);                                    // NotFoundException
}
```

**5. `Features/Books/InMemoryBookService.cs`** — cập nhật theo hợp đồng mới (file đầy đủ):

```csharp
using BookstoreApi.Common.Errors;
using BookstoreApi.Features.Authors;

namespace BookstoreApi.Features.Books;

// Lưu dữ liệu trong RAM → phải đăng ký Singleton. Bài 6 thay bằng BookService dùng EF Core (Scoped).
public sealed class InMemoryBookService : IBookService
{
    private readonly Lock _gate = new();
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

    public Task<BookResponse> GetByIdAsync(int id, CancellationToken ct = default)
    {
        lock (_gate)
        {
            return Task.FromResult(GetBook(id).ToResponse());
        }
    }

    public Task<BookResponse> CreateAsync(CreateBookRequest request, CancellationToken ct = default)
    {
        lock (_gate)
        {
            EnsureIsbnUnique(request.Isbn, exceptId: null);
            var book = Add(request.Title, request.Isbn, request.Price, request.Stock, request.AuthorId);
            return Task.FromResult(book.ToResponse());
        }
    }

    public Task<BookResponse> UpdateAsync(int id, UpdateBookRequest request, CancellationToken ct = default)
    {
        lock (_gate)
        {
            var book = GetBook(id);
            EnsureIsbnUnique(request.Isbn, exceptId: id);
            var author = GetAuthor(request.AuthorId);      // kiểm tra hết trước khi sửa

            book.Title = request.Title;
            book.Isbn = request.Isbn;
            book.Price = request.Price;
            book.Stock = request.Stock;
            book.AuthorId = request.AuthorId;
            book.Author = author;
            return Task.FromResult(book.ToResponse());
        }
    }

    public Task DeleteAsync(int id, CancellationToken ct = default)
    {
        lock (_gate)
        {
            if (!_books.Remove(id))
                throw new NotFoundException("Book", id);
            return Task.CompletedTask;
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

    private Book GetBook(int id) =>
        _books.TryGetValue(id, out var book) ? book : throw new NotFoundException("Book", id);

    private Author GetAuthor(int authorId) =>
        _authors.TryGetValue(authorId, out var author) ? author : throw new NotFoundException("Author", authorId);

    private void EnsureIsbnUnique(string isbn, int? exceptId)
    {
        if (_books.Values.Any(b => b.Isbn == isbn && b.Id != exceptId))
            throw new ConflictException($"ISBN '{isbn}' đã tồn tại.");
    }
}
```

> 💡 `authorId` không tồn tại → 404 với `detail` nêu rõ "Author ...". Một số team chọn 422 cho trường hợp "tham chiếu trong body không hợp lệ"; điều quan trọng là thống nhất.

**6. `Features/Books/BookEndpoints.cs`** — handler gọn hẳn, không còn `if (null)`; khai báo các lỗi có thể có cho OpenAPI:

```csharp
using BookstoreApi.Common.Options;
using BookstoreApi.Common.Validation;
using Microsoft.AspNetCore.Http.HttpResults;
using Microsoft.Extensions.Options;

namespace BookstoreApi.Features.Books;

public static class BookEndpoints
{
    public static IEndpointRouteBuilder MapBookEndpoints(this IEndpointRouteBuilder app)
    {
        var group = app.MapGroup("/api/books").WithTags("Books");

        group.MapGet("/", GetAll).WithSummary("Danh sách sách (phân trang)");

        group.MapGet("/{id:int}", GetById)
            .WithName("GetBookById")
            .ProducesProblem(StatusCodes.Status404NotFound);

        group.MapPost("/", Create)
            .WithValidation<CreateBookRequest>()
            .ProducesProblem(StatusCodes.Status404NotFound)
            .ProducesProblem(StatusCodes.Status409Conflict);

        group.MapPut("/{id:int}", Update)
            .WithValidation<UpdateBookRequest>()
            .ProducesProblem(StatusCodes.Status404NotFound)
            .ProducesProblem(StatusCodes.Status409Conflict);

        group.MapDelete("/{id:int}", Delete)
            .ProducesProblem(StatusCodes.Status404NotFound);

        return app;
    }

    private static async Task<Ok<IReadOnlyList<BookResponse>>> GetAll(
        IBookService service, IOptions<BookstoreOptions> options, CancellationToken ct,
        int page = 1, int? pageSize = null)
    {
        var opts = options.Value;
        var size = Math.Clamp(pageSize ?? opts.DefaultPageSize, 1, opts.MaxPageSize);
        return TypedResults.Ok(await service.GetAllAsync(Math.Max(page, 1), size, ct));
    }

    private static async Task<Ok<BookResponse>> GetById(int id, IBookService service, CancellationToken ct) =>
        TypedResults.Ok(await service.GetByIdAsync(id, ct));

    private static async Task<CreatedAtRoute<BookResponse>> Create(
        CreateBookRequest request, IBookService service, CancellationToken ct)
    {
        var book = await service.CreateAsync(request, ct);
        return TypedResults.CreatedAtRoute(book, "GetBookById", new { id = book.Id });
    }

    private static async Task<Ok<BookResponse>> Update(
        int id, UpdateBookRequest request, IBookService service, CancellationToken ct) =>
        TypedResults.Ok(await service.UpdateAsync(id, request, ct));

    private static async Task<NoContent> Delete(int id, IBookService service, CancellationToken ct)
    {
        await service.DeleteAsync(id, ct);
        return TypedResults.NoContent();
    }
}
```

**7. `Program.cs`** — trạng thái đầy đủ sau Bài 5:

```csharp
using BookstoreApi.Common.Errors;
using BookstoreApi.Common.Options;
using BookstoreApi.Features.Books;
using FluentValidation;
using Microsoft.Extensions.Options;
using Scalar.AspNetCore;

var builder = WebApplication.CreateBuilder(args);

// ── Services ─────────────────────────────────────────────
builder.Services.AddOptions<BookstoreOptions>()
    .BindConfiguration(BookstoreOptions.SectionName)
    .ValidateDataAnnotations()
    .ValidateOnStart();

builder.Services.AddOpenApi();
builder.Services.AddBookstoreProblemDetails();                    // ProblemDetails + GlobalExceptionHandler
builder.Services.AddValidatorsFromAssemblyContaining<Program>();

builder.Services.AddSingleton(TimeProvider.System);
builder.Services.AddSingleton<IBookService, InMemoryBookService>();

var app = builder.Build();

// ── Pipeline ─────────────────────────────────────────────
app.UseExceptionHandler();        // đầu pipeline: bắt lỗi của mọi thứ phía sau
app.UseStatusCodePages();         // 4xx/5xx không body → ProblemDetails

if (app.Environment.IsDevelopment())
{
    app.MapOpenApi();
    app.MapScalarApiReference();
}

app.UseHttpsRedirection();

app.MapGet("/health", (IOptions<BookstoreOptions> options, IHostEnvironment env) =>
    TypedResults.Ok(new { Status = "Healthy", Store = options.Value.StoreName, Environment = env.EnvironmentName }));

app.MapBookEndpoints();

app.Run();
```

**8. Chạy thử** (kết quả thật, rút gọn `traceId`):

```http
GET {{host}}/api/books/99
```
```json
404 application/problem+json
{ "type": "https://tools.ietf.org/html/rfc9110#section-15.5.5", "title": "Không tìm thấy tài nguyên",
  "status": 404, "detail": "Book với khóa '99' không tồn tại.", "instance": "GET /api/books/99", "traceId": "00-6e3c...-00" }
```

```http
POST {{host}}/api/books        (isbn trùng "9780132350884")
```
```json
409 { "title": "Xung đột dữ liệu", "status": 409, "detail": "ISBN '9780132350884' đã tồn tại.", "instance": "POST /api/books", ... }
```

| Request | Trước bài này | Sau bài này |
|---|---|---|
| `GET /api/books/99` | 404 body rỗng | 404 ProblemDetails |
| `POST` với `authorId: 9` | 500 + stack trace | 404 "Author với khóa '9' không tồn tại." |
| `POST` ISBN trùng | 201 (dữ liệu bẩn) | 409 Conflict |
| `POST` JSON hỏng `{"title":` | 400 text/stack trace | 400 ProblemDetails "Request không hợp lệ" |
| `GET /khong-ton-tai` | 404 rỗng | 404 ProblemDetails (nhờ `UseStatusCodePages`) |
| Bug bất kỳ (exception lạ) | 500 + stack trace (Dev) / rỗng (Prod) | 500 "Đã có lỗi xảy ra..." + log Error |

> 💡 JSON hỏng: ở Development, Minimal API **ném** `BadHttpRequestException` (`RouteHandlerOptions.ThrowOnBadRequest` mặc định `true` ở Development) → handler của ta bắt. Ở Production nó không ném mà trả 400 rỗng → `UseStatusCodePages` biến thành ProblemDetails. Cả hai đường đều ra JSON chuẩn.

**Trạng thái BookstoreApi sau bài này** (Bài 6 bắt đầu từ đây và thay `InMemoryBookService` bằng EF Core + PostgreSQL):

```
BookstoreApi/
├── Program.cs
├── appsettings.json / appsettings.Development.json
├── BookstoreApi.http
├── Common/
│   ├── Errors/
│   │   ├── AppException.cs, NotFoundException.cs, ConflictException.cs
│   │   ├── GlobalExceptionHandler.cs
│   │   └── ProblemDetailsSetup.cs
│   ├── Options/BookstoreOptions.cs
│   └── Validation/ValidationFilter.cs
└── Features/
    ├── Authors/Author.cs
    └── Books/
        ├── Book.cs, BookDtos.cs, BookValidators.cs
        ├── IBookService.cs, InMemoryBookService.cs
        └── BookEndpoints.cs
```

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Khắc phục |
|-----|-----------|
| `UseExceptionHandler()` đặt sau các middleware khác → lỗi của chúng không được bắt | Đặt **đầu tiên** trong pipeline |
| `UseExceptionHandler()` mà không `AddProblemDetails`/`AddExceptionHandler` → lỗi khởi động | Đăng ký ít nhất một trong hai |
| Trả `exception.Message` / stack trace của lỗi 500 cho client | Message chung chung; chi tiết chỉ trong log, tra theo `traceId` |
| `try/catch` trong mọi endpoint để trả lỗi | Ném exception nghiệp vụ, để handler toàn cục xử lý |
| `catch (Exception) { }` nuốt lỗi | Chỉ catch khi xử lý được; còn lại để nổi lên |
| `throw ex;` làm mất stack trace | `throw;` (xem [Exception](../07-csharp-core/06-exception.md)) |
| Log lỗi 404/409 ở mức Error → alert giả | 4xx: Information/Warning; 5xx: Error |
| Client hủy request bị log thành Error | Bỏ qua `OperationCanceledException` khi `RequestAborted.IsCancellationRequested` |
| Mỗi endpoint một format lỗi | Mọi lỗi qua ProblemDetails |
| Dùng exception cho luồng điều khiển bình thường, tần suất cao | Result pattern cho những luồng đó |

Best practices:

- ✅ Một `GlobalExceptionHandler` + ít loại exception nghiệp vụ có ý nghĩa rõ (`NotFound`, `Conflict`, `BusinessRule`...).
- ✅ ProblemDetails cho **mọi** lỗi, có `traceId`.
- ✅ Khai báo lỗi có thể có bằng `ProducesProblem` để OpenAPI đầy đủ.
- ✅ Kiểm tra mọi điều kiện **trước** khi thay đổi state (tránh cập nhật dở dang).
- ✅ Chọn exception hay Result một cách có chủ đích và nhất quán.

## 💼 Câu hỏi phỏng vấn

**1. `IExceptionHandler` là gì? So với middleware tự viết `try/catch` có lợi gì?**
<details><summary>Đáp án</summary>

Interface (.NET 8+) được `ExceptionHandlerMiddleware` gọi khi có exception: `TryHandleAsync` trả `true` nếu đã xử lý. Lợi ích so với middleware tự viết: middleware có sẵn đã lo các chi tiết khó (xóa response dở dang, kiểm tra response đã bắt đầu gửi chưa, đặt lại endpoint/route values, tích hợp ProblemDetails và diagnostics); handler là class có DI, test được, xâu chuỗi nhiều handler theo thứ tự đăng ký.
</details>

**2. ProblemDetails gồm những field nào? `title` và `detail` khác nhau thế nào?**
<details><summary>Đáp án</summary>

`type`, `title`, `status`, `detail`, `instance` và extension tùy ý (`traceId`, `errors`...). `title` mô tả **loại** lỗi, giống nhau cho mọi lần xảy ra cùng loại; `detail` giải thích **lần** lỗi cụ thể này. Media type `application/problem+json`, chuẩn RFC 9457 (thay RFC 7807).
</details>

**3. `AddProblemDetails()` thay đổi những gì trong app?**
<details><summary>Đáp án</summary>

Đăng ký `IProblemDetailsService`; khi đó exception handler middleware (lỗi không ai xử lý), status code pages middleware (response lỗi không body) và developer exception page (khi client muốn JSON) đều sinh body ProblemDetails. `CustomizeProblemDetails` cho phép thêm field chung như `traceId`. `TypedResults.Problem` thì ghi trực tiếp, không qua service.
</details>

**4. Exception nào nên trả 4xx, exception nào trả 5xx? Có nên trả message của exception cho client?**
<details><summary>Đáp án</summary>

4xx cho lỗi do client/được dự đoán: không tìm thấy (404), xung đột (409), vi phạm business rule (422/409), input sai (400). 5xx cho lỗi bất ngờ: bug, hạ tầng sập. Message của exception nghiệp vụ do ta viết, an toàn để trả. Message của exception bất ngờ (SQL, connection string, path) **không** được trả; chỉ trả thông báo chung + `traceId`, chi tiết nằm trong log.
</details>

**5. So sánh exception và Result pattern cho lỗi nghiệp vụ.**
<details><summary>Đáp án</summary>

Exception: code gọn, không phải propagate thủ công, quên xử lý vẫn được handler toàn cục bắt; nhưng chữ ký method không thể hiện lỗi, tốn chi phí khi ném thường xuyên, dễ bị lạm dụng làm control flow. Result: lỗi là giá trị, tường minh trong kiểu trả về, rẻ; nhưng dài dòng hơn, phải kiểm tra ở mọi tầng và có thể bị bỏ qua. Lỗi bất ngờ vẫn luôn là exception. Chọn một cách nhất quán cho lỗi nghiệp vụ trong codebase.
</details>

**6. Có nhiều `IExceptionHandler` thì thứ tự chạy thế nào?**
<details><summary>Đáp án</summary>

Theo thứ tự đăng ký `AddExceptionHandler<T>()`. Middleware gọi lần lượt; handler đầu tiên trả `true` sẽ dừng chuỗi. Nếu tất cả trả `false`, middleware dùng hành vi mặc định (ProblemDetails 500 nếu có `AddProblemDetails`, hoặc ném lại). Đặt handler cụ thể (validation, not found) trước handler tổng quát.
</details>

**7. `@ControllerAdvice` của Spring tương ứng với gì trong ASP.NET Core?**
<details><summary>Đáp án</summary>

Gần nhất là `IExceptionHandler` đăng ký toàn cục (hoặc `UseExceptionHandler` lambda). Với Controller còn có exception filter (`IExceptionFilter`/`IAsyncExceptionFilter`) — chỉ bắt lỗi trong MVC action, gần với `@ExceptionHandler` trong controller. `ProblemDetail` của Spring 6 tương ứng `ProblemDetails` của ASP.NET Core.
</details>

## 🏋️ Bài tập

**Cơ bản**
1. Áp dụng toàn bộ phần trên, chạy lại bảng "Trước/Sau" và kiểm tra từng dòng.
2. Thêm endpoint tạm `GET /boom` ném `InvalidOperationException("secret connection string")`; xác nhận client **không** thấy chữ "secret" nhưng log có stack trace.

**Trung bình**
3. Làm lỗi validation (Bài 4) cũng có `traceId` và `instance`: trong `ValidationFilter<T>`, truyền tham số `extensions`/`instance` cho `TypedResults.ValidationProblem(...)`.
4. Thêm `BusinessRuleException` (422) và rule: không cho xóa sách còn `Stock > 0`. Cập nhật `GlobalExceptionHandler` và `ProducesProblem` tương ứng.

**Nâng cao**
5. Tách `GlobalExceptionHandler` thành hai: `AppExceptionHandler` (chỉ xử lý `AppException`, dùng thuộc tính `StatusCode` khai báo trên mỗi exception thay vì switch) và `UnhandledExceptionHandler` (500). Đăng ký đúng thứ tự, giải thích vì sao.
6. Viết phiên bản `IBookService` dùng Result pattern (`Task<Result<BookResponse>>`) cho `GetByIdAsync` và `CreateAsync`, map sang `IResult` ở endpoint. So sánh độ dài code và độ rõ ràng với phiên bản exception, viết 5–10 dòng nhận xét.

## 🔗 Tài liệu tham khảo

- [Handle errors in ASP.NET Core APIs](https://learn.microsoft.com/aspnet/core/fundamentals/error-handling-api)
- [Handle errors in ASP.NET Core](https://learn.microsoft.com/aspnet/core/fundamentals/error-handling)
- [IExceptionHandler](https://learn.microsoft.com/dotnet/api/microsoft.aspnetcore.diagnostics.iexceptionhandler)
- [Problem details service](https://learn.microsoft.com/aspnet/core/fundamentals/error-handling#problem-details)
- [RFC 9457 — Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457)
- [Best practices for exceptions (.NET)](https://learn.microsoft.com/dotnet/standard/exceptions/best-practices-for-exceptions)
- [Exception Handling bên Spring Boot (đối chiếu)](../02-spring-boot/05-exception-handling.md)
