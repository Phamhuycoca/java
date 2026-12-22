# Bài 11: ASP.NET Core với Confluent.Kafka ⭐

> Chuyên đề: Kafka · [← Bài trước](10-spring-kafka.md) · [Roadmap](ROADMAP.md) · [Bài sau →](12-outbox-cdc-connect.md)

> **Bối cảnh:** Ba service .NET của bookstore (Inventory, Payment, Recommendation) mỗi service tự viết phần Kafka. InventoryService gọi `consumer.Consume()` ngay đầu `ExecuteAsync`, trước `await` đầu tiên: host đứng ở bước khởi động và API HTTP không lên. PaymentService tạo `IProducer` mới trong mỗi request: dưới tải, hàng nghìn kết nối tới broker và độ trễ tăng vọt. RecommendationService deserialize JSON từ producer Java bằng `JsonSerializer` mặc định (phân biệt hoa thường), mọi trường đều `null`. Cả ba không có tracing, và khi một consumer bị treo, Kubernetes vẫn thấy pod "khỏe" vì health check chỉ kiểm tra HTTP. Bài này xây bộ khung Kafka dùng chung cho ASP.NET Core: đăng ký producer/consumer vào DI, `BackgroundService` đúng cách, handler theo scope, serializer tương thích Java, health check, OpenTelemetry, và khi nào nên dùng thư viện cấp cao (KafkaFlow, MassTransit, Wolverine).

## 🎯 Mục tiêu

- Hiểu Confluent.Kafka được xây trên **librdkafka** (thư viện C): mô hình thread, các khác biệt cấu hình so với Java client.
- Đăng ký **producer singleton** vào DI với options, log handler, statistics.
- Viết **`KafkaConsumerService<T>`** dùng chung: chạy trên thread riêng, handler theo **DI scope**, `StoreOffset` sau xử lý, retry/DLT, tắt an toàn.
- Serialize JSON tương thích với producer/consumer Java; dùng Protobuf qua Schema Registry.
- **Health check** cho consumer (phát hiện treo) và producer.
- **OpenTelemetry**: span producer/consumer, truyền `traceparent` qua header; metric lag từ statistics.
- Biết các thư viện cấp cao và .NET Aspire.

## 🧰 Chuẩn bị

- .NET 10, `Confluent.Kafka`, `Confluent.SchemaRegistry.Serdes.Protobuf`, `OpenTelemetry.Extensions.Hosting`.
- Kiến thức ASP.NET Core: [ASP.NET Core bài 2: Dependency Injection](../08-aspnet-core/02-dependency-injection.md), [bài 11: Background jobs & Messaging](../08-aspnet-core/11-background-messaging.md), [bài 14: Logging & Observability](../08-aspnet-core/14-logging-observability.md).
- Producer, consumer, lỗi, schema ở bài 5–9.

---

## 📚 Lý thuyết

### 1. Confluent.Kafka và librdkafka

```
Ứng dụng .NET
  IProducer / IConsumer (Confluent.Kafka, lớp bọc .NET)
        │ P/Invoke
        ▼
  librdkafka (C, đóng gói sẵn trong package librdkafka.redist cho Windows/Linux/macOS)
    ├─ thread chính của client, thread nền cho mỗi broker (gửi/nhận mạng)
    ├─ hàng đợi nội bộ: bản ghi chờ gửi (producer), bản ghi đã fetch sẵn (consumer)
    └─ callback (delivery report, log, error, statistics, rebalance) được gọi trên thread của librdkafka
```

| Đối tượng | Thread-safe? | Vòng đời |
|---|---|---|
| `IProducer<K, V>` | ✅ | **Singleton** cho cả ứng dụng; `Flush` + `Dispose` khi tắt |
| `IConsumer<K, V>` | ❌ (chỉ một thread gọi `Consume`, `Commit`, `StoreOffset`...) | Một consumer cho một vòng lặp; `Close` + `Dispose` khi tắt |
| `IAdminClient` | ✅ | Tạo khi cần hoặc singleton |
| `CachedSchemaRegistryClient` | ✅ | Singleton |

Handler rebalance (`SetPartitionsAssignedHandler`...) chạy **bên trong** lời gọi `Consume`, trên thread của vòng lặp consumer. Delivery handler, log handler, statistics handler chạy trên thread nền của librdkafka: chỉ làm việc nhẹ.

### 2. Khác biệt cấu hình so với Java client

| Khóa | Java client | librdkafka (C#) | Hệ quả |
|---|---|---|---|
| `enable.idempotence` | `true` | `false` | Đặt `EnableIdempotence = true` ([bài 5](05-reliable-producer.md)) |
| Partitioner khi có key | murmur2 | `consistent_random` (CRC32) | Đặt `Partitioner.Murmur2Random` nếu ghi chung topic với Java ([bài 1](01-kafka-fundamentals.md)) |
| `isolation.level` | `read_uncommitted` | `read_committed` | Đặt tường minh ở cả hai ([bài 8](08-exactly-once-transactions.md)) |
| Auto commit | Commit trong `poll()` cho lô trước | Thread nền commit offset đã **store**; mặc định store ngay khi trả bản ghi | `EnableAutoOffsetStore = false` + `StoreOffset` ([bài 6](06-consumer-groups.md)) |
| `delivery.timeout.ms` | 120 s | `message.timeout.ms` = 300 s | Đặt `MessageTimeoutMs` theo SLA |
| Bộ đệm producer | `buffer.memory` (chặn `send` khi đầy) | `queue.buffering.max.*` (ném `Local_QueueFull` khi đầy) | Bắt lỗi và `Poll` để chờ ([bài 5](05-reliable-producer.md)) |
| Batch | `batch.size` 16 KB | `batch.size` 1 MB, `linger.ms` 5 | Mặc định librdkafka đã thiên về thông lượng |

### 3. `BackgroundService` và lời gọi chặn

`Consume(CancellationToken)` là lời gọi **đồng bộ, chặn thread**. Hai vấn đề:
- Ở các phiên bản trước .NET 10, phần đồng bộ của `ExecuteAsync` (trước `await` đầu tiên) chạy ngay trong `StartAsync` của host: gọi `Consume` ở đó làm **host không khởi động xong** (sự cố của InventoryService). .NET 10 đã đổi để toàn bộ `ExecuteAsync` chạy nền, nhưng vấn đề thứ hai vẫn còn.
- Vòng lặp `Consume` chiếm **một thread của thread pool** suốt đời ứng dụng. Nhiều consumer → thread pool bị chiếm dần.

Cách làm: chạy vòng lặp trên **thread riêng** bằng `Task.Factory.StartNew(..., TaskCreationOptions.LongRunning)` như [bài 6](06-consumer-groups.md). Bên trong vòng lặp vẫn được `await` (ghi DB bất đồng bộ); sau `await` đầu tiên, phần còn lại có thể chạy trên thread pool. Với vài consumer mỗi service, điều đó chấp nhận được; quan trọng là `Consume` không chặn quá trình khởi động.

### 4. Handler theo scope

`BackgroundService` là singleton, còn `DbContext` và nhiều service nghiệp vụ là **scoped**. Mỗi bản ghi nên được xử lý trong **một DI scope riêng**: tạo scope, lấy handler, xử lý, dispose scope. Nhờ vậy `DbContext` không bị dùng chung giữa các bản ghi và không phình to theo thời gian.

### 5. JSON giữa .NET và Java

| Vấn đề | Cách xử lý |
|---|---|
| Java (Jackson) mặc định ghi `camelCase`; `System.Text.Json` mặc định đọc **phân biệt hoa thường** với tên property `PascalCase` | Dùng `JsonSerializerDefaults.Web` (camelCase, không phân biệt hoa thường, đọc số từ chuỗi) |
| `BigDecimal`, `long` lớn | Tiền dùng số nguyên (đồng); tránh `double` ([bài 9](09-schema-event-design.md)) |
| Ngày giờ | ISO 8601 có offset (`OffsetDateTime` ↔ `DateTimeOffset`) |
| Header `__TypeId__` của Spring `JsonSerializer` | Bỏ qua; yêu cầu phía Java tắt type header ([bài 10](10-spring-kafka.md), mục 4) |
| Enum | Thống nhất dạng chuỗi (`JsonStringEnumConverter`) hoặc dùng Protobuf |

Với topic dùng chung giữa nhiều team, ưu tiên Protobuf + Schema Registry ([bài 9](09-schema-event-design.md)); JSON chỉ cho topic nội bộ.

### 6. Health check cho consumer

Consumer có thể "sống" (process chạy, HTTP trả 200) nhưng **không tiến triển**: vòng lặp bị treo trong một lời gọi DB, hoặc ném exception và thoát. Health check nên kiểm tra:
- **Liveness**: thời điểm vòng lặp quay lần cuối (lần cuối gọi `Consume`) không quá N phút. Treo → Kubernetes restart pod.
- **Readiness** (tùy chọn): đã được giao partition và kết nối broker bình thường.

Không đưa **lag** vào liveness: lag cao vì tải lớn không phải lý do để restart (restart chỉ làm chậm thêm). Lag là cảnh báo cho người vận hành ([bài 16](16-operations-security.md)).

### 7. Observability

| Tín hiệu | Cách lấy |
|---|---|
| Trace | Tạo `Activity` (span) cho mỗi lần gửi (`ActivityKind.Producer`) và mỗi lần xử lý (`ActivityKind.Consumer`); **inject** `traceparent` vào header khi gửi, **extract** khi nhận. Nối được với Spring Kafka (Micrometer Observation cũng dùng W3C `traceparent`) |
| Metric client | `StatisticsIntervalMs` + `SetStatisticsHandler`: librdkafka gửi JSON thống kê (độ trễ, retry, `consumer_lag` theo partition...) |
| Log | `SetLogHandler` chuyển log librdkafka sang `ILogger` |

Có các package instrumentation sẵn (ví dụ `OpenTelemetry.Instrumentation.ConfluentKafka` trong opentelemetry-dotnet-contrib, .NET Aspire `Aspire.Confluent.Kafka`); kiểm tra mức độ ổn định trước khi dùng. Bài này viết tay để thấy cơ chế.

### 8. Thư viện cấp cao

| Thư viện | Cung cấp | Lưu ý |
|---|---|---|
| **Confluent.Kafka** (bài này) | Client thuần | Tự xây retry/DLT, hosting, middleware |
| **KafkaFlow** | Middleware pipeline, serializer, retry, batch, **worker theo key** (song song mà giữ thứ tự theo key), admin dashboard | Mã nguồn mở (Farfetch); gần với Kafka |
| **MassTransit Rider** | Kafka dùng kèm bus chính (RabbitMQ/Azure Service Bus); saga, outbox | Kafka là "rider", không phải transport chính; MassTransit từ v9 dùng giấy phép thương mại ([RabbitMQ bài 11](../09-rabbitmq/11-dotnet-client-masstransit.md)) |
| **Wolverine** | Kafka transport, outbox tích hợp, handler theo convention | Mô hình lập trình riêng |
| **Dapr pub/sub** | Trừu tượng hóa broker qua sidecar | Mất nhiều tính năng đặc thù Kafka (key, partition, offset) |
| Streamiz.Kafka.Net | Port Kafka Streams sang .NET | Cộng đồng; xem [bài 14](14-kafka-streams.md) |

Bookstore chọn tự xây một bộ khung mỏng (mã ở dưới, khoảng vài trăm dòng) trên Confluent.Kafka: hiểu rõ từng hành vi, không phụ thuộc giấy phép, và thống nhất với quy ước retry/DLT của nhánh Java.

> ☕ **So với Spring:** những gì Spring Kafka cho sẵn (container, `AckMode`, `DefaultErrorHandler`, `@RetryableTopic`, observation) thì bên .NET bạn tự lắp từ Confluent.Kafka + `BackgroundService` + Polly + OpenTelemetry, hoặc dùng KafkaFlow/Wolverine.

---

## 💻 Code

### Options và đăng ký producer

```csharp
public sealed class KafkaOptions
{
    public required string BootstrapServers { get; init; }
    public required string ClientId { get; init; }
    public string? SchemaRegistryUrl { get; init; }
    public string? SaslUsername { get; init; }
    public string? SaslPassword { get; init; }
}

public static class KafkaServiceCollectionExtensions
{
    public static IServiceCollection AddBookstoreKafka(this IServiceCollection services, IConfiguration config)
    {
        services.AddOptions<KafkaOptions>().Bind(config.GetSection("Kafka")).ValidateOnStart();

        services.AddSingleton<IProducer<string, byte[]>>(sp =>
        {
            var o = sp.GetRequiredService<IOptions<KafkaOptions>>().Value;
            var log = sp.GetRequiredService<ILogger<IProducer<string, byte[]>>>();
            var metrics = sp.GetRequiredService<KafkaClientMetrics>();

            return new ProducerBuilder<string, byte[]>(new ProducerConfig
                {
                    BootstrapServers = o.BootstrapServers,
                    ClientId = o.ClientId,
                    Acks = Acks.All,
                    EnableIdempotence = true,
                    MessageTimeoutMs = 120_000,
                    LingerMs = 10,
                    CompressionType = CompressionType.Zstd,
                    Partitioner = Partitioner.Murmur2Random,
                    StatisticsIntervalMs = 30_000,
                }.WithSecurity(o))                                    // SASL/TLS khi có cấu hình (bài 16)
                .SetLogHandler((_, m) => log.Log((LogLevel)m.LevelAs(LogLevelType.MicrosoftExtensionsLogging),
                                                  "librdkafka {Facility}: {Message}", m.Facility, m.Message))
                .SetErrorHandler((_, e) => log.Log(e.IsFatal ? LogLevel.Critical : LogLevel.Warning,
                                                   "Kafka producer error {Code}: {Reason}", e.Code, e.Reason))
                .SetStatisticsHandler((_, json) => metrics.RecordProducerStatistics(json))
                .Build();
        });

        services.AddSingleton<IEventPublisher, KafkaEventPublisher>();
        services.AddSingleton<KafkaClientMetrics>();
        services.AddHostedService<ProducerFlushOnShutdown>();
        return services;
    }
}

// Flush bộ đệm khi host dừng
public sealed class ProducerFlushOnShutdown(IProducer<string, byte[]> producer) : IHostedService
{
    public Task StartAsync(CancellationToken ct) => Task.CompletedTask;
    public Task StopAsync(CancellationToken ct)
    {
        producer.Flush(TimeSpan.FromSeconds(15));
        return Task.CompletedTask;
    }
}
```

Producer làm việc với `byte[]`: phần serialize (JSON hay Protobuf) nằm ở `IEventPublisher`, nhờ vậy một producer dùng được cho mọi topic.

### Publisher có tracing

```csharp
public interface IEventPublisher
{
    Task PublishAsync<T>(string topic, string key, string eventType, T payload, string? eventId = null, CancellationToken ct = default);
}

public sealed class KafkaEventPublisher(IProducer<string, byte[]> producer, IEventSerializer serializer) : IEventPublisher
{
    internal static readonly ActivitySource Source = new("Bookstore.Kafka");

    public async Task PublishAsync<T>(string topic, string key, string eventType, T payload, string? eventId, CancellationToken ct)
    {
        eventId ??= Guid.CreateVersion7().ToString();

        using var activity = Source.StartActivity($"{topic} publish", ActivityKind.Producer);
        activity?.SetTag("messaging.system", "kafka");
        activity?.SetTag("messaging.destination.name", topic);
        activity?.SetTag("messaging.message.id", eventId);
        activity?.SetTag("messaging.kafka.message.key", key);

        var headers = new Headers
        {
            { "event-id", Encoding.UTF8.GetBytes(eventId) },
            { "event-type", Encoding.UTF8.GetBytes(eventType) },
            { "content-type", Encoding.UTF8.GetBytes(serializer.ContentType) },
        };
        // Ghi traceparent/tracestate vào header để consumer (C# hoặc Java) nối tiếp trace
        Propagators.DefaultTextMapPropagator.Inject(
            new PropagationContext(activity?.Context ?? default, Baggage.Current),
            headers, static (h, k, v) => h.Add(k, Encoding.UTF8.GetBytes(v)));

        var result = await producer.ProduceAsync(topic,
            new Message<string, byte[]> { Key = key, Value = serializer.Serialize(payload), Headers = headers }, ct);

        activity?.SetTag("messaging.destination.partition.id", result.Partition.Value.ToString());
        activity?.SetTag("messaging.kafka.offset", result.Offset.Value);
    }
}

public sealed class JsonEventSerializer : IEventSerializer
{
    // camelCase, không phân biệt hoa thường: tương thích Jackson mặc định
    private static readonly JsonSerializerOptions Options = new(JsonSerializerDefaults.Web)
    {
        Converters = { new JsonStringEnumConverter(JsonNamingPolicy.CamelCase) },
    };

    public string ContentType => "application/json";
    public byte[] Serialize<T>(T value) => JsonSerializer.SerializeToUtf8Bytes(value, Options);
    public T Deserialize<T>(ReadOnlySpan<byte> data) => JsonSerializer.Deserialize<T>(data, Options)!;
}
```

> Trong bookstore, sự kiện nghiệp vụ được ghi vào outbox chứ không gọi `PublishAsync` trực tiếp trong request ([bài 12](12-outbox-cdc-connect.md)); relay outbox dùng chính `IProducer` này.

### Consumer dùng chung: `KafkaConsumerService<T>`

```csharp
public interface IKafkaMessageHandler<in T>
{
    Task HandleAsync(T message, KafkaMessageContext context, CancellationToken ct);
}

public sealed record KafkaMessageContext(string Topic, int Partition, long Offset, string Key, string? EventId, string? EventType);

public sealed record KafkaConsumerSettings(string Topic, string GroupId, int MaxPollIntervalMs = 300_000);

public sealed class KafkaConsumerService<T>(
    KafkaConsumerSettings settings,
    IOptions<KafkaOptions> options,
    IServiceScopeFactory scopes,
    IEventSerializer serializer,
    RetryRouter router,                       // bài 7: chuyển sang retry topic / DLT
    ConsumerHeartbeat heartbeat,              // cho health check
    ILogger<KafkaConsumerService<T>> log) : BackgroundService
{
    private static readonly ActivitySource Source = KafkaEventPublisher.Source;

    protected override Task ExecuteAsync(CancellationToken stoppingToken) =>
        Task.Factory.StartNew(() => RunAsync(stoppingToken), stoppingToken,
            TaskCreationOptions.LongRunning, TaskScheduler.Default).Unwrap();

    private async Task RunAsync(CancellationToken ct)
    {
        var o = options.Value;
        using var consumer = new ConsumerBuilder<string, byte[]>(new ConsumerConfig
            {
                BootstrapServers = o.BootstrapServers,
                GroupId = settings.GroupId,
                ClientId = $"{o.ClientId}-{settings.GroupId}",
                EnableAutoCommit = true,
                EnableAutoOffsetStore = false,
                AutoOffsetReset = AutoOffsetReset.Earliest,
                IsolationLevel = IsolationLevel.ReadCommitted,
                PartitionAssignmentStrategy = PartitionAssignmentStrategy.CooperativeSticky,
                MaxPollIntervalMs = settings.MaxPollIntervalMs,
            }.WithSecurity(o))
            .SetPartitionsAssignedHandler((_, p) => log.LogInformation("{Group} assigned {Partitions}", settings.GroupId, string.Join(",", p)))
            .SetPartitionsRevokedHandler((_, p) => log.LogInformation("{Group} revoked {Partitions}", settings.GroupId, string.Join(",", p)))
            .SetErrorHandler((_, e) => log.LogWarning("Kafka consumer error {Code}: {Reason}", e.Code, e.Reason))
            .Build();

        consumer.Subscribe(settings.Topic);
        try
        {
            while (!ct.IsCancellationRequested)
            {
                heartbeat.Beat(settings.GroupId);                        // vòng lặp còn quay
                var r = consumer.Consume(TimeSpan.FromSeconds(1));
                if (r is null) continue;

                await ProcessAsync(r, ct);
                consumer.StoreOffset(r);                                  // thành công hoặc đã chuyển sang retry/DLT
            }
        }
        catch (OperationCanceledException) when (ct.IsCancellationRequested) { }
        catch (Exception ex)
        {
            log.LogCritical(ex, "Consumer {Group} crashed", settings.GroupId);
            heartbeat.MarkFailed(settings.GroupId);                      // health check báo unhealthy → pod được restart
            throw;
        }
        finally
        {
            consumer.Close();
        }
    }

    private async Task ProcessAsync(ConsumeResult<string, byte[]> r, CancellationToken ct)
    {
        var parent = Propagators.DefaultTextMapPropagator.Extract(default, r.Message.Headers,
            static (h, k) => h.TryGetLastBytes(k, out var b) ? [Encoding.UTF8.GetString(b)] : Array.Empty<string>());
        Baggage.Current = parent.Baggage;

        using var activity = Source.StartActivity($"{r.Topic} process", ActivityKind.Consumer, parent.ActivityContext);
        activity?.SetTag("messaging.system", "kafka");
        activity?.SetTag("messaging.consumer.group.name", settings.GroupId);
        activity?.SetTag("messaging.destination.partition.id", r.Partition.Value.ToString());
        activity?.SetTag("messaging.kafka.offset", r.Offset.Value);

        var context = new KafkaMessageContext(r.Topic, r.Partition.Value, r.Offset.Value, r.Message.Key,
            Header(r, "event-id"), Header(r, "event-type"));
        try
        {
            var message = serializer.Deserialize<T>(r.Message.Value);   // lỗi JSON cũng đi qua catch → DLT
            await using var scope = scopes.CreateAsyncScope();
            var handler = scope.ServiceProvider.GetRequiredService<IKafkaMessageHandler<T>>();
            await handler.HandleAsync(message, context, ct);
        }
        catch (Exception ex) when (ex is not OperationCanceledException)
        {
            activity?.SetStatus(ActivityStatusCode.Error, ex.Message);
            log.LogWarning(ex, "Handling failed {Topic}/{Partition}@{Offset}", r.Topic, r.Partition.Value, r.Offset.Value);
            await router.RouteAsync(r, ex, ct);                         // nếu bước này lỗi → exception lan ra, không StoreOffset
        }
    }

    private static string? Header(ConsumeResult<string, byte[]> r, string key) =>
        r.Message.Headers.TryGetLastBytes(key, out var b) ? Encoding.UTF8.GetString(b) : null;
}
```

Đăng ký một consumer:

```csharp
public static IServiceCollection AddKafkaConsumer<T, THandler>(this IServiceCollection services, KafkaConsumerSettings settings)
    where THandler : class, IKafkaMessageHandler<T>
{
    services.AddScoped<IKafkaMessageHandler<T>, THandler>();
    services.AddSingleton<IHostedService>(sp => ActivatorUtilities.CreateInstance<KafkaConsumerService<T>>(sp, settings));
    return services;
}
```

> Khi một service có hai consumer cùng kiểu message `T` (hiếm), dùng keyed services hoặc kiểu bọc riêng để phân biệt handler.

### Handler nghiệp vụ: InventoryService

```csharp
public sealed record OrderPlacedV1(string OrderId, string CustomerId, IReadOnlyList<OrderLineV1> Lines, long TotalVnd, DateTimeOffset PlacedAt);
public sealed record OrderLineV1(string BookId, int Quantity, long UnitPriceVnd);

public sealed class ReserveStockHandler(InventoryDb db, TimeProvider clock) : IKafkaMessageHandler<OrderPlacedV1>
{
    public async Task HandleAsync(OrderPlacedV1 evt, KafkaMessageContext ctx, CancellationToken ct)
    {
        await using var tx = await db.Database.BeginTransactionAsync(ct);

        var inserted = await db.Database.ExecuteSqlAsync($"""
            INSERT INTO processed_events (consumer_group, event_id, processed_at)
            VALUES ('inventory-service', {ctx.EventId}, now()) ON CONFLICT DO NOTHING
            """, ct);
        if (inserted == 0) return;                                    // trùng (bài 6)

        foreach (var line in evt.Lines.OrderBy(l => l.BookId))        // khóa theo thứ tự cố định, tránh deadlock
            await db.Database.ExecuteSqlAsync(
                $"UPDATE stocks SET reserved = reserved + {line.Quantity} WHERE book_id = {line.BookId}", ct);

        // Sự kiện kết quả đi qua outbox trong cùng transaction (bài 12)
        db.OutboxMessages.Add(OutboxMessage.For("inventory.stock-events", evt.OrderId, "bookstore.inventory.stock.reserved.v1",
            new StockReservedV1(evt.OrderId, clock.GetUtcNow())));
        await db.SaveChangesAsync(ct);
        await tx.CommitAsync(ct);
    }
}
```

### Program.cs

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddDbContext<InventoryDb>(o => o.UseNpgsql(builder.Configuration.GetConnectionString("Inventory")));
builder.Services.AddSingleton(TimeProvider.System);
builder.Services.AddSingleton<IEventSerializer, JsonEventSerializer>();
builder.Services.AddSingleton<ConsumerHeartbeat>();
builder.Services.AddSingleton(sp => new RetryRouter(sp.GetRequiredService<IProducer<string, byte[]>>(), group: "inventory-service"));

builder.Services
    .AddBookstoreKafka(builder.Configuration)
    .AddKafkaConsumer<OrderPlacedV1, ReserveStockHandler>(new KafkaConsumerSettings("sales.order-placed-json", "inventory-service"));

builder.Services.AddHealthChecks()
    .AddCheck<KafkaConsumerHealthCheck>("kafka-consumers", tags: ["live"])
    .AddCheck<KafkaBrokerHealthCheck>("kafka-broker", tags: ["ready"]);

builder.Services.AddOpenTelemetry()
    .WithTracing(t => t.AddSource("Bookstore.Kafka").AddAspNetCoreInstrumentation().AddNpgsql().AddOtlpExporter())
    .WithMetrics(m => m.AddMeter(KafkaClientMetrics.MeterName).AddOtlpExporter());

// Cho vòng lặp consumer thời gian hoàn tất bản ghi đang xử lý khi tắt
builder.Services.Configure<HostOptions>(o => o.ShutdownTimeout = TimeSpan.FromSeconds(30));

var app = builder.Build();
app.MapHealthChecks("/health/live", new() { Predicate = r => r.Tags.Contains("live") });
app.MapHealthChecks("/health/ready", new() { Predicate = r => r.Tags.Contains("ready") });
app.Run();
```

(`AddNpgsql()` cho tracing đến từ package `Npgsql.OpenTelemetry`. Topic `sales.order-placed-json` ở đây là ví dụ JSON; topic thật của bookstore dùng Protobuf, khi đó `IEventSerializer` gọi deserializer Protobuf.)

### Health check

```csharp
public sealed class ConsumerHeartbeat(TimeProvider clock)
{
    private readonly ConcurrentDictionary<string, (DateTimeOffset LastBeat, bool Failed)> _state = new();
    public void Beat(string group) => _state[group] = (clock.GetUtcNow(), false);
    public void MarkFailed(string group) => _state[group] = (clock.GetUtcNow(), true);
    public IReadOnlyDictionary<string, (DateTimeOffset LastBeat, bool Failed)> Snapshot() => _state;
}

public sealed class KafkaConsumerHealthCheck(ConsumerHeartbeat heartbeat, TimeProvider clock) : IHealthCheck
{
    private static readonly TimeSpan MaxSilence = TimeSpan.FromMinutes(6);   // > MaxPollIntervalMs

    public Task<HealthCheckResult> CheckHealthAsync(HealthCheckContext context, CancellationToken ct = default)
    {
        var now = clock.GetUtcNow();
        var bad = heartbeat.Snapshot()
            .Where(x => x.Value.Failed || now - x.Value.LastBeat > MaxSilence)
            .Select(x => x.Key).ToList();

        return Task.FromResult(bad.Count == 0
            ? HealthCheckResult.Healthy()
            : HealthCheckResult.Unhealthy($"Consumers not progressing: {string.Join(", ", bad)}"));
    }
}

public sealed class KafkaBrokerHealthCheck(IOptions<KafkaOptions> options) : IHealthCheck
{
    public Task<HealthCheckResult> CheckHealthAsync(HealthCheckContext context, CancellationToken ct = default)
    {
        try
        {
            using var admin = new AdminClientBuilder(new AdminClientConfig { BootstrapServers = options.Value.BootstrapServers }).Build();
            var meta = admin.GetMetadata(TimeSpan.FromSeconds(3));
            return Task.FromResult(meta.Brokers.Count > 0 ? HealthCheckResult.Healthy() : HealthCheckResult.Degraded("No brokers"));
        }
        catch (KafkaException ex)
        {
            return Task.FromResult(HealthCheckResult.Unhealthy("Kafka unreachable", ex));
        }
    }
}
```

> Liveness chỉ dựa vào heartbeat của vòng lặp (treo hoặc đã crash). Kiểm tra broker đặt ở readiness: broker tạm mất không phải lý do để restart pod, chỉ nên ngừng nhận traffic nếu service phụ thuộc vào nó. Tạo `AdminClient` mỗi lần check tốn kém; có thể cache kết quả vài giây.

### Metric từ statistics

```csharp
public sealed class KafkaClientMetrics
{
    public const string MeterName = "Bookstore.Kafka";
    private readonly Meter _meter = new(MeterName);
    private long _txRetries, _msgsInQueue;

    public KafkaClientMetrics()
    {
        _meter.CreateObservableGauge("kafka.producer.queue.messages", () => Interlocked.Read(ref _msgsInQueue));
        _meter.CreateObservableGauge("kafka.producer.retries.total", () => Interlocked.Read(ref _txRetries));
    }

    public void RecordProducerStatistics(string json)
    {
        using var doc = JsonDocument.Parse(json);
        var root = doc.RootElement;
        Interlocked.Exchange(ref _msgsInQueue, root.GetProperty("msg_cnt").GetInt64());     // bản ghi đang chờ trong bộ đệm
        Interlocked.Exchange(ref _txRetries, root.GetProperty("txretries").GetInt64());      // tổng số lần retry
    }
}
```

Phía consumer, statistics có `topics.<topic>.partitions.<p>.consumer_lag` theo từng partition. Dù vậy, lag theo group nên đo **từ bên ngoài** bằng exporter ([bài 16](16-operations-security.md)).

### .NET Aspire

```csharp
// AppHost: Kafka + Kafka UI cho môi trường dev
var kafka = builder.AddKafka("kafka").WithKafkaUI();
builder.AddProject<Projects.InventoryService>("inventory").WithReference(kafka).WaitFor(kafka);

// InventoryService: Aspire đăng ký IProducer/IConsumer kèm health check, log và telemetry
builder.AddKafkaProducer<string, byte[]>("kafka");
```

Aspire tiện cho dev và đăng ký client chuẩn; phần vòng lặp consumer, idempotency, retry/DLT vẫn là của bạn.

---

## 🛒 Áp dụng vào bookstore

Ba service .NET dùng chung package nội bộ `Bookstore.Kafka` (mã ở trên):

| Thành phần | Sửa vấn đề nào |
|---|---|
| `AddBookstoreKafka`: producer singleton, cấu hình an toàn, `Murmur2Random` | Payment tạo producer mỗi request; partitioner lệch với Java |
| `KafkaConsumerService<T>` trên thread `LongRunning` | Inventory làm host không khởi động |
| `JsonEventSerializer` với `JsonSerializerDefaults.Web` | Recommendation đọc JSON từ Java ra `null` |
| Handler theo scope + `processed_events` | `DbContext` dùng chung giữa các bản ghi; xử lý trùng |
| `RetryRouter` dùng chung với quy ước Java (`<topic>.<group>.retry-*`, `.dlt`) | Lỗi được xử lý thống nhất giữa hai nhánh |
| `KafkaConsumerHealthCheck` (liveness) | Consumer treo không được restart |
| ActivitySource `Bookstore.Kafka` + `traceparent` | Trace đầu-cuối: OrderService (C#) → Kafka → Shipping (Spring) → Kafka → Notification (C#) |

Kết quả đo sau khi áp dụng: PaymentService từ hơn 2.000 kết nối broker xuống 6 (một producer, mỗi broker vài kết nối); p99 thời gian gửi từ 900 ms xuống 25 ms.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Gọi `Consume` trước `await` đầu tiên trong `ExecuteAsync` (trước .NET 10) | Host không khởi động xong | Chạy vòng lặp trên thread `LongRunning` |
| Tạo `IProducer` mỗi request | Hàng nghìn kết nối, chậm | Singleton |
| Dùng một `IConsumer` từ nhiều thread | Hành vi không xác định, crash | Một consumer cho một vòng lặp |
| Dùng `DbContext` singleton trong consumer | Rò bộ nhớ, dữ liệu cũ, lỗi đồng thời | Scope mới cho mỗi bản ghi |
| `JsonSerializer` mặc định đọc JSON từ Java | Trường `null` | `JsonSerializerDefaults.Web` |
| Không `Flush` producer khi tắt | Mất bản ghi trong bộ đệm | `IHostedService.StopAsync` gọi `Flush` |
| Vòng lặp consumer crash mà process vẫn sống | Không xử lý gì, không ai biết | Heartbeat + liveness check; để exception làm dừng host hoặc pod bị restart |
| Đưa lag vào liveness | Restart vòng lặp khi đang tải cao | Lag là cảnh báo, không phải liveness |
| Làm việc nặng trong delivery/log/statistics handler | Chặn thread librdkafka | Chỉ ghi số liệu, log |
| Không truyền `traceparent` | Trace đứt ở Kafka | Inject/extract qua header |

---

## 💼 Câu hỏi phỏng vấn

**1. Vì sao `IProducer` nên là singleton còn `IConsumer` thì không dùng chung giữa các thread?**
<details><summary>Đáp án</summary>

Producer thread-safe, giữ kết nối tới broker, bộ đệm và batching; tạo mới tốn kém và làm mất lợi ích batching, nên dùng một instance cho cả ứng dụng. Consumer không thread-safe: chỉ một thread được gọi `Consume`, `StoreOffset`, `Commit`; mỗi vòng lặp consumer cần một instance riêng.
</details>

**2. Viết consumer Kafka trong ASP.NET Core cần lưu ý gì?**
<details><summary>Đáp án</summary>

Chạy vòng lặp `Consume` (chặn) trên thread riêng để không chặn khởi động host và không chiếm thread pool; tạo DI scope cho mỗi bản ghi để dùng `DbContext` và service scoped; tắt auto offset store và `StoreOffset` sau khi xử lý; xử lý lỗi qua retry/DLT; `Close` consumer khi dừng và đặt `ShutdownTimeout` đủ dài; có health check phát hiện vòng lặp treo; truyền trace context qua header.
</details>

**3. Kể vài khác biệt mặc định giữa librdkafka và Java client.**
<details><summary>Đáp án</summary>

librdkafka mặc định không bật idempotence; partitioner mặc định là `consistent_random` (CRC32) thay vì murmur2; `isolation.level` mặc định `read_committed`; auto commit commit các offset đã store và offset được store ngay khi trả bản ghi; `message.timeout.ms` mặc định 5 phút; bộ đệm đầy thì ném lỗi `Local_QueueFull` thay vì chặn.
</details>

**4. Làm sao trace một sự kiện từ service C# qua Kafka tới service Java?**
<details><summary>Đáp án</summary>

Producer C# tạo span kiểu Producer và inject trace context W3C (`traceparent`, `tracestate`) vào header Kafka bằng propagator của OpenTelemetry. Consumer Java dùng Micrometer Observation (hoặc OpenTelemetry Java agent) đọc `traceparent` từ header và tạo span con. Hai bên cùng chuẩn W3C nên trace nối liền.
</details>

**5. Health check cho consumer nên kiểm tra gì?**
<details><summary>Đáp án</summary>

Liveness: vòng lặp consumer còn tiến triển (lần cuối gọi `Consume` gần đây, chưa crash); vi phạm thì restart pod. Readiness: kết nối được broker, đã được giao partition nếu cần. Không đưa lag vào liveness vì lag cao do tải lớn không được giải quyết bằng restart; lag là chỉ số để cảnh báo.
</details>

**6. Khi nào dùng KafkaFlow hoặc MassTransit thay vì Confluent.Kafka thuần?**
<details><summary>Đáp án</summary>

Khi muốn có sẵn middleware, retry, batch, xử lý song song theo key (KafkaFlow), hoặc đã dùng MassTransit cho bus chính và cần saga, outbox với Kafka như rider. Đánh đổi: thêm lớp trừu tượng, phụ thuộc mô hình của thư viện, và với MassTransit v9 là giấy phép thương mại. Confluent.Kafka thuần phù hợp khi muốn kiểm soát đầy đủ và thống nhất quy ước với các nhánh khác.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Tạo Web API với `AddBookstoreKafka` và một endpoint gửi sự kiện; xác nhận chỉ có một producer (đếm kết nối bằng `netstat` hoặc metric của broker) dưới tải 500 request/s.
2. Viết consumer gọi `Consume` ngay đầu `ExecuteAsync` (target .NET 8); quan sát host không khởi động xong; sửa bằng thread `LongRunning`.

**Trung bình**
3. Gửi JSON từ Spring `KafkaTemplate` (camelCase, có `OffsetDateTime`, enum) và đọc bằng `JsonEventSerializer`; viết test đảm bảo mọi trường được đọc đúng.
4. Cài `KafkaConsumerHealthCheck`; làm handler treo bằng `Task.Delay(Timeout.Infinite)`; kiểm tra endpoint liveness báo unhealthy sau 6 phút (giảm ngưỡng khi thử).

**Nâng cao**
5. Hoàn thiện package `Bookstore.Kafka`: `KafkaConsumerService<T>`, `RetryRouter`, consumer cho retry topic có pause/resume, health check, metric; test bằng Testcontainers ([bài 13](13-testing.md)).
6. Dựng trace đầu-cuối: OrderService (C#) → `sales.order-events.v2` → ShippingService (Spring) → `shipping.shipment-events` → NotificationService (C#); xem một trace liền mạch trong Jaeger hoặc Aspire dashboard.

---

## 🔗 Tài liệu tham khảo

- [Confluent.Kafka (.NET) documentation](https://docs.confluent.io/kafka-clients/dotnet/current/overview.html) · [GitHub & examples](https://github.com/confluentinc/confluent-kafka-dotnet)
- [librdkafka CONFIGURATION.md](https://github.com/confluentinc/librdkafka/blob/master/CONFIGURATION.md) · [STATISTICS.md](https://github.com/confluentinc/librdkafka/blob/master/STATISTICS.md)
- [Background tasks with hosted services in ASP.NET Core](https://learn.microsoft.com/aspnet/core/fundamentals/host/hosted-services)
- [OpenTelemetry semantic conventions for Kafka](https://opentelemetry.io/docs/specs/semconv/messaging/kafka/) · [opentelemetry-dotnet-contrib (Confluent.Kafka instrumentation)](https://github.com/open-telemetry/opentelemetry-dotnet-contrib)
- [.NET Aspire Apache Kafka integration](https://learn.microsoft.com/dotnet/aspire/messaging/kafka-integration)
- [KafkaFlow](https://farfetch.github.io/kafkaflow/) · [MassTransit Riders: Kafka](https://masstransit.io/documentation/transports/kafka) · [Wolverine Kafka transport](https://wolverinefx.net/guide/messaging/transports/kafka.html)
- Liên quan trong repo: [ASP.NET Core bài 11](../08-aspnet-core/11-background-messaging.md) · [ASP.NET Core bài 14](../08-aspnet-core/14-logging-observability.md) · [RabbitMQ bài 11: .NET client & MassTransit](../09-rabbitmq/11-dotnet-client-masstransit.md)
