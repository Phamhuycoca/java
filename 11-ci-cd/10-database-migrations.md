# Bài 10: Migration database trong CI/CD ⭐

> Chuyên đề: CI/CD · [← Bài trước](09-environments-deployment.md) · [Roadmap](ROADMAP.md) · [Bài sau →](11-deployment-strategies.md)

> **Bối cảnh:** Một pull request của bookstore có hai file migration, đều chạy trong tích tắc trên staging. File đầu thêm index cho bảng `orders`. Trên production bảng này có 40 triệu dòng, và `CREATE INDEX` khóa mọi thao tác ghi trong 6 phút: không ai đặt được hàng. File thứ hai đổi tên cột `total` thành `total_vnd`. Rolling update đang diễn ra, 4 pod bản cũ vẫn chạy câu `SELECT total`, và mọi request vào chúng đều lỗi. Người trực bấm quay lui, tức là đưa **thêm** pod bản cũ lên, và mọi thứ tệ hơn. Code quay lui được vì nó không có ký ức. Database thì có. Bài này nói về cách thay đổi schema mà không cần dừng dịch vụ, và không cần may mắn.

## 🎯 Mục tiêu

- Áp dụng **expand–contract**: mọi thay đổi schema đều tương thích với bản code đang chạy.
- Biết câu lệnh nào **khóa bảng** trên PostgreSQL, và cách viết thay thế.
- Đặt `lock_timeout`; tạo index `CONCURRENTLY`; backfill theo lô.
- Chọn **nơi chạy** migration: lúc khởi động ứng dụng, hay một bước riêng trong pipeline.
- Dùng Flyway và EF Core migration bundle trong CI/CD.
- Kiểm tra migration tự động trước khi merge.
- Hiểu vì sao **không quay lui schema**, và thay vào đó làm gì.

## 🧰 Chuẩn bị

- Deploy và quay lui ở [bài 9](09-environments-deployment.md). Flyway: [Spring bài 6](../02-spring-boot/06-spring-data-jpa.md); EF Core: [ASP.NET Core bài 6](../08-aspnet-core/06-ef-core.md).
- Index trong PostgreSQL: [Index bài 10](../05-database-index/10-index-maintenance.md).

---

## 📚 Phần A: Tương thích

### 1. Hai phiên bản code, một schema

```
thời gian ─────────────────────────────────────────────▶
code      N−1 ████████████▓▓▓▓░░
          N              ░░▓▓▓▓████████████            rolling update: cả hai cùng chạy
schema    N−1 ──────┐
          N         └──────────────────────            migration chạy trước
                    ▲        ▲
                    │        └─ quay lui code: N−1 lại chạy trên schema N
                    └─ từ đây, code N−1 đã phải sống với schema N
```

Quy tắc suy ra: **schema N phải dùng được với cả code N−1 lẫn code N.** Chỉ cần giữ điều này, bạn được luôn hai thứ: deploy không gián đoạn, và quay lui code an toàn.

| Thay đổi | Code N−1 còn chạy? |
|---|---|
| Thêm bảng, thêm cột cho phép null hoặc có default | ✅ |
| Thêm cột `NOT NULL` **không** default | ❌ `INSERT` của bản cũ lỗi |
| Bỏ cột, bỏ bảng | ❌ |
| Đổi tên cột, đổi kiểu | ❌ |
| Thêm ràng buộc mà dữ liệu của bản cũ có thể vi phạm | ❌ |

ORM làm việc bỏ cột nguy hiểm hơn bạn nghĩ: Hibernate và EF Core liệt kê **mọi cột đã ánh xạ** trong mỗi `SELECT`. Cột "không ai dùng" nhưng vẫn còn trong entity thì xóa đi là hỏng mọi truy vấn của bảng đó.

### 2. Expand–contract

Đổi `total numeric` thành `total_vnd bigint`, chia thành các lần phát hành:

| # | Migration | Code | Quay lui về bước trước? |
|---|---|---|---|
| 1 **Expand** | Thêm `total_vnd`, cho phép null | Ghi **cả hai** cột, đọc cột cũ | ✅ |
| 2 | Backfill dòng cũ (job riêng) | Như trên | ✅ |
| 3 | Thêm ràng buộc `NOT NULL` | Đọc cột mới, vẫn ghi cả hai | ✅ cột cũ vẫn đủ dữ liệu |
| 4 | Cho cột cũ được null | Chỉ dùng cột mới; **bỏ cột cũ khỏi entity** | ⚠️ về bước 3 được; các dòng mới có `total` null |
| 5 **Contract** | Xóa `total` | | ❌ |

Năm bước nghe nhiều, nhưng mỗi bước là một pull request nhỏ, an toàn, có thể dừng lại ở bất kỳ đâu. Giữa bước 4 và 5 hãy **chờ**, ít nhất một chu kỳ phát hành, để chắc rằng không cần quay lui nữa và không có báo cáo nào còn đọc cột cũ.

Đổi tên chỉ cho đẹp thì hãy tự hỏi: có đáng năm bước không? Thường thì giữ tên cột cũ và đặt tên mới trong entity là xong.

---

## 📚 Phần B: Khóa trên PostgreSQL

### 3. Vì sao câu lệnh "tức thời" lại làm sập hệ thống?

Hầu hết `ALTER TABLE` cần khóa `ACCESS EXCLUSIVE`: chặn cả đọc lẫn ghi. Bản thân lệnh có thể chỉ mất 2 ms. Vấn đề là **hàng đợi khóa**:

```
09:00:00  báo cáo đang chạy SELECT trên orders (sẽ mất 5 phút)
09:00:10  ALTER TABLE orders ADD COLUMN …     → chờ báo cáo xong
09:00:11  mọi SELECT, INSERT mới vào orders   → xếp hàng SAU ALTER, cũng phải chờ
09:00:40  hết connection pool, cả trang web ngừng
```

Vì vậy **mọi migration phải bắt đầu bằng**:

```sql
SET lock_timeout = '3s';          -- không lấy được khóa trong 3 giây thì bỏ cuộc, đừng chặn người khác
SET statement_timeout = '15min';  -- giới hạn thời gian chạy của chính câu lệnh
```

Hết 3 giây thì migration thất bại, pipeline đỏ, khách không hề hay biết. Chạy lại sau vài phút là được. Đây là dòng lệnh rẻ nhất và đáng giá nhất của cả bài.

### 4. Câu lệnh nguy hiểm và cách thay

| Muốn | Viết thẳng thì | Viết lại |
|---|---|---|
| Tạo index | `CREATE INDEX` chặn **ghi** suốt lúc tạo | `CREATE INDEX CONCURRENTLY` |
| Thêm cột có default | An toàn từ PG 11 nếu default là hằng số. `gen_random_uuid()`, `clock_timestamp()` thì viết lại cả bảng | Thêm cột trống, đặt default, rồi backfill |
| Đặt `NOT NULL` | Quét cả bảng khi đang giữ khóa nặng | Thêm `CHECK` dạng `NOT VALID`, `VALIDATE`, rồi `SET NOT NULL` |
| Thêm khóa ngoại | Quét bảng, khóa cả **hai** bảng | `ADD ... NOT VALID`, rồi `VALIDATE` |
| Đổi kiểu cột | Thường viết lại cả bảng | Cột mới, expand–contract |
| Sửa dữ liệu hàng loạt | Một transaction khổng lồ | Theo lô |

```sql
-- NOT NULL không gián đoạn
ALTER TABLE orders ADD CONSTRAINT orders_total_vnd_nn CHECK (total_vnd IS NOT NULL) NOT VALID;  -- tức thời
ALTER TABLE orders VALIDATE CONSTRAINT orders_total_vnd_nn;   -- quét, nhưng vẫn cho đọc và ghi
ALTER TABLE orders ALTER COLUMN total_vnd SET NOT NULL;       -- thấy CHECK đã kiểm chứng, không quét lại
ALTER TABLE orders DROP CONSTRAINT orders_total_vnd_nn;
```

Hai lệnh đầu phải nằm ở **hai transaction khác nhau**, tức hai file migration. Gộp chung thì khóa nặng của lệnh đầu được giữ suốt lúc quét của lệnh sau, và mọi công sức thành vô ích.

**Index `CONCURRENTLY`** có ba điều cần nhớ:
- **Không chạy được trong transaction**, mà công cụ migration mặc định bọc mỗi file trong một transaction.
- Thất bại giữa chừng thì để lại một index **`INVALID`**: không dùng được cho truy vấn, nhưng vẫn làm chậm mọi lần ghi.
- `IF NOT EXISTS` thấy index hỏng đó là **bỏ qua**, và báo thành công. Hãy xóa trước rồi tạo:

```sql
DROP INDEX CONCURRENTLY IF EXISTS ix_orders_customer_created;
CREATE INDEX CONCURRENTLY ix_orders_customer_created ON orders (customer_id, created_at);
```

```sql
-- kiểm tra sau khi chạy: phải không trả về dòng nào
SELECT indexrelid::regclass FROM pg_index WHERE NOT indisvalid;
```

### 5. Backfill

`UPDATE orders SET total_vnd = total` trên 40 triệu dòng là một transaction dài hàng chục phút: giữ khóa mọi dòng đã sửa, sinh lượng WAL khổng lồ, làm replica tụt lại, và chặn vacuum dọn dẹp. Chia thành lô, commit từng lô:

```sql
DO $$
DECLARE
    last_id bigint := 0;
    next_id bigint;
BEGIN
    LOOP
        SELECT max(id) INTO next_id
        FROM (SELECT id FROM orders WHERE id > last_id ORDER BY id LIMIT 5000) batch;
        EXIT WHEN next_id IS NULL;

        UPDATE orders SET total_vnd = total
        WHERE id > last_id AND id <= next_id AND total_vnd IS NULL;   -- chạy lại từ đầu cũng an toàn
        COMMIT;                                                       -- nhả khóa sau mỗi lô

        last_id := next_id;
        PERFORM pg_sleep(0.05);                                       -- nhường cho traffic thật
    END LOOP;
END $$;
```

(`COMMIT` trong khối `DO` chỉ dùng được khi khối này **không** nằm trong một transaction.)

Backfill **không nên** nằm trong migration: nó chạy lâu, cần theo dõi, có thể phải dừng và chạy tiếp. Hãy làm nó thành một job riêng, và để migration ở bước sau **kiểm tra** rằng nó đã xong.

---

## 📚 Phần C: Migration trong pipeline

### 6. Chạy ở đâu?

| | Lúc ứng dụng khởi động | Bước riêng trước khi deploy |
|---|---|---|
| Cách làm | Spring Boot tự chạy Flyway; `Database.Migrate()` | Kubernetes Job, bước trong pipeline |
| Ưu | Không cần cấu hình gì | Thấy rõ kết quả; hỏng thì **chưa pod mới nào được tạo** |
| Nhược | Migration dài làm probe thất bại, pod bị giết **giữa chừng**; tài khoản của ứng dụng cần quyền sửa schema | Thêm một bước phải bảo trì |
| Hợp với | Dev, test, ứng dụng nhỏ | Production |

Nhiều pod cùng khởi động không phải vấn đề chính, vì Flyway và EF Core (từ bản 9) tự khóa để chỉ một tiến trình chạy. Vấn đề là **quyền** và **thời gian**.

Tách tài khoản:

| Tài khoản | Quyền |
|---|---|
| `order_migrator` | Sở hữu schema, chạy DDL. Chỉ job migration biết mật khẩu |
| `order_app` | `SELECT`, `INSERT`, `UPDATE`, `DELETE`. Lỗ hổng SQL injection không `DROP` được bảng nào |

### 7. Flyway và EF Core

**Flyway**

```
db/migration/
├── V20261222_0900__add_orders_total_vnd.sql
├── V20261222_0910__index_orders_customer_created.sql
└── V20261222_0910__index_orders_customer_created.sql.conf      ← executeInTransaction=false
```

- Đánh số theo **thời gian** thay vì `V42`, để hai nhánh không chọn trùng số.
- **Không bao giờ sửa file đã merge.** Flyway lưu checksum và sẽ từ chối chạy. Viết file mới.
- `CREATE INDEX CONCURRENTLY` với Flyway trên PostgreSQL có thể **treo**: nó chờ mọi transaction khác kết thúc, gồm cả transaction mà Flyway giữ để khóa bảng lịch sử. Đặt `flyway.postgresql.transactional.lock=false`.

**EF Core**

```bash
dotnet ef migrations bundle --project src/Inventory --configuration Release \
  --self-contained -r linux-x64 -o efbundle
./efbundle --connection "$MIGRATOR_CONNECTION"
```

Bundle là một file thực thi, không cần SDK hay mã nguồn lúc chạy, và được build **cùng lúc** với image. Index không khóa bảng thì khai báo ngay trong model:

```csharp
modelBuilder.Entity<Stock>()
    .HasIndex(s => new { s.WarehouseId, s.BookId })
    .IsCreatedConcurrently();                    // Npgsql: CREATE INDEX CONCURRENTLY, ngoài transaction
```

Luôn **đọc SQL sinh ra** (`dotnet ef migrations script`). Công cụ không phân biệt được đổi tên với xóa rồi thêm: khi nó đoán sai, bạn mất cả cột dữ liệu.

### 8. Vì sao không quay lui schema?

- `DROP COLUMN` không lấy lại được dữ liệu. Script "down" tạo lại cột, trống rỗng.
- Dữ liệu ghi sau khi nâng cấp có thể không vừa với schema cũ.
- Script "down" gần như không bao giờ được test, và lần đầu chạy nó là giữa một sự cố.

Thay vào đó: **đi tới**. Code quay lui được vì schema tương thích (mục 1). Schema có lỗi thì viết migration mới để sửa. Bước phá hủy duy nhất là contract, và nó được làm riêng, muộn, khi không còn ai cần.

Trước bước contract trên dữ liệu quan trọng, hãy có bản sao lưu **đã thử khôi phục**, hoặc đổi tên cột thành `total_deprecated_20270101` và chờ một tháng rồi mới xóa. Đổi tên thì đổi lại được.

---

## 💻 Kiểm tra trước khi merge

### Quy tắc về file

```bash
#!/usr/bin/env bash
# scripts/check-migrations.sh [nhánh gốc] [thư mục]
set -euo pipefail
base="${1:-origin/main}"; dir="${2:-services/order/src/main/resources/db/migration}"
fail=0
err() { echo "::error file=$1::$2"; fail=1; }

# 1. File đã có trên nhánh gốc thì không được sửa, đổi tên hay xóa
while IFS=$'\t' read -r status path _; do
  [ -n "$path" ] && err "$path" "Migration đã merge thì không được đổi (${status:0:1}). Viết migration mới"
done < <(git diff --name-status --diff-filter=MDR "$base...HEAD" -- "$dir")

# 2. File mới phải có phiên bản LỚN HƠN mọi file trên nhánh gốc
version() { basename "$1" | sed -E 's/^V([0-9_]+)__.*/\1/; s/_//g'; }
latest=$(git ls-tree -r --name-only "$base" -- "$dir" | { grep -E '/V[0-9_]+__.*\.sql$' || true; } \
         | while read -r f; do version "$f"; done | sort -n | tail -1)
while read -r path; do
  [ -n "$path" ] || continue
  if [[ ! "$(basename "$path")" =~ ^V[0-9]{8}_[0-9]{4}__[a-z0-9_]+\.sql$ ]]; then
    err "$path" "Tên phải có dạng VYYYYMMDD_HHMM__mo_ta.sql"; continue
  fi
  [ "$(version "$path")" -gt "${latest:-0}" ] || err "$path" "Phiên bản không lớn hơn bản mới nhất ($latest). Đổi thời gian trong tên file"

  # 3. Thao tác phá hủy phải được đánh dấu có chủ đích
  if grep -qiE '\b(drop[[:space:]]+(table|column)|rename[[:space:]]+(to|column)|truncate)\b' "$path" \
     && ! grep -q '^-- contract:' "$path"; then
    err "$path" "Có thao tác phá hủy. Thêm dòng '-- contract: <vì sao không còn ai dùng>'"
  fi
done < <(git diff --name-only --diff-filter=A "$base...HEAD" -- "$dir" | grep '\.sql$' || true)

exit "$fail"
```

Quy tắc 2 chặn một lỗi âm thầm: nhánh A merge `0910`, nhánh B viết từ trước mang số `0900` merge sau. Production đã qua `0910`, nên Flyway mặc định sẽ báo lỗi khi kiểm tra, đúng vào lúc deploy.

### Workflow

```yaml
# .github/workflows/migrations.yml
name: migrations
on:
  pull_request:
permissions:
  contents: read
defaults:
  run: { shell: bash }
jobs:
  check:
    runs-on: ubuntu-24.04
    timeout-minutes: 10
    services:
      postgres:
        image: postgres:17                       # đúng phiên bản production
        env: { POSTGRES_PASSWORD: test, POSTGRES_DB: orders }
        ports: ['5432:5432']
        options: >-
          --health-cmd "pg_isready -U postgres"
          --health-interval 5s --health-timeout 3s --health-retries 10
    env:
      DIR: services/order/src/main/resources/db/migration
      FLYWAY: >-
        docker run --rm --network host -v ${{ github.workspace }}:/w flyway/flyway:12
        -url=jdbc:postgresql://localhost:5432/orders -user=postgres -password=test
    steps:
      - uses: actions/checkout@v7
        with: { fetch-depth: 0, persist-credentials: false }

      - run: bash scripts/check-migrations.sh origin/main "$DIR"

      - name: Lint câu lệnh khóa bảng
        run: |
          mapfile -t files < <(git diff --name-only --diff-filter=A origin/main...HEAD -- "$DIR" | grep '\.sql$' || true)
          [ "${#files[@]}" -eq 0 ] || pipx run --spec squawk-cli squawk "${files[@]}"

      - name: Nâng cấp từ schema của main, có dữ liệu
        run: |
          git worktree add main-tree origin/main
          $FLYWAY -locations="filesystem:/w/main-tree/$DIR" migrate
          PGPASSWORD=test psql -h localhost -U postgres -d orders -v ON_ERROR_STOP=1 -f scripts/seed-orders.sql
          $FLYWAY -locations="filesystem:/w/$DIR" migrate
          $FLYWAY -locations="filesystem:/w/$DIR" validate

      - name: Code CŨ chạy được với schema MỚI?
        working-directory: main-tree/services/order
        env: { TEST_DATABASE_URL: 'jdbc:postgresql://localhost:5432/orders' }
        run: ./mvnw -B -ntp verify -DskipUTs -Dgroups=schema-compat
```

Bước cuối là bước đắt giá: lấy code của `main`, trỏ vào database **đã nâng cấp**, và chạy một nhóm test đọc ghi cơ bản. Đổi tên cột sẽ đỏ ngay ở đây, thay vì ở production. Các test nhóm `schema-compat` đọc địa chỉ database từ biến môi trường và tắt Flyway của ứng dụng.

[Squawk](https://squawkhq.com/) bắt được phần lớn bảng ở mục 4: index không `CONCURRENTLY`, đổi tên cột, `NOT NULL`, thiếu `lock_timeout`. Cấu hình ở gốc repo:

```toml
# .squawk.toml
pg_version = "17.0"
assume_in_transaction = true          # Flyway bọc mỗi file trong một transaction
excluded_rules = [
  "prefer-robust-stmts",              # khuyên IF NOT EXISTS khi tạo index: đúng cái bẫy ở mục 4
  "ban-drop-constraint",              # bước cuối của mẫu NOT NULL cần nó
]
```

Nếu để mặc định, linter sẽ yêu cầu bạn viết `CREATE INDEX CONCURRENTLY IF NOT EXISTS`. Công cụ nào cũng cần được đọc lời khuyên trước khi làm theo.

File dùng `CONCURRENTLY` chạy ngoài transaction, nên khai báo ngoại lệ ở dòng đầu file: `-- squawk-ignore-file ban-concurrent-index-creation-in-transaction`. Dòng này nhắc người review kiểm tra luôn file `.sql.conf` đi kèm.

Với EF Core, kiểm tra thêm rằng không ai sửa model mà quên tạo migration:

```bash
dotnet ef migrations has-pending-model-changes --project src/Inventory
```

### Chạy trong lúc deploy

Thêm một bước vào `deploy.yml` ở [bài 9](09-environments-deployment.md), **trước** `kubectl apply`:

```yaml
      - name: Migration
        env: { SHA: '${{ github.sha }}' }
        run: |
          job="order-migrate-${SHA::8}"
          kubectl -n "$ENVIRONMENT" delete job "$job" --ignore-not-found
          sed -e "s|__JOB__|$job|" -e "s|__IMAGE__|$IMAGE|" deploy/migrate-job.yaml \
            | kubectl -n "$ENVIRONMENT" apply -f -
          for _ in $(seq 1 180); do                          # tối đa 15 phút
            read -r ok bad < <(kubectl -n "$ENVIRONMENT" get job "$job" \
              -o jsonpath='{.status.succeeded} {.status.failed}{"\n"}' | awk '{print ($1+0), ($2+0)}')
            [ "$ok" -ge 1 ] && { kubectl -n "$ENVIRONMENT" logs "job/$job"; exit 0; }
            [ "$bad" -ge 1 ] && break
            sleep 5
          done
          kubectl -n "$ENVIRONMENT" logs "job/$job" || true
          echo "::error::Migration không hoàn tất. Chưa có pod mới nào được deploy"; exit 1
```

```yaml
# deploy/migrate-job.yaml
apiVersion: batch/v1
kind: Job
metadata: { name: __JOB__ }
spec:
  backoffLimit: 0                       # không tự chạy lại: người phải xem đã dừng ở đâu
  activeDeadlineSeconds: 900
  ttlSecondsAfterFinished: 604800
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: migrate
          image: __IMAGE__              # CÙNG image với ứng dụng: migration và code không lệch nhau
          args: ["--migrate-only"]
          envFrom: [{ secretRef: { name: order-migrator } }]      # tài khoản có quyền DDL
```

`--migrate-only` là một nhánh nhỏ trong ứng dụng: chạy Flyway rồi thoát. Bản .NET thì đóng gói `efbundle` vào image và gọi nó. Ứng dụng chạy bình thường với `spring.flyway.enabled=false`.

---

## 🛒 Áp dụng vào bookstore

Hai file migration trong Bối cảnh, viết lại:

| Trước | Sau |
|---|---|
| `CREATE INDEX ...` khóa ghi 6 phút | `CONCURRENTLY`, ngoài transaction. Mất 11 phút, không ai nhận ra |
| `RENAME COLUMN total TO total_vnd` | Năm bước, trải trên ba tuần |
| Quay lui làm tệ hơn | Mọi bước đều quay lui code được, trừ bước cuối |

(Số liệu minh họa.)

**Quy ước của team:**
1. Mỗi migration bắt đầu bằng `lock_timeout` (squawk kiểm tra). Đặt thêm mặc định cho tài khoản làm lưới an toàn: `ALTER ROLE order_migrator SET lock_timeout = '3s'`.
2. Pull request có migration được một người quen PostgreSQL duyệt (CODEOWNERS, [bài 2](02-git-pull-request.md)).
3. Contract là pull request riêng, có dòng `-- contract:` giải thích, và đi sau ít nhất một tuần.
4. Migration nào đụng tới bảng trên 1 triệu dòng thì ghi thời gian chạy thử trên **bản sao có kích thước thật** vào mô tả.
5. Trước mùa sale hai tuần: chỉ expand, không contract, không backfill lớn.

Quy ước 4 tồn tại vì một lý do đơn giản: staging có 2.000 dòng nên mọi thứ ở đó đều "tức thời".

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Đổi tên, bỏ cột cùng lúc với đổi code | Lỗi trong lúc rolling, không quay lui được | Expand–contract |
| Không đặt `lock_timeout` | Hàng đợi khóa làm sập cả trang | Đặt ở cấp tài khoản |
| `CREATE INDEX` thường trên bảng lớn | Chặn ghi | `CONCURRENTLY` |
| `CONCURRENTLY IF NOT EXISTS` | Giữ lại index hỏng | Xóa rồi tạo, kiểm tra `indisvalid` |
| `NOT VALID` và `VALIDATE` cùng transaction | Khóa nặng suốt lúc quét | Hai file |
| Backfill trong migration | Transaction khổng lồ, hết giờ | Job riêng, theo lô |
| Migration lúc khởi động trên production | Pod bị giết giữa chừng | Bước riêng, tài khoản riêng |
| Sửa migration đã merge | Checksum lệch, không deploy được | Viết file mới |
| Chỉ test từ database trống | Không thấy lỗi với dữ liệu thật | Nâng cấp từ `main`, có dữ liệu |
| Tin vào script "down" | Mất dữ liệu trong sự cố | Đi tới |

---

## 💼 Câu hỏi phỏng vấn

**1. Đổi tên một cột trên hệ thống đang chạy, không dừng dịch vụ. Bạn làm thế nào?**
<details><summary>Đáp án</summary>

Expand–contract: thêm cột mới cho phép null; deploy code ghi cả hai cột, đọc cột cũ; backfill dữ liệu cũ theo lô; thêm ràng buộc và deploy code đọc cột mới nhưng vẫn ghi cả hai; deploy code chỉ dùng cột mới và bỏ ánh xạ cột cũ; chờ một thời gian rồi xóa cột cũ. Mỗi bước tương thích với bản code liền trước. Nếu chỉ vì tên cho đẹp, cân nhắc đổi ở tầng ánh xạ thay vì trong database.
</details>

**2. Vì sao một `ALTER TABLE` chỉ mất vài mili giây lại có thể làm sập hệ thống?**
<details><summary>Đáp án</summary>

Nó cần khóa ACCESS EXCLUSIVE. Nếu một transaction dài đang giữ khóa trên bảng, ALTER phải chờ, và mọi truy vấn mới vào bảng xếp hàng sau nó, kể cả SELECT. Connection pool cạn và ứng dụng ngừng. Phòng bằng lock_timeout ngắn và thử lại, tránh giờ có truy vấn dài.
</details>

**3. Nên chạy migration lúc ứng dụng khởi động hay thành bước riêng?**
<details><summary>Đáp án</summary>

Lúc khởi động tiện cho dev và ứng dụng nhỏ. Production nên có bước riêng trước khi deploy: thất bại thì chưa có pod mới, không bị probe giết giữa chừng, thấy rõ log, và tách được tài khoản có quyền DDL khỏi tài khoản của ứng dụng. Dùng cùng image với ứng dụng để migration và code khớp nhau.
</details>

**4. Có nên viết migration "down" để quay lui?**
<details><summary>Đáp án</summary>

Trên production thường không: thao tác xóa không khôi phục được dữ liệu, dữ liệu mới có thể không hợp với schema cũ, và script ít khi được test. Thay vào đó giữ schema tương thích ngược để quay lui code mà không đụng tới database, và sửa lỗi schema bằng migration mới. Migration down có ích ở máy lập trình viên.
</details>

**5. Bạn kiểm tra migration trong CI thế nào?**
<details><summary>Đáp án</summary>

Cấm sửa file đã merge, kiểm tra thứ tự phiên bản; lint các câu lệnh khóa bảng và phá hủy; chạy nâng cấp từ schema của nhánh chính có dữ liệu mẫu, đúng phiên bản PostgreSQL; chạy test của code cũ trên schema mới để xác nhận tương thích; và với ORM thì kiểm tra model không có thay đổi chưa tạo migration. Bảng lớn cần đo thời gian trên bản sao có kích thước thật.
</details>

**6. Thêm cột `NOT NULL` vào bảng 100 triệu dòng thế nào?**
<details><summary>Đáp án</summary>

Nếu có giá trị mặc định hằng số thì PostgreSQL từ bản 11 thêm được ngay mà không viết lại bảng. Nếu giá trị phải tính: thêm cột cho phép null, cho code ghi giá trị cho dòng mới, backfill theo lô, thêm CHECK IS NOT NULL dạng NOT VALID, VALIDATE trong transaction khác, rồi SET NOT NULL và bỏ CHECK. Tất cả kèm lock_timeout.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Mở hai phiên `psql`. Phiên một: `BEGIN; SELECT * FROM orders LIMIT 1;` và để đó. Phiên hai: `ALTER TABLE`. Mở phiên ba chạy `SELECT` và xem nó bị treo. Lặp lại với `lock_timeout`.
2. Tạo bảng 5 triệu dòng; so thời gian ghi trong lúc `CREATE INDEX` và trong lúc `CREATE INDEX CONCURRENTLY`.

**Trung bình**
3. Tạo index `UNIQUE CONCURRENTLY` trên cột có dữ liệu trùng để nó thất bại. Tìm index hỏng, chạy lại với `IF NOT EXISTS`, và giải thích vì sao đó là cái bẫy.
4. Viết đủ năm bước expand–contract cho việc đổi kiểu `orders.id` từ `integer` sang `bigint`. Bước nào khó nhất?

**Nâng cao**
5. Dựng workflow `migrations.yml` cho một service, gồm bước chạy code cũ trên schema mới. Mở pull request đổi tên cột và xác nhận nó bị chặn.
6. Chạy backfill ở mục 5 trên bảng 20 triệu dòng trong khi có tải ghi. Đo độ trễ của các thao tác ghi với lô 1.000, 5.000 và 50.000 dòng, có và không có `pg_sleep`.

---

## 🔗 Tài liệu tham khảo

- Martin Fowler, Pramod Sadalage: [Evolutionary Database Design](https://martinfowler.com/articles/evodb.html) · [Parallel Change](https://martinfowler.com/bliki/ParallelChange.html)
- PostgreSQL: [ALTER TABLE](https://www.postgresql.org/docs/current/sql-altertable.html) · [CREATE INDEX: Building indexes concurrently](https://www.postgresql.org/docs/current/sql-createindex.html#SQL-CREATEINDEX-CONCURRENTLY) · [Explicit locking](https://www.postgresql.org/docs/current/explicit-locking.html)
- [Squawk: linter cho migration PostgreSQL](https://squawkhq.com/docs/) · [Flyway documentation](https://documentation.red-gate.com/flyway) · [EF Core: Applying migrations](https://learn.microsoft.com/ef/core/managing-schemas/migrations/applying)
- Scott Ambler, Pramod Sadalage: *Refactoring Databases* (Addison-Wesley, 2006)
- Liên quan trong repo: [Index bài 10: Chi phí & bảo trì](../05-database-index/10-index-maintenance.md) · [Kafka bài 9: Schema](../10-kafka/09-schema-event-design.md)
