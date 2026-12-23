# 🟧 Git Roadmap: từ gõ theo thói quen tới hiểu và cứu được mọi thứ

**Hiểu mô hình → Commit có chủ đích → Nhánh & xung đột → Hoàn tác an toàn → Điều tra & vận hành repo**

> ⭐ = must-know cho backend developer · 🔵 = biết là đủ · 🔴 = nâng cao / vận hành
>
> Mỗi bài thử được ngay trên máy, chỉ cần Git và một terminal, **không cần server**: remote cũng được giả lập bằng một thư mục.
> Git không phụ thuộc ngôn ngữ, nên phần lớn bài chỉ có lệnh Git. Chỗ nào khác nhau giữa hai nhánh (`.gitignore`, `.gitattributes`, hook, `bisect` với test) thì có **cả .NET và Java**. Ví dụ lấy từ repo **bookstore**.
>
> Không cần học gì trước. Nên học **trước** mọi chuyên đề khác trong repo này.

## Repo đã có bài về Git, vì sao cần cả một chuyên đề?

| Bài có sẵn | Đã dạy | Chuyên đề này |
|---|---|---|
| [CI/CD bài 2: Git & quy trình pull request](../11-ci-cd/02-git-pull-request.md) | Mô hình nhánh của **team**, pull request nhỏ, bảo vệ nhánh, merge queue, Conventional Commits | Phần nó giả định bạn đã biết: branch, merge, rebase, cherry-pick, và cách thoát ra khi chúng hỏng |
| [CI/CD bài 14: Monorepo](../11-ci-cd/14-monorepo-performance.md) | Build phần bị ảnh hưởng | Làm cho chính **Git** nhanh trên repo lớn |

Phần lớn lập trình viên dùng khoảng bảy lệnh Git, và chép thư mục ra chỗ khác mỗi khi có chuyện. Những câu hỏi mà bảy lệnh đó không trả lời được:

- `git reset --hard` nhầm. Ba giờ làm việc còn lấy lại được không?
- Vừa force-push đè mất commit của đồng nghiệp. Làm gì trong năm phút tới?
- Xung đột 14 file. Bên nào là "ours", và vì sao lúc rebase nó lại **ngược**?
- Lỗi xuất hiện đâu đó trong 600 commit của tháng trước. Tìm ra commit gây lỗi trong mười phút thế nào?
- Mật khẩu database đã nằm trong lịch sử từ tuần trước. Xóa file rồi commit lại có đủ không?
- Vì sao diff báo sửa 2.000 dòng trong khi bạn chỉ sửa một dòng?

Câu trả lời đều đến từ một mô hình khá nhỏ. Hiểu mô hình đó ở bài 4 thì các lệnh còn lại không phải học thuộc.

## Mỗi bài học theo 3 tầng

1. **Mô hình**: sơ đồ commit và nhánh trước và sau mỗi lệnh.
2. **Thử tay**: tạo một repo nháp, gõ lệnh, và cố tình làm hỏng nó.
3. **Áp dụng vào bookstore**: sự cố, cách cứu, câu hỏi phỏng vấn, bài tập.

```
Nền tảng     [1] Git là gì⭐ → [2] Cài đặt & cấu hình → [3] Commit có chủ đích⭐ → [4] Bên trong Git⭐
                                                                                  ↓
Cộng tác     [8] Rebase & lịch sử sạch⭐ ← [7] Remote⭐ ← [6] Xung đột⭐ ← [5] Nhánh & merge⭐
                ↓
Cứu & tìm    [9] Hoàn tác & cứu dữ liệu⭐ → [10] Điều tra lịch sử⭐ → [11] Công cụ hằng ngày
                                                                                  ↓
Vận hành     [14] Case study🏆 ← [13] Repo lớn, submodule & LFS🔴 ← [12] Bảo mật🔴
```

> 🚀 **Đường tắt cho người cần dùng ngay trong dự án:** 1 → 3 → 5 → 6 → 7 → 9.
>
> 🔥 **Đang có sự cố?** Đừng gõ thêm lệnh nào. Chép cả thư mục repo ra chỗ khác, rồi mở bài 9.

---

## Phần 1: Nền tảng

| # | Bài | Mức | Nội dung chính |
|---|-----|:---:|---|
| 1 | [Git là gì, và mô hình của nó](01-git-fundamentals.md) | ⭐ | Commit là ảnh chụp, không phải phần khác biệt; ba khu vực: thư mục làm việc, staging, repo; Git khác GitHub thế nào; lịch sử là một đồ thị |
| 2 | [Cài đặt & cấu hình](02-setup-config.md) | | Tên và email theo từng dự án, xuống dòng CRLF/LF và `.gitattributes`, SSH key, alias, những cấu hình nên bật ngay |
| 3 | [Commit có chủ đích](03-commits-staging.md) | ⭐ | `add -p`, chia một đống thay đổi thành nhiều commit, viết message, `--amend`, `.gitignore` cho .NET và Java, file lỡ theo dõi |
| 4 | [Bên trong Git](04-git-internals.md) | ⭐ | Blob, tree, commit, tag; nhánh chỉ là một con trỏ; `HEAD`, detached HEAD, reflog; vì sao commit gần như không thể mất |

## Phần 2: Nhánh và cộng tác

| # | Bài | Mức | Nội dung chính |
|---|-----|:---:|---|
| 5 | [Nhánh & merge](05-branch-merge.md) | ⭐ | `switch` thay `checkout`; fast-forward và merge commit; merge ba chiều hoạt động thế nào; squash; dọn nhánh cũ |
| 6 | [Xử lý xung đột](06-conflicts.md) | ⭐ | Đọc dấu xung đột, `zdiff3`; "ours" và "theirs"; `rerere`; xung đột trong lock file, migration; khi nào nên bỏ và làm lại |
| 7 | [Remote: fetch, pull, push](07-remotes.md) | ⭐ | `origin/main` là gì; vì sao `pull` gây bất ngờ; upstream, fork; `--force-with-lease`; push bị từ chối thì làm gì |
| 8 | [Rebase & lịch sử sạch](08-rebase-history.md) | ⭐ | Rebase so với merge; `rebase -i`, `--autosquash`, `--onto`, `--update-refs` cho chuỗi nhánh; cherry-pick; `git history`; quy tắc với nhánh dùng chung |

## Phần 3: Cứu và điều tra

| # | Bài | Mức | Nội dung chính |
|---|-----|:---:|---|
| 9 | [Hoàn tác & cứu dữ liệu](09-undo-recovery.md) | ⭐ | `restore`, `reset`, `revert` khác nhau ở đâu; reflog, `fsck`; cứu commit, nhánh, stash đã mất; revert một merge; sau khi force-push nhầm |
| 10 | [Điều tra lịch sử](10-history-bisect.md) | ⭐ | `log -S`, `log -L`, `blame` bỏ qua commit định dạng; `bisect run` với `dotnet test` và `mvn test`; so sánh hai nhánh |
| 11 | [Công cụ hằng ngày](11-daily-tools.md) | | `stash` và giới hạn của nó, `worktree` để làm hai việc cùng lúc, hook, tag và `describe`, alias |

## Phần 4: Vận hành

| # | Bài | Mức | Nội dung chính |
|---|-----|:---:|---|
| 12 | [Bảo mật](12-security.md) | 🔴 | Secret lọt vào lịch sử: việc đầu tiên **không** phải là xóa; `git filter-repo`; ký commit bằng SSH; repo lạ và hook độc; ai cũng có thể mạo tên tác giả |
| 13 | [Repo lớn, submodule & LFS](13-large-repos.md) | 🔴 | Vì sao repo phình to; clone một phần, sparse checkout, `git maintenance`; Git LFS; submodule, subtree, hay gói thư viện |
| 14 | [Case study: một ngày tệ hại của bookstore](14-case-study-bookstore.md) | 🏆 | Một ngày với nhiều sự cố nối nhau: nhánh sống lâu, force-push nhầm, secret bị lộ, hotfix, tìm commit gây lỗi; quy ước của team rút ra từ đó |

---

## Bảng tra nhanh: "tôi muốn…"

| Tôi muốn | Lệnh | Bài |
|---|---|:---:|
| Bỏ thay đổi chưa stage của một file ⚠️ | `git restore <file>` | 9 |
| Bỏ file ra khỏi staging, giữ thay đổi | `git restore --staged <file>` | 3 |
| Sửa commit vừa tạo, chưa push | `git commit --amend` | 3 |
| Bỏ commit cuối, giữ lại code | `git reset --soft HEAD~1` | 9 |
| Đảo ngược một commit đã push | `git revert <commit>` | 9 |
| Tìm commit vừa làm mất | `git reflog` | 9 |
| Mang một commit sang nhánh khác | `git cherry-pick <commit>` | 8 |
| Thoát khỏi merge hoặc rebase đang dở | `git merge --abort`, `git rebase --abort` | 6 |
| Biết ai đổi dòng này, và **vì sao** | `git log -L 10,20:<file>` | 10 |
| Sửa gấp nhánh khác mà không cất việc đang làm | `git worktree add -b hotfix/gia ../hotfix main` | 11 |

⚠️ `git restore <file>` là một trong số ít lệnh Git làm mất dữ liệu **không lấy lại được**: thay đổi chưa từng được `add` hay commit thì Git không có bản nào để trả lại. Quy tắc cho cả chuyên đề:

> **Đã commit thì gần như luôn cứu được. Chưa commit thì không.** Nghi ngờ thì commit trước đã.

## Về phiên bản

- Bài viết theo **Git 2.98** (tháng 12/2026). Mọi lệnh chính chạy được từ khoảng 2.40; lệnh mới hơn sẽ ghi rõ có từ bản nào.
- Dùng `git switch` và `git restore` thay cho `git checkout`. Hai lệnh này hết trạng thái thử nghiệm từ 2.51; `checkout` vẫn còn, và bạn vẫn sẽ gặp nó ở khắp nơi.
- `git history` (từ 2.54) giúp sửa lịch sử dễ hơn `rebase -i`, nhưng vẫn đang **thử nghiệm**: biết để dùng trên máy mình, đừng đưa vào script.
- **Git 3.0** đang được chuẩn bị. [Các thay đổi dự kiến](https://git-scm.com/docs/BreakingChanges) cho repo tạo mới gồm: nhánh mặc định là `main`, băm bằng SHA-256, và cách lưu ref mới (reftable).

## Tài liệu tham khảo chung

- [Pro Git](https://git-scm.com/book/en/v2), Scott Chacon và Ben Straub: miễn phí, đọc trực tuyến
- [Tài liệu lệnh Git](https://git-scm.com/docs) · [Git FAQ](https://git-scm.com/docs/gitfaq) · [Ghi chú phát hành](https://github.com/git/git/tree/master/Documentation/RelNotes)
- [Learn Git Branching](https://learngitbranching.js.org/): tập nhánh, merge, rebase bằng hình ảnh
- [Oh Shit, Git!?!](https://ohshitgit.com/): cách thoát khỏi những tình huống hay gặp
