# Bài 12: RBAC & Security ⭐

> Giai đoạn 4: Kubernetes · Cấp độ: 🟡 Trung cấp · [← Bài trước](11-helm.md) · [Roadmap](ROADMAP.md) · [Bài sau →](13-observability.md)

> **Bối cảnh:** ở [Docker Bài 11](../03-docker/11-security.md) bạn đã làm image non-root, quét CVE, ký image. Trên Kubernetes, bề mặt tấn công rộng hơn nhiều: ai được gọi API server, pod được làm gì trên node, pod nào được nói chuyện với pod nào. Bài này khóa chặt `bookstore`: **RBAC** cho người và ServiceAccount, **Pod Security Standards**, **securityContext**, **NetworkPolicy** default-deny, và **policy-as-code**.

## 🎯 Mục tiêu

- Phân biệt **Authentication** (bạn là ai) và **Authorization** (bạn được làm gì), hiểu chuỗi xử lý request của API server.
- Tạo **ServiceAccount**, **Role/ClusterRole**, **RoleBinding/ClusterRoleBinding** theo nguyên tắc least privilege; kiểm tra bằng `kubectl auth can-i`.
- Áp **Pod Security Standards** (`baseline`, `restricted`) bằng Pod Security Admission.
- Viết `securityContext` đạt chuẩn `restricted` cho Spring Boot.
- Viết NetworkPolicy default-deny + allow-list; giới thiệu quét image và policy engine (Kyverno, OPA Gatekeeper, ValidatingAdmissionPolicy).

## 🧰 Chuẩn bị

- Cluster kind và namespace `bookstore` (api, Postgres, Redis).
- `openssl` để tạo chứng chỉ người dùng.
- **NetworkPolicy cần CNI hỗ trợ.** kind từ v0.24 có CNI mặc định `kindnet` hỗ trợ NetworkPolicy; với kind cũ hơn, tạo cluster với `networking.disableDefaultCNI: true` rồi cài Calico/Cilium. Kiểm tra phiên bản: `kind version`.
- (Tùy chọn) Helm để cài Kyverno; `trivy` để quét image.

## 📚 Lý thuyết

### Authentication vs Authorization trong K8s

Mọi request tới kube-apiserver (từ kubectl, pod, controller) đi qua chuỗi:

```
request ──► Authentication ──► Authorization ──► Admission control ──► validate & lưu etcd
            "Bạn là ai?"        "Được phép không?"   Mutating → Validating
            x509, token,        RBAC, Node,          PodSecurity, ResourceQuota,
            OIDC, SA token      Webhook              LimitRange, VAP, Kyverno...
               │ fail: 401          │ fail: 403          │ fail: từ chối kèm lý do
```

**Authentication** — Kubernetes **không có object User**. Danh tính đến từ:

| Cơ chế | Dùng cho | Ghi chú |
|--------|----------|---------|
| Client certificate x509 | Admin, component | `CN` = username, `O` = group. Không thu hồi được trước hạn → hạn ngắn |
| OIDC (Keycloak, Entra ID, Google...) | Người dùng thật | Khuyến nghị cho production; group lấy từ claim |
| ServiceAccount token | Pod, CI | Token **projected**, có thời hạn, gắn với pod (bound) |
| Webhook / cloud IAM | EKS (IAM), GKE, AKS (Entra) | Bài 16 |

```bash
kubectl auth whoami     # GA từ 1.28
# Output minh họa (kind):
# ATTRIBUTE   VALUE
# Username    kubernetes-admin
# Groups      [kubeadm:cluster-admins system:authenticated]
```

**Authorization** — các mode bật trên API server (`--authorization-mode=Node,RBAC` với kubeadm/kind). **RBAC** là chuẩn; ABAC đã lỗi thời. RBAC chỉ có quy tắc **cho phép** (additive), không có "deny".

### ServiceAccount, Role, ClusterRole, RoleBinding

| Object | Phạm vi | Vai trò |
|--------|---------|---------|
| **ServiceAccount** | Namespace | Danh tính cho pod/process: `system:serviceaccount:<ns>:<name>` |
| **Role** | Namespace | Tập quyền trong một namespace |
| **ClusterRole** | Cluster | Quyền trên tài nguyên cluster-scoped (node, PV, namespace) **hoặc** tái sử dụng ở nhiều namespace |
| **RoleBinding** | Namespace | Gán Role **hoặc ClusterRole** cho subject, hiệu lực trong namespace đó |
| **ClusterRoleBinding** | Cluster | Gán ClusterRole trên toàn cluster |

Một rule = `apiGroups` + `resources` (+ `resourceNames`) + `verbs` (`get`, `list`, `watch`, `create`, `update`, `patch`, `delete`, `deletecollection`). Core group là `""`.

Ví dụ: `bookstore-api` cần đọc ConfigMap để Spring Cloud Kubernetes reload cấu hình (nếu app không gọi API thì **không cần** Role nào — chỉ tắt mount token):

```yaml
# rbac-app.yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: bookstore-api
  namespace: bookstore
  labels:
    app.kubernetes.io/name: bookstore-api
automountServiceAccountToken: false     # mặc định tắt; bật ở pod nào thật sự cần
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: config-reader
  namespace: bookstore
rules:
  - apiGroups: [""]
    resources: ["configmaps"]
    verbs: ["get", "list", "watch"]
  - apiGroups: [""]
    resources: ["secrets"]
    resourceNames: ["bookstore-db"]     # chỉ MỘT secret cụ thể
    verbs: ["get"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: bookstore-api-config-reader
  namespace: bookstore
subjects:
  - kind: ServiceAccount
    name: bookstore-api
    namespace: bookstore
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: config-reader            # roleRef bất biến sau khi tạo
```

Quyền cho nhóm developer: dùng ClusterRole có sẵn `view`/`edit`/`admin` qua **RoleBinding** (giới hạn trong namespace):

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: dev-team-edit
  namespace: bookstore
subjects:
  - kind: Group
    name: dev-team                  # từ O= trong cert hoặc claim OIDC
    apiGroup: rbac.authorization.k8s.io
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: edit                        # có sẵn; không gồm quyền sửa Role/RoleBinding
```

| ClusterRole mặc định | Quyền |
|----------------------|-------|
| `cluster-admin` | Mọi thứ — chỉ cho break-glass |
| `admin` | Toàn quyền trong namespace, kể cả RBAC trong namespace |
| `edit` | Đọc/ghi hầu hết tài nguyên (gồm đọc Secret), không sửa RBAC |
| `view` | Chỉ đọc, **không** đọc Secret |

Kiểm tra quyền:

```bash
kubectl auth can-i list secrets -n bookstore \
  --as=system:serviceaccount:bookstore:bookstore-api
# no
kubectl auth can-i get secret/bookstore-db -n bookstore \
  --as=system:serviceaccount:bookstore:bookstore-api
# yes
kubectl auth can-i --list -n bookstore --as=alice --as-group=dev-team
```

Token cho ServiceAccount (từ 1.24 không còn tự tạo Secret token dài hạn):

```bash
kubectl create token bookstore-api -n bookstore --duration=1h
```

Những quyền **nguy hiểm** cần soi kỹ khi review RBAC:
- `list`/`watch` secrets = đọc được **nội dung** mọi Secret.
- `create pods` (hoặc Deployment...) trong namespace = có thể mount mọi Secret/ServiceAccount của namespace đó.
- `escalate`, `bind`, `impersonate`, `nodes/proxy`, `*` trên `*`.
- ClusterRoleBinding tới `system:authenticated` hoặc `system:anonymous`.

### Pod Security Standards (restricted, baseline)

**PodSecurityPolicy đã bị xóa từ 1.25.** Thay thế bằng **Pod Security Admission (PSA)** — admission controller có sẵn, áp 3 mức chuẩn qua **label namespace**:

| Mức | Ý nghĩa | Ví dụ bị cấm |
|-----|---------|--------------|
| `privileged` | Không hạn chế | — |
| `baseline` | Chặn leo thang đặc quyền đã biết | `privileged: true`, `hostNetwork`, `hostPID`, `hostPath`, thêm capability nguy hiểm |
| `restricted` | Hardening tốt nhất | Thêm: phải `runAsNonRoot`, `allowPrivilegeEscalation: false`, drop `ALL` capabilities, `seccompProfile` RuntimeDefault/Localhost, chỉ một số loại volume |

Ba **mode**: `enforce` (từ chối pod), `audit` (ghi audit log), `warn` (cảnh báo cho client).

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: bookstore
  labels:
    pod-security.kubernetes.io/enforce: baseline
    pod-security.kubernetes.io/enforce-version: latest
    pod-security.kubernetes.io/warn: restricted
    pod-security.kubernetes.io/audit: restricted
```

Chiến lược áp dụng: bắt đầu `warn`/`audit` ở mức `restricted`, sửa workload cho hết cảnh báo, rồi nâng `enforce`. Thử trước mà không thay đổi gì:

```bash
kubectl label --dry-run=server --overwrite ns bookstore \
  pod-security.kubernetes.io/enforce=restricted
# Output minh họa:
# Warning: existing pods in namespace "bookstore" violate the new PodSecurity enforce level "restricted:latest"
# Warning: postgres-0: allowPrivilegeEscalation != false, unrestricted capabilities, runAsNonRoot != true, seccompProfile
# namespace/bookstore labeled (server dry run)
```

> PSA kiểm tra **Pod**. Deployment vi phạm vẫn được tạo (kèm warning), nhưng ReplicaSet không tạo được pod — xem `kubectl describe rs` / events. Image chính thức Postgres khởi động bằng root rồi hạ quyền, nên chạy dưới `restricted` cần cấu hình thêm (`runAsUser: 999`, `fsGroup: 999`) hoặc dùng operator/managed DB.

### securityContext: non-root, readOnlyRootFilesystem, capabilities

`securityContext` có ở hai cấp: **pod** (áp cho mọi container, có `fsGroup`, `sysctls`) và **container** (ghi đè, có `capabilities`, `readOnlyRootFilesystem`, `privileged`, `allowPrivilegeEscalation`).

```yaml
    spec:
      serviceAccountName: bookstore-api
      automountServiceAccountToken: false
      securityContext:                    # cấp pod
        runAsNonRoot: true
        runAsUser: 10001                  # khớp USER trong Dockerfile (Docker Bài 11)
        runAsGroup: 10001
        fsGroup: 10001                    # volume được chown group này
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: api
          image: ghcr.io/<user>/bookstore-api:1.1.0
          securityContext:                # cấp container
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          volumeMounts:
            - name: tmp
              mountPath: /tmp             # Tomcat/Spring cần ghi file tạm
      volumes:
        - name: tmp
          emptyDir:
            sizeLimit: 256Mi
```

| Field | Chống lại |
|-------|-----------|
| `runAsNonRoot` / `runAsUser` | Thoát container với quyền root trên host |
| `allowPrivilegeEscalation: false` | Binary setuid leo quyền (`no_new_privs`) |
| `capabilities.drop: [ALL]` | Thao tác mạng thô, mount, chown... |
| `readOnlyRootFilesystem` | Kẻ tấn công ghi/tải tool vào container |
| `seccompProfile: RuntimeDefault` | Chặn syscall hiếm dùng, nguy hiểm |
| `automountServiceAccountToken: false` | Lấy token để gọi API server |

> `runAsNonRoot: true` + image có `USER` dạng **tên** (không phải số) → kubelet không xác minh được → lỗi `CreateContainerConfigError: container has runAsNonRoot and image has non-numeric user`. Dùng UID số trong Dockerfile hoặc đặt `runAsUser`.

### NetworkPolicy chi tiết, quét image & policy (Kyverno/OPA)

Mặc định mọi pod nói chuyện được với mọi pod. **NetworkPolicy** (namespace-scoped) chọn pod bằng `podSelector`; khi một pod bị **ít nhất một** policy chọn cho chiều `Ingress`/`Egress`, chiều đó chuyển sang "chỉ cho phép những gì được liệt kê". Các policy cộng dồn (union), không có rule deny.

```
            ingress-nginx ns
                  │ :8080
                  ▼
 bookstore ns ┌──────────────┐  :5432  ┌──────────┐
              │ bookstore-api├────────►│ postgres │
              └──────┬───────┘         └──────────┘
                     │ :6379           ┌──────────┐
                     └────────────────►│  redis   │
                     │ :53             └──────────┘
                     ▼
              kube-system/kube-dns            mọi luồng khác: DENY
```

```yaml
# netpol.yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: bookstore
spec:
  podSelector: {}                  # mọi pod trong namespace
  policyTypes: [Ingress, Egress]
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-dns-egress
  namespace: bookstore
spec:
  podSelector: {}
  policyTypes: [Egress]
  egress:
    - to:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: kube-system
          podSelector:
            matchLabels:
              k8s-app: kube-dns    # CÙNG một phần tử → AND
      ports:
        - { protocol: UDP, port: 53 }
        - { protocol: TCP, port: 53 }
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-ingress-from-ingress-controller
  namespace: bookstore
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/name: bookstore-api
  policyTypes: [Ingress]
  ingress:
    - from:
        - namespaceSelector:
            matchLabels:
              kubernetes.io/metadata.name: ingress-nginx   # đổi theo controller của bạn
      ports:
        - { protocol: TCP, port: 8080 }
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: api-egress-to-data
  namespace: bookstore
spec:
  podSelector:
    matchLabels:
      app.kubernetes.io/name: bookstore-api
  policyTypes: [Egress]
  egress:
    - to:
        - podSelector:
            matchLabels: { app.kubernetes.io/name: postgres }
      ports: [{ protocol: TCP, port: 5432 }]
    - to:
        - podSelector:
            matchLabels: { app.kubernetes.io/name: redis }
      ports: [{ protocol: TCP, port: 6379 }]
---
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: data-ingress-from-api
  namespace: bookstore
spec:
  podSelector:
    matchExpressions:
      - { key: app.kubernetes.io/name, operator: In, values: [postgres, redis] }
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector:
            matchLabels: { app.kubernetes.io/name: bookstore-api }
      ports:
        - { protocol: TCP, port: 5432 }
        - { protocol: TCP, port: 6379 }
```

> Bẫy AND/OR: trong `from`/`to`, `namespaceSelector` và `podSelector` **cùng một phần tử** (một dấu `-`) là AND; tách thành **hai phần tử** là OR — sai một dấu gạch là mở toang. Ingress cho phép cũng cần egress tương ứng ở phía nguồn nếu nguồn bị default-deny egress. Prometheus scrape (Bài 13) cũng cần rule ingress riêng.

**Quét image**: Trivy/Grype trong CI (Docker Bài 11) và quét định kỳ image đang chạy (Trivy Operator), vì CVE mới xuất hiện sau khi build.

**Policy-as-code** — admission kiểm soát nội dung manifest vượt quá PSA:

| Công cụ | Ngôn ngữ | Đặc điểm |
|---------|----------|----------|
| **ValidatingAdmissionPolicy** | CEL | Có sẵn trong K8s (GA 1.30), không cần cài; chỉ validate |
| **Kyverno** | YAML (+ CEL ở bản mới) | Validate, mutate, generate, verify chữ ký image |
| **OPA Gatekeeper** | Rego | Mạnh, linh hoạt, dùng chung OPA với hệ thống khác |

ValidatingAdmissionPolicy — bắt buộc memory limit trong namespace `bookstore`:

```yaml
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicy
metadata:
  name: require-memory-limit
spec:
  failurePolicy: Fail
  matchConstraints:
    resourceRules:
      - apiGroups: ["apps"]
        apiVersions: ["v1"]
        operations: ["CREATE", "UPDATE"]
        resources: ["deployments"]
  validations:
    - expression: >-
        object.spec.template.spec.containers.all(c,
          has(c.resources) && has(c.resources.limits) && 'memory' in c.resources.limits)
      message: "Mọi container phải có resources.limits.memory"
---
apiVersion: admissionregistration.k8s.io/v1
kind: ValidatingAdmissionPolicyBinding
metadata:
  name: require-memory-limit-bookstore
spec:
  policyName: require-memory-limit
  validationActions: [Deny]
  matchResources:
    namespaceSelector:
      matchLabels:
        kubernetes.io/metadata.name: bookstore
```

Kyverno — cấm tag `latest` (Kyverno tự sinh rule tương ứng cho Deployment/StatefulSet/Job...):

```yaml
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: disallow-latest-tag
spec:
  background: true
  rules:
    - name: require-explicit-tag
      match:
        any:
          - resources:
              kinds: [Pod]
              namespaces: [bookstore]
      validate:
        failureAction: Enforce        # Kyverno < 1.13: spec.validationFailureAction
        message: "Image phải có tag cụ thể và không phải :latest"
        pattern:
          spec:
            containers:
              - image: "*:* & !*:latest"
```

> Kyverno phát triển nhanh (các bản mới bổ sung kiểu policy dựa trên CEL). Kiểm tra cú pháp theo đúng phiên bản bạn cài.

## 🧪 Thực hành (Lab)

**Mục tiêu:** tạo user `alice` (nhóm `dev-team`) bằng CSR API, phân quyền; chạy `bookstore-api` đạt `restricted`; áp NetworkPolicy; thử VAP.

**Bước 1 — Tạo user bằng CertificateSigningRequest**

```bash
openssl genrsa -out alice.key 2048
openssl req -new -key alice.key -out alice.csr -subj "/CN=alice/O=dev-team"
cat <<EOF | kubectl apply -f -
apiVersion: certificates.k8s.io/v1
kind: CertificateSigningRequest
metadata:
  name: alice
spec:
  request: $(base64 < alice.csr | tr -d '\n')
  signerName: kubernetes.io/kube-apiserver-client
  expirationSeconds: 86400
  usages: ["client auth"]
EOF
kubectl certificate approve alice
kubectl get csr alice -o jsonpath='{.status.certificate}' | base64 -d > alice.crt

kubectl config set-credentials alice --client-certificate=alice.crt --client-key=alice.key --embed-certs=true
kubectl config set-context alice@kind --cluster=$(kubectl config view --minify -o jsonpath='{.clusters[0].name}') --user=alice
kubectl --context alice@kind get pods -n bookstore
```

Kết quả mong đợi: `Error from server (Forbidden): pods is forbidden: User "alice" cannot list resource "pods" in API group "" in the namespace "bookstore"` — xác thực **thành công** (403, không phải 401) nhưng chưa có quyền.

**Bước 2 — Gán quyền**

Apply RoleBinding `dev-team-edit` ở trên.

```bash
kubectl --context alice@kind get pods -n bookstore          # OK
kubectl --context alice@kind get pods -n kube-system        # Forbidden
kubectl --context alice@kind create rolebinding x -n bookstore --clusterrole=admin --user=alice  # Forbidden
kubectl auth can-i --list -n bookstore --as=alice --as-group=dev-team | head
```

Kết quả mong đợi: chỉ làm được việc trong `bookstore`; không tự nâng quyền được (RBAC chặn escalation).

**Bước 3 — ServiceAccount cho app**

```bash
kubectl apply -f rbac-app.yaml
kubectl auth can-i get configmaps -n bookstore --as=system:serviceaccount:bookstore:bookstore-api   # yes
kubectl auth can-i list secrets -n bookstore --as=system:serviceaccount:bookstore:bookstore-api     # no
kubectl auth can-i delete pods -n bookstore --as=system:serviceaccount:bookstore:bookstore-api      # no
```

**Bước 4 — Pod Security**

```bash
kubectl label --overwrite ns bookstore \
  pod-security.kubernetes.io/enforce=baseline \
  pod-security.kubernetes.io/warn=restricted \
  pod-security.kubernetes.io/audit=restricted

kubectl run bad -n bookstore --image=busybox:1.36 --privileged -- sleep 3600
```

Kết quả mong đợi (minh họa): `Error from server (Forbidden): pods "bad" is forbidden: violates PodSecurity "baseline:latest": privileged (container "bad" must not set securityContext.privileged=true)`.

Cập nhật Deployment `bookstore-api` với khối `securityContext` + `serviceAccountName` ở mục Lý thuyết (hoặc set trong values Helm Bài 11), apply lại. Kiểm tra không còn warning `restricted` cho pod API:

```bash
kubectl apply -f deployment.yaml          # không có dòng "Warning: would violate PodSecurity"
kubectl exec -n bookstore deploy/bookstore-api -- id
# uid=10001 gid=10001 groups=10001
kubectl exec -n bookstore deploy/bookstore-api -- touch /app/x
# touch: cannot touch '/app/x': Read-only file system
```

(Image không có `id`/`touch` — ví dụ distroless — thì dùng `kubectl debug` với ephemeral container, Bài 2.)

**Bước 5 — NetworkPolicy**

```bash
kubectl apply -f netpol.yaml
kubectl get networkpolicy -n bookstore

# Pod thử nghiệm không có label api → bị chặn
kubectl run probe -n bookstore --rm -it --image=busybox:1.36 --restart=Never -- \
  sh -c "nc -zv -w 3 postgres 5432; nslookup postgres"
```

Kết quả mong đợi: `nc` timeout (bị chặn); `nslookup` thành công (DNS được phép). API vẫn hoạt động qua Ingress (`curl http://bookstore.local/api/books`) và vẫn kết nối DB.

Thử xóa `allow-dns-egress` → API báo lỗi `UnknownHostException: postgres` trong log → khôi phục.

**Bước 6 — ValidatingAdmissionPolicy**

```bash
kubectl apply -f vap.yaml
kubectl create deployment nolimit -n bookstore --image=nginx:1.27
```

Kết quả mong đợi (minh họa): `error: failed to create deployment: deployments.apps "nolimit" is forbidden: ValidatingAdmissionPolicy 'require-memory-limit' with binding 'require-memory-limit-bookstore' denied request: Mọi container phải có resources.limits.memory`.

**Bước 7 (tùy chọn) — Kyverno**

```bash
helm repo add kyverno https://kyverno.github.io/kyverno/
helm install kyverno kyverno/kyverno -n kyverno --create-namespace
kubectl apply -f kyverno-disallow-latest.yaml
kubectl run t -n bookstore --image=nginx:latest     # bị từ chối
```

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Nguyên nhân | Cách xử lý |
|-----|-------------|-----------|
| `Forbidden ... cannot list resource` | Thiếu Role/Binding hoặc sai namespace trong binding | `kubectl auth can-i --as=...`; kiểm tra `subjects[].namespace` của SA |
| `cannot change roleRef` | `roleRef` bất biến | Xóa và tạo lại binding |
| Pod không được tạo sau khi bật PSA | Vi phạm mức enforce | `kubectl describe rs`, xem event; sửa securityContext |
| `container has runAsNonRoot and image has non-numeric user` | USER dạng tên | Dùng UID số |
| App lỗi ghi file khi `readOnlyRootFilesystem` | Ghi vào `/tmp`, thư mục log | Mount `emptyDir` vào chỗ cần ghi |
| Mọi thứ timeout sau default-deny | Quên cho phép DNS egress | Policy `allow-dns-egress` |
| NetworkPolicy "không có tác dụng" | CNI không hỗ trợ | Dùng Calico/Cilium hoặc kind mới |
| Dùng `cluster-admin` cho CI | Tiện | SA riêng, Role theo namespace; GitOps để CI không cần quyền cluster (Bài 14) |

**Best practices:**
- Least privilege: Role theo namespace thay vì ClusterRoleBinding; không dùng wildcard `*`; review định kỳ (`kubectl auth can-i --list`, công cụ như rbac-tool).
- Người dùng qua OIDC + group; cert x509 chỉ cho break-glass, hạn ngắn.
- Mỗi app một ServiceAccount; `automountServiceAccountToken: false` trừ khi cần.
- Namespace ứng dụng: `enforce: restricted` (hoặc tối thiểu `baseline` + `warn: restricted`).
- Default-deny NetworkPolicy ở mọi namespace ứng dụng, allow-list rõ ràng.
- Bật encryption at rest cho Secret, audit logging; quét image trong CI và runtime; chỉ cho phép image từ registry tin cậy, đã ký (Kyverno verifyImages).

## 💼 Câu hỏi phỏng vấn

1. Authentication và Authorization trong Kubernetes khác nhau thế nào? Kubernetes có lưu user không?
<details><summary>Đáp án</summary>

Authentication xác định danh tính (cert x509, OIDC token, ServiceAccount token, webhook); thất bại trả 401. Authorization quyết định danh tính đó được làm gì (RBAC, Node, Webhook); thất bại trả 403. Kubernetes không có object User — user/group đến từ cert hoặc nhà cung cấp danh tính bên ngoài; chỉ ServiceAccount là object trong cluster.
</details>

2. Role và ClusterRole khác nhau? Có thể dùng ClusterRole với RoleBinding không?
<details><summary>Đáp án</summary>

Role có phạm vi namespace; ClusterRole cluster-scoped, dùng cho tài nguyên cluster-scoped hoặc định nghĩa quyền tái sử dụng. RoleBinding có thể tham chiếu ClusterRole — quyền chỉ hiệu lực trong namespace của RoleBinding. Đây là cách dùng `view`/`edit`/`admin` cho từng namespace.
</details>

3. Vì sao quyền `create pods` có thể nguy hiểm như quyền đọc Secret?
<details><summary>Đáp án</summary>

Người tạo được pod có thể mount bất kỳ Secret nào trong namespace dưới dạng volume/env, hoặc chạy pod dưới ServiceAccount có quyền cao hơn rồi dùng token của nó. Vì vậy quyền tạo workload phải coi là quyền truy cập toàn bộ Secret/SA của namespace.
</details>

4. PodSecurityPolicy còn dùng được không? Pod Security Admission hoạt động thế nào?
<details><summary>Đáp án</summary>

PSP bị deprecated từ 1.21 và xóa ở 1.25. PSA là admission controller có sẵn, áp ba mức Pod Security Standards (privileged, baseline, restricted) theo label namespace với ba mode enforce/audit/warn, có thể pin version chuẩn. Nhu cầu tinh chỉnh hơn dùng Kyverno, Gatekeeper hoặc ValidatingAdmissionPolicy.
</details>

5. Kể các thiết lập securityContext quan trọng cho container ứng dụng.
<details><summary>Đáp án</summary>

`runAsNonRoot: true` + `runAsUser` số, `allowPrivilegeEscalation: false`, `capabilities.drop: [ALL]`, `readOnlyRootFilesystem: true` (kèm emptyDir cho chỗ cần ghi), `seccompProfile.type: RuntimeDefault`, không `privileged`, không host namespaces; thêm `automountServiceAccountToken: false` ở pod.
</details>

6. Giải thích NetworkPolicy default-deny và bẫy AND/OR của selector.
<details><summary>Đáp án</summary>

Policy `podSelector: {}` với `policyTypes: [Ingress, Egress]` và không có rule nào làm mọi pod trong namespace bị chặn mọi luồng; sau đó thêm policy allow-list. Trong `from`/`to`, `namespaceSelector` và `podSelector` trong cùng một phần tử là AND (pod khớp label trong namespace khớp label); hai phần tử riêng là OR (mọi pod của namespace đó hoặc pod khớp label trong namespace hiện tại). NetworkPolicy chỉ có hiệu lực khi CNI hỗ trợ.
</details>

7. ValidatingAdmissionPolicy, Kyverno và OPA Gatekeeper khác nhau thế nào?
<details><summary>Đáp án</summary>

VAP có sẵn trong Kubernetes (GA 1.30), viết bằng CEL, chạy trong API server, không cần webhook, chỉ validate. Kyverno là policy engine dạng webhook, policy viết YAML, hỗ trợ validate/mutate/generate/verify image. Gatekeeper dùng OPA với Rego, linh hoạt, phù hợp tổ chức đã dùng OPA. Có thể kết hợp: VAP cho quy tắc đơn giản, Kyverno/Gatekeeper cho nhu cầu phức tạp.
</details>

8. Token ServiceAccount thay đổi gì từ Kubernetes 1.24?
<details><summary>Đáp án</summary>

Không còn tự động tạo Secret chứa token không hết hạn cho mỗi ServiceAccount. Pod nhận token projected qua TokenRequest API: có thời hạn, gắn audience và gắn với pod (hết hiệu lực khi pod bị xóa), kubelet tự làm mới. Cần token thủ công dùng `kubectl create token`.
</details>

## 🏋️ Bài tập

**Cơ bản**
- Tạo ServiceAccount `ci-deployer` chỉ được `get/list/patch/update` Deployment trong `bookstore` và `get` pod; kiểm chứng bằng `kubectl auth can-i` và `kubectl create token` + `curl` tới API server.
- Áp `enforce: restricted` cho namespace mới `bookstore-hardened`, deploy lại `bookstore-api` vào đó cho tới khi không có lỗi.

**Trung bình**
- Viết NetworkPolicy cho phép namespace `monitoring` scrape `bookstore-api:8080/actuator/prometheus`, và chặn mọi egress ra Internet của API trừ một CIDR cụ thể (`ipBlock`).
- Viết ClusterRole aggregated (`aggregationRule`) thêm quyền đọc CRD tự định nghĩa vào `view`.

**Nâng cao**
- Chạy Postgres dưới `restricted`: đặt `runAsUser/fsGroup`, thư mục socket/`/var/run/postgresql` bằng emptyDir; ghi lại những gì cần đổi.
- Dùng Kyverno `verifyImages` chỉ cho phép image `ghcr.io/<user>/*` đã ký bằng cosign (nối tiếp Docker Bài 11).

## 🔗 Tài liệu tham khảo

- [Controlling Access to the Kubernetes API](https://kubernetes.io/docs/concepts/security/controlling-access/)
- [Authenticating](https://kubernetes.io/docs/reference/access-authn-authz/authentication/)
- [Using RBAC Authorization](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
- [Role Based Access Control Good Practices](https://kubernetes.io/docs/concepts/security/rbac-good-practices/)
- [Configure Service Accounts for Pods](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/)
- [Certificates and Certificate Signing Requests](https://kubernetes.io/docs/reference/access-authn-authz/certificate-signing-requests/)
- [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/)
- [Pod Security Admission](https://kubernetes.io/docs/concepts/security/pod-security-admission/)
- [Configure a Security Context for a Pod or Container](https://kubernetes.io/docs/tasks/configure-pod-container/security-context/)
- [Network Policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)
- [Validating Admission Policy](https://kubernetes.io/docs/reference/access-authn-authz/validating-admission-policy/)
