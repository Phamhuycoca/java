# Bài 4: Bên trong Git ⭐

> Chuyên đề: Git · [← Bài trước](03-commits-staging.md) · [Roadmap](ROADMAP.md) · [Bài sau →](05-branch-merge.md)

> **Bối cảnh:** Để xem một phiên bản cũ, Chi gõ `git checkout 79882ad`. Git in ra mười dòng về "detached HEAD", Chi bỏ qua. Thấy một lỗi, Chi sửa luôn tại chỗ, commit, rồi về `main`. Commit biến mất: không có trong `git log`, không có trong nhánh nào. Chi làm lại từ đầu, mất cả buổi chiều. Commit đó vẫn nằm nguyên trên ổ đĩa suốt thời gian ấy. Tìm nó mất **năm giây**, nếu biết Git cất đồ ở đâu.

## 🎯 Mục tiêu

- Biết bốn loại đối tượng của Git, tự tay mở chúng ra xem.
- Hiểu nhánh, tag, `HEAD` chỉ là **con trỏ**.
- Không còn sợ detached HEAD.
- Biết vì sao commit gần như không mất được, và khi nào thì mất thật.
- Suy ra được một lệnh làm gì, thay vì học thuộc.

---

## 📚 Lý thuyết

### 1. Một kho khóa–giá trị

Trong `.git/objects`, mọi thứ được lưu dưới tên là mã băm của **chính nội dung nó**. Bốn loại:

```
tag v1.0 ──▶ commit 79882ad ──▶ tree 7c3c6a8 ──┬─▶ blob c19d85c   nội dung prices.txt
             tác giả, giờ,       tên file,     │
             message, cha        quyền         └─▶ tree 3521f1e ──▶ blob …   src/A.java
```

| Loại | Chứa | Không chứa |
|---|---|---|
| Blob | Nội dung file | Tên file, quyền |
| Tree | Danh sách tên, quyền, mã của blob hoặc tree con | – |
| Commit | Mã một tree, mã commit cha, tác giả, message | Diff |
| Tag có chú thích | Mã một đối tượng, người tạo, message | – |

Hai hệ quả:
- Đổi tên file mà giữ nội dung: blob **không đổi**, chỉ tree đổi. Git không "ghi lại" việc đổi tên; nó **đoán** khi hiển thị, dựa trên độ giống nhau.
- Mã của commit phụ thuộc vào tree và vào cha. Vì vậy một mã commit xác nhận **toàn bộ** nội dung và lịch sử phía sau nó.

### 2. Ref: tên đặt cho một mã

Không ai nhớ `79882ad95e9a…`, nên Git có ref: một cái tên trỏ tới một mã.

| Ref | Là | Tự di chuyển khi |
|---|---|---|
| Nhánh, `refs/heads/main` | Con trỏ tới commit | Bạn commit trên nhánh đó |
| Nhánh theo dõi, `refs/remotes/origin/main` | Remote ở đâu **lần cuối bạn hỏi** | `fetch`, `push` |
| Tag, `refs/tags/v1.0` | Con trỏ cố định | Không bao giờ |
| `HEAD` | "Tôi đang ở đâu": thường trỏ tới một **nhánh** | `switch`, `checkout` |

```bash
cat .git/HEAD                    # ref: refs/heads/main
cat .git/refs/heads/main         # 79882ad95e9a4ecb5c63edc7640d919dfc6e380d
```

Cả một nhánh là **một dòng chữ**. Đó là lý do tạo và xóa nhánh nhanh như vậy, và vì sao xóa nhánh không xóa commit: bạn chỉ bóc cái nhãn đi.

> Đọc trực tiếp file trong `.git` là để học. Trong script, dùng `git rev-parse main` và `git symbolic-ref HEAD`: Git có thể dồn ref vào `packed-refs`, và Git 3.0 dự kiến dùng cách lưu khác (reftable).

### 3. Commit thật ra làm gì?

```
1. Ghi blob cho nội dung file         (git add đã làm bước này rồi)
2. Ghi tree từ staging
3. Ghi commit: tree + cha là HEAD hiện tại + message
4. Dời nhánh mà HEAD đang trỏ tới sang commit mới
```

Chú ý bước 1: `git add` **đã lưu** nội dung vào kho. File từng được `add` rồi bị mất vẫn cứu được ([bài 9](09-undo-recovery.md)).

Và gần như mọi lệnh "đáng sợ" chỉ là ghi thêm đối tượng rồi dời con trỏ:

| Lệnh | Thực chất |
|---|---|
| `git branch x` | Ghi một con trỏ |
| `git commit --amend` | Tạo commit mới cùng cha, dời nhánh |
| `git reset <commit>` | Dời nhánh |
| `git rebase` | Tạo lại từng commit ở chỗ khác, rồi dời nhánh |
| `git merge` | Tạo commit có hai cha, dời nhánh |

Không lệnh nào ở đây **sửa** hay **xóa** commit cũ.

### 4. Detached HEAD

Bình thường `HEAD` trỏ tới nhánh, nhánh trỏ tới commit. Khi bạn chuyển tới một commit hoặc tag cụ thể, `HEAD` trỏ **thẳng** vào commit:

```
Bình thường                         Detached
HEAD ──▶ main ──▶ 79882ad           HEAD ──▶ 79882ad ◀── main
commit mới: main đi theo            commit mới: HEAD đi, KHÔNG nhánh nào đi theo
```

Đây không phải lỗi. Nó hợp để xem, build lại, thử nghiệm. Chỉ nguy hiểm khi commit ở đó rồi bỏ đi: không có tên nào trỏ tới commit mới.

```bash
git switch --detach v1.0         # switch bắt bạn nói rõ, không rơi vào tình trạng này do vô ý
git switch -c sua-loi            # muốn giữ những gì đã commit: đặt tên cho nó
```

### 5. Reflog: nhật ký của con trỏ

Mỗi lần `HEAD` hoặc một nhánh di chuyển, Git ghi lại một dòng:

```bash
git reflog
```

```
79882ad HEAD@{0}: checkout: moving from 5f57e41… to main
5f57e41 HEAD@{1}: commit: mo coi                      ← commit "đã mất" của Chi
79882ad HEAD@{2}: checkout: moving from thu to HEAD~1
```

```bash
git branch cuu 5f57e41           # đặt lại một cái tên. Xong.
```

Reflog **chỉ có trên máy bạn**, không được push, không có trong bản clone mới.

### 6. Khi nào thì mất thật?

`git gc` dọn những đối tượng không còn tên nào dẫn tới, kể cả qua reflog. Thời hạn mặc định:

| | Giữ |
|---|---|
| Mục reflog của commit vẫn nằm trong nhánh | 90 ngày |
| Mục reflog của commit không còn thuộc nhánh nào | **30 ngày** |
| Đối tượng không có trong reflog | 2 tuần |

Vậy câu trả lời thực dụng: **đã commit thì bạn có khoảng 30 ngày để hối hận.** Thứ chưa từng `add` thì không có giây nào.

### 7. Cách gọi tên commit

| Viết | Nghĩa |
|---|---|
| `HEAD~1`, `HEAD~3` | Lùi 1, 3 đời theo cha **thứ nhất** |
| `HEAD^2` | Cha **thứ hai**: nhánh được merge vào |
| `main@{1}` | `main` trước lần di chuyển gần nhất |
| `main@{yesterday}` | `main` ngày hôm qua, trên máy bạn |
| `@{u}` | Nhánh remote tương ứng |
| `A..B` | Commit có ở B, không có ở A |
| `A...B` | Commit có ở một trong hai, không phải cả hai |
| `:prices.txt` | File đó trong staging |
| `main:prices.txt` | File đó ở `main` |

Trong `cmd.exe`, dấu `^` là ký tự đặc biệt: dùng `~`, hoặc đặt trong ngoặc kép. PowerShell thì cần ngoặc cho `@{u}`.

---

## 💻 Thử tay: mở nắp máy

```bash
git init -b main bentrong && cd bentrong
git config user.name An && git config user.email an@bookstore.vn
echo 'Nha gia kim: 79000' > prices.txt
mkdir src && echo 'class A{}' > src/A.java
git add . && git commit -m "Đầu tiên"

git cat-file -t HEAD                     # commit
git cat-file -p HEAD                     # tree …, author …, message
git cat-file -p 'HEAD^{tree}'            # nội dung cây
git cat-file -p HEAD:prices.txt          # nội dung blob
```

Tự tính ra mã mà không cần Git:

```bash
echo 'Nha gia kim: 79000' | git hash-object --stdin
printf 'blob 19\0Nha gia kim: 79000\n' | sha1sum
```

```
c19d85ce3db0774d0120f7b38f16035a84626b5b
c19d85ce3db0774d0120f7b38f16035a84626b5b *-
```

Mã Git chỉ là SHA-1 của `loại`, `số byte`, ký tự rỗng, và nội dung. Không có phép màu nào.

Tạo một commit **không dùng** `git commit`, đúng bốn bước ở mục 3:

```bash
echo 'Nha gia kim: 85000' > prices.txt
git update-index --add prices.txt                        # 1. blob + staging
tree=$(git write-tree)                                   # 2. tree
commit=$(echo "Tự tay" | git commit-tree $tree -p HEAD)  # 3. commit
git update-ref refs/heads/main $commit                   # 4. dời nhánh
git log --oneline
```

Tái hiện sự cố của Chi, rồi cứu:

```bash
git switch --detach HEAD~1
git commit --allow-empty -m "Công sức cả buổi chiều"
git switch main                          # Git CẢNH BÁO: "you are leaving 1 commit behind"
git log --oneline                        # không thấy
git reflog -3                            # thấy
git branch cuu "HEAD@{1}"
git log --oneline --graph --all
```

---

## 🛒 Áp dụng vào bookstore

Ba quy ước rút ra từ mô hình này:

| Quy ước | Vì mô hình nói rằng |
|---|---|
| Triển khai và truy vết theo **mã commit**, không theo tên nhánh | Nhánh di chuyển, mã thì không. `main` hôm nay khác `main` hôm qua |
| Trước thao tác lớn: `git branch truoc-khi-rebase` | Một con trỏ miễn phí giữ mọi thứ an toàn |
| Gặp sự cố: `git reflog` **trước** khi gõ thêm bất cứ gì | Câu trả lời thường nằm ở năm dòng đầu |

Nhúng mã commit vào bản build để biết production đang chạy gì: [CI/CD bài 7](../11-ci-cd/07-artifacts-versioning-release.md).

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Bỏ qua cảnh báo detached HEAD | Commit không có tên | `git switch -c <tên>` trước khi rời đi |
| Tưởng xóa nhánh là xóa commit | Hoảng, hoặc tưởng đã xóa được secret | Commit còn đó; đặt nhãn lại là thấy |
| Sửa tay file trong `.git` | Hỏng repo | Dùng lệnh Git |
| `git gc --prune=now` khi vừa mất dữ liệu | Xóa luôn thứ đang tìm | Đừng dọn cho tới khi cứu xong |
| Dựa vào reflog như bản sao lưu | Mất máy là mất | Push nhánh |
| Script đọc `.git/HEAD` | Hỏng với worktree, reftable | `git rev-parse` |

---

## 💼 Câu hỏi phỏng vấn

**1. Git có những loại đối tượng nào?**
<details><summary>Đáp án</summary>

Blob giữ nội dung file, tree giữ danh sách tên và quyền trỏ tới blob hoặc tree con, commit trỏ tới một tree, commit cha và thông tin tác giả, tag có chú thích trỏ tới một đối tượng kèm message. Tất cả định danh bằng mã băm của nội dung và không bao giờ bị sửa.
</details>

**2. Detached HEAD là gì? Có nguy hiểm không?**
<details><summary>Đáp án</summary>

Là khi HEAD trỏ thẳng vào một commit thay vì một nhánh. Bình thường khi xem bản cũ hoặc trong CI. Rủi ro là commit tạo ở đó không thuộc nhánh nào, nên khó tìm lại sau khi chuyển đi. Tạo nhánh để giữ, hoặc tìm lại bằng reflog.
</details>

**3. Xóa một nhánh thì commit của nó có mất không?**
<details><summary>Đáp án</summary>

Không ngay. Nhánh chỉ là con trỏ. Commit vẫn trong kho và tìm được qua reflog, cho tới khi mục reflog hết hạn, mặc định 30 ngày với commit không còn được nhánh nào dẫn tới, rồi `git gc` dọn.
</details>

**4. Vì sao đổi message của một commit cũ làm đổi mã của mọi commit sau nó?**
<details><summary>Đáp án</summary>

Mã commit được tính từ nội dung của nó, trong đó có mã commit cha. Đổi message làm đổi mã, commit con phải trỏ tới cha mới nên cũng đổi mã, và cứ thế tới đầu nhánh.
</details>

**5. Git theo dõi việc đổi tên file thế nào?**
<details><summary>Đáp án</summary>

Không lưu. Commit chỉ có ảnh chụp trước và sau. Khi hiển thị, Git so các file bị xóa và thêm, thấy giống nhau từ khoảng 50% trở lên thì coi là đổi tên. Vì vậy nên tách việc đổi tên và việc sửa nội dung nhiều thành hai commit.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Đi từ `HEAD` tới nội dung một file chỉ bằng `git cat-file -p`, từng bước một.
2. Tạo commit ở trạng thái detached, rời đi, rồi tìm lại bằng reflog.

**Trung bình**
3. Đếm số đối tượng (`git count-objects -v`) trước và sau khi: sửa một file rồi commit; đổi tên một file rồi commit. Giải thích hai con số.
4. Xóa hẳn file `.git/refs/heads/main` trong một repo nháp. Git nói gì? Khôi phục nó chỉ bằng reflog.

**Nâng cao**
5. Viết chương trình 50 dòng bằng C# hoặc Java đọc một blob từ `.git/objects`: giải nén zlib, tách phần đầu, in nội dung, và tự kiểm tra mã SHA-1.

---

## 🔗 Tài liệu tham khảo

- Pro Git: [Git Internals](https://git-scm.com/book/en/v2/Git-Internals-Plumbing-and-Porcelain) · [Git References](https://git-scm.com/book/en/v2/Git-Internals-Git-References)
- [gitrevisions: cách gọi tên commit](https://git-scm.com/docs/gitrevisions) · [`git reflog`](https://git-scm.com/docs/git-reflog) · [`git gc`](https://git-scm.com/docs/git-gc)
- [Git's database internals](https://github.blog/open-source/git/gits-database-internals-i-packed-object-store/) (GitHub Blog)
