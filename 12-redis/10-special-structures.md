# Bài 10: Cấu trúc đặc biệt 🔵

> Chuyên đề: Redis · [← Bài trước](09-pubsub-streams.md) · [Roadmap](ROADMAP.md) · [Bài sau →](11-spring-data-redis.md)

> **Bối cảnh:** Phòng marketing muốn biết "hôm nay có bao nhiêu người **khác nhau** xem mỗi cuốn sách". Team dùng set: `SADD viewers:7:2026-12-22 <khách>`. Với 200.000 đầu sách và một đợt quảng cáo, chỉ riêng tính năng này chiếm 9 GB RAM. Có người thay `SADD` bằng `PFADD`, và 9 GB còn dưới 1 GB, đổi lấy sai số khoảng 1%. Marketing không quan tâm là 48.210 hay 48.600 người. Phấn khởi, một người khác dùng cùng cấu trúc đó để kiểm tra "khách này đã nhận mã giảm giá chưa", và phát hiện nó **không trả lời được câu hỏi đó**. Mỗi cấu trúc trong bài này rất giỏi ở đúng một câu hỏi. Biết câu hỏi nào thì đáng giá hơn thuộc lòng lệnh.

Bài ở mức 🔵: đọc để biết chúng tồn tại và khi nào nghĩ tới. Cần dùng cái nào thì quay lại tài liệu chính thức của cái đó.

## 🎯 Mục tiêu

- Ghép đúng **câu hỏi** với cấu trúc: đếm gần đúng, đánh dấu có/không, "gần đây", "có thể đã thấy", tìm kiếm, "giống nhau".
- Hiểu cái giá của **cấu trúc xác suất**: sai số bao nhiêu, sai về phía nào.
- Biết những gì Redis 8 có sẵn: JSON, Bloom filter, tìm kiếm, vector set.
- Nhận ra khi nào nên để việc này cho PostgreSQL, Elasticsearch hay một công cụ chuyên dụng.

## 🧰 Chuẩn bị

- [Bài 3](03-data-structures.md). Redis 8 (JSON, Bloom, tìm kiếm có sẵn). Với Valkey hoặc bản cũ hơn, bốn mục cuối cần mô-đun riêng.

---

## 📚 Chọn theo câu hỏi

| Câu hỏi | Cấu trúc | Chính xác? |
|---|---|---|
| Có **bao nhiêu** người khác nhau? | HyperLogLog | Sai số khoảng 0,81% |
| Người số N **có** làm việc này không? (N là số nhỏ, liên tục) | Bitmap | Chính xác |
| Cửa hàng nào **trong bán kính** 5 km? | Geo | Gần như chính xác |
| Cái này **có thể đã gặp** chưa? | Bloom filter | "Chưa" thì chắc chắn; "rồi" có thể nhầm |
| Sửa **một chỗ** trong tài liệu lồng nhau? | JSON | |
| Tìm theo từ khóa, lọc, sắp xếp? | Redis Search | |
| Cuốn nào **giống** cuốn này? | Vector set | Gần đúng, chỉnh được |

---

## 📚 1. HyperLogLog: đếm khác nhau

```
> PFADD uv:7:2026-12-22 khách-1 khách-2 khách-1
> PFCOUNT uv:7:2026-12-22                         → 2
> PFCOUNT uv:7:2026-12-21 uv:7:2026-12-22         → số người khác nhau trong CẢ HAI ngày
> PFMERGE uv:7:week uv:7:2026-12-16 uv:7:2026-12-17 …
```

Dù đếm 100 người hay 100 triệu người, mỗi key tốn **tối đa 12 KB** (ít hơn khi còn ít phần tử). Nó không nhớ ai đã được thêm, chỉ nhớ đủ để ước lượng số lượng.

- **Gộp được**: cộng số người của 7 ngày sẽ đếm trùng người quay lại; `PFCOUNT` nhiều key thì không.
- **Không hỏi được** "khách 42 có trong đó không?", và không liệt kê được. Đó là điều người thứ hai trong Bối cảnh gặp phải.
- Tập nhỏ (vài trăm người) thì dùng set cho chính xác.

---

## 📚 2. Bitmap: có hay không, cho hàng triệu người

Một chuỗi được dùng như dãy bit. Vị trí là số thứ tự người dùng.

```
> SETBIT checkin:2026-12-22 42 1                  khách số 42 điểm danh
> GETBIT checkin:2026-12-22 42                    → 1
> BITCOUNT checkin:2026-12-22                     → bao nhiêu người
> BITOP AND both checkin:2026-12-21 checkin:2026-12-22      điểm danh cả hai ngày
```

Mười triệu người tốn 1,25 MB mỗi ngày. Hai điều kiện để dùng được:
- ID phải là **số nhỏ và liên tục**. `SETBIT k 4000000000 1` cấp phát ngay 500 MB cho **một** bit. UUID thì không dùng được.
- Dữ liệu dày. Chỉ 100 người trong 10 triệu điểm danh thì set nhỏ hơn.

(Từ Redis 8.12, bitmap thưa được nén bằng Roaring bitmap nên bớt tốn hơn; quy tắc trên vẫn là thói quen tốt.)

Biến thể hay dùng: mỗi **khách** một bitmap, vị trí là ngày trong năm. 365 ngày điểm danh vừa trong 46 byte.

---

## 📚 3. Geo: quanh đây có gì

```
> GEOADD stores 106.7009 10.7769 quận-1  106.6297 10.8231 tân-bình
> GEOSEARCH stores FROMLONLAT 106.69 10.78 BYRADIUS 5 km ASC COUNT 3 WITHDIST
1) 1) "quận-1"  2) "1.2399"
```

Bên dưới là sorted set, điểm là tọa độ đã mã hóa. Nhớ **kinh độ trước, vĩ độ sau**; đảo ngược thì cửa hàng Sài Gòn nằm ngoài khơi, hoặc bị báo lỗi vì vượt giới hạn vĩ độ.

Hợp với "tìm điểm gần nhất" có hàng nghìn tới hàng triệu điểm thay đổi liên tục, như vị trí shipper. Cần đa giác, đường đi, kết hợp với dữ liệu khác thì dùng PostGIS. Với 12 cửa hàng của bookstore thì một vòng lặp trong bộ nhớ là đủ.

---

## 📚 4. Bloom filter: chắc chắn chưa, hoặc có thể rồi

```
> BF.RESERVE isbn:known 0.001 1000000             tỉ lệ nhầm 0,1%, cho 1 triệu phần tử
> BF.ADD isbn:known 9786042088541
> BF.EXISTS isbn:known 9786042088541              → 1    có THỂ có
> BF.EXISTS isbn:known 0000000000000              → 0    CHẮC CHẮN không có
```

Sai số chỉ nghiêng về **một phía**: "không có" luôn đúng, "có" thỉnh thoảng nhầm. Một triệu phần tử với tỉ lệ nhầm 0,1% tốn chưa tới 2 MB.

Vì thế nó hợp làm **người gác cửa**: chặn những câu hỏi chắc chắn vô ích trước khi tới nơi đắt tiền.

| Dùng tốt | Vì nhầm "có" chỉ dẫn tới |
|---|---|
| Chặn ID không tồn tại ([bài 5](05-caching-patterns.md), mục 6) | Một lần hỏi database thừa |
| Bỏ qua URL đã thu thập | Bỏ sót 0,1% trang |
| Gợi ý sách chưa xem | Bỏ qua một cuốn thật ra chưa xem |

**Không dùng** cho "khách này đã nhận mã chưa": nhầm một lần là một khách bị từ chối oan. Việc đó cần set, hoặc ràng buộc trong database.

- Không xóa được phần tử. Cần xóa thì dùng Cuckoo filter (`CF.*`), hoặc dựng lại định kỳ.
- Vượt số lượng đã khai báo thì Redis tự thêm tầng, và nó chậm dần, tốn hơn. Khai báo rộng rãi ngay từ đầu.
- Phải **nạp sẵn** từ database. Bộ lọc trống trả lời "không có" cho mọi thứ, và chặn hết khách thật. Khi Redis mất dữ liệu, phải coi bộ lọc là không dùng được cho tới khi nạp lại xong.

Cùng họ có `TOPK.*` (những phần tử xuất hiện nhiều nhất) và `CMS.*` (đếm gần đúng cho rất nhiều phần tử).

---

## 📚 5. JSON

```
> JSON.SET book:7 $ '{"title":"Nhà giả kim","price":79000,"tags":["văn học"],"stock":{"hn":3,"hcm":5}}'
> JSON.GET book:7 $.stock.hcm                     → [5]
> JSON.NUMINCRBY book:7 $.stock.hcm -1            → [4]     sửa đúng một chỗ, nguyên tử
> JSON.ARRAPPEND book:7 $.tags '"bán chạy"'
```

So với chuỗi JSON: đọc và sửa **từng phần** mà không phải kéo cả tài liệu về. So với hash: lồng nhau được và giữ kiểu số. Cái giá là tốn bộ nhớ hơn chuỗi thường, và phân tích cú pháp ở server.

Chỉ cần đọc nguyên khối thì chuỗi thường vẫn rẻ và nhanh nhất. Lý do mạnh nhất để dùng JSON là để **tìm kiếm** trên nó.

---

## 📚 6. Tìm kiếm

Đánh chỉ mục trên hash hoặc JSON, tự cập nhật khi dữ liệu đổi:

```
> FT.CREATE idx:book ON JSON PREFIX 1 book: SCHEMA
    $.title AS title TEXT WEIGHT 2
    $.price AS price NUMERIC SORTABLE
    $.tags[*] AS tag TAG
> FT.SEARCH idx:book "@title:(giả kim) @price:[50000 100000] @tag:{văn học}" SORTBY price LIMIT 0 10
```

| | Redis Search | PostgreSQL | Elasticsearch |
|---|---|---|---|
| Dữ liệu | Vừa trong RAM | Bất kỳ | Rất lớn |
| Độ trễ | Rất thấp | Thấp tới vừa | Thấp |
| Tiếng Việt | **Không có** bộ tách từ riêng; dấu cách vẫn tách được từng tiếng | `unaccent`, `pg_trgm` | Có plugin tách từ |
| Thêm gì để vận hành | Không | Không | Một cụm riêng |

Với tiếng Việt, thường phải tự lưu thêm một trường **đã bỏ dấu** để khách gõ "nha gia kim" vẫn ra. Bookstore giữ tìm kiếm chính ở nơi khác, và chỉ dùng Redis Search cho ô gợi ý khi gõ, nơi mỗi mili giây đều thấy được.

---

## 📚 7. Vector set: tìm thứ giống nhau

Một mô hình AI biến mô tả sách thành một dãy số (embedding). Sách có nội dung gần nhau thì hai dãy số gần nhau. Vector set (từ Redis 8.0) lưu chúng và tìm những phần tử gần nhất:

```
> VADD similar:books VALUES 4 0.12 -0.98 0.33 0.05 book:7
> VADD similar:books VALUES 4 0.10 -0.95 0.30 0.09 book:9 SETATTR '{"lang":"vi","price":79000}'
> VSIM similar:books ELE book:7 COUNT 5 WITHSCORES
> VSIM similar:books ELE book:7 COUNT 5 FILTER '.lang == "vi" and .price < 100000'
```

(Embedding thật có vài trăm tới vài nghìn chiều, và được gửi dạng nhị phân bằng `FP32` thay vì `VALUES`.)

Dùng cho "sách tương tự", tìm theo ý nghĩa, và cache câu trả lời của mô hình ngôn ngữ cho những câu hỏi gần giống nhau. Kết quả là **gần đúng**, đổi lấy tốc độ. Mọi vector phải đến từ **cùng một mô hình**: đổi mô hình là phải tính lại tất cả.

Nếu dữ liệu đã ở PostgreSQL và có dưới vài triệu vector, `pgvector` là lựa chọn đơn giản hơn: lọc bằng SQL, cùng transaction, không cần đồng bộ sang nơi khác.

---

## 💻 Code

### Đếm người xem khác nhau

```csharp
public sealed class UniqueViewers(IDatabase db)
{
    private static RedisKey Key(string bookId, DateOnly d) => $"uv:{{{bookId}}}:{d:yyyy-MM-dd}";

    public Task RecordAsync(string bookId, string visitorId, DateOnly today)
    {
        var key = Key(bookId, today);
        return Task.WhenAll(db.HyperLogLogAddAsync(key, visitorId), db.KeyExpireAsync(key, TimeSpan.FromDays(35)));
    }

    /// Số người khác nhau trong cả khoảng, không đếm trùng người quay lại
    public Task<long> CountAsync(string bookId, DateOnly to, int days) =>
        db.HyperLogLogLengthAsync(Enumerable.Range(0, days).Select(i => Key(bookId, to.AddDays(-i))).ToArray());
}
```

```java
@Service
@RequiredArgsConstructor
public class UniqueViewers {
    private final StringRedisTemplate redis;

    private static String key(String bookId, LocalDate d) { return "uv:{" + bookId + "}:" + d; }

    public void record(String bookId, String visitorId, LocalDate today) {
        redis.opsForHyperLogLog().add(key(bookId, today), visitorId);
        redis.expire(key(bookId, today), Duration.ofDays(35));
    }

    public long count(String bookId, LocalDate to, int days) {
        return redis.opsForHyperLogLog().size(
                IntStream.range(0, days).mapToObj(i -> key(bookId, to.minusDays(i))).toArray(String[]::new));
    }
}
```

Dấu `{…}` để `PFCOUNT` nhiều key chạy được trong Cluster ([bài 14](14-replication-sentinel-cluster.md)).

### Người gác cửa bằng Bloom filter

Hai thư viện chính không có hàm riêng cho `BF.*`; gửi lệnh trực tiếp là đủ (hoặc dùng NRedisStack, Jedis, Redisson):

```csharp
public sealed class BookIdGate(IDatabase db)
{
    private const string Filter = "bloom:book-ids", Ready = "bloom:book-ids:ready";

    /// false: chắc chắn không tồn tại. true: có thể có, hoặc bộ lọc chưa sẵn sàng.
    public async Task<bool> MayExistAsync(string bookId)
    {
        try
        {
            var ready = db.KeyExistsAsync(Ready);
            var hit = db.ExecuteAsync("BF.EXISTS", Filter, bookId);
            return !await ready || (long)await hit == 1;               // chưa nạp xong thì cho qua hết
        }
        catch (RedisException) { return true; }                         // người gác vắng mặt thì mở cửa
    }

    public async Task RebuildAsync(IAsyncEnumerable<string> allIds, long expected)
    {
        await db.KeyDeleteAsync([Ready, Filter]);
        await db.ExecuteAsync("BF.RESERVE", Filter, "0.001", expected * 2);
        await foreach (var chunk in allIds.Chunk(1_000))
            await db.ExecuteAsync("BF.MADD", [Filter, .. chunk]);
        await db.StringSetAsync(Ready, 1);
    }
}
```

(`Chunk` cho `IAsyncEnumerable` có sẵn trong .NET 10.) Sách mới phải được thêm vào bộ lọc **ngay khi tạo**, nếu không trang của nó trả về "không tồn tại" cho tới lần dựng lại kế tiếp.

---

## 🛒 Áp dụng vào bookstore

| Nhu cầu | Quyết định | Lý do |
|---|---|---|
| Người xem khác nhau mỗi cuốn, mỗi ngày | **HyperLogLog** | 9 GB còn dưới 1 GB, sai số chấp nhận được |
| Khách đã nhận mã chưa | **Ràng buộc trong PostgreSQL** | Phải chính xác |
| Điểm danh mỗi ngày nhận xu | **Bitmap** theo khách | Vài chục byte mỗi năm |
| Bot dò ID sách | **Cache âm** trước đã | Chưa đủ lớn để cần Bloom |
| Gợi ý khi gõ vào ô tìm kiếm | **Redis Search**, có trường bỏ dấu | Độ trễ thấp |
| Cửa hàng gần bạn | **Danh sách trong bộ nhớ** | 12 cửa hàng |
| Sách tương tự | **pgvector** | 400.000 cuốn, dữ liệu vốn ở PostgreSQL |

Bốn trong bảy dòng kết thúc bằng "không dùng cấu trúc đặc biệt". Đó là tỉ lệ khỏe mạnh.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| HyperLogLog để hỏi "có trong tập không" | Không có câu trả lời | Set, Bloom |
| Cộng `PFCOUNT` từng ngày thành tuần | Đếm trùng | `PFCOUNT` nhiều key |
| Bitmap với ID lớn hoặc UUID | Cấp phát hàng trăm MB | Set, hoặc ánh xạ sang số liên tục |
| Vĩ độ trước kinh độ | Sai vị trí | Kinh độ trước |
| Bloom filter để từ chối quyền lợi của khách | Từ chối oan | Kiểm tra chính xác |
| Bloom chưa nạp mà đã dùng | Chặn hết khách thật | Cờ sẵn sàng, mặc định cho qua |
| JSON của Redis cho cache đọc nguyên khối | Tốn hơn, không được gì | Chuỗi thường |
| Trộn vector của hai mô hình | Kết quả vô nghĩa | Tính lại toàn bộ khi đổi mô hình |

---

## 💼 Câu hỏi phỏng vấn

**1. Đếm số người dùng khác nhau mỗi ngày với hàng chục triệu người, tiết kiệm bộ nhớ thế nào?**
<details><summary>Đáp án</summary>

HyperLogLog: mỗi key tối đa khoảng 12 KB bất kể số phần tử, sai số chuẩn khoảng 0,81%, gộp được nhiều ngày mà không đếm trùng. Đổi lại không kiểm tra được một người cụ thể và không liệt kê được. Nếu cần chính xác và ID là số liên tục thì dùng bitmap.
</details>

**2. Bloom filter cho kết quả sai theo hướng nào? Vì sao quan trọng?**
<details><summary>Đáp án</summary>

Có thể báo nhầm là có trong khi không có, nhưng không bao giờ báo không có khi thật sự có. Vì vậy chỉ dùng ở nơi báo nhầm "có" gây thêm ít việc, như chặn trước truy vấn vô ích, không dùng khi báo nhầm gây hại cho người dùng. Bộ lọc phải được nạp đủ trước khi dùng.
</details>

**3. Khi nào bitmap là lựa chọn tồi?**
<details><summary>Đáp án</summary>

Khi ID lớn, thưa hoặc không phải số, vì bộ nhớ tỉ lệ với vị trí lớn nhất chứ không phải số bit được bật. Khi chỉ một tỉ lệ rất nhỏ người dùng có dữ liệu thì set tốn ít hơn. Các bản Redis mới nén bitmap thưa nên đỡ hơn, nhưng vẫn cần chú ý.
</details>

**4. Có nên thay Elasticsearch bằng Redis Search không?**
<details><summary>Đáp án</summary>

Phụ thuộc: Redis Search phù hợp khi dữ liệu vừa trong RAM, cần độ trễ rất thấp, truy vấn không quá phức tạp và đã có Redis. Elasticsearch tốt hơn khi dữ liệu rất lớn, cần phân tích ngôn ngữ phong phú như tách từ tiếng Việt, tổng hợp phức tạp. Với quy mô nhỏ, tìm kiếm toàn văn của PostgreSQL thường đã đủ.
</details>

**5. Vector set dùng để làm gì?**
<details><summary>Đáp án</summary>

Lưu các embedding và tìm những phần tử gần nhất theo độ tương đồng, dùng cho gợi ý sản phẩm tương tự, tìm theo ngữ nghĩa, cache theo ngữ nghĩa cho mô hình ngôn ngữ. Kết quả là gần đúng. Các vector phải từ cùng một mô hình. Nếu dữ liệu ở PostgreSQL với quy mô vừa, pgvector có thể đơn giản hơn.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Thêm 100.000 ID vào một set và một HyperLogLog; so `MEMORY USAGE` và kết quả đếm.
2. Ghi điểm danh 30 ngày cho một khách bằng bitmap; đếm số ngày bằng `BITCOUNT`.

**Trung bình**
3. Dựng Bloom filter với 100.000 ID có thật, hỏi 100.000 ID không tồn tại, và đo tỉ lệ nhầm thực tế. Vượt số lượng khai báo gấp ba thì sao?
4. Tạo chỉ mục tìm kiếm cho 1.000 cuốn sách có trường bỏ dấu; làm gợi ý khi gõ, và đo độ trễ.

**Nâng cao**
5. Tính "chuỗi ngày điểm danh liên tiếp dài nhất" từ bitmap, không tải từng bit về client.
6. Tạo embedding cho mô tả của 1.000 cuốn sách bằng một mô hình bất kỳ. So danh sách "tương tự" của vector set với pgvector: kết quả, độ trễ, và công sức giữ đồng bộ.

---

## 🔗 Tài liệu tham khảo

- [HyperLogLog](https://redis.io/docs/latest/develop/data-types/probabilistic/hyperloglogs/) · [Bitmaps](https://redis.io/docs/latest/develop/data-types/bitmaps/) · [Geospatial](https://redis.io/docs/latest/develop/data-types/geospatial/) · [Bloom filter](https://redis.io/docs/latest/develop/data-types/probabilistic/bloom-filter/)
- [JSON](https://redis.io/docs/latest/develop/data-types/json/) · [Search](https://redis.io/docs/latest/develop/ai/search-and-query/) · [Vector sets](https://redis.io/docs/latest/develop/data-types/vector-sets/)
- [Bloom filter calculator](https://hur.st/bloomfilter/) · [pgvector](https://github.com/pgvector/pgvector)
