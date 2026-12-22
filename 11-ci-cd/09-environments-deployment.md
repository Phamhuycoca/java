# Bài 9: Môi trường & deploy tự động ⭐

> Chuyên đề: CI/CD · [← Bài trước](08-pipeline-security.md) · [Roadmap](ROADMAP.md) · [Bài sau →](10-database-migrations.md)

> **Bối cảnh:** Bookstore đã có pipeline tự deploy. Hôm đó nó báo xanh, còn khách thì không đăng nhập được. Job deploy chỉ chạy `kubectl apply` rồi kết thúc: Kubernetes **nhận** yêu cầu, nhưng pod mới sập liên tục vì thiếu biến `PAYMENT_API_URL`. Biến này được thêm vào staging bằng tay ba tuần trước, và không ai nhớ thêm ở production. Người trực tìm nút quay lui thì thấy pipeline chỉ biết đi tới. Khi nhìn lại, bước phê duyệt trước production có người bấm, nhưng trung bình bấm sau 11 giây. Tự động deploy không khó. Khó là biết nó **đã thành công chưa**, và làm gì khi câu trả lời là chưa.

## 🎯 Mục tiêu

- Xác định cần những **môi trường** nào, và chúng nên giống nhau ở điểm nào.
- Tách **cấu hình** khỏi artifact; phát hiện thiếu cấu hình **trước** production.
- Dùng **GitHub Environments**: secret riêng, giới hạn nhánh, phê duyệt.
- Viết deploy biết **chờ và kiểm chứng**: rollout, smoke test.
- **Quay lui** tự động và bằng tay; biết khi nào quay lui không được.
- Tạo **môi trường tạm** cho pull request.

## 🧰 Chuẩn bị

- Image theo digest ở [bài 7](07-artifacts-versioning-release.md), OIDC ở [bài 8](08-pipeline-security.md), `concurrency` ở [bài 4](04-github-actions-advanced.md).
- [Kubernetes bài 3: Deployment](../04-kubernetes/03-deployment.md), [bài 9: Probes](../04-kubernetes/09-probes-resources-autoscaling.md).

Bài này dùng cách deploy **đẩy** (pipeline gọi vào cluster). [Bài 12](12-gitops-promotion.md) chuyển sang GitOps, nơi cluster tự kéo về. Mọi ý về cấu hình, kiểm chứng và quay lui đều giữ nguyên.

---

## 📚 Lý thuyết

### 1. Cần bao nhiêu môi trường?

| Môi trường | Trả lời câu hỏi | Deploy khi |
|---|---|---|
| **Pull request** (tạm) | Thay đổi này chạy đúng không? | Mở pull request |
| **Staging** | Các phần ghép lại có chạy không? Deploy có trơn không? | Mỗi lần merge, tự động |
| **Production** | Khách có dùng được không? | Sau staging |

Mỗi môi trường sống lâu là một khoản chi phí: tiền máy, và công giữ cho nó giống production. Chuỗi `dev → test → sit → uat → staging → production` thường nói lên cơ cấu tổ chức nhiều hơn nhu cầu kỹ thuật. Trước khi thêm một môi trường, hãy hỏi nó bắt được lỗi gì mà môi trường trước **không** bắt được.

**Staging không bao giờ giống hẳn production**: ít dữ liệu, ít tải, đối tác dùng bản thử. Vì vậy cần cả hai:
- Giữ giống nhau ở chỗ quyết định: **cùng image, cùng manifest, cùng phiên bản** database và Kubernetes, cùng cách deploy.
- Chấp nhận phần còn lại chỉ biết được trên production, và làm cho việc đó an toàn bằng canary, feature flag ([bài 11](11-deployment-strategies.md)).

### 2. Cấu hình

| Loại | Ví dụ | Nằm ở |
|---|---|---|
| Giống nhau ở mọi nơi | Tên topic, timeout mặc định | Trong code |
| Khác theo môi trường | URL, số replica, mức log | Git, theo môi trường (Kustomize overlay, Helm values) |
| Bí mật | Mật khẩu | Kho bí mật; Git chỉ chứa **tham chiếu** |
| Đổi lúc đang chạy | Feature flag | Hệ thống flag |

Chọn Git cho hai hàng giữa thì sự cố trong Bối cảnh sẽ hiện ra ngay trong diff của pull request: thêm biến ở staging mà thiếu ở production.

**Hỏng sớm khi thiếu cấu hình.** Ứng dụng phải từ chối khởi động, với thông báo nói rõ thiếu gì, thay vì chạy lên rồi lỗi ở request đầu tiên của khách:

```java
@Validated
@ConfigurationProperties("payment")
public record PaymentProperties(@NotNull URI apiUrl, @NotNull Duration timeout) {}
```

```csharp
builder.Services.AddOptions<PaymentOptions>()
    .BindConfiguration("Payment")
    .ValidateDataAnnotations()
    .ValidateOnStart();
```

Kết hợp với rolling update, pod mới không sẵn sàng thì pod cũ vẫn phục vụ, và khách không thấy gì.

**So cấu hình giữa các môi trường** ngay trong CI:

```bash
# Khóa nào có ở staging mà thiếu ở production?
keys() { kubectl kustomize "deploy/overlays/$1" | yq -r 'select(.kind == "ConfigMap") | .data | keys | .[]' | sort -u; }
diff <(keys staging) <(keys production) || { echo "::error::Khóa cấu hình lệch giữa staging và production"; exit 1; }
```

### 3. GitHub Environments

Khai báo `environment: production` ở job thì job đó:
- Chỉ chạy khi qua được các **quy tắc bảo vệ**: nhánh cho phép, người duyệt, thời gian chờ.
- Đọc được secret và biến **riêng** của environment đó. Trước khi được duyệt thì không đọc được.
- Mang `environment:production` trong token OIDC, để phía cloud ràng buộc ([bài 8](08-pipeline-security.md), mục 3).
- Để lại lịch sử deploy trên trang repo.

| Quy tắc | Lưu ý |
|---|---|
| **Giới hạn nhánh** | Luôn đặt: production chỉ nhận `main`. Không có dòng này thì ai push được nhánh là deploy được |
| **Người duyệt** | Tối đa 6 người hoặc nhóm, chỉ cần **một** người bấm. Bật "prevent self-review" |
| Thời gian chờ | Để staging "ngấm" một lúc |

> **Kiểm tra gói của bạn.** Với repo **riêng tư**, người duyệt và thời gian chờ cần GitHub Enterprise; gói Pro và Team chỉ có secret theo environment và giới hạn nhánh. Repo công khai dùng được tất cả. Không có thì tách production thành workflow bấm tay (`workflow_dispatch`), hoặc dùng pull request trên repo cấu hình làm bước duyệt ([bài 12](12-gitops-promotion.md)), cách này miễn phí và để lại dấu vết tốt hơn.

### 4. Có nên bắt buộc phê duyệt?

Người bấm nút sau 11 giây không kiểm tra gì cả. Bước duyệt chỉ có ích khi người duyệt **có thông tin** và **có thể nói không**:

| Hữu ích | Hình thức |
|---|---|
| Màn hình duyệt có danh sách thay đổi, kết quả staging, cách quay lui | Chỉ có nút "Approve" |
| Quyết định về **thời điểm**: có đang sale không, ai trực | "Kiểm tra lại code", việc review đã làm |
| Một người trong team | Ba cấp quản lý |

DORA ghi nhận rằng quy trình phê duyệt từ bên ngoài team gắn với hiệu suất giao phần mềm thấp hơn, mà không cho thấy tỉ lệ lỗi thấp hơn. Hướng đi là thay dần câu hỏi của người duyệt bằng kiểm tra tự động, cho tới khi chỉ còn câu hỏi về thời điểm.

### 5. Deploy xong nghĩa là gì?

```
kubectl apply trả về 0        → API server đã LƯU yêu cầu. Chưa có gì chạy
rollout status thành công     → pod mới qua readiness probe
smoke test đạt                → đúng phiên bản, đường đi chính hoạt động qua cổng thật
metric ổn sau N phút          → khách thật dùng được
```

Pipeline của bookstore dừng ở dòng đầu. Tối thiểu phải tới dòng thứ ba.

**Smoke test** là kiểm tra nhanh sau khi deploy, không phải chạy lại bộ test:
- Đi qua **địa chỉ thật** (ingress, TLS, DNS), không gọi thẳng vào pod.
- Kiểm tra **đúng phiên bản** đang trả lời. Nếu không, bạn có thể đang test bản cũ.
- Chạm một đường đi quan trọng và các phụ thuộc: đăng nhập, xem sách, đọc giỏ hàng.
- Xong trong khoảng một phút. Chạy được trên production: chỉ đọc, hoặc dùng tài khoản thử được đánh dấu để không lẫn vào doanh thu.

### 6. Quay lui

| Cách | Tốc độ | Khi nào |
|---|---|---|
| Tắt feature flag | Vài giây | Lỗi nằm sau flag |
| `kubectl rollout undo` | Dưới một phút | Vừa deploy xong, tự động |
| Deploy lại digest cũ | Vài phút | Phát hiện muộn |
| Sửa rồi đi tới | Lâu nhất | Quay lui không an toàn |

`rollout undo` đưa **mẫu pod** về bản trước. Nó chỉ mang theo cấu hình cũ nếu ConfigMap có tên **gắn với nội dung**; Kustomize `configMapGenerator` tự thêm hậu tố hash để làm việc này. ConfigMap tên cố định thì image cũ sẽ chạy với cấu hình mới.

**Khi nào không quay lui được?** Khi thế giới đã đổi theo bản mới: migration đã bỏ cột, message định dạng mới đã nằm trong queue, khách đã nhận email. Cách phòng là làm mọi thay đổi tương thích với bản liền trước ([bài 10](10-database-migrations.md)). Quy tắc dễ nhớ: **bản N và bản N−1 phải chạy được cùng lúc.** Rolling update dù sao cũng bắt chúng làm vậy.

---

## 💻 Code

### Cấu trúc cấu hình

```
deploy/
├── base/
│   ├── deployment.yaml          image: order-service      (tên giả, overlay thay)
│   ├── service.yaml
│   └── kustomization.yaml
└── overlays/
    ├── staging/kustomization.yaml
    └── production/kustomization.yaml
```

```yaml
# deploy/overlays/production/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: production
resources: [../../base]
replicas:
  - { name: order-service, count: 6 }
configMapGenerator:                         # tên có hậu tố hash: đổi cấu hình là có rollout mới
  - name: order-config
    literals:
      - PAYMENT_API_URL=https://pay.example.com/v2
      - LOG_LEVEL=INFO
```

### Smoke test

```bash
#!/usr/bin/env bash
# scripts/smoke.sh <base-url> <commit-sha>
set -euo pipefail
base="${1%/}"; expected="$2"
curl_=(curl --silent --show-error --max-time 5)

# 1. Chờ ĐÚNG phiên bản trả lời: 5 lần liên tiếp, vì bản cũ còn có thể đang nhận traffic
streak=0
for _ in $(seq 1 60); do
  if "${curl_[@]}" --fail "$base/version" 2>/dev/null | grep -qF "$expected"; then
    streak=$((streak + 1)); [ "$streak" -ge 5 ] && break
  else
    streak=0
  fi
  sleep 1
done
[ "$streak" -ge 5 ] || { echo "::error::$base chưa phục vụ phiên bản $expected"; exit 1; }

# 2. Đường đi chính: chạy hết rồi mới kết luận, để thấy mọi chỗ hỏng cùng lúc
failed=0
check() {                                   # check <mã mong đợi> <đường dẫn>
  local code
  code=$("${curl_[@]}" --output /dev/null --write-out '%{http_code}' "$base$2" || true)
  if [ "$code" = "$1" ]; then echo "✔ $2 → $code"; else echo "::error::$2 → $code, cần $1"; failed=1; fi
}
check 200 /health/ready
check 200 "/api/books?size=1"
check 401 /api/orders                       # phải BỊ TỪ CHỐI khi chưa đăng nhập
exit "$failed"
```

Dòng cuối cùng của phần kiểm tra là loại hay bị quên: một cấu hình bảo mật hỏng làm mọi thứ "chạy được" quá dễ dàng.

### Deploy dùng chung cho mọi môi trường

```yaml
# .github/workflows/deploy.yml
name: deploy
on:
  workflow_call:
    inputs:
      environment: { type: string, required: true }        # staging | production
      image:       { type: string, required: true }        # ghcr.io/...@sha256:...
      url:         { type: string, required: true }

permissions: {}

jobs:
  deploy:
    runs-on: ubuntu-24.04
    timeout-minutes: 20
    environment:
      name: ${{ inputs.environment }}
      url: ${{ inputs.url }}
    concurrency:
      group: deploy-${{ inputs.environment }}
      cancel-in-progress: false                            # không bao giờ giết giữa chừng (bài 4)
    permissions:
      contents: read
      packages: read
      id-token: write
    defaults:
      run: { shell: bash }
    env:
      ENVIRONMENT: ${{ inputs.environment }}
      IMAGE: ${{ inputs.image }}
      URL: ${{ inputs.url }}
    steps:
      - uses: actions/checkout@v7
        with: { persist-credentials: false }

      - name: Kiểm tra nguồn gốc image
        env: { GH_TOKEN: '${{ github.token }}' }
        run: |
          echo "$GH_TOKEN" | docker login ghcr.io -u "$GITHUB_ACTOR" --password-stdin
          bash scripts/verify-image.sh "$IMAGE"            # bài 8

      - uses: aws-actions/configure-aws-credentials@v6
        with:
          role-to-assume: ${{ vars.DEPLOY_ROLE_ARN }}      # biến riêng của từng environment
          aws-region: ${{ vars.AWS_REGION }}
      - run: aws eks update-kubeconfig --name "$CLUSTER"
        env: { CLUSTER: '${{ vars.EKS_CLUSTER }}' }

      - name: Áp dụng
        id: apply
        run: |
          # Ghi lại revision đang chạy TRƯỚC khi đổi, để quay về đúng nó. Rỗng nếu là lần deploy đầu tiên
          before=$(kubectl -n "$ENVIRONMENT" get deployment/order-service --ignore-not-found \
            -o jsonpath='{.metadata.annotations.deployment\.kubernetes\.io/revision}')
          echo "before=$before" >> "$GITHUB_OUTPUT"
          cd "deploy/overlays/$ENVIRONMENT"
          kustomize edit set image "order-service=$IMAGE"
          kubectl diff -k . || [ $? -eq 1 ]                # 1 = có khác biệt; lớn hơn 1 = lỗi thật
          kubectl apply -k .

      - name: Chờ rollout
        run: kubectl -n "$ENVIRONMENT" rollout status deployment/order-service --timeout=5m

      - name: Smoke test
        run: bash scripts/smoke.sh "$URL" "$GITHUB_SHA"

      - name: Quay lui
        if: ${{ failure() && steps.apply.outputs.before != '' }}
        env: { BEFORE: '${{ steps.apply.outputs.before }}' }
        run: |
          kubectl -n "$ENVIRONMENT" get pods -l app=order-service -o wide
          kubectl -n "$ENVIRONMENT" logs -l app=order-service --tail=50 --prefix || true
          kubectl -n "$ENVIRONMENT" rollout undo deployment/order-service --to-revision="$BEFORE"
          kubectl -n "$ENVIRONMENT" rollout status deployment/order-service --timeout=5m
          echo "::error::Đã quay lui $ENVIRONMENT về bản trước"
```

- Lưu log và trạng thái pod **trước khi** quay lui, vì sau đó bằng chứng biến mất.
- Quay về **revision đã ghi lại**, không dùng `rollout undo` trống. Nếu `kubectl apply` hỏng trước khi đổi gì, `undo` trống sẽ lùi về bản cũ hơn nữa; còn `--to-revision` trỏ tới bản đang chạy thì không làm gì cả.
- Job vẫn **đỏ** sau khi quay lui thành công. Dịch vụ thì ổn, nhưng lần phát hành này thất bại và phải có người biết.
- `kubectl diff` in ra đúng những gì sắp đổi, kể cả thay đổi do ai đó sửa tay trên cluster.
- Vai trò trên AWS chỉ được quyền trong **một** namespace, qua EKS access entry. Pipeline deploy không cần `cluster-admin`.

### Nối lại: staging rồi production

```yaml
# .github/workflows/release.yml
name: release
on:
  push:
    branches: [main]

permissions: {}

jobs:
  build:
    permissions: { contents: read, packages: write, id-token: write, attestations: write }
    uses: ./.github/workflows/service-release.yml          # bài 8
    with: { name: order-service, path: services/order }

  staging:
    needs: build
    permissions: { contents: read, packages: read, id-token: write }
    uses: ./.github/workflows/deploy.yml
    with:
      environment: staging
      image: ${{ needs.build.outputs.image }}
      url: https://staging.bookstore.example

  production:
    needs: [build, staging]                                # chỉ khi staging đã qua smoke test
    permissions: { contents: read, packages: read, id-token: write }
    uses: ./.github/workflows/deploy.yml
    with:
      environment: production
      image: ${{ needs.build.outputs.image }}              # CÙNG digest
      url: https://bookstore.example
```

**Hai lần merge sát nhau** thì sao? Với `concurrency` theo môi trường, lần sau chờ lần trước. Nhưng bước duyệt production có thể khiến một bản **cũ** được duyệt sau bản mới. Thêm một bước đầu job production: so commit của mình với `main`, nếu production đang chạy bản mới hơn thì dừng.

### Quay lui bằng tay

```yaml
# .github/workflows/rollback.yml
name: rollback
on:
  workflow_dispatch:
    inputs:
      image: { description: 'Image kèm digest của bản muốn quay về', required: true }
      sha: { description: 'Commit của bản đó', required: true }
      reason: { description: 'Lý do', required: true }
```

Phần còn lại giống `deploy.yml`, chỉ khác smoke test nhận `sha` từ người nhập. Điều quan trọng là nó đi **cùng đường** với deploy thường: cùng kiểm tra, cùng lịch sử, không ai phải nhớ lệnh lúc 2 giờ sáng. Nút này cần được bấm thử định kỳ ([bài 7](07-artifacts-versioning-release.md)).

---

## 📚 Môi trường tạm cho pull request

Mỗi pull request có namespace và địa chỉ riêng, ví dụ `pr-482.preview.bookstore.example`. Người review và người thiết kế xem được sản phẩm thật thay vì đọc diff.

| Việc | Cách làm |
|---|---|
| Tạo | Event `opened`, `synchronize`: build image tag `pr-482`, áp dụng overlay `preview` vào namespace `pr-482` |
| Dữ liệu | PostgreSQL nhỏ trong namespace, chạy migration rồi nạp **dữ liệu mẫu**. Không bao giờ chép dữ liệu khách |
| Phụ thuộc | Trỏ vào service dùng chung ở staging, hoặc bản giả lập |
| Dọn | Event `closed` xóa namespace, **và** job hằng đêm xóa namespace của pull request đã đóng |
| Giới hạn | `ResourceQuota`, số môi trường tối đa, tự tắt sau 3 ngày không có commit |

Job dọn hằng đêm không thừa: event `closed` có thể lỡ khi workflow lỗi, và namespace mồ côi sẽ âm thầm tính tiền.

> ⚠️ Chỉ tạo môi trường cho pull request từ **nhánh trong repo**. Với pull request từ fork, bạn sẽ chạy code của người lạ trong cluster của mình ([bài 8](08-pipeline-security.md), mục 6). Và cluster preview nên tách hẳn khỏi cluster production.

---

## 🛒 Áp dụng vào bookstore

| Sự cố | Sửa |
|---|---|
| Pipeline xanh, pod sập | `rollout status` và smoke test kiểm tra đúng phiên bản |
| Thiếu biến ở production | Cấu hình trong Git; CI so khóa giữa các overlay; ứng dụng từ chối khởi động khi thiếu |
| Không có nút quay lui | Tự động khi smoke test đỏ; `rollback.yml` cho phát hiện muộn |
| Duyệt sau 11 giây | Màn hình duyệt có danh sách commit và link dashboard; thay đổi chỉ sửa tài liệu và test không cần duyệt |

**Danh sách trước khi một service được tự động lên production:**
- [ ] Readiness probe kiểm tra điều có ý nghĩa, và liveness **không** phụ thuộc database
- [ ] Endpoint trả về commit SHA
- [ ] Smoke test dưới một phút, đã thử cho đỏ
- [ ] Quay lui đã chạy thật trên staging
- [ ] Cảnh báo về tỉ lệ lỗi và độ trễ, có người nhận
- [ ] Bản N−1 chạy được với database của bản N

**Deploy chiều thứ Sáu?** Nếu câu trả lời là "sợ", hãy xem danh sách trên thiếu dòng nào. Cấm deploy cuối tuần chữa triệu chứng, và dồn thay đổi vào sáng thứ Hai. Nhưng khi không có ai trực thì đừng deploy, dù là thứ mấy.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Dừng ở `kubectl apply` | Xanh giả | `rollout status` + smoke test |
| Smoke test không kiểm tra phiên bản | Đang test bản cũ | So commit SHA |
| Sửa tay trên cluster | Lệch dần, lần deploy sau ghi đè | Mọi thay đổi qua Git |
| Environment không giới hạn nhánh | Nhánh bất kỳ lên production | Chỉ `main` |
| ConfigMap tên cố định | Quay lui image nhưng cấu hình vẫn mới | Hậu tố hash |
| Quay lui xong job báo xanh | Không ai biết lần deploy đã hỏng | Giữ đỏ, gửi thông báo |
| Chép database production về staging | Lộ dữ liệu khách | Dữ liệu tổng hợp hoặc đã ẩn danh |
| Pipeline có `cluster-admin` | Một lỗi ảnh hưởng cả cluster | Quyền theo namespace |
| Môi trường preview không có hạn | Chi phí tăng âm thầm | Tự xóa, quota |

---

## 💼 Câu hỏi phỏng vấn

**1. Làm sao biết một lần deploy đã thành công?**
<details><summary>Đáp án</summary>

Không dựa vào việc lệnh deploy trả về thành công. Chờ rollout hoàn tất với pod mới qua readiness, rồi chạy smoke test qua địa chỉ thật để xác nhận đúng phiên bản đang phục vụ và đường đi chính hoạt động, sau đó theo dõi tỉ lệ lỗi và độ trễ trong vài phút. Thất bại ở bước nào thì quay lui tự động và báo người trực.
</details>

**2. Bạn quản lý khác biệt cấu hình giữa các môi trường thế nào?**
<details><summary>Đáp án</summary>

Cùng một image; phần khác biệt không nhạy cảm nằm trong Git theo từng môi trường bằng Kustomize hoặc Helm values; bí mật nằm trong kho bí mật và chỉ được tham chiếu. CI so tập khóa giữa các môi trường, ứng dụng kiểm tra cấu hình lúc khởi động và từ chối chạy khi thiếu. Không sửa tay trên môi trường.
</details>

**3. Khi nào không thể quay lui, và phòng thế nào?**
<details><summary>Đáp án</summary>

Khi bản mới đã thay đổi trạng thái mà bản cũ không hiểu: schema đã bỏ cột, message hoặc dữ liệu định dạng mới, hoặc tác dụng phụ ra bên ngoài. Phòng bằng cách giữ tương thích giữa bản N và N−1, thay đổi schema theo expand–contract, tách việc bật tính năng bằng feature flag. Nếu đã lỡ thì phải sửa và đi tới.
</details>

**4. Bước phê duyệt thủ công có nên có không?**
<details><summary>Đáp án</summary>

Chỉ khi người duyệt có thông tin và thẩm quyền từ chối, thường là về thời điểm phát hành. Duyệt hình thức làm chậm, dồn thay đổi thành gói lớn và không giảm lỗi. Nên chuyển dần các câu hỏi của người duyệt thành kiểm tra tự động, và phân loại thay đổi theo rủi ro để thay đổi nhỏ đi thẳng.
</details>

**5. Môi trường tạm cho pull request mang lại gì, rủi ro gì?**
<details><summary>Đáp án</summary>

Cho phép xem và test thay đổi trong môi trường gần thật trước khi merge, không tranh nhau staging. Rủi ro: chi phí nếu không tự dọn, lộ dữ liệu nếu dùng dữ liệu thật, và chạy code không tin cậy nếu áp dụng cho pull request từ fork. Cần namespace riêng, quota, dữ liệu mẫu, tự xóa khi đóng và quét dọn định kỳ.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Viết `smoke.sh` cho một service của bạn. Chạy nó với SHA sai và với một endpoint hỏng để thấy nó đỏ đúng cách.
2. Tạo environment `production` chỉ nhận nhánh `main`; thử deploy từ nhánh khác và đọc thông báo.

**Trung bình**
3. Dựng kind, deploy một image có readiness luôn thất bại. So kết quả của pipeline khi có và không có `rollout status`; xác nhận pod cũ vẫn phục vụ trong lúc đó.
4. Tái hiện lỗi quay lui với ConfigMap tên cố định, rồi sửa bằng `configMapGenerator`.

**Nâng cao**
5. Hoàn thiện `release.yml` với hai environment trên kind. Đẩy một bản có smoke test đỏ và đo thời gian từ lúc hỏng tới lúc bản cũ phục vụ lại.
6. Dựng môi trường preview cho pull request: namespace riêng, PostgreSQL, dữ liệu mẫu, bình luận địa chỉ vào pull request, tự xóa khi đóng, và job dọn hằng đêm.

---

## 🔗 Tài liệu tham khảo

- GitHub Docs: [Deployments and environments](https://docs.github.com/en/actions/reference/workflows-and-actions/deployments-and-environments)
- [The Twelve-Factor App: Config](https://12factor.net/config) · [Dev/prod parity](https://12factor.net/dev-prod-parity)
- [DORA: Streamlining change approval](https://dora.dev/capabilities/streamlining-change-approval/) · [Deployment automation](https://dora.dev/capabilities/deployment-automation/)
- [Kustomize: configMapGenerator](https://kubectl.docs.kubernetes.io/references/kustomize/kustomization/configmapgenerator/) · [kubectl rollout](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_rollout/)
- Liên quan trong repo: [Kubernetes bài 14: GitOps & CI/CD](../04-kubernetes/14-gitops-cicd.md) · [Spring bài 17: Deploy to cloud](../02-spring-boot/17-deploy-to-cloud.md) · [ASP.NET Core bài 16](../08-aspnet-core/16-deploy-cloud.md)
