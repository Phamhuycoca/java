# Bài 16: Case study – Pipeline của bookstore 🏆

> Chuyên đề: CI/CD · [← Bài trước](15-metrics-operations.md) · [Roadmap](ROADMAP.md)

> **Bối cảnh:** Chuyên đề này bắt đầu bằng một tối thứ Năm: sáu người ở lại tới khuya, một file jar build trên laptop, một trang wiki 23 bước, và 50 phút trang thanh toán ngừng hoạt động. Chín tháng sau, vào một sáng thứ Ba bình thường, một kỹ sư mới vào làm ngày thứ ba sửa một lỗi hiển thị phí giao hàng. Cô mở pull request lúc 9h40. Bản sửa lên production lúc 10h50. Không ai họp, không ai ở lại, và phần lớn team không biết có chuyện đó. Bài này kể lại đoạn đường ở giữa: đã làm gì, **theo thứ tự nào**, chỗ nào đi sai, và hệ thống cuối cùng trông ra sao.

Các con số và sự cố là tình huống minh họa cho bookstore giả định của chuyên đề.

## 🎯 Mục tiêu

- Thấy toàn bộ pipeline ghép lại, từ pull request tới production.
- Biết **nên làm gì trước** khi bắt đầu từ con số không.
- Lần theo một thay đổi qua hệ thống, gồm cả khi nó hỏng ở từng chặng.
- Rút bài học từ năm sự cố xảy ra **sau khi** pipeline đã tốt.
- Trình bày và bảo vệ được một thiết kế CI/CD trong phỏng vấn.

## 🧰 Chuẩn bị

Mười lăm bài trước. Bảng "Bản đồ kiến thức" ở gần cuối cho biết mỗi quyết định đến từ bài nào.

---

## 📚 1. Bức tranh hoàn chỉnh

```
 REPO CODE (shop)                                        REPO CẤU HÌNH (shop-config)
┌───────────────────────────────────────────┐          ┌─────────────────────────────────────┐
│ pull request          mục tiêu p90 < 10'  │          │ envs/staging/release/     ◀── bot   │
│   chọn service bị ảnh hưởng               │          │ envs/production/release/  ◀── PR    │
│   format · test · độ phủ mới · migration  │          └───────┬─────────────────────┬───────┘
│   hợp đồng API · quét secret · workflow   │                  │ Argo CD kéo         │
│   → ci-ok (check bắt buộc duy nhất)       │                  ▼                     ▼
├───────────────────────────────────────────┤             ┌─────────┐          ┌────────────┐
│ main                                      │             │ staging │          │ production │
│   test lại phần bị ảnh hưởng              │             ├─────────┤          ├────────────┤
│   build image MỘT lần  →  registry        │── digest ──▶│ migrate │          │ migrate    │
│   SBOM · chứng thực nguồn gốc · quét      │             │ rollout │          │ canary 10% │
│   ghi digest vào staging                  │             │ smoke   │── PR ───▶│  30% · 60% │
└───────────────────────────────────────────┘             └─────────┘ tự mở    │ 100% / lùi │
                                                                               └────────────┘
        KHÔNG có quyền vào cluster                          cluster tự kéo, từ chối image không có chứng thực
```

Ba tính chất đáng giữ hơn mọi công cụ trong hình:
1. **Một digest** đi từ đầu tới cuối. Thứ được test là thứ được chạy.
2. **Git trả lời được mọi câu hỏi**: đang chạy gì, ai đổi, quay lại thế nào.
3. **Mỗi chặng có một cách lùi**, và đều đã được thử.

---

## 📚 2. Đoạn đường chín tháng

| Giai đoạn | Làm gì | Vì sao lúc này | Kết quả |
|---|---|---|---|
| **1.** Tuần 1–2 | `scripts/ci.sh`; CI cho pull request; ruleset cho `main` | Rẻ, có ích ngay | `main` luôn biên dịch được |
| **2.** Tuần 3–6 | Image có digest trong registry; endpoint `/version`; deploy vẫn bằng tay, bằng **script** | Có đường lui trước khi đi nhanh hơn | Quay lui từ hàng giờ còn 10 phút |
| **3.** Tháng 2–3 | Dọn test chập chờn; Testcontainers; bỏ nhánh dài | Tự động deploy dựa trên test không tin được là tự động gây sự cố | Tỉ lệ đỏ do hạ tầng 22% → 3% |
| **4.** Tháng 3–4 | Migration tách riêng, expand–contract; deploy staging tự động | Migration là nguyên nhân của phần lớn sự cố cũ | Hết "bước 14" |
| **5.** Tháng 4–5 | Production bấm nút, smoke test, tự quay lui; siết bảo mật | | 5 lần deploy mỗi tuần |
| **6.** Tháng 6–7 | Repo cấu hình, Argo CD; feature flag | Có mười service, sửa tay gây lệch | 14 lần mỗi tuần |
| **7.** Tháng 8–9 | Canary cho hai service nhiều traffic; build chọn lọc; đo DORA | Giờ mới đủ số liệu và lưu lượng để có ý nghĩa | Lead time 5 giờ |

**Ba quyết định về thứ tự đáng nói:**

- **Đường lui trước tốc độ.** Giai đoạn 2 không làm team deploy nhanh hơn, nhưng nó làm mọi giai đoạn sau bớt đáng sợ.
- **Một tháng cho test, không có tính năng pipeline nào mới.** Đây là tháng khó giải thích nhất với cấp trên, và là tháng quyết định.
- **Canary đứng cuối.** Bản kế hoạch đầu tiên đặt nó ở tháng thứ hai, vì nó hay được nhắc tới nhất. Lúc đó team chưa có chỉ số nghiệp vụ nào để canary dựa vào.

**Hai thứ đã làm rồi bỏ:** hàng rào độ phủ 80% toàn dự án ([bài 6](06-quality-gates.md)), và môi trường UAT chỉ để lặp lại những gì staging đã kiểm tra.

---

## 📚 3. Lần theo một thay đổi

Bản sửa phí giao hàng của người kỹ sư mới:

| Giờ | Chuyện gì xảy ra | Nếu hỏng ở đây |
|---|---|---|
| 9:40 | Mở pull request, 34 dòng, tiêu đề `fix(order): …` | |
| 9:41 | `affected.py`: chỉ `order-service` | File lạ thì chạy tất cả |
| 9:46 | `ci-ok` xanh. Độ phủ code mới 91% | Khoảng 5 phút là biết, chưa ai khác bị ảnh hưởng |
| 10:02 | Một đồng nghiệp duyệt, squash merge | |
| 10:09 | Image `sha256:9f2c…`, đã ký, đã quét | Không có image thì không có gì để deploy |
| 10:10 | Bot ghi digest vào staging | Bot làm lại tối đa 5 lần |
| 10:12 | Argo CD: không có migration mới → rollout → smoke test | Staging hỏng, production **không** hay biết |
| 10:13 | Pull request "order-service: 9f2c1ab4 lên production" tự mở | |
| 10:18 | Cô tự merge: thay đổi không đụng migration hay thanh toán nên không cần người thứ hai | |
| 10:19 | Canary 10% | Tối đa 10% khách, vài phút |
| 10:50 | 100%. Đường kẻ deploy hiện trên dashboard | Tự lùi; hoặc `git revert` trong hai phút |

70 phút, trong đó khoảng 30 phút là canary, 16 phút chờ review, và **chưa tới 2 phút thao tác tay**.

---

## 💻 4. Ghép các workflow

Từng phần đã có ở các bài trước. Đây là chỗ nối chúng lại, cho nhiều service cùng lúc:

```yaml
# shop/.github/workflows/ci.yml
name: ci
on:
  pull_request:
  merge_group:
  push:
    branches: [main]
  schedule: [{ cron: '37 19 * * *' }]                 # mỗi đêm chạy đầy đủ

concurrency:
  group: ci-${{ github.event.pull_request.number || github.run_id }}
  cancel-in-progress: true

permissions:
  contents: read

jobs:
  changes:                                            # bài 14
    runs-on: ubuntu-24.04
    timeout-minutes: 5
    permissions: { contents: read, actions: read }
    outputs:
      services: ${{ steps.a.outputs.services }}
    steps:
      - uses: actions/checkout@v7
        with: { fetch-depth: 0, filter: 'blob:none', persist-credentials: false }
      - run: python3 scripts/ratchet.py                # bài 6
      - id: a
        shell: bash
        env:
          GH_TOKEN: ${{ github.token }}
          EVENT: ${{ github.event_name }}
          BASE: ${{ github.event.pull_request.base.sha || github.event.merge_group.base_sha }}
        run: |
          case "$EVENT" in
            pull_request|merge_group) base="$BASE" ;;
            push) base=$(gh run list --workflow ci.yml --branch main --event push --status success \
                           --limit 1 --json headSha --jq '.[0].headSha // "none"') ;;
            *) base=none ;;
          esac
          echo "services=$(python3 scripts/affected.py "$base")" >> "$GITHUB_OUTPUT"

  service:
    needs: changes
    if: needs.changes.outputs.services != '[]'
    strategy:
      fail-fast: false
      matrix:
        include: ${{ fromJSON(needs.changes.outputs.services) }}
    permissions: { contents: read, packages: write, id-token: write, attestations: write }
    uses: ./.github/workflows/service-pipeline.yml
    with:
      name: ${{ matrix.name }}
      path: ${{ matrix.path }}
      stack: ${{ matrix.stack }}
      release: ${{ github.event_name == 'push' }}
    secrets:
      config-app-key: ${{ secrets.CONFIG_APP_KEY }}

  ci-ok:                                              # bài 2: check bắt buộc duy nhất
    if: always()
    needs: [changes, service]
    runs-on: ubuntu-24.04
    timeout-minutes: 5
    steps:
      - env:
          CHANGES: ${{ needs.changes.result }}
          SERVICE: ${{ needs.service.result }}
        run: |
          test "$CHANGES" = success
          case "$SERVICE" in success|skipped) ;; *) exit 1 ;; esac
```

```yaml
# shop/.github/workflows/service-pipeline.yml
name: service-pipeline
on:
  workflow_call:
    inputs:
      name:    { type: string, required: true }
      path:    { type: string, required: true }
      stack:   { type: string, required: true }
      release: { type: boolean, default: false }
    secrets:
      config-app-key: { required: false }

permissions: {}

jobs:
  test:                                               # bài 4, 5
    permissions: { contents: read, packages: write }
    uses: ./.github/workflows/service-ci.yml
    with: { name: '${{ inputs.name }}', path: '${{ inputs.path }}', stack: '${{ inputs.stack }}' }

  build:                                              # bài 8: build, SBOM, chứng thực, quét
    if: inputs.release
    needs: test
    permissions: { contents: read, packages: write, id-token: write, attestations: write }
    uses: ./.github/workflows/service-release.yml
    with: { name: '${{ inputs.name }}', path: '${{ inputs.path }}' }

  to-staging:                                         # bài 12
    needs: build
    runs-on: ubuntu-24.04
    timeout-minutes: 10
    concurrency: { group: 'shop-config-${{ inputs.name }}', cancel-in-progress: false }
    steps:
      - id: app
        uses: actions/create-github-app-token@v3
        with:
          client-id: ${{ vars.CONFIG_APP_CLIENT_ID }}
          private-key: ${{ secrets.config-app-key }}
          repositories: shop-config
          permission-contents: write
      - uses: actions/checkout@v7
        with: { repository: bookstore/shop-config, token: '${{ steps.app.outputs.token }}' }
      - shell: bash
        env:
          SERVICE: ${{ inputs.name }}
          IMAGE: ${{ needs.build.outputs.image }}
          RUN: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}
        run: bash scripts/bump-and-push.sh "$SERVICE" staging "$IMAGE" "$GITHUB_SHA" "$RUN"
```

`bump-and-push.sh` là vòng lặp "ghi rồi đẩy, tối đa 5 lần" ở [bài 12](12-gitops-promotion.md), tách thành script.

Vì sao có thêm lớp `service-pipeline.yml`? Output của một job chạy theo **matrix** bị các nhánh ghi đè nhau ([bài 4](04-github-actions-advanced.md), mục 1). Nếu bước ghi staging nằm ở `ci.yml`, digest của InventoryService có thể bị ghi vào OrderService. Đặt cả chuỗi vào một workflow cho **một** service thì mỗi nhánh matrix có output riêng.

### Script deploy dùng khi không có GitOps

Argo CD lo việc này trong hệ thống cuối cùng. Script vẫn được giữ: bản GitLab và Jenkins ở [bài 13](13-gitlab-jenkins.md) gọi nó, và nó là **đường khẩn cấp** ở [bài 15](15-metrics-operations.md).

```bash
#!/usr/bin/env bash
# scripts/deploy.sh <môi trường> <image@sha256:…> <url> <commit>
set -euo pipefail
target="$1" image="$2" url="$3" commit="$4"
app="${APP:-order-service}"
here="$(cd "$(dirname "$0")" && pwd)"
k() { kubectl -n "$target" "$@"; }

[[ "$image" =~ @sha256:[0-9a-f]{64}$ ]] || { echo "Phải deploy bằng digest: $image" >&2; exit 1; }

before=$(k get "deployment/$app" --ignore-not-found \
  -o jsonpath='{.metadata.annotations.deployment\.kubernetes\.io/revision}')
work=$(mktemp -d)
applied=false

finish() {                                            # chạy khi thoát, dù thành công hay thất bại
  local code=$?
  trap - EXIT
  rm -rf "$work"
  if [ "$code" -ne 0 ] && [ "$applied" = true ] && [ -n "$before" ]; then
    echo "Deploy thất bại (mã $code). Quay về revision $before" >&2
    k logs -l "app=$app" --tail=50 --prefix || true   # giữ bằng chứng trước khi pod biến mất
    k rollout undo "deployment/$app" --to-revision="$before"
    k rollout status "deployment/$app" --timeout=5m
  fi
  exit "$code"                                        # quay lui thành công vẫn là một lần deploy thất bại
}
trap finish EXIT

bash "$here/migrate.sh" "$target" "$image" "$commit"  # bài 10: hỏng ở đây thì chưa có gì thay đổi

cp -r "$here/../deploy" "$work/deploy"                # sửa trên bản sao, không làm bẩn thư mục làm việc
( cd "$work/deploy/overlays/$target" && kustomize edit set image "$app=$image" )
applied=true
kubectl apply -k "$work/deploy/overlays/$target"
k rollout status "deployment/$app" --timeout=5m
bash "$here/smoke.sh" "$url" "$commit"                # bài 9
echo "Đã deploy $image lên $target"
```

(`migrate.sh` là bước "Migration" ở [bài 10](10-database-migrations.md) tách ra.)

---

## 📚 5. Những quyết định và cái giá

| Quyết định | Đã cân nhắc | Vì sao chọn | Cái giá chấp nhận |
|---|---|---|---|
| Một repo cho mười service | Mỗi service một repo | Một team, hay sửa thư viện chung | Phải bảo trì build chọn lọc |
| Trunk-based, squash | GitFlow | Chỉ có một phiên bản chạy | Phải học cách chia nhỏ |
| Repo cấu hình riêng | Chung với code | Quyền khác nhau, không lặp CI | Hai nơi phải nhìn |
| Pull request làm bước duyệt production | Nút duyệt của GitHub Environment | Có dấu vết, không cần gói trả phí | Chậm hơn vài phút |
| Tự merge với thay đổi ít rủi ro | Luôn cần người thứ hai | Người duyệt 11 giây không bảo vệ được gì | Phải định nghĩa "ít rủi ro" bằng code |
| Canary chỉ cho 2/10 service | Tất cả | 8 service kia không đủ lưu lượng | Hai cách deploy |
| Không dùng Bazel | Bazel, Nx | Mười service, `affected.py` là đủ | Phải tự kiểm tra đồ thị |

"Ít rủi ro" là một script trong check của repo cấu hình: không có migration mới, không đụng `payment`, dưới 200 dòng, và staging đã chạy tối thiểu 5 phút.

---

## 🏆 6. Năm sự cố sau khi pipeline đã tốt

### Sự cố 1: Pull request production chờ chín ngày

- **Diễn biến:** service ít người đụng tới, người duyệt đi nghỉ. Bot cứ cập nhật cùng một pull request; khi có người mở ra, nó chứa 31 thay đổi. Merge, hỏng, và quay về đúng bài toán của năm ngoái.
- **Sửa:** cảnh báo khi pull request quảng bá mở quá một ngày làm việc; hai người có quyền duyệt cho mỗi service; tự merge với thay đổi ít rủi ro.
- **Bài học:** hàng đợi ở **bất kỳ đâu** cũng dồn thay đổi lại thành gói lớn. Tự động hóa chỉ dời chỗ hàng đợi.

### Sự cố 2: Bot cập nhật thư viện làm đổi API

- **Diễn biến:** một bản *minor* của thư viện JSON đổi cách ghi số thập phân. Mọi test xanh, vì test đọc lại bằng **chính thư viện đó**. Ứng dụng di động đọc sai giá.
- **Phát hiện:** canary dừng ở 30%, nhờ chỉ số "tỉ lệ thêm vào giỏ" tụt so với bản cũ. Không có lỗi `5xx` nào.
- **Sửa:** test so response với file mẫu dạng **chuỗi**, không qua thư viện; tự merge chỉ còn cho bản vá.
- **Bài học:** SemVer là lời hứa của người khác. Chỉ số nghiệp vụ bắt được thứ không ai nghĩ tới để viết test.

### Sự cố 3: Staging đứng yên hai ngày mà không ai biết

- **Diễn biến:** khóa của GitHub App được thay theo lịch, nhưng secret ở một chỗ không được cập nhật. Bước ghi staging lỗi, và bị nuốt bởi một `|| true` ai đó thêm "tạm thời". Pipeline xanh. Team test trên staging với bản của hai ngày trước, và tin vào kết quả đó.
- **Sửa:** bỏ `|| true`; thêm kiểm tra độc lập: commit trên staging chậm hơn `main` quá 2 giờ thì cảnh báo.
- **Bài học:** đo **kết quả** ("staging chạy bản nào?"), đừng chỉ đo **bước** ("job có xanh không?"). Và tìm `|| true` trong repo của bạn ngay bây giờ.

### Sự cố 4: Quay lui bị chặn bởi migration

- **Diễn biến:** một pull request contract xóa cột được merge **hai ngày** sau bản chuyển đổi, thay vì ít nhất một tuần. Một lỗi khác, không liên quan, cần quay lui ba ngày. Bản cũ đòi cột đã mất.
- **Xử lý:** không quay lui được, phải sửa và đi tới. Mất 48 phút thay vì 2 phút.
- **Sửa:** quy ước một tuần thành một check: dòng `-- contract:` phải ghi commit của bản đã ngừng dùng cột, và CI tính số ngày bản đó đã ở production.
- **Bài học:** quy ước quan trọng mà không có máy kiểm tra thì sẽ bị phá vào đúng lúc vội.

### Sự cố 5: Ngày sale, CI dừng vì giới hạn tải image

- **Diễn biến:** sáng 11/11 có mười hai lần merge liên tiếp. Docker Hub từ chối tải `postgres:17` vì vượt giới hạn, mọi integration test đỏ. Một bản vá quan trọng phải chờ.
- **Sửa:** sao mọi image dùng trong CI về registry riêng; theo dõi danh sách phụ thuộc bên ngoài của pipeline.
- **Bài học:** vẽ mọi thứ pipeline cần từ bên ngoài. Mỗi mũi tên là một cách để bạn không deploy được, thường vào ngày bận nhất.

Để ý điểm chung: không sự cố nào là "pipeline hỏng". Chúng nằm ở **chỗ nối**: giữa người và máy, giữa hai repo, giữa quy ước và công cụ.

---

## 📚 7. Chuyển đổi thật sự nằm ở đâu?

| | Trước | Sau |
|---|---|---|
| Deploy | 1 lần / 2 tuần | 14 lần / tuần |
| Lead time (trung vị) | 9 ngày | 5 giờ |
| Tỉ lệ gây lỗi | 3/7 | 9% |
| Khôi phục | 50 phút – 4 giờ | 11 phút |
| Ai deploy được | 2 người | Bất kỳ ai trong team, từ tuần đầu tiên |
| Tối thứ Năm | Ở lại | Về nhà |

Khi được hỏi điều gì khác nhất, team không nhắc tới Argo CD hay canary. Họ nói: "thay đổi **nhỏ** hơn hẳn". Công cụ tạo điều kiện cho việc đó, nhưng việc đó mới là thứ tạo ra những con số trên.

**Nếu làm lại từ đầu, họ sẽ:** đo ngay từ tuần đầu tiên (số liệu "trước" ở trên phải dựng lại từ lịch chat), dọn test sớm hơn một tháng, và **không** viết một reusable workflow 20 tham số ở tháng thứ hai.

**Bản rút gọn cho team nhỏ.** Hai người, một service? Lấy giai đoạn 1, 2, và bước deploy có smoke test ở [bài 9](09-environments-deployment.md). Bỏ repo cấu hình, Argo CD, canary, build chọn lọc. Bạn được khoảng 80% lợi ích với 20% công sức, và thêm phần còn lại khi thấy đau.

---

## 🗺️ Bản đồ kiến thức

| Quyết định | Bài |
|---|---|
| Thay đổi nhỏ, build một lần, script trước YAML | [1](01-ci-cd-fundamentals.md) |
| Nhánh ngắn, `ci-ok`, CODEOWNERS | [2](02-git-pull-request.md) |
| Quyền, output, `pipefail` | [3](03-github-actions-core.md) |
| Reusable workflow, `concurrency` | [4](04-github-actions-advanced.md) |
| Lock file, Testcontainers, test chập chờn | [5](05-build-test.md) |
| Độ phủ code mới, hợp đồng API, bánh cóc | [6](06-quality-gates.md) |
| Digest, `/version`, dọn registry | [7](07-artifacts-versioning-release.md) |
| Lockfile action, OIDC, chứng thực | [8](08-pipeline-security.md) |
| Smoke test, quay lui đúng revision | [9](09-environments-deployment.md) |
| Expand–contract, `lock_timeout` | [10](10-database-migrations.md) |
| Canary có cỡ mẫu, feature flag | [11](11-deployment-strategies.md) |
| Repo cấu hình, quảng bá bằng pull request | [12](12-gitops-promotion.md) |
| Logic độc lập với công cụ CI | [13](13-gitlab-jenkins.md) |
| Build phần bị ảnh hưởng | [14](14-monorepo-performance.md) |
| DORA, đường khẩn cấp | [15](15-metrics-operations.md) |

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Bắt đầu bằng canary và GitOps | Nhiều công cụ, vẫn sợ deploy | Test tin được và đường lui trước |
| Tự động deploy khi test còn chập chờn | Tự động gây sự cố | Dọn test trước |
| Chép pipeline của công ty lớn | Chi phí vận hành vượt lợi ích | Thêm từng phần khi có vấn đề thật |
| `\|\| true` "tạm thời" | Lỗi im lặng | Cấm bằng bánh cóc |
| Chỉ theo dõi job xanh hay đỏ | Hệ thống lệch mà không biết | Đo phiên bản thật ở từng môi trường |
| Hàng đợi duyệt không ai nhìn | Gói thay đổi lớn quay lại | Cảnh báo tuổi của pull request |
| Quy ước chỉ nằm trong tài liệu | Bị phá khi vội | Biến thành check |
| Không đo từ đầu | Không chứng minh được giá trị | Ghi bốn con số ngay hôm nay |

---

## 💼 Câu hỏi phỏng vấn

**1. Thiết kế CI/CD cho mười microservice, bắt đầu từ đâu?**
<details><summary>Đáp án</summary>

Hỏi hiện trạng: cách deploy, sự cố gần đây, chất lượng test, số người. Bắt đầu bằng build và test tự động trên pull request với script chạy được ở máy, bảo vệ nhánh chính. Tiếp theo là artifact bất biến và khả năng quay lui, rồi làm test đáng tin. Sau đó tách migration, tự động hóa staging, deploy production có smoke test và tự quay lui. GitOps, build chọn lọc và canary đến khi quy mô và lưu lượng đòi hỏi. Đo từ đầu để biết bước nào có tác dụng.
</details>

**2. Mô tả đường đi của một commit tới production trong hệ thống của bạn.**
<details><summary>Đáp án</summary>

Pull request chạy kiểm tra cho phần bị ảnh hưởng, có người review, squash vào main. Main build image một lần, tạo SBOM và chứng thực, quét, rồi ghi digest vào cấu hình staging. Argo CD chạy migration, rollout, smoke test. Khi đạt, một pull request quảng bá cùng digest được mở cho production; merge xong thì migration, canary có phân tích số liệu, rồi 100%. Mỗi chặng thất bại thì dừng trước chặng sau, và quay lui bằng revert.
</details>

**3. Cấp trên muốn thêm bước phê duyệt sau một sự cố. Bạn phản hồi thế nào?**
<details><summary>Đáp án</summary>

Phân tích sự cố: người duyệt có thông tin gì để ngăn được nó không? Nếu không, đề xuất một kiểm tra tự động bắt đúng loại lỗi đó, hoặc giảm phạm vi ảnh hưởng bằng canary hay feature flag. Nêu cái giá của bước duyệt: thay đổi dồn lại, gói lớn hơn, rủi ro cao hơn, kèm số liệu của team. Có thể giữ phê duyệt cho nhóm thay đổi rủi ro cao được định nghĩa rõ.
</details>

**4. Điểm yếu nhất của thiết kế này là gì?**
<details><summary>Đáp án</summary>

Các chỗ nối và phụ thuộc bên ngoài: hai repo có thể lệch nhau, bot và token có thể hỏng âm thầm, GitHub và registry là điểm chung có thể ngừng. Đồ thị phụ thuộc khai báo tay có thể sai. Lưu lượng thấp làm canary vô nghĩa với phần lớn service. Giảm bằng cách đo phiên bản thật ở từng môi trường, chạy đầy đủ hằng đêm, có đường khẩn cấp đã diễn tập, và cảnh báo về tuổi của từng hàng đợi.
</details>

**5. Với một team hai người, bạn giữ lại những gì?**
<details><summary>Đáp án</summary>

Script build và test chạy trên pull request, image có digest và endpoint phiên bản, migration tương thích ngược, deploy tự động có smoke test và quay lui, secret qua OIDC, cập nhật thư viện tự động. Bỏ repo cấu hình riêng, GitOps, canary, build chọn lọc, cho tới khi số service hoặc số người làm chúng cần thiết.
</details>

**6. Làm sao chứng minh đầu tư vào CI/CD có giá trị?**
<details><summary>Đáp án</summary>

Ghi lại số liệu trước khi bắt đầu: tần suất deploy, lead time, tỉ lệ gây lỗi, thời gian khôi phục, giờ làm ngoài giờ cho phát hành. Theo dõi xu hướng và nối với kết quả kinh doanh, ví dụ thời gian đưa một tính năng tới khách, số phút gián đoạn, số người deploy được. Chọn từng bước nhỏ tự có lợi ích, thay vì hứa một hệ thống hoàn chỉnh sau nhiều tháng.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Đánh giá dự án của bạn theo bảy giai đoạn ở mục 2. Bạn đang ở đâu? Bước tiếp theo **nhỏ nhất** có ích là gì?
2. Tìm mọi `|| true`, `continue-on-error`, `-DskipTests` trong các pipeline bạn có quyền xem. Cái nào còn lý do tồn tại?

**Trung bình**
3. Vẽ bảng "lần theo một thay đổi" cho hệ thống của bạn, với thời gian thật. Chỗ nào là chờ, chỗ nào là làm?
4. Liệt kê mọi phụ thuộc bên ngoài của pipeline. Với mỗi cái: hỏng một giờ thì sao, hỏng một ngày thì sao?

**Nâng cao: dự án tổng hợp**
5. Dựng pipeline hoàn chỉnh cho hai service, một Java và một .NET, trên GitHub và một cluster kind. Tiêu chí hoàn thành:
   - Từ merge tới staging dưới 12 phút, cùng một digest ở hai môi trường.
   - Image không có chứng thực bị từ chối.
   - Pull request đổi tên cột bị chặn; bản expand–contract tương ứng thì qua.
   - Một bản có smoke test đỏ tự quay về đúng bản trước, không ai can thiệp.
   - Tắt GitHub Actions, vẫn deploy được bằng `deploy.sh`.
   - `dora.py` in ra số liệu của chính dự án.
6. Nhờ một người khác phá hệ thống ở bài 5 theo cách họ chọn, không báo trước. Ghi lại: bao lâu bạn phát hiện, bằng tín hiệu nào, và khôi phục mất bao lâu. Viết biên bản sự cố.

---

## 🔗 Tài liệu tham khảo

- Jez Humble, David Farley: *Continuous Delivery* (Addison-Wesley, 2010) · David Farley: *Continuous Delivery Pipelines* (2021)
- Gene Kim, Kevin Behr, George Spafford: *The Phoenix Project* (IT Revolution, 2013)
- [DORA capabilities](https://dora.dev/capabilities/) · [Google SRE Workbook](https://sre.google/workbook/table-of-contents/)
- Liên quan trong repo: [Kubernetes bài 14](../04-kubernetes/14-gitops-cicd.md) · [Kafka bài 17: Case study](../10-kafka/17-case-study-bookstore.md) · [RabbitMQ bài 17: Case study](../09-rabbitmq/17-case-study-bookstore.md)

---

🎉 **Hết chuyên đề CI/CD.** Quay lại [ROADMAP](ROADMAP.md) để ôn theo lộ trình, hoặc làm dự án tổng hợp ở bài tập 5.
