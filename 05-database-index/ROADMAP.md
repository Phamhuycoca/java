# 🗂️ Database Index Roadmap: Toàn tập về Index

**Hiểu → Chọn đúng loại → Đọc plan → Tối ưu**

> ⭐ = Must-know topic
>
> Hệ minh họa chính: **PostgreSQL 17** (chạy bằng Docker). Mỗi loại index có bảng so sánh với **MySQL (InnoDB), SQL Server, Oracle**.
> Dữ liệu mẫu: CSDL `bookstore` (books, authors, orders, order_items, users) được sinh **hàng triệu dòng** bằng `generate_series` để thấy rõ khác biệt khi có và không có index.
>
> Nên học sau [Java Core](../01-java-core/ROADMAP.md) và trước [Spring Data JPA](../02-spring-boot/06-spring-data-jpa.md).

```
[1] Index là gì → [2] B-Tree⭐ → [3] Clustered vs Non-clustered → [4] Composite Index⭐ → [5] Covering Index
                                                                                                   ↓
[10] Chi phí & bảo trì ← [9] Khi index bị bỏ qua⭐ ← [8] Execution Plan⭐ ← [7] Các loại index đặc biệt ← [6] Unique, Partial, Expression
        ↓
[11] Case study: tối ưu bookstore trên PostgreSQL 🏆
```

---

## 1. Index là gì & DB đọc dữ liệu thế nào → [bài học](01-index-fundamentals.md)
- Page/block, heap table, cách dữ liệu nằm trên đĩa
- Full table scan vs index scan: chi phí I/O
- Index như "mục lục sách": đánh đổi đọc nhanh / ghi chậm
- Selectivity & cardinality
- Chuẩn bị lab: Postgres trong Docker + sinh dữ liệu triệu dòng

## 2. B-Tree Index ⭐ → [bài học](02-btree-index.md)
- Cấu trúc B+Tree: root, branch, leaf, độ cao cây
- Tìm bằng (`=`), khoảng (`BETWEEN`, `<`, `>`), `ORDER BY`, `MIN/MAX`
- `LIKE 'abc%'` dùng được index, `LIKE '%abc'` thì không
- NULL trong B-Tree, thứ tự ASC/DESC
- So sánh 4 hệ quản trị

## 3. Clustered vs Non-clustered → [bài học](03-clustered-nonclustered.md)
- Heap table (Postgres) vs index-organized table (InnoDB, SQL Server clustered, Oracle IOT)
- Secondary index trỏ về đâu: TID/ROWID vs primary key
- Hệ quả khi chọn primary key: UUID ngẫu nhiên vs số tăng dần / UUIDv7
- Lệnh `CLUSTER` của Postgres và correlation

## 4. Composite Index (Multi-column) ⭐ → [bài học](04-composite-index.md)
- Quy tắc leftmost prefix
- Thứ tự cột: bằng (`=`) trước, khoảng (range) sau
- Composite index phục vụ cả `WHERE` + `ORDER BY`
- Skip scan (Oracle, MySQL 8.0.13+, Postgres 18)
- Một composite vs nhiều single-column index (bitmap AND/OR)

## 5. Covering Index & Index-Only Scan → [bài học](05-covering-index.md)
- Covering index là gì, tránh "quay lại bảng" (heap fetch / key lookup)
- `INCLUDE` (Postgres, SQL Server) và cách làm tương đương ở MySQL/Oracle
- Visibility map & `VACUUM` ảnh hưởng index-only scan
- Đánh đổi: index to hơn

## 6. Unique, Partial & Expression Index → [bài học](06-unique-partial-expression.md)
- Unique index vs unique constraint, NULL trong unique
- Partial index (Postgres) / Filtered index (SQL Server): `WHERE status = 'PENDING'`
- Expression index / Function-based index: `lower(email)`, `date(created_at)`
- Cách mô phỏng ở hệ không hỗ trợ (generated column trong MySQL)

## 7. Các loại index đặc biệt → [bài học](07-special-index-types.md)
- Hash index
- GIN: JSONB, mảng, full-text search
- GiST & SP-GiST: dữ liệu không gian, range, tìm gần đúng (`pg_trgm`)
- BRIN: bảng log/time-series khổng lồ
- Bitmap index (Oracle), Columnstore (SQL Server), Full-text (MySQL), Spatial
- Bảng tổng hợp: loại index nào, hệ nào, dùng khi nào

## 8. Đọc Execution Plan ⭐ → [bài học](08-execution-plan.md)
- `EXPLAIN` vs `EXPLAIN (ANALYZE, BUFFERS)`
- Các node: Seq Scan, Index Scan, Index Only Scan, Bitmap Heap Scan
- Cost, rows ước lượng vs thực tế, loops, buffers
- Join: Nested Loop, Hash Join, Merge Join
- Công cụ: explain.depesz.com, `auto_explain`, `pg_stat_statements`; tương đương ở MySQL/SQL Server/Oracle

## 9. Khi nào index bị bỏ qua ⭐ → [bài học](09-index-pitfalls.md)
- Hàm/biểu thức bọc cột: `WHERE lower(name) = ...`, `WHERE created_at::date = ...`
- Ép kiểu ngầm định (implicit cast), so sánh khác kiểu
- `LIKE '%x%'`, `OR`, `NOT IN`, `!=`
- Selectivity thấp, bảng nhỏ: optimizer chọn Seq Scan là đúng
- Thống kê cũ (`ANALYZE`), parameter sniffing / generic plan
- Phân trang `OFFSET` lớn → keyset pagination

## 10. Chi phí & bảo trì index → [bài học](10-index-maintenance.md)
- Write amplification: INSERT/UPDATE/DELETE chậm hơn, HOT update
- Index bloat, `REINDEX CONCURRENTLY`, `VACUUM`
- `CREATE INDEX CONCURRENTLY` trên production
- Tìm index thừa/trùng/không dùng (`pg_stat_user_indexes`)
- Tìm index còn thiếu: `pg_stat_statements`, slow query log
- Index cho foreign key

## 11. Case study: tối ưu bookstore trên PostgreSQL 🏆 → [bài học](11-case-study-postgres.md)
- Tập 6–8 query chậm thực tế của bookstore (tìm sách, lịch sử đơn hàng, báo cáo doanh thu, tìm kiếm full-text, dashboard admin)
- Quy trình: đo → đọc plan → giả thuyết → tạo index → đo lại
- Bảng kết quả trước/sau (thời gian, buffers, kích thước index)
- Liên hệ với Spring Data JPA: index cho query sinh từ repository, N+1
- Checklist thiết kế index cho dự án mới

---

← [Kubernetes Roadmap](../04-kubernetes/ROADMAP.md) | [README](../README.md)
