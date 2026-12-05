# Bài 1: Index là gì & DB đọc dữ liệu thế nào

> Chuyên đề: Database Index · [← Bài trước](../README.md) · [Roadmap](ROADMAP.md) · [Bài sau →](02-btree-index.md)

> **Bối cảnh:** API `GET /users?email=...` của bookstore chạy nhanh khi có vài nghìn user. Lên 1 triệu user, mỗi request mất gần 100 ms và CPU của DB tăng vọt. Lý do không nằm ở Java hay Spring mà ở cách DB **đọc dữ liệu từ đĩa**. Bài này giải thích DB lưu dữ liệu ra sao, vì sao full table scan đắt, index giúp gì và phải trả giá gì. Cuối bài ta dựng **lab dùng cho cả chuyên đề**: PostgreSQL 17 trong Docker với hàng triệu dòng dữ liệu.

## 🎯 Mục tiêu

- Hiểu **page/block**, **heap table**, **tuple** và `ctid`, tức cách một dòng nằm trên đĩa.
- Phân biệt **Seq Scan** (full table scan) và **Index Scan**, ước lượng được chi phí I/O của từng cách.
- Giải thích được đánh đổi của index: **đọc nhanh hơn, ghi chậm hơn, tốn chỗ hơn**.
- Nắm **selectivity** và **cardinality**, biết xem thống kê trong `pg_stats`.
- Dựng xong lab `pg-index` với CSDL `bookstore` (`seed.sql`) để dùng cho Bài 2–11.

## 🧰 Chuẩn bị

- Docker Desktop hoặc Docker Engine (xem [chuyên đề Docker](../03-docker/ROADMAP.md)).
- Khoảng **3 GB** đĩa trống và **2 GB RAM** cho container. Máy yếu dùng phương án **chia 10** ở cuối phần Lý thuyết.
- Biết SQL cơ bản (`SELECT`, `JOIN`, `GROUP BY`).

## 📚 Lý thuyết

### Page/block, heap table, cách dữ liệu nằm trên đĩa

DB không đọc từng dòng riêng lẻ từ đĩa. Đơn vị nhỏ nhất của mỗi lần đọc/ghi là **page** (PostgreSQL, SQL Server, InnoDB gọi là page; Oracle gọi là **block**). Postgres dùng page **8 KB**. Muốn đọc 1 dòng 80 byte, DB vẫn phải nạp nguyên page 8 KB chứa nó vào bộ nhớ (shared buffers).

Trong Postgres, bảng là một **heap**: tập các page mà dòng (tuple) được ghi vào chỗ nào còn trống, **không theo thứ tự** nào. Cấu trúc một heap page:

```
 Heap page 8 KB (PostgreSQL)
┌──────────────────────────────────────────────────────────┐
│ PageHeader (24 byte): LSN, checksum, pd_lower, pd_upper  │
├──────────────────────────────────────────────────────────┤
│ ItemId[1] ItemId[2] ItemId[3] ...   (line pointer, 4 B)  │ ──┐ mảng tăng dần
│                    ↓                                     │   │
│                (free space)                              │   │
│                    ↑                                     │   │
│        ... Tuple 3 │ Tuple 2 │ Tuple 1                   │ ◄─┘ tuple ghi từ cuối page
├──────────────────────────────────────────────────────────┤
│ Special space (heap: rỗng; index page: dùng cho con trỏ) │
└──────────────────────────────────────────────────────────┘
```

Mỗi tuple có địa chỉ vật lý **`ctid` = (số block, số thứ tự line pointer)**. Đây là thứ mà index của Postgres lưu để trỏ về dòng (gọi là **TID**):

```sql
SELECT ctid, id, email FROM users ORDER BY id LIMIT 3;
--  ctid  | id |       email
-- -------+----+-------------------
--  (0,1) |  1 | user1@example.com
--  (0,2) |  2 | user2@example.com
--  (0,3) |  3 | user3@example.com
```

Kích thước bảng tính bằng page:

```sql
SELECT relname, relpages, reltuples::bigint,
       pg_size_pretty(pg_relation_size(oid)) AS heap_size
FROM pg_class
WHERE relname IN ('users', 'orders');
```

> `relpages` và `reltuples` là **ước lượng**, được cập nhật bởi `VACUUM`/`ANALYZE`. Planner dùng chính các con số này để tính cost.

### Full table scan vs index scan: chi phí I/O

**Full table scan** (Postgres gọi là **Seq Scan**) đọc **mọi page** của bảng theo thứ tự, kiểm tra từng dòng với điều kiện `WHERE`. Đọc tuần tự rẻ trên mỗi page (đĩa và OS đọc trước được) nhưng tổng số page lớn.

**Index scan** đi theo cây index để tìm TID khớp điều kiện (vài page), rồi nhảy đến đúng heap page chứa dòng (**random I/O**).

```
 Seq Scan: đọc hết N page                 Index Scan: vài page index + k page heap
 ┌───┬───┬───┬───┬───┬─────┬───┐           root ─► branch ─► leaf ──TID──┐
 │ 0 │ 1 │ 2 │ 3 │ 4 │ ... │ N │                                        ▼
 └───┴───┴───┴───┴───┴─────┴───┘           ┌───┬───┬───┬───┬─────┬───┐
   ──────────── đọc tuần tự ──────►        │   │   │ ▓ │   │ ... │   │  heap
                                           └───┴───┴───┴───┴─────┴───┘
```

Planner của Postgres ước lượng chi phí bằng các tham số (đơn vị tùy ý, không phải ms):

| Tham số | Mặc định | Ý nghĩa |
|---|---|---|
| `seq_page_cost` | 1.0 | đọc 1 page tuần tự |
| `random_page_cost` | 4.0 | đọc 1 page ngẫu nhiên (SSD thường hạ xuống ~1.1) |
| `cpu_tuple_cost` | 0.01 | xử lý 1 dòng |
| `cpu_index_tuple_cost` | 0.005 | xử lý 1 entry index |
| `cpu_operator_cost` | 0.0025 | thực thi 1 toán tử/hàm (vd. so sánh `=`) |

Ví dụ: bảng `users` có ~11.236 page, 1.000.000 dòng. Cost Seq Scan với `WHERE email = ...`:

```
cost = relpages × seq_page_cost + reltuples × (cpu_tuple_cost + cpu_operator_cost)
     = 11236 × 1.0 + 1000000 × (0.01 + 0.0025)
     = 11236 + 12500 = 23736
```

Còn Index Scan tìm 1 dòng chỉ cần khoảng 3–4 page index + 1 page heap, cost cỡ **8–9**. Chênh lệch hàng nghìn lần. Nhưng khi điều kiện khớp **rất nhiều dòng** (vd. 70% bảng), Index Scan phải nhảy ngẫu nhiên tới gần như mọi page, có khi nhiều lần cho cùng một page, nên Seq Scan lại rẻ hơn. Đó là lý do **có index chưa chắc đã dùng index**. Ở giữa hai cách này Postgres còn có **Bitmap Index Scan + Bitmap Heap Scan**: gom TID lại, sắp theo số block rồi đọc heap theo thứ tự (chi tiết ở [Bài 8](08-execution-plan.md)).

Kết quả `EXPLAIN (ANALYZE, BUFFERS)` mẫu (**số liệu minh họa**, đã tắt parallel cho dễ đọc):

```
Seq Scan on users  (cost=0.00..23736.00 rows=1 width=62) (actual time=41.210..83.954 rows=1 loops=1)
  Filter: (email = 'user500000@example.com'::text)
  Rows Removed by Filter: 999999
  Buffers: shared hit=2112 read=9124
Planning Time: 0.095 ms
Execution Time: 83.981 ms
```

- `Buffers: shared hit` là số page đã có sẵn trong shared buffers; `read` là số page phải lấy từ OS/đĩa. Tổng `hit + read` ≈ `relpages`: đọc toàn bộ bảng.
- `Rows Removed by Filter: 999999` nghĩa là đọc 1 triệu dòng để lấy 1 dòng.

> Từ **PostgreSQL 18**, `EXPLAIN ANALYZE` tự bật `BUFFERS` và `rows` có thể hiển thị số thập phân. Chuyên đề dùng PG 17 nên luôn ghi rõ `(ANALYZE, BUFFERS)`.

### Index như "mục lục sách": đánh đổi đọc nhanh / ghi chậm

Index là một **cấu trúc dữ liệu riêng**, tách khỏi bảng, lưu **giá trị khóa đã sắp xếp + con trỏ về dòng**. Giống mục lục cuối sách: muốn tìm "B-Tree" thì tra mục lục ra trang 142 rồi lật thẳng tới đó, khỏi đọc cả cuốn.

```
 Index trên users(email) — đã sắp xếp           Heap users — không theo thứ tự
 ┌──────────────────────────┬────────┐          ┌───────────────────────────────┐
 │ User10@Example.com       │ (0,10) │ ───────► │ page 0: id=1..89              │
 │ User100@Example.com      │ (1,11) │          │ page 1: id=90..178            │
 │ ...                      │  ...   │          │ ...                           │
 │ user500000@example.com   │(5617,…)│ ───────► │ page 5617: id=..500000..      │
 └──────────────────────────┴────────┘          └───────────────────────────────┘
```

Index có giá của nó:

| Lợi | Hại |
|---|---|
| `WHERE`, `JOIN`, `ORDER BY`, `MIN/MAX` nhanh hơn nhiều bậc | Mỗi `INSERT` phải ghi thêm vào **mọi** index của bảng |
| Đảm bảo `UNIQUE` | `UPDATE` cột có index phải cập nhật index (Postgres mất HOT update, xem [Bài 10](10-index-maintenance.md)) |
| Có thể trả kết quả mà không cần đọc bảng (covering, [Bài 5](05-covering-index.md)) | Tốn đĩa và RAM (index cạnh tranh shared buffers với bảng) |
| | Thêm WAL, backup to hơn, replication chậm hơn |

Quy tắc: **tạo index cho query thực sự chạy**, không tạo "cho chắc".

**So sánh tổ chức lưu trữ & index mặc định của 4 hệ quản trị:**

| Khía cạnh | PostgreSQL | MySQL (InnoDB) | SQL Server | Oracle |
|---|---|---|---|---|
| Page/block mặc định | 8 KB | 16 KB (`innodb_page_size`) | 8 KB | 8 KB (`DB_BLOCK_SIZE`, tạo DB mới chọn được) |
| Tổ chức bảng mặc định | Heap | Clustered theo PK | Heap; có clustered index thì theo khóa clustered (PK mặc định là clustered) | Heap; tùy chọn IOT |
| Con trỏ từ index về dòng | TID `(block, offset)` | Giá trị PK | RID (heap) hoặc clustered key | ROWID |
| Index mặc định của `CREATE INDEX` | B-tree | B+tree | B+tree (rowstore) | B*-tree |
| Xem plan | `EXPLAIN (ANALYZE, BUFFERS)` | `EXPLAIN ANALYZE` (8.0.18+) | Actual Execution Plan, `SET STATISTICS IO ON` | `DBMS_XPLAN.DISPLAY_CURSOR` |

### Selectivity & cardinality

- **Cardinality của cột**: số giá trị **khác nhau** (distinct). `users.email` có cardinality ≈ số dòng (cao); `orders.status` chỉ có 4 giá trị (thấp).
- **Selectivity của điều kiện**: tỉ lệ số dòng khớp so với tổng số dòng. `email = 'x'` có selectivity 1/1.000.000 (rất **chọn lọc**). `status = 'SHIPPED'` có selectivity 0,7 (kém chọn lọc).

> Lưu ý thuật ngữ: trong execution plan, "cardinality" thường chỉ **số dòng ước lượng** một node trả về (`rows=` trong `EXPLAIN`). Đọc tài liệu cần để ý ngữ cảnh.

Index hiệu quả khi điều kiện **chọn lọc** (lấy ít dòng). Ngưỡng cụ thể tùy bảng, độ rộng dòng, mức sắp xếp vật lý (correlation, [Bài 3](03-clustered-nonclustered.md)) và cấu hình; tạm nhớ: vài phần trăm trở xuống thì index thường có lợi, vài chục phần trăm thì Seq Scan thường thắng.

Planner biết selectivity nhờ **thống kê** do `ANALYZE` thu thập, xem qua view `pg_stats`:

```sql
SELECT attname, n_distinct, most_common_vals, most_common_freqs, correlation
FROM pg_stats
WHERE tablename = 'orders' AND attname IN ('status', 'user_id', 'created_at');
```

Kết quả mẫu (**minh họa**):

```
  attname   | n_distinct |          most_common_vals          |        most_common_freqs         | correlation
------------+------------+------------------------------------+----------------------------------+-------------
 status     |          4 | {SHIPPED,PAID,CANCELLED,PENDING}   | {0.7003,0.1498,0.1199,0.0300}    |   0.0123
 user_id    |  -0.19     |                                    |                                  |   0.0017
 created_at |         -1 |                                    |                                  |   1
```

- `n_distinct` dương là số giá trị distinct; **âm** là tỉ lệ so với số dòng (`-1` = mọi giá trị đều khác nhau).
- `most_common_vals/freqs` (MCV) cho biết `PENDING` chiếm ~3%, nên planner biết `status = 'PENDING'` chọn lọc còn `status = 'SHIPPED'` thì không.
- `correlation` gần 1 nghĩa là thứ tự vật lý khớp thứ tự giá trị (sẽ dùng ở Bài 3).

### Chuẩn bị lab: Postgres trong Docker + sinh dữ liệu triệu dòng

Toàn bộ chuyên đề dùng **một** container và **một** schema:

```bash
docker run -d --name pg-index -e POSTGRES_PASSWORD=secret -e POSTGRES_DB=bookstore -p 5432:5432 postgres:17
docker exec -it pg-index psql -U postgres -d bookstore
```

Schema `bookstore`:

```
 authors (10.000)        books (200.000)                 users (1.000.000)
 ┌──────────────┐        ┌──────────────────────┐        ┌──────────────────┐
 │ id  PK       │◄───────│ author_id  FK        │        │ id  PK           │
 │ name         │        │ id  PK               │        │ email            │
 │ country      │        │ title, category      │        │ full_name        │
 └──────────────┘        │ price, published_at  │        │ status           │
                         │ isbn, attributes     │        │ created_at       │
                         └──────────▲───────────┘        └────────▲─────────┘
                                    │ book_id FK                  │ user_id FK
                         ┌──────────┴───────────┐        ┌────────┴─────────┐
                         │ order_items (~12,5tr)│ order_ │ orders (5 triệu) │
                         │ PK(order_id,book_id) │──id───►│ id PK, status    │
                         │ quantity, unit_price │  FK    │ total, created_at│
                         └──────────────────────┘        └──────────────────┘
```

Tạo file **`seed.sql`** trên máy host với nội dung sau:

```sql
-- seed.sql: CSDL bookstore cho chuyên đề Database Index (PostgreSQL 17)
-- Quy mô đầy đủ: psql -U postgres -d bookstore -f /seed.sql
-- Máy yếu (chia 10): psql -U postgres -d bookstore -v scale=10 -f /seed.sql

\set ON_ERROR_STOP on
\timing on

\if :{?scale}
\else
  \set scale 1
\endif

SELECT 10000   / :scale AS n_authors,
       200000  / :scale AS n_books,
       1000000 / :scale AS n_users,
       5000000 / :scale AS n_orders
\gset

\echo 'authors =' :n_authors ', books =' :n_books ', users =' :n_users ', orders =' :n_orders

SET maintenance_work_mem = '512MB';
SELECT setseed(0.42);  -- dữ liệu gần như lặp lại được giữa các lần chạy

DROP TABLE IF EXISTS order_items, orders, users, books, authors CASCADE;

CREATE TABLE authors (
    id      bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name    text NOT NULL,
    country text
);

CREATE TABLE books (
    id           bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title        text NOT NULL,
    author_id    bigint NOT NULL,
    category     text NOT NULL,
    price        numeric(10,2) NOT NULL,
    published_at date,
    isbn         text,
    attributes   jsonb
);

CREATE TABLE users (
    id         bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email      text NOT NULL,
    full_name  text NOT NULL,
    status     text NOT NULL,
    created_at timestamptz NOT NULL
);

CREATE TABLE orders (
    id         bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    user_id    bigint NOT NULL,
    status     text NOT NULL
               CHECK (status IN ('PENDING', 'PAID', 'SHIPPED', 'CANCELLED')),
    total      numeric(12,2) NOT NULL,
    created_at timestamptz NOT NULL
);

CREATE TABLE order_items (
    order_id   bigint NOT NULL,
    book_id    bigint NOT NULL,
    quantity   int NOT NULL,
    unit_price numeric(10,2) NOT NULL
);

-- 1) authors
INSERT INTO authors (name, country)
SELECT 'Author ' || g,
       (ARRAY['VN','US','GB','JP','FR','DE','KR','CN'])[1 + floor(random() * 8)::int]
FROM generate_series(1, :n_authors) AS g;

-- 2) books: 30% Technology, 2% published_at NULL, 5% isbn NULL
INSERT INTO books (title, author_id, category, price, published_at, isbn, attributes)
SELECT
    (ARRAY['Effective','Modern','Practical','Clean','Deep','Mastering','Learning','Advanced'])
        [1 + floor(random() * 8)::int]
    || ' ' ||
    (ARRAY['Java','SQL','Docker','Kubernetes','Spring','Python','Algorithms','Design'])
        [1 + floor(random() * 8)::int]
    || ' ' || g,
    1 + floor(random() * :n_authors)::bigint,
    (ARRAY['Technology','Technology','Technology','Fiction','Fiction',
           'Science','History','Business','Children','Comics'])[1 + floor(random() * 10)::int],
    round((5 + random() * 95)::numeric, 2),
    CASE WHEN random() < 0.02 THEN NULL
         ELSE DATE '1990-01-01' + floor(random() * 13000)::int END,
    CASE WHEN random() < 0.05 THEN NULL
         ELSE '978' || lpad(g::text, 10, '0') END,
    jsonb_build_object(
        'pages',     100 + floor(random() * 900)::int,
        'language',  (ARRAY['vi','en','en','en','fr','ja'])[1 + floor(random() * 6)::int],
        'hardcover', random() < 0.3,
        'tags',      jsonb_build_array(
                         (ARRAY['bestseller','new','classic','sale'])[1 + floor(random() * 4)::int])
    )
FROM generate_series(1, :n_books) AS g;

-- 3) users: 10% email viết hoa (cho bài expression index), 90% ACTIVE
--    created_at tăng dần theo id (giống thực tế: user đăng ký theo thời gian)
WITH src AS MATERIALIZED (
    SELECT g, random() AS r FROM generate_series(1, :n_users) AS g
)
INSERT INTO users (email, full_name, status, created_at)
SELECT
    CASE WHEN g % 10 = 0 THEN 'User' || g || '@Example.com'
         ELSE 'user' || g || '@example.com' END,
    'User ' || g,
    CASE WHEN r < 0.90 THEN 'ACTIVE'
         WHEN r < 0.98 THEN 'INACTIVE'
         ELSE 'BANNED' END,
    now() - interval '1826 days' + (g::float8 / :n_users) * interval '1826 days'
FROM src;

-- 4) orders: status lệch 70% SHIPPED, 15% PAID, 12% CANCELLED, 3% PENDING
--    created_at tăng dần theo id (correlation ≈ 1), trải đều 1800 ngày tính đến lúc chạy seed
WITH src AS MATERIALIZED (
    SELECT g, random() AS r FROM generate_series(1, :n_orders) AS g
)
INSERT INTO orders (user_id, status, total, created_at)
SELECT
    1 + floor(random() * :n_users)::bigint,
    CASE WHEN r < 0.70 THEN 'SHIPPED'
         WHEN r < 0.85 THEN 'PAID'
         WHEN r < 0.97 THEN 'CANCELLED'
         ELSE 'PENDING' END,
    round((10 + random() * 490)::numeric, 2),
    now() - interval '1800 days'
        + (g::float8 / :n_orders) * interval '1800 days'
        - random() * interval '1 hour'
FROM src;

-- 5) order_items: mỗi đơn 1–4 dòng (trung bình 2,5 → ~12,5 triệu dòng)
--    book_id = (base + i*7919) % n_books + 1 → không trùng trong cùng đơn
WITH o AS MATERIALIZED (
    SELECT id,
           floor(random() * :n_books)::bigint AS base,
           1 + floor(random() * 4)::int       AS n_items
    FROM orders
)
INSERT INTO order_items (order_id, book_id, quantity, unit_price)
SELECT o.id,
       (o.base + i * 7919) % :n_books + 1,
       1 + floor(random() * 3)::int,
       round((5 + random() * 95)::numeric, 2)
FROM o
CROSS JOIN LATERAL generate_series(1, o.n_items) AS i;

-- 6) Ràng buộc thêm SAU khi nạp dữ liệu (nhanh hơn nhiều so với kiểm tra từng dòng)
ALTER TABLE order_items ADD PRIMARY KEY (order_id, book_id);
ALTER TABLE books       ADD CONSTRAINT books_author_fk      FOREIGN KEY (author_id) REFERENCES authors (id);
ALTER TABLE orders      ADD CONSTRAINT orders_user_fk       FOREIGN KEY (user_id)   REFERENCES users (id);
ALTER TABLE order_items ADD CONSTRAINT order_items_order_fk FOREIGN KEY (order_id)  REFERENCES orders (id);
ALTER TABLE order_items ADD CONSTRAINT order_items_book_fk  FOREIGN KEY (book_id)   REFERENCES books (id);

-- 7) Thu thập thống kê + cập nhật visibility map (cần cho index-only scan ở Bài 5)
VACUUM (ANALYZE) authors, books, users, orders, order_items;

-- 8) Tổng kết
SELECT c.relname,
       c.reltuples::bigint                          AS rows_est,
       pg_size_pretty(pg_relation_size(c.oid))       AS heap,
       pg_size_pretty(pg_indexes_size(c.oid))        AS indexes
FROM pg_class c
JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE n.nspname = 'public' AND c.relkind = 'r'
ORDER BY pg_relation_size(c.oid) DESC;
```

Chạy script (lệnh dùng được cả trên PowerShell lẫn bash):

```bash
docker cp seed.sql pg-index:/seed.sql
docker exec -it pg-index psql -U postgres -d bookstore -f /seed.sql
# Máy yếu: chia 10 quy mô (1.000 authors, 20.000 books, 100.000 users, 500.000 orders)
docker exec -it pg-index psql -U postgres -d bookstore -v scale=10 -f /seed.sql
```

> ⏱️ Bản đầy đủ mất **khoảng 3–10 phút** tùy CPU/đĩa (con số ước lượng), tốn ~2 GB đĩa. Bản `scale=10` chỉ mất vài chục giây. Với bản chia 10, các số liệu trong bài sẽ nhỏ hơn tương ứng nhưng xu hướng trước/sau khi có index vẫn giống.

> ⚠️ **Nếu dùng bản `scale=10`:** một số lab dùng id cố định như `users.id = 424242` hay `orders.id = 2500000` hoặc `4200000`. Với dữ liệu chia 10, các id này không tồn tại, nên hãy **chia id cho 10** (ví dụ `424242` → `42424`, `2500000` → `250000`).

Một số điểm cố ý trong dữ liệu:

- **Chỉ có index của PRIMARY KEY.** Postgres **không** tự tạo index cho foreign key (`books.author_id`, `orders.user_id`, ...), đó là chủ đề của [Bài 10](10-index-maintenance.md).
- `orders.status` **lệch** (PENDING 3%), `orders.created_at` và `users.created_at` **tăng theo id** (correlation ≈ 1), còn `orders.user_id`, `books.author_id` **ngẫu nhiên** (correlation ≈ 0).
- `orders.created_at` trải đều **1800 ngày (~5 năm) tính lùi từ lúc chạy seed**; `users.created_at` trải 1826 ngày. Nhờ vậy các query dạng `created_at > now() - interval '30 days'` luôn có dữ liệu. Nếu seed đã chạy từ lâu, chạy lại `seed.sql` hoặc thay `now()` bằng `(SELECT max(created_at) FROM orders)`. Các ví dụ dùng ngày cố định (vd. `'2024-03-01'`) chỉ cần nằm trong khoảng 5 năm đó.
- 10% email viết hoa (`User10@Example.com`), 2% `published_at` NULL, 5% `isbn` NULL: dùng cho Bài 2 và Bài 6.
- `orders.total` và `order_items.unit_price` sinh ngẫu nhiên độc lập, **không khớp** nhau. Đây là dữ liệu học index, không phải dữ liệu kế toán.

**Quy ước cho các bài sau:** tên index theo dạng `idx_<bảng>_<cột>`; cuối mỗi lab **xóa các index vừa tạo** để bài sau bắt đầu lại từ trạng thái "chỉ có PK". Muốn làm lại từ đầu thì chạy lại `seed.sql`.

## 🧪 Thực hành (Lab)

**Bước 1: Dựng lab** theo hướng dẫn ở mục trên rồi kết nối psql:

```bash
docker exec -it pg-index psql -U postgres -d bookstore
```

**Bước 2: Xem kích thước và index hiện có**

```sql
\dt+
\di+
SELECT relname, relpages, reltuples::bigint FROM pg_class
WHERE relname IN ('users', 'orders', 'order_items');
```

**Bước 3: Đo truy vấn chưa có index.** Tắt parallel query để plan dễ đọc (chỉ trong session này):

```sql
\timing on
SET max_parallel_workers_per_gather = 0;

EXPLAIN (ANALYZE, BUFFERS)
SELECT id, full_name FROM users WHERE email = 'user500000@example.com';
```

Kết quả gần giống mẫu `Seq Scan ... Rows Removed by Filter: 999999` ở phần Lý thuyết. Ghi lại `Execution Time` và `Buffers`.

**Bước 4: Tạo index rồi đo lại**

```sql
CREATE INDEX idx_users_email ON users (email);
SELECT pg_size_pretty(pg_relation_size('idx_users_email'));   -- vd. ~ 39 MB (minh họa)

EXPLAIN (ANALYZE, BUFFERS)
SELECT id, full_name FROM users WHERE email = 'user500000@example.com';
```

Mẫu (**minh họa**):

```
Index Scan using idx_users_email on users  (cost=0.42..8.44 rows=1 width=19) (actual time=0.031..0.032 rows=1 loops=1)
  Index Cond: (email = 'user500000@example.com'::text)
  Buffers: shared hit=4
Planning Time: 0.120 ms
Execution Time: 0.048 ms
```

Từ Seq Scan đọc ~11.236 page (~80 ms) xuống Index Scan đọc **4 page** (3 page index + 1 page heap, < 0,1 ms). Số liệu minh họa, máy bạn sẽ khác.

**Bước 5: Selectivity quyết định planner có dùng index không**

```sql
CREATE INDEX idx_orders_status ON orders (status);

EXPLAIN (ANALYZE, BUFFERS) SELECT count(*) FROM orders WHERE status = 'PENDING';
EXPLAIN (ANALYZE, BUFFERS) SELECT count(*) FROM orders WHERE status = 'SHIPPED';
```

Bạn sẽ thấy `PENDING` (3%) dùng index (thường là `Bitmap Index Scan` hoặc `Index Only Scan`), còn `SHIPPED` (70%) dùng `Seq Scan` dù đã có index. Planner đang làm **đúng**.

**Bước 6: Đo chi phí ghi**

```sql
CREATE TABLE users_copy (LIKE users);

INSERT INTO users_copy SELECT * FROM users WHERE id <= 300000;   -- ghi lại thời gian (0 index)
TRUNCATE users_copy;

CREATE INDEX ON users_copy (email);
CREATE INDEX ON users_copy (created_at);
CREATE INDEX ON users_copy (status, created_at);

INSERT INTO users_copy SELECT * FROM users WHERE id <= 300000;   -- ghi lại thời gian (3 index)
```

> `CREATE TABLE ... (LIKE users)` chép cột nhưng **không** chép identity, PK hay index, nên `INSERT ... SELECT *` chèn được cả cột `id`.

Thường thời gian insert tăng rõ rệt (có thể gấp 2–3 lần, **minh họa**) khi có 3 index.

**Bước 7: Dọn dẹp** (để Bài 2 bắt đầu từ trạng thái chỉ có PK)

```sql
DROP TABLE users_copy;
DROP INDEX IF EXISTS idx_users_email, idx_orders_status;
RESET max_parallel_workers_per_gather;
```

## ⚠️ Lỗi thường gặp & Best practices

- ❌ **Đo một lần rồi kết luận.** Lần chạy đầu thường đọc từ đĩa (`read=`), lần sau từ cache (`hit=`). ✅ Chạy 2–3 lần, so sánh cả **Buffers** chứ không chỉ thời gian.
- ❌ **Dùng `EXPLAIN ANALYZE` với `UPDATE/DELETE` trên dữ liệu thật.** `ANALYZE` **thực thi** câu lệnh. ✅ Bọc trong `BEGIN; ... ROLLBACK;`.
- ❌ **Quên `ANALYZE` sau khi nạp nhiều dữ liệu** nên planner ước lượng sai. ✅ `seed.sql` đã chạy `VACUUM (ANALYZE)`; với dữ liệu thật thì autovacuum lo, nhưng sau bulk load nên chạy tay.
- ❌ **Tạo index cho mọi cột "phòng khi cần".** ✅ Tạo theo query thực tế, đo trước/sau, gỡ index không dùng ([Bài 10](10-index-maintenance.md)).
- ❌ **Nghĩ rằng có index thì DB phải dùng.** ✅ Selectivity thấp hoặc bảng nhỏ thì Seq Scan là lựa chọn đúng.
- ⚠️ **Lỗi `could not resize shared memory segment ... No space left on device`** khi chạy query song song trong Docker: `/dev/shm` mặc định của container chỉ 64 MB. ✅ Tạo lại container, thêm `--shm-size=1g` vào lệnh `docker run`.
- ✅ Lab dùng `-p 5432:5432`; nếu máy đã có Postgres chiếm cổng 5432, đổi thành `-p 5433:5432` (kết nối qua `docker exec` thì không bị ảnh hưởng).

## 💼 Câu hỏi phỏng vấn

**1. Page (block) là gì và vì sao nó quan trọng khi nói về index?**

<details><summary>Đáp án</summary>

Page là đơn vị I/O nhỏ nhất (Postgres 8 KB, InnoDB 16 KB). DB đọc/ghi theo page, không theo dòng. Chi phí truy vấn vì thế gần như tỉ lệ với **số page phải chạm tới**. Index giảm số page cần đọc: thay vì đọc cả nghìn page của bảng, chỉ đọc vài page của cây index và đúng những heap page chứa kết quả.
</details>

**2. Heap table là gì? `ctid` là gì?**

<details><summary>Đáp án</summary>

Heap table là bảng mà dòng được ghi vào chỗ trống bất kỳ, không theo thứ tự khóa (mặc định ở Postgres, Oracle, SQL Server khi không có clustered index). `ctid` là địa chỉ vật lý `(block, offset)` của một phiên bản dòng trong Postgres; index B-tree lưu TID để trỏ về heap. `ctid` thay đổi khi `UPDATE` (Postgres tạo phiên bản dòng mới) hoặc `VACUUM FULL`/`CLUSTER`, nên không dùng làm định danh lâu dài.
</details>

**3. Khi nào Seq Scan nhanh hơn Index Scan?**

<details><summary>Đáp án</summary>

Khi điều kiện khớp tỉ lệ lớn dòng (selectivity kém), khi bảng nhỏ (vài page), hoặc khi cần gần như toàn bộ bảng (aggregate cả bảng). Index Scan phải làm random I/O tới heap cho từng dòng, có thể đọc lại cùng một page nhiều lần; Seq Scan đọc tuần tự mỗi page đúng một lần. Ngưỡng phụ thuộc `random_page_cost`, correlation và độ rộng dòng.
</details>

**4. Phân biệt selectivity và cardinality.**

<details><summary>Đáp án</summary>

Cardinality (của cột) là số giá trị distinct. Selectivity (của một điều kiện) là tỉ lệ dòng khớp/tổng số dòng; giá trị càng nhỏ thì càng chọn lọc. Cột cardinality cao (email) thường cho điều kiện `=` có selectivity tốt. Cột cardinality thấp (status) vẫn có thể chọn lọc với giá trị hiếm (`PENDING` 3%) nhưng không với giá trị phổ biến (`SHIPPED` 70%). Trong plan, "cardinality" còn được dùng để chỉ số dòng ước lượng.
</details>

**5. Index làm chậm ghi như thế nào?**

<details><summary>Đáp án</summary>

Mỗi `INSERT` phải chèn entry vào mọi index (tìm vị trí trong cây, có thể tách page), sinh thêm WAL. `UPDATE` cột có index phải thêm entry mới; ở Postgres, nếu cột bị update nằm trong bất kỳ index nào thì không được HOT update, nên mọi index đều phải thêm entry. `DELETE` để lại entry chết cần VACUUM dọn. Ngoài ra index chiếm đĩa và cạnh tranh RAM cache với dữ liệu.
</details>

**6. Planner biết `status = 'PENDING'` chỉ chiếm 3% bằng cách nào?**

<details><summary>Đáp án</summary>

Nhờ thống kê do `ANALYZE` (hoặc autovacuum) thu thập: danh sách giá trị phổ biến (MCV) kèm tần suất, histogram, `n_distinct`, `null_frac`, `correlation`, xem được qua `pg_stats`. Thống kê cũ hoặc thiếu dẫn tới ước lượng sai và chọn plan sai.
</details>

**7. Vì sao Postgres không tự tạo index cho foreign key?**

<details><summary>Đáp án</summary>

Postgres chỉ bắt buộc phía được tham chiếu (PK/UNIQUE) có index. Index phía tham chiếu (cột FK) không cần cho tính đúng đắn và tốn chi phí ghi, nên để người thiết kế tự quyết. Tuy vậy nên tạo index cho FK nếu hay JOIN theo nó hoặc có `DELETE/UPDATE` trên bảng cha (nếu không, mỗi lần xóa dòng cha phải quét cả bảng con). MySQL InnoDB thì tự tạo index cho FK nếu chưa có.
</details>

## 🏋️ Bài tập

**Cơ bản**
1. Dùng `pg_class` cho biết `orders` và `order_items` có bao nhiêu page. Tính tay cost Seq Scan của `SELECT * FROM orders WHERE total > 499` theo công thức ở bài, rồi so với `EXPLAIN` (nhớ tắt parallel).
2. Chạy `SELECT ctid, id FROM orders WHERE id IN (1, 2, 500000);` và giải thích ý nghĩa từng `ctid`.

**Trung bình**
3. Tạo index trên `orders (created_at)`. Thử `WHERE created_at >= now() - interval '1 day'`, `'30 days'`, `'365 days'`, `'1000 days'`. Ghi lại node plan và Buffers cho từng trường hợp; từ khoảng nào planner chuyển sang Seq Scan? Dọn index sau khi xong.
4. Dùng `pg_stats` lấy `null_frac` của `books.published_at` và `books.isbn`. So với tỉ lệ đã đặt trong `seed.sql`.

**Nâng cao**
5. Đặt `SET random_page_cost = 1.1;` (giả lập SSD) rồi lặp lại bài 3. Ngưỡng chuyển sang Seq Scan thay đổi thế nào, vì sao? Viết 3–5 câu giải thích dựa trên công thức cost.

## 🔗 Tài liệu tham khảo

- PostgreSQL: [Database Page Layout](https://www.postgresql.org/docs/current/storage-page-layout.html) · [Indexes](https://www.postgresql.org/docs/current/indexes.html) · [Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html) · [Statistics Used by the Planner](https://www.postgresql.org/docs/current/planner-stats.html) · [pg_stats](https://www.postgresql.org/docs/current/view-pg-stats.html) · [Planner Cost Constants](https://www.postgresql.org/docs/current/runtime-config-query.html)
- MySQL: [InnoDB Physical Structure](https://dev.mysql.com/doc/refman/8.0/en/innodb-physical-structure.html) · [How MySQL Uses Indexes](https://dev.mysql.com/doc/refman/8.0/en/mysql-indexes.html)
- SQL Server: [Index architecture and design guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide)
- Oracle: [Indexes and Index-Organized Tables](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/indexes-and-index-organized-tables.html)
- [Use The Index, Luke: Anatomy of an Index](https://use-the-index-luke.com/sql/anatomy)
