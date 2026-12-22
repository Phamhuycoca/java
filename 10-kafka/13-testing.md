# Bài 13: Kiểm thử

> Chuyên đề: Kafka · [← Bài trước](12-outbox-cdc-connect.md) · [Roadmap](ROADMAP.md) · [Bài sau →](14-kafka-streams.md)

> **Bối cảnh:** Bộ test Kafka của bookstore có ba vấn đề. **Một:** test dùng `Thread.sleep(5000)` / `Task.Delay(5000)` chờ consumer xử lý; chạy trên laptop thì qua, chạy trên CI chậm thì đỏ ngẫu nhiên, và cả bộ test mất 20 phút chủ yếu để... chờ. **Hai:** mọi test dùng chung topic `sales.order-events.v2` và group `test-group`; test sau đọc phải bản ghi của test trước. **Ba:** test Spring dùng `@EmbeddedKafka` với JSON, toàn xanh; production dùng Protobuf + Schema Registry, và lỗi cấu hình serializer chỉ lộ ra sau khi deploy. Chưa kể không có test nào cho những thứ quan trọng nhất của các bài trước: bản ghi trùng, bản ghi lỗi đi vào DLT, thứ tự theo key, transaction bị abort. Bài này xây chiến lược kiểm thử cho ứng dụng Kafka ở cả C# và Java.

## 🎯 Mục tiêu

- Chia test theo **kim tự tháp**: phần lớn logic test **không cần Kafka**; phần tích hợp dùng **broker thật**.
- Dùng **Testcontainers** (Kafka KRaft, Schema Registry, PostgreSQL) cho .NET và Java; biết khi nào `@EmbeddedKafka` là đủ.
- **Cô lập** test: topic và group riêng cho mỗi test.
- **Chờ bất đồng bộ** đúng cách (Awaitility, helper `Eventually`) thay vì `sleep`; kiểm tra "không có gì xảy ra".
- Viết test cho: idempotency, retry/DLT, poison pill, thứ tự theo key, rebalance, transaction.
- Kiểm thử hợp đồng (schema compatibility, Pact message), và chaos test ở mức cơ bản.

## 🧰 Chuẩn bị

- Docker trên máy dev và CI runner.
- C#: xUnit, `Testcontainers.Kafka`, `Testcontainers.PostgreSql`, `Microsoft.AspNetCore.Mvc.Testing`.
- Java: `spring-kafka-test`, `org.testcontainers:kafka`, `org.testcontainers:postgresql`, Awaitility.
- So sánh với cách test RabbitMQ: [RabbitMQ bài 13](../09-rabbitmq/13-testing.md); test ASP.NET Core: [ASP.NET Core bài 13](../08-aspnet-core/13-testing.md).

---

## 📚 Lý thuyết

### 1. Kim tự tháp kiểm thử cho ứng dụng Kafka

```
                 ▲  chaos / end-to-end (ít, chạy theo lịch)
                ▲▲▲ tích hợp với broker thật (Testcontainers): producer, consumer, DLT, transaction
              ▲▲▲▲▲▲ hợp đồng: schema compatibility, serialize round-trip, Pact message
           ▲▲▲▲▲▲▲▲▲▲ unit: handler, state machine, classifier lỗi, ánh xạ event ↔ domain (KHÔNG Kafka)
```

| Tầng | Kiểm tra | Tốc độ |
|---|---|---|
| Unit | Handler nhận một message và gọi đúng nghiệp vụ; `FailureClassifier` ([bài 7](07-error-handling-retry-dlt.md)); state machine đơn hàng; idempotency với repository giả | Mili giây |
| Hợp đồng | Schema mới tương thích với version đang chạy ([bài 9](09-schema-event-design.md)); serialize/deserialize khứ hồi; consumer chịu được trường lạ | Giây |
| Tích hợp | Cấu hình client thật (serializer, commit, `read_committed`), đường retry/DLT, idempotency với DB thật | Vài giây mỗi test |
| Chaos / E2E | Broker chết, consumer bị kill, rebalance khi deploy | Phút |

Thiết kế code sao cho handler **tách khỏi** vòng lặp consumer (như `IKafkaMessageHandler<T>` ở [bài 11](11-dotnet-confluent-kafka.md), listener mỏng gọi service ở [bài 10](10-spring-kafka.md)): phần lớn test là unit test thuần.

### 2. Chọn broker cho test

| Lựa chọn | Ưu | Nhược |
|---|---|---|
| **Testcontainers Kafka** (image `apache/kafka` hoặc `confluentinc/cp-kafka`, KRaft) | Broker thật, cùng hành vi production; dùng được cho .NET và Java | Cần Docker; khởi động vài giây |
| `@EmbeddedKafka` (spring-kafka-test) | Chạy trong JVM, nhanh, không cần Docker | Chỉ Java; dễ lệch cấu hình với production (thiếu Schema Registry, khác phiên bản) |
| Redpanda container | Khởi động rất nhanh, tương thích giao thức Kafka | Không phải Apache Kafka; vài khác biệt hành vi (transaction, cấu hình) |
| Mock producer/consumer (`MockProducer`, `MockConsumer` của Java) | Rất nhanh | Không kiểm tra được cấu hình thật; chỉ hợp cho unit test lớp bọc client |

Khuyến nghị: **Testcontainers** cho test tích hợp ở cả hai nhánh, dùng **cùng phiên bản Kafka** với production; `@EmbeddedKafka` cho vài test nhanh của Spring khi không cần registry.

### 3. Cô lập test

| Nguồn nhiễu | Cách cô lập |
|---|---|
| Bản ghi của test khác trong cùng topic | Mỗi test một **topic có hậu tố ngẫu nhiên** (`orders-{guid}`), hoặc ít nhất mỗi lớp test một topic |
| Offset của group dùng chung | Mỗi test một **group id** riêng |
| Dữ liệu DB | Transaction rollback, hoặc xóa bảng, hoặc schema/DB riêng mỗi lớp test |
| Container khởi động lâu | **Một container cho cả bộ test** (fixture dùng chung / static container), không khởi động lại mỗi test |

Khi ứng dụng đọc tên topic từ cấu hình, test chỉ việc ghi đè cấu hình bằng tên topic ngẫu nhiên.

### 4. Chờ bất đồng bộ

Kafka là bất đồng bộ: test gửi bản ghi rồi phải **chờ** kết quả. Quy tắc:
- **Không `sleep` cố định.** Dùng **poll có timeout**: kiểm tra điều kiện lặp lại mỗi 100–200 ms, tối đa N giây. Java: **Awaitility**; C#: helper `Eventually` (dưới đây) hoặc thư viện tương tự.
- **Kiểm tra "không xảy ra"** (ví dụ "bản ghi trùng không tạo email thứ hai"): không thể chờ vô hạn; chờ một khoảng **có giới hạn** *sau khi* một bản ghi đánh dấu (sentinel) gửi sau đã được xử lý. Vì consumer xử lý tuần tự theo partition, khi sentinel (cùng key) đã xong thì bản ghi trùng gửi trước nó chắc chắn đã được xử lý.
- Timeout rộng rãi (10–30 s) để CI chậm không làm test đỏ; test vẫn nhanh vì thoát ngay khi điều kiện đúng.

### 5. Cần test những gì?

| Hành vi | Cách test |
|---|---|
| Producer gửi đúng topic, **key**, **header** (`event-id`, `event-type`, `traceparent`) | Consumer test đọc topic và kiểm tra |
| Consumer xử lý và **commit sau xử lý** | Handler ném lỗi lần đầu → bản ghi được xử lý lại (hoặc vào retry) |
| **Idempotency** | Gửi cùng `event-id` hai lần → tác dụng phụ một lần |
| **Retry/DLT** | Handler lỗi vĩnh viễn → bản ghi trong `.dlt` với header `x-exception-class`, `x-original-*` |
| **Poison pill** | Gửi byte không phải JSON/Protobuf → vào DLT, consumer vẫn xử lý bản ghi sau |
| **Thứ tự theo key** | Gửi `placed`, `paid`, `shipped` cùng key → handler nhận đúng thứ tự |
| **Transaction** | Abort → consumer `read_committed` không thấy bản ghi ([bài 8](08-exactly-once-transactions.md)) |
| Rebalance | Hai consumer cùng group, tắt một → mọi bản ghi vẫn được xử lý, không mất |
| Outbox | Rollback transaction nghiệp vụ → không có dòng outbox; relay/connector gửi đúng ([bài 12](12-outbox-cdc-connect.md)) |

### 6. Kiểm thử hợp đồng

- **Schema compatibility** trong CI của repo hợp đồng ([bài 9](09-schema-event-design.md), mục 9): chặn thay đổi phá vỡ trước khi tới production.
- **Serialize khứ hồi**: producer serializer + consumer deserializer thật, qua Schema Registry container. Java serializer của Confluent hỗ trợ `schema.registry.url=mock://<scope>` (registry giả trong bộ nhớ) cho test nhanh.
- **Tolerant reader**: test consumer với bản ghi có trường mới / loại event mới (thêm vào `oneof`) → không lỗi.
- **Pact (message pact)**: consumer định nghĩa message mong đợi, producer xác minh mình tạo ra message thỏa hợp đồng; hỗ trợ cả JVM và .NET (PactNet). Hữu ích khi dùng JSON không có registry.

### 7. Chaos test

| Kịch bản | Cách tạo |
|---|---|
| Broker không phản hồi | `docker pause <container>` / Testcontainers `getDockerClient().pauseContainerCmd(...)`; bỏ pause sau N giây |
| Consumer bị kill giữa chừng | Dừng host/ứng dụng trong test (dispose `WebApplicationFactory`, đóng Spring context) rồi khởi động lại |
| Mạng chậm, mất gói | Toxiproxy đặt giữa ứng dụng và broker (phải cấu hình `advertised.listeners` trỏ qua proxy, [bài 2](02-setup-tools.md), mục 1) |
| Cluster mất một broker | Compose ba node ([bài 2](02-setup-tools.md)), `docker stop kafka-2` |

Kiểm tra sau chaos: **không mất** (mọi sự kiện có tác dụng phụ), **không trùng tác dụng phụ** (nhờ idempotency).

---

## 💻 Code: C#

### Fixture dùng chung: Kafka + PostgreSQL

```csharp
public sealed class KafkaFixture : IAsyncLifetime
{
    // Cùng phiên bản Kafka với production; Testcontainers.Kafka hỗ trợ image Confluent và (các bản mới) apache/kafka
    public KafkaContainer Kafka { get; } = new KafkaBuilder().WithImage("confluentinc/cp-kafka:7.9.0").Build();
    public PostgreSqlContainer Postgres { get; } = new PostgreSqlBuilder().WithImage("postgres:17").Build();

    public string BootstrapServers => Kafka.GetBootstrapAddress();

    public async Task InitializeAsync() => await Task.WhenAll(Kafka.StartAsync(), Postgres.StartAsync());
    public async Task DisposeAsync() => await Task.WhenAll(Kafka.DisposeAsync().AsTask(), Postgres.DisposeAsync().AsTask());

    // Tạo topic có hậu tố ngẫu nhiên: "orders" → "orders-3f2a..."
    public Task<string> CreateTopicAsync(string prefix, int partitions = 3) =>
        CreateTopicNamedAsync($"{prefix}-{Guid.NewGuid():N}", partitions);

    public async Task<string> CreateTopicNamedAsync(string name, int partitions = 3)
    {
        using var admin = new AdminClientBuilder(new AdminClientConfig { BootstrapServers = BootstrapServers }).Build();
        await admin.CreateTopicsAsync([new TopicSpecification { Name = name, NumPartitions = partitions, ReplicationFactor = 1 }]);
        return name;
    }
}

[CollectionDefinition(nameof(KafkaCollection))]
public sealed class KafkaCollection : ICollectionFixture<KafkaFixture>;   // một bộ container cho mọi lớp test trong collection
```

### Helper: chờ có timeout và đọc topic

```csharp
public static class Eventually
{
    public static async Task AssertAsync(Func<Task> assertion, TimeSpan? timeout = null, TimeSpan? interval = null)
    {
        var deadline = DateTime.UtcNow + (timeout ?? TimeSpan.FromSeconds(20));
        while (true)
        {
            try { await assertion(); return; }
            catch (Exception) when (DateTime.UtcNow < deadline)
            {
                await Task.Delay(interval ?? TimeSpan.FromMilliseconds(200));
            }
        }
    }
}

public static class TopicReader
{
    // Đọc topic từ đầu cho tới khi có đủ `count` bản ghi hoặc hết thời gian
    public static List<ConsumeResult<string, byte[]>> ReadAll(string bootstrap, string topic, int count, TimeSpan timeout)
    {
        using var consumer = new ConsumerBuilder<string, byte[]>(new ConsumerConfig
        {
            BootstrapServers = bootstrap,
            GroupId = $"test-reader-{Guid.NewGuid():N}",
            AutoOffsetReset = AutoOffsetReset.Earliest,
            EnableAutoCommit = false,
        }).Build();
        consumer.Subscribe(topic);

        var result = new List<ConsumeResult<string, byte[]>>();
        var deadline = DateTime.UtcNow + timeout;
        while (result.Count < count && DateTime.UtcNow < deadline)
            if (consumer.Consume(TimeSpan.FromMilliseconds(200)) is { } r) result.Add(r);
        consumer.Close();
        return result;
    }
}
```

### Unit test: handler không cần Kafka

```csharp
public class ReserveStockHandlerTests
{
    [Fact]
    public async Task Duplicate_event_reserves_stock_only_once()
    {
        await using var db = TestDb.CreateInMemorySqlite();             // hoặc PostgreSQL container nếu dùng SQL đặc thù
        db.Stocks.Add(new Stock("b-7", available: 10));
        await db.SaveChangesAsync();

        var handler = new ReserveStockHandler(db, TimeProvider.System);
        var evt = new OrderPlacedV1("order-1", "c-42", [new OrderLineV1("b-7", 2, 175_000)], 350_000, DateTimeOffset.UtcNow);
        var ctx = new KafkaMessageContext("t", 0, 0, "order-1", EventId: "evt-1", EventType: "order.placed.v1");

        await handler.HandleAsync(evt, ctx, CancellationToken.None);
        await handler.HandleAsync(evt, ctx, CancellationToken.None);    // cùng event-id

        (await db.Stocks.SingleAsync()).Reserved.Should().Be(2);
    }
}
```

> Handler ở [bài 11](11-dotnet-confluent-kafka.md) dùng SQL đặc thù PostgreSQL (`ON CONFLICT`); khi đó dùng PostgreSQL container thay cho SQLite, test vẫn nhanh vì không cần Kafka.

### Integration test: ứng dụng thật + Kafka thật

```csharp
[Collection(nameof(KafkaCollection))]
public sealed class InventoryConsumerTests(KafkaFixture fx) : IAsyncLifetime
{
    private WebApplicationFactory<Program> _app = null!;
    private string _topic = null!, _dlt = null!;

    public async Task InitializeAsync()
    {
        _topic = await fx.CreateTopicAsync("orders");
        _dlt = await fx.CreateTopicNamedAsync($"{_topic}.inventory-service.dlt");   // quy ước <topic>.<group>.dlt (bài 7)

        _app = new WebApplicationFactory<Program>().WithWebHostBuilder(b => b.UseSetting("Kafka:BootstrapServers", fx.BootstrapServers)
            .UseSetting("Kafka:Topics:OrderPlaced", _topic)
            .UseSetting("Kafka:GroupId", $"inventory-{Guid.NewGuid():N}")
            .UseSetting("ConnectionStrings:Inventory", fx.Postgres.GetConnectionString()));
        _ = _app.Server;                                                 // khởi động host → consumer bắt đầu chạy
        await TestDb.MigrateAndSeedAsync(_app.Services, ("b-7", 10));
    }

    public async Task DisposeAsync() => await _app.DisposeAsync();

    [Fact]
    public async Task Reserves_stock_and_ignores_duplicate()
    {
        var evt = OrderPlacedJson("order-1", ("b-7", 2));
        await ProduceAsync("order-1", evt, eventId: "evt-1");
        await ProduceAsync("order-1", evt, eventId: "evt-1");           // trùng
        await ProduceAsync("order-1", OrderPlacedJson("order-1", ("b-7", 0)), eventId: "evt-sentinel");   // sentinel cùng key

        await Eventually.AssertAsync(async () =>
            (await ProcessedEventIdsAsync()).Should().Contain("evt-sentinel"));   // sentinel xong ⇒ hai bản trước đã xong

        (await ReservedAsync("b-7")).Should().Be(2);                    // không phải 4
    }

    [Fact]
    public async Task Poison_pill_goes_to_dlt_and_consumer_continues()
    {
        await ProduceRawAsync("order-2", "{ not json"u8.ToArray(), eventId: "evt-bad");
        await ProduceAsync("order-3", OrderPlacedJson("order-3", ("b-7", 1)), eventId: "evt-good");

        var dead = TopicReader.ReadAll(fx.BootstrapServers, _dlt, count: 1, TimeSpan.FromSeconds(20));
        dead.Should().ContainSingle();
        Header(dead[0], "x-exception-class").Should().Contain("JsonException");
        Header(dead[0], "x-original-topic").Should().Be(_topic);

        await Eventually.AssertAsync(async () => (await ReservedAsync("b-7")).Should().Be(1));
    }

    // ProduceAsync, ProduceRawAsync, ProcessedEventIdsAsync, ReservedAsync, Header: helper ngắn, lược bỏ
}
```

> `RetryRouter` ([bài 7](07-error-handling-retry-dlt.md)) tạo tên DLT theo quy ước `<topic>.<group>.dlt`; trong test, group là `inventory-service` (router được đăng ký với tên group cố định ở `Program.cs`), còn group id của consumer là ngẫu nhiên để offset không lẫn giữa các lần chạy. Ý tưởng chính của ví dụ: **topic, group và DB riêng cho mỗi lớp test; chờ bằng điều kiện; sentinel để kiểm tra "không xảy ra"**.

### Test thứ tự theo key

```csharp
[Fact]
public async Task Events_of_same_order_are_handled_in_order()
{
    var recorder = _app.Services.GetRequiredService<RecordingHandler>();   // handler test ghi lại thứ tự nhận
    foreach (var type in new[] { "placed", "paid", "shipped" })
        await ProduceAsync("order-9", Event("order-9", type), eventId: $"evt-9-{type}");

    await Eventually.AssertAsync(() =>
    {
        recorder.TypesFor("order-9").Should().Equal("placed", "paid", "shipped");
        return Task.CompletedTask;
    });
}
```

---

## 💻 Code: Java

### Spring Boot + Testcontainers với `@ServiceConnection`

```java
@SpringBootTest
@Testcontainers
class ShippingListenerIT {

    @Container
    @ServiceConnection                                         // Spring Boot tự đặt spring.kafka.bootstrap-servers
    static KafkaContainer kafka = new KafkaContainer(DockerImageName.parse("apache/kafka:4.1.0"));   // org.testcontainers.kafka.KafkaContainer

    @Container
    @ServiceConnection
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:17");

    @Autowired KafkaTemplate<String, byte[]> kafkaTemplate;
    @Autowired ShipmentRepository shipments;
    @MockitoBean CarrierClient carrier;                        // API hãng vận chuyển: giả lập

    @Test
    void createsShipmentOnceForDuplicatePaidEvents() {
        when(carrier.createShipment(any())).thenReturn(new CarrierShipment("SHP-1"));
        byte[] paid = OrderEvents.paid("order-1").toByteArray();

        send("order-1", paid, "evt-1");
        send("order-1", paid, "evt-1");                        // trùng
        send("order-1", OrderEvents.shipped("order-1").toByteArray(), "evt-sentinel");

        await().atMost(Duration.ofSeconds(20)).untilAsserted(() ->
                assertThat(processedEvents.exists("shipping-service", "evt-sentinel")).isTrue());

        assertThat(shipments.countByOrderId("order-1")).isEqualTo(1);
        verify(carrier, times(1)).createShipment(any());
    }

    @Test
    void permanentFailureGoesToDlt() {
        when(carrier.createShipment(any())).thenThrow(new InvalidAddressException("bad postal code"));
        send("order-2", OrderEvents.paid("order-2").toByteArray(), "evt-2");

        try (Consumer<String, byte[]> c = testConsumer("sales.order-events.v2.shipping-service.dlt")) {
            ConsumerRecord<String, byte[]> dead = KafkaTestUtils.getSingleRecord(c,
                    "sales.order-events.v2.shipping-service.dlt", Duration.ofSeconds(20));
            assertThat(dead.key()).isEqualTo("order-2");
            assertThat(new String(dead.headers().lastHeader(KafkaHeaders.DLT_EXCEPTION_FQCN).value()))
                    .contains("InvalidAddressException");
        }
    }

    private void send(String key, byte[] value, String eventId) {
        var record = new ProducerRecord<>("sales.order-events.v2", key, value);
        record.headers().add("event-id", eventId.getBytes(StandardCharsets.UTF_8));
        kafkaTemplate.send(record).join();
    }

    private Consumer<String, byte[]> testConsumer(String topic) {
        Map<String, Object> props = KafkaTestUtils.consumerProps(kafka.getBootstrapServers(), "it-" + UUID.randomUUID(), "false");
        props.put(ConsumerConfig.AUTO_OFFSET_RESET_CONFIG, "earliest");
        var consumer = new DefaultKafkaConsumerFactory<>(props, new StringDeserializer(), new ByteArrayDeserializer()).createConsumer();
        consumer.subscribe(List.of(topic));
        return consumer;
    }
}
```

> `@ServiceConnection` cho Kafka container có từ Spring Boot 3.1; hỗ trợ lớp `org.testcontainers.kafka.KafkaContainer` (module mới, image `apache/kafka`) ở các bản Boot gần đây. Nếu phiên bản của bạn chưa hỗ trợ, dùng `@DynamicPropertySource` đặt `spring.kafka.bootstrap-servers = kafka.getBootstrapServers()`.

### Test transaction: abort không lộ ra cho `read_committed`

```java
@Test
void abortedTransactionIsInvisibleToReadCommitted() {
    Map<String, Object> pp = KafkaTestUtils.producerProps(kafka.getBootstrapServers());
    pp.put(ProducerConfig.TRANSACTIONAL_ID_CONFIG, "tx-test-" + UUID.randomUUID());
    try (var producer = new KafkaProducer<>(pp, new StringSerializer(), new StringSerializer())) {
        producer.initTransactions();
        producer.beginTransaction();
        producer.send(new ProducerRecord<>("tx-topic", "k", "aborted"));
        producer.abortTransaction();

        producer.beginTransaction();
        producer.send(new ProducerRecord<>("tx-topic", "k", "committed"));
        producer.commitTransaction();
    }

    Map<String, Object> cp = KafkaTestUtils.consumerProps(kafka.getBootstrapServers(), "rc-" + UUID.randomUUID(), "false");
    cp.put(ConsumerConfig.ISOLATION_LEVEL_CONFIG, "read_committed");
    cp.put(ConsumerConfig.AUTO_OFFSET_RESET_CONFIG, "earliest");
    try (var consumer = new KafkaConsumer<>(cp, new StringDeserializer(), new StringDeserializer())) {
        consumer.subscribe(List.of("tx-topic"));
        var values = KafkaTestUtils.getRecords(consumer, Duration.ofSeconds(10)).records("tx-topic");
        assertThat(values).extracting(ConsumerRecord::value).containsExactly("committed");
    }
}
```

### Test nhanh với `@EmbeddedKafka` và registry giả

```java
@SpringBootTest(properties = {
        "spring.kafka.bootstrap-servers=${spring.embedded.kafka.brokers}",
        "spring.kafka.properties.schema.registry.url=mock://shipping-tests",   // registry trong bộ nhớ của serializer Confluent
        "spring.kafka.properties.auto.register.schemas=true"                   // test: cho phép tự đăng ký vào registry giả
})
@EmbeddedKafka(partitions = 3, topics = "sales.order-events.v2")
class OrderEventSerdeTest {
    @Autowired KafkaTemplate<String, OrderEvent> kafka;

    @Test
    void roundTripsOrderEventThroughProtobufSerde() { /* gửi OrderEvent, đọc lại bằng KafkaProtobufDeserializer, so sánh */ }
}
```

`mock://` giúp test serde mà không cần container registry; **không** thay thế được test tương thích schema với registry thật trong CI.

### Unit test thuần (không Spring, không Kafka)

```java
class OrderStateMachineTest {
    @ParameterizedTest
    @CsvSource({
        "PENDING,   PAID,       PAID",
        "CANCELLED, PAID,       CANCELLED",   // thanh toán tới sau khi hủy: không đổi trạng thái (phát refund)
        "PAID,      CANCELLED,  PAID",        // sự kiện tới muộn: bỏ qua
    })
    void appliesTransitions(OrderStatus from, EventType event, OrderStatus expected) {
        var order = Order.withStatus(from);
        order.apply(event);
        assertThat(order.status()).isEqualTo(expected);
    }
}
```

---

## 🛒 Áp dụng vào bookstore

**Bộ test sau khi làm lại:**

| Tầng | C# | Java | Thời gian trên CI |
|---|---|---|---|
| Unit | Handler, `FailureClassifier`, state machine | Như C# | < 30 s |
| Hợp đồng | Repo `bookstore-contracts`: lint + compatibility với registry staging | Như C# | < 1 phút |
| Tích hợp | Testcontainers Kafka + PostgreSQL + Schema Registry, một bộ container cho cả assembly | Testcontainers + `@ServiceConnection`, container static | ~4 phút |
| Chaos | Hằng đêm: compose ba node, pause broker, kill consumer, đối chiếu tổng tồn kho/đơn | Như C# | ~15 phút |

**Quy ước test Kafka (ghi trong CONTRIBUTING):**
1. Không `sleep` cố định; dùng `Eventually` / Awaitility, timeout 20 s.
2. Mỗi lớp test: topic và group id có hậu tố ngẫu nhiên; ứng dụng đọc tên topic từ cấu hình.
3. Test "không xảy ra" luôn dùng sentinel cùng key.
4. Mỗi consumer có tối thiểu các test: xử lý thành công, trùng `event-id`, lỗi vĩnh viễn vào DLT, poison pill.
5. Container dùng **cùng phiên bản** Kafka và Schema Registry với production.

Kết quả: thời gian chạy bộ test từ 20 phút xuống khoảng 6 phút; tỉ lệ test đỏ ngẫu nhiên trên CI từ khoảng 8% số lần chạy xuống gần 0.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| `sleep` cố định chờ consumer | Test chậm và đỏ ngẫu nhiên | Chờ theo điều kiện có timeout |
| Dùng chung topic/group giữa các test | Test đọc bản ghi của test khác | Topic/group ngẫu nhiên mỗi test hoặc lớp |
| Khởi động container cho mỗi test | Bộ test rất chậm | Fixture/static container dùng chung |
| Test với JSON trong khi production dùng Protobuf + registry | Lỗi serde chỉ lộ ra sau deploy | Test tích hợp với serde và registry thật (hoặc `mock://` cho Java) |
| Phiên bản Kafka trong test khác production | Hành vi khác (giao thức rebalance, mặc định) | Cùng phiên bản |
| Chỉ test đường "thành công" | Retry/DLT/idempotency hỏng mà không biết | Test trùng, lỗi vĩnh viễn, poison pill |
| Kiểm tra "không xảy ra" bằng cách chờ X giây | Chậm và không chắc chắn | Sentinel cùng key |
| Đặt hết logic trong listener/vòng lặp consumer | Không unit test được | Handler tách riêng, listener mỏng |
| `auto.offset.reset=latest` cho consumer của test | Bỏ lỡ bản ghi gửi trước khi consumer được giao partition | `earliest` cho group test mới |

---

## 💼 Câu hỏi phỏng vấn

**1. Bạn kiểm thử một consumer Kafka như thế nào?**
<details><summary>Đáp án</summary>

Tách logic xử lý thành handler để unit test không cần Kafka (nghiệp vụ, idempotency, phân loại lỗi). Test tích hợp với broker thật bằng Testcontainers: gửi bản ghi, chờ theo điều kiện có timeout, kiểm tra tác dụng phụ; thêm test cho bản ghi trùng, lỗi vĩnh viễn vào DLT, poison pill, thứ tự theo key. Cô lập bằng topic và group riêng cho mỗi test. Kiểm thử hợp đồng schema trong CI.
</details>

**2. Testcontainers hay `@EmbeddedKafka`?**
<details><summary>Đáp án</summary>

`@EmbeddedKafka` chạy trong JVM nên nhanh, không cần Docker, hợp với test Spring đơn giản; nhưng chỉ dành cho Java và dễ lệch cấu hình với production. Testcontainers chạy broker thật cùng phiên bản production, dùng được cho mọi ngôn ngữ, kèm Schema Registry, PostgreSQL; chậm hơn khi khởi động nhưng chia sẻ container giữa các test giảm được chi phí. Test tích hợp quan trọng nên dùng Testcontainers.
</details>

**3. Vì sao không nên dùng `Thread.sleep` trong test Kafka? Thay bằng gì?**
<details><summary>Đáp án</summary>

Thời gian xử lý thay đổi theo môi trường: sleep ngắn thì test đỏ ngẫu nhiên trên CI chậm, sleep dài thì bộ test chậm. Thay bằng chờ theo điều kiện: kiểm tra lặp lại theo chu kỳ ngắn và dừng ngay khi điều kiện đúng hoặc hết timeout (Awaitility ở Java, helper tương tự ở C#).
</details>

**4. Làm sao test rằng bản ghi trùng không tạo tác dụng phụ thứ hai?**
<details><summary>Đáp án</summary>

Gửi hai bản ghi cùng `event-id`, sau đó gửi một bản ghi sentinel cùng key. Vì consumer xử lý tuần tự trong partition, khi sentinel đã được xử lý thì hai bản ghi trước chắc chắn đã xong. Chờ sentinel theo điều kiện, rồi kiểm tra tác dụng phụ chỉ xảy ra một lần.
</details>

**5. Kiểm thử hợp đồng message giữa các team bằng cách nào?**
<details><summary>Đáp án</summary>

Với Schema Registry: kiểm tra tương thích schema mới với các version đang chạy ngay trong CI của repo hợp đồng, và test serialize khứ hồi bằng serde thật. Với JSON không registry: consumer-driven contract (Pact message pact) để producer xác minh message mình tạo thỏa kỳ vọng của consumer. Thêm test tolerant reader: consumer không lỗi khi gặp trường hoặc loại event mới.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Viết unit test cho `FailureClassifier` ([bài 7](07-error-handling-retry-dlt.md)) và state machine đơn hàng, không dùng Kafka.
2. Dựng `KafkaFixture` (C#) hoặc lớp test với `@ServiceConnection` (Java); viết test gửi một bản ghi và kiểm tra key, header ở phía đọc.

**Trung bình**
3. Viết bốn test tích hợp cho một consumer: thành công, trùng `event-id` (dùng sentinel), lỗi vĩnh viễn vào DLT, poison pill.
4. Thay toàn bộ `sleep` trong một bộ test có sẵn bằng chờ theo điều kiện; đo thời gian chạy trước và sau.

**Nâng cao**
5. Viết test rebalance: hai instance consumer cùng group, gửi 1.000 bản ghi, tắt một instance giữa chừng; kiểm tra mọi bản ghi được xử lý và không có tác dụng phụ trùng.
6. Viết chaos test: pause container Kafka 30 giây trong khi OrderService đang nhận đơn (outbox, [bài 12](12-outbox-cdc-connect.md)); sau khi bỏ pause, kiểm tra số sự kiện trên topic bằng số đơn trong DB.

---

## 🔗 Tài liệu tham khảo

- [Testcontainers for .NET: Kafka](https://dotnet.testcontainers.org/modules/kafka/) · [Testcontainers for Java: Kafka](https://java.testcontainers.org/modules/kafka/)
- [Spring Kafka: Testing applications (EmbeddedKafka, KafkaTestUtils)](https://docs.spring.io/spring-kafka/reference/testing.html) · [Spring Boot: Testcontainers & @ServiceConnection](https://docs.spring.io/spring-boot/reference/testing/testcontainers.html)
- [Awaitility](http://www.awaitility.org/)
- [Pact: Message pact](https://docs.pact.io/getting_started/how_pact_works#non-http-testing-message-pact) · [PactNet](https://github.com/pact-foundation/pact-net)
- [Toxiproxy](https://github.com/Shopify/toxiproxy)
- Liên quan trong repo: [RabbitMQ bài 13: Kiểm thử](../09-rabbitmq/13-testing.md) · [ASP.NET Core bài 13: Testing](../08-aspnet-core/13-testing.md)
