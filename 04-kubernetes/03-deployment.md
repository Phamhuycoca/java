# Bài 3: Deployment & Rolling Update ⭐

> Giai đoạn 4: Kubernetes · Cấp độ: 🟢 Cơ bản · [← Bài trước](02-pod.md) · [Roadmap](ROADMAP.md) · [Bài sau →](04-service-dns.md)

> **Bối cảnh:** ở bài 2, Pod `bookstore-api` chết là mất. Ở [Docker bài 14](../03-docker/14-orchestration.md) bạn đã chạy `kubectl set image` và `rollout undo` trên một Deployment có sẵn. Bài này mổ xẻ những gì xảy ra bên dưới: ReplicaSet, cách `maxSurge`/`maxUnavailable` quyết định từng bước rollout, khi nào rollout bị kẹt, và cách triển khai Blue/Green, Canary chỉ bằng object gốc của Kubernetes.

## 🎯 Mục tiêu

- Giải thích quan hệ **Deployment → ReplicaSet → Pod** và vai trò của `pod-template-hash`.
- Viết Deployment đầy đủ cho `bookstore-api` với label chuẩn `app.kubernetes.io/*`.
- Tính toán chính xác diễn biến rolling update với `maxSurge`, `maxUnavailable`, `minReadySeconds`, `progressDeadlineSeconds`.
- Rollback bằng `rollout history`/`rollout undo`, ghi `change-cause`; dùng `pause`/`resume`/`restart`.
- Phân biệt Recreate, Rolling, Blue/Green, Canary; scale thủ công đúng cách.

## 🧰 Chuẩn bị

- Cluster `kind-bookstore`, namespace `bookstore` ([Bài 1](01-architecture-kubectl.md)).
- Image `ghcr.io/<user>/bookstore-api:1.0.0` đã `kind load` ([Bài 2](02-pod.md)). Tạo thêm tag `1.1.0` (cùng nội dung cũng được — chỉ cần chuỗi image khác để kích hoạt rollout):

```bash
docker tag ghcr.io/<user>/bookstore-api:1.0.0 ghcr.io/<user>/bookstore-api:1.1.0
kind load docker-image ghcr.io/<user>/bookstore-api:1.1.0 --name bookstore
```

- Dọn Pod từ bài 2: `kubectl delete pod --all` (Service `postgres` có thể giữ hoặc xóa — Lab sẽ tạo lại).

## 📚 Lý thuyết

### ReplicaSet và Deployment

**ReplicaSet (RS)** đảm bảo luôn có đúng N Pod khớp `selector`. Nó tạo Pod từ `template` khi thiếu, xóa khi thừa. Nhưng RS **không biết cập nhật**: đổi image trong template của RS không ảnh hưởng Pod đang chạy.

**Deployment** quản lý **nhiều** ReplicaSet để có cập nhật có kiểm soát:

```
Deployment bookstore-api (replicas: 3, image 1.1.0)
   │
   ├── ReplicaSet bookstore-api-6c8f9d7b5c  (hash của template image 1.0.0)  replicas: 0  ← giữ để rollback
   └── ReplicaSet bookstore-api-79d4b8f6d9  (hash của template image 1.1.0)  replicas: 3
            ├── Pod bookstore-api-79d4b8f6d9-2xkpl
            ├── Pod bookstore-api-79d4b8f6d9-8zq4m
            └── Pod bookstore-api-79d4b8f6d9-tw9rn
```

- Mỗi lần **pod template** (`spec.template`) thay đổi → Deployment tạo RS mới. Tên RS = tên Deployment + **`pod-template-hash`**; label này cũng được gắn vào Pod để các RS không "giành" Pod của nhau.
- Đổi `replicas` **không** tạo RS mới (template không đổi) → không phải rollout.
- RS cũ được giữ với `replicas: 0`, tối đa `revisionHistoryLimit` (mặc định 10) để rollback.
- Không tự tạo/sửa ReplicaSet bằng tay — luôn làm việc với Deployment.

`k8s/api-deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: bookstore-api
  namespace: bookstore
  labels:
    app.kubernetes.io/name: bookstore-api
    app.kubernetes.io/instance: bookstore-api
    app.kubernetes.io/version: "1.0.0"
    app.kubernetes.io/component: backend
    app.kubernetes.io/part-of: bookstore
    app.kubernetes.io/managed-by: kubectl
  annotations:
    kubernetes.io/change-cause: "v1.0.0 - initial release"
spec:
  replicas: 3
  revisionHistoryLimit: 5
  progressDeadlineSeconds: 300       # quá 5 phút không tiến triển → Progressing=False
  minReadySeconds: 10                # Pod phải Ready liên tục 10s mới tính "available"
  selector:
    matchLabels:                     # BẤT BIẾN sau khi tạo – chỉ chọn label ổn định
      app.kubernetes.io/name: bookstore-api
      app.kubernetes.io/instance: bookstore-api
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1                    # tối đa replicas+1 Pod cùng lúc
      maxUnavailable: 0              # không bao giờ dưới 3 Pod available
  template:
    metadata:
      labels:                        # PHẢI chứa mọi label trong selector
        app.kubernetes.io/name: bookstore-api
        app.kubernetes.io/instance: bookstore-api
        app.kubernetes.io/version: "1.0.0"
        app.kubernetes.io/component: backend
        app.kubernetes.io/part-of: bookstore
    spec:
      terminationGracePeriodSeconds: 45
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
              value: S3cret!          # bài 5 chuyển sang Secret
            - name: SPRING_DATA_REDIS_HOST
              value: redis
          readinessProbe:             # bắt buộc để rolling update an toàn (bài 9 chi tiết)
            httpGet:
              path: /actuator/health/readiness
              port: http
            periodSeconds: 5
            failureThreshold: 3
          resources:
            requests:
              cpu: 250m
              memory: 512Mi
            limits:
              memory: 512Mi
```

> **Lưu ý về label `version` trong template:** đổi `app.kubernetes.io/version` cũng là đổi template → tạo RS mới (đúng ý khi đổi version). Nhưng **không** đưa nó vào `selector`: selector của Deployment là bất biến, đổi selector phải xóa và tạo lại Deployment.

`kubectl get deploy,rs,pod` minh họa:

```
NAME                            READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/bookstore-api   3/3     3            3           2m

NAME                                       DESIRED   CURRENT   READY   AGE
replicaset.apps/bookstore-api-6c8f9d7b5c   3         3         3       2m

NAME                                 READY   STATUS    RESTARTS   AGE
pod/bookstore-api-6c8f9d7b5c-2xkpl   1/1     Running   0          2m
pod/bookstore-api-6c8f9d7b5c-8zq4m   1/1     Running   0          2m
pod/bookstore-api-6c8f9d7b5c-tw9rn   1/1     Running   0          2m
```

Cột của Deployment: `READY` = Pod ready/desired; `UP-TO-DATE` = Pod đã theo template mới nhất; `AVAILABLE` = Pod ready đủ `minReadySeconds`.

### Rolling update: maxSurge, maxUnavailable

Khi template đổi, Deployment tăng dần RS mới và giảm RS cũ, bị chặn bởi hai giới hạn:

| Tham số | Ý nghĩa | Mặc định | Làm tròn khi dùng % |
|--------|---------|----------|---------------------|
| `maxSurge` | Số Pod **vượt** `replicas` được phép tồn tại trong lúc update | 25% | Làm tròn **lên** |
| `maxUnavailable` | Số Pod được phép **không available** so với `replicas` | 25% | Làm tròn **xuống** |

Hai giá trị không được cùng bằng 0. Ví dụ `replicas: 4`, mặc định 25%/25% → surge = 1, unavailable = 1 → tối đa 5 Pod, tối thiểu 3 Pod available.

Diễn biến với `replicas: 3, maxSurge: 1, maxUnavailable: 0` (cấu hình trong bài):

```
Bước   RS cũ (1.0.0)   RS mới (1.1.0)   Tổng   Available   Ghi chú
 0        3 ✔             0               3        3
 1        3 ✔             1 ⏳             4        3        surge +1, chờ Pod mới Ready + minReadySeconds
 2        2 ✔             1 ✔             3        3        mới available → giảm cũ 1
 3        2 ✔             2 ⏳             4        3
 4        1 ✔             2 ✔             3        3
 5        1 ✔             3 ⏳             4        3
 6        0               3 ✔             3        3        hoàn tất
```

So sánh cấu hình:

| Cấu hình | Ưu | Nhược | Dùng khi |
|---------|-----|------|----------|
| `maxSurge: 1, maxUnavailable: 0` | Không giảm capacity | Chậm, cần dư tài nguyên cho 1 Pod | Service chịu tải thật (khuyến nghị cho bookstore-api) |
| `maxSurge: 0, maxUnavailable: 1` | Không cần tài nguyên dư | Capacity giảm trong lúc update | Cluster chật, tải thấp |
| `maxSurge: 100%, maxUnavailable: 0` | Nhanh, gần giống blue/green trong một Deployment | Cần gấp đôi tài nguyên tạm thời | App khởi động chậm (JVM), cần rollout nhanh |
| 25%/25% (mặc định) | Cân bằng | Có thể mất 25% capacity | Mặc định hợp lý cho đa số |

**Rollout an toàn phụ thuộc readiness probe.** Không có readiness, Pod được coi là Ready ngay khi container start — với Spring Boot (khởi động 10–30s) traffic sẽ vào Pod chưa sẵn sàng, gây lỗi 5xx; và rollout tiếp tục xóa Pod cũ dù Pod mới đang crash chậm.

**Rollout bị kẹt:** nếu Pod mới không bao giờ Ready (image sai, crash), rollout dừng ở bước 1 — Pod cũ vẫn phục vụ (nhờ `maxUnavailable: 0`). Sau `progressDeadlineSeconds`, condition `Progressing` thành `False` với reason `ProgressDeadlineExceeded`, `kubectl rollout status` thoát mã lỗi. **Kubernetes không tự rollback** — bạn (hoặc CI/Argo Rollouts) phải `rollout undo`.

```bash
kubectl rollout status deploy/bookstore-api --timeout=120s
kubectl get deploy bookstore-api -o jsonpath='{.status.conditions[?(@.type=="Progressing")].reason}'; echo
```

Những gì kích hoạt rollout: đổi image, env, resources, probe, label/annotation **trong template**, volume… Những gì **không**: `replicas`, label/annotation của chính Deployment, `strategy`.

### Rollback: rollout history, rollout undo

```bash
kubectl rollout history deploy/bookstore-api
```

Output minh họa:

```
deployment.apps/bookstore-api
REVISION  CHANGE-CAUSE
1         v1.0.0 - initial release
2         v1.1.0 - add book search
3         v1.2.0-broken - test bad image
```

`CHANGE-CAUSE` lấy từ annotation `kubernetes.io/change-cause` của Deployment tại thời điểm tạo revision. Flag `--record` đã **deprecated** — hãy đặt annotation trong manifest hoặc:

```bash
kubectl annotate deploy/bookstore-api kubernetes.io/change-cause="v1.1.0 - add book search" --overwrite
```

Các lệnh rollout:

| Lệnh | Tác dụng |
|------|----------|
| `kubectl rollout history deploy/x --revision=2` | Xem template của revision 2 |
| `kubectl rollout undo deploy/x` | Quay về revision ngay trước |
| `kubectl rollout undo deploy/x --to-revision=1` | Quay về revision cụ thể |
| `kubectl rollout pause deploy/x` | Tạm dừng: các thay đổi template tích lũy, chưa rollout |
| `kubectl rollout resume deploy/x` | Tiếp tục, gộp mọi thay đổi thành một rollout |
| `kubectl rollout restart deploy/x` | Rollout lại Pod với cùng image (thêm annotation `kubectl.kubernetes.io/restartedAt` vào template) |
| `kubectl rollout status deploy/x` | Chờ và báo tiến độ |

Cơ chế undo: Deployment **sao chép template của RS cũ** thành template hiện tại và tăng số revision (revision 1 trở thành revision 4). Undo **không** đổi file YAML trong Git — nếu sau đó CI `kubectl apply` file cũ, bản lỗi quay lại. Với GitOps, rollback nên bằng `git revert`.

> Rollback chỉ đổi **Pod template**. Nó không rollback migration DB, ConfigMap/Secret bị sửa tại chỗ, hay dữ liệu đã ghi. Thiết kế migration tương thích ngược (expand/contract).

### Chiến lược Recreate, Blue/Green, Canary (khái niệm)

| Chiến lược | Cách làm | Downtime | Tài nguyên | Rollback | Có sẵn trong Deployment? |
|-----------|----------|----------|-----------|----------|--------------------------|
| **Recreate** | Xóa hết Pod cũ, rồi tạo Pod mới | Có | 1x | Chậm | Có: `strategy.type: Recreate` |
| **Rolling update** | Thay dần từng phần | Không | 1x + surge | `rollout undo` | Có (mặc định) |
| **Blue/Green** | Chạy song song bản mới đầy đủ, chuyển toàn bộ traffic một lần | Không | 2x | Tức thì (đổi selector lại) | Không — dùng 2 Deployment + Service |
| **Canary** | Đưa một phần nhỏ traffic sang bản mới, tăng dần | Không | 1x + canary | Xóa canary | Không — 2 Deployment, hoặc Gateway API/Argo Rollouts |

**Recreate** dùng khi hai phiên bản **không thể** cùng chạy (ví dụ cùng giữ một volume RWO, schema DB không tương thích):

```yaml
spec:
  strategy:
    type: Recreate
```

**Blue/Green bằng Service selector:**

```
                    Service bookstore-api
           selector: name=bookstore-api, track=blue  ──► đổi thành track=green
                 │                                         │
   Deployment bookstore-api-blue (1.0.0)      Deployment bookstore-api-green (1.1.0)
   pods: track=blue                           pods: track=green
```

```bash
kubectl patch service bookstore-api \
  -p '{"spec":{"selector":{"app.kubernetes.io/name":"bookstore-api","track":"green"}}}'
```

**Canary bằng tỉ lệ replica:** hai Deployment có chung label mà Service chọn (`app.kubernetes.io/name: bookstore-api`), khác label `track`. Service cân bằng theo số Pod: 9 Pod stable + 1 Pod canary ≈ 10% traffic. Hạn chế: tỉ lệ thô, phụ thuộc số Pod. Chia traffic chính xác theo phần trăm cần Gateway API (`backendRefs.weight`, bài 8), service mesh hoặc Argo Rollouts (bài 14).

### Scale thủ công

```bash
kubectl scale deploy/bookstore-api --replicas=5
kubectl scale deploy/bookstore-api --replicas=3 --current-replicas=5   # chỉ scale nếu đang là 5
kubectl get deploy bookstore-api -w
```

Khi scale **xuống**, ReplicaSet ưu tiên xóa Pod: chưa được gán node → Pending/NotReady → mới tạo gần đây hơn… (thứ tự có thể điều chỉnh bằng annotation `controller.kubernetes.io/pod-deletion-cost`).

Lưu ý quan trọng:
- **`kubectl scale` và `kubectl apply` xung đột:** nếu file YAML có `replicas: 3` mà bạn scale tay lên 5, lần `apply` sau đưa về 3.
- **Khi dùng HPA (bài 9)**, bỏ `spec.replicas` khỏi manifest (để HPA quản lý), nếu không mỗi lần apply sẽ "giật" số Pod.
- `kubectl scale --replicas=0` là cách tạm tắt app mà giữ nguyên cấu hình.
- Scale đổi `replicas` của RS hiện tại, không tạo revision mới.

## 🧪 Thực hành (Lab)

**Mục tiêu:** deploy Postgres, Redis (tạm) và bookstore-api bằng Deployment; thực hiện rolling update, quan sát ReplicaSet, gây lỗi rollout, rollback; thử Recreate và canary.

**Bước 1 — Dependency tạm thời** `k8s/deps-dev.yaml` (không bền vững, bài 7 thay bằng StatefulSet):

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres
  namespace: bookstore
  labels: { app.kubernetes.io/name: postgres, app.kubernetes.io/part-of: bookstore }
spec:
  replicas: 1
  strategy: { type: Recreate }
  selector:
    matchLabels: { app.kubernetes.io/name: postgres }
  template:
    metadata:
      labels: { app.kubernetes.io/name: postgres, app.kubernetes.io/part-of: bookstore }
    spec:
      containers:
        - name: postgres
          image: postgres:16-alpine
          env:
            - { name: POSTGRES_DB, value: bookstore }
            - { name: POSTGRES_USER, value: bookstore }
            - { name: POSTGRES_PASSWORD, value: "S3cret!" }
          ports: [{ name: postgres, containerPort: 5432 }]
---
apiVersion: v1
kind: Service
metadata: { name: postgres, namespace: bookstore }
spec:
  selector: { app.kubernetes.io/name: postgres }
  ports: [{ name: postgres, port: 5432, targetPort: postgres }]
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: redis
  namespace: bookstore
  labels: { app.kubernetes.io/name: redis, app.kubernetes.io/part-of: bookstore }
spec:
  replicas: 1
  selector:
    matchLabels: { app.kubernetes.io/name: redis }
  template:
    metadata:
      labels: { app.kubernetes.io/name: redis, app.kubernetes.io/part-of: bookstore }
    spec:
      containers:
        - name: redis
          image: redis:7-alpine
          ports: [{ name: redis, containerPort: 6379 }]
---
apiVersion: v1
kind: Service
metadata: { name: redis, namespace: bookstore }
spec:
  selector: { app.kubernetes.io/name: redis }
  ports: [{ name: redis, port: 6379, targetPort: redis }]
```

```bash
kubectl delete pod postgres --ignore-not-found; kubectl delete svc postgres --ignore-not-found
kubectl apply -f k8s/deps-dev.yaml
kubectl rollout status deploy/postgres && kubectl rollout status deploy/redis
```

**Bước 2 — Deploy bookstore-api:**

```bash
kubectl apply -f k8s/api-deployment.yaml
kubectl rollout status deploy/bookstore-api
kubectl get deploy,rs,pod -l app.kubernetes.io/name=bookstore-api -o wide
```

Kết quả: `deployment "bookstore-api" successfully rolled out`; 1 RS, 3 Pod rải trên `bookstore-worker` và `bookstore-worker2`.

**Bước 3 — Rolling update có quan sát:** mở terminal 2:

```bash
kubectl get rs -l app.kubernetes.io/name=bookstore-api -w
```

Terminal 1 — sửa manifest (khai báo, không dùng `set image`): đổi `image` thành `...:1.1.0`, label `app.kubernetes.io/version` (ở **cả** metadata và template) thành `"1.1.0"`, annotation `change-cause` thành `"v1.1.0 - add book search"`. Rồi:

```bash
kubectl diff -f k8s/api-deployment.yaml
kubectl apply -f k8s/api-deployment.yaml
kubectl rollout status deploy/bookstore-api
```

Kết quả ở terminal 2 (minh họa): RS mới xuất hiện `DESIRED 1`, rồi RS cũ giảm `3→2`, RS mới tăng `1→2`… cuối cùng RS cũ `0`, RS mới `3`. Tổng số Pod không bao giờ vượt 4, Pod available không bao giờ dưới 3.

```bash
kubectl rollout history deploy/bookstore-api
```

Kết quả: 2 revision với `CHANGE-CAUSE` tương ứng.

**Bước 4 — Rollout lỗi:**

```bash
kubectl set image deploy/bookstore-api api=ghcr.io/<user>/bookstore-api:9.9.9
kubectl annotate deploy/bookstore-api kubernetes.io/change-cause="v9.9.9 - bad image" --overwrite
kubectl rollout status deploy/bookstore-api --timeout=60s; echo "exit=$?"
kubectl get pods -l app.kubernetes.io/name=bookstore-api
```

Kết quả: `error: timed out waiting for the condition`, `exit=1`; 3 Pod cũ `Running`, 1 Pod mới `ErrImagePull`/`ImagePullBackOff`. Ứng dụng không gián đoạn. Đợi quá `progressDeadlineSeconds` (300s) rồi kiểm tra:

```bash
kubectl describe deploy bookstore-api | grep -A4 Conditions
```

Kết quả (minh họa): `Progressing  False  ProgressDeadlineExceeded`.

**Bước 5 — Rollback:**

```bash
kubectl rollout undo deploy/bookstore-api
kubectl rollout status deploy/bookstore-api
kubectl rollout history deploy/bookstore-api
kubectl get deploy bookstore-api -o jsonpath='{.spec.template.spec.containers[0].image}'; echo
```

Kết quả: image trở về `...:1.1.0`; revision 2 biến mất khỏi danh sách và xuất hiện thành revision 4. **Lưu ý:** file `k8s/api-deployment.yaml` vẫn là 1.1.0 nên trùng khớp; nếu file khác cluster, hãy cập nhật file.

**Bước 6 — Pause/resume gộp thay đổi:**

```bash
kubectl rollout pause deploy/bookstore-api
kubectl set env deploy/bookstore-api LOGGING_LEVEL_ROOT=INFO
kubectl set resources deploy/bookstore-api -c api --requests=cpu=200m
kubectl get rs -l app.kubernetes.io/name=bookstore-api     # chưa có RS mới
kubectl rollout resume deploy/bookstore-api
kubectl rollout status deploy/bookstore-api
```

Kết quả: chỉ **một** RS mới được tạo sau `resume`, chứa cả hai thay đổi. (Sau bước này cluster lệch khỏi file YAML — chạy lại `kubectl apply -f k8s/api-deployment.yaml` để đồng bộ.)

**Bước 7 — Scale và xung đột với apply:**

```bash
kubectl scale deploy/bookstore-api --replicas=5
kubectl get deploy bookstore-api        # READY 5/5
kubectl apply -f k8s/api-deployment.yaml
kubectl get deploy bookstore-api        # quay về 3
```

**Bước 8 — Canary thô bằng 2 Deployment:** tạo `k8s/api-canary.yaml` là bản sao Deployment với `name: bookstore-api-canary`, `replicas: 1`, image `1.1.0`, và đổi label `app.kubernetes.io/instance` thành `bookstore-api-canary` ở **cả** `selector.matchLabels` và template — selector của hai Deployment khi đó **không chồng nhau**. Một Service chỉ chọn `app.kubernetes.io/name: bookstore-api` (không chọn `instance`) sẽ gom cả 4 Pod và chia ~25% traffic cho canary (bài 4 tạo Service; bài 8 làm canary chính xác theo phần trăm bằng Gateway API). Xóa canary sau khi thử: `kubectl delete -f k8s/api-canary.yaml`.

> Hai Deployment có selector **chồng nhau** (selector của Deployment chính cũng khớp Pod canary) là anti-pattern: các controller "tranh giành" Pod và rollout/scale trở nên khó đoán. Hãy thiết kế label sao cho mỗi Deployment có selector riêng biệt, còn Service chọn theo label chung.

## ⚠️ Lỗi thường gặp & Best practices

- **`selector` does not match template labels** → apply bị từ chối. Template phải chứa mọi label của selector.
- **Đổi selector sau khi tạo** → lỗi `field is immutable`. Phải xóa Deployment (`--cascade=orphan` nếu muốn giữ Pod) rồi tạo lại.
- **Không có readiness probe** → rolling update gây 5xx và không phát hiện Pod hỏng.
- **Dùng tag `latest`** → đổi nội dung image không kích hoạt rollout, rollback vô nghĩa. Dùng tag bất biến (SemVer, git SHA) hoặc digest.
- **Tin rằng K8s tự rollback** → không; rollout chỉ dừng lại. Kiểm tra exit code của `rollout status` trong CI và `rollout undo` khi lỗi.
- **`kubectl set image`/`edit` trên môi trường chung** → drift với Git. Chỉ dùng khi lab/khẩn cấp, sau đó cập nhật file.
- **`maxUnavailable` cao + ít replica** → mất phần lớn capacity khi deploy.
- Best practice: `maxSurge: 1`/`maxUnavailable: 0` (hoặc 25%/0) cho API; `minReadySeconds` vài giây để lọc Pod crash sớm; `progressDeadlineSeconds` hợp lý để CI phát hiện kẹt nhanh.
- Best practice: ít nhất 2–3 replica cho service quan trọng, kèm PodDisruptionBudget và topology spread (bài 9, 15).

## 💼 Câu hỏi phỏng vấn

1. Deployment, ReplicaSet và Pod quan hệ thế nào?
<details><summary>Đáp án</summary>

Deployment quản lý các ReplicaSet; mỗi phiên bản pod template ứng với một RS (phân biệt bằng `pod-template-hash`). RS đảm bảo đúng số Pod khớp selector. Khi template đổi, Deployment tạo RS mới và điều chỉnh replica của RS mới/cũ theo chiến lược. RS cũ giữ ở 0 replica để rollback.
</details>

2. Với `replicas: 10`, `maxSurge: 25%`, `maxUnavailable: 25%`, trong lúc rollout có tối đa/tối thiểu bao nhiêu Pod?
<details><summary>Đáp án</summary>

maxSurge = ceil(2.5) = 3 → tối đa 13 Pod. maxUnavailable = floor(2.5) = 2 → tối thiểu 8 Pod available.
</details>

3. Thay đổi nào tạo revision mới, thay đổi nào không?
<details><summary>Đáp án</summary>

Mọi thay đổi trong `spec.template` (image, env, resources, probe, label/annotation của template, volume) tạo RS/revision mới. Thay đổi `replicas`, `strategy`, label/annotation của chính Deployment không tạo revision.
</details>

4. Rollout bị kẹt vì image sai, chuyện gì xảy ra với traffic? K8s có tự rollback không?
<details><summary>Đáp án</summary>

Pod mới không Ready nên không nhận traffic; Pod cũ vẫn phục vụ (đặc biệt khi `maxUnavailable: 0`). Rollout dừng; sau `progressDeadlineSeconds` condition Progressing = False (ProgressDeadlineExceeded). Kubernetes không tự rollback; cần `kubectl rollout undo` hoặc công cụ như Argo Rollouts/Helm `--atomic`.
</details>

5. `kubectl rollout undo` hoạt động thế nào? Hạn chế của nó?
<details><summary>Đáp án</summary>

Sao chép pod template của RS ở revision trước (hoặc `--to-revision`) vào Deployment, tạo revision mới và rollout bình thường. Hạn chế: chỉ rollback pod template, không rollback ConfigMap/Secret sửa tại chỗ, migration DB, dữ liệu; tạo drift với Git; giới hạn bởi `revisionHistoryLimit`.
</details>

6. Khi nào dùng Recreate thay vì RollingUpdate?
<details><summary>Đáp án</summary>

Khi hai phiên bản không thể chạy đồng thời: dùng chung volume ReadWriteOnce, thay đổi schema không tương thích ngược, giới hạn license/singleton. Chấp nhận downtime ngắn.
</details>

7. Blue/Green và Canary khác nhau thế nào? Làm được với object gốc của K8s không?
<details><summary>Đáp án</summary>

Blue/Green chạy song song hai bản đầy đủ và chuyển toàn bộ traffic một lần (đổi selector của Service); rollback tức thì nhưng tốn gấp đôi tài nguyên. Canary chuyển dần một phần traffic sang bản mới để đo lỗi trước khi mở rộng. Với object gốc: Blue/Green qua 2 Deployment + đổi selector Service; Canary thô qua tỉ lệ số Pod. Chia traffic chính xác cần Gateway API weight, service mesh hoặc Argo Rollouts/Flagger.
</details>

8. `kubectl rollout restart` dùng để làm gì?
<details><summary>Đáp án</summary>

Tạo rollout mới với cùng image bằng cách thêm annotation `kubectl.kubernetes.io/restartedAt` vào template — Pod được thay lần lượt theo strategy, không downtime. Dùng khi cần nạp lại ConfigMap/Secret qua env, hoặc làm mới kết nối.
</details>

9. Vì sao không nên giữ `replicas` trong manifest khi dùng HPA?
<details><summary>Đáp án</summary>

HPA thay đổi `spec.replicas` theo tải. Nếu manifest có `replicas` cố định, mỗi lần `kubectl apply`/GitOps sync sẽ đặt lại giá trị đó, làm số Pod dao động và có thể cắt capacity giữa lúc cao điểm.
</details>

## 🏋️ Bài tập

**Cơ bản**
- Tạo Deployment `hello` (nginx:1.27-alpine) 4 replica với mặc định 25%/25%. Đổi sang `nginx:1.27.3-alpine` (hoặc tag khác có thật), quan sát số Pod tối đa/tối thiểu bằng `kubectl get pods -w`.
- Ghi `change-cause` cho 3 revision và rollback về revision đầu bằng `--to-revision`.

**Trung bình**
- Thực hiện Blue/Green cho bookstore-api: hai Deployment `bookstore-api-blue` (1.0.0) và `bookstore-api-green` (1.1.0) có label `track`, một Service; chuyển traffic bằng `kubectl patch` và kiểm chứng bằng header/endpoint trả về phiên bản (ví dụ `/actuator/info`).
- Viết script CI nhỏ: `kubectl apply` → `kubectl rollout status --timeout=180s` → nếu lỗi thì `kubectl rollout undo` và thoát mã 1.

**Nâng cao**
- Đo downtime: chạy vòng lặp `curl` qua `port-forward` tới Service (bài 4) trong lúc rollout với (a) không có readiness probe, (b) có readiness probe, (c) có thêm `preStop` sleep 5s. Đếm số request lỗi mỗi trường hợp và giải thích.
- Dùng annotation `controller.kubernetes.io/pod-deletion-cost` để chỉ định Pod nào bị xóa trước khi scale từ 5 xuống 3; chứng minh bằng tên Pod còn lại.

## 🔗 Tài liệu tham khảo

- [Kubernetes – Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Kubernetes – ReplicaSet](https://kubernetes.io/docs/concepts/workloads/controllers/replicaset/)
- [Kubernetes – Performing a Rolling Update (tutorial)](https://kubernetes.io/docs/tutorials/kubernetes-basics/update/update-intro/)
- [Kubernetes – kubectl rollout](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_rollout/)
- [Kubernetes – kubectl scale](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_scale/)
- [Kubernetes – Well-Known Labels, Annotations and Taints](https://kubernetes.io/docs/reference/labels-annotations-taints/)

← Quay lại [Roadmap](ROADMAP.md) · [README](../README.md)
