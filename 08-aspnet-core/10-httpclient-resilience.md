# Bài 10: HttpClient & Resilience ⭐

> Giai đoạn C#-2: ASP.NET Core Backend · [← Bài trước](09-caching-rate-limit.md) · [Roadmap](ROADMAP.md) · [Bài sau →](11-background-messaging.md)

> **Project xuyên suốt – BookstoreApi:** khi đặt hàng, BookstoreApi phải hỏi phí vận chuyển từ một **Shipping API** bên ngoài. API đó thỉnh thoảng chậm 5 giây, thỉnh thoảng trả 503, có lúc chết hẳn 10 phút. Bài này dạy cách gọi HTTP ra ngoài **đúng cách** (`IHttpClientFactory`, typed client) và **chịu lỗi** (retry, timeout, circuit breaker, fallback) để một dịch vụ bên ngoài hỏng không kéo sập BookstoreApi.

## 🎯 Mục tiêu

- Hiểu vì sao `new HttpClient()` mỗi request gây **socket exhaustion**, còn `HttpClient` singleton gây **DNS cũ**.
- Dùng `IHttpClientFactory`: named client, **typed client**, `DelegatingHandler`.
- Viết `IShippingClient` / `ShippingClient` cho BookstoreApi, cấu hình bằng Options.
- Dùng `Microsoft.Extensions.Http.Resilience`: `AddStandardResilienceHandler` và pipeline tự cấu hình.
- Biết retry **cái gì**, **bao nhiêu lần**, timeout từng lần và tổng; circuit breaker hoạt động ra sao; fallback khi dịch vụ ngoài chết.
- Truyền `CancellationToken` xuyên suốt và test được code gọi HTTP mà không cần server thật.

## 🧰 Chuẩn bị

**Trạng thái BookstoreApi trước bài này** (sau [bài 9](09-caching-rate-limit.md)): CRUD `/api/books` có HybridCache + output cache, rate limiter (`login`, `per-user`), EF Core + PostgreSQL, `OrderService.PlaceOrderAsync` đặt hàng trong một `SaveChanges` ([bài 6](06-ef-core.md)), JWT + `AdminOnly`, `GlobalExceptionHandler` + ProblemDetails. Chưa gọi dịch vụ HTTP bên ngoài nào.

Kiến thức cần: async & `CancellationToken` ([C# bài 12](../07-csharp-core/12-async-await.md)), `IDisposable` ([C# bài 6](../07-csharp-core/06-exception.md)), DI lifetime & captive dependency ([bài 2](02-dependency-injection.md)), Options pattern ([bài 1](01-aspnet-core-hosting.md)).

```bash
dotnet add package Microsoft.Extensions.Http.Resilience     # Polly v8 + tích hợp HttpClientFactory
```

> ☕ **So với Spring:** `IHttpClientFactory` + typed client tương đương `RestClient`/`WebClient` được cấu hình làm bean. `Microsoft.Extensions.Http.Resilience` (dựa trên Polly) giữ vai trò của **Resilience4j** (`@Retry`, `@CircuitBreaker`, `@TimeLimiter`), nhưng được gắn vào pipeline của HttpClient chứ không qua annotation.

---

## 📚 Lý thuyết

### 1. Hai cái bẫy của `HttpClient`

`HttpClient` implement `IDisposable`, nên phản xạ tự nhiên là viết `using`:

```csharp
// ❌ Mỗi request một HttpClient
public async Task<decimal> GetFeeAsync(string province)
{
    using var client = new HttpClient();
    return await client.GetFromJsonAsync<decimal>($"https://ship.example.com/fees?province={province}");
}
```

```
 Mỗi request: mở TCP connection mới ─► Dispose ─► socket vào TIME_WAIT (~240 s trên Windows)
 1000 req/s × 240 s  =  240 000 socket TIME_WAIT  ─►  hết port tạm  ─►  SocketException
                                                    "Only one usage of each socket address..."
```

Đó là **socket exhaustion**. Lỗi chỉ xuất hiện khi tải cao, nên chạy local không thấy.

Cách "sửa" phổ biến là dùng **một `HttpClient` static** cho cả app. Cách này hết socket exhaustion, nhưng connection được giữ mãi nên **không bao giờ resolve DNS lại**. Khi dịch vụ ngoài chuyển IP (blue-green deploy, failover), app vẫn gọi vào IP cũ.

| Cách dùng | Socket exhaustion | DNS cũ |
|---|---|---|
| `new HttpClient()` mỗi lần | ❌ bị | ✅ không |
| `static HttpClient` mặc định | ✅ không | ❌ bị |
| `static HttpClient` + `SocketsHttpHandler { PooledConnectionLifetime = 2 phút }` | ✅ | ✅ |
| **`IHttpClientFactory`** | ✅ | ✅ |

### 2. `IHttpClientFactory`

```
                 IHttpClientFactory
                        │ CreateClient("shipping")
                        ▼
 ┌──────────────── HttpClient (rẻ, tạo mới mỗi lần, Dispose thoải mái) ──────────────┐
 │                                                                                   │
 │  pipeline handler (dùng chung, sống ~2 phút rồi được thay):                       │
 │  [ApiKeyHandler] → [Resilience: timeout → retry → circuit breaker → timeout]      │
 │                  → [SocketsHttpHandler (connection pool)]  ──► mạng                │
 └───────────────────────────────────────────────────────────────────────────────────┘
```

- `HttpClient` chỉ là lớp vỏ mỏng. Thứ đắt là **handler** (giữ connection pool), và factory tái sử dụng nó.
- Handler có **vòng đời** (mặc định 2 phút). Hết hạn thì factory tạo handler mới, connection mới, resolve DNS mới. Handler cũ được dọn khi không còn ai dùng.
- Bạn được gắn thêm `DelegatingHandler` (gắn header, log…) và resilience vào pipeline.

Ba cách dùng:

```csharp
// (a) Basic
builder.Services.AddHttpClient();
// inject IHttpClientFactory → factory.CreateClient()

// (b) Named client
builder.Services.AddHttpClient("shipping", c => c.BaseAddress = new Uri("https://ship.example.com"));
// factory.CreateClient("shipping")

// (c) Typed client ← khuyến nghị
builder.Services.AddHttpClient<IShippingClient, ShippingClient>(c => c.BaseAddress = new Uri("https://ship.example.com"));
// inject IShippingClient trực tiếp
```

**Typed client** gói toàn bộ chi tiết HTTP (URL, JSON, mã lỗi) sau một interface nghiệp vụ. Code gọi chỉ thấy `GetFeeAsync(...)`, không thấy `HttpClient`.

⚠️ Typed client được đăng ký **Transient**. Đừng inject nó vào service **Singleton**: `HttpClient` bên trong sẽ bị giữ mãi, handler không bao giờ được thay, và bạn lại gặp bẫy DNS cũ (captive dependency, [bài 2](02-dependency-injection.md)). Singleton cần gọi HTTP thì inject `IHttpClientFactory` và gọi `CreateClient` mỗi lần dùng.

### 3. Lỗi tạm thời và lỗi vĩnh viễn

Không phải lỗi nào cũng nên retry:

| Loại | Ví dụ | Retry? |
|---|---|---|
| Tạm thời (transient) | `HttpRequestException` (mất kết nối), 408, 429, 500, 502, 503, 504, timeout | ✅ |
| Vĩnh viễn | 400, 401, 403, 404, 422 | ❌ gọi lại vẫn sai |
| Request **không idempotent** | `POST /payments` bị timeout: không biết server đã xử lý chưa | ⚠️ chỉ retry nếu API có idempotency key |

### 4. Các chiến lược resilience

```
 request ─► [Total timeout 10s] ─► [Retry ×3, backoff + jitter] ─► [Circuit breaker] ─► [Attempt timeout 2s] ─► server
```

**Timeout từng lần (attempt timeout).** `HttpClient.Timeout` mặc định là **100 giây**. Một dịch vụ treo có thể giữ thread và connection của bạn gần 2 phút. Hãy đặt timeout cho từng lần gọi theo SLA của dịch vụ ngoài, ví dụ 2 giây.

**Retry với exponential backoff + jitter.**

```
 lần 1 ✗ ─ chờ ~200ms ─ lần 2 ✗ ─ chờ ~400ms ─ lần 3 ✗ ─ chờ ~800ms ─ lần 4
           (± ngẫu nhiên)
```

Backoff giúp dịch vụ đang quá tải có thời gian hồi phục. **Jitter** (thêm ngẫu nhiên) tránh việc 1000 client cùng retry vào đúng một thời điểm (thundering herd).

**Total timeout.** Giới hạn tổng thời gian kể cả retry. Không có nó: 4 lần × 2 giây + các khoảng chờ thì user phải đợi 10 giây hoặc hơn.

**Circuit breaker.**

```
        tỉ lệ lỗi > 50% trong 30s
 CLOSED ─────────────────────────► OPEN ── (15s, mọi request fail ngay: BrokenCircuitException)
   ▲                                │
   │  request thử thành công        ▼
   └──────────────────────────── HALF-OPEN (cho 1 request thử đi qua)
                                    │ thất bại
                                    └──────► OPEN lại
```

Khi dịch vụ ngoài đã chết, retry chỉ làm nó chết lâu hơn và làm app bạn chậm theo. Circuit breaker "ngắt cầu dao": **fail nhanh** để giải phóng tài nguyên, sau đó thử lại một cách thận trọng.

**Fallback.** Khi mọi cách đều thất bại thì làm gì? Với phí ship: dùng **phí cố định** và ghi log/metric. Đơn hàng vẫn đặt được; đây là quyết định nghiệp vụ, không phải kỹ thuật.

### 5. `AddStandardResilienceHandler`

Một dòng, có sẵn bộ mặc định hợp lý (theo thứ tự từ ngoài vào trong):

| Strategy | Mặc định |
|---|---|
| Rate limiter (concurrency) | 1000 request đồng thời |
| Total request timeout | 30 s |
| Retry | 3 lần, exponential backoff + jitter, base 2 s; retry lỗi transient (5xx, 408, 429, `HttpRequestException`, timeout) |
| Circuit breaker | mở khi tỉ lệ lỗi ≥ 10% với ≥ 100 request trong 30 s; mở 5 s |
| Attempt timeout | 10 s |

```csharp
builder.Services.AddHttpClient<IShippingClient, ShippingClient>(...)
    .AddStandardResilienceHandler(o =>
    {
        o.AttemptTimeout.Timeout = TimeSpan.FromSeconds(2);
        o.TotalRequestTimeout.Timeout = TimeSpan.FromSeconds(10);
        o.CircuitBreaker.SamplingDuration = TimeSpan.FromSeconds(30);   // phải ≥ 2 × AttemptTimeout
        o.Retry.MaxRetryAttempts = 3;
    });
```

Các option được **validate khi khởi động**. Ví dụ, `SamplingDuration` nhỏ hơn 2 lần `AttemptTimeout` thì app ném lỗi ngay lúc start, chứ không âm thầm chạy sai.

### 6. Pipeline tự cấu hình

Khi cần kiểm soát chi tiết (ví dụ chỉ retry 503 và timeout), tự dựng pipeline:

```csharp
builder.Services.AddHttpClient<IShippingClient, ShippingClient>(...)
    .AddResilienceHandler("shipping", pipeline =>
    {
        pipeline.AddTimeout(TimeSpan.FromSeconds(10));                       // total

        pipeline.AddRetry(new HttpRetryStrategyOptions
        {
            MaxRetryAttempts = 3,
            BackoffType = DelayBackoffType.Exponential,
            UseJitter = true,
            Delay = TimeSpan.FromMilliseconds(200),
            ShouldHandle = args => ValueTask.FromResult(args.Outcome switch
            {
                { Exception: HttpRequestException or TimeoutRejectedException } => true,
                { Result.StatusCode: HttpStatusCode.ServiceUnavailable or HttpStatusCode.GatewayTimeout } => true,
                _ => false
            })
        });

        pipeline.AddCircuitBreaker(new HttpCircuitBreakerStrategyOptions
        {
            FailureRatio = 0.5,
            MinimumThroughput = 10,
            SamplingDuration = TimeSpan.FromSeconds(30),
            BreakDuration = TimeSpan.FromSeconds(15)
        });

        pipeline.AddTimeout(TimeSpan.FromSeconds(2));                        // per attempt
    });
```

**Thứ tự quan trọng.** Strategy thêm trước nằm **ngoài**. Total timeout phải ở ngoài retry, nếu không nó chỉ bao một lần thử. Attempt timeout phải ở trong retry để mỗi lần thử có timeout riêng.

⚠️ Đừng chồng `AddStandardResilienceHandler` lên một `AddResilienceHandler` khác cho cùng client: retry lồng retry thì 3 × 3 = 9 lần gọi.

### 7. `CancellationToken` xuyên suốt

```
 client đóng tab ─► HttpContext.RequestAborted ─► endpoint ct ─► OrderService ct ─► ShippingClient ct ─► HttpClient
```

Truyền token đến tận `HttpClient.GetAsync(..., ct)`. User đã bỏ đi thì không còn lý do gọi tiếp Shipping API, và resilience pipeline cũng dừng retry ngay khi token bị hủy.

Phân biệt hai loại hủy khi bắt exception:
- `OperationCanceledException` **khi `ct.IsCancellationRequested`**: user hủy. Để nó lan ra, đừng nuốt.
- `TimeoutRejectedException`: dịch vụ ngoài quá chậm. Đây là lỗi của dịch vụ, có thể fallback.

---

## 🛠️ Áp dụng vào BookstoreApi

| File | Thay đổi |
|------|----------|
| `BookstoreApi.csproj` | + `Microsoft.Extensions.Http.Resilience` |
| `appsettings.json` | + section `Shipping` (`BaseUrl`, `FlatFee`); `Shipping:ApiKey` trong user-secrets |
| `Infrastructure/Shipping/ShippingOptions.cs` | **Mới** |
| `Infrastructure/Shipping/IShippingClient.cs`, `ShippingClient.cs` | **Mới**: typed client |
| `Infrastructure/Shipping/ApiKeyHandler.cs` | **Mới**: `DelegatingHandler` gắn header `X-Api-Key` |
| `Infrastructure/Shipping/ShippingSetup.cs` | **Mới**: `AddShipping()` đăng ký client + resilience |
| `Features/Orders/Order.cs` | + `decimal ShippingFee` |
| `Features/Orders/OrderDtos.cs` | `PlaceOrderRequest` + `Province` (tùy chọn); `OrderResponse` + `ShippingFee` |
| `Features/Orders/OrderService.cs` | Gọi `IShippingClient` **trước** khi ghi DB, fallback phí cố định |
| `Infrastructure/Data/Migrations/` | **Mới**: `AddShippingFee` |
| `Program.cs` | `builder.Services.AddShipping(builder.Configuration)` |

Giả định Shipping API: `GET /v1/fees?province=79&weightGrams=1200`, header `X-Api-Key`, trả `{ "fee": 32000, "currency": "VND" }`.

**1. Options:**

```csharp
// Infrastructure/Shipping/ShippingOptions.cs
using System.ComponentModel.DataAnnotations;

namespace BookstoreApi.Infrastructure.Shipping;

public sealed class ShippingOptions
{
    public const string SectionName = "Shipping";

    [Required, Url] public string BaseUrl { get; init; } = "";
    [Required] public string ApiKey { get; init; } = "";
    [Range(0, 1_000_000)] public decimal FlatFee { get; init; } = 30_000;   // fallback khi API lỗi
    [Range(1, 10_000)] public int GramsPerBook { get; init; } = 400;
}
```

**2. Typed client:**

```csharp
// Infrastructure/Shipping/IShippingClient.cs
namespace BookstoreApi.Infrastructure.Shipping;

public interface IShippingClient
{
    Task<decimal> GetFeeAsync(string province, int weightGrams, CancellationToken ct = default);
}
```

```csharp
// Infrastructure/Shipping/ShippingClient.cs
using System.Globalization;

namespace BookstoreApi.Infrastructure.Shipping;

public sealed class ShippingClient(HttpClient http) : IShippingClient
{
    private sealed record FeeResponse(decimal Fee, string Currency);

    public async Task<decimal> GetFeeAsync(string province, int weightGrams, CancellationToken ct = default)
    {
        var url = string.Create(CultureInfo.InvariantCulture,
            $"v1/fees?province={Uri.EscapeDataString(province)}&weightGrams={weightGrams}");

        using var response = await http.GetAsync(url, ct);
        response.EnsureSuccessStatusCode();                     // 4xx/5xx → HttpRequestException (có StatusCode)

        var body = await response.Content.ReadFromJsonAsync<FeeResponse>(ct)
            ?? throw new HttpRequestException("Shipping API returned an empty body");

        if (body.Currency != "VND")
            throw new HttpRequestException($"Unexpected currency {body.Currency}");
        return body.Fee;
    }
}
```

Lưu ý: `BaseAddress` phải **kết thúc bằng `/`** và URL tương đối **không** bắt đầu bằng `/`. Nếu không, đoạn path của base address bị cắt mất (`https://x.com/api` + `/v1/fees` → `https://x.com/v1/fees`).

**3. `DelegatingHandler` gắn API key:**

```csharp
// Infrastructure/Shipping/ApiKeyHandler.cs
using Microsoft.Extensions.Options;

namespace BookstoreApi.Infrastructure.Shipping;

public sealed class ApiKeyHandler(IOptions<ShippingOptions> options) : DelegatingHandler
{
    protected override Task<HttpResponseMessage> SendAsync(HttpRequestMessage request, CancellationToken ct)
    {
        request.Headers.Remove("X-Api-Key");
        request.Headers.Add("X-Api-Key", options.Value.ApiKey);
        return base.SendAsync(request, ct);
    }
}
```

**4. Đăng ký:**

```csharp
// Infrastructure/Shipping/ShippingSetup.cs
using Microsoft.Extensions.Options;

namespace BookstoreApi.Infrastructure.Shipping;

public static class ShippingSetup
{
    public static IServiceCollection AddShipping(this IServiceCollection services, IConfiguration config)
    {
        services.AddOptions<ShippingOptions>()
            .Bind(config.GetSection(ShippingOptions.SectionName))
            .ValidateDataAnnotations()
            .ValidateOnStart();

        services.AddTransient<ApiKeyHandler>();                 // handler phải là Transient

        services.AddHttpClient<IShippingClient, ShippingClient>((sp, client) =>
            {
                var opt = sp.GetRequiredService<IOptions<ShippingOptions>>().Value;
                client.BaseAddress = new Uri(opt.BaseUrl.TrimEnd('/') + "/");
            })
            .AddHttpMessageHandler<ApiKeyHandler>()             // ngoài resilience → chạy 1 lần, các retry dùng lại header
            .AddStandardResilienceHandler(o =>
            {
                o.AttemptTimeout.Timeout = TimeSpan.FromSeconds(2);
                o.TotalRequestTimeout.Timeout = TimeSpan.FromSeconds(8);
                o.Retry.MaxRetryAttempts = 2;
                o.Retry.Delay = TimeSpan.FromMilliseconds(300);
                o.CircuitBreaker.MinimumThroughput = 10;
                o.CircuitBreaker.FailureRatio = 0.5;
                o.CircuitBreaker.SamplingDuration = TimeSpan.FromSeconds(30);
                o.CircuitBreaker.BreakDuration = TimeSpan.FromSeconds(15);
            });

        return services;
    }
}
```

```jsonc
// appsettings.json
"Shipping": {
  "BaseUrl": "https://shipping.example.com/",
  "FlatFee": 30000,
  "GramsPerBook": 400
}
```

```bash
dotnet user-secrets set "Shipping:ApiKey" "dev-key-123"
```

**5. Dùng trong `OrderService`:**

```csharp
// Features/Orders/OrderDtos.cs (thay đổi)
public record PlaceOrderRequest(IReadOnlyList<OrderItemRequest> Items, string? Province = null);

public record OrderResponse(int Id, OrderStatus Status, DateTimeOffset CreatedAt, decimal Total,
                            IReadOnlyList<OrderItemResponse> Items, decimal ShippingFee = 0);
```

```csharp
// Features/Orders/OrderService.cs (trích phần thay đổi)
using BookstoreApi.Infrastructure.Shipping;
using Microsoft.Extensions.Options;
using Polly.CircuitBreaker;
using Polly.Timeout;

public class OrderService(
    BookstoreDbContext db, TimeProvider clock, ILogger<OrderService> logger,
    IShippingClient shipping, IOptions<ShippingOptions> shippingOptions)
{
    public async Task<OrderResponse> PlaceOrderAsync(int userId, PlaceOrderRequest request, CancellationToken ct)
    {
        // 1. Gọi dịch vụ ngoài TRƯỚC khi đụng vào DB: không giữ transaction/connection trong lúc chờ mạng
        var totalBooks = request.Items.Sum(i => i.Quantity);
        var shippingFee = await GetShippingFeeAsync(request.Province, totalBooks, ct);

        // 2. Phần cũ của bài 6: kiểm tra tồn kho, tạo Order, SaveChanges (xmin chống bán vượt)
        // ...
        var order = new Order { UserId = userId, CreatedAt = clock.GetUtcNow(), ShippingFee = shippingFee };
        // ...
    }

    private async Task<decimal> GetShippingFeeAsync(string? province, int totalBooks, CancellationToken ct)
    {
        var opt = shippingOptions.Value;
        if (string.IsNullOrWhiteSpace(province))
            return opt.FlatFee;

        try
        {
            return await shipping.GetFeeAsync(province, totalBooks * opt.GramsPerBook, ct);
        }
        catch (Exception ex) when (!ct.IsCancellationRequested &&
            ex is HttpRequestException or TimeoutRejectedException or BrokenCircuitException)
        {
            // Dịch vụ ngoài lỗi: vẫn cho đặt hàng với phí cố định (quyết định nghiệp vụ)
            logger.LogWarning(ex, "Shipping API failed for {Province}, using flat fee {Fee}", province, opt.FlatFee);
            return opt.FlatFee;
        }
    }
}
```

```bash
dotnet ef migrations add AddShippingFee
```

Lưu ý cách dùng exception filter: điều kiện `!ct.IsCancellationRequested` đảm bảo khi **user** hủy request, exception vẫn lan ra ngoài. Chỉ lỗi của **dịch vụ ngoài** mới được fallback.

**6. Thử nghiệm lỗi bằng một Shipping API giả:**

```csharp
// tools/FakeShipping/Program.cs — chạy ở port 5080, cứ 3 request thì 2 request lỗi hoặc chậm
var app = WebApplication.Create(args);
var counter = 0;
app.MapGet("/v1/fees", async (string province, int weightGrams) =>
{
    var n = Interlocked.Increment(ref counter);
    if (n % 3 == 1) return Results.StatusCode(503);
    if (n % 3 == 2) await Task.Delay(5000);                       // vượt attempt timeout 2s
    return Results.Ok(new { fee = 20000 + weightGrams * 5, currency = "VND" });
});
app.Run("http://localhost:5080");
```

Đặt `Shipping:BaseUrl` = `http://localhost:5080/`, gọi `POST /api/orders` có `province`. Trong log sẽ thấy lần 1 bị 503, lần 2 timeout, lần 3 thành công. Tắt hẳn FakeShipping rồi gọi liên tục: sau khoảng 10 request lỗi, circuit mở và các request sau fail ngay (không chờ timeout), đơn hàng dùng `FlatFee`.

**7. Test không cần server thật:**

```csharp
// tests/BookstoreApi.UnitTests/Shipping/ShippingClientTests.cs
public class ShippingClientTests
{
    private sealed class StubHandler(HttpStatusCode status, string json) : HttpMessageHandler
    {
        public HttpRequestMessage? LastRequest { get; private set; }
        protected override Task<HttpResponseMessage> SendAsync(HttpRequestMessage request, CancellationToken ct)
        {
            LastRequest = request;
            return Task.FromResult(new HttpResponseMessage(status)
            {
                Content = new StringContent(json, Encoding.UTF8, "application/json")
            });
        }
    }

    [Fact]
    public async Task GetFeeAsync_returns_fee_and_builds_url()
    {
        var handler = new StubHandler(HttpStatusCode.OK, """{ "fee": 32000, "currency": "VND" }""");
        var client = new ShippingClient(new HttpClient(handler) { BaseAddress = new Uri("https://ship.test/") });

        var fee = await client.GetFeeAsync("79", 1200);

        Assert.Equal(32000m, fee);
        Assert.Equal("https://ship.test/v1/fees?province=79&weightGrams=1200",
                     handler.LastRequest!.RequestUri!.ToString());
    }

    [Fact]
    public async Task GetFeeAsync_throws_on_server_error()
    {
        var handler = new StubHandler(HttpStatusCode.ServiceUnavailable, "{}");
        var client = new ShippingClient(new HttpClient(handler) { BaseAddress = new Uri("https://ship.test/") });

        await Assert.ThrowsAsync<HttpRequestException>(() => client.GetFeeAsync("79", 1200));
    }
}
```

Muốn test cả resilience pipeline (retry thật, timeout thật) thì dùng **WireMock.Net** dựng một HTTP server giả trong test, kết hợp `WebApplicationFactory` ở [bài 13](13-testing.md).

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| `using var client = new HttpClient()` trong mỗi request | Socket exhaustion khi tải cao | `IHttpClientFactory` / typed client |
| `static HttpClient` không cấu hình gì | Không cập nhật DNS | Factory, hoặc `SocketsHttpHandler.PooledConnectionLifetime` |
| Inject typed client vào Singleton | Handler bị giữ mãi (captive) | Inject `IHttpClientFactory` vào Singleton |
| Giữ `HttpClient.Timeout` mặc định 100 s | Một dịch vụ treo kéo chậm cả app | Attempt timeout + total timeout theo SLA |
| Retry `POST` không idempotent | Trừ tiền 2 lần, tạo 2 vận đơn | Chỉ retry GET/PUT/DELETE, hoặc API hỗ trợ idempotency key |
| Retry lỗi 4xx | Lãng phí, có thể bị dịch vụ ngoài khóa | Chỉ retry lỗi transient |
| Retry không backoff/jitter | Dội bom dịch vụ đang quá tải | Exponential + jitter |
| Gọi HTTP **bên trong** transaction DB | Giữ lock/connection trong lúc chờ mạng | Gọi trước, hoặc tách bằng outbox ([bài 11](11-background-messaging.md)) |
| Nuốt `OperationCanceledException` | Tiếp tục làm việc khi user đã bỏ đi | Filter `when (!ct.IsCancellationRequested)` |
| Log nguyên request có API key / token | Lộ secret trong log | Không log header nhạy cảm |
| `BaseAddress` thiếu `/` cuối | URL sai một cách khó hiểu | Luôn kết thúc base bằng `/`, path tương đối không có `/` đầu |

---

## 💼 Câu hỏi phỏng vấn

**1. Vì sao không nên `new HttpClient()` trong mỗi request, và vì sao `static HttpClient` cũng chưa đủ?**
<details><summary>Đáp án</summary>

Mỗi `HttpClient` mới mở connection mới. Khi dispose, socket nằm ở trạng thái TIME_WAIT vài phút, nên tải cao sẽ làm cạn port tạm (socket exhaustion). `static HttpClient` tái sử dụng connection nên hết vấn đề đó, nhưng connection sống mãi nên không resolve lại DNS khi IP của dịch vụ đổi. `IHttpClientFactory` giải quyết cả hai bằng cách pool handler và thay handler theo chu kỳ (mặc định 2 phút). Ngoài factory, có thể dùng `SocketsHttpHandler` với `PooledConnectionLifetime`.
</details>

**2. Typed client là gì? Lifetime của nó là gì và có cạm bẫy nào?**
<details><summary>Đáp án</summary>

Typed client là một class nhận `HttpClient` qua constructor, được đăng ký bằng `AddHttpClient<TInterface, TImpl>()`. Nó gói chi tiết HTTP sau một interface nghiệp vụ. Typed client được đăng ký Transient. Nếu inject vào Singleton, `HttpClient` (và handler) bị giữ suốt đời app, mất cơ chế xoay vòng handler và quay lại vấn đề DNS. Singleton nên dùng `IHttpClientFactory`.
</details>

**3. Nên retry những lỗi nào? Vì sao cần backoff và jitter?**
<details><summary>Đáp án</summary>

Chỉ retry lỗi tạm thời: lỗi mạng, timeout, 408, 429, 5xx. Không retry 4xx khác vì gọi lại vẫn sai. Với request không idempotent, chỉ retry khi API có idempotency key. Backoff tăng dần thời gian chờ để dịch vụ đang quá tải có thời gian hồi phục. Jitter thêm ngẫu nhiên để nhiều client không retry đồng loạt cùng một thời điểm (thundering herd).
</details>

**4. Circuit breaker hoạt động thế nào? Khác gì retry?**
<details><summary>Đáp án</summary>

Circuit breaker có ba trạng thái. Closed: cho request đi qua và đếm lỗi. Open: khi tỉ lệ lỗi vượt ngưỡng trong cửa sổ lấy mẫu, mọi request bị từ chối ngay (`BrokenCircuitException`) trong `BreakDuration`. Half-open: cho một request thử; thành công thì đóng lại, thất bại thì mở tiếp. Retry giúp vượt qua lỗi **ngắn**. Circuit breaker xử lý lỗi **kéo dài**: ngừng gọi một dịch vụ đã chết để fail nhanh, bảo vệ tài nguyên của mình và cho dịch vụ kia hồi phục.
</details>

**5. Attempt timeout và total timeout khác nhau thế nào? Đặt chúng ở đâu trong pipeline?**
<details><summary>Đáp án</summary>

Attempt timeout giới hạn **một lần** gọi và nằm **trong** retry, để lần thử bị treo bị cắt rồi retry. Total timeout giới hạn **toàn bộ** thao tác kể cả mọi lần retry và thời gian chờ, nằm **ngoài cùng**, để đảm bảo user không phải chờ quá SLA. Thứ tự của standard handler: rate limiter → total timeout → retry → circuit breaker → attempt timeout.
</details>

**6. Khi Shipping API chết, BookstoreApi nên làm gì? Ai quyết định?**
<details><summary>Đáp án</summary>

Có nhiều lựa chọn: fallback giá trị mặc định (phí cố định), dùng giá trị cache gần nhất, cho đặt hàng nhưng đánh dấu "phí sẽ cập nhật sau", hoặc từ chối đặt hàng với 503. Đây là quyết định **nghiệp vụ** (chấp nhận lệch phí hay mất đơn), kỹ thuật chỉ thực thi nó. Dù chọn gì cũng phải ghi log/metric để biết fallback đang xảy ra bao nhiêu.
</details>

**7. Vì sao gọi Shipping API **trước** khi mở transaction đặt hàng?**
<details><summary>Đáp án</summary>

Gọi mạng có thể mất vài giây (kể cả retry). Nếu gọi bên trong transaction, connection DB và lock trên các dòng `books` bị giữ suốt thời gian đó, làm giảm throughput và tăng nguy cơ deadlock/xung đột. Ngoài ra, nếu transaction rollback sau khi đã gọi một API có side effect (tạo vận đơn), hai hệ thống sẽ lệch nhau. Với side effect, dùng outbox ([bài 11](11-background-messaging.md)).
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Viết một console app gọi `new HttpClient()` trong vòng lặp 5000 lần tới một server local, quan sát `netstat -an | find "TIME_WAIT"` (Windows) hoặc `ss -tan state time-wait` (Linux). Sửa bằng `IHttpClientFactory` và so sánh.
2. Thêm `DelegatingHandler` `CorrelationIdHandler` truyền header `X-Correlation-Id` từ request hiện tại (`IHttpContextAccessor`) sang Shipping API.

**Trung bình**
3. Thay `AddStandardResilienceHandler` bằng pipeline tự cấu hình ở mục 6, chỉ retry 503/504/timeout. Dùng FakeShipping để chứng minh 400 không bị retry.
4. Log mỗi lần retry (số lần, lý do, thời gian chờ) bằng `OnRetry` trong `HttpRetryStrategyOptions`, và log khi circuit chuyển trạng thái (`OnOpened`, `OnClosed`).
5. Cache phí ship theo `(province, weightGrams)` 10 phút bằng `HybridCache` ([bài 9](09-caching-rate-limit.md)). Khi circuit mở, ưu tiên dùng giá trị cache trước rồi mới tới `FlatFee`.

**Nâng cao**
6. Viết integration test với **WireMock.Net**: server giả trả 503 hai lần rồi 200; khẳng định đơn hàng có phí thật và WireMock nhận đúng 3 request. Thêm test circuit breaker mở sau N lỗi.
7. Thêm `ICarrierClient.CreateShipmentAsync` (POST, có side effect) và thiết kế để **không bao giờ** tạo hai vận đơn cho một đơn hàng: idempotency key, không retry khi không chắc, hoặc đưa vào outbox. Viết 10–15 dòng giải thích lựa chọn.

---

## 🔗 Tài liệu tham khảo

- [Make HTTP requests using IHttpClientFactory](https://learn.microsoft.com/aspnet/core/fundamentals/http-requests)
- [HttpClient guidelines for .NET](https://learn.microsoft.com/dotnet/fundamentals/networking/http/httpclient-guidelines)
- [Build resilient HTTP apps: key development patterns](https://learn.microsoft.com/dotnet/core/resilience/http-resilience)
- [Introduction to resilient app development](https://learn.microsoft.com/dotnet/core/resilience/)
- [Polly documentation](https://www.pollydocs.org/) · [WireMock.Net](https://github.com/WireMock-Net/WireMock.Net)
- Đối chiếu Spring: [REST API](../02-spring-boot/03-rest-api.md) · [Async & Messaging](../02-spring-boot/10-async-messaging.md)
