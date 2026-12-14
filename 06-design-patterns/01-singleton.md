# Bài 1: Singleton

> Chuyên đề: Design Pattern · [← Bài trước](ROADMAP.md) · [Roadmap](ROADMAP.md) · [Bài sau →](02-factory-method.md)

> **Bối cảnh:** Trang chủ bookstore hiển thị menu thể loại sách. Mỗi request lại `SELECT * FROM categories` dù bảng này cả tháng mới đổi một lần. Một bạn trong team viết class `CategoryCache` có `static Instance` để nạp một lần rồi dùng chung, kèm `AppConfig.Instance` đọc cấu hình phí ship. Chạy ổn được vài tuần, rồi bắt đầu lỗi lạ: unit test chạy riêng thì xanh, chạy cả bộ thì đỏ; dưới tải cao thỉnh thoảng cache bị nạp hai lần; muốn test phí ship với cấu hình khác thì không có cách nào thay `AppConfig`. Bài này giải thích Singleton đúng nghĩa, cài nó cho đúng, và quan trọng hơn: vì sao trong backend hiện đại ta gần như luôn **để DI container quản lý "một instance"** thay vì tự viết Singleton.

## 🎯 Mục tiêu

- Phát biểu được ý định của Singleton: **một instance duy nhất** + **một điểm truy cập toàn cục**, và hiểu vì sao hai ý này nên tách nhau.
- Cài Singleton thread-safe đúng cách trong C# (`Lazy<T>`, `static readonly`) và Java (holder idiom, `enum`, double-checked locking với `volatile`).
- Nhận ra mùi code của Singleton tự viết: dependency ẩn, trạng thái toàn cục khó test.
- Dùng **singleton lifetime** của DI container (`AddSingleton`, bean scope mặc định của Spring) thay cho Singleton tự viết, và tránh lỗi **captive dependency**.

## 🧰 Chuẩn bị

- OOP cơ bản: constructor `private`, `static`, class lồng nhau ([Java bài 2](../01-java-core/02-oop.md)).
- Đã biết DI là gì: [ASP.NET Core bài 2: Dependency Injection](../08-aspnet-core/02-dependency-injection.md), [Spring Core](../02-spring-boot/01-spring-core.md) (bean scope).
- Nên đọc [SOLID](../07-csharp-core/03b-solid.md), đặc biệt phần DIP: Singleton tự viết thường là nguồn vi phạm DIP số một.

---

## 📚 Lý thuyết

### Vấn đề & ý tưởng

Có những đối tượng mà cả ứng dụng chỉ nên có **một**:

- Cache dữ liệu tham chiếu (thể loại sách, tỉnh/thành) nạp một lần, dùng chung.
- Connection pool, `HttpClient` dùng chung (tạo mới liên tục gây cạn socket).
- Bộ sinh ID tuần tự trong process, bộ đếm metrics.

Nếu mỗi nơi tự `new`, ta có nhiều bản sao: tốn bộ nhớ, nạp lại dữ liệu, và tệ nhất là **trạng thái không nhất quán** (cache A đã cập nhật, cache B chưa).

GoF định nghĩa Singleton gồm **hai** cam kết:

1. **Chỉ có một instance** của class (constructor `private`, class tự kiểm soát việc tạo).
2. **Một điểm truy cập toàn cục** tới instance đó (`Instance` / `getInstance()`).

Cam kết (1) thường hữu ích. Cam kết (2) mới là thứ gây hại: bất kỳ dòng code nào cũng gọi được `X.Instance`, nên dependency bị **ẩn** khỏi constructor, không thay được trong test, và class vi phạm SRP vì vừa làm nghiệp vụ vừa tự quản lý vòng đời của chính nó. DI container giải quyết bằng cách **giữ (1), bỏ (2)**: container đảm bảo chỉ tạo một instance, còn ai cần thì khai báo trong constructor.

### Cấu trúc

```mermaid
classDiagram
    class Singleton {
        -static instance: Singleton
        -Singleton()
        +static Instance: Singleton
        +BusinessMethod()
    }
    Client --> Singleton : Singleton.Instance
    Singleton --> Singleton : giữ instance duy nhất
```

| Thành phần | Vai trò |
|---|---|
| `private` constructor | Ngăn code bên ngoài `new` |
| Field `static` giữ instance | Nơi lưu instance duy nhất (trong phạm vi một process / class loader) |
| `Instance` / `getInstance()` | Điểm truy cập, tạo instance lần đầu (lazy) hoặc trả instance đã tạo sẵn (eager) |
| Client | Gọi thẳng `Singleton.Instance`, đây chính là chỗ phát sinh coupling |

### Ví dụ tối giản

Cache thể loại sách, nạp một lần, đọc nhiều lần từ nhiều thread.

**C#**

```csharp
using System.Collections.Concurrent;

public record Category(int Id, string Name);

public sealed class CategoryCache
{
    // Lazy<T> mặc định dùng LazyThreadSafetyMode.ExecutionAndPublication:
    // factory chỉ chạy đúng MỘT lần dù nhiều thread gọi .Value cùng lúc.
    private static readonly Lazy<CategoryCache> _instance = new(() => new CategoryCache());

    public static CategoryCache Instance => _instance.Value;

    private readonly ConcurrentDictionary<int, Category> _byId = new();

    private CategoryCache()                      // private: không ai new được từ ngoài
    {
        Console.WriteLine("Loading categories..."); // in ra đúng một lần
        foreach (var c in LoadFromDatabase()) _byId[c.Id] = c;
    }

    public Category? Find(int id) => _byId.TryGetValue(id, out var c) ? c : null;

    private static IEnumerable<Category> LoadFromDatabase() =>
        [new(1, "Văn học"), new(2, "Kinh tế"), new(3, "Thiếu nhi")];
}

// Sử dụng
var tasks = Enumerable.Range(0, 8).Select(_ => Task.Run(() => CategoryCache.Instance)).ToArray();
var all = await Task.WhenAll(tasks);
Console.WriteLine(all.All(x => ReferenceEquals(x, all[0])));  // True
Console.WriteLine(CategoryCache.Instance.Find(2)?.Name);       // Kinh tế
```

**Java**

```java
import java.util.List;
import java.util.Map;
import java.util.Optional;
import java.util.concurrent.ConcurrentHashMap;

record Category(int id, String name) {}

public final class CategoryCache {
    private final Map<Integer, Category> byId = new ConcurrentHashMap<>();

    private CategoryCache() {
        System.out.println("Loading categories...");
        for (Category c : loadFromDatabase()) byId.put(c.id(), c);
    }

    // Holder idiom (Initialization-on-demand holder): JVM chỉ khởi tạo class Holder
    // khi getInstance() được gọi lần đầu, và việc khởi tạo class được JVM đảm bảo thread-safe.
    private static final class Holder {
        static final CategoryCache INSTANCE = new CategoryCache();
    }

    public static CategoryCache getInstance() { return Holder.INSTANCE; }

    public Optional<Category> find(int id) { return Optional.ofNullable(byId.get(id)); }

    private static List<Category> loadFromDatabase() {
        return List.of(new Category(1, "Văn học"), new Category(2, "Kinh tế"), new Category(3, "Thiếu nhi"));
    }
}

// Sử dụng
// CategoryCache a = CategoryCache.getInstance(), b = CategoryCache.getInstance();
// System.out.println(a == b);                                       // true
// System.out.println(a.find(2).map(Category::name).orElse("?"));    // Kinh tế
```

Cả hai cách đều **lazy** (chỉ tạo khi dùng lần đầu) và **thread-safe** mà không cần tự viết `lock`/`synchronized`: C# nhờ `Lazy<T>`, Java nhờ quy tắc khởi tạo class của JVM.

### Các biến thể

**1. Eager: khởi tạo ngay khi class được nạp**

**C#**

```csharp
public sealed class IdGenerator
{
    public static readonly IdGenerator Instance = new();   // static initializer: CLR đảm bảo chạy một lần, thread-safe
    private long _seq;
    private IdGenerator() { }
    public long Next() => Interlocked.Increment(ref _seq);
}
```

**Java**

```java
public final class IdGenerator {
    public static final IdGenerator INSTANCE = new IdGenerator();
    private final AtomicLong seq = new AtomicLong();
    private IdGenerator() {}
    public long next() { return seq.incrementAndGet(); }
}
```

Đơn giản nhất và đủ dùng khi việc khởi tạo rẻ. Nhược điểm: nếu constructor ném exception, class rơi vào trạng thái hỏng (`TypeInitializationException` bên .NET, `ExceptionInInitializerError` rồi `NoClassDefFoundError` bên Java) và **không thử lại được** đến khi restart process.

**2. Java `enum` singleton (Joshua Bloch, *Effective Java*)**

```java
public enum OrderNumberGenerator {
    INSTANCE;

    private final AtomicLong seq = new AtomicLong(100_000);

    public String next() { return "BK" + seq.incrementAndGet(); }
}

// OrderNumberGenerator.INSTANCE.next();   // "BK100001"
```

`enum` chống được hai cách "phá" Singleton của Java: **reflection** (không gọi được constructor của enum qua `setAccessible`) và **serialization** (deserialize trả về đúng hằng số đã có, không tạo object mới). C# không có tương đương, và cũng ít cần vì `BinaryFormatter` đã bị loại bỏ.

**3. Double-checked locking (DCL)**

Gặp nhiều trong code cũ và trong phỏng vấn. Chỉ đúng khi field là `volatile`:

**C#**

```csharp
public sealed class LegacyConfig
{
    private static volatile LegacyConfig? _instance;
    private static readonly object _lock = new();
    private LegacyConfig() { }

    public static LegacyConfig Instance
    {
        get
        {
            if (_instance is null)                 // check 1: không lock, nhanh
            {
                lock (_lock)
                {
                    _instance ??= new LegacyConfig(); // check 2: trong lock
                }
            }
            return _instance;
        }
    }
}
```

**Java**

```java
public final class LegacyConfig {
    private static volatile LegacyConfig instance;   // thiếu volatile = bug
    private LegacyConfig() {}

    public static LegacyConfig getInstance() {
        LegacyConfig local = instance;
        if (local == null) {
            synchronized (LegacyConfig.class) {
                local = instance;
                if (local == null) instance = local = new LegacyConfig();
            }
        }
        return local;
    }
}
```

Thiếu `volatile`, thread B có thể thấy `instance != null` trong khi constructor của thread A **chưa ghi xong** các field (do CPU/JIT sắp xếp lại lệnh), và dùng một object dở dang. Trong code mới: **đừng viết DCL**, dùng `Lazy<T>` hoặc holder idiom.

**4. Singleton theo container (khuyến nghị cho backend)**

Class là class bình thường, constructor `public`, không có `Instance`. Container đảm bảo "một instance" trong phạm vi container đó. Xem phần [Phiên bản Spring Boot & ASP.NET Core](#phiên-bản-spring-boot--aspnet-core).

| Biến thể | Lazy | Thread-safe | Test được | Dùng khi |
|---|---|---|---|---|
| Eager `static readonly` / `static final` | Không | Có | Kém | Khởi tạo rẻ, không I/O, không cấu hình |
| `Lazy<T>` / holder idiom | Có | Có | Kém | Khởi tạo đắt, vẫn cần Singleton cổ điển (thư viện, tool) |
| Java `enum` | Không | Có | Kém | Cần chống reflection/serialization |
| Double-checked locking | Có | Chỉ khi `volatile` | Kém | Không dùng cho code mới |
| DI singleton lifetime | Có (tạo khi resolve lần đầu) | Container lo việc tạo | **Tốt** | Gần như mọi trường hợp trong ứng dụng backend |

> ☕ **So với Java:** C# không cần holder idiom vì có sẵn `Lazy<T>`. Ngược lại, field `static readonly` C# khởi tạo **khi nào** phụ thuộc vào cờ `beforefieldinit`: nếu class không có static constructor, runtime được phép khởi tạo sớm hơn lần truy cập đầu. Muốn chắc chắn lazy thì dùng `Lazy<T>`, đừng dựa vào chi tiết này.

---

## 🛒 Áp dụng vào dự án

### Code "trước": mùi code

Phiên bản "tự viết" trong bookstore:

**C#**

```csharp
public sealed class AppConfig
{
    private static AppConfig? _instance;
    public static AppConfig Instance => _instance ??= new AppConfig();   // ❌ không thread-safe

    public Dictionary<string, string> Values { get; } = new();          // ❌ trạng thái toàn cục, sửa được

    private AppConfig()
    {
        // giả lập đọc appsettings.json bằng tay
        Values["Shipping:BaseFee"] = "20000";
        Values["Shipping:PerKg"] = "5000";
    }
}

public class ShippingService
{
    public decimal CalculateFee(decimal weightKg)
    {
        // ❌ dependency ẩn: nhìn constructor không biết class này cần cấu hình
        var baseFee = decimal.Parse(AppConfig.Instance.Values["Shipping:BaseFee"]);
        var perKg   = decimal.Parse(AppConfig.Instance.Values["Shipping:PerKg"]);
        return baseFee + perKg * weightKg;
    }
}
```

**Java**

```java
public final class AppConfig {
    private static AppConfig instance;
    public static AppConfig getInstance() {                 // ❌ race condition khi gọi lần đầu
        if (instance == null) instance = new AppConfig();
        return instance;
    }

    private final Map<String, String> values = new HashMap<>();   // ❌ HashMap không thread-safe
    public Map<String, String> values() { return values; }        // ❌ ai cũng sửa được

    private AppConfig() {
        values.put("shipping.base-fee", "20000");
        values.put("shipping.per-kg", "5000");
    }
}

public class ShippingService {
    public BigDecimal calculateFee(BigDecimal weightKg) {
        var cfg = AppConfig.getInstance().values();           // ❌ dependency ẩn
        return new BigDecimal(cfg.get("shipping.base-fee"))
            .add(new BigDecimal(cfg.get("shipping.per-kg")).multiply(weightKg));
    }
}
```

Các mùi:

| Mùi | Hậu quả thực tế |
|---|---|
| **Dependency ẩn** | Constructor `ShippingService()` không nói gì về cấu hình; người đọc phải lục từng dòng |
| **Không thay được trong test** | Muốn test phí ship với `PerKg = 0`? Phải sửa `AppConfig.Instance.Values[...]` rồi nhớ trả lại |
| **Trạng thái rò giữa các test** | Test A sửa `Values`, test B (chạy sau, cùng process) nhận giá trị bị sửa → test "chạy riêng xanh, chạy chung đỏ" |
| **Lazy không thread-safe** | Hai request đầu tiên đến cùng lúc có thể tạo hai `AppConfig` |
| **Vi phạm SRP + DIP** | Class vừa giữ cấu hình vừa tự quản vòng đời; nghiệp vụ phụ thuộc vào một class cụ thể toàn cục |

### Refactor bằng pattern

Ý tưởng: giữ "một instance", bỏ "truy cập toàn cục". Cấu hình trở thành một object bất biến **được truyền vào**.

**C#**

```csharp
public sealed record ShippingOptions
{
    public decimal BaseFee { get; init; }
    public decimal PerKg { get; init; }
}

public sealed class ShippingService(ShippingOptions options)
{
    public decimal CalculateFee(decimal weightKg) => options.BaseFee + options.PerKg * weightKg;
}

// Composition root (Main/Program.cs) tạo MỘT instance và chia sẻ:
var options  = new ShippingOptions { BaseFee = 20_000m, PerKg = 5_000m };
var shipping = new ShippingService(options);
Console.WriteLine(shipping.CalculateFee(2m));       // 30000

// Test: không cần "reset" gì cả
var freeShip = new ShippingService(new ShippingOptions { BaseFee = 0, PerKg = 0 });
Console.WriteLine(freeShip.CalculateFee(10m));      // 0
```

**Java**

```java
public record ShippingOptions(BigDecimal baseFee, BigDecimal perKg) {}

public final class ShippingService {
    private final ShippingOptions options;

    public ShippingService(ShippingOptions options) { this.options = options; }

    public BigDecimal calculateFee(BigDecimal weightKg) {
        return options.baseFee().add(options.perKg().multiply(weightKg));
    }
}

// var shipping = new ShippingService(new ShippingOptions(new BigDecimal("20000"), new BigDecimal("5000")));
// shipping.calculateFee(new BigDecimal("2"));   // 30000
```

Không còn chữ "Singleton" nào trong code nghiệp vụ. "Chỉ có một `ShippingOptions`" là **quyết định của composition root**, không phải thuộc tính cứng của class.

### Phiên bản Spring Boot & ASP.NET Core

**ASP.NET Core: cấu hình qua Options, cache qua `AddSingleton`**

```csharp
// Program.cs
builder.Services.Configure<ShippingOptions>(builder.Configuration.GetSection("Shipping"));
builder.Services.AddScoped<ShippingService>();
builder.Services.AddSingleton<ICategoryCache, CategoryCache>();   // một instance cho cả app

// ShippingService nhận IOptions<T> (IOptions<T> bản thân là singleton)
public sealed class ShippingService(IOptions<ShippingOptions> options)
{
    private readonly ShippingOptions _opt = options.Value;
    public decimal CalculateFee(decimal weightKg) => _opt.BaseFee + _opt.PerKg * weightKg;
}

public interface ICategoryCache { Task<Category?> FindAsync(int id, CancellationToken ct); }
```

**Spring Boot: mọi bean mặc định là singleton**

```java
@ConfigurationProperties(prefix = "shipping")
public record ShippingProperties(BigDecimal baseFee, BigDecimal perKg) {}

@Service
public class ShippingService {                       // scope mặc định: singleton
    private final ShippingProperties props;

    public ShippingService(ShippingProperties props) { this.props = props; }

    public BigDecimal calculateFee(BigDecimal weightKg) {
        return props.baseFee().add(props.perKg().multiply(weightKg));
    }
}

@SpringBootApplication
@ConfigurationPropertiesScan                         // đăng ký các @ConfigurationProperties record
public class BookstoreApplication { /* main(...) */ }
```

> ☕ **So với Spring:** trong Spring, `@Component`/`@Service` **mặc định đã là singleton** (theo từng `ApplicationContext`), nên rất nhiều service Spring là singleton mà người viết không để ý. ASP.NET Core bắt bạn chọn lifetime rõ ràng: `AddSingleton`, `AddScoped` (một instance mỗi request), `AddTransient` (mỗi lần resolve). Service stateless thì chọn gì cũng chạy, nhưng hiểu lifetime là điều kiện để tránh lỗi dưới đây.

**Bẫy lớn nhất: captive dependency**

Singleton sống suốt đời ứng dụng. Nếu nó giữ một dependency có vòng đời **ngắn hơn** (scoped), dependency đó bị "giam" lại và dùng chung cho mọi request:

```csharp
builder.Services.AddDbContext<BookstoreDb>(...);            // DbContext: Scoped
builder.Services.AddSingleton<ICategoryCache, CategoryCache>();

public sealed class CategoryCache(BookstoreDb db) : ICategoryCache   // ❌ captive dependency
{
    // db sống mãi; DbContext không thread-safe → lỗi khi hai request dùng cùng lúc
    public Task<Category?> FindAsync(int id, CancellationToken ct) => db.Categories.FindAsync([id], ct).AsTask();
}
```

Trong môi trường Development, host mặc định bật `ValidateScopes`, nên app ném `InvalidOperationException` ("Cannot consume scoped service ... from singleton ...") ngay khi resolve. Production thì không kiểm tra, lỗi chỉ lộ ra dưới tải. Cách đúng: singleton tự tạo scope khi cần dùng dịch vụ scoped:

```csharp
public sealed class CategoryCache(IServiceScopeFactory scopes) : ICategoryCache
{
    private volatile IReadOnlyDictionary<int, Category>? _byId;

    public async Task<Category?> FindAsync(int id, CancellationToken ct)
    {
        // Hai request đầu có thể cùng nạp: chấp nhận được vì nạp là idempotent và rẻ.
        var map = _byId ??= await LoadAsync(ct);
        return map.GetValueOrDefault(id);
    }

    private async Task<IReadOnlyDictionary<int, Category>> LoadAsync(CancellationToken ct)
    {
        await using var scope = scopes.CreateAsyncScope();
        var db = scope.ServiceProvider.GetRequiredService<BookstoreDb>();
        return await db.Categories.AsNoTracking().ToDictionaryAsync(c => c.Id, ct);
    }
}
```

Với cache có hết hạn, dùng `IMemoryCache` / `HybridCache` thay vì tự viết dictionary ([ASP.NET Core bài 9](../08-aspnet-core/09-caching-rate-limit.md)); bên Spring dùng `@Cacheable` ([Spring bài 8](../02-spring-boot/08-caching.md)).

> ☕ **So với Spring:** Spring ít gặp captive `DbContext` vì `EntityManager` được inject dưới dạng **proxy dùng chung** tự chuyển tới `EntityManager` của transaction hiện tại, và repository Spring Data cũng là singleton. Bẫy tương ứng bên Spring là inject bean **prototype** hoặc **request-scoped** vào singleton: prototype chỉ được tạo một lần lúc inject. Cách sửa là `ObjectProvider<T>` (gọi `getObject()` mỗi lần cần) hoặc `@Scope(value = "request", proxyMode = ScopedProxyMode.TARGET_CLASS)`.

---

## 🔍 Gặp ở đâu trong JDK/Spring & .NET

| Nền tảng | Ví dụ | Ghi chú |
|---|---|---|
| JDK | `Runtime.getRuntime()` | Singleton cổ điển: một `Runtime` cho mỗi JVM |
| JDK | `Collections.emptyList()`, `Comparator.naturalOrder()` | Trả về instance dùng chung, bất biến |
| Spring | Bean scope `singleton` (mặc định) | "Một instance mỗi container", không phải mỗi JVM |
| .NET | `Lazy<T>` | Công cụ chuẩn để cài lazy singleton |
| .NET | `services.AddSingleton<T>()` | Singleton theo container |
| .NET | `ArrayPool<T>.Shared`, `EqualityComparer<T>.Default`, `StringComparer.Ordinal`, `TimeProvider.System` | Instance dùng chung qua property `static`; đều **stateless hoặc thread-safe** |

Điểm chung của các singleton "tốt" trong thư viện chuẩn: chúng **bất biến hoặc thread-safe**, và **không chứa trạng thái nghiệp vụ**. `TimeProvider.System` còn đi kèm abstraction `TimeProvider` để test thay bằng `FakeTimeProvider`: singleton có lối thoát cho test.

---

## ⚖️ Khi nào dùng / Khi nào KHÔNG dùng

**Dùng (dạng DI singleton lifetime) khi:**
- Object **đắt** để tạo và **an toàn** khi dùng chung: cache dữ liệu tham chiếu, `HttpClient` cấu hình sẵn, client SDK (S3, Redis `ConnectionMultiplexer`), serializer options.
- Object **stateless**: chọn singleton chỉ để tránh cấp phát thừa.
- Cần **một nguồn sự thật** trong process: bộ đếm, rate limiter in-memory.

**Dùng Singleton cổ điển (`static Instance`) khi:** bạn viết thư viện/tool không có DI container, và object là stateless hoặc bất biến (giống `StringComparer.Ordinal`).

**KHÔNG dùng khi:**
- Chỉ để "khỏi phải truyền tham số". Đó là biến toàn cục đội lốt pattern. Truyền qua constructor.
- Object chứa **trạng thái theo request/người dùng** (giỏ hàng, user hiện tại): dùng scoped.
- Object bọc tài nguyên không thread-safe (`DbContext`, `SqlConnection`, JDBC `Connection`).
- Class chỉ có hàm thuần, không trạng thái: một **static method** (`PriceMath.Round(...)`) hoặc extension method đơn giản hơn; không cần instance nào cả.
- Cấu hình: dùng `IOptions<T>` / `@ConfigurationProperties`, đừng tự viết `ConfigManager.Instance`.

---

## 🔄 So sánh với pattern dễ nhầm

| | Singleton (GoF) | Static class | DI singleton lifetime |
|---|---|---|---|
| Có instance | Có, một | Không | Có, một mỗi container |
| Implement interface, truyền như tham số | Được | Không | Được |
| Thay trong test | Khó (truy cập toàn cục) | Không | Dễ (đăng ký fake) |
| Lazy | Tùy cài | Static ctor chạy khi dùng lần đầu | Tạo khi resolve lần đầu |
| Dùng cho | Thư viện không có DI | Hàm thuần, hằng số | Service dùng chung trong app |

- **Flyweight** ([bài 11](11-flyweight.md)) cũng chia sẻ instance, nhưng là **nhiều** instance bất biến được tái sử dụng theo khóa (mỗi tỉnh/thành một object), không phải một instance duy nhất.
- **Multiton**: biến thể "một instance cho mỗi khóa" (ví dụ một client cho mỗi nhà vận chuyển). Trong DI, keyed services (.NET 8) / bean có tên (Spring) làm việc này.
- **Monostate**: nhiều instance nhưng mọi field là `static`, nên chung trạng thái. Có cùng nhược điểm trạng thái toàn cục, lại khó nhận ra hơn.
- **Factory** ([bài 2](02-factory-method.md)) có thể **trả về** singleton (`Calendar.getInstance()` thì không, nhưng `Comparator.naturalOrder()` thì có): việc "luôn trả cùng object" là chi tiết nằm sau factory.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Vì sao sai | Cách đúng |
|---|---|---|
| `_instance ??= new X()` / `if (instance == null) instance = new X()` không khóa | Race condition: nhiều instance khi khởi động dưới tải | `Lazy<T>`, holder idiom, `enum`, hoặc DI |
| DCL thiếu `volatile` | Thread khác thấy object khởi tạo dở | Đừng viết DCL; nếu buộc phải viết thì `volatile` |
| Singleton chứa `Dictionary`/`HashMap` thường và được ghi từ nhiều thread | Hỏng cấu trúc dữ liệu, vòng lặp vô hạn, mất dữ liệu | `ConcurrentDictionary`/`ConcurrentHashMap` hoặc object bất biến thay thế nguyên khối (`volatile` + gán lại) |
| Singleton giữ dịch vụ scoped (`DbContext`) | Captive dependency, lỗi đa luồng | `IServiceScopeFactory`; bên Spring `ObjectProvider<T>` |
| Gọi `X.Instance` rải trong nghiệp vụ | Dependency ẩn, không test được | Constructor injection; chỉ composition root biết lifetime |
| Tin rằng "singleton = một instance mỗi JVM/process" | Mỗi class loader (Java) / `AssemblyLoadContext` (.NET) / mỗi pod có bản riêng | Trạng thái cần thống nhất giữa nhiều instance app thì để ở Redis/DB |
| Singleton `IDisposable` tự tạo bằng `static` | Không ai gọi `Dispose` khi tắt app | Đăng ký DI: container dispose singleton khi app dừng |
| Constructor singleton làm I/O nặng hoặc có thể lỗi | Lỗi khởi tạo làm hỏng class vĩnh viễn (eager), hoặc request đầu tiên chậm | Nạp trước trong `IHostedService` / `ApplicationRunner`, có retry |

**Best practices:**
- Mặc định **không viết** Singleton; đăng ký `AddSingleton` / để bean singleton của Spring làm việc đó.
- Singleton nên **stateless hoặc bất biến**; nếu có trạng thái thay đổi, phải thread-safe và có lý do rõ ràng.
- Nhớ quy tắc lifetime: **service chỉ được phụ thuộc vào service sống lâu bằng hoặc lâu hơn nó**.

---

## 💼 Câu hỏi phỏng vấn

**1. Singleton có phải anti-pattern không?**
<details><summary>Đáp án</summary>

Bản thân ý "chỉ cần một instance" không sai: connection pool, cache, `HttpClient` dùng chung đều cần. Thứ bị coi là anti-pattern là **điểm truy cập toàn cục** `X.Instance`: nó ẩn dependency, gắn chặt code vào class cụ thể (vi phạm DIP), làm trạng thái rò giữa các test, và class tự quản vòng đời (vi phạm SRP). Cách hiện đại: giữ "một instance" bằng singleton lifetime của DI container, bỏ truy cập toàn cục.
</details>

**2. Viết Singleton lazy, thread-safe trong C# và Java.**
<details><summary>Đáp án</summary>

C#: `private static readonly Lazy<T> _i = new(() => new T()); public static T Instance => _i.Value;` (mặc định `ExecutionAndPublication`, factory chạy đúng một lần). Java: holder idiom (`private static class Holder { static final T INSTANCE = new T(); }`) dựa vào việc JVM khởi tạo class lazy và thread-safe; hoặc `enum` với một hằng `INSTANCE`. Double-checked locking cũng được nếu field là `volatile`, nhưng dài và dễ sai.
</details>

**3. Vì sao double-checked locking cần `volatile`?**
<details><summary>Đáp án</summary>

`instance = new X()` không phải một bước nguyên tử: cấp phát bộ nhớ, chạy constructor, gán tham chiếu. Compiler/CPU được phép sắp xếp lại để gán tham chiếu **trước** khi constructor ghi xong field. Thread khác đi qua check thứ nhất (không lock) thấy `instance != null` và dùng object dở dang. `volatile` tạo rào chắn bộ nhớ (happens-before trong Java Memory Model) để mọi ghi trong constructor hiển thị trước khi tham chiếu được công bố.
</details>

**4. Làm sao phá một Singleton trong Java, và cách chống?**
<details><summary>Đáp án</summary>

(1) Reflection: `getDeclaredConstructor().setAccessible(true).newInstance()`; chống bằng cách ném exception trong constructor nếu instance đã tồn tại, hoặc dùng `enum`. (2) Serialization: deserialize tạo object mới; chống bằng `readResolve()` trả về instance hiện có, hoặc dùng `enum`. (3) `clone()`: không implement `Cloneable`. (4) Nhiều class loader: mỗi loader có bản riêng, không chống được ở mức class. `enum` xử lý được (1) và (2) nên là cách Joshua Bloch khuyến nghị.
</details>

**5. Singleton lifetime trong ASP.NET Core khác Singleton GoF thế nào? Captive dependency là gì?**
<details><summary>Đáp án</summary>

DI singleton là class bình thường, container đảm bảo một instance **trong phạm vi container** và tự dispose khi app dừng; client nhận qua constructor nên thay được trong test. Captive dependency: một service sống lâu (singleton) giữ một service sống ngắn hơn (scoped như `DbContext`), khiến service scoped bị dùng chung cho mọi request, sai ngữ nghĩa và lỗi đa luồng. ASP.NET Core phát hiện bằng `ValidateScopes` (mặc định bật ở Development). Sửa bằng `IServiceScopeFactory` tạo scope khi cần, hoặc hạ lifetime của service ngoài.
</details>

**6. Bean Spring mặc định là singleton. Vậy service Spring có cần thread-safe không?**
<details><summary>Đáp án</summary>

Có. Mọi request dùng chung một instance `@Service`, nên service phải **stateless** (chỉ giữ dependency `final`) hoặc dùng cấu trúc thread-safe. Lỗi kinh điển: lưu dữ liệu request vào field của service (`private Order currentOrder;`) khiến request này đọc dữ liệu request kia. Dữ liệu theo request truyền qua tham số method, hoặc dùng bean `@RequestScope`.
</details>

**7. Singleton trong ứng dụng chạy 5 pod trên Kubernetes còn là "duy nhất" không?**
<details><summary>Đáp án</summary>

Không. Mỗi pod là một process, có singleton riêng. In-memory cache, bộ đếm, rate limiter in-memory sẽ khác nhau giữa các pod. Nếu cần nhất quán toàn hệ thống (rate limit theo user, sinh mã đơn hàng tuần tự, khóa phân tán) phải dùng nơi lưu chung: Redis, sequence của database, distributed lock. Singleton chỉ đảm bảo trong phạm vi một process/container.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Viết `CurrencyFormatter` singleton (C# dùng `Lazy<T>`, Java dùng holder idiom) có method `Format(decimal)` trả `"125.000 ₫"`. Viết test chứng minh 100 thread gọi `Instance` đồng thời nhận cùng một object và constructor chỉ chạy một lần.
2. Cho class `AppConfig` ở phần "Code trước". Liệt kê mọi nơi trong code phải sửa để `ShippingService` test được với cấu hình khác, rồi refactor sang `IOptions<ShippingOptions>` / `@ConfigurationProperties`.

**Trung bình**
3. Viết `CategoryCache` đăng ký `AddSingleton` nhưng cần đọc từ EF Core. Cố ý inject `BookstoreDb` trực tiếp, chạy ở Development để thấy lỗi `ValidateScopes`, rồi sửa bằng `IServiceScopeFactory`. Bên Spring: inject một bean `@Scope("prototype")` vào singleton, chứng minh nó chỉ được tạo một lần, rồi sửa bằng `ObjectProvider<T>`.
4. Viết test cho code "trước" (dùng `AppConfig.Instance`) gồm hai test sửa `Values` khác nhau. Cho chạy song song (xUnit chạy song song giữa các test class; JUnit 5 bật `junit.jupiter.execution.parallel.enabled`) và quan sát test flaky. Giải thích nguyên nhân.

**Nâng cao**
5. Cache thể loại cần **làm mới mỗi 10 phút** mà không chặn request đang đọc. Cài bằng singleton giữ `volatile IReadOnlyDictionary` + `BackgroundService` (C#) / `@Scheduled` (Spring) nạp bản mới rồi gán thay nguyên khối. So sánh với dùng `IMemoryCache` có `AbsoluteExpiration` / Caffeine `refreshAfterWrite`.
6. Ứng dụng chạy 3 instance sau load balancer. Admin đổi tên một thể loại. Thiết kế cơ chế để cả 3 instance làm mới cache (gợi ý: Redis pub/sub, hoặc chuyển sang distributed cache). Viết ngắn gọn ưu nhược điểm.

---

## 🔗 Tài liệu tham khảo

- Gamma, Helm, Johnson, Vlissides: *Design Patterns: Elements of Reusable Object-Oriented Software* (1994), chương Singleton
- Joshua Bloch: *Effective Java* (3rd ed.), Item 3 "Enforce the singleton property with a private constructor or an enum type"
- [Refactoring.Guru: Singleton](https://refactoring.guru/design-patterns/singleton)
- [Microsoft Learn: Service lifetimes](https://learn.microsoft.com/dotnet/core/extensions/dependency-injection#service-lifetimes) và [DI guidelines: captive dependency](https://learn.microsoft.com/dotnet/core/extensions/dependency-injection-guidelines)
- [Microsoft Learn: `Lazy<T>`](https://learn.microsoft.com/dotnet/api/system.lazy-1)
- [Spring Framework: Bean Scopes](https://docs.spring.io/spring-framework/reference/core/beans/factory-scopes.html)
- Liên quan trong repo: [ASP.NET Core bài 2: DI](../08-aspnet-core/02-dependency-injection.md) · [Spring Core](../02-spring-boot/01-spring-core.md) · [SOLID](../07-csharp-core/03b-solid.md)
