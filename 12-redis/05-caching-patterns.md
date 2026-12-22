# Bài 5: Cache đúng cách ⭐

> Chuyên đề: Redis · [← Bài trước](04-keys-ttl-memory.md) · [Roadmap](ROADMAP.md) · [Bài sau →](06-pipeline-transaction-lua.md)

> **Bối cảnh:** Lớp cache của trang sách trông không thể sai: đọc Redis, không có thì đọc PostgreSQL rồi ghi vào Redis; khi sửa giá thì cập nhật PostgreSQL rồi xóa key. Vậy mà một cuốn hiển thị giá cũ suốt **sáu tiếng** sau khi đã sửa, và xóa cache bằng tay thì hết. Tuần sau, 10h sáng, key của trang chủ hết hạn đúng lúc có 2.000 request. Cả 2.000 cùng thấy "không có trong cache", cùng chạy một truy vấn 3 giây, và PostgreSQL gục. Người trực khởi động lại Redis cho chắc, làm **mọi** key trống cùng lúc. Lần này database không gượng dậy được trong 25 phút. Cache-aside có bốn dòng code. Những cách nó hỏng thì dài hơn thế.

## 🎯 Mục tiêu

- Giải thích **cuộc đua** làm dữ liệu cũ nằm lại trong cache, và các mức độ khắc phục.
- Quyết định khi ghi thì **xóa hay cập nhật** cache, và làm lúc nào.
- Chống **stampede** (dồn dập khi hết hạn), **penetration** (hỏi thứ không tồn tại), **avalanche** (hết hạn hàng loạt).
- Xử lý **hot key** bằng cache hai tầng.
- Thiết kế để Redis hỏng thì hệ thống **chậm đi**, không chết theo.
- Biết khi nào không nên cache.

## 🧰 Chuẩn bị

- Cache-aside cơ bản: [Spring bài 8](../02-spring-boot/08-caching.md), [ASP.NET Core bài 9](../08-aspnet-core/09-caching-rate-limit.md).
- TTL và đặt tên key ở [bài 4](04-keys-ttl-memory.md).

---

## 📚 Phần A: Cache nói sai

### 1. Cuộc đua kinh điển

```
      Request A (đọc)                     Request B (sửa giá)
 1    GET book:7 → không có
 2    SELECT … → giá 79.000
 3                                        UPDATE giá = 69.000; COMMIT
 4                                        DEL book:7            (chưa có gì để xóa)
 5    SET book:7 = 79.000   ← ghi giá CŨ vào cache, SAU khi đã xóa
```

Mỗi bên đều làm đúng phần mình. Kết quả là giá cũ nằm trong cache tới khi **hết TTL**. TTL của bookstore khi đó là 6 giờ. Nếu key không có TTL, hoặc mỗi lần đọc lại gia hạn, thì dữ liệu sai **sống mãi**.

Cửa sổ của cuộc đua là khoảng giữa bước 2 và bước 5. Bình thường vài mili giây. Nhưng nó giãn ra khi database chậm, khi pod dừng để dọn rác, và khi bước 2 đọc từ **replica** đang trễ vài giây; trường hợp cuối này xảy ra hằng ngày.

### 2. Bốn mức khắc phục

| Mức | Cách | Còn lại gì |
|---|---|---|
| **1** | TTL ngắn | Sai tối đa bằng TTL. Rẻ nhất, và đủ cho phần lớn dữ liệu |
| **2** | Xóa **hai lần**: ngay sau commit, và lần nữa sau 1–2 giây | Đua chỉ còn khi khoảng đọc–ghi dài hơn thời gian chờ |
| **3** | **Ghi có phiên bản**: cache từ chối bản cũ hơn bản đang có | Gần như hết, cần cột version |
| **4** | Xóa cache từ **log của database** (CDC, [Kafka bài 12](../10-kafka/12-outbox-cdc-connect.md)) | Không sót lần sửa nào, kể cả sửa bằng SQL tay. Vẫn cần mức 1 |

Mức 1 luôn phải có, vì nó là **giới hạn trên** của mọi sai sót bạn chưa nghĩ ra. Hãy chọn TTL bằng câu hỏi: "người dùng thấy dữ liệu cũ bao lâu thì thành vấn đề?".

### 3. Xóa hay cập nhật?

Khi dữ liệu đổi, **xóa** key là lựa chọn mặc định:

| | Xóa key | Ghi giá trị mới |
|---|---|---|
| Hai lần sửa đua nhau | Không sao, lần đọc sau lấy từ DB | Bản cũ có thể ghi đè bản mới, trừ khi có phiên bản |
| Dữ liệu ít ai đọc | Không tốn gì | Tốn công ghi thứ không ai đọc |
| Dữ liệu ghép từ nhiều bảng | Chỉ cần biết key nào | Phải tính lại |
| Ngay sau khi sửa | Một lượt miss | Có sẵn |

**Và xóa lúc nào?**
- **Sau** khi commit, không phải trước. Xóa trước khi commit thì request khác kịp nạp lại giá trị cũ.
- **Ngoài** transaction. Xóa trong transaction rồi transaction bị rollback thì vô hại, nhưng xóa **trước** khi commit xong thì quay lại lỗi trên. Spring có `@TransactionalEventListener(phase = AFTER_COMMIT)`; EF Core thì gọi sau `CommitAsync`.
- **Xóa có thể thất bại.** Redis chớp mạng đúng lúc đó thì cache sai tới hết TTL. Dữ liệu quan trọng thì ghi việc xóa vào outbox, hoặc dùng mức 4.

### 4. Có những thứ không nên cache

Số dư ví, tồn kho lúc **thanh toán**, quyền truy cập vừa bị thu hồi. Hiển thị thì có thể lấy từ cache. **Ra quyết định** thì đọc nguồn sự thật.

Giá trên trang sách lấy từ cache, trễ 5 phút cũng được. Giá lúc bấm "Đặt hàng" đọc từ PostgreSQL, và nếu khác với giá khách đã thấy thì hỏi lại khách.

---

## 📚 Phần B: Cache đánh sập database

### 5. Stampede: hết hạn đúng lúc đông

Key nóng hết hạn, mọi request cùng thấy miss, cùng tính lại. Ba cách, có thể kết hợp:

| Cách | Hoạt động | Đánh đổi |
|---|---|---|
| **Một người đi lấy** | Ai giành được khóa thì đọc DB; người khác chờ kết quả | Người chờ bị chậm |
| **Làm mới trước khi hết hạn** | Mỗi giá trị có hạn mềm. Quá hạn mềm: một người đi làm mới ở nền, mọi người vẫn nhận bản **hơi cũ** | Trả dữ liệu cũ thêm vài giây |
| Làm mới theo lịch | Job nạp lại vài key biết trước là nóng | Chỉ cho vài key |

Cách thứ hai tốt nhất cho dữ liệu nóng: không ai phải chờ, database chỉ nhận một truy vấn. Phần code bên dưới làm cả cách một và cách hai.

Lưu ý phạm vi của công cụ có sẵn: `HybridCache` của .NET và `@Cacheable(sync = true)` của Spring gom request **trong một tiến trình**. Có 20 pod thì vẫn có thể có 20 truy vấn. Thường vậy là đủ: 20 không phải 2.000.

### 6. Penetration: hỏi thứ không tồn tại

`/books/999999999` không có trong database, nên không có gì để cache, nên **mỗi** request đều đi thẳng tới database. Bot dò ID tạo ra đúng loại tải này.

- Cache cả câu trả lời "không có", với TTL ngắn (30–60 giây).
- Kiểm tra định dạng đầu vào trước khi hỏi.
- Lượng ID lạ quá lớn thì cache âm cũng làm đầy bộ nhớ; dùng Bloom filter ([bài 10](10-special-structures.md)) và giới hạn tốc độ ([bài 7](07-counters-rate-limiting.md)).

### 7. Avalanche: trống hàng loạt

Hai nguyên nhân:
- **Hết hạn cùng lúc.** Nạp 100.000 key lúc 2h sáng với TTL đúng 8 giờ thì 10h chúng cùng biến mất. Thêm **độ lệch ngẫu nhiên** ±10–20%.
- **Redis trống.** Khởi động lại, chuyển sang node mới, đổi phiên bản key. Tỉ lệ trúng rơi từ 95% về 0%, và database nhận **gấp 20 lần** tải thường ngày.

Trường hợp thứ hai cần giới hạn số truy vấn đồng thời xuống database, để hệ thống nóng dần lên thay vì sập. Thà 30% request nhận lỗi trong hai phút, còn hơn 100% nhận lỗi trong 25 phút. Và "khởi động lại Redis cho chắc" không bao giờ là một bước chữa cháy.

### 8. Hot key và cache hai tầng

Trang của một cuốn sách được nhắc trên truyền hình: 50.000 request mỗi giây vào **một** key. Redis Cluster không giúp được, vì một key chỉ nằm trên một node.

```
request → [ bộ nhớ của pod: 5 giây ] → [ Redis: 10 phút ] → PostgreSQL
              L1, mỗi pod một bản          L2, dùng chung
```

L1 vài giây biến 50.000 lượt mỗi giây thành khoảng 4 lượt mỗi giây với 20 pod. Cái giá là các pod **lệch nhau** trong vài giây đó. Với TTL rất ngắn thì không cần làm gì thêm. Muốn L1 lâu hơn thì phải báo cho các pod biết khi có thay đổi:
- Phát tin qua Pub/Sub để mọi pod xóa L1 ([bài 9](09-pubsub-streams.md)). Tin có thể mất, nên vẫn cần TTL.
- **Client-side caching**: Redis tự nhớ client nào đã đọc key nào và báo khi key đổi (cần RESP3). Lettuce và một số client khác hỗ trợ.

`HybridCache` của .NET là cache hai tầng làm sẵn. Bên Java, ghép Caffeine với Redis.

### 9. Khi Redis hỏng

Cache hỏng thì chỉ được phép làm hệ thống **chậm**, không được làm nó **chết**:

1. **Timeout ngắn** (100–500 ms, [bài 2](02-setup-tools.md)).
2. **Mọi lỗi Redis khi đọc cache = cache miss.** Bắt lỗi, ghi metric, đi tiếp. Lỗi giải mã JSON cũng vậy.
3. **Ngắt mạch**: lỗi liên tiếp thì bỏ qua Redis vài giây, để không cộng 500 ms vào mỗi request.
4. **Chặn cửa database**: khi Redis mất, toàn bộ tải dồn xuống. Giới hạn số truy vấn đồng thời.

Bước 4 là bước hay thiếu, và thiếu nó thì ba bước trên chỉ chuyển sự cố từ Redis sang PostgreSQL.

---

## 💻 Code

Cả hai bản dưới đây dùng chung một định dạng: `<hạn mềm, mili giây>\n<dữ liệu>`. Phần dữ liệu rỗng nghĩa là "database trả lời không có".

### C#

```csharp
public sealed record CachePolicy(TimeSpan Fresh, TimeSpan Stale, TimeSpan? Negative = null)
{
    public TimeSpan NegativeTtl => Negative ?? TimeSpan.FromSeconds(30);
}

public sealed class BookstoreCache(IConnectionMultiplexer redis, ILogger<BookstoreCache> log)
{
    private static readonly TimeSpan LockTtl = TimeSpan.FromSeconds(10);
    private readonly ConcurrentDictionary<string, Lazy<Task<string?>>> _inFlight = new();
    private readonly SemaphoreSlim _dbGate = new(20);                  // tối đa 20 truy vấn nạp cache cùng lúc trong pod này

    /// Fresh: coi là mới. Sau đó tới hết Stale: trả bản cũ, làm mới ở nền.
    public async Task<string?> GetOrLoadAsync(string key, CachePolicy policy, Func<Task<string?>> load)
    {
        var db = redis.GetDatabase();
        var raw = await TryAsync(async () => (string?)await db.StringGetAsync(key));

        if (raw is not null && Parse(raw) is { } hit)
        {
            if (DateTimeOffset.UtcNow.ToUnixTimeMilliseconds() >= hit.RefreshAt)
                _ = RefreshInBackgroundAsync(key, policy, load);        // không await: khách nhận bản hơi cũ ngay
            return hit.Value;
        }

        // Miss: trong pod này chỉ một người đi lấy, những người khác chờ chung một Task
        var lazy = _inFlight.GetOrAdd(key, _ => new Lazy<Task<string?>>(() => LoadOnMissAsync(key, policy, load)));
        try { return await lazy.Value; }
        finally { _inFlight.TryRemove(new(key, lazy)); }
    }

    private async Task<string?> LoadOnMissAsync(string key, CachePolicy policy, Func<Task<string?>> load)
    {
        var db = redis.GetDatabase();
        RedisValue token = Guid.NewGuid().ToString("N");
        var locked = await TryAsync(async () => (bool?)await db.LockTakeAsync(key + ":lock", token, LockTtl));   // null: Redis hỏng

        if (locked == false)                                           // pod khác đang lấy: chờ kết quả của họ
        {
            for (var i = 0; i < 40; i++)
            {
                await Task.Delay(50);
                var raw = await TryAsync(async () => (string?)await db.StringGetAsync(key));
                if (raw is not null && Parse(raw) is { } hit) return hit.Value;
            }
            log.LogWarning("Chờ quá 2 giây cho {Key}, tự đi lấy", key);    // người giữ khóa có thể đã chết
        }
        try { return await LoadAndStoreAsync(key, policy, load); }
        finally { if (locked == true) await TryAsync(async () => (bool?)await db.LockReleaseAsync(key + ":lock", token)); }
    }

    private async Task RefreshInBackgroundAsync(string key, CachePolicy policy, Func<Task<string?>> load)
    {
        try
        {
            var db = redis.GetDatabase();
            RedisValue token = Guid.NewGuid().ToString("N");
            if (!await db.LockTakeAsync(key + ":lock", token, LockTtl)) return;      // đã có người làm mới
            try { await LoadAndStoreAsync(key, policy, load); }
            finally { await db.LockReleaseAsync(key + ":lock", token); }
        }
        catch (Exception ex) { log.LogWarning(ex, "Làm mới {Key} thất bại, tiếp tục dùng bản cũ", key); }
    }

    private async Task<string?> LoadAndStoreAsync(string key, CachePolicy policy, Func<Task<string?>> load)
    {
        if (!await _dbGate.WaitAsync(TimeSpan.FromSeconds(2)))
            throw new TimeoutException("Quá nhiều truy vấn nạp cache cùng lúc");      // thà lỗi một phần còn hơn sập DB
        string? value;
        try { value = await load(); }
        finally { _dbGate.Release(); }

        var fresh = Jitter(value is null ? policy.NegativeTtl : policy.Fresh);
        var ttl = value is null ? fresh : fresh + policy.Stale;
        var refreshAt = DateTimeOffset.UtcNow.Add(fresh).ToUnixTimeMilliseconds();
        await TryAsync(async () => (bool?)await redis.GetDatabase().StringSetAsync(key, $"{refreshAt}\n{value}", ttl));
        return value;
    }

    private static TimeSpan Jitter(TimeSpan t) => t * (0.9 + Random.Shared.NextDouble() * 0.2);     // ±10%

    private static (long RefreshAt, string? Value)? Parse(string raw)
    {
        var i = raw.IndexOf('\n');
        if (i < 0 || !long.TryParse(raw.AsSpan(0, i), out var at)) return null;       // không đọc được = miss
        return (at, i + 1 == raw.Length ? null : raw[(i + 1)..]);
    }

    private async Task<T?> TryAsync<T>(Func<Task<T?>> action)
    {
        try { return await action(); }
        catch (Exception ex) when (ex is RedisException or RedisTimeoutException)
        {
            log.LogWarning("Redis lỗi, bỏ qua cache: {Message}", ex.Message);
            return default;
        }
    }
}
```

### Java

```java
@Slf4j
@Component
@RequiredArgsConstructor
public class BookstoreCache {
    private static final Duration LOCK_TTL = Duration.ofSeconds(10);
    // Chỉ mở khóa nếu khóa vẫn là của mình (bài 8)
    private static final RedisScript<Long> UNLOCK = RedisScript.of(
            "if redis.call('GET', KEYS[1]) == ARGV[1] then return redis.call('DEL', KEYS[1]) end return 0", Long.class);

    private final StringRedisTemplate redis;
    private final Executor refreshExecutor;                            // pool nhỏ, có giới hạn
    private final Semaphore dbGate = new Semaphore(20);
    private final ConcurrentMap<String, CompletableFuture<Optional<String>>> inFlight = new ConcurrentHashMap<>();

    private record Hit(long refreshAt, Optional<String> value) {}

    public Optional<String> getOrLoad(String key, Duration fresh, Duration stale, Supplier<Optional<String>> load) {
        Hit hit = read(key);
        if (hit != null) {
            if (System.currentTimeMillis() >= hit.refreshAt())
                refreshExecutor.execute(() -> refresh(key, fresh, stale, load));
            return hit.value();
        }

        var mine = new CompletableFuture<Optional<String>>();
        var other = inFlight.putIfAbsent(key, mine);
        if (other != null) return other.join();                        // luồng khác trong pod này đang lấy
        try {
            var value = loadOnMiss(key, fresh, stale, load);
            mine.complete(value);
            return value;
        } catch (RuntimeException e) {
            mine.completeExceptionally(e);
            throw e;
        } finally {
            inFlight.remove(key, mine);
        }
    }

    private Optional<String> loadOnMiss(String key, Duration fresh, Duration stale, Supplier<Optional<String>> load) {
        String token = UUID.randomUUID().toString();
        Boolean locked = tryRedis(() -> redis.opsForValue().setIfAbsent(key + ":lock", token, LOCK_TTL));   // null: Redis hỏng
        if (Boolean.FALSE.equals(locked)) {
            for (int i = 0; i < 40; i++) {
                LockSupport.parkNanos(Duration.ofMillis(50).toNanos());
                Hit hit = read(key);
                if (hit != null) return hit.value();
            }
            log.warn("Chờ quá 2 giây cho {}, tự đi lấy", key);
        }
        try {
            return loadAndStore(key, fresh, stale, load);
        } finally {
            if (Boolean.TRUE.equals(locked)) tryRedis(() -> redis.execute(UNLOCK, List.of(key + ":lock"), token));
        }
    }

    private void refresh(String key, Duration fresh, Duration stale, Supplier<Optional<String>> load) {
        String token = UUID.randomUUID().toString();
        if (!Boolean.TRUE.equals(tryRedis(() -> redis.opsForValue().setIfAbsent(key + ":lock", token, LOCK_TTL)))) return;
        try {
            loadAndStore(key, fresh, stale, load);
        } catch (RuntimeException e) {
            log.warn("Làm mới {} thất bại, tiếp tục dùng bản cũ", key, e);
        } finally {
            tryRedis(() -> redis.execute(UNLOCK, List.of(key + ":lock"), token));
        }
    }

    private Optional<String> loadAndStore(String key, Duration fresh, Duration stale, Supplier<Optional<String>> load) {
        Optional<String> value;
        try {
            if (!dbGate.tryAcquire(2, TimeUnit.SECONDS)) throw new IllegalStateException("Quá nhiều truy vấn nạp cache cùng lúc");
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            throw new IllegalStateException(e);
        }
        try { value = load.get(); } finally { dbGate.release(); }

        double jitter = 0.9 + ThreadLocalRandom.current().nextDouble() * 0.2;
        long freshMs = (long) ((value.isEmpty() ? 30_000 : fresh.toMillis()) * jitter);
        long ttlMs = value.isEmpty() ? freshMs : freshMs + stale.toMillis();
        String raw = (System.currentTimeMillis() + freshMs) + "\n" + value.orElse("");
        tryRedis(() -> { redis.opsForValue().set(key, raw, Duration.ofMillis(ttlMs)); return true; });
        return value;
    }

    private Hit read(String key) {
        String raw = tryRedis(() -> redis.opsForValue().get(key));
        int i = raw == null ? -1 : raw.indexOf('\n');
        if (i < 0) return null;
        try {
            String body = raw.substring(i + 1);
            return new Hit(Long.parseLong(raw.substring(0, i)), body.isEmpty() ? Optional.empty() : Optional.of(body));
        } catch (NumberFormatException e) {
            return null;                                               // định dạng lạ = miss
        }
    }

    private <T> T tryRedis(Supplier<T> action) {
        try { return action.get(); }
        catch (DataAccessException e) {
            log.warn("Redis lỗi, bỏ qua cache: {}", e.getMessage());
            return null;
        }
    }
}
```

Để ý những gì **không** có trong code: không gia hạn TTL khi đọc. Gia hạn khi đọc (sliding) làm key nóng không bao giờ hết hạn, và mất luôn giới hạn trên của dữ liệu sai.

### Ghi có phiên bản

Bảng `books` có cột `version` tăng mỗi lần sửa. Người ghi đưa bản mới vào cache thay vì xóa, và cache từ chối bản cũ hơn:

```lua
-- KEYS[1] key · ARGV[1] version · ARGV[2] dữ liệu · ARGV[3] TTL mili giây
local current = redis.call('HGET', KEYS[1], 'v')
if current and tonumber(current) >= tonumber(ARGV[1]) then
  return 0
end
redis.call('HSET', KEYS[1], 'v', ARGV[1], 'd', ARGV[2])
redis.call('PEXPIRE', KEYS[1], ARGV[3])
return 1
```

Quay lại cuộc đua ở mục 1: bước 4 ghi bản 12, bước 5 cố ghi bản 11 và bị từ chối. Ở đây **không được `DEL`**: xóa là xóa luôn số phiên bản, và bản cũ lại lọt vào. Script chạy nguyên tử nên không có khe hở giữa so sánh và ghi ([bài 6](06-pipeline-transaction-lua.md)).

---

## 🛒 Áp dụng vào bookstore

| Dữ liệu | Chiến lược | Mới / cũ thêm |
|---|---|---|
| Trang chi tiết sách | Cache-aside, hạn mềm, xóa sau commit | 5 phút / 1 giờ |
| Trang chủ | Như trên, và L1 trong pod 5 giây | 1 phút / 1 giờ |
| Giá trong giỏ và lúc đặt | **Không cache**, đọc PostgreSQL | |
| Số lượng tồn hiển thị | Cache ngắn, hiện "còn hàng / sắp hết" thay vì con số | 10 giây / 0 |
| Kết quả tìm kiếm | Cache trang đầu của 1.000 từ khóa phổ biến | 5 phút / 5 phút |
| Sách không tồn tại | Cache âm | 30 giây |

**Theo dõi:** tỉ lệ trúng theo **từng loại key** (con số chung che mất vấn đề), số lần nạp từ DB mỗi phút, số lần chờ khóa quá 2 giây, và số lỗi Redis. Một chỉ số nữa rất có ích: mỗi phút lấy ngẫu nhiên 50 key, so với database, và ghi lại tỉ lệ **sai lệch**. Đó là cách bookstore biết mình đã sửa được cuộc đua ở mục 1.

**Diễn tập:** mỗi quý, tắt Redis cache trên staging khi đang có tải. Kỳ vọng: chậm hơn, có một ít lỗi `503`, database không vượt ngưỡng, và hồi phục trong vài phút sau khi bật lại.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| TTL dài "cho đỡ tải" | Sai lệch kéo dài đúng bằng TTL | TTL theo mức chấp nhận được, kèm hạn mềm |
| Gia hạn TTL mỗi lần đọc | Dữ liệu sai sống mãi | TTL cố định từ lúc ghi |
| Xóa cache trước khi commit | Bản cũ được nạp lại | Xóa sau commit |
| Nạp cache từ replica ngay sau khi sửa | Đưa bản cũ vào cache | Đọc master khi nạp, hoặc ghi có phiên bản |
| TTL giống hệt nhau | Hết hạn hàng loạt | Độ lệch ngẫu nhiên |
| Không cache "không có" | Bot đánh thẳng vào DB | Cache âm, TTL ngắn |
| Để lỗi Redis thành lỗi `500` | Cache thành điểm hỏng chung | Lỗi = miss |
| Khởi động lại Redis để chữa cháy | Cache trống, DB sập | Xóa đúng key có vấn đề |
| Cache dữ liệu dùng để quyết định | Bán sai giá, cho người bị khóa vào | Đọc nguồn sự thật |
| Cache cả thứ nhanh sẵn | Thêm cách sai, không nhanh hơn | Đo trước |

---

## 💼 Câu hỏi phỏng vấn

**1. Cache-aside có thể trả dữ liệu cũ trong trường hợp nào, dù đã xóa cache sau khi sửa?**
<details><summary>Đáp án</summary>

Request đọc gặp miss, đọc giá trị cũ từ database; ngay sau đó request ghi cập nhật database và xóa key; rồi request đọc mới ghi giá trị cũ vào cache. Dữ liệu cũ ở lại tới hết TTL. Đọc từ replica trễ làm việc này dễ xảy ra hơn. Khắc phục: TTL hợp lý làm giới hạn trên, xóa lần hai sau một khoảng, ghi có so phiên bản, hoặc vô hiệu hóa từ log thay đổi của database.
</details>

**2. Khi cập nhật dữ liệu, nên xóa hay cập nhật cache?**
<details><summary>Đáp án</summary>

Mặc định xóa, sau khi commit: đơn giản, tránh hai lần ghi đua nhau làm bản cũ đè bản mới, không tốn công cho dữ liệu ít đọc. Cập nhật trực tiếp khi cần có sẵn ngay và có số phiên bản để so sánh nguyên tử. Phải tính tới việc thao tác xóa có thể thất bại, nên luôn có TTL, và dùng outbox hoặc CDC nếu quan trọng.
</details>

**3. Cache stampede là gì? Xử lý thế nào?**
<details><summary>Đáp án</summary>

Key được truy cập nhiều hết hạn, nhiều request đồng thời cùng miss và cùng chạy truy vấn đắt. Xử lý bằng cách chỉ cho một request nạp lại (gộp trong tiến trình và khóa giữa các tiến trình), trả bản cũ trong khi làm mới ở nền nhờ hạn mềm ngắn hơn TTL, thêm độ lệch ngẫu nhiên cho TTL, và giới hạn số truy vấn đồng thời xuống database.
</details>

**4. Phân biệt cache penetration, breakdown và avalanche.**
<details><summary>Đáp án</summary>

Penetration: truy vấn dữ liệu không tồn tại nên luôn xuyên qua cache; dùng cache âm, kiểm tra đầu vào, Bloom filter. Breakdown (stampede): một key nóng hết hạn; dùng khóa, hạn mềm. Avalanche: rất nhiều key hết hạn cùng lúc hoặc cả Redis trống; dùng độ lệch TTL, giới hạn tải xuống database, nạp trước, và bảo đảm Redis sẵn sàng cao.
</details>

**5. Redis ngừng hoạt động, hệ thống của bạn phản ứng ra sao?**
<details><summary>Đáp án</summary>

Lỗi và timeout khi đọc cache được coi như miss nên request vẫn được phục vụ từ database. Timeout ngắn và ngắt mạch để không cộng thêm độ trễ. Vì tải dồn xuống database, phải giới hạn số truy vấn đồng thời, chấp nhận từ chối một phần request, và dùng cache cục bộ cho dữ liệu nóng. Cần diễn tập để biết database chịu được bao nhiêu.
</details>

**6. Một key nhận 50.000 request mỗi giây. Làm gì?**
<details><summary>Đáp án</summary>

Thêm cache trong bộ nhớ của từng instance với TTL vài giây, số lượt tới Redis giảm còn theo số instance. Cần dữ liệu mới hơn thì vô hiệu hóa bằng Pub/Sub hoặc client-side caching. Có thể sao key thành nhiều bản với hậu tố khác nhau để rải ra các node, hoặc đọc từ replica. Cluster tự nó không giúp được vì một key nằm trên một node.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Tái hiện cuộc đua ở mục 1 bằng cách chèn `sleep` 2 giây giữa đọc DB và ghi cache. Xem giá cũ ở lại bao lâu.
2. Thêm cache âm vào một endpoint, gọi ID không tồn tại 1.000 lần và đếm số truy vấn tới database.

**Trung bình**
3. Chạy 500 request đồng thời vào một key trống, với loader mất 1 giây. Đếm số lần loader chạy: khi không có gì bảo vệ, khi gộp trong tiến trình, và khi thêm khóa giữa hai tiến trình.
4. Cài ghi có phiên bản, lặp lại bài 1 và chứng minh bản cũ bị từ chối.

**Nâng cao**
5. Viết công cụ đo sai lệch: lấy mẫu key ngẫu nhiên, so với database, xuất metric. Chạy nó trong khi có tải đọc và ghi, so ba cấu hình: chỉ TTL, xóa sau commit, và ghi có phiên bản.
6. Dựng tải bằng k6 với tỉ lệ trúng 95%. Chạy `FLUSHALL` giữa chừng, đo thời gian hồi phục khi có và không có cổng giới hạn database.

---

## 🔗 Tài liệu tham khảo

- Nishtala và cộng sự: [Scaling Memcache at Facebook](https://www.usenix.org/conference/nsdi13/technical-sessions/presentation/nishtala) (NSDI 2013): lease, stampede, dữ liệu cũ khi sao chép
- [Client-side caching](https://redis.io/docs/latest/develop/reference/client-side-caching/)
- AWS Builders' Library: [Caching challenges and strategies](https://aws.amazon.com/builders-library/caching-challenges-and-strategies/)
- [HybridCache trong ASP.NET Core](https://learn.microsoft.com/aspnet/core/performance/caching/hybrid)
- Liên quan trong repo: [Spring bài 8](../02-spring-boot/08-caching.md) · [ASP.NET Core bài 9](../08-aspnet-core/09-caching-rate-limit.md) · [Kafka bài 12: CDC](../10-kafka/12-outbox-cdc-connect.md)
