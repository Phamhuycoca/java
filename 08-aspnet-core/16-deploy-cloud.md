# Bài 16: Deploy to Cloud 🏆

> Giai đoạn C#-2: ASP.NET Core Backend · [← Bài trước](15-container-cicd.md) · [Roadmap](ROADMAP.md)

> **Project xuyên suốt – BookstoreApi:** sau [bài 15](15-container-cicd.md), mỗi lần push lên `main` thì CI đẩy hai image lên GHCR: `bookstore-api` và `bookstore-api-migrator`. Bài cuối đưa chúng lên môi trường thật: chọn nền tảng, cấu hình và secret an toàn, chạy migration đúng lúc, tắt máy êm, đứng sau proxy đúng cách. Kết thúc bằng một **checklist production** và lời khuyên về việc khi nào nên tách project thành nhiều tầng.

## 🎯 Mục tiêu

- So sánh **Azure Container Apps**, **App Service**, **Kubernetes** và VM; chọn nền tảng theo quy mô đội và hệ thống.
- Deploy BookstoreApi lên **Azure Container Apps** bằng `az` CLI: secret, Key Vault, managed identity, scale rule.
- Deploy lên **Kubernetes**: Deployment, Service, Ingress, probe, ConfigMap/Secret, HPA, security context.
- Ánh xạ cấu hình ASP.NET Core sang biến môi trường (quy ước `__`).
- Chạy **migration bundle** như một bước riêng trước khi rollout.
- Làm đúng **graceful shutdown** và **forwarded headers** khi chạy sau proxy.
- Có checklist production và biết **khi nào** tách Clean Architecture nhiều project.

## 🧰 Chuẩn bị

**Trạng thái BookstoreApi trước bài này** (sau [bài 15](15-container-cicd.md)): solution `src/BookstoreApi` + `tests/BookstoreApi.Tests`. Dockerfile multi-stage chạy non-root (UID `1654`, cổng `8080`). Image `ghcr.io/<owner>/bookstore-api` và `ghcr.io/<owner>/bookstore-api-migrator` (migration bundle) được GitHub Actions đẩy lên GHCR với tag là commit SHA. `compose.yaml` chạy được toàn bộ hệ thống ở local. App có `/health/live`, `/health/ready`, log JSON (Serilog), OpenTelemetry qua `OTEL_EXPORTER_OTLP_ENDPOINT`. Cấu hình: `ConnectionStrings:Bookstore`, `RabbitMq:Uri`, `Smtp:*`, `Storage:*`, `Jwt:*`, `Shipping:*`, `ConnectionStrings:Redis`.

Kiến thức nên ôn: [Kubernetes: Deployment](../04-kubernetes/03-deployment.md), [ConfigMap & Secret](../04-kubernetes/05-configmap-secret.md), [Probes, Resources & Autoscaling](../04-kubernetes/09-probes-resources-autoscaling.md), [Helm](../04-kubernetes/11-helm.md).

> ☕ **So với Spring:** quy trình giống hệt [Spring bài 17](../02-spring-boot/17-deploy-to-cloud.md): image + biến môi trường + probe. Khác biệt nằm ở chi tiết. Spring dùng `SPRING_DATASOURCE_URL` (relaxed binding), ASP.NET Core dùng `ConnectionStrings__Bookstore` (dấu `__` thay cho `:`). Actuator `/actuator/health/liveness` tương ứng với `/health/live`. Flyway/Liquibase chạy lúc startup tương ứng với migration bundle chạy như một Job riêng.

---

## 📚 Lý thuyết

### 1. Chọn nền tảng

| | Azure App Service | **Azure Container Apps** | Kubernetes (AKS/EKS/GKE/tự dựng) | VM + Docker Compose |
|---|---|---|---|---|
| Đơn vị deploy | Code hoặc container | Container | Container | Container |
| Bạn phải vận hành | Gần như không | Gần như không | Cluster, node, ingress, nâng cấp | Mọi thứ |
| Scale | Theo plan, rule CPU/RAM | Tự động, **về 0**, theo HTTP / queue (KEDA) | HPA, KEDA, tùy ý | Thủ công |
| Background worker, job | WebJobs | Container Apps **Jobs** | Job / CronJob | cron |
| Linh hoạt | Thấp | Trung bình | Cao nhất | Cao nhưng thủ công |
| Hợp với | 1–vài web app đơn giản | **Đội nhỏ–vừa, vài service** | Nhiều service, đội có người vận hành K8s | Demo, ngân sách rất nhỏ |

Lời khuyên thực tế: đội chưa có ai chuyên vận hành Kubernetes thì bắt đầu với **Container Apps** (hoặc AWS App Runner / ECS Fargate, Google Cloud Run). Image và cấu hình giống nhau, nên sau này chuyển sang K8s không phải viết lại app.

### 2. Cấu hình: từ `appsettings.json` đến biến môi trường

ASP.NET Core đọc cấu hình theo thứ tự (nguồn sau ghi đè nguồn trước): `appsettings.json` → `appsettings.{Environment}.json` → user-secrets (chỉ Development) → **biến môi trường** → command line ([bài 1](01-aspnet-core-hosting.md)).

```
 appsettings.json                          Biến môi trường
 ─────────────────                         ────────────────────────────────────
 "ConnectionStrings": {                    ConnectionStrings__Bookstore=Host=...
   "Bookstore": "..." }
 "Jwt": { "SigningKey": "..." }            Jwt__SigningKey=...
 "Cors": { "Origins": [ "a", "b" ] }       Cors__Origins__0=a   Cors__Origins__1=b
```

Quy tắc:
- `:` → `__` (hai dấu gạch dưới). Mảng dùng chỉ số `__0`, `__1`.
- `ASPNETCORE_ENVIRONMENT=Production`: không có user-secrets, không có developer exception page.
- **Không** đưa secret vào `appsettings.Production.json` hay vào image. Secret đến từ secret store của nền tảng (Key Vault, K8s Secret, AWS Secrets Manager) dưới dạng biến môi trường hoặc file.

### 3. Secret và managed identity

```
 ┌──────────────┐  managed identity   ┌────────────┐
 │ BookstoreApi │ ──────────────────► │ Key Vault  │  jwt-signing-key, db-password, shipping-api-key
 └──────┬───────┘   (không password)  └────────────┘
        │ managed identity (Entra ID token)
        ▼
 ┌─────────────────────────────┐
 │ Azure Database for PostgreSQL│
 └─────────────────────────────┘
```

**Managed identity**: nền tảng cấp cho container một danh tính, và app dùng danh tính đó để lấy token truy cập Key Vault, Storage, thậm chí PostgreSQL. Không còn password nào nằm trong cấu hình. Có hai cách đưa secret từ Key Vault vào app:
1. **Nền tảng tham chiếu** (Container Apps `keyvaultref:`, App Service Key Vault references, K8s CSI Secrets Store): app chỉ thấy biến môi trường, code không đổi. ✅ Đơn giản nhất.
2. **App tự đọc** bằng `builder.Configuration.AddAzureKeyVault(uri, new DefaultAzureCredential())`: linh hoạt hơn, nhưng app phụ thuộc SDK Azure.

### 4. Migration lúc deploy

```
 CI: build & push image :sha
          │
          ▼
 ① chạy migrator:sha (Job, 1 lần) ──✗ lỗi──► DỪNG, không rollout, phiên bản cũ vẫn chạy
          │ ✓
          ▼
 ② rollout bookstore-api:sha (rolling update, từng pod một)
```

Vì trong lúc rolling update, **phiên bản cũ và mới chạy cùng lúc** trên cùng một database, migration phải **tương thích ngược** (expand → contract):

| Thay đổi | Cách an toàn |
|---|---|
| Thêm cột | Cho phép null hoặc có default → deploy |
| Đổi tên cột | ① thêm cột mới + ghi cả hai ② backfill ③ code mới chỉ đọc cột mới ④ release sau mới xóa cột cũ |
| Xóa cột | Code mới ngừng dùng → release **sau** mới xóa |
| Thêm index trên bảng lớn | `CREATE INDEX CONCURRENTLY` (raw SQL trong migration, `suppressTransaction: true`), xem [chuyên đề Index](../05-database-index/10-index-maintenance.md) |

### 5. Graceful shutdown

```
 K8s gửi SIGTERM ──► pod bị gỡ khỏi Service endpoints (song song, mất vài giây)
       │
       ▼
 preStop sleep 5s       ← chờ load balancer cập nhật, tránh request mới bị 502
       │
       ▼
 Host: ngừng nhận request mới ─► chờ request đang chạy + BackgroundService dừng
       │                          (tối đa HostOptions.ShutdownTimeout)
       ▼
 process thoát          ← phải xong trước terminationGracePeriodSeconds, nếu không bị SIGKILL
```

- `HostOptions.ShutdownTimeout` (mặc định 30 s) < `terminationGracePeriodSeconds` (mặc định 30 s) − preStop. Ví dụ: 5 + 25 < 40.
- Mọi `BackgroundService` (outbox relay, RabbitMQ consumer ở [bài 11](11-background-messaging.md)) phải tôn trọng `stoppingToken`.
- Image chiseled **không có shell**, nên `preStop: exec: ["sleep","5"]` không chạy được. Dùng action `sleep` có sẵn của Kubernetes (GA từ 1.32).

### 6. Đứng sau proxy: forwarded headers

```
 client 203.0.113.7 ──HTTPS──► Ingress / LB (TLS termination) ──HTTP──► pod 10.1.2.3:8080
                                   thêm X-Forwarded-For: 203.0.113.7
                                        X-Forwarded-Proto: https
```

Không cấu hình gì thì app thấy `RemoteIpAddress` = IP của proxy và `Request.Scheme` = `http`. Hậu quả: rate limit theo IP gộp mọi user ([bài 9](09-caching-rate-limit.md)), link sinh ra là `http://`, `UseHttpsRedirection` tạo vòng lặp redirect.

```csharp
builder.Services.Configure<ForwardedHeadersOptions>(o =>
{
    o.ForwardedHeaders = ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto;
    o.KnownIPNetworks.Add(System.Net.IPNetwork.Parse("10.0.0.0/8"));   // CHỈ tin proxy trong mạng nội bộ
    // .NET 8/9: o.KnownNetworks.Add(new IPNetwork(IPAddress.Parse("10.0.0.0"), 8));
});

app.UseForwardedHeaders();     // ĐẦU TIÊN trong pipeline
```

Cách ngắn hơn: đặt biến môi trường `ASPNETCORE_FORWARDEDHEADERS_ENABLED=true`. Cách này tin **mọi** nguồn gửi header, nên chỉ dùng khi chắc chắn pod chỉ nhận traffic qua proxy (ví dụ Container Apps, App Service).

TLS kết thúc ở ingress/LB, nên app trong container chỉ nghe HTTP 8080. Không cần mount certificate vào container.

### 7. Tài nguyên và .NET trong container

- .NET đọc giới hạn CPU/RAM từ cgroup: `Environment.ProcessorCount` và GC heap tự điều chỉnh theo `resources.limits`.
- Luôn đặt **memory limit**. Không có limit, GC tưởng có cả RAM của node.
- Server GC (mặc định cho ASP.NET Core) từ .NET 9 bật **DATAS**, tự co giãn heap theo tải, nên thường không cần chỉnh. Pod rất nhỏ (≤ 1 CPU, RAM ít) có thể cân nhắc Workstation GC (`DOTNET_gcServer=0`), nhưng hãy đo trước khi đổi.
- Request CPU quá thấp làm startup chậm (JIT), dẫn đến liveness probe giết pod trước khi kịp sẵn sàng. Dùng `startupProbe`.

---

## 🛠️ Áp dụng vào BookstoreApi

| File | Thay đổi |
|------|----------|
| `src/BookstoreApi/Program.cs` | + `ForwardedHeadersOptions`, `UseForwardedHeaders()` đầu pipeline; `HostOptions.ShutdownTimeout = 25s` |
| `deploy/azure/deploy.sh` | **Mới**: tạo/cập nhật Container Apps, chạy migration job |
| `deploy/k8s/*.yaml` | **Mới**: namespace, configmap, secret (mẫu), migrate-job, deployment, service, ingress, hpa |
| `.github/workflows/ci.yml` | + job `deploy` (sau `build-push`, môi trường `production` cần duyệt) |

**1. `Program.cs`:**

```csharp
using Microsoft.AspNetCore.HttpOverrides;

builder.Services.Configure<ForwardedHeadersOptions>(o =>
{
    o.ForwardedHeaders = ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto;
    foreach (var cidr in builder.Configuration.GetSection("ForwardedHeaders:KnownNetworks").Get<string[]>() ?? [])
        o.KnownIPNetworks.Add(System.Net.IPNetwork.Parse(cidr));
});
builder.Services.Configure<HostOptions>(o => o.ShutdownTimeout = TimeSpan.FromSeconds(25));

var app = builder.Build();
app.UseForwardedHeaders();          // trước UseExceptionHandler, UseRateLimiter, ...
app.UseExceptionHandler();
// ... phần còn lại như các bài trước
```

**2. Azure Container Apps** (`deploy/azure/deploy.sh`):

```bash
#!/usr/bin/env bash
set -euo pipefail
RG=rg-bookstore; LOC=southeastasia; ENV=bookstore-env; KV=kv-bookstore
TAG=${1:?usage: deploy.sh <image-tag>}
IMG=ghcr.io/<owner>/bookstore-api:$TAG
MIG=ghcr.io/<owner>/bookstore-api-migrator:$TAG

# (chạy 1 lần) môi trường + Key Vault đã tạo sẵn: az group create / az containerapp env create / az keyvault create
KVURI=https://$KV.vault.azure.net/secrets

# ① Migration job (Manual trigger) — tạo nếu chưa có, cập nhật image, chạy và chờ
az containerapp job create -n bookstore-migrate -g $RG --environment $ENV \
  --trigger-type Manual --replica-timeout 600 --replica-retry-limit 0 \
  --image $MIG --mi-system-assigned \
  --secrets "db-conn=keyvaultref:$KVURI/db-conn,identityref:system" \
  --env-vars "ConnectionStrings__Bookstore=secretref:db-conn" 2>/dev/null \
|| az containerapp job update -n bookstore-migrate -g $RG --image $MIG

EXEC=$(az containerapp job start -n bookstore-migrate -g $RG --query name -o tsv)
echo "Migration execution: $EXEC"
# chờ đến khi Succeeded / Failed (rút gọn)
until STATUS=$(az containerapp job execution show -n bookstore-migrate -g $RG \
        --job-execution-name "$EXEC" --query properties.status -o tsv) \
      && [[ "$STATUS" != "Running" && "$STATUS" != "Processing" ]]; do sleep 5; done
[[ "$STATUS" == "Succeeded" ]] || { echo "Migration failed: $STATUS"; exit 1; }

# ② API
az containerapp update -n bookstore-api -g $RG --image $IMG \
  --set-env-vars ASPNETCORE_ENVIRONMENT=Production ASPNETCORE_FORWARDEDHEADERS_ENABLED=true \
    "ConnectionStrings__Bookstore=secretref:db-conn" "Jwt__SigningKey=secretref:jwt-key" \
    "Shipping__ApiKey=secretref:shipping-key" OTEL_SERVICE_NAME=bookstore-api
```

Lần tạo đầu tiên của `bookstore-api` (một lần, trước script):

```bash
az containerapp create -n bookstore-api -g $RG --environment $ENV \
  --image $IMG --target-port 8080 --ingress external \
  --min-replicas 1 --max-replicas 5 \
  --scale-rule-name http --scale-rule-type http --scale-rule-http-concurrency 50 \
  --mi-system-assigned \
  --secrets "db-conn=keyvaultref:$KVURI/db-conn,identityref:system" \
            "jwt-key=keyvaultref:$KVURI/jwt-key,identityref:system" \
            "shipping-key=keyvaultref:$KVURI/shipping-key,identityref:system"
# rồi cấp quyền "Key Vault Secrets User" cho identity của app trên Key Vault
```

- `--min-replicas 1`: API có RabbitMQ consumer và outbox relay chạy nền, nên **không** scale về 0.
- Probe cấu hình trong YAML của Container App (`az containerapp update --yaml`): liveness `/health/live`, readiness `/health/ready`, cổng 8080.
- Ảnh bìa sách: `Storage__Provider=S3` (hoặc Azure Blob). Container là ephemeral, không dùng `LocalFileStorage` trong production.

**3. Kubernetes** (`deploy/k8s/`):

```yaml
# configmap.yaml — cấu hình không bí mật
apiVersion: v1
kind: ConfigMap
metadata: { name: bookstore-config, namespace: bookstore }
data:
  ASPNETCORE_ENVIRONMENT: Production
  RabbitMq__Uri: amqp://rabbitmq.infra.svc:5672
  ConnectionStrings__Redis: redis.infra.svc:6379
  Storage__Provider: S3
  Shipping__BaseUrl: https://shipping.example.com/
  OTEL_EXPORTER_OTLP_ENDPOINT: http://otel-collector.observability.svc:4317
  OTEL_SERVICE_NAME: bookstore-api
  ForwardedHeaders__KnownNetworks__0: 10.0.0.0/8
---
# secret.yaml — CHỈ là mẫu; giá trị thật tạo bằng External Secrets / Sealed Secrets / CSI driver, không commit
apiVersion: v1
kind: Secret
metadata: { name: bookstore-secrets, namespace: bookstore }
type: Opaque
stringData:
  ConnectionStrings__Bookstore: "Host=postgres;Database=bookstore;Username=app;Password=CHANGE_ME"
  Jwt__SigningKey: "CHANGE_ME_AT_LEAST_32_CHARACTERS_LONG"
  Shipping__ApiKey: "CHANGE_ME"
```

```yaml
# migrate-job.yaml — chạy trước mỗi rollout (CI thay :TAG)
apiVersion: batch/v1
kind: Job
metadata: { name: bookstore-migrate-TAG, namespace: bookstore }
spec:
  backoffLimit: 0
  ttlSecondsAfterFinished: 3600
  template:
    spec:
      restartPolicy: Never
      securityContext: { runAsNonRoot: true, runAsUser: 1654 }
      containers:
        - name: migrate
          image: ghcr.io/<owner>/bookstore-api-migrator:TAG
          envFrom:
            - secretRef: { name: bookstore-secrets }
```

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: bookstore-api, namespace: bookstore }
spec:
  replicas: 2
  selector: { matchLabels: { app: bookstore-api } }
  strategy:
    rollingUpdate: { maxUnavailable: 0, maxSurge: 1 }        # luôn đủ pod phục vụ trong lúc rollout
  template:
    metadata: { labels: { app: bookstore-api } }
    spec:
      terminationGracePeriodSeconds: 40
      securityContext:
        runAsNonRoot: true
        runAsUser: 1654                                       # UID của user app trong image .NET
        seccompProfile: { type: RuntimeDefault }
      containers:
        - name: api
          image: ghcr.io/<owner>/bookstore-api:TAG
          ports: [{ containerPort: 8080, name: http }]
          envFrom:
            - configMapRef: { name: bookstore-config }
            - secretRef: { name: bookstore-secrets }
          resources:
            requests: { cpu: 250m, memory: 256Mi }
            limits: { memory: 512Mi }                         # luôn có memory limit; CPU limit tùy chính sách
          startupProbe:
            httpGet: { path: /health/live, port: http }
            periodSeconds: 2
            failureThreshold: 30                              # cho tối đa 60s để khởi động
          livenessProbe:
            httpGet: { path: /health/live, port: http }       # chỉ "process còn sống", KHÔNG check DB
            periodSeconds: 10
          readinessProbe:
            httpGet: { path: /health/ready, port: http }      # DB, RabbitMQ sẵn sàng mới nhận traffic
            periodSeconds: 5
          lifecycle:
            preStop:
              sleep: { seconds: 5 }                           # image chiseled không có shell
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities: { drop: ["ALL"] }
          volumeMounts:
            - { name: tmp, mountPath: /tmp }                  # .NET cần /tmp ghi được
      volumes:
        - name: tmp
          emptyDir: {}
```

```yaml
# service.yaml + ingress.yaml + hpa.yaml
apiVersion: v1
kind: Service
metadata: { name: bookstore-api, namespace: bookstore }
spec:
  selector: { app: bookstore-api }
  ports: [{ port: 80, targetPort: http }]
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: bookstore-api
  namespace: bookstore
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt
spec:
  ingressClassName: nginx
  tls: [{ hosts: [api.bookstore.example], secretName: bookstore-tls }]
  rules:
    - host: api.bookstore.example
      http:
        paths:
          - path: /
            pathType: Prefix
            backend: { service: { name: bookstore-api, port: { number: 80 } } }
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata: { name: bookstore-api, namespace: bookstore }
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: bookstore-api }
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource: { name: cpu, target: { type: Utilization, averageUtilization: 70 } }
```

Thứ tự deploy (trong CI):

```bash
TAG=$GITHUB_SHA
sed "s/TAG/$TAG/g" deploy/k8s/migrate-job.yaml | kubectl apply -f -
kubectl -n bookstore wait --for=condition=complete --timeout=10m job/bookstore-migrate-$TAG \
  || { kubectl -n bookstore logs job/bookstore-migrate-$TAG; exit 1; }
kubectl -n bookstore set image deployment/bookstore-api api=ghcr.io/<owner>/bookstore-api:$TAG
kubectl -n bookstore rollout status deployment/bookstore-api --timeout=5m \
  || { kubectl -n bookstore rollout undo deployment/bookstore-api; exit 1; }
```

Khi số manifest tăng lên và cần nhiều môi trường (staging, prod), đóng gói thành **Helm chart** ([K8s bài 11](../04-kubernetes/11-helm.md)). Migration job thành hook `pre-install,pre-upgrade`. Bước tiếp theo nữa là GitOps với Argo CD ([K8s bài 14](../04-kubernetes/14-gitops-cicd.md)).

**4. Job deploy trong GitHub Actions** (nối vào workflow bài 15):

```yaml
  deploy:
    needs: build-push
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    environment: production            # cấu hình "required reviewers" để duyệt tay trước khi chạy
    permissions: { id-token: write, contents: read }
    steps:
      - uses: actions/checkout@v4
      - uses: azure/login@v2           # OIDC federated credential, không lưu client secret
        with:
          client-id: ${{ secrets.AZURE_CLIENT_ID }}
          tenant-id: ${{ secrets.AZURE_TENANT_ID }}
          subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}
      - run: ./deploy/azure/deploy.sh ${{ github.sha }}
```

### ✅ Checklist production

| Nhóm | Mục |
|---|---|
| **Cấu hình** | `ASPNETCORE_ENVIRONMENT=Production`; không secret trong image/git; options được `ValidateOnStart` ([bài 1](01-aspnet-core-hosting.md)) |
| **Bảo mật** | Non-root, read-only filesystem; HTTPS ở ingress + HSTS; CORS chỉ cho origin thật; JWT key ≥ 256 bit, xoay vòng được; Swagger/Scalar tắt hoặc có auth; header bảo mật |
| **Dữ liệu** | Migration chạy bằng job, tương thích ngược; backup PostgreSQL tự động + **đã thử restore**; connection pool phù hợp số replica × `Max Pool Size` |
| **Độ tin cậy** | ≥ 2 replica; liveness không phụ thuộc DB; readiness có DB/broker; graceful shutdown; resilience cho HTTP ngoài ([bài 10](10-httpclient-resilience.md)); outbox cho message ([bài 11](11-background-messaging.md)) |
| **Hiệu năng** | Resource request/limit; cache ([bài 9](09-caching-rate-limit.md)); rate limit; đã load test |
| **Quan sát** | Log JSON có trace id; trace/metric về OpenTelemetry backend; **alert** cho 5xx, p99 latency, circuit breaker mở, queue tồn đọng ([bài 14](14-logging-observability.md)) |
| **Vận hành** | Rollback được (image tag bất biến = SHA); runbook cho sự cố thường gặp; môi trường staging giống production |
| **Đa replica** | Không lưu file/state trong container; Data Protection keys dùng chung (Redis/Blob) nếu có cookie/antiforgery; Hangfire/job định kỳ không chạy trùng |

---

## 🧱 Khi nào tách nhiều project / Clean Architecture?

BookstoreApi là **một project** chia thư mục theo feature (`Features/Books`, `Features/Orders`…) và `Infrastructure/`. Với một API cỡ này, đó là lựa chọn đúng: ít thủ tục, dễ tìm code, mỗi feature tự chứa.

```
 Một project, theo feature (hiện tại)        Clean Architecture, nhiều project
 ──────────────────────────────────          ──────────────────────────────────
 BookstoreApi/                                Bookstore.Domain/          (entity, rule; không phụ thuộc gì)
   Features/Books/...                         Bookstore.Application/     (use case, interface)
   Features/Orders/...                        Bookstore.Infrastructure/  (EF Core, RabbitMQ, HTTP client)
   Infrastructure/...                         Bookstore.Api/             (endpoint, DI)
```

| Dấu hiệu nên tách | Dấu hiệu chưa cần |
|---|---|
| Domain có nhiều quy tắc phức tạp, cần test độc lập hoàn toàn với hạ tầng | Phần lớn là CRUD + vài quy tắc |
| Nhiều "đầu vào" dùng chung logic (API, worker riêng, CLI, gRPC) | Chỉ một API |
| Đội lớn, cần compiler **cấm** tầng Domain tham chiếu EF Core | Đội 1–5 người, review code là đủ |
| Một phần sẽ tách thành service riêng | Chưa có kế hoạch đó |

Tách sớm quá thì mỗi tính năng phải sửa 4 project, có thêm hàng chục interface chỉ có một implementation và các lớp mapping vô nghĩa. Một giải pháp trung gian rất phổ biến: **vẫn một project**, nhưng giữ quy tắc phụ thuộc bằng thư mục và test kiến trúc (NetArchTest/ArchUnitNET). Khi đau thật mới tách.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| `Database.Migrate()` lúc startup với nhiều replica | Tranh nhau migrate, app cần quyền DDL | Migration bundle chạy như Job trước rollout |
| Migration xóa/đổi tên cột trong cùng release | Pod cũ lỗi giữa rolling update | Expand → contract qua nhiều release |
| Liveness probe kiểm tra DB | DB chậm → K8s restart **mọi** pod → sự cố lan rộng | Liveness chỉ kiểm tra process; DB để readiness |
| Thiếu `startupProbe` | Pod bị liveness giết khi đang khởi động chậm | `startupProbe` cho phép khởi động lâu |
| Không có memory limit | GC dùng quá RAM, node OOM kill pod khác | Đặt `limits.memory` |
| Tag `latest` | Không biết đang chạy bản nào, không rollback được | Tag bất biến bằng commit SHA |
| Secret trong ConfigMap / `appsettings.Production.json` / git | Lộ secret | Key Vault / External Secrets, managed identity |
| Quên `UseForwardedHeaders` | IP sai, scheme `http`, redirect loop | Bật forwarded headers, chỉ tin proxy đã biết |
| `preStop: exec sleep` với image chiseled | Hook lỗi, pod tắt ngay, rơi request | `preStop.sleep` native, hoặc image có shell |
| Lưu file upload trong container | Mất khi pod restart, mỗi replica một bản | Object storage (S3/Blob) |
| Deploy thẳng production không duyệt | Lỗi đi thẳng tới user | GitHub environment có reviewer, staging trước |

---

## 💼 Câu hỏi phỏng vấn

**1. Bạn chọn Azure Container Apps hay Kubernetes cho một đội 4 người với 3 service? Vì sao?**
<details><summary>Đáp án</summary>

Container Apps (hoặc Cloud Run / ECS Fargate). Đội nhỏ không nên tốn công vận hành cluster: nâng cấp version, node pool, ingress controller, cert-manager, monitoring cho chính cluster. Container Apps vẫn chạy container, có autoscale (KEDA), job, ingress, secret tham chiếu Key Vault, revision để rollback. Vì đơn vị deploy vẫn là image + biến môi trường + probe, sau này chuyển sang K8s khi thật sự cần (nhiều service, yêu cầu mạng/bảo mật đặc thù, có người vận hành) thì app không phải sửa.
</details>

**2. Làm sao truyền `Jwt:SigningKey` vào app chạy trong container mà không đưa vào image hay git?**
<details><summary>Đáp án</summary>

Lưu trong secret store (Key Vault, K8s Secret được tạo bởi External Secrets/CSI driver). Nền tảng đưa vào container dưới dạng biến môi trường `Jwt__SigningKey` (dấu `__` thay cho `:`), hoặc app tự đọc Key Vault bằng managed identity. ASP.NET Core đọc biến môi trường sau `appsettings.json` nên giá trị này ghi đè. Không đặt nó trong `appsettings.Production.json`, Dockerfile `ENV`, hay ConfigMap.
</details>

**3. Vì sao không chạy migration lúc app khởi động trong production? Bạn chạy thế nào?**
<details><summary>Đáp án</summary>

Nhiều replica khởi động cùng lúc sẽ tranh nhau migrate. App cần quyền DDL (vi phạm least privilege). Migration lỗi làm mọi pod crash loop. Thời gian khởi động dài làm hỏng probe. Cách làm: build migration bundle (`dotnet ef migrations bundle`), chạy nó **một lần** như K8s Job / Container Apps Job trước khi rollout; lỗi thì dừng pipeline, phiên bản cũ vẫn chạy. Migration phải tương thích ngược vì code cũ và mới chạy song song trong lúc rolling update.
</details>

**4. Liveness và readiness probe khác nhau thế nào? `/health/ready` có nên kiểm tra database không? Còn `/health/live`?**
<details><summary>Đáp án</summary>

Liveness trả lời "process có bị treo không?". Thất bại thì K8s **restart** container. Readiness trả lời "có nên gửi traffic vào không?". Thất bại thì pod bị **gỡ khỏi Service** nhưng không bị restart. Readiness nên kiểm tra các dependency thiết yếu (DB, broker). Liveness **không** được kiểm tra DB: khi DB chậm, mọi pod sẽ bị restart cùng lúc, biến sự cố của DB thành sự cố toàn hệ thống. Thêm startupProbe cho giai đoạn khởi động.
</details>

**5. Mô tả chuyện gì xảy ra khi K8s dừng một pod BookstoreApi, và cấu hình gì để không rơi request?**
<details><summary>Đáp án</summary>

K8s gửi SIGTERM, đồng thời gỡ pod khỏi endpoints (việc cập nhật lan tới ingress/kube-proxy mất vài giây). `preStop` sleep vài giây để không nhận request mới bị cắt ngang. Sau đó host ngừng nhận request, chờ request đang xử lý và `BackgroundService` dừng (tôn trọng `stoppingToken`), tối đa `HostOptions.ShutdownTimeout`. Mọi thứ phải xong trước `terminationGracePeriodSeconds`, nếu không bị SIGKILL. Cấu hình: preStop sleep 5 s, ShutdownTimeout 25 s, grace period 40 s, `maxUnavailable: 0` khi rolling update.
</details>

**6. Sau khi deploy sau ingress, log cho thấy mọi request đến từ `10.244.x.x` và link trả về là `http://`. Sửa thế nào?**
<details><summary>Đáp án</summary>

Ingress kết thúc TLS và chuyển tiếp HTTP, kèm `X-Forwarded-For`/`X-Forwarded-Proto`. Cần bật `ForwardedHeadersMiddleware` (`app.UseForwardedHeaders()` đặt đầu pipeline) với `ForwardedHeaders.XForwardedFor | XForwardedProto`, và chỉ tin proxy đã biết (`KnownIPNetworks`/`KnownProxies`), nếu không client có thể giả mạo IP. Trên nền tảng mà app chỉ nhận traffic qua proxy, có thể dùng `ASPNETCORE_FORWARDEDHEADERS_ENABLED=true`.
</details>

**7. Khi nào bạn tách BookstoreApi thành Clean Architecture nhiều project?**
<details><summary>Đáp án</summary>

Khi có lý do cụ thể: domain phức tạp cần cô lập khỏi hạ tầng; nhiều đầu vào (API, worker, CLI) dùng chung use case; đội lớn cần compiler cưỡng chế ranh giới phụ thuộc; có kế hoạch tách service. Nếu chỉ là CRUD với vài quy tắc, một project theo feature đơn giản hơn và dễ thay đổi hơn. Có thể giữ kỷ luật phụ thuộc bằng thư mục + test kiến trúc rồi tách khi thật sự cần.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Chạy BookstoreApi bằng `docker run` với `ASPNETCORE_ENVIRONMENT=Production` và toàn bộ cấu hình qua biến môi trường (không mount `appsettings`). Liệt kê các biến cần thiết.
2. Dùng `kind` hoặc `minikube`, apply các manifest ở mục 3. Kiểm tra `kubectl get pods -w` trong lúc đổi image để quan sát rolling update.

**Trung bình**
3. Viết một migration "đổi tên cột `books.isbn` thành `books.isbn13`" theo kiểu expand → contract qua 3 release. Mô tả code của từng release.
4. Thêm `/health/ready` kiểm tra RabbitMQ. Tắt RabbitMQ trong cluster và quan sát: pod bị gỡ khỏi Service nhưng **không** bị restart.
5. Chứng minh graceful shutdown: thêm endpoint chậm 10 giây, gọi nó rồi `kubectl delete pod` ngay. Request phải hoàn thành. Thử lại với `terminationGracePeriodSeconds: 5` và giải thích kết quả.

**Nâng cao**
6. Chuyển `deploy/k8s` thành Helm chart có `values-staging.yaml` và `values-prod.yaml`; migration là hook `pre-upgrade`. Deploy bằng Argo CD theo GitOps.
7. Deploy lên Azure Container Apps bằng script mục 2 (có thể dùng tài khoản miễn phí). Dùng managed identity kết nối Azure Database for PostgreSQL **không mật khẩu** (Entra ID authentication). Viết lại các bước đã làm.
8. Viết test kiến trúc bằng NetArchTest: `Features.*` không được tham chiếu trực tiếp `Npgsql`, `Infrastructure` không được tham chiếu `Features.*.Endpoints`.

---

## 🎉 Tổng kết giai đoạn C#-2

Sau 16 bài, BookstoreApi là một backend hoàn chỉnh:

```
 Client ──HTTPS──► Ingress ──► BookstoreApi (≥2 replica, non-root, autoscale)
                                 │  Minimal API + OpenAPI · FluentValidation · ProblemDetails
                                 │  JWT + policy · rate limit · HybridCache + output cache
                                 ├──► PostgreSQL (EF Core, Dapper, migration bundle)
                                 ├──► Redis (cache L2)
                                 ├──► Shipping API (typed client, retry, circuit breaker, fallback)
                                 ├──► RabbitMQ (outbox ──► consumer ──► email MailKit)
                                 ├──► S3 / Blob (ảnh bìa)
                                 └──► OpenTelemetry Collector (log, trace, metric)
 CI/CD: test (unit + Testcontainers) ──► image :sha ──► migrate job ──► rolling update
```

Hướng đi tiếp theo:
- **Kubernetes chuyên sâu:** [lộ trình K8s](../04-kubernetes/ROADMAP.md), bài 13–16 về observability, GitOps, vận hành.
- **Database:** [chuyên đề Index](../05-database-index/ROADMAP.md) để tối ưu các query của BookstoreApi.
- **Kiến trúc:** modular monolith, CQRS, event-driven, khi hệ thống thật sự cần.
- **Hiệu năng:** profiling với `dotnet-counters`, `dotnet-trace`, load test với k6.

---

## 🔗 Tài liệu tham khảo

- [Azure Container Apps documentation](https://learn.microsoft.com/azure/container-apps/) · [Manage secrets (Key Vault references)](https://learn.microsoft.com/azure/container-apps/manage-secrets) · [Jobs](https://learn.microsoft.com/azure/container-apps/jobs)
- [Configuration in ASP.NET Core (environment variables)](https://learn.microsoft.com/aspnet/core/fundamentals/configuration/#non-prefixed-environment-variables)
- [Configure ASP.NET Core to work with proxy servers and load balancers](https://learn.microsoft.com/aspnet/core/host-and-deploy/proxy-load-balancer)
- [Host ASP.NET Core in Docker containers / Kubernetes](https://learn.microsoft.com/dotnet/core/docker/introduction)
- [EF Core: Applying migrations (bundles)](https://learn.microsoft.com/ef/core/managing-schemas/migrations/applying#bundles)
- [Kubernetes: Pod lifecycle & container hooks](https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/)
- Đối chiếu Spring: [Deploy to Cloud](../02-spring-boot/17-deploy-to-cloud.md)

---

← Quay lại [ASP.NET Core Roadmap](ROADMAP.md) | [README](../README.md)
