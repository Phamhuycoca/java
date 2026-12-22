# Bài 8: Exactly-once & transaction 🔴

> Chuyên đề: Kafka · [← Bài trước](07-error-handling-retry-dlt.md) · [Roadmap](ROADMAP.md) · [Bài sau →](09-schema-event-design.md)

> **Bối cảnh:** Service `loyalty-calculator` của bookstore đọc `order.paid`, tính điểm thưởng và ghi sự kiện `points.awarded` sang topic `loyalty.point-events`; một service khác cộng điểm vào ví khách. Mỗi lần pod bị kill giữa lúc "đã gửi `points.awarded`" và "chưa commit offset của `order.paid`", sự kiện được xử lý lại và khách được cộng điểm **hai lần**. Một kỹ sư đề xuất: "bật exactly-once của Kafka là xong". Một kỹ sư khác hỏi lại: "thế còn bước ghi DB và gửi email thì sao?". Cả hai đều đúng một phần. Bài này giải thích Kafka **thật sự** đảm bảo exactly-once ở đâu (đọc → xử lý → ghi **trong Kafka**), cơ chế transaction và fencing, chi phí, và cách đạt "hiệu quả exactly-once" khi có DB hoặc hệ thống bên ngoài.

## 🎯 Mục tiêu

- Chỉ ra **các nguồn trùng lặp** trong một pipeline Kafka và cơ chế nào chặn được nguồn nào.
- Hiểu **transaction** của Kafka: `transactional.id`, transaction coordinator, epoch và **fencing zombie**, control marker, **last stable offset**, `read_committed`.
- Viết vòng **consume-transform-produce** exactly-once bằng C# và Java; cấu hình Spring Kafka.
- Biết **chi phí** và các lỗi cần xử lý (fatal, cần abort).
- Biết exactly-once **không bao trùm** gì, và cách đạt hiệu quả tương đương khi kết quả nằm trong DB (lưu offset cùng transaction DB, consumer idempotent, outbox).

## 🧰 Chuẩn bị

- Idempotent producer ở [bài 5](05-reliable-producer.md); commit offset và consumer idempotent ở [bài 6](06-consumer-groups.md).
- Cluster có ít nhất 3 broker (topic nội bộ `__transaction_state` mặc định cần RF 3, `min.insync.replicas` 2), hoặc đặt RF = 1 cho môi trường một node như [bài 2](02-setup-tools.md).

---

## 📚 Lý thuyết

### 1. Trùng lặp đến từ đâu?

```
           ① producer retry           ② crash giữa "ghi kết quả" và "commit offset"
order.paid ──────────▶ [loyalty-calculator] ── gửi points.awarded ──▶ loyalty.point-events
                                 │                                          ▲
                                 └─ commit offset order.paid  ◀── ② ────────┘
           ③ ứng dụng phía trước gửi lại (HTTP retry, outbox relay gửi lại sau crash)
```

| Nguồn | Chặn bằng |
|---|---|
| ① Producer retry sau khi broker đã ghi | **Idempotent producer** ([bài 5](05-reliable-producer.md)) |
| ② Consumer xử lý lại sau crash (kết quả đã ghi, offset chưa commit) | **Transaction**: ghi kết quả và commit offset **nguyên tử** |
| ③ Sự kiện đầu vào đã bị trùng từ trước | Consumer idempotent theo `event-id` (Kafka không biết đó là "cùng một sự kiện") |

**Exactly-once semantics (EOS) của Kafka** = idempotent producer + transaction + consumer `read_committed`. Phạm vi: **đọc từ Kafka → xử lý → ghi vào Kafka**. Kafka Streams dùng chính cơ chế này (`processing.guarantee=exactly_once_v2`, [bài 14](14-kafka-streams.md)).

### 2. Transaction hoạt động thế nào?

```
producer (transactional.id = "loyalty-calculator-0")
  initTransactions()          → coordinator cấp PID + epoch mới, fence instance cũ cùng transactional.id
  beginTransaction()
    send(loyalty.point-events, P2, ...)        ─┐ ghi vào partition như bình thường,
    send(loyalty.point-events, P5, ...)         │ nhưng đánh dấu "thuộc transaction đang mở"
    sendOffsetsToTransaction(offsets order.paid, groupMetadata) ─┘ offset cũng là một phần của transaction
  commitTransaction()         → coordinator ghi COMMIT vào __transaction_state,
                                rồi ghi control marker COMMIT vào mọi partition liên quan
                                (P2, P5 của loyalty.point-events và partition của __consumer_offsets)
  (lỗi) abortTransaction()    → marker ABORT: consumer read_committed bỏ qua các bản ghi này
```

| Khái niệm | Ý nghĩa |
|---|---|
| `transactional.id` | Định danh **ổn định** của một producer logic, giữ qua các lần restart |
| Transaction coordinator | Broker quản lý trạng thái transaction của một `transactional.id`, lưu ở topic `__transaction_state` |
| Epoch & **fencing** | Mỗi `initTransactions` tăng epoch; producer cũ ("zombie", ví dụ pod treo GC rồi sống lại) gửi với epoch cũ sẽ bị từ chối (`ProducerFenced`) |
| Control marker | Bản ghi đặc biệt COMMIT/ABORT trong partition (chiếm một offset, consumer không thấy) |
| **Last stable offset (LSO)** | Offset nhỏ nhất của transaction còn đang mở; consumer `read_committed` chỉ đọc tới LSO |
| `isolation.level` | `read_uncommitted` (mặc định Java client): đọc cả bản ghi chưa commit/đã abort. `read_committed`: chỉ đọc bản ghi của transaction đã commit (và bản ghi không thuộc transaction) |

Hai điểm hay gây bất ngờ:
- Bản ghi của transaction đã abort **vẫn nằm trong log** (chiếm offset); chỉ là consumer `read_committed` lọc bỏ. Consumer `read_uncommitted` vẫn thấy chúng.
- Một transaction mở lâu **chặn** consumer `read_committed` ở LSO, kể cả với bản ghi của producer khác trong cùng partition. `transaction.timeout.ms` (mặc định 60 s) giới hạn thời gian một transaction được mở.

> librdkafka (Confluent.Kafka) có mặc định `isolation.level=read_committed`; Java client mặc định `read_uncommitted`. Đặt tường minh ở cả hai.

### 3. Fencing theo consumer group (KIP-447)

Trước Kafka 2.5, mỗi partition đầu vào cần một `transactional.id` riêng để fencing đúng khi rebalance. Từ KIP-447, `sendOffsetsToTransaction` nhận **consumer group metadata** (generation id): coordinator từ chối offset của consumer đã bị rebalance khỏi partition. Nhờ vậy mỗi **instance** chỉ cần một `transactional.id` ổn định (ví dụ theo tên pod), không cần theo partition.

### 4. Chi phí

| Chi phí | Ghi chú |
|---|---|
| Độ trễ | Commit cần thêm vòng tới coordinator và ghi marker vào mọi partition liên quan; consumer `read_committed` chỉ thấy dữ liệu sau khi commit |
| Thông lượng | Transaction nhỏ (một bản ghi) rất tốn; gom **nhiều bản ghi mỗi transaction** (ví dụ mỗi 100 ms hoặc 500 bản ghi) |
| Vận hành | Thêm topic `__transaction_state`, thêm lỗi cần xử lý; transaction treo làm `read_committed` bị kẹt |
| Độ phức tạp code | Xử lý abort phải **tua lại** vị trí đọc |

### 5. Lỗi cần xử lý

| Loại lỗi | Ví dụ | Xử lý |
|---|---|---|
| **Cần abort** | Lỗi gửi một bản ghi trong transaction, timeout có thể phục hồi | `abortTransaction()`, **seek** consumer về offset đã commit, xử lý lại lô |
| **Fatal** | `ProducerFenced` (đã có instance mới cùng `transactional.id`), `InvalidProducerEpoch`, lỗi xác thực | Đóng producer (và consumer), dừng instance; không thể dùng tiếp |
| Lỗi xử lý nghiệp vụ | Dữ liệu sai | Như [bài 7](07-error-handling-retry-dlt.md): gửi sang DLT **bên trong** transaction, commit bình thường |

> Kafka 4.x có cải tiến phía server cho transaction (KIP-890: chống "zombie transaction" chặt hơn, tăng epoch mỗi transaction). Client mới tận dụng tự động; cơ chế ở trên không đổi về mặt sử dụng.

### 6. Exactly-once không bao trùm gì?

| Bước | EOS của Kafka có bảo vệ? | Cần thêm |
|---|---|---|
| Đọc topic A → ghi topic B | ✅ | |
| Ghi vào **PostgreSQL** | ❌ Kafka không tham gia transaction DB | Lưu offset trong DB cùng transaction, hoặc consumer idempotent |
| Gửi **email**, gọi **API thanh toán** | ❌ | Idempotency key ở hệ thống bên ngoài |
| Service ghi DB **rồi** phát sự kiện | ❌ (dual write) | **Outbox** ([bài 12](12-outbox-cdc-connect.md)) |
| Sự kiện đầu vào đã trùng | ❌ | Chống trùng theo `event-id` |

Kafka không hỗ trợ XA/2PC với DB. Đừng tìm cách "gói" transaction DB và Kafka làm một.

### 7. Kết quả nằm trong DB: lưu offset cùng transaction DB

Khi consumer ghi kết quả vào DB của nó, cách đạt hiệu quả exactly-once mạnh nhất là **lưu offset trong chính DB đó**, cùng transaction với kết quả:

```
BEGIN
  UPDATE wallets SET points = points + 120 WHERE customer_id = 'c-42';
  INSERT INTO kafka_offsets (group_id, topic, partition, next_offset) VALUES (...)
     ON CONFLICT (group_id, topic, partition) DO UPDATE SET next_offset = EXCLUDED.next_offset;
COMMIT
-- Khi được giao partition: đọc next_offset từ DB và seek tới đó (không dùng offset trong Kafka)
```

Kết quả và vị trí đọc luôn khớp nhau: crash trước COMMIT thì cả hai cùng chưa có. Cách đơn giản hơn và đủ dùng trong đa số trường hợp: consumer idempotent với bảng `processed_events` ([bài 6](06-consumer-groups.md)).

> ☕ **So với RabbitMQ:** RabbitMQ không có transaction xuyên queue tương đương; "exactly-once hiệu quả" đạt bằng outbox + inbox ([RabbitMQ bài 12](../09-rabbitmq/12-outbox-inbox.md)). Trên Kafka, outbox/inbox vẫn cần cho phần DB; transaction của Kafka chỉ thay thế được inbox khi **đầu ra cũng là Kafka**.

---

## 💻 Code

### C#: consume-transform-produce exactly-once

```csharp
public sealed class LoyaltyCalculator(KafkaOptions o, ILogger<LoyaltyCalculator> log)
{
    private const string InputTopic = "sales.order-events.v2";
    private const string OutputTopic = "loyalty.point-events";
    private const string GroupId = "loyalty-calculator";

    public void Run(CancellationToken ct)
    {
        using var consumer = new ConsumerBuilder<string, string>(new ConsumerConfig
        {
            BootstrapServers = o.BootstrapServers,
            GroupId = GroupId,
            EnableAutoCommit = false,                        // offset đi qua transaction
            IsolationLevel = IsolationLevel.ReadCommitted,   // không đọc bản ghi của transaction đã abort
            AutoOffsetReset = AutoOffsetReset.Earliest,
        }).Build();

        using var producer = new ProducerBuilder<string, string>(new ProducerConfig
        {
            BootstrapServers = o.BootstrapServers,
            TransactionalId = $"{GroupId}-{Environment.GetEnvironmentVariable("POD_NAME")}",   // ổn định qua restart
            EnableIdempotence = true,                        // bắt buộc với transaction (tự bật)
            Partitioner = Partitioner.Murmur2Random,
        }).Build();

        producer.InitTransactions(TimeSpan.FromSeconds(30));  // fence instance cũ cùng transactional.id
        consumer.Subscribe(InputTopic);

        while (!ct.IsCancellationRequested)
        {
            // 1) Gom một lô: tối đa 500 bản ghi hoặc 200 ms
            var batch = new List<ConsumeResult<string, string>>();
            var deadline = DateTime.UtcNow.AddMilliseconds(200);
            while (batch.Count < 500 && DateTime.UtcNow < deadline)
            {
                var r = consumer.Consume(TimeSpan.FromMilliseconds(50));
                if (r is not null) batch.Add(r);
            }
            if (batch.Count == 0) continue;

            try
            {
                // 2) Kết quả + offset trong cùng một transaction
                producer.BeginTransaction();
                foreach (var r in batch)
                {
                    if (PointsCalculator.TryCompute(r.Message.Value, out var awarded))
                        producer.Produce(OutputTopic, new Message<string, string>
                        {
                            Key = awarded.CustomerId,
                            Value = awarded.ToJson(),
                            Headers = new Headers { { "event-id", Encoding.UTF8.GetBytes($"points-{awarded.OrderId}") } },
                        });
                }

                var offsets = batch
                    .GroupBy(r => r.TopicPartition)
                    .Select(g => new TopicPartitionOffset(g.Key, g.Max(r => r.Offset.Value) + 1));   // offset TIẾP THEO
                producer.SendOffsetsToTransaction(offsets, consumer.ConsumerGroupMetadata, TimeSpan.FromSeconds(30));
                producer.CommitTransaction(TimeSpan.FromSeconds(30));
            }
            catch (KafkaTxnRequiresAbortException ex)
            {
                log.LogWarning(ex, "Aborting transaction, rewinding {Count} records", batch.Count);
                producer.AbortTransaction(TimeSpan.FromSeconds(30));
                RewindToCommitted(consumer);                 // đọc lại lô từ offset đã commit
            }
            catch (KafkaException ex) when (ex.Error.IsFatal)
            {
                log.LogCritical(ex, "Fatal producer error (fenced?). Stopping.");
                throw;                                       // để host dừng / restart instance
            }
        }

        consumer.Close();
    }

    private static void RewindToCommitted(IConsumer<string, string> consumer)
    {
        var committed = consumer.Committed(consumer.Assignment, TimeSpan.FromSeconds(10));
        foreach (var tpo in committed)
            consumer.Seek(tpo.Offset == Offset.Unset ? new TopicPartitionOffset(tpo.TopicPartition, Offset.Beginning) : tpo);
    }
}
```

Điểm chính:
- `SendOffsetsToTransaction` thay cho commit offset thông thường: offset chỉ được commit **nếu** transaction commit.
- Dùng `Produce` (không chờ từng bản ghi) trong transaction: `CommitTransaction` sẽ flush và chờ mọi bản ghi.
- Abort phải **tua lại** consumer; nếu không, vòng sau đọc tiếp từ vị trí hiện tại và lô bị abort coi như mất.
- `event-id` của đầu ra được suy ra **tất định** từ đầu vào (`points-{orderId}`), nên nếu đầu vào bị trùng (nguồn ③), consumer phía sau vẫn chống trùng được.

### Java: Kafka client thuần

```java
producerProps.put(ProducerConfig.TRANSACTIONAL_ID_CONFIG, "loyalty-calculator-" + podName);
consumerProps.put(ConsumerConfig.ISOLATION_LEVEL_CONFIG, "read_committed");
consumerProps.put(ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG, false);

producer.initTransactions();
consumer.subscribe(List.of("sales.order-events.v2"));

while (running) {
    ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(200));
    if (records.isEmpty()) continue;

    try {
        producer.beginTransaction();
        for (var r : records) {
            PointsCalculator.compute(r.value()).ifPresent(p ->
                    producer.send(new ProducerRecord<>("loyalty.point-events", p.customerId(), p.toJson())));
        }
        Map<TopicPartition, OffsetAndMetadata> offsets = new HashMap<>();
        for (TopicPartition tp : records.partitions()) {
            var list = records.records(tp);
            offsets.put(tp, new OffsetAndMetadata(list.get(list.size() - 1).offset() + 1));
        }
        producer.sendOffsetsToTransaction(offsets, consumer.groupMetadata());
        producer.commitTransaction();
    } catch (ProducerFencedException | InvalidProducerEpochException | AuthorizationException e) {
        producer.close();                    // fatal: instance khác đã thay thế, dừng
        throw e;
    } catch (KafkaException e) {
        producer.abortTransaction();
        rewindToCommitted(consumer);         // consumer.committed(assignment) → seek
    }
}
```

### Spring Kafka

```yaml
spring:
  kafka:
    producer:
      transaction-id-prefix: loyalty-calculator-${POD_NAME:local}-   # bật transaction cho KafkaTemplate và container
    consumer:
      isolation-level: read_committed
      enable-auto-commit: false
```

```java
@Component
@RequiredArgsConstructor
public class LoyaltyCalculatorListener {
    private final KafkaTemplate<String, String> kafka;

    // Container mở transaction trước khi gọi listener; mọi kafka.send() bên trong thuộc transaction đó;
    // listener trả về bình thường → container gửi offset vào transaction và commit.
    // Listener ném exception → transaction bị abort, error handler quyết định retry/DLT (bài 7).
    @KafkaListener(topics = "sales.order-events.v2", groupId = "loyalty-calculator")
    public void on(ConsumerRecord<String, String> record) {
        PointsCalculator.compute(record.value())
                .ifPresent(p -> kafka.send("loyalty.point-events", p.customerId(), p.toJson()));
    }
}
```

Khi có `transaction-id-prefix`, Spring Boot tạo `KafkaTransactionManager` và gắn vào listener container. Muốn gom nhiều bản ghi vào một transaction thì dùng batch listener ([bài 10](10-spring-kafka.md)).

> Kết hợp `@Transactional` của DB với transaction Kafka trong Spring: không có commit nguyên tử giữa hai bên. Thứ tự commit thường là DB trước rồi Kafka; nếu Kafka thất bại sau khi DB đã commit, bản ghi được xử lý lại, nên phần DB vẫn phải idempotent. Ưu tiên mẫu ở mục 7 hoặc outbox.

### C#: lưu offset trong PostgreSQL cùng transaction

```csharp
// Khi được giao partition: seek tới vị trí lưu trong DB
var consumer = new ConsumerBuilder<string, string>(config)
    .SetPartitionsAssignedHandler((c, partitions) =>
    {
        using var db = dbFactory.CreateDbContext();
        return partitions.Select(tp =>
        {
            var next = db.KafkaOffsets
                .Where(x => x.GroupId == GroupId && x.Topic == tp.Topic && x.Partition == tp.Partition.Value)
                .Select(x => (long?)x.NextOffset).SingleOrDefault();
            return new TopicPartitionOffset(tp, next is null ? Offset.Beginning : new Offset(next.Value));
        });
    })
    .Build();

// Xử lý một bản ghi: kết quả + offset trong một transaction DB
await using var tx = await db.Database.BeginTransactionAsync(ct);
await db.Database.ExecuteSqlAsync($"UPDATE wallets SET points = points + {points} WHERE customer_id = {customerId}", ct);
await db.Database.ExecuteSqlAsync($"""
    INSERT INTO kafka_offsets (group_id, topic, partition, next_offset)
    VALUES ({GroupId}, {r.Topic}, {r.Partition.Value}, {r.Offset.Value + 1})
    ON CONFLICT (group_id, topic, partition) DO UPDATE SET next_offset = EXCLUDED.next_offset
    """, ct);
await tx.CommitAsync(ct);
```

Với cách này, offset trong Kafka không còn là nguồn sự thật (có thể vẫn commit để công cụ đo lag hoạt động, nhưng không dùng khi khởi động).

---

## 🛒 Áp dụng vào bookstore

| Pipeline | Đầu vào → đầu ra | Cách đạt "đúng một lần" |
|---|---|---|
| `loyalty-calculator` | Kafka → Kafka (`order.paid` → `points.awarded`) | **Transaction Kafka** (code ở trên) |
| `loyalty-wallet` | Kafka → PostgreSQL (cộng điểm vào ví) | Lưu offset trong DB cùng transaction (mục 7) |
| `notification-service` | Kafka → email | Consumer idempotent + idempotency key của nhà cung cấp email ([bài 6](06-consumer-groups.md)) |
| `order-service` | API → PostgreSQL → Kafka | Outbox + Debezium ([bài 12](12-outbox-cdc-connect.md)) |
| `analytics` (Kafka Streams) | Kafka → Kafka | `processing.guarantee=exactly_once_v2` ([bài 14](14-kafka-streams.md)) |

Sau khi chuyển `loyalty-calculator` sang transaction và `loyalty-wallet` sang lưu offset trong DB: kill pod ngẫu nhiên 200 lần trong môi trường test (chaos test, [bài 13](13-testing.md)), tổng điểm cộng khớp chính xác với tổng đơn đã thanh toán.

**Cấu hình đi kèm:**
- Mọi consumer đọc `loyalty.point-events` đặt `isolation.level=read_committed`.
- `transaction.timeout.ms` = 30 s (lô tối đa 200 ms nên dư xa); cảnh báo khi consumer `read_committed` bị kẹt ở LSO.
- `transactional.id` = tên service + tên pod (StatefulSet), không sinh ngẫu nhiên mỗi lần khởi động: nếu ngẫu nhiên, instance cũ treo sẽ **không bị fence**.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Nghĩ EOS bao trùm cả DB, email, HTTP | Vẫn trùng ở phần bên ngoài Kafka | EOS chỉ cho Kafka → Kafka; phần còn lại dùng idempotency/outbox |
| Consumer phía sau để `read_uncommitted` | Đọc cả bản ghi của transaction đã abort | `read_committed` (đặt tường minh ở Java) |
| `transactional.id` ngẫu nhiên mỗi lần khởi động | Zombie không bị fence, có thể ghi trùng | ID ổn định theo instance |
| Commit offset bằng consumer thay vì `sendOffsetsToTransaction` | Offset và kết quả không nguyên tử | Offset đi qua transaction |
| Abort mà không tua lại consumer | Lô bị abort coi như đã xử lý → mất | Seek về offset đã commit |
| Một transaction cho mỗi bản ghi | Thông lượng rất thấp | Gom lô theo số lượng/thời gian |
| Transaction mở quá lâu | Consumer `read_committed` bị kẹt ở LSO | Lô ngắn; `transaction.timeout.ms` hợp lý |
| Tiếp tục dùng producer sau `ProducerFenced` | Lỗi liên tục | Lỗi fatal: đóng và dừng instance |
| Tự "đóng gói" transaction DB và Kafka | Ảo tưởng nguyên tử, vẫn có cửa sổ lỗi | Offset trong DB, hoặc outbox |

---

## 💼 Câu hỏi phỏng vấn

**1. Exactly-once trong Kafka nghĩa là gì và gồm những thành phần nào?**
<details><summary>Đáp án</summary>

Là đảm bảo mỗi bản ghi đầu vào ảnh hưởng tới đầu ra đúng một lần trong pipeline đọc từ Kafka, xử lý và ghi vào Kafka. Gồm idempotent producer (chống trùng do retry), transaction (ghi kết quả vào nhiều partition và commit offset đầu vào một cách nguyên tử) và consumer `read_committed` (không thấy bản ghi của transaction chưa commit hoặc đã abort).
</details>

**2. `sendOffsetsToTransaction` dùng để làm gì?**
<details><summary>Đáp án</summary>

Đưa offset đã xử lý của consumer group vào transaction của producer, để offset chỉ được commit khi transaction commit. Nhờ vậy không xảy ra trường hợp kết quả đã ghi nhưng offset chưa commit (gây xử lý lại) hoặc ngược lại. Tham số group metadata giúp coordinator fence consumer đã bị rebalance khỏi partition (KIP-447).
</details>

**3. Zombie fencing là gì?**
<details><summary>Đáp án</summary>

Khi một instance producer bị coi là chết (ví dụ treo GC) và instance mới cùng `transactional.id` khởi động, `initTransactions` tăng epoch. Instance cũ nếu sống lại và gửi với epoch cũ sẽ bị broker từ chối (`ProducerFenced`), nên không thể ghi trùng hay commit transaction cũ. Điều này đòi hỏi `transactional.id` ổn định giữa các lần restart.
</details>

**4. `read_committed` hoạt động thế nào? Last stable offset là gì?**
<details><summary>Đáp án</summary>

Consumer `read_committed` chỉ trả về bản ghi không thuộc transaction hoặc thuộc transaction đã commit; bản ghi của transaction bị abort bị lọc bỏ dù vẫn nằm trong log. LSO là offset đầu tiên thuộc một transaction còn mở; consumer `read_committed` chỉ đọc tới LSO, nên transaction mở lâu sẽ chặn consumer trên partition đó.
</details>

**5. Service đọc Kafka và ghi vào PostgreSQL. Bật transaction của Kafka có giúp exactly-once không?**
<details><summary>Đáp án</summary>

Không, vì DB không tham gia transaction của Kafka. Cách đạt hiệu quả exactly-once: lưu offset trong DB cùng transaction với kết quả và seek theo offset đó khi được giao partition; hoặc consumer idempotent (bảng sự kiện đã xử lý theo `event-id`, upsert, kiểm tra version). Nếu service còn phát sự kiện sau khi ghi DB thì dùng outbox.
</details>

**6. Chi phí của transaction là gì? Làm sao giảm?**
<details><summary>Đáp án</summary>

Thêm độ trễ (vòng tới coordinator, ghi control marker vào mọi partition liên quan), consumer `read_committed` chỉ thấy dữ liệu sau khi commit, transaction mở lâu chặn consumer, và thêm độ phức tạp xử lý lỗi. Giảm bằng cách gom nhiều bản ghi mỗi transaction (theo số lượng hoặc thời gian), giữ transaction ngắn, và chỉ dùng transaction cho pipeline thật sự cần.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Gửi bản ghi trong một transaction rồi abort; đọc topic bằng consumer `read_uncommitted` và `read_committed`, so sánh kết quả và offset.
2. Mở transaction, gửi một bản ghi, không commit trong 30 giây; quan sát consumer `read_committed` bị kẹt và `kafka-consumer-groups --describe`.

**Trung bình**
3. Cài `LoyaltyCalculator` (C# hoặc Java); viết script kill tiến trình ngẫu nhiên trong lúc chạy 10.000 sự kiện đầu vào; đếm số bản ghi đầu ra (với `read_committed`) và chứng minh không trùng. Lặp lại khi tắt transaction.
4. Chạy hai instance cùng `transactional.id`; quan sát instance cũ nhận `ProducerFenced`.

**Nâng cao**
5. Cài mẫu lưu offset trong PostgreSQL cho `loyalty-wallet`; kiểm tra bằng chaos test rằng tổng điểm luôn đúng, kể cả khi rebalance.
6. Đo thông lượng `LoyaltyCalculator` với kích thước lô 1, 10, 100, 500 bản ghi mỗi transaction; vẽ bảng thông lượng và độ trễ đầu-cuối, chọn cấu hình cho bookstore.

---

## 🔗 Tài liệu tham khảo

- [KIP-98: Exactly Once Delivery and Transactional Messaging](https://cwiki.apache.org/confluence/display/KAFKA/KIP-98+-+Exactly+Once+Delivery+and+Transactional+Messaging)
- [KIP-447: Producer scalability for exactly once semantics](https://cwiki.apache.org/confluence/display/KAFKA/KIP-447%3A+Producer+scalability+for+exactly+once+semantics) · [KIP-890: Transactions Server-Side Defense](https://cwiki.apache.org/confluence/display/KAFKA/KIP-890%3A+Transactions+Server-Side+Defense)
- Confluent: [Exactly-once Semantics is Possible: Here's How Apache Kafka Does it](https://www.confluent.io/blog/exactly-once-semantics-are-possible-heres-how-apache-kafka-does-it/) · [Transactions in Apache Kafka](https://www.confluent.io/blog/transactions-apache-kafka/)
- [Confluent.Kafka transactions example](https://github.com/confluentinc/confluent-kafka-dotnet/tree/master/examples/Transactions)
- [Spring for Apache Kafka: Transactions](https://docs.spring.io/spring-kafka/reference/kafka/transactions.html)
- *Kafka: The Definitive Guide*, 2nd ed., chương 8 (Exactly-Once Semantics)
- Liên quan trong repo: [RabbitMQ bài 12: Outbox & Inbox](../09-rabbitmq/12-outbox-inbox.md)
