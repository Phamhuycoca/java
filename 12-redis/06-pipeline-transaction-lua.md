# Bài 6: Pipeline, transaction & script ⭐

> Chuyên đề: Redis · [← Bài trước](05-caching-patterns.md) · [Roadmap](ROADMAP.md) · [Bài sau →](07-counters-rate-limiting.md)

> **Bối cảnh:** Đợt flash sale đầu tiên của bookstore có 100 cuốn, giá 1.000 đồng. Code giữ chỗ đọc `GET stock:7`, thấy còn hàng thì `DECR stock:7`. Mười phút sau có **137** đơn. Mỗi lệnh Redis đều nguyên tử, nhưng **khoảng giữa hai lệnh** thì không: 40 request cùng đọc thấy "còn 3", rồi cùng trừ. Bản sửa đầu tiên bọc hai lệnh vào `MULTI`/`EXEC`, và vẫn bán quá, vì transaction của Redis không cho bạn đọc rồi quyết định ở giữa. Bản thứ hai dùng script Lua, bán đúng 100 cuốn. Tuần sau, có người viết một script khác duyệt 200.000 giỏ hàng, và làm cả Redis đứng 6 giây. Bài này nói về bốn cách gộp lệnh, mỗi cách giải quyết một vấn đề khác nhau, và cái giá của từng cách.

## 🎯 Mục tiêu

- Phân biệt **pipeline** (nhanh), **transaction** (liền mạch), **so sánh rồi ghi** và **script** (có logic).
- Hiểu `MULTI`/`EXEC` **không** quay lui, và `WATCH` dùng để làm gì.
- Dùng `SET … IFEQ` và `DELEX` của Redis 8.4.
- Viết script Lua đúng cách: khai báo key, ngắn, an toàn khi gọi lại.
- Xây chức năng **giữ chỗ flash sale** không bán quá, có giới hạn mỗi khách, trả lại được.

## 🧰 Chuẩn bị

- Mô hình một luồng ở [bài 1](01-redis-fundamentals.md), cấu trúc dữ liệu ở [bài 3](03-data-structures.md).

---

## 📚 Lý thuyết

### 1. Bốn công cụ, bốn mục đích

| | Giải quyết | Người khác xen vào giữa? | Quyết định dựa trên giá trị vừa đọc? |
|---|---|---|---|
| **Pipeline** | Lượt mạng | **Có** | Không |
| **`MULTI`/`EXEC`** | Chạy liền một khối | Không | Không |
| **`WATCH` + `MULTI`** | Ghi chỉ khi chưa ai đổi | Phát hiện và hủy | Có, ở client; phải thử lại |
| **`SET … IFEQ`** | Như trên, cho **một** chuỗi | Không | So sánh bằng nhau |
| **Script** | Mọi logic đọc–tính–ghi | Không | **Có**, ở server |

### 2. Pipeline: gửi dồn

```
Lần lượt:   gửi→chờ→nhận  gửi→chờ→nhận  gửi→chờ→nhận        3 lượt mạng
Pipeline:   gửi,gửi,gửi → chờ → nhận,nhận,nhận              1 lượt mạng
```

Pipeline **không** nguyên tử: lệnh của client khác có thể chen vào giữa. Nó chỉ là cách tiết kiệm đường truyền, và là tối ưu có lợi nhất trong Redis ([bài 1](01-redis-fundamentals.md) đo được chênh lệch cả trăm lần).

- **C#**: gọi nhiều phương thức `…Async` rồi `await Task.WhenAll`. StackExchange.Redis tự dồn.
- **Java**: `redis.executePipelined(...)`. Kết quả từng lệnh nằm trong danh sách trả về, không dùng được bên trong khối.
- Chia thành lô vài trăm tới một nghìn lệnh. Dồn một triệu lệnh một lần làm đầy bộ đệm ở cả hai phía.
- Có sẵn lệnh nhận nhiều key (`MGET`, `HMGET`, `ZADD` nhiều phần tử) thì dùng chúng, còn nhanh hơn.

### 3. `MULTI`/`EXEC`: chạy liền một khối

```
> MULTI
> DECRBY stock:7 1          → QUEUED      chưa chạy, chỉ xếp hàng
> SADD buyers:7 42          → QUEUED
> EXEC                      → 1) 99  2) 1     chạy liền nhau, không ai chen vào
```

**Hai điều khác hẳn transaction của SQL:**

1. **Không quay lui.** Lệnh thứ hai lỗi lúc chạy (ví dụ sai kiểu dữ liệu) thì lệnh thứ nhất **vẫn có hiệu lực**. Chỉ lỗi phát hiện lúc xếp hàng (sai cú pháp) mới hủy cả khối.
2. **Không đọc được ở giữa.** `GET` trong khối chỉ trả lời `QUEUED`; giá trị chỉ có sau `EXEC`. Vì vậy "đọc, thấy còn thì trừ" không viết được bằng `MULTI`.

Dùng khi các lệnh đã biết trước và phải cùng có hiệu lực: cập nhật hai cấu trúc phải khớp nhau, hoặc `INCR` cùng `EXPIRE`.

### 4. `WATCH`: ghi nếu chưa ai đổi

```
> WATCH stock:7
> GET stock:7               → "3"        đọc được, vì chưa vào MULTI
> MULTI
> SET stock:7 2
> EXEC                      → (nil)      có người đổi stock:7 từ lúc WATCH: HỦY cả khối
```

Đây là **khóa lạc quan**: cứ làm, tới lúc ghi mới kiểm tra. Bị hủy thì đọc lại và thử lại.

Với flash sale thì đây là lựa chọn tệ. 500 người tranh một key thì mỗi vòng chỉ **một** người thành công, còn lại làm lại từ đầu. Khóa lạc quan hợp với tranh chấp thấp.

### 5. So sánh rồi ghi, trong một lệnh

Từ Redis 8.4, với giá trị kiểu chuỗi, không cần `WATCH` nữa:

```
> SET config:v 'bản mới' IFEQ 'bản cũ'      chỉ ghi nếu giá trị hiện tại đúng là 'bản cũ'
> DELEX lock:job IFEQ token-cua-toi         chỉ xóa nếu khóa còn là của tôi
```

Giá trị lớn thì so bằng mã băm (`DIGEST key`, rồi `IFDEQ`) để không phải gửi lại cả khối. Trên bản cũ hơn, làm bằng script hai dòng. Mở khóa phân tán ([bài 8](08-distributed-locks.md)) là chỗ dùng phổ biến nhất.

### 6. Script Lua

Script được gửi lên và **chạy trong Redis như một lệnh duy nhất**. Không ai xen vào giữa, và nó đọc, tính, ghi thoải mái.

```
> EVAL "local n = tonumber(redis.call('GET', KEYS[1]) or '0')
        if n < tonumber(ARGV[1]) then return -1 end
        return redis.call('DECRBY', KEYS[1], ARGV[1])" 1 stock:7 1
```

**Quy tắc viết:**

| Quy tắc | Vì sao |
|---|---|
| Mọi key đi qua `KEYS`, mọi giá trị qua `ARGV` | Cluster cần biết trước script động vào key nào. Ghép chuỗi vào thân script còn làm bộ nhớ script phình mãi, và là lỗ hổng injection |
| `ARGV` luôn là **chuỗi** | So số phải `tonumber`. `"9" > "10"` là đúng theo thứ tự chữ |
| Key không tồn tại cho ra `false`, không phải `nil` | `redis.call('GET', k) or '0'` |
| Số trả về bị **cắt phần thập phân** | Trả `3.99` thì client nhận `3`. Cần số lẻ thì `tostring` |
| Ngắn, và số vòng lặp có giới hạn | Nó chặn **mọi người** |
| Kiểm tra hết rồi mới ghi | Lỗi giữa chừng **không quay lui** |

**Chạy quá lâu thì sao?** Sau 5 giây (mặc định), Redis bắt đầu trả lỗi `BUSY` cho client khác, nhưng **không** tự dừng script. `SCRIPT KILL` dừng được nếu script chưa ghi gì. Đã ghi rồi thì chỉ còn cách tắt server mà không lưu.

**Gửi thế nào?** `EVALSHA` chỉ gửi mã băm của script đã nạp. Redis khởi động lại hoặc chuyển sang node khác thì quên, và trả lỗi `NOSCRIPT`; lúc đó gửi lại bằng `EVAL`. StackExchange.Redis và Spring làm việc này tự động.

**Function** (từ Redis 7) là script được nạp thành thư viện có tên, lưu và sao chép cùng dữ liệu, gọi bằng `FCALL`. Hợp khi nhiều service dùng chung một logic. Đổi lại, phải triển khai và đánh phiên bản cho chúng như với stored procedure. Với phần lớn dự án, script nằm trong code của service là đơn giản hơn.

### 7. Trong Cluster

Transaction và script chỉ chạy được khi **mọi key nằm trên cùng một slot**. Dùng dấu ngoặc nhọn để ép: `stock:{7}` và `buyers:{7}` luôn ở cùng nơi, vì chỉ phần trong ngoặc được đem đi băm ([bài 14](14-replication-sentinel-cluster.md)). Đặt tên như vậy ngay từ đầu không tốn gì, và tránh phải đổi tên key sau này.

---

## 💻 Giữ chỗ flash sale

Yêu cầu: không bán quá số lượng; mỗi khách tối đa 2 cuốn; client gọi lại (do mạng lỗi) không bị trừ hai lần; khách bỏ thanh toán thì trả lại chỗ.

```
stock:{7}      số còn lại                               chuỗi
bought:{7}     khách → số đã giữ                        hash
holds:{7}      mã giữ chỗ → "khách:số lượng"            hash
```

### Script

```lua
-- reserve.lua · KEYS: stock, bought, holds · ARGV: mã giữ chỗ, khách, số lượng, tối đa mỗi khách
-- Trả về: >= 0 số còn lại · -1 hết hàng · -2 quá giới hạn mỗi khách · -3 chưa mở bán
if redis.call('HEXISTS', KEYS[3], ARGV[1]) == 1 then
  return tonumber(redis.call('GET', KEYS[1]))              -- gọi lại lần hai: coi như thành công, không trừ thêm
end

local stock = redis.call('GET', KEYS[1])
if not stock then return -3 end

local qty = tonumber(ARGV[3])
local bought = tonumber(redis.call('HGET', KEYS[2], ARGV[2]) or '0')
if bought + qty > tonumber(ARGV[4]) then return -2 end
if tonumber(stock) < qty then return -1 end

-- Từ đây chỉ ghi: mọi điều kiện đã kiểm tra xong
redis.call('HINCRBY', KEYS[2], ARGV[2], qty)
redis.call('HSET', KEYS[3], ARGV[1], ARGV[2] .. ':' .. qty)
return redis.call('DECRBY', KEYS[1], qty)
```

```lua
-- release.lua · KEYS: stock, bought, holds · ARGV: mã giữ chỗ
local hold = redis.call('HGET', KEYS[3], ARGV[1])
if not hold then return 0 end                              -- đã trả, hoặc không tồn tại: không làm gì
local customer, qty = hold:match('^(.*):(%d+)$')
redis.call('HDEL', KEYS[3], ARGV[1])
redis.call('HINCRBY', KEYS[2], customer, -tonumber(qty))
redis.call('INCRBY', KEYS[1], qty)
return 1
```

Dòng đầu tiên của `reserve.lua` làm cho script **gọi lại được**. Client hết thời gian chờ không biết Redis đã trừ hay chưa; với mã giữ chỗ do client sinh ra, nó cứ gọi lại. Không có dòng này thì mỗi lần mạng chập chờn là mất một chỗ.

### C#

```csharp
public enum ReserveResult { Ok, SoldOut, OverLimit, NotOpen }

public sealed class FlashSale(IDatabase db)
{
    private static readonly string Reserve = LoadScript("reserve.lua");
    private static readonly string Release = LoadScript("release.lua");

    private static RedisKey[] Keys(string bookId) =>
        [$"stock:{{{bookId}}}", $"bought:{{{bookId}}}", $"holds:{{{bookId}}}"];       // stock:{7}: cùng slot trong Cluster

    public async Task<(ReserveResult Result, long Remaining)> ReserveAsync(
        string bookId, string holdId, string customerId, int quantity, int maxPerCustomer = 2)
    {
        ArgumentOutOfRangeException.ThrowIfNegativeOrZero(quantity);                  // số âm sẽ CỘNG thêm hàng
        var r = (long)await db.ScriptEvaluateAsync(Reserve, Keys(bookId), [holdId, customerId, quantity, maxPerCustomer]);
        return r switch
        {
            -1 => (ReserveResult.SoldOut, 0),
            -2 => (ReserveResult.OverLimit, 0),
            -3 => (ReserveResult.NotOpen, 0),
            _ => (ReserveResult.Ok, r),
        };
    }

    public async Task<bool> ReleaseAsync(string bookId, string holdId) =>
        (long)await db.ScriptEvaluateAsync(Release, Keys(bookId), [holdId]) == 1;

    private static string LoadScript(string name)
    {
        using var s = typeof(FlashSale).Assembly.GetManifestResourceStream(name)      // <EmbeddedResource LogicalName="…">
                      ?? throw new InvalidOperationException($"Thiếu script {name}");
        return new StreamReader(s).ReadToEnd();
    }
}
```

### Java

```java
@Service
@RequiredArgsConstructor
public class FlashSale {
    public enum Result { OK, SOLD_OUT, OVER_LIMIT, NOT_OPEN }

    private static final RedisScript<Long> RESERVE = RedisScript.of(new ClassPathResource("redis/reserve.lua"), Long.class);
    private static final RedisScript<Long> RELEASE = RedisScript.of(new ClassPathResource("redis/release.lua"), Long.class);

    private final StringRedisTemplate redis;

    private static List<String> keys(String bookId) {
        return List.of("stock:{" + bookId + "}", "bought:{" + bookId + "}", "holds:{" + bookId + "}");
    }

    public Result reserve(String bookId, String holdId, String customerId, int quantity, int maxPerCustomer) {
        if (quantity <= 0) throw new IllegalArgumentException("Số lượng phải dương");
        long r = redis.execute(RESERVE, keys(bookId), holdId, customerId,
                String.valueOf(quantity), String.valueOf(maxPerCustomer));       // StringRedisTemplate: tham số phải là chuỗi
        return r >= 0 ? Result.OK : r == -1 ? Result.SOLD_OUT : r == -2 ? Result.OVER_LIMIT : Result.NOT_OPEN;
    }

    public boolean release(String bookId, String holdId) {
        return Long.valueOf(1).equals(redis.execute(RELEASE, keys(bookId), holdId));
    }
}
```

Giữ script trong **file riêng**, có tô màu cú pháp, có test riêng. Chuỗi Lua ghép trong code là thứ không ai review nổi.

### Khóa lạc quan, khi tranh chấp thấp

```csharp
// Đổi mã giảm giá trong giỏ, chỉ khi giỏ chưa bị thay đổi từ lúc đọc
public async Task<bool> ApplyCouponAsync(IDatabase db, string cartKey, string coupon)
{
    for (var attempt = 0; attempt < 3; attempt++)
    {
        var version = await db.HashGetAsync(cartKey, "version");
        var tran = db.CreateTransaction();
        tran.AddCondition(Condition.HashEqual(cartKey, "version", version));     // thư viện dùng WATCH bên dưới
        _ = tran.HashSetAsync(cartKey, "coupon", coupon);                        // KHÔNG await: chỉ xếp hàng
        _ = tran.HashIncrementAsync(cartKey, "version");
        if (await tran.ExecuteAsync()) return true;
    }
    return false;
}
```

`await` một lệnh bên trong transaction **trước** `ExecuteAsync` là treo mãi: lệnh đó chỉ hoàn thành sau khi khối được thực thi.

Bên Java, `WATCH` phải nằm trong `SessionCallback` để các lệnh dùng chung một kết nối. Gọi `redis.watch()` rồi `redis.multi()` rời rạc thì mỗi lệnh có thể đi một kết nối khác, và không bảo vệ được gì.

---

## 🛒 Áp dụng vào bookstore

**Redis giữ chỗ, PostgreSQL xác nhận.** Script quyết định trong dưới một mili giây ai được vào hàng thanh toán, để PostgreSQL không phải chịu 50.000 người tranh một dòng. Nhưng Redis có thể mất vài lệnh ghi cuối khi chuyển node ([bài 14](14-replication-sentinel-cluster.md)), nên nó không phải là nơi chốt:

```
50.000 người bấm mua
   → reserve.lua: 100 người được giữ chỗ, còn lại nhận "hết hàng" ngay
   → 100 đơn PENDING trong PostgreSQL: UPDATE … WHERE on_hand - reserved >= n      ← chốt thật sự
   → thanh toán xong, hoặc sau 10 phút thì release.lua
```

- Đơn chờ thanh toán có hạn nằm trong một sorted set theo thời gian ([bài 3](03-data-structures.md)). Job mỗi giây lấy những đơn tới hạn và gọi `release.lua`. Gọi trùng cũng không sao.
- Mỗi phút **đối soát**: `stock + tổng holds` phải bằng số ban đầu. Lệch thì cảnh báo.
- Trước khi mở bán, nạp `stock:{7}` bằng `SET … NX`, để chạy lại script nạp không làm đầy lại kho.

Còn script duyệt 200.000 giỏ hàng? Nó được viết lại bằng `SCAN` ở ứng dụng. **Script là để làm việc nhỏ một cách nguyên tử, không phải để làm việc lớn gần dữ liệu.** Quy tắc của team: script không có vòng lặp mà số lần lặp phụ thuộc vào kích thước dữ liệu.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| `GET` rồi `DECR` | Bán quá | Script |
| Tưởng pipeline là nguyên tử | Lệnh người khác chen vào | `MULTI` hoặc script |
| Chờ `MULTI` quay lui khi lỗi | Dữ liệu dở dang | Kiểm tra trước, hoặc script |
| `await` trong transaction trước khi thực thi | Treo | Xếp hàng rồi mới `ExecuteAsync` |
| `WATCH` cho key tranh chấp cao | Thử lại không dứt | Script |
| Ghép giá trị vào thân script | Bộ nhớ script phình, injection | `KEYS`, `ARGV` |
| So `ARGV` như số | `"9" > "10"` | `tonumber` |
| Script dài, lặp theo dữ liệu | Cả Redis đứng | Việc nhỏ, có giới hạn |
| Không có mã yêu cầu | Client gọi lại là trừ hai lần | Mã giữ chỗ do client sinh |
| Key không cùng slot | Lỗi `CROSSSLOT` khi lên Cluster | `{…}` trong tên key |

---

## 💼 Câu hỏi phỏng vấn

**1. Pipeline và transaction trong Redis khác nhau thế nào?**
<details><summary>Đáp án</summary>

Pipeline gửi nhiều lệnh trong một lượt mạng để giảm độ trễ, không bảo đảm liền mạch: lệnh của client khác có thể xen giữa. MULTI/EXEC bảo đảm các lệnh chạy liên tục không bị xen, nhưng không quay lui khi có lệnh lỗi lúc chạy và không cho đọc kết quả ở giữa. Có thể dùng cả hai cùng lúc.
</details>

**2. Transaction của Redis có rollback không?**
<details><summary>Đáp án</summary>

Không. Nếu một lệnh lỗi khi thực thi thì các lệnh khác vẫn có hiệu lực. Chỉ khi có lỗi lúc xếp hàng, ví dụ sai cú pháp, thì EXEC mới từ chối cả khối, hoặc khi key đang WATCH đã bị thay đổi. Script Lua cũng không quay lui phần đã ghi, nên phải kiểm tra hết điều kiện trước khi ghi.
</details>

**3. Thiết kế giữ hàng cho flash sale không bán quá.**
<details><summary>Đáp án</summary>

Dùng script Lua kiểm tra tồn, giới hạn mỗi khách rồi trừ trong một thao tác nguyên tử, có mã giữ chỗ để gọi lại an toàn, và script trả lại khi quá hạn thanh toán. Redis lọc phần lớn yêu cầu; PostgreSQL chốt bằng cập nhật có điều kiện vì Redis có thể mất các lệnh ghi cuối khi chuyển node. Có đối soát định kỳ giữa số còn lại, số đang giữ và số ban đầu.
</details>

**4. Rủi ro của script Lua là gì?**
<details><summary>Đáp án</summary>

Script chiếm luồng thực thi duy nhất nên chạy lâu là chặn mọi client; quá ngưỡng thời gian Redis trả BUSY nhưng không tự dừng, và nếu script đã ghi thì không KILL được. Không quay lui khi lỗi. Phải khai báo mọi key để chạy trong Cluster. Script ghép chuỗi động làm phình bộ nhớ. Vì vậy giữ script ngắn, tham số hóa, có test.
</details>

**5. Khi nào dùng WATCH, khi nào dùng script?**
<details><summary>Đáp án</summary>

WATCH phù hợp khi tranh chấp thấp và logic quyết định cần chạy ở client, ví dụ gọi dịch vụ khác. Khi tranh chấp cao, đa số lượt bị hủy và phải thử lại, nên script hiệu quả hơn vì chạy trọn trong server. Với một giá trị chuỗi, Redis 8.4 có SET IFEQ và DELEX thay cho cả hai.
</details>

**6. `EVALSHA` trả về `NOSCRIPT`. Vì sao, xử lý thế nào?**
<details><summary>Đáp án</summary>

Bộ nhớ script không được lưu bền: khởi động lại, SCRIPT FLUSH, hoặc chuyển sang node khác thì script không còn. Client phải gửi lại bằng EVAL khi gặp lỗi này; các thư viện phổ biến tự xử lý. Trong pipeline thì không xử lý được từng lệnh, nên cần nạp script trước. Function của Redis 7 được lưu và sao chép cùng dữ liệu nên không gặp vấn đề này.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Tái hiện bán quá: 200 luồng, 100 cuốn, `GET` rồi `DECR`. Đếm số bán. Thay bằng script và đếm lại.
2. Trong `MULTI`, xếp một lệnh đúng, một lệnh sai kiểu dữ liệu, một lệnh đúng nữa. Xem điều gì có hiệu lực sau `EXEC`.

**Trung bình**
3. Đếm số lần thử lại khi 50 luồng dùng `WATCH` để trừ cùng một key 100 lần. So với script.
4. Viết test cho `reserve.lua` và `release.lua`: hết hàng, quá giới hạn, gọi lại cùng mã, trả hai lần, và bất biến "còn lại + đang giữ = ban đầu" sau 10.000 thao tác ngẫu nhiên.

**Nâng cao**
5. Mở rộng cho giỏ có nhiều cuốn: giữ tất cả hoặc không giữ gì. Trong Cluster, các cuốn nằm ở slot khác nhau. Đề xuất cách làm và nêu những gì có thể sai.
6. Viết script có vòng lặp dài, chạy nó trong khi có tải khác, quan sát lỗi `BUSY`, và thử `SCRIPT KILL` khi script đã ghi và chưa ghi.

---

## 🔗 Tài liệu tham khảo

- [Pipelining](https://redis.io/docs/latest/develop/using-commands/pipelining/) · [Transactions](https://redis.io/docs/latest/develop/using-commands/transactions/) · [Scripting with Lua](https://redis.io/docs/latest/develop/programmability/eval-intro/) · [Functions](https://redis.io/docs/latest/develop/programmability/functions-intro/)
- [SET (IFEQ, IFDEQ)](https://redis.io/docs/latest/commands/set/) · [DELEX](https://redis.io/docs/latest/commands/delex/)
- Liên quan trong repo: [Kafka bài 17: giữ kho trong saga](../10-kafka/17-case-study-bookstore.md) · [CI/CD bài 10: khóa trên PostgreSQL](../11-ci-cd/10-database-migrations.md)
