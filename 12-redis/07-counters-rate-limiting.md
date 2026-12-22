# Bài 7: Đếm & giới hạn tốc độ

> Chuyên đề: Redis · [← Bài trước](06-pipeline-transaction-lua.md) · [Roadmap](ROADMAP.md) · [Bài sau →](08-distributed-locks.md)

> **Bối cảnh:** Bookstore giới hạn mỗi khách 100 lần gọi API một phút, bằng `INCR` rồi `EXPIRE 60` nếu kết quả là 1. Một hôm, một khách lớn gọi tới: hệ thống của họ bị từ chối suốt **hai ngày**. Pod đã bị tắt đúng khoảnh khắc giữa hai lệnh, và bộ đếm không có TTL cứ thế ở mức 100 mãi mãi. Cùng tháng, một đối tác khác gửi 100 request ở giây thứ 59 và 100 request ở giây thứ 61: đúng luật, và API tìm kiếm sập. Khi team sửa xong cả hai thì Redis bảo trì 4 phút, bộ giới hạn không trả lời được, và code chọn cách từ chối **mọi** request. Đếm thì dễ. Ba câu hỏi khó là: đếm trong khoảng nào, đếm hỏng thì sao, và người bị từ chối biết phải làm gì.

## 🎯 Mục tiêu

- Viết bộ đếm có TTL **không bao giờ rò**, bằng một lệnh hoặc một script.
- Dùng `INCREX` của Redis 8.8 cho bộ giới hạn theo cửa sổ.
- So sánh cửa sổ cố định, cửa sổ trượt gần đúng, và **GCRA**; chọn được cho từng API.
- Áp dụng **nhiều giới hạn cùng lúc** trong một lượt gọi.
- Quyết định **mở hay đóng** khi Redis hỏng, theo từng loại endpoint.
- Đếm lượt xem mà không ghi database mỗi lần, và không đếm sót.

## 🧰 Chuẩn bị

- Script Lua ở [bài 6](06-pipeline-transaction-lua.md), TTL ở [bài 4](04-keys-ttl-memory.md).
- [Spring bài 9: Rate limiter](../02-spring-boot/09-rate-limiter.md) đã giới thiệu các thuật toán, có script cho cửa sổ cố định, nhật ký cửa sổ trượt và token bucket. Bài này không lặp lại chúng.

---

## 📚 Phần A: Bộ đếm

### 1. Đếm có hạn, cho đúng

```
❌ INCR rl:42 ; nếu kết quả = 1 thì EXPIRE rl:42 60       sập ở giữa: key sống mãi
✅ một lệnh hoặc một script làm cả hai
```

Từ Redis 8.8 có lệnh dành riêng cho việc này:

```
> INCREX rl:42:api UBOUND 100 EX 60 ENX
1) (integer) 1        giá trị hiện tại
2) (integer) 1        đã cộng thêm bao nhiêu
```

| Phần | Nghĩa |
|---|---|
| `UBOUND 100` | Không cho vượt 100. Chạm trần thì **không cộng**, và số thứ hai là `0`: bị từ chối |
| `EX 60 ENX` | Chỉ đặt TTL khi key **chưa có** TTL, nên cửa sổ không bị kéo dài theo mỗi request |

Trên bản cũ hơn, một script tương đương, có thêm một dòng tự sửa key bị rò:

```lua
-- counter.lua · KEYS[1] · ARGV[1] giới hạn · ARGV[2] cửa sổ (giây). Trả về {được phép, còn lại, số giây tới khi mở lại}
local n = tonumber(redis.call('GET', KEYS[1]) or '0')
local ttl = redis.call('TTL', KEYS[1])
local allowed = 0
if n < tonumber(ARGV[1]) then
  n = redis.call('INCR', KEYS[1])
  allowed = 1
end
if ttl < 0 then                                   -- key mới, hoặc key cũ bị mất TTL
  redis.call('EXPIRE', KEYS[1], ARGV[2])
  ttl = tonumber(ARGV[2])
end
return {allowed, tonumber(ARGV[1]) - n, ttl}
```

Cách không cần script: đưa **khoảng thời gian vào tên key**, `rl:42:29439560` với số cuối là phút hiện tại, rồi gửi `INCR` và `EXPIRE` trong cùng `MULTI`. Kể cả khi TTL bị rò, phút sau đã dùng key khác. Khách không thể bị khóa vĩnh viễn.

---

## 📚 Phần B: Giới hạn tốc độ

### 2. Ba thuật toán nên biết

**Cửa sổ cố định.** Rẻ nhất, một số cho mỗi khách. Điểm yếu là **ranh giới**: 100 request cuối phút này và 100 request đầu phút sau là 200 request trong 2 giây.

**Cửa sổ trượt gần đúng.** Giữ bộ đếm của cửa sổ này và cửa sổ trước, rồi nội suy:

```
ước lượng = đếm cửa sổ trước × phần còn chồng lấn + đếm cửa sổ này

đang ở giây 15 của phút này: chồng lấn 75%
phút trước 80, phút này 30   →  80 × 0,75 + 30 = 90
```

Vẫn chỉ hai con số, và xóa gần hết vấn đề ranh giới. Đây là lựa chọn hợp lý cho hạn mức dạng "1.000 lần mỗi giờ".

**GCRA** (generic cell rate algorithm). Thay vì đếm, nó nhớ **một mốc thời gian**: "lúc nào thì khách này trả hết nợ". Kết quả giống token bucket, nhưng chỉ cần một số:

```
giới hạn 10 request/giây  →  mỗi request "chiếm" 100 ms
mốc = 0,3 giây trong tương lai  →  đang nợ 3 request
cho phép dồn tối đa 10          →  mốc không được vượt quá 1 giây trong tương lai
```

| | Bộ nhớ mỗi khách | Dồn ở ranh giới | Trả lời "thử lại sau bao lâu" |
|---|---|---|---|
| Cửa sổ cố định | 1 số | **Gấp đôi** | Tới hết cửa sổ, thường quá lâu |
| Trượt gần đúng | 2 số | Rất ít | Ước lượng |
| Nhật ký trượt (sorted set) | **1 mục cho mỗi request** | Không | Chính xác |
| GCRA | 1 số | Không; dồn có kiểm soát | **Chính xác tới mili giây** |

Bookstore dùng GCRA cho mọi API: rẻ, mượt, và câu trả lời chính xác cho `Retry-After`.

### 3. Giới hạn theo cái gì?

| Theo | Cho | Cạm bẫy |
|---|---|---|
| Khách đã đăng nhập, khóa API | API chính | |
| Địa chỉ IP | Trang chưa đăng nhập | Cả một văn phòng, một nhà mạng dùng chung IP; IPv6 thì tính theo `/64` |
| Tài khoản **đang bị thử** đăng nhập | Chống dò mật khẩu | Kẻ tấn công khóa được người khác: dùng độ trễ tăng dần thay vì khóa |
| Toàn hệ thống | Bảo vệ một API đắt | Một key nóng ([bài 5](05-caching-patterns.md)) |

Lấy IP từ `X-Forwarded-For` thì chỉ tin phần do **proxy của bạn** thêm vào. Phần còn lại do khách tự viết, và mỗi giá trị mới là một hạn mức mới.

Thường cần **nhiều giới hạn cùng lúc**: 10 lần mỗi giây *và* 1.000 lần mỗi giờ. Kiểm tra tất cả rồi mới trừ tất cả. Trừ ở cái đầu rồi bị cái thứ hai từ chối là khách mất hạn mức oan.

### 4. Khi Redis không trả lời

| Endpoint | Redis hỏng thì | Vì sao |
|---|---|---|
| Xem sách, tìm kiếm | **Mở**: cho qua | Từ chối mọi người tệ hơn việc vài người gọi quá |
| Đăng nhập, gửi OTP, thử thẻ | **Đóng**, hoặc giới hạn cục bộ rất chặt | Không giới hạn là mời dò mật khẩu |
| API đắt tiền (gọi đối tác tính phí) | Giới hạn cục bộ | Mở hẳn thì hóa đơn không có trần |

"Giới hạn cục bộ" là một bộ giới hạn trong bộ nhớ của pod, với hạn mức chia cho số pod. Không chính xác, và tốt hơn hẳn hai thái cực kia.

Đặt timeout cho bộ giới hạn rất ngắn (50–100 ms). Nó chạy trước **mọi** request, nên nó chậm bao nhiêu thì cả hệ thống chậm bấy nhiêu.

### 5. Nói gì với người bị từ chối?

`429 Too Many Requests` kèm `Retry-After`. Thiếu nó, client tự đoán, và thường đoán là "thử lại ngay". Với API cho đối tác, trả thêm số còn lại ở **mọi** response để họ tự điều chỉnh trước khi chạm trần.

Đừng ghi log từng request bị từ chối ở mức cảnh báo. Lúc bị tấn công, chính log sẽ làm sập bạn. Đếm bằng metric, gắn nhãn theo loại giới hạn, không theo khách.

---

## 💻 Code

### Script GCRA, nhiều giới hạn một lượt

```lua
-- gcra.lua · KEYS: mỗi giới hạn một key · ARGV: theo từng cặp (số request cho phép, chu kỳ mili giây)
-- Trả về {được phép (1/0), số còn lại ít nhất, số mili giây phải chờ}
local t = redis.call('TIME')                              -- đồng hồ của Redis: mọi pod thấy cùng một giờ
local now = tonumber(t[1]) * 1000000 + tonumber(t[2])     -- micro giây
local remaining, wait = math.huge, 0
local new = {}

for i, key in ipairs(KEYS) do                             -- lượt 1: chỉ kiểm tra
  local limit = tonumber(ARGV[i * 2 - 1])
  local period = tonumber(ARGV[i * 2]) * 1000
  local cost = period / limit                             -- mỗi request chiếm bao nhiêu micro giây
  local tat = math.max(tonumber(redis.call('GET', key) or '0'), now) + cost
  local over = tat - period - now                         -- > 0: vượt mức dồn cho phép
  if over > 0 then
    wait = math.max(wait, over)
    remaining = 0
  else
    remaining = math.min(remaining, math.floor(-over / cost))
    new[i] = tat
  end
end

if wait > 0 then return {0, 0, math.ceil(wait / 1000)} end

for i, key in ipairs(KEYS) do                             -- lượt 2: qua hết rồi mới ghi
  redis.call('SET', key, string.format('%.0f', new[i]), 'PX', math.ceil((new[i] - now) / 1000))
end
return {1, remaining, 0}
```

`string.format('%.0f', …)` là cần thiết: số lớn được Lua đổi thành dạng `1.766e+15` và mất độ chính xác khi lưu. TTL luôn đi kèm lệnh `SET`, nên không có cách nào để rò.

### C#: middleware

```csharp
public sealed record Limit(string Name, int Requests, TimeSpan Period);
public readonly record struct RateDecision(bool Allowed, long Remaining, TimeSpan RetryAfter);

public sealed class RedisRateLimiter(IDatabase db, ILogger<RedisRateLimiter> log)
{
    private static readonly string Script = Scripts.Load("gcra.lua");

    /// subject nằm trong {…} để mọi key cùng slot trong Cluster
    public async Task<RateDecision?> CheckAsync(string subject, params Limit[] limits)
    {
        var keys = limits.Select(l => (RedisKey)$"rl:{{{subject}}}:{l.Name}").ToArray();
        var args = limits.SelectMany(l => new RedisValue[] { l.Requests, (long)l.Period.TotalMilliseconds }).ToArray();
        try
        {
            var r = (long[])(await db.ScriptEvaluateAsync(Script, keys, args).WaitAsync(TimeSpan.FromMilliseconds(100)))!;
            return new RateDecision(r[0] == 1, r[1], TimeSpan.FromMilliseconds(r[2]));
        }
        catch (Exception ex) when (ex is RedisException or TimeoutException)
        {
            log.LogWarning("Bộ giới hạn không trả lời: {Message}", ex.Message);
            return null;                                              // người gọi quyết định mở hay đóng
        }
    }
}
```

```csharp
public sealed class RateLimitMiddleware(RequestDelegate next, RedisRateLimiter limiter)
{
    private static readonly Limit[] Api = [new("sec", 10, TimeSpan.FromSeconds(1)), new("hour", 1_000, TimeSpan.FromHours(1))];
    private static readonly Limit[] Login = [new("login", 5, TimeSpan.FromMinutes(5))];

    // Dự phòng trong bộ nhớ khi Redis hỏng: chặt, và chỉ cho đường nhạy cảm
    private readonly PartitionedRateLimiter<string> _local = PartitionedRateLimiter.Create<string, string>(s =>
        RateLimitPartition.GetFixedWindowLimiter(s, _ => new() { PermitLimit = 2, Window = TimeSpan.FromMinutes(5) }));

    public async Task InvokeAsync(HttpContext ctx)
    {
        var sensitive = ctx.Request.Path.StartsWithSegments("/login");
        var subject = ctx.User.FindFirst("sub")?.Value ?? $"ip:{ctx.Connection.RemoteIpAddress}";

        var d = await limiter.CheckAsync(sensitive ? $"{subject}:login" : subject, sensitive ? Login : Api);
        var allowed = d?.Allowed ?? (!sensitive || _local.AttemptAcquire(subject).IsAcquired);

        if (d is { } known) ctx.Response.Headers["X-RateLimit-Remaining"] = known.Remaining.ToString();
        if (allowed) { await next(ctx); return; }

        var wait = d?.RetryAfter ?? TimeSpan.FromMinutes(5);
        ctx.Response.StatusCode = StatusCodes.Status429TooManyRequests;
        ctx.Response.Headers.RetryAfter = Math.Max(1, (int)Math.Ceiling(wait.TotalSeconds)).ToString();
        await ctx.Response.WriteAsJsonAsync(new { title = "Quá nhiều yêu cầu", retryAfterMs = (long)wait.TotalMilliseconds });
    }
}
```

`RemoteIpAddress` chỉ đúng khi `UseForwardedHeaders` đã được cấu hình với danh sách proxy tin cậy.

### Java

```java
@Slf4j
@Component
@RequiredArgsConstructor
public class RedisRateLimiter {
    public record Limit(String name, int requests, Duration period) {}
    public record Decision(boolean allowed, long remaining, Duration retryAfter) {}

    @SuppressWarnings("rawtypes")
    private static final RedisScript<List> SCRIPT = RedisScript.of(new ClassPathResource("redis/gcra.lua"), List.class);
    private final StringRedisTemplate redis;               // nên có timeout riêng, khoảng 100 ms (bài 11)

    /** Rỗng khi Redis không trả lời: người gọi quyết định mở hay đóng. */
    public Optional<Decision> check(String subject, Limit... limits) {
        var keys = Arrays.stream(limits).map(l -> "rl:{" + subject + "}:" + l.name()).toList();
        var args = Arrays.stream(limits)
                .flatMap(l -> Stream.of(String.valueOf(l.requests()), String.valueOf(l.period().toMillis())))
                .toArray();
        try {
            @SuppressWarnings("unchecked") List<Long> r = redis.execute(SCRIPT, keys, args);
            return Optional.of(new Decision(r.get(0) == 1, r.get(1), Duration.ofMillis(r.get(2))));
        } catch (DataAccessException e) {
            log.warn("Bộ giới hạn không trả lời: {}", e.getMessage());
            return Optional.empty();
        }
    }
}
```

Gọi nó từ một `OncePerRequestFilter`; cách viết filter và trả `429` đã có ở [Spring bài 9](../02-spring-boot/09-rate-limiter.md).

---

## 💻 Đếm lượt xem, gom rồi mới ghi

Ghi PostgreSQL mỗi lượt xem là 5.000 lần ghi mỗi giây, và một dòng nóng cho cuốn bán chạy. Gom trong Redis theo phút, rồi một job ghi xuống:

```
views:202612221030   hash: mã sách → số lượt trong phút đó

xem trang   → HINCRBY views:202612221030 book:7 1
job mỗi phút → lấy những phút ĐÃ QUA, ghi vào DB, rồi xóa
```

```csharp
public async Task FlushAsync(string minute, CancellationToken ct)         // minute đã kết thúc ít nhất 60 giây trước
{
    RedisKey key = $"views:{minute}";
    var entries = await redis.HashGetAllAsync(key);
    if (entries.Length == 0) return;

    await using var tx = await db.Database.BeginTransactionAsync(ct);
    var first = await db.Database.ExecuteSqlAsync(
        $"INSERT INTO view_batches (minute) VALUES ({minute}) ON CONFLICT DO NOTHING", ct);
    if (first == 1)                                                       // lô này chưa từng được ghi
    {
        var ids = entries.Select(e => (string)e.Name!).ToArray();
        var counts = entries.Select(e => (long)e.Value).ToArray();
        await db.Database.ExecuteSqlAsync($"""
            INSERT INTO book_views (book_id, views)
            SELECT * FROM unnest({ids}::text[], {counts}::bigint[])
            ON CONFLICT (book_id) DO UPDATE SET views = book_views.views + EXCLUDED.views
            """, ct);
    }
    await tx.CommitAsync(ct);
    await redis.KeyDeleteAsync(key);                                      // chỉ xóa SAU khi đã commit
}
```

- Sập sau khi commit, trước khi xóa: lần sau chạy lại, `view_batches` cho biết đã ghi rồi, và không cộng hai lần. Đó là ý tưởng inbox ở [Kafka bài 6](../10-kafka/06-consumer-groups.md).
- Job chạy ở nhiều pod cũng không sao, vì cùng lý do.
- Chờ thêm một phút trước khi gom, để những request đến muộn vẫn ghi được vào đúng phút của chúng.
- Đặt TTL 2 ngày cho mỗi key phút: job chết thì có thời gian sửa, mà bộ nhớ không phình mãi.
- Mất Redis thì mất vài phút lượt xem. Chấp nhận được. Nếu là **tiền** thì cách này không dùng được.

Đếm **người xem khác nhau** thay vì lượt xem là một bài toán khác, dùng HyperLogLog ([bài 10](10-special-structures.md)).

---

## 🛒 Áp dụng vào bookstore

| Đường | Giới hạn | Redis hỏng |
|---|---|---|
| API chung, đã đăng nhập | 10/giây và 1.000/giờ | Mở |
| Đối tác theo gói | Theo hợp đồng; hạn mức đọc từ cấu hình | Mở, kèm giới hạn cục bộ |
| Tìm kiếm, chưa đăng nhập | 30/phút mỗi IP | Mở |
| Đăng nhập, quên mật khẩu | 5 lần mỗi 5 phút, cả theo IP lẫn theo tài khoản | Cục bộ, 2 lần mỗi 5 phút |
| Gửi OTP | 3 lần mỗi 15 phút theo **số điện thoại** | Đóng |

**Trước khi bật chặn thật**, chạy ở chế độ *chỉ ghi nhận* hai tuần: tính quyết định, đếm metric, không từ chối ai. Lần đầu làm vậy, team thấy hạn mức định đặt sẽ chặn 40 khách hoàn toàn bình thường, trong đó có hai khách lớn nhất.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| `INCR` rồi `EXPIRE` rời nhau | Khách bị khóa vĩnh viễn | `INCREX`, script, hoặc thời gian trong tên key |
| Đặt lại TTL mỗi lần đếm | Cửa sổ kéo dài mãi | Chỉ đặt khi chưa có (`ENX`) |
| Cửa sổ cố định cho API đắt | Gấp đôi tải ở ranh giới | GCRA, hoặc cửa sổ trượt |
| Redis hỏng thì từ chối hết | Tự làm sập mình | Quyết định theo từng endpoint |
| Redis hỏng thì cho qua hết | Mở cửa cho dò mật khẩu | Giới hạn cục bộ |
| Tin `X-Forwarded-For` nguyên văn | Lách bằng một header | Chỉ tin proxy của mình |
| Không có `Retry-After` | Client thử lại dồn dập | Trả thời gian chờ chính xác |
| Trừ hạn mức này rồi bị hạn mức kia từ chối | Khách mất hạn mức oan | Kiểm tra hết rồi mới trừ |
| Dùng giờ của từng pod | Lệch giờ, giới hạn sai | `TIME` của Redis |

---

## 💼 Câu hỏi phỏng vấn

**1. Vì sao `INCR` rồi `EXPIRE` có thể gây lỗi nghiêm trọng?**
<details><summary>Đáp án</summary>

Hai lệnh tách rời: tiến trình chết hoặc mất kết nối ở giữa thì key không có TTL, bộ đếm giữ nguyên ở giới hạn và người dùng bị từ chối vĩnh viễn. Khắc phục bằng thao tác nguyên tử: script Lua, INCREX của Redis 8.8, hoặc đưa mốc thời gian vào tên key để cửa sổ sau dùng key khác.
</details>

**2. So sánh cửa sổ cố định, cửa sổ trượt và token bucket/GCRA.**
<details><summary>Đáp án</summary>

Cửa sổ cố định đơn giản, một số đếm, nhưng cho phép gấp đôi giới hạn ở ranh giới. Nhật ký trượt chính xác nhưng tốn bộ nhớ theo số request. Trượt gần đúng nội suy từ hai bộ đếm, sai số nhỏ. Token bucket và GCRA cho phép dồn có kiểm soát, tốc độ mượt; GCRA chỉ cần lưu một mốc thời gian và tính được chính xác thời gian phải chờ.
</details>

**3. Redis dùng cho rate limiting bị hỏng. Hệ thống nên làm gì?**
<details><summary>Đáp án</summary>

Tùy endpoint. Đường đọc thông thường nên cho qua để không tự làm gián đoạn dịch vụ. Đường nhạy cảm như đăng nhập, OTP nên chuyển sang giới hạn trong bộ nhớ của từng instance với hạn mức chặt, hoặc từ chối. Bộ giới hạn cần timeout rất ngắn vì nằm trên mọi request, và phải có metric để biết đang chạy ở chế độ dự phòng.
</details>

**4. Áp dụng đồng thời "10 lần/giây" và "1.000 lần/giờ" thế nào?**
<details><summary>Đáp án</summary>

Trong một script, kiểm tra tất cả giới hạn trước, chỉ khi tất cả đều cho phép mới trừ từng cái, để request bị từ chối không làm hao hạn mức. Các key cần cùng hash tag để chạy trong Cluster. Thời gian phải chờ là giá trị lớn nhất trong các giới hạn bị vượt.
</details>

**5. Đếm lượt xem cho hàng triệu trang mà không quá tải database?**
<details><summary>Đáp án</summary>

Cộng dồn trong Redis theo khoảng thời gian, định kỳ ghi gộp xuống database rồi xóa. Để không cộng hai lần khi job chạy lại, ghi mã lô vào một bảng trong cùng transaction với cập nhật số liệu, và chỉ xóa key sau khi commit. Chấp nhận mất một ít dữ liệu nếu Redis sập; không dùng cách này cho số liệu tài chính.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Tái hiện khách bị khóa vĩnh viễn: gọi `INCR` tới giới hạn mà không `EXPIRE`. Chạy `counter.lua` trên key đó và xem nó tự sửa.
2. Với cửa sổ cố định 10 lần mỗi 10 giây, gửi 10 request ở giây thứ 9 và 10 request ở giây thứ 11. Bao nhiêu được qua? Lặp lại với GCRA.

**Trung bình**
3. Gửi đều 20 request mỗi giây trong 10 giây vào giới hạn 10 mỗi giây. Vẽ số request được qua theo từng 100 ms, với cửa sổ cố định và GCRA.
4. Viết chế độ "chỉ ghi nhận" cho middleware và một metric cho biết giới hạn nào sẽ chặn bao nhiêu.

**Nâng cao**
5. Thêm tham số `cost`: một request tìm kiếm nâng cao tính bằng 5 request thường. Sửa `gcra.lua` và viết test.
6. Hoàn thiện job gom lượt xem, kill nó ngẫu nhiên ở mọi thời điểm trong 100 lần chạy, và chứng minh tổng trong database bằng đúng số lượt đã phát.

---

## 🔗 Tài liệu tham khảo

- [INCREX](https://redis.io/docs/latest/commands/increx/) · [INCR: các mẫu rate limiter](https://redis.io/docs/latest/commands/incr/) · [TIME](https://redis.io/docs/latest/commands/time/)
- Brandur Leach: [Rate limiting, cells, and GCRA](https://brandur.org/rate-limiting)
- Stripe: [Scaling your API with rate limiters](https://stripe.com/blog/rate-limiters) · Cloudflare: [Counting things, a lot of different things](https://blog.cloudflare.com/counting-things-a-lot-of-different-things/)
- Liên quan trong repo: [Spring bài 9: Rate limiter](../02-spring-boot/09-rate-limiter.md) · [ASP.NET Core bài 9](../08-aspnet-core/09-caching-rate-limit.md)
