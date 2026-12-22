# Bài 12: Outbox, CDC & Kafka Connect ⭐

> Chuyên đề: Kafka · [← Bài trước](11-dotnet-confluent-kafka.md) · [Roadmap](ROADMAP.md) · [Bài sau →](13-testing.md)

> **Bối cảnh:** OrderService lưu đơn vào PostgreSQL rồi gọi `ProduceAsync` gửi `order.placed`. Trong một tháng có hai kiểu sự cố. Kiểu một: DB commit xong, Kafka đang rolling restart, gửi thất bại hết `delivery.timeout.ms`; đơn tồn tại nhưng **không có sự kiện**, kho không giữ hàng. Kiểu hai: ai đó đảo thứ tự, gửi sự kiện trước rồi mới commit; transaction DB bị rollback vì vi phạm ràng buộc, nhưng sự kiện `order.placed` **đã nằm trên Kafka** cho một đơn không tồn tại. Cùng lúc, team Data viết job quét bảng theo `updated_at` mỗi 5 phút để đổ sang kho dữ liệu: job bỏ sót mọi bản ghi bị **xóa** và mọi thay đổi trong cùng giây. Cả hai vấn đề có chung lời giải: đọc thay đổi **từ log của database** (CDC) bằng **Debezium** chạy trên **Kafka Connect**, kết hợp **transactional outbox** cho sự kiện nghiệp vụ.

## 🎯 Mục tiêu

- Nhắc lại bài toán **dual write** và mẫu **transactional outbox**.
- So sánh hai cách chuyển outbox lên Kafka: **polling relay** và **CDC (log tailing)**.
- Hiểu CDC trên PostgreSQL: WAL, logical decoding, **replication slot**, publication, và rủi ro WAL phình to.
- Hiểu **Kafka Connect**: worker, connector, task, converter, **SMT**, topic nội bộ, REST API, xử lý lỗi.
- Cấu hình **Debezium PostgreSQL connector** với **Outbox Event Router**; phân biệt outbox (sự kiện nghiệp vụ) với CDC bảng thô (sao chép dữ liệu).
- Dùng **sink connector** đổ dữ liệu sang kho dữ liệu, search; vận hành connector.

## 🧰 Chuẩn bị

- Outbox/inbox tổng quát (với RabbitMQ): [RabbitMQ bài 12](../09-rabbitmq/12-outbox-inbox.md).
- Kafka ([bài 2](02-setup-tools.md)), Schema Registry ([bài 9](09-schema-event-design.md)), PostgreSQL.
- Consumer idempotent ([bài 6](06-consumer-groups.md)).

---

## 📚 Lý thuyết

### 1. Dual write và outbox

```
Sai (dual write):                         Đúng (transactional outbox):
  BEGIN                                     BEGIN
    INSERT orders ...                         INSERT orders ...
  COMMIT                                      INSERT outbox_events (topic, key, payload...)
  produce(order.placed)  ← có thể lỗi       COMMIT                ← đơn và sự kiện cùng thành công hoặc cùng thất bại
                                            relay / CDC đọc outbox_events → Kafka (at-least-once)
```

Không có cách nào làm DB và Kafka commit nguyên tử ([bài 8](08-exactly-once-transactions.md), mục 6). Outbox biến bài toán thành: "ghi một chỗ (DB), rồi **sao chép đáng tin cậy** sang Kafka". Sao chép có thể lặp, nên consumer phải idempotent theo `event-id`.

### 2. Hai cách đưa outbox lên Kafka

| | Polling relay | CDC (Debezium) |
|---|---|---|
| Cách làm | Tiến trình định kỳ `SELECT` dòng chưa gửi, produce, đánh dấu đã gửi | Đọc **WAL** của PostgreSQL, mỗi `INSERT` vào bảng outbox thành một bản ghi Kafka |
| Độ trễ | Theo chu kỳ poll (100 ms – vài giây) | Gần tức thời (mili giây) |
| Tải lên DB | Truy vấn liên tục, cập nhật trạng thái dòng | Đọc log tuần tự; không truy vấn bảng |
| Thứ tự | Phải cẩn thận khi chạy nhiều relay | Theo thứ tự commit trong WAL |
| Hạ tầng | Chỉ cần code trong ứng dụng | Kafka Connect + Debezium, cấu hình DB (logical replication) |
| Vận hành | Đơn giản | Phải theo dõi replication slot, connector |
| Hợp với | Hệ thống nhỏ, ít service, không muốn thêm hạ tầng | Nhiều service, cần độ trễ thấp, đã có nền tảng Kafka Connect |

Bookstore bắt đầu với polling relay (code ở mục 9), rồi chuyển sang Debezium khi có 6 service cần outbox và team Data cũng cần CDC.

### 3. CDC trên PostgreSQL

```
ứng dụng ──INSERT/UPDATE/DELETE──▶ PostgreSQL
                                      │ ghi WAL (write-ahead log) trước khi áp dụng
                                      ▼
                     logical decoding (plugin pgoutput, có sẵn từ PG 10)
                                      │ chỉ các bảng thuộc PUBLICATION
                                      ▼
              REPLICATION SLOT "sales_outbox" ── nhớ vị trí (LSN) Debezium đã xác nhận
                                      │
                                      ▼
                         Debezium connector (Kafka Connect) ──▶ Kafka
```

| Khái niệm | Ý nghĩa |
|---|---|
| `wal_level = logical` | Bắt buộc; WAL chứa đủ thông tin để giải mã thành thay đổi theo dòng |
| **Publication** | Tập bảng được phát thay đổi (`CREATE PUBLICATION ... FOR TABLE outbox_events`) |
| **Replication slot** | Server **giữ lại WAL** cho tới khi Debezium xác nhận đã xử lý tới vị trí đó |
| LSN | Vị trí trong WAL; Debezium lưu LSN đã xử lý trong offset của Kafka Connect |
| Snapshot | Lần đầu chạy, Debezium có thể đọc toàn bộ dữ liệu hiện có của bảng trước khi đọc WAL |

> ⚠️ **Rủi ro lớn nhất của CDC:** connector dừng (lỗi, bị xóa mà quên xóa slot) thì replication slot **giữ WAL vô thời hạn**, đĩa DB đầy và **DB ngừng ghi**. Phòng ngừa: theo dõi độ trễ của slot (`pg_replication_slots`, `pg_wal_lsn_diff`), đặt `max_slot_wal_keep_size` (PG 13+) để giới hạn, xóa slot khi gỡ connector.

### 4. Kafka Connect

Kafka Connect là framework chạy **connector** đưa dữ liệu vào Kafka (source) và ra khỏi Kafka (sink), không cần viết code ứng dụng:

```
Kafka Connect cluster (distributed mode, nhiều worker cùng group.id)
  ├─ worker 1 ── task: sales-outbox-0 (source: Debezium PostgreSQL)
  ├─ worker 2 ── task: warehouse-sink-0, warehouse-sink-1 (sink: JDBC)
  └─ worker 3 ── task: search-sink-0 (sink: Elasticsearch)
  topic nội bộ: connect-configs, connect-offsets, connect-status (compacted)
  REST API :8083 ── tạo/sửa/xóa/pause/restart connector

Bản ghi đi qua:  source → [SMT 1] → [SMT 2] → converter (serialize) → Kafka
                 Kafka → converter (deserialize) → [SMT] → sink
```

| Thành phần | Vai trò |
|---|---|
| **Connector** | Cấu hình logic (đọc DB nào, ghi đâu); chia việc thành **task** |
| **Task** | Đơn vị chạy thật, phân bố trên các worker; worker chết thì task chuyển sang worker khác |
| **Converter** | Chuyển dữ liệu nội bộ của Connect ↔ byte: `JsonConverter`, `AvroConverter`/`ProtobufConverter` (qua Schema Registry), `ByteArrayConverter`, `StringConverter` |
| **SMT** (single message transform) | Biến đổi nhẹ từng bản ghi: đổi topic, bỏ trường, lấy phần `after` của sự kiện Debezium, thêm header |
| Offset | Source connector lưu vị trí đã đọc (ví dụ LSN) trong topic `connect-offsets` |
| Lỗi (sink) | `errors.tolerance=all` + `errors.deadletterqueue.topic.name`: bản ghi lỗi sang DLQ thay vì dừng connector |

Triển khai: image Debezium Connect, Confluent Platform, hoặc trên Kubernetes bằng **Strimzi** (`KafkaConnect` + `KafkaConnector` CRD, [bài 16](16-operations-security.md)). **Debezium Server** là lựa chọn không cần Kafka Connect (chạy độc lập, ghi sang Kafka hoặc hệ khác).

### 5. Định dạng sự kiện của Debezium

Khi capture một bảng thông thường, mỗi thay đổi thành một bản ghi:

```json
// key: { "id": 1001 }   ← khóa chính
{
  "before": { "id": 1001, "status": "PENDING", "total_vnd": 350000 },
  "after":  { "id": 1001, "status": "PAID",    "total_vnd": 350000 },
  "op": "u",                      // c = create, u = update, d = delete, r = read (snapshot)
  "ts_ms": 1766300130000,
  "source": { "db": "sales", "table": "orders", "lsn": 24023128, "txId": 7731, ... }
}
// delete: "after": null, rồi một tombstone (value null) cho compaction
```

**CDC bảng thô** phù hợp để **sao chép dữ liệu** (kho dữ liệu, search, cache). Nó **không phù hợp** làm sự kiện nghiệp vụ giữa các service: lộ cấu trúc bảng nội bộ (đổi tên cột là vỡ consumer), thiếu ý nghĩa nghiệp vụ ("status đổi thành PAID" khác "đơn đã được thanh toán bằng ví điện tử X"), và một thao tác nghiệp vụ có thể sửa nhiều bảng.

| Mục đích | Dùng |
|---|---|
| Sự kiện nghiệp vụ cho service khác | **Outbox** + Debezium Outbox Event Router |
| Sao chép bảng sang kho dữ liệu / search / cache | CDC bảng thô + SMT `ExtractNewRecordState` |

### 6. Outbox Event Router

SMT `io.debezium.transforms.outbox.EventRouter` biến mỗi dòng **insert** vào bảng outbox thành một bản ghi Kafka "sạch":

```
dòng outbox_events                                  bản ghi Kafka
  id            = 0193f2a1-...           ──▶  header "id" (event-id)
  aggregate_id  = order-1001             ──▶  key
  topic         = sales.order-events.v2  ──▶  topic đích
  payload       = <bytes Protobuf>       ──▶  value (nguyên byte)
  event_type    = ...order.placed.v1     ──▶  header "event-type"
  traceparent   = 00-...                 ──▶  header "traceparent"
```

- **Thứ tự theo aggregate**: key = `aggregate_id` nên các sự kiện của một đơn vào cùng partition, đúng thứ tự commit.
- **Dọn bảng outbox**: router chỉ quan tâm đến insert. Có thể xóa dòng định kỳ (job dọn dòng cũ hơn vài ngày), hoặc insert rồi xóa ngay trong cùng transaction (WAL vẫn chứa insert nên Debezium vẫn bắt được; tài liệu Debezium mô tả cách này). Bookstore giữ dòng 3 ngày để tiện điều tra.
- **At-least-once**: connector restart có thể gửi lại các sự kiện sau offset đã lưu; consumer chống trùng bằng header `id`. Kafka Connect hỗ trợ exactly-once cho source connector (KIP-618, `exactly.once.source.support`) khi connector hỗ trợ; kiểm tra phiên bản Debezium.

### 7. Payload trong outbox: JSON hay Protobuf?

| Cách | Cấu hình connector |
|---|---|
| Payload JSON (`jsonb`) | `value.converter=JsonConverter`, `schemas.enable=false`, `table.expand.json.payload=true` |
| Payload **đã serialize sẵn** theo wire format của Schema Registry (`bytea`) | `value.converter=ByteArrayConverter`: connector chuyển nguyên byte, consumer đọc như mọi bản ghi Protobuf ([bài 9](09-schema-event-design.md)) |

Bookstore dùng cách thứ hai: ứng dụng serialize Protobuf bằng serializer của Schema Registry **lúc ghi outbox**, nên schema được kiểm tra ngay trong transaction nghiệp vụ, và connector không cần biết schema.

### 8. Phía consumer: inbox

Outbox đảm bảo "không mất, có thể lặp". Phía nhận vẫn cần **inbox / bảng sự kiện đã xử lý** ([bài 6](06-consumer-groups.md), mục 6). Ghép lại thành "exactly-once về hiệu quả":

```
OrderService: [orders + outbox_events] (1 transaction) ─Debezium─▶ Kafka ─▶ InventoryService: [processed_events + stocks + outbox_events] (1 transaction)
```

Spring có **Spring Modulith event publication registry** + externalization: domain event được lưu vào bảng publication cùng transaction, rồi được phát ra Kafka sau khi commit. Đây là một dạng outbox tích hợp sẵn cho ứng dụng Spring; vẫn cần consumer idempotent.

> ☕ **So với RabbitMQ:** mẫu outbox/inbox giống hệt [RabbitMQ bài 12](../09-rabbitmq/12-outbox-inbox.md). Khác biệt là hệ sinh thái Kafka có sẵn Debezium + Kafka Connect để làm relay dạng CDC mà không phải viết code; Debezium Server cũng có thể ghi sang RabbitMQ, nhưng phổ biến nhất vẫn là với Kafka.

---

## 💻 Code

### Bảng outbox

```sql
CREATE TABLE outbox_events (
    id            uuid PRIMARY KEY,              -- event-id, UUID v7
    aggregate_type text NOT NULL,                -- 'order'
    aggregate_id  text NOT NULL,                 -- key Kafka
    topic         text NOT NULL,                 -- topic đích
    event_type    text NOT NULL,                 -- 'bookstore.sales.order.placed.v1'
    payload       bytea NOT NULL,                -- Protobuf theo wire format Schema Registry
    traceparent   text,
    created_at    timestamptz NOT NULL DEFAULT now()
);
CREATE INDEX ix_outbox_created_at ON outbox_events (created_at);

-- Cho Debezium
CREATE ROLE debezium WITH LOGIN REPLICATION PASSWORD '...';
GRANT SELECT ON outbox_events TO debezium;
CREATE PUBLICATION sales_outbox_pub FOR TABLE outbox_events;

-- Job dọn (pg_cron hoặc job của ứng dụng)
DELETE FROM outbox_events WHERE created_at < now() - interval '3 days';
```

### C#: ghi đơn và outbox trong một transaction

```csharp
public sealed class OutboxWriter(ISchemaRegistryClient registry)
{
    private readonly ProtobufSerializer<OrderEvent> _serializer =
        new(registry, new ProtobufSerializerConfig { AutoRegisterSchemas = false, UseLatestVersion = true });

    public async Task<OutboxEvent> CreateAsync(string topic, OrderEvent evt, string eventType)
    {
        // Serialize theo wire format của Schema Registry ngay bây giờ: schema được kiểm tra trong transaction nghiệp vụ
        var bytes = await _serializer.SerializeAsync(evt, new SerializationContext(MessageComponentType.Value, topic));
        return new OutboxEvent
        {
            Id = Guid.Parse(evt.EventId),
            AggregateType = "order",
            AggregateId = evt.OrderId,
            Topic = topic,
            EventType = eventType,
            Payload = bytes,
            Traceparent = Activity.Current?.Id,
        };
    }
}

public sealed class PlaceOrderService(SalesDb db, OutboxWriter outbox, TimeProvider clock)
{
    public async Task<string> PlaceAsync(PlaceOrderCommand cmd, CancellationToken ct)
    {
        var order = Order.Create(cmd, clock.GetUtcNow());

        var evt = new OrderEvent
        {
            EventId = Guid.CreateVersion7().ToString(),
            OccurredAt = Timestamp.FromDateTimeOffset(clock.GetUtcNow()),
            OrderId = order.Id,
            OrderVersion = order.Version,
            Placed = order.ToPlacedEvent(),
        };

        await using var tx = await db.Database.BeginTransactionAsync(ct);
        db.Orders.Add(order);
        db.OutboxEvents.Add(await outbox.CreateAsync("sales.order-events.v2", evt, "bookstore.sales.order.placed.v1"));
        await db.SaveChangesAsync(ct);
        await tx.CommitAsync(ct);          // đơn và sự kiện: cùng commit hoặc cùng rollback

        return order.Id;
    }
}
```

> Với một lần `SaveChangesAsync`, EF Core đã tự bọc các lệnh trong một transaction; `BeginTransactionAsync` tường minh ở đây để rõ ý và để thêm bước khác (ví dụ ghi bảng khác bằng SQL thô) vào cùng transaction.

### Java: Spring + JPA

```java
@Service
@RequiredArgsConstructor
public class PlaceOrderService {
    private final OrderRepository orders;
    private final OutboxEventRepository outbox;
    private final KafkaProtobufSerializer<OrderEvent> serializer;   // cấu hình với schema.registry.url, auto.register.schemas=false

    @Transactional
    public String place(PlaceOrderCommand cmd) {
        Order order = orders.save(Order.create(cmd));
        OrderEvent evt = OrderEvents.placed(order);

        byte[] payload = serializer.serialize("sales.order-events.v2", evt);   // wire format Schema Registry
        outbox.save(new OutboxEvent(UUID.fromString(evt.getEventId()), "order", order.getId(),
                "sales.order-events.v2", "bookstore.sales.order.placed.v1", payload, currentTraceparent()));
        return order.getId();
    }
}
```

### Docker Compose: PostgreSQL + Kafka Connect (Debezium)

```yaml
services:
  sales-db:
    image: postgres:17
    command: ["postgres", "-c", "wal_level=logical", "-c", "max_slot_wal_keep_size=10GB"]
    environment:
      POSTGRES_DB: sales
      POSTGRES_PASSWORD: postgres
    ports: ["5432:5432"]

  connect:
    image: quay.io/debezium/connect:3.0          # dùng bản Debezium mới nhất tương thích với Kafka của bạn
    depends_on: [kafka, sales-db]
    ports: ["8083:8083"]
    environment:
      BOOTSTRAP_SERVERS: kafka:29092
      GROUP_ID: bookstore-connect
      CONFIG_STORAGE_TOPIC: connect-configs
      OFFSET_STORAGE_TOPIC: connect-offsets
      STATUS_STORAGE_TOPIC: connect-status
      CONFIG_STORAGE_REPLICATION_FACTOR: 1       # 3 trong production
      OFFSET_STORAGE_REPLICATION_FACTOR: 1
      STATUS_STORAGE_REPLICATION_FACTOR: 1
```

(Service `kafka` như compose ở [bài 2](02-setup-tools.md).)

### Connector outbox

```json
{
  "name": "sales-outbox",
  "config": {
    "connector.class": "io.debezium.connector.postgresql.PostgresConnector",
    "tasks.max": "1",
    "database.hostname": "sales-db",
    "database.port": "5432",
    "database.user": "debezium",
    "database.password": "${file:/opt/secrets/sales-db.properties:password}",
    "database.dbname": "sales",
    "topic.prefix": "sales-db",
    "plugin.name": "pgoutput",
    "slot.name": "sales_outbox",
    "publication.name": "sales_outbox_pub",
    "publication.autocreate.mode": "disabled",
    "table.include.list": "public.outbox_events",
    "snapshot.mode": "no_data",
    "tombstones.on.delete": "false",
    "heartbeat.interval.ms": "10000",

    "key.converter": "org.apache.kafka.connect.storage.StringConverter",
    "value.converter": "org.apache.kafka.connect.converters.ByteArrayConverter",

    "transforms": "outbox",
    "transforms.outbox.type": "io.debezium.transforms.outbox.EventRouter",
    "transforms.outbox.table.field.event.id": "id",
    "transforms.outbox.table.field.event.key": "aggregate_id",
    "transforms.outbox.table.field.event.payload": "payload",
    "transforms.outbox.route.by.field": "topic",
    "transforms.outbox.route.topic.replacement": "${routedByValue}",
    "transforms.outbox.table.fields.additional.placement": "event_type:header:event-type,traceparent:header:traceparent"
  }
}
```

```bash
# Đăng ký, xem trạng thái, tạm dừng, khởi động lại task
curl -X POST -H "Content-Type: application/json" --data @sales-outbox.json http://localhost:8083/connectors
curl http://localhost:8083/connectors/sales-outbox/status
curl -X PUT  http://localhost:8083/connectors/sales-outbox/pause
curl -X POST "http://localhost:8083/connectors/sales-outbox/restart?includeTasks=true&onlyFailed=true"
```

Ghi chú cấu hình:
- `snapshot.mode=no_data`: không đọc lại các dòng outbox cũ khi khởi tạo, chỉ đọc thay đổi mới (tên giá trị thay đổi giữa các bản Debezium, bản cũ dùng `never`; kiểm tra tài liệu phiên bản của bạn).
- `heartbeat.interval.ms`: DB ít ghi vào bảng outbox nhưng ghi nhiều bảng khác thì slot vẫn giữ WAL; heartbeat giúp Debezium xác nhận LSN định kỳ. Với DB hầu như không có ghi, thêm `heartbeat.action.query` (ghi vào một bảng heartbeat).
- `${file:...}`: lấy mật khẩu từ file qua `FileConfigProvider` (cấu hình `config.providers` ở worker), không viết mật khẩu vào JSON.
- `tasks.max=1`: Debezium PostgreSQL connector đọc một slot bằng một task (đó cũng là cách giữ thứ tự commit).

### CDC bảng thô cho kho dữ liệu

```json
{
  "name": "sales-tables-cdc",
  "config": {
    "connector.class": "io.debezium.connector.postgresql.PostgresConnector",
    "database.hostname": "sales-db", "database.port": "5432", "database.dbname": "sales",
    "database.user": "debezium", "database.password": "${file:/opt/secrets/sales-db.properties:password}",
    "topic.prefix": "cdc.sales",
    "plugin.name": "pgoutput",
    "slot.name": "sales_tables_cdc",
    "publication.name": "sales_tables_pub",
    "table.include.list": "public.orders,public.order_lines",
    "column.exclude.list": "public.orders.customer_note",
    "key.converter": "io.confluent.connect.avro.AvroConverter",
    "key.converter.schema.registry.url": "http://schema-registry:8081",
    "value.converter": "io.confluent.connect.avro.AvroConverter",
    "value.converter.schema.registry.url": "http://schema-registry:8081",
    "transforms": "unwrap",
    "transforms.unwrap.type": "io.debezium.transforms.ExtractNewRecordState",
    "transforms.unwrap.delete.tombstone.handling.mode": "rewrite",
    "transforms.unwrap.add.fields": "op,source.ts_ms"
  }
}
```

- Topic sinh ra: `cdc.sales.public.orders`, `cdc.sales.public.order_lines`.
- `ExtractNewRecordState` chỉ giữ phần `after` (cộng thêm trường `__op`, `__source_ts_ms`, `__deleted`), dễ đổ vào bảng đích.
- `column.exclude.list`: không đưa cột chứa dữ liệu nhạy cảm ra ngoài ([bài 4](04-storage-retention-compaction.md), mục 8).
- Snapshot ban đầu đọc toàn bộ hai bảng (mặc định), rồi chuyển sang đọc WAL.
- Converter Avro của Confluent không có sẵn trong image Debezium; cần thêm plugin vào worker.

### Sink: đổ sang kho dữ liệu

```json
{
  "name": "warehouse-sink",
  "config": {
    "connector.class": "io.debezium.connector.jdbc.JdbcSinkConnector",
    "tasks.max": "4",
    "topics": "cdc.sales.public.orders,cdc.sales.public.order_lines",
    "connection.url": "jdbc:postgresql://warehouse:5432/dw",
    "connection.username": "dw_writer",
    "connection.password": "${file:/opt/secrets/dw.properties:password}",
    "insert.mode": "upsert",
    "primary.key.mode": "record_key",
    "delete.enabled": "true",
    "schema.evolution": "basic",
    "errors.tolerance": "all",
    "errors.deadletterqueue.topic.name": "connect.warehouse-sink.dlq",
    "errors.deadletterqueue.context.headers.enable": "true"
  }
}
```

`upsert` theo khóa chính + `delete.enabled` làm sink idempotent: gửi lại cùng một thay đổi không tạo bản ghi trùng.

### Polling relay (khi chưa có Debezium)

```csharp
public sealed class OutboxPollingRelay(IServiceScopeFactory scopes, IProducer<string, byte[]> producer,
                                       ILogger<OutboxPollingRelay> log) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken ct)
    {
        while (!ct.IsCancellationRequested)
        {
            var sent = await RelayBatchAsync(ct);
            if (sent == 0) await Task.Delay(TimeSpan.FromMilliseconds(200), ct);
        }
    }

    private async Task<int> RelayBatchAsync(CancellationToken ct)
    {
        await using var scope = scopes.CreateAsyncScope();
        var db = scope.ServiceProvider.GetRequiredService<SalesDb>();
        await using var tx = await db.Database.BeginTransactionAsync(ct);

        // Khóa lô để nhiều instance relay không gửi trùng; ORDER BY created_at, id giữ thứ tự ghi
        var batch = await db.OutboxEvents
            .FromSql($"""
                SELECT * FROM outbox_events
                WHERE published_at IS NULL
                ORDER BY created_at, id
                LIMIT 500
                FOR UPDATE SKIP LOCKED
                """)
            .ToListAsync(ct);
        if (batch.Count == 0) return 0;

        var tasks = batch.Select(e => producer.ProduceAsync(e.Topic, new Message<string, byte[]>
        {
            Key = e.AggregateId,
            Value = e.Payload,
            Headers = new Headers
            {
                { "event-id", Encoding.UTF8.GetBytes(e.Id.ToString()) },
                { "event-type", Encoding.UTF8.GetBytes(e.EventType) },
            },
        }, ct)).ToList();

        try { await Task.WhenAll(tasks); }
        catch (ProduceException<string, byte[]> ex)
        {
            log.LogWarning(ex, "Relay batch failed; rows stay unpublished and will be retried");
            return 0;                                            // rollback: không đánh dấu; lần sau gửi lại (có thể trùng → consumer idempotent)
        }

        var now = DateTimeOffset.UtcNow;
        foreach (var e in batch) e.PublishedAt = now;
        await db.SaveChangesAsync(ct);
        await tx.CommitAsync(ct);
        return batch.Count;
    }
}
```

(Bảng outbox cho polling relay cần thêm cột `published_at` và partial index `WHERE published_at IS NULL`, như [RabbitMQ bài 12](../09-rabbitmq/12-outbox-inbox.md).)

> ⚠️ **Thứ tự với nhiều instance relay:** `SKIP LOCKED` cho phép hai instance lấy hai lô khác nhau và gửi song song, nên sự kiện của cùng một đơn ở hai lô có thể tới Kafka sai thứ tự. Nếu cần thứ tự theo aggregate tuyệt đối, chạy **một** relay (leader election), hoặc chia lô theo `hash(aggregate_id)`. Debezium không gặp vấn đề này vì đọc WAL tuần tự.

---

## 🛒 Áp dụng vào bookstore

**Kiến trúc dữ liệu sau khi áp dụng:**

```
OrderService ── [orders, outbox_events] ── WAL ──▶ Debezium "sales-outbox" ──▶ sales.order-events.v2 ──▶ các service
             └─────────────────────────── WAL ──▶ Debezium "sales-tables-cdc" ──▶ cdc.sales.public.* ──▶ JDBC sink ──▶ kho dữ liệu
PaymentService, InventoryService: cùng mẫu outbox + connector riêng
Kafka Connect: Strimzi KafkaConnect 3 worker trên Kubernetes; connector khai báo bằng KafkaConnector CRD trong Git
```

| Vấn đề ở phần Bối cảnh | Giải pháp |
|---|---|
| DB commit, gửi Kafka thất bại → mất sự kiện | Outbox cùng transaction; Debezium chuyển sau |
| Gửi trước, DB rollback → sự kiện "ma" | Không còn gửi trực tiếp trong request |
| Job quét `updated_at` bỏ sót xóa và thay đổi cùng giây | CDC bảng thô đọc mọi `INSERT/UPDATE/DELETE` từ WAL |

**Giám sát Kafka Connect và CDC** ([bài 16](16-operations-security.md)):

| Chỉ số | Ngưỡng cảnh báo |
|---|---|
| Trạng thái connector/task (REST API `/status`, metric JMX) | Bất kỳ task nào `FAILED` |
| Độ trễ replication slot: `pg_wal_lsn_diff(pg_current_wal_lsn(), confirmed_flush_lsn)` | > 1 GB hoặc tăng liên tục 15 phút |
| Độ trễ đầu-cuối: `now() - created_at` của dòng outbox so với thời điểm bản ghi tới Kafka | > 30 s |
| DLQ của sink connector | > 0 |

**Runbook ngắn:** connector `FAILED` → xem `trace` trong `/status` → sửa nguyên nhân (mật khẩu đổi, quyền, schema) → `restart?includeTasks=true&onlyFailed=true`. Gỡ connector vĩnh viễn → **xóa replication slot** (`SELECT pg_drop_replication_slot('sales_outbox')`) để DB không giữ WAL.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Ghi DB rồi produce trực tiếp (dual write) | Mất sự kiện hoặc sự kiện "ma" | Transactional outbox |
| Dùng CDC bảng thô làm sự kiện nghiệp vụ | Lộ cấu trúc bảng, đổi cột là vỡ consumer | Outbox + Event Router cho sự kiện; CDC thô cho sao chép dữ liệu |
| Connector dừng/bị xóa mà slot còn | WAL phình, đĩa DB đầy, DB ngừng ghi | Cảnh báo độ trễ slot, `max_slot_wal_keep_size`, xóa slot khi gỡ |
| Consumer không idempotent | Trùng khi connector/relay gửi lại | Chống trùng theo `event-id` (header `id`) |
| Nhiều relay polling song song mà cần thứ tự | Sự kiện cùng đơn sai thứ tự | Một relay, hoặc chia theo hash aggregate; hoặc Debezium |
| Mật khẩu DB viết thẳng trong JSON connector | Lộ qua REST API `/config` | `FileConfigProvider` / secret của Kubernetes |
| Không dọn bảng outbox | Bảng phình to | Job dọn theo `created_at` |
| Đưa cột dữ liệu cá nhân ra CDC | Dữ liệu nhạy cảm lan khắp hệ thống | `column.exclude.list`, che dữ liệu bằng SMT |
| Sink không idempotent (`insert` thường) | Trùng dòng khi connector gửi lại | `upsert` theo khóa |
| DB ít ghi, không có heartbeat | Slot không tiến, WAL giữ lại | `heartbeat.interval.ms` (+ `heartbeat.action.query`) |

---

## 💼 Câu hỏi phỏng vấn

**1. Dual write là gì? Transactional outbox giải quyết nó thế nào?**
<details><summary>Đáp án</summary>

Dual write là ghi vào hai hệ thống (DB và Kafka) mà không có transaction chung; một bên thành công, bên kia thất bại làm dữ liệu lệch (mất sự kiện hoặc sự kiện cho dữ liệu không tồn tại). Outbox ghi sự kiện vào một bảng trong cùng transaction với dữ liệu nghiệp vụ, rồi một relay (polling hoặc CDC) sao chép sang Kafka theo kiểu at-least-once; consumer chống trùng theo event-id.
</details>

**2. So sánh polling relay và CDC với Debezium.**
<details><summary>Đáp án</summary>

Polling relay truy vấn bảng outbox định kỳ, gửi, rồi đánh dấu đã gửi: đơn giản, không cần hạ tầng thêm, nhưng độ trễ theo chu kỳ, tải truy vấn lên DB và khó giữ thứ tự khi chạy nhiều instance. CDC đọc WAL qua replication slot: độ trễ thấp, không truy vấn bảng, giữ thứ tự commit, nhưng cần Kafka Connect/Debezium, cấu hình logical replication và theo dõi replication slot.
</details>

**3. Replication slot là gì? Rủi ro khi dùng?**
<details><summary>Đáp án</summary>

Là cơ chế của PostgreSQL ghi nhớ vị trí WAL mà một consumer logical replication đã xác nhận, và giữ lại WAL từ vị trí đó. Nếu connector dừng lâu hoặc bị gỡ mà slot vẫn còn, WAL tích tụ làm đầy đĩa và DB ngừng ghi. Phòng ngừa bằng cảnh báo độ trễ slot, `max_slot_wal_keep_size`, heartbeat, và xóa slot khi gỡ connector.
</details>

**4. Vì sao không nên dùng CDC bảng thô làm sự kiện giữa các service?**
<details><summary>Đáp án</summary>

Vì nó lộ cấu trúc bảng nội bộ (đổi cột là vỡ consumer), thiếu ý nghĩa nghiệp vụ, và một thao tác nghiệp vụ có thể tạo nhiều thay đổi trên nhiều bảng. Sự kiện nghiệp vụ nên được thiết kế tường minh và ghi qua outbox; CDC bảng thô phù hợp cho sao chép dữ liệu sang kho dữ liệu, search, cache.
</details>

**5. Kafka Connect gồm những thành phần nào?**
<details><summary>Đáp án</summary>

Worker (chạy ở distributed mode thành cluster), connector (cấu hình logic source hoặc sink), task (đơn vị chạy, phân bố trên worker), converter (chuyển giữa dữ liệu nội bộ và byte, có thể qua Schema Registry), SMT (biến đổi từng bản ghi), topic nội bộ lưu config, offset, status, và REST API để quản lý. Sink có cơ chế DLQ cho bản ghi lỗi.
</details>

**6. Outbox Event Router của Debezium làm gì?**
<details><summary>Đáp án</summary>

Là SMT biến mỗi dòng insert vào bảng outbox thành bản ghi Kafka: chọn topic theo một cột, key theo aggregate id, value là payload, event id và các cột khác thành header. Nhờ vậy sự kiện trên Kafka sạch (không có cấu trúc Debezium before/after), giữ thứ tự theo aggregate và không cần viết relay.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Dựng PostgreSQL (`wal_level=logical`) + Kafka + Debezium Connect; tạo connector CDC cho một bảng; insert, update, delete và xem bản ghi before/after/op trong Kafka UI.
2. Thêm SMT `ExtractNewRecordState` và so sánh định dạng bản ghi.

**Trung bình**
3. Cài bảng `outbox_events` và `PlaceOrderService` (C# hoặc Java) với payload Protobuf; cấu hình connector outbox; consumer Java đọc `sales.order-events.v2` và kiểm tra header `id`, `event-type`, `traceparent`.
4. Dừng connector 10 phút trong khi ứng dụng vẫn ghi; đo độ trễ replication slot; bật lại và kiểm tra không mất sự kiện, có sự kiện trùng hay không.

**Nâng cao**
5. Cấu hình JDBC sink đổ `cdc.sales.public.orders` sang một PostgreSQL khác (kho dữ liệu) với `upsert`; xóa một đơn ở nguồn và kiểm tra ở đích.
6. Viết polling relay chạy 2 instance với `SKIP LOCKED`; tạo nhiều sự kiện cho cùng một đơn và chứng minh có thể sai thứ tự; sửa bằng leader election (advisory lock của PostgreSQL) và so sánh độ trễ với Debezium.

---

## 🔗 Tài liệu tham khảo

- [Debezium documentation: PostgreSQL connector](https://debezium.io/documentation/reference/stable/connectors/postgresql.html) · [Outbox Event Router](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html) · [New Record State Extraction](https://debezium.io/documentation/reference/stable/transformations/event-flattening.html) · [JDBC sink](https://debezium.io/documentation/reference/stable/connectors/jdbc.html)
- [Kafka Connect documentation](https://kafka.apache.org/documentation/#connect) · [KIP-618: Exactly-Once Support for Source Connectors](https://cwiki.apache.org/confluence/display/KAFKA/KIP-618%3A+Exactly-Once+Support+for+Source+Connectors)
- [PostgreSQL: Logical Decoding](https://www.postgresql.org/docs/current/logicaldecoding.html) · [Replication slots](https://www.postgresql.org/docs/current/warm-standby.html#STREAMING-REPLICATION-SLOTS)
- Chris Richardson: [Pattern: Transactional outbox](https://microservices.io/patterns/data/transactional-outbox.html) · [Pattern: Transaction log tailing](https://microservices.io/patterns/data/transaction-log-tailing.html)
- Gunnar Morling: [Reliable Microservices Data Exchange With the Outbox Pattern](https://debezium.io/blog/2019/02/19/reliable-microservices-data-exchange-with-the-outbox-pattern/)
- [Spring Modulith: Event Publication Registry & Externalization](https://docs.spring.io/spring-modulith/reference/events.html)
- Liên quan trong repo: [RabbitMQ bài 12: Outbox & Inbox](../09-rabbitmq/12-outbox-inbox.md) · [Database Index: Case study PostgreSQL](../05-database-index/11-case-study-postgres.md)
