# Bài 10: Chi phí & bảo trì index

> Chuyên đề: Database Index · [← Bài trước](09-index-pitfalls.md) · [Roadmap](ROADMAP.md) · [Bài sau →](11-case-study-postgres.md)

> **Bối cảnh:** sau 9 bài, bạn có thể bị cám dỗ "index mọi thứ". Nhưng mỗi index là một cấu trúc dữ liệu **phải được cập nhật trên mỗi lần ghi**, chiếm đĩa, chiếm RAM cache, tạo WAL phải replicate, và theo thời gian bị **bloat**. Bảng `orders` của bookstore nhận hàng nghìn đơn mỗi phút vào giờ cao điểm — 10 index thừa có thể biến INSERT 1 ms thành 5 ms và làm replica tụt lại. Bài này dạy cách đo chi phí, bảo trì an toàn trên production và dọn dẹp index thừa/thiếu.

## 🎯 Mục tiêu

- Đo **write amplification** do index; hiểu **HOT update** và `fillfactor`.
- Phát hiện và xử lý **index bloat**: `VACUUM`, `REINDEX CONCURRENTLY`.
- Tạo/xóa index trên production không khóa bảng: `CREATE/DROP INDEX CONCURRENTLY`, xử lý index `INVALID`.
- Tìm index **không dùng, trùng lặp, thừa** bằng `pg_stat_user_indexes`, `pg_index`.
- Tìm index **còn thiếu** bằng `pg_stat_statements`, slow query log.
- Index cho **foreign key** — vì sao PostgreSQL không tự tạo và khi nào cần.

## 🧰 Chuẩn bị

- Container `pg-index`, dữ liệu `bookstore` (chạy `seed.sql` ở [Bài 1](01-index-fundamentals.md)).
- `pg_stat_statements` đã bật theo [Bài 8](08-execution-plan.md) (`ALTER SYSTEM SET shared_preload_libraries = 'pg_stat_statements'` + `docker restart pg-index` + `CREATE EXTENSION pg_stat_statements`).
- Extension `pgstattuple` (contrib, có sẵn trong image, không cần preload): `CREATE EXTENSION IF NOT EXISTS pgstattuple;`

```bash
docker exec -it pg-index psql -U postgres -d bookstore
```

## 📚 Lý thuyết

### Write amplification: INSERT/UPDATE/DELETE chậm hơn, HOT update

Mỗi thao tác ghi trên bảng có *N* index:

| Thao tác | Việc phải làm với index (PostgreSQL) |
|----------|--------------------------------------|
| `INSERT` | Thêm 1 entry vào **mỗi** index (N lần tìm vị trí + có thể split page) + WAL cho từng thay đổi |
| `UPDATE` | MVCC: tạo **phiên bản dòng mới** ở vị trí mới → thêm entry vào **mỗi** index (kể cả index trên cột không đổi!) — trừ khi là HOT update |
| `DELETE` | Chỉ đánh dấu dòng chết; entry index được dọn sau bởi `VACUUM` |

```
 UPDATE orders SET total = total + 1 WHERE id = 42;   (bảng có 6 index)

 Không HOT:  heap: tạo tuple v2 ở page khác
             ├─ orders_pkey        + entry(42 → v2)
             ├─ idx_orders_user    + entry(user_id → v2)
             ├─ idx_orders_status  + entry(status → v2)
             └─ ... 6 lần ghi index + WAL

 HOT:        heap: tạo tuple v2 CÙNG page, v1 trỏ "chain" sang v2
             └─ không chạm index nào  ✅
```

**HOT (Heap-Only Tuple) update** xảy ra khi đồng thời:
1. Không cột nào **được index** bị thay đổi giá trị (PG 16+: cột chỉ nằm trong index "tóm tắt" như BRIN không tính);
2. Page chứa dòng cũ còn **đủ chỗ trống** cho phiên bản mới.

Hệ quả thiết kế:
- Mỗi index thêm trên cột hay UPDATE (ví dụ `orders.status`, `updated_at`) có thể phá HOT cho **mọi** UPDATE đổi cột đó.
- Bảng UPDATE nhiều: hạ `fillfactor` để chừa chỗ trong page: `ALTER TABLE orders SET (fillfactor = 90);` (áp dụng cho page ghi mới; muốn áp cho dữ liệu cũ cần rewrite, ví dụ `VACUUM FULL` — khóa bảng).

```sql
SELECT relname, n_tup_upd, n_tup_hot_upd,
       round(100.0 * n_tup_hot_upd / nullif(n_tup_upd, 0), 1) AS hot_pct
FROM pg_stat_user_tables ORDER BY n_tup_upd DESC LIMIT 10;
```

| | PostgreSQL | MySQL (InnoDB) | SQL Server | Oracle |
|--|-----------|----------------|-----------|--------|
| UPDATE cột không index | Mọi index nhận entry mới (trừ HOT) | Cập nhật tại chỗ trong clustered index; secondary index **không** đổi | Cập nhật tại chỗ; secondary không đổi | Cập nhật tại chỗ; index không đổi |
| Giảm chi phí ghi secondary | HOT, fillfactor | **Change buffer** (hoãn ghi secondary index không unique) | — | — |
| Tham số chừa chỗ trong page | `fillfactor` (bảng & index) | `innodb_fill_factor` (khi build index) | `FILLFACTOR` | `PCTFREE` |

### Index bloat, `REINDEX CONCURRENTLY`, `VACUUM`

**Bloat** = index chiếm nhiều page hơn cần thiết vì chứa entry chết hoặc page gần rỗng. Nguyên nhân: UPDATE/DELETE nhiều, page split do chèn ngẫu nhiên (UUIDv4), autovacuum chạy không kịp, transaction mở quá lâu giữ "horizon" khiến VACUUM không dọn được.

- **`VACUUM`**: xóa entry trỏ tới dòng chết, đánh dấu chỗ trống tái sử dụng, cập nhật visibility map (cần cho Index Only Scan). B-Tree page **hoàn toàn rỗng** có thể được thu hồi, nhưng page "nửa rỗng" thì không co lại → kích thước file index ít khi giảm.
- **PG 13+**: B-Tree **deduplication** (gộp entry trùng khóa) giảm bloat cho cột ít giá trị; **PG 14+**: bottom-up index deletion giảm bloat do UPDATE không HOT.
- **`REINDEX`**: build lại index từ đầu → gọn. `REINDEX` thường khóa ghi bảng; **`REINDEX INDEX CONCURRENTLY`** (PG 12+) build bản mới song song rồi hoán đổi, không chặn đọc/ghi.

```sql
-- Đo mật độ lá của B-Tree (pgstattuple). avg_leaf_density ~90% là gọn; < 50% là bloat nặng
SELECT avg_leaf_density, leaf_fragmentation, pg_size_pretty(index_size) AS size
FROM pgstatindex('idx_orders_user');

REINDEX INDEX CONCURRENTLY idx_orders_user;
```

> `pgstatindex` đọc **toàn bộ** index — chạy trên index lớn ở production nên làm giờ thấp điểm. Có các query ước lượng bloat từ thống kê (không đọc index) trên PostgreSQL Wiki, độ chính xác thấp hơn.

| | PostgreSQL | MySQL (InnoDB) | SQL Server | Oracle |
|--|-----------|----------------|-----------|--------|
| Xem phân mảnh | `pgstatindex()` | `information_schema.INNODB_*`, `SHOW TABLE STATUS` (Data_free) | `sys.dm_db_index_physical_stats` | `ANALYZE INDEX ... VALIDATE STRUCTURE` → `INDEX_STATS` |
| Build lại online | `REINDEX CONCURRENTLY` (12+) | `ALTER TABLE ... ENGINE=InnoDB` / `OPTIMIZE TABLE` (online DDL) | `ALTER INDEX ... REBUILD WITH (ONLINE = ON)` (Enterprise) / `REORGANIZE` | `ALTER INDEX ... REBUILD ONLINE` / `COALESCE` |

### `CREATE INDEX CONCURRENTLY` trên production

`CREATE INDEX` thường giữ khóa `SHARE` trên bảng: **chặn INSERT/UPDATE/DELETE** suốt thời gian build (có thể nhiều phút với bảng 5 triệu dòng) → API ghi đơn hàng treo. Trên production luôn dùng:

```sql
CREATE INDEX CONCURRENTLY idx_orders_user_created ON orders (user_id, created_at);
DROP INDEX CONCURRENTLY IF EXISTS idx_orders_user;
```

| | `CREATE INDEX` | `CREATE INDEX CONCURRENTLY` |
|--|---------------|-----------------------------|
| Chặn ghi | ✅ Có | ❌ Không (khóa `SHARE UPDATE EXCLUSIVE`) |
| Tốc độ | Nhanh hơn | Chậm hơn: quét bảng **2 lần**, phải chờ các transaction đang chạy kết thúc |
| Trong transaction block | Được | ❌ **Không** (`BEGIN ... COMMIT` sẽ báo lỗi) |
| Khi thất bại | Rollback sạch | Để lại index **INVALID** (vẫn tốn chi phí ghi, không dùng để đọc) |

```sql
-- Tìm index INVALID sau khi CONCURRENTLY thất bại (ví dụ vi phạm unique, bị hủy)
SELECT indexrelid::regclass, indrelid::regclass
FROM pg_index WHERE NOT indisvalid;
-- Xử lý: DROP INDEX CONCURRENTLY <tên>; rồi tạo lại (hoặc REINDEX INDEX CONCURRENTLY <tên>)

-- Theo dõi tiến độ (PG 12+)
SELECT phase, blocks_done, blocks_total, tuples_done, tuples_total
FROM pg_stat_progress_create_index;
```

Lưu ý vận hành:
- Đặt `SET lock_timeout = '5s';` trước DDL: tránh việc lệnh chờ khóa rồi **chặn hàng đợi** mọi query phía sau.
- Tăng `maintenance_work_mem` cho session build index để nhanh hơn.
- Công cụ migration chạy mỗi file trong transaction: Flyway cần cấu hình script không giao dịch (ví dụ file cấu hình script `V7__idx_orders.sql.conf` với `executeInTransaction=false`); Liquibase dùng `runInTransaction="false"` cho changeSet. Kiểm tra tài liệu phiên bản bạn dùng.

Tương đương: MySQL `ALTER TABLE ... ADD INDEX ..., ALGORITHM=INPLACE, LOCK=NONE` (online DDL, 5.6+); SQL Server `CREATE INDEX ... WITH (ONLINE = ON)` (Enterprise/Azure SQL); Oracle `CREATE INDEX ... ONLINE`.

### Tìm index thừa/trùng/không dùng (`pg_stat_user_indexes`)

**1) Không dùng** — `idx_scan` = số lần index được dùng để scan kể từ lần reset thống kê:

```sql
SELECT s.relname AS table_name, s.indexrelname AS index_name, s.idx_scan,
       pg_size_pretty(pg_relation_size(s.indexrelid)) AS size
FROM pg_stat_user_indexes s
JOIN pg_index i ON i.indexrelid = s.indexrelid
WHERE s.idx_scan = 0
  AND NOT i.indisunique              -- giữ index phục vụ PK/UNIQUE (dùng để kiểm tra ràng buộc)
ORDER BY pg_relation_size(s.indexrelid) DESC;
```

Trước khi xóa, kiểm tra:
- Thống kê tích lũy từ khi nào (`SELECT stats_reset FROM pg_stat_database WHERE datname = current_database();`) — cần bao phủ **cả chu kỳ nghiệp vụ** (báo cáo cuối tháng!).
- Thống kê là **riêng từng node**: index không dùng trên primary có thể đang phục vụ query đọc trên **replica**.
- PG 16+ có cột `last_idx_scan` (thời điểm dùng gần nhất).
- Index có thể đang hỗ trợ FK (xóa sẽ làm DELETE ở bảng cha chậm — xem mục cuối).

**2) Trùng lặp hoàn toàn** — cùng bảng, cùng cột, cùng opclass, cùng biểu thức và điều kiện:

```sql
SELECT pg_size_pretty(sum(pg_relation_size(idx))::bigint) AS size,
       (array_agg(idx))[1] AS idx1, (array_agg(idx))[2] AS idx2,
       (array_agg(idx))[3] AS idx3
FROM (
  SELECT indexrelid::regclass AS idx,
         (indrelid::text || E'\n' || indclass::text || E'\n' || indkey::text || E'\n' ||
          coalesce(indexprs::text, '') || E'\n' || coalesce(indpred::text, '')) AS key
  FROM pg_index
) sub
GROUP BY key HAVING count(*) > 1
ORDER BY sum(pg_relation_size(idx)) DESC;
```

**3) Thừa theo tiền tố** — `(user_id)` gần như thừa khi đã có `(user_id, created_at)` (leftmost prefix, [Bài 4](04-composite-index.md)). Ngoại lệ: index đơn nhỏ hơn, hoặc là UNIQUE, hoặc phục vụ index-only scan quan trọng. Liệt kê index theo bảng để soát tay:

```sql
SELECT indrelid::regclass AS tbl, indexrelid::regclass AS idx, pg_get_indexdef(indexrelid) AS def
FROM pg_index WHERE indrelid::regclass::text IN ('orders', 'books', 'users', 'order_items')
ORDER BY 1, 3;
```

### Tìm index còn thiếu: `pg_stat_statements`, slow query log

PostgreSQL không có "missing index DMV" như SQL Server. Kết hợp các nguồn:

```sql
-- 1) Query tốn nhiều tài nguyên nhất (đọc nhiều block)
SELECT left(query, 100) AS query, calls,
       round(mean_exec_time::numeric, 2) AS mean_ms,
       shared_blks_hit + shared_blks_read AS blks,
       round((shared_blks_hit + shared_blks_read)::numeric / nullif(rows, 0), 1) AS blks_per_row
FROM pg_stat_statements
ORDER BY total_exec_time DESC LIMIT 15;

-- 2) Bảng bị Seq Scan nhiều và mỗi lần đọc nhiều dòng
SELECT relname, seq_scan, seq_tup_read, idx_scan,
       seq_tup_read / nullif(seq_scan, 0) AS avg_rows_per_seq_scan
FROM pg_stat_user_tables
ORDER BY seq_tup_read DESC LIMIT 10;
```

- `blks_per_row` cao (đọc hàng nghìn block để trả vài dòng) = ứng viên số một.
- **Slow query log**: `ALTER SYSTEM SET log_min_duration_statement = '500ms'; SELECT pg_reload_conf();` — kết hợp `auto_explain` để có plan.
- Sau đó áp dụng quy trình: `EXPLAIN (ANALYZE, BUFFERS)` → giả thuyết → tạo index (CONCURRENTLY) → đo lại ([Bài 11](11-case-study-postgres.md)).
- Tương đương: MySQL slow query log + `sys.statements_with_full_table_scans`; SQL Server `sys.dm_db_missing_index_details` (gợi ý — đừng tạo máy móc) + Query Store; Oracle SQL Tuning Advisor / AWR.

### Index cho foreign key

PostgreSQL tự tạo index cho **PRIMARY KEY/UNIQUE** nhưng **không** tự tạo cho cột **tham chiếu** (`orders.user_id`). Thiếu index này gây:

1. **JOIN/lọc theo FK chậm**: `WHERE user_id = ?` (lịch sử đơn), `books WHERE author_id = ?`.
2. **DELETE/UPDATE khóa chính ở bảng cha chậm**: xóa 1 user → PG phải kiểm tra `orders` có dòng nào tham chiếu → **Seq Scan 5 triệu dòng** cho mỗi user bị xóa. `ON DELETE CASCADE` cũng vậy.

```sql
-- FK (1 cột) chưa có index nào BẮT ĐẦU bằng cột đó (truy vấn đơn giản hóa cho FK 1 cột)
SELECT c.conrelid::regclass AS tbl, c.conname, a.attname AS fk_column
FROM pg_constraint c
JOIN pg_attribute a ON a.attrelid = c.conrelid AND a.attnum = c.conkey[1]
WHERE c.contype = 'f'
  AND array_length(c.conkey, 1) = 1
  AND NOT EXISTS (
    SELECT 1 FROM pg_index i
    WHERE i.indrelid = c.conrelid
      AND i.indkey[0] = c.conkey[1]      -- indkey đánh số từ 0, conkey từ 1
  );
```

| | PostgreSQL | MySQL (InnoDB) | SQL Server | Oracle |
|--|-----------|----------------|-----------|--------|
| Tự index cột FK? | ❌ | ✅ **Bắt buộc**, tự tạo nếu chưa có | ❌ | ❌ |
| Hậu quả thiếu index khi xóa cha | Seq Scan bảng con mỗi lần | — | Scan bảng con | Scan + **khóa cả bảng con** (TM lock) khi xóa/cập nhật PK cha |

Không phải FK nào cũng cần index riêng: nếu cột FK đã là **cột đầu** của PK/composite (ví dụ `order_items.order_id` trong PK `(order_id, book_id)`) thì đã đủ. Nhưng `order_items.book_id` (cột thứ hai) thì **không** được phục vụ cho `WHERE book_id = ?`.

## 🧪 Thực hành (Lab)

### Bước 1 — Đo write amplification

```sql
\timing on
CREATE TABLE orders_w (id bigint PRIMARY KEY, user_id bigint, status text, total numeric(12,2), created_at timestamptz);

-- Lần 1: chỉ có PK
SELECT pg_current_wal_lsn() AS lsn0 \gset
INSERT INTO orders_w SELECT id, user_id, status, total, created_at FROM orders WHERE id <= 1000000;
SELECT pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), :'lsn0')) AS wal_generated;

-- Lần 2: thêm 5 index rồi nạp lại
TRUNCATE orders_w;
CREATE INDEX ON orders_w (user_id);
CREATE INDEX ON orders_w (status);
CREATE INDEX ON orders_w (created_at);
CREATE INDEX ON orders_w (user_id, created_at);
CREATE INDEX ON orders_w (total);
SELECT pg_current_wal_lsn() AS lsn0 \gset
INSERT INTO orders_w SELECT id, user_id, status, total, created_at FROM orders WHERE id <= 1000000;
SELECT pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), :'lsn0')) AS wal_generated;
```

Kết quả **minh họa**:

| Cấu hình | Thời gian INSERT 1 triệu dòng | WAL sinh ra | Tổng kích thước (`pg_total_relation_size`) |
|----------|-------------------------------|-------------|------------------------------------------|
| Chỉ PK | ~2,5 s | ~110 MB | ~95 MB |
| PK + 5 index | ~9 s | ~330 MB | ~230 MB |

### Bước 2 — HOT update

```sql
ANALYZE orders_w;
SELECT n_tup_upd, n_tup_hot_upd FROM pg_stat_user_tables WHERE relname = 'orders_w';

-- Cập nhật cột CÓ index (total) → không HOT
UPDATE orders_w SET total = total + 1 WHERE id <= 50000;

-- Xóa index trên total, đặt fillfactor rồi rewrite bảng (bảng thử nghiệm, chấp nhận khóa)
DROP INDEX orders_w_total_idx;
ALTER TABLE orders_w SET (fillfactor = 85);
VACUUM FULL orders_w;
UPDATE orders_w SET total = total + 1 WHERE id <= 50000;

SELECT n_tup_upd, n_tup_hot_upd FROM pg_stat_user_tables WHERE relname = 'orders_w';
-- Kỳ vọng: lần UPDATE thứ hai phần lớn là HOT. Thống kê có thể trễ ~1 giây mới hiện.
```

> Tên index tự sinh `orders_w_total_idx` theo quy tắc `<bảng>_<cột>_idx`; kiểm tra bằng `\d orders_w` nếu khác.

### Bước 3 — Bloat và REINDEX CONCURRENTLY

```sql
CREATE EXTENSION IF NOT EXISTS pgstattuple;
SELECT pg_size_pretty(pg_relation_size('orders_w_user_id_idx')) AS size,
       (pgstatindex('orders_w_user_id_idx')).avg_leaf_density;

DELETE FROM orders_w WHERE id % 3 <> 0;      -- xóa 2/3 số dòng, rải đều
VACUUM orders_w;
SELECT pg_size_pretty(pg_relation_size('orders_w_user_id_idx')) AS size,
       (pgstatindex('orders_w_user_id_idx')).avg_leaf_density;   -- kích thước gần như không đổi, density giảm

REINDEX INDEX CONCURRENTLY orders_w_user_id_idx;
SELECT pg_size_pretty(pg_relation_size('orders_w_user_id_idx')) AS size,
       (pgstatindex('orders_w_user_id_idx')).avg_leaf_density;   -- nhỏ đi ~3 lần, density ~90%
```

### Bước 4 — CREATE INDEX thường vs CONCURRENTLY (2 terminal)

Terminal A:

```sql
BEGIN;
CREATE INDEX idx_orders_total_tmp ON orders (total);     -- giữ transaction mở, CHƯA commit
```

Terminal B:

```sql
SET lock_timeout = '3s';
INSERT INTO orders (user_id, status, total, created_at) VALUES (1, 'PENDING', 10, now());
-- ERROR: canceling statement due to lock timeout   ← ghi bị chặn
```

Terminal A: `ROLLBACK;`. Lặp lại với `CREATE INDEX CONCURRENTLY idx_orders_total_tmp ON orders (total);` (không `BEGIN`) và chèn từ terminal B trong lúc build — INSERT thành công. Trong lúc đó, terminal B chạy thêm `SELECT * FROM pg_stat_progress_create_index;`. Cuối cùng xóa đơn vừa chèn và `DROP INDEX CONCURRENTLY idx_orders_total_tmp;`.

### Bước 5 — Index FK và DELETE ở bảng cha

```sql
-- Kiểm tra FK chưa có index (query ở phần lý thuyết). Nếu orders.user_id chưa có index:
BEGIN;
INSERT INTO users (email, full_name, status, created_at)
VALUES ('fk-test@example.com', 'FK Test', 'ACTIVE', now()) RETURNING id \gset
EXPLAIN (ANALYZE, BUFFERS) DELETE FROM users WHERE id = :id;
ROLLBACK;
```

Output **minh họa** — chú ý dòng Trigger:

```
Delete on users  (actual time=0.05..0.05 rows=0 loops=1)
  ->  Index Scan using users_pkey on users  (actual time=0.02..0.02 rows=1 loops=1)
Planning Time: 0.1 ms
Trigger for constraint orders_user_id_fkey: time=412.7 calls=1
Execution Time: 412.9 ms
```

Tạo `CREATE INDEX CONCURRENTLY idx_orders_user ON orders (user_id);` rồi chạy lại khối trên: `Trigger for constraint ...: time≈0.05`. (Tên constraint có thể khác tùy `seed.sql`.)

### Bước 6 — Rà soát index thừa và thiếu

1. `SELECT pg_stat_reset();` (chỉ trên lab!) rồi chạy một loạt query từ các bài trước.
2. Chạy query "không dùng", "trùng lặp", "FK thiếu index" ở trên; tạo cố ý một index trùng `CREATE INDEX idx_dup ON orders (user_id);` để thấy nó xuất hiện.
3. Chạy query top `pg_stat_statements`; chọn 1 query có `blks_per_row` cao và lập kế hoạch index cho nó.

### Bước 7 — Dọn dẹp

```sql
DROP TABLE IF EXISTS orders_w;
DROP INDEX IF EXISTS idx_dup;
-- idx_orders_user có thể giữ lại; Bài 11 sẽ reset và thiết kế lại từ đầu.
```

## ⚠️ Lỗi thường gặp & Best practices

- ❌ `CREATE INDEX` (không CONCURRENTLY) trên bảng lớn đang phục vụ ghi → sự cố downtime. ✅ Luôn `CONCURRENTLY` + `lock_timeout` trên production.
- ❌ Bỏ qua index `INVALID` sau khi CONCURRENTLY lỗi → vẫn tốn chi phí ghi mà không dùng được. ✅ Kiểm tra `pg_index.indisvalid` trong pipeline migration.
- ❌ Xóa index "không dùng" chỉ dựa trên thống kê vài ngày hoặc chỉ nhìn primary. ✅ Quan sát đủ chu kỳ nghiệp vụ, mọi replica; xóa bằng `DROP INDEX CONCURRENTLY`, giữ sẵn lệnh tạo lại.
- ❌ Index trên cột cập nhật liên tục (`updated_at`, `view_count`) mà ít khi lọc theo nó → mất HOT, bloat nhanh.
- ❌ `REINDEX` định kỳ "cho chắc" theo cron mà không đo. ✅ Đo bloat (`pgstatindex`) và chỉ REINDEX CONCURRENTLY khi cần.
- ❌ Quên index cho FK ở bảng con lớn → xóa/cập nhật bảng cha chậm, JOIN chậm. ✅ Mặc định index mọi FK của bảng con lớn, trừ khi FK đã là cột đầu của index khác.
- ❌ Transaction mở hàng giờ (`idle in transaction`) → VACUUM không dọn được, bloat tăng. ✅ `idle_in_transaction_session_timeout`, giám sát `pg_stat_activity`.
- ✅ Ngân sách index: bảng OLTP ghi nhiều nên giữ số index ở mức tối thiểu cần cho các query thực tế; mỗi index mới phải có query cụ thể và số đo đi kèm.

## 💼 Câu hỏi phỏng vấn

1. Vì sao thêm index làm INSERT/UPDATE chậm hơn? Ở PostgreSQL có gì đặc biệt với UPDATE?
<details><summary>Đáp án</summary>

Mỗi index phải được cập nhật (tìm vị trí, có thể split page, ghi WAL). Ở PostgreSQL, UPDATE tạo phiên bản dòng mới ở vị trí mới nên **mọi** index đều phải thêm entry, kể cả khi cột được index không đổi — trừ trường hợp HOT update (không đổi cột được index và page còn chỗ). InnoDB/SQL Server/Oracle cập nhật tại chỗ nên secondary index không đổi khi cột của nó không đổi.
</details>

2. HOT update là gì, điều kiện và cách tăng tỷ lệ HOT?
<details><summary>Đáp án</summary>

Heap-Only Tuple: phiên bản mới nằm cùng page với bản cũ và không có cột được index nào đổi giá trị, nên không cần thêm entry index. Tăng tỷ lệ: không index cột hay cập nhật nếu không cần, hạ `fillfactor` để chừa chỗ trong page, giữ autovacuum chạy đều để dọn chỗ. Theo dõi qua `n_tup_hot_upd / n_tup_upd`.
</details>

3. `CREATE INDEX CONCURRENTLY` khác gì `CREATE INDEX`? Nhược điểm?
<details><summary>Đáp án</summary>

Không chặn INSERT/UPDATE/DELETE (chỉ giữ SHARE UPDATE EXCLUSIVE). Nhược: chậm hơn (quét bảng hai lần, chờ các transaction cũ), không chạy trong transaction block, nếu lỗi để lại index INVALID phải drop/reindex thủ công, và không chạy hai lệnh concurrently trên cùng bảng đồng thời.
</details>

4. Index bloat là gì? Phát hiện và xử lý ra sao?
<details><summary>Đáp án</summary>

Index chiếm nhiều page hơn cần do entry chết/page thưa sau UPDATE/DELETE, page split. Phát hiện: `pgstatindex()` (avg_leaf_density thấp), so kích thước với index build mới, query ước lượng bloat. Xử lý: đảm bảo autovacuum hiệu quả, xử lý transaction mở lâu, `REINDEX INDEX CONCURRENTLY` (PG 12+). PG 13/14 giảm bloat nhờ deduplication và bottom-up deletion.
</details>

5. Làm sao tìm index không dùng? Rủi ro khi xóa?
<details><summary>Đáp án</summary>

`pg_stat_user_indexes.idx_scan = 0` (loại PK/UNIQUE), xem `stats_reset`, `last_idx_scan` (PG 16+). Rủi ro: thống kê chưa đủ chu kỳ (job cuối tháng), index dùng trên replica (thống kê riêng mỗi node), index hỗ trợ FK hoặc ràng buộc. Xóa bằng `DROP INDEX CONCURRENTLY` và lưu định nghĩa để tạo lại.
</details>

6. Vì sao nên index cột foreign key ở PostgreSQL?
<details><summary>Đáp án</summary>

PG không tự tạo. Thiếu index: JOIN/lọc theo FK phải quét bảng con; mỗi DELETE/UPDATE khóa chính ở bảng cha phải quét bảng con để kiểm tra ràng buộc (thấy qua dòng `Trigger for constraint` trong EXPLAIN ANALYZE). MySQL InnoDB tự tạo index cho FK; Oracle thiếu index FK còn gây khóa bảng con.
</details>

7. Không có "missing index DMV", bạn tìm index còn thiếu trong PostgreSQL thế nào?
<details><summary>Đáp án</summary>

`pg_stat_statements` (sắp theo total_exec_time, xem block đọc/dòng trả về), `pg_stat_user_tables` (seq_scan, seq_tup_read lớn), slow query log `log_min_duration_statement` + `auto_explain` để có plan, rồi phân tích plan và thử index trên bản sao dữ liệu. Có thể dùng extension `hypopg` (bên thứ ba) để thử index giả định.
</details>

8. Có 2 index `(user_id)` và `(user_id, created_at)` trên `orders`. Nên giữ cả hai không?
<details><summary>Đáp án</summary>

Thường xóa `(user_id)` vì composite phục vụ mọi query lọc `user_id` (leftmost prefix), bớt chi phí ghi và chỗ. Giữ nếu nó là UNIQUE, nhỏ hơn nhiều và phục vụ index-only scan quan trọng, hoặc có đo đạc cho thấy khác biệt đáng kể. Quyết định dựa trên số đo.
</details>

## 🏋️ Bài tập

**Cơ bản**
- Liệt kê mọi index của 5 bảng bookstore kèm kích thước, `idx_scan`, và tổng kích thước index so với kích thước bảng (`pg_indexes_size` vs `pg_relation_size`).
- Chạy query FK-thiếu-index và đề xuất index cho từng kết quả (hoặc giải thích vì sao không cần).

**Trung bình**
- Đo thời gian 10.000 `UPDATE orders SET status = ...` ngẫu nhiên khi có và không có index trên `status`; so `n_tup_hot_upd`.
- Viết một migration Flyway tạo index CONCURRENTLY an toàn (non-transactional, `lock_timeout`, kiểm tra `indisvalid` sau khi chạy).

**Nâng cao**
- Tạo bảng có khóa chính UUIDv4 (`gen_random_uuid()`) và một bảng khóa bigint tăng dần; chèn 2 triệu dòng mỗi bảng, so kích thước PK index và `avg_leaf_density`, giải thích bằng page split ([Bài 3](03-clustered-nonclustered.md)).
- Viết script "index health report" trả về: index invalid, không dùng, trùng lặp, thừa tiền tố, FK thiếu index, index có density < 60%.

## 🔗 Tài liệu tham khảo

- [PostgreSQL: CREATE INDEX (Building Indexes Concurrently)](https://www.postgresql.org/docs/current/sql-createindex.html#SQL-CREATEINDEX-CONCURRENTLY)
- [PostgreSQL: REINDEX](https://www.postgresql.org/docs/current/sql-reindex.html)
- [PostgreSQL: Routine Vacuuming](https://www.postgresql.org/docs/current/routine-vacuuming.html)
- [PostgreSQL: Heap-Only Tuples (HOT)](https://www.postgresql.org/docs/current/storage-hot.html)
- [PostgreSQL: B-Tree Implementation (deduplication, bottom-up deletion)](https://www.postgresql.org/docs/current/btree.html)
- [PostgreSQL: Cumulative Statistics System](https://www.postgresql.org/docs/current/monitoring-stats.html)
- [PostgreSQL: pgstattuple](https://www.postgresql.org/docs/current/pgstattuple.html)
- [PostgreSQL: pg_stat_statements](https://www.postgresql.org/docs/current/pgstatstatements.html)
- [MySQL: Online DDL Operations](https://dev.mysql.com/doc/refman/8.0/en/innodb-online-ddl-operations.html)
- [SQL Server: Optimize index maintenance](https://learn.microsoft.com/sql/relational-databases/indexes/reorganize-and-rebuild-indexes)
- [Use The Index, Luke: Insert, Delete, Update performance](https://use-the-index-luke.com/sql/dml)
