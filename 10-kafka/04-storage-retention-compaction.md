# Bài 4: Lưu trữ, retention & log compaction

> Chuyên đề: Kafka · [← Bài trước](03-topics-partitions-replication.md) · [Roadmap](ROADMAP.md) · [Bài sau →](05-reliable-producer.md)

> **Bối cảnh:** Đêm thứ Sáu, ba broker của bookstore cùng báo đĩa đầy 95%. Nguyên nhân: một bạn đặt `retention.bytes=50GB` cho topic `analytics.page-views` và nghĩ đó là giới hạn **cả topic**; thực ra đó là giới hạn **mỗi partition**, mà topic có 24 partition, nhân 3 replica. Tuần sau, SearchService mới cần nạp toàn bộ catalog 400.000 đầu sách; team định viết API "export tất cả" thì được gợi ý: topic `catalog.books` là **compacted topic**, chỉ cần đọc từ đầu là có trạng thái mới nhất của mọi cuốn. Rồi pháp chế hỏi: "khách yêu cầu xóa dữ liệu cá nhân, Kafka xóa được không?". Bài này giải thích Kafka lưu dữ liệu trên đĩa ra sao, dữ liệu **bị xóa khi nào**, và cách dùng compaction để biến topic thành "bảng trạng thái".

## 🎯 Mục tiêu

- Hiểu cấu trúc lưu trữ: **partition → segment → file `.log`, `.index`, `.timeindex`**; vì sao đọc theo offset nhanh.
- Cấu hình **retention** theo thời gian và dung lượng; hiểu vì sao dữ liệu thường sống **lâu hơn** retention; ước lượng dung lượng đĩa.
- Biết điều gì xảy ra với consumer bị trễ quá retention (**offset out of range**).
- Dùng **log compaction** và **tombstone** để giữ bản ghi mới nhất theo key; nạp trạng thái từ compacted topic.
- Xử lý yêu cầu **xóa dữ liệu** (GDPR, Nghị định 13/2023 về dữ liệu cá nhân): tombstone, crypto-shredding.
- Biết **tiered storage** giải quyết vấn đề gì.

## 🧰 Chuẩn bị

- Môi trường [bài 2](02-setup-tools.md); khái niệm partition, key, replication ở [bài 3](03-topics-partitions-replication.md).

---

## 📚 Lý thuyết

### 1. Partition trên đĩa

Mỗi replica của một partition là một **thư mục** trong `log.dirs`, chứa nhiều **segment**:

```
/var/lib/kafka/data/sales.order-events-3/
├── 00000000000000000000.log         ← segment cũ (đã đóng): các record batch
├── 00000000000000000000.index       ← offset → vị trí byte trong .log (index thưa)
├── 00000000000000000000.timeindex   ← timestamp → offset
├── 00000000000004817233.log         ← tên file = base offset của segment
├── 00000000000004817233.index
├── 00000000000004817233.timeindex
├── 00000000000009620118.log         ← ACTIVE segment: đang được ghi
├── 00000000000009620118.index
├── 00000000000009620118.timeindex
├── 00000000000009620118.snapshot    ← trạng thái producer (idempotence)
├── leader-epoch-checkpoint
└── partition.metadata
```

- **Chỉ ghi vào active segment.** Segment được **đóng** (roll) khi đạt `segment.bytes` (mặc định 1 GB) hoặc sau `segment.ms` (mặc định 7 ngày), tùy điều kiện nào tới trước.
- **Retention và compaction chỉ tác động lên segment đã đóng.** Điều này giải thích nhiều hành vi "lạ" ở mục 3.

### 2. Đường ghi và đường đọc

**Ghi:** producer gửi **record batch** (đã nén) → leader nối batch vào cuối active segment (vào page cache của hệ điều hành) → follower fetch về. Kafka **không** gọi `fsync` sau mỗi lần ghi theo mặc định; độ bền đến từ **replication** (`acks=all` + `min.insync.replicas`), không phải từ đĩa của một máy.

**Đọc theo offset:**

```
consumer: "đọc partition 3 từ offset 5.000.120"
  1. chọn segment: base offset lớn nhất ≤ 5.000.120 → 00000000000004817233  (tìm nhị phân trên danh sách segment)
  2. .index (thưa, mỗi ~4 KB một mục): tìm nhị phân → vị trí byte gần nhất trước offset đó
  3. quét tuần tự .log từ vị trí đó tới đúng offset
  4. gửi dữ liệu ra socket (zero-copy khi không dùng TLS)
```

**Đọc theo thời gian:** `.timeindex` ánh xạ timestamp → offset; đây là cách `--reset-offsets --to-datetime` và `offsetsForTimes` hoạt động.

**Record batch** là đơn vị lưu trữ: header của batch chứa base offset, timestamp, producer id/epoch/sequence (cho idempotence, [bài 5](05-reliable-producer.md)), thuộc tính nén và transaction; bên trong là các record (key, value, headers, độ lệch offset và timestamp so với batch). Broker lưu **nguyên** batch đã nén nên không tốn CPU giải nén/nén lại.

```bash
# Soi nội dung một segment (chạy trong container broker)
/opt/kafka/bin/kafka-dump-log.sh --print-data-log \
  --files /tmp/kraft-combined-logs/sales.order-events-3/00000000000000000000.log | head -30

# Dung lượng từng partition trên từng broker
/opt/kafka/bin/kafka-log-dirs.sh --bootstrap-server localhost:9092 --describe --topic-list sales.order-events
```

### 3. Retention kiểu `delete`

`cleanup.policy=delete` (mặc định): xóa **cả segment đã đóng** khi segment đó vượt giới hạn:

| Cấu hình | Phạm vi | Điều kiện xóa một segment |
|---|---|---|
| `retention.ms` (mặc định 7 ngày; `-1` = vĩnh viễn) | Theo **timestamp lớn nhất** trong segment | `now - maxTimestamp(segment) > retention.ms` |
| `retention.bytes` (mặc định `-1`) | **Mỗi partition** | Tổng dung lượng partition vượt ngưỡng → xóa segment cũ nhất |

Broker kiểm tra định kỳ (`log.retention.check.interval.ms`, mặc định 5 phút).

**Vì sao dữ liệu sống lâu hơn retention?**

```
retention.ms = 1 ngày, segment.ms = 7 ngày (mặc định), lưu lượng thấp

ngày 0 ──────────────────────── ngày 7: segment mới đóng
 ▲ bản ghi đầu tiên                     ngày 8: maxTimestamp (ngày 7) + 1 ngày → mới xóa được
→ bản ghi ngày 0 sống ~8 ngày thay vì 1 ngày
```

Muốn retention ngắn chính xác hơn thì giảm `segment.ms` (ví dụ bằng retention). Đừng giảm quá nhỏ: quá nhiều segment thì tốn file handle.

**Timestamp sai cũng ảnh hưởng:** retention dựa vào timestamp **trong bản ghi** (`CreateTime` do producer đặt). Producer có đồng hồ lệch về tương lai làm segment "trẻ mãi" và không bị xóa. Kafka có cấu hình chặn timestamp quá xa hiện tại (`log.message.timestamp.before.max.ms`, `log.message.timestamp.after.max.ms` ở các bản mới), hoặc đặt `message.timestamp.type=LogAppendTime` cho topic không cần thời gian nghiệp vụ.

### 4. Consumer trễ quá retention: offset out of range

Nếu consumer group dừng lâu hơn retention, offset đã commit của nó trỏ vào dữ liệu **đã bị xóa**:

```
partition: [đã xóa ......][ 7.200.000 ... 9.800.000 ]
                 ▲ offset đã commit của group: 5.100.000  → OFFSET_OUT_OF_RANGE
```

Consumer khi đó áp dụng `auto.offset.reset`:
- `latest` (mặc định): nhảy tới cuối → **bỏ qua** 2,6 triệu bản ghi còn lại mà không báo gì.
- `earliest`: đọc từ bản ghi cũ nhất còn lại → vẫn **mất** phần đã bị xóa, nhưng xử lý phần còn lại.
- `none`: ném lỗi → ứng dụng biết và người vận hành quyết định.

Với consumer nghiệp vụ quan trọng, cân nhắc `auto.offset.reset=none` (hoặc ít nhất cảnh báo khi lag tiến gần retention, [bài 16](16-operations-security.md)). Ngoài ra, offset đã commit của **group không hoạt động** cũng bị xóa sau `offsets.retention.minutes` (mặc định 7 ngày).

### 5. Ước lượng dung lượng đĩa

```
dung lượng ≈ tốc độ ghi (sau nén) × thời gian retention × replication factor × (1 + dự phòng)

Ví dụ sales.order-events: 2 MB/s trung bình (sau nén) × 90 ngày × 3 replica
  = 2 × 7.776.000 s × 3 ≈ 46,7 TB → chia 3 broker ≈ 15,6 TB mỗi broker, + 30% dự phòng
```

Con số lớn như vậy là lý do cần cân nhắc: retention dài có thật sự cần không, có nén chưa (`zstd`/`lz4` ở producer), hay dùng **tiered storage** (mục 9) để đẩy dữ liệu cũ sang object storage.

### 6. Log compaction

`cleanup.policy=compact`: thay vì xóa theo thời gian, Kafka **giữ lại bản ghi mới nhất cho mỗi key** và dọn các bản cũ hơn:

```
Trước compaction (đoạn đã đóng):
offset:  0       1       2       3       4       5        6
key:    b-1     b-2     b-1     b-3     b-2     b-1      b-3
value:  v1      v1      v2      v1      v2      v3       null (tombstone)

Sau compaction:
offset:          (1 bị dọn)     ...                      
key:                            b-2     b-1      b-3
value:                          v2      v3       null   ← tombstone còn giữ thêm delete.retention.ms
offset:                         4       5        6      ← offset giữ nguyên, chỉ có "lỗ"
```

Các tính chất:
- **Offset không đổi** và thứ tự giữa các bản ghi còn lại được giữ; consumer phải chịu được "lỗ" offset.
- **Tombstone** = bản ghi có key và **value null**: đánh dấu "xóa key này". Tombstone được giữ thêm `delete.retention.ms` (mặc định 1 ngày) để consumer đang đọc kịp thấy, rồi bị dọn luôn.
- Active segment không bao giờ bị compact; phần chưa compact (head) có thể còn nhiều phiên bản của một key.
- Compaction chạy nền bởi các log cleaner thread, khi tỉ lệ "bẩn" vượt `min.cleanable.dirty.ratio` (mặc định 0,5).

| Cấu hình | Ý nghĩa |
|---|---|
| `min.cleanable.dirty.ratio` | Tỉ lệ phần chưa compact để kích hoạt; nhỏ hơn = compact thường xuyên hơn, tốn I/O hơn |
| `min.compaction.lag.ms` | Bản ghi phải "già" ít nhất bấy nhiêu mới bị compact (để consumer kịp thấy mọi phiên bản trong một khoảng) |
| `max.compaction.lag.ms` | Bản ghi không được để chưa compact quá lâu (quan trọng cho yêu cầu xóa dữ liệu) |
| `delete.retention.ms` | Thời gian giữ tombstone |
| `cleanup.policy=compact,delete` | Vừa compact vừa xóa theo retention (giữ bản mới nhất, nhưng không quá N ngày) |

**Đảm bảo của compaction:** consumer đọc từ đầu topic và theo kịp sẽ thấy **ít nhất** giá trị mới nhất của mọi key (và thấy tombstone nếu đọc trong `delete.retention.ms`).

> ☕ **So với RabbitMQ:** RabbitMQ không có khái niệm tương đương. Gần nhất là "last value cache" exchange (plugin) giữ message cuối theo routing key; nhưng compacted topic là một cơ chế lưu trữ đầy đủ, dùng được như nguồn trạng thái.

### 7. Compacted topic dùng để làm gì?

| Dùng cho | Ví dụ |
|---|---|
| **Bảng trạng thái / dữ liệu tham chiếu** | `catalog.books`: mỗi cuốn một bản ghi mới nhất; service mới đọc từ đầu là có toàn bộ catalog |
| Changelog của state store | Kafka Streams tự tạo topic compacted để khôi phục state ([bài 14](14-kafka-streams.md)) |
| Offset của consumer group | Chính `__consumer_offsets` là compacted topic (key = group + topic + partition) |
| CDC "trạng thái hiện tại" của bảng | Debezium với key = khóa chính ([bài 12](12-outbox-cdc-connect.md)) |
| Cấu hình, feature flag phân tán | Mỗi khóa cấu hình một key |

**Không** dùng compacted topic cho **sự kiện** (`order.placed`, `order.paid`): mỗi sự kiện là một sự thật riêng, compaction theo `orderId` sẽ xóa mất lịch sử. Sự kiện → `delete`; trạng thái → `compact`.

### 8. Xóa dữ liệu (dữ liệu cá nhân)

Log bất biến khiến "xóa bản ghi của khách X" không đơn giản. Các lựa chọn:

| Cách | Cơ chế | Hạn chế |
|---|---|---|
| **Không đưa dữ liệu cá nhân vào sự kiện** | Sự kiện chỉ mang `customerId`; tên, email, địa chỉ nằm ở service sở hữu | Consumer phải tra cứu khi cần |
| **Retention ngắn** | Dữ liệu tự biến mất sau N ngày | Không phù hợp topic cần lưu lâu |
| **Compacted topic + tombstone** | Gửi tombstone cho key của khách → bản ghi cũ bị dọn trong `max.compaction.lag.ms` | Chỉ áp dụng khi key = định danh khách; bản sao ở consumer phải xóa riêng |
| **Crypto-shredding** | Mã hóa trường nhạy cảm bằng khóa riêng của từng khách (lưu ngoài Kafka); xóa khóa = dữ liệu không đọc được nữa | Phải quản lý khóa; mọi consumer đọc trường đó cần giải mã |
| `kafka-delete-records.sh` | Xóa mọi bản ghi **trước** một offset của partition | Thô, chỉ dùng khẩn cấp |

Thiết kế từ đầu theo hàng đầu tiên là cách rẻ nhất; [bài 9](09-schema-event-design.md) bàn thêm khi thiết kế event.

### 9. Tiered storage

Từ Kafka 3.9, **tiered storage** (KIP-405) sẵn sàng cho production: segment cũ được đẩy sang **object storage** (S3, GCS, Azure Blob), broker chỉ giữ phần gần đây trên đĩa cục bộ.

```properties
# broker
remote.log.storage.system.enable=true
remote.log.storage.manager.class.name=<plugin RemoteStorageManager>   # ví dụ plugin mã nguồn mở của Aiven cho S3
# topic
remote.storage.enable=true
local.retention.ms=86400000        # giữ 1 ngày trên đĩa broker
retention.ms=7776000000            # tổng 90 ngày (phần còn lại trên object storage)
```

Lợi ích: retention dài với chi phí lưu trữ rẻ; broker nhỏ hơn nên thêm/thay broker nhanh hơn (ít dữ liệu cần sao chép). Đánh đổi: đọc dữ liệu cũ chậm hơn; cần plugin (Apache Kafka chỉ cung cấp giao diện); một số tính năng (ví dụ compacted topic) chưa được hỗ trợ. Kiểm tra giới hạn ở phiên bản bạn dùng.

---

## 💻 Code: compacted topic `catalog.books`

Tạo topic:

```bash
kafka-topics.sh --bootstrap-server localhost:9092 --create --topic catalog.books \
  --partitions 6 --replication-factor 3 \
  --config cleanup.policy=compact \
  --config min.cleanable.dirty.ratio=0.1 \
  --config max.compaction.lag.ms=604800000 \
  --config delete.retention.ms=86400000
```

### C#: CatalogService ghi trạng thái mới nhất và tombstone

```csharp
public sealed record BookSnapshot(string BookId, string Title, string Author, long PriceVnd, bool Active);

public sealed class CatalogBookPublisher(IProducer<string, string?> producer)
{
    private const string Topic = "catalog.books";

    // Upsert: luôn gửi TRẠNG THÁI ĐẦY ĐỦ của cuốn sách, không gửi "phần thay đổi"
    public Task UpsertAsync(BookSnapshot book, CancellationToken ct) =>
        producer.ProduceAsync(Topic, new Message<string, string?>
        {
            Key = book.BookId,
            Value = JsonSerializer.Serialize(book, JsonSerializerOptions.Web),
        }, ct);

    // Xóa hẳn khỏi catalog: tombstone (value = null)
    public Task DeleteAsync(string bookId, CancellationToken ct) =>
        producer.ProduceAsync(Topic, new Message<string, string?> { Key = bookId, Value = null }, ct);
}
```

> Với compacted topic, **mỗi bản ghi phải là trạng thái đầy đủ** của key. Nếu bạn gửi "chỉ đổi giá", sau compaction chỉ còn bản ghi đổi giá và mất tiêu đề, tác giả.

### C#: SearchService nạp toàn bộ catalog lúc khởi động

```csharp
public sealed class CatalogBootstrapper(ILogger<CatalogBootstrapper> log)
{
    public Dictionary<string, BookSnapshot> LoadAll(string bootstrapServers, CancellationToken ct)
    {
        using var consumer = new ConsumerBuilder<string, string?>(new ConsumerConfig
        {
            BootstrapServers = bootstrapServers,
            GroupId = "search-service-bootstrap",   // không commit; chỉ cần để thỏa cấu hình client
            EnableAutoCommit = false,
        }).Build();

        const string topic = "catalog.books";
        using var admin = new AdminClientBuilder(new AdminClientConfig { BootstrapServers = bootstrapServers }).Build();
        var partitions = admin.GetMetadata(topic, TimeSpan.FromSeconds(10)).Topics[0].Partitions
            .Select(p => new TopicPartition(topic, p.PartitionId)).ToList();

        // Đọc tới offset cuối tại thời điểm bắt đầu (high watermark) của từng partition
        var end = partitions.ToDictionary(tp => tp, tp => consumer.QueryWatermarkOffsets(tp, TimeSpan.FromSeconds(10)).High);
        var low = partitions.ToDictionary(tp => tp, tp => consumer.QueryWatermarkOffsets(tp, TimeSpan.FromSeconds(10)).Low);
        var remaining = partitions.Where(tp => end[tp] > low[tp]).ToHashSet();   // bỏ partition rỗng

        consumer.Assign(partitions.Select(tp => new TopicPartitionOffset(tp, Offset.Beginning)));

        var books = new Dictionary<string, BookSnapshot>();
        while (remaining.Count > 0)
        {
            var cr = consumer.Consume(ct);
            if (cr.Message.Value is null) books.Remove(cr.Message.Key);           // tombstone
            else books[cr.Message.Key] = JsonSerializer.Deserialize<BookSnapshot>(cr.Message.Value, JsonSerializerOptions.Web)!;

            // So bằng Position (offset tiếp theo sẽ đọc), không bằng offset bản ghi: đúng cả khi có "lỗ" do compaction
            if (consumer.Position(cr.TopicPartition).Value >= end[cr.TopicPartition]) remaining.Remove(cr.TopicPartition);
        }

        log.LogInformation("Loaded {Count} books from {Topic}", books.Count, topic);
        return books;
    }
}
```

Sau khi nạp xong, SearchService chuyển sang consumer group bình thường (`search-service`) để nhận thay đổi mới. Kafka Streams gọi cách dùng này là **KTable / GlobalKTable** ([bài 14](14-kafka-streams.md)).

> Một cách khác để biết đã đọc hết partition: bật `EnablePartitionEof = true`, khi đó `Consume` trả về kết quả có `IsPartitionEOF = true` mỗi lần tới cuối partition.

### Java / Spring Kafka

```java
// Ghi: tombstone = value null
kafkaTemplate.send("catalog.books", book.id(), toJson(book));   // upsert
kafkaTemplate.send("catalog.books", bookId, null);              // delete

// Nhận: value có thể null → khai báo @Payload(required = false)
@KafkaListener(topics = "catalog.books", groupId = "search-service")
public void on(@Header(KafkaHeaders.RECEIVED_KEY) String bookId,
               @Payload(required = false) BookSnapshot book) {
    if (book == null) searchIndex.delete(bookId);
    else searchIndex.upsert(book);
}
```

Nạp toàn bộ từ đầu bằng Java client thuần:

```java
try (var consumer = new KafkaConsumer<String, String>(props)) {           // props: không group.id, enable.auto.commit=false
    var partitions = consumer.partitionsFor("catalog.books").stream()
            .map(p -> new TopicPartition(p.topic(), p.partition())).toList();
    consumer.assign(partitions);
    consumer.seekToBeginning(partitions);
    Map<TopicPartition, Long> end = consumer.endOffsets(partitions);

    var books = new HashMap<String, String>();
    while (partitions.stream().anyMatch(tp -> consumer.position(tp) < end.get(tp))) {
        for (var r : consumer.poll(Duration.ofMillis(500))) {
            if (r.value() == null) books.remove(r.key()); else books.put(r.key(), r.value());
        }
    }
}
```

`consumer.position(tp) < end.get(tp)` xử lý đúng cả trường hợp offset có "lỗ" do compaction.

---

## 🛒 Áp dụng vào bookstore

**Chính sách lưu trữ** (cập nhật `topics.md`):

| Topic | Cleanup | Retention | Ghi chú |
|---|---|---|---|
| `sales.order-events.v2`, `payment.payment-events` | delete | 90 ngày, tiered storage (7 ngày cục bộ) | Analytics/Recommendation đọc lại 90 ngày |
| `inventory.stock-events` | delete | 7 ngày | Chỉ dùng để đồng bộ gần thời gian thực |
| `catalog.books` | compact | vĩnh viễn | Nguồn trạng thái catalog cho Search, Recommendation |
| `customer.profiles` | compact | vĩnh viễn | Chứa dữ liệu cá nhân; tombstone khi khách yêu cầu xóa; `max.compaction.lag.ms` = 7 ngày |
| `analytics.page-views` | delete | 3 ngày, `retention.bytes` = 20 GB **mỗi partition** | Đã tính: 24 partition × 20 GB × 3 replica = 1,44 TB tối đa |
| Retry / DLT ([bài 7](07-error-handling-retry-dlt.md)) | delete | retry: 7 ngày; DLT: 30 ngày | Đủ thời gian điều tra và xử lý lại |

**Sửa sự cố đĩa đầy:** tính lại `retention.bytes` theo partition × replica; thêm cảnh báo dung lượng đĩa > 70% và theo dõi dung lượng theo topic (`kafka-log-dirs`), [bài 16](16-operations-security.md).

**Dữ liệu cá nhân:** sự kiện đơn hàng chỉ mang `customerId` và địa chỉ giao hàng (cần cho ShippingService). Địa chỉ được **mã hóa theo khóa riêng của khách** (crypto-shredding); khi khách yêu cầu xóa, CustomerService xóa khóa và gửi tombstone vào `customer.profiles`. Quy trình được ghi trong tài liệu tuân thủ.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Nghĩ `retention.bytes` là giới hạn cả topic | Đĩa đầy | Nhân với số partition và RF khi tính |
| Kỳ vọng dữ liệu bị xóa đúng lúc hết `retention.ms` | Dữ liệu sống lâu hơn (đợi segment đóng) | Hiểu segment; giảm `segment.ms` nếu cần retention chặt |
| Consumer dừng lâu hơn retention với `auto.offset.reset=latest` | Bỏ qua dữ liệu mà không báo | Cảnh báo lag; cân nhắc `none` cho consumer quan trọng |
| Dùng compaction cho topic sự kiện | Mất lịch sử sự kiện | Sự kiện → delete; trạng thái → compact |
| Gửi bản ghi "một phần" vào compacted topic | Sau compaction mất các trường khác | Luôn gửi trạng thái đầy đủ |
| Consumer compacted topic không xử lý value null | NullReferenceException / NPE, poison message | Xử lý tombstone tường minh |
| Đưa thẳng dữ liệu cá nhân vào sự kiện lưu 90 ngày | Không xóa được khi khách yêu cầu | Chỉ mang ID; crypto-shredding cho trường bắt buộc |
| Producer có đồng hồ sai | Segment không bao giờ hết hạn, hoặc bị xóa sớm | Đồng bộ NTP; chặn timestamp lệch; `LogAppendTime` khi phù hợp |

---

## 💼 Câu hỏi phỏng vấn

**1. Kafka lưu một partition trên đĩa như thế nào? Làm sao tìm nhanh một offset?**
<details><summary>Đáp án</summary>

Mỗi partition là một thư mục gồm nhiều segment; mỗi segment có file `.log` chứa record batch, `.index` (offset → vị trí byte, dạng thưa) và `.timeindex` (timestamp → offset). Tên file là base offset. Tìm offset: tìm nhị phân để chọn segment, tìm nhị phân trong `.index` để có vị trí gần nhất, rồi quét tuần tự một đoạn ngắn trong `.log`. Chỉ active segment được ghi.
</details>

**2. Vì sao bản ghi có thể tồn tại lâu hơn `retention.ms`?**
<details><summary>Đáp án</summary>

Retention xóa theo cả segment và chỉ áp dụng cho segment đã đóng. Segment chỉ đóng khi đạt `segment.bytes` hoặc `segment.ms` (mặc định 7 ngày), và chỉ bị xóa khi timestamp lớn nhất trong segment đã quá retention. Ngoài ra broker kiểm tra định kỳ. Topic ít dữ liệu với retention ngắn vì vậy giữ dữ liệu lâu hơn đáng kể so với cấu hình.
</details>

**3. Log compaction là gì? Khác retention kiểu delete thế nào?**
<details><summary>Đáp án</summary>

Compaction giữ bản ghi mới nhất cho mỗi key và dọn các phiên bản cũ; offset và thứ tự còn lại được giữ nguyên. Tombstone (value null) xóa key sau `delete.retention.ms`. Retention delete xóa cả segment theo thời gian hoặc dung lượng, bất kể key. Compaction dùng cho dữ liệu dạng trạng thái (bảng); delete dùng cho luồng sự kiện.
</details>

**4. Consumer group dừng 10 ngày, topic có retention 7 ngày. Khi bật lại thì sao?**
<details><summary>Đáp án</summary>

Offset đã commit có thể trỏ vào dữ liệu đã bị xóa (offset out of range), và nếu group không hoạt động quá `offsets.retention.minutes` thì offset đã commit cũng bị xóa. Consumer áp dụng `auto.offset.reset`: `latest` nhảy tới cuối và bỏ qua mọi thứ, `earliest` đọc từ bản ghi cũ nhất còn lại, `none` báo lỗi. Phần dữ liệu đã bị xóa thì mất với group đó. Phòng ngừa bằng cảnh báo lag và thời gian trễ của consumer.
</details>

**5. Làm sao đáp ứng yêu cầu xóa dữ liệu cá nhân khi dùng Kafka?**
<details><summary>Đáp án</summary>

Ưu tiên không đưa dữ liệu cá nhân vào sự kiện (chỉ mang ID). Với dữ liệu dạng trạng thái có key là định danh người dùng: compacted topic + tombstone, giới hạn `max.compaction.lag.ms`. Với trường nhạy cảm bắt buộc phải có: crypto-shredding (mã hóa theo khóa riêng từng người, xóa khóa khi có yêu cầu). Retention ngắn cho dữ liệu tạm. Đồng thời phải xóa ở các bản sao phía consumer (DB, cache, data warehouse).
</details>

**6. Tiered storage giải quyết vấn đề gì?**
<details><summary>Đáp án</summary>

Tách dung lượng lưu trữ khỏi broker: dữ liệu cũ nằm trên object storage giá rẻ, broker chỉ giữ phần gần đây. Nhờ vậy retention dài rẻ hơn, broker nhỏ hơn, thêm/thay broker và cân bằng lại nhanh hơn vì ít dữ liệu cần sao chép. Đánh đổi là đọc dữ liệu cũ chậm hơn, cần plugin, và có giới hạn tính năng (ví dụ compacted topic).
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Tạo topic với `segment.ms=60000`, `retention.ms=120000`; gửi dữ liệu liên tục 5 phút; liệt kê file segment trong container theo thời gian và giải thích khi nào segment bị xóa.
2. Dùng `kafka-dump-log.sh` soi một segment; chỉ ra base offset, kiểu nén, producer id của batch.

**Trung bình**
3. Tạo `catalog.books` compacted với `min.cleanable.dirty.ratio=0.01`, `segment.ms=10000`; gửi 10 phiên bản cho 3 key và một tombstone; đợi compaction rồi đọc từ đầu và giải thích kết quả (offset có "lỗ").
4. Viết bootstrapper (C# hoặc Java) nạp toàn bộ `catalog.books` vào bộ nhớ, xử lý tombstone và lỗ offset, rồi chuyển sang nhận cập nhật mới.

**Nâng cao**
5. Tái hiện offset out of range: group dừng, topic retention ngắn, rồi bật lại với `latest`, `earliest`, `none`; ghi lại hành vi và đề xuất cấu hình cho consumer thanh toán.
6. Thiết kế crypto-shredding cho trường `shippingAddress` trong sự kiện đơn hàng: nơi lưu khóa, cách producer mã hóa, cách consumer giải mã (C# và Java), quy trình xóa khóa và kiểm chứng dữ liệu cũ không đọc được.

---

## 🔗 Tài liệu tham khảo

- [Kafka Documentation: Log Compaction](https://kafka.apache.org/documentation/#compaction) · [Topic configs](https://kafka.apache.org/documentation/#topicconfigs)
- [Kafka Design: Persistence, Efficiency](https://kafka.apache.org/documentation/#design_filesystem)
- [KIP-405: Kafka Tiered Storage](https://cwiki.apache.org/confluence/display/KAFKA/KIP-405%3A+Kafka+Tiered+Storage)
- [Confluent: Kafka log compaction](https://developer.confluent.io/courses/architecture/compaction/)
- *Kafka: The Definitive Guide*, 2nd ed., chương 6 (Physical Storage)
- Liên quan trong repo: [RabbitMQ bài 14: Streams (retention)](../09-rabbitmq/14-streams.md)
