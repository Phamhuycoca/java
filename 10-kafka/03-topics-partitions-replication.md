# Bài 3: Topic, partition & replication ⭐

> Chuyên đề: Kafka · [← Bài trước](02-setup-tools.md) · [Roadmap](ROADMAP.md) · [Bài sau →](04-storage-retention-compaction.md)

> **Bối cảnh:** Ba tháng đầu với Kafka, bookstore gặp liền ba sự cố. **Một:** topic `inventory.stock-events` được tạo với replication factor 1; một broker hỏng đĩa và hai giờ sự kiện kho biến mất vĩnh viễn. **Hai:** `sales.order-events` có 6 partition, mùa sale cần thêm consumer nên team tăng lên 12; ngay sau đó NotificationService gửi email "đã giao hàng" **trước** email "đã thanh toán" cho hàng trăm đơn. **Ba:** đợt flash sale một cuốn sách bán chạy, một partition của topic kho nhận 70% lưu lượng, consumer của partition đó trễ 20 phút trong khi các consumer khác ngồi chơi. Cả ba đều bắt nguồn từ quyết định lúc tạo topic: **chọn key, chọn số partition, chọn replication**. Bài này giải thích từng quyết định và cách sửa khi đã lỡ chọn sai.

## 🎯 Mục tiêu

- Hiểu chính xác cách producer chọn partition, và **chọn key** đúng cho từng loại sự kiện.
- **Chọn số partition** có căn cứ; hiểu hậu quả của việc tăng partition và cách chuyển đổi an toàn.
- Phát hiện và xử lý **hot partition**.
- Hiểu **replication**: leader, follower, **ISR**, high watermark; phối hợp `acks=all` với **`min.insync.replicas`**.
- Hiểu bầu leader (clean, unclean, preferred) và **rack awareness**.
- Nắm các cấu hình topic quan trọng và quy ước đặt tên.

## 🧰 Chuẩn bị

- Cluster ba node ở [bài 2](02-setup-tools.md), mục 3 (cần cho phần replication).
- Khái niệm topic/partition/offset/key ở [bài 1](01-kafka-fundamentals.md).

---

## 📚 Phần A: Partition

### 1. Producer chọn partition như thế nào?

| Trường hợp | Java client | Confluent.Kafka (librdkafka) |
|---|---|---|
| Có key | `murmur2(keyBytes)` (lấy giá trị dương) `% số_partition` | Mặc định `consistent_random`: CRC32 của key; đặt `Partitioner.Murmur2Random` để **giống Java** |
| Key = null | Sticky partitioner: dồn bản ghi vào một partition cho tới khi đầy batch, rồi chuyển partition khác; từ Kafka 3.3 ưu tiên partition của broker đang nhanh hơn | `consistent_random` / `murmur2_random`: chọn ngẫu nhiên |
| Chỉ định partition trong bản ghi | Dùng đúng partition đó | Như Java |

Ba hệ quả:
1. **Cùng key → cùng partition → đúng thứ tự**, *chừng nào số partition không đổi*.
2. Key **không** đảm bảo mỗi partition chỉ chứa một key: nhiều key chung một partition là bình thường.
3. Key cũng quyết định **compaction** ([bài 4](04-storage-retention-compaction.md)) và cách gom nhóm khi join trong Kafka Streams ([bài 14](14-kafka-streams.md)).

### 2. Chọn key

Câu hỏi để chọn key: **"Những sự kiện nào phải được xử lý theo đúng thứ tự với nhau?"** Câu trả lời thường là "các sự kiện của cùng một thực thể".

| Topic bookstore | Key | Lý do |
|---|---|---|
| `sales.order-events` | `orderId` | `placed → paid → shipped → delivered` của một đơn phải đúng thứ tự |
| `payment.payment-events` | `orderId` | OrderService ghép kết quả thanh toán với đơn; cùng key với topic đơn hàng giúp join/co-partition |
| `inventory.stock-events` | `bookId` | Thay đổi tồn kho của một cuốn phải áp dụng đúng thứ tự |
| `catalog.books` (compacted) | `bookId` | Compaction giữ bản ghi mới nhất theo key |
| `analytics.page-views` | `null` hoặc `sessionId` | Không cần thứ tự chặt → `null` để phân phối đều; cần phân tích theo phiên → `sessionId` |

Những key nên tránh:

| Key | Vấn đề |
|---|---|
| `customerId` cho sự kiện đơn hàng | Khách sỉ (B2B) đặt hàng nghìn đơn → hot partition; và thứ tự theo khách thường không cần |
| `storeId`, `country`, `eventType` | Số giá trị ít (lực lượng thấp) → vài partition gánh hết |
| Timestamp, giá trị ngẫu nhiên | Mất thứ tự theo thực thể; tương đương `null` nhưng tốn thêm byte |

> 💡 **Co-partitioning**: hai topic có **cùng key, cùng số partition, cùng partitioner** thì bản ghi cùng key nằm ở partition cùng số thứ tự. Kafka Streams cần điều này để join hai topic ([bài 14](14-kafka-streams.md)). Đó cũng là lý do bookstore dùng `orderId` cho cả topic đơn hàng và thanh toán, cùng 12 partition.

### 3. Chọn số partition

Số partition quyết định **mức song song tối đa** của một consumer group và khả năng phân tải lên broker. Cách ước lượng:

```
Cần thông lượng mục tiêu T (MB/s hoặc bản ghi/s), đo được:
  Tp = thông lượng một partition phía producer đạt được
  Tc = thông lượng MỘT consumer xử lý được (gồm cả thời gian ghi DB, gọi API...)

số partition ≥ max(T / Tp, T / Tc)   × hệ số tăng trưởng (ví dụ 2× cho 1–2 năm)
```

Trên thực tế, **Tc thường là giới hạn**: Kafka ghi một partition được hàng chục MB/s, nhưng một consumer ghi DB có thể chỉ xử lý 500 bản ghi/s.

Ví dụ bookstore, mùa cao điểm: 3.000 sự kiện đơn hàng/s, NotificationService xử lý 400 sự kiện/s mỗi consumer → cần ít nhất 8 consumer → chọn **12** (dư cho tăng trưởng, chia hết cho 1, 2, 3, 4, 6, 12 nên dễ chia đều khi scale số pod).

Nhiều partition quá cũng có giá:

| Chi phí | Ghi chú |
|---|---|
| File và bộ nhớ trên broker | Mỗi partition (và mỗi replica) có các segment, index riêng |
| Thời gian failover | Broker chết thì leader của mọi partition trên đó phải được bầu lại |
| Rebalance consumer | Nhiều partition, nhiều việc phải gán lại |
| Bộ nhớ producer | Mỗi partition một batch đang gom |
| Thông lượng mỗi partition thấp → batch nhỏ | Hiệu quả nén và mạng kém hơn |

Quy tắc kinh nghiệm: topic thông thường **6–12** partition; topic lưu lượng lớn tính theo công thức; tránh hàng trăm partition "cho chắc". KRaft giúp cluster chịu được **tổng** số partition lớn hơn nhiều so với thời ZooKeeper, nhưng chi phí trên mỗi topic vẫn còn.

### 4. Tăng số partition: chuyện gì xảy ra?

Kafka cho phép **tăng** (không cho giảm) số partition của topic đang chạy:

```bash
kafka-topics.sh --bootstrap-server localhost:9092 --alter --topic sales.order-events --partitions 12
```

Vấn đề: `hash(key) % 6` khác `hash(key) % 12`. Sau khi tăng, sự kiện **mới** của đơn #1001 có thể sang partition khác so với sự kiện **cũ** của chính đơn đó:

```
Trước (6 partition):  order #1001: placed → P3,  paid → P3
Sau   (12 partition): order #1001: shipped → P9      ← P9 có thể được xử lý TRƯỚC khi P3 xử lý xong "paid"
```

Đó chính là sự cố hai trong phần Bối cảnh. Dữ liệu cũ **không** được chia lại; chỉ bản ghi mới đi theo cách băm mới.

| Cách xử lý | Khi nào |
|---|---|
| **Chọn dư ngay từ đầu** | Tốt nhất; partition dư tốn ít |
| Tăng khi **không còn thực thể đang dở dang**: chặn producer, đợi mọi consumer xử lý hết lag, tăng partition, mở lại | Topic có vòng đời ngắn theo thực thể, chấp nhận dừng ghi vài phút |
| Tạo **topic mới** (`sales.order-events.v2`, 24 partition), producer ghi sang topic mới, consumer đọc hết topic cũ rồi chuyển | Khi không thể dừng; cần quy trình di chuyển |
| Chấp nhận đảo thứ tự tạm thời | Chỉ khi consumer đã **chịu được sai thứ tự** (state machine, kiểm tra version: [bài 6](06-consumer-groups.md)) |
| Topic không có key | Tăng thoải mái |

> ☕ **So với RabbitMQ:** RabbitMQ không có khái niệm partition cho queue thường: thêm consumer là tăng song song ngay, nhưng mất thứ tự. Kafka đổi lại: thứ tự theo key và song song theo partition, đổi số partition thì phải trả giá.

### 5. Hot partition

**Dấu hiệu:** lag tập trung ở một vài partition; `BytesInPerSec` theo partition lệch hẳn; một consumer luôn bận trong khi các consumer khác rảnh.

```bash
kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group inventory-sync
# PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG
# 0          120430          120455          25
# 3          98012           412880          314868   ← hot partition
# 5          110220          110240          20
```

| Cách xử lý | Đánh đổi |
|---|---|
| Chọn key có **lực lượng cao** hơn (orderId thay vì customerId) | Cần xem lại yêu cầu thứ tự |
| **Salting**: key = `bookId + "-" + (n % 4)` để rải một key nóng ra 4 partition | Mất thứ tự giữa các "mảnh" của cùng thực thể; consumer phải gộp lại |
| Xử lý **song song bên trong** consumer theo key (nhiều worker, mỗi key một hàng) | Phức tạp hơn; thư viện như Confluent Parallel Consumer hỗ trợ cho Java |
| Tách thực thể đặc biệt ra topic riêng | Thêm topic, thêm consumer |
| Tăng tốc consumer (batch ghi DB, bỏ việc thừa) | Thường là cách rẻ nhất |

Sự cố ba trong Bối cảnh: một partition nhận 70% sự kiện của **một** cuốn sách. Thứ tự theo `bookId` là bắt buộc (tồn kho), nên salting không phù hợp. Cách sửa của nhóm: consumer gộp nhiều thay đổi của cùng một cuốn trong một batch thành **một** câu `UPDATE` (xem mục "Áp dụng").

---

## 📚 Phần B: Replication

### 6. Leader, follower, ISR

Mỗi partition có `replication.factor` bản sao trên các broker khác nhau:

```
partition 0 của sales.order-events, RF = 3

broker 1 (LEADER)   [0][1][2][3][4][5][6][7]        ← producer ghi, consumer đọc (mặc định)
broker 2 (follower) [0][1][2][3][4][5][6][7]        ← kéo dữ liệu từ leader, bắt kịp → trong ISR
broker 3 (follower) [0][1][2][3][4]                 ← chậm quá replica.lag.time.max.ms → bị loại khỏi ISR

ISR = {1, 2}  →  high watermark = 8 (offset mà MỌI replica trong ISR đã có)
```

| Khái niệm | Ý nghĩa |
|---|---|
| **Leader** | Replica nhận mọi ghi; mặc định cũng phục vụ mọi đọc |
| **Follower** | Liên tục fetch từ leader, giống một consumer đặc biệt |
| **ISR** (in-sync replicas) | Tập replica (gồm leader) đã bắt kịp leader trong khoảng `replica.lag.time.max.ms` (mặc định 30 giây) |
| **Log end offset (LEO)** | Offset tiếp theo sẽ ghi trên một replica |
| **High watermark (HW)** | Offset mà mọi replica trong ISR đã sao chép. **Consumer chỉ đọc được tới HW**: bản ghi chưa đủ ISR sao chép thì chưa "committed" |

Trong hình trên, nếu ISR = {1, 2} (broker 3 đã bị loại) thì HW = 8 và consumer đọc được tới offset 7. Broker 3 bắt kịp sẽ được đưa lại vào ISR.

### 7. `acks` và `min.insync.replicas`: cặp cấu hình quan trọng nhất

- `acks` (producer): chờ bao nhiêu xác nhận trước khi coi là gửi thành công.
- `min.insync.replicas` (topic/broker): với `acks=all`, số replica tối thiểu trong ISR để broker **chấp nhận** ghi.

| `acks` | Ý nghĩa | Mất dữ liệu khi |
|---|---|---|
| `0` | Không chờ gì | Bất kỳ lỗi mạng/broker nào |
| `1` | Leader ghi vào log của nó | Leader chết trước khi follower kịp sao chép |
| `all` (`-1`) | Leader chờ **mọi replica trong ISR** | Chỉ khi mất cùng lúc mọi replica trong ISR |

Cái bẫy của `acks=all` đứng một mình: nếu ISR co lại chỉ còn **leader**, thì "mọi replica trong ISR" chỉ là một broker, và `acks=all` không còn hơn gì `acks=1`. `min.insync.replicas` chặn trường hợp này:

| RF | `min.insync.replicas` | Số broker chết vẫn **ghi** được | Ghi chú |
|---|---|---|---|
| 3 | 1 | 2 | Ghi được cả khi chỉ còn leader → rủi ro mất dữ liệu |
| **3** | **2** | **1** | **Cấu hình khuyến nghị**: mỗi bản ghi được xác nhận luôn nằm trên ≥ 2 broker |
| 3 | 3 | 0 | Một broker bảo trì là ngừng ghi |
| 1 | 1 | 0 | Chỉ dùng cho dev |

Khi ISR nhỏ hơn `min.insync.replicas`, producer `acks=all` nhận lỗi **`NotEnoughReplicas`** (lỗi có thể retry). Consumer **vẫn đọc** được dữ liệu đã committed. Đánh đổi rõ ràng: ưu tiên **không mất dữ liệu** hơn là luôn ghi được.

> ☕ **So với RabbitMQ:** quorum queue với 3 replica cần đa số (2/3) xác nhận mới confirm; tương đương RF=3, `min.insync.replicas=2`, `acks=all` ([RabbitMQ bài 15](../09-rabbitmq/15-cluster-ha.md)).

### 8. Bầu leader

| Kiểu | Mô tả |
|---|---|
| **Clean election** | Leader chết, controller chọn leader mới **từ ISR** → không mất bản ghi đã committed |
| **Unclean election** | ISR không còn ai, chọn một replica **ngoài ISR** → mất các bản ghi nó chưa có. `unclean.leader.election.enable=false` (mặc định): partition **không có leader** (không đọc/ghi được) cho tới khi một replica trong ISR quay lại. Chỉ bật khi ưu tiên sẵn sàng hơn đúng đắn, ví dụ topic log/metric |
| **Preferred leader** | Replica đầu tiên trong danh sách replicas là "leader ưu tiên". Sau khi broker hồi phục, `auto.leader.rebalance.enable=true` (mặc định) trả leader về replica ưu tiên để cân tải; làm thủ công bằng `kafka-leader-election.sh` |

> Kafka 4.x bổ sung cơ chế **Eligible Leader Replicas** (KIP-966) để giảm khả năng mất dữ liệu trong các tình huống ISR co lại rồi broker chết không sạch. Đây là tính năng mới; kiểm tra trạng thái của nó ở phiên bản bạn dùng.

### 9. Rack awareness

Đặt `broker.rack` cho mỗi broker (ví dụ theo availability zone). Khi tạo topic, Kafka rải các replica của một partition sang **các rack khác nhau**, để mất cả một zone vẫn còn replica:

```properties
# broker ở zone a
broker.rack=ap-southeast-1a
```

Thêm nữa, consumer có thể **đọc từ follower cùng zone** (KIP-392) để giảm chi phí mạng liên zone: đặt `replica.selector.class=org.apache.kafka.common.replica.RackAwareReplicaSelector` ở broker và `client.rack` ở consumer. Chi tiết vận hành ở [bài 15](15-cluster-performance.md).

---

## 📚 Phần C: Cấu hình topic và đặt tên

### 10. Cấu hình topic hay dùng

| Cấu hình | Mặc định | Ghi chú |
|---|---|---|
| `cleanup.policy` | `delete` | `compact`, hoặc `delete,compact` ([bài 4](04-storage-retention-compaction.md)) |
| `retention.ms` | 7 ngày | `-1` = giữ vĩnh viễn |
| `retention.bytes` | `-1` | Giới hạn dung lượng **mỗi partition** |
| `min.insync.replicas` | 1 | Đặt 2 cho topic RF=3 (có thể đặt mặc định ở broker) |
| `max.message.bytes` | ~1 MB | Muốn tăng phải chỉnh cả producer (`max.request.size`) và consumer; message lớn nên dùng claim check |
| `compression.type` | `producer` | Giữ nguyên kiểu nén của producer |
| `message.timestamp.type` | `CreateTime` | `LogAppendTime`: dùng thời gian broker ghi |
| `segment.bytes`, `segment.ms` | 1 GB, 7 ngày | Ảnh hưởng retention và compaction ([bài 4](04-storage-retention-compaction.md)) |

Cấu hình có hai tầng: mặc định ở **broker** (`log.retention.ms`, `default.replication.factor`, `min.insync.replicas`) và ghi đè ở **topic** (`retention.ms`...). Nên đặt mặc định an toàn ở broker và ghi đè có chủ đích ở topic.

### 11. Đặt tên topic

Kafka không có thư mục hay namespace cho topic, nên tên là công cụ tổ chức duy nhất. Quy ước của bookstore:

```
<miền>.<tên-luồng>[.<phiên-bản>]

sales.order-events            payment.payment-events       catalog.books
inventory.stock-events        analytics.revenue-per-minute
sales.order-events.notification-service.retry-1m   ← retry/DLT của từng group (bài 7)
```

| Nên | Tránh |
|---|---|
| Chữ thường, `.` phân cấp, `-` trong một từ ghép | Trộn `.` và `_` (Kafka cảnh báo vì chúng va chạm trong tên metric) |
| Tên miền sở hữu đứng đầu: dễ cấp quyền theo tiền tố (ACL prefix, [bài 16](16-operations-security.md)) | Tên theo service tiêu thụ (`email-service-topic`) |
| Thêm `.v2` khi đổi schema không tương thích ([bài 9](09-schema-event-design.md)) | Đặt tên theo môi trường trong cùng cluster (`prod-orders`) thay vì tách cluster |

---

## 💻 Code

### C#: xem partition của key và trạng thái replication

```csharp
using Confluent.Kafka;

const string topic = "sales.order-events";
var bootstrap = "localhost:9092,localhost:9094,localhost:9096";

// 1) Xem key đi vào partition nào
using var producer = new ProducerBuilder<string, string>(new ProducerConfig
{
    BootstrapServers = bootstrap,
    Acks = Acks.All,
    EnableIdempotence = true,
    Partitioner = Partitioner.Murmur2Random,
}).Build();

var counts = new Dictionary<int, int>();
for (var i = 1; i <= 1000; i++)
{
    var r = await producer.ProduceAsync(topic, new Message<string, string> { Key = $"order-{i}", Value = "{}" });
    counts[r.Partition.Value] = counts.GetValueOrDefault(r.Partition.Value) + 1;
}
foreach (var (p, n) in counts.OrderBy(x => x.Key)) Console.WriteLine($"partition {p}: {n} bản ghi");

// 2) Leader, replicas, ISR của từng partition
using var admin = new AdminClientBuilder(new AdminClientConfig { BootstrapServers = bootstrap }).Build();
var meta = admin.GetMetadata(topic, TimeSpan.FromSeconds(10));
foreach (var p in meta.Topics[0].Partitions.OrderBy(p => p.PartitionId))
{
    var underReplicated = p.InSyncReplicas.Length < p.Replicas.Length ? "  ⚠️ under-replicated" : "";
    Console.WriteLine($"P{p.PartitionId}: leader={p.Leader} replicas=[{string.Join(",", p.Replicas)}] " +
                      $"isr=[{string.Join(",", p.InSyncReplicas)}]{underReplicated}");
}
```

Chạy phần 2, dừng một broker (`docker compose stop kafka-2`), chạy lại: leader của các partition trên broker 2 chuyển sang broker khác, ISR còn hai phần tử. Dừng thêm broker thứ hai: phần 1 báo lỗi `NotEnoughReplicas` (hoặc timeout sau nhiều lần retry) vì ISR = 1 < `min.insync.replicas` = 2.

### Java: tính partition và mô tả topic bằng AdminClient

```java
import org.apache.kafka.clients.admin.*;
import org.apache.kafka.common.utils.Utils;
import java.nio.charset.StandardCharsets;
import java.util.*;

public class PartitionInspector {
    // Cùng công thức với partitioner mặc định của Java client khi có key
    static int partitionFor(String key, int numPartitions) {
        return Utils.toPositive(Utils.murmur2(key.getBytes(StandardCharsets.UTF_8))) % numPartitions;
    }

    public static void main(String[] args) throws Exception {
        System.out.println("order-1001 với 6 partition  → P" + partitionFor("order-1001", 6));
        System.out.println("order-1001 với 12 partition → P" + partitionFor("order-1001", 12));  // có thể khác!

        var props = Map.<String, Object>of(AdminClientConfig.BOOTSTRAP_SERVERS_CONFIG,
                "localhost:9092,localhost:9094,localhost:9096");
        try (var admin = Admin.create(props)) {
            TopicDescription td = admin.describeTopics(List.of("sales.order-events"))
                    .allTopicNames().get().get("sales.order-events");
            for (var p : td.partitions()) {
                System.out.printf("P%d leader=%s replicas=%s isr=%s%n", p.partition(),
                        p.leader() == null ? "NONE" : p.leader().id(),
                        p.replicas().stream().map(n -> n.id()).toList(),
                        p.isr().stream().map(n -> n.id()).toList());
            }
        }
    }
}
```

> `Utils` là lớp nội bộ của kafka-clients, chỉ dùng để minh họa; không phụ thuộc vào nó trong code sản phẩm.

### Producer gặp `NotEnoughReplicas`

Không cần xử lý riêng: lỗi này **có thể retry**, producer tự thử lại cho tới `delivery.timeout.ms` (mặc định 2 phút). Hết thời gian mà ISR chưa hồi phục thì callback/`ProduceAsync` báo lỗi; ứng dụng quyết định tiếp (ví dụ outbox giữ lại để gửi sau, [bài 12](12-outbox-cdc-connect.md)). Chi tiết ở [bài 5](05-reliable-producer.md).

---

## 🛒 Áp dụng vào bookstore

**Sửa sự cố một (mất dữ liệu):** mặc định an toàn ở broker và rà lại mọi topic:

```properties
default.replication.factor=3
min.insync.replicas=2
unclean.leader.election.enable=false
broker.rack=<zone>          # 3 broker ở 3 zone
```

```bash
# Tìm topic có RF < 3 hoặc partition under-replicated
kafka-topics.sh --bootstrap-server $BS --describe --under-replicated-partitions
kafka-topics.sh --bootstrap-server $BS --describe --under-min-isr-partitions
```

Tăng RF của topic đã có bằng `kafka-reassign-partitions.sh` ([bài 15](15-cluster-performance.md)).

**Sửa sự cố hai (đảo thứ tự sau khi tăng partition):**
- Ngắn hạn: NotificationService bỏ qua email "đã giao" nếu đơn chưa ở trạng thái `PAID` trong DB của nó, và xử lý lại khi sự kiện thanh toán tới (consumer chịu được sai thứ tự, [bài 6](06-consumer-groups.md)).
- Dài hạn: quy tắc mới trong `topics.md`: số partition chọn theo công thức ở mục 3 với hệ số tăng trưởng 2–3 năm; muốn tăng partition của topic có key phải qua review, dùng quy trình topic mới (`.v2`).

**Sửa sự cố ba (hot partition do một cuốn sách):** consumer `inventory-sync` gộp theo `bookId` trong mỗi lần poll:

```java
// Trong một batch: nhiều thay đổi của cùng một cuốn → một lần UPDATE
Map<String, Integer> deltaByBook = new LinkedHashMap<>();
for (var r : records) deltaByBook.merge(r.key(), r.value().quantityDelta(), Integer::sum);
deltaByBook.forEach(stockRepository::applyDelta);   // 5.000 bản ghi của cuốn hot → 1 câu lệnh
```

Thứ tự vẫn đúng vì cộng dồn delta không phụ thuộc thứ tự trong batch; lag của partition nóng giảm từ 20 phút xuống dưới 10 giây.

**Kế hoạch partition** (cập nhật `topics.md`):

| Topic | Key | Partition | RF / min ISR | Cơ sở |
|---|---|---|---|---|
| `sales.order-events` | `orderId` | 24 | 3 / 2 | 3.000 sự kiện/s cao điểm, consumer chậm nhất 400/s → 8, ×3 tăng trưởng |
| `payment.payment-events` | `orderId` | 24 | 3 / 2 | Co-partition với `sales.order-events` để join |
| `inventory.stock-events` | `bookId` | 12 | 3 / 2 | Có gộp theo key phía consumer |
| `catalog.books` | `bookId` | 6 | 3 / 2 | Lưu lượng thấp, compacted |

(Topic đơn hàng chuyển từ 12 lên 24 bằng quy trình `.v2` một lần, kết hợp đợt nâng schema ở [bài 9](09-schema-event-design.md).)

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| RF = 1 ngoài môi trường dev | Mất broker là mất dữ liệu | RF = 3 |
| `acks=all` nhưng `min.insync.replicas=1` | ISR co còn leader thì `acks=all` = `acks=1` | `min.insync.replicas=2` với RF=3 |
| Tăng partition topic có key mà không có kế hoạch | Đảo thứ tự sự kiện cùng thực thể | Chọn dư từ đầu; topic mới; hoặc dừng ghi và xả lag |
| Key lực lượng thấp (`country`, `storeId`) | Hot partition | Key theo thực thể chi tiết |
| Hàng trăm partition "cho chắc" | Failover, rebalance chậm, batch nhỏ | Tính theo thông lượng và consumer |
| Bật `unclean.leader.election.enable` cho topic nghiệp vụ | Mất bản ghi đã xác nhận | Để `false`; chỉ bật cho dữ liệu chấp nhận mất |
| Không theo dõi under-replicated / under-min-ISR | Mất khả năng chịu lỗi mà không biết | Cảnh báo ([bài 16](16-operations-security.md)) |
| Tên topic tùy hứng, trộn `.` và `_` | Khó cấp quyền, va chạm tên metric | Quy ước `<miền>.<luồng>` |

---

## 💼 Câu hỏi phỏng vấn

**1. Producer chọn partition thế nào? Điều gì xảy ra khi tăng số partition?**
<details><summary>Đáp án</summary>

Có key: băm key (Java: murmur2) rồi lấy phần dư theo số partition, nên cùng key vào cùng partition. Không key: sticky partitioner dồn theo batch. Khi tăng số partition, phép chia lấy dư thay đổi nên bản ghi mới của một key có thể sang partition khác so với bản ghi cũ, làm mất thứ tự theo key trong giai đoạn chuyển tiếp. Dữ liệu cũ không được chia lại. Không giảm được số partition.
</details>

**2. Chọn số partition cho một topic như thế nào?**
<details><summary>Đáp án</summary>

Dựa trên thông lượng mục tiêu và thông lượng đo được của một partition phía producer và của một consumer: số partition ≥ max(T/Tp, T/Tc), nhân hệ số tăng trưởng. Consumer thường là giới hạn. Cân nhắc chi phí của quá nhiều partition (failover, rebalance, bộ nhớ, batch nhỏ). Chọn số dễ chia đều (6, 12, 24) và dư ngay từ đầu cho topic có key vì tăng sau gây đảo thứ tự.
</details>

**3. ISR và high watermark là gì?**
<details><summary>Đáp án</summary>

ISR là tập replica (gồm leader) đã bắt kịp leader trong `replica.lag.time.max.ms`. High watermark là offset mà mọi replica trong ISR đã sao chép; bản ghi dưới HW được coi là committed và consumer chỉ đọc được tới HW. Nhờ vậy consumer không bao giờ đọc phải dữ liệu có thể biến mất khi leader đổi.
</details>

**4. Giải thích sự phối hợp giữa `acks=all` và `min.insync.replicas`.**
<details><summary>Đáp án</summary>

`acks=all` làm leader chờ mọi replica trong ISR ghi xong mới xác nhận. Nhưng ISR có thể co lại chỉ còn leader, khi đó `acks=all` không mạnh hơn `acks=1`. `min.insync.replicas` đặt số replica tối thiểu trong ISR để chấp nhận ghi; với RF=3 và min ISR=2, mỗi bản ghi được xác nhận luôn có trên ít nhất hai broker, cluster chịu được một broker chết mà vẫn ghi. Khi ISR < min ISR, producer nhận lỗi `NotEnoughReplicas` (retry được) còn consumer vẫn đọc.
</details>

**5. Unclean leader election là gì? Khi nào bật?**
<details><summary>Đáp án</summary>

Là cho phép replica không thuộc ISR làm leader khi mọi replica trong ISR đều không khả dụng. Partition sẵn sàng trở lại nhanh hơn nhưng mất các bản ghi replica đó chưa có. Mặc định tắt. Chỉ nên bật cho dữ liệu chấp nhận mất (log, metric) khi tính sẵn sàng quan trọng hơn tính đúng đắn.
</details>

**6. Hot partition là gì? Xử lý thế nào?**
<details><summary>Đáp án</summary>

Một partition nhận lưu lượng hoặc tải xử lý lớn hơn hẳn các partition khác, do key phân phối lệch. Phát hiện qua lag và bytes-in theo partition. Xử lý: chọn key có lực lượng cao hơn; salting key nếu chấp nhận mất thứ tự; tăng tốc consumer (gộp theo key, ghi theo batch); xử lý song song theo key trong consumer; tách thực thể đặc biệt ra topic riêng.
</details>

**7. Rack awareness giúp gì?**
<details><summary>Đáp án</summary>

Với `broker.rack`, Kafka đặt các replica của một partition ở các rack/zone khác nhau nên mất cả một zone vẫn còn bản sao. Kết hợp `RackAwareReplicaSelector` và `client.rack`, consumer đọc từ follower cùng zone để giảm độ trễ và chi phí mạng liên zone.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Tạo topic 6 partition, gửi 1.000 bản ghi với key `order-1..1000` từ C# (mặc định và `Murmur2Random`) và từ Java; so sánh phân bố partition giữa ba cách.
2. Với cluster ba node, tạo topic RF=3, `min.insync.replicas=2`; dừng lần lượt từng broker, ghi lại leader, ISR và kết quả gửi bằng `acks=all` sau mỗi bước.

**Trung bình**
3. Tăng topic từ 6 lên 12 partition trong khi producer đang gửi sự kiện `placed/paid/shipped` cho cùng tập order; viết consumer phát hiện và đếm các trường hợp đảo thứ tự.
4. Tạo hot partition bằng cách gửi 80% bản ghi với cùng một key; quan sát lag theo partition; cài cách gộp theo key ở consumer và đo lại.

**Nâng cao**
5. Viết quy trình (từng bước, có lệnh) chuyển `sales.order-events` (12 partition) sang `sales.order-events.v2` (24 partition) mà không mất bản ghi và không đảo thứ tự theo `orderId`, khi không được dừng producer quá 1 phút.
6. Mô phỏng unclean election: topic RF=2, `unclean.leader.election.enable=true`, làm follower tụt khỏi ISR, dừng leader; đo số bản ghi bị mất. Lặp lại với cấu hình mặc định và so sánh.

---

## 🔗 Tài liệu tham khảo

- [Kafka Documentation: Replication](https://kafka.apache.org/documentation/#replication) · [Topic configs](https://kafka.apache.org/documentation/#topicconfigs)
- Jun Rao: [How to choose the number of topics/partitions in a Kafka cluster?](https://www.confluent.io/blog/how-choose-number-topics-partitions-kafka-cluster/)
- [KIP-480: Sticky Partitioner](https://cwiki.apache.org/confluence/display/KAFKA/KIP-480%3A+Sticky+Partitioner) · [KIP-794: Strictly Uniform Sticky Partitioner](https://cwiki.apache.org/confluence/display/KAFKA/KIP-794%3A+Strictly+Uniform+Sticky+Partitioner)
- [KIP-392: Allow consumers to fetch from closest replica](https://cwiki.apache.org/confluence/display/KAFKA/KIP-392%3A+Allow+consumers+to+fetch+from+closest+replica) · [KIP-966: Eligible Leader Replicas](https://cwiki.apache.org/confluence/display/KAFKA/KIP-966%3A+Eligible+Leader+Replicas)
- [librdkafka: partitioner](https://github.com/confluentinc/librdkafka/blob/master/CONFIGURATION.md)
- *Kafka: The Definitive Guide*, 2nd ed., chương 6 (Kafka Internals), chương 7 (Reliable Data Delivery)
- Liên quan trong repo: [RabbitMQ bài 15: Cluster & HA](../09-rabbitmq/15-cluster-ha.md)
