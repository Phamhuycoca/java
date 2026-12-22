# Bài 9: Pub/Sub & Streams ⭐

> Chuyên đề: Redis · [← Bài trước](08-distributed-locks.md) · [Roadmap](ROADMAP.md) · [Bài sau →](10-special-structures.md)

> **Bối cảnh:** Khi admin sửa giá, bookstore phát một tin qua Redis Pub/Sub để mọi pod xóa cache trong bộ nhớ. Chạy tốt. Thấy tiện, một người dùng luôn Pub/Sub để báo "đơn đã thanh toán" cho service xuất hóa đơn. Mỗi lần service đó deploy, khoảng 20 giây không ai lắng nghe, và mọi tin trong 20 giây ấy **biến mất không dấu vết**. Cuối tháng, kế toán thiếu 212 hóa đơn. Team chuyển sang Redis Streams và hết mất tin, cho tới khi một message có dữ liệu hỏng: consumer lỗi, message nằm lại trong danh sách chờ, không ai xử lý lại nó, và cũng không ai biết. Hai công cụ, hai lời hứa rất khác nhau. Bài này nói rõ mỗi bên hứa gì, và phần nào vẫn là việc của bạn.

## 🎯 Mục tiêu

- Biết chính xác khi nào **Pub/Sub mất tin**, và vì thế nên dùng nó cho việc gì.
- Hiểu **stream**: ID, consumer group, danh sách chờ (PEL), ack.
- Viết consumer có **nhận lại message kẹt**, giới hạn số lần thử, và nơi chứa message hỏng.
- Giữ stream **không phình mãi**, và hiểu cái giá của việc cắt.
- Dùng các lệnh mới giúp code gọn đi (`XREADGROUP … CLAIM`, `XACKDEL`, `XNACK`).
- Chọn giữa Redis Streams, RabbitMQ và Kafka.

## 🧰 Chuẩn bị

- [Bài 1](01-redis-fundamentals.md) tới [bài 6](06-pipeline-transaction-lua.md). Khái niệm at-least-once và idempotency: [RabbitMQ bài 6](../09-rabbitmq/06-reliable-consuming.md).

---

## 📚 Phần A: Pub/Sub

### 1. Loa phóng thanh

```
> SUBSCRIBE catalog:changed            ở mỗi pod
> PUBLISH catalog:changed book:7       → 6      số client đã nhận
```

Redis chuyển tin tới những ai **đang nghe đúng lúc đó**, rồi quên ngay. Không lưu, không ack, không gửi lại.

| Tin bị mất khi | |
|---|---|
| Không ai đang nghe | `PUBLISH` trả về 0 |
| Client đang nối lại sau khi rớt mạng | Mất mọi tin trong khoảng đó, và **không ai báo** cho client |
| Client đọc chậm | Bộ đệm đầy, Redis **ngắt kết nối** client |

Vì vậy Pub/Sub chỉ hợp với tin mà **mất cũng không sao**, vì có cơ chế khác bù lại:

| Hợp | Không hợp |
|---|---|
| Xóa cache cục bộ (vẫn còn TTL đỡ phía sau) | Đơn hàng, thanh toán, hóa đơn |
| "Có dữ liệu mới, hãy tải lại" | Bản thân dữ liệu đó |
| Đang gõ…, số người đang xem | Lịch sử trò chuyện |
| Đẩy tin qua WebSocket giữa các pod | Thông báo người dùng phải nhận được |

Trong Cluster, tin `PUBLISH` thường được phát tới **mọi** node. Lưu lượng lớn thì dùng bản chia theo slot: `SSUBSCRIBE`, `SPUBLISH` (từ Redis 7).

### 2. Keyspace notification: đừng dựa vào nó

Redis có thể báo khi một key hết hạn, và nhiều người dùng nó làm bộ hẹn giờ: "key hết hạn thì hủy đơn". Hai vấn đề:
- Thông báo đi qua Pub/Sub, nên có thể mất.
- Nó phát ra lúc key **thật sự bị xóa**, không phải lúc hết hạn; có thể trễ đáng kể ([bài 4](04-keys-ttl-memory.md), mục 2).

Hẹn giờ thì dùng sorted set theo thời gian ([bài 3](03-data-structures.md)) và một job quét.

---

## 📚 Phần B: Streams

### 3. Một cuốn sổ có đánh số

```
> XADD orders:paid MAXLEN ~ 100000 * orderId 1001 amount 350000
"1766380000123-0"                                      ID: mili giây - số thứ tự
> XRANGE orders:paid - + COUNT 10                      đọc lại từ đầu bất cứ lúc nào
> XLEN orders:paid
```

Message nằm lại trong stream sau khi đọc, giống Kafka. Mỗi message là một nhóm field–value. Dấu `*` để Redis tự cấp ID tăng dần.

### 4. Consumer group

```
> XGROUP CREATE orders:paid invoicing 0 MKSTREAM       0: từ đầu · $: chỉ tin mới
> XREADGROUP GROUP invoicing pod-1 COUNT 10 BLOCK 2000 STREAMS orders:paid >
> XACK orders:paid invoicing 1766380000123-0
```

```
stream:   [1] [2] [3] [4] [5] [6] …
                       ▲ last-delivered-id của group "invoicing"

PEL (đã giao, chưa ack):
   [2] → pod-1, giao 1 lần, 3 giây trước
   [4] → pod-3, giao 4 lần, 90 giây trước      ← pod-3 chết, hoặc message có vấn đề
```

- Mỗi message giao cho **một** consumer trong group. Nhiều group đọc độc lập.
- `>` nghĩa là "message chưa giao cho ai". Đọc với ID cụ thể (ví dụ `0`) thì nhận lại những message **của chính mình** chưa ack.
- Message đã giao mà chưa ack nằm trong **PEL**. Nó **không** tự được giao lại. Đây là khác biệt lớn nhất với RabbitMQ, và là chỗ bookstore vấp.

Thêm consumer là tăng song song ngay, không cần chia partition như Kafka. Đổi lại, **không có thứ tự** giữa các message được xử lý bởi các consumer khác nhau.

### 5. Message kẹt là việc của bạn

Một consumer tử tế phải làm ba việc:

1. Đọc message mới, xử lý, `XACK`.
2. **Định kỳ** xem PEL: message nào chờ quá lâu thì nhận về làm (`XAUTOCLAIM`, hoặc `XPENDING` rồi `XCLAIM`).
3. Message đã giao **quá nhiều lần** thì chuyển sang stream riêng cho message hỏng, rồi ack. Không có bước này, một message hỏng sẽ được thử lại mãi mãi.

Thời gian chờ trước khi nhận lại phải **dài hơn** thời gian xử lý lâu nhất. Ngắn hơn thì hai consumer cùng xử lý một message. Dù sao thì trùng vẫn có thể xảy ra, nên handler phải **idempotent**.

**Lệnh mới làm việc này gọn hơn:**

| Từ bản | Lệnh | Để |
|---|---|---|
| 8.4 | `XREADGROUP … CLAIM 60000 STREAMS k >` | Một lệnh vừa nhận message kẹt trên 60 giây, vừa lấy message mới; kèm số lần đã giao |
| 8.2 | `XACKDEL k group DELREF IDS 1 id` | Ack và xóa khỏi stream cùng lúc |
| 8.8 | `XNACK k group FAIL IDS 1 id` | Trả message lại ngay, không để người khác chờ hết thời gian |
| 8.6 | `XADD … IDMP producer-1 ma-don-1001 * …` | Producer gửi lại cùng mã thì không tạo message trùng |

### 6. Cắt stream

Không cắt thì stream lớn tới khi đầy bộ nhớ.

- `MAXLEN ~ 100000` giữ **khoảng** 100.000 message cuối. Dấu `~` cho phép cắt theo khối, rẻ hơn nhiều so với cắt chính xác.
- `MINID ~ <mốc thời gian>` giữ theo thời gian, vì ID bắt đầu bằng mili giây.

**Cắt không quan tâm message đã được xử lý hay chưa.** Consumer dừng lâu hơn khoảng giữ thì message chưa đọc bị cắt mất, y như retention của Kafka. Vì vậy phải theo dõi độ trễ: `XINFO GROUPS` cho biết `lag` (chưa giao) và `pending` (đã giao, chưa ack).

---

## 📚 Phần C: Chọn gì?

| | Pub/Sub | Redis Streams | RabbitMQ | Kafka |
|---|---|---|---|---|
| Lưu tin | Không | Trong **RAM**, tới khi cắt | Tới khi ack | Trên đĩa, theo retention |
| Tự giao lại khi consumer chết | Không | **Tự viết** | **Có** | Theo offset |
| Retry có hẹn giờ, dead letter | Không | Tự viết | **Có sẵn** | Tự viết |
| Định tuyến | Theo mẫu tên kênh | Không | **Mạnh** | Theo topic, key |
| Đọc lại lịch sử | Không | Trong khoảng giữ | Hạn chế | **Mạnh** |
| Thứ tự khi có nhiều consumer | Mỗi client nhận đủ | Không | Không | Theo partition |
| Độ bền | Không | Theo persistence của Redis; có thể mất vài message cuối khi chuyển node | Cao với quorum queue | Cao |
| Thêm gì để vận hành | Không | Không, nếu đã có Redis | Một hệ thống | Một hệ thống |

**Redis Streams hợp khi:** đã có Redis, lượng tin vừa phải, chấp nhận được việc mất vài message trong tình huống hiếm, và không muốn thêm một broker. Ví dụ: ghi nhật ký hoạt động, gom sự kiện để cập nhật bảng xếp hạng, tạo ảnh thu nhỏ.

**Không hợp khi** message là **tiền**, cần giữ nhiều ngày (RAM đắt), hoặc cần nhiều tính năng của broker. Bookstore đã có RabbitMQ và Kafka, nên hóa đơn thuộc về RabbitMQ.

---

## 💻 Code

### Pub/Sub: xóa cache cục bộ ở mọi pod

```csharp
public sealed class LocalCacheInvalidator(IConnectionMultiplexer redis, IMemoryCache local) : IHostedService
{
    private static readonly RedisChannel Channel = RedisChannel.Literal("catalog:changed");

    public Task StartAsync(CancellationToken ct) =>
        redis.GetSubscriber().SubscribeAsync(Channel, (_, key) => local.Remove((string)key!));

    public Task StopAsync(CancellationToken ct) => redis.GetSubscriber().UnsubscribeAsync(Channel);

    public Task PublishAsync(string key) => redis.GetSubscriber().PublishAsync(Channel, key);
}
```

Tin có thể mất, nên cache cục bộ **vẫn phải có TTL** (ở đây vài phút). Pub/Sub chỉ làm cho trường hợp thường gặp nhanh hơn. Và sau mỗi lần nối lại, xóa **toàn bộ** cache cục bộ: bạn không biết mình đã lỡ những tin nào.

### Consumer cho stream: C#

StackExchange.Redis **không hỗ trợ lệnh chặn** (`BLOCK`), vì mọi luồng dùng chung một kết nối. Thay vào đó, hỏi lại theo chu kỳ ngắn khi không có tin.

```csharp
public sealed class StreamWorker(
    IDatabase db, string stream, string group, string consumer,
    Func<StreamEntry, Task> handle, ILogger log,
    TimeSpan? claimAfter = null, int maxDeliveries = 5)
{
    private readonly TimeSpan _claimAfter = claimAfter ?? TimeSpan.FromMinutes(1);      // > thời gian xử lý lâu nhất

    public async Task EnsureGroupAsync()
    {
        try { await db.StreamCreateConsumerGroupAsync(stream, group, StreamPosition.Beginning, createStream: true); }
        catch (RedisServerException e) when (e.Message.Contains("BUSYGROUP")) { }      // đã có: bình thường
    }

    public async Task RunAsync(CancellationToken ct)
    {
        var nextSweep = DateTimeOffset.MinValue;
        while (!ct.IsCancellationRequested)
        {
            try
            {
                if (DateTimeOffset.UtcNow >= nextSweep)
                {
                    await RecoverStuckAsync();
                    nextSweep = DateTimeOffset.UtcNow + _claimAfter / 4;
                }
                var entries = await db.StreamReadGroupAsync(stream, group, consumer, StreamPosition.NewMessages, count: 20);
                foreach (var e in entries) await ProcessAsync(e);
                if (entries.Length == 0) await Task.Delay(200, ct);
            }
            catch (OperationCanceledException) when (ct.IsCancellationRequested) { return; }
            catch (RedisException ex)
            {
                log.LogWarning(ex, "Redis lỗi, thử lại sau 2 giây");
                await Task.Delay(2_000, ct);
            }
        }
    }

    private async Task ProcessAsync(StreamEntry e)
    {
        try
        {
            await handle(e);                                                             // phải idempotent
            await db.StreamAcknowledgeAsync(stream, group, e.Id);
        }
        catch (Exception ex) when (ex is not RedisException)
        {
            log.LogWarning(ex, "Xử lý {Id} lỗi, để lại trong PEL", e.Id);                 // sẽ được nhận lại sau
        }
    }

    private async Task RecoverStuckAsync()
    {
        var idle = (long)_claimAfter.TotalMilliseconds;
        var stuck = (await db.StreamPendingMessagesAsync(stream, group, 100, RedisValue.Null))
            .Where(p => p.IdleTimeInMilliseconds >= idle).ToList();
        if (stuck.Count == 0) return;

        // XCLAIM kiểm tra lại thời gian chờ: hai pod cùng quét thì chỉ một pod nhận được
        var claimed = await db.StreamClaimAsync(stream, group, consumer, idle, stuck.Select(p => p.MessageId).ToArray());
        var deliveries = stuck.ToDictionary(p => p.MessageId, p => p.DeliveryCount);

        foreach (var e in claimed.Where(e => !e.IsNull))
        {
            if (deliveries[e.Id] < maxDeliveries) { await ProcessAsync(e); continue; }

            log.LogError("Message {Id} đã giao {Count} lần, chuyển sang {Dead}", e.Id, deliveries[e.Id], $"{stream}:dead");
            var tran = db.CreateTransaction();                                           // chuyển và ack cùng lúc
            _ = tran.StreamAddAsync($"{stream}:dead", [.. e.Values, new("x-original-id", e.Id)], maxLength: 10_000, useApproximateMaxLength: true);
            _ = tran.StreamAcknowledgeAsync(stream, group, e.Id);
            await tran.ExecuteAsync();
        }
    }
}
```

### Consumer cho stream: Java

```java
@Slf4j
@RequiredArgsConstructor
public class StreamWorker implements Runnable {
    private final StringRedisTemplate redis;
    private final String stream, group, consumer;
    private final Consumer<MapRecord<String, String, String>> handler;
    private final Duration claimAfter;
    private final int maxDeliveries;
    private volatile boolean running = true;

    public void stop() { running = false; }

    @Override public void run() {
        StreamOperations<String, String, String> ops = redis.opsForStream();
        long nextSweep = 0;
        while (running) {
            try {
                if (System.currentTimeMillis() >= nextSweep) {
                    recoverStuck(ops);
                    nextSweep = System.currentTimeMillis() + claimAfter.toMillis() / 4;
                }
                // BLOCK 200 ms: phải NHỎ hơn timeout của Lettuce, nếu không mỗi lần chờ là một lỗi
                var records = ops.read(org.springframework.data.redis.connection.stream.Consumer.from(group, consumer),
                        StreamReadOptions.empty().count(20).block(Duration.ofMillis(200)),
                        StreamOffset.create(stream, ReadOffset.lastConsumed()));
                if (records != null) records.forEach(r -> process(ops, r));
            } catch (DataAccessException e) {
                log.warn("Redis lỗi, thử lại sau 2 giây: {}", e.getMessage());
                LockSupport.parkNanos(Duration.ofSeconds(2).toNanos());
            }
        }
    }

    private void process(StreamOperations<String, String, String> ops, MapRecord<String, String, String> r) {
        try {
            handler.accept(r);                                       // phải idempotent
        } catch (RuntimeException e) {
            log.warn("Xử lý {} lỗi, để lại trong PEL", r.getId(), e);
            return;
        }
        ops.acknowledge(stream, group, r.getId());
    }

    private void recoverStuck(StreamOperations<String, String, String> ops) {
        var stuck = ops.pending(stream, group, Range.unbounded(), 100).stream()
                .filter(p -> p.getElapsedTimeSinceLastDelivery().compareTo(claimAfter) >= 0).toList();
        if (stuck.isEmpty()) return;

        var deliveries = stuck.stream().collect(Collectors.toMap(PendingMessage::getId, PendingMessage::getTotalDeliveryCount));
        var claimed = ops.claim(stream, group, consumer, claimAfter,
                stuck.stream().map(PendingMessage::getId).toArray(RecordId[]::new));

        for (var r : claimed) {
            if (deliveries.get(r.getId()) < maxDeliveries) { process(ops, r); continue; }
            log.error("Message {} đã giao {} lần, chuyển sang {}:dead", r.getId(), deliveries.get(r.getId()), stream);
            var body = new HashMap<>(r.getValue());
            body.put("x-original-id", r.getId().getValue());
            ops.add(StreamRecords.newRecord().in(stream + ":dead").ofMap(body));     // chuyển TRƯỚC, ack SAU:
            ops.acknowledge(stream, group, r.getId());                               // chết ở giữa thì trùng, không mất
        }
    }
}
```

- **Tên consumer phải ổn định và duy nhất**, ví dụ tên pod của StatefulSet. Mỗi lần khởi động một tên mới thì group tích lại hàng nghìn consumer chết; dọn bằng `XGROUP DELCONSUMER`, và chỉ khi consumer đó không còn message chờ, vì xóa consumer là **xóa luôn** PEL của nó.
- Spring có sẵn `StreamMessageListenerContainer` cho phần đọc message mới. Nó **không** làm phần nhận lại message kẹt.

---

## 🛒 Áp dụng vào bookstore

| Việc | Trước | Sau | Lý do |
|---|---|---|---|
| Xóa cache cục bộ khi sửa giá | Pub/Sub | **Giữ** Pub/Sub, thêm TTL | Mất tin không sao |
| Báo đã thanh toán → hóa đơn | Pub/Sub | **RabbitMQ**, qua outbox | Không được mất, cần retry và dead letter |
| Cập nhật bảng xếp hạng, "đã xem" | Gọi trực tiếp trong request | **Stream** | Mất vài lượt không sao, làm nền cho nhanh |
| Tạo ảnh bìa thu nhỏ | Cron | **Stream** | Đã có Redis, lượng nhỏ, chạy lại được |
| Đẩy "đơn đang giao" ra trình duyệt | Hỏi lại mỗi 5 giây | Pub/Sub giữa các pod WebSocket; trang tải lại trạng thái khi nối lại | |

**Theo dõi cho mỗi group:** `lag`, `pending`, tuổi của message chờ lâu nhất, và `XLEN` của stream `:dead`. Cảnh báo khi `:dead` khác 0 và khi `lag` vượt một nửa `MAXLEN`, trước khi việc cắt bắt đầu làm mất message chưa đọc.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Pub/Sub cho việc quan trọng | Mất tin âm thầm mỗi lần deploy | Broker, hoặc stream |
| Dùng thông báo key hết hạn làm hẹn giờ | Mất, trễ | Sorted set và job quét |
| Không ai nhìn PEL | Message kẹt mãi | Nhận lại định kỳ, cảnh báo |
| Không giới hạn số lần giao | Message hỏng chạy vòng mãi | Stream `:dead` |
| Quên `MAXLEN` | Đầy bộ nhớ | Cắt gần đúng khi thêm |
| `MAXLEN` quá nhỏ | Cắt mất message chưa đọc | Theo dõi `lag` |
| Thời gian nhận lại ngắn hơn thời gian xử lý | Hai consumer cùng làm | Dài hơn, và idempotent |
| Tên consumer ngẫu nhiên | Consumer chết tích lại | Tên ổn định, dọn định kỳ |
| `XREADGROUP BLOCK` dài hơn timeout của client | Lỗi timeout liên tục | Chờ ngắn hơn timeout, hoặc kết nối riêng |
| `XDEL` mà không `XACK` | PEL trỏ tới message đã mất | `XACK`, hoặc `XACKDEL` |

---

## 💼 Câu hỏi phỏng vấn

**1. Redis Pub/Sub mất message khi nào?**
<details><summary>Đáp án</summary>

Khi không có subscriber tại thời điểm phát, khi subscriber đang mất kết nối hoặc đang khởi động lại, và khi subscriber đọc chậm tới mức bộ đệm đầy nên bị ngắt. Redis không lưu, không ack, không gửi lại. Vì vậy chỉ dùng cho tín hiệu mà mất cũng không ảnh hưởng, có cơ chế khác bù như TTL hoặc tải lại trạng thái.
</details>

**2. So sánh Redis Streams với Kafka.**
<details><summary>Đáp án</summary>

Cả hai là log chỉ thêm, có consumer group và đọc lại được. Streams nằm trong RAM nên dung lượng nhỏ, độ bền phụ thuộc persistence và sao chép bất đồng bộ của Redis; group phân phối từng message cho consumer nên song song không cần partition nhưng không giữ thứ tự giữa các consumer; ack từng message. Kafka lưu trên đĩa, giữ lâu, thứ tự theo partition, thông lượng và hệ sinh thái lớn hơn, nhưng tốn công vận hành.
</details>

**3. Consumer chết sau khi nhận message từ stream, trước khi ack. Chuyện gì xảy ra?**
<details><summary>Đáp án</summary>

Message nằm trong danh sách chờ của consumer đó và không tự được giao lại. Consumer khác phải chủ động nhận về bằng XAUTOCLAIM hoặc XPENDING và XCLAIM sau một thời gian chờ, hoặc dùng tùy chọn CLAIM của XREADGROUP từ Redis 8.4. Vì có thể xử lý trùng, handler phải idempotent.
</details>

**4. Xử lý message hỏng trong Redis Streams thế nào?**
<details><summary>Đáp án</summary>

Theo dõi số lần giao trong danh sách chờ; vượt ngưỡng thì chép sang một stream dành cho message hỏng kèm ID gốc và lý do, rồi ack bản gốc. Cảnh báo khi stream đó có dữ liệu. Redis không có dead letter tự động như RabbitMQ, đây là việc của ứng dụng.
</details>

**5. Khi nào bạn chọn Redis Streams thay vì RabbitMQ?**
<details><summary>Đáp án</summary>

Khi đã có Redis, lưu lượng vừa phải, công việc chạy lại được và chấp nhận mất vài message trong sự cố hiếm, và muốn tránh thêm hệ thống. Chọn RabbitMQ khi cần tự giao lại, retry có hẹn giờ, dead letter, định tuyến phức tạp và độ bền cao cho message quan trọng.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Mở hai cửa sổ `SUBSCRIBE`, tắt một cửa sổ, phát 5 tin, rồi mở lại. Tin nào mất?
2. Tạo stream và group, đọc 3 message bằng consumer `a` mà không ack. Dùng `XPENDING` xem, rồi nhận lại bằng consumer `b`.

**Trung bình**
3. Chạy `StreamWorker` với handler ném lỗi cho một message cố định. Theo dõi số lần giao tăng dần cho tới khi nó vào `:dead`.
4. Kill consumer ngẫu nhiên trong lúc xử lý 10.000 message. Đếm số message bị xử lý trùng, và chứng minh không message nào mất.

**Nâng cao**
5. Viết lại `RecoverStuckAsync` bằng một lệnh `XREADGROUP … CLAIM` (Redis 8.4), và so số lượt gọi tới Redis.
6. Dựng Redis với `appendfsync everysec`, thêm message liên tục rồi `kill -9` server. Đếm số message đã được xác nhận mà mất. Con số đó nói gì về việc dùng stream cho thanh toán?

---

## 🔗 Tài liệu tham khảo

- [Pub/Sub](https://redis.io/docs/latest/develop/pubsub/) · [Streams](https://redis.io/docs/latest/develop/data-types/streams/) · [Keyspace notifications](https://redis.io/docs/latest/develop/pubsub/keyspace-notifications/)
- [XREADGROUP](https://redis.io/docs/latest/commands/xreadgroup/) · [XAUTOCLAIM](https://redis.io/docs/latest/commands/xautoclaim/) · [XACKDEL](https://redis.io/docs/latest/commands/xackdel/) · [XNACK](https://redis.io/docs/latest/commands/xnack/)
- Liên quan trong repo: [RabbitMQ bài 7: Retry & Dead Letter](../09-rabbitmq/07-retry-dead-letter.md) · [Kafka bài 1](../10-kafka/01-kafka-fundamentals.md) · [Kafka bài 6](../10-kafka/06-consumer-groups.md)
