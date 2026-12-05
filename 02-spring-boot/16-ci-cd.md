# Bài 16: CI/CD

> Giai đoạn 2: Spring Boot Backend · [← Bài trước](15-packaging-container.md) · [Roadmap](ROADMAP.md) · [Bài sau →](17-deploy-to-cloud.md)

> **Project xuyên suốt – BookStore API:** mỗi khi có Pull Request, hệ thống tự build và chạy toàn bộ test (kể cả Testcontainers). Khi merge vào `main`, hệ thống tự build Docker image (Bài 15), đẩy lên registry và deploy lên server bằng Docker Compose — không ai phải SSH vào server gõ lệnh tay.

## 🎯 Mục tiêu

- Phân biệt **Continuous Integration**, **Continuous Delivery**, **Continuous Deployment**.
- Viết pipeline **GitHub Actions** đầy đủ: Build → Test → Push Image → Deploy.
- Viết pipeline tương đương trên **GitLab CI**.
- Quản lý **secret**, **environment**, cache, chiến lược deploy và rollback.

## 🧰 Chuẩn bị

- Repo BookStore trên GitHub (hoặc GitLab), đã có `Dockerfile` và `docker-compose.yml` từ [Bài 15](15-packaging-container.md).
- Test chạy được bằng `./mvnw verify` (Bài 13).
- Một server Linux (VPS/EC2) đã cài Docker + Compose plugin để làm đích deploy, có user `deploy` đăng nhập bằng SSH key.
- Registry: **GitHub Container Registry (GHCR)** `ghcr.io` hoặc GitLab Container Registry (đều có sẵn, miễn phí cho repo public).

## 📚 Lý thuyết

### CI/CD là gì?

```
 Developer ─push─▶ Git ──▶ ┌──────────── Pipeline ────────────────────────────────┐
                           │ Build ─▶ Test ─▶ Package ─▶ Push Image ─▶ Deploy     │
                           │  (CI: mỗi commit/PR)       (CD: sau khi merge main)  │
                           └──────────────────────────────────────────────────────┘
```

| Khái niệm | Ý nghĩa |
|----------|---------|
| Continuous Integration (CI) | Mỗi thay đổi được build + test tự động, phát hiện lỗi sớm, nhánh chính luôn "xanh" |
| Continuous Delivery | Artifact luôn sẵn sàng deploy; bước deploy production **cần người bấm duyệt** |
| Continuous Deployment | Mọi thay đổi qua được pipeline đều **tự động** lên production |

Lợi ích: phản hồi nhanh, giảm lỗi do thao tác tay, release nhỏ và thường xuyên, dễ rollback, có lịch sử rõ ràng.

### Các khái niệm chung

| Khái niệm | GitHub Actions | GitLab CI |
|----------|---------------|-----------|
| File cấu hình | `.github/workflows/*.yml` | `.gitlab-ci.yml` |
| Nhóm bước | `job` → `steps` | `stage` → `job` → `script` |
| Máy chạy | Runner (`ubuntu-latest` hoặc self-hosted) | Runner (shared hoặc self-hosted) |
| Tái sử dụng | Action (`uses: actions/checkout@v4`) | `include`, `extends`, templates |
| Secret | Settings → Secrets and variables | Settings → CI/CD → Variables (masked/protected) |
| Môi trường | `environment:` + protection rules | `environment:` + protected environments |
| Truyền file giữa job | `actions/upload-artifact` / `download-artifact` | `artifacts:` |

### GitHub Actions

#### Pipeline hoàn chỉnh cho BookStore

`.github/workflows/ci-cd.yml`:

```yaml
name: BookStore CI/CD

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
  workflow_dispatch:            # cho phép chạy tay từ tab Actions

# Huỷ run cũ của cùng nhánh khi có commit mới
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}   # ví dụ: my-org/bookstore-api (phải viết thường)

jobs:
  # ─────────────────────────────── 1. BUILD & TEST ───────────────────────────────
  build-test:
    name: Build & Test
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Set up JDK 21
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '21'
          cache: maven                  # cache ~/.m2 theo hash của pom.xml

      - name: Build & run tests (unit + integration với Testcontainers)
        run: ./mvnw -B -ntp verify      # runner ubuntu-latest có sẵn Docker cho Testcontainers

      - name: Upload test reports
        if: always()                    # vẫn upload khi test fail để xem lỗi
        uses: actions/upload-artifact@v4
        with:
          name: test-reports
          path: |
            target/surefire-reports/
            target/failsafe-reports/
          retention-days: 7

      - name: Upload JAR
        uses: actions/upload-artifact@v4
        with:
          name: app-jar
          path: target/*.jar
          retention-days: 3

  # ─────────────────────────────── 2. BUILD & PUSH IMAGE ─────────────────────────
  docker:
    name: Build & Push Image
    needs: build-test
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write                   # cần để push lên GHCR bằng GITHUB_TOKEN
    outputs:
      image-tag: ${{ steps.vars.outputs.tag }}
    steps:
      - uses: actions/checkout@v4

      - name: Compute image tag
        id: vars
        run: echo "tag=sha-${GITHUB_SHA::7}" >> "$GITHUB_OUTPUT"

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Log in to GHCR
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract metadata (tags, labels)
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}
          tags: |
            type=sha,prefix=sha-,format=short
            type=raw,value=latest,enable={{is_default_branch}}

      - name: Build and push
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max

  # ─────────────────────────────── 3. DEPLOY ─────────────────────────────────────
  deploy:
    name: Deploy to Production
    needs: docker
    runs-on: ubuntu-latest
    environment:
      name: production                  # cấu hình "Required reviewers" để cần duyệt tay
      url: https://api.bookstore.example.com
    steps:
      - name: Set up SSH key
        run: |
          mkdir -p ~/.ssh
          echo "${{ secrets.DEPLOY_SSH_KEY }}" > ~/.ssh/id_ed25519
          chmod 600 ~/.ssh/id_ed25519
          echo "${{ secrets.DEPLOY_KNOWN_HOSTS }}" > ~/.ssh/known_hosts

      - name: Deploy via SSH
        env:
          HOST: ${{ secrets.DEPLOY_HOST }}
          USER: ${{ secrets.DEPLOY_USER }}
          TAG: ${{ needs.docker.outputs.image-tag }}
          GHCR_USER: ${{ github.actor }}
          GHCR_TOKEN: ${{ secrets.GHCR_PULL_TOKEN }}
        run: |
          ssh "$USER@$HOST" bash -s <<EOF
            set -euo pipefail
            cd /opt/bookstore
            echo "$GHCR_TOKEN" | docker login ghcr.io -u "$GHCR_USER" --password-stdin
            sed -i "s/^APP_VERSION=.*/APP_VERSION=$TAG/" .env
            docker compose pull app
            docker compose up -d --no-build app
            docker image prune -f
          EOF

      - name: Smoke test
        run: |
          for i in $(seq 1 30); do
            if curl -fsS https://api.bookstore.example.com/actuator/health/readiness; then
              echo "Deploy OK"; exit 0
            fi
            sleep 5
          done
          echo "Health check failed"; exit 1
```

Giải thích:
- **`on`**: PR vào `main` chỉ chạy job `build-test`; push vào `main` chạy cả 3 job (nhờ điều kiện `if`).
- **`needs`**: tạo chuỗi phụ thuộc Build/Test → Image → Deploy; job sau chỉ chạy khi job trước thành công.
- **`permissions`**: cấp quyền tối thiểu cho `GITHUB_TOKEN` (least privilege).
- **Tag image theo commit SHA** → biết chính xác code nào đang chạy, rollback bằng cách deploy lại tag cũ.
- **`cache-from/to: type=gha`**: cache layer Docker giữa các lần chạy.
- **`environment: production`**: trong *Settings → Environments* bật *Required reviewers* → pipeline dừng chờ người duyệt (Continuous Delivery). Secret có thể gắn riêng cho environment.
- Trên server, `docker-compose.yml` dùng `image: ghcr.io/my-org/bookstore-api:${APP_VERSION}` (không có `build:`).

Secret cần tạo (*Settings → Secrets and variables → Actions*):

| Secret | Nội dung |
|-------|---------|
| `DEPLOY_HOST` | IP/hostname server |
| `DEPLOY_USER` | User SSH (ví dụ `deploy`, thuộc group `docker`) |
| `DEPLOY_SSH_KEY` | Private key (tạo riêng cho CI: `ssh-keygen -t ed25519`) |
| `DEPLOY_KNOWN_HOSTS` | Kết quả `ssh-keyscan <host>` (chống MITM) |
| `GHCR_PULL_TOKEN` | Personal access token chỉ có quyền `read:packages` để server pull image private |

> `GITHUB_TOKEN` được tạo tự động cho mỗi run, không cần khai báo.

#### Một số mở rộng hay dùng

```yaml
# Ma trận: test trên nhiều phiên bản Java
strategy:
  matrix:
    java: [ '21', '23' ]
steps:
  - uses: actions/setup-java@v4
    with:
      distribution: temurin
      java-version: ${{ matrix.java }}
```

```yaml
# Chỉ chạy khi file liên quan thay đổi
on:
  push:
    paths:
      - 'src/**'
      - 'pom.xml'
      - 'Dockerfile'
```

```yaml
# Release theo tag: push tag v1.2.0 → image ghcr.io/...:1.2.0
on:
  push:
    tags: [ 'v*.*.*' ]
# trong metadata-action:
#   tags: type=semver,pattern={{version}}
```

Thêm bước chất lượng vào job `build-test`: kiểm tra format (Spotless), phân tích tĩnh (SonarQube/SonarCloud), coverage (JaCoCo), quét dependency (OWASP Dependency-Check), quét image (Trivy) trước khi push.

### GitLab CI

`.gitlab-ci.yml` tương đương:

```yaml
stages:
  - build
  - test
  - package
  - deploy

variables:
  MAVEN_OPTS: "-Dmaven.repo.local=$CI_PROJECT_DIR/.m2/repository"
  MAVEN_CLI_OPTS: "-B -ntp"
  IMAGE_TAG: "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA"

default:
  image: maven:3.9-eclipse-temurin-21

cache:
  key:
    files:
      - pom.xml
  paths:
    - .m2/repository

build:
  stage: build
  script:
    - mvn $MAVEN_CLI_OPTS compile

test:
  stage: test
  services:
    - name: docker:27-dind
      alias: docker
  variables:
    # Cho Testcontainers dùng Docker-in-Docker
    DOCKER_HOST: "tcp://docker:2375"
    DOCKER_TLS_CERTDIR: ""
    TESTCONTAINERS_HOST_OVERRIDE: "docker"
  script:
    - mvn $MAVEN_CLI_OPTS verify
  artifacts:
    when: always
    reports:
      junit:
        - target/surefire-reports/TEST-*.xml
        - target/failsafe-reports/TEST-*.xml
    paths:
      - target/*.jar
    expire_in: 3 days

package:
  stage: package
  image: docker:27
  services:
    - docker:27-dind
  variables:
    DOCKER_TLS_CERTDIR: "/certs"
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
  script:
    - echo "$CI_REGISTRY_PASSWORD" | docker login -u "$CI_REGISTRY_USER" --password-stdin "$CI_REGISTRY"
    - docker build -t "$IMAGE_TAG" -t "$CI_REGISTRY_IMAGE:latest" .
    - docker push "$IMAGE_TAG"
    - docker push "$CI_REGISTRY_IMAGE:latest"

deploy_production:
  stage: deploy
  image: alpine:3.20
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
      when: manual                     # cần bấm nút để deploy
  environment:
    name: production
    url: https://api.bookstore.example.com
  before_script:
    - apk add --no-cache openssh-client
    - mkdir -p ~/.ssh && chmod 700 ~/.ssh
    - echo "$DEPLOY_SSH_KEY" > ~/.ssh/id_ed25519 && chmod 600 ~/.ssh/id_ed25519
    - echo "$DEPLOY_KNOWN_HOSTS" > ~/.ssh/known_hosts
  script:
    - >
      ssh "$DEPLOY_USER@$DEPLOY_HOST"
      "cd /opt/bookstore &&
       sed -i 's/^APP_VERSION=.*/APP_VERSION=$CI_COMMIT_SHORT_SHA/' .env &&
       docker compose pull app &&
       docker compose up -d --no-build app"
```

Ghi chú:
- `CI_REGISTRY`, `CI_REGISTRY_IMAGE`, `CI_REGISTRY_USER`, `CI_REGISTRY_PASSWORD`, `CI_COMMIT_SHORT_SHA`, `CI_DEFAULT_BRANCH` là **biến định sẵn** của GitLab.
- Docker-in-Docker cần runner cho phép `privileged`. Shared runner của GitLab.com hỗ trợ; runner tự host phải cấu hình.
- Biến `DEPLOY_SSH_KEY`... tạo ở *Settings → CI/CD → Variables*, đánh dấu **Masked** và **Protected** (chỉ dùng trên nhánh/tag được bảo vệ).
- `when: manual` + protected environment ≈ Continuous Delivery với bước duyệt.

### Chiến lược deploy

| Chiến lược | Cách làm | Ưu | Nhược |
|-----------|---------|----|-------|
| Recreate | Dừng bản cũ, chạy bản mới | Đơn giản | Có downtime |
| Rolling | Thay dần từng instance | Không downtime, ít tài nguyên | Hai version chạy song song một lúc |
| Blue-Green | Dựng môi trường mới song song, chuyển traffic một lần | Rollback tức thì | Tốn gấp đôi tài nguyên |
| Canary | Chuyển 5% → 25% → 100% traffic | Giảm rủi ro, đo thực tế | Cần hạ tầng routing + monitoring tốt |

Với Docker Compose 1 server, `docker compose up -d` là kiểu recreate (downtime vài giây). Để zero-downtime cần nhiều instance sau Nginx ([Bài 17](17-deploy-to-cloud.md)) hoặc nền tảng có sẵn rolling (ECS, Cloud Run, Kubernetes).

**Database migration** (Flyway, [Bài 6](06-spring-data-jpa.md)) chạy khi app khởi động. Khi rolling/blue-green, bản cũ và bản mới cùng dùng một DB → migration phải **tương thích ngược** (expand → migrate → contract): thêm cột mới trước, bỏ cột cũ ở release sau.

**Rollback**: deploy lại image tag trước đó (`APP_VERSION=sha-<cũ>`). Vì vậy không bao giờ chỉ dựa vào tag `latest`.

### Pipeline "tốt" trông thế nào?

```
PR mở ──▶ format/lint ─▶ unit test ─▶ integration test ─▶ build image (không push) ─▶ review
merge ──▶ build ─▶ test ─▶ quét bảo mật ─▶ push image (sha) ─▶ deploy staging ─▶ smoke test
      ──▶ [duyệt] ─▶ deploy production ─▶ smoke test ─▶ thông báo Slack ─▶ (tự rollback nếu fail)
```

- Nhanh: mục tiêu < 10 phút cho PR (cache dependency, chạy song song).
- Tin cậy: test không flaky; pipeline đỏ thì không merge (branch protection: *Require status checks to pass*).
- Bảo mật: secret không in ra log, quyền tối thiểu, action bên thứ ba ghim version (tốt nhất ghim theo commit SHA).

## ⚠️ Lỗi thường gặp & Best practices

- **Commit secret vào repo** hoặc `echo $SECRET` trong log → dùng secret store; GitHub/GitLab tự mask nhưng không phải mọi trường hợp (ví dụ base64 của secret).
- **Quên `permissions: packages: write`** → push GHCR lỗi `denied`.
- **Tên image có chữ hoa** (`My-Org/BookStore`) → Docker từ chối; registry yêu cầu chữ thường.
- **Testcontainers không chạy trên GitLab** → thiếu service `docker:dind` hoặc `DOCKER_HOST`.
- **Không cache Maven** → mỗi run tải lại hàng trăm MB.
- **Deploy tag `latest`** → không rollback được, server có thể pull nhầm.
- **Pipeline chạy deploy từ PR** (fork) → nguy cơ lộ secret. Chỉ deploy từ `main`/tag, dùng `pull_request` (không phải `pull_request_target`) cho code chưa tin cậy.
- **Không có smoke test sau deploy** → "deploy thành công" nhưng app crash loop.
- **Migration phá vỡ tương thích** khi rolling deploy → bản cũ lỗi giữa chừng.
- Best practice: build image **một lần**, promote cùng image qua staging → production (chỉ khác cấu hình).
- Best practice: dùng OIDC (`id-token: write`) để đăng nhập cloud (AWS/GCP/Azure) thay vì lưu access key lâu dài.

## 💼 Câu hỏi phỏng vấn

1. Phân biệt Continuous Integration, Continuous Delivery và Continuous Deployment.
<details><summary>Đáp án</summary>

CI: tích hợp code thường xuyên, mỗi thay đổi được build và test tự động. Continuous Delivery: mọi thay đổi qua pipeline đều ở trạng thái sẵn sàng release, deploy production cần thao tác duyệt. Continuous Deployment: tự động deploy production không cần người duyệt.
</details>

2. Vì sao tag Docker image theo commit SHA thay vì `latest`?
<details><summary>Đáp án</summary>

Tag SHA bất biến và truy vết được chính xác mã nguồn; dễ rollback bằng cách deploy lại tag cũ; tránh cache/pull nhầm. `latest` thay đổi liên tục, không biết đang chạy version nào.
</details>

3. Làm sao chạy Testcontainers trong CI?
<details><summary>Đáp án</summary>

GitHub Actions `ubuntu-latest` có sẵn Docker nên chạy trực tiếp. GitLab CI dùng service `docker:dind` (runner privileged) và đặt `DOCKER_HOST=tcp://docker:2375`, `DOCKER_TLS_CERTDIR=""`, có thể thêm `TESTCONTAINERS_HOST_OVERRIDE`. Cách khác là Testcontainers Cloud hoặc runner có mount Docker socket.
</details>

4. Quản lý secret trong pipeline thế nào cho an toàn?
<details><summary>Đáp án</summary>

Lưu trong secret store của CI (GitHub Secrets, GitLab masked/protected variables) hoặc vault; giới hạn theo environment/nhánh bảo vệ; cấp quyền tối thiểu; ưu tiên credentials ngắn hạn qua OIDC; không in ra log; không cho workflow từ fork truy cập secret.
</details>

5. `needs` trong GitHub Actions và `stages` trong GitLab CI dùng để làm gì?
<details><summary>Đáp án</summary>

Xác định thứ tự và phụ thuộc giữa các job. GitHub mặc định chạy các job song song, `needs` tạo phụ thuộc. GitLab chạy theo stage tuần tự, các job cùng stage chạy song song; có thể dùng `needs` để tạo DAG vượt stage.
</details>

6. Blue-green và canary deployment khác nhau thế nào?
<details><summary>Đáp án</summary>

Blue-green: có hai môi trường đầy đủ, chuyển 100% traffic sang bản mới một lần; rollback bằng cách chuyển lại. Canary: chuyển dần một tỉ lệ nhỏ traffic sang bản mới, theo dõi metric rồi tăng dần; giảm phạm vi ảnh hưởng nếu bản mới lỗi.
</details>

7. Làm sao rollback khi deploy lỗi?
<details><summary>Đáp án</summary>

Deploy lại image của version trước (tag SHA cũ) hoặc chuyển traffic về môi trường cũ (blue-green). DB migration cần tương thích ngược để bản cũ vẫn chạy được trên schema mới. Tự động hoá: smoke test/health check sau deploy, fail thì tự rollback.
</details>

8. Làm sao tăng tốc pipeline?
<details><summary>Đáp án</summary>

Cache dependency (Maven/Gradle) và Docker layer; chạy job song song; chỉ chạy khi file liên quan thay đổi (`paths`, `rules:changes`); huỷ run cũ (`concurrency`); tách test nhanh/chậm; dùng runner mạnh hơn hoặc self-hosted.
</details>

## 🏋️ Bài tập

**Cơ bản**
- Tạo workflow GitHub Actions chạy `./mvnw verify` cho mỗi PR, upload test report. Bật branch protection yêu cầu check này phải pass trước khi merge.

**Trung bình**
- Thêm job build và push image lên GHCR với tag `sha-xxxxxxx` khi push vào `main`, dùng cache `type=gha`. Kiểm tra image trong tab *Packages*.
- Thêm bước quét image bằng Trivy, fail pipeline nếu có lỗ hổng mức CRITICAL.

**Nâng cao**
- Hoàn thiện job deploy qua SSH tới VPS chạy Docker Compose, có environment `production` cần duyệt, smoke test và tự rollback về tag trước nếu health check thất bại.
- Viết `.gitlab-ci.yml` tương đương, chạy Testcontainers bằng Docker-in-Docker.
- Thêm môi trường `staging` tự deploy sau merge; `production` chỉ deploy khi push tag `v*.*.*`.

## 🔗 Tài liệu tham khảo

- [GitHub Actions – Documentation](https://docs.github.com/en/actions)
- [GitHub – Publishing Docker images](https://docs.github.com/en/actions/use-cases-and-examples/publishing-packages/publishing-docker-images)
- [GitHub – Using environments for deployment](https://docs.github.com/en/actions/deployment/targeting-different-environments/using-environments-for-deployment)
- [actions/setup-java](https://github.com/actions/setup-java)
- [docker/build-push-action](https://github.com/docker/build-push-action)
- [GitLab CI/CD – Documentation](https://docs.gitlab.com/ee/ci/)
- [GitLab – Predefined CI/CD variables](https://docs.gitlab.com/ee/ci/variables/predefined_variables.html)
- [Testcontainers – Continuous Integration](https://java.testcontainers.org/supported_docker_environment/continuous_integration/gitlab_ci/)
- [Martin Fowler – Continuous Integration](https://martinfowler.com/articles/continuousIntegration.html)
