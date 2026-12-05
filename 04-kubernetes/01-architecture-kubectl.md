# Bài 1: Kiến trúc Kubernetes & kubectl

> Giai đoạn 4: Kubernetes · Cấp độ: 🟢 Cơ bản · [← Bài trước](../03-docker/14-orchestration.md) · [Roadmap](ROADMAP.md) · [Bài sau →](02-pod.md)

> **Bối cảnh:** ở [Docker bài 14](../03-docker/14-orchestration.md) bạn đã chạy thử `bookstore-api` trên một cluster kind **một node** và lướt qua Pod, Deployment, Service, Ingress. Giai đoạn này đi chậm và sâu hơn: hiểu từng thành phần bên trong cluster làm gì, vì sao `kubectl apply` "tự sửa" được hệ thống, và dựng một cluster kind **nhiều node** dùng cho toàn bộ 16 bài.

## 🎯 Mục tiêu

- Giải thích vai trò từng thành phần **control plane** (kube-apiserver, etcd, kube-scheduler, kube-controller-manager) và **worker node** (kubelet, kube-proxy, containerd).
- Mô tả luồng đi của một lệnh `kubectl apply` từ máy bạn tới khi container chạy.
- Hiểu mô hình **declarative** và **reconcile loop**, phân biệt `spec` với `status`.
- Chọn công cụ cluster local phù hợp (kind, minikube, k3d) và tạo cluster kind 3 node cho cả giai đoạn.
- Dùng thành thạo `kubectl`: `get`, `describe`, `apply`, `delete`, `logs`, `exec`, `explain`, context & kubeconfig.

## 🧰 Chuẩn bị

- Docker Engine/Docker Desktop đang chạy (kind tạo mỗi node là một container Docker). Cấp cho Docker tối thiểu **4 CPU, 8 GB RAM** để chạy 3 node + bookstore stack.
- Cài `kubectl` (phiên bản lệch tối đa ±1 minor so với cluster) và `kind` theo hướng dẫn chính thức (link cuối bài).

```bash
docker version --format '{{.Server.Version}}'
kubectl version --client
kind version
```

Output minh họa:

```
27.3.1
Client Version: v1.31.2
Kustomize Version: v5.4.2
kind v0.25.0 go1.22.9 linux/amd64
```

> Số phiên bản trên chỉ là **minh họa**. Bài viết dựa trên Kubernetes **1.30+**; mọi tính năng phụ thuộc phiên bản sẽ được ghi chú riêng.

## 📚 Lý thuyết

### Control plane: kube-apiserver, etcd, scheduler, controller-manager

Một cluster Kubernetes gồm **control plane** (bộ não, ra quyết định) và các **worker node** (nơi chạy Pod). Trên cluster production, control plane thường chạy trên 3 máy riêng để chịu lỗi; trên managed K8s (EKS/GKE/AKS) nhà cung cấp quản lý hộ và bạn không nhìn thấy nó.

```
                ┌───────────────────────── CONTROL PLANE ─────────────────────────┐
 kubectl ──────►│  kube-apiserver  ◄──────► etcd (key-value, nguồn sự thật duy nhất)  │
 CI/CD   HTTPS  │     ▲      ▲                                                       │
                │     │      │ watch                                                 │
                │ kube-scheduler   kube-controller-manager   (cloud-controller-manager)│
                └─────┼──────┼───────────────────────────────────────────────────────┘
                      │ watch/update (HTTPS)
        ┌─────────────┴───────────────┐
   ┌────▼──── worker 1 ─────┐   ┌──── worker 2 ──────────┐
   │ kubelet ─CRI─► containerd│   │ kubelet ─CRI─► containerd│
   │ kube-proxy  [Pod][Pod]  │   │ kube-proxy  [Pod][Pod]  │
   └─────────────────────────┘   └─────────────────────────┘
```

| Thành phần | Vai trò | Ghi chú quan trọng |
|-----------|---------|--------------------|
| **kube-apiserver** | Cổng duy nhất vào cluster: REST API, xác thực (authn), phân quyền (authz), admission, validate rồi ghi xuống etcd | Mọi thành phần khác **chỉ nói chuyện với apiserver**, không ai đọc/ghi etcd trực tiếp. Stateless → scale ngang được |
| **etcd** | Kho key-value phân tán (Raft) lưu **toàn bộ** trạng thái cluster | Mất etcd = mất cluster. Cần backup (bài 15). Cụm 3 hoặc 5 member |
| **kube-scheduler** | Chọn node cho Pod mới chưa có `nodeName` | Lọc (filter) node đủ tài nguyên/thỏa ràng buộc → chấm điểm (score) → ghi `spec.nodeName` |
| **kube-controller-manager** | Chạy hàng chục controller: Deployment, ReplicaSet, Node, Job, EndpointSlice, ServiceAccount… | Mỗi controller là một vòng lặp reconcile riêng |
| **cloud-controller-manager** | Tích hợp cloud: tạo Load Balancer, gán route, phát hiện node bị xóa | Chỉ có trên cluster chạy trên cloud |

Điểm mấu chốt: **scheduler không chạy container** — nó chỉ ghi tên node vào Pod. **Controller không chạy container** — nó chỉ tạo/sửa object. Người thực sự khởi động container là **kubelet** trên node.

### Worker node: kubelet, kube-proxy, container runtime (containerd)

| Thành phần | Vai trò |
|-----------|---------|
| **kubelet** | Agent trên mỗi node. Watch apiserver để lấy các Pod được gán cho node mình, gọi container runtime qua **CRI** để pull image, tạo container, chạy probe, mount volume; báo `status` của Pod và node ngược về apiserver |
| **kube-proxy** | Lập trình quy tắc mạng (iptables/IPVS/nftables) để IP ảo của **Service** chuyển tới các Pod phía sau (bài 4). Một số CNI như Cilium có thể thay thế hoàn toàn kube-proxy |
| **Container runtime** | containerd hoặc CRI-O: pull image OCI, tạo container (thông qua runc). Docker Engine **không còn** được dùng trực tiếp từ v1.24 |
| **CNI plugin** | Không phải thành phần lõi nhưng bắt buộc: cấp IP cho Pod và nối mạng giữa các node (Calico, Cilium, Flannel; kind dùng **kindnet**) |

Luồng của `kubectl apply -f deployment.yaml` (replicas: 3):

```
1. kubectl ──HTTPS──► apiserver: authn → authz (RBAC) → admission → validate → lưu Deployment vào etcd
2. Deployment controller (watch) thấy Deployment mới → tạo ReplicaSet
3. ReplicaSet controller thấy RS cần 3 Pod, hiện có 0 → tạo 3 Pod (chưa có nodeName)
4. Scheduler thấy 3 Pod "Pending, chưa gán node" → chọn node → ghi spec.nodeName
5. kubelet trên node được chọn thấy Pod của mình → containerd pull image, start container
6. kubelet cập nhật status (Running, Ready) → EndpointSlice controller thêm IP Pod vào Service
```

Mọi bước đều là "watch apiserver → thấy chênh lệch → hành động → ghi lại vào apiserver". Không có thành phần nào gọi trực tiếp thành phần khác.

### Mô hình khai báo (declarative) & vòng lặp reconcile

**Imperative** (mệnh lệnh): "chạy thêm 1 container", "xóa container X". **Declarative** (khai báo): "tôi muốn luôn có 3 bản bookstore-api image 1.0.0". Kubernetes được thiết kế quanh cách thứ hai.

Mỗi object có hai phần chính:

```yaml
spec:        # DESIRED state — bạn viết
  replicas: 3
status:      # ACTUAL state — controller/kubelet ghi, bạn không sửa
  replicas: 3
  readyReplicas: 2
  availableReplicas: 2
```

Controller chạy vòng lặp vô tận:

```
        ┌────────────────────────────────────────┐
        ▼                                        │
   observe (watch spec + status qua apiserver)   │
        │                                        │
   diff: desired (3) ≠ actual (2) ?              │
        │ có                                     │
   act: tạo thêm 1 Pod ──────────────────────────┘
```

Hệ quả thực tế:
- **Self-healing:** xóa tay một Pod → ReplicaSet tạo lại ngay; node chết → Pod được tạo lại trên node khác.
- **Idempotent:** `kubectl apply` cùng một file 10 lần cho cùng kết quả. File YAML trong Git trở thành "nguồn sự thật" (nền tảng cho GitOps, bài 14).
- **Eventual consistency:** `apply` trả về ngay khi object được lưu vào etcd, không đợi Pod chạy. Muốn chờ: `kubectl rollout status` hoặc `kubectl wait`.
- **Sửa tay bị ghi đè:** nếu bạn `kubectl edit` một Pod do Deployment quản lý, lần reconcile/rollout tiếp theo có thể xóa thay đổi. Hãy sửa ở object cấp cao nhất (Deployment) và tốt nhất là sửa file trong Git.

So sánh ba cách làm việc với kubectl:

| Cách | Ví dụ | Khi nào dùng |
|------|-------|--------------|
| Imperative command | `kubectl create deployment api --image=...`, `kubectl scale` | Thử nhanh, thi CKAD, sinh YAML khung |
| Imperative object config | `kubectl create -f x.yaml`, `kubectl replace -f x.yaml` | Hiếm dùng |
| **Declarative object config** | `kubectl apply -f k8s/` | **Chuẩn cho dự án thật**, CI/CD, GitOps |

Mẹo: dùng lệnh imperative để **sinh YAML** rồi chỉnh và lưu vào Git:

```bash
kubectl create deployment bookstore-api --image=ghcr.io/<user>/bookstore-api:1.0.0 \
  --replicas=2 --port=8080 --dry-run=client -o yaml > deployment.yaml
```

### Cài đặt cluster local: kind, minikube, k3d

| Tiêu chí | **kind** | minikube | k3d |
|---------|---------|----------|-----|
| Cách chạy node | Mỗi node là một container Docker | VM hoặc container (driver docker, hyperkit, hyperv…) | Container Docker chạy **k3s** |
| Bản Kubernetes | Upstream (kubeadm), đúng chuẩn | Upstream | k3s (bản rút gọn, đạt chuẩn conformance) |
| Nhiều node | Dễ, khai báo trong file config | Có (`--nodes`) | Dễ |
| Tốc độ tạo | ~1 phút | 1–3 phút | Rất nhanh |
| Addon có sẵn | Ít (CNI kindnet, StorageClass local-path) | Nhiều (`minikube addons enable ingress`, dashboard, metrics-server) | Traefik, local-path, servicelb |
| Phù hợp | CI, test manifest, học sát upstream | Người mới thích addon "một lệnh" | Máy yếu, cần nhanh |

Giai đoạn này dùng **kind** vì nó là upstream Kubernetes, chạy được trong CI, và dễ tạo nhiều node để quan sát scheduling.

**File cấu hình kind cho cả giai đoạn** — `kind-config.yaml`:

```yaml
# kind-config.yaml – cluster "bookstore": 1 control-plane + 2 worker
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: bookstore
nodes:
  - role: control-plane
    # Map cổng host → cổng của container node control-plane
    extraPortMappings:
      - containerPort: 80        # HTTP cho Ingress controller (bài 8)
        hostPort: 80
        protocol: TCP
      - containerPort: 443       # HTTPS cho Ingress controller (bài 8)
        hostPort: 443
        protocol: TCP
      - containerPort: 30080     # NodePort demo (bài 4)
        hostPort: 30080
        protocol: TCP
  - role: worker
  - role: worker
```

- `extraPortMappings` chỉ khai báo được **lúc tạo cluster**; muốn thêm phải xóa và tạo lại — vì vậy ta khai báo sẵn từ bài 1.
- Nếu cổng 80/443 trên máy đã bị chiếm (IIS, Apache, Docker Desktop khác…), đổi `hostPort` thành 8080/8443 và nhớ dùng cổng đó ở bài 8.
- Có thể ghim phiên bản Kubernetes bằng `image: kindest/node:<tag>@sha256:<digest>` cho từng node; tag/digest hợp lệ được liệt kê trong release notes của kind. Không ghim thì kind dùng node image mặc định của phiên bản kind đó.

### kubectl: get, describe, apply, delete, logs, exec, context & kubeconfig

**Cú pháp chung:** `kubectl <động từ> <loại> [<tên>] [-n namespace] [flags]`.

| Lệnh | Tác dụng | Ví dụ |
|------|----------|-------|
| `get` | Liệt kê object | `kubectl get pods -o wide`, `kubectl get deploy,svc -n bookstore` |
| `describe` | Chi tiết + **Events** (rất quan trọng khi debug) | `kubectl describe pod bookstore-api-7d9c...` |
| `apply` | Tạo/cập nhật theo file (declarative) | `kubectl apply -f k8s/` |
| `diff` | Xem trước thay đổi trước khi apply | `kubectl diff -f k8s/` |
| `delete` | Xóa | `kubectl delete -f k8s/`, `kubectl delete pod x` |
| `logs` | Log container | `kubectl logs -f deploy/bookstore-api` |
| `exec` | Chạy lệnh trong container | `kubectl exec -it pod/x -- sh` |
| `explain` | Tài liệu field ngay trong terminal | `kubectl explain deployment.spec.strategy` |
| `api-resources` | Liệt kê loại object, short name, API group | `kubectl api-resources` |
| `get events` | Sự kiện trong namespace | `kubectl get events --sort-by=.metadata.creationTimestamp` |

Short name hay dùng: `po` (pods), `deploy`, `rs`, `svc`, `ns`, `cm` (configmaps), `pvc`, `pv`, `sts` (statefulsets), `ing` (ingresses), `no` (nodes).

**Định dạng output:**

```bash
kubectl get pods -o wide                       # thêm IP, NODE
kubectl get deploy bookstore-api -o yaml       # toàn bộ object (cả status)
kubectl get pods -o jsonpath='{.items[*].metadata.name}'
kubectl get pods -o custom-columns=NAME:.metadata.name,NODE:.spec.nodeName
kubectl get pods --show-labels
kubectl get pods -w                            # watch thay đổi liên tục
```

`kubectl explain` giúp bạn không cần thuộc lòng schema:

```bash
kubectl explain pod.spec.containers.resources
```

Output minh họa (rút gọn):

```
KIND:       Pod
VERSION:    v1

FIELD: resources <ResourceRequirements>

DESCRIPTION:
    Compute Resources required by this container. Cannot be updated.
    ...
FIELDS:
  claims        <[]ResourceClaim>
  limits        <map[string]Quantity>
  requests      <map[string]Quantity>
```

**kubeconfig & context.** kubectl đọc file `~/.kube/config` (hoặc biến `KUBECONFIG`, có thể nối nhiều file bằng `:` trên Linux/macOS, `;` trên Windows). File gồm ba danh sách:

```yaml
apiVersion: v1
kind: Config
clusters:            # địa chỉ apiserver + CA
  - name: kind-bookstore
    cluster:
      server: https://127.0.0.1:52811
      certificate-authority-data: LS0t...
users:               # thông tin xác thực (cert, token, exec plugin)
  - name: kind-bookstore
    user:
      client-certificate-data: LS0t...
      client-key-data: LS0t...
contexts:            # cặp (cluster, user, namespace mặc định)
  - name: kind-bookstore
    context:
      cluster: kind-bookstore
      user: kind-bookstore
      namespace: bookstore
current-context: kind-bookstore
```

```bash
kubectl config get-contexts
kubectl config current-context
kubectl config use-context kind-bookstore
kubectl config set-context --current --namespace=bookstore   # đổi namespace mặc định
kubectl config view --minify                                # chỉ context hiện tại
```

Output minh họa `kubectl config get-contexts`:

```
CURRENT   NAME              CLUSTER           AUTHINFO          NAMESPACE
*         kind-bookstore    kind-bookstore    kind-bookstore    bookstore
          prod-eks          prod-eks          prod-admin
```

> Khi làm việc với nhiều cluster, **luôn kiểm tra context hiện tại** trước lệnh `delete`/`apply`. Công cụ như `kubectx`/`kubens` hoặc hiển thị context trên prompt shell giúp tránh "xóa nhầm production".

## 🧪 Thực hành (Lab)

**Mục tiêu:** tạo cluster kind 3 node `bookstore`, khám phá các thành phần, tạo namespace `bookstore` và quan sát reconcile loop.

**Bước 1 — Tạo cluster từ file config:**

```bash
mkdir -p ~/bookstore-k8s && cd ~/bookstore-k8s
# tạo file kind-config.yaml như phần Lý thuyết
kind create cluster --config kind-config.yaml
```

Kết quả mong đợi (minh họa):

```
Creating cluster "bookstore" ...
 ✓ Ensuring node image (kindest/node:v1.31.2) 🖼
 ✓ Preparing nodes 📦 📦 📦
 ✓ Writing configuration 📜
 ✓ Starting control-plane 🕹️
 ✓ Installing CNI 🔌
 ✓ Installing StorageClass 💾
 ✓ Joining worker nodes 🚜
Set kubectl context to "kind-bookstore"
```

**Bước 2 — Kiểm tra node:**

```bash
kubectl get nodes -o wide
docker ps --format 'table {{.Names}}\t{{.Ports}}'
```

Kết quả (minh họa):

```
NAME                      STATUS   ROLES           AGE   VERSION   INTERNAL-IP   OS-IMAGE                         CONTAINER-RUNTIME
bookstore-control-plane   Ready    control-plane   90s   v1.31.2   172.18.0.4    Debian GNU/Linux 12 (bookworm)   containerd://1.7.18
bookstore-worker          Ready    <none>          70s   v1.31.2   172.18.0.2    Debian GNU/Linux 12 (bookworm)   containerd://1.7.18
bookstore-worker2         Ready    <none>          70s   v1.31.2   172.18.0.3    Debian GNU/Linux 12 (bookworm)   containerd://1.7.18
```

`docker ps` cho thấy 3 container node; container `bookstore-control-plane` publish các cổng 80, 443, 30080 và một cổng ngẫu nhiên cho apiserver (6443).

**Bước 3 — Nhìn thấy control plane:** trên kind (dựng bằng kubeadm), các thành phần control plane chạy dưới dạng **static Pod** trong namespace `kube-system`:

```bash
kubectl get pods -n kube-system -o wide
```

Kết quả (minh họa, rút gọn cột):

```
NAME                                              READY   STATUS    NODE
coredns-7c65d6cfc9-4xk2p                          1/1     Running   bookstore-control-plane
coredns-7c65d6cfc9-l8z7q                          1/1     Running   bookstore-control-plane
etcd-bookstore-control-plane                      1/1     Running   bookstore-control-plane
kindnet-2bqfx                                     1/1     Running   bookstore-worker
kube-apiserver-bookstore-control-plane            1/1     Running   bookstore-control-plane
kube-controller-manager-bookstore-control-plane   1/1     Running   bookstore-control-plane
kube-proxy-9pd6m                                  1/1     Running   bookstore-worker
kube-scheduler-bookstore-control-plane            1/1     Running   bookstore-control-plane
```

kubelet và containerd **không** phải Pod — chúng là process trên node. Kiểm tra:

```bash
docker exec bookstore-worker systemctl is-active kubelet containerd   # node kind chạy systemd
docker exec bookstore-worker crictl ps     # crictl: CLI nói chuyện với CRI
```

**Bước 4 — Namespace làm việc:**

```bash
kubectl create namespace bookstore
kubectl config set-context --current --namespace=bookstore
kubectl config view --minify -o jsonpath='{..namespace}'; echo
```

Kết quả: in ra `bookstore`. Từ nay các lệnh không có `-n` sẽ chạy trong namespace này (bài 6 đi sâu về namespace).

**Bước 5 — Quan sát reconcile loop:**

```bash
kubectl create deployment hello --image=nginx:1.27-alpine --replicas=3
kubectl get pods -l app=hello -o wide
```

Ở terminal thứ hai: `kubectl get pods -l app=hello -w`. Quay lại terminal đầu:

```bash
kubectl delete pod -l app=hello --wait=false
```

Kết quả: 3 Pod cũ chuyển `Terminating`, 3 Pod mới (tên khác) xuất hiện gần như ngay lập tức và rải trên 2 worker. Xem controller đã làm gì:

```bash
kubectl get events --sort-by=.metadata.creationTimestamp | tail -n 12
```

Bạn sẽ thấy các event `SuccessfulCreate` (từ replicaset-controller), `Scheduled` (từ default-scheduler), `Pulled`/`Created`/`Started` (từ kubelet) — đúng như luồng 6 bước ở trên.

**Bước 6 — Spec vs status:**

```bash
kubectl get deploy hello -o jsonpath='{.spec.replicas} {.status.readyReplicas}{"\n"}'
kubectl scale deploy hello --replicas=5
kubectl get deploy hello -o jsonpath='{.spec.replicas} {.status.readyReplicas}{"\n"}'
```

Lần đầu in `3 3`; ngay sau scale có thể in `5 3` rồi vài giây sau `5 5` — đó chính là khoảng thời gian controller đang "đuổi theo" desired state.

**Bước 7 — Thử `explain`, `diff`, sinh YAML:**

```bash
kubectl get deploy hello -o yaml > hello.yaml     # xem object đầy đủ
kubectl create deployment hello --image=nginx:1.27-alpine --replicas=2 \
  --dry-run=client -o yaml > hello-clean.yaml
kubectl diff -f hello-clean.yaml                   # thấy replicas 5 -> 2
kubectl apply -f hello-clean.yaml
kubectl delete -f hello-clean.yaml
```

> `kubectl apply` lên object đã được tạo bằng `kubectl create` sẽ in cảnh báo thiếu annotation `last-applied-configuration` — vô hại, kubectl tự bổ sung. Đây là lý do nên thống nhất dùng `apply` ngay từ đầu.

**Bước 8 — (Giữ cluster):** **không** xóa cluster; các bài sau tiếp tục dùng `kind-bookstore`. Khi cần dừng hẳn: `kind delete cluster --name bookstore`.

## ⚠️ Lỗi thường gặp & Best practices

- **`The connection to the server localhost:8080 was refused`** → kubectl không tìm thấy kubeconfig/context. Kiểm tra `kubectl config current-context`, biến `KUBECONFIG`; với kind chạy `kind export kubeconfig --name bookstore`.
- **Docker Desktop thiếu RAM** → node `NotReady`, Pod `Pending` vì không đủ tài nguyên. Tăng RAM cho Docker hoặc bớt worker.
- **Cổng 80/443 bị chiếm** → `kind create cluster` lỗi `port is already allocated`. Đổi `hostPort` trong config.
- **Sửa object con thay vì object cha** (`kubectl edit pod` của Deployment) → thay đổi mất. Sửa Deployment.
- **Nhầm context** → chạy lệnh lên cluster sai. Đặt namespace/context rõ ràng, hiển thị trên prompt, dùng `--context` trong script.
- **kubectl lệch phiên bản quá xa cluster** → field mới không nhận, cảnh báo. Giữ kubectl trong khoảng ±1 minor.
- Best practice: mọi manifest nằm trong Git, áp dụng bằng `kubectl apply` (sau này là Helm/GitOps); `kubectl diff` trước khi apply.
- Best practice: khi debug luôn bắt đầu bằng `kubectl describe` (xem **Events**) rồi mới tới `logs`.

## 💼 Câu hỏi phỏng vấn

1. Kể tên các thành phần của control plane và vai trò của từng cái.
<details><summary>Đáp án</summary>

kube-apiserver: cổng REST duy nhất, xác thực, phân quyền, admission, lưu vào etcd. etcd: kho key-value phân tán lưu toàn bộ trạng thái. kube-scheduler: gán node cho Pod chưa có node dựa trên filter/score. kube-controller-manager: chạy các controller (Deployment, ReplicaSet, Node, Job, EndpointSlice…) thực hiện reconcile. Trên cloud có thêm cloud-controller-manager để tích hợp load balancer, route, node của cloud.
</details>

2. Điều gì xảy ra khi bạn chạy `kubectl apply -f deployment.yaml`?
<details><summary>Đáp án</summary>

kubectl gửi request tới apiserver → authn, authz (RBAC), admission (mutating rồi validating), validate schema → ghi Deployment vào etcd. Deployment controller tạo ReplicaSet; ReplicaSet controller tạo Pod; scheduler gán node cho Pod; kubelet trên node đó gọi container runtime qua CRI để pull image và chạy container, rồi báo status. EndpointSlice controller thêm Pod ready vào Service. `apply` trả về ngay sau khi lưu, không đợi Pod chạy.
</details>

3. Scheduler có khởi động container không?
<details><summary>Đáp án</summary>

Không. Scheduler chỉ chọn node và ghi `spec.nodeName` (binding) cho Pod. kubelet trên node đó mới là thành phần tạo container thông qua container runtime.
</details>

4. Declarative khác imperative thế nào? Reconcile loop là gì?
<details><summary>Đáp án</summary>

Imperative là ra lệnh từng hành động (tạo, xóa, scale). Declarative là mô tả trạng thái mong muốn (`spec`), hệ thống tự tìm cách đạt tới. Reconcile loop: controller liên tục quan sát trạng thái thực (`status`), so với `spec`, hành động để thu hẹp chênh lệch, lặp lại mãi. Nhờ vậy có self-healing và apply idempotent.
</details>

5. Vì sao mọi thành phần chỉ nói chuyện với apiserver mà không truy cập etcd trực tiếp?
<details><summary>Đáp án</summary>

Để tập trung xác thực, phân quyền, validate, admission và audit tại một điểm; giữ etcd được bảo vệ (chỉ apiserver có cert truy cập); cung cấp cơ chế watch hiệu quả và versioning (resourceVersion, optimistic concurrency). Các thành phần có thể thay thế/scale độc lập vì giao tiếp qua API chuẩn.
</details>

6. kube-proxy làm gì? Nó có nằm trên đường đi của mọi packet không?
<details><summary>Đáp án</summary>

kube-proxy watch Service và EndpointSlice rồi lập trình quy tắc iptables/IPVS/nftables trên node để IP ảo của Service được DNAT tới IP Pod. Ở các chế độ này nó **không** proxy packet trong userspace — packet được kernel xử lý; kube-proxy chỉ cập nhật quy tắc. Một số CNI (Cilium eBPF) có thể thay thế kube-proxy.
</details>

7. Nếu control plane chết hoàn toàn, các Pod đang chạy có chết không?
<details><summary>Đáp án</summary>

Không ngay lập tức. kubelet và container runtime vẫn giữ container chạy, quy tắc kube-proxy đã cài vẫn hoạt động. Nhưng không thể thay đổi gì: không deploy, không scale, không self-healing khi Pod/node lỗi, không cập nhật Endpoint. Vì vậy production cần control plane HA (3 node, etcd 3/5 member).
</details>

8. kubeconfig gồm những phần nào? Context là gì?
<details><summary>Đáp án</summary>

Ba danh sách: `clusters` (server URL, CA), `users` (cert/token/exec plugin), `contexts` (bộ ba cluster + user + namespace mặc định), và `current-context`. Context cho phép chuyển nhanh giữa nhiều cluster/tài khoản/namespace bằng `kubectl config use-context`.
</details>

9. So sánh kind, minikube, k3d. Khi nào chọn cái nào?
<details><summary>Đáp án</summary>

kind: node là container Docker, Kubernetes upstream qua kubeadm, nhiều node dễ, rất hợp CI và học sát chuẩn. minikube: VM hoặc container, nhiều addon tiện cho người mới. k3d: chạy k3s trong Docker, rất nhẹ và nhanh, hợp máy yếu. Production thì không dùng cả ba; dùng kubeadm hoặc managed K8s.
</details>

## 🏋️ Bài tập

**Cơ bản**
- Dùng `kubectl api-resources` liệt kê các resource thuộc API group `apps` và các resource **không** namespaced (`--namespaced=false`).
- Dùng `kubectl explain` tìm ý nghĩa của `deployment.spec.revisionHistoryLimit` và `pod.spec.terminationGracePeriodSeconds`.

**Trung bình**
- Tạo thêm cluster kind thứ hai tên `scratch` (1 node, không file config). Chuyển qua lại giữa hai context, tạo Pod nginx ở `scratch` và chứng minh nó không thấy ở `bookstore`. Xóa `scratch` sau đó.
- Viết lệnh `kubectl get` với `-o custom-columns` in ra: tên Pod, node, IP, image của container đầu tiên cho mọi Pod trong `kube-system`.

**Nâng cao**
- Vào node control-plane (`docker exec -it bookstore-control-plane bash`), xem thư mục `/etc/kubernetes/manifests/`. Giải thích static Pod là gì, thử đổi một flag vô hại của kube-scheduler (ví dụ `--v=3`) và quan sát kubelet tự khởi động lại Pod scheduler.
- Dùng `kubectl get --raw /api/v1/namespaces/bookstore/pods | head -c 400` và `kubectl get pods -v=6` để thấy kubectl chỉ là một REST client. Ghi lại URL mà kubectl gọi.

## 🔗 Tài liệu tham khảo

- [Kubernetes – Cluster Architecture](https://kubernetes.io/docs/concepts/architecture/)
- [Kubernetes – Kubernetes Components](https://kubernetes.io/docs/concepts/overview/components/)
- [Kubernetes – Controllers](https://kubernetes.io/docs/concepts/architecture/controller/)
- [Kubernetes – Object Management (declarative vs imperative)](https://kubernetes.io/docs/concepts/overview/working-with-objects/object-management/)
- [Kubernetes – kubectl Quick Reference](https://kubernetes.io/docs/reference/kubectl/quick-reference/)
- [Kubernetes – Configure Access to Multiple Clusters](https://kubernetes.io/docs/tasks/access-application-cluster/configure-access-multiple-clusters/)
- [Kubernetes – Install Tools (kubectl, kind, minikube)](https://kubernetes.io/docs/tasks/tools/)
- [kind – Quick Start](https://kind.sigs.k8s.io/docs/user/quick-start/)
- [kind – Configuration](https://kind.sigs.k8s.io/docs/user/configuration/)

← Quay lại [Roadmap](ROADMAP.md) · [README](../README.md)
