# Bài 15: Cluster & High Availability 🔴

> Chuyên đề: RabbitMQ · [← Bài trước](14-streams.md) · [Roadmap](ROADMAP.md) · [Bài sau →](16-operations-security.md)

> **Bối cảnh:** RabbitMQ của bookstore chạy **một node** trên một VM. Tháng trước VM bị host vật lý khởi động lại: 6 phút toàn bộ hệ thống không publish được, outbox dồn ([bài 12](12-outbox-inbox.md)) cứu được dữ liệu, nhưng email và giao hàng trễ, và đội vận hành phải thức dậy lúc 3 giờ sáng. Kế hoạch mới: chuyển sang **cluster 3 node** trên Kubernetes, quorum queue cho mọi dữ liệu nghiệp vụ, và có phương án cho trường hợp cả một vùng (region) gặp sự cố. Bài này giải thích cluster RabbitMQ hoạt động thế nào, quorum queue chịu lỗi ra sao, xử lý network partition, Federation/Shovel cho nhiều trung tâm dữ liệu, nâng cấp không downtime, và chạy trên Kubernetes bằng Operator.

## 🎯 Mục tiêu

- Hiểu cluster RabbitMQ chia sẻ gì và **không** chia sẻ gì giữa các node.
- Nắm cách quorum queue chịu lỗi: leader/follower, đa số, bầu leader, phân bố leader.
- Hiểu **network partition** và các chiến lược xử lý; vì sao không trải cluster qua WAN.
- Dùng **Federation** và **Shovel** cho nhiều vùng và cho việc di chuyển dữ liệu.
- Cấu hình client kết nối tới cluster; nâng cấp cuốn chiếu (rolling) và feature flags.
- Triển khai trên Kubernetes với **Cluster Operator** và **Messaging Topology Operator**.

## 🧰 Chuẩn bị

- Quorum queue ([bài 4](04-queues.md)), recovery phía client ([bài 5](05-reliable-publishing.md)).
- Kubernetes: [StatefulSet & storage](../04-kubernetes/07-storage-statefulset.md), [Operator](../04-kubernetes/16-cloud-operator-mesh.md).

---

## 📚 Lý thuyết

### 1. Cluster RabbitMQ chia sẻ gì?

```
                 ┌────────────────── Cluster "bookstore" ──────────────────┐
                 │  rabbit@rmq-0          rabbit@rmq-1          rabbit@rmq-2 │
Metadata         │  user, vhost, quyền, exchange, binding, policy, định     │  ← mọi node đều có
(nhân bản)       │  nghĩa queue                                             │
                 │                                                          │
Dữ liệu queue    │  quorum Q1: leader     quorum Q1: follower  Q1: follower │  ← quorum: nhân bản
                 │  classic Q2: ở đây     (không có)           (không có)   │  ← classic: một node
                 │  stream S1: leader     S1: replica          S1: replica  │
                 └──────────────────────────────────────────────────────────┘
Client kết nối node bất kỳ; thao tác trên queue được chuyển tới node đang giữ leader của queue.
```

| | Được nhân bản trên mọi node? |
|---|---|
| Metadata (user, vhost, exchange, binding, policy, định nghĩa queue) | Có |
| Message trong **quorum queue** / **stream** | Có, theo số bản sao cấu hình (thường 3) |
| Message trong **classic queue** | **Không**: chỉ trên node chứa queue. Node đó chết thì queue không dùng được |
| Connection, channel | Không: gắn với node client đang kết nối |

Những điều cơ bản:
- Các node phải có cùng **Erlang cookie** (một chuỗi bí mật dùng để xác thực giữa các node và với CLI).
- Số node **lẻ**: 3 (chịu được mất 1) hoặc 5 (chịu được mất 2). Cluster 2 node **không** chịu lỗi tốt hơn 1 node với quorum queue (mất 1 trong 2 là mất đa số).
- Các node nên nằm trong **cùng một vùng, mạng độ trễ thấp** (cùng region, có thể khác availability zone). Không trải một cluster qua WAN.
- Metadata store: RabbitMQ đang chuyển từ Mnesia sang **Khepri** (dựa trên Raft) trong dòng 4.x; kiểm tra tài liệu phiên bản bạn chạy vì nó ảnh hưởng tới cách xử lý partition và nâng cấp.

### 2. Quorum queue chịu lỗi thế nào?

```
3 bản sao: leader (rmq-0), follower (rmq-1), follower (rmq-2)

Bình thường      publish → leader ghi + gửi follower → đa số (2/3) ghi xong → confirm cho publisher
rmq-0 chết       rmq-1 và rmq-2 vẫn là đa số → bầu leader mới (vài giây) → tiếp tục phục vụ
rmq-0 sống lại   bắt kịp dữ liệu từ leader mới, trở thành follower
rmq-0 + rmq-1 chết  chỉ còn 1/3, KHÔNG có đa số → queue ngừng nhận và giao message (ưu tiên nhất quán)
```

| Số bản sao | Chịu được mất | Ghi chú |
|---|---|---|
| 1 | 0 | Dùng cho dev (một node) |
| 3 | 1 | Phổ biến nhất |
| 5 | 2 | Dữ liệu cực kỳ quan trọng; ghi chậm hơn (phải chờ 3/5) |

Vận hành quorum queue trong cluster:

| Việc | Lệnh / cấu hình |
|---|---|
| Số bản sao khi tạo queue | Argument `x-quorum-initial-group-size` (mặc định theo cấu hình của broker; kiểm tra phiên bản) |
| Phân bố leader đều giữa các node khi tạo | `queue_leader_locator = balanced` (cấu hình node) hoặc argument/policy `x-queue-leader-locator` |
| Xem trạng thái | `rabbitmq-queues quorum_status -p bookstore <queue>` |
| Cân bằng lại leader (sau khi một node khởi động lại, leader dồn về các node còn lại) | `rabbitmq-queues rebalance quorum` |
| Thêm bản sao lên node mới | `rabbitmq-queues grow rabbit@rmq-3 all` |
| Gỡ bản sao khỏi node sắp bỏ | `rabbitmq-queues shrink rabbit@rmq-2` |
| Kiểm tra trước khi tắt một node: tắt có làm queue nào mất đa số không | `rabbitmq-queues check_if_node_is_quorum_critical` |

> 💡 Classic queue trên cluster là **điểm yếu**: node chứa nó chết thì queue biến mất khỏi tầm với (và message có thể mất nếu đĩa hỏng). Trên cluster, dùng quorum queue cho dữ liệu nghiệp vụ; classic chỉ cho queue tạm/exclusive.

### 3. Network partition

Khi mạng giữa các node bị đứt (nhưng node vẫn sống), cluster bị chia làm hai phần, mỗi phần nghĩ phần kia đã chết.

```
   [rmq-0]  ╳╳╳╳╳  [rmq-1  rmq-2]
   thiểu số          đa số
```

- **Quorum queue và stream** dùng Raft: chỉ phía **đa số** tiếp tục phục vụ queue; phía thiểu số không nhận/giao message của queue đó. Không có hai leader cùng lúc, không có hai phiên bản dữ liệu.
- **Metadata và classic queue** phụ thuộc chiến lược `cluster_partition_handling` (đặc biệt với Mnesia):

| Chiến lược | Hành vi | Đánh giá |
|---|---|---|
| `ignore` | Không làm gì; hai phía chạy độc lập, có thể lệch dữ liệu | Chỉ khi mạng cực kỳ tin cậy |
| `pause_minority` | Node ở phía **thiểu số** tự tạm dừng tới khi mạng hồi phục | **Khuyến nghị** cho cluster 3/5 node trong một vùng |
| `autoheal` | Khi mạng hồi phục, chọn phía "thắng", khởi động lại phía còn lại | Ưu tiên sẵn sàng, có thể mất dữ liệu của phía thua |

Thực tế cần nhớ: client kết nối vào node bị tạm dừng sẽ mất kết nối và (nhờ recovery) chuyển sang node khác; vì vậy client phải biết **nhiều địa chỉ** hoặc đi qua load balancer (mục 5).

### 4. Nhiều vùng: Federation và Shovel

Một cluster **không** trải qua WAN. Để có dữ liệu ở nhiều vùng/trung tâm dữ liệu, dùng hai plugin "nối" các broker/cluster độc lập:

| | **Federation** | **Shovel** |
|---|---|---|
| Ý tưởng | Exchange/queue ở broker "downstream" **kéo** message từ broker "upstream" | Một "xẻng" liên tục **lấy** message từ nguồn và **đẩy** sang đích |
| Đơn vị | Federated exchange (nhận bản sao message publish ở upstream), federated queue (lấy message khi consumer downstream cần) | Queue/exchange nguồn → queue/exchange đích, có thể khác broker, khác giao thức (AMQP 0-9-1 / 1.0) |
| Cấu hình | Upstream + policy áp cho exchange/queue | Static (trong file cấu hình) hoặc dynamic (parameter, tạo/xóa lúc chạy) |
| Dùng cho | Phân phối sự kiện giữa các vùng (vùng HN và HCM cùng nhận `catalog.events`) | **Di chuyển** dữ liệu: chuyển message sang queue mới (classic → quorum), sang cluster mới khi nâng cấp blue-green, xả DLQ về queue chính ([bài 7](07-retry-dead-letter.md)) |

```
Region HN                                   Region HCM
catalog.events (upstream) ◀── federation ── catalog.events (federated exchange)
                                              └──▶ search.catalog-book-changes (HCM)
```

Federation/Shovel là bất đồng bộ: vùng đích có thể **chậm** hoặc **thiếu** một ít message khi một vùng sập đột ngột. Thiết kế ứng dụng chịu được điều này (idempotent, có thể đồng bộ lại).

Ví dụ dynamic shovel chuyển message từ queue classic cũ sang quorum queue mới:

```bash
rabbitmqctl set_parameter -p bookstore shovel move-notification '{
  "src-protocol": "amqp091", "src-uri": "amqp://", "src-queue": "notification.order-placed.classic",
  "dest-protocol": "amqp091", "dest-uri": "amqp://", "dest-queue": "notification.sales-order-placed",
  "src-delete-after": "queue-length"
}'
# "queue-length": chuyển đúng số message đang có lúc bắt đầu rồi tự xóa shovel
```

### 5. Client kết nối tới cluster

Hai cách:

| | Danh sách địa chỉ trong client | Load balancer / Kubernetes Service |
|---|---|---|
| Cách làm | Client biết `rmq-0`, `rmq-1`, `rmq-2`, thử lần lượt/ngẫu nhiên | Một địa chỉ duy nhất trỏ tới các node khỏe |
| Ưu | Không thêm thành phần | Đổi node không phải đổi cấu hình client |
| Lưu ý | Xáo trộn thứ tự để connection phân bố đều | LB phải dùng health check đúng (cổng AMQP sống chưa đủ, nên dùng `rabbitmq-diagnostics check_port_connectivity` hoặc readiness của Operator) |

**C#**

```csharp
var endpoints = new List<AmqpTcpEndpoint>
{
    new("rmq-0.rabbit.internal", 5672), new("rmq-1.rabbit.internal", 5672), new("rmq-2.rabbit.internal", 5672),
};
Random.Shared.Shuffle(CollectionsMarshal.AsSpan(endpoints));           // phân bố connection
var connection = await factory.CreateConnectionAsync(endpoints, "loyalty-service-consumer");
```

**Spring Boot**

```yaml
spring:
  rabbitmq:
    addresses: rmq-0.rabbit.internal:5672,rmq-1.rabbit.internal:5672,rmq-2.rabbit.internal:5672
    address-shuffle-mode: random
```

Khi một node chết: connection tới node đó đứt, client recovery kết nối sang node khác, khai báo lại topology và consumer ([bài 5](05-reliable-publishing.md)). Publish đang chờ confirm ở trạng thái không rõ → gửi lại (idempotent). Consumer của quorum queue tiếp tục sau khi queue bầu leader mới.

> 💡 Một số thư viện (Spring AMQP, và các client mới) hỗ trợ ưu tiên kết nối consumer tới **node đang giữ leader** của queue để giảm lưu lượng giữa các node. Đây là tối ưu, không bắt buộc.

### 6. Nâng cấp và feature flags

- **Rolling upgrade**: nâng từng node một trong khi cluster vẫn phục vụ, chỉ áp dụng giữa các phiên bản **tương thích** (theo bảng nâng cấp chính thức). Trước khi tắt node: `check_if_node_is_quorum_critical`, và nên `rabbitmq-upgrade drain` (chuyển leader và connection ra khỏi node).
- **Feature flags**: tính năng mới cần mọi node hỗ trợ được bật qua feature flag. Sau khi nâng xong **mọi** node: `rabbitmqctl enable_feature_flag all`. Nhiều phiên bản mới **yêu cầu** mọi feature flag của phiên bản cũ đã bật trước khi nâng.
- **Nâng cấp lớn** (ví dụ 3.13 → 4.x): đọc kỹ ghi chú phát hành. Riêng 4.0 đã bỏ classic mirrored queue, nên phải chuyển sang quorum queue **trước** khi nâng.
- **Blue-green**: dựng cluster mới, dùng Shovel/Federation chuyển message, chuyển dần producer/consumer sang cluster mới. An toàn nhất cho nâng cấp lớn, tốn tài nguyên hơn.

### 7. Trên Kubernetes: Operator

RabbitMQ có hai Operator chính thức:

| Operator | Quản lý |
|---|---|
| **Cluster Operator** | CRD `RabbitmqCluster`: StatefulSet, Service, cấu hình, Erlang cookie, TLS, plugin, rolling update an toàn (đợi quorum ổn định trước khi khởi động lại pod kế tiếp) |
| **Messaging Topology Operator** | CRD `Queue`, `Exchange`, `Binding`, `Policy`, `User`, `Permission`, `Vhost`, `Shovel`, `Federation`... Topology quản lý bằng GitOps |

```yaml
apiVersion: rabbitmq.com/v1beta1
kind: RabbitmqCluster
metadata:
  name: bookstore-rabbit
  namespace: messaging
spec:
  replicas: 3
  image: rabbitmq:4.1-management
  resources:
    requests: { cpu: "1", memory: 4Gi }
    limits:   { cpu: "2", memory: 4Gi }       # request = limit cho memory: broker tính ngưỡng theo giới hạn
  persistence:
    storageClassName: fast-ssd
    storage: 100Gi
  rabbitmq:
    additionalPlugins: [rabbitmq_prometheus, rabbitmq_shovel, rabbitmq_shovel_management]
    additionalConfig: |
      default_queue_type = quorum
      queue_leader_locator = balanced
      cluster_partition_handling = pause_minority
      vm_memory_high_watermark.relative = 0.6
      disk_free_limit.absolute = 4GB
  affinity:
    podAntiAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        - labelSelector: { matchLabels: { app.kubernetes.io/name: bookstore-rabbit } }
          topologyKey: kubernetes.io/hostname    # mỗi pod một node Kubernetes
---
apiVersion: rabbitmq.com/v1beta1
kind: Queue
metadata:
  name: notification-sales-order-placed
  namespace: messaging
spec:
  name: notification.sales-order-placed
  vhost: bookstore
  type: quorum
  durable: true
  arguments:
    x-delivery-limit: 10
  rabbitmqClusterReference:
    name: bookstore-rabbit
```

Những điểm cần lưu ý:
- **Anti-affinity** (và tốt hơn: trải qua các availability zone) để một node Kubernetes/zone chết không mang theo hai pod RabbitMQ.
- **PodDisruptionBudget** (Operator tạo sẵn) để việc bảo trì cluster Kubernetes không tắt quá một pod một lúc.
- **Ổ đĩa nhanh và đủ dung lượng**: quorum queue ghi mọi thứ xuống đĩa; đĩa chậm = publish chậm.
- Memory request = limit để ngưỡng bộ nhớ của RabbitMQ tính đúng.

### 8. Thực hành: cluster 3 node bằng Docker Compose

```yaml
x-rabbit: &rabbit
  image: rabbitmq:4-management
  environment:
    RABBITMQ_ERLANG_COOKIE: "bookstore-dev-cookie"     # cách nhanh cho dev; production: file cookie / Operator
  volumes:
    - ./cluster.conf:/etc/rabbitmq/conf.d/10-cluster.conf:ro

services:
  rmq-0: { <<: *rabbit, hostname: rmq-0, ports: ["5672:5672", "15672:15672"] }
  rmq-1: { <<: *rabbit, hostname: rmq-1, ports: ["5673:5672"] }
  rmq-2: { <<: *rabbit, hostname: rmq-2, ports: ["5674:5672"] }
```

```ini
# cluster.conf
cluster_formation.peer_discovery_backend = classic_config
cluster_formation.classic_config.nodes.1 = rabbit@rmq-0
cluster_formation.classic_config.nodes.2 = rabbit@rmq-1
cluster_formation.classic_config.nodes.3 = rabbit@rmq-2
cluster_partition_handling = pause_minority
default_queue_type = quorum
queue_leader_locator = balanced
```

> ⚠️ Biến `RABBITMQ_ERLANG_COOKIE` là cách cũ và đã bị đánh dấu deprecated trong image chính thức; nếu phiên bản bạn dùng không còn hỗ trợ, ghi cookie vào file `/var/lib/rabbitmq/.erlang.cookie` (quyền 400) qua volume. Trên Kubernetes, Operator lo việc này.

Kiểm tra: `docker exec rmq-0 rabbitmq-diagnostics cluster_status` thấy 3 node đang chạy.

---

## 🛒 Áp dụng vào bookstore: kế hoạch chuyển sang cluster

| Bước | Việc | Ghi chú |
|---|---|---|
| 1 | Dựng `RabbitmqCluster` 3 replica trên Kubernetes, anti-affinity theo zone, PDB | Cluster mới, chưa có traffic |
| 2 | Quản lý topology bằng Messaging Topology Operator (Queue, Exchange, Binding, Policy, User, Permission) trong Git | Thay cho `definitions.json` ([bài 2](02-setup-tools.md)) |
| 3 | Mọi queue nghiệp vụ là quorum, `x-delivery-limit` + DLX; leader locator `balanced` | Classic chỉ cho queue exclusive |
| 4 | Chuyển consumer sang cluster mới trước, rồi producer; dùng Shovel kéo message còn lại từ broker cũ | Blue-green; outbox ([bài 12](12-outbox-inbox.md)) đảm bảo producer không mất sự kiện khi chuyển |
| 5 | Client cấu hình địa chỉ qua Service của Operator; kiểm tra recovery bằng cách xóa một pod | Kịch bản chaos định kỳ |
| 6 | Cảnh báo: queue không có leader, số node < 3, `check_if_node_is_quorum_critical` trước bảo trì | [Bài 16](16-operations-security.md) |
| 7 | Vùng dự phòng HCM: Federation cho `catalog.events` (dữ liệu đọc nhiều), không federation dữ liệu đơn hàng (xử lý tại vùng chính) | Thiết kế theo nhu cầu nghiệp vụ, không nhân bản mọi thứ |

Kiểm tra sau khi chuyển: xóa một pod RabbitMQ trong giờ cao điểm giả lập. Kỳ vọng: publish chậm lại vài giây (bầu leader, client kết nối lại), không mất đơn, không có alert DLQ, outbox không dồn quá 1 phút.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Cluster 2 node "cho HA" | Mất 1 node là quorum queue mất đa số | 3 hoặc 5 node |
| Classic queue cho dữ liệu nghiệp vụ trên cluster | Node chứa queue chết là mất queue | Quorum queue |
| Trải một cluster qua nhiều region | Partition thường xuyên, độ trễ cao | Cluster trong một region; Federation/Shovel giữa các region |
| `cluster_partition_handling = ignore` mặc định trên mạng không hoàn hảo | Dữ liệu lệch giữa hai phía | `pause_minority` |
| Client chỉ biết địa chỉ một node | Node đó chết là ứng dụng mất kết nối | Danh sách địa chỉ (xáo trộn) hoặc LB/Service |
| Tắt node để bảo trì mà không kiểm tra | Queue mất đa số | `check_if_node_is_quorum_critical`, `rabbitmq-upgrade drain` |
| Không bật feature flags sau khi nâng cấp | Không nâng được lên phiên bản kế tiếp | `enable_feature_flag all` sau khi mọi node đã nâng |
| Leader dồn về vài node sau khi khởi động lại | Node quá tải, node khác rảnh | `queue_leader_locator = balanced`, `rabbitmq-queues rebalance quorum` |
| Pod RabbitMQ không anti-affinity | Một node Kubernetes chết mang theo nhiều pod | Anti-affinity theo host/zone, PDB |
| Đĩa chậm/mạng chậm cho quorum queue | Publish confirm chậm | SSD, mạng độ trễ thấp giữa các node |

---

## 💼 Câu hỏi phỏng vấn

**1. Trong cluster RabbitMQ, cái gì được nhân bản giữa các node?**
<details><summary>Đáp án</summary>

Metadata (user, vhost, quyền, exchange, binding, policy, định nghĩa queue) có trên mọi node. Message của quorum queue và stream được nhân bản theo số bản sao. Message của classic queue chỉ nằm trên node chứa queue. Connection/channel gắn với node client kết nối.
</details>

**2. Quorum queue 3 bản sao chịu được bao nhiêu node chết? Mất đa số thì sao?**
<details><summary>Đáp án</summary>

Chịu được mất 1 (còn 2/3 là đa số, bầu leader mới nếu cần). Mất 2 thì không còn đa số: queue ngừng nhận và giao message để đảm bảo nhất quán, tới khi đủ đa số trở lại. 5 bản sao chịu được mất 2.
</details>

**3. Network partition là gì? RabbitMQ xử lý thế nào?**
<details><summary>Đáp án</summary>

Mạng giữa các node đứt trong khi node vẫn sống, cluster chia làm hai phía. Quorum queue/stream dùng Raft: chỉ phía đa số phục vụ. Với metadata/classic queue, chiến lược `cluster_partition_handling`: `ignore` (chạy độc lập, có thể lệch), `pause_minority` (phía thiểu số tạm dừng, khuyến nghị), `autoheal` (chọn phía thắng, khởi động lại phía thua).
</details>

**4. Federation và Shovel khác nhau thế nào? Dùng khi nào?**
<details><summary>Đáp án</summary>

Federation: exchange/queue downstream kéo message từ upstream, dùng để phân phối message giữa các broker/vùng độc lập. Shovel: liên tục lấy message từ nguồn và đẩy sang đích (có thể khác broker, khác giao thức), dùng để di chuyển dữ liệu: chuyển queue, nâng cấp blue-green, xả DLQ. Cả hai đều bất đồng bộ; không thay thế cluster trong một vùng.
</details>

**5. Nâng cấp cluster RabbitMQ không downtime thế nào?**
<details><summary>Đáp án</summary>

Rolling upgrade giữa các phiên bản tương thích: với từng node, kiểm tra `check_if_node_is_quorum_critical`, drain node, nâng, chờ quorum ổn định, sang node kế tiếp; xong thì bật mọi feature flag. Nâng cấp lớn (có thay đổi phá vỡ) dùng blue-green: dựng cluster mới, chuyển message bằng Shovel/Federation, chuyển dần client.
</details>

**6. Chạy RabbitMQ trên Kubernetes cần lưu ý gì?**
<details><summary>Đáp án</summary>

Dùng Cluster Operator (StatefulSet, rolling update an toàn, cookie, TLS) và Messaging Topology Operator (topology bằng CRD/GitOps). Anti-affinity theo host/zone, PodDisruptionBudget, ổ đĩa nhanh đủ dung lượng, memory request = limit, số replica lẻ, client kết nối qua Service và có recovery.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Dựng cluster 3 node bằng Docker Compose như mục 8, kiểm tra `cluster_status`, tạo một quorum queue và xem `quorum_status`.
2. Publish liên tục vào quorum queue, `docker stop` node đang giữ leader; đo thời gian gián đoạn và xác nhận không mất message (đếm ở consumer).

**Trung bình**
3. Dừng 2 trong 3 node, quan sát queue ngừng phục vụ; bật lại một node và xem queue hoạt động trở lại.
4. Cấu hình client C# và Spring với danh sách 3 địa chỉ; kill lần lượt từng node và xác nhận client tự chuyển sang node khác.

**Nâng cao**
5. Trên minikube/kind: cài Cluster Operator + Messaging Topology Operator, tạo `RabbitmqCluster` 3 replica và các CRD `Queue`/`Exchange`/`Binding` của bookstore; xóa một pod trong khi đang có tải.
6. Mô phỏng nâng cấp blue-green: cluster A (đang chạy) và cluster B (mới); dùng Shovel chuyển message của `notification.sales-order-placed` từ A sang B, chuyển consumer rồi producer sang B, xác nhận không mất và không trùng (nhờ idempotent).

---

## 🔗 Tài liệu tham khảo

- [RabbitMQ: Clustering Guide](https://www.rabbitmq.com/docs/clustering) · [Cluster Formation and Peer Discovery](https://www.rabbitmq.com/docs/cluster-formation)
- [RabbitMQ: Quorum Queues (replication, leader placement, membership)](https://www.rabbitmq.com/docs/quorum-queues)
- [RabbitMQ: Clustering and Network Partitions](https://www.rabbitmq.com/docs/partitions)
- [RabbitMQ: Federation](https://www.rabbitmq.com/docs/federation) · [Shovel](https://www.rabbitmq.com/docs/shovel) · [Distributed RabbitMQ overview](https://www.rabbitmq.com/docs/distributed)
- [RabbitMQ: Upgrading](https://www.rabbitmq.com/docs/upgrade) · [Feature Flags](https://www.rabbitmq.com/docs/feature-flags)
- [RabbitMQ Cluster Kubernetes Operator](https://www.rabbitmq.com/kubernetes/operator/operator-overview) · [Messaging Topology Operator](https://www.rabbitmq.com/kubernetes/operator/using-topology-operator)
- Liên quan trong repo: [Kubernetes bài 7: StatefulSet](../04-kubernetes/07-storage-statefulset.md) · [Kubernetes bài 16: Operator](../04-kubernetes/16-cloud-operator-mesh.md) · [Bài 4: Queue](04-queues.md) · [Bài 12: Outbox](12-outbox-inbox.md)
