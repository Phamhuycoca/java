# ☸️ Kubernetes Roadmap: Cơ bản → Nâng cao

**Deploy → Scale → Secure → Operate**

> ⭐ = Must-know topic
>
> Đã học xong [Docker](../03-docker/ROADMAP.md), đặc biệt [Docker bài 14: Orchestration](../03-docker/14-orchestration.md), trước khi bắt đầu.
> Lab chạy trên máy cá nhân bằng **kind** (Kubernetes in Docker). Ví dụ xuyên suốt: đưa `bookstore-api` + Postgres + Redis lên cluster.

```
🟢 CƠ BẢN      [1] Kiến trúc & kubectl → [2] Pod → [3] Deployment⭐ → [4] Service & DNS⭐ → [5] ConfigMap & Secret → [6] Namespace & Label
                                                                                                                          ↓
🟡 TRUNG CẤP   [12] RBAC & Security⭐ ← [11] Helm⭐ ← [10] Job/CronJob/DaemonSet ← [9] Probes & Autoscaling⭐ ← [8] Ingress & Gateway⭐ ← [7] Storage
                    ↓
🔴 NÂNG CAO    [13] Observability → [14] GitOps & CI/CD → [15] Vận hành cluster → [16] Cloud, Operator & Service Mesh 🏆
```

> Người viết app (developer): học tối thiểu bài 1–12 (gần với CKAD).
> Người vận hành (DevOps/SRE): học trọn 1–16 (bài 15 gần với CKA).

---

## 🟢 Cấp độ 1: Cơ bản

### 1. Kiến trúc Kubernetes & kubectl → [bài học](01-architecture-kubectl.md)
- Control plane: kube-apiserver, etcd, scheduler, controller-manager
- Worker node: kubelet, kube-proxy, container runtime (containerd)
- Mô hình khai báo (declarative) & vòng lặp reconcile
- Cài đặt cluster local: kind, minikube, k3d
- kubectl: `get`, `describe`, `apply`, `delete`, `logs`, `exec`, context & kubeconfig

### 2. Pod → [bài học](02-pod.md)
- Pod là gì, vì sao không chạy container trực tiếp
- Manifest YAML: apiVersion, kind, metadata, spec
- Multi-container: sidecar, init container
- Vòng đời Pod, restartPolicy, trạng thái (Pending, CrashLoopBackOff…)
- Debug Pod: `logs`, `exec`, `describe`, `kubectl debug`

### 3. Deployment & Rolling Update ⭐ → [bài học](03-deployment.md)
- ReplicaSet và Deployment
- Rolling update: `maxSurge`, `maxUnavailable`
- Rollback: `rollout history`, `rollout undo`
- Chiến lược Recreate, Blue/Green, Canary (khái niệm)
- Scale thủ công

### 4. Service & DNS ⭐ → [bài học](04-service-dns.md)
- ClusterIP, NodePort, LoadBalancer, ExternalName, Headless
- Selector & Endpoints / EndpointSlice
- DNS nội bộ (CoreDNS): `svc.namespace.svc.cluster.local`
- `kubectl port-forward`
- NetworkPolicy (giới thiệu)

### 5. ConfigMap & Secret → [bài học](05-configmap-secret.md)
- ConfigMap: env, envFrom, mount file
- Secret: các loại, base64 không phải mã hóa
- Cập nhật config & reload app
- Bảo mật Secret: encryption at rest, External Secrets, Sealed Secrets
- Cấu hình Spring Boot qua ConfigMap/Secret

### 6. Namespace, Label & Selector → [bài học](06-namespace-label.md)
- Namespace: phân tách môi trường / team
- Label, Selector, Annotation
- ResourceQuota & LimitRange
- Quy ước đặt label (`app.kubernetes.io/*`)

## 🟡 Cấp độ 2: Trung cấp

### 7. Storage: PV, PVC & StatefulSet → [bài học](07-storage-statefulset.md)
- Volume: emptyDir, hostPath, configMap
- PersistentVolume, PersistentVolumeClaim, StorageClass
- Access modes, reclaim policy, dynamic provisioning
- StatefulSet: định danh ổn định, volumeClaimTemplates
- Chạy Postgres trên K8s: nên hay không?

### 8. Ingress & Gateway API ⭐ → [bài học](08-ingress-gateway.md)
- Ingress & Ingress Controller (ingress-nginx)
- Routing theo host/path, TLS
- cert-manager + Let's Encrypt
- Gateway API: Gateway, HTTPRoute (thế hệ tiếp theo của Ingress)

### 9. Probes, Resources & Autoscaling ⭐ → [bài học](09-probes-resources-autoscaling.md)
- liveness, readiness, startup probe
- requests & limits, QoS class, OOMKilled
- HorizontalPodAutoscaler (HPA), metrics-server
- VPA, Cluster Autoscaler (khái niệm)
- PodDisruptionBudget, graceful shutdown

### 10. Job, CronJob & DaemonSet → [bài học](10-job-cronjob-daemonset.md)
- Job: completions, parallelism, backoffLimit
- CronJob: lịch, concurrencyPolicy
- DaemonSet: agent chạy trên mọi node
- Chọn workload phù hợp: Deployment vs StatefulSet vs DaemonSet vs Job

### 11. Helm ⭐ → [bài học](11-helm.md)
- Chart, Release, Repository
- Template, values.yaml, helpers
- `install`, `upgrade`, `rollback`, `uninstall`
- Tự viết chart cho bookstore-api
- Kustomize: so sánh & khi nào dùng

### 12. RBAC & Security ⭐ → [bài học](12-rbac-security.md)
- Authentication vs Authorization trong K8s
- ServiceAccount, Role, ClusterRole, RoleBinding
- Pod Security Standards (restricted, baseline)
- securityContext: non-root, readOnlyRootFilesystem, capabilities
- NetworkPolicy chi tiết, quét image & policy (Kyverno/OPA)

## 🔴 Cấp độ 3: Nâng cao

### 13. Observability → [bài học](13-observability.md)
- Metrics: Prometheus, kube-prometheus-stack, ServiceMonitor
- Dashboard: Grafana
- Logging: Loki / EFK
- Tracing: OpenTelemetry
- Alerting: Alertmanager

### 14. GitOps & CI/CD → [bài học](14-gitops-cicd.md)
- CI build image → CD deploy lên cluster
- GitOps là gì, pull vs push
- Argo CD: Application, sync, self-heal
- Quản lý nhiều môi trường (dev/staging/prod)
- Progressive delivery (Argo Rollouts, giới thiệu)

### 15. Vận hành cluster → [bài học](15-cluster-operations.md)
- Dựng cluster với kubeadm
- Backup & restore etcd
- Nâng cấp phiên bản cluster
- Drain, cordon, taint & toleration, node affinity
- Troubleshooting: node NotReady, Pod Pending, DNS lỗi

### 16. Managed K8s, Operator & Service Mesh 🏆 → [bài học](16-cloud-operator-mesh.md)
- Managed Kubernetes: EKS, GKE, AKS (so sánh)
- CRD & Operator pattern
- Service Mesh: Istio / Linkerd (mTLS, traffic splitting)
- Chi phí & best practices production
- Lộ trình học tiếp & chứng chỉ (CKAD, CKA, CKS)

---

← [Docker Roadmap](../03-docker/ROADMAP.md) | [README](../README.md)
