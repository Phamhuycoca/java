# 🌐 ASP.NET Core Backend Roadmap

**Learn → Build → Optimize → Deploy**

> ⭐ = Must-know topic · Nền tảng: **.NET 10 (LTS)**, PostgreSQL. Nên học xong [C# Core](../07-csharp-core/ROADMAP.md) trước.

```
[1] Hosting⭐ → [2] Dependency Injection⭐ → [3] Web API → [4] Validation → [5] Error Handling⭐ → [6] EF Core⭐
                                                                                                         ↓
[11] Background & Messaging ← [10] HttpClient & Resilience⭐ ← [9] Caching & Rate Limit ← [8] Auth⭐ ← [7] Data Access nâng cao
        ↓
[12] File & Email → [13] Testing⭐ → [14] Logging & Observability → [15] Container & CI/CD⭐ → [16] Deploy to Cloud 🏆
```

> Hàng thứ 2 trong hình được vẽ từ phải sang trái nhưng thứ tự học vẫn là 7 → 11.

---

## 🛠️ Project xuyên suốt: BookstoreApi

Cả giai đoạn xây **một** Web API bán sách, tương đương `bookstore-api` bên [Spring Boot](../02-spring-boot/ROADMAP.md). Mỗi bài thêm một tính năng, có mục **"🛠️ Áp dụng vào BookstoreApi"** ghi rõ file thêm/sửa. Đầu mỗi bài có **"Trạng thái BookstoreApi trước bài này"** để đọc độc lập được.

```
BookstoreApi/
├── Program.cs
├── Features/            ← chia theo tính năng
│   ├── Books/           Book, BookDtos, IBookService, BookService, BookEndpoints
│   ├── Authors/
│   ├── Orders/          Order, OrderItem, OrderStatus, OrderService, OrderEndpoints
│   ├── Users/
│   ├── Auth/
│   └── Reports/
├── Infrastructure/      ← Data (BookstoreDbContext), Email, Shipping, Storage...
└── Common/              ← Errors, Options
```

Sau bài 16, BookstoreApi có: CRUD sách (Minimal API + OpenAPI), validation, ProblemDetails, EF Core + PostgreSQL, báo cáo bằng Dapper, đăng nhập JWT + phân quyền, cache + rate limit, gọi API phí vận chuyển có retry/circuit breaker, gửi mail xác nhận đơn qua background worker/RabbitMQ, upload ảnh bìa, unit + integration test, log/trace/metric, Docker image, pipeline CI và deploy lên cloud/Kubernetes.

---

## 1. ASP.NET Core & Hosting ⭐ → [bài học](01-aspnet-core-hosting.md)
- Generic Host, `WebApplication` builder, Kestrel
- Middleware pipeline
- Configuration (appsettings, environment, user-secrets), Options pattern

## 2. Dependency Injection ⭐ → [bài học](02-dependency-injection.md)
- `IServiceCollection`, lifetime Singleton / Scoped / Transient
- Captive dependency
- Keyed services, factory

## 3. Web API: Minimal API & Controller → [bài học](03-web-api.md)
- Routing, model binding, `TypedResults`, route group
- Minimal API vs Controller: khi nào chọn cái nào
- OpenAPI

## 4. Validation → [bài học](04-validation.md)
- DataAnnotations, FluentValidation
- Endpoint filter, trả lỗi chuẩn

## 5. Error Handling ⭐ → [bài học](05-error-handling.md)
- `IExceptionHandler`, ProblemDetails (RFC 9457)
- Status code, Result pattern ở tầng service

## 6. EF Core ⭐ → [bài học](06-ef-core.md)
- DbContext, mapping, migration, quan hệ
- Tracking vs no-tracking, **N+1**, `Include` / projection
- Transaction, concurrency token
- Liên hệ [chuyên đề Index](../05-database-index/ROADMAP.md)

## 7. Data Access nâng cao → [bài học](07-data-access-advanced.md)
- Dapper, raw SQL, compiled query
- `ExecuteUpdate` / `ExecuteDelete`, phân trang keyset

## 8. Authentication & Authorization ⭐ → [bài học](08-auth.md)
- JWT bearer, hash mật khẩu, Identity tổng quan
- Policy-based authorization, claims
- CORS

## 9. Caching & Rate Limiting → [bài học](09-caching-rate-limit.md)
- `IMemoryCache`, `IDistributedCache` / Redis, `HybridCache`
- Output caching
- Rate limiter middleware

## 10. HttpClient & Resilience ⭐ → [bài học](10-httpclient-resilience.md)
- `IHttpClientFactory`, typed client, socket exhaustion
- Retry, timeout, circuit breaker (`Microsoft.Extensions.Http.Resilience`)

## 11. Background Jobs & Messaging → [bài học](11-background-messaging.md)
- `BackgroundService`, `Channel<T>`
- RabbitMQ, outbox pattern
- Hangfire / Quartz giới thiệu

## 12. File & Email → [bài học](12-files-email.md)
- Upload / download, streaming, lưu trữ local / S3
- Gửi mail với MailKit

## 13. Testing ⭐ → [bài học](13-testing.md)
- xUnit, NSubstitute
- Integration test với `WebApplicationFactory`, Testcontainers

## 14. Logging & Observability → [bài học](14-logging-observability.md)
- `ILogger`, structured logging, Serilog
- Health checks, OpenTelemetry, .NET Aspire dashboard

## 15. Container & CI/CD ⭐ → [bài học](15-container-cicd.md)
- Dockerfile multi-stage, `dotnet publish` container
- Trimming / Native AOT
- GitHub Actions: build → test → push image

## 16. Deploy to Cloud 🏆 → [bài học](16-deploy-cloud.md)
- Azure Container Apps / App Service, Kubernetes
- Config & secret trên cloud, migration khi deploy
- Checklist production, khi nào tách Clean Architecture

---

## 🌱 Spring Boot ↔ ASP.NET Core

| Spring Boot | ASP.NET Core |
|---|---|
| `@SpringBootApplication`, auto-configuration | `WebApplication.CreateBuilder`, `Program.cs` |
| `application.yml`, `@ConfigurationProperties` | `appsettings.json`, Options pattern |
| Spring IoC, `@Component`, `@Autowired` | `IServiceCollection`, constructor injection |
| Bean scope singleton / request / prototype | Lifetime Singleton / Scoped / Transient |
| Servlet Filter | Middleware, endpoint filter |
| `@RestController` | Minimal API / Controller |
| Bean Validation | DataAnnotations / FluentValidation |
| `@ControllerAdvice` | `IExceptionHandler` + ProblemDetails |
| Spring Data JPA / Hibernate | EF Core |
| `JdbcTemplate` | Dapper |
| Spring Security | Authentication / Authorization middleware |
| Spring Cache | `HybridCache`, output caching |
| Resilience4j | `Microsoft.Extensions.Http.Resilience` (Polly) |
| `@Async`, `@Scheduled` | `BackgroundService`, Hangfire / Quartz |
| JUnit, Mockito, MockMvc | xUnit, NSubstitute, `WebApplicationFactory` |
| Actuator, Micrometer | Health checks, OpenTelemetry |

---

← Quay lại [C# Core Roadmap](../07-csharp-core/ROADMAP.md) | [README](../README.md) | Hạ tầng dùng chung: [Docker](../03-docker/ROADMAP.md) · [Kubernetes](../04-kubernetes/ROADMAP.md) · [Database Index](../05-database-index/ROADMAP.md)
