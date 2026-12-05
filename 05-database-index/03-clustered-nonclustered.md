# Bài 3: Clustered vs Non-clustered

> Chuyên đề: Database Index · [← Bài trước](02-btree-index.md) · [Roadmap](ROADMAP.md) · [Bài sau →](04-composite-index.md)

> **Bối cảnh:** team bookstore tranh luận: "Đổi `orders.id` từ `bigint` sang UUID cho dễ sinh ID ở phía Java, có sao không?". Người dùng MySQL bảo "UUID làm InnoDB chậm hẳn"; người dùng Postgres bảo "bên mình heap nên không sao". Cả hai chỉ đúng một nửa. Câu trả lời nằm ở cách mỗi hệ quản trị **tổ chức bảng**: heap hay clustered (index-organized). Bài này làm rõ sự khác biệt, đo tác động của UUID ngẫu nhiên và dùng lệnh `CLUSTER` để thấy **correlation** ảnh hưởng tới I/O ra sao.

## 🎯 Mục tiêu

- Phân biệt **heap table** (Postgres, Oracle mặc định) và **index-organized / clustered table** (InnoDB, SQL Server clustered index, Oracle IOT).
- Biết **secondary index** trỏ về dòng bằng gì (TID/ROWID/RID hay **giá trị PK**) và hệ quả với hiệu năng.
- Đánh giá chọn primary key: `bigint` tăng dần, **UUIDv4 ngẫu nhiên**, **UUIDv7** (sắp theo thời gian).
- Dùng `CLUSTER` và `pg_stats.correlation` để hiểu vì sao cùng một index nhưng số page đọc khác nhau rất nhiều.

## 🧰 Chuẩn bị

- Container `pg-index` và dữ liệu từ **`seed.sql` ở [Bài 1](01-index-fundamentals.md)**.
- `docker exec -it pg-index psql -U postgres -d bookstore`, bật `\timing on`.
- Extension `pgstattuple` (đã bật ở [Bài 2](02-btree-index.md); nếu chưa: `CREATE EXTENSION IF NOT EXISTS pgstattuple;`).
- Lab tạo thêm bảng thử nghiệm khoảng 2 triệu dòng × 3, cần ~1 GB đĩa trống. Máy yếu giảm xuống 500.000 dòng.

## 📚 Lý thuyết

### Heap table (Postgres) vs index-organized table (InnoDB, SQL Server clustered, Oracle IOT)

**Heap table**: dữ liệu bảng nằm riêng, không theo thứ tự nào; **mọi** index (kể cả PK) là cấu trúc riêng trỏ vào heap.

```
 PostgreSQL (heap)
   orders_pkey (B-tree)            idx_orders_user_id (B-tree)
   leaf: id → TID                  leaf: user_id → TID
        │                                 │
        └──────────────┬──────────────────┘
                       ▼
   Heap orders: ┌────────┬────────┬────────┬────────┐
                │ page 0 │ page 1 │ page 2 │  ...   │   dòng nằm chỗ nào còn trống
                └────────┴────────┴────────┴────────┘
```

**Index-organized table (clustered)**: bảng **chính là** một B+tree sắp theo khóa clustered (thường là PK); leaf chứa **toàn bộ dòng**. Không có heap riêng.

```
 MySQL InnoDB / SQL Server clustered index / Oracle IOT
                         ┌───────────────┐
                         │   root (id)   │
                         └──┬─────────┬──┘
                ┌───────────┘         └──────────────┐
                ▼                                    ▼
   leaf =  ┌──────────────────────┐     ┌───────────────────────┐
   dữ liệu │ id=1 │ toàn bộ cột   │◄──►│ id=90 │ toàn bộ cột   │◄──► ...
           │ id=2 │ toàn bộ cột   │     │ id=91 │ toàn bộ cột   │
           └──────────────────────┘     └───────────────────────┘
```

Vì dữ liệu nằm theo thứ tự khóa clustered, mỗi bảng chỉ có **đúng một** clustered index. Các index còn lại là **non-clustered (secondary)**.

| | Heap | Clustered / IOT |
|---|---|---|
| Tra theo PK | B-tree PK → heap (2 bước) | 1 lần đi xuống cây là có cả dòng |
| Range scan theo PK | dòng có thể rải rác trên heap | dòng liền kề nhau, rất ít page |
| Tra theo secondary index | index → TID → heap | index → **PK** → đi xuống clustered tree lần nữa |
| Insert | ghi vào chỗ trống bất kỳ | phải chèn đúng vị trí theo khóa, có thể **tách page** |
| Kích thước secondary | khóa + TID 6 byte | khóa + **toàn bộ PK** |

Đặc điểm từng hệ:

- **PostgreSQL**: luôn là heap. Không có clustered index "sống"; `CLUSTER` chỉ sắp xếp lại **một lần** (xem mục cuối).
- **MySQL InnoDB**: luôn clustered theo PK. Không khai báo PK thì InnoDB dùng UNIQUE index đầu tiên có mọi cột `NOT NULL`; không có nữa thì tự sinh cột ẩn 6 byte (`GEN_CLUST_INDEX`).
- **SQL Server**: bảng không có clustered index là **heap** (dòng định vị bằng RID). `PRIMARY KEY` mặc định tạo **clustered index** (nếu bảng chưa có), nhưng có thể khai báo `PRIMARY KEY NONCLUSTERED` và đặt clustered index lên cột khác (vd. `created_at`).
- **Oracle**: mặc định heap (định vị bằng ROWID). Muốn clustered thì tạo bảng `ORGANIZATION INDEX` (IOT).

```sql
-- MySQL: bảng InnoDB clustered theo id
CREATE TABLE orders (
  id BIGINT AUTO_INCREMENT PRIMARY KEY,
  user_id BIGINT NOT NULL,
  status VARCHAR(16) NOT NULL,
  total DECIMAL(12,2) NOT NULL,
  created_at DATETIME(6) NOT NULL,
  INDEX idx_orders_user_id (user_id)
) ENGINE=InnoDB;

-- SQL Server: PK nonclustered, clustered index theo created_at
CREATE TABLE dbo.orders (
  id BIGINT IDENTITY(1,1) NOT NULL CONSTRAINT pk_orders PRIMARY KEY NONCLUSTERED,
  user_id BIGINT NOT NULL,
  status VARCHAR(16) NOT NULL,
  total DECIMAL(12,2) NOT NULL,
  created_at DATETIME2 NOT NULL
);
CREATE CLUSTERED INDEX cix_orders_created_at ON dbo.orders (created_at);

-- Oracle: Index-Organized Table
CREATE TABLE orders (
  id NUMBER(19) NOT NULL,
  user_id NUMBER(19) NOT NULL,
  status VARCHAR2(16) NOT NULL,
  total NUMBER(12,2) NOT NULL,
  created_at TIMESTAMP NOT NULL,
  CONSTRAINT pk_orders PRIMARY KEY (id)
) ORGANIZATION INDEX;
```

### Secondary index trỏ về đâu: TID/ROWID vs primary key

```
 PostgreSQL:  idx_orders_user_id ── (user_id=42, TID=(1234,7)) ──► heap page 1234, item 7
                                                                   (1 lần nhảy)

 InnoDB:      idx_orders_user_id ── (user_id=42, id=987654) ──► clustered tree: root → branch → leaf(id=987654)
                                                                   (đi xuống thêm cả cây PK)
```

| | PostgreSQL | MySQL (InnoDB) | SQL Server | Oracle |
|---|---|---|---|---|
| Secondary trỏ bằng | TID (block, offset), 6 byte | Giá trị PK | RID (heap) hoặc **clustered key** | ROWID (heap); IOT: logical rowid (PK + "guess") |
| Tên bước quay lại bảng | heap fetch | (đọc clustered index) | **Key Lookup** / RID Lookup | TABLE ACCESS BY INDEX ROWID |
| Khi dòng đổi vị trí vật lý | Mọi index cần entry mới (trừ HOT update) | Secondary không đổi | Heap: forwarding pointer; clustered: không đổi | Row migration (ROWID giữ nguyên, thêm một lần nhảy) |
| PK to ảnh hưởng | Chỉ PK index | **Mọi** secondary index phình theo | Mọi nonclustered index (nếu là clustered key) | IOT: secondary phình theo |

Hệ quả:

- **InnoDB/SQL Server**: PK (clustered key) nên **ngắn, tăng dần, không đổi**. PK `VARCHAR(255)` hoặc UUID dạng chuỗi 36 ký tự làm mọi secondary index phình to.
- **Postgres**: tra secondary rẻ hơn (1 lần nhảy), nhưng mỗi `UPDATE` tạo phiên bản dòng mới ở vị trí mới. Nếu không đủ điều kiện **HOT** (Heap-Only Tuple: không cột nào có index bị đổi và page còn chỗ), **mọi** index phải thêm entry mới. Đây là lý do "write amplification" của Postgres ([Bài 10](10-index-maintenance.md)).
- **Covering index** ([Bài 5](05-covering-index.md)) bỏ được bước quay lại bảng ở mọi hệ.

### Hệ quả khi chọn primary key: UUID ngẫu nhiên vs số tăng dần / UUIDv7

**Khóa tăng dần** (`bigint identity`, sequence): mọi insert rơi vào **leaf phải nhất**. Page đầy thì tách, page cũ giữ đầy (Postgres để ~90% theo `fillfactor`), page mới chỉ có entry mới. Chỉ vài page "nóng" nằm trong cache.

**UUIDv4 ngẫu nhiên** (`gen_random_uuid()`): mỗi insert rơi vào **một leaf bất kỳ**.

```
 Khóa tăng dần                          UUIDv4 ngẫu nhiên
 leaf: [████][████][████][██▒ ]◄ insert  leaf: [██▒▒][█▒██][▒███][██▒█] ◄ insert khắp nơi
       đầy    đầy   đầy  nóng                  tách page 50/50 → mỗi page chỉ ~50–70% đầy
```

- Page split ở giữa cây chia đôi (50/50), nên index **to hơn** và mật độ leaf thấp.
- Mọi leaf đều có thể bị ghi, nên **working set = toàn bộ index**. Khi index lớn hơn RAM thì insert biến thành random I/O.
- Sau mỗi checkpoint, lần sửa đầu tiên của một page phải ghi **full-page image** vào WAL. Ghi rải rác nghĩa là nhiều page bị "sửa lần đầu", **WAL tăng mạnh**.
- Với **InnoDB/SQL Server clustered**, toàn bộ **bảng** (không chỉ index PK) bị chèn ngẫu nhiên và phân mảnh, nên tác hại lớn hơn nhiều so với Postgres.
- `uuid` 16 byte so với `bigint` 8 byte; lưu UUID dạng `text`/`varchar(36)` thì còn tệ hơn (37+ byte, so sánh theo collation).

**UUIDv7** (RFC 9562): 48 bit đầu là timestamp mili giây, phần còn lại ngẫu nhiên. Giá trị **tăng gần như đơn điệu theo thời gian** nên giữ được ưu điểm của UUID (sinh phân tán, khó đoán số lượng) mà insert gần giống khóa tăng dần.

| Hệ quản trị | Sinh UUID ngẫu nhiên | Phương án tăng dần |
|---|---|---|
| PostgreSQL | `gen_random_uuid()` (core từ PG 13) | `uuidv7()` có sẵn từ **PG 18**; PG 17 trở xuống: sinh UUIDv7 ở ứng dụng hoặc extension bên thứ ba |
| MySQL (InnoDB) | `UUID()` (là v1) | `UUID_TO_BIN(UUID(), 1)` lưu `BINARY(16)`, đảo phần thời gian lên đầu (8.0+) |
| SQL Server | `NEWID()` | `NEWSEQUENTIALID()` (chỉ dùng làm `DEFAULT`) |
| Oracle | `SYS_GUID()` (RAW(16)) | Thường dùng sequence/identity cho PK |

Khuyến nghị: PK nội bộ dùng `bigint identity`. Cần ID công khai, khó đoán thì dùng **UUIDv7** (hoặc thêm một cột UUID riêng có UNIQUE index). Tránh UUIDv4 làm clustered key trên InnoDB/SQL Server.

### Lệnh `CLUSTER` của Postgres và correlation

**Correlation** (trong `pg_stats`) đo mức thứ tự vật lý của dòng trên heap khớp với thứ tự giá trị của cột, từ -1 đến 1:

- `orders.created_at`: ≈ **1** (dòng được chèn theo thời gian). Range scan theo `created_at` đọc các heap page **liền nhau**.
- `books.author_id`: ≈ **0** (ngẫu nhiên). Lấy 2.000 cuốn của 100 tác giả có thể chạm ~2.000 heap page khác nhau.

```
 correlation ≈ 0: index author_id 1..100 → TID rải khắp heap
   heap: [▓ ][  ▓][ ▓ ][▓  ][  ▓][ ▓▓][▓  ] ...   → đọc gần như mọi page

 correlation ≈ 1 (sau CLUSTER):
   heap: [▓▓▓▓][▓▓▓▓][▓▓  ][    ][    ] ...        → đọc vài chục page liền nhau
```

Planner dùng correlation để ước lượng cost Index Scan: correlation cao thì random I/O ít, nên dễ chọn index hơn.

`CLUSTER` **ghi lại toàn bộ bảng** theo thứ tự một index:

```sql
CLUSTER books USING idx_books_author_id;
ANALYZE books;
```

Lưu ý quan trọng:

- Giữ khóa **ACCESS EXCLUSIVE** suốt quá trình (chặn cả `SELECT`), cần thêm dung lượng đĩa ≈ kích thước bảng + index. **Không** dùng tùy tiện trên production.
- Chỉ sắp xếp **một lần**. Dòng insert/update sau đó không giữ thứ tự (khác với clustered index của InnoDB/SQL Server). Postgres nhớ index đã dùng, lần sau chỉ cần `CLUSTER books;`.
- Đặt `fillfactor` thấp hơn cho bảng (vd. 90) để update có chỗ ghi tại chỗ (HOT), giữ thứ tự lâu hơn.
- Muốn làm online, cộng đồng thường dùng công cụ bên thứ ba `pg_repack`.

| | PostgreSQL | MySQL (InnoDB) | SQL Server | Oracle |
|---|---|---|---|---|
| Clustered thật (duy trì liên tục) | Không | Có, luôn theo PK | Có, tùy chọn (1 clustered index/bảng) | IOT (`ORGANIZATION INDEX`) |
| Sắp xếp lại một lần | `CLUSTER t USING idx` | `OPTIMIZE TABLE` (rebuild theo PK) | `ALTER INDEX ... REBUILD` | `ALTER TABLE ... MOVE` (+ attribute clustering 12c+) |
| Chỉ số đo "độ sắp xếp" | `pg_stats.correlation` | (không trực tiếp) | fragmentation trong `sys.dm_db_index_physical_stats` | `CLUSTERING_FACTOR` trong `USER_INDEXES` |

> Oracle `CLUSTERING_FACTOR` là khái niệm tương tự correlation: gần số block thì tốt (dữ liệu sắp xếp), gần số dòng thì xấu.

## 🧪 Thực hành (Lab)

**Bước 1: `ctid` thay đổi khi UPDATE**

```sql
SELECT ctid, id, status FROM orders WHERE id = 1;

BEGIN;
UPDATE orders SET status = 'PAID' WHERE id = 1;
SELECT ctid, id, status FROM orders WHERE id = 1;   -- ctid mới: phiên bản dòng mới
ROLLBACK;
```

Dòng "đổi chỗ" sau mỗi UPDATE (MVCC). Index trong Postgres trỏ vào **phiên bản** dòng chứ không trỏ vào "dòng logic".

**Bước 2: So sánh PK `bigint`, UUIDv4 và UUID tăng dần**

```sql
CREATE TABLE t_bigint (id bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY, payload text);
CREATE TABLE t_uuid4  (id uuid DEFAULT gen_random_uuid() PRIMARY KEY, payload text);
CREATE TABLE t_uuid_seq (id uuid PRIMARY KEY, payload text);

-- bigint tăng dần
SELECT pg_current_wal_lsn() AS lsn0 \gset
INSERT INTO t_bigint (payload) SELECT md5(g::text) FROM generate_series(1, 2000000) AS g;
SELECT pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), :'lsn0')) AS wal_bigint;

-- UUIDv4 ngẫu nhiên
SELECT pg_current_wal_lsn() AS lsn0 \gset
INSERT INTO t_uuid4 (payload) SELECT md5(g::text) FROM generate_series(1, 2000000) AS g;
SELECT pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), :'lsn0')) AS wal_uuid4;

-- UUID tăng dần: MÔ PHỎNG ý tưởng UUIDv7 (12 hex đầu tăng dần, không đúng chuẩn RFC 9562)
-- PG 18 trở lên: dùng thẳng DEFAULT uuidv7()
SELECT pg_current_wal_lsn() AS lsn0 \gset
INSERT INTO t_uuid_seq (id, payload)
SELECT (lpad(to_hex(1700000000000 + g), 12, '0') || substr(md5(g::text), 1, 20))::uuid,
       md5(g::text)
FROM generate_series(1, 2000000) AS g;
SELECT pg_size_pretty(pg_wal_lsn_diff(pg_current_wal_lsn(), :'lsn0')) AS wal_uuid_seq;
```

Ghi lại thời gian (`\timing`) và lượng WAL, rồi so sánh index:

```sql
SELECT 't_bigint_pkey' AS idx, * FROM pgstatindex('t_bigint_pkey')
UNION ALL SELECT 't_uuid4_pkey', * FROM pgstatindex('t_uuid4_pkey')
UNION ALL SELECT 't_uuid_seq_pkey', * FROM pgstatindex('t_uuid_seq_pkey');
```

Kết quả mẫu (**minh họa**, xu hướng mới là điều cần chú ý):

| Index | Kích thước | `avg_leaf_density` | Thời gian insert | WAL |
|---|---|---|---|---|
| `t_bigint_pkey` | ~43 MB | ~90% | 1× | 1× |
| `t_uuid4_pkey` | ~75 MB | ~70% | 1,3–2× | 1,5–3× |
| `t_uuid_seq_pkey` | ~60 MB | ~90% | ~1,1× | ~1,1× |

Chênh lệch thời gian còn nhỏ khi index vừa RAM. Khi index lớn hơn `shared_buffers` + page cache (bảng hàng trăm triệu dòng), UUIDv4 kéo theo random I/O và khoảng cách tăng mạnh.

**Bước 3: Correlation và CLUSTER**

```sql
SET max_parallel_workers_per_gather = 0;
CREATE INDEX idx_books_author_id ON books (author_id);

SELECT attname, correlation FROM pg_stats
WHERE tablename = 'books' AND attname IN ('id', 'author_id');
-- id ≈ 1, author_id ≈ 0

EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM books WHERE author_id BETWEEN 1 AND 100;
```

Mẫu trước CLUSTER (**minh họa**):

```
Bitmap Heap Scan on books  (cost=42.98..5021.43 rows=1980 width=180) (actual time=0.420..6.912 rows=2011 loops=1)
  Recheck Cond: ((author_id >= 1) AND (author_id <= 100))
  Heap Blocks: exact=1823
  Buffers: shared hit=1831
  ->  Bitmap Index Scan on idx_books_author_id  (...)
        Index Cond: ((author_id >= 1) AND (author_id <= 100))
```

```sql
CLUSTER books USING idx_books_author_id;
ANALYZE books;

SELECT attname, correlation FROM pg_stats
WHERE tablename = 'books' AND attname IN ('id', 'author_id');
-- giờ author_id ≈ 1, id ≈ 0

EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM books WHERE author_id BETWEEN 1 AND 100;
```

Mẫu sau CLUSTER (**minh họa**): plan có thể chuyển sang `Index Scan`, `Buffers: shared hit≈50`. Giảm hơn 30 lần số page cho **cùng** query và **cùng** index.

**Bước 4: Dọn dẹp**

```sql
DROP TABLE t_bigint, t_uuid4, t_uuid_seq;
CLUSTER books USING books_pkey;     -- trả books về thứ tự theo id
DROP INDEX idx_books_author_id;
ANALYZE books;
RESET max_parallel_workers_per_gather;
```

## ⚠️ Lỗi thường gặp & Best practices

- ❌ **UUIDv4 (hoặc chuỗi ngẫu nhiên) làm PK clustered trên InnoDB/SQL Server.** Bảng phân mảnh, insert chậm dần. ✅ `BIGINT` tăng dần, UUIDv7, hoặc `UUID_TO_BIN(..., 1)` / `NEWSEQUENTIALID()`.
- ❌ **Lưu UUID dưới dạng `varchar(36)`.** ✅ Postgres dùng kiểu `uuid` (16 byte); MySQL dùng `BINARY(16)`; SQL Server `UNIQUEIDENTIFIER`.
- ❌ **PK quá rộng trên InnoDB** (composite nhiều cột chuỗi), khiến mọi secondary index chứa bản sao PK. ✅ Surrogate key ngắn + UNIQUE constraint cho natural key.
- ❌ **Chạy `CLUSTER` trên production giờ cao điểm**: khóa toàn bảng. ✅ Chạy trong maintenance window hoặc dùng công cụ online; cân nhắc partition theo thời gian ([Bài 10](10-index-maintenance.md)).
- ❌ **Nghĩ `CLUSTER` giữ thứ tự mãi mãi.** ✅ Theo dõi `pg_stats.correlation`, chạy lại định kỳ nếu thật sự cần.
- ❌ **Cập nhật PK.** Với clustered table, đổi PK nghĩa là di chuyển cả dòng và cập nhật mọi secondary index. ✅ PK bất biến.
- ✅ Bảng log/time-series ở Postgres thường **tự nhiên** có correlation ≈ 1 với cột thời gian, nên tận dụng được BRIN ([Bài 7](07-special-index-types.md)).

## 💼 Câu hỏi phỏng vấn

**1. Clustered index là gì? Một bảng có thể có mấy clustered index?**

<details><summary>Đáp án</summary>

Clustered index là index mà leaf chứa chính dữ liệu của bảng, bảng được lưu sắp theo khóa của index đó. Vì dữ liệu chỉ có thể sắp theo một thứ tự vật lý nên mỗi bảng có tối đa **một** clustered index. Mọi index khác là non-clustered (secondary).
</details>

**2. PostgreSQL có clustered index không?**

<details><summary>Đáp án</summary>

Không theo nghĩa InnoDB/SQL Server. Bảng Postgres luôn là heap. Lệnh `CLUSTER` sắp xếp lại heap theo một index **một lần**, không duy trì khi có ghi mới. Có thể xem correlation trong `pg_stats` để biết bảng còn "sắp xếp" đến đâu.
</details>

**3. Secondary index trong InnoDB lưu gì ở leaf? Hệ quả?**

<details><summary>Đáp án</summary>

Lưu khóa index + giá trị **primary key**. Tra theo secondary phải đi thêm một lần xuống clustered index (PK) để lấy dòng. Hệ quả: PK càng rộng thì mọi secondary index càng to; nhưng khi dòng di chuyển trong clustered tree (page split) thì secondary không phải cập nhật. Ngược lại, secondary index "miễn phí" chứa PK nên query chỉ cần cột index + PK là covering.
</details>

**4. Vì sao UUIDv4 làm PK gây hại, đặc biệt trên InnoDB?**

<details><summary>Đáp án</summary>

Giá trị ngẫu nhiên nên insert rơi vào leaf bất kỳ: page split 50/50 làm index/bảng phình (mật độ thấp), working set là toàn bộ cây nên cache kém, nhiều full-page write vào WAL/redo. Trên InnoDB, PK là clustered nên **cả bảng** bị chèn ngẫu nhiên và phân mảnh; mọi secondary index chứa UUID 16 byte (hoặc 36 byte nếu lưu chuỗi). Giải pháp: bigint tăng dần, UUIDv7 hoặc UUID có thứ tự thời gian.
</details>

**5. UUIDv7 khác UUIDv4 thế nào? Postgres hỗ trợ từ bản nào?**

<details><summary>Đáp án</summary>

UUIDv7 (RFC 9562) đặt timestamp Unix mili giây ở 48 bit đầu, phần còn lại ngẫu nhiên, nên giá trị tăng dần theo thời gian và insert vào B-tree gần giống sequence. UUIDv4 hoàn toàn ngẫu nhiên (122 bit). Postgres có hàm `uuidv7()` từ **PG 18**; bản cũ hơn sinh ở ứng dụng hoặc dùng extension.
</details>

**6. Correlation trong `pg_stats` là gì và ảnh hưởng gì đến plan?**

<details><summary>Đáp án</summary>

Hệ số tương quan (-1..1) giữa thứ tự vật lý của dòng trên heap và thứ tự giá trị cột. Gần ±1 thì Index Scan theo khoảng đọc các heap page liền nhau (ít random I/O), nên planner ước lượng cost thấp và dễ chọn index. Gần 0 thì mỗi dòng có thể ở page khác nhau, planner nghiêng về Bitmap Heap Scan hoặc Seq Scan.
</details>

**7. Key Lookup trong SQL Server là gì? Tương đương ở Postgres?**

<details><summary>Đáp án</summary>

Key Lookup là bước dùng clustered key lấy được từ nonclustered index để đi vào clustered index lấy các cột còn thiếu (với heap thì là RID Lookup). Ở Postgres tương đương là heap fetch trong Index Scan. Cả hai được loại bỏ bằng covering index (`INCLUDE`).
</details>

**8. Khi nào nên đặt clustered index của SQL Server lên cột khác PK?**

<details><summary>Đáp án</summary>

Khi truy vấn chủ đạo là quét khoảng theo cột khác, vd. bảng sự kiện thường truy vấn theo `created_at`. Clustered theo `created_at` (thường kèm cột phụ để unique) giúp range scan đọc liền mạch. PK khi đó khai báo `NONCLUSTERED`. Đánh đổi: mọi nonclustered index mang theo clustered key; nếu key không unique, SQL Server thêm "uniquifier".
</details>

## 🏋️ Bài tập

**Cơ bản**
1. Query `pg_stats` lấy correlation của mọi cột trong `orders` và `users`. Cột nào gần 1, cột nào gần 0? Giải thích dựa trên cách `seed.sql` sinh dữ liệu.
2. Dùng `bt_page_items` xem một leaf của `orders_pkey`; đối chiếu `ctid` với `SELECT ctid FROM orders WHERE id = ...`.

**Trung bình**
3. Tạo index `orders (user_id)`, đo `EXPLAIN (ANALYZE, BUFFERS)` của `SELECT * FROM orders WHERE user_id BETWEEN 1000 AND 1100`. Ước lượng số heap page phải đọc nếu bảng được CLUSTER theo `user_id`. (Không bắt buộc chạy `CLUSTER` trên bảng 5 triệu dòng; nếu chạy, cần vài phút và ~1 GB đĩa.)
4. Viết lại `CREATE TABLE users` cho MySQL InnoDB với PK là UUID theo cách tối ưu (`BINARY(16)`, `UUID_TO_BIN(UUID(), 1)`). Giải thích vì sao tham số thứ hai là `1`.

**Nâng cao**
5. Lặp lại Bước 2 của Lab với 10 triệu dòng và đặt `shared_buffers` nhỏ (khởi động lại container với `postgres -c shared_buffers=64MB`, tức thêm `-c shared_buffers=64MB` vào cuối lệnh `docker run`). Vẽ bảng thời gian insert theo từng mốc 2, 4, 6, 8, 10 triệu cho `t_bigint` và `t_uuid4`. Nhận xét.

## 🔗 Tài liệu tham khảo

- PostgreSQL: [CLUSTER](https://www.postgresql.org/docs/current/sql-cluster.html) · [pg_stats](https://www.postgresql.org/docs/current/view-pg-stats.html) · [UUID Functions](https://www.postgresql.org/docs/current/functions-uuid.html) · [Heap-Only Tuples (HOT)](https://www.postgresql.org/docs/current/storage-hot.html)
- MySQL: [Clustered and Secondary Indexes](https://dev.mysql.com/doc/refman/8.0/en/innodb-index-types.html) · [Miscellaneous Functions (UUID_TO_BIN)](https://dev.mysql.com/doc/refman/8.0/en/miscellaneous-functions.html)
- SQL Server: [Clustered and nonclustered indexes described](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/clustered-and-nonclustered-indexes-described) · [Heaps (tables without clustered indexes)](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/heaps-tables-without-clustered-indexes)
- Oracle: [Indexes and Index-Organized Tables](https://docs.oracle.com/en/database/oracle/oracle-database/19/cncpt/indexes-and-index-organized-tables.html)
- Use The Index, Luke: [Index-Organized Tables / Clustered Indexes](https://use-the-index-luke.com/sql/clustering/index-organized-clustered-index)
