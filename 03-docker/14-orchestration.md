# Bài 14: Orchestration: Swarm → Kubernetes 🏆

> Giai đoạn 3: Docker · Cấp độ: 🔴 Nâng cao · [← Bài trước](13-buildx-multiplatform-ci.md) · [Roadmap](ROADMAP.md) · [Bài sau →](../04-kubernetes/ROADMAP.md)

> **Project xuyên suốt – bookstore-api:** `docker compose up` trên một server đã phục vụ tốt. Nhưng khi server đó chết lúc 2 giờ sáng, khi cần 5 bản chạy song song cho đợt sale, khi muốn cập nhật phiên bản mà không downtime — Compose một máy không đủ. Bài cuối giai đoạn này đưa `bookstore-api` lên **Docker Swarm** rồi **Kubernetes**, và chỉ đường cho chặng tiếp theo.

## 🎯 Mục tiêu

- Hiểu **orchestration** giải quyết bài toán gì: scheduling, self-healing, scaling, rolling update, service discovery.
- Dùng **Docker Swarm**: `service`, `stack`, scaling, rolling update, rollback, secrets.
- Nắm các object cốt lõi của **Kubernetes**: Pod, Deployment, Service, Ingress (kèm ConfigMap, Secret, probes).
- **Chuyển** `compose.yaml` của `bookstore-api` sang manifest Kubernetes.
- Biết lộ trình học tiếp: Kubernetes sâu hơn, Helm, GitOps/ArgoCD, observability.

## 🧰 Chuẩn bị

- Docker Engine v25+ (Swarm mode có sẵn trong Engine).
- `kubectl` và một cluster local: [kind](https://github.com/kubernetes-sigs/kind) (khuyến nghị cho lab), minikube, hoặc Kubernetes tích hợp trong Docker Desktop.
- Image `ghcr.io/myorg/bookstore-api:1.4.2` (Bài 13) hoặc build local `bookstore-api:1.4.2`.
- Đã nắm probes và graceful shutdown ([Bài 12](12-docker-java-spring.md)), hardening ([Bài 11](11-security.md)).

```bash
docker info --format '{{.Swarm.LocalNodeState}}'   # inactive
kubectl version --client
kind version
```

## 📚 Lý thuyết

### Tại sao cần orchestration

Docker/Compose quản lý container trên **một host**. Production cần nhiều host và tự động hoá:

| Nhu cầu | Compose 1 máy | Orchestrator |
|--------|---------------|-------------|
| Host chết | Toàn bộ app chết | Lên lịch lại container sang node khác (**self-healing**) |
| Nhiều bản sao | `--scale` trên cùng một máy | Phân bổ replica trên nhiều node (**scheduling**) |
| Cập nhật version | `down` + `up` → downtime | **Rolling update**, tự **rollback** khi lỗi |
| Tìm nhau giữa các service | DNS trong một máy | Service discovery + load balancing toàn cluster |
| Secret/config | File trên host | Lưu tập trung, mã hoá, phân phối tới đúng node |
| Trạng thái mong muốn | Chạy lệnh tay | **Declarative**: khai báo trạng thái, controller liên tục điều chỉnh |

Ý tưởng trung tâm là **reconciliation loop**:

```
   desired state (YAML: replicas=3, image=1.4.2)
            │
            ▼
   ┌─────────────────┐   quan sát    ┌──────────────────┐
   │   controller    │◄──────────────│  actual state    │
   │ (so sánh, hành  │──────────────►│  (2 pod đang chạy)│
   └─────────────────┘   hành động   └──────────────────┘
          tạo thêm 1 pod → actual = desired → lặp lại mãi
```

**Khi nào chưa cần?** Một app nhỏ, một server, chấp nhận vài phút downtime → Compose + restart policy + backup là đủ; hoặc dùng nền tảng managed (Cloud Run, ECS Fargate, App Runner) để không tự vận hành orchestrator.

### Docker Swarm: service, stack, scaling, rolling update

**Swarm mode** là orchestrator tích hợp sẵn trong Docker Engine: cài đặt cực nhanh, dùng lại cú pháp Compose. Phù hợp cluster nhỏ/vừa, team quen Docker. Hệ sinh thái và mức độ phổ biến kém xa Kubernetes.

Kiến trúc:

```
         ┌──────── managers (Raft consensus, nên 3 hoặc 5) ────────┐
         │  manager1 (leader)    manager2          manager3        │
         └────────────┬────────────────────────────────────────────┘
                      │ giao task
        ┌─────────────┼──────────────┐
     worker1       worker2        worker3      ← chạy task (container)
        └──── overlay network + routing mesh (ingress) ────┘
```

- **Service**: mô tả trạng thái mong muốn (image, replicas, port, update policy).
- **Task**: một container cụ thể của service, được gán cho một node.
- **Routing mesh**: publish port 8080 → truy cập **bất kỳ node nào** đều được chuyển tới replica.

#### Khởi tạo và service

```bash
docker swarm init --advertise-addr 192.168.1.10
# In ra lệnh join cho worker:
#   docker swarm join --token SWMTKN-1-... 192.168.1.10:2377
docker swarm join-token worker
docker node ls

docker network create --driver overlay bookstore-net
docker service create --name api --replicas 3 --network bookstore-net \
  --publish published=8080,target=8080 \
  --limit-memory 768m \
  --health-cmd "curl -fsS http://localhost:8080/actuator/health/readiness || exit 1" \
  --health-interval 10s --health-start-period 60s \
  bookstore-api:1.4.2

docker service ls
docker service ps api
docker service logs -f api
```

Output mẫu `docker service ls`:

```
ID             NAME   MODE         REPLICAS   IMAGE                 PORTS
k3x9v2m1q8a0   api    replicated   3/3        bookstore-api:1.4.2   *:8080->8080/tcp
```

> Trên cluster nhiều node, image phải nằm trên **registry** mà mọi node pull được (Bài 8). Image chỉ có local trên manager sẽ khiến task trên worker báo `No such image`.

#### Scaling, rolling update, rollback

```bash
docker service scale api=5

docker service update \
  --image ghcr.io/myorg/bookstore-api:1.5.0 \
  --update-parallelism 1 --update-delay 15s \
  --update-order start-first \
  --update-failure-action rollback \
  api

docker service rollback api
```

- `--update-order start-first`: khởi động task mới trước khi dừng task cũ → không giảm capacity.
- Swarm chờ task mới **healthy** (nếu image/service có healthcheck) trước khi sang task tiếp theo.
- Khác với Docker thuần, Swarm **thay thế** task unhealthy.

#### Stack: deploy file Compose lên Swarm

`stack.yaml` (cú pháp Compose, phần `deploy:` được Swarm sử dụng đầy đủ):

```yaml
services:
  api:
    image: ghcr.io/myorg/bookstore-api:1.4.2
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://db:5432/bookstore
      SPRING_DATASOURCE_USERNAME: bookstore
      SPRING_CONFIG_IMPORT: "optional:configtree:/run/secrets/"
    secrets:
      - source: db_password
        target: spring.datasource.password
    ports:
      - "8080:8080"
    networks: [backend]
    deploy:
      replicas: 3
      update_config:
        parallelism: 1
        delay: 15s
        order: start-first
        failure_action: rollback
      rollback_config:
        parallelism: 1
      restart_policy:
        condition: on-failure
        max_attempts: 3
      resources:
        limits: { cpus: "1.5", memory: 768M }
    stop_grace_period: 40s

  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: bookstore
      POSTGRES_USER: bookstore
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    secrets: [db_password]
    volumes: [pgdata:/var/lib/postgresql/data]
    networks: [backend]
    deploy:
      replicas: 1
      placement:
        constraints: [node.labels.db == true]   # ghim DB vào node có đĩa dữ liệu

networks:
  backend:
    driver: overlay

volumes:
  pgdata:

secrets:
  db_password:
    external: true      # tạo trước bằng docker secret create
```

```bash
printf 'S3cret!' | docker secret create db_password -
docker node update --label-add db=true <node-name>
docker stack deploy -c stack.yaml bookstore
docker stack services bookstore
docker stack ps bookstore
docker stack rm bookstore
```

Khác biệt cần nhớ khi dùng file Compose cho stack:
- `build:` bị bỏ qua — stack chỉ deploy image có sẵn.
- `depends_on` bị bỏ qua — app phải tự retry kết nối DB.
- Secret trong Swarm được **mã hoá trong Raft log**, chỉ gửi tới node chạy task cần nó, mount vào tmpfs.
- Volume `local` gắn với từng node → DB phải được ghim node (constraint) hoặc dùng volume driver mạng.

> `docker stack deploy` dùng bộ phân tích Compose riêng của Docker CLI. Phiên bản CLI cũ yêu cầu khoá `version:` và báo `unsupported Compose file version: 1.0` nếu thiếu — khi gặp lỗi này, thêm `version: "3.8"` ở đầu **riêng file stack**.

### Nhập môn Kubernetes: Pod, Deployment, Service, Ingress

**Kubernetes (K8s)** là orchestrator tiêu chuẩn của ngành: API mở rộng được, hệ sinh thái khổng lồ, mọi cloud đều có bản managed (EKS, GKE, AKS).

```
Control plane: kube-apiserver (◄── kubectl/CI) · etcd · scheduler · controller-manager
        │
        ├── Node 1: kubelet · kube-proxy · containerd ── [Pod api] [Pod api]
        └── Node 2: kubelet · kube-proxy · containerd ── [Pod api] [Pod postgres]
```

> Kubernetes **không dùng Docker Engine** làm runtime (dockershim bị gỡ từ v1.24) mà dùng containerd/CRI-O. Image build bằng Docker vẫn chạy bình thường vì đều theo chuẩn **OCI**.

| Object | Là gì | Tương đương Compose/Swarm |
|-------|------|---------------------------|
| **Pod** | Đơn vị nhỏ nhất: 1+ container chung network/volume | Một container (task) |
| **Deployment** | Quản lý ReplicaSet → giữ N pod, rolling update, rollback | `deploy.replicas` + `update_config` |
| **Service** | IP/DNS ổn định + load balance tới các pod theo label | Tên service + DNS nội bộ |
| **Ingress** | Định tuyến HTTP(S) từ ngoài vào Service theo host/path (cần Ingress controller) | Reverse proxy (Traefik/Nginx) + `ports` |
| **ConfigMap** | Cấu hình không nhạy cảm | `environment`, `env_file` |
| **Secret** | Dữ liệu nhạy cảm (base64, nên bật encryption at rest) | `secrets` |
| **PersistentVolumeClaim** | Yêu cầu lưu trữ bền vững | `volumes` |
| **StatefulSet** | Pod có danh tính và storage ổn định (DB) | Service DB ghim node |

#### Manifest cho bookstore-api

`k8s/configmap-secret.yaml`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: bookstore-config
data:
  SPRING_PROFILES_ACTIVE: prod
  SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/bookstore
  SPRING_DATASOURCE_USERNAME: bookstore
  SPRING_DATA_REDIS_HOST: redis
  JAVA_TOOL_OPTIONS: "-XX:MaxRAMPercentage=70 -XX:+ExitOnOutOfMemoryError"
---
apiVersion: v1
kind: Secret
metadata:
  name: bookstore-db
type: Opaque
stringData:
  password: S3cret!      # chỉ cho lab; thực tế tạo bằng kubectl/External Secrets, không commit
```

`k8s/deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: bookstore-api
  labels:
    app: bookstore-api
spec:
  replicas: 3
  selector:
    matchLabels:
      app: bookstore-api
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: bookstore-api
    spec:
      terminationGracePeriodSeconds: 45
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: api
          image: ghcr.io/myorg/bookstore-api:1.4.2
          ports:
            - name: http
              containerPort: 8080
          envFrom:
            - configMapRef:
                name: bookstore-config
          env:
            - name: SPRING_DATASOURCE_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: bookstore-db
                  key: password
          resources:
            requests:
              cpu: 500m
              memory: 768Mi
            limits:
              memory: 768Mi
          startupProbe:
            httpGet: { path: /actuator/health/liveness, port: http }
            periodSeconds: 5
            failureThreshold: 30          # cho phép tới 150s để khởi động
          livenessProbe:
            httpGet: { path: /actuator/health/liveness, port: http }
            periodSeconds: 10
          readinessProbe:
            httpGet: { path: /actuator/health/readiness, port: http }
            periodSeconds: 5
          lifecycle:
            preStop:
              sleep:
                seconds: 5                # chờ endpoint bị gỡ khỏi Service trước SIGTERM
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          volumeMounts:
            - name: tmp
              mountPath: /tmp
      volumes:
        - name: tmp
          emptyDir: {}
```

> `lifecycle.preStop.sleep` là tính năng mới (beta, bật mặc định từ Kubernetes 1.30). Cluster cũ hơn dùng `exec: { command: ["sh", "-c", "sleep 5"] }` (cần shell trong image).

`k8s/service-ingress.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: bookstore-api
spec:
  selector:
    app: bookstore-api
  ports:
    - name: http
      port: 80
      targetPort: http
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: bookstore-api
spec:
  ingressClassName: nginx
  rules:
    - host: bookstore.local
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

Lệnh `kubectl` cơ bản:

```bash
kubectl apply -f k8s/
kubectl get deploy,rs,pod,svc,ingress -l app=bookstore-api
kubectl describe pod <pod>
kubectl logs -f deploy/bookstore-api
kubectl exec -it deploy/bookstore-api -- sh
kubectl port-forward svc/bookstore-api 8080:80

kubectl scale deploy/bookstore-api --replicas=5
kubectl set image deploy/bookstore-api api=ghcr.io/myorg/bookstore-api:1.5.0
kubectl rollout status deploy/bookstore-api
kubectl rollout history deploy/bookstore-api
kubectl rollout undo deploy/bookstore-api
```

So sánh Swarm và Kubernetes:

| Tiêu chí | Docker Swarm | Kubernetes |
|---------|-------------|-----------|
| Cài đặt | `docker swarm init` | Phức tạp (hoặc dùng managed EKS/GKE/AKS) |
| Đường cong học | Thấp (dùng Compose) | Cao |
| Định nghĩa | Compose file | Nhiều loại manifest YAML, Helm, Kustomize |
| Autoscaling | Không có sẵn | HPA, VPA, Cluster Autoscaler |
| Hệ sinh thái | Nhỏ | Khổng lồ (CNCF) |
| Probes | Một healthcheck | startup / liveness / readiness |
| Thị trường việc làm | Ít | Tiêu chuẩn ngành |

### Chuyển từ Compose sang K8s

Ánh xạ khái niệm:

| `compose.yaml` | Kubernetes |
|---------------|-----------|
| `services.api.image` | `Deployment.spec.template.spec.containers[].image` |
| `deploy.replicas` | `Deployment.spec.replicas` |
| `environment`, `env_file` | `ConfigMap` + `envFrom` |
| `secrets` | `Secret` (env hoặc volume) |
| `ports: "8080:8080"` | `containerPort` + `Service` (+ `Ingress`) |
| Tên service làm DNS | Tên `Service` làm DNS (`bookstore-api.<namespace>.svc.cluster.local`) |
| `healthcheck` | `startupProbe` / `livenessProbe` / `readinessProbe` |
| `depends_on: condition: service_healthy` | **Không có** → readiness probe + app retry (hoặc initContainer chờ) |
| `deploy.resources.limits` | `resources.requests` / `limits` |
| `volumes` (named) | `PersistentVolumeClaim` |
| `restart: unless-stopped` | Mặc định Pod `restartPolicy: Always` |
| `read_only`, `cap_drop`, `user` | `securityContext` |
| `stop_grace_period` | `terminationGracePeriodSeconds` |

**Kompose** tự động chuyển đổi (điểm khởi đầu, không phải kết quả cuối):

```bash
kompose convert -f compose.yaml -o k8s-generated/
```

Kompose tạo Deployment/Service/PVC nhưng thường thiếu probes chuẩn, resource requests hợp lý, securityContext, Ingress. Hãy đọc và chỉnh tay.

**Postgres/Redis:** trên production thường dùng dịch vụ managed (RDS, Cloud SQL, ElastiCache) hoặc operator (CloudNativePG, ...) thay vì tự viết StatefulSet. Lab có thể dùng Helm chart hoặc manifest đơn giản.

### Lộ trình học tiếp

Hoàn thành bài này là kết thúc Giai đoạn 3. Danh sách chủ đề nên học tiếp được trình bày chi tiết ở mục **🎓 Lộ trình học tiếp** cuối bài.

## 🧪 Thực hành (Lab)

**Mục tiêu:** chạy `bookstore-api` 3 replica trên Kubernetes local (kind), thực hiện rolling update và rollback.

**Bước 1 — Tạo cluster:**

```bash
kind create cluster --name bookstore
kubectl get nodes
```

Kết quả: một node `bookstore-control-plane` trạng thái `Ready`.

**Bước 2 — Nạp image vào cluster** (kind không thấy image trong Docker local):

```bash
docker build -t bookstore-api:1.4.2 .
kind load docker-image bookstore-api:1.4.2 --name bookstore
```

Sửa `image:` trong `k8s/deployment.yaml` thành `bookstore-api:1.4.2` và thêm `imagePullPolicy: IfNotPresent`.

**Bước 3 — Postgres đơn giản cho lab:**

```bash
kubectl create secret generic bookstore-db --from-literal=password='S3cret!'
kubectl create deployment postgres --image=postgres:16-alpine
kubectl set env deployment/postgres POSTGRES_DB=bookstore POSTGRES_USER=bookstore POSTGRES_PASSWORD='S3cret!'
kubectl expose deployment postgres --port 5432
kubectl rollout status deployment/postgres
```

(Mật khẩu Postgres ghi thẳng vào env và không có volume bền vững — **chỉ cho lab**. Bài tập nâng cao sẽ thay bằng StatefulSet + PVC + Secret.) Nếu app cần Redis, làm tương tự với `redis:7-alpine` và `kubectl expose deployment redis --port 6379`.

Bỏ object `Secret` trong `k8s/configmap-secret.yaml` vì đã tạo bằng lệnh.

**Bước 4 — Deploy app:**

```bash
kubectl apply -f k8s/configmap-secret.yaml -f k8s/deployment.yaml -f k8s/service-ingress.yaml
kubectl rollout status deploy/bookstore-api
kubectl get pods -l app=bookstore-api -o wide
```

Kết quả: `deployment "bookstore-api" successfully rolled out`; 3 pod `Running`, `READY 1/1`. (Ingress chưa hoạt động vì kind chưa có ingress controller — dùng port-forward.)

**Bước 5 — Gọi thử:**

```bash
kubectl port-forward svc/bookstore-api 8080:80 &
curl -s localhost:8080/actuator/health
```

Kết quả: `{"status":"UP",...}`.

**Bước 6 — Self-healing:**

```bash
kubectl delete pod -l app=bookstore-api --wait=false
kubectl get pods -l app=bookstore-api -w
```

Kết quả: pod cũ `Terminating`, pod mới được tạo ngay để giữ 3 replica.

**Bước 7 — Rolling update hỏng & rollback:**

```bash
kubectl set image deploy/bookstore-api api=bookstore-api:does-not-exist
kubectl rollout status deploy/bookstore-api --timeout=60s
kubectl get pods -l app=bookstore-api
```

Kết quả: rollout không hoàn tất; pod mới `ErrImagePull`/`ImagePullBackOff`, **3 pod cũ vẫn chạy** (nhờ `maxUnavailable: 0` + readiness) → không downtime.

```bash
kubectl rollout undo deploy/bookstore-api
kubectl rollout status deploy/bookstore-api
```

Kết quả: `successfully rolled out`, mọi pod trở lại image `1.4.2`.

**Bước 8 — Dọn dẹp:** `kind delete cluster --name bookstore`.

## ⚠️ Lỗi thường gặp & Best practices

- **Dùng orchestrator khi chưa cần** → chi phí vận hành lớn. Cân nhắc Compose hoặc nền tảng managed.
- **Swarm: image chỉ có local** → task trên worker fail. Luôn dùng registry.
- **Swarm: số manager chẵn hoặc chỉ 1 manager** → mất quorum/không chịu lỗi. Dùng 3 hoặc 5.
- **K8s: thiếu readiness probe** → traffic vào pod chưa sẵn sàng, rolling update gây lỗi 5xx.
- **Liveness probe quá gắt / kiểm tra DB** → restart loop hàng loạt. Dùng `startupProbe` cho app khởi động chậm (JVM).
- **Không đặt `resources.requests`** → scheduler xếp pod sai, node quá tải; không đặt memory limit → một pod ảnh hưởng cả node.
- **Dùng tag `latest`** → `kubectl rollout undo` không biết quay về đâu; dùng tag bất biến/digest.
- **Commit Secret YAML vào Git** → Secret chỉ là base64. Dùng External Secrets Operator, Sealed Secrets, SOPS.
- **Quên `terminationGracePeriodSeconds` > thời gian graceful shutdown của Spring** → request bị cắt khi deploy.
- Best practice: manifest khai báo trong Git, apply qua CI/GitOps thay vì `kubectl edit` tay.
- Best practice: dùng namespace, ResourceQuota, NetworkPolicy, Pod Security Standards (`restricted`).

## 💼 Câu hỏi phỏng vấn

1. Orchestration giải quyết những vấn đề gì mà Docker Compose không giải quyết?
<details><summary>Đáp án</summary>

Quản lý nhiều host như một cluster: scheduling container lên node phù hợp, self-healing khi container/node chết, scaling ngang, rolling update và rollback không downtime, service discovery và load balancing toàn cluster, quản lý secret/config tập trung, mô hình declarative với reconciliation loop liên tục đưa trạng thái thực về trạng thái mong muốn.
</details>

2. Trong Swarm, service, task và container khác nhau thế nào?
<details><summary>Đáp án</summary>

Service là định nghĩa trạng thái mong muốn (image, số replica, port, policy). Task là đơn vị lập lịch: một "slot" của service được manager gán cho một node. Mỗi task chạy đúng một container; nếu container chết, Swarm tạo task mới thay thế.
</details>

3. Vì sao Swarm cluster nên có 3 hoặc 5 manager?
<details><summary>Đáp án</summary>

Manager dùng thuật toán Raft, cần đa số (quorum) để ghi trạng thái. 3 manager chịu được 1 node lỗi, 5 chịu được 2. Số chẵn không tăng khả năng chịu lỗi (4 vẫn chỉ chịu 1) mà tăng chi phí đồng thuận. Quá nhiều manager làm chậm ghi.
</details>

4. Pod khác container thế nào? Tại sao K8s không lập lịch thẳng container?
<details><summary>Đáp án</summary>

Pod là nhóm một hoặc nhiều container dùng chung network namespace (cùng IP, localhost) và volume, luôn được lập lịch cùng nhau trên một node. Cho phép mô hình sidecar (proxy, log agent) gắn chặt với container chính. Pod là đơn vị nhỏ nhất K8s quản lý; thường dùng qua Deployment chứ không tạo Pod trực tiếp.
</details>

5. Deployment, ReplicaSet, Pod liên quan ra sao khi rolling update?
<details><summary>Đáp án</summary>

Deployment quản lý ReplicaSet; mỗi lần đổi pod template (ví dụ image) tạo ReplicaSet mới. Deployment tăng dần replica của RS mới và giảm RS cũ theo `maxSurge`/`maxUnavailable`, chờ pod mới ready. RS cũ được giữ lại (theo `revisionHistoryLimit`) để `kubectl rollout undo` quay về.
</details>

6. Service và Ingress khác nhau thế nào?
<details><summary>Đáp án</summary>

Service cung cấp IP/DNS ổn định và load balance L4 tới các pod chọn theo label (ClusterIP, NodePort, LoadBalancer). Ingress là quy tắc định tuyến L7 HTTP(S) theo host/path từ bên ngoài vào các Service, cần một Ingress controller (nginx, Traefik...) để thực thi; hỗ trợ TLS termination. (Gateway API là thế hệ kế tiếp của Ingress.)
</details>

7. Khi chuyển từ Compose sang K8s, `depends_on` được thay bằng gì?
<details><summary>Đáp án</summary>

K8s không có thứ tự khởi động giữa các Deployment. Thay bằng: app có retry/backoff khi kết nối phụ thuộc; readiness probe để không nhận traffic khi chưa sẵn sàng (có thể include DB trong readiness); nếu bắt buộc, initContainer chờ dependency sẵn sàng. Tư duy: mỗi service phải chịu được việc dependency tạm thời không có.
</details>

8. Kubernetes không dùng Docker nữa, vậy image Docker có chạy được không?
<details><summary>Đáp án</summary>

Có. Từ v1.24 Kubernetes gỡ dockershim và dùng runtime qua CRI như containerd hoặc CRI-O. Image do Docker/BuildKit build tuân theo chuẩn OCI nên mọi runtime tương thích đều chạy được. Docker vẫn là công cụ build và phát triển phổ biến.
</details>

9. Khi nào chọn Swarm thay vì Kubernetes?
<details><summary>Đáp án</summary>

Team nhỏ, cluster nhỏ, đã quen Docker Compose, cần HA cơ bản với chi phí vận hành thấp và không cần hệ sinh thái lớn (autoscaling, operator, service mesh). Khi cần chuẩn ngành, tích hợp cloud, autoscaling, nhiều team và workload phức tạp thì chọn Kubernetes (thường bản managed).
</details>

## 🏋️ Bài tập

**Cơ bản**
- Khởi tạo Swarm một node, tạo service `api` 3 replica từ `bookstore-api`, scale lên 5, xem `docker service ps`.
- Trên kind, apply Deployment + Service, dùng `kubectl port-forward` gọi `/actuator/health`.

**Trung bình**
- Deploy toàn bộ `stack.yaml` (api + db) lên Swarm với secret `db_password`; thực hiện rolling update sang tag mới với `start-first` và rollback.
- Chạy `kompose convert` trên `compose.yaml` của Bài 12, liệt kê những gì thiếu so với manifest trong bài và bổ sung.

**Nâng cao**
- Cài ingress-nginx vào kind (theo hướng dẫn của kind), cấu hình Ingress host `bookstore.local`, gọi qua `curl -H 'Host: bookstore.local' localhost`.
- Thêm HorizontalPodAutoscaler theo CPU (cần metrics-server), tạo tải bằng `hey`/`k6` và quan sát scale.
- Thay Postgres lab bằng StatefulSet + PVC; xoá pod Postgres và chứng minh dữ liệu còn nguyên.

## 🔗 Tài liệu tham khảo

- [Docker Docs – Swarm mode overview](https://docs.docker.com/engine/swarm/)
- [Docker Docs – Deploy a stack to a swarm](https://docs.docker.com/engine/swarm/stack-deploy/)
- [Docker Docs – Manage sensitive data with Docker secrets](https://docs.docker.com/engine/swarm/secrets/)
- [Kubernetes – Concepts](https://kubernetes.io/docs/concepts/)
- [Kubernetes – Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Kubernetes – Service](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Kubernetes – Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)
- [Kubernetes – Configure Liveness, Readiness and Startup Probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
- [Kubernetes – Translate a Docker Compose File to Kubernetes Resources (Kompose)](https://kubernetes.io/docs/tasks/configure-pod-container/translate-compose-kubernetes/)
- [kind (GitHub)](https://github.com/kubernetes-sigs/kind)
- [Spring Boot – Deploying to Kubernetes](https://docs.spring.io/spring-boot/how-to/deployment/cloud.html)

## 🎓 Lộ trình học tiếp

Bạn đã đi hết Giai đoạn 3: từ container đầu tiên đến image bảo mật, được ký, build multi-arch trong CI và chạy trên orchestrator. Các hướng đi tiếp theo, theo thứ tự gợi ý:

**1. Kubernetes sâu hơn**
- Workload: StatefulSet, DaemonSet, Job/CronJob; scheduling (affinity, taints/tolerations, topology spread).
- Mạng: Service types, Gateway API, NetworkPolicy, CNI (Calico, Cilium); DNS trong cluster.
- Lưu trữ: PV/PVC, StorageClass, CSI.
- Vận hành: HPA/VPA, Cluster Autoscaler, PodDisruptionBudget, RBAC, Pod Security Standards, ResourceQuota.
- Chứng chỉ tham khảo: CKAD (developer) → CKA (admin) → CKS (security).

**2. Helm (và Kustomize)**
- Đóng gói manifest `bookstore-api` thành chart có `values.yaml` cho từng môi trường; dùng chart cộng đồng cho Postgres/Redis.
- Kustomize (tích hợp sẵn trong `kubectl apply -k`) cho overlay dev/staging/prod khi không cần template.

**3. GitOps với Argo CD (hoặc Flux)**
- Git là nguồn sự thật duy nhất: CI (Bài 13) build + push image và cập nhật tag/digest trong repo manifest; Argo CD tự đồng bộ cluster theo Git, phát hiện drift, rollback bằng `git revert`.
- Mở rộng: Argo Rollouts cho canary/blue-green.

**4. Observability**
- Metrics: Prometheus Operator / kube-prometheus-stack, Grafana (nối tiếp Bài 10).
- Logs: Loki hoặc ELK/OpenSearch, log JSON có cấu trúc.
- Traces: OpenTelemetry (Spring Boot hỗ trợ qua Micrometer Tracing) → Tempo/Jaeger.
- SLO, alerting, runbook; kết nối metric–log–trace bằng trace ID.

**5. (Tuỳ chọn) Mở rộng khác**: service mesh (Istio, Linkerd), policy-as-code (Kyverno, OPA Gatekeeper) để bắt buộc image đã ký từ Bài 11, Infrastructure as Code (Terraform) để dựng cluster managed.

Tài liệu khởi đầu:
- [Kubernetes – Tutorials](https://kubernetes.io/docs/tutorials/)
- [Helm – Documentation](https://helm.sh/docs/) · [helm/helm (GitHub)](https://github.com/helm/helm)
- [Argo CD (GitHub)](https://github.com/argoproj/argo-cd)
- [OpenTelemetry Java (GitHub)](https://github.com/open-telemetry/opentelemetry-java)
- [kube-prometheus-stack (GitHub)](https://github.com/prometheus-community/helm-charts)

← Quay lại [Roadmap](ROADMAP.md) · [README](../README.md)
