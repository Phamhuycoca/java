# Bài 11: Spring Data Redis ⭐

> Chuyên đề: Redis · [← Bài trước](10-special-structures.md) · [Roadmap](ROADMAP.md) · [Bài sau →](12-dotnet-stackexchange-redis.md)

> **Bối cảnh:** Service Catalog của bookstore dùng `@Cacheable` với cấu hình mặc định. Bốn chuyện xảy ra trong một quý. Nâng phiên bản một class, và mọi pod báo `InvalidClassException` khi đọc cache: dữ liệu được lưu bằng cơ chế serialize của Java. Service .NET muốn đọc cùng key thì thấy `\xac\xed\x00\x05t\x00\x06book:7`. Gọi `@CacheEvict(allEntries = true)` thì Redis đứng 5 giây, vì bên dưới nó chạy `KEYS`. Và khi Redis bảo trì, **mọi** trang sách trả về `500`, dù database vẫn khỏe. Không cái nào là lỗi của Spring. Cả bốn là giá trị mặc định mà không ai xem lại.

## 🎯 Mục tiêu

- Nắm các thành phần: connection factory, template, serializer, cache manager.
- Cấu hình Lettuce: timeout, hành vi khi **mất kết nối**.
- Chọn **serializer** đúng, và hiểu rủi ro của từng loại.
- Cấu hình `RedisCacheManager` cho production: TTL riêng, độ lệch, phiên bản, xóa sau commit, chịu lỗi.
- Dùng **hai Redis** trong một ứng dụng.
- Dùng Spring Session; kiểm thử với Testcontainers.

## 🧰 Chuẩn bị

- `spring-boot-starter-data-redis`. `@Cacheable` cơ bản: [Spring bài 8](../02-spring-boot/08-caching.md). Vì sao cache sai và sập: [bài 5](05-caching-patterns.md).

> Bài viết theo Spring Boot 3 / Spring Data Redis 3. Bản 4 chuyển sang Jackson 3 và có các serializer tên mới (`JacksonJsonRedisSerializer`…), các lớp `Jackson2…` được đánh dấu lỗi thời. Ý tưởng không đổi.

---

## 📚 Lý thuyết

### 1. Các thành phần

```
@Cacheable ──▶ RedisCacheManager ──▶ RedisCacheWriter ─┐
Spring Session ────────────────────────────────────────┤
StringRedisTemplate / RedisTemplate<K, V> ─────────────┼──▶ RedisConnectionFactory ──▶ Lettuce ──▶ Redis
   opsForValue() opsForHash() opsForZSet() execute(…)  ┘        (một kết nối dùng chung, bất đồng bộ bên dưới)
```

- **`StringRedisTemplate`**: key và value là chuỗi UTF-8. Dễ đọc, dễ dùng chung với ngôn ngữ khác. Mặc định nên chọn.
- **`RedisTemplate<Object, Object>`** Spring Boot tạo sẵn thì dùng **serialize của Java** cho cả key lẫn value. Đó là nguồn của `\xac\xed…`. Tránh nó.

### 2. Serializer

| Serializer | Kết quả | Nhận xét |
|---|---|---|
| `JdkSerializationRedisSerializer` (**mặc định** của `RedisTemplate` và `RedisCacheManager`) | Nhị phân của Java | Đổi class là hỏng; ngôn ngữ khác không đọc được; giải mã dữ liệu không tin cậy là lỗ hổng thực thi mã |
| `GenericJackson2JsonRedisSerializer` | JSON có thêm `@class` | Tiện vì một serializer cho mọi kiểu. Gắn tên class vào dữ liệu: đổi package là hỏng |
| `Jackson2JsonRedisSerializer<T>` | JSON sạch | **Nên dùng**: mỗi cache một kiểu, ai cũng đọc được |
| `StringRedisSerializer` | Chuỗi | Cho key, và khi tự chuyển JSON |

Quy tắc: **key luôn là chuỗi; value là JSON không chứa tên class**. Coi định dạng trong cache là một hợp đồng có phiên bản, giống API.

### 3. Lettuce: những gì nên đổi

| | Mặc định | Vấn đề |
|---|---|---|
| Thời gian chờ lệnh | 60 giây | Redis treo thì luồng xử lý request treo theo |
| Khi mất kết nối | **Xếp hàng lệnh**, gửi khi nối lại được | Bộ nhớ phình, và khi nối lại thì một đợt lệnh cũ ập tới. Với cache, nên báo lỗi ngay |
| Đọc từ replica | Chỉ đọc master | Có thể đổi, nhưng nhớ rằng replica trễ |

Kết nối dùng chung cho mọi luồng. Chỉ bật pool khi dùng nhiều lệnh chặn hoặc transaction ([bài 2](02-setup-tools.md)).

### 4. `RedisCacheManager`: năm chỗ phải nghĩ

1. **TTL**: mặc định là **không bao giờ hết hạn**. Đặt cho từng cache, và thêm độ lệch.
2. **Tiền tố và phiên bản**: mặc định `tên-cache::key`. Đưa phiên bản định dạng vào.
3. **Lỗi**: mặc định lỗi Redis **ném ra ngoài** và request hỏng theo. Đổi bằng `CacheErrorHandler`.
4. **`@CacheEvict` trong transaction**: mặc định xóa ngay khi phương thức xong, có thể **trước** khi commit. `transactionAware()` hoãn việc xóa tới sau commit.
5. **`allEntries = true`**: mặc định dùng `KEYS`. Đổi sang `BatchStrategies.scan(...)`, hoặc đừng dùng nó.

Về stampede: `@Cacheable(sync = true)` gom các luồng **trong một pod**. `RedisCacheWriter.lockingRedisCacheWriter` khóa cả cache bằng một khóa chung, nên hai key khác nhau cũng chờ nhau; ít khi là thứ bạn muốn. Với key thật nóng, dùng lớp `BookstoreCache` ở [bài 5](05-caching-patterns.md).

### 5. Bẫy của `@Cacheable`

- **Gọi trong cùng một bean** thì không qua proxy, annotation không có tác dụng.
- Phương thức có nhiều tham số thì key gồm tất cả. Quên một tham số ảnh hưởng tới kết quả (ngôn ngữ, quyền của người dùng) là **trả dữ liệu của người này cho người khác**. Luôn viết `key` tường minh.
- Trả về entity JPA thì serialize kéo theo quan hệ lazy. Cache DTO.
- Kết quả rỗng: `Optional` được gỡ ra trước khi lưu; `null` được lưu thành một dấu đặc biệt trừ khi bạn tắt.

### 6. Repository `@RedisHash`

Spring Data cho phép viết repository trên Redis như với JPA. Tiện cho thứ nhỏ, nhưng cần biết: mỗi `@Indexed` tạo thêm set phụ, và khi object hết hạn thì **chỉ mục không tự được dọn** trừ khi bật nghe sự kiện hết hạn, vốn có thể mất ([bài 9](09-pubsub-streams.md)). Với phần lớn nhu cầu, template và một lớp nhỏ của bạn rõ ràng hơn.

---

## 💻 Cấu hình

### Hai Redis trong một ứng dụng

```yaml
bookstore:
  redis:
    cache: { host: redis-cache, port: 6379, username: app, password: "${REDIS_CACHE_PASSWORD}", timeout: 200ms }
    data:  { host: redis-data,  port: 6379, username: app, password: "${REDIS_DATA_PASSWORD}",  timeout: 1s }
```

```java
@ConfigurationProperties("bookstore.redis")
public record RedisProps(Node cache, Node data) {
    public record Node(String host, int port, String username, String password, Duration timeout) {}
}
```

```java
@Configuration
@EnableConfigurationProperties(RedisProps.class)
public class RedisConfig {

    static LettuceConnectionFactory factory(RedisProps.Node n, String clientName) {
        var server = new RedisStandaloneConfiguration(n.host(), n.port());
        server.setUsername(n.username());
        if (n.password() != null) server.setPassword(n.password());

        var client = LettuceClientConfiguration.builder()
                .clientName(clientName)
                .commandTimeout(n.timeout())
                .clientOptions(ClientOptions.builder()
                        .disconnectedBehavior(ClientOptions.DisconnectedBehavior.REJECT_COMMANDS)     // mất kết nối: lỗi ngay
                        .socketOptions(SocketOptions.builder().connectTimeout(Duration.ofSeconds(2)).build())
                        .timeoutOptions(TimeoutOptions.enabled())
                        .build())
                .build();
        return new LettuceConnectionFactory(server, client);
    }

    @Bean @Primary
    LettuceConnectionFactory dataConnectionFactory(RedisProps p) { return factory(p.data(), "catalog-data"); }

    @Bean
    LettuceConnectionFactory cacheConnectionFactory(RedisProps p) { return factory(p.cache(), "catalog-cache"); }

    @Bean @Primary
    StringRedisTemplate redis(LettuceConnectionFactory dataConnectionFactory) {
        return new StringRedisTemplate(dataConnectionFactory);
    }

    @Bean
    StringRedisTemplate cacheRedis(@Qualifier("cacheConnectionFactory") LettuceConnectionFactory cf) {
        return new StringRedisTemplate(cf);
    }
}
```

Khi bạn tự khai báo connection factory, Spring Boot **thôi** tự cấu hình phần của nó. Các khóa `spring.data.redis.*` không còn tác dụng, và để sót chúng trong file cấu hình sẽ làm người sau hiểu nhầm.

### Cache manager cho production

```java
@Configuration
@EnableCaching
public class CacheConfig implements CachingConfigurer {
    private static final Logger log = LoggerFactory.getLogger(CacheConfig.class);

    @Bean
    RedisCacheManager cacheManager(@Qualifier("cacheConnectionFactory") RedisConnectionFactory cf, ObjectMapper mapper) {
        return RedisCacheManager
                .builder(RedisCacheWriter.nonLockingRedisCacheWriter(cf, BatchStrategies.scan(500)))   // không dùng KEYS
                .withCacheConfiguration("book", typed(mapper, BookView.class, Duration.ofMinutes(5), "v3"))
                .withCacheConfiguration("category", typed(mapper, CategoryPage.class, Duration.ofMinutes(10), "v1"))
                .disableCreateOnMissingCache()          // gõ sai tên cache thì lỗi, thay vì tạo cache mới không có TTL
                .transactionAware()                     // put và evict chạy SAU khi commit
                .enableStatistics()
                .build();
    }

    private static <T> RedisCacheConfiguration typed(ObjectMapper mapper, Class<T> type, Duration ttl, String version) {
        var json = new Jackson2JsonRedisSerializer<>(mapper, type);
        return RedisCacheConfiguration.defaultCacheConfig()
                .computePrefixWith(name -> "catalog:" + version + ":" + name + ":")        // catalog:v3:book:7
                .entryTtl((key, value) -> ttl.multipliedBy(90 + ThreadLocalRandom.current().nextInt(21)).dividedBy(100))   // ±10%
                .disableCachingNullValues()
                .serializeValuesWith(RedisSerializationContext.SerializationPair.fromSerializer(json));
    }

    @Override
    public CacheErrorHandler errorHandler() {
        return new CacheErrorHandler() {
            @Override public void handleCacheGetError(RuntimeException e, Cache cache, Object key) {
                log.warn("Đọc cache {} lỗi, coi như miss: {}", cache.getName(), e.getMessage());      // gồm cả lỗi giải mã JSON
            }
            @Override public void handleCachePutError(RuntimeException e, Cache cache, Object key, Object value) {
                log.warn("Ghi cache {} lỗi: {}", cache.getName(), e.getMessage());
            }
            @Override public void handleCacheEvictError(RuntimeException e, Cache cache, Object key) {
                log.error("KHÔNG xóa được {} trong cache {}: dữ liệu cũ còn tới hết TTL", key, cache.getName(), e);
            }
            @Override public void handleCacheClearError(RuntimeException e, Cache cache) {
                log.error("Không xóa được cache {}", cache.getName(), e);
            }
        };
    }
}
```

Lỗi khi **đọc** thì bỏ qua được. Lỗi khi **xóa** thì nghiêm trọng hơn: khách sẽ thấy dữ liệu cũ. Vì vậy hai mức log khác nhau, và chỉ mức sau có cảnh báo.

`disableCachingNullValues()` khiến phương thức trả `null` ném lỗi khi ghi cache; dùng kèm `unless = "#result == null"`. Muốn cache âm ([bài 5](05-caching-patterns.md)) thì tạo một cache riêng có TTL ngắn.

```java
@Service
@RequiredArgsConstructor
public class BookQueryService {
    private final BookRepository books;

    @Cacheable(cacheNames = "book", key = "#id", sync = true)
    public BookView find(String id) {
        return books.findViewById(id).orElseThrow(() -> new BookNotFoundException(id));
    }

    @Transactional
    @CacheEvict(cacheNames = "book", key = "#id")               // transactionAware: xóa sau khi commit
    public void changePrice(String id, long price) {
        books.updatePrice(id, price);
    }
}
```

### Spring Session

Phiên đăng nhập dùng chung giữa các pod, để deploy không làm khách bị đăng xuất:

```yaml
spring:
  session:
    timeout: 14d
    redis:
      namespace: identity:session
```

- Trỏ vào Redis **dữ liệu** (`noeviction`, có persistence): đánh dấu connection factory của nó bằng `@SpringSessionRedisConnectionFactory`.
- Mặc định phiên cũng được lưu bằng serialize của Java. Khai báo bean tên `springSessionDefaultRedisSerializer` để đổi sang JSON, và **thử kỹ** với đối tượng bảo mật của Spring Security (cần các mô-đun Jackson của nó).
- Để ít thứ trong phiên: ID khách và vài cờ. Không để giỏ hàng, không để entity.

---

## 🧪 Kiểm thử

```java
@SpringBootTest
@Testcontainers
class BookCacheIT {
    @Container
    static final GenericContainer<?> redis = new GenericContainer<>("redis:8.12").withExposedPorts(6379);

    @DynamicPropertySource
    static void props(DynamicPropertyRegistry r) {
        for (var n : List.of("cache", "data")) {
            r.add("bookstore.redis." + n + ".host", redis::getHost);
            r.add("bookstore.redis." + n + ".port", redis::getFirstMappedPort);
            r.add("bookstore.redis." + n + ".timeout", () -> "1s");
        }
    }

    @Autowired BookQueryService service;
    @Autowired @Qualifier("cacheRedis") StringRedisTemplate cache;
    @MockitoBean BookRepository books;

    @BeforeEach void clean() { cache.execute((RedisCallback<Void>) c -> { c.serverCommands().flushDb(); return null; }); }

    @Test void stores_plain_json_under_a_versioned_key_with_ttl() {
        when(books.findViewById("7")).thenReturn(Optional.of(new BookView("7", "Nhà giả kim", 79_000)));

        service.find("7");
        service.find("7");

        verify(books, times(1)).findViewById("7");
        assertThat(cache.opsForValue().get("catalog:v3:book:7")).contains("Nhà giả kim").doesNotContain("@class");
        assertThat(cache.getExpire("catalog:v3:book:7")).isBetween(260L, 331L);        // 5 phút ± 10%
    }

    @Test void unreadable_entry_is_treated_as_a_miss() {
        when(books.findViewById("7")).thenReturn(Optional.of(new BookView("7", "Nhà giả kim", 79_000)));
        cache.opsForValue().set("catalog:v3:book:7", "{hỏng");

        assertThat(service.find("7").title()).isEqualTo("Nhà giả kim");
    }
}
```

(Dùng `@ServiceConnection` thì gọn hơn khi chỉ có **một** Redis tự cấu hình. Ở đây có hai connection factory riêng nên đặt thuộc tính bằng tay.)

Hai test này kiểm tra đúng những thứ hay hỏng khi nâng phiên bản: tên key, định dạng, TTL, và cách xử lý dữ liệu lạ. Đừng dùng Redis giả trong bộ nhớ cho test có script Lua hay TTL: chúng khác Redis thật ở những chi tiết bạn cần kiểm tra.

> `sync = true` đi một đường khác trong Spring so với cách thường, và các bản cũ từng bỏ qua `CacheErrorHandler` ở đó. Chạy thử với Spring Framework 6.2 và Spring Data Redis 3.5 thì lỗi được xử lý đúng: Redis chết, phương thức vẫn trả dữ liệu từ database. Hãy giữ một test "Redis chết" cho các phương thức dùng `sync`, để biết ngay nếu một lần nâng phiên bản làm thay đổi điều này.

---

## 🛒 Áp dụng vào bookstore

| Sự cố | Sửa |
|---|---|
| `InvalidClassException` | JSON có kiểu cho từng cache; phiên bản trong tiền tố |
| Service .NET không đọc được | Key chuỗi, JSON không `@class` |
| `allEntries` làm đứng Redis | `BatchStrategies.scan`; sau đó bỏ hẳn, thay bằng số thế hệ ([bài 4](04-keys-ttl-memory.md)) |
| Redis bảo trì là trang lỗi | `CacheErrorHandler`, timeout 200 ms, `REJECT_COMMANDS` |
| Giá cũ sau khi sửa | `transactionAware()` |

**Chuyển serializer mà không gián đoạn:** đổi tiền tố từ `book::` sang `catalog:v3:book:` trong cùng bản deploy. Pod cũ và pod mới dùng key khác nhau, không ai đọc nhầm. Cache nguội trong vài phút đầu, nên deploy vào giờ thấp điểm. Key cũ không có TTL được dọn bằng `RedisMaintenance` ở [bài 4](04-keys-ttl-memory.md).

**Metric:** `enableStatistics()` cùng Actuator cho `cache.gets{result=hit|miss}` theo từng cache. Lettuce tự gửi metric độ trễ `lettuce.command.completion` qua Micrometer. Cảnh báo theo tỉ lệ trúng của **từng** cache.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Serializer mặc định | Hỏng khi đổi class, không dùng chung được | JSON có kiểu |
| Cache không đặt TTL | Dữ liệu cũ mãi, đầy bộ nhớ | TTL cho từng cache, chặn cache lạ |
| Không có `CacheErrorHandler` | Redis hỏng là ứng dụng hỏng | Lỗi đọc = miss |
| Timeout 60 giây | Cạn luồng | 200 ms cho cache |
| Lettuce xếp hàng lệnh khi mất kết nối | Phình bộ nhớ, dồn lệnh | `REJECT_COMMANDS` |
| `@CacheEvict` trước commit | Cache nạp lại bản cũ | `transactionAware()` |
| `allEntries = true` với `KEYS` | Đứng Redis | `scan`, số thế hệ |
| Key thiếu tham số | Lộ dữ liệu giữa người dùng | Viết `key` tường minh |
| Cache entity JPA | Lazy, vòng lặp, dữ liệu thừa | DTO |

---

## 💼 Câu hỏi phỏng vấn

**1. `RedisTemplate` và `StringRedisTemplate` khác nhau thế nào?**
<details><summary>Đáp án</summary>

Cùng một lớp cơ sở nhưng khác serializer. `RedisTemplate` mặc định dùng serialize của Java cho cả key và value, tạo dữ liệu nhị phân khó đọc, phụ thuộc class và không dùng chung với ngôn ngữ khác. `StringRedisTemplate` dùng chuỗi UTF-8. Nên dùng StringRedisTemplate hoặc cấu hình serializer JSON có kiểu rõ ràng.
</details>

**2. Vì sao không nên dùng serialize mặc định của Java cho cache?**
<details><summary>Đáp án</summary>

Thay đổi class làm dữ liệu cũ không đọc được khi deploy, dữ liệu không đọc được từ ngôn ngữ khác hay bằng mắt, kích thước lớn, và giải mã dữ liệu bị can thiệp có thể dẫn tới thực thi mã. JSON có kiểu theo từng cache kèm phiên bản trong key tránh được các vấn đề này.
</details>

**3. `@CacheEvict` trên một phương thức `@Transactional` có vấn đề gì?**
<details><summary>Đáp án</summary>

Thứ tự giữa việc xóa cache và commit không được bảo đảm theo hướng an toàn; nếu xóa trước khi commit, request khác có thể nạp lại giá trị cũ. Cấu hình transactionAware để thao tác cache được hoãn tới sau commit, hoặc xóa trong sự kiện AFTER_COMMIT. Vẫn cần TTL vì việc xóa có thể thất bại.
</details>

**4. Redis hỏng, làm sao để `@Cacheable` không làm hỏng ứng dụng?**
<details><summary>Đáp án</summary>

Khai báo CacheErrorHandler để lỗi đọc và ghi cache chỉ được ghi log, phương thức gốc vẫn chạy; đặt timeout lệnh ngắn và cho Lettuce từ chối lệnh khi mất kết nối thay vì xếp hàng. Đồng thời bảo vệ database khỏi tải dồn xuống. Phải có test cho tình huống này, nhất là với sync = true.
</details>

**5. Có nên bật connection pool cho Lettuce không?**
<details><summary>Đáp án</summary>

Thường không cần, vì Lettuce ghép nhiều lệnh đồng thời trên một kết nối và an toàn đa luồng. Pool có ích khi dùng lệnh chặn, transaction hoặc WATCH, vốn cần kết nối riêng, hoặc khi có giá trị rất lớn làm nghẽn kết nối chung.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Bật `@Cacheable` với cấu hình mặc định, xem key và value trong `redis-cli`. Chuyển sang cấu hình ở trên và so sánh.
2. Đổi tên một trường trong DTO, giữ nguyên phiên bản, và xem `CacheErrorHandler` xử lý ra sao.

**Trung bình**
3. Viết test chứng minh `@CacheEvict` chạy sau commit, và không chạy khi transaction bị hủy.
4. Tắt container Redis giữa một bài test tải. So thời gian phản hồi giữa cấu hình mặc định và cấu hình trong bài.

**Nâng cao**
5. Viết một `CacheManager` hai tầng: Caffeine 5 giây phía trước, Redis phía sau, vô hiệu hóa qua Pub/Sub ([bài 9](09-pubsub-streams.md)).
6. Chuyển Spring Session sang JSON trên staging, với pod cũ và pod mới cùng chạy. Lập kế hoạch để không khách nào bị đăng xuất.

---

## 🔗 Tài liệu tham khảo

- [Spring Data Redis](https://docs.spring.io/spring-data/redis/reference/) · [Redis Cache](https://docs.spring.io/spring-data/redis/reference/redis/redis-cache.html) · [Serializers](https://docs.spring.io/spring-data/redis/reference/redis/template.html#redis:serializer)
- [Spring Framework: Cache abstraction](https://docs.spring.io/spring-framework/reference/integration/cache.html) · [Spring Session Redis](https://docs.spring.io/spring-session/reference/configuration/redis.html)
- [Lettuce reference](https://redis.github.io/lettuce/) · [Testcontainers](https://java.testcontainers.org/)
- Liên quan trong repo: [Spring bài 8: Caching](../02-spring-boot/08-caching.md) · [Spring bài 13: Testing](../02-spring-boot/13-testing.md)
