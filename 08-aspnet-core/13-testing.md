# Bài 13: Testing ⭐

> Giai đoạn C#-2: ASP.NET Core Backend · [← Bài trước](12-files-email.md) · [Roadmap](ROADMAP.md) · [Bài sau →](14-logging-observability.md)

> **Project xuyên suốt – BookstoreApi:** đến giờ BookstoreApi đã có CRUD, đặt hàng trong transaction, JWT, outbox, upload ảnh, email — nhưng chưa có test nào. Bài này thêm project `BookstoreApi.Tests`: **unit test** với xUnit + NSubstitute + Shouldly cho handler/validator, và **integration test** chạy cả API thật trên PostgreSQL thật (Testcontainers) bằng `WebApplicationFactory<Program>`, kể cả kiểm tra 401/403 và luồng đặt hàng.

## 🎯 Mục tiêu

- Hiểu test pyramid trong .NET và chọn đúng loại test cho từng phần của BookstoreApi.
- Viết test với **xUnit**: `[Fact]`, `[Theory]`, fixture, `IAsyncLifetime`, chia sẻ fixture giữa các class.
- Assert dễ đọc với **Shouldly** (hoặc `Assert` có sẵn) — và hiểu vì sao bài này **không** dùng FluentAssertions v8.
- Tạo test double bằng **NSubstitute**; biết vụ SponsorLink của Moq.
- Viết integration test với **`WebApplicationFactory<Program>`** + **Testcontainers PostgreSQL**, thay service trong test, giả lập đăng nhập.
- Cố định thời gian bằng `FakeTimeProvider`; giữ test độc lập và nhanh.

## 🧰 Chuẩn bị

**Trạng thái BookstoreApi trước bài này:** Minimal API `/api/books` (MapGroup) với `IBookService`, FluentValidation endpoint filter (`CreateBookRequestValidator`), `GlobalExceptionHandler` + ProblemDetails, EF Core + PostgreSQL có migrations, `OrderService` đặt hàng trong transaction và ghi `OutboxMessage` ([Bài 11](11-background-messaging.md)), JWT + policy `AdminOnly`, `OrderPlacedHandler` gửi mail qua `IEmailSender` ([Bài 12](12-files-email.md)), `TimeProvider` được inject thay cho `DateTimeOffset.UtcNow`.

Cần **Docker** đang chạy cho Testcontainers. Tạo test project:

```bash
dotnet new console -o tests/BookstoreApi.Tests      # rồi sửa .csproj như dưới (xUnit v3 là exe)
cd tests/BookstoreApi.Tests
dotnet add package xunit.v3
dotnet add package xunit.runner.visualstudio
dotnet add package Microsoft.NET.Test.Sdk
dotnet add package NSubstitute
dotnet add package Shouldly
dotnet add package Microsoft.AspNetCore.Mvc.Testing
dotnet add package Testcontainers.PostgreSql
dotnet add package Microsoft.Extensions.TimeProvider.Testing
dotnet add reference ../../src/BookstoreApi/BookstoreApi.csproj
```

> Có template sẵn: `dotnet new install xunit.v3.templates` rồi `dotnet new xunit3`. Template `dotnet new xunit` đi kèm SDK vẫn tạo project xUnit **v2**.

```xml
<!-- tests/BookstoreApi.Tests/BookstoreApi.Tests.csproj -->
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <OutputType>Exe</OutputType>          <!-- xUnit v3: test project là chương trình chạy được -->
    <IsPackable>false</IsPackable>
  </PropertyGroup>
  <ItemGroup>
    <Using Include="Xunit" />
    <Using Include="Shouldly" />
    <Using Include="NSubstitute" />
  </ItemGroup>
  <!-- PackageReference + ProjectReference do lệnh trên thêm vào -->
</Project>
```

Cấu trúc đề xuất:

```
BookstoreApi.sln
├── src/BookstoreApi/              (project chính)
└── tests/BookstoreApi.Tests/
    ├── Unit/                      OrderPlacedHandlerTests, BookEndpointsTests, CreateBookRequestValidatorTests
    └── Integration/               BookstoreApiFactory, TestAuthHandler, BooksApiTests, OrdersApiTests
```

## 📚 Lý thuyết

### 1. Test pyramid cho ASP.NET Core

```
                 ▲  chậm, đắt
                ╱ ╲
               ╱E2E╲          vài luồng: Playwright / k6 trên môi trường staging
              ╱─────╲
             ╱ Integ-╲        WebApplicationFactory + Testcontainers:
            ╱ ration  ╲       HTTP → middleware → auth → validation → EF Core → Postgres thật
           ╱───────────╲
          ╱    Unit     ╲     logic thuần, handler, validator, endpoint handler với mock
         ╱───────────────╲
                 ▼  nhanh, rẻ
```

| Thành phần BookstoreApi | Loại test phù hợp | Lý do |
|---|---|---|
| `CreateBookRequestValidator`, tính giá, mapping | Unit | Logic thuần, không I/O |
| `OrderPlacedHandler` (phụ thuộc `IEmailSender`) | Unit + mock | Dependency là interface của mình |
| Endpoint handler gọi `IBookService` | Unit + mock | Kiểm tra mapping kết quả → status code |
| `BookService`, `OrderService` (dùng `DbContext` trực tiếp) | **Integration** (Postgres thật) | Mock `DbContext` vừa khó vừa vô nghĩa — lỗi thật nằm ở SQL, transaction, constraint |
| Auth, rate limit, ProblemDetails, routing | Integration | Do middleware pipeline quyết định |

> **Không dùng EF Core InMemory provider để test.** Microsoft khuyến cáo không dùng nó cho test vì nó không phải database quan hệ: không có transaction, không kiểm tra constraint, LINQ dịch khác. SQLite in-memory gần hơn nhưng vẫn khác PostgreSQL. Dùng **Testcontainers** để chạy đúng Postgres như production.

### 2. xUnit cơ bản

```csharp
public class PriceCalculatorTests
{
    [Fact]                                   // một test, không tham số
    public void Total_IsZero_ForEmptyCart()
        => PriceCalculator.Total([]).ShouldBe(0m);

    [Theory]                                 // một test, nhiều bộ dữ liệu
    [InlineData(100_000, 1, 100_000)]
    [InlineData(250_000, 2, 450_000)]        // ≥ 500k giảm 10%
    public void Total_AppliesDiscount(decimal price, int qty, decimal expected)
        => PriceCalculator.Total([new(price, qty)]).ShouldBe(expected);
}
```

| xUnit | Tương đương JUnit 5 | Ghi chú |
|---|---|---|
| `[Fact]` | `@Test` | |
| `[Theory]` + `[InlineData]` / `[MemberData]` / `[ClassData]` | `@ParameterizedTest` + `@CsvSource` / `@MethodSource` | `TheoryData<T1,T2>` cho dữ liệu có kiểu |
| **Constructor** | `@BeforeEach` | xUnit tạo **instance mới cho mỗi test** |
| `IDisposable` / `IAsyncDisposable` | `@AfterEach` | |
| `IAsyncLifetime` | `@BeforeEach` async | v3: `ValueTask InitializeAsync()` |
| `IClassFixture<T>` | `@BeforeAll` (static) | Một instance `T` dùng chung cho mọi test trong class |
| `ICollectionFixture<T>` + `[Collection]` | Không có trực tiếp | Dùng chung giữa nhiều class; các class cùng collection **không chạy song song** |
| `[Fact(Skip = "...")]` | `@Disabled` | |
| `[Trait("Category", "Integration")]` | `@Tag` | Lọc: `dotnet test --filter Category=Integration` |

**xUnit v3 vs v2:** v3 (khuyên dùng cho project mới) — test project là exe, `IAsyncLifetime` dùng `ValueTask`, có `TestContext.Current.CancellationToken` (bị hủy khi test timeout/người dùng dừng), hỗ trợ Microsoft Testing Platform. Code mẫu trên mạng phần lớn là v2: `IAsyncLifetime` trả `Task`, không có `TestContext`.

> ☕ **So với Spring:** Spring test có ApplicationContext caching và `@SpringBootTest`; ASP.NET Core có `WebApplicationFactory` — mỗi instance factory là một app riêng, chia sẻ bằng class/collection fixture. Xem [Spring Bài 13](../02-spring-boot/13-testing.md).

### 3. Assertion: `Assert`, Shouldly và chuyện license

```csharp
// xUnit Assert – có sẵn, đủ dùng
Assert.Equal(3, book.Stock);
Assert.NotNull(response.Headers.Location);
var ex = await Assert.ThrowsAsync<InvalidOperationException>(() => sut.RunAsync(ct));

// Shouldly – đọc như câu, thông báo lỗi chứa cả biểu thức
book.Stock.ShouldBe(3);                       // "book.Stock should be 3 but was 5"
response.Headers.Location.ShouldNotBeNull();
var ex2 = await Should.ThrowAsync<InvalidOperationException>(() => sut.RunAsync(ct));
orders.ShouldContain(o => o.Status == OrderStatus.Cancelled);
```

> **FluentAssertions v8+ chuyển sang license thương mại** (Xceed) — dùng cho dự án thương mại phải trả phí; v7 vẫn Apache-2.0 nhưng chỉ nhận bản sửa lỗi nghiêm trọng. Bài này dùng **Shouldly** (BSD-3) và `Assert` của xUnit. Nếu project cũ đang dùng FluentAssertions, ghim `< 8.0.0` hoặc cân nhắc chuyển (AwesomeAssertions là fork cộng đồng của v7).

### 4. Test double với NSubstitute

| Thuật ngữ | Ý nghĩa |
|---|---|
| **Stub** | Trả dữ liệu định sẵn (`Returns`) |
| **Mock** | Kiểm tra đã được gọi đúng (`Received`) |
| **Fake** | Cài đặt đơn giản chạy thật (`FakeTimeProvider`, `InMemoryEmailSender`) |

```csharp
var email = Substitute.For<IEmailSender>();

// Stub
bookService.GetByIdAsync(1, Arg.Any<CancellationToken>()).Returns(book);
email.SendAsync(Arg.Any<EmailMessage>(), Arg.Any<CancellationToken>())
     .Returns(Task.FromException(new IOException("SMTP down")));   // hoặc .ThrowsAsync(...) từ NSubstitute.ExceptionExtensions

// Verify
await email.Received(1).SendAsync(Arg.Is<EmailMessage>(m => m.To == "an@example.com"), Arg.Any<CancellationToken>());
await email.DidNotReceive().SendAsync(Arg.Any<EmailMessage>(), Arg.Any<CancellationToken>());
```

Quy tắc:

- Chỉ mock **interface của mình** (`IEmailSender`, `IBookService`, `IShippingClient`). Không mock `DbContext`, `HttpClient`, `IConfiguration` — dùng thật hoặc fake.
- Assert **kết quả/trạng thái** là chính; `Received` chỉ dùng khi tương tác *là* hành vi cần kiểm tra (gửi email, publish event).
- Mock quá nhiều = test gắn chặt vào cài đặt, refactor là vỡ.

> **Về Moq:** Moq phổ biến hơn, nhưng bản 4.20.0 (8/2023) từng nhúng **SponsorLink** — đọc email git của máy build, hash và gửi đi để kiểm tra tài trợ — gây phản ứng mạnh về quyền riêng tư; tính năng đã bị gỡ ở bản sau. Bài này dùng **NSubstitute** (BSD-3), cú pháp gọn hơn. Nếu project đã dùng Moq, tránh 4.20.0 và rà soát trước khi nâng cấp.

### 5. Kiểm soát thời gian: `FakeTimeProvider`

Code gọi `DateTimeOffset.UtcNow` trực tiếp thì không test được logic "hủy đơn quá 24 giờ". BookstoreApi inject `TimeProvider` (.NET 8+); trong test thay bằng `FakeTimeProvider`:

```csharp
var time = new FakeTimeProvider(new DateTimeOffset(2026, 1, 1, 8, 0, 0, TimeSpan.Zero));
time.Advance(TimeSpan.FromHours(25));     // tua thời gian, kể cả kích hoạt timer/PeriodicTimer tạo từ TimeProvider
```

### 6. `WebApplicationFactory<Program>` hoạt động thế nào

```
  Test ──HttpClient──► TestServer (in-memory, không mở port)
                          │
                          ▼
            Program.cs THẬT: middleware, auth, endpoint, DI, EF Core
                          │   ConfigureWebHost / ConfigureTestServices: ghi đè cấu hình & service
                          ▼
            PostgreSQL thật trong container (Testcontainers)
```

- Package `Microsoft.AspNetCore.Mvc.Testing` dùng cho cả Minimal API lẫn Controller.
- Với top-level statements, class `Program` sinh ra là `internal` → thêm cuối `Program.cs`: `public partial class Program;` (hoặc `InternalsVisibleTo`). **Lưu ý .NET 10:** source generator đã tự sinh `public partial class Program`, dòng này trở nên thừa (vô hại); project .NET 8/9 vẫn cần.
- `builder.UseSetting(key, value)` ghi đè cấu hình **trước** khi `Program.cs` đọc nó; `ConfigureTestServices` chạy **sau** đăng ký của app → dùng để thay service (`RemoveAll` + `Add`).
- `factory.Services` là root `IServiceProvider` của app → tạo scope để seed/kiểm tra DB.

### 7. Xác thực trong test

Hai cách:

| Cách | Ưu | Nhược |
|---|---|---|
| Gọi `/api/auth/register` + `/api/auth/login` lấy JWT thật | Test luôn cả luồng auth | Chậm hơn, khó tạo user Admin |
| **`TestAuthHandler`**: scheme giả đọc header `X-Test-UserId`, `X-Test-Role` | Nhanh, chọn role tùy ý | Không kiểm tra phần phát/validate token |

Thực tế: vài test riêng cho luồng login thật; còn lại dùng `TestAuthHandler`. Policy `AdminOnly` vẫn chạy thật — chỉ nguồn danh tính là giả.

## 🛠️ Áp dụng vào BookstoreApi

| File | Thay đổi |
|---|---|
| `Program.cs` | **Sửa** – thêm `public partial class Program;` ở cuối (nếu < .NET 10) |
| `tests/BookstoreApi.Tests/BookstoreApi.Tests.csproj` | **Mới** |
| `Unit/OrderPlacedHandlerTests.cs`, `Unit/BookEndpointsTests.cs`, `Unit/CreateBookRequestValidatorTests.cs` | **Mới** |
| `Integration/BookstoreApiFactory.cs`, `Integration/TestAuthHandler.cs` | **Mới** – factory + Testcontainers + auth giả |
| `Integration/BooksApiTests.cs`, `Integration/OrdersApiTests.cs` | **Mới** |

### Bước 1 – Unit test handler với NSubstitute

```csharp
// Unit/OrderPlacedHandlerTests.cs
using BookstoreApi.Features.Orders;
using BookstoreApi.Infrastructure.Email;
using Microsoft.Extensions.Logging.Abstractions;

namespace BookstoreApi.Tests.Unit;

public class OrderPlacedHandlerTests
{
    private readonly IEmailSender _email = Substitute.For<IEmailSender>();
    private readonly OrderPlacedHandler _sut;

    public OrderPlacedHandlerTests()   // chạy trước MỖI test
        => _sut = new OrderPlacedHandler(_email, NullLogger<OrderPlacedHandler>.Instance);

    [Fact]
    public async Task HandleAsync_SendsConfirmationEmail_ToCustomer()
    {
        // Arrange
        var evt = new OrderPlaced(Guid.NewGuid(), OrderId: 42, UserId: 7,
            CustomerEmail: "an@example.com", Total: 350_000m, PlacedAt: DateTimeOffset.UtcNow);

        // Act
        await _sut.HandleAsync(evt, TestContext.Current.CancellationToken);

        // Assert
        await _email.Received(1).SendAsync(
            Arg.Is<EmailMessage>(m => m.To == "an@example.com" && m.Subject.Contains("#42")),
            Arg.Any<CancellationToken>());
    }

    [Fact]
    public async Task HandleAsync_PropagatesException_WhenSmtpFails()
    {
        _email.SendAsync(Arg.Any<EmailMessage>(), Arg.Any<CancellationToken>())
              .Returns(Task.FromException(new IOException("SMTP down")));
        var evt = new OrderPlaced(Guid.NewGuid(), 1, 1, "x@example.com", 1m, DateTimeOffset.UtcNow);

        var ex = await Should.ThrowAsync<IOException>(() => _sut.HandleAsync(evt, CancellationToken.None));
        ex.Message.ShouldBe("SMTP down");     // để consumer (Bài 11) nack → DLQ
    }
}
```

### Bước 2 – Unit test endpoint handler và validator

Nếu handler ở [Bài 3](03-web-api.md) là static method có tên và trả `TypedResults` (ví dụ `BookEndpoints.GetBookAsync(int id, IBookService service, CancellationToken ct)` trả `Results<Ok<BookResponse>, NotFound>`), có thể test nó như một hàm bình thường:

```csharp
// Unit/BookEndpointsTests.cs
using BookstoreApi.Features.Books;
using Microsoft.AspNetCore.Http.HttpResults;

namespace BookstoreApi.Tests.Unit;

public class BookEndpointsTests
{
    private readonly IBookService _service = Substitute.For<IBookService>();

    [Fact]
    public async Task GetBook_ReturnsOk_WhenFound()
    {
        var book = new BookResponse(1, "Clean Code", "9780132350884", 250_000m, 10, "Robert C. Martin");
        _service.GetByIdAsync(1, Arg.Any<CancellationToken>()).Returns(book);

        var result = await BookEndpoints.GetBookAsync(1, _service, CancellationToken.None);

        result.Result.ShouldBeOfType<Ok<BookResponse>>().Value.ShouldBe(book);
    }

    [Fact]
    public async Task GetBook_ReturnsNotFound_WhenMissing()
    {
        _service.GetByIdAsync(Arg.Any<int>(), Arg.Any<CancellationToken>()).Returns((BookResponse?)null);

        var result = await BookEndpoints.GetBookAsync(99, _service, CancellationToken.None);

        result.Result.ShouldBeOfType<NotFound>();
    }
}
```

`TypedResults` (không phải `Results`) là thứ làm cho kiểu trả về kiểm tra được — một lý do nữa để dùng nó ([Bài 3](03-web-api.md)).

```csharp
// Unit/CreateBookRequestValidatorTests.cs
using BookstoreApi.Features.Books;
using FluentValidation.TestHelper;

namespace BookstoreApi.Tests.Unit;

public class CreateBookRequestValidatorTests
{
    private readonly CreateBookRequestValidator _validator = new();

    public static TheoryData<CreateBookRequest, string> InvalidRequests => new()
    {
        { new("", "9780132350884", 100m, 1, 1), nameof(CreateBookRequest.Title) },
        { new("Clean Code", "123", 100m, 1, 1), nameof(CreateBookRequest.Isbn) },
        { new("Clean Code", "9780132350884", 0m, 1, 1), nameof(CreateBookRequest.Price) },
        { new("Clean Code", "9780132350884", 100m, -1, 1), nameof(CreateBookRequest.Stock) },
    };

    [Theory]
    [MemberData(nameof(InvalidRequests))]
    public void Invalid_request_has_error_on_expected_property(CreateBookRequest request, string property)
        => _validator.TestValidate(request).ShouldHaveValidationErrorFor(property);

    [Fact]
    public void Valid_request_passes()
        => _validator.TestValidate(new CreateBookRequest("Clean Code", "9780132350884", 250_000m, 10, 1))
                     .ShouldNotHaveAnyValidationErrors();
}
```

### Bước 3 – Factory với Testcontainers và auth giả

```csharp
// Integration/BookstoreApiFactory.cs
using BookstoreApi.Infrastructure.Data;
using Microsoft.AspNetCore.Authentication;
using Microsoft.AspNetCore.Hosting;
using Microsoft.AspNetCore.Mvc.Testing;
using Microsoft.AspNetCore.TestHost;
using Microsoft.EntityFrameworkCore;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.DependencyInjection.Extensions;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Time.Testing;
using Testcontainers.PostgreSql;

namespace BookstoreApi.Tests.Integration;

public sealed class BookstoreApiFactory : WebApplicationFactory<Program>, IAsyncLifetime
{
    private readonly PostgreSqlContainer _postgres =
        new PostgreSqlBuilder("postgres:17-alpine").Build();    // cùng major version với production

    public FakeTimeProvider Time { get; } = new(new DateTimeOffset(2026, 1, 1, 8, 0, 0, TimeSpan.Zero));

    public async ValueTask InitializeAsync()
    {
        await _postgres.StartAsync();

        using var scope = Services.CreateScope();             // truy cập Services → app được build
        var db = scope.ServiceProvider.GetRequiredService<BookstoreDbContext>();
        await db.Database.MigrateAsync();                     // test luôn cả migrations
    }

    protected override void ConfigureWebHost(IWebHostBuilder builder)
    {
        builder.UseEnvironment("Testing");
        builder.UseSetting("ConnectionStrings:Bookstore", _postgres.GetConnectionString());

        builder.ConfigureTestServices(services =>
        {
            // Không chạy outbox relay, RabbitMQ consumer, Hangfire server trong test API
            services.RemoveAll<IHostedService>();

            services.RemoveAll<TimeProvider>();
            services.AddSingleton<TimeProvider>(Time);

            // Scheme "Test" trở thành default → policy AdminOnly đánh giá trên principal giả
            services.AddAuthentication(TestAuthHandler.SchemeName)
                .AddScheme<AuthenticationSchemeOptions, TestAuthHandler>(TestAuthHandler.SchemeName, _ => { });
        });
    }

    public HttpClient CreateClientAs(int userId, string role = "Customer")
    {
        var client = CreateClient();
        client.DefaultRequestHeaders.Add(TestAuthHandler.UserIdHeader, userId.ToString());
        client.DefaultRequestHeaders.Add(TestAuthHandler.RoleHeader, role);
        return client;
    }

    public override async ValueTask DisposeAsync()
    {
        await _postgres.DisposeAsync();
        await base.DisposeAsync();
    }
}

[CollectionDefinition(Name)]
public sealed class ApiCollection : ICollectionFixture<BookstoreApiFactory>
{
    public const string Name = "api";   // mọi class [Collection("api")] dùng chung 1 container + 1 app
}
```

```csharp
// Integration/TestAuthHandler.cs
using System.Security.Claims;
using System.Text.Encodings.Web;
using Microsoft.AspNetCore.Authentication;
using Microsoft.Extensions.Logging;
using Microsoft.Extensions.Options;

namespace BookstoreApi.Tests.Integration;

public sealed class TestAuthHandler(
    IOptionsMonitor<AuthenticationSchemeOptions> options, ILoggerFactory logger, UrlEncoder encoder)
    : AuthenticationHandler<AuthenticationSchemeOptions>(options, logger, encoder)
{
    public const string SchemeName = "Test";
    public const string UserIdHeader = "X-Test-UserId";
    public const string RoleHeader = "X-Test-Role";

    protected override Task<AuthenticateResult> HandleAuthenticateAsync()
    {
        if (!Request.Headers.TryGetValue(UserIdHeader, out var userId))
            return Task.FromResult(AuthenticateResult.NoResult());   // → anonymous → 401 nếu endpoint cần auth

        Claim[] claims =
        [
            new(ClaimTypes.NameIdentifier, userId.ToString()),
            new("sub", userId.ToString()),
            new(ClaimTypes.Role, Request.Headers[RoleHeader].ToString())
        ];
        var principal = new ClaimsPrincipal(new ClaimsIdentity(claims, SchemeName));
        return Task.FromResult(AuthenticateResult.Success(new AuthenticationTicket(principal, SchemeName)));
    }
}
```

> Dùng claim giống claim mà code đọc ở [Bài 8](08-auth.md) (`sub`/`NameIdentifier`, `role`). Nếu Program.cs đặt `JwtBearerDefaults.AuthenticationScheme` cụ thể trong policy (`AddAuthenticationSchemes`), phải thêm scheme `Test` vào policy hoặc dùng JWT thật.

### Bước 4 – Integration test cho Books

```csharp
// Integration/BooksApiTests.cs
[Collection(ApiCollection.Name)]
public class BooksApiTests(BookstoreApiFactory factory)
{
    private readonly CancellationToken _ct = TestContext.Current.CancellationToken;

    [Fact]
    public async Task CreateBook_AsAdmin_Returns201_AndPersists()
    {
        var authorId = await SeedAuthorAsync("Martin Fowler");
        var client = factory.CreateClientAs(userId: 1, role: "Admin");
        var request = new CreateBookRequest("Refactoring", "9780134757599", 320_000m, 5, authorId);

        var response = await client.PostAsJsonAsync("/api/books", request, _ct);

        response.StatusCode.ShouldBe(HttpStatusCode.Created);
        response.Headers.Location.ShouldNotBeNull();
        var created = await response.Content.ReadFromJsonAsync<BookResponse>(_ct);
        created.ShouldNotBeNull().Title.ShouldBe("Refactoring");

        using var scope = factory.Services.CreateScope();
        var db = scope.ServiceProvider.GetRequiredService<BookstoreDbContext>();
        (await db.Books.AnyAsync(b => b.Isbn == "9780134757599", _ct)).ShouldBeTrue();
    }

    [Fact]
    public async Task CreateBook_AsCustomer_Returns403()
    {
        var client = factory.CreateClientAs(userId: 2, role: "Customer");
        var response = await client.PostAsJsonAsync("/api/books",
            new CreateBookRequest("X", "9780000000000", 1m, 1, 1), _ct);
        response.StatusCode.ShouldBe(HttpStatusCode.Forbidden);
    }

    [Fact]
    public async Task CreateBook_Anonymous_Returns401()
    {
        var response = await factory.CreateClient().PostAsJsonAsync("/api/books",
            new CreateBookRequest("X", "9780000000000", 1m, 1, 1), _ct);
        response.StatusCode.ShouldBe(HttpStatusCode.Unauthorized);
    }

    [Fact]
    public async Task CreateBook_InvalidPayload_Returns400ProblemDetails()
    {
        var client = factory.CreateClientAs(1, "Admin");
        var response = await client.PostAsJsonAsync("/api/books",
            new CreateBookRequest("", "abc", -5m, -1, 0), _ct);

        response.StatusCode.ShouldBe(HttpStatusCode.BadRequest);
        response.Content.Headers.ContentType?.MediaType.ShouldBe("application/problem+json");
        var problem = await response.Content.ReadFromJsonAsync<ValidationProblemDetails>(_ct);
        problem.ShouldNotBeNull().Errors.ShouldContainKey("Title");
    }

    private async Task<int> SeedAuthorAsync(string name)
    {
        using var scope = factory.Services.CreateScope();
        var db = scope.ServiceProvider.GetRequiredService<BookstoreDbContext>();
        var author = new Author { Name = name };
        db.Authors.Add(author);
        await db.SaveChangesAsync(_ct);
        return author.Id;
    }
}
```

### Bước 5 – Integration test cho OrderService và job

Đây là nơi kiểm tra logic `OrderService` thật: transaction, trừ tồn kho, outbox — với Postgres thật. (Giả định endpoint `POST /api/orders` nhận `PlaceOrderRequest(Items: [{ BookId, Quantity }])` và trả 409 khi hết hàng như [Bài 5](05-error-handling.md).)

```csharp
// Integration/OrdersApiTests.cs
[Collection(ApiCollection.Name)]
public class OrdersApiTests(BookstoreApiFactory factory)
{
    private readonly CancellationToken _ct = TestContext.Current.CancellationToken;

    [Fact]
    public async Task PlaceOrder_DecreasesStock_AndWritesOutboxMessage()
    {
        var (userId, bookId) = await SeedAsync(stock: 5);
        var client = factory.CreateClientAs(userId);

        var response = await client.PostAsJsonAsync("/api/orders",
            new PlaceOrderRequest([new OrderItemRequest(bookId, 2)]), _ct);

        response.StatusCode.ShouldBe(HttpStatusCode.Created);

        await using var scope = factory.Services.CreateAsyncScope();
        var db = scope.ServiceProvider.GetRequiredService<BookstoreDbContext>();
        (await db.Books.AsNoTracking().SingleAsync(b => b.Id == bookId, _ct)).Stock.ShouldBe(3);

        var outbox = await db.OutboxMessages.AsNoTracking()
            .Where(m => m.Type == nameof(OrderPlaced)).ToListAsync(_ct);
        outbox.ShouldContain(m => m.Payload.Contains($"\"UserId\":{userId}"));
    }

    [Fact]
    public async Task PlaceOrder_OutOfStock_Returns409_AndKeepsStock()
    {
        var (userId, bookId) = await SeedAsync(stock: 1);
        var client = factory.CreateClientAs(userId);

        var response = await client.PostAsJsonAsync("/api/orders",
            new PlaceOrderRequest([new OrderItemRequest(bookId, 5)]), _ct);

        response.StatusCode.ShouldBe(HttpStatusCode.Conflict);
        await using var scope = factory.Services.CreateAsyncScope();
        var db = scope.ServiceProvider.GetRequiredService<BookstoreDbContext>();
        (await db.Books.AsNoTracking().SingleAsync(b => b.Id == bookId, _ct)).Stock.ShouldBe(1);
    }

    [Fact]
    public async Task CancelUnpaidOrdersJob_CancelsOnlyOrdersOlderThan24h()
    {
        var now = factory.Time.GetUtcNow();
        var (userId, _) = await SeedAsync(stock: 1);
        await using var scope = factory.Services.CreateAsyncScope();
        var db = scope.ServiceProvider.GetRequiredService<BookstoreDbContext>();
        var oldOrder = new Order { UserId = userId, Status = OrderStatus.Pending, CreatedAt = now.AddHours(-25) };
        var newOrder = new Order { UserId = userId, Status = OrderStatus.Pending, CreatedAt = now.AddHours(-1) };
        db.Orders.AddRange(oldOrder, newOrder);
        await db.SaveChangesAsync(_ct);

        await scope.ServiceProvider.GetRequiredService<CancelUnpaidOrdersJob>().RunAsync(_ct);

        db.ChangeTracker.Clear();   // ExecuteUpdate bỏ qua change tracker → đọc lại từ DB
        (await db.Orders.SingleAsync(o => o.Id == oldOrder.Id, _ct)).Status.ShouldBe(OrderStatus.Cancelled);
        (await db.Orders.SingleAsync(o => o.Id == newOrder.Id, _ct)).Status.ShouldBe(OrderStatus.Pending);
    }

    private async Task<(int UserId, int BookId)> SeedAsync(int stock)
    {
        await using var scope = factory.Services.CreateAsyncScope();
        var db = scope.ServiceProvider.GetRequiredService<BookstoreDbContext>();
        var user = new User { Email = $"{Guid.NewGuid():N}@test.local", PasswordHash = "x", Role = "Customer" };
        var book = new Book
        {
            Title = "Test Book", Isbn = "9780000000001", Price = 100_000m, Stock = stock,
            Author = new Author { Name = "Tester" }, CreatedAt = factory.Time.GetUtcNow()
        };
        db.AddRange(user, book);
        await db.SaveChangesAsync(_ct);
        return (user.Id, book.Id);
    }
}
```

Chú ý: mỗi test **tự seed dữ liệu riêng** (email/ISBN ngẫu nhiên nếu có unique index) và chỉ assert trên dữ liệu của nó → không phụ thuộc thứ tự chạy. Nếu cần DB sạch hoàn toàn giữa các test, dùng **Respawn** (Apache-2.0) để xóa dữ liệu nhanh mà giữ schema.

### Bước 6 – Chạy test

```bash
dotnet test                                              # tất cả
dotnet test --filter "FullyQualifiedName~Unit"           # chỉ unit
dotnet test --filter "FullyQualifiedName~OrdersApiTests.PlaceOrder"
dotnet test --collect:"XPlat Code Coverage"              # coverage (coverlet.collector)
```

Lần đầu Testcontainers kéo image `postgres:17-alpine` (chậm), các lần sau vài giây. Trong CI GitHub Actions (runner `ubuntu-latest` có sẵn Docker) chạy được ngay — xem [Bài 15](15-container-cicd.md).

## ⚠️ Lỗi thường gặp & Best practices

- **Dùng EF Core InMemory để "test DB"** → pass trong test, lỗi trên Postgres (transaction, constraint, `ExecuteUpdate`, `FromSql` không chạy). Dùng Testcontainers.
- **Mock `DbContext`/`DbSet`** → test dài, giòn, không kiểm tra gì thật. Test service dùng EF Core bằng integration test.
- **Quên `public partial class Program;`** (.NET 8/9) → `WebApplicationFactory<Program>` báo lỗi truy cập.
- **Hosted service chạy trong test** → outbox relay/consumer cố kết nối RabbitMQ, test chậm hoặc lỗi ngẫu nhiên. `RemoveAll<IHostedService>()` hoặc thêm container RabbitMQ khi thật sự cần test luồng đó.
- **Mỗi test class tạo một factory + container riêng** → test suite chậm vài phút. Chia sẻ qua `ICollectionFixture`.
- **Test phụ thuộc dữ liệu của test khác** hoặc đếm tổng số bản ghi (`Count().ShouldBe(3)`) → hỏng khi thêm test mới.
- **`Thread.Sleep`/`Task.Delay` chờ worker** → chậm và flaky. Gọi trực tiếp handler/job, dùng `FakeTimeProvider`, hoặc poll có timeout.
- **`DateTime.Now` trong code** → test phụ thuộc giờ chạy. Inject `TimeProvider`.
- **Nâng FluentAssertions lên v8 vô tình** (Dependabot) trong dự án thương mại → vi phạm license. Ghim version hoặc dùng Shouldly.
- Best practice: tên test mô tả hành vi `Method_ExpectedResult_WhenCondition`; theo Arrange–Act–Assert.
- Best practice: test các nhánh lỗi (400, 401, 403, 404, 409) quan trọng không kém 200/201.

## 💼 Câu hỏi phỏng vấn

1. Vì sao xUnit tạo instance mới của test class cho mỗi test? Làm sao chia sẻ tài nguyên đắt như database container?
<details><summary>Đáp án</summary>

Để các test cô lập: field trong class không mang trạng thái từ test này sang test khác. Tài nguyên đắt được chia sẻ qua fixture: `IClassFixture<T>` (chung trong một class) hoặc `ICollectionFixture<T>` + `[Collection]` (chung giữa nhiều class; các class cùng collection chạy tuần tự). Fixture cần khởi tạo async thì cài `IAsyncLifetime`.
</details>

2. `WebApplicationFactory<Program>` làm gì? `ConfigureTestServices` khác `ConfigureServices` thế nào?
<details><summary>Đáp án</summary>

Nó khởi động app thật (chạy `Program.cs`) trên `TestServer` in-memory và cung cấp `HttpClient` gọi vào mà không cần mở cổng mạng; cho phép ghi đè cấu hình, môi trường, service. `ConfigureTestServices` chạy **sau** khi app đăng ký service, nên dùng để thay thế (`RemoveAll` + `Add`); `ConfigureServices` trong `ConfigureWebHost` chạy trước phần đăng ký của app, đăng ký ở đó có thể bị app ghi đè.
</details>

3. Vì sao không nên dùng EF Core InMemory provider cho test?
<details><summary>Đáp án</summary>

Nó không phải database quan hệ: không có transaction thật, không kiểm tra foreign key/unique constraint, không hỗ trợ raw SQL (`FromSql`) hay bulk operation (`ExecuteUpdate`/`ExecuteDelete`), LINQ được đánh giá trong bộ nhớ với ngữ nghĩa C# (ví dụ phân biệt hoa thường) thay vì SQL. Microsoft khuyến cáo không dùng nó cho test. Thay bằng database thật qua Testcontainers, hoặc SQLite in-memory nếu chấp nhận khác biệt.
</details>

4. Khi nào dùng mock, khi nào dùng fake, khi nào dùng thật?
<details><summary>Đáp án</summary>

Dùng thật cho thứ rẻ và xác định (logic thuần, validator, `DbContext` trong integration test với DB container). Fake cho hạ tầng cần điều khiển (`FakeTimeProvider`, `FakeLogger`, email sender ghi vào list). Mock/stub cho ranh giới với bên ngoài mà mình sở hữu interface (`IEmailSender`, `IShippingClient`) khi cần kiểm tra tương tác hoặc giả lập lỗi. Tránh mock thứ không sở hữu (`HttpClient`, `DbContext`) — bọc lại hoặc dùng công cụ như WireMock.Net.
</details>

5. Làm sao test endpoint cần đăng nhập với role Admin?
<details><summary>Đáp án</summary>

Hai cách: (1) lấy JWT thật — tạo user Admin trực tiếp trong DB rồi gọi `/api/auth/login`, hoặc tự ký token bằng cùng key cấu hình cho môi trường test; (2) đăng ký một `AuthenticationHandler` giả (scheme "Test") làm default trong `ConfigureTestServices`, tạo `ClaimsPrincipal` từ header. Cách 2 nhanh và linh hoạt; authorization policy vẫn chạy thật. Nên có ít nhất vài test đi qua luồng JWT thật.
</details>

6. Vì sao bài học chọn NSubstitute và Shouldly thay cho Moq và FluentAssertions?
<details><summary>Đáp án</summary>

Moq 4.20.0 từng nhúng SponsorLink thu thập (hash) email từ cấu hình git trên máy build — vấn đề quyền riêng tư và lòng tin vào chuỗi cung ứng, dù sau đó đã gỡ. FluentAssertions từ v8 chuyển sang license thương mại của Xceed, dự án thương mại phải trả phí. NSubstitute (BSD-3) và Shouldly (BSD-3) mã nguồn mở, cú pháp gọn, đủ tính năng. Bài học chung: theo dõi license và hành vi của dependency, ghim version, dùng `dotnet list package --vulnerable/--outdated`.
</details>

7. Làm sao test code phụ thuộc thời gian như "hủy đơn chưa thanh toán sau 24 giờ"?
<details><summary>Đáp án</summary>

Không gọi `DateTime.UtcNow` trực tiếp; inject `TimeProvider` (có từ .NET 8). Trong test, thay bằng `FakeTimeProvider` (package `Microsoft.Extensions.TimeProvider.Testing`), đặt thời điểm cố định và `Advance()` khi cần; timer tạo từ `TimeProvider` cũng chạy theo thời gian giả. Seed dữ liệu với thời gian tương đối so với `fake.GetUtcNow()`.
</details>

## 🏋️ Bài tập

**Cơ bản**
- Viết unit test `CreateBookRequestValidator` cho mọi rule, dùng `[Theory]` + `TheoryData`.
- Viết `OrderPlacedHandlerTests`: gửi đúng người nhận, tiêu đề chứa mã đơn, ném lỗi khi SMTP lỗi.

**Trung bình**
- Dựng `BookstoreApiFactory` + `TestAuthHandler`; test `/api/books`: 200, 201, 400, 401, 403, 404 (ProblemDetails).
- Test upload ảnh bìa ([Bài 12](12-files-email.md)) bằng `MultipartFormDataContent`; thay `IFileStorage` bằng fake in-memory trong `ConfigureTestServices`.
- Thêm test luồng login thật: register → login → dùng JWT gọi `/api/orders`.

**Nâng cao**
- Thêm container RabbitMQ (`Testcontainers.RabbitMq`) và một test end-to-end: đặt hàng → outbox relay → consumer → `IEmailSender` fake nhận được email (chờ bằng poll có timeout, không `Sleep`).
- Dùng Respawn để reset DB trước mỗi test class; so sánh thời gian chạy với cách seed dữ liệu ngẫu nhiên.
- Test concurrency: 10 request đặt cùng cuốn sách còn 5 cuốn chạy song song (`Task.WhenAll`) → tổng số đơn thành công ≤ 5, Stock không âm.

## 🔗 Tài liệu tham khảo

- [Integration tests in ASP.NET Core](https://learn.microsoft.com/aspnet/core/test/integration-tests)
- [Test Minimal API apps](https://learn.microsoft.com/aspnet/core/fundamentals/minimal-apis/test-min-api)
- [Testing against your production database system (EF Core)](https://learn.microsoft.com/ef/core/testing/) · [Choosing a testing strategy](https://learn.microsoft.com/ef/core/testing/choosing-a-testing-strategy)
- [Unit testing best practices for .NET](https://learn.microsoft.com/dotnet/core/testing/unit-testing-best-practices)
- [xUnit.net v3 – What's new](https://xunit.net/docs/getting-started/v3/whats-new)
- [NSubstitute](https://nsubstitute.github.io/) · [Shouldly](https://docs.shouldly.org/)
- [Testcontainers for .NET – PostgreSQL module](https://dotnet.testcontainers.org/modules/postgres/)
- [TimeProvider & FakeTimeProvider](https://learn.microsoft.com/dotnet/standard/datetime/timeprovider-overview)
