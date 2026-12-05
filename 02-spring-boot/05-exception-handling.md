# Bài 5: Exception Handling ⭐

> Giai đoạn 2: Spring Boot Backend · [← Bài trước](04-validation.md) · [Roadmap](ROADMAP.md) · [Bài sau →](06-spring-data-jpa.md)

## 🎯 Mục tiêu

- Xử lý lỗi **tập trung** bằng `@ControllerAdvice` / `@RestControllerAdvice`.
- Hiểu cách `@ExceptionHandler` được chọn (thứ tự ưu tiên, phạm vi).
- Trả lỗi theo chuẩn **ProblemDetail (RFC 9457)** — được Spring 6 hỗ trợ sẵn.
- Thiết kế **Custom Error Response**: hệ thống exception nghiệp vụ + error code, lỗi validation theo field, trace id.
- Tránh lộ thông tin nhạy cảm (stack trace, SQL) ra client.

## 🧰 Chuẩn bị

Không cần dependency mới ngoài các bài trước:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```

```yaml
spring:
  mvc:
    problemdetails:
      enabled: true      # Lỗi do Spring MVC ném ra (405, 415, 400...) trả về dạng ProblemDetail
server:
  error:
    include-stacktrace: never
    include-message: never   # với /error mặc định (Boot) — không lộ message nội bộ
```

## 📚 Lý thuyết

### Bức tranh tổng thể

```
Request ─► Filter chain (Security...) ─► DispatcherServlet ─► Controller ─► Service ─► Repository
                │                                   ▲                         │
                │                                   │   exception ném ngược lên│
                │                    HandlerExceptionResolver chain ◄─────────┘
                │                      1. ExceptionHandlerExceptionResolver  (@ExceptionHandler / @ControllerAdvice)
                │                      2. ResponseStatusExceptionResolver     (@ResponseStatus, ResponseStatusException)
                │                      3. DefaultHandlerExceptionResolver     (lỗi chuẩn của Spring MVC)
                │
                └─ Exception trong Filter (vd. Spring Security) KHÔNG đi qua @ControllerAdvice
                   → xử lý bằng AuthenticationEntryPoint / AccessDeniedHandler (Bài 7)
                   → nếu không ai xử lý: Boot chuyển tới /error (BasicErrorController)
```

**Không có xử lý tập trung**, mỗi controller tự `try/catch`, format lỗi mỗi nơi một kiểu, dễ lộ stack trace. Mục tiêu: **controller/service chỉ ném exception có ý nghĩa**, một nơi duy nhất chuyển exception → HTTP response.

### 1. @ControllerAdvice

**Là gì?** Một `@Component` đặc biệt chứa các method `@ExceptionHandler` (cũng như `@InitBinder`, `@ModelAttribute`) áp dụng **cho nhiều controller**. `@RestControllerAdvice` = `@ControllerAdvice` + `@ResponseBody`.

**Giới hạn phạm vi:**

```java
@RestControllerAdvice(basePackages = "com.example.bookstore")        // theo package
@RestControllerAdvice(assignableTypes = {BookController.class})       // theo class
@RestControllerAdvice(annotations = RestController.class)             // theo annotation
```

Nhiều advice cùng tồn tại → sắp thứ tự bằng `@Order` / `Ordered`. Advice có order cao hơn (số nhỏ hơn) được xét trước.

**Kế thừa `ResponseEntityExceptionHandler`** — class cơ sở của Spring đã xử lý sẵn ~20 exception chuẩn của MVC (`HttpRequestMethodNotSupportedException`, `HttpMediaTypeNotSupportedException`, `MethodArgumentNotValidException`, `NoResourceFoundException`...) và trả về **ProblemDetail**. Ta chỉ override những gì cần tùy biến.

```java
@RestControllerAdvice
public class GlobalExceptionHandler extends ResponseEntityExceptionHandler {
    // các handler ở các phần sau
}
```

> Khi `spring.mvc.problemdetails.enabled=true`, Boot tự đăng ký một `ResponseEntityExceptionHandler` mặc định — nhưng **chỉ khi** bạn chưa có bean nào kế thừa class này. Khi bạn tự viết như trên, class của bạn sẽ thay thế.

### 2. @ExceptionHandler

**Là gì?** Method đánh dấu `@ExceptionHandler(XxxException.class)` xử lý exception loại đó (và subclass). Có thể đặt **trong controller** (chỉ áp dụng cho controller đó) hoặc trong `@ControllerAdvice` (toàn cục).

**Quy tắc chọn handler:**

1. Handler **trong chính controller** ưu tiên hơn handler trong advice.
2. Trong cùng một nơi, chọn handler có kiểu exception **gần nhất** (khớp cụ thể nhất theo cây kế thừa).
3. Giữa nhiều advice: theo `@Order`.

**Kiểu trả về linh hoạt:** `ProblemDetail`, `ResponseEntity<T>`, `ErrorResponse`, object bất kỳ (kèm `@ResponseStatus`).

```java
@ExceptionHandler(ResourceNotFoundException.class)
public ProblemDetail handleNotFound(ResourceNotFoundException ex, HttpServletRequest req) {
    ProblemDetail pd = ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, ex.getMessage());
    pd.setTitle("Resource not found");
    pd.setInstance(URI.create(req.getRequestURI()));
    return pd;
}

// Một handler cho nhiều exception
@ExceptionHandler({IllegalArgumentException.class, IllegalStateException.class})
public ProblemDetail handleBadInput(RuntimeException ex) {
    return ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, ex.getMessage());
}
```

**Các cách khác để gắn status code (ít linh hoạt hơn):**

| Cách | Ví dụ | Nhận xét |
|------|-------|----------|
| `@ResponseStatus` trên exception class | `@ResponseStatus(NOT_FOUND) class BookNotFound...` | Gắn HTTP vào domain → coupling |
| `ResponseStatusException` | `throw new ResponseStatusException(NOT_FOUND, "...")` | Nhanh cho prototype, nhưng HTTP lọt vào service |
| `ErrorResponseException` | `throw new ErrorResponseException(status, problemDetail, cause)` | Tự mang ProblemDetail |
| **`@ExceptionHandler` tập trung** ✅ | Như trên | Tách domain và HTTP, khuyến nghị |

### 3. ProblemDetail (RFC 9457)

**Là gì?** RFC 9457 "Problem Details for HTTP APIs" (thay thế RFC 7807) định nghĩa định dạng JSON chuẩn cho lỗi, content type **`application/problem+json`**. Spring 6 có class `org.springframework.http.ProblemDetail`.

| Trường | Ý nghĩa |
|--------|---------|
| `type` | URI định danh **loại** lỗi (mặc định `about:blank`); nên trỏ tới trang tài liệu lỗi |
| `title` | Tóm tắt ngắn, cố định cho mỗi `type` |
| `status` | HTTP status code |
| `detail` | Mô tả cụ thể cho lần xảy ra này |
| `instance` | URI định danh lần xảy ra (thường là path request) |
| *extension members* | Trường tùy ý: `errorCode`, `errors`, `traceId`, `timestamp`... |

```json
HTTP/1.1 404 Not Found
Content-Type: application/problem+json

{
  "type": "https://api.bookstore.local/problems/resource-not-found",
  "title": "Resource not found",
  "status": 404,
  "detail": "Book with id 42 not found",
  "instance": "/api/v1/books/42",
  "errorCode": "BOOK_NOT_FOUND",
  "traceId": "4bf92f3577b34da6",
  "timestamp": "2026-12-05T08:00:00Z"
}
```

```java
ProblemDetail pd = ProblemDetail.forStatus(HttpStatus.CONFLICT);
pd.setType(URI.create("https://api.bookstore.local/problems/out-of-stock"));
pd.setTitle("Out of stock");
pd.setDetail("Book 'Clean Code' only has 2 items left");
pd.setProperty("errorCode", "OUT_OF_STOCK");   // extension member → xuất hiện ở top-level JSON
pd.setProperty("available", 2);
```

**Tại sao dùng chuẩn?** Client/gateway/thư viện hiểu được ngay; không phải phát minh lại format; Spring tự dùng nó cho lỗi chuẩn của MVC → **nhất quán** giữa lỗi của framework và lỗi của bạn.

**Tùy biến message của lỗi chuẩn qua `MessageSource`** — Spring tra key dạng `problemDetail.title.<FQCN>` và `problemDetail.<FQCN>`:

```properties
# messages.properties
problemDetail.title.org.springframework.web.HttpRequestMethodNotSupportedException=Method not allowed
```

### 4. Custom Error Response

**a) Hệ thống exception nghiệp vụ** — không phụ thuộc HTTP:

```java
public enum ErrorCode {
    BOOK_NOT_FOUND(HttpStatus.NOT_FOUND, "resource-not-found", "Resource not found"),
    AUTHOR_NOT_FOUND(HttpStatus.NOT_FOUND, "resource-not-found", "Resource not found"),
    OUT_OF_STOCK(HttpStatus.CONFLICT, "out-of-stock", "Out of stock"),
    DUPLICATE_ISBN(HttpStatus.CONFLICT, "duplicate", "Duplicate resource"),
    ORDER_ALREADY_PAID(HttpStatus.UNPROCESSABLE_ENTITY, "invalid-state", "Invalid order state"),
    VALIDATION_FAILED(HttpStatus.BAD_REQUEST, "validation-failed", "Validation failed"),
    INTERNAL_ERROR(HttpStatus.INTERNAL_SERVER_ERROR, "internal-error", "Internal server error");

    private final HttpStatus status;
    private final String typeSlug;
    private final String title;

    ErrorCode(HttpStatus status, String typeSlug, String title) {
        this.status = status; this.typeSlug = typeSlug; this.title = title;
    }
    public HttpStatus status() { return status; }
    public URI type() { return URI.create("https://api.bookstore.local/problems/" + typeSlug); }
    public String title() { return title; }
}

public abstract class BusinessException extends RuntimeException {
    private final ErrorCode errorCode;
    private final Map<String, Object> details;

    protected BusinessException(ErrorCode code, String message, Map<String, Object> details) {
        super(message);
        this.errorCode = code;
        this.details = details == null ? Map.of() : Map.copyOf(details);
    }
    public ErrorCode errorCode() { return errorCode; }
    public Map<String, Object> details() { return details; }
}

public class ResourceNotFoundException extends BusinessException {
    public ResourceNotFoundException(String resource, Object id) {
        super(resource.equals("Book") ? ErrorCode.BOOK_NOT_FOUND : ErrorCode.AUTHOR_NOT_FOUND,
              "%s with id %s not found".formatted(resource, id),
              Map.of("resource", resource, "id", id));
    }
}

public class OutOfStockException extends BusinessException {
    public OutOfStockException(String title, int available) {
        super(ErrorCode.OUT_OF_STOCK, "Book '%s' only has %d items left".formatted(title, available),
              Map.of("available", available));
    }
}
```

Service chỉ cần:

```java
Book book = bookRepository.findById(id).orElseThrow(() -> new ResourceNotFoundException("Book", id));
if (book.getStock() < qty) throw new OutOfStockException(book.getTitle(), book.getStock());
```

**b) GlobalExceptionHandler hoàn chỉnh:**

```java
@RestControllerAdvice
public class GlobalExceptionHandler extends ResponseEntityExceptionHandler {

    private static final Logger log = LoggerFactory.getLogger(GlobalExceptionHandler.class);

    // 1) Lỗi nghiệp vụ
    @ExceptionHandler(BusinessException.class)
    public ProblemDetail handleBusiness(BusinessException ex, HttpServletRequest req) {
        ErrorCode code = ex.errorCode();
        log.info("Business error {}: {}", code, ex.getMessage());       // 4xx: không cần stack trace
        ProblemDetail pd = build(code, ex.getMessage(), req);
        ex.details().forEach(pd::setProperty);
        return pd;
    }

    // 2) @Valid @RequestBody không hợp lệ → liệt kê lỗi theo field
    @Override
    protected ResponseEntity<Object> handleMethodArgumentNotValid(
            MethodArgumentNotValidException ex, HttpHeaders headers,
            HttpStatusCode status, WebRequest request) {

        List<FieldViolation> errors = ex.getBindingResult().getFieldErrors().stream()
                .map(fe -> new FieldViolation(fe.getField(), fe.getDefaultMessage(), fe.getRejectedValue()))
                .collect(Collectors.toCollection(ArrayList::new));   // mutable để add global errors
        // lỗi cấp object (class-level constraint)
        ex.getBindingResult().getGlobalErrors().forEach(ge ->
                errors.add(new FieldViolation(ge.getObjectName(), ge.getDefaultMessage(), null)));

        ProblemDetail pd = ex.getBody();                       // Spring đã tạo sẵn ProblemDetail 400
        pd.setType(ErrorCode.VALIDATION_FAILED.type());
        pd.setTitle(ErrorCode.VALIDATION_FAILED.title());
        pd.setDetail("Request has %d invalid field(s)".formatted(errors.size()));
        pd.setProperty("errorCode", ErrorCode.VALIDATION_FAILED.name());
        pd.setProperty("errors", errors);
        return handleExceptionInternal(ex, pd, headers, status, request);
    }

    // 3) Constraint trên @PathVariable/@RequestParam (Spring 6.1+)
    @Override
    protected ResponseEntity<Object> handleHandlerMethodValidationException(
            HandlerMethodValidationException ex, HttpHeaders headers,
            HttpStatusCode status, WebRequest request) {
        ProblemDetail pd = ex.getBody();
        pd.setProperty("errorCode", ErrorCode.VALIDATION_FAILED.name());
        pd.setProperty("errors", ex.getAllErrors().stream()
                .map(MessageSourceResolvable::getDefaultMessage).toList());
        return handleExceptionInternal(ex, pd, headers, status, request);
    }

    // 4) Method validation qua @Validated (service, controller có @Validated)
    @ExceptionHandler(ConstraintViolationException.class)
    public ProblemDetail handleConstraintViolation(ConstraintViolationException ex, HttpServletRequest req) {
        ProblemDetail pd = build(ErrorCode.VALIDATION_FAILED, "Validation failed", req);
        pd.setProperty("errors", ex.getConstraintViolations().stream()
                .map(v -> new FieldViolation(v.getPropertyPath().toString(), v.getMessage(), v.getInvalidValue()))
                .toList());
        return pd;
    }

    // 5) Vi phạm ràng buộc DB (unique ISBN, FK...)
    @ExceptionHandler(DataIntegrityViolationException.class)
    public ProblemDetail handleDataIntegrity(DataIntegrityViolationException ex, HttpServletRequest req) {
        log.warn("Data integrity violation", ex);
        // KHÔNG trả ex.getMessage() — chứa SQL và tên constraint
        return build(ErrorCode.DUPLICATE_ISBN, "Resource conflicts with existing data", req);
    }

    // 6) Fallback — mọi lỗi không lường trước
    @ExceptionHandler(Exception.class)
    public ProblemDetail handleUnexpected(Exception ex, HttpServletRequest req) {
        log.error("Unexpected error at {}", req.getRequestURI(), ex);    // 5xx: log đầy đủ stack trace
        return build(ErrorCode.INTERNAL_ERROR, "An unexpected error occurred", req);
    }

    private ProblemDetail build(ErrorCode code, String detail, HttpServletRequest req) {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(code.status(), detail);
        pd.setType(code.type());
        pd.setTitle(code.title());
        pd.setInstance(URI.create(req.getRequestURI()));
        pd.setProperty("errorCode", code.name());
        pd.setProperty("timestamp", Instant.now());
        String traceId = MDC.get("traceId");                        // nếu có tracing (Micrometer Tracing)
        if (traceId != null) pd.setProperty("traceId", traceId);
        return pd;
    }

    public record FieldViolation(String field, String message, Object rejectedValue) {}
}
```

> ⚠️ Chú ý `errors` phải là list **mutable**: `Stream.toList()` trả về list bất biến, gọi `add(...)` sẽ ném `UnsupportedOperationException`.

Response mẫu khi tạo sách sai:

```json
{
  "type": "https://api.bookstore.local/problems/validation-failed",
  "title": "Validation failed",
  "status": 400,
  "detail": "Request has 2 invalid field(s)",
  "instance": "/api/v1/books",
  "errorCode": "VALIDATION_FAILED",
  "errors": [
    { "field": "title", "message": "Tiêu đề không được để trống", "rejectedValue": "" },
    { "field": "price", "message": "Giá phải lớn hơn 0", "rejectedValue": -5 }
  ]
}
```

**c) Bảng ánh xạ exception → status khuyến nghị:**

| Tình huống | Exception | Status |
|------------|-----------|--------|
| Dữ liệu đầu vào sai định dạng | `MethodArgumentNotValidException`, `HttpMessageNotReadableException` (JSON hỏng) | 400 |
| Chưa đăng nhập / token hết hạn | `AuthenticationException` (ở filter) | 401 |
| Không đủ quyền | `AccessDeniedException` | 403 |
| Không tìm thấy | `ResourceNotFoundException`, `NoResourceFoundException` (sai URL, Spring 6.1+) | 404 |
| Sai HTTP method | `HttpRequestMethodNotSupportedException` | 405 |
| Xung đột (trùng, optimistic lock) | `DataIntegrityViolationException`, `OptimisticLockingFailureException` | 409 |
| Hợp lệ cú pháp nhưng vi phạm luật nghiệp vụ | `ORDER_ALREADY_PAID` | 422 |
| Quá nhiều request | Rate limiter (Bài 9) | 429 |
| Lỗi không lường trước | `Exception` | 500 |
| Dịch vụ phụ thuộc lỗi/timeout | Gọi payment gateway thất bại | 502/503/504 |

**d) Exception trong Filter (Security):** không đi qua `@ControllerAdvice`. Spring Security cho phép cấu hình `AuthenticationEntryPoint` (401) và `AccessDeniedHandler` (403) — có thể tạo cùng format ProblemDetail (xem Bài 7). Lưu ý: `AccessDeniedException` ném từ `@PreAuthorize` ở tầng method **sẽ** đi vào `@ExceptionHandler(Exception.class)` của bạn nếu bạn bắt nó → hãy để nó lan ra (rethrow) hoặc xử lý riêng thành 403.

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả / Khắc phục |
|-----|---------------------|
| Trả `ex.getMessage()` của exception hệ thống (SQL, NPE) | Lộ cấu trúc DB/nội bộ → chỉ trả message đã kiểm soát |
| Handler `Exception.class` nuốt `AccessDeniedException` | Trả 500 thay vì 403 → thêm handler riêng hoặc rethrow |
| Log ERROR + stack trace cho mọi lỗi 4xx | Log rác → 4xx log INFO/WARN ngắn gọn; 5xx log ERROR đầy đủ |
| `try/catch` trong mọi controller | Trùng lặp → ném exception, xử lý tập trung |
| Bắt exception rồi trả `null`/200 | Client không biết lỗi → luôn trả status đúng |
| Hai `@ControllerAdvice` xử lý cùng exception | Kết quả khó đoán → dùng `@Order`, gom một nơi |
| Dùng `@ResponseStatus` khắp domain | Domain phụ thuộc HTTP → mapping ở advice |
| Quên `server.error.include-stacktrace=never` | Trang `/error` có thể lộ stack trace |

Best practices:

- ✅ Một `GlobalExceptionHandler` kế thừa `ResponseEntityExceptionHandler`, format **ProblemDetail** thống nhất.
- ✅ Exception nghiệp vụ mang **errorCode** ổn định (client dựa vào code, không parse message).
- ✅ Đính kèm `traceId` để đối chiếu log.
- ✅ Phân biệt lỗi client (4xx) và lỗi server (5xx) khi log & alert.
- ✅ Viết test cho handler (`@WebMvcTest` + `MockMvc`) để khóa hợp đồng lỗi.

## 💼 Câu hỏi phỏng vấn

**1. `@ControllerAdvice` và `@RestControllerAdvice` khác nhau thế nào?**
<details><summary>Đáp án</summary>

`@RestControllerAdvice` = `@ControllerAdvice` + `@ResponseBody`, nên giá trị trả về của `@ExceptionHandler` được serialize vào body (JSON). Với `@ControllerAdvice` thuần, phải thêm `@ResponseBody` hoặc trả `ResponseEntity`.
</details>

**2. Nếu có `@ExceptionHandler` trong controller và trong advice cùng xử lý một exception, cái nào chạy?**
<details><summary>Đáp án</summary>

Handler trong controller (local) được ưu tiên. Trong cùng phạm vi, handler khớp kiểu exception cụ thể nhất được chọn; giữa nhiều advice thì theo `@Order`.
</details>

**3. ProblemDetail là gì? Các trường chuẩn?**
<details><summary>Đáp án</summary>

Định dạng lỗi chuẩn theo RFC 9457 (thay RFC 7807), content-type `application/problem+json`. Trường chuẩn: `type` (URI loại lỗi), `title`, `status`, `detail`, `instance`; có thể thêm extension members. Spring 6 có class `ProblemDetail`, `ErrorResponse`, `ErrorResponseException` và `ResponseEntityExceptionHandler` trả ProblemDetail cho lỗi MVC chuẩn.
</details>

**4. Vì sao exception từ Spring Security filter không vào `@ControllerAdvice`?**
<details><summary>Đáp án</summary>

`@ControllerAdvice` hoạt động trong `DispatcherServlet` qua `HandlerExceptionResolver`. Security filter chạy **trước** DispatcherServlet trong servlet filter chain, nên exception ở đó do `ExceptionTranslationFilter` xử lý, gọi `AuthenticationEntryPoint` (401) hoặc `AccessDeniedHandler` (403).
</details>

**5. Lợi ích của việc kế thừa `ResponseEntityExceptionHandler`?**
<details><summary>Đáp án</summary>

Nó xử lý sẵn các exception chuẩn của Spring MVC (405, 415, 400 binding, 404 no resource...) với status đúng và body ProblemDetail. Ta chỉ cần override method `handleXxx` để tùy biến (như thêm danh sách lỗi field), tránh tự viết lại và bỏ sót.
</details>

**6. 400 và 422 khác nhau khi nào dùng?**
<details><summary>Đáp án</summary>

400 Bad Request: request sai cú pháp/định dạng (JSON hỏng, thiếu field bắt buộc, sai kiểu). 422 Unprocessable Content: request đúng cú pháp nhưng không thể xử lý theo ngữ nghĩa/nghiệp vụ (thanh toán đơn đã thanh toán). Nhiều team gộp chung 400 — quan trọng là thống nhất và có errorCode.
</details>

**7. Làm sao để không lộ thông tin nhạy cảm qua lỗi?**
<details><summary>Đáp án</summary>

Handler fallback `Exception.class` trả message chung chung; không đưa `ex.getMessage()` của exception hệ thống (SQL, đường dẫn file) ra client; tắt `server.error.include-stacktrace`/`include-message`; log chi tiết phía server kèm traceId để tra cứu.
</details>

**8. Khi nào dùng `ResponseStatusException` thay vì custom exception?**
<details><summary>Đáp án</summary>

Phù hợp cho prototype hoặc trường hợp đơn lẻ ở tầng web. Với hệ thống thực, custom exception + errorCode tốt hơn: tách domain khỏi HTTP, tái sử dụng, dễ test, client nhận mã lỗi ổn định.
</details>

## 🏋️ Bài tập

**Cơ bản**
1. Tạo `ResourceNotFoundException` và `GlobalExceptionHandler` trả ProblemDetail 404 cho `GET /api/v1/books/{id}` không tồn tại.
2. Bật `spring.mvc.problemdetails.enabled`; gọi `DELETE /api/v1/books` (method không hỗ trợ) và quan sát response 405 dạng ProblemDetail.

**Trung bình**
3. Override `handleMethodArgumentNotValid` để trả danh sách `errors` theo field (kể cả lỗi class-level `@PasswordMatches` ở Bài 4), sắp xếp theo tên field.
4. Thêm `ErrorCode` enum + `BusinessException`; tạo `OutOfStockException` khi đặt hàng vượt tồn kho, trả 409 kèm `available`.

**Nâng cao**
5. Viết test `@WebMvcTest(BookController.class)` + `MockMvc` kiểm tra content-type `application/problem+json`, `errorCode`, và danh sách `errors`.
6. Thêm filter sinh `traceId` (UUID) đưa vào `MDC` và header `X-Trace-Id`; handler đưa `traceId` vào ProblemDetail. Chuẩn bị `ProblemDetailAuthenticationEntryPoint` dùng chung format để áp dụng ở Bài 7.

## 🔗 Tài liệu tham khảo

- [Spring Framework Reference — Error Responses (ProblemDetail)](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-ann-rest-exceptions.html)
- [Spring Framework Reference — Exceptions (@ExceptionHandler)](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-exceptionhandler.html)
- [Spring Framework Reference — Controller Advice](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-advice.html)
- [Spring Boot Reference — Error Handling](https://docs.spring.io/spring-boot/reference/web/servlet.html#web.servlet.spring-mvc.error-handling)
- [RFC 9457 — Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457)
- [Baeldung — Error Handling for REST with Spring](https://www.baeldung.com/exception-handling-for-rest-with-spring)
