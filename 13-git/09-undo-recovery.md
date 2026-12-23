# Bài 9: Quay lui và cứu hộ ⭐

> Chuyên đề: Git · [← Bài trước](08-rebase-history.md) · [Roadmap](ROADMAP.md) · [Bài sau →](10-history-bisect.md)

> **Bối cảnh:** 17 giờ 40, Khoa muốn bỏ một commit thử nghiệm và gõ `git reset --hard HEAD~3`. Đáng lẽ là `~1`. Hai commit của cả ngày biến mất. Khoa hoảng, gõ thêm `git clean -fdx`, rồi `git gc`, rồi xóa thư mục và clone lại. Hai commit kia **đang nằm an toàn** sau lệnh đầu tiên, tìm lại mất mười giây. Bốn lệnh tiếp theo mới là thứ giết chúng. Khi có tai nạn với Git, điều tệ nhất thường là những gì ta làm trong hai phút hoảng loạn sau đó.

## 🎯 Mục tiêu

- Chọn đúng giữa `restore`, `reset`, `revert`.
- Cứu commit, nhánh, stash, và cả file mới chỉ `add`.
- Revert một merge, và hiểu cái bẫy khi merge lại nó.
- Khôi phục nhánh bị force push đè.
- Biết thứ gì không cứu được.

---

## 📚 Lý thuyết

### 0. Trước tiên: đừng làm gì thêm

1. **Dừng gõ lệnh.** Đặc biệt không `gc`, không `clean`, không xóa thư mục.
2. Chép cả thư mục repo sang chỗ khác. Mất vài giây, và mọi sai lầm tiếp theo đều quay lại được.
3. `git status`, rồi `git reflog`.

### 1. Ba lệnh, ba việc

| Muốn | Lệnh | Đổi lịch sử? |
|---|---|---|
| Bỏ thay đổi **trong file** | `git restore` | Không |
| Dời **nhánh** về commit khác | `git reset` | Có: chỉ cho nhánh chưa ai dùng |
| Hủy một commit **đã chia sẻ** | `git revert` | Không: thêm commit mới làm ngược lại |

```bash
git restore P.java                         # bỏ thay đổi chưa stage. KHÔNG CỨU ĐƯỢC
git restore --staged P.java                # bỏ khỏi staging, giữ thay đổi
git restore --source=HEAD~3 P.java         # lấy file từ 3 commit trước
git restore -p P.java                      # chọn từng đoạn để bỏ
```

### 2. Ba kiểu `reset`

`git reset HEAD~1`, khi commit cuối có sửa file và bạn còn thêm một thay đổi chưa commit:

| | Nhánh | Staging | File | Dùng khi |
|---|---|---|---|---|
| `--soft` | Lùi | Giữ | Giữ | Muốn commit lại gọn hơn |
| `--mixed` (mặc định) | Lùi | Về theo nhánh | Giữ | Muốn chọn lại từ đầu |
| `--hard` | Lùi | Về theo nhánh | **Về theo nhánh** | Muốn bỏ hết |

`--hard` xóa **hai** thứ khác nhau: commit (cứu được) và thay đổi **chưa commit** (không). Vì vậy luôn `git status` trước. An toàn hơn: `git reset --keep`, làm cùng việc nhưng từ chối nếu sẽ đè thay đổi chưa commit.

### 3. Bảng cứu hộ

| Đã xảy ra | Cứu bằng |
|---|---|
| `reset --hard` nhầm | `git reflog`, rồi `git reset --hard 'HEAD@{1}'` |
| Rebase hoặc merge hỏng, chưa làm gì thêm | `git reset --hard ORIG_HEAD` |
| `--amend` nhầm | `git reset --soft 'HEAD@{1}'` |
| Xóa nhầm nhánh | `git branch ten <mã>`; mã in ra lúc xóa, hoặc trong reflog |
| Commit nhầm vào `main` | Mục 4 |
| Commit ở detached HEAD | `git branch ten <mã trong reflog>` |
| Xóa nhầm stash | `git fsck`, mục 5 |
| `add` rồi bị `reset --hard` | `git fsck --lost-found`, mục 5 |
| Xóa file đã commit | `git restore file` |
| Sửa mà **chưa từng** `add` | Git chịu. Thử Local History của IDE |

`HEAD@{1}` nghĩa là "chỗ tôi đứng trước lần di chuyển gần nhất". Nếu bạn đã gõ thêm lệnh thì số sẽ khác: **đọc reflog, dùng mã commit**, đừng đoán số.

PowerShell coi `@{…}` là cú pháp riêng, nên luôn đặt trong dấu nháy.

### 4. Commit nhầm vào `main`

Chưa push:

```bash
git branch feature/ma-giam-gia         # đặt nhãn cho commit
git reset --keep origin/main           # đưa main về
git switch feature/ma-giam-gia
```

Đã push: dùng `git revert`, rồi làm lại trên nhánh. Đừng force push `main`.

### 5. Khi reflog không có: `fsck`

Thứ đã `git add` nhưng chưa commit vẫn có blob trong kho:

```bash
git fsck --lost-found
```

```
dangling blob 04bad44208ef99afe70e0ee933079228f65b87fb
```

Nội dung được chép vào `.git/lost-found/other/`. Tên file đã mất, nên tìm bằng `grep`.

Stash thực chất là commit, nên cứu như commit:

```bash
git fsck --unreachable --no-reflogs | awk '/commit/ {print $3}' \
  | xargs git log --no-walk --oneline
```

```
89ecd03 index on main: af11fcb A
4dba6c8 WIP on main: af11fcb A          ← đây
```

```bash
git stash apply 4dba6c8
```

### 6. `revert`: hủy một cách công khai

```bash
git revert 0022820                     # tạo commit làm ngược lại
git revert --no-commit A^..B           # hủy một khoảng (gồm cả A), gộp vào một commit
git commit -m "Hủy tính năng mã giảm giá, sự cố #512"
```

Khi production đang cháy, revert là lựa chọn đúng: nhanh, ai cũng thấy, không phá máy ai. Tìm nguyên nhân sau.

Nhưng nhớ: revert code **không** revert dữ liệu đã ghi, message đã gửi, hay migration đã chạy.

### 7. Revert một merge, và cái bẫy

```
error: commit 9c2792a… is a merge but no -m option was given.
```

Merge có hai cha, nên phải nói rõ bên nào là "chính":

```bash
git revert -m 1 <merge>                # 1 = cha thứ nhất = giữ main, bỏ nhánh được merge vào
```

Giờ tới cái bẫy. Bạn sửa lỗi trên nhánh cũ, thêm commit `X2`, và merge lại. Chạy thật cho thấy:

```
sau khi merge lại:    f  x2  y        ← có x2, nhưng KHÔNG CÓ x
```

Vì sao? Với Git, commit `X` **đã nằm trong lịch sử của main** rồi, nên không cần đưa vào nữa. Commit revert đã bỏ nội dung của nó, và chẳng có gì đưa lại. Phần lớn tính năng biến mất trong im lặng.

Cách đúng là **revert cái revert** trước, rồi mới merge phần mới:

```bash
git revert <commit-revert>             # Git đặt tên: Reapply "Merge branch 'x'"
git merge x
```

Với squash merge thì không có bẫy này: commit bình thường, revert bình thường, và làm lại trên nhánh mới.

---

## 💻 Bị force push đè

An force push, hai commit của Bình biến mất khỏi remote. Chúng vẫn còn ở ít nhất một trong bốn nơi:

| Nơi | Cách lấy |
|---|---|
| **Máy của Bình** | Nhánh cục bộ còn nguyên, miễn là Bình **chưa** `reset` |
| Máy ai đã fetch trước đó | `git reflog show origin/feature/thanh-toan` |
| Terminal của An | Dòng `+ 876f5f8...95ce0a5 main -> main (forced update)`: số đầu là mã cũ |
| GitHub | Trang Activity của repo, log CI, trang pull request: có mã commit, `git fetch origin <mã>` thường vẫn lấy được |

Thử tay:

```bash
git init --bare -b main srv.git; git clone srv.git an; git clone srv.git binh
for n in an binh; do git -C $n config user.name $n; git -C $n config user.email $n@bookstore.vn; done
cd an;      echo 1 > f; git add .; git commit -m "Đầu tiên"; git push
cd ../binh; git pull; echo b > b; git add .; git commit -m "Hai giờ của Bình"; git push
cd ../an;   git commit --amend -m "An sửa message"; git push --force

cd ../binh; git fetch
git reflog show origin/main                            # "forced-update": trước đó là gì?
git log --oneline origin/main..main                    # commit của mình, và bản cũ của An
git rebase --onto origin/main HEAD~1                   # đặt commit của mình lên bản mới
git push
git log --oneline
```

Lần này Bình `push` bình thường, không cần force: nhánh đã nối tiếp remote.

Cứu một `reset --hard` nhầm, và thứ chưa commit:

```bash
git init -b main ../cuu; cd ../cuu
git config user.name Khoa; git config user.email khoa@bookstore.vn
for i in 1 2 3 4; do echo $i > f; git add .; git commit -m "Việc $i"; done
git reset --hard HEAD~3                                # hỏng rồi
git reflog
git reset --hard "HEAD@{1}"                            # có lại đủ 4
git log --oneline

echo "đã add, chưa commit" > quy; git add quy
git reset --hard                                       # mất file
git fsck --lost-found
cat .git/lost-found/other/*                            # vẫn còn
```

---

## 🛒 Áp dụng vào bookstore

Thẻ cứu hộ dán cạnh màn hình:

```
1. DỪNG. Không gc, không clean, không xóa thư mục.
2. cp -r repo repo-du-phong
3. git status ; git reflog
4. Đặt nhãn cho thứ tìm được: git branch cuu <mã>
5. Rồi mới sửa.
```

| Quy ước | Lý do |
|---|---|
| Commit `wip` trước khi đi ăn trưa, trước mỗi thao tác lạ | Đã commit là cứu được, chưa commit thì không |
| Push nhánh cuối ngày | Reflog không giúp được khi hỏng ổ đĩa |
| Production hỏng: revert trước, điều tra sau | Khách không chờ bạn debug |
| Revert một merge: ghi rõ trong message "muốn đưa lại phải revert commit này" | Người làm lại sẽ là người khác |

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| `reset --hard` khi chưa xem `status` | Mất thay đổi chưa commit | `git stash` hoặc `reset --keep` |
| `git clean -fdx` để "cho sạch" | Xóa cả `.env`, cấu hình cục bộ | `git clean -nd` xem trước; bỏ `x` |
| Xóa thư mục, clone lại | Mất reflog, stash, nhánh chưa push | Cứu trước |
| `reset` rồi force push `main` để hủy commit | Hỏng máy cả team | `git revert` |
| Merge lại nhánh đã revert | Thiếu tính năng trong im lặng | Revert cái revert |
| Tưởng `restore` hoàn tác được | Mất thật | `git diff` trước khi bỏ |

---

## 💼 Câu hỏi phỏng vấn

**1. `reset`, `revert`, `restore` khác nhau thế nào?**
<details><summary>Đáp án</summary>

`restore` đổi nội dung file trong thư mục làm việc hoặc staging. `reset` dời con trỏ nhánh, có thể kèm staging và file, nên viết lại lịch sử. `revert` tạo commit mới đảo ngược một commit cũ, an toàn cho nhánh dùng chung.
</details>

**2. `reset --soft`, `--mixed`, `--hard`?**
<details><summary>Đáp án</summary>

Cả ba đều dời nhánh. `--soft` giữ staging và file. `--mixed` đưa staging về theo nhánh, giữ file. `--hard` đưa cả staging và file về theo nhánh, nên mất thay đổi chưa commit.
</details>

**3. Lỡ `reset --hard` mất ba commit. Cứu thế nào?**
<details><summary>Đáp án</summary>

Commit vẫn trong kho. Xem `git reflog` để lấy mã trước khi reset, rồi `git reset --hard <mã>` hoặc tạo nhánh tại đó. Không chạy `gc`. Thay đổi chưa commit thì không cứu được, trừ phần đã `add`, tìm bằng `git fsck --lost-found`.
</details>

**4. Đã revert một merge, sửa xong merge lại nhánh thì thiếu code. Vì sao?**
<details><summary>Đáp án</summary>

Các commit cũ của nhánh đã nằm trong lịch sử đích nên Git không đưa lại; nội dung của chúng đã bị commit revert loại bỏ. Phải revert chính commit revert đó, rồi merge phần mới.
</details>

**5. Đồng nghiệp force push đè mất commit của bạn. Làm gì?**
<details><summary>Đáp án</summary>

Không reset theo remote. Commit còn trên nhánh cục bộ của mình hoặc trong `git reflog show origin/<nhánh>`. Tạo nhánh giữ lại, fetch, đặt commit lên bản mới bằng rebase `--onto` hoặc cherry-pick, rồi push. Sau đó bật luật chặn force push và dùng `--force-with-lease`.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Tạo một commit rồi thử `--soft`, `--mixed`, `--hard`; sau mỗi lần xem `git status` và nội dung file, rồi quay lại bằng reflog.
2. Xóa một nhánh chưa merge và khôi phục nó **không** dùng mã in ra lúc xóa.

**Trung bình**
3. Diễn lại bẫy revert merge ở mục 7, rồi sửa đúng cách.
4. Xóa một stash có cả file chưa theo dõi. Cứu lại đủ cả hai phần.

**Nâng cao**
5. Tổ chức "diễn tập cứu hộ" 30 phút cho team: mỗi người nhận một repo hỏng theo một kiểu khác nhau. Đo thời gian.

---

## 🔗 Tài liệu tham khảo

- [`git reset`](https://git-scm.com/docs/git-reset) · [`git revert`](https://git-scm.com/docs/git-revert) · [`git restore`](https://git-scm.com/docs/git-restore) · [`git fsck`](https://git-scm.com/docs/git-fsck)
- Pro Git: [Reset Demystified](https://git-scm.com/book/en/v2/Git-Tools-Reset-Demystified) · [Undoing Merges](https://git-scm.com/book/en/v2/Git-Tools-Advanced-Merging#_undoing_merges)
- [How to revert a faulty merge](https://github.com/git/git/blob/master/Documentation/howto/revert-a-faulty-merge.adoc), thư của Linus Torvalds
- [Oh Shit, Git!?!](https://ohshitgit.com/)
