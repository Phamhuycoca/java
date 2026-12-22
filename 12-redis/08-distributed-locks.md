# Bài 8: Khóa phân tán ⭐

> Chuyên đề: Redis · [← Bài trước](07-counters-rate-limiting.md) · [Roadmap](ROADMAP.md) · [Bài sau →](09-pubsub-streams.md)

> **Bối cảnh:** Job đối soát doanh thu của bookstore chạy mỗi đêm trên một trong sáu pod, "giữ chỗ" bằng một khóa Redis hạn 30 giây. Một đêm, pod đang giữ khóa dừng 45 giây để dọn bộ nhớ. Khóa hết hạn, pod thứ hai lấy khóa và bắt đầu chạy. Pod thứ nhất tỉnh lại, **không hề biết** mình đã mất khóa, và ghi tiếp. Báo cáo gửi cho kế toán bị cộng hai lần. Tệ hơn, khi xong việc, pod thứ nhất `DEL` khóa, và xóa luôn khóa của pod thứ hai, nên pod thứ ba cũng vào. Mọi dòng code đều "đúng". Cái sai là niềm tin rằng: *tôi đã lấy được khóa, vậy bây giờ tôi đang giữ khóa*.

## 🎯 Mục tiêu

- Viết khóa Redis đúng: lấy nguyên tử, có **token**, mở an toàn, **gia hạn**.
- Giải thích vì sao khóa có thời hạn **không bao giờ** chắc chắn hoàn toàn.
- Phân biệt khóa để **đỡ tốn công** và khóa để **đúng dữ liệu**.
- Dùng **fencing token** để nơi ghi dữ liệu tự bảo vệ mình.
- Hiểu Redlock và cuộc tranh luận quanh nó.
- Biết khi nào nên dùng PostgreSQL, hoặc **không cần khóa**.

## 🧰 Chuẩn bị

- Script và `SET … NX` ở [bài 6](06-pipeline-transaction-lua.md), TTL ở [bài 4](04-keys-ttl-memory.md).

---

## 📚 Lý thuyết

### 1. Trước hết: có cần khóa không?

| Bài toán | Thay cho khóa |
|---|---|
| Không tạo hai đơn cho một lần bấm | Khóa **duy nhất** trong database, mã yêu cầu |
| Hai người cùng sửa một dòng | Cột `version`, khóa lạc quan |
| Không bán quá tồn kho | `UPDATE … WHERE on_hand - reserved >= n`, hoặc script ([bài 6](06-pipeline-transaction-lua.md)) |
| Nhiều worker chia nhau việc | `SELECT … FOR UPDATE SKIP LOCKED`, hoặc hàng đợi |
| Job chạy hai lần gây hại | Làm cho job **chạy lại được** |

Những cách này an toàn hơn vì điều kiện được kiểm tra **ngay tại nơi ghi dữ liệu**. Khóa phân tán kiểm tra ở một nơi, rồi ghi ở nơi khác, và mọi rắc rối của bài này nằm trong khoảng cách đó.

### 2. Khóa để làm gì?

| | Khóa để **đỡ tốn công** | Khóa để **đúng** |
|---|---|---|
| Hai người cùng vào thì | Tốn thêm tiền, chậm | **Sai dữ liệu**, mất tiền |
| Ví dụ | Chỉ một pod làm mới cache ([bài 5](05-caching-patterns.md)); không gửi hai báo cáo giống nhau | Trừ tiền, đối soát, cấp số hóa đơn |
| Một Redis có đủ không? | **Đủ** | **Không**. Cần thêm hàng rào ở nơi ghi |

Hãy trả lời câu này trước khi viết dòng code nào. Phần lớn nhu cầu thật thuộc cột trái.

### 3. Khóa đúng cách với một Redis

```
> SET lock:report:2026-12-22 3f9c-token NX PX 30000
OK            đã lấy được
(nil)         người khác đang giữ
```

| Thành phần | Thiếu nó thì |
|---|---|
| `NX` và `PX` **trong một lệnh** | `SETNX` rồi `EXPIRE`: chết ở giữa là khóa mãi mãi |
| **Token** ngẫu nhiên | Không phân biệt được khóa của mình với khóa của người khác |
| Mở khóa **có kiểm tra** token | Xóa nhầm khóa của người khác, như trong Bối cảnh |
| Gia hạn khi còn làm việc | Việc dài hơn dự kiến là mất khóa |

Mở khóa phải là một thao tác nguyên tử: `DELEX lock:… IFEQ token` từ Redis 8.4, hoặc script:

```lua
if redis.call('GET', KEYS[1]) == ARGV[1] then return redis.call('DEL', KEYS[1]) end
return 0
```

**Chọn thời hạn bao lâu?** Ngắn thì dễ mất khóa giữa chừng, dài thì khi pod chết người khác phải chờ lâu. Cách thường dùng: hạn 30 giây, và một luồng nền **gia hạn** mỗi 10 giây chừng nào việc còn chạy. Pod chết thì luồng gia hạn chết theo, và khóa tự mở sau tối đa 30 giây.

### 4. Vì sao vẫn chưa đủ?

```
Pod A                                   Redis                 Pod B
lấy khóa, hạn 30 s ───────────────────▶ khóa của A
  ⏸ dừng 45 s (dọn rác, máy ảo bị
     tạm ngưng, mạng tắc)               hết hạn ─────────────▶ lấy khóa
                                                               ghi dữ liệu
  ▶ tỉnh lại, tin là còn khóa
  ghi dữ liệu    ← SAI
```

Luồng gia hạn không cứu được: nó dừng cùng với pod. Kiểm tra "còn khóa không?" ngay trước khi ghi cũng không: pod có thể dừng **giữa** lúc kiểm tra và lúc ghi. Đây không phải lỗi của Redis. **Mọi** khóa có thời hạn, trên mọi hệ thống, đều như vậy. Và khóa không có thời hạn thì treo mãi khi người giữ chết.

Đường thứ hai để có hai người giữ: **chuyển node**. Redis sao chép bất đồng bộ. A lấy khóa trên master; master chết trước khi kịp sao chép; replica lên thay, không biết gì về khóa đó; B lấy khóa ([bài 14](14-replication-sentinel-cluster.md)).

### 5. Fencing token: để nơi ghi tự bảo vệ

Mỗi lần cấp khóa kèm một **số tăng dần**. Nơi ghi dữ liệu nhớ số lớn nhất đã thấy, và từ chối số nhỏ hơn:

```
A lấy khóa, số 33     ⏸ dừng …
                                     B lấy khóa, số 34 → ghi kèm số 34 ✅ nơi ghi nhớ 34
A tỉnh lại, ghi kèm số 33 → nơi ghi: 33 < 34, TỪ CHỐI ✅
```

```sql
UPDATE daily_reports
SET total = 125000000, fence = 33
WHERE day = '2026-12-22' AND fence <= 33;        -- 0 dòng: đã có người mới hơn, dừng lại
```

Khóa lúc này chỉ còn là tối ưu. **Sự đúng đắn nằm ở điều kiện trong câu `UPDATE`.** Nếu nơi ghi không kiểm tra được số (gửi email, gọi API của đối tác không hỗ trợ), thì không có khóa nào bảo vệ được nó; chỉ còn cách làm cho thao tác đó gọi lại được bằng mã yêu cầu.

Số lấy từ đâu? `INCR` trong Redis là đủ cho phần lớn trường hợp. Nhưng nếu Redis mất dữ liệu khi chuyển node, bộ đếm có thể **lùi lại**. Cần chắc chắn thì lấy từ sequence của PostgreSQL, hoặc từ hệ thống đồng thuận như etcd.

### 6. Redlock

Thuật toán do tác giả Redis đề xuất: lấy khóa trên **đa số** của 5 Redis **độc lập** (không sao chép cho nhau), trong một thời gian ngắn hơn nhiều so với hạn khóa. Mục đích là chịu được một node chết mà không mất khóa.

Martin Kleppmann chỉ ra rằng nó vẫn không giải quyết được vấn đề ở mục 4 (tiến trình dừng), còn dựa vào giả định đồng hồ các máy chạy đều nhau, và không cấp fencing token. Antirez phản biện rằng kiểm tra thời gian sau khi lấy khóa loại bỏ phần lớn trường hợp, và nhiều tài nguyên không thể kiểm tra fencing token được.

Kết luận thực dụng:

| Cần | Dùng |
|---|---|
| Đỡ tốn công | **Một** Redis. Redlock là quá mức |
| Đúng dữ liệu, dữ liệu ở PostgreSQL | Khóa của **chính PostgreSQL**, hoặc điều kiện trong câu ghi |
| Đúng, và không có database làm chỗ dựa | etcd, ZooKeeper, kèm fencing token |

### 7. Khóa của PostgreSQL

Khi dữ liệu cần bảo vệ nằm trong PostgreSQL, dùng luôn khóa của nó:

```sql
BEGIN;
SELECT pg_try_advisory_xact_lock(hashtext('report:2026-12-22'));     -- true: lấy được
-- … làm việc và ghi trong CÙNG transaction …
COMMIT;                                                              -- khóa tự mở
```

Khóa và dữ liệu nằm chung một nơi. Mất kết nối thì transaction bị hủy, khóa mở, và **mọi thứ đã ghi cũng bị hủy theo**. Trường hợp "mất khóa mà vẫn ghi được" không tồn tại.

Đổi lại: giữ một kết nối suốt thời gian làm việc, nên không hợp với việc dài hàng giờ, và PgBouncer ở chế độ transaction chỉ dùng được loại `xact` như trên. `hashtext` có thể trùng giữa hai chuỗi khác nhau; hậu quả chỉ là chờ nhau oan.

---

## 💻 Code

### Script lấy khóa và cấp số

```lua
-- acquire.lua · KEYS: khóa, bộ đếm · ARGV: token, hạn (mili giây). Trả về số fencing, hoặc 0 nếu không lấy được
if redis.call('SET', KEYS[1], ARGV[1], 'NX', 'PX', ARGV[2]) then
  return redis.call('INCR', KEYS[2])
end
return 0
```

```lua
-- renew.lua · KEYS: khóa · ARGV: token, hạn
if redis.call('GET', KEYS[1]) == ARGV[1] then return redis.call('PEXPIRE', KEYS[1], ARGV[2]) end
return 0
```

### C#

```csharp
/// Khóa tự gia hạn. Lost bị hủy khi không còn CHẮC là mình giữ khóa.
public sealed class RedisLock : IAsyncDisposable
{
    private readonly IDatabase _db;
    private readonly RedisKey _key;
    private readonly RedisValue _token;
    private readonly TimeSpan _ttl;
    private readonly CancellationTokenSource _lost = new(), _stop = new();
    private readonly Task _renewal;

    public long Fence { get; }
    public CancellationToken Lost => _lost.Token;

    private RedisLock(IDatabase db, RedisKey key, RedisValue token, TimeSpan ttl, long fence, long acquiredAt)
    {
        (_db, _key, _token, _ttl, Fence) = (db, key, token, ttl, fence);
        _renewal = RenewLoopAsync(acquiredAt);
    }

    public static async Task<RedisLock?> TryAcquireAsync(IDatabase db, string resource, TimeSpan ttl)
    {
        RedisKey key = $"lock:{{{resource}}}", counter = $"fence:{{{resource}}}";
        RedisValue token = Guid.NewGuid().ToString("N");
        var before = Stopwatch.GetTimestamp();                      // tính hạn từ TRƯỚC khi gửi, không phải sau khi nhận
        var fence = (long)await db.ScriptEvaluateAsync(Scripts.Load("acquire.lua"), [key, counter], [token, (long)ttl.TotalMilliseconds]);
        return fence == 0 ? null : new RedisLock(db, key, token, ttl, fence, before);
    }

    private async Task RenewLoopAsync(long lastConfirmed)
    {
        try
        {
            while (true)
            {
                await Task.Delay(_ttl / 3, _stop.Token);
                var before = Stopwatch.GetTimestamp();
                try
                {
                    var ok = (long)await _db.ScriptEvaluateAsync(Scripts.Load("renew.lua"), [_key], [_token, (long)_ttl.TotalMilliseconds]);
                    if (ok == 0) { await _lost.CancelAsync(); return; }     // khóa đã hết hạn hoặc thuộc người khác
                    lastConfirmed = before;
                }
                catch (Exception ex) when (ex is RedisException or TimeoutException)
                {
                    // Không hỏi được Redis: còn hạn thì thử lại, gần hết hạn thì coi như đã mất
                    if (Stopwatch.GetElapsedTime(lastConfirmed) > _ttl * 0.8) { await _lost.CancelAsync(); return; }
                }
            }
        }
        catch (OperationCanceledException) { }
    }

    public async ValueTask DisposeAsync()
    {
        await _stop.CancelAsync();
        await _renewal;
        try { await _db.ScriptEvaluateAsync(Scripts.Load("release.lua"), [_key], [_token]); }
        catch (Exception ex) when (ex is RedisException or TimeoutException) { }        // khóa sẽ tự hết hạn
        _lost.Dispose();
        _stop.Dispose();
    }
}
```

```csharp
await using var l = await RedisLock.TryAcquireAsync(db, "report:2026-12-22", TimeSpan.FromSeconds(30));
if (l is null) return;                                              // pod khác đang làm

using var cts = CancellationTokenSource.CreateLinkedTokenSource(stoppingToken, l.Lost);
var total = await ComputeAsync(day, cts.Token);                     // dừng sớm khi mất khóa

var updated = await sales.Database.ExecuteSqlAsync($"""
    UPDATE daily_reports SET total = {total}, fence = {l.Fence}
    WHERE day = {day} AND fence <= {l.Fence}
    """, cts.Token);
if (updated == 0) log.LogWarning("Đã có lượt chạy mới hơn, bỏ kết quả này");
```

`Lost` giúp **dừng sớm** để đỡ phí công. Thứ bảo vệ dữ liệu là `fence` trong câu `UPDATE`.

### Java

```java
/** Khóa tự gia hạn. isLost() trả về true khi không còn CHẮC là mình giữ khóa. */
public final class RedisLock implements AutoCloseable {
    private static final RedisScript<Long> ACQUIRE = RedisScript.of(new ClassPathResource("redis/acquire.lua"), Long.class);
    private static final RedisScript<Long> RENEW = RedisScript.of(new ClassPathResource("redis/renew.lua"), Long.class);
    private static final RedisScript<Long> RELEASE = RedisScript.of(new ClassPathResource("redis/release.lua"), Long.class);

    private final StringRedisTemplate redis;
    private final String key, token;
    private final long fence, ttlMs;
    private final ScheduledFuture<?> renewal;
    private volatile long lastConfirmed;
    private volatile boolean lost;

    private RedisLock(StringRedisTemplate redis, ScheduledExecutorService timer, String key, String token,
                      long fence, long ttlMs, long acquiredAt) {
        this.redis = redis; this.key = key; this.token = token;
        this.fence = fence; this.ttlMs = ttlMs; this.lastConfirmed = acquiredAt;
        this.renewal = timer.scheduleWithFixedDelay(this::renew, ttlMs / 3, ttlMs / 3, TimeUnit.MILLISECONDS);
    }

    public static Optional<RedisLock> tryAcquire(StringRedisTemplate redis, ScheduledExecutorService timer,
                                                 String resource, Duration ttl) {
        String key = "lock:{" + resource + "}", token = UUID.randomUUID().toString();
        long before = System.nanoTime();
        Long fence = redis.execute(ACQUIRE, List.of(key, "fence:{" + resource + "}"), token, String.valueOf(ttl.toMillis()));
        return fence == null || fence == 0 ? Optional.empty()
                : Optional.of(new RedisLock(redis, timer, key, token, fence, ttl.toMillis(), before));
    }

    private void renew() {
        long before = System.nanoTime();
        try {
            if (!Long.valueOf(1).equals(redis.execute(RENEW, List.of(key), token, String.valueOf(ttlMs)))) markLost();
            else lastConfirmed = before;
        } catch (DataAccessException e) {
            if (elapsedMs() > ttlMs * 0.8) markLost();
        }
    }

    private void markLost() { lost = true; renewal.cancel(false); }
    private long elapsedMs() { return (System.nanoTime() - lastConfirmed) / 1_000_000; }

    public long fence() { return fence; }
    public boolean isLost() { return lost || elapsedMs() >= ttlMs; }      // đúng cả khi chính luồng gia hạn bị kẹt

    @Override public void close() {
        renewal.cancel(false);
        try { redis.execute(RELEASE, List.of(key), token); }
        catch (DataAccessException e) { /* khóa sẽ tự hết hạn */ }
    }
}
```

`renewal.cancel` trong `markLost` có thể chạy trước khi trường `renewal` được gán nếu hạn cực ngắn; với hạn từ vài giây trở lên thì không xảy ra.

**Trong dự án thật, dùng thư viện:** `DistributedLock.Redis` cho .NET, **Redisson** cho Java (có gia hạn tự động, và `RFencedLock` cấp số fencing). Đọc hiểu đoạn code trên để biết thư viện làm gì, và **không** làm gì cho bạn.

---

## 🛒 Áp dụng vào bookstore

| Việc | Loại | Giải pháp |
|---|---|---|
| Làm mới cache | Đỡ tốn công | Khóa Redis, không gia hạn, hạn 10 giây |
| Đối soát doanh thu hằng đêm | **Đúng** | Khóa Redis để đỡ chạy trùng, **cộng** `fence` trong câu ghi |
| Cấp số hóa đơn liên tục, không nhảy số | **Đúng** | Khóa dòng trong PostgreSQL. Không dùng Redis |
| Gửi bản tin tuần | Đúng, ra bên ngoài | Bảng `newsletter_sent (user, tuần)` có khóa duy nhất, mã yêu cầu cho nhà cung cấp email |
| Xử lý đơn chờ | Nhiều worker | `FOR UPDATE SKIP LOCKED` |

Khi soát lại, team tìm thấy 11 chỗ dùng khóa Redis. Bảy chỗ được **xóa hẳn**, thay bằng ràng buộc duy nhất hoặc câu ghi có điều kiện. Code ngắn đi, và một loại lỗi biến mất.

**Theo dõi:** thời gian giữ khóa theo từng loại (gần bằng hạn là dấu hiệu xấu), số lần không lấy được, số lần `Lost`, và số lần câu ghi trả về 0 dòng vì `fence`. Con số cuối khác 0 nghĩa là **đã có** hai người cùng nghĩ mình giữ khóa, và hàng rào vừa cứu bạn.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| `SETNX` rồi `EXPIRE` | Khóa treo mãi | `SET … NX PX` |
| `DEL` không kiểm tra token | Mở khóa của người khác | Script hoặc `DELEX … IFEQ` |
| Tin rằng lấy được khóa là đang giữ khóa | Hai người cùng ghi | Fencing ở nơi ghi |
| Hạn thật dài "cho chắc" | Pod chết là chờ cả giờ | Hạn ngắn, có gia hạn |
| Tính hạn từ lúc nhận trả lời | Tưởng còn hạn khi đã hết | Tính từ trước khi gửi |
| Giữ khóa Redis bao quanh transaction | Khóa mở trước khi commit | Khóa của PostgreSQL |
| Redlock cho việc đỡ tốn công | Vận hành 5 Redis không cần thiết | Một Redis |
| Dùng khóa thay cho ràng buộc duy nhất | Dữ liệu trùng khi khóa hỏng | Ràng buộc trong database |
| Vòng lặp thử lại không nghỉ | Redis quá tải | Nghỉ ngẫu nhiên tăng dần, có giới hạn |

---

## 💼 Câu hỏi phỏng vấn

**1. Viết khóa phân tán bằng Redis thế nào cho đúng?**
<details><summary>Đáp án</summary>

Lấy bằng SET key token NX PX ttl trong một lệnh; token ngẫu nhiên duy nhất cho mỗi lần lấy. Mở bằng thao tác nguyên tử so token rồi mới xóa. Gia hạn định kỳ khi việc còn chạy, cũng có kiểm tra token, và báo cho công việc dừng khi gia hạn thất bại. Nếu khóa bảo vệ tính đúng đắn của dữ liệu thì cần thêm fencing token ở nơi ghi.
</details>

**2. Vì sao có thời hạn rồi mà vẫn có thể hai tiến trình cùng vào vùng găng?**
<details><summary>Đáp án</summary>

Tiến trình giữ khóa có thể dừng lâu hơn thời hạn do dọn rác, máy ảo tạm ngưng hoặc mạng trễ. Khóa hết hạn, tiến trình khác vào, rồi tiến trình đầu tỉnh lại và tiếp tục ghi mà không biết đã mất khóa. Kiểm tra trước khi ghi cũng không loại trừ được vì có thể dừng giữa kiểm tra và ghi. Ngoài ra Redis chuyển node có thể làm mất khóa vừa cấp.
</details>

**3. Fencing token là gì?**
<details><summary>Đáp án</summary>

Một số tăng dần được cấp mỗi lần lấy khóa. Client gửi kèm số này khi ghi, và nơi lưu trữ từ chối yêu cầu có số nhỏ hơn số lớn nhất đã thấy. Nhờ vậy tiến trình cũ tỉnh lại không ghi đè được. Với database, có thể cài bằng điều kiện trong câu UPDATE. Cần nơi ghi hỗ trợ kiểm tra; nếu không thì phải làm thao tác idempotent.
</details>

**4. Redlock giải quyết gì, bị phê bình ở điểm nào?**
<details><summary>Đáp án</summary>

Nó lấy khóa trên đa số các Redis độc lập để không mất khóa khi một node chết, điều mà một master với replica bất đồng bộ không bảo đảm. Bị phê bình vì phụ thuộc giả định về thời gian và đồng hồ, không ngăn được trường hợp tiến trình dừng quá hạn, và không có fencing token. Nếu chỉ để tránh làm trùng thì một Redis là đủ; nếu cần đúng tuyệt đối thì nên dùng hệ thống đồng thuận hoặc khóa của database.
</details>

**5. Job chạy trên nhiều pod, chỉ được chạy một lần mỗi đêm. Bạn làm thế nào?**
<details><summary>Đáp án</summary>

Trước hết làm job chạy lại được, để chạy hai lần không gây hại. Sau đó dùng một bảng ghi nhận lượt chạy với khóa duy nhất theo ngày, hoặc advisory lock của PostgreSQL, hoặc khóa Redis để tránh chạy trùng. Kết quả được ghi có điều kiện theo số lượt. Trên Kubernetes có thể dùng CronJob, nhưng nó cũng không bảo đảm đúng một lần.
</details>

**6. Khi nào chọn khóa PostgreSQL thay vì Redis?**
<details><summary>Đáp án</summary>

Khi dữ liệu cần bảo vệ nằm trong chính PostgreSQL và công việc ngắn: khóa và dữ liệu cùng transaction nên mất khóa đồng nghĩa với hủy thay đổi, không có khoảng hở. Redis phù hợp khi tài nguyên không nằm trong database, cần lấy khóa rất thường xuyên với độ trễ thấp, hoặc chỉ để tránh làm trùng.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Cho hai tiến trình tranh một khóa hạn 5 giây, tiến trình đầu ngủ 8 giây trong vùng găng. Quan sát hai tiến trình cùng ở trong. Khi nó `DEL` không kiểm tra token thì sao?
2. Liệt kê mọi chỗ dùng khóa phân tán trong một dự án bạn biết. Mỗi chỗ là "đỡ tốn công" hay "đúng dữ liệu"? Chỗ nào thay được bằng ràng buộc duy nhất?

**Trung bình**
3. Thêm cột `fence` vào bài 1 và chứng minh lần ghi muộn bị từ chối.
4. Viết job hằng đêm bằng `pg_try_advisory_xact_lock`, kill nó giữa chừng, và xác nhận không có gì được ghi dở.

**Nâng cao**
5. Dựng master và replica, tạm ngưng sao chép, lấy khóa trên master, rồi đưa replica lên thay. Chứng minh khóa được cấp hai lần. Thử lại với `WAIT 1 100` sau khi lấy khóa: cải thiện được gì, và còn sót gì?
6. Đọc bài của Kleppmann và phản biện của Antirez. Viết nửa trang: với hệ thống của bạn, lập luận nào áp dụng, và bạn chọn gì?

---

## 🔗 Tài liệu tham khảo

- [Redis: Distributed locks](https://redis.io/docs/latest/develop/clients/patterns/distributed-locks/) · [DELEX](https://redis.io/docs/latest/commands/delex/)
- Martin Kleppmann: [How to do distributed locking](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html) · Antirez: [Is Redlock safe?](https://antirez.com/news/101)
- PostgreSQL: [Advisory locks](https://www.postgresql.org/docs/current/explicit-locking.html#ADVISORY-LOCKS)
- Thư viện: [DistributedLock (.NET)](https://github.com/madelson/DistributedLock) · [Redisson locks](https://redisson.pro/docs/data-and-services/locks-and-synchronizers/)
