# Bài 8: Ingress & Gateway API ⭐

> Giai đoạn 4: Kubernetes · Cấp độ: 🟡 Trung cấp · [← Bài trước](07-storage-statefulset.md) · [Roadmap](ROADMAP.md) · [Bài sau →](09-probes-resources-autoscaling.md)

> **Bối cảnh:** tới giờ bookstore-api chỉ được gọi qua `port-forward` hoặc NodePort `30080` — không có tên miền, không HTTPS, mỗi app một cổng. [Docker bài 14](../03-docker/14-orchestration.md) đã có một manifest Ingress nhưng chưa chạy được vì kind thiếu controller. Bài này cài **ingress-nginx** lên cluster kind (dùng cổng 80/443 đã map ở bài 1), định tuyến theo host/path, bật TLS với **cert-manager**, rồi làm lại tất cả bằng **Gateway API** — chuẩn kế nhiệm của Ingress.

## 🎯 Mục tiêu

- Hiểu Ingress và Ingress Controller, IngressClass; cài ingress-nginx trên kind.
- Viết rule định tuyến theo **host** và **path** (`Prefix`, `Exact`), cấu hình **TLS** bằng Secret `kubernetes.io/tls`.
- Dùng **cert-manager**: Issuer/ClusterIssuer, Certificate, ACME Let's Encrypt (HTTP-01) và CA nội bộ cho lab.
- Nắm mô hình **Gateway API** (GatewayClass, Gateway, HTTPRoute, ReferenceGrant), phân vai trò; chia traffic canary bằng `weight`.
- So sánh Ingress và Gateway API, biết khi nào chọn cái nào.

## 🧰 Chuẩn bị

- Cluster `kind-bookstore` tạo bằng `kind-config.yaml` ở [Bài 1](01-architecture-kubectl.md) — **có `extraPortMappings` 80/443** trên node control-plane. Kiểm tra:

```bash
docker port bookstore-control-plane
# 80/tcp -> 0.0.0.0:80
# 443/tcp -> 0.0.0.0:443
# 30080/tcp -> 0.0.0.0:30080
# 6443/tcp -> 127.0.0.1:5xxxx
```

- Namespace `bookstore` với `bookstore-api` (Service `bookstore-api` port 80), `postgres` (StatefulSet), `redis` ([Bài 3](03-deployment.md)–[Bài 7](07-storage-statefulset.md)).
- `curl` và `openssl` trên máy. Tên miền lab: `bookstore.test` (TLD `.test` dành riêng cho thử nghiệm) — dùng `curl --resolve` thay vì sửa file hosts.

## 📚 Lý thuyết

### Ingress & Ingress Controller (ingress-nginx)

Service `LoadBalancer` cho mỗi app một IP/LB L4 — tốn kém và không hiểu HTTP. **Ingress** là object khai báo quy tắc **HTTP(S) L7**: host nào, path nào → Service nào, TLS ra sao. Một entrypoint chung cho nhiều app.

**Ingress chỉ là cấu hình.** Phải có **Ingress Controller** (một Deployment chạy reverse proxy: NGINX, Traefik, HAProxy, Envoy-based, controller của cloud như AWS Load Balancer Controller…) watch Ingress và tự cấu hình proxy. Kubernetes **không** cài sẵn controller nào.

```
Internet / localhost:80,443
        │
        ▼
 ┌───────────────────── node control-plane (kind, hostPort 80/443) ─────────────────────┐
 │  Pod ingress-nginx-controller  (NGINX, cấu hình sinh từ các Ingress)                  │
 └──────────┬────────────────────────────────────────────┬──────────────────────────────┘
            │ Host: bookstore.test, path /api            │ Host: bookstore.test, path /
            ▼                                            ▼
   Service bookstore-api:80                     Service bookstore-web:80
   → Pod IP trực tiếp (controller đọc EndpointSlice, không đi qua ClusterIP)
```

**IngressClass** (cluster-scoped, `spec.controller: k8s.io/ingress-nginx` với ingress-nginx) cho biết controller nào xử lý Ingress nào khi cluster chạy nhiều controller; annotation `ingressclass.kubernetes.io/is-default-class: "true"` đặt class mặc định. Ingress chọn class bằng `spec.ingressClassName: nginx` (annotation `kubernetes.io/ingress.class` là cách cũ, đã deprecated).

**Cài ingress-nginx trên kind** (theo trang Ingress của kind — manifest dành riêng cho kind dùng `hostPort` 80/443 và chỉ chạy trên node có label `ingress-ready=true`):

```bash
kubectl label node bookstore-control-plane ingress-ready=true
kubectl apply -f https://kind.sigs.k8s.io/examples/ingress/deploy-ingress-nginx.yaml
kubectl wait --namespace ingress-nginx --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller --timeout=180s
```

> ⚠️ **Tình trạng dự án ingress-nginx:** tháng 11/2025 Kubernetes SIG Network thông báo **retire** ingress-nginx — chỉ bảo trì ở mức "best effort" tới khoảng tháng 3/2026, sau đó không còn bản phát hành hay bản vá bảo mật. Bài vẫn dùng ingress-nginx vì nó là controller phổ biến nhất, rất nhiều hệ thống đang chạy và rất hay gặp khi phỏng vấn/kế thừa dự án. Với hệ thống mới, hãy chọn **Gateway API** (phần cuối bài) hoặc một Ingress controller còn được duy trì (Traefik, HAProxy, controller của cloud, các controller dựa trên Envoy/NGINX của vendor). Kiểm tra thông báo mới nhất trên kubernetes.io trước khi quyết định. **API `Ingress` (`networking.k8s.io/v1`) vẫn GA và không bị xóa** — chỉ bị "đóng băng" tính năng.

### Routing theo host/path, TLS

`k8s/ingress.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: bookstore
  namespace: bookstore
  labels:
    app.kubernetes.io/part-of: bookstore
  annotations:
    nginx.ingress.kubernetes.io/proxy-body-size: "5m"          # annotation RIÊNG của ingress-nginx
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - bookstore.test
        - api.bookstore.test
      secretName: bookstore-tls                # Secret type kubernetes.io/tls cùng namespace
  rules:
    # 1) Routing theo path trên cùng host
    - host: bookstore.test
      http:
        paths:
          - path: /api
            pathType: Prefix                   # khớp /api, /api/, /api/books ; KHÔNG khớp /apix
            backend:
              service:
                name: bookstore-api
                port:
                  name: http
          - path: /
            pathType: Prefix
            backend:
              service:
                name: bookstore-web
                port:
                  name: http
    # 2) Routing theo host
    - host: api.bookstore.test
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: bookstore-api
                port:
                  name: http
```

**pathType:**

| pathType | Khớp | Ví dụ với `path: /api` |
|---------|-----|------------------------|
| `Exact` | Đúng nguyên chuỗi (phân biệt hoa thường) | `/api` ✔, `/api/` ✘, `/api/books` ✘ |
| `Prefix` | Theo **từng phần tử** phân tách bởi `/` | `/api` ✔, `/api/books` ✔, `/apix` ✘ |
| `ImplementationSpecific` | Do controller tự hiểu (regex với ingress-nginx…) | Không portable — tránh nếu được |

Khi nhiều path cùng khớp, path **dài nhất** thắng; `Exact` ưu tiên hơn `Prefix` cùng độ dài. Host hỗ trợ wildcard một cấp: `*.bookstore.test`.

**Rewrite path:** bookstore-api phục vụ `/api/books`, nên path `/api` chuyển thẳng là đủ. Nếu app phục vụ `/books` nhưng muốn expose ở `/api/books`, ingress-nginx dùng annotation `nginx.ingress.kubernetes.io/rewrite-target` kèm path regex — tính năng riêng của controller, không có trong API Ingress chuẩn (Gateway API có filter `URLRewrite` chuẩn hóa).

**TLS:** Ingress tham chiếu Secret `kubernetes.io/tls` **cùng namespace**; có thể tạo tay bằng `kubectl create secret tls bookstore-tls --cert=tls.crt --key=tls.key` (chứng chỉ từ openssl hoặc CA công ty), nhưng nên để cert-manager quản lý (mục sau).

ingress-nginx mặc định **redirect HTTP → HTTPS** (308) cho host có TLS; Secret thiếu/sai thì controller dùng chứng chỉ giả "Kubernetes Ingress Controller Fake Certificate". Spring Boot phía sau nhận HTTP; để app biết scheme gốc là HTTPS (sinh link, redirect đúng), đặt `server.forward-headers-strategy=framework` — ingress-nginx gửi `X-Forwarded-Proto`/`X-Forwarded-For`.

### cert-manager + Let's Encrypt

Quản lý chứng chỉ thủ công thì sớm muộn cũng quên gia hạn. **cert-manager** là controller (dự án CNCF) tự xin, lưu (Secret) và **gia hạn** chứng chỉ.

```
ClusterIssuer (letsencrypt-prod / CA nội bộ)
        ▲ issuerRef
Certificate bookstore-tls  ──► CertificateRequest ──► Order/Challenge (ACME) ──► Secret bookstore-tls
        ▲ tự tạo bởi ingress-shim khi Ingress có annotation cert-manager.io/cluster-issuer
Ingress bookstore (tls.secretName: bookstore-tls)
```

Các object chính: `Issuer` (theo namespace) / `ClusterIssuer` (toàn cluster) — nguồn cấp chứng chỉ; `Certificate` — "cần chứng chỉ cho các DNS name này, lưu vào Secret X"; `CertificateRequest`, `Order`, `Challenge` — object trung gian, xem khi cấp lỗi. Cách cài đặt xem Lab bước 4.

**ClusterIssuer Let's Encrypt (HTTP-01)** — dùng khi domain thật trỏ về Ingress public:

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    # thử trước với staging: https://acme-staging-v02.api.letsencrypt.org/directory
    email: ops@example.com
    privateKeySecretRef:
      name: letsencrypt-prod-account-key
    solvers:
      - http01:
          ingress:
            ingressClassName: nginx
```

Rồi chỉ cần thêm annotation vào Ingress:

```yaml
metadata:
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
```

cert-manager thấy `tls.secretName` + annotation → tạo `Certificate` → tạo Ingress tạm cho path `/.well-known/acme-challenge/...` → Let's Encrypt xác minh → lưu Secret → gia hạn tự động trước khi hết hạn.

| Challenge | Cách xác minh | Ưu | Nhược |
|----------|---------------|----|------|
| HTTP-01 | Let's Encrypt gọi `http://<domain>/.well-known/acme-challenge/<token>` | Đơn giản | Cần cổng 80 public; không cấp wildcard |
| DNS-01 | Tạo bản ghi TXT `_acme-challenge.<domain>` qua API DNS (Route53, Cloudflare…) | Cấp được wildcard, cluster không cần public | Cần quyền API DNS |

**Trên kind (không có domain public), Let's Encrypt không xác minh được.** Lab dùng **CA nội bộ** do cert-manager tạo — cùng quy trình, khác Issuer:

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: selfsigned
spec:
  selfSigned: {}
---
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: bookstore-root-ca
  namespace: cert-manager           # secret của ClusterIssuer CA phải ở namespace của cert-manager
spec:
  isCA: true
  commonName: bookstore-root-ca
  secretName: bookstore-root-ca
  duration: 8760h                   # 1 năm
  privateKey:
    algorithm: ECDSA
    size: 256
  issuerRef:
    name: selfsigned
    kind: ClusterIssuer
    group: cert-manager.io
---
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: bookstore-ca
spec:
  ca:
    secretName: bookstore-root-ca
```

### Gateway API: Gateway, HTTPRoute (thế hệ tiếp theo của Ingress)

Ingress có những giới hạn cố hữu: chỉ HTTP(S), tính năng nâng cao (rewrite, header match, chia traffic, timeout) nằm trong **annotation riêng** của từng controller → không portable; một object gộp cả phần hạ tầng (cổng, TLS) lẫn phần ứng dụng (route) → khó phân quyền.

**Gateway API** (dự án SIG Network, các API cốt lõi **GA v1 từ Gateway API v1.0** — tháng 10/2023) tách vai trò:

```
 Infrastructure provider   ──► GatewayClass  "eg"       (loại LB/proxy: Envoy Gateway, NGINX Gateway Fabric, Istio, Cilium, cloud…)
 Cluster operator / platform ──► Gateway  "bookstore-gw"   (listener: cổng 80/443, hostname, TLS, route nào được gắn)
 App developer              ──► HTTPRoute "bookstore"     (host/path/header → Service, weight, filter)
                                     │ parentRefs
                                     ▼
                               Service bookstore-api / bookstore-web
```

| Resource | API version (kênh Standard) | Phạm vi |
|---------|----------------------------|--------|
| GatewayClass | `gateway.networking.k8s.io/v1` | Cluster |
| Gateway | `gateway.networking.k8s.io/v1` | Namespace |
| HTTPRoute | `gateway.networking.k8s.io/v1` | Namespace |
| GRPCRoute | `gateway.networking.k8s.io/v1` (từ Gateway API v1.1) | Namespace |
| ReferenceGrant | `gateway.networking.k8s.io/v1beta1` | Namespace |
| TCPRoute, UDPRoute, TLSRoute | `v1alpha2` (kênh Experimental) | Namespace |

> Gateway API **không có sẵn** trong Kubernetes: cần cài **CRD** (thường đi kèm implementation) và một **implementation** (controller). Phiên bản CRD và implementation phải tương thích — kiểm tra trang Implementations của gateway-api.sigs.k8s.io.

`k8s/gateway.yaml` (dùng Envoy Gateway — GatewayClass `eg`):

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: eg
spec:
  controllerName: gateway.envoyproxy.io/gatewayclass-controller
---
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: bookstore-gw
  namespace: bookstore
spec:
  gatewayClassName: eg
  listeners:
    - name: http
      protocol: HTTP
      port: 80
      allowedRoutes:
        namespaces:
          from: Same                  # Same | All | Selector (theo label namespace)
    - name: https
      protocol: HTTPS
      port: 443
      hostname: "bookstore.test"
      tls:
        mode: Terminate
        certificateRefs:
          - kind: Secret
            name: bookstore-tls
      allowedRoutes:
        namespaces:
          from: Same
```

`k8s/httproute.yaml`:

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: bookstore
  namespace: bookstore
  labels:
    app.kubernetes.io/part-of: bookstore
spec:
  parentRefs:
    - name: bookstore-gw
  hostnames:
    - bookstore.test
  rules:
    - matches:                        # nhiều match trong một rule = OR
        - path:
            type: PathPrefix
            value: /api
        - path:
            type: PathPrefix
            value: /actuator/info     # để lab phân biệt stable/canary
      backendRefs:
        - name: bookstore-api
          port: 80
          weight: 90                  # canary: 90% bản ổn định
        - name: bookstore-api-canary
          port: 80
          weight: 10                  # 10% bản mới
    - matches:
        - path:
            type: PathPrefix
            value: /
      backendRefs:
        - name: bookstore-web
          port: 80
```

Ngoài path, `matches` còn hỗ trợ `headers`, `queryParams`, `method` — ví dụ một rule match header `X-Canary: true` trỏ thẳng tới `bookstore-api-canary` cho beta tester. Ví dụ dưới là route redirect HTTP→HTTPS chỉ gắn vào listener `http` (khi dùng nó, route chính nên gắn `sectionName: https` để hai route không cùng khớp trên listener `http`):

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: bookstore-https-redirect
  namespace: bookstore
spec:
  parentRefs:
    - name: bookstore-gw
      sectionName: http               # gắn vào listener cụ thể
  hostnames: ["bookstore.test"]
  rules:
    - filters:
        - type: RequestRedirect
          requestRedirect:
            scheme: https
            statusCode: 301
```

**ReferenceGrant:** route/Gateway muốn tham chiếu object ở **namespace khác** (ví dụ Gateway ở namespace `infra` dùng Secret TLS ở `bookstore`, hoặc HTTPRoute trỏ Service namespace khác) thì namespace đích phải "cho phép" bằng ReferenceGrant — bảo mật mặc định mà Ingress không có.

**cert-manager với Gateway:** cert-manager có thể đọc annotation `cert-manager.io/cluster-issuer` trên **Gateway** và tạo chứng chỉ cho các listener HTTPS; tính năng này phải được bật trong cấu hình cert-manager (tùy phiên bản — xem tài liệu "Securing Gateway resources"). Cách luôn chạy được: tự tạo `Certificate` với `secretName: bookstore-tls`.

**So sánh Ingress và Gateway API:**

| Tiêu chí | Ingress | Gateway API |
|---------|---------|-------------|
| Trạng thái | GA, đóng băng tính năng | GA (v1), đang phát triển tích cực |
| Giao thức | HTTP/HTTPS | HTTP, HTTPS, gRPC (GA); TCP/UDP/TLS (experimental) |
| Phân vai trò | Một object | GatewayClass / Gateway / Route — RBAC theo vai trò |
| Tính năng nâng cao | Annotation riêng từng controller | Chuẩn: header/query match, redirect, rewrite, header modifier, mirror, **weight** |
| Chia traffic canary | Annotation riêng (ingress-nginx canary) | `backendRefs[].weight` chuẩn |
| Cross-namespace | Không kiểm soát | `allowedRoutes` + `ReferenceGrant` |
| Có sẵn trong cluster | API có sẵn, controller cài thêm | CRD + controller cài thêm |
| Hệ sinh thái | Rất rộng, nhiều tài liệu cũ | Đa số controller/mesh lớn đã hỗ trợ |

**Khi nào dùng gì:** dự án mới → Gateway API. Hệ thống đang chạy Ingress ổn định → giữ, lên kế hoạch chuyển (công cụ `ingress2gateway` của kubernetes-sigs hỗ trợ chuyển đổi manifest), đặc biệt nếu đang dùng ingress-nginx.

## 🧪 Thực hành (Lab)

**Mục tiêu:** expose bookstore qua ingress-nginx với host/path routing và HTTPS từ cert-manager; sau đó định tuyến bằng Gateway API với Envoy Gateway và chia traffic canary.

**Bước 1 — Frontend đơn giản** (để có hai backend):

```bash
kubectl create deployment bookstore-web --image=nginx:1.27-alpine --port=80
kubectl label deployment bookstore-web app.kubernetes.io/part-of=bookstore
kubectl expose deployment bookstore-web --port=80 --target-port=80 --name=bookstore-web
kubectl patch svc bookstore-web --type=json \
  -p='[{"op":"add","path":"/spec/ports/0/name","value":"http"}]'
```

**Bước 2 — Cài ingress-nginx:** chạy 3 lệnh ở mục "Cài ingress-nginx trên kind", rồi kiểm tra:

```bash
kubectl get pods -n ingress-nginx -o wide
kubectl get ingressclass
```

Kết quả: Pod `ingress-nginx-controller-...` `Running` trên `bookstore-control-plane`; IngressClass `nginx`.

**Bước 3 — Ingress HTTP (chưa TLS):** tạo `k8s/ingress.yaml` như Lý thuyết nhưng **tạm bỏ khối `tls`**.

```bash
kubectl apply -f k8s/ingress.yaml
kubectl get ingress bookstore
curl -s --resolve bookstore.test:80:127.0.0.1 http://bookstore.test/ | grep -o '<title>.*</title>'
curl -s --resolve bookstore.test:80:127.0.0.1 http://bookstore.test/api/books | head -c 200; echo
curl -s --resolve api.bookstore.test:80:127.0.0.1 http://api.bookstore.test/actuator/health; echo
curl -s -o /dev/null -w '%{http_code}\n' --resolve other.test:80:127.0.0.1 http://other.test/
```

Kết quả (minh họa): Ingress có `CLASS nginx`, `ADDRESS localhost`; bốn lệnh curl lần lượt in `<title>Welcome to nginx!</title>`, JSON danh sách sách, `{"status":"UP"}` và `404`.

`/` → nginx frontend, `/api/...` → bookstore-api, host lạ → 404 từ default backend của controller. (Nội dung `/api/books` tùy dữ liệu của bạn.)

**Bước 4 — Cài cert-manager và CA nội bộ:**

```bash
CM_VERSION=v1.16.2      # xem bản mới nhất trên trang release
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/${CM_VERSION}/cert-manager.yaml
kubectl -n cert-manager rollout status deploy/cert-manager-webhook --timeout=180s
# tạo k8s/cert-ca.yaml gồm 3 object selfsigned / bookstore-root-ca / bookstore-ca ở phần Lý thuyết
kubectl apply -f k8s/cert-ca.yaml
kubectl get clusterissuer
```

Kết quả: hai ClusterIssuer `selfsigned`, `bookstore-ca` với `READY True`. Nếu `apply` báo lỗi webhook (`failed calling webhook ... connection refused`), đợi thêm vài chục giây cho webhook sẵn sàng rồi chạy lại.

**Bước 5 — Bật TLS cho Ingress:** khôi phục khối `tls` trong `k8s/ingress.yaml` và thêm annotation `cert-manager.io/cluster-issuer: bookstore-ca`.

```bash
kubectl apply -f k8s/ingress.yaml
kubectl get certificate -n bookstore -w      # chờ READY True
kubectl describe certificate bookstore-tls -n bookstore | tail -n 5
```

Lấy CA để curl tin tưởng (thay vì `-k`):

```bash
kubectl get secret bookstore-root-ca -n cert-manager -o jsonpath='{.data.ca\.crt}' | base64 -d > bookstore-ca.crt
curl -s --cacert bookstore-ca.crt --resolve bookstore.test:443:127.0.0.1 https://bookstore.test/api/books | head -c 120; echo
curl -s -o /dev/null -w '%{http_code} -> %{redirect_url}\n' --resolve bookstore.test:80:127.0.0.1 http://bookstore.test/
```

Kết quả: HTTPS trả dữ liệu không lỗi chứng chỉ; HTTP trả `308 -> https://bookstore.test/`. Chứng chỉ do `bookstore-root-ca` cấp, thời hạn mặc định 90 ngày và được cert-manager tự gia hạn (xem `kubectl get certificate bookstore-tls -o wide`).

**Bước 6 — Cài Gateway API implementation (Envoy Gateway):** file cài đặt của Envoy Gateway bao gồm cả **CRD Gateway API**.

```bash
EG_VERSION=v1.2.0       # ví dụ — chọn bản mới nhất tương thích với phiên bản K8s của bạn
kubectl apply --server-side -f https://github.com/envoyproxy/gateway/releases/download/${EG_VERSION}/install.yaml
kubectl wait --timeout=5m -n envoy-gateway-system deployment/envoy-gateway --for=condition=Available
kubectl get crd | grep gateway.networking.k8s.io
```

Kết quả: các CRD `gatewayclasses`, `gateways`, `httproutes`, `grpcroutes`, `referencegrants`… và Deployment `envoy-gateway` Available.

**Bước 7 — Canary backend:** sao chép `k8s/api-deployment.yaml` thành `k8s/api-canary.yaml` và sửa:

- `metadata.name: bookstore-api-canary`, `replicas: 1`, image `ghcr.io/<user>/bookstore-api:1.1.0`;
- đổi label `app.kubernetes.io/instance` thành `bookstore-api-canary` ở **cả** `selector.matchLabels` và template — nhờ vậy Service `bookstore-api` (chọn `instance=bookstore-api`) **không** chọn nhầm Pod canary;
- thêm cuối file một Service `bookstore-api-canary` (port `80` → `targetPort: http`) với selector `app.kubernetes.io/name: bookstore-api`, `app.kubernetes.io/instance: bookstore-api-canary`.

Để phân biệt phản hồi, bật endpoint `/actuator/info` hiển thị một biến môi trường cho cả hai bản:

```bash
kubectl apply -f k8s/api-canary.yaml
kubectl set env deploy/bookstore-api deploy/bookstore-api-canary \n  MANAGEMENT_ENDPOINTS_WEB_EXPOSURE_INCLUDE=health,info MANAGEMENT_INFO_ENV_ENABLED=true
kubectl set env deploy/bookstore-api INFO_APP_TRACK=stable
kubectl set env deploy/bookstore-api-canary INFO_APP_TRACK=canary
kubectl rollout status deploy/bookstore-api && kubectl rollout status deploy/bookstore-api-canary
```

(Các lệnh `set env` tạo drift với file YAML — chấp nhận trong lab; sau đó hãy đưa chúng vào ConfigMap/manifest.)

**Bước 8 — Gateway + HTTPRoute:**

```bash
kubectl apply -f k8s/gateway.yaml -f k8s/httproute.yaml
kubectl get gatewayclass,gateway,httproute -n bookstore
kubectl describe httproute bookstore -n bookstore | sed -n '/Status:/,$p'
```

Kết quả (minh họa): GatewayClass `eg` có `ACCEPTED True`; Gateway `bookstore-gw` có `CLASS eg`; HTTPRoute `bookstore` có `HOSTNAMES ["bookstore.test"]`.

Phần Status của HTTPRoute có condition `Accepted: True` và `ResolvedRefs: True`. Trên kind không có LoadBalancer nên Gateway có thể chưa có `ADDRESS` và `PROGRAMMED` chưa `True` — Envoy proxy vẫn chạy; ta truy cập qua port-forward (hoặc cài cloud-provider-kind để có IP LoadBalancer).

```bash
ENVOY_SVC=$(kubectl get svc -n envoy-gateway-system \
  --selector=gateway.envoyproxy.io/owning-gateway-namespace=bookstore,gateway.envoyproxy.io/owning-gateway-name=bookstore-gw \
  -o jsonpath='{.items[0].metadata.name}')
kubectl -n envoy-gateway-system port-forward service/$ENVOY_SVC 8888:80 &    # Service Envoy do Envoy Gateway tạo
curl -s -H 'Host: bookstore.test' localhost:8888/ | grep -o '<title>.*</title>'
for i in $(seq 1 50); do curl -s -H 'Host: bookstore.test' localhost:8888/actuator/info; echo; done | sort | uniq -c
```

Kết quả: `/` trả trang nginx; vòng lặp cuối cho xấp xỉ 45 dòng `{"app":{"track":"stable"}}` và 5 dòng `{"app":{"track":"canary"}}` (phân phối ngẫu nhiên, không chính xác tuyệt đối). Lưu ý port-forward tới Service Envoy vẫn đi qua proxy Envoy nên weight được áp dụng — khác với port-forward thẳng tới Service ứng dụng.

**Bước 9 — Đổi weight không cần redeploy:** sửa `weight` thành 50/50 (hoặc 0/100 để "promote" canary), `kubectl apply -f k8s/httproute.yaml`, chạy lại vòng lặp và quan sát tỉ lệ thay đổi ngay lập tức.

**Bước 10 — Dọn dẹp tùy chọn:** giữ ingress-nginx + cert-manager cho các bài sau; có thể xóa phần Gateway: `kubectl delete -f k8s/httproute.yaml -f k8s/gateway.yaml`, `kill %1`.

## ⚠️ Lỗi thường gặp & Best practices

- **Tạo Ingress nhưng không có controller / sai `ingressClassName`** → Ingress không có `ADDRESS`, không có gì xảy ra. Kiểm tra `kubectl get ingressclass` và log controller.
- **Cổng 80/443 không map khi tạo cluster kind** → phải tạo lại cluster với `extraPortMappings`.
- **Service port tên `http` không tồn tại** → 503 từ controller. `kubectl describe ingress` hiện backend `<error: endpoints not found>`.
- **Lạm dụng annotation riêng của controller** → khóa chặt vào ingress-nginx, khó chuyển. Ưu tiên tính năng chuẩn (Gateway API).
- **Dùng Let's Encrypt production khi thử nghiệm** → dính rate limit. Thử với `letsencrypt-staging` trước.
- **Secret TLS khác namespace với Ingress** → không dùng được (Ingress chỉ đọc Secret cùng namespace).
- **Quên `X-Forwarded-*`** → Spring sinh link `http://` sau HTTPS; đặt `server.forward-headers-strategy=framework`.
- **HTTP-01 sau firewall/không public** → challenge thất bại; dùng DNS-01.
- **CRD Gateway API lệch phiên bản với implementation** → route không được Accepted. Cài CRD theo đúng hướng dẫn của implementation.
- Best practice: một entrypoint L7 cho cluster, TLS tự động với cert-manager, HSTS khi đã chắc chắn HTTPS; NetworkPolicy chỉ cho phép namespace controller vào app (bài 4, 12); theo dõi vòng đời dự án controller bạn dùng.

## 💼 Câu hỏi phỏng vấn

1. Ingress và Ingress Controller khác nhau thế nào?
<details><summary>Đáp án</summary>

Ingress là API object khai báo quy tắc định tuyến HTTP(S) (host, path, TLS → Service). Ingress Controller là phần mềm chạy trong cluster (NGINX, Traefik, HAProxy, controller của cloud…) watch Ingress và cấu hình reverse proxy/LB tương ứng. Không có controller thì Ingress không có tác dụng; Kubernetes không cài sẵn controller.
</details>

2. `pathType: Prefix` với `/api` có khớp `/apiv2` không?
<details><summary>Đáp án</summary>

Không. Prefix so khớp theo từng phần tử path tách bởi `/`: `/api` khớp `/api`, `/api/`, `/api/books` nhưng không khớp `/apiv2`. Exact yêu cầu khớp nguyên chuỗi. ImplementationSpecific phụ thuộc controller.
</details>

3. cert-manager cấp chứng chỉ Let's Encrypt cho Ingress như thế nào?
<details><summary>Đáp án</summary>

Tạo ClusterIssuer ACME trỏ tới Let's Encrypt với solver HTTP-01 hoặc DNS-01. Thêm annotation `cert-manager.io/cluster-issuer` và khối `tls` (hosts + secretName) vào Ingress. Ingress-shim tạo Certificate; cert-manager tạo Order/Challenge, phục vụ token qua Ingress tạm (HTTP-01) hoặc bản ghi TXT (DNS-01), Let's Encrypt xác minh và cấp chứng chỉ, cert-manager lưu vào Secret và tự gia hạn trước hạn.
</details>

4. HTTP-01 và DNS-01 khác nhau thế nào?
<details><summary>Đáp án</summary>

HTTP-01 xác minh qua URL `/.well-known/acme-challenge/` trên cổng 80 public — đơn giản nhưng cần truy cập từ Internet và không cấp wildcard. DNS-01 xác minh bằng bản ghi TXT, cần quyền API của nhà cung cấp DNS, cấp được wildcard và hoạt động cho cluster nội bộ.
</details>

5. Gateway API giải quyết những hạn chế nào của Ingress?
<details><summary>Đáp án</summary>

Tách vai trò (GatewayClass cho provider, Gateway cho platform team, Route cho dev) giúp phân quyền RBAC; tính năng nâng cao chuẩn hóa trong spec thay vì annotation riêng (header match, redirect, rewrite, mirror, chia traffic theo weight); hỗ trợ nhiều giao thức (gRPC GA, TCP/UDP/TLS experimental); kiểm soát cross-namespace bằng allowedRoutes và ReferenceGrant; status phong phú hơn.
</details>

6. Mô tả GatewayClass, Gateway, HTTPRoute.
<details><summary>Đáp án</summary>

GatewayClass (cluster-scoped): loại gateway và controller triển khai (`controllerName`). Gateway (namespace): một instance điểm vào traffic với listener (port, protocol, hostname, TLS, allowedRoutes). HTTPRoute (namespace): quy tắc định tuyến HTTP gắn vào Gateway qua `parentRefs`, gồm hostnames, matches (path/header/query/method), filters, backendRefs (có weight).
</details>

7. Làm canary 10% bằng Gateway API thế nào? So với ingress-nginx?
<details><summary>Đáp án</summary>

Trong HTTPRoute, đặt hai `backendRefs` tới Service stable (weight 90) và Service canary (weight 10); đổi weight để tăng dần. Có thể thêm rule match header để tester luôn vào canary. Với ingress-nginx phải tạo Ingress thứ hai có annotation `nginx.ingress.kubernetes.io/canary: "true"` và `canary-weight` — tính năng riêng của controller, không portable.
</details>

8. ReferenceGrant dùng để làm gì?
<details><summary>Đáp án</summary>

Cho phép một object ở namespace khác tham chiếu tới object trong namespace của mình (ví dụ HTTPRoute ở `bookstore` trỏ Service ở `shared`, hoặc Gateway ở `infra` dùng Secret TLS ở `bookstore`). Namespace đích phải chủ động cấp ReferenceGrant, tránh việc một namespace tùy ý dùng Secret/Service của namespace khác.
</details>

## 🏋️ Bài tập

**Cơ bản**
- Thêm rule `Exact` cho `/healthz` trỏ tới bookstore-api `/actuator/health` (gợi ý: cần rewrite — thử annotation của ingress-nginx, rồi làm lại bằng filter `URLRewrite` của HTTPRoute).
- Tạo Certificate thủ công (không qua annotation) cho `admin.bookstore.test` dùng `bookstore-ca`, kiểm tra Secret được sinh ra và ngày hết hạn.

**Trung bình**
- Bật listener HTTPS trên Gateway với Secret `bookstore-tls`, port-forward cổng 443 của Envoy service, gọi bằng `curl --cacert bookstore-ca.crt --resolve bookstore.test:8443:127.0.0.1 https://bookstore.test:8443/` và giải thích các vấn đề Host/SNI gặp phải (nếu có).
- Dùng ingress-nginx canary annotation để chia 20% traffic `/api` sang `bookstore-api-canary`; so sánh độ dài/độ rõ ràng với HTTPRoute.

**Nâng cao**
- Chuyển Gateway sang namespace `infra` (do platform team quản lý), cấu hình `allowedRoutes.namespaces.from: Selector` chỉ nhận route từ namespace có label `app.kubernetes.io/part-of=bookstore`, và dùng ReferenceGrant để Gateway đọc Secret TLS ở namespace `bookstore` (hoặc đặt Secret ở `infra`).
- Dùng công cụ `ingress2gateway` (kubernetes-sigs) chuyển `k8s/ingress.yaml` sang Gateway API; so sánh với HTTPRoute tự viết, liệt kê annotation nào không chuyển được.

## 🔗 Tài liệu tham khảo

- [Kubernetes – Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)
- [Kubernetes – Ingress Controllers](https://kubernetes.io/docs/concepts/services-networking/ingress-controllers/)
- [Kubernetes – Gateway API (concept)](https://kubernetes.io/docs/concepts/services-networking/gateway/)
- [kind – Ingress](https://kind.sigs.k8s.io/docs/user/ingress/)
- [Gateway API – Documentation](https://gateway-api.sigs.k8s.io/)
- [Gateway API – HTTP routing guide](https://gateway-api.sigs.k8s.io/guides/http-routing/)
- [Gateway API – Traffic splitting guide](https://gateway-api.sigs.k8s.io/guides/traffic-splitting/)
- [Gateway API – Implementations](https://gateway-api.sigs.k8s.io/implementations/)
- [cert-manager – Installation (kubectl apply)](https://cert-manager.io/docs/installation/kubectl/)
- [cert-manager – ACME Issuer](https://cert-manager.io/docs/configuration/acme/)
- [cert-manager – Securing Ingress Resources](https://cert-manager.io/docs/usage/ingress/)
- [cert-manager – CA Issuer](https://cert-manager.io/docs/configuration/ca/)
- [Envoy Gateway – Quickstart](https://gateway.envoyproxy.io/docs/tasks/quickstart/)

← Quay lại [Roadmap](ROADMAP.md) · [README](../README.md)
