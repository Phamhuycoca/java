# Bài 17: Deploy to Cloud

> Giai đoạn 2: Spring Boot Backend · [← Bài trước](16-ci-cd.md) · [Roadmap](ROADMAP.md) · [Bài sau →](../03-docker/ROADMAP.md)

> **Project xuyên suốt – BookStore API:** đây là bài cuối. Ta đưa image BookStore (Bài 15) mà pipeline (Bài 16) đã build lên **internet thật**: chọn nền tảng cloud, đặt **Nginx** làm reverse proxy, trỏ domain `api.bookstore.example.com` qua **Cloudflare**, cấp **SSL miễn phí** bằng **Certbot (Let's Encrypt)**, và rà soát **checklist production**.

## 🎯 Mục tiêu

- So sánh các lựa chọn chạy container trên **AWS / Azure / GCP**: VM (EC2), container service (ECS, App Runner), PaaS (Azure App Service), serverless container (Cloud Run).
- Cấu hình **Nginx** làm reverse proxy cho Spring Boot (forwarded headers, WebSocket/SSE, upload, gzip).
- Dùng **Cloudflare** cho DNS, CDN, ẩn IP gốc, chế độ SSL đúng.
- Cấp và tự gia hạn chứng chỉ **Let's Encrypt** bằng **Certbot**.
- Có **checklist triển khai production** và lộ trình học tiếp.

## 🧰 Chuẩn bị

- Image BookStore trên registry (GHCR/ECR/Artifact Registry...) và `docker-compose.yml` từ Bài 15.
- Một tài khoản cloud (AWS / Azure / GCP đều có free tier hoặc credit dùng thử) hoặc một VPS Ubuntu 22.04/24.04.
- Một tên miền (mua ở bất kỳ nhà đăng ký nào) và tài khoản Cloudflare miễn phí.
- CLI tương ứng nếu dùng: `aws`, `az`, `gcloud`.

## 📚 Lý thuyết

### Kiến trúc mục tiêu

```
                    ┌──────────────── Cloudflare ────────────────┐
 User ──HTTPS──▶    │ DNS · CDN cache static · WAF · DDoS        │
                    └──────────────────┬─────────────────────────┘
                                       │ HTTPS (Full strict)
                             ┌─────────▼─────────┐
                             │  VM / VPS         │
                             │  Nginx :443       │  ← Certbot cấp cert Let's Encrypt
                             │   │ proxy_pass    │
                             │   ▼               │
                             │  app :8080 (x2)   │  ← Docker Compose (Bài 15)
                             └───┬───────────┬───┘
                                 │           │
                     Managed PostgreSQL   Managed Redis
                     (RDS / Azure DB /    (ElastiCache / Azure Cache /
                      Cloud SQL)           Memorystore) – hoặc container trên cùng VM
```

Phương án trên (VM + Nginx + Certbot) là cách **hiểu rõ bản chất** nhất và rẻ. Các nền tảng managed (ECS, App Runner, App Service, Cloud Run) thay bạn làm phần lớn: load balancer, TLS, scale, restart.

### AWS / Azure / GCP

#### Các mô hình chạy ứng dụng

| Mô hình | Bạn quản lý | Nhà cung cấp quản lý | Ví dụ |
|--------|-------------|---------------------|-------|
| IaaS (VM) | OS, Docker, Nginx, TLS, scale | Phần cứng, mạng | EC2, Azure VM, Compute Engine |
| Container orchestration | Định nghĩa task/service, mạng | Cluster, scheduling | ECS (Fargate), EKS, AKS, GKE |
| PaaS / App platform | Code hoặc image + cấu hình | OS, runtime, LB, TLS, scale | App Runner, Azure App Service, Azure Container Apps |
| Serverless container | Image | Mọi thứ, scale về 0 | Cloud Run |

#### So sánh dịch vụ hay dùng cho Spring Boot

| Dịch vụ | Loại | Ưu điểm | Nhược điểm | Hợp với |
|--------|------|---------|-----------|--------|
| **AWS EC2** | VM | Toàn quyền, rẻ với instance nhỏ, học được nhiều | Tự lo patch OS, TLS, scale, HA | Dự án nhỏ, học tập |
| **AWS ECS (Fargate)** | Container service | Không quản lý server, tích hợp ALB, IAM role cho task, rolling deploy | Nhiều khái niệm (task definition, service, VPC, ALB) | Production nhiều service trên AWS |
| **AWS App Runner** | PaaS container | Chỉ cần image, tự có HTTPS, auto scale | Ít tuỳ biến mạng; kiểm tra tình trạng hỗ trợ/vùng trước khi chọn | Deploy nhanh API đơn giản |
| **Azure App Service** | PaaS | Hỗ trợ Java SE (JAR) và container, deployment slots (blue-green), dễ cho team .NET/Microsoft | Giá theo App Service Plan chạy liên tục | Doanh nghiệp dùng Azure |
| **Azure Container Apps** | Serverless container | Scale về 0, dựa trên Kubernetes + KEDA | Mới hơn, ít tài liệu hơn | Microservices trên Azure |
| **GCP Cloud Run** | Serverless container | Cực đơn giản, scale về 0, trả tiền theo request, HTTPS sẵn | Cold start (JVM khởi động chậm), giới hạn thời gian request | API lưu lượng dao động, chi phí thấp |
| **Kubernetes (EKS/AKS/GKE)** | Orchestration | Linh hoạt nhất, chuẩn công nghiệp | Phức tạp, tốn công vận hành | Tổ chức lớn, nhiều service |

> Dịch vụ cloud thay đổi nhanh (tên, giá, vùng hỗ trợ, trạng thái). Luôn kiểm tra trang tài liệu chính thức và trang giá trước khi chọn.

Dịch vụ dữ liệu tương ứng:

| Nhu cầu | AWS | Azure | GCP |
|--------|-----|-------|-----|
| PostgreSQL managed | RDS / Aurora | Azure Database for PostgreSQL | Cloud SQL |
| Redis managed | ElastiCache | Azure Cache for Redis | Memorystore |
| Object storage (Bài 12) | S3 | Blob Storage | Cloud Storage |
| Container registry | ECR | ACR | Artifact Registry |
| Secret | Secrets Manager / SSM Parameter Store | Key Vault | Secret Manager |
| Log & metric | CloudWatch | Azure Monitor | Cloud Logging / Monitoring |

#### Chuẩn bị Spring Boot cho cloud

```yaml
server:
  port: ${PORT:8080}                    # Cloud Run, một số PaaS truyền cổng qua biến PORT
  forward-headers-strategy: native      # tin X-Forwarded-* từ LB/Nginx (xem phần Nginx)
  shutdown: graceful

spring:
  datasource:
    url: ${SPRING_DATASOURCE_URL}
    hikari:
      maximum-pool-size: 10             # nhân với số instance phải < max_connections của DB

management:
  endpoint:
    health:
      probes:
        enabled: true                   # /actuator/health/liveness, /readiness cho LB/health check
```

#### Ví dụ: GCP Cloud Run

```bash
# Đẩy image lên Artifact Registry
gcloud artifacts repositories create bookstore --repository-format=docker --location=asia-southeast1
docker tag bookstore-api:1.0.0 asia-southeast1-docker.pkg.dev/MY_PROJECT/bookstore/bookstore-api:1.0.0
docker push asia-southeast1-docker.pkg.dev/MY_PROJECT/bookstore/bookstore-api:1.0.0

# Deploy
gcloud run deploy bookstore-api \
  --image asia-southeast1-docker.pkg.dev/MY_PROJECT/bookstore/bookstore-api:1.0.0 \
  --region asia-southeast1 \
  --allow-unauthenticated \
  --port 8080 \
  --memory 1Gi \
  --min-instances 1 \
  --set-env-vars SPRING_PROFILES_ACTIVE=prod \
  --set-secrets SPRING_DATASOURCE_PASSWORD=db-password:latest
```

- `--min-instances 1` giảm cold start của JVM (đổi lại tốn phí khi không có traffic).
- Kết nối Cloud SQL: dùng Cloud SQL connector/Auth Proxy hoặc private IP qua VPC.

#### Ví dụ: Azure App Service (container)

```bash
az group create --name bookstore-rg --location southeastasia
az appservice plan create --name bookstore-plan --resource-group bookstore-rg --is-linux --sku B1
az webapp create --name bookstore-api --resource-group bookstore-rg --plan bookstore-plan \
  --container-image-name ghcr.io/my-org/bookstore-api:sha-3f2a1bc
az webapp config appsettings set --name bookstore-api --resource-group bookstore-rg \
  --settings SPRING_PROFILES_ACTIVE=prod WEBSITES_PORT=8080
```

(`WEBSITES_PORT` báo cho App Service biết container lắng nghe cổng nào. Tên tham số CLI có thể thay đổi giữa các phiên bản `az`, hãy xem `az webapp create --help`.)

#### Ví dụ: AWS EC2 + Docker Compose (phương án dùng trong phần còn lại của bài)

1. Tạo EC2 Ubuntu (ví dụ `t3.small`), gắn **Elastic IP**.
2. Security Group: mở `22` (chỉ IP của bạn), `80`, `443`. **Không** mở `8080`, `5432`, `6379` ra internet.
3. Cài Docker theo hướng dẫn chính thức, thêm user vào group `docker`.
4. Copy `docker-compose.yml` + `.env` vào `/opt/bookstore`, sửa service `app` dùng image từ registry và chỉ bind cổng nội bộ:

```yaml
services:
  app:
    image: ghcr.io/my-org/bookstore-api:${APP_VERSION}
    ports:
      - "127.0.0.1:8080:8080"     # chỉ Nginx trên cùng máy truy cập được
```

5. `docker compose up -d` → tiếp tục cài Nginx.

Production nghiêm túc nên dùng DB managed (RDS) thay vì Postgres trong container: có backup tự động, failover, patch.

### Nginx (Reverse Proxy)

**Là gì:** web server hiệu năng cao, thường đứng trước ứng dụng làm **reverse proxy**: nhận request từ internet rồi chuyển tiếp vào app.

**Tại sao đặt Nginx trước Spring Boot:**
- Kết thúc TLS (HTTPS) tập trung, quản lý cert bằng Certbot.
- Load balancing nhiều instance app, zero-downtime khi thay từng instance.
- Gzip, cache, phục vụ file tĩnh (frontend), giới hạn kích thước body, rate limit thô (`limit_req`), chặn bot.
- Ẩn cổng nội bộ, chỉ mở 80/443.

```
Internet ─▶ :443 Nginx ──▶ 127.0.0.1:8080 (app-1)
                       └─▶ 127.0.0.1:8081 (app-2)
```

Cài đặt:

```bash
sudo apt update && sudo apt install -y nginx
sudo systemctl enable --now nginx
```

`/etc/nginx/sites-available/bookstore` (bản HTTP trước khi có SSL — Certbot sẽ tự bổ sung phần 443):

```nginx
upstream bookstore_backend {
    server 127.0.0.1:8080 max_fails=3 fail_timeout=10s;
    # server 127.0.0.1:8081;          # thêm instance thứ 2 để load balance
    keepalive 32;
}

# Cần cho WebSocket: map giá trị header Upgrade → Connection
map $http_upgrade $connection_upgrade {
    default upgrade;
    ''      close;
}

server {
    listen 80;
    listen [::]:80;
    server_name api.bookstore.example.com;

    client_max_body_size 10m;          # khớp với spring.servlet.multipart (Bài 12)

    gzip on;
    gzip_types application/json text/plain text/css application/javascript;
    gzip_min_length 1024;

    # API thông thường
    location / {
        proxy_pass http://bookstore_backend;
        proxy_http_version 1.1;
        proxy_set_header Connection "";               # dùng keepalive tới upstream

        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-Host  $host;
        proxy_set_header X-Forwarded-Port  $server_port;

        proxy_connect_timeout 5s;
        proxy_read_timeout    60s;
    }

    # WebSocket STOMP (Bài 11)
    location /ws {
        proxy_pass http://bookstore_backend;
        proxy_http_version 1.1;
        proxy_set_header Upgrade    $http_upgrade;
        proxy_set_header Connection $connection_upgrade;
        proxy_set_header Host       $host;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 1h;
    }

    # Server-Sent Events (Bài 11)
    location /api/notifications/stream {
        proxy_pass http://bookstore_backend;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_buffering off;                          # đẩy event ngay, không gom buffer
        proxy_cache off;
        proxy_read_timeout 1h;
    }

    # Không public actuator ra ngoài (trừ health)
    location /actuator/ {
        deny all;
    }
    location = /actuator/health {
        proxy_pass http://bookstore_backend;
    }
}
```

Kích hoạt:

```bash
sudo ln -s /etc/nginx/sites-available/bookstore /etc/nginx/sites-enabled/
sudo rm -f /etc/nginx/sites-enabled/default
sudo nginx -t                 # kiểm tra cú pháp — LUÔN chạy trước khi reload
sudo systemctl reload nginx
```

**Phía Spring Boot**: khi đứng sau proxy, request đến app là `http://127.0.0.1:8080`. Để app biết request gốc là `https://api.bookstore.example.com` (đúng cho redirect, link tuyệt đối, OAuth2 redirect URI, `request.getRemoteAddr()` cho rate limit ở Bài 9), bật:

```yaml
server:
  forward-headers-strategy: native     # Tomcat RemoteIpValve đọc X-Forwarded-For/Proto
```

`native` mặc định chỉ tin header khi request đến từ địa chỉ nội bộ (localhost, dải private) → an toàn khi app chỉ bind `127.0.0.1`.

### Cloudflare (DNS, CDN)

**Là gì:** dịch vụ đứng giữa người dùng và server: **DNS** nhanh, **CDN** cache nội dung tĩnh, **WAF**, chống **DDoS**, ẩn IP gốc. Gói Free đủ cho dự án nhỏ.

Các bước:
1. Thêm domain vào Cloudflare, đổi **nameserver** ở nhà đăng ký domain sang nameserver Cloudflare cung cấp.
2. Tạo bản ghi DNS:

| Type | Name | Content | Proxy status |
|------|------|---------|--------------|
| A | `api` | IP của EC2 (Elastic IP) | Proxied (đám mây cam) |
| CNAME | `www` | `bookstore.example.com` | Proxied |

3. **SSL/TLS mode** — rất quan trọng:

| Mode | Trình duyệt ↔ Cloudflare | Cloudflare ↔ Server | Đánh giá |
|------|--------------------------|--------------------|---------|
| Off | HTTP | HTTP | ❌ |
| Flexible | HTTPS | **HTTP** | ❌ Dữ liệu không mã hoá đoạn sau; dễ gây vòng lặp redirect |
| Full | HTTPS | HTTPS (không kiểm cert) | ⚠️ |
| **Full (strict)** | HTTPS | HTTPS, cert hợp lệ | ✅ Dùng cái này |

Với Full (strict), server cần cert hợp lệ: Let's Encrypt (Certbot, phần dưới) hoặc **Cloudflare Origin CA certificate** (chỉ Cloudflare tin, miễn phí, hạn dài).

4. Bật **Always Use HTTPS**, **HSTS** (khi đã chắc chắn HTTPS ổn định), **minimum TLS 1.2**.

Lưu ý với API sau Cloudflare:
- **IP thật của client**: Cloudflare gửi header `CF-Connecting-IP` (và `X-Forwarded-For`). Nginx dùng module `real_ip` để khôi phục IP gốc, **chỉ** tin các dải IP của Cloudflare (danh sách công bố tại cloudflare.com/ips):

```nginx
# /etc/nginx/conf.d/cloudflare-realip.conf (điền đầy đủ các dải IP từ trang chính thức)
set_real_ip_from 173.245.48.0/20;
# set_real_ip_from ...;   # các dải IPv4/IPv6 khác của Cloudflare
real_ip_header CF-Connecting-IP;
```

- **Cache**: mặc định Cloudflare chỉ cache file tĩnh theo phần mở rộng (`.js`, `.css`, `.png`...), không cache JSON API. Đừng tạo Cache Rule cache `/api/*` trừ khi hiểu rõ (có thể lộ dữ liệu người dùng này cho người khác).
- **Giới hạn upload**: mỗi gói có giới hạn kích thước request body (gói Free là 100MB) → file lớn hơn dùng pre-signed URL trực tiếp tới S3 (Bài 12).
- **WebSocket**: được hỗ trợ khi proxied. Kết nối "im lặng" lâu có thể bị cắt → dùng heartbeat (STOMP heartbeat, SSE comment ping).
- **Ẩn IP gốc**: Security Group chỉ cho phép 80/443 từ dải IP Cloudflare để không ai bypass Cloudflare bằng IP trực tiếp.

### Certbot (SSL Let's Encrypt)

**Let's Encrypt** là CA miễn phí, tự động; cert có hạn **90 ngày** nên **bắt buộc tự động gia hạn**. **Certbot** là client chính thức (do EFF phát triển) để xin và gia hạn cert.

Cách xác thực domain (challenge):

| Challenge | Cách làm | Khi nào dùng |
|-----------|---------|-------------|
| HTTP-01 | Let's Encrypt gọi `http://domain/.well-known/acme-challenge/...` qua cổng 80 | Phổ biến nhất, server mở cổng 80 |
| DNS-01 | Tạo bản ghi TXT `_acme-challenge` | Wildcard cert (`*.bookstore.example.com`), server không mở cổng 80 |

Cài đặt và cấp cert (plugin nginx tự sửa config):

```bash
# Cách khuyến nghị trên trang certbot.eff.org là dùng snap
sudo snap install --classic certbot
sudo ln -s /snap/bin/certbot /usr/bin/certbot

# (Hoặc) sudo apt install -y certbot python3-certbot-nginx

sudo certbot --nginx -d api.bookstore.example.com \
  --agree-tos -m admin@bookstore.example.com --redirect
```

Certbot sẽ:
1. Xác thực domain qua HTTP-01.
2. Lưu cert tại `/etc/letsencrypt/live/api.bookstore.example.com/` (`fullchain.pem`, `privkey.pem`).
3. Thêm vào server block: `listen 443 ssl;`, `ssl_certificate`, `ssl_certificate_key`, include cấu hình SSL khuyến nghị, và redirect 80 → 443.
4. Tạo **systemd timer** (hoặc cron) tự gia hạn.

Kiểm tra gia hạn:

```bash
sudo certbot renew --dry-run
systemctl list-timers | grep certbot
sudo certbot certificates          # xem danh sách cert và ngày hết hạn
```

Phần server block 443 sau khi Certbot chỉnh (rút gọn):

```nginx
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    http2 on;                                     # Nginx >= 1.25.1; bản cũ dùng "listen 443 ssl http2;"
    server_name api.bookstore.example.com;

    ssl_certificate     /etc/letsencrypt/live/api.bookstore.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.bookstore.example.com/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    add_header Strict-Transport-Security "max-age=31536000" always;

    # ... các location như phần Nginx ở trên ...
}
```

**Kết hợp với Cloudflare proxied:** HTTP-01 thường vẫn hoạt động qua proxy Cloudflare. Nếu gặp lỗi (do rule redirect/WAF), có thể: tạm chuyển bản ghi sang *DNS only* khi cấp cert lần đầu, dùng DNS-01 với plugin `certbot-dns-cloudflare` (cần API token có quyền sửa DNS zone), hoặc dùng Cloudflare Origin CA thay cho Let's Encrypt.

Kiểm tra cuối cùng:

```bash
curl -I https://api.bookstore.example.com/actuator/health
# HTTP/2 200 ... server: cloudflare
```

Có thể đánh giá cấu hình TLS bằng SSL Labs Server Test (ssllabs.com/ssltest).

## ✅ Checklist triển khai production

**Ứng dụng**
- [ ] Profile `prod` riêng; không còn cấu hình dev (H2, `ddl-auto=update`, `show-sql`)
- [ ] `spring.jpa.hibernate.ddl-auto=validate`, schema do Flyway quản lý (Bài 6)
- [ ] Graceful shutdown, health probes (liveness/readiness) hoạt động
- [ ] Timeout cho mọi lời gọi ra ngoài (HTTP client, SMTP, Redis, DB), có retry/circuit breaker hợp lý (Bài 9)
- [ ] Xử lý lỗi thống nhất, không trả stack trace cho client (Bài 5)

**Bảo mật**
- [ ] Không secret trong Git/image; dùng biến môi trường hoặc secret manager
- [ ] HTTPS ở mọi nơi, HSTS, TLS ≥ 1.2; Cloudflare SSL mode **Full (strict)**
- [ ] CORS chỉ cho phép domain frontend; JWT secret đủ mạnh, có hạn (Bài 7)
- [ ] Actuator chỉ public `health`; các endpoint khác bảo vệ hoặc chạy cổng nội bộ
- [ ] Firewall/Security Group chỉ mở 80/443 (và 22 cho IP quản trị); DB/Redis không public
- [ ] Container chạy non-root, image đã quét lỗ hổng (Bài 15)
- [ ] Rate limit cho login, API public (Bài 9)

**Dữ liệu**
- [ ] DB managed hoặc có backup tự động + **đã thử restore**
- [ ] Connection pool phù hợp: `pool size × số instance < max_connections`
- [ ] File upload lưu ở object storage, bucket private (Bài 12)

**Vận hành**
- [ ] Log JSON ra stdout, có requestId/traceId, được thu thập tập trung (Bài 14)
- [ ] Metric + dashboard (Prometheus/Grafana hoặc dịch vụ cloud), alert cho error rate, latency, disk, cert sắp hết hạn
- [ ] Pipeline CI/CD: test bắt buộc pass, image tag theo SHA, có bước duyệt, có rollback (Bài 16)
- [ ] Giới hạn CPU/memory cho container, JVM dùng `MaxRAMPercentage`
- [ ] Ít nhất 2 instance sau load balancer nếu cần high availability
- [ ] Tài liệu runbook: cách deploy, rollback, xem log, khôi phục DB
- [ ] Certbot tự gia hạn (`certbot renew --dry-run` thành công)

## ⚠️ Lỗi thường gặp & Best practices

- **Cloudflare SSL mode Flexible** + Spring/Nginx redirect HTTP→HTTPS → vòng lặp redirect vô hạn (`ERR_TOO_MANY_REDIRECTS`). Dùng Full (strict).
- **Quên `forward-headers-strategy`** → app tạo link `http://...`, OAuth2 redirect sai, rate limit theo IP của proxy.
- **Mở cổng 8080/5432 ra internet** → bypass Nginx, DB bị dò mật khẩu. Bind `127.0.0.1` và đóng firewall.
- **Thiếu `client_max_body_size`** → upload > 1MB bị Nginx trả `413` trước khi tới Spring.
- **WebSocket qua Nginx không có header `Upgrade`/`Connection`** → kết nối thất bại; SSE không tắt `proxy_buffering` → event đến chậm theo lô.
- **Cert hết hạn** vì timer gia hạn không chạy hoặc port 80 bị chặn → luôn kiểm tra `--dry-run` và đặt alert.
- **Không thử `nginx -t`** trước khi reload → gõ sai một dấu `;` là sập toàn bộ site.
- **Cold start trên Cloud Run** với JVM → đặt `min-instances`, giảm thời gian khởi động (lazy init có chọn lọc, CDS, hoặc GraalVM native image).
- **Chi phí cloud vượt kiểm soát** → đặt budget alert, tắt tài nguyên thử nghiệm, chọn đúng kích thước.
- Best practice: hạ tầng dạng code (Terraform, Pulumi, AWS CDK) thay vì bấm tay trên console → tái lập được môi trường.

## 💼 Câu hỏi phỏng vấn

1. Reverse proxy là gì? Vì sao đặt Nginx trước Spring Boot dù Spring Boot đã có Tomcat nhúng?
<details><summary>Đáp án</summary>

Reverse proxy nhận request thay cho server phía sau rồi chuyển tiếp. Nginx xử lý tốt TLS termination, load balancing, gzip, phục vụ file tĩnh, giới hạn body/rate, buffer client chậm, ẩn cổng nội bộ; giúp thay/cập nhật instance app mà không đổi điểm vào. Tomcat nhúng tập trung xử lý logic ứng dụng.
</details>

2. Header `X-Forwarded-For` và `X-Forwarded-Proto` dùng để làm gì? Spring Boot xử lý thế nào?
<details><summary>Đáp án</summary>

Cho app biết IP client gốc và giao thức gốc (https) khi request đi qua proxy. Spring Boot dùng `server.forward-headers-strategy=native` (Tomcat RemoteIpValve) hoặc `framework` (ForwardedHeaderFilter) để áp dụng vào `request.getRemoteAddr()`, `getScheme()`, tạo URL. Chỉ được tin header từ proxy tin cậy để tránh giả mạo.
</details>

3. So sánh EC2, ECS Fargate và Cloud Run.
<details><summary>Đáp án</summary>

EC2 là VM: toàn quyền nhưng tự lo OS, Docker, TLS, scale. ECS Fargate chạy container không cần quản lý server, tích hợp ALB, IAM, autoscaling, nhưng cấu hình nhiều thành phần. Cloud Run là serverless container: chỉ cần image, HTTPS và scale tự động (kể cả về 0), trả theo sử dụng; nhược điểm cold start và giới hạn về thời gian request/kết nối.
</details>

4. Các chế độ SSL của Cloudflare khác nhau ra sao? Nên dùng chế độ nào?
<details><summary>Đáp án</summary>

Flexible: HTTPS tới Cloudflare nhưng HTTP tới origin (không an toàn). Full: HTTPS tới origin nhưng không kiểm tra cert. Full (strict): HTTPS tới origin và yêu cầu cert hợp lệ (Let's Encrypt hoặc Cloudflare Origin CA). Nên dùng Full (strict).
</details>

5. Let's Encrypt xác thực quyền sở hữu domain như thế nào?
<details><summary>Đáp án</summary>

Qua giao thức ACME với các challenge: HTTP-01 (đặt file token tại `/.well-known/acme-challenge/` trên cổng 80) hoặc DNS-01 (tạo bản ghi TXT `_acme-challenge`). DNS-01 cần cho wildcard cert. Cert có hạn 90 ngày nên phải tự động gia hạn.
</details>

6. Cấu hình Nginx cho WebSocket và SSE cần lưu ý gì?
<details><summary>Đáp án</summary>

WebSocket: `proxy_http_version 1.1`, chuyển tiếp header `Upgrade` và `Connection: upgrade`, tăng `proxy_read_timeout`. SSE: `proxy_buffering off` để event được đẩy ngay, `proxy_http_version 1.1`, xoá header `Connection`, timeout dài và gửi heartbeat định kỳ.
</details>

7. Làm sao lấy IP thật của client khi đi qua Cloudflare và Nginx?
<details><summary>Đáp án</summary>

Cloudflare gửi `CF-Connecting-IP`/`X-Forwarded-For`. Nginx dùng `set_real_ip_from` với các dải IP Cloudflare và `real_ip_header CF-Connecting-IP`, sau đó truyền `X-Forwarded-For` vào app; Spring Boot bật `forward-headers-strategy`. Chỉ tin header từ nguồn đã xác định để tránh giả mạo IP.
</details>

8. Bạn sẽ kiểm tra những gì trước khi đưa một API Spring Boot lên production?
<details><summary>Đáp án</summary>

Cấu hình theo profile, secret an toàn, HTTPS, CORS, bảo vệ actuator, migration DB, backup/restore, timeout và resilience, log tập trung, metric và alert, health probes, giới hạn tài nguyên, pipeline có test và rollback, firewall chỉ mở cổng cần thiết, rate limit, kế hoạch scale (xem checklist ở trên).
</details>

## 🏋️ Bài tập

**Cơ bản**
- Thuê một VPS/EC2 nhỏ, cài Docker, chạy BookStore bằng Docker Compose với `app` chỉ bind `127.0.0.1:8080`. Cấu hình Nginx reverse proxy cổng 80.

**Trung bình**
- Trỏ domain qua Cloudflare (proxied), cấp cert bằng Certbot, đặt SSL mode Full (strict), bật Always Use HTTPS. Kiểm tra `certbot renew --dry-run`.
- Cấu hình `forward-headers-strategy` và chứng minh rate limiter (Bài 9) nhận đúng IP client thật (log `request.getRemoteAddr()`).
- Thêm `location` cho WebSocket `/ws` và SSE, kiểm tra thông báo realtime (Bài 11) hoạt động qua HTTPS.

**Nâng cao**
- Chạy 2 instance app (`8080`, `8081`) sau upstream Nginx; sửa pipeline Bài 16 để deploy lần lượt từng instance (rolling, zero-downtime) và chứng minh bằng một vòng lặp `curl` liên tục không lỗi.
- Deploy cùng image lên **Cloud Run** (hoặc Azure App Service / ECS Fargate) với DB managed; so sánh chi phí, thời gian deploy, cold start với phương án VM.
- Viết Terraform tạo EC2 + Security Group + bản ghi DNS Cloudflare.

## 🎓 Gợi ý học tiếp

Chúc mừng bạn đã hoàn thành lộ trình Spring Boot Backend! BookStore API giờ đã có: REST API chuẩn, bảo mật JWT, cache, rate limit, async/messaging, email & realtime, lưu file trên cloud, test tự động, log & metric, container hoá, CI/CD và chạy trên internet với HTTPS.

Hướng đi tiếp theo:

| Chủ đề | Nội dung gợi ý |
|-------|----------------|
| Kubernetes | Pod, Deployment, Service, Ingress, ConfigMap/Secret, HPA, Helm; deploy BookStore lên k3d/minikube rồi EKS/GKE/AKS |
| Microservices | Spring Cloud (Gateway, Config, OpenFeign), service discovery, Saga, phân tách BookStore thành `catalog`, `order`, `payment` |
| Observability nâng cao | OpenTelemetry, distributed tracing, Loki/Tempo, SLO/SLI |
| Hiệu năng | Profiling (JFR, async-profiler), load test (k6, Gatling), tối ưu JPA, GraalVM Native Image, CRaC |
| Reactive | Spring WebFlux, R2DBC — và khi nào virtual threads là đủ |
| Kiến trúc | Clean/Hexagonal Architecture, DDD, Spring Modulith, event sourcing/CQRS |
| Bảo mật nâng cao | OWASP Top 10, OAuth2 Authorization Server, mTLS, secret rotation |
| Infrastructure as Code | Terraform, Pulumi, AWS CDK; GitOps với Argo CD |
| Chứng chỉ | AWS Certified Developer / Solutions Architect, CKAD, Spring Certified Professional |

Lời khuyên: hãy **hoàn thiện BookStore thành một dự án portfolio** (README rõ ràng, sơ đồ kiến trúc, link demo, badge CI), rồi xây thêm một dự án của riêng bạn áp dụng toàn bộ kiến thức.

## 🔗 Tài liệu tham khảo

- [Spring Boot – Deploying to the Cloud](https://docs.spring.io/spring-boot/how-to/deployment/cloud.html)
- [Spring Boot – Running Behind a Front-end Proxy Server](https://docs.spring.io/spring-boot/how-to/webserver.html)
- [AWS – Amazon ECS Developer Guide](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html)
- [AWS – Amazon EC2 User Guide](https://docs.aws.amazon.com/ec2/)
- [Azure – App Service documentation](https://learn.microsoft.com/en-us/azure/app-service/)
- [Google Cloud – Cloud Run documentation](https://cloud.google.com/run/docs)
- [Nginx – Documentation](https://nginx.org/en/docs/)
- [Nginx – WebSocket proxying](https://nginx.org/en/docs/http/websocket.html)
- [Cloudflare – Documentation](https://developers.cloudflare.com/)
- [Cloudflare – SSL/TLS encryption modes](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/)
- [Cloudflare – IP Ranges](https://www.cloudflare.com/ips/)
- [Certbot – Instructions](https://certbot.eff.org/)
- [Let's Encrypt – Challenge Types](https://letsencrypt.org/docs/challenge-types/)
- [Docker – Install Docker Engine on Ubuntu](https://docs.docker.com/engine/install/ubuntu/)
