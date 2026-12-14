# Bài 21: Strategy ⭐

> Chuyên đề: Design Pattern · [← Bài trước](20-state.md) · [Roadmap](ROADMAP.md) · [Bài sau →](22-template-method.md)

> **Bối cảnh:** Cách tính phí ship của bookstore thay đổi liên tục: ban đầu **đồng giá** 30.000đ; sau đó tính **theo cân nặng**; rồi marketing chạy chương trình **miễn phí ship đơn trên 300k**; nội thành Hà Nội và TP.HCM thì lấy **báo giá thật** từ API nhà vận chuyển. Method `CalculateShippingFee` thành một khối `if/else` 120 dòng với cờ cấu hình chen giữa, và đợt sale nào cũng phải sửa nó. Mỗi cách tính phí là một **thuật toán** riêng. Strategy đóng gói từng thuật toán thành object có chung interface, để **chọn và thay thế** chúng mà không đụng vào code dùng chúng.

## 🎯 Mục tiêu

- Phát biểu được ý định của Strategy và nhận ra mùi code `if/else`/`switch` chọn thuật toán.
- Refactor tính phí ship thành các strategy, chọn strategy theo **cấu hình**, theo **dữ liệu request**, hoặc theo **quy tắc "strategy đầu tiên phù hợp"**.
- Đăng ký và chọn strategy trong Spring Boot (`List<T>`, `Map<String, T>`) và ASP.NET Core (`IEnumerable<T>`, keyed services, `IOptions`).
- Biết khi nào một lambda (`Func`, `Comparator`) là đủ, và khi nào `switch` đơn giản tốt hơn.

## 🧰 Chuẩn bị

- Interface, đa hình, lambda: [C# OOP](../07-csharp-core/03-oop.md), [C# bài 9](../07-csharp-core/09-delegate-lambda-event.md); [Java OOP](../01-java-core/02-oop.md), [Java bài 9](../01-java-core/09-lambda.md).
- [SOLID](../07-csharp-core/03b-solid.md): phần OCP dùng chính Strategy cho giảm giá.
- Đã học [Factory Method](02-factory-method.md) (chọn implementation lúc chạy) và [State](20-state.md) (để so sánh).

---

## 📚 Lý thuyết

### Vấn đề & ý tưởng

GoF: *"Định nghĩa một họ thuật toán, đóng gói từng cái, và làm cho chúng có thể thay thế cho nhau. Strategy cho phép thuật toán thay đổi độc lập với client sử dụng nó."*

```
                         ┌──────────────────────┐
 CheckoutService ───────►│ IShippingFeeStrategy │  ← chỉ biết interface
                         └──────────┬───────────┘
          ┌───────────────┬─────────┴───────┬────────────────────┐
     FlatFee        WeightBased      FreeOverThreshold      CarrierQuote
     30.000đ        theo kg          miễn phí ≥ 300k        gọi API GHN
```

Ba điều Strategy mang lại:
- **Tách** thuật toán khỏi nơi dùng: `CheckoutService` không chứa công thức tính phí nào.
- **Thay thế** lúc chạy: chọn theo cấu hình, theo khách, theo khu vực, theo A/B test.
- **Thêm mới không sửa cũ** (OCP): cách tính phí mới = class mới.

### Cấu trúc

```mermaid
classDiagram
    class CheckoutService {
        <<context>>
        -strategy: IShippingFeeStrategy
        +Quote(cart) decimal
    }
    class IShippingFeeStrategy {
        <<interface>>
        +Calculate(ShippingRequest) decimal
    }
    class FlatFee
    class WeightBased
    class FreeOverThreshold
    class CarrierQuote
    CheckoutService o--> IShippingFeeStrategy
    IShippingFeeStrategy <|.. FlatFee
    IShippingFeeStrategy <|.. WeightBased
    IShippingFeeStrategy <|.. FreeOverThreshold
    IShippingFeeStrategy <|.. CarrierQuote
```

| Thành phần | Vai trò |
|---|---|
| Strategy | Interface chung của họ thuật toán |
| Concrete Strategy | Một thuật toán cụ thể |
| Context | Giữ một strategy và dùng nó; không biết strategy cụ thể nào |
| Client / composition root | Chọn strategy và đưa cho context (qua constructor, DI, hoặc tham số) |

### Ví dụ tối giản

**C#**

```csharp
public sealed record ShippingRequest(string Province, int WeightGram, decimal OrderTotal);

public interface IShippingFeeStrategy
{
    decimal Calculate(ShippingRequest req);
}

public sealed class FlatFee(decimal fee) : IShippingFeeStrategy
{
    public decimal Calculate(ShippingRequest req) => fee;
}

public sealed class WeightBased(decimal basePerKg, decimal remoteSurcharge) : IShippingFeeStrategy
{
    private static readonly HashSet<string> Urban = ["01", "79"];   // Hà Nội, TP.HCM

    public decimal Calculate(ShippingRequest req)
    {
        var kg = Math.Max(1, (int)Math.Ceiling(req.WeightGram / 1000m));
        return kg * basePerKg + (Urban.Contains(req.Province) ? 0 : remoteSurcharge);
    }
}

// Strategy bọc strategy khác: miễn phí khi đủ ngưỡng, không thì dùng cách tính bên trong
public sealed class FreeOverThreshold(decimal threshold, IShippingFeeStrategy fallback) : IShippingFeeStrategy
{
    public decimal Calculate(ShippingRequest req) => req.OrderTotal >= threshold ? 0 : fallback.Calculate(req);
}

public sealed class CheckoutService(IShippingFeeStrategy shipping)   // context
{
    public decimal Total(decimal itemsTotal, ShippingRequest req) => itemsTotal + shipping.Calculate(req);
}

// Dùng: đổi strategy mà không sửa CheckoutService
var req = new ShippingRequest("48", 1500, 250_000);    // Đà Nẵng, 1,5 kg

Console.WriteLine(new CheckoutService(new FlatFee(30_000)).Total(250_000, req));                 // 280000
Console.WriteLine(new CheckoutService(new WeightBased(15_000, 10_000)).Total(250_000, req));     // 290000
var sale = new FreeOverThreshold(200_000, new WeightBased(15_000, 10_000));
Console.WriteLine(new CheckoutService(sale).Total(250_000, req));                                 // 250000
```

**Java**

```java
public record ShippingRequest(String province, int weightGram, BigDecimal orderTotal) {}

public interface ShippingFeeStrategy {
    BigDecimal calculate(ShippingRequest req);
}

public record FlatFee(BigDecimal fee) implements ShippingFeeStrategy {
    public BigDecimal calculate(ShippingRequest req) { return fee; }
}

public record WeightBased(BigDecimal basePerKg, BigDecimal remoteSurcharge) implements ShippingFeeStrategy {
    private static final Set<String> URBAN = Set.of("01", "79");

    public BigDecimal calculate(ShippingRequest req) {
        int kg = Math.max(1, (req.weightGram() + 999) / 1000);
        var fee = basePerKg.multiply(BigDecimal.valueOf(kg));
        return URBAN.contains(req.province()) ? fee : fee.add(remoteSurcharge);
    }
}

public record FreeOverThreshold(BigDecimal threshold, ShippingFeeStrategy fallback) implements ShippingFeeStrategy {
    public BigDecimal calculate(ShippingRequest req) {
        return req.orderTotal().compareTo(threshold) >= 0 ? BigDecimal.ZERO : fallback.calculate(req);
    }
}

public final class CheckoutService {
    private final ShippingFeeStrategy shipping;
    public CheckoutService(ShippingFeeStrategy shipping) { this.shipping = shipping; }

    public BigDecimal total(BigDecimal itemsTotal, ShippingRequest req) {
        return itemsTotal.add(shipping.calculate(req));
    }
}
```

> 💡 `FreeOverThreshold` nhận một strategy khác bên trong: strategy có thể **ghép** với nhau. Cấu trúc này chính là [Decorator](09-decorator.md) áp dụng cho strategy.

### Các biến thể

**1. Strategy là một hàm.** Interface chỉ có **một method** thì bản chất strategy là một hàm. C# dùng `Func<>`/delegate, Java dùng functional interface + lambda:

```csharp
Func<ShippingRequest, decimal> flat = _ => 30_000m;
Func<ShippingRequest, decimal> byWeight = r => Math.Ceiling(r.WeightGram / 1000m) * 15_000m;

var books = catalog.OrderBy(b => b.Price);                         // "strategy" sắp xếp là lambda
var byTitleVi = catalog.Order(StringComparer.Create(new CultureInfo("vi-VN"), ignoreCase: true));
```

```java
ShippingFeeStrategy flat = req -> new BigDecimal("30000");        // ShippingFeeStrategy là functional interface
books.sort(Comparator.comparing(Book::price).thenComparing(Book::title));   // Comparator là strategy
```

Dùng lambda khi strategy **không có dependency**, **không cần tên** trong log/cấu hình, và chỉ dùng ở một chỗ. Dùng class khi strategy có dependency (gọi API, đọc DB), có cấu hình riêng, hoặc cần test riêng.

**2. Strategy tự khai báo phạm vi ("first match").** Mỗi strategy có method `Supports(...)`; context duyệt danh sách và dùng strategy **đầu tiên** phù hợp. Rất hợp với quy tắc kiểu "nội thành dùng báo giá thật, nơi khác tính theo cân":

```csharp
public interface IShippingFeeRule
{
    int Priority { get; }
    bool Supports(ShippingRequest req);
    Task<decimal> CalculateAsync(ShippingRequest req, CancellationToken ct);
}
```

**3. Chọn strategy theo khóa.** Request mang theo lựa chọn của người dùng ("giao nhanh" / "giao tiết kiệm", "thanh toán VNPay" / "MoMo"): tra strategy theo khóa, giống registry ở [bài 2](02-factory-method.md).

---

## 🛒 Áp dụng vào dự án

### Code "trước": mùi code

**C#**

```csharp
public async Task<decimal> CalculateShippingFeeAsync(Cart cart, Address addr, CancellationToken ct)
{
    var weight = cart.Lines.Sum(l => l.WeightGram * l.Quantity);

    if (_settings.FreeShippingEnabled && cart.Total >= _settings.FreeShippingThreshold)
        return 0;

    if (_settings.Mode == "flat")
        return 30_000;

    if ((addr.Province == "01" || addr.Province == "79") && _settings.UseCarrierQuote)
    {
        try
        {
            var quote = await _ghn.GetFeeAsync(addr.Province, addr.District, weight, ct);
            return quote.Total;
        }
        catch (HttpRequestException)
        {
            // rơi xuống tính theo cân...
        }
    }

    var kg = Math.Max(1, (int)Math.Ceiling(weight / 1000m));
    var fee = kg * 15_000m;
    if (addr.Province != "01" && addr.Province != "79") fee += 10_000;
    if (cart.Customer.Tier == "gold") fee *= 0.5m;          // ai đó thêm vào tuần trước
    return fee;
}
```

(Bên Java tương tự.)

Mùi code:
- Nhiều thuật toán trong **một method**, ràng buộc với nhau bằng thứ tự `if` và cờ cấu hình.
- Đổi chương trình khuyến mãi phí ship = sửa method trung tâm, rủi ro làm hỏng các nhánh khác.
- Không test riêng được "cách tính theo cân" mà không dựng cả client GHN và settings.
- Logic fallback (API lỗi thì tính theo cân) bị giấu trong `catch`.

### Refactor bằng pattern

Mỗi cách tính là một rule có `Priority` và `Supports`; một resolver chọn rule đầu tiên phù hợp; khuyến mãi miễn phí ship là lớp bọc bên ngoài.

**C#**

```csharp
public sealed record ShippingRequest(string Province, string District, int WeightGram, decimal OrderTotal, string CustomerTier);

public sealed class CarrierQuoteRule(IGhnClient ghn, ILogger<CarrierQuoteRule> log) : IShippingFeeRule
{
    public int Priority => 100;
    public bool Supports(ShippingRequest r) => r.Province is "01" or "79";

    public async Task<decimal> CalculateAsync(ShippingRequest r, CancellationToken ct) =>
        (await ghn.GetFeeAsync(r.Province, r.District, r.WeightGram, ct)).Total;
}

public sealed class WeightBasedRule(IOptionsMonitor<ShippingOptions> options) : IShippingFeeRule
{
    public int Priority => 1000;                       // mặc định cuối cùng
    public bool Supports(ShippingRequest r) => true;

    public Task<decimal> CalculateAsync(ShippingRequest r, CancellationToken ct)
    {
        var o = options.CurrentValue;
        var kg = Math.Max(1, (int)Math.Ceiling(r.WeightGram / 1000m));
        var fee = kg * o.PerKg + (r.Province is "01" or "79" ? 0 : o.RemoteSurcharge);
        return Task.FromResult(fee);
    }
}

public sealed class ShippingFeeCalculator(IEnumerable<IShippingFeeRule> rules, ILogger<ShippingFeeCalculator> log)
{
    private readonly IShippingFeeRule[] _rules = [.. rules.OrderBy(r => r.Priority)];

    public async Task<decimal> CalculateAsync(ShippingRequest req, CancellationToken ct)
    {
        foreach (var rule in _rules.Where(r => r.Supports(req)))
        {
            try { return await rule.CalculateAsync(req, ct); }
            catch (Exception ex) when (ex is HttpRequestException or TimeoutRejectedException)
            {
                log.LogWarning(ex, "{Rule} lỗi, thử rule kế tiếp", rule.GetType().Name);   // fallback tường minh
            }
        }
        throw new InvalidOperationException("Không có rule tính phí ship nào áp dụng được");
    }
}

// Khuyến mãi: bọc ngoài calculator, bật/tắt bằng cấu hình
public sealed class PromotionalShipping(ShippingFeeCalculator inner, IOptionsMonitor<ShippingPromoOptions> promo)
{
    public async Task<decimal> CalculateAsync(ShippingRequest req, CancellationToken ct)
    {
        var p = promo.CurrentValue;
        if (p.FreeEnabled && req.OrderTotal >= p.FreeThreshold) return 0;
        var fee = await inner.CalculateAsync(req, ct);
        return req.CustomerTier == "gold" ? decimal.Round(fee * 0.5m, 0) : fee;
    }
}
```

(`TimeoutRejectedException` là của Polly, ném khi pipeline resilience hết thời gian chờ; xem [ASP.NET Core bài 10](../08-aspnet-core/10-httpclient-resilience.md).)

**Java**

```java
public interface ShippingFeeRule {
    boolean supports(ShippingRequest req);
    BigDecimal calculate(ShippingRequest req);
}

@Component
@Order(100)
public class CarrierQuoteRule implements ShippingFeeRule {
    private final GhnClient ghn;
    public CarrierQuoteRule(GhnClient ghn) { this.ghn = ghn; }

    public boolean supports(ShippingRequest r) { return Set.of("01", "79").contains(r.province()); }
    public BigDecimal calculate(ShippingRequest r) { return ghn.getFee(r.province(), r.district(), r.weightGram()).total(); }
}

@Component
@Order(Ordered.LOWEST_PRECEDENCE)
public class WeightBasedRule implements ShippingFeeRule {
    private final ShippingProperties props;
    public WeightBasedRule(ShippingProperties props) { this.props = props; }

    public boolean supports(ShippingRequest r) { return true; }

    public BigDecimal calculate(ShippingRequest r) {
        int kg = Math.max(1, (r.weightGram() + 999) / 1000);
        var fee = props.perKg().multiply(BigDecimal.valueOf(kg));
        return Set.of("01", "79").contains(r.province()) ? fee : fee.add(props.remoteSurcharge());
    }
}

@Service
public class ShippingFeeCalculator {
    private static final Logger log = LoggerFactory.getLogger(ShippingFeeCalculator.class);
    private final List<ShippingFeeRule> rules;          // Spring sắp xếp theo @Order

    public ShippingFeeCalculator(List<ShippingFeeRule> rules) { this.rules = rules; }

    public BigDecimal calculate(ShippingRequest req) {
        for (var rule : rules) {
            if (!rule.supports(req)) continue;
            try {
                return rule.calculate(req);
            } catch (RestClientException e) {
                log.warn("{} lỗi, thử rule kế tiếp", rule.getClass().getSimpleName(), e);
            }
        }
        throw new IllegalStateException("Không có rule tính phí ship nào áp dụng được");
    }
}
```

Mỗi rule giờ test riêng được bằng dữ liệu cụ thể. Thêm "đồng giá 15k cho tỉnh X trong tháng 12" là một class mới có `Priority` nhỏ. Chương trình miễn phí ship bật/tắt bằng cấu hình, không cần deploy.

### Phiên bản Spring Boot & ASP.NET Core

**Chọn một strategy theo cấu hình** (môi trường, tenant, A/B test):

```csharp
// appsettings.json: "Shipping": { "Strategy": "weight" }
builder.Services.AddKeyedSingleton<IShippingFeeStrategy>("flat", (_, _) => new FlatFee(30_000));
builder.Services.AddKeyedSingleton<IShippingFeeStrategy, WeightBasedStrategy>("weight");
builder.Services.AddSingleton<IShippingFeeStrategy>(sp =>
{
    var key = sp.GetRequiredService<IConfiguration>()["Shipping:Strategy"] ?? "weight";
    return sp.GetRequiredKeyedService<IShippingFeeStrategy>(key);   // sai khóa → lỗi ngay khi resolve lần đầu
});
```

```java
@Configuration
public class ShippingStrategyConfig {
    @Bean
    @ConditionalOnProperty(name = "shipping.strategy", havingValue = "flat")
    ShippingFeeStrategy flatFee() { return new FlatFee(new BigDecimal("30000")); }

    @Bean
    @ConditionalOnProperty(name = "shipping.strategy", havingValue = "weight", matchIfMissing = true)
    ShippingFeeStrategy weightBased(ShippingProperties p) { return new WeightBased(p.perKg(), p.remoteSurcharge()); }
}
```

**Chọn strategy theo lựa chọn của người dùng** (phương thức thanh toán):

```csharp
public interface IPaymentStrategy
{
    string Method { get; }          // "vnpay", "momo", "cod"
    Task<PaymentResult> PayAsync(Order order, CancellationToken ct);
}

builder.Services.AddScoped<IPaymentStrategy, VnPayStrategy>();
builder.Services.AddScoped<IPaymentStrategy, MomoStrategy>();
builder.Services.AddScoped<IPaymentStrategy, CashOnDeliveryStrategy>();

app.MapPost("/orders/{id:int}/pay", async (int id, PayRequest req, IEnumerable<IPaymentStrategy> strategies,
                                         IOrderRepository orders, CancellationToken ct) =>
{
    var strategy = strategies.FirstOrDefault(s => s.Method == req.Method);
    if (strategy is null) return Results.BadRequest($"Phương thức {req.Method} không hỗ trợ");
    var order = await orders.GetAsync(id, ct);
    return Results.Ok(await strategy.PayAsync(order, ct));
});
```

```java
@Service
public class PaymentService {
    private final Map<String, PaymentStrategy> byMethod;

    public PaymentService(List<PaymentStrategy> strategies) {
        this.byMethod = strategies.stream().collect(Collectors.toUnmodifiableMap(PaymentStrategy::method, s -> s));
    }

    public PaymentResult pay(Order order, String method) {
        var strategy = byMethod.get(method);
        if (strategy == null) throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "Phương thức " + method + " không hỗ trợ");
        return strategy.pay(order);
    }
}
```

> ☕ **So với Spring:** Spring inject `List<T>` có sắp xếp theo `@Order`, và `Map<String, T>` theo tên bean, nên các biến thể "first match" và "theo khóa" có sẵn gần như miễn phí. ASP.NET Core inject `IEnumerable<T>` theo **thứ tự đăng ký** (không có `@Order`), nên khi thứ tự quan trọng hãy thêm property `Priority` như trên. .NET 8 bổ sung keyed services (`AddKeyedScoped`, `[FromKeyedServices]`) tương đương bean có tên của Spring.

---

## 🔍 Gặp ở đâu trong JDK/Spring & .NET

| Nền tảng | Ví dụ | Strategy cho việc gì |
|---|---|---|
| JDK | `Comparator<T>` trong `List.sort`, `TreeMap`, `Stream.sorted` | So sánh/sắp xếp |
| JDK | `RoundingMode` trong `BigDecimal.setScale`, `ThreadPoolExecutor` `RejectedExecutionHandler` | Làm tròn, xử lý khi pool đầy |
| Spring | `PasswordEncoder` (BCrypt, Argon2, `DelegatingPasswordEncoder`) | Băm mật khẩu |
| Spring | `ResourceLoader`, `CacheManager`, `TaskExecutor`, `RetryPolicy` | Nạp tài nguyên, cache, chạy task, retry |
| .NET | `IComparer<T>`, `IEqualityComparer<T>`, `StringComparer.OrdinalIgnoreCase` | So sánh, băm |
| .NET | `MidpointRounding` trong `Math.Round`, `JsonNamingPolicy` | Làm tròn, đặt tên JSON |
| .NET | `IPasswordHasher<TUser>` (ASP.NET Core Identity), `ILoadBalancingPolicy` (YARP) | Băm mật khẩu, cân bằng tải |
| .NET | Rate limiter: `FixedWindow`, `SlidingWindow`, `TokenBucket`, `Concurrency` | Thuật toán giới hạn tốc độ |

`StringComparer` là ví dụ nhỏ mà quan trọng: cùng một `Dictionary<string, T>`, truyền `StringComparer.OrdinalIgnoreCase` là đổi hẳn cách so khóa mà không sửa `Dictionary`.

---

## ⚖️ Khi nào dùng / Khi nào KHÔNG dùng

**Dùng khi:**
- Có **nhiều cách** làm cùng một việc (tính phí, tính giá, thanh toán, xuất file, sắp xếp, làm tròn) và cần **chọn lúc chạy**.
- Các thuật toán **thay đổi thường xuyên** hoặc được thêm mới (khuyến mãi theo mùa).
- Muốn **test từng thuật toán riêng**, độc lập với nơi dùng.
- Bạn thấy `if/else` hoặc `switch` chọn thuật toán **lặp lại** ở nhiều nơi.

**KHÔNG dùng khi:**
- Chỉ có **một** thuật toán và không có kế hoạch thêm: viết thẳng.
- Có 2–3 nhánh **ổn định**, đơn giản, chỉ dùng ở một chỗ: một `switch` expression dễ đọc hơn bốn class và một interface.
- Strategy không có dependency, dùng một lần: truyền lambda.
- Các "strategy" thực ra khác nhau theo **vòng đời** của object (đơn mới, đã trả, đang giao): đó là [State](20-state.md).

---

## 🔄 So sánh với pattern dễ nhầm

| | Strategy | State ([bài 20](20-state.md)) | Template Method ([bài 22](22-template-method.md)) |
|---|---|---|---|
| Cơ chế | **Composition**: context giữ object strategy | Composition: context giữ object state | **Kế thừa**: lớp con override bước |
| Ai chọn | Client / cấu hình từ bên ngoài | Các state tự chuyển | Chọn lớp con lúc tạo object |
| Thay đổi | **Cả thuật toán** | Hành vi theo vòng đời | **Một vài bước** trong khung cố định |
| Đổi lúc chạy | Dễ | Tự động theo trạng thái | Không (cố định theo class) |

- **Factory Method** ([bài 2](02-factory-method.md)): factory **chọn và trả về** strategy; strategy **là** thứ được chọn. Hay đi cùng nhau.
- **Command** ([bài 14](14-command.md)): command đóng gói **một yêu cầu cụ thể** để chạy sau/undo; strategy đóng gói **một cách làm** được gọi nhiều lần với tham số khác nhau.
- **Decorator** ([bài 9](09-decorator.md)): `FreeOverThreshold` bọc một strategy khác là decorator trên strategy.
- **Bridge** ([bài 7](07-bridge.md)): cấu trúc tương tự, nhưng Bridge có **hai** cây biến thể.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Vì sao sai | Cách đúng |
|---|---|---|
| Context vẫn `if (strategy is FlatFee)` | Quay lại phụ thuộc vào strategy cụ thể | Context chỉ dùng interface; khác biệt nằm trong strategy |
| Interface strategy phình ra cho vừa mọi thuật toán (`Calculate(req, ghnClient, settings, customer...)`) | Mỗi strategy chỉ dùng một phần tham số | Mỗi strategy tự nhận dependency qua constructor; tham số chỉ là dữ liệu của lần gọi |
| Strategy giữ trạng thái giữa các lần gọi nhưng đăng ký singleton | Dữ liệu rò giữa request, lỗi đa luồng | Strategy stateless; trạng thái truyền qua tham số |
| Chọn strategy bằng chuỗi tự do, không kiểm tra | `"VNPay"` khác `"vnpay"`, lỗi chỉ lộ khi khách trả tiền | Enum/hằng; kiểm tra cấu hình lúc khởi động |
| Thứ tự "first match" phụ thuộc thứ tự đăng ký ngầm | Đổi chỗ một dòng `AddScoped` là đổi hành vi | `Priority` / `@Order` tường minh, test thứ tự |
| Fallback giấu trong `catch` chung | Nuốt lỗi lập trình (NullReference) như lỗi mạng | Chỉ bắt exception mong đợi (`HttpRequestException`, timeout), log rõ |
| Tạo interface + class cho mọi `if` | Over-engineering | Strategy khi có biến thể thật, thay đổi thật |

---

## 💼 Câu hỏi phỏng vấn

**1. Strategy pattern giải quyết vấn đề gì?**
<details><summary>Đáp án</summary>

Tách một họ thuật toán khỏi code dùng chúng: mỗi thuật toán là một object có chung interface, context chỉ biết interface. Nhờ đó chọn/thay thuật toán lúc chạy, thêm thuật toán mới không sửa context (OCP), và test từng thuật toán riêng. Loại bỏ các `if/switch` chọn thuật toán lặp lại.
</details>

**2. Strategy khác State thế nào?**
<details><summary>Đáp án</summary>

Cấu trúc giống nhau. Strategy: client chọn thuật toán từ bên ngoài, các strategy độc lập và không biết nhau, thường không đổi trong suốt một tác vụ. State: các state tự chuyển sang nhau theo vòng đời object, biết về nhau, client không chọn trực tiếp.
</details>

**3. Strategy khác Template Method thế nào?**
<details><summary>Đáp án</summary>

Strategy dùng composition và thay **toàn bộ** thuật toán, đổi được lúc chạy. Template Method dùng kế thừa: lớp cha cố định khung các bước, lớp con override **một vài bước**; lựa chọn cố định khi chọn lớp con.
</details>

**4. Trong Spring/ASP.NET Core, chọn strategy theo giá trị lúc chạy thế nào?**
<details><summary>Đáp án</summary>

Đăng ký mọi implementation cho cùng interface. Spring: inject `List<T>` (sắp theo `@Order`) hoặc `Map<String, T>` (khóa là tên bean); mỗi strategy tự khai báo khóa và dựng map một lần. ASP.NET Core: inject `IEnumerable<T>` (theo thứ tự đăng ký) rồi tra theo khóa, hoặc dùng keyed services (.NET 8+). Chọn theo cấu hình: `@ConditionalOnProperty` / factory đọc `IConfiguration`.
</details>

**5. Khi nào dùng lambda thay vì class strategy?**
<details><summary>Đáp án</summary>

Khi strategy chỉ là một hàm thuần, không có dependency, không cần tên/cấu hình riêng, dùng ở một chỗ: `Comparator`, `Func<T, decimal>`. Dùng class khi strategy có dependency (HTTP client, DB), có cấu hình, cần log tên, cần test riêng hoặc đăng ký qua DI.
</details>

**6. Kể vài Strategy trong JDK/.NET.**
<details><summary>Đáp án</summary>

`Comparator` / `IComparer<T>`, `IEqualityComparer<T>`, `StringComparer`, `RoundingMode` / `MidpointRounding`, `RejectedExecutionHandler`, `PasswordEncoder` (Spring) / `IPasswordHasher` (Identity), `JsonNamingPolicy`, các thuật toán rate limiter của ASP.NET Core.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Chạy ví dụ tối giản, thêm strategy `ExpressDelivery` (giao trong 2 giờ, chỉ nội thành, phí gấp đôi theo cân). Không sửa `CheckoutService`.
2. Sắp xếp danh sách sách theo tên tiếng Việt đúng thứ tự từ điển: C# `StringComparer.Create(new CultureInfo("vi-VN"), true)`, Java `Collator.getInstance(Locale.of("vi", "VN"))`. So sánh với sắp xếp `Ordinal`.

**Trung bình**
3. Refactor `CalculateShippingFeeAsync` "trước" thành các rule + calculator + lớp khuyến mãi ở cả hai framework. Viết unit test cho từng rule và một test cho fallback khi API GHN lỗi.
4. Cài chọn phương thức thanh toán theo khóa bằng keyed services (.NET) và `Map<String, T>` (Spring). Viết test khởi động ứng dụng thất bại khi hai strategy khai báo trùng khóa.

**Nâng cao**
5. A/B test: 10% khách (băm `CustomerId`) dùng strategy phí ship mới, 90% dùng cũ. Ghi metric phí ship trung bình theo từng nhóm. Thiết kế sao cho tắt thử nghiệm chỉ bằng cấu hình.
6. Viết `DelegatingPasswordEncoder`-style cho .NET: hash lưu kèm tiền tố thuật toán (`{bcrypt}...`, `{argon2}...`), kiểm tra bằng đúng thuật toán, và nâng cấp hash cũ sang thuật toán mới khi người dùng đăng nhập thành công.

---

## 🔗 Tài liệu tham khảo

- Gamma, Helm, Johnson, Vlissides: *Design Patterns* (1994), chương Strategy
- [Refactoring.Guru: Strategy](https://refactoring.guru/design-patterns/strategy)
- [Microsoft Learn: Keyed services](https://learn.microsoft.com/aspnet/core/fundamentals/dependency-injection#keyed-services)
- [Microsoft Learn: Options pattern (`IOptionsMonitor`)](https://learn.microsoft.com/dotnet/core/extensions/options)
- [Spring Framework: Autowiring collections, `@Order`](https://docs.spring.io/spring-framework/reference/core/beans/annotation-config/autowired.html)
- [Spring Security: Password Storage (`DelegatingPasswordEncoder`)](https://docs.spring.io/spring-security/reference/features/authentication/password-storage.html)
- Liên quan trong repo: [SOLID (OCP)](../07-csharp-core/03b-solid.md) · [Factory Method](02-factory-method.md) · [State](20-state.md) · [Template Method](22-template-method.md) · [ASP.NET Core bài 2: DI](../08-aspnet-core/02-dependency-injection.md)
