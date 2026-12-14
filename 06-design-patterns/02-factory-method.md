# Bài 2: Factory Method ⭐

> Chuyên đề: Design Pattern · [← Bài trước](01-singleton.md) · [Roadmap](ROADMAP.md) · [Bài sau →](03-abstract-factory.md)

> **Bối cảnh:** Đặt hàng xong, bookstore phải báo cho khách. Ban đầu chỉ có email, sau thêm SMS, rồi push notification, sắp tới là Zalo. `NotificationService` giờ là một `switch` dài: mỗi nhánh tự `new` một client, tự đọc cấu hình, tự định dạng tin nhắn. Thêm kênh nào cũng phải mở class này ra sửa, và unit test thì vô tình gửi email thật. Factory Method tách **việc chọn và tạo object** ra khỏi **việc dùng object**.

## 🎯 Mục tiêu

- Phát biểu được ý định của Factory Method và phân biệt nó với **Simple Factory** và **static factory method**.
- Nhận ra mùi code: `switch`/`if` chọn class rồi `new` rải trong nghiệp vụ.
- Refactor sang interface + factory, rồi viết bản Spring Boot (`Map`/`List` bean) và ASP.NET Core (`IEnumerable<T>`, keyed services).
- Biết khi nào một lambda / `Func<T>` / `Supplier<T>` là đủ, không cần class factory.

## 🧰 Chuẩn bị

- Interface, abstract class, đa hình: [C# OOP](../07-csharp-core/03-oop.md), [Java OOP](../01-java-core/02-oop.md).
- [SOLID](../07-csharp-core/03b-solid.md): OCP và DIP.
- DI: [ASP.NET Core bài 2](../08-aspnet-core/02-dependency-injection.md), [Spring Core](../02-spring-boot/01-spring-core.md).

---

## 📚 Lý thuyết

### Vấn đề & ý tưởng

GoF: *"Định nghĩa một interface để tạo object, nhưng để lớp con quyết định lớp nào được khởi tạo. Factory Method cho phép một lớp hoãn việc khởi tạo sang lớp con."*

Nói đơn giản: code dùng object chỉ cần biết **interface** (`INotificationSender`), còn chuyện **tạo class cụ thể nào** (`EmailSender`, `SmsSender`) nằm ở một chỗ riêng, gọi là factory method. Nhờ đó:

- Thêm loại mới thì thêm class mới, không sửa code dùng nó (OCP).
- Code nghiệp vụ không `new` dependency, nên test thay được bằng fake (DIP).
- Logic tạo phức tạp (đọc config, chọn theo điều kiện) được gom vào một chỗ.

Trong thực tế, từ "factory" được dùng cho ba thứ khác nhau:

| Tên | Hình dạng | Là pattern GoF? |
|---|---|---|
| **Factory Method** (GoF) | Lớp cha có method `abstract`/`virtual` tạo object; lớp con override | ✅ |
| **Simple Factory** | Một class/method có `switch` trả về đúng implementation | Không, nhưng rất phổ biến |
| **Static factory method** | `List.of(...)`, `Optional.of(...)`, `TimeSpan.FromSeconds(...)` thay cho constructor | Không (Effective Java Item 1) |

Bài này dạy cả ba vì backend dùng cả ba. Dạng gặp nhiều nhất trong dự án Spring/ASP.NET là **factory dựa trên DI**, một biến thể của Simple Factory.

### Cấu trúc

```mermaid
classDiagram
    class OrderNotifier {
        <<abstract>>
        +NotifyPlaced(order)
        #CreateSender()* INotificationSender
    }
    class EmailOrderNotifier {
        #CreateSender() INotificationSender
    }
    class SmsOrderNotifier {
        #CreateSender() INotificationSender
    }
    class INotificationSender {
        <<interface>>
        +Send(to, message)
    }
    OrderNotifier <|-- EmailOrderNotifier
    OrderNotifier <|-- SmsOrderNotifier
    INotificationSender <|.. EmailSender
    INotificationSender <|.. SmsSender
    EmailOrderNotifier ..> EmailSender : tạo
    SmsOrderNotifier ..> SmsSender : tạo
```

| Thành phần | Vai trò | Trong ví dụ |
|---|---|---|
| Product | Interface của object được tạo | `INotificationSender` |
| Concrete Product | Implementation cụ thể | `EmailSender`, `SmsSender` |
| Creator | Chứa logic chung và khai báo factory method | `OrderNotifier.NotifyPlaced()` + `CreateSender()` |
| Concrete Creator | Override factory method, quyết định tạo gì | `EmailOrderNotifier`, `SmsOrderNotifier` |

Điểm mấu chốt: `NotifyPlaced()` của Creator **dùng** sender mà không biết đó là email hay SMS.

### Ví dụ tối giản

**C#**

```csharp
public record Order(Guid Id, string CustomerName, string Email, string Phone, decimal Total);

public interface INotificationSender
{
    void Send(string to, string message);
}

public sealed class EmailSender : INotificationSender
{
    public void Send(string to, string message) => Console.WriteLine($"[EMAIL → {to}] {message}");
}

public sealed class SmsSender : INotificationSender
{
    public void Send(string to, string message) => Console.WriteLine($"[SMS → {to}] {message}");
}

// Creator: logic chung + factory method
public abstract class OrderNotifier
{
    protected abstract INotificationSender CreateSender();   // factory method
    protected abstract string AddressOf(Order order);

    public void NotifyPlaced(Order order)
    {
        var sender = CreateSender();
        sender.Send(AddressOf(order), $"Đơn {order.Id.ToString()[..8]} ({order.Total:N0}đ) đã được đặt.");
    }
}

public sealed class EmailOrderNotifier : OrderNotifier
{
    protected override INotificationSender CreateSender() => new EmailSender();
    protected override string AddressOf(Order order) => order.Email;
}

public sealed class SmsOrderNotifier : OrderNotifier
{
    protected override INotificationSender CreateSender() => new SmsSender();
    protected override string AddressOf(Order order) => order.Phone;
}

// Dùng
var order = new Order(Guid.NewGuid(), "An", "an@example.com", "0901234567", 350_000m);
OrderNotifier notifier = new SmsOrderNotifier();
notifier.NotifyPlaced(order);   // [SMS → 0901234567] Đơn 1a2b3c4d (350,000đ) đã được đặt.
```

**Java**

```java
public record Order(UUID id, String customerName, String email, String phone, BigDecimal total) {}

public interface NotificationSender {
    void send(String to, String message);
}

public final class EmailSender implements NotificationSender {
    public void send(String to, String message) { System.out.printf("[EMAIL → %s] %s%n", to, message); }
}

public final class SmsSender implements NotificationSender {
    public void send(String to, String message) { System.out.printf("[SMS → %s] %s%n", to, message); }
}

public abstract class OrderNotifier {
    protected abstract NotificationSender createSender();   // factory method
    protected abstract String addressOf(Order order);

    public void notifyPlaced(Order order) {
        var sender = createSender();
        sender.send(addressOf(order),
                "Đơn %s (%,.0fđ) đã được đặt.".formatted(order.id().toString().substring(0, 8), order.total()));
    }
}

public final class EmailOrderNotifier extends OrderNotifier {
    @Override protected NotificationSender createSender() { return new EmailSender(); }
    @Override protected String addressOf(Order order) { return order.email(); }
}

public final class SmsOrderNotifier extends OrderNotifier {
    @Override protected NotificationSender createSender() { return new SmsSender(); }
    @Override protected String addressOf(Order order) { return order.phone(); }
}
```

> 💡 Factory Method GoF hay đi cùng **Template Method** ([bài 22](22-template-method.md)): `NotifyPlaced` là "khung" cố định, `CreateSender` là một bước để lớp con điền vào.

### Các biến thể

**1. Factory Method có tham số (Simple Factory):** một method nhận "loại" và trả implementation phù hợp. Không cần lớp con.

**C#**

```csharp
public enum Channel { Email, Sms, Push }

public static class NotificationSenderFactory
{
    public static INotificationSender Create(Channel channel) => channel switch
    {
        Channel.Email => new EmailSender(),
        Channel.Sms   => new SmsSender(),
        Channel.Push  => new PushSender(),
        _ => throw new ArgumentOutOfRangeException(nameof(channel), channel, "Kênh chưa hỗ trợ")
    };
}
```

**Java**

```java
public enum Channel { EMAIL, SMS, PUSH }

public final class NotificationSenderFactory {
    private NotificationSenderFactory() {}

    public static NotificationSender create(Channel channel) {
        return switch (channel) {          // switch trên enum đủ case: không cần default
            case EMAIL -> new EmailSender();
            case SMS   -> new SmsSender();
            case PUSH  -> new PushSender();
        };
    }
}
```

Đơn giản, dễ đọc, và **đủ dùng** khi số loại ít và ổn định. Nhược điểm: thêm kênh vẫn phải sửa `switch`. Nhưng `switch` chỉ nằm ở **một chỗ**, không rải khắp nghiệp vụ.

> ☕ **So với Java:** `switch` expression của Java trên enum mà đủ mọi case thì không cần `default`; thêm hằng enum mới sẽ báo lỗi biên dịch ở mọi `switch` thiếu case. C# chỉ **cảnh báo** (CS8509) khi `switch` expression không phủ hết, và vẫn cần nhánh `_` vì enum C# có thể chứa giá trị ngoài danh sách (`(Channel)99`).

**2. Registry factory:** thay `switch` bằng bảng tra `loại → hàm tạo`. Thêm kênh = thêm một dòng đăng ký, có thể đăng ký từ nơi khác (plugin, module).

**C#**

```csharp
public sealed class SenderRegistry
{
    private readonly Dictionary<Channel, Func<INotificationSender>> _creators = new();

    public SenderRegistry Register(Channel channel, Func<INotificationSender> creator)
    {
        _creators[channel] = creator;
        return this;
    }

    public INotificationSender Create(Channel channel) =>
        _creators.TryGetValue(channel, out var create)
            ? create()
            : throw new NotSupportedException($"Chưa đăng ký kênh {channel}");
}

var registry = new SenderRegistry()
    .Register(Channel.Email, () => new EmailSender())
    .Register(Channel.Sms, () => new SmsSender());
```

**Java**

```java
public final class SenderRegistry {
    private final Map<Channel, Supplier<NotificationSender>> creators = new EnumMap<>(Channel.class);

    public SenderRegistry register(Channel channel, Supplier<NotificationSender> creator) {
        creators.put(channel, creator);
        return this;
    }

    public NotificationSender create(Channel channel) {
        var creator = creators.get(channel);
        if (creator == null) throw new UnsupportedOperationException("Chưa đăng ký kênh " + channel);
        return creator.get();
    }
}

var registry = new SenderRegistry()
        .register(Channel.EMAIL, EmailSender::new)
        .register(Channel.SMS, SmsSender::new);
```

**3. Static factory method thay constructor:** đặt tên có nghĩa, kiểm tra đầu vào, có thể trả instance cache sẵn hoặc lớp con.

**C#**

```csharp
public sealed record Money
{
    public decimal Amount { get; }
    private Money(decimal amount) => Amount = amount;

    public static Money Vnd(decimal amount) =>
        amount < 0 ? throw new ArgumentOutOfRangeException(nameof(amount)) : new Money(decimal.Round(amount, 0));

    public static readonly Money Zero = new(0);
}
```

**Java**

```java
public record Money(BigDecimal amount) {
    public static final Money ZERO = new Money(BigDecimal.ZERO);

    public Money {
        if (amount.signum() < 0) throw new IllegalArgumentException("amount < 0");
    }

    public static Money vnd(long amount) {
        return amount == 0 ? ZERO : new Money(BigDecimal.valueOf(amount));
    }
}
```

`Money.Vnd(350000)` đọc rõ hơn `new Money(350000)`, và `Money.vnd(0)` trả lại `ZERO` đã có sẵn thay vì tạo object mới.

**4. Factory là một delegate:** khi chỉ cần "cách tạo một thứ", truyền `Func<T>` / `Supplier<T>` là đủ, không cần class.

```csharp
public sealed class ReportJob(Func<IReportWriter> writerFactory)
{
    public void Run() { using var writer = writerFactory(); /* ... */ }
}
```

```java
public final class ReportJob {
    private final Supplier<ReportWriter> writerFactory;
    public ReportJob(Supplier<ReportWriter> writerFactory) { this.writerFactory = writerFactory; }
    public void run() { try (var writer = writerFactory.get()) { /* ... */ } }
}
```

---

## 🛒 Áp dụng vào dự án

### Code "trước": mùi code

**C#**

```csharp
public class NotificationService(IConfiguration config)
{
    public async Task SendOrderPlacedAsync(string channel, Order order)
    {
        switch (channel)
        {
            case "email":
                var smtp = new SmtpEmailClient(config["Smtp:Host"]!, int.Parse(config["Smtp:Port"]!));
                await smtp.SendMailAsync(order.Email, "Đặt hàng thành công",
                    $"<p>Chào {order.CustomerName}, đơn của bạn trị giá {order.Total:N0}đ.</p>");
                break;
            case "sms":
                var sms = new EsmsClient(config["Sms:ApiKey"]!);
                await sms.SendTextAsync(order.Phone, $"Don hang {order.Total:N0}d da dat.");
                break;
            case "push":
                var push = new FcmClient(config["Push:ServerKey"]!);
                await push.PushAsync(order.CustomerName, "Đặt hàng thành công");
                break;
            default:
                throw new ArgumentException($"Unknown channel {channel}");
        }
    }
}
```

**Java**

```java
@Service
public class NotificationService {
    private final Environment env;
    public NotificationService(Environment env) { this.env = env; }

    public void sendOrderPlaced(String channel, Order order) {
        switch (channel) {
            case "email" -> {
                var smtp = new SmtpEmailClient(env.getProperty("smtp.host"), env.getProperty("smtp.port", Integer.class));
                smtp.sendMail(order.email(), "Đặt hàng thành công", "<p>Chào " + order.customerName() + "</p>");
            }
            case "sms" -> new EsmsClient(env.getProperty("sms.api-key")).sendText(order.phone(), "Don hang da dat.");
            case "push" -> new FcmClient(env.getProperty("push.server-key")).push(order.customerName(), "Đặt hàng thành công");
            default -> throw new IllegalArgumentException("Unknown channel " + channel);
        }
    }
}
```

(`SmtpEmailClient`, `EsmsClient`, `FcmClient` là client giả định của bên thứ ba.)

Mùi code:
- **Vi phạm OCP:** thêm Zalo phải sửa class này, và mọi kênh khác có nguy cơ bị ảnh hưởng.
- **Vi phạm SRP:** một class vừa chọn kênh, vừa đọc config, vừa tạo client, vừa định dạng nội dung cho từng kênh.
- **Không test được:** `new` client thật ngay trong method; test là gửi tin thật hoặc phải mock cả network.
- **Tạo client mỗi lần gọi:** tốn kết nối; client nên được tạo một lần và tái sử dụng.
- **Kênh là chuỗi tự do:** gõ `"Email"` hay `"mail"` thì chỉ biết lỗi lúc chạy.

### Refactor bằng pattern

Bước 1: mỗi kênh là một implementation, **tự biết kênh của mình** và tự lo định dạng.

**C#**

```csharp
public enum Channel { Email, Sms, Push }

public interface INotificationSender
{
    Channel Channel { get; }
    Task SendOrderPlacedAsync(Order order, CancellationToken ct = default);
}

public sealed class EmailSender(ISmtpClient smtp) : INotificationSender
{
    public Channel Channel => Channel.Email;

    public Task SendOrderPlacedAsync(Order order, CancellationToken ct = default) =>
        smtp.SendMailAsync(order.Email, "Đặt hàng thành công",
            $"<p>Chào {order.CustomerName}, đơn của bạn trị giá {order.Total:N0}đ.</p>", ct);
}

public sealed class SmsSender(ISmsClient sms) : INotificationSender
{
    public Channel Channel => Channel.Sms;

    public Task SendOrderPlacedAsync(Order order, CancellationToken ct = default) =>
        sms.SendTextAsync(order.Phone, $"Don hang {order.Total:N0}d da dat.", ct);
}
```

**Java**

```java
public enum Channel { EMAIL, SMS, PUSH }

public interface NotificationSender {
    Channel channel();
    void sendOrderPlaced(Order order);
}

@Component
public class EmailSender implements NotificationSender {
    private final SmtpClient smtp;
    public EmailSender(SmtpClient smtp) { this.smtp = smtp; }

    @Override public Channel channel() { return Channel.EMAIL; }

    @Override public void sendOrderPlaced(Order order) {
        smtp.sendMail(order.email(), "Đặt hàng thành công", "<p>Chào " + order.customerName() + "</p>");
    }
}

@Component
public class SmsSender implements NotificationSender {
    private final SmsClient sms;
    public SmsSender(SmsClient sms) { this.sms = sms; }

    @Override public Channel channel() { return Channel.SMS; }
    @Override public void sendOrderPlaced(Order order) { sms.sendText(order.phone(), "Don hang da dat."); }
}
```

Bước 2: factory nhận **tất cả** sender từ DI và tra theo kênh. Không còn `switch`, không còn `new`.

**C#**

```csharp
public sealed class NotificationSenderFactory
{
    private readonly Dictionary<Channel, INotificationSender> _byChannel;

    public NotificationSenderFactory(IEnumerable<INotificationSender> senders) =>
        _byChannel = senders.ToDictionary(s => s.Channel);   // trùng kênh → ném lỗi ngay lúc khởi tạo

    public INotificationSender For(Channel channel) =>
        _byChannel.TryGetValue(channel, out var sender)
            ? sender
            : throw new NotSupportedException($"Chưa hỗ trợ kênh {channel}");
}

public sealed class NotificationService(NotificationSenderFactory factory)
{
    public Task SendOrderPlacedAsync(Channel channel, Order order, CancellationToken ct = default) =>
        factory.For(channel).SendOrderPlacedAsync(order, ct);
}
```

**Java**

```java
@Component
public class NotificationSenderFactory {
    private final Map<Channel, NotificationSender> byChannel;

    public NotificationSenderFactory(List<NotificationSender> senders) {
        // toUnmodifiableMap ném IllegalStateException nếu hai bean cùng kênh
        this.byChannel = senders.stream()
                .collect(Collectors.toUnmodifiableMap(NotificationSender::channel, Function.identity()));
    }

    public NotificationSender forChannel(Channel channel) {
        var sender = byChannel.get(channel);
        if (sender == null) throw new UnsupportedOperationException("Chưa hỗ trợ kênh " + channel);
        return sender;
    }
}

@Service
public class NotificationService {
    private final NotificationSenderFactory factory;
    public NotificationService(NotificationSenderFactory factory) { this.factory = factory; }

    public void sendOrderPlaced(Channel channel, Order order) {
        factory.forChannel(channel).sendOrderPlaced(order);
    }
}
```

Thêm kênh Zalo bây giờ là: viết `ZaloSender` + đăng ký nó. `NotificationService` và factory không đổi một dòng nào. Test `NotificationService` thì truyền vào factory chứa `FakeSender` ghi lại tin đã gửi.

> 📝 Nói chính xác, factory này **tra cứu** instance mà DI container đã tạo, chứ không tự `new`. Phần "tạo" do container đảm nhận. Đó là cách Factory Method sống trong ứng dụng có DI: container là nhà máy, class factory là bảng chỉ đường. Có team đặt tên là `NotificationSenderResolver` hoặc `...Provider` cho đúng nghĩa.

### Phiên bản Spring Boot & ASP.NET Core

**ASP.NET Core: cách 1, `IEnumerable<T>`** (như trên). Đăng ký nhiều implementation cho cùng interface; inject `IEnumerable<INotificationSender>` sẽ nhận đủ.

```csharp
builder.Services.AddSingleton<ISmtpClient, MailKitSmtpClient>();
builder.Services.AddSingleton<ISmsClient, EsmsClient>();

builder.Services.AddScoped<INotificationSender, EmailSender>();
builder.Services.AddScoped<INotificationSender, SmsSender>();
builder.Services.AddScoped<NotificationSenderFactory>();
builder.Services.AddScoped<NotificationService>();
```

**ASP.NET Core: cách 2, keyed services (.NET 8+).** Container tự tra theo khóa, không cần class factory.

```csharp
builder.Services.AddKeyedScoped<INotificationSender, EmailSender>(Channel.Email);
builder.Services.AddKeyedScoped<INotificationSender, SmsSender>(Channel.Sms);

// Biết trước kênh lúc viết code: inject thẳng
public sealed class PasswordResetService([FromKeyedServices(Channel.Email)] INotificationSender email) { /* ... */ }

// Kênh chỉ biết lúc chạy: tra theo khóa
app.MapPost("/orders/{id:guid}/notify", async (Guid id, Channel channel, IServiceProvider sp, IOrderRepository repo) =>
{
    var order = await repo.GetAsync(id);
    var sender = sp.GetKeyedService<INotificationSender>(channel);
    if (sender is null) return Results.BadRequest($"Kênh {channel} chưa hỗ trợ");
    await sender.SendOrderPlacedAsync(order);
    return Results.NoContent();
});
```

> ⚠️ Gọi `IServiceProvider` trong nghiệp vụ là **Service Locator**, dễ biến thành dependency ẩn. Chấp nhận được ở rìa ứng dụng (endpoint, composition root) như trên. Trong service thì nên dùng factory có interface rõ ràng (cách 1).

**ASP.NET Core: cách 3, factory delegate** khi việc tạo cần logic hoặc tham số lúc chạy:

```csharp
// Tạo client theo cấu hình, một lần
builder.Services.AddSingleton<ISmsClient>(sp =>
{
    var opt = sp.GetRequiredService<IOptions<SmsOptions>>().Value;
    return opt.Provider == "esms" ? new EsmsClient(opt.ApiKey) : new SpeedSmsClient(opt.ApiKey);
});

// Cần tham số lúc chạy (API key theo tenant) + dependency từ DI
public sealed class TenantSmsFactory(IServiceProvider sp)
{
    public ISmsClient Create(string apiKey) => ActivatorUtilities.CreateInstance<EsmsClient>(sp, apiKey);
}
```

**Spring Boot: cách 1, `List<T>`** (như trên) hoặc **`Map<String, T>`**: Spring inject map với khóa là **tên bean**.

```java
@Component("EMAIL") class EmailSender implements NotificationSender { /* ... */ }
@Component("SMS")   class SmsSender   implements NotificationSender { /* ... */ }

@Component
public class NotificationSenderFactory {
    private final Map<String, NotificationSender> byName;   // {"EMAIL"=EmailSender, "SMS"=SmsSender}
    public NotificationSenderFactory(Map<String, NotificationSender> byName) { this.byName = byName; }

    public NotificationSender forChannel(Channel channel) {
        return Optional.ofNullable(byName.get(channel.name()))
                .orElseThrow(() -> new UnsupportedOperationException("Chưa hỗ trợ kênh " + channel));
    }
}
```

Cách `List` + `channel()` an toàn hơn cách `Map<String, ...>`: khóa là enum được kiểm tra lúc biên dịch, còn tên bean chỉ là chuỗi.

**Spring Boot: cách 2, `@Bean` method là factory method** đúng nghĩa đen:

```java
@Configuration
public class SmsConfig {
    @Bean
    SmsClient smsClient(SmsProperties props) {
        return switch (props.provider()) {
            case "esms"     -> new EsmsClient(props.apiKey());
            case "speedsms" -> new SpeedSmsClient(props.apiKey());
            default -> throw new IllegalStateException("sms.provider không hợp lệ: " + props.provider());
        };
    }
}
```

Hoặc chọn bean theo cấu hình bằng `@ConditionalOnProperty(name = "sms.provider", havingValue = "esms")` trên từng bean.

> ☕ **So với Spring:** Spring có `ObjectProvider<T>` (lazy, tùy chọn, hoặc lấy instance mới với bean prototype) và `FactoryBean<T>` (bean mà bản thân là nhà máy, như `SqlSessionFactoryBean`). ASP.NET Core không có `FactoryBean`; tương đương là đăng ký bằng factory delegate `sp => ...`. Muốn lazy thì inject `Func<T>` hoặc `Lazy<T>`; container mặc định **không** tự hỗ trợ hai kiểu này, phải tự đăng ký.

---

## 🔍 Gặp ở đâu trong JDK/Spring & .NET

| Nền tảng | Ví dụ | Dạng |
|---|---|---|
| JDK | `Collection.iterator()`: mỗi collection trả về iterator riêng | Factory Method GoF chuẩn |
| JDK | `Calendar.getInstance()`, `NumberFormat.getInstance(locale)` | Factory có tham số, trả lớp con theo locale |
| JDK | `List.of(...)`, `Optional.of(...)`, `Path.of(...)` | Static factory method |
| Spring | `@Bean` method, `FactoryBean<T>`, `ObjectProvider<T>` | Factory method trong container |
| .NET | `IEnumerable<T>.GetEnumerator()` | Factory Method GoF chuẩn |
| .NET | `IHttpClientFactory.CreateClient("shipping")` | Factory theo tên, quản lý vòng đời handler bên dưới |
| .NET | `ILoggerFactory.CreateLogger<T>()` | Factory trả logger theo category |
| .NET | `TimeSpan.FromSeconds`, `Guid.NewGuid`, `Task.FromResult` | Static factory method |
| .NET | `services.AddScoped<T>(sp => ...)`, `ActivatorUtilities.CreateInstance` | Factory delegate trong DI |

`IHttpClientFactory` là ví dụ đáng học: ta chỉ gọi `CreateClient`, còn factory lo tái sử dụng `HttpMessageHandler` để tránh cạn socket và vẫn cập nhật DNS. Chi tiết ở [ASP.NET Core bài 10](../08-aspnet-core/10-httpclient-resilience.md).

---

## ⚖️ Khi nào dùng / Khi nào KHÔNG dùng

**Dùng khi:**
- Có **nhiều implementation** của một interface và phải **chọn lúc chạy** theo dữ liệu (kênh, nhà vận chuyển, cổng thanh toán, định dạng file).
- Việc tạo object **phức tạp** (đọc config, chọn provider, cần tham số lúc chạy) và bạn muốn gom về một chỗ.
- Viết framework/thư viện: lớp cha định nghĩa luồng xử lý, người dùng override để cung cấp object riêng (GoF chuẩn).
- Muốn constructor có **tên rõ nghĩa** hoặc trả instance cache sẵn: static factory method.

**KHÔNG dùng khi:**
- Chỉ có **một** implementation và không có kế hoạch thêm. Inject thẳng interface, hoặc thậm chí class cụ thể.
- Implementation **biết trước lúc viết code**: inject trực tiếp (hoặc `[FromKeyedServices]`), không cần factory tra cứu.
- Factory chỉ bọc `new X()` không có logic gì: đó là một tầng gián tiếp vô ích.
- Tạo lớp con chỉ để override factory method một dòng: truyền `Func<T>` / `Supplier<T>` gọn hơn kế thừa.

---

## 🔄 So sánh với pattern dễ nhầm

| | Factory Method | Abstract Factory ([bài 3](03-abstract-factory.md)) | Builder ([bài 4](04-builder.md)) |
|---|---|---|---|
| Tạo ra | **Một** loại sản phẩm | **Một họ** sản phẩm đi cùng nhau | **Một** object phức tạp, từng bước |
| Câu hỏi trả lời | "Tạo class **nào**?" | "Tạo **bộ** class nào cho đồng bộ?" | "Lắp object **thế nào**?" |
| Ví dụ | `EmailSender` hay `SmsSender` | Bộ client GHN (tạo đơn + tra cứu + tính phí) | `Order` có 15 trường tùy chọn |

- **Strategy** ([bài 21](21-strategy.md)): factory **chọn và trả về** object, còn strategy là **object được chọn** để thực thi thuật toán. Hai pattern hay đi cùng nhau: factory chọn strategy.
- **Service Locator**: cũng "đưa khóa lấy object", nhưng tra **mọi loại** service từ container toàn cục, nên dependency bị giấu. Factory chuyên một loại sản phẩm và được inject rõ ràng.
- **Prototype** ([bài 5](05-prototype.md)): tạo bằng cách **sao chép** object mẫu thay vì gọi constructor.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Vì sao sai | Cách đúng |
|---|---|---|
| Factory nhận `IServiceProvider` rồi `GetService(Type.GetType(name))` | Service Locator, lỗi chỉ lộ lúc chạy | Inject `IEnumerable<T>` / `List<T>`, hoặc dùng keyed services |
| Khóa là chuỗi tự do (`"email"`, `"Email"`) | Gõ sai chỉ biết khi chạy | Dùng `enum`; implementation tự khai báo kênh của mình |
| Trả `null` khi không có loại phù hợp | `NullReferenceException` ở chỗ khác, khó lần ra | Ném exception rõ ràng, hoặc trả kiểu `Try...`/`Optional` có chủ đích |
| Factory singleton giữ sender scoped (`DbContext` bên trong) | Captive dependency ([bài 1](01-singleton.md)) | Factory cùng lifetime với sản phẩm, hoặc dùng `IServiceScopeFactory` |
| Hai implementation cùng một kênh, factory lặng lẽ chọn cái sau | Gửi nhầm kênh, rất khó debug | `ToDictionary` / `toUnmodifiableMap` ném lỗi khi trùng, phát hiện lúc khởi động |
| Factory `new` client HTTP mỗi lần gọi | Cạn socket, chậm | Client là singleton hoặc lấy qua `IHttpClientFactory` |
| Factory tự định dạng nội dung, đọc DB... | Factory phình thành "God class" | Factory chỉ **chọn/tạo**; nghiệp vụ nằm trong sản phẩm |

**Best practices:**
- Mặc định dùng **DI + `IEnumerable<T>`/`List<T>`** cho factory chọn implementation lúc chạy.
- Fail fast: kiểm tra trùng khóa và thiếu cấu hình **lúc khởi động**, không phải lúc request đầu tiên tới.
- Viết một test kiểm tra mọi giá trị enum đều có implementation (duyệt `Enum.GetValues<Channel>()` / `Channel.values()`).

---

## 💼 Câu hỏi phỏng vấn

**1. Factory Method khác Simple Factory thế nào?**
<details><summary>Đáp án</summary>

Factory Method (GoF) dựa vào **kế thừa**: lớp cha khai báo method tạo object (abstract/virtual), lớp con override để quyết định class cụ thể; lớp cha dùng sản phẩm trong logic chung của nó. Simple Factory là **một** method/class có `switch` hoặc bảng tra trả về implementation theo tham số, không cần lớp con. Simple Factory không nằm trong 23 pattern GoF nhưng phổ biến hơn trong code backend.
</details>

**2. Static factory method có ưu điểm gì so với constructor?**
<details><summary>Đáp án</summary>

Theo Effective Java Item 1: có **tên** (`Money.vnd(...)`, `Duration.ofSeconds(...)`); **không bắt buộc tạo object mới** (trả instance cache như `Boolean.valueOf`, `Money.ZERO`); có thể **trả lớp con** hoặc implementation ẩn (`List.of` trả class nội bộ); kiểm tra đầu vào trước khi tạo. Nhược điểm: khó phát hiện hơn constructor trong tài liệu, và class chỉ có constructor `private` thì không kế thừa được.
</details>

**3. Trong Spring/ASP.NET Core, làm sao chọn implementation theo giá trị lúc chạy mà không dùng `switch`?**
<details><summary>Đáp án</summary>

Đăng ký mọi implementation cho cùng interface. Spring inject `List<NotificationSender>` (hoặc `Map<String, NotificationSender>` theo tên bean); ASP.NET Core inject `IEnumerable<INotificationSender>`. Mỗi implementation tự khai báo khóa (`channel()`), factory dựng `Map`/`Dictionary` một lần trong constructor rồi tra cứu. .NET 8+ còn có keyed services (`AddKeyedScoped` + `GetKeyedService` / `[FromKeyedServices]`). Thêm loại mới chỉ cần thêm class và đăng ký.
</details>

**4. Factory dùng `IServiceProvider` bên trong có vấn đề gì?**
<details><summary>Đáp án</summary>

Đó là Service Locator: dependency thật của class bị giấu (nhìn constructor không biết nó cần gì), lỗi thiếu đăng ký chỉ lộ lúc chạy, và class gắn chặt vào container. Chấp nhận được ở hạ tầng/composition root (factory của framework, endpoint). Trong nghiệp vụ nên inject `IEnumerable<T>` hoặc `Func<T>` cụ thể.
</details>

**5. Kể vài ví dụ Factory Method trong JDK / .NET.**
<details><summary>Đáp án</summary>

GoF chuẩn: `Collection.iterator()` (Java), `IEnumerable<T>.GetEnumerator()` (.NET): mỗi collection con tự quyết định iterator nào. Factory có tham số: `Calendar.getInstance()`, `NumberFormat.getInstance(locale)`, `IHttpClientFactory.CreateClient(name)`, `ILoggerFactory.CreateLogger<T>()`. Static factory: `List.of`, `Optional.of`, `TimeSpan.FromSeconds`. Trong Spring: method `@Bean` và `FactoryBean`.
</details>

**6. Khi nào factory là over-engineering?**
<details><summary>Đáp án</summary>

Khi chỉ có một implementation; khi implementation đã biết lúc viết code (inject thẳng là đủ); khi factory chỉ bọc `new X()` không có logic; khi tạo cả cây lớp con chỉ để override một method tạo object (truyền `Func<T>`/`Supplier<T>` gọn hơn). Thêm factory khi thực sự có lựa chọn lúc chạy hoặc logic tạo đáng gom lại.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Viết `ShippingFeeCalculator` cho ba nhà vận chuyển (GHN, GHTK, ViettelPost) theo dạng Simple Factory dùng `switch` trên enum. Cố ý thêm một giá trị enum mới và quan sát: Java báo lỗi biên dịch, C# báo cảnh báo CS8509.
2. Thêm static factory method `Isbn.Parse(string)` cho record `Isbn`, ném lỗi nếu chuỗi không đúng 13 chữ số.

**Trung bình**
3. Refactor `NotificationService` "trước" trong bài sang dạng DI factory, cả bản ASP.NET Core và Spring. Thêm `ZaloSender` mà không sửa `NotificationService`.
4. Viết test duyệt mọi giá trị của `Channel` và khẳng định factory trả được sender cho từng kênh, để lần sau ai thêm kênh mà quên implementation thì test đỏ.

**Nâng cao**
5. Mỗi tenant (cửa hàng) dùng một tài khoản SMS khác nhau, API key lưu trong DB. Thiết kế `ISmsClientFactory.ForTenant(tenantId)`: cache client theo tenant, client dùng `HttpClient` từ `IHttpClientFactory` / `RestClient.Builder` của Spring. Nêu rõ lifetime của từng thành phần.
6. Chuyển phần chọn kênh sang keyed services (.NET) và so sánh với cách `IEnumerable<T>`: dễ test hơn hay khó hơn? Lỗi thiếu đăng ký lộ ra lúc nào?

---

## 🔗 Tài liệu tham khảo

- Gamma, Helm, Johnson, Vlissides: *Design Patterns* (1994), chương Factory Method
- Joshua Bloch: *Effective Java* (3rd ed.), Item 1 "Consider static factory methods instead of constructors"
- [Refactoring.Guru: Factory Method](https://refactoring.guru/design-patterns/factory-method)
- [Microsoft Learn: Keyed services](https://learn.microsoft.com/aspnet/core/fundamentals/dependency-injection#keyed-services)
- [Microsoft Learn: IHttpClientFactory](https://learn.microsoft.com/dotnet/core/extensions/httpclient-factory)
- [Spring Framework: Instantiation with a Static Factory Method / FactoryBean](https://docs.spring.io/spring-framework/reference/core/beans/definition.html)
- Liên quan trong repo: [SOLID](../07-csharp-core/03b-solid.md) · [ASP.NET Core bài 2: DI](../08-aspnet-core/02-dependency-injection.md) · [Spring Core](../02-spring-boot/01-spring-core.md)
