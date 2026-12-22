# Bài 16: Case study – Flash sale của bookstore 🏆

> Chuyên đề: Redis · [← Bài trước](15-performance-operations-security.md) · [Roadmap](ROADMAP.md)

> **Bối cảnh:** 20h ngày 22/12, bookstore mở bán 500 bản đặc biệt có chữ ký, giá 79.000. Năm ngoái cũng đợt này: 60.000 người vào cùng lúc, PostgreSQL có 60.000 giao dịch tranh nhau **một dòng**, cả trang web chết 25 phút, và khi sống lại thì đã bán 537 cuốn. 37 email xin lỗi. Năm nay team có Redis, mười lăm bài học, và một câu hỏi khó hơn "làm sao cho nhanh": **khi có thứ hỏng giữa chừng, điều gì phải vẫn đúng?**

Các con số và sự cố là tình huống minh họa cho bookstore giả định của chuyên đề. Riêng mục 5 là kết quả chạy thật.

## 🎯 Mục tiêu

- Ghép cache, giới hạn request, giữ chỗ, giỏ hàng, bảng xếp hạng thành một hệ thống.
- Xác định **bất biến** của hệ thống trước khi chọn công nghệ.
- Viết bộ đối soát để Redis và PostgreSQL luôn hội tụ, dù hỏng ở bước nào.
- Kiểm chứng thiết kế bằng cách cố tình làm nó hỏng.
- Rút bài học từ năm sự cố, và trình bày được thiết kế này trong phỏng vấn.

## 🧰 Chuẩn bị

Mười lăm bài trước. Cần nhất: [bài 5](05-caching-patterns.md) (cache), [bài 6](06-pipeline-transaction-lua.md) (script giữ chỗ), [bài 7](07-counters-rate-limiting.md) (giới hạn request), [bài 13](13-persistence-backup.md) và [bài 14](14-replication-sentinel-cluster.md) (khi Redis hỏng).

---

## 📚 1. Điều gì phải luôn đúng?

Bắt đầu từ đây, không phải từ sơ đồ.

| # | Bất biến | Ai giữ |
|---|---|---|
| 1 | Không bao giờ bán quá 500 cuốn | **PostgreSQL**, bằng điều kiện trong `UPDATE` |
| 2 | Mỗi khách tối đa 2 cuốn | Redis chặn sớm, PostgreSQL chốt |
| 3 | Bấm hai lần không thành hai đơn | Mã giữ chỗ duy nhất ở cả hai nơi |
| 4 | Chỗ bị bỏ sẽ được bán lại, không treo mãi | Bộ đối soát |
| 5 | Phần còn lại của trang web vẫn sống | Phễu ở mục 2 |

Redis **không** đứng ở dòng 1. Nó có thể mất lệnh ghi cuối khi chuyển node. Vai trò của nó là để 59.500 người nhận câu trả lời "hết hàng" mà không chạm tới PostgreSQL.

> Redis quyết định ai được **thử** mua. PostgreSQL quyết định ai **mua được**.

---

## 📚 2. Cái phễu

```
60.000 người
   │  trang sách: CDN 5 giây ─ L1 trong pod ─ Redis cache ─ PostgreSQL     mỗi tầng chặn phần lớn
   ▼
~48.000 lượt bấm mua
   │  giới hạn request theo tài khoản                                      chặn bot và người bấm liên tục
   ▼
reserve.lua trên redis-data                                                dưới 1 ms, một luồng, không tranh chấp
   │  ├─ hết hàng ─────────▶ trả lời ngay
   ▼
~500 lượt giữ chỗ
   │  đơn PENDING, hạn 10 phút, trong một transaction                      chốt thật sự
   ▼
PostgreSQL ──▶ thanh toán ──▶ PAID ──▶ outbox ──▶ rank:sales, email, kho
```

Mỗi tầng làm việc rẻ hơn tầng dưới nó, và chặn phần lớn số người. PostgreSQL chỉ thấy khoảng 500 giao dịch thay vì 60.000: đó là toàn bộ bí quyết.

### Mọi key trong một bảng

| Key | Server | TTL | Biến mất ngay bây giờ thì |
|---|---|---|---|
| `catalog:v3:book:7` | cache | 10 phút ± lệch | Nạp lại, một pod nạp cho mọi người |
| `rl:{an}:buy` | data | Theo chu kỳ | Khách được bấm thêm vài lần |
| `stock:{7}` | data | Không | **Tự đóng bán**, rồi dựng lại từ PostgreSQL |
| `bought:{7}`, `holds:{7}` | data | Không, xóa sau đợt bán | Dựng lại từ PostgreSQL |
| `cart:{an}` | data | 30 ngày | Khách bực; có bản ghi trong PostgreSQL |
| `rank:sales:2026-12-22` | data | 8 ngày | Tính lại từ đơn hàng |

Cột cuối là bài kiểm tra cho cả thiết kế. Không có dòng nào là "mất luôn".

Riêng đợt bán, ba key `…{7}` chưa tới 100 KB. Flash sale không phải bài toán về dung lượng.

---

## 📚 3. Hỏng ở bước nào thì sao?

Một lượt mua đi qua hai hệ thống, và không có transaction nào trùm lên cả hai:

| Hỏng ở | Redis | PostgreSQL | Khách thấy | Ai dọn |
|---|---|---|---|---|
| Trước `reserve` | – | – | Thử lại | Không cần |
| `reserve` quá giờ, không rõ kết quả | Có thể đã giữ | Không có đơn | "Đang xử lý" | Đối soát: chỗ mồ côi |
| Pod chết sau `reserve` | Đã giữ | Không có đơn | Mất kết nối | Đối soát: chỗ mồ côi |
| `COMMIT` quá giờ, không rõ kết quả | Đã giữ | **Có thể đã có đơn** | "Đang xử lý" | Đối soát, theo đúng điều PostgreSQL nói |
| Khách bỏ thanh toán | Đã giữ | Đơn quá hạn | – | Đối soát: đơn không còn hiệu lực |
| Redis lùi về quá khứ | Thiếu vài chỗ | Đủ đơn | Không gì cả | Đối soát báo động, dựng lại |

Dòng 4 có một cái bẫy: phản xạ tự nhiên là `catch` lỗi database rồi trả chỗ. Nhưng "quá giờ" không có nghĩa là "thất bại". Đơn có thể đã được ghi, và trả chỗ nghĩa là chỗ đó được giữ lần nữa cho người khác. **Không rõ kết quả thì không làm gì**, để đối soát hỏi lại nguồn sự thật.

Nhìn cả cột "Ai dọn": năm tình huống, **một** cơ chế. Đó là lý do nên viết một bộ đối soát tốt thay vì năm đoạn xử lý lỗi.

---

## 💻 4. Code

`FlashSale` lấy từ [bài 6](06-pipeline-transaction-lua.md), `RedisRateLimiter` từ [bài 7](07-counters-rate-limiting.md).

### PostgreSQL chốt

```sql
CREATE TABLE sale_stock (book_id text PRIMARY KEY, quota int NOT NULL, reserved int NOT NULL DEFAULT 0,
                         CHECK (reserved BETWEEN 0 AND quota));          -- lưới cuối cùng: vượt là lỗi, dù code viết gì

-- Trong MỘT transaction, statement_timeout 2 giây:
INSERT INTO orders (hold_id, book_id, customer_id, quantity, status, expires_at)
VALUES (:hold, :book, :customer, :qty, 'PENDING', now() + interval '10 minutes')
ON CONFLICT (hold_id) DO NOTHING;
-- 0 dòng: đơn đã có. Còn hiệu lực thì trả về "thành công", đã hết hạn thì trả về "hết hàng". Dừng ở đây.

UPDATE sale_stock SET reserved = reserved + :qty WHERE book_id = :book AND reserved + :qty <= quota;
-- 0 dòng: hết hàng → ROLLBACK
```

Job hết hạn chạy mỗi 10 giây: chuyển `PENDING` quá hạn sang `EXPIRED` và trừ `reserved`, trong cùng transaction. Nó **không** đụng tới Redis.

### Mua hàng

**C#**

```csharp
public enum CheckoutStatus { Reserved, Processing, SoldOut, OverLimit, Closed, TooFast }

public interface IOrderStore
{
    /// true: có đơn còn hiệu lực với mã này. false: hết hàng, hoặc mã đã hết hạn
    Task<bool> TryCreatePendingAsync(string holdId, string bookId, string customerId, int quantity, CancellationToken ct);
    /// PENDING chưa quá hạn và PAID, đọc từ PRIMARY: mã giữ chỗ → số lượng
    Task<IReadOnlyDictionary<string, int>> ActiveHoldsAsync(string bookId, CancellationToken ct);
}

public sealed class CheckoutService(FlashSale sale, RedisRateLimiter limiter, IOrderStore orders, ILogger<CheckoutService> log)
{
    private static readonly Limit Buy = new("buy", 5, TimeSpan.FromSeconds(10));

    public async Task<CheckoutStatus> BuyAsync(string bookId, string customerId, int quantity, string requestId, CancellationToken ct)
    {
        var rate = await limiter.CheckAsync(customerId, Buy);
        if (rate is null) return CheckoutStatus.Closed;                    // Redis hỏng: ĐÓNG. PostgreSQL không chịu nổi 60.000 người
        if (!rate.Value.Allowed) return CheckoutStatus.TooFast;

        var holdId = $"{customerId}-{requestId}";                          // requestId do client sinh: bấm lại là cùng một mã
        ReserveResult result;
        try { (result, _) = await sale.ReserveAsync(bookId, holdId, customerId, quantity); }
        catch (Exception ex) when (ex is RedisException or TimeoutException)
        {
            log.LogWarning(ex, "Không rõ kết quả giữ chỗ {Hold}", holdId);
            return CheckoutStatus.Processing;
        }
        if (result != ReserveResult.Ok)
            return result switch { ReserveResult.SoldOut => CheckoutStatus.SoldOut, ReserveResult.OverLimit => CheckoutStatus.OverLimit, _ => CheckoutStatus.Closed };

        try
        {
            if (await orders.TryCreatePendingAsync(holdId, bookId, customerId, quantity, ct)) return CheckoutStatus.Reserved;
        }
        catch (Exception ex)
        {
            log.LogWarning(ex, "Không rõ kết quả tạo đơn {Hold}", holdId);  // KHÔNG trả chỗ: đơn có thể đã được ghi
            return CheckoutStatus.Processing;
        }
        await sale.ReleaseAsync(bookId, holdId);                           // database nói rõ là không: trả ngay
        return CheckoutStatus.SoldOut;
    }
}
```

**Java**

```java
public enum CheckoutStatus { RESERVED, PROCESSING, SOLD_OUT, OVER_LIMIT, CLOSED, TOO_FAST }

public interface OrderStore {
    /** true: có đơn còn hiệu lực với mã này. false: hết hàng, hoặc mã đã hết hạn */
    boolean tryCreatePending(String holdId, String bookId, String customerId, int quantity);
    /** PENDING chưa quá hạn và PAID, đọc từ PRIMARY: mã giữ chỗ → số lượng */
    Map<String, Integer> activeHolds(String bookId);
}

@Slf4j
@Service
@RequiredArgsConstructor
public class CheckoutService {
    private static final Limit BUY = new Limit("buy", 5, Duration.ofSeconds(10));
    private final FlashSale sale;
    private final RedisRateLimiter limiter;
    private final OrderStore orders;

    public CheckoutStatus buy(String bookId, String customerId, int quantity, String requestId) {
        var rate = limiter.check(customerId, BUY);
        if (rate.isEmpty()) return CheckoutStatus.CLOSED;                  // Redis hỏng: ĐÓNG
        if (!rate.get().allowed()) return CheckoutStatus.TOO_FAST;

        var holdId = customerId + "-" + requestId;
        FlashSale.Result result;
        try { result = sale.reserve(bookId, holdId, customerId, quantity, 2); }
        catch (DataAccessException e) {
            log.warn("Không rõ kết quả giữ chỗ {}", holdId, e);
            return CheckoutStatus.PROCESSING;
        }
        switch (result) {
            case SOLD_OUT -> { return CheckoutStatus.SOLD_OUT; }
            case OVER_LIMIT -> { return CheckoutStatus.OVER_LIMIT; }
            case NOT_OPEN -> { return CheckoutStatus.CLOSED; }
            case OK -> { }
        }
        try {
            if (orders.tryCreatePending(holdId, bookId, customerId, quantity)) return CheckoutStatus.RESERVED;
        } catch (RuntimeException e) {
            log.warn("Không rõ kết quả tạo đơn {}", holdId, e);            // KHÔNG trả chỗ: đơn có thể đã được ghi
            return CheckoutStatus.PROCESSING;
        }
        sale.release(bookId, holdId);
        return CheckoutStatus.SOLD_OUT;
    }
}
```

Trang "Đang xử lý" hỏi lại trạng thái đơn theo `holdId` sau vài giây. Khách chờ thêm một chút, và nhận câu trả lời **đúng**.

### Bộ đối soát

Chạy mỗi 10 giây. So hai bên, và chỉ hành động khi thấy lệch **hai lần liên tiếp**: một chỗ vừa giữ xong mà đơn chưa kịp ghi là chuyện bình thường.

**C#**

```csharp
/// Drift khác 0: Redis tự mâu thuẫn. Missing khác rỗng: Redis đã quên những đơn có thật
public sealed record ReconcileReport(bool Open, long Drift, int Released, IReadOnlyList<string> Missing);

public sealed class SaleReconciler(IDatabase db, FlashSale sale, IOrderStore orders)
{
    private const int MaxReleasePerRun = 50;                               // phanh: truy vấn sai cũng không trả sạch cả kho
    private HashSet<string> _orphans = [], _missing = [];

    public async Task<ReconcileReport> RunOnceAsync(string bookId, int quota, CancellationToken ct)
    {
        var tx = db.CreateTransaction();                                   // đọc hai key tại CÙNG một thời điểm
        var stockTask = tx.StringGetAsync($"stock:{{{bookId}}}");
        var holdsTask = tx.HashGetAllAsync($"holds:{{{bookId}}}");
        await tx.ExecuteAsync();
        var stock = await stockTask;
        if (stock.IsNull) return new(false, 0, 0, []);                     // đang đóng bán

        var holds = (await holdsTask).ToDictionary(h => h.Name.ToString(), h => { var v = h.Value.ToString(); return int.Parse(v[(v.LastIndexOf(':') + 1)..]); });
        var active = await orders.ActiveHoldsAsync(bookId, ct);            // đọc SAU Redis

        var orphans = holds.Keys.Where(id => !active.ContainsKey(id)).ToHashSet();
        var missing = active.Keys.Where(id => !holds.ContainsKey(id)).ToHashSet();

        var released = 0;
        foreach (var id in orphans.Where(_orphans.Contains).Take(MaxReleasePerRun))
            if (await sale.ReleaseAsync(bookId, id)) released++;

        var report = new ReconcileReport(true, quota - (long)stock - holds.Values.Sum(), released, missing.Where(_missing.Contains).ToList());
        (_orphans, _missing) = (orphans, missing);
        return report;
    }
}
```

**Java**

```java
/** drift khác 0: Redis tự mâu thuẫn. missing khác rỗng: Redis đã quên những đơn có thật */
public record ReconcileReport(boolean open, long drift, int released, List<String> missing) {}

public class SaleReconciler {
    private static final int MAX_RELEASE_PER_RUN = 50;                     // phanh: truy vấn sai cũng không trả sạch cả kho
    private final StringRedisTemplate redis;
    private final FlashSale sale;
    private final OrderStore orders;
    private Set<String> orphansBefore = Set.of(), missingBefore = Set.of();

    public SaleReconciler(StringRedisTemplate redis, FlashSale sale, OrderStore orders) {
        this.redis = redis; this.sale = sale; this.orders = orders;
    }

    public synchronized ReconcileReport runOnce(String bookId, int quota) {
        List<Object> r = redis.execute(new SessionCallback<List<Object>>() {   // đọc hai key tại CÙNG một thời điểm
            @Override @SuppressWarnings("unchecked")
            public <K, V> List<Object> execute(RedisOperations<K, V> raw) {
                var ops = (RedisOperations<String, String>) raw;
                ops.multi();
                ops.opsForValue().get("stock:{" + bookId + "}");
                ops.opsForHash().entries("holds:{" + bookId + "}");
                return ops.exec();
            }
        });
        if (r.get(0) == null) return new ReconcileReport(false, 0, 0, List.of());

        long stock = Long.parseLong((String) r.get(0));
        var holds = new HashMap<String, Integer>();
        ((Map<?, ?>) r.get(1)).forEach((id, v) -> holds.put((String) id, Integer.parseInt(v.toString().substring(v.toString().lastIndexOf(':') + 1))));
        var active = orders.activeHolds(bookId);                           // đọc SAU Redis

        var orphans = holds.keySet().stream().filter(id -> !active.containsKey(id)).collect(Collectors.toSet());
        var missing = active.keySet().stream().filter(id -> !holds.containsKey(id)).collect(Collectors.toSet());

        int released = (int) orphans.stream().filter(orphansBefore::contains).limit(MAX_RELEASE_PER_RUN)
                .filter(id -> sale.release(bookId, id)).count();

        var held = holds.values().stream().mapToInt(Integer::intValue).sum();
        var report = new ReconcileReport(true, quota - stock - held, released, missing.stream().filter(missingBefore::contains).toList());
        orphansBefore = orphans; missingBefore = missing;
        return report;
    }
}
```

| Kết quả | Nghĩa | Làm gì |
|---|---|---|
| `Released` lớn hơn 0 | Khách bỏ thanh toán, hoặc lỗi giữa chừng | Bình thường. Ghi metric |
| `Drift` khác 0 | Ai đó ghi vào key ngoài script | Báo động |
| `Missing` khác rỗng | Redis vừa lùi về quá khứ | **Tự đóng bán** (`DEL stock:{7}`), chạy `StockRebuilder` ([bài 13](13-persistence-backup.md)), mở lại |

- Hai pod cùng chạy cũng không sao: `release.lua` chỉ trả mỗi chỗ một lần.
- Transaction tạo đơn phải có thời hạn **ngắn hơn** chu kỳ đối soát. Một đơn được ghi sau 25 giây có thể đến khi chỗ của nó đã được trả.
- `ActiveHoldsAsync` đọc từ replica của PostgreSQL thì mọi đơn mới đều trông như mồ côi. Đọc từ primary.

---

## 🧪 5. Cố tình làm nó hỏng

Thiết kế nói "đối soát lo được" chỉ là lời hứa cho tới khi thử. Bài test chạy 3.000 khách mua đồng thời 500 cuốn, với một PostgreSQL giả lập hay hỏng:

- 2% lượt tạo đơn ném lỗi **trước** khi ghi, 2% ném lỗi **sau** khi đã ghi.
- 25% đơn không thanh toán.
- Mỗi khách gửi trùng một phần request.

Khẳng định ở cuối, sau vài vòng đối soát:

```csharp
Assert.True(activeQuantity <= 500);                       // bất biến 1
Assert.Equal(500, stock + heldQuantity);                  // Redis nhất quán với chính nó
Assert.Equal(activeQuantity, heldQuantity);               // Redis khớp với PostgreSQL
Assert.All(perCustomer, q => Assert.True(q <= 2));        // bất biến 2
```

Kết quả thật, năm lần chạy bằng bản C# (khoảng 4.500 request mỗi lần, trên một máy, với một server tương thích Redis):

| | Lần 2 | Lần 3 | Lần 4 | Lần 5 |
|---|---|---|---|---|
| Lỗi tiêm vào (trước / sau khi ghi) | 11 / 7 | 10 / 11 | 16 / 10 | 13 / 13 |
| Ngay sau đợt mua: Redis giữ / PostgreSQL có | 500 / **495** | 500 / **491** | 500 / **486** | 500 / **492** |
| Sau khi 25% bỏ thanh toán và đối soát | 370 / 370 | 363 / 363 | 364 / 364 | 346 / 346 |
| Số cuốn cao nhất từng có đơn | 499 | 497 | 497 | 494 |

Dòng hai là lý do bộ đối soát tồn tại: lần nào cũng lệch vài cuốn, và lần nào cũng tự khớp lại. Thử thêm: khi đã bán đủ 500, xóa 4 đơn khỏi Redis như thể nó vừa lùi về quá khứ, rồi cho 50 người vào mua. Cả 50 bị PostgreSQL từ chối, và vòng đối soát thứ hai báo đúng `Missing = 4`.

### Lỗi mà bài test tìm ra

Lần chạy đầu tiên, mọi bất biến đều đúng, và **khoảng 4.000 trong 4.500 lượt nhận "tạm đóng"**. Redis hoàn toàn khỏe.

Bộ giới hạn ở [bài 7](07-counters-rate-limiting.md) bỏ cuộc sau 100 ms, một lựa chọn đúng cho API thường. Ở đây ta lại hiểu "bỏ cuộc" là "Redis hỏng, đóng bán". Khi 4.500 lượt ập vào một tiến trình cùng lúc, chúng xếp hàng **trong chính pod đó** quá 100 ms. Hai quyết định đều hợp lý, ghép lại thành một hệ thống tự đóng cửa đúng lúc đông nhất.

Cách sửa là giới hạn số lượt chạy đồng thời trong mỗi pod, để hàng đợi nằm ở nơi ta kiểm soát:

```csharp
builder.Services.AddRateLimiter(o =>
{
    o.RejectionStatusCode = StatusCodes.Status503ServiceUnavailable;
    o.AddConcurrencyLimiter("buy", c => { c.PermitLimit = 200; c.QueueLimit = 2_000; });
});
// app.UseRateLimiter();  …  app.MapPost("/sale/{id}/buy", …).RequireRateLimiting("buy");
```

Với giới hạn 200, số lượt "tạm đóng" về **0** ở lần 2 tới lần 5. Riêng lần 1 vẫn còn 866: tiến trình vừa khởi động, code chưa được biên dịch JIT. Vì vậy có thêm một dòng trong bảng ở mục 6: **làm nóng pod** bằng lượt mua giả trước khi mở bán.

Với Java, dùng `Semaphore` hoặc bulkhead của Resilience4j; ở đó số luồng của Tomcat (mặc định 200) vốn đã là một giới hạn như vậy, trừ khi bạn bật virtual thread.

---

## 📚 6. Ngày bán hàng

| Lúc | Việc |
|---|---|
| T − 7 ngày | Thử tải với 1,5 lần dự kiến. Diễn tập chuyển master và chạy `StockRebuilder` **trong lúc có tải** |
| T − 1 ngày | Đóng băng deploy. Kiểm tra sao lưu, chỗ trống của đĩa, hạn chứng chỉ |
| T − 1 giờ | Tăng số pod **trước**: tự co giãn cần vài phút, còn đám đông tới trong vài giây |
| T − 10 phút | Nạp trước cache trang sách, có lệch TTL. Làm nóng mọi pod bằng lượt mua giả vào một mã sách thử. Bật đối soát |
| T | `SET stock:{7} 500 NX`: đây là công tắc mở bán |
| T + 10 phút | Đợt chỗ quá hạn đầu tiên được trả lại |
| Bất cứ lúc nào | Công tắc dừng: `DEL stock:{7}`. Mọi lượt mua nhận "chưa mở bán", đơn đã giữ không ảnh hưởng |

Màn hình trong đêm đó chỉ cần sáu ô: số còn lại, số đang giữ, số đã trả tiền, `Drift` và `Missing`, P99 của nút mua, CPU một nhân của `redis-data`.

---

## 🏆 7. Năm sự cố

### Sự cố 1: 20h00, giá vẫn là giá cũ

Giá sale được cập nhật vào PostgreSQL đúng 20h, nhưng trang sách đã nạp trước vào cache lúc 19h50. Khách thấy 158.000 và rời đi trong mười phút đầu.

**Sửa:** không đổi giá theo lịch, mà đưa **cả hai giá và thời điểm** vào dữ liệu: `{price, salePrice, saleStartsAt}`. Cache nạp lúc nào cũng đúng.
**Bài học:** thứ gì đổi vào một giờ biết trước thì đừng dựa vào việc xóa cache đúng giờ.

### Sự cố 2: 312 cuốn về cùng một địa chỉ

Giới hạn 2 cuốn mỗi tài khoản chạy hoàn hảo. Người mua có 156 tài khoản, tạo lúc 19h.

**Sửa:** tài khoản phải có trước khi công bố đợt bán; giới hạn thêm theo địa chỉ và thẻ, kiểm tra ở bước thanh toán; hoàn các đơn vi phạm rồi bán lại.
**Bài học:** script bảo vệ con số, không bảo vệ sự công bằng. Đó là quy tắc kinh doanh, và nó cần được hỏi ra trước.

### Sự cố 3: "Hết hàng", rồi lại còn hàng

20h03 báo hết. 20h13, 118 chỗ quá hạn được trả lại, ai tình cờ tải lại trang thì mua được. Mạng xã hội gọi đó là gian lận.

**Sửa:** hai thông báo khác nhau. Còn chỗ đang giữ: "Tạm hết, có thể mở lại trước 20h15". Đã trả tiền đủ 500: "Đã bán hết".
**Bài học:** trạng thái trung gian của hệ thống là có thật. Giấu nó đi thì khách tự nghĩ ra cách giải thích.

### Sự cố 4: Sách bán chạy nhất chưa ai trả tiền

Bảng xếp hạng cộng điểm lúc giữ chỗ. Bot giữ rồi bỏ, giữ rồi bỏ, và đẩy một cuốn vô danh lên hạng nhất.

**Sửa:** chỉ cộng khi `PAID`, qua outbox, có mã chống trùng vì `ZINCRBY` chạy hai lần là sai.
**Bài học:** với mỗi con số, hỏi nó đếm **sự kiện nào**, và sự kiện đó có đảo ngược được không.

### Sự cố 5: Chuyển master lúc 20h05

Máy chứa `redis-data` chết. Sentinel chuyển sau 9 giây. Replica thiếu vài mili giây cuối: 4 chỗ đã giữ không còn trong Redis, nên 4 cuốn đã có chủ hiện ra để bán tiếp.

Bốn người mua sau đi qua Redis, và bị `UPDATE … WHERE reserved + :qty <= quota` từ chối. Họ thấy "hết hàng". Vòng đối soát thứ hai báo `Missing = 4`, tự đóng bán, dựng lại, mở lại. Tổng cộng 34 giây. Không ai bán lố, không ai phải thức dậy.

**Bài học:** đây không phải may mắn. Nó là dòng 1 của bảng bất biến, viết ra từ trước khi có dòng code nào.

---

## 📚 8. Những quyết định và cái giá

| Quyết định | Được | Mất |
|---|---|---|
| Redis hỏng thì **đóng** bán | PostgreSQL và cả trang web sống | Vài chục giây không bán được |
| Hai server Redis | Cache đầy không xóa tồn kho | Thêm một thứ phải vận hành |
| Đối soát thay cho saga, message | Một cơ chế cho mọi lỗi, dễ thử | Chỗ lỗi chờ tới 20 giây mới được bán lại |
| Sentinel, không Cluster | Đơn giản | Không chia tải được; ở quy mô này chưa cần |
| Không dùng khóa phân tán | Không có khóa để hết hạn | Phải đưa logic vào script |

Và cả những thứ **không** dùng: Redis Streams cho sự kiện đơn hàng (đã có broker), JSON và tìm kiếm trong Redis (đã có PostgreSQL), Redlock. Mỗi thứ không dùng là một thứ không hỏng lúc 20h.

**Có cần Redis không?** Với 500 người, không: `UPDATE` có điều kiện trên PostgreSQL là đủ, và đơn giản hơn nhiều. Bắt đầu từ đó, thử tải, rồi thêm Redis khi con số bảo bạn thêm.

---

## 🗺️ Bản đồ kiến thức

| Quyết định | Bài |
|---|---|
| Một luồng nên script là nguyên tử | [1](01-redis-fundamentals.md) |
| Hai server, hai chính sách | [2](02-setup-tools.md), [4](04-keys-ttl-memory.md) |
| Hash cho giỏ và chỗ giữ, sorted set cho xếp hạng | [3](03-data-structures.md) |
| Cache hai tầng, chống dồn, phiên bản key | [5](05-caching-patterns.md) |
| `reserve.lua`, `release.lua` | [6](06-pipeline-transaction-lua.md) |
| Giới hạn lượt mua, đóng khi Redis hỏng | [7](07-counters-rate-limiting.md) |
| Vì sao **không** dùng khóa ở đây | [8](08-distributed-locks.md) |
| Đẩy số còn lại tới trình duyệt bằng Pub/Sub | [9](09-pubsub-streams.md) |
| Đếm người xem bằng HyperLogLog | [10](10-special-structures.md) |
| Timeout, một kết nối dùng chung, serializer | [11](11-spring-data-redis.md), [12](12-dotnet-stackexchange-redis.md) |
| Redis lùi về quá khứ, `StockRebuilder` | [13](13-persistence-backup.md) |
| Mất ghi khi chuyển master, `min-replicas-to-write` | [14](14-replication-sentinel-cluster.md) |
| ACL theo service, cảnh báo, runbook | [15](15-performance-operations-security.md) |

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Để Redis giữ bất biến "không bán lố" | Chuyển master là bán lố | Điều kiện và `CHECK` ở PostgreSQL |
| Quá giờ thì coi là thất bại | Trả chỗ của một đơn có thật | "Không rõ", để đối soát quyết định |
| Đối soát hành động ngay lần đầu thấy lệch | Trả chỗ của đơn đang ghi dở | Hai lần liên tiếp |
| Đối soát không có phanh | Một truy vấn sai trả sạch cả kho | Giới hạn mỗi vòng |
| Redis hỏng thì gọi thẳng PostgreSQL | Kéo sập cả trang web | Đóng bán |
| Mã request sinh ở server | Bấm hai lần thành hai đơn | Client sinh, server ghép với khách |
| Chỉ thử đường thuận | Lỗi đầu tiên gặp lúc 20h | Tiêm lỗi vào test |
| Chỉ kiểm tra "không bán lố" | Hệ thống từ chối 90% khách mà test vẫn xanh | Kiểm tra cả tỉ lệ khách được phục vụ |

---

## 💼 Câu hỏi phỏng vấn

**1. Thiết kế flash sale 500 sản phẩm cho 60.000 người.**
<details><summary>Đáp án</summary>

Nêu bất biến trước: không bán lố, giới hạn mỗi khách, không trùng đơn. Dựng phễu: CDN và cache cho trang, giới hạn request, script nguyên tử trên Redis để chọn khoảng 500 người, rồi PostgreSQL chốt bằng cập nhật có điều kiện. Đơn chờ có thời hạn. Bộ đối soát đưa Redis về khớp với PostgreSQL. Redis hỏng thì đóng bán. Nói rõ phương án đơn giản hơn nếu lượng truy cập nhỏ.
</details>

**2. Redis và PostgreSQL không chung transaction. Làm sao giữ nhất quán?**
<details><summary>Đáp án</summary>

Chọn một nơi làm nguồn sự thật, ở đây là PostgreSQL. Mọi thao tác idempotent nhờ một mã duy nhất. Khi không rõ kết quả thì không đoán. Một tiến trình đối soát định kỳ so hai bên và sửa Redis theo PostgreSQL. Hệ thống nhất quán sau một khoảng ngắn, còn bất biến quan trọng thì luôn được giữ bởi ràng buộc của database.
</details>

**3. Giao dịch tạo đơn bị timeout. Có trả lại chỗ trong Redis không?**
<details><summary>Đáp án</summary>

Không trả ngay. Timeout chỉ cho biết không nhận được trả lời; giao dịch có thể đã commit. Trả chỗ sẽ cho người khác giữ chỗ của một đơn có thật. Báo khách đang xử lý, tra lại theo mã giữ chỗ, và để đối soát trả chỗ nếu database xác nhận không có đơn.
</details>

**4. Vì sao không dùng khóa phân tán quanh việc trừ kho?**
<details><summary>Đáp án</summary>

Khóa buộc mọi người xếp hàng qua nhiều lượt mạng, có thể hết hạn giữa chừng, và thêm trạng thái phải dọn. Script chạy nguyên tử trên server trong dưới một mili giây, không có gì để hết hạn. Khóa chỉ hợp khi phần việc cần bảo vệ nằm ngoài Redis và không diễn đạt được bằng cập nhật có điều kiện.
</details>

**5. Redis chuyển master và mất vài lượt giữ chỗ. Hậu quả và cách xử lý?**
<details><summary>Đáp án</summary>

Tồn kho trong Redis cao hơn thực tế, nên có thêm người được giữ chỗ, nhưng cập nhật có điều kiện ở PostgreSQL từ chối họ: không bán lố. Đối soát thấy đơn có thật mà Redis không có, tự đóng bán, dựng lại từ PostgreSQL rồi mở lại. Giảm khả năng xảy ra bằng `min-replicas-to-write`.
</details>

**6. Khi nào flash sale không cần Redis?**
<details><summary>Đáp án</summary>

Khi PostgreSQL chịu được số giao dịch tranh một dòng trong đỉnh tải, thường là vài trăm mỗi giây. Cập nhật có điều kiện đã đúng và đơn giản. Đo bằng thử tải trước; mỗi hệ thống thêm vào là một chế độ hỏng thêm vào.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Viết bảng "biến mất ngay bây giờ thì sao" cho mọi key Redis trong dự án của bạn. Có dòng nào không trả lời được không?
2. Dựng phiên bản chỉ có PostgreSQL. Thử tải để tìm con số mà từ đó nó bắt đầu chậm.

**Trung bình**
3. Thêm lỗi mới vào bài test ở mục 5: pod chết ngay sau `reserve`. Bộ đối soát có dọn được không, sau bao lâu?
4. Thêm phòng chờ: vào sớm được số ngẫu nhiên, mở bán thì phục vụ theo số. Dùng cấu trúc nào? Mất nó thì sao?

**Nâng cao: dự án tổng hợp**
5. Dựng trọn hệ thống bằng Docker Compose: hai Redis, Sentinel, PostgreSQL, service C# hoặc Java, Prometheus. Tiêu chí hoàn thành:
   - 20.000 người ảo, 500 cuốn, P99 của nút mua dưới 200 ms, PostgreSQL dưới 50% CPU.
   - `docker pause` master giữa chừng: không bán lố, tự mở bán lại.
   - Khôi phục Redis từ bản sao lưu 5 phút trước giữa chừng: đối soát phát hiện, không ai can thiệp.
   - Tắt hẳn cả hai Redis: trang sách vẫn xem được, nút mua báo tạm đóng.
   - Kết thúc: số đơn `PAID` + `EXPIRED` khớp với mọi lượt giữ, `Drift` bằng 0.
6. Đưa thiết kế cho một người khác, nhờ họ tìm một cách bán được 501 cuốn. Viết lại điều bạn học được.

---

## 🔗 Tài liệu tham khảo

- Martin Kleppmann: *Designing Data-Intensive Applications* (O'Reilly, 2017), chương 7 và 9
- [Redis: Scripting with Lua](https://redis.io/docs/latest/develop/programmability/eval-intro/) · [PostgreSQL: Explicit Locking](https://www.postgresql.org/docs/current/explicit-locking.html)
- [Google SRE: Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/) · [AWS Builders' Library: Idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/)
- Liên quan trong repo: [Kafka bài 17: Case study](../10-kafka/17-case-study-bookstore.md) · [RabbitMQ bài 17: Case study](../09-rabbitmq/17-case-study-bookstore.md) · [CI/CD bài 16: Case study](../11-ci-cd/16-case-study-bookstore.md)

---

🎉 **Hết chuyên đề Redis.** Quay lại [ROADMAP](ROADMAP.md) để ôn theo lộ trình, hoặc làm dự án tổng hợp ở bài tập 5.
