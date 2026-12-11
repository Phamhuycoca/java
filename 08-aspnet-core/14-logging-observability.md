# Bài 14: Logging & Observability

> Giai đoạn C#-2: ASP.NET Core Backend · [← Bài trước](13-testing.md) · [Roadmap](ROADMAP.md) · [Bài sau →](15-container-cicd.md)

> **Project xuyên suốt – BookstoreApi:** một request đặt hàng giờ đi qua API → PostgreSQL → outbox → RabbitMQ → worker → SMTP. Khi khách báo "không nhận được email", bạn cần lần theo được cả chuỗi đó. Bài này thêm **structured logging** với Serilog, **health checks** `/health/live` và `/health/ready`, và **OpenTelemetry** (traces, metrics, logs) gửi tới **Aspire Dashboard** qua OTLP.

## 🎯 Mục tiêu

- Dùng `ILogger<T>` đúng cách: level, category, **message template** (structured), scope, `[LoggerMessage]`.
- Cấu hình **Serilog**: bootstrap logger, đọc từ `appsettings`, JSON console, request logging, enrich.
- Hiểu **correlation** qua W3C Trace Context (`traceparent`, `TraceId`).
- Tách **liveness** và **readiness** health check.
- Gắn **OpenTelemetry**: instrumentation có sẵn + `ActivitySource`/`Meter` tự định nghĩa, xuất OTLP.
- Chạy **Aspire Dashboard** để xem trace/metric/log cục bộ; biết Aspire AppHost là gì.

## 🧰 Chuẩn bị

**Trạng thái BookstoreApi trước bài này:** API đầy đủ (CRUD sách, đặt hàng + outbox + RabbitMQ consumer, upload ảnh, email MailKit), `IShippingClient` dùng `HttpClient` có resilience, test suite ở [Bài 13](13-testing.md). Logging đang là mặc định của ASP.NET Core (console text).

```bash
dotnet add package Serilog.AspNetCore
dotnet add package Serilog.Sinks.OpenTelemetry
dotnet add package OpenTelemetry.Extensions.Hosting
dotnet add package OpenTelemetry.Exporter.OpenTelemetryProtocol
dotnet add package OpenTelemetry.Instrumentation.AspNetCore
dotnet add package OpenTelemetry.Instrumentation.Http
dotnet add package OpenTelemetry.Instrumentation.Runtime
dotnet add package Npgsql.OpenTelemetry
dotnet add package Microsoft.Extensions.Diagnostics.HealthChecks.EntityFrameworkCore

# Aspire Dashboard standalone: UI ở :18888, nhận OTLP gRPC ở :4317
docker run -d --name aspire-dashboard -p 18888:18888 -p 4317:18889 \
  -e ASPIRE_DASHBOARD_UNSECURED_ALLOW_ANONYMOUS=true \
  mcr.microsoft.com/dotnet/aspire-dashboard:latest
```

## 📚 Lý thuyết

### 1. Ba trụ cột observability

```
               ┌──────────── cùng TraceId ────────────┐
  Logs     "Order 42 placed by user 7"   (sự kiện rời rạc, chi tiết)
  Traces   POST /api/orders ─┬─ INSERT orders  (12ms)
                             ├─ INSERT outbox  (3ms)        (đường đi của 1 request
                             └─ ...                          qua nhiều thành phần)
  Metrics  http.server.request.duration p95 = 180ms; bookstore.orders.placed = 1.2k/h
                                                             (số tổng hợp theo thời gian)
```

- **Logs** trả lời "chuyện gì đã xảy ra?"; **traces** trả lời "chậm/lỗi ở đâu?"; **metrics** trả lời "hệ thống có khỏe không, xu hướng ra sao?" và dùng để alert.
- **OpenTelemetry (OTel)** là chuẩn mở (CNCF) cho cả ba: API + SDK + giao thức **OTLP**. .NET tích hợp sẵn: `Activity`/`ActivitySource` là span, `Meter` là metrics, `ILogger` là logs — OTel SDK chỉ việc thu thập và export.

> ☕ **So với Spring:** Actuator ≈ health checks; Micrometer (metrics + tracing) ≈ `System.Diagnostics.Metrics` + `Activity` + OTel SDK; Logback/MDC ≈ Serilog/`BeginScope`. Xem [Spring Bài 14](../02-spring-boot/14-logging-monitoring.md).

### 2. `ILogger<T>` và structured logging

```csharp
public class OrderService(BookstoreDbContext db, ILogger<OrderService> logger)  // category = tên class
{
    // ✅ Message template: OrderId, UserId thành field riêng, query được
    logger.LogInformation("Order {OrderId} placed by user {UserId}", order.Id, userId);

    // ❌ String interpolation: mất cấu trúc, luôn tốn chi phí format kể cả khi level bị tắt
    logger.LogInformation($"Order {order.Id} placed by user {userId}");
}
```

| Level | Dùng khi |
|---|---|
| `Trace` / `Debug` | Chi tiết để debug, tắt ở production |
| `Information` | Sự kiện nghiệp vụ bình thường (đơn tạo, email gửi) |
| `Warning` | Bất thường nhưng tự xử lý được (retry, hết hàng) |
| `Error` | Thao tác thất bại, cần chú ý |
| `Critical` | App/thành phần sắp chết (mất DB hoàn toàn) |

Cấu hình level theo category trong `appsettings.json`:

```json
"Logging": {
  "LogLevel": {
    "Default": "Information",
    "Microsoft.AspNetCore": "Warning",
    "Microsoft.EntityFrameworkCore.Database.Command": "Warning"
  }
}
```

**`[LoggerMessage]` source generator** — cách hiệu năng cao nhất (không boxing, không parse template lúc chạy), nên dùng cho log ở đường nóng:

```csharp
public static partial class OrderLog
{
    [LoggerMessage(Level = LogLevel.Information, Message = "Order {OrderId} placed by user {UserId}, total {Total}")]
    public static partial void OrderPlaced(this ILogger logger, int orderId, int userId, decimal total);

    [LoggerMessage(Level = LogLevel.Warning, Message = "Book {BookId} out of stock (requested {Requested}, available {Available})")]
    public static partial void OutOfStock(this ILogger logger, int bookId, int requested, int available);
}

// dùng: logger.OrderPlaced(order.Id, userId, order.Total);
```

**Scope** gắn thuộc tính cho mọi log trong một khối:

```csharp
using (logger.BeginScope(new Dictionary<string, object> { ["OrderId"] = evt.OrderId }))
{
    // mọi log ở đây (kể cả trong IEmailSender) đều có OrderId
}
```

**Không log dữ liệu nhạy cảm:** mật khẩu, JWT, số thẻ, toàn bộ request body. Email khách hàng → cân nhắc che bớt (GDPR/PDPL).

### 3. Serilog

`ILogger` là abstraction; provider mặc định (Console, Debug) đơn giản. **Serilog** (Apache-2.0) thay provider bằng pipeline giàu tính năng: sink (Console JSON, file, Seq, Elasticsearch, OTLP…), enricher, cấu hình từ `appsettings`, request logging gọn (một dòng/request thay vì nhiều dòng của framework).

Ứng dụng **vẫn viết code với `ILogger<T>`** — Serilog chỉ là backend, đổi được.

```
 ILogger<T> (code của bạn) ──► Serilog pipeline ──► Enrich (TraceId, UserId, App)
                                                └─► Sinks: Console (JSON) │ OTLP │ Seq
```

**Bootstrap logger** (two-stage): log được cả lỗi xảy ra *trước* khi host build xong (sai cấu hình, thiếu connection string).

### 4. Correlation: TraceId xuyên dịch vụ

ASP.NET Core tự tạo `Activity` cho mỗi request theo **W3C Trace Context**. `HttpClient` tự gửi header `traceparent` sang dịch vụ khác → cùng `TraceId`.

```
 client ──► BookstoreApi  [TraceId=4bf9…]  ── traceparent ──► Shipping API [TraceId=4bf9…]
               │ log: {"TraceId":"4bf9…","OrderId":42,…}
               └─ outbox → RabbitMQ (header traceparent nếu tự truyền) → worker
```

- Serilog (≥ 3.1) tự gắn `TraceId`/`SpanId` từ `Activity.Current` vào log event → log và trace nối với nhau.
- Message broker **không** tự truyền context: muốn trace liền mạch qua RabbitMQ, ghi `traceparent` vào header message khi publish và tạo `Activity` con khi consume (hoặc dùng instrumentation có sẵn của thư viện).
- Trả `TraceId` cho client (header hoặc trong ProblemDetails `traceId` — [Bài 5](05-error-handling.md)) để khách báo lỗi kèm mã tra cứu.

### 5. Health checks: live vs ready

| Endpoint | Câu hỏi | Kiểm tra gì | Kubernetes dùng cho |
|---|---|---|---|
| `/health/live` | Process còn sống không? | Không kiểm tra phụ thuộc ngoài | `livenessProbe` → fail thì **restart** pod |
| `/health/ready` | Nhận traffic được chưa? | DB, RabbitMQ… | `readinessProbe` → fail thì **ngừng gửi traffic** |

Sai lầm kinh điển: cho liveness kiểm tra DB → DB chập chờn 30s là Kubernetes restart toàn bộ pod, biến sự cố nhỏ thành sập hệ thống. Chi tiết probe: [K8s Bài 9](../04-kubernetes/09-probes-resources-autoscaling.md).

### 6. OpenTelemetry trong .NET

| Tín hiệu | .NET API | Instrumentation có sẵn |
|---|---|---|
| Traces | `ActivitySource.StartActivity()` | ASP.NET Core, HttpClient, Npgsql, (EF Core – bản beta) |
| Metrics | `Meter` → `Counter`, `Histogram`, `UpDownCounter`, `ObservableGauge` | ASP.NET Core (`http.server.request.duration`…), HttpClient, Runtime (GC, thread pool) |
| Logs | `ILogger` | OTel logging provider hoặc Serilog OTLP sink |

Exporter **OTLP** gửi tới bất kỳ backend nào hiểu OTLP: Aspire Dashboard (dev), OpenTelemetry Collector, Grafana (Tempo/Loki/Mimir), Jaeger, Azure Monitor, Datadog… Cấu hình bằng biến môi trường chuẩn:

```bash
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317
OTEL_SERVICE_NAME=bookstore-api
OTEL_RESOURCE_ATTRIBUTES=deployment.environment=dev
```

### 7. Aspire: dashboard và AppHost

**Aspire** (trước đây gọi là ".NET Aspire") là bộ công cụ cho phát triển ứng dụng phân tán:

- **Aspire Dashboard**: UI xem logs/traces/metrics nhận qua OTLP — chạy **độc lập** bằng Docker như phần Chuẩn bị, dùng được với bất kỳ app nào gửi OTLP.
- **AppHost**: project C# mô tả cả hệ thống (API + Postgres + RabbitMQ + Mailpit) và chạy tất cả bằng `dotnet run` (hoặc `aspire run`), tự cấp connection string, tự bật dashboard.
- **ServiceDefaults**: project chung cấu hình sẵn OTel, health checks, resilience, service discovery.

```csharp
// AppHost/AppHost.cs – chỉ để giới thiệu, BookstoreApi trong bài vẫn chạy độc lập
var builder = DistributedApplication.CreateBuilder(args);
var db = builder.AddPostgres("pg").AddDatabase("Bookstore");
var rabbit = builder.AddRabbitMQ("rabbit");
builder.AddProject<Projects.BookstoreApi>("bookstore-api")
       .WithReference(db).WaitFor(db)
       .WithReference(rabbit).WaitFor(rabbit);
builder.Build().Run();
```

Aspire hữu ích cho dev local nhiều thành phần; deploy production vẫn có thể dùng Docker/Kubernetes như [Bài 15](15-container-cicd.md), [Bài 16](16-deploy-cloud.md).

## 🛠️ Áp dụng vào BookstoreApi

| File | Thay đổi |
|---|---|
| `Program.cs` | **Sửa** – bootstrap logger, `AddSerilog`, `UseSerilogRequestLogging`, health checks, OpenTelemetry |
| `appsettings.json` | **Sửa** – section `Serilog` (thay `Logging`) |
| `Infrastructure/Observability/BookstoreMetrics.cs` | **Mới** – `Meter` + counter/histogram nghiệp vụ |
| `Infrastructure/Observability/BookstoreTracing.cs` | **Mới** – `ActivitySource` |
| `Infrastructure/Observability/RabbitMqHealthCheck.cs` | **Mới** |
| `Features/Orders/OrderLog.cs` | **Mới** – `[LoggerMessage]` |
| `Features/Orders/OrderService.cs` | **Sửa** – span `PlaceOrder`, ghi metric, log có cấu trúc |

### Bước 1 – Serilog

```csharp
// Program.cs
using Serilog;
using Serilog.Formatting.Compact;

Log.Logger = new LoggerConfiguration().WriteTo.Console().CreateBootstrapLogger();

try
{
    var builder = WebApplication.CreateBuilder(args);

    builder.Services.AddSerilog((services, lc) => lc
        .ReadFrom.Configuration(builder.Configuration)
        .ReadFrom.Services(services)
        .Enrich.FromLogContext()
        .Enrich.WithProperty("Application", "BookstoreApi")
        .WriteTo.Console(new RenderedCompactJsonFormatter())          // JSON một dòng – cho máy đọc
        .WriteTo.OpenTelemetry(o =>                                   // logs → OTLP
        {
            o.Endpoint = builder.Configuration["OTEL_EXPORTER_OTLP_ENDPOINT"] ?? "http://localhost:4317";
            o.ResourceAttributes = new Dictionary<string, object> { ["service.name"] = "bookstore-api" };
        }));

    // ... đăng ký service như các bài trước ...

    var app = builder.Build();

    app.UseSerilogRequestLogging(o =>
    {
        o.EnrichDiagnosticContext = (diag, http) =>
        {
            diag.Set("UserId", http.User.FindFirst("sub")?.Value ?? "anonymous");
            diag.Set("ClientIp", http.Connection.RemoteIpAddress?.ToString());
        };
    });
    // ... middleware, endpoint ...
    app.Run();
}
catch (Exception ex) when (ex is not HostAbortedException)   // HostAbortedException: do công cụ EF migrations
{
    Log.Fatal(ex, "BookstoreApi terminated unexpectedly");
}
finally
{
    Log.CloseAndFlush();
}

public partial class Program;
```

```json
// appsettings.json
"Serilog": {
  "MinimumLevel": {
    "Default": "Information",
    "Override": {
      "Microsoft.AspNetCore": "Warning",
      "Microsoft.EntityFrameworkCore": "Warning",
      "System.Net.Http.HttpClient": "Warning"
    }
  }
}
```

Một dòng request log trông như:

```json
{"@t":"2026-12-11T08:15:02.1Z","@m":"HTTP POST /api/orders responded 201 in 38.2 ms","RequestMethod":"POST","RequestPath":"/api/orders","StatusCode":201,"Elapsed":38.2,"UserId":"7","TraceId":"4bf92f3577b34da6a3ce929d0e0e4736","SpanId":"00f067aa0ba902b7","Application":"BookstoreApi"}
```

> Ở Development có thể dùng `.WriteTo.Console()` dạng text cho dễ đọc; production luôn JSON để Loki/Elasticsearch/CloudWatch parse được.

### Bước 2 – Health checks

```csharp
// Infrastructure/Observability/RabbitMqHealthCheck.cs
public sealed class RabbitMqHealthCheck(IConnection connection) : IHealthCheck
{
    public Task<HealthCheckResult> CheckHealthAsync(HealthCheckContext context, CancellationToken ct = default)
        => Task.FromResult(connection.IsOpen
            ? HealthCheckResult.Healthy()
            : HealthCheckResult.Unhealthy("RabbitMQ connection is closed"));
}
```

```csharp
// Program.cs
builder.Services.AddHealthChecks()
    .AddCheck("self", () => HealthCheckResult.Healthy(), tags: ["live"])
    .AddDbContextCheck<BookstoreDbContext>("postgres", tags: ["ready"])   // chạy CanConnectAsync
    .AddCheck<RabbitMqHealthCheck>("rabbitmq", tags: ["ready"]);

// ...
app.MapHealthChecks("/health/live", new HealthCheckOptions { Predicate = c => c.Tags.Contains("live") });
app.MapHealthChecks("/health/ready", new HealthCheckOptions
{
    Predicate = c => c.Tags.Contains("ready"),
    ResponseWriter = WriteHealthJsonAsync
});

static Task WriteHealthJsonAsync(HttpContext ctx, HealthReport report)
{
    ctx.Response.ContentType = "application/json";
    return ctx.Response.WriteAsJsonAsync(new
    {
        status = report.Status.ToString(),
        checks = report.Entries.Select(e => new
        {
            name = e.Key,
            status = e.Value.Status.ToString(),
            durationMs = e.Value.Duration.TotalMilliseconds,
            error = e.Value.Exception?.Message
        })
    });
}
```

Health endpoint **không** gắn `RequireAuthorization` (probe không có token) và **không** bị rate limit; đừng để lộ chi tiết lỗi nhạy cảm ra Internet — nếu cần, chỉ expose ở cổng nội bộ (`RequireHost("*:8081")`). Package cộng đồng `AspNetCore.HealthChecks.*` (Xabaril) có sẵn check cho Npgsql, RabbitMQ, Redis, S3…

### Bước 3 – OpenTelemetry

```csharp
// Program.cs
using Npgsql;                      // cho AddNpgsql() trên TracerProviderBuilder
using OpenTelemetry;
using OpenTelemetry.Metrics;
using OpenTelemetry.Resources;
using OpenTelemetry.Trace;

builder.Services.AddSingleton<BookstoreMetrics>();

builder.Services.AddOpenTelemetry()
    .ConfigureResource(r => r.AddService(
        serviceName: "bookstore-api",
        serviceVersion: typeof(Program).Assembly.GetName().Version?.ToString()))
    .WithTracing(t => t
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()            // gọi IShippingClient
        .AddNpgsql()                               // câu SQL tới PostgreSQL
        .AddSource(BookstoreTracing.SourceName))   // span tự định nghĩa
    .WithMetrics(m => m
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation()
        .AddRuntimeInstrumentation()
        .AddMeter(BookstoreMetrics.MeterName))
    .UseOtlpExporter();                            // đọc OTEL_EXPORTER_OTLP_ENDPOINT
```

> Nếu **không** dùng Serilog, gửi logs qua OTel bằng `builder.Logging.AddOpenTelemetry(o => { o.IncludeFormattedMessage = true; o.IncludeScopes = true; })` — `UseOtlpExporter()` sẽ export cả logs. Khi dùng `AddSerilog`, Serilog thay các logger provider nên hãy dùng sink `Serilog.Sinks.OpenTelemetry` như Bước 1.

Span và metric nghiệp vụ:

```csharp
// Infrastructure/Observability/BookstoreTracing.cs
public static class BookstoreTracing
{
    public const string SourceName = "BookstoreApi";
    public static readonly ActivitySource Source = new(SourceName);
}

// Infrastructure/Observability/BookstoreMetrics.cs
public sealed class BookstoreMetrics
{
    public const string MeterName = "BookstoreApi";
    private readonly Counter<long> _ordersPlaced;
    private readonly Histogram<double> _orderTotal;

    public BookstoreMetrics(IMeterFactory meterFactory)    // IMeterFactory: .NET 8+, DI-friendly
    {
        var meter = meterFactory.Create(MeterName);
        _ordersPlaced = meter.CreateCounter<long>("bookstore.orders.placed", unit: "{order}",
            description: "Số đơn hàng đặt thành công");
        _orderTotal = meter.CreateHistogram<double>("bookstore.orders.total", unit: "VND");
    }

    public void OrderPlaced(decimal total)
    {
        _ordersPlaced.Add(1);
        _orderTotal.Record((double)total);
    }
}
```

```csharp
// trong OrderService.PlaceOrderAsync
using var activity = BookstoreTracing.Source.StartActivity("PlaceOrder");   // null nếu không ai lắng nghe
activity?.SetTag("bookstore.user_id", userId);
activity?.SetTag("bookstore.items", request.Items.Count);

// ... logic đặt hàng ...

metrics.OrderPlaced(order.Total);
logger.OrderPlaced(order.Id, userId, order.Total);
```

Chạy app với Aspire Dashboard đang bật, đặt vài đơn → mở http://localhost:18888: tab **Traces** thấy `POST /api/orders` với các span SQL con và span `PlaceOrder`; **Structured logs** lọc theo `OrderId`; **Metrics** thấy `bookstore.orders.placed` và `http.server.request.duration`.

## ⚠️ Lỗi thường gặp & Best practices

- **String interpolation trong log** (`$"..."`) → mất structured field, tốn CPU cả khi level tắt. Dùng message template hoặc `[LoggerMessage]`.
- **`ILogger` mơ hồ** khi `using Serilog;` cùng `Microsoft.Extensions.Logging` → lỗi CS0104. Trong code ứng dụng chỉ dùng `ILogger<T>` của Microsoft; `using Serilog` chỉ ở `Program.cs`.
- **Log level Debug/Information cho EF Core ở production** → log mọi câu SQL, tốn tiền lưu trữ, có thể lộ dữ liệu.
- **Log PII/secret** (mật khẩu, token, body request) → vi phạm bảo mật. Có policy redaction (`Microsoft.Extensions.Compliance.Redaction`).
- **Liveness kiểm tra DB** → restart dây chuyền khi DB chập chờn.
- **Health check nặng** (query lớn) được probe gọi mỗi vài giây → tự gây tải. Giữ check nhẹ (`SELECT 1`/`CanConnect`).
- **Metric có label cardinality cao** (`user_id`, `order_id` làm tag metric) → bùng nổ số time series. ID để ở trace/log, không ở metric.
- **Quên `Log.CloseAndFlush()`** → mất log cuối khi app crash.
- Best practice: mỗi log/trace có `service.name`, `service.version`, `deployment.environment` để lọc.
- Best practice: alert dựa trên metric (error rate, p95 latency, độ dài DLQ, số outbox chưa xử lý), không dựa trên đọc log.

## 💼 Câu hỏi phỏng vấn

1. Structured logging là gì? Vì sao `LogInformation("Order {OrderId}", id)` tốt hơn `LogInformation($"Order {id}")`?
<details><summary>Đáp án</summary>

Structured logging lưu log dạng sự kiện có các field (OrderId = 42) chứ không chỉ chuỗi text, nên có thể lọc/tổng hợp (`OrderId = 42`, đếm theo `StatusCode`). Message template giữ tên placeholder làm tên field và trì hoãn việc format tới khi log thực sự được ghi; interpolation tạo chuỗi ngay (tốn allocation kể cả khi level bị tắt) và mất cấu trúc. Analyzer CA2254 cảnh báo trường hợp này.
</details>

2. `[LoggerMessage]` source generator mang lại lợi ích gì?
<details><summary>Đáp án</summary>

Sinh code ghi log tại compile time: kiểm tra `IsEnabled` trước, không boxing tham số value type, không parse template lúc runtime, không cấp phát mảng `params object[]`. Nhanh hơn đáng kể ở đường nóng, và log được định nghĩa tập trung, có kiểu tham số rõ ràng.
</details>

3. Phân biệt liveness và readiness probe. Endpoint nào nên kiểm tra database?
<details><summary>Đáp án</summary>

Liveness: process có còn hoạt động không (không deadlock, không treo); fail → orchestrator restart container. Readiness: instance có sẵn sàng nhận request không; fail → bị loại khỏi load balancer tạm thời, không restart. Database và các phụ thuộc ngoài chỉ nên nằm trong readiness; đưa vào liveness sẽ khiến mọi pod bị restart khi DB gặp sự cố, làm sự cố lan rộng.
</details>

4. OpenTelemetry là gì và .NET hỗ trợ nó như thế nào?
<details><summary>Đáp án</summary>

OTel là chuẩn mở, trung lập nhà cung cấp, cho thu thập traces, metrics, logs, với giao thức OTLP. .NET có API gốc tương thích: `System.Diagnostics.Activity`/`ActivitySource` (span), `System.Diagnostics.Metrics.Meter` (metrics), `ILogger` (logs). Thư viện (ASP.NET Core, HttpClient, Npgsql) đã phát tín hiệu qua các API đó; OTel SDK (`AddOpenTelemetry().WithTracing/WithMetrics`) đăng ký lắng nghe và export qua OTLP tới backend tùy chọn — đổi backend không phải sửa code.
</details>

5. Làm sao để log và trace của cùng một request liên kết với nhau, kể cả qua nhiều service?
<details><summary>Đáp án</summary>

Dùng W3C Trace Context: ASP.NET Core tạo/tiếp nhận `Activity` từ header `traceparent`, `HttpClient` tự truyền header sang service tiếp theo. Logger ghi `TraceId`/`SpanId` của `Activity.Current` vào mỗi log (Serilog và OTel logging làm tự động). Qua message broker phải tự gắn `traceparent` vào header message và khôi phục context khi consume. Backend (Aspire, Grafana, Jaeger) dùng TraceId để nhảy từ log sang trace.
</details>

6. Vì sao không nên dùng `user_id` làm tag cho metric?
<details><summary>Đáp án</summary>

Mỗi tổ hợp giá trị tag tạo một time series riêng. Tag có cardinality cao (user_id, order_id, URL đầy đủ) làm số series bùng nổ, tốn bộ nhớ ở SDK và backend, query chậm, tốn chi phí. Metric dùng tag có tập giá trị nhỏ (route template, status code, method); chi tiết theo từng user/đơn để ở trace hoặc log.
</details>

7. Aspire Dashboard và Aspire AppHost khác nhau thế nào?
<details><summary>Đáp án</summary>

Dashboard là UI nhận dữ liệu OTLP và hiển thị logs/traces/metrics; chạy độc lập bằng container và dùng được với bất kỳ app nào (kể cả không phải .NET). AppHost là project điều phối môi trường dev: khai báo các tài nguyên (Postgres, RabbitMQ, project API), khởi động chúng, tiêm connection string và tự mở dashboard. Có thể dùng dashboard mà không cần AppHost.
</details>

## 🏋️ Bài tập

**Cơ bản**
- Chuyển các log trong `OrderService`, `OrderPlacedHandler` sang message template/`[LoggerMessage]`; đặt `Microsoft.EntityFrameworkCore.Database.Command` = `Information` ở Development để xem SQL.
- Thêm `/health/live` và `/health/ready`; dừng container Postgres và quan sát `/health/ready` trả 503 còn `/health/live` vẫn 200.

**Trung bình**
- Chạy Aspire Dashboard, tìm trace của một request đặt hàng, xác định span SQL chậm nhất.
- Thêm metric `bookstore.outbox.pending` dạng `ObservableGauge` đếm số outbox chưa xử lý (đọc định kỳ, cache vài giây).
- Đưa `traceId` vào ProblemDetails do `GlobalExceptionHandler` trả về (nếu chưa có) và log lỗi kèm TraceId.

**Nâng cao**
- Truyền trace context qua RabbitMQ: khi publish, inject `traceparent` vào `BasicProperties.Headers` bằng `Propagators.DefaultTextMapPropagator`; khi consume, extract và `StartActivity(..., ActivityKind.Consumer, parentContext)`. Kiểm tra trace liền mạch API → worker trên dashboard.
- Tạo Aspire AppHost cho BookstoreApi + Postgres + RabbitMQ + Mailpit; chạy toàn bộ bằng một lệnh.
- Thay Aspire Dashboard bằng OpenTelemetry Collector + Grafana (Tempo, Loki, Prometheus) bằng docker compose.

## 🔗 Tài liệu tham khảo

- [Logging in .NET and ASP.NET Core](https://learn.microsoft.com/aspnet/core/fundamentals/logging/)
- [Compile-time logging source generation](https://learn.microsoft.com/dotnet/core/extensions/logger-message-generator)
- [Health checks in ASP.NET Core](https://learn.microsoft.com/aspnet/core/host-and-deploy/health-checks)
- [.NET observability with OpenTelemetry](https://learn.microsoft.com/dotnet/core/diagnostics/observability-with-otel)
- [Creating metrics (System.Diagnostics.Metrics)](https://learn.microsoft.com/dotnet/core/diagnostics/metrics-instrumentation)
- [Aspire dashboard – standalone mode](https://learn.microsoft.com/dotnet/aspire/fundamentals/dashboard/standalone)
- [Serilog.AspNetCore](https://github.com/serilog/serilog-aspnetcore) · [OpenTelemetry .NET](https://opentelemetry.io/docs/languages/dotnet/)
- [W3C Trace Context](https://www.w3.org/TR/trace-context/)
