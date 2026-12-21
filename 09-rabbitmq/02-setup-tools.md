# Bài 2: Cài đặt & công cụ

> Chuyên đề: RabbitMQ · [← Bài trước](01-broker-amqp-fundamentals.md) · [Roadmap](ROADMAP.md) · [Bài sau →](03-exchanges-routing.md)

> **Bối cảnh:** Ở bài 1, cả team chạy `docker run rabbitmq:4-management` và đăng nhập bằng `guest/guest`. Một tuần sau: máy anh A có queue `notification.order-placed` loại classic, máy chị B loại quorum; ai đó xóa container và "mất hết" queue; môi trường staging thì không ai nhớ đã tạo user nào với quyền gì. Bài này dựng một môi trường RabbitMQ **có thể tái tạo** bằng Docker Compose + file cấu hình + file definitions, và giới thiệu các công cụ để nhìn vào bên trong broker: Management UI, `rabbitmqctl`, `rabbitmq-diagnostics`, HTTP API, PerfTest.

## 🎯 Mục tiêu

- Dựng RabbitMQ bằng Docker Compose có **dữ liệu bền**, healthcheck, user/vhost riêng.
- Hiểu `rabbitmq.conf`, `enabled_plugins`, và **definitions** (topology dạng file).
- Dùng thạo Management UI để quan sát exchange, queue, connection, và gửi/nhận message thử.
- Dùng `rabbitmqctl`, `rabbitmq-diagnostics`, HTTP API để kiểm tra và tự động hóa.
- Đo hiệu năng cơ bản bằng PerfTest.
- Kết nối từ ứng dụng C# và Java bằng cấu hình (URI, appsettings, application.yml), kể cả .NET Aspire và Spring Boot Docker Compose.

## 🧰 Chuẩn bị

- Docker và Docker Compose: [Docker bài 7](../03-docker/07-docker-compose.md).
- Đã chạy được Hello producer/consumer ở [bài 1](01-broker-amqp-fundamentals.md).

---

## 📚 Lý thuyết & thực hành

### 1. Docker Compose cho môi trường dev

```
rabbitmq-dev/
├── compose.yaml
└── rabbitmq/
    ├── rabbitmq.conf
    ├── enabled_plugins
    └── definitions.json
```

```yaml
# compose.yaml
services:
  rabbitmq:
    image: rabbitmq:4-management          # có sẵn plugin management (UI + HTTP API)
    container_name: bookstore-rabbitmq
    hostname: rabbitmq                     # ⚠️ quan trọng, xem giải thích bên dưới
    ports:
      - "5672:5672"                        # AMQP 0-9-1 / AMQP 1.0
      - "15672:15672"                      # Management UI + HTTP API
      - "15692:15692"                      # Prometheus metrics (bài 16)
    volumes:
      - rabbitmq-data:/var/lib/rabbitmq
      - ./rabbitmq/rabbitmq.conf:/etc/rabbitmq/conf.d/20-bookstore.conf:ro
      - ./rabbitmq/enabled_plugins:/etc/rabbitmq/enabled_plugins:ro
      - ./rabbitmq/definitions.json:/etc/rabbitmq/definitions.json:ro
    healthcheck:
      test: ["CMD", "rabbitmq-diagnostics", "-q", "ping"]
      interval: 10s
      timeout: 5s
      retries: 6
      start_period: 20s

volumes:
  rabbitmq-data:
```

> ⚠️ **Phải cố định `hostname`.** RabbitMQ lưu dữ liệu theo **tên node** (`rabbit@<hostname>`), trong thư mục `/var/lib/rabbitmq/mnesia/rabbit@<hostname>`. Không đặt `hostname` thì mỗi lần tạo lại container, Docker cấp hostname ngẫu nhiên mới → node mới → thư mục dữ liệu mới → queue và message "biến mất" dù volume vẫn còn. Đây là lỗi rất hay gặp.

Các service khác chờ RabbitMQ sẵn sàng bằng `depends_on` + healthcheck:

```yaml
  order-api:
    build: ./OrderApi
    depends_on:
      rabbitmq:
        condition: service_healthy
    environment:
      RabbitMq__Uri: amqp://order-service:order-dev-pass@rabbitmq:5672/bookstore
```

> 💡 Dù có `depends_on`, ứng dụng vẫn phải **tự kết nối lại** khi broker restart giữa chừng. Healthcheck chỉ giúp lúc khởi động. Cơ chế recovery ở [bài 5](05-reliable-publishing.md).

### 2. File cấu hình `rabbitmq.conf`

Định dạng `key = value` (sysctl-style). Image chính thức đọc mọi file trong `/etc/rabbitmq/conf.d/`, nên ta mount thêm một file thay vì ghi đè file mặc định.

```ini
# rabbitmq/rabbitmq.conf

# Nạp topology, vhost, user, quyền, policy từ file lúc khởi động
load_definitions = /etc/rabbitmq/definitions.json

# Bảo vệ broker khi thiếu RAM / đĩa (bài 16 giải thích flow control)
vm_memory_high_watermark.relative = 0.6
disk_free_limit.absolute = 2GB

# Mặc định cho queue mới (bài 4): dùng quorum queue khi client không chỉ định
default_queue_type = quorum

# Log ra console để `docker logs` thấy
log.console = true
log.console.level = info
```

> `default_queue_type` đặt ở mức node chỉ áp cho vhost được tạo **sau** đó mà không chỉ định loại; cách chắc chắn hơn là đặt `default_queue_type` trên từng vhost trong definitions (bên dưới), hoặc luôn khai báo `x-queue-type` trong code.

File `enabled_plugins` (cú pháp Erlang, **có dấu chấm cuối**):

```erlang
[rabbitmq_management,rabbitmq_prometheus].
```

### 3. Definitions: topology dạng file

**Definitions** là bản mô tả JSON của: vhost, user, quyền, exchange, queue, binding, policy, parameter. Có thể **xuất** từ broker đang chạy và **nạp** lúc khởi động. Đây là cách làm cho mọi môi trường giống nhau, và lưu topology vào Git.

Cách tạo file thuận tiện nhất: dựng bằng CLI/UI trên máy local, rồi xuất ra.

```bash
# tạo vhost, user, quyền
docker exec bookstore-rabbitmq rabbitmqctl add_vhost bookstore --default-queue-type quorum
docker exec bookstore-rabbitmq rabbitmqctl add_user order-service order-dev-pass
docker exec bookstore-rabbitmq rabbitmqctl add_user notification-service notification-dev-pass
docker exec bookstore-rabbitmq rabbitmqctl add_user admin admin-dev-pass
docker exec bookstore-rabbitmq rabbitmqctl set_user_tags admin administrator

#                                       vhost        user                 configure      write     read
docker exec bookstore-rabbitmq rabbitmqctl set_permissions -p bookstore order-service        "^$"  "^bookstore\.events$"  "^$"
docker exec bookstore-rabbitmq rabbitmqctl set_permissions -p bookstore notification-service "^notification\..*"  "^notification\..*"  "^(bookstore\.events|notification\..*)$"
docker exec bookstore-rabbitmq rabbitmqctl set_permissions -p bookstore admin ".*" ".*" ".*"

# xuất ra file
docker exec bookstore-rabbitmq rabbitmqctl export_definitions /tmp/definitions.json
docker cp bookstore-rabbitmq:/tmp/definitions.json ./rabbitmq/definitions.json
```

Ba loại quyền theo regex trên tên tài nguyên:

| Quyền | Cho phép | Ví dụ |
|---|---|---|
| `configure` | Khai báo / xóa exchange, queue | NotificationService tự khai báo queue `notification.*` |
| `write` | Publish vào exchange; bind queue (cần write trên queue) | OrderService chỉ được publish vào `bookstore.events` |
| `read` | Consume từ queue; bind (cần read trên exchange) | NotificationService đọc queue của mình, bind từ `bookstore.events` |

Khai báo lại một exchange đã tồn tại (như consumer ở bài 1 gọi `exchangeDeclare("bookstore.events", ...)`) vẫn cần quyền `configure` trên exchange đó. Với quyền như trên, NotificationService sẽ bị `ACCESS_REFUSED` ở dòng đó: hãy bỏ lệnh khai báo exchange khỏi consumer (exchange đã có trong definitions), hoặc dùng khai báo passive (`exchangeDeclarePassive` / `ExchangeDeclarePassiveAsync`) chỉ để kiểm tra exchange tồn tại.

Ở ví dụ trên OrderService có `configure = "^$"` (không được khai báo gì), nên exchange `bookstore.events` phải có sẵn trong definitions. Đó là lựa chọn "hạ tầng sở hữu exchange"; bàn kỹ ở [bài 4](04-queues.md) (declare ở đâu).

Một phần file definitions (đã rút gọn):

```json
{
  "rabbit_version": "4.1.0",
  "users": [
    {
      "name": "order-service",
      "password_hash": "<sinh bởi export_definitions>",
      "hashing_algorithm": "rabbit_password_hashing_sha256",
      "tags": []
    }
  ],
  "vhosts": [
    { "name": "bookstore", "metadata": { "default_queue_type": "quorum" } }
  ],
  "permissions": [
    { "user": "order-service", "vhost": "bookstore", "configure": "^$", "write": "^bookstore\\.events$", "read": "^$" }
  ],
  "exchanges": [
    { "name": "bookstore.events", "vhost": "bookstore", "type": "topic", "durable": true, "auto_delete": false, "internal": false, "arguments": {} }
  ],
  "queues": [
    { "name": "notification.order-placed", "vhost": "bookstore", "durable": true, "auto_delete": false,
      "arguments": { "x-queue-type": "quorum" } }
  ],
  "bindings": [
    { "source": "bookstore.events", "vhost": "bookstore", "destination": "notification.order-placed",
      "destination_type": "queue", "routing_key": "order.placed", "arguments": {} }
  ],
  "policies": []
}
```

> ⚠️ File definitions chứa **hash mật khẩu**. Với môi trường dev thì commit được; staging/production nên tách phần user ra (tạo user bằng công cụ quản lý secret, Kubernetes Secret, hoặc Messaging Topology Operator) và chỉ giữ topology trong Git.

Các lệnh liên quan:

```bash
rabbitmqctl export_definitions /path/defs.json     # xuất
rabbitmqctl import_definitions /path/defs.json     # nạp vào node đang chạy
# hoặc qua HTTP API: GET/POST /api/definitions (UI: Overview → Export / Import definitions)
```

### 4. Management UI

Mở http://localhost:15672, đăng nhập `admin / admin-dev-pass`.

| Tab | Xem gì | Khi nào cần |
|---|---|---|
| **Overview** | Tổng message ready/unacked, tốc độ publish/deliver/ack, cảnh báo memory/disk, node | Nhìn sức khỏe chung |
| **Connections** | Từng connection: tên client, user, vhost, trạng thái (`running`, `blocked`), số channel | Service nào đang kết nối? Ai bị `blocked`? |
| **Channels** | Số message unacked mỗi channel, prefetch, tốc độ | Consumer có đang "ôm" message không ack? |
| **Exchanges** | Loại, binding, tốc độ vào/ra; **Publish message** để gửi thử | Kiểm tra định tuyến |
| **Queues and Streams** | Ready / Unacked / Total, consumer, loại queue, policy; **Get messages**, **Purge**, **Move messages** | Hàng đợi có đang dồn không? Xem nội dung message |
| **Admin** | User, vhost, quyền, policy, limits, Feature flags | Quản trị |

Gửi thử message mà không cần viết code: **Exchanges → `bookstore.events` → Publish message**, nhập routing key `order.placed`, properties `content_type=application/json`, payload JSON. Sau đó vào queue và dùng **Get messages**.

> ⚠️ **Get messages** có các chế độ *Ack mode*. "Nack message requeue true" chỉ xem rồi trả lại queue (an toàn); "Automatic ack" / "Reject requeue false" sẽ **xóa** message khỏi queue. Trên production, cẩn thận với nút này và nút **Purge**.

### 5. CLI: `rabbitmqctl`, `rabbitmq-diagnostics`, `rabbitmq-plugins`, `rabbitmq-queues`

Các CLI chạy bên trong container (`docker exec bookstore-rabbitmq <lệnh>`) hoặc trên máy cài RabbitMQ.

```bash
# --- tình trạng node ---
rabbitmq-diagnostics ping                     # node sống không (dùng cho healthcheck)
rabbitmq-diagnostics status                   # phiên bản, bộ nhớ, đĩa, listener, plugin
rabbitmq-diagnostics check_running            # app RabbitMQ đang chạy (không chỉ Erlang VM)
rabbitmq-diagnostics alarms                   # có memory/disk alarm không
rabbitmq-diagnostics memory_breakdown -q --unit mb    # RAM đang dùng cho cái gì
rabbitmq-diagnostics listeners                # cổng nào đang mở cho giao thức nào

# --- queue, connection, consumer ---
rabbitmqctl list_queues -p bookstore name type messages_ready messages_unacknowledged consumers
rabbitmqctl list_connections name user vhost state channels
rabbitmqctl list_consumers -p bookstore
rabbitmqctl list_bindings -p bookstore source_name destination_name routing_key

# --- quản trị ---
rabbitmqctl add_vhost / delete_vhost / add_user / change_password / set_permissions
rabbitmqctl set_policy -p bookstore <tên> "<regex queue>" '<json>' --apply-to queues   # bài 4, 7
rabbitmqctl purge_queue -p bookstore <tên queue>          # xóa hết message, cẩn thận
rabbitmqctl close_connection "<tên connection>" "lý do"

# --- plugin và quorum queue ---
rabbitmq-plugins list
rabbitmq-plugins enable rabbitmq_shovel rabbitmq_shovel_management
rabbitmq-queues quorum_status -p bookstore notification.order-placed   # bài 15
```

Ví dụ kết quả `list_queues`:

```
name                       type    messages_ready  messages_unacknowledged  consumers
notification.order-placed  quorum  1250            10                       1
loyalty.order-placed       quorum  0               0                        2
analytics.orders           quorum  0               0                        1
```

Đọc nhanh: `notification.order-placed` đang dồn 1.250 message, chỉ có **một** consumer và 10 message unacked (đúng bằng prefetch 10). Consumer đang chạy nhưng chậm: cần thêm consumer hoặc tìm điểm chậm (xem [bài 6](06-reliable-consuming.md)).

### 6. HTTP API

Plugin management cung cấp REST API, tiện cho script, CI và giám sát đơn giản. Vhost `/` phải viết là `%2F` trong URL.

```bash
# danh sách queue của vhost bookstore, chỉ lấy vài trường
curl -s -u admin:admin-dev-pass \
  "http://localhost:15672/api/queues/bookstore?columns=name,messages_ready,messages_unacknowledged,consumers"

# publish thử một message (chỉ dùng để test, không dùng thay client AMQP)
curl -s -u admin:admin-dev-pass -H "content-type: application/json" \
  -X POST http://localhost:15672/api/exchanges/bookstore/bookstore.events/publish \
  -d '{"properties":{"content_type":"application/json"},"routing_key":"order.placed",
       "payload":"{\"orderId\":1,\"customerId\":7,\"total\":250000}","payload_encoding":"string"}'
# → {"routed":true}   (false nghĩa là không có queue nào khớp routing key)

# xuất definitions
curl -s -u admin:admin-dev-pass http://localhost:15672/api/definitions > definitions.json
```

> 💡 Ngoài ra có **rabbitmqadmin v2**: công cụ dòng lệnh độc lập dùng HTTP API (thay cho script Python `rabbitmqadmin` cũ). Hữu ích khi cần thao tác quản trị từ máy không có `rabbitmqctl`.

> ⚠️ HTTP API **không dùng để giám sát tần suất cao** trên cluster lớn (mỗi lần gọi broker phải tổng hợp số liệu). Giám sát production dùng Prometheus ([bài 16](16-operations-security.md)).

### 7. Đo hiệu năng bằng PerfTest

**PerfTest** là công cụ chính thức để tạo tải giả lập (Java, có image Docker).

```bash
docker run -it --rm --network host pivotalrabbitmq/perf-test:latest \
  --uri amqp://admin:admin-dev-pass@localhost:5672/bookstore \
  -x 2 -y 4 -u perf-test-queue -s 1000 -q 50 -z 30
```

| Tham số | Ý nghĩa |
|---|---|
| `-x 2 -y 4` | 2 producer, 4 consumer |
| `-u perf-test-queue` | Tên queue dùng để test |
| `-s 1000` | Kích thước message 1000 byte |
| `-q 50` | Prefetch 50 |
| `-z 30` | Chạy 30 giây |

PerfTest in ra tốc độ gửi/nhận và độ trễ (min/median/75th/95th/99th) mỗi giây. Dùng nó để:
- Biết **trần** của môi trường trước khi đổ lỗi cho code.
- So sánh cấu hình: classic vs quorum, prefetch 1 vs 50, persistent vs không, có confirm vs không.

> `--network host` chỉ hoạt động như mong đợi trên Linux. Trên Docker Desktop (Windows/macOS), thay `localhost` bằng `host.docker.internal` và bỏ `--network host`.

### 8. Kết nối từ ứng dụng

**URI** là cách gọn nhất: `amqp://user:pass@host:5672/vhost` (`amqps://` cho TLS, cổng 5671). Vhost `/` viết là `%2F`.

**C#**: dùng options pattern, không hard-code:

```json
// appsettings.Development.json
{
  "RabbitMq": {
    "Uri": "amqp://order-service:order-dev-pass@localhost:5672/bookstore",
    "ClientName": "order-service"
  }
}
```

```csharp
public sealed class RabbitMqOptions
{
    public Uri? Uri { get; init; }
    public string ClientName { get; init; } = "unknown-app";
}

builder.Services.AddOptions<RabbitMqOptions>()
    .BindConfiguration("RabbitMq")
    .Validate(o => o.Uri is not null, "Thiếu cấu hình RabbitMq:Uri")
    .ValidateOnStart();                         // sai cấu hình là dừng ngay lúc khởi động

builder.Services.AddSingleton(sp =>
{
    var o = sp.GetRequiredService<IOptions<RabbitMqOptions>>().Value;
    return new ConnectionFactory
    {
        Uri = o.Uri!,
        ClientProvidedName = o.ClientName,
        AutomaticRecoveryEnabled = true,      // mặc định true; nêu rõ để người đọc biết (bài 5)
    };
});
```

**.NET Aspire** (nếu dự án dùng Aspire): AppHost dựng container RabbitMQ, và tự truyền connection string cho service.

```csharp
// AppHost
var rabbit = builder.AddRabbitMQ("messaging").WithManagementPlugin().WithDataVolume();
builder.AddProject<Projects.OrderApi>("order-api").WithReference(rabbit).WaitFor(rabbit);

// OrderApi (package Aspire.RabbitMQ.Client)
builder.AddRabbitMQClient("messaging");     // đăng ký IConnection singleton + health check + tracing
```

**Java (Spring Boot)**: Spring Boot tự cấu hình `ConnectionFactory` từ `application.yml`:

```yaml
spring:
  application:
    name: notification-service
  rabbitmq:
    host: localhost
    port: 5672
    username: notification-service
    password: ${RABBITMQ_PASSWORD:notification-dev-pass}
    virtual-host: bookstore
    # hoặc gộp: addresses: amqp://notification-service:...@localhost:5672/bookstore
    connection-timeout: 5s
```

Spring Boot có hai cách tự dựng broker cho dev/test:
- **Docker Compose support** (`spring-boot-docker-compose`): khi chạy app, Spring Boot tự `docker compose up` file `compose.yaml` và tự cấu hình kết nối tới container `rabbitmq`.
- **Testcontainers + `@ServiceConnection`**: dùng cho test, xem [bài 13](13-testing.md).

> ☕ **So với Java:** Spring Boot đặt tên connection theo `spring.application.name` (qua `CachingConnectionFactory`), còn bên .NET bạn phải tự đặt `ClientProvidedName`. Đừng bỏ qua bước này ở phía C#.

---

## 🛒 Áp dụng vào bookstore: môi trường chuẩn cho cả team

Mục tiêu: `git clone` → `docker compose up -d` → mọi người có **cùng** vhost, user, exchange, queue, binding.

1. Dựng thư mục `rabbitmq-dev/` như mục 1, với `rabbitmq.conf`, `enabled_plugins`.
2. Tạo vhost `bookstore`, user `order-service`, `notification-service`, `loyalty-service`, `analytics-service`, `admin` bằng CLI, đặt quyền tối thiểu cho mỗi service.
3. Khai báo exchange `bookstore.events` (topic) và các queue/binding của bài 1 qua UI hoặc chạy consumer một lần.
4. `export_definitions` ra `rabbitmq/definitions.json`, commit vào Git.
5. `docker compose down -v && docker compose up -d`: kiểm tra mọi thứ được tạo lại từ file.
6. Thêm vào README của repo một bảng "lệnh kiểm tra nhanh":

| Muốn biết | Lệnh |
|---|---|
| Broker sống không | `docker exec bookstore-rabbitmq rabbitmq-diagnostics -q ping` |
| Queue nào đang dồn | `docker exec bookstore-rabbitmq rabbitmqctl list_queues -p bookstore name messages_ready consumers` |
| Service nào đang kết nối | `docker exec bookstore-rabbitmq rabbitmqctl list_connections name user state` |
| Có alarm không | `docker exec bookstore-rabbitmq rabbitmq-diagnostics alarms` |

> 💡 Ai sở hữu topology (code ứng dụng tự khai báo hay hạ tầng khai báo sẵn) là một quyết định thiết kế; [bài 4](04-queues.md) phân tích hai hướng. Definitions là một cách cho hướng "hạ tầng khai báo".

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Không cố định `hostname` trong container | Tạo lại container là "mất" queue/message dù volume còn | `hostname: rabbitmq` (và tên node cố định) |
| Không mount volume `/var/lib/rabbitmq` | Mất toàn bộ dữ liệu khi xóa container | Named volume |
| Dùng `guest` cho mọi service | Không phân quyền, không biết ai làm gì; `guest` chỉ đăng nhập được từ localhost | Mỗi service một user, quyền tối thiểu theo vhost |
| Mỗi máy dev tự tạo topology bằng tay | Môi trường lệch nhau, lỗi "máy tôi chạy được" | Definitions trong Git, hoặc code tự khai báo nhất quán |
| Commit definitions chứa hash mật khẩu production | Lộ thông tin đăng nhập | Tách user/secret khỏi topology cho môi trường thật |
| Bấm **Get messages** với Automatic ack / **Purge** trên production | Xóa message thật | Dùng chế độ "Nack, requeue true"; hạn chế quyền admin |
| Giám sát bằng cách gọi HTTP API mỗi giây | Tạo tải cho broker | Prometheus plugin ([bài 16](16-operations-security.md)) |
| Hard-code host/mật khẩu trong code | Không đổi được theo môi trường, lộ secret | appsettings / application.yml + biến môi trường / secret store |

---

## 💼 Câu hỏi phỏng vấn

**1. Vì sao chạy RabbitMQ trong Docker cần cố định hostname?**
<details><summary>Đáp án</summary>

Dữ liệu của node được lưu theo tên node `rabbit@<hostname>`. Hostname đổi (container tạo lại với hostname ngẫu nhiên) thì RabbitMQ khởi động như một node mới, dùng thư mục dữ liệu mới; queue, message, user cũ không còn thấy dù volume vẫn giữ dữ liệu cũ.
</details>

**2. Definitions là gì, dùng để làm gì?**
<details><summary>Đáp án</summary>

Bản mô tả JSON của vhost, user, quyền, exchange, queue, binding, policy. Xuất bằng `rabbitmqctl export_definitions` hoặc HTTP API, nạp lúc khởi động qua `load_definitions` hoặc `import_definitions`. Giúp tái tạo môi trường, lưu topology trong Git, sao lưu cấu hình. Không chứa message.
</details>

**3. Ba loại quyền của RabbitMQ là gì?**
<details><summary>Đáp án</summary>

`configure` (khai báo/xóa exchange, queue), `write` (publish vào exchange, bind queue), `read` (consume từ queue, đọc từ exchange khi bind). Mỗi quyền là một regex trên tên tài nguyên, áp theo vhost. Nên cấp quyền tối thiểu cho từng service.
</details>

**4. Kiểm tra nhanh một queue đang bị dồn thế nào? Đọc kết quả ra sao?**
<details><summary>Đáp án</summary>

`rabbitmqctl list_queues name messages_ready messages_unacknowledged consumers` hoặc Management UI. `messages_ready` cao và tăng: consumer không theo kịp hoặc không có consumer. `consumers = 0`: consumer chết/không kết nối. `messages_unacknowledged` bằng prefetch × số consumer và không giảm: consumer đang xử lý chậm hoặc bị treo, không ack.
</details>

**5. PerfTest dùng để làm gì?**
<details><summary>Đáp án</summary>

Tạo tải giả lập (nhiều producer/consumer, kích thước message, prefetch, rate) để đo thông lượng và độ trễ của broker trong môi trường cụ thể; so sánh cấu hình (loại queue, confirm, persistent, prefetch) trước khi tối ưu code.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Dựng `compose.yaml` như bài; xóa container (giữ volume) rồi tạo lại, kiểm tra queue còn nguyên. Sau đó bỏ `hostname`, lặp lại và quan sát điều gì xảy ra.
2. Gửi một message bằng Management UI và một bằng `curl`; lấy ra bằng **Get messages** ở chế độ "Nack message requeue true".

**Trung bình**
3. Tạo user cho bốn service với quyền tối thiểu. Viết test thủ công: dùng user `order-service` thử khai báo queue (phải bị từ chối `ACCESS_REFUSED`), thử publish vào exchange khác (phải bị từ chối).
4. Xuất definitions, `docker compose down -v`, `up -d` lại, xác nhận mọi thứ được khôi phục từ file.

**Nâng cao**
5. Chạy PerfTest với 4 cấu hình: classic/quorum × prefetch 1/100. Ghi bảng tốc độ và độ trễ p99, rút ra nhận xét.
6. Viết script (bash, PowerShell, hoặc C#/Java) gọi HTTP API, in cảnh báo nếu có queue `messages_ready > 1000` hoặc `consumers = 0`. Bàn xem vì sao production nên dùng Prometheus thay cho script này.

---

## 🔗 Tài liệu tham khảo

- [RabbitMQ Docker image (Docker Hub)](https://hub.docker.com/_/rabbitmq)
- [RabbitMQ: Configuration](https://www.rabbitmq.com/docs/configure) · [Definitions (schema export & import)](https://www.rabbitmq.com/docs/definitions)
- [RabbitMQ: Access Control](https://www.rabbitmq.com/docs/access-control)
- [RabbitMQ: Management Plugin & HTTP API](https://www.rabbitmq.com/docs/management)
- [RabbitMQ: CLI tools](https://www.rabbitmq.com/docs/cli) · [rabbitmqctl](https://www.rabbitmq.com/docs/man/rabbitmqctl.8) · [rabbitmq-diagnostics](https://www.rabbitmq.com/docs/man/rabbitmq-diagnostics.8)
- [RabbitMQ PerfTest](https://perftest.rabbitmq.com/)
- [.NET Aspire RabbitMQ integration](https://learn.microsoft.com/dotnet/aspire/messaging/rabbitmq-integration)
- [Spring Boot: Docker Compose support](https://docs.spring.io/spring-boot/reference/features/dev-services.html)
- Liên quan trong repo: [Docker bài 7: Compose](../03-docker/07-docker-compose.md) · [Bài 1](01-broker-amqp-fundamentals.md) · [Bài 4: Queue](04-queues.md)
