# Bài 16: Vận hành, giám sát & bảo mật 🔴

> Chuyên đề: RabbitMQ · [← Bài trước](15-cluster-ha.md) · [Roadmap](ROADMAP.md) · [Bài sau →](17-case-study-bookstore.md)

> **Bối cảnh:** Cluster 3 node đã chạy ổn ([bài 15](15-cluster-ha.md)). Rồi một đêm, đội trực nhận cuộc gọi: "khách không đặt hàng được". Mất 40 phút mới tìm ra: một consumer analytics bị treo từ chiều, queue của nó dồn 8 GB, RabbitMQ chạm ngưỡng bộ nhớ và **chặn mọi publisher**. Không ai được báo trước vì không có cảnh báo nào về độ dài queue. Tuần sau, đợt kiểm tra bảo mật phát hiện Management UI mở ra Internet, tài khoản `admin` dùng chung cho 9 service, mọi kết nối AMQP đều không mã hóa. Bài này là sổ tay vận hành: tài nguyên và flow control, giám sát với Prometheus/Grafana, cảnh báo, runbook xử lý sự cố, và bảo mật.

## 🎯 Mục tiêu

- Hiểu **memory alarm, disk alarm, flow control**: vì sao broker chặn publisher và cách tránh.
- Thu thập metric bằng **Prometheus plugin**, dùng dashboard Grafana chính thức, viết **cảnh báo** có ý nghĩa.
- Có **runbook** cho các sự cố thường gặp: queue dồn, publisher bị chặn, consumer mất, DLQ tăng, connection churn, node chết.
- Bảo mật: user và quyền tối thiểu (kể cả topic permissions), giới hạn theo vhost/user, **TLS/mTLS**, OAuth 2.0, bảo vệ Management UI và cổng nội bộ.
- Nắm production checklist.

## 🧰 Chuẩn bị

- Môi trường ở [bài 2](02-setup-tools.md) (đã bật `rabbitmq_prometheus`, mở cổng 15692), cluster ở [bài 15](15-cluster-ha.md).
- Prometheus + Grafana: [Kubernetes bài 13: Observability](../04-kubernetes/13-observability.md), [ASP.NET Core bài 14](../08-aspnet-core/14-logging-observability.md).

---

## 📚 Phần A: Tài nguyên và cơ chế tự bảo vệ

### 1. Memory alarm, disk alarm

RabbitMQ tự bảo vệ bằng hai ngưỡng. Khi chạm ngưỡng trên **bất kỳ** node nào, broker **chặn mọi connection đang publish trên toàn cluster** (consumer vẫn chạy để xả queue):

| Ngưỡng | Cấu hình | Khi chạm |
|---|---|---|
| Bộ nhớ | `vm_memory_high_watermark.relative = 0.6` (tỉ lệ RAM/giới hạn container) hoặc `.absolute` | Memory alarm: chặn publish tới khi bộ nhớ giảm |
| Đĩa trống | `disk_free_limit.absolute = 4GB` (mặc định rất thấp, chỉ 50 MB) | Disk alarm: chặn publish tới khi đĩa trống trở lại |

```
publisher ──▶ [connection: blocked] ──╳   (lời gọi publish bị treo: bài 5, mục 6)
consumer  ◀── vẫn nhận, vẫn ack       ──▶ queue nhỏ dần → bộ nhớ giảm → hết alarm
```

Điều rút ra:
- Một queue vô chủ có thể làm **cả hệ thống ngừng ghi** (sự cố ở phần Bối cảnh). Phòng: giới hạn độ dài queue ([bài 4](04-queues.md)), cảnh báo sớm (mục 4).
- Đặt `disk_free_limit` **đủ lớn** (vài GB, theo kích thước dữ liệu); mặc định 50 MB là quá muộn để phản ứng.
- Trong container, RabbitMQ tính ngưỡng theo **giới hạn bộ nhớ của container** (cgroup); đặt memory request = limit trên Kubernetes ([bài 15](15-cluster-ha.md)).

### 2. Flow control theo connection

Trước khi tới mức alarm, RabbitMQ có cơ chế **credit flow**: nếu một publisher gửi nhanh hơn khả năng xử lý của queue, broker **làm chậm** chính connection đó. Trên Management UI, connection có trạng thái **`flow`** (khác với `blocked` của alarm).

| Trạng thái connection | Ý nghĩa | Hành động |
|---|---|---|
| `running` | Bình thường | |
| `flow` | Đang bị làm chậm vì gửi nhanh hơn queue xử lý (thỉnh thoảng thấy là bình thường) | Nếu kéo dài: queue/đĩa là nút cổ chai; chia nhiều queue, đĩa nhanh hơn, xem quorum queue có bị chậm do mạng giữa node |
| `blocked` / `blocking` | Bị chặn do memory/disk alarm | Xử lý alarm (runbook mục 5) |

### 3. Các giới hạn khác cần biết

| Tài nguyên | Ghi chú |
|---|---|
| File descriptor | Mỗi connection tốn một; giới hạn hệ điều hành thấp làm từ chối connection mới. Kiểm tra trong `rabbitmq-diagnostics status`, đặt `ulimit -n` cao (Operator/image đã đặt) |
| Số connection, channel | Mỗi cái tốn bộ nhớ; **connection/channel churn** (mở/đóng liên tục) tốn CPU nhiều hơn giữ sống lâu |
| Số queue | Hàng nghìn ổn; hàng chục nghìn queue làm khởi động lại, đồng bộ metadata và Management UI chậm |
| Kích thước message | Message lớn tốn RAM/đĩa/mạng, nhất là với quorum queue (nhân 3 lần); dùng claim check ([bài 8](08-messaging-patterns.md)) |
| Consumer timeout | Mặc định 30 phút ([bài 6](06-reliable-consuming.md)) |

---

## 📚 Phần B: Giám sát

### 4. Prometheus plugin

Plugin `rabbitmq_prometheus` xuất metric ở cổng **15692**:

| Endpoint | Nội dung | Ghi chú |
|---|---|---|
| `/metrics` | Metric **tổng hợp** của node (không theo từng queue) | Rẻ; dùng cho mọi cluster |
| `/metrics/per-object` | Metric theo **từng** queue/connection/channel | Đắt với cluster nhiều đối tượng; tránh scrape thường xuyên |
| `/metrics/detailed?vhost=...&family=...` | Chọn **họ metric** và vhost cần (ví dụ `family=queue_coarse_metrics` cho độ dài queue) | Cách khuyến nghị để có metric theo queue với chi phí kiểm soát được; tên metric có tiền tố `rabbitmq_detailed_` |

```yaml
# prometheus.yml
scrape_configs:
  - job_name: rabbitmq
    static_configs: [{ targets: ["rmq-0:15692", "rmq-1:15692", "rmq-2:15692"] }]
  - job_name: rabbitmq-queues
    metrics_path: /metrics/detailed
    params:
      vhost: [bookstore]
      family: [queue_coarse_metrics, queue_consumer_count]
    static_configs: [{ targets: ["rmq-0:15692", "rmq-1:15692", "rmq-2:15692"] }]
```

Trên Kubernetes với Cluster Operator: dùng `ServiceMonitor`/`PodMonitor` của Prometheus Operator thay cho `static_configs`.

**Dashboard Grafana chính thức** (do team RabbitMQ cung cấp, có trên grafana.com): *RabbitMQ-Overview* (message rate, queue, connection, alarm, theo node), *RabbitMQ-Quorum-Queues-Raft* (độ trễ ghi log Raft, leader election), *Erlang-Distribution* (lưu lượng giữa các node). Bắt đầu từ các dashboard này thay vì tự vẽ.

### 5. Metric nào cần cảnh báo?

**Phía broker:**

| Cảnh báo | Biểu thức PromQL (gợi ý) | Ý nghĩa |
|---|---|---|
| Memory/disk alarm | `max(rabbitmq_alarms_memory_used_watermark) > 0` hoặc `max(rabbitmq_alarms_free_disk_space_watermark) > 0` | Publisher đang bị chặn: **khẩn** |
| Sắp chạm ngưỡng bộ nhớ | `rabbitmq_process_resident_memory_bytes / rabbitmq_resident_memory_limit_bytes > 0.8` trong 10 phút | Cảnh báo sớm trước alarm |
| Đĩa sắp đầy | `rabbitmq_disk_space_available_bytes < 2 * <disk_free_limit>` | Cảnh báo sớm |
| Queue dồn | `rabbitmq_detailed_queue_messages_ready{queue!~".*\\.(dlq\|retry\\..*)"} > 10000` trong 10 phút | Consumer chậm/chết (ngưỡng **theo từng queue**, dựa trên mức bình thường của nó) |
| Không có consumer | `rabbitmq_detailed_queue_consumers{queue!~".*\\.(dlq\|retry\\..*)"} == 0` trong 5 phút | Service consumer chết/không kết nối |
| DLQ có message | `rabbitmq_detailed_queue_messages{queue=~".*\\.dlq"} > 0` | Có việc nghiệp vụ "chết": cần người xem ([bài 7](07-retry-dead-letter.md)) |
| Unacked kẹt | `messages_unacked` cao và **không đổi** trong khi `messages_ready` tăng | Consumer treo (giữ message không ack) |
| Connection churn | `rate(rabbitmq_connections_opened_total[5m]) > 5` | Ứng dụng mở connection cho mỗi message ([bài 1](01-broker-amqp-fundamentals.md)) |
| Channel churn | `rate(rabbitmq_channels_opened_total[5m]) > 50` | Mở channel cho mỗi thao tác |
| Thiếu node | `count(rabbitmq_identity_info) < 3` | Cluster mất node |
| Unroutable | Queue `bookstore.unrouted` > 0 ([bài 3](03-exchanges-routing.md)) | Routing key sai/thiếu binding |

> Tên metric chính xác có thể khác đôi chút giữa các phiên bản; kiểm tra bằng `curl rmq-0:15692/metrics` và `.../metrics/detailed?family=...` trước khi viết rule.

**Phía ứng dụng** (từ Micrometer/OpenTelemetry, [bài 10](10-spring-amqp.md), [bài 11](11-dotnet-client-masstransit.md)):
- Thời gian xử lý message (p95, p99), tỉ lệ lỗi theo loại lỗi.
- Số message chuyển sang retry/DLQ theo queue.
- **Tuổi dòng outbox chưa gửi lâu nhất** ([bài 12](12-outbox-inbox.md)).
- Độ trễ đầu-cuối: từ `timestamp` của message tới lúc xử lý xong (phát hiện tồn đọng dù queue không quá dài).

### 6. Log và health check

- Log dạng JSON để đưa vào hệ thống log tập trung: `log.console.formatter = json`. Theo dõi log về connection bị đóng bất thường, `PRECONDITION_FAILED`, consumer timeout, alarm.
- Xem nhanh: `rabbitmq-diagnostics log_tail -N 200`.
- Health check của node (dùng cho probe):

| Lệnh | Kiểm tra | Dùng cho |
|---|---|---|
| `rabbitmq-diagnostics -q ping` | Node phản hồi | Liveness |
| `rabbitmq-diagnostics -q check_running` | Ứng dụng RabbitMQ đang chạy | Readiness |
| `rabbitmq-diagnostics -q check_local_alarms` | Node không có alarm | Cảnh báo (không dùng làm liveness: alarm không phải lý do để restart) |
| `rabbitmq-diagnostics -q check_port_connectivity` | Các listener nhận kết nối | Readiness / load balancer |

---

## 📚 Phần C: Runbook xử lý sự cố

| Triệu chứng | Kiểm tra | Xử lý |
|---|---|---|
| **Publisher bị chặn / request đặt hàng treo** | `rabbitmq-diagnostics alarms`; tab Overview có alarm đỏ; connection `blocked` | Tìm queue lớn nhất (`list_queues name messages message_bytes --sort ...` hoặc dashboard). Khôi phục consumer của nó / tăng consumer. Nếu là dữ liệu không quan trọng: áp policy `max-length` hoặc purge có phê duyệt. Disk alarm: giải phóng đĩa, mở rộng volume. **Không** restart broker khi chưa hiểu nguyên nhân (mất thời gian, queue vẫn lớn) |
| **Queue dồn, có consumer** | `messages_unacked` ≈ prefetch × consumer? Thời gian xử lý tăng? Phụ thuộc (DB, API ngoài) chậm? | Scale consumer (nếu phụ thuộc chịu được), sửa nút cổ chai, tạm giảm tải đầu vào. Unacked kẹt và không đổi: consumer treo, lấy thread dump/restart consumer (message unacked quay lại queue) |
| **Queue dồn, consumer = 0** | Pod consumer có chạy? Log lỗi kết nối, `ACCESS_REFUSED`, `NOT_FOUND`? | Khôi phục service; kiểm tra quyền, tên queue, cấu hình sau deploy |
| **DLQ tăng** | Header `x-exception-*` của message trong DLQ | Theo loại lỗi: sửa dữ liệu/code, rồi replay ([bài 7](07-retry-dead-letter.md)); báo team sở hữu |
| **Connection churn cao** | `list_connections name` xem tên client nào mở/đóng liên tục | Sửa ứng dụng (connection sống lâu); tạm thời giới hạn bằng `set_user_limits ... max-connections` |
| **Node chết** | `cluster_status`, `rabbitmq-queues quorum_status` | Quorum queue tự bầu leader; khôi phục node; sau đó `rabbitmq-queues rebalance quorum`. Nếu mất đa số: ưu tiên khôi phục node, **không** xóa/tạo lại queue |
| **Message "biến mất"** | Queue `bookstore.unrouted` (AE)? Log return ở producer? TTL/max-length drop-head? Delivery-limit không có DLX? | Sửa binding/routing key; thêm DLX cho mọi queue nghiệp vụ |
| **Consumer liên tục bị đóng channel** | Log `PRECONDITION_FAILED` (`unknown delivery tag`, consumer timeout) | Ack sai channel/ack hai lần; job dài vượt consumer timeout ([bài 6](06-reliable-consuming.md)) |

---

## 📚 Phần D: Bảo mật

### 7. User, quyền, giới hạn

- **Mỗi service một user**, quyền tối thiểu theo vhost (configure/write/read, [bài 2](02-setup-tools.md)). Không dùng chung `admin`.
- **Xóa hoặc vô hiệu `guest`** trên mọi môi trường ngoài máy dev (mặc định `guest` chỉ đăng nhập từ localhost; đừng mở bằng `loopback_users.guest = false`).
- **Topic permissions**: giới hạn routing key mà một user được publish (hoặc consume) trên exchange topic. Ví dụ `order-service` chỉ được publish `order.*` vào `sales.events`, không giả mạo được `payment.succeeded`:

```bash
rabbitmqctl set_topic_permissions -p bookstore order-service sales.events "^order\..*" "^$"
#                                                              exchange     write          read
```

- **Giới hạn** để một service lỗi không làm ảnh hưởng toàn broker:

```bash
rabbitmqctl set_vhost_limits -p bookstore '{"max-connections": 2000, "max-queues": 1000}'
rabbitmqctl set_user_limits analytics-service '{"max-connections": 20, "max-channels": 200}'
```

- **User tag** cho người dùng Management UI: `monitoring` (chỉ xem), `management`, `policymaker`, `administrator`. Phần lớn kỹ sư chỉ cần `monitoring`.

### 8. TLS và mTLS

Mã hóa kết nối client ↔ broker (cổng 5671), và tắt cổng không mã hóa:

```ini
listeners.tcp = none                       # tắt 5672 không mã hóa
listeners.ssl.default = 5671
ssl_options.cacertfile = /etc/rabbitmq/tls/ca.crt
ssl_options.certfile   = /etc/rabbitmq/tls/tls.crt
ssl_options.keyfile    = /etc/rabbitmq/tls/tls.key
ssl_options.verify     = verify_peer
ssl_options.fail_if_no_peer_cert = true    # mTLS: client phải có chứng chỉ
ssl_options.versions.1 = tlsv1.3
ssl_options.versions.2 = tlsv1.2

management.ssl.port       = 15671          # Management UI/HTTP API qua HTTPS
management.ssl.cacertfile = /etc/rabbitmq/tls/ca.crt
management.ssl.certfile   = /etc/rabbitmq/tls/tls.crt
management.ssl.keyfile    = /etc/rabbitmq/tls/tls.key
```

**C#**

```csharp
var factory = new ConnectionFactory
{
    HostName = "rabbit.bookstore.internal",
    Port = 5671,
    Ssl = new SslOption
    {
        Enabled = true,
        ServerName = "rabbit.bookstore.internal",          // phải khớp CN/SAN của chứng chỉ server
        CertPath = "/var/run/secrets/rabbit/client.pfx",    // mTLS: chứng chỉ client
        CertPassphrase = Environment.GetEnvironmentVariable("RABBIT_CLIENT_CERT_PASS"),
    },
};
// hoặc Uri = new Uri("amqps://user:pass@rabbit.bookstore.internal:5671/bookstore") cho TLS một chiều
```

**Spring Boot** (SSL bundle):

```yaml
spring:
  ssl:
    bundle:
      pem:
        rabbit:
          keystore:   { certificate: "file:/tls/client.crt", private-key: "file:/tls/client.key" }
          truststore: { certificate: "file:/tls/ca.crt" }
  rabbitmq:
    host: rabbit.bookstore.internal
    port: 5671
    ssl:
      enabled: true
      bundle: rabbit
```

Với **x509 authentication** (plugin `rabbitmq_auth_mechanism_ssl`), user được xác định bằng chứng chỉ client thay cho mật khẩu.

Trên Kubernetes: Cluster Operator nhận TLS secret (`spec.tls.secretName`), thường do **cert-manager** cấp và tự gia hạn.

### 9. Xác thực tập trung: LDAP, OAuth 2.0

| Backend | Dùng khi |
|---|---|
| Internal (mặc định) | User/mật khẩu lưu trong RabbitMQ; đủ cho service account nếu quản lý tốt |
| LDAP (`rabbitmq_auth_backend_ldap`) | Người dùng nội bộ đăng nhập Management UI bằng tài khoản công ty |
| **OAuth 2.0** (`rabbitmq_auth_backend_oauth2`) | Token JWT từ identity provider (Keycloak, Entra ID...); quyền nằm trong **scope** (ví dụ `rabbitmq.read:bookstore/notification.*`); Management UI đăng nhập SSO |

Có thể kết hợp nhiều backend (ví dụ OAuth 2.0 cho người, internal cho service account).

### 10. Bảo vệ bề mặt mạng

| Cổng | Dùng cho | Ai được truy cập |
|---|---|---|
| 5671 (5672 nếu chưa tắt) | AMQP | Mạng của các service |
| 5551/5552 | Stream protocol | Service dùng stream |
| 15671/15672 | Management UI, HTTP API | **Chỉ** mạng quản trị/VPN/SSO; **không bao giờ** mở ra Internet |
| 15692 | Prometheus metrics | Prometheus |
| 4369 (epmd), 25672 (giữa các node), 35672-35682 (CLI) | Nội bộ cluster | **Chỉ** các node RabbitMQ (và máy chạy CLI quản trị) |

- **Erlang cookie** là bí mật cấp cao nhất: ai có cookie và vào được cổng 25672 là điều khiển được node. Lưu như secret, không đưa vào Git.
- Mật khẩu service lưu trong secret store (Vault, Kubernetes Secret, Key Vault...), xoay vòng định kỳ (`change_password` + cập nhật secret + rolling restart ứng dụng).
- Dữ liệu trên đĩa: mã hóa volume (ở tầng hạ tầng). Dữ liệu cá nhân trong message: tối thiểu hóa ([bài 9](09-message-design.md)).

### 11. Production checklist (tóm tắt)

| Nhóm | Mục |
|---|---|
| Hạ tầng | ≥ 3 node, anti-affinity theo zone, SSD, memory request = limit, file descriptor đủ |
| Cấu hình | `disk_free_limit` đủ lớn, `vm_memory_high_watermark` phù hợp, `default_queue_type = quorum`, `cluster_partition_handling = pause_minority` |
| Topology | Quorum queue có DLX + delivery-limit; AE cho exchange sự kiện; operator policy làm trần độ dài queue |
| Ứng dụng | Connection sống lâu và đặt tên; tách publisher/consumer; confirms + mandatory; ack thủ công; prefetch tường minh; idempotent; outbox |
| Giám sát | Prometheus + dashboard chính thức; cảnh báo alarm, queue dồn, consumer = 0, DLQ, churn, thiếu node, outbox lag |
| Bảo mật | Không `guest`; user riêng, quyền tối thiểu, topic permissions; TLS (mTLS nếu có thể); Management UI chỉ nội bộ; cookie và mật khẩu trong secret store |
| Vận hành | Runbook; diễn tập xóa pod/node; quy trình nâng cấp + feature flags; sao lưu definitions |

---

## 🛒 Áp dụng vào bookstore

**Dashboard "Messaging" của bookstore** (ngoài dashboard chính thức):

| Hàng | Biểu đồ |
|---|---|
| Sức khỏe broker | Alarm (đèn đỏ/xanh), bộ nhớ/giới hạn theo node, đĩa trống, số node |
| Queue nghiệp vụ | `messages_ready` và `consumers` của từng queue `notification.*`, `shipping.*`, `loyalty.*`; tốc độ publish/deliver/ack |
| Lỗi | Số message trong mọi `*.dlq`, `bookstore.unrouted`; tốc độ chuyển sang `retry.*` |
| Ứng dụng | p95 thời gian xử lý theo consumer; tuổi outbox chưa gửi; độ trễ đầu-cuối đặt hàng → email |

**Cảnh báo chia theo mức độ:**

| Mức | Cảnh báo | Gửi tới |
|---|---|---|
| P1 (gọi điện) | Memory/disk alarm; thiếu node quá 5 phút; `shipping.*`/`notification.*` không có consumer 5 phút; outbox lag > 5 phút | Đội trực |
| P2 (chat) | Queue dồn vượt ngưỡng 10 phút; DLQ > 0; unrouted > 0; churn cao | Team sở hữu queue |
| P3 (ticket) | Bộ nhớ > 80% kéo dài; đĩa < 2× ngưỡng | Team nền tảng |

**Khắc phục kết quả kiểm tra bảo mật:**
1. Đóng Management UI khỏi Internet; truy cập qua VPN + OAuth 2.0 (SSO công ty), kỹ sư mặc định tag `monitoring`.
2. Tạo user riêng cho 9 service, quyền tối thiểu + topic permissions; xóa `admin` dùng chung; mật khẩu trong Vault.
3. Bật TLS (cert-manager cấp chứng chỉ), tắt `listeners.tcp`; cập nhật client sang `amqps://`.
4. Đặt `set_vhost_limits` và `set_user_limits` cho các service không quan trọng.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Không cảnh báo độ dài queue/consumer = 0 | Phát hiện khi đã có alarm và publisher bị chặn | Cảnh báo theo từng queue (mục 5) |
| Để `disk_free_limit` mặc định 50 MB | Đĩa đầy trước khi kịp phản ứng | Vài GB, theo kích thước dữ liệu |
| Scrape `/metrics/per-object` thường xuyên trên cluster lớn | Tải nặng cho broker | `/metrics` + `/metrics/detailed` với family chọn lọc |
| Dùng `check_local_alarms` làm liveness probe | Kubernetes restart node đang bị alarm, mất thêm thời gian | Liveness = `ping`; alarm là cảnh báo |
| Restart broker khi publisher bị chặn | Không giải quyết nguyên nhân (queue vẫn lớn) | Xả queue/khôi phục consumer theo runbook |
| Management UI mở Internet, `guest`/`admin` dùng chung | Rủi ro bảo mật nghiêm trọng | Chỉ nội bộ + SSO, user riêng, quyền tối thiểu |
| AMQP không mã hóa | Lộ mật khẩu và dữ liệu trên mạng | TLS/mTLS, tắt cổng thường |
| Erlang cookie trong Git/biến môi trường công khai | Kẻ tấn công điều khiển được node | Secret store; chặn cổng 4369/25672 |
| Không giới hạn theo vhost/user | Một service lỗi mở hàng nghìn connection | `set_vhost_limits`, `set_user_limits` |

---

## 💼 Câu hỏi phỏng vấn

**1. Memory alarm là gì? Ảnh hưởng thế nào và xử lý ra sao?**
<details><summary>Đáp án</summary>

Khi bộ nhớ một node vượt `vm_memory_high_watermark`, RabbitMQ bật alarm và chặn mọi connection đang publish trên toàn cluster (consumer vẫn chạy). Xử lý: tìm queue chiếm bộ nhớ (thường là queue dồn do consumer chết/chậm), khôi phục hoặc tăng consumer, giới hạn hoặc purge dữ liệu không quan trọng có phê duyệt. Phòng ngừa: giới hạn độ dài queue, cảnh báo sớm, tách connection publisher/consumer.
</details>

**2. Flow control và blocked connection khác nhau thế nào?**
<details><summary>Đáp án</summary>

Flow control (trạng thái `flow`) là cơ chế credit làm chậm một connection publish nhanh hơn khả năng xử lý của queue; mang tính cục bộ và tạm thời. Blocked là khi có memory/disk alarm: mọi connection publish bị chặn hoàn toàn tới khi hết alarm.
</details>

**3. Những metric nào cần cảnh báo cho RabbitMQ?**
<details><summary>Đáp án</summary>

Memory/disk alarm và mức sử dụng gần ngưỡng; queue dồn (theo ngưỡng từng queue); queue không có consumer; DLQ và unrouted có message; unacked kẹt; connection/channel churn; số node trong cluster; phía ứng dụng: thời gian xử lý, tỉ lệ lỗi, tuổi outbox, độ trễ đầu-cuối.
</details>

**4. Bảo mật RabbitMQ trong production gồm những gì?**
<details><summary>Đáp án</summary>

Bỏ `guest`; mỗi service một user với quyền tối thiểu theo vhost và topic permissions; giới hạn vhost/user; TLS (mTLS hoặc x509 auth) và tắt cổng không mã hóa; Management UI chỉ nội bộ, SSO qua OAuth 2.0/LDAP, phân quyền bằng user tag; chặn cổng nội bộ cluster (4369, 25672) và bảo vệ Erlang cookie; mật khẩu trong secret store và xoay vòng; tối thiểu hóa dữ liệu nhạy cảm trong message.
</details>

**5. Topic permissions dùng để làm gì?**
<details><summary>Đáp án</summary>

Giới hạn routing key mà một user được publish (write) hoặc dùng khi bind/consume (read) trên exchange topic, theo regex. Ví dụ service đơn hàng chỉ được publish `order.*` vào exchange sự kiện bán hàng, không thể giả mạo sự kiện thanh toán.
</details>

**6. Khi publisher bị chặn lúc nửa đêm, bạn làm gì đầu tiên?**
<details><summary>Đáp án</summary>

Xác nhận alarm (`rabbitmq-diagnostics alarms`, dashboard), xác định loại (bộ nhớ hay đĩa) và node. Tìm queue lớn nhất và nguyên nhân (consumer chết/chậm). Khôi phục hoặc scale consumer; nếu dữ liệu không quan trọng, áp giới hạn/purge có phê duyệt; disk alarm thì giải phóng/mở rộng đĩa. Không restart broker khi chưa xử lý nguyên nhân. Sau sự cố: thêm cảnh báo và giới hạn để không lặp lại.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Bật Prometheus + Grafana (Docker Compose), scrape `/metrics` và `/metrics/detailed`, import dashboard *RabbitMQ-Overview*.
2. Tạo user `order-service` với topic permissions chỉ publish `order.*`; thử publish `payment.succeeded` và quan sát lỗi.

**Trung bình**
3. Viết rule Prometheus cho các cảnh báo P1/P2 ở mục "Áp dụng", kích hoạt từng cảnh báo bằng cách tái hiện tình huống (dừng consumer, nack vào DLQ, mở connection liên tục).
4. Bật TLS cho broker bằng chứng chỉ tự ký (hoặc cert-manager trên kind), tắt cổng 5672, kết nối từ client C# và Spring qua `amqps`.

**Nâng cao**
5. Tái hiện sự cố ở phần Bối cảnh (giảm ngưỡng bộ nhớ, queue không consumer); thực hiện runbook đầy đủ, ghi lại timeline và viết post-mortem ngắn kèm các hành động phòng ngừa.
6. Cấu hình OAuth 2.0 với Keycloak: Management UI đăng nhập SSO; một service dùng token client-credentials với scope giới hạn trong vhost `bookstore`.

---

## 🔗 Tài liệu tham khảo

- [RabbitMQ: Memory and Disk Alarms](https://www.rabbitmq.com/docs/alarms) · [Flow Control](https://www.rabbitmq.com/docs/flow-control) · [Reasoning About Memory Use](https://www.rabbitmq.com/docs/memory-use)
- [RabbitMQ: Monitoring with Prometheus and Grafana](https://www.rabbitmq.com/docs/prometheus) · [Monitoring](https://www.rabbitmq.com/docs/monitoring)
- [RabbitMQ: Production Deployment Checklist](https://www.rabbitmq.com/docs/production-checklist)
- [RabbitMQ: Access Control (topic permissions, user tags)](https://www.rabbitmq.com/docs/access-control) · [Limits](https://www.rabbitmq.com/docs/vhosts#limits)
- [RabbitMQ: TLS Support](https://www.rabbitmq.com/docs/ssl) · [OAuth 2.0 Auth Backend](https://www.rabbitmq.com/docs/oauth2) · [LDAP](https://www.rabbitmq.com/docs/ldap)
- [RabbitMQ: Networking (ports)](https://www.rabbitmq.com/docs/networking)
- [Spring Boot: SSL bundles](https://docs.spring.io/spring-boot/reference/features/ssl.html)
- Liên quan trong repo: [Kubernetes bài 13: Observability](../04-kubernetes/13-observability.md) · [Kubernetes bài 12: RBAC & Security](../04-kubernetes/12-rbac-security.md) · [ASP.NET Core bài 14](../08-aspnet-core/14-logging-observability.md) · [Bài 4](04-queues.md) · [Bài 7](07-retry-dead-letter.md) · [Bài 12](12-outbox-inbox.md)
