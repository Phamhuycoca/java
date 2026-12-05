# Bài 7: Storage: PV, PVC & StatefulSet

> Giai đoạn 4: Kubernetes · Cấp độ: 🟡 Trung cấp · [← Bài trước](06-namespace-label.md) · [Roadmap](ROADMAP.md) · [Bài sau →](08-ingress-gateway.md)

> **Bối cảnh:** Postgres của bookstore đang là một Deployment không có volume — xóa Pod là mất sạch sách đã thêm. Ở Docker bạn dùng named volume `pgdata`; trên cluster nhiều node câu hỏi khó hơn: đĩa nằm ở node nào, Pod bị dời sang node khác thì sao, hai replica có ghi chung một đĩa được không? Bài này đi từ volume tạm (`emptyDir`) đến PersistentVolume, StorageClass, rồi chuyển Postgres sang **StatefulSet** — và thảo luận thẳng thắn: có nên tự chạy Postgres trên Kubernetes?

## 🎯 Mục tiêu

- Phân biệt các loại volume: `emptyDir`, `hostPath`, `configMap`/`secret`/`projected` và vòng đời của chúng.
- Hiểu bộ ba **PersistentVolume (PV) – PersistentVolumeClaim (PVC) – StorageClass**, dynamic provisioning, `volumeBindingMode`.
- Chọn đúng **access mode** và **reclaim policy**; biết rủi ro mất dữ liệu.
- Viết **StatefulSet** với headless Service và `volumeClaimTemplates`; hiểu định danh ổn định, thứ tự khởi động, `persistentVolumeClaimRetentionPolicy`.
- Đánh giá các phương án chạy Postgres: managed DB, operator, StatefulSet tự viết.

## 🧰 Chuẩn bị

- Cluster `kind-bookstore` 3 node ([Bài 1](01-architecture-kubectl.md)); namespace `bookstore` với Secret `bookstore-db` (key `username`, `password`) từ [Bài 5](05-configmap-secret.md), ResourceQuota/LimitRange từ [Bài 6](06-namespace-label.md) (PVC 1–10 Gi).
- Kiểm tra StorageClass mặc định của kind:

```bash
kubectl get storageclass
```

Output minh họa:

```
NAME                 PROVISIONER             RECLAIMPOLICY   VOLUMEBINDINGMODE      ALLOWVOLUMEEXPANSION   AGE
standard (default)   rancher.io/local-path   Delete          WaitForFirstConsumer   false                  3h
```

## 📚 Lý thuyết

### Volume: emptyDir, hostPath, configMap

Filesystem của container là **tạm** — container restart là mất mọi thứ ghi vào đó. **Volume** khai báo ở cấp Pod (`spec.volumes`) và được mount vào container (`volumeMounts`).

| Loại | Dữ liệu nằm ở | Sống bao lâu | Dùng cho |
|------|--------------|-------------|----------|
| `emptyDir` | Đĩa node (hoặc RAM với `medium: Memory`) | Bằng vòng đời **Pod** (sống qua container restart, mất khi Pod bị xóa) | Cache, file tạm, chia sẻ file giữa container trong Pod, `/tmp` khi `readOnlyRootFilesystem` |
| `hostPath` | Thư mục thật trên node | Bằng node | Agent hệ thống (DaemonSet đọc `/var/log`) — **tránh** cho app |
| `configMap`, `secret` | API object | Theo object | File cấu hình, chứng chỉ (bài 5) |
| `projected` | Gộp nhiều nguồn (configMap, secret, downwardAPI, serviceAccountToken) vào một thư mục | Theo nguồn | Token ServiceAccount có audience, cấu hình gộp |
| `downwardAPI` | Metadata của chính Pod (label, annotation, resource) | Theo Pod | App cần biết tên Pod, namespace, limit |
| `persistentVolumeClaim` | Lưu trữ bền vững (đĩa cloud, NFS, local…) | **Độc lập** với Pod | Database, file người dùng tải lên |

Redis của bookstore là **cache** — mất dữ liệu khi Pod bị xóa chấp nhận được, nên `emptyDir` là đủ (giữ được qua container restart):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis
  namespace: bookstore
  labels:
    app.kubernetes.io/name: redis
    app.kubernetes.io/instance: bookstore-cache
    app.kubernetes.io/component: cache
    app.kubernetes.io/part-of: bookstore
spec:
  replicas: 1
  selector:
    matchLabels:
      app.kubernetes.io/name: redis
  template:
    metadata:
      labels:
        app.kubernetes.io/name: redis
        app.kubernetes.io/instance: bookstore-cache
        app.kubernetes.io/component: cache
        app.kubernetes.io/part-of: bookstore
    spec:
      containers:
        - name: redis
          image: redis:7-alpine
          args: ["--appendonly", "yes", "--maxmemory", "200mb", "--maxmemory-policy", "allkeys-lru"]
          ports:
            - name: redis
              containerPort: 6379
          resources:
            requests: { cpu: 100m, memory: 256Mi }
            limits: { memory: 256Mi }
          volumeMounts:
            - name: data
              mountPath: /data
      volumes:
        - name: data
          emptyDir:
            sizeLimit: 500Mi       # vượt quá → Pod bị evict
```

**Vì sao tránh `hostPath`:** Pod bị dời sang node khác sẽ thấy thư mục khác (dữ liệu "biến mất"); có thể đọc/ghi file hệ thống của node (rủi ro bảo mật lớn — Pod Security `baseline` chặn `hostPath`).

### PersistentVolume, PersistentVolumeClaim, StorageClass

Kubernetes tách **"ai cung cấp đĩa"** khỏi **"ai dùng đĩa"**:

| Object | Phạm vi | Ai tạo | Vai trò |
|-------|--------|-------|--------|
| **PersistentVolume (PV)** | Cluster-scoped | Admin (tĩnh) hoặc provisioner (động) | Một "ổ đĩa" cụ thể: dung lượng, access mode, backend (EBS, PD, NFS, local…) |
| **PersistentVolumeClaim (PVC)** | Namespaced | Developer | "Phiếu yêu cầu": cần X Gi, access mode Y, class Z |
| **StorageClass (SC)** | Cluster-scoped | Admin | "Loại đĩa" + provisioner + tham số; cho phép tạo PV tự động |

```
Developer                         Cluster                              Hạ tầng
─────────                         ───────                              ───────
PVC data-postgres-0  ──bind──►  PV pvc-3f2a…  ◄──tạo bởi── provisioner ──► đĩa thật
 (2Gi, RWO, class=standard)       (2Gi, RWO)                (CSI driver/      (EBS, PD, thư mục
                                                             local-path)        local trên node…)
Pod ──mount──► PVC
```

PVC độc lập (ví dụ cho một công cụ import dữ liệu):

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: import-data
  namespace: bookstore
  labels:
    app.kubernetes.io/part-of: bookstore
spec:
  accessModes: ["ReadWriteOnce"]
  storageClassName: standard        # bỏ trống → dùng StorageClass mặc định; "" → chỉ bind PV tĩnh không class
  resources:
    requests:
      storage: 1Gi
```

StorageClass tự định nghĩa (ví dụ của kind — trên cloud, `provisioner` là CSI driver như `ebs.csi.aws.com`, `pd.csi.storage.gke.io`):

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: local-retain
provisioner: rancher.io/local-path
reclaimPolicy: Retain                       # giữ PV + dữ liệu khi PVC bị xóa
volumeBindingMode: WaitForFirstConsumer     # chờ Pod được lập lịch rồi mới tạo PV trên đúng node/zone
allowVolumeExpansion: false                 # local-path không hỗ trợ mở rộng
```

**PV tĩnh** (admin tạo trước, ví dụ NFS có sẵn):

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: nfs-covers
spec:
  capacity:
    storage: 10Gi
  accessModes: ["ReadWriteMany"]
  persistentVolumeReclaimPolicy: Retain
  storageClassName: ""
  nfs:
    server: 10.0.0.50
    path: /exports/bookstore-covers
```

**CSI (Container Storage Interface)** là chuẩn plugin lưu trữ: nhà cung cấp viết CSI driver chạy trong cluster; các plugin "in-tree" cũ (`awsElasticBlockStore`, `gcePersistentDisk`…) đã được chuyển sang CSI. CSI còn hỗ trợ **VolumeSnapshot** (`snapshot.storage.k8s.io/v1`) và mở rộng dung lượng — tùy driver.

### Access modes, reclaim policy, dynamic provisioning

**Access modes** (khả năng mount theo **node**, không phải theo Pod):

| Mode | Viết tắt | Ý nghĩa | Ví dụ backend |
|------|---------|---------|---------------|
| ReadWriteOnce | RWO | Đọc-ghi bởi **một node** (nhiều Pod trên cùng node vẫn mount được) | EBS, PD, Azure Disk, local-path |
| ReadOnlyMany | ROX | Chỉ đọc, nhiều node | NFS, một số disk |
| ReadWriteMany | RWX | Đọc-ghi nhiều node | NFS, CephFS, EFS, Azure Files |
| ReadWriteOncePod | RWOP | Đọc-ghi bởi **một Pod** duy nhất (GA từ 1.29, chỉ CSI) | CSI driver hỗ trợ |

> bookstore-api 3 replica cần lưu ảnh bìa sách? Đừng dùng RWX cho việc này — lưu vào **object storage** (S3/MinIO/GCS), app vẫn stateless và scale dễ.

**Reclaim policy** — điều gì xảy ra với PV khi PVC bị xóa:

| Policy | Hành vi | Ghi chú |
|-------|--------|---------|
| `Delete` | Xóa PV **và đĩa thật** | Mặc định của đa số StorageClass động — nguy hiểm cho DB |
| `Retain` | PV chuyển `Released`, dữ liệu còn; admin tự xử lý (không tự bind lại PVC mới) | Khuyến nghị cho dữ liệu quan trọng |
| `Recycle` | (Deprecated) xóa nội dung rồi dùng lại | Không dùng |

Đổi policy của PV đã có: `kubectl patch pv <pv> -p '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'`.

**Vòng đời PV:** `Available` → `Bound` (gắn với một PVC, quan hệ 1–1) → `Released` (PVC bị xóa) → `Failed`/được admin dọn.

**Dynamic provisioning & volumeBindingMode:**

```
volumeBindingMode: Immediate              volumeBindingMode: WaitForFirstConsumer
PVC tạo ─► PV tạo ngay ở node/zone A      PVC tạo ─► Pending (WaitForFirstConsumer)
Pod lập lịch ở zone B ─► không mount được  Pod lập lịch ở node X ─► PV tạo đúng node X ✔
```

Với local storage (kind) và đĩa cloud theo zone, `WaitForFirstConsumer` là bắt buộc trên thực tế. Vì vậy PVC ở trạng thái `Pending` cho tới khi có Pod dùng nó là **bình thường**.

**Mở rộng dung lượng:** nếu SC có `allowVolumeExpansion: true`, sửa `spec.resources.requests.storage` của PVC lên giá trị lớn hơn (không thu nhỏ được).

### StatefulSet: định danh ổn định, volumeClaimTemplates

Deployment coi các Pod là **giống hệt, thay thế được** (tên ngẫu nhiên, dùng chung PVC nếu có). Ứng dụng stateful (DB, Kafka, ZooKeeper, Elasticsearch) cần:

| Nhu cầu | Deployment | **StatefulSet** |
|--------|-----------|-----------------|
| Tên Pod | Ngẫu nhiên `api-79d4b8f6d9-2xkpl` | Cố định theo thứ tự: `postgres-0`, `postgres-1` |
| DNS riêng mỗi Pod | Không | `postgres-0.postgres-headless.bookstore.svc.cluster.local` (cần headless Service) |
| Storage | Mọi Pod dùng chung PVC khai báo | Mỗi Pod **một PVC riêng** từ `volumeClaimTemplates`, đi theo Pod khi bị tạo lại |
| Thứ tự khởi động/dừng | Song song | `OrderedReady`: 0 → 1 → 2 (chờ Ready); dừng ngược lại. Có thể chọn `Parallel` |
| Rolling update | Theo maxSurge/maxUnavailable | Từ ordinal cao xuống thấp, một Pod một lúc; hỗ trợ `partition` (canary theo ordinal) |

```
StatefulSet postgres (serviceName: postgres-headless)
  ├── Pod postgres-0 ──► PVC data-postgres-0 ──► PV pvc-3f2a… (node bookstore-worker)
  └── Pod postgres-1 ──► PVC data-postgres-1 ──► PV pvc-91bc… (node bookstore-worker2)
  Xóa postgres-0 → Pod mới VẪN tên postgres-0, VẪN gắn PVC data-postgres-0
```

`k8s/postgres-statefulset.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres-headless            # bắt buộc cho DNS ổn định của từng Pod
  namespace: bookstore
  labels:
    app.kubernetes.io/name: postgres
    app.kubernetes.io/instance: bookstore-db
    app.kubernetes.io/component: database
    app.kubernetes.io/part-of: bookstore
spec:
  clusterIP: None
  selector:
    app.kubernetes.io/name: postgres
    app.kubernetes.io/instance: bookstore-db
  ports:
    - name: postgres
      port: 5432
      targetPort: postgres
---
apiVersion: v1
kind: Service
metadata:
  name: postgres                     # tên mà bookstore-api đang dùng
  namespace: bookstore
  labels:
    app.kubernetes.io/name: postgres
    app.kubernetes.io/instance: bookstore-db
    app.kubernetes.io/component: database
    app.kubernetes.io/part-of: bookstore
spec:
  selector:
    app.kubernetes.io/name: postgres
    app.kubernetes.io/instance: bookstore-db
  ports:
    - name: postgres
      port: 5432
      targetPort: postgres
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
  namespace: bookstore
  labels:
    app.kubernetes.io/name: postgres
    app.kubernetes.io/instance: bookstore-db
    app.kubernetes.io/component: database
    app.kubernetes.io/part-of: bookstore
spec:
  serviceName: postgres-headless
  replicas: 1                        # Postgres KHÔNG tự thành cluster khi tăng replicas!
  podManagementPolicy: OrderedReady
  updateStrategy:
    type: RollingUpdate
  persistentVolumeClaimRetentionPolicy:   # beta bật mặc định 1.27, GA 1.32
    whenDeleted: Retain              # xóa StatefulSet → giữ PVC
    whenScaled: Retain               # scale xuống → giữ PVC
  selector:
    matchLabels:
      app.kubernetes.io/name: postgres
      app.kubernetes.io/instance: bookstore-db
  template:
    metadata:
      labels:
        app.kubernetes.io/name: postgres
        app.kubernetes.io/instance: bookstore-db
        app.kubernetes.io/component: database
        app.kubernetes.io/part-of: bookstore
    spec:
      terminationGracePeriodSeconds: 60
      containers:
        - name: postgres
          image: postgres:16-alpine
          ports:
            - name: postgres
              containerPort: 5432
          env:
            - name: POSTGRES_DB
              value: bookstore
            - name: POSTGRES_USER
              valueFrom:
                secretKeyRef: { name: bookstore-db, key: username }
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef: { name: bookstore-db, key: password }
            - name: PGDATA               # thư mục con: tránh lỗi "directory not empty" do lost+found
              value: /var/lib/postgresql/data/pgdata
          readinessProbe:
            exec:
              command: ["sh", "-c", "pg_isready -U \"$POSTGRES_USER\" -d \"$POSTGRES_DB\""]
            periodSeconds: 5
          livenessProbe:
            exec:
              command: ["sh", "-c", "pg_isready -U \"$POSTGRES_USER\" -d \"$POSTGRES_DB\""]
            initialDelaySeconds: 30
            periodSeconds: 10
            failureThreshold: 6
          resources:
            requests: { cpu: 250m, memory: 256Mi }
            limits: { memory: 512Mi }
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql/data
  volumeClaimTemplates:
    - metadata:
        name: data                   # PVC sẽ tên data-postgres-0
        labels:
          app.kubernetes.io/name: postgres
          app.kubernetes.io/instance: bookstore-db
      spec:
        accessModes: ["ReadWriteOnce"]
        storageClassName: standard
        resources:
          requests:
            storage: 2Gi
```

> Label được lặp lại ở từng object cho đầy đủ — sự lặp lại này chính là lý do Helm/Kustomize (bài 11) ra đời.

Một số điểm cần nhớ:
- `volumeClaimTemplates` **không sửa được** sau khi tạo StatefulSet; muốn tăng dung lượng phải sửa từng PVC (nếu StorageClass cho phép mở rộng) rồi tạo lại StatefulSet với `kubectl delete sts postgres --cascade=orphan` (giữ Pod/PVC).
- Scale xuống **không** xóa PVC (mặc định `Retain`) → scale lên lại, Pod nhận lại đúng dữ liệu cũ.
- Pod của StatefulSet trên node chết **không** tự được tạo lại ở node khác cho tới khi Pod cũ được xác nhận đã dừng (để tránh hai Pod cùng ghi một đĩa) — cần can thiệp (bài 15).
- `updateStrategy.rollingUpdate.partition: N` → chỉ cập nhật Pod có ordinal ≥ N (canary cho stateful).

### Chạy Postgres trên K8s: nên hay không?

StatefulSet ở trên cho bạn **một Postgres có đĩa bền** — chưa phải hệ thống DB production. Thiếu: replication/failover, backup định kỳ và PITR, nâng cấp major version, tuning, giám sát, connection pooling.

| Phương án | Ưu | Nhược | Khi nào |
|----------|----|------|--------|
| **Managed DB** (RDS, Cloud SQL, Azure Database) | Backup, failover, patch do nhà cung cấp lo; SLA | Chi phí, phụ thuộc cloud, ít quyền tùy chỉnh | **Mặc định cho production** khi đã ở cloud |
| **Operator** (CloudNativePG, Zalando Postgres Operator, Crunchy PGO) | Tự động HA, failover, backup ra object storage, rolling upgrade; khai báo bằng CRD | Phải hiểu operator, vận hành lưu trữ của cluster | On-prem, đa cloud, team có năng lực vận hành K8s |
| **StatefulSet tự viết** | Đơn giản, hiểu rõ từng dòng | Không HA, tự lo backup/upgrade | Dev, test, lab, CI |
| **Helm chart cộng đồng** | Cài nhanh, nhiều tùy chọn | Vẫn cần hiểu bên dưới; một số chart thay đổi chính sách phát hành | Dev/staging |

Câu hỏi nên đặt trước khi chạy DB trên K8s: storage có đủ IOPS và tin cậy (đĩa local mất cùng node)? Ai trực khi failover lúc 2 giờ sáng? RPO/RTO là bao nhiêu và đã **thử restore** chưa?

Với bookstore: **dev/lab** dùng StatefulSet của bài này; **production** khuyến nghị managed Postgres, hoặc CloudNativePG nếu phải chạy trong cluster. Ứng dụng chỉ cần đổi `SPRING_DATASOURCE_URL` — đó là lợi ích của việc tách cấu hình (bài 5).

## 🧪 Thực hành (Lab)

**Mục tiêu:** chuyển Postgres sang StatefulSet + PVC, chứng minh dữ liệu bền qua việc xóa Pod/scale, quan sát PV/PVC, reclaim policy và ràng buộc node của local storage; chuyển Redis sang `emptyDir`.

**Bước 1 — Gỡ Postgres tạm:**

```bash
cd ~/bookstore-k8s
kubectl delete deployment postgres
kubectl delete service postgres
```

(Bookstore-api sẽ báo lỗi kết nối DB trong vài phút — bình thường.)

**Bước 2 — Tạo StatefulSet:** tạo `k8s/postgres-statefulset.yaml` như phần Lý thuyết.

```bash
kubectl apply -f k8s/postgres-statefulset.yaml
kubectl get pvc,pv
kubectl get pod postgres-0 -o wide -w
```

Kết quả (minh họa):

```
NAME                                    STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS
persistentvolumeclaim/data-postgres-0   Bound    pvc-3f2a6c1e-8a4b-4c2d-9f1e-1b2c3d4e5f60   2Gi        RWO            standard

NAME                                                        CAPACITY   RECLAIM POLICY   STATUS   CLAIM                       STORAGECLASS
persistentvolume/pvc-3f2a6c1e-8a4b-4c2d-9f1e-1b2c3d4e5f60   2Gi        Delete           Bound    bookstore/data-postgres-0   standard
```

PVC có thể `Pending` vài giây (WaitForFirstConsumer) trước khi Pod được lập lịch. Pod `postgres-0` → `Running`, `READY 1/1`.

**Bước 3 — Ghi dữ liệu:**

```bash
kubectl exec -it postgres-0 -- psql -U bookstore -d bookstore -c \
  "CREATE TABLE IF NOT EXISTS k8s_lab(id serial primary key, note text);
   INSERT INTO k8s_lab(note) VALUES ('survives pod deletion');"
kubectl rollout restart deploy/bookstore-api     # để app kết nối lại DB mới
kubectl rollout status deploy/bookstore-api
```

(Bookstore-api với Flyway/JPA sẽ tạo schema của nó trong DB mới.)

**Bước 4 — Xóa Pod, dữ liệu còn:**

```bash
kubectl delete pod postgres-0
kubectl get pod postgres-0 -w          # Pod mới, CÙNG tên
kubectl exec postgres-0 -- psql -U bookstore -d bookstore -c "SELECT * FROM k8s_lab;"
```

Kết quả:

```
 id |         note
----+-----------------------
  1 | survives pod deletion
(1 row)
```

**Bước 5 — DNS ổn định của Pod:**

```bash
kubectl run dns-test --rm -it --restart=Never --image=busybox:1.36 -- \
  nslookup postgres-0.postgres-headless.bookstore.svc.cluster.local
```

Kết quả: trả về IP của `postgres-0` (IP có thể đã đổi sau bước 4 — tên DNS thì không).

**Bước 6 — Local storage gắn với node:**

```bash
PV=$(kubectl get pvc data-postgres-0 -o jsonpath='{.spec.volumeName}')
kubectl get pv $PV -o jsonpath='{.spec.nodeAffinity.required.nodeSelectorTerms[0].matchExpressions[0]}'; echo
kubectl get pod postgres-0 -o jsonpath='{.spec.nodeName}'; echo
```

Kết quả: PV có `nodeAffinity` tới đúng node mà `postgres-0` đang chạy (ví dụ `bookstore-worker`). Thử chặn node đó:

```bash
NODE=$(kubectl get pod postgres-0 -o jsonpath='{.spec.nodeName}')
kubectl cordon $NODE
kubectl delete pod postgres-0
kubectl get pod postgres-0
kubectl describe pod postgres-0 | tail -n 4
kubectl uncordon $NODE
```

Kết quả: Pod mới `Pending` với Event dạng `... node(s) had volume node affinity conflict ... node(s) were unschedulable` — vì dữ liệu chỉ nằm trên node đã cordon. Sau `uncordon`, Pod chạy lại. Đây là giới hạn của **local storage**: node chết = Pod không đi đâu được. Đĩa mạng (EBS/PD) gắn được vào node khác cùng zone.

**Bước 7 — Scale và retention:**

```bash
kubectl scale statefulset postgres --replicas=2
kubectl get pod,pvc -l app.kubernetes.io/name=postgres
kubectl scale statefulset postgres --replicas=1
kubectl get pvc
```

Kết quả: `postgres-1` + `data-postgres-1` được tạo (lưu ý: đây là **một Postgres độc lập thứ hai**, không phải replica đồng bộ dữ liệu, và Service `postgres` sẽ chia kết nối cho cả hai — chỉ làm để quan sát rồi scale về ngay). Sau khi scale về 1, `data-postgres-1` **vẫn còn** (`whenScaled: Retain`). Xóa thủ công: `kubectl delete pvc data-postgres-1`.

**Bước 8 — Reclaim policy:** bảo vệ PV của DB trước khi thử nghiệm nguy hiểm:

```bash
kubectl patch pv $PV -p '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'
kubectl get pv $PV -o custom-columns=NAME:.metadata.name,POLICY:.spec.persistentVolumeReclaimPolicy
```

Kết quả: `POLICY Retain` — nếu PVC bị xóa nhầm, dữ liệu trên node vẫn còn để khôi phục.

**Bước 9 — Redis dùng emptyDir:** thay Deployment `redis` trong `k8s/deps-dev.yaml` bằng bản có `emptyDir` ở phần Lý thuyết (giữ nguyên Service `redis`), rồi:

```bash
kubectl apply -f k8s/deps-dev.yaml
kubectl exec deploy/redis -- redis-cli SET hello world
kubectl delete pod -l app.kubernetes.io/name=redis
kubectl exec deploy/redis -- redis-cli GET hello
```

Kết quả: sau khi xóa Pod, `GET hello` trả `(nil)` — emptyDir mất cùng Pod; với cache, điều này chấp nhận được.

**Bước 10 — Kiểm tra quota lưu trữ:** `kubectl describe resourcequota bookstore-quota | grep -E 'storage|persistentvolumeclaims'` — thấy PVC đã được tính vào quota (bài 6).

## ⚠️ Lỗi thường gặp & Best practices

- **PVC `Pending` mãi** → không có StorageClass mặc định/sai tên class, không provisioner, quota/LimitRange chặn (min/max storage), hoặc đúng là đang `WaitForFirstConsumer` (chưa có Pod). Xem `kubectl describe pvc`.
- **Postgres báo `initdb: directory ... exists but is not empty`** → đĩa có `lost+found`. Đặt `PGDATA` là thư mục con.
- **Tăng `replicas` của StatefulSet Postgres để "HA"** → chỉ tạo thêm DB độc lập, dữ liệu không đồng bộ, Service chia request lung tung. Dùng operator/managed DB cho HA.
- **Reclaim `Delete` cho dữ liệu quan trọng** → xóa PVC (hoặc namespace) là mất đĩa. Dùng SC `Retain` hoặc patch PV; có backup.
- **Dùng Deployment + PVC RWO với `replicas > 1`** → Pod trên node khác `Multi-Attach error`. Dùng StatefulSet hoặc RWX đúng mục đích.
- **Rolling update Deployment có PVC RWO** → Pod mới không mount được khi Pod cũ còn giữ đĩa ở node khác; dùng `strategy: Recreate`.
- **`hostPath` cho dữ liệu app** → dữ liệu theo node, rủi ro bảo mật.
- **Không bao giờ thử restore** → backup vô giá trị. Kiểm thử định kỳ.
- Best practice: app stateless + dữ liệu ở DB/object storage; DB production dùng managed hoặc operator; đặt resources và probe cho StatefulSet; giám sát dung lượng PVC.

## 💼 Câu hỏi phỏng vấn

1. emptyDir khác PersistentVolume thế nào?
<details><summary>Đáp án</summary>

emptyDir được tạo khi Pod được gán vào node và bị xóa khi Pod bị xóa; sống qua container restart; nằm trên đĩa node hoặc RAM. PersistentVolume tồn tại độc lập với Pod, có vòng đời riêng, gắn với hạ tầng lưu trữ (disk cloud, NFS…), Pod truy cập qua PVC.
</details>

2. Giải thích PV, PVC, StorageClass và dynamic provisioning.
<details><summary>Đáp án</summary>

PV là tài nguyên lưu trữ cụ thể ở cấp cluster. PVC là yêu cầu lưu trữ của người dùng trong namespace (dung lượng, access mode, class). StorageClass mô tả loại lưu trữ và provisioner. Dynamic provisioning: khi PVC tham chiếu StorageClass, provisioner (CSI driver) tự tạo đĩa và PV tương ứng rồi bind với PVC, không cần admin tạo PV trước.
</details>

3. `WaitForFirstConsumer` giải quyết vấn đề gì?
<details><summary>Đáp án</summary>

Với `Immediate`, PV được tạo ngay khi có PVC, có thể ở zone/node mà Pod sau đó không thể chạy (do ràng buộc tài nguyên, affinity) → Pod không mount được. `WaitForFirstConsumer` hoãn việc tạo/bind PV tới khi Pod dùng PVC được lập lịch, để đĩa được tạo đúng node/zone của Pod.
</details>

4. RWO có nghĩa là chỉ một Pod được mount không?
<details><summary>Đáp án</summary>

Không. RWO giới hạn theo node: một node mount đọc-ghi, nhiều Pod trên cùng node vẫn dùng được. Muốn giới hạn đúng một Pod dùng ReadWriteOncePod (RWOP, GA 1.29, chỉ CSI).
</details>

5. StatefulSet khác Deployment ở điểm nào?
<details><summary>Đáp án</summary>

StatefulSet cho Pod định danh ổn định (tên theo ordinal, DNS riêng qua headless Service), mỗi Pod một PVC riêng từ volumeClaimTemplates và gắn lại khi Pod được tạo lại, thứ tự tạo/xóa/cập nhật có kiểm soát (OrderedReady, rolling update từ ordinal cao, partition). Deployment coi Pod là có thể thay thế, tên ngẫu nhiên, dùng chung volume.
</details>

6. Xóa StatefulSet hoặc scale xuống thì PVC có bị xóa không?
<details><summary>Đáp án</summary>

Mặc định không — PVC được giữ để bảo vệ dữ liệu. Từ `persistentVolumeClaimRetentionPolicy` (beta bật mặc định từ 1.27, GA 1.32) có thể chọn `whenDeleted`/`whenScaled` là `Retain` hoặc `Delete`. Nếu PVC bị xóa, việc dữ liệu còn hay không phụ thuộc reclaim policy của PV.
</details>

7. Có nên chạy Postgres production trên Kubernetes?
<details><summary>Đáp án</summary>

Được nếu có năng lực vận hành và dùng operator trưởng thành (CloudNativePG…) với storage đáng tin cậy, backup/PITR ra object storage, giám sát và diễn tập restore. Nếu ở cloud và không có lý do đặc biệt, managed DB thường là lựa chọn an toàn và rẻ hơn về công sức. StatefulSet tự viết không có HA/backup chỉ hợp dev/test.
</details>

8. Pod StatefulSet trên node chết, vì sao không tự chạy lại ở node khác ngay?
<details><summary>Đáp án</summary>

StatefulSet đảm bảo tối đa một Pod cho mỗi định danh (at-most-one). Khi node mất liên lạc, control plane không biết Pod cũ đã thật sự dừng hay chưa; tạo Pod mới có thể dẫn tới hai Pod ghi cùng dữ liệu. Cần xác nhận node đã chết (xóa node object, force delete Pod, hoặc cơ chế non-graceful node shutdown với taint `out-of-service`).
</details>

## 🏋️ Bài tập

**Cơ bản**
- Tạo Pod có hai container chia sẻ `emptyDir` với `medium: Memory` và `sizeLimit: 64Mi`; container A ghi file, container B đọc. Ghi quá giới hạn và quan sát Pod bị evict.
- Dùng `downwardAPI` volume để đưa label và `limits.memory` của container vào file, in ra từ trong container.

**Trung bình**
- Tạo StorageClass `local-retain` (Retain), deploy StatefulSet Redis 3 replica với `volumeClaimTemplates` dùng class này; xóa StatefulSet và các PVC, chứng minh PV chuyển `Released` và dữ liệu vẫn còn trên node (`docker exec` vào node, xem thư mục của local-path).
- Viết CronJob (xem trước bài 10) chạy `pg_dump` từ `postgres-0` ra một PVC `backups` mỗi giờ; thử restore vào một DB mới.

**Nâng cao**
- Cài CloudNativePG theo tài liệu chính thức, tạo cluster Postgres 3 instance; xóa Pod primary và quan sát failover, đổi `SPRING_DATASOURCE_URL` của bookstore-api sang Service `-rw` do operator tạo.
- Dùng `updateStrategy.rollingUpdate.partition` để nâng image Postgres minor (`16-alpine` → tag patch cụ thể) chỉ cho `postgres-1` trong StatefulSet 2 replica (lab), giải thích vì sao partition hữu ích cho stateful workload.

## 🔗 Tài liệu tham khảo

- [Kubernetes – Volumes](https://kubernetes.io/docs/concepts/storage/volumes/)
- [Kubernetes – Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
- [Kubernetes – Storage Classes](https://kubernetes.io/docs/concepts/storage/storage-classes/)
- [Kubernetes – Dynamic Volume Provisioning](https://kubernetes.io/docs/concepts/storage/dynamic-provisioning/)
- [Kubernetes – StatefulSets](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)
- [Kubernetes – Run a Replicated Stateful Application (tutorial)](https://kubernetes.io/docs/tasks/run-application/run-replicated-stateful-application/)
- [Kubernetes – Volume Snapshots](https://kubernetes.io/docs/concepts/storage/volume-snapshots/)
- [CloudNativePG – Documentation](https://cloudnative-pg.io/documentation/)

← Quay lại [Roadmap](ROADMAP.md) · [README](../README.md)
