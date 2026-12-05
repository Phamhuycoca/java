# Bài 11: Helm ⭐

> Giai đoạn 4: Kubernetes · Cấp độ: 🟡 Trung cấp · [← Bài trước](10-job-cronjob-daemonset.md) · [Roadmap](ROADMAP.md) · [Bài sau →](12-rbac-security.md)

> **Bối cảnh:** sau 10 bài, thư mục `k8s/` của `bookstore-api` đã có Deployment, Service, Ingress, ConfigMap, HPA, PDB... Muốn deploy lên dev/staging/prod với image tag, số replica, domain khác nhau, ta đang copy-paste YAML và sửa tay. **Helm** là "package manager" của Kubernetes: đóng gói manifest thành **chart** có tham số, cài/nâng cấp/rollback như một đơn vị. Cuối bài so sánh với **Kustomize** — cách tiếp cận không dùng template.

## 🎯 Mục tiêu

- Hiểu **Chart**, **Release**, **Repository** (HTTP và OCI) và vòng đời release.
- Viết template Go với `values.yaml`, `_helpers.tpl`, `include`, `toYaml`, `nindent`, `range`, `with`, `required`.
- Thành thạo `helm install/upgrade/rollback/uninstall`, `lint`, `template`, `history`, `get`.
- Tự viết chart hoàn chỉnh cho `bookstore-api` và cài nhiều môi trường bằng values file.
- So sánh Helm và Kustomize, biết khi nào dùng cái nào (hoặc kết hợp).

## 🧰 Chuẩn bị

- Cluster kind, namespace `bookstore` có Postgres, Redis, Secret `bookstore-db` (Bài 5–7), ingress controller (Bài 8).
- Cài Helm theo [hướng dẫn chính thức](https://helm.sh/docs/intro/install/). Kiểm tra:

```bash
helm version
# Output minh họa:
# version.BuildInfo{Version:"v3.18.4", GitCommit:"...", GoVersion:"go1.24.4"}
```

> **Helm 3 vs Helm 4:** Helm 4 ra mắt cuối 2025; chart `apiVersion: v2` vẫn dùng được. Một số cờ được đổi tên (ví dụ `--atomic` → `--rollback-on-failure`, `--force` → `--force-replace`) và Helm 4 mặc định dùng server-side apply cho release mới. Bài này dùng cú pháp chung; khi một cờ khác nhau sẽ ghi chú — luôn kiểm tra `helm <lệnh> --help` của bản bạn cài.

## 📚 Lý thuyết

### Chart, Release, Repository

| Khái niệm | Là gì | Tương tự |
|-----------|-------|----------|
| **Chart** | Gói gồm template + giá trị mặc định + metadata | Một package `.deb`/Maven artifact |
| **Release** | Một **lần cài** chart vào cluster với tên + namespace riêng | Một instance đang chạy |
| **Revision** | Mỗi `install/upgrade/rollback` tạo revision mới của release | Một version trong lịch sử |
| **Repository** | Nơi lưu chart: HTTP repo (`index.yaml`) hoặc **OCI registry** | Maven Central / Docker registry |

```
   values.yaml + -f values-prod.yaml + --set image.tag=1.2.0
                         │
 chart/templates/*.yaml ─┼─► Helm render (Go template) ─► manifest YAML ─► kube-apiserver
                         │
                         └─► lưu trạng thái release: Secret
                             sh.helm.release.v1.<release>.v<revision> (trong namespace của release)
```

Một chart có thể cài nhiều lần (release `bookstore-dev`, `bookstore-staging`). Helm 3+ **không có Tiller**, quyền hạn là quyền của kubeconfig người chạy lệnh.

Dùng chart cộng đồng:

```bash
# HTTP repository
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
helm search repo prometheus-community/kube-prometheus-stack
helm show values prometheus-community/kube-prometheus-stack > kps-values.yaml

# OCI registry (không cần repo add)
helm show chart oci://ghcr.io/<user>/charts/bookstore-api --version 0.1.0
```

> Kho chart Bitnami (rất phổ biến cho Postgres/Redis) đã thay đổi chính sách phân phối image/chart miễn phí từ 2025. Trước khi dùng bất kỳ chart bên thứ ba nào, đọc README hiện tại về nguồn image và bản quyền.

### Template, values.yaml, helpers

Cấu trúc chart:

```
bookstore-api/
├── Chart.yaml            # metadata: name, version (của chart), appVersion (của app)
├── values.yaml           # giá trị mặc định
├── values.schema.json    # (tùy chọn) JSON Schema để validate values
├── charts/               # chart phụ thuộc (dependencies)
└── templates/
    ├── _helpers.tpl      # template con tái sử dụng (file bắt đầu bằng _ không render ra manifest)
    ├── configmap.yaml
    ├── deployment.yaml
    ├── service.yaml
    ├── ingress.yaml
    ├── hpa.yaml
    ├── serviceaccount.yaml
    └── NOTES.txt         # in ra sau khi install
```

Đối tượng có sẵn trong template:

| Đối tượng | Ví dụ |
|-----------|-------|
| `.Values` | `.Values.image.tag` |
| `.Release` | `.Release.Name`, `.Release.Namespace`, `.Release.IsUpgrade`, `.Release.Service` (= `Helm`) |
| `.Chart` | `.Chart.Name`, `.Chart.Version`, `.Chart.AppVersion` |
| `.Capabilities` | `.Capabilities.KubeVersion`, `.Capabilities.APIVersions.Has "autoscaling/v2"` |
| `.Template` | `.Template.BasePath` |

Cú pháp hay dùng:

| Cú pháp | Tác dụng |
|---------|----------|
| `{{ .Values.x }}` / `{{- ... -}}` | In giá trị; `-` xóa khoảng trắng/xuống dòng bên trái/phải |
| `{{ include "name" . \| nindent 4 }}` | Gọi template con, thụt lề 4 và xuống dòng trước |
| `{{ toYaml .Values.resources \| nindent 12 }}` | Chèn nguyên khối YAML |
| `{{- with .Values.nodeSelector }} ... {{- end }}` | Chỉ render khi có giá trị; đổi `.` thành giá trị đó |
| `{{- range .Values.hosts }} ... {{- end }}` | Lặp; trong `range` dùng `$` để trỏ về gốc |
| `{{ .Values.x \| default "abc" \| quote }}` | Giá trị mặc định, bọc nháy |
| `{{ required "msg" .Values.x }}` | Báo lỗi nếu thiếu |
| `{{ include (print $.Template.BasePath "/configmap.yaml") . \| sha256sum }}` | Checksum để pod restart khi ConfigMap đổi |

Thứ tự ưu tiên values (sau thắng trước): `values.yaml` của chart → `-f file1.yaml` → `-f file2.yaml` → `--set`/`--set-string`.

### `install`, `upgrade`, `rollback`, `uninstall`

```bash
helm install bookstore-api ./bookstore-api -n bookstore --create-namespace -f values-dev.yaml
helm upgrade bookstore-api ./bookstore-api -n bookstore -f values-dev.yaml --set image.tag=1.2.0
helm upgrade --install bookstore-api ./bookstore-api -n bookstore -f values-dev.yaml \
  --wait --timeout 5m        # idempotent: chưa có thì install — dùng trong CI
helm list -n bookstore
helm history bookstore-api -n bookstore
helm rollback bookstore-api 1 -n bookstore     # về revision 1 (tạo revision MỚI)
helm uninstall bookstore-api -n bookstore      # xóa tài nguyên + lịch sử (--keep-history để giữ)
```

Output minh họa:

```
$ helm history bookstore-api -n bookstore
REVISION  UPDATED                   STATUS      CHART                APP VERSION  DESCRIPTION
1         Sat Dec  5 09:10:11 2026  superseded  bookstore-api-0.1.0  1.1.0        Install complete
2         Sat Dec  5 09:20:42 2026  superseded  bookstore-api-0.1.0  1.1.0        Upgrade complete
3         Sat Dec  5 09:25:03 2026  deployed    bookstore-api-0.1.0  1.1.0        Rollback to 1
```

Lệnh kiểm tra trước/sau khi cài:

```bash
helm lint ./bookstore-api -f values-prod.yaml                 # kiểm tra cú pháp, best practices
helm template bookstore-api ./bookstore-api -f values-prod.yaml  # render ra stdout, không cần cluster
helm upgrade --install ... --dry-run=server                   # render + validate với API server
helm get values bookstore-api -n bookstore                    # values người dùng đã truyền
helm get manifest bookstore-api -n bookstore                  # manifest thực tế đã apply
```

- `--wait`: chờ tài nguyên Ready (Deployment đủ pod sẵn sàng) mới báo thành công.
- Tự rollback khi upgrade thất bại: Helm 3 dùng `--atomic`; Helm 4 dùng `--rollback-on-failure`.
- Plugin `helm-diff` (`helm diff upgrade ...`) xem trước thay đổi — rất nên dùng trong CI.

**Hooks**: chạy tài nguyên (thường là Job) tại thời điểm đặc biệt: `pre-install`, `pre-upgrade`, `post-install`, `pre-delete`, `test`... Ví dụ migration Flyway (Bài 10) trước mỗi upgrade:

```yaml
# templates/migrate-job.yaml (rút gọn)
apiVersion: batch/v1
kind: Job
metadata:
  name: {{ include "bookstore-api.fullname" . }}-migrate
  annotations:
    "helm.sh/hook": pre-install,pre-upgrade
    "helm.sh/hook-weight": "0"
    "helm.sh/hook-delete-policy": before-hook-creation,hook-succeeded
spec:
  backoffLimit: 2
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: flyway
          image: flyway/flyway:11
          args: ["migrate"]
          # env FLYWAY_URL/USER/PASSWORD như Bài 10
```

> Tài nguyên hook **không** được Helm quản lý như phần còn lại của release (không bị xóa khi uninstall, không rollback). Ở `pre-install`, ConfigMap/Secret của chính chart chưa tồn tại — hook chỉ được tham chiếu tài nguyên có sẵn.

### Tự viết chart cho bookstore-api

**`Chart.yaml`**

```yaml
apiVersion: v2
name: bookstore-api
description: Spring Boot bookstore API
type: application
version: 0.1.0          # version của CHART (SemVer) — tăng mỗi khi sửa chart
appVersion: "1.1.0"     # version của APP — dùng làm image tag mặc định
maintainers:
  - name: platform-team
```

**`values.yaml`**

```yaml
replicaCount: 2

image:
  repository: ghcr.io/<user>/bookstore-api
  tag: ""                       # rỗng → dùng .Chart.AppVersion
  pullPolicy: IfNotPresent

imagePullSecrets: []
nameOverride: ""
fullnameOverride: ""

serviceAccount:
  create: true
  name: ""
  automount: false              # app không gọi Kubernetes API → không mount token

podAnnotations: {}

podSecurityContext:
  runAsNonRoot: true
  runAsUser: 10001
  seccompProfile:
    type: RuntimeDefault

securityContext:
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: true
  capabilities:
    drop: ["ALL"]

# Biến môi trường không nhạy cảm → ConfigMap
config:
  SPRING_PROFILES_ACTIVE: prod
  SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/bookstore
  SPRING_DATASOURCE_USERNAME: bookstore
  SPRING_DATA_REDIS_HOST: redis

javaToolOptions: "-XX:MaxRAMPercentage=70 -XX:+ExitOnOutOfMemoryError"

# Secret tạo ngoài chart (kubectl / External Secrets / Sealed Secrets), cần key "password"
existingSecret: bookstore-db

service:
  type: ClusterIP
  port: 80

ingress:
  enabled: false
  className: nginx              # đổi theo controller của bạn (Bài 8). Lưu ý: ingress-nginx đã retire từ ~3/2026, xem cảnh báo ở Bài 8
  annotations: {}
  hosts:
    - host: bookstore.local
      paths:
        - path: /
          pathType: Prefix
  tls: []
  #  - secretName: bookstore-tls
  #    hosts: [bookstore.example.com]

resources:
  requests:
    cpu: 250m
    memory: 768Mi
  limits:
    memory: 768Mi

startupProbe:
  httpGet: { path: /actuator/health/liveness, port: http }
  periodSeconds: 5
  failureThreshold: 30
  timeoutSeconds: 3
livenessProbe:
  httpGet: { path: /actuator/health/liveness, port: http }
  periodSeconds: 10
  timeoutSeconds: 3
readinessProbe:
  httpGet: { path: /actuator/health/readiness, port: http }
  periodSeconds: 5
  timeoutSeconds: 3

terminationGracePeriodSeconds: 45
preStopSleepSeconds: 5

autoscaling:
  enabled: false
  minReplicas: 2
  maxReplicas: 10
  targetCPUUtilizationPercentage: 70

nodeSelector: {}
tolerations: []
affinity: {}
```

**`templates/_helpers.tpl`**

```gotemplate
{{/* Tên chart, có thể ghi đè bằng nameOverride */}}
{{- define "bookstore-api.name" -}}
{{- default .Chart.Name .Values.nameOverride | trunc 63 | trimSuffix "-" }}
{{- end }}

{{/* Tên đầy đủ: <release>-<chart>, gộp nếu release đã chứa tên chart. Tối đa 63 ký tự (giới hạn DNS) */}}
{{- define "bookstore-api.fullname" -}}
{{- if .Values.fullnameOverride }}
{{- .Values.fullnameOverride | trunc 63 | trimSuffix "-" }}
{{- else }}
{{- $name := default .Chart.Name .Values.nameOverride }}
{{- if contains $name .Release.Name }}
{{- .Release.Name | trunc 63 | trimSuffix "-" }}
{{- else }}
{{- printf "%s-%s" .Release.Name $name | trunc 63 | trimSuffix "-" }}
{{- end }}
{{- end }}
{{- end }}

{{- define "bookstore-api.chart" -}}
{{- printf "%s-%s" .Chart.Name .Chart.Version | replace "+" "_" | trunc 63 | trimSuffix "-" }}
{{- end }}

{{/* Label selector: KHÔNG được đổi sau khi đã cài (selector của Deployment bất biến) */}}
{{- define "bookstore-api.selectorLabels" -}}
app.kubernetes.io/name: {{ include "bookstore-api.name" . }}
app.kubernetes.io/instance: {{ .Release.Name }}
{{- end }}

{{/* Label chuẩn app.kubernetes.io/* */}}
{{- define "bookstore-api.labels" -}}
helm.sh/chart: {{ include "bookstore-api.chart" . }}
{{ include "bookstore-api.selectorLabels" . }}
app.kubernetes.io/version: {{ .Values.image.tag | default .Chart.AppVersion | quote }}
app.kubernetes.io/component: api
app.kubernetes.io/part-of: bookstore
app.kubernetes.io/managed-by: {{ .Release.Service }}
{{- end }}

{{- define "bookstore-api.image" -}}
{{- printf "%s:%s" .Values.image.repository (.Values.image.tag | default .Chart.AppVersion) }}
{{- end }}

{{- define "bookstore-api.serviceAccountName" -}}
{{- if .Values.serviceAccount.create }}
{{- default (include "bookstore-api.fullname" .) .Values.serviceAccount.name }}
{{- else }}
{{- default "default" .Values.serviceAccount.name }}
{{- end }}
{{- end }}
```

**`templates/configmap.yaml`**

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: {{ include "bookstore-api.fullname" . }}
  labels:
    {{- include "bookstore-api.labels" . | nindent 4 }}
data:
  {{- range $key, $value := .Values.config }}
  {{ $key }}: {{ $value | quote }}
  {{- end }}
```

**`templates/serviceaccount.yaml`**

```yaml
{{- if .Values.serviceAccount.create -}}
apiVersion: v1
kind: ServiceAccount
metadata:
  name: {{ include "bookstore-api.serviceAccountName" . }}
  labels:
    {{- include "bookstore-api.labels" . | nindent 4 }}
automountServiceAccountToken: {{ .Values.serviceAccount.automount }}
{{- end }}
```

**`templates/deployment.yaml`**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "bookstore-api.fullname" . }}
  labels:
    {{- include "bookstore-api.labels" . | nindent 4 }}
spec:
  {{- if not .Values.autoscaling.enabled }}
  replicas: {{ .Values.replicaCount }}
  {{- end }}
  selector:
    matchLabels:
      {{- include "bookstore-api.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      annotations:
        checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}
        {{- with .Values.podAnnotations }}
        {{- toYaml . | nindent 8 }}
        {{- end }}
      labels:
        {{- include "bookstore-api.labels" . | nindent 8 }}
    spec:
      {{- with .Values.imagePullSecrets }}
      imagePullSecrets:
        {{- toYaml . | nindent 8 }}
      {{- end }}
      serviceAccountName: {{ include "bookstore-api.serviceAccountName" . }}
      automountServiceAccountToken: {{ .Values.serviceAccount.automount }}
      terminationGracePeriodSeconds: {{ .Values.terminationGracePeriodSeconds }}
      securityContext:
        {{- toYaml .Values.podSecurityContext | nindent 8 }}
      containers:
        - name: api
          image: {{ include "bookstore-api.image" . | quote }}
          imagePullPolicy: {{ .Values.image.pullPolicy }}
          ports:
            - name: http
              containerPort: 8080
              protocol: TCP
          envFrom:
            - configMapRef:
                name: {{ include "bookstore-api.fullname" . }}
          env:
            - name: SPRING_DATASOURCE_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: {{ required "values.existingSecret là bắt buộc" .Values.existingSecret }}
                  key: password
            - name: JAVA_TOOL_OPTIONS
              value: {{ .Values.javaToolOptions | quote }}
          startupProbe:
            {{- toYaml .Values.startupProbe | nindent 12 }}
          livenessProbe:
            {{- toYaml .Values.livenessProbe | nindent 12 }}
          readinessProbe:
            {{- toYaml .Values.readinessProbe | nindent 12 }}
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
          securityContext:
            {{- toYaml .Values.securityContext | nindent 12 }}
          lifecycle:
            preStop:
              sleep:
                seconds: {{ .Values.preStopSleepSeconds }}
          volumeMounts:
            - name: tmp
              mountPath: /tmp
      volumes:
        - name: tmp
          emptyDir: {}
      {{- with .Values.nodeSelector }}
      nodeSelector:
        {{- toYaml . | nindent 8 }}
      {{- end }}
      {{- with .Values.affinity }}
      affinity:
        {{- toYaml . | nindent 8 }}
      {{- end }}
      {{- with .Values.tolerations }}
      tolerations:
        {{- toYaml . | nindent 8 }}
      {{- end }}
```

**`templates/service.yaml`**

```yaml
apiVersion: v1
kind: Service
metadata:
  name: {{ include "bookstore-api.fullname" . }}
  labels:
    {{- include "bookstore-api.labels" . | nindent 4 }}
spec:
  type: {{ .Values.service.type }}
  ports:
    - name: http
      port: {{ .Values.service.port }}
      targetPort: http
      protocol: TCP
  selector:
    {{- include "bookstore-api.selectorLabels" . | nindent 4 }}
```

**`templates/ingress.yaml`**

```yaml
{{- if .Values.ingress.enabled -}}
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: {{ include "bookstore-api.fullname" . }}
  labels:
    {{- include "bookstore-api.labels" . | nindent 4 }}
  {{- with .Values.ingress.annotations }}
  annotations:
    {{- toYaml . | nindent 4 }}
  {{- end }}
spec:
  {{- with .Values.ingress.className }}
  ingressClassName: {{ . }}
  {{- end }}
  {{- if .Values.ingress.tls }}
  tls:
    {{- range .Values.ingress.tls }}
    - hosts:
        {{- range .hosts }}
        - {{ . | quote }}
        {{- end }}
      secretName: {{ .secretName }}
    {{- end }}
  {{- end }}
  rules:
    {{- range .Values.ingress.hosts }}
    - host: {{ .host | quote }}
      http:
        paths:
          {{- range .paths }}
          - path: {{ .path }}
            pathType: {{ .pathType }}
            backend:
              service:
                name: {{ include "bookstore-api.fullname" $ }}
                port:
                  name: http
          {{- end }}
    {{- end }}
{{- end }}
```

**`templates/hpa.yaml`**

```yaml
{{- if .Values.autoscaling.enabled }}
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: {{ include "bookstore-api.fullname" . }}
  labels:
    {{- include "bookstore-api.labels" . | nindent 4 }}
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: {{ include "bookstore-api.fullname" . }}
  minReplicas: {{ .Values.autoscaling.minReplicas }}
  maxReplicas: {{ .Values.autoscaling.maxReplicas }}
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: {{ .Values.autoscaling.targetCPUUtilizationPercentage }}
{{- end }}
```

**`templates/NOTES.txt`**

```text
Đã cài {{ include "bookstore-api.fullname" . }} (image {{ include "bookstore-api.image" . }}) vào namespace {{ .Release.Namespace }}.
Thử nhanh:
  kubectl -n {{ .Release.Namespace }} port-forward svc/{{ include "bookstore-api.fullname" . }} 8080:{{ .Values.service.port }}
  curl http://localhost:8080/actuator/health
```

Values theo môi trường — chỉ ghi phần **khác** mặc định:

```yaml
# values-dev.yaml
replicaCount: 1
config:
  SPRING_PROFILES_ACTIVE: dev
  SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/bookstore
  SPRING_DATASOURCE_USERNAME: bookstore
  SPRING_DATA_REDIS_HOST: redis
ingress:
  enabled: true
  hosts:
    - host: bookstore.local
      paths: [{ path: /, pathType: Prefix }]
```

```yaml
# values-prod.yaml
image:
  tag: "1.1.0"
autoscaling:
  enabled: true
  minReplicas: 3
  maxReplicas: 20
resources:
  requests: { cpu: 500m, memory: 1Gi }
  limits:   { memory: 1Gi }
ingress:
  enabled: true
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
  hosts:
    - host: bookstore.example.com
      paths: [{ path: /, pathType: Prefix }]
  tls:
    - secretName: bookstore-tls
      hosts: [bookstore.example.com]
```

> **Lưu ý merge:** map (dict) được merge sâu theo từng key — `config` trong values-dev chỉ cần ghi key muốn đổi (ở đây ghi đủ cho dễ đọc). Còn **list bị thay thế toàn bộ**: `hosts` trong values-prod thay hẳn list mặc định.

Đóng gói và phát hành lên OCI registry:

```bash
helm package ./bookstore-api                 # → bookstore-api-0.1.0.tgz
helm registry login ghcr.io -u <user>        # token có quyền write:packages
helm push bookstore-api-0.1.0.tgz oci://ghcr.io/<user>/charts
helm install bookstore-api oci://ghcr.io/<user>/charts/bookstore-api --version 0.1.0 -n bookstore
```

### Kustomize: so sánh & khi nào dùng

**Kustomize** tích hợp sẵn trong `kubectl` (`kubectl apply -k`). Không có template: bạn viết YAML hợp lệ (base) và **overlay** vá lên theo môi trường.

```
k8s/
├── base/
│   ├── kustomization.yaml
│   ├── deployment.yaml
│   └── service.yaml
└── overlays/
    ├── dev/kustomization.yaml
    └── prod/
        ├── kustomization.yaml
        └── patch-resources.yaml
```

```yaml
# base/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - deployment.yaml
  - service.yaml
labels:
  - pairs:
      app.kubernetes.io/part-of: bookstore
    includeSelectors: false     # không đụng selector (bất biến)
```

```yaml
# overlays/prod/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: bookstore-prod
resources:
  - ../../base
images:
  - name: ghcr.io/<user>/bookstore-api
    newTag: "1.1.0"
replicas:
  - name: bookstore-api
    count: 3
configMapGenerator:
  - name: bookstore-api-config
    literals:
      - SPRING_PROFILES_ACTIVE=prod
patches:
  - path: patch-resources.yaml
    target:
      kind: Deployment
      name: bookstore-api
```

```yaml
# overlays/prod/patch-resources.yaml (strategic merge patch)
apiVersion: apps/v1
kind: Deployment
metadata:
  name: bookstore-api
spec:
  template:
    spec:
      containers:
        - name: api
          resources:
            requests: { cpu: 500m, memory: 1Gi }
            limits: { memory: 1Gi }
```

```bash
kubectl kustomize k8s/overlays/prod      # render
kubectl apply -k k8s/overlays/prod       # apply
kubectl diff -k k8s/overlays/prod        # xem khác biệt trước khi apply
```

`configMapGenerator` thêm hậu tố hash vào tên ConfigMap (`bookstore-api-config-7g2k9...`) và tự cập nhật tham chiếu → đổi config là pod rollout lại (tương đương `checksum/config` của Helm).

| Tiêu chí | Helm | Kustomize |
|----------|------|-----------|
| Cơ chế | Go template + values | Patch YAML thuần (overlay) |
| Cài thêm công cụ | Cần `helm` | Có sẵn trong `kubectl` (bản standalone mới hơn) |
| Đóng gói, phân phối, version | Có (chart, repo, OCI) | Không — chỉ là thư mục |
| Quản lý release, rollback | `helm history/rollback` | Không có khái niệm release (dựa vào Git) |
| Logic (if/range) | Có — mạnh nhưng dễ rối | Không — dễ đọc, dễ review |
| Hooks | Có | Không |
| Phù hợp | Phân phối app cho người khác, chart bên thứ ba, nhiều tham số | Manifest nội bộ, vài khác biệt giữa môi trường |

Kết hợp thường gặp: **cài chart bên thứ ba bằng Helm**, **app nội bộ bằng Kustomize**; hoặc Kustomize vá output của Helm (`helm template ... > all.yaml` rồi làm resource, hoặc `helm --post-renderer`). Argo CD hỗ trợ cả hai (Bài 14).

## 🧪 Thực hành (Lab)

**Mục tiêu:** tạo chart `bookstore-api` từ đầu, cài bản dev, nâng cấp, rollback, rồi làm lại bằng Kustomize để so sánh.

**Bước 1 — Khung chart**

```bash
helm create bookstore-api                 # tạo khung mẫu
rm -rf bookstore-api/templates/*          # bỏ template mẫu, giữ cấu trúc
```

Tạo các file `Chart.yaml`, `values.yaml`, `values-dev.yaml` và `templates/*` như mục Lý thuyết.

**Bước 2 — Lint và render**

```bash
helm lint ./bookstore-api -f bookstore-api/values-dev.yaml
helm template bookstore-api ./bookstore-api -n bookstore -f bookstore-api/values-dev.yaml | less
```

Kết quả mong đợi: `1 chart(s) linted, 0 chart(s) failed`; output gồm ConfigMap, ServiceAccount, Service, Deployment, Ingress, tên `bookstore-api` (vì release chứa tên chart). Thử `--set existingSecret=""` → lỗi `values.existingSecret là bắt buộc`.

**Bước 3 — Gỡ manifest cũ và cài bằng Helm**

Nếu Deployment/Service `bookstore-api` đã được tạo bằng `kubectl apply`, Helm sẽ từ chối vì tài nguyên không thuộc release (`invalid ownership metadata`). Xóa chúng trước (Postgres/Redis/Secret giữ nguyên):

```bash
kubectl delete deploy,svc,ingress,hpa -n bookstore -l app.kubernetes.io/name=bookstore-api
helm upgrade --install bookstore-api ./bookstore-api -n bookstore \
  -f bookstore-api/values-dev.yaml --wait --timeout 5m
helm list -n bookstore
kubectl get all -n bookstore -l app.kubernetes.io/instance=bookstore-api
kubectl get secret -n bookstore -l owner=helm
```

Kết quả mong đợi: release `deployed`, revision 1; có Secret `sh.helm.release.v1.bookstore-api.v1`.

**Bước 4 — Upgrade và rollback**

```bash
helm upgrade bookstore-api ./bookstore-api -n bookstore -f bookstore-api/values-dev.yaml \
  --set 'config.SPRING_PROFILES_ACTIVE=dev\,debug' --wait
kubectl rollout history deploy/bookstore-api -n bookstore     # pod mới do checksum/config đổi

helm upgrade bookstore-api ./bookstore-api -n bookstore -f bookstore-api/values-dev.yaml \
  --set image.tag=does-not-exist --wait --timeout 90s
# Kết quả mong đợi: thất bại do ImagePullBackOff → release STATUS failed

helm history bookstore-api -n bookstore
helm rollback bookstore-api 2 -n bookstore --wait
helm history bookstore-api -n bookstore
```

Kết quả mong đợi: revision 3 `failed`, revision 4 `deployed` với mô tả `Rollback to 2`. Lặp lại bước lỗi với `--atomic` (Helm 3) hoặc `--rollback-on-failure` (Helm 4): Helm tự rollback.

> Lưu ý: dấu phẩy trong `--set` là dấu phân cách giữa các cặp key=value — vì vậy giá trị `dev,debug` ở trên phải escape thành `dev\,debug` (và bọc nháy đơn để shell không ăn dấu `\`). Đây là lỗi rất hay gặp; giá trị phức tạp nên đặt trong file values.

**Bước 5 — Release thứ hai**

```bash
kubectl create namespace bookstore-staging
kubectl get secret bookstore-db -n bookstore -o yaml | sed 's/namespace: bookstore/namespace: bookstore-staging/' \
  | grep -v -E 'uid:|resourceVersion:|creationTimestamp:' | kubectl apply -f -
helm install bookstore-api ./bookstore-api -n bookstore-staging -f bookstore-api/values-dev.yaml \
  --set ingress.enabled=false,replicaCount=1
helm list -A
```

Kết quả mong đợi: hai release cùng tên ở hai namespace độc lập. (Pod staging có thể không Ready nếu namespace đó chưa có Postgres — mục đích là thấy hai release tách biệt.) Dọn: `helm uninstall bookstore-api -n bookstore-staging`.

**Bước 6 — Kustomize**

Lấy manifest từ Helm làm base cho nhanh: `helm template bookstore-api ./bookstore-api -f bookstore-api/values-dev.yaml > k8s/base/all.yaml`, sửa `base/kustomization.yaml` thành `resources: [all.yaml]`, tạo overlay `prod` như mẫu (đổi `newTag`, replicas). Chạy `kubectl kustomize k8s/overlays/prod | grep -E 'image:|replicas:'`.

Kết quả mong đợi: `image: ghcr.io/<user>/bookstore-api:1.1.0` và `replicas: 3`. **Không** `apply` song song với release Helm đang chạy (hai công cụ tranh quản lý cùng tài nguyên).

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Nguyên nhân | Cách xử lý |
|-----|-------------|-----------|
| `error converting YAML to JSON: yaml: line N` | Thụt lề sai do `indent`/`nindent` | `helm template` để xem output; dùng `nindent` + `{{-` |
| `invalid ownership metadata` | Tài nguyên đã tồn tại, không do Helm tạo | Xóa hoặc gắn label/annotation `meta.helm.sh/release-*` để "adopt" |
| `field is immutable` khi upgrade | Đổi selector labels | Không bao giờ đổi selector; cần đổi thì cài release mới |
| `another operation (install/upgrade/rollback) is in progress` | Lệnh trước bị ngắt giữa chừng → release kẹt `pending-*` | `helm history`, rồi `helm rollback` về revision tốt |
| Config đổi nhưng pod không restart | ConfigMap đổi không làm thay đổi pod template | Annotation `checksum/config` |
| Giá trị số/boolean bị hiểu sai (`1.10` → `1.1`, `true`) | YAML type | `quote`, `--set-string` |
| Secret lộ trong `values.yaml` trên Git | Đưa password vào values | `existingSecret`, External Secrets, Sealed Secrets, helm-secrets |

**Best practices:**
- `version` chart theo SemVer, tăng mỗi lần sửa chart; `appVersion` theo version app. Pin version chart bên thứ ba (`--version`).
- Selector labels tối thiểu và **cố định**; label đầy đủ `app.kubernetes.io/*` cho mọi tài nguyên.
- `values.schema.json` để bắt lỗi values sớm; `helm lint` + `helm template | kubeconform` (hoặc `--dry-run=server`) trong CI; `helm diff` trước khi upgrade.
- CI/CD dùng `helm upgrade --install --wait` + tự rollback khi lỗi; không sửa tay tài nguyên do Helm quản lý.
- Giữ template đơn giản: quá nhiều `if` lồng nhau là dấu hiệu chart đang cố làm mọi thứ.

## 💼 Câu hỏi phỏng vấn

1. Chart, Release, Repository là gì?
<details><summary>Đáp án</summary>

Chart là gói template + values mặc định + metadata. Release là một lần cài chart vào cluster với tên và namespace riêng, có lịch sử revision. Repository là nơi lưu và phân phối chart (HTTP repo với `index.yaml` hoặc OCI registry).
</details>

2. Helm lưu trạng thái release ở đâu? Helm 3 khác Helm 2 điểm quan trọng nào?
<details><summary>Đáp án</summary>

Mặc định trong Secret type `helm.sh/release.v1` tên `sh.helm.release.v1.<release>.v<revision>` ở namespace của release. Helm 3 bỏ Tiller (server-side component chạy với quyền rất cao của Helm 2); Helm dùng trực tiếp quyền của kubeconfig, release có phạm vi namespace.
</details>

3. `version` và `appVersion` trong Chart.yaml khác nhau thế nào?
<details><summary>Đáp án</summary>

`version` là version của chart (SemVer, bắt buộc), tăng khi chart thay đổi. `appVersion` là version của ứng dụng đóng gói, thường dùng làm image tag mặc định; mang tính thông tin.
</details>

4. Thứ tự ưu tiên khi truyền values?
<details><summary>Đáp án</summary>

`values.yaml` của chart thấp nhất; tiếp theo các file `-f` theo thứ tự xuất hiện (file sau đè file trước); cao nhất là `--set`/`--set-string`/`--set-file`. Map được merge sâu, list bị thay thế.
</details>

5. Làm sao để pod tự restart khi ConfigMap thay đổi qua Helm?
<details><summary>Đáp án</summary>

Thêm annotation vào pod template chứa checksum nội dung ConfigMap: `checksum/config: {{ include (print $.Template.BasePath "/configmap.yaml") . | sha256sum }}`. Nội dung đổi → annotation đổi → pod template đổi → Deployment rollout.
</details>

6. `helm rollback` hoạt động thế nào?
<details><summary>Đáp án</summary>

Helm lấy manifest của revision đích từ lịch sử, apply lại lên cluster và tạo một revision mới (không xóa lịch sử). Nó không rollback dữ liệu (DB migration, PVC) và không rollback tài nguyên hook.
</details>

7. Khi nào chọn Kustomize thay vì Helm?
<details><summary>Đáp án</summary>

Khi manifest là nội bộ, khác biệt giữa môi trường ít (image tag, replicas, resources), muốn YAML thuần dễ review và không cần đóng gói/phân phối hay hooks. Helm phù hợp khi cần phân phối cho người khác, nhiều tham số, cần quản lý release/rollback, hoặc dùng chart cộng đồng.
</details>

8. Helm hook là gì, cho ví dụ?
<details><summary>Đáp án</summary>

Annotation `helm.sh/hook` cho phép một tài nguyên (thường Job) chạy ở thời điểm xác định của vòng đời release: `pre-install`, `pre-upgrade`, `post-install`, `pre-delete`, `test`... Ví dụ Job Flyway `pre-upgrade` để migrate DB trước khi Deployment mới rollout. Hook không thuộc phần tài nguyên được quản lý của release; dùng `hook-delete-policy` để dọn.
</details>

## 🏋️ Bài tập

**Cơ bản**
- Thêm `templates/pdb.yaml` (bật bằng `pdb.enabled`, `maxUnavailable` cấu hình được) và thêm vào values-prod.
- Viết `values.schema.json` bắt buộc `image.repository` là string, `replicaCount` là integer ≥ 1. Thử truyền `replicaCount=abc`.

**Trung bình**
- Thêm Job migration làm hook `pre-upgrade` dùng `existingSecret`; chứng minh Job chạy trước khi pod mới xuất hiện (so timestamp).
- Viết `templates/tests/test-connection.yaml` (hook `test`) gọi `/actuator/health`; chạy `helm test bookstore-api -n bookstore`.

**Nâng cao**
- Tạo umbrella chart `bookstore` với dependencies: `bookstore-api` (local `file://../bookstore-api`) và một chart Redis/Postgres bên thứ ba có `condition: redis.enabled`; dùng `helm dependency update`.
- Đẩy chart lên GHCR bằng GitHub Actions khi tạo tag `chart-v*`; ký/verify chart hoặc ít nhất kiểm tra `helm lint` + `helm template | kubeconform` trong pipeline.

## 🔗 Tài liệu tham khảo

- [Helm Docs](https://helm.sh/docs/)
- [Installing Helm](https://helm.sh/docs/intro/install/)
- [Charts](https://helm.sh/docs/topics/charts/)
- [Chart Template Guide](https://helm.sh/docs/chart_template_guide/)
- [Chart Best Practices](https://helm.sh/docs/chart_best_practices/)
- [Chart Hooks](https://helm.sh/docs/topics/charts_hooks/)
- [Use OCI-based registries](https://helm.sh/docs/topics/registries/)
- [helm upgrade](https://helm.sh/docs/helm/helm_upgrade/)
- [Declarative Management of Kubernetes Objects Using Kustomize](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/kustomization/)
- [Recommended Labels](https://kubernetes.io/docs/concepts/overview/working-with-objects/common-labels/)
