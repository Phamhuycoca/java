# Bài 13: GitLab CI & Jenkins 🔵

> Chuyên đề: CI/CD · [← Bài trước](12-gitops-promotion.md) · [Roadmap](ROADMAP.md) · [Bài sau →](14-monorepo-performance.md)

> **Bối cảnh:** Bookstore mua lại một công ty nhỏ làm phần mềm kho. Bên đó dùng Jenkins, với 60 job tạo bằng tay trên giao diện từ năm 2017; người dựng nó đã nghỉ. Một đối tác khác thì bàn giao code trên GitLab. Có người đề xuất chuyển hết sang GitHub Actions trong một tháng. Khi thử chuyển job đầu tiên, họ phát hiện nó phụ thuộc vào một plugin, một biến môi trường khai báo ở máy chủ, và một file `settings.xml` nằm trong thư mục home của user `jenkins`. Job đó mất chín ngày. Ngược lại, OrderService của bookstore, nơi mọi logic nằm trong `scripts/ci.sh`, chạy được trên GitLab sau một buổi chiều. Khác biệt không nằm ở công cụ.

## 🎯 Mục tiêu

- Đọc hiểu một pipeline **GitLab CI** và **Jenkins** khi đã biết GitHub Actions.
- Dựng **cùng một pipeline** trên cả ba công cụ.
- Biết những **bẫy riêng** của từng công cụ.
- Chọn công cụ theo hoàn cảnh, và lập kế hoạch chuyển đổi có thứ tự.

## 🧰 Chuẩn bị

- [Bài 3](03-github-actions-core.md), [bài 4](04-github-actions-advanced.md) (GitHub Actions) và [bài 9](09-environments-deployment.md) (deploy).
- [Spring bài 16](../02-spring-boot/16-ci-cd.md) đã có một pipeline GitLab cho Spring Boot; bài này không lặp lại phần nhập môn.

---

## 📚 Lý thuyết

### 1. Bảng ánh xạ

| Khái niệm | GitHub Actions | GitLab CI | Jenkins (declarative) |
|---|---|---|---|
| File | `.github/workflows/*.yml` | `.gitlab-ci.yml` | `Jenkinsfile` |
| Đơn vị chạy trên một máy | job | job | `stage` có `agent` |
| Thứ tự | `needs` | `stages`, `needs` | `stages`, `parallel` |
| Điều kiện | `on`, `if` | `rules`, `workflow:rules` | `when`, trigger |
| Máy chạy | runner | runner (executor `docker`, `kubernetes`) | agent |
| Môi trường của job | máy ảo + `setup-*` | **container** (`image:`) | tùy agent; `docker { image … }` |
| Lấy code | `actions/checkout` | **Tự động** | Tự động (`checkout scm`) |
| Chuyển file | artifact | `artifacts` | `stash`, `archiveArtifacts` |
| Chuyển giá trị | job output | `artifacts:reports:dotenv` | biến Groovy |
| Hủy lần chạy cũ | `concurrency` + `cancel-in-progress` | `interruptible` + `workflow:auto_cancel` | `disableConcurrentBuilds(abortPrevious: true)` |
| Một lần deploy mỗi lúc | `concurrency` | `resource_group` | `lock` (plugin) |
| Phê duyệt | environment | `when: manual`, protected environment | `input` |
| Dùng chung | reusable workflow, composite action | `include`, `extends`, CI/CD component | shared library |
| OIDC | `permissions: id-token` | `id_tokens` | plugin |
| Merge queue | merge queue | merge trains (gói trả phí) | không có |

### 2. GitLab CI: những điểm khác cần nhớ

- **Job chạy trong container.** `image: maven:3.9-eclipse-temurin-21` thay cho bước cài JDK. Nhanh và rõ ràng, nhưng công cụ nào thiếu trong image thì phải tự cài.
- **Mặc định các stage chạy lần lượt**: mọi job của stage trước phải xong. Thêm `needs` để job chạy ngay khi thứ nó cần đã xong.
- **Artifact tự tải xuống** cho mọi job ở stage sau. Tiện, và chậm khi artifact lớn. Đặt `dependencies: []` hoặc `needs: [{ job: x, artifacts: false }]` để tắt.
- **Pipeline trùng.** Một nhánh có merge request sẽ sinh cả *branch pipeline* lẫn *merge request pipeline*. Luôn đặt `workflow:rules` ở đầu file:

```yaml
workflow:
  auto_cancel: { on_new_commit: interruptible }
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
```

- **Biến bí mật** có hai công tắc độc lập: *masked* (che trong log) và *protected* (chỉ cho nhánh, tag được bảo vệ). Mật khẩu production phải bật **cả hai** và gắn với environment. Chỉ bật *masked* thì một nhánh bất kỳ vẫn dùng được nó.
- Merge request pipeline mặc định chạy trên **nhánh nguồn**, không phải kết quả sau khi gộp như GitHub. Muốn vậy cần *merged results pipelines* (gói trả phí).

### 3. Jenkins: những điểm khác cần nhớ

Jenkins là một **bộ khung** bạn tự vận hành: nó làm được mọi thứ, và mọi thứ là việc của bạn.

- **Pipeline phải nằm trong `Jenkinsfile`**, không tạo trên giao diện. Job tạo bằng tay không có lịch sử, không review được, và mất theo máy chủ. Cấu hình của chính Jenkins cũng nên là code (plugin *Configuration as Code*).
- **Không chạy build trên controller.** Đặt số executor của nó bằng 0. Build chạy ở đó đọc được mọi credential của hệ thống.
- **Plugin là điểm mạnh và điểm yếu.** Mỗi plugin là code của bên thứ ba chạy trong controller. Giữ ít, cập nhật đều, và theo dõi [cảnh báo bảo mật](https://www.jenkins.io/security/advisories/).
- **Dấu nháy có ý nghĩa bảo mật:**

```groovy
withCredentials([string(credentialsId: 'api-token', variable: 'TOKEN')]) {
    sh "curl -H 'Authorization: $TOKEN' …"     // ❌ nháy KÉP: Groovy chép giá trị vào câu lệnh, lộ trong danh sách tiến trình
    sh 'curl -H "Authorization: $TOKEN" …'     // ✅ nháy ĐƠN: shell tự đọc biến môi trường
}
```

Nháy kép với dữ liệu người dùng (tên nhánh, tham số) còn là lỗi injection, giống `${{ }}` ở [bài 8](08-pipeline-security.md).

- `sh` chạy với `-xe`, **không có `pipefail`**. Và khi script bắt đầu bằng `#!/bin/bash` thì cả `-xe` cũng mất. Tự viết `set -euo pipefail`, hoặc gọi script trong repo.
- `input` chờ người duyệt sẽ **chiếm một agent** trong suốt thời gian chờ, nếu bạn đặt nó trong stage có agent. Đặt `agent none` cho stage đó.

### 4. Chọn công cụ nào?

| Hoàn cảnh | Nghiêng về |
|---|---|
| Code trên GitHub | GitHub Actions |
| Code trên GitLab, hoặc phải tự cài toàn bộ nền tảng trong mạng riêng | GitLab CI |
| Đã có Jenkins chạy ổn, có người vận hành | Giữ, và dọn dẹp dần |
| Phần cứng đặc biệt, quy trình rất khác thường | Jenkins |
| Bắt đầu từ đầu, không có lý do nào ở trên | Công cụ **đi kèm nơi chứa code** |

Chi phí thật của Jenkins không nằm ở giấy phép (nó miễn phí) mà ở thời gian vận hành: nâng cấp, plugin, agent, sao lưu, bảo mật. Hãy cộng nó vào trước khi so sánh.

Công cụ nào trong ba cũng đủ tốt. Nếu pipeline của bạn chậm hay đỏ vô cớ, đổi công cụ sẽ mang theo nguyên các vấn đề đó.

---

## 💻 Cùng một pipeline, ba công cụ

Bản GitHub Actions đã có ở [bài 4](04-github-actions-advanced.md) và [bài 9](09-environments-deployment.md). Hai bản dưới gọi **cùng những script**: `scripts/ci.sh`, và `scripts/deploy.sh` ở [bài 16](16-case-study-bookstore.md), vốn gộp các bước deploy của bài 9.

### GitLab CI

```yaml
# .gitlab-ci.yml
stages: [test, image, staging, production]

workflow:
  auto_cancel: { on_new_commit: interruptible }
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

default:
  interruptible: true                      # mặc định hủy được; job deploy tắt đi
  timeout: 15 minutes

# --- Test ---------------------------------------------------------------
.testcontainers:                           # Docker cho Testcontainers
  services: [{ name: 'docker:29-dind', alias: docker }]
  variables:
    DOCKER_HOST: tcp://docker:2375
    DOCKER_TLS_CERTDIR: ""
    TESTCONTAINERS_HOST_OVERRIDE: docker

order-test:
  extends: .testcontainers
  stage: test
  image: maven:3.9-eclipse-temurin-21
  variables: { MAVEN_OPTS: -Dmaven.repo.local=$CI_PROJECT_DIR/.m2 }     # chỉ cache được thư mục trong project
  cache:
    key: { files: [services/order/pom.xml] }
    paths: [.m2/]
  script:
    - cd services/order && bash scripts/ci.sh
  artifacts:
    when: always                           # lấy báo cáo cả khi test đỏ
    reports:
      junit: services/order/target/*-reports/TEST-*.xml      # GitLab tự hiện trong merge request
    expire_in: 7 days

inventory-test:
  extends: .testcontainers
  stage: test
  image: mcr.microsoft.com/dotnet/sdk:10.0
  variables: { NUGET_PACKAGES: $CI_PROJECT_DIR/.nuget }
  cache:
    key: { files: [services/inventory/src/Inventory/packages.lock.json] }
    paths: [.nuget/]
  script:
    - cd services/inventory && bash scripts/ci.sh
  artifacts:
    when: always
    reports:
      junit: services/inventory/TestResults/*.xml
    expire_in: 7 days

# --- Image: một lần, theo digest -----------------------------------------
order-image:
  stage: image
  image: docker:29
  services: ['docker:29-dind']
  needs: [{ job: order-test, artifacts: false }, { job: inventory-test, artifacts: false }]
  rules: [{ if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH }]
  script:
    - apk add --no-cache jq
    - echo "$CI_REGISTRY_PASSWORD" | docker login "$CI_REGISTRY" -u "$CI_REGISTRY_USER" --password-stdin
    - docker buildx create --use
    - docker buildx build --push --metadata-file meta.json -t "$CI_REGISTRY_IMAGE/order-service:$CI_COMMIT_SHA" services/order
    - echo "IMAGE=$CI_REGISTRY_IMAGE/order-service@$(jq -r '."containerimage.digest"' meta.json)" > image.env
  artifacts:
    reports: { dotenv: image.env }         # biến IMAGE có sẵn trong các job sau

# --- Deploy ---------------------------------------------------------------
.deploy:
  image: registry.gitlab.com/bookstore/ci-images/deploy:1.4     # aws, kubectl, kustomize, curl
  interruptible: false                     # không bao giờ giết giữa chừng
  timeout: 40 minutes                      # đủ cho migration và rollout
  id_tokens:
    AWS_TOKEN: { aud: https://gitlab.com }
  script:
    - echo "$AWS_TOKEN" > /tmp/token
    - export AWS_WEB_IDENTITY_TOKEN_FILE=/tmp/token AWS_ROLE_ARN="$DEPLOY_ROLE_ARN"
    - aws eks update-kubeconfig --name "$EKS_CLUSTER"
    # migration, rollout, smoke test, tự quay lui: script ở bài 16
    - bash scripts/deploy.sh "$CI_ENVIRONMENT_NAME" "$IMAGE" "$CI_ENVIRONMENT_URL" "$CI_COMMIT_SHA"

deploy-staging:
  extends: .deploy
  stage: staging
  needs: [order-image]
  rules: [{ if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH }]
  resource_group: staging
  environment: { name: staging, url: https://staging.bookstore.example }

deploy-production:
  extends: .deploy
  stage: production
  needs: [order-image, deploy-staging]
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
      when: manual
  allow_failure: false                     # pipeline ở trạng thái "blocked" cho tới khi có người bấm
  resource_group: production
  environment: { name: production, url: https://bookstore.example }
```

- `DEPLOY_ROLE_ARN` và `EKS_CLUSTER` là biến gắn với **từng environment**, giống `vars` trong GitHub environment.
- `when: manual` cho **bất kỳ ai** có quyền chạy job đều bấm được. Giới hạn người bấm bằng *protected environments* (gói trả phí), hoặc bảo vệ nhánh chính.
- `docker:dind` cần runner chạy ở chế độ `privileged`. Trên runner dùng chung của công ty, đó là một quyết định về bảo mật, không phải chi tiết cấu hình.

### Jenkins

```groovy
// Jenkinsfile
pipeline {
    agent none                                              // mỗi stage tự chọn agent

    options {
        timeout(time: 60, unit: 'MINUTES')
        disableConcurrentBuilds(abortPrevious: env.BRANCH_NAME != 'main')
        buildDiscarder(logRotator(numToKeepStr: '30'))
        timestamps()
    }

    environment {
        REGISTRY = 'registry.bookstore.example'
    }

    stages {
        stage('Test') {
            parallel {
                stage('OrderService') {
                    agent { label 'docker' }
                    steps { sh 'cd services/order && bash scripts/ci.sh' }
                    post { always { junit 'services/order/target/*-reports/TEST-*.xml' } }
                }
                stage('InventoryService') {
                    agent { label 'docker' }
                    steps { sh 'cd services/inventory && bash scripts/ci.sh' }
                    post { always { junit 'services/inventory/TestResults/*.xml' } }
                }
            }
        }

        stage('Image') {
            when { branch 'main' }
            agent { label 'docker' }
            steps {
                withCredentials([usernamePassword(credentialsId: 'registry',
                        usernameVariable: 'REG_USER', passwordVariable: 'REG_PASS')]) {
                    sh '''#!/usr/bin/env bash
                        set -euo pipefail
                        echo "$REG_PASS" | docker login "$REGISTRY" -u "$REG_USER" --password-stdin
                        docker buildx build --push --metadata-file meta.json \
                          -t "$REGISTRY/order-service:$GIT_COMMIT" services/order
                        jq -r '."containerimage.digest"' meta.json > digest.txt
                    '''
                }
                script { env.IMAGE = "${env.REGISTRY}/order-service@${readFile('digest.txt').trim()}" }
            }
        }

        stage('Staging') {
            when { branch 'main' }
            agent { label 'deploy-staging' }                // agent chỉ có quyền vào staging
            steps { deploy('staging', 'https://staging.bookstore.example') }
        }

        stage('Phê duyệt') {
            when { branch 'main' }
            steps {                                         // agent none: không chiếm máy trong lúc chờ
                timeout(time: 4, unit: 'HOURS') {
                    input message: 'Deploy production?', submitter: 'bookstore-releasers'
                }
                milestone 1                                 // bản cũ được duyệt SAU bản mới thì bị hủy
            }
        }

        stage('Production') {
            when { branch 'main' }
            agent { label 'deploy-production' }
            steps { deploy('production', 'https://bookstore.example') }
        }
    }

    post {
        failure { echo 'Gửi thông báo cho team' }
    }
}

def deploy(String environment, String url) {
    lock("deploy-${environment}") {                         // plugin Lockable Resources
        withEnv(["TARGET=${environment}", "URL=${url}"]) {
            sh 'bash scripts/deploy.sh "$TARGET" "$IMAGE" "$URL" "$GIT_COMMIT"'
        }
    }
}
```

`milestone` giải quyết gọn một bài toán mà ở [bài 9](09-environments-deployment.md) phải tự viết: hai bản cùng chờ duyệt, bản mới được duyệt trước, thì bản cũ không còn được phép lên nữa.

So ba phiên bản, phần giống nhau là toàn bộ phần **có giá trị**: script, image theo digest, smoke test, quay lui. Phần khác nhau chỉ là cách nối chúng lại.

---

## 📚 Chuyển đổi

### 5. Thứ tự làm

```
1. Kiểm kê      job nào còn chạy? Job nào không ai nhớ? Thường xóa được một phần ba
2. Rút logic    chuyển lệnh từ giao diện/YAML vào scripts/, VẪN chạy trên công cụ cũ
3. Lộ phụ thuộc  chạy script trên một máy sạch: thiếu gì là phụ thuộc ngầm
4. Chạy song song công cụ mới build và test, chưa deploy. So kết quả vài tuần
5. Chuyển deploy từng service một, còn giữ đường cũ để quay lui
6. Tắt          thu hồi credential cũ TRƯỚC, rồi tắt máy. Giữ bản sao lưu
```

Bước 2 là bước quan trọng nhất, và nó **có ích ngay cả khi cuối cùng bạn không chuyển**. Chín ngày cho job đầu tiên của bookstore là chín ngày tìm phụ thuộc ngầm. Làm việc đó trên hệ thống cũ, nơi mọi thứ vẫn đang chạy, thì dễ hơn nhiều.

Những thứ hay bị quên: job chạy theo lịch, biến khai báo toàn cục, chứng chỉ nội bộ trên máy build, thông báo gửi đi đâu, và các hệ thống khác **gọi vào** API của công cụ cũ.

GitHub có công cụ *Actions Importer* chuyển tự động từ Jenkins, GitLab và nhiều hệ khác. Nó cho bản nháp đầu tiên, không phải kết quả. Dịch nguyên xi một pipeline cũ thường tạo ra một pipeline cũ viết bằng cú pháp mới.

---

## 🛒 Áp dụng vào bookstore

| Phần | Quyết định |
|---|---|
| 60 job Jenkins | Kiểm kê: 23 job không chạy trong 12 tháng, 9 job trùng nhau. Còn 28 |
| Phần mềm kho, 28 job | Rút script trong 6 tuần, vẫn trên Jenkins; sau đó chuyển từng service sang GitHub Actions |
| 2 job cần máy in mã vạch và cân trong kho | Ở lại Jenkins, agent đặt tại kho |
| Code của đối tác trên GitLab | Để nguyên. Hợp đồng quy định **artifact** (image có digest, SBOM, chứng thực), không quy định công cụ |

(Số liệu minh họa.)

Hàng cuối là bài học đáng giữ: ranh giới tốt giữa hai tổ chức là **artifact đã được kiểm chứng**, không phải "hãy dùng cùng công cụ với chúng tôi".

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Logic nằm trong cú pháp của công cụ | Chuyển đổi rất đắt | Script trong repo |
| Job Jenkins tạo trên giao diện | Không lịch sử, không review | `Jenkinsfile` |
| Build trên controller của Jenkins | Lộ mọi credential | 0 executor, dùng agent |
| `sh "…$SECRET…"` | Lộ secret, injection | Nháy đơn |
| GitLab thiếu `workflow:rules` | Mỗi commit chạy hai pipeline | Khai báo ở đầu file |
| Biến GitLab chỉ *masked* | Mọi nhánh dùng được | Thêm *protected* và environment |
| Cache Maven ở `~/.m2` trên GitLab | Không được lưu | Đặt trong `$CI_PROJECT_DIR` |
| Job deploy để `interruptible: true` | Bị giết giữa chừng | `false` |
| Chuyển mọi thứ cùng lúc | Hỏng nhiều chỗ, không quay lui được | Từng service, chạy song song |
| Tắt hệ thống cũ mà không thu hồi khóa | Khóa mồ côi vẫn dùng được | Thu hồi trước |

---

## 💼 Câu hỏi phỏng vấn

**1. So sánh GitHub Actions, GitLab CI và Jenkins.**
<details><summary>Đáp án</summary>

GitHub Actions và GitLab CI gắn liền với nơi chứa code, cấu hình bằng YAML, có runner do nhà cung cấp vận hành. GitLab chạy job trong container và tích hợp sẵn registry, báo cáo, môi trường, có thể tự cài toàn bộ. Jenkins là phần mềm tự vận hành, rất linh hoạt nhờ plugin và Groovy, nhưng tốn công bảo trì và bảo mật. Chọn theo nơi chứa code, yêu cầu tự cài đặt và năng lực vận hành.
</details>

**2. Làm sao để pipeline không phụ thuộc vào một công cụ CI?**
<details><summary>Đáp án</summary>

Đặt logic build, test, deploy, smoke test vào script hoặc công cụ build trong repo, chạy được ở máy cá nhân; file CI chỉ lo sự kiện, môi trường, quyền, thứ tự và chuyển kết quả. Dùng định dạng chung như JUnit XML, OCI image, SBOM. Khi đó đổi công cụ chỉ là viết lại phần nối.
</details>

**3. Bạn chuyển 60 job Jenkins sang công cụ mới thế nào?**
<details><summary>Đáp án</summary>

Kiểm kê và bỏ job không dùng; chuyển logic từ job vào script trong repo khi vẫn chạy trên Jenkins; chạy script trên máy sạch để lộ phụ thuộc ngầm; dựng pipeline mới chạy song song để so kết quả; chuyển phần deploy từng service, giữ đường lui; cuối cùng thu hồi credential và tắt. Job có ràng buộc phần cứng có thể ở lại.
</details>

**4. Những rủi ro bảo mật riêng của Jenkins là gì?**
<details><summary>Đáp án</summary>

Controller giữ mọi credential nên không được chạy build trên đó; plugin bên thứ ba chạy trong controller và hay có lỗ hổng; giao diện quản trị mở ra mạng rộng; agent dùng lâu dài giữ trạng thái giữa các job; và chèn secret hoặc dữ liệu người dùng vào lệnh bằng chuỗi nháy kép của Groovy. Giảm bằng cách tách controller, agent dùng một lần, ít plugin và cập nhật đều, phân quyền credential theo thư mục.
</details>

**5. Vì sao GitLab có thể chạy hai pipeline cho cùng một commit?**
<details><summary>Đáp án</summary>

Vì push lên nhánh tạo branch pipeline, và nhánh có merge request mở thì tạo thêm merge request pipeline. Khắc phục bằng `workflow:rules` chỉ cho phép merge request pipeline và pipeline trên nhánh mặc định.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Lấy workflow GitHub Actions của bạn, đánh dấu từng dòng: thuộc về *công cụ CI*, hay thuộc về *dự án*. Có bao nhiêu dòng loại hai chưa nằm trong script?
2. Kiểm tra `.gitlab-ci.yml` ở trên bằng CI Lint của GitLab, bỏ `workflow:rules` và giải thích pipeline nào sẽ được tạo thêm.

**Trung bình**
3. Chạy cùng một dự án trên GitHub Actions và GitLab CI, dùng chung `scripts/ci.sh`. So thời gian của từng chặng.
4. Dựng Jenkins bằng Docker, cấu hình bằng *Configuration as Code*, controller có 0 executor và một agent riêng. Chạy `Jenkinsfile` ở trên tới hết phần test.

**Nâng cao**
5. Viết shared library (Jenkins) hoặc CI/CD component (GitLab) thay cho reusable workflow ở [bài 4](04-github-actions-advanced.md), dùng cho hai service.
6. Chọn một job cũ, không có tài liệu. Viết kế hoạch chuyển đổi theo sáu bước, và liệt kê mọi phụ thuộc ngầm bạn tìm được khi chạy nó trên máy sạch.

---

## 🔗 Tài liệu tham khảo

- GitLab: [CI/CD YAML reference](https://docs.gitlab.com/ci/yaml/) · [Merge request pipelines](https://docs.gitlab.com/ci/pipelines/merge_request_pipelines/) · [Merge trains](https://docs.gitlab.com/ci/pipelines/merge_trains/) · [OIDC với AWS](https://docs.gitlab.com/ci/cloud_services/aws/)
- Jenkins: [Pipeline syntax](https://www.jenkins.io/doc/book/pipeline/syntax/) · [Using credentials, string interpolation](https://www.jenkins.io/doc/book/pipeline/jenkinsfile/#string-interpolation) · [Controller isolation](https://www.jenkins.io/doc/book/security/controller-isolation/)
- GitHub: [Migrating to GitHub Actions](https://docs.github.com/en/actions/tutorials/migrate-to-github-actions)
- Liên quan trong repo: [Spring bài 16: CI/CD, phần GitLab](../02-spring-boot/16-ci-cd.md)
