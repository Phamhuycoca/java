# Bài 9: Khi nào index bị bỏ qua ⭐

> Chuyên đề: Database Index · [← Bài trước](08-execution-plan.md) · [Roadmap](ROADMAP.md) · [Bài sau →](10-index-maintenance.md)

> **Bối cảnh:** "Tôi đã tạo index rồi mà query vẫn Seq Scan!" — đây là câu hỏi phổ biến nhất về index. Có hai loại nguyên nhân: (1) **planner không thể** dùng index vì cách viết query (hàm bọc cột, ép kiểu, `%x%`, `NOT IN`...); (2) **planner không muốn** dùng index vì nó tính ra Seq Scan rẻ hơn — có khi đúng (selectivity thấp, bảng nhỏ), có khi sai (thống kê cũ, generic plan). Bài này giúp bạn phân biệt và xử lý từng trường hợp bằng `EXPLAIN (ANALYZE, BUFFERS)` từ [Bài 8](08-execution-plan.md).

## 🎯 Mục tiêu

- Nhận diện điều kiện **không sargable** (Search ARGument ABLE) và viết lại cho dùng được index.
- Hiểu ép kiểu ngầm định ở PostgreSQL, MySQL, SQL Server, Oracle và bẫy từ tầng ứng dụng (JDBC).
- Xử lý `LIKE '%x%'`, `OR`, `NOT IN`, `!=`.
- Hiểu vì sao Seq Scan đôi khi là **đúng**.
- Xử lý thống kê cũ, cột tương quan, **generic plan / parameter sniffing**.
- Thay phân trang `OFFSET` lớn bằng **keyset pagination**.

## 🧰 Chuẩn bị

- Container `pg-index`, dữ liệu `bookstore` (chạy `seed.sql` ở [Bài 1](01-index-fundamentals.md)).

```bash
docker exec -it pg-index psql -U postgres -d bookstore
```

- Nên chạy script `reset_indexes.sql` ở phần Chuẩn bị của [Bài 8](08-execution-plan.md) để bắt đầu sạch, rồi tạo các index dùng trong bài:

```sql
\timing on
CREATE INDEX idx_users_email        ON users (email);
CREATE INDEX idx_orders_created     ON orders (created_at);
CREATE INDEX idx_orders_user        ON orders (user_id);
CREATE INDEX idx_orders_status      ON orders (status);
CREATE INDEX idx_books_title        ON books (title);
ANALYZE users, orders, books;
SELECT email AS e FROM users WHERE id = 424242 \gset
```

## 📚 Lý thuyết

### Hàm/biểu thức bọc cột: `WHERE lower(name) = ...`, `WHERE created_at::date = ...`

Index B-Tree lưu giá trị **gốc** của cột. Khi bạn bọc cột trong hàm, DB phải tính `f(col)` cho **từng dòng** rồi mới so sánh → không tra được index.

```
 Index trên email:  [a@x.com] [B@x.com] [c@x.com] ...   (sắp theo email gốc)
 WHERE lower(email) = 'b@x.com'   → index không chứa lower(email) → phải quét hết
```

| ❌ Không sargable | ✅ Viết lại |
|-------------------|------------|
| `WHERE lower(email) = 'an@x.com'` | Expression index `ON users (lower(email))` ([Bài 6](06-unique-partial-expression.md)) hoặc lưu email đã chuẩn hóa / kiểu `citext` |
| `WHERE created_at::date = '2025-06-01'` | `WHERE created_at >= '2025-06-01' AND created_at < '2025-06-02'` |
| `WHERE date_trunc('month', created_at) = '2025-06-01'` | `created_at >= '2025-06-01' AND created_at < '2025-07-01'` |
| `WHERE extract(year FROM published_at) = 2024` | `published_at >= '2024-01-01' AND published_at < '2025-01-01'` |
| `WHERE price * 1.1 > 100` | `WHERE price > 100 / 1.1` |
| `WHERE id + 1 = 43` | `WHERE id = 42` |
| `WHERE coalesce(status, 'NEW') = 'NEW'` | `WHERE status = 'NEW' OR status IS NULL` (hoặc expression index) |

**Nguyên tắc:** để **cột trần** một bên, đưa mọi phép tính sang bên hằng số.

> ⚠️ `timestamptz::date` còn phụ thuộc `TimeZone` của session — cùng một query có thể ra kết quả khác nhau giữa hai server. Đó cũng là lý do không tạo được expression index trực tiếp trên `created_at::date` với `timestamptz` (hàm không IMMUTABLE). Viết dạng khoảng `>= ... AND < ...` vừa đúng vừa nhanh.

### Ép kiểu ngầm định (implicit cast), so sánh khác kiểu

Khi hai vế khác kiểu, DB phải chuyển một vế. Nếu nó chuyển **cột** → index trên cột vô dụng.

**PostgreSQL** khá chặt:

```sql
SELECT * FROM orders WHERE id = '42';      -- ✅ '42' là literal "unknown", được hiểu là bigint → dùng index
SELECT * FROM orders WHERE id = 42.0;      -- ❌ 42.0 là numeric → so sánh bigint::numeric = numeric → Seq Scan
SELECT * FROM orders WHERE id = 42::numeric; -- ❌ tương tự
```

```
Seq Scan on orders  ...
  Filter: ((id)::numeric = 42.0)     ← dấu hiệu: cột bị ép kiểu trong Filter
```

Bẫy thực tế từ Java: tham số kiểu `BigDecimal` gán cho cột `bigint` (JDBC gửi `numeric`) → cùng hiện tượng. Hãy dùng `Long` cho cột `bigint`.

| Hệ | Ví dụ bẫy | Hậu quả |
|----|-----------|---------|
| PostgreSQL | `bigint_col = numeric` | Cột bị ép sang numeric → không dùng index |
| MySQL | Cột `VARCHAR` so với **số**: `WHERE phone = 0912345678` | MySQL chuyển **cột** sang số cho mọi dòng → full scan, còn sai kết quả (`'0912...'` vs `'912...'`) |
| SQL Server | Cột `VARCHAR` so với tham số `NVARCHAR` (mặc định của JDBC: `sendStringParametersAsUnicode=true`) | `CONVERT_IMPLICIT` trên cột → thường thành Index **Scan** thay vì Seek (tùy collation) |
| Oracle | Cột `VARCHAR2` so với `NUMBER` | Oracle áp `TO_NUMBER(col)` → không dùng index |

**Cách nhận diện:** trong plan có cast quanh tên cột (`(id)::numeric`, `CONVERT_IMPLICIT(...)`, `TO_NUMBER("COL")`). **Cách sửa:** truyền đúng kiểu tham số; thống nhất kiểu cột ở hai bảng khi JOIN (`orders.user_id bigint` ↔ `users.id bigint`, đừng để một bên `int`, một bên `text`).

### `LIKE '%x%'`, `OR`, `NOT IN`, `!=`

**`LIKE`**

| Mẫu | B-Tree thường | Ghi chú |
|-----|--------------|---------|
| `LIKE 'abc%'` | ✅ nếu DB dùng collation `"C"` | Image `postgres` mặc định `en_US.utf8` → cần index `text_pattern_ops` hoặc `COLLATE "C"` |
| `LIKE '%abc'` | ❌ | Expression index trên `reverse(col)` + `LIKE reverse(...)` |
| `LIKE '%abc%'` / `ILIKE` | ❌ | `pg_trgm` GIN ([Bài 7](07-special-index-types.md)) hoặc full-text |

```sql
SELECT datcollate FROM pg_database WHERE datname = current_database();
CREATE INDEX idx_books_title_pattern ON books (title text_pattern_ops);   -- phục vụ LIKE 'abc%'
```

**`OR`**

```sql
-- Hai cột khác nhau: chỉ dùng index nếu CẢ HAI cột có index → BitmapOr; thiếu một cái → Seq Scan
SELECT * FROM orders WHERE user_id = 42 OR status = 'PENDING';

-- Cùng một cột: viết bằng IN / ANY gọn và dễ tối ưu
SELECT * FROM orders WHERE user_id IN (1, 2, 3);          -- thay cho user_id = 1 OR user_id = 2 OR ...
SELECT * FROM orders WHERE user_id = ANY ('{1,2,3}'::bigint[]);

-- OR giữa các nhánh phức tạp: tách UNION ALL (loại trùng nếu cần)
SELECT * FROM orders WHERE user_id = 42
UNION
SELECT * FROM orders WHERE status = 'PENDING' AND created_at > now() - interval '1 day';
```

**`NOT IN` với subquery** — bẫy cả về hiệu năng lẫn đúng/sai:

```sql
-- ❌ Nếu subquery trả về một NULL, kết quả RỖNG; planner không biến thành anti-join được
SELECT * FROM users u WHERE u.id NOT IN (SELECT o.user_id FROM orders o);

-- ✅ NOT EXISTS → Hash Anti Join / Nested Loop Anti Join dùng index orders(user_id)
SELECT * FROM users u WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.user_id = u.id);
```

Với `NOT IN (subquery)`, PG dùng `SubPlan` (băm nếu vừa `work_mem`, nếu không thì **chạy subquery cho từng dòng** — có thể mất hàng giờ).

**`!=` / `<>`** — phủ định thường chọn **phần lớn** bảng → Seq Scan là hợp lý. Nếu phần "còn lại" nhỏ:

```sql
-- ~30% đơn không phải SHIPPED. Liệt kê các giá trị còn lại thay vì phủ định:
SELECT * FROM orders WHERE status IN ('PENDING', 'PAID', 'CANCELLED') AND created_at > now() - interval '1 day';
-- hoặc partial index có cùng điều kiện với query:
CREATE INDEX idx_orders_not_shipped ON orders (created_at) WHERE status <> 'SHIPPED';
```

### Selectivity thấp, bảng nhỏ: optimizer chọn Seq Scan là đúng

Index Scan đọc **ngẫu nhiên** (`random_page_cost = 4`) từng dòng; Seq Scan đọc **tuần tự** (`seq_page_cost = 1`) và đọc được nhiều dòng/page. Khi query lấy nhiều dòng, Seq Scan thắng:

```
 Thời gian
   │                                   Index Scan
   │                                 /
   │                              /
   │──────────────────────────/─────────── Seq Scan (gần như hằng số)
   │                      /
   │                  /
   │   ___Bitmap Scan__
   │ /
   └──────────────────────────────────────▶ % dòng được chọn
     ~0.1%      ~1–5%            ~10–20%+   (ngưỡng phụ thuộc độ rộng dòng, correlation, cache)
```

- `WHERE status = 'SHIPPED'` (~70% đơn) → Seq Scan là **đúng**; index `status` không giúp được query này.
- `WHERE status = 'PENDING'` (~3%) → Bitmap/Index Scan có lợi.
- Bảng `authors` 10.000 dòng chỉ vài chục page → Seq Scan một phát là xong.

Đừng "sửa" bằng `enable_seqscan = off`. Nếu ổ đĩa là SSD và dữ liệu nằm phần lớn trong RAM, **có thể** hạ `random_page_cost` (ví dụ 1.1–2) để planner định giá index scan sát thực tế — thay đổi cấu hình server, cần đo kỹ.

### Thống kê cũ (`ANALYZE`), parameter sniffing / generic plan

**Thống kê** (`pg_class.reltuples/relpages`, `pg_stats`: `n_distinct`, `most_common_vals`, `histogram_bounds`, `correlation`) là đầu vào của mọi ước lượng. Autovacuum tự `ANALYZE` khi số dòng thay đổi vượt `autovacuum_analyze_threshold (50) + autovacuum_analyze_scale_factor (0.1) × số dòng` — bảng 5 triệu dòng cần ~500.000 thay đổi mới được analyze lại.

Tình huống hay gặp:

| Tình huống | Hệ quả | Cách xử lý |
|-----------|--------|-----------|
| Vừa nạp/xóa hàng loạt (ETL, migration) | Ước lượng lệch hàng trăm lần | Chạy `ANALYZE <bảng>` ngay sau khi nạp |
| **Temp table** | Autovacuum **không bao giờ** analyze temp table | `ANALYZE` thủ công |
| Dữ liệu lệch, nhiều giá trị | 100 MCV mặc định không đủ | `ALTER TABLE orders ALTER COLUMN status SET STATISTICS 1000; ANALYZE orders;` |
| Cột tương quan (`country`↔`city`, `status`↔`created_at`) | Planner nhân xác suất như độc lập → ước lượng quá thấp | `CREATE STATISTICS ... (dependencies, ndistinct, mcv) ON a, b FROM t;` (PG 10+, `mcv` từ PG 12) |

```sql
SELECT relname, last_analyze, last_autoanalyze, n_mod_since_analyze
FROM pg_stat_user_tables WHERE relname IN ('orders', 'users', 'books');
```

**Generic plan / parameter sniffing.** Với prepared statement (JDBC dùng server-side prepare sau `prepareThreshold=5` lần), PG lập **custom plan** cho 5 lần thực thi đầu theo giá trị tham số cụ thể; sau đó nếu **generic plan** (không biết giá trị, ước lượng theo "giá trị trung bình") có cost không tệ hơn, PG chuyển hẳn sang generic plan. Với dữ liệu lệch như `status` (70% SHIPPED, 3% PENDING), một plan dùng chung có thể tệ cho một trong hai.

```sql
PREPARE q_status(text) AS SELECT count(*) FROM orders WHERE status = $1;
SET plan_cache_mode = force_generic_plan;     -- PG 12+: auto | force_custom_plan | force_generic_plan
EXPLAIN EXECUTE q_status('PENDING');           -- plan in ra có "$1": generic
SET plan_cache_mode = force_custom_plan;
EXPLAIN EXECUTE q_status('PENDING');           -- plan cho đúng giá trị 'PENDING'
RESET plan_cache_mode;
DEALLOCATE q_status;
```

| Hệ | Hiện tượng | Công cụ xử lý |
|----|-----------|--------------|
| PostgreSQL | Generic plan sau 5 lần thực thi | `plan_cache_mode` (PG 12+, đặt được theo role/DB/session), partial index cho giá trị hiếm |
| MySQL | Tối ưu lại mỗi lần thực thi (không có plan cache dùng chung) nên hiếm gặp | Histogram (8.0+) cho cột lệch |
| SQL Server | **Parameter sniffing**: plan cache theo giá trị lần đầu | `OPTION (RECOMPILE)`, `OPTIMIZE FOR`, Query Store force plan, **PSP optimization** (SQL Server 2022, compat level 160) |
| Oracle | Bind peeking | **Adaptive Cursor Sharing** (11g+), SQL Plan Baselines |

### Phân trang `OFFSET` lớn → keyset pagination

`OFFSET 100000 LIMIT 20` buộc DB **đọc rồi vứt** 100.000 dòng đầu, dù có index. Trang càng sâu càng chậm; dữ liệu thay đổi giữa hai lần gọi còn gây trùng/sót dòng.

```
OFFSET:  [██████████ đọc rồi bỏ 100.000 dòng ██████████][20 dòng trả về]
Keyset:                                     index seek ▶[20 dòng trả về]
```

```sql
-- Index phục vụ cả WHERE lẫn ORDER BY (thêm id để thứ tự duy nhất, không trùng/sót)
CREATE INDEX idx_orders_user_created_id ON orders (user_id, created_at, id);

-- Trang đầu
SELECT id, created_at, total FROM orders
WHERE user_id = 4242
ORDER BY created_at DESC, id DESC
LIMIT 20;

-- Trang sau: truyền (created_at, id) của dòng CUỐI trang trước
SELECT id, created_at, total FROM orders
WHERE user_id = 4242
  AND (created_at, id) < (:'last_created_at'::timestamptz, :'last_id'::bigint)
ORDER BY created_at DESC, id DESC
LIMIT 20;
```

Plan kỳ vọng: `Index Scan Backward using idx_orders_user_created_id` + `Limit`, không có `Sort`. **Row value comparison** `(a, b) < (x, y)` được PostgreSQL và MySQL 8 hỗ trợ; SQL Server/Oracle viết dạng tương đương `created_at < :c OR (created_at = :c AND id < :id)`.

Đánh đổi: keyset không "nhảy tới trang 57" được — hợp với infinite scroll, API `next_cursor`, batch job xử lý toàn bảng.

## 🧪 Thực hành (Lab)

### Bước 1 — Hàm bọc cột

```sql
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM users WHERE email = :'e';            -- Index Scan
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM users WHERE lower(email) = lower(:'e'); -- Seq Scan
CREATE INDEX idx_users_lower_email ON users (lower(email));
ANALYZE users;   -- thu thống kê cho biểu thức của expression index
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM users WHERE lower(email) = lower(:'e'); -- Index Scan
```

### Bước 2 — Ép kiểu ngày

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT count(*) FROM orders WHERE created_at::date = DATE '2025-06-01';

EXPLAIN (ANALYZE, BUFFERS)
SELECT count(*) FROM orders
WHERE created_at >= DATE '2025-06-01' AND created_at < DATE '2025-06-02';
```

Kết quả **minh họa** (chọn ngày nằm trong khoảng dữ liệu seed — kiểm tra bằng `SELECT min(created_at), max(created_at) FROM orders;`):

| Cách viết | Plan | Buffers | Thời gian |
|-----------|------|---------|-----------|
| `created_at::date = ...` | Parallel Seq Scan | ~40.600 | ~380 ms |
| `>= ... AND < ...` | Index Only Scan / Bitmap | ~30 | ~2 ms |

### Bước 3 — Ép kiểu số

```sql
EXPLAIN SELECT * FROM orders WHERE id = 42;        -- Index Scan using orders_pkey
EXPLAIN SELECT * FROM orders WHERE id = 42.0;      -- Seq Scan, Filter: ((id)::numeric = 42.0)
```

### Bước 4 — `NOT IN` vs `NOT EXISTS`

```sql
-- Users chưa từng đặt hàng
EXPLAIN (ANALYZE, BUFFERS)
SELECT count(*) FROM users u WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.user_id = u.id);

EXPLAIN SELECT count(*) FROM users u WHERE u.id NOT IN (SELECT o.user_id FROM orders o);
-- Chỉ EXPLAIN (không ANALYZE): xem node "SubPlan"/"hashed SubPlan" thay cho "Anti Join".
-- Nếu là SubPlan không băm, chạy thật có thể rất lâu.
```

### Bước 5 — Selectivity: SHIPPED vs PENDING

```sql
EXPLAIN (ANALYZE, BUFFERS) SELECT count(*) FROM orders WHERE status = 'SHIPPED';  -- Seq Scan (đúng)
EXPLAIN (ANALYZE, BUFFERS) SELECT count(*) FROM orders WHERE status = 'PENDING';  -- Bitmap/Index Only Scan
SELECT most_common_vals, most_common_freqs FROM pg_stats WHERE tablename = 'orders' AND attname = 'status';
```

### Bước 6 — Thống kê cũ

```sql
-- Bảng nạp hàng loạt, tắt autovacuum để mô phỏng "chưa kịp ANALYZE"
CREATE TABLE orders_import (LIKE orders) WITH (autovacuum_enabled = false);
INSERT INTO orders_import SELECT * FROM orders WHERE id <= 1000000;
UPDATE orders_import SET status = 'PENDING' WHERE id % 100 <> 0;    -- 99% PENDING
CREATE INDEX ON orders_import (status);

EXPLAIN (ANALYZE, BUFFERS) SELECT sum(total) FROM orders_import WHERE status = 'PENDING';
-- Chưa có thống kê: ước lượng rows ≈ 0.5% (mặc định cho "="), planner có thể chọn Bitmap Scan
ANALYZE orders_import;
EXPLAIN (ANALYZE, BUFFERS) SELECT sum(total) FROM orders_import WHERE status = 'PENDING';
-- Sau ANALYZE: rows ước lượng ≈ thực tế, Seq Scan
DROP TABLE orders_import;
```

> `LIKE orders` không sao chép thuộc tính `GENERATED ... AS IDENTITY` trừ khi ghi `INCLUDING IDENTITY`, nên `INSERT ... SELECT *` chạy được.

### Bước 7 — Generic plan với dữ liệu lệch

```sql
PREPARE q_status(text) AS SELECT * FROM orders WHERE status = $1 ORDER BY created_at DESC LIMIT 50;
SET plan_cache_mode = force_generic_plan;
EXPLAIN (ANALYZE, BUFFERS) EXECUTE q_status('PENDING');
EXPLAIN (ANALYZE, BUFFERS) EXECUTE q_status('SHIPPED');
SET plan_cache_mode = force_custom_plan;
EXPLAIN (ANALYZE, BUFFERS) EXECUTE q_status('PENDING');
EXPLAIN (ANALYZE, BUFFERS) EXECUTE q_status('SHIPPED');
RESET plan_cache_mode;
DEALLOCATE q_status;
```

Lập bảng 4 kết quả: plan và thời gian. Với một trong hai giá trị, generic plan sẽ kém hơn custom plan.

### Bước 8 — OFFSET vs keyset

```sql
CREATE INDEX idx_orders_created_id ON orders (created_at, id);

-- Trang "sâu" bằng OFFSET (admin xem toàn bộ đơn, mới nhất trước)
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, created_at, total FROM orders ORDER BY created_at DESC, id DESC OFFSET 500000 LIMIT 20;

-- Lấy "con trỏ" ở vị trí tương ứng rồi dùng keyset
SELECT created_at AS c, id AS i FROM orders ORDER BY created_at DESC, id DESC OFFSET 499999 LIMIT 1 \gset
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, created_at, total FROM orders
WHERE (created_at, id) < (:'c'::timestamptz, :'i'::bigint)
ORDER BY created_at DESC, id DESC LIMIT 20;
```

**Minh họa:** OFFSET ~ 300 ms, đọc hàng trăm nghìn buffer; keyset ~ 0.1 ms, vài buffer. Hai query trả **cùng 20 dòng**.

### Bước 9 — Dọn dẹp

```sql
DROP INDEX IF EXISTS idx_users_email, idx_users_lower_email, idx_orders_created, idx_orders_user,
  idx_orders_status, idx_books_title, idx_books_title_pattern, idx_orders_not_shipped,
  idx_orders_user_created_id, idx_orders_created_id;
```

## ⚠️ Lỗi thường gặp & Best practices

- ❌ Bọc cột trong hàm/ép kiểu ở `WHERE`/`JOIN`. ✅ Giữ cột trần; dùng khoảng cho ngày; expression index khi bắt buộc.
- ❌ JOIN giữa hai cột khác kiểu (`int` vs `bigint`, `varchar` vs `uuid`). ✅ Thống nhất kiểu khóa ngoại với khóa chính.
- ❌ `NOT IN (subquery)` trên cột có thể NULL. ✅ `NOT EXISTS`.
- ❌ Tạo index cho cột `status`/`gender`/`is_deleted` rồi query giá trị chiếm đa số. ✅ Partial index cho giá trị hiếm; composite với cột chọn lọc hơn.
- ❌ Nạp dữ liệu lớn rồi chạy ngay query báo cáo. ✅ `ANALYZE` sau mỗi batch load/migration; nhớ temp table không được autoanalyze.
- ❌ Ép planner bằng `enable_*`/hint. ✅ Sửa nguyên nhân; nếu cần ổn định plan ở SQL Server/Oracle thì dùng Query Store / SQL Plan Baseline có kiểm soát.
- ❌ `OFFSET` lớn cho API danh sách/export. ✅ Keyset pagination với cột thứ tự duy nhất (`created_at, id`).
- ✅ Quy trình khi "index không được dùng": (1) `EXPLAIN` xem có cast/hàm quanh cột không; (2) so rows ước lượng/thực tế; (3) kiểm tra selectivity bằng `pg_stats`; (4) thử `ANALYZE`; (5) kiểm tra kiểu tham số từ ứng dụng.

## 💼 Câu hỏi phỏng vấn

1. "Sargable" nghĩa là gì? Cho 3 ví dụ điều kiện không sargable và cách sửa.
<details><summary>Đáp án</summary>

Search ARGument ABLE: điều kiện mà DB dùng được index để tìm (cột trần so với hằng/tham số). Ví dụ: `lower(email) = ?` → expression index hoặc chuẩn hóa dữ liệu; `created_at::date = ?` → `created_at >= d AND created_at < d + 1`; `price * 1.1 > 100` → `price > 100/1.1`.
</details>

2. Vì sao `WHERE id = 42.0` trên cột `bigint` lại Seq Scan trong PostgreSQL?
<details><summary>Đáp án</summary>

`42.0` có kiểu `numeric`; không có toán tử `bigint = numeric` trong operator family của index bigint, nên PG ép cột sang numeric (`id::numeric = 42.0`) cho từng dòng. Index trên `id` lưu bigint nên không dùng được. Sửa: truyền đúng kiểu (`42`, `Long` trong Java).
</details>

3. Vì sao nên dùng `NOT EXISTS` thay vì `NOT IN (subquery)`?
<details><summary>Đáp án</summary>

Ngữ nghĩa: nếu subquery trả về NULL, `x NOT IN (...)` cho UNKNOWN với mọi dòng → kết quả rỗng. Hiệu năng: do ngữ nghĩa NULL đó, PG không chuyển `NOT IN` thành anti-join; nó dùng SubPlan (băm nếu vừa `work_mem`, nếu không thì chạy lặp từng dòng). `NOT EXISTS` được chuyển thành Anti Join, dùng được index.
</details>

4. Có index trên `status` nhưng `WHERE status = 'SHIPPED'` vẫn Seq Scan. Có phải lỗi?
<details><summary>Đáp án</summary>

Không. SHIPPED chiếm ~70% bảng; đọc qua index sẽ tạo random I/O cho hàng triệu dòng, đắt hơn đọc tuần tự toàn bảng. Planner đúng. Index `status` chỉ có ích cho giá trị hiếm (PENDING ~3%) — khi đó nên làm partial index `WHERE status = 'PENDING'`.
</details>

5. Khi nào thống kê bị cũ và hậu quả? Làm sao kiểm tra?
<details><summary>Đáp án</summary>

Sau nạp/xóa/cập nhật hàng loạt chưa đạt ngưỡng autoanalyze, temp table, bảng tắt autovacuum. Hậu quả: rows ước lượng lệch → chọn sai scan/join. Kiểm tra `pg_stat_user_tables.last_autoanalyze`, `n_mod_since_analyze`, so rows ước lượng/thực tế trong `EXPLAIN ANALYZE`. Sửa: `ANALYZE`, chỉnh scale factor theo bảng, tăng statistics target, `CREATE STATISTICS` cho cột tương quan.
</details>

6. Parameter sniffing là gì? PostgreSQL xử lý thế nào?
<details><summary>Đáp án</summary>

Plan được lập theo giá trị tham số đầu tiên rồi tái dùng cho mọi giá trị; với dữ liệu lệch, plan tốt cho giá trị này lại tệ cho giá trị khác (thuật ngữ SQL Server). PG: prepared statement dùng custom plan 5 lần đầu, sau đó có thể chuyển sang generic plan nếu cost không tệ hơn. Kiểm soát bằng `plan_cache_mode = force_custom_plan` (PG 12+) cho query/role cụ thể, hoặc thiết kế partial index tách giá trị hiếm.
</details>

7. Vì sao `OFFSET` lớn chậm và keyset pagination hoạt động thế nào?
<details><summary>Đáp án</summary>

DB vẫn phải sinh và bỏ qua mọi dòng trước offset (chi phí tuyến tính theo offset). Keyset nhớ khóa sắp xếp của dòng cuối trang trước và tìm thẳng `WHERE (created_at, id) < (?, ?) ORDER BY created_at DESC, id DESC LIMIT n` — một index seek, chi phí hằng số theo trang, ổn định khi dữ liệu thay đổi. Nhược: không nhảy trang tùy ý; cần cột thứ tự duy nhất.
</details>

8. Vì sao `LIKE 'abc%'` không dùng index B-Tree trên một PostgreSQL mới cài bằng Docker?
<details><summary>Đáp án</summary>

Image mặc định dùng locale `en_US.utf8`; với collation không phải `C`, thứ tự sắp xếp của B-Tree không tương thích với phép so tiền tố byte, nên PG không chuyển `LIKE 'abc%'` thành điều kiện khoảng trên index thường. Giải pháp: index với `text_pattern_ops` (hoặc `varchar_pattern_ops`), hoặc cột/index `COLLATE "C"`.
</details>

9. Điều kiện `OR` ảnh hưởng thế nào tới việc dùng index?
<details><summary>Đáp án</summary>

`a = 1 OR b = 2` chỉ dùng index được khi cả `a` và `b` đều có index (BitmapOr); thiếu một nhánh thì phải Seq Scan vì nhánh đó cần quét toàn bộ. Nhiều `OR` trên cùng cột nên viết `IN`/`= ANY`. Nhánh phức tạp có thể tách `UNION`/`UNION ALL` để mỗi nhánh dùng index riêng.
</details>

## 🏋️ Bài tập

**Cơ bản**
- Viết lại cho sargable: `WHERE extract(month FROM created_at) = 6 AND extract(year FROM created_at) = 2025`; `WHERE substr(isbn, 1, 3) = '978'`; `WHERE total + 10 > 500`. Chứng minh bằng plan.
- Tìm các user có `email` dạng `UPPER` trong dữ liệu và viết query tìm đăng nhập không phân biệt hoa thường, dùng được index.

**Trung bình**
- Viết query "sách chưa từng được bán" bằng `NOT IN`, `NOT EXISTS`, `LEFT JOIN ... IS NULL`; so sánh plan và thời gian (cần index `order_items(book_id)`).
- Tạo `CREATE STATISTICS` trên `orders (status, created_at)` (hoặc cặp cột tương quan khác), so ước lượng trước/sau với một query có hai điều kiện.

**Nâng cao**
- Viết một endpoint giả lập (script psql với `\gset`) phân trang keyset toàn bộ đơn của 1 user cùng trường hợp trùng `created_at`; chứng minh không trùng/sót bằng `count(DISTINCT id)`.
- Tái hiện bẫy `BigDecimal` → `numeric` từ JDBC: viết một test Spring Data JPA (hoặc `PreparedStatement.setBigDecimal`) truy vấn `orders.id`, bật `auto_explain` và đọc plan trong log.

## 🔗 Tài liệu tham khảo

- [PostgreSQL: Indexes and ORDER BY / Operator Classes](https://www.postgresql.org/docs/current/indexes-opclass.html)
- [PostgreSQL: Statistics Used by the Planner](https://www.postgresql.org/docs/current/planner-stats.html)
- [PostgreSQL: CREATE STATISTICS](https://www.postgresql.org/docs/current/sql-createstatistics.html)
- [PostgreSQL: PREPARE (generic vs custom plans)](https://www.postgresql.org/docs/current/sql-prepare.html)
- [PostgreSQL: Row and Array Comparisons](https://www.postgresql.org/docs/current/functions-comparisons.html)
- [Use The Index, Luke: Functions in WHERE](https://use-the-index-luke.com/sql/where-clause/functions)
- [Use The Index, Luke: Paging Through Results (seek method)](https://use-the-index-luke.com/sql/partial-results/fetch-next-page)
- [MySQL: Type Conversion in Expression Evaluation](https://dev.mysql.com/doc/refman/8.0/en/type-conversion.html)
- [SQL Server: Parameter Sensitive Plan optimization](https://learn.microsoft.com/sql/relational-databases/performance/parameter-sensitive-plan-optimization)
- [Oracle Database SQL Tuning Guide (19c) — chương Cursor Sharing / Adaptive Cursor Sharing](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/)
