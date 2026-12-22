# Bài 14: Kafka Streams & xử lý luồng 🔵

> Chuyên đề: Kafka · [← Bài trước](13-testing.md) · [Roadmap](ROADMAP.md) · [Bài sau →](15-cluster-performance.md)

> **Bối cảnh:** Ban giám đốc bookstore muốn một dashboard doanh thu **theo từng phút** cho ngày sale. Phiên bản đầu là một consumer Java giữ `Map<phút, tổng tiền>` trong RAM và ghi ra dashboard. Ba lỗi lộ ra ngay trong đợt sale: pod restart thì `Map` mất sạch; chạy hai instance thì mỗi instance chỉ thấy một nửa số partition và báo hai con số khác nhau; sự kiện đến trễ vài phút (một broker chậm) bị cộng nhầm vào phút **hiện tại** thay vì phút đơn được thanh toán. Đó là ba bài toán kinh điển của xử lý luồng: **trạng thái bền vững**, **phân vùng trạng thái**, và **thời gian sự kiện**. Kafka Streams giải quyết cả ba bằng một thư viện Java, không cần dựng thêm cluster.

## 🎯 Mục tiêu

- Phân biệt xử lý **stateless** và **stateful**; biết khi nào một consumer thường là đủ.
- Hiểu **KStream, KTable, GlobalKTable** và quan hệ luồng ↔ bảng.
- Hiểu cách Kafka Streams chia việc (**task**), lưu trạng thái (**state store + changelog**) và khôi phục.
- Dùng **windowing** theo **thời gian sự kiện**, xử lý bản ghi đến muộn bằng **grace period**.
- Join luồng với bảng; hiểu **co-partitioning** và **repartition**.
- Viết, test (`TopologyTestDriver`) một topology trong Spring Boot; biết lựa chọn cho nhánh **.NET**.

## 🧰 Chuẩn bị

- Partition và key: [bài 3](03-topics-partitions-replication.md); compaction: [bài 4](04-storage-retention-compaction.md); exactly-once: [bài 8](08-exactly-once-transactions.md); schema `OrderEvent`: [bài 9](09-schema-event-design.md).
- Java: `org.apache.kafka:kafka-streams`, `spring-kafka`, `io.confluent:kafka-streams-protobuf-serde`; test: `kafka-streams-test-utils`.

---

## 📚 Lý thuyết

### 1. Stateless và stateful

| Loại | Phép xử lý | Cần nhớ gì? | Công cụ đủ dùng |
|---|---|---|---|
| **Stateless** | `filter`, `map`, đổi định dạng, rẽ nhánh sang topic khác | Không | Consumer + producer thường ([bài 8](08-exactly-once-transactions.md)) |
| **Stateful** | Đếm, tổng, gộp theo cửa sổ thời gian, join hai luồng, khử trùng | Kết quả trung gian | Kafka Streams, Flink, hoặc consumer + database |

Chỉ cần lọc và chuyển tiếp thì **không cần** Kafka Streams. Giá trị của nó nằm ở phần stateful.

### 2. Kafka Streams là gì, và không là gì

- Là một **thư viện Java** nhúng trong ứng dụng, chạy như service bình thường. Tăng năng lực bằng cách chạy thêm instance.
- Đọc và ghi **chỉ với Kafka**. Muốn đưa kết quả ra DB hay search thì dùng Kafka Connect ([bài 12](12-outbox-cdc-connect.md)) hoặc một consumer.
- **Không phải** cluster xử lý riêng như Flink hay Spark.

### 3. KStream, KTable, GlobalKTable

```
Bản ghi trên topic:   (b-7, 100k)   (b-9, 80k)   (b-7, 120k)

KStream (luồng sự kiện):  ba sự kiện độc lập
KTable  (bảng trạng thái): b-7 → 120k,  b-9 → 80k      ← bản ghi sau GHI ĐÈ bản trước cùng key
```

| | KStream | KTable | GlobalKTable |
|---|---|---|---|
| Ý nghĩa bản ghi | Một sự kiện mới | Cập nhật giá trị của key (null = xóa) | Như KTable |
| Dữ liệu trên mỗi instance | Các partition được giao | Các partition được giao | **Toàn bộ** topic |
| Topic phù hợp | `sales.order-events.v2` | `catalog.books` (compacted) | Bảng tham chiếu nhỏ, ít đổi |

Luồng và bảng chuyển đổi được cho nhau: gộp một luồng sự kiện cho ra bảng trạng thái; mọi thay đổi của bảng lại là một luồng.

### 4. Topology, task và state store

```
source (sales.order-events.v2, 24 partition)
   → filter (chỉ PAID) → selectKey (phương thức thanh toán)
   → [repartition topic nội bộ]         ← đổi key thì phải chia lại partition
   → aggregate theo cửa sổ 1 phút  ⇄  state store (RocksDB trên đĩa cục bộ)
                                        └─▶ changelog topic (compacted) để khôi phục
   → sink (analytics.revenue-per-minute)
```

| Khái niệm | Ý nghĩa |
|---|---|
| **`application.id`** | Đồng thời là consumer group id, tiền tố của topic nội bộ và của thư mục state. Đổi giá trị này là bắt đầu một ứng dụng mới, trạng thái trống |
| **Task** | Đơn vị song song, gắn với partition đầu vào; số task tối đa theo số partition. Task được chia cho các thread (`num.stream.threads`) và instance |
| **State store** | Kho key-value cục bộ của task, mặc định là RocksDB |
| **Changelog topic** | Mọi thay đổi của store được ghi về Kafka. Instance chết thì instance khác đọc changelog để dựng lại store |
| **Repartition topic** | Topic nội bộ sinh ra khi key thay đổi trước phép gộp hoặc join |
| **Standby replica** | `num.standby.replicas=1` giữ sẵn bản sao store ở instance khác để chuyển đổi nhanh |

Đây là lời giải cho hai lỗi đầu trong Bối cảnh. Trạng thái không mất vì có changelog. Hai instance không lệch nhau vì sau repartition, mọi bản ghi cùng key về **cùng một task**.

### 5. Ba loại thời gian

| Loại | Là lúc | Dùng cho |
|---|---|---|
| **Event time** | Sự kiện xảy ra (`occurred_at`) | Doanh thu theo phút, phân tích |
| Ingestion time | Broker ghi bản ghi (`LogAppendTime`) | Khi sự kiện không có thời gian tin cậy |
| Processing time | Ứng dụng xử lý | Cảnh báo vận hành, không dùng cho số liệu nghiệp vụ |

Kafka Streams mặc định dùng timestamp của bản ghi. Muốn dùng trường trong payload thì khai báo `TimestampExtractor`. Điều này quan trọng với outbox: timestamp của bản ghi có thể là lúc connector đọc WAL, không phải lúc đơn được thanh toán.

**Stream time** là timestamp lớn nhất mà task đã thấy. Nó **chỉ tiến lên khi có bản ghi mới**, không chạy theo đồng hồ.

### 6. Windowing và bản ghi đến muộn

| Cửa sổ | Hình dạng | Ví dụ |
|---|---|---|
| **Tumbling** | Cố định, không chồng lấn | Doanh thu mỗi phút |
| **Hopping** | Cố định, chồng lấn | Doanh thu 5 phút gần nhất, cập nhật mỗi phút |
| **Sliding** | Theo khoảng cách giữa các bản ghi | Quá 5 lần thanh toán lỗi trong 10 phút bất kỳ |
| **Session** | Theo khoảng lặng giữa hoạt động | Một phiên duyệt web |

```
cửa sổ [10:00, 10:01)  grace = 30 giây
 bản ghi 10:00:50 tới khi stream time = 10:01:10 → còn trong grace → cộng vào phút 10:00 ✅
 bản ghi 10:00:55 tới khi stream time = 10:01:40 → cửa sổ đã đóng  → bị BỎ, tăng metric dropped-records
```

Grace dài thì số liệu đủ hơn nhưng chốt muộn hơn và tốn bộ nhớ hơn. Không có giá trị đúng cho mọi trường hợp: đo độ trễ thực tế của sự kiện rồi chọn.

**Kết quả phát ra khi nào?** Mặc định, mỗi lần tổng thay đổi có thể sinh một bản cập nhật cho cùng cửa sổ, nên phía nhận phải **ghi đè** theo khóa (cửa sổ + nhóm), không được cộng dồn. Muốn chỉ phát một kết quả cuối thì dùng `suppress(untilWindowCloses(...))`; lưu ý khi luồng ngừng có dữ liệu, stream time đứng yên và cửa sổ cuối **không được phát** cho tới khi có bản ghi mới.

### 7. Join và co-partitioning

| Join | Ý nghĩa | Cần co-partition? |
|---|---|---|
| KStream – KTable | Bổ sung thông tin tham chiếu cho sự kiện | ✅ |
| KStream – GlobalKTable | Như trên, bảng nằm trọn trên mọi instance | ❌ |
| KStream – KStream | Ghép hai sự kiện trong một khoảng thời gian | ✅ |
| KTable – KTable | Ghép hai trạng thái theo khóa | ✅ |

**Co-partitioning** nghĩa là hai topic cùng key, cùng số partition và cùng partitioner. Sai số partition thì ứng dụng báo lỗi lúc khởi động. Sai **partitioner** thì không có lỗi nào: bản ghi cùng key nằm ở hai task khác nhau và join âm thầm không khớp. Đây là lý do producer C# phải đặt `Partitioner.Murmur2Random` ([bài 1](01-kafka-fundamentals.md)).

### 8. Exactly-once và giới hạn

`processing.guarantee=exactly_once_v2` gói việc đọc, cập nhật store và ghi kết quả trong một transaction ([bài 8](08-exactly-once-transactions.md)). Nó **không** khử được bản ghi đã trùng sẵn ở đầu vào: outbox relay gửi lại một sự kiện thì tổng vẫn bị cộng hai lần. Muốn đúng phải **khử trùng theo `event_id`** trong topology (có code bên dưới).

### 9. So sánh công cụ

| | Kafka Streams | Apache Flink | ksqlDB | Consumer + DB |
|---|---|---|---|---|
| Hình thức | Thư viện Java | Cluster riêng | Server SQL trên Kafka Streams | Code tự viết |
| Nguồn/đích | Chỉ Kafka | Kafka, DB, file, nhiều loại khác | Kafka | Tùy ý |
| Ngôn ngữ | Java/Scala | Java, SQL, Python | SQL | Bất kỳ, gồm C# |
| Vận hành | Như một service | Cần nền tảng (thường có operator trên K8s) | Thêm server | Đơn giản nhất |
| Hợp với | Service Java cần gộp/join | Pipeline lớn, SQL, nhiều nguồn, trạng thái rất lớn | Thử nghiệm nhanh, team quen SQL | Phép gộp đơn giản, lượng vừa phải |

> ☕ **So với .NET:** Kafka Streams không có bản chính thức cho .NET. Các hướng đi: consumer + database (code bên dưới, đủ cho phần lớn nhu cầu); **Streamiz.Kafka.Net**, thư viện cộng đồng có API tương tự; hoặc viết phần luồng bằng Flink SQL / một service Java nhỏ, còn service .NET chỉ đọc topic kết quả.

---

## 💻 Code: Java

### Cấu hình Spring Boot

```yaml
spring:
  kafka:
    bootstrap-servers: localhost:9092
    streams:
      application-id: analytics-revenue
      properties:
        processing.guarantee: exactly_once_v2       # cluster dev một broker: RF của topic transaction phải là 1 (bài 2)
        num.stream.threads: 4
        num.standby.replicas: 1
        replication.factor: 3                       # topic nội bộ; dev một broker: 1
        schema.registry.url: http://localhost:8081
```

### Topology: doanh thu theo phút, theo phương thức thanh toán

Tách topology thành hàm nhận `StreamsBuilder` để test được mà không cần Spring hay Kafka.

```java
public final class RevenueTopology {
    static final String INPUT = "sales.order-events.v2";
    static final String OUTPUT = "analytics.revenue-per-minute";
    static final String SEEN = "seen-events";

    private RevenueTopology() {}

    public static void build(StreamsBuilder builder, Serde<OrderEvent> orderSerde) {
        // Kho ghi nhớ event_id đã thấy trong 24 giờ
        builder.addStateStore(Stores.windowStoreBuilder(
                Stores.persistentWindowStore(SEEN, Duration.ofHours(24), Duration.ofHours(24), false),
                Serdes.String(), Serdes.Long()));

        builder.stream(INPUT, Consumed.with(Serdes.String(), orderSerde)
                        .withTimestampExtractor(new OccurredAtExtractor()))     // event time
                .filter((orderId, e) -> e.getPayloadCase() == OrderEvent.PayloadCase.PAID)
                .processValues(DeduplicateByEventId::new, SEEN)                 // trước khi đổi key: bản trùng cùng orderId, cùng task
                .map((orderId, e) -> KeyValue.pair(e.getPaid().getMethod().name(), e.getPaid().getAmountVnd()))
                .groupByKey(Grouped.with(Serdes.String(), Serdes.Long()))       // key đổi → tự tạo repartition topic
                .windowedBy(TimeWindows.ofSizeAndGrace(Duration.ofMinutes(1), Duration.ofSeconds(30)))
                .reduce(Long::sum, Materialized.<String, Long, WindowStore<Bytes, byte[]>>as("revenue-per-minute-store")
                        .withKeySerde(Serdes.String()).withValueSerde(Serdes.Long()))
                .toStream()
                // Khóa đầu ra = phương thức + đầu cửa sổ: phía nhận GHI ĐÈ theo khóa này
                .map((wk, total) -> KeyValue.pair(wk.key() + "|" + wk.window().startTime(), total))
                .to(OUTPUT, Produced.with(Serdes.String(), Serdes.Long()));
    }
}
```

```java
/** Lấy thời gian nghiệp vụ trong payload; thiếu thì dùng timestamp của bản ghi. */
public class OccurredAtExtractor implements TimestampExtractor {
    @Override
    public long extract(ConsumerRecord<Object, Object> record, long partitionTime) {
        return record.value() instanceof OrderEvent e && e.hasOccurredAt()
                ? Timestamps.toMillis(e.getOccurredAt())
                : record.timestamp();
    }
}

/** Bỏ sự kiện có event_id đã gặp. */
public class DeduplicateByEventId implements FixedKeyProcessor<String, OrderEvent, OrderEvent> {
    private static final long RETENTION_MS = Duration.ofHours(24).toMillis();
    private FixedKeyProcessorContext<String, OrderEvent> context;
    private WindowStore<String, Long> seen;

    @Override
    public void init(FixedKeyProcessorContext<String, OrderEvent> context) {
        this.context = context;
        this.seen = context.getStateStore(RevenueTopology.SEEN);
    }

    @Override
    public void process(FixedKeyRecord<String, OrderEvent> record) {
        String eventId = record.value().getEventId();
        long ts = record.timestamp();
        try (var hits = seen.fetch(eventId, ts - RETENTION_MS, ts + RETENTION_MS)) {
            if (hits.hasNext()) return;                    // trùng: không chuyển tiếp
        }
        seen.put(eventId, ts, ts);
        context.forward(record);
    }
}
```

> Vì sao gộp theo phương thức thanh toán chứ không gộp thành **một** tổng duy nhất? Một key duy nhất dồn mọi bản ghi về một partition và một task, thành hot partition ([bài 3](03-topics-partitions-replication.md)). Gộp theo vài nhóm rồi để dashboard cộng lại thì rẻ hơn. Phương thức thanh toán cũng chỉ có vài giá trị; lưu lượng lớn hơn nữa thì thêm mã tỉnh hoặc salt vào key.

### Nối vào Spring

```java
@Configuration
@EnableKafkaStreams
public class StreamsConfiguration {
    @Bean
    Serde<OrderEvent> orderEventSerde(@Value("${spring.kafka.streams.properties.schema.registry.url}") String registryUrl) {
        var serde = new KafkaProtobufSerde<>(OrderEvent.class);
        serde.configure(Map.of("schema.registry.url", registryUrl), false);
        return serde;
    }

    @Autowired
    void revenue(StreamsBuilder builder, Serde<OrderEvent> orderEventSerde) {
        RevenueTopology.build(builder, orderEventSerde);
    }

    @Bean
    StreamsBuilderFactoryBeanConfigurer streamsErrorPolicy() {
        return fb -> fb.setStreamsUncaughtExceptionHandler(ex ->
                StreamsUncaughtExceptionHandler.StreamThreadExceptionResponse.REPLACE_THREAD);
    }
}
```

**Lỗi trong Streams:** mặc định, một bản ghi không deserialize được sẽ **dừng ứng dụng**. Cấu hình handler deserialize để ghi log và đi tiếp (`LogAndContinueExceptionHandler`), hoặc tự viết handler gửi sang DLT ([bài 7](07-error-handling-retry-dlt.md)). `REPLACE_THREAD` chỉ hợp với lỗi tạm thời: gặp lỗi do dữ liệu, thread mới sẽ chết lại ở đúng bản ghi đó.

### Join với bảng tham chiếu: số sách bán theo thể loại

```java
GlobalKTable<String, Book> books = builder.globalTable("catalog.books", Consumed.with(Serdes.String(), bookSerde));

KStream<String, Long> soldByCategory = builder
        .stream("sales.order-events.v2", Consumed.with(Serdes.String(), orderSerde))
        .filter((id, e) -> e.getPayloadCase() == OrderEvent.PayloadCase.PLACED)
        .flatMapValues(e -> e.getPlaced().getLinesList())          // một đơn → nhiều dòng hàng
        .leftJoin(books,
                (orderId, line) -> line.getBookId(),               // khóa tra cứu, không cần đổi key của luồng
                (line, book) -> new Sold(book == null ? "UNKNOWN" : book.category(), line.getQuantity()))
        .map((orderId, s) -> KeyValue.pair(s.category(), (long) s.quantity()));
```

Dùng `GlobalKTable` ở đây vì `catalog.books` có 6 partition còn `sales.order-events.v2` có 24: hai topic **không co-partition**. 400.000 đầu sách vẫn đủ nhỏ để mỗi instance giữ một bản. Bảng lớn hơn nhiều thì đổi key luồng sang `bookId`, repartition về 6 partition rồi join với `KTable`.

### Phát hiện đơn quá hạn thanh toán

```java
KStream<String, OrderEvent> placed = orders.filter((id, e) -> e.getPayloadCase() == OrderEvent.PayloadCase.PLACED);
KStream<String, OrderEvent> paid   = orders.filter((id, e) -> e.getPayloadCase() == OrderEvent.PayloadCase.PAID);

placed.leftJoin(paid,
                (p, q) -> q == null ? "UNPAID" : "PAID",
                JoinWindows.ofTimeDifferenceAndGrace(Duration.ofMinutes(30), Duration.ofMinutes(1)),
                StreamJoined.with(Serdes.String(), orderSerde, orderSerde))
      .filter((orderId, status) -> status.equals("UNPAID"))
      .to("analytics.unpaid-orders", Produced.with(Serdes.String(), Serdes.String()));
```

Kết quả `UNPAID` chỉ phát ra khi cửa sổ đóng theo **stream time**. Vì vậy dùng cho phân tích thì tốt, còn việc **hủy đơn** đúng hạn nên dựa vào bộ hẹn giờ hoặc job quét DB của OrderService.

### Test bằng `TopologyTestDriver`

```java
class RevenueTopologyTest {
    private TopologyTestDriver driver;
    private TestInputTopic<String, OrderEvent> in;
    private TestOutputTopic<String, Long> out;

    @BeforeEach
    void setUp() {
        var serde = new KafkaProtobufSerde<>(OrderEvent.class);
        serde.configure(Map.of("schema.registry.url", "mock://revenue-test"), false);
        var builder = new StreamsBuilder();
        RevenueTopology.build(builder, serde);
        driver = new TopologyTestDriver(builder.build());
        in = driver.createInputTopic(RevenueTopology.INPUT, new StringSerializer(), serde.serializer());
        out = driver.createOutputTopic(RevenueTopology.OUTPUT, new StringDeserializer(), new LongDeserializer());
    }

    @AfterEach void tearDown() { driver.close(); }

    @Test
    void ignoresDuplicatesAndUsesEventTime() {
        in.pipeInput("o-1", paid("evt-1", "o-1", 100_000, "2026-12-22T10:00:10Z"));
        in.pipeInput("o-1", paid("evt-1", "o-1", 100_000, "2026-12-22T10:00:10Z"));   // trùng event_id
        in.pipeInput("o-2", paid("evt-2", "o-2", 50_000, "2026-12-22T10:01:05Z"));    // phút kế tiếp
        in.pipeInput("o-3", paid("evt-3", "o-3", 70_000, "2026-12-22T10:00:50Z"));    // đến muộn, còn trong grace

        assertThat(out.readKeyValuesToMap()).containsOnly(
                entry("PAYMENT_METHOD_CARD|2026-12-22T10:00:00Z", 170_000L),
                entry("PAYMENT_METHOD_CARD|2026-12-22T10:01:00Z", 50_000L));
    }
    // paid(...): tạo OrderEvent PAID bằng thẻ với occurred_at cho trước
}
```

Test chạy trong bộ nhớ, tính bằng mili giây, và **tự điều khiển thời gian** qua timestamp. Đây là cách test chính cho topology; Testcontainers ([bài 13](13-testing.md)) chỉ cần cho vài test về serde và cấu hình thật.

---

## 💻 Code: C#, gộp theo cửa sổ bằng consumer + PostgreSQL

Với phép cộng theo phút, database làm rất tốt vai trò state store.

```sql
CREATE TABLE revenue_per_minute (
    minute     timestamptz NOT NULL,
    method     text        NOT NULL,
    total_vnd  bigint      NOT NULL,
    PRIMARY KEY (minute, method)
);
```

```csharp
public sealed class RevenueHandler(AnalyticsDb db) : IKafkaMessageHandler<OrderEvent>   // khung ở bài 11
{
    public async Task HandleAsync(OrderEvent evt, KafkaMessageContext ctx, CancellationToken ct)
    {
        if (evt.PayloadCase != OrderEvent.PayloadOneofCase.Paid) return;

        // Cửa sổ tính theo thời gian SỰ KIỆN, không theo DateTime.UtcNow
        var t = evt.OccurredAt.ToDateTimeOffset();
        var minute = new DateTimeOffset(t.Year, t.Month, t.Day, t.Hour, t.Minute, 0, TimeSpan.Zero);
        var method = evt.Paid.Method.ToString();

        await using var tx = await db.Database.BeginTransactionAsync(ct);
        var inserted = await db.Database.ExecuteSqlAsync($"""
            INSERT INTO processed_events (consumer_group, event_id, processed_at)
            VALUES ('analytics-revenue', {evt.EventId}, now()) ON CONFLICT DO NOTHING
            """, ct);
        if (inserted == 0) return;                                   // trùng

        await db.Database.ExecuteSqlAsync($"""
            INSERT INTO revenue_per_minute (minute, method, total_vnd)
            VALUES ({minute}, {method}, {evt.Paid.AmountVnd})
            ON CONFLICT (minute, method) DO UPDATE
            SET total_vnd = revenue_per_minute.total_vnd + EXCLUDED.total_vnd
            """, ct);
        await tx.CommitAsync(ct);
    }
}
```

| So với Kafka Streams | Consumer + PostgreSQL |
|---|---|
| Trạng thái chung, nhiều instance cùng cập nhật được | ✅ Không cần repartition |
| Bản ghi đến muộn | ✅ Luôn cộng đúng phút, không có grace |
| Truy vấn kết quả | ✅ SQL trực tiếp |
| Thông lượng | ❌ Mỗi sự kiện một transaction, nhiều instance tranh nhau vài dòng. Cải thiện bằng cách gộp trong bộ nhớ theo lô rồi mới ghi |
| Join luồng–luồng, cửa sổ trượt | ❌ Phải tự viết |

---

## 🛒 Áp dụng vào bookstore

| Nhu cầu | Lựa chọn | Lý do |
|---|---|---|
| Doanh thu theo phút | Kafka Streams (`analytics-revenue`) | Team Analytics dùng Java; sẽ có thêm join và cửa sổ trượt |
| Sách bán chạy theo thể loại | Cùng ứng dụng, join `GlobalKTable` | Tái dùng `catalog.books` |
| Đếm lượt xem trang | Consumer .NET gộp theo lô + PostgreSQL | Phép gộp đơn giản, team Web dùng C# |
| Hủy đơn quá hạn | Job trong OrderService | Cần đúng giờ kể cả khi không có sự kiện mới |

**Vận hành:**
- Topic `analytics.revenue-per-minute` là topic cập nhật: đặt `cleanup.policy=compact,delete`, dashboard ghi đè theo khóa.
- Chạy dưới dạng StatefulSet có volume, để restart không phải dựng lại store từ changelog.
- Theo dõi lag của `analytics-revenue`, metric `dropped-records` và thời gian khôi phục store ([bài 16](16-operations-security.md)).
- **Tính lại từ đầu** khi sửa logic: chạy phiên bản mới với `application.id` mới và topic đích mới, đọc lại 90 ngày, so số liệu rồi chuyển dashboard sang. An toàn hơn việc reset ứng dụng đang chạy bằng `kafka-streams-application-reset.sh`.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Giữ kết quả gộp trong RAM của consumer | Mất khi restart, sai khi nhiều instance | State store có changelog, hoặc database |
| Gộp theo thời gian xử lý | Bản ghi muộn rơi vào sai cửa sổ | `TimestampExtractor` theo event time |
| Cộng dồn đầu ra của phép gộp có cửa sổ | Số liệu bị nhân nhiều lần | Ghi đè theo khóa cửa sổ, hoặc `suppress` |
| Tin rằng `exactly_once_v2` khử trùng đầu vào | Sự kiện outbox gửi lại bị cộng hai lần | Khử trùng theo `event_id` |
| Join hai topic khác partitioner | Mất kết quả mà không có lỗi | Thống nhất murmur2 và số partition |
| Gộp mọi thứ vào một key | Hot partition, không mở rộng được | Chia nhóm hoặc gộp hai tầng |
| `GlobalKTable` cho bảng rất lớn | Mỗi instance giữ toàn bộ dữ liệu, khởi động chậm | `KTable` + repartition |
| Đổi topology rồi deploy đè cùng `application.id` | Tên topic nội bộ/store lệch, trạng thái sai | Đặt tên tường minh cho store và repartition; thay đổi lớn thì `application.id` mới |
| Dùng Kafka Streams chỉ để `filter` | Phức tạp không cần thiết | Consumer thường |

---

## 💼 Câu hỏi phỏng vấn

**1. KStream và KTable khác nhau thế nào?**
<details><summary>Đáp án</summary>

KStream coi mỗi bản ghi là một sự kiện độc lập. KTable coi mỗi bản ghi là cập nhật giá trị mới nhất của key, value null là xóa. Topic sự kiện đọc thành KStream, topic compacted đọc thành KTable. Gộp một KStream cho ra KTable.
</details>

**2. Kafka Streams giữ trạng thái thế nào khi một instance chết?**
<details><summary>Đáp án</summary>

Trạng thái nằm trong state store cục bộ (mặc định RocksDB), mọi thay đổi được ghi vào changelog topic compacted trên Kafka. Khi instance chết, task của nó được giao cho instance khác, instance này đọc changelog để dựng lại store. Standby replica giữ sẵn bản sao để rút ngắn thời gian khôi phục.
</details>

**3. Event time và processing time khác nhau thế nào? Grace period để làm gì?**
<details><summary>Đáp án</summary>

Event time là lúc sự kiện xảy ra, processing time là lúc ứng dụng xử lý. Số liệu nghiệp vụ theo thời gian phải dùng event time để bản ghi đến muộn vẫn vào đúng cửa sổ. Grace period là khoảng chờ thêm sau khi cửa sổ kết thúc, tính theo stream time; bản ghi tới sau đó bị bỏ. Grace dài thì đủ dữ liệu hơn nhưng kết quả chốt muộn và tốn trạng thái hơn.
</details>

**4. Co-partitioning là gì? Vi phạm thì sao?**
<details><summary>Đáp án</summary>

Hai topic cùng key, cùng số partition và cùng thuật toán chia partition, để bản ghi cùng key luôn được một task xử lý. Cần cho join KStream–KTable, KStream–KStream và KTable–KTable. Lệch số partition thì Kafka Streams báo lỗi; lệch partitioner thì join không khớp mà không có lỗi. Khắc phục bằng repartition, hoặc dùng GlobalKTable cho bảng nhỏ.
</details>

**5. Đã bật exactly-once, vì sao tổng doanh thu vẫn có thể bị cộng hai lần?**
<details><summary>Đáp án</summary>

Exactly-once đảm bảo mỗi bản ghi đầu vào được xử lý và phản ánh đúng một lần, nhưng nếu cùng một sự kiện nghiệp vụ đã nằm trên topic hai lần (outbox relay hoặc ứng dụng gửi lại) thì đó là hai bản ghi hợp lệ. Cần khử trùng theo event id trong topology. Một nguyên nhân khác là phía nhận cộng dồn các bản cập nhật của cùng cửa sổ thay vì ghi đè.
</details>

**6. Khi nào chọn Flink, khi nào Kafka Streams, khi nào chỉ cần consumer và database?**
<details><summary>Đáp án</summary>

Consumer và database khi phép gộp đơn giản, lưu lượng vừa phải, hoặc team không dùng Java. Kafka Streams khi service Java cần gộp, cửa sổ, join và dữ liệu vào ra đều ở Kafka, vì không cần cluster riêng. Flink khi cần nhiều nguồn và đích, SQL, trạng thái rất lớn, và tổ chức có năng lực vận hành nền tảng đó.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Chạy `RevenueTopology` với `TopologyTestDriver`; thêm test cho bản ghi tới sau grace và xác nhận nó bị bỏ.
2. In `builder.build().describe()` và chỉ ra repartition topic, changelog topic, các sub-topology.

**Trung bình**
3. Thêm cửa sổ hopping 5 phút, bước 1 phút, cho doanh thu; so sánh số bản ghi đầu ra với cửa sổ tumbling.
4. Viết bản C# gộp theo lô: cộng dồn trong bộ nhớ tối đa 1 giây hoặc 500 sự kiện rồi mới ghi PostgreSQL, vẫn khử trùng đúng. So sánh thông lượng với bản ghi từng sự kiện.

**Nâng cao**
5. Chạy hai instance, kill một instance, đo thời gian khôi phục với `num.standby.replicas` bằng 0 và 1 khi store có 5 triệu key.
6. Tạo lỗi co-partitioning âm thầm: ghi một topic bằng partitioner mặc định của Confluent.Kafka, topic kia bằng Java, rồi join. Đo tỉ lệ khớp, sau đó sửa bằng `Murmur2Random`.

---

## 🔗 Tài liệu tham khảo

- [Kafka Streams: Core Concepts](https://kafka.apache.org/documentation/streams/core-concepts) · [Developer Guide: DSL](https://kafka.apache.org/documentation/streams/developer-guide/dsl-api.html) · [Testing](https://kafka.apache.org/documentation/streams/developer-guide/testing.html)
- [Spring for Apache Kafka: Kafka Streams support](https://docs.spring.io/spring-kafka/reference/streams.html)
- Tyler Akidau: [Streaming 101](https://www.oreilly.com/radar/the-world-beyond-batch-streaming-101/) · [Streaming 102](https://www.oreilly.com/radar/the-world-beyond-batch-streaming-102/)
- [Apache Flink](https://flink.apache.org/) · [Streamiz.Kafka.Net](https://github.com/LGouellec/streamiz)
- Martin Kleppmann: *Designing Data-Intensive Applications*, chương 11
- Liên quan trong repo: [RabbitMQ bài 14: Streams](../09-rabbitmq/14-streams.md)
