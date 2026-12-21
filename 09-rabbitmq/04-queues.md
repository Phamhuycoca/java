# Bài 4: Queue ⭐

> Chuyên đề: RabbitMQ · [← Bài trước](03-exchanges-routing.md) · [Roadmap](ROADMAP.md) · [Bài sau →](05-reliable-publishing.md)

> **Bối cảnh:** Thứ Sáu, team Analytics tắt consumer để nâng cấp, rồi quên bật lại. Queue `analytics.orders` dồn dần qua cuối tuần: 3 triệu message, 6 GB. Sáng Chủ nhật RabbitMQ chạm ngưỡng bộ nhớ và **chặn mọi publisher**, kể cả `OrderService`. Khách không đặt hàng được, chỉ vì một queue "không quan trọng" của team khác. Cùng tuần đó, node RabbitMQ duy nhất bị khởi động lại và queue classic `notification.order-placed` mất message đang chờ vì không có bản sao. Bài này về **queue**: các loại queue, các thuộc tính và giới hạn, và ai nên khai báo chúng.

## 🎯 Mục tiêu

- Hiểu các thuộc tính của queue: durable, exclusive, auto-delete, arguments.
- Chọn đúng loại queue: **classic, quorum, stream**.
- Dùng TTL, giới hạn độ dài, chế độ overflow để bảo vệ broker.
- Biết **single active consumer** và **priority queue** dùng khi nào.
- Quyết định topology được khai báo ở đâu: code ứng dụng hay hạ tầng (definitions, policy, operator).

## 🧰 Chuẩn bị

- Môi trường ở [bài 2](02-setup-tools.md), exchange ở [bài 3](03-exchanges-routing.md).

---

## 📚 Lý thuyết

### 1. Thuộc tính khi khai báo queue

| Thuộc tính | Ý nghĩa | Ghi chú |
|---|---|---|
| `name` | Tên queue; để rỗng thì server sinh tên `amq.gen-...` | Tiền tố `amq.` dành cho hệ thống |
| `durable` | Định nghĩa queue còn sau khi broker restart | Durable queue **không** tự làm message bền; message cũng phải persistent ([bài 5](05-reliable-publishing.md)) |
| `exclusive` | Chỉ connection đã khai báo được dùng; xóa khi connection đóng | Dùng cho queue tạm của một instance (xóa cache, reply queue) |
| `auto_delete` | Xóa khi consumer cuối cùng hủy đăng ký | Queue chưa từng có consumer thì không bị xóa |
| `arguments` | Tham số mở rộng `x-...`: loại queue, TTL, giới hạn, dead letter... | Nhiều tham số nên đặt bằng policy (mục 4) |

> ⚠️ Queue **non-durable và không exclusive** (transient non-exclusive) đã bị đánh dấu deprecated trong RabbitMQ 4.x. Queue nghiệp vụ: durable. Queue tạm: exclusive.

Giống exchange, khai báo queue là idempotent nếu thuộc tính giống hệt; khác thuộc tính (ví dụ đã là classic mà khai báo lại với `x-queue-type: quorum`) sẽ gặp `PRECONDITION_FAILED`. **Không đổi được loại queue tại chỗ**: phải tạo queue mới và chuyển consumer/binding sang (bài tập 5).

### 2. Ba loại queue

| | Classic | Quorum | Stream |
|---|---|---|---|
| Bản sao (replication) | **Không** (từ 4.0 bỏ mirroring) | Có, theo **Raft** (thường 3 hoặc 5 bản trên các node) | Có |
| Mất một node | Queue trên node đó không dùng được; dữ liệu có thể mất nếu đĩa hỏng | Vẫn hoạt động nếu còn đa số (2/3) | Vẫn hoạt động nếu còn đa số |
| Message sau khi ack | Bị xóa | Bị xóa | **Giữ lại** theo thời gian/dung lượng, đọc lại được |
| Exclusive / non-durable | Có | Không (luôn durable) | Không |
| Xử lý poison message | Không có sẵn | **Delivery limit** (mặc định 20 từ 4.0), quá số lần thì dead-letter hoặc bỏ | Không áp dụng |
| Priority | Có (`x-max-priority`) | Có từ 4.0 (hai mức: cao/thường) | Không |
| Thông lượng một queue | Cao nhất | Cao, độ trễ ghi lớn hơn chút (phải đồng bộ bản sao) | Rất cao, nhất là khi nhiều consumer đọc |
| Dùng cho | Queue tạm, exclusive, dữ liệu mất cũng không sao | **Mặc định cho dữ liệu nghiệp vụ** | Log sự kiện, fan-out lớn, cần replay ([bài 14](14-streams.md)) |

Khai báo bằng argument `x-queue-type`: `classic` (mặc định cũ), `quorum`, `stream`. Có thể đặt mặc định cho vhost (`default_queue_type`, [bài 2](02-setup-tools.md)).

**Quorum queue hoạt động thế nào (tóm tắt):**

```
          publish
            │
            ▼
      ┌──────────┐   replicate   ┌──────────┐
      │ Leader   │──────────────▶│ Follower │  node 2
      │ (node 1) │──────────────▶│ Follower │  node 3
      └──────────┘               └──────────┘
   message được xác nhận (confirm) khi ĐA SỐ (2/3) đã ghi đĩa
   leader chết → các follower bầu leader mới, consumer tiếp tục
```

- Trên **một node** (môi trường dev), quorum queue vẫn chạy được với 1 bản, dùng để code và cấu hình **giống production**.
- Quorum queue ghi mọi message xuống đĩa: phù hợp dữ liệu quan trọng, nhưng tốn đĩa/IO hơn classic.
- Cluster và Raft được bàn kỹ ở [bài 15](15-cluster-ha.md).

**Khi nào vẫn dùng classic trong RabbitMQ 4?** Queue exclusive/tạm (xóa cache, reply queue của RPC), queue dữ liệu không quan trọng cần thông lượng tối đa, hoặc hệ thống chỉ có một node và chấp nhận rủi ro.

### 3. Các tham số quan trọng

| Tham số (argument) | Policy key | Ý nghĩa |
|---|---|---|
| `x-queue-type` | (không có) | `classic` / `quorum` / `stream`; chỉ đặt lúc khai báo |
| `x-message-ttl` | `message-ttl` | Message nằm trong queue quá N ms thì hết hạn |
| `x-expires` | `expires` | **Queue** không được dùng (không consumer, không get, không khai báo lại) quá N ms thì bị xóa |
| `x-max-length` | `max-length` | Số message tối đa (đang ready) |
| `x-max-length-bytes` | `max-length-bytes` | Tổng dung lượng body tối đa |
| `x-overflow` | `overflow` | Hành vi khi vượt giới hạn: `drop-head`, `reject-publish`, `reject-publish-dlx` |
| `x-dead-letter-exchange` | `dead-letter-exchange` | Message bị reject/hết hạn/bị đẩy ra đi về đâu ([bài 7](07-retry-dead-letter.md)) |
| `x-dead-letter-routing-key` | `dead-letter-routing-key` | Routing key thay thế khi dead-letter |
| `x-delivery-limit` | `delivery-limit` | (Quorum) số lần giao lại tối đa trước khi dead-letter |
| `x-single-active-consumer` | (không có) | Chỉ một consumer nhận tại một thời điểm (mục 6) |
| `x-max-priority` | (không có) | (Classic) số mức priority (mục 7) |

### 4. Policy: cấu hình queue lúc chạy

Policy áp tham số cho mọi queue/exchange có **tên khớp regex**, và đổi được bất cứ lúc nào mà không phải xóa queue.

```bash
# mọi queue của notification-service: tối đa 100.000 message, hết hạn sau 1 ngày, dead letter về notification.dlx
rabbitmqctl set_policy -p bookstore notification-defaults "^notification\." \
  '{"max-length":100000,"message-ttl":86400000,"dead-letter-exchange":"notification.dlx"}' \
  --priority 10 --apply-to queues

rabbitmqctl list_policies -p bookstore
rabbitmqctl clear_policy  -p bookstore notification-defaults
```

Quy tắc cần nhớ:
- **Mỗi queue chỉ chịu một policy** (policy khớp có `priority` cao nhất). Hai policy khớp cùng queue **không gộp** với nhau: viết policy sao cho đủ các khóa cần thiết.
- Cùng một khóa có cả **argument** và **policy**: argument được ưu tiên. Đây là lý do không nên rải argument khắp code: muốn đổi phải xóa queue.
- **Operator policy** (`set_operator_policy`): do người vận hành đặt để **giới hạn** (max-length, message-ttl, expires...), được áp **cùng** với policy thường; nếu cả hai có cùng khóa thì **giá trị nhỏ hơn** thắng. Dùng để đặt "trần an toàn" mà team ứng dụng không vượt được.

### 5. TTL, giới hạn độ dài và overflow

**Message TTL** có hai cách:
- Theo queue (`x-message-ttl` / policy `message-ttl`): mọi message cùng thời hạn, hết hạn đúng lúc.
- Theo message (property `expiration`, chuỗi số ms): mỗi message một thời hạn.

> ⚠️ Với TTL theo message, message hết hạn chỉ bị loại khi nó **lên tới đầu queue**. Message TTL 5 giây nằm sau message TTL 1 giờ sẽ nằm chờ tới 1 giờ. Đây là lý do mô hình "retry có delay" ở [bài 7](07-retry-dead-letter.md) dùng **mỗi mức delay một queue** với TTL theo queue.

**Giới hạn độ dài** và **overflow**:

| `overflow` | Khi queue đầy, message mới... | Publisher biết không? | Dùng cho |
|---|---|---|---|
| `drop-head` (mặc định) | Được nhận; message **cũ nhất** bị bỏ (hoặc dead-letter nếu có DLX) | Không | Dữ liệu mà bản mới quan trọng hơn bản cũ: "sách vừa xem", trạng thái mới nhất |
| `reject-publish` | Bị từ chối | Có, nếu bật publisher confirms (nhận nack) | Dữ liệu không được bỏ âm thầm; publisher tự xử lý (báo lỗi, lưu tạm, retry sau) |
| `reject-publish-dlx` | Bị từ chối và đưa sang DLX | Có (nack) | Như trên, kèm lưu lại bản message bị từ chối |

**Queue TTL** (`expires`) dọn queue bỏ hoang: ví dụ queue của một instance tính năng thử nghiệm đã tắt, tự xóa sau 7 ngày không dùng.

### 6. Single active consumer

Mặc định nhiều consumer trên cùng queue nhận message **xen kẽ** (round-robin theo prefetch), nên thứ tự xử lý không đảm bảo. Với `x-single-active-consumer: true`:
- Chỉ **một** consumer được giao message tại một thời điểm; các consumer khác đứng chờ.
- Consumer đang hoạt động chết → broker chuyển sang consumer tiếp theo (failover tự động).
- Đổi lại: **không** scale ngang được trên queue đó.

Dùng khi cần **xử lý đúng thứ tự** và vẫn muốn có instance dự phòng, ví dụ đồng bộ tồn kho sang hệ thống ERP theo đúng thứ tự thay đổi. Muốn vừa giữ thứ tự theo khóa vừa scale: chia thành nhiều queue theo khóa (consistent hash exchange, [bài 3](03-exchanges-routing.md)) và mỗi queue một single active consumer.

### 7. Priority queue

- Classic: `x-max-priority: N` (khuyến nghị N ≤ 10, mỗi mức tốn thêm tài nguyên), message đặt property `priority`.
- Quorum (từ 4.0): hỗ trợ priority đơn giản với hai mức (cao/thường).
- Priority chỉ có tác dụng khi **có message tồn đọng**; nếu consumer xử lý kịp, mọi message đều đi ngay. Prefetch lớn làm priority kém tác dụng (message ưu tiên thấp đã nằm sẵn ở consumer).

Thay thế thường rõ ràng hơn: **hai queue riêng** (`email.transactional` cho email xác nhận đơn, `email.marketing` cho email quảng cáo) với số consumer khác nhau.

### 8. Queue và hiệu năng

- Một queue được phục vụ bởi một tiến trình (Erlang process) trên node leader, nên **một queue ≈ một lõi CPU**. Thông lượng của một queue có trần; để scale, chia việc ra **nhiều queue**.
- **Queue ngắn là queue khỏe**: queue dài tốn bộ nhớ/đĩa, làm chậm khởi động lại và đồng bộ bản sao. Hệ thống khỏe khi queue thường xuyên gần 0; queue dồn là **triệu chứng** (consumer chậm/chết) cần cảnh báo, không phải trạng thái bình thường.
- Một broker chịu được hàng nghìn queue, nhưng hàng chục nghìn queue sẽ tốn bộ nhớ và làm chậm quản trị. Không tạo queue cho mỗi người dùng/mỗi đơn hàng.

---

## 💻 Code: khai báo queue đúng cách

**C#**

```csharp
static Dictionary<string, object?> QuorumArgs(int deliveryLimit = 10) => new()
{
    ["x-queue-type"] = "quorum",
    ["x-delivery-limit"] = deliveryLimit,
};

// Queue nghiệp vụ: quorum, durable
await channel.QueueDeclareAsync("notification.sales-order-placed",
    durable: true, exclusive: false, autoDelete: false, arguments: QuorumArgs());

// Đồng bộ ERP theo đúng thứ tự: single active consumer
await channel.QueueDeclareAsync("erp.inventory-changes", durable: true, exclusive: false, autoDelete: false,
    arguments: new Dictionary<string, object?>
    {
        ["x-queue-type"] = "quorum",
        ["x-single-active-consumer"] = true,
    });

// "Sách vừa xem" để tính gợi ý: chỉ cần dữ liệu mới, giữ tối đa 50.000 message
await channel.QueueDeclareAsync("recommendation.recently-viewed", durable: true, exclusive: false, autoDelete: false,
    arguments: new Dictionary<string, object?>
    {
        ["x-queue-type"] = "quorum",
        ["x-max-length"] = 50_000,
        ["x-overflow"] = "drop-head",
    });

// Kiểm tra queue tồn tại mà không khai báo (cần ít quyền hơn): ném lỗi nếu không có
var info = await channel.QueueDeclarePassiveAsync("notification.sales-order-placed");
Console.WriteLine($"{info.MessageCount} message, {info.ConsumerCount} consumer");
```

**Java (amqp-client)**

```java
channel.queueDeclare("notification.sales-order-placed", true, false, false,
    Map.of("x-queue-type", "quorum", "x-delivery-limit", 10));

channel.queueDeclare("erp.inventory-changes", true, false, false,
    Map.of("x-queue-type", "quorum", "x-single-active-consumer", true));

channel.queueDeclare("recommendation.recently-viewed", true, false, false,
    Map.of("x-queue-type", "quorum", "x-max-length", 50_000, "x-overflow", "drop-head"));

AMQP.Queue.DeclareOk ok = channel.queueDeclarePassive("notification.sales-order-placed");
System.out.printf("%d message, %d consumer%n", ok.getMessageCount(), ok.getConsumerCount());
```

**Java (Spring AMQP)**: `QueueBuilder` có sẵn các tham số:

```java
@Bean
Queue notificationOrderPlaced() {
    return QueueBuilder.durable("notification.sales-order-placed")
            .quorum()
            .deliveryLimit(10)
            .build();
}

@Bean
Queue erpInventoryChanges() {
    return QueueBuilder.durable("erp.inventory-changes").quorum().singleActiveConsumer().build();
}

@Bean
Queue recentlyViewed() {
    return QueueBuilder.durable("recommendation.recently-viewed")
            .quorum()
            .maxLength(50_000)
            .overflow(QueueBuilder.Overflow.dropHead)
            .build();
}
```

> 💡 Giá trị số trong arguments: client .NET và Java gửi đúng kiểu số nguyên. Nếu khai báo qua Management UI, nhớ chọn kiểu **Number** cho `x-max-length`, nếu không nó thành chuỗi và broker bỏ qua hoặc báo lỗi.

---

## 🛒 Áp dụng vào bookstore

### Chọn loại queue cho từng queue

| Queue | Loại | Tham số / policy | Lý do |
|---|---|---|---|
| `notification.sales-order-placed` | quorum | delivery-limit 10, DLX | Email xác nhận đơn: không được mất |
| `shipping.sales-order-paid` | quorum | delivery-limit 10, DLX | Giao hàng: không được mất |
| `erp.inventory-changes` | quorum | single active consumer | Thứ tự quan trọng, cần dự phòng |
| `recommendation.recently-viewed` | quorum | max-length 50.000, drop-head | Chỉ cần dữ liệu mới, không để phình |
| Queue xóa cache của mỗi instance CatalogApi | classic, exclusive | | Tạm thời, theo vòng đời instance |
| `reporting.sales-all` | quorum (hoặc stream, [bài 14](14-streams.md)) | max-length-bytes | Khối lượng lớn, có thể cần đọc lại |

### Chặn sự cố "một queue làm sập cả broker"

Sự cố ở phần Bối cảnh xảy ra vì broker có một **ngưỡng bộ nhớ chung**: khi chạm ngưỡng, broker chặn **mọi** connection đang publish ([bài 16](16-operations-security.md)). Một queue vô chủ có thể ảnh hưởng toàn hệ thống. Ba lớp bảo vệ:

1. **Operator policy làm "trần an toàn"** cho mọi queue, team ứng dụng không vượt được:

```bash
rabbitmqctl set_operator_policy -p bookstore safety-cap ".*" \
  '{"max-length-bytes":1073741824}' --apply-to queues          # tối đa 1 GiB mỗi queue
```

2. **Giới hạn riêng cho queue không quan trọng**, chọn overflow phù hợp:

```bash
rabbitmqctl set_policy -p bookstore analytics-limits "^analytics\." \
  '{"max-length":500000,"overflow":"drop-head","dead-letter-exchange":"analytics.dlx"}' --apply-to queues
```

3. **Cảnh báo** khi queue dồn hoặc không có consumer (Prometheus, [bài 16](16-operations-security.md)): `messages_ready > ngưỡng trong 10 phút`, `consumers == 0 trong 5 phút`. Giới hạn chỉ là lưới an toàn; cảnh báo mới giúp sửa nguyên nhân.

> ⚠️ Đặt `reject-publish` cho queue của consumer **phụ** (analytics) là nguy hiểm: khi queue đầy, publish của `OrderService` vào exchange chung sẽ nhận **nack** (message được định tuyến tới nhiều queue, chỉ cần một queue từ chối là publisher nhận nack, dù message vẫn vào được các queue còn lại). Publisher có cơ chế retry sẽ gửi lại, và các queue quan trọng nhận **trùng**. Với queue phụ, dùng `drop-head`.

### Ai khai báo topology?

| | Ứng dụng tự khai báo lúc khởi động | Hạ tầng khai báo (definitions, Terraform, Messaging Topology Operator) |
|---|---|---|
| Ưu | Dev nhanh, topology đi cùng code, test dễ | Kiểm soát tập trung, review được, phân quyền chặt (ứng dụng không cần quyền `configure`) |
| Nhược | Ứng dụng cần quyền configure; nhiều service khai báo cùng đối tượng dễ lệch | Thêm một bước khi đổi topology, cần quy trình |
| Hợp với | Team nhỏ, giai đoạn đầu, môi trường dev/test | Nhiều team, production, yêu cầu tuân thủ |

Cách phối hợp phổ biến và hợp lý:
- **Consumer khai báo queue + binding của mình** trong code (idempotent), **publisher khai báo exchange của mình**. Không ai khai báo đối tượng của người khác.
- Các thuộc tính "vận hành" (TTL, max-length, DLX, AE) đặt bằng **policy** do hạ tầng quản lý, không hard-code trong argument.
- Production: chạy với quyền hạn chế; topology đã được tạo sẵn bởi pipeline hạ tầng, ứng dụng chỉ khai báo passive để kiểm tra (hoặc khai báo giống hệt, không có hại).

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Nghĩ `durable: true` là message không mất | Message non-persistent vẫn mất khi restart | Durable queue **và** persistent message **và** publisher confirms ([bài 5](05-reliable-publishing.md)) |
| Dùng classic queue cho dữ liệu nghiệp vụ trên cluster | Mất node là mất queue | Quorum queue |
| Đổi `x-queue-type` của queue đang có bằng cách khai báo lại | `PRECONDITION_FAILED` | Tạo queue mới, chuyển binding/consumer, xả queue cũ |
| Đặt TTL/max-length/DLX bằng argument trong code | Muốn đổi phải xóa queue | Policy |
| Hai policy khớp cùng queue và nghĩ chúng gộp lại | Chỉ policy priority cao nhất có hiệu lực, thiếu khóa | Một policy đầy đủ cho mỗi nhóm queue; dùng `priority` rõ ràng |
| TTL theo message khác nhau trong cùng queue | Message hết hạn bị kẹt sau message TTL dài | TTL theo queue; mỗi mức TTL một queue |
| Queue không giới hạn, không cảnh báo | Một queue vô chủ làm broker chạm memory alarm, chặn mọi publisher | Operator policy làm trần + cảnh báo độ dài queue / consumer = 0 |
| `reject-publish` trên queue phụ dùng chung exchange | Publisher chính bị nack | `drop-head` cho queue phụ |
| Tạo queue cho mỗi user/đơn hàng | Hàng chục nghìn queue, broker chậm | Queue theo **loại việc**, phân biệt dữ liệu trong message |

---

## 💼 Câu hỏi phỏng vấn

**1. Durable queue và persistent message khác nhau thế nào?**
<details><summary>Đáp án</summary>

Durable là thuộc tính của **queue**: định nghĩa queue còn sau khi broker restart. Persistent (delivery mode 2) là thuộc tính của **message**: message được ghi đĩa. Message chỉ sống sót sau restart nếu cả queue durable và message persistent (quorum queue luôn ghi đĩa). Thêm publisher confirms để biết broker đã thực sự nhận.
</details>

**2. Classic, quorum và stream queue khác nhau thế nào? Mặc định nên chọn gì?**
<details><summary>Đáp án</summary>

Classic: không replication (RabbitMQ 4 bỏ mirroring), hỗ trợ exclusive/non-durable, hợp queue tạm. Quorum: replication theo Raft, chịu được mất thiểu số node, có delivery limit xử lý poison message, luôn durable; mặc định cho dữ liệu nghiệp vụ. Stream: log append-only, message giữ lại sau khi đọc, đọc lại được theo offset, hợp fan-out lớn và replay.
</details>

**3. Vì sao quorum queue không thể exclusive?**
<details><summary>Đáp án</summary>

Quorum queue được thiết kế để bền và sẵn sàng cao: dữ liệu nhân bản trên nhiều node và sống độc lập với bất kỳ connection nào. Exclusive queue gắn với vòng đời một connection và bị xóa khi connection đóng, mâu thuẫn với mục tiêu đó. Queue tạm dùng classic exclusive.
</details>

**4. TTL theo message có bẫy gì?**
<details><summary>Đáp án</summary>

Message hết hạn chỉ bị loại khi lên tới đầu queue. Nếu queue chứa message TTL khác nhau, message TTL ngắn nằm sau message TTL dài sẽ chờ quá hạn. Giải pháp: TTL theo queue, mỗi mức TTL một queue riêng.
</details>

**5. Các chế độ overflow khác nhau thế nào? Khi nào dùng?**
<details><summary>Đáp án</summary>

`drop-head`: nhận message mới, bỏ (hoặc dead-letter) message cũ nhất; hợp dữ liệu mà bản mới quan trọng hơn. `reject-publish`: từ chối message mới, publisher nhận nack nếu bật confirms; hợp dữ liệu không được bỏ âm thầm. `reject-publish-dlx`: từ chối và đưa bản bị từ chối sang DLX. Cẩn thận `reject-publish` trên queue phụ của exchange chung: publisher nhận nack vì một queue phụ đầy.
</details>

**6. Single active consumer dùng khi nào?**
<details><summary>Đáp án</summary>

Khi cần xử lý message đúng thứ tự trong một queue nhưng vẫn muốn instance dự phòng: chỉ một consumer nhận tại một thời điểm, consumer đó chết thì broker tự chuyển sang consumer khác. Đổi lại không scale ngang được trên queue đó; muốn scale thì chia nhiều queue theo khóa.
</details>

**7. Policy và argument khác nhau thế nào? Khi nào dùng operator policy?**
<details><summary>Đáp án</summary>

Argument gắn cố định lúc khai báo, muốn đổi phải xóa queue; một số tham số chỉ đặt được bằng argument (`x-queue-type`, single active consumer). Policy áp theo regex tên, đổi được lúc chạy; mỗi queue chịu một policy có priority cao nhất; argument thắng policy nếu trùng khóa. Operator policy do người vận hành đặt để giới hạn (max-length, ttl...), áp cùng policy thường và giá trị nhỏ hơn thắng; dùng làm trần an toàn.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Khai báo một classic và một quorum queue, gửi 100 message persistent vào mỗi queue, restart container, kiểm tra số message còn lại. Lặp lại với message non-persistent.
2. Tạo queue `x-max-length: 5`, gửi 10 message đánh số 1–10, xem còn lại những message nào với `drop-head` và với `reject-publish`.

**Trung bình**
3. Tạo queue không TTL, gửi message A (`expiration = 60000`) rồi B (`expiration = 1000`). Chờ 5 giây và xem B còn không. Giải thích.
4. Khai báo `erp.inventory-changes` với single active consumer, chạy 3 consumer. Quan sát trên Management UI consumer nào đang hoạt động; tắt nó và xem failover.

**Nâng cao**
5. Chuyển `notification.sales-order-placed` từ classic sang quorum **không mất message**: viết các bước (tạo queue mới, thêm binding, chuyển consumer, chờ queue cũ cạn hoặc dùng Shovel để chuyển message, gỡ binding và xóa queue cũ) và thực hiện thử.
6. Tái hiện sự cố ở phần Bối cảnh trên máy local: giảm `vm_memory_high_watermark` thật thấp, tạo queue không consumer và đẩy message tới khi broker chặn publisher. Quan sát trạng thái `blocked` trên tab Connections, rồi áp operator policy để ngăn tái diễn.

---

## 🔗 Tài liệu tham khảo

- [RabbitMQ: Queues](https://www.rabbitmq.com/docs/queues)
- [RabbitMQ: Quorum Queues](https://www.rabbitmq.com/docs/quorum-queues) · [Classic Queues](https://www.rabbitmq.com/docs/classic-queues)
- [RabbitMQ: Policies (kể cả operator policies)](https://www.rabbitmq.com/docs/policies)
- [RabbitMQ: TTL](https://www.rabbitmq.com/docs/ttl) · [Queue Length Limit](https://www.rabbitmq.com/docs/maxlength)
- [RabbitMQ: Consumers (Single Active Consumer)](https://www.rabbitmq.com/docs/consumers#single-active-consumer) · [Priority](https://www.rabbitmq.com/docs/priority)
- [Spring AMQP: QueueBuilder](https://docs.spring.io/spring-amqp/reference/amqp/broker-configuration.html)
- Liên quan trong repo: [Bài 3: Exchange](03-exchanges-routing.md) · [Bài 2: Cài đặt](02-setup-tools.md)
