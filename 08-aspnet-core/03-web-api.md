# Bài 3: Web API — Minimal API & Controller

> Giai đoạn C#-2: ASP.NET Core Backend · [← Bài trước](02-dependency-injection.md) · [Roadmap](ROADMAP.md) · [Bài sau →](04-validation.md)

## 🎯 Mục tiêu

Sau bài này bạn sẽ:

- Viết endpoint bằng **Minimal API**: routing, route constraint, **parameter binding** (route, query, header, body, DI).
- Trả kết quả đúng chuẩn HTTP với `IResult`, **`TypedResults`** và kiểu union `Results<T1, T2>`.
- Tổ chức endpoint bằng **route group** (`MapGroup`) và extension method theo feature.
- Biết viết cùng API bằng **Controller** và chọn được giữa hai cách.
- Sinh tài liệu **OpenAPI** (built-in từ .NET 9) và xem bằng **Scalar UI**.
- Hoàn thiện CRUD `/api/books` cho `BookstoreApi`.

## 🧰 Chuẩn bị

**Kiến thức cần trước:** [Bài 2 — DI](02-dependency-injection.md); [Async/Await](../07-csharp-core/12-async-await.md); REST cơ bản (method, status code) — có thể xem nhanh [REST API bên Spring](../02-spring-boot/03-rest-api.md).

**Trạng thái BookstoreApi trước bài này:** có `BookstoreOptions`, `/health`, entity `Book`/`Author`, DTO (`CreateBookRequest`, `UpdateBookRequest`, `BookResponse`), `IBookService` + `InMemoryBookService` (Singleton). Hai endpoint tạm `GET /api/books` và `GET /api/books/{id}` viết thẳng trong `Program.cs`.

Thêm package Scalar (UI đọc tài liệu OpenAPI):

```bash
dotnet add package Scalar.AspNetCore
```

## 📚 Lý thuyết

### 1. Minimal API & routing

```csharp
app.MapGet("/api/books", () => ...);              // GET
app.MapPost("/api/books", (CreateBookRequest r) => ...);
app.MapPut("/api/books/{id:int}", ...);
app.MapDelete("/api/books/{id:int}", ...);
app.MapMethods("/api/books", ["HEAD"], ...);      // method khác
```

**Route template & constraint:**

| Template | Khớp | Không khớp |
|---|---|---|
| `/books/{id}` | `/books/1`, `/books/abc` | `/books` |
| `/books/{id:int}` | `/books/1` | `/books/abc` → 404 |
| `/books/{id:int:min(1)}` | `/books/5` | `/books/0` |
| `/books/{isbn:regex(^\\d{{13}}$)}` | `/books/9780132350884` | `/books/123` |
| `/files/{*path}` | `/files/a/b/c.pdf` (catch-all) | |
| `/books/{id?}` | `/books`, `/books/1` (tham số tùy chọn) | |

> ⚠️ Route constraint dùng để **phân biệt route**, không phải để validate input. `{id:int}` sai kiểu trả 404 chứ không phải 400. Validate dữ liệu là việc của [Bài 4](04-validation.md).

### 2. Parameter binding

Minimal API suy ra nguồn của từng tham số handler theo quy tắc:

```
Tham số handler
   │
   ├─ có attribute [FromRoute]/[FromQuery]/[FromHeader]/[FromBody]/[FromServices]... → theo attribute
   ├─ kiểu đặc biệt: HttpContext, HttpRequest, CancellationToken, ClaimsPrincipal...  → tự gán
   ├─ tên trùng tham số route ({id})                                                   → route
   ├─ kiểu đơn giản (int, string, Guid, DateOnly, enum... có TryParse)                → query string
   ├─ kiểu đã đăng ký trong DI                                                         → service
   └─ còn lại (record/class phức tạp)                                                  → JSON body
```

```csharp
app.MapGet("/api/books/search", (
    string? q,                                       // ?q=clean
    int page,                                        // ?page=2  (thiếu → 400 vì int không nullable)
    [FromHeader(Name = "X-Client")] string? client,  // header
    IBookService books,                              // DI
    CancellationToken ct) => ...);                   // hủy khi client ngắt kết nối

app.MapPost("/api/books", (CreateBookRequest request, IBookService books) => ...); // body JSON
```

**`[AsParameters]`** gom nhiều tham số vào một record, handler gọn hơn:

```csharp
public sealed record BookQuery(string? Q, int Page = 1, int PageSize = 20);

app.MapGet("/api/books", ([AsParameters] BookQuery query, IBookService books) => ...);
```

> ☕ **So với Spring:** `{id}` ~ `@PathVariable`, query ~ `@RequestParam`, `[FromHeader]` ~ `@RequestHeader`, body ~ `@RequestBody`. Khác: Minimal API **suy luận** nguồn nên hiếm khi cần attribute. JSON dùng `System.Text.Json` (camelCase mặc định), không phải Jackson.

### 3. Trả kết quả: `IResult`, `Results`, `TypedResults`

Handler có thể trả:

| Trả về | Kết quả |
|---|---|
| `string` | `200 text/plain` |
| object/record bất kỳ | `200 application/json` |
| `IResult` | Toàn quyền status code, header, body |

`Results.*` và `TypedResults.*` đều tạo `IResult`. Khác biệt:

```csharp
// Results.*: trả về interface IResult → OpenAPI KHÔNG biết endpoint trả gì
app.MapGet("/a/{id:int}", (int id) => id > 0 ? Results.Ok(new { id }) : Results.NotFound());

// TypedResults.*: trả kiểu cụ thể (Ok<T>, NotFound...) → OpenAPI tự suy ra response, unit test dễ
static async Task<Results<Ok<BookResponse>, NotFound>> GetById(int id, IBookService books, CancellationToken ct)
{
    var book = await books.GetByIdAsync(id, ct);
    return book is null ? TypedResults.NotFound() : TypedResults.Ok(book);
}
```

`Results<T1, T2, ...>` (tối đa 6 kiểu) là **union type**: compiler bắt bạn chỉ trả một trong các kiểu đã khai báo, và OpenAPI ghi đủ các response.

Bảng status code thường dùng:

| Tình huống | `TypedResults` | Status |
|---|---|---|
| Lấy thành công | `Ok(dto)` | 200 |
| Tạo mới | `Created(uri, dto)` / `CreatedAtRoute(dto, "RouteName", new { id })` | 201 + header `Location` |
| Xử lý bất đồng bộ | `Accepted(uri)` | 202 |
| Xóa/cập nhật không trả body | `NoContent()` | 204 |
| Input sai | `ValidationProblem(errors)` / `BadRequest()` | 400 |
| Không tìm thấy | `NotFound()` | 404 |
| Trùng dữ liệu | `Conflict()` | 409 |
| Lỗi chuẩn RFC 9457 | `Problem(detail, statusCode: ...)` | tùy |

> 💡 Unit test handler trả `TypedResults` rất dễ: `var result = await GetById(1, fakeService, default); Assert.IsType<Ok<BookResponse>>(result.Result);`.

### 4. Route group và tổ chức theo feature

Viết mọi endpoint trong `Program.cs` sẽ nhanh chóng thành nghìn dòng. Hai công cụ:

**`MapGroup`** — chia sẻ prefix và cấu hình chung (tag OpenAPI, authorization, filter, rate limit...):

```csharp
var books = app.MapGroup("/api/books")
    .WithTags("Books");                    // .RequireAuthorization() ở Bài 8, .AddEndpointFilter<...>() ở Bài 4

books.MapGet("/", GetAll);                 // GET /api/books
books.MapGet("/{id:int}", GetById);        // GET /api/books/{id}
```

**Extension method theo feature** — mỗi feature tự map endpoint của nó:

```
Program.cs                       Features/Books/BookEndpoints.cs
──────────                       ──────────────────────────────────
app.MapBookEndpoints();   ───►   public static IEndpointRouteBuilder MapBookEndpoints(
app.MapOrderEndpoints();             this IEndpointRouteBuilder app) { var group = app.MapGroup(...); ... }
```

Handler nên là **method static có tên** thay vì lambda dài: đọc dễ hơn, stack trace rõ hơn, unit test gọi trực tiếp được.

### 5. Controller — cách truyền thống

Cùng API viết bằng Controller:

```csharp
[ApiController]
[Route("api/books")]
public sealed class BooksController(IBookService service) : ControllerBase
{
    [HttpGet("{id:int}", Name = "GetBookById")]
    [ProducesResponseType<BookResponse>(StatusCodes.Status200OK)]
    [ProducesResponseType(StatusCodes.Status404NotFound)]
    public async Task<ActionResult<BookResponse>> GetById(int id, CancellationToken ct)
    {
        var book = await service.GetByIdAsync(id, ct);
        return book is null ? NotFound() : Ok(book);
    }

    [HttpPost]
    public async Task<ActionResult<BookResponse>> Create(CreateBookRequest request, CancellationToken ct)
    {
        var book = await service.CreateAsync(request, ct);
        return CreatedAtRoute("GetBookById", new { id = book.Id }, book);
    }
}

// Program.cs
builder.Services.AddControllers();
app.MapControllers();
```

`[ApiController]` bật sẵn: tự trả 400 `ValidationProblemDetails` khi model không hợp lệ (DataAnnotations), suy luận `[FromBody]`, bắt buộc attribute routing.

**Chọn cái nào?**

| Tiêu chí | Minimal API | Controller |
|---|---|---|
| Template mặc định (.NET 8+) | ✅ | `--use-controllers` |
| Lượng code | Ít, gần với HTTP | Nhiều hơn (class, attribute) |
| Hiệu năng / Native AOT | Tốt hơn, hỗ trợ AOT (với `CreateSlimBuilder`) | Không hỗ trợ Native AOT |
| Cross-cutting | Endpoint filter, route group | Action filter, `[ApiController]` conventions, model binding phong phú hơn |
| Validation tự động | .NET 10: `AddValidation()`; trước đó tự làm bằng filter | Có sẵn với `[ApiController]` |
| Team quen MVC / codebase cũ | | ✅ |

Microsoft khuyến nghị Minimal API cho dự án mới. Controller vẫn được hỗ trợ đầy đủ và hai cách **dùng chung được** trong một app. Repo này dùng Minimal API.

> ☕ **So với Spring:** Controller ASP.NET ~ `@RestController` gần như 1-1 (`[HttpGet]` ~ `@GetMapping`, `ActionResult<T>` ~ `ResponseEntity<T>`). Minimal API giống Spring WebFlux functional endpoints (`RouterFunction`) hơn.

### 6. OpenAPI & Scalar

Từ **.NET 9**, ASP.NET Core sinh tài liệu OpenAPI **built-in** qua package `Microsoft.AspNetCore.OpenApi`; template không còn kèm Swashbuckle. .NET 10 sinh **OpenAPI 3.1** mặc định.

```csharp
builder.Services.AddOpenApi();                 // .NET 9+

if (app.Environment.IsDevelopment())
{
    app.MapOpenApi();                          // GET /openapi/v1.json
    app.MapScalarApiReference();               // UI tại /scalar  (package Scalar.AspNetCore)
}
```

Bổ sung metadata cho endpoint:

```csharp
group.MapGet("/{id:int}", GetById)
    .WithName("GetBookById")                   // operationId, dùng cho CreatedAtRoute
    .WithSummary("Chi tiết một cuốn sách")
    .WithDescription("Trả 404 nếu không tồn tại")
    .Produces<BookResponse>()                  // thường không cần nếu dùng TypedResults
    .ProducesProblem(StatusCodes.Status404NotFound);
```

> 💡 Với .NET 8 (chưa có `AddOpenApi`), dùng Swashbuckle (`AddSwaggerGen`/`UseSwaggerUI`) hoặc NSwag. Extension `.WithOpenApi()` của .NET 7–8 đã **deprecated** từ .NET 10 — không cần nữa.

> ☕ **So với Spring:** tương đương `springdoc-openapi`; Scalar thay cho Swagger UI (vẫn có thể dùng Swagger UI với tài liệu built-in).

**File `.http`** — gọi API ngay trong IDE, commit cùng code:

```http
@host = http://localhost:5xxx

### Tạo sách
POST {{host}}/api/books
Content-Type: application/json

{ "title": "Domain-Driven Design", "isbn": "9780321125217", "price": 50, "stock": 3, "authorId": 2 }
```

## 🛠️ Áp dụng vào BookstoreApi

**1. `BookstoreApi.csproj`** — thêm package:

```xml
<ItemGroup>
  <PackageReference Include="Microsoft.AspNetCore.OpenApi" Version="10.0.0" />
  <PackageReference Include="Scalar.AspNetCore" Version="2.*" />
</ItemGroup>
```

> 💡 `Version="2.*"` cho gọn trong bài; dự án thật nên ghim version cụ thể (`dotnet add package` sẽ ghi version mới nhất).

**2. `Features/Books/BookEndpoints.cs`** (file mới) — CRUD đầy đủ:

```csharp
using BookstoreApi.Common.Options;
using Microsoft.AspNetCore.Http.HttpResults;
using Microsoft.Extensions.Options;

namespace BookstoreApi.Features.Books;

public static class BookEndpoints
{
    public static IEndpointRouteBuilder MapBookEndpoints(this IEndpointRouteBuilder app)
    {
        var group = app.MapGroup("/api/books").WithTags("Books");

        group.MapGet("/", GetAll).WithSummary("Danh sách sách (phân trang)");
        group.MapGet("/{id:int}", GetById).WithName("GetBookById").WithSummary("Chi tiết một cuốn sách");
        group.MapPost("/", Create).WithSummary("Tạo sách mới");
        group.MapPut("/{id:int}", Update).WithSummary("Cập nhật sách");
        group.MapDelete("/{id:int}", Delete).WithSummary("Xóa sách");

        return app;
    }

    private static async Task<Ok<IReadOnlyList<BookResponse>>> GetAll(
        IBookService service, IOptions<BookstoreOptions> options, CancellationToken ct,
        int page = 1, int? pageSize = null)
    {
        var opts = options.Value;
        var size = Math.Clamp(pageSize ?? opts.DefaultPageSize, 1, opts.MaxPageSize);
        var books = await service.GetAllAsync(Math.Max(page, 1), size, ct);
        return TypedResults.Ok(books);
    }

    private static async Task<Results<Ok<BookResponse>, NotFound>> GetById(
        int id, IBookService service, CancellationToken ct)
    {
        var book = await service.GetByIdAsync(id, ct);
        return book is null ? TypedResults.NotFound() : TypedResults.Ok(book);
    }

    private static async Task<CreatedAtRoute<BookResponse>> Create(
        CreateBookRequest request, IBookService service, CancellationToken ct)
    {
        var book = await service.CreateAsync(request, ct);
        return TypedResults.CreatedAtRoute(book, "GetBookById", new { id = book.Id });
    }

    private static async Task<Results<Ok<BookResponse>, NotFound>> Update(
        int id, UpdateBookRequest request, IBookService service, CancellationToken ct)
    {
        var book = await service.UpdateAsync(id, request, ct);
        return book is null ? TypedResults.NotFound() : TypedResults.Ok(book);
    }

    private static async Task<Results<NoContent, NotFound>> Delete(
        int id, IBookService service, CancellationToken ct)
    {
        return await service.DeleteAsync(id, ct) ? TypedResults.NoContent() : TypedResults.NotFound();
    }
}
```

Điểm cần để ý:

- `pageSize` lấy mặc định và giới hạn từ `BookstoreOptions` (Bài 1) → client không thể xin 1 triệu bản ghi.
- `CreatedAtRoute` dùng tên route `"GetBookById"` để sinh header `Location: /api/books/3`.
- Mọi handler nhận `CancellationToken` và truyền xuống service.

**3. `Program.cs`** — bỏ hai endpoint tạm, gọi `MapBookEndpoints`, thêm Scalar:

```csharp
using BookstoreApi.Common.Options;
using BookstoreApi.Features.Books;
using Microsoft.Extensions.Options;
using Scalar.AspNetCore;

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
    app.MapScalarApiReference();
}

app.UseHttpsRedirection();

app.MapGet("/health", (IOptions<BookstoreOptions> options, IHostEnvironment env) =>
    TypedResults.Ok(new { Status = "Healthy", Store = options.Value.StoreName, Environment = env.EnvironmentName }));

app.MapBookEndpoints();

app.Run();
```

**4. `BookstoreApi.http`** — kịch bản thử:

```http
@host = http://localhost:5xxx

GET {{host}}/api/books?page=1&pageSize=10

###
GET {{host}}/api/books/1

###
POST {{host}}/api/books
Content-Type: application/json

{ "title": "Domain-Driven Design", "isbn": "9780321125217", "price": 50, "stock": 3, "authorId": 2 }

###
PUT {{host}}/api/books/1
Content-Type: application/json

{ "title": "Clean Code (2nd)", "isbn": "9780132350884", "price": 35, "stock": 8, "authorId": 1 }

###
DELETE {{host}}/api/books/2
```

Kết quả mong đợi: `POST` trả `201 Created` + `Location: http://localhost:5xxx/api/books/3`; `GET /api/books/99` trả `404`; `DELETE` trả `204`. Mở `/scalar` để xem tài liệu và gọi thử.

> 🧪 Thử nghiệm từ Bài 2: đổi `AddSingleton<IBookService, InMemoryBookService>` thành `AddScoped`, `POST` một cuốn rồi `GET` lại — cuốn vừa tạo biến mất. Đổi lại Singleton.

> ⚠️ Vấn đề còn tồn tại (để dành cho bài sau): `POST` với `title` rỗng hay `price` âm vẫn được chấp nhận (→ [Bài 4](04-validation.md)); `authorId` không tồn tại gây **500** kèm stack trace (→ [Bài 5](05-error-handling.md)).

**Trạng thái BookstoreApi sau bài này:**

```
BookstoreApi/
├── Program.cs
├── BookstoreApi.http
├── Common/Options/BookstoreOptions.cs
└── Features/
    ├── Authors/Author.cs
    └── Books/
        ├── Book.cs, BookDtos.cs
        ├── IBookService.cs, InMemoryBookService.cs
        └── BookEndpoints.cs          ← mới
```

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Khắc phục |
|-----|-----------|
| Trả `Results.Ok(...)` → OpenAPI không có schema response | Dùng `TypedResults` + `Results<...>` |
| Hai tham số phức tạp không attribute → lỗi "body inferred for multiple parameters" | Chỉ một tham số body; còn lại dùng `[AsParameters]`/`[FromQuery]`/DI |
| Quên đăng ký service → tham số bị hiểu là **body**, lỗi lúc khởi động hoặc 415 | Đăng ký DI; hoặc ghi `[FromServices]` cho rõ |
| Trả entity trực tiếp (có navigation) → vòng lặp JSON, lộ field | Luôn trả DTO (`BookResponse`) |
| `POST` trả 200, `DELETE` trả 200 rỗng | 201 + `Location`, 204 |
| Không truyền `CancellationToken` | Thêm tham số `CancellationToken ct`, truyền tới DB/HTTP |
| Bật OpenAPI UI ở Production không bảo vệ | Chỉ map trong `IsDevelopment()` hoặc yêu cầu auth |

Best practices:

- ✅ Mỗi feature một `XxxEndpoints.MapXxxEndpoints()` + một `MapGroup`.
- ✅ Handler mỏng: nhận request → gọi service → map sang `TypedResults`.
- ✅ Đặt tên route (`WithName`) cho endpoint cần sinh link.
- ✅ Giới hạn `pageSize`; version API khi có breaking change (`/api/v2/...` hoặc package `Asp.Versioning.Http`).

## 💼 Câu hỏi phỏng vấn

**1. `Results` và `TypedResults` khác nhau thế nào?**
<details><summary>Đáp án</summary>

Cả hai tạo `IResult`. `Results.Ok()` trả kiểu tĩnh `IResult` nên OpenAPI và unit test không biết kiểu cụ thể. `TypedResults.Ok()` trả `Ok<T>` — kiểu cụ thể implement `IEndpointMetadataProvider`, nên metadata response (status, schema) được tự thêm vào OpenAPI, và test có thể assert kiểu trả về. Kết hợp `Results<T1, T2>` để khai báo nhiều kết quả có thể.
</details>

**2. Minimal API xác định nguồn binding của tham số như thế nào?**
<details><summary>Đáp án</summary>

Theo thứ tự: attribute tường minh (`[FromRoute]`, `[FromQuery]`, `[FromHeader]`, `[FromBody]`, `[FromServices]`, `[FromKeyedServices]`, `[AsParameters]`); kiểu đặc biệt (`HttpContext`, `CancellationToken`, `ClaimsPrincipal`...); tên khớp route parameter → route; kiểu đơn giản có `TryParse` → query string; kiểu có trong DI → service; còn lại → JSON body (chỉ một tham số body).
</details>

**3. Khi nào chọn Controller thay vì Minimal API?**
<details><summary>Đáp án</summary>

Khi codebase/team đã quen MVC, cần các tính năng MVC như model binding/validation phong phú (với .NET < 10), action filter, conventions, OData, hoặc API rất lớn đã tổ chức theo controller. Minimal API phù hợp dự án mới, microservice, cần hiệu năng và Native AOT. Hai cách dùng chung được trong một app.
</details>

**4. Route group dùng để làm gì?**
<details><summary>Đáp án</summary>

`MapGroup(prefix)` trả `RouteGroupBuilder` để đặt prefix chung và áp convention chung cho mọi endpoint trong nhóm: tag OpenAPI, `RequireAuthorization`, endpoint filter, CORS policy, rate limiting, output cache. Nhóm lồng nhau được. Giúp tránh lặp và gom cấu hình theo feature.
</details>

**5. Vì sao route constraint `{id:int}` không nên dùng để validate?**
<details><summary>Đáp án</summary>

Constraint chỉ quyết định route có khớp hay không; không khớp thì routing coi như không có endpoint → 404, không có thông báo lỗi rõ ràng. Validate input (giá trị âm, chuỗi rỗng...) nên làm ở tầng validation để trả 400 kèm chi tiết lỗi.
</details>

**6. OpenAPI trong .NET 9+ khác Swashbuckle thế nào?**
<details><summary>Đáp án</summary>

.NET 9+ có `Microsoft.AspNetCore.OpenApi` do Microsoft duy trì: `AddOpenApi()` + `MapOpenApi()` sinh tài liệu (hỗ trợ build-time generation, transformer để tùy biến; .NET 10 mặc định OpenAPI 3.1). Nó không kèm UI — dùng Scalar, Swagger UI hoặc ReDoc. Swashbuckle là thư viện cộng đồng, từng nằm trong template đến .NET 8, vẫn dùng được nhưng không còn là mặc định.
</details>

## 🏋️ Bài tập

**Cơ bản**
1. Hoàn thiện `BookEndpoints` như bài, chạy kịch bản `.http`, kiểm tra status code và header `Location`.
2. Thêm `GET /api/books/search?q=...` lọc theo tiêu đề (không phân biệt hoa thường), dùng `[AsParameters]` với record `BookSearchQuery(string? Q, int Page = 1, int PageSize = 20)`.

**Trung bình**
3. Tạo `Features/Authors/AuthorEndpoints.cs` với `GET /api/authors` và `GET /api/authors/{id}/books` (thêm method cần thiết vào service).
4. Viết lại `GET /api/books/{id}` và `POST /api/books` bằng `BooksController` ở route `/api/v2/books`, chạy song song với Minimal API (đặt tên route khác, ví dụ `GetBookByIdV2`, vì tên route phải duy nhất). So sánh tài liệu OpenAPI sinh ra.

**Nâng cao**
5. Thêm header `X-Total-Count` vào response `GET /api/books` (gợi ý: inject `HttpResponse`) và cân nhắc: trả tổng số trong header hay trong body `PagedResponse<T>`? Viết ngắn gọn ưu/nhược.
6. Viết một `IOpenApiDocumentTransformer` (.NET 9+) đặt `Info.Title` lấy từ `BookstoreOptions.StoreName`.

## 🔗 Tài liệu tham khảo

- [Minimal APIs overview](https://learn.microsoft.com/aspnet/core/fundamentals/minimal-apis/overview)
- [Route handlers & parameter binding](https://learn.microsoft.com/aspnet/core/fundamentals/minimal-apis/parameter-binding)
- [Create responses in Minimal API applications](https://learn.microsoft.com/aspnet/core/fundamentals/minimal-apis/responses)
- [Route groups](https://learn.microsoft.com/aspnet/core/fundamentals/minimal-apis/route-handlers#route-groups)
- [Choose between controller-based APIs and minimal APIs](https://learn.microsoft.com/aspnet/core/fundamentals/apis)
- [Create web APIs with ASP.NET Core (controllers)](https://learn.microsoft.com/aspnet/core/web-api/)
- [Generate OpenAPI documents](https://learn.microsoft.com/aspnet/core/fundamentals/openapi/aspnetcore-openapi)
- [Scalar for ASP.NET Core](https://github.com/scalar/scalar/tree/main/integrations/aspnetcore)
