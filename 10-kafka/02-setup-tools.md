# Bài 2: Cài đặt & công cụ

> Chuyên đề: Kafka · [← Bài trước](01-kafka-fundamentals.md) · [Roadmap](ROADMAP.md) · [Bài sau →](03-topics-partitions-replication.md)

> **Bối cảnh:** Một bạn mới vào team bookstore copy file `docker-compose.yml` Kafka từ một blog năm 2021. Container chạy, nhưng service C# chạy trên máy (ngoài Docker) báo `Connection refused: kafka:9092`, còn service Java chạy trong Docker lại kết nối được. Một bạn khác dùng file có ZooKeeper, lệnh `kafka-topics --zookeeper` báo lỗi vì Kafka 4 đã bỏ ZooKeeper. Cả team mất một buổi chiều. Bài này dựng một môi trường Kafka 4 (KRaft) chuẩn cho dev: một node và ba node, giải thích **listeners / advertised.listeners** (nguồn gốc của lỗi trên), và giới thiệu bộ công cụ dùng hằng ngày: CLI, kcat, Kafka UI, Schema Registry.

## 🎯 Mục tiêu

- Chạy Kafka 4.x ở chế độ **KRaft** bằng Docker Compose: một node cho dev, ba node để thử replication và failover.
- Hiểu **`listeners` và `advertised.listeners`**: vì sao client trong Docker và ngoài Docker cần địa chỉ khác nhau.
- Dùng thành thạo bộ CLI: `kafka-topics`, `kafka-console-producer/consumer`, `kafka-consumer-groups`, `kafka-configs`, `kafka-metadata-quorum`, perf test.
- Dùng **kcat** và **Kafka UI** để xem topic, message, consumer group, lag.
- Tổ chức cấu hình client cho C# và Java; tạo topic chủ động thay vì để auto-create.

## 🧰 Chuẩn bị

- Docker Desktop / Docker Engine + Compose v2: [Docker bài 7: Docker Compose](../03-docker/07-docker-compose.md).
- Khoảng 2–4 GB RAM trống cho cluster ba node.

---

## 📚 1. Listeners: điều cần hiểu trước khi viết compose

Client Kafka kết nối theo hai bước:

```
1) client ──▶ bootstrap server (địa chỉ bạn cấu hình, ví dụ localhost:9092)
             ◀── metadata: "partition 0 có leader là broker 1 ở địa chỉ <advertised listener>"
2) client ──▶ kết nối TRỰC TIẾP tới địa chỉ advertised đó để gửi/nhận dữ liệu
```

Địa chỉ ở bước 2 là **`advertised.listeners`**, do broker tự quảng bá. Nếu broker quảng bá `kafka:9092` (tên trong mạng Docker) thì client chạy trên máy host nhận được metadata ở bước 1 nhưng **không phân giải được** `kafka` ở bước 2. Đó là lỗi trong phần Bối cảnh.

Cách giải quyết: khai báo **nhiều listener**, mỗi listener cho một nhóm client:

| Listener | Lắng nghe (`listeners`) | Quảng bá (`advertised.listeners`) | Ai dùng |
|---|---|---|---|
| `INTERNAL` | `:29092` | `kafka:29092` | Container khác trong mạng Docker, và giao tiếp giữa các broker |
| `EXTERNAL` | `:9092` | `localhost:9092` | Ứng dụng chạy trên máy host (IDE, `dotnet run`) |
| `CONTROLLER` | `:9093` | (không quảng bá) | Giao tiếp KRaft giữa các controller |

Các khóa cấu hình liên quan:

| Khóa | Ý nghĩa |
|---|---|
| `process.roles` | `broker`, `controller` hoặc cả hai (`broker,controller`: chế độ "combined", phù hợp cho dev) |
| `node.id` | ID duy nhất của node trong cluster |
| `controller.quorum.voters` | Danh sách controller: `1@kafka-1:9093,2@kafka-2:9093,...` (cách khai báo tĩnh; Kafka 4 còn hỗ trợ quorum động qua `controller.quorum.bootstrap.servers`) |
| `controller.listener.names` | Listener nào dành cho controller |
| `inter.broker.listener.name` | Listener các broker dùng để sao chép dữ liệu |
| `listener.security.protocol.map` | Ánh xạ tên listener → giao thức (`PLAINTEXT`, `SSL`, `SASL_SSL`...) |

Image `apache/kafka` nhận cấu hình qua biến môi trường: `KAFKA_` + tên khóa viết hoa, dấu chấm thành gạch dưới (`advertised.listeners` → `KAFKA_ADVERTISED_LISTENERS`).

> ⚠️ Khi bạn đặt **bất kỳ** biến `KAFKA_*` nào, image `apache/kafka` không dùng file cấu hình mặc định nữa, nên phải khai báo **đầy đủ** các khóa bắt buộc như trong ví dụ dưới.

---

## 💻 2. Một node cho dev

`docker-compose.kafka.yml`:

```yaml
services:
  kafka:
    image: apache/kafka:4.1.0            # dùng bản 4.x mới nhất khi bạn đọc bài
    hostname: kafka
    container_name: kafka
    ports:
      - "9092:9092"                      # EXTERNAL cho ứng dụng trên máy host
    environment:
      CLUSTER_ID: "MkU3OEVBNTcwNTJENDM2Qk"   # tạo bằng: kafka-storage.sh random-uuid
      KAFKA_NODE_ID: 1
      KAFKA_PROCESS_ROLES: broker,controller
      KAFKA_LISTENERS: INTERNAL://:29092,EXTERNAL://:9092,CONTROLLER://:9093
      KAFKA_ADVERTISED_LISTENERS: INTERNAL://kafka:29092,EXTERNAL://localhost:9092
      KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: INTERNAL:PLAINTEXT,EXTERNAL:PLAINTEXT,CONTROLLER:PLAINTEXT
      KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER
      KAFKA_INTER_BROKER_LISTENER_NAME: INTERNAL
      KAFKA_CONTROLLER_QUORUM_VOTERS: 1@kafka:9093
      # Topic nội bộ: chỉ có 1 broker nên replication factor = 1
      KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR: 1
      KAFKA_TRANSACTION_STATE_LOG_MIN_ISR: 1
      KAFKA_SHARE_COORDINATOR_STATE_TOPIC_REPLICATION_FACTOR: 1   # cho share group (Kafka 4.x)
      KAFKA_SHARE_COORDINATOR_STATE_TOPIC_MIN_ISR: 1
      # Thuận tiện cho dev
      KAFKA_GROUP_INITIAL_REBALANCE_DELAY_MS: 0   # consumer vào group không phải chờ 3 giây
      KAFKA_AUTO_CREATE_TOPICS_ENABLE: "false"    # bắt buộc tạo topic chủ động (mục 6)
      KAFKA_NUM_PARTITIONS: 3
    healthcheck:
      test: ["CMD-SHELL", "/opt/kafka/bin/kafka-broker-api-versions.sh --bootstrap-server localhost:9092 > /dev/null 2>&1"]
      interval: 10s
      timeout: 10s
      retries: 10

  schema-registry:
    image: confluentinc/cp-schema-registry:7.9.0   # dùng ở bài 9
    depends_on:
      kafka: { condition: service_healthy }
    ports:
      - "8081:8081"
    environment:
      SCHEMA_REGISTRY_HOST_NAME: schema-registry
      SCHEMA_REGISTRY_LISTENERS: http://0.0.0.0:8081
      SCHEMA_REGISTRY_KAFKASTORE_BOOTSTRAP_SERVERS: kafka:29092

  kafka-ui:
    image: ghcr.io/kafbat/kafka-ui:latest
    depends_on:
      kafka: { condition: service_healthy }
    ports:
      - "8080:8080"
    environment:
      KAFKA_CLUSTERS_0_NAME: bookstore-local
      KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS: kafka:29092      # INTERNAL: Kafka UI chạy trong Docker
      KAFKA_CLUSTERS_0_SCHEMAREGISTRY: http://schema-registry:8081
      DYNAMIC_CONFIG_ENABLED: "true"
```

```bash
docker compose -f docker-compose.kafka.yml up -d
# Kafka UI: http://localhost:8080
```

Kiểm tra:

| Client | Bootstrap server |
|---|---|
| Ứng dụng C#/Java chạy trên máy host | `localhost:9092` |
| Container khác trong cùng compose | `kafka:29092` |
| Lệnh `docker exec kafka ...` (chạy bên trong container) | `localhost:9092` |

> 💡 Ví dụ trên không gắn volume nên dữ liệu mất khi xóa container (`docker compose down`), tiện cho việc học. Muốn giữ dữ liệu, gắn volume vào thư mục trong `KAFKA_LOG_DIRS` và đảm bảo user không phải root của image có quyền ghi vào đó.

> ☕ **So với RabbitMQ:** RabbitMQ chỉ cần một cổng AMQP và client kết nối đúng địa chỉ bạn cấu hình. Kafka thì client **luôn** chuyển sang địa chỉ broker quảng bá, nên mọi lỗi kết nối khó hiểu nên bắt đầu bằng việc kiểm tra `advertised.listeners`.

---

## 💻 3. Ba node: thử replication và failover

Cluster ba node, mỗi node vừa là broker vừa là controller (đủ cho dev; production thường tách controller riêng, [bài 15](15-cluster-performance.md)):

```yaml
x-kafka-common: &kafka-common
  image: apache/kafka:4.1.0
  environment: &kafka-env
    CLUSTER_ID: "MkU3OEVBNTcwNTJENDM2Qk"
    KAFKA_PROCESS_ROLES: broker,controller
    KAFKA_LISTENER_SECURITY_PROTOCOL_MAP: INTERNAL:PLAINTEXT,EXTERNAL:PLAINTEXT,CONTROLLER:PLAINTEXT
    KAFKA_CONTROLLER_LISTENER_NAMES: CONTROLLER
    KAFKA_INTER_BROKER_LISTENER_NAME: INTERNAL
    KAFKA_CONTROLLER_QUORUM_VOTERS: 1@kafka-1:9093,2@kafka-2:9093,3@kafka-3:9093
    KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR: 3
    KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR: 3
    KAFKA_TRANSACTION_STATE_LOG_MIN_ISR: 2
    KAFKA_SHARE_COORDINATOR_STATE_TOPIC_REPLICATION_FACTOR: 3
    KAFKA_SHARE_COORDINATOR_STATE_TOPIC_MIN_ISR: 2
    KAFKA_DEFAULT_REPLICATION_FACTOR: 3
    KAFKA_MIN_INSYNC_REPLICAS: 2
    KAFKA_GROUP_INITIAL_REBALANCE_DELAY_MS: 0
    KAFKA_AUTO_CREATE_TOPICS_ENABLE: "false"

services:
  kafka-1:
    <<: *kafka-common
    hostname: kafka-1
    ports: ["9092:9092"]
    environment:
      <<: *kafka-env
      KAFKA_NODE_ID: 1
      KAFKA_LISTENERS: INTERNAL://:29092,EXTERNAL://:9092,CONTROLLER://:9093
      KAFKA_ADVERTISED_LISTENERS: INTERNAL://kafka-1:29092,EXTERNAL://localhost:9092

  kafka-2:
    <<: *kafka-common
    hostname: kafka-2
    ports: ["9094:9094"]
    environment:
      <<: *kafka-env
      KAFKA_NODE_ID: 2
      KAFKA_LISTENERS: INTERNAL://:29092,EXTERNAL://:9094,CONTROLLER://:9093
      KAFKA_ADVERTISED_LISTENERS: INTERNAL://kafka-2:29092,EXTERNAL://localhost:9094

  kafka-3:
    <<: *kafka-common
    hostname: kafka-3
    ports: ["9096:9096"]
    environment:
      <<: *kafka-env
      KAFKA_NODE_ID: 3
      KAFKA_LISTENERS: INTERNAL://:29092,EXTERNAL://:9096,CONTROLLER://:9093
      KAFKA_ADVERTISED_LISTENERS: INTERNAL://kafka-3:29092,EXTERNAL://localhost:9096
```

Mỗi node quảng bá một **cổng EXTERNAL khác nhau** trên `localhost`. Nếu cả ba cùng quảng bá `localhost:9092` thì client trên host sẽ luôn chạm vào một node duy nhất và sai leader.

Client trên host dùng `BootstrapServers = "localhost:9092,localhost:9094,localhost:9096"`: liệt kê nhiều node để vẫn kết nối được khi một node chết.

```bash
# Trạng thái quorum KRaft: leader, các voter, độ trễ
docker exec kafka-1 /opt/kafka/bin/kafka-metadata-quorum.sh --bootstrap-server localhost:9092 describe --status

# Thử failover: tạo topic RF=3, dừng một node, xem leader và ISR thay đổi (bài 3)
docker compose stop kafka-2
```

---

## 💻 4. Bộ CLI hằng ngày

Các script nằm ở `/opt/kafka/bin/` trong image `apache/kafka`. Đặt alias cho gọn:

```bash
alias kt='docker exec -it kafka /opt/kafka/bin/kafka-topics.sh --bootstrap-server localhost:9092'
alias kgroups='docker exec -it kafka /opt/kafka/bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092'
alias kconfigs='docker exec -it kafka /opt/kafka/bin/kafka-configs.sh --bootstrap-server localhost:9092'
```

### Topic

```bash
kt --create --topic sales.order-events --partitions 6 --replication-factor 1 \
   --config retention.ms=7776000000          # 90 ngày
kt --list
kt --describe --topic sales.order-events      # partition, leader, replicas, ISR
kt --alter --topic sales.order-events --partitions 12   # chỉ tăng được, không giảm (bài 3)
kt --delete --topic hello-orders

# Xem/sửa cấu hình topic
kconfigs --entity-type topics --entity-name sales.order-events --describe
kconfigs --entity-type topics --entity-name sales.order-events --alter --add-config retention.ms=604800000
```

### Gửi và đọc thử

```bash
# Gửi có key: mỗi dòng "key:value"
docker exec -it kafka /opt/kafka/bin/kafka-console-producer.sh --bootstrap-server localhost:9092 \
  --topic sales.order-events --property parse.key=true --property key.separator=:
> 1001:{"type":"order.placed"}
> 1001:{"type":"order.paid"}

# Đọc từ đầu, in partition, offset, key, header
docker exec -it kafka /opt/kafka/bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 \
  --topic sales.order-events --from-beginning \
  --property print.partition=true --property print.offset=true \
  --property print.key=true --property print.headers=true
```

> Các bản Kafka 4.x mới đang đổi tên `--property` của console producer/consumer thành tham số rõ nghĩa hơn (ví dụ `--formatter-property`, `--reader-property`); tên cũ vẫn chạy nhưng có cảnh báo deprecated. Kiểm tra bằng `--help` với phiên bản bạn dùng.

### Consumer group

```bash
kgroups --list
kgroups --describe --group analytics           # partition, CURRENT-OFFSET, LOG-END-OFFSET, LAG, consumer
kgroups --describe --group analytics --members --verbose

# Reset offset: luôn chạy --dry-run trước, group phải không có consumer đang chạy
kgroups --group analytics --topic sales.order-events --reset-offsets --to-datetime 2026-12-01T00:00:00.000 --dry-run
kgroups --group analytics --topic sales.order-events --reset-offsets --to-datetime 2026-12-01T00:00:00.000 --execute
# Các kiểu khác: --to-earliest, --to-latest, --to-offset 42, --shift-by -100, --by-duration PT1H
```

### Offset của topic và perf test

```bash
docker exec kafka /opt/kafka/bin/kafka-get-offsets.sh --bootstrap-server localhost:9092 --topic sales.order-events
# sales.order-events:0:1523   ← offset tiếp theo sẽ ghi của từng partition

# Đo thông lượng producer: 1 triệu bản ghi 1 KB
docker exec kafka /opt/kafka/bin/kafka-producer-perf-test.sh --topic perf-test \
  --num-records 1000000 --record-size 1024 --throughput -1 \
  --producer-props bootstrap.servers=localhost:9092 acks=all linger.ms=10 compression.type=lz4

docker exec kafka /opt/kafka/bin/kafka-consumer-perf-test.sh --bootstrap-server localhost:9092 \
  --topic perf-test --messages 1000000
```

### Bảng tra lệnh

| Việc | Lệnh |
|---|---|
| Tạo/xem/sửa/xóa topic | `kafka-topics.sh` |
| Cấu hình topic, broker, user, quota | `kafka-configs.sh` |
| Gửi/đọc thử | `kafka-console-producer.sh` / `kafka-console-consumer.sh` |
| Consumer group, lag, reset offset | `kafka-consumer-groups.sh` |
| Offset đầu/cuối của partition | `kafka-get-offsets.sh` |
| Trạng thái KRaft | `kafka-metadata-quorum.sh` |
| Chuyển partition giữa broker | `kafka-reassign-partitions.sh` ([bài 15](15-cluster-performance.md)) |
| Bầu lại leader ưu tiên | `kafka-leader-election.sh` |
| ACL | `kafka-acls.sh` ([bài 16](16-operations-security.md)) |
| Feature/phiên bản metadata | `kafka-features.sh` |
| Đo hiệu năng | `kafka-producer-perf-test.sh`, `kafka-consumer-perf-test.sh` |

---

## 💻 5. kcat và Kafka UI

### kcat

Công cụ dòng lệnh nhỏ gọn (trước đây tên `kafkacat`), dựa trên librdkafka, rất tiện để soi dữ liệu:

```bash
# Chạy qua Docker trong cùng mạng compose (dùng listener INTERNAL)
alias kcat='docker run --rm -i --network <tên-network-compose> edenhill/kcat:1.7.1 -b kafka:29092'

kcat -L                                              # metadata: broker, topic, partition, leader
kcat -C -t sales.order-events -o beginning -e \
     -f 'p%p @%o key=%k ts=%T headers=%h\n%s\n\n'   # đọc từ đầu, định dạng tùy ý, -e: thoát khi hết
kcat -C -t sales.order-events -p 3 -o -10 -e         # 10 bản ghi cuối của partition 3
kcat -P -t sales.order-events -K:                    # gửi, mỗi dòng "key:value"
```

### Kafka UI

| Công cụ | Ghi chú |
|---|---|
| **Kafka UI (kafbat)** | Mã nguồn mở, dùng trong compose ở trên: xem topic, message (lọc theo key/nội dung), consumer group và lag, schema, connector |
| Redpanda Console | Mã nguồn mở (một phần), giao diện tốt, hỗ trợ Schema Registry và Connect |
| AKHQ | Mã nguồn mở, có phân quyền chi tiết |
| Conduktor, Confluent Control Center | Thương mại, nhiều tính năng quản trị |

> ⚠️ UI quản trị có thể **xóa topic, reset offset, gửi message**. Trên môi trường dùng chung: bật xác thực, phân quyền chỉ đọc cho đa số người dùng, không mở ra Internet ([bài 16](16-operations-security.md)).

---

## 💻 6. Tạo topic chủ động: "topic as code"

Tắt `auto.create.topics.enable` và tạo topic **có chủ đích**, với số partition, replication và retention rõ ràng. Có ba nơi thường dùng:

| Cách | Ưu | Nhược |
|---|---|---|
| Ứng dụng tự tạo lúc khởi động (`NewTopic` bean, `IAdminClient`) | Đơn giản, dev chạy là có | Ứng dụng cần quyền tạo topic; cấu hình rải trong code của nhiều service |
| Script / init container trong compose | Tiện cho môi trường dev và CI | Chỉ hợp với dev |
| Hạ tầng dạng code: Strimzi `KafkaTopic` (Kubernetes), Terraform provider, GitOps | Review được, nhất quán giữa các môi trường | Cần quy trình |

Bookstore dùng **init container** cho dev và **Strimzi `KafkaTopic`** cho staging/production ([bài 16](16-operations-security.md)). Init container trong compose:

```yaml
  kafka-init:
    image: apache/kafka:4.1.0
    depends_on:
      kafka: { condition: service_healthy }
    entrypoint: ["/bin/bash", "-c"]
    command:
      - |
        set -e
        T="/opt/kafka/bin/kafka-topics.sh --bootstrap-server kafka:29092 --create --if-not-exists --replication-factor 1"
        $$T --topic sales.order-events      --partitions 12 --config retention.ms=7776000000
        $$T --topic payment.payment-events  --partitions 12 --config retention.ms=7776000000
        $$T --topic inventory.stock-events  --partitions 6
        $$T --topic catalog.books           --partitions 6  --config cleanup.policy=compact
        echo "Topics ready"
```

(`$$` trong compose để Docker Compose không tự thay biến `$T`.)

Tạo bằng code, khi cần:

```csharp
// C#: IAdminClient
using var admin = new AdminClientBuilder(new AdminClientConfig { BootstrapServers = "localhost:9092" }).Build();
try
{
    await admin.CreateTopicsAsync([
        new TopicSpecification
        {
            Name = "sales.order-events", NumPartitions = 12, ReplicationFactor = 3,
            Configs = new() { ["retention.ms"] = "7776000000", ["min.insync.replicas"] = "2" },
        },
    ]);
}
catch (CreateTopicsException ex) when (ex.Results.All(r => r.Error.Code == ErrorCode.TopicAlreadyExists))
{
    // đã có: bỏ qua
}
```

```java
// Spring Kafka: KafkaAdmin (Spring Boot tự cấu hình) tạo các NewTopic bean khi khởi động, bỏ qua topic đã có
@Bean
NewTopic orderEvents() {
    return TopicBuilder.name("sales.order-events")
            .partitions(12)
            .replicas(3)
            .config(TopicConfig.RETENTION_MS_CONFIG, "7776000000")
            .config(TopicConfig.MIN_IN_SYNC_REPLICAS_CONFIG, "2")
            .build();
}
```

---

## 💻 7. Cấu hình client: C# và Java

### C#: options pattern

```json
// appsettings.Development.json
{
  "Kafka": {
    "BootstrapServers": "localhost:9092",
    "ClientId": "order-service",
    "SchemaRegistryUrl": "http://localhost:8081"
  }
}
```

```csharp
public sealed class KafkaOptions
{
    public string BootstrapServers { get; set; } = "";
    public string ClientId { get; set; } = "";
    public string? SchemaRegistryUrl { get; set; }
    public string? SaslUsername { get; set; }      // production, bài 16
    public string? SaslPassword { get; set; }
}

builder.Services.AddOptions<KafkaOptions>()
    .Bind(builder.Configuration.GetSection("Kafka"))
    .Validate(o => !string.IsNullOrWhiteSpace(o.BootstrapServers), "Kafka:BootstrapServers is required")
    .ValidateOnStart();

builder.Services.AddSingleton<IProducer<string, string>>(sp =>
{
    var o = sp.GetRequiredService<IOptions<KafkaOptions>>().Value;
    return new ProducerBuilder<string, string>(new ProducerConfig
    {
        BootstrapServers = o.BootstrapServers,
        ClientId = o.ClientId,                       // hiện trong log/metric của broker: đặt tên rõ ràng
        Acks = Acks.All,
        EnableIdempotence = true,
        Partitioner = Partitioner.Murmur2Random,
    }).Build();
});
```

Với **.NET Aspire**, `Aspire.Hosting.Kafka` dựng container Kafka (kèm Kafka UI) cho môi trường dev, và `Aspire.Confluent.Kafka` đăng ký producer/consumer với health check và telemetry:

```csharp
// AppHost
var kafka = builder.AddKafka("kafka").WithKafkaUI();
builder.AddProject<Projects.OrderService>("order-service").WithReference(kafka);

// OrderService
builder.AddKafkaProducer<string, string>("kafka");
```

### Java: Spring Boot

```yaml
spring:
  kafka:
    bootstrap-servers: localhost:9092
    client-id: analytics-service
    producer:
      acks: all
      key-serializer: org.apache.kafka.common.serialization.StringSerializer
      value-serializer: org.apache.kafka.common.serialization.StringSerializer
      properties:
        enable.idempotence: true
    consumer:
      group-id: analytics
      auto-offset-reset: earliest
      enable-auto-commit: false              # Spring Kafka quản lý commit (bài 10)
      key-deserializer: org.apache.kafka.common.serialization.StringDeserializer
      value-deserializer: org.apache.kafka.common.serialization.StringDeserializer
```

Chi tiết từng khóa ở [bài 5](05-reliable-producer.md), [bài 6](06-consumer-groups.md), [bài 10](10-spring-kafka.md), [bài 11](11-dotnet-confluent-kafka.md).

---

## 🛒 Áp dụng vào bookstore

Kho mã có thư mục `infra/kafka/`:

```
infra/kafka/
├── docker-compose.kafka.yml        ← 1 node + Schema Registry + Kafka UI + kafka-init (dev)
├── docker-compose.kafka-3node.yml  ← 3 node, dùng khi thử replication/failover
├── topics.md                       ← danh sách topic: chủ sở hữu, key, partition, retention, schema
└── k8s/topics/*.yaml               ← Strimzi KafkaTopic cho staging/production
```

`topics.md` là "hợp đồng" giữa các team:

| Topic | Chủ sở hữu | Key | Partition | Retention | Cleanup |
|---|---|---|---|---|---|
| `sales.order-events` | Sales | `orderId` | 12 | 90 ngày | delete |
| `payment.payment-events` | Payment | `orderId` | 12 | 90 ngày | delete |
| `inventory.stock-events` | Inventory | `bookId` | 6 | 7 ngày | delete |
| `catalog.books` | Catalog | `bookId` | 6 | vĩnh viễn | compact |

Quy ước khởi động cho dev mới: `docker compose -f infra/kafka/docker-compose.kafka.yml up -d`, mở `http://localhost:8080`, chạy service với `Kafka:BootstrapServers=localhost:9092`.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| `advertised.listeners` chỉ có tên trong Docker | Client trên host kết nối bootstrap được rồi lỗi ở bước sau | Listener INTERNAL + EXTERNAL (mục 1) |
| Ba node cùng quảng bá `localhost:9092` | Client trên host luôn đi vào một node | Mỗi node một cổng EXTERNAL riêng |
| Dùng compose/tài liệu có ZooKeeper, lệnh `--zookeeper` | Không chạy với Kafka 4 | KRaft, `--bootstrap-server` |
| Replication factor của topic nội bộ = 3 trên cluster 1 node | Consumer group/transaction không hoạt động (không tạo được `__consumer_offsets`) | Đặt = 1 cho một node |
| Để `auto.create.topics.enable=true` | Gõ sai tên topic là có topic mới với cấu hình mặc định | Tắt, tạo topic chủ động |
| Reset offset khi consumer của group đang chạy | Lệnh bị từ chối, hoặc reset không như mong đợi | Dừng consumer, `--dry-run`, rồi `--execute` |
| Đặt `ClientId`/`client.id` mặc định | Không phân biệt được ứng dụng trong log, metric, quota | Tên service rõ ràng |
| Mở Kafka UI không xác thực trên môi trường dùng chung | Ai cũng xóa được topic | Xác thực + phân quyền |

---

## 💼 Câu hỏi phỏng vấn

**1. `listeners` và `advertised.listeners` khác nhau thế nào?**
<details><summary>Đáp án</summary>

`listeners` là địa chỉ và cổng broker mở để lắng nghe. `advertised.listeners` là địa chỉ broker quảng bá cho client trong metadata; client dùng địa chỉ này để kết nối trực tiếp tới leader của partition. Nếu địa chỉ quảng bá không truy cập được từ phía client (ví dụ tên host trong mạng Docker), client kết nối bootstrap được nhưng thất bại khi gửi/nhận. Giải pháp là dùng nhiều listener cho các mạng khác nhau.
</details>

**2. Chế độ "combined" (`process.roles=broker,controller`) là gì? Có dùng cho production không?**
<details><summary>Đáp án</summary>

Một node vừa làm broker vừa làm controller KRaft. Cách này tiện cho dev và cluster nhỏ. Production thường tách controller riêng (3 hoặc 5 node) để tải dữ liệu của broker không ảnh hưởng tới quản lý metadata, và để có thể nâng cấp, mở rộng broker độc lập.
</details>

**3. Vì sao nên tắt `auto.create.topics.enable`?**
<details><summary>Đáp án</summary>

Topic được tạo ngầm với cấu hình mặc định của broker (số partition, replication, retention) thường không phù hợp; gõ sai tên topic sẽ tạo topic rác và dữ liệu đi nhầm chỗ. Tạo topic chủ động (bằng code hoặc hạ tầng dạng code) giúp cấu hình được review và nhất quán giữa các môi trường.
</details>

**4. Làm sao cho một consumer group đọc lại dữ liệu từ một thời điểm trong quá khứ?**
<details><summary>Đáp án</summary>

Dừng toàn bộ consumer của group, chạy `kafka-consumer-groups.sh --group <g> --topic <t> --reset-offsets --to-datetime <thời điểm> --dry-run` để xem trước, rồi `--execute`. Khởi động lại consumer, group sẽ đọc từ offset mới. Cũng có thể làm trong code bằng `offsetsForTimes` + `seek`. Cần đảm bảo consumer xử lý idempotent vì dữ liệu sẽ được xử lý lại.
</details>

**5. Cột LAG trong `kafka-consumer-groups --describe` nghĩa là gì?**
<details><summary>Đáp án</summary>

Hiệu giữa log-end offset (offset tiếp theo sẽ được ghi) và offset đã commit của group trên mỗi partition, tức số bản ghi group chưa xử lý. Lag tăng liên tục nghĩa là consumer xử lý chậm hơn tốc độ ghi, hoặc đã dừng.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Dựng compose một node ở mục 2. Từ máy host, chạy producer C# hoặc Java ở [bài 1](01-kafka-fundamentals.md) với `localhost:9092`; sau đó đổi `KAFKA_ADVERTISED_LISTENERS` chỉ còn `INTERNAL://kafka:29092` và quan sát lỗi.
2. Dùng CLI tạo topic, gửi 5 bản ghi có key, đọc lại kèm partition/offset/key; xem cùng dữ liệu trên Kafka UI.

**Trung bình**
3. Dựng cluster ba node, tạo topic RF=3 và `min.insync.replicas=2`. Dừng một node, dùng `kafka-topics --describe` quan sát leader và ISR; dừng thêm node thứ hai và thử gửi bằng producer `acks=all`.
4. Viết init container tạo đủ bốn topic của bookstore theo bảng ở mục "Áp dụng"; chạy lại nhiều lần để kiểm tra `--if-not-exists`.

**Nâng cao**
5. Chạy `kafka-producer-perf-test` với các tổ hợp `acks` (0, 1, all), `linger.ms` (0, 10, 50), `compression.type` (none, lz4, zstd); ghi bảng thông lượng và độ trễ, giải thích kết quả (sẽ dùng lại ở [bài 5](05-reliable-producer.md)).
6. Dựng môi trường dev bằng .NET Aspire (`AddKafka().WithKafkaUI()`) cho một service C# và so sánh với cách dùng compose.

---

## 🔗 Tài liệu tham khảo

- [Apache Kafka Docker image](https://hub.docker.com/r/apache/kafka) · [hướng dẫn cấu hình image](https://github.com/apache/kafka/blob/trunk/docker/examples/README.md)
- [Kafka: KRaft configuration](https://kafka.apache.org/documentation/#kraft_config) · [Broker configs (listeners)](https://kafka.apache.org/documentation/#brokerconfigs)
- Robin Moffatt: [Kafka Listeners – Explained](https://www.confluent.io/blog/kafka-listeners-explained/)
- [kcat](https://github.com/edenhill/kcat) · [Kafka UI (kafbat)](https://github.com/kafbat/kafka-ui)
- [.NET Aspire Kafka integration](https://learn.microsoft.com/dotnet/aspire/messaging/kafka-integration)
- [Spring Boot: Apache Kafka support](https://docs.spring.io/spring-boot/reference/messaging/kafka.html)
- Liên quan trong repo: [Docker Compose](../03-docker/07-docker-compose.md) · [RabbitMQ bài 2](../09-rabbitmq/02-setup-tools.md)
