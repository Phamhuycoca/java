# Bài 9: Probes, Resources & Autoscaling ⭐

> Giai đoạn 4: Kubernetes · Cấp độ: 🟡 Trung cấp · [← Bài trước](08-ingress-gateway.md) · [Roadmap](ROADMAP.md) · [Bài sau →](10-job-cronjob-daemonset.md)

> **Bối cảnh:** đến Bài 8, `bookstore-api` đã chạy sau Ingress. Nhưng cluster vẫn chưa biết khi nào pod *thực sự* sẵn sàng, mỗi pod được dùng bao nhiêu CPU/RAM, và khi traffic tăng gấp 5 lần thì ai thêm pod. Ở [Docker Bài 12](../03-docker/12-docker-java-spring.md) bạn đã cấu hình Actuator probes và graceful shutdown phía Spring Boot; bài này hoàn thiện **phía Kubernetes**: probe, requests/limits, HPA, PDB.

## 🎯 Mục tiêu

- Phân biệt và cấu hình đúng **startupProbe**, **livenessProbe**, **readinessProbe** cho app JVM khởi động chậm.
- Đặt **requests/limits** hợp lý, hiểu **QoS class** và chẩn đoán **OOMKilled**, CPU throttling.
- Cài **metrics-server**, tạo **HorizontalPodAutoscaler** `autoscaling/v2` có `behavior`, chạy load test xem scale lên/xuống.
- Nắm khái niệm **VPA** và **Cluster Autoscaler** (cũng như Karpenter), biết khi nào dùng cái nào.
- Bảo vệ tính sẵn sàng khi bảo trì bằng **PodDisruptionBudget** và tắt pod "êm" (preStop + `terminationGracePeriodSeconds`).

## 🧰 Chuẩn bị

- Cluster **kind** từ các bài trước, namespace `bookstore` có Postgres, Redis và Deployment `bookstore-api` (Bài 3–7).
- Image `ghcr.io/<user>/bookstore-api:1.1.0` đã nạp vào kind (`kind load docker-image ...`) hoặc kéo được từ registry.
- `kubectl` cùng minor (±1) với cluster. Kiểm tra:

```bash
kubectl version
kubectl get deploy,svc,pod -n bookstore
```

- Công cụ tạo tải: dùng image `busybox` có sẵn `wget` (đủ cho lab), hoặc một công cụ load test bất kỳ trên máy (hey, k6...).

## 📚 Lý thuyết

### liveness, readiness, startup probe

**Probe** là phép kiểm tra kubelet chạy định kỳ với từng container. Có 4 cơ chế: `httpGet`, `tcpSocket`, `exec`, `grpc` (GA từ 1.27). Với Spring Boot, `httpGet` tới Actuator là lựa chọn tự nhiên — không cần `curl` trong image.

| Probe | Câu hỏi | Khi fail vượt `failureThreshold` | Ghi chú |
|-------|---------|----------------------------------|---------|
| **startupProbe** | Đã khởi động xong chưa? | Restart container | Khi đang chạy, liveness/readiness **bị hoãn**. Thành công 1 lần là xong. |
| **livenessProbe** | Còn sống không (deadlock, hỏng trạng thái)? | Restart container | Không kiểm tra dependency bên ngoài (DB, Redis). |
| **readinessProbe** | Có nên nhận traffic không? | Gỡ pod khỏi EndpointSlice của Service | **Không** restart. Chạy suốt vòng đời pod. |

```
Container start
   │
   ▼
startupProbe ──fail x failureThreshold──► restart
   │ success (1 lần)
   ▼
livenessProbe (định kỳ) ──fail──► restart container
readinessProbe (định kỳ) ──fail──► Ready=False → bị gỡ khỏi Service (không restart)
```

Các tham số chung:

| Field | Mặc định | Ý nghĩa |
|-------|----------|---------|
| `initialDelaySeconds` | 0 | Chờ trước lần probe đầu (có startupProbe thì gần như không cần) |
| `periodSeconds` | 10 | Chu kỳ probe |
| `timeoutSeconds` | 1 | Timeout mỗi lần — 1s là **quá ngắn** cho JVM lúc GC |
| `failureThreshold` | 3 | Số lần fail liên tiếp để coi là fail |
| `successThreshold` | 1 | Phải là 1 với liveness/startup |
| `terminationGracePeriodSeconds` (trong probe) | — | Grace period riêng khi liveness/startup kill container |

Thời gian khởi động tối đa cho phép ≈ `failureThreshold × periodSeconds` của startupProbe. Với Spring Boot khởi động 20–60s, đặt `periodSeconds: 5, failureThreshold: 30` (150s) thay vì `initialDelaySeconds: 90` cho liveness (vừa chậm khi app khởi động nhanh, vừa không đủ khi máy chậm).

Phía Spring Boot (đã có từ Docker Bài 12): Actuator **tự bật** health group `liveness`/`readiness` khi phát hiện chạy trên Kubernetes (dựa vào biến môi trường `KUBERNETES_SERVICE_HOST`). Nếu muốn readiness phản ánh DB:

```yaml
# application.yml
management:
  endpoint:
    health:
      group:
        readiness:
          include: readinessState,db,redis   # DB/Redis down → pod NotReady, KHÔNG restart
```

Đoạn probe chuẩn cho `bookstore-api`:

```yaml
          ports:
            - name: http
              containerPort: 8080
          startupProbe:
            httpGet: { path: /actuator/health/liveness, port: http }
            periodSeconds: 5
            failureThreshold: 30        # tối đa ~150s để khởi động
            timeoutSeconds: 3
          livenessProbe:
            httpGet: { path: /actuator/health/liveness, port: http }
            periodSeconds: 10
            timeoutSeconds: 3
            failureThreshold: 3         # ~30s không phản hồi mới restart
          readinessProbe:
            httpGet: { path: /actuator/health/readiness, port: http }
            periodSeconds: 5
            timeoutSeconds: 3
            failureThreshold: 3
```

> Nếu bạn tách cổng management (`management.server.port: 8081`), probe phải trỏ cổng đó. Lưu ý: khi tách cổng, liveness không còn chứng minh được connector chính (8080) đang phục vụ.

### requests & limits, QoS class, OOMKilled

- **requests**: lượng tài nguyên **đặt trước**. Scheduler chỉ dùng requests để chọn node (tổng requests ≤ allocatable). CPU request còn quyết định tỷ trọng CPU khi tranh chấp.
- **limits**: trần. Vượt **CPU limit** → bị **throttle** (chậm, không chết). Vượt **memory limit** → kernel OOM killer giết process → `OOMKilled`, exit code `137`.

Đơn vị: CPU `500m` = 0.5 core; memory `768Mi` (mebibyte, cơ số 2) khác `768M` (cơ số 10).

**QoS class** do Kubernetes tự gán theo requests/limits, quyết định thứ tự bị **evict** khi node thiếu bộ nhớ (node-pressure eviction):

| QoS class | Điều kiện | Thứ tự bị evict |
|-----------|-----------|-----------------|
| **Guaranteed** | *Mọi* container có requests = limits cho cả CPU và memory | Sau cùng |
| **Burstable** | Có ít nhất một request/limit nhưng không đủ điều kiện Guaranteed | Giữa |
| **BestEffort** | Không container nào có requests/limits | Đầu tiên |

```bash
kubectl get pod -n bookstore -l app.kubernetes.io/name=bookstore-api \
  -o custom-columns=NAME:.metadata.name,QOS:.status.qosClass
# Output minh họa:
# NAME                             QOS
# bookstore-api-6d9f7c8b5d-4xk2p   Burstable
```

Khuyến nghị cho app JVM:

```yaml
          resources:
            requests:
              cpu: 500m
              memory: 768Mi
            limits:
              memory: 768Mi     # memory: request = limit → tránh bị OOM bất ngờ do overcommit
              # không đặt CPU limit: tránh throttling làm chậm GC/JIT; requests đã đảm bảo phần chia
          env:
            - name: JAVA_TOOL_OPTIONS
              value: "-XX:MaxRAMPercentage=70 -XX:+ExitOnOutOfMemoryError"
```

> "Có nên đặt CPU limit?" là chủ đề tranh luận. Phổ biến: **luôn đặt memory limit**, CPU limit tùy chính sách (multi-tenant chặt thì đặt). Nếu namespace có `LimitRange`/`ResourceQuota` (Bài 6) bắt buộc CPU limit thì phải tuân theo.

Nhận biết OOMKilled:

```bash
kubectl describe pod bookstore-api-6d9f7c8b5d-4xk2p -n bookstore
# Output minh họa (rút gọn):
#     Last State:     Terminated
#       Reason:       OOMKilled
#       Exit Code:    137
#     Restart Count:  3
```

Phân biệt hai loại "hết bộ nhớ" của Java:

| Hiện tượng | Nguyên nhân | Hướng xử lý |
|-----------|-------------|-------------|
| `OOMKilled`, exit 137, không có stack trace | Tổng RSS (heap + metaspace + thread + direct buffer) vượt memory limit | Giảm `MaxRAMPercentage` hoặc tăng limit |
| `java.lang.OutOfMemoryError: Java heap space` trong log | Heap đầy, còn dư memory container | Tăng heap %, tìm memory leak; `ExitOnOutOfMemoryError` để pod restart sạch |

Xem mức dùng thực tế (cần metrics-server ở mục sau):

```bash
kubectl top pod -n bookstore
# Output minh họa:
# NAME                             CPU(cores)   MEMORY(bytes)
# bookstore-api-6d9f7c8b5d-4xk2p   12m          412Mi
# postgres-0                       5m           58Mi
```

> **In-place Pod resize** (sửa requests/limits không cần tạo lại pod): alpha 1.27, **beta từ 1.33**. Tính năng phụ thuộc phiên bản — kiểm tra cluster trước khi dùng.

### HorizontalPodAutoscaler (HPA), metrics-server

```
                 ┌──────────────┐  scrape /metrics/resource  ┌─────────┐
                 │metrics-server│◄────────────────────────────│ kubelet │
                 └──────┬───────┘                             └─────────┘
                        │ Metrics API (metrics.k8s.io)
                        ▼
 ┌─────┐  15s/lần  ┌──────────────┐ scale  ┌────────────┐
 │ HPA │──────────►│ HPA controller├───────►│ Deployment │──► ReplicaSet ──► Pods
 └─────┘           └──────────────┘        └────────────┘
```

- **metrics-server** gom CPU/RAM từ kubelet, phục vụ `kubectl top` và HPA. **Không** dùng cho monitoring dài hạn (đó là Prometheus — Bài 13).
- HPA tính: `desiredReplicas = ceil(currentReplicas × currentMetric / targetMetric)`.
- Utilization CPU tính **theo requests**: request 500m, dùng 350m → 70%. **Không có requests → HPA theo utilization không hoạt động.**

```yaml
# hpa.yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: bookstore-api
  namespace: bookstore
  labels:
    app.kubernetes.io/name: bookstore-api
    app.kubernetes.io/part-of: bookstore
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: bookstore-api
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
    - type: Resource
      resource:
        name: memory
        target:
          type: Utilization
          averageUtilization: 85
  behavior:
    scaleUp:
      stabilizationWindowSeconds: 0
      policies:
        - type: Percent
          value: 100            # tối đa gấp đôi mỗi 30s
          periodSeconds: 30
    scaleDown:
      stabilizationWindowSeconds: 300   # chờ 5 phút ổn định mới giảm (mặc định cũng là 300)
      policies:
        - type: Pods
          value: 1
          periodSeconds: 60     # giảm tối đa 1 pod/phút
```

Nhiều metric → HPA lấy **số replica lớn nhất** trong các đề xuất. Với JVM, metric memory thường kém tin cậy (heap không tự trả RAM về OS) — dùng thận trọng, CPU hoặc metric nghiệp vụ tốt hơn.

Ngoài `Resource`, `autoscaling/v2` hỗ trợ `Pods`, `Object`, `External`, `ContainerResource` (GA 1.30) — cần adapter như **Prometheus Adapter** hoặc **KEDA** để cung cấp custom/external metrics (ví dụ độ dài hàng đợi, request/giây).

> Khi dùng HPA, **bỏ `spec.replicas`** khỏi manifest Deployment (hoặc không để công cụ GitOps ghi đè), nếu không mỗi lần `apply` sẽ kéo số replica về giá trị cố định.

### VPA, Cluster Autoscaler (khái niệm)

| | HPA | VPA | Cluster Autoscaler / Karpenter |
|---|-----|-----|-------------------------------|
| Scale cái gì | Số **pod** | **requests/limits** của pod | Số **node** |
| Có sẵn trong K8s | Có (`autoscaling/v2`) | Không — cài từ `kubernetes/autoscaler` | Không — cài theo cloud / managed |
| Kích hoạt bởi | Metric vượt target | Lịch sử sử dụng | Pod **Pending** vì thiếu tài nguyên; node rảnh lâu |
| Hợp với | App stateless, tải biến động | App khó scale ngang, tìm "size" đúng | Mọi cluster trên cloud |

- **VPA** có các chế độ `Off` (chỉ gợi ý), `Initial` (chỉ đặt lúc tạo pod), `Recreate`/`Auto` (evict pod để áp dụng). Phiên bản VPA mới thêm chế độ cập nhật in-place dựa trên in-place resize — kiểm tra tài liệu bản bạn cài. **Không** dùng VPA và HPA cùng trên một metric CPU/memory (chúng "giành" nhau). Cách an toàn: VPA ở `Off` để đọc gợi ý, rồi tự cập nhật requests.

```yaml
# Cần cài VPA trước (CRD autoscaling.k8s.io)
apiVersion: autoscaling.k8s.io/v1
kind: VerticalPodAutoscaler
metadata:
  name: bookstore-api
  namespace: bookstore
spec:
  targetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: bookstore-api
  updatePolicy:
    updateMode: "Off"        # chỉ khuyến nghị, xem bằng kubectl describe vpa
```

- **Cluster Autoscaler** thêm node khi có pod Pending do thiếu tài nguyên, bớt node khi tài nguyên dư lâu (và pod trên đó di chuyển được — tôn trọng PDB). **Karpenter** (AWS khởi xướng, nay có cả Azure) chọn loại máy phù hợp trực tiếp thay vì scale node group. Trên managed K8s thường là tùy chọn bật sẵn (GKE Autopilot, EKS Auto Mode...) — xem Bài 16.

Chuỗi hoạt động trong thực tế: tải tăng → HPA thêm pod → pod Pending → Cluster Autoscaler thêm node → pod chạy. Vì vậy **requests chính xác** là nền tảng của cả hệ thống autoscaling.

### PodDisruptionBudget, graceful shutdown

**Disruption** có hai loại: *involuntary* (node chết, kernel panic) và *voluntary* (`kubectl drain`, nâng cấp node, Cluster Autoscaler gỡ node). **PDB** chỉ bảo vệ trước **voluntary disruption** dùng Eviction API — không chặn được `kubectl delete pod` hay node chết.

```yaml
# pdb.yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: bookstore-api
  namespace: bookstore
spec:
  minAvailable: 1            # hoặc maxUnavailable: 1 (chỉ chọn MỘT trong hai)
  selector:
    matchLabels:
      app.kubernetes.io/name: bookstore-api
  unhealthyPodEvictionPolicy: AlwaysAllow   # cho phép evict pod đang không Ready (GA 1.31)
```

```bash
kubectl get pdb -n bookstore
# Output minh họa:
# NAME            MIN AVAILABLE   MAX UNAVAILABLE   ALLOWED DISRUPTIONS   AGE
# bookstore-api   1               N/A               1                     10s
```

> Bẫy kinh điển: `minAvailable: 1` với Deployment **1 replica** → `ALLOWED DISRUPTIONS 0` → `kubectl drain` treo mãi. Với HPA, `maxUnavailable` thường hợp lý hơn `minAvailable` cố định.

**Graceful shutdown** — trình tự khi pod bị xóa:

```
kubectl delete / rolling update / drain
   │
   ├─(song song)─► Endpoint controller gỡ pod khỏi EndpointSlice → kube-proxy/Ingress cập nhật (mất vài giây)
   │
   └─► kubelet: chạy preStop hook (sleep 5s)  ◄── chờ phần gỡ endpoint lan truyền
                  │
                  ▼
              SIGTERM → Spring: ngừng nhận request mới, hoàn tất request đang chạy
                  │     (spring.lifecycle.timeout-per-shutdown-phase: 30s)
                  ▼
              hết terminationGracePeriodSeconds (tính TỪ đầu, gồm cả preStop) → SIGKILL
```

```yaml
    spec:
      terminationGracePeriodSeconds: 45   # > preStop (5) + timeout-per-shutdown-phase (30) + dư
      containers:
        - name: api
          lifecycle:
            preStop:
              sleep:
                seconds: 5
```

> `lifecycle.preStop.sleep` là action native (beta, bật mặc định từ 1.30). Cluster cũ hơn hoặc tắt feature gate: dùng `exec: { command: ["sh", "-c", "sleep 5"] }` — **cần shell trong image** (distroless không có).

## 🧪 Thực hành (Lab)

**Mục tiêu:** cấu hình probe + resources, cài metrics-server, HPA scale theo tải, kiểm chứng PDB và OOMKilled.

**Bước 1 — Cập nhật Deployment**

Tạo `deployment.yaml` (thay bản Bài 3):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: bookstore-api
  namespace: bookstore
  labels:
    app.kubernetes.io/name: bookstore-api
    app.kubernetes.io/part-of: bookstore
    app.kubernetes.io/component: api
spec:
  # không đặt replicas: HPA quản lý
  selector:
    matchLabels:
      app.kubernetes.io/name: bookstore-api
  template:
    metadata:
      labels:
        app.kubernetes.io/name: bookstore-api
        app.kubernetes.io/part-of: bookstore
        app.kubernetes.io/component: api
    spec:
      terminationGracePeriodSeconds: 45
      containers:
        - name: api
          image: ghcr.io/<user>/bookstore-api:1.1.0
          ports:
            - name: http
              containerPort: 8080
          envFrom:
            - configMapRef: { name: bookstore-api-config }
          env:
            - name: SPRING_DATASOURCE_PASSWORD
              valueFrom:
                secretKeyRef: { name: bookstore-db, key: password }
            - name: JAVA_TOOL_OPTIONS
              value: "-XX:MaxRAMPercentage=70 -XX:+ExitOnOutOfMemoryError"
          resources:
            requests: { cpu: 250m, memory: 768Mi }
            limits:   { memory: 768Mi }
          startupProbe:
            httpGet: { path: /actuator/health/liveness, port: http }
            periodSeconds: 5
            failureThreshold: 30
            timeoutSeconds: 3
          livenessProbe:
            httpGet: { path: /actuator/health/liveness, port: http }
            periodSeconds: 10
            timeoutSeconds: 3
          readinessProbe:
            httpGet: { path: /actuator/health/readiness, port: http }
            periodSeconds: 5
            timeoutSeconds: 3
          lifecycle:
            preStop:
              sleep: { seconds: 5 }
```

```bash
kubectl apply -f deployment.yaml
kubectl rollout status deploy/bookstore-api -n bookstore
kubectl get pod -n bookstore -l app.kubernetes.io/name=bookstore-api -w
```

Kết quả mong đợi: pod ở `0/1 Running` trong lúc Spring khởi động (startupProbe chưa pass), rồi chuyển `1/1`. `kubectl describe pod` không có event `Unhealthy` liên tục.

**Bước 2 — Quan sát readiness tách khỏi liveness**

```bash
kubectl scale statefulset postgres -n bookstore --replicas=0
kubectl get pod -n bookstore -l app.kubernetes.io/name=bookstore-api
kubectl get endpointslice -n bookstore -l kubernetes.io/service-name=bookstore-api
```

Kết quả mong đợi (nếu readiness group có `db`): pod API thành `0/1` nhưng **RESTARTS không tăng**; EndpointSlice không còn địa chỉ ready. Khôi phục: `kubectl scale statefulset postgres -n bookstore --replicas=1`.

**Bước 3 — Cài metrics-server trên kind**

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
# kind dùng chứng chỉ kubelet tự ký → thêm cờ bỏ qua xác thực TLS (CHỈ cho lab)
kubectl patch deployment metrics-server -n kube-system --type=json \
  -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
kubectl rollout status deploy/metrics-server -n kube-system
kubectl top node
```

Kết quả mong đợi (sau ~1 phút, minh họa):

```
NAME                      CPU(cores)   CPU(%)   MEMORY(bytes)   MEMORY(%)
bookstore-control-plane   180m         4%       1350Mi          17%
```

**Bước 4 — Tạo HPA và PDB**

```bash
kubectl apply -f hpa.yaml -f pdb.yaml
kubectl get hpa -n bookstore
# Output minh họa:
# NAME            REFERENCE                  TARGETS                        MINPODS   MAXPODS   REPLICAS
# bookstore-api   Deployment/bookstore-api   cpu: 4%/70%, memory: 55%/85%   2         10        2
```

Nếu `TARGETS` là `<unknown>`: metrics-server chưa sẵn sàng hoặc container thiếu `requests`.

**Bước 5 — Tạo tải**

```bash
kubectl run load -n bookstore --image=busybox:1.36 --restart=Never -- \
  /bin/sh -c "while true; do wget -q -O- http://bookstore-api/api/books >/dev/null; done"
# Terminal khác:
kubectl get hpa bookstore-api -n bookstore -w
```

Kết quả mong đợi: CPU vượt 70%, `REPLICAS` tăng dần (2 → 4 → ...). Nếu một luồng không đủ tải, chạy thêm vài pod `load2`, `load3`. Xem lý do bằng `kubectl describe hpa bookstore-api -n bookstore` (event `SuccessfulRescale ... New size: 4; reason: cpu resource utilization (percentage of request) above target`).

Dừng tải: `kubectl delete pod load -n bookstore`. Quan sát: replica **không giảm ngay** mà sau ~5 phút (stabilization window), mỗi phút bớt 1 pod.

**Bước 6 — PDB khi drain** (cần kind nhiều node; nếu chỉ có 1 node, đọc kết quả)

```bash
kubectl drain <worker-node> --ignore-daemonsets --delete-emptydir-data
```

Kết quả mong đợi: các pod được evict lần lượt; nếu PDB không cho phép, lệnh in `Cannot evict pod as it would violate the pod's disruption budget` và thử lại. Xong: `kubectl uncordon <worker-node>`.

**Bước 7 — Tái hiện OOMKilled**

```bash
kubectl set env deploy/bookstore-api -n bookstore JAVA_TOOL_OPTIONS="-Xms700m -Xmx700m -XX:MaxMetaspaceSize=256m"
kubectl get pod -n bookstore -l app.kubernetes.io/name=bookstore-api -w
```

Kết quả mong đợi: heap 700Mi + metaspace + thread stack vượt 768Mi → pod có thể `OOMKilled` (khi tải lên hoặc ngay lúc khởi động), `RESTARTS` tăng. Khôi phục: `kubectl apply -f deployment.yaml`.

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Nguyên nhân | Cách xử lý |
|-----|-------------|-----------|
| Pod restart liên tục lúc khởi động, event `Liveness probe failed` | Không có startupProbe, liveness bắt đầu khi Spring chưa lên | Thêm startupProbe đủ dài |
| Cả fleet restart khi DB chập chờn | Liveness kiểm tra DB | Liveness chỉ kiểm tra bản thân app; DB đưa vào readiness |
| Probe timeout ngẫu nhiên | `timeoutSeconds: 1` mặc định, GC pause | Tăng `timeoutSeconds` 2–5s |
| HPA `<unknown>` | Thiếu metrics-server hoặc thiếu `requests` | Cài metrics-server, đặt requests |
| Replica nhảy về số cũ sau mỗi deploy | `spec.replicas` trong manifest ghi đè HPA | Bỏ `replicas` khi có HPA |
| `OOMKilled` exit 137 | Tổng memory JVM > limit | `MaxRAMPercentage` 60–75, tăng limit |
| Latency cao dù CPU trung bình thấp | CPU limit gây throttling | Bỏ hoặc nâng CPU limit; xem metric `container_cpu_cfs_throttled_periods_total` |
| `drain` treo | PDB `ALLOWED DISRUPTIONS 0` | Tăng replica hoặc dùng `maxUnavailable` |
| 502 lúc rolling update | Không có preStop, pod nhận SIGTERM khi Ingress còn gửi traffic | preStop sleep 5–10s, grace period đủ lớn |

**Best practices:**
- Luôn có readiness; dùng startupProbe cho app JVM; liveness đơn giản, không phụ thuộc bên ngoài.
- Mọi container đều có requests; memory limit = request cho app quan trọng. Dùng VPA `Off` hoặc số liệu Prometheus để chỉnh requests theo thực tế.
- HPA `minReplicas ≥ 2` cho service quan trọng, kèm PDB và pod anti-affinity/topology spread (Bài 15).
- Kiểm tra graceful shutdown bằng load test trong lúc rolling update — không được có lỗi 5xx.

## 💼 Câu hỏi phỏng vấn

1. Khác nhau giữa liveness, readiness và startup probe?
<details><summary>Đáp án</summary>

Liveness fail → kubelet restart container. Readiness fail → pod bị gỡ khỏi endpoint của Service, không restart. Startup probe chạy trước, hoãn liveness/readiness tới khi app khởi động xong, phù hợp app khởi động chậm; fail quá ngưỡng thì restart.
</details>

2. Vì sao không nên kiểm tra database trong liveness probe?
<details><summary>Đáp án</summary>

DB gặp sự cố → mọi pod fail liveness → bị restart cùng lúc, không giải quyết được vấn đề mà còn gây "bão" kết nối khi khởi động lại (cascading failure). Restart chỉ hữu ích khi lỗi nằm trong chính process. Dependency nên phản ánh qua readiness (ngừng nhận traffic) hoặc circuit breaker.
</details>

3. requests và limits khác nhau thế nào? Vượt CPU limit và memory limit thì chuyện gì xảy ra?
<details><summary>Đáp án</summary>

Requests là lượng đặt trước, scheduler dùng để xếp pod và làm cơ sở chia CPU khi tranh chấp. Limits là trần. Vượt CPU limit → bị throttle (CFS quota), chậm nhưng không chết. Vượt memory limit → OOM killer giết process, container `OOMKilled` exit 137.
</details>

4. Ba QoS class là gì và ảnh hưởng gì?
<details><summary>Đáp án</summary>

Guaranteed (mọi container requests = limits cho CPU và memory), Burstable (có ít nhất một request/limit), BestEffort (không có gì). Khi node thiếu memory, kubelet evict BestEffort trước, rồi Burstable (dùng vượt requests nhiều nhất), Guaranteed sau cùng. QoS cũng ảnh hưởng `oom_score_adj`.
</details>

5. HPA tính số replica thế nào? Vì sao HPA không scale dù CPU cao?
<details><summary>Đáp án</summary>

`desired = ceil(current × currentMetric / target)`, utilization tính theo requests. Không scale có thể do: thiếu requests, metrics-server lỗi (`<unknown>`), đã đạt `maxReplicas`, nằm trong stabilization window/policy giới hạn, hoặc pod mới chưa Ready nên không được tính.
</details>

6. Khi nào dùng VPA, khi nào HPA? Dùng chung được không?
<details><summary>Đáp án</summary>

HPA cho app stateless scale ngang theo tải. VPA điều chỉnh requests/limits cho app khó scale ngang hoặc để tìm kích thước đúng. Không dùng cả hai trên cùng metric CPU/memory vì xung đột; có thể kết hợp HPA theo custom metric + VPA cho tài nguyên, hoặc VPA chế độ `Off` để lấy gợi ý.
</details>

7. PodDisruptionBudget bảo vệ khỏi điều gì và không bảo vệ khỏi điều gì?
<details><summary>Đáp án</summary>

Bảo vệ khỏi voluntary disruption đi qua Eviction API: `kubectl drain`, nâng cấp node, Cluster Autoscaler. Không bảo vệ khỏi node chết, OOM, `kubectl delete pod` trực tiếp, hay việc xóa Deployment. Rolling update của Deployment dùng `maxUnavailable` riêng, không dựa vào PDB.
</details>

8. Vì sao rolling update vẫn có lỗi 502 dù app có graceful shutdown?
<details><summary>Đáp án</summary>

Việc gỡ pod khỏi EndpointSlice và việc gửi SIGTERM diễn ra song song; kube-proxy/Ingress controller cần vài giây để cập nhật. App dừng nhận kết nối ngay khi SIGTERM trong khi vẫn còn traffic tới. Sửa: preStop sleep vài giây, `terminationGracePeriodSeconds` lớn hơn preStop + thời gian shutdown của Spring.
</details>

## 🏋️ Bài tập

**Cơ bản**
- Thêm probes và resources cho Redis (`tcpSocket` port 6379 hoặc `exec redis-cli ping`) và Postgres (`exec pg_isready`). Kiểm tra QoS class của từng pod.
- Cố ý đặt sai path readiness (`/actuator/health/ready`) — mô tả triệu chứng (`kubectl get pod`, `describe`, EndpointSlice) rồi sửa.

**Trung bình**
- Viết script chạy load test liên tục trong lúc `kubectl rollout restart deploy/bookstore-api`; đếm số response lỗi khi **có** và **không có** preStop.
- Cài VPA ở chế độ `Off`, chạy tải 10 phút, đọc khuyến nghị trong `kubectl describe vpa` và so với requests hiện tại.

**Nâng cao**
- Cài KEDA hoặc Prometheus Adapter, scale `bookstore-api` theo request/giây (`http_server_requests_seconds_count`) thay vì CPU.
- Tạo kind cluster 3 worker, thêm `topologySpreadConstraints` theo `kubernetes.io/hostname`, PDB `maxUnavailable: 1`, rồi drain lần lượt từng node trong lúc chạy tải — chứng minh không có downtime.

## 🔗 Tài liệu tham khảo

- [Configure Liveness, Readiness and Startup Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
- [Resource Management for Pods and Containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [Pod Quality of Service Classes](https://kubernetes.io/docs/concepts/workloads/pods/pod-qos/)
- [Horizontal Pod Autoscaling](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)
- [HorizontalPodAutoscaler Walkthrough](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale-walkthrough/)
- [Resource metrics pipeline](https://kubernetes.io/docs/tasks/debug/debug-cluster/resource-metrics-pipeline/)
- [Disruptions](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/)
- [Specifying a Disruption Budget for your Application](https://kubernetes.io/docs/tasks/run-application/configure-pdb/)
- [Pod Lifecycle – Termination of Pods](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-termination)
- [Container Lifecycle Hooks](https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/)
