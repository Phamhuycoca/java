# Chuyên đề Design Pattern (GoF) — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Viết thư mục `06-design-patterns/` gồm `ROADMAP.md` + 23 bài (mỗi pattern GoF một file `.md`) và cập nhật `README.md`, theo bản thiết kế đã duyệt.

**Architecture:** Trước tiên dựng một công cụ kiểm tra `check_lessons.py` (khung heading, thanh điều hướng, số câu phỏng vấn, độ dài, link nội bộ, biên dịch code Java thuần bằng JDK 21). Mỗi bài là một task: viết bài theo khung chung → chạy checker → commit. Task cuối cập nhật README và chạy checker toàn bộ.

**Tech Stack:** Markdown (GitHub-flavored, Mermaid tùy chọn), Java 21, Spring Boot 3.x (chỉ trong bài), Python 3.11 (checker), JDK 21 Temurin bản portable (biên dịch thử).

**Spec:** [docs/superpowers/specs/2026-12-06-design-patterns-design.md](../specs/2026-12-06-design-patterns-design.md) — đọc kỹ mục 4.2 (bảng pattern + bối cảnh) và 4.3 (khung bài) trước khi viết bất kỳ bài nào.

## Global Constraints

- Tiếng Việt, thuật ngữ giữ tiếng Anh; giọng văn và định dạng như `05-database-index/*.md` (đọc `05-database-index/02-btree-index.md` làm mẫu văn phong).
- Code: **Java 21**, Spring Boot 3.x; dùng `record`, `sealed`, `switch` pattern matching, lambda khi tự nhiên.
- Bối cảnh "áp dụng thật" = project **`bookstore-api`**, package `com.example.bookstore`, entity `Book`, `Author`, `Order`, `User` (mở rộng: thanh toán, giao hàng, khuyến mãi, thông báo, báo cáo, thể loại sách, combo/bộ sách). Mỗi bài tự định nghĩa lại type tối thiểu nó cần — **không phụ thuộc code bài khác**.
- Nếu bookstore gượng ép cho một pattern: được dùng ví dụ khác **và ghi chú lý do** trong bài.
- Mỗi bài có mục "Khi nào KHÔNG dùng" thực chất (ít nhất 2 trường hợp cụ thể), không chỉ ca ngợi pattern.
- Không dùng ví dụ sách giáo khoa (Pizza, Duck, Weather Station, Shape/Circle) cho phần "Áp dụng vào dự án".
- Độ dài: ⭐ 400–700 dòng; thường 300–450; 🔵 250–350.
- Câu hỏi phỏng vấn: 5–7 câu/bài, đáp án trong `<details><summary>Đáp án</summary>`.
- Bài tập: 3 mức **Cơ bản / Trung bình / Nâng cao**.
- Không tạo project Maven/Gradle; không commit code đã trích ra để biên dịch.
- Commit trên nhánh hiện tại như lịch sử repo (mỗi bài một commit), message tiếng Việt, kết thúc bằng `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`.

## Review Focus

1. **Code Java thuần không biên dịch được** (thiếu import, nhầm cú pháp `sealed`/`switch` pattern) → người học gõ lại bị lỗi. Checker biên dịch mọi khối Java thuần (Task 1, bước kiểm tra trong mỗi bài).
2. **Link chết** (bài trước/sau, link sang `02-spring-boot/*.md`, anchor) → checker kiểm tra link tương đối tới file tồn tại (Task 1).
3. **Phần Spring Boot sai API** (vd. `@EventListener` với `@Async` không bật `@EnableAsync`, self-invocation `@Transactional`) → không biên dịch được nên reviewer mỗi task phải đối chiếu với bài Spring Boot tương ứng; mỗi bài nêu rõ annotation/config cần bật.
4. **Hai pattern dễ nhầm giải thích mâu thuẫn giữa hai bài** (Strategy↔State, Decorator↔Proxy, Adapter↔Facade, Factory Method↔Abstract Factory) → mục 🔄 của cả hai bài phải dùng cùng một tiêu chí phân biệt (liệt kê trong bảng Task 3–25).
5. **Bài không đọc độc lập được** (dùng type định nghĩa ở bài khác) → checker biên dịch từng khối riêng lẻ nên type thiếu sẽ bị bắt.

---

## File Structure

| File | Trách nhiệm |
|---|---|
| `docs/superpowers/tools/check_lessons.py` | Checker: khung heading, nav, `<details>`, độ dài, link, biên dịch Java thuần |
| `docs/superpowers/tools/test_check_lessons.py` | Unit test cho checker (`unittest`) |
| `06-design-patterns/ROADMAP.md` | Lộ trình + nền tảng + bảng tra "vấn đề → pattern" |
| `06-design-patterns/NN-<slug>.md` × 23 | Một bài mỗi pattern |
| `README.md` | Thêm cây thư mục + mục chuyên đề |

---

### Task 1: Checker `check_lessons.py` + JDK 21 portable

**Files:**
- Create: `docs/superpowers/tools/check_lessons.py`
- Test: `docs/superpowers/tools/test_check_lessons.py`

**Interfaces:**
- Produces (CLI, dùng ở mọi task sau):
  `python docs/superpowers/tools/check_lessons.py <file.md>... [--javac PATH]` → in từng lỗi dạng `<file>:<line>: <message>`, exit 0 nếu không lỗi, 1 nếu có.
  `--javac` mặc định lấy từ biến môi trường `JAVAC21`; nếu không có thì bỏ qua bước biên dịch **và báo lỗi** `javac 21 not configured` (không âm thầm bỏ qua).
- Produces (Python, cho test): `check_file(path: Path, javac: str | None) -> list[str]`, và các hàm con `check_headings(text) -> list[str]`, `check_nav(text, path) -> list[str]`, `check_details(text) -> list[str]`, `check_length(text, path) -> list[str]`, `check_links(text, path) -> list[str]`, `extract_java_blocks(text) -> list[tuple[int, str]]` (số dòng, mã), `is_pure_java(code) -> bool`, `compile_block(code, javac) -> str | None` (None = OK, chuỗi = lỗi javac).

**Quy tắc checker (giá trị cố định):**
- Chỉ áp dụng các kiểm tra khung/nav/details/độ dài cho file khớp `06-design-patterns/\d\d-.*\.md`; `ROADMAP.md`, `README.md` chỉ kiểm tra link.
- `REQUIRED_HEADINGS` (đúng thứ tự, so khớp tiền tố dòng):
  `# Bài `, `## 🎯 Mục tiêu`, `## 🧰 Chuẩn bị`, `## 📚 Lý thuyết`, `### Vấn đề & ý tưởng`, `### Cấu trúc`, `### Ví dụ tối giản`, `## 🛒 Áp dụng vào dự án`, `### Code "trước"`, `### Refactor bằng pattern`, `### Phiên bản Spring Boot`, `## 🔍 Gặp ở đâu trong JDK & Spring`, `## ⚖️ Khi nào dùng / Khi nào KHÔNG dùng`, `## 🔄 So sánh với pattern dễ nhầm`, `## ⚠️ Lỗi thường gặp & Best practices`, `## 💼 Câu hỏi phỏng vấn`, `## 🏋️ Bài tập`, `## 🔗 Tài liệu tham khảo`. (`### Các biến thể` tùy chọn, không kiểm tra.)
- Nav: dòng 3 phải bắt đầu bằng `> Chuyên đề: Design Pattern · [← Bài trước](` và chứa `[Roadmap](ROADMAP.md)`; target bài trước/sau đúng theo bảng `NAV` trong script (bài 01 trước = `../README.md`, bài 23 sau = `../README.md` với text `[Về README →]`, còn lại là file số liền kề).
- `<details>`: số lần xuất hiện trong mục `## 💼` nằm trong [5, 7].
- Độ dài theo `LEVEL` (dict slug → `star|normal|basic`, lấy từ bảng Task 3–25): lỗi nếu số dòng < min×0.9 hoặc > max×1.15 với star (400,700), normal (300,450), basic (250,350).
- Link: mọi `](target)` không bắt đầu bằng `http`, `#`, `mailto:` → bỏ `#anchor`, resolve tương đối theo file, phải tồn tại.
- Java: khối ` ```java `. Bỏ qua nếu dòng đầu là `// trích đoạn`. `is_pure_java` = False nếu chứa `org.springframework`, `jakarta.`, `lombok`, hoặc annotation `@(Component|Service|Repository|Bean|Configuration|Autowired|Transactional|EventListener|RestController|Async|Value|Scope|Primary|Qualifier)\b`. Khối thuần: xóa dòng `package ...;`, bỏ `public ` ở khai báo type top-level (regex `^public\s+(?=(final |abstract |sealed |non-sealed )*(class|interface|record|enum)\b)`), ghi vào thư mục tạm `Block.java`, chạy `javac --release 21 -d <tmp> Block.java`.
- Mỗi bài phải có **≥ 2** khối Java thuần biên dịch được (lỗi `fewer than 2 compilable java blocks`).

- [ ] **Step 1: Lấy JDK 21 portable (máy chỉ có JDK 17, không cài vào hệ thống)**

```bash
SP="C:/Users/admin/AppData/Local/Temp/claude/s/203237317189/scratchpad"
curl -L -o "$SP/jdk21.zip" "https://api.adoptium.net/v3/binary/latest/21/ga/windows/x64/jdk/hotspot/normal/eclipse"
unzip -q "$SP/jdk21.zip" -d "$SP/jdk21"
ls "$SP"/jdk21/*/bin/javac.exe
```
Expected: in ra đúng một đường dẫn `.../jdk-21.../bin/javac.exe`. Dùng làm `JAVAC21` cho mọi task sau (scratchpad có thể bị xóa khi reboot → chạy lại bước này).

- [ ] **Step 2: Viết test thất bại** — `test_check_lessons.py` (`unittest`), các test:
  - `test_headings_missing_reports_first_missing`: văn bản thiếu `## 🔄 So sánh với pattern dễ nhầm` → kết quả chứa chuỗi `missing heading: ## 🔄 So sánh với pattern dễ nhầm`.
  - `test_headings_out_of_order`: hoán đổi `## 💼` và `## 🏋️` → có lỗi chứa `out of order`.
  - `test_details_count`: 4 khối `<details>` → 1 lỗi; 5 → 0; 8 → 1.
  - `test_nav_first_lesson`: `06-design-patterns/01-singleton.md` với dòng 3 `> Chuyên đề: Design Pattern · [← Bài trước](../README.md) · [Roadmap](ROADMAP.md) · [Bài sau →](02-factory-method.md)` → 0 lỗi; đổi `02-factory-method.md` thành `03-abstract-factory.md` → 1 lỗi.
  - `test_is_pure_java`: `"@Service class A {}"` → False; `"record Book(String t) {}"` → True; `"import org.springframework.x.Y;"` → False.
  - `test_compile_ok_and_fail` (skip nếu `JAVAC21` chưa đặt): `"public sealed interface P permits A {} \nfinal class A implements P {}\nclass M { static int f(P p){ return switch(p){ case A a -> 1; }; } }"` → None; `"class X { void f() { int y = ; } }"` → chuỗi khác None.
  - `test_fragment_skipped`: khối bắt đầu `// trích đoạn` không nằm trong danh sách khối được biên dịch.
  - `test_links`: link `](../02-spring-boot/01-spring-core.md#aop)` từ file trong `06-design-patterns/` → 0 lỗi; `](nope.md)` → 1 lỗi.

- [ ] **Step 3: Chạy test, xác nhận thất bại**
Run: `python -m unittest docs/superpowers/tools/test_check_lessons.py -v`
Expected: lỗi `ModuleNotFoundError`/`ImportError` cho `check_lessons`.

- [ ] **Step 4: Viết `check_lessons.py`** theo Interfaces và quy tắc ở trên. Thư mục tạm dùng `tempfile.TemporaryDirectory()`; đọc file UTF-8; trên Windows cấu hình `sys.stdout.reconfigure(encoding="utf-8")`.

- [ ] **Step 5: Chạy test, xác nhận qua**
Run: `JAVAC21="<đường dẫn ở Step 1>" python -m unittest docs/superpowers/tools/test_check_lessons.py -v`
Expected: tất cả OK, không test nào skip.

- [ ] **Step 6: Commit**
```bash
git add docs/superpowers/tools/
git commit -m "Thêm công cụ kiểm tra bài chuyên đề Design Pattern"
```

---

### Task 2: `06-design-patterns/ROADMAP.md`

**Files:**
- Create: `06-design-patterns/ROADMAP.md`

**Interfaces:**
- Consumes: danh sách 23 bài, slug, mức ở bảng Task 3–25.
- Produces: tiêu đề mục mỗi bài dạng `## N. <Tên> [⭐|🔵] → [bài học](NN-slug.md)` — README (Task 26) link về `ROADMAP.md`.

- [ ] **Step 1: Viết ROADMAP** theo mẫu `05-database-index/ROADMAP.md`, gồm theo thứ tự:
  1. `# 🧩 Design Pattern Roadmap: 23 pattern GoF áp dụng vào bookstore-api` + khẩu hiệu `**Nhận diện → Áp dụng → Đánh đổi**`.
  2. Chú thích: `⭐ = Must-know (dùng hằng ngày)`, `🔵 = biết là đủ`; môi trường Java 21; bối cảnh `bookstore-api` (link `../02-spring-boot/01-spring-core.md`); nên học sau Java Core bài OOP (`../01-java-core/02-oop.md`) và Spring Core.
  3. `## 0. Nền tảng` (khoảng 40–80 dòng): pattern là gì / không phải là gì; 3 nhóm GoF; nguyên tắc *program to an interface*, *composition over inheritance*, liên hệ SOLID (mỗi nguyên tắc 1–2 câu + pattern minh họa); cách đọc sơ đồ lớp dùng trong chuyên đề.
  4. Sơ đồ thứ tự học (khối code text, 3 nhóm).
  5. 23 mục bài, mỗi mục 3–5 gạch đầu dòng nội dung (lấy từ cột bối cảnh/JDK/so sánh ở bảng Task 3–25).
  6. `## Gặp vấn đề X → nghĩ tới pattern Y` — bảng ≥ 15 dòng (vd. "if/else chọn thuật toán theo loại → Strategy", "Đối tượng đổi hành vi theo trạng thái → State", "Bọc SDK bên thứ ba → Adapter").
  7. `## Thứ tự học gợi ý khi ít thời gian` — học 11 bài ⭐ trước theo thứ tự: Strategy, Template Method, Factory Method, Builder, Observer, Decorator, Proxy, Adapter, Facade, Chain of Responsibility, State.

- [ ] **Step 2: Kiểm tra**
Run: `grep -c "→ \[bài học\](" 06-design-patterns/ROADMAP.md` → Expected: `23`.
(Link check của ROADMAP chạy ở Task 26 khi đủ file.)

- [ ] **Step 3: Commit** — `git add 06-design-patterns/ROADMAP.md && git commit -m "Thêm ROADMAP chuyên đề Design Pattern"`

---

### Task 3–25: Một bài mỗi pattern

Mỗi task dưới đây theo **cùng một quy trình**; bảng cho các giá trị riêng.

**Quy trình chung (Task 3–25):**

**Files:** Create `06-design-patterns/<NN>-<slug>.md`

**Interfaces:** Consumes: checker Task 1 (`JAVAC21`). Produces: file bài có dòng 3 nav đúng bảng `NAV`.

- [ ] **Step 1: Đọc** bài Spring Boot liên quan (cột "Link chéo") để dùng đúng tên class/package đã có trong bookstore-api.
- [ ] **Step 2: Viết bài** theo khung spec mục 4.3, với:
  - Dòng 1: `# Bài <N>: <Tên pattern> (<tên Việt>)`; dòng 3: nav; dòng 5: `> **Bối cảnh:** ...` kể vấn đề ở cột "Bối cảnh".
  - `### Ví dụ tối giản`: 30–60 dòng Java thuần, biên dịch được độc lập.
  - `### Code "trước"`: Java thuần, biên dịch được, thể hiện rõ mùi code.
  - `### Refactor bằng pattern`: Java thuần, biên dịch được.
  - `### Phiên bản Spring Boot`: dùng `com.example.bookstore.<module>`; nêu annotation/config cần bật; link chéo.
  - `## 🔍`: các mục ở cột "JDK/Spring", mỗi mục chỉ ra vai trò của từng thành phần pattern.
  - `## 🔄`: so sánh với pattern ở cột "Dễ nhầm" bằng đúng tiêu chí ghi trong cột đó.
  - Khối Java là trích đoạn (không tự biên dịch được) bắt đầu bằng `// trích đoạn`.
- [ ] **Step 3: Chạy checker**
Run: `python docs/superpowers/tools/check_lessons.py 06-design-patterns/<NN>-<slug>.md --javac "$JAVAC21"`
Expected: exit 0, không in lỗi. Link tới bài *sau* chưa tồn tại là lỗi được chấp nhận duy nhất ở bước này (sẽ hết khi bài sau được viết; Task 26 kiểm tra lại toàn bộ).
- [ ] **Step 4: Commit** — `git add 06-design-patterns/<NN>-<slug>.md && git commit -m "Thêm bài <N>: <Tên pattern>"`

**Bảng giá trị riêng:**

| Task | NN-slug | Mức | Bối cảnh (bookstore-api) | JDK/Spring | Dễ nhầm — tiêu chí | Link chéo |
|---|---|---|---|---|---|---|
| 3 | 01-singleton | normal | Cấu hình/bộ đếm dùng chung; vì sao để Spring container quản lý thay vì tự viết | `Runtime.getRuntime()`, bean scope singleton | Singleton vs Spring bean singleton — *ai* kiểm soát số instance (class vs container) | `02-spring-boot/01-spring-core.md` |
| 4 | 02-factory-method | star | Tạo `NotificationSender` theo kênh EMAIL/SMS/PUSH | `Calendar.getInstance()`, `List.of`, `FactoryBean` | vs Abstract Factory — tạo *một* sản phẩm vs *họ* sản phẩm liên quan; vs Simple Factory | `02-spring-boot/11-mail-notification.md` |
| 5 | 03-abstract-factory | normal | Bộ client cho từng nhà vận chuyển GHN/GHTK (tạo vận đơn + tra cứu + tính phí) | `DocumentBuilderFactory`, `ConnectionFactory` | vs Factory Method — như Task 4 | `02-spring-boot/01-spring-core.md` |
| 6 | 04-builder | star | Dựng `Order` và `BookSearchCriteria` nhiều tham số tùy chọn; Lombok `@Builder`, record + builder | `StringBuilder`, `HttpRequest.newBuilder()`, `UriComponentsBuilder` | vs telescoping constructor / static factory — số tham số tùy chọn & bất biến | `02-spring-boot/03-rest-api.md` |
| 7 | 05-prototype | basic | Nhân bản đơn hàng mẫu / chương trình khuyến mãi; copy nông vs sâu | `Cloneable`/`clone()`, bean scope `prototype` | Prototype pattern vs scope `prototype` của Spring — sao chép trạng thái vs tạo mới | `02-spring-boot/01-spring-core.md` |
| 8 | 06-adapter | star | Bọc SDK VNPay/MoMo về interface `PaymentGateway` chung | `Arrays.asList`, `InputStreamReader`, `HandlerAdapter` | vs Facade — *đổi* interface cho khớp vs *đơn giản hóa* nhiều interface; vs Decorator | `02-spring-boot/03-rest-api.md` |
| 9 | 07-bridge | basic | Loại báo cáo (doanh thu/tồn kho sách) × định dạng xuất (PDF/Excel) | JDBC `DriverManager`/`Driver`, SLF4J binding | vs Strategy — tách *hai chiều* trừu tượng/hiện thực vs thay *một* thuật toán | `02-spring-boot/12-file-handling.md` |
| 10 | 08-composite | normal | Cây thể loại sách; combo/bộ sách tính giá đệ quy | `java.awt.Container`, `CompositeCacheManager` | vs Decorator — *nhiều* con vs bọc *một* đối tượng | `02-spring-boot/08-caching.md` |
| 11 | 09-decorator | star | Thêm cache/log/retry quanh `BookService`; tính giá nhiều lớp phụ phí | `BufferedInputStream`, `Collections.unmodifiableList` | vs Proxy — *thêm hành vi*, client tự xếp lớp vs *kiểm soát truy cập*, client không biết; vs Adapter | `02-spring-boot/08-caching.md` |
| 12 | 10-facade | star | `CheckoutFacade` gói tồn kho + thanh toán + giao hàng + thông báo | `JdbcTemplate`, SLF4J | vs Adapter — như Task 8; vs Mediator — một chiều vs các bên gọi qua lại | `02-spring-boot/03-rest-api.md` |
| 13 | 11-flyweight | basic | Chia sẻ dữ liệu bất biến (tỉnh/thành, `Currency`, nhà xuất bản) khi load nhiều sách | `Integer.valueOf` cache, string pool | vs cache/Singleton — chia sẻ *trạng thái nội tại* nhiều instance vs một instance | `01-java-core/04-string.md` |
| 14 | 12-proxy | star | Lazy-load, kiểm quyền; AOP proxy, lỗi self-invocation `@Transactional`/`@Cacheable` | `java.lang.reflect.Proxy`, Spring AOP (JDK vs CGLIB), Hibernate lazy proxy | vs Decorator — như Task 11 | `02-spring-boot/01-spring-core.md`, `06-spring-data-jpa.md` |
| 15 | 13-chain-of-responsibility | star | Chuỗi kiểm tra đơn: tồn kho → giới hạn số lượng → gian lận → mã giảm giá | Servlet `Filter`, Spring Security `SecurityFilterChain`, `HandlerInterceptor` | vs Decorator — có thể *dừng* chuỗi vs luôn gọi tiếp | `02-spring-boot/07-spring-security.md` |
| 16 | 14-command | normal | Thao tác admin có undo (đổi giá, ẩn sách); hàng đợi job | `Runnable`, `Callable`, `ExecutorService` | vs Strategy — đóng gói *yêu cầu* (có thể lưu/undo) vs *thuật toán* | `02-spring-boot/10-async-messaging.md` |
| 17 | 15-interpreter | basic | Luật khuyến mãi dạng biểu thức `total > 500000 AND category = 'BOOK'`; dùng `sealed` + record làm AST | `java.util.regex.Pattern`, Spring SpEL | vs Composite — Composite là cấu trúc, Interpreter thêm *ngữ nghĩa đánh giá* | `02-spring-boot/01-spring-core.md` |
| 18 | 16-iterator | basic | Duyệt sách/đơn hàng theo lô từ DB/API phân trang | `Iterator`, `Spliterator`, Spring Data `Slice`/`Stream` | Iterator ngoài vs `forEach`/Stream (iterator trong) | `02-spring-boot/06-spring-data-jpa.md`, `01-java-core/10-stream-api.md` |
| 19 | 17-mediator | basic | Điều phối các bước giữa service mà không gọi chéo (đặt hàng ↔ kho ↔ ví) | `DispatcherServlet`, `ApplicationEventPublisher` (gần) | vs Observer — trung tâm *biết và điều phối* vs phát sự kiện không biết ai nghe; vs Facade | `02-spring-boot/10-async-messaging.md` |
| 20 | 18-memento | basic | Lưu nháp giỏ hàng / khôi phục bản sách trước khi sửa (undo) | snapshot bằng record, `Serializable` | vs Command undo — lưu *trạng thái* vs lưu *thao tác ngược* | — |
| 21 | 19-observer | star | Đặt hàng xong → gửi mail, cộng điểm, cập nhật thống kê | `ApplicationEvent`/`@EventListener`, `@TransactionalEventListener`, `Flow` | vs Mediator — như Task 19; vs pub/sub qua message broker | `02-spring-boot/10-async-messaging.md`, `11-mail-notification.md` |
| 22 | 20-state | star | Vòng đời `Order`: NEW → PAID → SHIPPING → DELIVERED / CANCELLED; chặn chuyển trạng thái sai | `sealed` + `switch` (Java 21); giới thiệu Spring State Machine | vs Strategy — *ai đổi*: state tự chuyển nội bộ vs client chọn strategy | `02-spring-boot/06-spring-data-jpa.md` |
| 23 | 21-strategy | star | Chọn cổng thanh toán / cách tính phí ship; inject `Map<String, PaymentStrategy>` | `Comparator`, `ResourceLoader`, `PasswordEncoder` | vs State — như Task 22; vs Template Method — composition vs inheritance | `02-spring-boot/01-spring-core.md` |
| 24 | 22-template-method | star | Import sách từ CSV/Excel: đọc → validate → lưu, các bước đọc khác nhau | `JdbcTemplate`/callback, `AbstractList`, `HttpServlet` | vs Strategy — như Task 23 | `02-spring-boot/12-file-handling.md` |
| 25 | 23-visitor | basic | Tính thuế / xuất báo cáo trên cây sản phẩm nhiều loại (sách giấy, ebook, combo); so với `sealed` + `switch` Java 21 | `FileVisitor`, `ElementVisitor` | Visitor cổ điển (double dispatch) vs pattern matching `switch` | `01-java-core/02-oop.md` |

Nav (`NAV` trong checker): bài N có trước = bài N−1 (bài 1: `../README.md`), sau = bài N+1 (bài 23: `[Về README →](../README.md)`).

---

### Task 26: Cập nhật README + kiểm tra toàn bộ

**Files:**
- Modify: `README.md` (cây thư mục ở đầu file; thêm mục mới sau mục "Chuyên đề: Database Index", trước "## Cách học gợi ý")

**Interfaces:**
- Consumes: 23 file bài + `ROADMAP.md`.

- [ ] **Step 1: Sửa cây thư mục** — thêm sau khối `05-database-index/`:
```
└── 06-design-patterns/
    ├── ROADMAP.md                ← chuyên đề Design Pattern GoF (23 bài)
    ├── 01-singleton.md
    ├── ...
    └── 23-visitor.md
```
- [ ] **Step 2: Thêm mục** `## Chuyên đề: Design Pattern (GoF) ([ROADMAP](06-design-patterns/ROADMAP.md))`, dòng khẩu hiệu `*Nhận diện → Áp dụng → Đánh đổi* · Java 21, áp dụng vào project bookstore-api.`, ghi chú `> Nên học sau Spring Core (giai đoạn 2, bài 1).`, bảng cột `| # | Bài | Nhóm | Must-know |` với 23 dòng; Nhóm = Creational/Structural/Behavioral; Must-know = ⭐ cho mức star, 🔵 cho basic, trống cho normal.
- [ ] **Step 3: Kiểm tra toàn bộ**
Run: `python docs/superpowers/tools/check_lessons.py 06-design-patterns/*.md README.md --javac "$JAVAC21"`
Expected: exit 0, không lỗi nào (kể cả link bài sau).
- [ ] **Step 4: Kiểm tra số file** — `ls 06-design-patterns/*.md | wc -l` → `24`.
- [ ] **Step 5: Commit** — `git add README.md && git commit -m "Thêm chuyên đề Design Pattern vào README"`
