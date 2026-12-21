# Bài 9: Thiết kế message & event

> Chuyên đề: RabbitMQ · [← Bài trước](08-messaging-patterns.md) · [Roadmap](ROADMAP.md) · [Bài sau →](10-spring-amqp.md)

> **Bối cảnh:** Team Order đổi trường `total` trong `OrderPlaced` từ số (`570000`) sang object (`{ "amount": 570000, "currency": "VND" }`) vì sắp bán sang Lào. Họ deploy lúc 15:00. Từ 15:00, `LoyaltyService` (Java) ném exception với mọi message, `NotificationService` (C#) gửi email ghi "Tổng tiền: 0 ₫". Tuần trước, một consumer C# mới không đọc được message do Spring gửi vì header `__TypeId__` chứa tên class Java `com.bookstore.order.events.OrderPlaced`. Message giữa các service là một **hợp đồng (contract)** giống API công khai: phải được thiết kế, đặt tên, đánh phiên bản và thay đổi có kỷ luật.

## 🎯 Mục tiêu

- Phân biệt **command**, **event**, và các kiểu event (mỏng / đầy đủ dữ liệu).
- Thiết kế **phong bì (envelope)**: metadata nào vào property AMQP, header, hay body.
- Chọn định dạng và quy ước serialize **dùng được cho cả C# và Java**: tên trường, ngày giờ, tiền, enum.
- **Tiến hóa schema** không làm vỡ consumer: tolerant reader, thay đổi tương thích, khi nào cần phiên bản mới.
- Tránh phụ thuộc tên class của một ngôn ngữ trong message; mô tả hợp đồng bằng AsyncAPI.

## 🧰 Chuẩn bị

- Cấu trúc message ở [bài 1](01-broker-amqp-fundamentals.md), routing key ở [bài 3](03-exchanges-routing.md), message ID và idempotent ở [bài 5](05-reliable-publishing.md), [bài 6](06-reliable-consuming.md).
- JSON: System.Text.Json (C#), Jackson (Java).

---

## 📚 Lý thuyết

### 1. Command, event, và khác biệt thật sự

| | Command | Event |
|---|---|---|
| Ý nghĩa | "Hãy làm X" | "X **đã** xảy ra" |
| Đặt tên | Động từ mệnh lệnh: `GenerateInvoice`, `SendEmail` | Quá khứ: `OrderPlaced`, `PaymentFailed` |
| Số bên nhận | **Đúng một** bên xử lý | Không, một, hoặc nhiều bên |
| Ai sở hữu hợp đồng | **Bên nhận** (service làm việc đó định nghĩa command nó chấp nhận) | **Bên gửi** (service có dữ liệu định nghĩa sự kiện của nó) |
| Bên nhận có thể từ chối? | Có (validation, nghiệp vụ) | Không: sự việc đã xảy ra, bên nhận chỉ phản ứng |
| Định tuyến RabbitMQ | Exchange direct, `mandatory = true` (phải có người nhận) | Exchange topic, không ai nghe cũng không sao |

Lỗi thiết kế hay gặp: "event" nhưng thực chất là command trá hình, ví dụ `SendOrderConfirmationEmailRequested` do `OrderService` publish. Lúc đó `OrderService` đang **ra lệnh** cho Notification và phải biết Notification tồn tại. Thiết kế đúng: `OrderService` publish `OrderPlaced`, còn `NotificationService` **tự quyết định** gửi email khi thấy sự kiện đó.

### 2. Event mỏng hay event đầy đủ dữ liệu?

| | Event mỏng (event notification) | Event đầy đủ (event-carried state transfer) |
|---|---|---|
| Nội dung | Chỉ ID và loại: `{ "orderId": 1042 }` | Dữ liệu consumer cần: khách, dòng hàng, tổng tiền, địa chỉ... |
| Consumer cần thêm dữ liệu | Gọi ngược API của producer | Không cần gọi |
| Ưu | Message nhỏ, schema ít thay đổi, không lan dữ liệu nhạy cảm | Consumer độc lập (producer chết vẫn xử lý được), không dồn tải ngược về producer |
| Nhược | Producer phải sống và chịu tải gọi ngược; dữ liệu đọc về có thể **đã khác** lúc sự kiện xảy ra | Message lớn hơn, schema gắn chặt hơn, dữ liệu cá nhân lan ra nhiều service |

Thực tế thường chọn **ở giữa**: mang theo dữ liệu **tại thời điểm xảy ra** mà phần lớn consumer cần (để không phải gọi ngược), nhưng không mang mọi thứ. Ví dụ `OrderPlaced` mang tổng tiền, danh sách `bookId` + số lượng + đơn giá, mã tỉnh giao hàng; **không** mang số điện thoại, địa chỉ chi tiết (service nào cần thì gọi API có kiểm soát quyền).

> 💡 Dữ liệu cá nhân (tên, điện thoại, địa chỉ, email) trong message sẽ nằm trong queue, DLQ, log, bản sao của mọi consumer. Càng ít càng tốt; đây cũng là yêu cầu của các quy định bảo vệ dữ liệu cá nhân (ở Việt Nam: Nghị định 13/2023/NĐ-CP).

### 3. Phong bì: metadata đặt ở đâu?

Quy ước nên dùng: **metadata vận chuyển trong property AMQP**, **metadata mở rộng trong header**, **body chỉ là dữ liệu nghiệp vụ**.

| Thông tin | Đặt ở | Ví dụ |
|---|---|---|
| ID duy nhất của message | property `message_id` | `"7f3a9c1e-..."` (cố định qua mọi lần gửi lại) |
| Loại message (tên logic) | property `type` | `"sales.order-placed.v1"` |
| Định dạng | property `content_type` | `"application/json"` |
| Thời điểm xảy ra | property `timestamp` (giây) và/hoặc trường `occurredAt` trong body | |
| Service gửi | property `app_id` | `"order-service"` |
| Nối với request/luồng gốc | property `correlation_id` | ID của request HTTP đặt hàng |
| Ngữ cảnh tracing | header `traceparent` (W3C Trace Context) | `"00-4bf92f...-00f067...-01"` |
| Phiên bản schema | trong `type` (`.v1`) hoặc header `schema-version` | |
| Dữ liệu nghiệp vụ | body | `{ "orderId": 1042, ... }` |

Vì sao không nhét hết vào body? Property/header đọc được **mà không cần parse body**: router, công cụ replay, DLQ tooling, log, tracing đều dùng được, và chúng là chuẩn chung cho mọi ngôn ngữ.

Một lựa chọn chuẩn hóa là **CloudEvents** (CNCF): bộ thuộc tính chung `id`, `source`, `type`, `specversion`, `time`, `datacontenttype`, `data`. Dùng ở chế độ "structured" thì body JSON chứa cả thuộc tính và `data`. Hữu ích khi sự kiện đi qua nhiều loại hạ tầng (RabbitMQ, Kafka, HTTP webhook); nếu chỉ trong RabbitMQ nội bộ, quy ước property AMQP như bảng trên là đủ.

### 4. Quy ước JSON cho hệ thống đa ngôn ngữ

| Chủ đề | Quy ước | Vì sao |
|---|---|---|
| Tên trường | `camelCase` | Mặc định của Jackson; C# cấu hình `JsonNamingPolicy.CamelCase` (mặc định của ASP.NET Core) |
| Ngày giờ | ISO-8601 **có offset**: `"2026-12-16T09:15:00+07:00"` hoặc UTC `"...Z"` | `DateTime` không offset dễ bị hiểu sai múi giờ giữa các service |
| Tiền | Số nguyên theo đơn vị nhỏ nhất (VND: đồng) **kèm** mã tiền tệ; hoặc chuỗi thập phân | Tránh sai số `double` (JavaScript, một số thư viện); `decimal`/`BigDecimal` serialize ra số JSON vẫn có thể bị đọc thành `double` ở đầu kia |
| Enum | **Chuỗi** (`"Paid"`), không phải số | Thêm/đổi thứ tự enum không làm lệch nghĩa |
| ID | Số lớn (> 2^53) hoặc UUID: dùng **chuỗi** | JavaScript mất chính xác với số nguyên lớn |
| Trường null / thiếu | Thống nhất: bỏ qua trường null khi ghi, coi thiếu = null khi đọc | Giảm kích thước, dễ thêm trường tùy chọn |

Định dạng khác:
- **Protobuf / Avro**: schema chặt, nhỏ gọn, sinh code cho nhiều ngôn ngữ, có quy tắc tương thích rõ ràng; cần quản lý file schema (repo chung hoặc schema registry). Đáng cân nhắc khi khối lượng lớn hoặc nhiều team/ngôn ngữ.
- **JSON** là lựa chọn mặc định hợp lý cho RabbitMQ: đọc được trên Management UI, debug dễ, mọi ngôn ngữ hỗ trợ.

### 5. Tiến hóa schema

Message được ghi hôm nay có thể được đọc **ngày mai** (nằm trong queue, DLQ, được replay), bởi consumer **phiên bản cũ hoặc mới**. Hai nguyên tắc:

**Tolerant reader (bên đọc dễ dãi):** consumer bỏ qua trường không biết, có giá trị mặc định cho trường thiếu, chỉ đọc những trường mình cần.
- System.Text.Json: mặc định **bỏ qua** trường lạ.
- Jackson: mặc định **báo lỗi** với trường lạ (`FAIL_ON_UNKNOWN_PROPERTIES = true`); `ObjectMapper` do Spring Boot tạo đã tắt sẵn, nhưng `new ObjectMapper()` tự tạo thì không. Luôn kiểm tra cấu hình này.

**Chỉ thay đổi tương thích trên cùng một phiên bản:**

| Thay đổi | Tương thích? | Ghi chú |
|---|---|---|
| Thêm trường **tùy chọn** | ✅ | Consumer cũ bỏ qua; consumer mới xử lý khi thiếu (message cũ) |
| Thêm giá trị enum mới | ⚠️ | Consumer cũ phải có nhánh "không biết" (không ném exception) |
| Xóa trường | ❌ | Consumer cũ đang dùng sẽ hỏng. Đánh dấu deprecated, ngừng dùng ở mọi consumer, rồi mới xóa ở phiên bản mới |
| Đổi tên trường | ❌ | Tương đương xóa + thêm |
| Đổi kiểu (`number` → `object`) | ❌ | Chính là sự cố ở phần Bối cảnh |
| Đổi nghĩa (`total` trước có VAT, giờ không) | ❌ (rất nguy hiểm vì không ai báo lỗi) | Trường mới, tên mới |

**Thay đổi phá vỡ → phiên bản mới, chạy song song:**

```
Bước 1  Producer publish CẢ HAI: sales.order-placed.v1 (routing key order.placed)
                                 sales.order-placed.v2 (routing key order.placed.v2)
Bước 2  Từng consumer chuyển sang bind order.placed.v2 và đọc v2 (tự chọn thời điểm)
Bước 3  Khi không còn queue nào bind order.placed (kiểm tra list_bindings), producer ngừng publish v1
```

Thứ tự deploy với thay đổi **tương thích**:
- Thêm trường tùy chọn mà consumer mới **cần**: deploy **producer trước** (consumer cũ bỏ qua trường mới), consumer sau, và consumer mới phải xử lý được message cũ thiếu trường đó (còn trong queue/DLQ).

### 6. Đừng để tên class đi vào message

`Jackson2JsonMessageConverter` của Spring mặc định thêm header **`__TypeId__`** = tên class Java đầy đủ (`com.bookstore.order.events.OrderPlaced`) và bên nhận Spring dùng header này để chọn class. Hệ quả:
- Consumer C# (hoặc service Java khác package) không hiểu tên đó.
- Đổi tên package/class ở producer làm hỏng mọi consumer.

Cách làm: dùng **tên logic** (`sales.order-placed.v1`) trong property `type` hoặc trong header type id có ánh xạ tường minh (mục Code). Tương tự, đừng dùng `TypeNameHandling` (Newtonsoft) hay tên `AssemblyQualifiedName` của .NET trong message: vừa ràng buộc ngôn ngữ, vừa là **lỗ hổng bảo mật** khi deserialize kiểu tùy ý.

### 7. Tài liệu hóa hợp đồng: AsyncAPI

**AsyncAPI** là "OpenAPI cho messaging": mô tả channel (exchange/queue, routing key), message, schema payload, header, ai publish/subscribe, và có binding riêng cho AMQP. Lợi ích: một nơi để các team tra cứu, sinh tài liệu HTML, kiểm tra schema trong CI, làm nền cho contract test ([bài 13](13-testing.md)).

```yaml
asyncapi: 3.0.0
info: { title: Sales events, version: 1.2.0 }
channels:
  orderPlaced:
    address: order.placed
    bindings:
      amqp: { is: routingKey, exchange: { name: sales.events, type: topic, durable: true } }
    messages:
      OrderPlacedV1:
        name: sales.order-placed.v1
        contentType: application/json
        payload:
          type: object
          required: [orderId, customerId, totalVnd, placedAt, lines]
          properties:
            orderId:    { type: string }
            customerId: { type: string }
            totalVnd:   { type: integer, minimum: 0 }
            placedAt:   { type: string, format: date-time }
            channel:    { type: string, enum: [web, app, pos], description: "Thêm ở 1.1.0, tùy chọn" }
            lines:
              type: array
              items: { type: object, properties: { bookId: { type: string }, quantity: { type: integer }, unitPriceVnd: { type: integer } } }
operations:
  publishOrderPlaced: { action: send, channel: { $ref: '#/channels/orderPlaced' } }
```

---

## 💻 Code

### Định nghĩa message và cấu hình serialize

**C#**

```csharp
public sealed record OrderPlacedV1(
    string OrderId,
    string CustomerId,
    long TotalVnd,                                   // tiền: số nguyên đồng
    DateTimeOffset PlacedAt,                         // có offset
    IReadOnlyList<OrderLineV1> Lines,
    SalesChannel? Channel = null);                   // thêm ở 1.1.0: tùy chọn, có mặc định

public sealed record OrderLineV1(string BookId, int Quantity, long UnitPriceVnd);

public enum SalesChannel { Web, App, Pos }

public static class MessageJson
{
    public static readonly JsonSerializerOptions Options = new(JsonSerializerDefaults.Web)   // camelCase, không phân biệt hoa thường khi đọc
    {
        DefaultIgnoreCondition = JsonIgnoreCondition.WhenWritingNull,
        Converters = { new JsonStringEnumConverter(JsonNamingPolicy.CamelCase) },          // enum → "web", "app"
    };
}

public static class MessageTypes
{
    public const string OrderPlacedV1 = "sales.order-placed.v1";
}
```

Publish với phong bì chuẩn:

```csharp
var props = new BasicProperties
{
    MessageId = outbox.MessageId,                    // cố định, sinh khi tạo sự kiện
    Type = MessageTypes.OrderPlacedV1,
    ContentType = "application/json",
    AppId = "order-service",
    CorrelationId = Activity.Current?.TraceId.ToString(),
    Timestamp = new AmqpTimestamp(evt.PlacedAt.ToUnixTimeSeconds()),
    DeliveryMode = DeliveryModes.Persistent,
    Headers = new Dictionary<string, object?> { ["traceparent"] = Activity.Current?.Id },
};
var body = JsonSerializer.SerializeToUtf8Bytes(evt, MessageJson.Options);
await channel.BasicPublishAsync("sales.events", "order.placed", mandatory: false, props, body, ct);
```

Consumer chọn cách xử lý theo `type` (không theo tên class):

```csharp
switch (ea.BasicProperties.Type)
{
    case MessageTypes.OrderPlacedV1:
        var evt = JsonSerializer.Deserialize<OrderPlacedV1>(ea.Body.Span, MessageJson.Options)!;
        await handler.HandleAsync(evt, ct);
        break;
    default:
        // loại chưa biết: không ném exception gây retry vô ích; ghi log rồi ack (hoặc park nếu là command bắt buộc)
        log.LogWarning("Bỏ qua message loại {Type}", ea.BasicProperties.Type);
        break;
}
```

**Java (Spring AMQP)**

```java
public record OrderPlacedV1(String orderId, String customerId, long totalVnd, OffsetDateTime placedAt,
                            List<OrderLineV1> lines, SalesChannel channel) {}   // channel có thể null (message cũ)
public record OrderLineV1(String bookId, int quantity, long unitPriceVnd) {}
public enum SalesChannel { @JsonProperty("web") WEB, @JsonProperty("app") APP, @JsonProperty("pos") POS }
```

Message converter với **ánh xạ tên logic ↔ class**, thay vì tên class Java:

```java
@Bean
MessageConverter messageConverter(ObjectMapper objectMapper) {      // ObjectMapper của Spring Boot: đã tắt FAIL_ON_UNKNOWN_PROPERTIES
    var converter = new Jackson2JsonMessageConverter(objectMapper);

    var typeMapper = new DefaultJackson2JavaTypeMapper();
    typeMapper.setIdClassMapping(Map.of(
        "sales.order-placed.v1", OrderPlacedV1.class,
        "sales.order-paid.v1",   OrderPaidV1.class));
    typeMapper.setTrustedPackages("com.bookstore.messages");          // không deserialize class ngoài danh sách
    converter.setJavaTypeMapper(typeMapper);
    return converter;
}
```

Với cấu hình này, header `__TypeId__` mang giá trị `sales.order-placed.v1` (tên logic) thay vì tên class. Bên .NET có thể đọc header đó, hoặc producer Spring đặt thêm property `type` cho thống nhất:

```java
rabbitTemplate.convertAndSend("sales.events", "order.placed", event, m -> {
    m.getMessageProperties().setType("sales.order-placed.v1");
    m.getMessageProperties().setMessageId(messageId);
    m.getMessageProperties().setAppId("order-service");
    return m;
});
```

> ⚠️ Nếu consumer Spring nhận message từ producer **không phải Spring** (không có header `__TypeId__`), converter dựa vào **kiểu tham số** của method `@RabbitListener` để deserialize; điều này hoạt động khi listener có tham số kiểu cụ thể (`OrderPlacedV1 event`). Kiểm tra kỹ trường hợp này trong contract test.

> ☕ **So với Java:** System.Text.Json mặc định đã là "tolerant reader" (bỏ qua trường lạ) và không nhúng tên kiểu vào JSON. Jackson độc lập (`new ObjectMapper()`) thì ngược lại về trường lạ, và Spring AMQP mặc định nhúng tên class vào header: hai điểm cần cấu hình lại khi làm việc đa ngôn ngữ.

---

## 🛒 Áp dụng vào bookstore: sửa sự cố đổi `total`

**Sai lầm:** đổi kiểu `total` tại chỗ trong cùng `OrderPlaced` → mọi consumer hỏng cùng lúc.

**Cách làm đúng:**

| Bước | Việc | Ai |
|---|---|---|
| 1 | Định nghĩa `sales.order-placed.v2` có `total: { amountMinor, currency }`, cập nhật AsyncAPI, review với các team consumer | Team Order |
| 2 | Producer publish **song song** v1 (`order.placed`) và v2 (`order.placed.v2`) cho mỗi đơn, cùng `orderId`, khác `message_id` | Team Order |
| 3 | Từng consumer thêm binding `order.placed.v2`, xử lý v2, gỡ binding `order.placed`. Chạy song song v1+v2 trong thời gian chuyển thì phải chống trùng theo **khóa nghiệp vụ** (`orderId`), không theo `message_id` | Từng team |
| 4 | `rabbitmqctl list_bindings -p bookstore` không còn binding `order.placed` → ngừng publish v1 | Team Order |
| 5 | Gỡ code v1 sau một khoảng an toàn (DLQ/replay có thể còn message v1) | Team Order |

Ngoài ra:
- Thêm vào CI của Order một kiểm tra: message mẫu của mọi phiên bản đang hỗ trợ phải hợp lệ với schema AsyncAPI.
- Thêm `channel` (web/app/pos) là thay đổi **tương thích**: chỉ cần tăng `info.version` (1.1.0), không cần v2.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Đổi kiểu/tên/xóa trường tại chỗ | Mọi consumer hỏng cùng lúc | Chỉ thêm trường tùy chọn; thay đổi phá vỡ → phiên bản mới, chạy song song |
| Consumer Java dùng `new ObjectMapper()` mặc định | Thêm một trường ở producer làm consumer ném exception | Tắt `FAIL_ON_UNKNOWN_PROPERTIES` hoặc dùng `ObjectMapper` của Spring Boot |
| Nhúng tên class Java/.NET vào message | Ràng buộc ngôn ngữ, đổi tên là hỏng, rủi ro deserialize kiểu tùy ý | Tên logic trong `type`, ánh xạ tường minh, trusted packages |
| Tiền dạng `double` | Sai số làm tròn | Số nguyên đơn vị nhỏ nhất + mã tiền tệ, hoặc chuỗi thập phân |
| Ngày giờ không offset | Lệch 7 giờ giữa các service | ISO-8601 có offset/UTC |
| Enum dạng số | Thêm giá trị làm lệch nghĩa | Enum dạng chuỗi, consumer xử lý giá trị lạ |
| "Event" thực chất là command | Producer phụ thuộc consumer | Publish sự việc, để consumer tự quyết |
| Đưa dữ liệu cá nhân không cần thiết vào event | Lan dữ liệu nhạy cảm ra queue/DLQ/log | Chỉ mang dữ liệu cần thiết; chi tiết nhạy cảm lấy qua API có kiểm soát |
| Không có tài liệu hợp đồng | Mỗi team đoán schema từ code của nhau | AsyncAPI + schema check trong CI |

---

## 💼 Câu hỏi phỏng vấn

**1. Command và event khác nhau thế nào? Ai sở hữu hợp đồng của mỗi loại?**
<details><summary>Đáp án</summary>

Command là yêu cầu làm một việc, có đúng một bên xử lý, có thể bị từ chối; hợp đồng do bên nhận (bên làm việc) sở hữu; định tuyến qua exchange direct, nên `mandatory`. Event là thông báo việc đã xảy ra, không hoặc nhiều bên nghe, không "từ chối" được; hợp đồng do bên gửi sở hữu; định tuyến qua exchange topic.
</details>

**2. Event mỏng và event-carried state transfer khác nhau thế nào? Chọn ra sao?**
<details><summary>Đáp án</summary>

Event mỏng chỉ mang ID, consumer phải gọi ngược producer lấy dữ liệu (phụ thuộc producer sống, dữ liệu có thể đã đổi). Event đầy đủ mang dữ liệu tại thời điểm xảy ra, consumer độc lập nhưng message lớn hơn, schema gắn chặt hơn, dữ liệu nhạy cảm lan rộng. Thường chọn ở giữa: mang dữ liệu phần lớn consumer cần, không mang dữ liệu nhạy cảm không cần thiết.
</details>

**3. Những thay đổi schema nào tương thích ngược? Thay đổi phá vỡ thì làm thế nào?**
<details><summary>Đáp án</summary>

Tương thích: thêm trường tùy chọn (consumer phải là tolerant reader), thêm giá trị enum nếu consumer xử lý giá trị lạ. Phá vỡ: xóa, đổi tên, đổi kiểu, đổi nghĩa trường. Với thay đổi phá vỡ: tạo phiên bản mới (type/routing key mới), producer publish song song hai phiên bản, consumer chuyển dần, khi không còn ai bind phiên bản cũ thì ngừng publish.
</details>

**4. Tolerant reader là gì? Jackson và System.Text.Json mặc định khác nhau thế nào?**
<details><summary>Đáp án</summary>

Consumer chỉ đọc những gì cần, bỏ qua trường lạ, có mặc định cho trường thiếu, để producer thêm trường không làm hỏng consumer. System.Text.Json mặc định bỏ qua trường lạ. Jackson mặc định ném lỗi với trường lạ (`FAIL_ON_UNKNOWN_PROPERTIES`), nhưng `ObjectMapper` của Spring Boot đã tắt; `ObjectMapper` tự tạo thì phải tắt thủ công.
</details>

**5. Vì sao không nên dùng header `__TypeId__` mặc định của Spring khi giao tiếp đa ngôn ngữ?**
<details><summary>Đáp án</summary>

Nó chứa tên class Java đầy đủ: consumer ngôn ngữ khác không hiểu, đổi tên package/class phá vỡ consumer, và deserialize theo tên kiểu do message chỉ định là rủi ro bảo mật. Nên ánh xạ tên logic ↔ class (`setIdClassMapping`), giới hạn trusted packages, và dùng property `type` với tên logic.
</details>

**6. Metadata nào nên đặt trong property AMQP thay vì body?**
<details><summary>Đáp án</summary>

message_id, type (tên logic + phiên bản), content_type, timestamp, app_id, correlation_id; header cho traceparent, phiên bản schema hoặc thông tin mở rộng. Lý do: đọc được mà không parse body, là chuẩn chung giữa các ngôn ngữ, dùng được cho router, công cụ DLQ/replay, tracing và log.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Viết `OrderPlacedV1` ở C# và Java; serialize ở một bên, deserialize ở bên kia. Kiểm tra ngày giờ, tiền, enum giữ nguyên.
2. Thêm trường `channel` vào producer; xác nhận consumer cũ (không có trường) ở cả C# (System.Text.Json) và Java (`new ObjectMapper()` và `ObjectMapper` của Spring Boot) xử lý thế nào.

**Trung bình**
3. Cấu hình `Jackson2JsonMessageConverter` với `setIdClassMapping`; gửi từ Spring, nhận bằng C# dựa vào property `type`; gửi từ C#, nhận bằng `@RabbitListener` không có `__TypeId__`.
4. Viết file AsyncAPI cho `sales.events` (ba sự kiện) và sinh tài liệu HTML bằng AsyncAPI CLI.

**Nâng cao**
5. Thực hiện kịch bản chuyển `total` sang v2 theo 5 bước, với hai consumer chuyển ở hai thời điểm khác nhau; chứng minh không mất và không xử lý trùng đơn nào trong lúc chạy song song.
6. Viết test trong CI: với mỗi file message mẫu `samples/*.json`, validate theo JSON Schema trích từ AsyncAPI; thêm một thay đổi phá vỡ và xác nhận CI báo lỗi.

---

## 🔗 Tài liệu tham khảo

- Martin Fowler: [What do you mean by "Event-Driven"?](https://martinfowler.com/articles/201701/event-driven.html) (event notification, event-carried state transfer)
- Gregor Hohpe, Bobby Woolf: *Enterprise Integration Patterns*: Command Message, Event Message, Document Message, Envelope Wrapper, Canonical Data Model
- [AsyncAPI Specification 3.0](https://www.asyncapi.com/docs/reference/specification/v3.0.0) · [AMQP bindings](https://github.com/asyncapi/bindings/tree/master/amqp)
- [CloudEvents Specification](https://cloudevents.io/)
- [Spring AMQP: Message Converters (Jackson2JsonMessageConverter, type mapping)](https://docs.spring.io/spring-amqp/reference/amqp/message-converters.html)
- [System.Text.Json: overview & customization](https://learn.microsoft.com/dotnet/standard/serialization/system-text-json/overview)
- [W3C Trace Context](https://www.w3.org/TR/trace-context/)
- Liên quan trong repo: [Bài 3](03-exchanges-routing.md) · [Bài 6](06-reliable-consuming.md) · [Bài 13: Kiểm thử](13-testing.md)
