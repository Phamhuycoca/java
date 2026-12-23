# Bài 6: Xung đột ⭐

> Chuyên đề: Git · [← Bài trước](05-branch-merge.md) · [Roadmap](ROADMAP.md) · [Bài sau →](07-remotes.md)

> **Bối cảnh:** Dũng rebase nhánh của mình lên `main`, gặp xung đột ở sáu file. Nghĩ "code của mình mới đúng", Dũng gõ `git checkout --ours .` rồi tiếp tục. Trong lúc rebase, `ours` **không phải** code của Dũng. Ba ngày công biến mất khỏi nhánh, build vẫn xanh vì code cũ vẫn chạy được, và chỉ khi khách hỏi "sao chưa thấy tính năng mới" mọi người mới biết. Xung đột không nguy hiểm. Giải quyết xung đột mà không đọc mới nguy hiểm.

## 🎯 Mục tiêu

- Đọc được dấu xung đột, và luôn thấy bản gốc với `zdiff3`.
- Không bao giờ nhầm ours và theirs.
- Có quy trình giải quyết, và cách kiểm tra kết quả.
- Xử lý lock file, file dự án, migration.
- Để Git nhớ cách giải quyết bằng `rerere`.

---

## 📚 Lý thuyết

### 1. Bình tĩnh trước đã

Xung đột nghĩa là: cả hai bên cùng sửa một chỗ và Git **không dám đoán**. Chưa có gì hỏng. Luôn có đường lui:

```bash
git merge --abort            # hoặc: git rebase --abort, git cherry-pick --abort
```

Mọi thứ trở về như trước khi bắt đầu. Biết điều này rồi thì không còn gì phải vội.

### 2. Đọc dấu xung đột

Mặc định Git chỉ hiện hai phía:

```
<<<<<<< HEAD
  int vat = 10;
=======
  int vat = 5;
>>>>>>> main
```

Nhìn vào đây bạn **không thể biết** ai đúng. Bật `zdiff3` để thấy thêm bản gốc:

```bash
git config --global merge.conflictStyle zdiff3
```

```
<<<<<<< HEAD
  int vat = 10;            ← phía mình
||||||| 730c664
  int vat = 8;             ← GỐC: trước khi hai bên sửa
=======
  int vat = 5;             ← phía kia
>>>>>>> main
```

Giờ đọc được câu chuyện: từ 8, một người lên 10, người kia xuống 5. Đây là hai **ý định** trái nhau, và phải hỏi người, không phải chọn đại.

Quy tắc giải quyết: *lấy bản gốc, áp dụng thay đổi của cả hai phía*. Rất nhiều xung đột có đáp án là **cả hai**, không phải một.

### 3. Ours và theirs

| | `ours` / phần trên | `theirs` / phần dưới |
|---|---|---|
| `git merge main` khi đang ở `feat` | `feat`, code của bạn | `main` |
| `git rebase main` khi đang ở `feat` | **`main`** | **Commit của bạn** |

Vì sao ngược? Rebase chuyển sang `main` trước, rồi đặt lại từng commit của bạn lên đó. Tại thời điểm xung đột, "nơi đang đứng" là `main`; commit của bạn là thứ "được đưa vào".

Chạy thật, nhánh đang giữ `vat = 10`, `main` giữ `vat = 5`:

```bash
git rebase main                      # CONFLICT
git checkout --ours P.java           # vat = 5   ← của main!
git checkout --theirs P.java         # vat = 10  ← của mình
```

> Đừng nhớ "ours là của mình". Nhớ: **ours là nơi đang đứng, theirs là thứ đang được đưa vào.** Và khi không chắc, mở file ra đọc.

### 4. Quy trình

```bash
git status                           # file nào "both modified"
git diff                             # chỉ những chỗ còn xung đột
git log --merge -p -- P.java         # các commit ở HAI PHÍA đã đụng tới file này (khi merge)
```

1. Đọc commit của **phía kia** để biết họ định làm gì. Đây là bước hay bị bỏ nhất.
2. Sửa file, xóa hết dấu `<<<<`, `||||`, `====`, `>>>>`.
3. `git add` file đó, nghĩa là "chỗ này xong".
4. Chạy build và test.
5. `git merge --continue`, hoặc `git rebase --continue`.

Còn sót dấu xung đột không? `git diff --check` sẽ báo; nên đặt nó trong hook hoặc CI.

Lỡ sửa hỏng một file, muốn làm lại từ dấu xung đột ban đầu:

```bash
git checkout --merge P.java
```

### 5. Lấy trọn một phía

Đôi khi đúng là cần: file sinh tự động, hoặc phía kia đã viết lại hoàn toàn.

```bash
git checkout --theirs package-lock.json && git add package-lock.json    # một file
git merge -X theirs feature                                            # chỉ CHỖ XUNG ĐỘT lấy phía kia
git merge -s ours nhanh-bo                                             # ghi nhận đã merge, bỏ HẾT nội dung của nó
```

`-X ours` và `-s ours` khác nhau xa: cái đầu chỉ quyết định các chỗ xung đột, cái sau vứt toàn bộ thay đổi của phía kia.

### 6. `rerere`: nhớ cách giải quyết

*Reuse recorded resolution.* Bật một lần, quên luôn:

```bash
git config --global rerere.enabled true
```

```
Recorded preimage for 'P.java'                        ← lần đầu: Git ghi lại
Resolved 'P.java' using previous resolution.          ← lần sau: tự làm
```

Có ích khi rebase một nhánh nhiều lần, hoặc hủy merge rồi làm lại. Git **không** tự `add` file, nên bạn vẫn phải xem lại trước khi tiếp tục. Lỡ nhớ sai thì `git rerere forget P.java`.

---

## 📚 Những file hay xung đột

| File | Đừng | Nên |
|---|---|---|
| Lock file: `packages.lock.json`, `package-lock.json` | Sửa tay từng dòng | Giải quyết file khai báo trước, lấy một phía của lock file, rồi **sinh lại** bằng công cụ |
| `.csproj`, `pom.xml` | Chọn một phía | Thường cần cả hai dòng thêm. Dùng Central Package Management hoặc BOM để bớt đụng nhau |
| `.sln` | Sửa GUID bằng tay | Lấy một phía, rồi `dotnet sln add` lại. Định dạng `.slnx` mới dễ merge hơn nhiều |
| File sinh từ code (OpenAPI, protobuf) | Merge | Sinh lại, hoặc không commit |
| Changelog, danh sách đăng ký DI | Chọn một phía | Lấy cả hai. `merge=union` trong `.gitattributes` tự làm việc này cho changelog |

```bash
# Lock file của NuGet, sau khi đã giải quyết xong .csproj
git checkout --theirs packages.lock.json
dotnet restore --force-evaluate
git add packages.lock.json
```

**Migration cơ sở dữ liệu** cần chú ý riêng, vì hai migration từ hai nhánh thường **không xung đột** mà vẫn hỏng:

| | Chuyện gì xảy ra | Cách làm |
|---|---|---|
| Flyway | Hai nhánh cùng tạo `V12__…sql` với tên khác nhau. Git thấy hai file mới, merge sạch. Flyway báo trùng phiên bản khi khởi động | Đánh số theo thời gian: `V20261223_0930__…` |
| EF Core | Hai migration cùng sửa `ModelSnapshot`. Snapshot xung đột | Bỏ migration **của mình**, lấy snapshot của `main`, rồi `dotnet ef migrations add` lại |

Đừng merge tay `ModelSnapshot`: nó sai mà vẫn biên dịch được, và lỗi hiện ra ở migration kế tiếp.

---

## 💻 Thử tay

```bash
git init -b main xungdot && cd xungdot
git config user.name An && git config user.email an@bookstore.vn
git config merge.conflictStyle zdiff3 && git config rerere.enabled true
printf 'class Price {\n  int vat = 8;\n}\n' > P.java; git add .; git commit -m "Gốc"
git switch -c feat; sed -i 's/8;/10;/' P.java; git commit -am "Thuế 10"
git switch main;    sed -i 's/8;/5;/'  P.java; git commit -am "Thuế 5"

git switch feat
git merge main || true          # xung đột: đọc xem HEAD là ai
cat P.java
git ls-files -u                 # ba bản: 1 = gốc, 2 = ours, 3 = theirs
git merge --abort

git rebase main || true         # xung đột: giờ HEAD là ai?
cat P.java
git checkout --theirs P.java    # của mình
git add P.java
GIT_EDITOR=true git rebase --continue

git reset --hard ORIG_HEAD      # quay lại trước khi rebase
git rebase main || true         # "using previous resolution"
cat P.java                      # rerere đã sửa sẵn
git rebase --abort
```

Xem trước có xung đột không, **không đụng** tới thư mục làm việc (Git 2.38 trở lên):

```bash
git merge-tree --write-tree --name-only main feat
```

---

## 🛒 Áp dụng vào bookstore

Sau sự cố của Dũng, team thêm một bước bắt buộc: sau khi rebase có xung đột, so nhánh **trước và sau**.

```bash
git range-diff main ORIG_HEAD HEAD       # từng commit: trước rebase và sau rebase
git diff ORIG_HEAD HEAD --stat           # có file nào thay đổi bất ngờ không?
```

Trong `range-diff`, `=` là không đổi, `!` là nội dung đã đổi, `<` là commit chỉ có ở bản **trước**, `>` là chỉ có ở bản sau. Một dấu `<` không có `>` cùng tên đi kèm là commit đã **biến mất**, và đó chính là hình ảnh nhánh của Dũng.

Và khi nào thì bỏ, làm lại?

| Tình huống | Làm |
|---|---|
| Vài file, hiểu cả hai phía | Giải quyết |
| Rebase 30 commit, xung đột lặp ở từng commit | `--abort`, squash nhánh lại trước, rồi rebase một lần |
| Phía kia đã tái cấu trúc cả module | Tạo nhánh mới từ `main`, làm lại thay đổi của mình. Thường nhanh hơn |
| Không hiểu ý phía kia | Dừng. Gọi người viết. Năm phút nói chuyện rẻ hơn một sự cố |

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Nhầm `ours` khi rebase | Mất code của mình | "Ours là nơi đang đứng"; kiểm tra bằng `range-diff` |
| "Accept current" cho mọi file | Xóa việc của đồng nghiệp | Đọc từng chỗ |
| Không bật `zdiff3` | Đoán mò | Bật ngay |
| Giải quyết xong không chạy test | Hỏng âm thầm | Build và test trước `--continue` |
| Sửa thêm việc khác trong merge commit | Thay đổi không ai review | Merge chỉ để merge |
| Merge tay lock file | Phiên bản không nhất quán | Sinh lại |

---

## 💼 Câu hỏi phỏng vấn

**1. Khi nào Git báo xung đột?**
<details><summary>Đáp án</summary>

Khi hai phía cùng sửa một vùng dòng (hoặc sát nhau) theo cách khác nhau so với tổ tiên chung, hoặc một bên sửa file mà bên kia xóa hay đổi tên. Hai người sửa hai chỗ xa nhau trong cùng file thì không xung đột.
</details>

**2. `ours` và `theirs` khác gì giữa merge và rebase?**
<details><summary>Đáp án</summary>

`ours` luôn là nơi HEAD đang đứng. Khi merge, đó là nhánh của bạn. Khi rebase, Git đứng trên nhánh đích và áp lại từng commit của bạn, nên `ours` là nhánh đích và `theirs` là commit của bạn.
</details>

**3. `rerere` làm gì?**
<details><summary>Đáp án</summary>

Ghi lại cách bạn giải quyết một xung đột và tự áp dụng khi gặp lại đúng xung đột đó. Hữu ích khi rebase nhiều lần. Kết quả vẫn cần xem lại, vì nếu lần đầu giải quyết sai thì nó lặp lại cái sai.
</details>

**4. Lock file bị xung đột thì làm gì?**
<details><summary>Đáp án</summary>

Không merge tay. Giải quyết file khai báo phụ thuộc trước, lấy một phía của lock file, rồi chạy công cụ để sinh lại và commit kết quả.
</details>

**5. Hai nhánh cùng thêm migration, merge không xung đột. Có ổn không?**
<details><summary>Đáp án</summary>

Chưa chắc. Có thể trùng số phiên bản, sai thứ tự, hoặc snapshot của EF Core không khớp. Cần chạy toàn bộ migration trên một database trống trong CI, dùng số phiên bản theo thời gian, và tạo lại migration của nhánh sau khi đưa `main` vào.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Chạy phần "Thử tay". Trước mỗi lần `cat`, đoán HEAD là ai.
2. Tạo xung đột kiểu "một bên xóa, một bên sửa". `git status` nói gì, và giải quyết thế nào?

**Trung bình**
3. Bật và tắt `zdiff3` với một xung đột mà đáp án đúng là **cả hai**. Bạn có đoán ra được khi thiếu bản gốc không?
4. Diễn lại sự cố của Dũng, rồi dùng `range-diff` để phát hiện.

**Nâng cao**
5. Viết bước CI kiểm tra: không còn dấu xung đột, và migration chạy sạch trên database trống.

---

## 🔗 Tài liệu tham khảo

- Git: [How conflicts are presented](https://git-scm.com/docs/git-merge#_how_conflicts_are_presented) · [`git rerere`](https://git-scm.com/docs/git-rerere) · [`git merge-tree`](https://git-scm.com/docs/git-merge-tree) · [`git range-diff`](https://git-scm.com/docs/git-range-diff)
- [Take advantage of zdiff3](https://www.ductile.systems/zdiff3/)
- EF Core: [Migrations in Team Environments](https://learn.microsoft.com/en-us/ef/core/managing-schemas/migrations/teams)
- Liên quan trong repo: [CI/CD bài 10: database migration](../11-ci-cd/10-database-migrations.md)
