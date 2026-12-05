# Bài 15: Vận hành cluster

> Giai đoạn 4: Kubernetes · Cấp độ: 🔴 Nâng cao · [← Bài trước](14-gitops-cicd.md) · [Roadmap](ROADMAP.md) · [Bài sau →](16-cloud-operator-mesh.md)

> **Bối cảnh:** kind dựng cluster trong vài giây và che hết phần "ruột". Khi tự vận hành cluster on-premise (hoặc thi **CKA**), bạn phải tự dựng control plane, sao lưu etcd, nâng cấp phiên bản mà không gián đoạn `bookstore-api`, điều khiển pod chạy trên node nào, và chẩn đoán khi node `NotReady` lúc 2 giờ sáng. Bài này dùng **máy ảo thật** cho phần kubeadm/etcd/upgrade, và kind nhiều node cho phần scheduling.

## 🎯 Mục tiêu

- Dựng cluster 1 control-plane + 2 worker bằng **kubeadm** với containerd và CNI.
- **Backup & restore etcd** bằng `etcdctl snapshot save` / `snapshot restore` (và `etcdutl`).
- **Nâng cấp** cluster lên minor kế tiếp theo đúng quy trình, tôn trọng version skew.
- Dùng **cordon/drain/uncordon**, **taint & toleration**, **node affinity**, **pod anti-affinity**, **topology spread**.
- Quy trình **troubleshooting**: node NotReady, Pod Pending, DNS lỗi.

## 🧰 Chuẩn bị

- **Phần A (VM):** 3 máy ảo Ubuntu 24.04 (VirtualBox, Hyper-V, Multipass hoặc cloud): `cp1` (2 vCPU, 4 GB), `w1`, `w2` (2 vCPU, 2–4 GB), cùng mạng, thấy nhau qua IP, có Internet. Ví dụ với Multipass:

```bash
multipass launch 24.04 --name cp1 --cpus 2 --memory 4G --disk 20G
multipass launch 24.04 --name w1  --cpus 2 --memory 3G --disk 20G
multipass launch 24.04 --name w2  --cpus 2 --memory 3G --disk 20G
multipass list
```

- **Phần B (kind):** cluster kind 3 node (`kind-multi.yaml` ở Bài 10) cho taint/affinity/drain nếu không có VM.
- Bài viết ví dụ cài **v1.33** rồi nâng lên **v1.34**. Khi bạn đọc, có thể đã có bản mới hơn — thay số phiên bản tương ứng và đọc release notes.

## 📚 Lý thuyết

### Dựng cluster với kubeadm

**kubeadm** khởi tạo control plane theo chuẩn (chứng chỉ, static pod cho apiserver/etcd/scheduler/controller-manager, kubeconfig) và join node. Nó **không** cài container runtime, kubelet, hay CNI — bạn tự lo.

```
cp1 (control-plane)                         w1, w2 (worker)
┌───────────────────────────────────┐       ┌──────────────────────────┐
│ kubelet (systemd)                 │       │ kubelet (systemd)        │
│  └─ static pods /etc/kubernetes/manifests  │ containerd               │
│      kube-apiserver  etcd         │◄─6443─│ kube-proxy (DaemonSet)   │
│      kube-scheduler  kube-controller-manager│ CNI agent (DaemonSet)   │
│ containerd                        │       └──────────────────────────┘
│ /etc/kubernetes/pki  (CA, certs)  │
└───────────────────────────────────┘
```

Chuẩn bị trên **mọi node**:

```bash
# 1. Tắt swap (kubelet mặc định không chạy khi có swap; hỗ trợ swap là tính năng riêng, cần cấu hình)
sudo swapoff -a
sudo sed -i '/ swap / s/^/#/' /etc/fstab

# 2. Kernel module và sysctl cho mạng container
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
sudo modprobe overlay && sudo modprobe br_netfilter
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF
sudo sysctl --system

# 3. containerd với cgroup driver systemd (khớp kubelet)
sudo apt-get update && sudo apt-get install -y containerd
sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml >/dev/null
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml
grep SystemdCgroup /etc/containerd/config.toml      # phải thấy "SystemdCgroup = true"
sudo systemctl restart containerd

# 4. kubelet, kubeadm, kubectl từ repo chính thức pkgs.k8s.io (mỗi minor một repo)
K8S_MINOR=v1.33
sudo apt-get install -y apt-transport-https ca-certificates curl gpg
sudo mkdir -p -m 755 /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/${K8S_MINOR}/deb/Release.key \
  | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/${K8S_MINOR}/deb/ /" \
  | sudo tee /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl          # chặn apt tự nâng cấp
sudo systemctl enable --now kubelet                 # sẽ restart liên tục tới khi kubeadm init/join — bình thường
```

> Repo cũ `apt.kubernetes.io` đã ngừng; chỉ dùng `pkgs.k8s.io`. Nếu `containerd config default` không có dòng `SystemdCgroup` (bản containerd khác), tham khảo trang Container Runtimes của Kubernetes để đặt đúng section. `kubeadm init` có thể cảnh báo sandbox image (`pause`) của containerd khác bản kubeadm khuyến nghị — chỉnh `sandbox_image`/`sandbox` trong config.toml theo cảnh báo.

Khởi tạo control plane (trên `cp1`):

```bash
sudo kubeadm init \
  --apiserver-advertise-address=<IP_cp1> \
  --pod-network-cidr=192.168.0.0/16        # khớp CNI (Calico mặc định 192.168.0.0/16)
```

Output minh họa (rút gọn):

```
Your Kubernetes control-plane has initialized successfully!
To start using your cluster, you need to run the following as a regular user:
  mkdir -p $HOME/.kube
  sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
  sudo chown $(id -u):$(id -g) $HOME/.kube/config
...
Then you can join any number of worker nodes by running the following on each as root:
kubeadm join 10.0.0.10:6443 --token abcdef.0123456789abcdef \
        --discovery-token-ca-cert-hash sha256:1f2e...
```

Cài CNI (node chỉ `Ready` khi có CNI). Ví dụ Calico theo operator — lấy URL đúng phiên bản trong tài liệu Calico:

```bash
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/<VERSION>/manifests/tigera-operator.yaml
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/<VERSION>/manifests/custom-resources.yaml
```

Join worker (trên `w1`, `w2`) bằng lệnh `kubeadm join` đã in. Token hết hạn sau 24h; tạo lại: `kubeadm token create --print-join-command`.

Chứng chỉ kubeadm có hạn **1 năm** (tự gia hạn khi `kubeadm upgrade`):

```bash
sudo kubeadm certs check-expiration
sudo kubeadm certs renew all     # sau đó restart các static pod control-plane
```

### Backup & restore etcd

etcd chứa **toàn bộ trạng thái cluster** (mọi object, Secret). Mất etcd = mất cluster. Backup etcd **không** gồm dữ liệu trong PersistentVolume (dùng Velero/snapshot CSI cho phần đó).

Trên kubeadm, etcd là static pod, chứng chỉ ở `/etc/kubernetes/pki/etcd/`. Cài `etcdctl`/`etcdutl` cùng phiên bản với etcd đang chạy (xem tag image: `kubectl -n kube-system get pod etcd-cp1 -o jsonpath='{.spec.containers[0].image}'`), tải từ trang release của etcd.

**Backup** (chạy trên control-plane):

```bash
sudo mkdir -p /backup
sudo ETCDCTL_API=3 etcdctl \
  --endpoints=https://127.0.0.1:2379 \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  snapshot save /backup/etcd-$(date +%F-%H%M).db
# Output minh họa:
# Snapshot saved at /backup/etcd-2026-12-05-0930.db

sudo etcdutl snapshot status /backup/etcd-2026-12-05-0930.db -w table
# +----------+----------+------------+------------+
# |   HASH   | REVISION | TOTAL KEYS | TOTAL SIZE |
# +----------+----------+------------+------------+
# | 3c1f9a2b |    48213 |       1520 |     6.2 MB |
# +----------+----------+------------+------------+
```

> `ETCDCTL_API=3` là mặc định từ etcd 3.4 (viết rõ cho chắc, nhiều tài liệu/kỳ thi vẫn ghi). Từ etcd 3.5, `etcdctl snapshot status/restore` bị **deprecated** để chuyển sang `etcdutl`; ở etcd 3.6 hai lệnh này đã chuyển hẳn sang `etcdutl`. `snapshot save` vẫn thuộc `etcdctl` (cần kết nối tới etcd đang chạy).

**Restore** (cluster 1 control-plane, etcd stacked):

```bash
# 1. Dừng control plane: kubelet tự dừng static pod khi manifest biến mất
sudo mkdir -p /root/manifests-bak
sudo mv /etc/kubernetes/manifests/*.yaml /root/manifests-bak/
sudo crictl ps | grep -E 'etcd|kube-apiserver'      # đợi tới khi không còn

# 2. Restore snapshot ra data dir mới
sudo etcdutl snapshot restore /backup/etcd-2026-12-05-0930.db --data-dir /var/lib/etcd-restore
#   etcd 3.5 cũng có thể dùng (deprecated):
#   sudo ETCDCTL_API=3 etcdctl snapshot restore /backup/etcd-....db --data-dir /var/lib/etcd-restore

# 3. Thay data dir cũ (giữ bản cũ để phòng hờ)
sudo mv /var/lib/etcd /var/lib/etcd.old
sudo mv /var/lib/etcd-restore /var/lib/etcd

# 4. Khởi động lại control plane
sudo mv /root/manifests-bak/*.yaml /etc/kubernetes/manifests/
sudo systemctl restart kubelet
kubectl get nodes && kubectl get pod -A
```

> Cách khác (hay gặp trong kỳ thi): restore ra thư mục mới rồi sửa `hostPath` của volume `etcd-data` trong `/etc/kubernetes/manifests/etcd.yaml`. Với etcd **nhiều member**, restore trên từng member với `--name`, `--initial-cluster`, `--initial-advertise-peer-urls` — đọc kỹ tài liệu etcd. Sau restore, các controller có thể cần restart để làm mới cache.

### Nâng cấp phiên bản cluster

Quy tắc:
- Chỉ nâng **từng minor một** (1.33 → 1.34), không nhảy cóc.
- Thứ tự: **control plane trước, worker sau**. kubelet được phép cũ hơn kube-apiserver tối đa **3 minor** (từ 1.28; trước đó là 2), không bao giờ mới hơn.
- **Backup etcd trước** khi nâng cấp; đọc changelog (API bị gỡ — dùng `kubectl convert`/công cụ như `pluto` để tìm manifest dùng API cũ).

```
1. Backup etcd
2. cp1:  nâng kubeadm → kubeadm upgrade plan → kubeadm upgrade apply v1.34.x
         drain cp1 → nâng kubelet + kubectl → restart kubelet → uncordon
   (control-plane khác: kubeadm upgrade node thay vì apply)
3. Từng worker: nâng kubeadm → kubeadm upgrade node → drain → nâng kubelet → restart → uncordon
```

```bash
# Trên cp1: chuyển repo sang minor mới
sudo sed -i 's/v1.33/v1.34/' /etc/apt/sources.list.d/kubernetes.list
sudo apt-get update
apt-cache madison kubeadm | head -3                 # chọn bản vá mới nhất, ví dụ 1.34.2-1.1
sudo apt-mark unhold kubeadm
sudo apt-get install -y kubeadm='1.34.2-*'
sudo apt-mark hold kubeadm
sudo kubeadm upgrade plan
sudo kubeadm upgrade apply v1.34.2
```

Output minh họa (cuối):

```
[upgrade] SUCCESS! A control plane node of your cluster was upgraded to "v1.34.2".
```

```bash
kubectl drain cp1 --ignore-daemonsets
sudo apt-mark unhold kubelet kubectl
sudo apt-get install -y kubelet='1.34.2-*' kubectl='1.34.2-*'
sudo apt-mark hold kubelet kubectl
sudo systemctl daemon-reload && sudo systemctl restart kubelet
kubectl uncordon cp1

# Trên mỗi worker (w1 rồi w2): sửa repo + cài kubeadm như trên, sau đó
sudo kubeadm upgrade node
# Từ máy có kubectl:
kubectl drain w1 --ignore-daemonsets --delete-emptydir-data
# Trên w1: cài kubelet/kubectl mới, daemon-reload, restart kubelet
kubectl uncordon w1
kubectl get nodes
```

### Drain, cordon, taint & toleration, node affinity

| Lệnh | Tác dụng |
|------|----------|
| `kubectl cordon w1` | Đánh dấu `SchedulingDisabled` — pod mới không lên, pod cũ ở lại |
| `kubectl drain w1 --ignore-daemonsets --delete-emptydir-data` | Cordon + **evict** mọi pod (tôn trọng PDB — Bài 9) |
| `kubectl uncordon w1` | Cho phép schedule lại (pod cũ **không** tự quay về) |

**Taint** đặt trên **node** để "đuổi" pod; **toleration** đặt trên **pod** để chịu được taint. Toleration chỉ *cho phép*, không *bắt buộc* pod lên node đó — muốn dành riêng node phải kết hợp taint + affinity/nodeSelector.

```bash
kubectl taint nodes w2 dedicated=database:NoSchedule
kubectl taint nodes w2 dedicated=database:NoSchedule-      # gỡ (dấu - ở cuối)
kubectl describe node w2 | grep -A2 Taints
```

| Effect | Ý nghĩa |
|--------|---------|
| `NoSchedule` | Pod không có toleration không được schedule lên |
| `PreferNoSchedule` | Tránh nếu có thể |
| `NoExecute` | Như trên + **evict** pod đang chạy không có toleration (có thể chờ `tolerationSeconds`) |

Postgres chạy riêng trên node `w2` (taint + label + affinity):

```yaml
# Trong pod template của StatefulSet postgres
      tolerations:
        - key: dedicated
          operator: Equal
          value: database
          effect: NoSchedule
      affinity:
        nodeAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            nodeSelectorTerms:
              - matchExpressions:
                  - key: node-role/database         # label tự đặt: kubectl label node w2 node-role/database=true
                    operator: In
                    values: ["true"]
```

`bookstore-api` trải đều các node, tránh 2 replica cùng node:

```yaml
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 100
              podAffinityTerm:
                topologyKey: kubernetes.io/hostname
                labelSelector:
                  matchLabels:
                    app.kubernetes.io/name: bookstore-api
      topologySpreadConstraints:
        - maxSkew: 1
          topologyKey: topology.kubernetes.io/zone    # trên cloud: trải đều theo zone
          whenUnsatisfiable: ScheduleAnyway
          labelSelector:
            matchLabels:
              app.kubernetes.io/name: bookstore-api
```

| Cơ chế | Đặt ở | Dùng khi |
|--------|-------|----------|
| `nodeSelector` | Pod | Điều kiện đơn giản: label = giá trị |
| Node affinity `required...` / `preferred...` | Pod | Biểu thức `In/NotIn/Exists/Gt/Lt`, ưu tiên có trọng số |
| Pod affinity / anti-affinity | Pod | Đặt gần / xa pod khác (cache cạnh app; replica khác node) |
| Topology spread | Pod | Cân bằng số pod giữa zone/node |
| Taint / toleration | Node / Pod | Node dành riêng (GPU, DB), node có vấn đề, control-plane |

`IgnoredDuringExecution`: đổi label node sau khi pod đã chạy **không** đuổi pod.

### Troubleshooting: node NotReady, Pod Pending, DNS lỗi

**Node NotReady**

```bash
kubectl get nodes
kubectl describe node w1            # Conditions: Ready, MemoryPressure, DiskPressure, PIDPressure; Events
# SSH vào node:
sudo systemctl status kubelet
sudo journalctl -u kubelet -n 100 --no-pager
sudo systemctl status containerd
sudo crictl ps -a                   # container trên node (thay docker ps)
df -h; free -m
```

| Triệu chứng trong log/describe | Nguyên nhân thường gặp |
|--------------------------------|------------------------|
| `container runtime network not ready: NetworkReady=false ... cni plugin not initialized` | Chưa cài CNI / CNI pod lỗi |
| `failed to run Kubelet: running with swap on is not supported` | Swap bật lại sau reboot (quên sửa fstab) |
| Static pod/container bị kill và tạo lại liên tục, log kubelet nhắc tới cgroup | Lệch cgroup driver kubelet (systemd) ↔ containerd (`SystemdCgroup`) |
| `x509: certificate has expired` | Chứng chỉ hết hạn → `kubeadm certs renew` |
| `DiskPressure=True` | Đầy disk (image, log) → dọn, kubelet GC image |
| Kubelet không kết nối API server | Firewall cổng 6443, IP control-plane đổi |

**Pod Pending** — đọc **Events** trong `kubectl describe pod`:

```
Events (minh họa):
  Warning  FailedScheduling  0/3 nodes are available: 1 node(s) had untolerated taint {node-role.kubernetes.io/control-plane: },
           2 Insufficient memory. preemption: 0/3 nodes are available: ...
```

| Message | Cách xử lý |
|---------|-----------|
| `Insufficient cpu/memory` | Giảm requests, thêm node, Cluster Autoscaler |
| `had untolerated taint` | Thêm toleration hoặc gỡ taint |
| `didn't match Pod's node affinity/selector` | Sửa label node hoặc affinity |
| `pod has unbound immediate PersistentVolumeClaims` | PVC chưa bind: StorageClass sai/không có provisioner |
| `didn't match pod anti-affinity rules` | `required` anti-affinity với ít node hơn replica → dùng `preferred` |
| Không có event, pod không được schedule | Scheduler chết (`kubectl get pod -n kube-system`) |

**DNS lỗi**

```bash
kubectl run dnstest --rm -it --image=busybox:1.36 --restart=Never -- nslookup kubernetes.default
kubectl run dnstest --rm -it --image=busybox:1.36 --restart=Never -- cat /etc/resolv.conf
kubectl get pod -n kube-system -l k8s-app=kube-dns
kubectl logs -n kube-system -l k8s-app=kube-dns
kubectl get endpointslice -n kube-system -l kubernetes.io/service-name=kube-dns
```

Kiểm tra theo thứ tự: CoreDNS pod Running? Service `kube-dns` có endpoint? `resolv.conf` trỏ đúng ClusterIP DNS (thường `10.96.0.10`)? NetworkPolicy có chặn egress port 53 (Bài 12)? Tên đúng dạng `svc.namespace.svc.cluster.local` (Bài 4)? CoreDNS gặp vòng lặp (`Loop ... detected`) khi `/etc/resolv.conf` của node trỏ về `127.0.0.53` (systemd-resolved) — kubelet thường tự xử lý trên Ubuntu, nếu không thì cấu hình `resolvConf` của kubelet.

## 🧪 Thực hành (Lab)

**Phần A — Trên VM**

**Bước 1 — Dựng cluster.** Làm theo mục kubeadm trên 3 VM. Kết quả mong đợi:

```
$ kubectl get nodes -o wide
NAME   STATUS   ROLES           AGE   VERSION   INTERNAL-IP
cp1    Ready    control-plane   10m   v1.33.x   10.0.0.10
w1     Ready    <none>          5m    v1.33.x   10.0.0.11
w2     Ready    <none>          5m    v1.33.x   10.0.0.12
```

Deploy `bookstore-api` + Postgres + Redis (manifest/chart các bài trước; image phải kéo được từ registry). Ghi nhận số pod.

**Bước 2 — Backup etcd, gây "thảm họa", restore**

```bash
# backup như mục Lý thuyết
kubectl delete namespace bookstore          # "thảm họa"
# restore như mục Lý thuyết
kubectl get ns bookstore && kubectl get pod -n bookstore
```

Kết quả mong đợi: namespace và các object quay lại. **Lưu ý:** PVC/PV có thể đã bị xóa cùng dữ liệu trên disk — chứng minh vì sao etcd backup không thay được backup dữ liệu ứng dụng.

**Bước 3 — Nâng cấp 1.33 → 1.34**

Chạy tải nhẹ tới `bookstore-api` (Bài 9) trong suốt quá trình. Nâng cp1, rồi w1, w2. Kết quả mong đợi: `kubectl get nodes` mọi node `v1.34.x`; tải không gián đoạn (nếu API có ≥ 2 replica trên 2 worker + PDB).

**Phần B — Trên kind 3 node (hoặc VM)**

**Bước 4 — Taint & toleration**

```bash
kubectl taint nodes bookstore-multi-worker2 dedicated=database:NoSchedule
kubectl label nodes bookstore-multi-worker2 node-role/database=true
kubectl create deployment web -n default --image=nginx:1.27 --replicas=4
kubectl get pod -n default -l app=web -o wide
```

Kết quả mong đợi: 4 pod `web` đều nằm trên `bookstore-multi-worker` (worker2 bị taint, control-plane cũng có taint). Thêm toleration + affinity cho Postgres như mẫu, apply → pod `postgres-0` chuyển sang worker2.

**Bước 5 — Drain**

```bash
kubectl drain bookstore-multi-worker --ignore-daemonsets --delete-emptydir-data
kubectl get pod -A -o wide | grep -v kube-system
```

Kết quả mong đợi: pod `web` chuyển sang... không có chỗ (worker2 bị taint) → `Pending` với event `untolerated taint`. Đây là bài tập đọc event: giải thích, rồi `kubectl uncordon bookstore-multi-worker` và xem pod được schedule lại.

**Bước 6 — Diễn tập sự cố** (mỗi lỗi: quan sát triệu chứng → chẩn đoán → sửa)

```bash
# a) Pod Pending vì requests quá lớn
kubectl set resources deploy/web -n default --requests=memory=64Gi
# b) DNS: scale CoreDNS về 0
kubectl scale deploy coredns -n kube-system --replicas=0
kubectl run dnstest --rm -it --image=busybox:1.36 --restart=Never -- nslookup kubernetes.default
kubectl scale deploy coredns -n kube-system --replicas=2
# c) Node NotReady (trên VM: sudo systemctl stop kubelet tại w1; trên kind: docker stop bookstore-multi-worker)
kubectl get nodes -w
```

Kết quả mong đợi (c): sau ~40s node thành `NotReady`; sau khoảng 5 phút (toleration mặc định `not-ready`/`unreachable` 300s), pod trên node đó bị đánh dấu xóa và tạo lại nơi khác (với Deployment). Khôi phục: `systemctl start kubelet` / `docker start ...`.

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Nguyên nhân | Cách xử lý |
|-----|-------------|-----------|
| `kubeadm init` preflight lỗi swap / `ip_forward` | Thiếu bước chuẩn bị | Làm đủ bước swap, module, sysctl |
| Node `NotReady` ngay sau init | Chưa cài CNI, hoặc CIDR không khớp | Cài CNI với `--pod-network-cidr` khớp |
| Pod control-plane restart liên tục | Lệch cgroup driver | `SystemdCgroup = true` |
| Restore etcd xong API server không lên | Sai data dir, quyền thư mục, còn process etcd cũ | Kiểm tra `crictl ps -a`, log etcd, đường dẫn `hostPath` |
| Upgrade lỗi vì nhảy minor | Nâng 1.32 → 1.34 | Lần lượt từng minor |
| `drain` bị chặn | PDB, pod không có controller, emptyDir | Đọc message; `--delete-emptydir-data`; `--force` chỉ khi chấp nhận mất pod đơn lẻ |
| Toàn bộ API down khi hết hạn cert | Không theo dõi hạn chứng chỉ | Nâng cấp định kỳ (tự gia hạn), alert theo `check-expiration` |

**Best practices:**
- Production: ≥ 3 control-plane (etcd quorum), load balancer trước API server, etcd backup tự động định kỳ, **lưu ngoài cluster**, mã hóa, và **diễn tập restore**.
- Nâng cấp thường xuyên (mỗi minor được hỗ trợ ~14 tháng); thử trên staging trước; kiểm tra API deprecated.
- Hạ tầng dạng code (Ansible/Terraform, Cluster API) để dựng lại node nhanh; node "gia súc" chứ không phải "thú cưng".
- Dùng taint/affinity có chủ đích; ưu tiên `preferred` và topology spread hơn `required` để tránh pod Pending.
- Runbook cho từng loại sự cố; giám sát node, etcd, certificate (Bài 13).

## 💼 Câu hỏi phỏng vấn

1. kubeadm làm gì và không làm gì?
<details><summary>Đáp án</summary>

kubeadm tạo PKI, kubeconfig, static pod manifest cho control plane, cấu hình kubelet, bootstrap token để join node, và hỗ trợ upgrade/cert renew. Nó không cài container runtime, kubelet/kubectl (cài qua package), CNI, hay hạ tầng máy; cũng không quản lý addon như Ingress, metrics-server.
</details>

2. Static pod là gì?
<details><summary>Đáp án</summary>

Pod do kubelet quản lý trực tiếp từ file manifest trong thư mục (mặc định `/etc/kubernetes/manifests`), không qua scheduler. API server chỉ thấy "mirror pod". kubeadm dùng static pod cho kube-apiserver, etcd, scheduler, controller-manager; sửa file là kubelet tạo lại pod.
</details>

3. Trình bày quy trình backup và restore etcd.
<details><summary>Đáp án</summary>

Backup: `etcdctl snapshot save` với endpoint và chứng chỉ client etcd, kiểm tra bằng `etcdutl snapshot status`, lưu ra ngoài cluster. Restore: dừng control plane (dời manifest static pod), `etcdutl snapshot restore --data-dir <mới>` (etcd 3.5 còn có `etcdctl snapshot restore` deprecated), trỏ etcd sang data dir mới (đổi thư mục hoặc sửa hostPath trong etcd.yaml), khởi động lại control plane và kiểm tra.
</details>

4. Quy trình nâng cấp cluster kubeadm và version skew policy?
<details><summary>Đáp án</summary>

Backup etcd; nâng từng minor; control plane trước: nâng kubeadm, `kubeadm upgrade plan/apply` (node đầu) hoặc `upgrade node` (node khác), drain, nâng kubelet/kubectl, restart, uncordon; sau đó từng worker tương tự với `kubeadm upgrade node`. kubelet không được mới hơn apiserver và được cũ hơn tối đa 3 minor (từ 1.28); kubectl lệch ±1 minor.
</details>

5. cordon và drain khác nhau thế nào?
<details><summary>Đáp án</summary>

Cordon chỉ đánh dấu node không nhận pod mới. Drain = cordon + evict các pod đang chạy qua Eviction API (tôn trọng PDB, bỏ qua DaemonSet khi có `--ignore-daemonsets`). Sau bảo trì cần uncordon; pod đã chuyển đi không tự quay về.
</details>

6. Taint/toleration khác node affinity thế nào?
<details><summary>Đáp án</summary>

Taint đặt trên node để từ chối pod không có toleration — node "đẩy" pod. Node affinity đặt trên pod để chọn node theo label — pod "kéo" về node. Toleration không ép pod lên node bị taint; để dành node riêng cho workload cần cả taint (chặn pod khác) và affinity (ép pod mong muốn lên).
</details>

7. Pod Pending — bạn chẩn đoán thế nào?
<details><summary>Đáp án</summary>

`kubectl describe pod` xem Events `FailedScheduling`: thiếu tài nguyên (requests), taint không được tolerate, affinity/selector không khớp, PVC chưa bind, quota. Kiểm tra `kubectl describe node` (allocatable vs allocated), StorageClass, scheduler có chạy không. Nếu đã schedule nhưng chưa chạy thì là vấn đề khác (ImagePullBackOff, ContainerCreating do volume/CNI).
</details>

8. Node NotReady — các bước kiểm tra?
<details><summary>Đáp án</summary>

`kubectl describe node` xem conditions và events; SSH vào node: `systemctl status kubelet`, `journalctl -u kubelet`, trạng thái containerd, `crictl ps`; kiểm tra CNI, disk/memory pressure, swap, cgroup driver, chứng chỉ hết hạn, kết nối mạng tới API server cổng 6443.
</details>

## 🏋️ Bài tập

**Cơ bản**
- Viết script `etcd-backup.sh` + systemd timer (hoặc CronJob chạy trên control-plane với toleration + hostPath) backup etcd mỗi 6 giờ, giữ 7 bản.
- Gắn label `disktype=ssd` cho một node và dùng `nodeSelector` để Redis chạy trên đó.

**Trung bình**
- Dựng cluster HA 3 control-plane (`kubeadm init --control-plane-endpoint <LB>:6443 --upload-certs`, HAProxy hoặc kube-vip làm LB). Tắt một control-plane và chứng minh cluster vẫn hoạt động.
- Dùng `kubectl debug node/w1 -it --image=busybox:1.36` để xem filesystem của node (`/host`) mà không cần SSH.

**Nâng cao**
- Cài Velero (với MinIO) để backup namespace `bookstore` kèm PV, xóa namespace, restore và so sánh với restore bằng etcd snapshot.
- Mô phỏng chứng chỉ apiserver hết hạn (đổi giờ VM trong lab tách biệt), quan sát triệu chứng và khôi phục bằng `kubeadm certs renew`.

## 🔗 Tài liệu tham khảo

- [Installing kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/install-kubeadm/)
- [Creating a cluster with kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/)
- [Container Runtimes](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)
- [Operating etcd clusters for Kubernetes](https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/)
- [Upgrading kubeadm clusters](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-upgrade/)
- [Certificate Management with kubeadm](https://kubernetes.io/docs/tasks/administer-cluster/kubeadm/kubeadm-certs/)
- [Version Skew Policy](https://kubernetes.io/releases/version-skew-policy/)
- [Safely Drain a Node](https://kubernetes.io/docs/tasks/administer-cluster/safely-drain-node/)
- [Taints and Tolerations](https://kubernetes.io/docs/concepts/scheduling-eviction/taint-and-toleration/)
- [Assigning Pods to Nodes](https://kubernetes.io/docs/concepts/scheduling-eviction/assign-pod-node/)
- [Pod Topology Spread Constraints](https://kubernetes.io/docs/concepts/scheduling-eviction/topology-spread-constraints/)
- [Troubleshooting Clusters](https://kubernetes.io/docs/tasks/debug/debug-cluster/)
- [Debugging DNS Resolution](https://kubernetes.io/docs/tasks/administer-cluster/dns-debugging-resolution/)
