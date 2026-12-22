# Bài 4: Key, TTL & bộ nhớ ⭐

> Chuyên đề: Redis · [← Bài trước](03-data-structures.md) · [Roadmap](ROADMAP.md) · [Bài sau →](05-caching-patterns.md)

> **Bối cảnh:** Redis cache của bookstore đầy 6 GB, và team định mua gói 12 GB. Trước khi mua, một người xem thử bên trong: 41% số key **không có TTL**, phần lớn là `tmp:export:*` của một tính năng đã xóa từ năm ngoái. Tuần sau, một bản deploy đổi tên trường trong JSON của trang sách; mọi pod mới đọc phải JSON cũ còn nằm trong cache, và trang chi tiết lỗi hàng loạt cho tới khi TTL hết. Người trực muốn xóa sạch cache cho nhanh, gõ `redis-cli KEYS 'book:*' | xargs redis-cli DEL`, và làm Redis đứng 9 giây ngay giữa sự cố. Ba chuyện, cùng một gốc: không ai quản lý **vòng đời** của key.

## 🎯 Mục tiêu

- Đặt tên key có quy ước, có **phiên bản**, dễ quét và dễ xóa.
- Hiểu key hết hạn **thật sự biến mất lúc nào**, và những cách vô tình làm mất TTL.
- Đặt TTL cho từng **field** của hash.
- Chọn **chính sách loại bỏ** khi hết bộ nhớ, và hiểu giới hạn của nó.
- Duyệt và xóa hàng loạt an toàn bằng `SCAN` và `UNLINK`.
- Ước lượng bộ nhớ, tìm và chia nhỏ **big key**.

## 🧰 Chuẩn bị

- Hai Redis ở [bài 2](02-setup-tools.md), năm cấu trúc ở [bài 3](03-data-structures.md).

---

## 📚 Phần A: Key

### 1. Đặt tên

```
<miền>:<phiên bản>:<loại>:<định danh>[:<phần>]

catalog:v3:book:7            JSON trang sách, định dạng 3
cart:42                      giỏ hàng (không phải cache nên không cần phiên bản)
rank:sales:2026-12-22
rl:42:29439560               bộ đếm giới hạn request theo phút
```

| Quy tắc | Vì sao |
|---|---|
| Ngăn cách bằng `:` | Công cụ hiển thị thành cây; ACL phân quyền theo tiền tố |
| Tiền tố theo **miền sở hữu** | Biết ai chịu trách nhiệm, ai được phép ghi |
| **Phiên bản** trong key cache | Đổi định dạng thì đổi số. Bản cũ và bản mới không đọc nhầm của nhau |
| Không đưa dữ liệu người dùng nguyên văn vào key | Key dài vô hạn, và chứa thông tin cá nhân trong log. Dùng hash SHA-256 |
| Ngắn vừa đủ | Tên key cũng tốn bộ nhớ, nhưng `c:42` thì sáu tháng sau không ai hiểu |

Dòng phiên bản sửa đúng sự cố thứ hai. Trong lúc rolling update, pod cũ dùng `v2`, pod mới dùng `v3`, không ai gặp JSON lạ. Quay lui cũng êm vì `v2` vẫn còn đó. Bản cũ tự biến mất khi hết TTL, không cần xóa.

> Gom hằng số tên key vào **một lớp** trong mỗi service. Key ghép chuỗi rải rác khắp nơi là lý do không ai biết `tmp:export:*` thuộc về ai.

---

## 📚 Phần B: TTL

### 2. Hết hạn hoạt động thế nào?

Đồng hồ hết giờ không có nghĩa là key bị xóa ngay. Redis dọn theo hai cách:

- **Khi có ai chạm vào**: đọc một key đã quá hạn thì Redis xóa nó và trả lời "không có". Vì vậy bạn **không bao giờ** đọc được dữ liệu quá hạn từ master.
- **Dọn chủ động**: nhiều lần mỗi giây, Redis lấy ngẫu nhiên một ít key có TTL và xóa những key đã quá hạn; tỉ lệ quá hạn còn cao thì dọn tiếp.

Hệ quả: key quá hạn mà không ai đọc có thể còn **chiếm bộ nhớ** một lúc. Và nếu một triệu key cùng hết hạn trong một giây, việc dọn chúng tạo ra một đợt trễ. Thêm một khoảng ngẫu nhiên vào TTL giải quyết việc này, và cả một vấn đề lớn hơn ở [bài 5](05-caching-patterns.md).

### 3. Những cách vô tình làm mất TTL

| Thao tác | TTL sau đó |
|---|---|
| `SET k v` lên key đang có TTL | **Mất**, sống mãi. Dùng `SET … EX` hoặc `KEEPTTL` |
| `INCR`, `HSET`, `LPUSH`, `ZADD` | Giữ nguyên |
| `RENAME` | Đi theo key |
| `PERSIST` | Mất (có chủ đích) |
| `SUNIONSTORE`, `ZUNIONSTORE`… ghi vào key | **Mất**: key đích được tạo mới |
| Key bị xóa rồi `INCR` lại | Key mới, **không có TTL** |

Hàng cuối rất hay gặp với bộ đếm: đặt TTL một lần lúc tạo, key hết hạn, `INCR` tạo lại một key không có TTL, và khách đó bị khóa vĩnh viễn. [Bài 7](07-counters-rate-limiting.md) xử lý chuyện này.

`EXPIRE` có thêm điều kiện: `NX` chỉ đặt khi chưa có TTL, `GT` chỉ khi TTL mới **dài hơn**, `LT` ngắn hơn.

### 4. TTL cho từng field

Từ Redis 7.4, mỗi **field** của hash có thể có TTL riêng:

```
> HSET sessions:42 phone tokenA laptop tokenB
> HEXPIRE sessions:42 3600 FIELDS 1 phone
> HTTL sessions:42 FIELDS 2 phone laptop      → 3600, -1        (-1: không hết hạn)
```

Redis 8.0 có `HSETEX` để đặt giá trị và TTL trong một lệnh; Redis 8.12 mở rộng ý tưởng này cho phần tử của set (`SEXPIRE`).

Dùng khi nhiều thứ thuộc về một chủ nhưng hết hạn khác nhau: các phiên đăng nhập của một khách trên nhiều thiết bị. Trước 7.4, người ta phải tách thành nhiều key và tự giữ một danh sách.

Hai lưu ý: `HSET` lại một field sẽ **xóa TTL của field đó**, và khi field cuối cùng hết hạn thì cả key biến mất.

---

## 📚 Phần C: Khi bộ nhớ đầy

### 5. Chính sách loại bỏ

Khi vượt `maxmemory`, trước mỗi lệnh ghi Redis tìm chỗ trống theo `maxmemory-policy`:

| Chính sách | Xóa gì | Dùng cho |
|---|---|---|
| `noeviction` | Không xóa; **lệnh ghi báo lỗi** `OOM` | Giỏ hàng, phiên, hàng đợi |
| `allkeys-lru` | Lâu rồi không dùng | Cache, mặc định tốt |
| `allkeys-lfu` | **Ít** được dùng | Cache có một nhóm key nổi bật hẳn |
| `volatile-lru`, `volatile-lfu` | Như trên, chỉ trong các key **có TTL** | Buộc phải trộn hai loại dữ liệu |
| `volatile-ttl` | Sắp hết hạn nhất | TTL phản ánh đúng độ quan trọng |
| `allkeys-random`, `volatile-random` | Ngẫu nhiên | Hiếm khi |
| `allkeys-lrm`, `volatile-lrm` (từ 8.6) | Lâu rồi không **ghi** | Dữ liệu hay đọc, lâu mới cập nhật |

**LRU hay LFU?** Một con bot quét qua 500.000 trang sách cũ, mỗi trang một lần. Với LRU, chúng đều là "vừa dùng" và đẩy những cuốn bán chạy ra ngoài. LFU nhớ **tần suất**, nên các trang chỉ được đọc một lần bị xóa trước.

Ba điều cần biết:
- Redis **lấy mẫu**: mỗi lần nhìn vài key (`maxmemory-samples`, mặc định 5) và chọn key tệ nhất trong đó. Kết quả gần đúng, và đủ tốt.
- `volatile-*` mà không còn key nào có TTL thì hành xử như `noeviction`.
- Từ 8.12, `BLESS SET` bảo vệ từng key khỏi bị loại bỏ. Nó có ích cho vài key đặc biệt, không thay được việc tách hai Redis.

**Theo dõi `evicted_keys`.** Với cache, vài lần loại bỏ là bình thường. Tăng liên tục và tỉ lệ trúng giảm theo thì cache quá nhỏ, hoặc đang chứa thứ không đáng chứa. Với Redis dữ liệu, con số này phải bằng 0.

### 6. Bao nhiêu bộ nhớ?

`maxmemory` tính dữ liệu, không tính mọi thứ tiến trình dùng. Phần thêm gồm:

| Phần thêm | Khi nào lớn |
|---|---|
| Phân mảnh | `mem_fragmentation_ratio` trên 1,5; bật `activedefrag` |
| Bản sao khi ghi đĩa (`fork`) | Ghi nhiều trong lúc tạo RDB/AOF: xấu nhất gần gấp đôi ([bài 13](13-persistence-backup.md)) |
| Bộ đệm cho replica và client | Client đọc chậm, Pub/Sub |

Vì vậy container 8 GB thì đặt `maxmemory` khoảng 5–6 GB cho Redis có ghi đĩa.

**Ước lượng:** mỗi key riêng lẻ có phần phụ trội vài chục byte tới khoảng 100 byte, chưa kể dữ liệu. Tài liệu của Redis cho con số một triệu cặp key–chuỗi nhỏ tốn khoảng 85 MB. Đừng tính trên giấy quá lâu; nạp 100.000 bản ghi thật rồi đo:

```
> MEMORY USAGE catalog:v3:book:7        → số byte của key này, tính cả phụ trội
> INFO memory                           → used_memory_human trước và sau khi nạp
```

**Ba cách giảm, theo thứ tự nên thử:**
1. **Bỏ dữ liệu không cần**: key mồ côi, TTL quá dài, trường JSON không ai đọc.
2. **Nén** JSON lớn ở phía ứng dụng (trên khoảng 1 KB, thường còn 1/4). Đổi lấy CPU, và không đọc được bằng mắt trong `redis-cli`.
3. **Gộp** nhiều giá trị nhỏ vào hash để dùng kiểu mã hóa gọn ([bài 3](03-data-structures.md), mục 7).

### 7. Big key

Một key chứa quá nhiều: chuỗi 20 MB, hash 5 triệu field. Nó gây hại theo ba cách: lệnh trên cả key chặn server, đọc nó chiếm băng thông của mọi người dùng chung kết nối, và trong Cluster nó dồn tải về **một** node mà không chia được.

Ngưỡng để ý: chuỗi trên 100 KB, tập trên 10.000 phần tử. Tìm bằng `redis-cli --memkeys` ([bài 2](02-setup-tools.md)).

| Big key | Chia thế nào |
|---|---|
| `carts` là một hash chứa mọi giỏ | Mỗi khách một key |
| `book:7:reviews` có 80.000 đánh giá | Theo trang: `book:7:reviews:0`, `:1`… |
| Danh sách người theo dõi 5 triệu phần tử | Theo nhóm băm: `followers:7:{hash(id) mod 64}` |
| JSON 20 MB "toàn bộ catalog" | Mỗi cuốn một key, và tự hỏi vì sao cần đọc cả catalog |

---

## 💻 Code

### Xóa theo tiền tố, không chặn server

`SCAN` đi qua kho key từng đoạn ngắn, trả về một con trỏ để đi tiếp. Nó **đảm bảo** trả về mọi key tồn tại suốt thời gian duyệt. Nó **không** đảm bảo: không trùng, hay có thấy những key được thêm hoặc xóa giữa chừng. Vì vậy việc bạn làm với mỗi key phải chịu được lặp lại.

`MATCH` lọc **sau khi** lấy: một lượt có thể trả về 0 kết quả dù chưa đi hết. Dừng khi con trỏ về 0, không dừng khi thấy rỗng. `COUNT` là gợi ý khối lượng mỗi lượt.

```csharp
public static class RedisMaintenance
{
    /// Trả về số key đã xóa. Dùng cho bảo trì, không dùng trong luồng xử lý request.
    public static async Task<long> DeleteByPrefixAsync(IConnectionMultiplexer redis, string prefix, CancellationToken ct = default)
    {
        ArgumentException.ThrowIfNullOrWhiteSpace(prefix);                    // tiền tố rỗng = xóa sạch
        var pattern = prefix.Replace("*", "\\*").Replace("?", "\\?").Replace("[", "\\[") + "*";
        var db = redis.GetDatabase();
        long deleted = 0;

        foreach (var server in redis.GetServers().Where(s => s is { IsConnected: true, IsReplica: false }))   // Cluster: đi từng master
        {
            var batch = new List<RedisKey>(500);
            await foreach (var key in server.KeysAsync(pattern: pattern, pageSize: 500).WithCancellation(ct))  // SCAN bên dưới
            {
                batch.Add(key);
                if (batch.Count < 500) continue;
                deleted += await UnlinkAsync(db, batch);
                await Task.Delay(10, ct);                                     // nhường cho traffic thật
            }
            deleted += await UnlinkAsync(db, batch);
        }
        return deleted;
    }

    private static async Task<long> UnlinkAsync(IDatabase db, List<RedisKey> keys)
    {
        var results = await Task.WhenAll(keys.Select(k => db.ExecuteAsync("UNLINK", k)));   // giải phóng ở nền
        keys.Clear();
        return results.Sum(r => (long)r);
    }
}
```

```java
@Component
@RequiredArgsConstructor
public class RedisMaintenance {
    private final StringRedisTemplate redis;

    public long deleteByPrefix(String prefix) {
        if (prefix == null || prefix.isBlank()) throw new IllegalArgumentException("Tiền tố rỗng sẽ xóa sạch Redis");
        String pattern = prefix.replaceAll("([*?\\[])", "\\\\$1") + "*";
        long deleted = 0;
        List<String> batch = new ArrayList<>(500);

        try (Cursor<String> cursor = redis.scan(ScanOptions.scanOptions().match(pattern).count(500).build())) {
            while (cursor.hasNext()) {
                batch.add(cursor.next());
                if (batch.size() == 500) {
                    deleted += redis.unlink(batch);
                    batch.clear();
                }
            }
        }
        return batch.isEmpty() ? deleted : deleted + redis.unlink(batch);
    }
}
```

**Tốt hơn cả là không cần xóa.** Khi phải thường xuyên "xóa hết cache của danh mục X", hãy đưa một **số thế hệ** vào key:

```
gen:category:5 = 17
catalog:v3:category:5:g17:page:1          ← mọi trang của danh mục 5 mang thế hệ 17

INCR gen:category:5                       → 18: toàn bộ trang cũ lập tức không ai đọc nữa, tự hết hạn sau
```

Một lệnh O(1) thay cho việc quét hàng triệu key. Cái giá là thêm một lần đọc số thế hệ, và bộ nhớ của bản cũ còn đó tới khi hết TTL.

### Báo cáo: ai đang dùng bộ nhớ?

Lấy mẫu key, gom theo tiền tố, và chỉ ra key không có TTL. Đây là chương trình đã giúp bookstore không phải mua gói 12 GB.

```csharp
public sealed record PrefixReport(string Prefix, int Keys, long Bytes, int WithoutTtl);

public static async Task<List<PrefixReport>> SampleAsync(IConnectionMultiplexer redis, int sampleSize = 20_000)
{
    var server = redis.GetServers().First(s => s.IsConnected);           // nên trỏ vào replica
    var db = redis.GetDatabase();
    var stats = new Dictionary<string, (int Keys, long Bytes, int NoTtl)>();

    var keys = new List<RedisKey>();
    await foreach (var k in server.KeysAsync(pageSize: 1_000))
    {
        keys.Add(k);
        if (keys.Count == sampleSize) break;
    }

    foreach (var chunk in keys.Chunk(200))
    {
        var info = await Task.WhenAll(chunk.Select(async k =>
        {
            var size = db.ExecuteAsync("MEMORY", "USAGE", k);
            var ttl = db.KeyTimeToLiveAsync(k);
            return (Key: k, Bytes: (long?)await size ?? 0, HasTtl: await ttl is not null);
        }));
        foreach (var (key, bytes, hasTtl) in info.Where(i => i.Bytes > 0))      // 0: key vừa hết hạn
        {
            // "catalog:v3:book:7" → "catalog:v3:book": bỏ phần cuối là định danh
            var name = (string)key!;
            var prefix = name.Contains(':') ? name[..name.LastIndexOf(':')] : name;
            var s = stats.GetValueOrDefault(prefix);
            stats[prefix] = (s.Keys + 1, s.Bytes + bytes, s.NoTtl + (hasTtl ? 0 : 1));
        }
    }
    return stats.Select(s => new PrefixReport(s.Key, s.Value.Keys, s.Value.Bytes, s.Value.NoTtl))
                .OrderByDescending(r => r.Bytes).ToList();
}
```

`SCAN` trả về key theo thứ tự của bảng băm nên 20.000 key đầu gần giống một mẫu ngẫu nhiên. Đủ để thấy tỉ lệ, không đủ để kết luận về một big key hiếm gặp; việc đó dành cho `--memkeys`.

---

## 🛒 Áp dụng vào bookstore

**Bảng key** trong tài liệu của mỗi service, một dòng cho mỗi loại:

| Key | Chủ | Redis | TTL | Mất thì sao |
|---|---|---|---|---|
| `catalog:v3:book:{id}` | Catalog | cache | 10 phút ± 20% | Đọc lại từ DB |
| `cart:{khách}` | Order | dữ liệu | 30 ngày, gia hạn khi dùng | Khôi phục từ PostgreSQL nếu đã đăng nhập |
| `sessions:{khách}` (field theo thiết bị) | Identity | dữ liệu | Theo field, 14 ngày | Đăng nhập lại |
| `rank:sales:{ngày}` | Analytics | dữ liệu | 15 ngày | Chạy script dựng lại |

**Kết quả sau khi dọn** (minh họa): 6 GB còn 2,1 GB. Không mua thêm gì.

**Ba việc để không lặp lại:**
1. Test trong CI: chạy bộ integration test, rồi quét Redis cache và **đỏ nếu có key không có TTL**.
2. Báo cáo theo tiền tố chạy hằng tuần, gửi cho chủ của từng tiền tố. Tiền tố không có trong bảng key là một cảnh báo.
3. Cảnh báo khi `used_memory` vượt 80% `maxmemory` ở Redis dữ liệu, vì chạm trần ở đó là khách không thêm được sách vào giỏ.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Key cache không có TTL | Rò bộ nhớ, dữ liệu cũ mãi | Luôn đặt TTL trong cùng lệnh; test kiểm tra |
| Đổi định dạng mà giữ tên key | Lỗi hàng loạt khi deploy | Phiên bản trong key |
| `KEYS … \| xargs DEL` | Chặn server | `SCAN` + `UNLINK`, hoặc số thế hệ |
| Dừng `SCAN` khi thấy trang rỗng | Bỏ sót | Dừng khi con trỏ về 0 |
| `maxmemory` bằng đúng RAM của container | Bị giết lúc ghi đĩa | Chừa 25–40% |
| `allkeys-*` cho giỏ hàng | Mất giỏ | `noeviction`, server riêng |
| Một key khổng lồ | Chặn, dồn tải | Chia nhỏ |
| `HSET` lại field mà quên TTL | Field sống mãi | `HSETEX`, hoặc đặt lại `HEXPIRE` |
| Email, từ khóa tìm kiếm nằm trong tên key | Lộ thông tin, key dài | Băm |

---

## 💼 Câu hỏi phỏng vấn

**1. Redis xóa key hết hạn như thế nào?**
<details><summary>Đáp án</summary>

Hai cơ chế: xóa khi có truy cập vào key đã quá hạn, và dọn chủ động theo chu kỳ bằng cách lấy mẫu ngẫu nhiên các key có TTL. Vì vậy client không đọc được dữ liệu quá hạn từ master, nhưng key không ai chạm tới có thể còn chiếm bộ nhớ một thời gian. Nhiều key hết hạn cùng lúc có thể gây tăng độ trễ, nên thêm độ lệch ngẫu nhiên vào TTL.
</details>

**2. LRU và LFU khác nhau thế nào? Khi nào chọn LFU?**
<details><summary>Đáp án</summary>

LRU loại key lâu không được truy cập nhất, LFU loại key được truy cập ít lần nhất, có giảm dần theo thời gian. LFU tốt hơn khi có một nhóm key phổ biến ổn định và có những đợt quét qua nhiều key chỉ dùng một lần, vì LRU sẽ để các key đó đẩy key phổ biến ra. Cả hai trong Redis đều là gần đúng dựa trên lấy mẫu.
</details>

**3. Xóa một triệu key theo tiền tố trên production thế nào?**
<details><summary>Đáp án</summary>

Duyệt bằng SCAN với MATCH và COUNT, xóa theo lô bằng UNLINK, có khoảng nghỉ giữa các lô; trên Cluster phải đi từng master. Không dùng KEYS vì chặn server. Nếu việc này lặp lại thường xuyên thì thiết kế lại: đưa phiên bản hoặc số thế hệ vào key để vô hiệu hóa bằng một lệnh và để key cũ tự hết hạn.
</details>

**4. Big key là gì, vì sao nguy hiểm?**
<details><summary>Đáp án</summary>

Key có giá trị rất lớn hoặc tập có rất nhiều phần tử. Lệnh đọc hoặc xóa cả key tốn O(n) và chặn luồng thực thi; truyền nó chiếm băng thông và làm chậm lệnh khác trên cùng kết nối; trong Cluster nó nằm trọn trên một node nên không cân bằng được. Tìm bằng --bigkeys, --memkeys; xử lý bằng chia nhỏ, lấy từng phần, dùng UNLINK.
</details>

**5. Deploy phiên bản mới đổi cấu trúc object trong cache. Làm sao không lỗi?**
<details><summary>Đáp án</summary>

Đưa phiên bản định dạng vào tên key, để code cũ và mới dùng key khác nhau trong lúc rolling update và khi quay lui. Ngoài ra khi đọc phải coi lỗi giải mã là cache miss chứ không phải lỗi của request. Cần dự trù tải tăng ở database vì cache của phiên bản mới bắt đầu trống.
</details>

**6. Vì sao không đặt `maxmemory` bằng RAM của máy?**
<details><summary>Đáp án</summary>

Vì giới hạn đó chỉ tính dữ liệu. Tiến trình còn cần thêm bộ nhớ cho phân mảnh, bộ đệm của client và replica, và nhất là bản sao trang nhớ khi fork để ghi RDB hoặc AOF, có thể tới gần gấp đôi khi ghi nhiều. Thiếu bộ nhớ thì hệ điều hành giết tiến trình. Thường chừa 25 tới 40 phần trăm.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Kiểm chứng từng hàng trong bảng "vô tình làm mất TTL" bằng `redis-cli`.
2. Tạo hash có ba field với ba TTL khác nhau; quan sát `HGETALL` và `EXISTS` khi từng field hết hạn.

**Trung bình**
3. Đặt `maxmemory 50mb`. Nạp 200.000 key, đọc lặp lại 1.000 key "nóng", rồi quét qua 200.000 key mới một lần. So số key nóng còn lại với `allkeys-lru` và `allkeys-lfu`.
4. Viết test integration quét Redis sau khi chạy và đỏ nếu có key cache không có TTL.

**Nâng cao**
5. Nạp 100.000 bản ghi thật của bạn theo ba cách: mỗi bản ghi một key JSON; mỗi bản ghi một hash; gộp 100 bản ghi vào một hash. Đo `used_memory` và thời gian đọc một bản ghi.
6. Cài cách vô hiệu hóa bằng số thế hệ cho trang danh mục. Viết ra điều gì xảy ra nếu chính key `gen:category:5` bị loại bỏ, và cách phòng.

---

## 🔗 Tài liệu tham khảo

- [Key eviction](https://redis.io/docs/latest/develop/reference/eviction/) · [EXPIRE](https://redis.io/docs/latest/commands/expire/) · [SCAN](https://redis.io/docs/latest/commands/scan/) · [HEXPIRE](https://redis.io/docs/latest/commands/hexpire/) · [HSETEX](https://redis.io/docs/latest/commands/hsetex/) · [BLESS SET](https://redis.io/docs/latest/commands/bless-set/)
- [Memory optimization](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/memory-optimization/) · [Redis FAQ: memory footprint](https://redis.io/docs/latest/develop/get-started/faq/)
