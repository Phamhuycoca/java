# Bài 4: Composite Index (Multi-column) ⭐

> Chuyên đề: Database Index · [← Bài trước](03-clustered-nonclustered.md) · [Roadmap](ROADMAP.md) · [Bài sau →](05-covering-index.md)

> **Bối cảnh:** trang admin bookstore có widget "20 đơn PENDING mới nhất", trang người dùng có "lịch sử đơn hàng". Team đã tạo `idx_orders_status` và `idx_orders_created_at` riêng lẻ nhưng widget vẫn chậm. Thêm index `(created_at, status)` cũng không đỡ. Vấn đề là **thứ tự cột** trong composite index. Đây là chủ đề hay bị hỏi phỏng vấn nhất về index, và cũng là chỗ dễ sai nhất trong thực tế.

## 🎯 Mục tiêu

- Hiểu composite index được **sắp xếp như danh bạ điện thoại** và quy tắc **leftmost prefix**.
- Chọn thứ tự cột theo nguyên tắc **bằng (`=`) trước, khoảng (range) sau**.
- Thiết kế một index phục vụ đồng thời `WHERE` và `ORDER BY ... LIMIT`.
- Biết **skip scan** là gì, hệ nào hỗ trợ (Oracle, MySQL 8.0.13+, PostgreSQL 18).
- So sánh **một composite index** với **nhiều single-column index** kết hợp qua bitmap AND/OR.

## 🧰 Chuẩn bị

- Container `pg-index` và dữ liệu từ **`seed.sql` ở [Bài 1](01-index-fundamentals.md)**; trạng thái đầu chỉ có index PK.
- `docker exec -it pg-index psql -U postgres -d bookstore`, rồi:

```sql
\timing on
SET max_parallel_workers_per_gather = 0;   -- plan dễ đọc hơn, chỉ trong session
```

## 📚 Lý thuyết

### Quy tắc leftmost prefix

Composite index `(a, b, c)` sắp xếp entry theo `a`, trong cùng `a` thì theo `b`, trong cùng `(a, b)` thì theo `c`. Giống danh bạ sắp theo **(họ, tên, tên đệm)**: tìm được nhanh mọi người họ "Nguyễn", hoặc "Nguyễn Văn"; nhưng tìm mọi người **tên** "An" thì phải lật cả cuốn.

```
 idx_orders_status_created_at (status, created_at)
 leaf (đã sắp xếp):
 ┌───────────────────────────────┬──────────────────────────┬─────────────────────────────┬─────────────────────────┐
 │ CANCELLED 2021-01-01 … 2025-… │ PAID 2021-01-01 … 2025-… │ PENDING 2021-01-01 … 2025-… │ SHIPPED 2021-01-01 … …  │
 └───────────────────────────────┴──────────────────────────┴─────────────────────────────┴─────────────────────────┘
   trong mỗi status, created_at tăng dần ──►
```

Với index `(a, b, c)`:

| Điều kiện | Dùng index để "seek" (thu hẹp vùng quét)? |
|---|---|
| `a = ?` | ✅ |
| `a = ? AND b = ?` | ✅ |
| `a = ? AND b = ? AND c = ?` | ✅ |
| `a = ? AND c = ?` | ✅ seek theo `a`; `c` chỉ được lọc trong vùng của `a` |
| `b = ?` / `c = ?` / `b = ? AND c = ?` | ❌ không seek được (trước PG 18); xem skip scan |

> **Chi tiết Postgres:** với điều kiện chỉ trên cột không đứng đầu, Postgres (≤ 17) **vẫn có thể** dùng index bằng cách quét **toàn bộ** index (rẻ hơn quét bảng nếu index nhỏ hơn nhiều so với bảng). Docs gọi đây là điều kiện trên cột bên phải "được kiểm tra trong index, giúp bớt truy cập bảng, nhưng không thu hẹp phần index phải quét". Đó không phải seek.

Hệ quả: index `(a, b)` thường **thay thế được** index `(a)` (index đơn trên `a` thành thừa, xem [Bài 10](10-index-maintenance.md)), nhưng **không** thay được index `(b)`.

### Thứ tự cột: bằng (`=`) trước, khoảng (range) sau

Query widget admin:

```sql
SELECT id, user_id, total, created_at
FROM orders
WHERE status = 'PENDING'
  AND created_at >= '2025-01-01' AND created_at < '2025-02-01';
```

**Cách A: `(created_at, status)`, cột range đứng trước**

```
 leaf: … │2025-01-01 PAID│2025-01-01 SHIPPED│2025-01-01 PENDING│2025-01-01 SHIPPED│ … │2025-01-31 CANCELLED│ …
          ▲ bắt đầu                                                                                    ▲ kết thúc
          đọc MỌI entry trong tháng 1 (mọi status), lọc status trong index → chỉ giữ ~3%
```

**Cách B: `(status, created_at)`, cột `=` đứng trước**

```
 leaf: … │PAID 2025-12-…│PENDING 2024-12-31│▶PENDING 2025-01-01 … PENDING 2025-01-31│PENDING 2025-02-01│ …
                                             ▲ bắt đầu                              ▲ kết thúc
          đọc ĐÚNG các entry cần lấy, liền nhau
```

Với 5 triệu đơn trải 1.800 ngày, một tháng có ~83.000 đơn, trong đó ~2.500 đơn PENDING. Cách A đọc ~83.000 entry index; cách B đọc ~2.500. Postgres hiển thị cả hai cột trong `Index Cond` ở **cả hai** cách, nên phải nhìn **Buffers** mới thấy khác biệt.

Quy tắc chung (với B-tree):

1. Cột so sánh **bằng** (`=`, `IN` ngắn, `IS NULL`) đứng **trước**.
2. Cột **range** (`<`, `>`, `BETWEEN`, `LIKE 'x%'`) đứng **sau**. Sau cột range đầu tiên, các cột tiếp theo không còn giúp thu hẹp vùng quét (chỉ dùng để lọc hoặc covering).
3. Trong nhóm cột `=`, thứ tự ít quan trọng hơn với query này. Hãy chọn theo **query khác** cần dùng chung index (leftmost prefix), chứ không phải "cột selectivity cao nhất đứng đầu" một cách máy móc.

### Composite index phục vụ cả `WHERE` + `ORDER BY`

Leaf đã sắp xếp, nên nếu mọi cột đứng trước cột sắp xếp đều bị **cố định bằng `=`**, kết quả ra từ index **đã đúng thứ tự**: không cần Sort, dừng ngay khi đủ `LIMIT`.

```sql
-- "20 đơn PENDING mới nhất"
SELECT id, user_id, total, created_at
FROM orders
WHERE status = 'PENDING'
ORDER BY created_at DESC
LIMIT 20;
```

| Index | Plan (khái quát) | Đọc bao nhiêu |
|---|---|---|
| không có | Seq Scan + top-N heapsort | 5 triệu dòng |
| `(status)` | Bitmap Heap Scan ~150.000 dòng + Sort | ~150.000 dòng |
| `(status, created_at)` | **Index Scan Backward**, Limit, không Sort | 20 entry + ≤ 20 heap page |

Tương tự cho lịch sử đơn của một user: `WHERE user_id = ? ORDER BY created_at DESC LIMIT 20` cần `(user_id, created_at)`. Thêm điều kiện `AND status = 'PAID'` thì dùng `(user_id, status, created_at)`.

Khi nào **không** tránh được Sort:

- Cột đứng trước bị lọc theo **range** hoặc `IN` nhiều giá trị: `WHERE status IN ('PENDING','PAID') ORDER BY created_at` (index trả `PAID...` rồi `PENDING...`, không phải thứ tự `created_at` chung).
- Hướng sắp xếp **trộn** không khớp: `ORDER BY category ASC, price DESC` cần index `(category, price DESC)`. Index `(category, price)` không dùng được vì quét ngược cho ra `category DESC, price DESC`.
- `ORDER BY` cột không có trong index, hoặc theo biểu thức.

### Skip scan (Oracle, MySQL 8.0.13+, Postgres 18)

**Skip scan** cho phép dùng index `(a, b)` khi query chỉ lọc theo `b`, với điều kiện cột `a` có **ít giá trị khác nhau**. DB coi như chạy `a = v1 AND b ...`, `a = v2 AND b ...`, ... cho từng giá trị của `a`, **nhảy** qua phần còn lại.

```
 index (status, created_at), query: WHERE created_at >= '2025-01-01' AND created_at < '2025-01-02'

 │CANCELLED … ▶[01-01]◀ … │PAID … ▶[01-01]◀ … │PENDING … ▶[01-01]◀ … │SHIPPED … ▶[01-01]◀ … │
              seek #1              seek #2               seek #3                 seek #4
```

4 lần seek nhỏ thay vì quét toàn index. Nếu `a` có hàng triệu giá trị thì skip scan vô nghĩa, nên optimizer tự cân nhắc.

| Hệ quản trị | Skip scan | Ghi chú |
|---|---|---|
| PostgreSQL | **Từ PG 18** cho B-tree nhiều cột | PG ≤ 17 (bản dùng trong lab): không có; chỉ quét toàn index hoặc Seq Scan. PG 18 thêm dòng `Index Searches: N` vào `EXPLAIN ANALYZE` |
| MySQL (InnoDB) | **Từ 8.0.13** | `EXPLAIN` hiện `Using index for skip scan`; điều kiện: một bảng, không `GROUP BY`/`DISTINCT`, query chỉ dùng cột có trong index |
| SQL Server | Không có skip scan tổng quát | Thường phải tạo thêm index hoặc viết lại query |
| Oracle | **Index skip scan** (từ 9i) | Plan hiện `INDEX SKIP SCAN` |

Đừng thiết kế index dựa vào skip scan. Đó là "cứu cánh" khi đã có index sẵn, không phải lý do để bỏ qua quy tắc leftmost prefix.

### Một composite vs nhiều single-column index (bitmap AND/OR)

Postgres có thể **kết hợp** nhiều index trong một query:

```
 WHERE author_id BETWEEN 1 AND 500 AND published_at >= '2020-01-01'

  Bitmap Index Scan idx_books_author_id      Bitmap Index Scan idx_books_published_at
  → bitmap page/tuple: 0110010...            → bitmap: 0100011...
                 └──────────── BitmapAnd ────────────┘
                              → 0100010...  → Bitmap Heap Scan (đọc heap theo thứ tự block)
```

- `BitmapAnd` cho `AND`, `BitmapOr` cho `OR`. Mỗi index phải được quét **hết phần khớp** rồi mới giao/hợp, nên không dừng sớm được và **không** trả thứ tự (không giúp `ORDER BY ... LIMIT`).
- Bitmap quá lớn so với `work_mem` thì chuyển sang mức page (lossy), phải `Recheck` lại điều kiện trên heap.

| | Một composite `(a, b)` | Hai index `(a)` + `(b)` |
|---|---|---|
| `a = ? AND b = ?` | Tốt nhất: 1 lần seek, đọc đúng entry | Được (BitmapAnd), nhưng đọc nhiều entry hơn |
| Chỉ `a = ?` | Được (leftmost) | Được |
| Chỉ `b = ?` | Không seek (trừ skip scan) | Được |
| `a = ? OR b = ?` | Không phù hợp | Được (BitmapOr) |
| `WHERE a = ? ORDER BY b LIMIT n` | Rất tốt, không Sort | Kém |
| Chi phí ghi/dung lượng | 1 index | 2 index |

Kết luận: query **chính, chạy nhiều** thì dùng composite đúng thứ tự. Bộ lọc **tùy biến** (màn hình tìm kiếm nhiều tiêu chí tùy chọn) thì vài index đơn cột kết hợp bitmap linh hoạt hơn.

**So sánh 4 hệ quản trị:**

| Khía cạnh | PostgreSQL | MySQL (InnoDB) | SQL Server | Oracle |
|---|---|---|---|---|
| Cú pháp | `CREATE INDEX i ON t (a, b DESC)` | `CREATE INDEX i ON t (a, b DESC)` | `CREATE INDEX i ON t (a, b DESC)` | `CREATE INDEX i ON t (a, b DESC)` |
| Số cột tối đa | 32 (tính cả `INCLUDE`) | 16 | 32 (từ 2016) | 32 |
| Leftmost prefix | Có | Có | Có | Có |
| Skip scan | PG 18+ | 8.0.13+ | Không | Có |
| Kết hợp nhiều index | BitmapAnd / BitmapOr | Index Merge (intersection/union/sort-union) | Index intersection (hash/merge join giữa các index) | Bitmap conversion từ B-tree (`BITMAP CONVERSION FROM ROWIDS`), `BITMAP AND/OR` |
| Ẩn PK trong secondary | Không | Có (PK nối thêm vào cuối) | Có (clustered key) | Không (heap) |

> InnoDB nối PK vào cuối mọi secondary index, nên index `(status)` trên bảng `orders(id PK)` thực chất là `(status, id)`. Vì vậy `WHERE status = ? ORDER BY id` dùng được index không cần Sort.

## 🧪 Thực hành (Lab)

**Bước 1: Đo baseline widget "20 đơn PENDING mới nhất"**

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, user_id, total, created_at
FROM orders WHERE status = 'PENDING'
ORDER BY created_at DESC LIMIT 20;
```

Mẫu (**minh họa**):

```
Limit  (cost=111393.20..111393.25 rows=20 width=30) (actual time=612.410..612.415 rows=20 loops=1)
  Buffers: shared hit=2304 read=39396
  ->  Sort  (cost=111393.20..111768.20 rows=150000 width=30) (actual time=612.408..612.411 rows=20 loops=1)
        Sort Key: created_at DESC
        Sort Method: top-N heapsort  Memory: 27kB
        ->  Seq Scan on orders  (cost=0.00..107400.00 rows=150000 width=30) (actual time=0.020..590.877 rows=149918 loops=1)
              Filter: (status = 'PENDING'::text)
              Rows Removed by Filter: 4850082
```

**Bước 2: Index đơn `(status)`**

```sql
CREATE INDEX idx_orders_status ON orders (status);
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, user_id, total, created_at
FROM orders WHERE status = 'PENDING'
ORDER BY created_at DESC LIMIT 20;
```

Kỳ vọng: `Bitmap Index Scan` + `Bitmap Heap Scan` đọc ~150.000 dòng rồi `Sort`. Nhanh hơn nhưng vẫn chạm hàng chục nghìn page (PENDING rải đều khắp bảng).

**Bước 3: Composite `(status, created_at)`**

```sql
CREATE INDEX idx_orders_status_created_at ON orders (status, created_at);
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, user_id, total, created_at
FROM orders WHERE status = 'PENDING'
ORDER BY created_at DESC LIMIT 20;
```

Mẫu (**minh họa**):

```
Limit  (cost=0.43..80.12 rows=20 width=30) (actual time=0.035..0.090 rows=20 loops=1)
  Buffers: shared hit=24
  ->  Index Scan Backward using idx_orders_status_created_at on orders  (cost=0.43..597710.43 rows=150000 width=30) (actual time=0.034..0.086 rows=20 loops=1)
        Index Cond: (status = 'PENDING'::text)
```

Từ ~600 ms / ~41.000 page xuống ~0,1 ms / 24 page. Lưu ý `idx_orders_status` giờ **thừa** vì `(status, created_at)` đã phục vụ mọi query chỉ lọc `status`.

**Bước 4: Bằng trước, range sau**

```sql
DROP INDEX idx_orders_status;
CREATE INDEX idx_orders_created_at_status ON orders (created_at, status);

-- Ép planner dùng từng index bằng cách tắt tạm index kia trong transaction
BEGIN;
DROP INDEX idx_orders_status_created_at;          -- DROP trong transaction, sẽ ROLLBACK
EXPLAIN (ANALYZE, BUFFERS)
SELECT count(*) FROM orders
WHERE status = 'PENDING'
  AND created_at >= now() - interval '60 days' AND created_at < now() - interval '30 days';
ROLLBACK;

BEGIN;
DROP INDEX idx_orders_created_at_status;
EXPLAIN (ANALYZE, BUFFERS)
SELECT count(*) FROM orders
WHERE status = 'PENDING'
  AND created_at >= now() - interval '60 days' AND created_at < now() - interval '30 days';
ROLLBACK;
```

> `DROP INDEX` trong transaction giữ khóa **ACCESS EXCLUSIVE** trên bảng tới khi `ROLLBACK`. Mẹo này chỉ dùng trong lab, **không** dùng trên production.

So sánh `Buffers` của hai plan (**minh họa**): `(created_at, status)` khoảng 300+ page index; `(status, created_at)` khoảng 10–15 page. Cả hai đều có `Index Cond` chứa cả hai cột, nhưng chỉ cách thứ hai thu hẹp vùng quét theo cả hai.

**Bước 5: Leftmost prefix và skip scan**

```sql
DROP INDEX idx_orders_created_at_status;

EXPLAIN (ANALYZE, BUFFERS)
SELECT count(*) FROM orders
WHERE created_at >= now() - interval '1 day';
```

Trên **PG 17**: chỉ có `idx_orders_status_created_at` nên planner chọn `Seq Scan`, hoặc `Index Only Scan` quét **toàn bộ** index với `Index Cond: (created_at >= ...)`. Buffers lớn cỡ toàn index. Trên **PG 18** (thử bằng `postgres:18` nếu muốn): planner có thể dùng skip scan, Buffers chỉ vài chục, `Index Searches` khoảng 5 (4 giá trị status, thêm lượt dò kết thúc; con số cụ thể có thể khác).

**Bước 6: BitmapAnd / BitmapOr với index đơn cột**

```sql
CREATE INDEX idx_books_author_id    ON books (author_id);
CREATE INDEX idx_books_published_at ON books (published_at);

EXPLAIN (ANALYZE, BUFFERS)
SELECT id, title FROM books
WHERE author_id BETWEEN 1 AND 500 AND published_at >= '2020-01-01';
-- Có thể thấy BitmapAnd (tùy ước lượng; planner có thể chỉ chọn một index + Filter)

EXPLAIN (ANALYZE, BUFFERS)
SELECT id, title FROM books
WHERE author_id = 42 OR published_at = '2001-09-11';
-- BitmapOr của hai Bitmap Index Scan
```

Thử thêm composite `(author_id, published_at)` và so sánh Buffers với BitmapAnd ở query đầu.

**Bước 7: Dọn dẹp**

```sql
DROP INDEX IF EXISTS idx_orders_status, idx_orders_status_created_at, idx_orders_created_at_status,
    idx_books_author_id, idx_books_published_at, idx_books_author_id_published_at;
RESET max_parallel_workers_per_gather;
```

## ⚠️ Lỗi thường gặp & Best practices

- ❌ **"Cột selectivity cao nhất luôn đứng đầu."** Quy tắc nửa đúng. ✅ Đầu tiên đặt các cột `=` trước cột range; sau đó chọn thứ tự để index phục vụ được **nhiều query nhất** (leftmost prefix) và `ORDER BY`.
- ❌ **Đặt cột range lên đầu** (`created_at, status`) cho query lọc `status = ?`. ✅ `(status, created_at)`.
- ❌ **Tạo cả `(a)`, `(a, b)`, `(a, b, c)`.** Hai cái đầu thừa. ✅ Giữ `(a, b, c)` (trừ khi `(a)` nhỏ hơn hẳn và query trên `a` cực nóng).
- ❌ **Index mọi tổ hợp cột** cho màn hình tìm kiếm nhiều bộ lọc. ✅ Vài index đơn cột cho bộ lọc phổ biến + bitmap, hoặc composite cho 1–2 tổ hợp chính.
- ❌ **Kỳ vọng `IN (...)` nhiều giá trị ở cột đầu vẫn giữ thứ tự cho `ORDER BY`.** ✅ Viết `UNION ALL` cho từng giá trị với `LIMIT` riêng, hoặc chấp nhận Sort.
- ❌ **Composite quá rộng (6–8 cột)** "để covering": index to, ghi chậm. ✅ Cân nhắc `INCLUDE` ([Bài 5](05-covering-index.md)) cho cột chỉ cần đọc ra.
- ✅ Kiểm tra bằng `EXPLAIN (ANALYZE, BUFFERS)`: nhìn **Buffers** và việc có node `Sort` hay không, đừng chỉ nhìn tên index.

## 💼 Câu hỏi phỏng vấn

**1. Giải thích quy tắc leftmost prefix.**

<details><summary>Đáp án</summary>

Composite index `(a, b, c)` sắp theo `a`, rồi `b`, rồi `c`. Index thu hẹp được vùng quét cho các điều kiện trên một **tiền tố** liên tục từ trái: `a`, `(a, b)`, `(a, b, c)`. Điều kiện chỉ trên `b` hoặc `c` không seek được (trừ skip scan), vì các giá trị `b` rải rác trong mọi nhóm `a`.
</details>

**2. Có index `(a, b)`. Query `WHERE b = 5 AND a = 3` có dùng được không?**

<details><summary>Đáp án</summary>

Có. Thứ tự điều kiện trong `WHERE` không quan trọng, optimizer tự sắp lại. Điều quan trọng là thứ tự cột trong **index** và loại toán tử trên từng cột.
</details>

**3. Query `WHERE status = ? AND created_at > ?`: index `(status, created_at)` hay `(created_at, status)`? Vì sao?**

<details><summary>Đáp án</summary>

`(status, created_at)`. Với cột `=` đứng trước, các entry khớp nằm **liền nhau** (một status, created_at tăng dần), DB seek tới điểm đầu và đọc đúng các entry cần. Nếu `created_at` đứng trước, DB phải đọc mọi entry trong khoảng thời gian (mọi status) rồi lọc status. Nguyên tắc: equality trước, range sau.
</details>

**4. Làm sao để `WHERE user_id = ? ORDER BY created_at DESC LIMIT 20` không cần Sort?**

<details><summary>Đáp án</summary>

Tạo index `(user_id, created_at)` (hoặc `(user_id, created_at DESC)`). Với `user_id` cố định, các entry đã sắp theo `created_at`; DB quét ngược và dừng sau 20 dòng. Nếu thêm `AND status = ?` thì index `(user_id, status, created_at)`.
</details>

**5. Skip scan là gì? Hệ nào hỗ trợ?**

<details><summary>Đáp án</summary>

Kỹ thuật dùng composite index khi query không lọc cột đầu: DB lần lượt "nhảy" qua từng giá trị distinct của cột đầu và seek theo cột sau. Hiệu quả khi cột đầu có ít giá trị. Oracle có từ lâu (`INDEX SKIP SCAN`), MySQL từ 8.0.13, PostgreSQL từ 18. SQL Server không có skip scan tổng quát.
</details>

**6. Một composite index hay nhiều index đơn cột?**

<details><summary>Đáp án</summary>

Composite đúng thứ tự tốt nhất cho một query cụ thể chạy nhiều (seek chính xác, hỗ trợ ORDER BY/LIMIT, có thể covering). Nhiều index đơn cột linh hoạt hơn cho tổ hợp lọc tùy biến và `OR`, kết hợp qua BitmapAnd/BitmapOr (Postgres) hay Index Merge (MySQL), nhưng phải đọc hết phần khớp của từng index và không giữ thứ tự. Thực tế thường kết hợp cả hai, dựa trên workload đo được.
</details>

**7. Khi có index `(a, b)`, index `(a)` có còn cần không?**

<details><summary>Đáp án</summary>

Thường là không: `(a, b)` phục vụ mọi query mà `(a)` phục vụ. Ngoại lệ: `(a)` nhỏ hơn đáng kể và query trên `a` rất nóng, hoặc `(a)` là UNIQUE (ràng buộc khác). Index thừa vẫn tốn chi phí ghi và dung lượng.
</details>

**8. Vì sao `WHERE status IN ('PAID','PENDING') ORDER BY created_at LIMIT 10` vẫn có Sort dù có index `(status, created_at)`?**

<details><summary>Đáp án</summary>

Index trả các entry theo `(status, created_at)`: toàn bộ PAID theo thời gian rồi mới đến PENDING. Gộp hai nhóm thì không còn thứ tự theo `created_at`, nên cần Sort (hoặc Merge Append nếu viết thành `UNION ALL` hai nhánh, mỗi nhánh `ORDER BY ... LIMIT 10`).
</details>

**9. Trong InnoDB, index `(status)` trên bảng có PK `id` thực chất là gì?**

<details><summary>Đáp án</summary>

Là `(status, id)`, vì InnoDB nối PK vào cuối mọi secondary index. Nên `WHERE status = ? ORDER BY id` hoặc `WHERE status = ? AND id > ?` (keyset pagination) dùng index rất hiệu quả, và query chỉ cần `status, id` là covering.
</details>

## 🏋️ Bài tập

**Cơ bản**
1. Với index `(user_id, status, created_at)`, đánh dấu query nào **seek** được, query nào chỉ lọc trong index, query nào không dùng được: (a) `user_id = 1`; (b) `status = 'PAID'`; (c) `user_id = 1 AND created_at > now() - interval '1 year'`; (d) `user_id = 1 AND status = 'PAID' ORDER BY created_at DESC`; (e) `user_id = 1 ORDER BY created_at`.
2. Tạo index cho "lịch sử 20 đơn gần nhất của user 4242" và chứng minh plan không có `Sort`.

**Trung bình**
3. Màn hình admin lọc đơn theo `status` (bắt buộc), khoảng `total` (tùy chọn), sắp theo `created_at DESC`, phân trang 50 dòng. Đề xuất index, giải thích vì sao **không** đưa `total` vào giữa.
4. Query sách: `WHERE category = 'Technology' ORDER BY price DESC, published_at ASC LIMIT 10`. Tạo index sao cho plan không có Sort.

**Nâng cao**
5. Viết lại `WHERE status IN ('PAID','PENDING') ORDER BY created_at DESC LIMIT 10` thành dạng `UNION ALL` hai nhánh để dùng `(status, created_at)` không cần sort toàn bộ. So sánh Buffers. Nếu có Docker image `postgres:18`, chạy lại Bước 5 trên PG 18 và mô tả dòng `Index Searches`.

## 🔗 Tài liệu tham khảo

- PostgreSQL: [Multicolumn Indexes](https://www.postgresql.org/docs/current/indexes-multicolumn.html) · [Combining Multiple Indexes](https://www.postgresql.org/docs/current/indexes-bitmap-scans.html) · [Indexes and ORDER BY](https://www.postgresql.org/docs/current/indexes-ordering.html)
- MySQL: [Multiple-Column Indexes](https://dev.mysql.com/doc/refman/8.0/en/multiple-column-indexes.html) · [Range Optimization (Skip Scan)](https://dev.mysql.com/doc/refman/8.0/en/range-optimization.html) · [Index Merge Optimization](https://dev.mysql.com/doc/refman/8.0/en/index-merge-optimization.html)
- SQL Server: [Index architecture and design guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide)
- Oracle: [Optimizer Access Paths](https://docs.oracle.com/en/database/oracle/oracle-database/19/tgsql/optimizer-access-paths.html)
- Use The Index, Luke: [Concatenated Keys](https://use-the-index-luke.com/sql/where-clause/the-equals-operator/concatenated-keys) · [Indexing ORDER BY](https://use-the-index-luke.com/sql/sorting-grouping/order-by-using-index)
