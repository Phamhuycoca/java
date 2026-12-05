# Bài 5: ConfigMap & Secret

> Giai đoạn 4: Kubernetes · Cấp độ: 🟢 Cơ bản · [← Bài trước](04-service-dns.md) · [Roadmap](ROADMAP.md) · [Bài sau →](06-namespace-label.md)

> **Bối cảnh:** Deployment ở bài 3 đang ghi thẳng `SPRING_DATASOURCE_PASSWORD: S3cret!` vào manifest — ai đọc được repo là có mật khẩu DB. [Docker bài 14](../03-docker/14-orchestration.md) đã giới thiệu ConfigMap `bookstore-config` + Secret `bookstore-db` qua `envFrom`. Bài này đi tiếp: mount file `application.yaml`, các loại Secret, vì sao thay ConfigMap mà app không đổi, và cách giữ Secret an toàn thật sự (encryption at rest, Sealed Secrets, External Secrets).

## 🎯 Mục tiêu

- Tạo ConfigMap bằng YAML và `kubectl create configmap`; đưa vào container qua `env`, `envFrom`, và **mount thành file**.
- Hiểu các loại Secret, chứng minh **base64 không phải mã hóa**, dùng `imagePullSecrets` cho ghcr.io.
- Nắm hành vi khi cập nhật config (env vs volume, `subPath`, `immutable`) và các cách reload app.
- Biết các lớp bảo vệ Secret: RBAC, encryption at rest, Sealed Secrets, External Secrets Operator.
- Cấu hình Spring Boot 3 từ ConfigMap/Secret theo cách idiomatic (relaxed binding, `spring.config.import=configtree:`).

## 🧰 Chuẩn bị

- Cluster `kind-bookstore`, namespace `bookstore` với `postgres`, `redis`, `bookstore-api` từ [Bài 3](03-deployment.md)–[Bài 4](04-service-dns.md).
- Tool `base64` (có sẵn trên Linux/macOS/Git Bash).

## 📚 Lý thuyết

### ConfigMap: env, envFrom, mount file

**ConfigMap** lưu cấu hình **không nhạy cảm** dạng key–value (tối đa 1 MiB/object). Tách cấu hình khỏi image → một image chạy cho mọi môi trường (12-factor).

`k8s/api-config.yaml`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: bookstore-api-config
  namespace: bookstore
  labels:
    app.kubernetes.io/name: bookstore-api
    app.kubernetes.io/part-of: bookstore
data:
  # --- dạng biến môi trường (dùng với envFrom) ---
  SPRING_PROFILES_ACTIVE: "k8s"
  SPRING_DATASOURCE_URL: "jdbc:postgresql://postgres:5432/bookstore"
  SPRING_DATA_REDIS_HOST: "redis"
  JAVA_TOOL_OPTIONS: "-XX:MaxRAMPercentage=70 -XX:+ExitOnOutOfMemoryError"
  # --- dạng file (mount vào /etc/bookstore/application-k8s.yaml) ---
  application-k8s.yaml: |
    bookstore:
      page-size: 20
      featured-categories: [java, kubernetes, devops]
    management:
      endpoint:
        health:
          probes:
            enabled: true
    logging:
      level:
        root: INFO
        com.example.bookstore: DEBUG
```

> Mọi giá trị trong `data` là **chuỗi**: số/boolean phải để trong ngoặc kép (`"20"`, `"true"`), nếu không apply báo lỗi. Dữ liệu nhị phân dùng `binaryData` (base64).

Tạo nhanh bằng lệnh (rồi `--dry-run=client -o yaml` để lưu vào Git):

```bash
kubectl create configmap bookstore-api-config \
  --from-literal=SPRING_PROFILES_ACTIVE=k8s \
  --from-file=application-k8s.yaml=./config/application-k8s.yaml \
  --dry-run=client -o yaml > k8s/api-config.yaml
# --from-env-file=app.env : mỗi dòng KEY=VALUE thành một key
```

Ba cách dùng trong Pod:

```yaml
spec:
  containers:
    - name: api
      image: ghcr.io/<user>/bookstore-api:1.1.0
      # (1) env: từng key, có thể đổi tên biến
      env:
        - name: APP_PROFILE          # tên biến tùy ý, lấy giá trị từ key SPRING_PROFILES_ACTIVE
          valueFrom:
            configMapKeyRef:
              name: bookstore-api-config
              key: SPRING_PROFILES_ACTIVE
              optional: false        # thiếu key → Pod lỗi CreateContainerConfigError
      # (2) envFrom: nạp MỌI key hợp lệ làm biến môi trường
      envFrom:
        - configMapRef:
            name: bookstore-api-config
          # prefix: CFG_           # tùy chọn: thêm tiền tố cho tên biến
      # (3) mount file
      volumeMounts:
        - name: app-config
          mountPath: /etc/bookstore
          readOnly: true
  volumes:
    - name: app-config
      configMap:
        name: bookstore-api-config
        items:                       # chỉ chọn key cần mount (bỏ qua để mount tất cả)
          - key: application-k8s.yaml
            path: application-k8s.yaml
        defaultMode: 0444
```

| Cách | Ưu | Nhược | Cập nhật khi ConfigMap đổi |
|------|----|------|---------------------------|
| `env` + `configMapKeyRef` | Chọn từng key, đổi tên | Dài dòng | **Không** — cần restart Pod |
| `envFrom` | Ngắn gọn | Key không hợp lệ làm tên biến (có dấu `-`, `.`) có thể bị bỏ qua/cảnh báo; khó biết biến đến từ đâu | **Không** |
| Volume (file) | Hợp với file cấu hình lớn, có cấu trúc | App phải đọc file | **Có**, sau một khoảng trễ (trừ khi dùng `subPath`) |

Lưu ý `envFrom` với ConfigMap trên: key `application-k8s.yaml` không phải tên biến hợp lệ nên không được nạp thành env — vô hại, nhưng tốt hơn là tách thành hai ConfigMap (một cho env, một cho file).

### Secret: các loại, base64 không phải mã hóa

**Secret** có cấu trúc giống ConfigMap nhưng dành cho dữ liệu nhạy cảm. Khác biệt thực tế:
- Có thể phân quyền RBAC riêng (cho phép đọc ConfigMap nhưng không đọc Secret).
- Có thể **mã hóa at rest** trong etcd (phải bật, xem dưới).
- Khi mount, kubelet lưu trên **tmpfs** (RAM) của node, không ghi ra đĩa node.
- Chỉ gửi tới node có Pod cần dùng.

Nhưng **giá trị chỉ được mã hóa base64**, ai có quyền `get secret` là đọc được:

```bash
kubectl get secret bookstore-db -o jsonpath='{.data.password}' | base64 -d; echo
# S3cret!
```

`k8s/db-secret.yaml` (chỉ để học — **không commit Secret thật vào Git**):

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: bookstore-db
  namespace: bookstore
  labels:
    app.kubernetes.io/part-of: bookstore
type: Opaque
stringData:                  # viết plain text, API server tự chuyển sang base64 trong .data
  username: bookstore
  password: "S3cret!"
# data:                      # hoặc tự base64:  echo -n 'S3cret!' | base64  → UzNjcmV0IQ==
#   password: UzNjcmV0IQ==
```

> Luôn dùng `echo -n` (hoặc `printf`) khi tự base64 — thiếu `-n` sẽ dính ký tự xuống dòng vào mật khẩu, lỗi xác thực rất khó tìm.

Các loại Secret dựng sẵn:

| `type` | Key bắt buộc | Dùng cho | Tạo bằng lệnh |
|--------|-------------|----------|---------------|
| `Opaque` | Tự do | Mật khẩu, API key | `kubectl create secret generic` |
| `kubernetes.io/tls` | `tls.crt`, `tls.key` | Chứng chỉ TLS cho Ingress/Gateway (bài 8) | `kubectl create secret tls` |
| `kubernetes.io/dockerconfigjson` | `.dockerconfigjson` | Pull image từ registry private | `kubectl create secret docker-registry` |
| `kubernetes.io/basic-auth` | `username`, `password` | Thông tin basic auth | YAML |
| `kubernetes.io/ssh-auth` | `ssh-privatekey` | Khóa SSH (git-sync…) | YAML |
| `kubernetes.io/service-account-token` | (do hệ thống điền) | Token ServiceAccount dài hạn (kiểu cũ, hạn chế dùng) | YAML |

**Pull image private từ ghcr.io:**

```bash
kubectl create secret docker-registry ghcr-pull \
  --docker-server=ghcr.io \
  --docker-username=<user> \
  --docker-password="$GHCR_TOKEN"     # PAT có quyền read:packages
```

```yaml
spec:
  imagePullSecrets:
    - name: ghcr-pull
  containers:
    - name: api
      image: ghcr.io/<user>/bookstore-api:1.1.0
```

(Hoặc gắn `imagePullSecrets` vào ServiceAccount `default` của namespace để mọi Pod dùng chung.)

Dùng Secret trong Pod — giống ConfigMap, đổi `configMapKeyRef` → `secretKeyRef`, `configMapRef` → `secretRef`, volume `configMap` → `secret` (với `secretName`).

### Cập nhật config & reload app

Điều gì xảy ra khi bạn `kubectl apply` ConfigMap/Secret mới?

```
ConfigMap đổi
   ├── Biến môi trường (env/envFrom) ─► KHÔNG đổi. Process đã đọc env lúc start.
   ├── Volume mount (không subPath) ─► file được kubelet cập nhật sau ~ vài chục giây đến
   │                                    khoảng 1–2 phút (chu kỳ sync + cache). Cập nhật nguyên tử
   │                                    qua symlink ..data → app phải tự đọc lại file.
   └── Volume mount có subPath     ─► KHÔNG BAO GIỜ đổi.
```

Các chiến lược:

| Chiến lược | Cách làm | Khi nào |
|-----------|---------|---------|
| **Rollout restart** | `kubectl rollout restart deploy/bookstore-api` sau khi đổi config | Đơn giản, không downtime với rolling update |
| **Hash trong annotation template** | Thêm `checksum/config: <sha256 của ConfigMap>` vào `spec.template.metadata.annotations` → config đổi = template đổi = rollout tự động | Helm (bài 11) dùng phổ biến |
| **Tên ConfigMap có hậu tố** | `bookstore-api-config-7g8h9k` mỗi phiên bản là object mới, **immutable**; Deployment tham chiếu tên mới | Kustomize `configMapGenerator` làm tự động; rollback sạch |
| **Reload nóng** | App watch file (hoặc Spring Cloud Kubernetes Config Watcher / Actuator refresh) | App hỗ trợ đổi config không restart |
| **Controller ngoài** | Stakater Reloader: annotation trên Deployment, tự `rollout restart` khi ConfigMap/Secret đổi | Nhiều app, không muốn đổi pipeline |

**Immutable ConfigMap/Secret:**

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: bookstore-api-config-v2
immutable: true
data:
  SPRING_PROFILES_ACTIVE: "k8s"
```

Lợi ích: tránh sửa nhầm làm hỏng production, giảm tải apiserver (kubelet không cần watch). Muốn đổi → tạo object tên mới. Không thể bỏ `immutable` sau khi đặt (phải xóa và tạo lại).

### Bảo mật Secret: encryption at rest, External Secrets, Sealed Secrets

Các lớp phòng thủ, từ cluster đến quy trình:

```
  Git (không chứa secret thô) ──► CI/CD ──► apiserver ──► etcd (mã hóa?) ──► node (tmpfs) ──► Pod
     Sealed Secrets / SOPS          RBAC: ai được get/list secret?   EncryptionConfiguration / KMS
     External Secrets (lấy từ Vault/AWS SM/GCP SM/Azure KV)
```

**1. RBAC:** quyền `get`/`list`/`watch` secret ≈ quyền đọc mật khẩu. Lưu ý quyền **tạo Pod** trong namespace cũng gián tiếp cho phép đọc mọi Secret của namespace đó (mount vào Pod rồi in ra). Chi tiết ở bài 12.

**2. Encryption at rest:** mặc định Secret nằm trong etcd dưới dạng base64 (gần như plain text) — ai có bản backup etcd là có hết. Bật bằng file cấu hình cho kube-apiserver:

```yaml
# /etc/kubernetes/enc/encryption-config.yaml (trên node control-plane)
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  - resources:
      - secrets
    providers:
      - aescbc:                         # hoặc secretbox; production nên dùng kms (v2)
          keys:
            - name: key1
              secret: <BASE64_CỦA_32_BYTE_NGẪU_NHIÊN>   # head -c 32 /dev/urandom | base64
      - identity: {}                    # vẫn đọc được dữ liệu cũ chưa mã hóa
```

kube-apiserver chạy với `--encryption-provider-config=/etc/kubernetes/enc/encryption-config.yaml` (static Pod cần mount thư mục này). Secret **cũ** chỉ được mã hóa khi ghi lại: `kubectl get secrets -A -o json | kubectl replace -f -`. Trên managed K8s (EKS/GKE/AKS), bật tùy chọn envelope encryption với KMS của cloud. Đây là việc của người vận hành cluster (bài 15).

**3. Sealed Secrets (Bitnami):** controller trong cluster giữ private key; bạn dùng `kubeseal` mã hóa bằng public key thành object `SealedSecret` **an toàn để commit**. Chỉ controller giải mã được và tạo Secret thật.

```bash
kubectl create secret generic bookstore-db --from-literal=password='S3cret!' \
  --dry-run=client -o yaml | kubeseal --format yaml > k8s/db-sealedsecret.yaml
```

```yaml
apiVersion: bitnami.com/v1alpha1
kind: SealedSecret
metadata:
  name: bookstore-db
  namespace: bookstore
spec:
  encryptedData:
    password: AgBy3i4OJSWK+PiTySYZZA...    # ciphertext, gắn với name + namespace
```

**4. External Secrets Operator (ESO):** secret thật nằm ở **secret manager bên ngoài** (HashiCorp Vault, AWS Secrets Manager, GCP Secret Manager, Azure Key Vault…). ESO đồng bộ định kỳ thành Secret K8s.

```yaml
apiVersion: external-secrets.io/v1      # bản ESO cũ hơn dùng v1beta1 – kiểm tra phiên bản đã cài
kind: ExternalSecret
metadata:
  name: bookstore-db
  namespace: bookstore
spec:
  refreshInterval: 1h
  secretStoreRef:
    kind: ClusterSecretStore
    name: aws-secrets-manager            # cấu hình kết nối, tạo riêng
  target:
    name: bookstore-db                   # Secret K8s sẽ được tạo
  data:
    - secretKey: password
      remoteRef:
        key: prod/bookstore/db
        property: password
```

| Giải pháp | Secret gốc nằm ở | Commit Git được? | Xoay vòng (rotation) | Phù hợp |
|----------|-----------------|------------------|---------------------|---------|
| Secret YAML thô | Git (!) | ❌ | Thủ công | Chỉ lab |
| SOPS (+age/KMS) | Git (mã hóa file) | ✅ | Thủ công | GitOps nhỏ/vừa |
| Sealed Secrets | Git (SealedSecret) | ✅ | Thủ công, seal lại | GitOps, không có secret manager |
| External Secrets | Vault/Cloud SM | ✅ (chỉ tham chiếu) | Tự động theo `refreshInterval` | Doanh nghiệp, đa cluster |
| Secrets Store CSI Driver | Vault/Cloud SM | ✅ | Mount trực tiếp file, có thể không tạo Secret K8s | Yêu cầu không lưu secret trong etcd |

### Cấu hình Spring Boot qua ConfigMap/Secret

Spring Boot đọc cấu hình từ nhiều nguồn với thứ tự ưu tiên; ba cách phù hợp K8s:

**a) Biến môi trường (relaxed binding):** `SPRING_DATASOURCE_URL` → `spring.datasource.url`, `BOOKSTORE_PAGE_SIZE` → `bookstore.page-size`. Đơn giản, hợp với `envFrom`. Nhược điểm: secret trong env dễ lộ qua `/actuator/env`, crash dump, `kubectl describe` không hiện nhưng process con thừa kế.

**b) File cấu hình mount:** đặt thêm vị trí cấu hình:

```yaml
env:
  - name: SPRING_CONFIG_ADDITIONAL_LOCATION
    value: "optional:file:/etc/bookstore/"
```

Với `SPRING_PROFILES_ACTIVE=k8s`, Spring nạp `/etc/bookstore/application-k8s.yaml` (ghi đè cấu hình trong jar).

**c) Config tree cho Secret (khuyến nghị):** mount Secret thành thư mục, mỗi key là một file; Spring map **tên file → tên property**:

```yaml
env:
  - name: SPRING_CONFIG_IMPORT
    value: "optional:configtree:/etc/secrets/"
volumeMounts:
  - name: db-secret
    mountPath: /etc/secrets
    readOnly: true
volumes:
  - name: db-secret
    secret:
      secretName: bookstore-db
      items:
        - key: username
          path: spring.datasource.username      # file tên = property
        - key: password
          path: spring.datasource.password
```

Mật khẩu không bao giờ xuất hiện trong env, chỉ nằm trong file tmpfs. Đây cũng là cách [Docker bài 14](../03-docker/14-orchestration.md) dùng với Swarm secrets (`/run/secrets/`).

> Hệ sinh thái **Spring Cloud Kubernetes** có thể đọc ConfigMap/Secret trực tiếp qua API và reload — tiện nhưng app cần quyền RBAC đọc API, gắn chặt app với K8s. Cách mount file/env ở trên trung lập hơn.

## 🧪 Thực hành (Lab)

**Mục tiêu:** chuyển bookstore-api và Postgres sang dùng ConfigMap + Secret, chứng minh base64, quan sát hành vi cập nhật env vs file.

**Bước 1 — Tạo Secret bằng lệnh (không để mật khẩu trong file):**

```bash
kubectl create secret generic bookstore-db \
  --from-literal=username=bookstore \
  --from-literal=password="$(openssl rand -base64 18)"
kubectl get secret bookstore-db -o yaml | head -n 8
kubectl get secret bookstore-db -o jsonpath='{.data.password}' | base64 -d; echo
```

Kết quả: `.data.password` là chuỗi base64; giải mã ra mật khẩu ngẫu nhiên → minh chứng base64 ≠ mã hóa.

**Bước 2 — Postgres dùng Secret:** sửa Deployment `postgres` trong `k8s/deps-dev.yaml`, thay hai biến user/password:

```yaml
          env:
            - { name: POSTGRES_DB, value: bookstore }
            - name: POSTGRES_USER
              valueFrom: { secretKeyRef: { name: bookstore-db, key: username } }
            - name: POSTGRES_PASSWORD
              valueFrom: { secretKeyRef: { name: bookstore-db, key: password } }
```

```bash
kubectl apply -f k8s/deps-dev.yaml
kubectl rollout status deploy/postgres
```

(Postgres chưa có volume bền vững nên khởi tạo lại DB với mật khẩu mới — đúng ý trong lab.)

**Bước 3 — ConfigMap và Deployment mới cho API:** tạo `k8s/api-config.yaml` như Lý thuyết. Trong `k8s/api-deployment.yaml`, **xóa** khối `env` cũ (URL, user, password, redis) và thay bằng:

```yaml
          envFrom:
            - configMapRef:
                name: bookstore-api-config
          env:
            - name: SPRING_CONFIG_ADDITIONAL_LOCATION
              value: "optional:file:/etc/bookstore/"
            - name: SPRING_CONFIG_IMPORT
              value: "optional:configtree:/etc/secrets/"
          volumeMounts:
            - { name: app-config, mountPath: /etc/bookstore, readOnly: true }
            - { name: db-secret, mountPath: /etc/secrets, readOnly: true }
      volumes:
        - name: app-config
          configMap:
            name: bookstore-api-config
            items: [{ key: application-k8s.yaml, path: application-k8s.yaml }]
        - name: db-secret
          secret:
            secretName: bookstore-db
            items:
              - { key: username, path: spring.datasource.username }
              - { key: password, path: spring.datasource.password }
```

(`volumes` nằm cùng cấp `containers` trong `template.spec`.)

```bash
kubectl apply -f k8s/api-config.yaml -f k8s/api-deployment.yaml
kubectl rollout status deploy/bookstore-api
kubectl exec deploy/bookstore-api -- ls -la /etc/secrets /etc/bookstore
kubectl exec deploy/bookstore-api -- sh -c 'env | grep -i password || echo "no password in env"'
```

Kết quả: `/etc/secrets` chứa `spring.datasource.username`, `spring.datasource.password` (là symlink tới `..data/`); không có mật khẩu trong env; `curl`/port-forward `/actuator/health` vẫn `UP` → Spring đã đọc mật khẩu từ config tree.

**Bước 4 — Cập nhật ConfigMap: env vs file:**

```bash
kubectl patch configmap bookstore-api-config --type merge \
  -p '{"data":{"SPRING_DATA_REDIS_HOST":"redis-new"}}'
kubectl edit configmap bookstore-api-config     # đổi "page-size: 20" thành 50 trong application-k8s.yaml
POD=$(kubectl get pod -l app.kubernetes.io/name=bookstore-api -o jsonpath='{.items[0].metadata.name}')
kubectl exec $POD -- sh -c 'echo $SPRING_DATA_REDIS_HOST'
for i in $(seq 1 12); do kubectl exec $POD -- grep page-size /etc/bookstore/application-k8s.yaml; sleep 10; done
```

Kết quả: biến env vẫn là `redis` (không đổi); file trong volume chuyển từ `page-size: 20` sang `50` sau một khoảng (thường < 2 phút). App Spring **không** tự nạp lại file này → cần restart.

**Bước 5 — Reload bằng rollout restart, khôi phục:**

```bash
kubectl apply -f k8s/api-config.yaml          # trả lại redis host đúng
kubectl rollout restart deploy/bookstore-api
kubectl rollout status deploy/bookstore-api
```

**Bước 6 — Thiếu ConfigMap:** đổi tạm `configMapRef.name` thành `bookstore-api-config-missing`, apply và xem:

```bash
kubectl get pods -l app.kubernetes.io/name=bookstore-api
kubectl describe pod <pod-mới> | tail -n 5
```

Kết quả: Pod mới `CreateContainerConfigError`, Event `configmap "bookstore-api-config-missing" not found`; Pod cũ vẫn chạy (rolling update an toàn). Sửa lại tên và apply.

**Bước 7 — Immutable:**

```bash
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: ConfigMap
metadata:
  name: demo-immutable
immutable: true
data:
  a: "1"
EOF
kubectl patch configmap demo-immutable -p '{"data":{"a":"2"}}'
kubectl delete configmap demo-immutable
```

Kết quả: lệnh patch bị từ chối với thông báo field immutable.

## ⚠️ Lỗi thường gặp & Best practices

- **Commit Secret YAML vào Git** → lộ mật khẩu vĩnh viễn trong lịch sử. Dùng Sealed Secrets/SOPS/ESO; nếu đã lộ: **xoay vòng** mật khẩu, không chỉ xóa commit.
- **Base64 có dính `\n`** (`echo` thiếu `-n`) → sai mật khẩu. Dùng `stringData` hoặc `kubectl create secret`.
- **Giá trị số/boolean không ngoặc kép trong `data`** → lỗi khi apply.
- **Kỳ vọng env tự cập nhật** → không. Restart, hash annotation hoặc Reloader.
- **Mount bằng `subPath`** → file không bao giờ cập nhật.
- **Mount ConfigMap đè lên thư mục có sẵn** (ví dụ `/app`) → mất file của image. Mount vào thư mục riêng hoặc dùng `subPath` cho từng file (chấp nhận không cập nhật).
- **Secret trong env lộ qua `/actuator/env`, log** → dùng configtree, giới hạn actuator endpoint.
- **Ai cũng có quyền `get secrets`** → siết RBAC (bài 12).
- Best practice: tách ConfigMap theo mục đích, đặt label chuẩn; dùng `immutable` + tên có hậu tố cho config quan trọng; bật encryption at rest (KMS) trên production.

## 💼 Câu hỏi phỏng vấn

1. ConfigMap và Secret khác nhau thế nào? Secret có được mã hóa không?
<details><summary>Đáp án</summary>

Cùng là key–value, nhưng Secret dành cho dữ liệu nhạy cảm: phân quyền RBAC riêng, mount trên tmpfs, chỉ gửi tới node cần, có thể mã hóa at rest. Mặc định Secret chỉ được encode base64 trong API/etcd — không phải mã hóa. Cần bật EncryptionConfiguration/KMS để mã hóa trong etcd, và RBAC để hạn chế người đọc.
</details>

2. Khi cập nhật ConfigMap, Pod có nhận giá trị mới không?
<details><summary>Đáp án</summary>

Biến môi trường (env/envFrom): không, cần tạo lại Pod. Volume mount: có, kubelet cập nhật file sau một độ trễ (chu kỳ sync + cache), cập nhật nguyên tử qua symlink; nhưng app phải tự đọc lại. Mount bằng subPath: không bao giờ cập nhật.
</details>

3. Làm sao để Deployment tự rollout khi ConfigMap đổi?
<details><summary>Đáp án</summary>

Đưa checksum nội dung ConfigMap vào annotation của pod template (Helm `sha256sum`), hoặc dùng ConfigMap tên có hậu tố hash (Kustomize configMapGenerator) để thay đổi config tạo template mới; hoặc dùng controller như Stakater Reloader; hoặc chạy `kubectl rollout restart` trong pipeline.
</details>

4. Immutable ConfigMap có lợi gì?
<details><summary>Đáp án</summary>

Chống sửa nhầm config đang dùng ở production, cho phép rollback sạch bằng cách trỏ về object cũ, và giảm tải apiserver vì kubelet không cần watch thay đổi. Muốn đổi phải tạo object mới.
</details>

5. So sánh Sealed Secrets và External Secrets Operator.
<details><summary>Đáp án</summary>

Sealed Secrets: mã hóa secret bằng public key của controller thành SealedSecret commit được vào Git; controller giải mã thành Secret. Không cần hệ thống ngoài, nhưng rotation thủ công và gắn với key của cluster. ESO: secret gốc nằm ở secret manager (Vault, AWS SM…); Git chỉ chứa tham chiếu ExternalSecret; ESO đồng bộ định kỳ, rotation tập trung, hợp đa cluster, nhưng phụ thuộc hạ tầng ngoài.
</details>

6. Ai có thể đọc Secret trong namespace ngoài người có quyền `get secrets`?
<details><summary>Đáp án</summary>

Người có quyền tạo Pod (hoặc Deployment, Job…) trong namespace đó có thể mount bất kỳ Secret nào vào Pod và in ra; người có quyền `exec` vào Pod đang mount Secret; người truy cập etcd/backup etcd khi chưa bật encryption at rest; người có quyền root trên node đang chạy Pod.
</details>

7. Bạn cấu hình mật khẩu DB cho Spring Boot trên K8s thế nào?
<details><summary>Đáp án</summary>

Tạo Secret (từ ESO/Sealed Secrets), mount dạng volume vào thư mục như `/etc/secrets` với tên file là tên property (`spring.datasource.password`), đặt `spring.config.import=optional:configtree:/etc/secrets/`. Tránh env để không lộ qua actuator/log. Cấu hình không nhạy cảm qua ConfigMap (env hoặc file `application-k8s.yaml`).
</details>

8. Pod báo `CreateContainerConfigError`, nguyên nhân thường là gì?
<details><summary>Đáp án</summary>

Pod tham chiếu ConfigMap/Secret hoặc key không tồn tại (không đặt `optional: true`), hoặc sai namespace (ConfigMap/Secret phải cùng namespace với Pod). Xem `kubectl describe pod` phần Events.
</details>

## 🏋️ Bài tập

**Cơ bản**
- Tạo ConfigMap từ file `.env` bằng `--from-env-file` và nạp vào Pod busybox bằng `envFrom` với `prefix: APP_`; in `env` để kiểm tra.
- Tạo Secret `kubernetes.io/basic-auth` bằng YAML `stringData`, mount vào Pod và đọc file.

**Trung bình**
- Thêm annotation `checksum/config` vào template của bookstore-api, viết lệnh shell tính sha256 của `k8s/api-config.yaml` và chèn vào manifest trước khi apply; chứng minh đổi ConfigMap tự kích hoạt rollout.
- Tạo Secret `ghcr-pull`, gắn vào ServiceAccount `default` của namespace `bookstore` (`kubectl patch serviceaccount default -p '{"imagePullSecrets":[{"name":"ghcr-pull"}]}'`) và deploy image private mà không khai báo `imagePullSecrets` trong Pod.

**Nâng cao**
- Cài Sealed Secrets controller (theo tài liệu dự án), seal Secret `bookstore-db`, commit file SealedSecret, xóa Secret và chứng minh controller tạo lại.
- Bật encryption at rest trên cluster kind: tạo cluster thứ hai với `extraMounts` đưa file EncryptionConfiguration vào node và `kubeadmConfigPatches` thêm flag cho apiserver; dùng `etcdctl` trong Pod etcd để chứng minh dữ liệu Secret bắt đầu bằng `k8s:enc:aescbc:v1:`.

## 🔗 Tài liệu tham khảo

- [Kubernetes – ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/)
- [Kubernetes – Secrets](https://kubernetes.io/docs/concepts/configuration/secret/)
- [Kubernetes – Good practices for Kubernetes Secrets](https://kubernetes.io/docs/concepts/security/secrets-good-practices/)
- [Kubernetes – Configure a Pod to Use a ConfigMap](https://kubernetes.io/docs/tasks/configure-pod-container/configure-pod-configmap/)
- [Kubernetes – Pull an Image from a Private Registry](https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/)
- [Kubernetes – Encrypting Confidential Data at Rest](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/)
- [Spring Boot – Externalized Configuration (Configuration Trees)](https://docs.spring.io/spring-boot/reference/features/external-config.html)
- [External Secrets Operator](https://external-secrets.io/)
- [Sealed Secrets (GitHub)](https://github.com/bitnami-labs/sealed-secrets)

← Quay lại [Roadmap](ROADMAP.md) · [README](../README.md)
