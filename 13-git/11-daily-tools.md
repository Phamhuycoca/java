# Bài 11: Công cụ hằng ngày

> Chuyên đề: Git · [← Bài trước](10-history-bisect.md) · [Roadmap](ROADMAP.md) · [Bài sau →](12-security.md)

> **Bối cảnh:** Đang sửa dở mười hai file, An bị gọi: production lỗi, cần hotfix ngay. An `git stash`, chuyển nhánh, sửa, phát hành. Hai tuần sau, An thắc mắc phần việc dở đâu rồi. `git stash list` có chín mục, tất cả đều tên `WIP on main`. Mục thứ tư là của An. File mới An tạo hôm đó thì không nằm trong mục nào: `stash` mặc định **bỏ qua file mới**, và chính file đó đã được commit nhầm vào hotfix.

## 🎯 Mục tiêu

- Dùng `stash` cho đúng việc, biết giới hạn của nó.
- Dùng `worktree` để làm hai nhánh cùng lúc mà không cất gì cả.
- Viết hook chặn lỗi trước khi commit, và chia sẻ cho team.
- Đánh tag bản phát hành và sinh số phiên bản bằng `describe`.

---

## 📚 Lý thuyết

### 1. `stash`

```bash
git stash push -u -m "mã giảm giá: còn thiếu test"      # -u: cả file MỚI
git stash list
git stash show -p "stash@{0}"
git stash pop                                           # lấy ra và xóa khỏi danh sách
git stash apply "stash@{2}"                             # lấy ra, giữ lại trong danh sách
```

| Tùy chọn | Cất |
|---|---|
| (không có) | File đã theo dõi. **File mới bị bỏ lại** |
| `-u` | Thêm file mới |
| `--staged` | Chỉ phần đang stage |
| `--keep-index` | Cất tất cả, nhưng để lại phần đang stage trong thư mục làm việc |
| `-p` | Chọn từng đoạn |
| `-- src/Tax` | Chỉ một thư mục |

`pop` gặp xung đột thì stash **không bị xóa**: giải quyết xong tự `git stash drop`. Nhánh đã đi quá xa để `pop`? `git stash branch ten-nhanh` tạo nhánh từ đúng commit lúc cất, rồi lấy ra ở đó.

Stash hợp với việc tính bằng **phút**: cất, kéo code về, lấy ra. Lâu hơn thì commit `wip` trên nhánh tốt hơn hẳn: có tên, có ngữ cảnh, push được, và nằm đúng chỗ của nó.

### 2. `worktree`: nhiều thư mục, một repo

Vấn đề thật của An không phải là thiếu chỗ cất. Vấn đề là phải **dẹp bàn làm việc** để làm việc khác. Worktree cho bạn thêm một cái bàn:

```bash
git worktree add -b hotfix/thue ../bookstore-hotfix v2.4.0
cd ../bookstore-hotfix                    # sửa, test, commit, push
cd ../bookstore
git worktree remove ../bookstore-hotfix   # nhánh hotfix/thue vẫn còn
```

| | `stash` + chuyển nhánh | Worktree | Clone lần hai |
|---|---|---|---|
| Việc đang dở | Bị cất đi | Để nguyên | Để nguyên |
| Build cache | Phải build lại khi chuyển | Riêng từng thư mục | Riêng |
| Dung lượng | – | Chỉ file làm việc | Cả kho lịch sử |
| Commit thấy nhau ngay | Có | **Có** | Phải push rồi fetch |

Hợp với: hotfix giữa chừng, review pull request mà không đụng việc đang làm, chạy test dài ở một bên và code tiếp ở bên kia, nhiều trợ lý AI làm song song.

Cần biết:
- Một nhánh chỉ checkout được ở **một** worktree. Vì vậy mới có `-b`.
- File không theo dõi (`.env`, `bin/`, `node_modules`) **không** đi theo. Phải chép hoặc cài lại.
- Xóa bằng `git worktree remove`. Lỡ xóa thư mục bằng tay thì `git worktree prune`.
- Hai worktree chạy cùng ứng dụng sẽ tranh nhau cổng và database.

### 3. Hook

Script Git tự chạy ở những thời điểm nhất định. Thoát khác 0 là chặn.

| Hook | Chạy lúc | Hợp để |
|---|---|---|
| `pre-commit` | Trước khi tạo commit | Định dạng, quét secret, dấu xung đột còn sót |
| `commit-msg` | Sau khi viết message | Kiểm tra định dạng message |
| `prepare-commit-msg` | Trước khi mở editor | Điền sẵn mã ticket từ tên nhánh |
| `pre-push` | Trước khi push | Build, test nhanh |
| `post-merge`, `post-checkout` | Sau khi đổi code | Nhắc chạy `restore` khi lock file đổi |

`.git/hooks` không được commit. Đặt hook trong một thư mục của repo:

```bash
mkdir .githooks
git config core.hooksPath .githooks          # mỗi người chạy một lần sau khi clone
```

```bash
#!/bin/sh
# .githooks/pre-commit
if ! git diff --cached --check; then
  echo "Còn khoảng trắng thừa hoặc dấu xung đột."; exit 1
fi
if git diff --cached --name-only | grep -qE '(^|/)\.env$|\.pfx$|\.jks$'; then
  echo "File này không được commit."; exit 1
fi
```

Trên Windows, đánh dấu quyền thực thi để người dùng Linux chạy được: `git add --chmod=+x .githooks/pre-commit`. Và khai `.githooks/* text eol=lf` ([bài 2](02-setup-config.md)).

Công cụ quản lý hook: [Husky.Net](https://alirezanet.github.io/Husky.Net/) cho .NET, [pre-commit](https://pre-commit.com/) hoặc [lefthook](https://lefthook.dev/) cho mọi ngôn ngữ.

Ba quy tắc:
- **Nhanh**: `pre-commit` dưới khoảng hai giây. Chậm là mọi người dùng `--no-verify`.
- Hook là để **tiện**, không phải để **bảo đảm**. Bất cứ ai cũng bỏ qua được. Kiểm tra bắt buộc phải nằm trong CI.
- Kiểm tra **phần đang stage**, không phải cả thư mục.

Git từ 2.54 còn cho khai hook trong file cấu hình, thay vì chỉ theo tên file; xem `git help hook` trên bản bạn dùng. Ví dụ `pre-push` đầy đủ đã có ở [CI/CD bài 2](../11-ci-cd/02-git-pull-request.md).

### 4. Tag và `describe`

```bash
git tag -a v2.4.0 -m "Mã giảm giá, sửa thuế"      # có chú thích: người tạo, ngày, message
git push origin v2.4.0                            # tag KHÔNG tự đi theo git push
git push --follow-tags                            # commit kèm các tag có chú thích của chúng
```

| | Có chú thích (`-a`) | Nhẹ |
|---|---|---|
| Là | Một đối tượng riêng | Chỉ con trỏ |
| Có người tạo, ngày, chữ ký | Có | Không |
| `git describe` mặc định dùng | Có | Không |
| Dùng cho | Bản phát hành | Đánh dấu tạm |

> **Đừng dời tag đã push.** Người đã tải về vẫn giữ bản cũ, và hai người nói "v2.4.0" mà ra hai bản khác nhau. Phát hành sai thì ra `v2.4.1`.

`describe` tính ra tên dễ đọc cho một commit bất kỳ:

```bash
git describe --tags --long --dirty
```

```
v1.2.0-3-ge6ff7d9-dirty
   │   │  │       └── có thay đổi chưa commit
   │   │  └────────── mã commit (chữ g là "git")
   │   └───────────── 3 commit sau tag
   └───────────────── tag gần nhất
```

Đây là nền của các công cụ sinh phiên bản như MinVer, GitVersion, jgitver ([CI/CD bài 7](../11-ci-cd/07-artifacts-versioning-release.md)). Trong CI phải lấy đủ lịch sử (`fetch-depth: 0`), nếu không `describe` không tìm thấy tag nào.

---

## 💻 Thử tay

```bash
git init -b main congcu; cd congcu
git config user.name An; git config user.email an@bookstore.vn
echo 1 > f; git add .; git commit -m "Đầu tiên"; git tag -a v2.4.0 -m "2.4.0"

echo dở >> f; echo mới > file-moi
git stash; git status --short             # ?? file-moi: bị bỏ lại!
git stash pop
git stash push -u -m "có cả file mới"; git status --short
git stash pop

git worktree add -b hotfix/thue ../congcu-hotfix v2.4.0
git worktree list
echo sửa > ../congcu-hotfix/f; git -C ../congcu-hotfix commit -am "Hotfix thuế"
git log --oneline --all --graph           # thấy ngay, không cần fetch
git status --short                        # việc dở vẫn nguyên
git worktree remove ../congcu-hotfix

git add .; git commit -m "Xong việc dở"; git describe
```

Thử hook:

```bash
mkdir .githooks
printf '#!/bin/sh\ngit diff --cached --check || { echo "Còn khoảng trắng thừa hoặc dấu xung đột"; exit 1; }\n' > .githooks/pre-commit
chmod +x .githooks/pre-commit
git config core.hooksPath .githooks
printf 'giá = 1   \n' > t; git add t
git commit -m "Thử" || echo "đã chặn"
```

---

## 📚 Vài lệnh nhỏ đáng biết

```bash
git grep -n "VatRate" v2.4.0 -- '*.cs'       # tìm trong một phiên bản cũ, không cần checkout
git show main:src/Tax.cs                     # xem file ở nhánh khác
git restore --source=main -- src/Tax.cs      # lấy file từ nhánh khác
git switch -c thu-nghiem && git commit --allow-empty -m "Chạy lại CI"
git clean -nd                                # xem file thừa nào sẽ bị xóa; -fd mới xóa thật
git archive --format=zip -o src.zip v2.4.0   # gói source của một bản, không kèm .git
git maintenance start                        # tối ưu repo ngầm theo lịch
git notes add -m "Đã chạy load test" HEAD    # ghi chú mà không đổi mã commit
```

---

## 🛒 Áp dụng vào bookstore

| Tình huống | Team dùng |
|---|---|
| Hotfix khi đang dở việc | `git worktree add` từ tag đang chạy ở production |
| Dừng việc qua đêm | Commit `wip`, push nhánh |
| Kéo code mới khi đang dở | `rebase.autoStash`: Git tự cất và lấy ra |
| Kiểm tra trước khi commit | `.githooks/pre-commit`, dưới một giây |
| Kiểm tra bắt buộc | CI |
| Đánh dấu phát hành | Tag có chú thích, do pipeline tạo |

Thêm bước cài hook vào script khởi tạo của dự án, vì không ai nhớ gõ `git config core.hooksPath` bằng tay. Với .NET, một target MSBuild chạy sau `restore` làm được; với Maven thì dùng `git-build-hook-maven-plugin`.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| `git stash` khi có file mới | File mới lẫn vào nhánh khác | `git stash push -u` |
| Stash không tên | Chín mục `WIP on main` | `-m`, hoặc commit `wip` |
| `git stash clear` để dọn | Mất hết | `drop` từng cái sau khi xem |
| Hook chạy cả bộ test | Mọi người `--no-verify` | Hook nhanh, test ở CI |
| Dựa vào hook để chặn secret | Lọt khi có người không cài | Thêm kiểm tra phía server |
| Dời tag đã phát hành | Hai bản cùng tên | Phiên bản mới |
| Tag nhẹ cho bản phát hành | `describe` bỏ qua, không rõ ai tạo | `git tag -a` |

---

## 💼 Câu hỏi phỏng vấn

**1. Khi nào dùng worktree thay cho stash?**
<details><summary>Đáp án</summary>

Khi cần làm việc ở nhánh khác lâu hơn vài phút hoặc cần hai nhánh cùng lúc: hotfix, review, chạy test dài. Worktree cho thư mục riêng dùng chung kho lịch sử, việc đang dở để nguyên, không mất build cache. Stash hợp cho việc cất rất ngắn.
</details>

**2. `git stash` mặc định không cất gì?**
<details><summary>Đáp án</summary>

File chưa theo dõi và file bị ignore. Dùng `-u` để thêm file chưa theo dõi, `-a` để thêm cả file bị ignore.
</details>

**3. Hook có thay được CI không?**
<details><summary>Đáp án</summary>

Không. Hook chạy trên máy từng người, phải tự cài, và bỏ qua được bằng `--no-verify`. Nó giúp phản hồi sớm. Kiểm tra bắt buộc phải ở CI hoặc luật phía server.
</details>

**4. Tag có chú thích khác tag nhẹ thế nào?**
<details><summary>Đáp án</summary>

Tag có chú thích là một đối tượng riêng chứa người tạo, thời gian, message và có thể có chữ ký; `git describe` và `--follow-tags` dùng nó. Tag nhẹ chỉ là con trỏ tới commit. Bản phát hành nên dùng loại có chú thích.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Diễn lại chuyện của An: stash với file mới, trước và sau khi có `-u`.
2. Tạo worktree để xem một pull request trong khi nhánh hiện tại còn thay đổi dở.

**Trung bình**
3. Viết hook `prepare-commit-msg` lấy mã ticket từ tên nhánh `feature/512-ma-giam-gia` và thêm `Refs: #512` vào cuối message.
4. Viết hook `post-merge` nhắc chạy `dotnet restore` hoặc `mvn` khi file phụ thuộc vừa đổi.

**Nâng cao**
5. Đưa kết quả `git describe` vào ứng dụng và hiện nó ở endpoint `/version`. Bảo đảm nó đúng cả khi build trong CI và trong Docker.

---

## 🔗 Tài liệu tham khảo

- [`git stash`](https://git-scm.com/docs/git-stash) · [`git worktree`](https://git-scm.com/docs/git-worktree) · [githooks](https://git-scm.com/docs/githooks) · [`git describe`](https://git-scm.com/docs/git-describe)
- Pro Git: [Stashing and Cleaning](https://git-scm.com/book/en/v2/Git-Tools-Stashing-and-Cleaning) · [Tagging](https://git-scm.com/book/en/v2/Git-Basics-Tagging)
- [MinVer](https://github.com/adamralph/minver) · [git-build-hook-maven-plugin](https://github.com/rudikershaw/git-build-hook)
