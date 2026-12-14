# Bài 6: Adapter (Bộ chuyển đổi) ⭐

> Chuyên đề: Design Pattern · [← Bài trước](05-prototype.md) · [Roadmap](ROADMAP.md) · [Bài sau →](07-bridge.md)

> **Bối cảnh:** Bookstore bắt đầu nhận thanh toán online qua **VNPay**, vài tháng sau thêm **MoMo**. Mỗi nhà cung cấp có SDK/API riêng: VNPay dựng URL có chữ ký HMAC và tính tiền theo đơn vị "x100", MoMo gọi HTTP JSON và trả `resultCode` dạng số. Lần đầu tích hợp, đội dev viết thẳng code VNPay vào `CheckoutService`. Đến khi thêm MoMo, `CheckoutService` thành một khối `if (method == "VNPAY") ... else if (method == "MOMO") ...` dài 300 dòng, đầy tên field kiểu `vnp_TxnRef`, `partnerCode`. Muốn thêm ZaloPay thì phải sửa lại đúng class quan trọng nhất hệ thống. **Adapter** giải quyết việc này: nghiệp vụ chỉ nói chuyện với một interface `PaymentGateway` do ta định nghĩa, mỗi nhà cung cấp có một lớp "phiên dịch" riêng.

## 🎯 Mục tiêu

- Hiểu Adapter giải quyết vấn đề gì: **làm cho một interface có sẵn (không sửa được) khớp với interface mà code của ta mong đợi**.
- Phân biệt **object adapter** (composition) và **class adapter** (kế thừa), biết vì sao gần như luôn chọn object adapter.
- Áp dụng Adapter để bọc SDK/API thanh toán bên thứ ba sau một interface chung, kèm phiên bản Spring Boot và ASP.NET Core.
- Nhận ra Adapter trong JDK/Spring (`Arrays.asList`, `InputStreamReader`, `HandlerAdapter`) và .NET (`StreamReader`, typed `HttpClient`).
- Phân biệt Adapter với Decorator, Facade, Proxy, Bridge.

## 🧰 Chuẩn bị

- Interface, composition over inheritance: [C# bài 3b: SOLID](../07-csharp-core/03b-solid.md) (đặc biệt DIP), [Java bài 2: OOP](../01-java-core/02-oop.md).
- DI và đăng ký nhiều implementation: [ASP.NET Core bài 2](../08-aspnet-core/02-dependency-injection.md), [Spring Core](../02-spring-boot/01-spring-core.md).
- Typed `HttpClient`: [ASP.NET Core bài 10](../08-aspnet-core/10-httpclient-resilience.md).
- Lambda/delegate (cho biến thể "function adapter"): [C# bài 9](../07-csharp-core/09-delegate-lambda-event.md), [Java bài 9](../01-java-core/09-lambda.md).

---

## 📚 Lý thuyết

### Vấn đề & ý tưởng

Định nghĩa của GoF:

> *"Convert the interface of a class into another interface clients expect. Adapter lets classes work together that couldn't otherwise because of incompatible interfaces."*

Tình huống điển hình trong backend:

- Code nghiệp vụ cần một khả năng (thanh toán, gửi SMS, lưu file, tra phí ship).
- Khả năng đó **đã có sẵn** ở một thư viện/SDK/API bên ngoài, hoặc ở module legacy, nhưng **hình dạng** không khớp: tên method khác, kiểu dữ liệu khác (tiền `long` x100 thay vì `decimal`), cách báo lỗi khác (mã `"00"`/`"24"` thay vì exception), sync/async khác.
- Ta **không sửa được** phía bên kia (code của vendor) và **không muốn** để chi tiết của họ lan vào nghiệp vụ.

Ý tưởng: viết một lớp nhỏ **implement interface của ta** và **bên trong gọi sang interface của họ**, chuyển đổi tham số, kết quả và lỗi. Giống củ sạc du lịch: ổ cắm (vendor) và phích cắm (code của ta) giữ nguyên, chỉ cần một đầu chuyển ở giữa.

Điểm quan trọng mà nhiều người bỏ qua: **interface đích (target) do phía nghiệp vụ định nghĩa**, theo ngôn ngữ của nghiệp vụ (`CreatePayment`, `ParseCallback`), chứ không sao chép API của vendor (`AddRequestData`, `CreateRequestUrl`). Đây chính là DIP: abstraction thuộc về tầng cấp cao.

### Cấu trúc

```mermaid
classDiagram
    class Client {
        +Checkout()
    }
    class PaymentGateway {
        <<interface>>
        +charge(orderId, amount) PaymentResult
    }
    class VnPayAdapter {
        -VnPayClient client
        +charge(orderId, amount) PaymentResult
    }
    class VnPayClient {
        +createPaymentUrl(fields) String
    }
    Client --> PaymentGateway
    PaymentGateway <|.. VnPayAdapter
    VnPayAdapter --> VnPayClient : delegate
```

| Vai trò | Trong ví dụ | Trách nhiệm |
|---|---|---|
| **Target** | `PaymentGateway` | Interface mà client mong đợi, do phía ta định nghĩa |
| **Client** | `CheckoutService` | Chỉ biết Target, không biết vendor |
| **Adaptee** | `VnPayClient` (SDK) | Lớp có sẵn, interface không khớp, không sửa được |
| **Adapter** | `VnPayAdapter` | Implement Target, giữ tham chiếu Adaptee, chuyển đổi dữ liệu và lỗi |

### Ví dụ tối giản

`VnPayClient` dưới đây là **SDK giả lập** để minh họa: tên field `vnp_TxnRef`, `vnp_Amount` (đơn vị x100) theo tài liệu tích hợp VNPay, còn class và method là tự đặt.

**C#**

```csharp
// Target: do phía nghiệp vụ định nghĩa
public interface IPaymentGateway
{
    PaymentResult Charge(string orderId, decimal amountVnd);
}

public record PaymentResult(bool Success, string RedirectUrl);

// Adaptee: "SDK" của vendor, không sửa được
public sealed class VnPayClient
{
    public string CreatePaymentUrl(SortedDictionary<string, string> fields) =>
        "https://sandbox.vnpay.example/pay?" +
        string.Join("&", fields.Select(f => $"{f.Key}={Uri.EscapeDataString(f.Value)}"));
}

// Adapter: implement Target, bên trong gọi Adaptee
public sealed class VnPayAdapter(VnPayClient client) : IPaymentGateway
{
    public PaymentResult Charge(string orderId, decimal amountVnd)
    {
        var fields = new SortedDictionary<string, string>
        {
            ["vnp_TxnRef"]   = orderId,
            ["vnp_Amount"]   = ((long)(amountVnd * 100)).ToString(), // VNPay: số tiền x100
            ["vnp_CurrCode"] = "VND",
        };
        return new PaymentResult(true, client.CreatePaymentUrl(fields));
    }
}

// Client: chỉ biết IPaymentGateway
public sealed class CheckoutService(IPaymentGateway gateway)
{
    public string StartPayment(string orderId, decimal total) =>
        gateway.Charge(orderId, total).RedirectUrl;
}

// Dùng:
// var checkout = new CheckoutService(new VnPayAdapter(new VnPayClient()));
// Console.WriteLine(checkout.StartPayment("ORD-1001", 250_000m));
```

**Java**

```java
// Target
public interface PaymentGateway {
    PaymentResult charge(String orderId, BigDecimal amountVnd);
}

public record PaymentResult(boolean success, String redirectUrl) {}

// Adaptee: "SDK" của vendor
public final class VnPayClient {
    public String createPaymentUrl(SortedMap<String, String> fields) {
        return "https://sandbox.vnpay.example/pay?" + fields.entrySet().stream()
            .map(e -> e.getKey() + "=" + URLEncoder.encode(e.getValue(), StandardCharsets.UTF_8))
            .collect(Collectors.joining("&"));
    }
}

// Adapter
public final class VnPayAdapter implements PaymentGateway {
    private final VnPayClient client;

    public VnPayAdapter(VnPayClient client) { this.client = client; }

    @Override
    public PaymentResult charge(String orderId, BigDecimal amountVnd) {
        SortedMap<String, String> fields = new TreeMap<>();
        fields.put("vnp_TxnRef", orderId);
        fields.put("vnp_Amount", amountVnd.multiply(BigDecimal.valueOf(100)).toBigInteger().toString());
        fields.put("vnp_CurrCode", "VND");
        return new PaymentResult(true, client.createPaymentUrl(fields));
    }
}

// Client
public final class CheckoutService {
    private final PaymentGateway gateway;

    public CheckoutService(PaymentGateway gateway) { this.gateway = gateway; }

    public String startPayment(String orderId, BigDecimal total) {
        return gateway.charge(orderId, total).redirectUrl();
    }
}
```

Adapter "mỏng": không có logic nghiệp vụ, chỉ **dịch** tên, kiểu dữ liệu, đơn vị. Nếu thấy adapter bắt đầu tính khuyến mãi hay kiểm tra tồn kho thì nó đang làm sai việc.

### Các biến thể

**1. Object adapter (composition): mặc định nên dùng**

Như ví dụ trên: adapter **chứa** adaptee qua constructor. Ưu điểm: adaptee có thể là bất kỳ subclass nào, inject được (mock trong test), một adapter bọc được nhiều adaptee.

**2. Class adapter (kế thừa)**

Adapter **kế thừa** adaptee và implement target. Trong C++ dùng đa kế thừa; với C#/Java chỉ làm được khi adaptee là class không `sealed`/`final`:

**C#**

```csharp
public class LegacyVnPayClient                     // không sealed
{
    public string CreatePaymentUrl(SortedDictionary<string, string> fields) => "...";
}

public sealed class VnPayClassAdapter : LegacyVnPayClient, IPaymentGateway
{
    public PaymentResult Charge(string orderId, decimal amountVnd) =>
        new(true, CreatePaymentUrl(new() { ["vnp_TxnRef"] = orderId }));
}
```

**Java**

```java
public class LegacyVnPayClient {
    public String createPaymentUrl(SortedMap<String, String> fields) { return "..."; }
}

public final class VnPayClassAdapter extends LegacyVnPayClient implements PaymentGateway {
    @Override
    public PaymentResult charge(String orderId, BigDecimal amountVnd) {
        return new PaymentResult(true, createPaymentUrl(new TreeMap<>(Map.of("vnp_TxnRef", orderId))));
    }
}
```

Nhược điểm: adapter **lộ toàn bộ public API của adaptee** (client có thể gọi thẳng `CreatePaymentUrl`), dính chặt vào một class cụ thể, không thay được trong test. Chỉ dùng khi cần override method `protected` của adaptee.

**3. Function adapter: lambda thay cho class**

Khi target chỉ có **một method**, lambda/method reference chính là adapter, không cần class riêng:

**C#**

```csharp
// Target là delegate
public delegate decimal ShippingFeeQuote(string province, int weightGrams);

public sealed class LegacyShippingApi   // trả phí theo "nghìn đồng", tham số kg
{
    public int GetFeeInThousands(double weightKg, string provinceCode) => weightKg > 1 ? 35 : 22;
}

// Lambda đóng vai adapter: đổi gram → kg, nghìn đồng → đồng
var legacy = new LegacyShippingApi();
ShippingFeeQuote quote = (province, grams) => legacy.GetFeeInThousands(grams / 1000.0, province) * 1000m;
```

**Java**

```java
@FunctionalInterface
public interface ShippingFeeQuote {
    BigDecimal quote(String province, int weightGrams);
}

LegacyShippingApi legacy = new LegacyShippingApi();
ShippingFeeQuote quote = (province, grams) ->
    BigDecimal.valueOf(legacy.getFeeInThousands(grams / 1000.0, province) * 1000L);
```

**4. Two-way adapter**: implement cả hai interface để hai hệ thống cùng dùng một đối tượng (hữu ích khi migrate dần từ module cũ sang mới). Hiếm gặp, dễ rối.

**5. Anti-Corruption Layer (DDD)**: phiên bản "quy mô lớn" của Adapter. Khi tích hợp với cả một hệ thống khác (ERP, hệ thống kho cũ), ta dựng một lớp gồm nhiều adapter + translator để model của hệ thống kia không "ăn mòn" domain model của ta.

> ☕ **So với Java:** trong Java cũ (Swing/AWT), "adapter class" như `MouseAdapter`, `WindowAdapter` là **một khái niệm khác**: abstract class implement sẵn mọi method của listener bằng thân rỗng để bạn chỉ override method cần. Đó là tiện ích tránh viết method rỗng, không phải GoF Adapter. Từ Java 8, `default` method trong interface làm việc này gọn hơn; C# 8+ cũng có default interface method nhưng ít dùng cho mục đích này.

---

## 🛒 Áp dụng vào dự án

### Code "trước": mùi code

**C#**

```csharp
public sealed class CheckoutService(HttpClient http, IConfiguration config, IOrderRepository orders)
{
    public async Task<string> StartPaymentAsync(Order order, string method, CancellationToken ct)
    {
        if (method == "VNPAY")
        {
            var fields = new SortedDictionary<string, string>
            {
                ["vnp_Version"] = "2.1.0",
                ["vnp_TmnCode"] = config["VnPay:TmnCode"]!,
                ["vnp_Amount"] = ((long)(order.Total * 100)).ToString(),
                ["vnp_TxnRef"] = order.Id,
                // ... 8 field nữa, tự ký HMAC SHA512 ở đây
            };
            var query = string.Join("&", fields.Select(f => $"{f.Key}={Uri.EscapeDataString(f.Value)}"));
            var hash = Convert.ToHexString(HMACSHA512.HashData(
                Encoding.UTF8.GetBytes(config["VnPay:Secret"]!), Encoding.UTF8.GetBytes(query)));
            return $"{config["VnPay:BaseUrl"]}?{query}&vnp_SecureHash={hash}";
        }
        else if (method == "MOMO")
        {
            var body = new { partnerCode = config["MoMo:PartnerCode"], orderId = order.Id,
                             amount = (long)order.Total, /* requestId, signature ... */ };
            var res = await http.PostAsJsonAsync(config["MoMo:Endpoint"], body, ct);
            var json = await res.Content.ReadFromJsonAsync<JsonElement>(ct);
            if (json.GetProperty("resultCode").GetInt32() != 0)
                throw new Exception(json.GetProperty("message").GetString());
            return json.GetProperty("payUrl").GetString()!;
        }
        throw new NotSupportedException(method);
    }
    // ... HandleCallbackAsync lại có một if/else VNPAY/MOMO nữa: "00" vs 0, "24" vs 1006 ...
}
```

**Java**

```java
@Service
public class CheckoutService {
    // ... RestTemplate, Environment, OrderRepository

    public String startPayment(Order order, String method) {
        if ("VNPAY".equals(method)) {
            SortedMap<String, String> fields = new TreeMap<>();
            fields.put("vnp_TmnCode", env.getProperty("vnpay.tmn-code"));
            fields.put("vnp_Amount", order.total().multiply(BigDecimal.valueOf(100)).toBigInteger().toString());
            fields.put("vnp_TxnRef", order.id());
            // ... ký HMAC SHA512, nối URL
            return buildVnPayUrl(fields);
        } else if ("MOMO".equals(method)) {
            Map<String, Object> body = Map.of("partnerCode", env.getProperty("momo.partner-code"),
                                              "orderId", order.id(), "amount", order.total().longValue());
            Map<?, ?> res = restTemplate.postForObject(env.getProperty("momo.endpoint"), body, Map.class);
            if (((Number) res.get("resultCode")).intValue() != 0)
                throw new RuntimeException((String) res.get("message"));
            return (String) res.get("payUrl");
        }
        throw new UnsupportedOperationException(method);
    }
}
```

Mùi code:

- **Chi tiết vendor rò rỉ vào nghiệp vụ**: `vnp_TmnCode`, `partnerCode`, mã `"00"`, HMAC... nằm trong class xử lý đặt hàng. Đọc `CheckoutService` phải hiểu tài liệu của hai vendor.
- **Vi phạm OCP**: thêm ZaloPay = sửa `CheckoutService` và mọi chỗ có `if (method == ...)` (tạo thanh toán, xử lý callback, hoàn tiền).
- **Không test được** logic checkout mà không gọi (hoặc mock rất vất vả) HTTP và chữ ký.
- **Cách báo lỗi không thống nhất**: chỗ thì `Exception` chung, chỗ thì kiểm tra mã trả về; client phía trên không biết bắt cái gì.

### Refactor bằng pattern

Bước 1: định nghĩa **target interface theo ngôn ngữ của bookstore**, cùng các kiểu dữ liệu trung lập (không có chữ `vnp_` hay `momo` nào).

Bước 2: mỗi vendor một adapter, chịu trách nhiệm: map tham số, map kết quả, map mã lỗi sang `PaymentStatus`, bọc lỗi kỹ thuật thành `PaymentGatewayException`.

Bước 3: `CheckoutService` chọn adapter theo mã cổng thanh toán, không biết vendor nào tồn tại.

Hai "SDK" `VnPayClient` và `MoMoClient` dưới đây vẫn là **giả lập rút gọn** (đủ để thấy chỗ khác nhau), không phải SDK chính thức.

**C#**

```csharp
// ===== Target + kiểu trung lập (thuộc tầng nghiệp vụ) =====
public record PaymentRequest(string OrderId, decimal Amount, string Description);
public record PaymentSession(string Provider, string RedirectUrl);
public enum PaymentStatus { Succeeded, Failed, Cancelled }
public record PaymentOutcome(string OrderId, PaymentStatus Status, string ProviderTransactionId);

public interface IPaymentGateway
{
    string Code { get; }   // "VNPAY", "MOMO"
    Task<PaymentSession> CreatePaymentAsync(PaymentRequest request, CancellationToken ct = default);
    PaymentOutcome ParseCallback(IReadOnlyDictionary<string, string> query);
}

public sealed class PaymentGatewayException(string provider, string message, Exception? inner = null)
    : Exception($"[{provider}] {message}", inner);

// ===== Adaptee 1: VNPay (sync, dựng URL ký HMAC, tiền x100, mã chuỗi) =====
public sealed class VnPayClient(string tmnCode, string secret)
{
    public string BuildUrl(SortedDictionary<string, string> fields)
    {
        fields["vnp_TmnCode"] = tmnCode;
        var query = string.Join("&", fields.Select(f => $"{f.Key}={Uri.EscapeDataString(f.Value)}"));
        var hash = Convert.ToHexString(HMACSHA512.HashData(
            Encoding.UTF8.GetBytes(secret), Encoding.UTF8.GetBytes(query)));
        return $"https://sandbox.vnpay.example/pay?{query}&vnp_SecureHash={hash}";
    }
}

// ===== Adaptee 2: MoMo (async, request/response object, mã số) =====
public record MoMoCreateRequest(string OrderId, long Amount, string OrderInfo);
public record MoMoCreateResponse(int ResultCode, string Message, string? PayUrl);

public sealed class MoMoClient
{
    public Task<MoMoCreateResponse> CreateAsync(MoMoCreateRequest req, CancellationToken ct) =>
        Task.FromResult(new MoMoCreateResponse(0, "Successful.", $"https://test-payment.momo.example/{req.OrderId}"));
}

// ===== Adapter 1 =====
public sealed class VnPayGateway(VnPayClient client) : IPaymentGateway
{
    public string Code => "VNPAY";

    public Task<PaymentSession> CreatePaymentAsync(PaymentRequest request, CancellationToken ct = default)
    {
        var fields = new SortedDictionary<string, string>
        {
            ["vnp_Amount"]    = ((long)(request.Amount * 100)).ToString(),
            ["vnp_TxnRef"]    = request.OrderId,
            ["vnp_OrderInfo"] = request.Description,
            ["vnp_CurrCode"]  = "VND",
        };
        return Task.FromResult(new PaymentSession(Code, client.BuildUrl(fields)));
    }

    public PaymentOutcome ParseCallback(IReadOnlyDictionary<string, string> query)
    {
        // (thực tế: kiểm tra vnp_SecureHash trước tiên)
        var status = query.GetValueOrDefault("vnp_ResponseCode") switch
        {
            "00" => PaymentStatus.Succeeded,
            "24" => PaymentStatus.Cancelled,   // khách hủy giao dịch
            _    => PaymentStatus.Failed,
        };
        return new PaymentOutcome(query["vnp_TxnRef"], status, query.GetValueOrDefault("vnp_TransactionNo", ""));
    }
}

// ===== Adapter 2 =====
public sealed class MoMoGateway(MoMoClient client) : IPaymentGateway
{
    public string Code => "MOMO";

    public async Task<PaymentSession> CreatePaymentAsync(PaymentRequest request, CancellationToken ct = default)
    {
        MoMoCreateResponse res;
        try
        {
            res = await client.CreateAsync(new MoMoCreateRequest(request.OrderId, (long)request.Amount, request.Description), ct);
        }
        catch (HttpRequestException ex)
        {
            throw new PaymentGatewayException(Code, "Không kết nối được MoMo", ex);
        }

        if (res.ResultCode != 0 || res.PayUrl is null)
            throw new PaymentGatewayException(Code, $"{res.ResultCode}: {res.Message}");

        return new PaymentSession(Code, res.PayUrl);
    }

    public PaymentOutcome ParseCallback(IReadOnlyDictionary<string, string> query)
    {
        var status = query.GetValueOrDefault("resultCode") switch
        {
            "0"    => PaymentStatus.Succeeded,
            "1006" => PaymentStatus.Cancelled,  // người dùng từ chối xác nhận thanh toán
            _      => PaymentStatus.Failed,
        };
        return new PaymentOutcome(query["orderId"], status, query.GetValueOrDefault("transId", ""));
    }
}

// ===== Client: không còn chữ "vnp_" hay "momo" nào =====
public sealed class CheckoutService(IEnumerable<IPaymentGateway> gateways)
{
    private readonly Dictionary<string, IPaymentGateway> _byCode =
        gateways.ToDictionary(g => g.Code, StringComparer.OrdinalIgnoreCase);

    public Task<PaymentSession> StartPaymentAsync(string orderId, decimal total, string method, CancellationToken ct = default)
    {
        if (!_byCode.TryGetValue(method, out var gateway))
            throw new ArgumentException($"Cổng thanh toán không hỗ trợ: {method}", nameof(method));
        return gateway.CreatePaymentAsync(new PaymentRequest(orderId, total, $"Thanh toan don {orderId}"), ct);
    }

    public PaymentOutcome HandleCallback(string method, IReadOnlyDictionary<string, string> query) =>
        _byCode[method].ParseCallback(query);
}
```

**Java**

```java
// ===== Target + kiểu trung lập =====
public record PaymentRequest(String orderId, BigDecimal amount, String description) {}
public record PaymentSession(String provider, String redirectUrl) {}
public enum PaymentStatus { SUCCEEDED, FAILED, CANCELLED }
public record PaymentOutcome(String orderId, PaymentStatus status, String providerTransactionId) {}

public interface PaymentGateway {
    String code();
    PaymentSession createPayment(PaymentRequest request);
    PaymentOutcome parseCallback(Map<String, String> query);
}

public class PaymentGatewayException extends RuntimeException {
    public PaymentGatewayException(String provider, String message, Throwable cause) {
        super("[" + provider + "] " + message, cause);
    }
}

// ===== Adapter 1: VNPay =====
public final class VnPayGateway implements PaymentGateway {
    private final VnPayClient client;   // SDK giả lập: buildUrl(SortedMap) ký HMAC SHA512

    public VnPayGateway(VnPayClient client) { this.client = client; }

    @Override public String code() { return "VNPAY"; }

    @Override
    public PaymentSession createPayment(PaymentRequest request) {
        SortedMap<String, String> fields = new TreeMap<>();
        fields.put("vnp_Amount", request.amount().multiply(BigDecimal.valueOf(100)).toBigInteger().toString());
        fields.put("vnp_TxnRef", request.orderId());
        fields.put("vnp_OrderInfo", request.description());
        fields.put("vnp_CurrCode", "VND");
        return new PaymentSession(code(), client.buildUrl(fields));
    }

    @Override
    public PaymentOutcome parseCallback(Map<String, String> query) {
        PaymentStatus status = switch (query.getOrDefault("vnp_ResponseCode", "")) {
            case "00" -> PaymentStatus.SUCCEEDED;
            case "24" -> PaymentStatus.CANCELLED;
            default   -> PaymentStatus.FAILED;
        };
        return new PaymentOutcome(query.get("vnp_TxnRef"), status, query.getOrDefault("vnp_TransactionNo", ""));
    }
}

// ===== Adapter 2: MoMo =====
public final class MoMoGateway implements PaymentGateway {
    private final MoMoClient client;    // SDK giả lập: create(MoMoCreateRequest) -> MoMoCreateResponse

    public MoMoGateway(MoMoClient client) { this.client = client; }

    @Override public String code() { return "MOMO"; }

    @Override
    public PaymentSession createPayment(PaymentRequest request) {
        MoMoCreateResponse res;
        try {
            res = client.create(new MoMoCreateRequest(request.orderId(), request.amount().longValueExact(), request.description()));
        } catch (UncheckedIOException ex) {
            throw new PaymentGatewayException(code(), "Không kết nối được MoMo", ex);
        }
        if (res.resultCode() != 0 || res.payUrl() == null)
            throw new PaymentGatewayException(code(), res.resultCode() + ": " + res.message(), null);
        return new PaymentSession(code(), res.payUrl());
    }

    @Override
    public PaymentOutcome parseCallback(Map<String, String> query) {
        PaymentStatus status = switch (query.getOrDefault("resultCode", "")) {
            case "0"    -> PaymentStatus.SUCCEEDED;
            case "1006" -> PaymentStatus.CANCELLED;
            default     -> PaymentStatus.FAILED;
        };
        return new PaymentOutcome(query.get("orderId"), status, query.getOrDefault("transId", ""));
    }
}

// ===== Client =====
public final class CheckoutService {
    private final Map<String, PaymentGateway> byCode;

    public CheckoutService(List<PaymentGateway> gateways) {
        this.byCode = gateways.stream()
            .collect(Collectors.toMap(g -> g.code().toUpperCase(), Function.identity()));
    }

    public PaymentSession startPayment(String orderId, BigDecimal total, String method) {
        PaymentGateway gateway = byCode.get(method.toUpperCase());
        if (gateway == null) throw new IllegalArgumentException("Cổng thanh toán không hỗ trợ: " + method);
        return gateway.createPayment(new PaymentRequest(orderId, total, "Thanh toan don " + orderId));
    }

    public PaymentOutcome handleCallback(String method, Map<String, String> query) {
        return byCode.get(method.toUpperCase()).parseCallback(query);
    }
}
```

Kết quả:

```
 TRƯỚC                                    SAU
 CheckoutService                          CheckoutService ──► IPaymentGateway (Code, Create, ParseCallback)
   if VNPAY: vnp_*, HMAC, "00"/"24"                                ▲                ▲
   if MOMO : partnerCode, resultCode                         VnPayGateway       MoMoGateway
                                                                │                  │
                                                           VnPayClient          MoMoClient   (vendor)
```

- Thêm ZaloPay = thêm `ZaloPayGateway` + một dòng đăng ký DI. `CheckoutService` không đổi.
- Unit test `CheckoutService` bằng một `FakePaymentGateway` 10 dòng. Unit test từng adapter bằng cách đưa vào query callback mẫu lấy từ tài liệu vendor.
- Mọi lỗi vendor ra ngoài đều là `PaymentGatewayException`, tầng API map một lần thành HTTP 502.

> 💡 **Mã lỗi vendor là chi tiết của adapter.** Map tất cả sang tập trạng thái nhỏ của ta (`Succeeded/Failed/Cancelled`). Nếu cần mã gốc để tra cứu, giữ nó trong một field kiểu `RawCode` để log, đừng để nghiệp vụ `if (rawCode == "24")`.

### Phiên bản Spring Boot & ASP.NET Core

**ASP.NET Core**: adapter là service bình thường. MoMo gọi HTTP nên dùng **typed HttpClient** (bản thân typed client cũng là một adapter: bọc `HttpClient` thành API có kiểu).

**C#**

```csharp
// MoMoClient bản thật: typed HttpClient
public sealed class MoMoHttpClient(HttpClient http)
{
    public async Task<MoMoCreateResponse> CreateAsync(MoMoCreateRequest req, CancellationToken ct)
    {
        using var res = await http.PostAsJsonAsync("v2/gateway/api/create", req, ct);
        res.EnsureSuccessStatusCode();
        return (await res.Content.ReadFromJsonAsync<MoMoCreateResponse>(ct))!;
    }
}

// Program.cs
builder.Services.AddHttpClient<MoMoHttpClient>(c =>
    c.BaseAddress = new Uri(builder.Configuration["MoMo:BaseUrl"]!));
builder.Services.AddSingleton(sp => new VnPayClient(
    builder.Configuration["VnPay:TmnCode"]!, builder.Configuration["VnPay:Secret"]!));

// Cách 1: IEnumerable<IPaymentGateway>, CheckoutService tự lập Dictionary theo Code
builder.Services.AddScoped<IPaymentGateway, VnPayGateway>();
builder.Services.AddScoped<IPaymentGateway, MoMoGateway>();
builder.Services.AddScoped<CheckoutService>();

// Cách 2 (.NET 8+): keyed services, endpoint lấy đúng adapter theo key
builder.Services.AddKeyedScoped<IPaymentGateway, VnPayGateway>("VNPAY");
builder.Services.AddKeyedScoped<IPaymentGateway, MoMoGateway>("MOMO");

app.MapGet("/payments/{provider}/return", (string provider, HttpRequest req, IServiceProvider sp) =>
{
    var gateway = sp.GetKeyedService<IPaymentGateway>(provider.ToUpperInvariant());
    if (gateway is null) return Results.NotFound();
    var query = req.Query.ToDictionary(q => q.Key, q => q.Value.ToString());
    var outcome = gateway.ParseCallback(query);
    return Results.Ok(outcome);
});
```

(Trong ví dụ ASP.NET, `MoMoGateway` sẽ nhận `MoMoHttpClient` thay cho `MoMoClient` giả lập.) Cách 1 hợp khi cần **liệt kê** tất cả cổng (trang chọn phương thức thanh toán). Cách 2 gọn khi key đến từ request. Lưu ý `GetKeyedService` trong endpoint là service locator cục bộ; chấp nhận được ở tầng endpoint, đừng rải vào nghiệp vụ.

**Java (Spring Boot)**

```java
@Configuration
class PaymentConfig {
    @Bean
    VnPayClient vnPayClient(@Value("${vnpay.tmn-code}") String tmnCode, @Value("${vnpay.secret}") String secret) {
        return new VnPayClient(tmnCode, secret);
    }

    @Bean
    RestClient momoRestClient(@Value("${momo.base-url}") String baseUrl) {
        return RestClient.builder().baseUrl(baseUrl).build();   // Spring 6.1+
    }
}

@Component
class MoMoGateway implements PaymentGateway {
    private final RestClient momo;

    MoMoGateway(@Qualifier("momoRestClient") RestClient momo) { this.momo = momo; }

    @Override public String code() { return "MOMO"; }

    @Override
    public PaymentSession createPayment(PaymentRequest request) {
        try {
            MoMoCreateResponse res = momo.post().uri("/v2/gateway/api/create")
                .body(new MoMoCreateRequest(request.orderId(), request.amount().longValueExact(), request.description()))
                .retrieve().body(MoMoCreateResponse.class);
            if (res == null || res.resultCode() != 0)
                throw new PaymentGatewayException(code(), res == null ? "empty response" : res.message(), null);
            return new PaymentSession(code(), res.payUrl());
        } catch (RestClientException ex) {
            throw new PaymentGatewayException(code(), "Không kết nối được MoMo", ex);
        }
    }
    // parseCallback(...) như trên
}

@Component class VnPayGateway implements PaymentGateway { /* như trên */ }

@Service
class CheckoutService {
    private final Map<String, PaymentGateway> byCode;

    // Spring inject mọi bean implement PaymentGateway
    CheckoutService(List<PaymentGateway> gateways) {
        this.byCode = gateways.stream().collect(Collectors.toMap(PaymentGateway::code, g -> g));
    }
    // ...
}
```

> ☕ **So với Spring:** Spring cũng inject được `Map<String, PaymentGateway>` với **key là tên bean** (`"moMoGateway"`, `"vnPayGateway"`). Tiện nhưng làm key phụ thuộc tên class; tự lập map theo `code()` như trên an toàn hơn khi refactor đổi tên. Bên ASP.NET Core không có tương đương "map theo tên bean"; dùng `IEnumerable<T>` + `ToDictionary` hoặc keyed services.

---

## 🔍 Gặp ở đâu trong JDK/Spring & .NET

| Nơi | Adaptee → Target | Ghi chú |
|---|---|---|
| `Arrays.asList(array)` (Java) | mảng `T[]` → `List<T>` | List kích thước cố định, ghi xuyên xuống mảng gốc; `add` ném `UnsupportedOperationException` |
| `InputStreamReader` (Java) | `InputStream` (byte) → `Reader` (char) | Chuyển đổi kèm charset |
| `Collections.enumeration` / `Collections.list` (Java) | `Collection` ↔ `Enumeration` cũ | Cầu nối API đời đầu với Collections |
| Spring MVC `HandlerAdapter` | handler đủ kiểu (`@Controller` method, `HttpRequestHandler`, `Controller` cũ) → cách gọi thống nhất của `DispatcherServlet` | `DispatcherServlet` chỉ biết `HandlerAdapter.handle(...)` |
| Spring `MessageListenerAdapter` (JMS) | POJO method bất kỳ → `MessageListener` | Gọi method của bạn bằng reflection, tự chuyển đổi message |
| `StreamReader` / `StreamWriter` (.NET) | `Stream` (byte) → `TextReader`/`TextWriter` | Tương đương `InputStreamReader` |
| `ArraySegment<T>` (.NET) | một đoạn của mảng → `IList<T>` | Gần giống `Arrays.asList` |
| Typed `HttpClient` (.NET) | `HttpClient` (HTTP thô) → API có kiểu của bạn | Mỗi API ngoài một typed client |
| Logging provider (Serilog, NLog cho `Microsoft.Extensions.Logging`) | logger của thư viện → `ILogger` | Ứng dụng chỉ biết `ILogger<T>` |

---

## ⚖️ Khi nào dùng / Khi nào KHÔNG dùng

**Nên dùng khi:**

- Tích hợp **SDK/API bên thứ ba** (thanh toán, SMS, vận chuyển, lưu trữ file, AI) mà bạn không kiểm soát. Đây là trường hợp phổ biến nhất trong backend.
- Có **nhiều nhà cung cấp** cho cùng một khả năng và muốn đổi/thêm dễ dàng.
- Bọc **module legacy** trong lúc migrate dần (strangler fig): code mới gọi interface mới, adapter chuyển xuống code cũ.
- Muốn **cô lập rủi ro**: vendor đổi API (VNPay lên version mới) thì chỉ sửa một adapter.

**KHÔNG cần dùng khi:**

- Chỉ có **một** nhà cung cấp, API của họ đã sạch, và chỉ gọi từ **một** chỗ. Một class `MoMoService` gọi thẳng typed `HttpClient` là đủ; trích interface sau khi vendor thứ hai thực sự xuất hiện (IDE làm trong vài giây).
- Interface của adaptee **đã khớp** target. Bọc "cho chuẩn" chỉ thêm một tầng chuyển tiếp 1-1 vô nghĩa (`GetBook(id) => _inner.GetBook(id)`).
- Target chỉ có **một method**: dùng lambda / method reference / delegate (biến thể function adapter), không cần class.
- Bạn kiểm soát được code cả hai phía: **sửa luôn cho khớp** thay vì thêm lớp chuyển đổi.
- Muốn "bọc mọi thư viện" (ORM, logger, JSON) sau interface riêng "phòng khi đổi". Thường đó là YAGNI: `ILogger`, `DbContext`, `ObjectMapper` đã là abstraction đủ tốt, và adapter tự viết thường chỉ còn mẫu số chung nghèo nàn của thư viện.

---

## 🔄 So sánh với pattern dễ nhầm

Adapter, Decorator, Proxy, Facade đều "bọc" một đối tượng khác. Khác nhau ở **interface** và **ý định**:

| Pattern | Interface của lớp bọc so với lớp bị bọc | Ý định |
|---|---|---|
| **Adapter** | **Khác**: đổi sang interface client mong đợi | Làm cho khớp |
| **Decorator** ([bài 9](09-decorator.md)) | **Giống**: cùng interface | Thêm hành vi (cache, log, retry), xếp chồng được |
| **Proxy** ([bài 12](12-proxy.md)) | **Giống**: cùng interface | Kiểm soát truy cập (lazy, quyền, remote) |
| **Facade** ([bài 10](10-facade.md)) | Interface **mới, đơn giản hơn** cho **cả một nhóm** đối tượng | Giảm độ phức tạp |
| **Bridge** ([bài 7](07-bridge.md)) | Hai hệ phân cấp tách rời, nối qua composition | **Thiết kế từ đầu** để hai chiều biến đổi độc lập |

Mẹo nhớ: **Adapter làm cho cái đã có dùng được** (sau khi thiết kế xong), **Bridge cho phép cái chưa có thay đổi độc lập** (trước khi thiết kế). Adapter bọc **một** đối tượng, Facade bọc **nhiều**. Một `VnPayGateway` vừa dịch interface vừa ẩn chuyện ký HMAC thì vẫn là Adapter vì mục đích chính là khớp interface `IPaymentGateway`.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Vì sao sai | Cách đúng |
|---|---|---|
| Target interface sao chép API vendor (`AddRequestData`, `CreateRequestUrl`) | Đổi vendor vẫn phải đổi interface, nghiệp vụ vẫn hiểu vendor | Đặt interface theo **nhu cầu nghiệp vụ** (`CreatePaymentAsync`, `ParseCallback`) |
| Kiểu dữ liệu vendor lọt qua interface (`MoMoCreateResponse` làm kiểu trả về) | Adapter chỉ còn là lớp chuyển tiếp, nghiệp vụ vẫn dính vendor | Dùng record trung lập của ta (`PaymentSession`, `PaymentOutcome`) |
| Để exception của vendor/HTTP bay thẳng ra ngoài | Tầng trên phải bắt `HttpRequestException`, `RestClientException`, mã lỗi riêng từng nhà | Bọc thành exception của ta (`PaymentGatewayException`) hoặc kết quả có trạng thái |
| Đưa logic nghiệp vụ vào adapter (tính giảm giá, kiểm tra tồn kho) | Adapter phình, trùng logic giữa các adapter | Adapter chỉ **dịch**; nghiệp vụ ở service |
| Class adapter (kế thừa SDK) | Lộ toàn bộ API của SDK, không mock được | Object adapter (composition), inject adaptee |
| Interface "mẫu số chung" làm mất tính năng riêng (MoMo hỗ trợ trả góp, VNPay không) | Muốn dùng tính năng riêng phải ép kiểu `is MoMoGateway` | Thêm interface tùy chọn nhỏ (`IInstallmentCapable`) hoặc capability flag, đừng nhồi vào target chính |
| Không test adapter | Lỗi đơn vị tiền (x100), mã trạng thái chỉ lộ ra ở production | Unit test với dữ liệu mẫu từ tài liệu vendor; contract test với sandbox |

**Best practices:**

- Đặt adapter ở tầng **Infrastructure**, target interface ở tầng **Application/Domain**. Hướng phụ thuộc: Infrastructure → Domain.
- Một adapter cho mỗi vendor, kèm cấu hình riêng (`VnPayOptions`, `MoMoOptions`) qua Options pattern / `@ConfigurationProperties`.
- Ghi log request/response vendor (đã che thông tin nhạy cảm) ngay trong adapter, vì đó là chỗ duy nhất biết định dạng gốc.
- Resilience (timeout, retry) cho HTTP vendor nên đặt ở pipeline của `HttpClient` / `RestClient` ([ASP.NET Core bài 10](../08-aspnet-core/10-httpclient-resilience.md)), không viết tay trong adapter.

---

## 💼 Câu hỏi phỏng vấn

**1. Adapter pattern giải quyết vấn đề gì? Cho một ví dụ từ dự án thật.**
<details><summary>Đáp án</summary>

Adapter chuyển interface của một lớp có sẵn (không sửa được hoặc không nên sửa) thành interface mà client mong đợi, để hai bên làm việc với nhau. Ví dụ: tích hợp VNPay và MoMo, mỗi bên API khác nhau (URL ký HMAC vs HTTP JSON, tiền x100 vs `long`, mã `"00"` vs `0`). Ta định nghĩa `PaymentGateway` theo ngôn ngữ nghiệp vụ, viết `VnPayGateway`, `MoMoGateway` dịch qua lại. `CheckoutService` chỉ biết `PaymentGateway`, thêm vendor mới không phải sửa nó.
</details>

**2. Object adapter và class adapter khác nhau thế nào? Nên chọn cái nào?**
<details><summary>Đáp án</summary>

Object adapter **chứa** adaptee (composition), class adapter **kế thừa** adaptee và implement target. Trong C#/Java chỉ có đơn kế thừa class nên class adapter chỉ làm được khi adaptee không `sealed`/`final`, và nó lộ toàn bộ public API của adaptee, dính chặt một class cụ thể, khó mock. Object adapter linh hoạt hơn: inject được, bọc được subclass bất kỳ, test được. Gần như luôn chọn object adapter; class adapter chỉ hợp khi cần override member `protected` của adaptee.
</details>

**3. Adapter khác Decorator và Proxy ở điểm nào? Cả ba đều bọc một object khác.**
<details><summary>Đáp án</summary>

Khác ở interface và ý định. Adapter **đổi** interface (lớp bọc có interface khác lớp bị bọc) để làm cho khớp. Decorator **giữ nguyên** interface và **thêm hành vi** (cache, log), có thể xếp chồng nhiều lớp. Proxy cũng **giữ nguyên** interface nhưng **kiểm soát truy cập** (lazy load, kiểm quyền, gọi từ xa). Câu hỏi nhanh: client có thấy interface khác đi không? Có thì là Adapter.
</details>

**4. Adapter và Facade khác nhau thế nào?**
<details><summary>Đáp án</summary>

Adapter làm **một** interface có sẵn khớp với interface **đã định trước** mà client mong đợi. Facade tạo một interface **mới, đơn giản hơn** cho **cả một hệ thống con** gồm nhiều đối tượng (ví dụ `CheckoutFacade` gói kho, thanh toán, giao hàng, thông báo). Adapter thường có nhiều implementation cùng target (VNPay, MoMo); Facade thường chỉ có một. Thực tế một lớp có thể vừa adapter vừa giấu bớt phức tạp, nhưng hãy gọi tên theo ý định chính.
</details>

**5. Khi thiết kế target interface cho nhiều nhà cung cấp, làm sao xử lý tính năng chỉ một nhà có?**
<details><summary>Đáp án</summary>

Không nhồi vào target chính (sẽ buộc các adapter khác ném `NotSupportedException`, vi phạm LSP/ISP). Lựa chọn: tách interface nhỏ tùy chọn (`IRefundable`, `IInstallmentCapable`) mà chỉ adapter hỗ trợ mới implement, client kiểm tra `gateway is IRefundable r`; hoặc thêm thuộc tính khả năng (`Capabilities`) để UI ẩn/hiện tùy chọn. Giữ target chính là tập tối thiểu mà mọi nhà cung cấp đều làm được.
</details>

**6. Cho vài ví dụ Adapter trong JDK/.NET.**
<details><summary>Đáp án</summary>

Java: `Arrays.asList` (mảng → `List`), `InputStreamReader` (byte stream → char reader), `Collections.list(Enumeration)`, Spring MVC `HandlerAdapter` (nhiều kiểu handler → cách gọi thống nhất của `DispatcherServlet`), `MessageListenerAdapter`. .NET: `StreamReader`/`StreamWriter` (Stream → TextReader/TextWriter), `ArraySegment<T>` (đoạn mảng → `IList<T>`), typed `HttpClient`, các logging provider đưa Serilog/NLog vào `ILogger`.
</details>

**7. Có nên bọc mọi thư viện bên thứ ba sau interface riêng "phòng khi đổi"?**
<details><summary>Đáp án</summary>

Không mặc định. Nên bọc khi: thư viện là **vendor bên ngoài** dễ đổi hoặc có nhiều lựa chọn (thanh toán, SMS, storage), API của họ rò rỉ khái niệm lạ vào nghiệp vụ, hoặc cần thay trong test. Không cần bọc những abstraction đã chuẩn và ổn định (`ILogger`, `DbContext`/JPA, `HttpClient` đã có typed client, `ObjectMapper`): adapter tự viết thường nghèo hơn thư viện gốc và tốn công bảo trì. Nguyên tắc: bọc ở **ranh giới hệ thống** khi có lý do cụ thể, không bọc vì "cho chuẩn".
</details>

---

## 🏋️ Bài tập

Làm bằng C# hoặc Java (hoặc cả hai để so sánh).

**Cơ bản**
1. Module cũ có `LegacyInventory.checkStock(String isbn): int` trả `-1` khi không tìm thấy sách. Code mới cần `IStockChecker.GetAvailability(isbn): Availability` (record gồm `InStock`, `Quantity`, `Known`). Viết adapter và unit test cho ba trường hợp: còn hàng, hết hàng, không tìm thấy.
2. Viết lại adapter ở bài 1 dưới dạng lambda (function adapter) với target là `Func<string, Availability>` (C#) hoặc `Function<String, Availability>` (Java). So sánh: khi nào lambda đủ, khi nào nên có class?

**Trung bình**
3. Thêm `ZaloPayGateway` vào ví dụ phần "Refactor" (dùng một client giả lập với mã thành công `1`). Viết test chứng minh `CheckoutService` không cần sửa. Đăng ký bằng keyed services (C#) hoặc `@Component` (Spring).
4. Viết adapter `SmsSender` cho hai nhà cung cấp SMS giả lập: một bên nhận `(phone, text)` và trả `bool`, một bên nhận object request và ném exception khi lỗi. Target trả về `SendResult` thống nhất.

**Nâng cao**
5. Thêm khả năng **hoàn tiền** chỉ cho VNPay: thiết kế `IRefundableGateway` tách riêng, endpoint `POST /orders/{id}/refund` trả 400 nếu cổng thanh toán của đơn không hỗ trợ. Giải thích vì sao không thêm `RefundAsync` vào `IPaymentGateway`.
6. Viết contract test dùng chung (abstract test class / test theory) chạy cho **mọi** implementation của `IPaymentGateway`: tạo thanh toán trả URL hợp lệ, callback mẫu thành công map ra `Succeeded`, callback hủy map ra `Cancelled`.

---

## 🔗 Tài liệu tham khảo

- Gamma, Helm, Johnson, Vlissides: *Design Patterns: Elements of Reusable Object-Oriented Software* (1994), chương "Adapter"
- [Refactoring.Guru: Adapter](https://refactoring.guru/design-patterns/adapter)
- [Make HTTP requests using IHttpClientFactory (typed clients)](https://learn.microsoft.com/aspnet/core/fundamentals/http-requests)
- [Keyed services trong .NET DI](https://learn.microsoft.com/dotnet/core/extensions/dependency-injection#keyed-services)
- [Spring Framework: REST Clients (`RestClient`)](https://docs.spring.io/spring-framework/reference/integration/rest-clients.html)
- Eric Evans: *Domain-Driven Design* (2003), phần "Anti-Corruption Layer"
- Liên quan trong chuyên đề: [Bài 7: Bridge](07-bridge.md) · [Bài 9: Decorator](09-decorator.md) · [Bài 10: Facade](10-facade.md) · [Bài 12: Proxy](12-proxy.md) · [Bài 21: Strategy](21-strategy.md)
