# Bài 7: Remote ⭐

> Chuyên đề: Git · [← Bài trước](06-conflicts.md) · [Roadmap](ROADMAP.md) · [Bài sau →](08-rebase-history.md)

> **Bối cảnh:** An và Bình cùng làm trên nhánh `feature/thanh-toan`. An vừa rebase nên push bị từ chối. An tìm trên mạng, câu trả lời đầu tiên là `git push --force`. Chạy được ngay. Hai commit Bình push sáng nay biến mất khỏi remote, và không có thông báo nào cho ai. Bình chỉ biết khi `git pull` ra một đống xung đột khó hiểu. Lệnh an toàn hơn chỉ dài thêm mười một ký tự, và nó sẽ dừng An lại đúng lúc.

## 🎯 Mục tiêu

- Hiểu `origin/main` thật ra là gì, và vì sao nó hay cũ.
- Xử lý push bị từ chối mà không làm mất việc của ai.
- Chọn cách `pull` không gây bất ngờ.
- Dùng `--force-with-lease` đúng, và biết lúc nào nó **không** bảo vệ bạn.
- Làm việc với fork và nhiều remote.

---

## 📚 Lý thuyết

### 1. Ba nơi, không phải hai

```
GitHub                Máy bạn
─────────             ─────────────────────────────────────────
main  ── fetch ──▶    origin/main   (GitHub ở đâu, LẦN CUỐI bạn hỏi)
                          │  merge hoặc rebase
                          ▼
main  ◀── push ───    main          (nhánh của bạn)
```

`origin/main` là một con trỏ **trên máy bạn**. Nó chỉ cập nhật khi bạn `fetch`, `pull` hoặc `push`. Vì vậy câu này có thể sai:

```
Your branch is up to date with 'origin/main'.
```

Nó so với bản ghi nhớ, không hỏi mạng. Muốn chắc thì `git fetch` trước.

`git fetch` **luôn an toàn**: chỉ tải đối tượng và dời `origin/*`, không đụng nhánh hay file của bạn. Chạy bao nhiêu lần cũng được.

### 2. Upstream: nhánh nào nối với nhánh nào

```bash
git push -u origin feature/x        # push và ghi nhớ mối nối
git branch -vv
```

```
* main 7346782 [origin/main: ahead 1, behind 1] C
  moi  7346782 [origin/moi: gone] C
```

| Thấy | Nghĩa |
|---|---|
| `ahead 1` | Có 1 commit chưa push |
| `behind 1` | Remote có 1 commit bạn chưa lấy về |
| Cả hai | Đã **phân nhánh**: phải merge hoặc rebase |
| `gone` | Nhánh remote đã bị xóa |

Bật `push.autoSetupRemote` ([bài 2](02-setup-config.md)) thì khỏi gõ `-u`.

### 3. Push bị từ chối

```
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs to '…'
```

Remote có commit mà bạn không có; nhận push của bạn sẽ làm mất chúng. Git từ chối là đang **bảo vệ người khác**. Đây cũng là đáp án cho bài tập 5 của [bài 1](01-git-fundamentals.md):

```bash
git fetch
git log --oneline ..@{u}             # họ có gì mới?
git rebase                           # đặt commit của mình lên trên (hoặc: git merge)
git push
```

Các lý do khác, nhìn vào chữ trong ngoặc:

| Thông báo | Nghĩa | Làm |
|---|---|---|
| `fetch first`, `non-fast-forward` | Remote đi trước | Như trên |
| `stale info` | `--force-with-lease` phát hiện có người vừa push | `fetch`, xem họ thêm gì |
| `protected branch hook declined` | Nhánh được bảo vệ | Mở pull request |
| `push declined due to repository rule violations` | Có luật chặn, thường là secret | Đọc kỹ. Nếu là secret, xem [bài 12](12-security.md) |

### 4. `pull` = `fetch` + một trong ba thứ

Khi hai bên đã phân nhánh, Git phải biết bạn muốn gì:

| Cấu hình | Khi phân nhánh | Kết quả |
|---|---|---|
| Không cấu hình | Từ chối: `Need to specify how to reconcile divergent branches` | Bạn phải chọn |
| `pull.rebase false` | Merge | Commit `Merge branch 'main' of …` rải khắp lịch sử |
| `pull.rebase true` | Rebase | Lịch sử thẳng |
| `pull.ff only` | Từ chối: `Not possible to fast-forward, aborting` | Bạn quyết định từng lần |

Trên Windows, trình cài đặt Git thường ghi sẵn `pull.rebase=false` ở tầng **system**. Đó là lý do hai người cùng gõ `git pull` mà ra hai kết quả. Kiểm tra: `git config --show-origin pull.rebase`.

Tài liệu này khuyên `pull.ff only`: `pull` chỉ làm việc hiển nhiên. Khi có chuyện, bạn được báo, và tự gõ `git pull --rebase` hoặc `git merge @{u}`.

### 5. Force push

Sau khi rebase hoặc `--amend`, nhánh của bạn không còn là phần nối tiếp của remote, nên phải ghi đè.

| Lệnh | Ghi đè khi |
|---|---|
| `git push --force` | **Luôn luôn** |
| `git push --force-with-lease` | Remote vẫn đúng như `origin/x` bạn đang nhớ |
| `… --force-with-lease --force-if-includes` | Như trên, **và** bạn đã từng đưa bản đó vào nhánh của mình |

Bình push trước, An chưa biết, rồi An dùng lease:

```
 ! [rejected]        main -> main (stale info)
```

An được cứu. Nhưng lease có một lỗ hổng: nó tin `origin/x` trên máy bạn, mà **`fetch` cập nhật đúng cái đó**. An fetch, không đọc, rồi push lại:

```
git fetch
git push --force-with-lease                         # THÀNH CÔNG. Việc của Bình vẫn mất.
git push --force-with-lease --force-if-includes     # ! [rejected] (remote ref updated since checkout)
```

VS Code và Rider có thể **tự fetch ngầm** vài phút một lần. Khi đó lease trần gần như không bảo vệ gì. Bật luôn cho mọi lần:

```bash
git config --global push.useForceIfIncludes true
git config --global alias.pushf "push --force-with-lease"
```

Quy tắc: force push chỉ trên nhánh **của riêng bạn**. `main` thì chặn hẳn bằng luật của GitHub.

### 6. Fork và nhiều remote

Đóng góp cho repo không có quyền ghi:

```bash
git clone git@github.com:ban/du-an.git && cd du-an        # fork của bạn = origin
git remote add upstream https://github.com/goc/du-an.git  # repo gốc
git fetch upstream
git switch -c sua-loi upstream/main
git push -u origin sua-loi                                # rồi mở pull request
```

Lấy pull request của người khác về chạy thử:

```bash
git fetch origin pull/123/head:pr-123 && git switch pr-123
gh pr checkout 123                                        # cùng việc, dùng GitHub CLI
```

Code trong pull request của người lạ là code lạ: đọc trước khi build ([bài 12](12-security.md)).

---

## 💻 Thử tay: hai người, một remote

```bash
git init --bare -b main srv.git
git clone srv.git an; git clone srv.git binh
for n in an binh; do git -C $n config user.name $n; git -C $n config user.email $n@bookstore.vn; done

cd an;      echo 1 > f; git add .; git commit -m "Đầu tiên"; git push
cd ../binh; git pull; echo b > b; git add .; git commit -m "Của Bình"; git push
cd ../an;   echo a > a; git add .; git commit -m "Của An"

git push || true                     # rejected (fetch first)
git status -sb                       # ahead 1. Chưa biết gì về Bình
git fetch; git status -sb            # ahead 1, behind 1
git rebase; git push
git log --oneline --graph
```

Giờ tái hiện sự cố đầu bài, với lưới an toàn:

```bash
cd ../binh; git pull; echo c > c; git add .; git commit -m "Của Bình 2"; git push
cd ../an;   git commit --amend -m "Của An, sửa lại"
git push --force-with-lease || true                       # stale info
git fetch
git push --force-with-lease --force-if-includes || true   # vẫn chặn
git log --oneline ..origin/main                           # à, Bình có commit mới
```

Ở đây An phải đưa commit của Bình vào trước: `git rebase origin/main`. Có thể sẽ xung đột vì chính commit của An đã nằm trong remote với mã cũ; đó là cái giá của việc `--amend` một commit đã push.

---

## 🛒 Áp dụng vào bookstore

| Quy ước | Cách bảo đảm |
|---|---|
| Không ai force push `main` | Luật bảo vệ nhánh trên GitHub |
| Nhánh tính năng có một chủ | Cần làm chung thì mỗi người một nhánh, pull request vào nhánh chung |
| Trước khi force push nhánh có người khác: hỏi | Một tin nhắn |
| `pull.ff only`, `push.useForceIfIncludes` cho mọi người | Ghi trong tài liệu nhập môn |

Đã lỡ đè mất commit của đồng nghiệp? Vẫn cứu được, và thường từ máy của **chính người bị mất** ([bài 9](09-undo-recovery.md)).

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| `git push --force` | Xóa commit của người khác không một lời báo | `--force-with-lease --force-if-includes` |
| Tin "up to date" mà chưa fetch | Làm trên nền cũ | `git fetch` trước |
| `git pull` khi không biết nó sẽ merge hay rebase | Merge commit rác | Cấu hình rõ `pull.ff only` |
| Push bị từ chối thì force | Mất việc của người khác | Fetch, đọc, rebase |
| Xóa thư mục clone lại khi rối | Mất nhánh và stash chưa push | `git fetch`, `git status`, [bài 9](09-undo-recovery.md) |
| Đặt token trong địa chỉ remote | Lộ trong `.git/config` và log | SSH hoặc credential manager |

---

## 💼 Câu hỏi phỏng vấn

**1. `git fetch` khác `git pull` thế nào?**
<details><summary>Đáp án</summary>

`fetch` tải commit về và cập nhật các nhánh theo dõi như `origin/main`, không đụng nhánh hay file của bạn. `pull` là `fetch` rồi merge hoặc rebase vào nhánh hiện tại, tùy cấu hình.
</details>

**2. `origin/main` là gì?**
<details><summary>Đáp án</summary>

Một con trỏ cục bộ ghi nhớ vị trí của `main` trên remote vào lần giao tiếp gần nhất. Nó không tự cập nhật, nên có thể cũ so với remote thật.
</details>

**3. `--force-with-lease` an toàn hơn `--force` ở đâu? Có lỗ hổng gì?**
<details><summary>Đáp án</summary>

Nó chỉ ghi đè khi remote vẫn đúng như nhánh theo dõi trên máy bạn, nên phát hiện được người khác vừa push. Lỗ hổng: nếu có `fetch` ngầm (IDE tự làm), nhánh theo dõi được cập nhật mà bạn chưa đọc, và lease cho qua. `--force-if-includes` bịt lỗ này bằng cách đòi bản remote đã từng nằm trong nhánh của bạn.
</details>

**4. Push bị từ chối với `non-fast-forward`. Làm gì?**
<details><summary>Đáp án</summary>

Remote có commit mình chưa có. Fetch, xem commit mới, đưa vào bằng rebase hoặc merge, chạy test, rồi push. Không force, trừ khi chính mình vừa viết lại lịch sử của nhánh riêng.
</details>

**5. Làm sao giữ fork cập nhật với repo gốc?**
<details><summary>Đáp án</summary>

Thêm remote `upstream` trỏ tới repo gốc, `git fetch upstream`, rồi đưa `main` lên bằng `git merge --ff-only upstream/main` và push lên fork. Mỗi thay đổi làm trên nhánh riêng, không commit vào `main` của fork.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Chạy phần "Thử tay". Trước mỗi lệnh, viết ra `main`, `origin/main` và remote đang ở đâu.
2. Kiểm tra `git config --show-origin --get-regexp pull` trên máy bạn. Nó đến từ đâu?

**Trung bình**
3. Diễn lại lỗ hổng của lease: fetch rồi `--force-with-lease`. Sau đó thêm `--force-if-includes`.
4. Thiết lập fork giả với ba repo bare trên máy: gốc, fork, và bản clone có hai remote.

**Nâng cao**
5. Bật luật chặn force push cho `main` trên một repo GitHub thử. Tìm ít nhất một cách mà người quản trị vẫn vượt qua được, và đề xuất cách bịt.

---

## 🔗 Tài liệu tham khảo

- [`git fetch`](https://git-scm.com/docs/git-fetch) · [`git pull`](https://git-scm.com/docs/git-pull) · [`git push`](https://git-scm.com/docs/git-push)
- Pro Git: [Remote Branches](https://git-scm.com/book/en/v2/Git-Branching-Remote-Branches)
- GitHub Docs: [Syncing a fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/syncing-a-fork) · [About rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets)
