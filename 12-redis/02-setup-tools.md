# Bài 2: Cài đặt & công cụ

> Chuyên đề: Redis · [← Bài trước](01-redis-fundamentals.md) · [Roadmap](ROADMAP.md) · [Bài sau →](03-data-structures.md)

> **Bối cảnh:** Để demo cho đối tác, một kỹ sư bookstore chạy `docker run -p 6379:6379 redis` trên một máy ảo có địa chỉ công khai. Hai giờ sau, CPU máy đó lên 100% vì một chương trình đào tiền ảo. Redis trong image Docker chính thức **không có mật khẩu và tắt chế độ bảo vệ**, và Internet luôn có bot quét cổng 6379. Cũng tuần đó, một service Java treo 60 giây mỗi request khi Redis khởi động lại, còn service C# cạnh nó từ chối khởi động hẳn. Cả hai dùng cấu hình mặc định của thư viện. Bài này dựng một môi trường dev gần giống production, đi qua những công cụ dùng hằng ngày, và đổi các giá trị mặc định cần đổi.

## 🎯 Mục tiêu

- Chạy **hai Redis** (cache và dữ liệu) bằng Docker Compose, với chính sách khác nhau.
- Biết những dòng **cấu hình phải nghĩ tới** ngay từ đầu.
- Tạo tài khoản bằng **ACL** thay vì dùng chung một mật khẩu.
- Dùng thành thạo `redis-cli`: quét key, đo độ trễ, tìm key lớn; biết lệnh nào nguy hiểm.
- Kết nối từ C# và Java với **timeout hợp lý**.

## 🧰 Chuẩn bị

- [Docker Compose](../03-docker/07-docker-compose.md). Mô hình Redis ở [bài 1](01-redis-fundamentals.md).

---

## 💻 1. Docker Compose

```
redis/
├── compose.yaml
├── cache.conf
├── data.conf
└── users.acl
```

```yaml
# compose.yaml
services:
  redis-cache:                                  # mất được
    image: redis:8.12                           # ghim phiên bản, giống production
    command: redis-server /etc/redis/redis.conf
    ports: ["127.0.0.1:6379:6379"]              # CHỈ máy này. Bỏ 127.0.0.1 là mở ra mọi mạng
    volumes:
      - ./cache.conf:/etc/redis/redis.conf:ro
      - ./users.acl:/etc/redis/users.acl:ro
    healthcheck: &redis-health
      test: ["CMD-SHELL", "redis-cli --no-auth-warning -u redis://health:health-dev@localhost:6379 ping | grep -q PONG"]
      interval: 5s
      timeout: 3s
      retries: 10

  redis-data:                                   # giỏ hàng, phiên: không muốn mất
    image: redis:8.12
    command: redis-server /etc/redis/redis.conf
    ports: ["127.0.0.1:6380:6379"]
    volumes:
      - ./data.conf:/etc/redis/redis.conf:ro
      - ./users.acl:/etc/redis/users.acl:ro
      - redis-data:/data                        # AOF và RDB nằm ở đây
    healthcheck: *redis-health
    stop_grace_period: 30s                      # cho Redis kịp ghi xuống đĩa khi tắt

  redis-insight:
    image: redis/redisinsight:3.12
    ports: ["127.0.0.1:5540:5540"]

volumes:
  redis-data:
```

Dùng Valkey thì đổi image thành `valkey/valkey` và lệnh thành `valkey-server`; hai file cấu hình bên dưới giữ nguyên.

```ini
# cache.conf
maxmemory 256mb
# Đầy thì xóa key ít được dùng nhất
maxmemory-policy allkeys-lfu
# Không ghi xuống đĩa
save ""
appendonly no

aclfile /etc/redis/users.acl
# Ghi lại mọi sự kiện chậm hơn 50 ms
latency-monitor-threshold 50
```

```ini
# data.conf
maxmemory 512mb
# Đầy thì TỪ CHỐI GHI, không âm thầm xóa giỏ hàng
maxmemory-policy noeviction
appendonly yes
# Mất tối đa khoảng 1 giây khi sập (bài 13)
appendfsync everysec

aclfile /etc/redis/users.acl
latency-monitor-threshold 50
```

> ⚠️ `redis.conf` **không** cho phép chú thích ở cuối dòng. Viết `maxmemory 256mb  # cache` thì Redis báo lỗi cấu hình và không khởi động. Chú thích phải nằm trên dòng riêng.

```bash
docker compose up -d
redis-cli -u redis://app:app-dev@localhost:6379 ping       # PONG
```

Không cài `redis-cli` trên máy thì chạy qua container: `docker compose exec redis-cache redis-cli …`.

---

## 📚 2. Cấu hình cần nghĩ tới ngay

| Khóa | Mặc định | Vì sao phải nghĩ |
|---|---|---|
| `maxmemory` | **Không giới hạn** | Redis lớn dần tới khi hệ điều hành giết nó. Trong container, luôn đặt thấp hơn giới hạn của container (khoảng 60–75%), vì còn phần phụ trội và lúc ghi đĩa |
| `maxmemory-policy` | `noeviction` | Đúng cho dữ liệu, sai cho cache: cache đầy là mọi lệnh ghi báo lỗi |
| `save`, `appendonly` | RDB bật, AOF tắt | [Bài 13](13-persistence-backup.md) |
| `bind`, `protected-mode` | Chỉ nhận kết nối từ máy này | **Image Docker tắt `protected-mode`**: không mật khẩu, ai tới được cổng là vào được |
| `latency-monitor-threshold` | 0 (tắt) | Bật để `LATENCY DOCTOR` có dữ liệu khi cần |
| `lazyfree-lazy-user-del` | `no` | `yes` làm `DEL` chạy như `UNLINK`: xóa key lớn không chặn server |

Cấu hình đang chạy xem và đổi được không cần khởi động lại: `CONFIG GET maxmemory*`, `CONFIG SET maxmemory 1gb`. Thay đổi kiểu này **mất khi khởi động lại** trừ khi gọi `CONFIG REWRITE`. Nhớ sửa cả file, nếu không sẽ có một buổi sáng khó hiểu.

### Database 0 tới 15?

Redis có 16 "database" đánh số. Đừng dùng chúng để tách môi trường hay tách ứng dụng: chúng chung bộ nhớ, chung chính sách loại bỏ, chung một luồng thực thi, và Redis Cluster chỉ có database 0. Tách bằng **tiền tố key**, và tách hẳn server khi cần chính sách khác nhau.

---

## 📚 3. Tài khoản bằng ACL

```
user default off
user app    on >app-dev    ~* &* +@all -@admin -@dangerous +info
user reader on >reader-dev ~* +@read +@connection +info -keys
user health on >health-dev +ping
```

Đây là nội dung của `users.acl`. Đừng thêm dòng chú thích `#` vào file này: Valkey và Redis trước 8.8 sẽ không khởi động.

Đọc một dòng từ trái sang phải:

| Phần | Nghĩa |
|---|---|
| `on` / `off` | Bật hay tắt tài khoản |
| `>app-dev` | Mật khẩu. Production dùng `#<sha256>` để file không chứa mật khẩu gốc |
| `~*` | Được động vào key nào. `~cart:*` chỉ cho key giỏ hàng |
| `&*` | Kênh Pub/Sub nào |
| `+@all -@dangerous` | Cho mọi lệnh, trừ nhóm nguy hiểm: `KEYS`, `FLUSHALL`, `CONFIG`, `DEBUG`… |

`user default off` là dòng quan trọng nhất: tài khoản mặc định là tài khoản mà mọi kết nối không khai báo tên sẽ dùng.

`+info` được thêm lại vì `INFO` nằm trong nhóm `@dangerous`, mà thư viện client và health check của framework thường cần nó. Khi một thư viện báo `NOPERM`, thông báo ghi rõ lệnh bị chặn; hãy cho phép **đúng lệnh đó** thay vì mở cả nhóm.

```
> ACL WHOAMI
"app"
> KEYS *
(error) NOPERM User app has no permissions to run the 'keys' command
> ACL LOG 5            # những lần bị từ chối gần nhất (chạy bằng tài khoản quản trị)
```

ACL chi tiết theo service, TLS và xoay vòng mật khẩu ở [bài 15](15-performance-operations-security.md).

---

## 📚 4. `redis-cli` hằng ngày

### Xem và tìm

| Muốn | Lệnh |
|---|---|
| Duyệt key theo mẫu, **không chặn server** | `redis-cli --scan --pattern 'cart:*' \| head` |
| Đếm key theo mẫu | `redis-cli --scan --pattern 'cart:*' \| wc -l` |
| Kiểu, TTL, dung lượng của một key | `TYPE k` · `TTL k` · `MEMORY USAGE k` · `OBJECT ENCODING k` |
| Tổng quan | `INFO memory`, `INFO stats`, `INFO keyspace`, `DBSIZE` |
| Ai đang kết nối | `CLIENT LIST` |

`TTL` trả về `-1` nghĩa là key **không bao giờ hết hạn**, `-2` là key không tồn tại. Thấy nhiều `-1` trong Redis cache là dấu hiệu có code quên đặt TTL.

### Tìm vấn đề

| Muốn | Lệnh |
|---|---|
| Key lớn nhất mỗi kiểu | `redis-cli --bigkeys` (theo số phần tử), `--memkeys` (theo byte) |
| Lệnh chậm gần đây | `SLOWLOG GET 10` |
| Độ trễ từ máy này | `redis-cli --latency`, `--latency-history` |
| Thống kê mỗi giây | `redis-cli --stat` |
| Gợi ý chẩn đoán | `LATENCY DOCTOR`, `MEMORY DOCTOR` |

`--bigkeys` và `--memkeys` dùng `SCAN` nên không làm đứng server, nhưng vẫn tạo tải. Trên production thêm `-i 0.1` để nghỉ giữa các lượt, và chạy trên **replica** nếu có.

### Cẩn thận

| Lệnh | Vì sao |
|---|---|
| `MONITOR` | In ra **mọi lệnh** của mọi client: có thể làm giảm thông lượng quá nửa, và lộ dữ liệu. Chỉ dùng vài giây, trên môi trường thử |
| `KEYS`, `FLUSHALL`, `FLUSHDB` | [Bài 1](01-redis-fundamentals.md) |
| `SHUTDOWN NOSAVE` | Tắt mà không ghi xuống đĩa |
| `redis-cli -a matkhau` | Mật khẩu nằm lại trong lịch sử shell. Dùng biến `REDISCLI_AUTH` |

Cẩn thận cả với **cửa sổ terminal**: rất nhiều sự cố bắt đầu bằng một lệnh gõ nhầm chỗ. Đặt màu nền khác cho production, và mặc định đăng nhập bằng tài khoản `reader`.

### Nạp dữ liệu lớn

```bash
# Mỗi dòng một lệnh; --pipe gửi dồn thay vì chờ từng lệnh
python3 -c "
for i in range(1_000_000): print(f'SET bench:{i} value-{i} EX 3600')" \
  | redis-cli -u redis://app:app-dev@localhost:6379 --pipe
```

---

## 📚 5. Redis Insight và benchmark

**Redis Insight** (`http://localhost:5540`) là giao diện chính thức: duyệt key dạng cây theo dấu `:`, sửa giá trị, xem slowlog, phân tích bộ nhớ theo tiền tố. Thêm kết nối bằng tên service trong compose (`redis-cache`, cổng 6379) vì Insight chạy trong container.

**`redis-benchmark`** đi kèm server:

```bash
redis-benchmark -h localhost -p 6379 --user app -a app-dev -t get,set -n 200000 -c 50 -q
redis-benchmark -h localhost -p 6379 --user app -a app-dev -t get,set -n 200000 -c 50 -P 16 -q     # gom 16 lệnh mỗi lượt
```

So hai dòng kết quả là thấy lại bài học ở [bài 1](01-redis-fundamentals.md): gom lệnh tăng thông lượng nhiều lần mà server không thay đổi gì. Đừng mang con số tuyệt đối đi so sánh: kích thước giá trị, mạng và loại lệnh của bạn khác với benchmark.

---

## 💻 6. Kết nối từ ứng dụng

Ba giá trị mặc định đã gây ra sự cố ở đầu bài:

| | Mặc định | Hậu quả | Nên đặt |
|---|---|---|---|
| Lettuce: thời gian chờ lệnh | **60 giây** | Redis chậm là luồng xử lý request bị treo theo | 200 ms – 1 giây |
| StackExchange.Redis: `syncTimeout`, `asyncTimeout` | 5 giây | Như trên, nhẹ hơn | 500 ms – 1 giây |
| StackExchange.Redis: `abortConnect` | `true` | Không nối được Redis lúc khởi động là ứng dụng chết | `false`: tự nối lại ở nền |

Timeout của Redis nên nhỏ hơn hẳn timeout của request. Với cache, chờ 200 ms rồi đi hỏi thẳng database còn tốt hơn chờ 5 giây.

### C#

```csharp
public sealed class RedisOptions
{
    public required string Cache { get; init; }        // "localhost:6379,user=app,password=…"
    public required string Data { get; init; }
}

public static class RedisRegistration
{
    public static IServiceCollection AddBookstoreRedis(this IServiceCollection services, IConfiguration config)
    {
        var o = config.GetSection("Redis").Get<RedisOptions>()
                ?? throw new InvalidOperationException("Thiếu cấu hình Redis");

        // Hai server, hai kết nối, phân biệt bằng khóa DI
        services.AddKeyedSingleton<IConnectionMultiplexer>("cache", (_, _) => Connect(o.Cache, "bookstore-cache"));
        services.AddKeyedSingleton<IConnectionMultiplexer>("data", (_, _) => Connect(o.Data, "bookstore-data"));
        return services;
    }

    private static ConnectionMultiplexer Connect(string connectionString, string clientName)
    {
        var c = ConfigurationOptions.Parse(connectionString);
        c.ClientName = clientName;                      // hiện trong CLIENT LIST: biết ai là ai
        c.AbortOnConnectFail = false;
        c.ConnectTimeout = 2_000;
        c.SyncTimeout = c.AsyncTimeout = 1_000;
        return ConnectionMultiplexer.Connect(c);
    }
}
```

```csharp
public sealed class CartStore([FromKeyedServices("data")] IConnectionMultiplexer redis)
{
    public async Task<long> CountItemsAsync(string customerId) =>
        await redis.GetDatabase().HashLengthAsync($"cart:{customerId}");
}
```

`ConnectionMultiplexer` **dùng chung cho cả ứng dụng**, an toàn khi gọi từ nhiều luồng. Tạo mới cho mỗi request là lỗi phổ biến nhất với thư viện này, và biểu hiện của nó là timeout ngẫu nhiên khi tải cao. Còn `GetDatabase()` thì rẻ, gọi mỗi lần cũng được.

### Java, Spring Boot

```yaml
spring:
  data:
    redis:
      host: localhost
      port: 6379
      username: app
      password: ${REDIS_PASSWORD}
      client-name: bookstore-cache
      connect-timeout: 2s
      timeout: 500ms                    # thời gian chờ mỗi lệnh; mặc định của Lettuce là 60 giây
```

```java
@Service
@RequiredArgsConstructor
public class ViewCounter {
    private final StringRedisTemplate redis;

    public long increment(String bookId) {
        Long n = redis.opsForValue().increment("views:book:" + bookId);
        return n == null ? 0 : n;
    }
}
```

Lettuce dùng một kết nối chung cho mọi luồng, nên **không cần connection pool** trong đa số trường hợp. Pool chỉ có ích với lệnh chặn (`BLPOP`, `XREADGROUP BLOCK`) và transaction. Cấu hình hai Redis trong một ứng dụng Spring, serializer và hành vi khi mất kết nối ở [bài 11](11-spring-data-redis.md); phần tương ứng của .NET ở [bài 12](12-dotnet-stackexchange-redis.md).

> ☕ **Hai thư viện, một ý tưởng:** cả hai ghép nhiều luồng vào một kết nối (multiplexing). Hệ quả chung: một lệnh trả về 50 MB sẽ làm **mọi** lệnh đứng sau nó trên kết nối đó phải chờ.

---

## 🛒 Áp dụng vào bookstore

- `infra/redis/` chứa đúng bốn file ở mục 1. Người mới chạy `docker compose up -d` là có môi trường giống production về **chính sách**, chỉ khác kích thước.
- Tài khoản `app` trong dev cũng bị cấm `KEYS`. Code gọi `KEYS` hỏng ngay trên máy người viết, không phải ở production.
- Quy tắc tường lửa: cổng 6379 chỉ mở trong mạng nội bộ. Máy demo giờ dùng đường hầm SSH.
- Kiểm tra lúc khởi động: ứng dụng đọc `maxmemory-policy` của từng Redis (qua một tài khoản được phép `CONFIG|GET`) và ghi cảnh báo nếu Redis dữ liệu không phải `noeviction`.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| `-p 6379:6379` trên máy có IP công khai | Bị chiếm trong vài giờ | `127.0.0.1:6379:6379`, ACL, tường lửa |
| Không đặt `maxmemory` | Bị hệ điều hành giết | Đặt, thấp hơn giới hạn container |
| `redis:latest` | Dev và production khác bản | Ghim phiên bản |
| Chú thích cuối dòng trong `redis.conf` | Redis không khởi động | Chú thích trên dòng riêng |
| `CONFIG SET` mà quên sửa file | Mất sau khi khởi động lại | Sửa cả file cấu hình |
| Dùng database 1, 2, 3 để tách ứng dụng | Vẫn chung bộ nhớ; không dùng được với Cluster | Tiền tố key, hoặc server riêng |
| Giữ timeout 60 giây của Lettuce | Redis chậm kéo sập ứng dụng | Đặt `timeout` |
| Tạo kết nối mỗi request | Timeout ngẫu nhiên, cạn cổng | Một kết nối dùng chung |
| `MONITOR` trên production | Giảm thông lượng, lộ dữ liệu | `SLOWLOG`, metric |

---

## 💼 Câu hỏi phỏng vấn

**1. Vì sao không nên mở cổng Redis ra Internet?**
<details><summary>Đáp án</summary>

Cấu hình trong image Docker không có mật khẩu và tắt protected-mode, nên ai kết nối được là có toàn quyền: đọc, xóa dữ liệu, và trong nhiều trường hợp chiếm được máy chủ qua việc ghi file cấu hình hoặc nạp mô-đun. Bot quét cổng này liên tục. Chỉ mở trong mạng nội bộ, dùng ACL, TLS và tắt tài khoản mặc định.
</details>

**2. Bạn chọn `maxmemory-policy` thế nào?**
<details><summary>Đáp án</summary>

Redis chỉ làm cache thì `allkeys-lfu` hoặc `allkeys-lru`: đầy thì xóa key ít dùng. Redis giữ dữ liệu không muốn mất thì `noeviction`: đầy thì từ chối ghi để ứng dụng biết. Nếu buộc phải trộn, `volatile-*` chỉ xóa key có TTL, nhưng tách hai server an toàn hơn vì chính sách áp dụng cho cả server.
</details>

**3. Vì sao ứng dụng chỉ nên có một `ConnectionMultiplexer`?**
<details><summary>Đáp án</summary>

Nó ghép nhiều thao tác đồng thời lên một kết nối, tự nối lại, và an toàn đa luồng. Tạo mới tốn thời gian bắt tay, mở thêm socket và luồng nền; tạo mỗi request dẫn tới cạn cổng và timeout dưới tải. Vì vậy đăng ký singleton; chỉ thêm kết nối khi có server khác hoặc cần tách lệnh nặng.
</details>

**4. Tìm key chiếm nhiều bộ nhớ nhất trên production thế nào cho an toàn?**
<details><summary>Đáp án</summary>

Dùng `redis-cli --memkeys` hoặc `--bigkeys` vì chúng đi bằng SCAN, thêm khoảng nghỉ và chạy trên replica nếu có. Có thể phân tích file RDB ngoại tuyến để không ảnh hưởng server. Với một key cụ thể thì dùng `MEMORY USAGE`. Không dùng `KEYS` hay `MONITOR`.
</details>

**5. Redis có 16 database, có nên dùng để tách môi trường không?**
<details><summary>Đáp án</summary>

Không. Chúng dùng chung bộ nhớ, chính sách loại bỏ, luồng thực thi và cấu hình, nên không cô lập được tài nguyên; `FLUSHALL` xóa hết. Redis Cluster chỉ hỗ trợ database 0. Nên tách bằng server riêng cho môi trường và chính sách khác nhau, bằng tiền tố key cho ứng dụng.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Dựng compose ở mục 1. Nạp dữ liệu tới khi mỗi Redis vượt `maxmemory` và so hành vi: bên nào mất key, bên nào báo lỗi? Xem `evicted_keys` trong `INFO stats`.
2. Đăng nhập lần lượt bằng ba tài khoản, thử `KEYS *`, `SET`, `INFO`; xem `ACL LOG`.

**Trung bình**
3. Chạy `redis-benchmark` với `-P` bằng 1, 8, 16, 64 và kích thước giá trị (`-d`) 100 byte và 10 KB. Vẽ bảng và giải thích.
4. Dừng container `redis-cache` khi ứng dụng của bạn đang nhận request. Đo thời gian phản hồi với cấu hình mặc định và với timeout 500 ms.

**Nâng cao**
5. Viết ACL cho bốn service: Order chỉ đọc ghi `cart:*`, Catalog chỉ `book:*`, Analytics chỉ đọc, và một tài khoản quản trị. Chứng minh Catalog không đọc được giỏ hàng.
6. Viết script kiểm tra một Redis bất kỳ và in cảnh báo: thiếu `maxmemory`, tài khoản mặc định còn bật, `protected-mode` tắt, tỉ lệ key không có TTL (lấy mẫu 1.000 key bằng `RANDOMKEY`).

---

## 🔗 Tài liệu tham khảo

- [Redis CLI](https://redis.io/docs/latest/develop/tools/cli/) · [Redis Insight](https://redis.io/docs/latest/develop/tools/insight/) · [Benchmark](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/benchmarks/)
- [Cấu hình mẫu redis.conf](https://redis.io/docs/latest/operate/oss_and_stack/management/config-file/) · [ACL](https://redis.io/docs/latest/operate/oss_and_stack/management/security/acl/) · [Bảo mật](https://redis.io/docs/latest/operate/oss_and_stack/management/security/)
- [Image Docker chính thức](https://hub.docker.com/_/redis)
- [StackExchange.Redis: Configuration](https://seredis.dev/Configuration) · [Spring Boot: Redis](https://docs.spring.io/spring-boot/reference/data/nosql.html#data.nosql.redis)
