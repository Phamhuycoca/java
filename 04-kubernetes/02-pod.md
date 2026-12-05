# Bài 2: Pod

> Giai đoạn 4: Kubernetes · Cấp độ: 🟢 Cơ bản · [← Bài trước](01-architecture-kubectl.md) · [Roadmap](ROADMAP.md) · [Bài sau →](03-deployment.md)

> **Bối cảnh:** Pod là "nguyên tử" của Kubernetes — Deployment, StatefulSet, Job… rốt cuộc đều tạo ra Pod. Trong thực tế bạn hiếm khi tạo Pod trực tiếp, nhưng 80% thời gian debug là đọc trạng thái Pod. Bài này chạy `bookstore-api` dưới dạng một Pod đơn, cố tình để nó lỗi `CrashLoopBackOff`, rồi gỡ lỗi từng bước.

## 🎯 Mục tiêu

- Hiểu Pod là gì, các container trong Pod chia sẻ gì, và vì sao K8s không lập lịch container trực tiếp.
- Đọc/viết manifest Pod đầy đủ: `apiVersion`, `kind`, `metadata`, `spec`.
- Dùng **init container** và **sidecar** (kể cả native sidecar từ K8s 1.29+).
- Nắm vòng đời Pod: phase, trạng thái container, `restartPolicy`, các lỗi `Pending`, `ImagePullBackOff`, `CrashLoopBackOff`, `OOMKilled`.
- Debug thành thạo với `describe`, `logs --previous`, `exec`, `kubectl debug`.

## 🧰 Chuẩn bị

- Cluster `kind-bookstore` từ [Bài 1](01-architecture-kubectl.md), namespace mặc định `bookstore`.
- Image `bookstore-api` từ Giai đoạn Docker. Trong bài, tên image là `ghcr.io/<user>/bookstore-api:1.0.0` — **thay `<user>`** bằng tài khoản GitHub của bạn (kể cả trong lệnh shell, vì `<`/`>` là ký tự chuyển hướng).
- Nạp image vào cluster kind (kind không đọc image của Docker trên máy):

```bash
cd ~/bookstore-api                 # project Spring Boot có Dockerfile
docker build -t ghcr.io/<user>/bookstore-api:1.0.0 .
kind load docker-image ghcr.io/<user>/bookstore-api:1.0.0 --name bookstore
```

> Tag khác `latest` → `imagePullPolicy` mặc định là `IfNotPresent`, nên kubelet dùng image đã nạp sẵn mà không cần pull từ ghcr.io.

## 📚 Lý thuyết

### Pod là gì, vì sao không chạy container trực tiếp

**Pod** là nhóm **một hoặc nhiều container** luôn được lập lịch **cùng nhau trên cùng một node** và chia sẻ:

- **Network namespace**: một IP chung, các container gọi nhau qua `localhost`, không được trùng port.
- **Volume** khai báo trong `spec.volumes` (mỗi container tự chọn mount hay không).
- Vòng đời và cấu hình lập lịch (node, tài nguyên, ServiceAccount).

```
            Pod bookstore-api  (IP 10.244.1.7)
   ┌───────────────────────────────────────────────┐
   │  ┌──────────────┐        ┌──────────────────┐ │
   │  │ container api │◄─────►│ container sidecar │ │   localhost:8080
   │  │  :8080        │  lo   │  (log shipper)    │ │
   │  └──────┬───────┘        └────────┬─────────┘ │
   │         └──── volume "logs" (emptyDir) ┘       │
   │  "pause" container giữ network namespace       │
   └───────────────────────────────────────────────┘
```

Vì sao có Pod thay vì container trần?
- Một số tiến trình **phải** đi cùng nhau (app + proxy, app + agent đọc log) — cần chung IP, chung đĩa, cùng node, cùng sống chết.
- Pod là đơn vị mà scheduler, IP, probe, tài nguyên, bảo mật được gắn vào — tách khỏi chi tiết của runtime.
- **Một Pod = một instance của ứng dụng.** Scale là tăng **số Pod**, không phải thêm container vào Pod.

Pod là **ephemeral** (dùng một lần): Pod chết sẽ không "sống lại" — controller tạo **Pod mới** với tên và IP mới. Vì vậy:
- Không tạo Pod trần cho ứng dụng thật — dùng Deployment/StatefulSet/Job (bài 3, 7, 10).
- Không hard-code IP Pod — dùng Service (bài 4).

### Manifest YAML: apiVersion, kind, metadata, spec

`k8s/pod-api.yaml`:

```yaml
apiVersion: v1                  # API group/version: Pod thuộc core group "v1"
kind: Pod                       # loại object
metadata:
  name: bookstore-api           # duy nhất trong namespace
  namespace: bookstore
  labels:                       # dùng để chọn (selector) – bài 6
    app.kubernetes.io/name: bookstore-api
    app.kubernetes.io/part-of: bookstore
  annotations:                  # metadata tự do, không dùng để chọn
    description: "Pod demo bài 2"
spec:
  restartPolicy: Always         # Always (mặc định) | OnFailure | Never
  terminationGracePeriodSeconds: 30
  containers:
    - name: api
      image: ghcr.io/<user>/bookstore-api:1.0.0
      imagePullPolicy: IfNotPresent
      ports:
        - name: http
          containerPort: 8080   # chỉ mang tính tài liệu; không "publish" như docker -p
      env:
        - name: SPRING_DATASOURCE_URL
          value: jdbc:postgresql://postgres:5432/bookstore
        - name: SPRING_DATASOURCE_USERNAME
          value: bookstore
        - name: SPRING_DATASOURCE_PASSWORD
          value: S3cret!        # CHỈ cho lab; bài 5 chuyển sang Secret
        - name: JAVA_TOOL_OPTIONS
          value: "-XX:MaxRAMPercentage=70"
      resources:                # chi tiết ở bài 9
        requests:
          cpu: 250m
          memory: 512Mi
        limits:
          memory: 512Mi
```

Bốn trường top-level bắt buộc với mọi object:

| Trường | Ý nghĩa | Tra cứu |
|-------|---------|---------|
| `apiVersion` | `<group>/<version>`; core group chỉ ghi `v1` | `kubectl api-resources` (cột APIVERSION) |
| `kind` | Loại object, PascalCase | `kubectl api-resources` (cột KIND) |
| `metadata` | `name`, `namespace`, `labels`, `annotations` (hệ thống thêm `uid`, `resourceVersion`, `creationTimestamp`…) | `kubectl explain pod.metadata` |
| `spec` | Trạng thái mong muốn — mỗi kind một schema riêng | `kubectl explain pod.spec` |

Trường `status` do hệ thống ghi; bạn không viết vào manifest.

**Docker → Pod spec:**

| `docker run` | Pod spec |
|-------------|----------|
| `IMAGE` | `containers[].image` |
| `--entrypoint` / `CMD` | `command` (ghi đè ENTRYPOINT) / `args` (ghi đè CMD) |
| `-e KEY=VAL` | `env` |
| `-p 8080:8080` | Không có — dùng Service hoặc `port-forward` |
| `-v vol:/path` | `volumes` + `volumeMounts` |
| `--memory`, `--cpus` | `resources.limits` / `requests` |
| `--restart` | `restartPolicy` (cấp Pod, áp cho mọi container) |
| `--user`, `--read-only` | `securityContext` |

### Multi-container: sidecar, init container

**Init container** chạy **tuần tự, đến khi xong**, trước khi container chính khởi động. Mỗi init container phải thoát mã 0; nếu lỗi, kubelet chạy lại theo `restartPolicy`. Dùng cho: chờ dependency, chạy migration, tải file cấu hình, sửa quyền thư mục.

**Sidecar** chạy **song song** với container chính suốt vòng đời Pod: proxy (Envoy trong service mesh), log shipper, thu thập metrics, đồng bộ file.

Từ Kubernetes **1.29** (beta, bật mặc định; **GA ở 1.33**) có **native sidecar**: khai báo trong `initContainers` kèm `restartPolicy: Always`. Lợi ích so với sidecar "kiểu cũ" (khai báo trong `containers`):
- Khởi động **trước** container chính và sẵn sàng trước (hữu ích cho proxy).
- Được tắt **sau** container chính khi Pod dừng.
- Không chặn Job hoàn tất (sidecar kiểu cũ chạy mãi làm Job không bao giờ `Complete`).

Ví dụ `k8s/pod-api-multi.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: bookstore-api-multi
  namespace: bookstore
  labels:
    app.kubernetes.io/name: bookstore-api
    app.kubernetes.io/part-of: bookstore
spec:
  initContainers:
    # 1) Init container thường: chờ Postgres chấp nhận kết nối
    - name: wait-for-db
      image: postgres:16-alpine
      command: ["sh", "-c"]
      args:
        - |
          until pg_isready -h postgres -p 5432 -U bookstore; do
            echo "waiting for postgres..."; sleep 2;
          done
    # 2) Native sidecar (K8s 1.29+): đọc file log app ghi ra
    - name: log-tailer
      image: busybox:1.36
      restartPolicy: Always            # dấu hiệu của native sidecar
      command: ["sh", "-c", "touch /logs/app.log; tail -n+1 -F /logs/app.log"]
      volumeMounts:
        - name: logs
          mountPath: /logs
  containers:
    - name: api
      image: ghcr.io/<user>/bookstore-api:1.0.0
      ports:
        - name: http
          containerPort: 8080
      env:
        - name: SPRING_DATASOURCE_URL
          value: jdbc:postgresql://postgres:5432/bookstore
        - name: SPRING_DATASOURCE_USERNAME
          value: bookstore
        - name: SPRING_DATASOURCE_PASSWORD
          value: S3cret!
        - name: LOGGING_FILE_NAME          # Spring Boot ghi log ra file này
          value: /logs/app.log
      volumeMounts:
        - name: logs
          mountPath: /logs
  volumes:
    - name: logs
      emptyDir: {}
```

Các pattern multi-container kinh điển:

| Pattern | Ví dụ | Ghi chú |
|---------|-------|---------|
| **Sidecar** | Envoy proxy, log shipper, git-sync | Mở rộng chức năng container chính |
| **Ambassador** | Proxy local tới DB/cache bên ngoài | App gọi `localhost`, ambassador lo kết nối thật |
| **Adapter** | Chuyển định dạng metrics/log sang chuẩn chung | Ví dụ exporter Prometheus |
| **Init** | Migration, chờ dependency, tải config | Chạy xong rồi thoát |

> Đừng nhét Postgres và bookstore-api vào cùng một Pod: chúng scale khác nhau, vòng đời khác nhau. Quy tắc: chỉ gộp khi hai container **không thể sống thiếu nhau** và **phải** nằm cùng node.

### Vòng đời Pod, restartPolicy, trạng thái (Pending, CrashLoopBackOff…)

**Phase** của Pod (`status.phase`) — tóm tắt ở mức cao:

| Phase | Ý nghĩa |
|-------|---------|
| `Pending` | Đã được chấp nhận nhưng chưa chạy: chưa được lập lịch, đang pull image, init container đang chạy |
| `Running` | Đã gán node, ít nhất một container đang chạy (hoặc đang khởi động/khởi động lại) |
| `Succeeded` | Mọi container thoát mã 0 và sẽ không chạy lại (Job) |
| `Failed` | Mọi container đã dừng, ít nhất một container thoát lỗi và không chạy lại |
| `Unknown` | Không liên lạc được node |

Cột `STATUS` trong `kubectl get pods` **không phải** phase — nó là bản tóm tắt kubectl tính ra, thường lấy `reason` của container. Các giá trị hay gặp:

```
Pending ──► ContainerCreating ──► Running ──► Completed / Error
   │               │                  │
   │               ├─► ErrImagePull ─► ImagePullBackOff
   │               └─► CreateContainerConfigError (thiếu ConfigMap/Secret)
   │                                  └─► (crash) ─► CrashLoopBackOff
   └─► (không node nào đủ chỗ) – vẫn Pending, xem Events "FailedScheduling"
```

| STATUS | Nguyên nhân thường gặp | Kiểm tra |
|--------|------------------------|----------|
| `Pending` | Thiếu CPU/RAM, PVC chưa bind, nodeSelector/taint không khớp | `describe` → Events `FailedScheduling` |
| `ErrImagePull` / `ImagePullBackOff` | Sai tên/tag, registry private thiếu `imagePullSecrets`, kind chưa `load` image | `describe` → Events `Failed to pull image` |
| `CreateContainerConfigError` | Tham chiếu ConfigMap/Secret/key không tồn tại | `describe` |
| `CrashLoopBackOff` | Container khởi động rồi thoát liên tục (lỗi cấu hình, không kết nối DB, sai lệnh) | `logs --previous` |
| `OOMKilled` | Vượt memory limit → kernel kill (exit code 137) | `describe` → `Last State: Terminated, Reason: OOMKilled` |
| `Init:0/1`, `Init:CrashLoopBackOff` | Init container chưa xong/lỗi | `logs <pod> -c <init-name>` |
| `Terminating` kéo dài | Process không xử lý SIGTERM, finalizer | `describe`, `terminationGracePeriodSeconds` |

**restartPolicy** (cấp Pod):

| Giá trị | Hành vi | Dùng cho |
|--------|---------|----------|
| `Always` (mặc định) | Luôn khởi động lại container khi thoát (kể cả exit 0) | Service chạy lâu dài (Deployment chỉ cho phép giá trị này) |
| `OnFailure` | Chỉ restart khi exit ≠ 0 | Job |
| `Never` | Không restart | Job, Pod debug một lần |

Kubelet restart với **exponential backoff**: 10s, 20s, 40s… tối đa 5 phút, reset sau khi container chạy ổn định 10 phút. Trong khoảng chờ, STATUS hiển thị `CrashLoopBackOff` — đây là **triệu chứng**, nguyên nhân nằm trong log lần chạy trước.

**Dừng Pod (graceful shutdown):**

```
kubectl delete pod ─► Pod đánh dấu Terminating, bị gỡ khỏi Endpoint của Service
                   ─► chạy preStop hook (nếu có)
                   ─► gửi SIGTERM tới PID 1 của từng container
                   ─► chờ tối đa terminationGracePeriodSeconds (mặc định 30s)
                   ─► SIGKILL nếu còn sống
```

Spring Boot cần `server.shutdown=graceful` (mặc định từ Boot 3.4; bản cũ hơn phải bật) và process Java phải là PID 1 hoặc nhận được SIGTERM (Dockerfile dùng exec form). Chi tiết ở bài 9.

### Debug Pod: logs, exec, describe, kubectl debug

Quy trình gợi ý:

```
kubectl get pod  ──► STATUS gì?
     │
     ├─ Pending / ImagePull / ConfigError ─► kubectl describe pod (đọc Events từ dưới lên)
     ├─ CrashLoopBackOff ─► kubectl logs <pod> --previous  (+ describe: Exit Code, Reason)
     ├─ Running nhưng sai ─► kubectl logs -f / kubectl exec / port-forward
     └─ Image không có shell (distroless) ─► kubectl debug (ephemeral container)
```

```bash
kubectl describe pod bookstore-api
kubectl logs bookstore-api                      # container duy nhất
kubectl logs bookstore-api-multi -c api         # chọn container
kubectl logs bookstore-api-multi --all-containers --prefix
kubectl logs bookstore-api --previous           # log của lần chạy TRƯỚC (đã crash)
kubectl logs bookstore-api --since=10m --tail=100 -f
kubectl exec -it bookstore-api -- sh            # cần shell trong image
kubectl exec bookstore-api -- env | grep SPRING
kubectl get pod bookstore-api -o jsonpath='{.status.containerStatuses[0].lastState}'
```

**`kubectl debug`** — ba cách dùng:

```bash
# 1) Ephemeral container (stable từ 1.25): gắn container công cụ vào Pod đang chạy,
#    --target để thấy process của container "api" (chung process namespace)
kubectl debug -it bookstore-api --image=busybox:1.36 --target=api -- sh

# 2) Bản sao Pod để thử nghiệm (đổi lệnh khởi động, thêm container debug)
kubectl debug bookstore-api -it --copy-to=bookstore-api-debug \
  --container=api -- sh

# 3) Debug node: tạo Pod đặc quyền trên node, filesystem node mount ở /host
kubectl debug node/bookstore-worker -it --image=busybox:1.36
```

Ephemeral container không thể xóa khỏi Pod sau khi thêm (Pod sẽ được thay thế khi Deployment rollout), và không có port/probe/resources. Cách 2 hữu ích khi container chính crash ngay lập tức: bản sao chạy `sh` thay vì app để bạn kiểm tra filesystem, env.

Pod tạm để thử mạng/DNS:

```bash
kubectl run tmp --rm -it --restart=Never --image=busybox:1.36 -- sh
# bên trong: nslookup postgres ; wget -qO- http://bookstore-api:80/actuator/health
```

## 🧪 Thực hành (Lab)

**Mục tiêu:** chạy bookstore-api thành Pod, quan sát `CrashLoopBackOff` khi thiếu DB, sửa bằng cách thêm Postgres, dùng init container, và thực hành các công cụ debug.

**Bước 1 — Tạo Pod khi chưa có DB:**

```bash
mkdir -p ~/bookstore-k8s/k8s && cd ~/bookstore-k8s
# tạo k8s/pod-api.yaml như phần Lý thuyết (đã thay <user>)
kubectl apply -f k8s/pod-api.yaml
kubectl get pod bookstore-api -w
```

Kết quả (minh họa) sau 1–2 phút:

```
NAME            READY   STATUS              RESTARTS      AGE
bookstore-api   0/1     ContainerCreating   0             2s
bookstore-api   1/1     Running             0             4s
bookstore-api   0/1     Error               0             18s
bookstore-api   1/1     Running             1 (3s ago)    21s
bookstore-api   0/1     Error               1 (17s ago)   35s
bookstore-api   0/1     CrashLoopBackOff    1 (13s ago)   47s
```

**Bước 2 — Tìm nguyên nhân:**

```bash
kubectl describe pod bookstore-api | sed -n '/State:/,/Restart Count/p'
kubectl logs bookstore-api --previous | tail -n 20
```

Kết quả: `Last State: Terminated, Reason: Error, Exit Code: 1`; log có dòng tương tự `java.net.UnknownHostException: postgres` hoặc `Connection to postgres:5432 refused` → app không tìm thấy DB.

**Bước 3 — Chạy Postgres tạm thời:**

```bash
kubectl run postgres --image=postgres:16-alpine \
  --env=POSTGRES_DB=bookstore --env=POSTGRES_USER=bookstore --env=POSTGRES_PASSWORD='S3cret!' \
  --labels=app.kubernetes.io/name=postgres --port=5432
kubectl expose pod postgres --port=5432     # tạo Service "postgres" – bài 4 học kỹ
kubectl wait --for=condition=Ready pod/postgres --timeout=90s
```

Postgres này không có volume bền vững — **chỉ dùng cho lab**, bài 7 thay bằng StatefulSet + PVC.

Chờ lần restart kế tiếp của `bookstore-api` (tối đa vài phút do backoff) hoặc xóa và tạo lại cho nhanh:

```bash
kubectl delete pod bookstore-api
kubectl apply -f k8s/pod-api.yaml
kubectl get pod bookstore-api -w
```

Kết quả: `1/1 Running`, `RESTARTS 0` ổn định.

**Bước 4 — Gọi thử bằng port-forward:**

```bash
kubectl port-forward pod/bookstore-api 8080:8080
# terminal khác:
curl -s localhost:8080/actuator/health
```

Kết quả: `{"status":"UP"}` (nội dung có thể chi tiết hơn tùy cấu hình actuator).

**Bước 5 — Init container + native sidecar:**

```bash
kubectl delete pod postgres          # tạm xóa DB để thấy init container chờ
kubectl apply -f k8s/pod-api-multi.yaml
kubectl get pod bookstore-api-multi
kubectl logs bookstore-api-multi -c wait-for-db -f
```

Kết quả: STATUS `Init:0/2`, log `postgres:5432 - no response` / `waiting for postgres...` lặp lại. Tạo lại Postgres bằng lệnh `kubectl run postgres ...` ở Bước 3 (Service `postgres` vẫn còn). Sau đó:

```bash
kubectl get pod bookstore-api-multi -w
kubectl logs bookstore-api-multi -c log-tailer --tail=5
```

Kết quả: STATUS đi qua `Init:1/2` → `PodInitializing` → `Running` với `READY 2/2` (container `api` + native sidecar `log-tailer`); log của `log-tailer` là log Spring Boot đọc từ file. Trên cluster < 1.29, field `restartPolicy` trong init container bị từ chối hoặc bỏ qua — khi đó chuyển `log-tailer` sang danh sách `containers`.

**Bước 6 — Exec & debug:**

```bash
kubectl exec -it bookstore-api -- sh -c 'id; ls /; env | grep SPRING_'
kubectl debug -it bookstore-api --image=busybox:1.36 --target=api -- sh
# trong shell debug:
ps            # thấy process java của container api (PID namespace chung)
nslookup postgres
exit
kubectl get pod bookstore-api -o jsonpath='{.spec.ephemeralContainers[*].name}'; echo
```

Kết quả: lệnh cuối in tên ephemeral container dạng `debugger-xxxxx`.

**Bước 7 — OOMKilled có chủ đích:**

```bash
kubectl run oom --image=busybox:1.36 --restart=Never \
  --overrides='{"spec":{"containers":[{"name":"oom","image":"busybox:1.36","command":["sh","-c","head -c 200m /dev/zero | tail"],"resources":{"limits":{"memory":"64Mi"}}}]}}'
kubectl get pod oom -w
kubectl describe pod oom | grep -A3 'State:'
```

Kết quả: STATUS `OOMKilled`, `Reason: OOMKilled`, `Exit Code: 137`.

**Bước 8 — Dọn dẹp:**

```bash
kubectl delete pod bookstore-api bookstore-api-multi oom --ignore-not-found
```

Giữ lại Pod + Service `postgres` cho bài 3 (hoặc xóa, bài 3 có manifest Postgres riêng).

## ⚠️ Lỗi thường gặp & Best practices

- **Tạo Pod trần cho ứng dụng thật** → Pod chết là mất, không tự tạo lại khi node hỏng. Dùng Deployment.
- **Đọc `kubectl logs` thay vì `--previous` khi CrashLoopBackOff** → chỉ thấy log rỗng của lần chạy mới. Luôn thêm `--previous`.
- **`kind load` quên làm / dùng tag `latest`** → `ErrImagePull` vì `latest` mặc định `imagePullPolicy: Always`. Dùng tag cụ thể.
- **Sửa Pod trực tiếp** → hầu hết field của `spec` là bất biến (chỉ sửa được `image`, một số toleration, `activeDeadlineSeconds`…). Xóa và tạo lại, hoặc sửa ở Deployment.
- **Nhét nhiều tiến trình không liên quan vào một Pod** → không scale độc lập được.
- **Init container không có timeout** → Pod kẹt `Init` mãi. Ghi log rõ ràng, cân nhắc giới hạn số lần thử.
- **App không xử lý SIGTERM** → mất request khi deploy. Dùng exec form trong Dockerfile, bật graceful shutdown.
- Best practice: mỗi container đặt `name` cho port (`http`) để Service/probe tham chiếu theo tên.
- Best practice: luôn có `resources.requests` (bài 9) và label chuẩn `app.kubernetes.io/*` (bài 6).

## 💼 Câu hỏi phỏng vấn

1. Pod là gì? Các container trong một Pod chia sẻ những gì?
<details><summary>Đáp án</summary>

Pod là đơn vị triển khai nhỏ nhất, gồm một hoặc nhiều container được lập lịch cùng nhau trên một node. Chúng chia sẻ network namespace (cùng IP, gọi nhau qua localhost), các volume được khai báo trong Pod, và vòng đời/cấu hình lập lịch. Mỗi container vẫn có filesystem riêng (từ image) và giới hạn tài nguyên riêng.
</details>

2. Khi nào nên đặt hai container vào cùng một Pod?
<details><summary>Đáp án</summary>

Khi chúng gắn chặt: phải cùng node, chia sẻ file hoặc localhost, cùng scale, cùng sống chết — ví dụ app + service mesh proxy, app + log shipper đọc file log. Không gộp các service độc lập như app và database.
</details>

3. Init container khác sidecar thế nào? Native sidecar là gì?
<details><summary>Đáp án</summary>

Init container chạy tuần tự đến khi hoàn tất, trước container chính; dùng để chuẩn bị. Sidecar chạy song song suốt vòng đời Pod. Native sidecar (beta bật mặc định từ 1.29, GA 1.33) là init container có `restartPolicy: Always`: khởi động trước container chính, không chặn các init container sau, được dừng sau container chính và không làm Job bị treo.
</details>

4. `CrashLoopBackOff` nghĩa là gì và bạn debug thế nào?
<details><summary>Đáp án</summary>

Container liên tục khởi động rồi thoát; kubelet đang chờ theo backoff (10s → 5 phút) trước lần restart tiếp. Debug: `kubectl describe pod` xem Exit Code, Reason, Events; `kubectl logs --previous` xem log lần chạy lỗi; kiểm tra lệnh khởi động, env, ConfigMap/Secret, kết nối dependency, probe liveness quá gắt, OOMKilled. Nếu cần, `kubectl debug --copy-to` để chạy shell thay cho app.
</details>

5. Phase `Running` có nghĩa là app đã sẵn sàng phục vụ không?
<details><summary>Đáp án</summary>

Không. `Running` chỉ nghĩa là Pod đã gán node và ít nhất một container đang chạy. Sẵn sàng phục vụ thể hiện ở condition `Ready` (cột READY `1/1`), dựa trên readiness probe. Service chỉ gửi traffic tới Pod Ready.
</details>

6. Exit code 137 và `OOMKilled` nghĩa là gì?
<details><summary>Đáp án</summary>

137 = 128 + 9 (SIGKILL). `OOMKilled` nghĩa là container dùng vượt memory limit và bị kernel OOM killer giết. Cách xử lý: tăng limit hoặc giảm bộ nhớ app (với JVM, đặt `-XX:MaxRAMPercentage` hợp lý để heap + off-heap nằm trong limit). Exit 137 không kèm OOMKilled thường là bị SIGKILL sau khi hết grace period.
</details>

7. `kubectl debug` dùng khi nào? Ephemeral container có hạn chế gì?
<details><summary>Đáp án</summary>

Khi image không có shell/công cụ (distroless), container crash ngay, hoặc cần debug node. Ephemeral container được gắn vào Pod đang chạy, có thể dùng `--target` để chia sẻ process namespace. Hạn chế: không có port, probe, resources; không xóa được khỏi Pod; không restart. Có thể dùng `--copy-to` để tạo Pod bản sao thay vì sửa Pod gốc.
</details>

8. Điều gì xảy ra khi xóa một Pod?
<details><summary>Đáp án</summary>

Pod chuyển Terminating, bị gỡ khỏi EndpointSlice của Service; chạy preStop hook; gửi SIGTERM tới container; chờ tới `terminationGracePeriodSeconds` (mặc định 30s); hết hạn thì SIGKILL. Sau đó object bị xóa khỏi API. Nếu Pod thuộc ReplicaSet, controller tạo Pod mới thay thế.
</details>

## 🏋️ Bài tập

**Cơ bản**
- Viết manifest Pod `redis` dùng `redis:7-alpine`, port tên `redis` 6379, label `app.kubernetes.io/name: redis`. Dùng `kubectl exec` chạy `redis-cli ping`.
- Cố tình đặt image `ghcr.io/<user>/bookstore-api:9.9.9` (không tồn tại), mô tả chuỗi STATUS và nội dung Events.

**Trung bình**
- Thêm init container chạy Flyway migration (image `flyway/flyway`) trước bookstore-api, mount script SQL từ một `emptyDir` do một init container khác ghi ra.
- Tạo Pod có `restartPolicy: OnFailure` chạy `sh -c 'exit $((RANDOM % 2))'` (busybox), quan sát số lần restart và trạng thái cuối cùng.

**Nâng cao**
- So sánh sidecar kiểu cũ và native sidecar trong một Job: tạo Job có container chính `sleep 5` và sidecar `tail -f /dev/null`, chứng minh Job chỉ `Complete` khi dùng native sidecar.
- Dùng `kubectl debug --copy-to` với `--share-processes` và image `eclipse-temurin:21-jdk` để chạy `jcmd`/`jstack` lên process Java của bookstore-api (gợi ý: image app có thể thiếu công cụ JDK).

## 🔗 Tài liệu tham khảo

- [Kubernetes – Pods](https://kubernetes.io/docs/concepts/workloads/pods/)
- [Kubernetes – Pod Lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
- [Kubernetes – Init Containers](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/)
- [Kubernetes – Sidecar Containers](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/)
- [Kubernetes – Ephemeral Containers](https://kubernetes.io/docs/concepts/workloads/pods/ephemeral-containers/)
- [Kubernetes – Debug Running Pods](https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/)
- [Kubernetes – Determine the Reason for Pod Failure](https://kubernetes.io/docs/tasks/debug/debug-application/determine-reason-pod-failure/)
- [kind – Loading an Image Into Your Cluster](https://kind.sigs.k8s.io/docs/user/quick-start/#loading-an-image-into-your-cluster)

← Quay lại [Roadmap](ROADMAP.md) · [README](../README.md)
