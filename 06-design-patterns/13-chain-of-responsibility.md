# Bài 13: Chain of Responsibility ⭐

> Chuyên đề: Design Pattern · [← Bài trước](12-proxy.md) · [Roadmap](ROADMAP.md) · [Bài sau →](14-command.md)

> **Bối cảnh:** Trước khi chấp nhận một đơn hàng, bookstore phải kiểm tra lần lượt: **còn hàng** không → khách có vượt **giới hạn mua** (sách giảm giá sâu chỉ được mua 2 cuốn) không → đơn có dấu hiệu **gian lận** không → áp **khuyến mãi** nào. Tất cả nằm trong một method `PlaceOrderAsync` dài 200 dòng với các `if` lồng nhau và `return` rải rác. Marketing muốn thêm bước "kiểm tra mã giới thiệu", team chống gian lận muốn tạm tắt một quy tắc vào mùa sale: lần nào cũng phải mở method khổng lồ đó ra sửa. Chain of Responsibility biến mỗi bước thành **một mắt xích độc lập**, và yêu cầu được chuyển dọc theo chuỗi cho tới khi có mắt xích xử lý xong hoặc dừng lại.

## 🎯 Mục tiêu

- Phát biểu được ý định của Chain of Responsibility và hai dạng: **dừng ở mắt xích đầu tiên xử lý được** và **pipeline chạy qua mọi mắt xích**.
- Refactor chuỗi kiểm tra đơn hàng thành các handler độc lập, sắp xếp được thứ tự và bật/tắt bằng cấu hình.
- Nhận ra Chain of Responsibility trong framework: middleware ASP.NET Core, Servlet `Filter`, Spring Security filter chain, `DelegatingHandler`, MediatR pipeline behavior.
- Tự viết một pipeline kiểu middleware (`next` delegate).

## 🧰 Chuẩn bị

- Delegate, lambda: [C# bài 9](../07-csharp-core/09-delegate-lambda-event.md), [Java bài 9](../01-java-core/09-lambda.md).
- Middleware & pipeline: [ASP.NET Core bài 1](../08-aspnet-core/01-aspnet-core-hosting.md), [Spring Security](../02-spring-boot/07-spring-security.md).
- Đã học [Decorator](09-decorator.md) (để so sánh).

---

## 📚 Lý thuyết

### Vấn đề & ý tưởng

GoF: *"Tránh gắn chặt người gửi yêu cầu với người nhận, bằng cách cho nhiều object cơ hội xử lý yêu cầu. Nối các object nhận thành chuỗi và chuyển yêu cầu dọc theo chuỗi cho tới khi có object xử lý nó."*

```
 Request ──► [Tồn kho] ──► [Giới hạn mua] ──► [Chống gian lận] ──► [Khuyến mãi] ──► OK
                │                 │                   │
                └─ hết hàng:      └─ vượt giới hạn:   └─ nghi ngờ:
                   DỪNG, trả lỗi     DỪNG, trả lỗi       DỪNG, chuyển duyệt tay
```

Mỗi mắt xích chỉ biết **hai** điều: việc của mình, và mắt xích **kế tiếp**. Nó tự quyết định:
- **Xử lý và dừng** (trả kết quả, không gọi tiếp), hoặc
- **Xử lý một phần rồi chuyển tiếp**, hoặc
- **Bỏ qua và chuyển tiếp**.

Trong backend có hai dạng hay gặp:

| | Dạng GoF cổ điển | Dạng pipeline |
|---|---|---|
| Ai xử lý | **Một** mắt xích đầu tiên xử lý được | **Mọi** mắt xích lần lượt, có thể dừng sớm |
| Ví dụ | Tìm handler cho loại sự kiện; chọn cấp duyệt chi theo số tiền | Middleware HTTP, chuỗi kiểm tra đơn hàng |

### Cấu trúc

```mermaid
classDiagram
    class OrderCheck {
        <<abstract>>
        -next: OrderCheck
        +SetNext(OrderCheck) OrderCheck
        +Handle(ctx) CheckResult
        #Check(ctx)* CheckResult
    }
    class StockCheck
    class PurchaseLimitCheck
    class FraudCheck
    class PromotionStep
    OrderCheck <|-- StockCheck
    OrderCheck <|-- PurchaseLimitCheck
    OrderCheck <|-- FraudCheck
    OrderCheck <|-- PromotionStep
    OrderCheck o--> OrderCheck : next
```

| Thành phần | Vai trò |
|---|---|
| Handler | Interface/lớp cơ sở có method xử lý và tham chiếu tới mắt xích kế tiếp |
| Concrete Handler | Một bước cụ thể; quyết định dừng hay chuyển tiếp |
| Client | Dựng chuỗi và gửi yêu cầu vào mắt xích đầu tiên |

### Ví dụ tối giản

**C#**

```csharp
public sealed record OrderLine(string Isbn, int Quantity, decimal UnitPrice);

public sealed class OrderContext(string customerId, IReadOnlyList<OrderLine> lines)
{
    public string CustomerId { get; } = customerId;
    public IReadOnlyList<OrderLine> Lines { get; } = lines;
    public decimal Discount { get; set; }                         // mắt xích có thể làm giàu context
    public decimal Total => Lines.Sum(l => l.UnitPrice * l.Quantity) - Discount;
}

public abstract record CheckResult
{
    public sealed record Ok : CheckResult;
    public sealed record Rejected(string Reason) : CheckResult;
    public sealed record NeedsReview(string Reason) : CheckResult;
}

public abstract class OrderCheck
{
    private OrderCheck? _next;

    public OrderCheck SetNext(OrderCheck next) { _next = next; return next; }   // trả next để nối tiếp

    public CheckResult Handle(OrderContext ctx)
    {
        var result = Check(ctx);
        if (result is not CheckResult.Ok) return result;         // dừng chuỗi
        return _next?.Handle(ctx) ?? result;                      // chuyển tiếp
    }

    protected abstract CheckResult Check(OrderContext ctx);
}

public sealed class StockCheck(IReadOnlyDictionary<string, int> stock) : OrderCheck
{
    protected override CheckResult Check(OrderContext ctx) =>
        ctx.Lines.FirstOrDefault(l => stock.GetValueOrDefault(l.Isbn) < l.Quantity) is { } line
            ? new CheckResult.Rejected($"Sách {line.Isbn} không đủ hàng")
            : new CheckResult.Ok();
}

public sealed class PurchaseLimitCheck(int maxPerBook) : OrderCheck
{
    protected override CheckResult Check(OrderContext ctx) =>
        ctx.Lines.Any(l => l.Quantity > maxPerBook)
            ? new CheckResult.Rejected($"Mỗi sách tối đa {maxPerBook} cuốn")
            : new CheckResult.Ok();
}

public sealed class FraudCheck(decimal reviewThreshold) : OrderCheck
{
    protected override CheckResult Check(OrderContext ctx) =>
        ctx.Total > reviewThreshold
            ? new CheckResult.NeedsReview($"Đơn trên {reviewThreshold:N0}đ cần duyệt tay")
            : new CheckResult.Ok();
}

public sealed class PromotionStep : OrderCheck
{
    protected override CheckResult Check(OrderContext ctx)
    {
        if (ctx.Lines.Sum(l => l.Quantity) >= 3) ctx.Discount = 30_000;   // không dừng, chỉ làm giàu context
        return new CheckResult.Ok();
    }
}

// Dựng chuỗi
var head = new StockCheck(new Dictionary<string, int> { ["A"] = 10, ["B"] = 1 });
head.SetNext(new PurchaseLimitCheck(maxPerBook: 2))
    .SetNext(new FraudCheck(reviewThreshold: 5_000_000))
    .SetNext(new PromotionStep());

var ctx = new OrderContext("u1", [new("A", 2, 120_000), new("B", 1, 90_000)]);
Console.WriteLine(head.Handle(ctx));     // Ok { }
Console.WriteLine(ctx.Discount);         // 30000

var ctx2 = new OrderContext("u2", [new("B", 2, 90_000)]);
Console.WriteLine(head.Handle(ctx2));    // Rejected { Reason = Sách B không đủ hàng }
```

**Java**

```java
public record OrderLine(String isbn, int quantity, BigDecimal unitPrice) {}

public final class OrderContext {
    private final String customerId;
    private final List<OrderLine> lines;
    private BigDecimal discount = BigDecimal.ZERO;

    public OrderContext(String customerId, List<OrderLine> lines) { this.customerId = customerId; this.lines = List.copyOf(lines); }
    public List<OrderLine> lines() { return lines; }
    public void discount(BigDecimal d) { this.discount = d; }
    public BigDecimal discount() { return discount; }
    public BigDecimal total() {
        return lines.stream().map(l -> l.unitPrice().multiply(BigDecimal.valueOf(l.quantity())))
                .reduce(BigDecimal.ZERO, BigDecimal::add).subtract(discount);
    }
}

public sealed interface CheckResult {
    record Ok() implements CheckResult {}
    record Rejected(String reason) implements CheckResult {}
    record NeedsReview(String reason) implements CheckResult {}
}

public abstract class OrderCheck {
    private OrderCheck next;

    public OrderCheck setNext(OrderCheck next) { this.next = next; return next; }

    public CheckResult handle(OrderContext ctx) {
        var result = check(ctx);
        if (!(result instanceof CheckResult.Ok)) return result;
        return next == null ? result : next.handle(ctx);
    }

    protected abstract CheckResult check(OrderContext ctx);
}

public final class PurchaseLimitCheck extends OrderCheck {
    private final int maxPerBook;
    public PurchaseLimitCheck(int maxPerBook) { this.maxPerBook = maxPerBook; }

    @Override protected CheckResult check(OrderContext ctx) {
        return ctx.lines().stream().anyMatch(l -> l.quantity() > maxPerBook)
                ? new CheckResult.Rejected("Mỗi sách tối đa " + maxPerBook + " cuốn")
                : new CheckResult.Ok();
    }
}
// StockCheck, FraudCheck, PromotionStep tương tự

var head = new StockCheck(Map.of("A", 10, "B", 1));
head.setNext(new PurchaseLimitCheck(2))
    .setNext(new FraudCheck(new BigDecimal("5000000")))
    .setNext(new PromotionStep());
```

### Các biến thể

**1. Pipeline dạng middleware (`next` delegate).** Thay vì mỗi handler giữ field `_next`, handler nhận `next` làm **tham số**. Handler có thể làm việc **trước và sau** khi gọi `next`, đúng như middleware ASP.NET Core:

**C#**

```csharp
public delegate Task<CheckResult> CheckDelegate(OrderContext ctx);

public interface IOrderStep
{
    Task<CheckResult> InvokeAsync(OrderContext ctx, CheckDelegate next);
}

public static class OrderPipeline
{
    // Dựng từ cuối lên: bước cuối gọi "terminal" trả Ok
    public static CheckDelegate Build(IEnumerable<IOrderStep> steps)
    {
        CheckDelegate pipeline = _ => Task.FromResult<CheckResult>(new CheckResult.Ok());
        foreach (var step in steps.Reverse())
        {
            var next = pipeline;
            pipeline = ctx => step.InvokeAsync(ctx, next);
        }
        return pipeline;
    }
}

public sealed class TimingStep : IOrderStep
{
    public async Task<CheckResult> InvokeAsync(OrderContext ctx, CheckDelegate next)
    {
        var start = Stopwatch.GetTimestamp();
        var result = await next(ctx);                                   // gọi phần còn lại của chuỗi
        Console.WriteLine($"Kiểm tra đơn mất {Stopwatch.GetElapsedTime(start).TotalMilliseconds} ms");
        return result;                                                  // làm việc SAU khi chuỗi chạy xong
    }
}

public sealed class LimitStep(int max) : IOrderStep
{
    public Task<CheckResult> InvokeAsync(OrderContext ctx, CheckDelegate next) =>
        ctx.Lines.Any(l => l.Quantity > max)
            ? Task.FromResult<CheckResult>(new CheckResult.Rejected($"Tối đa {max} cuốn"))   // không gọi next = dừng
            : next(ctx);
}
```

**Java**

```java
@FunctionalInterface
public interface CheckChain { CheckResult proceed(OrderContext ctx); }

public interface OrderStep {
    CheckResult invoke(OrderContext ctx, CheckChain next);
}

public final class OrderPipeline {
    public static CheckChain build(List<OrderStep> steps) {
        CheckChain pipeline = ctx -> new CheckResult.Ok();
        for (var step : steps.reversed()) {                  // Java 21: SequencedCollection.reversed()
            var next = pipeline;
            pipeline = ctx -> step.invoke(ctx, next);
        }
        return pipeline;
    }
}
```

**2. Chạy hết và gom lỗi** (validation): không dừng ở lỗi đầu tiên mà trả về **mọi** lỗi để người dùng sửa một lần. Đây không còn đúng là CoR, mà là một danh sách validator; nhưng hai dạng hay đi cùng nhau.

```csharp
var errors = validators.SelectMany(v => v.Validate(ctx)).ToList();
```

**3. CoR cổ điển "một handler xử lý":** chọn cấp duyệt hoàn tiền theo số tiền: nhân viên ≤ 500k, trưởng ca ≤ 5 triệu, quản lý cho phần còn lại. Mỗi cấp kiểm tra "mình có thẩm quyền không", không thì chuyển lên.

---

## 🛒 Áp dụng vào dự án

### Code "trước": mùi code

**C#**

```csharp
public async Task<PlaceOrderResult> PlaceOrderAsync(PlaceOrderRequest req, CancellationToken ct)
{
    var stock = await inventory.GetStockAsync(req.Lines.Select(l => l.Isbn), ct);
    foreach (var line in req.Lines)
        if (stock.GetValueOrDefault(line.Isbn) < line.Quantity)
            return PlaceOrderResult.Rejected($"Sách {line.Isbn} không đủ hàng");

    if (!settings.DisablePurchaseLimit)
    {
        var limited = await db.Books.Where(b => b.MaxPerOrder != null && req.Lines.Select(l => l.Isbn).Contains(b.Isbn))
                                    .ToDictionaryAsync(b => b.Isbn, b => b.MaxPerOrder!.Value, ct);
        foreach (var line in req.Lines)
            if (limited.TryGetValue(line.Isbn, out var max) && line.Quantity > max)
                return PlaceOrderResult.Rejected($"Sách {line.Isbn} tối đa {max} cuốn");
    }

    var total = req.Lines.Sum(l => l.UnitPrice * l.Quantity);
    if (total > 5_000_000 || await fraud.IsBlacklistedAsync(req.CustomerId, ct))
    {
        if (!settings.SaleSeason)    // mùa sale tạm tắt...
            return PlaceOrderResult.NeedsReview("Cần duyệt tay");
    }

    decimal discount = 0;
    if (req.VoucherCode is not null) { /* 30 dòng áp voucher */ }
    if (req.Lines.Sum(l => l.Quantity) >= 3) discount += 30_000;

    // ... 80 dòng tạo đơn, trừ kho, gửi email
}
```

(Bên Java, cấu trúc tương tự.)

Mùi code:
- **Method khổng lồ** trộn nhiều quy tắc nghiệp vụ không liên quan.
- **Cờ cấu hình rải trong logic** (`DisablePurchaseLimit`, `SaleSeason`).
- Thêm/bớt/đổi thứ tự một bước phải sửa method này và test lại toàn bộ.
- Không test riêng từng quy tắc được.

### Refactor bằng pattern

Mỗi quy tắc là một `IOrderStep` (dạng pipeline, async, lấy dependency qua DI). Thứ tự khai báo rõ ràng.

**C#**

```csharp
public interface IOrderStep
{
    int Order { get; }                                       // thứ tự trong chuỗi
    Task<CheckResult> InvokeAsync(OrderContext ctx, CheckDelegate next, CancellationToken ct);
}

public sealed class StockStep(IInventoryClient inventory) : IOrderStep
{
    public int Order => 100;

    public async Task<CheckResult> InvokeAsync(OrderContext ctx, CheckDelegate next, CancellationToken ct)
    {
        var stock = await inventory.GetStockAsync(ctx.Lines.Select(l => l.Isbn), ct);
        var missing = ctx.Lines.FirstOrDefault(l => stock.GetValueOrDefault(l.Isbn) < l.Quantity);
        return missing is null ? await next(ctx, ct) : new CheckResult.Rejected($"Sách {missing.Isbn} không đủ hàng");
    }
}

public sealed class FraudStep(IFraudService fraud, IOptionsMonitor<FraudOptions> options) : IOrderStep
{
    public int Order => 300;

    public async Task<CheckResult> InvokeAsync(OrderContext ctx, CheckDelegate next, CancellationToken ct)
    {
        var opt = options.CurrentValue;                       // đổi cấu hình không cần restart
        if (ctx.Total > opt.ReviewThreshold || await fraud.IsBlacklistedAsync(ctx.CustomerId, ct))
            return new CheckResult.NeedsReview("Cần duyệt tay");
        return await next(ctx, ct);
    }
}

public delegate Task<CheckResult> CheckDelegate(OrderContext ctx, CancellationToken ct);

public sealed class OrderChecker
{
    private readonly CheckDelegate _pipeline;

    public OrderChecker(IEnumerable<IOrderStep> steps)
    {
        CheckDelegate pipeline = (_, _) => Task.FromResult<CheckResult>(new CheckResult.Ok());
        foreach (var step in steps.OrderByDescending(s => s.Order))
        {
            var next = pipeline;
            pipeline = (ctx, ct) => step.InvokeAsync(ctx, next, ct);
        }
        _pipeline = pipeline;
    }

    public Task<CheckResult> CheckAsync(OrderContext ctx, CancellationToken ct) => _pipeline(ctx, ct);
}

// OrderService chỉ còn điều phối
public async Task<PlaceOrderResult> PlaceOrderAsync(PlaceOrderRequest req, CancellationToken ct)
{
    var ctx = OrderContext.From(req);
    return await checker.CheckAsync(ctx, ct) switch
    {
        CheckResult.Rejected r    => PlaceOrderResult.Rejected(r.Reason),
        CheckResult.NeedsReview r => await SaveForReviewAsync(ctx, r.Reason, ct),
        _                         => await CreateOrderAsync(ctx, ct),
    };
}
```

**Java**

```java
public interface OrderStep {
    CheckResult invoke(OrderContext ctx, CheckChain next);
}

@Component
@Order(100)
public class StockStep implements OrderStep {
    private final InventoryClient inventory;
    public StockStep(InventoryClient inventory) { this.inventory = inventory; }

    public CheckResult invoke(OrderContext ctx, CheckChain next) {
        var stock = inventory.getStock(ctx.lines().stream().map(OrderLine::isbn).toList());
        return ctx.lines().stream()
                .filter(l -> stock.getOrDefault(l.isbn(), 0) < l.quantity())
                .findFirst()
                .<CheckResult>map(l -> new CheckResult.Rejected("Sách " + l.isbn() + " không đủ hàng"))
                .orElseGet(() -> next.proceed(ctx));
    }
}

@Component
@Order(300)
@ConditionalOnProperty(name = "orders.fraud-check.enabled", havingValue = "true", matchIfMissing = true)
public class FraudStep implements OrderStep { /* ... */ }

@Component
public class OrderChecker {
    private final CheckChain pipeline;

    // Spring inject List<OrderStep> đã sắp xếp theo @Order
    public OrderChecker(List<OrderStep> steps) {
        this.pipeline = OrderPipeline.build(steps);
    }

    public CheckResult check(OrderContext ctx) { return pipeline.proceed(ctx); }
}
```

Thêm bước "mã giới thiệu": một class mới với `Order = 250`. Tắt chống gian lận mùa sale: đổi cấu hình. `OrderService` không đổi.

### Phiên bản Spring Boot & ASP.NET Core

**ASP.NET Core đăng ký:**

```csharp
builder.Services.AddScoped<IOrderStep, StockStep>();
builder.Services.AddScoped<IOrderStep, PurchaseLimitStep>();
builder.Services.AddScoped<IOrderStep, FraudStep>();
builder.Services.AddScoped<IOrderStep, PromotionStep>();
builder.Services.AddScoped<OrderChecker>();
builder.Services.Configure<FraudOptions>(builder.Configuration.GetSection("Fraud"));
```

`IEnumerable<T>` của .NET trả implementation **theo thứ tự đăng ký**; dựa vào đó cũng được, nhưng một property `Order` tường minh an toàn hơn khi đăng ký nằm rải ở nhiều file.

**Middleware chính là CoR mà bạn viết hằng ngày:**

```csharp
app.Use(async (context, next) =>
{
    if (context.Request.Headers.TryGetValue("X-Maintenance", out _) && !context.User.IsInRole("Admin"))
    {
        context.Response.StatusCode = StatusCodes.Status503ServiceUnavailable;
        return;                                   // không gọi next → dừng chuỗi
    }
    await next(context);                          // chuyển tiếp
});
```

`UseAuthentication`, `UseAuthorization`, `UseRateLimiter`, `UseExceptionHandler`: mỗi cái là một mắt xích. Thứ tự `app.Use...` **chính là** thứ tự chuỗi, và đặt sai thứ tự là lỗi kinh điển (ví dụ `UseAuthorization` trước `UseAuthentication`).

**Spring: Servlet `Filter` và Security filter chain**

```java
@Component
@Order(Ordered.HIGHEST_PRECEDENCE + 10)
public class MaintenanceFilter extends OncePerRequestFilter {
    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res, FilterChain chain)
            throws ServletException, IOException {
        if (req.getHeader("X-Maintenance") != null && !req.isUserInRole("ADMIN")) {
            res.setStatus(HttpServletResponse.SC_SERVICE_UNAVAILABLE);
            return;                                // dừng chuỗi
        }
        chain.doFilter(req, res);                  // chuyển tiếp
    }
}
```

Spring Security là một chuỗi hơn chục filter (`SecurityContextHolderFilter`, `UsernamePasswordAuthenticationFilter`, `BearerTokenAuthenticationFilter`, `AuthorizationFilter`...). Bật `logging.level.org.springframework.security=TRACE` để xem chuỗi đầy đủ. Ngoài ra `HandlerInterceptor` (Spring MVC) cũng là CoR với `preHandle` trả `false` để dừng.

> ☕ **So với Spring:** middleware ASP.NET Core và Servlet `Filter` gần như cùng một ý tưởng. Khác biệt: ASP.NET Core có **một** pipeline cho mọi thứ (auth, CORS, routing, endpoint), thứ tự nằm hết ở `Program.cs`. Spring tách thành nhiều tầng: Servlet filter (trong đó có cả chuỗi Spring Security), rồi `DispatcherServlet`, rồi `HandlerInterceptor`, rồi AOP; mỗi tầng có cách sắp thứ tự riêng (`@Order`, `SecurityFilterChain`, `InterceptorRegistry`).

**Pipeline cho handler nghiệp vụ.** Với kiến trúc command/handler, mọi command đi qua một chuỗi behavior chung (log, validate, transaction):

```csharp
// MediatR IPipelineBehavior: lưu ý MediatR chuyển sang license thương mại từ v13 (2025);
// v12 vẫn Apache-2.0. Có thể tự viết pipeline tương tự như OrderChecker ở trên.
public sealed class ValidationBehavior<TReq, TRes>(IEnumerable<IValidator<TReq>> validators)
    : IPipelineBehavior<TReq, TRes> where TReq : notnull
{
    public async Task<TRes> Handle(TReq request, RequestHandlerDelegate<TRes> next, CancellationToken ct)
    {
        var failures = validators.SelectMany(v => v.Validate(request).Errors).ToList();
        if (failures.Count > 0) throw new ValidationException(failures);
        return await next();
    }
}
```

---

## 🔍 Gặp ở đâu trong JDK/Spring & .NET

| Nền tảng | Ví dụ | Dạng |
|---|---|---|
| Java EE / Jakarta | Servlet `Filter` + `FilterChain.doFilter` | Pipeline |
| Spring | Spring Security `SecurityFilterChain` | Pipeline |
| Spring | `HandlerInterceptor`, `ClientHttpRequestInterceptor` | Pipeline |
| Spring | `HandlerExceptionResolver` (nhiều resolver, cái đầu tiên xử lý được thì dừng) | GoF cổ điển |
| JDK | `java.util.logging.Logger` chuyển log lên logger cha | GoF cổ điển |
| .NET | Middleware ASP.NET Core (`app.Use`, `RequestDelegate next`) | Pipeline |
| .NET | `DelegatingHandler` của `HttpClient` | Pipeline |
| .NET | Endpoint filter (`IEndpointFilter`), MVC filter | Pipeline |
| .NET | `IExceptionHandler` (.NET 8): nhiều handler, cái trả `true` thì dừng | GoF cổ điển |

`IExceptionHandler` và `HandlerExceptionResolver` là ví dụ rõ nhất của dạng cổ điển: mỗi handler xem exception có phải "của mình" không, nếu không thì để handler kế tiếp thử.

---

## ⚖️ Khi nào dùng / Khi nào KHÔNG dùng

**Dùng khi:**
- Một yêu cầu phải qua **nhiều bước kiểm tra/xử lý** độc lập, có thể dừng sớm, và các bước hay được thêm/bớt/đổi thứ tự.
- Cần áp dụng **mối quan tâm xuyên suốt** cho mọi request/command (auth, log, validate, transaction).
- Không biết trước handler nào sẽ xử lý yêu cầu (dạng cổ điển: exception handler, approval theo cấp).

**KHÔNG dùng khi:**
- Chỉ có 2–3 kiểm tra cố định, ít thay đổi: vài câu `if` + `return` sớm trong một method ngắn dễ đọc hơn.
- Các bước **phụ thuộc chặt** vào kết quả của nhau theo kiểu phức tạp (bước 3 cần dữ liệu bước 1 tính, bước 2 rẽ nhánh...): một method điều phối tường minh, hoặc một workflow/saga, rõ hơn một context "túi đồ" bị nhiều mắt xích sửa.
- Cần **mọi** lỗi cùng lúc (form validation): danh sách validator gom lỗi, không phải chuỗi dừng sớm.

---

## 🔄 So sánh với pattern dễ nhầm

| | Chain of Responsibility | Decorator ([bài 9](09-decorator.md)) |
|---|---|---|
| Mắt xích có thể dừng chuỗi | **Có**, là đặc điểm chính | Hiếm, gần như luôn gọi tiếp |
| Mục đích | Tìm/cho phép xử lý yêu cầu | Thêm hành vi quanh object |
| Interface | Handler riêng (`InvokeAsync(ctx, next)`) | Giống hệt component được bọc |

Middleware ASP.NET Core nằm giữa hai pattern: nó có thể dừng (CoR), và cũng hay làm việc trước/sau `next` (Decorator).

- **Command** ([bài 14](14-command.md)): yêu cầu đi qua chuỗi thường được đóng gói thành một Command.
- **Composite** ([bài 8](08-composite.md)): yêu cầu có thể đi **lên** cây theo `Parent` (tìm cấu hình ở thể loại cha gần nhất), đó cũng là CoR.
- **Mediator** ([bài 17](17-mediator.md)): MediatR là mediator (gửi request tới handler), còn pipeline behavior của nó là CoR.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Vì sao sai | Cách đúng |
|---|---|---|
| Quên gọi `next` | Chuỗi dừng âm thầm, request "biến mất" | Mỗi mắt xích phải rõ ràng: trả kết quả hoặc `return await next(...)` |
| Gọi `next` hai lần | Phần sau của chuỗi chạy hai lần (tạo đơn trùng) | Gọi đúng một lần; test cho điều này |
| Sai thứ tự (`UseAuthorization` trước `UseAuthentication`, rate limit sau xử lý nặng) | Bảo mật/hiệu năng sai | Ghi rõ thứ tự (`Order`, `@Order`), test thứ tự |
| Context bị mọi mắt xích sửa tùy ý | Khó biết ai đổi gì | Chỉ một số field được phép làm giàu; ghi lại trong context mắt xích nào đã chạy |
| Mắt xích nuốt exception | Lỗi bị che, chuỗi tiếp tục với dữ liệu sai | Để exception nổi lên, hoặc đổi thành kết quả `Rejected` rõ ràng |
| Dựng lại chuỗi ở mỗi request khi chuỗi không đổi | Lãng phí | Dựng một lần (constructor/singleton) nếu các step không giữ trạng thái theo request |
| Chuỗi singleton giữ step scoped | Captive dependency | Chuỗi cùng lifetime với step, hoặc resolve step theo scope |

---

## 💼 Câu hỏi phỏng vấn

**1. Chain of Responsibility giải quyết vấn đề gì?**
<details><summary>Đáp án</summary>

Tách người gửi yêu cầu khỏi người xử lý: yêu cầu đi qua một chuỗi handler, mỗi handler tự quyết định xử lý, chuyển tiếp, hoặc dừng. Nhờ đó các bước xử lý độc lập, thêm/bớt/đổi thứ tự không cần sửa người gửi, và từng bước test riêng được.
</details>

**2. Middleware ASP.NET Core / Servlet Filter liên quan gì tới pattern này?**
<details><summary>Đáp án</summary>

Chúng là CoR dạng pipeline. Mỗi middleware/filter nhận request và `next`/`FilterChain`; có thể xử lý rồi gọi `next` để chuyển tiếp, làm việc trước và sau `next`, hoặc không gọi `next` để dừng (trả 401, 503...). Thứ tự đăng ký là thứ tự chuỗi.
</details>

**3. CoR khác Decorator thế nào?**
<details><summary>Đáp án</summary>

Decorator có cùng interface với object được bọc và gần như luôn gọi tiếp để thêm hành vi. Handler trong CoR có thể dừng chuỗi, và mục tiêu là tìm/cho phép xử lý yêu cầu. Middleware là giao điểm của hai pattern.
</details>

**4. Thứ tự middleware sai có thể gây vấn đề gì? Cho ví dụ.**
<details><summary>Đáp án</summary>

`UseAuthorization` trước `UseAuthentication`: chưa biết user là ai đã kiểm quyền. `UseExceptionHandler` đặt sau các middleware khác: exception từ chúng không được bắt. Rate limiter đặt sau phần xử lý nặng: không bảo vệ được tài nguyên. `UseCors` sai vị trí: preflight không được xử lý.
</details>

**5. Khi nào không nên dùng CoR?**
<details><summary>Đáp án</summary>

Khi chỉ vài kiểm tra cố định (vài `if` + return sớm rõ hơn); khi các bước phụ thuộc phức tạp vào kết quả của nhau (method điều phối tường minh hoặc workflow rõ hơn); khi cần gom mọi lỗi (danh sách validator).
</details>

**6. Spring inject `List<OrderStep>` theo thứ tự nào?**
<details><summary>Đáp án</summary>

Theo `@Order` / interface `Ordered` / `@Priority` nếu có; bean không có thứ tự đứng sau. Bên .NET, `IEnumerable<T>` trả theo thứ tự đăng ký; muốn chắc chắn thì thêm property thứ tự và tự sắp xếp.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Chạy ví dụ tối giản (C# và Java), thêm `BlacklistCheck` từ chối khách trong danh sách đen, đặt nó **đầu** chuỗi. Vì sao đặt đầu chuỗi hợp lý?
2. Viết middleware ASP.NET Core / `OncePerRequestFilter` Spring thêm header `X-Request-Id` (lấy từ request nếu có, không thì sinh mới) và trả lại trong response.

**Trung bình**
3. Refactor `PlaceOrderAsync` "trước" thành `OrderChecker` + 4 step. Viết unit test riêng cho từng step với `next` giả (đếm số lần gọi), và một test kiểm tra thứ tự step.
4. Thêm cấu hình bật/tắt từng step (`Orders:Steps:Fraud:Enabled`) ở cả hai framework, đổi được lúc chạy không cần restart (`IOptionsMonitor` / `@RefreshScope` hoặc đọc lại cấu hình).

**Nâng cao**
5. Cài chuỗi duyệt hoàn tiền dạng cổ điển: nhân viên (≤ 500k), trưởng ca (≤ 5 triệu), quản lý (còn lại). Mỗi cấp ghi lại ai đã duyệt. Thêm cấp "giám đốc" cho > 50 triệu mà không sửa class cũ.
6. Viết `ValidationBehavior` và `TransactionBehavior` cho pipeline command tự viết (không dùng MediatR), áp dụng cho mọi command handler qua DI generic (`IPipelineStep<TCommand>`).

---

## 🔗 Tài liệu tham khảo

- Gamma, Helm, Johnson, Vlissides: *Design Patterns* (1994), chương Chain of Responsibility
- [Refactoring.Guru: Chain of Responsibility](https://refactoring.guru/design-patterns/chain-of-responsibility)
- [Microsoft Learn: ASP.NET Core Middleware (thứ tự middleware)](https://learn.microsoft.com/aspnet/core/fundamentals/middleware/)
- [Microsoft Learn: Handle errors, `IExceptionHandler`](https://learn.microsoft.com/aspnet/core/fundamentals/error-handling)
- [Spring Security: Architecture (FilterChain)](https://docs.spring.io/spring-security/reference/servlet/architecture.html)
- [Spring Framework: `@Order` và inject collection](https://docs.spring.io/spring-framework/reference/core/beans/annotation-config/autowired.html)
- Liên quan trong repo: [Decorator](09-decorator.md) · [ASP.NET Core bài 1: Hosting & Middleware](../08-aspnet-core/01-aspnet-core-hosting.md) · [ASP.NET Core bài 5: Error Handling](../08-aspnet-core/05-error-handling.md) · [Spring Security](../02-spring-boot/07-spring-security.md)
