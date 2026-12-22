# Bài 1: Redis là gì, và để làm gì ⭐

> Chuyên đề: Redis · [Roadmap](ROADMAP.md) · [Bài sau →](02-setup-tools.md)

> **Bối cảnh:** Bookstore thêm Redis để trang chi tiết sách nhanh hơn, và nó nhanh thật: từ 180 ms còn 12 ms. Vì "Redis nhanh", team đưa thêm giỏ hàng vào, rồi phiên đăng nhập, rồi hàng đợi gửi email. Ba tháng sau có hai sự cố trong một tuần. Thứ Ba, một kỹ sư gõ `KEYS cart:*` để đếm giỏ hàng: **cả trang web** đứng 4 giây, kể cả những phần không liên quan tới giỏ hàng. Thứ Sáu, một chiến dịch quảng cáo làm cache sách phình to, bộ nhớ đầy, và Redis tự xóa bớt key cho vừa. Trong số bị xóa có 9.000 giỏ hàng. Redis không hỏng lần nào: cả hai đều là hành vi đúng như thiết kế. Bài này dựng mô hình đủ để bạn đoán trước được những hành vi đó.

## 🎯 Mục tiêu

- Giải thích Redis là gì, và **vì sao nhanh**.
- Hiểu hệ quả của việc **một luồng** thực thi lệnh: điều gì được lợi, điều gì phải tránh.
- Nhận ra **lượt mạng** thường là phần chậm nhất, không phải Redis.
- Phân loại dữ liệu theo câu hỏi **"mất thì sao?"**.
- Biết khi nào nên và **không nên** dùng Redis.
- Phân biệt Redis, Valkey và các lựa chọn khác.

## 🧰 Chuẩn bị

Bài 2 dựng môi trường đầy đủ. Để thử ngay:

```bash
docker run -d --name redis -p 6379:6379 redis:8
docker exec -it redis redis-cli
```

---

## 📚 Lý thuyết

### 1. Một kho cấu trúc dữ liệu nằm trong RAM

Gọi Redis là "cache" hay "kho key-value" đều đúng một phần. Chính xác hơn: nó là một **server giữ các cấu trúc dữ liệu trong bộ nhớ**, và cho nhiều chương trình cùng thao tác trên chúng qua mạng.

```
SET  book:7:title "Nhà giả kim"          → một chuỗi
HSET cart:42 book:7 2 book:9 1           → một bảng băm: giỏ hàng của khách 42
ZINCRBY rank:sales 1 book:7              → một tập có thứ tự: bảng xếp hạng
INCR views:book:7                        → một bộ đếm
```

Điểm mạnh nằm ở chỗ **server làm phép tính**. `INCR` không phải là "đọc, cộng một, ghi lại" với hai lượt mạng và một cuộc đua ở giữa. Nó là một lệnh, chạy ngay cạnh dữ liệu.

### 2. Vì sao nhanh?

| Lý do | Ý nghĩa |
|---|---|
| Dữ liệu trong RAM | Không chờ đĩa để đọc |
| Cấu trúc đơn giản | Hầu hết lệnh là O(1) hoặc O(log n) |
| Không phân tích SQL, không lập kế hoạch truy vấn | Nhận lệnh là chạy |
| Một luồng thực thi | Không tốn công khóa giữa các luồng |

So thử thời gian, theo bậc độ lớn:

| Thao tác | Khoảng |
|---|---|
| Đọc từ bộ nhớ của chính tiến trình | 100 **nano** giây |
| Redis thực thi một lệnh `GET` | Vài **micro** giây |
| Một lượt mạng trong cùng trung tâm dữ liệu | 200–500 micro giây |
| Truy vấn PostgreSQL theo khóa chính, dữ liệu đã nằm trong RAM | Khoảng 0,5–1 **mili** giây, tính cả mạng |
| Truy vấn PostgreSQL có join và tổng hợp | Từ vài tới hàng trăm mili giây |

Hai điều rút ra:
- **Phần chậm nhất khi gọi Redis là đường mạng**, thường gấp trăm lần thời gian Redis xử lý. Gọi 100 lệnh lần lượt là trả 100 lượt mạng. Gom chúng lại ([bài 6](06-pipeline-transaction-lua.md)) quan trọng hơn mọi tinh chỉnh ở server.
- **PostgreSQL đọc theo khóa chính đã rất nhanh.** Đặt Redis trước một truy vấn như vậy gần như không được gì, mà thêm một nơi để dữ liệu sai lệch. Redis đáng giá khi truy vấn đằng sau **đắt**, hoặc khi số lượt đọc **rất lớn**.

### 3. Một luồng thực thi lệnh

```
client A ─┐
client B ─┼─▶ hàng đợi ──▶ [ MỘT luồng ]──▶ lệnh 1, rồi lệnh 2, rồi lệnh 3 …
client C ─┘                                  không bao giờ xen kẽ
```

Redis có thể dùng thêm luồng để đọc ghi mạng và dọn bộ nhớ ở nền, nhưng **lệnh thì chạy từng cái một**. Đó vừa là món quà vừa là cái bẫy.

**Món quà: mỗi lệnh là nguyên tử.** 1.000 client cùng gọi `INCR` thì kết quả luôn đúng 1.000, không cần khóa.

**Cái bẫy: một lệnh chậm chặn tất cả.** `KEYS cart:*` duyệt qua *mọi* key trong server để tìm khớp. Với 20 triệu key, luồng duy nhất bận vài giây, và mọi client khác xếp hàng chờ, kể cả client chỉ muốn `GET` một giá trị.

| Đừng dùng trên dữ liệu lớn | Vì | Thay bằng |
|---|---|---|
| `KEYS mẫu` | O(tổng số key) | `SCAN`, đi từng đoạn ngắn |
| `HGETALL`, `SMEMBERS`, `LRANGE 0 -1` trên tập triệu phần tử | O(n), và trả về cả khối | `HSCAN`, `SSCAN`, lấy theo trang |
| `DEL` một tập khổng lồ | Giải phóng bộ nhớ tại chỗ | `UNLINK`: giải phóng ở nền |
| `FLUSHALL` | Xóa hết, mọi database | Không có lý do ở production |
| Script Lua dài | Chạy như một lệnh duy nhất | Script ngắn, dữ liệu nhỏ |

Thói quen tốt: **đọc dòng "Time complexity"** trên trang tài liệu của mỗi lệnh trước khi dùng lần đầu, và tự hỏi `n` của mình lớn cỡ nào *sau một năm nữa*.

### 4. Mất thì sao?

RAM mất điện là mất. Redis có cách ghi xuống đĩa ([bài 13](13-persistence-backup.md)) và sao chép sang máy khác ([bài 14](14-replication-sentinel-cluster.md)), nhưng cả hai mặc định đều **bất đồng bộ**: có một khoảng thời gian mà dữ liệu bạn vừa ghi thành công vẫn có thể biến mất. Ngoài ra còn hai đường mất nữa: hết TTL, và bị **loại bỏ** khi bộ nhớ đầy.

Vì vậy, với mỗi loại key, hãy trả lời trước:

| Nếu mất | Ví dụ | Cần gì |
|---|---|---|
| Không sao, lấy lại được | Cache trang sách | TTL; cho phép loại bỏ |
| Phiền | Phiên đăng nhập, giỏ hàng | Bật persistence; **không** cho phép loại bỏ |
| Tính lại được, tốn công | Bảng xếp hạng | Có script dựng lại từ nguồn |
| **Không được phép mất** | Đơn hàng, tiền | **Không chỉ để ở Redis.** Nguồn sự thật là PostgreSQL |

Lỗi thứ Sáu của bookstore là trộn hàng một với hàng hai trong cùng một Redis, cùng một chính sách "đầy thì xóa key ít dùng". Chính sách loại bỏ áp dụng cho **cả server**, nên hai loại này cần hai Redis riêng, hoặc một chính sách chỉ xóa key có TTL. [Bài 4](04-keys-ttl-memory.md) nói kỹ.

### 5. Dùng Redis để làm gì?

| Bài toán | Cấu trúc | Bài |
|---|---|---|
| Cache kết quả đắt | String, hash | [5](05-caching-patterns.md) |
| Phiên đăng nhập dùng chung giữa nhiều pod | String, hash | [11](11-spring-data-redis.md), [12](12-dotnet-stackexchange-redis.md) |
| Đếm, giới hạn request | Bộ đếm | [7](07-counters-rate-limiting.md) |
| Bảng xếp hạng | Sorted set | [3](03-data-structures.md) |
| Khóa phân tán | String có điều kiện | [8](08-distributed-locks.md) |
| Giữ chỗ trong flash sale | Bộ đếm + script | [6](06-pipeline-transaction-lua.md), [16](16-case-study-bookstore.md) |
| Thông báo tức thời, hàng đợi nhẹ | Pub/Sub, stream | [9](09-pubsub-streams.md) |

### 6. Khi nào **không** nên dùng?

- **Chưa có vấn đề về tốc độ.** Một index đúng ([chuyên đề Index](../05-database-index/ROADMAP.md)) thường nhanh hơn, rẻ hơn, và không bao giờ trả dữ liệu cũ. Thêm Redis là thêm một hệ thống phải vận hành, và một cách mới để sai.
- **Chỉ có một instance, dữ liệu nhỏ, ít đổi.** Cache trong bộ nhớ tiến trình (`IMemoryCache`, Caffeine) nhanh hơn hàng nghìn lần và không cần mạng.
- **Truy vấn theo nhiều điều kiện, join, báo cáo.** Đó là việc của database quan hệ.
- **Dữ liệu lớn, ít đọc.** RAM đắt hơn SSD nhiều lần.
- **Cần hàng đợi tin cậy với retry, dead letter, định tuyến.** RabbitMQ hoặc Kafka ([bài 9](09-pubsub-streams.md) so sánh).
- **Cần ghi bền chắc và transaction nhiều bước.**

### 7. Redis, Valkey và những người anh em

| | Là gì |
|---|---|
| **Redis** | Bản gốc. Từ Redis 8, bản mã nguồn mở gồm cả JSON, tìm kiếm, time series, vector; chọn giấy phép RSALv2, SSPLv1 hoặc AGPLv3 |
| **Valkey** | Tách ra từ Redis 7.2 năm 2024, khi Redis rời giấy phép BSD. Giấy phép BSD, Linux Foundation bảo trợ. AWS và Google Cloud có dịch vụ dùng nó |
| **Garnet**, DragonflyDB, KeyDB | Server khác nói cùng giao thức, khác cách làm bên trong |
| **Memcached** | Chỉ có key-value, nhiều luồng, không persistence. Vẫn tốt nếu bạn chỉ cần cache thuần |

Client (StackExchange.Redis, Lettuce) dùng được với Redis và Valkey như nhau. Hai bên tách xa dần ở **lệnh mới**: `INCREX` hay `SET … IFEQ` có thể có ở một bên, chưa có ở bên kia hoặc có dưới dạng khác. Nếu cloud của bạn cung cấp Valkey, hãy kiểm tra trước khi dùng lệnh ra đời sau 7.2.

Về giấy phép: dùng Redis làm thành phần phía sau ứng dụng của bạn thì thường không vướng gì. Nếu bạn **bán Redis như một dịch vụ**, hoặc công ty có chính sách riêng về AGPL, hãy hỏi bộ phận pháp lý.

---

## 💻 Thử tay

### Cảm nhận vài lệnh

```
127.0.0.1:6379> SET book:7 '{"title":"Nhà giả kim","price":79000}' EX 60
OK
127.0.0.1:6379> TTL book:7
(integer) 60
127.0.0.1:6379> INCR views:book:7
(integer) 1
127.0.0.1:6379> INCR views:book:7
(integer) 2
127.0.0.1:6379> HSET cart:42 book:7 2 book:9 1
(integer) 2
127.0.0.1:6379> HINCRBY cart:42 book:7 1
(integer) 3
127.0.0.1:6379> GET cart:42
(error) WRONGTYPE Operation against a key holding the wrong kind of value
```

Lỗi cuối là bình thường: mỗi key có **một kiểu**, và lệnh của kiểu này không dùng cho kiểu khác. `TYPE cart:42` cho biết kiểu.

### Lượt mạng đắt cỡ nào?

Cùng 5.000 lần `GET`, gọi lần lượt và gọi dồn.

**C#** (`dotnet add package StackExchange.Redis`)

```csharp
using System.Diagnostics;
using StackExchange.Redis;

await using var redis = await ConnectionMultiplexer.ConnectAsync("localhost:6379");
var db = redis.GetDatabase();
await db.StringSetAsync("book:7", "Nhà giả kim", TimeSpan.FromMinutes(5));

const int n = 5_000;

var t = Stopwatch.GetTimestamp();
for (var i = 0; i < n; i++)
    await db.StringGetAsync("book:7");                            // chờ trả lời rồi mới gửi lệnh kế
Console.WriteLine($"Lần lượt: {Stopwatch.GetElapsedTime(t).TotalMilliseconds:F0} ms");

t = Stopwatch.GetTimestamp();
var tasks = Enumerable.Range(0, n).Select(_ => db.StringGetAsync("book:7")).ToArray();
await Task.WhenAll(tasks);                                       // gửi dồn trên cùng một kết nối
Console.WriteLine($"Dồn:      {Stopwatch.GetElapsedTime(t).TotalMilliseconds:F0} ms");
```

**Java** (Lettuce, client mặc định của Spring Data Redis)

```java
import io.lettuce.core.*;
import java.util.stream.IntStream;

public class RoundTrip {
    public static void main(String[] args) {
        var client = RedisClient.create("redis://localhost:6379");
        try (var connection = client.connect()) {
            connection.sync().set("book:7", "Nhà giả kim", SetArgs.Builder.ex(300));
            int n = 5_000;

            long t = System.nanoTime();
            for (int i = 0; i < n; i++) connection.sync().get("book:7");
            System.out.printf("Lần lượt: %d ms%n", (System.nanoTime() - t) / 1_000_000);

            t = System.nanoTime();
            var async = connection.async();
            var futures = IntStream.range(0, n).mapToObj(i -> async.get("book:7")).toArray(RedisFuture[]::new);
            LettuceFutures.awaitAll(java.time.Duration.ofSeconds(10), futures);
            System.out.printf("Dồn:      %d ms%n", (System.nanoTime() - t) / 1_000_000);
        } finally {
            client.shutdown();
        }
    }
}
```

Trên cùng một máy, nơi "mạng" chỉ là loopback, cách dồn đã nhanh hơn nhiều lần. Qua mạng thật với 0,5 ms mỗi lượt, 5.000 lệnh lần lượt mất ít nhất 2,5 giây; gửi dồn chỉ mất vài chục mili giây. Để ý: Redis làm **đúng ngần ấy việc** trong cả hai trường hợp.

Cả hai client dùng **một kết nối chung** cho mọi luồng. Đừng tạo kết nối mới cho mỗi request ([bài 2](02-setup-tools.md)).

---

## 🛒 Áp dụng vào bookstore

Team ngồi lại, liệt kê mọi thứ đang nằm trong Redis và hỏi "mất thì sao?":

| Dữ liệu | Mất thì sao | Quyết định |
|---|---|---|
| Cache trang sách | Không sao | Redis **cache**: không persistence, đầy thì loại bỏ |
| Giỏ hàng | Khách bực, mất doanh thu | Redis **dữ liệu**: có persistence, đầy thì **báo lỗi khi ghi**, không xóa. Giỏ của khách đã đăng nhập được lưu thêm vào PostgreSQL |
| Phiên đăng nhập | Mọi người phải đăng nhập lại | Redis dữ liệu |
| Hàng đợi email | **Mất email xác nhận đơn** | Chuyển sang RabbitMQ, vốn đã có ([chuyên đề RabbitMQ](../09-rabbitmq/ROADMAP.md)) |
| Cache tên thể loại (40 dòng, đổi mỗi năm) | Không sao | **Bỏ khỏi Redis**, giữ trong bộ nhớ ứng dụng |

Hai Redis thay vì một, vì chúng cần hai chính sách ngược nhau. Đó cũng là lý do `KEYS` ở phía này không còn làm đứng phía kia.

Và một thay đổi nhỏ: tài khoản Redis mà kỹ sư dùng để tra cứu **không có quyền** chạy `KEYS`, `FLUSHALL` ([bài 15](15-performance-operations-security.md)). Lời nhắc "đừng dùng `KEYS`" trong tài liệu nội bộ đã có từ đầu, và không ngăn được gì.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Thêm Redis khi chưa thử index | Hai hệ thống, dữ liệu lệch, lợi ích nhỏ | Đo và tối ưu truy vấn trước |
| `KEYS` ở production | Cả server đứng | `SCAN`; chặn bằng ACL |
| Trộn cache với dữ liệu cần giữ | Bộ nhớ đầy là mất giỏ hàng | Hai Redis, hai chính sách |
| Coi Redis là nơi lưu duy nhất của dữ liệu quan trọng | Mất khi sập hoặc chuyển node | Nguồn sự thật ở database |
| Gọi hàng trăm lệnh lần lượt | Trả hàng trăm lượt mạng | Gom lại, hoặc chọn cấu trúc phù hợp |
| Đọc rồi tính rồi ghi lại ở client | Mất cập nhật khi chạy song song | Dùng lệnh nguyên tử: `INCR`, `HINCRBY` |
| Ứng dụng chết theo khi Redis chết | Một cache thành điểm hỏng chung | Timeout ngắn, đường dự phòng ([bài 5](05-caching-patterns.md)) |

---

## 💼 Câu hỏi phỏng vấn

**1. Vì sao Redis nhanh dù chỉ dùng một luồng để thực thi lệnh?**
<details><summary>Đáp án</summary>

Dữ liệu nằm trong RAM và phần lớn lệnh là O(1) hoặc O(log n), nên CPU hiếm khi là nút thắt; thời gian chủ yếu nằm ở mạng. Một luồng loại bỏ chi phí khóa và chuyển ngữ cảnh, đồng thời làm mỗi lệnh có tính nguyên tử. Redis vẫn có thể dùng luồng phụ cho đọc ghi mạng và giải phóng bộ nhớ. Muốn dùng nhiều lõi cho việc thực thi thì chia dữ liệu ra nhiều node.
</details>

**2. Điều gì xảy ra khi chạy `KEYS *` trên production?**
<details><summary>Đáp án</summary>

Lệnh duyệt toàn bộ key trong một lần, độ phức tạp O(n), chiếm luồng thực thi duy nhất nên mọi client khác phải chờ. Với hàng chục triệu key có thể là vài giây ngừng phục vụ. Thay bằng `SCAN`, trả về từng phần nhỏ, hoặc duy trì một set làm chỉ mục nếu thường xuyên cần danh sách đó. Nên chặn lệnh này bằng ACL.
</details>

**3. Redis có mất dữ liệu không? Khi nào?**
<details><summary>Đáp án</summary>

Có thể mất theo bốn đường: key hết TTL; bị loại bỏ khi vượt maxmemory nếu chính sách cho phép; server sập trước khi dữ liệu mới được ghi xuống đĩa; và chuyển sang replica khi các lệnh ghi gần nhất chưa kịp sao chép. Có thể thu hẹp khoảng mất bằng AOF và replication nhưng không nên dùng Redis làm nơi lưu duy nhất cho dữ liệu không được phép mất.
</details>

**4. Khi nào bạn dùng cache trong bộ nhớ ứng dụng thay vì Redis?**
<details><summary>Đáp án</summary>

Khi dữ liệu nhỏ, ít đổi, và chấp nhận được việc các instance lệch nhau trong thời gian ngắn, ví dụ danh mục hoặc cấu hình. Nó nhanh hơn hàng nghìn lần vì không qua mạng và không có thêm hệ thống. Redis phù hợp khi nhiều instance cần thấy cùng dữ liệu, dữ liệu lớn hơn, hoặc cần giữ qua các lần deploy. Có thể kết hợp thành hai tầng.
</details>

**5. Truy vấn theo khóa chính của PostgreSQL mất 1 ms. Có nên cache bằng Redis?**
<details><summary>Đáp án</summary>

Thường là không, vì Redis cũng mất khoảng nửa mili giây tới một mili giây do lượt mạng, nên lợi ích rất nhỏ so với độ phức tạp và nguy cơ dữ liệu cũ. Đáng cân nhắc khi số lượt đọc lớn tới mức database quá tải, hoặc khi kết quả là phép tính đắt từ nhiều truy vấn.
</details>

**6. Redis và Valkey khác nhau thế nào?**
<details><summary>Đáp án</summary>

Valkey được tách từ Redis 7.2 vào năm 2024 sau khi Redis đổi giấy phép, giữ giấy phép BSD và do Linux Foundation bảo trợ. Từ phiên bản 8, Redis có thêm lựa chọn AGPLv3 và gộp các mô-đun như JSON, tìm kiếm. Giao thức và lệnh cốt lõi giống nhau nên client dùng chung được, nhưng các lệnh mới ở mỗi bên ngày càng khác, cần kiểm tra khi chuyển.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Gõ các lệnh ở phần "Thử tay". Với mỗi lệnh, mở trang tài liệu và ghi lại độ phức tạp.
2. Chạy chương trình đo lượt mạng bằng C# hoặc Java. Sau đó trỏ nó vào một Redis ở máy khác, hoặc thêm trễ mạng, và so kết quả.

**Trung bình**
3. Nạp 5 triệu key (`redis-cli DEBUG POPULATE` trên Redis thử nghiệm, hoặc một vòng lặp gửi dồn). Mở hai cửa sổ: một cửa sổ chạy `redis-cli --latency`, cửa sổ kia chạy `KEYS *`. Ghi lại độ trễ lớn nhất, rồi lặp lại với `redis-cli --scan`.
4. Viết hai chương trình cùng tăng một bộ đếm 10.000 lần: một bản dùng `GET` rồi `SET`, một bản dùng `INCR`. So kết quả cuối.

**Nâng cao**
5. Lập bảng "mất thì sao?" cho mọi dữ liệu đang nằm trong Redis của một hệ thống bạn biết. Có dòng nào đang được cấu hình ngược với câu trả lời không?
6. Chọn một truy vấn chậm có thật. So ba cách: thêm index, cache bằng Redis, cache trong bộ nhớ ứng dụng. Đo thời gian, và viết ra từng cách có thể trả dữ liệu **sai** thế nào.

---

## 🔗 Tài liệu tham khảo

- [Redis: Introduction](https://redis.io/docs/latest/develop/) · [Data types](https://redis.io/docs/latest/develop/data-types/) · [Diagnosing latency issues](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/latency/)
- [Redis licenses](https://redis.io/legal/licenses/) · [Valkey](https://valkey.io/)
- Jeff Dean, Peter Norvig: [Latency numbers every programmer should know](https://gist.github.com/jboner/2841832)
- Liên quan trong repo: [Spring bài 8: Caching](../02-spring-boot/08-caching.md) · [ASP.NET Core bài 9: Caching](../08-aspnet-core/09-caching-rate-limit.md) · [Database Index](../05-database-index/ROADMAP.md)
