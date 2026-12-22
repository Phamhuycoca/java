# Bài 1: Kafka & mô hình event log ⭐

> Chuyên đề: Kafka · [Roadmap](ROADMAP.md) · [Bài sau →](02-setup-tools.md)

> **Bối cảnh:** Bookstore đang dùng RabbitMQ để phát sự kiện đơn hàng ([chuyên đề RabbitMQ](../09-rabbitmq/ROADMAP.md)). Mọi thứ chạy tốt cho tới khi có ba yêu cầu mới. Team Analytics muốn dựng dashboard doanh thu và cần **toàn bộ** sự kiện đơn hàng của 90 ngày qua. Team Recommendation ra mắt service mới, muốn "đọc lại từ đầu" để huấn luyện mô hình. Team Data muốn đổ mọi thay đổi trong PostgreSQL sang data warehouse gần như tức thời. Với RabbitMQ, message biến mất ngay khi consumer ack, nên chẳng còn gì để đọc lại. Kafka được thiết kế cho đúng tình huống này: sự kiện được **giữ lại như một cuốn sổ ghi chép**, ai cần thì đọc, đọc bao nhiêu lần cũng được, ở tốc độ của riêng mình.

## 🎯 Mục tiêu

- Hiểu Kafka là một **distributed commit log**, không phải một hàng đợi.
- Nắm các khái niệm cốt lõi: **topic, partition, offset, broker, controller (KRaft), producer, consumer, consumer group**.
- Hiểu **key quyết định partition**, và vì sao thứ tự chỉ được đảm bảo **trong một partition**.
- Biết consumer group chia việc như thế nào, và nhiều group đọc cùng một topic độc lập ra sao.
- Viết producer/consumer đầu tiên bằng **C# (Confluent.Kafka)** và **Java (Kafka client)**.
- So sánh Kafka với RabbitMQ đủ sâu để chọn đúng công cụ, và biết khi nào **không** nên dùng Kafka.

## 🧰 Chuẩn bị

Bài 2 sẽ dựng môi trường đầy đủ. Để thử ngay, chạy một broker Kafka đơn node (chế độ KRaft) bằng image chính thức:

```bash
docker run -d --name kafka -p 9092:9092 apache/kafka:4.1.0

# Tạo topic 3 partition
docker exec kafka /opt/kafka/bin/kafka-topics.sh --bootstrap-server localhost:9092 \
  --create --topic hello-orders --partitions 3 --replication-factor 1
```

> Image `apache/kafka` mặc định chạy một node đóng cả hai vai broker và controller, lắng nghe ở `localhost:9092`. Chỉ dùng để học; cấu hình nhiều node ở [bài 2](02-setup-tools.md). Nếu muốn, đổi `4.1.0` sang bản 4.x mới nhất.

- C#: `dotnet new console`, `dotnet add package Confluent.Kafka`.
- Java: dependency `org.apache.kafka:kafka-clients` (Spring Boot quản lý phiên bản nếu dùng `spring-kafka`).

---

## 📚 Lý thuyết

### 1. Log: cấu trúc dữ liệu ở trung tâm Kafka

Một **log** là dãy bản ghi **chỉ ghi nối vào cuối** (append-only), **không sửa**, mỗi bản ghi có một số thứ tự tăng dần gọi là **offset**:

```
offset:   0        1        2        3        4        5        6   ← ghi tiếp vào đây
        ┌────────┬────────┬────────┬────────┬────────┬────────┬──
        │placed  │placed  │paid    │placed  │cancel  │paid    │
        │#1001   │#1002   │#1001   │#1003   │#1002   │#1003   │
        └────────┴────────┴────────┴────────┴────────┴────────┴──
                     ▲                          ▲
             consumer "analytics"        consumer "notification"
             đang ở offset 1              đang ở offset 4
```

Ba điều tạo nên sự khác biệt với một hàng đợi:

| | Hàng đợi (RabbitMQ queue) | Log (Kafka topic) |
|---|---|---|
| Đọc xong thì sao? | Message bị **xóa** sau khi ack | Bản ghi **vẫn còn**, tới khi hết hạn retention (ví dụ 7 ngày) |
| Vị trí đọc do ai giữ? | Broker theo dõi từng message (ready / unacked) | Mỗi consumer group chỉ giữ **một số**: offset tiếp theo cần đọc (theo partition) |
| Đọc lại? | Không (trừ khi publish lại) | Có: lùi offset về quá khứ là đọc lại |

Vì vị trí đọc chỉ là một con số, Kafka phục vụ được **rất nhiều consumer độc lập** mà gần như không tốn thêm chi phí: mỗi consumer group tự đi trên cùng một log với tốc độ riêng.

> 💡 Bài viết "The Log" của Jay Kreps (một trong những người tạo ra Kafka ở LinkedIn) giải thích vì sao log là "mảnh ghép thống nhất" của hệ thống dữ liệu. Link ở cuối bài.

### 2. Topic, partition, offset

- **Topic**: tên một luồng sự kiện cùng loại, ví dụ `sales.order-events`.
- **Partition**: topic được chia thành nhiều log độc lập. Mỗi partition là **một log có thứ tự riêng**, offset đánh số riêng.
- **Offset**: vị trí của bản ghi **trong một partition**. Cặp `(topic, partition, offset)` xác định duy nhất một bản ghi.

```
Topic sales.order-events (3 partition)

partition 0:  [0 #1003 placed] [1 #1003 paid] [2 #1006 placed] ...
partition 1:  [0 #1001 placed] [1 #1001 paid] [2 #1004 placed] [3 #1001 shipped] ...
partition 2:  [0 #1002 placed] [1 #1005 placed] [2 #1002 cancelled] ...
```

Vì sao cần partition?
- **Mở rộng ghi**: các partition nằm trên các broker khác nhau, ghi song song.
- **Mở rộng đọc**: trong một consumer group, mỗi partition được giao cho **một** consumer; nhiều partition thì nhiều consumer xử lý song song.
- **Đơn vị thứ tự**: Kafka chỉ đảm bảo thứ tự **trong một partition**, không đảm bảo giữa các partition.

### 3. Key quyết định partition

Mỗi bản ghi có thể có **key**. Producer chọn partition như sau:

| Trường hợp | Partition được chọn |
|---|---|
| Có key | `hash(key) % số_partition`: **cùng key luôn vào cùng partition** (khi số partition không đổi) |
| Không có key | Partitioner tự phân phối (Java client: "sticky", lấp đầy một batch cho một partition rồi chuyển partition khác) |
| Chỉ định partition | Dùng đúng partition đó (hiếm khi cần) |

Hệ quả quan trọng nhất của cả chuyên đề:

> **Muốn các sự kiện của cùng một thực thể được xử lý đúng thứ tự, dùng ID của thực thể làm key.** Ví dụ key = `orderId` thì `placed → paid → shipped` của đơn #1001 luôn nằm cùng partition, đúng thứ tự ghi.

Hai cạm bẫy (chi tiết ở [bài 3](03-topics-partitions-replication.md)):
- **Tăng số partition** sau này làm `hash % n` thay đổi: key cũ có thể sang partition mới, phá thứ tự trong giai đoạn chuyển tiếp.
- **Key lệch** (một khách hàng lớn chiếm 40% đơn) tạo **hot partition**.

> ⚠️ **C# và Java băm key khác nhau theo mặc định.** Java client dùng **murmur2**; Confluent.Kafka (dựa trên librdkafka) mặc định dùng `consistent_random` (CRC32). Nếu cả service C# và Java cùng ghi vào một topic với cùng key, cùng một `orderId` có thể rơi vào hai partition khác nhau, và thứ tự bị phá. Cách sửa: đặt `Partitioner = Partitioner.Murmur2Random` ở phía C#.

### 4. Broker, cluster, controller và KRaft

```
                  ┌──────────── Kafka cluster ────────────┐
                  │  controller quorum (KRaft, Raft)      │
                  │  ┌──────┐ ┌──────┐ ┌──────┐            │
                  │  │ c-1  │ │ c-2  │ │ c-3  │  metadata: topic, partition, leader, ISR, ACL...
                  │  └──────┘ └──────┘ └──────┘            │
                  │                                        │
 producer ──────▶ │  ┌────────┐  ┌────────┐  ┌────────┐    │ ──────▶ consumer
                  │  │broker 1│  │broker 2│  │broker 3│    │
                  │  │ P0 (L) │  │ P0 (F) │  │ P1 (L) │    │   L = leader, F = follower
                  │  │ P1 (F) │  │ P2 (L) │  │ P2 (F) │    │
                  │  └────────┘  └────────┘  └────────┘    │
                  └────────────────────────────────────────┘
```

- **Broker**: server lưu partition và phục vụ producer/consumer.
- **Replication**: mỗi partition có nhiều bản sao trên các broker khác nhau. Một bản là **leader** (nhận mọi ghi/đọc), các bản còn lại là **follower** sao chép từ leader. Leader chết thì một follower đồng bộ lên thay ([bài 3](03-topics-partitions-replication.md)).
- **Controller**: quản lý metadata của cluster (topic nào, partition nào, leader ở đâu) và bầu leader mới khi broker chết.
- **KRaft** (Kafka Raft): từ Kafka 4.0, metadata nằm trong một log nội bộ do nhóm controller quản lý bằng giao thức Raft. **ZooKeeper đã bị loại bỏ hoàn toàn** ở 4.0. Tài liệu cũ có `--zookeeper localhost:2181` là đã lỗi thời; mọi lệnh hiện dùng `--bootstrap-server`.
- **Bootstrap server**: client chỉ cần biết vài broker để kết nối lần đầu, sau đó tự lấy metadata và nói chuyện **trực tiếp** với leader của từng partition.

### 5. Producer

Producer gửi bản ghi gồm:

| Thành phần | Ghi chú |
|---|---|
| Topic | Bắt buộc |
| Key | Tùy chọn, dạng byte; quyết định partition |
| Value | Nội dung, dạng byte (JSON, Avro, Protobuf...: [bài 9](09-schema-event-design.md)) |
| Headers | Cặp key–value dạng byte: event type, correlation id, traceparent |
| Timestamp | Thời điểm tạo (mặc định do producer gán) |

Sau khi broker ghi xong, producer nhận lại **partition và offset** của bản ghi. Producer gom bản ghi thành **batch** theo partition, nén, rồi gửi. Đó là một lý do Kafka đạt thông lượng rất cao. Các cấu hình quyết định độ bền (`acks`, idempotence, retries) ở [bài 5](05-reliable-producer.md).

### 6. Consumer và consumer group

Consumer **kéo** dữ liệu (pull) bằng vòng lặp `poll`, chứ không được broker đẩy tới như RabbitMQ. Các consumer có cùng `group.id` tạo thành một **consumer group**:

```
Topic sales.order-events: P0  P1  P2  P3  P4  P5

group "notification-service" (2 instance)        group "analytics" (3 instance)
  consumer A ◀── P0 P1 P2                          consumer X ◀── P0 P1
  consumer B ◀── P3 P4 P5                          consumer Y ◀── P2 P3
                                                   consumer Z ◀── P4 P5
```

Quy tắc:
1. **Trong một group**, mỗi partition được giao cho **đúng một** consumer. Một consumer có thể nhận nhiều partition.
2. **Số consumer hữu ích tối đa = số partition**. Group có 8 consumer mà topic có 6 partition thì 2 consumer ngồi chơi.
3. **Các group độc lập hoàn toàn**: mỗi group nhận **toàn bộ** bản ghi của topic, có offset riêng. Đây là pub/sub của Kafka: thêm service mới chỉ cần thêm group mới, producer không đổi gì.
4. Consumer vào hoặc ra khỏi group làm Kafka **chia lại partition** (rebalance, [bài 6](06-consumer-groups.md)).

**Offset đã commit**: group lưu "đã xử lý tới đâu" vào topic nội bộ `__consumer_offsets`. Consumer restart sẽ đọc tiếp từ offset đã commit. Group mới chưa có offset thì bắt đầu theo `auto.offset.reset`: `latest` (mặc định, chỉ đọc bản ghi mới) hoặc `earliest` (đọc từ đầu những gì còn lưu).

> ☕ **So với RabbitMQ:** RabbitMQ là "broker thông minh, consumer đơn giản": broker định tuyến, theo dõi từng message, tự redeliver. Kafka là "broker đơn giản, consumer thông minh": broker chỉ lưu log, consumer tự quản lý vị trí đọc, tự lo retry. Hệ quả là nhiều thứ có sẵn trong RabbitMQ (DLQ, delay, retry theo message) phải tự xây trên Kafka ([bài 7](07-error-handling-retry-dlt.md)).

### 7. Đảm bảo giao nhận: xem trước

| Mức | Cách đạt (sơ lược) | Bài |
|---|---|---|
| At-most-once | Commit offset **trước** khi xử lý → lỗi giữa chừng là mất | [6](06-consumer-groups.md) |
| At-least-once (phổ biến) | Producer `acks=all` + retry; consumer commit **sau** khi xử lý xong → có thể trùng, cần idempotent | [5](05-reliable-producer.md), [6](06-consumer-groups.md) |
| Exactly-once (trong phạm vi Kafka) | Idempotent producer + transaction + `read_committed` | [8](08-exactly-once-transactions.md) |

### 8. Vì sao Kafka nhanh?

- **Ghi tuần tự** vào cuối file, đọc tuần tự: tận dụng tối đa đĩa (kể cả HDD).
- **Page cache** của hệ điều hành: consumer đọc dữ liệu vừa ghi thường lấy thẳng từ RAM.
- **Zero-copy** (`sendfile`): broker chuyển dữ liệu từ page cache ra socket không qua bộ nhớ ứng dụng (khi không dùng TLS).
- **Batching và nén** cả ở producer, broker lưu nguyên batch đã nén, consumer giải nén.
- **Partition** cho phép mở rộng ngang gần như tuyến tính.

### 9. Kafka vs RabbitMQ: so sánh chi tiết

| Tiêu chí | RabbitMQ | Kafka |
|---|---|---|
| Mô hình lưu trữ | Queue; xóa khi ack (stream là ngoại lệ) | Log; giữ theo retention, hoặc vĩnh viễn với compaction |
| Mô hình tiêu thụ | Push, ack từng message | Pull, commit offset theo partition |
| Định tuyến | Exchange/binding: direct, topic pattern, headers | Topic + key; lọc ở consumer |
| Thứ tự | Trong một queue (khi một consumer, không requeue) | Trong một partition |
| Song song hóa | Thêm consumer vào queue (competing consumers) | Bị giới hạn bởi số partition |
| Message chậm/lỗi | Chỉ ảnh hưởng chính message đó (nack, DLX) | Có thể **chặn cả partition** phía sau nếu xử lý tuần tự |
| Retry, delay, DLQ, priority, TTL theo message | Có sẵn | Không có sẵn; tự xây (retry topic, DLT) |
| Đọc lại / consumer mới đọc lịch sử | Hạn chế | Tự nhiên |
| Thông lượng | Hàng chục nghìn message/s mỗi queue | Hàng trăm nghìn tới hàng triệu bản ghi/s mỗi cluster |
| Hệ sinh thái dữ liệu | Ít | Kafka Connect, Kafka Streams, Debezium, Flink, Schema Registry |
| Vận hành | Đơn giản hơn | Phức tạp hơn (partition, replication, retention, rebalance) |

### 10. Khi nào **không** nên dùng Kafka?

- **Task queue** cần ack/retry/delay từng message, ưu tiên (priority), thời gian xử lý mỗi việc rất khác nhau (gửi email, xuất PDF): RabbitMQ hoặc một job queue phù hợp hơn. Kafka 4.x có **share group** (hàng đợi trên Kafka, KIP-932) nhắm vào trường hợp này, nhưng tính năng còn mới ([bài 6](06-consumer-groups.md)).
- **RPC request/reply**: dùng HTTP/gRPC hoặc RabbitMQ.
- **Định tuyến phức tạp** theo nhiều thuộc tính của message.
- **Hệ thống nhỏ**, vài nghìn message mỗi ngày, team không có người vận hành Kafka: chi phí vận hành lớn hơn lợi ích (hoặc dùng dịch vụ managed).
- **Lưu trữ chính** của dữ liệu nghiệp vụ thay cho database: Kafka không phải database để truy vấn theo điều kiện.

### 11. Hệ sinh thái

| Thành phần | Vai trò | Bài |
|---|---|---|
| Kafka Connect | Chạy connector đưa dữ liệu vào/ra Kafka (DB, S3, Elasticsearch) | [12](12-outbox-cdc-connect.md) |
| Debezium | Connector CDC: đọc WAL của PostgreSQL/MySQL thành sự kiện | [12](12-outbox-cdc-connect.md) |
| Schema Registry | Quản lý schema Avro/Protobuf/JSON Schema, kiểm tra tương thích | [9](09-schema-event-design.md) |
| Kafka Streams | Thư viện Java xử lý luồng (aggregate, join, window) | [14](14-kafka-streams.md) |
| Hệ "tương thích Kafka" | Redpanda, WarpStream, Azure Event Hubs, Confluent Cloud, Amazon MSK: nói giao thức Kafka | [16](16-operations-security.md) |

---

## 💻 Code: producer và consumer đầu tiên

### C# (Confluent.Kafka)

**Producer**

```csharp
using Confluent.Kafka;

var config = new ProducerConfig
{
    BootstrapServers = "localhost:9092",
    Acks = Acks.All,                         // chờ mọi replica đồng bộ ghi xong (bài 5)
    EnableIdempotence = true,                // retry không tạo bản ghi trùng (bài 5)
    Partitioner = Partitioner.Murmur2Random, // băm key giống Java client (mục 3)
};

using var producer = new ProducerBuilder<string, string>(config).Build();

foreach (var (orderId, type) in new[] { ("1001", "placed"), ("1002", "placed"), ("1001", "paid") })
{
    var result = await producer.ProduceAsync("hello-orders", new Message<string, string>
    {
        Key = orderId,
        Value = $$"""{"orderId":"{{orderId}}","type":"{{type}}"}""",
        Headers = new Headers { { "event-type", System.Text.Encoding.UTF8.GetBytes($"order.{type}") } },
    });

    Console.WriteLine($"order {orderId} {type} → partition {result.Partition.Value}, offset {result.Offset.Value}");
}

producer.Flush(TimeSpan.FromSeconds(10));    // gửi hết bản ghi còn trong buffer trước khi thoát
```

Chạy vài lần: `order 1001` luôn vào **cùng một partition**, offset tăng dần.

> `ProduceAsync` chờ broker xác nhận từng bản ghi, dễ hiểu nhưng chậm nếu gọi tuần tự với khối lượng lớn. Cách gửi thông lượng cao (`Produce` + delivery handler, hoặc không `await` từng bản ghi) ở [bài 5](05-reliable-producer.md).

**Consumer**

```csharp
using Confluent.Kafka;

var config = new ConsumerConfig
{
    BootstrapServers = "localhost:9092",
    GroupId = "hello-group",
    AutoOffsetReset = AutoOffsetReset.Earliest,   // group mới: đọc từ đầu
    EnableAutoCommit = true,                      // đủ cho demo; cách commit an toàn ở bài 6
};

using var cts = new CancellationTokenSource();
Console.CancelKeyPress += (_, e) => { e.Cancel = true; cts.Cancel(); };

using var consumer = new ConsumerBuilder<string, string>(config).Build();
consumer.Subscribe("hello-orders");

try
{
    while (!cts.IsCancellationRequested)
    {
        var cr = consumer.Consume(cts.Token);     // chặn tới khi có bản ghi hoặc bị hủy
        Console.WriteLine($"p{cr.Partition.Value} @{cr.Offset.Value} key={cr.Message.Key} value={cr.Message.Value}");
    }
}
catch (OperationCanceledException) { }
finally
{
    consumer.Close();                             // rời group sạch sẽ, commit offset cuối
}
```

### Java (Kafka client)

**Producer**

```java
import org.apache.kafka.clients.producer.*;
import org.apache.kafka.common.serialization.StringSerializer;
import java.nio.charset.StandardCharsets;
import java.util.Properties;

public class HelloProducer {
    public static void main(String[] args) throws Exception {
        var props = new Properties();
        props.put(ProducerConfig.BOOTSTRAP_SERVERS_CONFIG, "localhost:9092");
        props.put(ProducerConfig.KEY_SERIALIZER_CLASS_CONFIG, StringSerializer.class);
        props.put(ProducerConfig.VALUE_SERIALIZER_CLASS_CONFIG, StringSerializer.class);
        props.put(ProducerConfig.ACKS_CONFIG, "all");
        props.put(ProducerConfig.ENABLE_IDEMPOTENCE_CONFIG, true);

        try (var producer = new KafkaProducer<String, String>(props)) {
            String[][] events = {{"1001", "placed"}, {"1002", "placed"}, {"1001", "paid"}};
            for (var e : events) {
                var record = new ProducerRecord<>("hello-orders", e[0],
                        "{\"orderId\":\"%s\",\"type\":\"%s\"}".formatted(e[0], e[1]));
                record.headers().add("event-type", ("order." + e[1]).getBytes(StandardCharsets.UTF_8));

                RecordMetadata md = producer.send(record).get();   // .get(): chờ xác nhận, chỉ để demo
                System.out.printf("order %s %s → partition %d, offset %d%n", e[0], e[1], md.partition(), md.offset());
            }
        }   // close() tự flush
    }
}
```

**Consumer**

```java
import org.apache.kafka.clients.consumer.*;
import org.apache.kafka.common.errors.WakeupException;
import org.apache.kafka.common.serialization.StringDeserializer;
import java.time.Duration;
import java.util.List;
import java.util.Properties;

public class HelloConsumer {
    public static void main(String[] args) {
        var props = new Properties();
        props.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, "localhost:9092");
        props.put(ConsumerConfig.GROUP_ID_CONFIG, "hello-group");
        props.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class);
        props.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class);
        props.put(ConsumerConfig.AUTO_OFFSET_RESET_CONFIG, "earliest");

        var consumer = new KafkaConsumer<String, String>(props);
        var mainThread = Thread.currentThread();
        Runtime.getRuntime().addShutdownHook(new Thread(() -> {
            consumer.wakeup();                        // làm poll() ném WakeupException để thoát vòng lặp
            try { mainThread.join(); } catch (InterruptedException ignored) { }
        }));

        try (consumer) {
            consumer.subscribe(List.of("hello-orders"));
            while (true) {
                ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(500));
                for (ConsumerRecord<String, String> r : records) {
                    System.out.printf("p%d @%d key=%s value=%s%n", r.partition(), r.offset(), r.key(), r.value());
                }
            }
        } catch (WakeupException e) {
            // đang tắt: bỏ qua
        }   // close(): rời group, commit offset (khi auto commit)
    }
}
```

> ☕ **So với .NET:** `KafkaConsumer` của Java **không thread-safe**: chỉ một thread được gọi `poll`; `wakeup()` là phương thức duy nhất được gọi từ thread khác. Confluent.Kafka cũng có ràng buộc tương tự: gọi `Consume` từ một thread. Spring Kafka và `BackgroundService` ở bài 10–11 lo phần này cho bạn.

### Thử tay: consumer group và replay

```bash
# 1. Chạy 2 instance consumer cùng group "hello-group" → mỗi instance nhận một phần partition
# 2. Chạy thêm 1 consumer với group khác ("hello-audit") → nhận TẤT CẢ bản ghi, từ đầu

# Xem group: partition nào giao cho ai, offset hiện tại, lag
docker exec kafka /opt/kafka/bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --describe --group hello-group

# Replay: dừng mọi consumer của group, đưa offset về đầu, chạy lại consumer
docker exec kafka /opt/kafka/bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --group hello-group --topic hello-orders --reset-offsets --to-earliest --execute
```

Cột **LAG** trong `--describe` = offset cuối của partition − offset đã commit: số bản ghi group còn chưa xử lý. Đây là chỉ số vận hành quan trọng nhất của Kafka ([bài 16](16-operations-security.md)).

---

## 🛒 Áp dụng vào bookstore

Ban đầu, bookstore đặt Kafka **bên cạnh** RabbitMQ: RabbitMQ vẫn lo command và tác vụ nền, Kafka nhận luồng sự kiện nghiệp vụ để nhiều team cùng đọc.

| Quyết định | Lựa chọn | Lý do |
|---|---|---|
| Topic | `sales.order-events` | Mọi sự kiện vòng đời đơn hàng trong một topic để giữ thứ tự giữa chúng |
| Key | `orderId` | `placed → paid → shipped` của một đơn nằm cùng partition |
| Số partition | 12 | Đủ cho tối đa 12 consumer mỗi group; chi tiết cách chọn ở [bài 3](03-topics-partitions-replication.md) |
| Retention | 90 ngày | Analytics và Recommendation cần đọc lại 90 ngày |
| Consumer group | `analytics`, `recommendation`, `notification-service` | Mỗi team một group, đọc độc lập |

Publisher phía OrderService (C#), tạm thời gửi trực tiếp; [bài 12](12-outbox-cdc-connect.md) sẽ thay bằng outbox để không mất sự kiện:

```csharp
public sealed record OrderPlaced(string OrderId, string CustomerId, long TotalVnd, DateTimeOffset PlacedAt);

public sealed class KafkaOrderEventPublisher(IProducer<string, string> producer, ILogger<KafkaOrderEventPublisher> log)
{
    private const string Topic = "sales.order-events";

    public async Task PublishAsync(OrderPlaced evt, CancellationToken ct)
    {
        var result = await producer.ProduceAsync(Topic, new Message<string, string>
        {
            Key = evt.OrderId,                                     // thứ tự theo đơn hàng
            Value = JsonSerializer.Serialize(evt, JsonSerializerOptions.Web),
            Headers = new Headers
            {
                { "event-type", "order.placed.v1"u8.ToArray() },
                { "event-id", Encoding.UTF8.GetBytes(Guid.CreateVersion7().ToString()) },
            },
        }, ct);

        log.LogInformation("order.placed {OrderId} → {TopicPartitionOffset}", evt.OrderId, result.TopicPartitionOffset);
    }
}

// Program.cs: một producer dùng chung cho cả ứng dụng (thread-safe, tốn kém khi tạo)
builder.Services.AddSingleton(_ => new ProducerBuilder<string, string>(new ProducerConfig
{
    BootstrapServers = builder.Configuration["Kafka:BootstrapServers"],
    Acks = Acks.All,
    EnableIdempotence = true,
    Partitioner = Partitioner.Murmur2Random,
}).Build());
```

Phía Analytics (Java), bản tối giản với Spring Kafka (chi tiết ở [bài 10](10-spring-kafka.md)):

```java
@Component
public class OrderEventsAnalyticsListener {
    @KafkaListener(topics = "sales.order-events", groupId = "analytics")
    public void on(ConsumerRecord<String, String> record) {
        // record.key() = orderId; xử lý theo thứ tự trong partition
        log.info("p{} @{} {}", record.partition(), record.offset(), record.value());
    }
}
```

Khi team Recommendation ra mắt service mới: tạo group `recommendation` với `auto.offset.reset=earliest`, service tự đọc lại 90 ngày sự kiện mà **không ai phải publish lại gì**.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Coi Kafka như hàng đợi RabbitMQ (mong có ack từng message, DLQ, delay sẵn) | Thiết kế sai, thất vọng về tính năng | Hiểu mô hình log + offset; tự xây retry/DLT ([bài 7](07-error-handling-retry-dlt.md)) |
| Không đặt key cho sự kiện cần thứ tự | `placed` và `paid` của cùng đơn vào hai partition, xử lý đảo thứ tự | Key = ID thực thể |
| Service C# và Java cùng ghi một topic với partitioner mặc định | Cùng key vào partition khác nhau | `Partitioner.Murmur2Random` ở C# |
| Số consumer trong group nhiều hơn số partition | Consumer thừa không nhận gì | Chọn số partition theo mức song song tối đa cần có |
| Tạo producer mới cho mỗi lần gửi | Chậm, tốn kết nối, mất lợi ích batching | Một producer dùng chung (singleton), thread-safe |
| Không gọi `Flush`/`Close` khi tắt producer | Bản ghi còn trong buffer bị mất | `Flush` trước khi thoát; `Close` consumer để rời group sạch |
| Dùng tài liệu/lệnh cũ có `--zookeeper` | Lệnh lỗi trên Kafka 4 | `--bootstrap-server`; KRaft |
| Dựa vào `auto.create.topics.enable` | Topic tạo với cấu hình mặc định (1 partition, replication thấp) | Tạo topic chủ động với cấu hình rõ ràng ([bài 3](03-topics-partitions-replication.md)) |

---

## 💼 Câu hỏi phỏng vấn

**1. Kafka khác một message queue truyền thống như RabbitMQ ở điểm nào cốt lõi?**
<details><summary>Đáp án</summary>

Kafka là distributed commit log: bản ghi được ghi nối vào partition và giữ lại theo retention, không bị xóa khi đọc. Mỗi consumer group chỉ giữ offset của mình trên từng partition, nên nhiều group đọc cùng dữ liệu độc lập và có thể đọc lại (replay). RabbitMQ là queue: broker theo dõi từng message, xóa khi ack, định tuyến linh hoạt qua exchange, có sẵn retry/DLX/TTL/priority theo message.
</details>

**2. Partition là gì và vì sao Kafka cần nó?**
<details><summary>Đáp án</summary>

Partition là một log có thứ tự riêng, là phần chia nhỏ của topic. Partition cho phép phân tán dữ liệu và tải ghi lên nhiều broker, cho phép nhiều consumer trong một group xử lý song song (mỗi partition một consumer), và là đơn vị đảm bảo thứ tự cũng như đơn vị replication.
</details>

**3. Kafka đảm bảo thứ tự message như thế nào?**
<details><summary>Đáp án</summary>

Chỉ trong một partition: bản ghi được đọc đúng thứ tự offset. Không có thứ tự giữa các partition. Muốn giữ thứ tự cho các sự kiện của cùng một thực thể thì dùng ID thực thể làm key, vì cùng key luôn vào cùng partition (khi số partition không đổi). Phía producer cần idempotence (hoặc giới hạn in-flight request) để retry không làm đảo thứ tự ([bài 5](05-reliable-producer.md)).
</details>

**4. Consumer group hoạt động thế nào? Có 6 partition và 8 consumer trong group thì sao?**
<details><summary>Đáp án</summary>

Các consumer cùng `group.id` chia nhau partition: mỗi partition được giao cho đúng một consumer trong group. Mỗi group có offset riêng và nhận toàn bộ dữ liệu của topic. Với 6 partition và 8 consumer thì 6 consumer có việc và 2 consumer rảnh (vẫn hữu ích như dự phòng khi rebalance). Muốn song song hơn thì cần tăng partition.
</details>

**5. Offset được lưu ở đâu? Consumer group mới bắt đầu đọc từ đâu?**
<details><summary>Đáp án</summary>

Offset đã commit của consumer group được lưu trong topic nội bộ `__consumer_offsets` trên broker. Group mới chưa có offset sẽ dựa vào `auto.offset.reset`: `latest` (mặc định) chỉ đọc bản ghi mới tới; `earliest` đọc từ bản ghi cũ nhất còn được giữ. Có thể chủ động đổi offset bằng `kafka-consumer-groups.sh --reset-offsets` để replay.
</details>

**6. KRaft là gì? Vì sao Kafka bỏ ZooKeeper?**
<details><summary>Đáp án</summary>

KRaft là chế độ Kafka tự quản lý metadata bằng một log nội bộ, được nhóm controller nhân bản qua giao thức Raft. Bỏ ZooKeeper giúp vận hành chỉ một hệ thống thay vì hai, metadata lan truyền nhanh hơn, failover controller nhanh hơn và hỗ trợ được nhiều partition hơn. Từ Kafka 4.0, ZooKeeper bị loại bỏ hoàn toàn.
</details>

**7. Khi nào bạn chọn RabbitMQ thay vì Kafka?**
<details><summary>Đáp án</summary>

Khi cần task queue với ack, retry, delay hoặc priority theo từng message; khi cần định tuyến phức tạp; khi cần RPC; khi thời gian xử lý mỗi message rất khác nhau và không muốn một message chậm chặn cả partition; khi hệ thống nhỏ và cần vận hành đơn giản. Chọn Kafka khi cần event streaming với nhiều consumer độc lập, replay lịch sử, thông lượng rất cao, CDC hoặc tích hợp với hệ sinh thái dữ liệu.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Chạy Kafka bằng Docker, tạo topic `hello-orders` 3 partition. Gửi 10 sự kiện cho 3 order ID khác nhau; ghi lại partition của từng order và xác nhận cùng key luôn vào cùng partition.
2. Chạy 2 consumer cùng group, rồi tắt một cái; dùng `kafka-consumer-groups.sh --describe` để quan sát việc giao lại partition.

**Trung bình**
3. Gửi cùng một tập key từ producer C# với partitioner mặc định và từ producer Java; so sánh partition. Sau đó đặt `Partitioner.Murmur2Random` và so sánh lại.
4. Tạo group thứ hai đọc từ đầu topic; sau đó reset offset của group đầu tiên về `--to-datetime` một thời điểm trong quá khứ và quan sát bản ghi được đọc lại.

**Nâng cao**
5. Viết bảng so sánh RabbitMQ và Kafka cho ba yêu cầu thật của bookstore (gửi email xác nhận, dashboard doanh thu theo thời gian thực, đồng bộ catalog sang search) và chọn công cụ cho mỗi yêu cầu, có giải thích.
6. Đo thông lượng: gửi 1 triệu bản ghi bằng `ProduceAsync` tuần tự, rồi bằng `Produce` với delivery handler (hoặc Java `send` không `.get()`); so sánh thời gian và giải thích vai trò của batching.

---

## 🔗 Tài liệu tham khảo

- [Apache Kafka: Introduction](https://kafka.apache.org/intro) · [Design](https://kafka.apache.org/documentation/#design)
- [KIP-500: Replace ZooKeeper with a Self-Managed Metadata Quorum](https://cwiki.apache.org/confluence/display/KAFKA/KIP-500%3A+Replace+ZooKeeper+with+a+Self-Managed+Metadata+Quorum)
- Jay Kreps: [The Log: What every software engineer should know about real-time data's unifying abstraction](https://engineering.linkedin.com/distributed-systems/log-what-every-software-engineer-should-know-about-real-time-datas-unifying)
- [Confluent.Kafka .NET client](https://docs.confluent.io/kafka-clients/dotnet/current/overview.html) · [librdkafka configuration (partitioner)](https://github.com/confluentinc/librdkafka/blob/master/CONFIGURATION.md)
- [Kafka Java client: KafkaConsumer (thread safety, wakeup)](https://kafka.apache.org/documentation/#consumerapi)
- *Kafka: The Definitive Guide*, 2nd ed., chương 1–4
- Liên quan trong repo: [RabbitMQ bài 1](../09-rabbitmq/01-broker-amqp-fundamentals.md) · [RabbitMQ bài 14: Streams](../09-rabbitmq/14-streams.md) · [Spring bài 10](../02-spring-boot/10-async-messaging.md) · [ASP.NET Core bài 11](../08-aspnet-core/11-background-messaging.md)
