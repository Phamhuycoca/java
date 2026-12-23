# Bài 5: Nhánh và merge ⭐

> Chuyên đề: Git · [← Bài trước](04-git-internals.md) · [Roadmap](ROADMAP.md) · [Bài sau →](06-conflicts.md)

> **Bối cảnh:** An và Bình cùng làm hai việc khác nhau. An đổi hàm `GetPrice(id)` thành `GetPrice(id, currency)`, sửa mọi chỗ gọi. Bình thêm một màn hình mới, trong đó có gọi `GetPrice(id)`. Hai người sửa **hai file khác nhau**, nên Git merge trơn tru, không một xung đột. Và `main` không biên dịch được. An nói "nhánh của tôi xanh". Bình nói "nhánh của tôi cũng xanh". Cả hai đều đúng. Git ghép **văn bản**; nó không biết gì về ý nghĩa của code.

## 🎯 Mục tiêu

- Tạo, chuyển, đổi tên, xóa nhánh bằng `git switch` và `git branch`.
- Phân biệt fast-forward, merge commit và squash, biết chúng để lại lịch sử thế nào.
- Hiểu merge ba chiều, để đoán được khi nào có xung đột.
- Dọn nhánh cũ, kể cả nhánh đã squash.

---

## 📚 Lý thuyết

### 1. Lệnh về nhánh

```bash
git switch -c feature/ma-giam-gia          # tạo từ chỗ đang đứng và chuyển sang
git switch -c hotfix/thue origin/main      # tạo từ một điểm khác, không cần đứng ở đó
git switch main
git switch -                               # quay lại nhánh vừa rồi
git branch -vv                             # các nhánh, commit cuối, nhánh remote tương ứng
git branch -m ten-moi                      # đổi tên nhánh hiện tại
git branch -d da-xong                      # xóa, chỉ khi đã merge
git branch -D bo-di                        # xóa dù chưa merge
```

`git checkout` cũ làm hai việc khác hẳn nhau: chuyển nhánh, và **ghi đè file**. Gõ `git checkout gia` khi có cả file và nhánh gần giống tên là chuyện rủi ro. `switch` chỉ chuyển nhánh, `restore` chỉ đụng tới file.

Đang sửa dở mà chuyển nhánh thì sao? Git mang thay đổi theo nếu file đó giống nhau ở hai nhánh; nếu không, nó **từ chối** chứ không ghi đè. Khi đó commit tạm, `stash`, hoặc dùng worktree ([bài 11](11-daily-tools.md)).

### 2. Fast-forward

`main` chưa có gì mới kể từ lúc bạn tách nhánh. Không có gì để ghép, chỉ cần dời con trỏ:

```
trước:  A ◀── B ◀── C        sau:  A ◀── B ◀── C
        ▲           ▲                          ▲
        main        x                          main, x
```

```
Updating 0726340..8692a38
Fast-forward
```

Không có commit mới, và không còn dấu vết từng có nhánh `x`.

### 3. Merge commit

Hai bên đều đi tiếp. Git tạo một commit có **hai cha**:

```
*   8117caa Merge branch 'y'
|\
| * b3dae8c C          ← cha thứ hai: nhánh được merge vào
* | 0376130 D          ← cha thứ nhất: main lúc trước
|/
* 8692a38 B            ← tổ tiên chung (merge base)
```

Thứ tự cha có ý nghĩa: `git log --first-parent main` chỉ đi theo cha thứ nhất, cho ra danh sách "những gì đã vào main", bỏ qua chi tiết bên trong từng nhánh.

### 4. Merge ba chiều

Git không so hai bản với nhau. Nó so **cả hai với bản gốc chung**:

| Gốc | Của ta | Của họ | Kết quả |
|---|---|---|---|
| `8%` | `8%` | `10%` | `10%`: chỉ họ đổi |
| `8%` | `5%` | `8%` | `5%`: chỉ ta đổi |
| `8%` | `10%` | `10%` | `10%`: đổi giống nhau |
| `8%` | `5%` | `10%` | **Xung đột** |

Nhờ bản gốc, Git biết "ai đã đổi" chứ không chỉ "chỗ nào khác". Tìm bản gốc: `git merge-base main feature`.

Hai hệ quả đáng nhớ:
- **Nhánh càng sống lâu, bản gốc càng cũ**, càng nhiều chỗ cả hai bên cùng đổi. Cách tốt nhất để ít xung đột là nhánh ngắn.
- **Merge sạch không có nghĩa là đúng.** Sự cố đầu bài không rơi vào ô "xung đột" nào cả. Chỉ build và test **sau khi merge** mới bắt được, và đó là việc của [merge queue](../11-ci-cd/02-git-pull-request.md).

### 5. Ba cách đưa một nhánh vào main

| | Merge commit | Squash | Rebase rồi fast-forward |
|---|---|---|---|
| Lệnh | `merge --no-ff` | `merge --squash` rồi `commit` | `rebase main` rồi `merge --ff-only` |
| `main` có | Mọi commit + 1 commit merge | **Một** commit | Mọi commit, đường thẳng |
| Quay lui cả tính năng | `revert -m 1` | `revert`, đơn giản nhất | Từng commit |
| `bisect` chỉ tới | Commit nhỏ | Cả tính năng | Commit nhỏ |
| Mã commit gốc | Giữ | Mất | Đổi |
| Hợp khi | Commit trong nhánh đã sạch, tính năng lớn | Nhánh nhỏ, nhiều commit `wip` | Team kỷ luật, thích lịch sử thẳng |

Chọn gì là chuyện của team; quan trọng là **cả team chọn một**. Phần lớn team nhỏ dùng squash trên GitHub. Lý do chi tiết ở [CI/CD bài 2](../11-ci-cd/02-git-pull-request.md).

### 6. Cái bẫy của squash

Squash tạo một commit **hoàn toàn mới**, chỉ có một cha. Git không biết nó liên quan gì tới nhánh:

```bash
git merge --squash sq
git commit -m "Thêm mã giảm giá"
git branch -d sq
```

```
error: the branch 'sq' is not fully merged
```

Hai hệ quả:
- Phải xóa bằng `-D`. Lời cảnh báo ở đây là bình thường, nhưng nhớ kiểm tra trước.
- **Đừng làm tiếp trên nhánh đã squash.** Lần merge sau, Git vẫn dùng bản gốc cũ, và bạn xung đột với chính code của mình. Tạo nhánh mới từ `main`. Nếu lỡ có nhánh khác tách ra từ nó, dùng `rebase --onto` ([bài 8](08-rebase-history.md)).

---

## 💻 Thử tay

```bash
git init -b main nhanh && cd nhanh
git config user.name An && git config user.email an@bookstore.vn
echo "vat=8" > gia.txt; git add .; git commit -m "Gốc"

git switch -c a; echo x > a.txt; git add .; git commit -m "Thêm a"
git switch main; git merge a                       # Fast-forward

git switch -c b; echo y > b.txt; git add .; git commit -m "Thêm b"
git switch main; echo z > c.txt; git add .; git commit -m "Thêm c"
git merge b --no-edit                              # merge commit
git log --oneline --graph
git log --oneline --first-parent
git show --no-patch --format='%h cha: %p'
```

Tái hiện sự cố của An và Bình: merge sạch mà hỏng.

```bash
printf 'GetPrice(id)\n' > ham.txt; git add .; git commit -m "Có hàm GetPrice"
git switch -c an;   printf 'GetPrice(id, currency)\n' > ham.txt; git commit -am "Thêm tham số"
git switch main
git switch -c binh; printf 'goi GetPrice(id)\n' > manhinh.txt; git add .; git commit -m "Màn hình mới"
git switch main; git merge an; git merge binh --no-edit     # không xung đột nào
cat ham.txt manhinh.txt                                     # và không khớp nhau
```

### Dọn nhánh cũ

```bash
git fetch --prune                                  # quên những origin/… đã bị xóa ở remote
git branch --merged main                           # đã merge: an toàn để xóa
git branch -vv | grep ': gone]'                    # nhánh remote đã xóa, thường là đã squash
```

`: gone]` là dấu hiệu tốt nhất khi team dùng squash: pull request đã merge và GitHub đã xóa nhánh. Xem lại rồi xóa bằng `git branch -D`.

Lỡ xóa nhầm? Git in ra mã khi xóa: `Deleted branch x (was 8692a38)`. Chạy `git branch x 8692a38` là có lại.

---

## 🛒 Áp dụng vào bookstore

| Quy ước | Lý do |
|---|---|
| Nhánh sống tối đa 2–3 ngày | Bản gốc luôn mới, xung đột nhỏ |
| Mỗi sáng: `git fetch`, rồi đưa `origin/main` vào nhánh | Gặp xung đột sớm, khi còn nhớ |
| Squash khi merge, GitHub tự xóa nhánh | `main` là danh sách tính năng, mỗi dòng quay lui được |
| CI chạy trên **kết quả merge**, không chỉ trên nhánh | Bắt được sự cố `GetPrice` |
| Đổi chữ ký hàm theo hai bước: thêm bản mới, chuyển dần, xóa bản cũ | Hai nhánh song song không phá nhau |

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Tin rằng không xung đột là đúng | `main` hỏng | Build và test sau merge |
| Nhánh sống nhiều tuần | Một ngày chỉ để merge | Chia nhỏ, feature flag |
| Làm tiếp trên nhánh đã squash | Xung đột với chính mình | Nhánh mới từ `main` |
| Tạo nhánh từ `main` cục bộ cũ | Bắt đầu với bản gốc đã cũ | `git fetch` rồi `switch -c x origin/main` |
| `branch -D` theo phản xạ | Mất việc chưa push | `-d` trước, đọc lý do nếu nó từ chối |
| Merge `main` vào nhánh năm lần một ngày | Lịch sử rối | Đủ dùng thôi, hoặc rebase nhánh riêng |

---

## 💼 Câu hỏi phỏng vấn

**1. Fast-forward merge khác merge commit thế nào?**
<details><summary>Đáp án</summary>

Fast-forward xảy ra khi nhánh đích chưa có commit mới kể từ lúc tách, nên Git chỉ dời con trỏ. Khi hai bên đều đã đi tiếp, Git tạo một commit có hai cha. `--no-ff` ép tạo merge commit để giữ dấu vết của nhánh; `--ff-only` từ chối nếu không fast-forward được.
</details>

**2. Merge ba chiều là gì?**
<details><summary>Đáp án</summary>

Git so cả hai phía với tổ tiên chung. Chỗ nào chỉ một phía đổi thì lấy phía đó, cả hai đổi giống nhau thì lấy một, đổi khác nhau ở cùng vị trí thì báo xung đột. Nếu chỉ so hai bản với nhau thì không biết ai đã đổi.
</details>

**3. Vì sao merge không xung đột mà code vẫn hỏng?**
<details><summary>Đáp án</summary>

Git ghép theo dòng văn bản, không hiểu ngữ nghĩa. Một nhánh đổi chữ ký hàm, nhánh kia thêm lời gọi mới theo chữ ký cũ ở file khác thì không có xung đột nào. Cần build và test trên kết quả merge, ví dụ bằng merge queue.
</details>

**4. Squash merge có nhược điểm gì?**
<details><summary>Đáp án</summary>

Mất lịch sử chi tiết, `bisect` chỉ dừng ở mức cả tính năng, và Git không biết nhánh đã được merge: `branch -d` từ chối, và làm tiếp trên nhánh cũ sẽ gây xung đột lặp. Đổi lại `main` gọn và quay lui dễ.
</details>

**5. `git switch` khác `git checkout` thế nào?**
<details><summary>Đáp án</summary>

`checkout` vừa chuyển nhánh vừa khôi phục file, dễ ghi đè nhầm. `switch` chỉ chuyển nhánh, và đòi `--detach` khi muốn đứng ở một commit. `restore` lo phần khôi phục file. Hai lệnh có từ 2.23 và không còn mang nhãn thử nghiệm từ 2.51.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Tạo ra cả ba kiểu lịch sử ở mục 5 trong ba repo nháp, rồi so `git log --graph`.
2. Xóa một nhánh chưa merge, rồi khôi phục nó.

**Trung bình**
3. Squash một nhánh, commit thêm vào nhánh đó, rồi merge lại lần nữa. Giải thích xung đột bạn gặp bằng khái niệm bản gốc chung.
4. Trong dự án của bạn, nhánh nào sống lâu nhất? `git branch -r --sort=committerdate | head`. Nó cách `main` bao nhiêu commit (`git rev-list --count A..B`)?

**Nâng cao**
5. Viết alias `don-nhanh` liệt kê nhánh cục bộ có remote đã biến mất và hỏi trước khi xóa. Bảo đảm nó không bao giờ xóa nhánh có commit chưa push.

---

## 🔗 Tài liệu tham khảo

- [`git merge`](https://git-scm.com/docs/git-merge) · [`git switch`](https://git-scm.com/docs/git-switch) · [`git branch`](https://git-scm.com/docs/git-branch)
- Pro Git: [Basic Branching and Merging](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging)
- [Semantic Conflict](https://martinfowler.com/bliki/SemanticConflict.html), Martin Fowler
- Liên quan trong repo: [CI/CD bài 2: mô hình nhánh, merge queue](../11-ci-cd/02-git-pull-request.md)
