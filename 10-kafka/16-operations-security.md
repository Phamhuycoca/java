# Bài 16: Vận hành, giám sát & bảo mật 🔴

> Chuyên đề: Kafka · [← Bài trước](15-cluster-performance.md) · [Roadmap](ROADMAP.md) · [Bài sau →](17-case-study-bookstore.md)

> **Bối cảnh:** 2 giờ sáng, consumer của ShippingService đứng im vì một connection DB bị treo. 8 giờ sáng, bộ phận chăm sóc khách hàng gọi: "từ đêm qua không đơn nào có mã vận đơn". Lag khi đó là 3 triệu bản ghi, và **không cảnh báo nào kêu**: dashboard chỉ theo dõi CPU và RAM của broker, tất cả đều xanh. Hai tuần sau, một thực tập sinh mở Kafka UI trên mạng nội bộ, tưởng mình đang ở môi trường dev, và xóa topic `inventory.stock-events` của production. UI không yêu cầu đăng nhập; mọi service nối tới Kafka bằng `PLAINTEXT` không tài khoản, nên cũng không ai chứng minh được lệnh xóa đến từ đâu. Bài này lấp hai lỗ hổng đó: **thấy được** hệ thống đang làm gì, và **kiểm soát** ai được làm gì.

## 🎯 Mục tiêu

- Đo **consumer lag** đúng cách: theo số bản ghi, theo thời gian, và phát hiện consumer đứng yên.
- Chọn metric broker, client và Kafka Connect cần theo dõi; viết cảnh báo ít mà đúng.
- Có **runbook** cho các sự cố thường gặp.
- Bảo mật ba lớp: **TLS** (mã hóa), **SASL/mTLS** (xác thực), **ACL** (phân quyền); thêm quota.
- Cấu hình client C# và Spring với SASL_SSL.
- Chạy Kafka trên Kubernetes với **Strimzi**; cân nhắc dịch vụ managed.

## 🧰 Chuẩn bị

- Cluster, quy trình restart và reassign: [bài 15](15-cluster-performance.md).
- Prometheus, Grafana: [Kubernetes bài 13](../04-kubernetes/13-observability.md); operator: [Kubernetes bài 16](../04-kubernetes/16-cloud-operator-mesh.md).

---

## 📚 Phần A: Giám sát

### 1. Consumer lag

```
lag của một partition = log end offset − offset đã commit
```

| Cách đo | Ưu | Hạn chế |
|---|---|---|
| `kafka-consumer-groups.sh --describe` | Có sẵn | Chỉ xem tức thời |
| Metric của client (`records-lag-max`) | Chi tiết | **Consumer chết thì metric biến mất theo** |
| **Exporter bên ngoài** (kafka-exporter, KMinion, Burrow) | Vẫn báo khi consumer đã chết | Thêm một thành phần |

Cảnh báo phải dựa trên exporter bên ngoài. Trong Bối cảnh, consumer bị treo, nên thứ cần theo dõi lại chính là thứ đã im lặng.

**Đừng chỉ đặt ngưỡng số bản ghi.** 10.000 bản ghi là 3 giây với `analytics.page-views` nhưng là nửa giờ với một service gọi API chậm. Ba câu hỏi hữu ích hơn:

| Câu hỏi | Tín hiệu |
|---|---|
| Consumer có **đứng yên** không? | Lag > 0 mà offset đã commit không tiến trong 10 phút |
| Dữ liệu đang **trễ bao lâu**? | Tuổi của bản ghi cũ nhất chưa xử lý (hoặc ước lượng: lag / tốc độ tiêu thụ) |
| Có nguy cơ **mất dữ liệu** không? | Độ trễ vượt 50% retention của topic ([bài 4](04-storage-retention-compaction.md), mục 4) |

> Với topic có transaction, lag thường không về đúng 0 vì control marker cũng chiếm offset ([bài 8](08-exactly-once-transactions.md)). Đừng viết cảnh báo `lag > 0`.

### 2. Metric của broker

Broker công bố metric qua JMX; **JMX exporter** chuyển sang Prometheus.

| Metric (JMX) | Bình thường | Ý nghĩa khi khác |
|---|---|---|
| `KafkaController: OfflinePartitionsCount` | 0 | **Khẩn**: partition không có leader, không đọc ghi được |
| `ReplicaManager: UnderMinIsrPartitionCount` | 0 | **Khẩn**: producer `acks=all` đang bị từ chối |
| `ReplicaManager: UnderReplicatedPartitions` | 0 | Mất bớt khả năng chịu lỗi; bình thường trong lúc restart |
| `KafkaController: ActiveControllerCount` (tổng cluster) | 1 | Khác 1 kéo dài: vấn đề ở controller quorum |
| `ReplicaManager: IsrShrinksPerSec` | ~0 | ISR co giãn liên tục: đĩa, mạng hoặc GC |
| `KafkaRequestHandlerPool: RequestHandlerAvgIdlePercent` | > 0,3 | Thread I/O bão hòa |
| `RequestMetrics: TotalTimeMs` (Produce, Fetch) p99 | Theo đường cơ sở | Độ trễ tăng |
| `BrokerTopicMetrics: BytesInPerSec / BytesOutPerSec` | Theo đường cơ sở | So với băng thông đã tính ở [bài 15](15-cluster-performance.md) |
| Dung lượng đĩa (node exporter) | < 70% | **Đĩa đầy làm broker dừng** |

### 3. Metric của ứng dụng và Connect

| Nguồn | Theo dõi |
|---|---|
| Producer | `record-error-rate`, `record-retry-rate`, `request-latency-avg` ([bài 5](05-reliable-producer.md)) |
| Consumer | Thời gian xử lý, độ trễ đầu-cuối, số lần rebalance ([bài 15](15-cluster-performance.md)) |
| Retry/DLT | Số bản ghi mới trong `*.dlt`, lag của group retry ([bài 7](07-error-handling-retry-dlt.md)) |
| Kafka Connect | Task `FAILED`, độ trễ replication slot ([bài 12](12-outbox-cdc-connect.md)) |
| Kafka Streams | Bản ghi bị bỏ do đến muộn, thời gian khôi phục store ([bài 14](14-kafka-streams.md)) |

### 4. Luật cảnh báo

```yaml
groups:
  - name: kafka
    rules:
      # P1: gọi người trực
      - alert: KafkaOfflinePartitions
        expr: sum(kafka_controller_kafkacontroller_offlinepartitionscount) > 0
        for: 1m
        labels: { severity: page }

      - alert: KafkaUnderMinIsr
        expr: sum(kafka_server_replicamanager_underminisrpartitioncount) > 0
        for: 2m
        labels: { severity: page }

      - alert: ConsumerGroupStuck          # sự cố 2 giờ sáng
        expr: |
          sum by (consumergroup, topic) (kafka_consumergroup_lag) > 100
          and
          sum by (consumergroup, topic) (rate(kafka_consumergroup_current_offset[10m])) == 0
        for: 10m
        labels: { severity: page }
        annotations:
          summary: "{{ $labels.consumergroup }} không xử lý {{ $labels.topic }} trong 10 phút"

      # P2: báo team sở hữu
      - alert: ConsumerLagTooOld           # với tốc độ hiện tại cần hơn 15 phút để đuổi kịp
        expr: |
          sum by (consumergroup, topic) (kafka_consumergroup_lag)
          / sum by (consumergroup, topic) (rate(kafka_consumergroup_current_offset[5m])) > 900
        for: 15m
        labels: { severity: ticket }

      - alert: DeadLetterReceived
        expr: sum by (topic) (increase(kafka_topic_partition_current_offset{topic=~".+\\.dlt"}[10m])) > 0
        labels: { severity: ticket }

      - alert: KafkaDiskFillingUp          # ngoại suy: đầy trong 24 giờ
        expr: predict_linear(node_filesystem_avail_bytes{mountpoint="/var/lib/kafka"}[6h], 24*3600) < 0
        for: 30m
        labels: { severity: ticket }
```

> Tên metric của broker phụ thuộc **cấu hình luật của JMX exporter**; tên metric lag ở trên theo kafka-exporter. Mở trang `/metrics` của bạn để đối chiếu trước khi dùng. Sau đó **thử từng cảnh báo**: dừng một consumer và xem có ai được gọi không.

Chỉ gọi người dậy lúc nửa đêm khi khách hàng bị ảnh hưởng **và** có việc cần làm ngay. Under-replicated partition trong lúc restart theo kế hoạch không thuộc loại đó.

---

## 📚 Phần B: Runbook

| Sự cố | Kiểm tra | Xử lý |
|---|---|---|
| **Consumer đứng yên** | `--describe --group G --members`: còn thành viên không? Log pod? Thread dump | Không còn thành viên: xem vì sao pod không chạy. Còn thành viên mà offset đứng: treo ở DB/API, hoặc kẹt ở một bản ghi lỗi. Lấy thread dump rồi restart |
| **Lag tăng đều** | Lệch theo partition? Thời gian xử lý? Lưu lượng vào tăng? | Lệch: hot partition ([bài 3](03-topics-partitions-replication.md)). Đều: thêm instance tới số partition, ghi theo lô, sửa phụ thuộc chậm |
| **Rebalance liên tục** | Log `max.poll.interval.ms exceeded`, pod OOM? | Giảm `max.poll.records`, thêm timeout cho lời gọi ngoài ([bài 6](06-consumer-groups.md)) |
| **Producer báo `NotEnoughReplicas`** | `--describe --under-min-isr-partitions` | Khôi phục broker đang thiếu. **Đừng** vội hạ `min.insync.replicas` xuống 1: đó là chấp nhận rủi ro mất dữ liệu, cần người có thẩm quyền quyết định |
| **Partition không có leader** | `--describe --unavailable-partitions` | Khôi phục broker từng ở trong ISR. Unclean election là lựa chọn cuối, chấp nhận mất bản ghi |
| **Đĩa gần đầy** | `kafka-log-dirs.sh`: topic nào lớn nhất? | Giảm `retention.ms` tạm thời của topic ít quan trọng, hoặc mở rộng đĩa. **Không xóa file segment bằng tay** |
| **Bản ghi trong DLT** | Header `x-exception-class`, `x-original-*` | Sửa nguyên nhân rồi redrive ([bài 7](07-error-handling-retry-dlt.md)) |
| **WAL của DB phình to** | `pg_replication_slots`, trạng thái connector | Restart task; gỡ connector thì xóa slot ([bài 12](12-outbox-cdc-connect.md)) |

```bash
# Bộ lệnh khởi đầu cho hầu hết sự cố
kafka-topics.sh          --bootstrap-server $BS --command-config admin.properties --describe --unavailable-partitions
kafka-topics.sh          --bootstrap-server $BS --command-config admin.properties --describe --under-min-isr-partitions
kafka-consumer-groups.sh --bootstrap-server $BS --command-config admin.properties --describe --group shipping-service
kafka-metadata-quorum.sh --bootstrap-server $BS --command-config admin.properties describe --status
```

Đuổi kịp lag 3 triệu bản ghi: tính trước. Tiêu thụ 2.000 bản ghi/s, lưu lượng mới 500/s, thì cần `3.000.000 / (2.000 − 500) ≈ 33 phút`. Nói con số đó cho bộ phận chăm sóc khách hàng hữu ích hơn "đang xử lý".

---

## 📚 Phần C: Bảo mật

### 5. Ba lớp

| Lớp | Câu hỏi | Công cụ |
|---|---|---|
| Mã hóa | Có ai nghe lén không? | TLS |
| Xác thực | Bạn là ai? | SASL hoặc mTLS |
| Phân quyền | Bạn được làm gì? | ACL |

`security.protocol` kết hợp hai lớp đầu:

| Giá trị | Mã hóa | Xác thực |
|---|---|---|
| `PLAINTEXT` | ❌ | ❌ |
| `SSL` | ✅ | Chứng chỉ client (mTLS), nếu broker yêu cầu |
| `SASL_PLAINTEXT` | ❌ | ✅ nhưng không mã hóa: tránh |
| **`SASL_SSL`** | ✅ | ✅ |

| Cơ chế | Hợp với |
|---|---|
| **SCRAM-SHA-512** | User/mật khẩu do Kafka quản lý, mật khẩu không gửi trực tiếp qua mạng; dễ bắt đầu |
| **OAUTHBEARER** | Token ngắn hạn từ identity provider (Keycloak, Entra ID); quản lý tập trung |
| **mTLS** | Mỗi service một chứng chỉ, tự gia hạn bằng cert-manager/Strimzi |
| PLAIN | Mật khẩu gửi thẳng, chỉ chấp nhận được khi có TLS; thường gặp ở dịch vụ managed |
| GSSAPI | Tổ chức đã có Kerberos |

TLS làm mất tối ưu zero-copy ([bài 1](01-kafka-fundamentals.md)) nên broker tốn CPU hơn. Tính vào kích thước cluster, đừng lấy đó làm lý do bỏ mã hóa.

Kafka **không mã hóa dữ liệu trên đĩa**: dùng mã hóa volume, và mã hóa từng trường với dữ liệu nhạy cảm ([bài 4](04-storage-retention-compaction.md), mục 8).

### 6. ACL

Bật authorizer và **từ chối mặc định** (đặt ở cả broker và controller):

```properties
authorizer.class.name=org.apache.kafka.metadata.authorizer.StandardAuthorizer
allow.everyone.if.no.acl.found=false
super.users=User:kafka-admin
```

```bash
ACL="kafka-acls.sh --bootstrap-server $BS --command-config admin.properties"

# Tạo user SCRAM
kafka-configs.sh --bootstrap-server $BS --command-config admin.properties --alter \
  --entity-type users --entity-name shipping-service \
  --add-config "SCRAM-SHA-512=[password=$SHIPPING_PW]"

# shipping-service: đọc sự kiện đơn hàng bằng group của mình (gồm cả group retry)
$ACL --add --allow-principal User:shipping-service --operation Read --operation Describe \
  --topic sales.order-events.v2
$ACL --add --allow-principal User:shipping-service --operation Read \
  --group shipping-service --resource-pattern-type prefixed

# Ghi vào miền của mình
$ACL --add --allow-principal User:shipping-service --operation Write --operation Describe \
  --topic shipping. --resource-pattern-type prefixed

# Đọc/ghi retry và DLT CỦA MÌNH
$ACL --add --allow-principal User:shipping-service --operation Read --operation Write --operation Describe \
  --topic sales.order-events.v2.shipping-service. --resource-pattern-type prefixed
```

Ba chi tiết hay vấp:
- **Consumer cần hai quyền**: `Read` trên topic **và** `Read` trên group. Thiếu cái sau thì nhận `GroupAuthorizationException`.
- **Tiền tố rộng quá thì hở.** Retry/DLT của Shipping có tên bắt đầu bằng `sales.` ([bài 7](07-error-handling-retry-dlt.md)). Cấp cho nó cả tiền tố `sales.` là cho phép giả mạo sự kiện đơn hàng. Phải dùng tiền tố đầy đủ như trên.
- **Producer có transaction** cần thêm `Write` và `Describe` trên `--transactional-id`; **Kafka Streams** cần quyền tạo và quản lý topic có tiền tố `application.id`.

Không cấp cho ứng dụng quyền `Create`, `Alter`, `Delete` trên topic: topic do hạ tầng quản lý. Nếu có lớp này, lệnh xóa topic trong Bối cảnh đã bị từ chối.

### 7. Mạng, công cụ và khóa bí mật

- Listener cho client dùng `SASL_SSL`; listener giữa các broker và controller cũng phải được bảo vệ, và không mở cho mạng ứng dụng.
- **Kafka UI**: bật đăng nhập SSO, production mặc định **chỉ đọc**, tài khoản Kafka của UI cũng chỉ có quyền đọc. Đổi màu giao diện theo môi trường.
- **Kafka Connect REST API** cho phép chạy connector với quyền của worker: không mở ra ngoài, giới hạn bằng NetworkPolicy.
- **Schema Registry** cũng cần xác thực; chỉ pipeline được ghi ([bài 9](09-schema-event-design.md)).
- Mật khẩu nằm trong Vault hoặc Secret, không nằm trong Git. Xoay vòng bằng cách tạo user mới, chuyển ứng dụng, rồi xóa user cũ.
- Bật log của authorizer (`kafka.authorizer.logger`) để truy vết thao tác bị từ chối và thao tác quản trị.
- **Quota** theo user là một phần của bảo mật: ngăn một client lỗi làm nghẽn cluster ([bài 15](15-cluster-performance.md), mục 9).

### 8. Chuyển cluster đang chạy PLAINTEXT sang bảo mật

Làm từng lớp, không tắt dịch vụ:

```
1. Thêm listener SASL_SSL BÊN CẠNH listener cũ (rolling restart)
2. Tạo user và ACL cho từng service; bật authorizer, tạm để allow.everyone.if.no.acl.found=true
     ⚠️ tùy chọn này chỉ mở cho tài nguyên CHƯA có ACL nào. Topic vừa có ACL đầu tiên là client ẩn danh bị chặn ngay,
        nên trong giai đoạn này phải cấp cả quyền cho User:ANONYMOUS trên các topic đó
3. Chuyển từng service sang listener mới; theo dõi kết nối còn lại trên listener cũ
4. Không còn ai dùng: gỡ ACL của ANONYMOUS, đặt allow.everyone.if.no.acl.found=false
5. Gỡ listener PLAINTEXT
```

> ☕ **So với RabbitMQ:** RabbitMQ có vhost và quyền configure/write/read theo regex ([RabbitMQ bài 16](../09-rabbitmq/16-operations-security.md)). Kafka không có vhost: ranh giới giữa các team nằm ở **tiền tố tên** của topic, group và transactional id. Đó là lý do quy ước đặt tên ở bài 3 quan trọng đến vậy.

---

## 💻 Code: client bảo mật

### C#: extension `WithSecurity` (dùng ở bài 11)

```csharp
public sealed class KafkaOptions
{
    public required string BootstrapServers { get; init; }
    public required string ClientId { get; init; }
    public string? SchemaRegistryUrl { get; init; }
    public string? SaslUsername { get; init; }
    public string? SaslPassword { get; init; }      // từ Secret / Vault
    public string? CaCertPath { get; init; }        // CA nội bộ, dạng PEM
}

public static class KafkaSecurityExtensions
{
    public static T WithSecurity<T>(this T config, KafkaOptions o) where T : ClientConfig
    {
        if (string.IsNullOrEmpty(o.SaslUsername)) return config;       // dev: PLAINTEXT

        config.SecurityProtocol = SecurityProtocol.SaslSsl;
        config.SaslMechanism = SaslMechanism.ScramSha512;
        config.SaslUsername = o.SaslUsername;
        config.SaslPassword = o.SaslPassword;
        config.SslCaLocation = o.CaCertPath;
        return config;
    }
}
```

Nên thêm một bước kiểm tra lúc khởi động: môi trường production mà `SaslUsername` rỗng thì **dừng ứng dụng**, thay vì âm thầm chạy PLAINTEXT.

### Spring Boot

```yaml
spring:
  config:
    activate:
      on-profile: production
  kafka:
    bootstrap-servers: kafka-bootstrap.kafka.svc:9093
    security:
      protocol: SASL_SSL
    properties:
      sasl.mechanism: SCRAM-SHA-512
      sasl.jaas.config: >-
        org.apache.kafka.common.security.scram.ScramLoginModule required
        username="${KAFKA_USERNAME}" password="${KAFKA_PASSWORD}";
      ssl.truststore.type: PEM
      ssl.truststore.location: /etc/kafka/ca/ca.crt
```

`admin.properties` cho CLI dùng đúng bốn khóa này (`security.protocol`, `sasl.mechanism`, `sasl.jaas.config`, `ssl.truststore.*`).

Đừng tắt kiểm tra tên máy chủ (`ssl.endpoint.identification.algorithm=` rỗng) để "sửa" lỗi chứng chỉ. Lỗi đó thường nghĩa là chứng chỉ thiếu tên trong SAN, hãy cấp lại chứng chỉ.

---

## 📚 Phần D: Kubernetes và dịch vụ managed

### 9. Strimzi

```yaml
apiVersion: kafka.strimzi.io/v1beta2
kind: KafkaNodePool
metadata:
  name: controller
  labels: { strimzi.io/cluster: bookstore }
spec:
  replicas: 3
  roles: [controller]
  storage: { type: persistent-claim, size: 50Gi, class: fast-ssd }
---
apiVersion: kafka.strimzi.io/v1beta2
kind: KafkaNodePool
metadata:
  name: broker
  labels: { strimzi.io/cluster: bookstore }
spec:
  replicas: 6
  roles: [broker]
  storage: { type: persistent-claim, size: 2Ti, class: fast-ssd }
  resources:
    requests: { cpu: "4", memory: 32Gi }
    limits: { memory: 32Gi }
  jvmOptions: { "-Xms": 6g, "-Xmx": 6g }        # phần còn lại cho page cache
---
apiVersion: kafka.strimzi.io/v1beta2
kind: Kafka
metadata:
  name: bookstore
spec:
  kafka:
    version: 4.1.0
    listeners:
      - name: tls
        port: 9093
        type: internal
        tls: true
        authentication: { type: scram-sha-512 }
    authorization: { type: simple, superUsers: [kafka-admin] }
    rack: { topologyKey: topology.kubernetes.io/zone }
    config:
      default.replication.factor: 3
      min.insync.replicas: 2
      offsets.topic.replication.factor: 3
      transaction.state.log.replication.factor: 3
      transaction.state.log.min.isr: 2
      auto.create.topics.enable: false
  entityOperator: { topicOperator: {}, userOperator: {} }
  kafkaExporter: {}                              # metric consumer lag
  cruiseControl: {}
```

Topic và quyền cũng là tài nguyên trong Git:

```yaml
apiVersion: kafka.strimzi.io/v1beta2
kind: KafkaTopic
metadata:
  name: sales.order-events.v2
  labels: { strimzi.io/cluster: bookstore }
spec:
  partitions: 24
  replicas: 3
  config: { retention.ms: 7776000000, min.insync.replicas: 2 }
---
apiVersion: kafka.strimzi.io/v1beta2
kind: KafkaUser
metadata:
  name: shipping-service
  labels: { strimzi.io/cluster: bookstore }
spec:
  authentication: { type: scram-sha-512 }        # operator tự tạo Secret chứa mật khẩu
  authorization:
    type: simple
    acls:
      - resource: { type: topic, name: sales.order-events.v2, patternType: literal }
        operations: [Read, Describe]
      - resource: { type: topic, name: sales.order-events.v2.shipping-service., patternType: prefix }
        operations: [Read, Write, Describe]
      - resource: { type: topic, name: shipping., patternType: prefix }
        operations: [Write, Describe]
      - resource: { type: group, name: shipping-service, patternType: prefix }
        operations: [Read]
  quotas: { producerByteRate: 10485760, consumerByteRate: 52428800 }
```

Strimzi lo phần rolling restart (chờ replica đồng bộ), chứng chỉ, user và topic. Nó **không** tự chuyển partition sang broker mới: cần `KafkaRebalance`.

> `apiVersion`, phiên bản Kafka hỗ trợ và một số trường thay đổi theo bản Strimzi (các bản mới chuyển sang API `v1`). Bản cũ còn cần annotation để bật KRaft và node pool. Đối chiếu tài liệu của bản bạn cài.
>
> ⚠️ Xóa tài nguyên `KafkaTopic` là **xóa topic thật**. Bảo vệ bằng RBAC, review Git, và tắt tự động prune cho loại tài nguyên này trong Argo CD/Flux.

### 10. Tự vận hành hay dùng managed?

| | Tự vận hành (Strimzi, VM) | Managed |
|---|---|---|
| Kiểm soát cấu hình | Toàn bộ | Bị giới hạn |
| Nâng cấp, thay đĩa, cân bằng lại | Team bạn | Nhà cung cấp, mức độ tùy dịch vụ |
| Chi phí | Máy + **thời gian con người** | Theo lưu lượng, có thể cao khi lưu lượng lớn |
| Hợp với | Có người chuyên trách, yêu cầu đặt dữ liệu tại chỗ | Team nhỏ, muốn tập trung vào sản phẩm |

Các lựa chọn phổ biến: Confluent Cloud, Amazon MSK, Aiven, Redpanda Cloud, Azure Event Hubs. Event Hubs nói giao thức Kafka nhưng **không phải** Kafka: kiểm tra những tính năng bạn dùng (transaction, compaction, Kafka Streams, giao thức rebalance mới) theo từng gói dịch vụ. Dù chọn managed, thì lag, DLT, schema, ACL và idempotency vẫn là việc của bạn.

---

## 🛒 Áp dụng vào bookstore

| Lỗ hổng | Khắc phục |
|---|---|
| Lag 3 triệu không ai biết | kafka-exporter + cảnh báo `ConsumerGroupStuck`, gọi người trực sau 20 phút |
| Consumer treo không tự khởi động lại | Liveness theo heartbeat ([bài 11](11-dotnet-confluent-kafka.md)), timeout cho mọi lời gọi DB/API |
| UI xóa được topic production | SSO, chỉ đọc; đổi topic qua Git |
| Kết nối ẩn danh | SASL_SSL + SCRAM, mỗi service một `KafkaUser` |
| Topic bị xóa | Dựng lại bằng cách phát snapshot tồn kho từ DB của InventoryService; Kafka không phải bản sao lưu duy nhất |

**Dashboard một trang cho người trực**, đọc từ trên xuống:
1. Khách hàng: thời gian từ `placed` tới `shipped`, số đơn kẹt.
2. Consumer: độ trễ theo thời gian của từng group, bản ghi mới trong DLT.
3. Cluster: offline, under-min-ISR, under-replicated.
4. Tài nguyên: đĩa, mạng, thread idle.

**Checklist trước khi lên production**
- [ ] RF 3, `min.insync.replicas` 2, tắt auto-create và unclean election
- [ ] Mọi topic có chủ sở hữu, retention, schema trong Git
- [ ] TLS + SASL ở mọi listener; ACL từ chối mặc định; mỗi service một tài khoản
- [ ] Mọi consumer có DLT, idempotency, cảnh báo đứng yên
- [ ] Quota cho client nạp dữ liệu lớn
- [ ] Đã **thử** cảnh báo, rolling restart, mất một broker, redrive DLT
- [ ] Runbook có link ngay trong nội dung cảnh báo

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Chỉ giám sát CPU/RAM của broker | Consumer chết mà mọi thứ vẫn xanh | Lag và tiến độ offset từ exporter ngoài |
| Một ngưỡng lag cho mọi group | Báo động giả hoặc bỏ sót | Theo thời gian trễ và trạng thái đứng yên |
| Hạ `min.insync.replicas` ngay khi ghi lỗi | Mất dữ liệu nếu broker còn lại chết | Khôi phục broker trước |
| Xóa file segment khi đầy đĩa | Hỏng partition | Giảm retention, mở rộng đĩa |
| Quên quyền trên group | `GroupAuthorizationException` | Cấp `Read` cho cả topic và group |
| ACL tiền tố quá rộng | Service giả mạo được sự kiện miền khác | Tiền tố đủ dài |
| Dùng chung một tài khoản cho mọi service | Không truy vết, không thu hồi riêng được | Mỗi service một user |
| Cảnh báo chưa bao giờ được thử | Im lặng đúng lúc cần | Diễn tập định kỳ |
| Coi Kafka là bản sao lưu | Xóa nhầm topic là mất | Dữ liệu gốc ở DB, hoặc sink sang object storage |

---

## 💼 Câu hỏi phỏng vấn

**1. Bạn giám sát consumer lag như thế nào?**
<details><summary>Đáp án</summary>

Dùng exporter bên ngoài đọc offset đã commit và log end offset, vì metric của client biến mất khi consumer chết. Cảnh báo khi offset không tiến trong lúc còn lag, khi độ trễ tính theo thời gian vượt SLA của từng group, và khi độ trễ tiến gần retention. Không dùng một ngưỡng số bản ghi chung cho mọi group.
</details>

**2. Metric broker nào quan trọng nhất?**
<details><summary>Đáp án</summary>

OfflinePartitionsCount (partition không có leader), UnderMinIsrPartitionCount (ghi bị từ chối), UnderReplicatedPartitions (giảm khả năng chịu lỗi), ActiveControllerCount, dung lượng đĩa, độ trễ request p99 và tỉ lệ rảnh của request handler. Hai metric đầu cần gọi người trực ngay.
</details>

**3. Lag của một group tăng vọt lúc nửa đêm. Các bước xử lý?**
<details><summary>Đáp án</summary>

Xem group còn thành viên không và offset có tiến không. Offset đứng: consumer chết, treo hoặc kẹt ở một bản ghi; xem log, lấy thread dump, restart. Offset vẫn tiến: so tốc độ vào và ra, xem lag đều hay lệch theo partition, kiểm tra phụ thuộc chậm; thêm instance tới số partition. Ước lượng thời gian đuổi kịp và so với retention, tăng retention tạm thời nếu có nguy cơ mất dữ liệu.
</details>

**4. TLS, SASL và ACL khác nhau thế nào?**
<details><summary>Đáp án</summary>

TLS mã hóa đường truyền và xác thực máy chủ, với mTLS thì xác thực cả client. SASL xác thực danh tính client bằng SCRAM, OAuth, Kerberos. ACL quyết định danh tính đó được thao tác gì trên topic, group, transactional id, cluster. Production cần cả ba: thường là SASL_SSL cùng authorizer từ chối mặc định.
</details>

**5. Một consumer cần những quyền tối thiểu nào? Producer có transaction thì sao?**
<details><summary>Đáp án</summary>

Consumer cần Read trên topic và Read trên consumer group (Describe đi kèm). Producer cần Write trên topic. Producer có transaction cần thêm Write và Describe trên transactional id; nếu gửi offset vào transaction thì cần Read trên group. Ứng dụng không nên có quyền tạo, sửa hay xóa topic.
</details>

**6. Khi nào nên dùng Kafka managed?**
<details><summary>Đáp án</summary>

Khi team không có người chuyên trách vận hành, hoặc chi phí con người lớn hơn phần chênh lệch giá dịch vụ. Cần xét giới hạn cấu hình, tính năng được hỗ trợ, vị trí đặt dữ liệu, chi phí theo lưu lượng và khả năng rời đi. Trách nhiệm về consumer, schema, phân quyền và idempotency vẫn thuộc về team ứng dụng.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Thêm kafka-exporter, Prometheus và Grafana vào compose ở [bài 2](02-setup-tools.md); vẽ lag theo group; dừng một consumer và quan sát.
2. Tạo user và ACL cho một producer và một consumer; lần lượt bỏ từng quyền và ghi lại lỗi nhận được.

**Trung bình**
3. Cài `ConsumerGroupStuck`; làm handler treo; đo thời gian từ lúc treo tới lúc nhận cảnh báo.
4. Chuyển một cluster dev từ PLAINTEXT sang SASL_SSL theo mục 8 trong khi producer và consumer vẫn chạy; chứng minh không mất bản ghi.

**Nâng cao**
5. Dựng Strimzi trên kind với topic và user khai báo bằng YAML; xóa một pod broker, theo dõi operator khôi phục và các metric ở mục 2.
6. Tổ chức một buổi diễn tập: một người gây sự cố (treo consumer, tắt broker, làm đầy đĩa), người khác chỉ dùng dashboard và runbook để xử lý. Ghi lại chỗ runbook còn thiếu.

---

## 🔗 Tài liệu tham khảo

- [Kafka Documentation: Monitoring](https://kafka.apache.org/documentation/#monitoring) · [Security](https://kafka.apache.org/documentation/#security) · [Authorization and ACLs](https://kafka.apache.org/documentation/#security_authz)
- [Prometheus JMX exporter](https://github.com/prometheus/jmx_exporter) · [kafka-exporter](https://github.com/danielqsj/kafka_exporter) · [KMinion](https://github.com/redpanda-data/kminion) · [Burrow](https://github.com/linkedin/Burrow)
- [Strimzi documentation](https://strimzi.io/documentation/)
- *Kafka: The Definitive Guide*, 2nd ed., chương 11 (Securing Kafka), chương 13 (Monitoring Kafka)
- Liên quan trong repo: [RabbitMQ bài 16](../09-rabbitmq/16-operations-security.md) · [Kubernetes bài 12: RBAC & Security](../04-kubernetes/12-rbac-security.md) · [Kubernetes bài 13](../04-kubernetes/13-observability.md)
