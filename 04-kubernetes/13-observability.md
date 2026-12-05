# Bài 13: Observability

> Giai đoạn 4: Kubernetes · Cấp độ: 🔴 Nâng cao · [← Bài trước](12-rbac-security.md) · [Roadmap](ROADMAP.md) · [Bài sau →](14-gitops-cicd.md)

> **Bối cảnh:** ở [Docker Bài 10](../03-docker/10-logging-monitoring-debug.md) bạn đã xem log container và thử Prometheus + Grafana bằng Compose. Trên Kubernetes, pod sinh ra rồi biến mất, IP thay đổi, một request đi qua Ingress → API → Redis → Postgres. `kubectl logs` và `kubectl top` không còn đủ. Bài này dựng **ba trụ cột** — **metrics**, **logs**, **traces** — cùng **alerting** cho `bookstore-api`.

## 🎯 Mục tiêu

- Cài **kube-prometheus-stack** (Prometheus Operator, Prometheus, Alertmanager, Grafana, kube-state-metrics, node-exporter) bằng Helm.
- Cho Prometheus scrape `bookstore-api` bằng **ServiceMonitor**; viết PromQL cho RED metrics (Rate, Errors, Duration) và JVM.
- Dùng **Grafana**: datasource, dashboard có sẵn, dashboard dạng code.
- Thu log tập trung bằng **Loki + Grafana Alloy**, so sánh với EFK; truy vấn LogQL.
- Gắn **OpenTelemetry** tracing cho Spring Boot, nối trace ↔ log.
- Viết **PrometheusRule** và cấu hình **Alertmanager** route/receiver.

## 🧰 Chuẩn bị

- Cluster kind, **tối thiểu ~6 GB RAM** cấp cho Docker (stack này khá nặng).
- Helm 3/4 (Bài 11). `bookstore-api` có dependency `micrometer-registry-prometheus`:

```xml
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
</dependency>
```

```yaml
# application.yml
management:
  endpoints:
    web:
      exposure:
        include: health,info,prometheus
  metrics:
    tags:
      application: bookstore-api
    distribution:
      percentiles-histogram:
        http.server.requests: true      # sinh bucket để tính p95/p99 phía Prometheus
```

- Nếu đã áp NetworkPolicy default-deny ở Bài 12: thêm rule cho phép namespace `monitoring` vào cổng 8080 của `bookstore-api`.

## 📚 Lý thuyết

### Metrics: Prometheus, kube-prometheus-stack, ServiceMonitor

```
                       ┌─────────────────────── namespace monitoring ───────────────────────┐
 ServiceMonitor ──────►│ Prometheus Operator ──sinh config──► Prometheus ──alerts──► Alertmanager ──► Slack/Email
 PrometheusRule ──────►│                                         ▲  │ PromQL                         │
                       │                                         │  ▼                                │
                       │  node-exporter (DaemonSet) ── scrape ───┤ Grafana                           │
                       │  kube-state-metrics ───────── scrape ───┤                                   │
                       └─────────────────────────────────────────┼───────────────────────────────────┘
                          kubelet/cAdvisor ─────────── scrape ───┤
                          bookstore-api /actuator/prometheus ────┘  (pull, mặc định 30s)
```

- **Prometheus**: TSDB, mô hình **pull** — định kỳ scrape endpoint `/metrics` dạng text. Mỗi time series = tên metric + label.
- **Prometheus Operator**: định nghĩa CRD (`Prometheus`, `ServiceMonitor`, `PodMonitor`, `PrometheusRule`, `Alertmanager`, `AlertmanagerConfig`) — bạn khai báo "scrape service nào" bằng YAML thay vì sửa `prometheus.yml`.
- **kube-state-metrics**: trạng thái object K8s (`kube_deployment_status_replicas_available`, `kube_pod_container_status_restarts_total`...). **node-exporter**: CPU/RAM/disk của node. **cAdvisor** (trong kubelet): tài nguyên từng container (`container_cpu_usage_seconds_total`, `container_memory_working_set_bytes`).
- metrics-server (Bài 9) ≠ Prometheus: metrics-server chỉ giữ giá trị hiện tại cho HPA/`kubectl top`.

Bốn kiểu metric: **counter** (chỉ tăng — dùng với `rate()`), **gauge** (lên xuống), **histogram** (bucket `_bucket`, `_sum`, `_count`), **summary**.

ServiceMonitor cho `bookstore-api`:

```yaml
# servicemonitor.yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: bookstore-api
  namespace: bookstore
  labels:
    release: kube-prometheus-stack   # mặc định Prometheus của chart chỉ chọn ServiceMonitor có label này
spec:
  selector:
    matchLabels:
      app.kubernetes.io/name: bookstore-api   # label của SERVICE (không phải pod)
  namespaceSelector:
    matchNames: [bookstore]
  endpoints:
    - port: http                     # TÊN port trong Service
      path: /actuator/prometheus
      interval: 30s
```

PromQL cho RED + JVM (metric của Spring Boot/Micrometer):

```promql
# Rate: request/giây theo URI
sum by (uri) (rate(http_server_requests_seconds_count{namespace="bookstore"}[5m]))

# Errors: tỷ lệ lỗi 5xx
sum(rate(http_server_requests_seconds_count{namespace="bookstore", status=~"5.."}[5m]))
  / sum(rate(http_server_requests_seconds_count{namespace="bookstore"}[5m]))

# Duration: p95 latency
histogram_quantile(0.95,
  sum by (le) (rate(http_server_requests_seconds_bucket{namespace="bookstore"}[5m])))

# Heap đang dùng theo pod
sum by (pod) (jvm_memory_used_bytes{namespace="bookstore", area="heap"})

# Pod restart trong 1 giờ (kube-state-metrics)
increase(kube_pod_container_status_restarts_total{namespace="bookstore"}[1h]) > 0

# CPU bị throttle (cAdvisor) — liên hệ Bài 9
rate(container_cpu_cfs_throttled_periods_total{namespace="bookstore"}[5m])
  / rate(container_cpu_cfs_periods_total{namespace="bookstore"}[5m])
```

> **Cardinality**: mỗi tổ hợp label là một series. Đừng gắn label có giá trị không giới hạn (userId, orderId, URL thô có ID). Micrometer dùng URI template (`/api/books/{id}`) để tránh điều này.

### Dashboard: Grafana

Grafana là lớp hiển thị, đọc từ nhiều datasource: Prometheus (metrics), Loki (logs), Tempo/Jaeger (traces). kube-prometheus-stack cài sẵn Grafana + datasource Prometheus + nhiều dashboard (Kubernetes / Compute Resources / Namespace (Pods), Node Exporter...).

Quản lý dashboard **dạng code**: sidecar của Grafana trong chart tự nạp mọi ConfigMap có label `grafana_dashboard: "1"`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: bookstore-api-dashboard
  namespace: monitoring
  labels:
    grafana_dashboard: "1"
data:
  bookstore-api.json: |
    {
      "title": "Bookstore API",
      "uid": "bookstore-api",
      "schemaVersion": 39,
      "panels": [
        {
          "type": "timeseries", "title": "Requests/s", "gridPos": {"x":0,"y":0,"w":12,"h":8},
          "targets": [{"expr": "sum by (uri) (rate(http_server_requests_seconds_count{namespace=\"bookstore\"}[5m]))"}]
        },
        {
          "type": "timeseries", "title": "p95 latency (s)", "gridPos": {"x":12,"y":0,"w":12,"h":8},
          "targets": [{"expr": "histogram_quantile(0.95, sum by (le) (rate(http_server_requests_seconds_bucket{namespace=\"bookstore\"}[5m])))"}]
        }
      ]
    }
```

Thực tế: dựng dashboard trên UI, **Export → JSON**, lưu vào Git. Dashboard cộng đồng cho JVM/Micrometer có thể import theo ID từ grafana.com (ví dụ "JVM (Micrometer)") — kiểm tra metric name khớp phiên bản Micrometer.

### Logging: Loki / EFK

Nguyên tắc: app ghi log ra **stdout/stderr** (không ghi file), container runtime lưu ở `/var/log/pods/...` trên node; một **agent** (thường là DaemonSet) đọc và đẩy về backend tập trung.

```
Pod (stdout) ──► /var/log/pods/<ns>_<pod>_<uid>/<container>/0.log (trên node)
                              │
                 agent: Grafana Alloy / Fluent Bit / Vector
                              │ gắn label namespace, pod, container, app
              ┌───────────────┴────────────────┐
              ▼                                ▼
        Loki (index label, nén chunk)    Elasticsearch/OpenSearch (full-text index)
              ▼                                ▼
           Grafana                          Kibana / OpenSearch Dashboards
```

| | Loki + Alloy + Grafana | EFK (Elasticsearch/OpenSearch + Fluent Bit + Kibana) |
|---|---|---|
| Index | Chỉ index **label**, nội dung nén | Index toàn văn |
| Chi phí lưu trữ | Thấp (object storage) | Cao hơn (RAM, disk) |
| Tìm kiếm | Lọc theo label rồi grep — nhanh nếu label tốt | Full-text, aggregation mạnh |
| Hệ sinh thái | Cùng Grafana với metrics/traces | Kibana, phân tích log mạnh |

> **Promtail** (agent cũ của Loki) đã ngừng phát triển và hết hỗ trợ trong 2026; dùng **Grafana Alloy** (hoặc Fluent Bit, Vector, OpenTelemetry Collector) cho hệ thống mới.

LogQL:

```logql
{namespace="bookstore", app="bookstore-api"} |= "ERROR"
{namespace="bookstore", app="bookstore-api"} | json | level="ERROR" | line_format "{{.message}}"
sum by (pod) (count_over_time({namespace="bookstore"} |= "Exception" [5m]))
```

Nên log **JSON có cấu trúc** — Spring Boot 3.4+ hỗ trợ sẵn: `logging.structured.format.console: ecs` (hoặc `logstash`, `gelf`).

### Tracing: OpenTelemetry

**Trace** = cây **span** mô tả một request đi qua nhiều service; context lan truyền qua header W3C `traceparent`. **OpenTelemetry (OTel)** là chuẩn mở (CNCF) gồm API/SDK, giao thức **OTLP** và **Collector**.

```
bookstore-api (Micrometer Tracing + OTel bridge, hoặc OTel Java agent)
     │ OTLP (gRPC 4317 / HTTP 4318)
     ▼
OpenTelemetry Collector:  receivers ─► processors (batch, k8sattributes) ─► exporters
     │
     ├──► Tempo / Jaeger (traces)
     ├──► Prometheus (metrics, tùy chọn)
     └──► Loki (logs, tùy chọn)
```

Hai cách gắn vào Spring Boot:

| Cách | Làm gì | Ghi chú |
|------|--------|---------|
| **Micrometer Tracing** + `micrometer-tracing-bridge-otel` + `opentelemetry-exporter-otlp` | Cấu hình bằng property | Tích hợp sâu với Spring; traceId tự vào log (Boot 3.2+) |
| **OTel Java agent** (`-javaagent:opentelemetry-javaagent.jar`) | Zero-code, tự instrument JDBC, Redis, HTTP client... | Cấu hình bằng biến `OTEL_*`; OTel Operator có thể tự inject |

Cấu hình Micrometer Tracing (Spring Boot 3.x — Spring Boot 4 có thay đổi starter/property, kiểm tra docs bản bạn dùng):

```yaml
management:
  tracing:
    sampling:
      probability: 0.1          # 10% request; lab có thể đặt 1.0
  otlp:
    tracing:
      endpoint: http://otel-collector.monitoring.svc:4318/v1/traces
```

Hoặc OTel agent qua env trong Deployment:

```yaml
          env:
            - name: JAVA_TOOL_OPTIONS
              value: "-javaagent:/otel/opentelemetry-javaagent.jar -XX:MaxRAMPercentage=70"
            - name: OTEL_SERVICE_NAME
              value: bookstore-api
            - name: OTEL_EXPORTER_OTLP_ENDPOINT
              value: http://otel-collector.monitoring.svc:4318
            - name: OTEL_RESOURCE_ATTRIBUTES
              value: deployment.environment=dev,service.namespace=bookstore
```

Cấu hình Collector tối thiểu (traces → Tempo):

```yaml
receivers:
  otlp:
    protocols:
      grpc: { endpoint: 0.0.0.0:4317 }
      http: { endpoint: 0.0.0.0:4318 }
processors:
  batch: {}
exporters:
  otlp:
    endpoint: tempo.monitoring.svc:4317
    tls: { insecure: true }
service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]
      exporters: [otlp]
```

Liên kết ba trụ cột: log chứa `traceId` → Grafana cấu hình "derived field" trên datasource Loki để click từ log sang trace; exemplar trên biểu đồ latency trỏ tới trace cụ thể.

### Alerting: Alertmanager

Prometheus **đánh giá rule** và gửi alert đang firing tới **Alertmanager**; Alertmanager lo **gom nhóm** (group), **chống trùng** (dedupe), **im lặng** (silence), **ức chế** (inhibit) và **định tuyến** tới receiver.

```yaml
# prometheusrule.yaml
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: bookstore-api
  namespace: bookstore
  labels:
    release: kube-prometheus-stack
spec:
  groups:
    - name: bookstore-api
      rules:
        - alert: BookstoreApiHighErrorRate
          expr: |
            sum(rate(http_server_requests_seconds_count{namespace="bookstore", status=~"5.."}[5m]))
              / sum(rate(http_server_requests_seconds_count{namespace="bookstore"}[5m])) > 0.05
          for: 5m
          labels:
            severity: critical
            team: bookstore
          annotations:
            summary: "bookstore-api lỗi 5xx > 5%"
            description: "Tỷ lệ lỗi hiện tại {{ $value | humanizePercentage }}."
            runbook_url: "https://wiki.example.com/runbooks/bookstore-api-errors"
        - alert: BookstoreApiPodRestarting
          expr: increase(kube_pod_container_status_restarts_total{namespace="bookstore"}[15m]) > 2
          for: 0m
          labels:
            severity: warning
            team: bookstore
          annotations:
            summary: "Pod {{ $labels.pod }} restart nhiều lần trong 15 phút"
```

Định tuyến Alertmanager qua values của chart:

```yaml
# kps-values.yaml (phần alertmanager)
alertmanager:
  config:
    route:
      receiver: "null"
      group_by: ["alertname", "namespace"]
      group_wait: 30s
      group_interval: 5m
      repeat_interval: 4h
      routes:
        - receiver: bookstore-slack
          matchers: ['team="bookstore"']
    receivers:
      - name: "null"
      - name: bookstore-slack
        slack_configs:
          - api_url_file: /etc/alertmanager/secrets/slack-webhook/url   # Secret mount qua alertmanagerSpec.secrets
            channel: "#bookstore-alerts"
            send_resolved: true
```

Nguyên tắc alert tốt: alert theo **triệu chứng** người dùng thấy (error rate, latency, SLO burn rate) hơn là nguyên nhân (CPU 80%); mỗi alert có **runbook**; `severity` phân biệt "đánh thức người trực" và "xem trong giờ hành chính".

## 🧪 Thực hành (Lab)

**Mục tiêu:** dựng kube-prometheus-stack, scrape `bookstore-api`, xem dashboard, bắn alert; (tùy chọn) Loki + Alloy.

**Bước 1 — Cài kube-prometheus-stack**

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm upgrade --install kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace --wait --timeout 10m
kubectl get pod -n monitoring
```

Kết quả mong đợi (minh họa): các pod `alertmanager-kube-prometheus-stack-alertmanager-0`, `prometheus-kube-prometheus-stack-prometheus-0`, `kube-prometheus-stack-grafana-...`, `kube-prometheus-stack-operator-...`, `kube-prometheus-stack-kube-state-metrics-...`, `kube-prometheus-stack-prometheus-node-exporter-...` (mỗi node một pod) đều Running.

> Ghi chú: pin `--version` của chart trong môi trường thật và đọc release notes trước khi nâng cấp (CRD của operator không được Helm tự nâng cấp). Trên kind, vài target control-plane (etcd, scheduler, controller-manager) có thể `DOWN` vì chỉ lắng nghe 127.0.0.1 — bình thường trong lab.

**Bước 2 — ServiceMonitor**

Đảm bảo Service `bookstore-api` có label `app.kubernetes.io/name: bookstore-api` và port tên `http` (chart Bài 11 đã có).

```bash
kubectl apply -f servicemonitor.yaml
kubectl port-forward -n monitoring svc/prometheus-operated 9090:9090
```

Mở `http://localhost:9090/targets` → có nhóm `serviceMonitor/bookstore/bookstore-api/0`, trạng thái `UP`. Nếu không thấy: kiểm tra label `release`, label Service, tên port, NetworkPolicy.

Tạo tải (Bài 9, Bước 5) rồi chạy các truy vấn PromQL ở trên trong tab Graph.

**Bước 3 — Grafana**

```bash
kubectl get secret -n monitoring kube-prometheus-stack-grafana \
  -o jsonpath='{.data.admin-password}' | base64 -d; echo
kubectl port-forward -n monitoring svc/kube-prometheus-stack-grafana 3000:80
```

Đăng nhập `admin` / mật khẩu vừa in. Mở **Dashboards → Kubernetes / Compute Resources / Namespace (Pods)**, chọn namespace `bookstore`. Apply ConfigMap dashboard `bookstore-api-dashboard` ở trên → sau ~1 phút xuất hiện dashboard "Bookstore API".

**Bước 4 — Alert**

Để thấy nhanh trong lab, sửa `for: 5m` thành `for: 1m` ở rule error rate.

```bash
kubectl apply -f prometheusrule.yaml
kubectl scale statefulset postgres -n bookstore --replicas=0     # API trả 5xx cho /api/books
# chạy tải tới /api/books trong 2–3 phút
kubectl port-forward -n monitoring svc/alertmanager-operated 9093:9093
```

Kết quả mong đợi: trong Prometheus `/alerts`, `BookstoreApiHighErrorRate` chuyển `Pending` → `Firing`; Alertmanager UI `http://localhost:9093` hiển thị alert với label `team="bookstore"`. Khôi phục Postgres → alert `resolved`.

> Nếu readiness của API có kiểm tra `db` (Bài 9), pod sẽ NotReady và Ingress trả 503 thay vì API trả 500 — khi đó rule theo metric của app không tăng. Thử alert `kube_deployment_status_replicas_available{namespace="bookstore"} == 0` như một bài tập.

**Bước 5 (tùy chọn) — Loki + Alloy**

```yaml
# loki-values.yaml — chế độ monolithic cho lab; key có thể đổi theo version chart, đối chiếu docs Loki
deploymentMode: SingleBinary
loki:
  auth_enabled: false
  commonConfig:
    replication_factor: 1
  storage:
    type: filesystem
  schemaConfig:
    configs:
      - from: "2024-04-01"
        store: tsdb
        object_store: filesystem
        schema: v13
        index: { prefix: loki_index_, period: 24h }
singleBinary:
  replicas: 1
read: { replicas: 0 }
write: { replicas: 0 }
backend: { replicas: 0 }
chunksCache: { enabled: false }
resultsCache: { enabled: false }
```

```yaml
# alloy-values.yaml
controller:
  type: deployment          # 1 bản đọc log qua API server — đủ cho lab
alloy:
  configMap:
    content: |-
      discovery.kubernetes "pods" {
        role = "pod"
      }
      discovery.relabel "pods" {
        targets = discovery.kubernetes.pods.targets
        rule {
          source_labels = ["__meta_kubernetes_namespace"]
          target_label  = "namespace"
        }
        rule {
          source_labels = ["__meta_kubernetes_pod_name"]
          target_label  = "pod"
        }
        rule {
          source_labels = ["__meta_kubernetes_pod_container_name"]
          target_label  = "container"
        }
        rule {
          source_labels = ["__meta_kubernetes_pod_label_app_kubernetes_io_name"]
          target_label  = "app"
        }
      }
      loki.source.kubernetes "pods" {
        targets    = discovery.relabel.pods.output
        forward_to = [loki.write.default.receiver]
      }
      loki.write "default" {
        endpoint {
          url = "http://loki-gateway.monitoring.svc/loki/api/v1/push"
        }
      }
```

```bash
helm repo add grafana https://grafana.github.io/helm-charts
helm upgrade --install loki grafana/loki -n monitoring -f loki-values.yaml --wait --timeout 10m
helm upgrade --install alloy grafana/alloy -n monitoring -f alloy-values.yaml --wait
```

Trong Grafana: **Connections → Data sources → Add → Loki**, URL `http://loki-gateway.monitoring.svc`. Vào **Explore**, chạy `{namespace="bookstore", app="bookstore-api"}`. Kết quả mong đợi: thấy log Spring Boot từ mọi replica, lọc được theo `pod`.

**Bước 6 — Dọn dẹp** (stack tốn RAM)

```bash
helm uninstall alloy loki kube-prometheus-stack -n monitoring
kubectl get crd | grep monitoring.coreos.com     # CRD vẫn còn — xóa tay nếu muốn sạch hoàn toàn
```

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Nguyên nhân | Cách xử lý |
|-----|-------------|-----------|
| ServiceMonitor tạo rồi nhưng không có target | Thiếu label `release`, selector chọn label pod thay vì Service, sai tên port | Đối chiếu `serviceMonitorSelector` trong `kubectl get prometheus -n monitoring -o yaml` |
| Target `DOWN` `context deadline exceeded` | NetworkPolicy chặn, sai path | Cho phép ingress từ `monitoring`; `curl` thử `/actuator/prometheus` |
| Prometheus OOM, chậm | Cardinality cao | Bỏ label động; `metric_relabel_configs` drop metric thừa |
| `histogram_quantile` trả rỗng | Không bật percentiles-histogram | Bật `management.metrics.distribution.percentiles-histogram` |
| Alert "bão" lúc sự cố | Mỗi pod/endpoint một alert, không group | `group_by`, inhibit rule, alert theo triệu chứng |
| Log mất khi pod bị xóa | Chỉ dùng `kubectl logs` | Agent đẩy log tập trung |
| Loki chậm, tốn tài nguyên | Label cardinality cao (đưa pod IP, request ID vào label) | Label ít, giá trị hữu hạn; nội dung để trong log line |

**Best practices:**
- Chuẩn hóa: RED cho service, USE (Utilization, Saturation, Errors) cho tài nguyên; định nghĩa **SLO** và alert theo burn rate.
- Mọi thứ dạng code: ServiceMonitor/PrometheusRule đi kèm chart của app (Bài 11), dashboard JSON trong Git, quản lý bằng GitOps (Bài 14).
- Log JSON có `traceId`; không log dữ liệu nhạy cảm; đặt retention phù hợp chi phí.
- Sampling trace hợp lý (head sampling 5–10%, hoặc tail sampling trong Collector giữ trace lỗi/chậm).
- Giám sát chính hệ thống giám sát (alert `Watchdog` luôn firing để phát hiện pipeline alert chết).

## 💼 Câu hỏi phỏng vấn

1. Ba trụ cột của observability là gì, mỗi cái trả lời câu hỏi gì?
<details><summary>Đáp án</summary>

Metrics (số liệu tổng hợp theo thời gian: có vấn đề không, mức độ ra sao), logs (sự kiện chi tiết: chuyện gì đã xảy ra), traces (đường đi của một request qua các service: chậm/lỗi ở đâu). Kết hợp qua label chung và traceId.
</details>

2. Prometheus pull model khác push model thế nào? Job ngắn hạn thì sao?
<details><summary>Đáp án</summary>

Prometheus chủ động scrape endpoint của target theo chu kỳ, nhờ service discovery biết target nào tồn tại, và `up` cho biết target có sống không. Push thì client gửi về. Job ngắn hạn có thể kết thúc trước khi bị scrape → dùng Pushgateway (hạn chế) hoặc gửi OTLP tới Collector.
</details>

3. ServiceMonitor là gì? Vì sao Prometheus không nhận ServiceMonitor của tôi?
<details><summary>Đáp án</summary>

CRD của Prometheus Operator mô tả cách scrape các endpoint sau một Service (selector Service, tên port, path, interval). Operator chuyển nó thành cấu hình scrape. Không nhận thường do label không khớp `serviceMonitorSelector` (ví dụ thiếu `release: <tên release>`), namespace không nằm trong `serviceMonitorNamespaceSelector`, selector khớp label pod thay vì Service, hoặc tên port sai.
</details>

4. Vì sao dùng `rate()` với counter? Tính p95 latency thế nào?
<details><summary>Đáp án</summary>

Counter chỉ tăng và reset khi process restart; `rate()` tính tốc độ tăng mỗi giây trong cửa sổ, tự xử lý reset. p95: `histogram_quantile(0.95, sum by (le) (rate(<metric>_bucket[5m])))` — cần metric dạng histogram có bucket, aggregate giữ label `le`.
</details>

5. Loki khác Elasticsearch ở điểm nào?
<details><summary>Đáp án</summary>

Loki chỉ index label (namespace, app, pod), nội dung log nén lưu trên object storage → rẻ, vận hành nhẹ, tìm theo label rồi lọc nội dung. Elasticsearch index toàn văn → tìm kiếm và phân tích mạnh nhưng tốn RAM/disk hơn nhiều.
</details>

6. OpenTelemetry Collector có vai trò gì?
<details><summary>Đáp án</summary>

Thành phần trung gian nhận telemetry (OTLP và nhiều định dạng khác), xử lý (batch, lọc, sampling, thêm thuộc tính Kubernetes) và xuất tới một hoặc nhiều backend. Giúp app không phụ thuộc backend, đổi Jaeger sang Tempo hay vendor khác chỉ bằng cấu hình Collector.
</details>

7. Alertmanager làm gì mà Prometheus không làm?
<details><summary>Đáp án</summary>

Prometheus chỉ đánh giá rule và gửi alert. Alertmanager gom nhóm alert liên quan, loại trùng giữa các bản Prometheus HA, định tuyến theo label tới receiver (Slack, PagerDuty, email), silence trong bảo trì và inhibit (ví dụ cluster down thì không gửi hàng trăm alert pod).
</details>

8. Thế nào là một alert tốt?
<details><summary>Đáp án</summary>

Hành động được (actionable), dựa trên triệu chứng ảnh hưởng người dùng hoặc SLO, có ngưỡng và `for` tránh dao động, có severity rõ, có runbook mô tả cách xử lý, không trùng lặp. Alert không cần hành động nên chuyển thành dashboard hoặc báo cáo.
</details>

## 🏋️ Bài tập

**Cơ bản**
- Thêm panel heap JVM, số thread, GC pause vào dashboard "Bookstore API" và lưu JSON vào Git.
- Viết alert `BookstoreApiDown` dùng `kube_deployment_status_replicas_available` hoặc `absent(up{...} == 1)`.

**Trung bình**
- Chuyển ServiceMonitor và PrometheusRule vào chart Helm `bookstore-api` (bật bằng `metrics.serviceMonitor.enabled`).
- Cấu hình Alertmanager gửi tới một webhook receiver test (ví dụ một pod echo server) và xác minh payload; thêm silence trong 30 phút bằng UI.

**Nâng cao**
- Cài Tempo + OTel Collector, bật tracing cho `bookstore-api`, cấu hình Grafana đi từ log (traceId) sang trace và từ exemplar trên biểu đồ latency sang trace.
- Định nghĩa SLO 99.5% thành công trong 30 ngày, viết recording rule và alert multi-window multi-burn-rate.

## 🔗 Tài liệu tham khảo

- [Prometheus – Overview](https://prometheus.io/docs/introduction/overview/)
- [Prometheus – Querying basics](https://prometheus.io/docs/prometheus/latest/querying/basics/)
- [Prometheus – Alerting rules](https://prometheus.io/docs/prometheus/latest/configuration/alerting_rules/)
- [Prometheus – Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/)
- [Grafana documentation](https://grafana.com/docs/grafana/latest/)
- [Grafana Loki documentation](https://grafana.com/docs/loki/latest/)
- [Grafana Alloy documentation](https://grafana.com/docs/alloy/latest/)
- [OpenTelemetry documentation](https://opentelemetry.io/docs/)
- [OpenTelemetry Collector](https://opentelemetry.io/docs/collector/)
- [OpenTelemetry Java agent](https://opentelemetry.io/docs/zero-code/java/agent/)
- [Kubernetes – Logging Architecture](https://kubernetes.io/docs/concepts/cluster-administration/logging/)
- [Kubernetes – Tools for Monitoring Resources](https://kubernetes.io/docs/tasks/debug/debug-cluster/resource-usage-monitoring/)
