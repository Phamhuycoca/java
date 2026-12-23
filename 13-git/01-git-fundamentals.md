# Bài 1: Git là gì, và mô hình của nó ⭐

> Chuyên đề: Git · [Roadmap](ROADMAP.md) · [Bài sau →](02-setup-config.md)

> **Bối cảnh:** Chiều thứ Sáu, An hoàn thành phần khuyến mãi của bookstore sau bốn ngày làm việc. `git commit`, gập laptop, về. Tối Chủ nhật laptop bị mất cắp. "Không sao, em commit rồi mà." Sáng thứ Hai, repo trên GitHub không có gì cả. Bốn ngày làm việc nằm trọn trong chiếc laptop đó, vì `commit` **không gửi gì đi đâu**. An dùng Git hai năm, gõ đúng mọi lệnh hằng ngày, và chưa ai từng nói cho An biết các lệnh đó tác động vào *chỗ nào*.

## 🎯 Mục tiêu

- Biết Git giải quyết việc gì, và **khác GitHub** ở đâu.
- Nắm được ba khu vực trên máy và khu vực thứ tư ở xa; mỗi lệnh chuyển dữ liệu từ đâu sang đâu.
- Hiểu commit là **ảnh chụp toàn bộ**, không phải danh sách thay đổi.
- Đọc được lịch sử như một **đồ thị**.
- Tự đi hết một vòng làm việc, từ `init` tới `push`, không cần mạng.

## 🧰 Chuẩn bị

- Cài Git: [git-scm.com/downloads](https://git-scm.com/downloads). Kiểm tra bằng `git --version`. Bản 2.40 trở lên là đủ.
- Trên Windows, dùng **Git Bash** (có sẵn trong bộ cài) để gõ đúng các lệnh trong chuyên đề.
- Một thư mục nháp. Đừng tập trên repo của công ty.

---

## 📚 Lý thuyết

### 1. Git giải quyết việc gì?

Không có Git, ai cũng tự chế ra một hệ thống: `bookstore-v2`, `bookstore-v2-final`, `bookstore-v2-final-that`. Nó hỏng ở bốn câu hỏi mà Git trả lời được:

| Câu hỏi | Git trả lời bằng |
|---|---|
| Hôm qua file này trông thế nào? | Commit |
| Ai đổi dòng này, lúc nào, **vì sao**? | Tác giả, thời gian, message |
| Hai người cùng sửa thì ghép lại ra sao? | Nhánh và merge |
| Thử một ý tưởng mà không làm hỏng bản đang chạy? | Nhánh |

### 2. Git không phải GitHub

| | Git | GitHub, GitLab, Bitbucket |
|---|---|---|
| Là gì | Chương trình trên máy bạn | Dịch vụ lưu repo Git, thêm pull request, phân quyền, CI |
| Cần mạng | Không, trừ `clone`, `fetch`, `pull`, `push` | Có |
| Bỏ đi thì | Không còn gì | Git vẫn chạy bình thường |

Git là hệ thống **phân tán**: mỗi bản clone thông thường có trọn lịch sử. GitHub sập thì cả team vẫn commit, xem log, tạo nhánh được. "Bản chính" nằm ở GitHub chỉ vì cả team **đồng ý** như vậy.

### 3. Ba khu vực, và một nơi ở xa

Đây là hình quan trọng nhất của cả chuyên đề:

```
┌────────────────────── máy của bạn ──────────────────────┐      ┌── ở xa ──┐
│                                                         │      │          │
│  thư mục làm việc        staging             repo       │      │  remote  │
│  (working tree)          (index)            (.git)      │      │ (GitHub) │
│                                                         │      │          │
│  file bạn đang      bản nháp của        mọi commit      │      │ commit   │
│  nhìn thấy          commit kế tiếp      đã tạo          │      │ đã gửi   │
│         │                  │                 │          │      │          │
│         ├──── git add ────▶│                 │          │      │          │
│         │                  ├── git commit ──▶│          │      │          │
│         │                  │                 ├── git push ───▶│          │
│         │                  │                 │◀── git fetch ──┤          │
│         │◀─────────── git switch ────────────┤          │      │          │
└─────────────────────────────────────────────────────────┘      └──────────┘
```

Bốn ngày làm việc của An dừng ở cột thứ ba.

**Vì sao cần staging?** Để bạn chọn cái gì vào commit. Buổi sáng bạn sửa giá, tiện tay sửa một lỗi chính tả và thêm vài dòng debug. Staging cho phép tạo hai commit gọn gàng và bỏ lại phần debug ([bài 3](03-commits-staging.md)).

Khi không hiểu một lệnh, hãy hỏi: **nó đọc từ khu vực nào, ghi vào khu vực nào?** Phần lớn sự khó hiểu của Git biến mất sau câu hỏi đó.

### 4. Commit là ảnh chụp

Nhiều người hình dung commit là "những dòng đã sửa", vì `git show` hiện ra như vậy. Thực tế mỗi commit ghi lại **toàn bộ** cây thư mục tại thời điểm đó:

```
commit 1                 commit 2                 commit 3
├─ README.md  5dd9969    ├─ README.md  5dd9969    ├─ README.md  5dd9969     ← cùng một bản, lưu MỘT lần
└─ prices.txt c19d85c    └─ prices.txt de7713b    └─ prices.txt 1ccdff6     ← ba bản khác nhau
```

- Mã như `5dd9969` được tính **từ nội dung**. Cùng nội dung thì cùng mã, nên file không đổi không tốn thêm chỗ.
- Diff được **tính ra** khi bạn hỏi, bằng cách so hai ảnh chụp. Vì vậy Git so được hai commit bất kỳ, kể cả cách nhau hai năm.
- Chuyển về một commit cũ là lấy ảnh chụp đó ra, không phải áp ngược từng thay đổi.

Mỗi commit còn ghi tác giả, thời gian, message, và mã của **commit cha**. Mã của commit được tính từ tất cả những thứ này. Đổi bất cứ gì, dù chỉ một chữ trong message, là ra một commit **khác** có mã khác. Commit không bao giờ bị sửa; chỉ có commit mới được tạo ra để thay thế.

### 5. Lịch sử là một đồ thị

```
                 b598666  Thêm khuyến mãi        ← khuyen-mai
                /
a279452 ── 1f94d7e ── 4d86b6e
                             \
                              c2b2b66  Thêm giờ mở cửa   ← main
```

- Mỗi commit trỏ về **cha** của nó: mũi tên đi ngược thời gian.
- **Nhánh chỉ là một cái tên** gắn vào một commit. Tạo nhánh không chép file nào, nên gần như tức thì.
- Merge commit có hai cha ([bài 5](05-branch-merge.md)).
- `HEAD` là "tôi đang đứng ở đâu", thường trỏ vào một nhánh.

### 6. Vòng đời của một file

| Trạng thái | Nghĩa | `git status --short` |
|---|---|---|
| Untracked | Git thấy nhưng chưa theo dõi | `??` |
| Staged, file mới | Sẽ vào commit kế tiếp | `A ` |
| Modified | Đã sửa, **chưa** stage | ` M` |
| Staged | Đã sửa, đã stage | `M ` |
| Cả hai | Stage xong lại sửa tiếp | `MM` |
| Sạch | Giống commit gần nhất | (không hiện) |

Hai cột ký tự chính là hai khu vực: cột **trái** là staging, cột **phải** là thư mục làm việc.

---

## 💻 Thử tay: một vòng trọn vẹn

Gõ lại, đừng copy. Kết quả bên dưới là kết quả thật. Mã commit của bạn sẽ khác vì có tên và giờ của bạn.

> Trên Windows bạn có thể thấy `warning: LF will be replaced by CRLF`. Nó vô hại ở đây; [bài 2](02-setup-config.md) giải thích và xử lý dứt điểm.

### Bước 1: Repo đầu tiên

```bash
git init -b main bookstore && cd bookstore
git config user.name  "An Nguyen"            # chỉ cho repo này; cấu hình chung ở bài 2
git config user.email "an@bookstore.vn"

echo 'Nha gia kim: 79000' > prices.txt
echo '# Bookstore' > README.md
git add prices.txt
git status --short
```

```
A  prices.txt
?? README.md
```

```bash
git add README.md
git commit -m "Thêm bảng giá"
```

```
[main (root-commit) a279452] Thêm bảng giá
 2 files changed, 2 insertions(+)
```

### Bước 2: Thấy tận mắt ba khu vực

```bash
echo 'Nha gia kim: 85000' > prices.txt
git add prices.txt                           # staging đang giữ 85000
echo 'Nha gia kim: 89000' > prices.txt       # sửa tiếp, KHÔNG add
git status --short
```

```
MM prices.txt
```

Lúc này có **ba phiên bản** của cùng một file:

| Khu vực | Nội dung | Xem bằng |
|---|---|---|
| Commit gần nhất | 79000 | `git show HEAD:prices.txt` |
| Staging | 85000 | `git show :prices.txt` |
| Thư mục làm việc | 89000 | `cat prices.txt` |

```bash
git diff                 # thư mục làm việc so với staging:   85000 → 89000
git diff --staged        # staging so với commit gần nhất:    79000 → 85000
git commit -m "Tăng giá lên 85.000"
git show HEAD:prices.txt
```

```
Nha gia kim: 85000
```

Commit lấy từ **staging**, không lấy từ thư mục làm việc. File trên màn hình ghi 89000, commit ghi 85000. Đây là nguồn gốc của câu "rõ ràng em đã sửa rồi mà".

```bash
git commit -am "Tăng giá lên 89.000"         # -a: tự stage mọi file ĐANG được theo dõi. File mới thì không
git log --oneline
```

```
4d86b6e Tăng giá lên 89.000
1f94d7e Tăng giá lên 85.000
a279452 Thêm bảng giá
```

### Bước 3: Kiểm chứng "commit là ảnh chụp"

```bash
git ls-tree HEAD~1       # HEAD~1: commit trước commit hiện tại
git ls-tree HEAD
```

```
100644 blob 5dd9969ddb9be73dbba23d812dbd5dfecda446a0	README.md
100644 blob de7713bb3d08d23a0ccffe95c7ac6435020ca79a	prices.txt

100644 blob 5dd9969ddb9be73dbba23d812dbd5dfecda446a0	README.md
100644 blob 1ccdff67e3352b1ca9c945c2323f3f44dad085c3	prices.txt
```

`README.md` có mặt trong cả hai commit dù commit sau không đụng tới nó, và trỏ tới **cùng một** bản. Nếu bạn gõ đúng nội dung như trên, mã `5dd9969` trên máy bạn **cũng giống hệt**, vì nó chỉ phụ thuộc vào nội dung.

### Bước 4: Hai nhánh

```bash
git switch -c khuyen-mai                     # tạo nhánh và chuyển sang
echo 'Giam 10%' > sale.txt
git add sale.txt && git commit -m "Thêm khuyến mãi"

git switch main
ls                                           # sale.txt biến mất khỏi thư mục!
echo 'Mo cua 8h' >> README.md
git commit -am "Thêm giờ mở cửa"
git log --oneline --graph --all
```

```
* b598666 Thêm khuyến mãi
| * c2b2b66 Thêm giờ mở cửa
|/
* 4d86b6e Tăng giá lên 89.000
* 1f94d7e Tăng giá lên 85.000
* a279452 Thêm bảng giá
```

`sale.txt` không mất. Nó nằm trong ảnh chụp của nhánh kia; `git switch khuyen-mai` là thấy lại.

### Bước 5: Một "server" ngay trên máy

Remote không nhất thiết phải là GitHub. Nó chỉ là một repo khác, có thể nằm ở thư mục bên cạnh:

```bash
git init --bare -b main ../server.git        # bare: repo không có thư mục làm việc, chỉ để nhận push
git remote add origin ../server.git
git push -u origin main
```

Giờ tái hiện sai lầm của An:

```bash
echo 'Lien he: 1900' >> README.md
git commit -am "Thêm số điện thoại"
git status
```

```
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)
```

`ahead … by 1 commit` là dòng An đã thấy hàng trăm lần mà không đọc. Hỏi thẳng xem cái gì chưa gửi:

```bash
git log --oneline origin/main..main          # có ở main, chưa có ở origin/main
git clone ../server.git ../may-khac          # đóng vai một máy khác: KHÔNG có commit vừa rồi
```

Và nhánh `khuyen-mai` thì sao? `push` ở trên chỉ gửi `main`. Mỗi nhánh phải được push riêng.

---

## 🛒 Áp dụng vào bookstore

Sau vụ laptop, team thống nhất ba thói quen:

| Thói quen | Vì sao |
|---|---|
| **Push nhánh của mình cuối mỗi ngày**, dù chưa xong | Nhánh riêng thì được phép dở dang. Push là sao lưu |
| Mở pull request dạng **draft** từ ngày đầu | Đồng nghiệp thấy hướng đi sớm, CI chạy sớm |
| Đọc `git status` trước khi gập máy | Nó nói đủ: cái gì chưa stage, chưa commit, chưa push |

Tìm mọi commit còn nằm trên máy mà chưa push ở bất cứ nhánh nào:

```bash
git log --oneline --branches --not --remotes
```

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Tưởng `commit` là đã lên server | Mất máy là mất việc | `push`, đọc dòng `ahead` |
| Sửa file sau khi `add` rồi commit luôn | Commit thiếu phần sửa sau | `git status --short`, thấy `MM` thì `add` lại |
| `git commit -am` với file mới | File mới không vào commit, CI báo thiếu | `git add` file mới |
| Để repo Git trong Dropbox, OneDrive | Hai bên cùng ghi vào `.git`, repo hỏng | Dùng remote để đồng bộ |
| Xóa thư mục `.git` để "làm lại" | Mất toàn bộ lịch sử và mọi thứ chưa push | [Bài 9](09-undo-recovery.md) |
| `git init` trong thư mục người dùng | Cả ổ đĩa thành một repo | Kiểm tra bằng `git rev-parse --show-toplevel` |

---

## 💼 Câu hỏi phỏng vấn

**1. Git khác GitHub thế nào?**
<details><summary>Đáp án</summary>

Git là chương trình quản lý phiên bản phân tán, chạy hoàn toàn trên máy. GitHub là dịch vụ lưu trữ repo Git, thêm pull request, phân quyền, issue, CI. Dùng Git không cần GitHub, và có thể đổi sang GitLab hoặc server riêng mà lịch sử giữ nguyên.
</details>

**2. Staging area để làm gì?**
<details><summary>Đáp án</summary>

Là bản nháp của commit kế tiếp, nằm giữa thư mục làm việc và repo. Nó cho phép chọn từng file, thậm chí từng đoạn, để mỗi commit chỉ chứa một thay đổi có nghĩa, và xem lại bằng `git diff --staged` trước khi commit. Commit lấy nội dung từ staging, không phải từ thư mục làm việc.
</details>

**3. Commit lưu phần khác biệt hay lưu toàn bộ?**
<details><summary>Đáp án</summary>

Về mô hình, commit trỏ tới ảnh chụp toàn bộ cây thư mục. File không đổi được dùng chung vì định danh theo nội dung. Diff được tính khi cần. Ở tầng lưu trữ, Git có nén bằng delta trong packfile để tiết kiệm chỗ, nhưng đó là chi tiết cài đặt, độc lập với lịch sử commit.
</details>

**4. Nhánh trong Git là gì, và vì sao tạo nhánh rất nhanh?**
<details><summary>Đáp án</summary>

Là một con trỏ có tên, trỏ tới một commit và tự tiến lên khi commit mới được tạo trên nhánh đó. Tạo nhánh chỉ là ghi ra một mã commit, không sao chép file nào.
</details>

**5. `git diff`, `git diff --staged`, `git diff HEAD` khác nhau thế nào?**
<details><summary>Đáp án</summary>

`git diff` so thư mục làm việc với staging: phần chưa stage. `git diff --staged` so staging với commit gần nhất: phần sẽ vào commit. `git diff HEAD` so thư mục làm việc với commit gần nhất: tất cả thay đổi, đã stage hay chưa.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Làm lại năm bước ở trên mà không nhìn tài liệu. Trước mỗi lệnh, nói thành tiếng: dữ liệu sẽ đi từ khu vực nào sang khu vực nào.
2. Tạo trạng thái `MM` cho một file, rồi dự đoán kết quả của `git diff`, `git diff --staged` và `git diff HEAD` trước khi chạy.

**Trung bình**
3. Tạo hai file **cùng nội dung** khác tên, commit, rồi chạy `git ls-tree HEAD`. Hai mã blob thế nào? Điều đó nói gì về cách Git lưu file?
4. Trên một repo thật của bạn, chạy `git log --oneline --branches --not --remotes`. Có gì sẽ mất nếu máy hỏng ngay bây giờ?

**Nâng cao**
5. Dùng hai thư mục đóng vai hai người, cùng một `server.git`. Cho cả hai commit rồi push. Người thứ hai nhận thông báo gì, và vì sao Git không tự ghép? (Lời giải ở [bài 7](07-remotes.md).)
6. Giải thích cho một người chưa biết Git vì sao "sửa message của một commit cũ" lại làm đổi mã của **mọi** commit sau nó.

---

## 🔗 Tài liệu tham khảo

- Pro Git: [What is Git?](https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F) · [Recording Changes to the Repository](https://git-scm.com/book/en/v2/Git-Basics-Recording-Changes-to-the-Repository)
- [gitglossary](https://git-scm.com/docs/gitglossary) · [`git status`](https://git-scm.com/docs/git-status) · [`git diff`](https://git-scm.com/docs/git-diff)
- [Commits are snapshots, not diffs](https://github.blog/open-source/git/commits-are-snapshots-not-diffs/) (GitHub Blog)
- Liên quan trong repo: [CI/CD bài 2: Git & quy trình pull request](../11-ci-cd/02-git-pull-request.md)
