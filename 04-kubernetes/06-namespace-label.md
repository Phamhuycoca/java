# Bài 6: Namespace, Label & Selector

> Giai đoạn 4: Kubernetes · Cấp độ: 🟢 Cơ bản · [← Bài trước](05-configmap-secret.md) · [Roadmap](ROADMAP.md) · [Bài sau →](07-storage-statefulset.md)

> **Bối cảnh:** từ bài 1 ta đã làm việc trong namespace `bookstore` và gắn các label `app.kubernetes.io/*` mà chưa giải thích kỹ. Khi cluster có thêm `bookstore-staging`, team khác, công cụ giám sát… thì hai thứ này quyết định ai thấy gì, Service chọn Pod nào, quota tính cho ai. Bài này hệ thống hóa namespace, label/selector/annotation, đặt giới hạn tài nguyên bằng ResourceQuota/LimitRange và chuẩn hóa label cho toàn bộ bookstore stack.

## 🎯 Mục tiêu

- Dùng namespace để phân tách môi trường/team; phân biệt tài nguyên namespaced và cluster-scoped.
- Viết label hợp lệ, dùng selector **equality-based** và **set-based** trong kubectl và manifest; phân biệt label với annotation.
- Áp dụng **ResourceQuota** và **LimitRange** cho namespace `bookstore`.
- Chuẩn hóa label theo khuyến nghị `app.kubernetes.io/*` và biết những label/annotation hệ thống quan trọng.

## 🧰 Chuẩn bị

- Cluster `kind-bookstore` với namespace `bookstore` chứa `bookstore-api`, `postgres`, `redis` ([Bài 3](03-deployment.md)–[Bài 5](05-configmap-secret.md)).
- Thư mục manifest `~/bookstore-k8s/k8s/`.

## 📚 Lý thuyết

### Namespace: phân tách môi trường / team

**Namespace** là "thư mục ảo" trong cluster: phạm vi cho **tên** object, cho **RBAC**, **ResourceQuota**, **LimitRange**, **NetworkPolicy** và Pod Security. Namespace **không** cách ly mạng hay node theo mặc định — Pod ở namespace khác vẫn gọi được nhau (trừ khi có NetworkPolicy).

Namespace có sẵn:

| Namespace | Nội dung |
|----------|---------|
| `default` | Nơi object rơi vào nếu không chỉ định — tránh dùng cho app thật |
| `kube-system` | Thành phần hệ thống (CoreDNS, kube-proxy, control plane trên kubeadm/kind) |
| `kube-public` | Đọc được bởi mọi người (kể cả chưa xác thực), ví dụ ConfigMap `cluster-info` |
| `kube-node-lease` | Object `Lease` heartbeat của node |
| `local-path-storage` | (Riêng kind) provisioner cho StorageClass `standard` |

**Namespaced vs cluster-scoped:**

```bash
kubectl api-resources --namespaced=true  | head      # pods, services, deployments, configmaps, secrets, pvc...
kubectl api-resources --namespaced=false | head      # nodes, namespaces, persistentvolumes, storageclasses,
                                                     # clusterroles, ingressclasses, crds...
```

Các mô hình chia namespace:

| Mô hình | Ví dụ | Ưu | Nhược |
|--------|-------|----|------|
| Theo môi trường | `bookstore-dev`, `bookstore-staging` trên cùng cluster | Rẻ, đơn giản | Prod không nên chung cluster với dev (blast radius, quyền) |
| Theo team/sản phẩm | `team-catalog`, `team-payment` | RBAC + quota theo team | Cần quy ước chung |
| Theo app | `bookstore`, `monitoring`, `ingress-nginx` | Rõ ràng, công cụ hệ thống tách riêng | Nhiều namespace |
| Cluster riêng cho prod | Cluster `prod` + cluster `nonprod` | Cách ly mạnh | Chi phí, vận hành |

Khuyến nghị thực tế: **production ở cluster riêng**; trong một cluster, namespace theo app/team, kết hợp RBAC + ResourceQuota + NetworkPolicy + Pod Security.

Manifest namespace (có label để NetworkPolicy/Pod Security chọn):

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: bookstore
  labels:
    app.kubernetes.io/part-of: bookstore
    environment: dev
    team: catalog
    # Pod Security Admission – bài 12:
    pod-security.kubernetes.io/warn: restricted
```

Từ K8s 1.22, mỗi namespace tự có label bất biến `kubernetes.io/metadata.name: <tên>` — dùng trong `namespaceSelector` (như NetworkPolicy ở bài 4).

DNS và namespace (nhắc lại bài 4): cùng namespace dùng tên ngắn `postgres`; khác namespace dùng `postgres.bookstore` hoặc FQDN.

Xóa namespace **xóa mọi thứ bên trong** (Deployment, Secret, PVC → có thể cả dữ liệu nếu reclaim `Delete`). Namespace kẹt `Terminating` thường do object còn **finalizer** mà controller xử lý nó đã bị gỡ (ví dụ CRD/operator đã xóa trước) — điều tra bằng `kubectl get namespace <ns> -o yaml` (phần `status.conditions`) thay vì vội xóa finalizer.

### Label, Selector, Annotation

**Label**: cặp key–value gắn vào object để **nhận diện và chọn**. **Annotation**: key–value để **mô tả**, không dùng để chọn.

Cú pháp key: `[prefix/]name`
- `name`: ≤ 63 ký tự, chữ/số, `-`, `_`, `.`, bắt đầu và kết thúc bằng chữ/số.
- `prefix` (tùy chọn): DNS subdomain ≤ 253 ký tự. Prefix `kubernetes.io/` và `k8s.io/` dành cho hệ thống.
- Value: ≤ 63 ký tự (có thể rỗng), cùng bộ ký tự. **Không** chứa `/`, dấu cách, URL dài → những thứ đó để annotation.

| | Label | Annotation |
|--|------|-----------|
| Mục đích | Chọn, nhóm, lọc | Metadata cho người/công cụ |
| Dùng trong selector | ✅ | ❌ |
| Giới hạn giá trị | 63 ký tự, bộ ký tự hẹp | Tổng 256 KiB, nội dung tự do (JSON, URL…) |
| Ví dụ | `app.kubernetes.io/name: bookstore-api`, `tier: backend` | `kubernetes.io/change-cause`, `prometheus.io/scrape`, `checksum/config`, link runbook, git commit |

**Selector** — hai loại:

| Loại | kubectl `-l` | Manifest |
|-----|-------------|----------|
| Equality-based | `env=prod`, `tier!=frontend` | `matchLabels: { env: prod }` |
| Set-based | `env in (dev,staging)`, `tier notin (cache)`, `team` (có key), `!canary` (không có key) | `matchExpressions: [{ key: env, operator: In, values: [dev, staging] }]` — operator: `In`, `NotIn`, `Exists`, `DoesNotExist` |

Nhiều điều kiện = **AND**. Không có OR giữa các key (dùng `in` cho OR trong một key).

```yaml
selector:
  matchLabels:
    app.kubernetes.io/name: bookstore-api
  matchExpressions:
    - key: track
      operator: NotIn
      values: [canary]
```

Chỗ dùng selector — và loại hỗ trợ:

| Object | Trường | Hỗ trợ |
|-------|-------|--------|
| Service | `spec.selector` | **Chỉ equality** (map phẳng) |
| Deployment / ReplicaSet / StatefulSet / DaemonSet / Job | `spec.selector` | `matchLabels` + `matchExpressions`; **bất biến** với Deployment/StatefulSet/DaemonSet |
| NetworkPolicy | `podSelector`, `namespaceSelector` | Cả hai |
| Pod scheduling | `nodeSelector` (equality), `affinity` (set-based) | Bài 15 |
| PodDisruptionBudget, HPA target… | `selector` | Cả hai |

Lệnh làm việc với label:

```bash
kubectl get pods --show-labels
kubectl get pods -L app.kubernetes.io/name,app.kubernetes.io/version   # hiện label thành cột
kubectl get pods -l 'app.kubernetes.io/name in (postgres,redis)'
kubectl get all -l app.kubernetes.io/part-of=bookstore
kubectl label pod <pod> debug=true                  # thêm
kubectl label pod <pod> debug=false --overwrite     # sửa
kubectl label pod <pod> debug-                      # xóa (dấu - ở cuối)
kubectl annotate deploy bookstore-api owner="team-catalog@example.com"
kubectl delete pods -l debug=true
```

**Mẹo debug — cô lập Pod lỗi:** đổi label của một Pod để nó rơi khỏi selector của ReplicaSet/Service; RS tạo Pod thay thế, còn Pod lỗi vẫn sống để bạn điều tra (nhớ xóa sau):

```bash
kubectl label pod bookstore-api-79d4b8f6d9-2xkpl app.kubernetes.io/instance=quarantine --overwrite
```

### ResourceQuota & LimitRange

**ResourceQuota** giới hạn **tổng** tài nguyên trong một namespace; **LimitRange** đặt **mặc định và giới hạn cho từng** container/Pod/PVC.

```
Namespace bookstore
 ├── ResourceQuota: tổng requests.cpu ≤ 4, tổng requests.memory ≤ 8Gi, ≤ 20 Pod, ≤ 5 PVC...
 └── LimitRange:    mỗi container: mặc định request 100m/256Mi, limit 512Mi; tối đa 2 CPU / 2Gi
```

`k8s/ns-policies.yaml`:

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: bookstore-quota
  namespace: bookstore
spec:
  hard:
    requests.cpu: "4"
    requests.memory: 8Gi
    limits.memory: 12Gi
    pods: "20"
    services: "10"
    services.nodeports: "2"
    persistentvolumeclaims: "5"
    requests.storage: 20Gi
    count/deployments.apps: "10"
    count/secrets: "30"
---
apiVersion: v1
kind: LimitRange
metadata:
  name: bookstore-limits
  namespace: bookstore
spec:
  limits:
    - type: Container
      defaultRequest:          # request mặc định nếu container không khai báo
        cpu: 100m
        memory: 256Mi
      default:                 # limit mặc định nếu container không khai báo
        memory: 512Mi
      min:
        cpu: 50m
        memory: 64Mi
      max:
        cpu: "2"
        memory: 2Gi
    - type: PersistentVolumeClaim
      min:
        storage: 1Gi
      max:
        storage: 10Gi
```

Hành vi cần nhớ:
- Quota được kiểm tra **lúc tạo** object (admission). Vượt quota → **request tạo bị từ chối** với lỗi `exceeded quota`. Với Deployment, chính Deployment vẫn tạo được nhưng **ReplicaSet không tạo được Pod** → lỗi nằm trong Events của RS (`kubectl describe rs`), Deployment chỉ báo thiếu replica — dễ bị bỏ sót.
- Khi quota có `requests.cpu`/`requests.memory`/`limits.*`, **mọi Pod mới phải khai báo** giá trị tương ứng (hoặc được LimitRange điền mặc định), nếu không bị từ chối: `must specify limits.memory...`.
- LimitRange chỉ áp dụng cho Pod **tạo sau** khi có LimitRange; không sửa Pod đang chạy.
- Quota không tính ngược khi bạn giảm — object đã tồn tại vẫn giữ nguyên, chỉ chặn tạo mới.
- Rolling update với `maxSurge` cần dư quota cho Pod surge; quota quá sát làm rollout kẹt.

Xem mức dùng:

```bash
kubectl describe resourcequota bookstore-quota
```

Output minh họa:

```
Name:                   bookstore-quota
Namespace:              bookstore
Resource                Used    Hard
--------                ----    ----
count/deployments.apps  3       10
count/secrets           2       30
limits.memory           1792Mi  12Gi
persistentvolumeclaims  0       5
pods                    5       20
requests.cpu            1       4
requests.memory         1792Mi  8Gi
requests.storage        0       20Gi
services                4       10
services.nodeports      1       2
```

### Quy ước đặt label (app.kubernetes.io/*)

Kubernetes khuyến nghị bộ label chung để công cụ (Helm, Argo CD, dashboard, Prometheus) hiểu nhau:

| Label | Ý nghĩa | bookstore-api | postgres |
|-------|---------|---------------|----------|
| `app.kubernetes.io/name` | Tên ứng dụng | `bookstore-api` | `postgres` |
| `app.kubernetes.io/instance` | Tên instance duy nhất (một app có thể cài nhiều lần) | `bookstore-api` (hoặc `bookstore-api-staging`) | `bookstore-db` |
| `app.kubernetes.io/version` | Phiên bản app | `"1.1.0"` | `"16"` |
| `app.kubernetes.io/component` | Vai trò trong kiến trúc | `backend` | `database` |
| `app.kubernetes.io/part-of` | Hệ thống lớn hơn chứa nó | `bookstore` | `bookstore` |
| `app.kubernetes.io/managed-by` | Công cụ quản lý | `kubectl` / `Helm` / `argocd` | `kubectl` |

Quy tắc thực hành:
- **Selector** chỉ dùng label ổn định: `name` + `instance`. Không đưa `version`, `managed-by` vào selector.
- Đặt cùng bộ label lên **mọi** object của app (Deployment, Service, ConfigMap, PVC…) để `kubectl get all,cm,secret,pvc -l app.kubernetes.io/part-of=bookstore` gom đủ.
- Thêm label tổ chức riêng có prefix của công ty (`example.com/team: catalog`, `example.com/cost-center: 1234`) cho chi phí, sở hữu.
- Helm chart chuẩn tự sinh các label này (bài 11).

Label/annotation hệ thống nên biết:

| Key | Đặt bởi | Ý nghĩa |
|-----|--------|---------|
| `kubernetes.io/metadata.name` | Hệ thống (namespace) | Tên namespace |
| `kubernetes.io/hostname`, `topology.kubernetes.io/zone`, `kubernetes.io/os`, `kubernetes.io/arch` | kubelet / cloud (node) | Dùng cho scheduling, topology spread |
| `pod-template-hash` | Deployment | Phân biệt Pod của các ReplicaSet |
| `kubernetes.io/service-name` | EndpointSlice controller | EndpointSlice thuộc Service nào |
| `kubectl.kubernetes.io/last-applied-configuration` | `kubectl apply` | Lưu cấu hình đã apply để tính diff 3 chiều |
| `kubectl.kubernetes.io/restartedAt` | `kubectl rollout restart` | Kích hoạt rollout |

## 🧪 Thực hành (Lab)

**Mục tiêu:** chuẩn hóa label cho bookstore stack, luyện selector, áp quota/limit cho namespace và tạo namespace staging.

**Bước 1 — Kiểm kê label hiện tại:**

```bash
kubectl get deploy,svc,cm,secret -n bookstore --show-labels
kubectl get pods -n bookstore -L app.kubernetes.io/name,app.kubernetes.io/component,app.kubernetes.io/version
```

Ghi lại object nào thiếu label (ví dụ Secret tạo bằng lệnh ở bài 5, Service `postgres`, `redis`).

**Bước 2 — Bổ sung label chuẩn:** cập nhật `k8s/deps-dev.yaml` để Deployment/Service Postgres và Redis có đủ `name`, `instance`, `component` (`database`/`cache`), `part-of: bookstore`, `managed-by: kubectl` (selector **giữ nguyên** `app.kubernetes.io/name` vì selector bất biến). Gắn label cho Secret tạo bằng lệnh:

```bash
kubectl label secret bookstore-db app.kubernetes.io/part-of=bookstore app.kubernetes.io/component=database
kubectl apply -f k8s/deps-dev.yaml
kubectl get all,cm,secret -l app.kubernetes.io/part-of=bookstore
```

Kết quả: lệnh cuối liệt kê đầy đủ Deployment, ReplicaSet, Pod, Service, ConfigMap, Secret của stack.

**Bước 3 — Luyện selector:**

```bash
kubectl get pods -l 'app.kubernetes.io/component in (database,cache)'
kubectl get pods -l 'app.kubernetes.io/component notin (database,cache)'
kubectl get pods -l 'app.kubernetes.io/part-of=bookstore,!track'
kubectl get pods -l app.kubernetes.io/name=bookstore-api -o name
```

**Bước 4 — Cô lập một Pod:**

```bash
POD=$(kubectl get pod -l app.kubernetes.io/name=bookstore-api -o jsonpath='{.items[0].metadata.name}')
kubectl label pod $POD app.kubernetes.io/instance=quarantine --overwrite
kubectl get pods -l app.kubernetes.io/name=bookstore-api -L app.kubernetes.io/instance
kubectl get endpointslices -l kubernetes.io/service-name=bookstore-api
```

Kết quả: 4 Pod có `name=bookstore-api` — 3 Pod thuộc RS (một Pod mới được tạo) và Pod `quarantine` không còn trong EndpointSlice; `kubectl get pod $POD -o jsonpath='{.metadata.ownerReferences}'` rỗng (đã bị RS "thả"). Xóa sau khi xong: `kubectl delete pod $POD`.

**Bước 5 — Áp ResourceQuota & LimitRange:**

```bash
kubectl apply -f k8s/ns-policies.yaml
kubectl describe resourcequota bookstore-quota
kubectl describe limitrange bookstore-limits
```

Kiểm tra LimitRange điền mặc định cho Pod không khai báo resources:

```bash
kubectl run lr-test --image=busybox:1.36 --restart=Never -- sleep 3600
kubectl get pod lr-test -o jsonpath='{.spec.containers[0].resources}'; echo
```

Kết quả (minh họa): `{"limits":{"memory":"512Mi"},"requests":{"cpu":"100m","memory":"256Mi"}}`.

**Bước 6 — Chạm trần quota:**

```bash
kubectl scale deploy/bookstore-api --replicas=20
kubectl get deploy bookstore-api
kubectl get rs -l app.kubernetes.io/name=bookstore-api
kubectl describe rs $(kubectl get rs -l app.kubernetes.io/name=bookstore-api --sort-by=.metadata.creationTimestamp -o name | tail -n1) | grep -i -m3 quota
```

Kết quả: Deployment chỉ đạt khoảng 14–16/20 (tùy Pod khác trong namespace); Events của RS có `FailedCreate ... exceeded quota: bookstore-quota, requested: requests.cpu=250m,..., limited: requests.cpu=4`. Scale lại: `kubectl scale deploy/bookstore-api --replicas=3` (hoặc `kubectl apply -f k8s/api-deployment.yaml`). Xóa `lr-test`.

> Con số chính xác phụ thuộc request của từng container trong namespace (bookstore-api 250m, postgres/redis nhận 100m từ LimitRange nếu được tạo lại sau khi có LimitRange).

**Bước 7 — Namespace staging:**

```bash
kubectl create namespace bookstore-staging
kubectl label namespace bookstore-staging app.kubernetes.io/part-of=bookstore environment=staging
kubectl apply -n bookstore-staging -f k8s/api-config.yaml
```

Kết quả: lỗi `the namespace from the provided object "bookstore" does not match the namespace "bookstore-staging"` — vì manifest ghi cứng `metadata.namespace`. Đây là lý do nhiều team **bỏ `namespace` khỏi manifest** và chỉ định lúc deploy (`-n`), hoặc dùng Kustomize/Helm (bài 11) để thay theo môi trường. Thử với manifest không có namespace:

```bash
kubectl create configmap demo --from-literal=a=1 -n bookstore-staging
kubectl get cm -n bookstore-staging     # thấy "demo" và "kube-root-ca.crt" (tự tạo trong mọi namespace)
kubectl delete namespace bookstore-staging
```

## ⚠️ Lỗi thường gặp & Best practices

- **Deploy vào `default`** vì quên `-n`/context → khó dọn, lẫn với thứ khác. Đặt namespace mặc định cho context, hoặc ghi rõ trong manifest/pipeline.
- **Đưa label thay đổi được (`version`) vào selector** → không đổi được nữa (selector bất biến) hoặc Service mất Pod khi rollout.
- **Label trùng giữa hai app** (`app: api` cho hai service khác nhau) → Service chọn nhầm Pod của app kia. Dùng `name` + `instance` đủ cụ thể.
- **Quota CPU/memory mà không có LimitRange** → mọi Pod thiếu resources bị từ chối, kể cả Pod của công cụ bên thứ ba.
- **Không theo dõi Events của ReplicaSet** khi chạm quota → tưởng Deployment "đứng hình" vô cớ.
- **Xóa namespace để "dọn nhanh"** trên môi trường có PVC → mất dữ liệu.
- **Ép xóa finalizer namespace** → để lại tài nguyên mồ côi bên ngoài (LB, disk cloud).
- Best practice: mỗi namespace ứng dụng có sẵn ResourceQuota + LimitRange + NetworkPolicy default-deny + nhãn Pod Security; label `app.kubernetes.io/*` trên mọi object; annotation cho thông tin sở hữu/runbook.

## 💼 Câu hỏi phỏng vấn

1. Namespace cung cấp những kiểu cách ly nào và không cung cấp gì?
<details><summary>Đáp án</summary>

Cung cấp phạm vi tên, ranh giới cho RBAC, ResourceQuota, LimitRange, NetworkPolicy (khi có), Pod Security Admission. Không tự cách ly mạng (Pod khác namespace vẫn gọi nhau), không cách ly node/kernel, không áp dụng cho tài nguyên cluster-scoped (Node, PV, StorageClass, ClusterRole).
</details>

2. Label khác annotation thế nào?
<details><summary>Đáp án</summary>

Label dùng để nhận diện và chọn object qua selector, có giới hạn cú pháp chặt (≤63 ký tự). Annotation lưu metadata tự do (JSON, URL, checksum) cho người hoặc công cụ, không dùng được trong selector, tổng dung lượng lớn hơn (256 KiB).
</details>

3. Equality-based và set-based selector khác gì? Service hỗ trợ loại nào?
<details><summary>Đáp án</summary>

Equality-based so sánh `=`, `==`, `!=`; set-based dùng `in`, `notin`, `exists`, `!key`. Trong manifest: `matchLabels` (equality) và `matchExpressions` (set-based). Service chỉ hỗ trợ selector dạng map equality; Deployment, ReplicaSet, Job, NetworkPolicy hỗ trợ cả hai.
</details>

4. Vì sao selector của Deployment là bất biến? Nên chọn label nào cho selector?
<details><summary>Đáp án</summary>

Nếu đổi selector, Deployment có thể mất quyền sở hữu với ReplicaSet/Pod hiện có hoặc nhận nhầm Pod khác, gây hỗn loạn. Kể từ apps/v1, selector bất biến. Nên chọn label ổn định, đặc trưng cho app instance như `app.kubernetes.io/name` + `app.kubernetes.io/instance`; không dùng version, track, managed-by.
</details>

5. ResourceQuota và LimitRange khác nhau thế nào?
<details><summary>Đáp án</summary>

ResourceQuota giới hạn tổng tài nguyên và số object trong namespace (tổng requests, limits, số Pod, PVC, Service…). LimitRange đặt giá trị mặc định và min/max cho từng container/Pod/PVC. Thường dùng cùng nhau: LimitRange đảm bảo mọi Pod có requests/limits để quota tính được.
</details>

6. Scale Deployment lên 20 nhưng chỉ có 12 Pod, không lỗi gì trên Deployment. Bạn điều tra thế nào?
<details><summary>Đáp án</summary>

Xem `kubectl describe rs` của ReplicaSet mới nhất hoặc `kubectl get events`: thường có `FailedCreate ... exceeded quota`. Kiểm tra `kubectl describe resourcequota`. Nếu Pod được tạo nhưng Pending thì là thiếu tài nguyên node (`FailedScheduling`). Xử lý: tăng quota, giảm requests, hoặc giảm replicas.
</details>

7. Liệt kê bộ label khuyến nghị `app.kubernetes.io/*` và ý nghĩa.
<details><summary>Đáp án</summary>

`name` (tên app), `instance` (instance duy nhất), `version` (phiên bản), `component` (vai trò: backend, database), `part-of` (hệ thống lớn hơn), `managed-by` (công cụ quản lý: Helm, kubectl, argocd). Giúp công cụ và con người truy vấn, nhóm object nhất quán.
</details>

8. Namespace kẹt ở `Terminating`, xử lý thế nào?
<details><summary>Đáp án</summary>

Xem `kubectl get ns <ns> -o yaml` phần `status.conditions` để biết object/finalizer nào còn lại; liệt kê tài nguyên còn sót (kể cả CRD) bằng `kubectl api-resources --namespaced -o name | xargs -n1 kubectl get -n <ns>`; khôi phục controller xử lý finalizer hoặc xử lý tài nguyên ngoài, rồi mới cân nhắc gỡ finalizer thủ công như biện pháp cuối.
</details>

## 🏋️ Bài tập

**Cơ bản**
- Liệt kê mọi Pod trong cluster (`-A`) có label `k8s-app=kube-dns`; in thành cột namespace, tên, node.
- Thêm annotation `example.com/runbook` (URL) và `example.com/owner` cho Deployment bookstore-api; giải thích vì sao không dùng label cho URL.

**Trung bình**
- Tạo namespace `team-a`, `team-b`, mỗi namespace có ResourceQuota `pods: 5` và LimitRange mặc định. Deploy nginx 10 replica vào `team-a`, giải thích kết quả và tìm thông báo lỗi.
- Bỏ `metadata.namespace` khỏi toàn bộ manifest bookstore, deploy cùng bộ manifest vào `bookstore` và `bookstore-staging` bằng `-n`; chứng minh hai môi trường độc lập (DNS `postgres` trong mỗi namespace trỏ tới Postgres riêng).

**Nâng cao**
- Viết ResourceQuota có `scopeSelector` theo `PriorityClass` (tạo PriorityClass `low`), chỉ giới hạn Pod ưu tiên thấp.
- Viết script dùng `kubectl get ... -o json` + `jq` kiểm tra mọi Deployment trong namespace `bookstore` có đủ 6 label `app.kubernetes.io/*`; in ra object vi phạm (tiền đề cho policy Kyverno ở bài 12).

## 🔗 Tài liệu tham khảo

- [Kubernetes – Namespaces](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/)
- [Kubernetes – Labels and Selectors](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/)
- [Kubernetes – Annotations](https://kubernetes.io/docs/concepts/overview/working-with-objects/annotations/)
- [Kubernetes – Recommended Labels](https://kubernetes.io/docs/concepts/overview/working-with-objects/common-labels/)
- [Kubernetes – Resource Quotas](https://kubernetes.io/docs/concepts/policy/resource-quotas/)
- [Kubernetes – Limit Ranges](https://kubernetes.io/docs/concepts/policy/limit-range/)
- [Kubernetes – Well-Known Labels, Annotations and Taints](https://kubernetes.io/docs/reference/labels-annotations-taints/)

← Quay lại [Roadmap](ROADMAP.md) · [README](../README.md)
