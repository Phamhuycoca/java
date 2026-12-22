# Bài 1: CI/CD là gì, và để làm gì ⭐

> Chuyên đề: CI/CD · [Roadmap](ROADMAP.md) · [Bài sau →](02-git-pull-request.md)

> **Bối cảnh:** Bookstore phát hành hai tuần một lần, tối thứ Năm. Sáu lập trình viên gộp nhánh vào chiều hôm đó, sửa xung đột tới 20h. Một người build file jar **trên laptop của mình**, copy lên server qua SSH, rồi chạy script SQL theo một trang wiki 23 bước. Lần gần nhất, họ quên bước 14 (tạo index), laptop đang ở nhánh cũ hơn một commit, và trang thanh toán lỗi suốt 50 phút. Muốn quay lui thì phải tìm lại file jar cũ, mà không ai nhớ nó nằm ở đâu. Phản ứng của team là phát hành **ít hơn**: mỗi tháng một lần, thêm một buổi kiểm tra tay. Mỗi lần phát hành thành ra lớn hơn, khó hơn và hỏng nhiều hơn. Bài này giải thích vì sao hướng ngược lại mới đúng, và CI/CD gồm những gì.

## 🎯 Mục tiêu

- Phân biệt **continuous integration**, **continuous delivery** và **continuous deployment**.
- Giải thích vì sao **thay đổi nhỏ, phát hành thường xuyên** lại an toàn hơn.
- Kể các **chặng** của một pipeline và thứ tự hợp lý của chúng.
- Hiểu nguyên tắc **build một lần, deploy nhiều nơi**.
- Đọc được các **chỉ số DORA** và dùng chúng để thấy vấn đề, không phải để xếp hạng.
- Biết CI/CD **không** giải quyết được điều gì.

## 🧰 Chuẩn bị

- Git cơ bản, một dự án Spring Boot hoặc ASP.NET Core có vài test.
- Nên đọc lướt [Spring bài 16](../02-spring-boot/16-ci-cd.md) hoặc [ASP.NET Core bài 15](../08-aspnet-core/15-container-cicd.md) để có hình dung về một workflow thật.

---

## 📚 Lý thuyết

### 1. Ba khái niệm hay bị gộp làm một

| | Nghĩa là | Câu hỏi để tự kiểm tra |
|---|---|---|
| **Continuous integration (CI)** | Mọi người gộp code vào nhánh chính **ít nhất mỗi ngày**; mỗi lần gộp đều được build và test tự động | Code của bạn đã nằm ngoài `main` bao lâu? |
| **Continuous delivery** | `main` **luôn ở trạng thái phát hành được**; đưa lên production là một quyết định, bấm nút là xong | Ngay bây giờ phát hành được không? |
| **Continuous deployment** | Mọi commit vượt qua pipeline **tự động** lên production, không ai bấm nút | Có bước người duyệt nào không? |

```
commit → build → test → [artifact] → staging → test chấp nhận ─┬─ người bấm nút ─▶ production   (delivery)
└──────── CI ────────┘                                         └─ tự động ───────▶ production   (deployment)
```

Hai hiểu lầm thường gặp:
- **"Có Jenkins/GitHub Actions là có CI."** CI là **thói quen của người**: gộp thường xuyên. Một nhánh sống ba tuần, dù mỗi push đều chạy test, vẫn chưa hề được *tích hợp*.
- **"Continuous deployment là đích đến."** Không bắt buộc. Nhiều sản phẩm cần người quyết định thời điểm phát hành. Còn delivery thì gần như ai cũng nên có, vì nó cho bạn **khả năng** phát hành khi cần, ví dụ lúc vá lỗ hổng bảo mật.

### 2. Vì sao phát hành thường xuyên lại an toàn hơn?

| | 1 lần phát hành, 60 thay đổi | 30 lần phát hành, mỗi lần 2 thay đổi |
|---|---|---|
| Khi có lỗi, nghi phạm là | 60 thay đổi của 6 người | 2 thay đổi, người viết còn nhớ rõ |
| Quay lui | Mất cả 59 thay đổi tốt | Mất 1 thay đổi tốt |
| Tương tác giữa các thay đổi | Khó lường | Ít |
| Quy trình phát hành | Hiếm khi chạy nên luôn thiếu bước | Chạy mỗi ngày nên đã trơn tru |

Rủi ro của một lần phát hành tăng nhanh hơn số thay đổi trong đó. Khi phát hành **đau**, cách chữa là làm nó **thường xuyên hơn** với phần nhỏ hơn, cho tới khi những bước đau bị buộc phải tự động hóa. Bookstore đã làm ngược lại.

### 3. Các chặng của một pipeline

```
 ┌─ nhanh, rẻ ──────────────────────────────────────────────────── chậm, đắt ─┐
 format/lint → biên dịch → unit test → integration test → image, quét → staging → smoke test → production → theo dõi
   giây         < 1 ph       1–2 ph        3–6 ph           1–3 ph                                      
```

Nguyên tắc sắp xếp:
1. **Hỏng nhanh.** Việc nhanh và hay bắt được lỗi đặt trước. Không ai nên chờ 8 phút để biết mình thiếu dấu chấm phẩy.
2. **Chạy song song** những gì độc lập với nhau.
3. **Đèn đỏ phải có nghĩa là lỗi.** Test lúc xanh lúc đỏ dạy mọi người bấm "chạy lại" mà không đọc ([bài 5](05-build-test.md)).
4. **Tự động từ đầu tới cuối**: chỗ duy nhất có người là *quyết định*, không phải *thao tác*.

Mốc tham khảo: phản hồi cho một pull request nên **dưới 10 phút**. Lâu hơn thì người ta chuyển sang việc khác, và sửa lỗi trở thành phải nhớ lại từ đầu.

### 4. Build một lần, deploy nhiều nơi

Sai lầm phổ biến là build lại cho từng môi trường:

```
❌ main ─build─▶ jar A ─▶ staging (test ở đây)
   main ─build─▶ jar B ─▶ production       ← jar B CHƯA AI TEST

✅ main ─build─▶ image @sha256:9f2c… ─▶ staging ─▶ production       ← đúng thứ đã test
                     (cấu hình khác nhau nằm NGOÀI image)
```

Cùng một commit vẫn có thể cho ra hai kết quả khác nhau: thư viện vừa ra bản vá, base image vừa đổi, phiên bản JDK trên runner khác. Vì vậy artifact phải **bất biến** và được nhận diện bằng digest ([bài 7](07-artifacts-versioning-release.md)). Cấu hình đi vào từ bên ngoài: biến môi trường, ConfigMap, Secret ([bài 9](09-environments-deployment.md)).

Suy ra: **không** có image `bookstore-staging` và `bookstore-production`.

### 5. Mọi thứ cần để phát hành đều nằm trong Git

| Trong Git | Không nằm trong Git |
|---|---|
| Code, test | Mật khẩu, khóa (dùng kho bí mật, [bài 8](08-pipeline-security.md)) |
| Dockerfile, workflow của pipeline | Artifact đã build (dùng registry) |
| Migration database | |
| Manifest Kubernetes, cấu hình từng môi trường | |

Trang wiki 23 bước của bookstore là một chương trình viết bằng tiếng Việt, chạy bằng con người, không có test. Chuyển nó thành code thì nó được review, có lịch sử, và chạy giống nhau mọi lần.

### 6. Chỉ số DORA

Nghiên cứu DORA nhiều năm dùng các chỉ số sau để mô tả năng lực phát hành phần mềm:

| Chỉ số | Hỏi rằng | Nhóm |
|---|---|---|
| **Deployment frequency** | Bao lâu phát hành một lần? | Tốc độ |
| **Change lead time** | Từ lúc commit tới lúc chạy trên production mất bao lâu? | Tốc độ |
| **Change fail rate** | Bao nhiêu phần trăm lần phát hành gây lỗi, phải sửa gấp hoặc quay lui? | Ổn định |
| **Failed deployment recovery time** | Phát hành hỏng thì bao lâu khôi phục được? | Ổn định |

(Các báo cáo gần đây có thêm **rework rate**: tỉ lệ lần phát hành ngoài kế hoạch để sửa lỗi người dùng gặp.)

Phát hiện đáng nhớ nhất: tốc độ và ổn định **không đánh đổi nhau**. Các team tốt thường tốt ở cả hai, vì cùng những thói quen (thay đổi nhỏ, tự động hóa, test) cải thiện cả hai phía.

Cách dùng sai: đặt mục tiêu "tăng deployment frequency lên gấp đôi", hoặc so sánh giữa các team. Người ta sẽ tách một thay đổi thành ba lần phát hành rỗng. Hãy dùng để so **một team với chính nó** theo thời gian ([bài 15](15-metrics-operations.md)).

### 7. CI/CD không giải quyết được gì?

- **Không có test tốt**: pipeline xanh chỉ có nghĩa là "biên dịch được". Tự động hóa phát hành mà không có test là phát hành lỗi nhanh hơn.
- **Kiến trúc dính chặt**: năm service phải phát hành cùng lúc, đúng thứ tự, thì công cụ nào cũng khó.
- **Không quan sát được production**: không có metric và cảnh báo thì không biết lần phát hành vừa rồi tốt hay xấu.
- **Văn hóa đổ lỗi**: mỗi sự cố thêm một chữ ký phê duyệt, pipeline sẽ chậm dần về lại hai tuần một lần.

---

## 💻 Pipeline nhỏ nhất có ích

Trước khi viết YAML, hãy có **một lệnh** chạy được mọi kiểm tra trên máy của bạn. CI chỉ gọi lại lệnh đó. Nhờ vậy lỗi trên CI tái hiện được ở máy, và đổi công cụ CI sau này cũng dễ.

**.NET** (`scripts/ci.sh`)

```bash
#!/usr/bin/env bash
set -euo pipefail                       # dừng ngay khi một lệnh lỗi

dotnet restore --locked-mode            # đúng các phiên bản trong packages.lock.json
dotnet format --verify-no-changes --no-restore
dotnet build -c Release --no-restore
dotnet test  -c Release --no-build --logger trx
```

**Java** (`scripts/ci.sh`)

```bash
#!/usr/bin/env bash
set -euo pipefail

./mvnw -B -ntp spotless:check           # -B: không hỏi, -ntp: không in tiến độ tải
./mvnw -B -ntp verify                   # biên dịch, unit test, đóng gói, integration test
```

> `--locked-mode` cần file `packages.lock.json` (bật bằng `RestorePackagesWithLockFile`), và `spotless:check` cần plugin Spotless trong `pom.xml`. Cách cài ở [bài 5](05-build-test.md) và [bài 6](06-quality-gates.md); chưa có thì tạm bỏ hai dòng này.

**Workflow** (`.github/workflows/ci.yml`)

```yaml
name: ci
on:
  pull_request:
  push:
    branches: [main]

permissions:
  contents: read                        # token chỉ đọc code

jobs:
  verify:
    runs-on: ubuntu-latest
    timeout-minutes: 15                 # mặc định là 6 giờ: test treo sẽ đốt cả buổi
    steps:
      - uses: actions/checkout@v7

      # .NET
      - uses: actions/setup-dotnet@v6
        with: { global-json-file: global.json }

      # Java: thay bước trên bằng
      # - uses: actions/setup-java@v6
      #   with: { distribution: temurin, java-version: '21', cache: maven }

      - run: bash scripts/ci.sh
```

Từng dòng của file này được giải thích ở [bài 3](03-github-actions-core.md). Điều quan trọng lúc này là nó **ngắn**: logic nằm trong script, không nằm trong YAML.

### Đọc lead time từ Git

Chưa cần công cụ nào để bắt đầu đo. Nếu mỗi lần phát hành có một tag:

```bash
# Với mỗi commit nằm giữa hai lần phát hành: từ lúc commit tới lúc phát hành mất mấy giờ?
prev=v1.8.0; cur=v1.9.0
released=$(git log -1 --format=%ct "$cur")          # giả định gắn tag ngay lúc phát hành
git log --no-merges --format='%ct %h %s' "$prev..$cur" |
  awk -v r="$released" '{ h=(r-$1)/3600; $1=""; printf "%6.1f giờ %s\n", h, $0 }' | sort -rn
```

Dòng đầu tiên thường gây ngạc nhiên: có thay đổi nằm chờ hai tuần chỉ vì chưa tới ngày phát hành.

---

## 🛒 Áp dụng vào bookstore

**Điểm xuất phát, đo trong ba tháng gần nhất** (số liệu minh họa):

| Chỉ số | Hiện tại | Nguyên nhân chính |
|---|---|---|
| Deployment frequency | 1 lần / 2 tuần | Phát hành đau nên né |
| Change lead time (trung vị) | 9 ngày | Chờ ngày phát hành, không phải chờ viết code |
| Change fail rate | 3/7 lần | Bước tay, nhánh sống lâu |
| Recovery time | 50 phút – 4 giờ | Không có artifact cũ để quay lại |

**Đi từng bước, mỗi bước tự nó đã có ích:**

| Bước | Việc | Chữa được gì | Bài |
|---|---|---|---|
| 1 | Pipeline build + test cho mọi pull request | Lỗi biên dịch, "trên máy tôi chạy được" | 3, 5 |
| 2 | Nhánh ngắn ngày, gộp mỗi ngày, bảo vệ `main` | Buổi chiều thứ Năm sửa xung đột | 2 |
| 3 | Image bất biến trong registry | Build trên laptop; quay lui không có gì để quay | 7 |
| 4 | Migration chạy tự động, có thứ tự | Quên bước 14 | 10 |
| 5 | Deploy staging tự động, production bấm nút | Trang wiki 23 bước | 9 |
| 6 | Canary, tự động quay lui | Lỗi chạm mọi khách hàng cùng lúc | 11, 12 |

Bước 3 đáng làm sớm dù chưa có gì tự động ở phía deploy: chỉ cần **tìm lại được bản cũ** đã rút thời gian khôi phục từ hàng giờ xuống vài phút.

Điều **không** nên làm: dừng mọi việc ba tháng để xây một pipeline hoàn hảo. Đó lại là một lần phát hành lớn.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Coi có công cụ CI là đã làm CI | Nhánh sống lâu, xung đột vẫn dồn lại | Gộp vào `main` mỗi ngày |
| Build lại cho từng môi trường | Bản chạy production chưa từng được test | Một artifact, quảng bá qua các môi trường |
| Logic nằm hết trong YAML | Không chạy được ở máy, khó gỡ lỗi | Script trong repo, YAML chỉ gọi |
| Pipeline 30 phút | Mọi người bỏ qua kết quả | Hỏng nhanh, song song, dưới 10 phút cho PR |
| Để `main` đỏ qua đêm | Cả team không phát hành được, lỗi chồng lỗi | Đỏ là việc ưu tiên số một: sửa ngay hoặc revert |
| Mỗi sự cố thêm một bước duyệt tay | Phát hành chậm lại, gói thay đổi to ra | Thêm **kiểm tra tự động** cho đúng lỗi đó |
| Dùng chỉ số DORA để so các team | Số đẹp, thực tế không đổi | So với chính mình theo thời gian |
| Không đặt `timeout-minutes` | Job treo chạy tới 6 giờ | Luôn đặt giới hạn |

---

## 💼 Câu hỏi phỏng vấn

**1. Phân biệt continuous integration, continuous delivery và continuous deployment.**
<details><summary>Đáp án</summary>

Continuous integration: mọi người gộp code vào nhánh chính ít nhất mỗi ngày và mỗi lần gộp được build, test tự động. Continuous delivery: nhánh chính luôn ở trạng thái phát hành được, việc phát hành chỉ còn là một quyết định. Continuous deployment: mọi thay đổi vượt qua pipeline tự động lên production, không có bước người bấm. Cái sau bao gồm cái trước.
</details>

**2. Vì sao phát hành thường xuyên lại giảm rủi ro?**
<details><summary>Đáp án</summary>

Mỗi lần phát hành chứa ít thay đổi, nên khi có lỗi thì dễ tìm nguyên nhân, dễ quay lui và ít tương tác bất ngờ. Quy trình được chạy thường xuyên nên phải tự động và đáng tin. Người viết còn nhớ thay đổi của mình. Dồn nhiều thay đổi vào một lần thì mọi điểm này đều đảo ngược.
</details>

**3. "Build một lần, deploy nhiều nơi" nghĩa là gì, vì sao quan trọng?**
<details><summary>Đáp án</summary>

Chỉ tạo artifact một lần từ một commit, rồi đưa đúng artifact đó qua staging và production; khác biệt giữa các môi trường nằm ở cấu hình bên ngoài. Nếu build lại, artifact trên production có thể khác bản đã test do phiên bản thư viện, base image hoặc công cụ thay đổi. Nhận diện bằng digest để chứng minh hai nơi chạy cùng một thứ.
</details>

**4. Các chỉ số DORA là gì? Dùng sai thế nào?**
<details><summary>Đáp án</summary>

Deployment frequency, change lead time, change fail rate và failed deployment recovery time; hai cái đầu đo tốc độ, hai cái sau đo độ ổn định. Dùng sai khi biến thành chỉ tiêu hoặc dùng để xếp hạng các team, vì dễ bị làm đẹp số liệu và mỗi hệ thống có bối cảnh khác nhau. Nên theo dõi xu hướng của một team và dùng để tìm nút thắt.
</details>

**5. Bạn sắp xếp các bước trong pipeline theo nguyên tắc nào?**
<details><summary>Đáp án</summary>

Việc nhanh, rẻ và hay bắt lỗi đặt trước: format, biên dịch, unit test, rồi integration test, build image, quét, deploy staging. Việc độc lập chạy song song. Artifact chỉ tạo một lần. Kết quả đỏ phải đáng tin, và phản hồi cho pull request nên trong khoảng 10 phút.
</details>

**6. Team có pipeline xanh mà production vẫn hay lỗi. Bạn xem ở đâu?**
<details><summary>Đáp án</summary>

Test kiểm tra điều gì, có chạy với database và phụ thuộc thật không; artifact trên production có đúng là bản đã test không; cấu hình và dữ liệu giữa staging và production khác nhau ra sao; thay đổi database có tương thích ngược không; kích thước mỗi lần phát hành; và có cách phát hiện sớm như smoke test, canary, cảnh báo không. Phân loại các sự cố gần đây theo nguyên nhân rồi bổ sung kiểm tra cho loại hay gặp nhất.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Viết `scripts/ci.sh` cho một dự án của bạn và thêm workflow gọi nó. Cố tình làm hỏng một test, mở pull request và xem kết quả.
2. Vẽ quy trình phát hành hiện tại của team bạn. Đánh dấu mỗi bước là *tự động*, *thao tác tay* hay *quyết định*.

**Trung bình**
3. Chạy script đọc lead time cho ba lần phát hành gần nhất. Phần lớn thời gian là viết code, chờ review hay chờ phát hành?
4. Build cùng một commit hai lần, cách nhau vài phút, rồi so digest của hai image. Tìm lý do chúng khác nhau (gợi ý: timestamp, base image, thứ tự file).

**Nâng cao**
5. Lấy năm sự cố gần nhất của team (hoặc năm sự cố từ các bản phân tích sự cố công khai). Với mỗi sự cố, chỉ ra bước nào trong pipeline có thể đã chặn được, và bước nào **không** chặn được dù làm tốt tới đâu.
6. Lập lộ trình CI/CD sáu bước cho một hệ thống đang phát hành thủ công. Mỗi bước dài tối đa một tuần, tự nó có ích, và có một con số cho biết đã thành công.

---

## 🔗 Tài liệu tham khảo

- Martin Fowler: [Continuous Integration](https://martinfowler.com/articles/continuousIntegration.html) · [Continuous Delivery](https://martinfowler.com/bliki/ContinuousDelivery.html) · [Frequency reduces difficulty](https://martinfowler.com/bliki/FrequencyReducesDifficulty.html)
- [DORA: Software delivery performance metrics](https://dora.dev/guides/dora-metrics-four-keys/) · [DORA capabilities](https://dora.dev/capabilities/)
- [The Twelve-Factor App: Build, release, run](https://12factor.net/build-release-run)
- Jez Humble, David Farley: *Continuous Delivery* (Addison-Wesley, 2010), chương 1 và 5
- Nicole Forsgren, Jez Humble, Gene Kim: *Accelerate* (IT Revolution, 2018)
- Liên quan trong repo: [Spring bài 16: CI/CD](../02-spring-boot/16-ci-cd.md) · [ASP.NET Core bài 15: Container & CI/CD](../08-aspnet-core/15-container-cicd.md)
