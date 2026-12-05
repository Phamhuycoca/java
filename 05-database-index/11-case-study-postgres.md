# Bài 11: Case study — tối ưu bookstore trên PostgreSQL 🏆

> Chuyên đề: Database Index · [← Bài trước](10-index-maintenance.md) · [Roadmap](ROADMAP.md) · [Bài sau → Spring Data JPA](../02-spring-boot/06-spring-data-jpa.md)

> **Bối cảnh:** bookstore vừa lên production được 2 năm: 1 triệu user, 200.000 đầu sách, 5 triệu đơn hàng, ~12 triệu dòng `order_items`. Ngoài khóa chính, **chưa có index nào**. Đội vận hành gửi danh sách 8 màn hình/API bị than phiền chậm. Nhiệm vụ của bạn: dùng mọi thứ đã học trong 10 bài trước để tối ưu từng query **có số đo chứng minh**, viết lại tầng Spring Data JPA cho khớp với index, và đúc kết một checklist để dự án sau không lặp lại sai lầm.

## 🎯 Mục tiêu

- Áp dụng quy trình **đo → đọc plan → giả thuyết → tạo index → đo lại** cho 8 query thực tế.
- Chọn đúng loại index cho từng bài toán: expression, composite, trigram GIN, full-text GIN, keyset, FK/covering, partial, covering/BRIN.
- Lập **bảng kết quả trước/sau** (thời gian, buffers, kích thước index) và cân nhắc chi phí ghi.
- Ánh xạ từng query về **Spring Data JPA** (derived query, `@Query`, projection, `ScrollPosition`) và nhận diện bẫy: `IgnoreCase` sinh `upper()`, N+1, partial index với tham số.
- Có **checklist thiết kế index** cho dự án mới.

## 🧰 Chuẩn bị

1. Container `pg-index` (PostgreSQL 17) và dữ liệu `bookstore`: chạy `seed.sql` ở [Bài 1](01-index-fundamentals.md).
2. Bật `pg_stat_statements` (cần `shared_preload_libraries`, xem [Bài 8](08-execution-plan.md)):

```sql
-- trong psql
ALTER SYSTEM SET shared_preload_libraries = 'pg_stat_statements';
```

```bash
docker restart pg-index
docker exec -it pg-index psql -U postgres -d bookstore
```

```sql
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
CREATE EXTENSION IF NOT EXISTS pg_trgm;
SHOW shared_preload_libraries;    -- phải thấy pg_stat_statements
```

3. **Reset về trạng thái "chưa có index"** — xóa mọi index tự tạo ở các bài trước, giữ index của PK/UNIQUE:

```sql
DO $$
DECLARE r record;
BEGIN
  FOR r IN
    SELECT i.indexrelid::regclass AS idx
    FROM pg_index i
    JOIN pg_class t     ON t.oid = i.indrelid
    JOIN pg_namespace n ON n.oid = t.relnamespace
    WHERE n.nspname = 'public'
      AND t.relname IN ('authors', 'books', 'users', 'orders', 'order_items')
      AND NOT EXISTS (SELECT 1 FROM pg_constraint c WHERE c.conindid = i.indexrelid)
  LOOP
    RAISE NOTICE 'DROP INDEX %', r.idx;
    EXECUTE format('DROP INDEX %s', r.idx);
  END LOOP;
END $$;

ALTER TABLE books DROP COLUMN IF EXISTS tsv;     -- nếu đã làm bài tập ở Bài 7
VACUUM ANALYZE;
SELECT pg_stat_statements_reset();
```

4. **Biến tham số** — lấy giá trị có thật từ dữ liệu seed để query luôn có kết quả. Chạy khối này **mỗi lần mở psql mới** (biến psql mất khi thoát):

```sql
\timing on
SELECT email                    AS email FROM users WHERE id = 424242 \gset
SELECT category                 AS cat   FROM books WHERE category IS NOT NULL GROUP BY category ORDER BY count(*) DESC LIMIT 1 \gset
SELECT lower(substr(title, 2, 5)) AS kw  FROM books WHERE id = 777 \gset
SELECT split_part(title, ' ', 1)  AS word FROM books WHERE id = 777 \gset
SELECT user_id                  AS uid   FROM orders WHERE id = 2500000 \gset
SELECT book_id                  AS bid   FROM order_items WHERE order_id = 2500000 LIMIT 1 \gset
SELECT date_trunc('month', max(created_at))                     AS m_end,
       date_trunc('month', max(created_at)) - interval '1 month' AS m_start
FROM orders \gset
\echo email=:email cat=:cat kw=:kw word=:word uid=:uid bid=:bid m_start=:m_start m_end=:m_end
```

> Trên máy bạn giá trị sẽ khác; nếu `kw` hay `word` ra chuỗi quá ngắn/vô nghĩa (tùy cách `seed.sql` sinh tiêu đề), tự gán: `\set kw 'data'`.

**Quy ước đo trong bài:** mỗi query chạy `EXPLAIN (ANALYZE, BUFFERS)` **3 lần**, ghi lần thứ 3 (cache đã ấm). Ghi `Execution Time` và tổng `shared hit + read` ở **node gốc**. Mọi số liệu plan trong bài là **minh họa** trên một laptop (8 vCPU, SSD, `shared_buffers` mặc định 128MB của image) — số của bạn sẽ khác, nhưng **tỷ lệ** cải thiện tương tự.

## 📚 Lý thuyết

### Tập 6–8 query chậm thực tế của bookstore

| # | Màn hình / API | Bản chất | Tần suất | Than phiền |
|---|----------------|----------|----------|-----------|
| Q1 | Đăng nhập (`POST /auth/login`) | Tìm user theo email, không phân biệt hoa thường | Rất cao | Đăng nhập chờ ~0,1 s, CPU DB cao giờ cao điểm |
| Q2 | Danh mục sách (`GET /books?category=...`) | Lọc theo category, sách mới nhất trước, 20 dòng | Rất cao | Trang chủ chậm |
| Q3 | Ô tìm nhanh (autocomplete) | `ILIKE '%từ khóa%'` trên tiêu đề | Cao | Gõ phím thấy giật |
| Q4 | Tìm kiếm full-text | Tìm theo từ, xếp hạng liên quan | Trung bình | Mất ~1 s |
| Q5 | Lịch sử đơn hàng của tôi | Đơn của 1 user, mới nhất trước, phân trang | Cao | Trang "Đơn hàng" chậm, trang sau càng chậm |
| Q6 | Trang quản lý sách: số lượng đã bán | `order_items` theo `book_id` join `orders` | Trung bình | ~1 s mỗi lần mở |
| Q7 | Dashboard admin: đơn PENDING quá hạn | 3% dữ liệu, lọc thời gian, sắp xếp | Mỗi 30 s (auto refresh) | Tải DB đều đặn |
| Q8 | Báo cáo doanh thu theo ngày trong tháng | Quét khoảng thời gian, tổng hợp | Vài lần/ngày | Báo cáo mất vài giây |

SQL gốc (dạng chạy trong psql với biến ở phần Chuẩn bị):

```sql
-- Q1
SELECT id, email, full_name, status FROM users WHERE lower(email) = lower(:'email');

-- Q2
SELECT id, title, price, published_at FROM books
WHERE category = :'cat' ORDER BY published_at DESC LIMIT 20;

-- Q3
SELECT id, title FROM books WHERE title ILIKE '%' || :'kw' || '%' ORDER BY title LIMIT 10;

-- Q4 (phiên bản gốc, chưa có cột tsv)
SELECT id, title FROM books
WHERE to_tsvector('simple', title) @@ websearch_to_tsquery('simple', :'word')
LIMIT 20;

-- Q5 (trang đầu)
SELECT id, status, total, created_at FROM orders
WHERE user_id = :uid ORDER BY created_at DESC, id DESC LIMIT 20;

-- Q6
SELECT sum(oi.quantity) AS sold, sum(oi.quantity * oi.unit_price) AS revenue
FROM order_items oi JOIN orders o ON o.id = oi.order_id
WHERE oi.book_id = :bid AND o.status IN ('PAID', 'SHIPPED');

-- Q7
SELECT id, user_id, total, created_at FROM orders
WHERE status = 'PENDING' AND created_at < now() - interval '30 minutes'
ORDER BY created_at LIMIT 50;

-- Q8
SELECT date_trunc('day', created_at) AS day, count(*) AS orders, sum(total) AS revenue
FROM orders
WHERE status IN ('PAID', 'SHIPPED')
  AND created_at >= :'m_start'::timestamptz AND created_at < :'m_end'::timestamptz
GROUP BY 1 ORDER BY 1;
```

### Quy trình: đo → đọc plan → giả thuyết → tạo index → đo lại

```
  ┌──────────┐   ┌────────────┐   ┌─────────────┐   ┌──────────────┐   ┌───────────┐
  │ 1. ĐO    │──▶│ 2. ĐỌC PLAN│──▶│ 3. GIẢ      │──▶│ 4. TẠO INDEX │──▶│ 5. ĐO LẠI │
  │ baseline │   │ node đắt?  │   │ THUYẾT      │   │ CONCURRENTLY │   │ so sánh   │
  └──────────┘   │ rows lệch? │   │ index nào,  │   │ + ANALYZE    │   └─────┬─────┘
       ▲         │ Filter bỏ  │   │ vì sao, cột │   └──────────────┘         │
       │         │ bao nhiêu? │   │ nào trước?  │                            │
       │         └────────────┘   └─────────────┘                            │
       └──────────── không đạt / tác dụng phụ (ghi chậm, index to) ◀─────────┘
```

1. **Đo**: `pg_stat_statements` cho biết query nào đáng làm (tổng thời gian × tần suất); `EXPLAIN (ANALYZE, BUFFERS)` cho baseline của từng query.
2. **Đọc plan** ([Bài 8](08-execution-plan.md)): node nào chiếm thời gian? `Rows Removed by Filter` bao nhiêu? Có `Sort` lớn? Ước lượng có lệch?
3. **Giả thuyết**: viết thành câu — "Seq Scan vì không có index trên `lower(email)`; index expression sẽ biến thành Index Scan 1 dòng". Kiểm tra query có sargable không ([Bài 9](09-index-pitfalls.md)) **trước** khi nghĩ đến index.
4. **Tạo index**: production dùng `CREATE INDEX CONCURRENTLY` + `lock_timeout` ([Bài 10](10-index-maintenance.md)); sau đó `ANALYZE` (bắt buộc với expression index để có thống kê cho biểu thức).
5. **Đo lại**: cùng query, cùng tham số, cùng điều kiện cache. Ghi thời gian, buffers, **kích thước index**, và **chi phí ghi** nếu bảng ghi nhiều. Không đạt → quay lại bước 2.

Một thay đổi một lần. Nếu tạo 3 index cùng lúc, bạn sẽ không biết cái nào có tác dụng — và cái nào chỉ là gánh nặng.

### Bảng kết quả trước/sau (thời gian, buffers, kích thước index)

Kết quả **minh họa** sau khi làm Lab (bạn tự điền số của mình vào bảng tương tự ở Bước 10):

| # | Index đã tạo | Plan trước → sau | Thời gian trước → sau | Buffers trước → sau | Kích thước index |
|---|--------------|------------------|----------------------|---------------------|------------------|
| Q1 | `users (lower(email))` | Parallel Seq Scan → Index Scan | 95 ms → 0,05 ms | 13.500 → 4 | ~40 MB |
| Q2 | `books (category, published_at DESC)` | Seq Scan + Sort → Index Scan (không Sort) | 38 ms → 0,08 ms | 4.170 → 23 | ~6 MB |
| Q3 | `books USING gin (title gin_trgm_ops)` | Seq Scan → Bitmap Heap Scan | 140 ms → 3 ms | 4.170 → 180 | ~14 MB |
| Q4 | cột `tsv` (generated) + `gin (tsv)` | Seq Scan (tính `to_tsvector` từng dòng) → Bitmap Heap Scan | 650 ms → 1,5 ms | 4.170 → 60 | ~5 MB (+ cột tsv ~ 12 MB trong heap) |
| Q5 | `orders (user_id, created_at, id)` | Parallel Seq Scan + Sort → Index Scan Backward | 240 ms → 0,05 ms | 40.650 → 8 | ~200 MB |
| Q6 | `order_items (book_id)` | Hash Join + Parallel Seq Scan 12 triệu dòng → Nested Loop | 900 ms → 0,6 ms | 77.000 → 250 | ~85 MB (có deduplication) |
| Q7 | `orders (created_at) WHERE status = 'PENDING'` | Seq Scan + Sort → Index Scan trên partial index | 310 ms → 0,1 ms | 40.650 → 5 | ~3,5 MB |
| Q8 | `orders (created_at) INCLUDE (status, total)` | Parallel Seq Scan → Index Only Scan (Heap Fetches: 0) | 420 ms → 45 ms | 40.650 → 1.900 | ~190 MB |

**Tổng chi phí:** ~540 MB index mới (so với ~1,3 GB dữ liệu bảng). Đo lại chi phí ghi: INSERT một đơn hàng (1 dòng `orders` + 3 dòng `order_items`) tăng từ ~0,25 ms lên ~0,4 ms (minh họa) — chấp nhận được so với lợi ích đọc. Q8 là ứng viên cân nhắc lại: index 190 MB cho báo cáo chạy vài lần/ngày; nếu `orders.created_at` có correlation cao, **BRIN** (~100 KB) cho kết quả đủ tốt (xem Lab Q8).

### Liên hệ với Spring Data JPA: index cho query sinh từ repository, N+1

Index chỉ có tác dụng nếu **SQL mà Hibernate sinh ra** khớp với nó. Luôn bật log SQL ở dev (`org.hibernate.SQL: DEBUG`, xem [Spring Data JPA](../02-spring-boot/06-spring-data-jpa.md)) và chạy `EXPLAIN` trên **chính** câu SQL đó.

**Q1 — bẫy `IgnoreCase` sinh `upper()`:**

```java
public interface UserRepository extends JpaRepository<User, Long> {
    Optional<User> findByEmailIgnoreCase(String email);
    // Hibernate sinh: ... where upper(u1_0.email)=upper(?)
}
```

Index `lower(email)` **không** khớp `upper(email)` → vẫn Seq Scan. Ba lựa chọn:

| Cách | SQL | Index |
|------|-----|-------|
| Chuẩn hóa khi ghi (khuyến nghị): lưu email chữ thường, gọi `findByEmail(email.toLowerCase(Locale.ROOT))` | `where email = ?` | `UNIQUE (email)` thường |
| Giữ `IgnoreCase` | `upper(email) = upper(?)` | `CREATE INDEX ... ON users (upper(email))` |
| `@Query` tự viết | `where lower(u.email) = lower(:email)` | `users (lower(email))` |

**Q2 — derived query có phân trang:**

```java
public interface BookRepository extends JpaRepository<Book, Long> {
    // Slice: không chạy thêm câu COUNT(*) như Page
    Slice<BookSummary> findByCategoryOrderByPublishedAtDesc(String category, Pageable pageable);
}
public record BookSummary(Long id, String title, BigDecimal price, LocalDate publishedAt) {}
```

`Page<T>` sinh thêm `select count(*) from books where category=?` — với index `(category, published_at DESC)` câu count cũng dùng được index, nhưng vẫn phải đếm mọi sách trong category. Dùng `Slice` khi UI không cần tổng số trang.

**Q3, Q4 — tìm kiếm:** `findByTitleContainingIgnoreCase` sinh `upper(title) like upper(?) escape '\'` → cần trigram index trên **biểu thức** `upper(title)`, hoặc viết native query khớp index sẵn có:

```java
@Query(value = """
        select id, title from books
        where title ilike '%' || :kw || '%'
        order by title limit 10
        """, nativeQuery = true)
List<BookTitleView> autocomplete(@Param("kw") String kw);

@Query(value = """
        select b.id, b.title, ts_rank(b.tsv, q) as rank
        from books b, websearch_to_tsquery('simple', :q) q
        where b.tsv @@ q
        order by rank desc limit 20
        """, nativeQuery = true)
List<BookSearchView> search(@Param("q") String q);
```

Cột `tsv` là generated column: map trong entity với `@Column(insertable = false, updatable = false)` hoặc **không map** (chỉ dùng trong native query).

**Q5 — keyset pagination với `ScrollPosition` (Spring Data 3.1+):**

```java
Window<OrderSummary> findFirst20ByUserIdOrderByCreatedAtDescIdDesc(Long userId, ScrollPosition position);

// gọi: trang đầu ScrollPosition.keyset(); trang sau window.positionAt(window.size() - 1)
```

Spring Data sinh điều kiện keyset dạng mở rộng `created_at < ? or (created_at = ? and id < ?)` thay vì row comparison. Với `user_id = ?` đứng trước, index `(user_id, created_at, id)` vẫn cho plan tốt vì mỗi user chỉ có vài chục đơn; với danh sách toàn cục lớn hãy kiểm tra plan, nếu cần viết native query dạng `(created_at, id) < (?, ?)`.

**N+1 trên Q5:** màn hình lịch sử hiển thị từng đơn kèm các sách:

```
select ... from orders where user_id=? order by created_at desc, id desc fetch first 20 rows only   ← 1
select ... from order_items where order_id=?                                                         ← ×20
select ... from books where id=?                                                                     ← ×(số sách)
```

Mỗi câu con đều dùng index (PK `order_items (order_id, book_id)`, `books_pkey`) nên **từng câu nhanh** — index không chữa được N+1; vấn đề là **số round-trip**. `pg_stat_statements` lộ ra ngay: `select ... from order_items where order_id = $1` có `calls` gấp 20 lần API. Sửa bằng `@EntityGraph(attributePaths = {"items", "items.book"})` cho truy vấn theo id, hoặc `hibernate.default_batch_fetch_size` → `where order_id in (?, ?, ...)` vẫn dùng PK index. Ngược lại, N+1 **khuếch đại** index thiếu: lazy-load `author.getBooks()` cho 20 tác giả = 20 lần `select ... from books where author_id=?` — không có index `books(author_id)` là 20 lần Seq Scan 200.000 dòng.

**Q6 — projection, tránh tải entity:**

```java
public interface BookSales { Long getSold(); BigDecimal getRevenue(); }

@Query("""
       select sum(oi.quantity) as sold, sum(oi.quantity * oi.unitPrice) as revenue
       from OrderItem oi join oi.order o
       where oi.book.id = :bookId and o.status in :statuses
       """)
BookSales salesOf(@Param("bookId") Long bookId, @Param("statuses") Collection<OrderStatus> statuses);
```

**Q7 — partial index và tham số:**

```java
// Derived query: status là THAM SỐ ($1)
List<Order> findTop50ByStatusAndCreatedAtBeforeOrderByCreatedAtAsc(OrderStatus status, Instant before);
```

Partial index `WHERE status = 'PENDING'` chỉ dùng được khi planner **chứng minh** được điều kiện của query kéo theo điều kiện index. Với custom plan (biết `$1 = 'PENDING'`) thì được; nếu PG chuyển sang **generic plan** sau 5 lần thực thi, `status = $1` không chứng minh được gì → không dùng partial index. Thường PG sẽ giữ custom plan vì generic đắt hơn nhiều, nhưng để chắc chắn hãy để hằng số ngay trong câu SQL:

```java
@Query("""
       select o from Order o
       where o.status = com.example.bookstore.order.OrderStatus.PENDING
         and o.createdAt < :before
       order by o.createdAt
       """)
List<Order> findStalePending(@Param("before") Instant before, Limit limit);   // Limit: Spring Data 3.2+
```

(`@Enumerated(EnumType.STRING)` để cột lưu `'PENDING'` khớp predicate của index; với `ORDINAL` cột là số và predicate phải là `status = 0`.)

**Kiểu tham số:** dùng `Long` cho `bigint`, `Instant`/`OffsetDateTime` cho `timestamptz`; tránh `BigDecimal` cho khóa (sinh `numeric` → ép kiểu cột, mất index — [Bài 9](09-index-pitfalls.md)).

**Index thuộc về migration, không thuộc về entity:** `@Table(indexes = @Index(...))` chỉ có tác dụng khi Hibernate sinh schema (`ddl-auto`), không hỗ trợ `CONCURRENTLY`, partial, expression, GIN. Quản lý index bằng Flyway/Liquibase:

```sql
-- V12__bookstore_indexes.sql  (chạy NGOÀI transaction: Flyway cần cấu hình script
-- executeInTransaction=false, ví dụ file V12__bookstore_indexes.sql.conf — kiểm tra tài liệu phiên bản Flyway)
SET lock_timeout = '5s';
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_orders_user_created_id ON orders (user_id, created_at, id);
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_order_items_book       ON order_items (book_id);
```

Phát hiện query chậm từ phía ứng dụng: `pg_stat_statements` là nguồn tin cậy nhất; Hibernate 6 cũng có thiết lập log query chậm (`hibernate.log_slow_query`, đơn vị ms — kiểm tra theo phiên bản Hibernate).

### Checklist thiết kế index cho dự án mới

**Khi thiết kế schema**
- [ ] Khóa chính `bigint GENERATED ... AS IDENTITY` (hoặc UUIDv7 nếu cần sinh phân tán) — tránh UUIDv4 ngẫu nhiên làm PK trên bảng lớn ([Bài 3](03-clustered-nonclustered.md)).
- [ ] Mọi ràng buộc nghiệp vụ "duy nhất" là `UNIQUE` constraint (email, isbn) — vừa đúng dữ liệu vừa có index.
- [ ] Index cho **mọi FK** của bảng con lớn, trừ khi FK đã là cột đầu của PK/composite ([Bài 10](10-index-maintenance.md)).
- [ ] Kiểu dữ liệu khóa ngoại trùng kiểu khóa chính; `timestamptz` cho thời điểm.
- [ ] Dữ liệu chuẩn hóa khi ghi (email chữ thường) thay vì `lower()` khi đọc.

**Khi viết query / repository**
- [ ] Mỗi màn hình/API quan trọng có danh sách query kèm `EXPLAIN (ANALYZE, BUFFERS)` trên dữ liệu cỡ thật.
- [ ] Điều kiện sargable: cột trần, khoảng thời gian `>= AND <`, không ép kiểu ([Bài 9](09-index-pitfalls.md)).
- [ ] Composite theo quy tắc: cột `=` trước, cột khoảng/`ORDER BY` sau; một index phục vụ cả `WHERE` + `ORDER BY` + `LIMIT` ([Bài 4](04-composite-index.md)).
- [ ] Giá trị hiếm trong cột lệch (PENDING) → partial index, hằng số trong SQL ([Bài 6](06-unique-partial-expression.md)).
- [ ] Tìm chuỗi con → `pg_trgm`; tìm theo từ → full-text; JSONB → GIN `jsonb_path_ops` ([Bài 7](07-special-index-types.md)).
- [ ] Danh sách dài → keyset pagination; `Slice` thay `Page` khi không cần tổng.
- [ ] Kiểm tra N+1 (đếm query trong test), dùng fetch join/`@EntityGraph`/batch fetch.
- [ ] Bảng log/time-series append-only → BRIN hoặc partition theo thời gian.

**Khi triển khai & vận hành**
- [ ] Index tạo qua migration, `CREATE INDEX CONCURRENTLY` + `lock_timeout`, kiểm tra `indisvalid` sau deploy.
- [ ] `pg_stat_statements` bật ở mọi môi trường; `log_min_duration_statement` (+ `auto_explain`) trên production.
- [ ] `ANALYZE` sau mỗi lần nạp dữ liệu lớn; theo dõi autovacuum, transaction mở lâu.
- [ ] Rà soát định kỳ (ví dụ mỗi quý): index không dùng (đủ chu kỳ nghiệp vụ, mọi replica), trùng lặp, thừa tiền tố, bloat.
- [ ] Mỗi index mới đi kèm: query nó phục vụ, số đo trước/sau, kích thước, ảnh hưởng ghi — ghi vào mô tả PR.

## 🧪 Thực hành (Lab)

Với mỗi query: **(1) Đo — (2) Đọc plan — (3) Giả thuyết — (4) Tạo index — (5) Đo lại**. Trên lab, `CREATE INDEX CONCURRENTLY` không bắt buộc nhưng hãy tập thói quen dùng nó.

### Bước 1 — Q1: Đăng nhập theo email

**(1) Đo**

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, email, full_name, status FROM users WHERE lower(email) = lower(:'email');
```

```
Gather  (cost=1000.00..21927.33 rows=5000 width=58) (actual time=48.9..95.3 rows=1 loops=1)
  Workers Planned: 2
  Workers Launched: 2
  Buffers: shared hit=13512
  ->  Parallel Seq Scan on users  (cost=0.00..20427.33 rows=2083 width=58) (actual time=79.0..88.7 rows=0 loops=3)
        Filter: (lower(email) = 'user424242@example.com'::text)
        Rows Removed by Filter: 333333
        Buffers: shared hit=13512
Execution Time: 95.4 ms
```

**(2) Đọc plan:** quét toàn bộ 1 triệu dòng (3 loop × 333.333), trả 1 dòng. Ước lượng `rows=5000` = 0,5% (giá trị mặc định khi planner không có thống kê cho biểu thức `lower(email)`).

**(3) Giả thuyết:** hàm `lower()` bọc cột → index trên `email` (nếu có) cũng vô dụng. Expression index trên `lower(email)` sẽ cho Index Scan ~1 dòng. Email là duy nhất về nghiệp vụ → dùng UNIQUE nếu dữ liệu cho phép.

**(4) Tạo index**

```sql
-- Nếu seed đảm bảo email không trùng (không phân biệt hoa thường), dùng CREATE UNIQUE INDEX
CREATE INDEX CONCURRENTLY idx_users_email_lower ON users (lower(email));
ANALYZE users;
```

**(5) Đo lại**

```
Index Scan using idx_users_email_lower on users  (cost=0.42..8.44 rows=1 width=58) (actual time=0.031..0.032 rows=1 loops=1)
  Index Cond: (lower(email) = 'user424242@example.com'::text)
  Buffers: shared hit=4
Execution Time: 0.05 ms
```

95 ms → 0,05 ms; 13.512 → 4 buffers. Sau `ANALYZE`, ước lượng `rows=1` chính xác.

### Bước 2 — Q2: Danh mục sách mới nhất

**(1) Đo**

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, title, price, published_at FROM books
WHERE category = :'cat' ORDER BY published_at DESC LIMIT 20;
```

```
Limit  (actual time=38.1..38.2 rows=20 loops=1)
  Buffers: shared hit=4170
  ->  Sort  (actual time=38.1..38.1 rows=20 loops=1)
        Sort Key: published_at DESC
        Sort Method: top-N heapsort  Memory: 31kB
        Buffers: shared hit=4170
        ->  Seq Scan on books  (actual time=0.01..34.6 rows=20113 loops=1)
              Filter: (category = 'Fiction'::text)
              Rows Removed by Filter: 179887
              Buffers: shared hit=4170
Execution Time: 38.3 ms
```

**(2) Đọc plan:** đọc toàn bảng, lọc còn ~20.000 dòng, sắp xếp chỉ để lấy 20.

**(3) Giả thuyết:** composite `(category, published_at DESC)`: `=` trước, cột sắp xếp sau → index trả sẵn đúng thứ tự, `Limit` dừng sau 20 dòng, **không còn Sort**.

**(4) Tạo index**

```sql
CREATE INDEX CONCURRENTLY idx_books_category_published ON books (category, published_at DESC);
```

**(5) Đo lại**

```
Limit  (actual time=0.03..0.07 rows=20 loops=1)
  Buffers: shared hit=23
  ->  Index Scan using idx_books_category_published on books  (actual time=0.03..0.06 rows=20 loops=1)
        Index Cond: (category = 'Fiction'::text)
        Buffers: shared hit=23
Execution Time: 0.08 ms
```

> Index `(category, published_at)` (ASC) cũng dùng được nhờ **Index Scan Backward**; `DESC` chỉ quan trọng khi trộn chiều, ví dụ `ORDER BY published_at DESC, title ASC`.

### Bước 3 — Q3: Autocomplete `ILIKE '%kw%'`

**(1) Đo**

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, title FROM books WHERE title ILIKE '%' || :'kw' || '%' ORDER BY title LIMIT 10;
```

```
Limit  (actual time=141.2..141.2 rows=10 loops=1)
  Buffers: shared hit=4170
  ->  Sort  (actual time=141.2..141.2 rows=10 loops=1)
        Sort Key: title
        Sort Method: top-N heapsort  Memory: 26kB
        ->  Seq Scan on books  (actual time=0.4..140.9 rows=212 loops=1)
              Filter: (title ~~* '%ata b%'::text)
              Rows Removed by Filter: 199788
Execution Time: 141.3 ms
```

**(2) Đọc plan:** `~~*` là `ILIKE`; không có tiền tố cố định nên B-Tree không giúp được ([Bài 9](09-index-pitfalls.md)). So khớp không phân biệt hoa thường trên 200.000 chuỗi tốn CPU.

**(3) Giả thuyết:** trigram GIN lọc ứng viên qua posting list của các trigram trong `kw`, chỉ recheck vài trăm dòng.

**(4) Tạo index**

```sql
CREATE INDEX CONCURRENTLY idx_books_title_trgm ON books USING gin (title gin_trgm_ops);
```

**(5) Đo lại**

```
Limit  (actual time=2.9..2.9 rows=10 loops=1)
  Buffers: shared hit=180
  ->  Sort  (actual time=2.9..2.9 rows=10 loops=1)
        Sort Key: title
        Sort Method: top-N heapsort  Memory: 26kB
        ->  Bitmap Heap Scan on books  (actual time=0.9..2.8 rows=212 loops=1)
              Recheck Cond: (title ~~* '%ata b%'::text)
              Rows Removed by Index Recheck: 31
              Heap Blocks: exact=171
              ->  Bitmap Index Scan on idx_books_title_trgm  (actual time=0.8..0.8 rows=243 loops=1)
                    Index Cond: (title ~~* '%ata b%'::text)
Execution Time: 3.0 ms
```

Lưu ý: từ khóa xuất hiện ở rất nhiều sách (ví dụ "the") thì lợi ích giảm; từ khóa < 3 ký tự nên bị chặn ở API.

### Bước 4 — Q4: Full-text search

**(1) Đo** (query gốc tính `to_tsvector` cho từng dòng):

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, title FROM books
WHERE to_tsvector('simple', title) @@ websearch_to_tsquery('simple', :'word')
LIMIT 20;
```

```
Limit  (actual time=2.1..648.0 rows=20 loops=1)
  Buffers: shared hit=4170
  ->  Seq Scan on books  (actual time=2.1..647.9 rows=20 loops=1)
        Filter: (to_tsvector('simple'::regconfig, title) @@ '''data'''::tsquery)
        Rows Removed by Filter: 199950
Execution Time: 648.1 ms
```

**(2) Đọc plan:** chi phí chủ yếu là CPU chạy `to_tsvector` 200.000 lần (buffers nhỏ nhưng thời gian lớn) — ví dụ điển hình cho thấy cần nhìn cả thời gian lẫn buffers.

**(3) Giả thuyết:** lưu sẵn `tsvector` trong **generated column** (tiêu đề trọng số A, category trọng số B), index GIN → chỉ đọc các dòng chứa từ; có thể xếp hạng bằng `ts_rank`.

**(4) Tạo cột + index**

```sql
-- ⚠️ ADD COLUMN ... STORED viết lại toàn bảng và giữ ACCESS EXCLUSIVE lock suốt quá trình.
-- Production: lên kế hoạch maintenance window, hoặc thêm cột thường + backfill theo lô + trigger.
ALTER TABLE books ADD COLUMN tsv tsvector GENERATED ALWAYS AS (
  setweight(to_tsvector('simple', coalesce(title, '')), 'A') ||
  setweight(to_tsvector('simple', coalesce(category, '')), 'B')
) STORED;

CREATE INDEX CONCURRENTLY idx_books_tsv ON books USING gin (tsv);
VACUUM ANALYZE books;
```

**(5) Đo lại** — query mới dùng cột `tsv` và xếp hạng:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, title, ts_rank(tsv, q) AS rank
FROM books, websearch_to_tsquery('simple', :'word') AS q
WHERE tsv @@ q
ORDER BY rank DESC LIMIT 20;
```

```
Limit  (actual time=1.4..1.4 rows=20 loops=1)
  Buffers: shared hit=60
  ->  Sort  (actual time=1.4..1.4 rows=20 loops=1)
        Sort Key: (ts_rank(books.tsv, q.q)) DESC
        Sort Method: top-N heapsort  Memory: 27kB
        ->  Nested Loop  (actual time=0.2..1.3 rows=52 loops=1)
              ->  Function Scan on websearch_to_tsquery q  (actual time=0.01..0.01 rows=1 loops=1)
              ->  Bitmap Heap Scan on books  (actual time=0.1..1.2 rows=52 loops=1)
                    Recheck Cond: (tsv @@ q.q)
                    Heap Blocks: exact=50
                    ->  Bitmap Index Scan on idx_books_tsv  (actual time=0.08..0.08 rows=52 loops=1)
                          Index Cond: (tsv @@ q.q)
Execution Time: 1.5 ms
```

### Bước 5 — Q5: Lịch sử đơn hàng (keyset)

**(1) Đo**

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, status, total, created_at FROM orders
WHERE user_id = :uid ORDER BY created_at DESC, id DESC LIMIT 20;
```

```
Limit  (actual time=236.9..240.5 rows=5 loops=1)
  Buffers: shared hit=2208 read=38442
  ->  Gather Merge  (actual time=236.9..240.5 rows=5 loops=1)
        Workers Planned: 2
        Workers Launched: 2
        ->  Sort  (actual time=231.0..231.0 rows=2 loops=3)
              Sort Key: created_at DESC, id DESC
              Sort Method: quicksort  Memory: 25kB
              ->  Parallel Seq Scan on orders  (actual time=40.3..230.9 rows=2 loops=3)
                    Filter: (user_id = 2318)
                    Rows Removed by Filter: 1666665
Execution Time: 240.6 ms
```

**(2) Đọc plan:** quét 5 triệu đơn cho ~5 đơn của một user; `read=38442` — phần lớn đọc từ ngoài shared_buffers vì bảng (~320MB) lớn hơn 128MB cache.

**(3) Giả thuyết:** `(user_id, created_at, id)`: `=` trên `user_id`, rồi thứ tự `created_at, id` để vừa bỏ Sort vừa phục vụ keyset `(created_at, id) < (?, ?)`. Index này cũng thay thế index FK `orders(user_id)` (leftmost prefix) → giải quyết luôn chi phí DELETE user ([Bài 10](10-index-maintenance.md)).

**(4) Tạo index**

```sql
CREATE INDEX CONCURRENTLY idx_orders_user_created_id ON orders (user_id, created_at, id);
```

**(5) Đo lại** — trang đầu và trang sau:

```
Limit  (actual time=0.03..0.04 rows=5 loops=1)
  Buffers: shared hit=4 read=4
  ->  Index Scan Backward using idx_orders_user_created_id on orders  (actual time=0.03..0.04 rows=5 loops=1)
        Index Cond: (user_id = 2318)
Execution Time: 0.05 ms
```

```sql
SELECT created_at AS c, id AS i FROM orders WHERE user_id = :uid
ORDER BY created_at DESC, id DESC LIMIT 1 \gset
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, status, total, created_at FROM orders
WHERE user_id = :uid AND (created_at, id) < (:'c'::timestamptz, :'i'::bigint)
ORDER BY created_at DESC, id DESC LIMIT 20;
-- Index Cond: ((user_id = ...) AND (ROW(created_at, id) < ROW(...)))
```

### Bước 6 — Q6: Số lượng đã bán của một cuốn sách

**(1) Đo**

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT sum(oi.quantity) AS sold, sum(oi.quantity * oi.unit_price) AS revenue
FROM order_items oi JOIN orders o ON o.id = oi.order_id
WHERE oi.book_id = :bid AND o.status IN ('PAID', 'SHIPPED');
```

```
Finalize Aggregate  (actual time=905.2..910.8 rows=1 loops=1)
  Buffers: shared hit=1650 read=75400
  ->  Gather  (actual time=904.9..910.7 rows=3 loops=1)
        Workers Launched: 2
        ->  Partial Aggregate  (actual time=899.6..899.7 rows=1 loops=3)
              ->  Nested Loop  (actual time=25.4..899.5 rows=16 loops=3)
                    ->  Parallel Seq Scan on order_items oi  (actual time=25.3..898.8 rows=20 loops=3)
                          Filter: (book_id = 13377)
                          Rows Removed by Filter: 3999980
                    ->  Index Scan using orders_pkey on orders o  (actual time=0.02..0.02 rows=1 loops=60)
                          Index Cond: (id = oi.order_id)
                          Filter: (status = ANY ('{PAID,SHIPPED}'::text[]))
Execution Time: 910.9 ms
```

**(2) Đọc plan:** phía `orders` đã tốt (PK). Nút cổ chai: quét 12 triệu `order_items` vì PK `(order_id, book_id)` có `book_id` ở **cột thứ hai** — không phục vụ `WHERE book_id = ?` (leftmost prefix).

**(3) Giả thuyết:** index `order_items (book_id)` (cũng là index cho FK `book_id`). Cân nhắc covering `(book_id) INCLUDE (order_id, quantity, unit_price)` để Index Only Scan — nhưng sẽ to gấp nhiều lần; mỗi sách chỉ ~60 dòng nên heap fetch rẻ → chọn index đơn.

**(4) Tạo index**

```sql
CREATE INDEX CONCURRENTLY idx_order_items_book ON order_items (book_id);
SELECT pg_size_pretty(pg_relation_size('idx_order_items_book'));   -- minh họa ~85 MB nhờ deduplication (PG 13+)
```

**(5) Đo lại**

```
Aggregate  (actual time=0.55..0.55 rows=1 loops=1)
  Buffers: shared hit=190 read=60
  ->  Nested Loop  (actual time=0.03..0.52 rows=48 loops=1)
        ->  Index Scan using idx_order_items_book on order_items oi  (actual time=0.02..0.10 rows=60 loops=1)
              Index Cond: (book_id = 13377)
        ->  Index Scan using orders_pkey on orders o  (actual time=0.006..0.006 rows=1 loops=60)
              Index Cond: (id = oi.order_id)
              Filter: (status = ANY ('{PAID,SHIPPED}'::text[]))
              Rows Removed by Filter: 0
Execution Time: 0.6 ms
```

Đọc `loops=60`: Index Scan trên `orders_pkey` chạy 60 lần, mỗi lần ~0,006 ms → tổng ~0,36 ms. Đây là Nested Loop "khỏe mạnh": outer nhỏ, inner có index.

### Bước 7 — Q7: Dashboard đơn PENDING quá hạn

**(1) Đo**

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, user_id, total, created_at FROM orders
WHERE status = 'PENDING' AND created_at < now() - interval '30 minutes'
ORDER BY created_at LIMIT 50;
```

```
Limit  (actual time=305.8..310.2 rows=50 loops=1)
  Buffers: shared hit=2272 read=38378
  ->  Gather Merge  (actual time=305.8..310.1 rows=50 loops=1)
        Workers Launched: 2
        ->  Sort  (actual time=300.1..300.1 rows=40 loops=3)
              Sort Key: created_at
              Sort Method: top-N heapsort  Memory: 31kB
              ->  Parallel Seq Scan on orders  (actual time=0.2..290.4 rows=50012 loops=3)
                    Filter: ((status = 'PENDING'::text) AND (created_at < (now() - '00:30:00'::interval)))
                    Rows Removed by Filter: 1616655
Execution Time: 310.3 ms
```

**(2) Đọc plan:** ~150.000 đơn PENDING (3%) giữa 5 triệu; quét cả bảng mỗi 30 giây cho mỗi admin đang mở dashboard.

**(3) Giả thuyết:** chỉ 3% dòng liên quan → **partial index** chỉ chứa đơn PENDING, sắp theo `created_at`: nhỏ (~3% kích thước), phục vụ cả lọc thời gian lẫn `ORDER BY ... LIMIT`. Index đầy đủ `(status, created_at)` cũng chạy được nhưng to gấp ~30 lần và tốn chi phí ghi cho 97% đơn không bao giờ được truy vấn theo cách này.

**(4) Tạo index**

```sql
CREATE INDEX CONCURRENTLY idx_orders_pending_created ON orders (created_at) WHERE status = 'PENDING';
```

**(5) Đo lại**

```
Limit  (actual time=0.02..0.08 rows=50 loops=1)
  Buffers: shared hit=5
  ->  Index Scan using idx_orders_pending_created on orders  (actual time=0.02..0.07 rows=50 loops=1)
        Index Cond: (created_at < (now() - '00:30:00'::interval))
Execution Time: 0.1 ms
```

Không còn `Filter: status = ...` — điều kiện đã được "nhúng" trong định nghĩa index. Khi đơn chuyển sang `PAID`, entry tự rời khỏi index (UPDATE `status` không còn là HOT với index này — chấp nhận được).

### Bước 8 — Q8: Báo cáo doanh thu theo ngày

**(1) Đo**

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT date_trunc('day', created_at) AS day, count(*) AS orders, sum(total) AS revenue
FROM orders
WHERE status IN ('PAID', 'SHIPPED')
  AND created_at >= :'m_start'::timestamptz AND created_at < :'m_end'::timestamptz
GROUP BY 1 ORDER BY 1;
```

```
Finalize GroupAggregate  (actual time=412.0..419.6 rows=30 loops=1)
  Group Key: (date_trunc('day'::text, created_at))
  Buffers: shared hit=2310 read=38340
  ->  Gather Merge  (actual time=411.8..419.4 rows=90 loops=1)
        Workers Launched: 2
        ->  Sort ...
              ->  Partial HashAggregate ...
                    ->  Parallel Seq Scan on orders  (actual time=0.3..380.2 rows=53300 loops=3)
                          Filter: ((status = ANY ('{PAID,SHIPPED}'::text[])) AND (created_at >= ...) AND (created_at < ...))
                          Rows Removed by Filter: 1613367
Execution Time: 419.9 ms
```

**(2) Đọc plan:** một tháng ~200.000 đơn (4% bảng), nhưng phải quét 100%.

**(3) Giả thuyết — hai phương án:**
- **A. Covering B-Tree** `(created_at) INCLUDE (status, total)` → Index Only Scan, không chạm heap (cần visibility map tốt).
- **B. BRIN** `(created_at)` nếu `orders` được ghi theo thứ tự thời gian (correlation ≈ 1) → index vài trăm KB, đọc đúng các dải page của tháng đó.

```sql
SELECT correlation FROM pg_stats WHERE tablename = 'orders' AND attname = 'created_at';
```

**(4) Tạo index (phương án A)**

```sql
CREATE INDEX CONCURRENTLY idx_orders_created_cover ON orders (created_at) INCLUDE (status, total);
VACUUM orders;     -- cập nhật visibility map để Index Only Scan không phải vào heap
```

**(5) Đo lại**

```
GroupAggregate  (actual time=3.1..44.8 rows=30 loops=1)
  Group Key: (date_trunc('day'::text, created_at))
  Buffers: shared hit=1902
  ->  Index Only Scan using idx_orders_created_cover on orders  (actual time=0.03..33.2 rows=160050 loops=1)
        Index Cond: ((created_at >= ...) AND (created_at < ...))
        Filter: (status = ANY ('{PAID,SHIPPED}'::text[]))
        Rows Removed by Filter: 9950
        Heap Fetches: 0
Execution Time: 45.0 ms
```

Nhờ index sắp theo `created_at`, `date_trunc('day', ...)` cũng ra theo thứ tự → `GroupAggregate` không cần Sort. **Phương án B:** nếu correlation ≈ 1, thử `CREATE INDEX idx_orders_created_brin ON orders USING brin (created_at);`, xóa tạm index A trong một transaction (như Lab [Bài 7](07-special-index-types.md)) và so sánh: thường ~60–120 ms với index ~100 KB. Báo cáo chạy vài lần/ngày → B là đánh đổi hợp lý; nếu cùng index còn phục vụ query OLTP khác theo `created_at` thì chọn A.

### Bước 9 — Kiểm tra chi phí ghi và tổng kích thước

```sql
SELECT relname AS table_name,
       pg_size_pretty(pg_relation_size(relid))  AS table_size,
       pg_size_pretty(pg_indexes_size(relid))   AS indexes_size
FROM pg_stat_user_tables
WHERE relname IN ('users', 'books', 'orders', 'order_items');

SELECT indexrelname, pg_size_pretty(pg_relation_size(indexrelid)) AS size
FROM pg_stat_user_indexes
WHERE relname IN ('users', 'books', 'orders', 'order_items')
ORDER BY pg_relation_size(indexrelid) DESC;

-- Chi phí ghi: một đơn hàng mới (đo trong transaction, rollback)
BEGIN;
EXPLAIN (ANALYZE, BUFFERS, WAL)
INSERT INTO orders (user_id, status, total, created_at) VALUES (:uid, 'PENDING', 199000, now());
ROLLBACK;
-- Muốn so sánh: chạy khối này một lần ngay sau bước reset ở phần Chuẩn bị (chỉ có PK) và ghi lại
-- "WAL: records=... bytes=..."; mỗi index mới thêm WAL record cho mỗi INSERT
```

### Bước 10 — Tổng kết bằng `pg_stat_statements`

Chạy lại cả 8 query (mỗi query vài lần với tham số khác nhau), rồi:

```sql
SELECT left(regexp_replace(query, '\s+', ' ', 'g'), 70) AS query, calls,
       round(mean_exec_time::numeric, 2) AS mean_ms,
       round((shared_blks_hit + shared_blks_read)::numeric / calls, 0) AS blks_per_call
FROM pg_stat_statements
WHERE query ~* '(users|books|orders|order_items)' AND query !~* 'explain|pg_stat'
ORDER BY total_exec_time DESC LIMIT 20;
```

Điền bảng của bạn theo mẫu ở phần Lý thuyết "Bảng kết quả trước/sau". Cuối cùng chạy các query "health check" ở [Bài 10](10-index-maintenance.md): index trùng lặp / thừa tiền tố (`idx_orders_user` cũ nếu còn), FK thiếu index (`books.author_id`?), index invalid.

## ⚠️ Lỗi thường gặp & Best practices

- ❌ Tối ưu query "cảm thấy chậm" thay vì query tốn tổng tài nguyên nhất. ✅ Bắt đầu từ `pg_stat_statements` sắp theo `total_exec_time`.
- ❌ Tạo nhiều index cùng lúc rồi đo một lần. ✅ Mỗi lần một thay đổi, ghi số đo trước/sau.
- ❌ Đo trên bảng vài nghìn dòng ở máy dev. ✅ Dữ liệu cỡ thật, phân bố lệch thật (như seed bookstore).
- ❌ Tạo index khớp SQL viết tay trong psql nhưng **không khớp** SQL Hibernate sinh ra (`upper()` vs `lower()`, tham số thay hằng số). ✅ Lấy SQL từ log Hibernate / `pg_stat_statements` để `EXPLAIN`.
- ❌ Nghĩ index chữa được N+1. ✅ N+1 là vấn đề số round-trip: fetch join, `@EntityGraph`, batch fetch, projection.
- ❌ `ADD COLUMN ... GENERATED STORED`, `CREATE INDEX` (không CONCURRENTLY) giữa giờ cao điểm. ✅ Migration không khóa, `lock_timeout`, giờ thấp điểm cho thao tác rewrite bảng.
- ❌ Covering index "cho chắc" trên bảng 12 triệu dòng → index to hơn cả bảng. ✅ Chỉ INCLUDE khi heap fetch thực sự là nút cổ chai.
- ✅ Ghi lại vào PR: query, plan trước/sau, kích thước index, ảnh hưởng ghi. Đó là tài liệu tốt nhất cho người sau quyết định giữ hay xóa index.

## 💼 Câu hỏi phỏng vấn

1. Bạn được giao "hệ thống chậm, tối ưu database đi". Bạn bắt đầu thế nào?
<details><summary>Đáp án</summary>

Thu thập dữ liệu trước: `pg_stat_statements` (top theo total_exec_time, mean_exec_time, calls), slow query log + `auto_explain`, tình trạng tài nguyên (CPU, I/O, cache hit), autovacuum, khóa. Chọn vài query chiếm phần lớn tải, với mỗi query: `EXPLAIN (ANALYZE, BUFFERS)` → đọc plan → giả thuyết (thiếu index, không sargable, thống kê, N+1 từ ứng dụng) → thay đổi một thứ → đo lại. Ghi nhận cả chi phí (kích thước, ghi).
</details>

2. Vì sao `findByEmailIgnoreCase` có thể không dùng index `lower(email)`?
<details><summary>Đáp án</summary>

Spring Data JPA sinh `upper(email) = upper(?)` cho `IgnoreCase`. Expression index chỉ dùng được khi query chứa **đúng** biểu thức đã index, nên `lower(email)` không khớp. Sửa: index `upper(email)`, hoặc tự viết `@Query` với `lower`, hoặc tốt nhất chuẩn hóa email khi lưu và dùng index/UNIQUE thường.
</details>

3. Khi nào chọn partial index thay vì composite `(status, created_at)` cho dashboard đơn PENDING?
<details><summary>Đáp án</summary>

Khi chỉ một giá trị hiếm được truy vấn (PENDING 3%). Partial index chỉ chứa các dòng đó: nhỏ hơn hàng chục lần, ít chi phí ghi (đơn không PENDING không chạm index), cache tốt. Điều kiện: query phải có predicate khớp (`status = 'PENDING'` dạng hằng số để planner chứng minh được, cẩn thận với generic plan khi status là tham số).
</details>

4. PK của `order_items` là `(order_id, book_id)`. Vì sao query theo `book_id` vẫn chậm và nên làm gì?
<details><summary>Đáp án</summary>

Theo leftmost prefix, B-Tree `(order_id, book_id)` chỉ phục vụ điều kiện có `order_id`. `WHERE book_id = ?` phải quét toàn bảng (PG 17 chưa có skip scan; PG 18 có skip scan nhưng hiệu quả kém khi `order_id` có hàng triệu giá trị). Tạo index `(book_id)` — đồng thời là index cho FK `book_id`.
</details>

5. Index có giải quyết được N+1 không?
<details><summary>Đáp án</summary>

Không. N+1 là vấn đề số lượng câu lệnh/round-trip; từng câu có thể đã dùng index và nhanh. Giải pháp nằm ở tầng ORM: fetch join, `@EntityGraph`, batch fetch (`default_batch_fetch_size`), DTO projection. Tuy vậy thiếu index sẽ nhân N lần độ chậm (N lần Seq Scan), nên vẫn cần index cho khóa ngoại được lazy-load.
</details>

6. Báo cáo doanh thu tháng: chọn covering B-Tree hay BRIN?
<details><summary>Đáp án</summary>

Phụ thuộc correlation của `created_at` với thứ tự vật lý và tần suất. Covering B-Tree cho Index Only Scan nhanh nhất nhưng to (~bằng nửa bảng) và tốn chi phí ghi cho mọi INSERT. BRIN rất nhỏ, ghi gần như miễn phí, đủ nhanh nếu bảng append theo thời gian. Báo cáo vài lần/ngày → BRIN thường là đánh đổi tốt; nếu index còn phục vụ query OLTP thường xuyên theo `created_at` thì B-Tree.
</details>

7. Bạn đo được Q4 (full-text) Seq Scan với buffers nhỏ nhưng thời gian lớn. Điều đó nói lên gì?
<details><summary>Đáp án</summary>

Chi phí là CPU chứ không phải I/O: tính `to_tsvector` cho mọi dòng. Giải pháp là tính trước (generated column/expression index) và dùng GIN để không phải xét mọi dòng. Bài học: luôn nhìn cả thời gian và buffers, không chỉ một chỉ số.
</details>

8. Làm sao đưa các index này lên production an toàn?
<details><summary>Đáp án</summary>

Viết migration (Flyway/Liquibase) chạy ngoài transaction với `CREATE INDEX CONCURRENTLY`, đặt `lock_timeout`, tăng `maintenance_work_mem` cho session, chạy giờ thấp điểm, theo dõi `pg_stat_progress_create_index`, kiểm tra `pg_index.indisvalid` sau khi xong, `ANALYZE` cho expression index. Thay đổi viết lại bảng (generated column stored) cần maintenance window hoặc chiến lược backfill theo lô. So sánh `pg_stat_statements` trước/sau deploy.
</details>

9. Sau khi tạo `orders (user_id, created_at, id)`, index `orders (user_id)` cũ còn cần không?
<details><summary>Đáp án</summary>

Thường không: composite phục vụ mọi điều kiện `user_id = ?`, kể cả kiểm tra FK khi xóa user (leftmost prefix). Xóa `(user_id)` bằng `DROP INDEX CONCURRENTLY` để giảm chi phí ghi và dung lượng, sau khi xác nhận bằng plan.
</details>

## 🏋️ Bài tập

**Cơ bản**
- Hoàn thành Lab và điền bảng trước/sau với số liệu thật của bạn (thời gian, buffers, kích thước index).
- Q2 với `Page<BookSummary>`: viết câu `count(*)` tương ứng, đo nó trước/sau khi có index `(category, published_at DESC)`.

**Trung bình**
- Thêm Q9: "top 10 sách bán chạy trong 7 ngày qua" (join `orders` – `order_items`, lọc `created_at`, `GROUP BY book_id`). Áp dụng đủ 5 bước, cân nhắc tái dùng index đã có.
- Viết repository Spring Data JPA cho Q1–Q8, bật log SQL, chạy `EXPLAIN (ANALYZE, BUFFERS)` trên **SQL Hibernate sinh ra**; chỉ ra những chỗ không khớp index và sửa.
- So sánh phương án A (covering) và B (BRIN) cho Q8 bằng số đo, kèm thời gian INSERT 100.000 đơn mới cho mỗi phương án.

**Nâng cao**
- Viết một test tích hợp (Testcontainers + `postgres:17`) nạp dữ liệu cỡ vừa, chạy `EXPLAIN (FORMAT JSON)` cho các query quan trọng và **fail** nếu plan chứa `Seq Scan` trên `orders`/`order_items` — "plan regression test".
- Mô phỏng tải: script `pgbench` với file custom chứa Q1, Q2, Q5, Q7 theo tỷ lệ 40/30/20/10; đo TPS và độ trễ trước/sau khi tạo index (`pgbench -f q.sql -c 8 -T 60`).
- Đề xuất bộ index tối thiểu cho bookstore phục vụ cả 8 query + kiểm tra FK, giải thích từng index bị loại; trình bày như một ADR (Architecture Decision Record).

## 🔗 Tài liệu tham khảo

- [PostgreSQL: Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)
- [PostgreSQL: Indexes (chương tổng quan)](https://www.postgresql.org/docs/current/indexes.html)
- [PostgreSQL: Indexes on Expressions](https://www.postgresql.org/docs/current/indexes-expressional.html)
- [PostgreSQL: Partial Indexes](https://www.postgresql.org/docs/current/indexes-partial.html)
- [PostgreSQL: Index-Only Scans and Covering Indexes](https://www.postgresql.org/docs/current/indexes-index-only-scans.html)
- [PostgreSQL: Full Text Search — Tables and Indexes](https://www.postgresql.org/docs/current/textsearch-tables.html)
- [PostgreSQL: pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html)
- [PostgreSQL: BRIN Indexes](https://www.postgresql.org/docs/current/brin.html)
- [PostgreSQL: pg_stat_statements](https://www.postgresql.org/docs/current/pgstatstatements.html)
- [PostgreSQL: pgbench](https://www.postgresql.org/docs/current/pgbench.html)
- [explain.depesz.com](https://explain.depesz.com/)
- [Use The Index, Luke (toàn bộ sách)](https://use-the-index-luke.com/)
