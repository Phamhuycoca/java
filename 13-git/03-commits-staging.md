# Bài 3: Commit có chủ đích ⭐

> Chuyên đề: Git · [← Bài trước](02-setup-config.md) · [Roadmap](ROADMAP.md) · [Bài sau →](04-git-internals.md)

> **Bối cảnh:** Production tính sai thuế. Team tìm ra commit gây lỗi khá nhanh: `a91f0c2`, message là `update`, sửa 31 file. Bên trong có thay đổi cách tính thuế, đổi tên một class, nâng phiên bản thư viện, sửa CSS, và một dòng `Console.WriteLine("den day roi")`. Muốn quay lui phần thuế thì phải quay lui cả bốn việc kia. Người viết commit không nhớ vì sao mình đổi công thức: chuyện của năm tháng trước. Sửa một dòng mất nửa ngày, vì cái giá của một commit cẩu thả không do người viết nó trả vào hôm đó, mà do **người khác trả sau này**.

## 🎯 Mục tiêu

- Chia một đống thay đổi thành các commit, mỗi commit **một ý**.
- Viết message trả lời câu hỏi "vì sao".
- Sửa commit vừa tạo khi chưa push.
- Viết `.gitignore` cho .NET và Java, và gỡ file đã lỡ theo dõi.

---

## 📚 Lý thuyết

### 1. Thế nào là một commit tốt?

| Tiêu chí | Kiểm tra bằng câu hỏi |
|---|---|
| Một ý | Message có cần chữ "và" không? |
| Tự đứng được | Checkout đúng commit này thì build và test có chạy không? |
| Quay lui được | `git revert` nó có kéo theo việc không liên quan không? |
| Nói được vì sao | Một năm nữa đọc lại có hiểu không? |

Lợi ích không nằm ở vẻ gọn gàng. `revert`, `cherry-pick`, `bisect`, `blame` đều làm việc **theo từng commit**. Commit lẫn lộn thì cả bốn công cụ đều vô dụng.

Trong lúc làm, cứ commit thoải mái, kể cả `wip`. Trước khi mở pull request mới dọn lại ([bài 8](08-rebase-history.md)).

### 2. Chọn từng đoạn với `add -p`

Bạn đã sửa giá ở dòng 2 và để quên một dòng debug ở dòng 18, trong cùng một file:

```bash
git add -p
```

```
@@ -1,5 +1,5 @@
 dong 1
-dong 2
+dong 2 GIA MOI
 dong 3
(1/2) Stage this hunk [y,n,q,a,d,j,J,g,/,e,p,?]? y
@@ -15,6 +15,6 @@ dong 14
 dong 17
-dong 18
+dong 18 DEBUG
(2/2) Stage this hunk [y,n,q,a,d,K,g,/,e,p,?]? n
```

| Phím | Nghĩa |
|---|---|
| `y` / `n` | Lấy / bỏ đoạn này |
| `s` | Chia nhỏ đoạn (chỉ hiện khi chia được) |
| `e` | Tự sửa đoạn: chọn tới từng dòng |
| `q` | Dừng, giữ những gì đã chọn |
| `?` | Giải thích |

`add -p` còn là cơ hội **tự review**: bạn buộc phải đọc từng đoạn mình đã viết. Phần lớn dòng debug bị bắt ở đây.

File mới chưa được theo dõi thì `add -p` bỏ qua. Báo cho Git biết nó trước: `git add -N file-moi`.

Các lệnh khác cũng có `-p`: `git restore -p` (bỏ từng đoạn), `git stash -p`.

> Commit từng phần nghĩa là thứ bạn commit **khác** thứ bạn vừa chạy test. Cất phần còn lại rồi test: `git stash push --keep-index`, chạy test, `git stash pop`.

### 3. Xem lại trước khi commit

```bash
git diff --staged               # đúng những gì sẽ vào commit
git commit -v                   # hiện diff ngay trong editor lúc viết message
```

### 4. Message

```
Tính thuế trên giá sau giảm, không phải giá gốc

Khách dùng mã giảm giá bị thu thuế trên giá gốc, sai với hướng dẫn
của cơ quan thuế về khuyến mãi. Phát hiện từ khiếu nại #4821.

Đã cân nhắc sửa ở InvoiceService nhưng báo cáo doanh thu cũng dùng
TaxCalculator, nên sửa tại nguồn.

Refs: #4821
```

| Phần | Quy ước |
|---|---|
| Dòng đầu | Dưới khoảng 72 ký tự, nói **thay đổi làm gì**. Đây là dòng duy nhất hiện trong `log --oneline` |
| Dòng trống | Bắt buộc. Thiếu nó Git coi cả đoạn là tiêu đề |
| Thân | **Vì sao**, đã cân nhắc gì, có hệ quả gì. Diff đã nói "cái gì" |
| Cuối | Mã ticket, `Co-authored-by: Tên <email>` |

Không phải commit nào cũng cần phần thân. "Sửa lỗi chính tả trong README" là đủ.

| Kém | Vì sao | Tốt hơn |
|---|---|---|
| `update` | Không nói gì | `Tăng thời gian chờ thanh toán lên 30 giây` |
| `fix bug` | Bug nào? | `Sửa lỗi giỏ hàng trống khi hết phiên` |
| `sửa theo review` | Chỉ có nghĩa hôm nay | Ghép vào commit gốc bằng `fixup` ([bài 8](08-rebase-history.md)) |

Team muốn máy đọc được message để sinh changelog thì dùng [Conventional Commits](../11-ci-cd/02-git-pull-request.md).

### 5. Sửa commit vừa tạo

```bash
git add file-quen.txt
git commit --amend --no-edit          # thêm vào commit cuối, giữ message
git commit --amend                    # sửa message
```

`--amend` **không sửa** commit cũ. Nó tạo commit mới thay chỗ, với mã khác (`2323229` thành `aea8805`). Vì vậy:

> Chưa push thì `--amend` thoải mái. Đã push lên nhánh **người khác đang dùng** thì đừng: tạo commit mới.

---

## 📚 `.gitignore`

Theo dõi thứ người viết ra; bỏ qua thứ máy sinh ra.

**C#**

```
bin/
obj/
.vs/
*.user
TestResults/
publish/
appsettings.*.local.json
.env
```

**Java**

```
target/
build/
.gradle/
!gradle/wrapper/gradle-wrapper.jar
.idea/
*.iml
*.log
application-local.yml
.env
```

Sinh sẵn bản đầy đủ: `dotnet new gitignore`, hoặc lấy từ [github/gitignore](https://github.com/github/gitignore).

| Mẫu | Khớp với |
|---|---|
| `bin/` | Mọi **thư mục** tên `bin`, ở bất cứ đâu |
| `/bin/` | Chỉ thư mục `bin` ở gốc |
| `*.log` | Mọi file đuôi `.log` |
| `!quan-trong.log` | Ngoại lệ. Không có tác dụng nếu **thư mục cha** đã bị bỏ qua |
| `docs/**/*.pdf` | PDF ở mọi cấp dưới `docs` |

Những thứ **nên** commit mà hay bị bỏ nhầm: `mvnw` và `.mvn/wrapper`, `gradlew` và `gradle-wrapper.jar`, `packages.lock.json`, `global.json`.

File rác của riêng editor hay hệ điều hành của bạn (`.DS_Store`, `Thumbs.db`) thì để ở máy bạn: `git config --global core.excludesFile ~/.gitignore_global`.

Hỏi vì sao một file bị bỏ qua:

```bash
git check-ignore -v bin/a.dll
```

```
.gitignore:1:bin/	bin/a.dll
```

### File đã lỡ theo dõi

`.gitignore` **chỉ có tác dụng với file chưa được theo dõi**. Thêm `.env` vào đó sau khi đã commit thì Git vẫn theo dõi như thường. Phải gỡ ra:

```bash
git rm --cached .env                  # bỏ theo dõi, GIỮ file trên máy
git rm -r --cached bin obj            # cả thư mục
git commit -m "Ngừng theo dõi file sinh ra khi build"
```

Hai điều phải biết:
- Đồng nghiệp `pull` commit này thì file **bị xóa khỏi máy họ**. Báo trước.
- File vẫn nằm trong lịch sử. Nếu nó chứa mật khẩu, việc đầu tiên là **đổi mật khẩu** ([bài 12](12-security.md)).

Với file cấu hình mỗi người một khác, đừng dùng `git update-index --assume-unchanged`: đó là mẹo tăng tốc, và Git có thể ghi đè thay đổi của bạn. Commit một file mẫu (`.env.example`) và bỏ qua file thật.

---

## 🛒 Áp dụng vào bookstore

Commit 31 file ở đầu bài đáng lẽ là năm commit. Chia lại, khi mọi thứ còn chưa commit:

```bash
git add -p src/Tax                        # chỉ các đoạn về công thức thuế
git commit -m "Tính thuế trên giá sau giảm"

git add -u src/Catalog                    # -u: file đã theo dõi, gồm cả đổi tên và xóa
git add src/Catalog
git commit -m "Đổi tên BookDto thành BookView"

git add Directory.Packages.props
git commit -m "Nâng Polly lên 8.6"

git restore -p src/Tax                    # bỏ dòng debug còn sót
```

Quy ước team chọn: **đổi tên hoặc định dạng lại luôn là commit riêng**, tách khỏi thay đổi logic. Reviewer lướt commit đổi tên trong mười giây, và dành thời gian cho hai dòng thật sự quan trọng.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| `git add .` theo phản xạ | Commit cả `.env`, file debug | `git add -p`, hoặc xem `git status` trước |
| Commit một lần cuối ngày | Không quay lui, không tìm lỗi được | Commit theo ý, không theo giờ |
| `--amend` sau khi đã push | Push bị từ chối, rồi force-push | Commit mới, trừ khi nhánh chỉ mình bạn dùng |
| Thêm vào `.gitignore` mà không `rm --cached` | File vẫn được theo dõi | `git rm --cached` |
| Commit thứ sinh ra (`bin/`, `target/`) | Repo phình to, xung đột vô nghĩa | `.gitignore` từ commit đầu tiên |
| Để code cũ trong comment "phòng khi cần" | Rác | Xóa. Git nhớ hộ |

---

## 💼 Câu hỏi phỏng vấn

**1. Thế nào là một commit tốt?**
<details><summary>Đáp án</summary>

Chứa đúng một thay đổi có nghĩa, build và test được tại chính nó, quay lui được mà không kéo theo việc khác, và message giải thích vì sao. Nhờ vậy `revert`, `cherry-pick`, `bisect` và `blame` có ích.
</details>

**2. Đã thêm file vào `.gitignore` mà Git vẫn báo thay đổi. Vì sao?**
<details><summary>Đáp án</summary>

File đã được theo dõi từ trước; `.gitignore` chỉ áp dụng cho file chưa theo dõi. Chạy `git rm --cached <file>` rồi commit. Lưu ý file sẽ bị xóa trên máy người khác khi họ pull, và vẫn còn trong lịch sử.
</details>

**3. `git commit --amend` làm gì? Khi nào không nên dùng?**
<details><summary>Đáp án</summary>

Tạo commit mới thay cho commit cuối, gồm nội dung cũ cộng phần đang stage, có mã khác. Không dùng khi commit đã được push lên nhánh người khác đang dựa vào, vì lịch sử của họ sẽ lệch với remote.
</details>

**4. Đang có hai việc lẫn trong một file. Làm sao tách thành hai commit?**
<details><summary>Đáp án</summary>

Dùng `git add -p` chọn các đoạn của việc thứ nhất, `s` để chia nhỏ hoặc `e` để chọn từng dòng, kiểm tra bằng `git diff --staged`, commit, rồi làm tiếp phần còn lại. Muốn chắc commit đầu chạy được thì `git stash push --keep-index` rồi test.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Sửa ba chỗ không liên quan trong một file, rồi tạo ba commit bằng `add -p`.
2. Commit nhầm thư mục `bin/`, sau đó gỡ nó đúng cách mà không xóa khỏi máy.

**Trung bình**
3. Xem 20 commit gần nhất của dự án bạn bằng `git log --oneline -20`. Bao nhiêu cái hiểu được mà không cần mở diff? Viết lại năm cái kém nhất.
4. Dùng `e` trong `add -p` để stage đúng **một** trong hai dòng liền nhau.

**Nâng cao**
5. Lấy một pull request cũ có một commit khổng lồ. Trên nhánh nháp, chia nó thành các commit mà mỗi cái đều build được.

---

## 🔗 Tài liệu tham khảo

- [`git add`](https://git-scm.com/docs/git-add) · [`git commit`](https://git-scm.com/docs/git-commit) · [gitignore](https://git-scm.com/docs/gitignore)
- [How to Write a Git Commit Message](https://cbea.ms/git-commit/), Chris Beams
- [github/gitignore](https://github.com/github/gitignore)
- Liên quan trong repo: [CI/CD bài 2: Conventional Commits, pull request nhỏ](../11-ci-cd/02-git-pull-request.md)
