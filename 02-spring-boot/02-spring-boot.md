# Bài 2: Spring Boot

> Giai đoạn 2: Spring Boot Backend · [← Bài trước](01-spring-core.md) · [Roadmap](ROADMAP.md) · [Bài sau →](03-rest-api.md)

## 🎯 Mục tiêu

- Hiểu **Auto-configuration** hoạt động thế nào và cách debug nó.
- Biết các **Starter** phổ biến và vai trò dependency management.
- Viết cấu hình **application.yml** đúng chuẩn, hiểu thứ tự ưu tiên của các nguồn cấu hình.
- Bind cấu hình vào object type-safe với **@ConfigurationProperties** (kèm validation).
- Bật và bảo mật **Actuator** (health, info, metrics), viết custom `HealthIndicator`.

## 🧰 Chuẩn bị

Tiếp tục project `bookstore-api` từ Bài 1. Thêm:

```xml
<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-web</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-actuator</artifactId>
    </dependency>
    <!-- Validate @ConfigurationProperties -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-validation</artifactId>
    </dependency>
    <!-- Sinh metadata để IDE gợi ý property tự định nghĩa -->
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-configuration-processor</artifactId>
        <optional>true</optional>
    </dependency>
</dependencies>
```

## 📚 Lý thuyết

### 1. Auto-configuration

**Là gì?** Spring Boot tự động tạo các bean "hợp lý" dựa trên **những gì có trong classpath**, **những bean bạn đã khai báo** và **các property**. Ví dụ: có `spring-webmvc` + Tomcat trong classpath → tự cấu hình `DispatcherServlet`, embedded Tomcat, Jackson `ObjectMapper`...

**Cơ chế:**

```
@SpringBootApplication
   └─ @EnableAutoConfiguration
        └─ AutoConfigurationImportSelector
             └─ đọc META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports
                  └─ danh sách class @AutoConfiguration (DataSourceAutoConfiguration, JacksonAutoConfiguration, ...)
                        └─ mỗi class được lọc bởi các @Conditional...
```

> Spring Boot 3 dùng file `AutoConfiguration.imports`; file `spring.factories` cho auto-config đã bị loại bỏ (chỉ còn dùng cho mục đích khác).

**Các điều kiện (`@Conditional`) phổ biến:**

| Annotation | Bean được tạo khi |
|------------|-------------------|
| `@ConditionalOnClass` | Class có trong classpath |
| `@ConditionalOnMissingBean` | Người dùng **chưa** khai báo bean cùng kiểu → "back off" |
| `@ConditionalOnBean` | Đã có bean nào đó |
| `@ConditionalOnProperty` | Property có giá trị phù hợp |
| `@ConditionalOnWebApplication` | Là web app |
| `@ConditionalOnResource` | Có resource trong classpath |

**Ghi đè auto-config**: chỉ cần khai báo bean của bạn — nhờ `@ConditionalOnMissingBean`, Boot sẽ lùi lại.

```java
@Configuration
public class JacksonConfig {
    // Thay vì thay thế cả ObjectMapper, nên dùng customizer để giữ cấu hình mặc định của Boot
    @Bean
    Jackson2ObjectMapperBuilderCustomizer jsonCustomizer() {
        return builder -> builder
                .featuresToDisable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS);
    }
}
```

**Tự viết auto-configuration** (cho thư viện nội bộ):

```java
@AutoConfiguration
@ConditionalOnClass(AuditClient.class)
@EnableConfigurationProperties(AuditProperties.class)
public class AuditAutoConfiguration {

    @Bean
    @ConditionalOnMissingBean
    @ConditionalOnProperty(prefix = "audit", name = "enabled", havingValue = "true", matchIfMissing = true)
    public AuditClient auditClient(AuditProperties props) {
        return new AuditClient(props.endpoint());
    }
}
```

Và khai báo trong `src/main/resources/META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`:

```
com.example.audit.AuditAutoConfiguration
```

**Debug auto-config:**

- Chạy với `--debug` (hoặc `debug: true`) → in **Condition Evaluation Report** (Positive/Negative matches).
- Actuator endpoint `/actuator/conditions`.
- Loại trừ: `@SpringBootApplication(exclude = DataSourceAutoConfiguration.class)` hoặc `spring.autoconfigure.exclude=...`.

### 2. Starters

**Là gì?** Starter là **dependency "gói sẵn"** kéo theo một tập thư viện tương thích cho một tính năng. Phiên bản được quản lý bởi `spring-boot-dependencies` BOM (thông qua `spring-boot-starter-parent`) → bạn **không cần ghi version**.

| Starter | Cung cấp |
|---------|----------|
| `spring-boot-starter-web` | Spring MVC, Jackson, embedded Tomcat |
| `spring-boot-starter-webflux` | Reactive web, Netty |
| `spring-boot-starter-data-jpa` | Hibernate, Spring Data JPA, HikariCP |
| `spring-boot-starter-validation` | Hibernate Validator (Jakarta Bean Validation) |
| `spring-boot-starter-security` | Spring Security |
| `spring-boot-starter-oauth2-resource-server` | Xác thực JWT/opaque token |
| `spring-boot-starter-actuator` | Health, metrics, monitoring |
| `spring-boot-starter-cache` | Spring Cache abstraction |
| `spring-boot-starter-data-redis` | Lettuce + Spring Data Redis |
| `spring-boot-starter-test` | JUnit 5, Mockito, AssertJ, Spring Test |

**Đổi embedded server** (ví dụ sang Jetty):

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
    <exclusions>
        <exclusion>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-tomcat</artifactId>
        </exclusion>
    </exclusions>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-jetty</artifactId>
</dependency>
```

**Không dùng parent?** Import BOM:

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-dependencies</artifactId>
            <version>3.3.5</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>
```

### 3. application.yml

**Là gì?** File cấu hình ngoài code (`src/main/resources/application.yml` hoặc `.properties`). YAML gọn hơn với cấu trúc lồng nhau.

```yaml
server:
  port: 8080
  shutdown: graceful            # chờ request đang chạy hoàn tất khi tắt

spring:
  application:
    name: bookstore-api
  threads:
    virtual:
      enabled: true             # Java 21 + Boot 3.2+: dùng virtual threads cho Tomcat, @Async...
  lifecycle:
    timeout-per-shutdown-phase: 30s
  jackson:
    default-property-inclusion: non_null

logging:
  level:
    root: INFO
    com.example.bookstore: DEBUG

bookstore:
  name: "BookStore API"
  max-page-size: 100
  shipping:
    free-threshold: 500000
    default-fee: 30000
  admin-emails:
    - admin@bookstore.local
    - ops@bookstore.local
```

**Placeholder & giá trị mặc định:**

```yaml
spring:
  datasource:
    url: jdbc:postgresql://${DB_HOST:localhost}:${DB_PORT:5432}/bookstore
    username: ${DB_USER:bookstore}
    password: ${DB_PASSWORD}     # bắt buộc truyền từ môi trường
```

**Thứ tự ưu tiên (cao → thấp, rút gọn):**

```
1. Command line args            --server.port=9090
2. SPRING_APPLICATION_JSON
3. Biến môi trường OS            SERVER_PORT=9090  (relaxed binding)
4. application-{profile}.yml bên ngoài jar (./config/)
5. application.yml bên ngoài jar
6. application-{profile}.yml trong jar
7. application.yml trong jar
8. @PropertySource, default properties
```

**Relaxed binding**: `bookstore.max-page-size`, `bookstore.maxPageSize`, `BOOKSTORE_MAXPAGESIZE` đều map về cùng property. Khuyến nghị dùng dạng **kebab-case** trong file.

**Import cấu hình bổ sung:**

```yaml
spring:
  config:
    import: "optional:file:./secrets.yml"
```

### 4. @ConfigurationProperties

**Là gì?** Bind một nhóm property theo `prefix` vào một object Java **type-safe**, có validation, có IDE auto-complete (nhờ configuration-processor). Tốt hơn rải `@Value` khắp nơi.

```java
package com.example.bookstore.config;

import jakarta.validation.Valid;
import jakarta.validation.constraints.*;
import org.springframework.boot.context.properties.ConfigurationProperties;
import org.springframework.boot.context.properties.bind.DefaultValue;
import org.springframework.validation.annotation.Validated;

@Validated
@ConfigurationProperties(prefix = "bookstore")
public record BookstoreProperties(
        @NotBlank String name,
        @Min(1) @Max(500) @DefaultValue("50") int maxPageSize,
        @Valid Shipping shipping,
        List<@Email String> adminEmails
) {
    public record Shipping(
            @PositiveOrZero long freeThreshold,
            @PositiveOrZero long defaultFee
    ) {}
}
```

Đăng ký:

```java
@SpringBootApplication
@ConfigurationPropertiesScan   // quét mọi @ConfigurationProperties trong package
public class BookstoreApplication {
    public static void main(String[] args) {
        SpringApplication.run(BookstoreApplication.class, args);
    }
}
```

Dùng:

```java
@Service
public class ShippingService {
    private final BookstoreProperties props;

    public ShippingService(BookstoreProperties props) { this.props = props; }

    public long feeFor(long orderTotal) {
        var s = props.shipping();
        return orderTotal >= s.freeThreshold() ? 0 : s.defaultFee();
    }
}
```

> Với record (constructor binding), object là **immutable**. Nếu cấu hình sai (`max-page-size: 1000`), ứng dụng **fail-fast** lúc khởi động — tốt hơn nhiều so với lỗi runtime.

**`@Value` vs `@ConfigurationProperties`:**

| | `@Value` | `@ConfigurationProperties` |
|--|---------|---------------------------|
| Phạm vi | Một giá trị | Một nhóm có cấu trúc |
| Type-safe, nested object, list/map | Hạn chế | ✅ |
| Validation (`@Validated`) | ❌ | ✅ |
| Relaxed binding | Hạn chế | ✅ đầy đủ |
| SpEL (`#{...}`) | ✅ | ❌ |
| Metadata cho IDE | ❌ | ✅ |

Kiểu đặc biệt được hỗ trợ: `Duration` (`30s`, `5m`), `DataSize` (`10MB`), `Period`, enum, `List`, `Map`.

### 5. Actuator

**Là gì?** Actuator cung cấp các endpoint **production-ready** để giám sát & quản lý ứng dụng: health, metrics, info, env, loggers, threaddump...

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus   # mặc định chỉ expose "health"
  endpoint:
    health:
      show-details: when-authorized
      probes:
        enabled: true          # /actuator/health/liveness & /readiness (tự bật khi chạy trên K8s)
  info:
    env:
      enabled: true
  server:
    port: 8081                 # tách port quản trị khỏi port public (khuyến nghị)

info:
  app:
    name: ${spring.application.name}
    version: "@project.version@"   # resource filtering của spring-boot-starter-parent
```

| Endpoint | Mục đích |
|----------|----------|
| `/actuator/health` | Trạng thái UP/DOWN (DB, disk, Redis...) |
| `/actuator/health/liveness`, `/readiness` | Probe cho Kubernetes |
| `/actuator/info` | Thông tin build/app |
| `/actuator/metrics` | Danh sách metric Micrometer |
| `/actuator/prometheus` | Định dạng Prometheus (cần `micrometer-registry-prometheus`) |
| `/actuator/loggers` | Xem/đổi log level lúc runtime |
| `/actuator/env`, `/configprops` | Xem cấu hình (giá trị nhạy cảm bị che) |
| `/actuator/conditions`, `/beans`, `/mappings` | Debug |

**Custom HealthIndicator:**

```java
@Component("paymentGateway") // tên hiển thị trong /actuator/health
public class PaymentGatewayHealthIndicator implements HealthIndicator {
    private final PaymentGateway gateway;

    public PaymentGatewayHealthIndicator(PaymentGateway gateway) { this.gateway = gateway; }

    @Override
    public Health health() {
        try {
            boolean ok = gateway.ping();
            return ok ? Health.up().withDetail("provider", "stripe").build()
                      : Health.down().withDetail("reason", "ping failed").build();
        } catch (Exception e) {
            return Health.down(e).build();
        }
    }
}
```

**Custom metric với Micrometer:**

```java
@Service
public class OrderService {
    private final Counter ordersCreated;

    public OrderService(MeterRegistry registry) {
        this.ordersCreated = Counter.builder("bookstore.orders.created")
                .description("Number of orders created")
                .register(registry);
    }

    public Order create(CreateOrderCommand cmd) {
        // ...
        ordersCreated.increment();
        return order;
    }
}
```

> ⚠️ **Bảo mật**: endpoint như `/env`, `/heapdump`, `/loggers` có thể lộ thông tin nhạy cảm. Chỉ expose những gì cần, đặt sau Spring Security hoặc port quản trị nội bộ.

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Khắc phục |
|-----|-----------|
| Thêm starter-data-jpa nhưng chưa có DB → `Failed to configure a DataSource` | Cấu hình `spring.datasource.*` hoặc thêm H2 cho dev, hoặc exclude auto-config |
| YAML sai indent / dùng tab | YAML chỉ dùng **space**; kiểm tra bằng IDE |
| Ghi version cho dependency đã được BOM quản lý | Bỏ version → tránh xung đột |
| Hard-code secret trong `application.yml` | Dùng biến môi trường, Vault, K8s Secret |
| `@ConfigurationProperties` không được bind | Thiếu `@ConfigurationPropertiesScan` hoặc `@EnableConfigurationProperties` |
| Expose `management.endpoints.web.exposure.include=*` ở prod | Chỉ expose endpoint cần thiết |

Best practices:

- ✅ Ưu tiên **customizer** (`Jackson2ObjectMapperBuilderCustomizer`, `WebMvcConfigurer`) thay vì thay thế toàn bộ bean auto-config.
- ✅ Gom cấu hình nghiệp vụ dưới một prefix riêng (`bookstore.*`) bằng `@ConfigurationProperties` + `@Validated`.
- ✅ Bật `server.shutdown=graceful` và health probes khi chạy container.
- ✅ Dùng `--debug` hoặc `/actuator/conditions` khi "bean không được tạo".

## 💼 Câu hỏi phỏng vấn

**1. Spring Boot khác Spring Framework thế nào?**
<details><summary>Đáp án</summary>

Spring Framework là nền tảng (IoC, AOP, MVC, Data...). Spring Boot là lớp "opinionated" trên đó: auto-configuration, starters, embedded server (chạy `java -jar`), externalized configuration, Actuator. Boot không thay Spring mà giảm cấu hình thủ công.
</details>

**2. Auto-configuration hoạt động thế nào?**
<details><summary>Đáp án</summary>

`@EnableAutoConfiguration` import các class liệt kê trong `META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports`. Mỗi class là `@AutoConfiguration` có các `@Conditional...` (OnClass, OnMissingBean, OnProperty...). Chỉ những class thỏa điều kiện mới đăng ký bean. Auto-config được xử lý sau bean của người dùng nên `@ConditionalOnMissingBean` cho phép người dùng ghi đè.
</details>

**3. Làm sao biết vì sao một auto-config không được áp dụng?**
<details><summary>Đáp án</summary>

Chạy với `--debug` để xem Condition Evaluation Report, hoặc gọi `/actuator/conditions`. Report liệt kê positive/negative matches và lý do (ví dụ "did not find required class ...").
</details>

**4. Starter là gì? Vì sao không cần ghi version?**
<details><summary>Đáp án</summary>

Starter là POM tổng hợp dependency cho một tính năng. Version được quản lý tập trung bởi BOM `spring-boot-dependencies` (kế thừa qua `spring-boot-starter-parent` hoặc import), đảm bảo các thư viện tương thích với nhau.
</details>

**5. Thứ tự ưu tiên cấu hình? Làm sao override port khi deploy?**
<details><summary>Đáp án</summary>

Command-line args > biến môi trường > file bên ngoài jar > file trong jar (profile-specific luôn ưu tiên hơn file chung cùng vị trí). Override port: `--server.port=9090` hoặc `SERVER_PORT=9090`.
</details>

**6. `@ConfigurationProperties` có lợi gì so với `@Value`?**
<details><summary>Đáp án</summary>

Type-safe, gom nhóm có cấu trúc (nested, list, map), immutable với record, validation bằng `@Validated` (fail-fast khi khởi động), relaxed binding đầy đủ, metadata cho IDE. `@Value` chỉ phù hợp giá trị đơn lẻ hoặc cần SpEL.
</details>

**7. Liveness và readiness probe khác nhau thế nào?**
<details><summary>Đáp án</summary>

Liveness: ứng dụng còn "sống" không — nếu fail, K8s **restart** container. Readiness: ứng dụng sẵn sàng nhận traffic chưa — nếu fail, K8s **ngừng gửi traffic** nhưng không restart. Không nên đưa kiểm tra dependency bên ngoài (DB) vào liveness, vì DB chậm sẽ làm restart hàng loạt.
</details>

**8. Những rủi ro bảo mật của Actuator?**
<details><summary>Đáp án</summary>

`/env`, `/configprops` có thể lộ cấu hình; `/heapdump` chứa dữ liệu bộ nhớ (có thể có password/token); `/loggers` cho phép đổi log level; `/shutdown` tắt app. Cần giới hạn exposure, bảo vệ bằng Spring Security, tách management port, không public ra internet.
</details>

## 🏋️ Bài tập

**Cơ bản**
1. Thêm `spring-boot-starter-web` và `actuator`. Expose `health,info`; cấu hình `info.app.*` và kiểm tra `GET /actuator/info`.
2. Tạo `application-dev.yml` (port 8080, log DEBUG) và `application-prod.yml` (port 80, log INFO). Chạy với `--spring.profiles.active=prod`.

**Trung bình**
3. Tạo `BookstoreProperties` (record) với `name`, `maxPageSize`, `shipping.freeThreshold`, `shipping.defaultFee`; thêm validation. Cố tình cấu hình sai và quan sát lỗi khởi động.
4. Viết `ShippingService` dùng properties trên, unit test với các ngưỡng khác nhau.

**Nâng cao**
5. Viết `PaymentGatewayHealthIndicator` và counter `bookstore.orders.created`; xem qua `/actuator/health` và `/actuator/metrics/bookstore.orders.created`.
6. Tạo module `audit-spring-boot-starter` riêng với `AuditAutoConfiguration` (`@ConditionalOnMissingBean`, `@ConditionalOnProperty`), dùng nó trong `bookstore-api` và chứng minh có thể ghi đè bean.

## 🔗 Tài liệu tham khảo

- [Spring Boot Reference — Auto-configuration](https://docs.spring.io/spring-boot/reference/using/auto-configuration.html)
- [Spring Boot Reference — Externalized Configuration](https://docs.spring.io/spring-boot/reference/features/external-config.html)
- [Spring Boot Reference — Creating Your Own Auto-configuration](https://docs.spring.io/spring-boot/reference/features/developing-auto-configuration.html)
- [Spring Boot Reference — Actuator](https://docs.spring.io/spring-boot/reference/actuator/index.html)
- [Spring Guides — Building a RESTful Web Service with Spring Boot Actuator](https://spring.io/guides/gs/actuator-service/)
- [Baeldung — Guide to @ConfigurationProperties in Spring Boot](https://www.baeldung.com/configuration-properties-in-spring-boot)
