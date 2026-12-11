# Bài 11: Background Jobs & Messaging

> Giai đoạn C#-2: ASP.NET Core Backend · [← Bài trước](10-httpclient-resilience.md) · [Roadmap](ROADMAP.md) · [Bài sau →](12-files-email.md)

> **Project xuyên suốt – BookstoreApi:** sau khi khách đặt hàng, API phải gửi email xác nhận. Gửi email ngay trong request làm response chậm và lỗi SMTP làm hỏng cả đơn hàng. Bài này tách việc đó ra **sự kiện `OrderPlaced`**: đầu tiên xử lý bằng hàng đợi in-process (`Channel<T>` + `BackgroundService`), sau đó đưa qua **RabbitMQ**, rồi làm cho nó tin cậy bằng **outbox pattern**. Cuối bài thêm job định kỳ hủy đơn chưa thanh toán bằng **Hangfire**.

## 🎯 Mục tiêu

- Hiểu `IHostedService` / `BackgroundService`, vòng đời và cách dùng service Scoped bên trong.
- Dựng hàng đợi in-process bằng `Channel<T>` (bounded, back-pressure).
- Publish/consume message với **RabbitMQ.Client** v7 (API async hoàn toàn): exchange, queue, ack/nack, prefetch, dead-letter.
- Hiểu vấn đề **dual write** và giải bằng **transactional outbox**.
- Biết khi nào dùng Hangfire, Quartz.NET, hay chỉ `PeriodicTimer`.

## 🧰 Chuẩn bị

**Trạng thái BookstoreApi trước bài này:** Minimal API CRUD `/api/books`, EF Core + PostgreSQL (`BookstoreDbContext`, migrations), `OrderService` đặt hàng trong transaction ([Bài 6](06-ef-core.md)), báo cáo Dapper, JWT + policy `AdminOnly`, HybridCache + rate limiting, `IShippingClient` có resilience handler ([Bài 10](10-httpclient-resilience.md)), FluentValidation, `GlobalExceptionHandler` + ProblemDetails.

Kiến thức cần: `async/await`, `CancellationToken` ([C# Bài 12](../07-csharp-core/12-async-await.md)), `Channel<T>` ([C# Bài 13](../07-csharp-core/13-concurrency.md)), DI lifetime ([Bài 2](02-dependency-injection.md)).

Chạy RabbitMQ local (có management UI ở http://localhost:15672, guest/guest):

```bash
docker run -d --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:4-management
dotnet add package RabbitMQ.Client          # v7+, MIT/Apache-2.0
```

Email thật được gửi bằng `IEmailSender` (MailKit + Mailpit) ở [Bài 12](12-files-email.md); bài này chỉ cần interface.

## 📚 Lý thuyết

### 1. Vì sao không làm mọi việc trong request?

```
 Đồng bộ (chậm, giòn)                       Bất đồng bộ (nhanh, bền)
 ───────────────────                        ────────────────────────
 POST /api/orders                           POST /api/orders
   ├─ lưu Order (20ms)                        ├─ lưu Order + event (20ms)
   ├─ gửi email SMTP (800ms) ✗ timeout?       └─ 201 Created  ← client nhận ngay
   └─ 201 Created (sau ~1s)                          │
                                                     ▼ (sau đó, ở nền)
 SMTP lỗi → trả 500 dù đơn đã lưu!          worker: gửi email, retry nếu lỗi
```

Nguyên tắc: request chỉ làm việc **bắt buộc để trả lời**; phần "có thể làm sau" (email, thông báo, tính điểm thưởng, đồng bộ sang hệ thống khác) đẩy ra nền.

### 2. `IHostedService` và `BackgroundService`

Generic Host ([Bài 1](01-aspnet-core-hosting.md)) khởi động mọi `IHostedService` khi app start và gọi `StopAsync` khi app dừng (SIGTERM, Ctrl+C). `BackgroundService` là lớp cơ sở tiện lợi: bạn chỉ override `ExecuteAsync`.

```
 app start ──► StartAsync() ──► ExecuteAsync(stoppingToken) chạy nền ...
                                          │
 SIGTERM   ──► StopAsync() ──► stoppingToken bị cancel ──► chờ ExecuteAsync kết thúc
                                          (tối đa HostOptions.ShutdownTimeout, mặc định 30s)
```

```csharp
public sealed class HeartbeatWorker(ILogger<HeartbeatWorker> logger) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        using var timer = new PeriodicTimer(TimeSpan.FromMinutes(1));
        while (await timer.WaitForNextTickAsync(stoppingToken))
        {
            logger.LogInformation("Still alive at {Time}", DateTimeOffset.UtcNow);
        }
    }
}

builder.Services.AddHostedService<HeartbeatWorker>();
```

Ba điều phải nhớ:

1. **Hosted service là Singleton.** Không inject trực tiếp `BookstoreDbContext` (Scoped) vào constructor — đó là *captive dependency* ([Bài 2](02-dependency-injection.md)). Inject `IServiceScopeFactory` và tạo scope cho mỗi đơn vị công việc.
2. **Exception không bắt trong `ExecuteAsync`** → từ .NET 6, mặc định `BackgroundServiceExceptionBehavior.StopHost`: **cả app dừng**. Bắt lỗi theo từng message.
3. **Luôn tôn trọng `stoppingToken`** để app shutdown gọn gàng (quan trọng khi chạy trong Kubernetes, pod bị kill sau `terminationGracePeriodSeconds`). Thời gian chờ chỉnh qua `HostOptions.ShutdownTimeout`.


> ☕ **So với Spring:** `@Async` + `TaskExecutor` ≈ đẩy việc vào `Channel` + `BackgroundService`; `@Scheduled` ≈ `PeriodicTimer` trong `BackgroundService` hoặc Hangfire/Quartz. Xem [Spring Bài 10](../02-spring-boot/10-async-messaging.md).

### 3. Hàng đợi in-process với `Channel<T>`

`Channel<T>` là hàng đợi producer/consumer async, thread-safe. Dùng **bounded** để có back-pressure: khi đầy, producer phải chờ thay vì làm nổ RAM.

```
  request 1 ─┐
  request 2 ─┼─► [ Channel<OrderPlaced> (capacity 1000) ] ─► OrderConfirmationWorker ─► IEmailSender
  request 3 ─┘        Writer.WriteAsync                        Reader.ReadAllAsync
```

| `BoundedChannelFullMode` | Khi đầy |
|---|---|
| `Wait` | `WriteAsync` chờ tới khi có chỗ (back-pressure) |
| `DropOldest` / `DropNewest` | Bỏ phần tử cũ nhất / mới nhất |
| `DropWrite` | Bỏ phần tử đang ghi |

**Hạn chế quan trọng:** hàng đợi nằm trong RAM của *một* process. App restart/crash → mất message; chạy 3 instance → mỗi instance một hàng đợi riêng. Đủ tốt cho việc "best effort" (gửi lại được, mất cũng không chết ai), **không đủ** cho nghiệp vụ quan trọng → cần message broker + outbox.

### 4. Message broker: RabbitMQ

```
                      routing key "order.placed"
 Publisher ──► [Exchange: bookstore.events (topic)] ──┬──► [Queue: order-confirmation-email] ──► Consumer A
                                                      └──► [Queue: loyalty-points]           ──► Consumer B
                                                                  │ nack(requeue:false)
                                                                  ▼
                                                     [DLX: bookstore.dlx] ──► [Queue: ...dlq]
```

| Khái niệm | Ý nghĩa |
|---|---|
| **Exchange** | Nơi publisher gửi message tới; định tuyến theo loại: `direct`, `topic` (wildcard `order.*`), `fanout` (broadcast), `headers` |
| **Queue** | Nơi lưu message chờ consumer; `durable: true` để sống sót khi broker restart |
| **Binding** | Luật nối exchange → queue (theo routing key) |
| **Ack / Nack** | Consumer xác nhận đã xử lý xong; chưa ack mà mất kết nối → message được giao lại |
| **Prefetch (QoS)** | Số message chưa ack tối đa broker đẩy cho một consumer |
| **Dead-letter exchange** | Nơi nhận message bị nack `requeue:false`, hết TTL, hoặc vượt giới hạn |
| **Publisher confirms** | Broker xác nhận đã nhận message — publisher biết chắc message không mất dọc đường |

**Delivery guarantee:** RabbitMQ (và hầu hết broker) cho **at-least-once**: một message có thể đến **hơn một lần** (consumer xử lý xong nhưng crash trước khi ack). Vì vậy consumer phải **idempotent** — xử lý lại cùng `MessageId` không gây hậu quả kép (lưu bảng `processed_messages`, hoặc dùng unique constraint).

> ☕ **So với Spring:** `RabbitTemplate` / `@RabbitListener` của Spring AMQP lo sẵn connection, channel, ack và retry. Với RabbitMQ.Client bạn làm tay những việc đó — dài hơn nhưng thấy rõ cơ chế.

#### RabbitMQ.Client v7 – những điểm mới

Từ v7, API **async hoàn toàn**: `CreateConnectionAsync`, `CreateChannelAsync` (thay `IModel` bằng `IChannel`), `BasicPublishAsync`, `AsyncEventingBasicConsumer.ReceivedAsync`. Code mẫu trên mạng dùng `IModel`, `CreateModel()`, `BasicPublish` là của v6 trở về trước.

Quy tắc sử dụng:

- **Connection**: đắt, tạo **một** cho cả app (Singleton), bật `AutomaticRecoveryEnabled`.
- **Channel**: rẻ hơn nhưng **không thread-safe** → không chia sẻ một channel cho nhiều thread publish cùng lúc. Consumer giữ channel riêng của nó.

### 5. MassTransit, NServiceBus, Wolverine — có nên dùng?

Thư viện cấp cao lo retry, outbox, saga, serialization, topology… chỉ bằng vài dòng cấu hình (`AddMassTransit(x => x.UsingRabbitMq(...))`, rồi `publishEndpoint.Publish(evt)`). Tuy nhiên:

- **MassTransit v9+ chuyển sang license thương mại** (v8 vẫn Apache-2.0 nhưng chỉ còn được bảo trì trong thời gian giới hạn). Kiểm tra license trước khi đưa vào dự án mới.
- **NServiceBus** thương mại từ đầu. **Wolverine** (MIT) là lựa chọn mã nguồn mở đáng xem.

Bài này dạy **RabbitMQ.Client** trực tiếp để hiểu cơ chế; khi đã hiểu, chọn framework là quyết định kinh doanh/kiến trúc, không phải kỹ thuật.


### 6. Dual write và Transactional Outbox

Nếu `OrderService` làm `SaveChanges()` rồi `PublishAsync()`:

```
 SaveChanges ✓ ──► Publish ✗ (broker down)   → đơn có, email không bao giờ gửi
 Publish ✓   ──► SaveChanges ✗ (rollback)    → email "đặt hàng thành công" cho đơn không tồn tại
```

Hai hệ thống (DB và broker) không chung transaction → **dual write problem**. Giải pháp: **outbox** — ghi event vào **cùng database, cùng transaction** với dữ liệu nghiệp vụ; một worker riêng (relay) đọc bảng outbox và publish.

```
 ┌──────────── 1 transaction ────────────┐
 │ INSERT orders ...                     │
 │ INSERT outbox_messages (OrderPlaced)  │──► COMMIT
 └───────────────────────────────────────┘
                     │
   OutboxRelayWorker (mỗi 2s): SELECT ... WHERE ProcessedAt IS NULL FOR UPDATE SKIP LOCKED
                     │ publish (confirm) ──► RabbitMQ
                     └ UPDATE ProcessedAt = now()
```

- Đảm bảo: event **được publish ít nhất một lần** nếu transaction commit. Có thể publish trùng (relay crash sau publish, trước update) → consumer idempotent dùng `MessageId = OutboxMessage.Id`.
- `FOR UPDATE SKIP LOCKED` (PostgreSQL) cho phép nhiều instance chạy relay mà không lấy trùng batch.
- Phương án khác: **CDC** (Debezium đọc WAL của Postgres) — không cần polling, nhưng thêm hạ tầng.

### 7. Scheduled job: PeriodicTimer, Hangfire, Quartz.NET

| | `PeriodicTimer` trong `BackgroundService` | **Hangfire** | **Quartz.NET** |
|---|---|---|---|
| Lưu trạng thái | Không | DB (SQL Server, Postgres, Redis…) | RAM hoặc DB (ADO.NET JobStore) |
| Chạy nhiều instance | Mỗi instance đều chạy (cần lock tự làm) | Tự phân phối, một job chạy một lần | Clustering khi dùng JobStore DB |
| Retry, lịch sử, dashboard | Tự làm | Có sẵn (dashboard `/hangfire`) | Không có dashboard chính thức |
| Fire-and-forget / delayed job | Không | Có (`BackgroundJob.Enqueue`, `Schedule`) | Có (trigger) |
| License | — | Core LGPL-3.0 (dùng thương mại được); Hangfire **Pro** trả phí | Apache-2.0 |

Gợi ý: việc nhỏ, idempotent, chạy ở mọi instance cũng không sao → `PeriodicTimer`. Cần chạy đúng một lần trên cluster, retry, xem lịch sử → Hangfire hoặc Quartz. Trên Kubernetes còn có `CronJob` ([K8s Bài 10](../04-kubernetes/10-job-cronjob-daemonset.md)).

## 🛠️ Áp dụng vào BookstoreApi

| File | Thay đổi |
|---|---|
| `Features/Orders/OrderPlaced.cs` | **Mới** – record event |
| `Features/Orders/OrderPlacedHandler.cs` | **Mới** – gửi email xác nhận qua `IEmailSender` |
| `Features/Orders/OrderConfirmationWorker.cs` | **Mới** – worker đọc `Channel` (phiên bản 1) |
| `Features/Orders/OrderPlacedConsumer.cs` | **Mới** – consumer RabbitMQ (phiên bản 2) |
| `Features/Orders/CancelUnpaidOrdersJob.cs` | **Mới** – job Hangfire |
| `Features/Orders/OrderService.cs` | **Sửa** – ghi `OutboxMessage` trong transaction đặt hàng |
| `Infrastructure/Messaging/*` | **Mới** – `IOrderEventPublisher`, `OrderPlacedQueue`, `RabbitMqOptions`, `RabbitMqPublisher`, `OutboxMessage`, `OutboxRelayWorker` |
| `Infrastructure/Data/BookstoreDbContext.cs` | **Sửa** – `DbSet<OutboxMessage>` + migration `AddOutbox` |
| `Program.cs`, `appsettings.json` | **Sửa** – đăng ký service, section `RabbitMq` |

### Bước 1 – Event và handler

```csharp
// Features/Orders/OrderPlaced.cs
namespace BookstoreApi.Features.Orders;

public sealed record OrderPlaced(
    Guid EventId,
    int OrderId,
    int UserId,
    string CustomerEmail,
    decimal Total,
    DateTimeOffset PlacedAt);
```

```csharp
// Features/Orders/OrderPlacedHandler.cs
using BookstoreApi.Infrastructure.Email;

namespace BookstoreApi.Features.Orders;

public sealed class OrderPlacedHandler(IEmailSender email, ILogger<OrderPlacedHandler> logger)
{
    public async Task HandleAsync(OrderPlaced evt, CancellationToken ct)
    {
        var message = new EmailMessage(
            To: evt.CustomerEmail,
            Subject: $"Bookstore: xác nhận đơn hàng #{evt.OrderId}",
            HtmlBody: $"<p>Cảm ơn bạn! Đơn <b>#{evt.OrderId}</b> trị giá {evt.Total:N0}đ đã được ghi nhận.</p>");

        await email.SendAsync(message, ct);
        logger.LogInformation("Sent confirmation email for order {OrderId}", evt.OrderId);
    }
}
```

Handler không biết message đến từ `Channel` hay RabbitMQ → test dễ ([Bài 13](13-testing.md)), đổi transport không phải sửa logic.

### Bước 2 – Phiên bản 1: `Channel<T>` + `BackgroundService`

```csharp
// Infrastructure/Messaging/IOrderEventPublisher.cs
public interface IOrderEventPublisher
{
    ValueTask PublishAsync(OrderPlaced evt, CancellationToken ct = default);
}

// Infrastructure/Messaging/OrderPlacedQueue.cs
using System.Threading.Channels;

public sealed class OrderPlacedQueue : IOrderEventPublisher
{
    private readonly Channel<OrderPlaced> _channel =
        Channel.CreateBounded<OrderPlaced>(new BoundedChannelOptions(capacity: 1_000)
        {
            FullMode = BoundedChannelFullMode.Wait, // đầy thì producer chờ (back-pressure)
            SingleReader = true,
            SingleWriter = false
        });

    public ValueTask PublishAsync(OrderPlaced evt, CancellationToken ct = default)
        => _channel.Writer.WriteAsync(evt, ct);

    public IAsyncEnumerable<OrderPlaced> ReadAllAsync(CancellationToken ct)
        => _channel.Reader.ReadAllAsync(ct);
}
```

```csharp
// Features/Orders/OrderConfirmationWorker.cs
public sealed class OrderConfirmationWorker(
    OrderPlacedQueue queue,
    IServiceScopeFactory scopeFactory,
    ILogger<OrderConfirmationWorker> logger) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        await foreach (var evt in queue.ReadAllAsync(stoppingToken))
        {
            try
            {
                // Worker là singleton → tự tạo scope cho service Scoped/Transient
                await using var scope = scopeFactory.CreateAsyncScope();
                var handler = scope.ServiceProvider.GetRequiredService<OrderPlacedHandler>();
                await handler.HandleAsync(evt, stoppingToken);
            }
            catch (Exception ex) when (ex is not OperationCanceledException)
            {
                // Một email lỗi không được làm chết cả worker (và cả app)
                logger.LogError(ex, "Failed to handle OrderPlaced {OrderId}", evt.OrderId);
            }
        }
    }
}
```

```csharp
// Program.cs
builder.Services.AddScoped<OrderPlacedHandler>();
builder.Services.AddSingleton<OrderPlacedQueue>();
builder.Services.AddSingleton<IOrderEventPublisher>(sp => sp.GetRequiredService<OrderPlacedQueue>());
builder.Services.AddHostedService<OrderConfirmationWorker>();
```

Trong `OrderService`, **sau khi commit** transaction: `await publisher.PublishAsync(new OrderPlaced(...), ct);`. Đặt hàng thử → log "Sent confirmation email" xuất hiện sau khi response đã trả về.

### Bước 3 – Phiên bản 2: RabbitMQ

```json
// appsettings.json
"RabbitMq": { "Uri": "amqp://guest:guest@localhost:5672", "Exchange": "bookstore.events" }
```

```csharp
// Program.cs
builder.Services.Configure<RabbitMqOptions>(builder.Configuration.GetSection(RabbitMqOptions.Section));
builder.Services.AddSingleton<IConnection>(sp =>
{
    var opt = sp.GetRequiredService<IOptions<RabbitMqOptions>>().Value;
    var factory = new ConnectionFactory
    {
        Uri = new Uri(opt.Uri),
        ClientProvidedName = "bookstore-api",   // hiện trong management UI
        AutomaticRecoveryEnabled = true
    };
    // Chỉ chạy một lần khi resolve lần đầu; chấp nhận block ở startup
    return factory.CreateConnectionAsync().GetAwaiter().GetResult();
});
builder.Services.AddSingleton<RabbitMqPublisher>();
builder.Services.AddHostedService<OrderPlacedConsumer>();
```

Publisher (bật **publisher confirms**: `await BasicPublishAsync` chỉ hoàn thành khi broker ack):

```csharp
// Infrastructure/Messaging/RabbitMqPublisher.cs
public sealed class RabbitMqPublisher(IConnection connection, IOptions<RabbitMqOptions> options)
{
    private readonly string _exchange = options.Value.Exchange;

    public async Task PublishAsync(string routingKey, string messageType, Guid messageId,
        ReadOnlyMemory<byte> body, CancellationToken ct = default)
    {
        // Channel không thread-safe → mở channel cho mỗi lần publish (đơn giản; tải cao thì pool lại)
        var channelOptions = new CreateChannelOptions(
            publisherConfirmationsEnabled: true,
            publisherConfirmationTrackingEnabled: true);
        await using var channel = await connection.CreateChannelAsync(channelOptions, ct);

        await channel.ExchangeDeclareAsync(_exchange, ExchangeType.Topic, durable: true, cancellationToken: ct);

        var props = new BasicProperties
        {
            ContentType = "application/json",
            DeliveryMode = DeliveryModes.Persistent,   // ghi xuống đĩa
            MessageId = messageId.ToString(),          // khóa idempotency cho consumer
            Type = messageType
        };

        await channel.BasicPublishAsync(_exchange, routingKey, mandatory: true,
            basicProperties: props, body: body, cancellationToken: ct);
    }
}
```

Consumer — ack thủ công, prefetch, lỗi thì đẩy vào DLQ:

```csharp
// Features/Orders/OrderPlacedConsumer.cs
public sealed class OrderPlacedConsumer(
    IConnection connection,
    IOptions<RabbitMqOptions> options,
    IServiceScopeFactory scopeFactory,
    ILogger<OrderPlacedConsumer> logger) : BackgroundService
{
    private const string Queue = "bookstore.order-confirmation-email";
    private const string DeadLetterExchange = "bookstore.dlx";
    private IChannel? _channel;

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        _channel = await connection.CreateChannelAsync(cancellationToken: stoppingToken);

        await _channel.ExchangeDeclareAsync(options.Value.Exchange, ExchangeType.Topic, durable: true,
            cancellationToken: stoppingToken);
        await _channel.ExchangeDeclareAsync(DeadLetterExchange, ExchangeType.Fanout, durable: true,
            cancellationToken: stoppingToken);
        await _channel.QueueDeclareAsync($"{Queue}.dlq", durable: true, exclusive: false, autoDelete: false,
            cancellationToken: stoppingToken);
        await _channel.QueueBindAsync($"{Queue}.dlq", DeadLetterExchange, routingKey: "",
            cancellationToken: stoppingToken);

        await _channel.QueueDeclareAsync(Queue, durable: true, exclusive: false, autoDelete: false,
            arguments: new Dictionary<string, object?> { ["x-dead-letter-exchange"] = DeadLetterExchange },
            cancellationToken: stoppingToken);
        await _channel.QueueBindAsync(Queue, options.Value.Exchange, routingKey: "order.placed",
            cancellationToken: stoppingToken);

        await _channel.BasicQosAsync(prefetchSize: 0, prefetchCount: 10, global: false,
            cancellationToken: stoppingToken);

        var consumer = new AsyncEventingBasicConsumer(_channel);
        consumer.ReceivedAsync += async (_, ea) =>
        {
            try
            {
                var evt = JsonSerializer.Deserialize<OrderPlaced>(ea.Body.Span)
                          ?? throw new InvalidOperationException("Empty message");

                await using var scope = scopeFactory.CreateAsyncScope();
                var handler = scope.ServiceProvider.GetRequiredService<OrderPlacedHandler>();
                await handler.HandleAsync(evt, stoppingToken);

                await _channel.BasicAckAsync(ea.DeliveryTag, multiple: false, stoppingToken);
            }
            catch (Exception ex)
            {
                logger.LogError(ex, "Failed to process message {MessageId}", ea.BasicProperties.MessageId);
                // requeue: false → sang DLQ thay vì vòng lặp lỗi vô hạn ("poison message")
                await _channel.BasicNackAsync(ea.DeliveryTag, multiple: false, requeue: false,
                    CancellationToken.None);
            }
        };

        await _channel.BasicConsumeAsync(Queue, autoAck: false, consumer, stoppingToken);

        try { await Task.Delay(Timeout.Infinite, stoppingToken); }   // giữ worker sống
        catch (OperationCanceledException) { }
    }

    public override async Task StopAsync(CancellationToken cancellationToken)
    {
        await base.StopAsync(cancellationToken);
        if (_channel is not null) await _channel.CloseAsync(cancellationToken);
    }
}
```

> Bản này nack ngay lần lỗi đầu. Production thường retry vài lần (header đếm số lần, hoặc queue "retry" có TTL quay về queue chính) rồi mới đưa vào DLQ.

### Bước 4 – Outbox

```csharp
// Infrastructure/Messaging/OutboxMessage.cs
public class OutboxMessage
{
    public Guid Id { get; set; }
    public string Type { get; set; } = "";
    public string RoutingKey { get; set; } = "";
    public string Payload { get; set; } = "";          // jsonb
    public DateTimeOffset OccurredAt { get; set; }
    public DateTimeOffset? ProcessedAt { get; set; }
    public int Attempts { get; set; }
    public string? LastError { get; set; }
}
```

```csharp
// BookstoreDbContext.OnModelCreating
modelBuilder.Entity<OutboxMessage>(e =>
{
    e.ToTable("outbox_messages");
    e.Property(x => x.Type).HasMaxLength(200);
    e.Property(x => x.Payload).HasColumnType("jsonb");
    e.HasIndex(x => x.ProcessedAt).HasFilter("\"ProcessedAt\" IS NULL");   // partial index
});
```

```bash
dotnet ef migrations add AddOutbox
dotnet ef database update
```

`OrderService` ghi event vào outbox **trong cùng transaction** (thay cho `publisher.PublishAsync` ở bước 2):

```csharp
// trong OrderService.PlaceOrderAsync, sau khi đã thêm order
await db.SaveChangesAsync(ct);                       // có order.Id

var email = await db.Users.Where(u => u.Id == userId).Select(u => u.Email).SingleAsync(ct);
var evt = new OrderPlaced(Guid.NewGuid(), order.Id, userId, email, order.Total, order.CreatedAt);

db.OutboxMessages.Add(new OutboxMessage
{
    Id = evt.EventId,
    Type = nameof(OrderPlaced),
    RoutingKey = "order.placed",
    Payload = JsonSerializer.Serialize(evt),
    OccurredAt = evt.PlacedAt
});
await db.SaveChangesAsync(ct);
await tx.CommitAsync(ct);        // Order + OutboxMessage: cùng commit hoặc cùng rollback
```

Relay worker:

```csharp
// Infrastructure/Messaging/OutboxRelayWorker.cs
public sealed class OutboxRelayWorker(
    IServiceScopeFactory scopeFactory,
    RabbitMqPublisher publisher,
    TimeProvider time,
    ILogger<OutboxRelayWorker> logger) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        using var timer = new PeriodicTimer(TimeSpan.FromSeconds(2));
        while (await timer.WaitForNextTickAsync(stoppingToken))
        {
            try { await RelayBatchAsync(stoppingToken); }
            catch (Exception ex) when (ex is not OperationCanceledException)
            {
                logger.LogError(ex, "Outbox relay batch failed");
            }
        }
    }

    private async Task RelayBatchAsync(CancellationToken ct)
    {
        await using var scope = scopeFactory.CreateAsyncScope();
        var db = scope.ServiceProvider.GetRequiredService<BookstoreDbContext>();
        await using var tx = await db.Database.BeginTransactionAsync(ct);

        var batch = await db.OutboxMessages
            .FromSql($"""
                SELECT * FROM outbox_messages
                WHERE "ProcessedAt" IS NULL AND "Attempts" < 10
                ORDER BY "OccurredAt"
                LIMIT 50
                FOR UPDATE SKIP LOCKED
                """)
            .ToListAsync(ct);

        foreach (var msg in batch)
        {
            try
            {
                await publisher.PublishAsync(msg.RoutingKey, msg.Type, msg.Id,
                    Encoding.UTF8.GetBytes(msg.Payload), ct);
                msg.ProcessedAt = time.GetUtcNow();
            }
            catch (Exception ex) when (ex is not OperationCanceledException)
            {
                msg.Attempts++;
                msg.LastError = ex.Message;
            }
        }

        await db.SaveChangesAsync(ct);
        await tx.CommitAsync(ct);
    }
}
```

```csharp
builder.Services.AddSingleton(TimeProvider.System);
builder.Services.AddHostedService<OutboxRelayWorker>();
```

Bây giờ tắt RabbitMQ (`docker stop rabbitmq`), đặt vài đơn → đơn vẫn tạo thành công, `outbox_messages` tích lũy. Bật lại → relay publish hết, email được gửi. Đó là giá trị của outbox.

Dọn dẹp: thêm job xóa bản ghi `ProcessedAt < now - 7 ngày` để bảng không phình.

### Bước 5 – Job định kỳ với Hangfire

```bash
dotnet add package Hangfire.AspNetCore
dotnet add package Hangfire.PostgreSql
```

```csharp
// Features/Orders/CancelUnpaidOrdersJob.cs
public sealed class CancelUnpaidOrdersJob(BookstoreDbContext db, TimeProvider time,
    ILogger<CancelUnpaidOrdersJob> logger)
{
    public async Task RunAsync(CancellationToken ct)
    {
        var cutoff = time.GetUtcNow().AddHours(-24);
        var cancelled = await db.Orders
            .Where(o => o.Status == OrderStatus.Pending && o.CreatedAt < cutoff)
            .ExecuteUpdateAsync(s => s.SetProperty(o => o.Status, OrderStatus.Cancelled), ct);
        logger.LogInformation("Cancelled {Count} unpaid orders", cancelled);
    }
}
```

```csharp
// Program.cs
builder.Services.AddHangfire(cfg => cfg
    .UseSimpleAssemblyNameTypeSerializer()
    .UseRecommendedSerializerSettings()
    .UsePostgreSqlStorage(o => o.UseNpgsqlConnection(connectionString)));
builder.Services.AddHangfireServer();
builder.Services.AddScoped<CancelUnpaidOrdersJob>();

var app = builder.Build();
// Dashboard mặc định chỉ cho truy cập từ localhost; production cần IDashboardAuthorizationFilter
app.UseHangfireDashboard("/hangfire");

app.Services.GetRequiredService<IRecurringJobManager>().AddOrUpdate<CancelUnpaidOrdersJob>(
    "cancel-unpaid-orders", job => job.RunAsync(CancellationToken.None), Cron.Hourly());
```

Hangfire truyền `CancellationToken` thật vào job khi server shutdown (nó thay thế `CancellationToken.None` trong biểu thức). Hangfire tự tạo scope DI cho mỗi lần chạy job.

## ⚠️ Lỗi thường gặp & Best practices

- **Inject `DbContext` vào constructor của `BackgroundService`** → captive dependency, DbContext sống mãi, lỗi concurrency. Dùng `IServiceScopeFactory`.
- **Không bắt exception trong vòng lặp worker** → một message lỗi làm sập cả app (`StopHost`).
- **Fire-and-forget `Task.Run(...)` trong endpoint** → không ai theo dõi, exception biến mất, bị cắt ngang khi shutdown, `HttpContext`/DbContext đã dispose. Dùng `Channel` + worker.
- **`Channel` unbounded** cho dữ liệu từ bên ngoài → khi consumer chậm, RAM tăng vô hạn.
- **`autoAck: true`** → message bị xóa ngay khi giao; consumer crash là mất.
- **`requeue: true` cho mọi lỗi** → poison message quay vòng vô hạn, đốt CPU. Dùng DLQ.
- **Chia sẻ một `IChannel` giữa nhiều thread publish** → lỗi frame lẫn lộn. Connection chia sẻ được; channel thì không.
- **Publish trước khi commit** (hoặc publish sau commit mà không có outbox) → dual write.
- **Consumer không idempotent** → khách nhận 2 email, bị trừ tiền 2 lần. Dùng `MessageId` + bảng `processed_messages`.
- Best practice: event mang **đủ dữ liệu** cho consumer (email, total) để consumer không phải gọi ngược về API; đặt tên event ở thì quá khứ (`OrderPlaced`, không phải `PlaceOrder`).
- Best practice: version hóa payload (thêm field mới thì optional), vì producer và consumer deploy độc lập.

## 💼 Câu hỏi phỏng vấn

1. `IHostedService` và `BackgroundService` khác nhau thế nào? Điều gì xảy ra khi `ExecuteAsync` ném exception?
<details><summary>Đáp án</summary>

`IHostedService` là interface với `StartAsync`/`StopAsync`. `BackgroundService` là lớp trừu tượng cài sẵn hai method đó và gọi `ExecuteAsync(stoppingToken)` chạy nền; `StopAsync` cancel token và chờ `ExecuteAsync` xong. Từ .NET 6, exception không bắt trong `ExecuteAsync` được log và host bị dừng (`BackgroundServiceExceptionBehavior.StopHost`); có thể đổi sang `Ignore` nhưng khi đó worker chết im lặng — tốt hơn là bắt lỗi theo từng đơn vị công việc.
</details>

2. Làm sao dùng `DbContext` trong một `BackgroundService`?
<details><summary>Đáp án</summary>

Hosted service là singleton, còn `DbContext` là scoped. Inject `IServiceScopeFactory`, với mỗi message/lượt chạy gọi `CreateAsyncScope()` rồi `GetRequiredService<BookstoreDbContext>()`, dispose scope khi xong. Hoặc dùng `IDbContextFactory<T>`. Inject trực tiếp sẽ gây captive dependency (ValidateScopes bật ở Development sẽ báo lỗi ngay khi start).
</details>

3. Khi nào `Channel<T>` là đủ, khi nào cần message broker?
<details><summary>Đáp án</summary>

`Channel<T>` đủ khi việc nền chỉ trong một process, chấp nhận mất khi restart (best effort), không cần chia tải giữa các instance. Cần broker khi: không được mất message, nhiều service/instance cùng tiêu thụ, cần retry/DLQ, cần tách producer và consumer để deploy/scale độc lập.
</details>

4. At-least-once delivery là gì và hệ quả với consumer?
<details><summary>Đáp án</summary>

Broker đảm bảo message được giao ít nhất một lần, nhưng có thể giao lại (consumer xử lý xong nhưng chưa kịp ack thì mất kết nối; outbox relay publish rồi crash trước khi đánh dấu). Consumer phải idempotent: kiểm tra `MessageId` đã xử lý chưa (bảng processed messages với unique key, trong cùng transaction với side effect), hoặc thiết kế thao tác tự nhiên idempotent (`UPDATE ... SET status = 'Paid' WHERE status = 'Pending'`). "Exactly-once" thực tế là at-least-once + idempotency.
</details>

5. Dual write problem là gì? Outbox giải quyết thế nào?
<details><summary>Đáp án</summary>

Khi cần cập nhật DB và gửi message lên broker, hai thao tác không nằm trong cùng transaction nên có thể một thành công một thất bại → dữ liệu không nhất quán. Outbox ghi message vào bảng outbox trong cùng transaction DB với dữ liệu nghiệp vụ; một relay process đọc bảng và publish, đánh dấu đã gửi. Nếu commit thành công thì message chắc chắn được gửi (ít nhất một lần). Biến thể: dùng CDC (Debezium) đọc transaction log thay vì polling.
</details>

6. Prefetch count trong RabbitMQ ảnh hưởng gì?
<details><summary>Đáp án</summary>

Là số message chưa ack tối đa broker đẩy cho một consumer. Quá thấp (1) → an toàn, phân phối đều giữa consumer nhưng throughput thấp vì chờ round-trip. Quá cao → một consumer ôm nhiều message, consumer khác rảnh; nếu consumer crash, số message phải giao lại lớn; tốn RAM. Thường chọn 10–50 tùy thời gian xử lý mỗi message.
</details>

7. Hangfire, Quartz.NET và `PeriodicTimer` — chọn thế nào?
<details><summary>Đáp án</summary>

`PeriodicTimer` trong `BackgroundService`: đơn giản, không phụ thuộc, nhưng chạy trên mọi instance và không có persistence/retry/lịch sử. Hangfire: lưu job vào DB, có dashboard, retry tự động, fire-and-forget/delayed/recurring, đảm bảo recurring job chạy một lần trên cluster; core LGPL, bản Pro trả phí. Quartz.NET: lập lịch mạnh (cron, calendar, misfire policy), Apache-2.0, clustering qua JobStore DB, không dashboard chính thức. Trên Kubernetes có thể dùng CronJob chạy một container riêng.
</details>

8. Vì sao nên cẩn thận khi chọn MassTransit cho dự án mới?
<details><summary>Đáp án</summary>

MassTransit từ v9 chuyển sang license thương mại; v8 vẫn mã nguồn mở nhưng chỉ được hỗ trợ trong thời gian giới hạn. Đưa vào dự án mới cần cân nhắc chi phí license hoặc kế hoạch chuyển đổi. Các lựa chọn: tự viết trên RabbitMQ.Client (như bài này), Wolverine (MIT), hoặc dịch vụ cloud (Azure Service Bus SDK, AWS SQS SDK).
</details>

## 🏋️ Bài tập

**Cơ bản**
- Viết `HeartbeatWorker` log mỗi 30 giây, kiểm tra nó dừng ngay khi Ctrl+C (tôn trọng `stoppingToken`).
- Cài phiên bản `Channel<T>`: đặt 5 đơn liên tiếp, quan sát log worker xử lý sau khi response đã trả về.

**Trung bình**
- Chuyển sang RabbitMQ; mở management UI xem exchange, queue, binding, số message ready/unacked.
- Cho `OrderPlacedHandler` ném exception với đơn có `Total > 10_000_000` → kiểm tra message vào `...dlq`.
- Làm consumer idempotent: bảng `processed_messages(message_id PK, processed_at)`; publish trùng một message hai lần → chỉ một email.

**Nâng cao**
- Hoàn thiện outbox: tắt RabbitMQ, đặt 10 đơn, bật lại và chứng minh không mất event. Thêm job dọn outbox.
- Thêm retry có delay: queue `...retry` với `x-message-ttl = 10000` và DLX trỏ về exchange chính; sau 3 lần (đếm qua header `x-death`) mới vào DLQ.
- Chạy 2 instance API cùng lúc, chứng minh `FOR UPDATE SKIP LOCKED` không làm publish trùng batch.

## 🔗 Tài liệu tham khảo

- [Background tasks with hosted services in ASP.NET Core](https://learn.microsoft.com/aspnet/core/fundamentals/host/hosted-services)
- [Worker Services in .NET](https://learn.microsoft.com/dotnet/core/extensions/workers)
- [System.Threading.Channels](https://learn.microsoft.com/dotnet/core/extensions/channels)
- [RabbitMQ .NET client – API guide](https://www.rabbitmq.com/client-libraries/dotnet-api-guide)
- [RabbitMQ – Consumer acknowledgements and publisher confirms](https://www.rabbitmq.com/docs/confirms)
- [RabbitMQ – Dead letter exchanges](https://www.rabbitmq.com/docs/dlx)
- [Transactional outbox pattern – microservices.io](https://microservices.io/patterns/data/transactional-outbox.html)
- [Hangfire documentation](https://docs.hangfire.io/) · [Quartz.NET](https://www.quartz-scheduler.net/)
- [MassTransit](https://masstransit.io/) – đọc mục licensing trước khi dùng v9+
