# Bài 8: Đọc Execution Plan ⭐

> Chuyên đề: Database Index · [← Bài trước](07-special-index-types.md) · [Roadmap](ROADMAP.md) · [Bài sau →](09-index-pitfalls.md)

> **Bối cảnh:** "Thêm index đi" là câu trả lời phản xạ khi query chậm — nhưng thêm index **nào**, vào **cột nào**, và làm sao biết nó **có được dùng**? Câu trả lời nằm trong **execution plan**: bản kế hoạch mà optimizer chọn để chạy câu SQL. Đọc được plan là kỹ năng phân biệt người "đoán" với người "đo". Từ bài này trở đi, mọi quyết định về index đều bắt đầu bằng `EXPLAIN (ANALYZE, BUFFERS)`.

## 🎯 Mục tiêu

- Phân biệt `EXPLAIN` (ước lượng) và `EXPLAIN (ANALYZE, BUFFERS)` (chạy thật, đo thật).
- Đọc được cây plan: thứ tự thực thi, các node scan (Seq/Index/Index Only/Bitmap).
- Hiểu `cost`, `rows` ước lượng vs `actual rows`, `loops`, `Buffers`.
- Nhận diện 3 thuật toán join: Nested Loop, Hash Join, Merge Join và khi nào mỗi loại tốt.
- Dùng công cụ: explain.depesz.com, `auto_explain`, `pg_stat_statements`; biết lệnh tương đương ở MySQL, SQL Server, Oracle.

## 🧰 Chuẩn bị

- Container `pg-index` và dữ liệu `bookstore`: chạy `seed.sql` ở [Bài 1](01-index-fundamentals.md).

```bash
docker exec -it pg-index psql -U postgres -d bookstore
```

- Các bài trước có thể đã tạo nhiều index. Để quan sát plan "từ đầu", có thể **xóa mọi index không gắn với constraint** (giữ PK/UNIQUE/FK) trên 5 bảng bookstore. Script này cũng dùng lại ở [Bài 9](09-index-pitfalls.md), [Bài 10](10-index-maintenance.md), [Bài 11](11-case-study-postgres.md):

```sql
-- reset_indexes.sql : xóa index tự tạo, giữ index của PRIMARY KEY / UNIQUE constraint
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
ANALYZE;
```

- Bật hiển thị thời gian I/O trong plan (tùy chọn): `SET track_io_timing = on;` (cần quyền superuser — user `postgres` có).

## 📚 Lý thuyết

### `EXPLAIN` vs `EXPLAIN (ANALYZE, BUFFERS)`

| Lệnh | Có chạy query? | Cho biết |
|------|----------------|----------|
| `EXPLAIN <sql>` | ❌ Không | Plan được chọn + **ước lượng** cost, rows, width |
| `EXPLAIN ANALYZE <sql>` | ✅ Có | Thêm **thực tế**: thời gian, số dòng, loops |
| `EXPLAIN (ANALYZE, BUFFERS) <sql>` | ✅ Có | Thêm số **page** đọc từ cache / từ đĩa ở mỗi node |
| `EXPLAIN (ANALYZE, BUFFERS, VERBOSE, SETTINGS, WAL)` | ✅ Có | Cột output, tham số planner khác mặc định, WAL sinh ra |
| `EXPLAIN (FORMAT JSON) ...` | tùy | Dạng máy đọc, dán vào công cụ trực quan |

> **Ghi chú phiên bản:** PG 17 thêm tùy chọn `SERIALIZE` (đo chi phí chuyển kết quả sang client) và `MEMORY` (bộ nhớ planner). Từ **PG 18**, `EXPLAIN ANALYZE` tự bật `BUFFERS`; ở PG 17 phải ghi rõ.

⚠️ `ANALYZE` **thực sự chạy** câu lệnh. Với `INSERT/UPDATE/DELETE`, bọc trong transaction và rollback:

```sql
BEGIN;
EXPLAIN (ANALYZE, BUFFERS) UPDATE orders SET status = 'CANCELLED' WHERE id = 42;
ROLLBACK;
```

**Cách đọc cây plan:** mỗi dòng có `->` là một **node**. Node thụt vào sâu hơn là **con**, chạy trước và đẩy dòng lên cho cha. Đọc **từ trong ra ngoài, từ dưới lên trên**.

```
Limit                                   ← 4. lấy 20 dòng đầu
  ->  Sort                              ← 3. sắp xếp
        ->  Hash Join                   ← 2. nối hai nguồn
              ->  Seq Scan on books     ← 1a. quét books (outer)
              ->  Hash                  ← 1b. dựng bảng băm từ authors (inner)
                    ->  Seq Scan on authors
```

### Các node: Seq Scan, Index Scan, Index Only Scan, Bitmap Heap Scan

```
 Seq Scan            Index Scan                 Index Only Scan          Bitmap Index + Heap Scan
 ┌─────────┐         ┌──────┐                   ┌──────┐                 ┌──────┐
 │ heap    │         │index │──TID──▶ heap       │index │ (đủ cột,        │index │──▶ bitmap page {3,7,9,...}
 │ đọc hết │         └──────┘  (từng dòng,       └──────┘  visibility      └──────┘          │
 │ tuần tự │                    random I/O)                 map all-visible)        đọc heap theo thứ tự page
 └─────────┘                                                                         (gần tuần tự), Recheck
```

| Node | Khi nào planner chọn | Dấu hiệu cần chú ý |
|------|---------------------|-------------------|
| **Seq Scan** | Không có index phù hợp, hoặc cần đọc phần lớn bảng, hoặc bảng nhỏ | `Rows Removed by Filter` rất lớn so với rows trả về → thiếu index |
| **Index Scan** | Ít dòng (selectivity cao) hoặc cần thứ tự của index (`ORDER BY ... LIMIT`) | `Index Cond` (dùng để tìm trong index) vs `Filter` (lọc sau khi lấy dòng) |
| **Index Only Scan** | Index chứa đủ cột cần đọc ([Bài 5](05-covering-index.md)) | `Heap Fetches` > 0 nhiều → visibility map chưa cập nhật, cần VACUUM |
| **Bitmap Index Scan → Bitmap Heap Scan** | Số dòng "trung bình"; hoặc kết hợp nhiều index (`BitmapAnd`, `BitmapOr`) | `Heap Blocks: exact=… lossy=…`; lossy nhiều → `work_mem` nhỏ hoặc BRIN |

Các node thường gặp khác: `Sort` (xem `Sort Method: quicksort Memory` vs `external merge Disk` — tràn đĩa), `Limit`, `Aggregate`/`HashAggregate`/`GroupAggregate`, `Gather`/`Gather Merge` (song song), `Memoize` (PG 14+, cache kết quả inner của Nested Loop), `Materialize`.

**`Index Cond` vs `Filter` — điểm hay bị bỏ qua:**

```
Index Scan using idx_orders_user on orders  (...)
  Index Cond: (user_id = 42)                  ← dùng index để định vị
  Filter: (status = 'PENDING'::text)          ← lấy dòng ra rồi mới lọc
  Rows Removed by Filter: 37                  ← lãng phí: cân nhắc composite (user_id, status)
```

### Cost, rows ước lượng vs thực tế, loops, buffers

Một dòng plan đầy đủ:

```
Index Scan using orders_pkey on orders  (cost=0.43..8.45 rows=1 width=45) (actual time=0.021..0.022 rows=1 loops=1)
                                         └──────── ước lượng ─────────┘ └──────────── thực tế ─────────────┘
```

| Trường | Ý nghĩa |
|--------|---------|
| `cost=A..B` | Đơn vị **tùy ý** (không phải ms). A = chi phí khởi động (trước dòng đầu tiên), B = tổng chi phí để trả hết dòng. Tính từ `seq_page_cost=1`, `random_page_cost=4`, `cpu_tuple_cost=0.01`, `cpu_index_tuple_cost=0.005`, `cpu_operator_cost=0.0025` |
| `rows` | Số dòng **ước lượng** node trả ra (từ thống kê `pg_stats`) |
| `width` | Độ rộng trung bình một dòng (byte) |
| `actual time=X..Y` | ms tới dòng đầu..ms tới dòng cuối, **trung bình mỗi loop** |
| `rows` (actual) | Số dòng thực tế, **trung bình mỗi loop** |
| `loops` | Số lần node được chạy. Tổng thực tế = `rows × loops`, `time × loops` |

Ví dụ cost Seq Scan: bảng 10.000 page, 1.000.000 dòng, có 1 điều kiện lọc → `10000×1 + 1000000×0.01 + 1000000×0.0025 = 22.500`.

**Quy tắc vàng: so `rows` ước lượng với `actual rows`.** Lệch hơn ~10 lần ở node dưới cùng là dấu hiệu thống kê sai/cũ hoặc cột tương quan → planner có thể chọn sai join, sai scan ([Bài 9](09-index-pitfalls.md)).

```
Nested Loop  (cost=... rows=12 ...) (actual ... rows=48210 loops=1)     ← ước 12, thực 48.210!
  ->  Seq Scan on orders o  (rows=12) (actual rows=48210 loops=1)
  ->  Index Scan using users_pkey on users u (actual time=0.004..0.004 rows=1 loops=48210)
                                                                         └── chạy 48.210 lần
```

**Buffers** (đơn vị: page 8KB):

```
Buffers: shared hit=1250 read=8840 dirtied=0 written=0, temp read=0 written=0
```

| Trường | Ý nghĩa |
|--------|---------|
| `shared hit` | Page có sẵn trong `shared_buffers` (RAM) |
| `shared read` | Page phải lấy từ OS (page cache hoặc đĩa thật) |
| `dirtied` / `written` | Page bị làm bẩn / phải ghi ra trong lúc chạy |
| `temp read/written` | Dùng file tạm (sort/hash tràn `work_mem`) |

Buffers ổn định hơn thời gian (thời gian phụ thuộc cache "nóng" hay "lạnh"). Khi so trước/sau, hãy so **cả hai**; tổng `hit + read` × 8KB = lượng dữ liệu đã chạm vào. Số Buffers ở node cha **đã bao gồm** của node con.

### Join: Nested Loop, Hash Join, Merge Join

```
 Nested Loop                    Hash Join                         Merge Join
 for o in outer:                build: hash(inner) vào RAM        sort cả hai theo khóa join
   for i in inner(o.key):       probe: for o in outer:            (hoặc đọc sẵn theo index)
     emit                          lookup hash[o.key]             đi song song hai dãy đã sắp
```

| Thuật toán | Tốt khi | Cần index? | Dấu hiệu xấu |
|-----------|---------|-----------|--------------|
| **Nested Loop** | Outer **ít** dòng, inner tra được bằng index | Index trên khóa join của inner | `loops` của inner rất lớn do ước lượng outer sai |
| **Hash Join** | Hai bên lớn, join bằng `=`, bảng nhỏ hơn vừa `work_mem` | Không bắt buộc | `Batches: 8` (>1) → tràn đĩa, tăng `work_mem` |
| **Merge Join** | Hai bên lớn và đã sắp theo khóa join (có index) hoặc cần output đã sắp | Có lợi | Phải `Sort` lớn trước đó |

Ví dụ minh họa: lấy đơn hàng của 1 user kèm sách — Nested Loop với index là lý tưởng:

```
Nested Loop  (actual time=0.05..0.31 rows=27 loops=1)
  Buffers: shared hit=112
  ->  Index Scan using idx_orders_user_created on orders o  (actual rows=9 loops=1)
        Index Cond: (user_id = 4242)
  ->  Index Scan using order_items_pkey on order_items oi  (actual rows=3 loops=9)
        Index Cond: (order_id = o.id)
```

| Hệ | Thuật toán join hỗ trợ |
|----|-----------------------|
| PostgreSQL | Nested Loop (+ Memoize PG 14+), Hash, Merge |
| MySQL (InnoDB) | Nested Loop / Block Nested Loop; **Hash Join từ 8.0.18**; không có Merge Join |
| SQL Server | Nested Loops, Hash Match, Merge Join, **Adaptive Join** (2017+, batch mode) |
| Oracle | Nested Loops, Hash Join, Sort Merge Join, adaptive plans (12c+) |

### Công cụ: explain.depesz.com, `auto_explain`, `pg_stat_statements`; tương đương ở MySQL/SQL Server/Oracle

**explain.depesz.com** — dán output text của `EXPLAIN (ANALYZE, BUFFERS)`; trang tô màu node tốn thời gian **exclusive** (riêng node đó, đã trừ con) và tỷ lệ lệch ước lượng ("rows x"). Có tùy chọn ẩn tên bảng khi plan chứa thông tin nhạy cảm.

**`auto_explain`** — tự ghi plan của query chậm vào log server. Thử nhanh trong một session:

```sql
LOAD 'auto_explain';                               -- cần superuser
SET auto_explain.log_min_duration = '200ms';
SET auto_explain.log_analyze = on;                 -- có overhead đo thời gian
SET auto_explain.log_buffers = on;
-- chạy query chậm, sau đó xem: docker logs pg-index
```

Bật toàn server: thêm vào `shared_preload_libraries` (hoặc `session_preload_libraries`) như dưới.

**`pg_stat_statements`** — thống kê cộng dồn theo **query đã chuẩn hóa** (hằng số thay bằng `$1`): số lần gọi, tổng/trung bình thời gian, buffers. **Bắt buộc** nạp qua `shared_preload_libraries` rồi restart:

```sql
-- Cách 1 (container đã tồn tại): ghi vào postgresql.auto.conf trong volume dữ liệu
ALTER SYSTEM SET shared_preload_libraries = 'pg_stat_statements,auto_explain';
```

```bash
docker restart pg-index
```

```bash
# Cách 2 (tạo container mới): truyền tham số cho tiến trình postgres
docker run -d --name pg-index -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=bookstore -p 5432:5432 \
  postgres:17 -c shared_preload_libraries=pg_stat_statements,auto_explain
```

```sql
SHOW shared_preload_libraries;
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;

SELECT left(query, 80) AS query, calls,
       round(total_exec_time::numeric, 1) AS total_ms,
       round(mean_exec_time::numeric, 2)  AS mean_ms,
       shared_blks_hit, shared_blks_read
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 10;

SELECT pg_stat_statements_reset();   -- xóa số liệu để đo vòng mới
```

> Cột `total_exec_time`/`mean_exec_time` có từ PG 13 (trước đó là `total_time`/`mean_time`). Sắp theo `total_exec_time` để tìm query **tốn tổng tài nguyên nhất** — thường là query nhanh nhưng gọi hàng triệu lần, không phải query chậm nhất.

**Bảng lệnh tương đương:**

| Việc | PostgreSQL | MySQL (InnoDB) | SQL Server | Oracle |
|------|-----------|----------------|-----------|--------|
| Plan ước lượng | `EXPLAIN` | `EXPLAIN` / `EXPLAIN FORMAT=TREE` (8.0.16+) | `SET SHOWPLAN_XML ON` / "Display Estimated Execution Plan" (SSMS) | `EXPLAIN PLAN FOR ...;` + `SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY);` |
| Plan thực tế | `EXPLAIN (ANALYZE, BUFFERS)` | `EXPLAIN ANALYZE` (8.0.18+) | `SET STATISTICS XML ON` / "Include Actual Execution Plan"; `SET STATISTICS IO, TIME ON` | hint `/*+ GATHER_PLAN_STATISTICS */` + `DBMS_XPLAN.DISPLAY_CURSOR(NULL, NULL, 'ALLSTATS LAST')` |
| Log query chậm | `log_min_duration_statement`, `auto_explain` | slow query log (`long_query_time`) | Query Store, Extended Events | AWR, SQL Monitor |
| Thống kê theo query | `pg_stat_statements` | `performance_schema.events_statements_summary_by_digest`, `sys` schema | `sys.dm_exec_query_stats`, Query Store | `V$SQL`, `V$SQLSTATS` |

**Tên node tương đương (gần đúng):**

| PostgreSQL | MySQL `EXPLAIN` (cột `type`/Extra) | SQL Server | Oracle |
|-----------|-------------------------------------|-----------|--------|
| Seq Scan | `type=ALL` | Table Scan / Clustered Index Scan | TABLE ACCESS FULL |
| Index Scan | `type=ref`/`range`/`eq_ref` | Index Seek + Key Lookup (RID Lookup) | INDEX RANGE/UNIQUE SCAN + TABLE ACCESS BY INDEX ROWID |
| Index Only Scan | Extra: `Using index` | Index Seek (covering) | INDEX RANGE SCAN (không truy cập bảng) |
| BitmapAnd/BitmapOr | `type=index_merge` | (Index intersection) | BITMAP AND / BITMAP CONVERSION |

## 🧪 Thực hành (Lab)

### Bước 1 — Plan ước lượng vs thực tế

```sql
\timing on
EXPLAIN SELECT * FROM orders WHERE user_id = 4242;
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE user_id = 4242;
```

Output **minh họa** (giả sử chưa có index trên `user_id`):

```
Gather  (cost=1000.00..76318.10 rows=5 width=45) (actual time=3.1..241.7 rows=6 loops=1)
  Workers Planned: 2
  Workers Launched: 2
  Buffers: shared hit=2112 read=38540
  ->  Parallel Seq Scan on orders  (cost=0.00..75317.60 rows=2 width=45) (actual time=150.2..235.9 rows=2 loops=3)
        Filter: (user_id = 4242)
        Rows Removed by Filter: 1666665
        Buffers: shared hit=2112 read=38540
Planning Time: 0.09 ms
Execution Time: 241.8 ms
```

Đọc: `loops=3` = 1 leader + 2 worker; mỗi loop trả ~2 dòng, bỏ ~1,67 triệu dòng → tổng quét ~5 triệu. Đọc ~40.650 page (~318MB) để lấy 6 dòng → **thiếu index**.

### Bước 2 — Tạo index, quan sát đổi node

```sql
CREATE INDEX idx_orders_user ON orders (user_id);
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE user_id = 4242;
```

```
Index Scan using idx_orders_user on orders  (cost=0.43..24.52 rows=5 width=45) (actual time=0.03..0.05 rows=6 loops=1)
  Index Cond: (user_id = 4242)
  Buffers: shared hit=4 read=6
Execution Time: 0.07 ms          (minh họa)
```

Từ ~40.650 page xuống **10 page**.

### Bước 3 — Ba loại scan trên cùng một bảng

```sql
-- Index Only Scan: chỉ cần cột user_id
VACUUM orders;    -- cập nhật visibility map
EXPLAIN (ANALYZE, BUFFERS) SELECT user_id FROM orders WHERE user_id BETWEEN 1000 AND 1100;

-- Bitmap Heap Scan: khoảng rộng hơn (vài nghìn dòng rải rác)
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE user_id BETWEEN 1000 AND 3000;

-- Seq Scan: phần lớn bảng
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE user_id > 100000;
```

Ghi lại cho mỗi query: node, `Heap Fetches`, `Heap Blocks`, Buffers, thời gian. Thử thêm `SET enable_seqscan = off;` cho query thứ ba để thấy plan "bị ép" tốn hơn — rồi `RESET enable_seqscan;`. (Các `enable_*` chỉ dùng để **thí nghiệm**, không dùng sửa lỗi production.)

### Bước 4 — Join: quan sát Hash Join và Nested Loop

```sql
-- Báo cáo: doanh thu theo tác giả của một quốc gia → Hash Join (nhiều dòng)
SELECT country AS c FROM authors GROUP BY country ORDER BY count(*) LIMIT 1 \gset
EXPLAIN (ANALYZE, BUFFERS)
SELECT a.name, count(*) AS books
FROM books b JOIN authors a ON a.id = b.author_id
WHERE a.country = :'c'
GROUP BY a.name;

-- Chi tiết các đơn của 1 user → Nested Loop dùng index
EXPLAIN (ANALYZE, BUFFERS)
SELECT o.id, o.created_at, oi.book_id, oi.quantity
FROM orders o JOIN order_items oi ON oi.order_id = o.id
WHERE o.user_id = 4242;
```

Trong plan join đầu, tìm `Hash` node và dòng `Buckets: ... Batches: 1  Memory Usage: ...kB`. Thử `SET work_mem = '64kB';` rồi chạy lại để thấy `Batches` > 1 và `temp read/written` xuất hiện; `RESET work_mem;`.

### Bước 5 — Ước lượng sai

```sql
-- Hai điều kiện tương quan: planner nhân xác suất như thể độc lập
EXPLAIN (ANALYZE)
SELECT * FROM orders
WHERE status = 'PENDING' AND created_at > now() - interval '7 days';
```

So `rows=` ước lượng với `actual rows`. Nếu seed sinh `PENDING` tập trung ở đơn gần đây (thực tế thường vậy), ước lượng sẽ thấp hơn nhiều. Bài 9 bàn cách xử lý (`CREATE STATISTICS`, partial index).

### Bước 6 — pg_stat_statements + depesz

1. Bật `pg_stat_statements` như phần Lý thuyết, `docker restart pg-index`, `CREATE EXTENSION`.
2. Chạy lại các query trong Lab vài lần với các `user_id` khác nhau.
3. Query top 10 theo `total_exec_time` — để ý các query cùng dạng đã gộp thành một dòng `user_id = $1`.
4. Lấy plan của query join đầu tiên: `EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT) ...`, dán vào https://explain.depesz.com, xem node nào có **exclusive time** lớn nhất.

### Bước 7 — Dọn dẹp

```sql
DROP INDEX IF EXISTS idx_orders_user;
```

## ⚠️ Lỗi thường gặp & Best practices

- ❌ Chỉ nhìn `cost` rồi kết luận "nhanh/chậm". Cost là đơn vị tương đối của planner, chỉ so được giữa các plan của **cùng** query. ✅ Dùng `ANALYZE` để có thời gian và Buffers thật.
- ❌ Quên nhân `loops`: node bên trong Nested Loop báo `actual time=0.01 rows=1 loops=500000` nghĩa là tổng ~5 giây và 500.000 dòng.
- ❌ Chạy `EXPLAIN ANALYZE DELETE ...` trên production mà không `BEGIN ... ROLLBACK`.
- ❌ So sánh trước/sau lần đầu (cache lạnh) với lần sau (cache nóng). ✅ Chạy 2–3 lần, lấy lần ổn định; so sánh Buffers thay vì chỉ ms.
- ❌ Đọc plan trên máy dev với 1.000 dòng rồi suy ra production. ✅ Plan phụ thuộc thống kê và kích thước dữ liệu — tái hiện trên dữ liệu cỡ thật (đó là lý do bookstore có hàng triệu dòng).
- ❌ Dùng `SET enable_seqscan = off` / hint để "sửa" plan. ✅ Tìm nguyên nhân: thiếu index, thống kê sai, query viết không sargable ([Bài 9](09-index-pitfalls.md)).
- ✅ Thói quen: mọi ticket "query chậm" đính kèm `EXPLAIN (ANALYZE, BUFFERS)` trước và sau khi sửa.
- ✅ Bật `pg_stat_statements` ở **mọi** môi trường (overhead nhỏ); `auto_explain.log_analyze` có overhead đo thời gian — cân nhắc `auto_explain.sample_rate` trên production.
- ✅ Bật `track_io_timing` (khi đo `pg_test_timing` cho thấy chi phí thấp) để Buffers đi kèm thời gian I/O.

## 💼 Câu hỏi phỏng vấn

1. `EXPLAIN` và `EXPLAIN ANALYZE` khác nhau thế nào? Rủi ro của `EXPLAIN ANALYZE`?
<details><summary>Đáp án</summary>

`EXPLAIN` chỉ lập kế hoạch và in ước lượng, không chạy. `EXPLAIN ANALYZE` chạy thật và thêm thời gian, số dòng thực tế, loops. Rủi ro: câu DML sẽ thực sự thay đổi dữ liệu (cần `BEGIN; ... ROLLBACK;`), và query nặng sẽ tốn tài nguyên thật.
</details>

2. Ý nghĩa `cost=0.43..8.45`? Đơn vị là gì?
<details><summary>Đáp án</summary>

Số đầu là startup cost (trước khi trả dòng đầu tiên), số sau là total cost (trả hết dòng). Đơn vị tùy ý, quy ước theo `seq_page_cost = 1` (chi phí đọc tuần tự một page), kết hợp `random_page_cost`, `cpu_tuple_cost`... Không phải mili giây; chỉ dùng để so các phương án của cùng một query.
</details>

3. Thấy `rows=10` ước lượng nhưng `actual rows=200000`. Nguyên nhân và hậu quả?
<details><summary>Đáp án</summary>

Thống kê cũ (chưa ANALYZE sau khi nạp dữ liệu), cột tương quan (planner giả định độc lập), biểu thức/hàm planner không ước lượng được, statistics target thấp với dữ liệu lệch. Hậu quả: chọn Nested Loop thay vì Hash Join, Index Scan thay vì Seq Scan, cấp `work_mem` sai → chậm hàng chục, hàng trăm lần. Xử lý: `ANALYZE`, tăng `STATISTICS`, `CREATE STATISTICS`, viết lại điều kiện.
</details>

4. Khi nào thấy Index Only Scan nhưng vẫn chậm?
<details><summary>Đáp án</summary>

Khi `Heap Fetches` lớn: visibility map chưa đánh dấu page all-visible (bảng vừa ghi nhiều, autovacuum chưa chạy) nên PG vẫn phải vào heap kiểm tra từng dòng. Khắc phục: `VACUUM`, điều chỉnh autovacuum cho bảng đó.
</details>

5. Phân biệt `Index Cond` và `Filter` trong plan.
<details><summary>Đáp án</summary>

`Index Cond` là điều kiện dùng để định vị trong cấu trúc index (giới hạn phần index phải đọc). `Filter` áp dụng sau khi đã lấy dòng, dòng không thỏa bị bỏ (`Rows Removed by Filter`). Nhiều dòng bị Filter bỏ đi là dấu hiệu nên đưa cột đó vào index (composite) hoặc đổi thứ tự cột.
</details>

6. So sánh Nested Loop, Hash Join, Merge Join.
<details><summary>Đáp án</summary>

Nested Loop: với mỗi dòng outer, tìm inner (tốt nhất bằng index) — tối ưu khi outer nhỏ, khởi động nhanh, hợp `LIMIT`. Hash Join: dựng bảng băm từ bên nhỏ, quét bên lớn để dò — tốt cho hai tập lớn, chỉ join bằng `=`, cần `work_mem`. Merge Join: hai đầu đã sắp theo khóa (index hoặc Sort), đi song song — tốt cho tập lớn đã có thứ tự, hỗ trợ cả điều kiện khoảng hạn chế.
</details>

7. `shared hit` và `shared read` khác nhau thế nào? Vì sao nên so Buffers thay vì chỉ thời gian?
<details><summary>Đáp án</summary>

`hit`: page có sẵn trong shared_buffers; `read`: phải xin OS (có thể từ page cache hoặc đĩa). Thời gian dao động theo trạng thái cache, tải máy; tổng số page chạm vào (hit + read) phản ánh lượng công việc thực sự và ổn định giữa các lần chạy, nên là thước đo tốt để so trước/sau khi thêm index.
</details>

8. Làm sao tìm ra query nào nên tối ưu trước trên production PostgreSQL?
<details><summary>Đáp án</summary>

Dùng `pg_stat_statements`, sắp theo `total_exec_time` (tổng tải) và `mean_exec_time` (độ trễ từng lần); xem `calls`, `shared_blks_read`. Kết hợp `log_min_duration_statement`/`auto_explain` để lấy plan thật của query chậm. Ưu tiên query chiếm tỷ trọng tổng thời gian lớn nhất.
</details>

9. Lệnh xem plan thực tế ở SQL Server và Oracle?
<details><summary>Đáp án</summary>

SQL Server: bật "Include Actual Execution Plan" trong SSMS hoặc `SET STATISTICS XML ON`; kèm `SET STATISTICS IO, TIME ON` để xem logical reads. Oracle: chạy query với hint `/*+ GATHER_PLAN_STATISTICS */` (hoặc `STATISTICS_LEVEL=ALL`) rồi `SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_CURSOR(NULL, NULL, 'ALLSTATS LAST'));` — `EXPLAIN PLAN` của Oracle chỉ là ước lượng.
</details>

## 🏋️ Bài tập

**Cơ bản**
- Với `SELECT * FROM books WHERE author_id = 10`, ghi lại plan trước và sau khi tạo index `books(author_id)`: node, rows ước lượng/thực tế, Buffers, thời gian.
- Giải thích từng dòng của một plan có `Gather` + `Parallel Seq Scan`, tính tổng số dòng đã quét từ `rows`, `Rows Removed by Filter` và `loops`.

**Trung bình**
- Viết query top 10 sách bán chạy (join `order_items` – `books`), quan sát join algorithm. Giảm `work_mem` dần, ghi lại khi nào `Batches` > 1 và thời gian thay đổi ra sao.
- Bật `auto_explain` toàn server với `log_min_duration = 500ms`, chạy vài query chậm, tìm plan trong `docker logs pg-index`.

**Nâng cao**
- Tái hiện một plan Nested Loop "thảm họa" do ước lượng sai (gợi ý: bảng mới nạp chưa ANALYZE, hoặc hai cột tương quan), rồi sửa bằng `ANALYZE`/`CREATE STATISTICS` và so sánh trên explain.depesz.com.
- Viết một script psql đo một query 5 lần, xuất `EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON)`, trích `Execution Time` và `Shared Hit/Read Blocks` của node gốc bằng toán tử JSONB.

## 🔗 Tài liệu tham khảo

- [PostgreSQL: Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)
- [PostgreSQL: EXPLAIN command](https://www.postgresql.org/docs/current/sql-explain.html)
- [PostgreSQL: Planner cost constants](https://www.postgresql.org/docs/current/runtime-config-query.html)
- [PostgreSQL: auto_explain](https://www.postgresql.org/docs/current/auto-explain.html)
- [PostgreSQL: pg_stat_statements](https://www.postgresql.org/docs/current/pgstatstatements.html)
- [explain.depesz.com](https://explain.depesz.com/)
- [Use The Index, Luke: Execution plans](https://use-the-index-luke.com/sql/explain-plan)
- [MySQL: EXPLAIN Statement](https://dev.mysql.com/doc/refman/8.0/en/explain.html)
- [SQL Server: Display an actual execution plan](https://learn.microsoft.com/sql/relational-databases/performance/display-an-actual-execution-plan)
- [Oracle: DBMS_XPLAN](https://docs.oracle.com/en/database/oracle/oracle-database/19/arpls/DBMS_XPLAN.html)
