# Bài 16: Managed K8s, Operator & Service Mesh 🏆

> Giai đoạn 4: Kubernetes · Cấp độ: 🔴 Nâng cao · [← Bài trước](15-cluster-operations.md) · [Roadmap](ROADMAP.md) · [README →](../README.md)

> **Bối cảnh:** bạn đã tự dựng, bảo mật, giám sát và vận hành cluster cho `bookstore`. Bài cuối nhìn ra bức tranh production: phần lớn công ty **không tự chạy control plane** mà dùng **EKS/GKE/AKS**; Postgres thường được quản lý bởi một **Operator** thay vì StatefulSet viết tay; và khi số service tăng, **service mesh** lo mTLS và chia traffic. Cuối bài là lộ trình chứng chỉ và checklist production.

## 🎯 Mục tiêu

- So sánh **EKS, GKE, AKS**: mô hình trách nhiệm, chi phí, mạng, IAM cho pod, chế độ "autopilot".
- Hiểu **CustomResourceDefinition** và **Operator pattern**; dùng một operator thật (CloudNativePG) cho Postgres của `bookstore`.
- Hiểu **service mesh** (Istio, Linkerd): sidecar/ambient, **mTLS** tự động, **traffic splitting** cho canary.
- Nắm các đòn bẩy **chi phí** và **best practices production**.
- Lên kế hoạch học tiếp và chứng chỉ **KCNA, CKAD, CKA, CKS**.

## 🧰 Chuẩn bị

- Cluster kind (khuyến nghị 3 node, ≥ 8 GB RAM cho Docker khi chạy Istio).
- Helm (Bài 11). CLI `istioctl` — cài theo [Istio Getting Started](https://istio.io/latest/docs/setup/getting-started/); dùng bản `istioctl` cùng phiên bản control plane muốn cài.
- (Tùy chọn, tốn phí) tài khoản AWS/GCP/Azure với CLI `aws`+`eksctl`, `gcloud`, `az` nếu muốn thử cluster managed thật. **Nhớ xóa cluster sau khi thử.**

## 📚 Lý thuyết

### Managed Kubernetes: EKS, GKE, AKS (so sánh)

**Managed Kubernetes**: nhà cung cấp vận hành control plane (apiserver, etcd HA, backup, vá lỗi, nâng cấp control plane); bạn lo workload và (tùy chế độ) node.

```
            Tự dựng (kubeadm)        Managed (node group)        "Autopilot" (GKE Autopilot,
                                                                   EKS Auto Mode, AKS Automatic)
Control plane   BẠN                     Cloud                        Cloud
etcd backup     BẠN                     Cloud                        Cloud
Node, OS, vá    BẠN                     BẠN (có công cụ hỗ trợ)       Cloud
Autoscale node  BẠN                     BẠN cấu hình                  Cloud
Workload, RBAC, BẠN                     BẠN                          BẠN
NetworkPolicy
```

| Tiêu chí | Amazon EKS | Google GKE | Azure AKS |
|----------|-----------|-----------|-----------|
| Phí control plane (tham khảo) | Tính theo giờ mỗi cluster; cao hơn nhiều khi phiên bản vào *extended support* | Phí quản lý cluster theo giờ; có free tier cho một cluster | Tier Free không thu phí control plane; tier Standard/Premium có SLA, tính phí |
| Chế độ ít vận hành | EKS Auto Mode, Fargate | **Autopilot** (tính tiền theo pod requests) | AKS Automatic |
| Mạng pod | VPC CNI: pod nhận IP trong VPC | VPC-native; Dataplane V2 (dựa trên Cilium/eBPF) | Azure CNI (overlay), tùy chọn powered by Cilium |
| IAM cho pod | EKS Pod Identity, IRSA | Workload Identity Federation for GKE | Microsoft Entra Workload ID |
| Đăng nhập cluster | IAM → access entries | Google IAM | Entra ID + Azure RBAC / K8s RBAC |
| Nâng cấp | Chủ động theo version; add-on quản lý riêng | Release channels (Rapid/Regular/Stable), tự nâng cấp | Auto-upgrade channels, planned maintenance |
| Tạo nhanh | `eksctl create cluster` | `gcloud container clusters create-auto` | `az aks create` |

> Giá, tên tính năng và trạng thái GA thay đổi thường xuyên — **luôn kiểm tra trang giá và tài liệu chính thức** của từng cloud trước khi quyết định. Bảng trên để định hướng, không phải báo giá.

Tạo cluster và lấy kubeconfig (ví dụ minh họa; tham số tối thiểu):

```bash
# AWS
eksctl create cluster --name bookstore --region ap-southeast-1 --nodes 3
aws eks update-kubeconfig --name bookstore --region ap-southeast-1

# GCP (Autopilot)
gcloud container clusters create-auto bookstore --region asia-southeast1
gcloud container clusters get-credentials bookstore --region asia-southeast1

# Azure
az group create -n rg-bookstore -l southeastasia
az aks create -g rg-bookstore -n bookstore --node-count 3 --generate-ssh-keys
az aks get-credentials -g rg-bookstore -n bookstore
```

Điểm cần thích nghi khi chuyển `bookstore` từ kind lên cloud:
- **StorageClass**: dùng EBS CSI / Persistent Disk / Azure Disk; Postgres thường chuyển sang **RDS / Cloud SQL / Azure Database for PostgreSQL**.
- **Ingress/Gateway**: controller tích hợp load balancer của cloud (AWS Load Balancer Controller, GKE Gateway, Application Gateway for Containers...) — mỗi Service `LoadBalancer` là một LB tính tiền.
- **Secret**: kéo từ Secrets Manager / Secret Manager / Key Vault qua External Secrets hoặc CSI Secrets Store, xác thực bằng IAM cho pod (không lưu access key trong Secret).
- **Image**: ECR / Artifact Registry / ACR, quyền pull qua IAM của node.

### CRD & Operator pattern

**CustomResourceDefinition (CRD)** mở rộng API Kubernetes bằng kiểu tài nguyên mới — bạn đã dùng nhiều: `ServiceMonitor` (Bài 13), `Application` (Bài 14), `ClusterPolicy` (Bài 12). Bản thân CRD chỉ là **dữ liệu**; cần một **controller** đọc và hành động.

**Operator** = CRD + controller chứa **tri thức vận hành** của một ứng dụng (cài đặt, failover, backup, nâng cấp) — tự động hóa những gì một DBA/SRE làm tay. Vòng lặp reconcile y hệt controller có sẵn của Kubernetes:

```
  kubectl apply  ┌───────────────┐   watch    ┌──────────────────────────────┐
 ──────────────► │ Custom Resource│◄──────────│ Operator (Deployment)         │
                 │ kind: Cluster  │           │ loop:                         │
                 │ instances: 3   │──────────►│  desired = spec               │
                 └───────────────┘  status    │  actual  = pods, PVC, svc...  │
                                              │  diff → tạo/sửa/xóa, failover │
                                              │  cập nhật .status             │
                                              └──────────────────────────────┘
```

Một CRD tối giản (minh họa cấu trúc):

```yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: bookstoreapps.example.com      # <plural>.<group>
spec:
  group: example.com
  scope: Namespaced
  names:
    kind: BookstoreApp
    plural: bookstoreapps
    singular: bookstoreapp
    shortNames: [bsa]
  versions:
    - name: v1alpha1
      served: true
      storage: true
      subresources:
        status: {}
      additionalPrinterColumns:
        - name: Replicas
          type: integer
          jsonPath: .spec.replicas
        - name: Version
          type: string
          jsonPath: .spec.version
      schema:
        openAPIV3Schema:
          type: object
          properties:
            spec:
              type: object
              required: [version]
              properties:
                version:  { type: string }
                replicas: { type: integer, minimum: 1, default: 2 }
                cacheEnabled: { type: boolean, default: true }
            status:
              type: object
              properties:
                readyReplicas: { type: integer }
```

```yaml
apiVersion: example.com/v1alpha1
kind: BookstoreApp
metadata:
  name: bookstore
  namespace: bookstore
spec:
  version: "1.1.0"
  replicas: 3
```

Không có controller, `kubectl get bsa` chỉ trả lại đúng dữ liệu bạn ghi — không có pod nào được tạo. Viết operator: **Kubebuilder**/**Operator SDK** (Go), **Java Operator SDK** (Java — hợp với team Spring), hoặc framework khác. Operator mức độ cao (theo Capability Levels của Operator Framework) lo cả backup, tự chữa lành, tự tune.

Operator thực tế đáng biết: **CloudNativePG** (Postgres), Strimzi (Kafka), cert-manager (Bài 8), Prometheus Operator (Bài 13), External Secrets, Argo CD.

Ví dụ CloudNativePG — Postgres HA 3 instance cho `bookstore`:

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: bookstore-db
  namespace: bookstore
spec:
  instances: 3                 # 1 primary + 2 replica (streaming replication)
  storage:
    size: 1Gi
  bootstrap:
    initdb:
      database: bookstore
      owner: bookstore         # operator tự tạo Secret bookstore-db-app chứa username/password
```

Operator tạo các Service `bookstore-db-rw` (primary), `bookstore-db-ro` (replica), `bookstore-db-r` (bất kỳ) và tự failover khi primary chết. App chỉ cần trỏ `SPRING_DATASOURCE_URL` tới `bookstore-db-rw`.

### Service Mesh: Istio / Linkerd (mTLS, traffic splitting)

Khi có hàng chục service, mỗi service tự lo TLS, retry, timeout, metric... rất tốn công và không đồng nhất. **Service mesh** đưa các chức năng đó xuống **tầng hạ tầng**:

```
Sidecar mode                                   Ambient mode (Istio)
┌──────── Pod api ────────┐                    ┌─ Pod api ─┐     ┌─ Pod redis ─┐
│ app ◄──► proxy (Envoy)  │◄══ mTLS ══►        │   app     │     │   redis     │
└─────────────────────────┘                    └─────┬─────┘     └──────▲──────┘
          ▲ cấu hình, cert                           ▼ L4 mTLS          │
   ┌──────┴──────┐                            ztunnel (DaemonSet/node) ══╝
   │ control plane│ istiod / linkerd-destination   + waypoint proxy (L7, tùy chọn)
   └─────────────┘
```

Chức năng chính: **mTLS** tự động giữa các pod (danh tính theo ServiceAccount), **traffic management** (chia theo trọng số, retry, timeout, circuit breaking, fault injection), **observability** (golden metrics, trace) không sửa code, **authorization policy** theo danh tính.

| | Istio | Linkerd |
|---|-------|---------|
| Proxy | Envoy (sidecar) hoặc ztunnel + waypoint (ambient) | linkerd2-proxy (Rust, nhẹ) |
| Tính năng | Rất đầy đủ (L7 routing, egress gateway, multi-cluster...) | Tập trung: mTLS, metrics, retry, traffic split — đơn giản |
| Độ phức tạp | Cao hơn | Thấp hơn |
| Ghi chú | Ambient mode GA từ Istio 1.24 | Bản *stable* do Buoyant phát hành; mã nguồn mở phát hành dạng *edge* — đọc chính sách phát hành |

Istio — bật mTLS bắt buộc cho namespace:

```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: bookstore
spec:
  mtls:
    mode: STRICT          # chỉ nhận traffic mTLS từ workload trong mesh
```

Istio — canary 90/10 giữa hai phiên bản `bookstore-api`:

```yaml
apiVersion: networking.istio.io/v1
kind: DestinationRule
metadata:
  name: bookstore-api
  namespace: bookstore
spec:
  host: bookstore-api.bookstore.svc.cluster.local
  subsets:
    - name: v1
      labels: { version: v1 }
    - name: v2
      labels: { version: v2 }
---
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: bookstore-api
  namespace: bookstore
spec:
  hosts:
    - bookstore-api.bookstore.svc.cluster.local
  http:
    - route:
        - destination: { host: bookstore-api.bookstore.svc.cluster.local, subset: v1 }
          weight: 90
        - destination: { host: bookstore-api.bookstore.svc.cluster.local, subset: v2 }
          weight: 10
      retries:
        attempts: 2
        perTryTimeout: 2s
      timeout: 5s
```

> Cả Istio và Linkerd đều hỗ trợ **Gateway API** (`HTTPRoute` với `backendRefs` có `weight` — Bài 8) cho traffic splitting; xu hướng là dùng API chuẩn này thay cho CRD riêng của từng mesh. Argo Rollouts (Bài 14) có thể điều khiển trọng số tự động.

Linkerd — cài và inject (minh họa; Linkerd bản mới yêu cầu cài CRD Gateway API trước — xem tài liệu):

```bash
linkerd check --pre
linkerd install --crds | kubectl apply -f -
linkerd install | kubectl apply -f -
linkerd check
kubectl annotate namespace bookstore linkerd.io/inject=enabled
kubectl rollout restart deploy -n bookstore
```

**Khi nào KHÔNG cần mesh:** ít service, team nhỏ, mTLS chưa bắt buộc — chi phí vận hành, độ trễ và tài nguyên của mesh lớn hơn lợi ích. NetworkPolicy + Ingress + thư viện client (Resilience4j) thường đã đủ.

### Chi phí & best practices production

Chi phí Kubernetes trên cloud đến chủ yếu từ: **node (compute)**, **load balancer**, **storage**, **network egress / cross-zone / NAT**, **log & metrics**.

| Đòn bẩy | Cách làm |
|---------|----------|
| Right-sizing | Requests theo số liệu thực (VPA `Off`, Prometheus — Bài 9, 13); requests thừa = tiền trả cho tài nguyên không dùng |
| Autoscaling | HPA + Cluster Autoscaler/Karpenter; scale-to-zero môi trường dev ngoài giờ (KEDA, CronJob scale) |
| Spot / preemptible | Workload stateless chịu được gián đoạn, kèm PDB và nhiều replica |
| Bin packing | Loại node phù hợp; consolidation của Karpenter |
| Dùng chung entrypoint | Một Ingress/Gateway thay vì nhiều Service `LoadBalancer` |
| Quan sát chi phí | OpenCost/Kubecost phân bổ chi phí theo namespace/label (`app.kubernetes.io/part-of`, team) |
| Log/metric | Retention hợp lý, bỏ log debug ở prod, giảm cardinality |

Best practices production đã rải rác qua 16 bài được tổng hợp thành **checklist** ở cuối bài.

### Lộ trình học tiếp & chứng chỉ (CKAD, CKA, CKS)

Chi tiết các chứng chỉ, thứ tự gợi ý và chủ đề nên học tiếp nằm ở mục **🎓 Lộ trình học tiếp & chứng chỉ** cuối bài.

## 🧪 Thực hành (Lab)

**Mục tiêu:** thay Postgres StatefulSet bằng CloudNativePG và thử failover; cài Istio, bật mTLS STRICT, canary 90/10.

**Bước 1 — Cài CloudNativePG**

```bash
helm repo add cnpg https://cloudnative-pg.github.io/charts
helm upgrade --install cnpg cnpg/cloudnative-pg -n cnpg-system --create-namespace --wait
kubectl get crd | grep cnpg.io
```

Kết quả mong đợi: các CRD như `clusters.postgresql.cnpg.io`, `backups.postgresql.cnpg.io`, `scheduledbackups.postgresql.cnpg.io`... (Lệnh cài và phiên bản: đối chiếu tài liệu CloudNativePG hiện hành.)

**Bước 2 — Tạo Cluster Postgres**

```bash
kubectl apply -f cnpg-cluster.yaml
kubectl get cluster -n bookstore -w
# Output minh họa:
# NAME           AGE   INSTANCES   READY   STATUS                     PRIMARY
# bookstore-db   2m    3           3       Cluster in healthy state   bookstore-db-1
kubectl get pod,svc,secret -n bookstore -l cnpg.io/cluster=bookstore-db
```

Trỏ `bookstore-api` sang DB mới: `SPRING_DATASOURCE_URL=jdbc:postgresql://bookstore-db-rw:5432/bookstore`, password lấy từ Secret `bookstore-db-app` key `password` (sửa values Helm Bài 11 hoặc overlay Bài 14). Kiểm tra API hoạt động.

**Bước 3 — Failover**

```bash
kubectl delete pod bookstore-db-1 -n bookstore
kubectl get cluster bookstore-db -n bookstore -w
```

Kết quả mong đợi: trong vài giây tới vài chục giây, `PRIMARY` chuyển sang `bookstore-db-2` (hoặc `-3`); Service `bookstore-db-rw` trỏ primary mới; API có thể lỗi ngắn rồi tự kết nối lại (HikariCP). Pod `bookstore-db-1` được tạo lại làm replica.

**Bước 4 — Cài Istio và đưa namespace vào mesh**

```bash
istioctl install --set profile=demo -y
kubectl label namespace bookstore istio-injection=enabled --overwrite
kubectl rollout restart deploy -n bookstore
kubectl get pod -n bookstore
```

Kết quả mong đợi: pod `bookstore-api` có `2/2` container (app + `istio-proxy`). Pod của CloudNativePG cũng có sidecar nếu bị restart — với lab đơn giản có thể loại trừ bằng label `sidecar.istio.io/inject: "false"` qua `spec.inheritedMetadata` của Cluster, hoặc để nguyên.

> Nếu đã áp NetworkPolicy default-deny (Bài 12), cần cho phép thêm traffic tới `istiod` (namespace `istio-system`, cổng 15012) và cổng 15008/15090... Dễ nhất cho lab: tạm gỡ NetworkPolicy của Bài 12.

**Bước 5 — mTLS STRICT**

```bash
kubectl apply -f peerauthentication.yaml
# Từ namespace KHÔNG có sidecar:
kubectl run curl-out -n default --rm -it --image=curlimages/curl:8.10.1 --restart=Never -- \
  curl -sS -m 5 http://bookstore-api.bookstore/actuator/health
# Từ trong mesh (namespace bookstore):
kubectl run curl-in -n bookstore --rm -it --image=curlimages/curl:8.10.1 --restart=Never -- \
  curl -sS -m 5 http://bookstore-api/actuator/health
```

Kết quả mong đợi: lệnh đầu lỗi kiểu `Connection reset by peer` / `Recv failure` (plaintext bị từ chối); lệnh sau trả `{"status":"UP"}` (sidecar tự mTLS). (Pod `curl-in` có sidecar nên có thể cần vài giây chờ proxy sẵn sàng.)

**Bước 6 — Canary 90/10**

Chuẩn bị hai Deployment `bookstore-api-v1` và `bookstore-api-v2` (thay Deployment hiện tại; selector của Deployment là bất biến nên tạo mới thay vì sửa):
- pod label và `spec.selector.matchLabels` của mỗi Deployment gồm `app.kubernetes.io/name: bookstore-api` **và** `version: v1`/`v2` → hai Deployment không tranh pod của nhau;
- Service `bookstore-api` chỉ chọn `app.kubernetes.io/name: bookstore-api` (bỏ `app.kubernetes.io/instance` nếu chart Bài 11 đang thêm) → endpoint gồm pod của cả hai phiên bản; Istio chia traffic theo subset.

Đặt thêm env để phân biệt phiên bản qua `/actuator/info`:

```yaml
            - name: MANAGEMENT_INFO_ENV_ENABLED
              value: "true"
            - name: INFO_APP_VERSION
              value: v2
```

(v1 đặt `INFO_APP_VERSION=v1`.) Apply DestinationRule + VirtualService ở trên, rồi:

```bash
kubectl run curl-in -n bookstore --rm -it --image=curlimages/curl:8.10.1 --restart=Never -- \
  sh -c 'for i in $(seq 1 200); do curl -s http://bookstore-api/actuator/info; echo; done' \
  | grep -o '"version":"v[12]"' | sort | uniq -c
```

Kết quả mong đợi (minh họa): khoảng `180 "version":"v1"` và `20 "version":"v2"`. Đổi trọng số 50/50 rồi 0/100 để "promote".

**Bước 7 — Dọn dẹp**

```bash
kubectl delete virtualservice,destinationrule,peerauthentication --all -n bookstore
kubectl label namespace bookstore istio-injection-
istioctl uninstall --purge -y
kubectl rollout restart deploy -n bookstore
```

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Nguyên nhân | Cách xử lý |
|-----|-------------|-----------|
| Hóa đơn cloud tăng vọt | Mỗi Service một LoadBalancer, node quá lớn, log không giới hạn | Dùng chung Ingress/Gateway, right-size, retention |
| Pod trên EKS không lấy được IP | VPC CNI hết IP trong subnet | Subnet đủ lớn, prefix delegation, custom networking |
| Xóa CRD làm mất dữ liệu | Xóa CRD = xóa **mọi** custom resource kiểu đó | Không xóa CRD của operator đang dùng; backup trước |
| Operator và người cùng sửa tài nguyên con | Sửa tay Pod/Service do operator quản lý | Chỉ sửa qua custom resource |
| Pod không có sidecar sau khi bật injection | Pod cũ tạo trước khi gắn label | `rollout restart` |
| `503 UF/URX` hoặc connection reset trong mesh | mTLS STRICT với client ngoài mesh, NetworkPolicy chặn cổng mesh | Thêm client vào mesh, mode PERMISSIVE khi chuyển đổi, mở cổng cần thiết |
| Job không bao giờ Complete khi có sidecar | Sidecar chạy mãi | Native sidecar (Istio hỗ trợ), hoặc ambient mode |

**Best practices:**
- Ưu tiên managed control plane và DB managed/operator trừ khi có lý do rõ ràng tự vận hành.
- Dùng operator có cộng đồng mạnh, đọc kỹ cách nó backup/upgrade; kiểm tra restore định kỳ.
- Áp mesh từng bước: PERMISSIVE → STRICT; đo overhead latency/tài nguyên; cân nhắc ambient mode để giảm chi phí sidecar.
- Gắn label chi phí/owner thống nhất (`app.kubernetes.io/*`, `team`) để phân bổ chi phí.

## 💼 Câu hỏi phỏng vấn

1. Managed Kubernetes chịu trách nhiệm gì, bạn vẫn chịu trách nhiệm gì?
<details><summary>Đáp án</summary>

Nhà cung cấp vận hành control plane: apiserver HA, etcd và backup, vá lỗi, nâng cấp control plane, SLA. Bạn vẫn chịu trách nhiệm workload, cấu hình RBAC, NetworkPolicy, Secret, image, nâng cấp node (trừ chế độ autopilot), add-on, chi phí và dữ liệu ứng dụng.
</details>

2. So sánh nhanh EKS, GKE, AKS.
<details><summary>Đáp án</summary>

Cả ba đều là Kubernetes chuẩn đã chứng nhận. GKE mạnh về tự động hóa (Autopilot, release channels, nâng cấp tự động). EKS tích hợp sâu AWS (VPC CNI cho pod IP trong VPC, IAM qua Pod Identity/IRSA), có Auto Mode. AKS tích hợp Entra ID, tier Free không tính phí control plane, có AKS Automatic. Lựa chọn thường theo cloud chính của tổ chức hơn là khác biệt kỹ thuật.
</details>

3. CRD và Operator khác nhau thế nào?
<details><summary>Đáp án</summary>

CRD chỉ định nghĩa kiểu tài nguyên mới (schema) để API server lưu và phục vụ. Operator là controller theo dõi các custom resource đó và reconcile hệ thống thực theo spec, mã hóa tri thức vận hành (failover, backup, upgrade). CRD không có controller chỉ là dữ liệu.
</details>

4. Có nên chạy database trên Kubernetes?
<details><summary>Đáp án</summary>

Được nếu có operator trưởng thành (CloudNativePG...), storage tin cậy, quy trình backup/restore đã diễn tập và đội ngũ hiểu vận hành. Nếu không, dịch vụ managed (RDS, Cloud SQL) thường an toàn và tiết kiệm công sức hơn. StatefulSet viết tay không có failover/backup tự động là lựa chọn kém cho production.
</details>

5. Service mesh giải quyết vấn đề gì? Khi nào không nên dùng?
<details><summary>Đáp án</summary>

Cung cấp mTLS tự động và danh tính dịch vụ, chính sách truy cập, traffic management (chia trọng số, retry, timeout, fault injection) và telemetry đồng nhất mà không sửa code. Không nên dùng khi hệ thống nhỏ, chưa có yêu cầu mTLS/traffic phức tạp, hoặc team chưa đủ năng lực vận hành — vì thêm độ phức tạp, độ trễ và tài nguyên.
</details>

6. Sidecar mode và ambient mode của Istio khác nhau ra sao?
<details><summary>Đáp án</summary>

Sidecar: mỗi pod có một Envoy proxy, đầy đủ L7 nhưng tốn tài nguyên, phải restart pod để inject/nâng cấp. Ambient: ztunnel chạy theo node xử lý L4 và mTLS, waypoint proxy tùy chọn cho L7 theo namespace/service; không cần sidecar nên nhẹ hơn và vận hành dễ hơn.
</details>

7. mTLS STRICT và PERMISSIVE khác nhau thế nào, chuyển đổi ra sao?
<details><summary>Đáp án</summary>

PERMISSIVE nhận cả plaintext và mTLS — dùng trong giai đoạn chuyển đổi khi còn client ngoài mesh. STRICT chỉ nhận mTLS. Quy trình: đưa mọi workload vào mesh, theo dõi telemetry xác nhận không còn plaintext, rồi bật STRICT theo namespace, sau đó toàn mesh.
</details>

8. Kể các cách giảm chi phí Kubernetes trên cloud.
<details><summary>Đáp án</summary>

Right-size requests theo số liệu thực; HPA + Cluster Autoscaler/Karpenter; spot instance cho workload stateless; tắt môi trường dev ngoài giờ; dùng chung Ingress/Gateway thay vì nhiều LoadBalancer; giảm traffic cross-zone/NAT; giới hạn retention log/metric; theo dõi chi phí theo namespace/team bằng OpenCost/Kubecost.
</details>

## 🏋️ Bài tập

**Cơ bản**
- Lập bảng so sánh chi phí ước tính một tháng cho `bookstore` (3 node nhỏ, 1 LB, DB managed) trên cả ba cloud dùng công cụ tính giá chính thức.
- Tạo CRD `BookstoreApp` ở trên, apply một object, thử tạo object vi phạm schema (`replicas: 0`) và quan sát lỗi validation.

**Trung bình**
- Cấu hình `ScheduledBackup` của CloudNativePG đẩy backup lên MinIO (S3) và thực hiện restore sang cluster mới bằng `bootstrap.recovery`.
- Dùng Gateway API `HTTPRoute` (với Istio làm implementation) để chia traffic 80/20 thay cho VirtualService.

**Nâng cao**
- Viết operator tối giản bằng Java Operator SDK cho `BookstoreApp`: reconcile thành Deployment + Service, cập nhật `.status.readyReplicas`.
- Kết hợp Argo Rollouts + Istio: canary tự động theo error rate từ Prometheus, abort khi vượt ngưỡng.

## 🔗 Tài liệu tham khảo

- [Amazon EKS – User Guide](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html)
- [Google Kubernetes Engine documentation](https://cloud.google.com/kubernetes-engine/docs)
- [Azure Kubernetes Service (AKS) documentation](https://learn.microsoft.com/en-us/azure/aks/)
- [Kubernetes – Custom Resources](https://kubernetes.io/docs/concepts/extend-kubernetes/api-extension/custom-resources/)
- [Kubernetes – Extend the API with CustomResourceDefinitions](https://kubernetes.io/docs/tasks/extend-kubernetes/custom-resources/custom-resource-definitions/)
- [Kubernetes – Operator pattern](https://kubernetes.io/docs/concepts/extend-kubernetes/operator/)
- [Istio – Getting Started](https://istio.io/latest/docs/setup/getting-started/)
- [Istio – Traffic Shifting](https://istio.io/latest/docs/tasks/traffic-management/traffic-shifting/)
- [Istio – Mutual TLS Migration](https://istio.io/latest/docs/tasks/security/authentication/mtls-migration/)
- [Linkerd – Getting Started](https://linkerd.io/2/getting-started/)
- [Kubernetes – Production environment](https://kubernetes.io/docs/setup/production-environment/)
- [Kubernetes – Training & Certification](https://kubernetes.io/training/)

## 🎓 Lộ trình học tiếp & chứng chỉ

Bạn đã đi hết Giai đoạn 4: từ Pod đầu tiên tới cluster được bảo mật, giám sát, triển khai bằng GitOps và vận hành như production.

**Chứng chỉ CNCF / Linux Foundation**

| Chứng chỉ | Dành cho | Hình thức | Bài liên quan |
|-----------|----------|-----------|---------------|
| **KCNA** – Kubernetes and Cloud Native Associate | Người mới, vai trò không thuần kỹ thuật | Trắc nghiệm online | 1–6, tổng quan hệ sinh thái |
| **CKAD** – Certified Kubernetes Application Developer | Developer viết và deploy app | Thực hành trên terminal, ~2 giờ | 1–12 |
| **CKA** – Certified Kubernetes Administrator | Người vận hành cluster | Thực hành, ~2 giờ | 1–12 + **15** |
| **CKS** – Certified Kubernetes Security Specialist | Bảo mật cluster/workload | Thực hành, ~2 giờ; **cần CKA còn hiệu lực** | 12, 15, supply chain (Docker 11) |

> Còn có **KCSA** (Security Associate, trắc nghiệm). Hoàn thành cả 5 (KCNA, KCSA, CKAD, CKA, CKS) được danh hiệu *Kubestronaut*. Thời hạn chứng chỉ (hiện thường là 2 năm), giá, phiên bản Kubernetes dùng trong đề thi và curriculum **thay đổi theo thời gian** — đọc trang chính thức trước khi đăng ký.

**Lộ trình gợi ý:** Developer: KCNA (tùy chọn) → **CKAD** → CKA. DevOps/SRE: **CKA** → CKS. Mẹo thi thực hành: thành thạo `kubectl` mệnh lệnh (`kubectl create ... --dry-run=client -o yaml`), `kubectl explain`, alias và chuyển context; luyện trên kind/kubeadm thật nhiều; chỉ dùng tài liệu kubernetes.io (được phép tra trong kỳ thi).

**Chủ đề nên học tiếp**
1. **Platform engineering**: Internal Developer Platform, Backstage, Crossplane/Cluster API để dựng hạ tầng bằng API Kubernetes.
2. **Infrastructure as Code**: Terraform/OpenTofu dựng EKS/GKE/AKS + bootstrap Argo CD.
3. **eBPF & networking sâu**: Cilium, Hubble, Gateway API nâng cao, multi-cluster.
4. **Supply chain security**: SBOM, SLSA, cosign + Kyverno verify image, runtime security (Falco).
5. **SRE**: SLO/error budget, chaos engineering (Chaos Mesh, Litmus), incident response.
6. **Workload đặc thù**: AI/ML trên Kubernetes (GPU scheduling, Kueue), event-driven với KEDA.

### ✅ Checklist production

**Workload**
- [ ] Image tag bất biến (hoặc digest), từ registry tin cậy, đã quét CVE và ký.
- [ ] `requests` cho mọi container; memory `limits`; QoS phù hợp (Bài 9).
- [ ] startup/readiness/liveness probe đúng ngữ nghĩa; graceful shutdown (preStop + `terminationGracePeriodSeconds`).
- [ ] ≥ 2 replica cho service quan trọng, HPA, PDB, anti-affinity/topology spread qua node/zone (Bài 9, 15).
- [ ] Label chuẩn `app.kubernetes.io/*` và label owner/team.

**Bảo mật**
- [ ] RBAC least privilege; người dùng qua OIDC/IAM; không dùng `cluster-admin` hằng ngày (Bài 12).
- [ ] Mỗi app một ServiceAccount; tắt automount token khi không cần.
- [ ] Pod Security `restricted` (tối thiểu `baseline`) ở namespace ứng dụng; securityContext non-root, read-only rootfs, drop ALL.
- [ ] NetworkPolicy default-deny + allow-list; mTLS (mesh) nếu yêu cầu.
- [ ] Secret không nằm plain trong Git; encryption at rest; External Secrets/Sealed Secrets.
- [ ] Policy-as-code (VAP/Kyverno/Gatekeeper) cho quy tắc tổ chức; audit log bật.

**Vận hành**
- [ ] Control plane HA (hoặc managed); etcd/cluster backup tự động, lưu ngoài cluster, **đã diễn tập restore** (Bài 15).
- [ ] Backup dữ liệu ứng dụng (DB, PV) độc lập với etcd backup.
- [ ] Kế hoạch nâng cấp định kỳ; kiểm tra API deprecated trước khi nâng.
- [ ] Cluster Autoscaler/Karpenter; ResourceQuota/LimitRange theo namespace (Bài 6).

**Quan sát & triển khai**
- [ ] Metrics (Prometheus), logs tập trung, traces; dashboard RED/USE (Bài 13).
- [ ] Alert theo triệu chứng/SLO, có runbook và on-call; giám sát cả pipeline alert.
- [ ] Mọi thay đổi qua Git + PR + GitOps; prod có review/approval; rollback bằng Git (Bài 14).
- [ ] Theo dõi chi phí theo namespace/team; xem lại right-sizing định kỳ.

← Quay lại [Roadmap](ROADMAP.md) · [README](../README.md)
