# Bài 1: ASP.NET Core & Hosting ⭐

> Giai đoạn C#-2: ASP.NET Core Backend · [← Giai đoạn C#-1](../07-csharp-core/14-performance-memory.md) · [Roadmap](ROADMAP.md) · [Bài sau →](02-dependency-injection.md)

> 📦 **Project xuyên suốt giai đoạn C#-2: `BookstoreApi`**. Đây là Web API quản lý **sách (Book)**, **tác giả (Author)**, **đơn hàng (Order)** và **người dùng (User)**, tương đương `bookstore-api` bên Spring Boot. Mỗi bài thêm một lớp năng lực vào project. Root namespace: `BookstoreApi`. Một project duy nhất, chia thư mục theo feature (`Features/Books`, `Features/Orders`...) + `Infrastructure/` + `Common/`.

## 🎯 Mục tiêu

Sau bài này bạn sẽ:

- Hiểu ASP.NET Core gồm những mảnh nào: **Generic Host**, **Kestrel**, **middleware pipeline**, **endpoint**.
- Đọc hiểu `Program.cs` theo kiểu *minimal hosting* (`WebApplication.CreateBuilder` → `Build` → `Run`) và biết mỗi dòng làm gì.
- Viết và sắp xếp **middleware** đúng thứ tự, biết khi nào middleware "short-circuit".
- Nắm hệ thống **configuration**: `appsettings.json`, `appsettings.{Environment}.json`, biến môi trường, **user-secrets**, command line, và thứ tự ưu tiên giữa chúng.
- Dùng **Options pattern** (`IOptions<T>`, `IOptionsSnapshot<T>`, `IOptionsMonitor<T>`) có validation khi khởi động.
- Tạo project `BookstoreApi`, thêm endpoint `/health` và `BookstoreOptions`.

## 🧰 Chuẩn bị

**Kiến thức cần trước:** toàn bộ giai đoạn C#-1, đặc biệt [Async/Await](../07-csharp-core/12-async-await.md) và [Nullable](../07-csharp-core/11-nullable-pattern-matching.md).

**Công cụ:**

- .NET SDK 10 (`dotnet --version` → `10.0.x`). Dự án .NET 8 vẫn đọc được hầu hết bài này; chỗ nào cần .NET 9/10 sẽ ghi chú.
- IDE: Rider, Visual Studio 2026, hoặc VS Code + C# Dev Kit.
- Công cụ gọi API: file `.http` (có sẵn trong VS/Rider/VS Code REST Client), `curl` hoặc Postman.

**Trạng thái BookstoreApi trước bài này:** chưa có gì, ta tạo mới.

```bash
dotnet new webapi -n BookstoreApi -o BookstoreApi
cd BookstoreApi
dotnet run
```

> 💡 Template `webapi` mặc định tạo **Minimal API** (không có `Controllers/`). Muốn template controller thì thêm `--use-controllers`. Ta dùng Minimal API làm chính, Controller sẽ so sánh ở [Bài 3](03-web-api.md).

Template sinh ra:

```
BookstoreApi/
├── BookstoreApi.csproj        ← khai báo SDK Web, target framework, package
├── BookstoreApi.http          ← file gọi thử API ngay trong IDE
├── Program.cs                 ← điểm vào: cấu hình service + pipeline
├── appsettings.json           ← cấu hình chung
├── appsettings.Development.json
└── Properties/
    └── launchSettings.json    ← profile chạy local (port, biến môi trường)
```

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">

  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Microsoft.AspNetCore.OpenApi" Version="10.0.0" />
  </ItemGroup>

</Project>
```

- `Microsoft.NET.Sdk.Web` kéo theo **shared framework** `Microsoft.AspNetCore.App` (Kestrel, routing, DI, logging, configuration...). Không cần thêm package cho những thứ đó.
- `ImplicitUsings` tự `using` các namespace phổ biến (`Microsoft.AspNetCore.Builder`, `Microsoft.Extensions.DependencyInjection`, `System.Net.Http.Json`...).

## 📚 Lý thuyết

### 1. Bức tranh tổng thể

```
           HTTP request
                │
                ▼
┌───────────────────────────────┐
│ Kestrel (web server, cross-   │   ← nghe port, parse HTTP/1.1, HTTP/2, HTTP/3
│ platform, chạy trong process) │
└───────────────┬───────────────┘
                │ HttpContext
                ▼
┌───────────────────────────────┐
│ Middleware pipeline           │   ← exception handler, HTTPS redirect, auth,
│  m1 → m2 → m3 → ...           │     CORS, rate limit... (thứ tự = thứ tự đăng ký)
└───────────────┬───────────────┘
                ▼
┌───────────────────────────────┐
│ Routing → Endpoint            │   ← MapGet("/api/books/{id}") hoặc Controller action
│ (Minimal API / Controller)    │
└───────────────┬───────────────┘
                ▼
         Service (DI) → DB, cache, HTTP client...

Tất cả nằm trong một Host: DI container + Configuration + Logging + lifetime (start/stop)
```

**ASP.NET Core** là framework web của .NET: mã nguồn mở, chạy Windows/Linux/macOS, hiệu năng cao (thường đứng top TechEmpower). Khác với ASP.NET cũ (.NET Framework, IIS-only), ASP.NET Core **tự host** bằng Kestrel; IIS/Nginx/YARP chỉ là reverse proxy phía trước (nếu có).

> ☕ **So với Spring:** Kestrel ~ Tomcat/Netty nhúng; middleware pipeline ~ chuỗi `Filter` của Servlet; endpoint ~ `@RestController` method. Khác biệt lớn: ASP.NET Core **không có component scanning và auto-configuration ngầm** — bạn đăng ký service và middleware tường minh trong `Program.cs`. Xem lại [Spring Boot](../02-spring-boot/02-spring-boot.md) để so sánh.

### 2. Generic Host & `WebApplication`

`Program.cs` (minimal hosting, từ .NET 6) chia làm hai pha rõ ràng:

```csharp
var builder = WebApplication.CreateBuilder(args);   // ① Pha cấu hình
// builder.Services      → đăng ký service vào DI
// builder.Configuration → đọc/thêm nguồn cấu hình
// builder.Logging       → cấu hình logging
// builder.Environment   → Development/Staging/Production

var app = builder.Build();                          // ② Khóa DI container lại

// app.UseXxx()  → thêm middleware vào pipeline
// app.MapXxx()  → khai báo endpoint

app.Run();                                          // ③ Start Kestrel, chặn tới khi tắt
```

`CreateBuilder(args)` dựng một **Generic Host** (`IHost`) với rất nhiều thứ mặc định:

| Thành phần | Mặc định |
|---|---|
| Content root | Thư mục hiện tại |
| Configuration | `appsettings.json` → `appsettings.{Env}.json` → user-secrets (chỉ Development) → biến môi trường → command line |
| Logging | Console, Debug, EventSource (+ EventLog trên Windows) |
| DI | `ServiceProvider` có sẵn; ở Development bật `ValidateScopes` + `ValidateOnBuild` |
| Web server | Kestrel; đọc URL từ `ASPNETCORE_URLS`, `--urls`, `ASPNETCORE_HTTP_PORTS`... |
| Middleware tự thêm | Developer exception page (Development), routing, endpoints |

**Tại sao gọi là "Generic" Host?** Cùng một host dùng cho cả web app lẫn worker service (`Host.CreateApplicationBuilder` — xem [Bài 11](11-background-messaging.md)). Web chỉ là một `IHostedService` chạy Kestrel. Vì thế DI, config, logging giống hệt nhau ở mọi loại ứng dụng .NET.

**Vòng đời host:**

```
Build()  →  StartAsync()                         Ctrl+C / SIGTERM
              ├─ chạy các IHostedService           │
              ├─ Kestrel bắt đầu nghe              ▼
              └─ IHostApplicationLifetime      StopAsync()
                 .ApplicationStarted               ├─ ngừng nhận request mới
                                                   ├─ chờ request đang chạy (timeout mặc định 30s)
                                                   └─ ApplicationStopped → Dispose singleton
```

> 💡 Graceful shutdown rất quan trọng khi chạy trong Kubernetes: pod nhận `SIGTERM`, host dừng nhận request mới và chờ request cũ xong. Timeout chỉnh bằng `builder.Services.Configure<HostOptions>(o => o.ShutdownTimeout = TimeSpan.FromSeconds(20))`.

### 3. Kestrel và cấu hình URL/port

Kestrel là web server cross-platform chạy **trong** process ứng dụng. Các cách đặt port (ưu tiên từ cao xuống thấp):

| Cách | Ví dụ | Ghi chú |
|---|---|---|
| Code | `builder.WebHost.UseUrls("http://*:5000")` | Ít dùng, khó đổi theo môi trường |
| Command line | `dotnet run --urls "http://localhost:5050"` | Tiện khi test |
| Biến môi trường | `ASPNETCORE_URLS=http://+:8080` | Phổ biến khi deploy |
| Biến môi trường (.NET 8+) | `ASPNETCORE_HTTP_PORTS=8080` | Image container .NET 8+ mặc định port **8080** |
| `launchSettings.json` | `"applicationUrl": "https://localhost:7xxx;http://localhost:5xxx"` | **Chỉ dùng khi chạy local** bằng `dotnet run`/IDE, không được deploy |

```
Production thường gặp:

Internet ──HTTPS──► Load balancer / Nginx / Ingress ──HTTP──► Kestrel :8080 (container)
                    (TLS termination)
```

Khi đứng sau reverse proxy, cần `app.UseForwardedHeaders()` để ASP.NET Core biết scheme/IP gốc của client (sẽ gặp lại ở [Bài 16](16-deploy-cloud.md)).

### 4. Middleware pipeline

**Middleware** là một đoạn code nhận `HttpContext`, làm gì đó, rồi (tùy chọn) gọi middleware tiếp theo. Pipeline là chuỗi lồng nhau như củ hành:

```
Request ──► ┌ ExceptionHandler ───────────────────────────────────┐
            │  ┌ HttpsRedirection ──────────────────────────────┐ │
            │  │  ┌ Authentication ──────────────────────────┐  │ │
            │  │  │  ┌ Authorization ──────────────────────┐ │  │ │
            │  │  │  │        Endpoint (handler)           │ │  │ │
            │  │  │  └─────────────────────────────────────┘ │  │ │
            │  │  └──────────────────────────────────────────┘  │ │
            │  └────────────────────────────────────────────────┘ │
Response ◄─ └─────────────────────────────────────────────────────┘

Code trước `await next()` chạy lúc request đi vào; code sau chạy lúc response đi ra.
```

Ba cách viết middleware:

```csharp
// 1. Inline với app.Use — có thể gọi next
app.Use(async (context, next) =>
{
    var start = TimeProvider.System.GetTimestamp();
    await next(context);                                       // chuyển cho middleware sau
    var elapsed = TimeProvider.System.GetElapsedTime(start);
    app.Logger.LogInformation("{Method} {Path} → {Status} trong {Elapsed} ms",
        context.Request.Method, context.Request.Path,
        context.Response.StatusCode, elapsed.TotalMilliseconds);
});

// 2. app.Run — middleware cuối (terminal), KHÔNG gọi next
app.Run(async context => await context.Response.WriteAsync("Hello"));

// 3. Class middleware — tái sử dụng, inject được service
public sealed class RequestTimingMiddleware(RequestDelegate next, ILogger<RequestTimingMiddleware> logger)
{
    public async Task InvokeAsync(HttpContext context)
    {
        var start = TimeProvider.System.GetTimestamp();
        await next(context);
        logger.LogInformation("{Path} xong sau {Ms} ms",
            context.Request.Path, TimeProvider.System.GetElapsedTime(start).TotalMilliseconds);
    }
}
// Đăng ký: app.UseMiddleware<RequestTimingMiddleware>();
```

> ⚠️ Class middleware theo convention được tạo **một lần** (giống singleton). Muốn dùng service Scoped (ví dụ `DbContext`), hãy khai báo nó làm tham số của `InvokeAsync(HttpContext context, AppDbContext db)` chứ không phải constructor. Chi tiết lifetime ở [Bài 2](02-dependency-injection.md).

**Short-circuit:** middleware không gọi `next` sẽ chặn pipeline và tự trả response (ví dụ static file tìm thấy file, rate limiter trả 429, authorization trả 401/403).

**Thứ tự chuẩn** (theo tài liệu Microsoft, chỉ lấy những gì Web API thường dùng):

```csharp
app.UseExceptionHandler();      // 1. bắt lỗi của mọi thứ phía sau → đặt đầu tiên
app.UseHsts();                  // 2. (production, nếu tự phục vụ HTTPS)
app.UseHttpsRedirection();      // 3.
app.UseCors();                  // 4. trước auth để preflight không bị chặn
app.UseAuthentication();        // 5. ai đang gọi?
app.UseAuthorization();         // 6. có quyền không?
app.UseRateLimiter();           // 7.
app.UseOutputCache();           // 8.
app.MapBookEndpoints();         // 9. endpoint
```

`UseRouting()` và `UseEndpoints()` không cần gọi tay nữa: `WebApplication` tự thêm routing ở đầu và endpoint ở cuối pipeline.

> ☕ **So với Spring:** middleware ~ `jakarta.servlet.Filter`/`OncePerRequestFilter`, thứ tự ~ `@Order`. Ở ASP.NET Core thứ tự **chính là thứ tự dòng code** trong `Program.cs`, không cần annotation.

### 5. Configuration

Cấu hình là các cặp key/value phân cấp, gộp từ nhiều **provider**. Provider đăng ký **sau** ghi đè provider **trước**:

```
 ưu tiên thấp                                                        ưu tiên cao
┌──────────────────┐ ┌──────────────────────────┐ ┌──────────────┐ ┌──────────┐ ┌──────────────┐
│ appsettings.json │→│ appsettings.{Env}.json   │→│ user-secrets │→│ env vars │→│ command line │
└──────────────────┘ └──────────────────────────┘ │ (Development)│ └──────────┘ └──────────────┘
                                                  └──────────────┘
```

```json
// appsettings.json
{
  "ConnectionStrings": { "Bookstore": "Host=localhost;Database=bookstore;Username=app" },
  "Bookstore": { "StoreName": "Bookstore Việt", "DefaultPageSize": 20 }
}
```

```csharp
string? name  = builder.Configuration["Bookstore:StoreName"];          // ":" phân cấp
int pageSize  = builder.Configuration.GetValue<int>("Bookstore:DefaultPageSize");
string? conn  = builder.Configuration.GetConnectionString("Bookstore"); // = ConnectionStrings:Bookstore
```

| Nguồn | Cú pháp key | Ví dụ |
|---|---|---|
| JSON | lồng object | `{ "Bookstore": { "StoreName": "..." } }` |
| Biến môi trường | `__` (hai gạch dưới) thay `:` | `Bookstore__StoreName=Shop A` |
| Command line | `--key=value` | `dotnet run --Bookstore:StoreName="Shop B"` |
| Mảng | chỉ số | `Bookstore__AllowedOrigins__0=https://a.com` |

**Environment** lấy từ biến `ASPNETCORE_ENVIRONMENT` (hoặc `DOTNET_ENVIRONMENT`). Giá trị chuẩn: `Development`, `Staging`, `Production`. **Không đặt gì thì mặc định là `Production`** — đây là lý do app chạy trong container thường không hiện trang lỗi chi tiết.

```csharp
if (app.Environment.IsDevelopment()) { /* OpenAPI UI, seed data... */ }
```

**User secrets** — giữ mật khẩu dev **ngoài** thư mục source:

```bash
dotnet user-secrets init                                         # thêm <UserSecretsId> vào .csproj
dotnet user-secrets set "ConnectionStrings:Bookstore" "Host=localhost;Database=bookstore;Username=app;Password=devpass"
dotnet user-secrets list
```

Secret được lưu ở `%APPDATA%\Microsoft\UserSecrets\<id>\secrets.json` (Windows) hoặc `~/.microsoft/usersecrets/<id>/secrets.json` (Linux/macOS), **không mã hóa**, chỉ được nạp khi môi trường là Development. Production dùng biến môi trường, Kubernetes Secret, Azure Key Vault... ([Bài 16](16-deploy-cloud.md)).

> ☕ **So với Spring:** `appsettings.{Env}.json` ~ `application-{profile}.yml`; `ASPNETCORE_ENVIRONMENT` ~ `spring.profiles.active`; `Bookstore__StoreName` ~ relaxed binding `BOOKSTORE_STORENAME`. Khác: .NET chỉ có **một** environment tại một thời điểm, không kích hoạt nhiều profile cùng lúc.

### 6. Options pattern

Đọc config bằng chuỗi `"Bookstore:StoreName"` rải khắp nơi thì dễ gõ sai và không có kiểu. **Options pattern** bind một section vào một class có kiểu mạnh:

```csharp
public sealed class BookstoreOptions
{
    public const string SectionName = "Bookstore";

    [Required]
    public string StoreName { get; set; } = string.Empty;

    [Range(1, 100)]
    public int DefaultPageSize { get; set; } = 20;
}

builder.Services.AddOptions<BookstoreOptions>()
    .BindConfiguration(BookstoreOptions.SectionName)   // bind section "Bookstore"
    .ValidateDataAnnotations()                         // kiểm [Required], [Range]...
    .Validate(o => o.StoreName.Length <= 100, "StoreName quá dài")  // rule tùy ý
    .ValidateOnStart();                                // fail ngay khi khởi động, không đợi lần dùng đầu
```

Inject vào nơi cần dùng — có 3 interface, khác nhau ở **lifetime** và **khả năng reload**:

| Interface | Lifetime | Đọc lại khi file config đổi? | Dùng khi |
|---|---|---|---|
| `IOptions<T>` | Singleton | ❌ (đọc một lần) | Đa số trường hợp |
| `IOptionsSnapshot<T>` | Scoped | ✅ mỗi request một bản chụp | Cần giá trị mới theo request; **không** inject được vào singleton |
| `IOptionsMonitor<T>` | Singleton | ✅ `CurrentValue` + `OnChange` | Service singleton cần giá trị mới nhất |

```csharp
app.MapGet("/store", (IOptions<BookstoreOptions> options) => options.Value.StoreName);

public sealed class PricingService(IOptionsMonitor<BookstoreOptions> monitor)
{
    public string Store => monitor.CurrentValue.StoreName;   // luôn là giá trị hiện tại
}
```

Validation fail khi khởi động cho thông báo rõ ràng:

```
Unhandled exception. Microsoft.Extensions.Options.OptionsValidationException:
DataAnnotation validation failed for 'BookstoreOptions' members:
'MaxPageSize' with the error: 'The field MaxPageSize must be between 1 and 500.'.
```

> ☕ **So với Spring:** Options pattern ~ `@ConfigurationProperties(prefix = "bookstore")` + `@Validated`. `IOptionsMonitor` gần giống `@RefreshScope` của Spring Cloud.

> 💡 **Named options:** cùng một kiểu, nhiều cấu hình (`AddOptions<SmtpOptions>("Marketing")`, đọc bằng `IOptionsMonitor<T>.Get("Marketing")`). **Source generator** `[OptionsValidator]` (.NET 8+) sinh code validate không dùng reflection, hợp với Native AOT.

## 🛠️ Áp dụng vào BookstoreApi

Mục tiêu: dọn template, thêm cấu hình `Bookstore` có kiểu mạnh và endpoint `/health` để kiểm tra app đang chạy.

**1. Xóa code mẫu** `weatherforecast` trong `Program.cs`. Giữ lại `AddOpenApi`/`MapOpenApi` (giải thích ở [Bài 3](03-web-api.md)).

**2. `appsettings.json`** — thêm section `Bookstore`:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  },
  "AllowedHosts": "*",
  "Bookstore": {
    "StoreName": "Bookstore Việt",
    "DefaultPageSize": 20,
    "MaxPageSize": 100
  }
}
```

**3. `appsettings.Development.json`** — ghi đè khi chạy local:

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Information"
    }
  },
  "Bookstore": {
    "StoreName": "Bookstore Việt (DEV)"
  }
}
```

**4. `Common/Options/BookstoreOptions.cs`** (file mới):

```csharp
using System.ComponentModel.DataAnnotations;

namespace BookstoreApi.Common.Options;

public sealed class BookstoreOptions
{
    public const string SectionName = "Bookstore";

    [Required]
    public string StoreName { get; set; } = string.Empty;

    [Range(1, 100)]
    public int DefaultPageSize { get; set; } = 20;

    [Range(1, 500)]
    public int MaxPageSize { get; set; } = 100;
}
```

**5. `Program.cs`**:

```csharp
using BookstoreApi.Common.Options;
using Microsoft.Extensions.Options;

var builder = WebApplication.CreateBuilder(args);

// ── Services ─────────────────────────────────────────────
builder.Services.AddOptions<BookstoreOptions>()
    .BindConfiguration(BookstoreOptions.SectionName)
    .ValidateDataAnnotations()
    .ValidateOnStart();

builder.Services.AddOpenApi();

var app = builder.Build();

// ── Pipeline ─────────────────────────────────────────────
if (app.Environment.IsDevelopment())
{
    app.MapOpenApi();
}

app.UseHttpsRedirection();

app.MapGet("/health", (IOptions<BookstoreOptions> options, IHostEnvironment env) =>
    TypedResults.Ok(new
    {
        Status = "Healthy",
        Store = options.Value.StoreName,
        Environment = env.EnvironmentName
    }));

app.Run();
```

> 💡 `/health` ở đây chỉ là endpoint tự viết cho bài đầu. [Bài 14](14-logging-observability.md) thay bằng **Health Checks** chuẩn (`AddHealthChecks`, kiểm tra DB, liveness/readiness).

**6. Chạy thử:**

```bash
dotnet run
curl http://localhost:5xxx/health          # port xem trong console hoặc launchSettings.json
# {"status":"Healthy","store":"Bookstore Việt (DEV)","environment":"Development"}

# Ghi đè bằng biến môi trường (PowerShell: $env:Bookstore__StoreName="Shop A")
Bookstore__StoreName="Shop A" dotnet run
# → "store":"Shop A"

# Cố tình cấu hình sai → app không khởi động được (nhờ ValidateOnStart)
Bookstore__MaxPageSize=0 dotnet run
# OptionsValidationException: ... 'The field MaxPageSize must be between 1 and 500.'
```

Thêm vào `BookstoreApi.http`:

```http
@BookstoreApi_HostAddress = http://localhost:5xxx

GET {{BookstoreApi_HostAddress}}/health
Accept: application/json
```

**Trạng thái BookstoreApi sau bài này:**

```
BookstoreApi/
├── Program.cs
├── appsettings.json / appsettings.Development.json
└── Common/
    └── Options/
        └── BookstoreOptions.cs
```

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Khắc phục |
|-----|-----------|
| Deploy lên server mà quên đặt `ASPNETCORE_ENVIRONMENT` → app chạy `Production`, dev tưởng đang ở Staging | Đặt rõ ràng trong Dockerfile/K8s manifest; log `EnvironmentName` khi khởi động |
| Commit mật khẩu vào `appsettings.json` | Dùng user-secrets khi dev, env var/secret store khi deploy; thêm secret scanning vào CI |
| Biến môi trường dùng `:` (`Bookstore:StoreName`) không chạy trên Linux | Dùng `__`: `Bookstore__StoreName` |
| `UseExceptionHandler` đặt sau endpoint/middleware khác → không bắt được lỗi | Đặt **đầu** pipeline |
| `UseAuthorization` trước `UseAuthentication` → luôn 401 | Authentication trước, Authorization sau |
| Đọc `IOptionsSnapshot<T>` trong singleton → lỗi "Cannot consume scoped service" | Dùng `IOptionsMonitor<T>` |
| Config sai nhưng app vẫn chạy, đến request đầu tiên mới nổ | `ValidateDataAnnotations()` + `ValidateOnStart()` |
| Nghĩ `launchSettings.json` áp dụng khi deploy | Nó chỉ dùng cho `dotnet run`/IDE ở máy dev |
| Gọi `builder.Services.Add...` sau `builder.Build()` | Đăng ký service **trước** `Build()`; sau đó container đã khóa |

Best practices:

- ✅ Mỗi nhóm cấu hình một class Options, có `SectionName` hằng số, validate khi khởi động.
- ✅ Không đọc `IConfiguration` trực tiếp trong service nghiệp vụ; inject `IOptions<T>`.
- ✅ Giữ `Program.cs` gọn: gom đăng ký theo feature vào extension method (`builder.Services.AddBooks()`), sẽ làm dần ở các bài sau.
- ✅ Container: lắng nghe HTTP trên port 8080, để TLS cho ingress/load balancer.
- ✅ Cấu hình graceful shutdown timeout phù hợp với thời gian xử lý request dài nhất.

## 💼 Câu hỏi phỏng vấn

**1. Generic Host là gì? `WebApplication.CreateBuilder` làm những gì?**
<details><summary>Đáp án</summary>

Generic Host (`IHost`) là đối tượng gói DI container, configuration, logging và vòng đời ứng dụng (start/stop các `IHostedService`). Dùng chung cho web app và worker. `WebApplication.CreateBuilder` tạo host với mặc định: nạp config từ appsettings → appsettings.{Env} → user-secrets (Dev) → env vars → command line; logging console/debug; Kestrel làm server; bật validate scope ở Development. `Build()` khóa DI container, `Run()` start Kestrel và chặn đến khi nhận tín hiệu tắt.
</details>

**2. Middleware là gì? Vì sao thứ tự middleware quan trọng?**
<details><summary>Đáp án</summary>

Middleware là thành phần trong pipeline xử lý `HttpContext`, có thể làm việc trước/sau khi gọi `next` hoặc short-circuit không gọi `next`. Pipeline lồng nhau theo đúng thứ tự đăng ký, nên: exception handler phải đứng đầu mới bắt được lỗi của các middleware sau; authentication phải trước authorization; CORS phải trước auth để request preflight không bị chặn.
</details>

**3. `app.Use`, `app.Run`, `app.Map` khác nhau thế nào?**
<details><summary>Đáp án</summary>

`Use` thêm middleware có thể gọi `next` (không terminal). `Run` thêm middleware terminal, không có `next`, kết thúc pipeline. `Map("/path", branch => ...)` rẽ nhánh pipeline theo path prefix (khác với `MapGet`, vốn khai báo endpoint cho routing).
</details>

**4. Thứ tự ưu tiên của các nguồn configuration mặc định?**
<details><summary>Đáp án</summary>

Từ thấp đến cao: `appsettings.json` → `appsettings.{Environment}.json` → user secrets (chỉ khi Development) → biến môi trường → command line arguments. Nguồn thêm sau ghi đè nguồn thêm trước. Có thể thêm provider khác (Azure Key Vault, AWS Parameter Store...) và vị trí thêm quyết định độ ưu tiên.
</details>

**5. `IOptions`, `IOptionsSnapshot`, `IOptionsMonitor` khác nhau?**
<details><summary>Đáp án</summary>

`IOptions<T>`: singleton, tính một lần, không reload. `IOptionsSnapshot<T>`: scoped, tính lại mỗi request (thấy thay đổi config), không dùng được trong singleton. `IOptionsMonitor<T>`: singleton, `CurrentValue` luôn mới nhất, có `OnChange` callback, hỗ trợ named options. Cả ba đều hỗ trợ validation; `ValidateOnStart()` giúp phát hiện cấu hình sai ngay khi khởi động.
</details>

**6. Kestrel là gì? Có cần IIS/Nginx không?**
<details><summary>Đáp án</summary>

Kestrel là web server cross-platform chạy trong process ứng dụng, đủ mạnh để phục vụ trực tiếp Internet. Tuy nhiên thực tế thường đặt sau reverse proxy/load balancer (Nginx, IIS, YARP, cloud LB, K8s ingress) để TLS termination, cân bằng tải, nhiều app chung port 443... Khi đó cần `UseForwardedHeaders` để lấy đúng IP/scheme của client.
</details>

**7. User secrets có an toàn cho production không?**
<details><summary>Đáp án</summary>

Không. User secrets chỉ là file JSON không mã hóa trong thư mục profile người dùng, chỉ để tránh commit secret khi dev, và mặc định chỉ nạp ở Development. Production dùng biến môi trường được inject bởi orchestrator, Kubernetes Secret, hoặc secret manager (Azure Key Vault, AWS Secrets Manager, HashiCorp Vault).
</details>

## 🏋️ Bài tập

**Cơ bản**
1. Tạo `BookstoreApi` theo bài, chạy `/health`. Đổi `StoreName` bằng 3 cách: `appsettings.Development.json`, biến môi trường, command line — xác nhận thứ tự ưu tiên.
2. Viết middleware inline log method, path, status code và thời gian xử lý mỗi request.

**Trung bình**
3. Chuyển middleware trên thành class `RequestTimingMiddleware` trong `Common/`, thêm header response `X-Elapsed-Ms`. Gợi ý: header phải set **trước** khi response bắt đầu gửi — dùng `context.Response.OnStarting(...)`.
4. Thêm `[Range]` cho `MaxPageSize` và một rule `.Validate(o => o.DefaultPageSize <= o.MaxPageSize, "...")`. Chạy với cấu hình sai, quan sát lỗi khởi động.

**Nâng cao**
5. Viết endpoint `/store` trả `StoreName` dùng lần lượt `IOptions`, `IOptionsSnapshot`, `IOptionsMonitor`. Sửa `appsettings.json` khi app đang chạy (không restart) và giải thích kết quả mỗi trường hợp.
6. Thêm middleware `CorrelationIdMiddleware`: đọc header `X-Correlation-Id` (tạo mới nếu thiếu), gắn vào response và vào logging scope (`logger.BeginScope`) để mọi log trong request đều có correlation id.

## 🔗 Tài liệu tham khảo

- [ASP.NET Core fundamentals overview](https://learn.microsoft.com/aspnet/core/fundamentals/)
- [.NET Generic Host in ASP.NET Core](https://learn.microsoft.com/aspnet/core/fundamentals/host/generic-host)
- [Kestrel web server in ASP.NET Core](https://learn.microsoft.com/aspnet/core/fundamentals/servers/kestrel)
- [ASP.NET Core Middleware](https://learn.microsoft.com/aspnet/core/fundamentals/middleware/)
- [Configuration in ASP.NET Core](https://learn.microsoft.com/aspnet/core/fundamentals/configuration/)
- [Safe storage of app secrets in development](https://learn.microsoft.com/aspnet/core/security/app-secrets)
- [Options pattern in ASP.NET Core](https://learn.microsoft.com/aspnet/core/fundamentals/configuration/options)
- [Use multiple environments in ASP.NET Core](https://learn.microsoft.com/aspnet/core/fundamentals/environments)
