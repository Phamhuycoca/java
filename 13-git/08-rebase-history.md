# Bài 8: Rebase và dọn lịch sử ⭐

> Chuyên đề: Git · [← Bài trước](07-remotes.md) · [Roadmap](ROADMAP.md) · [Bài sau →](09-undo-recovery.md)

> **Bối cảnh:** Pull request của Chi có 23 commit: `wip`, `wip 2`, `sửa test`, `sửa theo review`, `lại sửa`, `revert`, `thật ra không revert`. Người review bỏ cuộc sau commit thứ tư và bấm Approve. Ở team bên cạnh, Hà học được rebase và quyết định làm đẹp **nhánh `develop` chung** vào chiều thứ Sáu. Sáng thứ Hai, tám người pull về và mỗi người có hai bản của cùng 40 commit. Cùng một công cụ, một người nên dùng mà không dùng, một người dùng sai chỗ.

## 🎯 Mục tiêu

- Hiểu rebase thật ra làm gì, và chọn giữa rebase và merge.
- Dọn nhánh trước khi mở pull request: `rebase -i`, `--autosquash`.
- Dời nhánh sang nền khác bằng `--onto`; làm việc với nhánh xếp chồng.
- Dùng `cherry-pick` đúng chỗ.
- Biết `git history`, lệnh mới thay cho nhiều lần `rebase -i`.
- Thuộc quy tắc duy nhất phải nhớ về viết lại lịch sử.

---

## 📚 Lý thuyết

### 1. Rebase tạo lại commit

```
trước:   A ── M          main          sau:  A ── M              main
          └─ x ── y      feat                      └─ x' ── y'   feat
```

Git lấy từng commit của nhánh, áp lại thay đổi của nó lên nền mới, và tạo **commit mới**. `x'` giống `x` về nội dung thay đổi nhưng khác cha, nên khác mã. `x` và `y` vẫn nằm trong kho, chỉ là không ai trỏ tới ([bài 4](04-git-internals.md)).

| | Rebase | Merge |
|---|---|---|
| Lịch sử | Thẳng | Đúng như đã xảy ra |
| Commit cũ | Được thay bằng bản mới | Giữ nguyên |
| Xung đột | Có thể gặp ở **từng** commit | Một lần |
| Cần force push | Có, nếu đã push | Không |
| Test của commit cũ còn giá trị | Không chắc: nền đã đổi | Có |

### 2. Quy tắc duy nhất

> **Không viết lại commit mà người khác đang dựa vào.**

Nhánh riêng của bạn, kể cả đã push: thoải mái. `main`, `develop`, nhánh có người khác đang làm: không. Áp dụng cho mọi lệnh viết lại: `rebase`, `--amend`, `reset` rồi force push, `filter-repo`.

Điều xảy ra khi vi phạm: người khác vẫn giữ `x`, `y`; remote có `x'`, `y'`. Họ pull, Git thấy bốn commit khác nhau và trộn cả lại. Nếu bạn là nạn nhân, `git fetch` rồi `git rebase` (không tham số) thường tự bỏ được những commit trùng nội dung.

### 3. Cập nhật nhánh hằng ngày

```bash
git fetch
git rebase origin/main
git push --force-with-lease
```

Giữa chừng có xung đột thì theo [bài 6](06-conflicts.md), nhớ `ours` lúc này là `main`. Muốn bỏ: `git rebase --abort`. Xong rồi mới thấy sai: `git reset --hard ORIG_HEAD`.

### 4. `rebase -i`: biên tập trước khi gửi

```bash
git rebase -i origin/main
```

```
pick a1b2c3d Thêm bảng mã giảm giá
pick b2c3d4e wip
pick c3d4e5f Áp dụng mã ở giỏ hàng
pick d4e5f6a sửa lỗi bảng mã
```

Thứ tự từ **cũ đến mới**, ngược với `git log`. Sửa thành:

```
pick   a1b2c3d Thêm bảng mã giảm giá
fixup  d4e5f6a sửa lỗi bảng mã
pick   c3d4e5f Áp dụng mã ở giỏ hàng
drop   b2c3d4e wip
```

| Lệnh | Làm gì |
|---|---|
| `pick` | Giữ |
| `reword` | Giữ, sửa message |
| `squash` | Gộp vào commit phía trên, ghép message |
| `fixup` | Gộp vào commit phía trên, bỏ message |
| `edit` | Dừng lại ở đây để sửa hoặc chia |
| `drop` | Bỏ. Xóa cả dòng cũng là bỏ |
| `exec <lệnh>` | Chạy một lệnh tại điểm này |

Chia một commit làm hai: chọn `edit`, khi dừng thì `git reset HEAD~`, rồi `git add -p` và commit từng phần ([bài 3](03-commits-staging.md)), cuối cùng `git rebase --continue`.

Bảo đảm **mọi** commit đều build được:

```bash
git rebase --exec "dotnet build -warnaserror" origin/main     # C#
git rebase --exec "mvn -q test-compile" origin/main           # Java
```

Nó dừng ở commit đầu tiên bị hỏng.

### 5. `--fixup`: cách nhẹ nhàng hơn

Reviewer bảo sửa một chỗ thuộc commit "Thêm g". Thay vì tạo commit "sửa theo review":

```bash
git add g
git commit --fixup ":/Thêm g"            # hoặc --fixup <mã>
git rebase --autosquash origin/main
```

```
fc5fb46 fixup! Thêm g      →  sau autosquash, nó đã nhập vào "Thêm g"
```

Mẹo khi đang được review: cứ **push commit `fixup!` lên trước**, để reviewer thấy đúng phần vừa sửa; chỉ autosquash ngay trước khi merge. Team dùng squash merge thì bỏ luôn bước cuối. Bật `rebase.autoSquash` thì `rebase -i` tự sắp sẵn.

### 6. `--onto`: dời sang nền khác

Bạn tạo `t3` từ `t1`. Rồi `t1` được **squash** vào `main`. Rebase thường sẽ xung đột, vì Git cố áp lại commit của `t1` mà `main` đã có dưới dạng khác. Nói rõ cho nó chỉ dời phần của `t3`:

```bash
git rebase --onto main t1 t3
#                 │    │  └── nhánh cần dời
#                 │    └───── bỏ mọi thứ tới hết điểm này
#                 └────────── nền mới
```

Nhớ câu: "lấy những gì có ở `t3` mà không có ở `t1`, đặt lên `main`".

Nhánh `t1` đã xóa? Dùng mã commit cuối của nó, xem trong `git reflog` hoặc trang pull request.

### 7. Nhánh xếp chồng

Tính năng lớn chia thành `t1` ← `t2` ← `t3`, mỗi cái một pull request nhỏ. Rebase từng nhánh một rất cực. Đứng ở nhánh trên cùng:

```bash
git switch t3
git rebase --update-refs main
```

```
Updated the following refs with --update-refs:
	refs/heads/t1
	refs/heads/t2
```

Mọi nhánh ở giữa được dời theo (Git 2.38 trở lên). Bật luôn: `git config --global rebase.updateRefs true`.

### 8. `cherry-pick`

Chép **thay đổi** của một commit sang nhánh hiện tại, thành commit mới:

```bash
git switch release/2.4
git cherry-pick -x 647688d
```

`-x` ghi thêm `(cherry picked from commit 647688d…)` vào message. Luôn dùng nó khi đưa bản sửa sang nhánh phát hành, để sau này còn lần ra gốc.

Đúng chỗ: đưa hotfix từ `main` về bản phát hành cũ. Sai chỗ: dùng thay merge để "chọn vài tính năng" đưa lên production. Các commit phụ thuộc nhau, và hai nhánh sẽ lệch dần cho tới khi không ai biết cái gì ở đâu. Dùng feature flag cho việc đó.

### 9. `git history`: lệnh mới

Từ Git 2.54, có một lệnh riêng cho những việc hay phải nhờ tới `rebase -i`:

| Việc | Lệnh | Có từ |
|---|---|---|
| Sửa message một commit cũ | `git history reword <commit>` | 2.54 |
| Chia một commit làm hai | `git history split <commit>` | 2.54 |
| Nhập phần đang stage vào commit cũ | `git history fixup <commit>` | 2.55 |
| Bỏ một commit | `git history drop <commit>` | 2.56 |
| Gộp một khoảng commit | `git history squash HEAD~3..HEAD` | 2.98 |

Khác `rebase` ở ba điểm: **tự cập nhật mọi nhánh** xuất phát từ commit đó; gặp xung đột thì **từ chối ngay** thay vì để bạn mắc kẹt giữa chừng; và **không chạy hook**. Có `--dry-run` để xem trước. Nó chưa xử lý được lịch sử có merge commit phía trên.

Lệnh vẫn mang nhãn **thử nghiệm**: cú pháp có thể đổi. Dùng hằng ngày thì tốt, đừng đưa vào script.

---

## 💻 Thử tay

```bash
git init -b main lichsu && cd lichsu
git config user.name An && git config user.email an@bookstore.vn
echo 1 > f; git add .; git commit -m "Gốc"
git switch -c t1
echo 1 > g; git add .; git commit -m "Thêm g"
echo 1 > h; git add .; git commit -m "Thêm h"
git switch -c t2
echo 1 > i; git add .; git commit -m "Thêm i"
git switch main; echo 2 > f; git commit -am "main đi tiếp"

git switch t2
git rebase --update-refs main             # t1 được dời theo
git log --oneline --graph --all

echo sửa >> g; git add g
git commit --fixup ":/Thêm g"
git log --oneline -3
git rebase --autosquash --update-refs main
git log --oneline                         # không còn commit fixup!
git range-diff main ORIG_HEAD HEAD        # so trước và sau
```

`--onto` sau khi squash:

```bash
git switch -c t3 t1; echo z > z; git add .; git commit -m "Thêm z"
git switch main; git merge --squash t1; git commit -m "t1 (squash)"
git rebase --onto main t1 t3
git log --oneline                         # chỉ còn "Thêm z" trên main
```

---

## 🛒 Áp dụng vào bookstore

Quy trình của team trước khi mở pull request:

```bash
git fetch
git branch truoc-khi-don                                # dây an toàn, miễn phí
git rebase -i origin/main                               # gộp wip, viết lại message
git rebase --exec "dotnet test --nologo -v q" origin/main
git range-diff origin/main truoc-khi-don HEAD           # nội dung có bị mất không?
git push --force-with-lease
git branch -D truoc-khi-don
```

23 commit của Chi thành bốn: bảng dữ liệu, quy tắc áp mã, API, màn hình. Reviewer đọc theo thứ tự đó, và tìm ra lỗi ở cái thứ hai.

Có cần làm vậy khi team squash lúc merge? Ít cần hơn. Nhưng với pull request trên 300 dòng, các commit gọn gàng vẫn là **thứ tự đọc** cho người review.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Rebase nhánh chung | Cả team có commit trùng đôi | Chỉ rebase nhánh của mình |
| Rebase xong rồi `git pull` | Trộn commit cũ và mới, nhân đôi | `git push --force-with-lease` |
| Rebase 40 commit, xung đột mãi | Kiệt sức, giải quyết ẩu | Gộp trước, rebase sau. Hoặc merge |
| Dọn lịch sử giữa lúc đang review | Reviewer mất dấu | `fixup!` trước, autosquash cuối |
| Không test sau rebase | Commit giữa chừng bị hỏng, `bisect` vô dụng | `--exec` |
| Cherry-pick hàng loạt lên production | Nhánh lệch nhau | Feature flag, phát hành từ `main` |

---

## 💼 Câu hỏi phỏng vấn

**1. Rebase khác merge thế nào? Khi nào dùng cái nào?**
<details><summary>Đáp án</summary>

Merge giữ nguyên commit và tạo một commit hai cha. Rebase tạo lại commit của nhánh trên nền mới, cho lịch sử thẳng nhưng đổi mã. Rebase để cập nhật và dọn nhánh riêng trước khi review; merge khi đưa vào nhánh chung hoặc khi nhánh có nhiều người dùng.
</details>

**2. Vì sao không nên rebase nhánh dùng chung?**
<details><summary>Đáp án</summary>

Rebase thay commit bằng bản mới có mã khác. Người khác vẫn giữ bản cũ và có thể đã xây tiếp trên đó, nên khi đồng bộ họ có hai bản của cùng thay đổi, dễ xung đột và dễ push bản cũ trở lại.
</details>

**3. `git rebase --onto` dùng khi nào?**
<details><summary>Đáp án</summary>

Khi muốn dời một phần của nhánh sang nền khác, điển hình là nhánh con tách ra từ một nhánh đã được squash vào main. `git rebase --onto main cu con` lấy các commit có ở `con` mà không có ở `cu` rồi đặt lên `main`.
</details>

**4. `cherry-pick` có rủi ro gì?**
<details><summary>Đáp án</summary>

Tạo bản sao có mã khác, Git không biết hai commit là một, nên có thể gây xung đột sau này. Có thể thiếu commit mà nó phụ thuộc. Hợp với việc đưa một bản sửa nhỏ sang nhánh phát hành, kèm `-x` để truy vết.
</details>

**5. Rebase xong phát hiện sai. Quay lại thế nào?**
<details><summary>Đáp án</summary>

`git reset --hard ORIG_HEAD` nếu chưa làm thao tác khác, hoặc tìm vị trí trước rebase bằng `git reflog show <nhánh>`. Commit cũ vẫn còn. Trước khi reset cần chắc thư mục làm việc sạch.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Tạo nhánh có 5 commit gồm 2 commit `wip`, dọn còn 3 bằng `rebase -i`.
2. Dùng `--fixup` và `--autosquash` để sửa commit thứ hai từ dưới lên.

**Trung bình**
3. Tạo ba nhánh xếp chồng, sửa commit ở nhánh dưới cùng, cập nhật cả ba bằng một lệnh.
4. Đóng vai Hà và một nạn nhân: rebase nhánh chung, force push, rồi pull ở máy kia. Đếm số commit trùng. Tìm cách dọn sạch phía nạn nhân.

**Nâng cao**
5. Chia một commit lớn thành ba bằng `edit`, và dùng `--exec` chứng minh từng commit build được.
6. Có Git 2.54 trở lên: làm lại bài 2 bằng `git history`. So số bước, và thử trường hợp có xung đột.

---

## 🔗 Tài liệu tham khảo

- [`git rebase`](https://git-scm.com/docs/git-rebase) · [`git cherry-pick`](https://git-scm.com/docs/git-cherry-pick) · [`git history`](https://git-scm.com/docs/git-history)
- Pro Git: [Rewriting History](https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History) · [The Perils of Rebasing](https://git-scm.com/book/en/v2/Git-Branching-Rebasing#_rebase_peril)
- [Working with stacked branches in Git](https://andrewlock.net/working-with-stacked-branches-in-git-is-easier-with-update-refs/), Andrew Lock
