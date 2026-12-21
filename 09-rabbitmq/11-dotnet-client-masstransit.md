# Bài 11: ASP.NET Core với RabbitMQ.Client & MassTransit ⭐

> Chuyên đề: RabbitMQ · [← Bài trước](10-spring-amqp.md) · [Roadmap](ROADMAP.md) · [Bài sau →](12-outbox-inbox.md)

> **Bối cảnh:** `LoyaltyService` viết bằng ASP.NET Core. Sau các bài 5–7, code RabbitMQ của nó là một mớ mảnh ghép: mỗi consumer tự mở channel, tự viết vòng retry, tự xử lý shutdown, mỗi người viết một kiểu. Team Java có Spring AMQP lo phần "ống nước"; team .NET phải chọn: tự xây một lớp hạ tầng gọn trên **RabbitMQ.Client 7**, hay dùng framework như **MassTransit**. Thêm một ràng buộc thực tế: các service .NET phải nói chuyện được với service Spring đang publish JSON thuần vào exchange topic `sales.events`. Bài này làm cả hai hướng và so sánh để chọn.

## 🎯 Mục tiêu

- Tổ chức RabbitMQ.Client 7 trong ASP.NET Core: connection singleton (async), channel cho publisher và consumer, khởi tạo topology, health check, tracing.
- Viết **lớp consumer nền tái sử dụng** (`RabbitConsumer<T>`) gom ack/nack, scope DI, retry, graceful shutdown.
- Hiểu mô hình của **MassTransit**: bus, consumer, endpoint, publish vs send, topology mặc định, retry, error queue.
- Cho MassTransit **tương tác** với service không dùng MassTransit (raw JSON, exchange topic có sẵn).
- Chọn giữa RabbitMQ.Client thuần, MassTransit và các lựa chọn khác, có tính đến **giấy phép**.

## 🧰 Chuẩn bị

- .NET 10, ASP.NET Core: [ASP.NET Core roadmap](../08-aspnet-core/ROADMAP.md), [ASP.NET Core bài 11](../08-aspnet-core/11-background-messaging.md).
- Bài [5](05-reliable-publishing.md), [6](06-reliable-consuming.md), [7](07-retry-dead-letter.md), [9](09-message-design.md) của chuyên đề.

---

## 📚 Phần A: RabbitMQ.Client 7 trong ASP.NET Core

### 1. Những gì cần tự lo khi dùng client thuần

| Việc | Spring AMQP có sẵn | Với RabbitMQ.Client bạn tự viết |
|---|---|---|
| Connection dùng chung, tách publisher/consumer | `CachingConnectionFactory` | `RabbitConnectionProvider` (mục 2) |
| Channel cho publish an toàn đa luồng | Cache channel | Pool channel (mục 3) |
| Khai báo topology | `RabbitAdmin` + bean | Hosted service khởi tạo (mục 4) |
| Consumer: ack/nack, scope DI, retry, shutdown | Listener container | `RabbitConsumer<T>` (mục 5) |
| Health, tracing, metrics | Actuator, Micrometer | Health check tự viết, OpenTelemetry (mục 6) |

### 2. Connection: singleton, tạo bất đồng bộ

`CreateConnectionAsync` là async, mà factory của DI container là đồng bộ. Cách gọn: một provider singleton tạo connection **lười, một lần**, có khóa.

```csharp
public sealed class RabbitConnectionProvider(ConnectionFactory factory, ILogger<RabbitConnectionProvider> log)
    : IAsyncDisposable
{
    private readonly SemaphoreSlim _lock = new(1, 1);
    private readonly Dictionary<string, IConnection> _connections = new();

    public Task<IConnection> GetPublisherAsync(CancellationToken ct) => GetAsync("publisher", ct);
    public Task<IConnection> GetConsumerAsync(CancellationToken ct) => GetAsync("consumer", ct);

    private async Task<IConnection> GetAsync(string role, CancellationToken ct)
    {
        await _lock.WaitAsync(ct);
        try
        {
            // đã tạo thì dùng lại, kể cả khi đang mất kết nối: automatic recovery sẽ tự nối lại
            if (_connections.TryGetValue(role, out var existing)) return existing;

            var name = $"{factory.ClientProvidedName}-{role}";
            var connection = await factory.CreateConnectionAsync(name, ct);
            connection.ConnectionShutdownAsync += (_, e) => { log.LogWarning("Mất kết nối {Name}: {Reason}", name, e.ReplyText); return Task.CompletedTask; };
            connection.RecoverySucceededAsync += (_, _) => { log.LogInformation("Kết nối lại {Name}", name); return Task.CompletedTask; };
            connection.ConnectionBlockedAsync += (_, e) => { log.LogWarning("{Name} bị chặn: {Reason}", name, e.Reason); return Task.CompletedTask; };
            _connections[role] = connection;
            return connection;
        }
        finally { _lock.Release(); }
    }

    public async ValueTask DisposeAsync()
    {
        foreach (var c in _connections.Values) { await c.CloseAsync(); c.Dispose(); }
    }
}
```

Đăng ký (cấu hình theo [bài 2](02-setup-tools.md)):

```csharp
builder.Services.AddSingleton(sp =>
{
    var o = sp.GetRequiredService<IOptions<RabbitMqOptions>>().Value;
    return new ConnectionFactory
    {
        Uri = o.Uri!,
        ClientProvidedName = o.ClientName,               // "loyalty-service"
        AutomaticRecoveryEnabled = true,
        TopologyRecoveryEnabled = true,
        ConsumerDispatchConcurrency = o.ConsumerConcurrency,
    };
});
builder.Services.AddSingleton<RabbitConnectionProvider>();
```

Với **.NET Aspire**, `builder.AddRabbitMQClient("messaging")` đăng ký sẵn `IConnection` singleton + health check + tracing ([bài 2](02-setup-tools.md)); khi đó chỉ cần thêm connection thứ hai cho publisher nếu muốn tách.

### 3. Publisher: pool channel có confirm

Một channel không nên publish đồng thời từ nhiều thread ([bài 1](01-broker-amqp-fundamentals.md)). Trong web app, nhiều request publish cùng lúc. Thay vì khóa một channel (tuần tự hóa mọi publish, như [bài 5](05-reliable-publishing.md)), dùng **pool** vài channel:

```csharp
public sealed class RabbitPublisher(RabbitConnectionProvider connections, IOptions<RabbitMqOptions> options)
    : IAsyncDisposable
{
    private readonly Channel<IChannel> _pool = Channel.CreateBounded<IChannel>(options.Value.PublisherChannels);
    private int _created;

    public async Task PublishAsync(string exchange, string routingKey, BasicProperties props,
                                   ReadOnlyMemory<byte> body, CancellationToken ct)
    {
        var channel = await RentAsync(ct);
        try
        {
            // confirm tracking: hoàn thành khi broker ack; nack/return → PublishException
            await channel.BasicPublishAsync(exchange, routingKey, mandatory: true, props, body, ct);
        }
        finally
        {
            if (channel.IsOpen) _pool.Writer.TryWrite(channel);   // channel hỏng thì bỏ, lần sau tạo mới
            else Interlocked.Decrement(ref _created);
        }
    }

    private async ValueTask<IChannel> RentAsync(CancellationToken ct)
    {
        if (_pool.Reader.TryRead(out var ch)) return ch;
        if (Interlocked.Increment(ref _created) <= options.Value.PublisherChannels)
        {
            var connection = await connections.GetPublisherAsync(ct);
            return await connection.CreateChannelAsync(new CreateChannelOptions(
                publisherConfirmationsEnabled: true, publisherConfirmationTrackingEnabled: true), ct);
        }
        Interlocked.Decrement(ref _created);
        return await _pool.Reader.ReadAsync(ct);                 // đã đủ số channel: chờ channel được trả lại
    }

    public async ValueTask DisposeAsync()
    {
        while (_pool.Reader.TryRead(out var ch)) await ch.CloseAsync();
    }
}
```

Trên nền này, `IEventPublisher` của ứng dụng lo phần phong bì ([bài 9](09-message-design.md)) và retry có giới hạn ([bài 5](05-reliable-publishing.md)).

### 4. Khởi tạo topology lúc khởi động

```csharp
public sealed class RabbitTopologyInitializer(RabbitConnectionProvider connections, ILogger<RabbitTopologyInitializer> log)
    : IHostedService
{
    public async Task StartAsync(CancellationToken ct)
    {
        var connection = await connections.GetConsumerAsync(ct);
        await using var channel = await connection.CreateChannelAsync(cancellationToken: ct);

        await RetryTopology.DeclareWithRetryAsync(channel, "loyalty.sales-order-paid", "sales.events", "order.paid",
            [TimeSpan.FromSeconds(10), TimeSpan.FromMinutes(1), TimeSpan.FromMinutes(10)]);   // bài 7
        log.LogInformation("Đã khai báo topology RabbitMQ");
    }

    public Task StopAsync(CancellationToken ct) => Task.CompletedTask;
}

// Đăng ký TRƯỚC các consumer: hosted service khởi động theo thứ tự đăng ký
builder.Services.AddHostedService<RabbitTopologyInitializer>();
```

Nếu hạ tầng đã tạo topology ([bài 4](04-queues.md)), thay bằng kiểm tra passive (`QueueDeclarePassiveAsync`) để báo lỗi sớm khi thiếu queue.

### 5. Lớp consumer nền tái sử dụng

Gom mọi thứ của [bài 6](06-reliable-consuming.md) và [bài 7](07-retry-dead-letter.md) vào một lớp cơ sở; mỗi consumer cụ thể chỉ khai báo queue và handler. (Đây chính là [Template Method](../06-design-patterns/22-template-method.md).)

```csharp
public interface IMessageHandler<in T>
{
    Task HandleAsync(T message, MessageContext context, CancellationToken ct);
}

public sealed record MessageContext(string MessageId, string? CorrelationId, int RetryCount);

public abstract class RabbitConsumer<T>(
    RabbitConnectionProvider connections, IServiceScopeFactory scopes, RetryRouter router, ILogger log)
    : BackgroundService
{
    protected abstract string Queue { get; }
    protected virtual ushort Prefetch => 20;
    protected virtual bool IsPermanent(Exception ex) => ex is JsonException or PermanentMessageException;

    private IChannel? _channel;
    private string? _tag;
    private int _inFlight;

    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        var connection = await connections.GetConsumerAsync(stoppingToken);
        _channel = await connection.CreateChannelAsync(cancellationToken: stoppingToken);
        await _channel.BasicQosAsync(0, Prefetch, global: false, stoppingToken);

        var consumer = new AsyncEventingBasicConsumer(_channel);
        consumer.ReceivedAsync += OnReceivedAsync;
        _tag = await _channel.BasicConsumeAsync(Queue, autoAck: false, consumer, stoppingToken);
    }

    private async Task OnReceivedAsync(object sender, BasicDeliverEventArgs ea)
    {
        Interlocked.Increment(ref _inFlight);
        var props = ea.BasicProperties;
        using var _ = log.BeginScope(new Dictionary<string, object?> { ["MessageId"] = props.MessageId, ["Queue"] = Queue });
        try
        {
            var message = JsonSerializer.Deserialize<T>(ea.Body.Span, MessageJson.Options)
                          ?? throw new PermanentMessageException("Body rỗng");
            var context = new MessageContext(props.MessageId ?? throw new PermanentMessageException("Thiếu message_id"),
                                             props.CorrelationId, RetryHeaders.Count(props));

            await using var scope = scopes.CreateAsyncScope();               // DbContext... theo từng message
            await scope.ServiceProvider.GetRequiredService<IMessageHandler<T>>()
                       .HandleAsync(message, context, CancellationToken.None);
            await _channel!.BasicAckAsync(ea.DeliveryTag, false);
        }
        catch (Exception ex)
        {
            await RouteFailureAsync(ea, ex);
        }
        finally { Interlocked.Decrement(ref _inFlight); }
    }

    private async Task RouteFailureAsync(BasicDeliverEventArgs ea, Exception ex)
    {
        try
        {
            if (IsPermanent(ex)) await router.ParkAsync(ea, Queue, ex, CancellationToken.None);
            else await router.RetryAsync(ea, Queue, ex, CancellationToken.None);
            await _channel!.BasicAckAsync(ea.DeliveryTag, false);
        }
        catch (Exception routeEx)
        {
            log.LogError(routeEx, "Không chuyển được message lỗi, requeue");
            await _channel!.BasicNackAsync(ea.DeliveryTag, false, requeue: true);   // delivery-limit là chốt chặn
        }
    }

    public override async Task StopAsync(CancellationToken ct)
    {
        if (_channel is { IsOpen: true } && _tag is not null) await _channel.BasicCancelAsync(_tag, cancellationToken: ct);
        while (Volatile.Read(ref _inFlight) > 0 && !ct.IsCancellationRequested) await Task.Delay(100, CancellationToken.None);
        if (_channel is not null) await _channel.CloseAsync(CancellationToken.None);
        await base.StopAsync(ct);
    }
}

// Consumer cụ thể: vài dòng
public sealed class OrderPaidConsumer(RabbitConnectionProvider c, IServiceScopeFactory s, RetryRouter r, ILogger<OrderPaidConsumer> l)
    : RabbitConsumer<OrderPaidV1>(c, s, r, l)
{
    protected override string Queue => "loyalty.sales-order-paid";
}

builder.Services.AddScoped<IMessageHandler<OrderPaidV1>, OrderPaidHandler>();   // handler idempotent của bài 6
builder.Services.AddHostedService<OrderPaidConsumer>();
```

### 6. Health check và tracing

```csharp
public sealed class RabbitHealthCheck(RabbitConnectionProvider connections) : IHealthCheck
{
    public async Task<HealthCheckResult> CheckHealthAsync(HealthCheckContext context, CancellationToken ct)
    {
        try
        {
            var c = await connections.GetConsumerAsync(ct);
            return c.IsOpen ? HealthCheckResult.Healthy() : HealthCheckResult.Unhealthy("Connection đóng");
        }
        catch (Exception ex) { return HealthCheckResult.Unhealthy("Không kết nối được RabbitMQ", ex); }
    }
}

builder.Services.AddHealthChecks().AddCheck<RabbitHealthCheck>("rabbitmq", tags: ["ready"]);   // readiness, không phải liveness
```

Tracing: RabbitMQ.Client 7 có sẵn `ActivitySource` cho publish và consume, tự lan truyền ngữ cảnh trace qua header. Bật với OpenTelemetry bằng package `RabbitMQ.Client.OpenTelemetry`:

```csharp
builder.Services.AddOpenTelemetry().WithTracing(t => t
    .AddAspNetCoreInstrumentation()
    .AddRabbitMQInstrumentation()                   // từ RabbitMQ.Client.OpenTelemetry
    .AddOtlpExporter());
```

---

## 📚 Phần B: MassTransit

### 7. Mô hình của MassTransit

MassTransit là framework messaging cho .NET, chạy trên nhiều transport (RabbitMQ, Azure Service Bus, Amazon SQS, Kafka...). Về vai trò, nó tương đương Spring AMQP + một phần Spring Cloud Stream.

| Khái niệm | Ý nghĩa | Trên RabbitMQ thành |
|---|---|---|
| **Bus** | Đối tượng trung tâm, quản lý kết nối và endpoint | Connection, channel |
| **Consumer** `IConsumer<T>` | Class xử lý một loại message | Được gọi khi message tới endpoint |
| **Receive endpoint** | Nơi nhận message cho một nhóm consumer | Một **queue** |
| **Publish** `IPublishEndpoint.Publish(evt)` | Sự kiện, cho mọi bên quan tâm | Exchange **fanout đặt theo tên kiểu message**, endpoint bind vào |
| **Send** `ISendEndpoint.Send(cmd)` | Command, tới một endpoint cụ thể | Exchange/queue của endpoint đích |
| Envelope | Message được bọc trong JSON envelope (`messageId`, `messageType: ["urn:message:..."]`, `message: {...}`, headers...) | Body có cấu trúc riêng của MassTransit |

**Topology mặc định khác với topology tự thiết kế ở [bài 3](03-exchanges-routing.md):**

```
Publish<OrderPaidV1>()                          ConfigureEndpoints() cho LoyaltyOrderPaidConsumer
   │
   ▼
exchange "Bookstore.Contracts:OrderPaidV1" (fanout) ──▶ exchange "loyalty-order-paid" (fanout) ──▶ queue "loyalty-order-paid"
```

Mỗi **kiểu message** là một exchange; mỗi endpoint có exchange + queue cùng tên. Rất tiện khi mọi service đều dùng MassTransit, nhưng **không** khớp với exchange `sales.events` + routing key mà service Spring đang dùng. Mục 10 xử lý vấn đề này.

### 8. Cấu hình cơ bản

```csharp
builder.Services.AddMassTransit(x =>
{
    x.SetKebabCaseEndpointNameFormatter();                   // tên queue dạng "loyalty-order-paid"
    x.AddConsumer<LoyaltyOrderPaidConsumer, LoyaltyOrderPaidConsumerDefinition>();

    x.UsingRabbitMq((context, cfg) =>
    {
        cfg.Host(new Uri(builder.Configuration["RabbitMq:Uri"]!), h => h.ConnectionName("loyalty-service"));

        cfg.UseMessageRetry(r => r.Exponential(3, TimeSpan.FromMilliseconds(200), TimeSpan.FromSeconds(2),
                                               TimeSpan.FromMilliseconds(200)));   // retry trong process
        cfg.ConfigureEndpoints(context);                     // tạo endpoint cho mọi consumer đã đăng ký
    });
});

public sealed class LoyaltyOrderPaidConsumer(LoyaltyDb db) : IConsumer<OrderPaidV1>
{
    public async Task Consume(ConsumeContext<OrderPaidV1> context)
    {
        var evt = context.Message;
        var messageId = context.MessageId!.Value.ToString();
        // ... xử lý idempotent như bài 6 (hoặc dùng inbox của MassTransit, bài 12)
    }
}

public sealed class LoyaltyOrderPaidConsumerDefinition : ConsumerDefinition<LoyaltyOrderPaidConsumer>
{
    protected override void ConfigureConsumer(IReceiveEndpointConfigurator endpoint,
        IConsumerConfigurator<LoyaltyOrderPaidConsumer> consumer, IRegistrationContext context)
    {
        endpoint.PrefetchCount = 20;
        if (endpoint is IRabbitMqReceiveEndpointConfigurator rmq) rmq.SetQuorumQueue();
        consumer.UseMessageRetry(r => r.Ignore<ValidationException>().Intervals(500, 1000));
    }
}
```

Publish từ một API:

```csharp
app.MapPost("/orders/{id}/pay", async (long id, IPublishEndpoint bus, CancellationToken ct) =>
{
    // ... ghi nhận thanh toán
    await bus.Publish(new OrderPaidV1(id.ToString(), ...), ct);
    return Results.Accepted();
});
```

### 9. Lỗi, retry, error queue

| Cơ chế MassTransit | Tương ứng trong chuyên đề |
|---|---|
| `UseMessageRetry` (Immediate, Intervals, Exponential, Incremental; `Ignore<T>()`/`Handle<T>()`) | Retry trong process ([bài 7](07-retry-dead-letter.md)) |
| `UseDelayedRedelivery` | Retry có delay. Trên RabbitMQ cần **scheduler**: `cfg.UseDelayedMessageScheduler()` dùng plugin `rabbitmq_delayed_message_exchange` (lưu ý giới hạn của plugin ở [bài 7](07-retry-dead-letter.md)) |
| Hết retry → queue `<tên>_error` kèm header lỗi (`MT-Fault-Message`, stack trace...) | Parking lot / DLQ |
| Message không có consumer nào khớp kiểu → `<tên>_skipped` | Message "lạc" |
| `Fault<T>` được publish khi consumer thất bại | Sự kiện lỗi để bên khác phản ứng |
| Publisher confirms bật mặc định | [Bài 5](05-reliable-publishing.md) |
| `AddEntityFrameworkOutbox` (bus outbox + inbox) | [Bài 12](12-outbox-inbox.md) |
| `AddMassTransitTestHarness` | [Bài 13](13-testing.md) |

### 10. Tương tác với service không dùng MassTransit

Service Spring publish JSON thuần (không envelope) vào `sales.events` với routing key `order.placed`. Cho MassTransit nhận:

```csharp
x.UsingRabbitMq((context, cfg) =>
{
    cfg.Host(...);

    cfg.ReceiveEndpoint("loyalty.sales-order-placed", e =>
    {
        e.ConfigureConsumeTopology = false;                   // không tạo exchange theo tên kiểu
        e.SetQuorumQueue();
        e.UseRawJsonDeserializer(RawSerializerOptions.AnyMessageType, isDefault: true);   // body là JSON thuần
        e.Bind("sales.events", b =>
        {
            b.ExchangeType = ExchangeType.Topic;
            b.RoutingKey = "order.placed";
        });
        e.ConfigureConsumer<LoyaltyOrderPlacedConsumer>(context);
    });
});
```

Chiều ngược lại, gửi JSON thuần vào exchange topic để consumer Spring đọc được:

```csharp
var endpoint = await sendEndpointProvider.GetSendEndpoint(new Uri("exchange:sales.events?type=topic"));
await endpoint.Send(new OrderPaidV1(...), ctx =>
{
    ctx.SetRoutingKey("order.paid");
    ctx.MessageId = NewId.NextGuid();
}, ct);

// Để body là JSON thuần (không envelope), cấu hình serializer cho bus:
// cfg.UseRawJsonSerializer();   (trong UsingRabbitMq)
```

Một số điểm cần kiểm tra khi tích hợp (bằng contract test, [bài 13](13-testing.md)):
- Tên thuộc tính JSON (camelCase), cách MassTransit map `message_id`/`correlation_id`/`content_type` sang header và property AMQP.
- Với raw JSON, consumer chọn theo **endpoint** chứ không theo `messageType`; nếu một queue nhận nhiều loại message, phân biệt bằng property `type` ([bài 9](09-message-design.md)).

> ⚠️ Cú pháp `UseRawJsonDeserializer`/`RawSerializerOptions` và cách đặt serializer khi gửi thay đổi giữa các phiên bản MassTransit. Đối chiếu tài liệu "Interoperability" của đúng phiên bản bạn dùng.

### 11. Giấy phép: điều phải kiểm tra trước khi chọn

| Thư viện | Giấy phép (tại thời điểm viết, cần kiểm tra lại) |
|---|---|
| RabbitMQ.Client | Mã nguồn mở (Apache 2.0 / MPL 2.0) |
| MassTransit | Năm 2025 dự án công bố **v9 chuyển sang giấy phép thương mại**; v8 vẫn mã nguồn mở nhưng có thời hạn hỗ trợ giới hạn |
| Wolverine (JasperFx) | Mã nguồn mở (MIT); có hỗ trợ RabbitMQ, outbox, tích hợp Marten/EF Core |
| NServiceBus (Particular) | Thương mại |

Tình huống tương tự đã xảy ra với MediatR, AutoMapper ([Mediator](../06-design-patterns/17-mediator.md)). Với dự án dài hạn, hãy đưa giấy phép vào tiêu chí lựa chọn, và **cô lập** framework sau interface của bạn (`IEventPublisher`, `IMessageHandler<T>`) để có đường lui.

---

## 🛒 Áp dụng vào bookstore: chọn hướng cho các service .NET

| Tiêu chí | RabbitMQ.Client + lớp hạ tầng tự viết | MassTransit |
|---|---|---|
| Kiểm soát topology (topic exchange, routing key như bài 3) | ✅ Toàn quyền | Phải cấu hình tắt topology mặc định cho từng endpoint |
| Tương tác với service Spring | ✅ Tự nhiên (JSON thuần, property AMQP) | Được, cần cấu hình raw JSON + bind tay |
| Lượng code hạ tầng | Vài trăm dòng (mục 2–6), phải tự bảo trì và test | Rất ít |
| Retry, error queue, outbox, inbox, saga, test harness | Tự xây (bài 7, 12) | Có sẵn, đã được kiểm chứng |
| Đổi transport (RabbitMQ → Azure Service Bus) | Viết lại | Đổi cấu hình |
| Giấy phép / phụ thuộc | Không vấn đề | Cần xem xét (mục 11) |
| Hiểu cơ chế bên dưới | Bắt buộc phải hiểu | Có thể "không biết vẫn chạy" cho tới ngày có sự cố |

Quyết định của bookstore:
- Hệ thống **đa ngôn ngữ** (Java + .NET) dùng topology topic exchange tự thiết kế → các service .NET dùng **RabbitMQ.Client + lớp hạ tầng chung** (mục 2–6), đóng gói thành một package nội bộ `Bookstore.Messaging` dùng lại cho mọi service .NET.
- Nếu sau này có cụm service **toàn .NET** cần saga phức tạp, cân nhắc MassTransit/Wolverine cho cụm đó, sau khi đánh giá giấy phép.

> ☕ **So với Spring:** Bảng đối chiếu nhanh.
>
> | Spring AMQP | RabbitMQ.Client (tự xây) | MassTransit |
> |---|---|---|
> | `CachingConnectionFactory` | `RabbitConnectionProvider` + pool channel | Bus |
> | `RabbitTemplate.convertAndSend` | `RabbitPublisher` / `IEventPublisher` | `IPublishEndpoint.Publish`, `ISendEndpoint.Send` |
> | `@RabbitListener` + container | `RabbitConsumer<T>` + `IMessageHandler<T>` | `IConsumer<T>` + receive endpoint |
> | `RabbitAdmin` + `Declarables` | `RabbitTopologyInitializer` | Topology tự động / `ConfigureConsumeTopology` |
> | Retry advice + `RepublishMessageRecoverer` | `RetryRouter` ([bài 7](07-retry-dead-letter.md)) | `UseMessageRetry`, `UseDelayedRedelivery`, `_error` queue |
> | `Jackson2JsonMessageConverter` | System.Text.Json + `MessageJson.Options` | Serializer (envelope hoặc raw) |

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Tạo connection trong mỗi request/handler | Connection churn, chậm | Singleton provider, tạo một lần |
| `.Result`/`.Wait()` trên `CreateConnectionAsync` trong factory DI | Có thể deadlock, chặn thread lúc khởi động | Provider lười bất đồng bộ, hoặc hosted service khởi tạo |
| Dùng chung một channel cho mọi publish đồng thời | Lỗi giao thức, channel bị đóng | Pool channel hoặc khóa |
| Inject `DbContext` (scoped) trực tiếp vào `BackgroundService` (singleton) | Lỗi DI hoặc DbContext dùng chung giữa các message | `IServiceScopeFactory`, một scope cho mỗi message |
| Consumer topology khởi động trước khi queue được khai báo | `NOT_FOUND` lúc consume | Đăng ký topology initializer trước consumer |
| Health check RabbitMQ cho liveness | Pod bị kill khi broker chập chờn | Readiness |
| Dùng MassTransit với topology mặc định khi đối tác dùng exchange topic khác | Message không tới, hoặc tới nhưng không deserialize được | `ConfigureConsumeTopology = false`, `Bind(...)`, raw JSON |
| `UseDelayedRedelivery` trên RabbitMQ chưa bật scheduler/plugin | Lỗi khi redeliver | `UseDelayedMessageScheduler()` + plugin, hoặc tự làm queue TTL |
| Chọn framework không xem giấy phép | Chi phí/rủi ro pháp lý khi nâng cấp | Đánh giá giấy phép, cô lập sau interface của mình |

---

## 💼 Câu hỏi phỏng vấn

**1. Quản lý connection và channel RabbitMQ trong ASP.NET Core thế nào cho đúng?**
<details><summary>Đáp án</summary>

Connection: singleton, tạo một lần (bất đồng bộ, lười hoặc trong hosted service), tách connection publisher và consumer, đặt tên. Channel: mỗi consumer một channel sống lâu; publish từ nhiều thread dùng pool channel hoặc khóa, không dùng đồng thời một channel. Handler xử lý message tạo DI scope riêng cho mỗi message.
</details>

**2. MassTransit tổ chức topology trên RabbitMQ thế nào? Khác gì topology tự thiết kế?**
<details><summary>Đáp án</summary>

Mỗi kiểu message là một exchange fanout đặt theo tên kiểu; mỗi receive endpoint có exchange và queue cùng tên, bind vào exchange của các kiểu message mà consumer xử lý. Publish gửi vào exchange theo kiểu, Send gửi tới endpoint cụ thể. Khác với thiết kế dùng exchange topic theo miền và routing key; khi cần tương tác phải tắt consume topology và bind tay, dùng raw JSON.
</details>

**3. Publish và Send trong MassTransit khác nhau thế nào?**
<details><summary>Đáp án</summary>

Publish dành cho event: gửi theo kiểu message, mọi endpoint đã đăng ký kiểu đó đều nhận (không ai nhận cũng không lỗi). Send dành cho command: gửi tới một địa chỉ endpoint cụ thể (một bên xử lý).
</details>

**4. MassTransit xử lý lỗi và retry thế nào trên RabbitMQ?**
<details><summary>Đáp án</summary>

`UseMessageRetry` retry trong process theo chính sách (immediate, intervals, exponential), có thể loại trừ exception. `UseDelayedRedelivery` retry có delay, trên RabbitMQ cần delayed message scheduler (plugin delayed exchange). Hết lượt, message chuyển sang queue `_error` kèm thông tin lỗi và publish `Fault<T>`; message không có consumer phù hợp vào `_skipped`.
</details>

**5. Khi nào chọn RabbitMQ.Client thuần, khi nào chọn MassTransit (hoặc framework tương tự)?**
<details><summary>Đáp án</summary>

Client thuần (kèm lớp hạ tầng nội bộ): cần kiểm soát topology, hệ thống đa ngôn ngữ, muốn ít phụ thuộc/giấy phép, team chấp nhận tự bảo trì retry/outbox. Framework: hệ thống chủ yếu .NET, cần nhanh có retry, error queue, outbox/inbox, saga, test harness, có thể đổi transport; cần đánh giá giấy phép (MassTransit v9 thương mại) và cô lập sau interface.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Cài `RabbitConnectionProvider`, đăng ký và kiểm tra trên Management UI có hai connection `loyalty-service-publisher`, `loyalty-service-consumer`.
2. Viết `OrderPaidConsumer` kế thừa `RabbitConsumer<T>`, xử lý message do service Spring ở [bài 10](10-spring-amqp.md) gửi.

**Trung bình**
3. Cài `RabbitPublisher` với pool 4 channel; bắn 5.000 request đồng thời vào endpoint publish (dùng `k6` hoặc `bombardier`), xác nhận không có lỗi giao thức và tất cả message đều được confirm.
4. Bật OpenTelemetry cho cả service .NET và Spring, xem một trace đi từ API .NET → RabbitMQ → listener Spring.

**Nâng cao**
5. Viết lại `LoyaltyService` bằng MassTransit, nhận `order.placed` từ `sales.events` (raw JSON) và publish `loyalty.points-added` cho consumer Spring đọc được. Ghi lại mọi điểm phải cấu hình để tương tác.
6. Đóng gói mục 2–6 thành thư viện `Bookstore.Messaging` với extension `services.AddBookstoreMessaging(config)` và `services.AddRabbitConsumer<TMessage, THandler>(queue)`; viết test tích hợp bằng Testcontainers ([bài 13](13-testing.md)).

---

## 🔗 Tài liệu tham khảo

- [RabbitMQ .NET Client API Guide](https://www.rabbitmq.com/client-libraries/dotnet-api-guide) · [RabbitMQ.Client 7 changes (GitHub)](https://github.com/rabbitmq/rabbitmq-dotnet-client)
- [Microsoft Learn: Background tasks with hosted services](https://learn.microsoft.com/aspnet/core/fundamentals/host/hosted-services) · [Health checks](https://learn.microsoft.com/aspnet/core/host-and-deploy/health-checks)
- [.NET Aspire RabbitMQ integration](https://learn.microsoft.com/dotnet/aspire/messaging/rabbitmq-integration)
- [MassTransit documentation](https://masstransit.io/documentation/concepts) · [RabbitMQ transport](https://masstransit.io/documentation/transports/rabbitmq) · [Interoperability / raw JSON](https://masstransit.io/documentation/configuration/serialization)
- [Wolverine: RabbitMQ transport](https://wolverinefx.net/guide/messaging/transports/rabbitmq/)
- Liên quan trong repo: [ASP.NET Core bài 11](../08-aspnet-core/11-background-messaging.md) · [Bài 10: Spring AMQP](10-spring-amqp.md) · [Template Method](../06-design-patterns/22-template-method.md) · [Mediator (ghi chú giấy phép)](../06-design-patterns/17-mediator.md)
