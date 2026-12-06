# Thiết kế: Chuyên đề Design Pattern (GoF)

Ngày: 2026-12-06 · Thư mục đích: `06-design-patterns/`

## 1. Mục đích & lý do

Thêm chuyên đề **Design Pattern** vào bộ tài liệu tự học `tailieu`. Người học muốn **học để áp dụng vào dự án thật** (backend Java / Spring Boot), không chỉ để biết định nghĩa hay trả lời phỏng vấn. Vì vậy mỗi bài phải giúp người đọc:

1. Hiểu cấu trúc pattern.
2. **Nhận ra** chỗ trong code thực tế cần pattern đó (mùi code "trước").
3. Viết được phiên bản Java 21 / Spring Boot dùng được ngay.
4. Biết khi nào **không** nên dùng (tránh over-engineering).

## 2. Mục tiêu / Không làm / Thất bại nếu

**Mục tiêu**
- 23 pattern GoF, **mỗi pattern một file `.md`** chi tiết.
- `ROADMAP.md` cho chuyên đề + cập nhật `README.md` gốc.
- Giữ đúng phong cách và khung bài của các chuyên đề đã có (xem mục 4).

**Không làm**
- Không viết các pattern ngoài GoF (Repository, DTO, Outbox, Saga, CQRS, Circuit Breaker…). Người dùng đã chọn phạm vi chỉ 23 pattern GoF.
- Không tạo project Maven/Gradle chạy được kèm theo; code nằm trong bài (như các chuyên đề trước).
- Không có bài riêng cho SOLID/UML; phần nền tảng ngắn gọn nằm trong `ROADMAP.md`.

**Thất bại nếu** (dù đủ 23 file)
- Ví dụ toàn kiểu sách giáo khoa (Pizza, Duck, Weather Station) khiến người học không thấy liên hệ với dự án.
- Bài nào cũng khuyên dùng pattern, không có mục "khi nào không nên dùng".
- Code Java cũ kiểu Java 6 (không dùng `record`, `sealed`, `switch` pattern matching, lambda khi phù hợp).
- Bài này phụ thuộc chặt vào code của bài khác, không đọc độc lập được.

## 3. Các cách tiếp cận đã cân nhắc

| Cách | Mô tả | Đánh đổi |
|---|---|---|
| 1. Ví dụ độc lập mỗi bài | Ví dụ kinh điển riêng cho từng pattern | Dễ hiểu nhưng xa thực tế, khó "nhận ra chỗ cần dùng" |
| 2. Một dự án xuyên suốt | Cả 23 pattern giải vấn đề trong cùng một hệ thống (bookstore) | Rất thực tế nhưng vài pattern bị gượng ép; bài sau phụ thuộc bài trước |
| **3. Kết hợp 3 tầng** ✅ | Ví dụ tối giản → áp dụng thật trong bối cảnh bookstore → gặp ở đâu trong JDK/Spring | Dài hơn mỗi bài, nhưng vừa dạy cấu trúc vừa luyện kỹ năng nhận diện |

**Người dùng chọn cách 3.**

## 4. Thiết kế đã chốt

### 4.1 Cấu trúc thư mục

```
06-design-patterns/
├── ROADMAP.md
├── 01-singleton.md
├── 02-factory-method.md
├── 03-abstract-factory.md
├── 04-builder.md
├── 05-prototype.md
├── 06-adapter.md
├── 07-bridge.md
├── 08-composite.md
├── 09-decorator.md
├── 10-facade.md
├── 11-flyweight.md
├── 12-proxy.md
├── 13-chain-of-responsibility.md
├── 14-command.md
├── 15-interpreter.md
├── 16-iterator.md
├── 17-mediator.md
├── 18-memento.md
├── 19-observer.md
├── 20-state.md
├── 21-strategy.md
├── 22-template-method.md
└── 23-visitor.md
```

Thứ tự theo 3 nhóm GoF: Creational (1–5), Structural (6–12), Behavioral (13–23).

### 4.2 Danh sách bài, ⭐ và bối cảnh áp dụng (đề xuất của Claude)

⭐ = dùng thường xuyên trong backend Spring → bài dài, kỹ. 🔵 = "biết là đủ" → bài ngắn hơn (vẫn đủ khung).

**Bối cảnh "áp dụng thật" = project `bookstore-api` của giai đoạn 2** (người dùng chọn). Dùng đúng package `com.example.bookstore` và tên entity đã có: `Book`, `Author`, `Order`, `User` (xem `02-spring-boot/01-spring-core.md`, `06-spring-data-jpa.md`). Bookstore được mở rộng tự nhiên với các phần cần cho pattern: thanh toán, giao hàng, khuyến mãi, thông báo, báo cáo, danh mục sách, combo sách. Mỗi bài **tự định nghĩa lại** vài type tối thiểu mình cần (vd. `record Book(...)` rút gọn) để đọc độc lập được; không phụ thuộc code bài khác. Khi pattern liên quan tới một bài Spring Boot, phần "Phiên bản Spring Boot" link thẳng tới bài đó (vd. Proxy → `01-spring-core.md` AOP, Observer → `10-async-messaging.md`, Decorator → `08-caching.md`, Chain of Responsibility → `07-spring-security.md`).

Ghi chú: cột "Bối cảnh" dưới đây viết chung là "sản phẩm/đơn hàng"; khi viết, quy về miền bookstore (sản phẩm = sách; combo = bộ sách; danh mục = thể loại sách).

| # | Pattern | Nhóm | Mức | Bối cảnh áp dụng đề xuất | Trong JDK/Spring |
|---|---|---|---|---|---|
| 1 | Singleton | C | | Cấu hình/cache cục bộ; vì sao trong Spring thường để container quản lý (bean scope singleton) | `Runtime.getRuntime()`, bean scope mặc định |
| 2 | Factory Method | C | ⭐ | Tạo `NotificationSender` theo kênh (email/SMS/push) | `Calendar.getInstance()`, `FactoryBean` |
| 3 | Abstract Factory | C | | Bộ client cho từng nhà vận chuyển (GHN/GHTK: tạo đơn + tra cứu + tính phí) | `DocumentBuilderFactory`, `ConnectionFactory` |
| 4 | Builder | C | ⭐ | Dựng `Order` / query tìm kiếm sản phẩm nhiều tham số tùy chọn; Lombok `@Builder` | `StringBuilder`, `HttpRequest.newBuilder()`, `UriComponentsBuilder` |
| 5 | Prototype | C | 🔵 | Nhân bản đơn hàng mẫu / chương trình khuyến mãi; copy sâu vs nông | `Cloneable`, bean scope `prototype` |
| 6 | Adapter | S | ⭐ | Bọc SDK cổng thanh toán bên thứ ba (VNPay/MoMo) về interface `PaymentGateway` chung | `Arrays.asList`, `HandlerAdapter` |
| 7 | Bridge | S | 🔵 | Loại báo cáo (doanh thu/tồn kho) × định dạng xuất (PDF/Excel) | JDBC `Driver` |
| 8 | Composite | S | | Danh mục sản phẩm dạng cây; combo/gói sản phẩm tính giá | `java.awt.Container`, `CompositeCacheManager` |
| 9 | Decorator | S | ⭐ | Thêm cache/log/retry quanh `ProductService`; tính giá nhiều lớp phụ phí | `BufferedInputStream`, `Collections.unmodifiableList` |
| 10 | Facade | S | ⭐ | `CheckoutFacade` gói kho + thanh toán + giao hàng + thông báo | `JdbcTemplate` (một phần), SLF4J |
| 11 | Flyweight | S | 🔵 | Chia sẻ dữ liệu bất biến (thông tin tỉnh/thành, đơn vị tiền tệ) | `Integer.valueOf` cache, string pool |
| 12 | Proxy | S | ⭐ | Lazy-load, kiểm quyền; giải thích AOP proxy của Spring (`@Transactional` self-invocation) | `java.lang.reflect.Proxy`, Spring AOP, Hibernate lazy proxy |
| 13 | Chain of Responsibility | B | ⭐ | Chuỗi kiểm tra đơn hàng (tồn kho → giới hạn → gian lận → khuyến mãi) | Servlet `Filter`, Spring Security filter chain |
| 14 | Command | B | | Thao tác admin có undo / hàng đợi job; đóng gói yêu cầu | `Runnable`, `Callable` |
| 15 | Interpreter | B | 🔵 | Luật khuyến mãi dạng biểu thức đơn giản (`total > 500000 AND category = 'BOOK'`) | `java.util.regex.Pattern`, Spring SpEL |
| 16 | Iterator | B | 🔵 | Duyệt dữ liệu phân trang từ API/DB theo lô | `Iterator`, `Spliterator`, Spring Data `Slice` |
| 17 | Mediator | B | 🔵 | Điều phối các bước giữa các service mà không gọi chéo nhau | `ApplicationEventPublisher` (gần), `DispatcherServlet` |
| 18 | Memento | B | 🔵 | Lưu nháp giỏ hàng / khôi phục trạng thái trước khi sửa | (ít) — `Serializable` snapshot |
| 19 | Observer | B | ⭐ | Đặt hàng xong → gửi mail, cộng điểm, cập nhật thống kê | `ApplicationEvent`/`@EventListener`, `Flow` |
| 20 | State | B | ⭐ | Vòng đời đơn hàng (NEW → PAID → SHIPPING → DELIVERED / CANCELLED) | Spring State Machine (giới thiệu) |
| 21 | Strategy | B | ⭐ | Chọn cổng thanh toán / cách tính phí ship; inject `Map<String, Strategy>` | `Comparator`, `ResourceLoader` |
| 22 | Template Method | B | ⭐ | Quy trình import/xuất file (đọc → validate → lưu) với các bước khác nhau | `JdbcTemplate`, `AbstractController`, `HttpServlet` |
| 23 | Visitor | B | 🔵 | Tính thuế / xuất báo cáo trên cây sản phẩm nhiều loại; so sánh với `sealed` + `switch` pattern matching Java 21 | `FileVisitor`, `ElementVisitor` |

Nếu bối cảnh bookstore gượng ép cho một pattern, được phép dùng ví dụ khác **và ghi chú lý do** trong bài.

### 4.3 Khung mỗi bài

Giữ khung chung của repo, thêm các mục riêng cho pattern:

```
# Bài N: <Tên pattern> (<tên tiếng Việt nếu có>)

> Chuyên đề: Design Pattern · [← Bài trước](...) · [Roadmap](ROADMAP.md) · [Bài sau →](...)

> **Bối cảnh:** một đoạn ngắn kể vấn đề thật trong bookstore-api dẫn tới pattern.

## 🎯 Mục tiêu
## 🧰 Chuẩn bị            (kiến thức cần trước, bài liên quan)
## 📚 Lý thuyết
### Vấn đề & ý tưởng       (intent GoF diễn giải dễ hiểu)
### Cấu trúc               (sơ đồ lớp bằng ASCII hoặc Mermaid classDiagram + vai trò từng thành phần)
### Ví dụ tối giản         (tầng 1: ~30–60 dòng Java thuần)
### Các biến thể           (nếu có, vd. Singleton: enum/holder/DCL)
## 🛒 Áp dụng vào dự án    (tầng 2)
### Code "trước": mùi code (if/else dài, gọi chéo, ...)
### Refactor bằng pattern
### Phiên bản Spring Boot  (bean, DI, @Component, Map<String, X>, event...)
## 🔍 Gặp ở đâu trong JDK & Spring   (tầng 3)
## ⚖️ Khi nào dùng / Khi nào KHÔNG dùng
## 🔄 So sánh với pattern dễ nhầm     (vd. Strategy vs State, Decorator vs Proxy)
## ⚠️ Lỗi thường gặp & Best practices
## 💼 Câu hỏi phỏng vấn    (đáp án trong <details>)
## 🏋️ Bài tập              (Cơ bản / Trung bình / Nâng cao)
## 🔗 Tài liệu tham khảo
```

### 4.4 Quy ước

- Ngôn ngữ: tiếng Việt, thuật ngữ giữ tiếng Anh (như các chuyên đề trước).
- Code: **Java 21**, Spring Boot 3.x; dùng `record`, `sealed`, `switch` pattern matching, lambda khi tự nhiên.
- Độ dài: bài ⭐ khoảng 400–700 dòng; bài thường 300–450; bài 🔵 khoảng 250–350.
- Sơ đồ: ASCII hoặc Mermaid (GitHub render được).
- Câu hỏi phỏng vấn: 5–7 câu/bài, đáp án trong `<details>`.
- **Kiểm tra code (quyết định của Claude):** code Java thuần (ví dụ tối giản + phần refactor không dùng Spring) được trích ra và biên dịch thử bằng JDK 21 trong thư mục tạm (scratchpad) để bắt lỗi; code Spring chỉ rà soát kỹ, không chạy. Không commit code đã trích.
- Liên kết chéo với bài Java Core/Spring Boot liên quan khi hữu ích (vd. Proxy ↔ Spring Core/AOP, Observer ↔ Async & Messaging).

### 4.5 ROADMAP.md

Theo mẫu `05-database-index/ROADMAP.md`: tiêu đề + khẩu hiệu, chú thích ⭐/🔵, sơ đồ thứ tự học, **phần nền tảng ngắn** (pattern là gì, 3 nhóm GoF, liên hệ SOLID — composition over inheritance, program to an interface), sau đó mỗi bài một mục với link + 3–5 gạch đầu dòng nội dung. Cuối có **bảng "Gặp vấn đề X → nghĩ tới pattern Y"** để tra cứu nhanh khi làm dự án, và gợi ý thứ tự học ưu tiên (học các bài ⭐ trước nếu ít thời gian).

### 4.6 README.md

Thêm mục "Chuyên đề: Design Pattern (GoF)" với bảng 23 bài (cột Nhóm, Must-know), và thêm nhánh `06-design-patterns/` vào cây thư mục.

## 5. Để lại cho người viết

- Nội dung chi tiết từng bài, ví dụ code cụ thể, câu hỏi phỏng vấn và bài tập.
- Đổi bối cảnh áp dụng ở bảng 4.2 nếu tìm được ví dụ tự nhiên hơn (giữ trong miền bookstore khi có thể).
- Chọn ASCII hay Mermaid cho từng sơ đồ.
- Commit theo từng nhóm hoặc từng bài — tùy kế hoạch.
