# Bài 12: Proxy ⭐

> Chuyên đề: Design Pattern · [← Bài trước](11-flyweight.md) · [Roadmap](ROADMAP.md) · [Bài sau →](13-chain-of-responsibility.md)

> **Bối cảnh:** Một bạn trong team Spring viết `OrderService.placeAll(orders)` gọi `place(order)` cho từng đơn, và `place` có `@Transactional`. Lên production, một đơn lỗi giữa chừng nhưng dữ liệu của các bước trước **không rollback**. Annotation có đó, chỉ là không chạy. Cùng tuần, bên .NET bật EF Core lazy loading, và trang danh sách đơn hàng bắn **301 câu SQL** cho 300 đơn. Cả hai sự cố có chung một nhân vật: **proxy**, một object đứng thay object thật mà ta không hề tự viết. Hiểu Proxy là hiểu cách Spring, Hibernate, EF Core hoạt động bên dưới.

## 🎯 Mục tiêu

- Phát biểu được ý định của Proxy và bốn loại hay gặp: **virtual** (lazy), **protection** (kiểm quyền), **remote**, **smart reference/caching**.
- Viết proxy tĩnh bằng tay và proxy động bằng `java.lang.reflect.Proxy` / `DispatchProxy`.
- Giải thích cơ chế Spring AOP proxy (JDK dynamic proxy và CGLIB) và sửa lỗi **self-invocation** với `@Transactional`.
- Hiểu lazy-loading proxy của Hibernate và EF Core, cùng các bẫy N+1 và `LazyInitializationException`.
- Dùng remote proxy để gọi HTTP API qua interface: Refit (.NET), HTTP Interface (Spring 6).

## 🧰 Chuẩn bị

- Interface, kế thừa, `virtual`/`final`: [C# OOP](../07-csharp-core/03-oop.md), [Java OOP](../01-java-core/02-oop.md).
- [Spring Core](../02-spring-boot/01-spring-core.md) (bean, AOP), [Spring Data JPA](../02-spring-boot/06-spring-data-jpa.md), [EF Core](../08-aspnet-core/06-ef-core.md).
- Đã học [Decorator](09-decorator.md): cấu trúc gần giống, nên học trước để so sánh.

---

## 📚 Lý thuyết

### Vấn đề & ý tưởng

GoF: *"Cung cấp một object thay thế (surrogate) hoặc giữ chỗ (placeholder) cho object khác để kiểm soát việc truy cập tới nó."*

Proxy có **cùng interface** với object thật (subject). Client gọi proxy như gọi object thật; proxy quyết định **có gọi tới object thật không, khi nào, và như thế nào**:

| Loại | Proxy làm gì | Ví dụ backend |
|---|---|---|
| **Virtual proxy** | Hoãn tạo/nạp object đắt cho tới khi thật sự cần | Hibernate/EF Core lazy loading, `Lazy<T>` |
| **Protection proxy** | Kiểm quyền trước khi cho gọi | Kiểm role trước thao tác admin, Spring `@PreAuthorize` |
| **Remote proxy** | Đại diện cho object ở process/máy khác, biến lời gọi method thành request mạng | Refit, Spring HTTP Interface, gRPC stub |
| **Smart reference** | Thêm việc khi truy cập: đếm, cache, mở/đóng transaction | Spring `@Transactional`, `@Cacheable` |

### Cấu trúc

```mermaid
classDiagram
    class IEbookStorage {
        <<interface>>
        +GetContentAsync(bookId) byte[]
    }
    class S3EbookStorage {
        +GetContentAsync(bookId) byte[]
    }
    class EbookStorageProxy {
        -real: IEbookStorage
        -currentUser
        +GetContentAsync(bookId) byte[]
    }
    IEbookStorage <|.. S3EbookStorage
    IEbookStorage <|.. EbookStorageProxy
    EbookStorageProxy --> S3EbookStorage : kiểm soát truy cập
    Client --> IEbookStorage
```

| Thành phần | Vai trò |
|---|---|
| Subject | Interface chung (`IEbookStorage`) |
| Real Subject | Object thật làm việc (`S3EbookStorage`) |
| Proxy | Cùng interface, giữ (hoặc tự tạo) Real Subject, kiểm soát truy cập tới nó |

### Ví dụ tối giản

Ebook là file lớn trên S3. Chỉ người **đã mua** mới được tải (protection), và client S3 chỉ được tạo khi lần đầu cần (virtual).

**C#**

```csharp
public interface IEbookStorage
{
    Task<byte[]> GetContentAsync(int bookId, CancellationToken ct = default);
}

public sealed class S3EbookStorage : IEbookStorage
{
    public S3EbookStorage() => Console.WriteLine("Khởi tạo S3 client (đắt)...");

    public async Task<byte[]> GetContentAsync(int bookId, CancellationToken ct = default)
    {
        await Task.Delay(100, ct);
        return Encoding.UTF8.GetBytes($"<nội dung ebook {bookId}>");
    }
}

public interface IPurchaseChecker { bool HasPurchased(string userId, int bookId); }

public sealed class EbookStorageProxy(IPurchaseChecker purchases, Func<string> currentUserId) : IEbookStorage
{
    private readonly Lazy<IEbookStorage> _real = new(() => new S3EbookStorage());   // virtual proxy

    public Task<byte[]> GetContentAsync(int bookId, CancellationToken ct = default)
    {
        if (!purchases.HasPurchased(currentUserId(), bookId))                          // protection proxy
            throw new UnauthorizedAccessException($"Chưa mua sách {bookId}");

        return _real.Value.GetContentAsync(bookId, ct);   // lần đầu mới tạo S3 client
    }
}
```

**Java**

```java
public interface EbookStorage {
    byte[] getContent(int bookId);
}

public final class S3EbookStorage implements EbookStorage {
    public S3EbookStorage() { System.out.println("Khởi tạo S3 client (đắt)..."); }
    public byte[] getContent(int bookId) {
        return ("<nội dung ebook " + bookId + ">").getBytes(StandardCharsets.UTF_8);
    }
}

public interface PurchaseChecker { boolean hasPurchased(String userId, int bookId); }

public final class EbookStorageProxy implements EbookStorage {
    private final PurchaseChecker purchases;
    private final Supplier<String> currentUserId;
    private volatile EbookStorage real;                 // virtual proxy: tạo khi cần

    public EbookStorageProxy(PurchaseChecker purchases, Supplier<String> currentUserId) {
        this.purchases = purchases;
        this.currentUserId = currentUserId;
    }

    public byte[] getContent(int bookId) {
        if (!purchases.hasPurchased(currentUserId.get(), bookId))
            throw new SecurityException("Chưa mua sách " + bookId);
        return realSubject().getContent(bookId);
    }

    private EbookStorage realSubject() {
        var r = real;
        if (r == null) {
            synchronized (this) {
                if (real == null) real = new S3EbookStorage();
                r = real;
            }
        }
        return r;
    }
}
```

### Proxy động: một proxy cho mọi interface

Proxy tĩnh phải viết lại cho từng interface. **Proxy động** được runtime sinh ra lúc chạy: ta chỉ viết một handler nhận "method nào được gọi, với tham số gì". Đây là nền tảng của Spring AOP, Hibernate, Mockito, Castle DynamicProxy.

**Java: `java.lang.reflect.Proxy`** (chỉ proxy được **interface**)

```java
public final class TimingHandler implements InvocationHandler {
    private final Object target;
    private TimingHandler(Object target) { this.target = target; }

    @SuppressWarnings("unchecked")
    public static <T> T wrap(T target, Class<T> iface) {
        return (T) Proxy.newProxyInstance(iface.getClassLoader(), new Class<?>[]{iface}, new TimingHandler(target));
    }

    @Override
    public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
        long start = System.nanoTime();
        try {
            return method.invoke(target, args);
        } catch (InvocationTargetException e) {
            throw e.getCause();                          // ném lại exception gốc, không phải exception bọc
        } finally {
            System.out.printf("%s mất %d µs%n", method.getName(), (System.nanoTime() - start) / 1_000);
        }
    }
}

EbookStorage storage = TimingHandler.wrap(new S3EbookStorage(), EbookStorage.class);
storage.getContent(1);   // getContent mất ... µs
```

**C#: `DispatchProxy`** (cũng chỉ proxy được **interface**)

```csharp
public class TimingProxy<T> : DispatchProxy where T : class
{
    private T _target = default!;

    public static T Wrap(T target)
    {
        var proxy = Create<T, TimingProxy<T>>();
        ((TimingProxy<T>)(object)proxy)._target = target;
        return proxy;
    }

    protected override object? Invoke(MethodInfo? method, object?[]? args)
    {
        var start = Stopwatch.GetTimestamp();
        object? result;
        try
        {
            result = method!.Invoke(_target, args);
        }
        catch (TargetInvocationException ex) when (ex.InnerException is not null)
        {
            ExceptionDispatchInfo.Capture(ex.InnerException).Throw();   // giữ stack trace gốc
            throw;
        }

        // Method async: Invoke trả về Task ngay lập tức, phải chờ Task xong mới đo được
        if (result is Task task)
        {
            task.ContinueWith(_ => Log(method.Name, start), TaskScheduler.Default);
            return result;
        }

        Log(method.Name, start);
        return result;
    }

    private static void Log(string name, long start) =>
        Console.WriteLine($"{name} mất {Stopwatch.GetElapsedTime(start).TotalMilliseconds:F1} ms");
}

IEbookStorage storage = TimingProxy<IEbookStorage>.Wrap(new S3EbookStorage());
await storage.GetContentAsync(1);
```

> ⚠️ Bẫy của proxy động với code **async**: lời gọi trả về `Task`/`CompletableFuture` **ngay**, trước khi công việc xong. Đo thời gian, bắt exception, hay mở/đóng transaction quanh lời gọi đó mà không chờ kết quả là sai. Spring xử lý việc này riêng cho kiểu trả về reactive; khi tự viết proxy, phải tự xử lý.

---

## 🛒 Áp dụng vào dự án

### Proxy bạn dùng hằng ngày mà không thấy: Spring AOP

Khi một bean có `@Transactional`, `@Cacheable`, `@Async`, `@PreAuthorize`, `@Retryable`..., Spring **không** inject object của bạn, mà inject một **proxy** bọc nó:

```
 Controller ──► [Proxy của OrderService] ──► OrderService thật
                 │ mở transaction
                 │ gọi method thật
                 │ commit / rollback
```

Spring tạo proxy bằng một trong hai cách:

| | JDK dynamic proxy | CGLIB |
|---|---|---|
| Cơ chế | Implement **interface** của bean | Sinh **lớp con** của class bean |
| Khi nào | Bean implement interface và `proxyTargetClass = false` | Mặc định trong Spring Boot (`spring.aop.proxy-target-class=true`) |
| Không proxy được | Method không có trong interface | Method `final`, `private`, `static`; class `final` |

### Code "trước": lỗi self-invocation

```java
@Service
public class OrderService {
    private final OrderRepository orders;
    private final InventoryClient inventory;
    // constructor...

    public void placeAll(List<PlaceOrderCommand> commands) {
        for (var cmd : commands) {
            place(cmd);                    // 🐛 gọi qua `this`, KHÔNG đi qua proxy
        }
    }

    @Transactional
    public void place(PlaceOrderCommand cmd) {
        var order = orders.save(Order.from(cmd));
        inventory.reserve(order);          // ném lỗi → order đã save vẫn KHÔNG rollback
    }
}
```

Controller gọi `orderService.placeAll(...)`: lời gọi này đi qua proxy, nhưng `placeAll` không có `@Transactional` nên proxy không mở transaction. Bên trong, `place(cmd)` là `this.place(cmd)`, và `this` là **object thật**, không phải proxy. Annotation `@Transactional` trên `place` bị bỏ qua hoàn toàn. Lỗi tương tự xảy ra với `@Cacheable`, `@Async`, `@PreAuthorize`.

### Refactor: bốn cách sửa

**1. Tách sang bean khác (khuyến nghị):** lời gọi đi qua proxy của bean kia.

```java
@Service
public class OrderPlacer {
    @Transactional
    public void place(PlaceOrderCommand cmd) { /* ... */ }
}

@Service
public class OrderService {
    private final OrderPlacer placer;
    public OrderService(OrderPlacer placer) { this.placer = placer; }

    public void placeAll(List<PlaceOrderCommand> commands) {
        commands.forEach(placer::place);   // ✅ mỗi đơn một transaction riêng
    }
}
```

**2. Transaction bằng code** với `TransactionTemplate`, không phụ thuộc proxy:

```java
@Service
public class OrderService {
    private final TransactionTemplate tx;
    // constructor nhận PlatformTransactionManager → new TransactionTemplate(tm)

    public void placeAll(List<PlaceOrderCommand> commands) {
        for (var cmd : commands) {
            tx.executeWithoutResult(status -> placeInternal(cmd));
        }
    }
}
```

**3. Inject chính proxy của mình** (`@Lazy` để tránh vòng tròn). Chạy được, nhưng là dấu hiệu class nên được tách:

```java
@Service
public class OrderService {
    @Lazy @Autowired private OrderService self;
    public void placeAll(List<PlaceOrderCommand> cmds) { cmds.forEach(self::place); }
    @Transactional public void place(PlaceOrderCommand cmd) { /* ... */ }
}
```

**4. AspectJ weaving** (`@EnableTransactionManagement(mode = AdviceMode.ASPECTJ)`): dệt code transaction vào bytecode, không dùng proxy, nên self-invocation cũng chạy. Phức tạp khi build, ít dùng.

> ☕ **So với Spring:** ASP.NET Core **không có AOP proxy tích hợp**: không có `[Transactional]`, không có `[Cacheable]`. Transaction viết tường minh (`await using var tx = await db.Database.BeginTransactionAsync(ct)`, hoặc dựa vào việc `SaveChangesAsync` đã chạy trong một transaction), cache viết bằng [Decorator](09-decorator.md). Nhờ vậy bên .NET **không có lỗi self-invocation**, đổi lại phải viết nhiều code hạ tầng hơn. Muốn AOP trong .NET thì dùng Castle DynamicProxy hoặc công cụ dệt lúc biên dịch như Metalama.

### Lazy-loading proxy của ORM

**Hibernate:** quan hệ `@ManyToOne(fetch = LAZY)` được nạp thành một **proxy** (lớp con sinh động của entity). Truy cập field lần đầu thì proxy mới chạy SQL.

```java
@Entity
public class Order {
    @ManyToOne(fetch = FetchType.LAZY)
    private Customer customer;     // thực ra là Customer$HibernateProxy$... cho tới khi được dùng
}

// Trong transaction: chạy được, nhưng mỗi order bắn thêm 1 câu SQL → N+1
orders.findAll().forEach(o -> System.out.println(o.getCustomer().getName()));

// Ngoài transaction (session đã đóng): LazyInitializationException
```

Hai cách sửa phổ biến: nạp sẵn bằng `JOIN FETCH` / `@EntityGraph`, hoặc truy vấn thẳng ra DTO projection. `getReferenceById(id)` trả về proxy **không** chạm DB, hữu ích khi chỉ cần gán khóa ngoại (`order.setCustomer(customers.getReferenceById(customerId))`).

Spring Boot bật `spring.jpa.open-in-view=true` mặc định (và in cảnh báo lúc khởi động): session mở suốt request, nên lazy loading "chạy được" ở cả tầng view/controller, che giấu N+1. Nên đặt thành `false` và nạp dữ liệu có chủ đích.

**EF Core:** lazy loading **tắt mặc định**. Bật bằng package `Microsoft.EntityFrameworkCore.Proxies`:

```csharp
builder.Services.AddDbContext<BookstoreDb>(o => o
    .UseNpgsql(connectionString)
    .UseLazyLoadingProxies());          // entity phải không sealed, navigation phải virtual

public class Order
{
    public int Id { get; set; }
    public virtual Customer Customer { get; set; } = default!;   // virtual: để proxy override được
}
```

EF Core sinh **lớp con** của `Order` (giống CGLIB) và override getter `Customer` để nạp khi truy cập. Cùng bẫy N+1 như Hibernate. Khuyến nghị: **để tắt**, dùng `Include()` hoặc projection `Select(o => new OrderDto(...))`.

### Phiên bản Spring Boot & ASP.NET Core: remote proxy

Gọi HTTP API qua **interface**: framework sinh proxy biến lời gọi method thành request HTTP.

**ASP.NET Core: Refit** (MIT)

```csharp
public interface IShippingApi
{
    [Get("/v1/fees")]
    Task<FeeResponse> GetFeeAsync([Query] string province, [Query] int weightGram, CancellationToken ct);

    [Post("/v1/shipments")]
    Task<ShipmentResponse> CreateAsync([Body] CreateShipmentRequest body, CancellationToken ct);
}

builder.Services
    .AddRefitClient<IShippingApi>()
    .ConfigureHttpClient(c => c.BaseAddress = new Uri(builder.Configuration["Shipping:BaseUrl"]!))
    .AddStandardResilienceHandler();

// Dùng: inject IShippingApi, gọi như method thường
var fee = await shippingApi.GetFeeAsync("79", 1200, ct);
```

**Spring Boot 3: HTTP Interface** (có sẵn trong Spring Framework 6)

```java
public interface ShippingApi {
    @GetExchange("/v1/fees")
    FeeResponse getFee(@RequestParam String province, @RequestParam int weightGram);

    @PostExchange("/v1/shipments")
    ShipmentResponse create(@RequestBody CreateShipmentRequest body);
}

@Configuration
public class ShippingClientConfig {
    @Bean
    ShippingApi shippingApi(RestClient.Builder builder, @Value("${shipping.base-url}") String baseUrl) {
        var restClient = builder.baseUrl(baseUrl).build();
        return HttpServiceProxyFactory.builderFor(RestClientAdapter.create(restClient))
                .build()
                .createClient(ShippingApi.class);
    }
}
```

Remote proxy làm lời gọi mạng **trông giống** lời gọi local. Đó vừa là lợi thế vừa là bẫy: lời gọi mạng có thể chậm, timeout, thất bại một phần. Luôn cấu hình timeout và retry (xem [ASP.NET Core bài 10](../08-aspnet-core/10-httpclient-resilience.md)), và đừng gọi remote proxy trong vòng lặp như gọi method thường.

---

## 🔍 Gặp ở đâu trong JDK/Spring & .NET

| Nền tảng | Ví dụ | Loại |
|---|---|---|
| JDK | `java.lang.reflect.Proxy`, `InvocationHandler` | Proxy động |
| Spring | AOP proxy cho `@Transactional`, `@Cacheable`, `@Async`, `@PreAuthorize` | Smart reference / protection |
| Spring | Bean `@Configuration` được CGLIB proxy để `@Bean` method trả về singleton | Smart reference |
| Spring | Scoped proxy (`@RequestScope` inject vào singleton) | Virtual |
| Spring | HTTP Interface, OpenFeign | Remote |
| Hibernate | Lazy proxy cho `@ManyToOne(LAZY)`, `getReferenceById` | Virtual |
| .NET | `DispatchProxy`; Castle DynamicProxy (dùng bởi Moq, NSubstitute) | Proxy động |
| .NET | `Lazy<T>` | Virtual (dạng tối giản) |
| .NET | EF Core lazy-loading proxies | Virtual |
| .NET | Refit, gRPC generated client | Remote |
| Test | Mockito, Moq, NSubstitute | Proxy động ghi lại lời gọi |

---

## ⚖️ Khi nào dùng / Khi nào KHÔNG dùng

**Dùng khi:**
- Object thật **đắt** để tạo/nạp và có thể không bao giờ được dùng (virtual).
- Cần **chặn truy cập** theo quyền ở một ranh giới rõ ràng (protection).
- Muốn gọi **dịch vụ từ xa** qua interface có kiểu (remote).
- Viết hạ tầng áp dụng cùng một hành vi cho **nhiều** interface (proxy động).

**KHÔNG dùng khi:**
- Chỉ muốn thêm hành vi cho một service cụ thể: Decorator rõ ràng hơn.
- Lazy loading của ORM cho dữ liệu chắc chắn sẽ dùng: nạp sẵn có chủ đích (`Include`, `JOIN FETCH`, projection).
- Proxy động trên đường nóng (hot path) mà không đo: reflection có chi phí; .NET/Java hiện đại đã nhanh nhưng vẫn chậm hơn gọi trực tiếp.
- Che giấu lời gọi mạng sau interface trông như local mà không có timeout, retry, xử lý lỗi.

---

## 🔄 So sánh với pattern dễ nhầm

| | Proxy | Decorator ([bài 9](09-decorator.md)) | Adapter ([bài 6](06-adapter.md)) | Facade ([bài 10](10-facade.md)) |
|---|---|---|---|---|
| Interface | Giống subject | Giống component | Khác (chuyển đổi) | Mới, đơn giản hơn |
| Ý định | **Kiểm soát truy cập** | **Thêm hành vi** | Làm cho khớp | Đơn giản hóa hệ thống con |
| Quản lý object thật | Thường tự tạo/giữ (lazy, remote) | Nhận từ ngoài | Nhận từ ngoài | Điều phối nhiều object |
| Có thể không gọi object thật | Thường có (không có quyền, chưa cần) | Hiếm | Không | Không |

Trong thực tế ranh giới Proxy–Decorator rất mờ: Spring gọi mọi thứ là "proxy", dù `@Cacheable` về ý định là decorator. Điều quan trọng không phải tên, mà là hiểu **lời gọi đi qua đâu**.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Vì sao sai | Cách đúng |
|---|---|---|
| Gọi method `@Transactional` / `@Cacheable` / `@Async` từ cùng class | Self-invocation không đi qua proxy | Tách bean, `TransactionTemplate`, hoặc AspectJ |
| `@Transactional` trên method `private` hoặc `final`, class `final` | CGLIB không override được, annotation bị bỏ qua (không báo lỗi) | Method `public`, không `final`; Kotlin cần plugin `all-open` |
| Truy cập quan hệ lazy sau khi session/DbContext đóng | `LazyInitializationException`; EF Core trả `null` hoặc ném lỗi | Nạp sẵn trong transaction, trả DTO |
| Để `open-in-view` bật / bật `UseLazyLoadingProxies` mặc định | N+1 âm thầm | Tắt; dùng `JOIN FETCH` / `Include` / projection |
| So sánh `getClass()` của entity Hibernate | Proxy là lớp con, `getClass()` khác | `Hibernate.getClass(entity)` hoặc `instanceof`; `equals` dựa trên id |
| Proxy động bắt `InvocationTargetException` / `TargetInvocationException` rồi ném tiếp | Caller nhận exception bọc, mất kiểu gốc | Unwrap `getCause()` / `InnerException` |
| Proxy động đo/khóa quanh method async mà không chờ `Task` | Đo sai, transaction đóng trước khi việc xong | Xử lý riêng kiểu trả về `Task`/`CompletableFuture` |
| Remote proxy không timeout | Một dịch vụ chậm kéo sập cả hệ thống | Timeout, retry, circuit breaker |

**Best practices:**
- Khi debug annotation "không chạy", câu hỏi đầu tiên: **lời gọi có đi qua proxy không?**
- Giữ `@Transactional` ở tầng service, trên method public được gọi từ bean khác.
- Nạp dữ liệu có chủ đích, đừng phụ thuộc lazy loading.

---

## 💼 Câu hỏi phỏng vấn

**1. Proxy pattern là gì? Kể các loại proxy.**
<details><summary>Đáp án</summary>

Object thay thế có cùng interface với object thật, kiểm soát truy cập tới nó. Các loại: virtual proxy (hoãn tạo/nạp, như lazy loading), protection proxy (kiểm quyền), remote proxy (đại diện object ở xa, như Refit/Feign/gRPC stub), smart reference (thêm việc khi truy cập, như transaction, cache, đếm tham chiếu).
</details>

**2. Vì sao gọi method `@Transactional` từ method khác trong cùng class thì transaction không có tác dụng?**
<details><summary>Đáp án</summary>

Spring áp dụng `@Transactional` bằng proxy bọc bean. Chỉ lời gọi đi **qua proxy** (từ bean khác) mới được mở transaction. Lời gọi nội bộ `this.method()` đi thẳng vào object thật, bỏ qua proxy. Sửa bằng cách tách method sang bean khác, dùng `TransactionTemplate`, inject proxy của chính mình, hoặc dùng AspectJ weaving.
</details>

**3. JDK dynamic proxy và CGLIB khác nhau thế nào?**
<details><summary>Đáp án</summary>

JDK dynamic proxy implement **interface** của bean, nên chỉ chặn được method khai báo trong interface, và bean phải được inject qua kiểu interface. CGLIB sinh **lớp con** của class, chặn được mọi method public không `final`, nhưng không làm được với class `final`, method `final`/`private`/`static`. Spring Boot mặc định dùng CGLIB (`proxy-target-class=true`).
</details>

**4. `LazyInitializationException` là gì, sửa thế nào?**
<details><summary>Đáp án</summary>

Hibernate trả proxy cho quan hệ lazy; khi truy cập proxy lúc session đã đóng (ngoài transaction), nó không thể chạy SQL nên ném lỗi. Sửa: nạp sẵn dữ liệu cần trong transaction (`JOIN FETCH`, `@EntityGraph`), hoặc truy vấn ra DTO projection. Không nên "sửa" bằng `open-in-view` hay chuyển sang `EAGER`, vì chỉ che giấu N+1.
</details>

**5. Proxy khác Decorator thế nào?**
<details><summary>Đáp án</summary>

Cấu trúc gần như giống nhau (cùng interface, giữ object bên trong). Ý định khác: Decorator **thêm hành vi** và thường xếp chồng nhiều lớp do client/DI ghép; Proxy **kiểm soát truy cập** (lazy, quyền, từ xa) và thường tự quản lý object thật, có thể không gọi tới nó.
</details>

**6. Trong .NET, làm sao có hành vi giống `@Transactional` của Spring?**
<details><summary>Đáp án</summary>

ASP.NET Core không có AOP tích hợp. Cách phổ biến: viết transaction tường minh (`BeginTransactionAsync` + `CommitAsync`), dựa vào việc `SaveChangesAsync` tự chạy trong một transaction, dùng Unit of Work, hoặc dùng decorator/pipeline behavior (MediatR, filter) bọc handler. Muốn proxy động thì dùng Castle DynamicProxy hoặc công cụ dệt lúc biên dịch như Metalama.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Chạy ví dụ `EbookStorageProxy`, chứng minh `S3EbookStorage` chỉ được tạo khi người đã mua gọi lần đầu, và người chưa mua không bao giờ làm nó được tạo.
2. Viết `TimingHandler` (Java) / `TimingProxy<T>` (C#) và bọc một interface có hai method, một sync và một async. Kiểm tra số đo của method async có đúng không.

**Trung bình**
3. Tái hiện lỗi self-invocation với `@Transactional` trong một project Spring Boot + H2: viết test chứng minh dữ liệu không rollback, rồi sửa bằng cách tách bean và test lại.
4. Bật log SQL, tạo N+1 bằng Hibernate lazy proxy (và EF Core `UseLazyLoadingProxies`) với 50 đơn hàng. Sửa bằng `JOIN FETCH` / `Include` và bằng projection, đếm số câu SQL mỗi cách.

**Nâng cao**
5. Viết client cho API giao hàng bằng Refit (.NET) và HTTP Interface (Spring), có timeout 3 giây, retry 2 lần cho lỗi 5xx. Viết test dùng WireMock (Java) / WireMock.Net để giả lập API chậm.
6. Viết `AuthorizationProxy<T>` (C# `DispatchProxy`) đọc attribute `[RequiresRole("Admin")]` trên method của interface và kiểm tra role của user hiện tại trước khi gọi. So sánh với `@PreAuthorize` của Spring.

---

## 🔗 Tài liệu tham khảo

- Gamma, Helm, Johnson, Vlissides: *Design Patterns* (1994), chương Proxy
- [Refactoring.Guru: Proxy](https://refactoring.guru/design-patterns/proxy)
- [Spring Framework: Understanding AOP Proxies](https://docs.spring.io/spring-framework/reference/core/aop/proxying.html)
- [Spring Framework: Using @Transactional (self-invocation)](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html)
- [Spring Framework: HTTP Interface](https://docs.spring.io/spring-framework/reference/integration/rest-clients.html#rest-http-interface)
- [Microsoft Learn: `DispatchProxy`](https://learn.microsoft.com/dotnet/api/system.reflection.dispatchproxy)
- [Microsoft Learn: EF Core Lazy Loading](https://learn.microsoft.com/ef/core/querying/related-data/lazy)
- [Refit (GitHub)](https://github.com/reactiveui/refit)
- Vlad Mihalcea: *The best way to handle the LazyInitializationException*
- Liên quan trong repo: [Decorator](09-decorator.md) · [Spring Core](../02-spring-boot/01-spring-core.md) · [Spring Data JPA](../02-spring-boot/06-spring-data-jpa.md) · [EF Core](../08-aspnet-core/06-ef-core.md) · [ASP.NET Core bài 10](../08-aspnet-core/10-httpclient-resilience.md)
