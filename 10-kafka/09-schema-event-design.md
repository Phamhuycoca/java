# Bài 9: Schema & thiết kế event ⭐

> Chuyên đề: Kafka · [← Bài trước](08-exactly-once-transactions.md) · [Roadmap](ROADMAP.md) · [Bài sau →](10-spring-kafka.md)

> **Bối cảnh:** Topic `sales.order-events` của bookstore dùng JSON "tự do". Một ngày, team Sales đổi tên trường `totalAmount` thành `total` cho gọn. Consumer Java của Analytics không báo lỗi gì, chỉ âm thầm nhận `null` và tính doanh thu bằng 0 suốt 6 giờ. RecommendationService (.NET) thì ném `JsonException` cho mọi bản ghi mới. Hai tuần sau, một service thử nghiệm ghi bản ghi Protobuf vào chính topic đó, và mọi consumer JSON gặp poison pill ([bài 7](07-error-handling-retry-dlt.md)). Team họp và đưa ra ba câu hỏi: dữ liệu trên topic phải tuân theo **hợp đồng** nào, ai **kiểm tra** hợp đồng trước khi deploy, và làm sao **thay đổi** hợp đồng mà không làm vỡ 6 service đang đọc? Bài này trả lời bằng thiết kế event, **Schema Registry** và quy tắc **tiến hóa schema**.

## 🎯 Mục tiêu

- Phân biệt **event, command, state**; event mỏng và event dày; khi nào dùng loại nào trên Kafka.
- Quyết định **một hay nhiều loại event trong một topic**; chọn key và header.
- So sánh **JSON, JSON Schema, Avro, Protobuf**.
- Hiểu **Schema Registry**: wire format, subject, version, **compatibility mode** và thứ tự nâng cấp producer/consumer.
- Nắm **quy tắc tiến hóa** schema an toàn; quy trình cho thay đổi phá vỡ (topic `.v2`).
- Dùng Protobuf + Schema Registry với Confluent.Kafka (C#) và Spring Kafka (Java); kiểm tra tương thích trong CI.

## 🧰 Chuẩn bị

- Schema Registry trong compose ở [bài 2](02-setup-tools.md) (`http://localhost:8081`).
- C#: `Confluent.SchemaRegistry.Serdes.Protobuf`, `Google.Protobuf`, `Grpc.Tools` (sinh code từ `.proto`).
- Java: `io.confluent:kafka-protobuf-serializer` (repository Maven của Confluent), plugin sinh code Protobuf.
- Thiết kế message tổng quát (command vs event, envelope, versioning): [RabbitMQ bài 9](../09-rabbitmq/09-message-design.md).

---

## 📚 Lý thuyết

### 1. Event, command, state

| Loại | Ý nghĩa | Ví dụ | Trên Kafka |
|---|---|---|---|
| **Event** | Sự thật đã xảy ra, thì quá khứ, bất biến | `OrderPlaced`, `PaymentSucceeded` | Loại phổ biến nhất; topic `delete` theo retention |
| **Command** | Yêu cầu một service làm gì đó, có thể bị từ chối | `CreateShipment`, `SendEmail` | Làm được, nhưng RabbitMQ/HTTP thường hợp hơn ([bài 1](01-kafka-fundamentals.md), mục 10) |
| **State / snapshot** | Trạng thái đầy đủ hiện tại của một thực thể | `Book { id, title, price, stock }` | Topic **compacted** theo ID ([bài 4](04-storage-retention-compaction.md)) |

Với event, có hai kiểu nội dung:

| Kiểu | Nội dung | Ưu | Nhược |
|---|---|---|---|
| **Event notification** (mỏng) | Chỉ ID và loại: `{ orderId, type: "placed" }` | Nhỏ, ít lộ dữ liệu | Consumer phải gọi ngược API để lấy chi tiết → coupling, tải dồn về service nguồn, không replay được đúng trạng thái lúc đó |
| **Event-carried state transfer** (dày) | Đủ dữ liệu cho consumer chính: dòng hàng, tổng tiền, địa chỉ giao | Consumer tự chủ, replay được | Lớn hơn, schema phải thiết kế kỹ, cẩn thận dữ liệu cá nhân |

Trên Kafka, nơi consumer đọc lại lịch sử hàng tháng sau, **event dày vừa đủ** thường là lựa chọn đúng: gọi ngược API lúc replay sẽ lấy trạng thái **hiện tại**, không phải trạng thái lúc sự kiện xảy ra.

### 2. Một hay nhiều loại event trong một topic?

| Cách | Khi nào | Lưu ý |
|---|---|---|
| **Mỗi loại một topic** (`sales.order-placed`, `sales.order-paid`) | Các loại độc lập, consumer thường chỉ cần một loại | **Mất thứ tự** giữa các loại: `paid` có thể được xử lý trước `placed` |
| **Nhiều loại liên quan trong một topic** (`sales.order-events`) | Các sự kiện thuộc **vòng đời của cùng một thực thể** và thứ tự giữa chúng quan trọng | Cùng key (`orderId`) → cùng partition → đúng thứ tự; cần cách biểu diễn nhiều loại trong schema |

Quy tắc của bookstore: **topic theo thực thể và vòng đời**, gom các event cần thứ tự với nhau; tách các luồng có tốc độ, retention hay quyền truy cập khác nhau.

Biểu diễn nhiều loại event trong một topic khi dùng Schema Registry:

| Cách | Mô tả |
|---|---|
| **Wrapper + `oneof`/union** | Một message bao (`OrderEvent`) chứa `oneof payload { OrderPlaced; OrderPaid; ... }`. Một schema cho cả topic, dùng `TopicNameStrategy` mặc định. Dùng trong bài này |
| `TopicRecordNameStrategy` | Mỗi loại một schema riêng, subject = `<topic>-<tên record>`; registry cho phép nhiều schema trong một topic |
| Avro union ở cấp cao nhất / schema references | Tương tự wrapper, theo kiểu Avro |

### 3. Key, header và envelope

| Vị trí | Nội dung | Lý do |
|---|---|---|
| **Key** | ID thực thể (`orderId`) | Partition, thứ tự, compaction ([bài 3](03-topics-partitions-replication.md)) |
| **Header** | `event-id`, `event-type`, `traceparent`, `content-type`, `source` | Đọc được mà **không cần deserialize** value: routing, lọc, chống trùng, tracing, DLT |
| **Value** | Dữ liệu nghiệp vụ theo schema | |

Header là dữ liệu phụ trợ, không thay thế schema: thông tin nghiệp vụ nằm trong value.

**CloudEvents** (chuẩn của CNCF) định nghĩa bộ thuộc tính chung cho event và cách gắn vào Kafka. Ở **binary mode**, thuộc tính nằm trong header có tiền tố `ce_`:

```
ce_specversion: 1.0
ce_id:          0193f2a1-7c4e-7b55-9f2c-1d2e3f4a5b6c
ce_source:      /bookstore/order-service
ce_type:        bookstore.sales.order.placed.v1
ce_time:        2026-12-21T08:15:30Z
content-type:   application/x-protobuf
key:            order-1001
value:          <bytes Protobuf>
```

Dùng CloudEvents khi cần tương tác với hệ thống bên ngoài hoặc nền tảng hỗ trợ sẵn (Knative, Azure Event Grid, Dapr). Trong nội bộ, một bộ header tự định nghĩa nhất quán cũng đủ.

### 4. Chọn định dạng

| | JSON (tự do) | JSON Schema | Avro | Protobuf |
|---|---|---|---|---|
| Kích thước | Lớn | Lớn | Nhỏ (không lưu tên trường) | Nhỏ |
| Đọc bằng mắt | ✅ | ✅ | ❌ (cần công cụ) | ❌ (cần công cụ) |
| Có schema bắt buộc | ❌ | ✅ | ✅ | ✅ |
| Kiểm tra tương thích tự động | ❌ | ✅ (hạn chế hơn) | ✅ (mạnh nhất, nguồn gốc của Schema Registry) | ✅ |
| Sinh code | ❌ | Có công cụ | Java tốt; .NET có `Apache.Avro` / avrogen | Rất tốt cho cả C# và Java (`protoc`) |
| Phổ biến trong hệ Kafka | Cao | Trung bình | Rất cao | Cao, tăng dần |

Bookstore chọn **Protobuf**: sinh code tốt ở cả hai nhánh C# và Java, team đã quen từ gRPC. Avro cũng là lựa chọn rất tốt, nhất là khi pipeline dữ liệu (Kafka Connect, data lake) đã dùng Avro. JSON tự do chỉ nên dùng khi có contract test chặt chẽ ([bài 13](13-testing.md)).

### 5. Schema Registry

```
Producer                          Schema Registry                         Consumer
  serialize(OrderEvent)  ──① đăng ký/tra cứu schema──▶  subject "sales.order-events.v2-value"
                         ◀── schema id = 42 ──────────   version 1, 2, 3...
  gửi: [0][00 00 00 2A][protobuf index][payload]                      đọc byte 1..4 → id 42
         ▲ magic byte  ▲ schema id (4 byte)                            ──② lấy schema 42 (cache)──▶
                                                                       deserialize theo schema
```

| Khái niệm | Ý nghĩa |
|---|---|
| **Subject** | Tên nhóm phiên bản schema; mặc định `<topic>-key` và `<topic>-value` (`TopicNameStrategy`) |
| **Version** | Mỗi lần đăng ký schema khác → version mới, có schema id duy nhất toàn registry |
| **Compatibility** | Quy tắc registry kiểm tra khi đăng ký version mới; schema vi phạm bị **từ chối** |
| Wire format | Mỗi bản ghi mang **schema id**, không mang cả schema |

Registry lưu dữ liệu trong chính một topic Kafka (`_schemas`). Các lựa chọn: Confluent Schema Registry (Confluent Community License: dùng miễn phí, không được cung cấp lại như dịch vụ SaaS), **Apicurio Registry** và **Karapace** (mã nguồn mở, tương thích API của Confluent), hoặc registry của dịch vụ managed (Confluent Cloud, AWS Glue Schema Registry, Azure Schema Registry).

### 6. Compatibility mode và thứ tự nâng cấp

| Mode | Schema mới phải... | Ai nâng cấp trước? |
|---|---|---|
| `BACKWARD` (mặc định) | Đọc được dữ liệu ghi bằng schema **trước đó** | **Consumer** trước, rồi producer |
| `BACKWARD_TRANSITIVE` | Đọc được dữ liệu của **mọi** version cũ | Consumer trước; an toàn cho topic retention dài, replay |
| `FORWARD` | Dữ liệu của nó đọc được bằng schema **trước đó** | **Producer** trước, rồi consumer |
| `FORWARD_TRANSITIVE` | Như trên với mọi version cũ | Producer trước |
| `FULL` / `FULL_TRANSITIVE` | Cả hai chiều | Thứ tự nào cũng được |
| `NONE` | Không kiểm tra | Tránh |

Với topic giữ dữ liệu lâu và có consumer replay từ đầu (bookstore giữ 90 ngày), dùng **`BACKWARD_TRANSITIVE`** hoặc **`FULL_TRANSITIVE`**: consumer mới phải đọc được bản ghi cũ nhất còn trong topic, không chỉ version liền trước.

### 7. Quy tắc tiến hóa an toàn

| Thay đổi | Avro | Protobuf | JSON tự do |
|---|---|---|---|
| Thêm trường mới | ✅ nếu **có default** | ✅ (trường mới với số thứ tự mới) | ✅ nếu consumer bỏ qua trường lạ |
| Xóa trường | ✅ nếu trường cũ **có default** (với BACKWARD) | ✅ nhưng phải `reserved` số và tên | ⚠️ consumer cũ có thể cần nó |
| Đổi tên trường | ❌ (dùng `aliases`) | ✅ về wire format (dùng số), ❌ với JSON mapping | ❌ (sự cố trong Bối cảnh) |
| Đổi kiểu | ❌ (trừ một số kiểu mở rộng như int → long) | ❌ (trừ cặp tương thích, ví dụ int32 ↔ int64 có rủi ro tràn) | ❌ |
| Dùng lại số thứ tự/tên trường đã xóa | | ❌ **không bao giờ** | |
| Thêm giá trị enum | ⚠️ consumer cũ cần default cho enum | ⚠️ giá trị lạ thành giá trị số không xác định; luôn có `..._UNSPECIFIED = 0` | ⚠️ |
| Thêm loại event mới vào `oneof` | | ✅ consumer cũ thấy `payload` rỗng (`PAYLOAD_NOT_SET`): phải **bỏ qua**, không ném lỗi | ✅ nếu consumer bỏ qua `event-type` lạ |

Quy tắc chung cho consumer: **bỏ qua cái mình không biết** (trường lạ, loại event lạ, giá trị enum lạ) thay vì ném lỗi. Đây là "tolerant reader".

### 8. Thay đổi phá vỡ: quy trình `.v2`

Khi thay đổi không thể tương thích (đổi ý nghĩa trường, tách thực thể, đổi key, đổi số partition):

```
1. Tạo topic sales.order-events.v2 với schema mới (và số partition mới nếu cần)
2. Producer ghi SONG SONG vào v1 và v2 (từ cùng outbox, bài 12), hoặc một bộ chuyển đổi v1 → v2
3. Từng consumer chuyển sang v2: bắt đầu từ thời điểm tương ứng (reset offset --to-datetime), idempotent nên chồng lấn không sao
4. Theo dõi: không còn group nào đọc v1 (kafka-consumer-groups)
5. Dừng ghi v1; để v1 hết retention rồi xóa
```

### 9. Quy trình schema-first

```
repo bookstore-contracts/
├── proto/bookstore/sales/v1/order_events.proto
├── proto/bookstore/payment/v1/payment_events.proto
├── asyncapi/sales.yaml                     ← tài liệu: topic, key, schema, chủ sở hữu
└── CI:
    1. buf lint / protoc: schema hợp lệ
    2. kiểm tra tương thích với version đang chạy trên registry (staging/production)
    3. merge → đăng ký schema lên registry (bởi pipeline, không bởi ứng dụng)
    4. phát hành package sinh code: NuGet (C#) và Maven (Java)
```

Ứng dụng production đặt **`auto.register.schemas=false`** và **`use.latest.version=true`**: không service nào tự ý đăng ký schema mới lúc khởi động; chỉ pipeline của repo hợp đồng làm việc đó sau khi kiểm tra.

> ☕ **So với RabbitMQ:** RabbitMQ không có registry tích hợp; hợp đồng thường là JSON + header `type` có version + contract test ([RabbitMQ bài 9](../09-rabbitmq/09-message-design.md)). Trên Kafka, vì dữ liệu được **giữ lại và đọc lại** hàng tháng sau, kiểm tra tương thích tự động có giá trị hơn nhiều.

---

## 💻 Code

### Schema Protobuf

```protobuf
// proto/bookstore/sales/v1/order_events.proto
syntax = "proto3";

package bookstore.sales.v1;

option csharp_namespace = "Bookstore.Contracts.Sales.V1";
option java_package = "com.bookstore.contracts.sales.v1";
option java_multiple_files = true;

import "google/protobuf/timestamp.proto";

// Một schema cho cả topic sales.order-events.v2; key = order_id
message OrderEvent {
  string event_id = 1;                               // trùng với header event-id
  google.protobuf.Timestamp occurred_at = 2;
  string order_id = 3;
  int64 order_version = 4;                           // tăng mỗi thay đổi của đơn: consumer bỏ qua bản cũ hơn

  oneof payload {
    OrderPlaced placed = 10;
    OrderPaid paid = 11;
    OrderCancelled cancelled = 12;
    OrderShipped shipped = 13;
  }
  reserved 5 to 9;                                   // dành cho trường chung sau này, tránh dùng nhầm
}

message OrderPlaced {
  string customer_id = 1;
  repeated OrderLine lines = 2;
  int64 total_vnd = 3;                               // VND không có đơn vị lẻ: lưu số đồng, không dùng float
  ShippingAddressRef shipping_address = 4;
}

message OrderLine {
  string book_id = 1;
  int32 quantity = 2;
  int64 unit_price_vnd = 3;
}

message ShippingAddressRef {
  string address_id = 1;                             // không đưa địa chỉ chi tiết vào event (bài 4, mục 8)
  string province_code = 2;
}

message OrderPaid {
  string payment_id = 1;
  int64 amount_vnd = 2;
  PaymentMethod method = 3;
}

enum PaymentMethod {
  PAYMENT_METHOD_UNSPECIFIED = 0;                    // luôn có giá trị 0 "không xác định"
  PAYMENT_METHOD_CARD = 1;
  PAYMENT_METHOD_EWALLET = 2;
  PAYMENT_METHOD_COD = 3;
}

message OrderCancelled { string reason = 1; }
message OrderShipped { string shipment_id = 1; string carrier = 2; }
```

Avro tương ứng (để so sánh), một phần:

```json
{
  "type": "record", "name": "OrderPlaced", "namespace": "bookstore.sales.v1",
  "fields": [
    { "name": "customerId", "type": "string" },
    { "name": "totalVnd", "type": "long" },
    { "name": "couponCode", "type": ["null", "string"], "default": null }
  ]
}
```

### Đặt compatibility và kiểm tra trước khi đăng ký

```bash
SR=http://localhost:8081
SUBJECT=sales.order-events.v2-value

# Đặt mode cho subject
curl -X PUT -H "Content-Type: application/vnd.schemaregistry.v1+json" \
  --data '{"compatibility": "BACKWARD_TRANSITIVE"}' $SR/config/$SUBJECT

# Kiểm tra schema mới có tương thích với MỌI version (theo mode) hay không, KHÔNG đăng ký
jq -n --rawfile s order_events.proto '{schemaType: "PROTOBUF", schema: $s}' > /tmp/req.json
curl -X POST -H "Content-Type: application/vnd.schemaregistry.v1+json" \
  --data @/tmp/req.json "$SR/compatibility/subjects/$SUBJECT/versions?verbose=true"
# → {"is_compatible": true} hoặc danh sách vi phạm

# Đăng ký (do pipeline CI thực hiện)
curl -X POST -H "Content-Type: application/vnd.schemaregistry.v1+json" \
  --data @/tmp/req.json $SR/subjects/$SUBJECT/versions
```

> Schema Protobuf có `import "google/protobuf/timestamp.proto"`: registry đã biết các kiểu "well-known" của Google; schema tự viết import lẫn nhau thì phải đăng ký kèm **schema references**. Plugin Maven/Gradle của Confluent và serializer hỗ trợ việc này.

### C#: producer và consumer Protobuf

```csharp
using Confluent.Kafka;
using Confluent.Kafka.SyncOverAsync;
using Confluent.SchemaRegistry;
using Confluent.SchemaRegistry.Serdes;
using Bookstore.Contracts.Sales.V1;
using Google.Protobuf.WellKnownTypes;

var schemaRegistry = new CachedSchemaRegistryClient(new SchemaRegistryConfig { Url = "http://localhost:8081" });

// Producer
using var producer = new ProducerBuilder<string, OrderEvent>(new ProducerConfig
    {
        BootstrapServers = "localhost:9092", Acks = Acks.All, EnableIdempotence = true,
        Partitioner = Partitioner.Murmur2Random,
    })
    .SetValueSerializer(new ProtobufSerializer<OrderEvent>(schemaRegistry, new ProtobufSerializerConfig
    {
        AutoRegisterSchemas = false,     // schema do pipeline đăng ký
        UseLatestVersion = true,
    }))
    .Build();

var evt = new OrderEvent
{
    EventId = Guid.CreateVersion7().ToString(),
    OccurredAt = Timestamp.FromDateTimeOffset(DateTimeOffset.UtcNow),
    OrderId = "order-1001",
    OrderVersion = 1,
    Placed = new OrderPlaced
    {
        CustomerId = "c-42",
        TotalVnd = 350_000,
        Lines = { new OrderLine { BookId = "b-7", Quantity = 2, UnitPriceVnd = 175_000 } },
    },
};

await producer.ProduceAsync("sales.order-events.v2", new Message<string, OrderEvent>
{
    Key = evt.OrderId,
    Value = evt,
    Headers = new Headers
    {
        { "event-id", System.Text.Encoding.UTF8.GetBytes(evt.EventId) },
        { "event-type", "bookstore.sales.order.placed.v1"u8.ToArray() },
    },
});

// Consumer
using var consumer = new ConsumerBuilder<string, OrderEvent>(new ConsumerConfig
    {
        BootstrapServers = "localhost:9092", GroupId = "recommendation-service",
        EnableAutoOffsetStore = false, AutoOffsetReset = AutoOffsetReset.Earliest,
    })
    .SetValueDeserializer(new ProtobufDeserializer<OrderEvent>().AsSyncOverAsync())
    .Build();

consumer.Subscribe("sales.order-events.v2");
while (!ct.IsCancellationRequested)
{
    var r = consumer.Consume(ct);
    switch (r.Message.Value.PayloadCase)
    {
        case OrderEvent.PayloadOneofCase.Placed:
            await recommendations.OnOrderPlacedAsync(r.Message.Value.OrderId, r.Message.Value.Placed, ct);
            break;
        case OrderEvent.PayloadOneofCase.Paid:
            await recommendations.OnOrderPaidAsync(r.Message.Value.OrderId, ct);
            break;
        default:
            break;                       // loại event không quan tâm hoặc loại MỚI chưa biết: bỏ qua (tolerant reader)
    }
    consumer.StoreOffset(r);
}
```

> Ví dụ này deserialize ngay trong client cho ngắn gọn. Để poison pill đi qua đường retry/DLT như [bài 7](07-error-handling-retry-dlt.md), consume dạng `byte[]` và gọi deserializer trong handler.

### Java: Spring Kafka với Protobuf

```yaml
spring:
  kafka:
    producer:
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: io.confluent.kafka.serializers.protobuf.KafkaProtobufSerializer
    consumer:
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.springframework.kafka.support.serializer.ErrorHandlingDeserializer
    properties:
      schema.registry.url: http://localhost:8081
      auto.register.schemas: false
      use.latest.version: true
      spring.deserializer.value.delegate.class: io.confluent.kafka.serializers.protobuf.KafkaProtobufDeserializer
      specific.protobuf.value.type: com.bookstore.contracts.sales.v1.OrderEvent
```

```java
@Component
@RequiredArgsConstructor
public class OrderEventsAnalyticsListener {
    private final RevenueAggregator revenue;

    @KafkaListener(topics = "sales.order-events.v2", groupId = "analytics")
    public void on(OrderEvent evt) {
        switch (evt.getPayloadCase()) {
            case PLACED -> revenue.recordPlaced(evt.getOrderId(), evt.getPlaced().getTotalVnd(), evt.getOccurredAt());
            case PAID -> revenue.recordPaid(evt.getOrderId(), evt.getPaid().getAmountVnd());
            case CANCELLED -> revenue.recordCancelled(evt.getOrderId());
            default -> { }               // SHIPPED, PAYLOAD_NOT_SET (loại mới chưa biết): bỏ qua
        }
    }
}
```

```java
// Producer
OrderEvent evt = OrderEvent.newBuilder()
        .setEventId(UUID.randomUUID().toString())
        .setOccurredAt(Timestamps.fromMillis(System.currentTimeMillis()))
        .setOrderId("order-1001")
        .setOrderVersion(2)
        .setPaid(OrderPaid.newBuilder().setPaymentId("pay-9").setAmountVnd(350_000)
                .setMethod(PaymentMethod.PAYMENT_METHOD_EWALLET))
        .build();
kafkaTemplate.send("sales.order-events.v2", evt.getOrderId(), evt);
```

### AsyncAPI: tài liệu hóa topic

```yaml
asyncapi: 3.0.0
info:
  title: Bookstore Sales events
  version: 2.0.0
channels:
  orderEvents:
    address: sales.order-events.v2
    messages:
      orderEvent:
        contentType: application/x-protobuf
        payload:
          schemaFormat: application/vnd.google.protobuf;version=3
          schema:
            $ref: ../proto/bookstore/sales/v1/order_events.proto
        bindings:
          kafka:
            key: { type: string, description: "orderId" }
operations:
  publishOrderEvents:
    action: send
    channel: { $ref: '#/channels/orderEvents' }
```

---

## 🛒 Áp dụng vào bookstore

**Quyết định thiết kế** (ghi trong ADR):

| Quyết định | Lựa chọn |
|---|---|
| Định dạng | Protobuf + Schema Registry cho mọi topic nghiệp vụ; JSON chỉ cho topic nội bộ của một team |
| Topic đơn hàng | `sales.order-events.v2`: một wrapper `OrderEvent` với `oneof`, key `orderId`, 24 partition ([bài 3](03-topics-partitions-replication.md)) |
| Compatibility | `BACKWARD_TRANSITIVE` cho topic giữ trên 7 ngày; `FULL_TRANSITIVE` cho `catalog.books` (nhiều consumer nâng cấp không đồng bộ) |
| Đăng ký schema | Chỉ pipeline của repo `bookstore-contracts`; ứng dụng `auto.register.schemas=false` |
| Header bắt buộc | `event-id`, `event-type`, `traceparent`, `content-type` |
| Dữ liệu cá nhân | Không có trong event; chỉ ID tham chiếu ([bài 4](04-storage-retention-compaction.md)) |
| Consumer | Tolerant reader: bỏ qua trường lạ, loại event lạ; xử lý `order_version` để bỏ bản cũ |

**Di chuyển v1 (JSON, 12 partition) → v2 (Protobuf, 24 partition):** đi theo quy trình ở mục 8. Outbox của OrderService ghi cả hai topic trong 3 tuần; sáu consumer lần lượt chuyển sang v2; sau đó v1 dừng ghi và hết retention sau 90 ngày.

**Kết quả:** đợt thay đổi kế tiếp (thêm `discount_vnd` vào `OrderPlaced`) bị pipeline CI **chặn** vì bạn sửa schema định dùng lại số thứ tự của `total_vnd` và đổi số của trường cũ; sửa thành thêm trường mới số 5, đăng ký thành công, không consumer nào vỡ.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| JSON tự do không kiểm tra hợp đồng | Đổi tên trường làm vỡ consumer âm thầm | Schema + registry + kiểm tra tương thích trong CI |
| Ứng dụng tự đăng ký schema ở production | Schema chưa review vào registry | `auto.register.schemas=false`, đăng ký qua pipeline |
| Compatibility `BACKWARD` (không transitive) cho topic giữ lâu | Consumer mới không đọc được bản ghi cũ khi replay | `BACKWARD_TRANSITIVE` / `FULL_TRANSITIVE` |
| Dùng lại số thứ tự trường Protobuf đã xóa | Dữ liệu cũ bị hiểu sai nghĩa | `reserved` số và tên đã xóa |
| Enum không có giá trị 0 "không xác định" | Giá trị mới bị hiểu thành giá trị cũ | `..._UNSPECIFIED = 0` |
| Consumer ném lỗi khi gặp loại event lạ | Thêm loại event mới làm vỡ consumer cũ | Tolerant reader: bỏ qua |
| Mỗi loại event một topic trong khi cần thứ tự | `paid` xử lý trước `placed` | Gom vào một topic theo thực thể, cùng key |
| Event mỏng, consumer gọi ngược API | Coupling, replay sai trạng thái | Event dày vừa đủ |
| Dùng `double`/`float` cho tiền | Sai số làm tròn | Số nguyên theo đơn vị nhỏ nhất (đồng) |
| Thay đổi phá vỡ trên cùng topic | Mọi consumer vỡ cùng lúc | Topic `.v2`, ghi song song, chuyển dần |

---

## 💼 Câu hỏi phỏng vấn

**1. Schema Registry hoạt động thế nào?**
<details><summary>Đáp án</summary>

Producer serializer tra cứu (hoặc đăng ký) schema theo subject và nhận schema id; mỗi bản ghi mang magic byte và schema id 4 byte trước payload. Consumer deserializer đọc schema id, lấy schema từ registry (có cache) để deserialize. Khi đăng ký version mới, registry kiểm tra theo compatibility mode của subject và từ chối schema vi phạm.
</details>

**2. Giải thích BACKWARD, FORWARD, FULL và thứ tự nâng cấp tương ứng.**
<details><summary>Đáp án</summary>

BACKWARD: schema mới đọc được dữ liệu cũ, nên nâng cấp consumer trước. FORWARD: dữ liệu ghi bằng schema mới đọc được bằng schema cũ, nên nâng cấp producer trước. FULL: cả hai chiều, thứ tự nào cũng được. Phiên bản TRANSITIVE kiểm tra với mọi version cũ thay vì chỉ version liền trước, cần thiết khi topic giữ dữ liệu lâu và consumer có thể replay từ đầu.
</details>

**3. Những thay đổi schema nào an toàn với Avro và Protobuf?**
<details><summary>Đáp án</summary>

Avro: thêm hoặc xóa trường có default; đổi tên chỉ với alias; không đổi kiểu (trừ một số kiểu mở rộng). Protobuf: thêm trường với số thứ tự mới; xóa trường nhưng phải `reserved` số và tên; không dùng lại số; không đổi kiểu; enum phải có giá trị 0 mặc định; thêm loại vào `oneof` an toàn nếu consumer bỏ qua trường hợp không biết. Thay đổi phá vỡ thì dùng topic mới.
</details>

**4. Nên đặt nhiều loại event trong một topic hay tách mỗi loại một topic?**
<details><summary>Đáp án</summary>

Nếu các event thuộc vòng đời của cùng một thực thể và thứ tự giữa chúng quan trọng (placed, paid, shipped của một đơn) thì đặt chung một topic với cùng key để giữ thứ tự theo partition; biểu diễn bằng wrapper + oneof/union hoặc `TopicRecordNameStrategy`. Nếu các loại độc lập, có tốc độ, retention, quyền truy cập khác nhau thì tách topic.
</details>

**5. Event notification và event-carried state transfer khác nhau thế nào? Chọn cái nào trên Kafka?**
<details><summary>Đáp án</summary>

Event notification chỉ mang ID và loại, consumer gọi ngược API để lấy dữ liệu; nhỏ nhưng tạo coupling và khi replay sẽ lấy trạng thái hiện tại thay vì trạng thái lúc xảy ra. Event-carried state transfer mang đủ dữ liệu cho consumer; lớn hơn nhưng consumer tự chủ và replay đúng. Trên Kafka thường chọn event dày vừa đủ, tránh dữ liệu cá nhân không cần thiết.
</details>

**6. Thay đổi schema phá vỡ thì làm thế nào?**
<details><summary>Đáp án</summary>

Tạo topic mới (`.v2`) với schema mới; producer ghi song song vào cả hai topic (hoặc dùng bộ chuyển đổi); từng consumer chuyển sang topic mới, bắt đầu từ thời điểm phù hợp, dựa vào idempotency để chịu chồng lấn; khi không còn consumer đọc topic cũ thì dừng ghi và để hết retention.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Viết `order_events.proto`, sinh code C# và Java; gửi `OrderPlaced` từ C# và đọc bằng Java (và ngược lại) qua Schema Registry.
2. Dùng REST API của registry: liệt kê subject, version, xem schema theo id; đặt compatibility `BACKWARD_TRANSITIVE`.

**Trung bình**
3. Thử đăng ký các thay đổi: thêm trường, xóa trường không `reserved`, đổi kiểu `int64` → `string`, thêm loại vào `oneof`. Ghi lại thay đổi nào bị registry từ chối dưới từng mode.
4. Thêm loại `OrderRefunded` vào `oneof`, deploy producer trước; chứng minh consumer cũ (chưa có code cho loại mới) không lỗi.

**Nâng cao**
5. Dựng CI (GitHub Actions hoặc script) cho repo hợp đồng: lint, kiểm tra tương thích với registry staging, đăng ký khi merge, phát hành package NuGet và Maven.
6. Lập kế hoạch và tái hiện di chuyển `sales.order-events` (JSON) sang `sales.order-events.v2` (Protobuf): ghi song song, chuyển từng consumer bằng reset offset theo thời gian, kiểm tra không mất và không xử lý trùng có tác dụng phụ.

---

## 🔗 Tài liệu tham khảo

- [Confluent Schema Registry: Schema Evolution and Compatibility](https://docs.confluent.io/platform/current/schema-registry/fundamentals/schema-evolution.html) · [Wire format](https://docs.confluent.io/platform/current/schema-registry/fundamentals/serdes-develop/index.html#wire-format)
- [Protocol Buffers: Updating a message type](https://protobuf.dev/programming-guides/proto3/#updating) · [Avro specification: schema resolution](https://avro.apache.org/docs/current/specification/)
- [Confluent.SchemaRegistry.Serdes (.NET)](https://github.com/confluentinc/confluent-kafka-dotnet/tree/master/src/Confluent.SchemaRegistry.Serdes.Protobuf) · [Kafka Protobuf serializer (Java)](https://docs.confluent.io/platform/current/schema-registry/fundamentals/serdes-develop/serdes-protobuf.html)
- [Apicurio Registry](https://www.apicur.io/registry/) · [Karapace](https://github.com/Aiven-Open/karapace)
- [CloudEvents: Kafka protocol binding](https://github.com/cloudevents/spec/blob/main/cloudevents/bindings/kafka-protocol-binding.md) · [AsyncAPI 3.0](https://www.asyncapi.com/docs/reference/specification/v3.0.0)
- Martin Fowler: [What do you mean by "Event-Driven"?](https://martinfowler.com/articles/201701-event-driven.html)
- Liên quan trong repo: [RabbitMQ bài 9: Thiết kế message & event](../09-rabbitmq/09-message-design.md)
