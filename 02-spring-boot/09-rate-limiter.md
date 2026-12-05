# Bài 9: Rate Limiter

> Giai đoạn 2: Spring Boot Backend · [← Bài trước](08-caching.md) · [Roadmap](ROADMAP.md) · [Bài sau →](10-async-messaging.md)

> **Project xuyên suốt:** từ bài này đến bài 17 ta tiếp tục phát triển **BookStore API** (package `com.example.bookstore`) gồm các module `Book`, `Order`, `User`. Ở bài này ta bảo vệ các endpoint như `GET /api/books/search`, `POST /api/auth/login`, `POST /api/orders` khỏi việc bị gọi quá nhiều.

## 🎯 Mục tiêu

- Hiểu **rate limiting** là gì, tại sao API production luôn cần nó.
- Nắm các thuật toán: **Token Bucket**, **Fixed Window**, **Sliding Window (log / counter)**.
- Dùng **Bucket4j** để giới hạn request theo IP / user trong một instance.
- Dùng **Resilience4j** (`RateLimiter`, sơ lược `CircuitBreaker`, `Retry`) để bảo vệ chính mình khi gọi service bên ngoài.
- Tự xây **Redis-based limiter** bằng Lua script để chạy đúng khi có nhiều instance.
- Trả về đúng chuẩn HTTP: `429 Too Many Requests`, header `Retry-After`, `X-RateLimit-*`.

## 🧰 Chuẩn bị

- Java 21, Spring Boot 3.x, project BookStore từ các bài trước.
- Redis đang chạy (đã dùng ở [Bài 8](08-caching.md)): `docker run -d --name redis -p 6379:6379 redis:7-alpine`.

```xml
<!-- Bucket4j (bản cho Java 17+) -->
<dependency>
    <groupId>com.bucket4j</groupId>
    <artifactId>bucket4j_jdk17-core</artifactId>
    <version>8.14.0</version>
</dependency>

<!-- Resilience4j cho Spring Boot 3 -->
<dependency>
    <groupId>io.github.resilience4j</groupId>
    <artifactId>resilience4j-spring-boot3</artifactId>
    <version>2.2.0</version>
</dependency>
<!-- Annotation của Resilience4j chạy bằng AOP -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-aop</artifactId>
</dependency>

<!-- Redis -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```

> Version ở trên là version ổn định tại thời điểm viết; hãy kiểm tra Maven Central để lấy bản mới nhất.

## 📚 Lý thuyết

### Rate limiting là gì? Tại sao cần?

**Rate limiting** = giới hạn số request mà một "chủ thể" (IP, user, API key, tenant) được phép gửi trong một khoảng thời gian.

Tại sao cần:

| Lý do | Ví dụ trong BookStore |
|------|------------------------|
| Chống brute-force | `POST /api/auth/login` chỉ cho 5 lần/phút/IP |
| Chống abuse / scraping | `GET /api/books/search` tối đa 60 request/phút/IP |
| Bảo vệ tài nguyên đắt | Xuất báo cáo PDF: 3 lần/giờ/user |
| Công bằng giữa khách hàng | Gói Free 1.000 req/ngày, gói Pro 100.000 req/ngày |
| Bảo vệ dịch vụ bên thứ ba | Gọi API thanh toán tối đa 20 req/s theo hợp đồng |

Có hai hướng khác nhau, rất hay bị nhầm:

- **Server-side (inbound) rate limit**: giới hạn *người khác gọi mình* → Bucket4j, Redis limiter, API Gateway, Nginx `limit_req`.
- **Client-side (outbound) rate limit**: giới hạn *mình gọi người khác* → Resilience4j `RateLimiter`.

### Các thuật toán rate limit

```
Fixed Window (60 req / phút)
 |--- phút 1 ---|--- phút 2 ---|
 [  58 req     ][ 60 req      ]   ← cuối phút 1 + đầu phút 2 có thể dồn ~120 req (burst ở biên)

Sliding Window Log
 luôn nhìn lại đúng 60s gần nhất tính từ "bây giờ" → chính xác, tốn bộ nhớ (lưu từng timestamp)

Token Bucket (capacity = 10, refill 1 token/s)
   ┌──────────┐  ← token được thêm đều đặn
   │ ● ● ● ●  │
   └────┬─────┘
        │ mỗi request lấy 1 token; hết token → 429
 → cho phép burst tối đa = capacity, tốc độ trung bình = refill rate
```

| Thuật toán | Ưu điểm | Nhược điểm | Khi nào dùng |
|-----------|---------|-----------|--------------|
| Fixed Window | Rất đơn giản (1 counter + TTL) | Burst gấp đôi ở biên cửa sổ | Quota thô (req/ngày) |
| Sliding Window Log | Chính xác tuyệt đối | Tốn bộ nhớ O(số request) | Limit nhỏ, cần chính xác (login) |
| Sliding Window Counter | Gần chính xác, tốn ít bộ nhớ | Là xấp xỉ | API public lưu lượng lớn |
| Token Bucket | Cho phép burst có kiểm soát, mượt | Phức tạp hơn một chút | Mặc định tốt cho hầu hết API |
| Leaky Bucket | Đầu ra đều đặn | Không cho burst | Traffic shaping, queue |

### Bucket4j

**Là gì:** thư viện Java cài đặt thuật toán **token bucket**, rất nhanh, lock-free, có thể chạy in-memory hoặc phân tán (Redis, Hazelcast, JDBC...).

**Khi nào dùng:** giới hạn request đi vào API của bạn, theo IP/user/API key.

#### Tạo bucket cơ bản

```java
import io.github.bucket4j.Bucket;
import java.time.Duration;

Bucket bucket = Bucket.builder()
        // tối đa 20 token, nạp lại 20 token mỗi phút (rải đều - greedy)
        .addLimit(limit -> limit.capacity(20).refillGreedy(20, Duration.ofMinutes(1)))
        // có thể thêm limit thứ 2: không quá 5 request trong 1 giây
        .addLimit(limit -> limit.capacity(5).refillIntervally(5, Duration.ofSeconds(1)))
        .build();

if (bucket.tryConsume(1)) {
    // xử lý request
} else {
    // trả 429
}
```

- `refillGreedy`: token được nạp dần đều (20 token/phút ≈ 1 token mỗi 3 giây).
- `refillIntervally`: đợi đủ chu kỳ rồi nạp một lần toàn bộ (giống fixed window).

#### Filter giới hạn theo IP cho BookStore

```java
package com.example.bookstore.ratelimit;

import io.github.bucket4j.Bucket;
import io.github.bucket4j.ConsumptionProbe;
import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.http.HttpStatus;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

import java.io.IOException;
import java.time.Duration;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.TimeUnit;

@Component
public class IpRateLimitFilter extends OncePerRequestFilter {

    // Lưu ý: map này tăng mãi theo số IP → production nên dùng Caffeine có expire
    private final Map<String, Bucket> buckets = new ConcurrentHashMap<>();

    private Bucket newBucket() {
        return Bucket.builder()
                .addLimit(l -> l.capacity(60).refillGreedy(60, Duration.ofMinutes(1)))
                .build();
    }

    @Override
    protected boolean shouldNotFilter(HttpServletRequest request) {
        return !request.getRequestURI().startsWith("/api/books/search");
    }

    @Override
    protected void doFilterInternal(HttpServletRequest req, HttpServletResponse res, FilterChain chain)
            throws ServletException, IOException {
        String ip = req.getRemoteAddr(); // sau reverse proxy: cấu hình server.forward-headers-strategy
        Bucket bucket = buckets.computeIfAbsent(ip, k -> newBucket());

        ConsumptionProbe probe = bucket.tryConsumeAndReturnRemaining(1);
        if (probe.isConsumed()) {
            res.setHeader("X-RateLimit-Remaining", String.valueOf(probe.getRemainingTokens()));
            chain.doFilter(req, res);
        } else {
            long waitSeconds = TimeUnit.NANOSECONDS.toSeconds(probe.getNanosToWaitForRefill()) + 1;
            res.setStatus(HttpStatus.TOO_MANY_REQUESTS.value());
            res.setHeader("Retry-After", String.valueOf(waitSeconds));
            res.setContentType("application/problem+json");
            res.getWriter().write("""
                    {"type":"about:blank","title":"Too Many Requests","status":429,
                     "detail":"Bạn đã gửi quá nhiều request, thử lại sau %d giây"}
                    """.formatted(waitSeconds));
        }
    }
}
```

#### Giới hạn theo gói dịch vụ (plan)

```java
public enum PricingPlan {
    FREE(20), BASIC(100), PRO(1000);

    private final int requestsPerMinute;
    PricingPlan(int rpm) { this.requestsPerMinute = rpm; }

    public Bucket newBucket() {
        return Bucket.builder()
                .addLimit(l -> l.capacity(requestsPerMinute)
                                .refillGreedy(requestsPerMinute, Duration.ofMinutes(1)))
                .build();
    }
}
```

Key của bucket lúc này là API key / userId thay vì IP.

#### Bucket4j phân tán

Bucket trong `ConcurrentHashMap` chỉ đúng với **1 instance**. Khi scale 3 instance, mỗi instance có bucket riêng → limit thực tế ×3. Bucket4j có module phân tán (`bucket4j_jdk17-lettuce`, `bucket4j_jdk17-redis-common`, `bucket4j_jdk17-hazelcast`, `bucket4j_jdk17-postgresql`...) dùng `ProxyManager` để lưu trạng thái bucket trong storage chung. API của ProxyManager thay đổi giữa các bản 8.x, hãy xem mục *Distributed facilities* trong docs Bucket4j cho đúng version bạn dùng. Ở phần cuối bài, ta tự viết limiter trên Redis để hiểu bản chất.

### Resilience4j

**Là gì:** thư viện fault-tolerance nhẹ (kế thừa ý tưởng Netflix Hystrix), gồm các module: `RateLimiter`, `CircuitBreaker`, `Retry`, `Bulkhead`, `TimeLimiter`.

**Khi nào dùng:** khi **BookStore gọi ra ngoài** (payment gateway, shipping API, email provider) và cần: không gọi quá quota, không chờ mãi khi bên kia chết, tự thử lại khi lỗi tạm thời.

#### RateLimiter

```yaml
resilience4j:
  ratelimiter:
    instances:
      paymentApi:
        limit-for-period: 20          # số lời gọi được phép trong mỗi chu kỳ
        limit-refresh-period: 1s      # độ dài chu kỳ
        timeout-duration: 500ms       # thread chờ tối đa để xin "permit"; 0 = fail ngay
```

```java
package com.example.bookstore.payment;

import io.github.resilience4j.ratelimiter.RequestNotPermitted;
import io.github.resilience4j.ratelimiter.annotation.RateLimiter;
import org.springframework.stereotype.Service;
import org.springframework.web.client.RestClient;

@Service
public class PaymentClient {

    private final RestClient restClient;

    public PaymentClient(RestClient.Builder builder) {
        this.restClient = builder.baseUrl("https://payment.example.com").build();
    }

    @RateLimiter(name = "paymentApi", fallbackMethod = "chargeFallback")
    public PaymentResult charge(PaymentRequest request) {
        return restClient.post().uri("/charges")
                .body(request)
                .retrieve()
                .body(PaymentResult.class);
    }

    // Fallback: cùng tham số + thêm 1 tham số exception ở cuối, cùng kiểu trả về
    private PaymentResult chargeFallback(PaymentRequest request, RequestNotPermitted ex) {
        return PaymentResult.pending("Hệ thống thanh toán đang bận, đơn hàng sẽ được xử lý sau");
    }
}
```

Khi hết permit mà không có fallback, Resilience4j ném `RequestNotPermitted` → có thể bắt trong `@RestControllerAdvice` và trả `429` hoặc `503`.

#### CircuitBreaker (sơ lược)

Ngắt mạch khi service bên ngoài lỗi nhiều, tránh "đâm đầu" vào service đang chết và làm cạn thread của mình.

```
            tỉ lệ lỗi >= ngưỡng              hết wait-duration-in-open-state
  CLOSED ──────────────────────▶ OPEN ──────────────────────────────▶ HALF_OPEN
    ▲                             ▲                                      │
    │                             │   các lời gọi thử vẫn lỗi            │
    │                             └──────────────────────────────────────┤
    │         các lời gọi thử thành công                                 │
    └────────────────────────────────────────────────────────────────────┘
```

```yaml
resilience4j:
  circuitbreaker:
    instances:
      paymentApi:
        sliding-window-type: COUNT_BASED
        sliding-window-size: 20
        minimum-number-of-calls: 10
        failure-rate-threshold: 50              # >= 50% lỗi → OPEN
        slow-call-duration-threshold: 2s
        slow-call-rate-threshold: 80
        wait-duration-in-open-state: 30s
        permitted-number-of-calls-in-half-open-state: 3
```

#### Retry (sơ lược)

```yaml
resilience4j:
  retry:
    instances:
      paymentApi:
        max-attempts: 3                 # tính cả lần gọi đầu tiên
        wait-duration: 500ms
        enable-exponential-backoff: true
        exponential-backoff-multiplier: 2
        retry-exceptions:
          - org.springframework.web.client.ResourceAccessException
        ignore-exceptions:
          - org.springframework.web.client.HttpClientErrorException
```

Kết hợp nhiều annotation:

```java
@Retry(name = "paymentApi")
@CircuitBreaker(name = "paymentApi", fallbackMethod = "chargeFallback")
@RateLimiter(name = "paymentApi")
public PaymentResult charge(PaymentRequest request) { ... }

private PaymentResult chargeFallback(PaymentRequest request, Throwable ex) { ... }
```

Thứ tự aspect mặc định của Resilience4j (ngoài → trong):
`Retry ( CircuitBreaker ( RateLimiter ( TimeLimiter ( Bulkhead ( method ) ) ) ) )`.

> Cẩn thận: chỉ retry các thao tác **idempotent** hoặc có idempotency key. Retry một lệnh "trừ tiền" không idempotent có thể trừ tiền 2 lần.

Trạng thái các instance có thể xem qua Actuator: `/actuator/circuitbreakers`, `/actuator/ratelimiters`, `/actuator/retries` (cần expose endpoint, xem [Bài 14](14-logging-monitoring.md)).

### Redis-based limiter

**Tại sao:** khi BookStore chạy nhiều instance sau load balancer, trạng thái limit phải nằm ở **một chỗ chung** → Redis (nhanh, có TTL, thao tác atomic).

**Tại sao dùng Lua script:** chuỗi "đọc → tính → ghi" phải **atomic**. Nếu làm bằng nhiều lệnh rời rạc, hai instance có thể cùng đọc "còn 1 token" và cùng cho qua. Redis chạy Lua script **nguyên khối**, không xen lệnh khác.

```
 Instance A ──┐
 Instance B ──┼──▶  Redis  (EVALSHA script, key = rl:{ip}:{endpoint})
 Instance C ──┘
```

#### 1. Fixed window (INCR + EXPIRE)

```lua
-- fixed_window.lua
-- KEYS[1] = key, ARGV[1] = limit, ARGV[2] = window (giây)
local current = redis.call('INCR', KEYS[1])
if current == 1 then
  redis.call('EXPIRE', KEYS[1], ARGV[2])
end
if current > tonumber(ARGV[1]) then
  return 0
end
return 1
```

#### 2. Sliding window log (Sorted Set)

```lua
-- sliding_window.lua
-- KEYS[1] = key, ARGV[1] = limit, ARGV[2] = window (ms), ARGV[3] = now (ms), ARGV[4] = request id (unique)
local key    = KEYS[1]
local limit  = tonumber(ARGV[1])
local window = tonumber(ARGV[2])
local now    = tonumber(ARGV[3])

redis.call('ZREMRANGEBYSCORE', key, 0, now - window)   -- xoá request cũ ngoài cửa sổ
local count = redis.call('ZCARD', key)
if count >= limit then
  return 0
end
redis.call('ZADD', key, now, ARGV[4])
redis.call('PEXPIRE', key, window)
return 1
```

#### 3. Token bucket (Hash)

```lua
-- token_bucket.lua
-- KEYS[1] = key, ARGV[1] = capacity, ARGV[2] = refill tokens / giây, ARGV[3] = now (ms), ARGV[4] = số token cần
local capacity = tonumber(ARGV[1])
local rate     = tonumber(ARGV[2])
local now      = tonumber(ARGV[3])
local need     = tonumber(ARGV[4])

local data   = redis.call('HMGET', KEYS[1], 'tokens', 'ts')
local tokens = tonumber(data[1])
local ts     = tonumber(data[2])
if tokens == nil then
  tokens = capacity
  ts = now
end

-- nạp token theo thời gian đã trôi qua
local elapsed = math.max(0, now - ts) / 1000
tokens = math.min(capacity, tokens + elapsed * rate)

local allowed = 0
if tokens >= need then
  tokens = tokens - need
  allowed = 1
end

redis.call('HSET', KEYS[1], 'tokens', tokens, 'ts', now)
redis.call('PEXPIRE', KEYS[1], math.ceil(capacity / rate * 1000))
return allowed
```

> Thời gian `now` truyền từ app: các instance cần đồng bộ giờ (NTP). Cách khác là gọi `redis.call('TIME')` trong script để dùng đồng hồ của Redis.

#### Gọi script từ Spring

Đặt file vào `src/main/resources/scripts/`:

```java
package com.example.bookstore.ratelimit;

import org.springframework.core.io.ClassPathResource;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.data.redis.core.script.DefaultRedisScript;
import org.springframework.data.redis.core.script.RedisScript;
import org.springframework.stereotype.Component;

import java.util.List;

@Component
public class RedisRateLimiter {

    private final StringRedisTemplate redis;
    private final RedisScript<Long> tokenBucket;

    public RedisRateLimiter(StringRedisTemplate redis) {
        this.redis = redis;
        DefaultRedisScript<Long> script = new DefaultRedisScript<>();
        script.setLocation(new ClassPathResource("scripts/token_bucket.lua"));
        script.setResultType(Long.class);
        this.tokenBucket = script;
    }

    public boolean tryAcquire(String key, int capacity, double refillPerSecond) {
        Long result = redis.execute(
                tokenBucket,
                List.of("rl:tb:" + key),
                String.valueOf(capacity),
                String.valueOf(refillPerSecond),
                String.valueOf(System.currentTimeMillis()),
                "1");
        return result != null && result == 1L;
    }
}
```

Spring Data Redis tự dùng `EVALSHA` (cache SHA1 của script) và fallback sang `EVAL` khi Redis chưa có script.

#### Annotation tự định nghĩa (tuỳ chọn)

```java
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface RateLimited {
    int capacity();
    double refillPerSecond();
    String key() default "ip";   // "ip" | "user"
}
```

```java
@RestController
@RequestMapping("/api/auth")
class AuthController {
    @PostMapping("/login")
    @RateLimited(capacity = 5, refillPerSecond = 5.0 / 60)  // ~5 lần / phút
    public TokenResponse login(@RequestBody @Valid LoginRequest req) { ... }
}
```

Một `HandlerInterceptor` (hoặc Aspect) đọc annotation, ghép key (`ip` hoặc `userId` + tên method) và gọi `RedisRateLimiter.tryAcquire`, nếu `false` thì ném exception được map sang `429` trong `@RestControllerAdvice` (xem [Bài 5](05-exception-handling.md)).

#### Fail-open hay fail-closed?

Nếu Redis chết: **fail-open** (cho qua hết) giữ hệ thống chạy nhưng mất bảo vệ; **fail-closed** (chặn hết) an toàn nhưng gây sập dịch vụ. Thường chọn fail-open cho API đọc dữ liệu, fail-closed cho endpoint nhạy cảm như login/OTP.

### So sánh tổng quan

| Tiêu chí | Bucket4j (local) | Resilience4j RateLimiter | Redis + Lua | Gateway / Nginx |
|---------|------------------|--------------------------|-------------|-----------------|
| Hướng | Inbound | Chủ yếu outbound | Inbound | Inbound |
| Nhiều instance | Không (cần module phân tán) | Không | Có | Có |
| Độ phức tạp | Thấp | Thấp | Trung bình | Thấp (cấu hình) |
| Linh hoạt theo user/plan | Cao | Thấp | Cao | Trung bình |

## ⚠️ Lỗi thường gặp & Best practices

- **Dùng `ConcurrentHashMap` không giới hạn** cho bucket theo IP → memory leak. Dùng Caffeine `expireAfterAccess`.
- **Lấy sai IP sau reverse proxy**: `getRemoteAddr()` trả IP của Nginx/Load balancer → mọi người chung 1 bucket. Cấu hình `server.forward-headers-strategy: native` hoặc `framework` và chỉ tin header từ proxy tin cậy.
- **Rate limit chỉ ở 1 instance** trong khi deploy nhiều instance → limit thực tế bị nhân lên.
- **Race condition** khi tự viết bằng `GET` rồi `SET` → luôn dùng Lua hoặc lệnh atomic.
- **Quên trả `Retry-After`** → client retry liên tục, làm tình hình tệ hơn.
- **Retry không có backoff + jitter** → "thundering herd" khi service phục hồi.
- **Retry thao tác không idempotent** (tạo đơn, trừ tiền).
- Best practice: áp dụng **nhiều lớp** — Cloudflare/Nginx chặn thô ở edge, app chặn chi tiết theo user/plan.
- Best practice: key rõ ràng `rl:{loại}:{chủ thể}:{endpoint}`, luôn có TTL.
- Best practice: ghi metric số request bị chặn để theo dõi (Micrometer, [Bài 14](14-logging-monitoring.md)).

## 💼 Câu hỏi phỏng vấn

1. Rate limiting khác throttling và circuit breaker thế nào?
<details><summary>Đáp án</summary>

Rate limiting từ chối request vượt quá hạn mức (trả 429). Throttling thường là làm chậm/xếp hàng request thay vì từ chối. Circuit breaker không đếm hạn mức mà theo dõi **tỉ lệ lỗi** của dependency, khi lỗi nhiều thì ngắt mạch để fail-fast.
</details>

2. So sánh Token Bucket và Fixed Window.
<details><summary>Đáp án</summary>

Fixed Window đếm số request trong cửa sổ cố định; đơn giản nhưng có thể bị burst gấp đôi ở biên hai cửa sổ. Token Bucket nạp token theo tốc độ đều, cho burst tối đa bằng capacity, tốc độ trung bình ổn định; mượt hơn và phổ biến hơn cho API.
</details>

3. Vì sao rate limiter dựa trên Redis nên dùng Lua script?
<details><summary>Đáp án</summary>

Logic gồm nhiều bước đọc-tính-ghi. Redis thực thi Lua script atomic (không lệnh nào chen giữa), tránh race condition giữa các instance. Ngoài ra giảm round-trip mạng (1 lần gọi thay vì nhiều lệnh).
</details>

4. Khi app có 5 instance, rate limit 100 req/phút bằng Bucket4j in-memory hoạt động ra sao?
<details><summary>Đáp án</summary>

Mỗi instance có bucket riêng nên giới hạn thực tế có thể lên đến 500 req/phút (tuỳ load balancer). Cần storage chung: Bucket4j ProxyManager với Redis/Hazelcast/JDBC hoặc tự viết limiter Redis, hoặc đẩy rate limit lên API Gateway.
</details>

5. Trạng thái của CircuitBreaker trong Resilience4j?
<details><summary>Đáp án</summary>

CLOSED (bình thường, đo tỉ lệ lỗi), OPEN (từ chối ngay, ném `CallNotPermittedException`, sau `wait-duration-in-open-state` chuyển sang HALF_OPEN), HALF_OPEN (cho một số lời gọi thử; thành công thì về CLOSED, lỗi thì về OPEN). Ngoài ra có DISABLED, FORCED_OPEN, METRICS_ONLY.
</details>

6. Thứ tự áp dụng Retry, CircuitBreaker, RateLimiter trong Resilience4j? Ý nghĩa?
<details><summary>Đáp án</summary>

Mặc định `Retry(CircuitBreaker(RateLimiter(TimeLimiter(Bulkhead(fn)))))`. Retry ở ngoài cùng nên mỗi lần retry đều đi qua circuit breaker; khi circuit OPEN thì retry cũng fail nhanh. Có thể đổi thứ tự bằng thuộc tính `*-aspect-order`.
</details>

7. Nên trả về gì khi request bị rate limit?
<details><summary>Đáp án</summary>

HTTP `429 Too Many Requests`, header `Retry-After` (giây), có thể kèm `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` và body dạng ProblemDetail.
</details>

8. Redis chết thì rate limiter nên xử lý thế nào?
<details><summary>Đáp án</summary>

Quyết định fail-open hoặc fail-closed theo mức nhạy cảm của endpoint. Có thể kết hợp fallback sang limiter local (Bucket4j) tạm thời, bọc lời gọi Redis bằng timeout ngắn và circuit breaker, đồng thời cảnh báo qua monitoring.
</details>

## 🏋️ Bài tập

**Cơ bản**
- Thêm `IpRateLimitFilter` cho `GET /api/books/search`: 30 req/phút/IP. Viết test gọi 31 lần, lần cuối phải nhận `429` và có `Retry-After`.

**Trung bình**
- Thêm cột `plan` (FREE/PRO) cho `User`. Giới hạn `POST /api/orders` theo `userId` và plan (FREE: 10 đơn/giờ, PRO: 100 đơn/giờ) bằng Bucket4j + Caffeine.
- Bọc `PaymentClient` bằng `@Retry` + `@CircuitBreaker` + fallback; dùng WireMock hoặc một controller giả trả lỗi 500 để quan sát circuit chuyển trạng thái qua `/actuator/circuitbreakers`.

**Nâng cao**
- Viết annotation `@RateLimited` + `HandlerInterceptor` dùng Redis Lua (token bucket). Chạy 2 instance BookStore (port 8080, 8081), dùng script `k6` hoặc `ab` bắn request vào cả hai để chứng minh limit được chia sẻ.
- Cài đặt thêm sliding window counter (2 key: cửa sổ hiện tại và cửa sổ trước, tính trọng số) và so sánh với fixed window.

## 🔗 Tài liệu tham khảo

- [Bucket4j – Documentation](https://bucket4j.com/)
- [Bucket4j – GitHub](https://github.com/bucket4j/bucket4j)
- [Resilience4j – Documentation](https://resilience4j.readme.io/docs)
- [Spring Data Redis – Reference](https://docs.spring.io/spring-data/redis/reference/)
- [Redis – Documentation](https://redis.io/docs/latest/)
- [Baeldung – Rate Limiting a Spring API Using Bucket4j](https://www.baeldung.com/spring-bucket4j)
- [MDN – 429 Too Many Requests](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/429)
