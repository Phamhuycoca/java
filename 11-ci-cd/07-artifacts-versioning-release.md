# Bài 7: Artifact, phiên bản & phát hành ⭐

> Chuyên đề: CI/CD · [← Bài trước](06-quality-gates.md) · [Roadmap](ROADMAP.md) · [Bài sau →](08-pipeline-security.md)

> **Bối cảnh:** 21h, OrderService lỗi sau khi deploy. Người trực quyết định quay lui về bản trước, `order-service:1.9`. Anh deploy lại tag đó, và lỗi **vẫn còn**: chiều hôm ấy có người build lại và đẩy đè lên chính tag `1.9` để "sửa nhanh một chỗ". Bản cũ thật sự giờ chỉ còn là một image không tên trong registry, mà job dọn dẹp hằng đêm vừa xóa mọi image không tên. Để biết production đang chạy commit nào, cả team phải vào container tìm ngày sửa của file jar. Mất hai tiếng. Quay lui đáng lẽ là việc của hai phút, nếu ba câu hỏi sau có câu trả lời: *đang chạy cái gì, bản trước là cái gì, và nó còn không?*

## 🎯 Mục tiêu

- Hiểu **artifact bất biến**, phân biệt **tag** và **digest**.
- Chọn cách đánh phiên bản: **SemVer** cho thư viện, **commit SHA** cho service.
- Tự động tính phiên bản và sinh **changelog** từ Conventional Commits.
- Phát hành thư viện Maven và NuGet.
- **Quảng bá** cùng một artifact qua các môi trường, và chứng minh đó là cùng một thứ.
- Truy từ production **về đúng commit**; dọn registry mà không xóa nhầm đường lui.

## 🧰 Chuẩn bị

- Conventional Commits ở [bài 2](02-git-pull-request.md), build lặp lại được ở [bài 5](05-build-test.md).
- Registry, tag, digest: [Docker bài 8](../03-docker/08-registry.md).

---

## 📚 Lý thuyết

### 1. Tag là nhãn dán, digest là vân tay

```
order-service:1.9      ──▶ sha256:9f2c…   sáng thứ Ba
order-service:1.9      ──▶ sha256:41ab…   chiều thứ Ba, sau khi bị đẩy đè
order-service@sha256:9f2c…                luôn là đúng một nội dung, mãi mãi
```

| | Tag | Digest |
|---|---|---|
| Là gì | Một con trỏ | Hash của nội dung manifest |
| Đổi được không | **Có** | Không |
| Dùng để | Người đọc, tìm kiếm | **Deploy**, ký, đối chiếu |

Quy tắc: **người nhìn tag, máy dùng digest.** Trong manifest deploy có thể viết cả hai để vừa đọc được vừa chính xác; khi có digest, Docker và Kubernetes bỏ qua phần tag:

```yaml
image: ghcr.io/bookstore/order-service:20261222-9f2c1ab4@sha256:9f2c...
```

Nếu registry hỗ trợ **tag bất biến** (Amazon ECR, Harbor...) thì bật lên cho repo production. `latest` không có ý nghĩa đặc biệt nào: nó chỉ là tag mặc định khi không ghi gì, không phải "bản mới nhất".

### 2. Đánh phiên bản cho ai đọc?

| | Thư viện, API công khai | Service nội bộ |
|---|---|---|
| Người dùng phiên bản | Lập trình viên quyết định **có nâng không** | Người vận hành hỏi **đang chạy cái gì** |
| Thông tin cần | Có phá vỡ gì không? | Commit nào, build lúc nào? |
| Cách đánh | **SemVer** | Ngày + commit SHA |
| Ví dụ | `2.3.1` | `20261222-9f2c1ab4` |

**SemVer** `MAJOR.MINOR.PATCH`: phá vỡ / thêm tính năng / sửa lỗi.
- Bản thử nghiệm: `2.4.0-rc.1` đứng **trước** `2.4.0`.
- `0.x`: chưa cam kết ổn định; mọi thay đổi đều có thể phá vỡ.
- SemVer là **lời hứa**, không phải cơ chế. Công cụ không biết bạn vừa đổi hành vi mà không đổi chữ ký hàm.
- Số đã phát hành thì **không bao giờ dùng lại**, kể cả khi bản đó hỏng. Phát hành `2.3.2`.

Gắn SemVer cho một service deploy mười lần mỗi ngày chỉ tạo ra công việc: không ai "chọn nâng cấp" lên OrderService 3.7.12. Thứ cần phiên bản là **hợp đồng** của nó: `/api/v2`, `sales.order-events.v2`.

### 3. Phiên bản nằm ở đâu?

Nguyên tắc: Git là nguồn duy nhất, và phiên bản được **truyền vào lúc build**, không sửa file rồi commit ngược.

| Cách | Hoạt động | Nhận xét |
|---|---|---|
| Từ Git tag | Tag `v1.4.0` → phiên bản 1.4.0 | Đơn giản, không cần commit. .NET có MinVer, Nerdbank.GitVersioning |
| **release-please** | Giữ một pull request "phát hành" luôn cập nhật changelog và số phiên bản; merge nó là phát hành | Người vẫn quyết định thời điểm, nội dung được review |
| **semantic-release** | Mỗi lần merge, tự tính và phát hành ngay | Hoàn toàn tự động, cần kỷ luật commit |

```xml
<!-- Maven: phiên bản truyền từ ngoài vào -->
<version>${revision}</version>
<properties><revision>0.0.0-local</revision></properties>
```

```bash
./mvnw -B deploy -Drevision=1.4.0                 # thư viện: cần thêm flatten-maven-plugin
dotnet pack -c Release -p:Version=1.4.0
```

Không có `flatten-maven-plugin`, file POM phát hành ra vẫn chứa nguyên chữ `${revision}`, và người dùng thư viện không giải được phụ thuộc.

### 4. Truy vết: từ production về commit

Mỗi artifact phải tự trả lời được "tôi được build từ đâu".

**Nhãn trên image.** `docker/metadata-action` tự thêm các nhãn chuẩn OCI:

```bash
docker buildx imagetools inspect ghcr.io/bookstore/order-service:20261222-9f2c1ab4 \
  --format '{{ json .Image }}' | grep revision
# "org.opencontainers.image.revision": "9f2c1ab4..."
```

**Endpoint trong ứng dụng.** Với Spring Boot, bật goal `build-info` của `spring-boot-maven-plugin` và mở `/actuator/info`. Với .NET:

```csharp
// dotnet publish -p:Version=1.0.0 -p:SourceRevisionId=$GITHUB_SHA
var version = typeof(Program).Assembly
    .GetCustomAttribute<AssemblyInformationalVersionAttribute>()!.InformationalVersion;   // "1.0.0+9f2c1ab4..."

app.MapGet("/version", () => new { version });
```

Trong container, thư mục `.git` thường không có, nên SHA phải truyền vào qua `--build-arg`. Đưa giá trị này vào **log và metric** nữa: khi biểu đồ lỗi tăng, thấy ngay nó bắt đầu ở phiên bản nào.

### 5. Quảng bá, không build lại

```
                    build MỘT lần
main ──▶ sha256:9f2c… ──▶ staging ──▶ test ──▶ production
                              cùng digest, khác cấu hình
```

Quảng bá nghĩa là **ghi digest đó vào cấu hình của môi trường tiếp theo** ([bài 12](12-gitops-promotion.md)). Image không di chuyển, không build lại.

Khi production dùng registry riêng, sao chép nguyên bản (giữ nguyên digest):

```bash
docker buildx imagetools create \
  -t registry.prod.example/order-service:20261222-9f2c1ab4 \
  ghcr.io/bookstore/order-service@sha256:9f2c...
```

`docker pull`, `tag` rồi `push` cũng ra image cùng nội dung, nhưng với image nhiều kiến trúc thì chỉ chép **một** kiến trúc, và digest thay đổi. `imagetools create` và công cụ `crane copy` chép cả bộ.

### 6. Dọn registry

Mỗi lần merge thêm một image thì registry phình nhanh. Nhưng xóa sai là mất đường lui.

| Giữ | Bao lâu |
|---|---|
| Đang chạy ở **bất kỳ** môi trường nào | Luôn luôn |
| Các bản từng lên production | Ít nhất 90 ngày, tối thiểu 10 bản |
| Bản build trên `main` chưa lên production | 30 ngày |
| Bản của pull request | 7 ngày |

> ⚠️ **"Xóa mọi image không có tag" là bẫy.** Với image nhiều kiến trúc, tag trỏ vào một *danh sách*, còn các image thật của `amd64`, `arm64` và phần chứng thực đi kèm đều **không có tag riêng**. Xóa chúng thì tag vẫn còn mà `pull` báo lỗi không tìm thấy manifest. Dùng công cụ hiểu quan hệ này, và chạy thử trước.

Dọn theo danh sách **cho phép xóa** (bản pull request cũ) an toàn hơn dọn theo danh sách *không được xóa*.

### 7. Changelog viết cho ai?

- **Tự sinh** từ commit: đủ cho team kỹ thuật. Chất lượng bằng đúng chất lượng tiêu đề pull request.
- **Viết tay phần đầu**: khi có thay đổi phá vỡ, hãy viết *phải làm gì để nâng cấp*, kèm ví dụ trước và sau.
- Người dùng cuối không đọc `refactor(core): extract mapper`.

---

## 💻 Code

### Bên trong một công cụ tính phiên bản

Dùng release-please hay MinVer cho dự án thật. Viết thử một lần để thấy chúng không có phép màu nào:

```python
#!/usr/bin/env python3
# scripts/next_version.py: in phiên bản kế tiếp từ Conventional Commits kể từ tag gần nhất
import re, subprocess, sys

def git(*args):
    return subprocess.run(["git", *args], capture_output=True, text=True, encoding="utf-8")

prefix = sys.argv[1] if len(sys.argv) > 1 else "v"          # "v", hoặc "kafka-starter/v" trong monorepo
paths = sys.argv[2:]                                         # chỉ tính commit chạm vào các thư mục này

last = git("describe", "--tags", "--abbrev=0", "--match", f"{prefix}[0-9]*").stdout.strip()
major, minor, patch = map(int, last.removeprefix(prefix).split(".")) if last else (0, 0, 0)

log = git("log", "--format=%B%x00", f"{last}..HEAD" if last else "HEAD", "--", *paths).stdout
commits = [c.strip() for c in log.split("\0") if c.strip()]

HEADER = re.compile(r"^(\w+)(?:\([^)]*\))?(!)?: ")
level = 0                                                    # 0 không phát hành, 1 patch, 2 minor, 3 major
for c in commits:
    m = HEADER.match(c)
    if not m:
        continue
    if m[2] or re.search(r"^BREAKING CHANGE: ", c, re.M):
        level = 3
        break
    level = max(level, {"feat": 2, "fix": 1, "perf": 1}.get(m[1], 0))

if level == 0:
    sys.exit("Không có thay đổi cần phát hành")
if level == 3 and major == 0:
    level = 2                                                # 0.x: thay đổi phá vỡ chỉ tăng minor

print({3: f"{major + 1}.0.0", 2: f"{major}.{minor + 1}.0", 1: f"{major}.{minor}.{patch + 1}"}[level])
```

`git describe` cần tag và lịch sử, nên `actions/checkout` phải có `fetch-depth: 0`.

### Phát hành thư viện khi có tag

Bookstore có hai thư viện dùng chung: `bookstore-kafka-spring-boot-starter` ([Kafka bài 10](../10-kafka/10-spring-kafka.md)) và `Bookstore.Kafka` ([Kafka bài 11](../10-kafka/11-dotnet-confluent-kafka.md)).

```yaml
# .github/workflows/release-libs.yml
name: release-libs
on:
  push:
    tags: ['kafka-starter/v*', 'bookstore-kafka-net/v*']

permissions:
  contents: read

defaults:
  run:
    shell: bash

jobs:
  java:
    if: startsWith(github.ref_name, 'kafka-starter/v')
    runs-on: ubuntu-24.04
    timeout-minutes: 15
    permissions: { contents: read, packages: write }
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-java@v6
        with:
          distribution: temurin
          java-version: '21'
          server-id: github                          # khớp <distributionManagement> trong pom.xml
      - working-directory: libs/kafka-starter
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
        run: |
          version="${GITHUB_REF_NAME#kafka-starter/v}"
          [[ "$version" =~ ^[0-9]+\.[0-9]+\.[0-9]+(-[0-9A-Za-z.-]+)?$ ]] || { echo "::error::Tag sai: $version"; exit 1; }
          ./mvnw -B -ntp deploy -Drevision="$version"

  dotnet:
    if: startsWith(github.ref_name, 'bookstore-kafka-net/v')
    runs-on: ubuntu-24.04
    timeout-minutes: 15
    permissions: { contents: read, packages: write }
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-dotnet@v6
        with: { global-json-file: libs/bookstore-kafka-net/global.json }
      - working-directory: libs/bookstore-kafka-net
        env:
          TOKEN: ${{ secrets.GITHUB_TOKEN }}
          FEED: https://nuget.pkg.github.com/${{ github.repository_owner }}/index.json
        run: |
          version="${GITHUB_REF_NAME#bookstore-kafka-net/v}"
          dotnet test -c Release
          dotnet pack -c Release -p:Version="$version" -p:SourceRevisionId="$GITHUB_SHA" -o out
          dotnet nuget push 'out/*.nupkg' --source "$FEED" --api-key "$TOKEN"
```

- **Không dùng `--skip-duplicate`** ở đây. Đẩy lại phiên bản đã có mà báo lỗi là điều bạn muốn biết.
- Workflow phát hành **không dùng cache** ([bài 4](04-github-actions-advanced.md), mục 2).
- Bảo vệ tag bằng ruleset loại `tag`, để không ai tạo hay dời tag phát hành ngoài quy trình.
- Phát hành ra NuGet.org hay Maven Central thì ưu tiên xác thực bằng OIDC nếu nơi đó hỗ trợ (NuGet.org gọi là *Trusted Publishing*), thay vì khóa API lưu lâu dài ([bài 8](08-pipeline-security.md)).

### release-please

```yaml
name: release-please
on:
  push:
    branches: [main]
permissions:
  contents: read
jobs:
  release-please:
    runs-on: ubuntu-24.04
    timeout-minutes: 5
    steps:
      - id: app
        uses: actions/create-github-app-token@v3
        with:
          client-id: ${{ vars.RELEASE_APP_CLIENT_ID }}
          private-key: ${{ secrets.RELEASE_APP_KEY }}
      - uses: googleapis/release-please-action@v4
        with:
          token: ${{ steps.app.outputs.token }}
          # cấu hình từng package nằm trong release-please-config.json và .release-please-manifest.json
```

Vì sao dùng token của GitHub App? Pull request và tag do `GITHUB_TOKEN` tạo ra **không kích hoạt workflow** ([bài 3](03-github-actions-core.md), mục 7). Dùng nó thì check bắt buộc `ci-ok` không bao giờ chạy trên pull request phát hành, và tag không khởi động `release-libs`.

### Service: ghi lại mỗi bản phát hành

Build image như reusable workflow ở [bài 4](04-github-actions-advanced.md), rồi lưu một bản ghi nhỏ mà máy đọc được:

```yaml
      - name: Ghi lại bản phát hành
        env:
          IMAGE: ${{ needs.image.outputs.ref }}      # ghcr.io/...@sha256:...
        run: |
          jq -n --arg service order-service --arg image "$IMAGE" --arg commit "$GITHUB_SHA" \
                --arg run "$GITHUB_SERVER_URL/$GITHUB_REPOSITORY/actions/runs/$GITHUB_RUN_ID" \
                --arg at "$(date -u +%FT%TZ)" \
                '{$service, $image, $commit, $run, $at}' | tee release.json
```

Đẩy `release.json` vào repo cấu hình là đủ để trả lời cả ba câu hỏi ở đầu bài, và là nền của việc quảng bá ở [bài 12](12-gitops-promotion.md).

### Đối chiếu cái đang chạy

```bash
# Kubernetes: digest THẬT của container đang chạy, không phải tag trong manifest
kubectl -n production get pods -l app=order-service \
  -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.status.containerStatuses[0].imageID}{"\n"}{end}'
```

Hai pod in ra hai digest khác nhau trong khi cùng một tag: tag đã bị đẩy đè, và pod khởi động lại sau đó lấy nội dung mới. Đó là loại lỗi có thể làm bạn mất một buổi tối nếu chỉ nhìn tag.

---

## 🛒 Áp dụng vào bookstore

| Câu hỏi lúc 21h | Trước | Sau |
|---|---|---|
| Đang chạy cái gì? | Xem ngày của file jar | `/version`, nhãn image, dashboard |
| Bản trước là gì? | "Hình như 1.9" | Lịch sử Git của repo cấu hình |
| Nó còn không? | Đã bị xóa | Giữ 90 ngày, tối thiểu 10 bản |
| Quay lui | 2 giờ | Revert một commit cấu hình, vài phút |

**Quy ước:**
1. Service: tag `YYYYMMDD-<sha8>`, deploy bằng digest. Không ai đẩy image từ máy cá nhân; quyền ghi registry chỉ cấp cho pipeline.
2. Thư viện: SemVer, phát hành qua pull request của release-please.
3. Thay đổi phá vỡ trong thư viện dùng chung phải kèm hướng dẫn nâng cấp, và bản cũ được vá lỗi bảo mật thêm 3 tháng.
4. Dọn registry chạy hằng tuần, chỉ xóa image có tag bắt đầu bằng `pr-`.
5. **Diễn tập quay lui mỗi tháng** trên staging. Đường lui chưa ai đi thử thì chưa chắc còn đi được.

Lưu ý một giới hạn: quay lui image chỉ an toàn khi database vẫn hiểu code cũ. Đó là chủ đề của [bài 10](10-database-migrations.md).

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Đẩy đè lên tag đã phát hành | Quay lui không về đúng bản cũ | Tag bất biến, deploy bằng digest |
| Deploy bằng `latest` | Không biết đang chạy gì, mỗi pod một bản | Digest |
| Build lại cho production | Chạy thứ chưa được test | Quảng bá digest |
| Xóa mọi image không tag | Hỏng image nhiều kiến trúc | Công cụ hiểu manifest, chạy thử trước |
| Commit số phiên bản ngược vào `main` | Vòng lặp, xung đột, CI không chạy | Truyền phiên bản lúc build |
| Dùng lại số phiên bản đã phát hành | Mỗi người nhận một nội dung khác nhau | Tăng số mới |
| Dùng SemVer cho service nội bộ rồi tranh luận mỗi lần | Tốn thời gian | Ngày + SHA |
| Tag phát hành tạo bằng `GITHUB_TOKEN` | Workflow không chạy | Token của GitHub App |
| Checkout nông | Không tìm thấy tag, phiên bản sai | `fetch-depth: 0` |

---

## 💼 Câu hỏi phỏng vấn

**1. Tag và digest của image khác nhau thế nào? Deploy bằng cái nào?**
<details><summary>Đáp án</summary>

Tag là con trỏ có thể trỏ sang nội dung khác bất cứ lúc nào; digest là hash của nội dung nên không thay đổi. Deploy bằng digest để mọi node chạy đúng một thứ, quay lui về đúng bản cũ và ký, đối chiếu được. Tag dùng để con người đọc và tìm kiếm.
</details>

**2. Bạn đánh phiên bản cho thư viện và cho service ra sao?**
<details><summary>Đáp án</summary>

Thư viện dùng SemVer vì người dùng cần biết nâng cấp có phá vỡ gì không. Service nội bộ deploy liên tục thì dùng ngày và commit SHA để truy vết, còn hợp đồng bên ngoài của nó (API, schema event) được đánh phiên bản riêng. Phiên bản được tính tự động từ Git và truyền vào lúc build.
</details>

**3. Quảng bá artifact giữa các môi trường nghĩa là gì?**
<details><summary>Đáp án</summary>

Đưa đúng artifact đã test ở môi trường trước, nhận diện bằng digest, sang môi trường sau bằng cách cập nhật cấu hình tham chiếu tới nó. Không build lại, vì bản build lại có thể khác do thư viện, base image hay công cụ thay đổi. Khác biệt giữa các môi trường chỉ nằm ở cấu hình.
</details>

**4. Làm sao biết production đang chạy commit nào?**
<details><summary>Đáp án</summary>

Gắn SHA vào image bằng nhãn OCI `org.opencontainers.image.revision`, nhúng vào ứng dụng và mở qua endpoint thông tin, đưa vào log và metric. Trên Kubernetes đọc `imageID` của pod để có digest thật, rồi tra ngược về lần build. Với GitOps, lịch sử của repo cấu hình cho biết thêm ai đổi và khi nào.
</details>

**5. Dọn registry cần lưu ý gì?**
<details><summary>Đáp án</summary>

Không xóa image đang chạy ở bất kỳ môi trường nào và các bản production gần đây để còn đường quay lui. Cẩn thận với image nhiều kiến trúc và chứng thực đi kèm: các manifest con không có tag nhưng vẫn được tham chiếu. Nên xóa theo danh sách rõ ràng như image của pull request đã đóng, và chạy thử trước.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Đẩy hai image nội dung khác nhau lên cùng một tag; pull theo tag và theo digest của bản đầu; giải thích kết quả.
2. Thêm endpoint `/version` cho một service, trả về commit SHA được truyền vào lúc build trong Docker.

**Trung bình**
3. Chạy `next_version.py` trên một repo thử nghiệm với các trường hợp: chỉ `docs`, có `fix`, có `feat`, có `!`. Thêm tham số đường dẫn cho monorepo và kiểm tra lại.
4. Cấu hình release-please cho hai thư viện trong cùng một repo; merge pull request phát hành và theo dõi tag, changelog, gói được đẩy lên.

**Nâng cao**
5. Build image cho `amd64` và `arm64`, liệt kê các manifest con không có tag. Xóa một manifest con trong registry thử nghiệm và quan sát lỗi khi pull theo từng kiến trúc.
6. Diễn tập: deploy một bản lỗi lên staging, bấm giờ từ lúc phát hiện tới lúc bản cũ phục vụ lại. Ghi từng bước mất bao lâu và rút ngắn bước dài nhất.

---

## 🔗 Tài liệu tham khảo

- [Semantic Versioning 2.0.0](https://semver.org/) · [Keep a Changelog](https://keepachangelog.com/) · [OCI image annotations](https://github.com/opencontainers/image-spec/blob/main/annotations.md)
- [release-please](https://github.com/googleapis/release-please) · [semantic-release](https://semantic-release.gitbook.io/) · [MinVer](https://github.com/adamralph/minver) · [Maven CI-friendly versions](https://maven.apache.org/guides/mini/guide-maven-ci-friendly.html)
- [NuGet Trusted Publishing](https://learn.microsoft.com/nuget/nuget-org/trusted-publishing) · [docker buildx imagetools](https://docs.docker.com/reference/cli/docker/buildx/imagetools/)
- Liên quan trong repo: [Docker bài 8: Registry](../03-docker/08-registry.md) · [Docker bài 13: Multi-arch](../03-docker/13-buildx-multiplatform-ci.md)
