# Bài 14: GitOps & CI/CD

> Giai đoạn 4: Kubernetes · Cấp độ: 🔴 Nâng cao · [← Bài trước](13-observability.md) · [Roadmap](ROADMAP.md) · [Bài sau →](15-cluster-operations.md)

> **Bối cảnh:** ở [Docker Bài 13](../03-docker/13-buildx-multiplatform-ci.md), GitHub Actions đã build và push image `bookstore-api` lên GHCR. Phần còn thiếu: đưa image đó lên cluster **an toàn, lặp lại được, có lịch sử**. Chạy `kubectl apply`/`helm upgrade` từ laptop hay từ CI với kubeconfig quyền cao đều khó kiểm soát. Bài này xây pipeline **CI build → cập nhật Git → Argo CD đồng bộ cluster** — mô hình **GitOps**.

## 🎯 Mục tiêu

- Phân biệt **CI** (build, test, đóng gói) và **CD** (triển khai); thiết kế luồng từ commit tới cluster.
- Hiểu **GitOps**, so sánh **push** và **pull** deployment.
- Cài **Argo CD**, viết **Application**/**AppProject**/**ApplicationSet**, dùng sync, prune, self-heal, rollback.
- Tổ chức repo GitOps cho nhiều môi trường (dev/staging/prod) và luồng promotion.
- Viết workflow GitHub Actions: build/push image rồi cập nhật tag trong repo GitOps.
- Biết **progressive delivery** với Argo Rollouts (canary, blue/green).

## 🧰 Chuẩn bị

- Cluster kind (có thể tạo mới), `kubectl`, `kustomize` hoặc `kubectl kustomize` (Bài 11).
- Tài khoản GitHub, hai repo: `bookstore-api` (code, đã có workflow từ Docker Bài 13) và `bookstore-gitops` (manifest). Repo GitOps để **public** cho lab đơn giản (không cần credential trong Argo CD).
- Image `ghcr.io/<org>/bookstore-api` để public, hoặc tạo `imagePullSecret` (Bài 5).
- (Tùy chọn) CLI `argocd` — [hướng dẫn cài](https://argo-cd.readthedocs.io/en/stable/cli_installation/).

## 📚 Lý thuyết

### CI build image → CD deploy lên cluster

```
Developer ── git push ──► repo bookstore-api
                              │ GitHub Actions (CI)
                              │ 1. mvn verify (unit + integration test)
                              │ 2. build image, quét CVE, ký
                              │ 3. push ghcr.io/<user>/bookstore-api:sha-a1b2c3d
                              │ 4. commit "tag = sha-a1b2c3d" vào repo GitOps (overlay dev)
                              ▼
                        repo bookstore-gitops  ◄── PR promote staging/prod (review + approve)
                              │
                              │ Argo CD (trong cluster) poll/webhook, so sánh Git ↔ cluster
                              ▼
                        Cluster: bookstore-dev / bookstore-staging / bookstore-prod
```

Nguyên tắc:
- **Build một lần, deploy nhiều nơi**: cùng một image (tốt nhất tham chiếu bằng digest) đi qua dev → staging → prod; khác biệt chỉ ở cấu hình.
- **Tag bất biến**: `sha-<commit>` hoặc SemVer; không deploy `latest`.
- **Tách repo code và repo cấu hình**: lịch sử deploy rõ ràng, quyền khác nhau (dev commit code; ít người duyệt prod), commit cập nhật tag không kích hoạt lại CI build.

### GitOps là gì, pull vs push

**GitOps** (theo OpenGitOps): trạng thái mong muốn của hệ thống được **khai báo**, **lưu phiên bản trong Git** (bất biến, có lịch sử), được agent **tự động kéo về** và **liên tục reconcile** — giống vòng lặp controller của Kubernetes nhưng nguồn là Git.

| | Push (CI chạy `kubectl/helm`) | Pull (GitOps agent trong cluster) |
|---|---|---|
| Credential cluster | Nằm trong CI (rủi ro nếu CI bị lộ) | Ở lại trong cluster; CI chỉ cần quyền ghi Git |
| Phát hiện drift | Không — ai `kubectl edit` thì lệch luôn | Có — so sánh liên tục, tự sửa (self-heal) |
| Audit / rollback | Log của CI | `git log`, `git revert` |
| Cluster sau firewall | CI phải truy cập được API server | Agent chỉ cần kéo từ Git/registry |
| Nhược điểm | Đơn giản, quen thuộc | Thêm thành phần; secret cần giải pháp riêng (Sealed Secrets, External Secrets) |

Công cụ GitOps phổ biến: **Argo CD** (UI mạnh, mô hình Application) và **Flux** (bộ controller nhẹ, thuần CRD). Cả hai là dự án CNCF đã graduated.

### Argo CD: Application, sync, self-heal

```
 namespace argocd
 ┌──────────────────┐   ┌───────────────────────┐   ┌──────────────────────────┐
 │ argocd-server    │   │ argocd-repo-server    │   │ application-controller   │
 │ (UI, API, SSO)   │   │ clone Git, render     │──►│ so sánh desired ↔ live,  │──► kube-apiserver
 └──────────────────┘   │ Helm/Kustomize/YAML   │   │ sync, health, self-heal  │
                        └───────────────────────┘   └──────────────────────────┘
```

Trạng thái của một Application có hai trục:
- **Sync status**: `Synced` (cluster khớp Git) / `OutOfSync`.
- **Health status**: `Healthy`, `Progressing`, `Degraded`, `Missing`, `Suspended`.

`Application` cho môi trường dev (Kustomize overlay):

```yaml
# argocd/bookstore-api-dev.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: bookstore-api-dev
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io   # xóa Application → xóa luôn tài nguyên đã deploy
spec:
  project: bookstore
  source:
    repoURL: https://github.com/<user>/bookstore-gitops.git
    targetRevision: main
    path: apps/bookstore-api/overlays/dev
  destination:
    server: https://kubernetes.default.svc     # chính cluster đang chạy Argo CD
    namespace: bookstore-dev
  syncPolicy:
    automated:
      prune: true        # xóa tài nguyên đã bị xóa khỏi Git
      selfHeal: true     # sửa lại khi ai đó thay đổi trực tiếp trên cluster
    syncOptions:
      - CreateNamespace=true
    retry:
      limit: 5
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 3m
```

Nếu dùng chart Helm của Bài 11 thay vì Kustomize:

```yaml
  source:
    repoURL: https://github.com/<user>/bookstore-gitops.git
    targetRevision: main
    path: charts/bookstore-api
    helm:
      valueFiles:
        - values-dev.yaml
```

> Argo CD render Helm bằng `helm template` rồi tự apply; release **không** xuất hiện trong `helm list`. Quản lý vòng đời hoàn toàn qua Argo CD.

`AppProject` giới hạn Application được lấy từ repo nào, deploy tới đâu, tạo loại tài nguyên gì (RBAC cho nhiều team):

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: bookstore
  namespace: argocd
spec:
  description: Bookstore team
  sourceRepos:
    - https://github.com/<user>/bookstore-gitops.git
  destinations:
    - server: https://kubernetes.default.svc
      namespace: "bookstore-*"
  clusterResourceWhitelist:
    - group: ""
      kind: Namespace          # chỉ được tạo Namespace ở cấp cluster
```

Các khái niệm sync quan trọng:

| Khái niệm | Ý nghĩa |
|-----------|---------|
| Auto-sync | Git đổi → tự sync (mặc định poll ~3 phút; webhook để tức thì) |
| `prune` | Tài nguyên không còn trong Git bị xóa khỏi cluster (mặc định **không** xóa) |
| `selfHeal` | Thay đổi tay trên cluster bị ghi đè về Git |
| Sync waves | Annotation `argocd.argoproj.io/sync-wave: "-1"` — thứ tự apply (Namespace, Secret trước app) |
| Hooks | `argocd.argoproj.io/hook: PreSync` cho Job migration (tương đương Helm hook) |
| `ignoreDifferences` | Bỏ qua field do controller khác quản lý (ví dụ `spec.replicas` khi có HPA) |

### Quản lý nhiều môi trường (dev/staging/prod)

Cấu trúc repo GitOps dùng Kustomize (cách Helm tương tự với `values-<env>.yaml`):

```
bookstore-gitops/
├── apps/
│   └── bookstore-api/
│       ├── base/                   # Deployment, Service, Ingress, HPA, PDB...
│       │   └── kustomization.yaml
│       └── overlays/
│           ├── dev/kustomization.yaml       # images.newTag do CI cập nhật tự động
│           ├── staging/kustomization.yaml   # promote bằng PR
│           └── prod/kustomization.yaml      # promote bằng PR + approve
└── argocd/
    ├── project-bookstore.yaml
    ├── appset-bookstore-api.yaml
    └── bookstore-api-prod.yaml
```

```yaml
# apps/bookstore-api/overlays/dev/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: bookstore-dev
resources:
  - ../../base
images:
  - name: ghcr.io/<user>/bookstore-api
    newTag: sha-a1b2c3d            # ← CI ghi vào dòng này
replicas:
  - name: bookstore-api
    count: 1
```

**ApplicationSet** sinh nhiều Application từ một template — tránh copy-paste:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: bookstore-api
  namespace: argocd
spec:
  goTemplate: true
  goTemplateOptions: ["missingkey=error"]
  generators:
    - list:
        elements:
          - env: dev
          - env: staging
  template:
    metadata:
      name: "bookstore-api-{{.env}}"
    spec:
      project: bookstore
      source:
        repoURL: https://github.com/<user>/bookstore-gitops.git
        targetRevision: main
        path: "apps/bookstore-api/overlays/{{.env}}"
      destination:
        server: https://kubernetes.default.svc
        namespace: "bookstore-{{.env}}"
      syncPolicy:
        automated: { prune: true, selfHeal: true }
        syncOptions: [CreateNamespace=true]
```

Prod để Application riêng **không** có `automated` (sync thủ công sau khi PR được merge) — hoặc tự động nhưng bảo vệ bằng branch protection + bắt buộc review trên thư mục `overlays/prod` (CODEOWNERS).

Thực tế thường dùng **nhiều cluster** (prod tách riêng): đăng ký cluster bằng `argocd cluster add <context>` và đổi `destination.server`; generator `clusters` của ApplicationSet sinh app cho mọi cluster có label phù hợp.

Workflow GitHub Actions trong repo `bookstore-api` — build/push rồi cập nhật tag:

```yaml
# .github/workflows/ci-cd.yaml
name: ci-cd
on:
  push:
    branches: [main]

permissions:
  contents: read
  packages: write          # push lên GHCR bằng GITHUB_TOKEN

env:
  IMAGE: ghcr.io/<user>/bookstore-api

jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      tag: ${{ steps.vars.outputs.tag }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "21"
          cache: maven
      - name: Test
        run: ./mvnw -B verify
      - id: vars
        run: echo "tag=sha-${GITHUB_SHA::7}" >> "$GITHUB_OUTPUT"
      - uses: docker/setup-buildx-action@v3
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: ${{ env.IMAGE }}:${{ steps.vars.outputs.tag }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  update-gitops:
    needs: build
    runs-on: ubuntu-latest
    concurrency: gitops-dev          # tránh hai job cùng push vào repo GitOps
    steps:
      - uses: actions/checkout@v4
        with:
          repository: <user>/bookstore-gitops
          token: ${{ secrets.GITOPS_TOKEN }}   # fine-grained PAT / GitHub App token, chỉ quyền contents:write repo này
          path: gitops
      - name: Bump image tag (dev)
        working-directory: gitops/apps/bookstore-api/overlays/dev
        env:
          TAG: ${{ needs.build.outputs.tag }}
        run: |
          yq -i '(.images[] | select(.name == "ghcr.io/<user>/bookstore-api")).newTag = strenv(TAG)' kustomization.yaml
          git config user.name "github-actions[bot]"
          git config user.email "41898282+github-actions[bot]@users.noreply.github.com"
          git commit -am "chore(dev): bookstore-api ${TAG}"
          git push
```

> Số phiên bản action (`@v4`, `@v6`...) là tại thời điểm viết — kiểm tra bản mới và cân nhắc pin theo commit SHA. `yq` (mikefarah) có sẵn trên runner `ubuntu-latest`; nếu không, cài thêm. Thêm bước quét image (Trivy) và ký (cosign) như Docker Bài 11/13 trước khi cập nhật GitOps.

Promote lên staging/prod: một workflow khác (thủ công `workflow_dispatch` hoặc khi tạo release) mở **Pull Request** sửa `newTag` trong overlay tương ứng; merge PR = deploy. Thay thế: **Argo CD Image Updater** tự theo dõi registry và ghi tag mới vào Git.

### Progressive delivery (Argo Rollouts, giới thiệu)

Deployment chỉ có rolling update: một khi đã rollout, mọi user nhận bản mới. **Argo Rollouts** thay Deployment bằng CRD `Rollout` hỗ trợ **canary** và **blue/green**, tích hợp traffic router (ingress-nginx, Istio, Gateway API...) và **phân tích tự động** từ Prometheus để promote hoặc abort.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: bookstore-api
  namespace: bookstore-prod
spec:
  replicas: 5
  selector:
    matchLabels:
      app.kubernetes.io/name: bookstore-api
  template:
    # ... giống pod template của Deployment
  strategy:
    canary:
      steps:
        - setWeight: 20          # không có traffic router: xấp xỉ bằng tỷ lệ pod (1/5)
        - pause: { duration: 5m }
        - analysis:
            templates:
              - templateName: error-rate   # AnalysisTemplate truy vấn Prometheus (Bài 13)
        - setWeight: 50
        - pause: {}              # chờ người promote: kubectl argo rollouts promote bookstore-api
```

```
v1 ████████████████████ 100%
v2 ████ 20% ──5 phút──► phân tích error rate < 1%? ──Có──► 50% ──promote──► 100%
                                                    └─Không─► abort, quay về v1
```

## 🧪 Thực hành (Lab)

**Mục tiêu:** cài Argo CD trên kind, deploy `bookstore-api` từ repo GitOps, thấy auto-sync, self-heal, prune, rollback bằng Git.

**Bước 1 — Cài Argo CD**

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl wait -n argocd --for=condition=Available deploy --all --timeout=5m
kubectl get pod -n argocd
```

> Tài liệu Argo CD hiện khuyến nghị `--server-side` vì một số CRD quá lớn cho client-side apply. Trong môi trường thật, thay `stable` bằng version cụ thể (ví dụ `v3.x.y`) — kiểm tra bản mới nhất trên trang release.

Kết quả mong đợi: các pod `argocd-server`, `argocd-repo-server`, `argocd-application-controller-0`, `argocd-redis`, `argocd-dex-server`, `argocd-applicationset-controller`, `argocd-notifications-controller` Running.

**Bước 2 — Đăng nhập UI**

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d; echo
kubectl port-forward -n argocd svc/argocd-server 8443:443
```

Mở `https://localhost:8443` (chấp nhận cert tự ký), user `admin`. CLI (tùy chọn): `argocd login localhost:8443 --username admin --insecure`.

**Bước 3 — Chuẩn bị repo GitOps**

Tạo repo `bookstore-gitops` theo cấu trúc ở trên: `base/` lấy từ manifest các bài trước (Deployment **không có** `spec.replicas` nếu dùng HPA; hoặc bỏ HPA trong lab), overlay `dev` trỏ tới image có thật của bạn. Kiểm tra local trước khi push:

```bash
kubectl kustomize apps/bookstore-api/overlays/dev | grep -E 'namespace:|image:' | sort -u
git add . && git commit -m "init gitops" && git push
```

Secret `bookstore-db` và Postgres/Redis cho namespace `bookstore-dev`: trong lab tạo tay bằng `kubectl` (hoặc đưa manifest Postgres/Redis vào repo; **không** commit Secret dạng plain — dùng Sealed Secrets/External Secrets ở thực tế).

**Bước 4 — Tạo AppProject và Application**

Sửa `repoURL` thành repo của bạn, rồi:

```bash
kubectl apply -f argocd/project-bookstore.yaml
kubectl apply -f argocd/bookstore-api-dev.yaml
kubectl get applications -n argocd
# Output minh họa:
# NAME                SYNC STATUS   HEALTH STATUS
# bookstore-api-dev   Synced        Progressing
```

Sau 1–2 phút: `Synced` / `Healthy`. Trên UI thấy cây tài nguyên Deployment → ReplicaSet → Pod.

**Bước 5 — Deploy bằng commit**

Sửa `newTag` trong overlay dev (hoặc để workflow GitHub Actions làm), commit, push. Bấm **Refresh** trên UI (hoặc chờ poll ~3 phút).

```bash
kubectl get deploy bookstore-api -n bookstore-dev -o jsonpath='{.spec.template.spec.containers[0].image}'; echo
```

Kết quả mong đợi: image đổi sang tag mới, rolling update diễn ra.

**Bước 6 — Self-heal và prune**

```bash
kubectl scale deploy bookstore-api -n bookstore-dev --replicas=5
kubectl get deploy bookstore-api -n bookstore-dev -w
```

Kết quả mong đợi: replica nhảy lên 5 rồi bị Argo CD kéo về giá trị trong Git (1) sau vài giây; UI có event sync do self-heal. Tiếp theo xóa file `pdb.yaml` khỏi `base` (và khỏi `resources`), commit — PDB biến mất khỏi cluster nhờ `prune: true`.

**Bước 7 — Rollback bằng Git**

```bash
git revert HEAD --no-edit && git push
```

Kết quả mong đợi: Argo CD sync về trạng thái trước. (Lệnh `argocd app rollback` chỉ dùng được khi tắt auto-sync — với GitOps, **Git là nguồn sự thật**, rollback nên đi qua Git.)

**Bước 8 (tùy chọn) — Workflow CI thật**

Thêm `.github/workflows/ci-cd.yaml` vào repo `bookstore-api`, tạo secret `GITOPS_TOKEN`, push một thay đổi code. Kết quả mong đợi: tab Actions có 2 job xanh; repo GitOps có commit `chore(dev): bookstore-api sha-xxxxxxx`; Argo CD tự deploy.

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Nguyên nhân | Cách xử lý |
|-----|-------------|-----------|
| App `OutOfSync` liên tục dù vừa sync | Field bị controller khác sửa (HPA đổi `replicas`, webhook thêm field) | Bỏ `replicas` khỏi manifest hoặc `ignoreDifferences` |
| `ComparisonError ... repository not found` | Repo private chưa khai báo credential | Thêm repo trong Argo CD (Secret label `argocd.argoproj.io/secret-type: repository`) |
| Tài nguyên cũ không bị xóa | Không bật `prune` | Bật `prune: true` (cẩn trọng với tài nguyên stateful) |
| Job migration chạy lại mỗi lần sync | Job thường bị apply lại | Dùng hook `PreSync` + `hook-delete-policy` |
| CI push GitOps bị reject | Hai pipeline push cùng lúc | `concurrency`, `git pull --rebase` + retry |
| Vòng lặp CI vô hạn | Commit tag kích hoạt lại CI trong cùng repo | Tách repo, hoặc lọc `paths-ignore` / `[skip ci]` |
| Secret nằm plain trong Git | Tiện tay | Sealed Secrets, External Secrets Operator, SOPS |

**Best practices:**
- Git là nguồn sự thật: hạn chế quyền `kubectl` ghi trực tiếp trên prod; mọi thay đổi qua PR.
- Image bất biến (tag theo commit, tốt hơn là digest); một image đi qua mọi môi trường.
- Dùng AppProject giới hạn repo/namespace/loại tài nguyên cho từng team; SSO + RBAC cho UI Argo CD.
- Prod: sync thủ công hoặc auto nhưng có review bắt buộc, sync windows, thông báo (Argo CD Notifications).
- Quản lý chính Argo CD bằng GitOps (pattern "app of apps" hoặc ApplicationSet).

## 💼 Câu hỏi phỏng vấn

1. GitOps là gì? Bốn nguyên tắc cốt lõi?
<details><summary>Đáp án</summary>

Cách vận hành trong đó trạng thái mong muốn được khai báo, lưu trong Git có phiên bản và bất biến, được agent tự động kéo về và liên tục reconcile với hệ thống thực. Bốn nguyên tắc (OpenGitOps): declarative, versioned and immutable, pulled automatically, continuously reconciled.
</details>

2. So sánh push-based và pull-based deployment.
<details><summary>Đáp án</summary>

Push: CI có credential cluster và chạy `kubectl`/`helm` — đơn giản nhưng credential nằm ngoài cluster, không phát hiện drift. Pull: agent trong cluster kéo cấu hình từ Git, credential không rời cluster, phát hiện và sửa drift, audit qua Git; đổi lại cần vận hành thêm agent và giải pháp secret.
</details>

3. `prune` và `selfHeal` trong Argo CD là gì?
<details><summary>Đáp án</summary>

`prune`: khi auto-sync, xóa tài nguyên trên cluster không còn trong Git (mặc định tắt để an toàn). `selfHeal`: khi tài nguyên trên cluster bị thay đổi lệch khỏi Git (ví dụ `kubectl edit`), Argo CD tự sync lại về trạng thái Git.
</details>

4. Vì sao nên tách repo code và repo GitOps?
<details><summary>Đáp án</summary>

Lịch sử deploy tách khỏi lịch sử code; phân quyền khác nhau (ai được duyệt prod); commit cập nhật tag không kích hoạt lại CI build; một repo cấu hình có thể chứa nhiều service và môi trường; dễ audit.
</details>

5. Làm sao promote một bản từ staging lên prod trong GitOps?
<details><summary>Đáp án</summary>

Cập nhật tham chiếu image (cùng tag/digest đã kiểm thử ở staging) trong thư mục/overlay prod qua Pull Request, có review và kiểm tra tự động; merge xong Argo CD sync (tự động hoặc thủ công). Không build lại image cho prod.
</details>

6. Argo CD xử lý Helm chart thế nào? Có thấy release trong `helm list` không?
<details><summary>Đáp án</summary>

Repo-server render chart bằng `helm template` với values chỉ định rồi Argo CD apply manifest như bình thường. Không có release Helm nên `helm list` không hiển thị; lịch sử và rollback do Argo CD/Git quản lý. Helm hook được ánh xạ sang hook của Argo CD.
</details>

7. ApplicationSet giải quyết vấn đề gì?
<details><summary>Đáp án</summary>

Sinh nhiều Application từ một template bằng generator (list, cluster, git directory/file, matrix, pull request...) — ví dụ một app cho mỗi môi trường hoặc mỗi cluster, tự thêm khi có cluster/thư mục mới, tránh lặp YAML.
</details>

8. Canary khác rolling update thế nào? Argo Rollouts thêm gì?
<details><summary>Đáp án</summary>

Rolling update thay dần pod nhưng không kiểm soát tỷ lệ traffic hay dừng để đánh giá; khi xong mọi user dùng bản mới. Canary đưa một phần nhỏ traffic sang bản mới, quan sát metric, rồi tăng dần hoặc hủy. Argo Rollouts cung cấp CRD Rollout với các bước setWeight/pause, tích hợp traffic router để chia traffic chính xác và AnalysisTemplate truy vấn Prometheus để tự promote/abort.
</details>

## 🏋️ Bài tập

**Cơ bản**
- Thêm Application cho Postgres/Redis của dev (manifest hoặc chart), dùng sync-wave để DB lên trước API.
- Bật `ignoreDifferences` cho `/spec/replicas` của Deployment và thêm HPA vào base; chứng minh app không còn OutOfSync khi HPA scale.

**Trung bình**
- Viết workflow `promote.yaml` (`workflow_dispatch` với input `env` và `tag`) mở Pull Request cập nhật overlay staging/prod.
- Dùng pattern **app of apps**: một Application gốc trỏ tới thư mục `argocd/` để quản lý mọi Application/ApplicationSet khác.

**Nâng cao**
- Cài Argo Rollouts, chuyển `bookstore-api` sang Rollout canary với AnalysisTemplate dùng PromQL error rate (Bài 13); cố tình deploy bản trả 500 và quan sát auto-abort.
- Tạo cluster kind thứ hai làm "prod", đăng ký vào Argo CD, dùng ApplicationSet generator `clusters` deploy theo label `env=prod`.

## 🔗 Tài liệu tham khảo

- [Argo CD – Documentation](https://argo-cd.readthedocs.io/en/stable/)
- [Argo CD – Getting Started](https://argo-cd.readthedocs.io/en/stable/getting_started/)
- [Argo CD – Declarative Setup](https://argo-cd.readthedocs.io/en/stable/operator-manual/declarative-setup/)
- [Argo CD – Automated Sync Policy](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)
- [Argo CD – Sync Phases and Waves](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-waves/)
- [Argo CD – ApplicationSet](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/)
- [Argo CD – Projects](https://argo-cd.readthedocs.io/en/stable/user-guide/projects/)
- [Argo CD – Diffing Customization](https://argo-cd.readthedocs.io/en/stable/user-guide/diffing/)
- [Kubernetes – Declarative Management with Kustomize](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/kustomization/)
- [Helm – Chart Hooks](https://helm.sh/docs/topics/charts_hooks/)
