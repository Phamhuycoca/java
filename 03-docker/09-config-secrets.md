# Bài 9: Config & Secrets

> Giai đoạn 3: Docker · Cấp độ: 🔴 Nâng cao · [← Bài trước](08-registry.md) · [Roadmap](ROADMAP.md) · [Bài sau →](10-logging-monitoring-debug.md)

> **Project xuyên suốt – bookstore-api:** cùng một image `bookstore-api:1.4.2` phải chạy được ở dev, staging, production với **DB khác nhau, mật khẩu khác nhau**. Nếu mật khẩu nằm trong image, ai pull image cũng đọc được. Bài này tách **config** khỏi image và đưa **secret** vào container theo cách an toàn.

## 🎯 Mục tiêu

- Áp dụng nguyên tắc **12-Factor: Config** — một image, nhiều môi trường.
- Phân biệt `ARG` và `ENV`, biết secret có thể rò rỉ qua đâu (layer, history, `inspect`).
- Dùng **Compose secrets** (file mount vào `/run/secrets`) và **BuildKit `--secret`** khi build.
- Biết cách tích hợp **secret manager** (HashiCorp Vault, AWS Secrets Manager) với Spring Boot.

## 🧰 Chuẩn bị

- Docker Engine v25+ (BuildKit là builder mặc định từ Engine 23), Compose v2.
- Project `bookstore-api` (Spring Boot 3, Java 21) và `compose.yaml` từ [Bài 7](07-docker-compose.md).

```bash
docker compose version
docker buildx version
```

## 📚 Lý thuyết

### 12-Factor config: env vars

**Là gì?** Factor III của [The Twelve-Factor App](https://12factor.net/config): *lưu config trong môi trường*. Config là mọi thứ thay đổi giữa các deploy (URL DB, credential, feature flag), **không** phải code.

```
                ┌──────────────── 1 image bất biến ────────────────┐
                │        ghcr.io/myorg/bookstore-api:1.4.2         │
                └───────────┬───────────────┬───────────────┬──────┘
                            │               │               │
                 env: dev   │   env: staging│    env: prod  │
            DB=postgres-dev │ DB=pg-staging │ DB=pg-prod    │
```

**Tại sao?** Build một lần, promote cùng image qua các môi trường → thứ bạn test chính là thứ chạy production.

Spring Boot hỗ trợ **relaxed binding**: `spring.datasource.url` ↔ biến môi trường `SPRING_DATASOURCE_URL`. Thứ tự ưu tiên (cao → thấp, rút gọn): tham số dòng lệnh → `SPRING_APPLICATION_JSON` → biến môi trường → `application-{profile}.yml` → `application.yml`.

Các cách truyền env vào container:

```bash
docker run -e SPRING_PROFILES_ACTIVE=prod bookstore-api:1.4.2
docker run -e SPRING_PROFILES_ACTIVE bookstore-api:1.4.2      # lấy giá trị từ shell hiện tại
docker run --env-file ./prod.env bookstore-api:1.4.2
```

Trong `compose.yaml`:

```yaml
services:
  api:
    image: ghcr.io/myorg/bookstore-api:${TAG:-1.4.2}   # interpolation từ .env / shell
    env_file:
      - ./config/common.env
    environment:
      SPRING_PROFILES_ACTIVE: prod
      SPRING_DATASOURCE_URL: jdbc:postgresql://db:5432/bookstore
```

> Phân biệt hai thứ hay nhầm: file `.env` cạnh `compose.yaml` dùng cho **interpolation** `${VAR}` trong file compose; còn `env_file:` thì **đưa biến vào container**.

**Hạn chế của env vars với secret:**
- Hiện ra trong `docker inspect` (ai có quyền Docker API là đọc được).
- Bị process con kế thừa, dễ bị in ra log khi crash hoặc qua endpoint debug (`/actuator/env` nếu mở bừa).
- Khó xoay vòng (rotate) mà không restart.

→ Env vars tốt cho **config**; với **secret** nên dùng file mount hoặc secret manager.

### ARG vs ENV, không lộ secret trong image

| | `ARG` | `ENV` |
|--|------|-------|
| Có hiệu lực | Chỉ lúc **build** | Lúc build **và** lúc chạy container |
| Truyền vào bằng | `docker build --build-arg K=V` | `docker run -e`, hoặc giá trị mặc định trong Dockerfile |
| Lưu trong image? | Không là env runtime, **nhưng** giá trị có thể hiện trong `docker history` nếu được dùng ở `RUN` | Lưu trong image config, xem được bằng `docker inspect` |
| Dùng cho | Version, URL mirror, flag build | Config mặc định không nhạy cảm |

Ví dụ **SAI** — ba cách rò rỉ phổ biến:

```dockerfile
# ❌ 1. ENV: nằm vĩnh viễn trong image config
ENV DB_PASSWORD=S3cret!

# ❌ 2. ARG dùng trong RUN: giá trị lộ ra trong docker history
ARG NEXUS_TOKEN
RUN ./mvnw -s settings.xml -Dnexus.token=$NEXUS_TOKEN package

# ❌ 3. COPY rồi xoá: file vẫn nằm trong layer trước đó
COPY .npmrc /root/.npmrc
RUN npm ci && rm /root/.npmrc
```

Kiểm chứng:

```bash
docker image inspect --format '{{json .Config.Env}}' bookstore-api:bad
# ["PATH=...","DB_PASSWORD=S3cret!"]

docker history --no-trunc bookstore-api:bad | grep -i token
# ... |1 NEXUS_TOKEN=ghp_xxx /bin/sh -c ./mvnw ...
```

Với trường hợp 3: mỗi instruction tạo một layer; `rm` ở layer sau chỉ "che" file chứ không xoá khỏi layer trước. Ai có image đều có thể `docker save` và giải nén từng layer. Multi-stage giảm rủi ro (stage build không vào image cuối) nhưng **image của stage build vẫn có thể bị cache/push** trong CI → vẫn không nên.

> BuildKit có các **build check** (từ Dockerfile frontend 1.8+) cảnh báo `SecretsUsedInArgOrEnv` khi tên `ARG`/`ENV` trông giống secret. Chạy `docker build --check .` để chỉ kiểm tra mà không build (cần Buildx 0.15+).

### Compose secrets, BuildKit `--secret`

#### Compose secrets (runtime)

Compose mount secret thành **file read-only** tại `/run/secrets/<tên>` trong container. Không nằm trong env, không hiện trong `docker inspect` dưới dạng giá trị.

```yaml
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: bookstore
      POSTGRES_USER: bookstore
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password     # image postgres hỗ trợ hậu tố _FILE
    secrets:
      - db_password

  api:
    image: ghcr.io/myorg/bookstore-api:1.4.2
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://db:5432/bookstore
      SPRING_DATASOURCE_USERNAME: bookstore
      SPRING_CONFIG_IMPORT: "optional:configtree:/run/secrets/"
    secrets:
      - source: db_password
        target: spring.datasource.password   # tên file = tên property
    depends_on:
      db:
        condition: service_healthy

secrets:
  db_password:
    file: ./secrets/db_password.txt     # nguồn là file trên host
  # hoặc lấy từ biến môi trường của shell chạy compose:
  # jwt_key:
  #   environment: JWT_SIGNING_KEY
```

Giải thích:
- `configtree:` của Spring Boot đọc **mỗi file trong thư mục thành một property**, tên file là tên property. File `/run/secrets/spring.datasource.password` → property `spring.datasource.password`.
- Image chính thức postgres, mysql, mariadb hỗ trợ biến `*_FILE` để đọc secret từ file.
- Với Compose (không phải Swarm), secret từ `file:` thực chất là **bind mount** file đó; đặt quyền file trên host chặt chẽ (`chmod 600`) và **đừng commit** thư mục `secrets/` (thêm vào `.gitignore` và `.dockerignore`).

> Tên file có dấu chấm trong `target:` là hợp lệ. Nếu không muốn đặt tên file theo property, giữ `target: db_password` và ánh xạ trong `application.yml`: `spring.datasource.password: ${db_password}` (configtree vẫn nạp file `db_password` thành property `db_password`).

#### BuildKit `--secret` (build time)

Khi bước build cần credential (Maven repo nội bộ, npm private registry), dùng **secret mount**: file chỉ tồn tại **trong lúc chạy lệnh `RUN` đó**, không vào layer, không vào cache key.

`Dockerfile`:

```dockerfile
# syntax=docker/dockerfile:1
FROM eclipse-temurin:21-jdk AS build
WORKDIR /workspace
COPY mvnw pom.xml ./
COPY .mvn .mvn
RUN --mount=type=secret,id=maven_settings,target=/root/.m2/settings.xml \
    --mount=type=cache,target=/root/.m2/repository \
    ./mvnw -B dependency:go-offline
COPY src src
RUN --mount=type=secret,id=maven_settings,target=/root/.m2/settings.xml \
    --mount=type=cache,target=/root/.m2/repository \
    ./mvnw -B package -DskipTests
```

Build:

```bash
docker build --secret id=maven_settings,src=$HOME/.m2/settings.xml -t bookstore-api:1.4.2 .

# Secret lấy từ biến môi trường (cần Buildx đời mới; bản cũ chỉ hỗ trợ src=)
export NEXUS_TOKEN=xxxx
docker build --secret id=nexus_token,env=NEXUS_TOKEN .
```

Mặc định (không có `target`) secret được mount tại `/run/secrets/<id>`. Có thể dùng `env=` trong mount để nạp thành biến môi trường chỉ cho lệnh đó (Dockerfile frontend 1.10+):

```dockerfile
RUN --mount=type=secret,id=nexus_token,env=NEXUS_TOKEN \
    ./mvnw -B -Dnexus.token="$NEXUS_TOKEN" package
```

Trong Compose, secret build khai báo ở `build.secrets`:

```yaml
services:
  api:
    build:
      context: .
      secrets:
        - maven_settings
secrets:
  maven_settings:
    file: ~/.m2/settings.xml
```

Còn có `--mount=type=ssh` để dùng SSH agent khi cần `git clone` repo private lúc build: `docker build --ssh default .`.

So sánh:

| Cách | Thời điểm | Lưu trong image? | Lộ qua `inspect`? | Dùng cho |
|-----|----------|-----------------|------------------|---------|
| `ENV` trong Dockerfile | build + run | Có | Có | Config mặc định không nhạy cảm |
| `--build-arg` | build | Có thể (history) | — | Version, flag |
| `-e` / `environment:` | run | Không | Có | Config |
| Compose `secrets:` | run | Không | Chỉ thấy mount, không thấy giá trị | Mật khẩu DB, API key |
| BuildKit `--secret` | build | Không | Không | Token repo private |
| Secret manager | run | Không | Không | Production, rotate tự động |

### Tích hợp secret manager (Vault, AWS Secrets Manager)

**Tại sao?** File secret trên host vẫn là file tĩnh: ai vào được host là đọc được, khó audit, khó rotate. Secret manager cung cấp: mã hoá at-rest, phân quyền chi tiết, **audit log**, **rotation**, secret động (Vault tạo user DB tạm thời có TTL).

Ba mô hình tích hợp:

```
(A) App tự gọi API          (B) Sidecar/agent ghi file        (C) Platform inject
┌────────────┐              ┌────────────┐  ┌────────────┐     ┌────────────────────┐
│ bookstore  │──HTTPS──►Vault│ bookstore  │◄─│ vault-agent│──►  │ ECS/K8s đọc secret │
│ (Spring    │              │ đọc file   │  │ render file│     │ → env/file khi start│
│ Cloud Vault)│             └────────────┘  └────────────┘     └────────────────────┘
└────────────┘
```

**(A) Spring Cloud Vault** — app xác thực với Vault và nạp secret thành property:

```yaml
# application.yml
spring:
  application:
    name: bookstore-api
  config:
    import: "optional:vault://"
  cloud:
    vault:
      uri: http://vault:8200
      authentication: APPROLE          # dev có thể dùng TOKEN
      app-role:
        role-id: ${VAULT_ROLE_ID}
        secret-id: ${VAULT_SECRET_ID}
      kv:
        enabled: true
        backend: secret
        default-context: bookstore-api
```

Dependency: `org.springframework.cloud:spring-cloud-starter-vault-config`. Secret lưu ở `secret/bookstore-api` với key `spring.datasource.password` sẽ thành property tương ứng.

**(A') AWS Secrets Manager** với Spring Cloud AWS (`io.awspring.cloud:spring-cloud-aws-starter-secrets-manager`):

```yaml
spring:
  config:
    import: "aws-secretsmanager:/bookstore/prod/db"
```

Credential AWS lấy từ IAM role của task/instance (không cần access key trong container).

**(C) Platform inject**: ECS task definition có trường `secrets` với `valueFrom` là ARN của Secrets Manager/SSM; Kubernetes có `Secret` + External Secrets Operator. App chỉ thấy env/file → code không phụ thuộc nhà cung cấp.

Dev local thử Vault bằng compose (chế độ dev, **không dùng cho production**):

```yaml
services:
  vault:
    image: hashicorp/vault:1.17
    ports: ["8200:8200"]
    environment:
      VAULT_DEV_ROOT_TOKEN_ID: dev-root-token
    cap_add: [IPC_LOCK]
```

```bash
docker compose exec -e VAULT_ADDR=http://127.0.0.1:8200 -e VAULT_TOKEN=dev-root-token vault \
  vault kv put secret/bookstore-api spring.datasource.password=S3cret!
```

## 🧪 Thực hành (Lab)

**Mục tiêu:** chứng minh `ENV` làm lộ secret, sau đó chuyển `bookstore-api` sang Compose secrets + configtree.

**Bước 1 — Image "xấu":** tạo `Dockerfile.bad`:

```dockerfile
FROM eclipse-temurin:21-jre
ENV SPRING_DATASOURCE_PASSWORD=S3cret!
```

```bash
docker build -f Dockerfile.bad -t leak-demo .
docker image inspect --format '{{json .Config.Env}}' leak-demo
```

Kết quả mong đợi: mảng có `"SPRING_DATASOURCE_PASSWORD=S3cret!"`. Image đã "nhiễm" — không thể gỡ, chỉ có thể xoá và **đổi mật khẩu**.

**Bước 2 — Tạo file secret:**

```bash
mkdir -p secrets
printf 'S3cret!' > secrets/db_password.txt     # printf: không có newline cuối
chmod 600 secrets/db_password.txt
echo "secrets/" >> .gitignore
echo "secrets/" >> .dockerignore
```

> `echo` thêm `\n` cuối file. Entrypoint của postgres và configtree của Spring Boot đều bỏ newline cuối, nhưng nhiều tool khác thì **không** → lỗi xác thực rất khó đoán. Tập thói quen dùng `printf`.

**Bước 3 — Sửa `compose.yaml`** như mục *Compose secrets* ở trên (db dùng `POSTGRES_PASSWORD_FILE`, api dùng `SPRING_CONFIG_IMPORT=optional:configtree:/run/secrets/`).

**Bước 4 — Chạy và kiểm tra:**

```bash
docker compose up -d
docker compose exec api ls -l /run/secrets/
docker compose exec api cat /run/secrets/spring.datasource.password
curl -s localhost:8080/actuator/health
```

Kết quả: thấy file `spring.datasource.password`; health `{"status":"UP"}` (DB kết nối thành công).

**Bước 5 — Xác nhận không lộ qua inspect:**

```bash
docker inspect --format '{{json .Config.Env}}' $(docker compose ps -q api) | grep -c S3cret
```

Kết quả: `0`.

> Lưu ý: nếu volume Postgres đã được khởi tạo với mật khẩu cũ, `POSTGRES_PASSWORD_FILE` không đổi được mật khẩu (chỉ áp dụng khi DB khởi tạo lần đầu). Xoá volume dev hoặc `ALTER USER`.

## ⚠️ Lỗi thường gặp & Best practices

- **Secret trong `ENV`/`ARG`/`COPY`** → nằm vĩnh viễn trong image. Đã lỡ push: coi như lộ, **rotate ngay**, xoá image khỏi registry.
- **Commit `.env` chứa mật khẩu** → thêm vào `.gitignore`; commit `.env.example` không có giá trị thật. Dùng `gitleaks`/secret scanning của GitHub.
- **Quên `.dockerignore`** → `COPY . .` kéo `.env`, `secrets/`, `.git` vào image.
- **File secret có newline thừa** → lỗi xác thực khó hiểu với các tool không tự trim.
- **Mở `/actuator/env` hoặc `/actuator/configprops` ra ngoài** → lộ property (Spring Boot 3 mặc định che giá trị nhạy cảm qua `show-values: never`, đừng đổi thành `always` ở production).
- **Log in ra config khi khởi động** → kiểm tra log không chứa secret.
- Best practice: phân biệt **config** (env) và **secret** (file/secret manager); một image cho mọi môi trường.
- Best practice: secret có **phạm vi nhỏ nhất** (user DB riêng cho app, không dùng `postgres` superuser) và **TTL/rotation**.
- Best practice: CI dùng OIDC (GitHub Actions → AWS/Vault) thay vì lưu access key dài hạn.

## 💼 Câu hỏi phỏng vấn

1. 12-Factor nói gì về config và vì sao quan trọng với container?
<details><summary>Đáp án</summary>

Config (mọi thứ khác nhau giữa các deploy) phải tách khỏi code và lưu trong môi trường. Với container, điều này cho phép build một image bất biến rồi promote qua dev/staging/prod chỉ bằng cách đổi env — thứ đã test chính là thứ chạy production, không phải build lại.
</details>

2. `ARG` và `ENV` khác nhau thế nào? Có dùng `ARG` để truyền secret được không?
<details><summary>Đáp án</summary>

`ARG` chỉ tồn tại lúc build, `ENV` tồn tại cả lúc build và trong container khi chạy (lưu ở image config). Không nên dùng `ARG` cho secret: giá trị dùng trong `RUN` được ghi vào metadata của layer và hiện trong `docker history`, cũng có thể nằm trong build cache/provenance. Dùng `RUN --mount=type=secret` thay thế.
</details>

3. Tại sao `COPY secret` rồi `RUN rm secret` vẫn lộ?
<details><summary>Đáp án</summary>

Mỗi instruction tạo một layer bất biến. File được thêm ở layer `COPY`; `rm` ở layer sau chỉ tạo "whiteout" che file khi nhìn từ filesystem hợp nhất, nhưng layer gốc vẫn chứa file. `docker save` và giải nén layer là lấy được.
</details>

4. Compose secrets hoạt động thế nào? Khác gì biến môi trường?
<details><summary>Đáp án</summary>

Secret được mount thành file read-only ở `/run/secrets/<name>` (với Compose thường là bind mount từ file nguồn; với Swarm là tmpfs và được mã hoá trong Raft). Giá trị không nằm trong env của container nên không hiện qua `docker inspect`, không bị process con kế thừa, ít bị log ra. App đọc file (ví dụ Spring `configtree:` hoặc biến `*_FILE`).
</details>

5. BuildKit secret mount đảm bảo điều gì?
<details><summary>Đáp án</summary>

Secret chỉ được mount vào filesystem (mặc định tmpfs tại `/run/secrets/<id>`) trong thời gian chạy lệnh `RUN` có `--mount=type=secret`; không được ghi vào layer, không ảnh hưởng cache key và không lưu vào image. Truyền vào bằng `docker build --secret id=...,src=...` hoặc `env=...`.
</details>

6. Spring Boot đọc secret dạng file như thế nào?
<details><summary>Đáp án</summary>

Dùng `spring.config.import=configtree:/run/secrets/` — mỗi file trong thư mục trở thành một property, tên file là tên property, nội dung là giá trị. Thích hợp cho Docker/Compose secrets và Kubernetes Secret mount dạng volume.
</details>

7. Khi nào nên dùng secret manager thay vì file secret?
<details><summary>Đáp án</summary>

Khi cần mã hoá tập trung, phân quyền chi tiết, audit ai đọc secret, rotation tự động, secret động có TTL (Vault database engine), hoặc nhiều service/môi trường dùng chung. File secret trên host phù hợp dev hoặc hệ thống nhỏ.
</details>

8. Phát hiện mật khẩu DB đã bị push lên registry trong một image public, bạn xử lý ra sao?
<details><summary>Đáp án</summary>

Coi secret đã lộ: rotate mật khẩu ngay (đổi trên DB, cập nhật nơi lưu secret, redeploy); xoá image/tag khỏi registry (nhưng có thể đã bị pull); kiểm tra audit log DB để phát hiện truy cập lạ; sửa Dockerfile dùng runtime secret; thêm secret scanning (Trivy `--scanners secret`, gitleaks) vào CI để chặn tái phát.
</details>

## 🏋️ Bài tập

**Cơ bản**
- Tạo `Dockerfile.bad` có `ARG API_KEY` dùng trong `RUN echo $API_KEY > /dev/null`, build với `--build-arg API_KEY=abc` và tìm giá trị trong `docker history --no-trunc`.
- Chạy `docker build --check .` trên Dockerfile đó và đọc cảnh báo.

**Trung bình**
- Chuyển `bookstore-api` sang Compose secrets cho mật khẩu DB **và** JWT signing key (`app.jwt.secret`) bằng configtree.
- Viết lại Dockerfile dùng `--mount=type=secret` cho `settings.xml` của Maven repo nội bộ (có thể giả lập bằng một `settings.xml` có mirror).

**Nâng cao**
- Thêm Vault dev vào compose, dùng Spring Cloud Vault với `authentication: TOKEN` để nạp `spring.datasource.password`. Sau đó đổi sang AppRole.
- Thử Vault database secrets engine: Vault tạo user Postgres tạm thời TTL 1h cho `bookstore-api`; quan sát user mới trong `\du` của psql.

## 🔗 Tài liệu tham khảo

- [The Twelve-Factor App – Config](https://12factor.net/config)
- [Docker Docs – Build secrets](https://docs.docker.com/build/building/secrets/)
- [Docker Docs – Build checks](https://docs.docker.com/build/checks/)
- [Docker Docs – Secrets in Compose](https://docs.docker.com/compose/how-tos/use-secrets/)
- [Docker Docs – Compose file: secrets](https://docs.docker.com/reference/compose-file/secrets/)
- [Spring Boot – Externalized Configuration (configtree)](https://docs.spring.io/spring-boot/reference/features/external-config.html)
- [Spring Cloud Vault](https://docs.spring.io/spring-cloud-vault/reference/)
- [Spring Cloud AWS](https://github.com/awspring/spring-cloud-aws)
- [HashiCorp Vault (GitHub)](https://github.com/hashicorp/vault)
