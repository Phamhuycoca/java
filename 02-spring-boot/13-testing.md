# Bài 13: Testing

> Giai đoạn 2: Spring Boot Backend · [← Bài trước](12-file-handling.md) · [Roadmap](ROADMAP.md) · [Bài sau →](14-logging-monitoring.md)

> **Project xuyên suốt – BookStore API:** viết test cho `OrderService` (tính tiền, kiểm tra tồn kho), `BookController` (validate, status code, JSON), `BookRepository` (query tuỳ chỉnh) và một luồng tích hợp đầy đủ với PostgreSQL + Redis thật chạy trong Docker.

## 🎯 Mục tiêu

- Hiểu **test pyramid** và chọn đúng loại test.
- Viết unit test với **JUnit 5** + **AssertJ**.
- Cô lập dependency bằng **Mockito**.
- Test tầng web với **MockMvc** và `@WebMvcTest`.
- Viết integration test với DB thật bằng **Testcontainers** + `@ServiceConnection`.

## 🧰 Chuẩn bị

```xml
<!-- Gồm JUnit 5, AssertJ, Mockito, Hamcrest, JSONassert, JsonPath, Spring Test -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-test</artifactId>
    <scope>test</scope>
</dependency>

<!-- Testcontainers (version do Spring Boot quản lý) -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-testcontainers</artifactId>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>junit-jupiter</artifactId>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>postgresql</artifactId>
    <scope>test</scope>
</dependency>
```

Cần **Docker** đang chạy (Docker Desktop / Docker Engine) để dùng Testcontainers.

> Ghi chú version: bài này dùng Testcontainers 1.x (đi kèm Spring Boot 3.x). Testcontainers 2.x đổi tên artifact (`testcontainers-postgresql`...) và package; nếu nâng cấp hãy xem migration guide.

## 📚 Lý thuyết

### Test pyramid

```
                 ▲  chậm, đắt, dễ "flaky"
                ╱ ╲
               ╱E2E╲          ít: vài luồng chính (đặt hàng → thanh toán)
              ╱─────╲
             ╱ Integ-╲        vừa: @SpringBootTest + Testcontainers,
            ╱ ration  ╲            @WebMvcTest, @DataJpaTest (slice test)
           ╱───────────╲
          ╱    Unit     ╲     nhiều: JUnit + Mockito, chạy mili-giây
         ╱───────────────╲
                 ▼  nhanh, rẻ, ổn định
```

| Loại | Công cụ | Spring context? | Tốc độ | Kiểm tra gì |
|-----|--------|-----------------|--------|-------------|
| Unit | JUnit 5, Mockito, AssertJ | Không | ms | Logic nghiệp vụ của 1 class |
| Slice | `@WebMvcTest`, `@DataJpaTest` | Một phần | ~1–3s | Một tầng (web, JPA) |
| Integration | `@SpringBootTest` + Testcontainers | Đầy đủ | vài giây | Các tầng ghép với nhau, DB thật |
| E2E | REST client / Playwright | App chạy thật | chậm | Luồng người dùng |

Quy ước Maven: `*Test.java` chạy bởi **Surefire** (`mvn test`), `*IT.java` chạy bởi **Failsafe** (`mvn verify`) nếu cấu hình plugin failsafe.

### JUnit 5

**Là gì:** framework test chuẩn cho Java (JUnit Platform + Jupiter engine + Vintage).

```java
class PriceCalculatorTest {

    private PriceCalculator calculator;

    @BeforeEach
    void setUp() {
        calculator = new PriceCalculator();
    }

    @Test
    @DisplayName("Đơn từ 500.000đ được giảm 10%")
    void discount_whenTotalAtLeast500k() {
        BigDecimal total = calculator.total(List.of(
                new LineItem(new BigDecimal("300000"), 2)));

        assertThat(total).isEqualByComparingTo("540000");
    }

    @Test
    void throws_whenQuantityNegative() {
        assertThatThrownBy(() -> calculator.total(List.of(new LineItem(BigDecimal.TEN, -1))))
                .isInstanceOf(IllegalArgumentException.class)
                .hasMessageContaining("quantity");
    }

    @ParameterizedTest(name = "{0} x {1} = {2}")
    @CsvSource({
            "100000, 1, 100000",
            "250000, 2, 450000",   // 500k → giảm 10%
            "0,      5, 0"
    })
    void total_variousInputs(String price, int qty, String expected) {
        assertThat(calculator.total(List.of(new LineItem(new BigDecimal(price), qty))))
                .isEqualByComparingTo(expected);
    }

    @Nested
    class WhenCartEmpty {
        @Test
        void totalIsZero() {
            assertThat(calculator.total(List.of())).isZero();
        }
    }
}
```

| Annotation | Ý nghĩa |
|-----------|---------|
| `@Test` | Đánh dấu test method |
| `@BeforeEach` / `@AfterEach` | Chạy trước/sau mỗi test |
| `@BeforeAll` / `@AfterAll` | Chạy 1 lần cho class (method `static`) |
| `@DisplayName` | Tên dễ đọc trong báo cáo |
| `@ParameterizedTest` + `@ValueSource`/`@CsvSource`/`@MethodSource` | Test nhiều bộ dữ liệu |
| `@Nested` | Nhóm test theo ngữ cảnh |
| `@Disabled` | Tạm tắt test (ghi rõ lý do) |
| `@Tag("slow")` | Gắn nhãn để lọc khi chạy |

> Ưu tiên **AssertJ** (`assertThat(...)`) vì fluent, thông báo lỗi rõ. So sánh `BigDecimal` dùng `isEqualByComparingTo` (bỏ qua scale: `1.0` == `1.00`).

Cấu trúc **Given – When – Then** (Arrange – Act – Assert) giúp test dễ đọc.

### Mockito

**Là gì:** thư viện tạo **mock** (đối tượng giả) để cô lập class đang test khỏi dependency (repository, client HTTP, mail...).

```java
@ExtendWith(MockitoExtension.class)
class OrderServiceTest {

    @Mock BookRepository bookRepository;
    @Mock OrderRepository orderRepository;
    @Mock ApplicationEventPublisher events;

    @InjectMocks OrderService orderService;

    @Captor ArgumentCaptor<Order> orderCaptor;

    @Test
    void placeOrder_savesOrderAndPublishesEvent() {
        // Given
        Book book = Book.builder().id(1L).title("Clean Code")
                .price(new BigDecimal("200000")).stock(10).build();
        given(bookRepository.findById(1L)).willReturn(Optional.of(book));
        given(orderRepository.save(any(Order.class)))
                .willAnswer(inv -> { Order o = inv.getArgument(0); o.setId(99L); return o; });

        // When
        OrderResponse res = orderService.placeOrder(
                new CreateOrderRequest("a@example.com", List.of(new CreateOrderRequest.Item(1L, 2))));

        // Then
        assertThat(res.id()).isEqualTo(99L);
        then(orderRepository).should().save(orderCaptor.capture());
        assertThat(orderCaptor.getValue().getTotal()).isEqualByComparingTo("400000");
        assertThat(book.getStock()).isEqualTo(8);
        then(events).should().publishEvent(any(OrderPlaced.class));
    }

    @Test
    void placeOrder_throwsWhenOutOfStock() {
        Book book = Book.builder().id(1L).price(BigDecimal.TEN).stock(1).build();
        when(bookRepository.findById(1L)).thenReturn(Optional.of(book));

        assertThatThrownBy(() -> orderService.placeOrder(
                new CreateOrderRequest("a@example.com", List.of(new CreateOrderRequest.Item(1L, 5)))))
                .isInstanceOf(OutOfStockException.class);

        verify(orderRepository, never()).save(any());
    }
}
```

| API | Dùng để |
|-----|---------|
| `when(...).thenReturn(...)` / `given(...).willReturn(...)` | Stub giá trị trả về (BDD style dùng `given`) |
| `thenThrow` / `willThrow` | Giả lập exception |
| `doNothing().when(mock).voidMethod()` | Stub method `void` |
| `verify(mock, times(n)).method()` / `then(mock).should()` | Kiểm tra đã được gọi |
| `ArgumentCaptor` | Bắt tham số để assert chi tiết |
| `any()`, `eq()`, `argThat(...)` | Argument matcher (đã dùng matcher thì mọi tham số phải là matcher) |
| `@Spy` | Đối tượng thật, chỉ stub vài method |

`MockitoExtension` bật **strict stubs**: stub không được dùng sẽ làm test fail (`UnnecessaryStubbingException`) → giúp test gọn.

**Mock trong Spring context:** từ Spring Boot 3.4 / Spring Framework 6.2, dùng `@MockitoBean` và `@MockitoSpyBean` (`org.springframework.test.context.bean.override.mockito`). `@MockBean`/`@SpyBean` cũ đã **deprecated** từ 3.4.

> Đừng mock những gì bạn không sở hữu theo cách quá chi tiết (ví dụ mock `RestClient` từng bước). Bọc nó trong một class của bạn (`PaymentClient`) rồi mock class đó, hoặc dùng WireMock.

### MockMvc (@WebMvcTest)

**Là gì:** `@WebMvcTest` chỉ tải tầng web (controller, `@ControllerAdvice`, filter, converter, Spring Security) — **không** tải service/repository. `MockMvc` gửi request giả vào `DispatcherServlet` mà không cần mở cổng HTTP.

**Khi nào dùng:** kiểm tra mapping URL, validate, status code, JSON response, xử lý exception, phân quyền.

```java
@WebMvcTest(BookController.class)
@Import(SecurityConfig.class)   // nếu cần cấu hình security thật của bạn
class BookControllerTest {

    @Autowired MockMvc mockMvc;
    @Autowired ObjectMapper objectMapper;

    @MockitoBean BookService bookService;
    @MockitoBean JwtDecoder jwtDecoder;   // bean mà SecurityConfig cần

    @Test
    void getBook_returns200() throws Exception {
        given(bookService.findById(1L))
                .willReturn(new BookResponse(1L, "Clean Code", "Robert C. Martin", new BigDecimal("200000")));

        mockMvc.perform(get("/api/books/{id}", 1L).accept(MediaType.APPLICATION_JSON))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.title").value("Clean Code"))
                .andExpect(jsonPath("$.price").value(200000));
    }

    @Test
    void getBook_returns404_whenNotFound() throws Exception {
        given(bookService.findById(42L)).willThrow(new BookNotFoundException(42L));

        mockMvc.perform(get("/api/books/42"))
                .andExpect(status().isNotFound())
                .andExpect(content().contentTypeCompatibleWith(MediaType.APPLICATION_PROBLEM_JSON))
                .andExpect(jsonPath("$.title").value("Book not found"));
    }

    @Test
    @WithMockUser(roles = "ADMIN")
    void createBook_returns400_whenTitleBlank() throws Exception {
        var body = new CreateBookRequest("", "Author", new BigDecimal("100000"), 5);

        mockMvc.perform(post("/api/books")
                        .with(csrf())                          // chỉ cần nếu CSRF đang bật
                        .contentType(MediaType.APPLICATION_JSON)
                        .content(objectMapper.writeValueAsString(body)))
                .andExpect(status().isBadRequest());

        then(bookService).shouldHaveNoInteractions();
    }

    @Test
    void createBook_returns401_whenAnonymous() throws Exception {
        mockMvc.perform(post("/api/books").contentType(MediaType.APPLICATION_JSON).content("{}"))
                .andExpect(status().isUnauthorized());
    }

    @Test
    void createBook_withJwt() throws Exception {
        mockMvc.perform(post("/api/books")
                        .with(jwt().authorities(new SimpleGrantedAuthority("ROLE_ADMIN")))
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("""
                                {"title":"DDD","author":"Eric Evans","price":300000,"stock":3}
                                """))
                .andExpect(status().isCreated())
                .andDo(print());
    }
}
```

Các slice khác: `@DataJpaTest` (JPA + repository, mặc định rollback sau mỗi test và thay DB bằng embedded nếu có), `@JsonTest`, `@RestClientTest`, `@DataRedisTest`.

```java
@DataJpaTest
@AutoConfigureTestDatabase(replace = AutoConfigureTestDatabase.Replace.NONE) // dùng Postgres từ Testcontainers
@Import(TestcontainersConfiguration.class)
class BookRepositoryTest {

    @Autowired BookRepository bookRepository;

    @Test
    void searchByTitle_ignoresCase() {
        bookRepository.save(Book.builder().title("Clean Code").price(BigDecimal.TEN).stock(1).build());

        assertThat(bookRepository.findByTitleContainingIgnoreCase("clean"))
                .extracting(Book::getTitle)
                .containsExactly("Clean Code");
    }
}
```

### Testcontainers (@ServiceConnection)

**Là gì:** thư viện khởi động **container Docker thật** (PostgreSQL, Redis, Kafka, ...) trong lúc chạy test và dọn sau khi xong.

**Tại sao:** H2 khác PostgreSQL (kiểu dữ liệu, JSONB, hàm, lock...) → test pass với H2 nhưng lỗi trên production. Testcontainers cho môi trường giống production.

**`@ServiceConnection`** (Spring Boot 3.1+): Spring Boot tự đọc host/port/username/password của container và cấu hình `DataSource`, Redis, Kafka... — không cần `@DynamicPropertySource`.

Cách 1 — khai báo trong test:

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@Testcontainers
class OrderFlowIT {

    @Container
    @ServiceConnection
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:16-alpine");

    @Container
    @ServiceConnection(name = "redis")
    static GenericContainer<?> redis = new GenericContainer<>(DockerImageName.parse("redis:7-alpine"))
            .withExposedPorts(6379);

    @Autowired TestRestTemplate rest;
    @Autowired BookRepository bookRepository;

    @Test
    void placeOrder_endToEnd() {
        Book book = bookRepository.save(Book.builder().title("Refactoring")
                .price(new BigDecimal("250000")).stock(5).build());

        var req = new CreateOrderRequest("a@example.com", List.of(new CreateOrderRequest.Item(book.getId(), 2)));
        ResponseEntity<OrderResponse> res = rest.postForEntity("/api/orders", req, OrderResponse.class);

        assertThat(res.getStatusCode()).isEqualTo(HttpStatus.CREATED);
        assertThat(bookRepository.findById(book.getId()).orElseThrow().getStock()).isEqualTo(3);
    }
}
```

(Trong ví dụ, endpoint giả định cho phép gọi không cần token; thực tế hãy gửi kèm JWT.)

Cách 2 — **cấu hình dùng chung** (khuyên dùng, Spring Initializr sinh sẵn file này):

```java
@TestConfiguration(proxyBeanMethods = false)
public class TestcontainersConfiguration {

    @Bean
    @ServiceConnection
    PostgreSQLContainer<?> postgresContainer() {
        return new PostgreSQLContainer<>(DockerImageName.parse("postgres:16-alpine"));
    }

    @Bean
    @ServiceConnection(name = "redis")
    GenericContainer<?> redisContainer() {
        return new GenericContainer<>(DockerImageName.parse("redis:7-alpine")).withExposedPorts(6379);
    }
}
```

```java
@SpringBootTest
@Import(TestcontainersConfiguration.class)
class BookstoreApplicationTests {
    @Test void contextLoads() {}
}
```

Container khai báo dạng bean được Spring quản lý vòng đời và **dùng lại** giữa các test class có cùng context (nhờ context caching) → nhanh hơn nhiều.

Bonus — chạy app local với container (không cần cài Postgres):

```java
// src/test/java/.../TestBookstoreApplication.java
public class TestBookstoreApplication {
    public static void main(String[] args) {
        SpringApplication.from(BookstoreApplication::main)
                .with(TestcontainersConfiguration.class)
                .run(args);
    }
}
```

Flyway migration ([Bài 6](06-spring-data-jpa.md)) sẽ tự chạy trên container → test cũng kiểm tra luôn migration.

### Mẹo tăng tốc & ổn định

- Context caching: các test có **cùng cấu hình** dùng lại ApplicationContext. Mỗi `@MockitoBean` khác nhau, `@TestPropertySource` khác nhau, `@DirtiesContext` → tạo context mới (chậm). Gom cấu hình chung vào base class.
- Không dùng `Thread.sleep` để chờ việc async; dùng **Awaitility**: `await().atMost(5, SECONDS).untilAsserted(() -> ...)`.
- Dữ liệu test độc lập: mỗi test tự tạo dữ liệu, dọn bằng `@Transactional` (rollback) hoặc `@Sql`/truncate.
- Cố định thời gian: inject `Clock` thay vì gọi `Instant.now()` trực tiếp.

## ⚠️ Lỗi thường gặp & Best practices

- **Dùng `@SpringBootTest` cho mọi thứ** → test chậm. Unit test thuần cho logic; slice test cho từng tầng.
- **Mock quá nhiều** → test chỉ kiểm tra "đã gọi mock", không kiểm tra hành vi. Assert trên kết quả/trạng thái là chính.
- **Test phụ thuộc thứ tự** hoặc dữ liệu của test khác → flaky.
- **H2 thay cho Postgres** → khác biệt SQL dialect. Dùng Testcontainers.
- **Quên `@Transactional` ảnh hưởng kết quả**: test có `@Transactional` + `RANDOM_PORT` thì request HTTP chạy ở thread/transaction khác → không thấy dữ liệu chưa commit.
- **Dùng `@MockBean` trên Boot 3.4+** → cảnh báo deprecated, chuyển sang `@MockitoBean`.
- **Test thiếu trường hợp lỗi**: 400, 401, 403, 404, 409 quan trọng không kém 200.
- Best practice: tên test mô tả hành vi: `placeOrder_throwsWhenOutOfStock`.
- Best practice: chạy test trong CI ([Bài 16](16-ci-cd.md)) với coverage (JaCoCo), nhưng đừng chạy theo con số 100%.

## 💼 Câu hỏi phỏng vấn

1. Test pyramid là gì? Vì sao unit test ở đáy?
<details><summary>Đáp án</summary>

Mô hình phân bổ số lượng test: nhiều unit test (nhanh, rẻ, ổn định), ít hơn integration test, và ít nhất E2E test (chậm, đắt, dễ flaky). Unit test ở đáy vì cho phản hồi nhanh nhất và chỉ ra lỗi chính xác.
</details>

2. `@Mock` khác `@MockitoBean` (hay `@MockBean`) thế nào?
<details><summary>Đáp án</summary>

`@Mock` là của Mockito, dùng trong unit test không có Spring (với `MockitoExtension`). `@MockitoBean` thay thế/đăng ký một bean trong ApplicationContext của Spring bằng mock, dùng trong `@WebMvcTest`/`@SpringBootTest`. `@MockBean` là phiên bản cũ của Spring Boot, deprecated từ 3.4.
</details>

3. `@WebMvcTest` tải những gì?
<details><summary>Đáp án</summary>

Chỉ các bean liên quan đến MVC: `@Controller`, `@ControllerAdvice`, `@JsonComponent`, `Converter`, `Filter`, `WebMvcConfigurer`, `HandlerMethodArgumentResolver` và Spring Security. Không tải `@Service`, `@Repository`, `@Component` thông thường → phải mock chúng.
</details>

4. `@SpringBootTest` với `MOCK` và `RANDOM_PORT` khác nhau ra sao?
<details><summary>Đáp án</summary>

`MOCK` (mặc định) tạo web context giả, không mở cổng, dùng MockMvc (`@AutoConfigureMockMvc`). `RANDOM_PORT` khởi động server thật trên cổng ngẫu nhiên, dùng `TestRestTemplate`/`WebTestClient`; request chạy ở thread khác nên `@Transactional` trên test không rollback dữ liệu do request tạo ra.
</details>

5. Vì sao nên dùng Testcontainers thay vì H2?
<details><summary>Đáp án</summary>

H2 không giống hoàn toàn PostgreSQL/MySQL (dialect, kiểu dữ liệu, function, lock, index). Testcontainers chạy đúng phiên bản DB production trong Docker nên phát hiện lỗi thực tế, kiểm tra được migration Flyway/Liquibase.
</details>

6. `@ServiceConnection` giải quyết vấn đề gì?
<details><summary>Đáp án</summary>

Trước đây phải dùng `@DynamicPropertySource` để đưa URL/port/username của container vào property. `@ServiceConnection` (Boot 3.1+) cho phép Spring Boot tự tạo `ConnectionDetails` từ container, tự cấu hình DataSource/Redis/Kafka... ít code hơn và ít lỗi hơn.
</details>

7. Làm sao test code `@Async` hoặc consumer Kafka?
<details><summary>Đáp án</summary>

Dùng Awaitility để chờ có điều kiện thay vì sleep cố định; với Kafka dùng Testcontainers Kafka (`@ServiceConnection` hỗ trợ) và kiểm tra kết quả side effect (DB thay đổi). Unit test logic xử lý tách riêng khỏi phần hạ tầng.
</details>

8. Làm sao giữ test suite chạy nhanh?
<details><summary>Đáp án</summary>

Ưu tiên unit test; dùng slice test thay `@SpringBootTest` khi có thể; tránh tạo nhiều ApplicationContext khác nhau (hạn chế `@DirtiesContext`, gom `@MockitoBean` vào base class); dùng lại container; chạy song song khi an toàn.
</details>

## 🏋️ Bài tập

**Cơ bản**
- Viết unit test cho `PriceCalculator` (giảm giá, số lượng âm, giỏ trống) dùng `@ParameterizedTest`.
- Viết `OrderServiceTest` với Mockito: đặt hàng thành công, hết hàng, sách không tồn tại.

**Trung bình**
- `@WebMvcTest(BookController.class)`: test 200, 201, 400 (validate), 401, 403 (user thường tạo sách), 404 (ProblemDetail).
- `@DataJpaTest` + Testcontainers Postgres cho query tìm sách theo khoảng giá có phân trang.

**Nâng cao**
- Tạo `TestcontainersConfiguration` (Postgres + Redis), viết `OrderFlowIT` đi từ đăng nhập → đặt hàng → kiểm tra tồn kho và cache.
- Thêm Kafka container, kiểm tra event `OrderPlacedEvent` được consumer xử lý (dùng Awaitility).
- Cấu hình JaCoCo + Failsafe để `mvn verify` chạy cả `*Test` và `*IT` và tạo báo cáo coverage.

## 🔗 Tài liệu tham khảo

- [Spring Boot – Testing](https://docs.spring.io/spring-boot/reference/testing/index.html)
- [Spring Boot – Testcontainers](https://docs.spring.io/spring-boot/reference/testing/testcontainers.html)
- [Spring Framework – MockMvc](https://docs.spring.io/spring-framework/reference/testing/mockmvc.html)
- [JUnit 5 User Guide](https://junit.org/junit5/docs/current/user-guide/)
- [Mockito](https://site.mockito.org/)
- [AssertJ](https://assertj.github.io/doc/)
- [Testcontainers for Java](https://java.testcontainers.org/)
- [Martin Fowler – The Practical Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html)
- [Baeldung – Mockito Series](https://www.baeldung.com/mockito-series)
