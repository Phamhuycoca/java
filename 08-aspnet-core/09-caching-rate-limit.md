# Bài 9: Caching & Rate Limiting

> Giai đoạn C#-2: ASP.NET Core Backend · [← Bài trước](08-auth.md) · [Roadmap](ROADMAP.md) · [Bài sau →](10-httpclient-resilience.md)

> **Project xuyên suốt – BookstoreApi:** trang chi tiết sách được gọi hàng nghìn lần mỗi phút, nhưng dữ liệu một cuốn sách hiếm khi đổi. Mỗi lần gọi lại là một query JOIN xuống PostgreSQL. Cùng lúc đó, `/api/auth/login` đang bị dò mật khẩu. Bài này thêm **cache** để giảm tải DB và **rate limiting** để chặn lạm dụng.

## 🎯 Mục tiêu

- Hiểu **cache-aside**, TTL, invalidation và cái giá của dữ liệu cũ (stale).
- Dùng `IMemoryCache`, `IDistributedCache` (Redis) và **`HybridCache`** (.NET 9+), biết khi nào chọn cái nào.
- Áp dụng cache cho `GET /api/books/{id}` bằng **decorator** `CachedBookService`, xóa cache khi sửa/xóa sách.
- Dùng **output caching** cho danh sách sách, xóa theo tag.
- Cấu hình **rate limiter middleware**: fixed window cho login theo IP, token bucket theo user, trả **429 + `Retry-After`** dạng ProblemDetails.

## 🧰 Chuẩn bị

**Trạng thái BookstoreApi trước bài này** (sau [bài 8](08-auth.md)): CRUD `/api/books` (GET mở, POST/PUT/DELETE cần policy `AdminOnly`), `GET /api/books` phân trang keyset (`GetPageAsync`, [bài 7](07-data-access-advanced.md)), EF Core + PostgreSQL, `OrderService`, báo cáo Dapper, JWT (`MapInboundClaims = false`, claim `sub`/`role`), `User.GetUserId()`, CORS policy `Frontend`, `GlobalExceptionHandler` + ProblemDetails.

Kiến thức cần: DI lifetime ([bài 2](02-dependency-injection.md)), async ([C# bài 12](../07-csharp-core/12-async-await.md)), `ConcurrentDictionary` ([C# bài 13](../07-csharp-core/13-concurrency.md)).

Chạy Redis local:

```bash
docker run -d --name redis -p 6379:6379 redis:7-alpine
dotnet add package Microsoft.Extensions.Caching.Hybrid
dotnet add package Microsoft.Extensions.Caching.StackExchangeRedis
```

> ☕ **So với Spring:** Spring dùng `@Cacheable`/`@CacheEvict` qua AOP proxy ([Spring bài 8](../02-spring-boot/08-caching.md)). ASP.NET Core không có annotation cache cho service; bạn gọi API cache tường minh (hoặc bọc bằng decorator). Rate limiting có sẵn trong framework (`Microsoft.AspNetCore.RateLimiting`) thay vì thư viện ngoài như Bucket4j ([Spring bài 9](../02-spring-boot/09-rate-limiter.md)).

---

## 📚 Lý thuyết

### 1. Cache-aside

```
 GET /api/books/42
        │
        ▼
 ┌──────────────┐   hit    ┌─────────────┐
 │  đọc cache   │ ───────► │ trả về ngay │   (~0.1 ms)
 └──────┬───────┘          └─────────────┘
        │ miss
        ▼
 ┌──────────────┐          ┌──────────────────┐
 │  query DB    │ ───────► │ ghi vào cache +  │   (~5–20 ms)
 └──────────────┘          │ TTL, rồi trả về  │
                           └──────────────────┘

 PUT /api/books/42  ──► cập nhật DB ──► XÓA key "book:42"
```

Ứng dụng tự đọc cache, khi miss thì đọc DB và ghi lại vào cache. Khi dữ liệu đổi, **xóa** key (đừng cố "cập nhật" cache, dễ race).

Ba câu hỏi phải trả lời trước khi cache bất cứ thứ gì:

| Câu hỏi | Ví dụ BookstoreApi |
|---|---|
| Dữ liệu cũ bao lâu thì chấp nhận được? | Giá sách cũ 1 phút: tạm được. Tồn kho khi đặt hàng: **không** (luôn đọc DB) |
| Ai làm cache mất hiệu lực? | `UpdateAsync`, `DeleteAsync`; cả bulk `ExecuteUpdate` ở bài 7 (dễ quên!) |
| Key gồm những gì? | `book:{id}`; nếu kết quả phụ thuộc user/ngôn ngữ thì key phải chứa chúng |

### 2. Ba loại cache trong .NET

| | `IMemoryCache` | `IDistributedCache` | `HybridCache` (.NET 9+) |
|---|---|---|---|
| Lưu ở đâu | RAM của process | Redis, SQL Server, … | L1 RAM + L2 distributed (tùy chọn) |
| Chia sẻ giữa nhiều instance | ❌ | ✅ | ✅ (qua L2) |
| Kiểu dữ liệu | object bất kỳ | `byte[]` (tự serialize) | object, tự serialize |
| Chống **cache stampede** | ❌ | ❌ | ✅ |
| Xóa theo tag | ❌ | ❌ | ✅ `RemoveByTagAsync` |
| Khi nào dùng | 1 instance, dữ liệu nhỏ | Nhiều instance, cần dùng chung | **Mặc định cho code mới** |

**Cache stampede:** key hot vừa hết hạn, 500 request cùng miss, cả 500 cùng query DB. `HybridCache` đảm bảo chỉ **một** factory chạy cho mỗi key; các request còn lại chờ kết quả đó.

### 3. `IMemoryCache`

```csharp
builder.Services.AddMemoryCache(o => o.SizeLimit = 10_000);   // có SizeLimit thì mỗi entry PHẢI khai Size

public sealed class AuthorLookup(IMemoryCache cache, BookstoreDbContext db)
{
    public async Task<string?> GetNameAsync(int id, CancellationToken ct) =>
        await cache.GetOrCreateAsync($"author:{id}", async entry =>
        {
            entry.AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(10);
            entry.SlidingExpiration = TimeSpan.FromMinutes(2);
            entry.Size = 1;
            return await db.Authors.Where(a => a.Id == id).Select(a => a.Name).FirstOrDefaultAsync(ct);
        });
}
```

- `AbsoluteExpiration`: hết hạn sau X bất kể dùng hay không. `SlidingExpiration`: gia hạn mỗi lần đọc. Dùng sliding **một mình** thì key hot không bao giờ hết hạn, nên luôn kèm absolute.
- Không có `SizeLimit`, cache phình vô hạn: một nguồn memory leak kinh điển.
- `GetOrCreateAsync` của `IMemoryCache` **không** chống stampede.

### 4. `IDistributedCache` + Redis

```csharp
builder.Services.AddStackExchangeRedisCache(o =>
{
    o.Configuration = builder.Configuration.GetConnectionString("Redis");   // "localhost:6379"
    o.InstanceName = "bookstore:";                                          // prefix key
});
```

API chỉ làm việc với `byte[]`/`string`, nên bạn tự serialize bằng `System.Text.Json`. Gọi trực tiếp khá dài dòng; trong code mới, hãy để `HybridCache` dùng nó làm L2.

### 5. `HybridCache`

```csharp
builder.Services.AddHybridCache(o =>
{
    o.MaximumPayloadBytes = 1024 * 1024;                // từ chối entry > 1 MB
    o.DefaultEntryOptions = new HybridCacheEntryOptions
    {
        Expiration = TimeSpan.FromMinutes(5),           // TTL ở L2 (Redis)
        LocalCacheExpiration = TimeSpan.FromMinutes(1)  // TTL ở L1 (RAM) – ngắn hơn để các instance sớm đồng bộ
    };
});
```

Nếu DI có đăng ký `IDistributedCache` (Redis ở mục 4), `HybridCache` tự dùng nó làm L2. Nếu không, nó chỉ chạy L1.

```csharp
var book = await cache.GetOrCreateAsync(
    $"book:{id}",
    async token => await LoadFromDb(id, token),   // factory: chỉ 1 lần/key dù nhiều request đồng thời
    tags: ["books"],
    cancellationToken: ct);

await cache.RemoveAsync($"book:{id}", ct);        // xóa 1 key
await cache.RemoveByTagAsync("books", ct);        // xóa cả nhóm
```

```
 Instance A                         Instance B
 ┌───────────┐                      ┌───────────┐
 │ L1 (RAM)  │                      │ L1 (RAM)  │
 └─────┬─────┘                      └─────┬─────┘
       └──────────► L2 Redis ◄────────────┘
```

⚠️ `RemoveAsync` trên instance A xóa L1 của A và L2, nhưng **L1 của B vẫn còn** đến khi `LocalCacheExpiration` hết. Vì vậy L1 nên có TTL ngắn. Đây là lý do "stale tối đa 1 phút" ở bảng mục 1.

Một số lưu ý khác:
- Factory **ném exception** (ví dụ `NotFoundException`) thì không có gì được cache. Request sau sẽ query lại. Nếu bị dò id không tồn tại nhiều, cân nhắc cache cả kết quả "không có" (`BookResponse?`) với TTL ngắn.
- Object lấy từ L1 có thể được **dùng chung** giữa các request. Hãy cache kiểu bất biến (`record` như `BookResponse`), đừng cache entity EF đang được tracking.

### 6. Output caching

Output caching lưu **nguyên HTTP response** ở server, nên endpoint không chạy lại khi cache hit.

```csharp
builder.Services.AddOutputCache(o =>
{
    o.AddPolicy("BooksList", p => p
        .Expire(TimeSpan.FromSeconds(30))
        .SetVaryByQuery("cursor", "pageSize")
        .Tag("books"));
});

app.UseOutputCache();
group.MapGet("/", ...).CacheOutput("BooksList");

// khi dữ liệu đổi:
await outputCacheStore.EvictByTagAsync("books", ct);
```

| | Output caching | Response caching (`[ResponseCache]`) |
|---|---|---|
| Lưu ở đâu | Server | Client/proxy, qua header `Cache-Control` |
| Server chủ động xóa | ✅ theo tag | ❌ |
| Phụ thuộc header của client | Không | Có (client gửi `no-cache` là bỏ qua) |

Mặc định output cache **chỉ cache GET/HEAD trả 200, không cache request có header `Authorization`** hoặc response có `Set-Cookie`. Đây là cơ chế an toàn để không trả dữ liệu của user này cho user khác. Đừng tắt nó nếu chưa hiểu rõ.

### 7. Rate limiting

```
 Fixed window (5 req / 1 phút)        Token bucket (20 token, +10 mỗi 10 s)
 |■■■■■ ✗✗|■■■■■ ✗|                    bucket ▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓  (20)
 0       60      120 s                 mỗi request lấy 1 token; hết token → 429
 đơn giản, nhưng có thể "dồn"          cho phép burst ngắn, giới hạn tốc độ trung bình
 2×limit ở ranh giới cửa sổ
```

| Thuật toán | Dùng cho |
|---|---|
| Fixed window | Login, OTP: đơn giản, dễ giải thích |
| Sliding window | Như fixed window nhưng mượt hơn ở ranh giới |
| Token bucket | API thường: cho burst ngắn, giới hạn trung bình |
| Concurrency | Giới hạn số request **đang chạy** (ví dụ export báo cáo nặng) |

**Partition** quyết định "ai bị đếm chung": theo IP, user id, API key, tenant… Partition key phải là thứ client **không tự giả mạo** được. Header `X-User-Id` thì có thể giả; claim `sub` trong JWT đã ký thì không.

**Sau reverse proxy / ingress:** `RemoteIpAddress` là IP của proxy, nên mọi user chung một partition. Phải bật `UseForwardedHeaders` và cấu hình `KnownProxies`/`KnownNetworks` (xem [bài 16](16-deploy-cloud.md)). Đừng tin header `X-Forwarded-For` từ bất kỳ đâu.

Rate limiter **trong process** chỉ đếm cho từng instance. Chạy 3 replica thì giới hạn thực tế gấp 3. Nếu cần giới hạn toàn cục, đặt ở API gateway / ingress hoặc dùng limiter dựa trên Redis.

---

## 🛠️ Áp dụng vào BookstoreApi

| File | Thay đổi |
|------|----------|
| `BookstoreApi.csproj` | + `Microsoft.Extensions.Caching.Hybrid`, `Microsoft.Extensions.Caching.StackExchangeRedis` |
| `appsettings.Development.json` | + `ConnectionStrings:Redis` |
| `Features/Books/CachedBookService.cs` | **Mới**: decorator cache `GetByIdAsync`, xóa key + output cache khi ghi |
| `Features/Books/BookEndpoints.cs` | `GET /` → `.CacheOutput("BooksList")`; group GET → `.RequireRateLimiting("per-user")` |
| `Features/Auth/AuthEndpoints.cs` | `/login`, `/register` → `.RequireRateLimiting("login")` |
| `Common/RateLimiting/RateLimitingSetup.cs` | **Mới**: policy `login`, `per-user`, ProblemDetails 429 |
| `Program.cs` | Đăng ký cache, decorator, output cache, rate limiter; thêm middleware |

**1. Decorator cache:**

```csharp
// Features/Books/CachedBookService.cs
using Microsoft.AspNetCore.OutputCaching;
using Microsoft.Extensions.Caching.Hybrid;

namespace BookstoreApi.Features.Books;

/// Bọc BookService: cache GetByIdAsync, mọi thao tác ghi đều xóa cache liên quan.
public sealed class CachedBookService(
    BookService inner, HybridCache cache, IOutputCacheStore outputCache) : IBookService
{
    private static string Key(int id) => $"book:{id}";

    public Task<BookResponse> GetByIdAsync(int id, CancellationToken ct = default) =>
        cache.GetOrCreateAsync(
            Key(id),
            (inner, id),                                              // state → tránh closure allocation
            static async (s, token) => await s.inner.GetByIdAsync(s.id, token),
            tags: ["books"],
            cancellationToken: ct).AsTask();

    public Task<BookPage> GetPageAsync(string? cursor, int pageSize, CancellationToken ct = default) =>
        inner.GetPageAsync(cursor, pageSize, ct);                     // danh sách dùng output cache

    public async Task<BookResponse> CreateAsync(CreateBookRequest request, CancellationToken ct = default)
    {
        var created = await inner.CreateAsync(request, ct);
        await outputCache.EvictByTagAsync("books", ct);               // danh sách đã đổi
        return created;
    }

    public async Task<BookResponse> UpdateAsync(int id, UpdateBookRequest request, CancellationToken ct = default)
    {
        var updated = await inner.UpdateAsync(id, request, ct);
        await InvalidateAsync(id, ct);                                // xóa SAU khi DB commit thành công
        return updated;
    }

    public async Task DeleteAsync(int id, CancellationToken ct = default)
    {
        await inner.DeleteAsync(id, ct);
        await InvalidateAsync(id, ct);
    }

    private async Task InvalidateAsync(int id, CancellationToken ct)
    {
        await cache.RemoveAsync(Key(id), ct);
        await outputCache.EvictByTagAsync("books", ct);
    }
}
```

Tại sao dùng decorator? `BookService` giữ nguyên, chỉ lo dữ liệu. Cache là một mối quan tâm riêng, bật/tắt được trong `Program.cs`. Đây chính là pattern Decorator, áp dụng bằng DI ([bài 2](02-dependency-injection.md)).

> ⚠️ `ExecuteUpdate`/`ExecuteDelete` ở bài 7 **bỏ qua** decorator này. Sau các thao tác bulk lên bảng `books`, gọi `cache.RemoveByTagAsync("books")`.

**2. Rate limiting:**

```csharp
// Common/RateLimiting/RateLimitingSetup.cs
using System.Globalization;
using System.Security.Claims;
using System.Threading.RateLimiting;
using Microsoft.AspNetCore.RateLimiting;

namespace BookstoreApi.Common.RateLimiting;

public static class RateLimitingSetup
{
    public const string Login = "login";
    public const string PerUser = "per-user";

    public static IServiceCollection AddBookstoreRateLimiting(this IServiceCollection services)
    {
        services.AddRateLimiter(o =>
        {
            o.RejectionStatusCode = StatusCodes.Status429TooManyRequests;

            // 5 lần / phút / IP cho login & register
            o.AddPolicy(Login, http => RateLimitPartition.GetFixedWindowLimiter(
                partitionKey: http.Connection.RemoteIpAddress?.ToString() ?? "unknown",
                factory: _ => new FixedWindowRateLimiterOptions
                {
                    PermitLimit = 5,
                    Window = TimeSpan.FromMinutes(1),
                    QueueLimit = 0
                }));

            // User đăng nhập: token bucket theo "sub". Anonymous: giới hạn chặt hơn theo IP.
            o.AddPolicy(PerUser, http =>
            {
                var userId = http.User.FindFirstValue("sub");
                return userId is not null
                    ? RateLimitPartition.GetTokenBucketLimiter($"user:{userId}", _ => new TokenBucketRateLimiterOptions
                    {
                        TokenLimit = 20,
                        TokensPerPeriod = 10,
                        ReplenishmentPeriod = TimeSpan.FromSeconds(10),
                        QueueLimit = 0,
                        AutoReplenishment = true
                    })
                    : RateLimitPartition.GetFixedWindowLimiter(
                        $"ip:{http.Connection.RemoteIpAddress}", _ => new FixedWindowRateLimiterOptions
                        {
                            PermitLimit = 30,
                            Window = TimeSpan.FromMinutes(1),
                            QueueLimit = 0
                        });
            });

            // 429 dạng ProblemDetails + Retry-After
            o.OnRejected = async (context, ct) =>
            {
                var http = context.HttpContext;
                if (context.Lease.TryGetMetadata(MetadataName.RetryAfter, out var retryAfter))
                {
                    http.Response.Headers.RetryAfter =
                        ((int)Math.Ceiling(retryAfter.TotalSeconds)).ToString(CultureInfo.InvariantCulture);
                }

                var problems = http.RequestServices.GetRequiredService<IProblemDetailsService>();
                await problems.WriteAsync(new ProblemDetailsContext
                {
                    HttpContext = http,
                    ProblemDetails =
                    {
                        Status = StatusCodes.Status429TooManyRequests,
                        Title = "Too many requests",
                        Detail = "Bạn gửi quá nhiều yêu cầu, vui lòng thử lại sau."
                    }
                });
            };
        });
        return services;
    }
}
```

**3. Endpoints:**

```csharp
// Features/Books/BookEndpoints.cs (trích phần thay đổi)
var group = app.MapGroup("/api/books").WithTags("Books").RequireRateLimiting(RateLimitingSetup.PerUser);

group.MapGet("/", async (string? cursor, int? pageSize, IBookService service, CancellationToken ct) =>
        TypedResults.Ok(await service.GetPageAsync(cursor, pageSize ?? 20, ct)))
    .AllowAnonymous()
    .CacheOutput("BooksList");

// Features/Auth/AuthEndpoints.cs (trích)
group.MapPost("/login", LoginAsync).RequireRateLimiting(RateLimitingSetup.Login);
group.MapPost("/register", RegisterAsync).RequireRateLimiting(RateLimitingSetup.Login);
```

Endpoint gắn policy riêng (`login`) dùng policy đó thay cho policy của group.

**4. `Program.cs`:**

```csharp
// --- services ---
builder.Services.AddStackExchangeRedisCache(o =>
{
    o.Configuration = builder.Configuration.GetConnectionString("Redis");
    o.InstanceName = "bookstore:";
});
builder.Services.AddHybridCache(o => o.DefaultEntryOptions = new HybridCacheEntryOptions
{
    Expiration = TimeSpan.FromMinutes(5),
    LocalCacheExpiration = TimeSpan.FromMinutes(1)
});

builder.Services.AddScoped<BookService>();                                  // implementation thật
builder.Services.AddScoped<IBookService, CachedBookService>();              // ai xin IBookService → nhận decorator

builder.Services.AddOutputCache(o => o.AddPolicy("BooksList", p => p
    .Expire(TimeSpan.FromSeconds(30))
    .SetVaryByQuery("cursor", "pageSize")
    .Tag("books")));

builder.Services.AddBookstoreRateLimiting();

// --- pipeline ---
app.UseExceptionHandler();
app.UseCors("Frontend");
app.UseAuthentication();
app.UseAuthorization();
app.UseRateLimiter();      // sau Authentication để đọc được claim "sub"
app.UseOutputCache();      // sau CORS & auth
```

**Kiểm tra nhanh:**

```bash
# gọi login sai 6 lần → lần 6 trả 429
for i in $(seq 1 6); do
  curl -s -o /dev/null -w "%{http_code}\n" -X POST localhost:5000/api/auth/login \
    -H "Content-Type: application/json" -d '{"email":"a@b.c","password":"wrong"}'
done
# 401 401 401 401 401 429   (xem header Retry-After bằng curl -i)

# xem cache: lần 1 có SQL trong log, lần 2 không còn
curl localhost:5000/api/books/1 ; curl localhost:5000/api/books/1
redis-cli KEYS 'bookstore:*'
```

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Cache entity EF đang tracking | Object dùng chung giữa request, sửa nhầm, lỗi đa luồng | Cache DTO/record bất biến |
| Quên invalidate ở một đường ghi (bulk update, admin tool, job) | Dữ liệu cũ đến hết TTL | Liệt kê mọi đường ghi; luôn có TTL làm lưới an toàn |
| Xóa cache **trước** khi commit DB | Request khác đọc dữ liệu cũ và nạp lại vào cache | Xóa sau khi `SaveChanges` thành công |
| Key thiếu chiều (user, ngôn ngữ, quyền) | Lộ dữ liệu của user khác | Key chứa mọi thứ làm kết quả khác đi; không output-cache dữ liệu theo user |
| `IMemoryCache` không `SizeLimit` | Memory leak | Đặt `SizeLimit` + `Size` cho entry, hoặc dùng `HybridCache` |
| Chạy nhiều instance nhưng chỉ dùng memory cache | Mỗi instance thấy dữ liệu khác nhau | L2 Redis (HybridCache) + L1 TTL ngắn |
| Rate limit theo IP sau proxy mà chưa cấu hình forwarded headers | Mọi user chung 1 IP → cả hệ thống bị 429 | `UseForwardedHeaders` + `KnownProxies` |
| Partition theo header client tự gửi | Kẻ tấn công đổi header để né | Partition theo claim đã xác thực hoặc IP thật |
| `UseRateLimiter` đặt trước `UseAuthentication` | `User` rỗng → mọi request rơi vào nhánh anonymous | Đặt sau authentication |
| Cache mọi thứ "cho nhanh" | Bug stale khó tái hiện | Đo trước; chỉ cache điểm nóng thực sự |

---

## 💼 Câu hỏi phỏng vấn

**1. Cache-aside là gì? Khi dữ liệu thay đổi, nên cập nhật hay xóa cache?**
<details><summary>Đáp án</summary>

Ứng dụng tự đọc cache. Khi miss thì đọc DB rồi ghi vào cache; khi ghi DB thì làm mất hiệu lực cache. Nên **xóa** key thay vì cập nhật: hai request ghi đồng thời có thể cập nhật cache theo thứ tự ngược với DB, để lại giá trị sai vĩnh viễn (đến hết TTL). Xóa thì lần đọc sau luôn nạp lại từ nguồn đúng.
</details>

**2. `IMemoryCache`, `IDistributedCache` và `HybridCache` khác nhau thế nào?**
<details><summary>Đáp án</summary>

`IMemoryCache` lưu object trong RAM của một process, nhanh nhất nhưng không chia sẻ được giữa các instance. `IDistributedCache` là kho ngoài (Redis…), chia sẻ được, nhưng chỉ làm việc với `byte[]` và mỗi lần đọc tốn một lần gọi mạng. `HybridCache` (.NET 9+) kết hợp L1 trong RAM và L2 distributed, tự serialize, chống stampede và hỗ trợ xóa theo tag. Đây là lựa chọn mặc định cho code mới.
</details>

**3. Cache stampede là gì và xử lý thế nào?**
<details><summary>Đáp án</summary>

Một key hot hết hạn, nhiều request đồng thời cùng miss và cùng đánh vào DB. Cách xử lý: chỉ cho một request chạy factory, các request khác chờ (HybridCache làm sẵn việc này; tự làm thì dùng `Lazy<Task>` trong `ConcurrentDictionary` hoặc lock theo key). Có thể thêm jitter vào TTL để các key không hết hạn cùng lúc, hoặc làm mới sớm trước khi hết hạn.
</details>

**4. Output caching khác response caching ra sao? Vì sao mặc định nó không cache request có `Authorization`?**
<details><summary>Đáp án</summary>

Output caching lưu response ở server và server chủ động xóa được (theo tag). Response caching chỉ đặt header `Cache-Control` để client/proxy tự cache, nên server không thu hồi được. Request có `Authorization` thường trả dữ liệu riêng của từng user; cache chung sẽ khiến user B nhận response của user A. Vì vậy policy mặc định bỏ qua chúng.
</details>

**5. Fixed window và token bucket khác nhau thế nào? Chọn cái nào cho login, cái nào cho API thường?**
<details><summary>Đáp án</summary>

Fixed window đếm số request trong cửa sổ cố định. Nó đơn giản, nhưng ở ranh giới hai cửa sổ có thể lọt gần gấp đôi giới hạn. Token bucket nạp token theo tốc độ cố định, mỗi request tiêu một token: cho phép burst ngắn (đến dung lượng bucket) nhưng giới hạn tốc độ trung bình. Login dùng fixed window (chặt, dễ hiểu); API thường dùng token bucket để trải nghiệm mượt hơn với client hợp lệ.
</details>

**6. Chạy 3 replica, mỗi replica giới hạn 100 req/phút. Giới hạn thực tế là bao nhiêu? Muốn giới hạn toàn cục thì làm gì?**
<details><summary>Đáp án</summary>

Tối đa khoảng 300 req/phút, vì mỗi instance đếm riêng (tùy load balancer phân phối). Muốn giới hạn toàn cục thì đặt rate limit ở tầng chung: API gateway / ingress (NGINX, Azure API Management…) hoặc dùng bộ đếm chung trên Redis. Rate limiter trong process vẫn hữu ích như lớp bảo vệ cục bộ.
</details>

**7. Sau khi `UpdateAsync` xóa cache trên instance A, instance B vẫn trả giá cũ. Vì sao, và chấp nhận được không?**
<details><summary>Đáp án</summary>

`RemoveAsync` xóa L2 (Redis) và L1 của A, nhưng L1 trong RAM của B vẫn giữ bản cũ đến khi `LocalCacheExpiration` hết. Có chấp nhận được hay không là quyết định nghiệp vụ. Muốn chặt hơn thì giảm L1 TTL, tắt L1 cho key đó, hoặc dùng cơ chế báo invalidation giữa các instance (Redis pub/sub). Dữ liệu cần chính xác tuyệt đối (tồn kho khi đặt hàng) thì không đọc từ cache.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Thêm `IMemoryCache` cho danh sách tác giả (`GET /api/authors`), TTL 10 phút, `SizeLimit` 1000. Kiểm tra bằng log SQL rằng lần gọi thứ hai không query DB.
2. Gắn policy `login` cho `/api/auth/register`, rồi viết script gọi 6 lần để thấy 429 và header `Retry-After`.

**Trung bình**
3. Viết integration test (sau [bài 13](13-testing.md) sẽ dễ hơn) chứng minh: sau `PUT /api/books/1`, `GET /api/books/1` trả giá mới ngay trên cùng instance.
4. Cache cả kết quả "không tìm thấy" trong `CachedBookService` với TTL 30 giây (gợi ý: factory trả `BookResponse?`, endpoint chuyển `null` thành 404). Giải thích vì sao TTL phải ngắn.
5. Thêm policy concurrency limiter cho `GET /api/reports/best-sellers`: tối đa 2 request chạy đồng thời, hàng đợi 5.

**Nâng cao**
6. Chạy 2 instance BookstoreApi (port 5000 và 5001) dùng chung Redis. Đo xem sau khi sửa sách trên 5000, bao lâu 5001 mới thấy giá mới. Thử giảm `LocalCacheExpiration` và ghi nhận đánh đổi.
7. Viết benchmark bằng `bombardier` hoặc `k6` cho `GET /api/books/{id}` khi bật và tắt cache (p50, p99, số query DB). Viết 5–10 dòng nhận xét.

---

## 🔗 Tài liệu tham khảo

- [Overview of caching in ASP.NET Core](https://learn.microsoft.com/aspnet/core/performance/caching/overview)
- [HybridCache library in ASP.NET Core](https://learn.microsoft.com/aspnet/core/performance/caching/hybrid)
- [Cache in-memory](https://learn.microsoft.com/aspnet/core/performance/caching/memory) · [Distributed caching](https://learn.microsoft.com/aspnet/core/performance/caching/distributed)
- [Output caching middleware](https://learn.microsoft.com/aspnet/core/performance/caching/output)
- [Rate limiting middleware in ASP.NET Core](https://learn.microsoft.com/aspnet/core/performance/rate-limit)
- Đối chiếu Spring: [Caching](../02-spring-boot/08-caching.md) · [Rate Limiter](../02-spring-boot/09-rate-limiter.md)
