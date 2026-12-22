# Bài 4: GitHub Actions nâng cao

> Chuyên đề: CI/CD · [← Bài trước](03-github-actions-core.md) · [Roadmap](ROADMAP.md) · [Bài sau →](05-build-test.md)

> **Bối cảnh:** Bookstore giờ có mười service và mười file workflow gần giống hệt nhau, sinh ra bằng copy–paste. Nâng Java 17 lên 21 cần mười pull request; hai service bị quên và chạy bản cũ thêm bốn tháng. Để tiết kiệm phút chạy, ai đó thêm `cancel-in-progress: true` vào **mọi** workflow, gồm cả deploy. Hai người merge cách nhau 40 giây: lần deploy thứ nhất bị giết giữa chừng, đúng lúc migration đang chạy. Còn trên runner tự vận hành, một test xanh suốt nhiều tuần nhờ file sót lại từ lần chạy trước, rồi đỏ ngay khi thay máy. Bài này nói về các công cụ để dùng chung, tăng tốc và mở rộng pipeline, và về chỗ mỗi công cụ quay lại cắn bạn.

## 🎯 Mục tiêu

- Dùng **matrix** để chạy cùng một job với nhiều cấu hình, kể cả matrix sinh động.
- Hiểu **cache**: khóa, `restore-keys`, phạm vi nhánh, và khi nào cache có hại.
- Chạy PostgreSQL, Redis bằng **service container**.
- Đặt **`concurrency`** đúng cho CI và cho deploy (hai cách ngược nhau).
- Tách phần dùng chung bằng **composite action** và **reusable workflow**; biết chọn cái nào.
- Biết khi nào cần **runner tự vận hành** và rủi ro đi kèm.

## 🧰 Chuẩn bị

- Mô hình job, step, context, `permissions` ở [bài 3](03-github-actions-core.md).

---

## 📚 Lý thuyết

### 1. Matrix

```yaml
jobs:
  test:
    strategy:
      fail-fast: false                    # mặc định true: một nhánh đỏ là HỦY các nhánh còn lại
      max-parallel: 4
      matrix:
        os: [ubuntu-24.04, windows-2025]
        java: ['21', '25']
        exclude:
          - { os: windows-2025, java: '25' }
        include:
          - { os: ubuntu-24.04, java: '21', coverage: true }   # thêm thuộc tính cho tổ hợp đã có
    runs-on: ${{ matrix.os }}
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-java@v6
        with: { distribution: temurin, java-version: '${{ matrix.java }}' }
      - run: ./mvnw -B -ntp verify ${{ matrix.coverage && '-Pcoverage' || '' }}
        shell: bash
```

- **`fail-fast: false`** khi bạn cần biết *những cấu hình nào* hỏng. Để `true` khi chỉ cần biết *có hỏng hay không*.
- Số job là **tích** các chiều: 3 hệ điều hành × 3 phiên bản × 2 database = 18 lần tốn phút chạy. Service chỉ chạy trên Linux với một phiên bản JDK thì **không cần** matrix. Matrix hợp với thư viện dùng chung.
- Output của job matrix bị ghi đè lẫn nhau: các nhánh cùng viết một tên, chỉ còn giá trị của nhánh xong sau cùng. Muốn gom kết quả thì mỗi nhánh tải lên một **artifact tên riêng**.

**Matrix động**: một job tính danh sách, job sau dùng nó.

```yaml
jobs:
  list:
    runs-on: ubuntu-latest
    outputs:
      services: ${{ steps.s.outputs.services }}
    steps:
      - uses: actions/checkout@v7
      - id: s
        shell: bash
        run: |
          # thư mục con của services/ có Dockerfile → mảng JSON trên MỘT dòng
          json=$(find services -mindepth 2 -maxdepth 2 -name Dockerfile -printf '%h\n' \
                 | xargs -r -n1 basename | sort | jq -Rnc '[inputs]')
          echo "services=$json" >> "$GITHUB_OUTPUT"
  build:
    needs: list
    if: needs.list.outputs.services != '[]'       # matrix rỗng là lỗi
    strategy:
      matrix:
        service: ${{ fromJSON(needs.list.outputs.services) }}
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: docker build "services/${{ matrix.service }}"
```

[Bài 14](14-monorepo-performance.md) dùng kỹ thuật này để chỉ build service có thay đổi.

### 2. Cache

Cách dễ nhất là dùng cache có sẵn của action `setup-*`:

| Nền tảng | Cấu hình | Khóa tính từ |
|---|---|---|
| Maven | `setup-java` với `cache: maven` | Các file `pom.xml` |
| Gradle | `gradle/actions/setup-gradle` | Do action quản lý, gồm cả build cache |
| NuGet | `setup-dotnet` với `cache: true` | `packages.lock.json` (**bắt buộc có**) |

```yaml
- uses: actions/setup-dotnet@v6
  with:
    global-json-file: services/inventory/global.json
    cache: true
    cache-dependency-path: services/inventory/**/packages.lock.json
```

Khi tự viết bằng `actions/cache`:

```yaml
- uses: actions/cache@v6
  with:
    path: ~/.nuget/packages
    key: nuget-${{ runner.os }}-${{ hashFiles('**/packages.lock.json') }}
    restore-keys: |
      nuget-${{ runner.os }}-
```

```
tìm đúng key         → có: dùng, cuối job KHÔNG lưu lại
không có             → tìm theo restore-keys (tiền tố, bản mới nhất) → có: dùng tạm, cuối job lưu với key mới
không có gì          → chạy từ đầu, cuối job lưu
```

Những điều cần nhớ:
- **Cache không sửa được.** Key đã tồn tại thì nội dung giữ nguyên. Đó là lý do key phải chứa hash của lock file. Muốn làm lại từ đầu, thêm tiền tố phiên bản: `nuget-v2-...`.
- **Phạm vi theo nhánh.** Một pull request đọc được cache của chính nó và của nhánh đích, không đọc được cache của pull request khác. Vì vậy phải chạy CI **trên `main`** thì các nhánh mới có cache để dùng.
- Dung lượng mỗi repo có hạn, và cache lâu không dùng bị xóa. Cache quá nhiều thì chúng đẩy nhau ra và tỉ lệ trúng giảm.
- **Đo trước.** Cache 1 GB mất 40 giây để tải và giải nén; nếu tải thư viện từ đầu mất 30 giây thì cache làm bạn *chậm đi*.
- Đừng cache thư mục build (`target/`, `bin/`, `obj/`) một cách tùy tiện: build tăng dần từ dữ liệu cũ tạo ra lỗi rất khó hiểu.
- Đừng để secret trong thư mục được cache, và đừng dùng cache cho workflow **phát hành**: ai ghi được vào cache là ảnh hưởng được tới bản build ([bài 8](08-pipeline-security.md)).

### 3. Service container

```yaml
jobs:
  integration:
    runs-on: ubuntu-latest
    timeout-minutes: 15
    services:
      postgres:
        image: postgres:17
        env:
          POSTGRES_DB: orders_test
          POSTGRES_PASSWORD: test
        ports: ['5432:5432']
        options: >-
          --health-cmd "pg_isready -U postgres"
          --health-interval 5s
          --health-timeout 3s
          --health-retries 10
    env:
      # Java
      SPRING_DATASOURCE_URL: jdbc:postgresql://localhost:5432/orders_test
      SPRING_DATASOURCE_USERNAME: postgres
      SPRING_DATASOURCE_PASSWORD: test
      # .NET
      ConnectionStrings__Orders: Host=localhost;Database=orders_test;Username=postgres;Password=test
    steps:
      - uses: actions/checkout@v7
      - run: ./mvnw -B -ntp verify
```

- **Thiếu health check là nguồn test chập chờn**: runner chỉ chờ container *khởi động*, không chờ PostgreSQL *sẵn sàng*, trừ khi có `--health-cmd`.
- Job chạy thẳng trên máy ảo thì gọi `localhost` và phải mở `ports`. Job chạy trong `container:` thì gọi bằng tên service (`postgres`).
- Service container chỉ có trên runner Linux.

**So với Testcontainers:** Testcontainers đặt việc dựng database trong code test, nên chạy ở máy và trên CI y như nhau. Bookstore dùng Testcontainers làm mặc định ([bài 5](05-build-test.md)), service container cho những job không phải test Java/.NET, ví dụ kiểm tra migration bằng `psql`.

### 4. `concurrency`: hai ý định ngược nhau

| | CI của pull request | Deploy |
|---|---|---|
| Có commit mới | Lần chạy cũ vô ích: **hủy** | Lần đang chạy phải **chạy xong** |
| `cancel-in-progress` | `true` | **`false`** |
| `group` theo | Số pull request / nhánh | **Môi trường** |

```yaml
# ci.yml
concurrency:
  # pull request: một nhóm cho mỗi PR. main: mỗi lần chạy một nhóm riêng, không hủy của nhau
  group: ci-${{ github.event.pull_request.number || github.run_id }}
  cancel-in-progress: true
```

```yaml
# deploy.yml
concurrency:
  group: deploy-production                 # mỗi lúc chỉ một lần deploy cho mỗi môi trường
  cancel-in-progress: false
```

Vì sao tách `main` ra: nếu dùng `github.ref` làm nhóm kèm `cancel-in-progress`, hai lần merge sát nhau sẽ hủy CI của commit đầu. Khi `main` đỏ bạn không còn biết commit nào gây ra.

**Hành vi hàng đợi:** mặc định mỗi nhóm có một lần đang chạy và **một** lần chờ. Lần thứ ba đến thì lần đang chờ bị hủy. Với deploy, điều này thường ổn, vì bản mới nhất đã chứa mọi thay đổi trước nó. Nhưng đừng dùng nhóm này cho việc mà **mỗi lần chạy đều phải xảy ra**, như gửi báo cáo.

`cancel-in-progress` gửi tín hiệu rồi giết tiến trình. Không migration, `terraform apply` hay `helm upgrade` nào nên nằm trong tầm với của nó.

### 5. Composite action và reusable workflow

| | Composite action | Reusable workflow |
|---|---|---|
| Đóng gói | Nhiều **step** | Nhiều **job** |
| Gọi ở | `steps[].uses` | `jobs.<id>.uses` |
| Runner, `permissions`, `services` | Của job đang gọi | Tự khai báo |
| `secrets` | Không truy cập được; phải truyền qua `inputs` | Có khai báo riêng |
| Trong log | Gộp trong một step | Mỗi job, step hiện riêng |
| Dùng cho | "Cài JDK + cache + cấu hình Maven" | "Toàn bộ pipeline của một service Java" |

Thứ tự nên thử: **script → composite action → reusable workflow**. Phần lớn sự trùng lặp là vài dòng lệnh, và một script giải quyết được mà không gắn với GitHub.

Đừng trừu tượng hóa sớm. Hai workflow giống nhau thì cứ để; tới cái thứ ba hoặc thứ tư, phần chung thật sự mới lộ ra.

### 6. Runner

| Loại | Ưu | Nhược |
|---|---|---|
| Runner của GitHub | Mỗi job một máy sạch, không phải bảo trì | Không vào được mạng nội bộ; cấu hình cố định |
| Runner lớn hơn / ARM của GitHub | Nhanh hơn | Tính phí khác, tùy gói |
| **Tự vận hành** | Truy cập mạng nội bộ, phần cứng riêng | Bạn lo bảo mật, cập nhật, dọn dẹp |

`ubuntu-latest` là một nhãn **di chuyển**: một ngày nó trỏ sang bản Ubuntu mới, và công cụ cài sẵn đổi theo. Ghim `ubuntu-24.04` cho workflow phát hành, rồi chủ động nâng.

**Runner tự vận hành: ba quy tắc**
1. **Không dùng cho repo công khai.** Ai cũng mở được pull request, và code trong đó chạy trên máy trong mạng của bạn.
2. **Dùng một lần rồi bỏ** (`--ephemeral`). Runner giữ trạng thái giữa các lần chạy tạo ra test xanh giả (sự cố trong Bối cảnh), và để job này đọc được dữ liệu của job trước.
3. **Tách runner theo mức tin cậy.** Runner có quyền deploy production không được chạy CI của pull request. Dùng runner group và label.

Trên Kubernetes, **Actions Runner Controller (ARC)** tự tạo pod runner cho mỗi job rồi xóa. Build image trong pod đó cần giải pháp riêng: Docker-in-Docker với quyền privileged, hoặc BuildKit chạy từ xa.

---

## 💻 Mười service, một pipeline

### Composite action: chuẩn bị môi trường

```yaml
# .github/actions/setup-service/action.yml
name: Setup service toolchain
description: Cài JDK hoặc .NET SDK kèm cache cho một service
inputs:
  stack:
    description: java | dotnet
    required: true
  path:
    description: Thư mục của service
    required: true
runs:
  using: composite
  steps:
    - if: inputs.stack == 'java'
      uses: actions/setup-java@v6
      with:
        distribution: temurin
        java-version: '21'                 # MỘT chỗ để nâng phiên bản
        cache: maven
        cache-dependency-path: ${{ inputs.path }}/pom.xml

    - if: inputs.stack == 'dotnet'
      uses: actions/setup-dotnet@v6
      with:
        global-json-file: ${{ inputs.path }}/global.json
        cache: true
        cache-dependency-path: ${{ inputs.path }}/**/packages.lock.json

    - shell: bash                          # composite: mọi `run` BẮT BUỘC ghi shell
      env:
        STACK: ${{ inputs.stack }}
      run: |
        case "$STACK" in java|dotnet) ;; *) echo "::error::stack không hợp lệ: $STACK"; exit 1 ;; esac
```

`uses: ./.github/actions/...` đọc file từ thư mục làm việc, nên phải `checkout` **trước**.

### Reusable workflow: CI của một service

```yaml
# .github/workflows/service-ci.yml
name: service-ci
on:
  workflow_call:
    inputs:
      name:  { type: string, required: true }        # order-service
      path:  { type: string, required: true }        # services/order
      stack: { type: string, required: true }        # java | dotnet
      publish: { type: boolean, default: false }
    outputs:
      image:
        description: Image kèm digest, rỗng nếu không publish
        value: ${{ jobs.image.outputs.ref }}

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-24.04
    timeout-minutes: 15
    defaults:
      run:
        shell: bash
        working-directory: ${{ inputs.path }}
    steps:
      - uses: actions/checkout@v7
      - uses: ./.github/actions/setup-service
        with: { stack: '${{ inputs.stack }}', path: '${{ inputs.path }}' }
      - run: bash scripts/ci.sh                      # mỗi service tự biết cách kiểm tra mình
      - if: ${{ !cancelled() }}
        uses: actions/upload-artifact@v7
        with:
          name: ${{ inputs.name }}-test-reports      # tên riêng, tránh đụng nhau giữa các service
          path: |
            ${{ inputs.path }}/target/*-reports/
            ${{ inputs.path }}/**/TestResults/
          if-no-files-found: warn
          retention-days: 7

  image:
    if: inputs.publish
    needs: test
    runs-on: ubuntu-24.04
    timeout-minutes: 20
    permissions:
      contents: read
      packages: write
    outputs:
      ref: ${{ steps.ref.outputs.ref }}
    steps:
      - uses: actions/checkout@v7
      - uses: docker/setup-buildx-action@v4
      - uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - id: meta
        uses: docker/metadata-action@v6
        with:
          images: ghcr.io/${{ github.repository_owner }}/${{ inputs.name }}   # action tự đổi sang chữ thường
          tags: type=sha,format=long
      - id: build
        uses: docker/build-push-action@v7
        with:
          context: ${{ inputs.path }}
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
      - id: ref
        shell: bash
        env:
          OWNER: ${{ github.repository_owner }}
          NAME: ${{ inputs.name }}
          DIGEST: ${{ steps.build.outputs.digest }}
        run: |
          echo "ref=ghcr.io/${OWNER,,}/$NAME@$DIGEST" >> "$GITHUB_OUTPUT"
```

### Bên gọi

```yaml
# .github/workflows/ci.yml
name: ci
on:
  pull_request:
  push:
    branches: [main]

concurrency:
  group: ci-${{ github.event.pull_request.number || github.run_id }}
  cancel-in-progress: true

permissions:
  contents: read

jobs:
  service:
    strategy:
      fail-fast: false
      matrix:
        include:
          - { name: order-service,     path: services/order,     stack: java }
          - { name: inventory-service, path: services/inventory, stack: dotnet }
          - { name: payment-service,   path: services/payment,   stack: dotnet }
          - { name: shipping-service,  path: services/shipping,  stack: java }
    permissions:                                     # trần quyền: workflow được gọi chỉ có thể BỚT đi
      contents: read
      packages: write
    uses: ./.github/workflows/service-ci.yml
    with:
      name: ${{ matrix.name }}
      path: ${{ matrix.path }}
      stack: ${{ matrix.stack }}
      publish: ${{ github.event_name == 'push' }}

  ci-ok:
    if: always()
    needs: service
    runs-on: ubuntu-24.04
    timeout-minutes: 5
    steps:
      - env:
          RESULT: ${{ needs.service.result }}
        run: test "$RESULT" = success
```

Vài chi tiết hay vấp:
- Job gọi reusable workflow **không có** `runs-on`, `steps` hay `timeout-minutes`: những thứ đó thuộc về workflow được gọi.
- Workflow được gọi không thể có nhiều quyền hơn bên gọi. Thiếu `packages: write` ở bên gọi thì workflow báo lỗi, dù bên trong có khai báo.
- `env` ở đầu workflow gọi **không** truyền sang. Dùng `inputs`.
- Tên check thành `service (order-service, ...) / test`. Đây là lý do nữa để chỉ bắt buộc `ci-ok` ([bài 2](02-git-pull-request.md)).
- Output `image` dùng chung trong matrix sẽ ghi đè nhau (mục 1). Khi cần digest của từng service cho bước deploy, mỗi service ghi ra một artifact riêng.
- Dùng chung giữa nhiều repo: đặt trong repo nền tảng và gọi `bookstore/platform/.github/workflows/service-ci.yml@<sha>`. Khi đó `./.github/actions/...` bên trong vẫn trỏ vào **repo của bên gọi**, nên phải tham chiếu action bằng đường dẫn đầy đủ.

Nâng Java giờ là **một dòng** trong một file, và lần chạy của chính pull request đó cho biết service nào hỏng.

---

## 🛒 Áp dụng vào bookstore

| Trước | Sau |
|---|---|
| 10 file × ~120 dòng | 1 reusable workflow + 1 composite action + 1 file gọi |
| Nâng JDK: 10 pull request, sót 2 | 1 pull request |
| `cancel-in-progress: true` khắp nơi | CI hủy lần cũ; deploy xếp hàng theo môi trường |
| Runner tự vận hành giữ trạng thái | CI chạy trên runner của GitHub; chỉ job deploy vào mạng nội bộ dùng runner ephemeral qua ARC |

**Sau vụ migration bị giết**, team thêm hai lớp nữa ngoài `concurrency`: migration chạy trong transaction khi có thể, và job deploy tự kiểm tra trạng thái migration trước khi bắt đầu ([bài 10](10-database-migrations.md)). Một dòng cấu hình trong YAML không nên là thứ duy nhất đứng giữa bạn và một database dở dang.

**Cái giá của việc dùng chung:** một lỗi trong `service-ci.yml` làm hỏng cả mười service. Vì vậy thay đổi trong đó phải qua đúng CI mà nó định nghĩa (tham chiếu `./` bảo đảm điều này), và khi tách sang repo riêng thì bên gọi phải ghim phiên bản.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| `cancel-in-progress` cho deploy | Bị giết giữa chừng | `false`, nhóm theo môi trường |
| Hủy cả các lần chạy trên `main` | Mất dấu commit gây lỗi | Nhóm riêng cho mỗi lần chạy trên `main` |
| Key cache không có hash | Dùng mãi thư viện cũ | `hashFiles` của lock file |
| Chỉ chạy CI ở pull request | Các nhánh mới không có cache | Chạy cả khi `push` vào `main` |
| Service container thiếu health check | Test chập chờn | `--health-cmd` |
| Matrix mọi tổ hợp cho một service | Tốn phút chạy vô ích | Chỉ test cấu hình thật sự dùng |
| Đọc output từ job matrix | Lấy nhầm giá trị của nhánh khác | Artifact tên riêng |
| Runner tự vận hành cho repo công khai | Người lạ chạy code trong mạng của bạn | Runner của GitHub |
| Runner giữ trạng thái | Xanh giả, rò dữ liệu giữa các job | Ephemeral |
| Trừu tượng hóa từ workflow thứ hai | Reusable workflow với 20 input khó hiểu | Chờ phần chung lộ ra, ưu tiên script |

---

## 💼 Câu hỏi phỏng vấn

**1. Composite action và reusable workflow khác nhau thế nào? Khi nào dùng cái nào?**
<details><summary>Đáp án</summary>

Composite action gói nhiều step, chạy trong job của bên gọi, dùng chung runner và quyền của job đó. Reusable workflow gói một hoặc nhiều job, tự khai báo runner, quyền, service, secret. Dùng composite action cho phần chuẩn bị lặp lại; dùng reusable workflow khi muốn chuẩn hóa cả pipeline của nhiều service. Nếu chỉ là vài lệnh thì một script là đủ.
</details>

**2. Bạn cấu hình `concurrency` cho CI và deploy ra sao?**
<details><summary>Đáp án</summary>

CI của pull request nhóm theo số pull request và hủy lần chạy cũ vì kết quả của nó không còn giá trị. Trên main, không hủy để biết commit nào gây lỗi. Deploy nhóm theo môi trường và không hủy lần đang chạy, vì dừng giữa chừng có thể để hệ thống hoặc database ở trạng thái dở dang; các lần sau xếp hàng.
</details>

**3. Cache hoạt động thế nào? Khi nào nó gây hại?**
<details><summary>Đáp án</summary>

Lưu thư mục theo key, thường chứa hash của lock file; không trúng đúng key thì tìm theo tiền tố trong restore-keys. Nội dung của một key không thay đổi được. Cache có phạm vi theo nhánh. Nó gây hại khi tải và giải nén lâu hơn việc làm lại, khi key không phản ánh đủ đầu vào nên dùng dữ liệu cũ, khi cache thư mục build, hoặc khi được dùng trong workflow phát hành mà người khác ghi vào được.
</details>

**4. Vì sao runner tự vận hành nguy hiểm với repo công khai?**
<details><summary>Đáp án</summary>

Bất kỳ ai cũng mở được pull request chứa code tùy ý, và workflow sẽ chạy code đó trên máy nằm trong mạng của tổ chức. Nếu runner không bị hủy sau mỗi job, kẻ tấn công còn có thể để lại tiến trình hoặc đọc dữ liệu của các job sau. Repo công khai nên dùng runner của GitHub; repo riêng tư nên dùng runner ephemeral và tách theo mức tin cậy.
</details>

**5. `fail-fast` trong matrix là gì? Bạn đặt thế nào?**
<details><summary>Đáp án</summary>

Mặc định là true: một nhánh thất bại thì các nhánh đang chạy bị hủy. Tiết kiệm thời gian nhưng che mất kết quả của các cấu hình khác. Với test tương thích nhiều phiên bản hoặc nhiều service, đặt false để thấy toàn bộ những chỗ hỏng trong một lần chạy.
</details>

**6. Mười service có mười workflow gần giống nhau. Bạn xử lý ra sao?**
<details><summary>Đáp án</summary>

Trước hết đưa phần kiểm tra riêng của từng service vào một script cùng tên trong mỗi service. Sau đó viết một reusable workflow nhận tên, đường dẫn và loại công nghệ, và một file gọi dùng matrix. Chuyển dần từng service, so kết quả với workflow cũ. Lưu ý thay đổi trong workflow chung ảnh hưởng tới mọi service, nên cần review và ghim phiên bản nếu dùng chung giữa nhiều repo.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Thêm `concurrency` cho workflow CI của bạn; đẩy hai commit liên tiếp lên một pull request và xác nhận lần chạy cũ bị hủy.
2. Bật cache Maven hoặc NuGet; ghi thời gian của bước tải thư viện trong lần chạy đầu và lần chạy thứ hai. Đổi một phiên bản thư viện rồi xem key thay đổi.

**Trung bình**
3. Tách phần cài đặt thành composite action, phần còn lại thành reusable workflow, cho hai service khác công nghệ.
4. Dùng PostgreSQL service container **không** có health check, chạy lại 20 lần và đếm số lần đỏ. Thêm health check rồi so sánh.

**Nâng cao**
5. Viết matrix động đọc danh sách service từ một file `services.json` trong repo; thêm một service mới mà không sửa workflow nào.
6. Dựng ARC trên kind với runner ephemeral. Chạy một job ghi file vào `/tmp`, rồi một job khác tìm file đó, để chứng minh trạng thái không bị giữ lại.

---

## 🔗 Tài liệu tham khảo

- GitHub Docs: [Matrix](https://docs.github.com/en/actions/how-tos/write-workflows/choose-what-workflows-do/run-job-variations) · [Dependency caching](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching) · [Concurrency](https://docs.github.com/en/actions/concepts/workflows-and-actions/concurrency) · [Reusing workflow configurations](https://docs.github.com/en/actions/concepts/workflows-and-actions/reusing-workflow-configurations)
- GitHub Docs: [Self-hosted runners](https://docs.github.com/en/actions/concepts/runners/self-hosted-runners) · [Actions Runner Controller](https://docs.github.com/en/actions/concepts/runners/actions-runner-controller)
- Liên quan trong repo: [Docker bài 13: Buildx & cache trong CI](../03-docker/13-buildx-multiplatform-ci.md)
