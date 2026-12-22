# Bài 12: GitOps & quảng bá bản phát hành ⭐

> Chuyên đề: CI/CD · [← Bài trước](11-deployment-strategies.md) · [Roadmap](ROADMAP.md) · [Bài sau →](13-gitlab-jenkins.md)

> **Bối cảnh:** Trong một sự cố lúc nửa đêm, người trực của bookstore chạy `kubectl set env` để tăng connection pool. Trang web hồi phục. Ba ngày sau, một lần deploy bình thường ghi đè giá trị đó, và sự cố lặp lại đúng y như cũ; không ai hiểu vì sao "chẳng ai đổi gì". Khi kiểm tra, họ thấy production khác với Git ở 14 chỗ. Tuần kế tiếp team chuyển sang GitOps, và quảng bá lên production bằng cách **copy cả thư mục** staging sang. Image được cập nhật đúng. Đi kèm theo nó là địa chỉ cổng thanh toán thử nghiệm: trong 12 phút, khách đặt hàng mà không bị trừ tiền. GitOps làm cho Git thành sự thật. Bài này nói về việc giữ cho sự thật đó **đúng**.

## 🎯 Mục tiêu

- Hiểu GitOps thay đổi gì so với deploy đẩy ở [bài 9](09-environments-deployment.md), và khi nào **chưa** cần.
- Tổ chức repo cấu hình để thấy rõ **cái gì khác nhau** giữa các môi trường.
- **Quảng bá** đúng thứ cần quảng bá (digest), không kéo theo cấu hình của môi trường khác.
- Dùng pull request làm bước phê duyệt; quay lui bằng `git revert`.
- Gắn migration, smoke test và secret vào luồng GitOps.
- Xử lý **lệch** (drift) và sự cố khẩn cấp.

## 🧰 Chuẩn bị

- [Kubernetes bài 14: GitOps & CI/CD](../04-kubernetes/14-gitops-cicd.md): cài Argo CD, `Application`, sync, self-heal, `ApplicationSet`. Bài này bắt đầu từ chỗ đó dừng lại.
- Digest ở [bài 7](07-artifacts-versioning-release.md), migration ở [bài 10](10-database-migrations.md), Argo Rollouts ở [bài 11](11-deployment-strategies.md).

---

## 📚 Lý thuyết

### 1. Đẩy và kéo

```
Đẩy (bài 9)   pipeline ──có quyền vào cluster──▶ kubectl apply ──▶ cluster
Kéo (GitOps)  pipeline ──ghi vào──▶ Git ◀──theo dõi── Argo CD (nằm trong cluster) ──▶ cluster
```

| | Đẩy | Kéo |
|---|---|---|
| Quyền vào production | Pipeline giữ | **Không ai ở ngoài** cluster giữ |
| Ai đó sửa tay | Không biết, tới lần deploy sau | Phát hiện, tự sửa về |
| "Production đang chạy gì?" | Xem log pipeline | Đọc Git |
| Dựng lại cluster | Chạy lại nhiều pipeline | Trỏ Argo CD vào repo |
| Phức tạp | Ít | Thêm một hệ thống phải vận hành |
| Kết quả deploy | Có ngay trong pipeline | Bất đồng bộ, phải hỏi riêng |

**Khi nào chưa cần GitOps?** Vài service, một cluster, một team: workflow ở bài 9 là đủ, miễn mọi cấu hình đã nằm trong Git. GitOps đáng giá khi có nhiều service, nhiều cluster, hoặc phải chứng minh ai đã đổi gì.

### 2. Repo cấu hình

Tách khỏi repo code, vì hai lý do: thay đổi cấu hình không cần build lại, và quyền sửa production khác với quyền sửa code. Nó cũng tránh vòng lặp "CI commit → kích hoạt CI".

```
shop-config/
├── services/order-service/
│   ├── base/                      thứ GIỐNG nhau ở mọi môi trường
│   └── envs/
│       ├── staging/
│       │   ├── kustomization.yaml     chỉ phần KHÁC: replicas, URL, tài nguyên
│       │   └── release/               thứ ĐƯỢC QUẢNG BÁ
│       │       ├── kustomization.yaml    kind: Component, chứa image@digest
│       │       └── release.json          commit, thời gian, link pipeline
│       └── production/
│           ├── kustomization.yaml
│           └── release/
└── platform/                      ingress, giám sát…
```

Ý chính nằm ở thư mục `release/`: **tách thứ di chuyển giữa các môi trường khỏi thứ ở yên tại chỗ.** Quảng bá nghĩa là chép đúng thư mục đó, và địa chỉ cổng thanh toán không có đường nào đi theo.

```yaml
# envs/staging/release/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1alpha1
kind: Component
images:
  - name: order-service
    newName: ghcr.io/bookstore/order-service
    digest: sha256:9f2c1ab4…
configMapGenerator:                     # cấu hình đi CÙNG phiên bản, giống nhau ở mọi môi trường
  - name: order-release
    literals: [FEATURE_SCHEMA=7]
```

```yaml
# envs/production/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: production
resources: [../../base]
components: [./release]
replicas:
  - { name: order-service, count: 6 }
configMapGenerator:
  - name: order-config
    literals: [PAYMENT_API_URL=https://pay.example.com/v2]
```

**Mỗi môi trường một thư mục, không phải một nhánh.** Nhánh theo môi trường trông gọn, nhưng quảng bá thành merge, merge kéo theo mọi khác biệt, và hai nhánh lệch nhau dần tới mức không ai dám merge.

### 3. Ba loại thay đổi, ba con đường

| Loại | Ví dụ | Đường đi |
|---|---|---|
| **Phiên bản** | Digest mới | Staging tự động → production bằng pull request do máy mở |
| **Cấu hình riêng** | Tăng replica ở production | Pull request vào đúng môi trường đó |
| **Phần chung** (`base/`) | Đổi probe, thêm sidecar | ⚠️ Có hiệu lực ở **mọi** môi trường cùng lúc |

Hàng cuối là chỗ GitOps hay làm người ta bất ngờ: sửa `base/` rồi merge là production nhận ngay, không qua staging. Ba cách xử lý, từ đơn giản tới chắc chắn:
1. Đưa thay đổi vào overlay staging trước, ổn rồi mới chuyển vào `base/`.
2. Production trỏ `targetRevision` vào một tag hoặc commit, staging theo `main`.
3. **Rendered manifests**: CI chạy `kustomize build`, commit YAML cuối cùng cho từng môi trường. Người review thấy đúng thứ sẽ áp dụng, và thay đổi ở `base/` hiện thành diff của từng môi trường.

Tối thiểu, hãy cho CI bình luận diff của manifest đã render vào pull request.

### 4. Phê duyệt là một pull request

Pull request trên repo cấu hình trả lời đúng những câu người duyệt cần hỏi: phiên bản nào tới phiên bản nào, gồm những commit gì, staging đã chạy nó bao lâu. Nó để lại dấu vết vĩnh viễn, và không cần gói GitHub trả phí ([bài 9](09-environments-deployment.md), mục 3).

Phân quyền bằng CODEOWNERS trên `envs/production/`. Muốn tự động hoàn toàn thì bật auto-merge khi các check đạt; con người vẫn dừng được bằng cách đóng pull request.

### 5. Secret

Git giữ mọi thứ, trừ giá trị bí mật:

| Cách | Trong Git có | Nhận xét |
|---|---|---|
| **External Secrets Operator** | Tham chiếu: "lấy `order/db` từ Vault" | Xoay khóa không cần commit. Mặc định nên chọn |
| Sealed Secrets | Bản mã hóa, chỉ cluster đó giải được | Không cần kho bí mật; mất khóa của controller là mất hết |
| SOPS | Bản mã hóa bằng KMS hoặc age | Xem được diff từng khóa; cần plugin cho Argo CD |

Đổi secret ở kho bên ngoài **không** làm pod khởi động lại. Pod đọc biến môi trường lúc khởi động sẽ dùng mật khẩu cũ cho tới lần deploy sau. Dùng công cụ như Reloader, hoặc mount secret thành file và cho ứng dụng đọc lại.

### 6. Lệch và sửa khẩn cấp

Với `selfHeal: true`, Argo CD đưa mọi thứ sửa tay về như trong Git, thường trong vài giây. Điều đó tốt, trừ lúc 2 giờ sáng khi bạn *cần* sửa tay.

Quy trình khẩn cấp phải có **trước** khi cần:
1. Cách nhanh nhất thường vẫn là Git: revert hoặc sửa một dòng, merge bằng quyền khẩn cấp có ghi nhật ký.
2. Nếu Git hoặc CI đang hỏng: tắt tự đồng bộ của **đúng một** Application, sửa tay, ghi lại đã sửa gì.
3. Trước khi hết ca: đưa thay đổi vào Git, bật lại tự đồng bộ. Cảnh báo khi một Application `OutOfSync` quá 1 giờ bắt được những lần quên.

Một số trường **được phép** khác Git vì controller khác quản lý, điển hình là `replicas` khi có HPA. Đừng khai báo `replicas` trong manifest, hoặc thêm vào `ignoreDifferences`. Nếu không, Argo CD và HPA sẽ giành nhau, và số pod nhảy liên tục.

---

## 💻 Code

### Từ build tới staging

Bước cuối của pipeline code không deploy gì. Nó ghi một phiên bản vào repo cấu hình:

```bash
#!/usr/bin/env bash
# shop-config/scripts/set-release.sh <service> <env> <image@sha256:...> <commit> <link>
set -euo pipefail
service="$1" env="$2" image="$3" commit="$4" run="$5"
[[ "$image" =~ ^[^@[:space:]]+@sha256:[0-9a-f]{64}$ ]] || { echo "Cần image kèm digest: $image" >&2; exit 1; }

dir="services/$service/envs/$env/release"
NAME="$service" IMG="${image%@*}" DIGEST="${image#*@}" yq -i '
  (.images[] | select(.name == strenv(NAME))) |= {
    "name": strenv(NAME), "newName": strenv(IMG), "digest": strenv(DIGEST)
  }' "$dir/kustomization.yaml"

jq -n --arg image "$image" --arg commit "$commit" --arg run "$run" --arg at "$(date -u +%FT%TZ)" \
  '{$image, $commit, $run, $at}' > "$dir/release.json"

# yq im lặng nếu không tìm thấy tên image: kiểm tra lại kết quả.
# Ghi ra file rồi mới grep: "kustomize | grep -q" cùng pipefail có thể báo hỏng nhầm (SIGPIPE)
kustomize build "services/$service/envs/$env" > /tmp/rendered.yaml
grep -qF "$image" /tmp/rendered.yaml \
  || { echo "::error::$image không có trong manifest cuối cùng" >&2; exit 1; }
```

```yaml
  # trong release.yml của repo code, thay cho job "staging" ở bài 9
  to-staging:
    needs: build
    runs-on: ubuntu-24.04
    timeout-minutes: 10
    concurrency: { group: shop-config-staging, cancel-in-progress: false }
    permissions: {}
    steps:
      - id: app
        uses: actions/create-github-app-token@v3
        with:
          client-id: ${{ vars.CONFIG_APP_CLIENT_ID }}
          private-key: ${{ secrets.CONFIG_APP_KEY }}
          repositories: shop-config                    # token chỉ dùng được cho repo này
          permission-contents: write
      - uses: actions/checkout@v7
        with:
          repository: bookstore/shop-config
          token: ${{ steps.app.outputs.token }}
      - shell: bash
        env:
          IMAGE: ${{ needs.build.outputs.image }}
          RUN: ${{ github.server_url }}/${{ github.repository }}/actions/runs/${{ github.run_id }}
        run: |
          git config user.name "release-bot"
          git config user.email "release-bot@users.noreply.github.com"
          for attempt in 1 2 3 4 5; do                 # service khác cũng đang đẩy vào repo này
            git fetch -q origin main && git reset -q --hard origin/main
            bash scripts/set-release.sh order-service staging "$IMAGE" "$GITHUB_SHA" "$RUN"
            git commit -qam "order-service: ${GITHUB_SHA::8} lên staging" || { echo "Không có gì đổi"; exit 0; }
            git push -q origin HEAD:main && exit 0
            sleep $((attempt * 2))
          done
          echo "::error::Không đẩy được sau 5 lần"; exit 1
```

Vòng lặp **làm lại từ đầu** trên bản `main` mới nhất, thay vì `git pull --rebase`. Thay đổi được tính lại nên không bao giờ có xung đột phải giải.

### Staging đã ổn chưa?

Đây là khác biệt lớn nhất so với deploy đẩy: `git push` xong không có nghĩa là đã deploy. Có hai chỗ để kiểm tra.

**Trong cluster**, bằng hook của Argo CD:

```yaml
# base/hooks.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: order-migrate                                    # kustomize không nhận generateName
  annotations:
    argocd.argoproj.io/hook: PreSync                    # chạy TRƯỚC khi áp dụng phần còn lại
    argocd.argoproj.io/hook-delete-policy: BeforeHookCreation
spec:
  backoffLimit: 0
  activeDeadlineSeconds: 900
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: migrate
          image: order-service                          # kustomize thay bằng digest
          args: ["--migrate-only"]
          envFrom: [{ secretRef: { name: order-migrator } }]
---
apiVersion: batch/v1
kind: Job
metadata:
  name: order-smoke
  annotations:
    argocd.argoproj.io/hook: PostSync                   # chạy khi mọi tài nguyên đã Healthy
    argocd.argoproj.io/hook-delete-policy: BeforeHookCreation
spec:
  backoffLimit: 1
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: smoke
          image: order-service
          command: ["/app/smoke.sh"]
          envFrom: [{ configMapRef: { name: order-config } }]
```

Migration hỏng thì `PreSync` thất bại và **không có gì khác được áp dụng**, đúng như bài 10 đòi hỏi. Job không sửa được sau khi tạo, nên `BeforeHookCreation` xóa Job của lần trước để tên cố định dùng lại được. Lưu ý: hook `PreSync` chạy trước khi Secret và ConfigMap của lần đồng bộ này được tạo. Ở lần cài đầu tiên, `order-migrator` phải có sẵn, hoặc được đặt ở một Application chạy trước.

**Từ bên ngoài**, chờ đúng phiên bản xuất hiện trước khi mở pull request production: chạy lại `smoke.sh` ở [bài 9](09-environments-deployment.md), vốn đã chờ đúng commit SHA. Nó không cần quyền vào cluster.

### Quảng bá lên production

```bash
#!/usr/bin/env bash
# shop-config/scripts/promote.sh <service> <từ> <tới>
set -euo pipefail
service="$1" from="$2" to="$3"
src="services/$service/envs/$from/release"; dst="services/$service/envs/$to/release"

[ "$from" != "$to" ] || { echo "Hai môi trường trùng nhau" >&2; exit 1; }
if diff -rq "$src" "$dst" >/dev/null; then echo "$to đã chạy bản này"; exit 0; fi

rm -rf "${dst:?}"; cp -r "$src" "$dst"                  # CHỈ thư mục release/

want=$(jq -r .image "$src/release.json")
kustomize build "services/$service/envs/$to" > /tmp/rendered.yaml
grep -qF "$want" /tmp/rendered.yaml || { echo "::error::manifest $to không chứa $want" >&2; exit 1; }

# Chốt chặn cuối: production không được chứa dấu vết của môi trường khác
if [ "$to" = production ] && grep -nEi 'staging|sandbox|\.test\b' /tmp/rendered.yaml; then
  echo "::error::Manifest production có giá trị của môi trường thử nghiệm" >&2; exit 1
fi
```

```yaml
# shop-config/.github/workflows/promote.yml
name: promote
on:
  push:
    branches: [main]
    paths: ['services/*/envs/staging/release/**']
  workflow_dispatch:
    inputs:
      service: { type: string, required: true }

permissions: {}

jobs:
  promote:
    runs-on: ubuntu-24.04
    timeout-minutes: 30
    steps:
      - id: app
        uses: actions/create-github-app-token@v3
        with:
          client-id: ${{ vars.CONFIG_APP_CLIENT_ID }}
          private-key: ${{ secrets.CONFIG_APP_KEY }}
          permission-contents: write
          permission-pull-requests: write
      - uses: actions/checkout@v7
        with: { token: '${{ steps.app.outputs.token }}', fetch-depth: 2 }
      - name: Chờ staging, rồi mở hoặc cập nhật pull request
        shell: bash
        env:
          GH_TOKEN: ${{ steps.app.outputs.token }}
          INPUT_SERVICE: ${{ inputs.service }}
        run: |
          if [ -n "$INPUT_SERVICE" ]; then services="$INPUT_SERVICE"; else
            services=$(git diff --name-only HEAD^ HEAD -- 'services/*/envs/staging/release/' | cut -d/ -f2 | sort -u)
          fi
          git config user.name "release-bot"
          git config user.email "release-bot@users.noreply.github.com"
          for s in $services; do
            [[ "$s" =~ ^[a-z0-9-]+$ && -d "services/$s" ]] || { echo "::error::Service lạ: $s"; exit 1; }
            new=$(jq -r .commit "services/$s/envs/staging/release/release.json")
            old=$(jq -r .commit "services/$s/envs/production/release/release.json")
            [ "$new" != "$old" ] || continue
            bash scripts/smoke.sh "https://staging.bookstore.example/$s" "$new"

            branch="promote/$s"
            git switch -qC "$branch" origin/main
            bash scripts/promote.sh "$s" staging production
            git add -A && git commit -qm "$s: ${new::8} lên production"
            git push -qf origin "$branch"                       # một nhánh mỗi service: bản mới thay bản cũ
            body=$(printf 'Thay đổi: https://github.com/bookstore/shop/compare/%s...%s\n\nQuay lui: revert pull request này.' "$old" "$new")
            gh pr view "$branch" --json state -q .state 2>/dev/null | grep -qx OPEN \
              && gh pr edit "$branch" --title "$s: ${new::8} lên production" --body "$body" \
              || gh pr create --head "$branch" --title "$s: ${new::8} lên production" --body "$body"
          done
```

- **Một nhánh cho mỗi service.** Mười lần merge trong ngày không tạo ra mười pull request; luôn chỉ có một, chứa bản mới nhất.
- Link `compare` cho người duyệt thấy đúng những commit sẽ lên.
- Staging cần "ngấm" một thời gian thì thêm check bắt buộc so `at` trong `release.json` với hiện tại.

### Quay lui

```bash
git revert <commit quảng bá>        # hoặc nút Revert trên pull request
```

Lịch sử của `envs/production/release/` là danh sách mọi phiên bản từng chạy, theo thứ tự:

```bash
git log --format='%h %cs %an  %s' -- services/order-service/envs/production/release
```

Dùng Argo Rollouts thì nhớ: canary thất bại sẽ tự đưa traffic về bản cũ, nhưng Git **vẫn ghi bản mới**. Hãy revert, nếu không Git đang nói sai về production.

> Nút *Rollback* trên giao diện Argo CD đòi tắt tự đồng bộ trước, và làm cluster khác Git. Chỉ dùng khi Git không truy cập được.

### Cấu hình Application cho production

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: order-service-production
  namespace: argocd
  finalizers: []                                  # xóa Application thì KHÔNG xóa tài nguyên đang chạy
spec:
  project: production
  source:
    repoURL: https://github.com/bookstore/shop-config.git
    targetRevision: main
    path: services/order-service/envs/production
  destination: { server: https://production.k8s.example, namespace: production }
  ignoreDifferences:
    - { group: apps, kind: Deployment, jsonPointers: [/spec/replicas] }      # HPA quản lý
  syncPolicy:
    automated: { prune: true, selfHeal: true, allowEmpty: false }            # không đồng bộ thành "rỗng"
    syncOptions: [RespectIgnoreDifferences=true, ServerSideApply=true]
    retry: { limit: 3, backoff: { duration: 30s, factor: 2, maxDuration: 5m } }
```

Tài nguyên mà mất đi là thảm họa (PVC, namespace, database do operator quản lý, topic Kafka) thì gắn chú thích `argocd.argoproj.io/sync-options: Prune=false,Delete=false`. Một lần đổi tên thư mục không nên có khả năng xóa dữ liệu.

---

## 🛒 Áp dụng vào bookstore

| Sự cố | Cách sửa |
|---|---|
| Sửa tay bị ghi đè sau ba ngày | Self-heal đưa về ngay, nên người sửa biết **ngay lập tức** rằng phải làm qua Git |
| 14 chỗ lệch | Đưa từng chỗ vào Git, hoặc bỏ. Bật self-heal **sau** khi hết lệch, theo từng service |
| Cấu hình staging lọt sang production | Chỉ `release/` di chuyển; script chặn các giá trị thử nghiệm |

**Một lần phát hành bây giờ:**

```
10:02 merge vào main
10:09 image đã build, ký; bot ghi vào staging
10:11 Argo CD đồng bộ: migration → rollout → smoke test
10:12 pull request "order-service: 9f2c1ab4 lên production" tự mở, kèm link các commit
10:20 người trong team đọc, approve, merge
10:21 production: migration → canary 10% → 30% → 60% → 100%
10:55 hoàn tất, hoặc đã tự quay lại
```

(Thời gian minh họa.)

**Chuyển sang GitOps mà không gây sự cố:**
1. Đưa manifest hiện có vào repo cấu hình. Tạo Application với tự đồng bộ **tắt**.
2. So với cluster cho tới khi `argocd app diff` sạch. Phần này lâu nhất, và là phần có ích nhất.
3. Bật đồng bộ cho staging, rồi từng service ở production. `prune` bật sau cùng.
4. Thu hồi quyền vào cluster của pipeline. Bước này hay bị quên, và nếu quên thì bạn có hai đường deploy.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Quảng bá bằng cách chép cả thư mục môi trường | Cấu hình thử nghiệm lên production | Tách `release/`, chỉ chép phần đó |
| Mỗi môi trường một nhánh | Merge kéo theo khác biệt | Mỗi môi trường một thư mục |
| Sửa `base/` và merge thẳng | Mọi môi trường đổi cùng lúc | Overlay trước, hoặc rendered manifests |
| Coi `git push` là đã deploy | Pipeline xanh, cluster đỏ | PostSync hook, chờ đúng phiên bản |
| Self-heal cùng HPA mà vẫn khai báo `replicas` | Số pod nhảy liên tục | Bỏ `replicas`, `ignoreDifferences` |
| Quảng bá theo tag | Staging và production có thể khác nội dung | Digest |
| Secret trong Git, kể cả base64 | Lộ | External Secrets |
| `prune` cho mọi thứ | Đổi tên thư mục là xóa PVC | `Prune=false` cho dữ liệu |
| Pipeline vẫn giữ quyền vào cluster | Hai nguồn sự thật | Thu hồi |
| Token của bot ghi được mọi repo | Bị lộ là mất hết | GitHub App, một repo, đúng quyền |

---

## 💼 Câu hỏi phỏng vấn

**1. GitOps là gì? Lợi ích so với pipeline đẩy thẳng vào cluster?**
<details><summary>Đáp án</summary>

Trạng thái mong muốn của hệ thống được khai báo trong Git, và một agent trong cluster liên tục đối chiếu rồi đưa cluster về đúng trạng thái đó. Lợi ích: không cần cấp quyền vào cluster cho hệ thống bên ngoài, phát hiện và sửa lệch, lịch sử Git là nhật ký thay đổi, quay lui bằng revert, dựng lại cluster dễ. Đánh đổi là thêm một hệ thống phải vận hành và kết quả deploy trở thành bất đồng bộ.
</details>

**2. Bạn quảng bá một phiên bản từ staging lên production trong GitOps thế nào?**
<details><summary>Đáp án</summary>

Tách phần mô tả phiên bản (digest image, cấu hình gắn với phiên bản) khỏi cấu hình riêng của môi trường. Khi staging đã kiểm chứng đúng phiên bản, một bot chép phần đó sang thư mục production và mở pull request kèm danh sách commit. Người có quyền duyệt và merge, Argo CD đồng bộ. Không chép cả thư mục môi trường và không dùng nhánh theo môi trường.
</details>

**3. Với GitOps, làm sao biết deploy đã thành công?**
<details><summary>Đáp án</summary>

Push vào Git chỉ là ghi ý định. Cần xem trạng thái Synced và Healthy của ứng dụng, chạy smoke test bằng hook PostSync, và từ bên ngoài kiểm tra endpoint trả về đúng phiên bản. Cảnh báo khi ứng dụng ở trạng thái OutOfSync hoặc Degraded quá lâu.
</details>

**4. Xử lý secret trong GitOps thế nào?**
<details><summary>Đáp án</summary>

Không lưu giá trị vào Git. Thường dùng External Secrets Operator: Git chứa tham chiếu, operator lấy giá trị từ Vault hoặc dịch vụ của cloud. Lựa chọn khác là Sealed Secrets hoặc SOPS, lưu bản đã mã hóa. Cần tính đến việc pod phải khởi động lại hoặc đọc lại khi secret được xoay vòng.
</details>

**5. Production cần sửa gấp lúc nửa đêm, nhưng Argo CD cứ đưa về như cũ. Làm gì?**
<details><summary>Đáp án</summary>

Ưu tiên sửa qua Git bằng revert hoặc thay đổi nhỏ với quy trình phê duyệt khẩn cấp. Nếu không được, tắt tự đồng bộ của riêng ứng dụng đó, sửa tay và ghi lại, rồi đưa thay đổi vào Git và bật lại trước khi kết thúc ca. Cảnh báo OutOfSync giúp không bị quên.
</details>

**6. Sửa một file trong `base` ảnh hưởng thế nào, làm sao cho an toàn?**
<details><summary>Đáp án</summary>

Mọi môi trường dùng chung base sẽ nhận thay đổi ngay khi merge, kể cả production. Để an toàn: đưa thay đổi vào overlay staging trước; hoặc cho production trỏ vào phiên bản cố định của repo; hoặc dùng rendered manifests để thấy diff từng môi trường. Tối thiểu CI phải hiển thị diff của manifest đã render trên pull request.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Dựng repo cấu hình theo cấu trúc ở mục 2 cho một service; chạy `kustomize build` cho hai môi trường và so kết quả. Mọi khác biệt có đúng là cố ý không?
2. Sửa tay số bản sao hoặc biến môi trường trên cluster có self-heal và đo xem bao lâu thì bị đưa về.

**Trung bình**
3. Chạy `set-release.sh` rồi `promote.sh`. Sau đó cố tình đặt một URL chứa `sandbox` vào production và xác nhận script chặn lại.
4. Viết workflow bình luận diff của manifest đã render vào pull request, cho từng môi trường bị ảnh hưởng. Thử với một thay đổi trong `base/`.

**Nâng cao**
5. Dựng đủ luồng trên kind với hai namespace: merge → staging → pull request → production → revert. Đo tổng thời gian và chỉ ra đoạn chờ dài nhất.
6. Diễn tập khôi phục: xóa hẳn cluster kind, tạo cluster mới, cài Argo CD và trỏ vào repo. Những gì **không** tự trở lại? Viết thành danh sách.

---

## 🔗 Tài liệu tham khảo

- [OpenGitOps principles](https://opengitops.dev/) · [Argo CD: Best practices](https://argo-cd.readthedocs.io/en/stable/user-guide/best_practices/) · [Sync phases and hooks](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-waves/) · [Diff customization](https://argo-cd.readthedocs.io/en/stable/user-guide/diffing/)
- [Kustomize components](https://kubectl.docs.kubernetes.io/guides/config_management/components/) · [External Secrets Operator](https://external-secrets.io/)
- Codefresh: [Stop using branches for deploying to different GitOps environments](https://codefresh.io/blog/stop-using-branches-deploying-different-gitops-environments/)
- Công cụ quảng bá chuyên dụng: [Kargo](https://kargo.io/) · [GitOps Promoter](https://github.com/argoproj-labs/gitops-promoter)
- Liên quan trong repo: [Kubernetes bài 14](../04-kubernetes/14-gitops-cicd.md) · [Kubernetes bài 11: Helm](../04-kubernetes/11-helm.md) · [Kubernetes bài 5: ConfigMap & Secret](../04-kubernetes/05-configmap-secret.md)
