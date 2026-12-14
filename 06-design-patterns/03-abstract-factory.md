# Bài 3: Abstract Factory

> Chuyên đề: Design Pattern · [← Bài trước](02-factory-method.md) · [Roadmap](ROADMAP.md) · [Bài sau →](04-builder.md)

> **Bối cảnh:** Bookstore giao hàng qua hai nhà vận chuyển GHN và GHTK. Mỗi nhà có **bộ ba** thành phần riêng: tính phí ship, gọi API tạo vận đơn, và đọc webhook trạng thái (GHN gửi `"delivered"`, GHTK gửi mã số `5`). Một hôm, đơn tạo bằng API GHN nhưng webhook lại được đọc bằng bộ chuyển mã của GHTK, và hàng trăm đơn bị đánh dấu "đã hủy". Lỗi không nằm ở từng class, mà ở chỗ **ghép nhầm các thành phần không cùng bộ**. Abstract Factory đảm bảo các thành phần đi cùng nhau luôn được tạo **cùng nhau**.

## 🎯 Mục tiêu

- Phát biểu được ý định của Abstract Factory: tạo **một họ** object liên quan mà không chỉ định class cụ thể.
- Phân biệt Abstract Factory với Factory Method ([bài 2](02-factory-method.md)).
- Cài Abstract Factory cho bộ client nhà vận chuyển, rồi đăng ký trong Spring Boot và ASP.NET Core.
- Biết khi nào một interface "gộp" (`ICarrier`) đơn giản hơn Abstract Factory.

## 🧰 Chuẩn bị

- Đã học [bài 2: Factory Method](02-factory-method.md).
- Interface, đa hình: [C# OOP](../07-csharp-core/03-oop.md), [Java OOP](../01-java-core/02-oop.md).
- DI nhiều implementation: [ASP.NET Core bài 2](../08-aspnet-core/02-dependency-injection.md), [Spring Core](../02-spring-boot/01-spring-core.md).

---

## 📚 Lý thuyết

### Vấn đề & ý tưởng

GoF: *"Cung cấp một interface để tạo các họ object liên quan hoặc phụ thuộc nhau mà không cần chỉ định class cụ thể của chúng."*

Hai từ khóa: **họ** và **phụ thuộc nhau**. Nếu chỉ cần chọn **một** object theo loại, Factory Method là đủ. Abstract Factory dùng khi phải tạo **nhiều** object, và các object đó **chỉ đúng khi đi cùng bộ**:

| Họ | Thành phần 1 | Thành phần 2 | Thành phần 3 |
|---|---|---|---|
| GHN | `GhnFeeCalculator` | `GhnShipmentApi` | `GhnStatusMapper` |
| GHTK | `GhtkFeeCalculator` | `GhtkShipmentApi` | `GhtkStatusMapper` |

Code nghiệp vụ nhận **một factory** và lấy cả bộ từ đó. Không có cách nào vô tình ghép `GhnShipmentApi` với `GhtkStatusMapper`.

Ví dụ kinh điển ngoài backend: bộ widget UI theo theme (nút, ô nhập, menu của Windows và macOS), bộ object ADO.NET theo database (connection, command, parameter của SQL Server và PostgreSQL).

### Cấu trúc

```mermaid
classDiagram
    class ICarrierFactory {
        <<interface>>
        +CreateFeeCalculator() IFeeCalculator
        +CreateShipmentApi() IShipmentApi
        +CreateStatusMapper() IStatusMapper
    }
    class GhnFactory
    class GhtkFactory
    ICarrierFactory <|.. GhnFactory
    ICarrierFactory <|.. GhtkFactory
    GhnFactory ..> GhnFeeCalculator
    GhnFactory ..> GhnShipmentApi
    GhnFactory ..> GhnStatusMapper
    GhtkFactory ..> GhtkFeeCalculator
    GhtkFactory ..> GhtkShipmentApi
    GhtkFactory ..> GhtkStatusMapper
    ShippingService --> ICarrierFactory
```

| Thành phần | Vai trò | Trong ví dụ |
|---|---|---|
| Abstract Factory | Interface khai báo các method tạo từng sản phẩm | `ICarrierFactory` |
| Concrete Factory | Tạo một họ sản phẩm cụ thể | `GhnFactory`, `GhtkFactory` |
| Abstract Product | Interface của từng loại sản phẩm | `IFeeCalculator`, `IShipmentApi`, `IStatusMapper` |
| Concrete Product | Implementation thuộc một họ | `GhnFeeCalculator`, `GhtkStatusMapper`... |
| Client | Chỉ biết các interface | `ShippingService` |

Mỗi method của Abstract Factory thực chất là một **Factory Method**. Abstract Factory là "nhiều factory method được gói chung để đảm bảo đồng bộ".

### Ví dụ tối giản

**C#**

```csharp
public enum ShipmentStatus { Created, PickedUp, Delivering, Delivered, Cancelled, Unknown }

public interface IFeeCalculator  { decimal Calculate(int weightGram, string province); }
public interface IShipmentApi    { string CreateShipment(string orderId); }
public interface IStatusMapper   { ShipmentStatus Map(string rawStatus); }

public interface ICarrierFactory
{
    IFeeCalculator CreateFeeCalculator();
    IShipmentApi CreateShipmentApi();
    IStatusMapper CreateStatusMapper();
}

// --- Họ GHN ---
sealed class GhnFeeCalculator : IFeeCalculator
{
    public decimal Calculate(int weightGram, string province) =>
        (province == "HN" ? 22_000m : 30_000m) + Math.Max(0, weightGram - 500) / 500 * 5_000m;
}
sealed class GhnShipmentApi : IShipmentApi
{
    public string CreateShipment(string orderId) => $"GHN-{orderId}";
}
sealed class GhnStatusMapper : IStatusMapper
{
    public ShipmentStatus Map(string raw) => raw switch
    {
        "ready_to_pick" => ShipmentStatus.Created,
        "picked"        => ShipmentStatus.PickedUp,
        "delivering"    => ShipmentStatus.Delivering,
        "delivered"     => ShipmentStatus.Delivered,
        "cancel"        => ShipmentStatus.Cancelled,
        _               => ShipmentStatus.Unknown
    };
}
public sealed class GhnFactory : ICarrierFactory
{
    public IFeeCalculator CreateFeeCalculator() => new GhnFeeCalculator();
    public IShipmentApi CreateShipmentApi()     => new GhnShipmentApi();
    public IStatusMapper CreateStatusMapper()   => new GhnStatusMapper();
}

// --- Họ GHTK ---
sealed class GhtkFeeCalculator : IFeeCalculator
{
    public decimal Calculate(int weightGram, string province) => 25_000m + weightGram / 1000 * 4_000m;
}
sealed class GhtkShipmentApi : IShipmentApi
{
    public string CreateShipment(string orderId) => $"S{Random.Shared.Next(100_000, 999_999)}.{orderId}";
}
sealed class GhtkStatusMapper : IStatusMapper
{
    public ShipmentStatus Map(string raw) => raw switch
    {
        "1" => ShipmentStatus.Created,
        "3" => ShipmentStatus.PickedUp,
        "4" => ShipmentStatus.Delivering,
        "5" => ShipmentStatus.Delivered,
        "-1" => ShipmentStatus.Cancelled,
        _   => ShipmentStatus.Unknown
    };
}
public sealed class GhtkFactory : ICarrierFactory
{
    public IFeeCalculator CreateFeeCalculator() => new GhtkFeeCalculator();
    public IShipmentApi CreateShipmentApi()     => new GhtkShipmentApi();
    public IStatusMapper CreateStatusMapper()   => new GhtkStatusMapper();
}

// --- Client: chỉ biết interface ---
public sealed class ShippingService(ICarrierFactory carrier)
{
    public (string TrackingCode, decimal Fee) Ship(string orderId, int weightGram, string province)
    {
        var fee  = carrier.CreateFeeCalculator().Calculate(weightGram, province);
        var code = carrier.CreateShipmentApi().CreateShipment(orderId);
        return (code, fee);
    }

    public ShipmentStatus OnWebhook(string rawStatus) => carrier.CreateStatusMapper().Map(rawStatus);
}

// Dùng
var ghn = new ShippingService(new GhnFactory());
Console.WriteLine(ghn.Ship("A1001", 1200, "HN"));   // (GHN-A1001, 27000)
Console.WriteLine(ghn.OnWebhook("delivered"));        // Delivered
```

**Java**

```java
public enum ShipmentStatus { CREATED, PICKED_UP, DELIVERING, DELIVERED, CANCELLED, UNKNOWN }

public interface FeeCalculator { BigDecimal calculate(int weightGram, String province); }
public interface ShipmentApi   { String createShipment(String orderId); }
public interface StatusMapper  { ShipmentStatus map(String rawStatus); }

public interface CarrierFactory {
    FeeCalculator createFeeCalculator();
    ShipmentApi createShipmentApi();
    StatusMapper createStatusMapper();
}

// --- Họ GHN ---
final class GhnFeeCalculator implements FeeCalculator {
    public BigDecimal calculate(int weightGram, String province) {
        long base = province.equals("HN") ? 22_000 : 30_000;
        return BigDecimal.valueOf(base + Math.max(0, weightGram - 500) / 500 * 5_000L);
    }
}
final class GhnShipmentApi implements ShipmentApi {
    public String createShipment(String orderId) { return "GHN-" + orderId; }
}
final class GhnStatusMapper implements StatusMapper {
    public ShipmentStatus map(String raw) {
        return switch (raw) {
            case "ready_to_pick" -> ShipmentStatus.CREATED;
            case "picked"        -> ShipmentStatus.PICKED_UP;
            case "delivering"    -> ShipmentStatus.DELIVERING;
            case "delivered"     -> ShipmentStatus.DELIVERED;
            case "cancel"        -> ShipmentStatus.CANCELLED;
            default              -> ShipmentStatus.UNKNOWN;
        };
    }
}
public final class GhnFactory implements CarrierFactory {
    public FeeCalculator createFeeCalculator() { return new GhnFeeCalculator(); }
    public ShipmentApi createShipmentApi()     { return new GhnShipmentApi(); }
    public StatusMapper createStatusMapper()   { return new GhnStatusMapper(); }
}

// --- Họ GHTK: tương tự, StatusMapper đọc mã "1", "3", "4", "5", "-1" ---
public final class GhtkFactory implements CarrierFactory {
    public FeeCalculator createFeeCalculator() { return new GhtkFeeCalculator(); }
    public ShipmentApi createShipmentApi()     { return new GhtkShipmentApi(); }
    public StatusMapper createStatusMapper()   { return new GhtkStatusMapper(); }
}

// --- Client ---
public final class ShippingService {
    private final CarrierFactory carrier;
    public ShippingService(CarrierFactory carrier) { this.carrier = carrier; }

    public record Shipped(String trackingCode, BigDecimal fee) {}

    public Shipped ship(String orderId, int weightGram, String province) {
        var fee  = carrier.createFeeCalculator().calculate(weightGram, province);
        var code = carrier.createShipmentApi().createShipment(orderId);
        return new Shipped(code, fee);
    }

    public ShipmentStatus onWebhook(String rawStatus) { return carrier.createStatusMapper().map(rawStatus); }
}
```

### Các biến thể

**1. Factory trả instance dùng chung thay vì `new` mỗi lần.** Sản phẩm stateless (mapper, calculator) thì factory có thể tạo một lần rồi trả lại; sản phẩm giữ kết nối (API client) càng nên dùng chung.

**2. Factory có "danh tính".** Thêm property `Code` (`"GHN"`, `"GHTK"`) để chọn factory theo dữ liệu lúc chạy, giống registry ở [bài 2](02-factory-method.md). Đây là dạng phổ biến nhất trong backend: **Factory Method chọn Abstract Factory**.

**3. Gộp thành một interface.** Nếu ba "sản phẩm" luôn được dùng qua cùng một object và không cần tách, có thể gộp thành `ICarrier` với ba method. Xem mục "Khi nào KHÔNG dùng".

---

## 🛒 Áp dụng vào dự án

### Code "trước": mùi code

**C#**

```csharp
public class ShippingService(GhnClient ghn, GhtkClient ghtk)
{
    public async Task<string> CreateShipmentAsync(Order order)
    {
        if (order.Carrier == "GHN")
            return await ghn.CreateOrderAsync(order.Id, order.WeightGram, order.Province);
        else if (order.Carrier == "GHTK")
            return await ghtk.SubmitAsync(order.Id.ToString(), order.WeightGram / 1000.0, order.Province);
        throw new NotSupportedException(order.Carrier);
    }

    public decimal CalculateFee(string carrier, int weightGram, string province) =>
        carrier == "GHN" ? GhnPricing.Calc(weightGram, province) : GhtkPricing.Calc(weightGram, province);

    public ShipmentStatus MapStatus(string carrier, string raw)
    {
        // Ai đó copy-paste nhánh và quên đổi điều kiện:
        if (carrier == "GHN") return GhtkStatus.Parse(raw);   // 🐛 nhầm bộ
        return GhtkStatus.Parse(raw);
    }
}
```

**Java**

```java
@Service
public class ShippingService {
    private final GhnClient ghn;
    private final GhtkClient ghtk;
    // constructor...

    public String createShipment(Order order) {
        return switch (order.carrier()) {
            case "GHN"  -> ghn.createOrder(order.id(), order.weightGram(), order.province());
            case "GHTK" -> ghtk.submit(order.id().toString(), order.weightGram() / 1000.0, order.province());
            default -> throw new UnsupportedOperationException(order.carrier());
        };
    }

    public BigDecimal calculateFee(String carrier, int weightGram, String province) {
        return carrier.equals("GHN") ? GhnPricing.calc(weightGram, province) : GhtkPricing.calc(weightGram, province);
    }

    public ShipmentStatus mapStatus(String carrier, String raw) {
        return GhtkStatus.parse(raw);   // 🐛 quên mất GHN
    }
}
```

Mùi code:
- **Cùng một câu hỏi "nhà vận chuyển nào?" bị hỏi lại ở mỗi method.** Ba chỗ `if/switch` phải luôn khớp nhau, và chỉ cần một chỗ sai là ghép nhầm bộ.
- Thêm ViettelPost phải sửa **mọi** method trong class.
- `ShippingService` phụ thuộc vào **mọi** client cụ thể, test phải dựng đủ cả hai.

### Refactor bằng pattern

Mỗi nhà vận chuyển là một factory có mã định danh. Câu hỏi "nhà nào?" được trả lời **đúng một lần**, sau đó mọi thứ lấy từ cùng một factory.

**C#**

```csharp
public interface ICarrierFactory
{
    string Code { get; }                       // "GHN", "GHTK"
    IFeeCalculator FeeCalculator { get; }
    IShipmentApi ShipmentApi { get; }
    IStatusMapper StatusMapper { get; }
}

public sealed class GhnFactory(GhnClient client) : ICarrierFactory
{
    public string Code => "GHN";
    public IFeeCalculator FeeCalculator { get; } = new GhnFeeCalculator();
    public IShipmentApi ShipmentApi { get; } = new GhnShipmentApi(client);
    public IStatusMapper StatusMapper { get; } = new GhnStatusMapper();
}

public sealed class CarrierRegistry(IEnumerable<ICarrierFactory> factories)
{
    private readonly Dictionary<string, ICarrierFactory> _byCode =
        factories.ToDictionary(f => f.Code, StringComparer.OrdinalIgnoreCase);

    public ICarrierFactory For(string code) =>
        _byCode.TryGetValue(code, out var f) ? f : throw new NotSupportedException($"Nhà vận chuyển {code} chưa hỗ trợ");
}

public sealed class ShippingService(CarrierRegistry carriers)
{
    public async Task<ShipmentResult> ShipAsync(Order order, CancellationToken ct)
    {
        var carrier = carriers.For(order.Carrier);   // hỏi đúng một lần
        var fee  = carrier.FeeCalculator.Calculate(order.WeightGram, order.Province);
        var code = await carrier.ShipmentApi.CreateShipmentAsync(order, ct);
        return new ShipmentResult(code, fee);
    }

    public ShipmentStatus OnWebhook(string carrierCode, string rawStatus) =>
        carriers.For(carrierCode).StatusMapper.Map(rawStatus);
}
```

**Java**

```java
public interface CarrierFactory {
    String code();
    FeeCalculator feeCalculator();
    ShipmentApi shipmentApi();
    StatusMapper statusMapper();
}

@Component
public class GhnFactory implements CarrierFactory {
    private final FeeCalculator fee = new GhnFeeCalculator();
    private final StatusMapper mapper = new GhnStatusMapper();
    private final ShipmentApi api;

    public GhnFactory(GhnClient client) { this.api = new GhnShipmentApi(client); }

    public String code() { return "GHN"; }
    public FeeCalculator feeCalculator() { return fee; }
    public ShipmentApi shipmentApi() { return api; }
    public StatusMapper statusMapper() { return mapper; }
}

@Component
public class CarrierRegistry {
    private final Map<String, CarrierFactory> byCode;

    public CarrierRegistry(List<CarrierFactory> factories) {
        this.byCode = factories.stream()
                .collect(Collectors.toUnmodifiableMap(f -> f.code().toUpperCase(), Function.identity()));
    }

    public CarrierFactory forCode(String code) {
        var f = byCode.get(code.toUpperCase());
        if (f == null) throw new UnsupportedOperationException("Nhà vận chuyển " + code + " chưa hỗ trợ");
        return f;
    }
}

@Service
public class ShippingService {
    private final CarrierRegistry carriers;
    public ShippingService(CarrierRegistry carriers) { this.carriers = carriers; }

    public ShipmentResult ship(Order order) {
        var carrier = carriers.forCode(order.carrier());
        var fee  = carrier.feeCalculator().calculate(order.weightGram(), order.province());
        var code = carrier.shipmentApi().createShipment(order);
        return new ShipmentResult(code, fee);
    }

    public ShipmentStatus onWebhook(String carrierCode, String rawStatus) {
        return carriers.forCode(carrierCode).statusMapper().map(rawStatus);
    }
}
```

Thêm ViettelPost: viết `ViettelPostFactory` cùng ba sản phẩm của nó, đăng ký. `ShippingService` không đổi. Test `ShippingService` với một `FakeCarrierFactory` duy nhất.

> 📝 Ở đây sản phẩm được tạo sẵn trong constructor và trả qua property (biến thể 1). Vì GHN/GHTK client là stateless và dùng chung được, không cần `Create...()` mỗi lần.

### Phiên bản Spring Boot & ASP.NET Core

**ASP.NET Core:** mỗi nhà vận chuyển có `HttpClient` cấu hình riêng (base URL, token), nên đăng ký typed client cho từng nhà rồi đăng ký factory.

```csharp
builder.Services.AddHttpClient<GhnClient>(c =>
{
    c.BaseAddress = new Uri(builder.Configuration["Carriers:Ghn:BaseUrl"]!);
    c.DefaultRequestHeaders.Add("Token", builder.Configuration["Carriers:Ghn:Token"]);
});
builder.Services.AddHttpClient<GhtkClient>(c =>
{
    c.BaseAddress = new Uri(builder.Configuration["Carriers:Ghtk:BaseUrl"]!);
    c.DefaultRequestHeaders.Add("Token", builder.Configuration["Carriers:Ghtk:Token"]);
});

// Typed client có lifetime transient → factory nên là transient/scoped, KHÔNG singleton
builder.Services.AddTransient<ICarrierFactory, GhnFactory>();
builder.Services.AddTransient<ICarrierFactory, GhtkFactory>();
builder.Services.AddScoped<CarrierRegistry>();
builder.Services.AddScoped<ShippingService>();

app.MapPost("/webhooks/{carrier}", (string carrier, WebhookPayload body, ShippingService shipping) =>
{
    var status = shipping.OnWebhook(carrier, body.Status);
    // cập nhật đơn hàng...
    return Results.Ok();
});
```

Chi tiết typed client, retry và timeout ở [ASP.NET Core bài 10](../08-aspnet-core/10-httpclient-resilience.md).

**Spring Boot:** mỗi factory là một `@Component`, `CarrierRegistry` nhận `List<CarrierFactory>`. Muốn bật/tắt từng nhà theo cấu hình:

```java
@Component
@ConditionalOnProperty(name = "carriers.ghtk.enabled", havingValue = "true")
public class GhtkFactory implements CarrierFactory { /* ... */ }
```

> ☕ **So với Spring:** `@ConditionalOnProperty` cho phép bật/tắt cả một họ sản phẩm chỉ bằng cấu hình. ASP.NET Core không có annotation tương đương; ta viết `if` ngay lúc đăng ký: `if (builder.Configuration.GetValue<bool>("Carriers:Ghtk:Enabled")) builder.Services.AddTransient<ICarrierFactory, GhtkFactory>();`. Đơn giản và dễ đọc vì `Program.cs` là code thường.

---

## 🔍 Gặp ở đâu trong JDK/Spring & .NET

| Nền tảng | Ví dụ | Họ sản phẩm |
|---|---|---|
| .NET | `DbProviderFactory` (`SqlClientFactory`, `NpgsqlFactory`) | `CreateConnection()`, `CreateCommand()`, `CreateParameter()`: connection, command, parameter cùng một database |
| JDK | `DocumentBuilderFactory`, `TransformerFactory`, `XPathFactory` | Chọn implementation XML theo cấu hình hệ thống |
| JDK | `javax.sql.DataSource` + JDBC `Connection` | `Connection` tạo `Statement`, `PreparedStatement` cùng driver |
| Spring | `ConnectionFactory` (JMS / R2DBC) | Tạo connection, session cùng một broker/driver |
| Classic | Bộ widget Swing Look-and-Feel | Nút, menu, thanh cuộn cùng một theme |

`DbProviderFactory` là ví dụ chuẩn nhất: trộn `SqlConnection` với `NpgsqlCommand` không chạy được, nên ADO.NET cung cấp factory để lấy cả bộ từ cùng một provider.

---

## ⚖️ Khi nào dùng / Khi nào KHÔNG dùng

**Dùng khi:**
- Có **nhiều loại object** phải dùng **cùng bộ**, và ghép nhầm bộ là lỗi thật (nhà vận chuyển, cổng thanh toán có cả API lẫn webhook verifier, database provider).
- Cần đổi **cả họ** cùng lúc theo cấu hình hoặc theo dữ liệu (tenant A dùng GHN, tenant B dùng GHTK).
- Các sản phẩm thực sự là những object **riêng biệt** được truyền đi những nơi khác nhau (mapper dùng ở webhook handler, calculator dùng ở giỏ hàng).

**KHÔNG dùng khi:**
- Chỉ có **một** loại sản phẩm: Factory Method ([bài 2](02-factory-method.md)) là đủ.
- Chỉ có **một** họ và không có kế hoạch thêm: inject thẳng các class.
- Ba "sản phẩm" luôn được dùng cùng một chỗ: gộp thành **một interface** `ICarrier { CalculateFee; CreateShipmentAsync; MapStatus }`. Mỗi nhà vận chuyển là một class (thực chất là một Adapter, [bài 6](06-adapter.md)). Ít class hơn, vẫn đảm bảo đồng bộ vì cả ba method nằm trong cùng object. **Trong backend, đây thường là lựa chọn tốt hơn**; chỉ tách thành Abstract Factory khi từng phần lớn lên đủ để thành class riêng.

---

## 🔄 So sánh với pattern dễ nhầm

| | Factory Method | Abstract Factory |
|---|---|---|
| Tạo ra | Một sản phẩm | Một họ sản phẩm |
| Cơ chế (GoF) | Kế thừa: lớp con override một method | Composition: client giữ một object factory |
| Thêm **họ** mới | Thêm một lớp con | Thêm một concrete factory + các sản phẩm của nó (dễ) |
| Thêm **loại sản phẩm** mới | n/a | Sửa interface factory và **mọi** concrete factory (khó) |

Điểm cuối rất quan trọng: Abstract Factory dễ mở rộng theo chiều "thêm nhà vận chuyển", nhưng khó mở rộng theo chiều "thêm loại sản phẩm" (ví dụ thêm `IReturnApi` cho hàng hoàn). Chọn pattern khi bạn biết chiều nào sẽ thay đổi nhiều hơn.

- **Builder** ([bài 4](04-builder.md)): tạo **một** object phức tạp qua nhiều bước; Abstract Factory tạo **nhiều** object, mỗi object một bước.
- **Bridge** ([bài 7](07-bridge.md)): Abstract Factory hay được dùng để tạo đúng phần "implementation" cho một Bridge.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Vì sao sai | Cách đúng |
|---|---|---|
| Client vẫn tự `new GhnStatusMapper()` ở một góc nào đó | Phá vỡ đảm bảo "cùng bộ" | Mọi sản phẩm chỉ lấy qua factory; để class sản phẩm `internal` / package-private |
| Factory singleton giữ typed `HttpClient` | Typed client là transient; giữ mãi thì handler không được xoay vòng (DNS cũ) | Factory transient/scoped, hoặc inject `IHttpClientFactory` |
| Interface factory có 10 method, mỗi họ chỉ implement 6, còn lại ném `NotImplementedException` | Vi phạm LSP và ISP | Tách nhỏ interface, hoặc xem lại: có thật là cùng một họ không? |
| Chọn factory bằng `switch` lặp ở nhiều nơi | Quay lại đúng mùi code ban đầu | Một registry duy nhất (`CarrierRegistry`) |
| Lưu mã nhà vận chuyển dạng chuỗi tự do trong DB | `"ghn"`, `"GHN "` không khớp | So sánh không phân biệt hoa thường, trim, hoặc dùng enum/bảng tham chiếu |

**Best practices:**
- Bắt đầu bằng một interface gộp (`ICarrier`). Tách thành Abstract Factory khi các phần cần được truyền đi độc lập.
- Mỗi họ để trong một namespace/package riêng (`Shipping.Ghn`, `shipping.ghtk`), chỉ public factory.
- Viết **contract test** chung chạy với mọi factory: cùng một bộ test, mỗi nhà vận chuyển phải pass.

---

## 💼 Câu hỏi phỏng vấn

**1. Abstract Factory khác Factory Method thế nào?**
<details><summary>Đáp án</summary>

Factory Method tạo **một** sản phẩm, theo GoF dựa vào kế thừa (lớp con override method tạo). Abstract Factory tạo **một họ** sản phẩm liên quan, client giữ một object factory (composition) và lấy mọi sản phẩm từ đó, đảm bảo chúng cùng bộ. Mỗi method trong Abstract Factory thường chính là một Factory Method.
</details>

**2. Abstract Factory giải quyết vấn đề cụ thể nào?**
<details><summary>Đáp án</summary>

Đảm bảo **tính nhất quán** giữa các object phải đi cùng nhau, và cho phép đổi cả họ cùng lúc. Ví dụ: API client và webhook mapper của cùng một nhà vận chuyển; connection, command, parameter của cùng một database (`DbProviderFactory`). Không có pattern, các `if/switch` chọn loại bị lặp ở nhiều nơi và dễ lệch nhau.
</details>

**3. Nhược điểm lớn nhất của Abstract Factory?**
<details><summary>Đáp án</summary>

Thêm **loại sản phẩm** mới rất tốn: phải sửa interface factory và mọi concrete factory. Pattern dễ mở rộng theo chiều "thêm họ" nhưng khó theo chiều "thêm sản phẩm". Ngoài ra số class tăng nhanh (số họ × số sản phẩm).
</details>

**4. Kể ví dụ Abstract Factory trong .NET hoặc JDK.**
<details><summary>Đáp án</summary>

.NET: `DbProviderFactory` (`SqlClientFactory.Instance`, `NpgsqlFactory.Instance`) với `CreateConnection`, `CreateCommand`, `CreateParameter`. JDK: `DocumentBuilderFactory`, `TransformerFactory`; JDBC `Connection` tạo `Statement` và `PreparedStatement` cùng driver. Spring: `ConnectionFactory` của JMS/R2DBC.
</details>

**5. Khi nào nên dùng một interface gộp thay vì Abstract Factory?**
<details><summary>Đáp án</summary>

Khi các "sản phẩm" luôn được dùng cùng nhau qua một object và không cần truyền riêng. Một interface `ICarrier` với ba method vẫn đảm bảo đồng bộ (cả ba nằm trong một class), ít class hơn, dễ đọc hơn. Tách thành Abstract Factory khi từng phần lớn lên, cần dùng ở những nơi khác nhau, hoặc cần thay riêng trong test.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Viết đủ họ GHTK cho ví dụ tối giản (cả C# và Java) và chạy `ShippingService` với cả hai factory.
2. Viết một test duy nhất (contract test) nhận `ICarrierFactory` làm tham số và kiểm tra: phí ship luôn > 0, mapper trả `Unknown` cho trạng thái lạ. Chạy test cho cả GHN và GHTK.

**Trung bình**
3. Thêm nhà vận chuyển ViettelPost mà không sửa `ShippingService`. Đăng ký có điều kiện theo cấu hình (`carriers.viettelpost.enabled`) ở cả Spring và ASP.NET Core.
4. Viết lại cùng bài toán theo cách interface gộp `ICarrier`. So sánh số class, số dòng, và độ dễ test với bản Abstract Factory.

**Nâng cao**
5. Thêm loại sản phẩm thứ tư `IReturnApi` (tạo đơn hoàn hàng), nhưng GHTK chưa hỗ trợ hoàn hàng qua API. Thiết kế sao cho không phải ném `NotImplementedException` (gợi ý: tách interface theo khả năng, `ICarrierFactory` + `ISupportsReturns`, kiểm tra bằng `is` / `instanceof`).
6. Mỗi tenant chọn nhà vận chuyển riêng (lưu trong DB). Thiết kế `ICarrierResolver.ForTenantAsync(tenantId)` có cache, và giải thích lifetime của từng thành phần.

---

## 🔗 Tài liệu tham khảo

- Gamma, Helm, Johnson, Vlissides: *Design Patterns* (1994), chương Abstract Factory
- [Refactoring.Guru: Abstract Factory](https://refactoring.guru/design-patterns/abstract-factory)
- [Microsoft Learn: DbProviderFactories](https://learn.microsoft.com/dotnet/framework/data/adonet/obtaining-a-dbproviderfactory)
- [Microsoft Learn: Typed clients với IHttpClientFactory](https://learn.microsoft.com/dotnet/core/extensions/httpclient-factory#typed-clients)
- [Spring Boot: Conditional annotations](https://docs.spring.io/spring-boot/reference/features/developing-auto-configuration.html#features.developing-auto-configuration.condition-annotations)
- Liên quan trong repo: [Factory Method](02-factory-method.md) · [Adapter](06-adapter.md) · [ASP.NET Core bài 10: HttpClient](../08-aspnet-core/10-httpclient-resilience.md)
