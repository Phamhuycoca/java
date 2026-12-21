# Bài 13: Kiểm thử

> Chuyên đề: RabbitMQ · [← Bài trước](12-outbox-inbox.md) · [Roadmap](ROADMAP.md) · [Bài sau →](14-streams.md)

> **Bối cảnh:** Bộ test của `LoyaltyService` có 300 test, tất cả xanh, toàn bộ dùng mock `IChannel`. Thế mà ba sự cố gần nhất đều lọt lên production: (1) queue khai báo sai `x-dead-letter-routing-key`, message lỗi biến mất thay vì vào DLQ; (2) producer Spring đổi tên trường `customerId` thành `customer_id`, consumer C# nhận `null` và cộng điểm cho "khách 0"; (3) sau khi broker restart, consumer không tự kết nối lại vì một handler nuốt mất exception. Mock **không có** dead lettering, không có JSON của service khác, không có mất kết nối. Bài này xây một bộ test cho messaging gồm unit test, test tích hợp với RabbitMQ thật (Testcontainers), contract test giữa các service, và test sự cố.

## 🎯 Mục tiêu

- Phân tầng test cho hệ thống messaging: unit, tích hợp, contract, end-to-end.
- Viết unit test cho handler (idempotent, phân loại lỗi) mà **không cần broker**.
- Dùng **Testcontainers** để test với RabbitMQ thật ở cả .NET (xUnit) và Java (JUnit 5 + Spring Boot `@ServiceConnection`).
- Kiểm tra bất đồng bộ đúng cách: chờ có điều kiện (Awaitility, polling) thay vì `sleep`.
- Viết **contract test** cho message giữa producer và consumer khác ngôn ngữ.
- Test sự cố: mất kết nối, broker restart, bằng Toxiproxy.

## 🧰 Chuẩn bị

- Docker chạy được trên máy dev và CI.
- .NET: xUnit, `Testcontainers.RabbitMq`, `Microsoft.AspNetCore.Mvc.Testing`. Java: JUnit 5, `spring-boot-testcontainers`, `org.testcontainers:rabbitmq`, Awaitility.
- Kiến thức về test: [ASP.NET Core bài 13](../08-aspnet-core/13-testing.md).

---

## 📚 Lý thuyết

### 1. Kim tự tháp test cho messaging

| Tầng | Kiểm tra gì | Công cụ | Số lượng |
|---|---|---|---|
| **Unit** | Logic handler: tính điểm, idempotent, phân loại lỗi tạm thời/vĩnh viễn, ánh xạ message → lệnh nghiệp vụ | xUnit/JUnit, DB in-memory hoặc Testcontainers DB | Nhiều |
| **Tích hợp với broker thật** | Topology (exchange, binding, DLX, TTL), serialize, ack/nack, retry → DLQ, confirms/returns, outbox relay | Testcontainers RabbitMQ | Vừa phải |
| **Contract** | Producer và consumer hiểu message giống nhau (tên trường, kiểu, phiên bản) | JSON Schema từ AsyncAPI, message mẫu, Pact (message pact) | Mỗi loại message vài test |
| **End-to-end** | Luồng nghiệp vụ xuyên service (đặt hàng → email) | Docker Compose, môi trường staging | Ít |
| **Sự cố / hiệu năng** | Mất kết nối, broker restart, tải cao | Toxiproxy, PerfTest ([bài 2](02-setup-tools.md)) | Định kỳ |

**Đừng mock client RabbitMQ** để kiểm tra hành vi messaging. Mock chỉ xác nhận "code có gọi `BasicPublishAsync`", không xác nhận message thật sự tới đúng queue, DLX hoạt động, hay JSON đọc được. Hãy tách logic nghiệp vụ ra handler (unit test thuần), và test phần "ống nước" với broker thật.

### 2. Kiểm tra bất đồng bộ

Messaging là bất đồng bộ: publish xong, kết quả xuất hiện **sau** một khoảng thời gian không xác định.

| Cách | Đánh giá |
|---|---|
| `Thread.Sleep(2000)` rồi assert | ❌ Chậm khi đúng, vẫn lỗi ngẫu nhiên khi máy CI chậm |
| **Chờ có điều kiện**: kiểm tra lặp lại cho tới khi đúng hoặc hết thời gian | ✅ Nhanh khi đúng, có giới hạn khi sai |
| Tín hiệu từ code test (`TaskCompletionSource`, `CountDownLatch`) | ✅ Chính xác, cần móc vào handler |

Java có **Awaitility**; .NET tự viết một helper nhỏ (mục Code).

### 3. Testcontainers: những điều cần biết

- Khởi động container RabbitMQ mất vài giây: **dùng chung một container** cho cả lớp test hoặc cả bộ test (fixture), không tạo mới cho mỗi test.
- Tách dữ liệu giữa các test: mỗi test dùng **tên queue riêng** (thêm hậu tố ngẫu nhiên), hoặc vhost riêng, hoặc purge queue trước test.
- Dùng image **giống production** (`rabbitmq:4-management`), và nạp cùng definitions/policy nếu topology do hạ tầng quản lý ([bài 2](02-setup-tools.md)).
- **Restart container trong test** (`Stop`/`Start`) thường làm **đổi cổng** được map ra máy host, nên client không kết nối lại được địa chỉ cũ. Để test mất kết nối, dùng **Toxiproxy** chen giữa client và broker (mục 6).

### 4. Contract test cho message

Mục tiêu: phát hiện sự cố (2) ở phần Bối cảnh **trong CI**, trước khi deploy.

```
            ┌──────── repo hợp đồng chung (hoặc artifact được publish) ────────┐
            │ asyncapi.yaml  +  samples/sales.order-placed.v1/*.json            │
            └───────────────────────────────────────────────────────────────────┘
                     ▲ kiểm tra                                 ▲ kiểm tra
Producer (Java) ─────┘                                          └───── Consumer (C#)
 - message thật do code sinh ra                                  - deserialize mọi message mẫu
   phải hợp lệ với JSON Schema                                   - handler xử lý được (kể cả
 - mọi message mẫu là "đầu ra hợp lệ"                              bản thiếu trường tùy chọn)
```

- **Phía producer**: serialize sự kiện bằng đúng code/converter dùng ở production, validate với JSON Schema trích từ AsyncAPI ([bài 9](09-message-design.md)).
- **Phía consumer**: đọc mọi file mẫu (kể cả mẫu của phiên bản cũ còn hỗ trợ) bằng đúng cấu hình serialize production, chạy handler, assert kết quả.
- Thay đổi phá vỡ ở producer làm test của producer đỏ (schema không khớp), hoặc làm mẫu mới khiến test consumer đỏ.

Lựa chọn khác: **Pact** hỗ trợ "message pact": consumer khai báo message nó mong đợi, sinh ra file pact; producer xác minh nó tạo ra được message khớp. Mạnh khi nhiều consumer, nhưng thêm hạ tầng (Pact Broker).

### 5. Test framework riêng

- **Spring**: `spring-rabbit-test` cung cấp `@SpringRabbitTest` và `RabbitListenerTestHarness` (bọc listener bằng spy, chờ listener được gọi, bắt tham số/exception). Hữu ích khi muốn kiểm tra listener được gọi với đúng đối số.
- **MassTransit**: `AddMassTransitTestHarness` chạy bus **trong bộ nhớ**, kiểm tra `harness.Published.Any<T>()`, `harness.Consumed.Any<T>()`. Nhanh, nhưng không kiểm tra hành vi của RabbitMQ thật (topology, DLX, raw JSON); vẫn cần vài test Testcontainers.

### 6. Test sự cố với Toxiproxy

**Toxiproxy** là proxy TCP cho phép chèn sự cố: ngắt kết nối, thêm độ trễ, giới hạn băng thông. Testcontainers có module Toxiproxy cho cả .NET và Java.

```
Ứng dụng (test) ──▶ Toxiproxy (:8666) ──▶ RabbitMQ (container)
                       │ bật/tắt proxy, thêm "toxic" latency/timeout trong test
```

Kịch bản đáng test:
- Ngắt kết nối 10 giây khi consumer đang xử lý: consumer kết nối lại, message chưa ack được giao lại, không mất, không trùng tác dụng (nhờ idempotent).
- Ngắt khi producer đang publish có confirm: publisher báo lỗi/timeout, retry, outbox gửi bù.
- Thêm độ trễ 2 giây: timeout publish hoạt động, không treo request.

---

## 💻 Code

### Unit test handler (không cần broker)

**C# (xUnit)**

```csharp
public sealed class OrderPaidHandlerTests : IAsyncLifetime
{
    private readonly PostgreSqlContainer _pg = new PostgreSqlBuilder().WithImage("postgres:17").Build();
    private LoyaltyDb _db = null!;

    public async Task InitializeAsync()
    {
        await _pg.StartAsync();
        _db = new LoyaltyDb(new DbContextOptionsBuilder<LoyaltyDb>().UseNpgsql(_pg.GetConnectionString()).Options);
        await _db.Database.MigrateAsync();
    }

    public async Task DisposeAsync() => await _pg.DisposeAsync();

    [Fact]
    public async Task Cung_message_id_gui_hai_lan_chi_cong_diem_mot_lan()
    {
        var handler = new OrderPaidHandler(_db);
        var evt = new OrderPaidV1("1042", "7", TotalVnd: 570_000, PaidAt: DateTimeOffset.UtcNow);

        await handler.HandleAsync("msg-1", evt, CancellationToken.None);
        await handler.HandleAsync("msg-1", evt, CancellationToken.None);     // bản trùng

        var points = await _db.PointTransactions.Where(p => p.OrderId == "1042").SumAsync(p => p.Points);
        Assert.Equal(57, points);                                            // 570.000 / 10.000
    }
}
```

> Handler idempotent dựa vào `INSERT ... ON CONFLICT` của PostgreSQL ([bài 6](06-reliable-consuming.md)), nên test dùng PostgreSQL thật (Testcontainers) thay vì EF Core InMemory: InMemory không có ràng buộc unique và SQL thô.

### Tích hợp với RabbitMQ thật: .NET

Fixture dùng chung cho cả bộ test:

```csharp
public sealed class RabbitFixture : IAsyncLifetime
{
    public RabbitMqContainer Container { get; } = new RabbitMqBuilder()
        .WithImage("rabbitmq:4-management")
        .Build();

    public IConnection Connection { get; private set; } = null!;

    public async Task InitializeAsync()
    {
        await Container.StartAsync();
        var factory = new ConnectionFactory { Uri = new Uri(Container.GetConnectionString()) };
        Connection = await factory.CreateConnectionAsync("tests");
    }

    public async Task DisposeAsync()
    {
        await Connection.CloseAsync();
        await Container.DisposeAsync();
    }
}

[CollectionDefinition("rabbit")]
public sealed class RabbitCollection : ICollectionFixture<RabbitFixture>;
```

Helper chờ có điều kiện:

```csharp
public static class Eventually
{
    public static async Task<T> GetAsync<T>(Func<Task<T?>> probe, TimeSpan? timeout = null) where T : class
    {
        var deadline = DateTime.UtcNow + (timeout ?? TimeSpan.FromSeconds(10));
        while (DateTime.UtcNow < deadline)
        {
            if (await probe() is { } value) return value;
            await Task.Delay(100);
        }
        throw new TimeoutException("Điều kiện không thỏa trong thời gian chờ");
    }
}
```

Test: message lỗi vĩnh viễn phải vào DLQ, kèm header lỗi (bắt được sự cố (1)):

```csharp
[Collection("rabbit")]
public sealed class DeadLetterTests(RabbitFixture rabbit)
{
    [Fact]
    public async Task Message_json_sai_vao_dlq_kem_header_loi()
    {
        var queue = $"test.order-paid.{Guid.NewGuid():N}";                 // tên riêng cho test này
        await using var ch = await rabbit.Connection.CreateChannelAsync();
        await ch.ExchangeDeclareAsync("sales.events", ExchangeType.Topic, durable: true);
        await RetryTopology.DeclareWithRetryAsync(ch, queue, "sales.events", "order.paid",
            [TimeSpan.FromSeconds(1)]);                                    // topology thật của bài 7

        // chạy consumer thật trong test (hoặc khởi động cả app bằng WebApplicationFactory)
        await using var consumer = await TestConsumer.StartAsync(rabbit.Connection, queue);

        var props = new BasicProperties { MessageId = "bad-1", ContentType = "application/json" };
        await ch.BasicPublishAsync("sales.events", "order.paid", mandatory: true, props, "{ not json"u8.ToArray());

        var dead = await Eventually.GetAsync(async () => await ch.BasicGetAsync($"{queue}.dlq", autoAck: true));
        Assert.Equal("bad-1", dead.BasicProperties.MessageId);
        Assert.True(dead.BasicProperties.Headers!.ContainsKey("x-exception-type"));
    }
}
```

Test cả ứng dụng ASP.NET Core trỏ vào container:

```csharp
public sealed class LoyaltyApiFactory(RabbitFixture rabbit) : WebApplicationFactory<Program>
{
    protected override void ConfigureWebHost(IWebHostBuilder builder) =>
        builder.UseSetting("RabbitMq:Uri", rabbit.Container.GetConnectionString());
}
```

### Tích hợp với RabbitMQ thật: Java (Spring Boot)

```java
@SpringBootTest
@Testcontainers
class OrderPlacedListenerIT {

    @Container
    @ServiceConnection                                   // Spring Boot tự cấu hình spring.rabbitmq.* từ container
    static RabbitMQContainer rabbit = new RabbitMQContainer(DockerImageName.parse("rabbitmq:4-management"));

    @Container
    @ServiceConnection
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:17");

    @Autowired RabbitTemplate rabbitTemplate;
    @Autowired JdbcTemplate jdbc;

    @Test
    void ban_trung_khong_gui_email_hai_lan() {
        var event = new OrderPlacedV1("1042", "7", 570_000, OffsetDateTime.now(), List.of(), null);

        for (int i = 0; i < 2; i++) {
            rabbitTemplate.convertAndSend("sales.events", "order.placed", event, m -> {
                m.getMessageProperties().setMessageId("msg-1");                  // cùng message_id
                return m;
            });
        }

        await().atMost(Duration.ofSeconds(10)).untilAsserted(() ->
            assertThat(jdbc.queryForObject(
                "SELECT count(*) FROM sent_emails WHERE order_id = '1042'", Integer.class)).isEqualTo(1));

        // chờ thêm một chút để chắc bản trùng đã được xử lý (và bị bỏ qua)
        await().during(Duration.ofSeconds(2)).atMost(Duration.ofSeconds(3)).untilAsserted(() ->
            assertThat(jdbc.queryForObject(
                "SELECT count(*) FROM sent_emails WHERE order_id = '1042'", Integer.class)).isEqualTo(1));
    }

    @Test
    void loi_nghiep_vu_vao_dlq() {
        var invalid = new OrderPlacedV1("1043", "7", 0, OffsetDateTime.now(), List.of(), null);   // không có dòng hàng
        rabbitTemplate.convertAndSend("sales.events", "order.placed", invalid);

        Message dead = await().atMost(Duration.ofSeconds(10))
            .until(() -> rabbitTemplate.receive("notification.sales-order-placed.dlq"), Objects::nonNull);
        assertThat(new String(dead.getBody(), StandardCharsets.UTF_8)).contains("\"orderId\":\"1043\"");
    }
}
```

> 💡 Thêm `@DirtiesContext` hoặc dùng queue riêng nếu các test ảnh hưởng lẫn nhau; với Spring Boot, khai báo container `static` để dùng chung cho cả lớp, và cân nhắc Testcontainers "reuse" cho vòng lặp dev nhanh hơn.

### Contract test

**Phía producer (Java)**: message do code production sinh ra phải hợp lệ với schema:

```java
@Test
void order_placed_v1_dung_schema() throws Exception {
    var converter = new RabbitConfig().messageConverter(objectMapper);            // converter production
    Message msg = converter.toMessage(OrderPlacedV1Fixtures.typical(), new MessageProperties());

    JsonSchema schema = JsonSchemaFactory.getInstance(SpecVersion.VersionFlag.V202012)
        .getSchema(getClass().getResourceAsStream("/contracts/sales.order-placed.v1.schema.json"));
    Set<ValidationMessage> errors = schema.validate(objectMapper.readTree(msg.getBody()));

    assertThat(errors).isEmpty();
}
```

**Phía consumer (C#)**: mọi message mẫu đọc được và xử lý được:

```csharp
public static IEnumerable<object[]> Samples() =>
    Directory.GetFiles("contracts/samples/sales.order-placed.v1", "*.json").Select(f => new object[] { f });

[Theory]
[MemberData(nameof(Samples))]
public void Doc_duoc_moi_message_mau(string file)
{
    var evt = JsonSerializer.Deserialize<OrderPlacedV1>(File.ReadAllBytes(file), MessageJson.Options);

    Assert.NotNull(evt);
    Assert.False(string.IsNullOrEmpty(evt!.CustomerId));           // bắt đúng sự cố customerId → customer_id
    Assert.True(evt.TotalVnd >= 0);
}
```

Thư mục `contracts/` lấy từ repo hợp đồng chung (git submodule, package nội bộ, hoặc artifact CI) để cả hai phía dùng **cùng một bản**.

### Test mất kết nối với Toxiproxy (Java)

```java
@Container static ToxiproxyContainer toxiproxy = new ToxiproxyContainer("ghcr.io/shopify/toxiproxy:2.9.0")
        .withNetwork(network);
// rabbit cũng nằm trong `network` với alias "rabbitmq"

@Test
void consumer_tu_ket_noi_lai_sau_khi_mat_mang() throws Exception {
    var client = new ToxiproxyClient(toxiproxy.getHost(), toxiproxy.getControlPort());
    Proxy proxy = client.createProxy("rabbit", "0.0.0.0:8666", "rabbitmq:5672");
    // ứng dụng kết nối tới toxiproxy.getHost():toxiproxy.getMappedPort(8666)

    publishOrders(1, 50);
    proxy.disable();                                   // cắt mạng
    Thread.sleep(10_000);                              // chủ đích giữ mất kết nối 10 giây (đây là kịch bản, không phải chờ kết quả)
    proxy.enable();
    publishOrders(51, 100);

    await().atMost(Duration.ofSeconds(60)).untilAsserted(() ->
        assertThat(countDistinctProcessedOrders()).isEqualTo(100));
}
```

(Đoạn trên là phác thảo; `publishOrders`, `countDistinctProcessedOrders` là helper của bạn. Bên .NET có package `Testcontainers.Toxiproxy` tương tự.)

---

## 🛒 Áp dụng vào bookstore: kế hoạch test

| Sự cố đã gặp | Test chặn được | Tầng |
|---|---|---|
| Sai `x-dead-letter-routing-key`, message lỗi biến mất | `Message_json_sai_vao_dlq_kem_header_loi` | Tích hợp (Testcontainers) |
| `customerId` → `customer_id` | Contract test producer (schema) + consumer (mẫu) | Contract |
| Consumer không kết nối lại sau khi broker restart | Toxiproxy cắt mạng, kiểm tra xử lý đủ 100 đơn | Sự cố |
| Cộng điểm hai lần | `Cung_message_id_gui_hai_lan_chi_cong_diem_mot_lan` | Unit (DB thật) |
| Outbox không gửi bù khi broker sập | Tắt proxy trong lúc tạo đơn, bật lại, kiểm tra đủ sự kiện | Sự cố |
| Topology lệch giữa môi trường | Nạp `definitions.json` vào container test, chạy test tích hợp trên đó | Tích hợp |

Trong CI:
- Unit + contract: mỗi commit.
- Tích hợp Testcontainers: mỗi pull request (vài phút).
- Sự cố (Toxiproxy) và hiệu năng (PerfTest): hằng đêm hoặc trước release.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Mock client RabbitMQ để "test messaging" | Test xanh nhưng topology/DLX/JSON sai vẫn lọt | Broker thật (Testcontainers) cho phần ống nước; unit test cho logic |
| `Thread.Sleep` để chờ kết quả | Test chậm và chập chờn | Chờ có điều kiện (Awaitility, `Eventually`) |
| Tạo container mới cho mỗi test | Bộ test chậm vài phút | Fixture dùng chung; queue riêng cho từng test |
| Các test dùng chung tên queue | Test ảnh hưởng nhau, lỗi ngẫu nhiên | Hậu tố ngẫu nhiên, purge, hoặc vhost riêng |
| Image test khác production (`rabbitmq:3`) | Hành vi khác (mirroring, mặc định delivery-limit...) | Cùng phiên bản chính, cùng definitions/policy |
| Restart container để test mất kết nối | Cổng đổi, test sai lý do | Toxiproxy |
| Chỉ assert "đã nhận" mà không assert "không trùng" | Lỗi trùng lọt qua | Assert số lần tác dụng phụ, chờ thêm một khoảng `during` |
| Contract chỉ nằm trong code producer | Consumer không biết thay đổi | Repo/artefact hợp đồng chung, cả hai phía cùng kiểm tra |
| EF Core InMemory cho handler dùng SQL/unique constraint | Test không phản ánh DB thật | PostgreSQL Testcontainers |

---

## 💼 Câu hỏi phỏng vấn

**1. Vì sao không nên mock client RabbitMQ khi test messaging?**
<details><summary>Đáp án</summary>

Mock chỉ xác nhận code gọi API, không mô phỏng hành vi của broker: định tuyến theo binding, dead lettering, TTL, delivery limit, confirms/returns, serialize giữa các ngôn ngữ, mất kết nối. Tách logic nghiệp vụ ra handler để unit test, và test phần tích hợp với broker thật bằng Testcontainers.
</details>

**2. Kiểm tra kết quả bất đồng bộ thế nào cho đúng?**
<details><summary>Đáp án</summary>

Chờ có điều kiện: kiểm tra lặp lại trong một khoảng thời gian tối đa (Awaitility `untilAsserted`, helper polling), hoặc dùng tín hiệu (latch, TaskCompletionSource) từ handler. Để kiểm tra "không xảy ra thêm" (không trùng), assert điều kiện giữ nguyên trong một khoảng (`during`). Tránh `sleep` cố định.
</details>

**3. Contract test cho message là gì? Làm thế nào khi producer và consumer khác ngôn ngữ?**
<details><summary>Đáp án</summary>

Kiểm tra producer và consumer thống nhất về định dạng message. Dùng hợp đồng chung độc lập ngôn ngữ (JSON Schema/AsyncAPI + message mẫu) đặt ở repo/artefact chung: producer validate message do code production sinh ra với schema; consumer deserialize và xử lý mọi mẫu bằng cấu hình production. Có thể dùng Pact message pact khi có Pact Broker.
</details>

**4. Làm sao test hành vi khi mất kết nối tới RabbitMQ?**
<details><summary>Đáp án</summary>

Chèn Toxiproxy giữa ứng dụng và broker (Testcontainers có module), tắt/bật proxy hoặc thêm độ trễ trong test, rồi kiểm tra ứng dụng kết nối lại, message chưa ack được giao lại, không mất và không xử lý trùng. Không dùng stop/start container vì cổng map có thể thay đổi.
</details>

**5. MassTransit test harness có thay thế được test với RabbitMQ thật không?**
<details><summary>Đáp án</summary>

Không hoàn toàn. Harness chạy bus trong bộ nhớ, nhanh, tốt để kiểm tra consumer được gọi và message được publish. Nó không kiểm tra topology RabbitMQ, DLX, raw JSON khi tương tác với hệ thống khác, hay hành vi mạng. Vẫn cần một số test tích hợp với broker thật.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Viết `RabbitFixture` (.NET) hoặc lớp test Spring với `@ServiceConnection`; test publish/consume một message đơn giản.
2. Viết unit test idempotent cho handler của bạn với PostgreSQL Testcontainers.

**Trung bình**
3. Viết test tích hợp cho topology retry ([bài 7](07-retry-dead-letter.md)): handler lỗi tạm thời 2 lần rồi thành công → message xử lý xong, DLQ rỗng; handler lỗi mãi → message vào DLQ sau đúng số lần.
4. Dựng repo hợp đồng nhỏ (schema + 3 mẫu, trong đó một mẫu thiếu trường tùy chọn), viết contract test ở cả producer Java và consumer C#. Đổi tên một trường và xác nhận CI đỏ.

**Nâng cao**
5. Viết test Toxiproxy cho publisher có outbox ([bài 12](12-outbox-inbox.md)): cắt mạng trong lúc tạo 200 đơn, bật lại, xác nhận đủ 200 sự kiện tới queue và consumer xử lý đúng 200 đơn.
6. Thiết lập pipeline CI (GitHub Actions hoặc tương tự) chạy unit + contract mỗi commit, test tích hợp Testcontainers mỗi PR, test sự cố hằng đêm; đo thời gian từng bước và tối ưu (fixture dùng chung, chạy song song theo collection).

---

## 🔗 Tài liệu tham khảo

- [Testcontainers for .NET: RabbitMQ module](https://dotnet.testcontainers.org/modules/rabbitmq/) · [Testcontainers for Java: RabbitMQ module](https://java.testcontainers.org/modules/rabbitmq/)
- [Spring Boot: Testcontainers & @ServiceConnection](https://docs.spring.io/spring-boot/reference/testing/testcontainers.html)
- [Spring AMQP: Testing support (`@SpringRabbitTest`, `RabbitListenerTestHarness`)](https://docs.spring.io/spring-amqp/reference/testing.html)
- [Awaitility](http://www.awaitility.org/) · [Toxiproxy](https://github.com/Shopify/toxiproxy) · [Testcontainers Toxiproxy module (Java)](https://java.testcontainers.org/modules/toxiproxy/)
- [MassTransit: Testing](https://masstransit.io/documentation/concepts/testing)
- [Pact: Message Pact (asynchronous messages)](https://docs.pact.io/getting_started/how_pact_works#non-http-testing-message-pact)
- Liên quan trong repo: [ASP.NET Core bài 13: Testing](../08-aspnet-core/13-testing.md) · [Bài 7](07-retry-dead-letter.md) · [Bài 9](09-message-design.md) · [Bài 12](12-outbox-inbox.md)
