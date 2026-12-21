# Bài 1: Message broker & AMQP 0-9-1 ⭐

> Chuyên đề: RabbitMQ · [Roadmap](ROADMAP.md) · [Bài sau →](02-setup-tools.md)

> **Bối cảnh:** Khi khách đặt hàng, `OrderService` của bookstore gọi lần lượt **bốn** service qua HTTP: giữ kho, gửi email xác nhận, cộng điểm thành viên, ghi analytics. Một request đặt hàng mất 1,8 giây, trong đó 1,2 giây là chờ dịch vụ email. Tối thứ Sáu, nhà cung cấp email chậm, và **đặt hàng cũng chết theo**, dù khách không cần email ngay lập tức. Bài này giải thích vì sao một message broker giải quyết được chuyện đó, và mô hình AMQP 0-9-1 mà RabbitMQ dùng: exchange, queue, binding, connection, channel.

## 🎯 Mục tiêu

- Giải thích được broker giúp gì: tách rời về **thời gian**, **vị trí**, và **tải**.
- Nắm mô hình AMQP 0-9-1: producer → **exchange** → binding → **queue** → consumer.
- Phân biệt **connection** và **channel**; biết vì sao không mở connection cho mỗi message.
- Hiểu cấu trúc một message: body, routing key, properties, headers.
- Viết producer/consumer đầu tiên bằng **RabbitMQ.Client 7 (C#)** và **amqp-client (Java)**.
- So sánh nhanh RabbitMQ với Kafka để biết khi nào chọn cái nào.

## 🧰 Chuẩn bị

- Docker. Chạy RabbitMQ kèm giao diện quản trị (bài 2 sẽ dùng Docker Compose đầy đủ hơn):

```bash
docker run -d --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:4-management
# Management UI: http://localhost:15672  (guest / guest, chỉ đăng nhập được từ localhost)
```

- **C#**: .NET 10 SDK, `dotnet add package RabbitMQ.Client` (bản 7.x, API async).
- **Java**: Java 21, dependency `com.rabbitmq:amqp-client` (5.x). Spring Boot sẽ học ở [bài 10](10-spring-amqp.md); bài này dùng client thuần để thấy rõ cơ chế.
- Nên đọc trước: [Spring bài 10](../02-spring-boot/10-async-messaging.md) hoặc [ASP.NET Core bài 11](../08-aspnet-core/11-background-messaging.md).

---

## 📚 Lý thuyết

### 1. Vì sao cần message broker?

Gọi đồng bộ (HTTP/gRPC) nghĩa là bên gọi **chờ** bên nhận, và cả hai **phải sống cùng lúc**:

```
Đồng bộ:
Client ─▶ OrderService ─▶ Inventory (120ms)
                       ─▶ Email     (1200ms)  ← chậm thì cả request chậm
                       ─▶ Loyalty   (80ms)    ← chết thì đặt hàng lỗi?
                       ─▶ Analytics (150ms)
         tổng ≈ 1,5–1,8 s, độ sẵn sàng = tích độ sẵn sàng của 5 service

Qua broker:
Client ─▶ OrderService ─▶ [ broker ] ──▶ Inventory
          (ghi DB + publish     │──────▶ Email      (chậm cũng không sao)
           ≈ 60 ms)             │──────▶ Loyalty    (chết thì message chờ trong queue)
                                └──────▶ Analytics
```

Broker mang lại ba kiểu **tách rời (decoupling)**:

| Kiểu tách rời | Ý nghĩa | Ví dụ bookstore |
|---|---|---|
| **Thời gian** | Bên nhận không cần sống lúc bên gửi gửi | Email service deploy lại 2 phút, message chờ trong queue, gửi bù sau |
| **Vị trí** | Bên gửi không cần biết ai nhận, ở đâu, bao nhiêu bên | Thêm service "gợi ý sách" nghe sự kiện đặt hàng mà không sửa `OrderService` |
| **Tải (load leveling)** | Queue hấp thụ đỉnh tải, consumer xử lý theo sức mình | Flash sale 11/11: 20.000 đơn trong 5 phút, email gửi dần trong 20 phút |

Cái giá phải trả:
- **Nhất quán sau (eventual consistency)**: email đến sau vài giây, không phải ngay.
- **Thêm một hệ thống phải vận hành** (broker), và các bài toán mới: mất message, trùng message, message lỗi mãi, thứ tự. Phần lớn chuyên đề này là về những bài toán đó.
- **Khó debug hơn**: luồng xử lý không còn nằm trong một stack trace.

> 💡 Không phải việc gì cũng nên đẩy qua broker. Nếu client **cần kết quả ngay** (kiểm tra còn hàng trước khi hiện nút "Mua"), gọi đồng bộ là đúng. Broker hợp với việc "đã quyết định xong, giờ báo cho những bên liên quan".

### 2. Hai mô hình gửi tin

| | Point-to-point (work queue) | Publish/subscribe |
|---|---|---|
| Một message được xử lý bởi | **Một** consumer (trong nhóm cạnh tranh) | **Mỗi** nhóm subscriber nhận một bản |
| Dùng cho | Chia việc: tạo PDF hóa đơn, resize ảnh bìa | Thông báo sự kiện: `OrderPlaced` đến kho, email, analytics |
| Trong RabbitMQ | Nhiều consumer cùng đọc **một queue** | Exchange copy message vào **nhiều queue**, mỗi bên một queue |

RabbitMQ làm được cả hai bằng cùng một mô hình: exchange và queue.

### 3. Mô hình AMQP 0-9-1

```mermaid
flowchart LR
    P[Producer<br/>OrderService] -->|publish<br/>routing key = order.placed| X{{Exchange<br/>bookstore.events}}
    X -->|binding: order.*| Q1[(Queue<br/>inventory.order-placed)]
    X -->|binding: order.placed| Q2[(Queue<br/>notification.order-placed)]
    Q1 -->|deliver| C1[Consumer<br/>InventoryService]
    Q2 -->|deliver| C2[Consumer<br/>NotificationService]
```

| Thành phần | Vai trò | Ghi nhớ |
|---|---|---|
| **Producer** | Gửi message tới một **exchange**, kèm **routing key** | Producer **không** gửi thẳng vào queue |
| **Exchange** | "Bưu cục": nhận message và quyết định copy vào queue nào, dựa trên loại exchange + binding | Exchange **không lưu** message. Không có queue nào khớp thì message bị **bỏ** (trừ khi dùng `mandatory` hoặc alternate exchange, [bài 3](03-exchanges-routing.md), [bài 5](05-reliable-publishing.md)) |
| **Binding** | Quy tắc nối exchange → queue (có thể kèm pattern routing key) | Phía consumer thường khai báo binding của mình |
| **Queue** | Nơi **lưu** message (FIFO) cho tới khi consumer xác nhận đã xử lý | Message nằm ở queue, không nằm ở exchange |
| **Consumer** | Đăng ký nhận message từ một queue, xử lý, rồi **ack** | Chưa ack thì broker coi như chưa xử lý xong |
| **Virtual host (vhost)** | Không gian tên riêng: exchange, queue, quyền truy cập tách biệt | Mỗi môi trường / mỗi ứng dụng lớn có thể dùng một vhost; mặc định là `/` |

Bốn loại exchange (chi tiết ở [bài 3](03-exchanges-routing.md)):

| Loại | Định tuyến theo | Ví dụ |
|---|---|---|
| `direct` | routing key **khớp chính xác** | `invoice.generate` → queue tạo hóa đơn |
| `fanout` | bỏ qua routing key, copy vào **mọi** queue đã bind | Thông báo "danh mục sách thay đổi" tới mọi cache |
| `topic` | routing key khớp **pattern** (`*` một từ, `#` không hoặc nhiều từ) | `order.*`, `order.#`, `*.paid` |
| `headers` | giá trị trong headers | Ít dùng |

> **Default exchange**: mỗi vhost có sẵn một exchange tên rỗng `""` loại direct, và **mọi queue tự động được bind vào nó với routing key = tên queue**. Vì vậy `BasicPublish(exchange: "", routingKey: "hello")` trông như "gửi thẳng vào queue `hello`", nhưng thực chất vẫn đi qua exchange.

### 4. Connection và channel

```
Ứng dụng OrderService
┌──────────────────────────────────────────┐
│  Connection (1 kết nối TCP, sống lâu)    │──────── TCP :5672 ────────▶ RabbitMQ
│   ├── Channel 1  (publish)               │
│   ├── Channel 2  (consumer A)            │
│   └── Channel 3  (consumer B)            │
└──────────────────────────────────────────┘
```

| | Connection | Channel |
|---|---|---|
| Là gì | Kết nối TCP (có thể TLS) + xác thực | Kết nối "ảo" nhẹ, chạy trên một connection |
| Chi phí tạo | Đắt: bắt tay TCP, TLS, xác thực, cấp tài nguyên trên broker | Rẻ, nhưng vẫn là một round-trip tới broker |
| Vòng đời | **Một (hoặc vài) connection cho cả ứng dụng**, mở lúc khởi động, giữ suốt | Sống lâu; thường một channel cho mỗi consumer, và channel riêng cho publish |
| Dùng đồng thời | Dùng chung giữa các thread được | **Không** dùng đồng thời một channel từ nhiều thread để publish (frame của các message có thể đan xen, gây lỗi giao thức) |

Hai lỗi kinh điển:
- **Mở connection cho mỗi message**: mỗi lần publish tốn thêm vài chục ms bắt tay, broker phải tạo/hủy tài nguyên liên tục (connection churn), dễ làm broker quá tải.
- **Mở channel cho mỗi message rồi đóng**: đỡ hơn nhưng vẫn lãng phí; giữ channel sống lâu, hoặc dùng pool channel (Spring `CachingConnectionFactory` làm việc này).

> 💡 Đặt `ClientProvidedName` (C#) / tên connection (Java) cho mỗi ứng dụng. Trên Management UI bạn sẽ thấy ngay connection nào là của service nào, rất có ích khi điều tra sự cố.

### 5. Một message gồm những gì?

```
┌─ Message ───────────────────────────────────────────────────────────┐
│ exchange      = "bookstore.events"                                  │
│ routing key   = "order.placed"                                      │
│ properties:                                                         │
│   content-type   = application/json                                 │
│   delivery-mode  = 2 (persistent)    ← xem bài 5                    │
│   message-id     = "9f1c..."         ← để consumer chống trùng      │
│   correlation-id = "req-7a21..."     ← nối với request/trace gốc    │
│   timestamp, type = "OrderPlaced", app-id = "order-service"         │
│   expiration (TTL), priority, reply-to ...                          │
│ headers (tùy ý): { "schema-version": 2, "traceparent": "00-..." }   │
│ body (byte[]) = {"orderId":1042,"customerId":7,"total":570000}      │
└─────────────────────────────────────────────────────────────────────┘
```

- **Body là `byte[]`**: RabbitMQ không quan tâm nội dung. JSON là lựa chọn phổ biến nhất; thiết kế message và versioning ở [bài 9](09-message-design.md).
- Properties là **chuẩn AMQP**, nên mọi client đều đọc được. Hãy dùng chúng thay vì nhét mọi thứ vào body.
- Giới hạn kích thước: mặc định tối đa 16 MiB một message (`max_message_size`), nhưng thực tế message nên **nhỏ** (vài KB). File lớn (PDF, ảnh) để ở object storage, message chỉ chứa đường dẫn.

### 6. Vòng đời của một message

```mermaid
sequenceDiagram
    participant P as Producer
    participant X as Exchange
    participant Q as Queue
    participant C as Consumer
    P->>X: basic.publish (routing key)
    X->>Q: route theo binding (copy vào 0..n queue)
    Note over Q: message nằm trong queue (RAM và/hoặc đĩa)
    Q->>C: basic.deliver (push, theo prefetch)
    Note over C: xử lý
    C->>Q: basic.ack → broker xóa message
    Note over C,Q: nếu consumer chết trước khi ack → message trả lại queue, giao cho consumer khác
```

- RabbitMQ **đẩy (push)** message cho consumer đã đăng ký (`basic.consume`). Có kiểu kéo (`basic.get`) nhưng kém hiệu quả, chỉ dùng cho công cụ/debug.
- **Ack** là lời hứa "đã xử lý xong". Chế độ `autoAck: true` nghĩa là broker xóa message **ngay khi gửi đi**, consumer chết giữa chừng là **mất**. Mặc định hãy dùng ack thủ công; chi tiết ở [bài 6](06-reliable-consuming.md).
- Đây là nền tảng của ngữ nghĩa **at-least-once**: message có thể được giao **lại** (nếu consumer chết sau khi xử lý nhưng trước khi ack), nên consumer phải chịu được việc nhận trùng.

### 7. Giao thức trong RabbitMQ 4

RabbitMQ không chỉ nói một giao thức:

| Giao thức | Ghi chú |
|---|---|
| **AMQP 0-9-1** | Giao thức "gốc", được dùng nhiều nhất; RabbitMQ.Client và amqp-client / Spring AMQP dùng giao thức này. **Chuyên đề này dùng AMQP 0-9-1** |
| **AMQP 1.0** | Chuẩn OASIS, khác hẳn 0-9-1 (không phải "phiên bản mới" của nó). Từ RabbitMQ 4.0 là giao thức lõi, có client riêng cho Java/.NET |
| MQTT, STOMP | Qua plugin; dùng cho IoT, web socket |
| Stream protocol | Cho RabbitMQ Streams ([bài 14](14-streams.md)) |

> ⚠️ RabbitMQ 4.0 đã **bỏ classic mirrored queue** (cơ chế HA cũ). Tài liệu/bài viết cũ hướng dẫn `ha-mode: all` không còn áp dụng; HA dùng **quorum queue** ([bài 4](04-queues.md), [bài 15](15-cluster-ha.md)).

### 8. RabbitMQ hay Kafka?

| | RabbitMQ | Kafka |
|---|---|---|
| Mô hình | **Message broker**: định tuyến linh hoạt, message bị xóa sau khi ack | **Log phân tán**: message được giữ theo thời gian/dung lượng, consumer tự giữ offset |
| Định tuyến | Rất mạnh (exchange, binding, pattern, headers) | Theo topic + partition |
| Đọc lại (replay) | Không (trừ Streams) | Có, là tính năng cốt lõi |
| Thứ tự | Theo queue (một consumer); nhiều consumer thì không đảm bảo | Theo partition |
| Thông lượng | Rất tốt (hàng chục nghìn msg/s mỗi queue) | Cực cao (hàng trăm nghìn – triệu msg/s), tối ưu cho luồng lớn |
| Xử lý theo từng message | Mạnh: ack/nack từng message, DLX, TTL, priority, retry | Yếu hơn: offset theo partition, retry/DLQ phải tự xây hoặc dùng framework |
| Hợp với | Task queue, command, event giữa microservice, RPC, luồng nghiệp vụ cần retry/DLQ | Event streaming, log/metric, CDC, analytics, event sourcing, cần replay |

Với bookstore: luồng nghiệp vụ (đặt hàng → giữ kho → email → giao hàng) hợp với RabbitMQ; luồng click/xem sách để làm gợi ý (hàng triệu sự kiện, cần đọc lại) hợp với Kafka. Nhiều hệ thống dùng **cả hai**.

---

## 💻 Code đầu tiên: Hello, RabbitMQ

Gửi và nhận qua default exchange, để thấy luồng tối giản. Queue `hello` tạm thời (không durable).

### Producer

**C#** (RabbitMQ.Client 7, mọi API đều async)

```csharp
using System.Text;
using RabbitMQ.Client;

var factory = new ConnectionFactory
{
    HostName = "localhost",
    UserName = "guest",
    Password = "guest",
    ClientProvidedName = "hello-producer",          // hiện trên Management UI
};

await using var connection = await factory.CreateConnectionAsync();
await using var channel = await connection.CreateChannelAsync();

await channel.QueueDeclareAsync(queue: "hello", durable: false, exclusive: false, autoDelete: false);

var body = Encoding.UTF8.GetBytes("Xin chào RabbitMQ");
await channel.BasicPublishAsync(exchange: "", routingKey: "hello", body: body);
Console.WriteLine("Đã gửi");
```

**Java** (amqp-client 5.x)

```java
import com.rabbitmq.client.*;
import java.nio.charset.StandardCharsets;

public class HelloProducer {
    public static void main(String[] args) throws Exception {
        var factory = new ConnectionFactory();
        factory.setHost("localhost");
        factory.setUsername("guest");
        factory.setPassword("guest");

        try (Connection connection = factory.newConnection("hello-producer");
             Channel channel = connection.createChannel()) {

            channel.queueDeclare("hello", false, false, false, null);   // durable, exclusive, autoDelete, args
            channel.basicPublish("", "hello", null, "Xin chào RabbitMQ".getBytes(StandardCharsets.UTF_8));
            System.out.println("Đã gửi");
        }
    }
}
```

### Consumer

**C#**

```csharp
using System.Text;
using RabbitMQ.Client;
using RabbitMQ.Client.Events;

var factory = new ConnectionFactory { HostName = "localhost", ClientProvidedName = "hello-consumer" };
await using var connection = await factory.CreateConnectionAsync();
await using var channel = await connection.CreateChannelAsync();

await channel.QueueDeclareAsync("hello", durable: false, exclusive: false, autoDelete: false);   // khai báo lại: idempotent

var consumer = new AsyncEventingBasicConsumer(channel);
consumer.ReceivedAsync += async (_, ea) =>
{
    var text = Encoding.UTF8.GetString(ea.Body.Span);
    Console.WriteLine($"Nhận: {text}");
    await channel.BasicAckAsync(ea.DeliveryTag, multiple: false);   // xác nhận đã xử lý xong
};

await channel.BasicConsumeAsync(queue: "hello", autoAck: false, consumer: consumer);
Console.WriteLine("Đang chờ message, Enter để thoát");
Console.ReadLine();
```

**Java**

```java
public class HelloConsumer {
    public static void main(String[] args) throws Exception {
        var factory = new ConnectionFactory();
        factory.setHost("localhost");
        Connection connection = factory.newConnection("hello-consumer");   // không đóng: consumer chạy mãi
        Channel channel = connection.createChannel();

        channel.queueDeclare("hello", false, false, false, null);

        DeliverCallback onDeliver = (consumerTag, delivery) -> {
            var text = new String(delivery.getBody(), StandardCharsets.UTF_8);
            System.out.println("Nhận: " + text);
            channel.basicAck(delivery.getEnvelope().getDeliveryTag(), false);
        };
        channel.basicConsume("hello", false, onDeliver, consumerTag -> {});   // autoAck = false
        System.out.println("Đang chờ message, Ctrl+C để thoát");
    }
}
```

Thử ngay:
1. Chạy consumer, rồi producer: consumer in "Nhận: Xin chào RabbitMQ".
2. Tắt consumer, chạy producer 3 lần. Mở http://localhost:15672 → tab **Queues**: queue `hello` có `Ready = 3`. Bật consumer lại: nhận đủ 3 message. Đó là **tách rời về thời gian**.
3. Sửa consumer: bỏ dòng ack, chạy lại. Trên UI, message chuyển sang cột `Unacked`. Tắt consumer: message quay về `Ready`. Đó là lý do ack quan trọng.

> ☕ **So với Java:** RabbitMQ.Client 7 chuyển hẳn sang **async** (`CreateConnectionAsync`, `BasicPublishAsync`, `ReceivedAsync`); `IModel` cũ được đổi tên thành `IChannel`. Bài viết/StackOverflow dùng `CreateModel()`, `BasicPublish(...)` đồng bộ là của bản 6.x. Client Java thuần vẫn là API đồng bộ (gọi blocking), và dùng tốt với virtual thread.

---

## 🛒 Áp dụng vào bookstore

### Code "trước": gọi đồng bộ mọi nơi

```csharp
public sealed class OrderService(BookstoreDb db, IInventoryClient inventory, IEmailClient email,
                                 ILoyaltyClient loyalty, IAnalyticsClient analytics)
{
    public async Task<long> PlaceOrderAsync(PlaceOrder cmd, CancellationToken ct)
    {
        var order = Order.Create(cmd);
        db.Orders.Add(order);
        await db.SaveChangesAsync(ct);

        await inventory.ReserveAsync(order.Id, order.Lines, ct);        // 120 ms
        await email.SendOrderConfirmationAsync(order, ct);              // 1200 ms, hay timeout
        await loyalty.AddPointsAsync(order.CustomerId, order.Total, ct); // chết → đặt hàng lỗi
        await analytics.TrackAsync("order_placed", order, ct);           // 150 ms
        return order.Id;
    }
}
```

Vấn đề:
- Độ trễ cộng dồn; độ sẵn sàng **nhân** dồn (4 service 99,9% → khoảng 99,6%).
- Email lỗi sau khi đơn đã lưu: trả lỗi cho khách? Khách đặt lại → **đơn trùng**.
- Thêm một bên quan tâm (gợi ý sách) = sửa `OrderService`, deploy lại.

### Sau: publish sự kiện `OrderPlaced`

Giữ kho thường vẫn cần đồng bộ hoặc saga (sẽ bàn ở [bài 17](17-case-study-bookstore.md)). Ở đây tách ba việc **không cần kết quả ngay**: email, điểm thành viên, analytics.

Topology của bài này:

```
OrderService ── publish "order.placed" ──▶ bookstore.events (topic, durable)
                                             ├── order.placed ──▶ notification.order-placed ──▶ NotificationService
                                             ├── order.placed ──▶ loyalty.order-placed      ──▶ LoyaltyService
                                             └── order.#      ──▶ analytics.orders          ──▶ AnalyticsService
```

**C#: phía gửi.** Connection mở một lần, dùng chung (đăng ký singleton); trong bài này dùng một channel duy nhất bảo vệ bằng `SemaphoreSlim`. Cách quản lý connection/channel chuẩn trong ASP.NET Core ở [bài 11](11-dotnet-client-masstransit.md).

```csharp
public sealed record OrderPlaced(long OrderId, long CustomerId, decimal Total, DateTimeOffset PlacedAt);

public sealed class RabbitEventPublisher : IAsyncDisposable
{
    private const string Exchange = "bookstore.events";
    private readonly IConnection _connection;
    private readonly IChannel _channel;
    private readonly SemaphoreSlim _lock = new(1, 1);          // channel không dùng đồng thời

    private RabbitEventPublisher(IConnection connection, IChannel channel) => (_connection, _channel) = (connection, channel);

    public static async Task<RabbitEventPublisher> CreateAsync(ConnectionFactory factory)
    {
        var connection = await factory.CreateConnectionAsync("order-service");
        var channel = await connection.CreateChannelAsync();
        await channel.ExchangeDeclareAsync(Exchange, ExchangeType.Topic, durable: true);
        return new RabbitEventPublisher(connection, channel);
    }

    public async Task PublishAsync<T>(string routingKey, T @event, CancellationToken ct = default)
    {
        var props = new BasicProperties
        {
            ContentType = "application/json",
            DeliveryMode = DeliveryModes.Persistent,           // bài 5 giải thích kỹ
            MessageId = Guid.NewGuid().ToString(),
            Type = typeof(T).Name,
            Timestamp = new AmqpTimestamp(DateTimeOffset.UtcNow.ToUnixTimeSeconds()),
            AppId = "order-service",
        };
        var body = JsonSerializer.SerializeToUtf8Bytes(@event);

        await _lock.WaitAsync(ct);
        try { await _channel.BasicPublishAsync(Exchange, routingKey, mandatory: false, props, body, ct); }
        finally { _lock.Release(); }
    }

    public async ValueTask DisposeAsync()
    {
        await _channel.CloseAsync();
        await _connection.CloseAsync();
    }
}

// OrderService sau khi tách
public sealed class OrderService(BookstoreDb db, IInventoryClient inventory, RabbitEventPublisher events)
{
    public async Task<long> PlaceOrderAsync(PlaceOrder cmd, CancellationToken ct)
    {
        var order = Order.Create(cmd);
        db.Orders.Add(order);
        await db.SaveChangesAsync(ct);
        await inventory.ReserveAsync(order.Id, order.Lines, ct);

        await events.PublishAsync("order.placed",
            new OrderPlaced(order.Id, order.CustomerId, order.Total, DateTimeOffset.UtcNow), ct);
        return order.Id;                                        // ≈ 200 ms thay vì 1,8 s
    }
}
```

> ⚠️ "Lưu DB rồi publish" có lỗ hổng: DB lưu xong mà publish thất bại (broker mất kết nối, app crash) thì sự kiện **mất**, email không bao giờ được gửi. Đây là bài toán **dual write**, giải bằng Transactional Outbox ở [bài 12](12-outbox-inbox.md). Bài 1 chấp nhận lỗ hổng này để giữ code đơn giản.

**Java: phía nhận** (NotificationService), mỗi service tự khai báo queue và binding **của mình**:

```java
public class OrderPlacedEmailConsumer {
    private static final String EXCHANGE = "bookstore.events";
    private static final String QUEUE = "notification.order-placed";
    private static final ObjectMapper JSON = new ObjectMapper().findAndRegisterModules();

    public static void main(String[] args) throws Exception {
        var factory = new ConnectionFactory();
        factory.setHost("localhost");
        Connection connection = factory.newConnection("notification-service");
        Channel channel = connection.createChannel();

        channel.exchangeDeclare(EXCHANGE, BuiltinExchangeType.TOPIC, true);
        channel.queueDeclare(QUEUE, true, false, false, Map.<String, Object>of("x-queue-type", "quorum"));   // durable, quorum (bài 4)
        channel.queueBind(QUEUE, EXCHANGE, "order.placed");
        channel.basicQos(10);                                       // tối đa 10 message chưa ack (bài 6)

        DeliverCallback onDeliver = (tag, delivery) -> {
            long deliveryTag = delivery.getEnvelope().getDeliveryTag();
            try {
                var event = JSON.readValue(delivery.getBody(), OrderPlaced.class);
                sendConfirmationEmail(event);
                channel.basicAck(deliveryTag, false);
            } catch (Exception e) {
                System.err.println("Lỗi xử lý " + delivery.getProperties().getMessageId() + ": " + e.getMessage());
                channel.basicNack(deliveryTag, false, false);       // không requeue; bài 7: đưa sang dead letter
            }
        };
        channel.basicConsume(QUEUE, false, onDeliver, tag -> {});
    }

    record OrderPlaced(long orderId, long customerId, BigDecimal total, OffsetDateTime placedAt) {}

    static void sendConfirmationEmail(OrderPlaced e) { System.out.println("Gửi email xác nhận đơn " + e.orderId()); }
}
```

Để ý những gì chưa giải quyết (và bài nào giải quyết):

| Câu hỏi còn bỏ ngỏ | Bài |
|---|---|
| Publish xong, broker đã thật sự nhận và ghi đĩa chưa? | [5](05-reliable-publishing.md) |
| Email gửi rồi nhưng ack bị mất → gửi email hai lần? | [6](06-reliable-consuming.md), [12](12-outbox-inbox.md) |
| `basicNack(..., false)` thì message đi đâu? Retry thế nào? | [7](07-retry-dead-letter.md) |
| Đổi cấu trúc `OrderPlaced` mà consumer cũ vẫn chạy? | [9](09-message-design.md) |
| DB lưu xong nhưng publish thất bại? | [12](12-outbox-inbox.md) |

### Theo dõi trên Management UI

Sau khi chạy producer và consumer:
- Tab **Exchanges** → `bookstore.events` → mục *Bindings*: thấy ba binding tới ba queue.
- Tab **Queues**: `Ready` (chờ giao), `Unacked` (đã giao, chưa ack), `Total`; biểu đồ *publish rate* / *deliver rate*.
- Tab **Connections**: tên `order-service`, `notification-service` nhờ đã đặt tên connection.
- Thử dừng NotificationService, đặt vài đơn: `notification.order-placed` tăng `Ready`, hai queue kia vẫn về 0. Mỗi subscriber có hàng đợi **riêng**, không ảnh hưởng nhau.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Mở connection cho mỗi message | Chậm, connection churn, broker quá tải | Một connection sống lâu cho mỗi ứng dụng (hoặc một cho publish, một cho consume) |
| Dùng chung một channel từ nhiều thread để publish | Frame đan xen, channel bị đóng vì lỗi giao thức | Mỗi thread một channel, pool channel, hoặc khóa như ví dụ |
| `autoAck: true` cho việc quan trọng | Consumer chết giữa chừng là mất message | Ack thủ công **sau** khi xử lý xong |
| Publish vào exchange chưa có queue nào bind | Message bị bỏ âm thầm | Consumer khai báo queue + binding trước; dùng `mandatory` hoặc alternate exchange ([bài 3](03-exchanges-routing.md), [5](05-reliable-publishing.md)) |
| Gửi file lớn trong message | Tốn RAM broker, chậm cả queue | Lưu file ở object storage, message chỉ chứa ID/đường dẫn |
| Dùng broker cho thứ cần kết quả ngay | Phải chờ phản hồi, phức tạp vô ích | Gọi đồng bộ; broker cho việc "báo tin" |
| Không đặt tên connection | Không biết connection nào của service nào khi điều tra | `ClientProvidedName` / `newConnection("tên")` |
| Dùng tài khoản `guest` ngoài môi trường local | Mặc định `guest` chỉ đăng nhập từ localhost; mở ra là lỗ hổng | Tạo user riêng cho từng ứng dụng, quyền theo vhost ([bài 16](16-operations-security.md)) |

---

## 💼 Câu hỏi phỏng vấn

**1. Vì sao dùng message broker thay vì gọi HTTP giữa các service?**
<details><summary>Đáp án</summary>

Tách rời về thời gian (bên nhận không cần sống lúc gửi), vị trí (bên gửi không cần biết ai nhận, thêm subscriber không sửa bên gửi) và tải (queue hấp thụ đỉnh tải). Đổi lại: nhất quán sau, thêm hệ thống để vận hành, phải xử lý mất/trùng/thứ tự message, khó debug hơn. Dùng khi bên gửi không cần kết quả ngay.
</details>

**2. Trong AMQP 0-9-1, producer gửi message vào đâu? Exchange có lưu message không?**
<details><summary>Đáp án</summary>

Producer gửi tới **exchange** kèm routing key; exchange định tuyến tới 0..n queue theo loại exchange và binding. Exchange không lưu message; nếu không queue nào khớp, message bị bỏ (trừ khi đặt cờ `mandatory` để nhận lại, hoặc cấu hình alternate exchange). Queue mới là nơi lưu message.
</details>

**3. "Gửi thẳng vào queue" bằng `BasicPublish("", "hello")` thực chất là gì?**
<details><summary>Đáp án</summary>

Gửi vào **default exchange** (tên rỗng, loại direct). Mọi queue tự động được bind vào default exchange với routing key bằng tên queue, nên message đến đúng queue `hello`.
</details>

**4. Connection và channel khác nhau thế nào? Vì sao không mở connection cho mỗi message?**
<details><summary>Đáp án</summary>

Connection là một kết nối TCP (có xác thực, có thể TLS), tạo đắt; channel là kết nối ảo nhẹ chạy trên connection, nhiều channel dùng chung một connection. Mở connection cho mỗi message tốn bắt tay TCP/TLS/xác thực, gây connection churn làm broker quá tải. Nên giữ một connection sống lâu và dùng channel sống lâu; không dùng đồng thời một channel từ nhiều thread để publish.
</details>

**5. Ack là gì? `autoAck = true` nguy hiểm ở đâu?**
<details><summary>Đáp án</summary>

Ack là xác nhận của consumer rằng message đã xử lý xong, khi đó broker mới xóa message. Với `autoAck = true`, broker coi message đã xong ngay khi gửi đi; consumer crash giữa chừng thì message mất. Ack thủ công sau khi xử lý cho ngữ nghĩa at-least-once (có thể giao lại nên consumer cần idempotent).
</details>

**6. Khi nào chọn RabbitMQ, khi nào chọn Kafka?**
<details><summary>Đáp án</summary>

RabbitMQ: định tuyến linh hoạt, xử lý theo từng message (ack/nack, retry, DLX, TTL, priority), task queue, command, event nghiệp vụ giữa microservice, RPC. Kafka: luồng sự kiện khối lượng rất lớn, cần giữ lâu và đọc lại (replay), event sourcing, CDC, analytics, thứ tự theo partition. Nhiều hệ thống dùng cả hai.
</details>

**7. Point-to-point và publish/subscribe được làm thế nào trong RabbitMQ?**
<details><summary>Đáp án</summary>

Point-to-point: nhiều consumer cùng đọc **một** queue (competing consumers), mỗi message chỉ một consumer xử lý. Publish/subscribe: exchange (fanout/topic) copy message vào **nhiều** queue, mỗi subscriber một queue riêng; trong mỗi queue lại có thể có nhiều consumer cạnh tranh để scale.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Chạy Hello producer/consumer ở cả C# và Java. Gửi từ C#, nhận bằng Java và ngược lại (chú ý encoding UTF-8).
2. Làm lại ba bước "Thử ngay": quan sát `Ready`, `Unacked` trên Management UI.

**Trung bình**
3. Dựng topology `bookstore.events` của bài: một producer (C#), ba consumer (một C#, hai Java). Dừng một consumer, đặt 10 đơn, xác nhận hai queue kia không bị ảnh hưởng.
4. Chạy **hai** instance NotificationService cùng đọc `notification.order-placed`, gửi 20 message. Quan sát message được chia thế nào giữa hai instance.

**Nâng cao**
5. Viết producer gửi 10.000 message theo hai cách: mở connection mới cho mỗi message, và dùng một connection + một channel. Đo thời gian, và quan sát tab **Overview** (connection churn) trong lúc chạy.
6. Thêm `CorrelationId` lấy từ `Activity.Current?.TraceId` (C#) / MDC (Java) vào message, và in ra ở consumer. Đây là bước đầu để trace một đơn hàng xuyên qua các service ([bài 16](16-operations-security.md)).

---

## 🔗 Tài liệu tham khảo

- [RabbitMQ: AMQP 0-9-1 Model Explained](https://www.rabbitmq.com/tutorials/amqp-concepts)
- [RabbitMQ Tutorials: "Hello World!" (.NET, Java)](https://www.rabbitmq.com/tutorials)
- [RabbitMQ: Connections](https://www.rabbitmq.com/docs/connections) · [Channels](https://www.rabbitmq.com/docs/channels)
- [RabbitMQ .NET Client API Guide](https://www.rabbitmq.com/client-libraries/dotnet-api-guide) · [Java Client API Guide](https://www.rabbitmq.com/client-libraries/java-api-guide)
- [RabbitMQ 4.0 release notes / What's new](https://www.rabbitmq.com/docs/whats-new)
- Gregor Hohpe, Bobby Woolf: *Enterprise Integration Patterns* (2003), chương Messaging Systems
- Liên quan trong repo: [Spring bài 10](../02-spring-boot/10-async-messaging.md) · [ASP.NET Core bài 11](../08-aspnet-core/11-background-messaging.md) · [Observer](../06-design-patterns/19-observer.md)
