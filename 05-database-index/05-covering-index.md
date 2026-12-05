# Bài 5: Covering Index & Index-Only Scan

> Chuyên đề: Database Index · [← Bài trước](04-composite-index.md) · [Roadmap](ROADMAP.md) · [Bài sau →](06-unique-partial-expression.md)

> **Bối cảnh:** báo cáo "doanh thu theo nhóm khách hàng" lọc `orders` theo khoảng `user_id`. Đã có index `(user_id)` nhưng query vẫn đọc gần như toàn bộ bảng 5 triệu dòng: index tìm ra TID rất nhanh, rồi DB phải **quay lại heap** hàng chục nghìn lần chỉ để lấy cột `total`. Nếu bản thân index đã chứa `total`, DB khỏi cần chạm vào bảng. Đó là **covering index**. Ở Postgres còn có một điều kiện ẩn: **visibility map**.

## 🎯 Mục tiêu

- Hiểu covering index và **index-only scan**: trả kết quả mà không đọc bảng.
- Dùng `INCLUDE` (PostgreSQL 11+, SQL Server) và biết cách làm tương đương ở MySQL, Oracle.
- Hiểu vì sao Postgres cần **visibility map**, `Heap Fetches` là gì, `VACUUM` liên quan thế nào.
- Cân nhắc đánh đổi: index to hơn, ghi chậm hơn, mất HOT update.

## 🧰 Chuẩn bị

- Container `pg-index` và dữ liệu từ **`seed.sql` ở [Bài 1](01-index-fundamentals.md)** (seed đã chạy `VACUUM (ANALYZE)` nên visibility map đã được thiết lập).
- `docker exec -it pg-index psql -U postgres -d bookstore`, rồi:

```sql
\timing on
SET max_parallel_workers_per_gather = 0;
```

## 📚 Lý thuyết

### Covering index là gì, tránh "quay lại bảng" (heap fetch / key lookup)

Một index **cover** (bao phủ) một query khi **mọi cột** query cần (trong `SELECT`, `WHERE`, `ORDER BY`, `GROUP BY`, `JOIN`) đều có trong index. Khi đó DB có thể trả kết quả chỉ từ index.

```
 Index Scan (không covering)                 Index-Only Scan (covering)
 ┌────────────────────────┐                  ┌──────────────────────────────────┐
 │ idx (user_id)          │                  │ idx (user_id) INCLUDE (total)    │
 │ user_id=7 → (812,3)  ──┼──► heap p.812    │ user_id=7 │ total=120.50         │ ✔ đủ dữ liệu
 │ user_id=7 → (40211,9)──┼──► heap p.40211  │ user_id=7 │ total=89.00          │ ✔
 │ user_id=8 → (1530,1) ──┼──► heap p.1530   │ user_id=8 │ total=301.20         │ ✔
 └────────────────────────┘   (random I/O)   └──────────────────────────────────┘
```

Bước "quay lại bảng" có tên khác nhau tùy hệ: **heap fetch** (Postgres), **Key Lookup / RID Lookup** (SQL Server), **TABLE ACCESS BY INDEX ROWID** (Oracle), tra **clustered index** theo PK (InnoDB). Khi `user_id` có correlation ≈ 0 (Bài 3), mỗi dòng nằm một heap page khác nhau, nên 100.000 dòng có thể nghĩa là ~37.000 heap page. Covering index biến số đó thành vài trăm page index đọc **tuần tự** theo leaf.

```sql
-- Không covering: cần total từ heap
CREATE INDEX idx_orders_user_id ON orders (user_id);

-- Covering cho: SELECT count(*), sum(total) FROM orders WHERE user_id BETWEEN ? AND ?
CREATE INDEX idx_orders_user_id_incl ON orders (user_id) INCLUDE (total);
```

Mẫu plan covering (**minh họa**):

```
Aggregate  (cost=3420.10..3420.11 rows=1 width=40) (actual time=21.812..21.813 rows=1 loops=1)
  Buffers: shared hit=386
  ->  Index Only Scan using idx_orders_user_id_incl on orders  (cost=0.43..2920.10 rows=100000 width=6) (actual time=0.031..14.902 rows=99871 loops=1)
        Index Cond: ((user_id >= 1) AND (user_id <= 20000))
        Heap Fetches: 0
        Buffers: shared hit=386
```

Index-only scan đặc biệt hữu ích cho: báo cáo/aggregate trên tập lớn, `EXISTS`/`count` theo khóa, lookup "nóng" chỉ cần vài cột, và JOIN mà bảng bên trong chỉ cần vài cột.

### `INCLUDE` (Postgres, SQL Server) và cách làm tương đương ở MySQL/Oracle

Có hai cách đưa cột vào index:

1. **Cột khóa (key column)**: `(user_id, created_at, total)`. Cột nằm trong mọi tầng của cây, tham gia sắp xếp, dùng được để seek, ORDER BY, kiểm tra UNIQUE.
2. **Cột `INCLUDE` (non-key / payload)**: `(user_id, created_at) INCLUDE (status, total)`. Cột **chỉ nằm ở leaf**, không tham gia sắp xếp hay UNIQUE, không dùng để seek.

```
 (user_id, created_at) INCLUDE (status, total)

 root/branch:  [ user_id | created_at ]                   ← chỉ cột khóa, page nhỏ gọn, fan-out cao
 leaf:         [ user_id | created_at ‖ status | total ] → TID
                 └──── sắp xếp ─────┘   └── payload ──┘
```

Ưu điểm của `INCLUDE`:

- Tầng trên của cây không phình (chỉ chứa cột khóa).
- **UNIQUE trên một số cột mà vẫn covering thêm cột khác**: `CREATE UNIQUE INDEX ... ON users (email) INCLUDE (full_name)`. Uniqueness chỉ xét `email`.
- Cột INCLUDE không cần có operator class B-tree (vd. kiểu không so sánh được vẫn đưa vào được).

Ví dụ cho "lịch sử 20 đơn gần nhất":

```sql
CREATE INDEX idx_orders_user_created_incl
    ON orders (user_id, created_at) INCLUDE (status, total);

SELECT created_at, status, total
FROM orders
WHERE user_id = 4242
ORDER BY created_at DESC
LIMIT 20;
-- → Index Only Scan Backward using idx_orders_user_created_incl
```

`INCLUDE` trong Postgres hỗ trợ B-tree (PG 11+), GiST (PG 12+), SP-GiST (PG 14+). Index B-tree có `INCLUDE` không dùng được deduplication.

| | PostgreSQL | MySQL (InnoDB) | SQL Server | Oracle |
|---|---|---|---|---|
| Cú pháp covering | `CREATE INDEX i ON t (a) INCLUDE (b, c)` | Thêm vào khóa: `INDEX i (a, b, c)` | `CREATE INDEX i ON t (a) INCLUDE (b, c)` | Thêm vào khóa: `CREATE INDEX i ON t (a, b, c)` |
| Có `INCLUDE`? | Có (PG 11+) | Không | Có (từ 2005) | Không |
| Cột "miễn phí" | Không | **PK** luôn có trong secondary | Clustered key luôn có trong nonclustered | Không (IOT: PK) |
| Plan báo covering | `Index Only Scan`, `Heap Fetches` | `Extra: Using index` | Không có Key Lookup; Index Seek/Scan | Không có `TABLE ACCESS BY INDEX ROWID` |
| Cần visibility map | **Có** | Không (nhưng xem ghi chú) | Không | Không |

> InnoDB: secondary index không lưu thông tin phiên bản dòng. Nếu page index vừa bị sửa bởi transaction mới hơn read view hiện tại, InnoDB vẫn phải tra clustered index để lấy đúng phiên bản. Vì vậy "Using index" chưa chắc 100% không chạm bảng dưới tải ghi cao.

### Visibility map & `VACUUM` ảnh hưởng index-only scan

Postgres dùng **MVCC**: mỗi dòng có nhiều phiên bản, thông tin "phiên bản nào thấy được với transaction nào" (`xmin`, `xmax`) nằm ở **heap**, không nằm ở index. Nên chỉ nhìn index thì Postgres **không biết** entry có thấy được hay không.

Giải pháp là **visibility map (VM)**: mỗi heap page có 1 bit **all-visible** (cùng 1 bit all-frozen dùng cho freeze), nghĩa là mọi tuple trong page đều thấy được với mọi transaction.

```
 Index-only scan, với mỗi entry:
   TID (block 812, ...) ──► visibility map: block 812 all-visible?
                               ├─ có   → dùng giá trị trong index, KHÔNG đọc heap
                               └─ không → đọc heap page 812 để kiểm tra  (Heap Fetches +1)

 visibility map của orders: 1 1 1 1 0 1 1 0 1 1 1 ...   (2 bit/page: all-visible + all-frozen; ~10 KB cho 41.700 page)
```

- **Ai bật bit?** `VACUUM` (kể cả autovacuum) sau khi dọn page.
- **Ai xóa bit?** Bất kỳ `INSERT/UPDATE/DELETE` nào chạm vào page.
- Plan báo `Heap Fetches: N`, đó là số lần phải đọc heap. Index Only Scan với `Heap Fetches` gần bằng số dòng thì chẳng khác Index Scan.
- Planner ước lượng dựa trên `pg_class.relallvisible / relpages`. Tỉ lệ thấp thì planner có thể không chọn Index Only Scan.

```sql
SELECT relname, relpages, relallvisible,
       round(100.0 * relallvisible / greatest(relpages, 1), 1) AS pct_all_visible
FROM pg_class WHERE relname = 'orders';
```

Thực tế:

- Bảng **ghi nhiều, đọc nhiều** (vd. `orders` mới): page gần đây luôn "bẩn"; cấu hình autovacuum mạnh tay hơn cho bảng đó (`ALTER TABLE orders SET (autovacuum_vacuum_scale_factor = 0.02)`).
- Bảng **chỉ insert** (log): từ **PG 13** autovacuum cũng chạy theo số dòng insert (`autovacuum_vacuum_insert_threshold`), nên VM được cập nhật mà không cần UPDATE/DELETE.
- Sau bulk load hoặc batch update lớn: chạy `VACUUM (ANALYZE) <bảng>` tay.

### Đánh đổi: index to hơn

| Được | Mất |
|---|---|
| Bỏ hẳn random I/O tới bảng, có thể nhanh hơn hàng chục lần | Index to hơn (mỗi cột thêm × số dòng), tốn RAM cache |
| Có thể đọc tuần tự theo leaf thay vì nhảy heap | Mỗi `INSERT` ghi nhiều byte hơn |
| Kết hợp ORDER BY/LIMIT như index thường | `UPDATE` cột INCLUDE cũng phải cập nhật index, **mất HOT update** ở Postgres |
| | Postgres: phụ thuộc VACUUM; MySQL: PK dài nên mọi index to |

Hướng dẫn:

- Chỉ covering cho query **nóng** hoặc **quét nhiều dòng**. Query lấy 1 dòng theo PK thì heap fetch 1 page không đáng kể.
- Đưa vào INCLUDE cột **nhỏ, ít bị UPDATE** (`total`, `status`), tránh cột to (`text` dài, `jsonb`).
- Đừng biến index thành "bản sao của bảng" (`INCLUDE` mọi cột). Lúc đó thà dùng clustered/IOT hoặc chấp nhận heap fetch.

## 🧪 Thực hành (Lab)

**Bước 1: Baseline, index không covering**

```sql
CREATE INDEX idx_orders_user_id ON orders (user_id);

EXPLAIN (ANALYZE, BUFFERS)
SELECT count(*), sum(total) FROM orders WHERE user_id BETWEEN 1 AND 20000;
```

Mẫu (**minh họa**):

```
Aggregate  (cost=45102.51..45102.52 rows=1 width=40) (actual time=412.338..412.339 rows=1 loops=1)
  Buffers: shared hit=1204 read=36410
  ->  Bitmap Heap Scan on orders  (cost=1395.43..44602.51 rows=100000 width=6) (actual time=22.104..398.017 rows=99871 loops=1)
        Recheck Cond: ((user_id >= 1) AND (user_id <= 20000))
        Heap Blocks: exact=37340
        ->  Bitmap Index Scan on idx_orders_user_id  (...)
              Index Cond: ((user_id >= 1) AND (user_id <= 20000))
```

`Heap Blocks: exact=37340`: gần 90% số page của bảng bị đọc để lấy ~100.000 giá trị `total`.

**Bước 2: Index covering với `INCLUDE`**

```sql
CREATE INDEX idx_orders_user_id_incl ON orders (user_id) INCLUDE (total);

EXPLAIN (ANALYZE, BUFFERS)
SELECT count(*), sum(total) FROM orders WHERE user_id BETWEEN 1 AND 20000;
```

Kỳ vọng: `Index Only Scan using idx_orders_user_id_incl`, `Heap Fetches: 0`, Buffers vài trăm (xem mẫu ở phần Lý thuyết). Thời gian giảm từ ~400 ms xuống ~20 ms (**minh họa**).

So sánh kích thước:

```sql
SELECT relname, pg_size_pretty(pg_relation_size(oid))
FROM pg_class WHERE relname IN ('idx_orders_user_id', 'idx_orders_user_id_incl');
```

**Bước 3: Phá visibility map bằng UPDATE**

```sql
UPDATE orders SET total = total + 0 WHERE user_id BETWEEN 1 AND 20000;   -- chạm ~37.000 page

SELECT relpages, relallvisible FROM pg_class WHERE relname = 'orders';
-- relallvisible có thể chưa cập nhật ngay (chỉ đổi khi VACUUM/ANALYZE), nhưng VM thì đã bị xóa bit

EXPLAIN (ANALYZE, BUFFERS)
SELECT count(*), sum(total) FROM orders WHERE user_id BETWEEN 1 AND 20000;
```

Mẫu (**minh họa**): vẫn `Index Only Scan` nhưng `Heap Fetches: 99871`, Buffers tăng vọt (hàng chục nghìn), thời gian ngang hoặc tệ hơn Bước 1. Index cũng có thêm entry chết (UPDATE cột `total` có trong index nên không HOT được).

> Autovacuum có thể chạy chen vào giữa các bước. Nếu `Heap Fetches` thấp bất ngờ, có thể autovacuum đã dọn xong.

**Bước 4: VACUUM khôi phục index-only scan**

```sql
VACUUM (ANALYZE) orders;

SELECT relpages, relallvisible FROM pg_class WHERE relname = 'orders';

EXPLAIN (ANALYZE, BUFFERS)
SELECT count(*), sum(total) FROM orders WHERE user_id BETWEEN 1 AND 20000;
-- Heap Fetches: 0 trở lại
```

**Bước 5: Covering + ORDER BY + LIMIT**

```sql
CREATE INDEX idx_orders_user_created_incl ON orders (user_id, created_at) INCLUDE (status, total);

EXPLAIN (ANALYZE, BUFFERS)
SELECT created_at, status, total
FROM orders WHERE user_id = 4242
ORDER BY created_at DESC LIMIT 20;
-- Index Only Scan Backward, Heap Fetches: 0, Buffers ~3–4

EXPLAIN (ANALYZE, BUFFERS)
SELECT id, created_at, status, total
FROM orders WHERE user_id = 4242
ORDER BY created_at DESC LIMIT 20;
-- Thêm cột id (không có trong index) → quay lại Index Scan (đọc heap)
```

Bài học: chỉ cần **một** cột ngoài index là mất index-only scan. Ở InnoDB thì `id` (PK) có sẵn trong mọi secondary index.

**Bước 6: UNIQUE + INCLUDE**

```sql
CREATE UNIQUE INDEX ux_users_email_incl ON users (email) INCLUDE (full_name);

EXPLAIN (ANALYZE, BUFFERS)
SELECT full_name FROM users WHERE email = 'user4242@example.com';
-- Index Only Scan; uniqueness chỉ xét email
```

**Bước 7: Dọn dẹp**

```sql
DROP INDEX IF EXISTS idx_orders_user_id, idx_orders_user_id_incl,
    idx_orders_user_created_incl, ux_users_email_incl;
VACUUM (ANALYZE) orders;
RESET max_parallel_workers_per_gather;
```

## ⚠️ Lỗi thường gặp & Best practices

- ❌ **Thấy `Index Only Scan` là yên tâm.** ✅ Luôn nhìn `Heap Fetches`; con số lớn nghĩa là VM chưa được cập nhật, cần VACUUM hoặc chỉnh autovacuum.
- ❌ **`SELECT *` rồi mong covering.** ✅ Chỉ chọn cột cần dùng; ORM (JPA) nên dùng projection/DTO cho query nóng.
- ❌ **INCLUDE cột hay bị UPDATE** (vd. `updated_at`, `view_count`) nên mất HOT update, bloat index. ✅ Chỉ include cột ổn định.
- ❌ **INCLUDE cột lớn** (`description`, `jsonb`) khiến index phình gần bằng bảng. ✅ Giữ payload nhỏ.
- ❌ **Đưa cột chỉ để hiển thị vào phần khóa** (`(user_id, created_at, status, total)`) nên branch page phình, không dùng được deduplication. ✅ Dùng `INCLUDE` khi cột không cần cho seek/sort.
- ❌ **Quên rằng MySQL tự có PK trong secondary index** nên thêm `id` vào khóa một cách thừa. ✅ `INDEX (user_id, created_at)` đã covering cho `SELECT id ... WHERE user_id = ?`.
- ✅ Sau bulk load, chạy `VACUUM (ANALYZE)` để index-only scan hoạt động ngay.

## 💼 Câu hỏi phỏng vấn

**1. Covering index là gì?**

<details><summary>Đáp án</summary>

Index chứa đủ mọi cột mà query cần, nên DB trả kết quả chỉ từ index (index-only scan), không phải quay lại bảng lấy dòng. Tiết kiệm random I/O, đặc biệt khi quét nhiều dòng hoặc dòng rải rác trên bảng.
</details>

**2. Khác nhau giữa cột khóa và cột `INCLUDE`?**

<details><summary>Đáp án</summary>

Cột khóa nằm ở mọi tầng cây, tham gia sắp xếp, dùng được để seek, ORDER BY, và tính trong UNIQUE. Cột INCLUDE chỉ nằm ở leaf, không sắp xếp, không seek, không tính uniqueness. INCLUDE giữ tầng trên nhỏ gọn và cho phép "UNIQUE trên A nhưng covering cả B".
</details>

**3. Vì sao Postgres cần visibility map cho index-only scan, còn SQL Server/Oracle thì không?**

<details><summary>Đáp án</summary>

Index Postgres không lưu thông tin phiên bản (xmin/xmax); visibility chỉ có ở heap. VM đánh dấu page mà mọi tuple đều visible, nhờ đó bỏ qua việc đọc heap. SQL Server/Oracle quản lý phiên bản khác (undo/version store, khóa) nên đọc index là đủ biết dữ liệu hiện hành. InnoDB vẫn có trường hợp phải tra clustered index khi page index mới bị sửa.
</details>

**4. `Heap Fetches: 50000` trong plan Index Only Scan nghĩa là gì? Xử lý thế nào?**

<details><summary>Đáp án</summary>

50.000 entry nằm trên heap page chưa được đánh dấu all-visible nên phải đọc heap để kiểm tra, gần như mất lợi ích index-only. Nguyên nhân: nhiều ghi gần đây, autovacuum chưa chạy kịp. Xử lý: `VACUUM` bảng; tinh chỉnh autovacuum cho bảng (`autovacuum_vacuum_scale_factor`, `autovacuum_vacuum_insert_scale_factor`); với bảng chỉ insert, PG 13+ autovacuum theo số insert.
</details>

**5. Làm covering index trong MySQL và Oracle khi không có `INCLUDE`?**

<details><summary>Đáp án</summary>

Thêm cột vào cuối phần khóa: `(a, b, c)`. MySQL InnoDB còn tự có PK trong mọi secondary index, nên PK luôn được cover. Oracle có thể dùng IOT nếu muốn bảng chính là index. Kiểm tra bằng plan: MySQL `Using index`, Oracle không còn bước `TABLE ACCESS BY INDEX ROWID`.
</details>

**6. Covering index có nhược điểm gì?**

<details><summary>Đáp án</summary>

Index to hơn (tốn đĩa, RAM, backup), ghi chậm hơn, và nếu cột được include hay bị UPDATE thì Postgres mất HOT update, sinh thêm entry/bloat. Ở Postgres còn phụ thuộc VACUUM. Thêm cột "cho chắc" có thể biến index thành bản sao của bảng.
</details>

**7. Query `SELECT id, total FROM orders WHERE user_id = ?`: index `(user_id) INCLUDE (total)` có covering không, ở Postgres và MySQL?**

<details><summary>Đáp án</summary>

Postgres: không, vì thiếu `id`; cần `INCLUDE (id, total)`. MySQL: index `(user_id, total)` đã covering vì `id` là PK nằm sẵn trong secondary index.
</details>

## 🏋️ Bài tập

**Cơ bản**
1. Tạo index covering cho `SELECT id, title, price FROM books WHERE category = ? ORDER BY price LIMIT 20`. Xác nhận `Index Only Scan` và `Heap Fetches: 0`.
2. Dùng `pg_class` tính tỉ lệ `relallvisible/relpages` của các bảng trong `bookstore` ngay sau seed.

**Trung bình**
3. Tạo index để `SELECT status, count(*), sum(total) FROM orders WHERE created_at >= now() - interval '30 days' GROUP BY status` chạy bằng Index Only Scan. So sánh Buffers với index chỉ có `(created_at)`. Vì sao chênh lệch ở đây nhỏ hơn ví dụ `user_id`? (gợi ý: correlation, Bài 3)
4. Viết câu `CREATE INDEX` tương đương cho MySQL và SQL Server với query ở bài 3.

**Nâng cao**
5. Cấu hình `ALTER TABLE orders SET (autovacuum_vacuum_scale_factor = 0.01, autovacuum_vacuum_threshold = 1000);`, chạy UPDATE như Bước 3, rồi chờ và theo dõi `pg_stat_user_tables.last_autovacuum` và `Heap Fetches` theo thời gian. Ghi lại sau bao lâu index-only scan "hồi phục". Nhớ `ALTER TABLE orders RESET (autovacuum_vacuum_scale_factor, autovacuum_vacuum_threshold);` khi xong.

## 🔗 Tài liệu tham khảo

- PostgreSQL: [Index-Only Scans and Covering Indexes](https://www.postgresql.org/docs/current/indexes-index-only-scans.html) · [Visibility Map](https://www.postgresql.org/docs/current/storage-vm.html) · [Routine Vacuuming](https://www.postgresql.org/docs/current/routine-vacuuming.html) · [CREATE INDEX (INCLUDE)](https://www.postgresql.org/docs/current/sql-createindex.html)
- MySQL: [How MySQL Uses Indexes](https://dev.mysql.com/doc/refman/8.0/en/mysql-indexes.html) · [Clustered and Secondary Indexes](https://dev.mysql.com/doc/refman/8.0/en/innodb-index-types.html)
- SQL Server: [Create indexes with included columns](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/create-indexes-with-included-columns)
- Oracle: [Optimizer Access Paths](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-access-paths.html)
- Use The Index, Luke: [Index-Only Scan: Avoiding Table Access](https://use-the-index-luke.com/sql/clustering/index-only-scan-covering-index)
