# Bài 6: Consumer & consumer group ⭐

> Chuyên đề: Kafka · [← Bài trước](05-reliable-producer.md) · [Roadmap](ROADMAP.md) · [Bài sau →](07-error-handling-retry-dlt.md)

> **Bối cảnh:** NotificationService của bookstore gặp ba vấn đề trong cùng một tuần. **Một:** để tăng tốc, consumer đẩy mỗi sự kiện sang `Task.Run` gửi email rồi đọc tiếp; auto commit vẫn bật. Pod bị OOM kill: offset đã được commit cho hàng trăm sự kiện **chưa kịp gửi email**, khách không bao giờ nhận được. **Hai:** cấu hình mặc định lấy tới 500 bản ghi mỗi lần poll, mỗi email mất 1 giây khi SMTP chậm, vượt `max.poll.interval.ms` (5 phút). Consumer bị đá khỏi group, partition được giao cho pod khác, pod này xử lý lại **đúng lô đó** và cũng bị đá: email gửi lặp đi lặp lại, lag tăng mãi. **Ba:** mỗi lần deploy rolling 6 pod, cả group dừng xử lý 6 lần vì rebalance. Bài này giải thích vòng đời consumer, rebalance, commit offset, và cách viết consumer **không mất, chịu được trùng, không bị đá khỏi group**.

## 🎯 Mục tiêu

- Hiểu **poll loop**, heartbeat, và các timeout: `session.timeout.ms`, `max.poll.interval.ms`, `max.poll.records`.
- Hiểu **rebalance**: eager, cooperative, **giao thức consumer mới của Kafka 4** (KIP-848), static membership.
- **Commit offset đúng lúc** để đạt at-least-once; nắm cách làm đúng trong librdkafka (`EnableAutoOffsetStore = false` + `StoreOffset`) và Java client.
- Viết **consumer idempotent** và chịu được sự kiện đến sai thứ tự.
- Mở rộng và xử lý song song mà không phá thứ tự; tắt consumer an toàn.
- Biết **share group** (hàng đợi trên Kafka) là gì.

## 🧰 Chuẩn bị

- Topic `sales.order-events` có nhiều partition ([bài 3](03-topics-partitions-replication.md)); producer ở [bài 5](05-reliable-producer.md).
- PostgreSQL cho phần idempotency (như [RabbitMQ bài 6](../09-rabbitmq/06-reliable-consuming.md)).

---

## 📚 Lý thuyết

### 1. Poll loop và các timeout

```
while (đang chạy) {
    records = poll(timeout)       ← lấy bản ghi (client đã prefetch sẵn ở nền)
    xử lý records                 ← phải xong trước max.poll.interval.ms, nếu không bị coi là "chết"
    commit offset (tùy chiến lược)
}
```

Consumer bị coi là **không còn sống** theo hai cách khác nhau:

| Cơ chế | Cấu hình | Mặc định | Ý nghĩa |
|---|---|---|---|
| Heartbeat (thread nền) | `session.timeout.ms` | 45 s | Không gửi heartbeat trong khoảng này → tiến trình chết/mất mạng |
| Khoảng cách giữa hai lần poll | `max.poll.interval.ms` | 300 s | Không gọi `poll` (C#: `Consume`) trong khoảng này → xử lý bị **treo hoặc quá chậm** |

Vi phạm một trong hai, consumer bị loại khỏi group, partition của nó được giao cho thành viên khác, và **offset chưa commit sẽ được xử lý lại**.

Các cấu hình lấy dữ liệu:

| Cấu hình | Mặc định | Ghi chú |
|---|---|---|
| `max.poll.records` (Java) | 500 | Số bản ghi tối đa mỗi lần `poll`. Giảm khi mỗi bản ghi xử lý lâu |
| `fetch.min.bytes` / `fetch.max.wait.ms` | 1 byte / 500 ms | Broker chờ đủ dữ liệu hoặc hết thời gian mới trả: tăng để giảm số request |
| `max.partition.fetch.bytes` | 1 MB | Dữ liệu tối đa mỗi partition mỗi lần fetch |
| `auto.offset.reset` | `latest` | Group chưa có offset bắt đầu từ đâu ([bài 4](04-storage-retention-compaction.md), mục 4) |

> Confluent.Kafka: `Consume()` trả về **một** bản ghi mỗi lần gọi, từ hàng đợi nội bộ mà librdkafka đã fetch sẵn ở nền. `max.poll.interval.ms` vẫn áp dụng: khoảng cách giữa hai lần gọi `Consume` không được vượt quá giá trị này.

Quy tắc ước lượng: `max.poll.records × thời gian xử lý tệ nhất một bản ghi < max.poll.interval.ms`, chừa dư. Sự cố hai trong Bối cảnh: 500 × 1 s = 500 s > 300 s.

### 2. Group coordinator và rebalance

Mỗi group có một broker làm **group coordinator**. Rebalance xảy ra khi:
- Consumer vào group (deploy, scale out) hoặc rời group (tắt, crash, vi phạm timeout).
- Số partition của topic thay đổi, hoặc consumer subscribe theo pattern và có topic mới khớp.

Các giao thức:

| Giao thức | Hoạt động | Ảnh hưởng |
|---|---|---|
| **Classic, eager** (`range`, `roundrobin`) | Mọi consumer **thu hồi toàn bộ** partition, rồi được chia lại từ đầu | "Stop the world": cả group ngừng xử lý trong lúc rebalance |
| **Classic, cooperative** (`cooperative-sticky`) | Chỉ những partition **cần chuyển** mới bị thu hồi, qua vài vòng | Các partition khác vẫn xử lý bình thường |
| **Consumer protocol mới** (KIP-848, `group.protocol=consumer`) | Broker tính toán phân công; thay đổi tăng dần cho từng thành viên, không còn rào chắn đồng bộ toàn group | Rebalance nhanh và ít gián đoạn hơn; **GA từ Kafka 4.0** cho Java client |

Khuyến nghị:
- Java client trên Kafka 4.x: bật `group.protocol=consumer`.
- Confluent.Kafka: librdkafka hỗ trợ giao thức mới ở các bản 2.x gần đây; nếu phiên bản của bạn chưa hỗ trợ ổn định thì dùng `PartitionAssignmentStrategy = CooperativeSticky`. Kiểm tra release notes của librdkafka.
- **Không trộn** chiến lược eager và cooperative trong cùng một group.

**Static membership** (`group.instance.id`): consumer khai báo một ID cố định (ví dụ tên pod của StatefulSet). Khi restart trong khoảng `session.timeout.ms`, nó **lấy lại đúng partition cũ mà không gây rebalance**. Hữu ích cho rolling deploy (sự cố ba). Đánh đổi: consumer chết thật thì partition của nó chờ hết `session.timeout.ms` mới được giao lại.

### 3. Offset commit: commit cái gì, lúc nào?

**Offset đã commit = offset của bản ghi TIẾP THEO cần đọc** (bản ghi cuối đã xử lý + 1).

```
partition 3:  ... [41][42][43][44][45][46] ...
                       đã xử lý xong 42, 43
                       → commit offset 44  (không phải 43)
```

| Thời điểm commit | Kết quả khi consumer chết giữa chừng | Mức đảm bảo |
|---|---|---|
| **Trước** khi xử lý | Bản ghi đã commit nhưng chưa xử lý → **mất** | At-most-once |
| **Sau** khi xử lý xong | Bản ghi đã xử lý nhưng chưa commit → **xử lý lại** | **At-least-once** (chuẩn) |
| Trong cùng transaction với kết quả | Không mất, không trùng (trong phạm vi Kafka) | Exactly-once ([bài 8](08-exactly-once-transactions.md)) |

Lưu ý: offset được commit **theo partition**, và commit offset N nghĩa là "mọi thứ trước N đã xong". Không thể commit "bản ghi 45 xong nhưng 44 chưa". Đây là lý do xử lý song song **không theo thứ tự** trong một partition rất dễ làm mất dữ liệu (sự cố một).

### 4. Auto commit: an toàn khi nào?

**Java client** (`enable.auto.commit=true`, mỗi `auto.commit.interval.ms` = 5 s): commit được thực hiện **bên trong `poll()`**, với offset của các bản ghi mà lần `poll` **trước** đã trả về. Nếu bạn xử lý **đồng bộ, xong hết** các bản ghi trước khi gọi `poll` lần sau thì auto commit cho at-least-once. Nếu bạn đẩy bản ghi sang thread khác rồi `poll` tiếp, auto commit sẽ commit những bản ghi chưa xử lý xong → mất.

**librdkafka / Confluent.Kafka**: auto commit chạy ở **thread nền** mỗi 5 s, commit các offset đã được **"store"**. Mặc định `enable.auto.offset.store=true`: offset được store **ngay khi `Consume()` trả bản ghi cho bạn**, tức là **trước khi bạn xử lý**. Kết quả: auto commit mặc định của C# có thể commit bản ghi đang xử lý dở.

Cách đúng và phổ biến nhất ở C#:

```csharp
EnableAutoCommit = true,          // thread nền commit định kỳ...
EnableAutoOffsetStore = false,    // ...nhưng chỉ những offset bạn đã StoreOffset sau khi xử lý xong
// sau khi xử lý xong bản ghi: consumer.StoreOffset(result);
```

Cách này cho at-least-once mà không phải gọi `Commit()` đồng bộ (tốn một lượt mạng) cho từng bản ghi.

| Cách commit | Ưu | Nhược |
|---|---|---|
| Auto commit + store sau xử lý (C#) | Đơn giản, hiệu năng tốt | Khi crash, xử lý lại tối đa ~5 s dữ liệu |
| `commitSync` sau mỗi lô (Java) | Rõ ràng, chắc chắn | Thêm độ trễ mỗi lô |
| `commitAsync` thường xuyên + `commitSync` khi tắt/thu hồi partition | Hiệu năng tốt, vẫn chắc chắn lúc quan trọng | Phức tạp hơn một chút |
| Commit sau **mỗi** bản ghi bằng `Commit()`/`commitSync` | Ít xử lý lại nhất | Chậm |

### 5. Rebalance listener

Khi partition bị thu hồi, phải **commit những gì đã xử lý** trước khi mất partition, nếu không consumer mới sẽ xử lý lại.

| Sự kiện | Java (`ConsumerRebalanceListener`) | C# (`ConsumerBuilder`) |
|---|---|---|
| Được giao partition | `onPartitionsAssigned` | `SetPartitionsAssignedHandler` |
| Bị thu hồi (còn kịp commit) | `onPartitionsRevoked` | `SetPartitionsRevokedHandler` |
| Bị mất (đã quá timeout, partition có thể đã thuộc người khác) | `onPartitionsLost` | `SetPartitionsLostHandler` |

Trong "revoked": commit offset đã xử lý, giải phóng tài nguyên theo partition (cache, batch đang gom). Trong "lost": **không** commit (có thể ghi đè tiến độ của consumer mới), chỉ dọn dẹp. Với librdkafka khi bật auto commit, offset đã store được commit tự động trước khi partition bị thu hồi.

### 6. Consumer idempotent và chịu được sai thứ tự

At-least-once nghĩa là **sẽ có trùng**: sau crash, sau rebalance, sau khi producer/outbox gửi lại ([bài 5](05-reliable-producer.md), mục 4). Consumer phải cho kết quả đúng dù nhận một sự kiện nhiều lần.

| Kỹ thuật | Cách làm | Hợp với |
|---|---|---|
| **Bảng sự kiện đã xử lý** | `INSERT INTO processed_events (consumer_group, event_id) ... ON CONFLICT DO NOTHING` trong **cùng transaction** với nghiệp vụ; 0 dòng → bỏ qua | Mọi trường hợp có DB |
| Thao tác tự nhiên idempotent | `UPSERT` theo khóa, `SET status = 'PAID'` thay vì `count = count + 1` | Cập nhật trạng thái |
| Kiểm tra phiên bản | Sự kiện mang `version`/`sequence` của thực thể; bỏ qua nếu ≤ phiên bản đã áp dụng | Đồng bộ trạng thái, read model |
| Khóa idempotency ở hệ thống ngoài | Gửi `event-id` làm idempotency key cho cổng thanh toán, dịch vụ email | Tác dụng phụ bên ngoài |

Dùng `event-id` (do producer đặt, ổn định) làm khóa chống trùng, **không** dùng `(partition, offset)`: cùng một sự kiện được gửi lại sẽ có offset khác.

Sai thứ tự vẫn có thể xảy ra: giữa các topic khác nhau (đơn hàng và thanh toán), sau khi tăng partition ([bài 3](03-topics-partitions-replication.md)), hoặc khi retry qua retry topic ([bài 7](07-error-handling-retry-dlt.md)). Dùng **state machine** cho thực thể (như [RabbitMQ bài 17](../09-rabbitmq/17-case-study-bookstore.md)) hoặc kiểm tra phiên bản.

### 7. Song song hóa và thứ tự

| Cách | Thứ tự | Ghi chú |
|---|---|---|
| Thêm instance consumer (tới số partition) | Giữ theo partition | Cách chuẩn; mỗi instance một consumer, một thread poll |
| Nhiều consumer trong một process (mỗi consumer một thread) | Giữ theo partition | Spring Kafka `concurrency`; C#: nhiều `BackgroundService`/vòng lặp |
| Một consumer, xử lý **song song theo partition** (mỗi partition một worker) | Giữ theo partition | Phải commit theo từng partition khi worker xong |
| Một consumer, xử lý **song song theo key** | Giữ theo key | Song song vượt số partition; Confluent Parallel Consumer (Java) làm sẵn |
| Song song không kiểm soát (`Task.Run` từng bản ghi) | **Mất thứ tự**, commit sai | Tránh (sự cố một) |

Khi xử lý chậm hơn tốc độ đọc, dùng **`pause`/`resume`** partition để ngừng fetch mà vẫn gọi `poll` (giữ consumer sống trong group), thay vì để bộ đệm phình to hoặc vượt `max.poll.interval.ms`.

### 8. Tắt consumer an toàn

1. Dừng nhận việc mới (thoát vòng lặp: `CancellationToken` ở C#, `wakeup()` ở Java).
2. Hoàn tất bản ghi đang xử lý.
3. Commit offset cuối (`commitSync` / auto commit của offset đã store).
4. `Close()`: rời group **ngay** (không bắt group chờ hết `session.timeout.ms`), kích hoạt rebalance cho phần còn lại.

Không gọi `Close()` → group chờ tới 45 s mới nhận ra consumer đã đi, partition của nó đứng yên trong thời gian đó.

### 9. Share group: hàng đợi trên Kafka

Kafka 4.x đưa vào **share group** (KIP-932, "Queues for Kafka"): nhiều consumer cùng đọc **một partition**, mỗi bản ghi được **ack riêng lẻ** (accept / release / reject), có đếm số lần giao và khóa thời gian xử lý, giống hàng đợi của RabbitMQ:

| | Consumer group | Share group |
|---|---|---|
| Phân công | Mỗi partition một consumer | Nhiều consumer cùng một partition |
| Song song tối đa | Số partition | Không giới hạn bởi partition |
| Ack | Offset theo partition | Từng bản ghi |
| Thứ tự | Theo partition | Không đảm bảo |
| Hợp với | Luồng sự kiện cần thứ tự | Task queue (gửi email, xử lý ảnh) |

Tính năng này được hoàn thiện dần qua các bản 4.x (early access ở 4.0); kiểm tra trạng thái và hỗ trợ của client (Java, librdkafka) trước khi dùng cho production. Bookstore vẫn dùng RabbitMQ cho task queue ([RabbitMQ bài 8](../09-rabbitmq/08-messaging-patterns.md)).

> ☕ **So với RabbitMQ:** RabbitMQ ack **từng message**, broker tự giao lại message chưa ack; prefetch giới hạn số message đang xử lý. Kafka commit **một vị trí** theo partition; muốn song song hơn phải có thêm partition (hoặc share group). Đổi lại, Kafka giữ thứ tự theo key và cho đọc lại.

---

## 💻 Code

### C#: consumer trong `BackgroundService`

```csharp
public sealed class OrderEventsConsumer(
    IOptions<KafkaOptions> options,
    IServiceScopeFactory scopes,
    ILogger<OrderEventsConsumer> log) : BackgroundService
{
    private const string Topic = "sales.order-events.v2";
    private const string GroupId = "notification-service";

    protected override Task ExecuteAsync(CancellationToken stoppingToken) =>
        // Consume() là lời gọi chặn: chạy trên thread riêng để không giữ thread của host
        Task.Factory.StartNew(() => RunAsync(stoppingToken), stoppingToken,
            TaskCreationOptions.LongRunning, TaskScheduler.Default).Unwrap();

    private async Task RunAsync(CancellationToken ct)
    {
        var config = new ConsumerConfig
        {
            BootstrapServers = options.Value.BootstrapServers,
            GroupId = GroupId,
            ClientId = $"{GroupId}-{Environment.MachineName}",
            GroupInstanceId = Environment.GetEnvironmentVariable("POD_NAME"),   // static membership (tùy chọn)
            AutoOffsetReset = AutoOffsetReset.Earliest,
            EnableAutoCommit = true,
            EnableAutoOffsetStore = false,                                     // chỉ commit những gì đã xử lý xong
            PartitionAssignmentStrategy = PartitionAssignmentStrategy.CooperativeSticky,
            MaxPollIntervalMs = 300_000,
            SessionTimeoutMs = 45_000,
        };

        using var consumer = new ConsumerBuilder<string, string>(config)
            .SetPartitionsAssignedHandler((_, parts) => log.LogInformation("Assigned: {P}", string.Join(",", parts)))
            .SetPartitionsRevokedHandler((_, parts) => log.LogInformation("Revoked: {P}", string.Join(",", parts)))
            .SetPartitionsLostHandler((_, parts) => log.LogWarning("Lost: {P}", string.Join(",", parts)))
            .SetErrorHandler((_, e) => log.LogWarning("Kafka error {Code}: {Reason}", e.Code, e.Reason))
            .Build();

        consumer.Subscribe(Topic);
        try
        {
            while (!ct.IsCancellationRequested)
            {
                var result = consumer.Consume(ct);
                if (result is null) continue;

                await HandleAsync(result, ct);       // lỗi: xem bài 7 (retry topic / DLT)
                consumer.StoreOffset(result);        // lưu offset+1; thread nền sẽ commit
            }
        }
        catch (OperationCanceledException) { /* đang tắt */ }
        finally
        {
            consumer.Close();                        // commit offset đã store, rời group ngay
        }
    }

    private async Task HandleAsync(ConsumeResult<string, string> r, CancellationToken ct)
    {
        var eventId = Encoding.UTF8.GetString(r.Message.Headers.GetLastBytes("event-id"));
        await using var scope = scopes.CreateAsyncScope();
        var db = scope.ServiceProvider.GetRequiredService<NotificationDb>();
        var email = scope.ServiceProvider.GetRequiredService<IEmailSender>();

        await using var tx = await db.Database.BeginTransactionAsync(ct);
        var inserted = await db.Database.ExecuteSqlAsync($"""
            INSERT INTO processed_events (consumer_group, event_id, processed_at)
            VALUES ({GroupId}, {eventId}, now())
            ON CONFLICT DO NOTHING
            """, ct);
        if (inserted == 0) return;                   // đã xử lý: bỏ qua (vẫn StoreOffset ở trên)

        var evt = OrderEvent.Parse(r.Message.Value);
        await email.SendAsync(evt.ToEmail(), idempotencyKey: eventId, ct);   // khóa idempotency phía nhà cung cấp
        await tx.CommitAsync(ct);
    }
}
```

Điểm chính:
- Xử lý **tuần tự** trong vòng lặp: thứ tự theo partition được giữ, `StoreOffset` chỉ chạy sau khi xử lý xong.
- Xử lý lâu (gửi email ~1 s): đặt `MaxPollIntervalMs` theo ước lượng ở mục 1; nếu cần thông lượng cao hơn thì thêm partition/instance, hoặc xử lý song song theo partition.
- Sau `Close()`, đối tượng consumer không dùng lại được. Hàm `ExecuteAsync` kết thúc khi host dừng.

### Java: poll loop với commit thủ công và rebalance listener

```java
public class OrderEventsConsumer implements Runnable {
    private final KafkaConsumer<String, String> consumer;
    private final Map<TopicPartition, OffsetAndMetadata> processed = new HashMap<>();
    private final NotificationHandler handler;

    public OrderEventsConsumer(Properties props, NotificationHandler handler) {
        props.put(ConsumerConfig.GROUP_ID_CONFIG, "notification-service");
        props.put(ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG, false);
        props.put(ConsumerConfig.AUTO_OFFSET_RESET_CONFIG, "earliest");
        props.put(ConsumerConfig.GROUP_PROTOCOL_CONFIG, "consumer");   // giao thức mới KIP-848 (Kafka 4.x)
        props.put(ConsumerConfig.MAX_POLL_RECORDS_CONFIG, 50);         // mỗi bản ghi ~1 s → 50 s/lô, dư xa 300 s
        this.consumer = new KafkaConsumer<>(props);
        this.handler = handler;
    }

    @Override
    public void run() {
        consumer.subscribe(List.of("sales.order-events.v2"), new ConsumerRebalanceListener() {
            @Override public void onPartitionsRevoked(Collection<TopicPartition> partitions) {
                commitProcessed();                                     // còn kịp: commit những gì đã xong
            }
            @Override public void onPartitionsAssigned(Collection<TopicPartition> partitions) { }
            @Override public void onPartitionsLost(Collection<TopicPartition> partitions) {
                partitions.forEach(processed::remove);                 // KHÔNG commit: partition có thể đã thuộc người khác
            }
        });

        try {
            while (true) {
                ConsumerRecords<String, String> records = consumer.poll(Duration.ofMillis(500));
                for (ConsumerRecord<String, String> r : records) {
                    handler.handle(r);                                 // idempotent: bảng processed_events
                    processed.put(new TopicPartition(r.topic(), r.partition()), new OffsetAndMetadata(r.offset() + 1));
                }
                if (!records.isEmpty()) consumer.commitAsync(Map.copyOf(processed), null);
            }
        } catch (WakeupException e) {
            // đang tắt
        } finally {
            try { commitProcessed(); } finally { consumer.close(); }
        }
    }

    private void commitProcessed() {
        if (!processed.isEmpty()) consumer.commitSync(Map.copyOf(processed));
    }

    public void shutdown() { consumer.wakeup(); }                      // gọi từ thread khác
}
```

> Khi dùng `group.protocol=consumer`, phân công partition do broker quyết định; cấu hình `partition.assignment.strategy` phía client không còn tác dụng (có thể chọn assignor phía server bằng `group.remote.assignor`).

### Spring Kafka (xem trước, chi tiết ở bài 10)

```yaml
spring:
  kafka:
    consumer:
      group-id: notification-service
      auto-offset-reset: earliest
      enable-auto-commit: false
      max-poll-records: 50
      properties:
        group.protocol: consumer
    listener:
      ack-mode: record          # commit sau mỗi bản ghi xử lý xong (mặc định: batch, sau mỗi lô poll)
      concurrency: 3            # 3 consumer (3 thread) trong mỗi instance
```

```java
@KafkaListener(topics = "sales.order-events.v2", groupId = "notification-service")
public void on(ConsumerRecord<String, String> record) {
    handler.handle(record);     // ném exception → error handler (bài 7); không ném → offset được commit
}
```

Spring Kafka lo poll loop, commit sau khi listener trả về, rebalance listener và tắt an toàn.

---

## 🛒 Áp dụng vào bookstore

**Sửa sự cố một (mất email):** bỏ `Task.Run`; xử lý tuần tự trong vòng lặp, `EnableAutoOffsetStore = false` + `StoreOffset` sau khi gửi xong. Muốn nhanh hơn thì tăng từ 6 lên 24 partition (đợt chuyển sang `.v2`, [bài 3](03-topics-partitions-replication.md)) và chạy tới 24 instance.

**Sửa sự cố hai (bị đá khỏi group, gửi email lặp):**
- Java: `max.poll.records = 50`. C#: mỗi lần chỉ xử lý một bản ghi nên vấn đề nằm ở thời gian xử lý tệ nhất: đặt timeout cho lời gọi SMTP (10 s), `MaxPollIntervalMs` = 300 s là đủ.
- Bảng `processed_events` + idempotency key gửi cho nhà cung cấp email: xử lý lại không gửi email trùng.
- Cảnh báo khi consumer rebalance nhiều lần trong 10 phút ([bài 16](16-operations-security.md)).

**Sửa sự cố ba (rebalance mỗi lần deploy):**
- Java: `group.protocol=consumer`; C#: `CooperativeSticky`.
- Chạy consumer dưới dạng StatefulSet với `group.instance.id = tên pod` (static membership), `session.timeout.ms` = 60 s, lớn hơn thời gian restart một pod.
- Gọi `Close()` khi tắt; `terminationGracePeriodSeconds` của pod đủ để xử lý xong bản ghi đang dở.

**Bảng cấu hình consumer chuẩn của bookstore:**

| Cấu hình | Giá trị | Lý do |
|---|---|---|
| Commit | Sau khi xử lý (C#: store + auto commit; Java/Spring: `ack-mode: record` hoặc `batch`) | At-least-once |
| `auto.offset.reset` | `earliest` cho group mới; `none` cho consumer thanh toán | Không bỏ qua dữ liệu âm thầm |
| Giao thức | `consumer` (Java), `cooperative-sticky` (C#) | Giảm gián đoạn khi rebalance |
| `max.poll.records` | Theo thời gian xử lý (mục 1) | Không vượt `max.poll.interval.ms` |
| Idempotency | `processed_events (consumer_group, event_id)` | Chịu được trùng |

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Đẩy bản ghi sang thread khác rồi để auto commit | Commit bản ghi chưa xử lý → mất khi crash | Xử lý xong mới commit/store; song song có kiểm soát |
| C#: auto commit với `EnableAutoOffsetStore` mặc định | Như trên | `EnableAutoOffsetStore = false` + `StoreOffset` sau xử lý |
| Commit `offset` thay vì `offset + 1` (Java thủ công) | Bản ghi cuối bị xử lý lại mỗi lần khởi động | Commit offset tiếp theo cần đọc |
| Xử lý một lô lâu hơn `max.poll.interval.ms` | Bị đá khỏi group, lô bị xử lý lại liên tục | Giảm `max.poll.records`, timeout cho phụ thuộc, `pause/resume` |
| Không idempotent | Trùng email, trừ tiền hai lần | Bảng sự kiện đã xử lý, upsert, idempotency key |
| Dùng `(partition, offset)` làm khóa chống trùng | Không chặn được sự kiện gửi lại | `event-id` ổn định |
| Commit trong `onPartitionsLost` | Ghi đè tiến độ của consumer mới | Chỉ commit trong "revoked" |
| Không `Close()` khi tắt | Partition đứng yên tới hết session timeout | `Close()` trong `finally` |
| Eager rebalance + rolling deploy | Group dừng nhiều lần mỗi đợt deploy | Cooperative / giao thức mới + static membership |
| Nhiều consumer hơn partition để "tăng tốc" | Consumer thừa không làm gì | Tăng partition (có kế hoạch) hoặc xử lý song song theo key |

---

## 💼 Câu hỏi phỏng vấn

**1. `session.timeout.ms` và `max.poll.interval.ms` khác nhau thế nào?**
<details><summary>Đáp án</summary>

`session.timeout.ms` dựa trên heartbeat do thread nền gửi, phát hiện tiến trình chết hoặc mất mạng. `max.poll.interval.ms` giới hạn khoảng thời gian giữa hai lần `poll`, phát hiện consumer còn sống nhưng xử lý bị treo hoặc quá chậm. Vi phạm cái nào consumer cũng bị loại khỏi group và partition bị giao lại.
</details>

**2. Làm sao đạt at-least-once ở consumer? Vì sao vẫn có thể trùng?**
<details><summary>Đáp án</summary>

Chỉ commit offset sau khi xử lý xong bản ghi (Java: auto commit với xử lý đồng bộ trong vòng lặp, hoặc commit thủ công sau lô; C#: `EnableAutoOffsetStore=false` và `StoreOffset` sau xử lý). Trùng xảy ra khi consumer chết hoặc bị thu hồi partition sau khi xử lý nhưng trước khi commit, hoặc khi producer/outbox gửi lại sự kiện. Do đó consumer phải idempotent.
</details>

**3. Auto commit của Confluent.Kafka có rủi ro gì?**
<details><summary>Đáp án</summary>

Mặc định `enable.auto.offset.store=true`: offset được store ngay khi `Consume()` trả bản ghi, và thread nền commit định kỳ các offset đã store. Nếu ứng dụng crash khi đang xử lý, offset của bản ghi đó có thể đã được commit, nên bản ghi bị mất. Cách đúng: tắt auto offset store và gọi `StoreOffset` sau khi xử lý xong.
</details>

**4. So sánh eager rebalance, cooperative rebalance và giao thức consumer mới của Kafka 4.**
<details><summary>Đáp án</summary>

Eager: mọi consumer thu hồi toàn bộ partition rồi chia lại, cả group dừng. Cooperative (incremental): chỉ partition cần chuyển mới bị thu hồi, qua nhiều vòng, phần còn lại tiếp tục xử lý. Giao thức mới (KIP-848, GA ở Kafka 4.0): broker tính phân công, thay đổi được áp dụng tăng dần cho từng consumer mà không cần rào chắn đồng bộ toàn group, nên rebalance nhanh và ít ảnh hưởng hơn.
</details>

**5. Static membership là gì? Khi nào dùng?**
<details><summary>Đáp án</summary>

Consumer khai báo `group.instance.id` cố định. Khi restart trong khoảng `session.timeout.ms`, nó lấy lại đúng partition cũ mà không gây rebalance. Hợp với rolling deploy, restart thường xuyên, StatefulSet. Đánh đổi: nếu consumer chết hẳn thì partition của nó chờ hết session timeout mới được giao cho người khác.
</details>

**6. Làm sao xử lý song song nhiều hơn số partition mà vẫn giữ thứ tự theo key?**
<details><summary>Đáp án</summary>

Trong một consumer, phân bản ghi vào các hàng đợi theo key (hash key → worker), mỗi worker xử lý tuần tự; theo dõi offset đã hoàn thành liên tục cho từng partition và chỉ commit tới offset mà mọi bản ghi trước nó đã xong. Dùng `pause/resume` để giới hạn số bản ghi đang xử lý. Thư viện Confluent Parallel Consumer (Java) làm sẵn việc này. Hoặc dùng share group nếu không cần thứ tự.
</details>

**7. Share group khác consumer group thế nào?**
<details><summary>Đáp án</summary>

Trong share group, nhiều consumer có thể đọc cùng một partition; từng bản ghi được ack riêng (chấp nhận, trả lại, từ chối), có đếm số lần giao và khóa thời gian xử lý, giống hàng đợi. Song song không bị giới hạn bởi số partition nhưng không đảm bảo thứ tự. Consumer group giao mỗi partition cho một consumer và commit offset theo partition, giữ thứ tự. Share group là tính năng mới của Kafka 4.x.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Chạy 3 instance consumer C# cùng group trên topic 6 partition; dừng và bật lại một instance, ghi lại log assigned/revoked với `range` và với `cooperative-sticky`.
2. Tái hiện sự cố một: consumer C# dùng `Task.Run` + auto commit mặc định; kill tiến trình giữa chừng và đếm số bản ghi bị mất. Sửa bằng `EnableAutoOffsetStore = false` và kiểm chứng lại.

**Trung bình**
3. Tái hiện sự cố hai: Java consumer với `max.poll.records=500`, mỗi bản ghi `Thread.sleep(1000)`; quan sát log rời group và lô bị xử lý lại; sửa bằng `max.poll.records` phù hợp.
4. Cài bảng `processed_events` và chứng minh rằng reset offset của group về 1 giờ trước không tạo tác dụng phụ trùng lặp.

**Nâng cao**
5. So sánh thời gian gián đoạn xử lý khi rolling restart 6 consumer với: eager, cooperative-sticky, giao thức `consumer` (KIP-848), và static membership.
6. Viết consumer (C# hoặc Java) xử lý song song theo key với tối đa N bản ghi đang xử lý, commit đúng offset liên tục cho từng partition, dùng `pause/resume` khi đầy; viết test chứng minh không mất và không đảo thứ tự theo key.

---

## 🔗 Tài liệu tham khảo

- [Kafka Documentation: Consumer configs](https://kafka.apache.org/documentation/#consumerconfigs) · [KafkaConsumer Javadoc (offsets, rebalance, threading)](https://kafka.apache.org/documentation/#consumerapi)
- [KIP-848: The Next Generation of the Consumer Rebalance Protocol](https://cwiki.apache.org/confluence/display/KAFKA/KIP-848%3A+The+Next+Generation+of+the+Consumer+Rebalance+Protocol)
- [KIP-429: Kafka Consumer Incremental Rebalance Protocol](https://cwiki.apache.org/confluence/display/KAFKA/KIP-429%3A+Kafka+Consumer+Incremental+Rebalance+Protocol) · [KIP-345: Static membership](https://cwiki.apache.org/confluence/display/KAFKA/KIP-345%3A+Introduce+static+membership+protocol+to+reduce+consumer+rebalances)
- [KIP-932: Queues for Kafka](https://cwiki.apache.org/confluence/display/KAFKA/KIP-932%3A+Queues+for+Kafka)
- [Confluent.Kafka: committing offsets (StoreOffset)](https://docs.confluent.io/kafka-clients/dotnet/current/overview.html) · [librdkafka CONFIGURATION.md](https://github.com/confluentinc/librdkafka/blob/master/CONFIGURATION.md)
- [Confluent Parallel Consumer](https://github.com/confluentinc/parallel-consumer)
- *Kafka: The Definitive Guide*, 2nd ed., chương 4 (Kafka Consumers)
- Liên quan trong repo: [RabbitMQ bài 6: Consumer tin cậy](../09-rabbitmq/06-reliable-consuming.md) · [ASP.NET Core bài 11: Background jobs](../08-aspnet-core/11-background-messaging.md)
