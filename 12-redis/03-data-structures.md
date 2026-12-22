# Bài 3: Cấu trúc dữ liệu cốt lõi ⭐

> Chuyên đề: Redis · [← Bài trước](02-setup-tools.md) · [Roadmap](ROADMAP.md) · [Bài sau →](04-keys-ttl-memory.md)

> **Bối cảnh:** Giỏ hàng đầu tiên của bookstore là một chuỗi JSON: `GET cart:42`, sửa trong code, `SET cart:42`. Một khách mở hai tab, bấm "thêm vào giỏ" gần như cùng lúc ở cả hai. Hai request cùng đọc giỏ cũ, mỗi bên thêm một cuốn, mỗi bên ghi đè cả giỏ, và một cuốn biến mất. Trang "bán chạy nhất" thì chạy `GROUP BY` trên 40 triệu dòng mỗi phút, rồi lưu kết quả thành một chuỗi JSON khác. Cả hai việc đều có cấu trúc dữ liệu làm sẵn trong Redis, và mỗi việc gọn lại thành một lệnh. Người ta hay dùng Redis như một `Map<String, String>` khổng lồ. Phần thú vị bắt đầu khi thôi làm thế.

## 🎯 Mục tiêu

- Dùng thành thạo năm cấu trúc: **string, hash, list, set, sorted set**.
- Biết **độ phức tạp** của các lệnh chính, và lệnh nào nguy hiểm khi dữ liệu lớn.
- Chọn cấu trúc theo **câu hỏi** bạn sẽ hỏi dữ liệu.
- Xây giỏ hàng, bảng xếp hạng, "đã xem gần đây" bằng lệnh nguyên tử.
- So sánh lưu object bằng JSON và bằng hash.

## 🧰 Chuẩn bị

- Môi trường ở [bài 2](02-setup-tools.md). Gõ theo các lệnh trong `redis-cli`.

---

## 📚 Lý thuyết

### 1. Chọn theo câu hỏi

| Bạn sẽ hỏi | Cấu trúc | Ví dụ bookstore |
|---|---|---|
| "Giá trị của X là gì?" · "X bằng bao nhiêu rồi?" | **String** | Cache một trang, bộ đếm |
| "**Phần** này của X là gì?" | **Hash** | Giỏ hàng, hồ sơ |
| "N mục **mới nhất** là gì?" | **List** | Đã xem gần đây |
| "X có **thuộc** nhóm không? Nhóm A và B **chung** gì?" | **Set** | Thẻ, danh sách yêu thích |
| "Ai **đứng đầu**? X đứng **thứ mấy**?" | **Sorted set** | Bán chạy, việc theo thời gian |

Trong Redis bạn thiết kế dữ liệu **từ câu hỏi đi ngược lại**. Không có `WHERE`, nên một câu hỏi mới thường cần một key mới.

### 2. String

Một chuỗi byte, tối đa 512 MB (thực tế nên dưới vài chục KB). Chứa được văn bản, JSON, số, dữ liệu nhị phân.

| Lệnh | Độ phức tạp | Ghi chú |
|---|---|---|
| `SET k v EX 60` | O(1) | Luôn đặt TTL **trong cùng lệnh**. `SET` rồi `EXPIRE` riêng thì sập ở giữa là key sống mãi |
| `SET k v NX` / `XX` | O(1) | Chỉ khi chưa có / đã có |
| `GET k`, `MGET k1 k2 …` | O(1), O(n) | `MGET` gom nhiều key vào một lượt mạng |
| `INCR`, `INCRBY`, `DECRBY` | O(1) | Số nguyên 64 bit, nguyên tử |
| `GETDEL`, `GETEX` | O(1) | Đọc rồi xóa / đọc rồi gia hạn |

Ghi `SET` thường lên một key có TTL sẽ **xóa mất TTL cũ**. Muốn giữ thì thêm `KEEPTTL`.

### 3. Hash

Một bảng nhỏ `field → value` nằm trong một key.

```
> HSET cart:42 book:7 2 book:9 1
> HINCRBY cart:42 book:7 1        → 3      cộng nguyên tử, không cần đọc trước
> HGETALL cart:42                 → book:7 3 book:9 1
> HDEL cart:42 book:9
> HLEN cart:42                    → 1
```

| Lệnh | Độ phức tạp |
|---|---|
| `HSET`, `HGET`, `HDEL`, `HINCRBY`, `HEXISTS`, `HLEN` | O(1) cho mỗi field |
| `HMGET` | O(số field hỏi) |
| `HGETALL`, `HKEYS`, `HVALS` | **O(n)**: ổn với vài trăm field, nguy hiểm với hàng triệu |
| `HSCAN` | Từng đoạn |

Sự cố hai tab biến mất: hai `HINCRBY` ở hai field khác nhau không đụng nhau, và ở cùng một field thì cộng dồn đúng.

**Object: JSON hay hash?**

| | String chứa JSON | Hash |
|---|---|---|
| Đọc cả object | Một `GET` | Một `HGETALL` |
| Đọc hoặc sửa một trường | Đọc, sửa, ghi lại cả khối; dễ mất cập nhật | Một lệnh, nguyên tử |
| Dữ liệu lồng nhau, kiểu dữ liệu | Tự nhiên | Mọi thứ là chuỗi, một tầng |
| Hợp với | **Cache**: ghi một lần, đọc nguyên khối | Dữ liệu được **sửa từng phần** |

Cache trang sách thì dùng JSON. Giỏ hàng thì dùng hash. Cần sửa từng phần trong một cấu trúc lồng nhau thì có kiểu JSON riêng ([bài 10](10-special-structures.md)).

### 4. List

Danh sách nối hai đầu: thêm và lấy ở hai đầu rất nhanh, truy cập giữa thì chậm.

```
> LPUSH recent:42 book:7          thêm vào ĐẦU
> LTRIM recent:42 0 19            chỉ giữ 20 mục mới nhất
> LRANGE recent:42 0 9            10 mục đầu
```

| Lệnh | Độ phức tạp |
|---|---|
| `LPUSH`, `RPUSH`, `LPOP`, `RPOP`, `LLEN` | O(1) |
| `LRANGE start stop` | O(khoảng cách tới start + số phần tử lấy) |
| `LINDEX`, `LINSERT`, `LREM`, `LPOS` | **O(n)** |

`LPUSH` kèm `LTRIM` là cặp bài trùng: không có `LTRIM`, danh sách lớn mãi.

List cũng hay được dùng làm hàng đợi (`LPUSH` + `BRPOP`). Cách đó mất message nếu consumer chết ngay sau khi lấy ra; dùng stream ([bài 9](09-pubsub-streams.md)) hoặc một broker thật.

### 5. Set

Tập không trùng, không thứ tự.

```
> SADD tag:văn-học 7 9 12
> SADD tag:giảm-giá 9 12 30
> SISMEMBER tag:văn-học 9          → 1
> SINTER tag:văn-học tag:giảm-giá  → 9, 12        sách văn học đang giảm giá
> SINTERCARD 2 tag:văn-học tag:giảm-giá LIMIT 100 → 2     chỉ đếm, dừng ở 100
> SRANDMEMBER tag:văn-học 2        ngẫu nhiên, KHÔNG lấy ra
> SPOP coupons:tet 1               lấy ra ngẫu nhiên: phát mã giảm giá không trùng
```

| Lệnh | Độ phức tạp |
|---|---|
| `SADD`, `SREM`, `SISMEMBER`, `SCARD`, `SPOP` | O(1) mỗi phần tử |
| `SMISMEMBER` | O(số phần tử hỏi) |
| `SINTER` | **O(n × m)**: n là tập nhỏ nhất, m là số tập |
| `SUNION`, `SDIFF`, `SMEMBERS` | **O(tổng số phần tử)** |

Phép giao của hai tập triệu phần tử chạy trong luồng duy nhất của Redis. Nếu câu hỏi đó hay được hỏi, hãy tính trước và lưu kết quả với TTL ngắn.

### 6. Sorted set

Mỗi phần tử có một **điểm** (số thực), và tập luôn được giữ theo thứ tự điểm. Đây là cấu trúc đáng tiền nhất của Redis.

```
> ZINCRBY rank:sales 3 book:7
> ZINCRBY rank:sales 5 book:9
> ZRANGE rank:sales 0 9 REV WITHSCORES      10 cuốn đứng đầu, kèm điểm
> ZREVRANK rank:sales book:7                → 1        hạng, tính từ 0
> ZSCORE rank:sales book:7                  → "3"
> ZCOUNT rank:sales 100 +inf                bao nhiêu cuốn bán từ 100 bản
```

| Lệnh | Độ phức tạp |
|---|---|
| `ZADD`, `ZINCRBY`, `ZREM`, `ZRANK`, `ZREVRANK` | O(log n) |
| `ZSCORE`, `ZCARD` | O(1) |
| `ZRANGE` theo hạng hoặc theo điểm | O(log n + số phần tử lấy) |
| `ZUNIONSTORE`, `ZINTERSTORE` | O(tổng) + O(kết quả × log) |

Hạng của một cuốn trong một triệu cuốn mất vài chục bước. Cùng câu hỏi đó trong SQL là đếm mọi dòng có số bán lớn hơn.

**Điểm không nhất thiết là điểm số.** Dùng **thời gian** làm điểm, sorted set thành danh sách theo thời gian: đơn chờ thanh toán sắp hết hạn, cửa sổ trượt để giới hạn request ([bài 7](07-counters-rate-limiting.md)).

```
> ZADD pending 1766380000 order:1001           điểm = lúc hết hạn
> ZRANGE pending -inf 1766380100 BYSCORE LIMIT 0 100     những đơn đã tới hạn
```

Ba chi tiết hay vấp:
- **Bằng điểm thì xếp theo thứ tự chữ của tên phần tử.** Muốn "ai đạt trước đứng trước" thì phải đưa thời gian vào điểm.
- Điểm là số thực 64 bit: **số nguyên chỉ chính xác tới 2⁵³**. Nhét ID 64 bit vào điểm là sai số.
- `ZRANGE … REV BYSCORE` nhận **max trước, min sau**.

### 7. Bên dưới: vì sao tập nhỏ rất rẻ

Với tập nhỏ, Redis không dùng bảng băm hay cây mà xếp mọi thứ liền nhau trong một khối bộ nhớ gọn (`listpack`). Vượt ngưỡng (vài trăm phần tử, hoặc giá trị dài) nó tự chuyển sang cấu trúc đầy đủ và **không chuyển về**.

```
> OBJECT ENCODING cart:42      → "listpack"
```

Hệ quả: một triệu hash nhỏ tốn ít bộ nhớ hơn nhiều so với hàng triệu key riêng lẻ chứa cùng dữ liệu, vì mỗi key có phần phụ trội của nó. [Bài 4](04-keys-ttl-memory.md) đo cụ thể.

---

## 💻 Code

### Giỏ hàng

Field là mã sách, giá trị là số lượng. **Không lưu giá**: giá lấy từ catalog lúc hiển thị và lúc đặt hàng, nếu không khách sẽ giữ được giá cũ trong giỏ.

```csharp
public sealed class CartService(IDatabase db)
{
    private static readonly TimeSpan Ttl = TimeSpan.FromDays(30);
    private static RedisKey Key(string customerId) => $"cart:{customerId}";

    /// Cộng thêm (hoặc bớt đi nếu quantity âm). Trả về số lượng mới.
    public async Task<long> AddAsync(string customerId, string bookId, int quantity)
    {
        var key = Key(customerId);
        // Hai lệnh, một lượt mạng: gọi cả hai rồi mới await
        var added = db.HashIncrementAsync(key, bookId, quantity);
        var ttl = db.KeyExpireAsync(key, Ttl);                 // mỗi lần động vào giỏ là gia hạn 30 ngày
        await Task.WhenAll(added, ttl);

        if (added.Result > 0) return added.Result;
        await db.HashDeleteAsync(key, bookId);                 // về 0 hoặc âm: bỏ khỏi giỏ
        return 0;
    }

    public async Task<Dictionary<string, int>> GetAsync(string customerId) =>
        (await db.HashGetAllAsync(Key(customerId)))
            .Where(e => (int)e.Value > 0)
            .ToDictionary(e => (string)e.Name!, e => (int)e.Value);
}
```

```java
@Service
@RequiredArgsConstructor
public class CartService {
    private static final Duration TTL = Duration.ofDays(30);
    private final StringRedisTemplate redis;

    public long add(String customerId, String bookId, int quantity) {
        String key = "cart:" + customerId;
        // executePipelined: gom lệnh, một lượt mạng
        List<Object> r = redis.executePipelined(new SessionCallback<Object>() {
            @Override
            @SuppressWarnings("unchecked")
            public Object execute(RedisOperations ops) {
                ops.opsForHash().increment(key, bookId, quantity);
                ops.expire(key, TTL);
                return null;                                    // bắt buộc null; kết quả nằm trong List trả về
            }
        });
        long now = (Long) r.get(0);
        if (now > 0) return now;
        redis.opsForHash().delete(key, bookId);
        return 0;
    }

    public Map<String, Integer> get(String customerId) {
        return redis.<String, String>opsForHash().entries("cart:" + customerId).entrySet().stream()
                .filter(e -> Integer.parseInt(e.getValue()) > 0)
                .collect(Collectors.toMap(Map.Entry::getKey, e -> Integer.parseInt(e.getValue())));
    }
}
```

Có một khe hở nhỏ: giữa lúc `HINCRBY` trả về 0 và lúc `HDEL`, một request khác có thể vừa thêm sách trở lại, và bị xóa oan. Với giỏ hàng, xác suất và thiệt hại đều rất nhỏ. Với tồn kho thì không chấp nhận được, và [bài 6](06-pipeline-transaction-lua.md) đóng khe hở đó bằng một script.

### Bảng xếp hạng theo ngày và theo tuần

Mỗi ngày một sorted set. Tuần là phép **cộng** bảy ngày.

```csharp
public sealed class BestSellers(IDatabase db, TimeProvider clock)
{
    private static readonly TimeZoneInfo Zone = TimeZoneInfo.FindSystemTimeZoneById("Asia/Ho_Chi_Minh");
    private DateOnly Today => DateOnly.FromDateTime(TimeZoneInfo.ConvertTime(clock.GetUtcNow(), Zone).DateTime);
    private static RedisKey Day(DateOnly d) => $"rank:sales:{d:yyyy-MM-dd}";

    public Task RecordSaleAsync(string bookId, int quantity)
    {
        var key = Day(Today);
        return Task.WhenAll(
            db.SortedSetIncrementAsync(key, bookId, quantity),
            db.KeyExpireAsync(key, TimeSpan.FromDays(15)));
    }

    public async Task<IReadOnlyList<(string BookId, long Sold)>> TopWeekAsync(int count)
    {
        RedisKey week = $"rank:sales:week:{Today:yyyy-MM-dd}";
        if (!await db.KeyExistsAsync(week))                              // tính tối đa mỗi 5 phút một lần
        {
            var days = Enumerable.Range(0, 7).Select(i => Day(Today.AddDays(-i))).ToArray();
            await db.SortedSetCombineAndStoreAsync(SetOperation.Union, week, days);     // cộng điểm
            await db.KeyExpireAsync(week, TimeSpan.FromMinutes(5));
        }
        var top = await db.SortedSetRangeByRankWithScoresAsync(week, 0, count - 1, Order.Descending);
        return top.Select(e => ((string)e.Element!, (long)e.Score)).ToList();
    }
}
```

```java
@Service
@RequiredArgsConstructor
public class BestSellers {
    private static final ZoneId ZONE = ZoneId.of("Asia/Ho_Chi_Minh");
    private final StringRedisTemplate redis;
    private final Clock clock;

    public record Entry(String bookId, long sold) {}

    private static String day(LocalDate d) { return "rank:sales:" + d; }

    public void recordSale(String bookId, int quantity) {
        String key = day(LocalDate.now(clock.withZone(ZONE)));
        redis.opsForZSet().incrementScore(key, bookId, quantity);
        redis.expire(key, Duration.ofDays(15));
    }

    public List<Entry> topWeek(int count) {
        LocalDate today = LocalDate.now(clock.withZone(ZONE));
        String week = "rank:sales:week:" + today;
        if (!Boolean.TRUE.equals(redis.hasKey(week))) {
            List<String> others = IntStream.range(1, 7).mapToObj(i -> day(today.minusDays(i))).toList();
            redis.opsForZSet().unionAndStore(day(today), others, week);
            redis.expire(week, Duration.ofMinutes(5));
        }
        var top = redis.opsForZSet().reverseRangeWithScores(week, 0, count - 1);
        return top == null ? List.of()
                : top.stream().map(t -> new Entry(t.getValue(), t.getScore().longValue())).toList();
    }
}
```

- Ngày tính theo **múi giờ nghiệp vụ**, không theo giờ UTC của server ([CI/CD bài 5](../11-ci-cd/05-build-test.md) có một lỗi thật về chuyện này).
- Hai request cùng thấy key tuần chưa có thì cùng tính một lần. Vô hại ở đây, vì kết quả giống nhau. Khi phép tính đắt, xem cách chống dồn ở [bài 5](05-caching-patterns.md).
- Bảng này **dựng lại được** từ bảng `order_lines`. Hãy viết sẵn script đó: đấy là câu trả lời cho "mất thì sao?".

### Đã xem gần đây, không trùng

`LPUSH` một cuốn xem lại lần hai sẽ tạo ra hai mục. Dùng sorted set với điểm là thời gian thì cuốn cũ được **chuyển** lên đầu:

```
> ZADD recent:42 1766380000 book:7
> ZADD recent:42 1766380050 book:9
> ZADD recent:42 1766380090 book:7          xem lại: chỉ cập nhật điểm
> ZREMRANGEBYRANK recent:42 0 -21           chỉ giữ 20 mục mới nhất
> ZRANGE recent:42 0 9 REV                  → book:7, book:9
```

`0 -21` nghĩa là từ phần tử cũ nhất tới phần tử thứ 21 tính từ cuối, tức là xóa mọi thứ ngoài 20 mục cuối.

---

## 🛒 Áp dụng vào bookstore

| Tính năng | Trước | Sau |
|---|---|---|
| Giỏ hàng | JSON, đọc–sửa–ghi, mất sách khi mở hai tab | Hash, `HINCRBY` |
| Bán chạy | `GROUP BY` 40 triệu dòng mỗi phút | `ZINCRBY` khi có đơn; đọc trong một lệnh |
| Sách theo thẻ, theo khuyến mãi | Join ba bảng | Set và `SINTER`, kết quả lưu 5 phút |
| Đã xem gần đây | List có mục trùng | Sorted set theo thời gian |
| Chi tiết sách | JSON | **Giữ nguyên JSON**: đọc cả khối, không sửa từng phần |

Hàng cuối nhắc rằng chuỗi JSON không phải là lựa chọn kém. Nó sai chỉ khi dữ liệu được **sửa từng phần bởi nhiều người**.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Đọc JSON, sửa, ghi lại | Mất cập nhật | Hash và lệnh nguyên tử, hoặc script |
| `SET` rồi `EXPIRE` riêng | Sập ở giữa là key sống mãi | `SET … EX` |
| `SET` thường lên key có TTL | Mất TTL | `KEEPTTL`, hoặc đặt lại TTL |
| List không `LTRIM` | Lớn vô hạn | `LPUSH` + `LTRIM` |
| `HGETALL`, `SMEMBERS` trên tập triệu phần tử | Chặn server | Lấy từng phần, hoặc đếm bằng `…CARD` |
| Một hash chứa mọi giỏ hàng | Key khổng lồ, không TTL riêng được | Mỗi khách một key |
| ID 64 bit làm điểm sorted set | Sai số | Để ID làm tên phần tử |
| Lưu giá trong giỏ hàng | Khách mua với giá cũ | Lấy giá lúc hiển thị và lúc đặt |
| Dùng list làm hàng đợi quan trọng | Mất message | Stream hoặc broker |

---

## 💼 Câu hỏi phỏng vấn

**1. Lưu giỏ hàng trong Redis bằng cấu trúc nào? Vì sao?**
<details><summary>Đáp án</summary>

Hash với key theo khách, field là mã sách, giá trị là số lượng. Thêm bớt bằng HINCRBY nguyên tử nên nhiều tab không ghi đè nhau, đọc cả giỏ bằng một HGETALL vì số field nhỏ, và có TTL riêng cho mỗi giỏ. Không lưu giá vì giá có thể thay đổi. Dùng JSON thì mỗi lần sửa phải đọc và ghi cả khối, dễ mất cập nhật.
</details>

**2. Bảng xếp hạng một triệu người chơi: lấy top 10 và hạng của một người bất kỳ?**
<details><summary>Đáp án</summary>

Sorted set với điểm là số điểm. ZADD hoặc ZINCRBY khi có thay đổi, O(log n). Top 10 bằng ZRANGE 0 9 REV WITHSCORES; hạng bằng ZREVRANK, O(log n). Lưu ý khi bằng điểm thì thứ tự theo tên phần tử, muốn ưu tiên người đạt trước phải kết hợp thời gian vào điểm.
</details>

**3. Khi nào dùng hash, khi nào dùng string chứa JSON?**
<details><summary>Đáp án</summary>

String JSON hợp với cache được ghi một lần và đọc nguyên khối, có cấu trúc lồng nhau. Hash hợp khi cần đọc hoặc cập nhật từng trường, nhất là khi nhiều tiến trình cùng cập nhật, vì các lệnh trên field là nguyên tử. Hash chỉ có một tầng và mọi giá trị là chuỗi.
</details>

**4. Vì sao `SINTER` có thể gây vấn đề? Khắc phục?**
<details><summary>Đáp án</summary>

Độ phức tạp là kích thước tập nhỏ nhất nhân số tập, chạy trong luồng thực thi duy nhất nên với tập lớn sẽ chặn mọi client. Giảm bằng cách dùng SINTERCARD có LIMIT nếu chỉ cần đếm, tính trước và lưu kết quả với TTL, chạy trên replica, hoặc chuyển phép giao sang database hay công cụ tìm kiếm.
</details>

**5. Làm danh sách "20 sản phẩm xem gần nhất", không trùng, thế nào?**
<details><summary>Đáp án</summary>

Sorted set cho mỗi người dùng, điểm là thời điểm xem, phần tử là mã sản phẩm. ZADD cập nhật điểm nếu đã có nên không trùng. Sau mỗi lần thêm, ZREMRANGEBYRANK 0 -21 để giữ 20 mục mới nhất, đặt TTL cho key. Đọc bằng ZRANGE REV.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Với mỗi yêu cầu, chọn cấu trúc và viết lệnh: số người đang xem một cuốn sách; danh sách yêu thích; 100 bình luận mới nhất; mã giảm giá mỗi khách dùng một lần.
2. Tái hiện lỗi hai tab: hai luồng, mỗi luồng 1.000 lần thêm sách vào giỏ JSON bằng đọc–sửa–ghi. Đếm số sách mất. Lặp lại với `HINCRBY`.

**Trung bình**
3. Thêm "hạng của tôi và hai người đứng trên, hai người đứng dưới" vào bảng xếp hạng khách mua nhiều nhất.
4. Viết bảng xếp hạng mà khi bằng điểm, người đạt điểm đó **trước** đứng trên. Gợi ý: điểm là số thực; tính xem còn bao nhiêu chữ số cho thời gian.

**Nâng cao**
5. Tạo hai set một triệu phần tử. Chạy `SINTER` trong khi `redis-cli --latency` chạy ở cửa sổ khác. Thử `SINTERCARD … LIMIT 1000` và so sánh.
6. Viết script dựng lại bảng xếp hạng 7 ngày từ PostgreSQL trong khi đơn mới vẫn vào, không đếm sót và không đếm trùng.

---

## 🔗 Tài liệu tham khảo

- [Redis data types](https://redis.io/docs/latest/develop/data-types/) · [Hashes](https://redis.io/docs/latest/develop/data-types/hashes/) · [Sorted sets](https://redis.io/docs/latest/develop/data-types/sorted-sets/) · [Lists](https://redis.io/docs/latest/develop/data-types/lists/) · [Sets](https://redis.io/docs/latest/develop/data-types/sets/)
- [Compare data types](https://redis.io/docs/latest/develop/data-types/compare-data-types/) · [Memory optimization](https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/memory-optimization/)
- Liên quan trong repo: [Spring bài 8: Caching](../02-spring-boot/08-caching.md)
