# Bài 4: Service & DNS ⭐

> Giai đoạn 4: Kubernetes · Cấp độ: 🟢 Cơ bản · [← Bài trước](03-deployment.md) · [Roadmap](ROADMAP.md) · [Bài sau →](05-configmap-secret.md)

> **Bối cảnh:** 3 Pod `bookstore-api` có 3 IP, và IP đổi mỗi lần rollout. Bookstore-api gọi `postgres:5432` và `redis:6379` — những cái tên đó phân giải ra đâu? Bài này trả lời: **Service** cấp một điểm truy cập ổn định, **EndpointSlice** theo dõi Pod nào đứng sau, **CoreDNS** biến tên thành IP, và **NetworkPolicy** quyết định ai được nói chuyện với ai.

## 🎯 Mục tiêu

- Chọn đúng loại Service: **ClusterIP, NodePort, LoadBalancer, ExternalName, Headless**.
- Hiểu `port`, `targetPort`, `nodePort`, selector và cách **EndpointSlice** được cập nhật theo readiness.
- Nắm DNS nội bộ: `<service>.<namespace>.svc.cluster.local`, search domain, `ndots`, record SRV, DNS của headless Service.
- Dùng `kubectl port-forward` đúng cách và biết giới hạn của nó.
- Viết NetworkPolicy cơ bản: default deny và allow theo label.

## 🧰 Chuẩn bị

- Cluster `kind-bookstore` (tạo bằng `kind-config.yaml` của [Bài 1](01-architecture-kubectl.md) — có map cổng `30080`).
- Từ [Bài 3](03-deployment.md): Deployment `bookstore-api` (3 replica), `postgres`, `redis` và hai Service `postgres`, `redis` trong namespace `bookstore`.

```bash
kubectl get deploy,svc -n bookstore
```

## 📚 Lý thuyết

### ClusterIP, NodePort, LoadBalancer, ExternalName, Headless

**Service** là object cấp một **IP ảo ổn định** (ClusterIP) và **tên DNS** cho một nhóm Pod chọn bằng label, kèm cân bằng tải L4 (TCP/UDP/SCTP).

```
           Client Pod  ──►  bookstore-api.bookstore.svc.cluster.local
                                     │ (CoreDNS)
                                     ▼
                          ClusterIP 10.96.142.17:80   ← IP ảo, không gắn vào card mạng nào
                                     │ (quy tắc iptables/IPVS/nftables do kube-proxy cài)
               ┌─────────────────────┼─────────────────────┐
               ▼                     ▼                     ▼
       Pod 10.244.1.5:8080   Pod 10.244.2.7:8080   Pod 10.244.2.9:8080
```

`k8s/api-service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: bookstore-api
  namespace: bookstore
  labels:
    app.kubernetes.io/name: bookstore-api
    app.kubernetes.io/part-of: bookstore
spec:
  type: ClusterIP                # mặc định, có thể bỏ
  selector:                      # chọn Pod theo label (KHÔNG chọn Deployment)
    app.kubernetes.io/name: bookstore-api
    app.kubernetes.io/instance: bookstore-api
  ports:
    - name: http                 # bắt buộc đặt tên khi có nhiều port
      protocol: TCP
      port: 80                   # port của Service (client gọi)
      targetPort: http           # port của container – theo TÊN hoặc số
```

Ba loại "port" dễ nhầm:

| Trường | Ở đâu | Ví dụ |
|-------|-------|-------|
| `port` | Trên ClusterIP của Service | `80` |
| `targetPort` | Trên Pod (container) | `8080` hoặc tên `http` |
| `nodePort` | Trên **mọi node** (chỉ NodePort/LoadBalancer), dải mặc định 30000–32767 | `30080` |

`targetPort` theo **tên** giúp đổi port container mà không sửa Service, và mỗi Pod có thể dùng số port khác nhau dưới cùng một tên.

**Các loại Service:**

| Loại | Truy cập từ | Cách hoạt động | Dùng khi |
|------|------------|----------------|----------|
| **ClusterIP** | Trong cluster | IP ảo nội bộ | Mặc định cho giao tiếp nội bộ (api → postgres) |
| **NodePort** | `<NodeIP>:<nodePort>` | ClusterIP + mở cùng một port trên mọi node | Lab, môi trường không có LB, phía sau LB ngoài tự quản |
| **LoadBalancer** | IP/DNS ngoài do cloud cấp | NodePort + yêu cầu cloud-controller tạo LB | Expose L4 ra Internet trên cloud (mỗi Service một LB → tốn tiền) |
| **ExternalName** | Trong cluster | Chỉ là bản ghi **DNS CNAME**, không proxy | Đặt alias nội bộ cho dịch vụ ngoài (RDS, API đối tác) |
| **Headless** (`clusterIP: None`) | Trong cluster | Không có IP ảo; DNS trả thẳng IP các Pod | StatefulSet, client tự chọn Pod (DB cluster, Kafka), service discovery |

```
LoadBalancer ⊃ NodePort ⊃ ClusterIP      (mỗi loại xây trên loại trước)
```

NodePort cho bài lab:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: bookstore-api-nodeport
  namespace: bookstore
spec:
  type: NodePort
  selector:
    app.kubernetes.io/name: bookstore-api
    app.kubernetes.io/instance: bookstore-api
  ports:
    - name: http
      port: 80
      targetPort: http
      nodePort: 30080            # bỏ trống để K8s tự chọn; cố định để khớp extraPortMappings
```

ExternalName — trỏ tên nội bộ `payments` tới dịch vụ ngoài:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: payments
  namespace: bookstore
spec:
  type: ExternalName
  externalName: api.payments.example.com
```

Lưu ý ExternalName: không có port mapping, không load balancing; HTTPS/TLS có thể lỗi vì client gửi `Host`/SNI là `payments` thay vì tên thật.

Headless cho Postgres (dùng ở bài 7 với StatefulSet):

```yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres-headless
  namespace: bookstore
spec:
  clusterIP: None
  selector:
    app.kubernetes.io/name: postgres
  ports:
    - name: postgres
      port: 5432
      targetPort: postgres
```

**LoadBalancer trên kind:** kind không có cloud-controller nên `EXTERNAL-IP` sẽ ở `<pending>` mãi. Có thể dùng dự án [cloud-provider-kind](https://github.com/kubernetes-sigs/cloud-provider-kind) hoặc MetalLB để mô phỏng; giai đoạn này dùng NodePort/port-forward/Ingress.

Một số field nâng cao (biết để đọc manifest):

| Field | Ý nghĩa |
|------|---------|
| `sessionAffinity: ClientIP` | Cùng IP client → cùng Pod (sticky L4) |
| `externalTrafficPolicy: Local` | NodePort/LB chỉ chuyển tới Pod trên **chính node** nhận packet → giữ IP nguồn client, tránh hop thừa; node không có Pod sẽ không nhận traffic |
| `internalTrafficPolicy: Local` | Traffic nội bộ chỉ tới Pod cùng node (ví dụ agent DaemonSet) |
| `publishNotReadyAddresses: true` | Đưa cả Pod chưa Ready vào DNS/endpoint (hay dùng cho headless của cluster DB khi bootstrap) |

### Selector & Endpoints / EndpointSlice

Service không tự biết Pod nào phía sau — **EndpointSlice controller** watch Pod khớp `selector` và ghi danh sách IP:port vào các object **EndpointSlice** (mỗi slice tối đa 100 endpoint mặc định). kube-proxy và CoreDNS đọc EndpointSlice.

```bash
kubectl get endpointslices -l kubernetes.io/service-name=bookstore-api
kubectl describe endpointslice -l kubernetes.io/service-name=bookstore-api
```

Output minh họa:

```
NAME                  ADDRESSTYPE   PORTS   ENDPOINTS                           AGE
bookstore-api-7xq2k   IPv4          8080    10.244.1.5,10.244.2.7,10.244.2.9    5m
```

Mỗi endpoint có điều kiện `ready`, `serving`, `terminating`:
- Pod **chưa Ready** (readiness probe fail) → `ready: false` → kube-proxy **không** gửi traffic.
- Pod **đang Terminating** → bị loại khỏi danh sách ready ngay khi bắt đầu xóa. Vì kube-proxy trên các node cập nhật bất đồng bộ, vẫn có vài trăm ms traffic tới Pod đang tắt → lý do dùng `preStop` sleep ở bài 9.

**Endpoints** (`v1`, kiểu cũ) vẫn tồn tại để tương thích nhưng bị giới hạn 1000 địa chỉ và được đánh dấu **deprecated từ Kubernetes 1.33** — công cụ mới nên đọc EndpointSlice.

**Service không có selector:** bạn tự tạo EndpointSlice (label `kubernetes.io/service-name`) để trỏ tới IP ngoài cluster (ví dụ DB on-prem) mà vẫn dùng tên DNS nội bộ.

**Debug "Service không trả lời":**

```
1. kubectl get endpointslices -l kubernetes.io/service-name=<svc>   → rỗng?
      ├─ selector sai chính tả / thiếu label trên Pod   → so sánh với kubectl get pods --show-labels
      └─ Pod không Ready                                → kubectl describe pod (readiness probe)
2. targetPort sai (Service 8080 nhưng app nghe 8081, hoặc tên port không tồn tại)
3. App chỉ nghe 127.0.0.1 thay vì 0.0.0.0
4. NetworkPolicy chặn
```

### DNS nội bộ (CoreDNS): svc.namespace.svc.cluster.local

**CoreDNS** (Deployment trong `kube-system`, Service `kube-dns` IP `10.96.0.10` trên kind) phân giải tên trong cluster. kubelet ghi `/etc/resolv.conf` của mỗi Pod:

```
search bookstore.svc.cluster.local svc.cluster.local cluster.local
nameserver 10.96.0.10
options ndots:5
```

Các bản ghi:

| Truy vấn | Kết quả |
|---------|---------|
| `bookstore-api.bookstore.svc.cluster.local` (A/AAAA) | ClusterIP của Service |
| `postgres-headless.bookstore.svc.cluster.local` (headless) | **Danh sách IP các Pod** Ready |
| `postgres-0.postgres-headless.bookstore.svc.cluster.local` | IP của Pod cụ thể (StatefulSet + headless, bài 7) |
| `_http._tcp.bookstore-api.bookstore.svc.cluster.local` (SRV) | Port + tên cho port **có tên** `http` |
| `payments.bookstore.svc.cluster.local` (ExternalName) | CNAME `api.payments.example.com` |

Nhờ `search`, từ Pod trong namespace `bookstore`:
- `postgres` → `postgres.bookstore.svc.cluster.local` ✔ (cùng namespace).
- `redis.cache` → `redis.cache.svc.cluster.local` ✔ (Service `redis` ở namespace `cache`).
- Từ namespace khác gọi bookstore-api: dùng `bookstore-api.bookstore` hoặc FQDN.

**`ndots:5`:** tên có ít hơn 5 dấu chấm sẽ được thử lần lượt với từng search domain trước khi hỏi nguyên văn. Gọi `api.github.com` (2 chấm) từ Pod sinh ra nhiều truy vấn thừa (`api.github.com.bookstore.svc.cluster.local`…). Khi app gọi nhiều domain ngoài, có thể dùng FQDN có dấu chấm cuối (`api.github.com.`) hoặc giảm `ndots` qua `spec.dnsConfig`:

```yaml
spec:
  dnsConfig:
    options:
      - name: ndots
        value: "2"
```

Với bookstore-api, cấu hình Spring Boot chỉ cần tên ngắn:

```properties
spring.datasource.url=jdbc:postgresql://postgres:5432/bookstore
spring.data.redis.host=redis
```

> Biến môi trường kiểu Docker link (`POSTGRES_SERVICE_HOST`, `POSTGRES_SERVICE_PORT`) cũng được kubelet bơm vào Pod cho các Service **đã tồn tại trước khi Pod tạo** — phụ thuộc thứ tự, nên luôn dùng DNS. Có thể tắt bằng `spec.enableServiceLinks: false`.

**kube-proxy** có các chế độ: `iptables` (mặc định trên Linux), `ipvs` (hiệu năng tốt với rất nhiều Service), `nftables` (mới; GA từ Kubernetes 1.33). Kết quả với người dùng như nhau.

### kubectl port-forward

`port-forward` tạo đường hầm từ máy bạn → apiserver → kubelet → Pod. Dùng để debug, truy cập DB/actuator mà không expose ra ngoài.

```bash
kubectl port-forward svc/bookstore-api 8080:80          # localhost:8080 → Service port 80
kubectl port-forward deploy/bookstore-api 8080:8080     # tới một Pod của Deployment
kubectl port-forward pod/postgres-xxx 15432:5432        # psql -h localhost -p 15432
kubectl port-forward svc/bookstore-api 8080:80 --address 0.0.0.0   # cho máy khác trong LAN (cẩn thận)
```

Hiểu đúng giới hạn:
- `port-forward svc/...` **chọn một Pod** phía sau lúc bắt đầu và gắn cố định — **không** load balance, không qua kube-proxy. Pod đó chết → phiên forward hỏng, phải chạy lại.
- Chỉ TCP; hiệu năng thấp; phiên sẽ dừng khi mất kết nối. Không dùng cho production traffic.
- Cần quyền RBAC `pods/portforward`.

So sánh cách truy cập app từ máy dev trên kind:

| Cách | Load balance | Cần cấu hình cluster | Bài |
|-----|-------------|---------------------|-----|
| `port-forward` | Không | Không | 4 |
| NodePort + `extraPortMappings` | Có | Có (lúc tạo cluster) | 4 |
| Ingress / Gateway | Có, L7 theo host/path | Controller | 8 |

### NetworkPolicy (giới thiệu)

Mặc định Kubernetes là mạng **phẳng**: mọi Pod nói chuyện được với mọi Pod ở mọi namespace. **NetworkPolicy** giới hạn traffic L3/L4 theo label Pod, namespace, CIDR, port.

Nguyên tắc:
- NetworkPolicy chỉ có tác dụng khi **CNI hỗ trợ** (Calico, Cilium, Antrea…). CNI không hỗ trợ sẽ **âm thầm bỏ qua** policy.
- Policy là **cộng dồn (allow-list)**: Pod chưa bị policy nào chọn → cho phép tất cả. Khi đã có ít nhất một policy chọn Pod theo hướng `Ingress`/`Egress`, chỉ traffic được policy nào đó cho phép mới đi qua.
- Không có rule "deny" tường minh trong API `networking.k8s.io/v1`.

Bảo vệ Postgres trong `bookstore` — `k8s/netpol.yaml`:

```yaml
# 1) Mặc định chặn mọi ingress vào Pod trong namespace
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-ingress
  namespace: bookstore
spec:
  podSelector: {}               # chọn mọi Pod trong namespace
  policyTypes: ["Ingress"]
---
# 2) Chỉ bookstore-api được vào Postgres:5432
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: postgres-allow-api
  namespace: bookstore
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/name: postgres
  policyTypes: ["Ingress"]
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app.kubernetes.io/name: bookstore-api
      ports:
        - protocol: TCP
          port: 5432
---
# 3) bookstore-api nhận traffic từ mọi Pod trong namespace và từ namespace ingress-nginx (bài 8)
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-allow-http
  namespace: bookstore
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/name: bookstore-api
  policyTypes: ["Ingress"]
  ingress:
    - from:
        - podSelector: {}
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: ingress-nginx
      ports:
        - protocol: TCP
          port: 8080           # port của Pod, không phải port Service
```

(Redis cần một policy tương tự cho port 6379.) Bài 12 đi sâu: egress, chặn DNS, policy theo namespace, công cụ kiểm thử.

> **kind và NetworkPolicy:** CNI mặc định **kindnet** chỉ hỗ trợ NetworkPolicy ở các bản kind mới (khoảng từ v0.24 trở đi). Với bản kind cũ hơn, policy không có hiệu lực — tạo cluster với `networking.disableDefaultCNI: true` rồi cài Calico/Cilium. Hãy luôn **kiểm chứng** policy bằng thử nghiệm thực tế như trong Lab.

## 🧪 Thực hành (Lab)

**Mục tiêu:** tạo Service ClusterIP/NodePort/headless cho bookstore, quan sát EndpointSlice theo readiness, khám phá DNS, port-forward và thử NetworkPolicy.

**Bước 1 — Service ClusterIP cho API:**

```bash
kubectl apply -f k8s/api-service.yaml
kubectl get svc -o wide
```

Kết quả (minh họa):

```
NAME            TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE   SELECTOR
bookstore-api   ClusterIP   10.96.142.17    <none>        80/TCP     5s    app.kubernetes.io/instance=bookstore-api,app.kubernetes.io/name=bookstore-api
postgres        ClusterIP   10.96.201.88    <none>        5432/TCP   1h    app.kubernetes.io/name=postgres
redis           ClusterIP   10.96.33.120    <none>        6379/TCP   1h    app.kubernetes.io/name=redis
```

**Bước 2 — EndpointSlice và readiness:**

```bash
kubectl get endpointslices -l kubernetes.io/service-name=bookstore-api -w
```

Terminal khác: `kubectl rollout restart deploy/bookstore-api`. Kết quả: danh sách IP thay đổi dần — IP Pod mới chỉ xuất hiện khi Pod Ready, IP Pod cũ biến mất khi Terminating.

Thử selector sai:

```bash
kubectl patch svc bookstore-api -p '{"spec":{"selector":{"app.kubernetes.io/name":"bookstore-apl"}}}'
kubectl get endpointslices -l kubernetes.io/service-name=bookstore-api
kubectl apply -f k8s/api-service.yaml      # sửa lại
```

Kết quả: cột `ENDPOINTS` là `<unset>` khi selector sai. **Lưu ý:** `kubectl patch` kiểu merge chỉ thêm/đổi key; selector lúc này có 2 key (key `name` sai + `instance`), và `apply` lại đưa về đúng.

**Bước 3 — DNS từ một Pod tạm:**

```bash
kubectl run dns-test --rm -it --restart=Never --image=busybox:1.36 -- sh
```

Trong shell:

```sh
cat /etc/resolv.conf
nslookup bookstore-api
nslookup bookstore-api.bookstore.svc.cluster.local
nslookup kubernetes.default
wget -qO- http://bookstore-api/actuator/health; echo
exit
```

Kết quả (minh họa): `nslookup bookstore-api` trả `Address: 10.96.142.17` (ClusterIP); `wget` in `{"status":"UP"}`. (Bản busybox một số tag có `nslookup` hiển thị thêm dòng lỗi cho bản ghi AAAA — bỏ qua.)

**Bước 4 — Headless Service:**

```bash
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: Service
metadata:
  name: bookstore-api-headless
  namespace: bookstore
spec:
  clusterIP: None
  selector:
    app.kubernetes.io/name: bookstore-api
  ports:
    - name: http
      port: 8080
      targetPort: http
EOF
kubectl run dns-test --rm -it --restart=Never --image=busybox:1.36 -- nslookup bookstore-api-headless
```

Kết quả: trả về **3 địa chỉ** — IP của từng Pod, không có ClusterIP.

**Bước 5 — NodePort:** tạo Service `bookstore-api-nodeport` như phần Lý thuyết.

```bash
kubectl apply -f k8s/api-nodeport.yaml
kubectl get svc bookstore-api-nodeport
curl -s localhost:30080/actuator/health; echo
```

Kết quả: `PORT(S) 80:30080/TCP`; `curl` từ máy host trả `{"status":"UP"}` nhờ `extraPortMappings` cổng 30080 của node control-plane (dù Pod chạy trên worker — kube-proxy trên control-plane chuyển tiếp).

**Bước 6 — port-forward:**

```bash
kubectl port-forward svc/bookstore-api 8080:80 &
curl -s localhost:8080/actuator/health; echo
kubectl port-forward svc/postgres 15432:5432 &
# nếu có psql trên máy: PGPASSWORD='S3cret!' psql -h localhost -p 15432 -U bookstore -c 'select 1'
kill %1 %2
```

**Bước 7 — NetworkPolicy:**

```bash
kubectl apply -f k8s/netpol.yaml
# Pod "lạ" không có label bookstore-api → bị chặn tới Postgres
kubectl run intruder --rm -it --restart=Never --image=postgres:16-alpine -- \
  sh -c 'pg_isready -h postgres -p 5432 -t 5; echo exit=$?'
# bookstore-api vẫn hoạt động
kubectl exec deploy/bookstore-api -- sh -c 'wget -qO- localhost:8080/actuator/health || curl -s localhost:8080/actuator/health'
```

Kết quả mong đợi khi CNI hỗ trợ: `intruder` in `postgres:5432 - no response`, `exit=2`; API vẫn `UP`. Nếu `intruder` vẫn `accepting connections` → CNI không thực thi NetworkPolicy (xem ghi chú về kindnet).

Tạm gỡ policy để không ảnh hưởng các bài sau: `kubectl delete -f k8s/netpol.yaml` (bài 12 sẽ áp dụng lại đầy đủ).

**Bước 8 — Dọn dẹp:** `kubectl delete svc bookstore-api-headless`. Giữ `bookstore-api`, `bookstore-api-nodeport`, `postgres`, `redis`.

## ⚠️ Lỗi thường gặp & Best practices

- **Selector không khớp label Pod** (sai chính tả, thừa label) → Service không có endpoint, `Connection refused`/timeout. Kiểm tra EndpointSlice đầu tiên.
- **Nhầm `port`/`targetPort`** → gọi được ClusterIP nhưng kết nối bị từ chối. Dùng `targetPort` theo tên.
- **App bind `127.0.0.1`** → chỉ gọi được trong Pod. Spring Boot mặc định bind mọi interface (`server.address` không đặt).
- **Gọi Service ở namespace khác bằng tên ngắn** → `NXDOMAIN`. Dùng `<svc>.<ns>`.
- **Dùng LoadBalancer cho mọi Service** → mỗi Service một LB tốn chi phí. Dùng Ingress/Gateway cho HTTP.
- **Ping ClusterIP để kiểm tra** → ClusterIP là IP ảo, thường không trả lời ICMP; hãy thử TCP (`wget`, `nc`).
- **Dựa vào port-forward như một tunnel lâu dài** → hay đứt, không LB.
- **Viết NetworkPolicy nhưng CNI không hỗ trợ** → cảm giác an toàn giả. Luôn kiểm thử.
- Best practice: đặt tên cho mọi port (`http`, `postgres`), dùng label chuẩn, một Service ClusterIP cho mỗi workload; expose ra ngoài qua Ingress/Gateway; bật default-deny theo namespace khi đã sẵn sàng.

## 💼 Câu hỏi phỏng vấn

1. Vì sao cần Service khi Pod đã có IP?
<details><summary>Đáp án</summary>

IP Pod thay đổi mỗi khi Pod bị tạo lại (rollout, crash, reschedule) và có nhiều Pod cho một ứng dụng. Service cung cấp IP ảo và tên DNS ổn định, tự cập nhật danh sách Pod Ready qua selector/EndpointSlice và cân bằng tải giữa chúng.
</details>

2. So sánh ClusterIP, NodePort, LoadBalancer.
<details><summary>Đáp án</summary>

ClusterIP: IP nội bộ, chỉ truy cập trong cluster. NodePort: thêm một port (30000–32767) trên mọi node, truy cập qua NodeIP:nodePort. LoadBalancer: thêm load balancer bên ngoài do cloud-controller tạo, trỏ về NodePort. Mỗi loại xây trên loại trước.
</details>

3. Headless Service là gì, dùng khi nào?
<details><summary>Đáp án</summary>

Service có `clusterIP: None`: không có IP ảo, không qua kube-proxy; DNS trả trực tiếp IP các Pod (A record cho từng Pod). Dùng cho StatefulSet (mỗi Pod có tên DNS riêng như `postgres-0.postgres-headless`), các hệ thống tự phân cụm (Kafka, Cassandra, Postgres replication) hoặc client muốn tự chọn Pod.
</details>

4. EndpointSlice là gì? Liên quan readiness probe thế nào?
<details><summary>Đáp án</summary>

EndpointSlice là object lưu danh sách địa chỉ Pod (IP, port, điều kiện ready/serving/terminating) đứng sau một Service, do EndpointSlice controller duy trì theo selector. Pod chỉ được đánh dấu ready (nhận traffic từ kube-proxy) khi readiness probe thành công. Nó thay thế Endpoints cũ (giới hạn kích thước, deprecated từ 1.33) để scale tốt với Service lớn.
</details>

5. Pod trong namespace `shop` gọi `bookstore-api` không được nhưng `bookstore-api.bookstore` thì được. Giải thích.
<details><summary>Đáp án</summary>

`/etc/resolv.conf` của Pod có search domain bắt đầu bằng namespace của chính nó (`shop.svc.cluster.local`). Tên ngắn `bookstore-api` thành `bookstore-api.shop.svc.cluster.local` — không tồn tại. `bookstore-api.bookstore` khớp search domain `svc.cluster.local` → `bookstore-api.bookstore.svc.cluster.local`.
</details>

6. `ndots:5` ảnh hưởng gì tới hiệu năng?
<details><summary>Đáp án</summary>

Tên có ít hơn 5 dấu chấm được thử ghép với từng search domain trước, nên gọi domain ngoài như `api.stripe.com` có thể tạo 3–4 truy vấn NXDOMAIN thừa (×2 nếu có AAAA) trước khi phân giải đúng, tăng độ trễ và tải CoreDNS. Khắc phục: dùng FQDN có dấu chấm cuối, giảm ndots qua `dnsConfig`, NodeLocal DNSCache.
</details>

7. `kubectl port-forward svc/x` có load balance không?
<details><summary>Đáp án</summary>

Không. kubectl chọn một Pod phía sau Service khi bắt đầu và chuyển tiếp tới Pod đó qua apiserver/kubelet, không đi qua ClusterIP/kube-proxy. Pod chết thì phiên forward hỏng.
</details>

8. NetworkPolicy hoạt động theo mô hình nào? Điều gì xảy ra nếu CNI không hỗ trợ?
<details><summary>Đáp án</summary>

Mô hình allow-list cộng dồn: Pod không bị policy nào chọn thì cho phép hết; khi có policy chọn Pod cho một hướng, chỉ traffic khớp ít nhất một rule được phép. Không có rule deny trong API chuẩn; "deny all" là policy chọn Pod mà không có rule. Nếu CNI không hỗ trợ, object vẫn được tạo nhưng không có tác dụng gì.
</details>

9. ExternalName Service dùng khi nào và có rủi ro gì?
<details><summary>Đáp án</summary>

Dùng để tạo alias DNS nội bộ (CNAME) cho dịch vụ ngoài, giúp đổi đích mà không sửa cấu hình app. Rủi ro: không proxy/không đổi port; với HTTP/TLS, Host header và SNI là tên nội bộ nên chứng chỉ có thể không khớp; không áp được NetworkPolicy theo label.
</details>

## 🏋️ Bài tập

**Cơ bản**
- Tạo Service ClusterIP cho Redis với port tên `redis`, kiểm tra bản ghi SRV `_redis._tcp.redis.bookstore.svc.cluster.local` bằng `nslookup -type=SRV` (dùng image có `dig`/`nslookup` đầy đủ, ví dụ `registry.k8s.io/e2e-test-images/agnhost` hoặc `nicolaka/netshoot`).
- Tạo ExternalName `github` trỏ `api.github.com`, `nslookup github` từ Pod và giải thích kết quả CNAME.

**Trung bình**
- Tạo namespace `shop` và Pod tạm trong đó; chứng minh cách gọi bookstore-api bằng tên ngắn thất bại và bằng `bookstore-api.bookstore` thành công.
- Tạo Service **không selector** `legacy-db` + EndpointSlice thủ công trỏ IP của Pod Postgres, kết nối bằng `pg_isready -h legacy-db`.

**Nâng cao**
- Hoàn thiện NetworkPolicy cho namespace `bookstore`: default deny ingress **và egress**, cho phép bookstore-api → postgres:5432, redis:6379 và DNS (UDP/TCP 53 tới `kube-system`). Kiểm thử mọi đường đi.
- Đặt `externalTrafficPolicy: Local` cho NodePort, scale bookstore-api về 1 replica, giải thích vì sao `curl localhost:30080` (vào node control-plane) bắt đầu thất bại.

## 🔗 Tài liệu tham khảo

- [Kubernetes – Service](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Kubernetes – EndpointSlices](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/)
- [Kubernetes – DNS for Services and Pods](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)
- [Kubernetes – Debug Services](https://kubernetes.io/docs/tasks/debug/debug-application/debug-service/)
- [Kubernetes – Use Port Forwarding to Access Applications in a Cluster](https://kubernetes.io/docs/tasks/access-application-cluster/port-forward-access-application-cluster/)
- [Kubernetes – Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- [Kubernetes – Virtual IPs and Service Proxies](https://kubernetes.io/docs/reference/networking/virtual-ips/)
- [kind – Configuration (extraPortMappings, networking)](https://kind.sigs.k8s.io/docs/user/configuration/)

← Quay lại [Roadmap](ROADMAP.md) · [README](../README.md)
