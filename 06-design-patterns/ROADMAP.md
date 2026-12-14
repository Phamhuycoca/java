# 🧩 Design Pattern Roadmap: 23 pattern GoF cho backend (C# + Java)

**Nhận ra vấn đề → Chọn pattern → Viết đúng → Biết khi nào KHÔNG dùng**

> ⭐ = dùng thường xuyên trong backend · 🔵 = "biết là đủ"
>
> Mỗi bài có code **song song C# (.NET 10, ASP.NET Core) và Java (Java 21, Spring Boot 3)**, nên học nhánh nào cũng dùng được.
> Ví dụ lấy từ miền **bookstore**: sách, đơn hàng, thanh toán, giao hàng, khuyến mãi, thông báo, báo cáo.
>
> Nên học sau OOP & SOLID: [SOLID (C# + Java)](../07-csharp-core/03b-solid.md), [Java OOP](../01-java-core/02-oop.md), [C# OOP](../07-csharp-core/03-oop.md).

## Mỗi bài học theo 3 tầng

1. **Ví dụ tối giản**: hiểu cấu trúc pattern trong 30–60 dòng.
2. **Áp dụng vào dự án**: bắt đầu từ code "trước" có mùi (if/else dài, gọi chéo, class phình to), refactor bằng pattern, rồi viết phiên bản Spring Boot và ASP.NET Core.
3. **Gặp ở đâu trong framework**: pattern đã nằm sẵn trong JDK/Spring và .NET mà bạn dùng hằng ngày.

Bài nào cũng có mục **⚖️ Khi nào KHÔNG dùng**. Trong C# và Java hiện đại, nhiều pattern GoF thu gọn thành một lambda, một delegate hoặc một `switch` expression. Biết lúc nào đủ đơn giản cũng quan trọng như biết pattern.

```
Creational   [1] Singleton → [2] Factory Method⭐ → [3] Abstract Factory → [4] Builder⭐ → [5] Prototype🔵
                                                                                              ↓
Structural   [12] Proxy⭐ ← [11] Flyweight🔵 ← [10] Facade⭐ ← [9] Decorator⭐ ← [8] Composite ← [7] Bridge🔵 ← [6] Adapter⭐
                ↓
Behavioral   [13] Chain of Responsibility⭐ → [14] Command → [15] Interpreter🔵 → [16] Iterator🔵 → [17] Mediator🔵
                                                                                              ↓
             [23] Visitor🔵 ← [22] Template Method⭐ ← [21] Strategy⭐ ← [20] State⭐ ← [19] Observer⭐ ← [18] Memento🔵
```

> 🚀 **Đường tắt cho người cần áp dụng ngay:** Strategy (21) → Factory Method (2) → Builder (4) → Adapter (6) → Decorator (9) → Facade (10) → Proxy (12) → Chain of Responsibility (13) → Observer (19) → State (20) → Template Method (22).

---

## Creational: cách tạo object

| # | Bài | Mức | Bối cảnh bookstore | Gặp trong framework |
|---|-----|:---:|---|---|
| 1 | [Singleton](01-singleton.md) | | Cấu hình, cache cục bộ; vì sao nên để DI container quản lý vòng đời | Bean singleton (Spring), `AddSingleton`, `Lazy<T>` |
| 2 | [Factory Method](02-factory-method.md) | ⭐ | Tạo `NotificationSender` theo kênh email / SMS / push | `FactoryBean`, `IHttpClientFactory`, `ILoggerFactory` |
| 3 | [Abstract Factory](03-abstract-factory.md) | | Bộ client cho từng nhà vận chuyển (GHN / GHTK) | `DocumentBuilderFactory`, `DbProviderFactory` |
| 4 | [Builder](04-builder.md) | ⭐ | Dựng `Order`, query tìm kiếm sách nhiều tham số | `HttpRequest.newBuilder()`, `WebApplication.CreateBuilder` |
| 5 | [Prototype](05-prototype.md) | 🔵 | Nhân bản đơn hàng mẫu / khuyến mãi; copy sâu và nông | bean scope `prototype`, record `with` |

## Structural: cách ghép object

| # | Bài | Mức | Bối cảnh bookstore | Gặp trong framework |
|---|-----|:---:|---|---|
| 6 | [Adapter](06-adapter.md) | ⭐ | Bọc SDK VNPay / MoMo về interface `PaymentGateway` chung | `HandlerAdapter`, typed `HttpClient` |
| 7 | [Bridge](07-bridge.md) | 🔵 | Loại báo cáo × định dạng xuất (PDF / Excel) | JDBC `Driver`, logging provider |
| 8 | [Composite](08-composite.md) | | Cây thể loại sách; combo sách tính giá | `CompositeCacheManager`, `CompositeFileProvider` |
| 9 | [Decorator](09-decorator.md) | ⭐ | Cache / log / retry quanh `BookService` | `BufferedInputStream`, `DelegatingHandler` |
| 10 | [Facade](10-facade.md) | ⭐ | `CheckoutFacade` gói kho, thanh toán, giao hàng, thông báo | `JdbcTemplate`, SLF4J |
| 11 | [Flyweight](11-flyweight.md) | 🔵 | Chia sẻ dữ liệu bất biến (tỉnh/thành, tiền tệ) | `Integer.valueOf` cache, `string.Intern` |
| 12 | [Proxy](12-proxy.md) | ⭐ | Lazy-load, kiểm quyền; AOP proxy và lỗi self-invocation | Spring AOP, `DispatchProxy`, lazy-loading proxy của Hibernate / EF Core |

## Behavioral: cách object phối hợp

| # | Bài | Mức | Bối cảnh bookstore | Gặp trong framework |
|---|-----|:---:|---|---|
| 13 | [Chain of Responsibility](13-chain-of-responsibility.md) | ⭐ | Chuỗi kiểm tra đơn hàng: tồn kho → giới hạn → gian lận → khuyến mãi | Security filter chain, middleware pipeline |
| 14 | [Command](14-command.md) | | Thao tác admin có undo; hàng đợi job | `Runnable`, MediatR request |
| 15 | [Interpreter](15-interpreter.md) | 🔵 | Luật khuyến mãi dạng biểu thức | SpEL, expression tree |
| 16 | [Iterator](16-iterator.md) | 🔵 | Duyệt dữ liệu phân trang theo lô | `Spliterator`, `yield return`, `IAsyncEnumerable` |
| 17 | [Mediator](17-mediator.md) | 🔵 | Điều phối các bước mà các service không gọi chéo nhau | `ApplicationEventPublisher`, MediatR |
| 18 | [Memento](18-memento.md) | 🔵 | Lưu nháp giỏ hàng, khôi phục trạng thái | snapshot bằng record + JSON |
| 19 | [Observer](19-observer.md) | ⭐ | Đặt hàng xong → gửi mail, cộng điểm, cập nhật thống kê | `@EventListener`, C# `event`, `IObservable<T>` |
| 20 | [State](20-state.md) | ⭐ | Vòng đời đơn: NEW → PAID → SHIPPING → DELIVERED / CANCELLED | Spring State Machine, thư viện Stateless |
| 21 | [Strategy](21-strategy.md) | ⭐ | Chọn cổng thanh toán, cách tính phí ship | `Comparator`, `Map<String, Strategy>`, keyed services |
| 22 | [Template Method](22-template-method.md) | ⭐ | Quy trình import / xuất file | `JdbcTemplate`, `BackgroundService` |
| 23 | [Visitor](23-visitor.md) | 🔵 | Tính thuế, báo cáo trên cây sản phẩm; so với `switch` pattern matching | `FileVisitor`, `ExpressionVisitor` |

---

## Các cặp pattern hay bị nhầm

| Cặp | Khác nhau ở đâu |
|---|---|
| Strategy vs State | Strategy do **client chọn** thuật toán; State **tự chuyển** theo trạng thái nội bộ |
| Decorator vs Proxy | Decorator **thêm hành vi** và hay xếp chồng nhiều lớp; Proxy **kiểm soát truy cập** tới object thật |
| Adapter vs Facade | Adapter **đổi interface** của một thứ có sẵn; Facade **đơn giản hóa** cả một hệ thống con |
| Factory Method vs Abstract Factory | Factory Method tạo **một** sản phẩm; Abstract Factory tạo **một họ** sản phẩm đi cùng nhau |
| Observer vs Mediator | Observer: một nguồn phát, nhiều bên nghe; Mediator: một trung tâm điều phối nhiều bên |
| Template Method vs Strategy | Template Method dùng **kế thừa** (thay từng bước); Strategy dùng **composition** (thay cả thuật toán) |
| Chain of Responsibility vs Decorator | Mắt xích trong chain **có thể dừng** chuỗi; decorator gần như luôn gọi tiếp lớp trong |

## Pattern trong C# & Java hiện đại

| Pattern | Thường thu gọn thành |
|---|---|
| Strategy, Command | lambda / `Func<>` / `Function<>`, `Runnable` |
| Observer | C# `event`, Spring `@EventListener`, message broker |
| Iterator | `yield return`, `Stream`, `IEnumerable<T>` |
| Singleton | DI container: `AddSingleton`, bean mặc định |
| Builder | C# object initializer / `required` / `with`; Java record + Lombok `@Builder` |
| Visitor | `sealed` hierarchy + `switch` pattern matching (Java 21, C#) |
| Prototype | record + `with` (C#), copy constructor |
