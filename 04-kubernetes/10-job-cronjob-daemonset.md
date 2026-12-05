# Bài 10: Job, CronJob & DaemonSet

> Giai đoạn 4: Kubernetes · Cấp độ: 🟡 Trung cấp · [← Bài trước](09-probes-resources-autoscaling.md) · [Roadmap](ROADMAP.md) · [Bài sau →](11-helm.md)

> **Bối cảnh:** Deployment giả định process chạy **mãi mãi** — container thoát là bị restart. Nhưng `bookstore` còn có việc khác: chạy migration Flyway một lần trước khi deploy, backup Postgres mỗi đêm, gửi email báo cáo, và một agent thu thập log trên **mỗi** node. Bài này dùng đúng loại workload cho từng việc.

## 🎯 Mục tiêu

- Viết **Job** với `completions`, `parallelism`, `backoffLimit`, `activeDeadlineSeconds`, `ttlSecondsAfterFinished`; hiểu Indexed Job và `podFailurePolicy`.
- Viết **CronJob** với `schedule`, `timeZone`, `concurrencyPolicy`, `startingDeadlineSeconds`, history limits; chạy thử thủ công.
- Viết **DaemonSet** chạy agent trên mọi node, kể cả control-plane (toleration), cập nhật bằng rolling update.
- Chọn đúng workload: Deployment / StatefulSet / DaemonSet / Job / CronJob.

## 🧰 Chuẩn bị

- Namespace `bookstore` có Postgres (Bài 7) và Secret `bookstore-db` (key `password`).
- Để thấy rõ DaemonSet, nên có kind **nhiều node**. Tạo cluster mới (hoặc dùng cluster hiện có nếu đã nhiều node):

```yaml
# kind-multi.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: bookstore-multi
nodes:
  - role: control-plane
  - role: worker
  - role: worker
```

```bash
kind create cluster --config kind-multi.yaml
kubectl get nodes
# Output minh họa:
# NAME                            STATUS   ROLES           AGE   VERSION
# bookstore-multi-control-plane   Ready    control-plane   60s   v1.33.1
# bookstore-multi-worker          Ready    <none>          40s   v1.33.1
# bookstore-multi-worker2         Ready    <none>          40s   v1.33.1
```

(Nếu tạo cluster mới, cần tạo lại namespace `bookstore` + Postgres + Secret như các bài trước.)

## 📚 Lý thuyết

### Job: completions, parallelism, backoffLimit

**Job** tạo pod và theo dõi tới khi đủ số lần **thành công** (exit code 0). Dùng cho tác vụ có điểm kết thúc: migration, batch import, gửi email hàng loạt.

```yaml
# job-migrate.yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: bookstore-migrate-1-1-0
  namespace: bookstore
  labels:
    app.kubernetes.io/name: bookstore-migrate
    app.kubernetes.io/part-of: bookstore
    app.kubernetes.io/version: "1.1.0"
spec:
  backoffLimit: 3                 # số lần retry tối đa (mặc định 6)
  activeDeadlineSeconds: 600      # quá 10 phút → Job Failed, kill mọi pod
  ttlSecondsAfterFinished: 3600   # tự xóa Job + pod 1 giờ sau khi xong
  template:
    metadata:
      labels:
        app.kubernetes.io/name: bookstore-migrate
    spec:
      restartPolicy: Never        # Job chỉ chấp nhận Never hoặc OnFailure
      containers:
        - name: flyway
          image: flyway/flyway:11   # kiểm tra tag mới trên Docker Hub
          args: ["migrate"]
          env:
            - name: FLYWAY_URL
              value: jdbc:postgresql://postgres:5432/bookstore
            - name: FLYWAY_USER
              value: bookstore
            - name: FLYWAY_PASSWORD
              valueFrom:
                secretKeyRef: { name: bookstore-db, key: password }
            - name: FLYWAY_LOCATIONS
              value: filesystem:/flyway/sql
          volumeMounts:
            - name: sql
              mountPath: /flyway/sql
          resources:
            requests: { cpu: 100m, memory: 256Mi }
            limits:   { memory: 256Mi }
      volumes:
        - name: sql
          configMap:
            name: bookstore-migrations   # chứa V1__init.sql, V2__add_isbn.sql...
```

| Field | Ý nghĩa |
|-------|---------|
| `completions` | Số pod phải thành công (mặc định 1) |
| `parallelism` | Số pod chạy đồng thời tối đa (mặc định 1) |
| `backoffLimit` | Số lần fail trước khi Job bị đánh dấu Failed; retry có backoff mũ 10s, 20s, 40s… tối đa 6 phút |
| `activeDeadlineSeconds` | Giới hạn thời gian toàn Job — **ưu tiên hơn** `backoffLimit` |
| `ttlSecondsAfterFinished` | Dọn rác tự động (nếu không, Job và pod hoàn thành nằm lại mãi) |
| `completionMode: Indexed` | Mỗi pod nhận chỉ số `JOB_COMPLETION_INDEX` (0..completions-1) |
| `podFailurePolicy` | Quy tắc theo exit code/condition: `FailJob`, `Ignore`, `Count` (GA 1.31) |
| `suspend` | Tạm dừng/khởi chạy Job |

`restartPolicy`:
- `Never`: container fail → pod Failed, Job tạo **pod mới** (dễ xem log từng lần thử).
- `OnFailure`: kubelet restart container **trong cùng pod** (tiết kiệm, nhưng log lần trước khó xem hơn — dùng `kubectl logs --previous`).

Các mẫu song song:

```
completions=1, parallelism=1      → một tác vụ (migration)
completions=5, parallelism=2      → 5 việc giống nhau, mỗi lúc 2 pod
completions=5, parallelism=5,
completionMode=Indexed            → chia dữ liệu thành 5 phần theo index (shard 0..4)
completions không đặt, parallelism=N → work queue: pod tự lấy việc từ hàng đợi tới khi hết
```

Indexed Job ví dụ: tạo lại ảnh thumbnail cho 5 phần kho sách:

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: thumbnail-rebuild
  namespace: bookstore
spec:
  completions: 5
  parallelism: 2
  completionMode: Indexed
  backoffLimit: 4
  podFailurePolicy:
    rules:
      - action: FailJob             # lỗi cấu hình (exit 42) → không retry vô ích
        onExitCodes:
          containerName: worker
          operator: In
          values: [42]
      - action: Ignore              # pod bị evict/preempt không tính vào backoffLimit
        onPodConditions:
          - type: DisruptionTarget
  template:
    spec:
      restartPolicy: Never          # bắt buộc Never khi dùng podFailurePolicy
      containers:
        - name: worker
          image: busybox:1.36
          command: ["sh", "-c", "echo processing shard $JOB_COMPLETION_INDEX; sleep 5"]
```

```bash
kubectl get job thumbnail-rebuild -n bookstore
# Output minh họa:
# NAME                STATUS     COMPLETIONS   DURATION   AGE
# thumbnail-rebuild   Complete   5/5           19s        25s
```

> Cột `STATUS` trong `kubectl get job` có ở kubectl bản mới; bản cũ chỉ hiện `COMPLETIONS`.

### CronJob: lịch, concurrencyPolicy

**CronJob** tạo Job theo lịch cron (5 trường: phút giờ ngày-tháng tháng ngày-tuần).

```yaml
# cronjob-backup.yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: postgres-backup
  namespace: bookstore
  labels:
    app.kubernetes.io/name: postgres-backup
    app.kubernetes.io/part-of: bookstore
spec:
  schedule: "0 2 * * *"            # 02:00 mỗi ngày
  timeZone: "Asia/Ho_Chi_Minh"     # GA từ 1.27; không đặt → theo múi giờ của kube-controller-manager
  concurrencyPolicy: Forbid        # lần trước chưa xong → bỏ qua lần này
  startingDeadlineSeconds: 300     # lỡ lịch > 5 phút (controller down) → bỏ qua
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 3
  jobTemplate:
    spec:
      backoffLimit: 2
      activeDeadlineSeconds: 1800
      template:
        metadata:
          labels:
            app.kubernetes.io/name: postgres-backup
        spec:
          restartPolicy: OnFailure
          containers:
            - name: pg-dump
              image: postgres:16-alpine
              command: ["/bin/sh", "-c"]
              args:
                - |
                  set -e
                  FILE=/backup/bookstore-$(date +%Y%m%d-%H%M).sql.gz
                  pg_dump -h postgres -U bookstore bookstore | gzip > "$FILE"
                  ls -lh /backup
                  find /backup -name '*.sql.gz' -mtime +7 -delete
              env:
                - name: PGPASSWORD
                  valueFrom:
                    secretKeyRef: { name: bookstore-db, key: password }
              volumeMounts:
                - name: backup
                  mountPath: /backup
          volumes:
            - name: backup
              persistentVolumeClaim:
                claimName: postgres-backup   # PVC tạo riêng (Bài 7)
```

| `concurrencyPolicy` | Hành vi khi tới lịch mà Job trước còn chạy |
|---------------------|--------------------------------------------|
| `Allow` (mặc định) | Chạy song song — nguy hiểm với backup/billing |
| `Forbid` | Bỏ qua lần mới |
| `Replace` | Hủy Job cũ, chạy Job mới |

Ghi chú quan trọng:
- CronJob đảm bảo "**khoảng** một lần" mỗi lịch: hiếm khi có thể tạo 2 Job hoặc 0 Job → tác vụ phải **idempotent**.
- Không dùng `CRON_TZ=` hay `TZ=` trong `schedule` (không được hỗ trợ chính thức); dùng `timeZone`.
- `suspend: true` để tạm dừng lịch (ví dụ trong lúc bảo trì).

Chạy thử ngay không cần chờ lịch:

```bash
kubectl create job backup-manual-1 --from=cronjob/postgres-backup -n bookstore
kubectl logs -n bookstore job/backup-manual-1 -f
```

### DaemonSet: agent chạy trên mọi node

**DaemonSet** đảm bảo mỗi node (hoặc mỗi node khớp `nodeSelector`/affinity) có **đúng một** pod. Node mới vào cluster tự có pod; node rời đi thì pod bị dọn. Dùng cho: log collector (Fluent Bit, Grafana Alloy), node exporter, CNI (Calico, Cilium), CSI node plugin, kube-proxy.

```yaml
# daemonset-node-agent.yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-log-agent
  namespace: kube-system
  labels:
    app.kubernetes.io/name: node-log-agent
spec:
  selector:
    matchLabels:
      app.kubernetes.io/name: node-log-agent
  updateStrategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 1            # cập nhật từng node một
  template:
    metadata:
      labels:
        app.kubernetes.io/name: node-log-agent
    spec:
      tolerations:
        - key: node-role.kubernetes.io/control-plane
          operator: Exists
          effect: NoSchedule       # chạy cả trên control-plane
      priorityClassName: system-node-critical   # tránh bị evict trước app
      containers:
        - name: agent
          image: busybox:1.36
          command: ["sh", "-c"]
          args:
            - |
              while true; do
                echo "$(date) node=$NODE_NAME pods-log-dirs=$(ls /var/log/pods | wc -l)"
                sleep 30
              done
          env:
            - name: NODE_NAME
              valueFrom:
                fieldRef: { fieldPath: spec.nodeName }   # Downward API
          resources:
            requests: { cpu: 10m, memory: 16Mi }
            limits:   { memory: 32Mi }
          volumeMounts:
            - name: varlogpods
              mountPath: /var/log/pods
              readOnly: true
      volumes:
        - name: varlogpods
          hostPath:
            path: /var/log/pods
            type: Directory
```

```bash
kubectl get ds node-log-agent -n kube-system
# Output minh họa:
# NAME             DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR   AGE
# node-log-agent   3         3         3       3            3           <none>          30s
kubectl get pod -n kube-system -l app.kubernetes.io/name=node-log-agent -o wide
```

- `updateStrategy`: `RollingUpdate` (mặc định) hoặc `OnDelete` (chỉ cập nhật khi bạn tự xóa pod — dùng cho agent nhạy cảm như CNI).
- DaemonSet pod tự có sẵn một số toleration (ví dụ `node.kubernetes.io/not-ready`, `unreachable`, `disk-pressure`...) để không bị đuổi khi node gặp sự cố.
- `hostPath` + quyền cao là lý do DaemonSet thường đặt ở namespace hệ thống và chịu chính sách bảo mật riêng (Bài 12).
- Giới hạn tập node: `nodeSelector: { kubernetes.io/os: linux }` hoặc label tự đặt như `node-type: gpu`.

### Chọn workload phù hợp: Deployment vs StatefulSet vs DaemonSet vs Job

| Workload | Vòng đời | Danh tính pod | Storage | Ví dụ trong bookstore |
|----------|----------|---------------|---------|------------------------|
| **Deployment** | Chạy mãi, thay thế được | Ngẫu nhiên (`api-7d9f…`) | Dùng chung hoặc không có | `bookstore-api`, frontend |
| **StatefulSet** | Chạy mãi, thứ tự | Ổn định (`postgres-0`) + DNS riêng | PVC riêng mỗi pod (`volumeClaimTemplates`) | Postgres, Redis (lab) |
| **DaemonSet** | Chạy mãi, 1 pod/node | Gắn với node | Thường `hostPath` | log agent, node-exporter |
| **Job** | Chạy tới khi xong | Không quan trọng | Tạm thời | Flyway migrate, import CSV |
| **CronJob** | Job theo lịch | — | — | backup đêm, báo cáo tuần |

```
Process có kết thúc?
 ├─ Có ──► chạy theo lịch? ── Có ──► CronJob
 │                          └ Không ─► Job
 └─ Không ─► cần 1 pod trên mỗi node? ── Có ──► DaemonSet
                                       └ Không ─► cần danh tính/storage riêng ổn định?
                                                    ├ Có ──► StatefulSet
                                                    └ Không ─► Deployment
```

> **Migration chạy ở đâu?** Ba lựa chọn: (1) Spring Boot tự chạy Flyway khi khởi động — đơn giản nhưng nhiều replica khởi động cùng lúc phải dựa vào lock của Flyway, và migration lâu làm startupProbe fail; (2) **init container** — chạy lại mỗi lần pod khởi động; (3) **Job** riêng chạy trước khi deploy (Helm hook `pre-upgrade` ở Bài 11, Argo CD `PreSync` hook ở Bài 14) — tách bạch và dễ quan sát nhất.

## 🧪 Thực hành (Lab)

**Mục tiêu:** chạy Job migration, CronJob backup (chạy thủ công), Indexed Job song song, và DaemonSet trên kind 3 node.

**Bước 1 — ConfigMap chứa script SQL**

```bash
mkdir -p sql
cat > sql/V1__init.sql <<'EOF'
CREATE TABLE IF NOT EXISTS book (id BIGSERIAL PRIMARY KEY, title TEXT NOT NULL);
EOF
cat > sql/V2__add_isbn.sql <<'EOF'
ALTER TABLE book ADD COLUMN IF NOT EXISTS isbn VARCHAR(20);
EOF
kubectl create configmap bookstore-migrations -n bookstore --from-file=sql/
```

> Nếu `bookstore-api` đã tự chạy Flyway với cùng database, Flyway sẽ báo lệch checksum/phiên bản. Trong lab, có thể dùng database riêng (`FLYWAY_URL=.../bookstore_lab`) hoặc tắt `spring.flyway.enabled`.

**Bước 2 — Chạy Job migration**

```bash
kubectl apply -f job-migrate.yaml
kubectl get job,pod -n bookstore -l app.kubernetes.io/name=bookstore-migrate
kubectl wait --for=condition=complete job/bookstore-migrate-1-1-0 -n bookstore --timeout=120s
kubectl logs -n bookstore job/bookstore-migrate-1-1-0
```

Kết quả mong đợi (minh họa): log có `Successfully applied 2 migrations to schema "public"`; `COMPLETIONS 1/1`.

**Bước 3 — Quan sát backoffLimit**

Sửa `FLYWAY_PASSWORD` thành giá trị sai (dùng `value: wrong`), đổi tên Job thành `bookstore-migrate-bad`, apply lại.

```bash
kubectl get pod -n bookstore -l app.kubernetes.io/name=bookstore-migrate -w
kubectl describe job bookstore-migrate-bad -n bookstore | tail -5
```

Kết quả mong đợi: lần lượt xuất hiện 4 pod `Error` (1 lần đầu + 3 retry), khoảng cách tăng dần; event cuối `BackoffLimitExceeded`. Xóa Job: `kubectl delete job bookstore-migrate-bad -n bookstore`.

> Job spec (phần `template`) là **bất biến** — muốn chạy lại với cấu hình mới phải xóa Job cũ hoặc đổi tên. Đó là lý do đặt tên Job kèm version (`...-1-1-0`).

**Bước 4 — CronJob backup**

```bash
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: postgres-backup
  namespace: bookstore
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 1Gi
EOF
kubectl apply -f cronjob-backup.yaml
kubectl get cronjob -n bookstore
# Output minh họa:
# NAME              SCHEDULE    TIMEZONE           SUSPEND   ACTIVE   LAST SCHEDULE   AGE
# postgres-backup   0 2 * * *   Asia/Ho_Chi_Minh   False     0        <none>          5s

kubectl create job backup-manual-1 --from=cronjob/postgres-backup -n bookstore
kubectl logs -n bookstore job/backup-manual-1 -f
```

Kết quả mong đợi: log liệt kê file `bookstore-YYYYMMDD-HHMM.sql.gz` trong `/backup`.

Thử lịch mỗi phút để quan sát history limit: `kubectl patch cronjob postgres-backup -n bookstore -p '{"spec":{"schedule":"*/1 * * * *"}}'`, chờ 5 phút, `kubectl get job -n bookstore` — chỉ còn tối đa 3 Job thành công. Trả lại lịch cũ sau đó.

**Bước 5 — Indexed Job**

Lưu manifest `thumbnail-rebuild` ở trên thành `job-indexed.yaml`:

```bash
kubectl apply -f job-indexed.yaml
kubectl get pod -n bookstore -l job-name=thumbnail-rebuild -w
for i in 0 1 2 3 4; do
  kubectl logs -n bookstore -l batch.kubernetes.io/job-completion-index=$i,job-name=thumbnail-rebuild
done
```

Kết quả mong đợi: tối đa 2 pod chạy cùng lúc; mỗi pod in `processing shard N` với N từ 0 tới 4.

**Bước 6 — DaemonSet**

```bash
kubectl apply -f daemonset-node-agent.yaml
kubectl get pod -n kube-system -l app.kubernetes.io/name=node-log-agent -o wide
kubectl logs -n kube-system -l app.kubernetes.io/name=node-log-agent --prefix
```

Kết quả mong đợi: 3 pod, mỗi pod một node (kể cả control-plane). Thử bỏ khối `tolerations`, apply lại → `DESIRED` còn 2 (control-plane bị loại do taint). Thử cập nhật image tag (`busybox:1.37`) và quan sát rolling update từng node một: `kubectl rollout status ds/node-log-agent -n kube-system`.

**Bước 7 — Dọn dẹp**

```bash
kubectl delete ds node-log-agent -n kube-system
kubectl delete job thumbnail-rebuild -n bookstore
kubectl patch cronjob postgres-backup -n bookstore -p '{"spec":{"suspend":true}}'
```

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Nguyên nhân | Cách xử lý |
|-----|-------------|-----------|
| `spec.template.spec.restartPolicy: Unsupported value: "Always"` | Job không cho `Always` | Dùng `Never` hoặc `OnFailure` |
| `field is immutable` khi apply lại Job | Template Job bất biến | Xóa Job cũ hoặc đổi tên theo version |
| Hàng trăm pod Completed tồn đọng | Không có `ttlSecondsAfterFinished`/history limit | Đặt TTL, history limit |
| Job retry mãi không dừng | `activeDeadlineSeconds` không đặt, `backoffLimit` lớn | Đặt cả hai; dùng `podFailurePolicy` cho lỗi không thể retry |
| Backup chạy chồng nhau | `concurrencyPolicy: Allow` mặc định | `Forbid` |
| CronJob chạy sai giờ | Múi giờ mặc định của controller (thường UTC) | Đặt `timeZone` |
| CronJob không chạy sau khi controller down lâu | Lỡ quá nhiều lịch / vượt `startingDeadlineSeconds` | Đặt `startingDeadlineSeconds` hợp lý, giám sát `lastSuccessfulTime` |
| DaemonSet thiếu pod trên control-plane hoặc node có taint | Thiếu toleration | Thêm toleration phù hợp |
| Sidecar làm Job không bao giờ Complete | Container phụ chạy mãi | Dùng native sidecar (init container `restartPolicy: Always`, GA 1.33) |

**Best practices:**
- Tác vụ Job/CronJob phải **idempotent** (chạy 2 lần không hỏng dữ liệu).
- Luôn đặt resources, `activeDeadlineSeconds`, `ttlSecondsAfterFinished` / history limits.
- Giám sát: alert khi CronJob không thành công trong N giờ (metric `kube_cronjob_status_last_successful_time` từ kube-state-metrics — Bài 13).
- Backup phải **thử restore** định kỳ; backup nằm cùng cluster/PVC với DB chưa phải backup an toàn — đẩy lên object storage.
- DaemonSet: requests nhỏ nhưng có, `priorityClassName` cho agent quan trọng, hạn chế `hostPath`/privileged tối đa.

## 💼 Câu hỏi phỏng vấn

1. Job khác Deployment thế nào?
<details><summary>Đáp án</summary>

Deployment giữ pod chạy liên tục, container thoát thì restart (`restartPolicy: Always`). Job chạy pod tới khi đạt số lần hoàn thành thành công, sau đó dừng; `restartPolicy` chỉ được `Never`/`OnFailure`. Job dành cho tác vụ có điểm kết thúc.
</details>

2. `completions`, `parallelism`, `backoffLimit` nghĩa là gì?
<details><summary>Đáp án</summary>

`completions`: số pod phải kết thúc thành công. `parallelism`: số pod chạy đồng thời tối đa. `backoffLimit`: số lần thất bại cho phép trước khi Job bị đánh dấu Failed (retry với độ trễ tăng dần, tối đa 6 phút).
</details>

3. `restartPolicy: Never` khác `OnFailure` trong Job?
<details><summary>Đáp án</summary>

`Never`: container fail → pod Failed, Job controller tạo pod mới; mỗi lần thử là một pod, dễ xem log. `OnFailure`: kubelet restart container trong cùng pod; ít pod hơn nhưng log lần trước chỉ xem được qua `--previous`. `podFailurePolicy` yêu cầu `Never`.
</details>

4. Các giá trị `concurrencyPolicy` và khi nào dùng?
<details><summary>Đáp án</summary>

`Allow` (mặc định) cho phép chạy song song — chỉ dùng khi tác vụ độc lập. `Forbid` bỏ qua lần mới nếu lần cũ chưa xong — hợp với backup, đồng bộ dữ liệu. `Replace` hủy lần cũ chạy lần mới — hợp khi chỉ quan tâm dữ liệu mới nhất.
</details>

5. Vì sao tác vụ CronJob phải idempotent?
<details><summary>Đáp án</summary>

CronJob controller chỉ đảm bảo tạo Job "khoảng một lần" mỗi lịch; trong một số tình huống (controller restart, đồng hồ lệch) có thể tạo hai Job hoặc bỏ lỡ. Ngoài ra Job retry khi fail giữa chừng. Tác vụ phải chạy lại an toàn.
</details>

6. DaemonSet dùng khi nào? Làm sao để nó chạy trên control-plane?
<details><summary>Đáp án</summary>

Khi cần một pod trên mỗi node: log/metrics agent, CNI, CSI node plugin, kube-proxy. Control-plane thường có taint `node-role.kubernetes.io/control-plane:NoSchedule` nên phải thêm toleration tương ứng.
</details>

7. Migration database nên chạy bằng cơ chế nào trên Kubernetes?
<details><summary>Đáp án</summary>

Có thể để app tự chạy (Flyway/Liquibase với lock), init container, hoặc Job riêng trước khi deploy (Helm hook, Argo CD PreSync). Job riêng tách biệt, dễ giám sát, không làm chậm startup của mọi replica; cần đảm bảo migration tương thích ngược để rolling update an toàn (expand/contract).
</details>

8. Khi nào chọn StatefulSet thay vì Deployment?
<details><summary>Đáp án</summary>

Khi pod cần danh tính ổn định (tên, DNS cố định theo thứ tự), storage riêng gắn với từng pod và thứ tự khởi động/tắt có kiểm soát — ví dụ database, Kafka, ZooKeeper. App stateless dùng Deployment.
</details>

## 🏋️ Bài tập

**Cơ bản**
- Viết CronJob chạy mỗi 15 phút gọi `curl http://bookstore-api/actuator/health` và in kết quả; `concurrencyPolicy: Forbid`, history limit 2.
- Tạo Job `completions: 6, parallelism: 3` in hostname rồi `sleep 10`. Đo tổng thời gian chạy và giải thích.

**Trung bình**
- Viết Job restore: tải file backup mới nhất từ PVC `postgres-backup` và `psql` vào database `bookstore_restore`. Kiểm tra số bản ghi khớp.
- Dùng `podFailurePolicy` để Job dừng ngay khi exit code là 2 (lỗi cấu hình), nhưng retry khi exit code khác.

**Nâng cao**
- Thay `pg_dump` lên PVC bằng đẩy lên object storage (MinIO trong cluster làm S3), giữ 7 bản gần nhất; thêm label/annotation để tra cứu.
- Viết DaemonSet chỉ chạy trên node có label `disk=ssd`, dùng `hostPath` đọc `/proc/loadavg` của node và xuất ra log; thử gắn/gỡ label ở node để thấy pod xuất hiện/biến mất.

## 🔗 Tài liệu tham khảo

- [Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/job/)
- [Handling retriable and non-retriable pod failures with Pod failure policy](https://kubernetes.io/docs/tasks/job/pod-failure-policy/)
- [Indexed Job for Parallel Processing with Static Work Assignment](https://kubernetes.io/docs/tasks/job/indexed-parallel-processing-static/)
- [Automatic Cleanup for Finished Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/ttlafterfinished/)
- [CronJob](https://kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/)
- [DaemonSet](https://kubernetes.io/docs/concepts/workloads/controllers/daemonset/)
- [Perform a Rolling Update on a DaemonSet](https://kubernetes.io/docs/tasks/manage-daemon/update-daemon-set/)
- [Workload Management](https://kubernetes.io/docs/concepts/workloads/controllers/)
