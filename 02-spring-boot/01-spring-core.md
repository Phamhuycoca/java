# Bài 1: Spring Core ⭐

> Giai đoạn 2: Spring Boot Backend · [← Bài trước](../01-java-core/12-virtual-thread.md) · [Roadmap](ROADMAP.md) · [Bài sau →](02-spring-boot.md)

> 📦 **Project xuyên suốt giai đoạn 2: `bookstore-api`**. Đây là REST API quản lý **sách (Book)**, **tác giả (Author)**, **đơn hàng (Order)** và **người dùng (User)**. Mỗi bài thêm một lớp năng lực vào project này. Package gốc: `com.example.bookstore`.

## 🎯 Mục tiêu

Sau bài này bạn sẽ:

- Hiểu **Inversion of Control (IoC)** và vai trò của **ApplicationContext**.
- Dùng thành thạo **Dependency Injection** (constructor injection), xử lý tình huống có nhiều bean cùng kiểu (`@Primary`, `@Qualifier`).
- Nắm **Bean Scope** (singleton, prototype, request, session) và **Bean Lifecycle** (`@PostConstruct`, `@PreDestroy`, `BeanPostProcessor`).
- Viết **Aspect** với Spring AOP (`@Around`, `@Before`, `@AfterReturning`...) và hiểu cơ chế proxy.
- Dùng **Profiles** để tách cấu hình dev/test/prod.

## 🧰 Chuẩn bị

Tạo project tại [start.spring.io](https://start.spring.io): **Maven**, **Java 21**, **Spring Boot 3.x**, group `com.example`, artifact `bookstore`.

```xml
<parent>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-parent</artifactId>
    <version>3.3.5</version>
    <relativePath/>
</parent>

<properties>
    <java.version>21</java.version>
</properties>

<dependencies>
    <!-- Spring Core + Context + Boot (chứa IoC container) -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter</artifactId>
    </dependency>
    <!-- AOP (Spring AOP + AspectJ weaver cho annotation @Aspect) -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-aop</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-test</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>
```

> 💡 Bạn có thể dùng bất kỳ bản Spring Boot 3.x nào (3.2+ được khuyến nghị để có virtual threads). Với Boot 3.x, starter AOP là `spring-boot-starter-aop`; Spring Boot 4 đổi tên thành `spring-boot-starter-aspectj`.

## 📚 Lý thuyết

### 1. IoC Container

**Là gì?** *Inversion of Control* (đảo ngược điều khiển) là nguyên lý: **thay vì object tự tạo và quản lý các dependency của nó, một "container" bên ngoài sẽ tạo, lắp ráp và quản lý vòng đời object**. Trong Spring, container đó là `ApplicationContext` (mở rộng từ `BeanFactory`). Các object do container quản lý gọi là **bean**.

**Tại sao?**

- Giảm coupling: class chỉ phụ thuộc vào interface, không `new` implementation cụ thể.
- Dễ test: thay dependency thật bằng mock.
- Tập trung cấu hình (transaction, security, caching...) qua proxy mà không sửa code nghiệp vụ.

```
Không có IoC                                Có IoC
──────────────                              ─────────────────────────────
BookService                                 ApplicationContext
  └─ new JdbcBookRepository()   ───►          ├─ tạo JdbcBookRepository
     (tự tạo, cứng nhắc)                      ├─ tạo BookService(repo)  ← inject
                                              └─ quản lý lifecycle, proxy...
```

**Cách khai báo bean**

| Cách | Ví dụ | Khi nào dùng |
|------|-------|--------------|
| Component scanning | `@Component`, `@Service`, `@Repository`, `@Controller`/`@RestController` | Class do bạn viết |
| Java config | `@Configuration` + `@Bean` | Class thư viện bên thứ ba, cần logic khởi tạo |
| XML | `<bean ...>` | Legacy, hầu như không dùng nữa |

```java
package com.example.bookstore.book;

public interface BookRepository {
    Optional<Book> findById(Long id);
    List<Book> findAll();
    Book save(Book book);
}

@Repository // stereotype của @Component, thêm exception translation cho tầng persistence
public class InMemoryBookRepository implements BookRepository {
    private final Map<Long, Book> store = new ConcurrentHashMap<>();
    private final AtomicLong seq = new AtomicLong();

    @Override public Optional<Book> findById(Long id) { return Optional.ofNullable(store.get(id)); }
    @Override public List<Book> findAll() { return List.copyOf(store.values()); }
    @Override public Book save(Book book) {
        Book saved = book.id() == null ? book.withId(seq.incrementAndGet()) : book;
        store.put(saved.id(), saved);
        return saved;
    }
}

public record Book(Long id, String title, String isbn, BigDecimal price) {
    public Book withId(Long newId) { return new Book(newId, title, isbn, price); }
}
```

Java config cho bean bên thứ ba:

```java
@Configuration
public class AppConfig {

    @Bean
    public Clock clock() {               // inject Clock thay vì gọi LocalDateTime.now() → dễ test
        return Clock.systemDefaultZone();
    }

    @Bean
    public ObjectMapper objectMapper() { // ví dụ; thực tế Spring Boot đã auto-config ObjectMapper
        return new ObjectMapper().findAndRegisterModules();
    }
}
```

> `@SpringBootApplication` = `@SpringBootConfiguration` + `@EnableAutoConfiguration` + `@ComponentScan`. Component scan quét **package chứa class main và các package con** — vì vậy hãy đặt class main ở package gốc `com.example.bookstore`.

**`@Configuration` vs `@Component` chứa `@Bean`**: với `@Configuration` (mặc định `proxyBeanMethods = true`), Spring tạo CGLIB subclass để gọi `clock()` nhiều lần vẫn trả về **cùng một bean singleton**. Với `@Component` ("lite mode") mỗi lần gọi method là một object mới.

### 2. Dependency Injection

**Là gì?** DI là cách hiện thực IoC: container "tiêm" dependency vào object. Có 3 kiểu:

| Kiểu | Ví dụ | Ưu | Nhược |
|------|-------|----|-------|
| **Constructor** ✅ | `BookService(BookRepository repo)` | Field `final`, bất biến, dễ test, phát hiện vòng tròn sớm | Constructor dài nếu quá nhiều dependency (dấu hiệu class làm quá nhiều việc) |
| Setter | `@Autowired void setRepo(...)` | Dependency tùy chọn | Object có thể ở trạng thái thiếu dependency |
| Field | `@Autowired private BookRepository repo;` | Ngắn | Không `final`, khó test không có Spring, che giấu dependency |

```java
@Service
public class BookService {
    private final BookRepository bookRepository;
    private final Clock clock;

    // Chỉ có 1 constructor → không cần @Autowired (từ Spring 4.3)
    public BookService(BookRepository bookRepository, Clock clock) {
        this.bookRepository = bookRepository;
        this.clock = clock;
    }

    public Book create(String title, String isbn, BigDecimal price) {
        return bookRepository.save(new Book(null, title, isbn, price));
    }
}
```

Với Lombok: `@RequiredArgsConstructor` sinh constructor cho mọi field `final`.

**Nhiều bean cùng kiểu** — ví dụ hai cách tính phí ship:

```java
public interface ShippingFeeCalculator { BigDecimal calculate(Order order); }

@Component("standardShipping")
@Primary // được chọn mặc định khi không chỉ rõ
public class StandardShippingCalculator implements ShippingFeeCalculator { ... }

@Component("expressShipping")
public class ExpressShippingCalculator implements ShippingFeeCalculator { ... }

@Service
public class OrderService {
    private final ShippingFeeCalculator defaultCalc;
    private final ShippingFeeCalculator expressCalc;
    private final Map<String, ShippingFeeCalculator> allCalcs; // key = bean name

    public OrderService(ShippingFeeCalculator defaultCalc,
                        @Qualifier("expressShipping") ShippingFeeCalculator expressCalc,
                        Map<String, ShippingFeeCalculator> allCalcs) {
        this.defaultCalc = defaultCalc;
        this.expressCalc = expressCalc;
        this.allCalcs = allCalcs;
    }
}
```

> Inject `List<T>` hoặc `Map<String, T>` để lấy **tất cả** implementation — rất hữu ích cho Strategy pattern.

**Dependency tùy chọn / lazy**: dùng `ObjectProvider<T>` (`getIfAvailable()`, `getIfUnique()`) hoặc `Optional<T>` trong constructor.

**Circular dependency**: A cần B, B cần A qua constructor → lỗi lúc khởi động. Từ Spring Boot 2.6, circular reference bị **cấm mặc định** (`spring.main.allow-circular-references=false`). Cách đúng là thiết kế lại (tách class thứ ba, dùng event), không bật cờ này.

### 3. Bean Scope & Lifecycle

**Scope** quyết định container tạo bao nhiêu instance:

| Scope | Số instance | Dùng khi |
|-------|-------------|----------|
| `singleton` (mặc định) | 1 / ApplicationContext | Service, repository stateless |
| `prototype` | Mới mỗi lần `getBean()`/inject | Object có state, không chia sẻ |
| `request` | 1 / HTTP request | Dữ liệu theo request (web) |
| `session` | 1 / HTTP session | Giỏ hàng theo session (web) |
| `application` | 1 / ServletContext | Hiếm dùng |

```java
@Component
@Scope(ConfigurableBeanFactory.SCOPE_PROTOTYPE)
public class OrderNumberGenerator { ... }

@Component
@RequestScope // = @Scope(value = "request", proxyMode = ScopedProxyMode.TARGET_CLASS)
public class RequestContext {
    private String correlationId;
    // getter/setter
}
```

⚠️ **Inject prototype vào singleton**: prototype chỉ được tạo **một lần** khi singleton được khởi tạo → mất ý nghĩa. Giải pháp: `ObjectProvider<T>.getObject()`, `@Lookup` method, hoặc scoped proxy.

```java
@Service
public class CheckoutService {
    private final ObjectProvider<OrderNumberGenerator> generatorProvider;

    public CheckoutService(ObjectProvider<OrderNumberGenerator> generatorProvider) {
        this.generatorProvider = generatorProvider;
    }

    public String newOrderNumber() {
        return generatorProvider.getObject().next(); // mỗi lần gọi → instance mới
    }
}
```

**Lifecycle của một singleton bean:**

```
 1. Instantiate (gọi constructor)
 2. Populate properties (setter/field injection)
 3. Aware callbacks (BeanNameAware, ApplicationContextAware...)
 4. BeanPostProcessor.postProcessBeforeInitialization
 5. @PostConstruct  →  InitializingBean.afterPropertiesSet()  →  @Bean(initMethod)
 6. BeanPostProcessor.postProcessAfterInitialization   ← AOP proxy được tạo ở đây
 7. Bean sẵn sàng sử dụng
    ...
 8. Context đóng: @PreDestroy → DisposableBean.destroy() → @Bean(destroyMethod)
```

```java
import jakarta.annotation.PostConstruct;
import jakarta.annotation.PreDestroy;

@Component
public class BookCatalogWarmer {
    private static final Logger log = LoggerFactory.getLogger(BookCatalogWarmer.class);
    private final BookRepository repo;

    public BookCatalogWarmer(BookRepository repo) { this.repo = repo; }

    @PostConstruct
    void init() {
        log.info("Seeding sample books...");
        repo.save(new Book(null, "Clean Code", "9780132350884", new BigDecimal("32.50")));
    }

    @PreDestroy
    void shutdown() { log.info("Catalog warmer shutting down"); }
}
```

> Lưu ý: `@PreDestroy` **không** được gọi cho bean `prototype` — container không quản lý việc hủy chúng.
> Nếu cần chạy logic khi ứng dụng *đã sẵn sàng hoàn toàn*, dùng `ApplicationRunner`/`CommandLineRunner` hoặc `@EventListener(ApplicationReadyEvent.class)` thay vì `@PostConstruct`.

### 4. AOP (Aspect-Oriented Programming)

**Là gì?** AOP tách các **cross-cutting concern** (logging, đo thời gian, transaction, security, caching) ra khỏi code nghiệp vụ. Spring dùng AOP nội bộ cho `@Transactional`, `@Cacheable`, `@PreAuthorize`, `@Async`...

**Thuật ngữ:**

| Thuật ngữ | Ý nghĩa |
|-----------|---------|
| Aspect | Module chứa logic cross-cutting (`@Aspect` class) |
| Join point | Điểm có thể chèn logic — trong Spring AOP luôn là **method execution** |
| Pointcut | Biểu thức chọn join point (`execution(...)`, `@annotation(...)`, `within(...)`) |
| Advice | Hành động: `@Before`, `@After`, `@AfterReturning`, `@AfterThrowing`, `@Around` |
| Proxy | Object bọc ngoài bean thật để chèn advice (JDK dynamic proxy hoặc CGLIB) |

**Ví dụ: annotation `@LogExecutionTime` đo thời gian chạy method**

```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface LogExecutionTime {}

@Aspect
@Component
public class PerformanceAspect {
    private static final Logger log = LoggerFactory.getLogger(PerformanceAspect.class);

    @Around("@annotation(com.example.bookstore.common.LogExecutionTime)")
    public Object measure(ProceedingJoinPoint pjp) throws Throwable {
        long start = System.nanoTime();
        try {
            return pjp.proceed(); // gọi method thật
        } finally {
            long ms = (System.nanoTime() - start) / 1_000_000;
            log.info("{} took {} ms", pjp.getSignature().toShortString(), ms);
        }
    }
}

@Aspect
@Component
public class ServiceLoggingAspect {
    private static final Logger log = LoggerFactory.getLogger(ServiceLoggingAspect.class);

    @Pointcut("within(com.example.bookstore..*Service)")
    void serviceLayer() {}

    @Before("serviceLayer()")
    public void logArgs(JoinPoint jp) {
        log.debug("→ {} args={}", jp.getSignature().getName(), Arrays.toString(jp.getArgs()));
    }

    @AfterThrowing(pointcut = "serviceLayer()", throwing = "ex")
    public void logError(JoinPoint jp, Exception ex) {
        log.warn("✖ {} threw {}", jp.getSignature().getName(), ex.toString());
    }
}
```

Dùng:

```java
@Service
public class BookService {
    @LogExecutionTime
    public List<Book> findAll() { return bookRepository.findAll(); }
}
```

**Cơ chế proxy & self-invocation:**

```
Controller ──► [Proxy của BookService] ──advice──► BookService.findAll()
                                                        │
                                                        └─ this.other()  ✖ KHÔNG đi qua proxy
```

- Spring Boot mặc định dùng **CGLIB** (`spring.aop.proxy-target-class=true`) → proxy là subclass. Vì vậy **method `final`/`private`/`static` không bị advise**.
- Gọi method nội bộ qua `this` **bỏ qua proxy** → advice không chạy. Đây cũng là nguyên nhân `@Transactional`/`@Cacheable` "không hoạt động" (xem Bài 6, Bài 8).

**Spring AOP vs AspectJ:**

| | Spring AOP | AspectJ (full) |
|--|-----------|----------------|
| Cơ chế | Proxy runtime | Weaving lúc compile/load-time |
| Join point | Chỉ method execution của Spring bean | Field, constructor, mọi object |
| Self-invocation | Không bắt | Bắt được |
| Độ phức tạp | Thấp | Cao hơn (cần weaver) |

### 5. Profiles

**Là gì?** Profile là nhãn logic để **bật/tắt bean và cấu hình theo môi trường** (dev, test, prod).

```java
public interface PaymentGateway { PaymentResult charge(Order order); }

@Component
@Profile("dev")              // chỉ tạo khi profile dev active
public class FakePaymentGateway implements PaymentGateway { ... }

@Component
@Profile("!dev")             // mọi profile trừ dev
public class StripePaymentGateway implements PaymentGateway { ... }
```

Cấu hình theo profile — file riêng `application-{profile}.yml` hoặc multi-document trong một file:

```yaml
# application.yml
spring:
  application:
    name: bookstore-api
  profiles:
    active: dev          # mặc định khi chạy local
---
spring:
  config:
    activate:
      on-profile: dev
bookstore:
  payment:
    sandbox: true
---
spring:
  config:
    activate:
      on-profile: prod
bookstore:
  payment:
    sandbox: false
```

**Kích hoạt profile:**

| Cách | Ví dụ |
|------|-------|
| Biến môi trường | `SPRING_PROFILES_ACTIVE=prod` |
| Tham số dòng lệnh | `java -jar app.jar --spring.profiles.active=prod` |
| JVM property | `-Dspring.profiles.active=prod` |
| Trong test | `@ActiveProfiles("test")` |

**Profile groups** (Spring Boot 2.4+):

```yaml
spring:
  profiles:
    group:
      prod: "prod-db,prod-mq"
```

> Khuyến nghị: **không** đặt `spring.profiles.active=prod` cứng trong file đóng gói; để môi trường triển khai (Docker/K8s) truyền vào.

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Nguyên nhân | Cách khắc phục |
|-----|-------------|----------------|
| `NoSuchBeanDefinitionException` | Class nằm ngoài package được scan, thiếu annotation, profile không khớp | Đặt main class ở package gốc; kiểm tra `@Profile` |
| `NoUniqueBeanDefinitionException` | Nhiều bean cùng kiểu | `@Primary`, `@Qualifier`, hoặc inject `List/Map` |
| `BeanCurrentlyInCreationException` (circular) | A ↔ B qua constructor | Thiết kế lại; tách logic chung; dùng event |
| Advice/`@Transactional` không chạy | Self-invocation, method `private`/`final` | Gọi qua bean khác; method `public` |
| Singleton có state mutable | Field thay đổi theo request | Giữ bean stateless; state để trong biến local hoặc request scope |
| Prototype trong singleton không "mới" | Inject một lần | `ObjectProvider`, `@Lookup` |

Best practices:

- ✅ Luôn dùng **constructor injection** + field `final`.
- ✅ Lập trình với **interface**; inject `Clock`, không gọi `now()` trực tiếp.
- ✅ Giữ singleton **stateless & thread-safe**.
- ✅ AOP cho cross-cutting concern; đừng nhét logic nghiệp vụ vào aspect.
- ✅ Profile cho khác biệt môi trường; secret lấy từ biến môi trường/secret manager.

## 💼 Câu hỏi phỏng vấn

**1. IoC và DI khác nhau thế nào?**
<details><summary>Đáp án</summary>

IoC là **nguyên lý**: quyền tạo/quản lý object chuyển từ code ứng dụng sang framework. DI là **một kỹ thuật** hiện thực IoC: dependency được truyền vào (qua constructor/setter/field) thay vì object tự tạo. Ngoài DI còn có Service Locator, Template Method... cũng là dạng IoC.
</details>

**2. `BeanFactory` và `ApplicationContext` khác gì?**
<details><summary>Đáp án</summary>

`BeanFactory` là interface cơ bản: tạo và lấy bean (lazy). `ApplicationContext` mở rộng `BeanFactory`, thêm: khởi tạo eager singleton, event publishing (`ApplicationEventPublisher`), i18n (`MessageSource`), resource loading, tích hợp AOP, `Environment`/profiles. Thực tế luôn dùng `ApplicationContext`.
</details>

**3. Vì sao nên dùng constructor injection?**
<details><summary>Đáp án</summary>

Field có thể `final` (bất biến, thread-safe), dependency rõ ràng trong signature, object luôn ở trạng thái hợp lệ sau khi tạo, unit test dễ (`new BookService(mockRepo, clock)`) không cần Spring, và circular dependency bị phát hiện ngay lúc khởi động.
</details>

**4. Singleton bean có thread-safe không?**
<details><summary>Đáp án</summary>

Không tự động. Singleton chỉ nghĩa là một instance được chia sẻ giữa mọi thread. Nếu bean có state mutable (field thay đổi), sẽ có race condition. Giải pháp: giữ bean stateless, dùng biến local, cấu trúc thread-safe (`ConcurrentHashMap`, `AtomicLong`) hoặc scope khác.
</details>

**5. Điều gì xảy ra khi inject prototype bean vào singleton bean?**
<details><summary>Đáp án</summary>

Prototype chỉ được tạo một lần lúc singleton được khởi tạo, sau đó singleton luôn dùng instance đó. Để lấy instance mới mỗi lần: `ObjectProvider<T>#getObject()`, method `@Lookup`, hoặc scoped proxy (`proxyMode = ScopedProxyMode.TARGET_CLASS`).
</details>

**6. Thứ tự lifecycle callback của bean?**
<details><summary>Đáp án</summary>

Constructor → inject dependency → `*Aware` → `BeanPostProcessor#postProcessBeforeInitialization` → `@PostConstruct` → `afterPropertiesSet()` → custom `initMethod` → `postProcessAfterInitialization` (tạo proxy AOP) → sử dụng → `@PreDestroy` → `destroy()` → `destroyMethod`.
</details>

**7. Spring AOP hoạt động thế nào? Vì sao self-invocation không kích hoạt advice?**
<details><summary>Đáp án</summary>

Spring tạo proxy (CGLIB subclass hoặc JDK dynamic proxy) bọc bean thật trong `postProcessAfterInitialization`. Bean khác nhận proxy; khi gọi method, proxy chạy advice rồi ủy quyền cho object thật. Khi trong object thật gọi `this.method()`, lời gọi đi thẳng tới object chứ không qua proxy nên advice bị bỏ qua.
</details>

**8. `@Around` khác `@Before` thế nào?**
<details><summary>Đáp án</summary>

`@Before` chạy trước method, không chặn được việc gọi (trừ khi ném exception) và không thấy kết quả. `@Around` bao toàn bộ lời gọi qua `ProceedingJoinPoint#proceed()`: có thể sửa argument, bỏ qua lời gọi, đổi giá trị trả về, bắt exception, đo thời gian. Mạnh nhất nhưng phải nhớ gọi `proceed()` và trả về kết quả.
</details>

**9. `@Configuration` khác `@Component` khi chứa `@Bean`?**
<details><summary>Đáp án</summary>

`@Configuration` (full mode, `proxyBeanMethods=true`) được CGLIB proxy nên gọi method `@Bean` từ method khác vẫn trả về cùng singleton. Trong `@Component` (lite mode) mỗi lần gọi là `new` instance thường. Có thể đặt `@Configuration(proxyBeanMethods = false)` để khởi động nhanh hơn nếu không gọi chéo các method `@Bean`.
</details>

## 🏋️ Bài tập

**Cơ bản**
1. Tạo project `bookstore-api`, viết `Book` record, interface `BookRepository`, `InMemoryBookRepository` và `BookService` (constructor injection). Seed 3 cuốn sách bằng `ApplicationRunner` và in ra console.
2. Tạo bean `Clock` trong `AppConfig`; trong unit test của `BookService`, truyền `Clock.fixed(...)` mà không khởi động Spring.

**Trung bình**
3. Tạo interface `DiscountPolicy` với 2 implementation `NoDiscount` (`@Primary`) và `BlackFridayDiscount`. Viết `PricingService` nhận `Map<String, DiscountPolicy>` và chọn policy theo tên.
4. Viết aspect `@LogExecutionTime` và một aspect `@AfterThrowing` log lỗi cho mọi class `*Service`. Chứng minh self-invocation không kích hoạt aspect bằng một test.

**Nâng cao**
5. Tạo `FakePaymentGateway` (`@Profile("dev")`) và `StripePaymentGateway` (`@Profile("prod")`, chỉ log). Viết test với `@ActiveProfiles` kiểm tra đúng bean được inject.
6. Viết một `BeanPostProcessor` in ra tên mọi bean thuộc package `com.example.bookstore` và cho biết bean nào là AOP proxy (`AopUtils.isAopProxy(bean)`).

## 🔗 Tài liệu tham khảo

- [Spring Framework Reference — The IoC Container](https://docs.spring.io/spring-framework/reference/core/beans.html)
- [Spring Framework Reference — Aspect Oriented Programming with Spring](https://docs.spring.io/spring-framework/reference/core/aop.html)
- [Spring Boot Reference — Profiles](https://docs.spring.io/spring-boot/reference/features/profiles.html)
- [Baeldung — Guide to Spring Bean Scopes](https://www.baeldung.com/spring-bean-scopes)
- [Baeldung — Introduction to Spring AOP](https://www.baeldung.com/spring-aop)
- [Baeldung — Constructor Dependency Injection in Spring](https://www.baeldung.com/constructor-injection-in-spring)
