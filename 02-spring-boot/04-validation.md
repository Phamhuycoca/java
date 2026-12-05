# Bài 4: Validation

> Giai đoạn 2: Spring Boot Backend · [← Bài trước](03-rest-api.md) · [Roadmap](ROADMAP.md) · [Bài sau →](05-exception-handling.md)

## 🎯 Mục tiêu

- Dùng **Jakarta Bean Validation** (`jakarta.validation.constraints.*`) để kiểm tra dữ liệu đầu vào.
- Phân biệt và dùng đúng **`@Valid`** và **`@Validated`** (bao gồm validation groups, validate tham số method).
- Viết **Custom Validator** (một field và cross-field), tùy chỉnh message i18n.
- Biết exception nào được ném ra để xử lý tập trung ở Bài 5.

## 🧰 Chuẩn bị

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```

> Từ Spring Boot 2.3, validation **không** còn nằm trong `spring-boot-starter-web`. Thiếu starter này, `@Valid` sẽ bị bỏ qua âm thầm. Starter kéo theo **Hibernate Validator** — implementation tham chiếu của Jakarta Bean Validation 3.x (namespace `jakarta.validation`).

## 📚 Lý thuyết

### 1. Bean Validation (jakarta.validation)

**Là gì?** Một **đặc tả chuẩn** (Jakarta Bean Validation) cho phép khai báo ràng buộc bằng annotation trên field/tham số, sau đó một `Validator` kiểm tra và trả về tập `ConstraintViolation`.

**Tại sao?** Validation khai báo (declarative), tái sử dụng, tách khỏi logic nghiệp vụ, và tự tích hợp với Spring MVC, JPA (validate trước khi persist), `@ConfigurationProperties`.

**Các constraint thông dụng:**

| Annotation | Ý nghĩa | Lưu ý |
|------------|---------|-------|
| `@NotNull` | Khác `null` | `""` vẫn hợp lệ |
| `@NotEmpty` | Khác null và length/size > 0 | String, Collection, Map, mảng |
| `@NotBlank` | Khác null và có ít nhất 1 ký tự không phải khoảng trắng | Chỉ cho `CharSequence` |
| `@Size(min, max)` | Độ dài/kích thước | `null` được coi là hợp lệ |
| `@Min`, `@Max` | Số nguyên trong khoảng | |
| `@DecimalMin`, `@DecimalMax` | Số thập phân (`"0.01"`) | Có `inclusive` |
| `@Positive`, `@PositiveOrZero`, `@Negative` | Dấu | |
| `@Digits(integer, fraction)` | Số chữ số | Hợp với `BigDecimal` tiền tệ |
| `@Email` | Định dạng email | Khá lỏng; có thể thêm `regexp` |
| `@Pattern(regexp)` | Khớp regex | |
| `@Past`, `@PastOrPresent`, `@Future`, `@FutureOrPresent` | Thời gian | |
| `@AssertTrue`, `@AssertFalse` | Boolean | Hay dùng cho cross-field đơn giản |

> ⚠️ Quy ước quan trọng: **hầu hết constraint coi `null` là hợp lệ** (trừ `@NotNull`, `@NotEmpty`, `@NotBlank`). Muốn bắt buộc + định dạng thì kết hợp: `@NotBlank @Email`.

**Áp dụng cho DTO của project:**

```java
package com.example.bookstore.book.web;

import jakarta.validation.constraints.*;

public record CreateBookRequest(
        @NotBlank(message = "Tiêu đề không được để trống")
        @Size(max = 255)
        String title,

        @NotBlank
        @Pattern(regexp = "^(97[89])\\d{10}$", message = "ISBN-13 không hợp lệ")
        String isbn,

        @NotNull
        @DecimalMin(value = "0.01", message = "Giá phải lớn hơn 0")
        @Digits(integer = 10, fraction = 2)
        BigDecimal price,

        @PositiveOrZero
        Integer stock,

        @NotNull
        Long authorId
) {}
```

**Validate object lồng nhau và phần tử collection** — cần `@Valid` để "đi sâu" vào trong:

```java
public record CreateOrderRequest(
        @NotNull @Valid ShippingAddress address,
        @NotEmpty @Size(max = 50) List<@Valid OrderItemRequest> items,
        @Size(max = 500) String note
) {}

public record OrderItemRequest(
        @NotNull Long bookId,
        @Min(1) @Max(99) int quantity
) {}

public record ShippingAddress(
        @NotBlank String receiver,
        @NotBlank @Pattern(regexp = "^0\\d{9}$") String phone,
        @NotBlank String street,
        @NotBlank String city
) {}
```

**Validate thủ công bằng `Validator`** (ví dụ trong batch import CSV):

```java
@Service
public class BookImportService {
    private final jakarta.validation.Validator validator;

    public BookImportService(jakarta.validation.Validator validator) { this.validator = validator; }

    public List<String> validateRow(CreateBookRequest row) {
        Set<ConstraintViolation<CreateBookRequest>> violations = validator.validate(row);
        return violations.stream()
                .map(v -> v.getPropertyPath() + ": " + v.getMessage())
                .toList();
    }
}
```

### 2. @Valid / @Validated

**`@Valid`** (`jakarta.validation.Valid`) — annotation chuẩn: kích hoạt validation và **cascade** vào object lồng nhau. **`@Validated`** (`org.springframework.validation.annotation.Validated`) — annotation của Spring: hỗ trợ **validation groups** và bật **method validation** khi đặt trên class.

| | `@Valid` | `@Validated` |
|--|----------|--------------|
| Thuộc | Jakarta (chuẩn) | Spring |
| Cascade field lồng nhau | ✅ | ❌ (dùng `@Valid` trên field) |
| Validation groups | ❌ | ✅ `@Validated(OnCreate.class)` |
| Đặt trên class để validate tham số method (`@PathVariable`, `@RequestParam`, service) | ❌ | ✅ |

**Validate request body trong controller:**

```java
@PostMapping
public ResponseEntity<ApiResponse<BookResponse>> create(@Valid @RequestBody CreateBookRequest request) {
    ...
}
```

Nếu không hợp lệ → Spring ném **`MethodArgumentNotValidException`** (→ 400). Ta sẽ chuyển nó thành `ProblemDetail` đẹp ở Bài 5.

**Validate `@PathVariable` / `@RequestParam`:**

```java
@RestController
@RequestMapping("/api/v1/books")
@Validated   // cần thiết với Spring Boot < 3.2 để bật method validation
public class BookController {

    @GetMapping("/{id}")
    public BookResponse getById(@PathVariable @Positive Long id) { ... }

    @GetMapping("/search")
    public List<BookResponse> search(@RequestParam @NotBlank @Size(min = 2) String keyword) { ... }
}
```

Exception tương ứng:

| Phiên bản | Ràng buộc trên tham số đơn giản | Exception |
|-----------|---------------------------------|-----------|
| Spring 6.0 / Boot 3.0–3.1 | Cần `@Validated` trên class | `ConstraintViolationException` (mặc định thành **500** nếu không xử lý!) |
| Spring 6.1+ / Boot 3.2+ | Spring MVC **tự** áp dụng method validation khi có constraint trên tham số | `HandlerMethodValidationException` (→ 400) |

> Từ Boot 3.2, nếu bạn vẫn đặt `@Validated` trên controller thì AOP proxy cũng validate và ném `ConstraintViolationException`. Hãy thống nhất một cách và xử lý **cả hai** exception trong `@ControllerAdvice` cho chắc chắn.

**Validation groups** — cùng một DTO nhưng luật khác nhau khi tạo/cập nhật:

```java
public interface OnCreate {}
public interface OnUpdate {}

public record BookUpsertRequest(
        @Null(groups = OnCreate.class) @NotNull(groups = OnUpdate.class) Long id,
        @NotBlank(groups = {OnCreate.class, OnUpdate.class}) String title,
        @NotNull(groups = OnCreate.class) BigDecimal price
) {}

@PostMapping
public BookResponse create(@Validated(OnCreate.class) @RequestBody BookUpsertRequest req) { ... }

@PutMapping("/{id}")
public BookResponse update(@Validated(OnUpdate.class) @RequestBody BookUpsertRequest req) { ... }
```

> Constraint không khai báo `groups` thuộc group `Default`. Khi chỉ định `@Validated(OnCreate.class)`, các constraint `Default` sẽ **không** chạy — trừ khi `OnCreate extends Default`. Groups dễ gây rối; thường **tách DTO riêng** (`CreateBookRequest`, `UpdateBookRequest`) sẽ rõ ràng hơn.

**Validate ở tầng service** (bảo vệ cả khi gọi từ nơi khác controller, ví dụ message consumer):

```java
@Service
@Validated
public class OrderService {
    public OrderResponse place(@Valid CreateOrderRequest request) { ... }   // ném ConstraintViolationException
    public void cancel(@NotNull Long orderId, @NotBlank String reason) { ... }
}
```

### 3. Custom Validator

**Khi nào?** Khi luật không có sẵn: ISBN checksum, mã giảm giá tồn tại, so sánh hai field (`startDate < endDate`), email chưa đăng ký...

**a) Validator cho một field — kiểm tra checksum ISBN-13:**

```java
@Documented
@Constraint(validatedBy = IsbnValidator.class)
@Target({ElementType.FIELD, ElementType.PARAMETER, ElementType.RECORD_COMPONENT})
@Retention(RetentionPolicy.RUNTIME)
public @interface ValidIsbn {
    String message() default "{bookstore.isbn.invalid}";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

public class IsbnValidator implements ConstraintValidator<ValidIsbn, String> {
    @Override
    public boolean isValid(String value, ConstraintValidatorContext ctx) {
        if (value == null) return true;          // để @NotBlank lo việc bắt buộc
        String digits = value.replace("-", "");
        if (!digits.matches("\\d{13}")) return false;
        int sum = 0;
        for (int i = 0; i < 12; i++) {
            int d = digits.charAt(i) - '0';
            sum += (i % 2 == 0) ? d : d * 3;
        }
        int check = (10 - sum % 10) % 10;
        return check == digits.charAt(12) - '0';
    }
}
```

> Ba thuộc tính `message`, `groups`, `payload` là **bắt buộc** theo đặc tả.

**b) Validator dùng Spring bean — "email chưa tồn tại":** `ConstraintValidator` được tạo bởi `SpringConstraintValidatorFactory` nên **inject bean được**.

```java
@Constraint(validatedBy = UniqueEmailValidator.class)
@Target({ElementType.FIELD, ElementType.RECORD_COMPONENT})
@Retention(RetentionPolicy.RUNTIME)
public @interface UniqueEmail {
    String message() default "Email đã được sử dụng";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

public class UniqueEmailValidator implements ConstraintValidator<UniqueEmail, String> {
    private final UserRepository userRepository;

    public UniqueEmailValidator(UserRepository userRepository) { this.userRepository = userRepository; }

    @Override
    public boolean isValid(String email, ConstraintValidatorContext ctx) {
        return email == null || !userRepository.existsByEmailIgnoreCase(email);
    }
}
```

> ⚠️ Validator gọi DB **không thay thế** unique constraint ở DB: hai request đồng thời vẫn có thể cùng vượt qua kiểm tra (race condition). Luôn có `UNIQUE` index và xử lý `DataIntegrityViolationException`.

**c) Cross-field (class-level) — `password` khớp `confirmPassword`:**

```java
@Constraint(validatedBy = PasswordMatchesValidator.class)
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
public @interface PasswordMatches {
    String message() default "Mật khẩu xác nhận không khớp";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}

public class PasswordMatchesValidator implements ConstraintValidator<PasswordMatches, RegisterRequest> {
    @Override
    public boolean isValid(RegisterRequest req, ConstraintValidatorContext ctx) {
        if (req == null || req.password() == null) return true;
        boolean ok = req.password().equals(req.confirmPassword());
        if (!ok) {
            // Gắn lỗi vào field confirmPassword thay vì object-level
            ctx.disableDefaultConstraintViolation();
            ctx.buildConstraintViolationWithTemplate(ctx.getDefaultConstraintMessageTemplate())
               .addPropertyNode("confirmPassword")
               .addConstraintViolation();
        }
        return ok;
    }
}

@PasswordMatches
public record RegisterRequest(
        @NotBlank @Email @UniqueEmail String email,
        @NotBlank @Size(min = 8, max = 72) String password,   // BCrypt chỉ dùng 72 byte đầu
        @NotBlank String confirmPassword
) {}
```

Cách nhanh hơn cho cross-field đơn giản: method `@AssertTrue` trong record/class:

```java
public record PromotionRequest(@NotNull LocalDate startDate, @NotNull LocalDate endDate) {
    @AssertTrue(message = "endDate phải sau startDate")
    public boolean isDateRangeValid() {
        return startDate == null || endDate == null || endDate.isAfter(startDate);
    }
}
```

**d) Message i18n** — tạo `src/main/resources/ValidationMessages.properties` (Hibernate Validator đọc file này):

```properties
bookstore.isbn.invalid=ISBN-13 không hợp lệ (sai checksum)
```

Message hỗ trợ tham số: `@Size(min = 2, max = 50, message = "Độ dài từ {min} đến {max} ký tự")`.

> Spring Boot cũng cấu hình `LocalValidatorFactoryBean` dùng `MessageSource` của Spring (`messages.properties`) nếu có, nên bạn có thể quản lý message chung với i18n của ứng dụng.

**Validation ở đâu?**

```
Client ──► Controller (@Valid DTO: định dạng, bắt buộc, độ dài)
              └─► Service (luật nghiệp vụ: tồn kho đủ? sách còn bán? user có quyền?)
                     └─► DB (NOT NULL, UNIQUE, FK, CHECK — tuyến phòng thủ cuối)
```

Bean Validation phù hợp cho **kiểm tra cú pháp/định dạng**. Luật nghiệp vụ phức tạp (cần transaction, nhiều aggregate) nên đặt trong service và ném exception nghiệp vụ (Bài 5).

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Nguyên nhân / Khắc phục |
|-----|-------------------------|
| `@Valid` không có tác dụng | Thiếu `spring-boot-starter-validation` |
| Import nhầm `javax.validation` | Boot 3 dùng `jakarta.validation.*` |
| Object lồng nhau không được validate | Thiếu `@Valid` trên field/phần tử list |
| `@NotNull` trên `String` vẫn cho chuỗi rỗng | Dùng `@NotBlank` |
| `@Size` trên `Integer` | `@Size` dành cho String/Collection; số dùng `@Min/@Max` |
| `ConstraintViolationException` trả 500 | Chưa xử lý trong `@ControllerAdvice` |
| Validation group làm mất constraint `Default` | Cho group `extends Default` hoặc tách DTO |
| Custom validator trả `false` cho `null` | Quy ước: `null` → `true`, để `@NotNull` quyết định |

Best practices:

- ✅ Validate ở **biên hệ thống** (controller, consumer) và luật nghiệp vụ ở service.
- ✅ Constraint đặt trên **DTO**, không phụ thuộc vào entity.
- ✅ Kết hợp với DB constraint; không tin tưởng tuyệt đối vào validator kiểm tra tồn tại.
- ✅ Giới hạn kích thước mọi chuỗi/list (`@Size(max=...)`) để chống payload khổng lồ.
- ✅ Message rõ ràng, có thể i18n; trả về **danh sách lỗi theo field** cho client (Bài 5).

## 💼 Câu hỏi phỏng vấn

**1. `@NotNull`, `@NotEmpty`, `@NotBlank` khác nhau thế nào?**
<details><summary>Đáp án</summary>

`@NotNull`: chỉ cấm `null` (`""`, `"  "` hợp lệ). `@NotEmpty`: cấm null và rỗng (size/length = 0), dùng cho String/Collection/Map/array; `"  "` vẫn hợp lệ. `@NotBlank`: chỉ cho chuỗi, cấm null và chuỗi chỉ chứa khoảng trắng.
</details>

**2. `@Valid` và `@Validated` khác nhau?**
<details><summary>Đáp án</summary>

`@Valid` là chuẩn Jakarta, kích hoạt validation và cascade vào object lồng nhau. `@Validated` là của Spring, hỗ trợ validation groups và khi đặt trên class sẽ bật method validation (AOP proxy) cho tham số/giá trị trả về. Thường dùng `@Valid` cho request body và field lồng nhau, `@Validated` trên class service hoặc khi cần group.
</details>

**3. Khi request body không hợp lệ, exception nào được ném? Còn `@PathVariable`?**
<details><summary>Đáp án</summary>

Request body với `@Valid` → `MethodArgumentNotValidException`. Constraint trên `@PathVariable`/`@RequestParam`: Boot 3.2+ (Spring 6.1) → `HandlerMethodValidationException`; nếu dùng `@Validated` trên class (method validation AOP) → `ConstraintViolationException`. Trong service có `@Validated` → `ConstraintViolationException`.
</details>

**4. Làm sao viết custom constraint?**
<details><summary>Đáp án</summary>

Tạo annotation có `@Constraint(validatedBy = XValidator.class)` với 3 thuộc tính bắt buộc `message`, `groups`, `payload`; tạo class implement `ConstraintValidator<Annotation, Type>` và override `isValid`. Trong Spring, validator có thể inject bean qua constructor.
</details>

**5. Làm sao validate hai field phụ thuộc nhau?**
<details><summary>Đáp án</summary>

Class-level constraint (`@Target(TYPE)`) với validator nhận cả object; dùng `ConstraintValidatorContext` để gắn lỗi vào property cụ thể. Hoặc method `@AssertTrue boolean isXxxValid()` cho trường hợp đơn giản.
</details>

**6. Validator kiểm tra "email đã tồn tại" có đủ an toàn không?**
<details><summary>Đáp án</summary>

Không. Giữa lúc kiểm tra và lúc insert có thể có request khác chèn cùng email (check-then-act race condition). Cần UNIQUE constraint ở DB và bắt `DataIntegrityViolationException` để trả 409 Conflict.
</details>

**7. Validation groups dùng khi nào và có nhược điểm gì?**
<details><summary>Đáp án</summary>

Khi một DTO dùng cho nhiều kịch bản với luật khác nhau (create/update). Nhược điểm: khó đọc, dễ quên rằng constraint không khai báo group thuộc `Default` và sẽ không chạy khi chỉ định group khác. Thường tách DTO theo use case rõ ràng hơn.
</details>

## 🏋️ Bài tập

**Cơ bản**
1. Thêm constraint cho `CreateBookRequest`, `UpdateBookRequest`; gọi API với dữ liệu sai và quan sát response 400 mặc định.
2. Thêm `@Positive` cho `@PathVariable id` của `GET /api/v1/books/{id}`; kiểm tra exception được ném với Boot 3.2+.

**Trung bình**
3. Tạo `CreateOrderRequest` lồng `ShippingAddress` và `List<OrderItemRequest>`; đảm bảo lỗi ở phần tử thứ 2 hiển thị đường dẫn kiểu `items[1].quantity`.
4. Viết `@ValidIsbn` kiểm tra checksum ISBN-13, message lấy từ `ValidationMessages.properties`; viết unit test cho `IsbnValidator`.

**Nâng cao**
5. Viết `RegisterRequest` với `@PasswordMatches` (class-level) và `@UniqueEmail` (inject `UserRepository`). Kết hợp unique index ở DB và xử lý race condition (trả 409).
6. Tạo `@Validated OrderService.place(@Valid CreateOrderRequest)` và một `OrderMessageListener` giả lập gọi service; chứng minh dữ liệu sai bị chặn ngay cả khi không đi qua controller.

## 🔗 Tài liệu tham khảo

- [Spring Framework Reference — Java Bean Validation](https://docs.spring.io/spring-framework/reference/core/validation/beanvalidation.html)
- [Spring Framework Reference — Validation in Spring MVC](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-config/validation.html)
- [Spring Boot Reference — Validation](https://docs.spring.io/spring-boot/reference/io/validation.html)
- [Spring Guides — Validating Form Input](https://spring.io/guides/gs/validating-form-input/)
- [Hibernate Validator Reference Guide](https://docs.jboss.org/hibernate/validator/8.0/reference/en-US/html_single/)
- [Baeldung — Differences in @Valid and @Validated Annotations in Spring](https://www.baeldung.com/spring-valid-vs-validated)
