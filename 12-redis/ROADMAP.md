# 🟥 Redis Roadmap: từ cache tới cấu trúc dữ liệu dùng chung (C# + Java)

**Hiểu mô hình → Chọn đúng cấu trúc → Cache không sai dữ liệu → Thao tác nguyên tử → Vận hành được**

> ⭐ = must-know cho backend developer · 🔵 = biết là đủ · 🔴 = nâng cao / vận hành
>
> Mỗi bài có code **song song C# (.NET 10, StackExchange.Redis) và Java (Java 21, Spring Boot 3 / Spring Data Redis, Lettuce)**.
> Server: **Redis 8.x** chạy bằng Docker. Ví dụ lấy từ miền **bookstore**: trang chi tiết sách, giỏ hàng, bảng xếp hạng, giới hạn request, flash sale.
>
> Nên học sau: [Spring Boot](../02-spring-boot/ROADMAP.md) hoặc [ASP.NET Core](../08-aspnet-core/ROADMAP.md), và [Docker Compose](../03-docker/07-docker-compose.md).

## Repo đã có bài về cache, vì sao cần cả một chuyên đề?

| Bài có sẵn | Đã dạy | Chuyên đề này đi tiếp |
|---|---|---|
| [Spring bài 8: Caching](../02-spring-boot/08-caching.md) | `@Cacheable`, Redis cơ bản, TTL, cache-aside | Vì sao cache vẫn có thể **sai**, và cách sửa |
| [ASP.NET Core bài 9](../08-aspnet-core/09-caching-rate-limit.md) | `IMemoryCache`, `IDistributedCache`, `HybridCache` | Bên dưới các lớp đó; dùng Redis trực tiếp |
| [Spring bài 9: Rate limiter](../02-spring-boot/09-rate-limiter.md) | Các thuật toán, script Lua | Lệnh có sẵn trong Redis mới, bản C#, khi Redis hỏng thì sao |

Đặt `@Cacheable` lên một phương thức mất năm phút. Những câu hỏi khó đến sau:

- Vừa cập nhật giá sách, vì sao khách vẫn thấy giá cũ, **mãi mãi** chứ không chỉ tới khi hết TTL?
- Key hết hạn đúng lúc 2.000 request ập tới. Database chịu được không?
- `SETNX` làm khóa phân tán có an toàn không? Khi nào cần nhiều hơn thế?
- Vì sao một lệnh `KEYS *` của một người làm cả hệ thống đứng 4 giây?
- Redis đầy bộ nhớ thì xóa cái gì? Có xóa luôn giỏ hàng của khách không?
- Redis khởi động lại thì mất gì? Chuyển sang node dự phòng thì mất gì?

## Mỗi bài học theo 3 tầng

1. **Khái niệm & thử tay**: mô hình, sơ đồ, gõ lệnh trong `redis-cli`.
2. **Code C# và Java song song**: lệnh thuần trước, rồi tới framework.
3. **Áp dụng vào bookstore**: sự cố, cách sửa, câu hỏi phỏng vấn, bài tập.

```
Nền tảng     [1] Redis là gì⭐ → [2] Cài đặt & công cụ → [3] Cấu trúc dữ liệu⭐ → [4] Key, TTL & bộ nhớ⭐
                                                                                    ↓
Ứng dụng     [8] Khóa phân tán⭐ ← [7] Đếm & giới hạn tốc độ ← [6] Nguyên tử⭐ ← [5] Cache đúng cách⭐
                ↓
             [9] Pub/Sub & Streams⭐ → [10] Cấu trúc đặc biệt🔵 → [11] Spring Data Redis⭐ → [12] StackExchange.Redis⭐
                                                                                    ↓
Vận hành     [16] Case study🏆 ← [15] Hiệu năng, giám sát & bảo mật🔴 ← [14] Sentinel & Cluster🔴 ← [13] Persistence⭐
```

> 🚀 **Đường tắt cho người cần dùng ngay trong dự án:** 1 → 3 → 4 → 5 → 6 → 11 hoặc 12 → 15.

---

## Phần 1: Nền tảng

| # | Bài | Mức | Nội dung chính |
|---|-----|:---:|---|
| 1 | [Redis là gì, và để làm gì](01-redis-fundamentals.md) | ⭐ | Dữ liệu trong RAM, một luồng thực thi lệnh; vì sao nhanh và khi nào chậm; cache, session, hàng đợi, khóa; khi nào **không** dùng; Redis, Valkey và giấy phép |
| 2 | [Cài đặt & công cụ](02-setup-tools.md) | | Docker Compose, `redis-cli`, Redis Insight, `redis-benchmark`; cấu hình cần đổi ngay; kết nối từ C# và Java |
| 3 | [Cấu trúc dữ liệu cốt lõi](03-data-structures.md) | ⭐ | String, hash, list, set, sorted set; độ phức tạp của từng lệnh; chọn cấu trúc cho giỏ hàng, bảng xếp hạng, thẻ sách |
| 4 | [Key, TTL & bộ nhớ](04-keys-ttl-memory.md) | ⭐ | Đặt tên key, hết hạn hoạt động thế nào, TTL cho từng field; `maxmemory` và chính sách loại bỏ; big key, `SCAN` thay `KEYS`; ước lượng bộ nhớ |

## Phần 2: Ứng dụng

| # | Bài | Mức | Nội dung chính |
|---|-----|:---:|---|
| 5 | [Cache đúng cách](05-caching-patterns.md) | ⭐ | Cache-aside và cuộc đua làm dữ liệu cũ sống mãi; xóa hay cập nhật; stampede, penetration, avalanche, hot key; cache hai tầng; khi Redis hỏng |
| 6 | [Pipeline, transaction & script](06-pipeline-transaction-lua.md) | ⭐ | Giảm lượt mạng; `MULTI`/`WATCH`; so sánh rồi ghi bằng `SET … IFEQ`; Lua và function; giữ tồn kho flash sale không bán quá |
| 7 | [Đếm & giới hạn tốc độ](07-counters-rate-limiting.md) | | Bộ đếm, cửa sổ cố định, cửa sổ trượt, token bucket; `INCREX`; giới hạn theo người dùng và theo gói; mở hay đóng khi Redis hỏng |
| 8 | [Khóa phân tán](08-distributed-locks.md) | ⭐ | `SET NX PX`, token và mở khóa an toàn, gia hạn; vì sao khóa hết hạn vẫn nguy hiểm, fencing token; Redlock và tranh luận quanh nó; khi nào nên dùng PostgreSQL |
| 9 | [Pub/Sub & Streams](09-pubsub-streams.md) | ⭐ | Pub/Sub mất message khi nào; Streams, consumer group, ack, xử lý lại message kẹt; so sánh với RabbitMQ và Kafka |
| 10 | [Cấu trúc đặc biệt](10-special-structures.md) | 🔵 | HyperLogLog, bitmap, geo, Bloom filter, JSON, tìm kiếm, vector set; mỗi thứ một bài toán bookstore |

## Phần 3: Trong ứng dụng

| # | Bài | Mức | Nội dung chính |
|---|-----|:---:|---|
| 11 | [Spring Data Redis](11-spring-data-redis.md) | ⭐ | Lettuce, `RedisTemplate`, serializer và bẫy của nó, `CacheManager`, script, Spring Session, timeout; kiểm thử với Testcontainers |
| 12 | [ASP.NET Core với StackExchange.Redis](12-dotnet-stackexchange-redis.md) | ⭐ | `ConnectionMultiplexer`, bất đồng bộ và lỗi timeout kinh điển, `HybridCache`, Data Protection, health check; kiểm thử với Testcontainers |

## Phần 4: Vận hành

| # | Bài | Mức | Nội dung chính |
|---|-----|:---:|---|
| 13 | [Persistence & sao lưu](13-persistence-backup.md) | ⭐ | RDB, AOF, kết hợp cả hai; mất bao nhiêu dữ liệu khi sập; `fork` và bộ nhớ; sao lưu và **thử khôi phục**; dữ liệu nào không nên chỉ nằm ở Redis |
| 14 | [Replication, Sentinel & Cluster](14-replication-sentinel-cluster.md) | 🔴 | Sao chép bất đồng bộ và ghi bị mất khi chuyển đổi; `WAIT`; Sentinel; hash slot, hash tag, lỗi nhiều key; chọn mô hình nào |
| 15 | [Hiệu năng, giám sát & bảo mật](15-performance-operations-security.md) | 🔴 | Slowlog, độ trễ, hot key, big key; metric và cảnh báo; ACL, TLS, lệnh nguy hiểm; nâng cấp; runbook |
| 16 | [Case study: flash sale bookstore](16-case-study-bookstore.md) | 🏆 | Ghép tất cả: trang sách, giỏ hàng, giữ chỗ, giới hạn request, bảng xếp hạng trong một đợt flash sale; sự cố và bài học |

---

## Redis trong C# và Java: bảng tra nhanh

| Việc | C# (StackExchange.Redis) | Java (Spring Data Redis) |
|---|---|---|
| Kết nối | `ConnectionMultiplexer` (một cho cả ứng dụng) | `LettuceConnectionFactory` (Spring Boot tự cấu hình) |
| Đọc/ghi chuỗi | `db.StringGetAsync`, `StringSetAsync` | `opsForValue().get / set` |
| Hash | `HashGetAllAsync`, `HashSetAsync` | `opsForHash()` |
| Sorted set | `SortedSetAddAsync`, `SortedSetRangeByRankWithScoresAsync` | `opsForZSet()` |
| TTL | Tham số `expiry`, `KeyExpireAsync` | `set(k, v, Duration)`, `expire` |
| Pipeline | Gọi nhiều `…Async` rồi `await` cùng lúc; `IBatch` | `executePipelined` |
| Transaction | `CreateTransaction` + `Condition` | `SessionCallback` với `watch`/`multi`/`exec` |
| Script | `ScriptEvaluateAsync` | `RedisScript` + `execute` |
| Cache của framework | `HybridCache`, `IDistributedCache` | `@Cacheable` + `RedisCacheManager` |
| Khóa phân tán | `DistributedLock.Redis`, RedLock.net | Redisson, `RedisLockRegistry` |

## Bài toán bookstore xuyên suốt

```
                          ┌───────────────────────── Redis ─────────────────────────┐
 xem trang sách ─────────▶│ book:{id}               cache, TTL ngắn                 │ mất được
 giỏ hàng ───────────────▶│ cart:{khách}            hash, TTL 30 ngày               │ tiếc nếu mất
 sách bán chạy ──────────▶│ rank:sales:2026-12-23   sorted set                      │ tính lại được
 giới hạn request ───────▶│ rl:{khách}:{phút}       bộ đếm                          │ mất được
 flash sale ─────────────▶│ stock:{sách}            số đếm + script nguyên tử       │ PHẢI đối soát
                          └──────────────────────────────┬──────────────────────────┘
                                                         ▼
                                     PostgreSQL: nguồn sự thật cho mọi thứ không được phép mất
```

Cột bên phải là câu hỏi quan trọng nhất với mỗi key bạn tạo: **nếu nó biến mất ngay bây giờ thì sao?** Mỗi bài thêm một mảnh vào bức tranh này; bài 16 ghép lại trong một đợt flash sale.

## Về phiên bản và giấy phép

- Bài viết theo **Redis 8.x** (8.12 khi viết ROADMAP, tháng 12/2026). Lệnh mới sẽ ghi rõ có từ bản nào, kèm cách làm trên bản cũ hơn.
- Từ Redis 8, bản mã nguồn mở được phát hành theo ba giấy phép để chọn: RSALv2, SSPLv1 hoặc **AGPLv3** ([chi tiết](https://redis.io/legal/licenses/)). **Valkey** là nhánh tách ra từ Redis 7.2, giấy phép BSD, do Linux Foundation bảo trợ; nhiều dịch vụ cloud dùng nó. Các lệnh cốt lõi trong chuyên đề chạy trên cả hai, lệnh từ Redis 7.4 trở đi thì cần kiểm tra lại.

## Tài liệu tham khảo chung

- [Redis documentation](https://redis.io/docs/latest/) · [Danh sách lệnh](https://redis.io/docs/latest/commands/) · [Có gì mới trong từng bản](https://redis.io/docs/latest/develop/whats-new/)
- [Valkey documentation](https://valkey.io/docs/)
- [Spring Data Redis Reference](https://docs.spring.io/spring-data/redis/reference/) · [StackExchange.Redis](https://seredis.dev/) ([GitHub](https://github.com/seredis/StackExchange.Redis))
- Martin Kleppmann: [How to do distributed locking](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)
- Martin Kleppmann: *Designing Data-Intensive Applications* (O'Reilly, 2017)
