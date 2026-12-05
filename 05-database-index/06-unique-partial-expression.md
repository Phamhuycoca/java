# Bài 6: Unique, Partial & Expression Index

> Chuyên đề: Database Index · [← Bài trước](05-covering-index.md) · [Roadmap](ROADMAP.md) · [Bài sau →](07-special-index-types.md)

> **Bối cảnh:** ba yêu cầu mới cho bookstore: (1) email đăng nhập **không phân biệt hoa thường** và không được trùng (`User10@Example.com` và `user10@example.com` là một người); (2) widget admin chỉ quan tâm đơn **PENDING** (3% bảng), không cần index cho 97% còn lại; (3) báo cáo theo **ngày** của `created_at`. Cả ba đều giải quyết bằng các "biến thể" của B-tree: **unique**, **partial** và **expression** index. Mỗi hệ quản trị hỗ trợ chúng theo một cách khác nhau.

## 🎯 Mục tiêu

- Phân biệt **unique index** và **unique constraint**; hiểu cách mỗi hệ xử lý **NULL** trong unique.
- Dùng **partial index** (Postgres) / **filtered index** (SQL Server) để index chỉ một phần bảng; biết điều kiện để planner dùng được.
- Dùng **expression index** / **function-based index** cho `lower(email)` và "ngày của `created_at`", hiểu yêu cầu **IMMUTABLE**.
- Mô phỏng các tính năng này ở hệ không hỗ trợ trực tiếp (generated column trong MySQL, function-based index trong Oracle).

## 🧰 Chuẩn bị

- Container `pg-index` và dữ liệu từ **`seed.sql` ở [Bài 1](01-index-fundamentals.md)**. Dữ liệu mẫu có chủ đích: 10% email viết hoa (`User10@Example.com`), 5% `books.isbn` là NULL, `orders.status = 'PENDING'` chiếm 3%.
- `docker exec -it pg-index psql -U postgres -d bookstore`, rồi:

```sql
\timing on
SET max_parallel_workers_per_gather = 0;
```

## 📚 Lý thuyết

### Unique index vs unique constraint, NULL trong unique

**Unique index** đảm bảo không có hai entry trùng khóa. **Unique constraint** là khái niệm logic trong schema; Postgres (và đa số hệ khác) **cài đặt constraint bằng một unique index** đặt cùng tên.

```sql
-- Cách 1: constraint → Postgres tự tạo index users_email_key
ALTER TABLE users ADD CONSTRAINT users_email_key UNIQUE (email);

-- Cách 2: index trực tiếp
CREATE UNIQUE INDEX ux_users_email ON users (email);
```

| | `UNIQUE` constraint | `CREATE UNIQUE INDEX` |
|---|---|---|
| Đảm bảo duy nhất | Có | Có |
| Là đích của foreign key | Có | Có (Postgres chấp nhận unique index không partial, không expression) |
| `ON CONFLICT ON CONSTRAINT tên` | Có | Không (dùng `ON CONFLICT (cột)` hoặc `ON CONFLICT (biểu thức)`) |
| `DEFERRABLE` (kiểm tra cuối transaction) | Có | Không |
| Partial (`WHERE`) / expression (`lower(email)`) | **Không** | **Có** |
| Hiện trong `information_schema.table_constraints` | Có | Không |

Quy tắc: ràng buộc nghiệp vụ đơn giản thì khai báo **constraint** (tự mô tả, ORM/tool hiểu được). Cần partial/expression thì dùng **unique index**. Cả hai đều là index, nên đều tăng tốc lookup; đừng tạo thêm index thường trùng cột.

**NULL trong unique**: theo chuẩn SQL, `NULL` không bằng `NULL`, nên nhiều dòng NULL **không** vi phạm unique. Các hệ xử lý khác nhau:

| Hệ quản trị | Unique 1 cột, nhiều dòng NULL | Ghi chú |
|---|---|---|
| PostgreSQL | **Cho phép** (mặc định `NULLS DISTINCT`) | Từ **PG 15**: `UNIQUE NULLS NOT DISTINCT` coi NULL bằng nhau, chỉ cho một NULL |
| MySQL (InnoDB) | **Cho phép** | |
| SQL Server | **Chỉ một NULL** | Muốn nhiều NULL: filtered unique index `WHERE col IS NOT NULL` |
| Oracle | **Cho phép** | Entry toàn NULL không được index. Index nhiều cột: hai dòng cùng phần khác NULL (vd. `(1, NULL)` và `(1, NULL)`) **vi phạm** |

```sql
-- PG 15+: chỉ một NULL được phép
CREATE UNIQUE INDEX ux_books_isbn_nnd ON books (isbn) NULLS NOT DISTINCT;

-- SQL Server: nhiều NULL, giá trị khác NULL phải duy nhất
CREATE UNIQUE NONCLUSTERED INDEX ux_books_isbn ON dbo.books (isbn) WHERE isbn IS NOT NULL;
```

### Partial index (Postgres) / Filtered index (SQL Server): `WHERE status = 'PENDING'`

**Partial index** chỉ chứa entry của những dòng thỏa một điều kiện:

```sql
CREATE INDEX idx_orders_pending_created_at
    ON orders (created_at)
    WHERE status = 'PENDING';
```

```
 Index đầy đủ (status, created_at): 5.000.000 entry
 ┌─────────────┬───────────────┬─────────────┬────────────────────────────────────────┐
 │ CANCELLED…  │ PAID…         │ PENDING…    │ SHIPPED……………………………………………………………       │
 └─────────────┴───────────────┴─────────────┴────────────────────────────────────────┘

 Partial index (created_at) WHERE status = 'PENDING': ~150.000 entry (3%)
 ┌─────────────┐
 │ PENDING…    │   → nhỏ hơn ~30 lần, vừa cache, ghi ít hơn (dòng SHIPPED không chạm index)
 └─────────────┘
```

Lợi ích:

- **Nhỏ**: chỉ index phần dữ liệu "nóng" hoặc hiếm (đơn chưa xử lý, job chưa chạy, user chưa xác minh).
- **Ghi rẻ hơn**: dòng không thỏa điều kiện không phải cập nhật index (nhưng đổi `status` vào/ra PENDING thì có).
- **Unique có điều kiện**: "mỗi user chỉ có tối đa một đơn PENDING", "email duy nhất trong số tài khoản chưa xóa":

```sql
CREATE UNIQUE INDEX ux_orders_one_pending_per_user
    ON orders (user_id) WHERE status = 'PENDING';
```

**Điều kiện để planner dùng partial index**: planner phải **chứng minh** được điều kiện của query **suy ra** điều kiện của index.

| Query | Dùng `... WHERE status = 'PENDING'`? |
|---|---|
| `WHERE status = 'PENDING' AND created_at > ...` | ✅ |
| `WHERE status = 'PENDING'` | ✅ |
| `WHERE status IN ('PENDING','PAID')` | ❌ (có thể có dòng PAID) |
| `WHERE status = $1` (prepared, **generic plan**) | ❌ planner không biết `$1` lúc lập plan |
| `WHERE status = $1` (custom plan, `$1 = 'PENDING'`) | ✅ |

Với điều kiện khoảng, Postgres chứng minh được trường hợp đơn giản: index `WHERE total > 400` dùng được cho query `WHERE total > 450`. Ứng dụng dùng prepared statement (JDBC, JPA) có thể rơi vào generic plan sau vài lần thực thi; hãy viết **literal** cho giá trị cố định (`status = 'PENDING'` trong JPQL/SQL), không truyền tham số.

| | PostgreSQL | MySQL (InnoDB) | SQL Server | Oracle |
|---|---|---|---|---|
| Hỗ trợ | Partial index (`WHERE` bất kỳ biểu thức IMMUTABLE) | **Không** | **Filtered index** (2008+), predicate đơn giản (so sánh, `IN`, `IS [NOT] NULL`, `AND`) | **Không** trực tiếp |
| Cú pháp | `CREATE INDEX i ON t (c) WHERE status = 'PENDING'` | Mô phỏng bằng generated column | `CREATE INDEX i ON t (c) WHERE status = 'PENDING'` | Function-based index trả NULL cho dòng không cần |
| Unique có điều kiện | Có | Mô phỏng (generated column NULL) | Có (filtered unique) | Có (function-based unique, NULL không index) |
| Bẫy tham số | Generic plan không dùng được | | Parameterized query có thể không dùng được (thêm `OPTION (RECOMPILE)`) | |

### Expression index / Function-based index: `lower(email)`, `date(created_at)`

Index thường trên `email` **không** dùng được cho `WHERE lower(email) = ...`, vì index lưu `email`, không lưu `lower(email)` (chi tiết ở [Bài 9](09-index-pitfalls.md)). **Expression index** lưu **kết quả của biểu thức**:

```sql
CREATE INDEX idx_users_email_lower ON users (lower(email));

SELECT id FROM users WHERE lower(email) = lower('User10@Example.com');
-- Index Cond: (lower(email) = 'user10@example.com'::text)
```

```
 idx_users_email_lower: leaf lưu kết quả lower(email) → TID
 │ user1@example.com → (0,1) │ user10@example.com → (0,10) │ user100@example.com → (1,11) │ ...
   (dòng gốc 'User10@Example.com' được index dưới dạng 'user10@example.com')
```

Kết hợp **unique** để chặn đăng ký trùng không phân biệt hoa thường:

```sql
CREATE UNIQUE INDEX ux_users_email_lower ON users (lower(email));
-- INSERT 'USER11@example.com' khi đã có 'user11@example.com' → duplicate key
```

Quy tắc của Postgres:

1. Query phải dùng **đúng biểu thức** như lúc tạo index: `lower(email)` khớp, `upper(email)` hay `email ILIKE ...` thì không.
2. Hàm trong biểu thức phải **IMMUTABLE** (cùng input luôn cùng output, không phụ thuộc cấu hình/session).
3. Biểu thức không phải lời gọi hàm đơn thuần phải đặt trong **thêm một cặp ngoặc**: `CREATE INDEX ... ON orders ((total * 2))`.
4. `ANALYZE` thu thập **thống kê riêng** cho biểu thức của index, nên planner ước lượng `lower(email) = ...` chính xác hơn.

**Bẫy IMMUTABLE với `date(created_at)`**: `created_at` là `timestamptz`; "ngày" của một thời điểm **phụ thuộc múi giờ của session** (`TimeZone`), nên `date(timestamptz)` chỉ là STABLE:

```sql
CREATE INDEX idx_orders_created_date ON orders (date(created_at));
-- ERROR:  functions in index expression must be marked IMMUTABLE
```

Sửa bằng cách cố định múi giờ trong biểu thức (`timestamptz AT TIME ZONE 'UTC'` ra `timestamp`, rồi ép sang `date`; cả hai bước đều IMMUTABLE):

```sql
CREATE INDEX idx_orders_created_date_utc
    ON orders (((created_at AT TIME ZONE 'UTC')::date));

SELECT count(*) FROM orders
WHERE (created_at AT TIME ZONE 'UTC')::date = DATE '2025-03-01';
```

Nhưng thường **cách tốt hơn** là không cần expression index, mà viết điều kiện **khoảng** trên cột gốc để dùng index thường `(created_at)`:

```sql
SELECT count(*) FROM orders
WHERE created_at >= timestamptz '2025-03-01 00:00:00+00'
  AND created_at <  timestamptz '2025-03-02 00:00:00+00';
```

Một index `(created_at)` phục vụ được mọi khoảng thời gian (ngày, giờ, tháng), sort và `MIN/MAX`. Expression index theo ngày chỉ phục vụ đúng biểu thức đó.

| | PostgreSQL | MySQL (InnoDB) | SQL Server | Oracle |
|---|---|---|---|---|
| Tên gọi | Expression index | Functional key part | Index trên **computed column** | **Function-based index** |
| Cú pháp | `CREATE INDEX i ON users (lower(email))` | `CREATE INDEX i ON users ((lower(email)))` (**8.0.13+**, cần 2 lớp ngoặc) | `ALTER TABLE users ADD email_lower AS LOWER(email);` rồi `CREATE INDEX i ON users (email_lower)` | `CREATE INDEX i ON users (LOWER(email))` |
| Yêu cầu hàm | IMMUTABLE | Deterministic | Deterministic (+ precise cho một số trường hợp) | DETERMINISTIC (hàm tự viết) |
| Query phải dùng | Đúng biểu thức | Đúng biểu thức | Biểu thức hoặc cột computed (optimizer tự khớp biểu thức) | Đúng biểu thức |
| Phiên bản cũ | | 5.7: generated column + index | | |

> Ở MySQL, collation mặc định `utf8mb4_0900_ai_ci` (8.0) đã **không phân biệt hoa thường**, nên `WHERE email = 'USER10@example.com'` khớp luôn mà không cần `lower()`. Ở Postgres có thể dùng kiểu `citext` (extension) hoặc ICU collation nondeterministic thay cho `lower()`, mỗi cách có đánh đổi riêng.

### Cách mô phỏng ở hệ không hỗ trợ (generated column trong MySQL)

**MySQL 5.7+: generated column + index** (cách duy nhất trước 8.0.13, và là cách mô phỏng partial index):

```sql
-- Expression index kiểu cũ
ALTER TABLE users
  ADD COLUMN email_lower VARCHAR(255) GENERATED ALWAYS AS (LOWER(email)) VIRTUAL,
  ADD UNIQUE INDEX ux_users_email_lower (email_lower);

-- "Partial index": cột chỉ có giá trị khi PENDING, còn lại NULL
ALTER TABLE orders
  ADD COLUMN pending_created_at DATETIME(6)
      GENERATED ALWAYS AS (CASE WHEN status = 'PENDING' THEN created_at END) VIRTUAL,
  ADD INDEX idx_orders_pending_created_at (pending_created_at);

SELECT id FROM orders
WHERE pending_created_at IS NOT NULL
ORDER BY pending_created_at DESC LIMIT 20;
```

Lưu ý: InnoDB **vẫn index NULL**, nên index "partial" kiểu này vẫn có entry cho mọi dòng. Nó không nhỏ hơn, chỉ cho phép seek. Unique trên cột NULL thì đạt được "unique có điều kiện" vì MySQL cho phép nhiều NULL.

**Oracle: tận dụng việc không index entry toàn NULL**, nên đây là partial index thật:

```sql
CREATE INDEX idx_orders_pending ON orders (CASE WHEN status = 'PENDING' THEN created_at END);

-- Query phải dùng đúng biểu thức
SELECT id FROM orders
WHERE CASE WHEN status = 'PENDING' THEN created_at END >= SYSDATE - 7;

-- Unique có điều kiện: mỗi user tối đa một đơn PENDING
CREATE UNIQUE INDEX ux_orders_one_pending
  ON orders (CASE WHEN status = 'PENDING' THEN user_id END);
```

**SQL Server: computed column** cho expression index; filtered index cho partial. Ràng buộc: hàm deterministic, một số `SET` option (vd. `QUOTED_IDENTIFIER`, `ANSI_NULLS` ON) phải đúng khi tạo và khi ghi.

## 🧪 Thực hành (Lab)

**Bước 1: NULL trong unique**

```sql
SELECT count(*) FILTER (WHERE isbn IS NULL) AS null_isbn FROM books;   -- ~10.000

CREATE UNIQUE INDEX ux_books_isbn ON books (isbn);          -- thành công dù nhiều NULL

CREATE UNIQUE INDEX ux_books_isbn_nnd ON books (isbn) NULLS NOT DISTINCT;
-- ERROR:  could not create unique index "ux_books_isbn_nnd"
-- DETAIL:  Key (isbn)=(null) is duplicated.
```

**Bước 2: Constraint, ON CONFLICT**

```sql
ALTER TABLE users ADD CONSTRAINT users_email_key UNIQUE (email);
\d users      -- thấy "users_email_key" UNIQUE CONSTRAINT, btree (email)

INSERT INTO users (email, full_name, status, created_at)
VALUES ('user42@example.com', 'Dup', 'ACTIVE', now())
ON CONFLICT (email) DO NOTHING;                -- INSERT 0 0

-- Nhưng hoa thường khác nhau thì lọt qua constraint:
BEGIN;
INSERT INTO users (email, full_name, status, created_at)
VALUES ('USER42@example.com', 'Dup', 'ACTIVE', now());   -- INSERT 0 1 (!)
ROLLBACK;
```

**Bước 3: Expression index `lower(email)`**

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, full_name FROM users WHERE lower(email) = 'user10@example.com';
-- Seq Scan: users_email_key không giúp được, Filter: (lower(email) = ...)

CREATE UNIQUE INDEX ux_users_email_lower ON users (lower(email));

EXPLAIN (ANALYZE, BUFFERS)
SELECT id, full_name FROM users WHERE lower(email) = 'user10@example.com';
```

Mẫu (**minh họa**):

```
Index Scan using ux_users_email_lower on users  (cost=0.42..8.44 rows=1 width=19) (actual time=0.040..0.041 rows=1 loops=1)
  Index Cond: (lower(email) = 'user10@example.com'::text)
  Buffers: shared hit=4
```

```sql
INSERT INTO users (email, full_name, status, created_at)
VALUES ('USER42@example.com', 'Dup', 'ACTIVE', now());
-- ERROR:  duplicate key value violates unique constraint "ux_users_email_lower"
-- DETAIL:  Key (lower(email))=(user42@example.com) already exists.

-- Upsert dựa trên expression index
INSERT INTO users (email, full_name, status, created_at)
VALUES ('USER42@example.com', 'Dup', 'ACTIVE', now())
ON CONFLICT (lower(email)) DO NOTHING;         -- INSERT 0 0
```

**Bước 4: Partial index cho đơn PENDING**

```sql
CREATE INDEX idx_orders_status_created_at   ON orders (status, created_at);
CREATE INDEX idx_orders_pending_created_at  ON orders (created_at) WHERE status = 'PENDING';

SELECT relname, pg_size_pretty(pg_relation_size(oid)) AS size
FROM pg_class
WHERE relname IN ('idx_orders_status_created_at', 'idx_orders_pending_created_at');
-- vd. ~150 MB so với ~4–5 MB (minh họa)

EXPLAIN (ANALYZE, BUFFERS)
SELECT id, user_id, total, created_at FROM orders
WHERE status = 'PENDING'
ORDER BY created_at DESC LIMIT 20;
-- Planner chọn index nhỏ hơn: Index Scan Backward using idx_orders_pending_created_at
```

**Bước 5: Bẫy generic plan**

```sql
PREPARE pending_q(text) AS
  SELECT id FROM orders WHERE status = $1 ORDER BY created_at DESC LIMIT 20;

SET plan_cache_mode = force_custom_plan;
EXPLAIN EXECUTE pending_q('PENDING');    -- dùng idx_orders_pending_created_at

SET plan_cache_mode = force_generic_plan;
EXPLAIN EXECUTE pending_q('PENDING');    -- KHÔNG dùng được partial index (Index Cond: status = $1 trên index đầy đủ)

RESET plan_cache_mode;
DEALLOCATE pending_q;
```

Thử `DROP INDEX idx_orders_status_created_at;` rồi chạy lại với generic plan: không còn index nào phù hợp, plan quay về Seq Scan + Sort.

**Bước 6: Unique partial và dữ liệu vi phạm**

```sql
CREATE UNIQUE INDEX ux_orders_one_pending_per_user ON orders (user_id) WHERE status = 'PENDING';
-- ERROR:  could not create unique index ... Key (user_id)=(...) is duplicated.

SELECT user_id, count(*) FROM orders
WHERE status = 'PENDING'
GROUP BY user_id HAVING count(*) > 1
ORDER BY count(*) DESC LIMIT 5;
```

Dữ liệu ngẫu nhiên có nhiều user với hơn một đơn PENDING. Trong thực tế, trước khi thêm ràng buộc phải **làm sạch dữ liệu** (hủy bớt đơn cũ) rồi mới tạo index. Không làm sạch trong lab này.

**Bước 7: Expression index theo ngày**

```sql
CREATE INDEX idx_orders_created_date ON orders (date(created_at));
-- ERROR:  functions in index expression must be marked IMMUTABLE

CREATE INDEX idx_orders_created_date_utc ON orders (((created_at AT TIME ZONE 'UTC')::date));

EXPLAIN (ANALYZE, BUFFERS)
SELECT count(*) FROM orders
WHERE (created_at AT TIME ZONE 'UTC')::date = (now() AT TIME ZONE 'UTC')::date - 30;

-- So sánh: range trên cột gốc, dùng index thường
CREATE INDEX idx_orders_created_at ON orders (created_at);
EXPLAIN (ANALYZE, BUFFERS)
SELECT count(*) FROM orders
WHERE created_at >= date_trunc('day', now() AT TIME ZONE 'UTC') AT TIME ZONE 'UTC' - interval '30 days'
  AND created_at <  date_trunc('day', now() AT TIME ZONE 'UTC') AT TIME ZONE 'UTC' - interval '29 days';
```

Hai cách cho Buffers tương đương. Cách thứ hai dùng được một index chung cho mọi loại khoảng thời gian.

**Bước 8: Dọn dẹp**

```sql
ALTER TABLE users DROP CONSTRAINT IF EXISTS users_email_key;
DROP INDEX IF EXISTS ux_books_isbn, ux_users_email_lower,
    idx_orders_status_created_at, idx_orders_pending_created_at,
    idx_orders_created_date_utc, idx_orders_created_at;
RESET max_parallel_workers_per_gather;
```

## ⚠️ Lỗi thường gặp & Best practices

- ❌ **Tạo unique constraint rồi thêm index thường trên cùng cột** nên có hai index giống nhau. ✅ Constraint đã là index.
- ❌ **Kiểm tra trùng email bằng `SELECT` trước khi `INSERT`** ở tầng ứng dụng (race condition). ✅ Unique index + bắt lỗi duplicate key hoặc `ON CONFLICT`.
- ❌ **Unique `email` phân biệt hoa thường** cho phép `A@x.com` và `a@x.com` cùng tồn tại. ✅ `UNIQUE (lower(email))`, hoặc chuẩn hóa về chữ thường khi ghi.
- ❌ **Query `WHERE email ILIKE 'x'` hoặc `upper(email) = ...`** trong khi index trên `lower(email)`. ✅ Thống nhất một biểu thức trong toàn bộ code (repository/DAO).
- ❌ **Đánh dấu hàm tự viết là `IMMUTABLE` khi thật ra không phải** (phụ thuộc timezone, bảng khác, `now()`) để tạo được index. Index trả **kết quả sai** âm thầm. ✅ Chỉ đánh dấu IMMUTABLE khi đúng là như vậy.
- ❌ **Partial index với tham số trong prepared statement** nên rơi vào generic plan và không dùng được index. ✅ Viết literal cho điều kiện cố định của partial index.
- ❌ **SQL Server: unique trên cột nullable** chặn dòng NULL thứ hai. ✅ Filtered unique index `WHERE col IS NOT NULL`.
- ✅ Partial index rất hợp cho: hàng đợi job (`WHERE processed = false`), soft delete (`WHERE deleted_at IS NULL`), trạng thái hiếm (`PENDING`), loại trừ giá trị chiếm đa số (`WHERE country <> 'VN'`).

## 💼 Câu hỏi phỏng vấn

**1. Unique constraint và unique index khác nhau thế nào trong Postgres?**

<details><summary>Đáp án</summary>

Constraint là khái niệm logic, được cài bằng một unique index. Constraint hỗ trợ `DEFERRABLE`, `ON CONFLICT ON CONSTRAINT`, hiện trong `information_schema`. Unique index linh hoạt hơn: có thể partial (`WHERE`) hoặc expression (`lower(email)`), điều constraint không làm được. Cả hai đều chặn trùng và tăng tốc lookup.
</details>

**2. Cột unique có nhận nhiều NULL không?**

<details><summary>Đáp án</summary>

Postgres, MySQL, Oracle (index 1 cột): có, vì NULL không bằng NULL. Postgres 15+ có `NULLS NOT DISTINCT` để chỉ cho một NULL. SQL Server: unique constraint/index chỉ cho **một** NULL; muốn nhiều NULL thì dùng filtered unique index `WHERE col IS NOT NULL`.
</details>

**3. Partial index là gì, khi nào nên dùng?**

<details><summary>Đáp án</summary>

Index chỉ chứa các dòng thỏa một điều kiện `WHERE`. Dùng khi query luôn nhắm vào một tập con nhỏ (đơn PENDING, job chưa xử lý, bản ghi chưa xóa mềm), hoặc cần unique có điều kiện. Index nhỏ hơn, vừa cache, ghi rẻ hơn. Planner chỉ dùng khi chứng minh được điều kiện query suy ra điều kiện index.
</details>

**4. Vì sao partial index có thể không được dùng với prepared statement?**

<details><summary>Đáp án</summary>

Với generic plan, giá trị tham số chưa biết lúc lập plan, nên planner không chứng minh được `status = $1` suy ra `status = 'PENDING'`, và plan phải đúng với mọi giá trị. Giải pháp: dùng literal cho giá trị cố định, hoặc để Postgres dùng custom plan (`plan_cache_mode`). SQL Server có vấn đề tương tự với filtered index và parameterized query.
</details>

**5. Vì sao `CREATE INDEX ON orders (date(created_at))` báo lỗi với cột `timestamptz`?**

<details><summary>Đáp án</summary>

Ngày của một `timestamptz` phụ thuộc tham số `TimeZone` của session, nên hàm chỉ là STABLE, không IMMUTABLE. Postgres yêu cầu biểu thức index IMMUTABLE để giá trị trong index không bao giờ "lệch" khỏi dữ liệu. Sửa: cố định múi giờ `((created_at AT TIME ZONE 'UTC')::date)`, hoặc tốt hơn là query theo khoảng `created_at >= ... AND < ...` với index thường.
</details>

**6. Làm expression index trong MySQL thế nào?**

<details><summary>Đáp án</summary>

MySQL 8.0.13+ hỗ trợ functional key part: `CREATE INDEX i ON users ((LOWER(email)))` (hai lớp ngoặc). Trước đó (5.7) tạo generated column `email_lower ... AS (LOWER(email))` rồi index cột đó. Lưu ý collation mặc định của MySQL 8 không phân biệt hoa thường nên nhiều khi không cần `lower()`.
</details>

**7. Mô phỏng partial index trong Oracle như thế nào? Vì sao cách đó hiệu quả?**

<details><summary>Đáp án</summary>

Tạo function-based index trên biểu thức trả NULL cho các dòng không cần index, vd. `CASE WHEN status = 'PENDING' THEN created_at END`. Oracle không lưu entry B-tree mà mọi cột khóa đều NULL, nên index thực sự chỉ chứa dòng PENDING. Query phải dùng đúng biểu thức `CASE` đó. Cách tương tự với `UNIQUE` cho unique có điều kiện.
</details>

**8. Expression index có tốn gì thêm so với index thường?**

<details><summary>Đáp án</summary>

Biểu thức được tính lại mỗi lần INSERT và mỗi lần UPDATE cột liên quan (hàm đắt thì ghi chậm). Index chỉ dùng được cho query viết đúng biểu thức. Đổi lại, `ANALYZE` thu thập thống kê cho biểu thức, giúp planner ước lượng chính xác hơn.
</details>

## 🏋️ Bài tập

**Cơ bản**
1. Tạo unique index đảm bảo ISBN không trùng **sau khi bỏ dấu gạch và khoảng trắng** (gợi ý: `replace()` hoặc `regexp_replace()`, đều IMMUTABLE). Viết query tìm sách theo ISBN dạng `'978-0000012345'` dùng được index.
2. Tạo partial index cho users `WHERE status = 'BANNED'` (~2%). So sánh kích thước với index đầy đủ trên `status`.

**Trung bình**
3. Thiết kế index cho query `SELECT id, title FROM books WHERE lower(title) LIKE 'mastering sql 1%'`. Lưu ý collation (gợi ý: kết hợp expression và `text_pattern_ops`, Bài 2).
4. Viết DDL tương đương cho MySQL 8 và SQL Server của: (a) unique không phân biệt hoa thường trên `users.email`; (b) index cho đơn PENDING theo `created_at`.

**Nâng cao**
5. Hàng đợi gửi email: bảng `email_jobs(id bigint identity PK, payload jsonb, status text, run_at timestamptz, created_at timestamptz)` với 5 triệu dòng, 99,9% `status = 'DONE'`. Worker chạy `SELECT ... WHERE status = 'READY' AND run_at <= now() ORDER BY run_at LIMIT 100 FOR UPDATE SKIP LOCKED`. Tự sinh dữ liệu, thiết kế partial index, đo trước/sau và giải thích vì sao partial index đặc biệt hợp với hàng đợi.

## 🔗 Tài liệu tham khảo

- PostgreSQL: [Unique Indexes](https://www.postgresql.org/docs/current/indexes-unique.html) · [Partial Indexes](https://www.postgresql.org/docs/current/indexes-partial.html) · [Indexes on Expressions](https://www.postgresql.org/docs/current/indexes-expressional.html) · [CREATE INDEX](https://www.postgresql.org/docs/current/sql-createindex.html) · [INSERT ... ON CONFLICT](https://www.postgresql.org/docs/current/sql-insert.html) · [Function Volatility Categories](https://www.postgresql.org/docs/current/xfunc-volatility.html)
- MySQL: [CREATE INDEX (Functional Key Parts)](https://dev.mysql.com/doc/refman/8.0/en/create-index.html) · [Generated Columns](https://dev.mysql.com/doc/refman/8.0/en/create-table-generated-columns.html)
- SQL Server: [Create filtered indexes](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/create-filtered-indexes) · [Indexes on computed columns](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/indexes-on-computed-columns)
- Oracle: [Indexes and Index-Organized Tables](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/indexes-and-index-organized-tables.html)
- Use The Index, Luke: [Case-insensitive search](https://use-the-index-luke.com/sql/where-clause/functions/case-insensitive-search) · [Partial and Filtered Indexes](https://use-the-index-luke.com/sql/where-clause/partial-and-filtered-indexes)
