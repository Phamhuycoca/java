# Bài 3: GitHub Actions cốt lõi ⭐

> Chuyên đề: CI/CD · [← Bài trước](02-git-pull-request.md) · [Roadmap](ROADMAP.md) · [Bài sau →](04-github-actions-advanced.md)

> **Bối cảnh:** Workflow đầu tiên của bookstore được ghép từ ba bài blog. Nó xanh suốt hai tháng, cho tới khi có người để ý log: `dotnet test` báo 14 test đỏ mà job vẫn xanh. Thủ phạm là một dòng `dotnet test | tee test.log`: shell lấy mã thoát của `tee`, không phải của `dotnet`. Tuần sau, job deploy không tìm thấy file mà job build vừa tạo, "dù cả hai cùng một workflow". Rồi một workflow tự commit số phiên bản mới lên `main`, nhưng commit đó không kích hoạt CI. Không cái nào là lỗi của GitHub: cả ba là hành vi có trong tài liệu, và ai chép YAML mà không hiểu mô hình phía sau thì sẽ gặp. Bài này dựng mô hình đó.

## 🎯 Mục tiêu

- Nắm mô hình **workflow → job → step**, và ranh giới giữa các job.
- Chọn đúng **event** (`pull_request`, `push`, `workflow_dispatch`, `schedule`) và biết mỗi event chạy trên commit nào.
- Dùng **context**, **expression** và điều kiện `if`.
- Chuyển dữ liệu giữa các step (**output, env**) và giữa các job (**output, artifact**).
- Dùng **secrets**, **variables** và **`permissions`** đúng cách.
- Tránh bẫy mã thoát của shell; biết cách **gỡ lỗi** workflow.

## 🧰 Chuẩn bị

- Repo GitHub có script `scripts/ci.sh` ở [bài 1](01-ci-cd-fundamentals.md).
- Nên cài [actionlint](https://github.com/rhysd/actionlint) (kiểm tra file workflow) và `gh` CLI.

---

## 📚 Lý thuyết

### 1. Mô hình

```
event (push, pull_request, ...)
  └─▶ workflow  (.github/workflows/ci.yml)
        ├─ job "test-java"    ── runner A (máy ảo mới tinh)
        │     step 1: uses: actions/checkout     ┐ cùng máy, cùng thư mục,
        │     step 2: run: ./mvnw verify         ┘ chạy lần lượt
        ├─ job "test-dotnet"  ── runner B (máy KHÁC, chạy song song)
        └─ job "image"        ── runner C, needs: [test-java, test-dotnet]
```

| Khái niệm | Nhớ rằng |
|---|---|
| **Workflow** | Một file YAML, gắn với một hoặc nhiều event |
| **Job** | Chạy trên **máy riêng**. Mặc định các job song song; `needs` tạo thứ tự |
| **Step** | `run` (lệnh shell) hoặc `uses` (gọi một action). Các step dùng chung file, nhưng mỗi `run` là **một shell mới** |
| **Runner** | Máy của GitHub (dùng một lần rồi hủy) hoặc máy của bạn ([bài 4](04-github-actions-advanced.md)) |
| **Action** | Gói step viết sẵn: `actions/checkout`, `actions/setup-java`... Đó là **code của người khác chạy trong pipeline của bạn** ([bài 8](08-pipeline-security.md)) |

Hai hệ quả:
- Job sau **không thấy** file của job trước. Phải chuyển qua artifact (mục 6).
- `cd services/order` hay `export X=1` ở step này không còn hiệu lực ở step sau. Dùng `working-directory` và `$GITHUB_ENV`.

Runner rỗng: **không có code của bạn** cho tới khi gọi `actions/checkout`.

### 2. Event: chạy khi nào, trên commit nào?

| Event | Chạy khi | Commit được checkout |
|---|---|---|
| `pull_request` | Mở, đẩy thêm commit, mở lại (mặc định) | **Commit merge thử** giữa nhánh và `main` |
| `push` | Đẩy lên nhánh hoặc tag | Commit vừa đẩy |
| `merge_group` | Vào merge queue ([bài 2](02-git-pull-request.md)) | Kết quả gộp dự kiến |
| `workflow_dispatch` | Bấm nút, hoặc `gh workflow run` | Nhánh được chọn |
| `schedule` | Theo cron | Nhánh mặc định |
| `workflow_call` | Workflow khác gọi ([bài 4](04-github-actions-advanced.md)) | Theo bên gọi |
| `pull_request_target`, `workflow_run` | Chạy với quyền của nhánh chính: **nguy hiểm nếu dùng sai** ([bài 8](08-pipeline-security.md)) | Nhánh mặc định |

Những điểm hay gây bất ngờ:
- Với `pull_request`, `github.sha` là SHA của commit merge thử, không phải commit cuối trên nhánh của bạn. Muốn cái sau: `github.event.pull_request.head.sha`. Đừng dùng `github.sha` của pull request để đặt tag image.
- Pull request có xung đột với `main` thì GitHub không tạo được commit merge, và workflow `pull_request` **không chạy**.
- `schedule` mặc định theo giờ **UTC**, có thể trễ lúc cao điểm, và chỉ đọc file trên nhánh mặc định. Tránh đặt đúng phút 0. Ở repo công khai, lịch bị tắt sau 60 ngày không có hoạt động.
- `workflow_dispatch` chỉ hiện nút khi file đã có trên nhánh mặc định.

```yaml
on:
  pull_request:
  push:
    branches: [main]
```

Đừng viết `on: [push, pull_request]` không lọc nhánh: mỗi commit trên nhánh có pull request sẽ chạy **hai lần**.

### 3. Context và expression

`${{ ... }}` được GitHub tính **trước khi** gửi lệnh cho runner:

| Context | Chứa |
|---|---|
| `github` | Event, repo, nhánh, người kích hoạt: `github.ref_name`, `github.event_name` |
| `env`, `vars`, `secrets` | Biến môi trường, biến cấu hình, bí mật |
| `steps`, `needs` | Output và kết quả của step / job trước |
| `matrix`, `inputs`, `runner` | Ma trận, tham số đầu vào, thông tin runner |

Vì được **chép thẳng** vào nội dung script, giá trị do người ngoài kiểm soát (tiêu đề pull request, tên nhánh) phải đi qua `env`:

```yaml
- env:
    BRANCH: ${{ github.head_ref }}
  run: |
    echo "Nhánh: $BRANCH"          # ✅ shell coi là dữ liệu
# ❌  echo "Nhánh: ${{ github.head_ref }}"      tên nhánh có thể chứa lệnh
```

### 4. `if` và trạng thái

| Điều kiện | Step/job chạy khi |
|---|---|
| (không ghi) | Mọi bước trước thành công, tức `success()` |
| `if: failure()` | Có bước trước thất bại |
| `if: ${{ !cancelled() }}` | Thành công hoặc thất bại, miễn là không bị hủy |
| `if: always()` | Luôn luôn, **kể cả khi đã bấm hủy** |

Tải báo cáo test lên thì dùng `!cancelled()`: bạn cần báo cáo nhất chính là lúc test đỏ. `always()` chỉ dành cho việc dọn dẹp và job tổng kết.

```yaml
- if: github.event_name == 'push' && github.ref == 'refs/heads/main'
```

`secrets` không dùng trực tiếp được trong `if`. Đưa nó vào `env` của job rồi so sánh `env.TOKEN != ''` ở mức step.

### 5. Bẫy mã thoát

Một step đỏ khi shell trả về mã khác 0. Shell mặc định trên Linux chạy với `-e` (dừng ở lệnh lỗi) nhưng **không có** `pipefail`:

| Viết | Tham số thực tế | `dotnet test \| tee log` khi test đỏ |
|---|---|---|
| Không ghi `shell` | `bash -e` | **Xanh** ❌ |
| `shell: bash` | `bash --noprofile --norc -eo pipefail` | Đỏ ✅ |

Đặt một lần cho cả workflow:

```yaml
defaults:
  run:
    shell: bash
```

Những cách khác vô tình làm mất lỗi: `lệnh || true`, `continue-on-error: true` để quên, và script gọi bằng `bash x.sh` mà bên trong thiếu `set -euo pipefail` (tham số của step **không** truyền vào script con).

### 6. Chuyển dữ liệu

| Từ → tới | Cách | Dùng cho |
|---|---|---|
| Step → step sau | `echo "k=v" >> "$GITHUB_OUTPUT"`, đọc `steps.<id>.outputs.k` | Giá trị nhỏ |
| Step → mọi step sau | `echo "K=v" >> "$GITHUB_ENV"` | Biến môi trường |
| Job → job sau | `outputs` của job, đọc `needs.<job>.outputs.k` | Giá trị nhỏ: phiên bản, digest |
| Job → job sau, hoặc tải về | **Artifact** | File: gói build, báo cáo |
| Lần chạy này → lần chạy sau | **Cache** ([bài 4](04-github-actions-advanced.md)) | Thư viện đã tải; mất thì tải lại |
| Tới người đọc | `$GITHUB_STEP_SUMMARY` (Markdown) | Tóm tắt trên trang kết quả |

Phân biệt: **artifact là kết quả**, mất nó là mất dữ liệu; **cache là đường tắt**, pipeline phải chạy đúng cả khi cache trống.

Output chứa giá trị của secret sẽ bị GitHub bỏ đi để tránh lộ; job sau cần thì tự đọc từ `secrets`.

### 7. Secrets, variables, permissions

| | `secrets` | `vars` |
|---|---|---|
| Nội dung | Mật khẩu, token | Cấu hình không nhạy cảm: tên registry, URL |
| Trong log | Bị che thành `***` | Hiện nguyên |
| Cấp | Tổ chức, repo, environment | Như trên |

Việc che chỉ so khớp **nguyên chuỗi**. Mã hóa base64 hay cắt ra là lộ. Đừng lưu cả khối JSON làm một secret.

`GITHUB_TOKEN` được cấp tự động cho mỗi job và hết hạn khi job kết thúc. Khai báo quyền tối thiểu ở đầu file, rồi thêm ở job cần:

```yaml
permissions:
  contents: read            # mọi quyền KHÔNG liệt kê đều thành none

jobs:
  image:
    permissions:
      contents: read        # khai báo ở job THAY THẾ hoàn toàn khối phía trên
      packages: write
```

Hai giới hạn có chủ đích:
- **Pull request từ fork** không nhận secret và chỉ có token đọc.
- **Commit hoặc tag do `GITHUB_TOKEN` đẩy lên không kích hoạt workflow mới**, để tránh vòng lặp vô tận. Đó là lý do commit số phiên bản của bookstore không chạy CI. Nếu cần kích hoạt thì dùng token của GitHub App, hoặc tốt hơn là thiết kế để không cần commit ngược ([bài 7](07-artifacts-versioning-release.md)).

---

## 💻 Workflow hoàn chỉnh cho hai service

Repo bookstore chứa OrderService (Java) và InventoryService (.NET):

```yaml
# .github/workflows/ci.yml
name: ci

on:
  pull_request:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read

defaults:
  run:
    shell: bash                                  # có pipefail

jobs:
  order-service:
    name: OrderService (Java)
    runs-on: ubuntu-latest
    timeout-minutes: 15
    defaults:
      run:
        working-directory: services/order        # chỉ áp dụng cho `run`, không cho `uses`
    steps:
      - uses: actions/checkout@v7

      - uses: actions/setup-java@v6
        with:
          distribution: temurin
          java-version: '21'                     # để trong nháy
          cache: maven

      - run: ./mvnw -B -ntp verify

      - name: Lưu báo cáo test
        if: ${{ !cancelled() }}                  # cần nhất khi test đỏ
        uses: actions/upload-artifact@v7
        with:
          name: order-test-reports               # tên phải duy nhất trong một lần chạy
          path: services/order/target/*-reports/ # đường dẫn tính từ gốc repo
          retention-days: 7
          if-no-files-found: warn

  inventory-service:
    name: InventoryService (.NET)
    runs-on: ubuntu-latest
    timeout-minutes: 15
    defaults:
      run:
        working-directory: services/inventory
    steps:
      - uses: actions/checkout@v7

      - uses: actions/setup-dotnet@v6
        with:
          global-json-file: services/inventory/global.json

      - run: dotnet restore --locked-mode
      - run: dotnet build -c Release --no-restore
      - run: dotnet test -c Release --no-build --logger trx --results-directory TestResults

      - name: Lưu báo cáo test
        if: ${{ !cancelled() }}
        uses: actions/upload-artifact@v7
        with:
          name: inventory-test-reports
          path: services/inventory/TestResults/
          retention-days: 7

  version:
    name: Tính phiên bản
    if: github.event_name == 'push'
    needs: [order-service, inventory-service]
    runs-on: ubuntu-latest
    timeout-minutes: 5
    outputs:
      tag: ${{ steps.v.outputs.tag }}            # đưa output của step ra ngoài job
    steps:
      - id: v
        run: |
          tag="$(date -u +%Y%m%d)-${GITHUB_SHA::8}"
          echo "tag=$tag" >> "$GITHUB_OUTPUT"
          {
            echo "### Bản build"
            echo "| Thuộc tính | Giá trị |"
            echo "|---|---|"
            echo "| Tag | \`$tag\` |"
            echo "| Commit | \`$GITHUB_SHA\` |"
          } >> "$GITHUB_STEP_SUMMARY"

  image:
    name: Build image
    needs: version                               # đọc được needs.version.outputs
    runs-on: ubuntu-latest
    timeout-minutes: 15
    permissions:
      contents: read
      packages: write                            # chỉ job này được ghi registry
    steps:
      - uses: actions/checkout@v7
      - uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - env:
          TAG: ${{ needs.version.outputs.tag }}
          OWNER: ${{ github.repository_owner }}
        run: |
          image="ghcr.io/${OWNER,,}/order-service:$TAG"      # tên image phải là chữ thường
          docker build -t "$image" services/order
          docker push "$image"

  ci-ok:                                         # check bắt buộc duy nhất (bài 2)
    if: always()
    needs: [order-service, inventory-service]
    runs-on: ubuntu-latest
    timeout-minutes: 5
    steps:
      - env:
          RESULTS: ${{ join(needs.*.result, ' ') }}
        run: |
          for r in $RESULTS; do [ "$r" = success ] || { echo "::error::$RESULTS"; exit 1; }; done
```

Đọc lại vài điểm:
- Job `image` bị **bỏ qua** trong pull request, vì `version` bị bỏ qua và `needs` mặc định đòi thành công. Không cần lặp lại điều kiện.
- `java-version: '21'` để trong nháy là thói quen tốt: YAML đọc `3.10` thành số `3.1`.
- `${OWNER,,}` là cú pháp bash đổi sang chữ thường.
- Build image ở đây được viết tối giản. Bản dùng buildx, cache và metadata ở [Docker bài 13](../03-docker/13-buildx-multiplatform-ci.md).

### Workflow bấm tay có tham số

```yaml
on:
  workflow_dispatch:
    inputs:
      environment:
        type: choice
        options: [staging, production]
        required: true
      dry-run:
        type: boolean
        default: true

jobs:
  run:
    runs-on: ubuntu-latest
    timeout-minutes: 10
    steps:
      - env:
          TARGET: ${{ inputs.environment }}
        run: |
          echo "Đích: $TARGET"
      - if: ${{ !inputs.dry-run }}               # dùng inputs.*: giữ đúng kiểu boolean
        run: echo "chạy thật"
```

```bash
gh workflow run maintenance.yml -f environment=staging -f dry-run=true
```

`github.event.inputs.dry-run` là **chuỗi** `"false"`, mà chuỗi khác rỗng thì được coi là đúng. Luôn dùng `inputs.dry-run`.

---

## 🔍 Gỡ lỗi

| Cách | Khi nào |
|---|---|
| `actionlint` ở máy | Trước khi push: bắt lỗi cú pháp, tên context sai, lỗi shell |
| Chạy script ở máy | Logic nằm trong `scripts/` thì hầu hết lỗi tái hiện được |
| **Re-run jobs → Enable debug logging** | Cần log chi tiết của action và runner |
| `gh run watch`, `gh run view --log-failed` | Xem từ terminal, chỉ phần đỏ |
| In context | `run: echo "$CTX"` với `env: CTX: ${{ toJSON(github.event) }}` |
| [act](https://github.com/nektos/act) | Chạy workflow bằng Docker ở máy; gần đúng, không giống hẳn runner thật |

Bảng triệu chứng:

| Triệu chứng | Nguyên nhân hay gặp |
|---|---|
| Workflow không xuất hiện | File sai thư mục, YAML lỗi, event không khớp, hoặc chưa có trên nhánh mặc định |
| `mapping values are not allowed here` | Lệnh một dòng có dấu `: `, ví dụ `run: echo "Tag: $T"`. Dùng khối `run: \|` |
| `Permission denied` khi chạy `./mvnw` | File thiếu quyền thực thi, thường do commit từ Windows: `git update-index --chmod=+x mvnw` |
| `bad interpreter: ^M` | File kết thúc dòng CRLF; đặt `*.sh text eol=lf` và `mvnw text eol=lf` trong `.gitattributes` |
| `Resource not accessible by integration` | Thiếu dòng trong `permissions` |
| Output rỗng ở job sau | Quên khai báo `outputs` ở job, thiếu `id`, hoặc không có trong `needs` |
| Artifact không tải lên được vì trùng tên | Hai job hoặc hai nhánh ma trận dùng cùng `name` |
| Chạy tốt ở máy, đỏ trên CI | Khác múi giờ, chữ hoa thường trong tên file (Linux phân biệt), locale, thứ tự test |

---

## 🛒 Áp dụng vào bookstore

| Sự cố | Nguyên nhân | Đã sửa |
|---|---|---|
| 14 test đỏ, job xanh | Shell mặc định không có `pipefail` | `defaults.run.shell: bash` trong mọi workflow; bỏ `tee` |
| Job deploy không thấy file | Mỗi job một máy | Không chuyển file nữa: đẩy image lên registry, chuyển **tag** qua output |
| Commit phiên bản không chạy CI | Push bằng `GITHUB_TOKEN` không kích hoạt workflow | Không commit phiên bản; suy ra từ commit SHA |

Sau sự cố đầu tiên, team thêm một thói quen: khi viết kiểm tra mới, **làm nó đỏ một lần** rồi mới tin. Một hàng rào chưa từng thấy chặn cái gì thì chưa biết có hoạt động không.

`actionlint` được thêm vào CI cho mọi pull request sửa `.github/workflows/`.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Dùng pipe với shell mặc định | Lỗi bị nuốt, job xanh giả | `shell: bash` |
| Chờ file của job trước | Không có file | Artifact, hoặc đẩy lên registry |
| `on: [push, pull_request]` | Chạy trùng | Lọc `push` theo `main` |
| Tag image bằng `github.sha` trong pull request | SHA của commit merge tạm | Chỉ đẩy image khi `push` vào `main` |
| Chèn dữ liệu người dùng bằng `${{ }}` trong `run` | Bị chạy lệnh tùy ý | Đưa qua `env` |
| Không khai báo `permissions` | Token có thể có quyền rộng | `contents: read` ở đầu file |
| `if: always()` cho mọi thứ | Bấm hủy mà vẫn chạy | `!cancelled()` |
| Không đặt `timeout-minutes` | Job treo tới 6 giờ | Đặt cho từng job |
| 200 dòng bash trong YAML | Không test, không chạy ở máy được | Chuyển vào `scripts/` |
| Coi cache là nơi lưu kết quả | Cache bị xóa là hỏng pipeline | Artifact cho kết quả |

---

## 💼 Câu hỏi phỏng vấn

**1. Workflow, job và step quan hệ với nhau thế nào? Chuyển dữ liệu giữa chúng ra sao?**
<details><summary>Đáp án</summary>

Workflow gồm nhiều job, job gồm nhiều step. Các step trong một job chạy lần lượt trên cùng một máy, dùng chung hệ thống file. Mỗi job chạy trên một runner riêng, mặc định song song, sắp thứ tự bằng `needs`. Giữa các step dùng file, `GITHUB_OUTPUT`, `GITHUB_ENV`; giữa các job dùng job output cho giá trị nhỏ và artifact cho file.
</details>

**2. Artifact và cache khác nhau thế nào?**
<details><summary>Đáp án</summary>

Artifact là kết quả của lần chạy: gói build, báo cáo; dùng để chuyển cho job sau hoặc tải về, giữ theo thời hạn. Cache là để tăng tốc các lần chạy sau, ví dụ thư mục thư viện, và có thể bị xóa bất cứ lúc nào. Pipeline phải đúng khi không có cache.
</details>

**3. Với event `pull_request`, workflow chạy trên commit nào?**
<details><summary>Đáp án</summary>

Trên commit merge thử giữa nhánh của pull request và nhánh đích, nên nó kiểm tra kết quả sau khi gộp tại thời điểm chạy. `github.sha` là SHA của commit này, không phải commit cuối của nhánh. Nếu có xung đột thì commit này không tạo được và workflow không chạy.
</details>

**4. Vì sao một step có thể xanh dù lệnh bên trong thất bại?**
<details><summary>Đáp án</summary>

Kết quả của step là mã thoát của shell. Trong một pipe, mã thoát là của lệnh cuối nếu không bật `pipefail`, và shell mặc định không bật. Các nguyên nhân khác: `|| true`, `continue-on-error`, script con không có `set -e`. Khai báo `shell: bash` để có `pipefail`, và kiểm tra hàng rào bằng cách làm nó đỏ có chủ đích.
</details>

**5. `GITHUB_TOKEN` là gì? Có giới hạn nào?**
<details><summary>Đáp án</summary>

Token tạm GitHub cấp cho mỗi job, chỉ có tác dụng trong repo và hết hạn khi job xong; quyền điều khiển bằng `permissions`. Pull request từ fork chỉ nhận token đọc và không có secret. Sự kiện push do token này tạo ra không kích hoạt workflow mới, để tránh vòng lặp.
</details>

**6. Vì sao không nên viết nhiều logic trong file workflow?**
<details><summary>Đáp án</summary>

Không chạy được ở máy nên vòng phản hồi dài, khó test, khó review, và gắn chặt với một công cụ CI. Đưa logic vào script hoặc công cụ build của dự án; workflow chỉ lo event, môi trường, quyền, thứ tự và gọi script.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Tạo workflow có hai job; job đầu tạo một file và một output; job sau đọc cả hai. Bỏ bước artifact và quan sát lỗi.
2. Viết step `run: false | tee log.txt`; so sánh kết quả khi có và không có `shell: bash`.

**Trung bình**
3. Viết workflow ở phần Code cho một dự án của bạn. Làm một test đỏ và kiểm tra: job đỏ, báo cáo vẫn được tải lên, job image không chạy, `ci-ok` đỏ.
4. In `github.sha` và `github.event.pull_request.head.sha` trong một pull request; dùng `git log` để giải thích hai giá trị.

**Nâng cao**
5. Tạo workflow chạy mỗi đêm kiểm tra link hỏng trong mọi file Markdown của repo, ghi kết quả vào step summary, và mở issue khi có link hỏng (cần quyền gì?). Không tạo issue trùng nếu issue cũ còn mở.
6. Chuyển một workflow có hơn 50 dòng bash thành script trong `scripts/`; chạy cùng script ở máy; chạy `shellcheck` trên script và `actionlint` trên workflow.

---

## 🔗 Tài liệu tham khảo

- GitHub Docs: [Workflow syntax](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax) · [Events that trigger workflows](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows) · [Contexts](https://docs.github.com/en/actions/reference/workflows-and-actions/contexts) · [Workflow commands](https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-commands)
- [actionlint](https://github.com/rhysd/actionlint) · [ShellCheck](https://www.shellcheck.net/)
- Liên quan trong repo: [Spring bài 16: CI/CD](../02-spring-boot/16-ci-cd.md) · [ASP.NET Core bài 15](../08-aspnet-core/15-container-cicd.md) · [Docker bài 13](../03-docker/13-buildx-multiplatform-ci.md)
