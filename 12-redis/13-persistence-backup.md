# Bài 13: Persistence và sao lưu ⭐

> Chuyên đề: Redis · [← Bài trước](12-dotnet-stackexchange-redis.md) · [Roadmap](ROADMAP.md) · [Bài sau →](14-replication-sentinel-cluster.md)

> **Bối cảnh:** Redis dữ liệu của bookstore ban đầu chỉ dùng RDB. Đọc thấy AOF an toàn hơn, một bạn sửa `appendonly no` thành `yes` trong file cấu hình rồi khởi động lại lúc 14h. Redis lên bình thường, xanh hết, và **trống rỗng**: khi AOF bật, Redis chỉ đọc AOF, mà AOF thì chưa có. 41.000 giỏ hàng biến mất trong ba giây. "Không sao, có bản sao lưu mỗi đêm." Bản mới nhất có ngày cách đây ba tháng: ổ đĩa sao lưu đầy từ hồi đó, cron vẫn chạy, lỗi được ghi vào một file không ai đọc. Không có gì hỏng ở Redis hôm ấy. Mọi thứ đều chạy đúng như tài liệu viết.

## 🎯 Mục tiêu

- Hiểu RDB và AOF ghi gì, khi nào, và **mất bao nhiêu** trong từng kiểu sự cố.
- Bật AOF trên server đang chạy mà không mất dữ liệu.
- Biết `fork` tốn gì, và vì sao Redis có thể từ chối ghi khi đĩa đầy.
- Sao lưu tự động, và **khôi phục thử** định kỳ.
- Dựng lại dữ liệu từ PostgreSQL khi Redis quay về quá khứ.

## 🧰 Chuẩn bị

- Hai Redis ở [bài 2](02-setup-tools.md): `redis-cache` (6379, không ghi đĩa) và `redis-data` (6380, AOF).
- Script giữ hàng ở [bài 6](06-pipeline-transaction-lua.md).

---

## 📚 Lý thuyết

### 1. Hai cách ghi xuống đĩa

```
RDB: chụp ảnh toàn bộ, thỉnh thoảng
  ──●───────────────●───────────────●──────✗        mất mọi thứ từ ảnh cuối tới ✗
   ảnh             ảnh             ảnh    sập

AOF: ghi lại từng lệnh, đưa xuống đĩa mỗi giây
  ──┬┬┬┬┬┬┬┬┬┬┬┬┬┬┬┬┬┬┬┬┬┬┬┬┬┬┬┬┬┬┬┬┬┬┬┬┬┬✗        mất khoảng 1 giây cuối
```

| | RDB | AOF |
|---|---|---|
| File | `dump.rdb`, một file gọn | Thư mục `appendonlydir/`: file nền, file bổ sung, manifest |
| Nạp lại khi khởi động | Nhanh | Chậm hơn, nhất là khi phần bổ sung dài |
| Hợp với | Sao lưu, sao chép | Không muốn mất dữ liệu |
| Mặc định | **Bật** | **Tắt** |

Lịch RDB mặc định `save 3600 1 300 100 60 10000`: chụp khi có 1 thay đổi trong một giờ, **hoặc** 100 trong 5 phút, **hoặc** 10.000 trong một phút. Server ít ghi có thể mất tới một giờ dữ liệu.

AOF lớn dần, nên Redis định kỳ viết lại nó thành một file nền gọn (`auto-aof-rewrite-percentage 100`: khi lớn gấp đôi lần trước). File nền có định dạng RDB.

**Khi bật cả hai, lúc khởi động Redis đọc AOF** và bỏ qua `dump.rdb`, vì AOF đầy đủ hơn. Đây chính là chi tiết đã làm mất 41.000 giỏ hàng.

### 2. Mất bao nhiêu?

Câu trả lời tùy vào **cái gì** chết:

| Sự cố | Chỉ RDB | AOF `everysec` | AOF `always` |
|---|---|---|---|
| Tắt đúng cách (`SIGTERM`) | 0 | 0 | 0 |
| Tiến trình Redis chết (`kill -9`, OOM) | Từ ảnh cuối | Gần như 0 | 0 |
| Máy mất điện, kernel panic | Từ ảnh cuối | Khoảng 1 giây | Gần như 0 |
| Hỏng ổ đĩa, xóa nhầm volume | **Tất cả** | **Tất cả** | **Tất cả** |
| `FLUSHALL`, code xóa nhầm | Tới ảnh cuối, nếu chưa bị ghi đè | **Tất cả**: lệnh xóa cũng được ghi | **Tất cả** |

- Dòng 2 và 3 khác nhau vì AOF ghi hai bước: `write` đưa dữ liệu cho hệ điều hành, `fsync` ép xuống đĩa. Tiến trình chết thì hệ điều hành vẫn giữ và vẫn ghi nốt. Vì vậy **thử `kill -9` không chứng minh được gì** về mất điện.
- "1 giây" là lúc đĩa khỏe. Đĩa chậm thì `fsync` bị trễ, `aof_delayed_fsync` tăng, và con số lớn hơn.
- Hai dòng cuối: persistence **không phải sao lưu**. Nó cứu bạn khỏi việc khởi động lại, không cứu khỏi con người.

Cần chắc chắn cho **một** thao tác thì có `WAITAOF 1 0 1000` (7.2+): chờ tới khi các lệnh ghi trước đó *của kết nối này* đã xuống đĩa. Với `everysec` nó có thể chờ gần một giây, nên đừng gọi trên kết nối dùng chung của StackExchange.Redis hay Lettuce. Và nếu mất một thao tác là không chấp nhận được, chỗ của nó là PostgreSQL.

### 3. `fork` và bộ nhớ

Để chụp ảnh trong khi vẫn phục vụ, Redis `fork` một tiến trình con. Hai tiến trình dùng chung bộ nhớ; trang nào bị tiến trình cha sửa thì mới được chép riêng (copy-on-write).

| Chi phí | Đo bằng | Xử lý |
|---|---|---|
| Redis **đứng hình** trong lúc `fork`, lâu hơn khi dữ liệu lớn | `latest_fork_usec` | Giữ mỗi instance vừa phải (dưới khoảng 10–20 GB) |
| Bộ nhớ thêm, xấu nhất gần gấp đôi khi ghi nhiều | `rdb_last_cow_size`, `aof_last_cow_size` | Chừa chỗ: `maxmemory` khoảng 60–75% giới hạn container |
| `fork` thất bại: "Can't save in background" | Log | `vm.overcommit_memory = 1` trên máy chủ |
| Copy-on-write chép 2 MB thay vì 4 KB | Log cảnh báo lúc khởi động | Tắt Transparent Huge Pages |

Hai thiết lập cuối thuộc về **máy chủ**, đặt trong container không có tác dụng.

### 4. Đĩa đầy thì Redis từ chối ghi

```
(error) MISCONF Redis is configured to save RDB snapshots, but it's currently unable to persist to disk.
```

Lần chụp gần nhất thất bại thì Redis **chặn mọi lệnh ghi** (`stop-writes-on-bgsave-error yes`). AOF không ghi được cũng vậy. Với Redis dữ liệu, đó là điều đúng: thà báo lỗi còn hơn hứa suông.

Với Redis **cache**, đó là một sự cố vô nghĩa: cache ngừng nhận dữ liệu mới vì không ghi được một file không ai cần. Vì vậy cache phải có `save ""`. Nhớ rằng RDB **bật sẵn** nếu bạn không nói gì.

### 5. Bật AOF trên server đang chạy

```bash
redis-cli CONFIG SET appendonly yes          # Redis viết AOF từ dữ liệu ĐANG CÓ trong bộ nhớ
redis-cli INFO persistence | grep -E 'aof_rewrite_in_progress|aof_rewrite_scheduled|aof_last_bgrewrite_status'
                                             # chờ 0, 0, ok
redis-cli CONFIG REWRITE                     # hoặc sửa file cấu hình cho khớp
```

Quên bước cuối thì lần khởi động sau quay về cấu hình cũ. Với `redis.conf` gắn chỉ đọc như ở bài 2, `CONFIG REWRITE` sẽ lỗi: sửa file trong Git và deploy, **sau** khi hai bước đầu đã xong.

---

## 📚 Sao lưu

### 6. Lấy bản sao lưu

| Cách | Khi nào | Lưu ý |
|---|---|---|
| Chép `dump.rdb` | Có RDB | An toàn lúc nào cũng được: Redis ghi ra file tạm rồi đổi tên |
| `redis-cli --rdb file` | Lấy từ xa, không cần vào ổ đĩa của server | Giả làm bản sao; server phải `fork` một lần |
| Chép `appendonlydir/` | Chỉ có AOF | Phải **tắt viết lại AOF** trong lúc chép, nếu không bản sao có thể hỏng |
| `BACKUP START` … `SEAL` | Redis 8.10+ | Làm hộ dòng trên, không dừng ghi. Valkey và nhiều dịch vụ cloud không có |
| Snapshot của cloud | Redis được quản lý | Kiểm tra lịch và thời gian giữ: có nơi mặc định là **tắt** |

```
> BACKUP START        chụp phần nền, tiếp tục gom phần ghi thêm
> BACKUP STATUS       chờ tới "incrementing"
> BACKUP SEAL         chốt: bản sao lưu đúng tại thời điểm NÀY, không phải lúc START
> BACKUP LIST         đường dẫn các file cần chép đi
> BACKUP CLEANUP      chép xong mới gọi. Quên thì file nằm lại, đĩa đầy dần
```

Ba quy tắc cho bản sao lưu:
1. **Nằm ở nơi khác**: khác máy, khác tài khoản cloud càng tốt. Cùng ổ đĩa thì chỉ là file thừa.
2. **Mã hóa, và có hạn xóa.** Nó chứa giỏ hàng, phiên đăng nhập, dữ liệu khách.
3. **Báo khi không chạy**, chứ không chỉ khi lỗi. Cron chết thì không gửi được email báo lỗi. Dùng heartbeat: dịch vụ bên ngoài báo động khi **không** nhận được tín hiệu.

### 7. Khôi phục

> Bản sao lưu chưa từng khôi phục thử chỉ là một niềm tin.

| Bẫy | Kết quả |
|---|---|
| Đặt `dump.rdb` vào server có `appendonly yes` | Bị bỏ qua. Redis đọc AOF, hoặc lên trống |
| Chép file khi Redis **đang chạy**, rồi khởi động lại | Lúc tắt, Redis ghi đè file của bạn bằng dữ liệu hiện tại |
| Phiên bản khôi phục **cũ hơn** phiên bản sao lưu | Không đọc được RDB mới. Quay lại bản cũ sau khi nâng cấp cũng vậy |
| Key đã hết hạn so với giờ hiện tại | Biến mất khi nạp: TTL lưu theo giờ tuyệt đối |

Cách khôi phục RDB vào server dùng AOF, chạy được ở mọi phiên bản:
1. Tắt Redis. **Cất** `/data` cũ sang chỗ khác, đừng xóa.
2. Đặt `dump.rdb` vào, khởi động với `appendonly no`.
3. Kiểm tra dữ liệu.
4. `CONFIG SET appendonly yes`, chờ viết xong, rồi mới khởi động lại với cấu hình bình thường.

Từ 8.10, dùng `preload-file rdb:/đường/dẫn.rdb` (hoặc `aof:…/appendonly.aof.manifest`): Redis chỉ nạp đúng file đó, thiếu file thì **không khởi động** thay vì lên trống. Nhớ gỡ dòng này sau khi xong, nếu không lần khởi động sau lại quay về bản sao lưu.

**Trong lúc nạp**, Redis trả lỗi `LOADING` cho gần như mọi lệnh, kể cả `PING`. Với dữ liệu lớn có thể mất vài phút. Nếu liveness probe coi đó là chết, Kubernetes giết pod, pod nạp lại từ đầu, lại bị giết. Dùng `startupProbe` với thời gian rộng rãi.

---

## 📚 Dữ liệu cũ nguy hiểm hơn dữ liệu trống

Khôi phục bản sao lưu một giờ trước là đưa Redis **về quá khứ**, trong khi PostgreSQL vẫn ở hiện tại:

| Key | Trống | Cũ một giờ |
|---|---|---|
| `cart:{…}` | Khách phải chọn lại | Vài thay đổi cuối bị mất: **tốt hơn trống** |
| `rank:sales:…` | Bảng xếp hạng trống, dựng lại được | Sai lệch nhẹ |
| `stock:{7}` | Script trả `-3`, chưa mở bán: **an toàn** | 100 cuốn đã bán lại hiện ra: **bán lố** |
| `lock:{…}`, `fence:{…}` | Số thứ tự về 0, bị từ chối | Số thứ tự lùi: ghi hợp lệ bị từ chối |
| Phiên đăng nhập | Đăng nhập lại | Phiên đã thu hồi **sống lại** |

Vậy sau khi khôi phục, không mở cửa ngay: dựng lại `stock` từ PostgreSQL, xóa các phiên, đẩy `fence` lên quá giá trị lớn nhất trong database.

Từ bảng này cũng thấy cách chọn nơi lưu: dữ liệu chỉ nên **chỉ** nằm ở Redis khi bạn trả lời được "mất nó thì làm gì" bằng một câu mà cả phía kinh doanh cũng chấp nhận.

---

## 💻 Code

### Theo dõi persistence

`INFO persistence` có đủ thông tin; việc của bạn là so nó với điều mình **mong đợi**. Chính phép so "đáng lẽ AOF phải bật" bắt được lỗi cấu hình.

**C#**

```csharp
public static class PersistenceCheck
{
    /// Trả về danh sách vấn đề; rỗng là ổn
    public static List<string> Problems(string info, bool expectAof, TimeSpan? maxRdbAge, DateTimeOffset now)
    {
        var f = info.Split('\n').Select(l => l.Trim().Split(':', 2)).Where(p => p.Length == 2).ToDictionary(p => p[0], p => p[1]);
        string Get(string key) => f.GetValueOrDefault(key, "");
        var problems = new List<string>();

        if (Get("loading") == "1") problems.Add("đang nạp dữ liệu");
        if (expectAof && Get("aof_enabled") != "1") problems.Add("AOF đang TẮT");
        if (expectAof && Get("aof_last_write_status") != "ok") problems.Add("ghi AOF lỗi");
        if (expectAof && Get("aof_last_bgrewrite_status") != "ok") problems.Add("viết lại AOF lỗi");
        if (Get("rdb_last_bgsave_status") != "ok") problems.Add("chụp RDB lỗi");
        if (maxRdbAge is { } max && long.TryParse(Get("rdb_last_save_time"), out var t)
            && now - DateTimeOffset.FromUnixTimeSeconds(t) > max) problems.Add("RDB quá cũ");
        return problems;
    }
}

public sealed class PersistenceHealthCheck([FromKeyedServices("data")] IConnectionMultiplexer data) : IHealthCheck
{
    public async Task<HealthCheckResult> CheckHealthAsync(HealthCheckContext context, CancellationToken ct = default)
    {
        foreach (var server in data.GetServers().Where(s => s.IsConnected && !s.IsReplica))
        {
            // InfoAsync đòi AllowAdmin = true, mà bật nó là mở luôn FLUSHALL cho ứng dụng. ExecuteAsync thì không cần
            var info = (string?)await server.ExecuteAsync("INFO", "persistence") ?? "";
            var problems = PersistenceCheck.Problems(info, true, null, DateTimeOffset.UtcNow);
            if (problems.Count > 0) return HealthCheckResult.Degraded(string.Join("; ", problems));
        }
        return HealthCheckResult.Healthy();
    }
}
```

**Java**

```java
public final class PersistenceCheck {
    public static List<String> problems(Properties info, boolean expectAof, Duration maxRdbAge, Instant now) {
        var problems = new ArrayList<String>();
        if ("1".equals(info.getProperty("loading"))) problems.add("đang nạp dữ liệu");
        if (expectAof && !"1".equals(info.getProperty("aof_enabled"))) problems.add("AOF đang TẮT");
        if (expectAof && !"ok".equals(info.getProperty("aof_last_write_status"))) problems.add("ghi AOF lỗi");
        if (expectAof && !"ok".equals(info.getProperty("aof_last_bgrewrite_status"))) problems.add("viết lại AOF lỗi");
        if (!"ok".equals(info.getProperty("rdb_last_bgsave_status"))) problems.add("chụp RDB lỗi");
        if (maxRdbAge != null) {
            var saved = Instant.ofEpochSecond(Long.parseLong(info.getProperty("rdb_last_save_time", "0")));
            if (Duration.between(saved, now).compareTo(maxRdbAge) > 0) problems.add("RDB quá cũ");
        }
        return problems;
    }
}

// Dùng: Properties info = redis.execute((RedisCallback<Properties>) c -> c.serverCommands().info("persistence"));
```

Kết quả chỉ là `Degraded`, để cảnh báo cho người trực: khởi động lại ứng dụng không sửa được đĩa của Redis. Tài khoản cần quyền `+info` ([bài 2](02-setup-tools.md)).

### Dựng lại tồn kho từ PostgreSQL

**C#**

```csharp
public sealed record Hold(string Id, string Customer, int Quantity);

public sealed class StockRebuilder(IDatabase db)
{
    /// quota: số cuốn dành cho đợt bán; active: mọi lượt giữ và đơn CÒN hiệu lực, đọc từ PostgreSQL
    public async Task RebuildAsync(string bookId, int quota, IReadOnlyList<Hold> active)
    {
        var left = quota - active.Sum(h => h.Quantity);
        if (left < 0) throw new InvalidOperationException($"Sách {bookId} đã bán lố {-left} cuốn: cần người xử lý");

        RedisKey stock = $"stock:{{{bookId}}}", bought = $"bought:{{{bookId}}}", holds = $"holds:{{{bookId}}}";
        var tx = db.CreateTransaction();
        _ = tx.KeyDeleteAsync([stock, bought, holds]);
        if (active.Count > 0)
        {
            _ = tx.HashSetAsync(holds, active.Select(h => new HashEntry(h.Id, $"{h.Customer}:{h.Quantity}")).ToArray());
            _ = tx.HashSetAsync(bought, active.GroupBy(h => h.Customer).Select(g => new HashEntry(g.Key, g.Sum(h => h.Quantity))).ToArray());
        }
        _ = tx.StringSetAsync(stock, left);                                // có stock = mở bán trở lại
        if (!await tx.ExecuteAsync()) throw new InvalidOperationException("Transaction không được thực hiện");
    }
}
```

**Java**

```java
public record Hold(String id, String customer, int quantity) {}

public class StockRebuilder {
    private final StringRedisTemplate redis;
    public StockRebuilder(StringRedisTemplate redis) { this.redis = redis; }

    public void rebuild(String bookId, int quota, List<Hold> active) {
        int left = quota - active.stream().mapToInt(Hold::quantity).sum();
        if (left < 0) throw new IllegalStateException("Sách " + bookId + " đã bán lố " + -left + " cuốn: cần người xử lý");

        String stock = "stock:{" + bookId + "}", bought = "bought:{" + bookId + "}", holds = "holds:{" + bookId + "}";
        var holdMap = active.stream().collect(Collectors.toMap(Hold::id, h -> h.customer() + ":" + h.quantity()));
        var boughtMap = active.stream().collect(Collectors.groupingBy(Hold::customer,
                Collectors.collectingAndThen(Collectors.summingInt(Hold::quantity), String::valueOf)));

        redis.execute(new SessionCallback<List<Object>>() {
            @Override @SuppressWarnings("unchecked")
            public <K, V> List<Object> execute(RedisOperations<K, V> raw) {
                var ops = (RedisOperations<String, String>) raw;
                ops.multi();
                ops.delete(List.of(stock, bought, holds));
                if (!active.isEmpty()) {
                    ops.opsForHash().putAll(holds, holdMap);
                    ops.opsForHash().putAll(bought, boughtMap);
                }
                ops.opsForValue().set(stock, String.valueOf(left));        // có stock = mở bán trở lại
                return ops.exec();
            }
        });
    }
}
```

Thứ tự khi dùng: **xóa `stock` để đóng bán**, chờ vài giây cho các đơn đang ghi dở vào PostgreSQL xong, đọc danh sách, rồi mới dựng lại. Đọc trước khi đóng thì những lượt giữ xen vào giữa sẽ bị bỏ sót.

### Sao lưu hằng đêm

```bash
#!/usr/bin/env bash
# backup.sh
set -euo pipefail
: "${REDIS_URL:?}" "${BUCKET:?}" "${AGE_RECIPIENT:?}" "${HEARTBEAT_URL:?}"

dir=$(mktemp -d); trap 'rm -rf "$dir"' EXIT
name="redis-data-$(date -u +%Y%m%dT%H%M%SZ).rdb"

redis-cli -u "$REDIS_URL" SET backup:marker "$(date +%s)" > /dev/null     # để lúc khôi phục biết bản này cũ bao nhiêu
redis-cli -u "$REDIS_URL" --rdb "$dir/$name"
redis-check-rdb "$dir/$name" > /dev/null                                  # file đọc được trọn vẹn
age -r "$AGE_RECIPIENT" -o "$dir/$name.age" "$dir/$name"                  # mã hóa bằng khóa công khai
aws s3 cp --only-show-errors "$dir/$name.age" "s3://$BUCKET/redis/$name.age"

curl -fsS -m 10 --retry 3 "$HEARTBEAT_URL" > /dev/null                    # CHỈ tới đây khi mọi bước đã xong
```

`set -e` và heartbeat ở dòng cuối là hai thứ mà cron ba tháng trước không có. Tài khoản riêng cho việc này cần `+sync +psync +replconf +ping` và quyền ghi đúng key `backup:marker`. Quyền sao chép đồng nghĩa với **đọc được toàn bộ dữ liệu**, nên giữ mật khẩu này như mật khẩu quản trị.

### Khôi phục thử mỗi tuần

```bash
#!/usr/bin/env bash
# restore-drill.sh <file.rdb>
set -euo pipefail
rdb=$(realpath "$1"); max_age=${MAX_AGE:-90000}; min_keys=${MIN_KEYS:-1000}      # 25 giờ
started=$(date +%s)

id=$(docker run -d --rm redis:8.12 sh -c 'until [ -f /tmp/go ]; do sleep 0.2; done; exec redis-server --save "" --appendonly no --dir /tmp --dbfilename dump.rdb')
trap 'docker rm -f "$id" > /dev/null' EXIT
docker cp "$rdb" "$id:/tmp/dump.rdb"; docker exec "$id" touch /tmp/go
rc() { docker exec "$id" redis-cli "$@" | tr -d '\r'; }

for _ in $(seq 300); do rc INFO persistence 2>/dev/null | grep -q '^loading:0' && break; sleep 1; done

keys=$(rc DBSIZE); marker=$(rc GET backup:marker); age=$(( started - ${marker:-0} ))
echo "keys=$keys age=${age}s restore=$(( $(date +%s) - started ))s"
[ "$keys" -ge "$min_keys" ] || { echo "QUÁ ÍT KEY"; exit 1; }
[ "$age" -le "$max_age" ]   || { echo "BẢN SAO LƯU QUÁ CŨ"; exit 1; }
```

Chạy nó theo lịch trên CI, và **vẽ biểu đồ** ba con số in ra: `age` là lượng dữ liệu bạn sẽ mất thật (RPO), `restore` là thời gian ngừng thật (RTO). Với bản ba tháng tuổi, `age` là 7,9 triệu giây.

---

## 🛒 Áp dụng vào bookstore

| Server | Cấu hình | Vì sao |
|---|---|---|
| `redis-cache` | `save ""`, `appendonly no` | Mất thì nạp lại từ PostgreSQL. Không `fork`, không `MISCONF` |
| `redis-data` | `appendonly yes`, `everysec`, giữ lịch RDB mặc định | Mất khoảng 1 giây giỏ hàng: chấp nhận được |

| Sự cố | Sửa |
|---|---|
| Bật AOF làm mất dữ liệu | Quy trình `CONFIG SET` trước, sửa file sau; diễn tập trên staging |
| Sao lưu chết ba tháng | Heartbeat, và khôi phục thử hằng tuần trên CI |
| Không ai biết AOF đang tắt | `PersistenceCheck` với `expectAof: true` |
| 41.000 giỏ hàng mất hẳn | Giỏ của khách đã đăng nhập ghi thêm xuống PostgreSQL mỗi khi đổi, qua hàng đợi |

**Metric cần có:** `aof_delayed_fsync` (tăng là đĩa chậm), `latest_fork_usec`, dung lượng trống của ổ `/data`, tuổi của bản sao lưu gần nhất.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Đổi `appendonly yes` rồi khởi động lại | Redis lên trống | `CONFIG SET` lúc đang chạy, chờ viết xong |
| Tưởng persistence là sao lưu | `FLUSHALL` cũng được lưu trung thành | Bản sao ở nơi khác, có nhiều thời điểm |
| Cache để RDB mặc định | `fork` vô ích, đĩa đầy là ngừng nhận ghi | `save ""` |
| `maxmemory` bằng giới hạn container | Bị giết giữa lúc chụp ảnh | Chừa 25–40% |
| Không gắn volume cho `/data` | Tạo lại container là mất | Volume, PVC |
| Liveness probe chặt lúc nạp dữ liệu | Khởi động lại vô tận | `startupProbe` |
| Khôi phục xong mở bán ngay | Bán lố | Dựng lại `stock` từ PostgreSQL trước |
| Chỉ báo khi sao lưu lỗi | Cron chết trong im lặng | Heartbeat |

---

## 💼 Câu hỏi phỏng vấn

**1. RDB và AOF khác nhau thế nào? Nên dùng cái nào?**
<details><summary>Đáp án</summary>

RDB chụp toàn bộ dữ liệu theo lịch: gọn, nạp nhanh, hợp sao lưu, nhưng mất mọi thay đổi từ ảnh cuối. AOF ghi từng lệnh: với `everysec` chỉ mất khoảng một giây khi máy sập, nhưng file lớn và nạp chậm hơn. Dữ liệu quan trọng nên bật cả hai; cache thuần thì tắt cả hai.
</details>

**2. `appendfsync everysec`: `kill -9` Redis thì mất bao nhiêu? Rút điện thì sao?**
<details><summary>Đáp án</summary>

`kill -9`: gần như không mất, vì dữ liệu đã được `write` sang bộ đệm của hệ điều hành và hệ điều hành vẫn sống. Rút điện: mất phần chưa `fsync`, khoảng một giây, nhiều hơn nếu đĩa đang chậm. Hai thử nghiệm này đo hai thứ khác nhau.
</details>

**3. Vì sao Redis có thể dùng gần gấp đôi bộ nhớ khi chụp ảnh?**
<details><summary>Đáp án</summary>

Redis `fork` tiến trình con để ghi file. Bộ nhớ được chia sẻ theo copy-on-write: mỗi trang mà tiến trình cha sửa trong lúc đó phải chép riêng. Ghi càng nhiều và rải rác thì càng nhiều trang bị chép, xấu nhất là toàn bộ. Do đó cần chừa bộ nhớ và tắt Transparent Huge Pages.
</details>

**4. Redis bỗng trả `MISCONF` cho mọi lệnh ghi. Chuyện gì xảy ra?**
<details><summary>Đáp án</summary>

Lần lưu xuống đĩa gần nhất thất bại, thường do đĩa đầy, thiếu quyền ghi hoặc `fork` không cấp được bộ nhớ. Redis chặn ghi để không hứa điều nó không giữ được. Xem log để tìm nguyên nhân và sửa nó. Tắt `stop-writes-on-bgsave-error` chỉ là che triệu chứng. Nếu đó là cache thì tắt hẳn RDB.
</details>

**5. Bạn khôi phục Redis từ bản sao lưu một giờ trước. Cần làm gì trước khi mở lại?**
<details><summary>Đáp án</summary>

Redis đang ở quá khứ so với database. Dữ liệu suy ra được từ database, nhất là tồn kho, phải dựng lại để không bán lố. Phiên đăng nhập nên xóa vì phiên đã thu hồi có thể sống lại. Bộ đếm và số thứ tự khóa phải đẩy qua giá trị lớn nhất đã dùng. Dữ liệu chấp nhận cũ như giỏ hàng thì giữ nguyên.
</details>

**6. Làm sao biết bản sao lưu dùng được?**
<details><summary>Đáp án</summary>

Khôi phục nó. Tự động hóa việc nạp vào một server tạm theo lịch, kiểm tra số key, tuổi dữ liệu qua một mốc thời gian đã ghi sẵn, và đo thời gian nạp. Thêm heartbeat để biết khi lịch sao lưu ngừng chạy. Kết quả chính là RPO và RTO thực tế.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Trên Redis chỉ có RDB, thêm vài key, đổi cấu hình thành `appendonly yes` rồi khởi động lại. Xem số key. Làm lại theo quy trình đúng ở mục 5.
2. Ghi liên tục vào `redis-data` rồi `kill -9`. Đếm số key đã được xác nhận mà mất. Giải thích con số, và so với bài tập 6 ở [bài 9](09-pubsub-streams.md).

**Trung bình**
3. Tạo 1 triệu key, chạy `BGSAVE` trong lúc có và không có tải ghi. So `rdb_last_cow_size` và `latest_fork_usec`.
4. Gắn `/data` vào một volume rất nhỏ cho tới khi đầy. Quan sát `MISCONF`, và xem `PersistenceCheck` báo gì.

**Nâng cao**
5. Chạy trọn `backup.sh` và `restore-drill.sh` với kho S3 giả (MinIO). Cố tình đưa vào một bản cũ, một file bị cắt đôi, và một lịch không chạy: cả ba có bị phát hiện không?
6. Giữa một đợt flash sale giả lập, khôi phục Redis về bản 5 phút trước. Viết runbook để mở bán lại mà không bán lố cuốn nào, rồi nhờ người khác làm theo.

---

## 🔗 Tài liệu tham khảo

- [Redis persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/) · [`BACKUP`](https://redis.io/docs/latest/commands/backup/) · [`WAITAOF`](https://redis.io/docs/latest/commands/waitaof/)
- [`INFO`](https://redis.io/docs/latest/commands/info/) · [Redis administration](https://redis.io/docs/latest/operate/oss_and_stack/management/admin/) · [Diagnosing latency](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/latency/)
- [Valkey: Persistence](https://valkey.io/topics/persistence/) · [age: công cụ mã hóa file](https://github.com/FiloSottile/age)
- Liên quan trong repo: [Bài 4: Key, TTL và bộ nhớ](04-keys-ttl-memory.md) · [Bài 6: Pipeline, transaction, Lua](06-pipeline-transaction-lua.md) · [CI/CD bài 9: Môi trường và triển khai](../11-ci-cd/09-environments-deployment.md)
