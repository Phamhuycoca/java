# Bài 11: Flyweight 🔵

> Chuyên đề: Design Pattern · [← Bài trước](10-facade.md) · [Roadmap](ROADMAP.md) · [Bài sau →](12-proxy.md)

> **Bối cảnh:** Job đối soát cuối ngày của bookstore nạp **2 triệu** dòng đơn hàng vào bộ nhớ. Mỗi dòng có object `ShippingZone` gồm mã tỉnh, tên tỉnh, vùng miền, bảng phí, đơn vị tiền tệ... và mỗi dòng **tạo một object riêng**, dù cả nước chỉ có vài chục tỉnh/thành. Job ngốn vài GB RAM rồi bị container kill (OOMKilled). Flyweight giải quyết bằng cách **chia sẻ** phần dữ liệu giống nhau thay vì nhân bản nó hàng triệu lần.

## 🎯 Mục tiêu

- Phân biệt **intrinsic state** (dùng chung được) và **extrinsic state** (riêng của từng ngữ cảnh).
- Cài Flyweight factory trả object bất biến dùng chung theo khóa.
- Nhận ra Flyweight có sẵn: string interning, `Integer.valueOf` cache, enum, `static readonly`.
- Biết đo trước khi tối ưu, và tránh các bẫy như so sánh `==` trên `Integer`.

## 🧰 Chuẩn bị

- Kiểu tham chiếu, kiểu giá trị, bộ nhớ: [C# bài 14: Hiệu năng & Bộ nhớ](../07-csharp-core/14-performance-memory.md).
- record, bất biến: [C# bài 4](../07-csharp-core/04-struct-record-enum.md).
- Đã học [Singleton](01-singleton.md) và [Prototype](05-prototype.md).

---

## 📚 Lý thuyết

### Vấn đề & ý tưởng

GoF: *"Dùng chia sẻ để hỗ trợ hiệu quả một số lượng lớn object nhỏ."*

Tách dữ liệu của object thành hai phần:

| | Intrinsic state | Extrinsic state |
|---|---|---|
| Là gì | Phần **giống nhau** giữa nhiều object, không phụ thuộc ngữ cảnh | Phần **riêng** của từng ngữ cảnh |
| Ví dụ | Tỉnh "79": tên "TP. Hồ Chí Minh", vùng "Nam", phí nền 20.000đ | Đơn hàng nào, địa chỉ chi tiết, cân nặng |
| Lưu ở | Object flyweight **dùng chung** | Object ngữ cảnh, hoặc truyền vào khi gọi method |
| Điều kiện | **Bất biến** (bắt buộc) | Tự do |

```
 Không Flyweight: 2.000.000 dòng × 1 ShippingZone mới      Có Flyweight: 2.000.000 dòng → 34 ShippingZone dùng chung
 ┌────────┐   ┌───────────────┐                           ┌────────┐
 │ dòng 1 │──►│ HCM, Nam, 20k │                           │ dòng 1 │──┐
 ├────────┤   ├───────────────┤                           ├────────┤  │   ┌───────────────┐
 │ dòng 2 │──►│ HCM, Nam, 20k │  (trùng!)                 │ dòng 2 │──┼──►│ HCM, Nam, 20k │
 ├────────┤   ├───────────────┤                           ├────────┤  │   └───────────────┘
 │ dòng 3 │──►│ HCM, Nam, 20k │  (trùng!)                 │ dòng 3 │──┘
 └────────┘   └───────────────┘                           └────────┘
```

### Cấu trúc

```mermaid
classDiagram
    class ShippingZone {
        <<flyweight, bất biến>>
        +ProvinceCode
        +ProvinceName
        +Region
        +BaseFee
        +FeeFor(weightGram) decimal
    }
    class ShippingZones {
        <<factory>>
        -cache: Dictionary
        +Get(code) ShippingZone
    }
    class OrderLine {
        +OrderId
        +WeightGram
        +Zone: ShippingZone
    }
    ShippingZones o--> ShippingZone : cache
    OrderLine --> ShippingZone : dùng chung
```

| Thành phần | Vai trò |
|---|---|
| Flyweight | Object bất biến chứa intrinsic state; method nhận extrinsic state qua tham số (`FeeFor(weightGram)`) |
| Flyweight Factory | Trả flyweight **có sẵn** theo khóa, chỉ tạo khi chưa có |
| Client / Context | Giữ tham chiếu tới flyweight + extrinsic state của mình |

### Ví dụ tối giản

**C#**

```csharp
public sealed record ShippingZone(string ProvinceCode, string ProvinceName, string Region, decimal BaseFee)
{
    // Extrinsic state (cân nặng) đi vào qua tham số, không lưu trong flyweight
    public decimal FeeFor(int weightGram) => BaseFee + Math.Max(0, weightGram - 500) / 500 * 5_000m;
}

public static class ShippingZones
{
    private static readonly ConcurrentDictionary<string, ShippingZone> Cache = new();

    public static ShippingZone Get(string code, Func<string, ShippingZone> load) =>
        Cache.GetOrAdd(code, load);              // cùng code → cùng một object

    public static int Count => Cache.Count;
}

public readonly record struct OrderLine(long OrderId, int WeightGram, ShippingZone Zone)
{
    public decimal ShippingFee => Zone.FeeFor(WeightGram);
}

// Dùng
ShippingZone Load(string code) => code switch
{
    "01" => new("01", "Hà Nội", "Bắc", 22_000),
    "79" => new("79", "TP. Hồ Chí Minh", "Nam", 20_000),
    _    => new(code, $"Tỉnh {code}", "Khác", 30_000),
};

var lines = Enumerable.Range(0, 2_000_000)
    .Select(i => new OrderLine(i, 300 + i % 3000, ShippingZones.Get(i % 2 == 0 ? "01" : "79", Load)))
    .ToList();

Console.WriteLine(ShippingZones.Count);                                    // 2
Console.WriteLine(ReferenceEquals(lines[0].Zone, lines[2].Zone));          // True
```

**Java**

```java
public record ShippingZone(String provinceCode, String provinceName, String region, BigDecimal baseFee) {
    public BigDecimal feeFor(int weightGram) {
        return baseFee.add(BigDecimal.valueOf(Math.max(0, weightGram - 500) / 500 * 5_000L));
    }
}

public final class ShippingZones {
    private static final ConcurrentMap<String, ShippingZone> CACHE = new ConcurrentHashMap<>();
    private ShippingZones() {}

    public static ShippingZone get(String code, Function<String, ShippingZone> load) {
        return CACHE.computeIfAbsent(code, load);
    }

    public static int count() { return CACHE.size(); }
}

public record OrderLine(long orderId, int weightGram, ShippingZone zone) {
    public BigDecimal shippingFee() { return zone.feeFor(weightGram); }
}
```

Bộ nhớ tiết kiệm bao nhiêu? Một `ShippingZone` gồm header object + 3 tham chiếu string + một `decimal`, cộng các string bên trong, cỡ **150–250 byte**. Hai triệu bản sao là vài trăm MB; dùng chung thì chỉ còn mỗi dòng **một tham chiếu 8 byte**. Con số chính xác phụ thuộc runtime, nên **đo bằng công cụ** (`dotnet-counters`, `dotnet-gcdump`, JFR, VisualVM) thay vì đoán.

### Các biến thể

**1. Tập flyweight cố định, biết trước: nạp sẵn và đóng băng.** Không cần nạp lười hay `ConcurrentDictionary`:

**C#**

```csharp
public sealed class ProvinceCatalog
{
    private readonly FrozenDictionary<string, ShippingZone> _zones;
    public ProvinceCatalog(IEnumerable<ShippingZone> zones) => _zones = zones.ToFrozenDictionary(z => z.ProvinceCode);
    public ShippingZone Get(string code) =>
        _zones.TryGetValue(code, out var z) ? z : throw new KeyNotFoundException($"Mã tỉnh {code}");
}
```

**Java**

```java
public final class ProvinceCatalog {
    private final Map<String, ShippingZone> zones;
    public ProvinceCatalog(Collection<ShippingZone> all) {
        this.zones = all.stream().collect(Collectors.toUnmodifiableMap(ShippingZone::provinceCode, z -> z));
    }
    public ShippingZone get(String code) {
        var z = zones.get(code);
        if (z == null) throw new NoSuchElementException("Mã tỉnh " + code);
        return z;
    }
}
```

`FrozenDictionary` (.NET 8+) tối ưu cho đọc nhiều, tạo một lần. `Map.copyOf` / `toUnmodifiableMap` của Java cho map bất biến.

**2. `enum` là Flyweight do ngôn ngữ cung cấp.** Mỗi hằng enum là **một** instance duy nhất dùng chung. Java enum còn mang được field và method:

```java
public enum Region {
    NORTH("Bắc", 22_000), CENTRAL("Trung", 25_000), SOUTH("Nam", 20_000);
    private final String label; private final int baseFee;
    Region(String label, int baseFee) { this.label = label; this.baseFee = baseFee; }
    public int baseFee() { return baseFee; }
}
```

Bên C#, enum chỉ là số nguyên, không mang dữ liệu; tương đương là class với các instance `static readonly`:

```csharp
public sealed class Region
{
    public static readonly Region North   = new("Bắc", 22_000);
    public static readonly Region Central = new("Trung", 25_000);
    public static readonly Region South   = new("Nam", 20_000);

    public string Label { get; }
    public decimal BaseFee { get; }
    private Region(string label, decimal baseFee) => (Label, BaseFee) = (label, baseFee);
}
```

**3. Interning chuỗi:** khi đọc từ file/CSV, cùng một chuỗi `"TP. Hồ Chí Minh"` xuất hiện triệu lần dưới dạng **các object string khác nhau**. Gom về một instance:

```csharp
var pool = new Dictionary<string, string>();
string Intern(string s) => pool.TryGetValue(s, out var existing) ? existing : pool[s] = s;
```

`string.Intern` (C#) / `String.intern()` (Java) cũng làm việc này nhưng dùng pool **toàn cục không bao giờ được thu hồi**; với dữ liệu nhập từ ngoài, dùng pool cục bộ như trên an toàn hơn.

---

## 🛒 Áp dụng vào dự án

### Code "trước": mùi code

**C#**

```csharp
public async IAsyncEnumerable<ReconcileLine> LoadAsync([EnumeratorCancellation] CancellationToken ct)
{
    await foreach (var row in db.OrderLines.AsNoTracking().Select(x => new
        {
            x.OrderId, x.WeightGram,
            x.Address.Province.Code, x.Address.Province.Name, x.Address.Province.Region, x.Address.Province.BaseFee
        }).AsAsyncEnumerable().WithCancellation(ct))
    {
        // Mỗi dòng tạo một ShippingZone mới, dù chỉ có vài chục giá trị khác nhau
        var zone = new ShippingZone(row.Code, row.Name, row.Region, row.BaseFee);
        yield return new ReconcileLine(row.OrderId, row.WeightGram, zone);
    }
}

var all = await LoadAsync(ct).ToListAsync(ct);   // 2 triệu dòng × 2 triệu ShippingZone
```

**Java**

```java
var lines = jdbc.query("""
        SELECT ol.order_id, ol.weight_gram, p.code, p.name, p.region, p.base_fee
        FROM order_lines ol JOIN addresses a ON ... JOIN provinces p ON ...
        """,
        (rs, i) -> new ReconcileLine(rs.getLong(1), rs.getInt(2),
                new ShippingZone(rs.getString(3), rs.getString(4), rs.getString(5), rs.getBigDecimal(6))));
```

Mùi code:
- Dữ liệu tham chiếu **lặp lại** (tỉnh, vùng, bảng phí) bị nhân bản theo số dòng.
- Kéo tên tỉnh, vùng, phí từ DB cho **mỗi dòng** thay vì chỉ mã tỉnh: tốn băng thông DB lẫn bộ nhớ.
- So sánh hai zone phải dùng so sánh giá trị, không thể so tham chiếu nhanh.

### Refactor bằng pattern

Chỉ lấy **mã tỉnh** cho mỗi dòng; phần còn lại lấy từ catalog dùng chung, nạp một lần.

**C#**

```csharp
public sealed class ReconcileLoader(BookstoreDb db, ProvinceCatalog provinces)
{
    public async IAsyncEnumerable<ReconcileLine> LoadAsync([EnumeratorCancellation] CancellationToken ct)
    {
        await foreach (var row in db.OrderLines.AsNoTracking()
                           .Select(x => new { x.OrderId, x.WeightGram, ProvinceCode = x.Address.ProvinceCode })
                           .AsAsyncEnumerable().WithCancellation(ct))
        {
            yield return new ReconcileLine(row.OrderId, row.WeightGram, provinces.Get(row.ProvinceCode));
        }
    }
}

// ProvinceCatalog: singleton, nạp lúc khởi động
builder.Services.AddSingleton(sp =>
{
    using var scope = sp.CreateScope();
    var db = scope.ServiceProvider.GetRequiredService<BookstoreDb>();
    var zones = db.Provinces.AsNoTracking()
        .Select(p => new ShippingZone(p.Code, p.Name, p.Region, p.BaseFee)).ToList();
    return new ProvinceCatalog(zones);
});
```

**Java**

```java
@Configuration
public class ProvinceCatalogConfig {
    @Bean
    ProvinceCatalog provinceCatalog(JdbcClient jdbc) {
        var zones = jdbc.sql("SELECT code, name, region, base_fee FROM provinces")
                .query((rs, i) -> new ShippingZone(rs.getString(1), rs.getString(2), rs.getString(3), rs.getBigDecimal(4)))
                .list();
        return new ProvinceCatalog(zones);
    }
}

@Service
public class ReconcileLoader {
    private final JdbcClient jdbc;
    private final ProvinceCatalog provinces;
    // constructor...

    public Stream<ReconcileLine> load() {
        return jdbc.sql("SELECT order_id, weight_gram, province_code FROM order_lines")
                .query((rs, i) -> new ReconcileLine(rs.getLong(1), rs.getInt(2), provinces.get(rs.getString(3))))
                .stream();                                   // nhớ đóng stream (try-with-resources)
    }
}
```

Ngoài tiết kiệm bộ nhớ, câu SQL cũng nhẹ hơn (bỏ `JOIN provinces`), và catalog dùng được ở nơi khác (tính phí giỏ hàng, validate địa chỉ).

### Phiên bản Spring Boot & ASP.NET Core

Trong ứng dụng có DI, "Flyweight factory" thường là một **singleton** chứa dữ liệu tham chiếu bất biến. Điều cần thiết kế cẩn thận là **làm mới** khi dữ liệu nguồn đổi: danh sách tỉnh/thành có thể thay đổi (ví dụ đợt sắp xếp lại đơn vị hành chính năm 2025), bảng phí đổi theo hợp đồng với nhà vận chuyển.

Cách an toàn: catalog giữ một **tham chiếu tới bảng bất biến**, và làm mới bằng cách **thay nguyên bảng**:

```csharp
public sealed class ProvinceCatalog
{
    private volatile FrozenDictionary<string, ShippingZone> _zones = FrozenDictionary<string, ShippingZone>.Empty;

    public ShippingZone Get(string code) => _zones[code];

    public void Replace(IEnumerable<ShippingZone> zones) =>
        _zones = zones.ToFrozenDictionary(z => z.ProvinceCode);   // reader cũ vẫn đọc bảng cũ, không khóa
}
```

```java
public final class ProvinceCatalog {
    private volatile Map<String, ShippingZone> zones = Map.of();

    public ShippingZone get(String code) { return zones.get(code); }

    public void replace(Collection<ShippingZone> all) {
        zones = all.stream().collect(Collectors.toUnmodifiableMap(ShippingZone::provinceCode, z -> z));
    }
}
```

Gọi `Replace` từ một `BackgroundService` / `@Scheduled` định kỳ, hoặc khi nhận sự kiện "bảng phí đã đổi". Các dòng đã giữ flyweight cũ vẫn đúng với dữ liệu tại thời điểm nạp, điều thường mong muốn với job đối soát.

> ☕ **So với Java:** `enum` của Java mang được dữ liệu và method, nên là Flyweight tự nhiên cho tập giá trị cố định. Enum C# chỉ là số; muốn mang dữ liệu thì dùng class với các field `static readonly` (như `Region` ở trên), hoặc thư viện "smart enum". Ngược lại, C# có `struct` / `record struct`: một `OrderLine` kiểu struct nằm **trong** mảng, không có header object riêng, nên phần extrinsic cũng tiết kiệm bộ nhớ. Java chưa có value type trong bản phát hành chính thức (Project Valhalla vẫn đang phát triển).

---

## 🔍 Gặp ở đâu trong JDK/Spring & .NET

| Nền tảng | Ví dụ | Ghi chú |
|---|---|---|
| JDK | `Integer.valueOf(i)` cache giá trị **-128..127** (tương tự `Short`, `Byte`, `Character`, `Long`) | Lý do `Integer a = 127, b = 127; a == b` là `true` nhưng với `128` là `false` |
| JDK | `Boolean.valueOf`, `BigDecimal.ZERO/ONE/TEN`, enum | Instance dùng chung |
| JDK | String literal pool, `String.intern()` | Mọi literal `"abc"` giống nhau là một object |
| .NET | String literal được intern tự động, `string.Intern` | |
| .NET | `Task.CompletedTask`, `Array.Empty<T>()`, `ImmutableArray<T>.Empty` | Một instance cho "rỗng" |
| .NET | `StringComparer.Ordinal`, `EqualityComparer<T>.Default` | Instance dùng chung, không trạng thái |
| .NET | `System.Text.Json` cache metadata theo kiểu trong `JsonSerializerOptions` | Lý do nên dùng lại cùng một `JsonSerializerOptions` |

---

## ⚖️ Khi nào dùng / Khi nào KHÔNG dùng

**Dùng khi:**
- Có **rất nhiều** object (hàng trăm nghìn trở lên) và phần lớn dữ liệu của chúng **lặp lại** với số giá trị khác nhau nhỏ.
- Phần lặp lại tách được thành object **bất biến**.
- **Đã đo** và thấy bộ nhớ/GC là vấn đề thật.
- Dữ liệu tham chiếu (tỉnh/thành, tiền tệ, đơn vị, mã lỗi) dùng chung toàn ứng dụng: đây là dạng hay gặp nhất, ngay cả khi số lượng object không lớn.

**KHÔNG dùng khi:**
- Số object nhỏ: tối ưu không đo được, thêm độ phức tạp.
- Phần "dùng chung" phải **thay đổi được** theo từng ngữ cảnh: chia sẻ object có thể thay đổi là nguồn bug nguy hiểm.
- Có thể giải quyết bằng cách **không nạp hết vào bộ nhớ**: stream/phân trang dữ liệu, tổng hợp trong DB (`GROUP BY`) thường hiệu quả hơn nhiều.
- Định dùng `string.Intern` / `String.intern()` cho dữ liệu người dùng nhập: pool toàn cục không thu hồi, có thể rò rỉ bộ nhớ.

---

## 🔄 So sánh với pattern dễ nhầm

| | Flyweight | Singleton ([bài 1](01-singleton.md)) | Cache |
|---|---|---|---|
| Số instance | **Nhiều**, mỗi khóa một instance | **Một** | Nhiều, theo khóa |
| Mục đích | Tiết kiệm bộ nhớ bằng chia sẻ | Một điểm truy cập duy nhất | Tránh tính/truy vấn lại |
| Bất biến | Bắt buộc | Không bắt buộc | Nên |
| Bị loại bỏ | Thường không | Không | Có (TTL, LRU) |

- **Prototype** ([bài 5](05-prototype.md)) ngược hướng: **sao chép** để mỗi nơi có bản riêng; Flyweight **chia sẻ** để mọi nơi dùng chung.
- **Composite** ([bài 8](08-composite.md)): các nút lá giống nhau trong cây lớn có thể là flyweight.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Vì sao sai | Cách đúng |
|---|---|---|
| Flyweight có setter / field thay đổi được | Một chỗ sửa, mọi chỗ khác bị ảnh hưởng | record / `final`, collection bất biến |
| So sánh `Integer` bằng `==` | Đúng với -128..127 (nhờ cache), sai với số lớn hơn | `equals()` hoặc so sánh kiểu nguyên thủy |
| Dựa vào `ReferenceEquals` / `==` để so flyweight | Flyweight tạo ngoài factory sẽ so sai | Vẫn cài so sánh giá trị (`record` có sẵn) |
| Factory dùng `Dictionary` thường trong môi trường đa luồng | Hỏng cấu trúc dữ liệu | `ConcurrentDictionary` / `ConcurrentHashMap`, hoặc nạp sẵn và đóng băng |
| Factory không giới hạn, khóa từ dữ liệu người dùng | Rò rỉ bộ nhớ (mỗi khóa lạ một object sống mãi) | Tập khóa cố định, hoặc dùng cache có giới hạn |
| Tối ưu khi chưa đo | Code phức tạp hơn mà không lợi gì | Đo bằng profiler trước và sau |

---

## 💼 Câu hỏi phỏng vấn

**1. Intrinsic state và extrinsic state là gì?**
<details><summary>Đáp án</summary>

Intrinsic là phần dữ liệu không phụ thuộc ngữ cảnh, giống nhau giữa nhiều object, nên được lưu trong flyweight dùng chung (tên tỉnh, phí nền). Extrinsic là phần phụ thuộc ngữ cảnh (cân nặng, đơn hàng nào), được lưu ở object ngữ cảnh hoặc truyền vào method của flyweight khi gọi.
</details>

**2. Vì sao flyweight phải bất biến?**
<details><summary>Đáp án</summary>

Vì một instance được nhiều nơi dùng chung. Nếu một nơi sửa nó, mọi nơi khác cũng thấy thay đổi, gây bug rất khó lần ra, và còn có race condition khi nhiều thread cùng đọc/ghi.
</details>

**3. Vì sao `Integer a = 127, b = 127; a == b` là `true` nhưng với 128 thì `false`?**
<details><summary>Đáp án</summary>

Autoboxing gọi `Integer.valueOf`, hàm này trả instance cache sẵn cho giá trị từ -128 đến 127 (Flyweight). Với 128, mỗi lần boxing tạo object mới, nên `==` so tham chiếu ra `false`. Luôn so sánh `Integer` bằng `equals()`.
</details>

**4. Flyweight khác cache thế nào?**
<details><summary>Đáp án</summary>

Cả hai đều trả object có sẵn theo khóa. Flyweight nhằm tiết kiệm bộ nhớ bằng cách chia sẻ object bất biến, thường không bị loại bỏ và tập khóa nhỏ, cố định. Cache nhằm tránh tính toán/truy vấn lại, có chính sách hết hạn/loại bỏ (TTL, LRU), và giá trị có thể cũ đi.
</details>

**5. Trước khi áp dụng Flyweight cho job xử lý hàng triệu dòng, nên cân nhắc gì?**
<details><summary>Đáp án</summary>

Đo trước bằng profiler. Cân nhắc giải pháp đơn giản hơn: stream thay vì nạp hết vào bộ nhớ, chỉ lấy cột cần thiết, tổng hợp ngay trong DB. Nếu vẫn cần, tách dữ liệu tham chiếu lặp lại thành object bất biến dùng chung qua một catalog/factory thread-safe.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Chạy ví dụ tối giản với và không có `ShippingZones.Get` (tạo `new ShippingZone` mỗi dòng). Đo bộ nhớ bằng `GC.GetTotalMemory(true)` (C#) / `Runtime.totalMemory() - freeMemory()` sau `System.gc()` (Java). Ghi lại chênh lệch.
2. Viết chương trình Java chứng minh bẫy `Integer` `==` với 127 và 128.

**Trung bình**
3. Đọc file CSV 1 triệu dòng có cột "tên tỉnh" và "tên nhà xuất bản". Dùng pool chuỗi cục bộ để gom các chuỗi trùng, đo bộ nhớ trước/sau bằng `dotnet-gcdump` hoặc JFR.
4. Cài `ProvinceCatalog` có `Replace()` được gọi định kỳ bởi `BackgroundService` / `@Scheduled`, và viết test chứng minh reader đang chạy không bị lỗi khi bảng được thay.

**Nâng cao**
5. Bên C#, đổi `OrderLine` từ `record` (class) sang `readonly record struct` và đo lại bộ nhớ cho 2 triệu dòng trong `List<OrderLine>`. Giải thích vì sao khác biệt (header object, tham chiếu).

---

## 🔗 Tài liệu tham khảo

- Gamma, Helm, Johnson, Vlissides: *Design Patterns* (1994), chương Flyweight
- [Refactoring.Guru: Flyweight](https://refactoring.guru/design-patterns/flyweight)
- [Microsoft Learn: `FrozenDictionary`](https://learn.microsoft.com/dotnet/api/system.collections.frozen.frozendictionary-2)
- [Microsoft Learn: `string.Intern`](https://learn.microsoft.com/dotnet/api/system.string.intern)
- [Java SE API: `Integer.valueOf(int)`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Integer.html#valueOf(int))
- [Microsoft Learn: dotnet-gcdump](https://learn.microsoft.com/dotnet/core/diagnostics/dotnet-gcdump)
- Liên quan trong repo: [Singleton](01-singleton.md) · [C# bài 14: Hiệu năng & Bộ nhớ](../07-csharp-core/14-performance-memory.md) · [Java bài 3: Array](../01-java-core/03-array.md)
