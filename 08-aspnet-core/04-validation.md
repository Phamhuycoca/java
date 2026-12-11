# Bài 4: Validation

> Giai đoạn C#-2: ASP.NET Core Backend · [← Bài trước](03-web-api.md) · [Roadmap](ROADMAP.md) · [Bài sau →](05-error-handling.md)

## 🎯 Mục tiêu

Sau bài này bạn sẽ:

- Phân biệt các tầng validation (format input, business rule, ràng buộc DB) và đặt mỗi loại đúng chỗ.
- Dùng **DataAnnotations** với Controller và với Minimal API (.NET 10 `AddValidation()`).
- Viết validator bằng **FluentValidation**: rule có sẵn, rule tùy biến, điều kiện, rule async.
- Viết **endpoint filter** để tự động validate request trong Minimal API.
- Trả lỗi theo chuẩn **`ValidationProblemDetails`** (RFC 9457) thống nhất.
- Thêm `CreateBookRequestValidator`/`UpdateBookRequestValidator` cho `BookstoreApi`.

## 🧰 Chuẩn bị

**Kiến thức cần trước:** [Bài 3 — Web API](03-web-api.md); [Generics](../07-csharp-core/08-generics.md); [Delegate & Lambda](../07-csharp-core/09-delegate-lambda-event.md).

**Trạng thái BookstoreApi trước bài này:** CRUD `/api/books` bằng Minimal API trong `Features/Books/BookEndpoints.cs` (route group, `TypedResults`), OpenAPI + Scalar, `InMemoryBookService` (Singleton). **Chưa có validation**: `POST` với `title` rỗng, `price` âm vẫn tạo được sách.

```bash
dotnet add package FluentValidation.DependencyInjectionExtensions
```

> 💡 FluentValidation dùng license **Apache 2.0**, miễn phí cho mọi mục đích. Package `FluentValidation.AspNetCore` (auto-validation qua MVC pipeline) đã **ngừng được khuyến nghị**; tác giả khuyên validate thủ công hoặc qua filter như bài này.

## 📚 Lý thuyết

### 1. Validate ở đâu?

```
Client ──► [1] Binding (JSON → record)       400 nếu JSON hỏng / sai kiểu
             │
             ▼
           [2] Input validation               400 + danh sách lỗi theo field
               (format: rỗng, độ dài, số âm,   ← DataAnnotations / FluentValidation
                regex ISBN...)                   chạy TRƯỚC handler
             │
             ▼
           [3] Business rule trong service    404/409/422: author không tồn tại,
               (cần dữ liệu: DB, service khác)   ISBN trùng, hết hàng...  ← Bài 5
             │
             ▼
           [4] Ràng buộc DB                   lưới an toàn cuối: UNIQUE, FK, NOT NULL,
                                               CHECK  ← Bài 6
```

**Nguyên tắc:**

- Tầng [2] chỉ kiểm tra **hình dạng** dữ liệu, không gọi DB → nhanh, dễ test, chạy trước khi tốn tài nguyên.
- Rule cần dữ liệu (ISBN đã tồn tại chưa?) thuộc tầng [3] — validator có thể làm (`MustAsync`) nhưng dễ race condition: hai request cùng kiểm tra "chưa tồn tại" rồi cùng insert. Chỉ **unique constraint** ở DB mới đảm bảo tuyệt đối.
- Không bao giờ tin client: validate ở frontend chỉ để UX tốt hơn.

### 2. DataAnnotations

Attribute trong `System.ComponentModel.DataAnnotations`:

| Attribute | Ý nghĩa |
|---|---|
| `[Required]` | Không null; với string: không rỗng (trừ khi `AllowEmptyStrings = true`) |
| `[StringLength(200, MinimumLength = 1)]`, `[MaxLength]`, `[MinLength]` | Độ dài |
| `[Range(0.01, 10000)]` | Khoảng giá trị |
| `[RegularExpression(@"^\d{13}$")]` | Regex |
| `[EmailAddress]`, `[Url]`, `[Phone]` | Format phổ biến |
| `[Length(1, 10)]`, `[AllowedValues]`, `[DeniedValues]`, `[Base64String]` | Mới từ .NET 8 |
| `IValidatableObject` | Rule nhiều field (`Validate()` tự viết) |

```csharp
public sealed class CreateAuthorRequest
{
    [Required, StringLength(100)]
    public string Name { get; init; } = string.Empty;

    [EmailAddress]
    public string? Email { get; init; }
}
```

**Với Controller** (`[ApiController]`): model không hợp lệ → **tự động** trả 400 `ValidationProblemDetails`, action không chạy. Không cần code gì thêm.

**Với Minimal API:**

- **.NET 8/9**: không có validation tự động — phải tự gọi `Validator.TryValidateObject` hoặc dùng thư viện (FluentValidation, MiniValidation) qua endpoint filter.
- **.NET 10+**: có validation built-in cho Minimal API:

```csharp
builder.Services.AddValidation();   // .NET 10: source generator tìm các kiểu có attribute validation

app.MapPost("/api/authors", (CreateAuthorRequest request) => ...);
// request sai → 400 ValidationProblemDetails, handler không chạy
```

> ⚠️ **Record + DataAnnotations:** với record positional `record R([Required] string Name)`, attribute gắn vào **tham số constructor**. MVC đọc metadata ở tham số và sẽ báo lỗi nếu bạn dùng `[property: Required]` cho record. Nếu thấy rối, dùng class với `init` property như ví dụ trên, hoặc chuyển sang FluentValidation.

> ☕ **So với Spring:** DataAnnotations ~ Bean Validation (`@NotBlank`, `@Size`, `@Pattern`); `[ApiController]` tự validate ~ `@Valid @RequestBody` + `MethodArgumentNotValidException`. Xem [Validation bên Spring](../02-spring-boot/04-validation.md).

### 3. FluentValidation

**Vì sao nhiều team chọn FluentValidation thay vì DataAnnotations?**

- Rule viết bằng code C# → biểu đạt được logic phức tạp, điều kiện, rule nhiều field, rule async.
- Tách validation khỏi DTO: DTO sạch, một DTO có thể có nhiều validator theo ngữ cảnh.
- Test validator độc lập rất dễ.
- Thông báo lỗi tùy biến, hỗ trợ đa ngôn ngữ.

```csharp
using FluentValidation;

public sealed class CreateBookRequestValidator : AbstractValidator<CreateBookRequest>
{
    public CreateBookRequestValidator()
    {
        RuleFor(x => x.Title)
            .NotEmpty().WithMessage("Tiêu đề không được để trống.")
            .MaximumLength(200);

        RuleFor(x => x.Isbn)
            .NotEmpty()
            .Matches(@"^\d{13}$").WithMessage("ISBN phải gồm đúng 13 chữ số.");

        RuleFor(x => x.Price)
            .GreaterThan(0)
            .PrecisionScale(10, 2, ignoreTrailingZeros: true);   // tối đa 2 chữ số thập phân

        RuleFor(x => x.Stock).GreaterThanOrEqualTo(0);
        RuleFor(x => x.AuthorId).GreaterThan(0);
    }
}
```

**Các công cụ hay dùng:**

```csharp
// Dừng ở lỗi đầu tiên của một property (tránh 3 lỗi cho cùng 1 field rỗng)
RuleFor(x => x.Isbn).Cascade(CascadeMode.Stop).NotEmpty().Length(13).Must(BeValidIsbn13);

// Rule tùy biến
private static bool BeValidIsbn13(string isbn)
{
    if (isbn.Length != 13 || !isbn.All(char.IsDigit)) return false;
    var sum = isbn.Take(12).Select((c, i) => (c - '0') * (i % 2 == 0 ? 1 : 3)).Sum();
    return (10 - sum % 10) % 10 == isbn[12] - '0';
}

// Điều kiện
RuleFor(x => x.DiscountPercent).InclusiveBetween(1, 50).When(x => x.IsOnSale);

// Rule nhiều field
RuleFor(x => x).Must(x => x.EndDate > x.StartDate).WithMessage("EndDate phải sau StartDate.");

// Collection
RuleForEach(x => x.Items).SetValidator(new OrderItemRequestValidator());

// Async (inject service qua constructor) — dùng có chừng mực, xem mục 1
RuleFor(x => x.AuthorId).MustAsync(async (id, ct) => await authors.ExistsAsync(id, ct))
    .WithMessage("Tác giả không tồn tại.");
```

**Đăng ký DI** — quét assembly, mặc định lifetime **Scoped**:

```csharp
builder.Services.AddValidatorsFromAssemblyContaining<Program>();
// inject IValidator<CreateBookRequest> ở bất cứ đâu
```

**Gọi validator:**

```csharp
ValidationResult result = await validator.ValidateAsync(request, ct);
if (!result.IsValid)
    return TypedResults.ValidationProblem(result.ToDictionary());   // IDictionary<string, string[]>
```

> ⚠️ Validator có rule async (`MustAsync`) **phải** gọi bằng `ValidateAsync`; gọi `Validate` sẽ ném `AsyncValidatorInvokedSynchronouslyException`.

### 4. Endpoint filter — validate một lần, dùng mọi nơi

Gọi validator thủ công trong mỗi handler thì lặp lại. **Endpoint filter** (Minimal API, .NET 7+) chạy quanh handler, giống middleware nhưng ở mức endpoint và **thấy được tham số đã bind**:

```
Request → middleware pipeline → routing → [binding tham số]
                                               │
                                               ▼
                                   ┌── Filter 1 (ValidationFilter) ──┐
                                   │   ┌── Filter 2 (...) ─────────┐ │
                                   │   │        Handler            │ │
                                   │   └───────────────────────────┘ │
                                   └─────────────────────────────────┘
                     Filter có thể trả kết quả luôn (short-circuit) mà không gọi next
```

```csharp
public sealed class ValidationFilter<T>(IValidator<T> validator) : IEndpointFilter
{
    public async ValueTask<object?> InvokeAsync(EndpointFilterInvocationContext context, EndpointFilterDelegate next)
    {
        var argument = context.Arguments.OfType<T>().FirstOrDefault();   // tìm tham số kiểu T
        if (argument is null)
            return TypedResults.Problem("Request body bị thiếu.", statusCode: StatusCodes.Status400BadRequest);

        var result = await validator.ValidateAsync(argument, context.HttpContext.RequestAborted);
        if (!result.IsValid)
            return TypedResults.ValidationProblem(result.ToDictionary());   // short-circuit

        return await next(context);                                         // hợp lệ → chạy handler
    }
}

group.MapPost("/", Create).AddEndpointFilter<ValidationFilter<CreateBookRequest>>();
```

- `AddEndpointFilter<TFilter>()` tạo filter **mỗi request** từ `RequestServices`, nên inject được validator Scoped.
- Thứ tự filter: thêm trước chạy ngoài. Filter thêm ở group chạy ngoài filter của endpoint.
- Muốn tự áp dụng cho mọi endpoint có tham số cần validate: dùng `AddEndpointFilterFactory` để kiểm tra tham số lúc khởi động (bài tập nâng cao).

> ☕ **So với Spring:** endpoint filter gần với `HandlerInterceptor`/AOP `@Around` quanh controller method; filter trả kết quả sớm ~ ném `MethodArgumentNotValidException` rồi `@ControllerAdvice` xử lý.

### 5. Định dạng lỗi chuẩn

`TypedResults.ValidationProblem(errors)` trả `400` với `Content-Type: application/problem+json` theo RFC 9457 (`HttpValidationProblemDetails`):

```json
{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": {
    "Title": ["Tiêu đề không được để trống."],
    "Isbn": ["ISBN phải gồm đúng 13 chữ số."],
    "Price": ["'Price' must be greater than '0'."]
  }
}
```

Đây là **cùng định dạng** mà `[ApiController]` và `AddValidation()` (.NET 10) trả về → frontend chỉ cần một cách đọc lỗi. [Bài 5](05-error-handling.md) mở rộng ProblemDetails cho mọi loại lỗi khác (404, 409, 500).

> 💡 Key trong `errors` mặc định là tên property PascalCase (`Title`). Muốn camelCase cho khớp JSON: `ValidatorOptions.Global.PropertyNameResolver = (_, member, _) => member is null ? null : JsonNamingPolicy.CamelCase.ConvertName(member.Name);`.

## 🛠️ Áp dụng vào BookstoreApi

**1. `BookstoreApi.csproj`** — thêm package:

```xml
<PackageReference Include="FluentValidation.DependencyInjectionExtensions" Version="12.*" />
```

**2. `Features/Books/BookValidators.cs`** (file mới):

```csharp
using FluentValidation;

namespace BookstoreApi.Features.Books;

public sealed class CreateBookRequestValidator : AbstractValidator<CreateBookRequest>
{
    public CreateBookRequestValidator()
    {
        RuleFor(x => x.Title)
            .NotEmpty().WithMessage("Tiêu đề không được để trống.")
            .MaximumLength(200);

        RuleFor(x => x.Isbn)
            .NotEmpty()
            .Matches(@"^\d{13}$").WithMessage("ISBN phải gồm đúng 13 chữ số.");

        RuleFor(x => x.Price)
            .GreaterThan(0)
            .PrecisionScale(10, 2, ignoreTrailingZeros: true);

        RuleFor(x => x.Stock).GreaterThanOrEqualTo(0);

        RuleFor(x => x.AuthorId).GreaterThan(0);
    }
}

public sealed class UpdateBookRequestValidator : AbstractValidator<UpdateBookRequest>
{
    public UpdateBookRequestValidator()
    {
        RuleFor(x => x.Title).NotEmpty().MaximumLength(200);
        RuleFor(x => x.Isbn).NotEmpty().Matches(@"^\d{13}$");
        RuleFor(x => x.Price).GreaterThan(0).PrecisionScale(10, 2, ignoreTrailingZeros: true);
        RuleFor(x => x.Stock).GreaterThanOrEqualTo(0);
        RuleFor(x => x.AuthorId).GreaterThan(0);
    }
}
```

> 💡 ISBN trùng và `AuthorId` không tồn tại **không** kiểm tra ở đây — chúng cần dữ liệu và thuộc về service (Bài 5 ném `ConflictException`/`NotFoundException`; Bài 6 thêm unique index).

**3. `Common/Validation/ValidationFilter.cs`** (file mới) — filter generic + extension cho gọn:

```csharp
using FluentValidation;

namespace BookstoreApi.Common.Validation;

public sealed class ValidationFilter<T>(IValidator<T> validator) : IEndpointFilter
{
    public async ValueTask<object?> InvokeAsync(EndpointFilterInvocationContext context, EndpointFilterDelegate next)
    {
        var argument = context.Arguments.OfType<T>().FirstOrDefault();
        if (argument is null)
        {
            return TypedResults.Problem("Request body bị thiếu.", statusCode: StatusCodes.Status400BadRequest);
        }

        var result = await validator.ValidateAsync(argument, context.HttpContext.RequestAborted);
        if (!result.IsValid)
        {
            return TypedResults.ValidationProblem(result.ToDictionary());
        }

        return await next(context);
    }
}

public static class ValidationFilterExtensions
{
    public static RouteHandlerBuilder WithValidation<T>(this RouteHandlerBuilder builder) =>
        builder
            .AddEndpointFilter<ValidationFilter<T>>()
            .ProducesValidationProblem();          // ghi response 400 vào OpenAPI
}
```

**4. `Features/Books/BookEndpoints.cs`** — gắn filter cho `POST` và `PUT` (phần còn lại giữ nguyên):

```csharp
using BookstoreApi.Common.Validation;
// ...

        group.MapPost("/", Create)
            .WithSummary("Tạo sách mới")
            .WithValidation<CreateBookRequest>();

        group.MapPut("/{id:int}", Update)
            .WithSummary("Cập nhật sách")
            .WithValidation<UpdateBookRequest>();
```

**5. `Program.cs`** — đăng ký validator (thêm một dòng cạnh các service khác):

```csharp
using FluentValidation;
// ...
builder.Services.AddValidatorsFromAssemblyContaining<Program>();
```

**6. Chạy thử:**

```http
POST {{host}}/api/books
Content-Type: application/json

{ "title": "", "isbn": "12", "price": 0, "stock": -1, "authorId": 0 }
```

```json
HTTP/1.1 400 Bad Request
Content-Type: application/problem+json

{
  "type": "https://tools.ietf.org/html/rfc9110#section-15.5.1",
  "title": "One or more validation errors occurred.",
  "status": 400,
  "errors": {
    "Title": ["Tiêu đề không được để trống."],
    "Isbn": ["ISBN phải gồm đúng 13 chữ số."],
    "Price": ["'Price' must be greater than '0'."],
    "Stock": ["'Stock' must be greater than or equal to '0'."],
    "AuthorId": ["'Author Id' must be greater than '0'."]
  }
}
```

Request hợp lệ vẫn trả `201` như cũ. JSON hỏng (`{"title":`) bị chặn **trước** filter ở bước binding → 400 (Bài 5 sẽ chuẩn hóa body lỗi này).

**Trạng thái BookstoreApi sau bài này:**

```
BookstoreApi/
├── Program.cs
├── Common/
│   ├── Options/BookstoreOptions.cs
│   └── Validation/ValidationFilter.cs      ← mới
└── Features/
    ├── Authors/Author.cs
    └── Books/
        ├── Book.cs, BookDtos.cs, BookValidators.cs   ← mới
        ├── IBookService.cs, InMemoryBookService.cs
        └── BookEndpoints.cs                ← sửa
```

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Khắc phục |
|-----|-----------|
| Viết validator nhưng quên `AddValidatorsFromAssemblyContaining` → filter không tạo được (lỗi resolve `IValidator<T>`) | Đăng ký validator trong `Program.cs` |
| Quên gắn filter cho `PUT` → update bỏ qua validation | Dùng extension `WithValidation<T>()` cho mọi endpoint có body; viết test |
| Gọi `Validate()` với validator có `MustAsync` | Luôn dùng `ValidateAsync` |
| Validator gọi DB để kiểm tra unique → vẫn trùng khi có request đồng thời | Unique constraint ở DB + bắt lỗi ở service |
| DataAnnotations trên record với `[property: ...]` trong MVC → exception lúc chạy | Gắn attribute vào tham số, hoặc dùng class/FluentValidation |
| Trả lỗi validation bằng `200 { success: false }` | `400` + `ValidationProblemDetails` |
| Mỗi chỗ một format lỗi | Mọi lỗi đều là ProblemDetails (Bài 5) |

Best practices:

- ✅ Validation format ở rìa (filter), business rule ở service, ràng buộc cứng ở DB.
- ✅ Một validator cho mỗi request DTO; tái sử dụng rule bằng `Include()` hoặc extension method trên `IRuleBuilder`.
- ✅ Thông báo lỗi hướng tới người dùng cuối, không lộ chi tiết nội bộ.
- ✅ Unit test validator (`FluentValidation.TestHelper`).

## 💼 Câu hỏi phỏng vấn

**1. DataAnnotations và FluentValidation khác nhau thế nào? Khi nào chọn cái nào?**
<details><summary>Đáp án</summary>

DataAnnotations là attribute gắn lên model, có sẵn trong .NET, tự chạy với `[ApiController]` và với Minimal API từ .NET 10 (`AddValidation`); phù hợp rule đơn giản. FluentValidation là thư viện viết rule bằng code trong class riêng: biểu đạt rule phức tạp, điều kiện, nhiều field, async, dễ test, DTO sạch. Dự án lớn/rule phức tạp thường chọn FluentValidation; dự án nhỏ hoặc cần ít dependency dùng DataAnnotations.
</details>

**2. Endpoint filter khác middleware ở điểm nào?**
<details><summary>Đáp án</summary>

Middleware chạy cho mọi request, trước routing/binding, chỉ thấy `HttpContext`. Endpoint filter gắn vào endpoint hoặc route group cụ thể, chạy sau khi tham số đã được bind, đọc/sửa được `context.Arguments` và giá trị trả về của handler. Vì vậy validation theo kiểu DTO hợp với endpoint filter hơn.
</details>

**3. Có nên kiểm tra "ISBN đã tồn tại" trong validator không?**
<details><summary>Đáp án</summary>

Có thể (`MustAsync`) để báo lỗi thân thiện sớm, nhưng không đủ: hai request đồng thời đều thấy "chưa tồn tại" rồi cùng insert (race condition). Đảm bảo thật sự phải là unique constraint ở DB, và service xử lý vi phạm thành 409 Conflict. Ngoài ra validator gọi DB làm chậm và khó test hơn; nhiều team giữ validator "thuần" (không I/O).
</details>

**4. Response lỗi validation nên có dạng gì?**
<details><summary>Đáp án</summary>

Status 400 (một số API dùng 422 cho lỗi ngữ nghĩa), `Content-Type: application/problem+json`, body theo RFC 9457 với `type`, `title`, `status` và extension `errors` là map `field → [messages]`. ASP.NET Core có sẵn `HttpValidationProblemDetails`/`TypedResults.ValidationProblem`. Thống nhất một format cho mọi endpoint.
</details>

**5. Minimal API trước .NET 10 validate DataAnnotations như thế nào?**
<details><summary>Đáp án</summary>

Không tự động. Phải tự gọi `Validator.TryValidateObject(obj, new ValidationContext(obj), results, validateAllProperties: true)` trong handler hoặc endpoint filter, hoặc dùng thư viện như MiniValidation/FluentValidation. Từ .NET 10 có `builder.Services.AddValidation()` với source generator.
</details>

**6. Vì sao filter dùng `AddEndpointFilter<ValidationFilter<T>>()` inject được validator Scoped?**
<details><summary>Đáp án</summary>

`AddEndpointFilter<TFilter>` tạo instance filter cho mỗi lần gọi bằng `ActivatorUtilities` với `HttpContext.RequestServices` (provider của scope request), nên dependency Scoped được resolve đúng scope, không bị captive.
</details>

## 🏋️ Bài tập

**Cơ bản**
1. Thêm validator và filter như bài; thử ít nhất 5 request sai khác nhau.
2. Thêm rule: `Title` không được chỉ chứa khoảng trắng; `Price` tối đa 10.000.

**Trung bình**
3. Thay `Matches(@"^\d{13}$")` bằng rule `Must(BeValidIsbn13)` kiểm tra checksum ISBN-13. Viết unit test với `FluentValidation.TestHelper`: `validator.TestValidate(request).ShouldHaveValidationErrorFor(x => x.Isbn)`.
4. Loại bỏ trùng lặp giữa hai validator: tạo extension `IRuleBuilder<T, string> ValidIsbn<T>(this IRuleBuilder<T, string> rule)` và dùng ở cả hai.

**Nâng cao**
5. Viết `ValidationFilterFactory` dùng `group.AddEndpointFilterFactory(...)`: lúc khởi động, duyệt `context.MethodInfo.GetParameters()`, nếu có `IValidator<TParam>` trong DI thì gắn validation — áp một lần cho cả group, không cần `WithValidation<T>()` từng endpoint.
6. (Cần .NET 10) Tạo một nhánh thử nghiệm dùng `AddValidation()` + DataAnnotations thay cho FluentValidation. So sánh: lượng code, khả năng biểu đạt rule, thông báo lỗi.

## 🔗 Tài liệu tham khảo

- [Model validation in ASP.NET Core MVC](https://learn.microsoft.com/aspnet/core/mvc/models/validation)
- [Validation support in Minimal APIs (.NET 10)](https://learn.microsoft.com/aspnet/core/fundamentals/minimal-apis#validation-support-in-minimal-apis)
- [Filters in Minimal API apps](https://learn.microsoft.com/aspnet/core/fundamentals/minimal-apis/min-api-filters)
- [System.ComponentModel.DataAnnotations](https://learn.microsoft.com/dotnet/api/system.componentmodel.dataannotations)
- [FluentValidation documentation](https://docs.fluentvalidation.net/en/latest/)
- [FluentValidation — ASP.NET Core integration](https://docs.fluentvalidation.net/en/latest/aspnet.html)
- [RFC 9457 — Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457)
