# Bài 14: Monorepo & tốc độ pipeline 🔴

> Chuyên đề: CI/CD · [← Bài trước](13-gitlab-jenkins.md) · [Roadmap](ROADMAP.md) · [Bài sau →](15-metrics-operations.md)

> **Bối cảnh:** Repo của bookstore có mười service. Sửa một dòng README là chạy lại cả mười, mất 24 phút. Một kỹ sư dành hai tuần tối ưu: thêm cache, đổi sang runner gấp bốn lần giá. Pipeline xuống còn 22 phút. Lúc đó mới có người vẽ biểu đồ thời gian: 11 phút trong số đó là job integration test của **một** service, và mọi thứ khác đang ngồi chờ nó. Sau khi sửa đúng chỗ, team thêm bước "chỉ build phần thay đổi". Pipeline còn 5 phút, ai cũng vui, cho tới khi một thay đổi trong thư viện dùng chung làm hỏng PaymentService mà CI không chạy test của nó, vì "PaymentService không có file nào thay đổi". Nhanh mà sai thì tệ hơn chậm.

## 🎯 Mục tiêu

- **Đo** pipeline và tìm **đường găng** trước khi tối ưu.
- Chỉ build phần bị ảnh hưởng, có tính **đồ thị phụ thuộc**, và **an toàn** khi đồ thị sai.
- Xử lý bẫy "commit trước đỏ, commit sau xanh" trên `main`.
- Dùng cache đúng tầng; **chia test** ra nhiều máy theo thời gian chạy.
- Cân nhắc chi phí runner, và biết lúc nào nên dừng.
- Hiểu đánh đổi giữa monorepo và nhiều repo.

## 🧰 Chuẩn bị

- Matrix, cache, reusable workflow ở [bài 4](04-github-actions-advanced.md); báo cáo JUnit XML ở [bài 5](05-build-test.md); `ci-ok` ở [bài 2](02-git-pull-request.md).

---

## 📚 Lý thuyết

### 1. Monorepo hay nhiều repo?

| | Monorepo | Nhiều repo |
|---|---|---|
| Đổi thư viện dùng chung và mọi nơi dùng nó | Một pull request | Nhiều pull request, nhiều phiên bản |
| Ai dùng cái gì | Tìm trong một repo | Phải tra cứu |
| CI | Phải **tự chọn** phần cần chạy | Tự nhiên chỉ chạy phần của mình |
| Quyền | Theo thư mục (CODEOWNERS), ai cũng đọc được hết | Theo repo |
| Công cụ | Cần đầu tư khi lớn | Ít |

Không cái nào "hiện đại" hơn. Monorepo hợp khi các phần hay đổi cùng nhau. Mười service của một team nằm chung một repo là hợp lý; hai tổ chức khác nhau thì không.

Một repo **không** có nghĩa là một lần deploy: mỗi service vẫn build, có digest và lên production riêng.

### 2. Đo trước: đường găng

```
  lint          ██ 1'
  order-test    ███████████████████████ 11'      ◀── đường găng
  inventory     ███████ 3'30
  image                                ████ 3'   ◀── phải chờ order-test
  staging                                   ███ 2'
  ──────────────────────────────────────────────▶  tổng 16'
```

Chỉ có rút ngắn **đường găng** mới làm pipeline nhanh hơn. Tối ưu `inventory` từ 3 phút rưỡi xuống 1 phút thì tổng vẫn là 16 phút.

Với mỗi job, tách ba phần:

| Phần | Lớn bất thường thì |
|---|---|
| **Chờ runner** | Thiếu runner; tối ưu code không giúp được gì |
| **Chuẩn bị** (checkout, tải thư viện, khởi động container) | Cache, image có sẵn công cụ |
| **Việc thật** | Song song hóa, chia nhỏ, bớt việc |

Tính theo **trung vị** và p90 của nhiều lần chạy, không theo một lần.

Thứ tự ưu tiên khi tối ưu, từ rẻ tới đắt:
1. **Bỏ việc thừa**: chạy trùng, bước không ai cần, chờ `sleep`.
2. **Không làm việc không liên quan**: chỉ build phần bị ảnh hưởng.
3. **Làm song song.**
4. **Không làm lại**: cache.
5. **Máy mạnh hơn.** Hữu ích khi CPU là nút thắt; vô ích khi đang chờ mạng hoặc `sleep`.

Bookstore đã bắt đầu từ mục 4 và 5.

### 3. Chỉ build phần bị ảnh hưởng

"File nào thay đổi" chưa đủ. Câu hỏi đúng là "**cái gì phụ thuộc vào** file đã thay đổi":

```
libs/bookstore-kafka-net ◀── inventory-service
                         ◀── payment-service          sửa thư viện → phải chạy CẢ HAI
proto/                   ◀── mọi service
.github/, scripts/       ◀── mọi thứ
docs/, *.md              ◀── không gì cả
```

Bộ lọc theo đường dẫn (`paths:`, hoặc các action kiểu *paths-filter*) chỉ biết tới file. Với đồ thị phụ thuộc, bạn có ba lựa chọn:

| Cách | Hợp với |
|---|---|
| Khai báo tay trong một file (như phần Code) | Dưới khoảng 30 phần, phụ thuộc ít đổi |
| Hỏi công cụ build: `mvn -pl <module> -amd`, Gradle, `dotnet-affected` | Một công nghệ, phụ thuộc đã có trong file build |
| Hệ thống build cho monorepo: Bazel, Nx, Pants | Rất lớn, nhiều ngôn ngữ, có người chuyên trách |

**Ba nguyên tắc an toàn:**
1. **Không biết thì chạy hết.** File không thuộc phần nào đã khai báo → chạy tất cả. Danh sách "bỏ qua" phải ngắn và tường minh.
2. **Chạy đầy đủ định kỳ**: mỗi đêm trên `main`, để bắt những phụ thuộc bị khai báo thiếu.
3. **Kiểm tra chính đồ thị**: một test so file khai báo với phụ thuộc thật trong `pom.xml`, `*.csproj`.

### 4. So với commit nào?

Trên pull request: so với điểm rẽ nhánh khỏi `main`. Trên `main`, phần lớn mọi người viết "so với commit trước", và đó là một cái bẫy:

```
commit A   sửa order      → chạy test order      → ĐỎ
commit B   sửa inventory  → chạy test inventory  → XANH      ← main "xanh", nhưng order vẫn hỏng
```

Phải so với **commit gần nhất mà CI trên `main` đã xanh**. Khi đó commit B chạy cả `order`, và `main` tiếp tục đỏ cho tới khi có người sửa.

### 5. Các tầng cache

| Tầng | Tránh được | Công cụ | Lưu ý |
|---|---|---|---|
| Thư viện | Tải lại | `setup-*`, `actions/cache` | [Bài 4](04-github-actions-advanced.md), mục 2 |
| Layer image | Build lại layer | Buildx `cache-to: type=gha` hoặc `registry` | `mode=max` cho multi-stage; xem [Docker bài 13](../03-docker/13-buildx-multiplatform-ci.md) |
| **Kết quả của từng tác vụ** | Biên dịch lại, **test lại** thứ không đổi | Gradle build cache, Maven Build Cache Extension, Nx, Bazel | Mạnh nhất, và đòi hỏi khắt khe nhất |

Tầng cuối bỏ qua cả việc chạy test nếu **đầu vào giống hệt**. Nó chỉ đúng khi mọi đầu vào đã được khai báo: một test đọc file ngoài thư mục, đọc giờ hệ thống, hoặc gọi mạng sẽ được "đã đạt" từ cache trong khi thực tế đã hỏng.

Quy tắc bảo mật: chỉ cho `main` **ghi** vào cache từ xa, pull request chỉ đọc. Nếu không, ai mở pull request cũng cấy được kết quả build vào cache của mọi người.

### 6. Chia test ra nhiều máy

11 phút integration test chia cho 4 máy, lý tưởng là gần 3 phút. Chia theo **số lượng** lớp test thì thường không được vậy, vì vài lớp chiếm phần lớn thời gian. Chia theo **thời gian chạy** lần trước cho kết quả đều hơn hẳn.

Giới hạn dưới của việc chia là **lớp test chậm nhất** cộng thời gian chuẩn bị. Bước chuẩn bị 90 giây nhân với 10 máy là 15 phút máy chỉ để cài đặt. Từ 3 tới 5 phần thường là vùng hợp lý.

Trước khi chia, hãy xem năm test chậm nhất (`test-summary.py` ở [bài 5](05-build-test.md) đã in ra). Với bookstore, 6 trong 11 phút là `sleep`.

### 7. Những cải tiến nhỏ mà chắc

- **Checkout nông** là mặc định của `actions/checkout`. Đừng đặt `fetch-depth: 0` cho mọi job, chỉ cho job cần lịch sử. Repo lớn có thể thêm `sparse-checkout` hoặc `filter: blob:none`.
- **Đừng tách job quá nhỏ.** Mỗi job trả phí khởi động và checkout. Mười job, mỗi job một phút, thường chậm hơn ba job.
- **Đừng truyền gói build qua artifact** nếu tải lên, tải xuống lâu hơn biên dịch lại.
- **Hủy lần chạy cũ** của pull request ([bài 4](04-github-actions-advanced.md), mục 4).

### 8. Tiền, và lúc nào nên dừng

Phút runner dễ đo nên hay được tối ưu. Thời gian của người thì đắt hơn nhiều: 20 lập trình viên, mỗi người chờ thêm 10 phút, 3 lần mỗi ngày, là 10 giờ làm việc mỗi ngày. Trả gấp đôi tiền runner để tiết kiệm số giờ đó thường là món hời.

Dừng khi nào? Pull request dưới 10 phút là đủ để không ai rời đi. Từ 10 xuống 5 phút vẫn đáng nếu rẻ. Từ 5 xuống 3 phút thì hầu như không ai nhận ra. Hãy dành thời gian đó cho test chập chờn: một pipeline 6 phút phải chạy lại một lần trong ba là pipeline dài trung bình 9 phút.

---

## 💻 Code

### Tìm đường găng

```python
#!/usr/bin/env python3
# scripts/pipeline_time.py < jobs.json
#   gh api "repos/{owner}/{repo}/actions/runs/<run-id>/jobs?per_page=100" | python3 scripts/pipeline_time.py
import json, sys
from datetime import datetime

ts = lambda s: datetime.fromisoformat(s.replace("Z", "+00:00"))
jobs = [j for j in json.load(sys.stdin)["jobs"] if j["completed_at"] and j["conclusion"] != "skipped"]
t0 = min(ts(j["created_at"]) for j in jobs)
total = (max(ts(j["completed_at"]) for j in jobs) - t0).total_seconds()

print(f"Tổng {total/60:.1f} phút, {len(jobs)} job, "
      f"{sum((ts(j['completed_at']) - ts(j['started_at'])).total_seconds() for j in jobs)/60:.1f} phút máy\n")
for j in sorted(jobs, key=lambda j: j["started_at"]):
    wait = (ts(j["started_at"]) - ts(j["created_at"])).total_seconds()
    start = (ts(j["started_at"]) - t0).total_seconds()
    run = (ts(j["completed_at"]) - ts(j["started_at"])).total_seconds()
    bar = " " * int(40 * start / total) + "█" * max(1, int(40 * run / total))
    print(f"{j['name'][:32]:32} {bar:42} {run/60:5.1f}'  chờ {wait:.0f}s")

last = max(jobs, key=lambda j: j["completed_at"])
steps = [s for s in last.get("steps", []) if s.get("started_at") and s.get("completed_at")]
steps.sort(key=lambda s: ts(s["completed_at"]) - ts(s["started_at"]), reverse=True)
print(f"\nBước chậm nhất của job kết thúc sau cùng ({last['name']}):")
for s in steps[:5]:
    print(f"  {(ts(s['completed_at']) - ts(s['started_at'])).total_seconds():5.0f}s  {s['name']}")
```

### Chọn phần bị ảnh hưởng

```json
{
  "run_everything": [".github/", "scripts/", "proto/", "ci-graph.json"],
  "ignore": ["docs/", "README.md"],
  "projects": {
    "kafka-starter":       { "path": "libs/kafka-starter/" },
    "bookstore-kafka-net": { "path": "libs/bookstore-kafka-net/" },
    "order-service":     { "path": "services/order/",     "stack": "java",   "deps": ["kafka-starter"] },
    "shipping-service":  { "path": "services/shipping/",  "stack": "java",   "deps": ["kafka-starter"] },
    "inventory-service": { "path": "services/inventory/", "stack": "dotnet", "deps": ["bookstore-kafka-net"] },
    "payment-service":   { "path": "services/payment/",   "stack": "dotnet", "deps": ["bookstore-kafka-net"] }
  }
}
```

```python
#!/usr/bin/env python3
# scripts/affected.py <commit gốc>: in ma trận JSON các service cần chạy
import json, subprocess, sys

graph = json.load(open("ci-graph.json", encoding="utf-8"))
projects = graph["projects"]

def log(msg): print(msg, file=sys.stderr)

def changed_files(base):
    r = subprocess.run(["git", "-c", "core.quotepath=off", "diff", "--name-only", "--no-renames", f"{base}...HEAD"],
                       capture_output=True, text=True, encoding="utf-8")
    if r.returncode:                                   # không so được (thiếu lịch sử, commit gốc đã mất…)
        log(f"Không so được với {base}: chạy tất cả")
        return None
    return r.stdout.splitlines()

def affected(files):
    if files is None:
        return set(projects)
    hit = set()
    for f in files:
        if any(f.startswith(p) for p in graph["run_everything"]):
            log(f"{f}: chạy tất cả")
            return set(projects)
        owners = {n for n, p in projects.items() if f.startswith(p["path"])}
        if owners:
            hit |= owners
        elif not any(f.startswith(p) for p in graph["ignore"]):
            log(f"{f}: không thuộc phần nào, chạy tất cả")      # không biết thì chạy hết
            return set(projects)
    while True:                                        # lan ngược theo phụ thuộc, tới khi không thêm được nữa
        more = {n for n, p in projects.items() if n not in hit and hit & set(p.get("deps", []))}
        if not more:
            return hit
        hit |= more

unknown = {d for p in projects.values() for d in p.get("deps", [])} - set(projects)
if unknown:
    sys.exit(f"ci-graph.json tham chiếu tới phần không tồn tại: {unknown}")

names = sorted(affected(changed_files(sys.argv[1])))
log(f"Bị ảnh hưởng: {', '.join(names) or 'không có'}")
print(json.dumps([{"name": n, "path": projects[n]["path"].rstrip("/"), "stack": projects[n]["stack"]}
                  for n in names if "stack" in projects[n]]))
```

`--no-renames` có lý do: chuyển file từ `libs/` sang `services/` phải tính là thay đổi ở **cả hai** nơi. Mặc định Git gộp thành một lần đổi tên và chỉ in đường dẫn mới.

```yaml
# .github/workflows/ci.yml
name: ci
on:
  pull_request:
  push:
    branches: [main]
  schedule: [{ cron: '37 19 * * *' }]              # mỗi đêm: chạy đầy đủ

permissions:
  contents: read

jobs:
  changes:
    runs-on: ubuntu-24.04
    timeout-minutes: 5
    permissions: { contents: read, actions: read }
    outputs:
      services: ${{ steps.a.outputs.services }}
    steps:
      - uses: actions/checkout@v7
        with: { fetch-depth: 0, filter: 'blob:none', persist-credentials: false }
      - id: a
        shell: bash
        env:
          GH_TOKEN: ${{ github.token }}
          EVENT: ${{ github.event_name }}
          PR_BASE: ${{ github.event.pull_request.base.sha }}
        run: |
          case "$EVENT" in
            pull_request) base="$PR_BASE" ;;
            push)         # commit gần nhất mà CI trên main đã XANH, không phải commit liền trước
              base=$(gh run list --workflow ci.yml --branch main --event push --status success \
                       --limit 1 --json headSha --jq '.[0].headSha // "none"') ;;
            *)            base=none ;;              # chạy theo lịch: chạy tất cả
          esac
          echo "services=$(python3 scripts/affected.py "$base")" >> "$GITHUB_OUTPUT"

  service:
    needs: changes
    if: needs.changes.outputs.services != '[]'
    strategy:
      fail-fast: false
      matrix:
        include: ${{ fromJSON(needs.changes.outputs.services) }}
    permissions: { contents: read, packages: write }
    uses: ./.github/workflows/service-ci.yml         # bài 4
    with:
      name: ${{ matrix.name }}
      path: ${{ matrix.path }}
      stack: ${{ matrix.stack }}
      publish: ${{ github.event_name == 'push' }}

  ci-ok:
    if: always()
    needs: [changes, service]
    runs-on: ubuntu-24.04
    timeout-minutes: 5
    steps:
      - env:
          CHANGES: ${{ needs.changes.result }}
          SERVICE: ${{ needs.service.result }}
        run: |
          test "$CHANGES" = success                  # không tính được danh sách thì KHÔNG được coi là đạt
          case "$SERVICE" in success|skipped) ;; *) exit 1 ;; esac
```

Commit gốc `none` không tồn tại, nên `affected.py` tự rơi về "chạy tất cả". Mọi con đường lỗi đều dẫn về phía an toàn.

### Chia test theo thời gian

```python
#!/usr/bin/env python3
# scripts/split_tests.py <số phần> <phần thứ mấy, từ 0> <thư mục nguồn test> [báo cáo JUnit của lần trước…]
# In tên các lớp *IT thuộc phần này, cách nhau bởi dấu phẩy
import glob, statistics, sys
import xml.etree.ElementTree as ET
from pathlib import Path

shards, index, src = int(sys.argv[1]), int(sys.argv[2]), Path(sys.argv[3])
classes = sorted(p.stem for p in src.rglob("*IT.java"))          # nguồn sự thật là CODE, không phải báo cáo cũ
if not classes:
    sys.exit("Không tìm thấy lớp *IT nào")

times = {}
for pattern in sys.argv[4:]:
    for f in glob.glob(pattern, recursive=True):
        root = ET.parse(f).getroot()
        for suite in ([root] if root.tag == "testsuite" else root.iter("testsuite")):
            name = (suite.get("name") or "").rsplit(".", 1)[-1]
            times[name] = max(times.get(name, 0.0), float(suite.get("time") or 0))

default = statistics.median(times.values()) if times else 1.0     # lớp mới: ước lượng bằng trung vị
load, groups = [0.0] * shards, [[] for _ in range(shards)]
for c in sorted(classes, key=lambda c: (-times.get(c, default), c)):   # chậm nhất trước, vào phần đang nhẹ nhất
    i = load.index(min(load))
    groups[i].append(c)
    load[i] += times.get(c, default)

print(f"Dự kiến mỗi phần: {[round(x) for x in load]} giây", file=sys.stderr)
print(",".join(groups[index]))
```

```yaml
  integration:
    strategy:
      fail-fast: false
      matrix: { shard: [0, 1, 2, 3] }
    runs-on: ubuntu-24.04
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-java@v6
        with: { distribution: temurin, java-version: '21', cache: maven }
      - uses: actions/cache/restore@v6                # thời gian chạy của lần gần nhất trên main
        with:
          path: test-times
          key: test-times-${{ github.sha }}
          restore-keys: test-times-
      - shell: bash
        env: { SHARD: '${{ matrix.shard }}' }
        run: |
          tests=$(python3 scripts/split_tests.py 4 "$SHARD" services/order/src/test/java 'test-times/**/*.xml')
          [ -n "$tests" ] || { echo "Phần này không có test"; exit 0; }
          cd services/order && ./mvnw -B -ntp verify -DskipUTs -Dit.test="$tests"
```

Danh sách lớp lấy từ **code**. Lấy từ báo cáo cũ thì một lớp test mới sẽ không bao giờ được chạy, và không ai biết. Mọi máy phải tính ra cùng một cách chia, nên thứ tự được sắp cố định và dữ liệu thời gian phải giống nhau; `restore-keys` có thể trả về bản khác nhau nếu có lần chạy khác vừa ghi cache giữa chừng. Cẩn thận hơn thì tính cách chia **một lần** ở job đầu rồi truyền qua output.

---

## 🛒 Áp dụng vào bookstore

| Bước | Việc | Pull request thường gặp |
|---|---|---|
| Ban đầu | Chạy cả mười service | 24 phút |
| Cache, máy mạnh hơn (hai tuần công) | Không chạm vào đường găng | 22 phút |
| Vẽ đường găng | Thấy `order-test` 11 phút | |
| Bỏ `sleep`, dùng chung container (hai ngày) | | 14 phút |
| Chia integration test làm 3 | | 10 phút |
| Chỉ build phần bị ảnh hưởng | | 5 phút, trung vị |
| Trả lại runner loại thường | Chậm thêm 20 giây | 5 phút, tiền giảm 60% |

(Số liệu minh họa.)

**Sau vụ PaymentService**, team thêm:
1. `deps` trong `ci-graph.json`, và một test đối chiếu nó với `ProjectReference` và `<dependency>` thật.
2. Chạy đầy đủ mỗi đêm; đỏ ở đây mà ban ngày xanh nghĩa là **đồ thị sai**, sửa đồ thị trước rồi mới sửa code.
3. Quy tắc trên `main` ở mục 4.

**Ngân sách:** CI cho pull request có mục tiêu p90 dưới 10 phút, hiện trên dashboard ([bài 15](15-metrics-operations.md)). Vượt trong hai tuần thì có người được giao việc xem lại. Không có ngân sách thì pipeline nào cũng chậm dần, mỗi lần 10 giây, và không ai có lỗi.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Tối ưu mà không đo | Hai tuần cho 2 phút | Tìm đường găng |
| Lọc theo file, bỏ qua phụ thuộc | Hỏng mà không test | Đồ thị phụ thuộc |
| File lạ thì bỏ qua | Lỗ hổng âm thầm | File lạ thì chạy hết |
| Trên `main` so với commit trước | Lỗi bị che bởi commit sau | So với lần xanh gần nhất |
| Không bao giờ chạy đầy đủ | Đồ thị sai không ai biết | Chạy hằng đêm |
| Pull request ghi được cache từ xa | Cấy kết quả giả | Chỉ `main` được ghi |
| Chia test theo số lượng | Một máy chạy gấp ba máy khác | Chia theo thời gian |
| Lấy danh sách test từ báo cáo cũ | Test mới không chạy | Lấy từ code |
| `fetch-depth: 0` ở mọi job | Chậm mỗi lần | Chỉ nơi cần lịch sử |
| Chỉ nhìn tiền runner | Tiết kiệm nhầm chỗ | Tính cả thời gian của người |

---

## 💼 Câu hỏi phỏng vấn

**1. Pipeline mất 25 phút. Bạn làm gì đầu tiên?**
<details><summary>Đáp án</summary>

Đo: lấy thời gian từng job và step qua nhiều lần chạy, tách thời gian chờ runner, chuẩn bị và việc thật, rồi tìm đường găng. Sau đó xử lý theo thứ tự: bỏ việc thừa, chỉ chạy phần liên quan, chạy song song, cache, cuối cùng mới tới máy mạnh hơn. Đo lại sau mỗi thay đổi.
</details>

**2. Trong monorepo, làm sao chỉ build phần thay đổi mà vẫn an toàn?**
<details><summary>Đáp án</summary>

Từ các file đã đổi, xác định phần sở hữu chúng rồi lan ngược theo đồ thị phụ thuộc để lấy mọi phần dùng tới. File không nhận ra hoặc file hạ tầng chung thì chạy tất cả. Trên nhánh chính, so với commit gần nhất đã xanh. Chạy đầy đủ định kỳ để phát hiện đồ thị sai, và có kiểm tra tự động đối chiếu đồ thị với phụ thuộc thật.
</details>

**3. Vì sao trên nhánh chính không nên so với commit liền trước?**
<details><summary>Đáp án</summary>

Nếu commit trước làm hỏng một service và commit sau chỉ sửa service khác, lần chạy sau sẽ không test lại service hỏng và báo xanh, che mất lỗi. So với commit gần nhất mà CI đã thành công thì phần chưa được kiểm chứng luôn được chạy lại.
</details>

**4. Chia test ra nhiều máy thế nào cho đều?**
<details><summary>Đáp án</summary>

Dùng thời gian chạy của lần trước: sắp các lớp test từ chậm tới nhanh, lần lượt đưa vào máy đang có tổng thời gian nhỏ nhất. Danh sách lớp lấy từ mã nguồn để không bỏ sót test mới, lớp chưa có dữ liệu dùng giá trị trung vị. Hiệu quả bị giới hạn bởi lớp chậm nhất và thời gian chuẩn bị của mỗi máy.
</details>

**5. Remote build cache có rủi ro gì?**
<details><summary>Đáp án</summary>

Sai kết quả nếu tác vụ có đầu vào không được khai báo, như giờ hệ thống, mạng, file ngoài phạm vi: cache trả về "đã đạt" dù thực tế đã hỏng. Rủi ro bảo mật nếu nguồn không tin cậy ghi được vào cache, vì kết quả đó sẽ đi vào build của người khác. Chỉ cho nhánh chính ghi, pull request chỉ đọc, và không dùng cho bản phát hành.
</details>

**6. Monorepo hay nhiều repo?**
<details><summary>Đáp án</summary>

Monorepo thuận lợi khi các phần hay thay đổi cùng nhau: sửa thư viện và mọi nơi dùng nó trong một pull request, dễ tìm kiếm, dùng chung công cụ. Đổi lại phải đầu tư vào build chọn lọc và phân quyền theo thư mục. Nhiều repo tách biệt rõ quyền và vòng đời, hợp với các tổ chức độc lập, nhưng phối hợp thay đổi tốn công hơn. Cả hai đều có thể deploy độc lập từng service.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Chạy `pipeline_time.py` cho ba lần chạy gần nhất của một repo (của bạn hoặc một repo công khai). Đường găng là gì? Bao nhiêu phần trăm là chờ và chuẩn bị?
2. Tìm trong một workflow: bước chạy trùng, `fetch-depth: 0` không cần thiết, và job nhỏ có thể gộp.

**Trung bình**
3. Viết `ci-graph.json` cho repo của bạn và thử `affected.py` với năm kiểu thay đổi: một service, thư viện chung, tài liệu, file lạ ở gốc repo, và file bị chuyển thư mục.
4. Viết test đối chiếu `deps` với `ProjectReference` trong các file `.csproj`, hoặc `<dependency>` trong `pom.xml`. Cố tình xóa một phụ thuộc và xác nhận test đỏ.

**Nâng cao**
5. Chia integration test của một dự án thành 1, 2, 4, 8 phần. Vẽ biểu đồ tổng thời gian và tổng phút máy, rồi chọn số phần hợp lý.
6. Bật build cache của Gradle hoặc Maven Build Cache Extension. Tìm một test cho kết quả sai từ cache (gợi ý: test đọc file ngoài module, hoặc phụ thuộc ngày hiện tại) và sửa khai báo đầu vào.

---

## 🔗 Tài liệu tham khảo

- [monorepo.tools](https://monorepo.tools/) · [Trunk-based development: Monorepos](https://trunkbaseddevelopment.com/monorepos/)
- [Gradle: Build cache](https://docs.gradle.org/current/userguide/build_cache.html) · [Maven Build Cache Extension](https://maven.apache.org/extensions/maven-build-cache-extension/) · [dotnet-affected](https://github.com/leonardochaia/dotnet-affected) · [Nx affected](https://nx.dev/ci/features/affected)
- GitHub Docs: [Dependency caching](https://docs.github.com/en/actions/reference/workflows-and-actions/dependency-caching) · [REST API: workflow jobs](https://docs.github.com/en/rest/actions/workflow-jobs)
- DORA: [Continuous integration](https://dora.dev/capabilities/continuous-integration/)
- Liên quan trong repo: [Docker bài 13: Cache trong CI](../03-docker/13-buildx-multiplatform-ci.md)
