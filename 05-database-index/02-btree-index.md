# Bài 2: B-Tree Index ⭐

> Chuyên đề: Database Index · [← Bài trước](01-index-fundamentals.md) · [Roadmap](ROADMAP.md) · [Bài sau →](03-clustered-nonclustered.md)

> **Bối cảnh:** khi gõ `CREATE INDEX` mà không chỉ định gì thêm, cả 4 hệ quản trị (PostgreSQL, MySQL, SQL Server, Oracle) đều tạo **B-tree**. Hiểu B-tree là hiểu được 80% hành vi của index: vì sao `=` và `BETWEEN` nhanh, vì sao `ORDER BY ... LIMIT 10` không cần sort, vì sao `LIKE '%abc'` lại chậm. Bài này mổ xẻ B-tree của Postgres bằng `pageinspect` trên dữ liệu `bookstore`.

## 🎯 Mục tiêu

- Mô tả cấu trúc **B+Tree**: root, branch (internal), leaf, liên kết giữa các leaf, **độ cao cây**.
- Biết B-tree phục vụ được những thao tác nào: `=`, `IN`, `<`, `>`, `BETWEEN`, `ORDER BY`, `MIN/MAX`, `IS NULL`.
- Hiểu vì sao `LIKE 'abc%'` dùng được index (và điều kiện về **collation** trong Postgres) còn `LIKE '%abc'` thì không.
- Nắm cách B-tree xử lý **NULL**, thứ tự **ASC/DESC**, `NULLS FIRST/LAST`.
- So sánh B-tree giữa PostgreSQL, MySQL (InnoDB), SQL Server và Oracle.

## 🧰 Chuẩn bị

- Container `pg-index` và dữ liệu từ **`seed.sql` ở [Bài 1](01-index-fundamentals.md)** (chạy lại `seed.sql` nếu muốn trạng thái sạch).
- Kết nối: `docker exec -it pg-index psql -U postgres -d bookstore`
- Hai extension có sẵn trong image `postgres:17` (thuộc gói contrib), chỉ cần bật:

```sql
CREATE EXTENSION IF NOT EXISTS pageinspect;   -- xem từng page của index
CREATE EXTENSION IF NOT EXISTS pgstattuple;   -- thống kê tổng quan index (pgstatindex)
```

## 📚 Lý thuyết

### Cấu trúc B+Tree: root, branch, leaf, độ cao cây

B-tree trong DB thực chất là **B+Tree**: mọi con trỏ tới dữ liệu nằm ở tầng **leaf**, còn các tầng trên chỉ chứa **khóa phân tách** để dẫn đường. Mỗi node là **một page** (8 KB ở Postgres).

```
                                  ┌───────────────────────┐
 Level 2 (root)                   │   [ 335000 | 670000 ] │  1 page
                                  └───┬────────┬───────┬──┘
                    ┌─────────────────┘        │       └──────────────────┐
                    ▼                          ▼                          ▼
 Level 1   ┌─────────────────────┐   ┌─────────────────────┐   ┌─────────────────────┐
 (branch)  │ [367 | 734 | 1101 …]│   │ [335367 | …]        │   │ [670367 | …]        │  vài page
           └──┬─────┬────────────┘   └─────────────────────┘   └─────────────────────┘
              ▼     ▼
 Level 0   ┌────────────────┐   ┌────────────────┐   ┌────────────────┐
 (leaf)    │ 1 →(0,1)       │◄─►│ 367 →(4,11)    │◄─►│ 734 →(8,22)    │◄─► ... ~2.700 page
           │ 2 →(0,2) …     │   │ 368 →(4,12) …  │   │ …              │
           └────────────────┘   └────────────────┘   └────────────────┘
               leaf: (khóa → TID trỏ về heap), có liên kết trái/phải với leaf kế bên
```

Các tính chất quan trọng:

- **Cân bằng**: mọi leaf cùng độ sâu, nên tìm bất kỳ khóa nào cũng tốn **số page bằng nhau** = độ cao cây.
- **Fan-out lớn**: một page 8 KB chứa được hàng trăm khóa `bigint`. Với fan-out ~350, cây 3 tầng chứa ~350³ ≈ 43 triệu khóa, 4 tầng ≈ 15 tỉ. Vì vậy cây của bảng hàng triệu, thậm chí hàng tỉ dòng, hiếm khi cao quá 4–5 tầng.
- **Leaf liên kết hai chiều** (danh sách liên kết) nên quét khoảng (`BETWEEN`) chỉ cần tìm điểm đầu rồi đi ngang theo leaf, và quét **ngược** được (cho `ORDER BY ... DESC`).
- **Leaf đã sắp xếp** nên dữ liệu ra từ index đã có thứ tự, không cần bước Sort.

Tìm `id = 500000`: đọc root → chọn nhánh → đọc branch → đọc leaf → lấy TID → đọc heap page. Tổng **4 page** (3 index + 1 heap).

Postgres cài đặt B-tree theo thuật toán **Lehman & Yao** (mỗi page có "high key" và con trỏ sang phải để đọc/ghi đồng thời không cần khóa cả cây), và từ **PG 13** có **deduplication**: nhiều entry cùng giá trị khóa được gộp thành một "posting list", nên index trên cột nhiều giá trị trùng (vd. `status`) nhỏ hơn đáng kể.

Xem cấu trúc thật:

```sql
-- Tổng quan: độ cao, số page leaf/internal, mật độ leaf
SELECT tree_level, index_size, internal_pages, leaf_pages, avg_leaf_density
FROM pgstatindex('users_pkey');

-- Metapage: page nào là root, root ở level mấy (leaf = level 0)
SELECT root, level FROM bt_metap('users_pkey');
```

Mẫu (**minh họa**):

```
 tree_level | index_size | internal_pages | leaf_pages | avg_leaf_density
------------+------------+----------------+------------+------------------
          2 |   22487040 |             10 |       2733 |            90.06
```

`tree_level = 2` nghĩa là root ở level 2, tức cây có **3 tầng** (root, branch, leaf). Mật độ leaf ~90% là do index được dựng từ dữ liệu có sẵn với `fillfactor` mặc định 90 của B-tree.

### Tìm bằng (`=`), khoảng (`BETWEEN`, `<`, `>`), `ORDER BY`, `MIN/MAX`

B-tree hỗ trợ các toán tử so sánh `<`, `<=`, `=`, `>=`, `>` cùng các dạng dẫn xuất: `BETWEEN`, `IN (...)`, `= ANY(array)`, `IS NULL`, `IS NOT NULL`.

**1. Bằng (`=`)**: đi từ root xuống leaf, rồi lấy các entry khớp.

```sql
EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM orders WHERE id = 4200000;
```
```
Index Scan using orders_pkey on orders  (cost=0.43..8.45 rows=1 width=40) (actual time=0.021..0.022 rows=1 loops=1)
  Index Cond: (id = 4200000)
  Buffers: shared hit=4
```

**2. Khoảng (range)**: tìm điểm bắt đầu như `=`, rồi **đi ngang** theo leaf tới khi vượt điểm kết thúc.

```
 created_at >= '2024-03-01' AND created_at < '2024-03-02'

 leaf: … │ 02-28 │ 02-29 │▶03-01 03-01 03-01 … 03-01 03-01│ 03-02 │ …
                           ↑ bắt đầu                        ↑ dừng
```

```sql
CREATE INDEX idx_orders_created_at ON orders (created_at);

EXPLAIN (ANALYZE, BUFFERS)
SELECT id, total FROM orders
WHERE created_at >= '2024-03-01' AND created_at < '2024-03-02';
```
```
Index Scan using idx_orders_created_at on orders  (cost=0.43..118.97 rows=2810 width=14) (actual time=0.025..0.701 rows=2778 loops=1)
  Index Cond: ((created_at >= '2024-03-01 00:00:00+00'::timestamp with time zone) AND (created_at < '2024-03-02 00:00:00+00'::timestamp with time zone))
  Buffers: shared hit=35 read=2
```

(**Minh họa.**) Chỉ ~37 page cho ~2.800 dòng vì `orders.created_at` tăng theo `id`: các dòng cùng ngày nằm liền nhau trên heap (correlation ≈ 1, xem [Bài 3](03-clustered-nonclustered.md)).

**3. `ORDER BY ... LIMIT`**: leaf đã sắp xếp, nên lấy 10 đơn mới nhất chỉ cần đọc 10 entry cuối, **quét ngược** (`Index Scan Backward`), không có node `Sort`.

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, created_at, total FROM orders ORDER BY created_at DESC LIMIT 10;
```
```
Limit  (cost=0.43..0.81 rows=10 width=22) (actual time=0.019..0.027 rows=10 loops=1)
  Buffers: shared hit=4
  ->  Index Scan Backward using idx_orders_created_at on orders  (cost=0.43..190217.43 rows=5000000 width=22) (actual time=0.018..0.024 rows=10 loops=1)
        Buffers: shared hit=4
```

Không có index thì phải đọc cả 5 triệu dòng rồi dùng `top-N heapsort`.

**4. `MIN/MAX`**: planner viết lại thành `ORDER BY ... LIMIT 1`, đi thẳng tới đầu hoặc cuối cây.

```sql
EXPLAIN (ANALYZE, BUFFERS) SELECT max(created_at) FROM orders;
```
```
Result  (cost=0.46..0.47 rows=1 width=8) (actual time=0.030..0.031 rows=1 loops=1)
  Buffers: shared hit=4
  InitPlan 1
    ->  Limit  (cost=0.43..0.46 rows=1 width=8) (actual time=0.027..0.028 rows=1 loops=1)
          ->  Index Only Scan Backward using idx_orders_created_at on orders  (...)
                Index Cond: (created_at IS NOT NULL)
                Heap Fetches: 0
```

> `count(*)`, `sum()`, `avg()` **không** được tăng tốc kiểu này: chúng vẫn phải duyệt mọi entry (hoặc mọi dòng).

### `LIKE 'abc%'` dùng được index, `LIKE '%abc'` thì không

`LIKE 'Mastering SQL 199%'` tương đương một **khoảng**: `>= 'Mastering SQL 199'` và `< 'Mastering SQL 19:'` (ký tự kế tiếp sau `9`). B-tree tìm được điểm đầu và đi ngang. Còn `LIKE '%SQL'` không có tiền tố cố định, giá trị khớp nằm rải rác khắp cây, nên không thể "đi xuống" nhánh nào: phải duyệt toàn bộ.

```
 LIKE 'Mas%'  →  ... Learning │▶Mastering A … Mastering Z│ Modern …      (một đoạn liên tục)
 LIKE '%SQL'  →  ✓ ... ✓ ...  ✓ .... ✓ ... ✓ ... ✓                         (rải rác khắp leaf)
```

**Bẫy riêng của PostgreSQL: collation.** Với collation khác `C` (image Docker `postgres` mặc định khởi tạo DB với `en_US.utf8`), thứ tự sắp xếp theo ngôn ngữ không trùng thứ tự byte, nên B-tree thường **không** dùng được cho `LIKE`. Kiểm tra:

```sql
SELECT datcollate FROM pg_database WHERE datname = current_database();
--  datcollate
-- ------------
--  en_US.utf8
```

> Từ PG 16 không còn tham số `lc_collate` để `SHOW`, nên hãy xem qua `pg_database` như trên.

Hai cách xử lý:

```sql
-- Cách 1: operator class text_pattern_ops (so sánh theo byte), phục vụ LIKE 'abc%'
CREATE INDEX idx_books_title_pattern ON books (title text_pattern_ops);

-- Cách 2: index với COLLATE "C"; query phải dùng cùng collation để khớp
CREATE INDEX idx_books_title_c ON books (title COLLATE "C");
-- SELECT ... WHERE title COLLATE "C" LIKE 'Mastering SQL 199%';
```

Plan khi dùng `text_pattern_ops` (**minh họa**): Postgres tự đổi `LIKE` thành điều kiện khoảng trên index và giữ `LIKE` làm Filter:

```
Index Scan using idx_books_title_pattern on books  (cost=0.42..8.45 rows=17 width=...) (actual ... rows=18 loops=1)
  Index Cond: ((title ~>=~ 'Mastering SQL 199'::text) AND (title ~<~ 'Mastering SQL 19:'::text))
  Filter: (title ~~ 'Mastering SQL 199%'::text)
```

Lưu ý: index `text_pattern_ops` **không** phục vụ `ORDER BY title` hay `<`, `>` theo collation thông thường. Nếu cần cả hai, phải có thêm một index thường. Với `LIKE '%abc%'` hoặc tìm không phân biệt hoa thường, dùng `pg_trgm` + GIN/GiST ([Bài 7](07-special-index-types.md)) hoặc expression index `lower()` ([Bài 6](06-unique-partial-expression.md)).

> MySQL, SQL Server, Oracle dùng được index cho `LIKE 'abc%'` với collation mặc định, không cần opclass riêng.

### NULL trong B-Tree, thứ tự ASC/DESC

**NULL**: B-tree của Postgres **có lưu** NULL, nên `WHERE published_at IS NULL` dùng được index. Mặc định NULL đứng **cuối** khi `ASC` (coi NULL lớn hơn mọi giá trị), đứng **đầu** khi `DESC`.

```
 Index (published_at)  ASC NULLS LAST  (mặc định)
 leaf: 1990-01-01 … 2025-07-31 │ NULL NULL NULL …
       ◄────── quét ngược = DESC NULLS FIRST ──────
```

**Thứ tự**: B-tree quét được cả hai chiều, nên index `(created_at)` phục vụ cả `ORDER BY created_at ASC` lẫn `DESC`. Nhưng chiều ngược của `ASC NULLS LAST` là `DESC NULLS FIRST`. Query `ORDER BY published_at DESC NULLS LAST` vì vậy **không khớp** và phải Sort. Giải pháp là index có thứ tự riêng:

```sql
CREATE INDEX idx_books_published_desc ON books (published_at DESC NULLS LAST);
```

Thứ tự từng cột còn quan trọng hơn với index nhiều cột: `ORDER BY category ASC, price DESC` cần index `(category, price DESC)` (hoặc `(category DESC, price)` quét ngược). Index `(category, price)` không phục vụ được. Chi tiết ở [Bài 4](04-composite-index.md).

### So sánh 4 hệ quản trị

| Khía cạnh | PostgreSQL | MySQL (InnoDB) | SQL Server | Oracle |
|---|---|---|---|---|
| Cú pháp mặc định | `CREATE INDEX i ON t (c)` (= `USING btree`) | `CREATE INDEX i ON t (c)` | `CREATE [NONCLUSTERED] INDEX i ON t (c)` | `CREATE INDEX i ON t (c)` |
| Cấu trúc | B+tree Lehman-Yao, page 8 KB | B+tree, page 16 KB | B+tree, page 8 KB | B*-tree, block 8 KB |
| Leaf chứa gì | khóa + TID | secondary: khóa + **PK**; clustered: cả dòng | khóa + RID hoặc clustered key | khóa + ROWID |
| Lưu NULL | Có, `IS NULL` dùng index | Có (NULL nhỏ nhất) | Có | **Không** lưu entry mà mọi cột khóa đều NULL; `IS NULL` 1 cột không dùng được index |
| DESC index | Có, kèm `NULLS FIRST/LAST` | Thật sự từ **8.0** (5.7 nhận cú pháp nhưng bỏ qua) | Có | Có (cài như function-based index) |
| `LIKE 'abc%'` | Cần collation `C` hoặc `text_pattern_ops` | Có | Có | Có |
| Giới hạn độ dài khóa | ~1/3 page (~2.700 byte) | 3.072 byte (row format DYNAMIC/COMPRESSED) | 900 byte clustered, 1.700 byte nonclustered (2016+) | Phụ thuộc block size |
| Giảm kích thước | Deduplication (PG 13+) | Prefix index `c(10)`, nén page | Row/page compression | Key compression (`COMPRESS n`) |
| Xem cấu trúc | `pageinspect`, `pgstatindex` | `SHOW INDEX`, `information_schema.STATISTICS` | `sys.dm_db_index_physical_stats` | `ANALYZE INDEX ... VALIDATE STRUCTURE` + `INDEX_STATS` |

Mẹo Oracle: muốn `WHERE c IS NULL` dùng index thì tạo index ghép với hằng số, vd. `CREATE INDEX i ON t (c, 0)`, để entry không bao giờ "toàn NULL".

## 🧪 Thực hành (Lab)

Kết nối psql, bật `\timing on`. Trạng thái đầu: chỉ có index PK (xem `\di`).

**Bước 1: Soi cấu trúc cây**

```sql
CREATE EXTENSION IF NOT EXISTS pageinspect;
CREATE EXTENSION IF NOT EXISTS pgstattuple;

SELECT tree_level, internal_pages, leaf_pages, avg_leaf_density,
       pg_size_pretty(index_size) AS size
FROM pgstatindex('orders_pkey');

SELECT root, level FROM bt_metap('orders_pkey');

-- Xem một leaf page (block 1 thường là leaf đầu tiên)
SELECT blkno, type, live_items, avg_item_size, free_size, btpo_prev, btpo_next
FROM bt_page_stats('orders_pkey', 1);

SELECT itemoffset, ctid, itemlen, data
FROM bt_page_items('orders_pkey', 1)
LIMIT 5;
```

Quan sát: `type = 'l'` (leaf), `btpo_prev/btpo_next` là leaf hai bên, `ctid` trỏ về heap của `orders`, `data` là khóa `id` dạng hex (little-endian). Thử đọc page root (số `root` từ `bt_metap`) để thấy `type = 'r'`.

**Bước 2: Range query trước/sau index**

```sql
SET max_parallel_workers_per_gather = 0;   -- plan dễ đọc

EXPLAIN (ANALYZE, BUFFERS)
SELECT id, total FROM orders
WHERE created_at >= '2024-03-01' AND created_at < '2024-03-02';
-- Trước: Seq Scan, Buffers ~ toàn bảng (~41.700 page, minh họa)

CREATE INDEX idx_orders_created_at ON orders (created_at);

EXPLAIN (ANALYZE, BUFFERS)
SELECT id, total FROM orders
WHERE created_at >= '2024-03-01' AND created_at < '2024-03-02';
-- Sau: Index Scan, Buffers vài chục page
```

**Bước 3: `ORDER BY ... LIMIT` và `MIN/MAX`**

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, created_at FROM orders ORDER BY created_at DESC LIMIT 10;

EXPLAIN (ANALYZE, BUFFERS) SELECT min(created_at), max(created_at) FROM orders;
```

So sánh với khi `DROP INDEX idx_orders_created_at` (nhớ tạo lại): không có index thì xuất hiện `Sort` / `top-N heapsort` và Seq Scan.

**Bước 4: LIKE và collation**

```sql
SELECT datcollate FROM pg_database WHERE datname = current_database();

CREATE INDEX idx_books_title ON books (title);
EXPLAIN (ANALYZE, BUFFERS) SELECT id, title FROM books WHERE title LIKE 'Mastering SQL 199%';
-- Với en_US.utf8: Seq Scan dù có index

CREATE INDEX idx_books_title_pattern ON books (title text_pattern_ops);
EXPLAIN (ANALYZE, BUFFERS) SELECT id, title FROM books WHERE title LIKE 'Mastering SQL 199%';
-- Index Scan / Bitmap Index Scan trên idx_books_title_pattern

EXPLAIN (ANALYZE, BUFFERS) SELECT id, title FROM books WHERE title LIKE '%SQL 199';
-- Seq Scan: không có tiền tố cố định
```

**Bước 5: NULL và NULLS LAST**

```sql
CREATE INDEX idx_books_published_at ON books (published_at);

EXPLAIN SELECT count(*) FROM books WHERE published_at IS NULL;
-- Dùng index (Index Only Scan / Bitmap), ~2% dòng

EXPLAIN SELECT id, published_at FROM books ORDER BY published_at DESC LIMIT 10;
-- Index Scan Backward: DESC NULLS FIRST khớp chiều ngược → 10 dòng đầu là NULL!

EXPLAIN SELECT id, published_at FROM books ORDER BY published_at DESC NULLS LAST LIMIT 10;
-- Có Sort (hoặc Seq Scan + top-N heapsort): không khớp thứ tự index

CREATE INDEX idx_books_published_desc ON books (published_at DESC NULLS LAST);
EXPLAIN SELECT id, published_at FROM books ORDER BY published_at DESC NULLS LAST LIMIT 10;
-- Index Scan using idx_books_published_desc, không còn Sort
```

Bài học thực tế: `ORDER BY published_at DESC` mặc định cho **NULL lên đầu**, thường không phải điều UI muốn.

**Bước 6: Kích thước & deduplication**

```sql
CREATE INDEX idx_orders_status ON orders (status);
SELECT relname AS index, pg_size_pretty(pg_relation_size(oid)) AS size
FROM pg_class WHERE relname IN ('orders_pkey', 'idx_orders_created_at', 'idx_orders_status');
```

`idx_orders_status` (chỉ 4 giá trị) nhỏ hơn hẳn `orders_pkey` dù cùng 5 triệu entry, nhờ deduplication. Thử tạo lại với `WITH (deduplicate_items = off)` để so sánh.

**Bước 7: Dọn dẹp**

```sql
DROP INDEX IF EXISTS idx_orders_created_at, idx_orders_status, idx_books_title,
    idx_books_title_pattern, idx_books_published_at, idx_books_published_desc;
RESET max_parallel_workers_per_gather;
```

## ⚠️ Lỗi thường gặp & Best practices

- ❌ **Index B-tree thường cho `LIKE 'abc%'` trên DB có collation `en_US.utf8`** rồi thắc mắc vì sao không dùng. ✅ Dùng `text_pattern_ops`/`varchar_pattern_ops` hoặc `COLLATE "C"`.
- ❌ **Kỳ vọng index giúp `LIKE '%abc'` hoặc `'%abc%'`.** ✅ Dùng `pg_trgm` (Bài 7), full-text search, hoặc (cho hậu tố) expression index trên `reverse(col)` rồi query `reverse(col) LIKE reverse('abc') || '%'`.
- ❌ **Quên NULL khi sort DESC** nên NULL lên đầu danh sách. ✅ Viết rõ `NULLS LAST` và tạo index tương ứng, hoặc khai báo cột `NOT NULL` nếu nghiệp vụ cho phép.
- ❌ **Đánh index cột text rất dài** (mô tả, JSON) nên gặp lỗi `index row size ... exceeds btree version 4 maximum`. ✅ Index trên hash/expression ngắn hơn, hoặc dùng loại index khác.
- ❌ **Nghĩ index giúp `count(*)` cả bảng.** ✅ Chỉ giúp được phần nào nhờ Index Only Scan (Bài 5); đếm chính xác bảng lớn luôn tốn. Cân nhắc số ước lượng (`reltuples`) hoặc bảng đếm riêng.
- ✅ Dùng **range nửa mở** `>= start AND < end` cho thời gian thay vì `BETWEEN` (tránh lỗi biên ở `23:59:59.999`).
- ✅ So sánh **cùng kiểu dữ liệu** với cột (vd. `created_at >= timestamptz '...'`); ép kiểu làm mất index là chủ đề của [Bài 9](09-index-pitfalls.md).

## 💼 Câu hỏi phỏng vấn

**1. Vì sao DB dùng B+Tree chứ không dùng cây nhị phân cân bằng (AVL, Red-Black)?**

<details><summary>Đáp án</summary>

Vì chi phí đo bằng số page I/O. Cây nhị phân có fan-out 2, nên 1 triệu khóa cần ~20 tầng, tức ~20 lần đọc page. B+Tree đặt hàng trăm khóa mỗi node (1 node = 1 page), nên cùng dữ liệu chỉ cao 3 tầng. Ngoài ra leaf liên kết với nhau giúp quét khoảng tuần tự, và các tầng trên nhỏ nên thường nằm sẵn trong cache.
</details>

**2. B-Tree và B+Tree khác nhau điểm nào quan trọng cho DB?**

<details><summary>Đáp án</summary>

Trong B+Tree mọi con trỏ dữ liệu nằm ở leaf, node trong chỉ chứa khóa phân tách nên fan-out cao hơn; các leaf được nối thành danh sách liên kết nên range scan và ORDER BY chỉ cần đi ngang. B-Tree "cổ điển" có thể lưu dữ liệu ở node trong và không có liên kết leaf. Các DB phổ biến đều dùng biến thể B+Tree dù vẫn gọi là "B-tree".
</details>

**3. Độ cao của B-tree cho bảng 1 tỉ dòng khoảng bao nhiêu? Vì sao điều này quan trọng?**

<details><summary>Đáp án</summary>

Với fan-out vài trăm (khóa 8 byte, page 8 KB), 3 tầng chứa hàng chục triệu khóa, 4 tầng chứa hàng tỉ đến chục tỉ. Nên lookup bằng `=` chỉ tốn ~4–5 page dù bảng rất lớn: chi phí tăng theo logarit. Root và branch thường nằm trong cache nên thực tế chỉ 1–2 lần I/O thật.
</details>

**4. Vì sao `ORDER BY created_at DESC LIMIT 10` nhanh khi có index trên `created_at`?**

<details><summary>Đáp án</summary>

Leaf của B-tree đã sắp xếp và liên kết hai chiều. DB đi xuống leaf phải nhất rồi quét ngược, dừng sau 10 entry (Index Scan Backward). Không cần đọc toàn bảng, không cần Sort. Không có index thì phải đọc mọi dòng rồi top-N sort.
</details>

**5. Vì sao `LIKE 'abc%'` dùng được index còn `LIKE '%abc'` thì không? Postgres có lưu ý gì?**

<details><summary>Đáp án</summary>

Tiền tố cố định biến điều kiện thành một khoảng liên tục trên thứ tự khóa nên tìm điểm đầu và quét ngang được. Wildcard ở đầu thì các giá trị khớp nằm rải rác, không có điểm bắt đầu. Riêng Postgres: nếu collation không phải `C`, phải tạo index với `text_pattern_ops` (hoặc `COLLATE "C"`) thì planner mới chuyển LIKE thành điều kiện khoảng.
</details>

**6. NULL được xử lý thế nào trong B-tree của Postgres và Oracle?**

<details><summary>Đáp án</summary>

Postgres lưu NULL trong B-tree (mặc định cuối khi ASC), `IS NULL`/`IS NOT NULL` dùng được index, có thể chỉ định `NULLS FIRST/LAST`. Oracle không lưu entry khi mọi cột khóa đều NULL, nên `WHERE c IS NULL` với index một cột không dùng được index. Mẹo là thêm hằng số vào khóa (`(c, 0)`), hoặc ngược lại tận dụng đặc điểm này để index "một phần".
</details>

**7. Index `(created_at)` có phục vụ được `ORDER BY created_at DESC NULLS LAST` không?**

<details><summary>Đáp án</summary>

Không (nếu cột nullable). Index mặc định là `ASC NULLS LAST`, quét ngược cho ra `DESC NULLS FIRST`. Thứ tự NULL không khớp nên planner phải Sort. Cần index `(created_at DESC NULLS LAST)` hoặc khai báo cột `NOT NULL` (khi đó planner biết không có NULL và dùng được index).
</details>

**8. Deduplication trong B-tree của Postgres 13+ là gì?**

<details><summary>Đáp án</summary>

Thay vì lưu N entry riêng `(khóa, TID)` cho cùng một giá trị, leaf lưu một entry `(khóa, [TID1, TID2, ...])` (posting list). Index trên cột nhiều giá trị trùng (status, FK) nhỏ đi đáng kể, đỡ bloat. Mặc định bật; tắt bằng `deduplicate_items = off`. Không áp dụng được cho một số kiểu (vd. `numeric`, `jsonb`, cột có nondeterministic collation).
</details>

## 🏋️ Bài tập

**Cơ bản**
1. Dùng `pgstatindex` lấy `tree_level`, `leaf_pages` của `orders_pkey`, `users_pkey`, `order_items_pkey`. Index nào cao nhất? Vì sao `order_items_pkey` có nhiều leaf page hơn hẳn `orders_pkey` (gợi ý: số entry và độ rộng khóa 2 cột `bigint`)?
2. Viết query lấy 20 cuốn sách rẻ nhất thuộc mọi thể loại, tạo index phù hợp để plan không có `Sort`.

**Trung bình**
3. Tạo index trên `users (email)` (collation mặc định) và `users (email text_pattern_ops)`. Với mỗi query sau, index nào được dùng: `email = 'user42@example.com'`, `email LIKE 'user42%'`, `email > 'user9'`, `ORDER BY email LIMIT 5`?
4. Viết query tìm sách có ISBN kết thúc bằng `'0012345'` dùng được index (gợi ý: `reverse()`).

**Nâng cao**
5. Tạo hai bảng `t_seq(id bigint)` và `t_rand(id bigint)`, mỗi bảng 1 triệu dòng, một bảng chèn `id` tăng dần, một bảng chèn `id` theo thứ tự ngẫu nhiên (`ORDER BY random()`), **tạo index trước rồi mới insert**. So sánh `avg_leaf_density`, `leaf_pages` bằng `pgstatindex`. Giải thích kết quả (gợi ý: page split ở leaf phải nhất). Kết nối với Bài 3 (UUID).

## 🔗 Tài liệu tham khảo

- PostgreSQL: [B-Tree Indexes](https://www.postgresql.org/docs/current/btree.html) · [Index Types](https://www.postgresql.org/docs/current/indexes-types.html) · [Indexes and ORDER BY](https://www.postgresql.org/docs/current/indexes-ordering.html) · [Operator Classes](https://www.postgresql.org/docs/current/indexes-opclass.html) · [pageinspect](https://www.postgresql.org/docs/current/pageinspect.html) · [pgstattuple](https://www.postgresql.org/docs/current/pgstattuple.html)
- MySQL: [Descending Indexes](https://dev.mysql.com/doc/refman/8.0/en/descending-indexes.html) · [B-Tree and Hash Index Comparison](https://dev.mysql.com/doc/refman/8.0/en/index-btree-hash.html)
- SQL Server: [Index architecture and design guide](https://learn.microsoft.com/en-us/sql/relational-databases/sql-server-index-design-guide) · [CREATE INDEX](https://learn.microsoft.com/en-us/sql/t-sql/statements/create-index-transact-sql)
- Oracle: [Indexes and Index-Organized Tables](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/indexes-and-index-organized-tables.html)
- Use The Index, Luke: [Anatomy of an Index](https://use-the-index-luke.com/sql/anatomy) · [LIKE performance](https://use-the-index-luke.com/sql/where-clause/searching-for-ranges/like-performance-tuning) · [Indexing ORDER BY](https://use-the-index-luke.com/sql/sorting-grouping/order-by-using-index)
