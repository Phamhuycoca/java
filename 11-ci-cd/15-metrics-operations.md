# Bài 15: Đo lường & vận hành pipeline 🔴

> Chuyên đề: CI/CD · [← Bài trước](14-monorepo-performance.md) · [Roadmap](ROADMAP.md) · [Bài sau →](16-case-study-bookstore.md)

> **Bối cảnh:** 15h ngày 20/12, trang bookstore có lỗi thanh toán. Cách sửa chỉ một dòng, và đã có sau 10 phút. Rồi nhà cung cấp CI gặp sự cố, pipeline đứng yên, và **không ai còn biết cách deploy mà không có nó**: người viết script cuối cùng đã nghỉ, tài khoản truy cập khẩn cấp hết hạn từ tháng 8. Bản sửa một dòng lên production sau 3 giờ. Trong buổi họp sau sự cố, giám đốc hỏi: "CI/CD của chúng ta có tốt lên so với năm ngoái không?". Có người nói có, vì giờ deploy tự động. Có người nói không, vì hay đỏ. Không ai có con số nào. Pipeline đã trở thành một hệ thống production, nhưng chưa ai vận hành nó như một hệ thống production.

## 🎯 Mục tiêu

- Tính các **chỉ số DORA** từ dữ liệu có sẵn trong Git, không cần mua công cụ.
- Theo dõi **sức khỏe pipeline**: thời gian, tỉ lệ đỏ, thời gian `main` hỏng.
- **Đánh dấu deploy** lên biểu đồ để nối sự cố với thay đổi.
- Có quy trình **hotfix**, **đóng băng phát hành**, và **deploy khi CI ngừng hoạt động**.
- Giao pipeline cho một người chịu trách nhiệm, với việc bảo trì định kỳ.
- Dùng số liệu để cải tiến, tránh biến nó thành chỉ tiêu.

## 🧰 Chuẩn bị

- Bốn chỉ số ở [bài 1](01-ci-cd-fundamentals.md), repo cấu hình ở [bài 12](12-gitops-promotion.md), đường găng ở [bài 14](14-monorepo-performance.md).

---

## 📚 Lý thuyết

### 1. DORA, tính từ Git

Với GitOps, repo cấu hình đã ghi lại mọi lần deploy production: khi nào, từ commit nào tới commit nào. Ghép với repo code là đủ:

| Chỉ số | Cách tính | Điểm cần thống nhất trước |
|---|---|---|
| Deployment frequency | Số commit chạm vào `envs/production/release/` | Quay lui có tính là một lần deploy không? (Ở đây: không) |
| Change lead time | Với mỗi commit code trong lần deploy: giờ deploy − giờ commit. Lấy **trung vị** | Tính từ lúc nào |
| Change fail rate | Số lần deploy bị quay lui hoặc phải sửa gấp / tổng số lần deploy | Thế nào là "sửa gấp" |
| Recovery time | Từ lần deploy hỏng tới lần deploy khôi phục | |

Hai lưu ý để số liệu có nghĩa:
- **Gộp bằng squash thì ngày của commit là ngày merge**, nên con số tính được là "từ merge tới production". Thời gian chờ review nằm ngoài. Muốn tính cả phần đó thì lấy thời điểm commit đầu tiên của pull request qua API.
- **Định nghĩa quan trọng hơn độ chính xác.** Chọn một định nghĩa, viết ra, và giữ nguyên. Bạn cần xu hướng, và xu hướng chỉ có nghĩa khi cách đo không đổi.

Lần sửa tới (không quay lui) không tự lộ ra trong Git. Thỏa thuận một dòng ở cuối commit quảng bá:

```
order-service: 41ab99c0 lên production

Fixes-Deploy: 9f2c1ab4
```

### 2. Sức khỏe của chính pipeline

| Chỉ số | Vì sao |
|---|---|
| Thời gian pull request: trung vị, **p90** | p90 là thứ người ta nhớ |
| Tỉ lệ chạy trên `main` đỏ | Trên 10% là hàng rào ở pull request đang bỏ lọt |
| **Tổng thời gian `main` đỏ** mỗi tuần | Lúc đó cả team không phát hành được |
| Tỉ lệ chạy lại rồi xanh | Thước đo trực tiếp của test chập chờn |
| Thời gian chờ runner | Thiếu tài nguyên |
| Chi phí theo workflow | Thường 2 workflow chiếm phần lớn |

Tách **đỏ vì code sai** khỏi **đỏ vì hạ tầng**. Loại đầu là pipeline đang làm đúng việc. Loại sau là lỗi của pipeline, và mỗi lần xảy ra đều bào mòn niềm tin.

### 3. Nối deploy với production

Câu hỏi đầu tiên trong mọi sự cố là "có gì vừa thay đổi?". Trả lời nó bằng một đường kẻ dọc trên biểu đồ:

```
lỗi 5xx  │                    ╭──────
         │────────────────────╯
         └────────────┊───────┊──────▶
              order 9f2c   inventory 77de      ← thủ phạm hiện ra ngay
```

Hai cách bổ sung cho nhau:
- **Annotation**: gửi sự kiện tới Grafana ở cuối bước deploy.
- **Metric phiên bản**: mỗi pod công bố `app_info{version="9f2c1ab4"} 1`. Prometheus cho biết chính xác phiên bản nào chạy vào lúc nào, kể cả lúc hai bản cùng chạy, và **không phụ thuộc** vào việc pipeline có nhớ gửi annotation không.

Ghi cả thay đổi feature flag. Một lần bật flag là một lần release, và dễ bị quên nhất ([bài 11](11-deployment-strategies.md)).

### 4. Hotfix

**Đường đi của hotfix là đường đi bình thường**, chỉ có người chờ sẵn ở từng bước. Một "đường tắt khẩn cấp" bỏ qua test là đường ít được dùng nhất, chạy đúng lúc mọi người căng thẳng nhất.

Nếu pipeline thường quá chậm cho hotfix thì vấn đề nằm ở pipeline thường. 15 phút từ merge tới production là đủ nhanh cho hầu hết sự cố, và quay lui thì còn nhanh hơn. Vì vậy thứ tự luôn là:

1. Quay lui, hoặc tắt flag. Khách hết bị ảnh hưởng.
2. Sửa cho đúng, có test tái hiện lỗi, qua pipeline.

Được phép bỏ qua thứ gì? Có thể: chờ "ngấm" ở staging, tăng dần canary chậm. Không thể: build từ CI, test, smoke test, ghi lại.

### 5. Đóng băng phát hành

Ngừng deploy trong đợt sale nghe an toàn, nhưng cái giá là thay đổi dồn lại, và ngày mở băng thành ngày rủi ro nhất năm. Nếu cần đóng băng:

- **Ngắn và có lý do cụ thể**: "từ 0h đến 24h ngày 12/12", không phải "tháng 12".
- **Chỉ chặn production.** Merge, build và staging vẫn chạy.
- **Tự động**, do pipeline kiểm tra, không phải một tin nhắn mà ai đó không đọc.
- **Có cửa cho hotfix**, ghi lại lý do.
- **Mở băng từ từ**: phát hành từng service, không phải tất cả vào sáng hôm sau.

Một cách tốt hơn là **ngân sách lỗi** (error budget): service vẫn đạt mục tiêu độ tin cậy thì cứ phát hành; vượt ngân sách thì tạm dừng tính năng mới để sửa. Quy tắc dựa vào tình trạng thật, không dựa vào ngày trên lịch.

### 6. Khi chính CI/CD ngừng hoạt động

Danh sách phụ thuộc của một lần deploy: GitHub, runner, registry, kho gói, nhà cung cấp danh tính, cloud API. Mỗi thứ đều sẽ có ngày hỏng.

| Đã chuẩn bị | Để |
|---|---|
| Deploy là **script** trong repo ([bài 13](13-gitlab-jenkins.md)) | Chạy được từ máy khác khi CI hỏng |
| Tài khoản khẩn cấp (break-glass): quyền thấp nhất đủ dùng, khóa trong két, có cảnh báo khi được dùng | Vào được khi SSO hỏng |
| Bản sao Git ở nơi thứ hai, cập nhật tự động | Có code và cấu hình |
| Image của các bản gần nhất trong registry thứ hai | Quay lui được khi registry chính hỏng |
| **Diễn tập mỗi quý**, bởi người **không** viết ra nó | Biết rằng những dòng trên là thật |

Với GitOps, Argo CD vẫn giữ cluster chạy đúng khi GitHub hỏng; chỉ là không nhận được thay đổi mới. Quay lui bằng Argo Rollouts hoặc `kubectl` vẫn làm được.

Dùng quy trình khẩn cấp xong: đưa mọi thay đổi về Git, thu hồi và cấp lại tài khoản, ghi biên bản.

### 7. Pipeline là một sản phẩm

Nó cần **chủ sở hữu**, dù chỉ là một người dành 10% thời gian. Không có chủ thì ai cũng thêm bước, không ai bớt.

| Nhịp | Việc |
|---|---|
| Hằng ngày | `main` có xanh không? |
| Hằng tuần | Test chập chờn mới, workflow chậm nhất, pull request nâng phiên bản action |
| Hằng tháng | Diễn tập quay lui; xem chi phí; dọn registry |
| Hằng quý | Rà soát secret, quyền ([bài 8](08-pipeline-security.md)) và từng hàng rào ([bài 6](06-quality-gates.md)); diễn tập khi CI hỏng |
| Khi có thông báo | Runner đổi hệ điều hành, action ngừng hỗ trợ, chứng chỉ sắp hết hạn |

Theo dõi cả người dùng của nó: mỗi quý hỏi team một câu, "điều gì trong pipeline làm bạn bực nhất?". Câu trả lời thường không nằm trên dashboard nào.

---

## 💻 Code

### DORA từ hai repo Git

```python
#!/usr/bin/env python3
# scripts/dora.py <repo cấu hình> <repo code> <service> [số ngày, mặc định 90]
import json, re, statistics, subprocess, sys
from datetime import datetime, timedelta, timezone

config, code, service = sys.argv[1:4]
days = int(sys.argv[4]) if len(sys.argv) > 4 else 90
path = f"services/{service}/envs/production/release/release.json"

def git(repo, *args, check=True):
    return subprocess.run(["git", "-C", repo, *args], capture_output=True, text=True, encoding="utf-8", check=check)

def is_ancestor(a, b):
    return git(code, "merge-base", "--is-ancestor", a, b, check=False).returncode == 0

# Mọi lần release.json của production thay đổi, theo thứ tự thời gian
history = []
for line in git(config, "log", "--reverse", "--first-parent", "--format=%H %ct", "--", path).stdout.splitlines():
    sha, at = line.split()
    commit = json.loads(git(config, "show", f"{sha}:{path}").stdout)["commit"]
    if history and history[-1]["commit"] == commit:
        continue                                               # chỉ đổi định dạng, không phải deploy
    body = git(config, "log", "-1", "--format=%B", sha).stdout
    fixes = re.search(r"^Fixes-Deploy: (\w+)", body, re.M)
    history.append({"commit": commit, "at": datetime.fromtimestamp(int(at), timezone.utc),
                    "fixes": fixes and fixes[1], "failed": None})

lead = []
for prev, cur in zip(history, history[1:]):
    cur["rollback"] = is_ancestor(cur["commit"], prev["commit"])       # quay về bản cũ hơn
    if cur["rollback"]:
        prev["failed"] = cur["at"] - prev["at"]
        continue
    if cur["fixes"]:
        bad = next((d for d in reversed(history) if d["at"] < cur["at"] and d["commit"].startswith(cur["fixes"])), None)
        if bad and bad["failed"] is None:
            bad["failed"] = cur["at"] - bad["at"]
    times = git(code, "log", "--no-merges", "--format=%ct", f"{prev['commit']}..{cur['commit']}",
                "--", f"services/{service}").stdout.split()
    cur["lead"] = [cur["at"] - datetime.fromtimestamp(int(t), timezone.utc) for t in times]

since = datetime.now(timezone.utc) - timedelta(days=days)
deploys = [d for d in history[1:] if not d["rollback"] and d["at"] >= since]
if not deploys:
    sys.exit(f"Không có lần deploy nào trong {days} ngày")
lead = [t for d in deploys for t in d["lead"]]
failed = [d["failed"] for d in deploys if d["failed"]]
hours = lambda xs: f"{statistics.median(x.total_seconds() for x in xs) / 3600:.1f} giờ" if xs else "không có dữ liệu"

print(f"{service}, {days} ngày")
print(f"  Deployment frequency  {len(deploys)} lần, {len(deploys) / days * 7:.1f} lần/tuần")
print(f"  Lead time (trung vị)  {hours(lead)}  ({len(lead)} commit)")
print(f"  Change fail rate      {len(failed) / len(deploys):.0%}  ({len(failed)}/{len(deploys)})")
print(f"  Recovery (trung vị)   {hours(failed)}")
```

Với ít hơn khoảng 20 lần deploy, đừng đọc tỉ lệ lỗi như một con số chính xác: 1/5 và 2/5 không khác nhau bao nhiêu.

### Sức khỏe của `main`

```python
#!/usr/bin/env python3
# scripts/main_health.py < runs.json
#   gh run list --workflow ci.yml --branch main --event push --limit 200 \
#     --json conclusion,createdAt,updatedAt,attempt,headSha > runs.json
import json, statistics, sys
from datetime import datetime, timedelta

ts = lambda s: datetime.fromisoformat(s.replace("Z", "+00:00"))
runs = sorted((r for r in json.load(sys.stdin) if r["conclusion"] in ("success", "failure")),
              key=lambda r: r["createdAt"])
if len(runs) < 2:
    sys.exit("Chưa đủ dữ liệu")

minutes = sorted((ts(r["updatedAt"]) - ts(r["createdAt"])).total_seconds() / 60 for r in runs if r["attempt"] == 1)
red, since = timedelta(), None
for r in runs:                                                  # từ lúc bắt đầu đỏ tới lần xanh kế tiếp
    if r["conclusion"] == "failure" and since is None:
        since = ts(r["updatedAt"])
    elif r["conclusion"] == "success" and since is not None:
        red, since = red + (ts(r["updatedAt"]) - since), None

fails = sum(r["conclusion"] == "failure" for r in runs)
flaky = sum(r["conclusion"] == "success" and r["attempt"] > 1 for r in runs)
print(f"{len(runs)} lần chạy, từ {runs[0]['createdAt'][:10]}")
if minutes:
    print(f"  Thời gian      trung vị {statistics.median(minutes):.0f}', p90 {minutes[int(0.9 * (len(minutes) - 1))]:.0f}'")
print(f"  Đỏ             {fails / len(runs):.0%}")
print(f"  Chạy lại mới xanh  {flaky / len(runs):.0%}  ← gần như toàn bộ là test chập chờn hoặc hạ tầng")
print(f"  main đỏ tổng cộng  {red.total_seconds() / 3600:.1f} giờ{' (và đang đỏ)' if since else ''}")
```

(Lần chạy lại có `createdAt` của lần đầu, nên chỉ lấy thời gian từ các lần chạy một phát là xong.)

### Cảnh báo khi `main` đỏ quá lâu

```yaml
# .github/workflows/main-watch.yml
name: main-watch
on:
  schedule: [{ cron: '7,37 1-11 * * 1-5' }]          # mỗi 30 phút, 8h–18h giờ Việt Nam
permissions:
  actions: read
jobs:
  red-too-long:
    runs-on: ubuntu-24.04
    timeout-minutes: 5
    steps:
      - shell: bash
        env:
          GH_TOKEN: ${{ github.token }}
          GH_REPO: ${{ github.repository }}
          WEBHOOK: ${{ secrets.TEAM_WEBHOOK }}
        run: |
          read -r conclusion updated url < <(gh run list --workflow ci.yml --branch main --event push \
            --status completed --limit 1 --json conclusion,updatedAt,url --jq '.[0] | "\(.conclusion) \(.updatedAt) \(.url)"')
          age=$(( ($(date +%s) - $(date -d "$updated" +%s)) / 60 ))
          if [ "$conclusion" = failure ] && [ "$age" -ge 30 ]; then
            jq -n --arg text "main đỏ $age phút, chưa ai sửa: $url" '{$text}' \
              | curl -fsS -H 'Content-Type: application/json' -d @- "$WEBHOOK"
          fi
```

Cảnh báo này gửi cho **cả team**, và nói về trạng thái, không nói về người gây ra. `main` đỏ là việc chung.

### Đánh dấu deploy

```bash
# cuối bước deploy (bài 9), hoặc Job PostSync (bài 12)
jq -n --arg text "$SERVICE ${COMMIT::8} → $ENVIRONMENT" --arg s "$SERVICE" --arg e "$ENVIRONMENT" \
      '{time: (now * 1000 | floor), $text, tags: ["deploy", $s, $e]}' \
  | curl -fsS -H "Authorization: Bearer $GRAFANA_TOKEN" -H 'Content-Type: application/json' \
      -d @- "$GRAFANA_URL/api/annotations" || echo "::warning::Không ghi được annotation"
```

`|| echo` là cố ý: Grafana hỏng không được làm hỏng một lần deploy.

### Đóng băng bằng một biến

```bash
#!/usr/bin/env bash
# scripts/check-freeze.sh: đọc FREEZE = "từ/đến/lý do", ví dụ 2026-12-12T00:00+07:00/2026-12-13T00:00+07:00/Sale 12.12
set -euo pipefail
[ -n "${FREEZE:-}" ] || exit 0
IFS=/ read -r from to reason <<< "$FREEZE"
start=$(date -d "$from" +%s) && end=$(date -d "$to" +%s) || { echo "::error::FREEZE sai định dạng: $FREEZE"; exit 1; }
now="${NOW:-$(date +%s)}"

if [ "$now" -lt "$start" ] || [ "$now" -ge "$end" ]; then exit 0; fi
if [ -n "${HOTFIX_REASON:-}" ]; then echo "::warning::Bỏ qua đóng băng: $HOTFIX_REASON"; exit 0; fi
echo "::error::Đang đóng băng đến $to ($reason). Hotfix: chạy lại với lý do"
exit 1
```

Đặt `FREEZE` làm biến của tổ chức (`vars.FREEZE`), và gọi script ở **đầu** job production, hoặc làm check bắt buộc trên pull request vào `envs/production/`. Biến có ngày kết thúc nên không ai phải nhớ mở băng.

---

## 🛒 Áp dụng vào bookstore

Con số đầu tiên giám đốc nhận được, và điều nó nói lên (minh họa):

| Chỉ số | Năm ngoái | Bây giờ | Đọc thế nào |
|---|---|---|---|
| Deployment frequency | 0,5 lần/tuần | 14 lần/tuần | |
| Lead time | 9 ngày | 5 giờ | Phần còn lại chủ yếu là chờ người duyệt |
| Change fail rate | 43% (3/7) | 9% | Năm ngoái quá ít mẫu, nhưng chênh lệch vẫn rõ |
| Recovery time | 50 phút – 4 giờ | 11 phút | Quay lui một nút |
| `main` đỏ | Không đo | 3 giờ/tuần | **Điểm yếu nhất hiện tại** |

Dòng cuối trở thành việc của quý tới. Đó mới là công dụng của bảng này: chỉ ra **việc tiếp theo**, không phải để khoe.

**Sau ngày 20/12:**
1. `scripts/deploy.sh` chạy được từ một máy có Docker, không cần GitHub. Một kỹ sư mới vào đã dùng nó deploy staging chỉ bằng tài liệu.
2. Tài khoản khẩn cấp có cảnh báo khi được dùng, và **cảnh báo khi còn 30 ngày hết hạn**.
3. Bản sao Git và mười image gần nhất ở nhà cung cấp thứ hai.
4. Diễn tập ngày thứ Tư đầu tiên của mỗi quý. Lần đầu mất 2 giờ 10 phút, lần thứ ba mất 25 phút.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Đặt chỉ tiêu cho chỉ số DORA | Người ta tối ưu con số | Dùng để tìm nút thắt |
| Dùng số liệu để đánh giá cá nhân | Giấu sự cố, chia nhỏ deploy giả | Chỉ đo ở mức hệ thống |
| Đổi định nghĩa giữa chừng | Xu hướng vô nghĩa | Viết ra, giữ nguyên |
| Dùng trung bình cho lead time | Một thay đổi chờ ba tháng làm méo hết | Trung vị và p90 |
| Đường hotfix bỏ qua test | Sự cố thứ hai | Cùng một đường, quay lui trước |
| Đóng băng cả tháng | Dồn rủi ro vào ngày mở băng | Ngắn, tự động, hoặc ngân sách lỗi |
| Chỉ deploy được qua CI | CI hỏng là bó tay | Script độc lập, đã diễn tập |
| Tài khoản khẩn cấp không ai thử | Hết hạn đúng lúc cần | Thử mỗi quý, cảnh báo hết hạn |
| Gửi annotation thất bại làm đỏ deploy | Hệ thống phụ kéo đổ hệ thống chính | Cảnh báo, không chặn |
| Pipeline không có chủ | Chậm và phình dần | Người phụ trách, nhịp bảo trì |

---

## 💼 Câu hỏi phỏng vấn

**1. Bạn đo bốn chỉ số DORA thế nào trong thực tế?**
<details><summary>Đáp án</summary>

Lấy từ dữ liệu có sẵn: lịch sử deploy production (repo cấu hình, API deployment) cho tần suất; ghép với thời điểm commit trong mỗi lần deploy cho lead time, dùng trung vị; tỉ lệ lần deploy bị quay lui hoặc phải sửa gấp cho change fail rate; thời gian từ lần deploy hỏng tới khi khôi phục cho recovery. Quan trọng là thống nhất định nghĩa và giữ nguyên để thấy xu hướng.
</details>

**2. Khi có sự cố production, quy trình hotfix của bạn ra sao?**
<details><summary>Đáp án</summary>

Trước hết giảm ảnh hưởng: quay lui hoặc tắt feature flag. Sau đó sửa trên nhánh chính, có test tái hiện lỗi, đi qua cùng pipeline như bình thường, có thể rút ngắn thời gian chờ ở staging hoặc các bước canary nhưng không bỏ build từ CI, test và smoke test. Nếu pipeline quá chậm cho hotfix thì cần cải thiện pipeline chứ không tạo đường tắt.
</details>

**3. GitHub ngừng hoạt động mà bạn cần deploy gấp. Làm gì?**
<details><summary>Đáp án</summary>

Xem có quay lui bằng công cụ trong cluster được không, vì image cũ đã có sẵn. Nếu phải lên bản mới: dùng bản sao Git, build bằng cùng script trên máy hoặc runner dự phòng, đẩy vào registry thứ hai, deploy bằng tài khoản khẩn cấp, ghi lại mọi thao tác. Sau đó đồng bộ thay đổi về Git, thu hồi tài khoản. Tất cả chỉ khả thi nếu đã chuẩn bị và diễn tập.
</details>

**4. Có nên đóng băng phát hành trong mùa cao điểm?**
<details><summary>Đáp án</summary>

Chỉ trong khoảng ngắn quanh sự kiện có rủi ro cao, áp dụng cho production, có ngoại lệ cho hotfix và do pipeline thực thi. Đóng băng dài làm thay đổi dồn lại và tăng rủi ro khi mở. Thay thế tốt hơn là phát hành nhỏ, canary, feature flag và ngân sách lỗi: hệ thống còn trong mục tiêu độ tin cậy thì tiếp tục phát hành.
</details>

**5. `main` đỏ thường xuyên. Bạn điều tra thế nào?**
<details><summary>Đáp án</summary>

Phân loại nguyên nhân: test chập chờn, hạ tầng, xung đột ngữ nghĩa giữa các pull request, hay kiểm tra chỉ chạy trên main mà không chạy ở pull request. Mỗi loại có cách sửa riêng: cách ly và sửa test, ổn định hạ tầng, merge queue, đưa kiểm tra về pull request. Theo dõi tổng thời gian main đỏ, có cảnh báo cho cả team và quy tắc revert nhanh.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Chạy `main_health.py` cho một repo của bạn. Lần chạy đỏ gần nhất là do code hay do hạ tầng?
2. Thêm metric `app_info` có nhãn phiên bản vào một service và vẽ nó cùng biểu đồ tỉ lệ lỗi.

**Trung bình**
3. Chạy `dora.py` trên repo cấu hình của bạn (hoặc dựng hai repo mẫu có năm lần deploy và một lần quay lui). So kết quả với số bạn tính tay.
4. Viết check cho pull request vào `envs/production/` dùng `check-freeze.sh`. Thử trước, trong và sau khoảng đóng băng.

**Nâng cao**
5. Diễn tập: tắt Actions của repo, rồi deploy một thay đổi nhỏ lên staging chỉ bằng tài liệu có sẵn. Nhờ một người chưa từng làm. Ghi lại mọi chỗ họ phải hỏi.
6. Lấy dữ liệu 6 tháng, vẽ bốn chỉ số theo tháng, tìm một điểm thay đổi rõ rệt và giải thích nguyên nhân bằng lịch sử Git. Đề xuất **một** việc cho quý tới.

---

## 🔗 Tài liệu tham khảo

- [DORA: Four keys](https://dora.dev/guides/dora-metrics-four-keys/) · [DORA: Monitoring systems to inform business decisions](https://dora.dev/capabilities/monitoring-systems/)
- Google SRE: [Release engineering](https://sre.google/sre-book/release-engineering/) · [Embracing risk, error budgets](https://sre.google/sre-book/embracing-risk/) · [Example error budget policy](https://sre.google/workbook/error-budget-policy/)
- [Grafana: Annotations HTTP API](https://grafana.com/docs/grafana/latest/developers/http_api/annotations/)
- Nicole Forsgren, Jez Humble, Gene Kim: *Accelerate* (IT Revolution, 2018)
- Liên quan trong repo: [Kubernetes bài 13: Observability](../04-kubernetes/13-observability.md) · [Kafka bài 16: Vận hành](../10-kafka/16-operations-security.md)
