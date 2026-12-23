# Bài 2: Cài đặt và cấu hình

> Chuyên đề: Git · [← Bài trước](01-git-fundamentals.md) · [Roadmap](ROADMAP.md) · [Bài sau →](03-commits-staging.md)

> **Bối cảnh:** Bình vào team bookstore, đổi **một dòng** trong `PriceService.cs` và mở pull request đầu tiên. Diff báo 1.204 dòng xóa, 1.204 dòng thêm. Người review không thể biết dòng nào là thật. Editor của Bình đã lưu lại cả file với kiểu xuống dòng của Windows. Tuần sau, script `entrypoint.sh` cũng do Bình sửa làm container không khởi động: `exec format error`, dù nội dung nhìn hoàn toàn đúng. Và khi thống kê đóng góp cuối quý, 140 commit của Bình thuộc về `binh.gamer98@gmail.com`. Ba sự cố, một nguyên nhân: chưa ai cấu hình Git cho đàng hoàng.

## 🎯 Mục tiêu

- Hiểu bốn tầng cấu hình, và tìm ra một giá trị đến **từ đâu**.
- Dùng đúng email cho từng nhóm dự án, tự động.
- Xử lý dứt điểm chuyện CRLF/LF bằng `.gitattributes`.
- Kết nối GitHub bằng SSH.
- Bật những cấu hình mặc định nên có từ lâu.

---

## 📚 Lý thuyết

### 1. Bốn tầng cấu hình

| Tầng | File | Áp dụng cho | Ghi bằng |
|---|---|---|---|
| System | `/etc/gitconfig` | Cả máy | `git config --system` |
| Global | `~/.gitconfig` | Mọi repo của bạn | `git config --global` |
| Local | `.git/config` | Repo này | `git config` |
| Dòng lệnh | – | Một lệnh | `git -c khóa=giá-trị …` |

Tầng dưới đè tầng trên. Khi Git cư xử lạ, đừng đoán:

```bash
git config --list --show-origin --show-scope       # mọi giá trị, kèm file chứa nó
git config --show-origin user.email                # riêng một khóa
```

`.git/config` **không** được commit, nên không chia sẻ cấu hình cho team bằng cách này được. Thứ chia sẻ được là `.gitattributes` và `.gitignore`.

### 2. Tên và email

```bash
git config --global user.name  "Tran Binh"
git config --global user.email "binh@bookstore.vn"
```

Git tin bất cứ gì bạn khai. GitHub ghép commit với tài khoản **qua email**, nên email sai thì commit không về tên bạn. Muốn giấu email thật, GitHub cấp sẵn một địa chỉ dạng `…@users.noreply.github.com`.

Vừa làm việc công ty vừa làm dự án riêng thì để Git tự chọn theo thư mục:

```ini
# ~/.gitconfig
[user]
    name = Tran Binh
    email = binh.ca.nhan@example.com

[includeIf "gitdir/i:C:/work/"]
    path = ~/.gitconfig-work
```

```ini
# ~/.gitconfig-work
[user]
    email = binh@bookstore.vn
```

Mọi repo nằm dưới `C:/work/` dùng email công ty. Dấu `/` ở cuối là bắt buộc: nó có nghĩa "mọi thứ bên trong". `/i` là không phân biệt hoa thường, nên có trên Windows.

An toàn hơn nữa: `git config --global user.useConfigOnly true` làm Git **từ chối** commit khi chưa khai email, thay vì tự đoán từ tên máy.

### 3. CRLF và LF

Windows kết thúc dòng bằng hai ký tự `\r\n` (CRLF), Linux và macOS bằng một `\n` (LF). Hai file nhìn giống hệt nhau trên màn hình, và khác nhau ở **mọi dòng** đối với Git.

| Hậu quả | Vì sao |
|---|---|
| Diff báo sửa cả file | Mọi dòng đều đổi ký tự cuối |
| Script chạy trong container báo `no such file` hoặc `exec format error` | Linux đọc `#!/bin/bash\r` và đi tìm chương trình tên `bash\r` |
| Xung đột khắp nơi khi merge | Hai người lưu hai kiểu |

Có hai cách xử lý, và chỉ một cách đáng dùng:

| | `core.autocrlf` | `.gitattributes` |
|---|---|---|
| Nằm ở | Máy từng người | **Trong repo** |
| Ai cũng có | Không, tùy người cài | Có, clone về là có |
| Theo loại file | Không | Có |

```
# .gitattributes, đặt ở gốc repo
* text=auto

# Luôn LF, kể cả trên Windows: những file này chạy trong container
*.sh         text eol=lf
Dockerfile   text eol=lf
mvnw         text eol=lf
gradlew      text eol=lf

# Luôn CRLF: công cụ Windows cần
*.cmd        text eol=crlf
*.bat        text eol=crlf

# Đừng đụng vào
*.png        binary
*.jar        binary
*.dll        binary
*.snk        binary
```

`text=auto` nghĩa là: trong repo luôn lưu LF, ra thư mục làm việc thì tùy máy. Khi có `.gitattributes`, nó thắng `core.autocrlf`.

Repo đã lộn xộn sẵn thì chuẩn hóa một lần, trong **một commit riêng**:

```bash
git add --renormalize .
git status --short                      # những file từng được lưu CRLF trong repo
git commit -m "Chuẩn hóa xuống dòng"
```

Kiểm tra từng file đang ở kiểu nào:

```bash
git ls-files --eol
```

```
i/lf    w/crlf  attr/text=auto        	A.cs
```

`i/` là trong repo, `w/` là trong thư mục làm việc. Dòng trên là trạng thái **bình thường** trên Windows: repo giữ LF, máy bạn dùng CRLF, diff sạch.

### 4. SSH hay HTTPS?

| | HTTPS | SSH |
|---|---|---|
| Đăng nhập | Token, thường do Git Credential Manager giữ hộ | Cặp khóa |
| Qua tường lửa công ty | Dễ | Cổng 22 có thể bị chặn |
| Hợp với | Bắt đầu nhanh, Windows | Làm hằng ngày, nhiều tài khoản |

Cả hai đều tốt. GitHub không còn nhận mật khẩu tài khoản cho lệnh Git từ năm 2021.

```bash
ssh-keygen -t ed25519 -C "binh@laptop-cong-ty"     # đặt passphrase
cat ~/.ssh/id_ed25519.pub                          # dán file .pub này vào GitHub → Settings → SSH keys
ssh -T git@github.com                              # "Hi …! You've successfully authenticated"
```

File **không** có đuôi `.pub` là khóa bí mật: không gửi cho ai, không commit, không chép giữa các máy. Mỗi máy một khóa, để mất máy nào thì gỡ khóa của máy đó.

---

## 💻 Cấu hình nên bật ngay

```bash
git config --global init.defaultBranch main
git config --global pull.ff only                   # pull không tự tạo merge commit (bài 7)
git config --global push.autoSetupRemote true      # nhánh mới: git push là đủ, khỏi --set-upstream
git config --global fetch.prune true               # nhánh đã xóa ở remote thì xóa luôn origin/… (2.40 trở lên đều có)
git config --global merge.conflictStyle zdiff3     # xung đột hiện thêm bản GỐC (bài 6)
git config --global rerere.enabled true            # nhớ cách bạn đã giải quyết xung đột (bài 6)
git config --global rebase.autoStash true          # rebase khi đang có thay đổi dở
git config --global rebase.autoSquash true         # ghép commit fixup! tự động (bài 8)
git config --global diff.algorithm histogram       # diff dễ đọc hơn khi di chuyển code
git config --global diff.colorMoved default        # tô màu khác cho đoạn chỉ bị di chuyển
git config --global branch.sort -committerdate     # nhánh mới dùng nằm trên cùng
git config --global core.quotePath false           # hiện đúng tên file tiếng Việt
git config --global help.autocorrect prompt        # gõ sai lệnh thì hỏi, không tự chạy
```

**Editor.** Mặc định là Vim, và nhiều người mắc kẹt trong đó ở lần commit đầu tiên (thoát: `Esc`, gõ `:q!`, Enter):

```bash
git config --global core.editor "code --wait"      # VS Code. Thiếu --wait thì commit hỏng ngay
```

**Alias.** Vài cái đủ dùng, đừng biến thành một ngôn ngữ riêng:

```bash
git config --global alias.st  "status --short --branch"
git config --global alias.lg  "log --oneline --graph --decorate --all -20"
git config --global alias.last "log -1 --stat"
git config --global alias.unpushed "log --oneline --branches --not --remotes"
```

Trên Windows thêm một dòng cho repo Java có đường dẫn sâu: `git config --global core.longpaths true`.

---

## 🛒 Áp dụng vào bookstore

| Sự cố | Sửa |
|---|---|
| Diff 1.204 dòng cho một thay đổi | `.gitattributes` ở gốc repo, một commit chuẩn hóa, báo trước cho cả team |
| `entrypoint.sh` không chạy trong container | `*.sh text eol=lf` |
| Commit mang email cá nhân | `includeIf` theo thư mục; `useConfigOnly` để không bao giờ đoán |

Commit chuẩn hóa sẽ làm mọi nhánh đang mở bị xung đột, nên chọn lúc ít nhánh nhất. Và ghi mã của nó vào `.git-blame-ignore-revs`, để `blame` không đổ mọi dòng cho người chuẩn hóa ([bài 10](10-history-bisect.md)).

Khi review một pull request đã lỡ có diff cả file, thêm `?w=1` vào địa chỉ trang GitHub, hoặc dùng `git diff --ignore-space-at-eol`, để thấy thay đổi thật.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Dựa vào `core.autocrlf` của từng người | Người mới vào là hỏng lại | `.gitattributes` trong repo |
| Thiếu `binary` cho file đặc biệt | Có thể hỏng file nhị phân bị nhận nhầm là text | Khai rõ |
| Copy nguyên `.gitconfig` trên mạng | Hành vi lạ không hiểu vì sao | Chỉ thêm dòng bạn giải thích được |
| `core.editor "code"` thiếu `--wait` | "Aborting commit due to empty commit message" | `code --wait` |
| Một khóa SSH chép cho mọi máy | Mất một máy phải thay tất cả | Mỗi máy một khóa |
| `http.sslVerify false` để qua proxy công ty | Ai cũng giả làm GitHub được | Thêm chứng chỉ của công ty: `http.sslCAInfo` |

---

## 💼 Câu hỏi phỏng vấn

**1. Vì sao một thay đổi nhỏ lại hiện diff cả file? Sửa thế nào?**
<details><summary>Đáp án</summary>

Thường do kiểu xuống dòng đổi giữa CRLF và LF, khiến mọi dòng khác nhau. Sửa bằng `.gitattributes` với `* text=auto` để repo luôn lưu LF, khai kiểu riêng cho script và file nhị phân, rồi chạy `git add --renormalize .` trong một commit riêng. Cấu hình trong repo tốt hơn `core.autocrlf` vì mọi người đều có.
</details>

**2. Cấu hình global và local khác nhau thế nào?**
<details><summary>Đáp án</summary>

Global nằm trong `~/.gitconfig`, áp dụng cho mọi repo của người dùng. Local nằm trong `.git/config`, chỉ cho repo đó, và đè global. Dùng `git config --list --show-origin` để biết giá trị đến từ file nào.
</details>

**3. Làm sao dùng email công ty cho dự án công ty và email riêng cho dự án khác?**
<details><summary>Đáp án</summary>

Dùng `includeIf "gitdir:…/"` trong cấu hình global để nạp thêm file cấu hình khi repo nằm dưới một thư mục nhất định. Bật `user.useConfigOnly` để Git không tự đoán email.
</details>

**4. Script shell chạy trên máy dev nhưng lỗi trong container. Nghi ngờ gì?**
<details><summary>Đáp án</summary>

File bị lưu CRLF nên dòng shebang có thêm ký tự `\r`, và Linux tìm một trình thông dịch không tồn tại. Kiểm tra bằng `git ls-files --eol` hoặc `file`. Khai `*.sh text eol=lf`. Khả năng khác là file thiếu quyền thực thi: `git update-index --chmod=+x`.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Chạy `git config --list --show-origin --show-scope`. Có dòng nào bạn không biết từ đâu ra không?
2. Tạo cấu hình `includeIf` cho hai thư mục và chứng minh mỗi nơi dùng một email.

**Trung bình**
3. Tạo repo, commit một file LF, đổi nó sang CRLF. Xem `git diff --stat` trước và sau khi có `.gitattributes`.
4. Viết `.gitattributes` cho dự án thật của bạn. Chạy `git ls-files --eol | grep -v "i/lf"`: còn lại những file nào, và chúng có nên như vậy không?

**Nâng cao**
5. Thêm một bước CI làm đỏ pull request nếu có file text được lưu CRLF trong repo.

---

## 🔗 Tài liệu tham khảo

- [`git config`](https://git-scm.com/docs/git-config) · [gitattributes](https://git-scm.com/docs/gitattributes)
- [How Core Git Devs Configure Git](https://blog.gitbutler.com/how-git-core-devs-configure-git/)
- GitHub Docs: [Connecting with SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh) · [Setting your commit email address](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-email-preferences/setting-your-commit-email-address)
- Liên quan trong repo: [Docker bài 3: Dockerfile](../03-docker/ROADMAP.md)
