# Bài 3: Exchange & routing ⭐

> Chuyên đề: RabbitMQ · [← Bài trước](02-setup-tools.md) · [Roadmap](ROADMAP.md) · [Bài sau →](04-queues.md)

> **Bối cảnh:** Phiên bản đầu của bookstore cho `OrderService` publish **ba lần** cho mỗi đơn hàng: một lần vào queue `email`, một lần vào `loyalty`, một lần vào `analytics`. Khi team Gợi ý sách muốn nghe sự kiện đặt hàng, họ phải nhờ team Order sửa code thêm lần publish thứ tư. Sau đó team Kế toán chỉ muốn nghe đơn **đã thanh toán**, team Báo cáo muốn nghe **mọi** sự kiện của đơn... Đây là dấu hiệu publisher đang làm việc của **exchange**. Bài này đi qua bốn loại exchange, cách thiết kế routing key, và các cơ chế ít người biết nhưng rất hữu ích: exchange-to-exchange binding, alternate exchange.

## 🎯 Mục tiêu

- Dùng đúng bốn loại exchange: **direct, fanout, topic, headers**.
- Thiết kế **routing key** cho topic exchange để consumer tự chọn thứ mình cần.
- Biết các thuộc tính của exchange: durable, auto-delete, internal, arguments.
- Dùng **exchange-to-exchange binding** và **alternate exchange** để không mất message không định tuyến được.
- Thiết kế topology cho bookstore: exchange nào, ai sở hữu, đặt tên thế nào.

## 🧰 Chuẩn bị

- Môi trường ở [bài 2](02-setup-tools.md) (vhost `bookstore`, user `admin`).
- Mô hình exchange → binding → queue ở [bài 1](01-broker-amqp-fundamentals.md).

---

## 📚 Lý thuyết

### 1. Exchange: thuộc tính chung

| Thuộc tính | Ý nghĩa | Khuyến nghị |
|---|---|---|
| `name` | Tên, duy nhất trong vhost. Tiền tố `amq.` dành cho hệ thống | Đặt theo quy ước (mục 8) |
| `type` | `direct`, `fanout`, `topic`, `headers` (và loại từ plugin) | Mặc định nghĩ tới `topic` cho sự kiện |
| `durable` | Còn tồn tại sau khi broker restart | `true` cho mọi exchange nghiệp vụ |
| `auto_delete` | Tự xóa khi binding cuối cùng bị gỡ | Hầu như luôn `false` |
| `internal` | Producer không publish trực tiếp được, chỉ nhận từ exchange khác | Dùng cho exchange "trung gian" (mục 6) |
| `arguments` | Tham số mở rộng, ví dụ `alternate-exchange` | Ưu tiên đặt bằng **policy** thay vì argument (mục 7) |

> ⚠️ Khai báo lại một exchange **đã có** với thuộc tính khác (khác type, khác durable, khác arguments) sẽ bị broker từ chối với lỗi `PRECONDITION_FAILED` (406) và **đóng channel**. Hai service khai báo cùng một exchange theo hai cách khác nhau là nguồn lỗi hay gặp khi khởi động.

Khai báo (`ExchangeDeclare`) là **idempotent**: gọi lại với đúng thuộc tính cũ thì không có gì xảy ra. Vì vậy nhiều ứng dụng khai báo topology mỗi lần khởi động.

### 2. Direct exchange: khớp chính xác

Message đi tới mọi queue có binding key **bằng đúng** routing key.

```
                         routing key = "invoice.generate"
Producer ──▶ bookstore.commands (direct)
               ├── binding "invoice.generate" ──▶ invoice.generate    ✅
               ├── binding "email.send"       ──▶ email.send          ❌
               └── binding "invoice.generate" ──▶ audit.commands      ✅ (cùng key → mỗi queue một bản)
```

- Một queue có thể có **nhiều** binding (nhiều key).
- Nhiều queue cùng key → mỗi queue nhận một bản.
- Hợp với **command**: "hãy làm việc X", gửi tới đúng một nơi xử lý.

### 3. Fanout exchange: phát cho tất cả

Bỏ qua routing key, copy message vào **mọi** queue đã bind.

Ví dụ kinh điển: **xóa cache cục bộ** trên mọi instance. CatalogApi chạy 4 instance, mỗi instance giữ cache danh mục sách trong RAM. Khi admin sửa giá, mọi instance phải xóa cache. Mỗi instance tạo một queue **riêng, tạm thời** (exclusive, tên do server sinh) và bind vào exchange fanout `catalog.changed`:

```
Admin sửa giá ──▶ catalog.changed (fanout)
                    ├──▶ amq.gen-Xa1... (exclusive) ──▶ CatalogApi #1  → xóa cache
                    ├──▶ amq.gen-Pq9... (exclusive) ──▶ CatalogApi #2  → xóa cache
                    ├──▶ amq.gen-Kz3... (exclusive) ──▶ CatalogApi #3  → xóa cache
                    └──▶ amq.gen-Ub7... (exclusive) ──▶ CatalogApi #4  → xóa cache
                 instance tắt → connection đóng → queue exclusive tự xóa
```

> Đây là trường hợp **ngược** với work queue: muốn **mọi** instance nhận, nên mỗi instance một queue. Nếu 4 instance đọc chung một queue, mỗi message chỉ tới **một** instance, và 3 instance còn lại giữ cache cũ.

### 4. Topic exchange: khớp theo pattern

Routing key là các **từ** ngăn cách bởi dấu chấm. Binding key có thể chứa ký tự đại diện:
- `*` khớp **đúng một** từ.
- `#` khớp **không hoặc nhiều** từ.

| Binding key \ Routing key | `order.placed` | `order.paid` | `order.item.added` | `payment.failed` |
|---|:---:|:---:|:---:|:---:|
| `order.placed` | ✅ | | | |
| `order.*` | ✅ | ✅ | | |
| `order.#` | ✅ | ✅ | ✅ | |
| `*.paid` | | ✅ | | |
| `#.failed` | | | | ✅ |
| `#` | ✅ | ✅ | ✅ | ✅ |

- Binding `#` biến topic thành fanout; binding không có ký tự đại diện biến topic thành direct. Vì vậy **topic là lựa chọn mặc định linh hoạt nhất** cho sự kiện.
- Routing key tối đa 255 byte.
- Hiệu năng: topic exchange chậm hơn direct một chút do phải khớp pattern, nhưng với số binding thông thường (vài chục, vài trăm) khác biệt không đáng kể.

**Thiết kế routing key** (quyết định lâu dài, khó đổi):

```
<thực thể>.<sự kiện>                     order.placed, order.paid, book.price-changed
<miền>.<thực thể>.<sự kiện>              sales.order.placed, catalog.book.price-changed
<thực thể>.<sự kiện>.<thuộc tính lọc>    order.placed.hn, order.placed.hcm   (lọc theo khu vực)
```

Nguyên tắc:
- Đi từ **chung → riêng** (từ trái sang phải), để `order.#` hay `*.*.hn` có ý nghĩa.
- Chỉ đưa vào routing key những thuộc tính **consumer cần lọc** và **có ít giá trị** (khu vực, loại). Không đưa ID đơn hàng, email khách hàng.
- Dùng thì quá khứ cho sự kiện (`placed`, `paid`), động từ cho command (`invoice.generate`).
- Thống nhất một kiểu viết (chữ thường, gạch nối trong một từ: `price-changed`).

### 5. Headers exchange: định tuyến theo headers

Bỏ qua routing key, so sánh **headers** của message với **arguments** của binding:
- `x-match = all`: mọi cặp key/value trong binding phải khớp.
- `x-match = any`: ít nhất một cặp khớp.
- (Các biến thể `all-with-x`, `any-with-x` tính cả header bắt đầu bằng `x-`.)

```
Message headers: { format: "pdf", region: "hn" }

binding { x-match: all, format: pdf, region: hn }  ✅
binding { x-match: all, format: pdf, region: hcm } ❌
binding { x-match: any, format: xlsx, region: hn } ✅
```

Ít dùng trong thực tế: chậm hơn, khó đọc hơn, và hầu hết trường hợp topic làm được bằng routing key `export.pdf.hn`. Hữu ích khi tiêu chí lọc **nhiều chiều, không có thứ tự** tự nhiên.

### 6. Exchange-to-exchange binding

RabbitMQ cho phép bind **exchange vào exchange** (mở rộng của RabbitMQ, không có trong AMQP 0-9-1 gốc). Message đi qua exchange nguồn rồi được định tuyến tiếp ở exchange đích.

Ví dụ: team Analytics muốn nhận **mọi** sự kiện từ ba exchange của ba miền, nhưng không muốn quản lý binding tới từng exchange cho từng queue của mình:

```
sales.events   (topic) ──#──┐
catalog.events (topic) ──#──┼──▶ analytics.ingest (fanout, internal) ──▶ analytics.raw
payment.events (topic) ──#──┘                                        └──▶ analytics.audit
```

Thêm queue mới cho Analytics chỉ cần bind vào `analytics.ingest`. `internal = true` đảm bảo không ai publish thẳng vào `analytics.ingest`.

### 7. Alternate exchange: không để message "rơi" âm thầm

Exchange không có binding nào khớp → message bị **bỏ**, producer không hề biết (trừ khi dùng cờ `mandatory`, [bài 5](05-reliable-publishing.md)). Lỗi điển hình: publisher đổi routing key từ `order.placed` thành `order.created`, mọi consumer im lặng không nhận gì, và không ai phát hiện trong nhiều ngày.

**Alternate exchange (AE)**: nếu exchange không định tuyến được, message được chuyển sang AE.

```
OrderService ── "order.created" ──▶ bookstore.events (topic)
                                      │ không binding nào khớp
                                      ▼
                                  bookstore.unrouted (fanout) ──▶ bookstore.unrouted (queue) ──▶ cảnh báo
```

Đặt AE bằng **policy** (khuyến nghị) thay vì argument lúc khai báo:

```bash
rabbitmqctl set_policy -p bookstore unrouted-ae "^bookstore\.events$" \
  '{"alternate-exchange":"bookstore.unrouted"}' --apply-to exchanges
```

Vì sao policy tốt hơn argument:
- Đổi/thêm/bỏ được **lúc chạy**, không cần xóa và tạo lại exchange.
- Không gây `PRECONDITION_FAILED` khi service A khai báo có argument còn service B khai báo không có.
- Áp cho nhiều exchange bằng một regex.

| | Alternate exchange | Cờ `mandatory` |
|---|---|---|
| Ai biết message không định tuyến được | Broker giữ lại trong queue riêng | Producer nhận lại message (basic.return) |
| Cần sửa code producer | Không | Có (xử lý callback return) |
| Hợp với | Lưới an toàn chung cho cả hệ thống, cảnh báo vận hành | Producer cần **biết ngay** để xử lý (ví dụ báo lỗi, retry) |

Có thể dùng cả hai; khi exchange có AE, message được chuyển sang AE và **không** bị trả về producer (trừ khi AE cũng không định tuyến được).

### 8. Exchange từ plugin (biết là có)

| Plugin | Loại exchange | Dùng khi |
|---|---|---|
| `rabbitmq_consistent_hash_exchange` | `x-consistent-hash` | Chia message vào nhiều queue theo hash của routing key/header, để mọi message của **cùng một đơn hàng** vào cùng một queue (giữ thứ tự theo khóa) |
| `rabbitmq_delayed_message_exchange` | `x-delayed-message` | Trì hoãn message theo header `x-delay`; có giới hạn về độ bền và khối lượng, cân nhắc kỹ ([bài 7](07-retry-dead-letter.md)) |
| `rabbitmq_random_exchange`, `rabbitmq_recent_history_exchange`... | | Trường hợp đặc biệt |

---

## 💻 Code: khai báo và dùng các loại exchange

### Topic exchange + alternate exchange

**C#**

```csharp
await using var connection = await factory.CreateConnectionAsync("topology-setup");
await using var channel = await connection.CreateChannelAsync();

// 1. Alternate exchange + queue hứng message không định tuyến được
await channel.ExchangeDeclareAsync("bookstore.unrouted", ExchangeType.Fanout, durable: true);
await channel.QueueDeclareAsync("bookstore.unrouted", durable: true, exclusive: false, autoDelete: false,
    arguments: new Dictionary<string, object?> { ["x-queue-type"] = "quorum" });
await channel.QueueBindAsync("bookstore.unrouted", "bookstore.unrouted", routingKey: "");

// 2. Exchange sự kiện chính (AE gắn bằng policy, xem mục 7)
await channel.ExchangeDeclareAsync("bookstore.events", ExchangeType.Topic, durable: true);

// 3. Queue của từng consumer + binding
async Task BindAsync(string queue, params string[] keys)
{
    await channel.QueueDeclareAsync(queue, durable: true, exclusive: false, autoDelete: false,
        arguments: new Dictionary<string, object?> { ["x-queue-type"] = "quorum" });
    foreach (var key in keys)
        await channel.QueueBindAsync(queue, "bookstore.events", key);
}

await BindAsync("notification.order-placed", "order.placed");
await BindAsync("accounting.order-paid", "order.paid");
await BindAsync("reporting.orders", "order.#");
await BindAsync("ops.failures", "#.failed");
```

**Java**

```java
try (Connection connection = factory.newConnection("topology-setup");
     Channel channel = connection.createChannel()) {

    Map<String, Object> quorum = Map.of("x-queue-type", "quorum");

    channel.exchangeDeclare("bookstore.unrouted", BuiltinExchangeType.FANOUT, true);
    channel.queueDeclare("bookstore.unrouted", true, false, false, quorum);
    channel.queueBind("bookstore.unrouted", "bookstore.unrouted", "");

    channel.exchangeDeclare("bookstore.events", BuiltinExchangeType.TOPIC, true);

    var bindings = Map.of(
        "notification.order-placed", List.of("order.placed"),
        "accounting.order-paid",     List.of("order.paid"),
        "reporting.orders",          List.of("order.#"),
        "ops.failures",              List.of("#.failed"));

    for (var entry : bindings.entrySet()) {
        channel.queueDeclare(entry.getKey(), true, false, false, quorum);
        for (var key : entry.getValue()) channel.queueBind(entry.getKey(), "bookstore.events", key);
    }
}
```

Thử: publish `order.placed`, `order.paid`, `order.item.added`, `payment.failed`, `order.created`, rồi xem `list_queues`. Kết quả mong đợi:

| Queue | Nhận |
|---|---|
| `notification.order-placed` | `order.placed` |
| `accounting.order-paid` | `order.paid` |
| `reporting.orders` | `order.placed`, `order.paid`, `order.item.added`, `order.created` |
| `ops.failures` | `payment.failed` |
| `bookstore.unrouted` | không có gì: `order.created` đã khớp `order.#` của `reporting.orders` |

Để thấy AE hoạt động, publish `book.price-changed` (không queue nào bind): message vào `bookstore.unrouted`.

### Fanout cho xóa cache mọi instance

**C#**

```csharp
await channel.ExchangeDeclareAsync("catalog.changed", ExchangeType.Fanout, durable: true);

// Queue tên do server sinh, exclusive (chỉ connection này dùng), tự xóa khi connection đóng
var declared = await channel.QueueDeclareAsync(queue: "", durable: false, exclusive: true, autoDelete: true);
await channel.QueueBindAsync(declared.QueueName, "catalog.changed", routingKey: "");

var consumer = new AsyncEventingBasicConsumer(channel);
consumer.ReceivedAsync += (_, ea) =>
{
    cache.Remove("catalog:all");                          // IMemoryCache của instance này
    return Task.CompletedTask;
};
await channel.BasicConsumeAsync(declared.QueueName, autoAck: true, consumer);   // mất 1 lần xóa cache cũng không sao
```

**Java**

```java
channel.exchangeDeclare("catalog.changed", BuiltinExchangeType.FANOUT, true);
String queue = channel.queueDeclare().getQueue();          // không tham số = server-named, exclusive, auto-delete, non-durable
channel.queueBind(queue, "catalog.changed", "");
channel.basicConsume(queue, true, (tag, delivery) -> cache.invalidateAll(), tag -> {});
```

Queue exclusive luôn là **classic** queue (quorum queue không exclusive được) và mất khi instance tắt. Ở đây điều đó là mong muốn: instance mới khởi động sẽ tự nạp cache mới. `autoAck: true` chấp nhận được vì mất một thông báo xóa cache không gây hại lâu dài (nên kèm TTL cho cache để tự hết hạn).

### Headers exchange

**Java**

```java
channel.exchangeDeclare("bookstore.exports", BuiltinExchangeType.HEADERS, true);
channel.queueDeclare("export.pdf-hn", true, false, false, Map.<String, Object>of("x-queue-type", "quorum"));
channel.queueBind("export.pdf-hn", "bookstore.exports", "",
    Map.<String, Object>of("x-match", "all", "format", "pdf", "region", "hn"));

var props = new AMQP.BasicProperties.Builder()
    .headers(Map.<String, Object>of("format", "pdf", "region", "hn"))
    .build();
channel.basicPublish("bookstore.exports", "", props, payload);   // routing key bị bỏ qua
```

**C#**

```csharp
await channel.QueueBindAsync("export.pdf-hn", "bookstore.exports", routingKey: "",
    arguments: new Dictionary<string, object?> { ["x-match"] = "all", ["format"] = "pdf", ["region"] = "hn" });

var props = new BasicProperties { Headers = new Dictionary<string, object?> { ["format"] = "pdf", ["region"] = "hn" } };
await channel.BasicPublishAsync("bookstore.exports", "", mandatory: false, props, payload);
```

### Exchange-to-exchange

```csharp
await channel.ExchangeDeclareAsync("analytics.ingest", ExchangeType.Fanout, durable: true);
await channel.ExchangeBindAsync(destination: "analytics.ingest", source: "bookstore.events", routingKey: "#");
```

```java
channel.exchangeDeclare("analytics.ingest", BuiltinExchangeType.FANOUT, true, false, true, null);   // internal = true
channel.exchangeBind("analytics.ingest", "bookstore.events", "#");                                // destination, source, key
```

> ☕ **So với Spring:** Spring AMQP khai báo topology bằng bean, được `RabbitAdmin` tạo khi kết nối (chi tiết [bài 10](10-spring-amqp.md)):
> ```java
> @Bean TopicExchange events() { return ExchangeBuilder.topicExchange("bookstore.events").durable(true).build(); }
> @Bean Queue reporting() { return QueueBuilder.durable("reporting.orders").quorum().build(); }
> @Bean Binding reportingBinding() { return BindingBuilder.bind(reporting()).to(events()).with("order.#"); }
> ```

---

## 🛒 Áp dụng vào bookstore

### Code "trước": publisher biết mọi consumer

```csharp
// OrderService
await Publish(exchange: "", routingKey: "email-queue", order);        // default exchange, gửi thẳng tên queue
await Publish(exchange: "", routingKey: "loyalty-queue", order);
await Publish(exchange: "", routingKey: "analytics-queue", order);
// team Gợi ý sách: "thêm giúp bọn mình một dòng nhé"
```

Mùi:
- Publisher phụ thuộc vào **tên queue** của consumer: consumer đổi tên queue là publisher phải sửa.
- Gửi N lần cho N consumer: chậm, và nếu lần thứ 2 lỗi thì lần 1 đã đi, lần 3 chưa đi (không nhất quán).
- Consumer không tự chọn được: muốn "chỉ đơn đã thanh toán" phải xin thêm loại message.

### Thiết kế lại topology

Nguyên tắc: **publisher sở hữu exchange, consumer sở hữu queue và binding**.

```
Publisher (sở hữu exchange)          Consumer (sở hữu queue + binding)
──────────────────────────           ─────────────────────────────────────────────────
sales.events (topic)        ──────▶  notification.sales-order-placed   ← order.placed
  order.placed                       loyalty.sales-order-paid           ← order.paid
  order.paid                         shipping.sales-order-paid          ← order.paid
  order.cancelled                    reporting.sales-all                ← #
                                     recommendation.sales-order-placed  ← order.placed

payment.events (topic)      ──────▶  sales.payment-results              ← payment.*
  payment.succeeded / payment.failed  ops.failures                      ← #.failed

catalog.events (topic)      ──────▶  search.catalog-book-changes        ← book.*
  book.created / book.price-changed

bookstore.commands (direct) ──────▶  invoice.generate                   ← invoice.generate
                                     email.send                         ← email.send

AE cho mọi *.events         ──────▶  bookstore.unrouted (cảnh báo khi > 0)
```

**Quy ước đặt tên** (ghi vào tài liệu kiến trúc):

| Đối tượng | Quy ước | Ví dụ |
|---|---|---|
| Exchange sự kiện | `<miền>.events` (topic) | `sales.events`, `catalog.events` |
| Exchange command | `<miền>.commands` (direct) hoặc một `bookstore.commands` chung | `bookstore.commands` |
| Routing key sự kiện | `<thực thể>.<động từ quá khứ>` | `order.placed`, `book.price-changed` |
| Routing key command | `<thực thể/việc>.<động từ>` | `invoice.generate` |
| Queue | `<service tiêu thụ>.<nguồn>-<sự kiện>` | `notification.sales-order-placed` |
| Dead letter | `<queue>.dlq` | `notification.sales-order-placed.dlq` ([bài 7](07-retry-dead-letter.md)) |

Đặt tên queue bắt đầu bằng **service tiêu thụ** giúp phân quyền bằng regex (`^notification\..*`, xem [bài 2](02-setup-tools.md)) và nhìn `list_queues` là biết queue của ai.

**Một exchange chung hay mỗi miền một exchange?**

| | Một `bookstore.events` | Mỗi miền một exchange |
|---|---|---|
| Đơn giản ban đầu | ✅ | |
| Phân quyền publish theo miền | Khó (ai cũng write được vào cùng exchange) | ✅ `order-service` chỉ write `sales.events` |
| Tránh trùng routing key giữa các team | Phải thêm tiền tố miền vào key | ✅ tự nhiên |
| Nghe "mọi thứ" (analytics, audit) | ✅ một binding `#` | Dùng exchange-to-exchange (mục 6) |

Hệ thống nhỏ, một team: một exchange chung là đủ. Nhiều team, nhiều miền: mỗi miền một exchange.

### Sau khi refactor

```csharp
// OrderService: publish MỘT lần, không biết ai nghe
await events.PublishAsync("sales.events", "order.placed", new OrderPlaced(...), ct);
```

Team Gợi ý sách tự thêm queue `recommendation.sales-order-placed` + binding `order.placed`, không cần ai sửa `OrderService`.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Publisher gửi thẳng vào tên queue của consumer (default exchange) cho sự kiện | Phụ thuộc chặt, gửi N lần | Publish vào exchange topic/fanout, consumer tự bind |
| Nhiều instance đọc chung một queue khi cần **mọi** instance nhận (xóa cache) | Chỉ một instance nhận mỗi message | Mỗi instance một queue exclusive bind vào fanout |
| Đưa ID/dữ liệu biến thiên vào routing key | Không ai bind được hữu ích, khó đọc | Chỉ đưa thuộc tính lọc ít giá trị; ID để trong body/headers |
| Đổi routing key mà không báo consumer | Message bị bỏ âm thầm | Alternate exchange + cảnh báo; coi routing key là **hợp đồng** |
| Khai báo cùng exchange với thuộc tính khác nhau ở hai service | `PRECONDITION_FAILED`, channel bị đóng | Một chủ sở hữu khai báo; thuộc tính tùy chọn (AE, TTL...) đặt bằng policy |
| Dùng headers exchange cho việc topic làm được | Chậm hơn, khó đọc | Topic với routing key có cấu trúc |
| Binding `#` cho consumer chỉ cần vài loại sự kiện | Nhận và bỏ qua rất nhiều message thừa | Bind đúng key cần thiết |

---

## 💼 Câu hỏi phỏng vấn

**1. Kể bốn loại exchange và khi nào dùng mỗi loại.**
<details><summary>Đáp án</summary>

`direct`: routing key khớp chính xác; hợp với command gửi tới đúng nơi xử lý. `fanout`: copy tới mọi queue đã bind; hợp với broadcast (xóa cache mọi instance). `topic`: khớp pattern với `*` (một từ) và `#` (không hoặc nhiều từ); lựa chọn mặc định cho sự kiện vì linh hoạt nhất. `headers`: khớp theo headers với `x-match all/any`; dùng khi lọc nhiều chiều không thứ tự, ít gặp.
</details>

**2. Trong topic exchange, `order.*` và `order.#` khác nhau thế nào?**
<details><summary>Đáp án</summary>

`*` khớp đúng một từ: `order.*` khớp `order.placed` nhưng không khớp `order.item.added` hay `order`. `#` khớp không hoặc nhiều từ: `order.#` khớp `order`, `order.placed`, `order.item.added`.
</details>

**3. Message publish vào exchange mà không queue nào khớp thì sao? Làm sao phát hiện?**
<details><summary>Đáp án</summary>

Bị bỏ âm thầm. Phát hiện bằng: cờ `mandatory` (broker trả message về producer qua basic.return), hoặc alternate exchange (message chuyển sang exchange khác, thường là fanout tới một queue để giám sát/cảnh báo). Trên HTTP API publish trả `routed: false`.
</details>

**4. Làm sao để mọi instance của một service đều nhận một thông báo, thay vì chỉ một instance?**
<details><summary>Đáp án</summary>

Mỗi instance khai báo một queue riêng (thường exclusive, server-named, auto-delete) và bind vào một exchange fanout (hoặc topic). Exchange copy message vào mọi queue. Ngược lại, nếu các instance đọc chung một queue thì là competing consumers: mỗi message chỉ tới một instance.
</details>

**5. Vì sao nên đặt alternate exchange, TTL, dead letter bằng policy thay vì argument khi khai báo?**
<details><summary>Đáp án</summary>

Policy đổi được lúc chạy mà không phải xóa/tạo lại exchange/queue; áp cho nhiều đối tượng bằng regex; tránh `PRECONDITION_FAILED` khi các service khai báo cùng đối tượng với argument khác nhau. Argument gắn cố định vào đối tượng lúc tạo, muốn đổi phải xóa và tạo lại (mất message trong queue).
</details>

**6. Exchange-to-exchange binding dùng để làm gì?**
<details><summary>Đáp án</summary>

Định tuyến nhiều tầng: gom message từ nhiều exchange vào một exchange trung gian (ví dụ analytics nghe mọi miền), hoặc tách một exchange lớn thành các exchange con. Kết hợp `internal = true` để exchange trung gian không nhận publish trực tiếp. Đây là mở rộng của RabbitMQ.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Dựng topology mục "Topic exchange + alternate exchange", đặt policy AE, publish 6 routing key trong bảng và kiểm tra kết quả bằng `list_queues`.
2. Viết bảng khớp cho các binding `*.*.hn`, `order.placed.*`, `#.hn` với routing key `order.placed.hn`, `order.placed`, `order.paid.hcm`, `book.price-changed.hn`.

**Trung bình**
3. Cài fanout xóa cache cho CatalogApi chạy 3 instance (C# hoặc Java). Sửa giá một cuốn sách, xác nhận cả 3 instance xóa cache. Thử lại với một queue dùng chung để thấy khác biệt.
4. Đổi routing key của publisher từ `order.placed` thành `order.created` và quan sát: queue nào không còn nhận, message đi đâu. Thêm cảnh báo khi `bookstore.unrouted` có message.

**Nâng cao**
5. Chuyển từ một `bookstore.events` sang ba exchange `sales.events`, `payment.events`, `catalog.events` mà không làm mất message: lập kế hoạch các bước (thêm exchange mới, exchange-to-exchange tạm thời, chuyển publisher, chuyển binding, gỡ exchange cũ).
6. Bật plugin `rabbitmq_consistent_hash_exchange`, chia sự kiện đơn hàng vào 4 queue theo `orderId` (đặt làm routing key), xác nhận mọi sự kiện của cùng một đơn luôn vào cùng một queue.

---

## 🔗 Tài liệu tham khảo

- [RabbitMQ: Exchanges](https://www.rabbitmq.com/docs/exchanges)
- [RabbitMQ Tutorials 3–5: Publish/Subscribe, Routing, Topics](https://www.rabbitmq.com/tutorials)
- [RabbitMQ: Exchange to Exchange Bindings](https://www.rabbitmq.com/docs/e2e)
- [RabbitMQ: Alternate Exchanges](https://www.rabbitmq.com/docs/ae)
- [RabbitMQ: Policies](https://www.rabbitmq.com/docs/policies)
- [Consistent Hash Exchange plugin](https://github.com/rabbitmq/rabbitmq-server/tree/main/deps/rabbitmq_consistent_hash_exchange)
- [Spring AMQP: Configuring the Broker](https://docs.spring.io/spring-amqp/reference/amqp/broker-configuration.html)
- Liên quan trong repo: [Bài 1](01-broker-amqp-fundamentals.md) · [Bài 2](02-setup-tools.md) · [Observer pattern](../06-design-patterns/19-observer.md)
