# Bài 3: REST API

> Giai đoạn 2: Spring Boot Backend · [← Bài trước](02-spring-boot.md) · [Roadmap](ROADMAP.md) · [Bài sau →](04-validation.md)

## 🎯 Mục tiêu

- Thiết kế REST endpoint đúng chuẩn với `@RestController` (HTTP method, status code, URI).
- Tách **Entity** và **DTO**, map tự động bằng **MapStruct**.
- Xây dựng **Standard API Response** thống nhất cho toàn hệ thống.
- Hỗ trợ **Pagination & Sorting** với `Pageable`.
- Sinh tài liệu **OpenAPI/Swagger UI** bằng springdoc-openapi.

## 🧰 Chuẩn bị

```xml
<properties>
    <java.version>21</java.version>
    <mapstruct.version>1.6.3</mapstruct.version>
</properties>

<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <!-- Pageable, Page, Sort (sẽ có sẵn khi thêm starter-data-jpa ở Bài 6) -->
    <dependency>
        <groupId>org.springframework.data</groupId>
        <artifactId>spring-data-commons</artifactId>
    </dependency>
    <dependency>
        <groupId>org.mapstruct</groupId>
        <artifactId>mapstruct</artifactId>
        <version>${mapstruct.version}</version>
    </dependency>
    <!-- springdoc 2.x dành cho Spring Boot 3.x; chọn bản tương thích với Boot của bạn -->
    <dependency>
        <groupId>org.springdoc</groupId>
        <artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
        <version>2.6.0</version>
    </dependency>
</dependencies>

<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <configuration>
                <annotationProcessorPaths>
                    <path>
                        <groupId>org.mapstruct</groupId>
                        <artifactId>mapstruct-processor</artifactId>
                        <version>${mapstruct.version}</version>
                    </path>
                    <!-- Nếu dùng Lombok: đặt lombok TRƯỚC mapstruct-processor và thêm lombok-mapstruct-binding -->
                </annotationProcessorPaths>
            </configuration>
        </plugin>
    </plugins>
</build>
```

## 📚 Lý thuyết

### 1. @RestController

**Là gì?** `@RestController` = `@Controller` + `@ResponseBody`: giá trị trả về của method được serialize (thường là JSON qua Jackson) thẳng vào response body.

**Luồng xử lý request trong Spring MVC:**

```
HTTP request
   │
   ▼
DispatcherServlet ──► HandlerMapping (tìm method theo URL + HTTP method)
   │
   ▼
HandlerAdapter ──► Argument resolvers (@PathVariable, @RequestBody, Pageable...)
   │
   ▼
BookController.method() ──► BookService ──► Repository
   │
   ▼
HttpMessageConverter (Jackson) ──► JSON response
```

**Thiết kế URI và status code:**

| Hành động | Method | URI | Status thành công |
|-----------|--------|-----|-------------------|
| Danh sách | GET | `/api/v1/books` | 200 |
| Chi tiết | GET | `/api/v1/books/{id}` | 200 (404 nếu không có) |
| Tạo mới | POST | `/api/v1/books` | **201** + header `Location` |
| Cập nhật toàn bộ | PUT | `/api/v1/books/{id}` | 200 |
| Cập nhật một phần | PATCH | `/api/v1/books/{id}` | 200 |
| Xóa | DELETE | `/api/v1/books/{id}` | **204** |
| Sub-resource | GET | `/api/v1/authors/{id}/books` | 200 |

Quy tắc: dùng **danh từ số nhiều**, không động từ trong URI (`/books`, không phải `/getBooks`), version trong path (`/api/v1`).

```java
package com.example.bookstore.book.web;

@RestController
@RequestMapping("/api/v1/books")
public class BookController {

    private final BookService bookService;

    public BookController(BookService bookService) { this.bookService = bookService; }

    @GetMapping("/{id}")
    public BookResponse getById(@PathVariable Long id) {
        return bookService.getById(id);
    }

    @GetMapping
    public List<BookResponse> search(@RequestParam(required = false) String keyword) {
        return bookService.search(keyword);
    }

    @PostMapping
    public ResponseEntity<BookResponse> create(@RequestBody CreateBookRequest request) {
        BookResponse created = bookService.create(request);
        URI location = ServletUriComponentsBuilder.fromCurrentRequest()
                .path("/{id}").buildAndExpand(created.id()).toUri();
        return ResponseEntity.created(location).body(created);
    }

    @PutMapping("/{id}")
    public BookResponse update(@PathVariable Long id, @RequestBody UpdateBookRequest request) {
        return bookService.update(id, request);
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void delete(@PathVariable Long id) {
        bookService.delete(id);
    }
}
```

**Các annotation lấy dữ liệu từ request:**

| Annotation | Nguồn | Ví dụ |
|------------|-------|-------|
| `@PathVariable` | Path | `/books/{id}` |
| `@RequestParam` | Query string / form | `?keyword=java` |
| `@RequestBody` | Body JSON | `CreateBookRequest` |
| `@RequestHeader` | Header | `@RequestHeader("X-Request-Id")` |
| `@CookieValue` | Cookie | refresh token cookie (Bài 7) |
| `@ModelAttribute` | Query params → object | Bộ lọc nhiều trường |

> 💡 Spring Boot 3 / Spring 6.1 trở đi cần biên dịch với `-parameters` để `@PathVariable Long id` tự suy ra tên; `spring-boot-starter-parent` đã bật sẵn. Nếu không dùng parent, hãy ghi rõ `@PathVariable("id")`.

### 2. DTO & MapStruct

**Vì sao cần DTO (Data Transfer Object)?**

- **Không lộ entity**: tránh lộ field nội bộ (password, version), tránh lazy-loading exception khi Jackson serialize entity JPA.
- **Hợp đồng API ổn định**: đổi schema DB không làm vỡ client.
- **Chống mass assignment**: client không thể gửi `id`, `createdAt`, `role`...
- Request DTO và Response DTO khác nhau theo use case.

```java
// Request DTO — dùng record (immutable)
public record CreateBookRequest(String title, String isbn, BigDecimal price, Long authorId) {}
public record UpdateBookRequest(String title, BigDecimal price) {}

// Response DTO
public record BookResponse(Long id, String title, String isbn, BigDecimal price,
                           String authorName, Instant createdAt) {}
```

**MapStruct** là annotation processor sinh code mapping **lúc compile** (không reflection → nhanh, type-safe, lỗi mapping báo khi build).

```java
@Mapper(componentModel = MappingConstants.ComponentModel.SPRING,
        unmappedTargetPolicy = ReportingPolicy.ERROR) // field không được map → lỗi compile
public interface BookMapper {

    @Mapping(target = "authorName", source = "author.name")
    BookResponse toResponse(Book book);

    List<BookResponse> toResponses(List<Book> books);

    @Mapping(target = "id", ignore = true)
    @Mapping(target = "author", ignore = true)      // set trong service sau khi load Author
    @Mapping(target = "createdAt", ignore = true)
    Book toEntity(CreateBookRequest request);

    // Cập nhật entity có sẵn, bỏ qua field null (phù hợp PATCH)
    @BeanMapping(nullValuePropertyMappingStrategy = NullValuePropertyMappingStrategy.IGNORE)
    @Mapping(target = "id", ignore = true)
    @Mapping(target = "isbn", ignore = true)
    @Mapping(target = "author", ignore = true)
    @Mapping(target = "createdAt", ignore = true)
    void update(UpdateBookRequest request, @MappingTarget Book book);
}
```

> Ở bài này `Book` là class thường có getter/setter (sẽ trở thành `@Entity` ở Bài 6). MapStruct cần setter hoặc constructor trên target.

Dùng trong service:

```java
@Service
public class BookService {
    private final BookRepository bookRepository;
    private final AuthorRepository authorRepository;
    private final BookMapper mapper;

    // constructor ...

    public BookResponse create(CreateBookRequest req) {
        Book book = mapper.toEntity(req);
        book.setAuthor(authorRepository.findById(req.authorId())
                .orElseThrow(() -> new ResourceNotFoundException("Author", req.authorId())));
        return mapper.toResponse(bookRepository.save(book));
    }

    public BookResponse update(Long id, UpdateBookRequest req) {
        Book book = bookRepository.findById(id)
                .orElseThrow(() -> new ResourceNotFoundException("Book", id));
        mapper.update(req, book);
        return mapper.toResponse(bookRepository.save(book));
    }
}
```

**So sánh cách mapping:**

| Cách | Hiệu năng | Type-safe | Ghi chú |
|------|-----------|-----------|---------|
| Viết tay | Tốt nhất | ✅ | Dài dòng, dễ quên field |
| **MapStruct** | Như viết tay | ✅ (compile-time) | Khuyến nghị |
| ModelMapper | Chậm (reflection) | ❌ runtime | Lỗi "ngầm" khó phát hiện |

### 3. Standard API Response

**Vì sao?** Client (web/mobile) muốn một **cấu trúc nhất quán** để xử lý: thành công/thất bại, message, data, metadata phân trang, timestamp, trace id.

```java
package com.example.bookstore.common.api;

@JsonInclude(JsonInclude.Include.NON_NULL)
public record ApiResponse<T>(
        boolean success,
        String message,
        T data,
        PageMeta page,
        Instant timestamp
) {
    public static <T> ApiResponse<T> ok(T data) {
        return new ApiResponse<>(true, "OK", data, null, Instant.now());
    }

    public static <T> ApiResponse<T> ok(T data, String message) {
        return new ApiResponse<>(true, message, data, null, Instant.now());
    }

    public static <T> ApiResponse<List<T>> page(Page<T> page) {
        return new ApiResponse<>(true, "OK", page.getContent(), PageMeta.from(page), Instant.now());
    }
}

public record PageMeta(int page, int size, long totalElements, int totalPages, boolean hasNext) {
    public static PageMeta from(Page<?> p) {
        return new PageMeta(p.getNumber(), p.getSize(), p.getTotalElements(),
                p.getTotalPages(), p.hasNext());
    }
}
```

```json
{
  "success": true,
  "message": "OK",
  "data": [ { "id": 1, "title": "Clean Code", "price": 32.50, "authorName": "Robert C. Martin" } ],
  "page": { "page": 0, "size": 20, "totalElements": 57, "totalPages": 3, "hasNext": true },
  "timestamp": "2026-12-05T08:00:00Z"
}
```

> ⚠️ Tên `ApiResponse` trùng với annotation `io.swagger.v3.oas.annotations.responses.ApiResponse` của OpenAPI. Khi dùng cả hai trong cùng file, import đầy đủ tên hoặc đặt tên khác (`ApiResult`, `ApiEnvelope`).

**Bọc hay không bọc?** Có hai trường phái:

| Trường phái | Ưu | Nhược |
|-------------|----|-------|
| Envelope (`ApiResponse<T>`) | Nhất quán, dễ thêm metadata | Trùng lặp với HTTP status; client phải "mở hộp" |
| Trả thẳng resource + HTTP status + `ProblemDetail` cho lỗi | Đúng tinh thần REST, chuẩn RFC 9457 | Metadata phân trang phải đặt trong body riêng/headers |

Trong project này: **thành công** trả `ApiResponse<T>`, **lỗi** trả `ProblemDetail` (Bài 5). Quan trọng nhất là **thống nhất** trong toàn hệ thống và **vẫn dùng HTTP status đúng** (không trả 200 cho lỗi).

### 4. Pagination & Sorting

**Vì sao?** Không bao giờ trả toàn bộ bảng — gây tốn bộ nhớ, chậm mạng, có thể làm sập service.

Spring Data cung cấp `Pageable` (page, size, sort) được resolve tự động từ query param:

```
GET /api/v1/books?page=0&size=20&sort=price,desc&sort=title,asc
```

```java
@GetMapping
public ApiResponse<List<BookResponse>> list(
        @RequestParam(required = false) String keyword,
        @PageableDefault(size = 20, sort = "createdAt", direction = Sort.Direction.DESC)
        Pageable pageable) {
    return ApiResponse.page(bookService.search(keyword, pageable));
}
```

```java
// Service (repository JPA ở Bài 6 hỗ trợ sẵn Page<Book> findByTitleContainingIgnoreCase(String, Pageable))
public Page<BookResponse> search(String keyword, Pageable pageable) {
    Page<Book> books = (keyword == null || keyword.isBlank())
            ? bookRepository.findAll(pageable)
            : bookRepository.findByTitleContainingIgnoreCase(keyword, pageable);
    return books.map(mapper::toResponse);
}
```

Cấu hình toàn cục:

```yaml
spring:
  data:
    web:
      pageable:
        default-page-size: 20
        max-page-size: 100        # client xin size=10000 vẫn bị giới hạn ở 100
        one-indexed-parameters: false
```

**Bảo vệ sort field** — client có thể gửi `sort=password` hoặc field không tồn tại gây lỗi. Nên whitelist:

```java
private static final Set<String> ALLOWED_SORTS = Set.of("title", "price", "createdAt");

static Pageable sanitize(Pageable p) {
    for (Sort.Order o : p.getSort()) {
        if (!ALLOWED_SORTS.contains(o.getProperty())) {
            throw new IllegalArgumentException("Unsupported sort field: " + o.getProperty());
        }
    }
    return p;
}
```

**Offset vs Keyset (cursor) pagination:**

| | Offset (`LIMIT ... OFFSET ...`) | Keyset / cursor (`WHERE id > :lastId`) |
|--|-------------------------------|---------------------------------------|
| Nhảy tới trang N | ✅ | ❌ |
| Hiệu năng trang sâu | Kém (DB vẫn quét N dòng) | Ổn định |
| Dữ liệu thay đổi khi đang lướt | Có thể trùng/mất bản ghi | Ổn định |
| Dùng khi | Bảng quản trị, dữ liệu vừa phải | Feed, infinite scroll, dữ liệu lớn |

> `Page<T>` chạy thêm một câu `COUNT(*)`. Nếu không cần tổng số, dùng `Slice<T>` để tránh query count tốn kém.
> Spring Data 3.3+ cảnh báo khi serialize trực tiếp `PageImpl` ra JSON (cấu trúc không ổn định). Hãy map sang DTO riêng như `PageMeta` ở trên, hoặc bật `@EnableSpringDataWebSupport(pageSerializationMode = PageSerializationMode.VIA_DTO)`.

### 5. Swagger/OpenAPI (springdoc-openapi)

**Là gì?** **OpenAPI** là đặc tả chuẩn mô tả REST API (JSON/YAML). **Swagger UI** là giao diện web để đọc và gọi thử API. **springdoc-openapi** tự sinh đặc tả từ controller Spring.

Sau khi thêm dependency, mở:

- `http://localhost:8080/v3/api-docs` — đặc tả JSON
- `http://localhost:8080/swagger-ui.html` — giao diện Swagger UI

```yaml
springdoc:
  api-docs:
    path: /v3/api-docs
  swagger-ui:
    path: /swagger-ui.html
    operations-sorter: method
  packages-to-scan: com.example.bookstore
```

**Thông tin chung + security scheme (dùng cho JWT ở Bài 7):**

```java
@Configuration
public class OpenApiConfig {
    @Bean
    public OpenAPI bookstoreOpenApi() {
        return new OpenAPI()
                .info(new Info().title("BookStore API").version("v1")
                        .description("API quản lý sách và đơn hàng"))
                .addSecurityItem(new SecurityRequirement().addList("bearerAuth"))
                .components(new Components().addSecuritySchemes("bearerAuth",
                        new SecurityScheme().type(SecurityScheme.Type.HTTP)
                                .scheme("bearer").bearerFormat("JWT")));
    }
}
```

**Mô tả endpoint bằng annotation** (`io.swagger.v3.oas.annotations.*`):

```java
@Tag(name = "Books", description = "Quản lý sách")
@RestController
@RequestMapping("/api/v1/books")
public class BookController {

    @Operation(summary = "Lấy chi tiết sách theo id")
    @io.swagger.v3.oas.annotations.responses.ApiResponse(responseCode = "200", description = "Tìm thấy")
    @io.swagger.v3.oas.annotations.responses.ApiResponse(responseCode = "404", description = "Không tìm thấy",
            content = @Content(schema = @Schema(implementation = ProblemDetail.class)))
    @GetMapping("/{id}")
    public BookResponse getById(@Parameter(description = "ID sách", example = "1") @PathVariable Long id) {
        return bookService.getById(id);
    }
}

public record CreateBookRequest(
        @Schema(example = "Effective Java") String title,
        @Schema(example = "9780134685991") String isbn,
        @Schema(example = "45.00") BigDecimal price,
        Long authorId) {}
```

> Ở môi trường production, cân nhắc tắt UI: `springdoc.swagger-ui.enabled=false` và `springdoc.api-docs.enabled=false`, hoặc bảo vệ bằng Security.

**Code-first vs Design-first:**

| | Code-first (springdoc) | Design-first (viết OpenAPI YAML trước, generate code) |
|--|------------------------|------------------------------------------------------|
| Tốc độ | Nhanh cho team nhỏ | Chậm hơn ban đầu |
| Hợp đồng giữa team | Sinh sau khi code | Thống nhất trước, FE/BE làm song song |
| Công cụ | springdoc | openapi-generator |

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Khắc phục |
|-----|-----------|
| Trả entity JPA trực tiếp → `LazyInitializationException`, vòng lặp JSON vô hạn (bi-directional) | Luôn map sang DTO |
| `POST` trả 200 thay vì 201, `DELETE` trả 200 với body rỗng | Dùng `ResponseEntity.created(...)`, `@ResponseStatus(NO_CONTENT)` |
| Trả 200 kèm `"success": false` khi lỗi | Dùng đúng HTTP status 4xx/5xx |
| MapStruct sinh code sai khi dùng Lombok | Thứ tự annotation processor: lombok → lombok-mapstruct-binding → mapstruct-processor |
| Field mới thêm bị quên map | `unmappedTargetPolicy = ReportingPolicy.ERROR` |
| Cho phép `size` không giới hạn | `spring.data.web.pageable.max-page-size` |
| springdoc không tương thích version Boot | springdoc 2.x cho Boot 3; kiểm tra bảng tương thích trên trang springdoc |

Best practices:

- ✅ Version API ngay từ đầu (`/api/v1`).
- ✅ Request/Response DTO riêng cho từng use case, dùng `record`.
- ✅ Controller mỏng: chỉ nhận request, gọi service, trả response.
- ✅ Idempotency: `GET`, `PUT`, `DELETE` phải idempotent; với `POST` tạo đơn hàng, cân nhắc header `Idempotency-Key`.

## 💼 Câu hỏi phỏng vấn

**1. `@Controller` và `@RestController` khác nhau thế nào?**
<details><summary>Đáp án</summary>

`@RestController` = `@Controller` + `@ResponseBody` trên mọi method: giá trị trả về được ghi thẳng vào body qua `HttpMessageConverter`. `@Controller` thường trả về tên view (Thymeleaf...) trừ khi method có `@ResponseBody`.
</details>

**2. PUT và PATCH khác nhau? Cái nào idempotent?**
<details><summary>Đáp án</summary>

PUT thay thế toàn bộ resource (gửi đầy đủ field), PATCH cập nhật một phần. PUT **phải** idempotent; PATCH không bắt buộc idempotent (tùy ngữ nghĩa, ví dụ "tăng số lượng thêm 1" thì không). GET, PUT, DELETE là idempotent; POST không.
</details>

**3. Vì sao không nên trả entity trực tiếp?**
<details><summary>Đáp án</summary>

Lộ field nhạy cảm, coupling API với schema DB, lỗi lazy loading/vòng lặp JSON với quan hệ hai chiều, mass assignment khi nhận entity làm request body, khó tùy biến theo từng use case.
</details>

**4. MapStruct khác ModelMapper ở điểm nào?**
<details><summary>Đáp án</summary>

MapStruct sinh code Java thuần lúc compile → nhanh như code viết tay, lỗi mapping phát hiện khi build, debug được. ModelMapper dùng reflection lúc runtime → chậm hơn, mapping "đoán" theo tên có thể sai mà không báo lỗi.
</details>

**5. Khi nào dùng `Page`, khi nào dùng `Slice`?**
<details><summary>Đáp án</summary>

`Page` chạy thêm query `COUNT` để biết tổng số phần tử/trang — cần khi UI hiển thị số trang. `Slice` chỉ biết có trang tiếp theo hay không (lấy thêm 1 bản ghi) — phù hợp infinite scroll, tránh `COUNT` tốn kém trên bảng lớn.
</details>

**6. Offset pagination có vấn đề gì với dữ liệu lớn?**
<details><summary>Đáp án</summary>

`OFFSET 1000000` buộc DB đọc và bỏ qua 1 triệu dòng → càng sâu càng chậm. Ngoài ra khi có bản ghi chèn/xóa trong lúc lướt, trang có thể bị trùng/thiếu. Keyset pagination (`WHERE (created_at, id) < (:c, :id) ORDER BY ... LIMIT n`) tận dụng index và ổn định hơn.
</details>

**7. Làm sao trả về 201 kèm header Location?**
<details><summary>Đáp án</summary>

Dùng `ResponseEntity.created(uri).body(dto)` với `uri` dựng bằng `ServletUriComponentsBuilder.fromCurrentRequest().path("/{id}").buildAndExpand(id).toUri()`.
</details>

**8. OpenAPI và Swagger khác nhau thế nào?**
<details><summary>Đáp án</summary>

OpenAPI Specification là chuẩn đặc tả (trước đây gọi là Swagger Specification, từ v3 đổi tên). Swagger hiện là bộ công cụ (Swagger UI, Swagger Editor, Codegen) làm việc với đặc tả OpenAPI. springdoc-openapi sinh đặc tả OpenAPI 3 từ code Spring và nhúng Swagger UI.
</details>

## 🏋️ Bài tập

**Cơ bản**
1. Viết `BookController` đủ CRUD (`/api/v1/books`) với status code đúng (200/201/204/404).
2. Tạo `CreateBookRequest`, `UpdateBookRequest`, `BookResponse` (record) và `BookMapper` bằng MapStruct.

**Trung bình**
3. Áp dụng `ApiResponse<T>` cho mọi endpoint thành công. Endpoint danh sách hỗ trợ `page`, `size`, `sort`, giới hạn `max-page-size=100`, whitelist sort field.
4. Thêm springdoc, cấu hình `OpenAPI` bean (title, version, bearerAuth) và annotation `@Operation`, `@Tag` cho `BookController`.

**Nâng cao**
5. Thêm endpoint `GET /api/v1/books/feed?cursor=...&limit=20` dùng keyset pagination (cursor = base64 của `createdAt|id`).
6. Thêm `OrderController` với `POST /api/v1/orders` hỗ trợ header `Idempotency-Key`: cùng key gửi lại trả về kết quả cũ thay vì tạo đơn mới.

## 🔗 Tài liệu tham khảo

- [Spring Framework Reference — Annotated Controllers](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller.html)
- [Spring Guides — Building a RESTful Web Service](https://spring.io/guides/gs/rest-service/)
- [Spring Data Commons — Web Support (Pageable)](https://docs.spring.io/spring-data/commons/reference/repositories/core-extensions.html)
- [MapStruct Reference Guide](https://mapstruct.org/documentation/stable/reference/html/)
- [springdoc-openapi Documentation](https://springdoc.org/)
- [Baeldung — Documenting a Spring REST API Using OpenAPI 3.0](https://www.baeldung.com/spring-rest-openapi-documentation)
