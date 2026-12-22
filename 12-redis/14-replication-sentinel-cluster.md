# Bài 14: Replication, Sentinel và Cluster 🔴

> Chuyên đề: Redis · [← Bài trước](13-persistence-backup.md) · [Roadmap](ROADMAP.md) · [Bài sau →](15-performance-operations-security.md)

> **Bối cảnh:** 20h07, giữa đợt flash sale, switch mạng của một rack trục trặc. Redis master nằm trong rack đó, cùng ba pod Order. Sentinel ở hai rack còn lại không thấy master nữa, và đưa một replica lên thay sau 30 giây. Đúng như thiết kế. Nhưng master cũ **chưa chết**: nó vẫn chạy, vẫn nhận lệnh của ba pod cùng rack, vẫn trả lời "giữ chỗ thành công". 45 giây sau mạng thông, master cũ thấy đã có master mới, tự hạ mình thành replica, và **vứt toàn bộ dữ liệu của mình** để chép lại. 1.900 lượt giữ chỗ biến mất. Không lệnh nào lỗi, không dashboard nào đỏ. Hệ thống dự phòng đã chạy hoàn hảo.

## 🎯 Mục tiêu

- Hiểu sao chép bất đồng bộ, và **những lúc nào** ghi đã xác nhận bị mất.
- Dùng `min-replicas-to-write` và `WAIT` đúng chỗ, biết chúng không hứa gì.
- Biết Sentinel làm gì, cần bao nhiêu cái, và ứng dụng phải làm gì khi chuyển master.
- Hiểu hash slot, hash tag, `CROSSSLOT`, `MOVED`.
- Chọn được mô hình phù hợp, kể cả khi câu trả lời là "một node là đủ".

## 🧰 Chuẩn bị

- Bài 13: [Persistence](13-persistence-backup.md). Replication **không** thay được sao lưu: `FLUSHALL` cũng được sao chép trong vài mili giây.
- Khóa phân tán và chuyện "hai người cùng giữ" ở [bài 8](08-distributed-locks.md).

---

## 📚 Lý thuyết

### 1. Replication

```
client ──SET──▶ MASTER ──OK──▶ client          trả lời NGAY, không chờ ai
                  │
                  ├─ ─ ─ dòng lệnh ─ ─ ─▶ replica 1       tới sau, thường dưới 1 ms
                  └─ ─ ─ dòng lệnh ─ ─ ─▶ replica 2
```

- Replica mới, hoặc mất kết nối quá lâu: chép **toàn bộ** (master phải `fork` một lần).
- Mất kết nối ngắn: chỉ gửi phần thiếu, lấy từ một bộ đệm vòng. Mặc định bộ đệm chỉ **1 MB**: server ghi 5 MB/giây thì đứt mạng 1 giây đã phải chép lại từ đầu. Đặt `repl-backlog-size` 64–256 MB.
- Replica chỉ đọc. Ghi vào nó nhận lỗi `READONLY`.

**Đọc từ replica** giúp tăng khả năng đọc, đổi lại có thể thấy dữ liệu cũ: khách thêm sách vào giỏ, tải lại trang, và giỏ trống. Hợp cho trang sách, bảng xếp hạng. Không hợp cho giỏ hàng, khóa, tồn kho, phiên.

### 2. Bẫy: master không ghi đĩa và tự khởi động lại

Master không có persistence sập, được Docker hay Kubernetes khởi động lại trong hai giây. Nhanh tới mức Sentinel không nhận ra. Nó lên với dữ liệu **trống**, và mọi replica ngoan ngoãn chép lại sự trống rỗng đó.

> Có replica thì **bật persistence trên master**. Nếu không, đừng cho nó tự khởi động lại.

### 3. Khi nào ghi đã xác nhận bị mất?

| Tình huống | Mất | Giảm thiểu |
|---|---|---|
| Master chết đột ngột | Phần chưa kịp gửi: thường vài mili giây | `WAIT` |
| **Mạng chia cắt**, client ở cùng phía với master cũ | **Mọi thứ** ghi vào master cũ từ lúc chia cắt | `min-replicas-to-write` |
| Replica được chọn đang chậm | Phần nó chưa nhận | Theo dõi độ trễ sao chép |

Dòng giữa là sự cố ở đầu bài. Cách chặn:

```ini
# Ngừng nhận ghi nếu không còn replica nào trả lời trong 10 giây
min-replicas-to-write 1
min-replicas-max-lag 10
```

Master bị cô lập ngừng nhận ghi sau khoảng 10 giây, thay vì 75 giây. Cái giá: mọi replica cùng chết thì master khỏe mạnh cũng từ chối ghi. Vì vậy cần **hai** replica trở lên.

### 4. `WAIT`: chờ replica xác nhận

```
> SET lock:invoice:42 token NX PX 30000
OK
> WAIT 1 100            chờ ít nhất 1 replica nhận được mọi lệnh ghi của kết nối này, tối đa 100 ms
(integer) 1             số replica đã nhận. PHẢI đọc con số này: hết giờ không phải là lỗi
```

`WAIT` làm việc mất dữ liệu **ít xảy ra hơn nhiều**, và chỉ vậy:
- Trả về 0 thì lệnh ghi **vẫn nằm trên master**, không được hoàn tác. Bạn phải tự quyết định làm gì.
- Lúc chuyển master, replica đã nhận *thường* được chọn, nhưng không chắc chắn.
- Nó xác nhận replica đã nhận vào **bộ nhớ**. Muốn xuống đĩa thì dùng `WAITAOF` ([bài 13](13-persistence-backup.md)).

Redis không trở thành hệ nhất quán mạnh nhờ `WAIT`. Cần chắc chắn thì dùng PostgreSQL, hoặc fencing token như [bài 8](08-distributed-locks.md).

### 5. Sentinel: tự chuyển master

Sentinel là tiến trình riêng, theo dõi master và bầu người thay:

```
1. Một Sentinel không thấy master trong down-after-milliseconds   → "tôi nghĩ nó chết" (chủ quan)
2. Đủ quorum Sentinel cùng nghĩ vậy                               → "nó chết" (khách quan)
3. ĐA SỐ Sentinel bầu một Sentinel đứng ra chuyển
4. Chọn replica có dữ liệu mới nhất, đưa lên làm master
5. Client hỏi Sentinel: "master bây giờ là ai?"
```

```ini
# sentinel.conf
sentinel monitor bookstore-data redis-1 6379 2
# Mặc định 30 giây. Thấp quá thì mạng chớp là chuyển, và mỗi lần chuyển là một lần có thể mất dữ liệu
sentinel down-after-milliseconds bookstore-data 5000
sentinel failover-timeout bookstore-data 60000
sentinel parallel-syncs bookstore-data 1
sentinel resolve-hostnames yes
```

- **Tối thiểu ba Sentinel, ở ba nơi hỏng độc lập với nhau.** Hai cái thì mất một là không còn đa số.
- Sentinel **ghi vào file cấu hình của chính nó**, nên file phải ghi được. Gắn chỉ đọc là lỗi.
- Docker và NAT đổi địa chỉ làm Sentinel báo cho client một IP không vào được. Dùng tên máy, hoặc `announce-ip`.

### 6. Cluster: chia dữ liệu

Khi dữ liệu lớn hơn một máy, hoặc một luồng thực thi không đủ:

```
slot = CRC16(key) mod 16384

  node A: 0–5460          node B: 5461–10922       node C: 10923–16383
  + replica A'            + replica B'             + replica C'
```

Cluster tự chuyển master, **không cần Sentinel**. Client biết slot nào ở node nào và gọi thẳng. Hỏi nhầm node thì nhận chỉ đường:

| Trả lời | Nghĩa | Client làm |
|---|---|---|
| `MOVED 9861 10.0.0.2:6379` | Slot này **đã** ở node khác | Hỏi lại, cập nhật bản đồ |
| `ASK 9861 10.0.0.2:6379` | Đang chuyển dở, key này đã sang | Hỏi lại **một lần**, chưa cập nhật bản đồ |
| `CROSSSLOT` | Các key nằm ở nhiều slot | **Lỗi của bạn**: sửa code |
| `CLUSTERDOWN` | Có slot không ai phục vụ | Chờ, hoặc báo lỗi |

Thư viện lo hai dòng đầu.

### 7. Hash tag

Lệnh nhiều key, transaction và script chỉ chạy được khi mọi key cùng slot. Phần trong `{…}` đầu tiên, nếu có và không rỗng, là phần duy nhất được băm:

| Key | Slot | |
|---|---|---|
| `stock:7` | 9861 | Hai slot khác nhau: |
| `bought:7` | 14155 | script giữ hàng báo `CROSSSLOT` |
| `stock:{7}` | 1716 | Cùng băm chữ `7`: |
| `bought:{7}` | 1716 | luôn ở cạnh nhau |

Đừng lạm dụng: `{bookstore}:…` cho mọi key đưa **tất cả** về một node, và bạn trả tiền ba node để dùng một.

Hai giới hạn không vượt qua được:
- **Một key nóng vẫn nằm trên một node.** Cluster không giúp gì cho cuốn sách được nhắc trên truyền hình ([bài 5](05-caching-patterns.md)).
- Không có transaction giữa hai cuốn sách khác nhau. Cần thì để PostgreSQL làm.

Mặc định `cluster-require-full-coverage yes`: mất hẳn một phần slot là **cả cụm** ngừng phục vụ. Với cache, đặt `no`: hai phần ba cache còn hơn không.

---

## 📚 Chọn mô hình nào?

| | Một node | Master + replica + Sentinel | Cluster |
|---|---|---|---|
| Sập thì | Ngừng tới khi lên lại | Tự chuyển, thường 5–30 giây | Tự chuyển từng phần |
| Dung lượng | Một máy | Một máy | Nhiều máy |
| Tối thiểu | 1 | 3 máy (1 master, 2 replica, 3 Sentinel) | 6 node (3 master, 3 replica) |
| Lệnh nhiều key | Thoải mái | Thoải mái | Cùng slot |
| Độ phức tạp | Thấp | Vừa | Cao |

Đi từ trên xuống, dừng ở câu "có" đầu tiên:

1. **Mất vài phút Redis có chấp nhận được không?** Cache có đường lui về database, tải vừa phải: một node. Nhiều nơi dừng ở đây và ổn.
2. **Cloud có dịch vụ quản lý không?** Dùng nó. Họ trực đêm thay bạn. Nhớ đọc phần nào vẫn là việc của bạn: `CROSSSLOT`, thử lại, mất ghi khi chuyển.
3. **Dữ liệu vừa một máy, một luồng đủ nhanh?** Sentinel.
4. Còn lại: Cluster.

> Trước khi chọn Cluster vì "Redis chậm", tìm lệnh chậm và key lớn đã ([bài 15](15-performance-operations-security.md)). Chia một lệnh `KEYS *` ra sáu node vẫn là sáu lệnh `KEYS *`.

Dù chọn gì, hãy **đặt hash tag cho các key đi cùng nhau từ ngày đầu**. Nó không tốn gì trên một node, và đổi tên key khi đang chạy thì rất tốn.

---

## 💻 Code

### Kết nối

**C#**

```csharp
// Sentinel: liệt kê các SENTINEL, kèm tên master. Thư viện tự hỏi master và tự theo khi đổi
var data = ConnectionMultiplexer.Connect("sentinel-1:26379,sentinel-2:26379,sentinel-3:26379,serviceName=bookstore-data,abortConnect=false");

// Cluster: vài node bất kỳ, thư viện tự tìm phần còn lại
var cluster = ConnectionMultiplexer.Connect("node-1:6379,node-2:6379,node-3:6379,abortConnect=false");

// Đọc từ replica: chọn cho TỪNG lệnh, ngay tại chỗ gọi
var top = await db.SortedSetRangeByRankWithScoresAsync("rank:sales", 0, 9, Order.Descending, CommandFlags.PreferReplica);
```

**Java**

```yaml
spring:
  data:
    redis:
      # Sentinel
      sentinel:
        master: bookstore-data
        nodes: [sentinel-1:26379, sentinel-2:26379, sentinel-3:26379]
---
spring:
  data:
    redis:
      # Cluster
      cluster:
        nodes: [node-1:6379, node-2:6379, node-3:6379]
      lettuce:
        cluster:
          refresh:
            adaptive: true          # gặp MOVED hay mất kết nối thì tải lại bản đồ
            period: 30s
```

Hai dòng `refresh` là thứ quan trọng nhất ở đây: Lettuce mặc định **không** tải lại bản đồ cụm. Không có chúng, sau một lần chuyển master ứng dụng tiếp tục gọi vào node đã chết cho tới khi bạn khởi động lại nó.

Lettuce chọn đọc từ replica cho **cả kết nối** (`ReadFrom.REPLICA_PREFERRED`), không theo từng lệnh. Nên tạo một `LettuceConnectionFactory` riêng cho những chỗ đọc cũ được.

### Bắt `CROSSSLOT` trước khi có Cluster

Redis một node không bao giờ báo lỗi này, nên lỗi chỉ lộ ra trong ngày chuyển sang Cluster. Kiểm tra bằng test:

**C#**

```csharp
public static class ClusterSlot
{
    public static int Of(string key)
    {
        var open = key.IndexOf('{');
        if (open >= 0 && key.IndexOf('}', open + 1) is var close && close > open + 1) key = key[(open + 1)..close];

        var crc = 0;                                                       // CRC16/XMODEM
        foreach (var b in Encoding.UTF8.GetBytes(key))
        {
            crc ^= b << 8;
            for (var i = 0; i < 8; i++) crc = (crc & 0x8000) != 0 ? (crc << 1) ^ 0x1021 : crc << 1;
        }
        return (crc & 0xFFFF) % 16384;
    }
}

[Fact]
public void Reservation_keys_share_a_slot() =>
    Assert.Single(new[] { "stock:{7}", "bought:{7}", "holds:{7}" }.Select(ClusterSlot.Of).Distinct());
```

`IConnectionMultiplexer.HashSlot` có sẵn, nhưng trên server một node nó luôn trả về `-1`: test dùng nó sẽ **luôn xanh**.

**Java** (Lettuce có sẵn hàm tính, không cần server)

```java
@Test
void reservation_keys_share_a_slot() {
    assertThat(Stream.of("stock:{7}", "bought:{7}", "holds:{7}").map(SlotHash::getSlot).distinct()).hasSize(1);
}
```

### Đọc nhiều key

**C#**: `StringGetAsync(RedisKey[])` là `MGET`, nên bị từ chối nếu key khác slot. Gọi từng lệnh rồi chờ chung; thư viện tự gửi song song tới đúng node.

```csharp
public static async Task<Dictionary<string, string>> GetManyAsync(IDatabase db, IReadOnlyCollection<string> keys)
{
    var tasks = keys.Distinct().ToDictionary(k => k, k => db.StringGetAsync(k));
    await Task.WhenAll(tasks.Values);
    return tasks.Where(t => t.Value.Result.HasValue).ToDictionary(t => t.Key, t => t.Value.Result.ToString());
}
```

**Java**: `opsForValue().multiGet(keys)` tự chia theo slot và ghép lại đúng thứ tự. Nó tiện, và nó không còn là một thao tác: các phần được đọc ở những thời điểm khác nhau.

### Khóa có `WAIT`

**C#**

```csharp
public sealed class ReplicatedLock(IDatabase db)            // db của một multiplexer RIÊNG: WAIT chặn cả kết nối
{
    public async Task<string?> TryAcquireAsync(string name, TimeSpan ttl)
    {
        var token = Guid.NewGuid().ToString("N");
        if (!await db.LockTakeAsync(name, token, ttl)) return null;

        var replicas = (int)await db.ExecuteAsync("WAIT", 1, 100);
        if (replicas >= 1) return token;

        await db.LockReleaseAsync(name, token);             // chưa ai ngoài master biết: coi như chưa lấy được
        return null;
    }
}
```

**Java**

```java
public class ReplicatedLock {
    private static final String RELEASE = "if redis.call('GET', KEYS[1]) == ARGV[1] then return redis.call('DEL', KEYS[1]) end return 0";
    private final StatefulRedisConnection<String, String> connection;     // kết nối RIÊNG: WAIT chặn cả kết nối
    public ReplicatedLock(StatefulRedisConnection<String, String> connection) { this.connection = connection; }

    public Optional<String> tryAcquire(String name, Duration ttl) {
        var redis = connection.sync();
        var token = UUID.randomUUID().toString();
        if (!"OK".equals(redis.set(name, token, SetArgs.Builder.nx().px(ttl.toMillis())))) return Optional.empty();
        if (redis.waitForReplication(1, 100) >= 1) return Optional.of(token);

        redis.eval(RELEASE, ScriptOutputType.INTEGER, new String[]{name}, token);
        return Optional.empty();
    }
}
```

`WAIT` chỉ tính các lệnh ghi của **chính kết nối đó**. Lấy khóa qua kết nối này rồi `WAIT` ở kết nối khác thì nó trả lời ngay, và không nói lên điều gì.

### Thử lại khi đang chuyển master

Trong 5–30 giây chuyển master, lệnh sẽ lỗi. Thử lại được hay không tùy một câu hỏi: **lệnh đã được gửi đi chưa?**

```csharp
public static class RedisRetry
{
    public static async Task<T> RunAsync<T>(Func<Task<T>> action, bool idempotent, int attempts = 4, int baseDelayMs = 100)
    {
        for (var i = 1; ; i++)
        {
            try { return await action(); }
            catch (Exception ex) when (i < attempts && CanRetry(ex, idempotent))
            {
                await Task.Delay(baseDelayMs * (1 << i) + Random.Shared.Next(baseDelayMs));
            }
        }
    }

    private static bool CanRetry(Exception ex, bool idempotent) => ex switch
    {
        // Chưa gửi đi: chắc chắn chưa chạy, thử lại luôn an toàn
        RedisConnectionException { CommandStatus: CommandStatus.WaitingToBeSent or CommandStatus.WaitingInBacklog } => true,
        RedisServerException e when e.Message.StartsWith("READONLY") || e.Message.StartsWith("LOADING") => true,
        // Đã gửi, không rõ kết quả: có thể ĐÃ chạy
        RedisConnectionException or RedisTimeoutException => idempotent,
        _ => false,
    };
}
```

| Lệnh | Chạy hai lần thì |
|---|---|
| `GET`, `SET`, `HSET`, `ZADD`, `DEL` | Như một lần |
| `INCR`, `LPUSH`, `XADD`, `ZINCRBY` | **Sai**: cần mã chống trùng, như script giữ hàng ở [bài 6](06-pipeline-transaction-lua.md) |

**Java:** Lettuce tự nối lại và **tự gửi lại** những lệnh chưa có trả lời. Mặc định đó là "ít nhất một lần", nên một `INCR` có thể chạy hai lần mà code của bạn không hề biết. Hoặc làm cho thao tác chịu được trùng, hoặc tắt nó cho kết nối nhạy cảm:

```java
ClientOptions atMostOnce = ClientOptions.builder()
        .autoReconnect(false)                                              // không nối lại nên không gửi lại: bạn tự tạo kết nối mới
        .build();
```

---

## 🧪 Diễn tập

```bash
# Chuyển CÓ KẾ HOẠCH: master ngừng ghi, chờ replica bắt kịp rồi mới đổi vai. Dùng khi nâng cấp
redis-cli FAILOVER TO redis-2 6379 TIMEOUT 5000          # không có Sentinel
redis-cli -p 26379 SENTINEL FAILOVER bookstore-data      # có Sentinel

# Sự cố THẬT: treo tiến trình, không phải tắt nó
redis-cli DEBUG SLEEP 40                                 # cần bật enable-debug-command
docker pause redis-1                                     # hoặc cắt mạng: docker network disconnect
```

`docker stop` là phép thử **dễ nhất**: Redis chào tạm biệt lịch sự, mọi kết nối đóng ngay. Sự cố thật thường là máy im lặng, kết nối vẫn mở mà không ai trả lời. Thử cả hai, và đo từ phía **khách hàng**: bao nhiêu giây có lỗi, bao nhiêu lượt giữ chỗ biến mất.

---

## 🛒 Áp dụng vào bookstore

| Server | Mô hình | Lý do |
|---|---|---|
| `redis-cache` | Một node, sau này Cluster không replica | Mất thì nạp lại; đã có cách chống dồn ([bài 5](05-caching-patterns.md)) |
| `redis-data` | 1 master, 2 replica, 3 Sentinel, ở 3 vùng khác nhau | Vài GB dữ liệu, một máy thừa sức |

| Sự cố | Sửa |
|---|---|
| Master bị cô lập nhận 1.900 lượt giữ | `min-replicas-to-write 1`, `min-replicas-max-lag 10` |
| Khách được báo "giữ thành công" rồi mất chỗ | Bước xác nhận ở PostgreSQL có điều kiện tồn kho: không bao giờ bán lố, dù Redis nói gì |
| Tồn kho sai sau khi chuyển master | Tự động đóng bán, chạy `StockRebuilder` ([bài 13](13-persistence-backup.md)), mở lại |
| Không ai biết đã có chuyển master | Cảnh báo theo sự kiện `+switch-master` của Sentinel |

**Metric cần có:** `connected_slaves`, độ trễ sao chép (chênh lệch `master_repl_offset` và `offset` của từng replica), số lần `sync_full` tăng, vai trò (`role`) của từng node theo thời gian.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Tin rằng có replica là không mất ghi | Mất trong im lặng | `min-replicas-to-write`, `WAIT`, đối chiếu với PostgreSQL |
| Coi replica là bản sao lưu | `FLUSHALL` cũng được sao chép | Sao lưu riêng |
| Master không persistence, tự khởi động lại | Xóa sạch cả replica | Bật AOF |
| Hai Sentinel, hoặc ba cái chung một máy | Không đủ đa số khi cần | Ba nơi độc lập |
| `down-after-milliseconds` 1 giây | Chuyển vì mạng chớp, mất ghi vô cớ | 5–10 giây |
| Bỏ qua kết quả của `WAIT` | Tưởng đã an toàn | Kiểm tra con số |
| Lettuce không bật refresh | Kẹt ở node chết sau khi chuyển | `adaptive: true` |
| Một hash tag cho mọi key | Một node gánh hết | Tag theo thực thể: `{7}`, `{khách}` |
| Đọc giỏ hàng từ replica | Khách thấy giỏ cũ | Chỉ đọc replica khi cũ được |

---

## 💼 Câu hỏi phỏng vấn

**1. Redis có thể mất một lệnh ghi đã trả về `OK` không?**
<details><summary>Đáp án</summary>

Có. Sao chép là bất đồng bộ: master trả lời trước khi replica nhận được. Master chết rồi replica lên thay thì phần chưa gửi bị mất. Nghiêm trọng hơn là chia cắt mạng: master cũ tiếp tục nhận ghi từ client cùng phía, rồi bỏ hết khi trở thành replica của master mới. Giảm bằng `min-replicas-to-write` và `WAIT`, không loại bỏ được hoàn toàn.
</details>

**2. `WAIT 1 100` trả về 0. Lệnh ghi trước đó ra sao?**
<details><summary>Đáp án</summary>

Vẫn có hiệu lực trên master, chỉ là chưa replica nào xác nhận trong 100 ms. Redis không hoàn tác. Ứng dụng phải quyết định: tự xóa, thử chờ thêm, hoặc báo lỗi. WAIT chỉ tính các lệnh ghi trên cùng kết nối.
</details>

**3. Vì sao cần ít nhất ba Sentinel?**
<details><summary>Đáp án</summary>

Việc chuyển master cần đa số Sentinel đồng ý bầu người thực hiện, để hai phía của một mạng bị chia cắt không cùng tự bầu master. Với hai Sentinel, mất một là không còn đa số. Ba cái chịu được mất một, và phải đặt ở những nơi hỏng độc lập nhau. Quorum chỉ là số cần để kết luận master đã chết.
</details>

**4. Sentinel và Cluster khác nhau thế nào? Khi nào dùng cái nào?**
<details><summary>Đáp án</summary>

Sentinel lo tính sẵn sàng cho một bộ dữ liệu nằm trọn trên một máy. Cluster vừa chia dữ liệu theo 16384 slot ra nhiều master, vừa tự chuyển master cho từng phần. Dùng Sentinel khi dữ liệu và thông lượng vừa một máy; dùng Cluster khi vượt quá, chấp nhận giới hạn lệnh nhiều key và vận hành phức tạp hơn.
</details>

**5. `CROSSSLOT` là gì, xử lý ra sao?**
<details><summary>Đáp án</summary>

Lỗi khi lệnh nhiều key, transaction hoặc script động tới các key thuộc nhiều slot. Với những key cần thao tác cùng nhau, dùng hash tag để chúng băm cùng một phần. Với việc đọc nhiều key độc lập, tách thành các lệnh riêng gửi song song. Tránh dùng một tag chung cho tất cả vì dồn hết vào một node.
</details>

**6. Khi Redis chuyển master, ứng dụng nên thử lại lệnh nào?**
<details><summary>Đáp án</summary>

Lệnh chưa gửi đi thì luôn thử lại được. Lệnh đã gửi mà không có trả lời thì có thể đã chạy: chỉ thử lại nếu nó idempotent, hoặc có mã chống trùng. Cần biết thư viện có tự gửi lại không: Lettuce mặc định có. Thêm khoảng nghỉ tăng dần và ngẫu nhiên để không dồn vào master mới.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Dựng một master và hai replica. Ghi vào master, đọc `INFO replication`, thử ghi vào replica. Chạy `FLUSHALL` trên master và xem replica.
2. Tính slot của mọi key bookstore đang dùng. Nhóm nào hay đi cùng nhau mà khác slot?

**Trung bình**
3. Dựng ba Sentinel. Ghi liên tục một số tăng dần, `docker pause` master, đếm số giây lỗi và số lượt ghi đã xác nhận mà mất. Lặp lại với `docker stop`.
4. Tái hiện sự cố ở đầu bài: cắt master khỏi mạng cùng một client. Đo số ghi bị mất khi có và không có `min-replicas-to-write`.

**Nâng cao**
5. Dựng Cluster 6 node, chạy toàn bộ test của các bài trước trên đó. Liệt kê mọi chỗ báo `CROSSSLOT` và sửa.
6. Chuyển một master có tải sang node khác khi flash sale giả lập đang chạy. Viết quy trình nâng cấp phiên bản Redis mà khách không nhận ra.

---

## 🔗 Tài liệu tham khảo

- [Replication](https://redis.io/docs/latest/operate/oss_and_stack/management/replication/) · [Sentinel](https://redis.io/docs/latest/operate/oss_and_stack/management/sentinel/) · [`WAIT`](https://redis.io/docs/latest/commands/wait/) · [`FAILOVER`](https://redis.io/docs/latest/commands/failover/)
- [Scale with Redis Cluster](https://redis.io/docs/latest/operate/oss_and_stack/management/scaling/) · [Cluster specification](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)
- [Lettuce: Redis Cluster](https://redis.github.io/lettuce/ha-sharding/) · [StackExchange.Redis: Configuration](https://seredis.dev/Configuration)
- [Jepsen: Redis](https://aphyr.com/posts/283-call-me-maybe-redis)
- Liên quan trong repo: [Bài 8: Khóa phân tán](08-distributed-locks.md) · [Bài 13: Persistence và sao lưu](13-persistence-backup.md)
