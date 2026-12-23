# Bài 12: Bảo mật với Git 🔴

> Chuyên đề: Git · [← Bài trước](11-daily-tools.md) · [Roadmap](ROADMAP.md) · [Bài sau →](13-large-repos.md)

> **Bối cảnh:** Minh commit nhầm `appsettings.Production.json` có mật khẩu database, push lên repo công khai, rồi nhận ra sau bốn phút. Minh xóa dòng đó, commit "remove password", push lại, thở phào. Mật khẩu vẫn nằm nguyên trong commit trước, ai cũng xem được. Bot quét GitHub tìm thấy nó khi Minh còn đang gõ lệnh xóa. Ba giờ sau có một kết nối lạ vào database. Cả buổi chiều team bàn cách **xóa lịch sử**, và không ai nghĩ tới việc duy nhất có ích: **đổi mật khẩu**.

## 🎯 Mục tiêu

- Xử lý secret bị lộ đúng thứ tự.
- Viết lại lịch sử bằng `git filter-repo`, và biết nó **không** làm được gì.
- Ngăn secret lọt vào từ đầu.
- Hiểu vì sao tên tác giả không chứng minh điều gì, và ký commit bằng SSH.
- Mở một repo lạ mà không bị chạy code độc.

---

## 📚 Secret đã lọt vào Git

### 1. Thứ tự đúng

| Bước | Làm | Vì sao |
|---|---|---|
| **1** | **Thu hồi hoặc đổi secret** | Từ lúc push, coi như đã lộ. Đổi xong thì bản cũ vô giá trị |
| 2 | Xem log truy cập của hệ thống đó | Đã có ai dùng chưa? |
| 3 | Báo người chịu trách nhiệm bảo mật | Có thể có nghĩa vụ thông báo |
| 4 | Cân nhắc viết lại lịch sử | Thường **không cần** nếu bước 1 đã xong |
| 5 | Chặn để không lặp lại | Mục 4 |

Xóa khỏi lịch sử mà không đổi secret là việc vô ích, vì nó còn ở: bản clone của mọi người, fork, cache của GitHub (commit vẫn mở được bằng mã), log CI, và bot đã quét.

Đã đổi rồi thì có cần viết lại lịch sử? Chỉ khi thứ lộ ra **không đổi được**: dữ liệu khách hàng, khóa ký đã phát hành, tài liệu mật. Còn lại, cái giá cho cả team thường lớn hơn lợi ích.

Chưa push? Đơn giản hơn nhiều: `git commit --amend`, hoặc `rebase -i`. Commit cũ còn trong máy bạn nhưng chưa ai thấy.

### 2. Tìm xem nó ở đâu

```bash
git log --all --oneline -S'MatKhau123'       # commit nào thêm và xóa nó
git log --all -- '*.pfx'                     # file này từng tồn tại không
```

```
bb19e0b Xoa mat khau        ← commit "xóa" cũng chứa nó, trong phần diff
f841c2b Dau                 ← nơi nó xuất hiện
```

Quét cả lịch sử tìm secret bạn chưa biết: [gitleaks](https://github.com/gitleaks/gitleaks) hoặc [TruffleHog](https://github.com/trufflesecurity/trufflehog).

### 3. Viết lại lịch sử bằng `git filter-repo`

Dự án Git khuyên dùng công cụ này thay cho `git filter-branch`, vốn chậm và đầy bẫy. Cài bằng `pip install git-filter-repo`.

```bash
git clone --mirror git@github.com:bookstore/api.git api.git    # bản mới, đủ mọi nhánh và tag
cd api.git

echo 'MatKhau123==>***DA-XOA***' > ../thay-the.txt
git filter-repo --sensitive-data-removal \
    --replace-text ../thay-the.txt \
    --path key.pfx --invert-paths

git log --all -p | grep -c MatKhau123        # phải là 0
git push --force --mirror origin
```

Chạy thử trên repo có 3 commit và một tag: trước đó chuỗi xuất hiện 2 lần trong lịch sử, sau đó 0 lần, `key.pfx` không còn ở commit nào. Và **mọi** mã commit đều đổi, kể cả commit không liên quan. Đây là hệ quả của cách tính mã ([bài 4](04-git-internals.md)), và là cái giá thật sự:

| Hệ quả | Phải làm |
|---|---|
| Mọi bản clone cũ lệch hẳn | Mọi người **clone lại**. Ai đó push từ bản cũ là secret quay về |
| Pull request đang mở hỏng | Merge hoặc đóng hết trước khi làm |
| Fork vẫn giữ bản cũ | Liên hệ chủ fork |
| GitHub vẫn giữ commit cũ và `refs/pull/*` | Nhờ GitHub Support dọn; họ cần mã "First Changed Commit" mà công cụ in ra |
| Mã commit trong changelog, ticket không còn đúng | Chấp nhận |
| Chữ ký của các commit bị mất | Chấp nhận |

`push --mirror` xóa mọi ref ở remote không có trong bản của bạn. Chỉ dùng với bản `--mirror` vừa clone, sau khi đã khóa repo không cho ai push. Với GitHub, lệnh này sẽ báo lỗi ở các ref `refs/pull/*` vì chúng chỉ đọc; điều đó được mong đợi, miễn là các nhánh và tag đã cập nhật.

### 4. Ngăn từ đầu

| Lớp | Công cụ | Chặn được |
|---|---|---|
| Không có secret để commit | User Secrets, biến môi trường, Vault | Tốt nhất |
| `.gitignore` | `.env`, `*.pfx`, `*.jks` | Vô ý |
| Hook `pre-commit` | gitleaks | Trước khi vào lịch sử, nếu có cài |
| Phía server | GitHub push protection | **Mọi người**, trước khi lên remote |
| CI | gitleaks, TruffleHog | Phát hiện muộn, nhưng chắc chắn chạy |

```bash
dotnet user-secrets set "ConnectionStrings:Default" "Host=…"    # C#: lưu ngoài thư mục repo
```

```yaml
# Java, application.yml: chỉ có tham chiếu, không có giá trị
spring:
  datasource:
    password: ${DB_PASSWORD}
```

Push protection bật mặc định cho người dùng khi push lên repo công khai. Nó nhận ra token có khuôn dạng quen thuộc, không nhận ra `MatKhau123`. Bí mật trong pipeline: [CI/CD bài 8](../11-ci-cd/08-pipeline-security.md).

---

## 📚 Ai đã viết commit này?

### 5. Tên tác giả là do người ta tự khai

```bash
git -c user.name="Giám đốc" -c user.email=sep@bookstore.vn commit --allow-empty -m "Duyệt"
```

Lệnh này chạy được trên mọi máy. Nếu email đó thuộc một tài khoản GitHub, trang web sẽ hiện **ảnh đại diện của sếp**. Quyền push do GitHub kiểm tra; tên trong commit thì không ai kiểm tra.

### 6. Ký commit bằng SSH

Từ Git 2.34, dùng luôn khóa SSH bạn đang có, không cần GPG:

```bash
git config --global gpg.format ssh
git config --global user.signingKey ~/.ssh/id_ed25519.pub
git config --global commit.gpgSign true
git config --global tag.gpgSign true
```

Rồi thêm khóa vào GitHub một lần nữa, chọn loại **Signing Key** (khác với Authentication Key).

Muốn kiểm tra trên máy thì khai ai được tin:

```bash
echo "an@bookstore.vn $(cat ~/.ssh/id_ed25519.pub)" >> ~/.ssh/allowed_signers
git config --global gpg.ssh.allowedSignersFile ~/.ssh/allowed_signers
git log --format='%h %G? %an  %s'
```

```
0b8c6c7 N Sep  Sep duyet         ← N: không có chữ ký
82608cf G An  A                  ← G: chữ ký tốt
```

| Trên GitHub | Nghĩa |
|---|---|
| **Verified** | Ký bằng khóa thuộc tài khoản có email đó |
| Không có nhãn | Không ký. Chưa nói lên điều gì xấu |
| **Unverified** | Có vấn đề, hoặc người dùng đã bật *Vigilant mode*: mọi commit không ký dưới tên họ bị gắn nhãn này |

Chữ ký chứng minh **ai giữ khóa**, không chứng minh code tốt. Squash trên GitHub tạo commit mới do **GitHub** ký. Muốn có tác dụng thật thì bật luật "Require signed commits" cho `main`, và ký tag phát hành.

---

## 📚 Repo lạ có thể chạy code

### 7. Clone thì an toàn, những bước sau thì không

| Hành động | Rủi ro |
|---|---|
| `git clone` | Thấp nếu Git đã cập nhật. Hook không được clone theo |
| Giải nén một file zip **có sẵn `.git`** rồi chạy lệnh Git trong đó | **Cao**: `.git/config` có thể chứa `core.fsmonitor`, `core.sshCommand`, alias chạy lệnh tùy ý, và hook |
| Mở bằng IDE, bấm "Trust" | Cao: task, cấu hình build tự chạy |
| `dotnet build`, `mvn`, `npm install` | Cao: target MSBuild, plugin, script `postinstall` |
| `git clone --recurse-submodules` | Kéo thêm repo từ nơi khác. Đã từng có nhiều lỗ hổng ở đây |

Nhận repo qua zip thì `git clone --no-local thu-muc-la ban-sach` (cách tài liệu Git khuyên), rồi chỉ làm việc trong bản sạch: cấu hình và hook của bản gốc không theo sang.

Git có một lớp bảo vệ cho thư mục thuộc người dùng khác:

```
fatal: detected dubious ownership in repository at '…'
```

Hay gặp trong container và ổ mạng. Chỉ khai đúng thư mục bạn tin: `git config --global --add safe.directory C:/work/bookstore`. Câu trả lời `safe.directory '*'` phổ biến trên mạng là **tắt hẳn** lớp bảo vệ; chỉ chấp nhận trong container CI dùng một lần.

Và cập nhật Git đều đặn. Các bản vá bảo mật của Git thường liên quan tới chính việc clone.

---

## 💻 Thử tay

```bash
git init --bare -b main srv.git; git clone srv.git minh; cd minh
git config user.name Minh; git config user.email minh@bookstore.vn
printf 'host=db\npass=MatKhau123\n' > app.conf; echo KHOA > key.pfx
git add .; git commit -m "Cấu hình"
printf 'host=db\n' > app.conf; git rm --cached key.pfx; git commit -am "remove password"
git push

grep -r MatKhau123 app.conf || echo "file hiện tại sạch"
git log --all --oneline -S'MatKhau123'                  # nhưng lịch sử thì không
git show HEAD~1:app.conf
```

Dọn (cần `git-filter-repo`):

```bash
cd ..; git clone --mirror srv.git sach.git; cd sach.git
echo 'MatKhau123==>***DA-XOA***' > ../thay-the.txt
git filter-repo --sensitive-data-removal --replace-text ../thay-the.txt --path key.pfx --invert-paths
git log --all -p | grep -c MatKhau123 || true           # 0
git push --force --mirror origin

cd ../minh; git fetch; git log --oneline --all --graph  # bản cũ của Minh vẫn còn đủ mật khẩu
```

Dòng cuối là bài học chính: máy của Minh vẫn giữ tất cả, và một lần `git push --force` từ đây là secret trở lại.

---

## 🛒 Áp dụng vào bookstore

Phiếu xử lý khi lộ secret, để ở chỗ ai cũng tìm được:

```
[ ] Đổi/thu hồi secret           (trước mọi việc khác, mục tiêu < 15 phút)
[ ] Kiểm tra log truy cập từ thời điểm push
[ ] Báo #security, ghi: secret gì, repo nào, từ mấy giờ, công khai hay nội bộ
[ ] Triển khai với secret mới, xác nhận hệ thống chạy
[ ] Quét cả lịch sử xem còn cái nào khác
[ ] Quyết định có viết lại lịch sử không, ghi lý do
[ ] Thêm lớp chặn đã thiếu
```

Không trách người làm lộ. Người bị trách lần này thì lần sau sẽ im lặng, và im lặng mới là thứ gây thiệt hại thật.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Xóa dòng rồi commit | Secret vẫn trong lịch sử | Đổi secret |
| Viết lại lịch sử trước, đổi sau hoặc không đổi | Kẻ xấu đã có rồi | Đổi trước |
| Đặt repo về private để "sửa" | Bot đã chép | Đổi secret |
| Tin tên tác giả commit | Giả được bằng một lệnh | Yêu cầu chữ ký, xem ai đã push |
| `safe.directory '*'` trên máy làm việc | Tắt bảo vệ | Khai từng thư mục |
| Build repo lạ trên máy có khóa production | Mất khóa | Container hoặc máy ảo |

---

## 💼 Câu hỏi phỏng vấn

**1. Bạn vừa push mật khẩu lên GitHub. Làm gì đầu tiên?**
<details><summary>Đáp án</summary>

Đổi hoặc thu hồi mật khẩu đó ngay, rồi kiểm tra log xem đã bị dùng chưa và báo người phụ trách. Xóa khỏi lịch sử là việc sau, có thể không cần, vì bản sao đã có thể ở clone, fork, cache và bot.
</details>

**2. Xóa file khỏi repo bằng commit mới có đủ không?**
<details><summary>Đáp án</summary>

Không. Commit cũ vẫn chứa file và ai cũng xem được. Muốn bỏ hẳn phải viết lại lịch sử bằng `git filter-repo`, force push, yêu cầu mọi người clone lại, và nhờ nhà cung cấp dọn cache.
</details>

**3. Làm sao chứng minh một commit do đúng người tạo ra?**
<details><summary>Đáp án</summary>

Tên và email trong commit là tự khai nên không chứng minh gì. Cần chữ ký, bằng SSH hoặc GPG, và kiểm tra khóa thuộc người đó. Trên GitHub là nhãn Verified, và luật bắt buộc commit có chữ ký.
</details>

**4. Vì sao Git báo "dubious ownership"?**
<details><summary>Đáp án</summary>

Thư mục repo thuộc người dùng khác với người đang chạy Git. `.git/config` có thể chứa lệnh để chạy nên Git từ chối. Thêm đúng thư mục đáng tin vào `safe.directory`, không dùng `*` trên máy làm việc.
</details>

**5. Viết lại lịch sử ảnh hưởng gì tới team?**
<details><summary>Đáp án</summary>

Mọi mã commit từ điểm bị sửa đều đổi. Bản clone cũ lệch và có thể đẩy dữ liệu cũ trở lại, pull request đang mở hỏng, chữ ký mất, tham chiếu tới mã cũ sai. Cần thông báo, khóa push, và mọi người clone lại.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Thiết lập ký commit bằng SSH và thấy nhãn Verified trên GitHub.
2. Tạo commit mạo danh trong repo nháp cục bộ, rồi phân biệt bằng `%G?`.

**Trung bình**
3. Chạy phần "Thử tay" đầy đủ. Sau đó từ máy của Minh, làm secret quay trở lại remote. Cách nào chặn được?
4. Chạy gitleaks trên toàn bộ lịch sử một dự án thật. Bao nhiêu kết quả là thật?

**Nâng cao**
5. Tổ chức diễn tập: đặt một token giả vào một nhánh, đo thời gian từ lúc push tới lúc token bị thu hồi.

---

## 🔗 Tài liệu tham khảo

- GitHub Docs: [Removing sensitive data from a repository](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository) · [Push protection](https://docs.github.com/en/code-security/secret-scanning/introduction/about-push-protection) · [Commit signature verification](https://docs.github.com/en/authentication/managing-commit-signature-verification/about-commit-signature-verification)
- [git-filter-repo](https://github.com/newren/git-filter-repo) · [gitleaks](https://github.com/gitleaks/gitleaks)
- Git: [Security, trong tài liệu `git`](https://git-scm.com/docs/git#_security) · [`safe.directory`](https://git-scm.com/docs/git-config#Documentation/git-config.txt-safedirectory)
- Liên quan trong repo: [CI/CD bài 8: bảo mật pipeline](../11-ci-cd/08-pipeline-security.md)
