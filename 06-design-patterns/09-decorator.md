# Bài 9: Decorator ⭐

> Chuyên đề: Design Pattern · [← Bài trước](08-composite.md) · [Roadmap](ROADMAP.md) · [Bài sau →](10-facade.md)

> **Bối cảnh:** `BookCatalog.GetByIdAsync` được gọi ở trang chi tiết sách, giỏ hàng, gợi ý sách... và DB bắt đầu quá tải. Team cần thêm **cache**. Rồi cần **log thời gian** mỗi lần gọi để tìm chỗ chậm. Rồi cần **metrics** cho dashboard. Cách nhanh nhất là nhét hết vào `BookCatalog`: mỗi method có 30 dòng, trong đó 3 dòng là nghiệp vụ, phần còn lại là cache, log, đo thời gian, try/catch. Test logic truy vấn thì phải dựng cả cache và logger. Decorator cho phép **thêm hành vi bằng cách bọc object**, từng lớp một, mà không sửa class gốc.

## 🎯 Mục tiêu

- Phát biểu được ý định của Decorator: thêm trách nhiệm cho object **lúc chạy** bằng cách bọc, thay vì kế thừa.
- Viết decorator cho cache, logging, metrics quanh một service, và hiểu **thứ tự bọc** ảnh hưởng tới hành vi thế nào.
- Đăng ký decorator trong ASP.NET Core (thủ công và bằng Scrutor) và trong Spring Boot (`@Primary` + `@Bean`).
- Nhận ra decorator trong framework: `Stream`, `DelegatingHandler`, `BufferedInputStream`, `Collections.unmodifiableList`.
- Biết khi nào middleware, AOP hoặc `@Cacheable` là lựa chọn tốt hơn decorator tự viết.

## 🧰 Chuẩn bị

- Interface, composition: [C# OOP](../07-csharp-core/03-oop.md), [Java OOP](../01-java-core/02-oop.md).
- [SOLID](../07-csharp-core/03b-solid.md): SRP và OCP.
- DI: [ASP.NET Core bài 2](../08-aspnet-core/02-dependency-injection.md), [Spring Core](../02-spring-boot/01-spring-core.md).
- Caching: [ASP.NET Core bài 9](../08-aspnet-core/09-caching-rate-limit.md) (có `CachedBookService` dùng chính pattern này), [Spring bài 8](../02-spring-boot/08-caching.md).

---

## 📚 Lý thuyết

### Vấn đề & ý tưởng

GoF: *"Gắn thêm trách nhiệm cho một object một cách động. Decorator là lựa chọn linh hoạt thay cho kế thừa khi cần mở rộng chức năng."*

Decorator **implement cùng interface** với object nó bọc, và **giữ tham chiếu** tới object đó. Mỗi method làm thêm việc của mình (trước/sau), rồi gọi tiếp vào trong:

```
 Client ──► LoggingCatalog ──► CachingCatalog ──► EfBookCatalog ──► DB
             │ đo thời gian      │ có trong cache?    │ truy vấn thật
             │ ghi log           │ → trả luôn         │
             ▼                   ▼                    ▼
           cùng interface IBookCatalog ở mọi lớp
```

Client chỉ thấy `IBookCatalog`; nó không biết (và không cần biết) có bao nhiêu lớp bọc.

**Vì sao không dùng kế thừa?** Muốn có catalog vừa cache vừa log thì phải có `CachingLoggingBookCatalog`; muốn cache nhưng không log thì có `CachingBookCatalog`; thêm metrics thì tổ hợp tăng theo cấp số nhân. Decorator **ghép** các lớp lúc chạy, mỗi lớp viết một lần.

### Cấu trúc

```mermaid
classDiagram
    class IBookCatalog {
        <<interface>>
        +GetByIdAsync(id) Book
    }
    class EfBookCatalog {
        +GetByIdAsync(id) Book
    }
    class CachingBookCatalog {
        -inner: IBookCatalog
        +GetByIdAsync(id) Book
    }
    class LoggingBookCatalog {
        -inner: IBookCatalog
        +GetByIdAsync(id) Book
    }
    IBookCatalog <|.. EfBookCatalog
    IBookCatalog <|.. CachingBookCatalog
    IBookCatalog <|.. LoggingBookCatalog
    CachingBookCatalog o--> IBookCatalog : inner
    LoggingBookCatalog o--> IBookCatalog : inner
```

| Thành phần | Vai trò | Trong ví dụ |
|---|---|---|
| Component | Interface chung | `IBookCatalog` |
| Concrete Component | Object gốc làm việc thật | `EfBookCatalog` |
| Decorator | Implement Component, giữ một Component `inner`, ủy quyền cho nó | `CachingBookCatalog`, `LoggingBookCatalog` |

GoF có thêm một lớp trừu tượng `Decorator` chứa field `inner` và chuyển tiếp mọi method; các decorator cụ thể kế thừa nó và chỉ override method cần thêm hành vi. Hữu ích khi interface có **nhiều** method mà decorator chỉ quan tâm vài cái.

### Ví dụ tối giản

**C#**

```csharp
public sealed record Book(int Id, string Title, decimal Price);

public interface IBookCatalog
{
    Task<Book?> GetByIdAsync(int id, CancellationToken ct = default);
}

// Concrete component: chỉ có nghiệp vụ
public sealed class InMemoryBookCatalog : IBookCatalog
{
    private readonly Dictionary<int, Book> _books = new()
    {
        [1] = new(1, "Clean Code", 250_000),
        [2] = new(2, "Refactoring", 320_000),
    };

    public async Task<Book?> GetByIdAsync(int id, CancellationToken ct = default)
    {
        await Task.Delay(200, ct);                       // giả lập DB chậm
        return _books.GetValueOrDefault(id);
    }
}

// Decorator 1: cache
public sealed class CachingBookCatalog(IBookCatalog inner) : IBookCatalog
{
    private readonly ConcurrentDictionary<int, Book?> _cache = new();

    public async Task<Book?> GetByIdAsync(int id, CancellationToken ct = default)
    {
        if (_cache.TryGetValue(id, out var cached)) return cached;
        var book = await inner.GetByIdAsync(id, ct);
        _cache[id] = book;
        return book;
    }
}

// Decorator 2: đo thời gian
public sealed class TimingBookCatalog(IBookCatalog inner) : IBookCatalog
{
    public async Task<Book?> GetByIdAsync(int id, CancellationToken ct = default)
    {
        var sw = Stopwatch.StartNew();
        try { return await inner.GetByIdAsync(id, ct); }
        finally { Console.WriteLine($"GetById({id}) mất {sw.ElapsedMilliseconds} ms"); }
    }
}

// Ghép lúc chạy: Timing → Caching → InMemory
IBookCatalog catalog = new TimingBookCatalog(new CachingBookCatalog(new InMemoryBookCatalog()));

await catalog.GetByIdAsync(1);   // GetById(1) mất ~200 ms
await catalog.GetByIdAsync(1);   // GetById(1) mất 0 ms (từ cache)
```

**Java**

```java
public record Book(int id, String title, BigDecimal price) {}

public interface BookCatalog {
    Optional<Book> findById(int id);
}

public final class InMemoryBookCatalog implements BookCatalog {
    private final Map<Integer, Book> books = Map.of(
            1, new Book(1, "Clean Code", new BigDecimal("250000")),
            2, new Book(2, "Refactoring", new BigDecimal("320000")));

    public Optional<Book> findById(int id) {
        sleep(200);                                      // giả lập DB chậm
        return Optional.ofNullable(books.get(id));
    }

    private static void sleep(long ms) {
        try { Thread.sleep(ms); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
    }
}

public final class CachingBookCatalog implements BookCatalog {
    private final BookCatalog inner;
    private final ConcurrentMap<Integer, Optional<Book>> cache = new ConcurrentHashMap<>();

    public CachingBookCatalog(BookCatalog inner) { this.inner = inner; }

    public Optional<Book> findById(int id) {
        return cache.computeIfAbsent(id, inner::findById);
    }
}

public final class TimingBookCatalog implements BookCatalog {
    private final BookCatalog inner;
    public TimingBookCatalog(BookCatalog inner) { this.inner = inner; }

    public Optional<Book> findById(int id) {
        long start = System.nanoTime();
        try {
            return inner.findById(id);
        } finally {
            System.out.printf("findById(%d) mất %d ms%n", id, (System.nanoTime() - start) / 1_000_000);
        }
    }
}

BookCatalog catalog = new TimingBookCatalog(new CachingBookCatalog(new InMemoryBookCatalog()));
catalog.findById(1);   // ~200 ms
catalog.findById(1);   // 0 ms
```

### Thứ tự bọc quan trọng

Cùng hai decorator, đổi thứ tự là đổi hành vi:

| Thứ tự (ngoài → trong) | Đo được gì |
|---|---|
| `Timing(Caching(Db))` | Thời gian **người dùng cảm nhận**, gồm cả cache hit (0 ms) |
| `Caching(Timing(Db))` | Chỉ đo khi **thật sự** xuống DB; cache hit không được log |

Các quy tắc thường gặp:
- **Logging/metrics ở ngoài cùng** để thấy mọi lời gọi.
- **Cache ở ngoài retry**: cache hit thì không cần retry.
- **Retry ở ngoài timeout của từng lần thử**, và **timeout tổng** ở ngoài retry.
- **Authorization ở ngoài cache**: nếu cache nằm ngoài, người không có quyền có thể nhận kết quả đã cache của người khác.

### Các biến thể

**1. Decorator dạng hàm.** Khi "component" chỉ là một hàm, decorator là hàm nhận hàm và trả hàm:

**C#**

```csharp
static Func<int, decimal> WithGiftWrap(Func<int, decimal> price) => id => price(id) + 15_000m;
static Func<int, decimal> WithMemberDiscount(Func<int, decimal> price) => id => price(id) * 0.95m;

Func<int, decimal> basePrice = id => id == 1 ? 250_000m : 320_000m;
var finalPrice = WithMemberDiscount(WithGiftWrap(basePrice));
Console.WriteLine(finalPrice(1));   // (250.000 + 15.000) × 0.95 = 251.750
```

**Java**

```java
UnaryOperator<Function<Integer, BigDecimal>> withGiftWrap =
        f -> id -> f.apply(id).add(new BigDecimal("15000"));
UnaryOperator<Function<Integer, BigDecimal>> withMemberDiscount =
        f -> id -> f.apply(id).multiply(new BigDecimal("0.95"));

Function<Integer, BigDecimal> basePrice = id -> id == 1 ? new BigDecimal("250000") : new BigDecimal("320000");
var finalPrice = withMemberDiscount.apply(withGiftWrap.apply(basePrice));
```

Thứ tự ở đây cũng quan trọng: giảm 5% **sau** khi cộng phí gói quà khác với giảm **trước**.

**2. Lớp cơ sở chuyển tiếp** khi interface có nhiều method:

```csharp
public abstract class BookCatalogDecorator(IBookCatalog inner) : IBookCatalog
{
    protected IBookCatalog Inner => inner;
    public virtual Task<Book?> GetByIdAsync(int id, CancellationToken ct = default) => inner.GetByIdAsync(id, ct);
    public virtual Task<IReadOnlyList<Book>> SearchAsync(string q, CancellationToken ct = default) => inner.SearchAsync(q, ct);
    // ... mọi method khác chuyển tiếp
}

public sealed class CachingBookCatalog(IBookCatalog inner, HybridCache cache) : BookCatalogDecorator(inner)
{
    public override Task<Book?> GetByIdAsync(int id, CancellationToken ct = default) => /* chỉ override cái cần */;
}
```

---

## 🛒 Áp dụng vào dự án

### Code "trước": mùi code

**C#**

```csharp
public sealed class BookCatalog(BookstoreDb db, IMemoryCache cache, ILogger<BookCatalog> log, IMeterFactory meters)
    : IBookCatalog
{
    private readonly Histogram<double> _duration =
        meters.Create("Bookstore").CreateHistogram<double>("catalog.get_by_id.duration", "ms");

    public async Task<Book?> GetByIdAsync(int id, CancellationToken ct = default)
    {
        var sw = Stopwatch.StartNew();
        try
        {
            if (cache.TryGetValue($"book:{id}", out Book? cached)) return cached;

            // ↓ đây mới là nghiệp vụ
            var book = await db.Books.AsNoTracking().FirstOrDefaultAsync(b => b.Id == id, ct);
            // ↑

            cache.Set($"book:{id}", book, TimeSpan.FromMinutes(10));
            return book;
        }
        catch (Exception ex)
        {
            log.LogError(ex, "GetById {Id} failed", id);
            throw;
        }
        finally
        {
            _duration.Record(sw.Elapsed.TotalMilliseconds);
            log.LogDebug("GetById {Id} took {Ms} ms", id, sw.ElapsedMilliseconds);
        }
    }

    // SearchAsync, GetByAuthorAsync... lặp lại y hệt khung trên
}
```

**Java**

```java
@Service
public class BookCatalog {
    private final BookRepository repo;
    private final Cache cache;
    private final Timer timer;
    private static final Logger log = LoggerFactory.getLogger(BookCatalog.class);

    public BookCatalog(BookRepository repo, CacheManager cacheManager, MeterRegistry meters) {
        this.repo = repo;
        this.cache = cacheManager.getCache("books");
        this.timer = meters.timer("catalog.find_by_id");
    }

    public Optional<Book> findById(int id) {
        return timer.record(() -> {
            var cached = cache.get(id, Book.class);
            if (cached != null) return Optional.of(cached);
            try {
                var book = repo.findById(id);           // ← nghiệp vụ
                book.ifPresent(b -> cache.put(id, b));
                return book;
            } catch (RuntimeException e) {
                log.error("findById {} failed", id, e);
                throw e;
            }
        });
    }
}
```

Mùi code:
- **Vi phạm SRP:** một class lo truy vấn, cache, logging, metrics.
- **Lặp lại** khung cache/log/đo ở mọi method.
- **Không bật/tắt được:** muốn tắt cache khi chạy test hay khi debug thì phải sửa code.
- **Test khó:** test logic truy vấn phải dựng cache, logger, meter.

### Refactor bằng pattern

Mỗi mối quan tâm thành một class. Class gốc chỉ còn nghiệp vụ.

**C#**

```csharp
// 1. Gốc: chỉ truy vấn
public sealed class EfBookCatalog(BookstoreDb db) : IBookCatalog
{
    public Task<Book?> GetByIdAsync(int id, CancellationToken ct = default) =>
        db.Books.AsNoTracking().FirstOrDefaultAsync(b => b.Id == id, ct);
}

// 2. Cache (HybridCache .NET 9+: chống cache stampede, hỗ trợ L1 + L2 Redis)
public sealed class CachingBookCatalog(IBookCatalog inner, HybridCache cache) : IBookCatalog
{
    public async Task<Book?> GetByIdAsync(int id, CancellationToken ct = default) =>
        await cache.GetOrCreateAsync(
            $"book:{id}",
            async token => await inner.GetByIdAsync(id, token),
            new HybridCacheEntryOptions { Expiration = TimeSpan.FromMinutes(10) },
            cancellationToken: ct);
}

// 3. Logging + metrics
public sealed class InstrumentedBookCatalog(IBookCatalog inner, ILogger<InstrumentedBookCatalog> log, IMeterFactory meters)
    : IBookCatalog
{
    private readonly Histogram<double> _duration =
        meters.Create("Bookstore").CreateHistogram<double>("catalog.get_by_id.duration", "ms");

    public async Task<Book?> GetByIdAsync(int id, CancellationToken ct = default)
    {
        var start = Stopwatch.GetTimestamp();
        try
        {
            return await inner.GetByIdAsync(id, ct);
        }
        catch (Exception ex) when (ex is not OperationCanceledException)
        {
            log.LogError(ex, "GetById {BookId} failed", id);
            throw;
        }
        finally
        {
            _duration.Record(Stopwatch.GetElapsedTime(start).TotalMilliseconds);
        }
    }
}
```

**Java**

```java
// 1. Gốc
public class JpaBookCatalog implements BookCatalog {           // không @Component: đăng ký thủ công bên dưới
    private final BookRepository repo;
    public JpaBookCatalog(BookRepository repo) { this.repo = repo; }
    public Optional<Book> findById(int id) { return repo.findById(id); }
}

// 2. Cache dùng Spring Cache abstraction
public class CachingBookCatalog implements BookCatalog {
    private final BookCatalog inner;
    private final Cache cache;

    public CachingBookCatalog(BookCatalog inner, Cache cache) { this.inner = inner; this.cache = cache; }

    public Optional<Book> findById(int id) {
        // Cache.get(key, Callable) tự đồng bộ việc nạp với một số cache provider (Caffeine)
        return Optional.ofNullable(cache.get(id, () -> inner.findById(id).orElse(null)));
    }
}

// 3. Logging + metrics
public class InstrumentedBookCatalog implements BookCatalog {
    private static final Logger log = LoggerFactory.getLogger(InstrumentedBookCatalog.class);
    private final BookCatalog inner;
    private final Timer timer;

    public InstrumentedBookCatalog(BookCatalog inner, MeterRegistry meters) {
        this.inner = inner;
        this.timer = meters.timer("catalog.find_by_id");
    }

    public Optional<Book> findById(int id) {
        return timer.record(() -> {
            try {
                return inner.findById(id);
            } catch (RuntimeException e) {
                log.error("findById {} failed", id, e);
                throw e;
            }
        });
    }
}
```

> 📝 Cache giá trị `null` ("sách không tồn tại") có hai mặt: tránh dội DB khi bị dò id lung tung, nhưng sách mới tạo sẽ "không tồn tại" cho tới khi cache hết hạn. Spring Cache mặc định cho phép cache `null` (tắt bằng `disallowNullValues`); HybridCache cache mọi giá trị trả về. Hãy quyết định có chủ đích, và **xóa cache khi ghi** (`cache.RemoveAsync($"book:{id}")` / `cache.evict(id)`).

### Phiên bản Spring Boot & ASP.NET Core

**ASP.NET Core: đăng ký thủ công.** Đăng ký class gốc dưới **kiểu cụ thể**, rồi đăng ký interface bằng factory dựng chuỗi decorator:

```csharp
builder.Services.AddHybridCache();
builder.Services.AddScoped<EfBookCatalog>();
builder.Services.AddScoped<IBookCatalog>(sp =>
    new InstrumentedBookCatalog(                                   // ngoài cùng
        new CachingBookCatalog(
            sp.GetRequiredService<EfBookCatalog>(),                // trong cùng
            sp.GetRequiredService<HybridCache>()),
        sp.GetRequiredService<ILogger<InstrumentedBookCatalog>>(),
        sp.GetRequiredService<IMeterFactory>()));
```

**ASP.NET Core: dùng Scrutor** (thư viện MIT, thêm method `Decorate`). `Decorate` gọi **sau cùng** là lớp **ngoài cùng**:

```csharp
builder.Services.AddScoped<IBookCatalog, EfBookCatalog>();
builder.Services.Decorate<IBookCatalog, CachingBookCatalog>();
builder.Services.Decorate<IBookCatalog, InstrumentedBookCatalog>();
// Kết quả: Instrumented → Caching → Ef
```

Gọn hơn, constructor của decorator nhận các dependency khác qua DI như bình thường. Container mặc định của .NET **không** có sẵn khái niệm decorator, nên không dùng Scrutor thì viết factory như trên.

**Spring Boot: `@Bean` + `@Primary`.** Class gốc và decorator **không** gắn `@Component` (tránh Spring thấy nhiều bean cùng kiểu), mà dựng trong `@Configuration`:

```java
@Configuration
public class CatalogConfig {

    @Bean
    JpaBookCatalog jpaBookCatalog(BookRepository repo) {
        return new JpaBookCatalog(repo);
    }

    @Bean
    @Primary                                          // ai inject BookCatalog sẽ nhận chuỗi đã bọc
    BookCatalog bookCatalog(JpaBookCatalog jpa, CacheManager cacheManager, MeterRegistry meters) {
        return new InstrumentedBookCatalog(
                new CachingBookCatalog(jpa, cacheManager.getCache("books")),
                meters);
    }
}
```

> ☕ **So với Spring:** Spring thường **không cần** decorator tự viết cho cache, transaction, retry: `@Cacheable`, `@Transactional`, `@Retryable` sinh ra **proxy** bọc bean (xem [Proxy](12-proxy.md)), về bản chất là decorator được tạo tự động bằng AOP. ASP.NET Core không có AOP tích hợp, nên decorator viết tay (hoặc Scrutor) là cách chuẩn để thêm cache/metrics quanh service. Đổi lại, decorator tường minh: đọc `Program.cs` là thấy thứ tự các lớp, còn thứ tự advice trong Spring AOP phải tra `@Order`.

**Decorator cho `HttpClient`: `DelegatingHandler`.** Mỗi handler bọc handler tiếp theo, đây là decorator thuần:

```csharp
public sealed class ApiKeyHandler(IOptions<ShippingOptions> opt) : DelegatingHandler
{
    protected override Task<HttpResponseMessage> SendAsync(HttpRequestMessage request, CancellationToken ct)
    {
        request.Headers.Add("X-Api-Key", opt.Value.ApiKey);   // thêm hành vi trước
        return base.SendAsync(request, ct);                    // gọi lớp trong
    }
}

builder.Services.AddTransient<ApiKeyHandler>();
builder.Services.AddHttpClient<IShippingClient, ShippingClient>()
    .AddHttpMessageHandler<ApiKeyHandler>()
    .AddStandardResilienceHandler();
```

Bên Spring, tương đương là `ClientHttpRequestInterceptor` cho `RestClient`. Chi tiết ở [ASP.NET Core bài 10](../08-aspnet-core/10-httpclient-resilience.md).

---

## 🔍 Gặp ở đâu trong JDK/Spring & .NET

| Nền tảng | Ví dụ | Hành vi được thêm |
|---|---|---|
| JDK | `new BufferedReader(new InputStreamReader(new GZIPInputStream(in)))` | Đệm, giải mã ký tự, giải nén: mỗi lớp một việc |
| JDK | `Collections.unmodifiableList`, `synchronizedList`, `checkedList` | Chặn ghi, đồng bộ, kiểm kiểu |
| Spring | `TransactionAwareDataSourceProxy`, `LazyConnectionDataSourceProxy` | Bọc `DataSource` |
| Spring | `ClientHttpRequestInterceptor`, `ServerHttpRequestDecorator` (WebFlux) | Bọc request HTTP |
| .NET | `new StreamReader(new GZipStream(new BufferedStream(fs), CompressionMode.Decompress))` | Như JDK |
| .NET | `DelegatingHandler` trong `HttpClient` | Header, log, retry, auth |
| .NET | `ReadOnlyCollection<T>` bọc `IList<T>` | Chặn ghi |
| .NET | `IDistributedCache` + `HybridCache`, `IChatClient` pipeline (`Microsoft.Extensions.AI`) | Các lớp bọc caching, logging, telemetry |

I/O stream là ví dụ Decorator nổi tiếng nhất: mỗi lớp nhận một stream và trả về một stream, ghép tự do.

---

## ⚖️ Khi nào dùng / Khi nào KHÔNG dùng

**Dùng khi:**
- Cần thêm **mối quan tâm xuyên suốt** (cache, log, metrics, retry, kiểm quyền, validate) quanh **một service cụ thể** mà không sửa nó.
- Muốn **bật/tắt hoặc sắp xếp lại** các lớp bằng cấu hình (tắt cache ở môi trường test).
- Nhiều tổ hợp tính năng sẽ làm bùng nổ lớp con nếu dùng kế thừa.
- Class gốc là của thư viện bên ngoài (không sửa được) nhưng có interface.

**KHÔNG dùng khi:**
- Mối quan tâm áp dụng cho **mọi request HTTP** (log request, xác thực, nén): dùng **middleware** / Servlet `Filter`.
- Mối quan tâm áp dụng cho **rất nhiều** service theo cùng một cách: AOP (Spring), filter của MediatR/pipeline, hoặc source generator. Viết tay 40 decorator là lặp.
- Spring đã có annotation làm đúng việc đó (`@Cacheable`, `@Transactional`, `@Retryable`).
- Interface có 20 method và decorator chỉ quan tâm 1: viết 19 method chuyển tiếp là mùi code. Xem lại thiết kế interface (ISP) hoặc dùng lớp cơ sở chuyển tiếp.
- Hành vi thêm vào **là nghiệp vụ cốt lõi** (tính giá chính thức của đơn hàng): đặt nó rõ ràng trong domain, đừng giấu trong một lớp bọc.

---

## 🔄 So sánh với pattern dễ nhầm

| | Decorator | Proxy ([bài 12](12-proxy.md)) | Adapter ([bài 6](06-adapter.md)) |
|---|---|---|---|
| Interface | **Giống** object bên trong | **Giống** object bên trong | **Khác**: chuyển đổi interface |
| Mục đích | **Thêm** hành vi | **Kiểm soát truy cập** (lazy, quyền, từ xa) | Làm cho khớp |
| Xếp chồng | Thường nhiều lớp | Thường một lớp | Một lớp |
| Ai tạo object bên trong | Client/DI ghép từ ngoài | Proxy thường tự quản lý (lazy tạo) | Client truyền vào |

Ranh giới Decorator–Proxy khá mờ (Spring gọi chung là "proxy"). Câu hỏi hữu ích: lớp bọc này **thêm việc** rồi luôn gọi tiếp (Decorator), hay **quyết định có gọi tiếp hay không / khi nào gọi** (Proxy)?

- **Chain of Responsibility** ([bài 13](13-chain-of-responsibility.md)): cấu trúc giống chuỗi decorator, nhưng mỗi mắt xích **có thể dừng** chuỗi; decorator gần như luôn gọi tiếp. Middleware ASP.NET Core nằm ở giữa hai pattern.
- **Composite** ([bài 8](08-composite.md)): bọc **nhiều** con thay vì một.
- **Strategy** ([bài 21](21-strategy.md)): thay **ruột** (thuật toán bên trong); Decorator thay **vỏ** (thêm lớp bên ngoài).

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Vì sao sai | Cách đúng |
|---|---|---|
| Sai thứ tự bọc (cache ngoài authorization) | Lộ dữ liệu người khác qua cache | Vẽ chuỗi ra giấy; viết test cho thứ tự |
| Decorator singleton bọc service scoped | Captive dependency ([bài 1](01-singleton.md)) | Decorator cùng lifetime với service bị bọc |
| Decorator nuốt exception hoặc đổi kiểu exception | Lớp ngoài/caller không xử lý đúng | Log rồi `throw;` (giữ stack trace) |
| Log cả `OperationCanceledException` là lỗi | Log rác mỗi khi người dùng đóng trình duyệt | Lọc bằng `when (ex is not OperationCanceledException)` |
| Đăng ký cả gốc và decorator bằng `@Component` | Spring báo `NoUniqueBeanDefinitionException`, hoặc decorator bọc chính nó | Dựng chuỗi trong `@Configuration`, chỉ bean ngoài cùng là `@Primary` |
| Cache trả object có thể thay đổi | Caller sửa object, làm hỏng bản trong cache | Cache record/DTO bất biến |
| Quên xóa cache khi ghi | Dữ liệu cũ | Decorator ghi (`UpdateAsync`) cũng xóa key tương ứng |
| Decorator thay đổi ngữ nghĩa (ví dụ trả mặc định khi lỗi) mà không ai biết | Che giấu sự cố | Hành vi "fallback" phải được đặt tên rõ (`FallbackBookCatalog`) và có log/metrics |

**Best practices:**
- Mỗi decorator **một trách nhiệm**, đặt tên theo trách nhiệm đó (`Caching...`, `Instrumented...`, `Authorizing...`).
- Test từng decorator riêng với một `inner` giả (đếm số lần được gọi).
- Gom việc ghép chuỗi vào **một chỗ** (extension method `AddBookCatalog()` / class `@Configuration`).

---

## 💼 Câu hỏi phỏng vấn

**1. Decorator khác kế thừa ở điểm nào?**
<details><summary>Đáp án</summary>

Kế thừa thêm hành vi **lúc biên dịch** và cho **cả class**; mỗi tổ hợp tính năng cần một lớp con, nên số lớp bùng nổ. Decorator thêm hành vi **lúc chạy** cho **từng object** bằng composition; mỗi lớp viết một lần, ghép tự do và đổi thứ tự được. Decorator chỉ thấy interface công khai, không truy cập được phần `protected` như lớp con.
</details>

**2. Thứ tự decorator có quan trọng không? Cho ví dụ.**
<details><summary>Đáp án</summary>

Có. `Logging(Caching(Db))` log mọi lời gọi kể cả cache hit; `Caching(Logging(Db))` chỉ log khi xuống DB. Nguy hiểm hơn: nếu cache nằm ngoài lớp kiểm quyền, kết quả đã cache có thể trả cho người không có quyền. Thường đặt logging/metrics ngoài cùng, authorization ngoài cache, cache ngoài retry.
</details>

**3. Đăng ký decorator trong ASP.NET Core thế nào?**
<details><summary>Đáp án</summary>

Container mặc định không có API decorator. Cách 1: đăng ký class gốc theo kiểu cụ thể, rồi đăng ký interface bằng factory `sp => new Outer(new Inner(sp.GetRequiredService<Concrete>()), ...)`. Cách 2: thư viện Scrutor với `services.Decorate<IService, Decorator>()`; lời gọi `Decorate` sau cùng là lớp ngoài cùng. Chú ý lifetime của decorator phải khớp với service bị bọc.
</details>

**4. Decorator khác Proxy thế nào?**
<details><summary>Đáp án</summary>

Cả hai cùng interface với object bên trong. Decorator **thêm** hành vi và hay xếp chồng nhiều lớp, client/DI ghép từ ngoài. Proxy **kiểm soát truy cập** (lazy load, kiểm quyền, gọi từ xa) và thường tự quản lý object thật, có thể quyết định không gọi tới nó. Spring AOP proxy (`@Cacheable`, `@Transactional`) về bản chất làm việc của decorator nhưng được sinh tự động.
</details>

**5. Kể các decorator trong JDK/.NET.**
<details><summary>Đáp án</summary>

Java I/O: `BufferedInputStream`, `GZIPInputStream`, `InputStreamReader`; `Collections.unmodifiableList`, `synchronizedList`. .NET: `BufferedStream`, `GZipStream`, `CryptoStream`, `StreamReader`; `DelegatingHandler` của `HttpClient`; `ReadOnlyCollection<T>`.
</details>

**6. Khi nào nên dùng middleware/AOP thay vì decorator?**
<details><summary>Đáp án</summary>

Middleware khi mối quan tâm áp dụng cho mọi request HTTP (xác thực, log request, nén, CORS). AOP/annotation (Spring `@Transactional`, `@Cacheable`) khi áp dụng cho nhiều bean theo cùng một quy tắc. Decorator tự viết phù hợp khi mối quan tâm gắn với một service cụ thể và cần kiểm soát chi tiết (key cache, metric riêng), hoặc trên .NET nơi không có AOP tích hợp.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Chạy ví dụ tối giản, đổi thứ tự hai decorator và giải thích khác biệt trong output.
2. Viết `RetryingBookCatalog` thử lại tối đa 3 lần khi gặp `TimeoutException`, chờ 100/200/400 ms. Đặt nó ở vị trí nào so với cache? Vì sao?

**Trung bình**
3. Thêm `UpdatePriceAsync` vào `IBookCatalog`. Cập nhật `CachingBookCatalog` để xóa cache khi giá đổi, và viết test chứng minh lần đọc sau trả giá mới.
4. Đăng ký chuỗi `Instrumented → Caching → Ef` ở ASP.NET Core bằng cả hai cách (factory và Scrutor), và ở Spring bằng `@Primary`. Viết một integration test kiểm tra lời gọi thứ hai không chạm DB (đếm truy vấn bằng interceptor EF Core / Hibernate statistics).

**Nâng cao**
5. Viết `AuthorizingBookCatalog` ẩn sách "chưa phát hành" với người không phải admin. Viết test chứng minh nếu đặt **cache ngoài** lớp này thì người thường thấy được sách chưa phát hành, rồi sửa thứ tự.
6. Bên Spring, thay `CachingBookCatalog` bằng `@Cacheable` trên `JpaBookCatalog`. Gọi method có `@Cacheable` từ một method khác **trong cùng class** và quan sát cache không hoạt động. Giải thích bằng kiến thức ở bài [Proxy](12-proxy.md).

---

## 🔗 Tài liệu tham khảo

- Gamma, Helm, Johnson, Vlissides: *Design Patterns* (1994), chương Decorator
- [Refactoring.Guru: Decorator](https://refactoring.guru/design-patterns/decorator)
- [Scrutor (GitHub)](https://github.com/khellang/Scrutor)
- [Microsoft Learn: HybridCache](https://learn.microsoft.com/aspnet/core/performance/caching/hybrid)
- [Microsoft Learn: Outgoing request middleware (DelegatingHandler)](https://learn.microsoft.com/aspnet/core/fundamentals/http-requests#outgoing-request-middleware)
- [Spring Framework: Cache Abstraction](https://docs.spring.io/spring-framework/reference/integration/cache.html)
- Liên quan trong repo: [ASP.NET Core bài 9: Caching](../08-aspnet-core/09-caching-rate-limit.md) · [ASP.NET Core bài 10: HttpClient](../08-aspnet-core/10-httpclient-resilience.md) · [Spring bài 8: Caching](../02-spring-boot/08-caching.md) · [Proxy](12-proxy.md)
