# Bài 14: RabbitMQ Streams 🔵

> Chuyên đề: RabbitMQ · [← Bài trước](13-testing.md) · [Roadmap](ROADMAP.md) · [Bài sau →](15-cluster-ha.md)

> **Bối cảnh:** Team Search viết lại bộ đánh chỉ mục sách và đơn hàng; họ cần **đọc lại toàn bộ** sự kiện `sales.*` của 30 ngày qua để dựng lại chỉ mục. Nhưng queue thì xóa message ngay sau khi ack: sự kiện tuần trước đã biến mất. Team Analytics thì có 6 job khác nhau cùng muốn đọc **mọi** sự kiện, mỗi job một tốc độ; tạo 6 queue sao chép cùng dữ liệu thấy lãng phí. Đây là những bài toán của **log**, không phải của queue. RabbitMQ có sẵn một kiểu dữ liệu cho việc đó: **Streams**.

## 🎯 Mục tiêu

- Hiểu stream khác queue thế nào: log chỉ ghi thêm, đọc **không xóa**, đọc lại từ **offset** bất kỳ.
- Cấu hình giữ dữ liệu (retention) theo dung lượng và thời gian.
- Dùng stream qua **AMQP 0-9-1** (client quen thuộc) và qua **stream protocol** (client chuyên dụng, nhanh hơn, có offset tracking, khử trùng).
- Biết **super stream** (phân vùng), **single active consumer** cho stream, **lọc** (filtering).
- So sánh với Kafka và chọn đúng giữa quorum queue và stream.

## 🧰 Chuẩn bị

- Quorum queue và các loại queue ở [bài 4](04-queues.md).
- Bật plugin và mở cổng stream trong Docker Compose ([bài 2](02-setup-tools.md)):

```yaml
services:
  rabbitmq:
    image: rabbitmq:4-management
    hostname: rabbitmq
    ports: ["5672:5672", "15672:15672", "5552:5552"]       # 5552: stream protocol
    volumes:
      - ./rabbitmq/enabled_plugins:/etc/rabbitmq/enabled_plugins:ro
      - ./rabbitmq/stream.conf:/etc/rabbitmq/conf.d/30-stream.conf:ro
```

```erlang
%% enabled_plugins
[rabbitmq_management,rabbitmq_prometheus,rabbitmq_stream,rabbitmq_stream_management].
```

```ini
# stream.conf: client stream kết nối lại theo địa chỉ node "quảng bá"; trong Docker phải là địa chỉ máy host thấy được
stream.advertised_host = localhost
stream.advertised_port = 5552
```

> ⚠️ Thiếu `stream.advertised_host`, client stream chạy ngoài Docker sẽ nhận địa chỉ `rabbitmq` (hostname container) từ broker và không kết nối được. Đây là lỗi hay gặp nhất khi thử stream lần đầu.

---

## 📚 Lý thuyết

### 1. Stream là gì?

```
Queue (classic/quorum)                       Stream
┌───┬───┬───┬───┐                            ┌───┬───┬───┬───┬───┬───┬───┬───┐
│ 5 │ 6 │ 7 │ 8 │ ◀── ack thì xóa            │ 0 │ 1 │ 2 │ 3 │ 4 │ 5 │ 6 │ 7 │ ◀── chỉ ghi thêm vào cuối
└───┴───┴───┴───┘                            └───┴───┴───┴───┴───┴───┴───┴───┘
  mỗi message tới MỘT consumer                  ▲           ▲               ▲
                                              Job A       Job B           Search
                                              (offset 0)  (offset 3)      (offset 7)
                                              mỗi consumer tự giữ vị trí đọc; đọc không xóa
```

| | Queue | Stream |
|---|---|---|
| Đọc có xóa không | Có (sau ack) | **Không** |
| Nhiều consumer đọc cùng dữ liệu | Cần nhiều queue (mỗi bên một bản sao) | Một stream, mỗi consumer một offset |
| Đọc lại quá khứ | Không | Có, từ đầu, từ offset, từ thời điểm |
| Dữ liệu bị xóa khi | Được ack | Vượt **retention** (dung lượng / tuổi) |
| Retry, DLX, TTL theo message, priority | Có | **Không** (consumer tự xử lý lỗi) |
| Nhân bản | Quorum: Raft | Có (leader + replica) |

Stream luôn bền và được nhân bản như quorum queue. Dữ liệu được ghi theo **segment** trên đĩa; retention xóa nguyên segment cũ.

### 2. Retention

| Tham số (khi khai báo) | Ý nghĩa | Ví dụ |
|---|---|---|
| `x-max-length-bytes` | Tổng dung lượng tối đa | `20000000000` (20 GB) |
| `x-max-age` | Tuổi tối đa của dữ liệu | `"30D"`, `"12h"` (đơn vị Y, M, D, h, m, s) |
| `x-stream-max-segment-size-bytes` | Kích thước mỗi segment (mặc định 500 MB) | Segment nhỏ hơn thì retention xóa "mịn" hơn |

Hai tham số đầu cũng đặt được bằng **policy** (`max-length-bytes`, `max-age`), nên đổi được lúc chạy. Luôn đặt ít nhất một giới hạn: stream không retention sẽ lớn mãi tới khi hết đĩa.

### 3. Hai cách dùng stream

| | Qua AMQP 0-9-1 | Qua stream protocol (cổng 5552) |
|---|---|---|
| Client | RabbitMQ.Client, amqp-client, Spring AMQP: client bạn đã dùng | Client riêng: `RabbitMQ.Stream.Client` (.NET), `stream-client` (Java), Spring AMQP có module `spring-rabbit-stream` |
| Thông lượng | Tốt | **Cao hơn nhiều** (gửi/nhận theo lô, ít overhead) |
| Đọc từ offset | Tham số consumer `x-stream-offset` | Có |
| Lưu offset phía server | Không: tự lưu (DB...) | **Có**: theo **tên consumer** |
| Khử trùng khi publish | Không | **Có**: theo tên producer + `publishingId` tăng dần |
| Super stream, single active consumer, filtering | Hạn chế | Đầy đủ |
| Publish qua exchange | **Có**: stream được bind vào exchange như queue | Publish thẳng vào stream (hoặc super stream) |

Cách phối hợp hay dùng: **producer vẫn publish vào exchange qua AMQP** như trước (không đổi gì), stream được **bind** vào exchange để làm "nhánh lưu trữ"; consumer cần tốc độ/offset tracking thì đọc bằng stream protocol.

### 4. Đọc từ đâu: offset specification

| Giá trị | Ý nghĩa |
|---|---|
| `first` | Từ message cũ nhất còn trong stream |
| `last` | Từ **chunk** cuối cùng (vài message gần nhất) |
| `next` | Chỉ message mới từ bây giờ |
| số `N` | Từ offset N |
| thời điểm | Từ message ghi sau thời điểm đó |
| khoảng (`"1h"`, qua AMQP) | Từ message trong 1 giờ gần nhất |

**Offset tracking**: consumer phải nhớ đã đọc tới đâu để khởi động lại không đọc lại từ đầu. Qua stream protocol, consumer có **tên** (`reference`) và lưu offset lên server (tự động định kỳ hoặc thủ công). Qua AMQP, bạn tự lưu offset (thường trong DB của consumer, cùng transaction với kết quả xử lý: lúc đó chính offset là cơ chế chống trùng).

### 5. Super stream, single active consumer, filtering

**Super stream** = một stream logic gồm nhiều **partition** (mỗi partition là một stream). Producer chọn partition theo **khóa** (hash của `orderId`), nên mọi sự kiện của cùng một đơn nằm trong cùng partition, **đúng thứ tự**. Giống topic có partition của Kafka.

```
super stream "sales-orders" (3 partition)
  orderId hash → sales-orders-0 ──▶ consumer instance A (active)  / B (chờ)
               → sales-orders-1 ──▶ consumer instance B (active)  / C (chờ)
               → sales-orders-2 ──▶ consumer instance C (active)  / A (chờ)
```

**Single active consumer** cho stream: nhiều instance cùng tên consumer, mỗi partition chỉ một instance đọc tại một thời điểm; instance chết thì instance khác tiếp quản **từ offset đã lưu**. Kết hợp super stream + SAC = scale ngang mà vẫn giữ thứ tự theo khóa.

**Filtering** (RabbitMQ 3.13+): producer gắn giá trị lọc (ví dụ mã tỉnh), broker chỉ gửi các chunk **có thể** chứa giá trị đó (dùng bloom filter). Giảm băng thông khi consumer chỉ cần một phần nhỏ; client vẫn phải lọc lại từng message vì có thể có dương tính giả.

### 6. Stream hay quorum queue? Stream hay Kafka?

| Nhu cầu | Chọn |
|---|---|
| Xử lý từng việc, cần retry, DLQ, TTL, ack từng message | **Quorum queue** |
| Nhiều consumer (≥ 3–4) cùng đọc toàn bộ dữ liệu | **Stream** |
| Đọc lại quá khứ, dựng lại read model/chỉ mục, audit | **Stream** |
| Khối lượng rất lớn, giữ dữ liệu hàng tháng, hệ sinh thái stream processing (Kafka Streams, Flink, Connect) | **Kafka** |
| Đã vận hành RabbitMQ, nhu cầu log vừa phải | Stream (khỏi thêm một hệ thống) |

| | RabbitMQ Streams | Kafka |
|---|---|---|
| Mô hình | Log, offset, partition qua super stream | Log, offset, partition |
| Kết hợp với queue/exchange | Cùng một broker, bind vào exchange | Hệ thống riêng |
| Hệ sinh thái | Nhỏ hơn | Rất lớn (Connect, Streams, ksqlDB, Schema Registry) |
| Lưu trữ dài hạn quy mô lớn | Được, nhưng ít phổ biến | Thế mạnh (kể cả tiered storage) |

---

## 💻 Code

### Tạo stream và bind vào exchange (AMQP, C#)

```csharp
await channel.QueueDeclareAsync("sales.events.log", durable: true, exclusive: false, autoDelete: false,
    arguments: new Dictionary<string, object?>
    {
        ["x-queue-type"] = "stream",
        ["x-max-age"] = "30D",
        ["x-max-length-bytes"] = 20_000_000_000L,
    });
await channel.QueueBindAsync("sales.events.log", "sales.events", "#");   // mọi sự kiện bán hàng được ghi vào log
```

Producer không đổi gì: vẫn publish vào `sales.events`; message được copy vào cả các queue nghiệp vụ lẫn stream.

### Đọc stream qua AMQP (C#)

```csharp
await channel.BasicQosAsync(0, prefetchCount: 500, global: false);        // ⚠️ bắt buộc có prefetch khi đọc stream
var consumer = new AsyncEventingBasicConsumer(channel);
consumer.ReceivedAsync += async (_, ea) =>
{
    var offset = Convert.ToInt64(ea.BasicProperties.Headers!["x-stream-offset"]);   // offset của message
    await indexer.IndexAsync(ea.BasicProperties.Type, ea.Body, offset);             // lưu offset cùng kết quả
    await channel.BasicAckAsync(ea.DeliveryTag, false);                             // ack để broker gửi tiếp (không xóa gì)
};

long? lastOffset = await indexer.GetLastOffsetAsync();
await channel.BasicConsumeAsync("sales.events.log", autoAck: false, consumerTag: "",
    noLocal: false, exclusive: false,
    arguments: new Dictionary<string, object?>
    {
        ["x-stream-offset"] = lastOffset is { } o ? o + 1 : "first",   // tiếp từ chỗ đã dừng, hoặc từ đầu
    },
    consumer);
```

- Qua AMQP, ack trên stream chỉ dùng để **điều tiết luồng** (prefetch), không xóa message.
- Lưu offset vào DB cùng transaction với kết quả xử lý: khởi động lại đọc từ `offset + 1`, không mất, không trùng.

### Stream protocol: Java (`stream-client`)

```java
Environment env = Environment.builder()
        .uri("rabbitmq-stream://admin:admin-dev-pass@localhost:5552/bookstore")
        .build();

env.streamCreator()
   .stream("sales.events.log")
   .maxAge(Duration.ofDays(30))
   .maxLengthBytes(ByteCapacity.GB(20))
   .create();                                     // idempotent nếu stream đã có cùng cấu hình

// Producer có tên + publishingId tăng dần → broker bỏ bản trùng khi gửi lại
Producer producer = env.producerBuilder()
        .stream("sales.events.log")
        .name("order-service-log")
        .build();

long publishingId = outboxRow.sequence();         // ví dụ: số thứ tự của dòng outbox (bài 12)
producer.send(producer.messageBuilder()
                .publishingId(publishingId)
                .properties().messageId(outboxRow.id().toString()).messageBuilder()
                .addData(outboxRow.payload().getBytes(StandardCharsets.UTF_8))
                .build(),
        status -> { if (!status.isConfirmed()) log.warn("Chưa ghi được {}", publishingId); });

// Consumer có tên + tự lưu offset lên server
Consumer consumer = env.consumerBuilder()
        .stream("sales.events.log")
        .name("search-indexer")                   // offset lưu theo tên này
        .offset(OffsetSpecification.first())      // chỉ dùng khi CHƯA có offset đã lưu
        .autoTrackingStrategy().builder()         // lưu offset định kỳ
        .messageHandler((context, message) -> indexer.index(message.getBodyAsBinary()))
        .build();
```

> 💡 Với `autoTrackingStrategy`, offset được lưu định kỳ, nên khi khởi động lại có thể đọc lại một ít message cuối: handler vẫn cần idempotent (ghi chỉ mục theo ID là idempotent tự nhiên). Muốn chặt hơn, dùng `manualTrackingStrategy()` và gọi `context.storeOffset()` sau khi xử lý.

### Stream protocol: C# (`RabbitMQ.Stream.Client`)

```csharp
var system = await StreamSystem.Create(new StreamSystemConfig
{
    UserName = "admin", Password = "admin-dev-pass", VirtualHost = "bookstore",
    Endpoints = [new IPEndPoint(IPAddress.Loopback, 5552)],
});

var consumer = await Consumer.Create(new ConsumerConfig(system, "sales.events.log")
{
    Reference = "search-indexer",                         // tên consumer: offset lưu theo tên này
    OffsetSpec = new OffsetTypeFirst(),
    MessageHandler = async (stream, rawConsumer, ctx, message) =>
    {
        await indexer.IndexAsync(message.Data.Contents.ToArray());
        if (ctx.Offset % 1000 == 0) await rawConsumer.StoreOffset(ctx.Offset);   // lưu offset mỗi 1000 message
    },
});
```

> ⚠️ API của client stream .NET thay đổi giữa các phiên bản (lớp "reliable" `Producer`/`Consumer` so với lớp cấp thấp). Đối chiếu README của phiên bản bạn dùng.

**Spring**: module `spring-rabbit-stream` cung cấp `RabbitStreamTemplate` và listener container cho stream (`@RabbitListener` với container factory kiểu stream), có hỗ trợ lưu offset theo tên consumer.

---

## 🛒 Áp dụng vào bookstore

| Nhu cầu | Giải pháp |
|---|---|
| Dựng lại chỉ mục tìm kiếm từ 30 ngày sự kiện | Stream `sales.events.log` bind `#` vào `sales.events`, retention 30 ngày/20 GB; Search đọc từ `first` với consumer tên mới, chạy xong thì chuyển sang chế độ theo dõi thời gian thực |
| 6 job analytics đọc mọi sự kiện, mỗi job một tốc độ | Cùng một stream, 6 consumer tên khác nhau; không cần 6 queue |
| Audit: "đơn 1042 đã trải qua những sự kiện nào?" | Đọc stream theo thời điểm, lọc theo `orderId`; hoặc (tốt hơn) consumer audit ghi vào DB có index |
| Xử lý theo thứ tự từng đơn với nhiều instance | Super stream phân vùng theo `orderId` + single active consumer |
| Gửi email, giao hàng, cộng điểm | **Vẫn là quorum queue**: cần retry, DLQ, ack từng việc |

```
OrderService ──▶ sales.events (topic)
                    ├── order.placed ──▶ notification.sales-order-placed  (quorum: xử lý việc)
                    ├── order.paid   ──▶ shipping.sales-order-paid        (quorum: xử lý việc)
                    └── #            ──▶ sales.events.log (stream, 30 ngày) ──▶ search-indexer, analytics-*, audit
```

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Không đặt retention | Stream lớn tới khi hết đĩa | `x-max-age` và/hoặc `x-max-length-bytes` |
| Thiếu `stream.advertised_host` trong Docker | Client stream không kết nối được | Đặt host/port mà client thấy được |
| Đọc stream qua AMQP không có prefetch | Lỗi khi consume | `BasicQos` với prefetch hợp lý |
| Dùng stream cho việc cần retry/DLQ | Phải tự xây toàn bộ cơ chế lỗi | Quorum queue cho xử lý việc |
| Không lưu offset (hoặc chỉ lưu trong RAM) | Khởi động lại đọc từ đầu hoặc bỏ sót | Lưu offset theo tên (stream protocol) hoặc trong DB cùng kết quả |
| `OffsetSpecification.first()` nghĩ là luôn đọc từ đầu | Với consumer có tên đã lưu offset, client tiếp tục từ offset đã lưu | Đổi tên consumer khi muốn đọc lại từ đầu |
| Handler không idempotent | Trùng khi đọc lại phần cuối sau khởi động | Ghi theo khóa, hoặc lưu offset cùng transaction |
| Dùng stream thay Kafka cho nhu cầu stream processing lớn | Thiếu hệ sinh thái | Kafka khi cần Connect/Streams/lưu trữ dài hạn lớn |

---

## 💼 Câu hỏi phỏng vấn

**1. Stream khác queue thế nào?**
<details><summary>Đáp án</summary>

Stream là log chỉ ghi thêm, bền và nhân bản; đọc không xóa, mỗi consumer giữ offset riêng, đọc lại được từ đầu, từ offset hoặc thời điểm; dữ liệu bị xóa theo retention (dung lượng/tuổi). Queue xóa message sau ack, mỗi message tới một consumer, có retry/DLX/TTL/priority.
</details>

**2. Khi nào dùng stream thay vì quorum queue?**
<details><summary>Đáp án</summary>

Khi nhiều consumer cần đọc cùng toàn bộ dữ liệu, cần đọc lại quá khứ (dựng lại read model, chỉ mục, audit), hoặc thông lượng rất cao với fan-out lớn. Việc cần xử lý từng message với retry, DLQ, ack thì dùng quorum queue.
</details>

**3. Dùng stream qua AMQP và qua stream protocol khác nhau thế nào?**
<details><summary>Đáp án</summary>

Qua AMQP: dùng client quen thuộc, publish qua exchange, đọc với `x-stream-offset` và bắt buộc có prefetch, tự lưu offset. Qua stream protocol (cổng 5552, client riêng): thông lượng cao hơn nhiều, lưu offset phía server theo tên consumer, khử trùng khi publish theo tên producer + publishingId, đầy đủ super stream, single active consumer, filtering.
</details>

**4. Super stream là gì? Giải quyết vấn đề gì?**
<details><summary>Đáp án</summary>

Stream logic gồm nhiều partition (mỗi partition một stream), producer chọn partition theo hash của khóa. Cho phép scale ngang (nhiều consumer, mỗi partition một consumer active nhờ single active consumer) mà vẫn giữ thứ tự theo khóa, tương tự partition của Kafka.
</details>

**5. RabbitMQ Streams có thay thế được Kafka không?**
<details><summary>Đáp án</summary>

Với nhu cầu log vừa phải (replay, fan-out lớn, audit) trong hệ thống đã dùng RabbitMQ thì có thể, tránh thêm một hệ thống. Kafka vẫn mạnh hơn ở hệ sinh thái (Connect, Streams, Schema Registry, tích hợp phân tích), lưu trữ dài hạn quy mô rất lớn, và là chuẩn de facto cho event streaming.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Bật plugin stream, tạo `sales.events.log` bind `#` vào `sales.events`, publish 1.000 sự kiện; đọc bằng AMQP từ `first`, rồi từ offset 500.
2. Đặt policy `max-age` 1 phút với segment nhỏ, quan sát dữ liệu cũ bị xóa trên Management UI.

**Trung bình**
3. Dùng client stream (Java hoặc C#) với consumer có tên, lưu offset; dừng ở giữa, khởi động lại, xác nhận đọc tiếp đúng chỗ. Đổi tên consumer để đọc lại từ đầu.
4. Viết "search-indexer" đọc stream qua AMQP, lưu offset vào PostgreSQL cùng transaction với dữ liệu chỉ mục; chứng minh không trùng, không mất khi kill giữa chừng.

**Nâng cao**
5. Tạo super stream 3 partition (`rabbitmq-streams add_super_stream sales-orders --partitions 3`), publish sự kiện với khóa `orderId`, chạy 3 instance consumer với single active consumer; kill một instance và quan sát partition được tiếp quản.
6. So sánh thông lượng bằng PerfTest (AMQP vào quorum queue) và Stream PerfTest (stream protocol vào stream) trên cùng máy; ghi nhận xét.

---

## 🔗 Tài liệu tham khảo

- [RabbitMQ: Streams and Super Streams](https://www.rabbitmq.com/docs/streams) · [Stream plugin](https://www.rabbitmq.com/docs/stream)
- [RabbitMQ: Stream filtering (blog)](https://www.rabbitmq.com/blog/2023/10/16/stream-filtering)
- [RabbitMQ Stream Java Client](https://rabbitmq.github.io/rabbitmq-stream-java-client/stable/htmlsingle/) · [RabbitMQ Stream .NET Client](https://github.com/rabbitmq/rabbitmq-stream-dotnet-client)
- [Spring AMQP: Using the RabbitMQ Stream Plugin](https://docs.spring.io/spring-amqp/reference/stream.html)
- [Stream PerfTest](https://rabbitmq.github.io/rabbitmq-stream-perf-test/stable/htmlsingle/)
- Liên quan trong repo: [Bài 4: Queue](04-queues.md) · [Bài 12: Outbox](12-outbox-inbox.md) · [Bài 1: RabbitMQ vs Kafka](01-broker-amqp-fundamentals.md)
