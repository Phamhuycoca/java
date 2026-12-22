# Bài 5: Build & test tự động ⭐

> Chuyên đề: CI/CD · [← Bài trước](04-github-actions-advanced.md) · [Roadmap](ROADMAP.md) · [Bài sau →](06-quality-gates.md)

> **Bối cảnh:** Sáng thứ Hai, `main` của bookstore đỏ dù cả cuối tuần không ai commit. Một project .NET khai báo `Version="8.*"`, thư viện vừa ra bản mới, và lần build sáng nay **không phải** là lần build hôm thứ Sáu. Cùng tuần, test "doanh thu hôm nay" của OrderService đỏ vào khoảng 0h đến 7h sáng rồi tự xanh lại. Cả team đã quen bấm *Re-run* cho tới khi xanh. Thói quen đó che mất một lỗi thật: test giữ kho đỏ một lần trong mười là do hai luồng cùng trừ tồn, và nó đã bán quá số sách trong đợt sale. Pipeline chỉ có giá trị khi hai điều này đúng: **cùng một commit luôn cho cùng một kết quả**, và **đỏ luôn có nghĩa là có lỗi**.

## 🎯 Mục tiêu

- Làm cho build **lặp lại được**: ghim công cụ, khóa phiên bản thư viện, kể cả thư viện bắc cầu.
- Tách **unit test** và **integration test** trong Maven và .NET; sắp thứ tự hợp lý.
- Chạy **Testcontainers** trong CI: nhanh, ổn định, không vướng giới hạn tải image.
- Xuất **báo cáo test** đọc được ngay trên trang kết quả.
- Chặn trường hợp **không có test nào chạy** mà pipeline vẫn xanh.
- Có quy trình cho **test chập chờn**, thay vì bấm chạy lại.

## 🧰 Chuẩn bị

- Test trong Spring: [Spring bài 13](../02-spring-boot/13-testing.md); trong .NET: [ASP.NET Core bài 13](../08-aspnet-core/13-testing.md). Bài này nói về việc chạy chúng trong pipeline, không dạy lại cách viết.
- Job, artifact, `!cancelled()` ở [bài 3](03-github-actions-core.md).

---

## 📚 Phần A: Build lặp lại được

### 1. Những gì có thể thay đổi mà bạn không commit gì

| Thứ thay đổi | Cách ghim (.NET) | Cách ghim (Java) |
|---|---|---|
| Công cụ build | `global.json` | Maven/Gradle **wrapper** |
| SDK / JDK | `global.json` | `setup-java`, toolchain |
| Thư viện trực tiếp | Phiên bản tường minh, Central Package Management | Phiên bản tường minh, BOM |
| Thư viện **bắc cầu** | `packages.lock.json` | Gradle dependency locking; Maven xem mục 3 |
| Base image | Digest ([bài 7](07-artifacts-versioning-release.md)) | Như trên |
| Runner | `ubuntu-24.04` thay vì `ubuntu-latest` | Như trên |

### 2. .NET

```json
// global.json
{
  "sdk": { "version": "10.0.100", "rollForward": "latestFeature" }
}
```

`rollForward` quyết định mức độ co giãn: `latestFeature` cho phép dùng bản 10.0.x mới hơn, `disable` đòi đúng bản đã ghi. Pipeline phát hành nên chặt hơn máy lập trình viên.

```xml
<!-- Directory.Build.props: áp dụng cho mọi project trong thư mục -->
<Project>
  <PropertyGroup>
    <RestorePackagesWithLockFile>true</RestorePackagesWithLockFile>
    <TreatWarningsAsErrors Condition="'$(CI)' == 'true'">true</TreatWarningsAsErrors>
    <ContinuousIntegrationBuild Condition="'$(CI)' == 'true'">true</ContinuousIntegrationBuild>
  </PropertyGroup>
</Project>
```

```xml
<!-- Directory.Packages.props: mọi phiên bản ở MỘT chỗ -->
<Project>
  <PropertyGroup>
    <ManagePackageVersionsCentrally>true</ManagePackageVersionsCentrally>
  </PropertyGroup>
  <ItemGroup>
    <PackageVersion Include="Npgsql.EntityFrameworkCore.PostgreSQL" Version="10.0.0" />
  </ItemGroup>
</Project>
```

- Commit `packages.lock.json`. Trên CI chạy `dotnet restore --locked-mode`: lock file không khớp với project thì **dừng**, thay vì âm thầm cập nhật.
- GitHub Actions tự đặt biến môi trường `CI=true`, nên hai điều kiện trên chỉ bật trong pipeline.
- `ContinuousIntegrationBuild` bỏ đường dẫn máy cá nhân ra khỏi file PDB, giúp kết quả giống nhau giữa các máy.

### 3. Java

**Maven** không có lock file. Bù lại, Maven không tự lấy bản mới nếu bạn không dùng khoảng phiên bản hay `SNAPSHOT`. Dùng Enforcer để cấm chúng:

```xml
<plugin>
  <artifactId>maven-enforcer-plugin</artifactId>
  <executions>
    <execution>
      <id>reproducible</id>
      <goals><goal>enforce</goal></goals>
      <configuration>
        <rules>
          <requireMavenVersion><version>[3.9,)</version></requireMavenVersion>
          <requireJavaVersion><version>[21,22)</version></requireJavaVersion>
          <requirePluginVersions/>
          <dependencyConvergence/>          <!-- báo lỗi khi hai thư viện kéo về hai phiên bản khác nhau -->
          <requireReleaseDeps>
            <message>Không dùng SNAPSHOT trên nhánh chính</message>
          </requireReleaseDeps>
        </rules>
      </configuration>
    </execution>
  </executions>
</plugin>
```

```xml
<properties>
  <!-- timestamp cố định: hai lần build cùng commit cho ra jar giống nhau từng byte -->
  <project.build.outputTimestamp>2026-01-01T00:00:00Z</project.build.outputTimestamp>
</properties>
```

`dependencyConvergence` khá nghiêm khắc với dự án cũ. Bật nó khi đã quản lý phiên bản qua BOM của Spring Boot, hoặc chạy ở mức cảnh báo trước.

**Gradle** khóa được cả thư viện bắc cầu:

```kotlin
dependencyLocking { lockAllConfigurations() }
// tạo hoặc cập nhật: ./gradlew dependencies --write-locks
```

Commit cả wrapper (`mvnw`, `.mvn/`, `gradlew`, `gradle/wrapper/`) để máy của bạn và CI dùng cùng một phiên bản.

### 4. Ghim rồi thì ai cập nhật?

Ghim mà không cập nhật là tích lũy lỗ hổng. Hãy để **Dependabot** hoặc **Renovate** mở pull request nâng phiên bản. Khi đó bản mới đi qua đúng pipeline như mọi thay đổi khác, và nếu hỏng thì đỏ ở **pull request của nó**, không phải ở `main` vào sáng thứ Hai.

```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: nuget
    directory: /services/inventory
    schedule: { interval: weekly }
    groups:
      minor-and-patch: { update-types: [minor, patch] }     # gộp lại, đỡ ngập pull request
  - package-ecosystem: maven
    directory: /services/order
    schedule: { interval: weekly }
    groups:
      minor-and-patch: { update-types: [minor, patch] }
  - package-ecosystem: github-actions
    directory: /
    schedule: { interval: weekly }
```

---

## 📚 Phần B: Tổ chức test

### 5. Nhanh trước, chậm sau

| | Unit | Integration |
|---|---|---|
| Phụ thuộc | Không | Database, broker thật (Testcontainers) |
| Thời gian mỗi test | Mili giây | Hàng trăm mili giây tới vài giây |
| Chạy khi | Mỗi lần lưu file, đầu pipeline | Trước khi gộp |
| Java | `*Test`, **Surefire**, pha `test` | `*IT`, **Failsafe**, pha `integration-test` + `verify` |
| .NET | Project `*.UnitTests` | Project `*.IntegrationTests` |

**Maven.** Parent của Spring Boot đã cấu hình sẵn Failsafe, chỉ cần khai báo:

```xml
<plugin>
  <artifactId>maven-failsafe-plugin</artifactId>
  <executions>
    <execution><goals><goal>integration-test</goal><goal>verify</goal></goals></execution>
  </executions>
</plugin>
<plugin>
  <artifactId>maven-surefire-plugin</artifactId>
  <configuration><skipTests>${skipUTs}</skipTests></configuration>
</plugin>
<!-- trong <properties>: <skipUTs>false</skipUTs> -->
```

| Lệnh | Chạy |
|---|---|
| `./mvnw test` | Chỉ unit test |
| `./mvnw verify` | Cả hai |
| `./mvnw verify -DskipUTs` | Chỉ integration test |
| `./mvnw verify -DskipITs` | Chỉ unit test, có đóng gói |

> Chạy `./mvnw integration-test` thay vì `verify` là một bẫy: Failsafe chỉ **đánh giá kết quả** ở goal `verify`. Dừng ở pha trước thì test đỏ mà build vẫn xanh.

**.NET.** Tách thành project riêng gọn hơn là lọc theo `Category`, vì mỗi project có đúng thư viện nó cần, và không thể quên gắn nhãn:

```bash
dotnet test tests/Inventory.UnitTests        -c Release --no-build
dotnet test tests/Inventory.IntegrationTests -c Release --no-build
```

> Từ .NET 10, `dotnet test` có hai chế độ: VSTest (mặc định, dùng `--logger`, `--filter`) và **Microsoft.Testing.Platform** (bật trong `global.json`, tham số khác). Ví dụ trong bài dùng VSTest. Nếu dự án của bạn đã chuyển, xem tài liệu của test framework để đổi tham số báo cáo.

### 6. Một job hay hai job?

Tách unit và integration thành hai job song song thì mỗi job phải checkout, cài công cụ và biên dịch lại. Với bước chuẩn bị 60 giây, hai job chỉ có lợi khi phần integration đủ dài.

- Tổng dưới khoảng 6 phút: **một job**, unit trước, integration sau.
- Dài hơn: hai job song song.
- Dài hơn nữa: chia integration test ra nhiều máy ([bài 14](14-monorepo-performance.md)).

### 7. Testcontainers trong CI

Runner `ubuntu-*` có sẵn Docker nên Testcontainers chạy được ngay. Bốn điều làm nó ổn định:

| Vấn đề | Cách xử lý |
|---|---|
| Mỗi lớp test dựng một container | Dùng chung một container cho cả bộ test, làm sạch dữ liệu giữa các test ([Kafka bài 13](../10-kafka/13-testing.md)) |
| Docker Hub giới hạn số lần tải theo IP; IP của runner lại dùng chung | Đăng nhập bằng `docker/login-action`, hoặc sao image về registry của bạn và đặt `TESTCONTAINERS_HUB_IMAGE_NAME_PREFIX` |
| `postgres:latest` | Ghim đúng phiên bản **đang chạy trên production** |
| Cổng cố định bị trùng | Luôn để Testcontainers cấp cổng ngẫu nhiên và hỏi lại |

Đăng nhập Docker Hub cần secret, mà pull request từ fork không có secret. Bọc điều kiện để những pull request đó vẫn chạy được bằng cách tải không đăng nhập.

---

## 📚 Phần C: Test chập chờn

### 8. Vì sao phải coi là nghiêm trọng

Một test đỏ ngẫu nhiên 1% nghe không đáng kể. Với 100 test như vậy trong bộ test, xác suất cả bộ xanh là 0,99¹⁰⁰ ≈ **37%**. Gần hai phần ba số lần chạy sẽ đỏ mà không có lỗi nào. Khi đó mọi người học được rằng đỏ là bình thường, và ngày có lỗi thật thì không ai nhìn.

### 9. Nguyên nhân hay gặp

| Nguyên nhân | Dấu hiệu | Cách sửa |
|---|---|---|
| `sleep` cố định | Đỏ khi runner chậm | Chờ theo điều kiện, có timeout |
| **Đồng hồ thật, múi giờ** | Đỏ vào giờ nhất định | Tiêm đồng hồ: `Clock` / `TimeProvider` |
| Phụ thuộc thứ tự chạy | Chạy riêng thì xanh | Mỗi test tự dựng dữ liệu; chạy thứ tự ngẫu nhiên để phát hiện |
| Dữ liệu dùng chung | Đỏ khi chạy song song | Khóa ngẫu nhiên, transaction rollback |
| Không có `ORDER BY` mà so danh sách | Đỏ hiếm hoi | Sắp xếp, hoặc so không theo thứ tự |
| Gọi mạng thật | Đỏ khi dịch vụ ngoài chậm | WireMock |
| **Lỗi đồng thời trong code thật** | Đỏ hiếm, không giải thích được | **Đây là lỗi sản phẩm. Sửa code** |

Test "doanh thu hôm nay" thuộc hàng thứ hai. Runner chạy giờ UTC, còn code tính ngày theo giờ Việt Nam. Từ 0h tới 7h sáng giờ Việt Nam, UTC vẫn đang ở **ngày hôm trước**:

```java
// ❌ phụ thuộc đồng hồ và múi giờ của máy chạy
LocalDate today = LocalDate.now();

// ✅ múi giờ nghiệp vụ tường minh, đồng hồ tiêm vào được
private static final ZoneId BUSINESS_ZONE = ZoneId.of("Asia/Ho_Chi_Minh");
LocalDate today = LocalDate.now(clock.withZone(BUSINESS_ZONE));

// test: Clock.fixed(Instant.parse("2026-12-21T18:30:00Z"), ZoneOffset.UTC)  → ngày 22/12 ở Việt Nam
```

```csharp
// ✅ TimeProvider; trong test dùng FakeTimeProvider (Microsoft.Extensions.TimeProvider.Testing)
var zone = TimeZoneInfo.FindSystemTimeZoneById("Asia/Ho_Chi_Minh");
var today = DateOnly.FromDateTime(TimeZoneInfo.ConvertTime(clock.GetUtcNow(), zone).DateTime);
```

Để ý: test đỏ đã chỉ đúng một lỗi **thật**. Server production cũng chạy UTC, nên báo cáo doanh thu buổi sáng sớm của khách cũng sai ngày.

### 10. Quy trình

```
phát hiện → ghi issue, gán người → cách ly trong ngày → sửa hoặc xóa trong 2 tuần
```

- **Phát hiện**: chạy lại *tự động* và **ghi lại** việc đã phải chạy lại. Surefire/Failsafe có `rerunFailingTestsCount`: test đỏ rồi xanh được đánh dấu *flaky* trong báo cáo.
- **Cách ly**: gắn nhãn (`@Tag("quarantine")`, `[Trait("Category", "Quarantine")]`), loại khỏi check bắt buộc, chạy riêng hằng đêm.
- **Có hạn**: test bị cách ly không bảo vệ gì cả. Quá hạn thì hoặc sửa, hoặc xóa và ghi rõ phần nào không còn được test.

Chạy lại tự động mà **không** ghi nhận thì chỉ là bấm *Re-run* bằng máy. Đó chính là cách lỗi bán quá số sách lọt qua.

---

## 💻 Ghép lại

### Script của từng service

```bash
#!/usr/bin/env bash
# services/order/scripts/ci.sh
set -euo pipefail
./mvnw -B -ntp verify \
  -Dsurefire.rerunFailingTestsCount=1 -Dfailsafe.rerunFailingTestsCount=1
```

```bash
#!/usr/bin/env bash
# services/inventory/scripts/ci.sh
set -euo pipefail
dotnet restore --locked-mode
dotnet build -c Release --no-restore

for project in tests/Inventory.UnitTests tests/Inventory.IntegrationTests; do
  dotnet test "$project" -c Release --no-build \
    --logger "junit;LogFilePath=$PWD/TestResults/{assembly}.xml"
done
```

Logger `junit` đến từ package `JunitXml.TestLogger` thêm vào các project test. Nhờ đó hai nhánh xuất **cùng một định dạng** và dùng chung một công cụ báo cáo.

### Báo cáo test trên trang kết quả

```python
#!/usr/bin/env python3
# scripts/test-summary.py: đọc báo cáo JUnit XML, in Markdown, chặn trường hợp không có test
import glob, os, sys
import xml.etree.ElementTree as ET

files = [f for pattern in sys.argv[1:] for f in glob.glob(pattern, recursive=True)]
total = skipped = 0
failed, flaky, slow = [], [], []

for path in files:
    for case in ET.parse(path).getroot().iter("testcase"):
        name = f"{case.get('classname', '')}.{case.get('name', '')}"
        total += 1
        slow.append((float(case.get("time") or 0), name))
        problem = next((c for c in case if c.tag in ("failure", "error")), None)
        if problem is not None:
            failed.append((name, (problem.get("message") or "").splitlines()[:1]))
        elif case.find("skipped") is not None:
            skipped += 1
        elif any(c.tag in ("flakyFailure", "flakyError") for c in case):
            flaky.append(name)                       # đỏ rồi xanh khi chạy lại

out = [f"### {'❌' if failed or not total else '✅'} {total} test, "
       f"{len(failed)} đỏ, {skipped} bỏ qua, {len(flaky)} chập chờn", ""]
out += [f"- ❌ `{n}`: {m[0] if m else ''}" for n, m in failed[:20]]
out += [f"- ⚠️ chập chờn: `{n}`" for n in flaky]
if slow:
    out += ["", "<details><summary>5 test chậm nhất</summary>", ""]
    out += [f"- {t:.1f}s `{n}`" for t, n in sorted(slow, reverse=True)[:5]]
    out += ["", "</details>"]

with open(os.environ.get("GITHUB_STEP_SUMMARY", os.devnull), "a", encoding="utf-8") as f:
    f.write("\n".join(out) + "\n")

print(f"{total} tests, {len(failed)} failed, {skipped} skipped, {len(flaky)} flaky")
for n in flaky:
    print(f"::warning title=Flaky test::{n}")
if total == 0:
    print("::error::Không tìm thấy test nào. Sai đường dẫn hoặc bộ lọc?")
    sys.exit(1)
```

Phần cuối đáng giá hơn vẻ ngoài của nó. Đổi tên lớp từ `*IT` sang `*IntegrationTests` là Failsafe không tìm thấy gì, và Maven vẫn báo **BUILD SUCCESS**. Test không chạy trông giống hệt test đã đạt.

### Trong reusable workflow ở bài 4

```yaml
      - run: bash scripts/ci.sh

      - name: Tóm tắt test
        if: ${{ !cancelled() }}
        working-directory: .                          # về gốc repo
        env:
          SERVICE_PATH: ${{ inputs.path }}
        run: |
          python3 scripts/test-summary.py \
            "$SERVICE_PATH/target/*-reports/TEST-*.xml" \
            "$SERVICE_PATH/TestResults/*.xml"
```

Script chỉ ghi file tóm tắt nên không cần thêm quyền, và chạy được với pull request từ fork. Các action báo cáo test trên chợ thường cần `checks: write`, thứ mà fork không có.

### Săn test chập chờn hằng đêm

```yaml
# .github/workflows/flaky-hunt.yml
name: flaky-hunt
on:
  schedule: [{ cron: '23 18 * * 1-5' }]        # 1:23 sáng giờ Việt Nam: đúng khung giờ hay lộ lỗi múi giờ
  workflow_dispatch:
permissions:
  contents: read
jobs:
  repeat:
    strategy:
      fail-fast: false
      matrix: { run: [1, 2, 3, 4, 5, 6, 7, 8, 9, 10] }
    runs-on: ubuntu-24.04
    timeout-minutes: 20
    defaults: { run: { shell: bash, working-directory: services/order } }
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-java@v6
        with: { distribution: temurin, java-version: '21', cache: maven }
      - run: ./mvnw -B -ntp verify -Dsurefire.runOrder=random      # KHÔNG chạy lại test đỏ: cần thấy nó
```

---

## 🛒 Áp dụng vào bookstore

| Vấn đề | Nguyên nhân gốc | Đã làm |
|---|---|---|
| `main` đỏ khi không ai commit | `Version="8.*"` | Central Package Management + lock file; Dependabot hằng tuần |
| Test đỏ lúc 0h–7h | Dùng ngày theo UTC | Tiêm đồng hồ, múi giờ tường minh; sửa luôn báo cáo production |
| Bấm *Re-run* theo thói quen | Không phân biệt được chập chờn với lỗi | Báo cáo đánh dấu flaky; mỗi test chập chờn một issue |
| Bán quá số sách | Test giữ kho đỏ 1/10 bị coi là chập chờn | Sửa bằng `UPDATE ... WHERE on_hand - reserved >= n` ([Kafka bài 17](../10-kafka/17-case-study-bookstore.md)) |
| Pipeline 22 phút | Mỗi lớp test dựng một PostgreSQL | Một container cho cả bộ: còn 7 phút |

(Số liệu minh họa.)

**Quy ước của team:**
1. Không dùng khoảng phiên bản, `*`, `latest` hay `SNAPSHOT` trên `main`.
2. Chạy lại một job đỏ thì phải để lại link issue. Không có issue thì không chạy lại.
3. Test bị cách ly có người chịu trách nhiệm và hạn hai tuần.
4. Lỗi nào lọt tới production thì bản sửa phải kèm một test đỏ trước khi sửa.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Khoảng phiên bản, `SNAPSHOT` | Build thay đổi dù không commit | Ghim, lock file, bot cập nhật |
| `dotnet restore` không có `--locked-mode` | Lock file bị sửa âm thầm | Bật trên CI |
| `mvn integration-test` | Test đỏ, build xanh | `mvn verify` |
| Không kiểm tra số test đã chạy | Xanh vì không có test nào | Chặn khi bằng 0 |
| Tự chạy lại mà không ghi nhận | Che lỗi đồng thời thật | Đánh dấu flaky, mở issue |
| Dùng `now()` trong code nghiệp vụ | Đỏ theo giờ, sai cả ở production | `Clock` / `TimeProvider` |
| Một container cho mỗi lớp test | Chậm gấp nhiều lần | Dùng chung container |
| H2 / SQLite thay PostgreSQL | Xanh ở test, đỏ ở production | Testcontainers đúng phiên bản |
| `-DskipTests` để "build cho nhanh" trong pipeline | Đẩy lên bản chưa test | Chỉ bỏ qua ở bước đóng gói khi **cùng commit** đã được test ở job trước |

---

## 💼 Câu hỏi phỏng vấn

**1. Làm sao để build lặp lại được?**
<details><summary>Đáp án</summary>

Ghim phiên bản công cụ (wrapper, `global.json`, JDK), phiên bản thư viện trực tiếp và bắc cầu (lock file, BOM, cấm khoảng phiên bản và SNAPSHOT), base image theo digest, và phiên bản runner. Bỏ các yếu tố thay đổi như timestamp hay đường dẫn máy. Dùng Dependabot hoặc Renovate để cập nhật có kiểm soát qua pull request.
</details>

**2. Surefire và Failsafe khác nhau thế nào?**
<details><summary>Đáp án</summary>

Surefire chạy unit test ở pha `test` và làm hỏng build ngay khi có test đỏ. Failsafe chạy integration test ở pha `integration-test` nhưng chỉ đánh giá kết quả ở goal `verify`, để pha `post-integration-test` kịp dọn môi trường. Vì vậy phải chạy `mvn verify`; dừng ở `integration-test` thì lỗi bị bỏ qua.
</details>

**3. Bạn xử lý test chập chờn thế nào?**
<details><summary>Đáp án</summary>

Coi như lỗi: ghi nhận tự động, mở issue có người phụ trách, cách ly khỏi check bắt buộc trong ngày, và sửa hoặc xóa trong thời hạn. Tìm nguyên nhân gốc: sleep, đồng hồ, thứ tự, dữ liệu chung, mạng, hoặc lỗi đồng thời thật trong code. Không chạy lại âm thầm, vì sẽ che lỗi thật và làm mất niềm tin vào pipeline.
</details>

**4. Pipeline xanh nhưng thật ra không test nào chạy. Vì sao có thể xảy ra?**
<details><summary>Đáp án</summary>

Tên lớp không khớp mẫu của Surefire/Failsafe, bộ lọc test gõ sai, project test không nằm trong solution, thiếu test adapter, hoặc bị bỏ qua bằng tham số. Nhiều công cụ coi "không có test" là thành công. Phòng bằng cách đếm số test từ báo cáo và cho pipeline đỏ khi bằng không, hoặc khi số lượng giảm bất thường.
</details>

**5. Service container hay Testcontainers trong CI?**
<details><summary>Đáp án</summary>

Testcontainers đặt hạ tầng trong code test nên chạy giống nhau ở máy và CI, cấp cổng ngẫu nhiên, vòng đời theo test; phù hợp cho test của ứng dụng Java và .NET. Service container khai báo trong YAML, hợp với các bước không nằm trong bộ test, như kiểm tra migration bằng script. Cả hai đều nên ghim đúng phiên bản production.
</details>

**6. Vì sao không dùng H2 hay SQLite trong bộ nhớ thay PostgreSQL cho nhanh?**
<details><summary>Đáp án</summary>

Khác cú pháp SQL, kiểu dữ liệu, cách khóa, mức cô lập và ràng buộc, nên test xanh không chứng minh được gì về production, nhất là với upsert, khóa dòng, JSONB, index một phần. Container PostgreSQL dùng chung cho cả bộ test chỉ mất vài giây khởi động nên lợi ích về tốc độ không đáng để đánh đổi.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Bật lock file cho một project .NET, hoặc Enforcer cho một project Maven. Sửa phiên bản một thư viện mà không cập nhật lock file và xem CI phản ứng.
2. Đổi tên một lớp `*IT` để Failsafe không nhận ra; xác nhận build vẫn xanh. Thêm `test-summary.py` và xác nhận nó đỏ khi không còn test nào.

**Trung bình**
3. Tách unit và integration test cho một service; đo thời gian khi chạy một job và khi chạy hai job song song.
4. Viết test cho hàm "doanh thu hôm nay" với đồng hồ cố định ở 18:30 UTC. Chạy với code cũ để thấy đỏ, rồi sửa.

**Nâng cao**
5. Viết một test chứng minh lỗi bán quá số tồn khi hai luồng cùng giữ kho. Test phải đỏ **ổn định** với code sai, không phải một lần trong mười (gợi ý: `CountDownLatch` / `Barrier`, nhiều luồng, lặp lại).
6. Mở rộng `test-summary.py` để so số test với lần chạy gần nhất trên `main` (lưu bằng artifact hoặc cache) và cảnh báo khi giảm hơn 5%.

---

## 🔗 Tài liệu tham khảo

- [Reproducible Builds](https://reproducible-builds.org/) · [Maven: Configuring for Reproducible Builds](https://maven.apache.org/guides/mini/guide-reproducible-builds.html)
- [NuGet: Lock file](https://learn.microsoft.com/nuget/consume-packages/package-references-in-project-files#locking-dependencies) · [Central Package Management](https://learn.microsoft.com/nuget/consume-packages/central-package-management) · [global.json](https://learn.microsoft.com/dotnet/core/tools/global-json)
- [Maven Failsafe Plugin](https://maven.apache.org/surefire/maven-failsafe-plugin/) · [Surefire: Rerun failing tests](https://maven.apache.org/surefire/maven-surefire-plugin/examples/rerun-failing-tests.html)
- Martin Fowler: [Eradicating Non-Determinism in Tests](https://martinfowler.com/articles/nonDeterminism.html) · Google: [Flaky Tests at Google](https://testing.googleblog.com/2016/05/flaky-tests-at-google-and-how-we.html)
- [Testcontainers](https://testcontainers.com/) · [Dependabot](https://docs.github.com/en/code-security/dependabot) · [Renovate](https://docs.renovatebot.com/)
- Liên quan trong repo: [Spring bài 13: Testing](../02-spring-boot/13-testing.md) · [ASP.NET Core bài 13: Testing](../08-aspnet-core/13-testing.md) · [Kafka bài 13: Kiểm thử](../10-kafka/13-testing.md)
