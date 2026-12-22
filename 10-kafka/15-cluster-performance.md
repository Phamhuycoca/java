# Bài 15: Cluster, hiệu năng & tuning 🔴

> Chuyên đề: Kafka · [← Bài trước](14-kafka-streams.md) · [Roadmap](ROADMAP.md) · [Bài sau →](16-operations-security.md)

> **Bối cảnh:** Giữa ngày sale 12/12, ba broker của bookstore chạm 85% băng thông mạng. Team thêm gấp hai broker mới và chờ tải giảm. **Không có gì thay đổi**: Kafka không tự chuyển partition cũ sang broker mới. Một người chạy lệnh chuyển partition **không giới hạn tốc độ**; hàng terabyte dữ liệu bắt đầu sao chép, chiếm nốt phần mạng còn lại, và độ trễ gửi tăng từ 10 ms lên 4 giây. Tuần sau, khi nâng cấp phiên bản, script restart hai broker gần như cùng lúc: các partition có `min.insync.replicas=2` từ chối ghi trong 6 phút. Cluster không thiếu phần cứng, mà thiếu **quy trình**. Bài này nói về cách tính kích thước cluster, chuyển partition, nâng cấp an toàn, và tuning có đo đạc.

## 🎯 Mục tiêu

- Thiết kế **controller quorum** KRaft và bố trí broker theo zone.
- **Tính kích thước** cluster theo đĩa, mạng và khả năng chịu mất một broker.
- Thêm, bớt broker và **reassign partition** có giới hạn băng thông.
- **Nâng cấp** cluster theo kiểu rolling mà không gián đoạn ghi.
- Tuning producer, consumer, broker theo mục tiêu rõ ràng: thông lượng hay độ trễ.
- So sánh các mô hình nhiều trung tâm dữ liệu và **MirrorMaker 2**.

## 🧰 Chuẩn bị

- Cluster ba node ở [bài 2](02-setup-tools.md), replication và ISR ở [bài 3](03-topics-partitions-replication.md), lưu trữ và tiered storage ở [bài 4](04-storage-retention-compaction.md).

---

## 📚 Phần A: Bố trí cluster

### 1. Controller quorum

Metadata của cluster nằm trong một log do nhóm controller nhân bản bằng Raft. Quorum cần **đa số** còn sống để thay đổi metadata:

| Số controller | Chịu mất | Ghi chú |
|---|---|---|
| 1 | 0 | Chỉ cho dev |
| **3** | 1 | Lựa chọn thông thường |
| 5 | 2 | Cluster lớn, hoặc muốn vẫn chịu lỗi được trong lúc bảo trì một node |

- **Tách controller khỏi broker** trong production: broker quá tải không kéo theo việc quản lý metadata. Controller không cần máy lớn, nhưng cần đĩa ổn định và độ trễ thấp.
- **Mất quorum không lập tức làm dừng đọc/ghi.** Broker vẫn phục vụ theo metadata đang có, nhưng không bầu được leader mới, không tạo được topic, không cập nhật được ISR. Mỗi lỗi xảy ra thêm trong lúc này sẽ thành gián đoạn thật.
- Trải controller trên **ba zone**. Hai zone không bao giờ đủ: mất zone chứa hai controller là mất quorum.

```bash
kafka-metadata-quorum.sh --bootstrap-server $BS describe --status        # leader, voter, observer
kafka-metadata-quorum.sh --bootstrap-server $BS describe --replication   # controller nào đang tụt lại
```

> Thêm, bớt controller lúc đang chạy cần cluster dùng **quorum động** (KIP-853, từ Kafka 3.9, cấu hình bằng `controller.quorum.bootstrap.servers`). Cluster khai báo tĩnh bằng `controller.quorum.voters` không dùng được các lệnh `add-controller`/`remove-controller`; xem hướng dẫn chuyển đổi của phiên bản bạn dùng.

### 2. Broker theo zone

```
zone a: broker 1, 4 · controller 1      broker.rack=a
zone b: broker 2, 5 · controller 2      broker.rack=b
zone c: broker 3, 6 · controller 3      broker.rack=c

RF=3 → mỗi partition có một replica ở mỗi zone. Mất một zone: ISR còn 2 = min.insync.replicas → vẫn đọc và ghi được.
```

Giữ số broker **bằng nhau** giữa các zone. Lệch thì zone ít broker phải gánh nhiều replica hơn, vì mỗi partition vẫn cần một replica ở zone đó.

Lưu lượng giữa các zone thường bị tính tiền. Cho consumer đọc từ replica cùng zone:

```properties
# broker
replica.selector.class=org.apache.kafka.common.replica.RackAwareReplicaSelector
```

Phía client đặt `client.rack` (C#: `ClientRack`) bằng zone của pod. Đổi lại, độ trễ tăng nhẹ vì follower nhận dữ liệu sau leader.

### 3. Tính kích thước

Ký hiệu: `W` là tốc độ ghi vào cluster sau nén, `RF` là số replica, `C` là số consumer group đọc toàn bộ dữ liệu, `N` là số broker.

| Tài nguyên | Công thức cho mỗi broker |
|---|---|
| Đĩa | `W_trung_bình × retention × RF / N`, cộng 30–40% dự phòng |
| Mạng vào | `W_đỉnh × RF / N` |
| Mạng ra | `W_đỉnh × (RF − 1 + C) / N` |
| RAM | Heap 4–6 GB là đủ cho phần lớn cluster; **phần còn lại để cho page cache** |

**Luôn tính cho lúc đã mất một broker (hoặc một zone).** Ví dụ `W_đỉnh = 60 MB/s`, `RF = 3`, `C = 5`:

```
3 broker, bình thường: vào 60×3/3 = 60 MB/s     ra 60×(2+5)/3 = 140 MB/s
mất 1 broker, còn 2:   mỗi broker làm leader 30 MB/s, gửi cho 1 follower + 5 group
                       ra 30×(1+5) = 180 MB/s ≈ 1,44 Gbit/s
→ card 1 Gbit/s không đủ dù ngày thường trông vẫn ổn
```

Số consumer group ảnh hưởng tới mạng ra nhiều hơn số producer. Thêm hai team đọc `sales.order-events.v2` là thêm hai lần toàn bộ lưu lượng.

**Đĩa:** SSD/NVMe; hệ tập tin XFS; dữ liệu Kafka nằm riêng, không chung với hệ điều hành. RF=3 đã lo việc dư dữ liệu nên không cần RAID 5/6.

### 4. Bao nhiêu partition là quá nhiều?

Mỗi replica tốn file handle, bộ nhớ và một phần của mỗi lượt fetch giữa các broker. KRaft đã đẩy giới hạn của cluster lên rất cao so với thời ZooKeeper, nhưng giới hạn thực tế trên **từng broker** vẫn còn. Với broker cỡ vừa, vài nghìn replica là vùng thoải mái; trên mức đó thì đo trước khi tin.

Bookstore: 24 + 24 + 12 + 6 partition nghiệp vụ, cộng retry và DLT, khoảng 600 partition × RF 3 / 3 broker = 600 replica mỗi broker. Còn rất xa giới hạn.

---

## 📚 Phần B: Thay đổi cluster đang chạy

### 5. Thêm broker và reassign partition

Broker mới chỉ nhận partition của topic **tạo sau đó**. Partition cũ phải được chuyển có chủ đích.

```bash
# 1. Khai báo topic cần cân bằng lại
cat > topics.json <<'EOF'
{ "version": 1, "topics": [ { "topic": "sales.order-events.v2" }, { "topic": "payment.payment-events" } ] }
EOF

# 2. Sinh kế hoạch trên 5 broker. LƯU LẠI phần "Current partition replica assignment" để quay lui
kafka-reassign-partitions.sh --bootstrap-server $BS --generate \
  --topics-to-move-json-file topics.json --broker-list 1,2,3,4,5

# 3. Lưu phần "Proposed" vào plan.json rồi chạy, giới hạn 30 MB/s mỗi broker
kafka-reassign-partitions.sh --bootstrap-server $BS --execute \
  --reassignment-json-file plan.json --throttle 30000000

# 4. Lặp lại tới khi mọi partition hoàn tất. Lệnh này còn GỠ throttle
kafka-reassign-partitions.sh --bootstrap-server $BS --verify --reassignment-json-file plan.json
```

Ba điều dễ sai:
- **Quên `--throttle`**: sao chép chiếm hết mạng (sự cố trong Bối cảnh).
- **Throttle thấp hơn tốc độ ghi vào**: replica mới không bao giờ đuổi kịp, việc chuyển chạy mãi không xong.
- **Quên `--verify`**: throttle còn nguyên, lần sau broker restart sẽ đồng bộ rất chậm.

Tăng replication factor cũng dùng công cụ này: viết kế hoạch có thêm broker vào danh sách `replicas` của từng partition.

Cluster lớn nên dùng **Cruise Control** để tự tính kế hoạch cân bằng theo tải thật (Strimzi tích hợp sẵn qua `KafkaRebalance`). Công cụ có sẵn chỉ chia đều theo **số lượng** partition, không biết partition nào nặng.

**Gỡ một broker:** chuyển hết replica đi nơi khác, xác nhận nó không còn partition nào, tắt máy, rồi xóa đăng ký bằng `kafka-cluster.sh unregister --bootstrap-server $BS --id 4`.

> 💡 Tiered storage ([bài 4](04-storage-retention-compaction.md)) làm việc này nhẹ hẳn: chỉ phần dữ liệu cục bộ gần đây phải sao chép.

### 6. Rolling restart và nâng cấp

Với RF=3 và `min.insync.replicas=2`, cluster chỉ chịu được **một** broker vắng mặt. Quy trình cho từng broker:

```
kiểm tra under-replicated partition = 0
  → dừng broker bằng SIGTERM (controlled shutdown: chuyển leader đi trước khi tắt)
  → thay phiên bản / cấu hình → khởi động
  → CHỜ under-replicated partition về 0        ← bước script của bookstore đã bỏ qua
  → broker kế tiếp (controller đang là leader làm cuối cùng)
```

"Process đã chạy" không có nghĩa là "đã bắt kịp". Restart broker thứ hai khi broker đầu chưa quay lại ISR thì chỉ còn một replica trong ISR, và mọi producer `acks=all` nhận `NotEnoughReplicas`.

Nâng cấp phiên bản có **hai bước tách biệt**:

```bash
# Bước 1: rolling restart mọi node sang bản mới. Chạy vài ngày, theo dõi. Vẫn hạ cấp được
# Bước 2: chốt phiên bản metadata để bật tính năng mới. Sau bước này hạ cấp rất hạn chế
kafka-features.sh --bootstrap-server $BS describe
kafka-features.sh --bootstrap-server $BS upgrade --release-version 4.1
```

**Lưu ý khi lên Kafka 4.x:**
- Cluster còn dùng ZooKeeper phải chuyển sang KRaft trước, trên một bản 3.x (3.9 là bản cầu nối cuối cùng).
- Kafka 4.0 bỏ các phiên bản giao thức rất cũ, client trước 2.1 không kết nối được. Rà soát client cũ, kể cả các phiên bản librdkafka lâu đời.
- Broker cần Java 17; client Java cần Java 11 trở lên.

---

## 📚 Phần C: Tuning

### 7. Đo trước, chỉnh sau

Thông lượng và độ trễ thường kéo ngược nhau. Chọn mục tiêu trước:

| | Nhiều thông lượng | Độ trễ thấp |
|---|---|---|
| Ví dụ | `analytics.page-views`, nạp lại catalog | Sự kiện thanh toán |
| `linger.ms` | 20–100 | 0–5 |
| `batch.size` | 128 KB – 1 MB | Mặc định |
| `compression.type` | `zstd` / `lz4` | `lz4` hoặc `none` |
| `fetch.min.bytes` | 64 KB – 1 MB | 1 (mặc định) |
| `fetch.max.wait.ms` | 500 | Mặc định; chỉ có tác dụng khi chưa đủ `fetch.min.bytes` |
| `max.poll.records` | 1.000+ và ghi theo lô | Nhỏ |

**Không** hạ `acks` để có tốc độ cho dữ liệu nghiệp vụ. Batching và nén thường cho lợi ích lớn hơn mà không mất độ bền.

Độ trễ đầu-cuối là tổng của nhiều đoạn:

```
linger → gửi → leader ghi → follower sao chép (acks=all) → consumer fetch → chờ trong hàng đợi của consumer → xử lý
```

Trong đa số hệ thống, đoạn dài nhất nằm ở **consumer** (ghi DB, gọi API). Chỉnh broker trước khi đo consumer là chỉnh sai chỗ.

### 8. Tìm nút thắt

| Triệu chứng | Nghi ngờ | Kiểm tra / xử lý |
|---|---|---|
| Lag tăng ở mọi partition | Consumer chậm | Thời gian xử lý mỗi bản ghi; ghi theo lô; thêm instance tới số partition |
| Lag chỉ ở vài partition | Key lệch | [Bài 3](03-topics-partitions-replication.md), mục 5 |
| Độ trễ gửi cao ở **mọi** topic | Broker quá tải, hoặc một follower chậm | `RequestHandlerAvgIdlePercent`, `NetworkProcessorAvgIdlePercent`, độ trễ đĩa, ISR co giãn |
| Độ trễ gửi cao ở **một** client | Batch nhỏ, bộ đệm đầy, producer tạo lại liên tục | `batch-size-avg`, `buffer-available-bytes`, số kết nối |
| Đọc đĩa tăng vọt, các topic khác chậm theo | Consumer replay dữ liệu cũ, đẩy dữ liệu mới khỏi page cache | Đặt quota cho consumer replay |
| Một broker nóng hơn hẳn | Leader phân bố lệch | `kafka-leader-election.sh --election-type PREFERRED`; cân bằng lại |

### 9. Cấu hình broker và hệ điều hành

| Cấu hình | Mặc định | Khi nào chỉnh |
|---|---|---|
| `num.io.threads` | 8 | `RequestHandlerAvgIdlePercent` dưới ~30% mà CPU và đĩa còn dư |
| `num.network.threads` | 3 | `NetworkProcessorAvgIdlePercent` thấp; nhất là khi bật TLS |
| `num.replica.fetchers` | 1 | Follower không theo kịp dù mạng và đĩa còn dư |
| Heap JVM | 1 GB (script) | 4–6 GB; lớn hơn thường chỉ làm mất page cache |
| `ulimit -n` | tùy hệ điều hành | ≥ 100.000 |
| `vm.max_map_count` | tùy hệ điều hành | Tăng khi có nhiều segment (mỗi index là một vùng nhớ ánh xạ) |
| `vm.swappiness` | 60 | 1: tránh đẩy bộ nhớ của Kafka ra swap |

Đừng chỉnh `log.flush.*` để "an toàn hơn": độ bền đến từ replication, ép fsync liên tục chỉ làm chậm ([bài 4](04-storage-retention-compaction.md), mục 2).

**Quota** giữ cho một client không làm hại phần còn lại:

```bash
# Client "analytics-backfill": tối đa 20 MB/s đọc trên mỗi broker
kafka-configs.sh --bootstrap-server $BS --alter --entity-type clients --entity-name analytics-backfill \
  --add-config 'consumer_byte_rate=20000000'
```

---

## 📚 Phần D: Nhiều trung tâm dữ liệu

### 10. Các mô hình

| Mô hình | Mô tả | Mất dữ liệu khi mất một nơi | Hợp với |
|---|---|---|---|
| **Một cluster trải 3 zone** | Replica ở mỗi zone, đồng bộ | Không, với bản ghi đã được xác nhận | Mặc định trong một region |
| **Active–passive** | MirrorMaker 2 sao chép bất đồng bộ sang region dự phòng | Có: phần chưa kịp sao chép | Phòng thảm họa |
| **Active–active** | Mỗi region ghi cluster của mình, sao chép chéo | Có, và phải xử lý xung đột | Người dùng ở nhiều châu lục |

Không trải một cluster qua các region cách nhau hàng chục ms: mỗi lần ghi `acks=all` phải chờ đường truyền đó.

### 11. MirrorMaker 2

MM2 là bộ connector chạy trên nền Kafka Connect:

```properties
clusters = hcm, hn
hcm.bootstrap.servers = kafka-hcm:9092
hn.bootstrap.servers = kafka-hn:9092

hcm->hn.enabled = true
hcm->hn.topics = sales\..*, payment\..*, catalog\..*
hcm->hn.groups = .*
hcm->hn.sync.group.offsets.enabled = true     # dịch offset của group sang cluster đích

replication.factor = 3
```

- Mặc định topic ở đích có tiền tố tên cluster nguồn: `hcm.sales.order-events.v2`. Tiền tố này ngăn sao chép vòng tròn trong mô hình active–active. Muốn giữ nguyên tên thì dùng `IdentityReplicationPolicy`, và chỉ khi sao chép **một chiều**.
- **Offset ở hai cluster khác nhau**, nên MM2 phải dịch offset. Bản dịch này gần đúng và đi sau thực tế: sau khi chuyển vùng, consumer sẽ xử lý lại một đoạn. Lại cần idempotency ([bài 6](06-consumer-groups.md)).
- Schema Registry, ACL và Connect phải có kế hoạch khôi phục riêng.
- Kế hoạch chuyển vùng chưa từng diễn tập thì chưa phải là kế hoạch.

> ☕ **So với RabbitMQ:** tương ứng với Federation và Shovel ([RabbitMQ bài 15](../09-rabbitmq/15-cluster-ha.md)). RabbitMQ chuyển message; MM2 sao chép cả log và vị trí đọc của consumer.

---

## 💻 Code

### Hai hồ sơ cấu hình client

```csharp
public static class KafkaProfiles
{
    private static ProducerConfig Base(string bootstrap, string clientId) => new()
    {
        BootstrapServers = bootstrap,
        ClientId = clientId,
        Acks = Acks.All,                         // không đổi giữa hai hồ sơ
        EnableIdempotence = true,
        Partitioner = Partitioner.Murmur2Random,
    };

    public static ProducerConfig LowLatency(string bootstrap, string clientId)
    {
        var c = Base(bootstrap, clientId);
        c.LingerMs = 1;
        c.CompressionType = CompressionType.Lz4;
        return c;
    }

    public static ProducerConfig HighThroughput(string bootstrap, string clientId)
    {
        var c = Base(bootstrap, clientId);
        c.LingerMs = 50;
        c.BatchSize = 1_000_000;
        c.CompressionType = CompressionType.Zstd;
        return c;
    }

    // Consumer nạp lớn, đọc từ replica cùng zone
    public static ConsumerConfig BulkConsumer(string bootstrap, string group, string zone) => new()
    {
        BootstrapServers = bootstrap,
        GroupId = group,
        ClientRack = zone,
        FetchMinBytes = 512 * 1024,
        EnableAutoOffsetStore = false,
    };
}
```

```yaml
# Spring Boot: listener nạp lớn (batch listener, bài 10)
spring:
  kafka:
    consumer:
      fetch-min-size: 512KB
      fetch-max-wait: 500ms
      max-poll-records: 2000
      properties:
        client.rack: ${ZONE}
        max.partition.fetch.bytes: 4194304
    listener:
      type: batch
```

### Đo độ trễ đầu-cuối ở consumer

```csharp
private static readonly Meter Meter = new("Bookstore.Kafka");
private static readonly Histogram<double> EndToEnd = Meter.CreateHistogram<double>("kafka.e2e.latency", unit: "ms");
private static readonly Histogram<double> Handling = Meter.CreateHistogram<double>("kafka.handling.duration", unit: "ms");

// Trong vòng lặp consumer
var started = Stopwatch.GetTimestamp();
await handler.HandleAsync(message, context, ct);

var tag = new KeyValuePair<string, object?>("topic", r.Topic);
Handling.Record(Stopwatch.GetElapsedTime(started).TotalMilliseconds, tag);
EndToEnd.Record((DateTime.UtcNow - r.Message.Timestamp.UtcDateTime).TotalMilliseconds, tag);
```

So sánh hai histogram: `e2e` cao mà `handling` thấp thì bản ghi đang **chờ** (lag, hoặc phía producer và broker chậm). Cả hai cùng cao thì xử lý là nút thắt. Phép đo này phụ thuộc đồng hồ các máy, nên cần NTP.

### Kiểm tra an toàn trước khi restart broker

```bash
#!/usr/bin/env bash
# Trả về 0 khi an toàn để restart broker kế tiếp
set -euo pipefail
for _ in $(seq 1 120); do
  # Gán riêng: nếu lệnh lỗi, set -e dừng script thay vì hiểu nhầm "rỗng" là an toàn
  urp=$(kafka-topics.sh --bootstrap-server "$BS" --describe --under-replicated-partitions)
  if [ -z "$urp" ]; then echo "OK: mọi replica đã đồng bộ"; exit 0; fi
  echo "Đang chờ $(printf '%s\n' "$urp" | wc -l) partition"; sleep 5
done
echo "Quá 10 phút, dừng nâng cấp" >&2; exit 1
```

---

## 🛒 Áp dụng vào bookstore

**Cluster production sau khi thiết kế lại:**

| Hạng mục | Trước | Sau |
|---|---|---|
| Controller | Chung với 3 broker | 3 node riêng, 3 zone |
| Broker | 3, một zone | 6, mỗi zone 2 broker, `broker.rack` |
| Mạng | 1 Gbit/s | 10 Gbit/s |
| Đĩa mỗi broker | ~15,6 TB (90 ngày, [bài 4](04-storage-retention-compaction.md)) | ~0,6 TB cho topic đơn hàng (7 ngày cục bộ), phần còn lại ở object storage |
| Consumer | Đọc từ leader bất kỳ | Đọc cùng zone |

Phép tính đĩa: `2 MB/s × 604.800 s × 3 / 6 broker ≈ 0,6 TB`.

**Quy trình rút ra từ ba sự cố:**
1. **Mở rộng trước mùa cao điểm**, tối thiểu hai tuần. Trong đợt sale chỉ giảm tải: tạm dừng nhóm không quan trọng (`analytics`), đặt quota.
2. **Reassign luôn có `--throttle`**, chạy giờ thấp điểm, có file kế hoạch quay lui, và kết thúc bằng `--verify`.
3. **Rolling restart qua script kiểm tra** ở trên. Trên Kubernetes, Strimzi tự làm bước này ([bài 16](16-operations-security.md)).
4. **Load test hằng quý** với 2× lưu lượng đỉnh, trong lúc **tắt một broker**.

**Phòng thảm họa:** MM2 một chiều từ TP.HCM sang Hà Nội cho `sales`, `payment`, `catalog`. Mục tiêu: mất tối đa 1 phút dữ liệu, khôi phục trong 30 phút, diễn tập hai lần mỗi năm. Sự kiện chưa kịp sao chép được phát lại từ bảng outbox còn giữ 3 ngày ([bài 12](12-outbox-cdc-connect.md)), nếu DB nguồn còn.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Thêm broker rồi chờ tải tự giảm | Broker mới rỗng | Reassign partition |
| Reassign không throttle | Nghẽn mạng, độ trễ tăng vọt | `--throttle`, giờ thấp điểm |
| Quên `--verify` | Throttle còn lại, đồng bộ chậm về sau | Chạy tới khi hoàn tất |
| Restart broker kế tiếp khi replica chưa đồng bộ | `NotEnoughReplicas`, ngừng ghi | Chờ under-replicated = 0 |
| Tính kích thước cho lúc bình thường | Quá tải ngay khi mất một broker | Tính cho N−1 hoặc mất một zone |
| Heap 32 GB "cho chắc" | GC dài, mất page cache | 4–6 GB |
| Chốt phiên bản metadata ngay sau nâng cấp | Khó hạ cấp khi có lỗi | Chạy ổn định vài ngày rồi mới chốt |
| Chỉnh mười cấu hình một lúc | Không biết cái nào có tác dụng | Mỗi lần một thay đổi, có số đo trước và sau |
| Hạ `acks` để nhanh hơn | Mất dữ liệu | Batching, nén |
| Trải một cluster qua hai region | Độ trễ ghi cao | Hai cluster + MM2 |

---

## 💼 Câu hỏi phỏng vấn

**1. Thêm broker vào cluster thì chuyện gì xảy ra với dữ liệu hiện có?**
<details><summary>Đáp án</summary>

Không có gì tự động: broker mới chỉ nhận partition của topic tạo sau. Phải lập kế hoạch và chạy reassignment, có throttle để việc sao chép không chiếm hết băng thông, và verify để xác nhận hoàn tất và gỡ throttle. Cruise Control tự động hóa việc này theo tải thực tế.
</details>

**2. Bạn tính kích thước một cluster Kafka thế nào?**
<details><summary>Đáp án</summary>

Từ tốc độ ghi sau nén, retention, replication factor và số consumer group: đĩa = ghi × retention × RF; mạng vào = ghi × RF; mạng ra = ghi × (RF − 1 + số group), chia cho số broker. Tính theo lưu lượng đỉnh và trong tình huống mất một broker hoặc một zone, cộng dự phòng. RAM ưu tiên cho page cache, heap chỉ vài GB. Sau đó kiểm chứng bằng load test.
</details>

**3. Mô tả một lần rolling upgrade an toàn.**
<details><summary>Đáp án</summary>

Kiểm tra không có under-replicated partition; restart từng node bằng controlled shutdown; sau mỗi node chờ mọi replica quay lại ISR; controller đang giữ vai trò leader làm sau cùng. Khi mọi node chạy bản mới và ổn định vài ngày thì mới chốt phiên bản metadata bằng `kafka-features.sh`, vì sau đó việc hạ cấp rất hạn chế.
</details>

**4. Vì sao không nên đặt heap lớn cho broker?**
<details><summary>Đáp án</summary>

Kafka dựa vào page cache của hệ điều hành cho cả ghi và đọc; dữ liệu bản ghi hầu như không nằm trong heap. Heap lớn lấy mất bộ nhớ của page cache và có thể kéo dài thời gian GC, khiến broker bị coi là chậm và rời ISR.
</details>

**5. Mất controller quorum thì cluster còn hoạt động không?**
<details><summary>Đáp án</summary>

Broker vẫn phục vụ đọc, ghi theo metadata đã có, nhưng không thể bầu leader mới, cập nhật ISR, tạo hay sửa topic. Nếu thêm một broker chết trong lúc đó, các partition mà nó làm leader sẽ ngừng phục vụ. Vì vậy cần khôi phục quorum gấp và trải controller trên ba zone.
</details>

**6. MirrorMaker 2 có đảm bảo không mất và không trùng khi chuyển vùng không?**
<details><summary>Đáp án</summary>

Không. Sao chép là bất đồng bộ nên các bản ghi chưa kịp sao chép sẽ thiếu ở cluster dự phòng. Offset được dịch gần đúng và đồng bộ theo chu kỳ, nên consumer thường xử lý lại một đoạn. Cần consumer idempotent, giám sát độ trễ sao chép, và cách phát lại từ nguồn như bảng outbox.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Dùng công thức ở mục 3 tính đĩa và mạng cho: ghi trung bình 5 MB/s, đỉnh 40 MB/s, RF 3, 4 consumer group, retention 14 ngày, 4 broker. Tính cả khi mất một broker.
2. Trên cluster ba node, chạy `kafka-producer-perf-test` với hai hồ sơ cấu hình ở phần Code; ghi lại thông lượng, độ trễ trung bình và p99.

**Trung bình**
3. Thêm node thứ tư vào compose, reassign một topic 10 GB với throttle 10 MB/s; đo độ trễ của một producer khác trong lúc chạy; lặp lại không throttle.
4. Viết script rolling restart dùng bước kiểm tra ở trên; chạy producer liên tục và chứng minh không có lỗi gửi nào. Bỏ bước kiểm tra rồi so sánh.

**Nâng cao**
5. Dựng hai cluster và MM2; dừng cluster nguồn trong lúc ghi; chuyển consumer sang đích; đếm số bản ghi thiếu và số bản ghi xử lý lại.
6. Tạo cảnh replay: một group đọc lại toàn bộ topic trong khi group khác đọc dữ liệu mới. Đo ảnh hưởng tới độ trễ, sau đó đặt quota cho group replay và đo lại.

---

## 🔗 Tài liệu tham khảo

- [Kafka Documentation: Operations](https://kafka.apache.org/documentation/#operations) · [KRaft](https://kafka.apache.org/documentation/#kraft) · [Upgrading](https://kafka.apache.org/documentation/#upgrade) · [Geo-Replication](https://kafka.apache.org/documentation/#georeplication)
- [KIP-853: KRaft Controller Membership Changes](https://cwiki.apache.org/confluence/display/KAFKA/KIP-853%3A+KRaft+Controller+Membership+Changes) · [KIP-382: MirrorMaker 2.0](https://cwiki.apache.org/confluence/display/KAFKA/KIP-382%3A+MirrorMaker+2.0)
- [Cruise Control](https://github.com/linkedin/cruise-control)
- [Confluent: Optimizing for throughput, latency, durability, availability](https://docs.confluent.io/cloud/current/client-apps/optimizing/overview.html)
- *Kafka: The Definitive Guide*, 2nd ed., chương 2, 10 và 12
- Liên quan trong repo: [RabbitMQ bài 15: Cluster & HA](../09-rabbitmq/15-cluster-ha.md)
