# Bài 8: Authentication & Authorization ⭐

> Giai đoạn C#-2: ASP.NET Core Backend · [← Bài trước](07-data-access-advanced.md) · [Roadmap](ROADMAP.md) · [Bài sau →](09-caching-rate-limit.md)

## 🎯 Mục tiêu

- Hiểu pipeline bảo mật của ASP.NET Core: **authentication scheme/handler**, `ClaimsPrincipal`, **challenge (401)** vs **forbid (403)**.
- Tự phát hành và xác thực **JWT bearer token**: cấu hình `TokenValidationParameters`, tránh bẫy **claim mapping**.
- Băm mật khẩu đúng cách bằng **`PasswordHasher<TUser>`**.
- Biết **ASP.NET Core Identity** làm gì và khi nào nên dùng nó, khi nào dùng Identity Provider bên ngoài.
- Phân quyền bằng **role**, **policy**, **claim** và **resource-based authorization**; bật **fallback policy** (secure by default).
- Cấu hình **CORS** cho frontend và hiểu vì sao API dùng bearer token không cần CSRF token.

## 🧰 Chuẩn bị

**Trạng thái BookstoreApi trước bài này** (sau bài 7): EF Core + PostgreSQL, bảng `users` (`Email`, `PasswordHash`, `Role`) đã có nhưng chưa dùng; `/api/books` có keyset pagination; **ai cũng** tạo/sửa/xóa sách được; `/api/orders` lấy user id từ header `X-User-Id` (giả mạo được); `/api/reports` ai cũng xem được.

Sau bài này: `/api/auth/register`, `/api/auth/login` trả JWT; chỉ **Admin** sửa sách và xem báo cáo; đơn hàng gắn với user trong token.

```bash
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer
```

`PasswordHasher<TUser>` nằm sẵn trong shared framework ASP.NET Core (`Microsoft.AspNetCore.Identity`), không cần thêm package.

```json
// appsettings.json — KHÔNG đặt SigningKey ở đây
{
  "Jwt": {
    "Issuer": "bookstore-api",
    "Audience": "bookstore-client",
    "AccessTokenMinutes": 15
  },
  "Cors": {
    "Origins": [ "http://localhost:5173" ]
  }
}
```

```bash
# Khóa ký ≥ 32 byte, chỉ nằm trong user-secrets (dev) / secret store (prod)
dotnet user-secrets set "Jwt:SigningKey" "$(openssl rand -base64 48)"
```

## 📚 Lý thuyết

### 1. Pipeline bảo mật

```
Request ─► UseCors ─► UseAuthentication ─────────────► UseAuthorization ─────────► Endpoint
                         │                                │
                         │ scheme mặc định (JwtBearer)    │ đọc metadata của endpoint:
                         │ đọc header Authorization       │ RequireAuthorization("AdminOnly"),
                         │ validate token                 │ [Authorize], AllowAnonymous
                         ▼                                ▼
                  HttpContext.User = ClaimsPrincipal    policy đạt? ── không, chưa đăng nhập ─► Challenge → 401
                  (anonymous nếu không có/sai token)         │        └─ không, đã đăng nhập ──► Forbid    → 403
                                                             ▼ đạt
                                                          chạy handler
```

| Khái niệm | Ý nghĩa |
|-----------|---------|
| **Authentication scheme** | Một cách xác thực có tên (`"Bearer"`, `"Cookies"`), gồm **handler** + options |
| **Handler** | `JwtBearerHandler` đọc token → tạo `ClaimsPrincipal`; cũng quyết định trả gì khi **challenge** (401 + `WWW-Authenticate`) và **forbid** (403) |
| **Claim** | Cặp type–value về user: `sub=7`, `role=Admin`, `email=...` |
| `ClaimsIdentity` | Tập claim từ một nguồn (một token) + `AuthenticationType` |
| `ClaimsPrincipal` | User hiện tại (`HttpContext.User`), có thể nhiều identity |
| **Policy** | Tập **requirement** phải thỏa (đã đăng nhập, có role, có claim, điều kiện tùy ý) |

Thứ tự middleware quan trọng: `UseAuthentication` **trước** `UseAuthorization`; `UseCors` trước cả hai (để preflight `OPTIONS` không bị chặn 401). Với `WebApplication`, nếu bạn gọi `AddAuthentication`/`AddAuthorization` mà không tự gọi middleware, framework tự thêm — nhưng nên viết tường minh để kiểm soát thứ tự.

> ☕ **So với Spring:** không có `SecurityFilterChain` riêng; xác thực là **middleware**, phân quyền đọc **metadata gắn vào endpoint** (`RequireAuthorization`, `[Authorize]`) thay vì `authorizeHttpRequests` theo URL pattern. `ClaimsPrincipal` ≈ `Authentication`, claim ≈ `GrantedAuthority` + attributes. Xem [Spring Security](../02-spring-boot/07-spring-security.md).

### 2. JWT

```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9 . eyJzdWIiOiI3IiwiZW1haWwiOi... . X6W-QGZ5uDnx1yZUQKlxUP6Uo...
└──────── header (base64url) ───────┘   └──── payload (base64url) ───┘   └──── signature ─────────┘
{"alg":"HS256","typ":"JWT"}             {                                 HMACSHA256(header.payload, key)
                                          "sub": "7",
                                          "email": "admin@bookstore.local",
                                          "jti": "d1d08d27-...",
                                          "role": "Admin",
                                          "aud": "bookstore-client",
                                          "iss": "bookstore-api",
                                          "exp": 1796964892, "iat": ..., "nbf": ...
                                        }
```

- Payload chỉ **mã hóa base64url, không mã hóa bí mật** — ai cũng đọc được. Không đặt dữ liệu nhạy cảm vào claim.
- Server **không lưu** token; chỉ kiểm tra chữ ký + `exp`/`iss`/`aud` → stateless, dễ scale. Đổi lại **không thu hồi được** trước khi hết hạn → access token ngắn (5–15 phút) + refresh token.

```
Client                         BookstoreApi
  │ POST /api/auth/login {email, password}
  │ ─────────────────────────────►  verify hash → tạo JWT (ký bằng SigningKey)
  │ ◄───────────────────────────── 200 {accessToken, expiresAt}
  │
  │ GET /api/orders/mine
  │ Authorization: Bearer eyJ...
  │ ─────────────────────────────►  JwtBearerHandler: chữ ký? exp? iss? aud? → HttpContext.User
  │ ◄───────────────────────────── 200 / 401 / 403
```

**HS256 hay RS256?**

| | HS256 (symmetric) | RS256/ES256 (asymmetric) |
|--|-------------------|--------------------------|
| Ký/xác thực | Cùng một secret | Private key ký, public key xác thực |
| Ai xác thực được | Chỉ nơi giữ secret | Mọi service lấy public key qua JWKS (`/.well-known/jwks.json`) |
| Dùng khi | Một API tự phát hành và tự dùng token (BookstoreApi) | Identity Provider (Keycloak, Entra ID, Auth0) cấp token cho nhiều service |

Khi dùng IdP bên ngoài, bạn **không** tự phát hành token và cấu hình chỉ còn:

```csharp
builder.Services.AddAuthentication().AddJwtBearer(o =>
{
    o.Authority = "https://login.example.com/realms/bookstore";   // tải metadata + JWKS tự động
    o.Audience = "bookstore-api";
});
```

**Bẫy claim mapping:** mặc định `JwtBearer` có `MapInboundClaims = true` → đổi tên claim ngắn sang URI kiểu cũ (`sub` → `http://schemas.xmlsoap.org/ws/2005/05/identity/claims/nameidentifier`, `role` → `ClaimTypes.Role`). Code `User.FindFirst("sub")` trả `null` một cách khó hiểu. BookstoreApi tắt mapping và khai báo rõ `NameClaimType = "sub"`, `RoleClaimType = "role"`.

### 3. Băm mật khẩu: `PasswordHasher<TUser>`

```csharp
var hasher = new PasswordHasher<User>();
string hash = hasher.HashPassword(user, "P@ssw0rd!");
// "AQAAAAIAAYagAAAAENCK..." = [version 3][PRF=HMACSHA512][100 000 vòng][salt 16 byte][subkey 32 byte]

var result = hasher.VerifyHashedPassword(user, hash, "P@ssw0rd!");
// Success | Failed | SuccessRehashNeeded (hash cũ, cần băm lại với tham số mới)
```

- PBKDF2 với **salt ngẫu nhiên** mỗi user và nhiều vòng lặp → chậm có chủ đích, chống brute-force/rainbow table. So sánh **constant-time**.
- Định dạng hash tự mô tả (version, thuật toán, số vòng) → nâng tham số sau này không phá hash cũ; `SuccessRehashNeeded` là lúc băm lại.
- ❌ Không dùng MD5/SHA-256 trực tiếp, không tự viết salt. Muốn Argon2/bcrypt → thư viện chuyên dụng, cài `IPasswordHasher<User>` riêng.

> ☕ **So với Spring:** `PasswordHasher<T>` ≈ `PasswordEncoder` (`Pbkdf2PasswordEncoder`/`DelegatingPasswordEncoder` với tiền tố `{bcrypt}`); `SuccessRehashNeeded` ≈ `upgradeEncoding()`.

### 4. ASP.NET Core Identity — khi nào dùng?

**ASP.NET Core Identity** là bộ quản lý user hoàn chỉnh: `UserManager<T>`, `SignInManager<T>`, `RoleManager<T>`, lưu bằng EF Core (`IdentityDbContext`), có xác nhận email, reset password, lockout, 2FA, external login (Google...). Từ .NET 8 có **`MapIdentityApi<TUser>()`** sinh sẵn `/register`, `/login`, `/refresh`... cho SPA/mobile — nhưng token của nó là **bearer token riêng (opaque) của ASP.NET Core, không phải JWT**.

| Cách | Ưu | Nhược | Hợp với |
|------|----|-------|---------|
| Tự làm (bài này): bảng `users` + `PasswordHasher` + JWT | Hiểu rõ từng mảnh, ít phụ thuộc | Tự lo reset password, lockout, 2FA | Học, API nhỏ, nội bộ |
| ASP.NET Core Identity (+ `MapIdentityApi`) | Đủ tính năng, đã kiểm chứng | Schema nhiều bảng, token không phải JWT chuẩn | Một app monolith tự quản user |
| ✅ Identity Provider (Keycloak, Entra ID, Auth0, Duende IdentityServer) | OIDC chuẩn, SSO, MFA, nhiều service dùng chung | Thêm hạ tầng / chi phí | Hệ thống nhiều service, production nghiêm túc |

> Duende IdentityServer cần license thương mại cho doanh nghiệp có doanh thu vượt ngưỡng; Keycloak là mã nguồn mở. Kiểm tra license trước khi chọn.

BookstoreApi dùng cách tự làm để thấy rõ cơ chế; chuyển sang IdP sau chỉ cần thay cấu hình `AddJwtBearer` như mục 2, phần phân quyền giữ nguyên.

### 5. Authorization: role, policy, claim, resource

```csharp
// Gắn vào endpoint / group
app.MapGet("/api/orders/mine", ...).RequireAuthorization();            // chỉ cần đăng nhập
app.MapPost("/api/books", ...).RequireAuthorization("AdminOnly");      // theo policy
app.MapPost("/api/auth/login", ...).AllowAnonymous();                  // mở cho mọi người

// Controller
[Authorize(Policy = "AdminOnly")]
public class AdminController : ControllerBase { ... }
```

**Định nghĩa policy:**

```csharp
builder.Services.AddAuthorizationBuilder()
    .AddPolicy("AdminOnly", p => p.RequireRole("Admin"))
    .AddPolicy("VerifiedEmail", p => p.RequireClaim("email_verified", "true"))
    .AddPolicy("SeniorStaff", p => p.RequireAssertion(ctx =>
        ctx.User.IsInRole("Admin") || ctx.User.HasClaim("level", "senior")))
    .SetFallbackPolicy(new AuthorizationPolicyBuilder()
        .RequireAuthenticatedUser()
        .Build());                        // ⭐ endpoint không khai báo gì → mặc định phải đăng nhập
```

- **Role-based** (`RequireRole`) đơn giản nhưng thô; **policy-based** tách "điều kiện" khỏi endpoint — đổi luật ở một chỗ.
- **Fallback policy** áp cho endpoint **không có** metadata authorization nào → quên gắn `RequireAuthorization` không còn là lỗ hổng. Endpoint công khai phải ghi rõ `AllowAnonymous()`.
- `DefaultPolicy` (mặc định "đã đăng nhập") là policy dùng khi gọi `RequireAuthorization()` không tham số.

**Resource-based authorization** — quyết định phụ thuộc vào **dữ liệu** (đơn hàng thuộc user nào), không biết được trước khi load:

```csharp
public sealed class OrderOwnerRequirement : IAuthorizationRequirement;

public sealed class OrderOwnerHandler : AuthorizationHandler<OrderOwnerRequirement, Order>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context, OrderOwnerRequirement requirement, Order order)
    {
        if (context.User.IsInRole("Admin") || context.User.GetUserId() == order.UserId)
            context.Succeed(requirement);
        return Task.CompletedTask;          // không gọi Succeed → thất bại
    }
}

// Đăng ký
builder.Services.AddAuthorizationBuilder()
    .AddPolicy("OrderOwner", p => p.AddRequirements(new OrderOwnerRequirement()));
builder.Services.AddSingleton<IAuthorizationHandler, OrderOwnerHandler>();

// Dùng trong handler
var result = await authz.AuthorizeAsync(user, order, "OrderOwner");   // IAuthorizationService
if (!result.Succeeded) return TypedResults.Forbid();
```

> Lọc theo owner ngay trong query (`Where(o => o.UserId == userId)`) vừa nhanh vừa an toàn hơn cho danh sách. Resource-based handler hợp khi luật phức tạp hoặc dùng lại ở nhiều nơi. Với đơn của người khác, trả **404** thay vì 403 để không tiết lộ đơn tồn tại.

### 6. Refresh token (tóm tắt)

Access token 15 phút → user phải đăng nhập lại liên tục. **Refresh token** là chuỗi ngẫu nhiên dài hạn (7–30 ngày), **lưu ở server** (bảng `refresh_tokens`, lưu **hash**), đổi lấy access token mới qua `POST /api/auth/refresh`:

- **Rotation**: mỗi lần refresh cấp refresh token mới, vô hiệu cái cũ.
- **Reuse detection**: refresh token cũ bị dùng lại → nghi bị đánh cắp → thu hồi cả "họ" token của phiên đó.
- Web SPA: refresh token trong cookie `HttpOnly; Secure; SameSite=Strict`, access token trong bộ nhớ JS.

Luồng chi tiết (rotation, reuse detection, revoke) giống hệt [Spring Security mục 2.5–2.8](../02-spring-boot/07-spring-security.md) — bài tập 5 yêu cầu cài đặt nó cho BookstoreApi.

### 7. CORS

**CORS là cơ chế của trình duyệt**: JS ở `http://localhost:5173` gọi `https://api.bookstore.vn` (khác origin) → trình duyệt hỏi server có cho phép không. Postman/curl/server-to-server **không** bị CORS. CORS **không** phải cơ chế bảo mật cho API — nó chỉ nới lỏng same-origin policy của trình duyệt.

```
Browser                                       API
  │ OPTIONS /api/books  (preflight)
  │ Origin: http://localhost:5173
  │ Access-Control-Request-Method: POST
  │ Access-Control-Request-Headers: authorization, content-type
  │ ───────────────────────────────────────►
  │ ◄─────────────────────────────────────── 204
  │ Access-Control-Allow-Origin: http://localhost:5173
  │ Access-Control-Allow-Methods: GET,POST,PUT,DELETE
  │ Access-Control-Allow-Headers: Authorization,Content-Type
  │ Access-Control-Max-Age: 600
  │ POST /api/books (request thật) ─────────►
```

```csharp
builder.Services.AddCors(options =>
{
    options.AddPolicy("Frontend", policy => policy
        .WithOrigins(builder.Configuration.GetSection("Cors:Origins").Get<string[]>() ?? [])
        .WithMethods("GET", "POST", "PUT", "DELETE")
        .WithHeaders("Authorization", "Content-Type")
        .SetPreflightMaxAge(TimeSpan.FromMinutes(10)));
});
app.UseCors("Frontend");
```

- `AllowAnyOrigin()` + `AllowCredentials()` **bị cấm** (spec CORS) — framework ném lỗi khi cấu hình. Cần cookie cross-origin → liệt kê origin cụ thể.
- Origin so khớp **chính xác** (scheme + host + port, không có `/` cuối).

**CSRF:** tấn công dựa vào việc trình duyệt **tự gửi cookie**. API xác thực bằng header `Authorization: Bearer` (JS phải tự gắn) → không bị CSRF. Nếu xác thực bằng cookie (Identity cookie, BFF) → cần antiforgery (`AddAntiforgery`, `UseAntiforgery`) và `SameSite`.

> ☕ **So với Spring:** Spring Security bật CSRF mặc định và phải `csrf.disable()` cho API stateless; ASP.NET Core Minimal API không tự bật antiforgery cho JSON endpoint — chỉ form binding mới yêu cầu.

## 🛠️ Áp dụng vào BookstoreApi

| File | Thay đổi |
|------|----------|
| `appsettings.json` + user-secrets | + section `Jwt`, `Cors:Origins`; `Jwt:SigningKey` trong user-secrets |
| `Infrastructure/Auth/JwtOptions.cs` | **Mới** — Options + validation |
| `Infrastructure/Auth/JwtTokenService.cs` | **Mới** — phát hành access token |
| `Features/Auth/AuthEndpoints.cs` | **Mới** — `/api/auth/register`, `/api/auth/login` |
| `Common/ClaimsPrincipalExtensions.cs` | **Mới** — `User.GetUserId()` |
| `Features/Books/BookEndpoints.cs` | POST/PUT/DELETE → `RequireAuthorization("AdminOnly")`; GET → `AllowAnonymous()` |
| `Features/Orders/OrderEndpoints.cs` | Bỏ `X-User-Id`, lấy user từ token; group `RequireAuthorization()` |
| `Features/Reports/ReportEndpoints.cs` | Group `RequireAuthorization("AdminOnly")` |
| `Program.cs` | Authentication, authorization (policy + fallback), CORS, middleware |

```csharp
// Infrastructure/Auth/JwtOptions.cs
using System.ComponentModel.DataAnnotations;

namespace BookstoreApi.Infrastructure.Auth;

public sealed class JwtOptions
{
    public const string SectionName = "Jwt";

    [Required] public string Issuer { get; init; } = "";
    [Required] public string Audience { get; init; } = "";
    [Required, MinLength(32)] public string SigningKey { get; init; } = "";   // ≥ 256 bit cho HS256
    [Range(1, 1440)] public int AccessTokenMinutes { get; init; } = 15;
}
```

```csharp
// Infrastructure/Auth/JwtTokenService.cs
using System.Security.Claims;
using System.Text;
using BookstoreApi.Features.Users;
using Microsoft.Extensions.Options;
using Microsoft.IdentityModel.JsonWebTokens;
using Microsoft.IdentityModel.Tokens;

namespace BookstoreApi.Infrastructure.Auth;

public sealed record AccessToken(string Token, DateTimeOffset ExpiresAt);

public sealed class JwtTokenService(IOptions<JwtOptions> options, TimeProvider clock)
{
    private readonly JwtOptions _opt = options.Value;
    private readonly JsonWebTokenHandler _handler = new();   // handler mới, thay JwtSecurityTokenHandler

    public AccessToken CreateToken(User user)
    {
        var now = clock.GetUtcNow();
        var expires = now.AddMinutes(_opt.AccessTokenMinutes);

        var descriptor = new SecurityTokenDescriptor
        {
            Issuer = _opt.Issuer,
            Audience = _opt.Audience,
            IssuedAt = now.UtcDateTime,
            NotBefore = now.UtcDateTime,
            Expires = expires.UtcDateTime,
            Subject = new ClaimsIdentity(
            [
                new Claim(JwtRegisteredClaimNames.Sub, user.Id.ToString()),
                new Claim(JwtRegisteredClaimNames.Email, user.Email),
                new Claim(JwtRegisteredClaimNames.Jti, Guid.NewGuid().ToString()),
                new Claim("role", user.Role),
            ]),
            SigningCredentials = new SigningCredentials(
                new SymmetricSecurityKey(Encoding.UTF8.GetBytes(_opt.SigningKey)),
                SecurityAlgorithms.HmacSha256)
        };

        return new AccessToken(_handler.CreateToken(descriptor), expires);
    }
}
```

```csharp
// Features/Auth/AuthEndpoints.cs
using BookstoreApi.Common.Errors;
using BookstoreApi.Features.Users;
using BookstoreApi.Infrastructure.Auth;
using BookstoreApi.Infrastructure.Data;
using Microsoft.AspNetCore.Http.HttpResults;
using Microsoft.AspNetCore.Identity;
using Microsoft.EntityFrameworkCore;

namespace BookstoreApi.Features.Auth;

public record RegisterRequest(string Email, string Password);   // + validator FluentValidation (bài 4)
public record LoginRequest(string Email, string Password);
public record AuthResponse(string AccessToken, DateTimeOffset ExpiresAt);

public static class AuthEndpoints
{
    public static IEndpointRouteBuilder MapAuthEndpoints(this IEndpointRouteBuilder app)
    {
        var group = app.MapGroup("/api/auth").WithTags("Auth").AllowAnonymous();
        group.MapPost("/register", RegisterAsync);
        group.MapPost("/login", LoginAsync);           // bài 9: + RequireRateLimiting("login")
        return app;
    }

    private static async Task<Created> RegisterAsync(
        RegisterRequest request, BookstoreDbContext db, IPasswordHasher<User> hasher, CancellationToken ct)
    {
        var email = request.Email.Trim().ToLowerInvariant();
        if (await db.Users.AnyAsync(u => u.Email == email, ct))
            throw new ConflictException("Email already registered");

        var user = new User { Email = email, Role = "Customer" };   // KHÔNG nhận Role từ request
        user.PasswordHash = hasher.HashPassword(user, request.Password);

        db.Users.Add(user);
        await db.SaveChangesAsync(ct);
        return TypedResults.Created($"/api/users/{user.Id}");
    }

    private static async Task<Results<Ok<AuthResponse>, UnauthorizedHttpResult>> LoginAsync(
        LoginRequest request, BookstoreDbContext db, IPasswordHasher<User> hasher,
        JwtTokenService tokens, CancellationToken ct)
    {
        var email = request.Email.Trim().ToLowerInvariant();
        var user = await db.Users.FirstOrDefaultAsync(u => u.Email == email, ct);
        if (user is null)
            return TypedResults.Unauthorized();          // cùng phản hồi với sai mật khẩu

        var result = hasher.VerifyHashedPassword(user, user.PasswordHash, request.Password);
        if (result == PasswordVerificationResult.Failed)
            return TypedResults.Unauthorized();

        if (result == PasswordVerificationResult.SuccessRehashNeeded)
        {
            user.PasswordHash = hasher.HashPassword(user, request.Password);
            await db.SaveChangesAsync(ct);
        }

        var token = tokens.CreateToken(user);
        return TypedResults.Ok(new AuthResponse(token.Token, token.ExpiresAt));
    }
}
```

```csharp
// Common/ClaimsPrincipalExtensions.cs
using System.Security.Claims;
using Microsoft.IdentityModel.JsonWebTokens;

namespace BookstoreApi.Common;

public static class ClaimsPrincipalExtensions
{
    public static int GetUserId(this ClaimsPrincipal user) =>
        int.TryParse(user.FindFirstValue(JwtRegisteredClaimNames.Sub), out var id)
            ? id
            : throw new InvalidOperationException("Authenticated user has no 'sub' claim");
}
```

**Program.cs:**

```csharp
builder.Services.AddOptions<JwtOptions>()
    .BindConfiguration(JwtOptions.SectionName)
    .ValidateDataAnnotations()
    .ValidateOnStart();                                   // thiếu SigningKey → app không khởi động
builder.Services.AddSingleton<JwtTokenService>();
builder.Services.AddSingleton<IPasswordHasher<User>, PasswordHasher<User>>();

builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme).AddJwtBearer();
builder.Services.AddOptions<JwtBearerOptions>(JwtBearerDefaults.AuthenticationScheme)
    .Configure<IOptions<JwtOptions>>((bearer, jwtOptions) =>   // lấy JwtOptions qua DI, không đọc config thủ công
    {
        var jwt = jwtOptions.Value;
        bearer.MapInboundClaims = false;                   // giữ nguyên "sub", "role"
        bearer.TokenValidationParameters = new TokenValidationParameters
        {
            ValidIssuer = jwt.Issuer,
            ValidAudience = jwt.Audience,
            IssuerSigningKey = new SymmetricSecurityKey(Encoding.UTF8.GetBytes(jwt.SigningKey)),
            ValidAlgorithms = [SecurityAlgorithms.HmacSha256],   // chặn tấn công đổi "alg"
            NameClaimType = "sub",
            RoleClaimType = "role",
            ClockSkew = TimeSpan.FromSeconds(30)                 // mặc định 5 phút — quá rộng
        };
    });

builder.Services.AddAuthorizationBuilder()
    .AddPolicy("AdminOnly", policy => policy.RequireRole("Admin"))
    .SetFallbackPolicy(new AuthorizationPolicyBuilder().RequireAuthenticatedUser().Build());

builder.Services.AddCors(/* policy "Frontend" như mục 7 */);

var app = builder.Build();

app.UseExceptionHandler();
app.UseCors("Frontend");
app.UseAuthentication();
app.UseAuthorization();

app.MapAuthEndpoints();
app.MapBookEndpoints();
app.MapOrderEndpoints();
app.MapReportEndpoints();
```

**Gắn quyền vào endpoint:**

```csharp
// Features/Books/BookEndpoints.cs
var group = app.MapGroup("/api/books").WithTags("Books");

group.MapGet("/", ...).AllowAnonymous();                   // fallback policy bắt đăng nhập → mở tường minh
group.MapGet("/{id:int}", ...).AllowAnonymous();

var admin = group.MapGroup("").RequireAuthorization("AdminOnly");
admin.MapPost("/", ...);                                   // giữ nguyên handler từ bài 3–6
admin.MapPut("/{id:int}", ...);
admin.MapDelete("/{id:int}", ...);
```

```csharp
// Features/Orders/OrderEndpoints.cs — thay X-User-Id
var group = app.MapGroup("/api/orders").WithTags("Orders").RequireAuthorization();

group.MapPost("/", async (PlaceOrderRequest request, ClaimsPrincipal user,
    OrderService orders, CancellationToken ct) =>
{
    var order = await orders.PlaceOrderAsync(user.GetUserId(), request, ct);
    return TypedResults.Created($"/api/orders/{order.Id}", order);
});

group.MapGet("/mine", async (ClaimsPrincipal user, OrderService orders, CancellationToken ct) =>
    TypedResults.Ok(await orders.GetMyOrdersAsync(user.GetUserId(), ct)));
```

```csharp
// Features/Reports/ReportEndpoints.cs
var group = app.MapGroup("/api/reports").WithTags("Reports").RequireAuthorization("AdminOnly");
```

**Tạo admin đầu tiên** — không có endpoint "đăng ký admin". Đăng ký bình thường rồi nâng quyền bằng SQL (hoặc seed khi Development):

```bash
curl -X POST localhost:5000/api/auth/register -H "Content-Type: application/json" \
  -d '{"email":"admin@bookstore.local","password":"P@ssw0rd!2026"}'
docker exec -it bookstore-db psql -U bookstore -c "update users set role='Admin' where email='admin@bookstore.local';"

TOKEN=$(curl -s -X POST localhost:5000/api/auth/login -H "Content-Type: application/json" \
  -d '{"email":"admin@bookstore.local","password":"P@ssw0rd!2026"}' | jq -r .accessToken)

curl -i -X POST localhost:5000/api/books -H "Content-Type: application/json" -d '{...}'      # 401
curl -i -X POST localhost:5000/api/books -H "Authorization: Bearer $CUSTOMER_TOKEN" ...      # 403
curl -i -X POST localhost:5000/api/books -H "Authorization: Bearer $TOKEN" ...               # 201
```

> Token hết hạn → 401 kèm header `WWW-Authenticate: Bearer error="invalid_token", error_description="The token expired at ..."`. Muốn body 401/403 cũng là ProblemDetails như bài 5, thêm `app.UseStatusCodePages()` (đã có `AddProblemDetails`).

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Nguyên nhân | Khắc phục |
|-----|-------------|-----------|
| Luôn 401 dù token đúng | `UseAuthorization` trước `UseAuthentication`; `iss`/`aud` lệch; key khác | Đúng thứ tự middleware; bật log `Microsoft.AspNetCore.Authentication` = Debug |
| `User.FindFirst("sub")` = null, `IsInRole` false | `MapInboundClaims = true` đổi tên claim | `MapInboundClaims = false` + `NameClaimType`/`RoleClaimType` |
| 403 thay vì 401 hoặc ngược lại | Nhầm challenge/forbid | 401 = chưa xác thực, 403 = đã xác thực nhưng thiếu quyền |
| Endpoint mới quên bảo vệ | Không có fallback policy | `SetFallbackPolicy(RequireAuthenticatedUser)` + `AllowAnonymous` tường minh |
| SigningKey trong appsettings/git | Tiện tay | user-secrets, Key Vault, biến môi trường; xoay khóa định kỳ |
| `IDX10720: key size must be greater than 256 bits` | Key HS256 quá ngắn | ≥ 32 byte ngẫu nhiên |
| Đăng ký nhận `Role` từ body | Mass assignment | Server tự gán `Customer` |
| Login báo "email không tồn tại" | User enumeration | Cùng một thông báo/HTTP status cho mọi trường hợp sai |
| CORS lỗi chỉ ở trình duyệt | Thiếu origin, `UseCors` sai vị trí, origin có `/` cuối | Kiểm tra preflight trong DevTools, `UseCors` trước auth |
| Access token sống 1 ngày | Ngại làm refresh | 5–15 phút + refresh token rotation |

**Best practices:**

- ✅ Secure by default: fallback policy; endpoint công khai ghi `AllowAnonymous()` có chủ đích.
- ✅ Phân quyền bằng **policy**, không rải `RequireRole("Admin")` khắp nơi.
- ✅ Kiểm tra quyền sở hữu tài nguyên trong query hoặc resource-based handler; trả 404 cho tài nguyên của người khác.
- ✅ Token: `ValidAlgorithms` cố định, `ClockSkew` nhỏ, không đặt dữ liệu nhạy cảm vào payload, luôn HTTPS.
- ✅ Production nhiều service → IdP chuẩn OIDC; API chỉ là resource server.
- ✅ Kết hợp rate limit cho `/api/auth/login` ([bài 9](09-caching-rate-limit.md)).

## 💼 Câu hỏi phỏng vấn

**1. Phân biệt authentication và authorization trong ASP.NET Core. 401 và 403 sinh ra ở đâu?**
<details><summary>Đáp án</summary>

Authentication (middleware `UseAuthentication` + handler của scheme) xác định **ai** đang gọi và gán `HttpContext.User`. Authorization (`UseAuthorization`) đánh giá policy gắn vào endpoint. Khi policy thất bại: nếu user chưa xác thực → `ChallengeAsync` của scheme → JwtBearer trả **401** + `WWW-Authenticate`; nếu đã xác thực mà không đủ quyền → `ForbidAsync` → **403**.
</details>

**2. Vì sao JWT không thu hồi được và làm sao giảm rủi ro?**
<details><summary>Đáp án</summary>

Server chỉ kiểm tra chữ ký và thời hạn, không tra cứu trạng thái → token còn hợp lệ tới `exp` dù user đã đăng xuất hoặc bị khóa. Giảm rủi ro: access token ngắn (5–15 phút), refresh token lưu server-side có rotation + reuse detection và thu hồi được; khi cần thu hồi tức thì, kiểm tra `jti` với denylist (Redis) hoặc "security stamp/token version" của user — đổi lại mất một phần tính stateless.
</details>

**3. `MapInboundClaims` là gì, vì sao nhiều người tắt nó?**
<details><summary>Đáp án</summary>

Khi `true` (mặc định của JwtBearer), claim trong token được đổi sang tên URI kiểu WS-Federation (`sub` → `ClaimTypes.NameIdentifier`, `role` → `ClaimTypes.Role`). Code đọc `"sub"` sẽ nhận null, và hành vi khác nhau giữa môi trường. Tắt nó để giữ đúng tên claim trong token, rồi cấu hình `NameClaimType`/`RoleClaimType` để `User.Identity.Name` và `IsInRole` hoạt động.
</details>

**4. Role-based và policy-based authorization khác nhau thế nào? Resource-based dùng khi nào?**
<details><summary>Đáp án</summary>

Role-based kiểm tra user thuộc role nào — gắn chặt endpoint với tên role. Policy-based đặt tên cho một tập requirement (role, claim, assertion, requirement tùy chỉnh với handler) — endpoint chỉ biết tên policy, luật thay đổi ở một chỗ. Resource-based là policy cần **dữ liệu** để quyết định (đơn hàng thuộc ai): gọi `IAuthorizationService.AuthorizeAsync(user, resource, policy)` sau khi load tài nguyên, handler kế thừa `AuthorizationHandler<TRequirement, TResource>`.
</details>

**5. Băm mật khẩu bằng `PasswordHasher<T>` hoạt động thế nào? Vì sao không dùng SHA-256?**
<details><summary>Đáp án</summary>

PBKDF2 (HMAC-SHA512, 100 000 vòng ở định dạng v3 hiện tại) với salt ngẫu nhiên 128-bit mỗi lần băm; kết quả lưu kèm version, thuật toán, số vòng, salt. Xác thực so sánh constant-time và có thể trả `SuccessRehashNeeded` khi tham số đã lỗi thời. SHA-256 quá nhanh — GPU thử hàng tỷ mật khẩu/giây; thuật toán băm mật khẩu cố ý chậm và có salt để chống brute-force và rainbow table.
</details>

**6. HS256 và RS256 khác nhau, chọn cái nào?**
<details><summary>Đáp án</summary>

HS256 dùng một secret chung cho ký và xác thực — mọi bên xác thực đều có khả năng phát hành token, phù hợp khi một service tự phát hành và tự tiêu thụ. RS256/ES256 dùng cặp khóa: IdP giữ private key, các service chỉ cần public key (qua JWKS, hỗ trợ xoay khóa bằng `kid`) — phù hợp nhiều service/IdP. Luôn cố định `ValidAlgorithms` để chặn tấn công đổi thuật toán.
</details>

**7. CORS có bảo vệ API khỏi bị gọi trái phép không? Khi nào cần CSRF protection?**
<details><summary>Đáp án</summary>

Không. CORS là chính sách của **trình duyệt** cho phép JS khác origin đọc response; curl/Postman/server không bị ảnh hưởng. Bảo vệ API là việc của authentication/authorization. CSRF chỉ xảy ra khi credential được trình duyệt **tự động** gửi (cookie). API dùng bearer token trong header không cần antiforgery; API xác thực bằng cookie (Identity cookie, BFF) cần antiforgery token và `SameSite`.
</details>

## 🏋️ Bài tập

**Cơ bản**
1. Thêm `RegisterRequestValidator` (FluentValidation, bài 4): email hợp lệ, mật khẩu ≥ 10 ký tự có chữ hoa, số, ký tự đặc biệt.
2. Thêm `GET /api/auth/me` trả `sub`, `email`, `role` từ `ClaimsPrincipal`. Thử với `MapInboundClaims = true` và quan sát tên claim thay đổi.

**Trung bình**
3. Bật fallback policy rồi kiểm tra toàn bộ endpoint: liệt kê endpoint nào phải thêm `AllowAnonymous()` (gợi ý: OpenAPI, health check).
4. Thêm `GET /api/orders/{id}` dùng resource-based authorization `OrderOwner`: chủ đơn và Admin xem được; người khác nhận **404**.

**Nâng cao**
5. Cài đặt refresh token: bảng `refresh_tokens` (hash, `ExpiresAt`, `RevokedAt`, `ReplacedBy`, `FamilyId`), `POST /api/auth/refresh` có rotation + reuse detection, `POST /api/auth/logout` thu hồi.
6. Chạy Keycloak bằng Docker, tạo realm `bookstore`, chuyển BookstoreApi sang `Authority`/`Audience` của Keycloak; ánh xạ realm role sang claim `role` để policy `AdminOnly` vẫn chạy (gợi ý: `OnTokenValidated` hoặc `IClaimsTransformation`).

## 🔗 Tài liệu tham khảo

- [Overview of ASP.NET Core authentication](https://learn.microsoft.com/aspnet/core/security/authentication/)
- [Configure JWT bearer authentication](https://learn.microsoft.com/aspnet/core/security/authentication/configure-jwt-bearer-authentication)
- [Policy-based authorization](https://learn.microsoft.com/aspnet/core/security/authorization/policies) · [Resource-based authorization](https://learn.microsoft.com/aspnet/core/security/authorization/resourcebased)
- [Authentication and authorization in Minimal APIs](https://learn.microsoft.com/aspnet/core/fundamentals/minimal-apis/security)
- [Introduction to Identity on ASP.NET Core](https://learn.microsoft.com/aspnet/core/security/authentication/identity) · [Identity API endpoints](https://learn.microsoft.com/aspnet/core/security/authentication/identity-api-authorization)
- [Enable Cross-Origin Requests (CORS)](https://learn.microsoft.com/aspnet/core/security/cors)
- [Prevent CSRF attacks](https://learn.microsoft.com/aspnet/core/security/anti-request-forgery)
- [Safe storage of app secrets (user-secrets)](https://learn.microsoft.com/aspnet/core/security/app-secrets)
- [RFC 7519 — JSON Web Token](https://datatracker.ietf.org/doc/html/rfc7519) · [OWASP Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
