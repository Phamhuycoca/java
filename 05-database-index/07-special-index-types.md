# Bài 7: Các loại index đặc biệt

> Chuyên đề: Database Index · [← Bài trước](06-unique-partial-expression.md) · [Roadmap](ROADMAP.md) · [Bài sau →](08-execution-plan.md)

> **Bối cảnh:** B-Tree (Bài 2) giải quyết được khoảng 90% nhu cầu: so sánh `=`, khoảng, `ORDER BY`. Nhưng bookstore còn những câu hỏi mà B-Tree trả lời rất tệ: "sách nào có `attributes` chứa `{"language": "ja", "hardcover": true}`?", "tìm tiêu đề chứa cụm `mastering kub` ở bất kỳ vị trí nào", "log truy cập trong 10 phút vừa rồi" trên bảng hàng trăm triệu dòng. Bài này giới thiệu các **access method** khác của PostgreSQL (Hash, GIN, GiST, SP-GiST, BRIN) và các loại index đặc thù ở MySQL, SQL Server, Oracle.

## 🎯 Mục tiêu

- Hiểu khi nào **Hash index** đáng dùng và giới hạn của nó.
- Dùng **GIN** cho JSONB, mảng, full-text search và `pg_trgm` (tìm `LIKE '%x%'`).
- Hiểu **GiST / SP-GiST**: dữ liệu không gian, kiểu range, exclusion constraint, tìm "gần nhất" (KNN).
- Dùng **BRIN** cho bảng log/time-series khổng lồ với index chỉ vài trăm KB.
- Biết các loại tương đương ở hệ khác: Bitmap index (Oracle), Columnstore (SQL Server), FULLTEXT/SPATIAL (MySQL).
- Chọn đúng loại index qua một bảng tổng hợp.

## 🧰 Chuẩn bị

- Container `pg-index` (PostgreSQL 17) với CSDL `bookstore` đã có dữ liệu: chạy `seed.sql` ở [Bài 1](01-index-fundamentals.md).
- Kết nối:

```bash
docker exec -it pg-index psql -U postgres -d bookstore
```

- Trong psql, bật đo thời gian: `\timing on`.
- Extension cần dùng (`pg_trgm`, `btree_gist`) nằm trong gói **contrib**, đã có sẵn trong image `postgres:17` chính thức, **không** cần `shared_preload_libraries` — chỉ cần `CREATE EXTENSION`.
- Bài này tạo thêm bảng phụ `access_logs`, `room_bookings`, `stores` (script ở phần Lab).

## 📚 Lý thuyết

PostgreSQL có kiến trúc **index access method** mở rộng được. Xem danh sách:

```sql
SELECT amname FROM pg_am WHERE amtype = 'i';
-- btree | hash | gist | gin | spgist | brin
```

Cú pháp chung: `CREATE INDEX <tên> ON <bảng> USING <method> (<cột/biểu thức> [operator_class]);`. **Operator class** quyết định index hỗ trợ những toán tử nào — đây là chìa khóa để hiểu vì sao một index "có mà không dùng".

```sql
-- Xem các operator class của GIN
SELECT opcname, opcintype::regtype, opcdefault
FROM pg_opclass c JOIN pg_am a ON a.oid = c.opcmethod
WHERE a.amname = 'gin';
```

### Hash index

**Là gì?** Lưu **giá trị băm 32-bit** của khóa thay vì chính khóa, chia vào các bucket. Tra cứu: băm giá trị tìm → nhảy thẳng vào bucket.

```
 key 'ISBN-978...'  ──hash()──▶ 0x9F3A...  ──▶ bucket 42 ──▶ [hash, TID] [hash, TID] ...
                                                                       │
                                                                       ▼ recheck giá trị thật trong heap
```

**Chỉ hỗ trợ `=`**. Không có thứ tự → không phục vụ `<`, `>`, `BETWEEN`, `ORDER BY`, `LIKE 'x%'`.

```sql
CREATE INDEX idx_books_isbn_hash ON books USING hash (isbn);
SELECT * FROM books WHERE isbn = '978-0-00-000001-1';   -- dùng được
SELECT * FROM books WHERE isbn > '978';                 -- KHÔNG dùng được
```

| Đặc điểm | Hash (PostgreSQL) | B-Tree |
|----------|-------------------|--------|
| Toán tử | chỉ `=` | `=`, `<`, `>`, `BETWEEN`, `LIKE 'x%'`*, `ORDER BY` |
| UNIQUE | ❌ | ✅ |
| Nhiều cột | ❌ (chỉ 1 cột) | ✅ |
| Index-only scan | ❌ | ✅ |
| Kích thước với khóa dài (URL, token) | Nhỏ, cố định ~4 byte/khóa + TID | Lớn theo độ dài khóa |

\* tùy collation, xem [Bài 9](09-index-pitfalls.md).

> **Ghi chú phiên bản:** trước **PostgreSQL 10**, hash index **không ghi WAL** → không an toàn khi crash và không replicate. Từ PG 10 trở đi đã an toàn. Tài liệu cũ khuyên "đừng bao giờ dùng hash index" là vì lý do này.

**Khi nào dùng?** Cột khóa **dài** chỉ tra bằng `=` (URL, session token, hash file) và bạn muốn index nhỏ hơn B-Tree. Trong thực tế B-Tree vẫn là lựa chọn mặc định an toàn; hãy đo trước khi đổi.

| | PostgreSQL | MySQL (InnoDB) | SQL Server | Oracle |
|--|-----------|----------------|-----------|--------|
| Hash index do người dùng tạo | `USING hash` | ❌ (InnoDB lặng lẽ tạo B-Tree khi ghi `USING HASH`; engine MEMORY mới có hash) | Chỉ cho **memory-optimized table** | Không có hash index; có **hash cluster** |
| Cơ chế tự động | — | **Adaptive Hash Index** nội bộ, tự xây trên B-Tree "nóng" | — | — |

### GIN: JSONB, mảng, full-text search

**GIN (Generalized Inverted Index)** là **inverted index**: tách mỗi giá trị thành nhiều **key** (phần tử mảng, cặp key/value JSON, từ trong văn bản, trigram) và lưu cho mỗi key một **posting list** các TID chứa nó — giống phần "chỉ mục" cuối sách.

```
 Dòng (heap)                                    GIN index
 ─────────────────────────────────              ─────────────────────────────────────
 TID(0,1) tags = {java, spring}                 "docker" → [(0,2)]
 TID(0,2) tags = {java, docker}       ──▶       "java"   → [(0,1), (0,2), (0,3)]
 TID(0,3) tags = {java, spring, jpa}            "jpa"    → [(0,3)]
                                                "spring" → [(0,1), (0,3)]
 Query: tags @> '{java, spring}'  → giao posting list "java" ∩ "spring" = [(0,1), (0,3)]
```

**1) JSONB** — hai operator class:

| Operator class | Toán tử hỗ trợ | Kích thước | Ghi chú |
|----------------|----------------|-----------|---------|
| `jsonb_ops` (mặc định) | `@>`, `?`, `?|`, `?&`, `@?`, `@@` | Lớn hơn | Index cả key lẫn value |
| `jsonb_path_ops` | `@>`, `@?`, `@@` | Nhỏ hơn, thường nhanh hơn với `@>` | Không hỗ trợ `?` (key tồn tại) |

```sql
CREATE INDEX idx_books_attr_gin ON books USING gin (attributes jsonb_path_ops);

-- Dùng được index (containment)
SELECT id, title FROM books WHERE attributes @> '{"language": "ja", "hardcover": true}';

-- KHÔNG dùng được GIN: toán tử ->> trả về text, GIN không biết
SELECT id, title FROM books WHERE attributes ->> 'language' = 'ja';
-- → nếu luôn lọc theo 1 key cố định, dùng expression B-Tree:
-- CREATE INDEX ON books ((attributes ->> 'language'));
```

**2) Mảng** — opclass mặc định `array_ops` hỗ trợ `&&` (giao nhau), `@>` (chứa), `<@` (bị chứa), `=`:

```sql
-- Ví dụ cú pháp (bảng bookstore không có cột mảng)
CREATE TABLE posts (id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY, tags text[]);
CREATE INDEX idx_posts_tags ON posts USING gin (tags);
SELECT * FROM posts WHERE tags @> ARRAY['java', 'spring'];
SELECT * FROM posts WHERE tags && ARRAY['docker', 'k8s'];
```

**3) Full-text search** — `tsvector` (văn bản đã tách từ, chuẩn hóa) và `tsquery` (biểu thức tìm), toán tử `@@`:

```sql
-- Expression index: phải dùng bản 2 tham số (có config) vì nó IMMUTABLE
CREATE INDEX idx_books_title_fts ON books USING gin (to_tsvector('simple', title));

-- Query phải viết ĐÚNG biểu thức đã index
SELECT id, title FROM books
WHERE to_tsvector('simple', title) @@ websearch_to_tsquery('simple', 'database index');
```

Cách khác (dùng ở [Bài 11](11-case-study-postgres.md)): thêm **generated column** `tsv tsvector GENERATED ALWAYS AS (...) STORED` (PG 12+) rồi index cột đó — query gọn hơn, không phải tính lại khi recheck. `websearch_to_tsquery` có từ PG 11.

**4) `pg_trgm` — tìm chuỗi con `LIKE '%x%'`.** Extension tách chuỗi thành các **trigram** (3 ký tự liên tiếp): `'sql'` → `"  s"`, `" sq"`, `"sql"`, `"ql "`. GIN index các trigram, nên `ILIKE '%mastering kub%'` chỉ cần giao posting list của các trigram trong chuỗi tìm kiếm.

```sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;
CREATE INDEX idx_books_title_trgm ON books USING gin (title gin_trgm_ops);

SELECT id, title FROM books WHERE title ILIKE '%mastering kub%';     -- dùng được index
SELECT id, title FROM books WHERE title % 'kubernets';      -- tìm gần đúng (similarity)
```

> ⚠️ Chuỗi tìm **dưới 3 ký tự** không tạo được trigram đầy đủ → GIN gần như phải quét hết, thường chậm. Hãy chặn ở tầng ứng dụng (yêu cầu ≥ 3 ký tự).

**Đặc điểm ghi của GIN:** một dòng sinh ra nhiều key → INSERT/UPDATE đắt. PG mặc định bật `fastupdate = on`: dòng mới được ghi vào **pending list** rồi gộp vào cây chính khi `VACUUM`/autovacuum chạy hoặc khi list vượt `gin_pending_list_limit` (mặc định 4MB). Đổi lại, query phải quét cả pending list → đôi khi chậm thất thường.

```sql
CREATE INDEX ... USING gin (...) WITH (fastupdate = off);   -- ghi chậm hơn, đọc ổn định hơn
```

### GiST & SP-GiST: dữ liệu không gian, range, tìm gần đúng (`pg_trgm`)

**GiST (Generalized Search Tree)** là "khung" cây cân bằng cho dữ liệu **có thể bao nhau / chồng nhau**: mỗi node cha lưu một "vùng bao" (bounding box, khoảng range, chữ ký trigram) chứa tất cả node con. Đây là tổng quát hóa của **R-Tree**.

```
                 [ box toàn bản đồ ]
                /                   \
     [ box miền Bắc ]           [ box miền Nam ]
       /        \                 /          \
 [HN quận] [HP ...]         [HCM quận] [CT ...]   ← các vùng CÓ THỂ chồng nhau
```

Khác B-Tree: các vùng có thể **chồng lấn**, nên tìm kiếm có thể đi xuống nhiều nhánh. GiST hỗ trợ:

| Dữ liệu | Toán tử tiêu biểu | Ví dụ |
|---------|-------------------|-------|
| Hình học (`point`, `box`, `circle`, `polygon`) | `<@`, `&&`, `<->` (khoảng cách, KNN) | cửa hàng gần nhất |
| Range (`tstzrange`, `daterange`, `int4range`) | `&&` (chồng nhau), `@>` | lịch đặt phòng |
| Trigram (`gist_trgm_ops`) | `%`, `LIKE`, `<->` | gợi ý "có phải bạn muốn tìm…" |
| PostGIS `geometry`/`geography` | `ST_Intersects`, `ST_DWithin`, `<->` | GIS thật sự |

**Exclusion constraint** — tính năng "độc quyền" dựa trên GiST: cấm 2 dòng **chồng nhau**.

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;   -- để GiST hiểu toán tử = trên bigint

CREATE TABLE room_bookings (
  id      bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  room_id bigint NOT NULL,
  during  tstzrange NOT NULL,
  EXCLUDE USING gist (room_id WITH =, during WITH &&)   -- cùng phòng không được chồng giờ
);
```

**KNN (k-nearest neighbors)**: GiST có thể trả dòng theo thứ tự khoảng cách mà **không cần sort toàn bộ**:

```sql
CREATE INDEX idx_books_title_trgm_gist ON books USING gist (title gist_trgm_ops);
SELECT title, title <-> 'mastring kubernets' AS dist
FROM books ORDER BY title <-> 'mastring kubernets' LIMIT 5;
```

> GIN trigram nhanh hơn cho `LIKE/ILIKE`, `%`; **chỉ GiST** (không phải GIN) hỗ trợ `ORDER BY <->` dùng index.

**SP-GiST (Space-Partitioned GiST)** cho cấu trúc **phân hoạch không chồng lấn**: quad-tree, k-d tree, radix tree (trie). Mỗi điểm thuộc **đúng một** vùng → hợp với dữ liệu phân bố không đều.

```
  Quad-tree (SP-GiST quad_point_ops)
  ┌─────────┬─────────┐
  │  NW     │ NE ┌──┬──┤  ← vùng dày đặc chia tiếp
  │         │    ├──┼──┤
  ├─────────┼────┴──┴──┤
  │  SW     │  SE      │
  └─────────┴──────────┘
```

| Opclass SP-GiST | Kiểu | Dùng cho |
|-----------------|------|----------|
| `quad_point_ops` (mặc định cho `point`), `kd_point_ops` | `point` | điểm 2D, KNN (PG 12+) |
| `text_ops` | `text` | radix tree: tiền tố, `^@` (starts with) |
| `range_ops` | range types | khoảng |
| `inet_ops` | `inet/cidr` | địa chỉ IP, subnet |

```sql
CREATE INDEX idx_stores_loc ON stores USING spgist (location);
SELECT name FROM stores WHERE location <@ box '((105.7,20.9),(105.9,21.1))';
```

### BRIN: bảng log/time-series khổng lồ

**BRIN (Block Range INdex)** không index từng dòng. Nó chia bảng thành các **block range** (mặc định `pages_per_range = 128` page = 1MB) và chỉ lưu **tóm tắt** mỗi range, với opclass mặc định là **min/max**.

```
 Heap (access_logs, ghi nối đuôi theo thời gian)
 ┌───────────── range 0 ─────────────┬───────────── range 1 ─────────────┬── ...
 │ page 0 ... page 127               │ page 128 ... page 255             │
 └───────────────────────────────────┴───────────────────────────────────┴── ...
 BRIN:  range 0: min=2025-01-01 00:00  max=2025-01-01 03:33
        range 1: min=2025-01-01 03:33  max=2025-01-01 07:06
        ...
 Query created_at BETWEEN '01-01 05:00' AND '01-01 05:10'
        → chỉ range 1 "có thể" chứa → đọc 128 page của range 1, lọc lại (recheck)
```

**Điều kiện sống còn:** giá trị cột phải **tương quan với vị trí vật lý** (correlation gần ±1, xem [Bài 3](03-clustered-nonclustered.md)). Bảng log chỉ INSERT theo thời gian là lý tưởng. Nếu dữ liệu xáo trộn, mọi range đều có min/max phủ gần hết miền giá trị → BRIN vô dụng.

```sql
SELECT attname, correlation FROM pg_stats
WHERE tablename = 'access_logs' AND attname = 'created_at';   -- ~1.0 là tốt
```

| | B-Tree | BRIN |
|--|--------|------|
| Kích thước (bảng 5 triệu dòng) | ~100+ MB | vài chục–vài trăm **KB** |
| Tìm 1 dòng | Rất nhanh | Kém (phải đọc cả range) |
| Quét khoảng lớn | Tốt | Tốt, gần bằng B-Tree khi correlation cao |
| Chi phí ghi | Cao | Rất thấp |
| Plan | Index Scan | Luôn là **Bitmap Heap Scan** (lossy) |

```sql
CREATE INDEX idx_logs_created_brin ON access_logs USING brin (created_at)
  WITH (pages_per_range = 32, autosummarize = on);
```

- `pages_per_range` nhỏ hơn → chính xác hơn, index to hơn.
- Range mới ghi chưa được tóm tắt cho đến khi VACUUM chạy; `autosummarize = on` (PG 10+) yêu cầu autovacuum tóm tắt ngay khi range đầy; có thể gọi tay `SELECT brin_summarize_new_values('idx_logs_created_brin');`.
- **PG 14+** thêm opclass `*_minmax_multi_ops` (lưu nhiều khoảng min/max, chịu được dữ liệu hơi lộn xộn) và `*_bloom_ops` (cho `=` trên cột không tương quan), ví dụ `USING brin (created_at timestamptz_minmax_multi_ops)`.

### Bitmap index (Oracle), Columnstore (SQL Server), Full-text (MySQL), Spatial

**Bitmap index (Oracle, chỉ Enterprise Edition):** với mỗi giá trị riêng biệt, lưu một **chuỗi bit** (1 bit/dòng). Lọc nhiều điều kiện = phép AND/OR bit cực nhanh, nén rất tốt với cột cardinality thấp.

```
 status     row: 1 2 3 4 5 6 7 8
 SHIPPED        1 1 0 1 1 1 0 1
 PENDING        0 0 1 0 0 0 0 0
 CANCELLED      0 0 0 0 0 0 1 0
```

```sql
-- Oracle
CREATE BITMAP INDEX bix_orders_status ON orders (status);
```

⚠️ Cập nhật một dòng khóa cả một đoạn bitmap → **thảm họa cho OLTP** ghi đồng thời. Chỉ dùng cho data warehouse. PostgreSQL không có bitmap index lưu trên đĩa, nhưng có **Bitmap Index Scan** (dựng bitmap trong bộ nhớ lúc chạy, xem [Bài 8](08-execution-plan.md)) — đừng nhầm hai khái niệm.

**Columnstore (SQL Server):** lưu dữ liệu **theo cột**, nén theo rowgroup (~1 triệu dòng), xử lý **batch mode** → báo cáo `SUM/GROUP BY` trên hàng trăm triệu dòng nhanh gấp nhiều lần.

```sql
-- SQL Server
CREATE NONCLUSTERED COLUMNSTORE INDEX ncci_orders ON dbo.orders (status, total, created_at);
-- hoặc cả bảng lưu dạng cột:
-- CREATE CLUSTERED COLUMNSTORE INDEX cci_orders ON dbo.orders;
```

PostgreSQL lõi không có columnstore (có qua extension/fork bên thứ ba); Oracle có **Database In-Memory** column store (tùy chọn có phí).

**Full-text (MySQL InnoDB, từ 5.6):**

```sql
-- MySQL
ALTER TABLE books ADD FULLTEXT INDEX ft_books_title (title);
SELECT id, title FROM books
WHERE MATCH(title) AGAINST('database index' IN NATURAL LANGUAGE MODE);
```

SQL Server: `CREATE FULLTEXT INDEX` (cần full-text catalog) + `CONTAINS/FREETEXT`. Oracle: **Oracle Text** `CREATE INDEX ... INDEXTYPE IS CTXSYS.CONTEXT` + `CONTAINS`.

**Spatial:** MySQL `SPATIAL INDEX` (R-Tree, cột `GEOMETRY NOT NULL`, nên khai báo SRID); SQL Server `CREATE SPATIAL INDEX` (lưới nhiều cấp trên `geometry/geography`); Oracle Spatial (`INDEXTYPE IS MDSYS.SPATIAL_INDEX_V2`); PostgreSQL dùng **PostGIS** + GiST (image `postgis/postgis`, không có trong `postgres:17` gốc).

### Bảng tổng hợp: loại index nào, hệ nào, dùng khi nào

| Nhu cầu | PostgreSQL | MySQL (InnoDB) | SQL Server | Oracle |
|---------|-----------|----------------|-----------|--------|
| `=`, khoảng, `ORDER BY` (mặc định) | B-Tree | B-Tree | B-Tree (rowstore) | B-Tree |
| Chỉ `=` trên khóa dài | Hash (PG 10+) hoặc B-Tree trên `md5(col)` | B-Tree (AHI tự động) | B-Tree; hash cho memory-optimized | B-Tree / hash cluster |
| JSON containment | GIN `jsonb_path_ops` | Multi-valued index (8.0.17+) cho mảng JSON; generated column + B-Tree | Computed column + B-Tree | JSON search index / function-based |
| Mảng | GIN | Multi-valued index | — | — |
| Full-text | GIN trên `tsvector` | `FULLTEXT` | Full-text index | Oracle Text |
| `LIKE '%x%'`, gần đúng | `pg_trgm` GIN/GiST | (FULLTEXT ngram parser) | — (thường dùng full-text) | Oracle Text |
| Không gian (GIS) | GiST/SP-GiST (+PostGIS) | `SPATIAL` (R-Tree) | Spatial index | Spatial index |
| Range chồng nhau, exclusion | GiST + `EXCLUDE` | — | — | — |
| Bảng log/time-series khổng lồ | BRIN | (partition + B-Tree) | Columnstore / partition | Zone map (Exadata), partition |
| Báo cáo phân tích, cardinality thấp | (BRIN, partition) | — | Columnstore | Bitmap index |

## 🧪 Thực hành (Lab)

### Bước 1 — Tạo bảng log 5 triệu dòng cho BRIN

```sql
\timing on
CREATE TABLE access_logs (
  id          bigint GENERATED ALWAYS AS IDENTITY,
  created_at  timestamptz NOT NULL,
  user_id     bigint,
  path        text,
  status_code int
);

-- 5.000.000 dòng, mỗi dòng cách nhau 6 giây (~347 ngày), ghi nối đuôi theo thời gian
INSERT INTO access_logs (created_at, user_id, path, status_code)
SELECT timestamptz '2025-01-01 00:00:00+00' + g * interval '6 seconds',
       1 + floor(random() * 1000000)::bigint,
       '/api/books/' || (1 + floor(random() * 200000)::int),
       (ARRAY[200,200,200,200,201,304,404,500])[1 + floor(random() * 8)::int]
FROM generate_series(1, 5000000) AS g;

VACUUM ANALYZE access_logs;
SELECT pg_size_pretty(pg_relation_size('access_logs')) AS heap_size;
SELECT correlation FROM pg_stats WHERE tablename = 'access_logs' AND attname = 'created_at';
```

### Bước 2 — Đo khi chưa có index

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT count(*) FROM access_logs
WHERE created_at >= '2025-06-01 00:00+00' AND created_at < '2025-06-01 01:00+00';
```

Kết quả **minh họa** (số trên máy bạn sẽ khác):

```
Finalize Aggregate  (actual time=212.4..215.9 rows=1 loops=1)
  Buffers: shared hit=1650 read=40020
  ->  Gather  (actual time=212.1..215.8 rows=3 loops=1)
        Workers Planned: 2
        Workers Launched: 2
        ->  Partial Aggregate  (actual time=205.3..205.3 rows=1 loops=3)
              ->  Parallel Seq Scan on access_logs  (actual time=95.2..205.1 rows=200 loops=3)
                    Filter: ((created_at >= ...) AND (created_at < ...))
                    Rows Removed by Filter: 1666467
Execution Time: 216.1 ms
```

### Bước 3 — B-Tree vs BRIN

```sql
CREATE INDEX idx_logs_created_btree ON access_logs (created_at);
CREATE INDEX idx_logs_created_brin  ON access_logs USING brin (created_at) WITH (pages_per_range = 32);

SELECT indexrelname, pg_size_pretty(pg_relation_size(indexrelid)) AS size
FROM pg_stat_user_indexes WHERE relname = 'access_logs';
-- minh họa: idx_logs_created_btree ~107 MB, idx_logs_created_brin ~ 48 kB
```

So sánh từng index bằng cách tắt tạm loại scan kia (chỉ để học, **không** làm ở production):

```sql
-- Chỉ cho dùng BRIN
BEGIN;
DROP INDEX idx_logs_created_btree;          -- DDL trong transaction, sẽ ROLLBACK
EXPLAIN (ANALYZE, BUFFERS)
SELECT count(*) FROM access_logs
WHERE created_at >= '2025-06-01 00:00+00' AND created_at < '2025-06-01 01:00+00';
ROLLBACK;
```

```
Aggregate  (actual time=2.9..2.9 rows=1 loops=1)
  Buffers: shared hit=52 read=22
  ->  Bitmap Heap Scan on access_logs  (actual time=0.6..2.8 rows=600 loops=1)
        Recheck Cond: ((created_at >= ...) AND (created_at < ...))
        Rows Removed by Index Recheck: 3080
        Heap Blocks: lossy=32
        ->  Bitmap Index Scan on idx_logs_created_brin  (actual time=0.3..0.3 rows=320 loops=1)
Execution Time: 3.0 ms          (minh họa)
```

Đọc kết quả: `Heap Blocks: lossy=32` — BRIN chỉ biết "range nào có thể chứa", nên đọc cả range rồi lọc lại (`Rows Removed by Index Recheck`). Vẫn nhanh hơn Seq Scan ~70 lần với index nhỏ hơn B-Tree hàng nghìn lần.

### Bước 4 — Phá correlation để thấy BRIN mất tác dụng

```sql
CREATE TABLE access_logs_shuffled AS SELECT * FROM access_logs ORDER BY random();
CREATE INDEX ON access_logs_shuffled USING brin (created_at);
ANALYZE access_logs_shuffled;
EXPLAIN (ANALYZE, BUFFERS)
SELECT count(*) FROM access_logs_shuffled
WHERE created_at >= '2025-06-01 00:00+00' AND created_at < '2025-06-01 01:00+00';
-- Planner thường chọn Seq Scan; nếu ép dùng BRIN sẽ thấy Heap Blocks: lossy ≈ toàn bảng
```

### Bước 5 — GIN cho JSONB

`books.attributes` do `seed.sql` sinh ra; lấy một cặp key/value có thật để lọc:

```sql
SELECT jsonb_build_object(k, v)::text AS filter
FROM books, jsonb_each(attributes) AS e(k, v)
WHERE jsonb_typeof(v) IN ('string', 'number', 'boolean')
LIMIT 1 \gset

\echo :filter
EXPLAIN (ANALYZE, BUFFERS) SELECT count(*) FROM books WHERE attributes @> :'filter'::jsonb;

CREATE INDEX idx_books_attr_gin ON books USING gin (attributes jsonb_path_ops);
EXPLAIN (ANALYZE, BUFFERS) SELECT count(*) FROM books WHERE attributes @> :'filter'::jsonb;
-- Kỳ vọng: Seq Scan → Bitmap Index Scan on idx_books_attr_gin (nếu giá trị đủ chọn lọc)
```

Nếu giá trị lọc xuất hiện ở > ~20% số sách, planner có thể vẫn chọn Seq Scan — đúng đắn (xem [Bài 9](09-index-pitfalls.md)).

### Bước 6 — `pg_trgm` cho `ILIKE '%x%'` và full-text

```sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;
SELECT substr(title, 2, 5) AS kw FROM books WHERE id = 777 \gset

EXPLAIN (ANALYZE, BUFFERS) SELECT id, title FROM books WHERE title ILIKE '%' || :'kw' || '%';
CREATE INDEX idx_books_title_trgm ON books USING gin (title gin_trgm_ops);
EXPLAIN (ANALYZE, BUFFERS) SELECT id, title FROM books WHERE title ILIKE '%' || :'kw' || '%';

-- Full-text bằng expression index
CREATE INDEX idx_books_title_fts ON books USING gin (to_tsvector('simple', title));
SELECT split_part(title, ' ', 1) AS word FROM books WHERE id = 777 \gset
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, title FROM books
WHERE to_tsvector('simple', title) @@ plainto_tsquery('simple', :'word');
```

### Bước 7 — GiST: exclusion constraint & SP-GiST: điểm gần nhất

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;
CREATE TABLE room_bookings (
  id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  room_id bigint NOT NULL,
  during tstzrange NOT NULL,
  EXCLUDE USING gist (room_id WITH =, during WITH &&)
);
INSERT INTO room_bookings (room_id, during) VALUES (1, '[2025-06-01 09:00+07, 2025-06-01 10:00+07)');
INSERT INTO room_bookings (room_id, during) VALUES (1, '[2025-06-01 09:30+07, 2025-06-01 11:00+07)');
-- ERROR: conflicting key value violates exclusion constraint "room_bookings_room_id_during_excl"

CREATE TABLE stores (id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY, name text, location point);
INSERT INTO stores (name, location)
SELECT 'store-' || g, point(102 + random() * 8, 8 + random() * 15)   -- kinh độ, vĩ độ ~ Việt Nam
FROM generate_series(1, 1000000) g;
ANALYZE stores;

EXPLAIN (ANALYZE, BUFFERS) SELECT name FROM stores ORDER BY location <-> point '(105.85,21.03)' LIMIT 5;
CREATE INDEX idx_stores_loc ON stores USING spgist (location);
EXPLAIN (ANALYZE, BUFFERS) SELECT name FROM stores ORDER BY location <-> point '(105.85,21.03)' LIMIT 5;
-- Trước: Seq Scan + top-N Sort trên 1 triệu dòng. Sau: Index Scan using idx_stores_loc, Order By: (location <-> ...)
```

> `<->` trên `point` là khoảng cách Euclid trên mặt phẳng, không phải km thật. Bài toán bản đồ thực tế dùng PostGIS `geography`.

### Bước 8 — Dọn dẹp

Để các bài sau (đặc biệt [Bài 11](11-case-study-postgres.md)) bắt đầu từ trạng thái "chưa tối ưu":

```sql
DROP INDEX IF EXISTS idx_books_attr_gin, idx_books_title_trgm, idx_books_title_fts, idx_books_isbn_hash;
DROP TABLE IF EXISTS access_logs_shuffled, room_bookings, stores;
-- access_logs có thể giữ lại để dùng ở Bài 10
```

## ⚠️ Lỗi thường gặp & Best practices

- ❌ Tạo GIN `jsonb_ops` rồi query bằng `attributes->>'k' = 'v'` → index không được dùng. ✅ Dùng `@>` hoặc expression B-Tree cho key cố định.
- ❌ Expression full-text index dùng `to_tsvector(title)` (1 tham số) → lỗi "functions in index expression must be marked IMMUTABLE". ✅ Luôn ghi rõ config: `to_tsvector('simple', title)` và query dùng **đúng** biểu thức đó.
- ❌ BRIN trên cột không tương quan với thứ tự vật lý (ví dụ `user_id`, cột hay UPDATE). ✅ Kiểm tra `pg_stats.correlation` trước; dữ liệu hơi lộn xộn thì thử `minmax_multi` (PG 14+).
- ❌ Dùng trigram cho chuỗi tìm 1–2 ký tự. ✅ Yêu cầu tối thiểu 3 ký tự hoặc dùng full-text.
- ❌ Bitmap index Oracle trên bảng OLTP nhiều phiên ghi → deadlock/khóa diện rộng.
- ❌ Hash index trên PostgreSQL < 10 (không WAL). ✅ PG 10+ mới dùng; vẫn nên đo so với B-Tree.
- ✅ GIN trên bảng ghi nhiều: theo dõi pending list, cân nhắc `fastupdate`, `gin_pending_list_limit`, đảm bảo autovacuum chạy đều.
- ✅ Full-text tiếng Việt: config `'simple'` (không stemming) thường hợp hơn `'english'`; muốn bỏ dấu dùng extension `unaccent` (cần tạo text search configuration riêng).
- ✅ Mỗi index đặc biệt đều tốn chỗ và chi phí ghi — đo kích thước bằng `pg_relation_size` và đo thời gian INSERT ([Bài 10](10-index-maintenance.md)).

## 💼 Câu hỏi phỏng vấn

1. Hash index của PostgreSQL có ưu và nhược gì so với B-Tree?
<details><summary>Đáp án</summary>

Ưu: chỉ lưu mã băm 4 byte nên nhỏ và ổn định với khóa dài, tra `=` O(1). Nhược: chỉ hỗ trợ `=`, không UNIQUE, không nhiều cột, không index-only scan, không sắp xếp. Trước PG 10 còn không ghi WAL. Phần lớn trường hợp B-Tree vẫn là lựa chọn mặc định.
</details>

2. GIN khác B-Tree ở điểm cốt lõi nào? Vì sao GIN ghi chậm?
<details><summary>Đáp án</summary>

GIN là inverted index: một dòng sinh **nhiều key** (phần tử mảng, cặp JSON, từ, trigram), mỗi key trỏ tới posting list các TID. B-Tree mỗi dòng có đúng một entry. Vì một INSERT phải cập nhật nhiều posting list nên ghi đắt; `fastupdate` gom vào pending list để ghi nhanh hơn nhưng làm đọc chậm hơn tới khi được gộp.
</details>

3. `jsonb_ops` và `jsonb_path_ops` khác nhau thế nào?
<details><summary>Đáp án</summary>

`jsonb_ops` (mặc định) index riêng từng key và value, hỗ trợ cả `?`, `?|`, `?&` (kiểm tra key tồn tại) lẫn `@>`, `@?`, `@@`. `jsonb_path_ops` index mã băm của đường dẫn tới mỗi value, chỉ hỗ trợ `@>`, `@?`, `@@` nhưng nhỏ hơn và thường nhanh hơn cho containment.
</details>

4. Làm sao tăng tốc `WHERE title ILIKE '%abc%'` trong PostgreSQL?
<details><summary>Đáp án</summary>

B-Tree không giúp được vì không có tiền tố cố định. Dùng extension `pg_trgm` với `GIN (title gin_trgm_ops)` (hoặc GiST `gist_trgm_ops`). Chuỗi tìm cần ≥ 3 ký tự để hiệu quả. Nếu tìm theo **từ** chứ không theo chuỗi con, full-text (`tsvector` + GIN) thường tốt hơn và có xếp hạng.
</details>

5. GiST khác SP-GiST thế nào?
<details><summary>Đáp án</summary>

GiST là cây cân bằng mà vùng bao của các node **có thể chồng lấn** (giống R-Tree), hợp cho hình học, range, exclusion constraint. SP-GiST phân hoạch không gian **không chồng lấn** (quad-tree, k-d tree, radix tree), cây có thể không cân bằng, hợp với dữ liệu phân cụm không đều như điểm, tiền tố chuỗi, IP.
</details>

6. Exclusion constraint là gì? Cho ví dụ.
<details><summary>Đáp án</summary>

Ràng buộc tổng quát hóa UNIQUE: không cho hai dòng thỏa đồng thời các toán tử chỉ định. Ví dụ `EXCLUDE USING gist (room_id WITH =, during WITH &&)` cấm hai lịch đặt cùng phòng có khoảng thời gian chồng nhau. Cần GiST (và `btree_gist` cho toán tử `=` trên kiểu vô hướng).
</details>

7. BRIN hoạt động thế nào, khi nào dùng, khi nào không?
<details><summary>Đáp án</summary>

BRIN lưu tóm tắt (mặc định min/max) cho mỗi dải `pages_per_range` page. Query chỉ đọc các dải có thể chứa giá trị rồi recheck. Rất nhỏ, ghi rẻ; hợp với bảng lớn mà giá trị tương quan với thứ tự vật lý (log, time-series append-only). Không hợp khi dữ liệu xáo trộn/UPDATE nhiều, hoặc khi cần tra điểm một dòng nhanh.
</details>

8. Oracle bitmap index và "Bitmap Heap Scan" của PostgreSQL có giống nhau không?
<details><summary>Đáp án</summary>

Không. Bitmap index Oracle là cấu trúc **lưu trên đĩa**, mỗi giá trị một bitmap, hợp data warehouse, rất tệ cho OLTP vì khóa diện rộng khi cập nhật. Bitmap Heap Scan của PostgreSQL là **chiến lược thực thi**: dựng bitmap TID/page trong bộ nhớ từ một hoặc nhiều index (B-Tree, GIN, BRIN…) rồi đọc heap theo thứ tự vật lý.
</details>

9. Khi nào chọn Columnstore index trong SQL Server?
<details><summary>Đáp án</summary>

Cho truy vấn phân tích quét/tổng hợp số lượng dòng lớn (báo cáo, data warehouse, HTAP): dữ liệu lưu theo cột, nén cao, xử lý batch mode. Không hợp cho tra cứu điểm từng dòng hay bảng cập nhật dày đặc từng dòng (dù nonclustered columnstore trên bảng OLTP vẫn khả thi cho phân tích thời gian thực).
</details>

## 🏋️ Bài tập

**Cơ bản**
- Tạo hash index và B-Tree trên `access_logs.path`, so sánh kích thước và thời gian `WHERE path = '/api/books/123'`.
- Viết query liệt kê mọi index trong DB kèm access method (`pg_am.amname`) và kích thước.

**Trung bình**
- Với `access_logs`, tạo BRIN với `pages_per_range` = 8, 32, 128; lập bảng: kích thước index, số `Heap Blocks: lossy`, thời gian cho truy vấn 1 giờ và 1 ngày.
- Thêm generated column `tsv` cho `books` (title + category) với trọng số `setweight`, index GIN, viết query xếp hạng bằng `ts_rank`.

**Nâng cao**
- Mô phỏng UPDATE ngẫu nhiên 20% `created_at` của `access_logs`, đo lại BRIN `minmax` vs `minmax_multi` (PG 14+).
- So sánh GIN vs GiST trigram trên `books.title`: kích thước, thời gian build, thời gian `ILIKE`, khả năng `ORDER BY <->`. Rút ra khi nào chọn loại nào.

## 🔗 Tài liệu tham khảo

- [PostgreSQL: Index Types](https://www.postgresql.org/docs/current/indexes-types.html)
- [PostgreSQL: GIN Indexes](https://www.postgresql.org/docs/current/gin.html)
- [PostgreSQL: GiST Indexes](https://www.postgresql.org/docs/current/gist.html)
- [PostgreSQL: SP-GiST Indexes](https://www.postgresql.org/docs/current/spgist.html)
- [PostgreSQL: BRIN Indexes](https://www.postgresql.org/docs/current/brin.html)
- [PostgreSQL: Hash Indexes](https://www.postgresql.org/docs/current/hash-index.html)
- [PostgreSQL: pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html)
- [PostgreSQL: JSONB Indexing](https://www.postgresql.org/docs/current/datatype-json.html#JSON-INDEXING)
- [PostgreSQL: Full Text Search — Preferred Index Types](https://www.postgresql.org/docs/current/textsearch-indexes.html)
- [MySQL: Full-Text Search Functions](https://dev.mysql.com/doc/refman/8.0/en/fulltext-search.html)
- [SQL Server: Columnstore indexes overview](https://learn.microsoft.com/sql/relational-databases/indexes/columnstore-indexes-overview)
- [Oracle: Indexes and Index-Organized Tables (Concepts)](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/indexes-and-index-organized-tables.html)
