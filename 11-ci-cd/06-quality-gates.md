# Bài 6: Quality gate

> Chuyên đề: CI/CD · [← Bài trước](05-build-test.md) · [Roadmap](ROADMAP.md) · [Bài sau →](07-artifacts-versioning-release.md)

> **Bối cảnh:** Sau một sự cố, quản lý bookstore yêu cầu "độ phủ test tối thiểu 80%, dưới mức đó không được merge". Dự án đang ở 61%. Trong hai tuần, độ phủ lên 80,3%, nhờ 140 test gọi getter và **không có assert nào**. Tháng sau, một người xóa 900 dòng code chết được test rất kỹ: tỉ lệ chung tụt xuống 79,6% và pull request đó bị chặn. Trong khi ấy, build in ra 1.400 cảnh báo mà không ai đọc; cảnh báo thứ 1.387 là một chỗ có thể null, và nó làm sập trang giỏ hàng. Cùng tuần, ai đó bỏ trường `shippingFee` khỏi API, mọi hàng rào đều xanh, và ứng dụng di động của khách ngừng hoạt động. Hàng rào thì nhiều, nhưng đặt sai chỗ. Bài này nói về cách chọn thứ đáng chặn.

## 🎯 Mục tiêu

- Đánh giá một hàng rào theo ba câu hỏi: **đáng tin, sửa được, đáng chặn** không?
- Tự động hóa **format** và **phân tích tĩnh** cho Java và .NET.
- Dùng **độ phủ trên code mới** thay cho độ phủ toàn dự án.
- Đưa hàng rào vào dự án cũ bằng **baseline** và **bánh cóc** (ratchet).
- Bảo vệ **kiến trúc** và **hợp đồng API** bằng test.
- Biết SonarQube cho gì và không cho gì.

## 🧰 Chuẩn bị

- Pipeline có build và test ở [bài 5](05-build-test.md), check tổng kết `ci-ok` ở [bài 2](02-git-pull-request.md).

---

## 📚 Lý thuyết

### 1. Hàng rào nào đáng đặt?

Mỗi hàng rào thu một khoản phí trên **mọi** pull request. Hỏi ba câu trước khi thêm:

1. **Đáng tin không?** Khi nó đỏ, có phải gần như luôn có vấn đề thật?
2. **Sửa được không?** Người gặp nó có biết phải làm gì trong vài phút?
3. **Đáng chặn không?** Bỏ lọt thì thiệt hại có lớn hơn chi phí chặn nhầm?

| Loại | Mức nên đặt | Vì sao |
|---|---|---|
| Biên dịch, test | **Chặn** | Đáng tin, bắt buộc |
| Format | **Chặn** | Sửa bằng một lệnh |
| Lỗi chắc chắn từ phân tích tĩnh (null, tài nguyên không đóng) | **Chặn** với vấn đề mới | Ít báo nhầm |
| Thay đổi phá vỡ API, event | **Chặn**, có cách phê duyệt ngoại lệ | Thiệt hại nằm ở phía người khác |
| Vi phạm kiến trúc | **Chặn** với vi phạm mới | Rất rẻ để kiểm tra |
| Độ phủ trên code mới | Chặn ở mức vừa phải, hoặc cảnh báo | Hữu ích, dễ bị làm đẹp |
| Độ phức tạp, trùng lặp, "code smell" | **Cảnh báo** | Cần phán đoán của người |
| Độ phủ toàn dự án | Chỉ theo dõi xu hướng | Mục 4 |

**Cảnh báo không ai đọc thì hoặc nâng thành chặn, hoặc tắt đi.** Mức ở giữa chỉ dạy mọi người lờ đi, và cảnh báo thứ 1.387 của bookstore là cái giá của nó.

### 2. Format

Tranh luận về dấu ngoặc là lãng phí thời gian review. Chọn một công cụ, chấp nhận mặc định của nó, và để máy sửa.

**.NET:** `.editorconfig` ở gốc repo, kiểm tra bằng `dotnet format --verify-no-changes`, sửa bằng `dotnet format`.

**Java:** Spotless với một formatter có sẵn:

```xml
<plugin>
  <groupId>com.diffplug.spotless</groupId>
  <artifactId>spotless-maven-plugin</artifactId>
  <configuration>
    <ratchetFrom>origin/main</ratchetFrom>      <!-- chỉ kiểm tra file đã đổi so với main -->
    <java>
      <palantirJavaFormat/>
      <removeUnusedImports/>
    </java>
  </configuration>
</plugin>
```

`./mvnw spotless:check` để kiểm tra, `./mvnw spotless:apply` để sửa.

- `ratchetFrom` cần lịch sử Git, nên `actions/checkout` phải có `fetch-depth: 0`. Mặc định nó chỉ lấy một commit.
- Muốn format lại toàn bộ một lần thì làm trong **một pull request riêng**, rồi ghi SHA của commit đó vào `.git-blame-ignore-revs` để `git blame` bỏ qua nó. GitHub tự nhận file này.

### 3. Phân tích tĩnh

| | .NET | Java |
|---|---|---|
| Có sẵn trong trình biên dịch | Roslyn analyzers, nullable reference types | `-Xlint` |
| Bổ sung | Meziantou.Analyzer, SonarAnalyzer.CSharp | **Error Prone** (chạy khi biên dịch), NullAway, SpotBugs (chạy trên bytecode) |
| Quy ước | `.editorconfig` | Checkstyle |

```xml
<!-- Directory.Build.props -->
<PropertyGroup>
  <Nullable>enable</Nullable>
  <AnalysisLevel>latest-recommended</AnalysisLevel>
  <EnforceCodeStyleInBuild>true</EnforceCodeStyleInBuild>
</PropertyGroup>
```

```ini
# .editorconfig: chọn mức cho từng quy tắc, có chủ đích
[*.cs]
dotnet_diagnostic.CS8602.severity = error      # truy cập tham chiếu có thể null
dotnet_diagnostic.CA2000.severity = warning    # quên dispose: hay báo nhầm, chỉ cảnh báo
dotnet_diagnostic.CA1848.severity = none       # LoggerMessage: tắt, không quan trọng với chúng ta
```

Ưu tiên quy tắc **bắt lỗi** hơn quy tắc **bắt phong cách**. Mỗi lần tắt một cảnh báo ngay trong code phải kèm lý do:

```java
@SuppressWarnings("resource")   // stream do caller đóng, xem hợp đồng ở openReport()
```

### 4. Độ phủ: đo cái gì?

Độ phủ cho biết dòng nào **đã chạy** trong lúc test. Nó không cho biết kết quả có được **kiểm tra** hay không. Vì vậy chỉ một chiều là đáng tin:

- Độ phủ **thấp** ở một vùng quan trọng: chắc chắn thiếu test.
- Độ phủ **cao**: chưa kết luận được gì.

| Đo trên | Vấn đề |
|---|---|
| **Toàn dự án** | Phạt người đang sửa một góc nhỏ vì nợ cũ của người khác; xóa code tốt lại làm tỉ lệ tụt; khuyến khích test dễ thay vì test cần |
| **Code mới hoặc đã đổi** | Mỗi người chỉ chịu trách nhiệm phần mình viết; dự án tự tốt lên ở nơi hay thay đổi |

```bash
# diff-cover đọc được cả Cobertura (.NET) lẫn JaCoCo (Java); so với main
pipx run diff-cover coverage.xml --compare-branch=origin/main --fail-under=75
```

Đặt ngưỡng vừa phải (70–80%) và cho phép ngoại lệ có giải thích. Ngưỡng 100% tạo ra test cho `toString()`.

**Muốn biết test có thật sự bắt lỗi không** thì dùng *mutation testing*: công cụ sửa code (đổi `>` thành `>=`, bỏ một lời gọi) rồi xem có test nào đỏ. PIT cho Java, Stryker.NET cho .NET. Nó chậm, nên chỉ chạy hằng tuần, và chỉ trên phần lõi như tính giá và giữ kho. 140 test không assert của bookstore sẽ cho điểm gần bằng 0.

### 5. Dự án cũ: baseline và bánh cóc

Bật một quy tắc mới và nhận 1.400 lỗi thì phản xạ là tắt nó đi. Có đường khác: **đóng băng nợ cũ, cấm nợ mới**.

| Cách | Hoạt động |
|---|---|
| Chỉ xét phần đã đổi | `ratchetFrom`, `diff-cover`, "new code" của Sonar |
| **Baseline** | Ghi lại các vi phạm hiện có, chỉ báo cái mới (ArchUnit `FreezingArchRule`, SpotBugs `excludeFilter`) |
| **Bánh cóc** | Lưu một con số trong repo. Số chỉ được giảm |

Bánh cóc đơn giản tới mức viết được cho bất cứ thứ gì đếm được; script ở phần Code.

### 6. Kiến trúc và hợp đồng

Quy tắc "domain không phụ thuộc vào hạ tầng" viết trong wiki sẽ bị vi phạm vào một chiều bận rộn. Viết thành test thì không:

```java
@AnalyzeClasses(packages = "com.bookstore.order", importOptions = ImportOption.DoNotIncludeTests.class)
class ArchitectureTest {
    @ArchTest
    static final ArchRule domainIsPure = FreezingArchRule.freeze(          // vi phạm cũ được ghi lại, cái mới thì đỏ
        noClasses().that().resideInAPackage("..domain..")
            .should().dependOnClassesThat().resideInAnyPackage("..infrastructure..", "jakarta.persistence..", "org.springframework.."));

    @ArchTest
    static final ArchRule noCycles = slices().matching("com.bookstore.order.(*)..").should().beFreeOfCycles();
}
```

```csharp
[Fact]
public void Domain_does_not_depend_on_infrastructure()     // NetArchTest
{
    var result = Types.InAssembly(typeof(Stock).Assembly)
        .That().ResideInNamespace("Bookstore.Inventory.Domain")
        .ShouldNot().HaveDependencyOnAny("Bookstore.Inventory.Infrastructure", "Microsoft.EntityFrameworkCore")
        .GetResult();

    Assert.True(result.IsSuccessful, string.Join(", ", result.FailingTypeNames ?? []));
}
```

**Hợp đồng API.** Bỏ trường `shippingFee` không làm đỏ test nào của OrderService, vì người bị ảnh hưởng nằm **ngoài** repo. So file OpenAPI của nhánh với `main`:

| Thay đổi trong response | Phá vỡ? | Trong request | Phá vỡ? |
|---|---|---|---|
| Thêm trường | Không | Thêm trường tùy chọn | Không |
| Bỏ hoặc đổi tên trường | **Có** | Thêm trường **bắt buộc** | **Có** |
| Trường đang luôn có trở thành có thể null | **Có** | Nới ràng buộc | Không |

Event và Protobuf có cơ chế tương ứng: kiểm tra tương thích của Schema Registry ([Kafka bài 9](../10-kafka/09-schema-event-design.md)). Migration database cũng cần hàng rào riêng ([bài 10](10-database-migrations.md)).

### 7. SonarQube

SonarQube gom lỗi, mùi code, trùng lặp, độ phủ vào một nơi, và cho một **quality gate** áp dụng trên code mới.

- Gate mặc định "Sonar way" tập trung vào code mới: không có vấn đề mới, độ phủ tối thiểu 80%, trùng lặp tối đa 3%, mọi security hotspot đã được xem.
- Cần toàn bộ lịch sử Git (`fetch-depth: 0`) để biết dòng nào là mới.
- **Bản Community tự cài không phân tích pull request**, chỉ phân tích nhánh chính. Tính năng đó nằm ở bản trả phí hoặc SonarQube Cloud.
- Pull request từ fork không có token, nên bước này phải được phép bỏ qua.

Có nên dùng? Nếu team đã có analyzer trong build, độ phủ trên code mới và người theo dõi xu hướng, thì Sonar chủ yếu thêm một dashboard. Nó có ích nhiều hơn khi tổ chức có hàng chục dự án, nhiều ngôn ngữ, cần nhìn chung.

---

## 💻 Ghép vào pipeline

### Bánh cóc cho bất cứ thứ gì đếm được

```python
#!/usr/bin/env python3
# scripts/ratchet.py: các con số trong .ratchet.json chỉ được giữ nguyên hoặc giảm
import json, re, subprocess, sys
from pathlib import Path

BASELINE = Path(".ratchet.json")
RULES = {
    "java-suppress": (r"@SuppressWarnings", "*.java"),
    "cs-pragma":     (r"#pragma warning disable", "*.cs"),
    "disabled-tests": (r"@Disabled|\[Fact\(Skip", "*Test*"),
}

def count(pattern, glob):
    files = subprocess.run(["git", "ls-files", glob], capture_output=True, text=True, check=True,
                           encoding="utf-8").stdout.splitlines()
    return sum(len(re.findall(pattern, Path(f).read_text(encoding="utf-8", errors="ignore"))) for f in files)

current = {name: count(*rule) for name, rule in RULES.items()}

if "--update" in sys.argv:
    BASELINE.write_text(json.dumps(current, indent=2) + "\n", encoding="utf-8")
    print("Đã cập nhật", BASELINE)
    sys.exit(0)

baseline = json.loads(BASELINE.read_text(encoding="utf-8"))
worse = {k: (baseline.get(k, 0), v) for k, v in current.items() if v > baseline.get(k, 0)}
better = [k for k, v in current.items() if v < baseline.get(k, 0)]

for name, (old, new) in worse.items():
    print(f"::error::{name}: tăng từ {old} lên {new}")
if better:
    print(f"::notice::Đã giảm: {', '.join(better)}. Chạy 'python scripts/ratchet.py --update' để khóa mức mới")
sys.exit(1 if worse else 0)
```

Muốn tăng con số thì phải sửa `.ratchet.json` trong pull request, tức là **nói ra** trước người review. Hàng rào không cấm tuyệt đối; nó buộc quyết định phải được nhìn thấy.

### Workflow

```yaml
# .github/workflows/quality.yml
name: quality
on:
  pull_request:

concurrency:
  group: quality-${{ github.event.pull_request.number }}
  cancel-in-progress: true

permissions:
  contents: read

defaults:
  run:
    shell: bash

jobs:
  fast:
    name: Format & ratchet
    runs-on: ubuntu-24.04
    timeout-minutes: 5
    steps:
      - uses: actions/checkout@v7
        with: { fetch-depth: 0 }                       # spotless ratchetFrom cần origin/main
      - uses: actions/setup-java@v6
        with: { distribution: temurin, java-version: '21', cache: maven }
      - uses: actions/setup-dotnet@v6
        with: { global-json-file: services/inventory/global.json }
      - run: python3 scripts/ratchet.py
      - name: Java format
        working-directory: services/order
        run: ./mvnw -B -ntp spotless:check || { echo "::error::Chạy './mvnw spotless:apply'"; exit 1; }
      - name: .NET format
        if: ${{ !cancelled() }}                        # báo cả hai lỗi trong một lần chạy
        working-directory: services/inventory
        run: dotnet format --verify-no-changes || { echo "::error::Chạy 'dotnet format'"; exit 1; }

  coverage:
    name: Coverage on new code
    runs-on: ubuntu-24.04
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v7
        with: { fetch-depth: 0 }
      - uses: actions/setup-dotnet@v6
        with: { global-json-file: services/inventory/global.json }
      - name: Test kèm độ phủ
        working-directory: services/inventory
        run: |
          dotnet test -c Release --collect:"XPlat Code Coverage" --results-directory TestResults
      - name: So với main
        run: |
          mapfile -t reports < <(find services/inventory/TestResults -name coverage.cobertura.xml)
          [ "${#reports[@]}" -gt 0 ] || { echo "::error::Không có báo cáo độ phủ"; exit 1; }
          pipx run diff-cover "${reports[@]}" --compare-branch=origin/main \
            --fail-under=75 --markdown-report cov.md
        # báo cáo vẫn được ghi khi dưới ngưỡng
      - if: ${{ !cancelled() && hashFiles('cov.md') != '' }}
        run: cat cov.md >> "$GITHUB_STEP_SUMMARY"

  api-contract:
    name: OpenAPI breaking changes
    runs-on: ubuntu-24.04
    timeout-minutes: 5
    steps:
      - uses: actions/checkout@v7
        with: { fetch-depth: 0 }
      - name: So sánh với main
        env:
          ACCEPTED: ${{ contains(github.event.pull_request.labels.*.name, 'breaking-api-approved') }}
        run: |
          spec=services/order/api/openapi.yaml
          git show "origin/main:$spec" > /tmp/base.yaml 2>/dev/null || { echo "API mới, bỏ qua"; exit 0; }
          if docker run --rm -v /tmp:/base:ro -v "$PWD:/head:ro" tufin/oasdiff \
               breaking /base/base.yaml "/head/$spec" --fail-on ERR; then exit 0; fi
          [ "$ACCEPTED" = true ] && { echo "::warning::Thay đổi phá vỡ, đã được chấp nhận"; exit 0; }
          echo "::error::Thay đổi phá vỡ API. Thêm phiên bản mới, hoặc xin nhãn 'breaking-api-approved'"
          exit 1
```

- File `openapi.yaml` được commit, và một test trong service kiểm tra file đó **khớp với code đang chạy**. Thiếu test này thì hàng rào đang so hai tài liệu cũ.
- Thêm nhãn xong phải **chạy lại** job, vì event `pull_request` mặc định không kích hoạt khi gắn nhãn. Thêm `types: [opened, synchronize, reopened, labeled]` nếu muốn tự động.
- Thông báo lỗi luôn kèm **câu lệnh để sửa**. Đây là phần rẻ nhất và có tác dụng nhất.
- `tufin/oasdiff` không ghim phiên bản ở đây cho ngắn; dự án thật ghim theo digest ([bài 8](08-pipeline-security.md)).
- Test đã chạy một lần ở workflow `ci`. Khi thời gian trở thành vấn đề, hãy thu độ phủ ngay ở lần chạy đó và chuyển báo cáo sang bằng artifact.

---

## 🛒 Áp dụng vào bookstore

| Trước | Sau |
|---|---|
| Độ phủ toàn dự án ≥ 80%, chặn | Độ phủ trên code mới ≥ 75%; độ phủ chung chỉ vẽ biểu đồ |
| 140 test không assert | Xóa. PIT chạy hằng tuần cho `pricing` và `stock` |
| 1.400 cảnh báo, không ai đọc | 11 quy tắc bắt lỗi nâng thành error, 40 quy tắc phong cách tắt đi, phần còn lại qua bánh cóc |
| Góp ý về format trong review | `spotless:apply`, `dotnet format` |
| Bỏ trường API không ai biết | So OpenAPI với `main`, nhãn phê duyệt thuộc về team di động |
| Quy tắc kiến trúc trong wiki | ArchUnit, NetArchTest; 23 vi phạm cũ được đóng băng |

**Mỗi quý, xem lại từng hàng rào:** nó đã đỏ bao nhiêu lần, bao nhiêu lần là lỗi thật, mất bao lâu để chạy? Hàng rào nào cả quý không bắt được gì, hoặc phần lớn là báo nhầm, thì bỏ. Danh sách hàng rào chỉ dài thêm mà không bao giờ ngắn lại là dấu hiệu không ai đang quản lý nó.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Ngưỡng độ phủ cho toàn dự án | Test vô nghĩa, chặn nhầm người dọn code | Đo trên code mới |
| Coi độ phủ là chất lượng test | Yên tâm giả | Mutation testing cho phần lõi |
| Bật mọi quy tắc cùng lúc | Hàng nghìn cảnh báo, bị tắt hết | Baseline, bánh cóc, thêm dần |
| Để cảnh báo sống mãi | Cảnh báo quan trọng chìm mất | Chặn hoặc tắt |
| Thông báo "check failed" trống không | Người gặp phải đi hỏi | Kèm lệnh sửa |
| Thiếu `fetch-depth: 0` | Không so được với `main` | Lấy đủ lịch sử cho job cần so |
| Không có đường ngoại lệ | Người ta tắt cả hàng rào | Nhãn hoặc file được review |
| OpenAPI viết tay, không khớp code | Hàng rào so tài liệu cũ | Test so tài liệu với ứng dụng |
| Format lại cả repo trong một PR tính năng | Không review được | Pull request riêng, `.git-blame-ignore-revs` |

---

## 💼 Câu hỏi phỏng vấn

**1. Bạn có nên đặt ngưỡng độ phủ 80% cho dự án không?**
<details><summary>Đáp án</summary>

Không đặt cho toàn dự án: dễ bị đối phó bằng test không assert, phạt người sửa nhỏ vì nợ cũ, và xóa code tốt có thể làm tỉ lệ giảm. Nên đo trên code mới hoặc đã đổi với ngưỡng vừa phải, có ngoại lệ, còn độ phủ chung chỉ theo dõi xu hướng. Để biết test có bắt được lỗi, dùng mutation testing cho phần quan trọng.
</details>

**2. Làm sao đưa phân tích tĩnh vào dự án cũ có hàng nghìn vi phạm?**
<details><summary>Đáp án</summary>

Đóng băng hiện trạng bằng baseline và chỉ chặn vi phạm mới; hoặc chỉ xét file và dòng đã đổi; hoặc dùng bánh cóc để con số chỉ được giảm. Chọn trước một ít quy tắc bắt lỗi thật, tắt quy tắc phong cách ít giá trị. Nợ cũ được sửa dần ở những nơi đang được chỉnh sửa.
</details>

**3. Tiêu chí nào quyết định một kiểm tra nên chặn hay chỉ cảnh báo?**
<details><summary>Đáp án</summary>

Độ tin cậy (ít báo nhầm), khả năng sửa nhanh với hướng dẫn rõ, và thiệt hại khi bỏ lọt so với chi phí chặn nhầm. Biên dịch, test, format, thay đổi phá vỡ API nên chặn. Độ phức tạp, trùng lặp cần phán đoán thì cảnh báo. Cảnh báo không ai xử lý thì nên nâng thành chặn hoặc tắt.
</details>

**4. Làm sao phát hiện thay đổi phá vỡ API trước khi merge?**
<details><summary>Đáp án</summary>

Lưu đặc tả OpenAPI trong repo, có test đảm bảo nó khớp với ứng dụng, rồi trong CI so đặc tả của nhánh với nhánh chính bằng công cụ như oasdiff và chặn các thay đổi phá vỡ. Có quy trình ngoại lệ do bên tiêu thụ duyệt. Với event thì dùng kiểm tra tương thích của Schema Registry; với các team nội bộ có thể thêm contract test.
</details>

**5. ArchUnit hoặc NetArchTest dùng để làm gì?**
<details><summary>Đáp án</summary>

Biến quy tắc kiến trúc thành test chạy trong CI: domain không phụ thuộc hạ tầng, không có vòng phụ thuộc giữa các module, controller không gọi thẳng repository. Vi phạm bị phát hiện ngay ở pull request thay vì sau nhiều tháng. Với dự án cũ có thể đóng băng các vi phạm hiện có.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Thêm Spotless hoặc `dotnet format` vào CI, kèm thông báo chứa lệnh sửa. Mở một pull request sai format để kiểm tra.
2. Viết ba test không có assert cho một lớp bất kỳ và xem độ phủ tăng bao nhiêu.

**Trung bình**
3. Chạy PIT hoặc Stryker.NET trên lớp ở bài 2; so điểm mutation với độ phủ dòng, rồi viết lại test cho tử tế.
4. Thêm `scripts/ratchet.py` với một quy tắc của riêng bạn (ví dụ đếm `TODO`, hoặc `Thread.sleep` trong test). Kiểm tra cả ba trường hợp: tăng, giữ nguyên, giảm.

**Nâng cao**
5. Xuất OpenAPI từ ứng dụng trong một test, so với file đã commit; thêm hàng rào oasdiff; thử bỏ trường, đổi kiểu, thêm trường bắt buộc vào request.
6. Lấy lịch sử 50 pull request gần nhất. Với mỗi hàng rào, ghi số lần đỏ, số lần là lỗi thật và thời gian chạy. Đề xuất giữ, sửa hay bỏ từng cái.

---

## 🔗 Tài liệu tham khảo

- [Spotless](https://github.com/diffplug/spotless) · [dotnet format](https://learn.microsoft.com/dotnet/core/tools/dotnet-format) · [.NET code analysis](https://learn.microsoft.com/dotnet/fundamentals/code-analysis/overview) · [Error Prone](https://errorprone.info/)
- Martin Fowler: [Test Coverage](https://martinfowler.com/bliki/TestCoverage.html) · [diff-cover](https://github.com/Bachmann1234/diff_cover)
- [PIT Mutation Testing](https://pitest.org/) · [Stryker.NET](https://stryker-mutator.io/docs/stryker-net/introduction/)
- [ArchUnit](https://www.archunit.org/) · [NetArchTest](https://github.com/BenMorris/NetArchTest) · [oasdiff](https://github.com/oasdiff/oasdiff)
- [SonarQube: Quality gates](https://docs.sonarsource.com/sonarqube-server/latest/quality-standards-administration/managing-quality-gates/introduction-to-quality-gates/)
- Liên quan trong repo: [SOLID](../07-csharp-core/03b-solid.md) · [Kafka bài 9: Schema](../10-kafka/09-schema-event-design.md)
