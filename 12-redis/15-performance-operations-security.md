# Bài 15: Hiệu năng, giám sát và bảo mật 🔴

> Chuyên đề: Redis · [← Bài trước](14-replication-sentinel-cluster.md) · [Roadmap](ROADMAP.md) · [Bài sau →](16-case-study-bookstore.md)

> **Bối cảnh:** Ba tuần liền, cứ đúng đầu giờ là bookstore khựng lại hơn một giây. Dashboard cho thấy CPU máy chủ Redis 12%, nên không ai nghi Redis. Máy đó có 8 nhân: 12% của 8 nhân là **100% của một nhân**, mà Redis chạy lệnh trên một luồng. `SLOWLOG` trả lời trong mười giây: `KEYS session:*`, 1,2 giây, mỗi giờ một lần. Nhưng ai gọi? Mọi service, mọi script, mọi kỹ sư đều dùng chung tài khoản `app`, và không ai đặt tên kết nối. Mất thêm hai ngày mới lần ra một job báo cáo. Lỗi hiệu năng tìm được trong mười giây; lỗi phân quyền làm nó sống được ba tuần.

## 🎯 Mục tiêu

- Tìm nguyên nhân chậm theo thứ tự, không đoán.
- Dùng `SLOWLOG`, `LATENCY`, `commandstats`, và biết mỗi cái **không** thấy gì.
- Tìm và xử lý key lớn, key nóng.
- Chọn metric và cảnh báo ít mà đủ.
- Khóa Redis lại: ACL theo service, TLS, xoay mật khẩu không ngừng dịch vụ.
- Có runbook để dùng lúc 3 giờ sáng.

## 🧰 Chuẩn bị

- `users.acl` ở [bài 2](02-setup-tools.md), key lớn ở [bài 4](04-keys-ttl-memory.md).
- Lỗi timeout do phía ứng dụng: [bài 12](12-dotnet-stackexchange-redis.md). Kiểm tra nó **trước** khi đổ cho Redis.

---

## 📚 Hiệu năng

### 1. Một luồng nghĩa là gì?

Redis thực thi lệnh lần lượt. Một lệnh chạy 40 ms là 40 ms **mọi người** cùng chờ. Với 50.000 request mỗi giây, đó là 2.000 request xếp hàng.

Hai hệ quả:
- **Nhìn CPU của một nhân**, không nhìn CPU của máy. Nhân chạy Redis gần 100% là đã hết sức, dù máy báo 12%.
- Lệnh chậm **không làm chậm chính nó** bao nhiêu, nó làm chậm người khác. Người kêu và người gây ra thường là hai đội khác nhau.

`io-threads` giúp chia việc đọc ghi **mạng** ra nhiều luồng. Lệnh vẫn chạy trên một luồng, nên nó không cứu được `KEYS`.

### 2. Tìm theo thứ tự

```
1. Chậm ở đâu?     so thời gian phía ứng dụng với redis-cli --latency chạy cạnh server
                   server nhanh, ứng dụng chậm → thread pool, mạng, giá trị lớn (bài 12)
2. Lệnh nào chậm?  SLOWLOG GET 20
3. Không lệnh nào chậm, nhưng CPU một nhân cao?   INFO commandstats
4. Thỉnh thoảng khựng, không có lệnh chậm?        LATENCY DOCTOR
5. Lệch về một node, hay một key?                 HOTKEYS, --memkeys
```

| Công cụ | Cho biết | **Không** thấy |
|---|---|---|
| `SLOWLOG GET 20` | Lệnh vượt ngưỡng (mặc định 10 ms), kèm IP và **tên client** | Thời gian xếp hàng và truyền mạng. 100.000 lệnh nhỏ mỗi giây |
| `INFO commandstats` | Số lần gọi, tổng và trung bình micro giây của từng lệnh | Key nào |
| `LATENCY DOCTOR` | `fork`, ghi đĩa, xóa key hết hạn hàng loạt, `UNLINK` lớn | Bất cứ gì, nếu chưa đặt `latency-monitor-threshold` |
| `LATENCY HISTOGRAM get` | Phân bố thời gian của một lệnh (7.0+) | Thời gian xếp hàng |
| `redis-cli --latency` | Độ trễ khứ hồi thật từ chỗ bạn đứng | Nguyên nhân |

Ngưỡng 10 ms của `SLOWLOG` khá rộng: hạ xuống 1–5 ms và tăng `slowlog-max-len` lên 1.000. Slowlog **ghi cả tham số**, nên có thể chứa dữ liệu khách: đừng chép nguyên vào ticket.

Đọc `commandstats` theo **tổng** `usec`, không theo trung bình:

```
cmdstat_hgetall:calls=48211,usec=96422000,usec_per_call=2000.00        tổng 96 giây   ← thủ phạm
cmdstat_get:calls=91000000,usec=91000000,usec_per_call=1.00            tổng 91 giây
cmdstat_keys:calls=2,usec=2400000,usec_per_call=1200000.00             tổng 2,4 giây, nhưng mỗi lần chặn 1,2 giây
```

### 3. Các thủ phạm quen mặt

| Thủ phạm | Thay bằng |
|---|---|
| `KEYS` | `SCAN`, hoặc tự giữ một set làm chỉ mục |
| `HGETALL`, `SMEMBERS`, `LRANGE 0 -1` trên tập lớn | `HSCAN`, `HMGET` vài field, phân trang |
| `DEL` key lớn | `UNLINK`; đặt `lazyfree-lazy-user-del yes` để `DEL` cũng chạy ở nền |
| Script Lua lặp nghìn lần | Chia nhỏ ([bài 6](06-pipeline-transaction-lua.md)) |
| Hàng triệu key hết hạn cùng một giây | Thêm độ lệch TTL ([bài 5](05-caching-patterns.md)) |
| Nhiều lệnh nhỏ, mỗi lệnh một vòng mạng | Pipeline |
| Mở kết nối cho mỗi request | Dùng lại kết nối |

### 4. Key nóng

Một key chiếm phần lớn lượt gọi. Redis 8.6 có công cụ riêng:

```
> HOTKEYS START METRICS 2 CPU NET COUNT 10 DURATION 30 SAMPLE 10
OK
> HOTKEYS GET                 key tốn CPU nhất, key tốn băng thông nhất
```

Bản cũ hơn hoặc Valkey: `redis-cli --hotkeys`, chỉ chạy khi chính sách loại bỏ là một loại LFU.

| Key nóng là | Xử lý |
|---|---|
| Dữ liệu đọc (trang một cuốn sách) | L1 trong bộ nhớ ứng dụng vài giây: 50.000 lượt còn vài chục |
| Bộ đếm (lượt xem) | Gộp trong ứng dụng, đẩy lên mỗi giây; hoặc chia thành 10 key rồi cộng |
| Tồn kho flash sale | Chặn bớt trước khi tới Redis: hàng đợi, giới hạn request ([bài 7](07-counters-rate-limiting.md)) |

### 5. Đo trước khi tin

```bash
redis-benchmark -t get,set -n 200000 -c 50 -d 1024          # giá trị 1 KB, 50 kết nối
```

Đừng dùng `-P 16` (pipeline) rồi báo "Redis chạy được một triệu lệnh mỗi giây", nếu ứng dụng của bạn không pipeline. Và **không** chạy trên production.

---

## 📚 Giám sát

### 6. Ít metric, nhưng đúng

| Câu hỏi | Metric | Báo động khi |
|---|---|---|
| Còn sống không? | `redis_up` | 0 trong 1 phút |
| Sắp đầy chưa? | bộ nhớ dùng / `maxmemory` | Server **dữ liệu** trên 80%. Cache đầy là bình thường |
| Cache có ích không? | tỉ lệ trúng | Giảm đột ngột so với tuần trước |
| Có đang vứt dữ liệu không? | số key bị loại bỏ | Server dữ liệu: **bất kỳ**. Cache: tăng vọt |
| Một luồng còn sức không? | CPU của tiến trình Redis, tính theo **một nhân** | Trên 80% trong 10 phút |
| Còn chỗ kết nối không? | số client / `maxclients`; số bị từ chối | Bị từ chối lớn hơn 0 |
| Có bản sao, có ghi đĩa không? | số replica; trạng thái AOF ([bài 13](13-persistence-backup.md)) | Thiếu replica 5 phút; AOF lỗi |
| Khách có thấy chậm không? | P99 đo **ở ứng dụng** | Theo SLO |

Dòng cuối quan trọng nhất. Metric của server chỉ giải thích *vì sao*; chỉ có ứng dụng biết *có chuyện hay không*.

```yaml
# redis-alerts.yaml, dùng metric của redis_exporter
groups:
  - name: redis
    rules:
      - alert: RedisDown
        expr: redis_up == 0
        for: 1m
        labels: { severity: page }
      - alert: RedisDataAlmostFull
        expr: redis_memory_used_bytes{role_name="data"} / redis_memory_max_bytes{role_name="data"} > 0.8
        for: 10m
        labels: { severity: page }
        annotations:
          summary: "Redis dữ liệu trên 80%: sắp từ chối ghi. Xem mục Bộ nhớ đầy trong runbook"
      - alert: RedisDataEvicting
        expr: increase(redis_evicted_keys_total{role_name="data"}[5m]) > 0
        labels: { severity: page }
        annotations:
          summary: "Redis dữ liệu đang XÓA key: maxmemory-policy bị đổi?"
      - alert: RedisSingleCoreSaturated
        expr: rate(redis_cpu_user_seconds_total[5m]) + rate(redis_cpu_sys_seconds_total[5m]) > 0.8
        for: 10m
        labels: { severity: ticket }
      - alert: RedisRejectingConnections
        expr: increase(redis_rejected_connections_total[5m]) > 0
        labels: { severity: page }
      - alert: RedisReplicaMissing
        expr: redis_connected_slaves{role_name="data"} < 2 and on (instance) redis_instance_info{role="master"}
        for: 5m
        labels: { severity: ticket }
```

`on (instance)` là bắt buộc: hai metric có bộ nhãn khác nhau, thiếu nó thì `and` không khớp gì và cảnh báo **không bao giờ kêu**. Hãy làm mỗi cảnh báo kêu thật một lần trước khi tin nó.

`role_name` là nhãn bạn tự gắn trong cấu hình thu thập của Prometheus, để phân biệt hai server. Mỗi cảnh báo mức `page` phải có việc cụ thể để làm; không có thì nó là biểu đồ, không phải cảnh báo.

---

## 📚 Bảo mật

### 7. Bốn lớp

1. **Mạng.** Redis không bao giờ ra Internet. Chỉ nghe trên mạng nội bộ, tường lửa chỉ cho các service cần. Redis mở ra ngoài bị tìm thấy và chiếm trong vài giờ, thường để đào tiền ảo.
2. **Tài khoản.** Mỗi service một tài khoản, `default` tắt.
3. **Mã hóa đường truyền.** TLS, vì mật khẩu và giỏ hàng đi qua mạng ở dạng chữ thường.
4. **Dữ liệu bên trong.** Đừng cất số thẻ, mật khẩu, khóa bí mật chưa mã hóa. Dump, slowlog, `MONITOR` đều để lộ giá trị.

### 8. Một service, một tài khoản

```
user default off
user order on #<sha256> resetkeys ~cart:* ~stock:* ~bought:* ~holds:* ~rl:* ~lock:* ~fence:* resetchannels &order:* +@all -@admin -@dangerous +info
user web on #<sha256> resetkeys %R~rank:* %R~catalog:* resetchannels +@read +@connection -@dangerous +info
user reader on #<sha256> resetkeys ~* resetchannels +@read +@connection -@dangerous +info +memory|usage +slowlog|get +latency
user exporter on #<sha256> resetkeys resetchannels -@all +ping +info +client|setname +slowlog|len +slowlog|get +latency|latest +config|get
```

| Tài khoản | Được làm gì |
|---|---|
| `order` | Đọc ghi key của mình, không lệnh nguy hiểm |
| `web` | Chỉ **đọc** bảng xếp hạng và trang sách (`%R~`, từ 7.0) |
| `reader` | Kỹ sư tra cứu |
| `exporter` | Giám sát, không đọc được giá trị của key nào |

- File này **không nên có dòng chú thích**: Valkey và Redis trước 8.8 báo lỗi và không khởi động, còn `ACL SAVE` thì ghi đè mất chúng. Ghi chú để ở nơi khác.
- Quy tắc áp dụng **từ trái sang phải**: `-@all +get` cho phép `GET`; `+get -@all` thì không.
- `-@dangerous` chặn `KEYS`, `FLUSHALL`, `CONFIG`, `MONITOR`. `SORT` và `INFO` cũng nằm trong nhóm này: cần thì mở lại từng lệnh.
- Dòng `order` cũng ghi lại **ai sở hữu key nào**. Service khác muốn dùng `cart:*` thì phải sửa file này, và có người duyệt.
- Thử quyền mà không chạy lệnh thật (7.0+): `ACL DRYRUN web SET rank:sales 1`.
- `ACL LOG` ghi mọi lần bị từ chối: vừa là cách tìm quyền còn thiếu, vừa là chuông báo xâm nhập.

`rename-command` là cách cũ. Nó áp dụng cho mọi người như nhau, và làm hỏng công cụ như Sentinel. Dùng ACL.

### 9. Xoay mật khẩu không ngừng dịch vụ

Một tài khoản có thể có **nhiều mật khẩu cùng lúc**:

```
1. ACL SETUSER order >mật-khẩu-mới        cả hai cùng dùng được
2. Đổi secret, deploy các pod              pod cũ dùng cái cũ, pod mới dùng cái mới
3. ACL SETUSER order <mật-khẩu-cũ         gỡ cái cũ
4. CLIENT KILL USER order                 gỡ mật khẩu KHÔNG ngắt kết nối đang mở
5. Ghi thay đổi vào users.acl             ACL SAVE, hoặc sửa file trong Git
```

Bước 4 hay bị quên: nếu xoay vì mật khẩu bị lộ, kẻ đã kết nối vẫn ở đó. Bước 5 quên thì lần khởi động sau mật khẩu cũ sống lại. Với Sentinel hoặc Cluster, ACL **không** được sao chép: làm trên mọi node.

### 10. TLS

```ini
# Tắt cổng thường, chỉ còn TLS
port 0
tls-port 6379
tls-cert-file /tls/redis.crt
tls-key-file /tls/redis.key
tls-ca-cert-file /tls/ca.crt
# Mặc định BẮT client có chứng chỉ. "no": chỉ dùng mật khẩu
tls-auth-clients no
tls-replication yes
```

Chứng chỉ hết hạn là một sự cố có ngày giờ biết trước: đặt cảnh báo trước 30 ngày.

---

## 💻 Code

### Kết nối có TLS và tài khoản riêng

**C#**

```csharp
public static ConfigurationOptions RedisOptions(IConfiguration config, string pod) => new()
{
    EndPoints = { config["Redis:Host"]! },                                 // redis-data.internal:6379
    User = "order",
    Password = config["Redis:Password"],                                   // từ kho bí mật, không nằm trong Git
    Ssl = true,
    SslHost = config["Redis:Host"]!.Split(':')[0],                         // tên phải khớp chứng chỉ
    ClientName = $"order@{pod}",                                           // hiện trong SLOWLOG và CLIENT LIST
    AbortOnConnectFail = false,
};
```

**Java**

```yaml
spring:
  data:
    redis:
      host: redis-data.internal
      port: 6379
      username: order
      password: ${REDIS_PASSWORD}
      client-name: order@${HOSTNAME:local}
      ssl:
        enabled: true
        bundle: redis-ca            # CA nội bộ, khai báo ở spring.ssl.bundle
```

Đừng tắt kiểm tra chứng chỉ để "cho chạy đã": TLS không kiểm tra thì chỉ chống được người nghe lén, không chống được kẻ đứng giữa.

`ClientName` là một dòng, và là thứ biến hai ngày truy tìm ở đầu bài thành mười giây.

### Chặn key lớn từ lúc ghi

Tìm key lớn bằng công cụ là phát hiện muộn. Lúc ghi, ứng dụng biết chính xác kích thước.

**C#**

```csharp
public sealed class SizeGuard(ILogger<SizeGuard> log, int warnBytes = 100_000, int maxBytes = 1_000_000)
{
    private static readonly Meter Meter = new("Bookstore.Redis");
    private static readonly Histogram<int> Sizes = Meter.CreateHistogram<int>("redis.value.size", "By");

    /// false: quá lớn, đừng ghi vào cache
    public bool Allows(string key, byte[] value)
    {
        var kind = Kind(key);
        Sizes.Record(value.Length, new KeyValuePair<string, object?>("kind", kind));   // nhãn là LOẠI key, không phải key
        if (value.Length > warnBytes) log.LogWarning("Giá trị lớn: loại {Kind}, {Bytes} byte", kind, value.Length);
        return value.Length <= maxBytes;
    }

    /// catalog:v3:book:42 → catalog:v3:book:*     cart:{an} → cart:*
    public static string Kind(string key) =>
        Regex.Replace(Regex.Replace(key, @"\{[^}]*\}", "*"), @"(?<=:)(\d[\d-]*|[0-9a-fA-F-]{32,36})(?=:|$)", "*");
}
```

**Java**

```java
public final class SizeGuard {
    private static final Logger log = LoggerFactory.getLogger(SizeGuard.class);
    private static final Pattern TAG = Pattern.compile("\\{[^}]*}");
    private static final Pattern ID = Pattern.compile("(?<=:)(\\d[\\d-]*|[0-9a-fA-F-]{32,36})(?=:|$)");
    private final MeterRegistry metrics;
    private final int warnBytes, maxBytes;

    public SizeGuard(MeterRegistry metrics, int warnBytes, int maxBytes) {
        this.metrics = metrics; this.warnBytes = warnBytes; this.maxBytes = maxBytes;
    }

    /** false: quá lớn, đừng ghi vào cache */
    public boolean allows(String key, byte[] value) {
        var kind = kind(key);
        DistributionSummary.builder("redis.value.size").baseUnit("bytes").tag("kind", kind).register(metrics).record(value.length);
        if (value.length > warnBytes) log.warn("Giá trị lớn: loại {}, {} byte", kind, value.length);
        return value.length <= maxBytes;
    }

    /** catalog:v3:book:42 → catalog:v3:book:*     cart:{an} → cart:* */
    public static String kind(String key) {
        return ID.matcher(TAG.matcher(key).replaceAll("*")).replaceAll("*");
    }
}
```

Dùng **loại** key làm nhãn, không dùng cả key: mỗi giá trị nhãn là một chuỗi thời gian mới, và một triệu key sẽ làm sập Prometheus trước khi làm sập Redis.

### Chụp hiện trường

Khi có sự cố, phản xạ đầu tiên là khởi động lại, và mọi bằng chứng biến mất. Chạy cái này trước, mất vài giây:

```bash
#!/usr/bin/env bash
# redis-triage.sh: chỉ đọc, an toàn trên production
set -uo pipefail                                    # KHÔNG có -e: một lệnh lỗi thì vẫn lấy phần còn lại
: "${REDIS_URL:?}"
out="redis-triage-$(date -u +%Y%m%dT%H%M%SZ)"; mkdir -p "$out"
r() { timeout 5 redis-cli --no-auth-warning -u "$REDIS_URL" "$@"; }

r INFO everything      > "$out/info-1.txt"
r SLOWLOG GET 128      > "$out/slowlog.txt"         # có thể chứa dữ liệu khách
r LATENCY LATEST       > "$out/latency.txt"
r CLIENT LIST          > "$out/clients.txt"
r MEMORY STATS         > "$out/memory.txt"
sleep "${INTERVAL:-5}"
r INFO everything      > "$out/info-2.txt"          # lần hai: để tính tốc độ mỗi giây

echo "Client theo tên (nhiều nhất trước):"
grep -o ' name=[^ ]*' "$out/clients.txt" | sort | uniq -c | sort -rn | head
echo "Đã lưu vào $out"
```

Tài khoản chạy nó cần thêm `+client|list +memory|stats`.

---

## 📋 Runbook

| Triệu chứng | Kiểm tra | Làm ngay | Sửa hẳn |
|---|---|---|---|
| **Mọi thứ chậm** | `SLOWLOG GET 20`, CPU một nhân | `CLIENT KILL ID …` người đang gọi lệnh nặng; thu quyền lệnh đó | ACL, đổi lệnh |
| Lệnh chạy mãi: `BUSY` | Script Lua lặp | `SCRIPT KILL`. Script đã ghi thì không giết được: phải `SHUTDOWN NOSAVE`, mất dữ liệu từ lần ghi đĩa cuối | Giới hạn vòng lặp |
| **Bộ nhớ đầy** (`OOM command not allowed`) | `INFO memory`, `--memkeys` | Tăng `maxmemory` nếu máy còn chỗ | TTL cho key thiếu TTL ([bài 4](04-keys-ttl-memory.md)) |
| Bộ nhớ đầy mà dữ liệu nhỏ | `CLIENT LIST`: `omem`, `qbuf` lớn | Ngắt client đọc chậm | `maxmemory-clients 5%` |
| `max number of clients` | `CLIENT LIST` đếm theo tên | Sửa pod đang rò kết nối | Dùng lại kết nối |
| `MISCONF` | Đĩa đầy | Giải phóng đĩa | Cảnh báo dung lượng ([bài 13](13-persistence-backup.md)) |
| Tỉ lệ trúng rơi thẳng | Vừa deploy? `flushall` trong `commandstats`? | Giới hạn tải vào database | Phiên bản key ([bài 5](05-caching-patterns.md)) |
| `NOPERM` sau deploy | `ACL LOG` | Mở **đúng** lệnh thiếu | Test ACL trên CI |

**Đừng làm lúc hoảng:** `FLUSHALL` để "làm sạch", `MONITOR` khi CPU đã đầy, `KEYS *` để "xem có gì", khởi động lại trước khi chụp hiện trường.

### Nâng cấp

1. Đọc release notes của mọi phiên bản ở giữa. Bản vá bảo mật thì trong vài ngày, không phải trong quý.
2. Chạy test với phiên bản mới trên CI.
3. Sao lưu. **RDB của bản mới không nạp được vào bản cũ**: quay lại nghĩa là khôi phục.
4. Nâng replica trước, chờ đồng bộ xong, chuyển master có kế hoạch ([bài 14](14-replication-sentinel-cluster.md)), rồi nâng master cũ.
5. Theo dõi P99 ở ứng dụng qua ít nhất một giờ cao điểm.

---

## 🛒 Áp dụng vào bookstore

| Trước | Sau |
|---|---|
| Một tài khoản `app` cho tất cả | Mỗi service một tài khoản, chỉ thấy key của mình |
| `KEYS session:*` mỗi giờ từ job báo cáo | `NOPERM`; job chuyển sang đếm bằng sorted set theo thời gian |
| Biểu đồ CPU theo máy | CPU theo một nhân, đặt cạnh P99 của ứng dụng |
| Không biết ai đang gọi | `ClientName` = service và pod |
| Key lớn phát hiện khi đã có sự cố | `SizeGuard` ghi kích thước theo loại key |

Đưa `users.acl` vào Git, và test nó như code: CI chạy Redis với file thật, rồi khẳng định `order` làm được việc của nó còn `web` thì **không** ghi được vào `rank:*`.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Nhìn CPU của cả máy | Bỏ sót một nhân đã đầy | CPU của tiến trình, so với 1 nhân |
| Slowlog trống nên "Redis ổn" | Bỏ qua lệnh nhỏ gọi quá nhiều | `commandstats` theo tổng thời gian |
| `latency-monitor-threshold 0` | `LATENCY` không ghi gì | Đặt 50–100 |
| Báo động khi cache đầy 90% | Kêu suốt ngày, rồi bị tắt tiếng | Chỉ với server dữ liệu; cache thì theo dõi tỉ lệ trúng |
| Tài khoản dùng chung | Không biết ai gây ra, không thu quyền được | Mỗi service một tài khoản |
| `+get -@all` | Sai thứ tự, không có quyền gì | `-@all` trước, rồi mở dần |
| Xoay mật khẩu xong là xong | Kết nối cũ vẫn sống | `CLIENT KILL USER` |
| Đặt cả key làm nhãn metric | Prometheus sập | Loại key |

---

## 💼 Câu hỏi phỏng vấn

**1. Redis chậm. Bạn điều tra thế nào?**
<details><summary>Đáp án</summary>

Trước hết xác định chậm ở server hay ở client, bằng cách so độ trễ đo tại ứng dụng với độ trễ đo cạnh server. Nếu ở server: SLOWLOG tìm lệnh nặng, commandstats tìm lệnh chiếm nhiều tổng thời gian, LATENCY tìm fork, ghi đĩa và hết hạn hàng loạt, rồi tới key nóng và key lớn. Nếu ở client: thread pool, giá trị lớn, mạng.
</details>

**2. CPU máy chủ 12% mà Redis đã quá tải. Có thể không?**
<details><summary>Đáp án</summary>

Có. Lệnh chạy trên một luồng, nên trên máy 8 nhân, một nhân đầy chỉ là 12,5%. Phải theo dõi CPU của tiến trình Redis so với một nhân. Tăng số nhân không giúp; cần giảm lệnh nặng, gộp lệnh, đọc từ replica hoặc chia Cluster. `io-threads` giúp nếu phần lớn chi phí là mạng.
</details>

**3. SLOWLOG không thấy lệnh nào chậm nhưng client vẫn chậm. Vì sao?**
<details><summary>Đáp án</summary>

SLOWLOG chỉ đo thời gian thực thi, không gồm thời gian chờ trong hàng và truyền mạng. Nguyên nhân có thể là rất nhiều lệnh nhỏ, trả lời lớn chiếm băng thông, fork hoặc đĩa làm khựng, ngưỡng slowlog quá cao, hoặc vấn đề ở client như cạn thread pool.
</details>

**4. Thiết kế ACL cho nhiều service dùng chung một Redis?**
<details><summary>Đáp án</summary>

Tắt tài khoản default. Mỗi service một tài khoản, giới hạn theo tiền tố key và kênh, bỏ nhóm admin và dangerous rồi mở lại từng lệnh cần. Dùng quyền chỉ đọc theo key cho service chỉ đọc. Tài khoản giám sát không đọc được giá trị. Lưu file ACL trong Git, test trên CI, theo dõi ACL LOG.
</details>

**5. Xoay mật khẩu Redis mà không ngừng dịch vụ?**
<details><summary>Đáp án</summary>

Thêm mật khẩu mới song song với mật khẩu cũ, triển khai ứng dụng dùng mật khẩu mới, xóa mật khẩu cũ, rồi ngắt các kết nối đang mở của tài khoản đó vì việc xóa mật khẩu không ngắt chúng. Lưu thay đổi vào file ACL và làm trên mọi node vì ACL không được sao chép.
</details>

**6. Khi nào nên báo động về bộ nhớ Redis?**
<details><summary>Đáp án</summary>

Tùy vai trò. Cache có maxmemory và chính sách loại bỏ thì luôn gần đầy, nên theo dõi tỉ lệ trúng và tốc độ loại bỏ. Server dữ liệu dùng noeviction sẽ từ chối ghi khi đầy, nên báo động sớm khoảng 80%. Cả hai cần theo dõi bộ nhớ thực của tiến trình so với giới hạn của container.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Tạo 1 triệu key, chạy `KEYS *` trong lúc `redis-cli --latency` đang chạy ở cửa sổ khác. Tìm nó trong `SLOWLOG`.
2. Viết `users.acl` cho hai service, dùng `ACL DRYRUN` chứng minh service này không đọc được key của service kia.

**Trung bình**
3. Dựng Prometheus, Grafana và `redis_exporter`. Tạo bốn sự cố (đầy bộ nhớ, lệnh nặng, rò kết nối, mất replica) và kiểm tra mỗi cảnh báo có kêu đúng.
4. Xoay mật khẩu trong khi có tải liên tục, không để một request nào lỗi.

**Nâng cao**
5. Tạo một key nóng 30.000 lượt đọc mỗi giây. Tìm nó bằng `HOTKEYS`, thêm L1, và đo lại CPU của Redis.
6. Nhờ một người gây sự cố bí mật trên staging. Chỉ dùng runbook ở trên, tìm nguyên nhân trong 15 phút. Sửa runbook ở những chỗ bạn bị kẹt.

---

## 🔗 Tài liệu tham khảo

- [Diagnosing latency issues](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/latency/) · [`SLOWLOG GET`](https://redis.io/docs/latest/commands/slowlog-get/) · [`HOTKEYS START`](https://redis.io/docs/latest/commands/hotkeys-start/)
- [Security](https://redis.io/docs/latest/operate/oss_and_stack/management/security/) · [ACL](https://redis.io/docs/latest/operate/oss_and_stack/management/security/acl/) · [TLS](https://redis.io/docs/latest/operate/oss_and_stack/management/security/encryption/)
- [redis_exporter](https://github.com/oliver006/redis_exporter) · [Valkey: ACL](https://valkey.io/topics/acl/)
- Liên quan trong repo: [Bài 2: Cài đặt và công cụ](02-setup-tools.md) · [Bài 12: StackExchange.Redis](12-dotnet-stackexchange-redis.md) · [CI/CD bài 9: Môi trường và triển khai](../11-ci-cd/09-environments-deployment.md)
