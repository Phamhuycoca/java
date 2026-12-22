# Bài 2: Git & quy trình pull request ⭐

> Chuyên đề: CI/CD · [← Bài trước](01-ci-cd-fundamentals.md) · [Roadmap](ROADMAP.md) · [Bài sau →](03-github-actions-core.md)

> **Bối cảnh:** Nhánh `feature/new-checkout` của bookstore sống 24 ngày. Lúc mở pull request, nó sửa 87 file, 4.200 dòng. Người review lướt mười phút, viết "LGTM", rồi bấm Approve. Cùng ngày, hai pull request nhỏ khác được gộp: một cái đổi tên `getTotal()` thành `getTotalVnd()`, cái kia thêm một chỗ gọi `getTotal()`. Cả hai đều **xanh** trên CI, Git không báo xung đột nào, vậy mà `main` không biên dịch được. Không ai để ý cho tới sáng hôm sau, khi cả team không phát hành được. Pipeline của bookstore không sai: nó chỉ kiểm tra những thứ được đưa vào, vào lúc được đưa vào. Bài này nói về phần nằm **trước** pipeline: chia nhỏ thay đổi, gộp thường xuyên, và giữ `main` luôn dùng được.

## 🎯 Mục tiêu

- So sánh **trunk-based development**, **GitHub Flow** và **GitFlow**; chọn được mô hình cho team mình.
- Gộp code **chưa hoàn thiện** vào `main` một cách an toàn.
- Viết **pull request nhỏ**, dễ review.
- Cấu hình **bảo vệ nhánh**: check bắt buộc, review, CODEOWNERS.
- Hiểu **xung đột ngữ nghĩa** và **merge queue**.
- Dùng **Conventional Commits**, chọn kiểu merge, revert và hotfix đúng cách.

## 🧰 Chuẩn bị

- Git: branch, merge, rebase, cherry-pick. Một repo GitHub bạn có quyền quản trị, và `gh` CLI.
- Workflow `ci.yml` ở [bài 1](01-ci-cd-fundamentals.md).

---

## 📚 Lý thuyết

### 1. Ba mô hình nhánh

```
Trunk-based       main ─●─●─●─●─●─●─●─●─▶        nhánh sống vài giờ tới 1–2 ngày
                         \_/ \_/   \_/

GitHub Flow       main ─●───────●───────●─▶      giống trên, nhánh có thể dài hơn; merge là phát hành được
                         \_____/ \_____/

GitFlow           main    ─●─────────────●─▶     chỉ chứa bản đã phát hành
                  release   \        /●─●/
                  develop ─●─●─●─●─●─●─●─●─▶     nơi tích hợp
                  feature     \_______/          sống nhiều ngày tới nhiều tuần
```

| | Trunk-based / GitHub Flow | GitFlow |
|---|---|---|
| Nhánh dài hạn | Một: `main` | `main` và `develop`, thêm `release/*`, `hotfix/*` |
| Hợp với | Web, service, nơi chỉ có **một phiên bản** đang chạy | Phần mềm phải **bảo trì nhiều phiên bản** cùng lúc: thư viện, ứng dụng cài tại chỗ |
| Tích hợp | Liên tục | Dồn lại |
| Cần có | Test tốt, feature flag | Kỷ luật merge ngược hotfix |

Với backend service như bookstore, chọn trunk-based. Tác giả của GitFlow về sau cũng ghi chú rằng nên dùng luồng đơn giản hơn cho phần mềm phát hành liên tục.

**Nhánh theo môi trường** (`dev`, `staging`, `production`) là một cái bẫy riêng: mỗi lần merge giữa chúng tạo ra một commit chưa từng được test, và build lại cho từng nhánh vi phạm nguyên tắc ở [bài 1](01-ci-cd-fundamentals.md). Môi trường nên được phân biệt bằng **cấu hình** ([bài 9](09-environments-deployment.md)), không bằng nhánh code.

### 2. Gộp code chưa xong vào `main`

Phản đối quen thuộc: "tính năng của tôi mất ba tuần, sao gộp mỗi ngày được?". Vì **gộp** không đồng nghĩa với **bật cho người dùng**:

| Kỹ thuật | Cách làm | Dùng khi |
|---|---|---|
| **Đi từ trong ra** | Schema → repository → service → API → giao diện. Chưa có ai gọi thì code nằm yên | Tính năng mới |
| **Feature flag** | Code mới sau một điều kiện, mặc định tắt | Thay đổi hành vi có sẵn ([bài 11](11-deployment-strategies.md)) |
| **Branch by abstraction** | Đưa interface vào giữa, viết bản cài đặt thứ hai bên cạnh bản cũ, chuyển dần, xóa bản cũ | Thay thư viện, thay cổng thanh toán |
| **Expand–contract** | Thêm cái mới, chuyển người dùng sang, rồi bỏ cái cũ | Đổi schema, đổi API ([bài 10](10-database-migrations.md)) |

`feature/new-checkout` chia lại thành 9 pull request, từ "thêm cột `shipping_fee` cho phép null" tới "bật flag cho 5% khách". Mỗi cái được review thật.

### 3. Pull request nhỏ

Kích thước quyết định chất lượng review: 80 dòng thì người ta đọc, 4.200 dòng thì người ta tin. Mốc thực dụng là **dưới khoảng 300 dòng** thay đổi, không tính file sinh tự động và lock file.

Một pull request tốt:
- Làm **một việc**. Đổi tên hàng loạt và sửa logic là hai pull request, vì gộp lại thì thay đổi logic chìm mất.
- Mô tả nói **vì sao**, không kể lại diff.
- Tác giả **tự đọc lại diff** trước khi mời người khác.
- Có cách kiểm chứng: test, ảnh chụp, câu lệnh.

```markdown
<!-- .github/pull_request_template.md -->
## Vì sao
<!-- Vấn đề, link issue -->

## Thay đổi chính

## Rủi ro và cách quay lui
- [ ] Có thay đổi database (tương thích ngược? xem quy ước migration)
- [ ] Có thay đổi API / event contract
- [ ] Nằm sau feature flag: `...`

## Đã kiểm tra thế nào
```

Phân công giữa máy và người: máy lo format, lint, test, độ phủ. Người đọc xem **thiết kế, tên gọi, trường hợp biên, thứ test chưa kiểm tra**. Nếu review của team toàn là chuyện khoảng trắng, hãy tự động hóa phần đó ([bài 6](06-quality-gates.md)).

Review chậm cũng giết CI: pull request chờ hai ngày thì nhánh lại sống lâu. Thỏa thuận một mốc, ví dụ phản hồi đầu tiên trong nửa ngày làm việc.

### 4. Bảo vệ `main`

| Quy tắc | Chặn được |
|---|---|
| Phải qua pull request, ≥ 1 người duyệt | Push thẳng |
| **Check bắt buộc** phải xanh | Gộp khi CI đỏ hoặc chưa chạy xong |
| Hủy duyệt khi có commit mới | Duyệt xong rồi mới thêm code |
| Phải giải quyết mọi thảo luận | Bỏ quên góp ý |
| Cấm force push, cấm xóa nhánh | Mất lịch sử |
| Áp dụng **cả với quản trị viên** | "Lần này gấp, bỏ qua nhé" |

GitHub có hai cơ chế: **branch protection rule** (cũ) và **ruleset** (mới, xếp chồng được, áp cho nhiều repo trong tổ chức). Nên dùng ruleset cho dự án mới.

**CODEOWNERS** tự mời đúng người duyệt theo đường dẫn:

```
# .github/CODEOWNERS: quy tắc khớp SAU CÙNG thắng
*                              @bookstore/backend
/services/payment/             @bookstore/payment
**/db/migration/               @bookstore/dba @bookstore/backend
/.github/                      @bookstore/platform
/deploy/production/            @bookstore/platform
```

Dòng `/.github/` rất quan trọng: ai sửa được workflow là sửa được mọi hàng rào còn lại. Đặt chủ sở hữu cho cả chính file CODEOWNERS.

### 5. Bẫy của check bắt buộc

**Bẫy 1: workflow bị bỏ qua thì check treo mãi.** Dùng `paths:` để không chạy CI khi chỉ sửa tài liệu; workflow không chạy nên check bắt buộc đứng ở "Expected — Waiting for status", pull request không bao giờ gộp được.

**Bẫy 2: job bị `if` bỏ qua lại được tính là đạt.** Một job bắt buộc phụ thuộc job khác; job kia đỏ, job này bị bỏ qua, và trạng thái "skipped" không chặn merge.

Cách xử lý cả hai: luôn cho workflow chạy, lọc ở mức job, và chỉ bắt buộc **một** job tổng kết:

```yaml
jobs:
  changes: { ... }                     # xác định phần nào thay đổi (bài 14)
  backend: { needs: changes, ... }
  frontend: { needs: changes, ... }

  ci-ok:                               # check bắt buộc DUY NHẤT
    if: always()                       # chạy cả khi job trước đỏ
    needs: [changes, backend, frontend]
    runs-on: ubuntu-latest
    timeout-minutes: 5
    steps:
      - name: Mọi job phải đạt hoặc được bỏ qua có chủ đích
        env:
          RESULTS: ${{ join(needs.*.result, ' ') }}
        run: |
          echo "$RESULTS"
          for r in $RESULTS; do
            case "$r" in success|skipped) ;; *) exit 1 ;; esac
          done
```

`changes` phải nằm trong `needs`: nếu nó hỏng, các job sau đều `skipped`, và chỉ kết quả `failure` của nó mới làm `ci-ok` đỏ. Lợi ích nữa: thêm, bớt job không phải sửa cài đặt của repo.

### 6. Xung đột ngữ nghĩa và merge queue

```
main:   A
        ├─ PR 1: đổi getTotal → getTotalVnd     (test trên A + PR 1: xanh)
        └─ PR 2: thêm lời gọi getTotal()        (test trên A + PR 2: xanh)

gộp cả hai:  A + PR 1 + PR 2  → không biên dịch được, dù Git không báo xung đột
```

| Cách | Hoạt động | Cái giá |
|---|---|---|
| Không làm gì, dựa vào CI trên `main` | Phát hiện **sau** khi đã hỏng | Hợp với team nhỏ, ít merge; phải sửa ngay khi đỏ |
| "Require branches to be up to date" | Phải cập nhật nhánh theo `main` mới được gộp | Nhiều người merge thì thành cuộc đua: cập nhật, chờ CI, lại có người chen trước |
| **Merge queue** | Xếp hàng, test **đúng kết quả sẽ có** sau khi gộp, đỏ thì loại khỏi hàng | Cần cấu hình; chỉ có trên một số loại repo |

Merge queue tạo nhánh tạm và phát event `merge_group`. **Workflow phải khai báo event này**, nếu không check không bao giờ chạy và hàng đợi đứng yên:

```yaml
on:
  pull_request:
  merge_group:                         # bắt buộc khi dùng merge queue
  push:
    branches: [main]
```

> Merge queue của GitHub dành cho repo thuộc **tổ chức**: repo công khai, hoặc repo riêng tư ở gói Enterprise Cloud. Kiểm tra gói của bạn. GitLab có tính năng tương đương tên là *merge trains* ([bài 13](13-gitlab-jenkins.md)).

### 7. Conventional Commits

```
<loại>[(phạm vi)][!]: <mô tả>

feat(checkout): hiển thị phí giao hàng trước khi thanh toán
fix(inventory): không giữ kho hai lần khi sự kiện bị lặp
feat(api)!: bỏ trường totalAmount khỏi /orders        ← ! = thay đổi phá vỡ
```

| Loại | Phiên bản tăng ([bài 7](07-artifacts-versioning-release.md)) |
|---|---|
| `fix` | patch: 1.4.2 → 1.4.3 |
| `feat` | minor: 1.4.2 → 1.5.0 |
| có `!` hoặc `BREAKING CHANGE:` ở cuối | major: 1.4.2 → 2.0.0 |
| `docs`, `test`, `refactor`, `chore`, `ci`, `build`, `perf`... | Tùy cấu hình công cụ |

Lợi ích chính là **máy đọc được**: tự sinh changelog và số phiên bản. Nếu bạn không dùng hai thứ đó thì đừng ép cả team theo cú pháp; một câu mô tả rõ ràng quan trọng hơn.

### 8. Gộp kiểu nào?

| Kiểu | Lịch sử `main` | Nhận xét |
|---|---|---|
| **Squash** | Một pull request = một commit | Dễ đọc, revert một phát là xong. Mất các commit nhỏ. Mặc định hợp lý khi pull request nhỏ |
| Merge commit | Giữ mọi commit và nhánh | Đủ chi tiết, khó đọc hơn; revert cần `-m 1` |
| Rebase | Mọi commit nối thẳng | Mỗi commit phải tự biên dịch được, ít team giữ được điều này |

Dùng squash thì **tiêu đề pull request** trở thành commit trên `main`, nên chỉ cần kiểm tra tiêu đề, không cần kiểm tra từng commit.

> ⚠️ Với squash, đừng tiếp tục làm việc trên nhánh đã gộp. Git không nhận ra các commit cũ đã nằm trong `main` và bạn sẽ gặp lại chính xung đột của mình. Tạo nhánh mới từ `main`.

### 9. Khi `main` hỏng

**Revert trước, tìm hiểu sau.** Revert mất hai phút và trả lại `main` cho mọi người; sửa tiến tới có vẻ nhanh nhưng thường thành ba lần sửa. Ngoại lệ là khi thay đổi đã đi kèm migration ([bài 10](10-database-migrations.md)).

**Hotfix** trong trunk-based: sửa trên `main` trước, qua đúng pipeline đó, rồi phát hành. Nếu `main` đang có thứ chưa muốn phát hành:

```bash
git switch -c release/1.9 v1.9.0          # nhánh từ đúng bản đang chạy
git cherry-pick -x <sha đã nằm trên main>  # -x ghi lại nguồn gốc trong commit
```

Sửa trên nhánh release rồi quên đưa về `main` là cách kinh điển để một lỗi **sống lại** ở phiên bản sau. Đi từ `main` ra thì không thể quên.

---

## 💻 Cấu hình

### Ruleset bằng `gh`

```bash
cat > ruleset.json <<'EOF'
{
  "name": "protect-main",
  "target": "branch",
  "enforcement": "active",
  "conditions": { "ref_name": { "include": ["~DEFAULT_BRANCH"], "exclude": [] } },
  "rules": [
    { "type": "deletion" },
    { "type": "non_fast_forward" },
    { "type": "pull_request", "parameters": {
        "required_approving_review_count": 1,
        "dismiss_stale_reviews_on_push": true,
        "require_code_owner_review": true,
        "require_last_push_approval": true,
        "required_review_thread_resolution": true } },
    { "type": "required_status_checks", "parameters": {
        "strict_required_status_checks_policy": false,
        "required_status_checks": [ { "context": "ci-ok" }, { "context": "pr-title" } ] } }
  ]
}
EOF
gh api -X POST "repos/{owner}/{repo}/rulesets" --input ruleset.json
```

Giữ file này trong repo để cấu hình bảo vệ cũng được review. `strict_...: false` nghĩa là không bắt nhánh phải cập nhật theo `main` mới nhất; bật lên nếu bạn chọn cách thứ hai ở mục 6.

### Kiểm tra tiêu đề pull request

```yaml
# .github/workflows/pr-title.yml
name: pr-title
on:
  pull_request:
    types: [opened, edited, reopened, synchronize]
  merge_group:

permissions: {}                        # không cần quyền gì

jobs:
  pr-title:
    runs-on: ubuntu-latest
    timeout-minutes: 2
    steps:
      - if: github.event_name == 'pull_request'     # trong merge queue: đã kiểm tra trước đó
        env:
          TITLE: ${{ github.event.pull_request.title }}   # qua biến môi trường, KHÔNG chèn thẳng vào script
        run: |
          pattern='^(feat|fix|perf|refactor|docs|test|build|ci|chore|revert)(\([a-z0-9-]+\))?!?: .+'
          if [[ ! "$TITLE" =~ $pattern ]]; then
            echo "::error::Tiêu đề cần dạng 'feat(checkout): mô tả'. Hiện tại: $TITLE"
            exit 1
          fi
```

> Tiêu đề do người mở pull request tự gõ. Viết `run: echo "${{ github.event.pull_request.title }}"` là cho phép họ chạy lệnh tùy ý trên runner của bạn. [Bài 8](08-pipeline-security.md) nói kỹ về lỗi này.

### Kiểm tra ngay ở máy

Hook giúp phản hồi sớm nhưng **không phải hàng rào**: ai cũng bỏ qua được bằng `--no-verify`. CI mới là nơi quyết định.

```bash
#!/usr/bin/env bash
# .githooks/pre-push   (bật một lần: git config core.hooksPath .githooks; Linux/macOS cần chmod +x)
set -euo pipefail
if [ -f global.json ]; then dotnet format --verify-no-changes; fi
if [ -f mvnw ];        then ./mvnw -q -B spotless:check;       fi
```

Đặt việc nhanh ở đây. Hook mất hai phút thì ai cũng sẽ học được `--no-verify`.

---

## 🛒 Áp dụng vào bookstore

| Trước | Sau |
|---|---|
| Nhánh sống trung bình 11 ngày | Tối đa 2 ngày; quá hạn thì bàn cách chia nhỏ |
| Pull request 600–4.000 dòng | Đa số dưới 300 dòng |
| Merge được khi CI đỏ | Ruleset bắt buộc `ci-ok`, áp dụng cả với quản trị viên |
| `main` hỏng do xung đột ngữ nghĩa | CI chạy lại trên `main`; đỏ thì revert trong 15 phút. Chưa cần merge queue vì mỗi ngày chỉ khoảng 10 lần merge |
| Nhánh `staging`, `production` | Bỏ. Một `main`, một artifact |

**Quy ước một trang của team:**
1. Mỗi pull request một việc, tiêu đề theo Conventional Commits, gộp bằng squash.
2. Tính năng chưa xong thì gộp sau flag. Flag phải có ngày gỡ.
3. Phản hồi review đầu tiên trong nửa ngày.
4. `main` đỏ: người vừa gộp chịu trách nhiệm revert hoặc sửa; ai thấy trước cũng có quyền revert.
5. Thay đổi trong `/.github/`, migration và `/deploy/production/` cần đúng chủ sở hữu duyệt.

Việc khó nhất không phải là cấu hình mà là học cách **chia nhỏ**. Trong tháng đầu, team dành 15 phút mỗi thứ Hai để chia chung các việc lớn thành từng pull request.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Nhánh sống nhiều tuần | Xung đột lớn, review hời hợt | Chia nhỏ, feature flag |
| Mỗi môi trường một nhánh | Build lại, lệch dần giữa các nhánh | Một nhánh, cấu hình theo môi trường |
| Bắt buộc từng job một | Đổi tên job là pull request kẹt | Một job tổng kết `ci-ok` |
| `paths:` trên workflow bắt buộc | Check treo vĩnh viễn | Lọc ở mức job |
| Bật merge queue mà thiếu `merge_group` | Hàng đợi đứng yên | Thêm event |
| Quản trị viên được miễn quy tắc | Hàng rào mở đúng lúc vội nhất | Không miễn; có quy trình khẩn cấp được ghi lại |
| Không có chủ cho `/.github/` | Ai cũng tắt được kiểm tra | CODEOWNERS |
| Sửa lỗi trên nhánh release rồi quên `main` | Lỗi quay lại | Sửa ở `main`, cherry-pick ra |
| Trộn refactor với đổi logic | Người review bỏ sót | Hai pull request |

---

## 💼 Câu hỏi phỏng vấn

**1. So sánh trunk-based development và GitFlow. Bạn chọn gì cho một web service?**
<details><summary>Đáp án</summary>

Trunk-based: một nhánh chính, nhánh con sống tối đa một hai ngày, tính năng dở dang được giấu sau flag. GitFlow: có `develop`, `release`, `hotfix`, nhánh tính năng sống lâu, hợp với phần mềm phải bảo trì nhiều phiên bản. Web service thường chỉ có một phiên bản chạy, nên trunk-based phù hợp hơn: tích hợp sớm, phát hành nhanh. Điều kiện là có test tự động đáng tin.
</details>

**2. Hai pull request đều xanh, gộp xong `main` lại hỏng. Vì sao? Ngăn thế nào?**
<details><summary>Đáp án</summary>

Đó là xung đột ngữ nghĩa: mỗi pull request được test riêng với `main` cũ, còn tổ hợp của chúng chưa được test; Git chỉ phát hiện xung đột theo dòng. Ngăn bằng merge queue (test đúng kết quả sau khi gộp), hoặc bắt nhánh cập nhật theo `main` trước khi gộp. Team ít merge có thể chạy CI trên `main` và revert ngay khi đỏ.
</details>

**3. Làm sao gộp một tính năng ba tuần vào `main` mỗi ngày?**
<details><summary>Đáp án</summary>

Chia thành các bước tự nó an toàn: thêm schema tương thích ngược, thêm code chưa ai gọi, đặt hành vi mới sau feature flag mặc định tắt, dùng branch by abstraction khi thay thế thành phần có sẵn. Tách việc đưa code lên khỏi việc bật cho người dùng. Khi hoàn tất thì bật flag dần và xóa code cũ cùng flag.
</details>

**4. Bạn cấu hình bảo vệ nhánh chính như thế nào?**
<details><summary>Đáp án</summary>

Bắt buộc pull request có ít nhất một người duyệt, hủy duyệt khi có commit mới, check CI bắt buộc phải xanh, giải quyết hết thảo luận, cấm force push và xóa nhánh, áp dụng cả với quản trị viên. Dùng CODEOWNERS cho phần nhạy cảm như workflow, migration, cấu hình production. Gom các job vào một check tổng kết để tránh check treo hoặc bị bỏ qua.
</details>

**5. Khi `main` đỏ, nên revert hay sửa tiếp?**
<details><summary>Đáp án</summary>

Mặc định revert, vì nhanh, chắc chắn và không chặn cả team; sau đó sửa trong nhánh riêng rồi gộp lại. Sửa tiến tới chỉ khi nguyên nhân rõ và cách sửa nhỏ, hoặc khi revert không an toàn, ví dụ migration đã chạy và dữ liệu mới đã được ghi.
</details>

**6. Squash merge có ưu, nhược điểm gì?**
<details><summary>Đáp án</summary>

Ưu: lịch sử gọn, mỗi commit trên `main` ứng với một pull request, revert và bisect dễ, chỉ cần chuẩn hóa tiêu đề pull request. Nhược: mất lịch sử chi tiết, và Git không nhận ra nhánh cũ đã được gộp nên làm tiếp trên nhánh đó dễ gặp xung đột. Pull request càng nhỏ thì nhược điểm càng ít đáng kể.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Tạo ruleset cho một repo thử nghiệm; thử push thẳng, thử gộp khi CI đỏ, thử force push, và ghi lại thông báo của từng trường hợp.
2. Thêm CODEOWNERS và workflow `pr-title`; mở pull request với tiêu đề sai rồi sửa lại.

**Trung bình**
3. Tái hiện xung đột ngữ nghĩa bằng hai pull request như trong Bối cảnh. Xác nhận cả hai xanh và `main` hỏng sau khi gộp.
4. Tái hiện bẫy 2 ở mục 5: đặt job bắt buộc phụ thuộc một job đỏ, xem có gộp được không; sau đó sửa bằng `ci-ok`.

**Nâng cao**
5. Lấy một nhánh lớn đã gộp trong quá khứ của bạn. Viết kế hoạch chia nó thành các pull request dưới 300 dòng, mỗi cái đều có thể phát hành mà không làm hỏng gì.
6. Viết script dùng `gh pr list --state merged --json additions,deletions,createdAt,mergedAt` để vẽ quan hệ giữa kích thước pull request và thời gian từ lúc mở tới lúc gộp trong ba tháng gần nhất.

---

## 🔗 Tài liệu tham khảo

- [Trunk-based development](https://trunkbaseddevelopment.com/) · [Vincent Driessen: A successful Git branching model (có ghi chú năm 2020)](https://nvie.com/posts/a-successful-git-branching-model/)
- Martin Fowler: [Patterns for Managing Source Code Branches](https://martinfowler.com/articles/branching-patterns.html) · [Semantic Conflict](https://martinfowler.com/bliki/SemanticConflict.html) · [Branch By Abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)
- GitHub Docs: [About rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets) · [Managing a merge queue](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue) · [About code owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners)
- [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/) · [Google Engineering Practices: Code review](https://google.github.io/eng-practices/review/)
