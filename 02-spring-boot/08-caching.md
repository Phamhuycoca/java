# Bài 8: Caching

> Giai đoạn 2: Spring Boot Backend · [← Bài trước](07-spring-security.md) · [Roadmap](ROADMAP.md) · [Bài sau →](09-rate-limiter.md)

## 🎯 Mục tiêu

- Dùng **Spring Cache abstraction** với `@Cacheable`, `@CachePut`, `@CacheEvict`, `@Caching`.
- Tích hợp **Redis** làm cache phân tán, cấu hình serializer JSON.
- Thiết lập **TTL & Eviction** phù hợp từng loại dữ liệu; hiểu các chính sách eviction của Redis.
- Hiểu và tự hiện thực pattern **Cache-Aside**, so sánh với các pattern khác; xử lý cache stampede, penetration, avalanche.

## 🧰 Chuẩn bị

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-cache</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>   <!-- Lettuce client -->
</dependency>
<!-- (tùy chọn) cache local trong JVM -->
<dependency>
    <groupId>com.github.ben-manes.caffeine</groupId>
    <artifactId>caffeine</artifactId>
</dependency>
```

```bash
docker run -d --name bookstore-redis -p 6379:6379 redis:7
```

```yaml
spring:
  data:
    redis:
      host: ${REDIS_HOST:localhost}
      port: 6379
      timeout: 2s
  cache:
    type: redis
    cache-names: books,bookPages,authors
    redis:
      time-to-live: 10m           # TTL mặc định
      cache-null-values: false
      key-prefix: "bookstore::"
      use-key-prefix: true
```

## 📚 Lý thuyết

### Tại sao cần cache?

```
              không cache                            có cache
Client ─► API ─► DB  (5–50 ms/truy vấn)     Client ─► API ─► Redis (≈ 0.5–1 ms)
                                                         └─ miss ─► DB ─► ghi vào Redis
```

- Giảm độ trễ, giảm tải DB, tăng throughput.
- Phù hợp dữ liệu **đọc nhiều – ghi ít**, chấp nhận **cũ trong thời gian ngắn**: chi tiết sách, danh mục, cấu hình.
- **Không** phù hợp: tồn kho realtime khi thanh toán, số dư tài khoản, dữ liệu mỗi request một khác.

> "There are only two hard things in Computer Science: cache invalidation and naming things." — Phil Karlton

### 1. Spring Cache (@Cacheable/@CachePut/@CacheEvict)

**Là gì?** Một **abstraction** (`CacheManager`, `Cache`) cho phép thêm cache bằng annotation, đổi provider (ConcurrentMap, Caffeine, Redis...) mà không sửa code nghiệp vụ. Hoạt động qua **AOP proxy** (Bài 1) → có cùng bẫy self-invocation.

Bật cache:

```java
@Configuration
@EnableCaching
public class CacheConfig {}
```

| Annotation | Hành vi | Dùng cho |
|------------|---------|----------|
| `@Cacheable` | Có trong cache → trả luôn, **không chạy method**; miss → chạy method rồi lưu kết quả | Đọc |
| `@CachePut` | **Luôn chạy method**, rồi ghi kết quả vào cache | Cập nhật |
| `@CacheEvict` | Xóa entry (hoặc `allEntries = true`) | Xóa / cập nhật làm cũ dữ liệu |
| `@Caching` | Gộp nhiều annotation trên một method | Một thao tác ảnh hưởng nhiều cache |
| `@CacheConfig` | Cấu hình chung cấp class (`cacheNames`) | Giảm lặp |

```java
@Service
@CacheConfig(cacheNames = "books")
@Transactional(readOnly = true)
public class BookService {

    private final BookRepository bookRepository;
    private final BookMapper mapper;

    // constructor...

    @Cacheable(key = "#id")                               // key = "bookstore::books::42"
    public BookResponse getById(Long id) {
        return bookRepository.findWithAuthorById(id)
                .map(mapper::toResponse)
                .orElseThrow(() -> new ResourceNotFoundException("Book", id));
        // exception → không có gì được cache
    }

    @Cacheable(cacheNames = "bookPages",
               key = "#keyword + ':' + #page + ':' + #size",
               condition = "#page < 5",                   // chỉ cache 5 trang đầu
               unless = "#result.items().isEmpty()")      // không cache kết quả rỗng
    public BookPage search(String keyword, int page, int size) { ... }

    @Transactional
    @CachePut(key = "#result.id()")                       // cập nhật cache bằng giá trị mới
    @CacheEvict(cacheNames = "bookPages", allEntries = true)
    public BookResponse update(Long id, UpdateBookRequest req) { ... }

    @Transactional
    @Caching(evict = {
            @CacheEvict(key = "#id"),
            @CacheEvict(cacheNames = "bookPages", allEntries = true)
    })
    public void delete(Long id) { bookRepository.deleteById(id); }
}
```

**SpEL dùng trong key/condition:**

| Biểu thức | Ý nghĩa |
|-----------|---------|
| `#id`, `#req.isbn()` | Tham số method (cần biên dịch với `-parameters`, parent đã bật) |
| `#root.methodName`, `#root.args[0]` | Metadata lời gọi |
| `#result` | Kết quả trả về (chỉ trong `unless`, `@CachePut.key`, `@CacheEvict` có `beforeInvocation=false`) |
| `condition` | Đánh giá **trước** khi gọi — false thì bỏ qua cache hoàn toàn |
| `unless` | Đánh giá **sau** khi gọi — true thì không lưu |

**Key mặc định** (`SimpleKeyGenerator`): không tham số → `SimpleKey.EMPTY`; 1 tham số → chính tham số đó; nhiều tham số → `SimpleKey(args...)`. Nên chỉ định `key` tường minh cho dễ đọc và tránh trùng giữa các method dùng chung cache.

**`sync = true`** — chống cache stampede trong một instance: khi nhiều thread cùng miss một key, chỉ một thread gọi method, các thread khác chờ.

```java
@Cacheable(cacheNames = "books", key = "#id", sync = true)
public BookResponse getById(Long id) { ... }
```

> `sync = true` chỉ khóa **trong một JVM**; nhiều instance vẫn có thể cùng nạp. Không dùng chung với `unless`.

⚠️ **Lưu ý quan trọng:**

- Cache **DTO** (`BookResponse` record), **không** cache entity JPA (lazy proxy, detached, không serialize được).
- Không cache `Page<T>`/`PageImpl` của Spring Data vào Redis (deserialize khó/không ổn định) → dùng record riêng `BookPage(List<BookResponse> items, long total)`.
- Self-invocation: `this.getById(id)` trong cùng class **không** dùng cache.
- `@CacheEvict` mặc định chạy **sau** khi method thành công; `beforeInvocation = true` để xóa kể cả khi method lỗi.
- Với `@Transactional` + `@CacheEvict`: nếu evict trước khi commit, request khác có thể đọc dữ liệu cũ từ DB và nạp lại cache cũ. Có thể bọc `CacheManager` bằng `TransactionAwareCacheManagerProxy` để thao tác put/evict chỉ thực hiện **sau commit**.

### 2. Redis

**Là gì?** Redis là in-memory data store (key-value) hỗ trợ nhiều cấu trúc (String, Hash, List, Set, Sorted Set, Stream), TTL theo key, pub/sub, Lua script. Rất phổ biến làm cache phân tán, session store, rate limiter (Bài 9), distributed lock.

**Local cache vs Distributed cache:**

| | Local (ConcurrentMap, Caffeine) | Distributed (Redis) |
|--|-------------------------------|---------------------|
| Tốc độ | Nhanh nhất (cùng heap, không mạng) | ~1 ms (mạng + serialize) |
| Nhất quán giữa instance | ❌ mỗi instance một bản | ✅ dùng chung |
| Dung lượng | Giới hạn bởi heap | Lớn, tách khỏi app |
| Sống sót khi restart app | ❌ | ✅ |
| Phù hợp | Dữ liệu nhỏ, gần như bất biến (danh mục, cấu hình) | Đa instance, dữ liệu dùng chung |

Có thể kết hợp **2 tầng** (L1 Caffeine + L2 Redis), nhưng phải xử lý invalidation L1 giữa các instance (ví dụ Redis pub/sub).

**Cấu hình serializer JSON** — mặc định Spring dùng `JdkSerializationRedisSerializer` (yêu cầu `Serializable`, dữ liệu nhị phân khó đọc, phụ thuộc phiên bản class). Nên chuyển sang JSON:

```java
@Configuration
@EnableCaching
public class RedisCacheConfig {

    @Bean
    RedisCacheConfiguration defaultCacheConfig(ObjectMapper objectMapper) {
        return RedisCacheConfiguration.defaultCacheConfig()
                .entryTtl(Duration.ofMinutes(10))
                .disableCachingNullValues()
                .computePrefixWith(cacheName -> "bookstore::" + cacheName + "::")
                .serializeKeysWith(RedisSerializationContext.SerializationPair
                        .fromSerializer(new StringRedisSerializer()))
                .serializeValuesWith(RedisSerializationContext.SerializationPair
                        .fromSerializer(new GenericJackson2JsonRedisSerializer()));
    }

    // TTL và serializer riêng cho từng cache
    @Bean
    RedisCacheManagerBuilderCustomizer perCacheConfig(RedisCacheConfiguration base, ObjectMapper om) {
        return builder -> builder
                .withCacheConfiguration("books", base
                        .entryTtl(Duration.ofMinutes(30))
                        .serializeValuesWith(RedisSerializationContext.SerializationPair
                                .fromSerializer(new Jackson2JsonRedisSerializer<>(om, BookResponse.class))))
                .withCacheConfiguration("bookPages", base.entryTtl(Duration.ofMinutes(2)))
                .withCacheConfiguration("authors", base.entryTtl(Duration.ofHours(6)));
    }
}
```

> Khi bạn tự khai báo bean `RedisCacheConfiguration`, Boot dùng nó thay cho `spring.cache.redis.*`. `GenericJackson2JsonRedisSerializer` lưu kèm thông tin kiểu (`@class`) để deserialize đa hình; `Jackson2JsonRedisSerializer<>(om, Type.class)` gọn hơn, an toàn hơn nhưng cố định một kiểu cho mỗi cache.

**Kiểm tra trong Redis:**

```bash
docker exec -it bookstore-redis redis-cli
> KEYS bookstore::books::*        # chỉ dùng ở dev; production dùng SCAN
> GET "bookstore::books::42"
> TTL "bookstore::books::42"
```

**Dùng Redis trực tiếp** khi cần cấu trúc phức tạp hơn key-value đơn giản:

```java
@Service
public class BestSellerService {
    private final StringRedisTemplate redis;
    public BestSellerService(StringRedisTemplate redis) { this.redis = redis; }

    public void recordSale(long bookId, int qty) {
        redis.opsForZSet().incrementScore("bookstore::bestsellers", String.valueOf(bookId), qty);
    }

    public Set<String> top10() {
        return redis.opsForZSet().reverseRange("bookstore::bestsellers", 0, 9);
    }
}
```

**Khi Redis chết**: mặc định exception từ cache làm request lỗi. Nên cấu hình `CacheErrorHandler` để log và **fallback về DB**:

```java
@Configuration
public class CacheErrorConfig implements CachingConfigurer {
    private static final Logger log = LoggerFactory.getLogger(CacheErrorConfig.class);

    @Override
    public CacheErrorHandler errorHandler() {
        return new SimpleCacheErrorHandler() {
            @Override
            public void handleCacheGetError(RuntimeException ex, Cache cache, Object key) {
                log.warn("Cache GET failed for {}::{} → fallback DB", cache.getName(), key, ex);
            }
            @Override
            public void handleCachePutError(RuntimeException ex, Cache cache, Object key, Object value) {
                log.warn("Cache PUT failed for {}::{}", cache.getName(), key, ex);
            }
        };
    }
}
```

> ⚠️ Không nuốt lỗi `evict`: nếu evict thất bại mà bỏ qua, cache giữ dữ liệu cũ tới khi hết TTL — ít nhất phải log/alert, và TTL đóng vai trò lưới an toàn.

### 3. TTL & Eviction

**TTL (Time To Live)**: thời gian sống của entry. **Eviction**: loại bỏ entry khi bộ nhớ đầy.

**Chọn TTL theo dữ liệu:**

| Dữ liệu | Mức độ thay đổi | TTL gợi ý | Invalidation |
|---------|-----------------|-----------|--------------|
| Danh mục, cấu hình | Rất hiếm | Giờ – ngày | Evict khi admin sửa |
| Chi tiết sách | Thỉnh thoảng | 10–60 phút | `@CachePut`/`@CacheEvict` khi sửa |
| Kết quả tìm kiếm/phân trang | Thường xuyên | 1–5 phút | Chủ yếu dựa TTL |
| Tồn kho, giá flash sale | Liên tục | Không cache, hoặc vài giây | — |

> Luôn đặt TTL kể cả khi có evict chủ động: TTL là **lưới an toàn** khi evict thất bại hoặc có bug.

**TTL jitter** — tránh **cache avalanche** (nhiều key hết hạn cùng lúc → DB bị dồn tải): cộng ngẫu nhiên vài % vào TTL. Spring Data Redis 3.2+ hỗ trợ TTL động qua `RedisCacheWriter.TtlFunction`:

```java
RedisCacheConfiguration.defaultCacheConfig()
        .entryTtl((key, value) -> Duration.ofMinutes(10)
                .plusSeconds(ThreadLocalRandom.current().nextInt(0, 120)));
```

**Chính sách eviction của Redis** (`maxmemory-policy` trong `redis.conf`):

| Policy | Hành vi | Khi nào |
|--------|---------|---------|
| `noeviction` (mặc định) | Đầy bộ nhớ → lệnh ghi bị lỗi | Redis làm datastore chính |
| `allkeys-lru` ✅ | Xóa key ít được dùng gần đây nhất (trong mọi key) | Cache thuần |
| `allkeys-lfu` | Xóa key ít được dùng thường xuyên nhất | Có tập key "hot" rõ ràng |
| `volatile-lru` / `volatile-lfu` | LRU/LFU chỉ trong các key có TTL | Redis vừa cache vừa lưu dữ liệu bền |
| `volatile-ttl` | Xóa key có TTL gần hết nhất | Ít dùng |
| `allkeys-random` / `volatile-random` | Ngẫu nhiên | Truy cập phân bố đều |

```
maxmemory 512mb
maxmemory-policy allkeys-lru
```

**Caffeine (local)** — eviction theo kích thước/thời gian (thuật toán W-TinyLFU):

```yaml
spring:
  cache:
    type: caffeine
    caffeine:
      spec: maximumSize=10000,expireAfterWrite=5m,recordStats
```

| Thuật ngữ | Ý nghĩa |
|-----------|---------|
| `expireAfterWrite` | Hết hạn sau N thời gian kể từ khi ghi (≈ TTL) |
| `expireAfterAccess` | Hết hạn nếu không được truy cập trong N thời gian (idle) |
| `maximumSize` | Giới hạn số entry, vượt thì evict |
| `refreshAfterWrite` | Làm mới bất đồng bộ (cần `CacheLoader`) |

**Đo lường**: theo dõi **hit ratio** (hits / (hits + misses)). Với Actuator + Micrometer, metric `cache.gets{result=hit|miss}` có sẵn cho các cache đã biết khi khởi động (Redis cần bật `spring.cache.redis.enable-statistics=true`). Hit ratio thấp → TTL quá ngắn, key quá chi tiết, hoặc dữ liệu không đáng cache.

### 4. Cache-Aside

**Là gì?** (còn gọi *lazy loading*) — **ứng dụng** tự quản lý cache:

```
ĐỌC                                          GHI
1. GET cache[key]                            1. UPDATE DB
2. Hit  → trả về                             2. DELETE cache[key]   (không SET giá trị mới)
3. Miss → đọc DB → SET cache[key] (TTL)
          → trả về
```

`@Cacheable` + `@CacheEvict` chính là Cache-Aside. Tự hiện thực bằng `RedisTemplate` khi cần kiểm soát chi tiết:

```java
@Service
public class AuthorCacheAside {
    private static final Duration TTL = Duration.ofHours(6);
    private static final String NULL_MARKER = "__NULL__";

    private final RedisTemplate<String, Object> redis;   // cấu hình GenericJackson2JsonRedisSerializer cho value
    private final AuthorRepository repo;
    private final AuthorMapper mapper;

    // constructor...

    public Optional<AuthorResponse> get(Long id) {
        String key = "bookstore::author::" + id;
        Object cached = redis.opsForValue().get(key);
        if (NULL_MARKER.equals(cached)) return Optional.empty();          // chống cache penetration
        if (cached instanceof AuthorResponse a) return Optional.of(a);

        Optional<AuthorResponse> fromDb = repo.findById(id).map(mapper::toResponse);
        redis.opsForValue().set(key,
                fromDb.<Object>map(a -> a).orElse(NULL_MARKER),
                fromDb.isPresent() ? TTL : Duration.ofMinutes(1));       // null marker TTL ngắn
        return fromDb;
    }

    @Transactional
    public AuthorResponse update(Long id, UpdateAuthorRequest req) {
        Author a = repo.findById(id).orElseThrow(() -> new ResourceNotFoundException("Author", id));
        a.rename(req.name());
        AuthorResponse result = mapper.toResponse(a);
        // Xóa cache SAU khi commit thành công
        TransactionSynchronizationManager.registerSynchronization(new TransactionSynchronization() {
            @Override public void afterCommit() { redis.delete("bookstore::author::" + id); }
        });
        return result;
    }
}
```

**Vì sao DELETE thay vì SET khi ghi?**

```
Hai request ghi đồng thời với SET:
  A: UPDATE DB = v1 ─────────────────────── SET cache = v1
  B:        UPDATE DB = v2 ── SET cache = v2
  → DB = v2 nhưng cache = v1  ✖ (lệch vĩnh viễn tới khi hết TTL)
```

Xóa (invalidate) an toàn hơn: lần đọc sau tự nạp giá trị mới nhất. Vẫn còn một khe hở nhỏ (đọc cũ từ DB rồi ghi đè cache sau khi bị xóa) — có thể giảm bằng **delayed double delete** hoặc chấp nhận vì có TTL.

**So sánh các caching pattern:**

| Pattern | Ai ghi cache? | Ưu | Nhược |
|---------|--------------|----|-------|
| **Cache-Aside** ✅ | Ứng dụng (khi miss) | Đơn giản, chỉ cache dữ liệu được đọc, cache chết vẫn chạy | Miss đầu tiên chậm; có thể lệch tạm thời |
| Read-Through | Cache provider tự nạp từ DB | Code gọn | Cần provider hỗ trợ loader |
| Write-Through | Ghi cache và DB đồng bộ | Cache luôn mới | Ghi chậm hơn, cache cả dữ liệu không ai đọc |
| Write-Behind (Write-Back) | Ghi cache trước, DB sau (async) | Ghi rất nhanh | Có thể mất dữ liệu khi cache chết |
| Refresh-Ahead | Làm mới trước khi hết hạn | Tránh miss với key hot | Phức tạp, có thể làm mới thừa |

**Ba sự cố kinh điển:**

| Sự cố | Mô tả | Giải pháp |
|-------|-------|-----------|
| **Cache penetration** | Truy vấn key **không tồn tại** liên tục → luôn miss → DB | Cache null marker TTL ngắn, Bloom filter, validate input |
| **Cache breakdown / stampede** | Một key **hot** hết hạn → hàng nghìn request cùng đập DB | `sync = true`, distributed lock (`SET key val NX PX`), refresh-ahead, key hot không hết hạn |
| **Cache avalanche** | **Nhiều** key hết hạn cùng lúc hoặc Redis chết | TTL jitter, Redis HA (Sentinel/Cluster), circuit breaker, `CacheErrorHandler` fallback |

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Khắc phục |
|-----|-----------|
| Quên `@EnableCaching` → annotation không có tác dụng | Thêm vào class `@Configuration` |
| Self-invocation, method `private` | Gọi qua bean khác, method `public` |
| Cache entity JPA | Cache DTO/record |
| `SerializationException` khi đọc lại | Dùng JSON serializer; khi đổi cấu trúc DTO → đổi prefix/version key hoặc xóa cache |
| Không đặt TTL | Dữ liệu cũ mãi mãi, bộ nhớ đầy |
| Key trùng giữa các method dùng chung cache | Chỉ định `key` tường minh, mỗi loại dữ liệu một cache name |
| `allEntries = true` trên cache lớn liên tục | Tốn kém; thiết kế key/TTL ngắn cho cache danh sách |
| Cache dữ liệu theo user mà key không chứa userId | **Lộ dữ liệu người khác** → key phải gồm userId/tenant |
| Dùng `KEYS *` trên production | Chặn Redis → dùng `SCAN` |
| Redis chết làm sập API | `CacheErrorHandler`, timeout ngắn, circuit breaker |

Best practices:

- ✅ Đo trước khi cache: chỉ cache chỗ thực sự chậm/đọc nhiều.
- ✅ Luôn có TTL + invalidation chủ động khi ghi; xóa cache **sau commit**.
- ✅ Đặt tên key có cấu trúc, có prefix ứng dụng và version: `bookstore::v1::books::42`.
- ✅ Theo dõi hit ratio, bộ nhớ Redis, số key bị evict.
- ✅ Coi cache là **tối ưu hóa**: hệ thống vẫn phải đúng khi cache trống hoặc không khả dụng.

## 💼 Câu hỏi phỏng vấn

**1. `@Cacheable`, `@CachePut`, `@CacheEvict` khác nhau thế nào?**
<details><summary>Đáp án</summary>

`@Cacheable`: kiểm tra cache trước; hit thì không chạy method; miss thì chạy và lưu kết quả. `@CachePut`: luôn chạy method và ghi kết quả vào cache (cập nhật). `@CacheEvict`: xóa entry hoặc toàn bộ cache (`allEntries`), mặc định sau khi method thành công.
</details>

**2. Vì sao `@Cacheable` đôi khi "không hoạt động"?**
<details><summary>Đáp án</summary>

Thiếu `@EnableCaching`; gọi nội bộ qua `this` (self-invocation bỏ qua proxy); method không public; bean không do Spring quản lý; `condition`/`unless` loại trừ; key khác nhau mỗi lần (ví dụ tham số là object không override `equals/hashCode`).
</details>

**3. `condition` và `unless` khác nhau?**
<details><summary>Đáp án</summary>

`condition` đánh giá trước khi gọi method — nếu false, cache hoàn toàn bị bỏ qua (không đọc, không ghi). `unless` đánh giá sau khi gọi, có thể dùng `#result` — nếu true thì không lưu kết quả vào cache.
</details>

**4. Cache-Aside là gì? Khi cập nhật nên xóa hay ghi đè cache?**
<details><summary>Đáp án</summary>

Ứng dụng đọc cache trước, miss thì đọc DB và nạp cache; khi ghi thì cập nhật DB rồi invalidate cache. Nên **xóa** thay vì ghi đè vì ghi đè đồng thời có thể làm cache giữ giá trị cũ hơn DB; xóa để lần đọc sau nạp giá trị mới nhất. Xóa sau khi transaction commit.
</details>

**5. Phân biệt cache penetration, breakdown (stampede) và avalanche.**
<details><summary>Đáp án</summary>

Penetration: truy vấn key không tồn tại → luôn tới DB (giải: cache null, Bloom filter). Breakdown/stampede: một key hot hết hạn → nhiều request đồng thời nạp lại (giải: lock/`sync=true`, refresh-ahead). Avalanche: nhiều key hết hạn cùng lúc hoặc cache sập (giải: TTL jitter, HA, fallback, circuit breaker).
</details>

**6. Local cache và Redis khác nhau? Khi nào dùng loại nào?**
<details><summary>Đáp án</summary>

Local cache (Caffeine) nhanh nhất, không qua mạng nhưng mỗi instance một bản, mất khi restart, giới hạn bởi heap — hợp dữ liệu nhỏ, ít đổi. Redis dùng chung giữa các instance, dung lượng lớn, có TTL/eviction riêng — hợp hệ thống nhiều instance. Có thể kết hợp 2 tầng.
</details>

**7. Chọn `maxmemory-policy` nào khi dùng Redis làm cache?**
<details><summary>Đáp án</summary>

Thường `allkeys-lru` (hoặc `allkeys-lfu` nếu có tập key hot rõ ràng). Mặc định `noeviction` khiến lệnh ghi lỗi khi đầy bộ nhớ — không phù hợp cho cache. Dùng `volatile-*` khi Redis vừa chứa cache (có TTL) vừa chứa dữ liệu không được xóa.
</details>

**8. Vì sao không nên cache entity JPA hay `Page<T>`?**
<details><summary>Đáp án</summary>

Entity có lazy proxy/collection gắn với persistence context, khi serialize có thể kích hoạt lazy load hoặc lỗi; khi lấy ra là detached và có thể bị vô tình merge. `PageImpl` không có cấu trúc JSON ổn định/constructor cho Jackson. Nên cache DTO/record bất biến.
</details>

## 🏋️ Bài tập

**Cơ bản**
1. Bật `@EnableCaching` với `spring.cache.type=simple`; thêm `@Cacheable("books")` cho `BookService.getById`. Log SQL để chứng minh lần gọi thứ hai không truy vấn DB.
2. Thêm `@CachePut` khi cập nhật và `@CacheEvict` khi xóa sách; viết test kiểm tra dữ liệu mới được trả về sau khi cập nhật.

**Trung bình**
3. Chuyển sang Redis với serializer JSON, TTL riêng: `books` 30 phút, `bookPages` 2 phút, `authors` 6 giờ. Kiểm tra key/TTL bằng `redis-cli`.
4. Cache kết quả tìm kiếm phân trang bằng record `BookPage`; chỉ cache 5 trang đầu (`condition`) và không cache kết quả rỗng (`unless`). Thêm `CacheErrorHandler` và chứng minh API vẫn chạy khi tắt Redis.

**Nâng cao**
5. Tự hiện thực Cache-Aside cho `AuthorService` bằng `RedisTemplate`: null marker chống penetration, TTL jitter, evict sau commit. Viết test Testcontainers Redis.
6. Mô phỏng cache stampede: 200 thread cùng gọi `getById` của một key vừa hết hạn; đếm số query DB với và không có `sync = true`. Mở rộng bằng distributed lock `SET NX PX` để giới hạn chỉ 1 instance nạp lại.
7. Lưu bảng xếp hạng sách bán chạy bằng Redis Sorted Set, cập nhật khi đặt hàng thành công (Bài 6), expose `GET /api/v1/books/bestsellers`.

## 🔗 Tài liệu tham khảo

- [Spring Framework Reference — Cache Abstraction](https://docs.spring.io/spring-framework/reference/integration/cache.html)
- [Spring Boot Reference — Caching](https://docs.spring.io/spring-boot/reference/io/caching.html)
- [Spring Data Redis Reference](https://docs.spring.io/spring-data/redis/reference/)
- [Spring Guides — Caching Data with Spring](https://spring.io/guides/gs/caching/)
- [Redis Docs — Key eviction](https://redis.io/docs/latest/develop/reference/eviction/)
- [Caffeine Wiki](https://github.com/ben-manes/caffeine/wiki)
- [Baeldung — A Guide To Caching in Spring](https://www.baeldung.com/spring-cache-tutorial)
