# Thiết kế: Lộ trình C# & ASP.NET Core cho Backend Engineer

Ngày: 2026-12-11 · Thư mục đích: `07-csharp-core/` và `08-aspnet-core/`

## 1. Mục đích & lý do

Thêm vào bộ tài liệu tự học `tailieu` một lộ trình **C# từ cơ bản đến nâng cao dành cho backend engineer**. Người dùng học để **làm dự án** backend bằng .NET, nên tài liệu phải đưa người đọc từ chỗ chưa biết C# tới chỗ tự xây, kiểm thử và deploy được một Web API ASP.NET Core đạt chuẩn production.

Repo hiện là lộ trình Java Backend (Java Core → Spring Boot → Docker → Kubernetes + chuyên đề Index). Lộ trình C# **đứng độc lập** (không bắt buộc biết Java) nhưng tận dụng repo: ở chỗ C# khác Java rõ rệt có khung "So với Java" ngắn, và các bài hạ tầng link sang chuyên đề Docker/K8s/Index thay vì viết lại.

## 2. Mục tiêu / Không làm / Thất bại nếu

**Mục tiêu**
- Hai giai đoạn, **mỗi giai đoạn một thư mục riêng** (người dùng chọn):
  - `07-csharp-core/`: ngôn ngữ C# và nền tảng .NET (14 bài).
  - `08-aspnet-core/`: xây backend bằng ASP.NET Core (16 bài).
- Mỗi thư mục có `ROADMAP.md`; cập nhật `README.md` gốc.
- Giữ đúng phong cách và khung bài của các giai đoạn đã có (mục 4.3).

**Không làm**
- Không dạy desktop (WinForms/WPF/MAUI), Blazor/Razor Pages/MVC view, Unity.
- Không viết lại kiến thức Docker/Kubernetes/Index đã có: chỉ phần riêng của .NET, còn lại link sang.
- Không tạo solution `.sln` chạy được kèm theo repo; code nằm trong bài (như các giai đoạn trước).
- Không phải tài liệu "Java → C#" rút gọn: khung "So với Java" là phụ, người không biết Java bỏ qua vẫn đọc trọn.

**Thất bại nếu** (dù đủ 30 file)
- Code C# kiểu cũ (.NET Framework, không `async`, không nullable, `Startup.cs` thay vì minimal hosting, không dùng `record`/pattern matching khi tự nhiên).
- Học xong giai đoạn 2 mà không ráp được một API hoàn chỉnh: thiếu mạch xuyên suốt, các bài rời rạc.
- Bỏ qua những chỗ người làm backend .NET hay sai thật: `async void`, `.Result`/deadlock, `HttpClient` dùng sai, `DbContext` sai lifetime, N+1 trong EF Core, captive dependency.
- Khung "So với Java" lấn át nội dung chính.

## 3. Các cách tiếp cận đã cân nhắc

| Cách | Mô tả | Đánh đổi |
|---|---|---|
| **A. Hai giai đoạn như bên Java** ✅ | C# Core (~14 bài) + ASP.NET Core (~16 bài), độc lập, có khung "So với Java" | Đồng bộ cấu trúc repo, nền chắc; khối lượng lớn (~30 bài) |
| B. Một lộ trình gộp 🟢🟡🔴 | ~20 bài đan xen ngôn ngữ và framework | Ra API sớm hơn nhưng nền ngôn ngữ mỏng, khó tra cứu C# thuần |
| C. Cầu nối Java → C# | ~10 bài chỉ nói điểm khác | Gọn nhưng không "từ cơ bản", người chưa biết Java không đọc được |

**Người dùng chọn A, và yêu cầu chia folder riêng cho từng giai đoạn.**

## 4. Thiết kế

### 4.1 Cấu trúc thư mục

```
07-csharp-core/
├── ROADMAP.md
├── 01-dotnet-platform.md
├── ...
└── 14-performance-memory.md
08-aspnet-core/
├── ROADMAP.md
├── 01-aspnet-core-hosting.md
├── ...
└── 16-deploy-cloud.md
```

Đánh số `07-`/`08-` (quyết định của Claude): `06-design-patterns/` đã được giữ chỗ cho chuyên đề khác nên không dùng lại số 06.

### 4.2 Danh sách bài (đề xuất của Claude)

⭐ = bắt buộc nắm vững → bài dài, kỹ. Cột "So với Java" ghi điểm đối chiếu chính (nếu có).

**Giai đoạn `07-csharp-core/`**: *Learn • Practice • Build Better*, chia 🟢 Cơ bản (1–6) · 🟡 Trung cấp (7–11) · 🔴 Nâng cao (12–14).

| # | File | Bài | ⭐ | Nội dung chính | So với Java |
|---|---|---|:-:|---|---|
| 1 | `01-dotnet-platform.md` | .NET Platform & công cụ | | CLR, IL, JIT/AOT, GC tổng quan; SDK vs Runtime; `dotnet` CLI; project `.csproj`, NuGet; LTS/STS; IDE (VS, Rider, VS Code) | JVM/bytecode, Maven |
| 2 | `02-syntax-types.md` | Cú pháp & hệ thống kiểu | ⭐ | Top-level statements, biến, `var`, kiểu dựng sẵn, **value type vs reference type**, boxing, `const`/`readonly`, toán tử, control flow, switch expression | Không có primitive wrapper; struct |
| 3 | `03-oop.md` | OOP | ⭐ | class, **property** (auto, init, required), constructor & primary constructor, access modifier, kế thừa, `virtual`/`override`/`sealed`, abstract, interface (default method), static class, extension method, SOLID cơ bản | Property vs getter/setter; mặc định non-virtual |
| 4 | `04-struct-record-enum.md` | struct, record, enum | | `struct`/`readonly struct`, `record`/`record struct`, `with`, equality; enum & `[Flags]`; tuple | Java record, enum là class |
| 5 | `05-string-datetime.md` | String & Date/Time | | immutability, interpolation, raw string literal, `StringBuilder`, `Span` nhắc nhẹ; `DateTime` vs `DateTimeOffset` vs `DateOnly`/`TimeOnly`, `TimeProvider`, culture & format | `java.time` |
| 6 | `06-exception.md` | Exception | ⭐ | try/catch/finally, exception filter `when`, `throw;` vs `throw ex;`, custom exception, `using`/`IDisposable`, khi nào không dùng exception (Result pattern) | Không có checked exception |
| 7 | `07-collections.md` | Collections | ⭐ | Array, `List<T>`, `Dictionary`, `HashSet`, `Queue`/`Stack`, `IEnumerable`/`ICollection`/`IReadOnly*`, immutable & frozen collections, `Equals`/`GetHashCode`, `IComparer`, collection expression | Collections Framework |
| 8 | `08-generics.md` | Generics | | generic class/method, constraint (`where`), covariance/contravariance (`in`/`out`), **reified generics** | Type erasure, wildcard |
| 9 | `09-delegate-lambda-event.md` | Delegate, Lambda & Event | | `delegate`, `Func`/`Action`/`Predicate`, lambda & closure, `event`, local function | Functional interface |
| 10 | `10-linq.md` | LINQ | ⭐ | method syntax vs query syntax, deferred execution, các operator chính, `IEnumerable` vs `IQueryable` (cầu nối sang EF Core), lỗi multiple enumeration | Stream API |
| 11 | `11-nullable-pattern-matching.md` | Nullable & Pattern Matching | ⭐ | nullable reference types, `?.`, `??`, `??=`, `!`; pattern matching (type, property, list, relational), switch expression | Optional, sealed + switch |
| 12 | `12-async-await.md` | Async/Await & Task | ⭐ | `Task`/`ValueTask`, async state machine, `ConfigureAwait`, `CancellationToken`, `Task.WhenAll`, `IAsyncEnumerable`, **lỗi kinh điển**: `async void`, `.Result`/`.Wait()` deadlock, fire-and-forget | Virtual thread, CompletableFuture |
| 13 | `13-concurrency.md` | Concurrency & Parallel | | thread pool, `lock`/`Lock` (.NET 9+), `Interlocked`, `SemaphoreSlim`, concurrent collections, `Channel<T>`, `Parallel.ForEachAsync` | java.util.concurrent |
| 14 | `14-performance-memory.md` | Hiệu năng & Bộ nhớ 🏆 | | GC generations, `IDisposable` & finalizer, `Span<T>`/`Memory<T>`, `ArrayPool`, giảm allocation, BenchmarkDotNet; file I/O & `System.Text.Json` cơ bản | JVM GC tuning |

**Giai đoạn `08-aspnet-core/`**: *Learn → Build → Optimize → Deploy* (giống Spring Boot).

| # | File | Bài | ⭐ | Nội dung chính | Tương ứng Spring |
|---|---|---|:-:|---|---|
| 1 | `01-aspnet-core-hosting.md` | ASP.NET Core & Hosting | ⭐ | Generic Host, `WebApplication` builder, Kestrel, middleware pipeline, configuration (appsettings, env, user-secrets), Options pattern | Spring Boot auto-config |
| 2 | `02-dependency-injection.md` | Dependency Injection | ⭐ | `IServiceCollection`, lifetime Singleton/Scoped/Transient, **captive dependency**, keyed services, factory | Spring IoC |
| 3 | `03-web-api.md` | Web API: Minimal API & Controller | | routing, binding, `IResult`/`TypedResults`, route group, Controller vs Minimal API (khi nào chọn), OpenAPI | Spring MVC REST |
| 4 | `04-validation.md` | Validation | | DataAnnotations, FluentValidation, endpoint filter, trả lỗi chuẩn | Bean Validation |
| 5 | `05-error-handling.md` | Error Handling | ⭐ | `IExceptionHandler`, ProblemDetails (RFC 9457), status code, Result pattern ở tầng service | `@ControllerAdvice` |
| 6 | `06-ef-core.md` | EF Core | ⭐ | DbContext, entity & mapping, migration, quan hệ, tracking vs no-tracking, **N+1**, `Include`/projection, transaction, concurrency token; link chuyên đề Index | Spring Data JPA |
| 7 | `07-data-access-advanced.md` | Data Access nâng cao | | Dapper, raw SQL, compiled query, bulk update (`ExecuteUpdate`), phân trang keyset, repository có/không | JdbcTemplate |
| 8 | `08-auth.md` | Authentication & Authorization | ⭐ | JWT bearer, Identity tổng quan, policy-based authorization, claims, CORS | Spring Security |
| 9 | `09-caching-rate-limit.md` | Caching & Rate Limiting | | `IMemoryCache`, `IDistributedCache`/Redis, `HybridCache`, output caching, rate limiter middleware | Spring Cache, Bucket4j |
| 10 | `10-httpclient-resilience.md` | HttpClient & Resilience | ⭐ | `IHttpClientFactory`, typed client, socket exhaustion, Polly / `Microsoft.Extensions.Http.Resilience` (retry, timeout, circuit breaker) | RestClient, Resilience4j |
| 11 | `11-background-messaging.md` | Background Jobs & Messaging | | `BackgroundService`, `Channel` queue, Hangfire/Quartz giới thiệu, RabbitMQ/MassTransit cơ bản, outbox ý niệm | `@Async`, Spring AMQP |
| 12 | `12-files-email.md` | File & Email | | upload/download, streaming, lưu trữ (local/S3), gửi mail (MailKit) | File handling, Mail |
| 13 | `13-testing.md` | Testing | ⭐ | xUnit, assertion, NSubstitute/Moq, `WebApplicationFactory` integration test, Testcontainers | JUnit, MockMvc |
| 14 | `14-logging-observability.md` | Logging & Observability | | `ILogger`, structured logging, Serilog, health checks, OpenTelemetry (trace/metric), .NET Aspire giới thiệu | Actuator, Micrometer |
| 15 | `15-container-cicd.md` | Container & CI/CD | ⭐ | Dockerfile multi-stage cho .NET, `dotnet publish` container, trimming/AOT, GitHub Actions build/test/push; link Docker bài 3, 6, 13 | Packaging, CI/CD |
| 16 | `16-deploy-cloud.md` | Deploy to Cloud 🏆 | | Azure App Service / Container Apps, deploy lên K8s (link 04-kubernetes), config & secret trên cloud, checklist production | Deploy to Cloud |

### 4.3 Project xuyên suốt

- Giai đoạn 1: mỗi bài ví dụ độc lập, nhưng ưu tiên miền **bookstore** (sách, tác giả, đơn hàng) cho quen thuộc với phần Java.
- Giai đoạn 2: **một project xuyên suốt `BookstoreApi`**, tương đương `bookstore-api` bên Spring Boot (entity `Book`, `Author`, `Order`, `User`). Mỗi bài thêm một tính năng; mỗi bài có mục "🛠️ Áp dụng vào BookstoreApi" ghi rõ file nào thêm/sửa. Đầu mỗi bài có đoạn ngắn "Trạng thái project trước bài này" để đọc độc lập được.
- Kiến trúc project (quyết định của Claude): một project Web API, chia thư mục theo feature (`Features/Books`, `Features/Orders`…) + `Infrastructure/`; không ép Clean Architecture nhiều project. Bài 16 có mục ngắn "khi nào tách nhiều project / Clean Architecture".

### 4.4 Khung mỗi bài

Giữ khung chung của repo:

```
# Bài N: <Tên bài> ⭐

> Giai đoạn X: <C# Core | ASP.NET Core> · [← Bài trước](...) · [Roadmap](ROADMAP.md) · [Bài sau →](...)

## 🎯 Mục tiêu
## 🧰 Chuẩn bị              (bài cần trước; ở giai đoạn 2: trạng thái BookstoreApi)
## 📚 Lý thuyết             (sơ đồ ASCII, code mẫu, giải thích "tại sao")
   > ☕ **So với Java:** ... (khung blockquote ngắn, chỉ ở chỗ khác biệt đáng kể)
## 🛠️ Áp dụng vào BookstoreApi   (chỉ giai đoạn 2)
## ⚠️ Lỗi thường gặp & Best practices
## 💼 Câu hỏi phỏng vấn      (5–8 câu, đáp án trong <details>)
## 🏋️ Bài tập                (Cơ bản / Trung bình / Nâng cao)
## 🔗 Tài liệu tham khảo     (ưu tiên learn.microsoft.com)
```

### 4.5 Quy ước

- Ngôn ngữ: tiếng Việt, thuật ngữ giữ tiếng Anh (như các giai đoạn trước).
- Nền tảng: **.NET 10 (LTS), C# 14**. Tính năng mới từ C# 12 trở lên được ghi chú phiên bản (vd. "C# 12+") để người đang ở dự án .NET 8 biết dùng được hay không.
- Code: nullable bật, file-scoped namespace, minimal hosting; `async` mặc định cho I/O.
- Database: **PostgreSQL** (Npgsql) cho thống nhất với chuyên đề Index; có ghi chú SQL Server ở chỗ khác biệt.
- Độ dài: bài ⭐ khoảng 450–750 dòng; bài thường 350–500 dòng.
- Sơ đồ: ASCII (như các bài hiện có) hoặc Mermaid.
- **Kiểm tra code (quyết định của Claude):** máy hiện có .NET SDK 8. Đoạn code C# thuần ở giai đoạn 1 được trích ra và build thử trong scratchpad; đoạn dùng tính năng C# 13/14 hoặc package ASP.NET Core thì rà soát kỹ, không chạy, trừ khi có SDK 10. Không commit code đã trích.
- **Thư viện có vấn đề license (quyết định của Claude):** bài Testing dùng **NSubstitute** làm chính, Moq chỉ nhắc kèm ghi chú vụ SponsorLink. Bài Messaging dạy **RabbitMQ.Client** trực tiếp; MassTransit chỉ giới thiệu, có ghi chú bản v9+ đã chuyển sang license thương mại. Nhắc tương tự với các thư viện khác khi gặp (vd. FluentAssertions v8 thương mại → dùng assertion của xUnit hoặc Shouldly).
- Liên kết chéo: bài async ↔ Java virtual thread; EF Core ↔ chuyên đề Index; Container/Deploy ↔ Docker/K8s.

### 4.6 ROADMAP.md (mỗi thư mục một file)

Theo mẫu `01-java-core/ROADMAP.md` / `03-docker/ROADMAP.md`: tiêu đề + khẩu hiệu, chú thích ⭐, sơ đồ thứ tự học, mỗi bài một mục (link + 3–6 gạch đầu dòng). `07-csharp-core/ROADMAP.md` có thêm bảng **"Java → C# nhanh"** (khái niệm Java ↔ tương đương C#) cho người đã biết Java. `08-aspnet-core/ROADMAP.md` có bảng **"Spring Boot ↔ ASP.NET Core"** và mô tả BookstoreApi sau khi học xong.

### 4.7 README.md

- Đổi tiêu đề/giới thiệu để phản ánh repo có cả nhánh Java và .NET.
- Thêm nhánh `07-csharp-core/`, `08-aspnet-core/` vào cây thư mục.
- Thêm hai mục "Giai đoạn C#-1: C# Core" và "Giai đoạn C#-2: ASP.NET Core Backend" với bảng bài (cột Cấp độ cho C# Core, cột Must-know), và ghi chú: Docker/K8s/Index dùng chung cho cả hai nhánh.
- Mục "Cách học gợi ý": thêm môi trường .NET (SDK 10, Rider/VS/VS Code + C# Dev Kit).

## 5. Để lại cho người viết

- Nội dung chi tiết, ví dụ code, câu hỏi phỏng vấn, bài tập của từng bài.
- Gộp/tách nhẹ nội dung giữa các bài cùng giai đoạn nếu thấy tự nhiên hơn (giữ số bài và tên file).
- ASCII hay Mermaid cho từng sơ đồ.
- Commit theo bài hoặc theo nhóm bài, tùy kế hoạch.
