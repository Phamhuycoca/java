# Bài 10: Truy tìm trong lịch sử ⭐

> Chuyên đề: Git · [← Bài trước](09-undo-recovery.md) · [Roadmap](ROADMAP.md) · [Bài sau →](11-daily-tools.md)

> **Bối cảnh:** Khách báo thuế tính sai. Bản tháng trước đúng, bản hôm nay sai, giữa hai bản là 600 commit. Ba người chia nhau đọc diff từ sáng tới chiều. Tối hôm đó Lan viết một test bốn dòng, gõ `git bisect run`, đi pha cà phê, và quay lại thấy tên một commit: "nâng thư viện làm tròn số". Không ai nghi ngờ nó cả. 600 commit cần nhiều nhất **mười** lần thử. Máy làm việc đó trong sáu phút.

## 🎯 Mục tiêu

- Tìm commit đã thêm hoặc xóa một đoạn code, dù nó không còn trong file.
- Xem lịch sử của **một hàm**, không phải cả file.
- Dùng `blame` để hiểu, không phải để trách, và bỏ qua commit định dạng.
- Tự động tìm commit gây lỗi với `bisect run`, dùng `dotnet test` hoặc `mvn test`.
- So sánh hai nhánh, hai bản phát hành.

---

## 📚 Lý thuyết

### 1. Chọn công cụ theo câu hỏi

| Câu hỏi | Lệnh |
|---|---|
| Đoạn code này xuất hiện hoặc biến mất khi nào? | `git log -S'VatRate'` |
| Dòng nào **đụng tới** mẫu này? | `git log -G'VatRate\s*='` |
| Hàm này đã thay đổi thế nào? | `git log -L :CalcTax:src/Tax.cs` |
| Dòng 40–60 đã thay đổi thế nào? | `git log -L 40,60:src/Tax.cs` |
| Ai viết dòng này, trong commit nào? | `git blame -L 40,60 src/Tax.cs` |
| File này trước kia tên gì? | `git log --follow -- src/Tax.cs` |
| File bị xóa ở commit nào? | `git log --diff-filter=D -- '**/Tax.cs'` |
| Message có nhắc tới #512 | `git log --grep='#512'` |
| Commit nào **gây ra lỗi**? | `git bisect` |
| Commit này đã vào bản phát hành nào? | `git tag --contains <mã>` |

Lọc thêm được: `--since='2 weeks ago'`, `--author=An`, `-- src/Pricing/`, và `-p` để xem diff.

### 2. `-S` và `-G`

- `-S'chuỗi'`: số lần xuất hiện của chuỗi **thay đổi**. Hợp để tìm lúc sinh ra hoặc biến mất. Còn gọi là "cuốc chim" (pickaxe).
- `-G'regex'`: dòng được thêm hoặc xóa có khớp. Bắt được cả lúc dòng bị sửa hoặc di chuyển.

```bash
git log -S'return 10' --oneline -- src
```

```
0022820 Commit 27
```

Trong repo thử có 40 commit, `-S` chỉ thẳng ra một. Tìm một hàm đã bị xóa từ lâu: `git log -S'CalcLegacyTax' -p --all`.

### 3. Lịch sử của một hàm

```bash
git log -L :vat:src/Tax.java
```

Git tự tìm ranh giới của hàm `vat` và hiện từng lần nó đổi. Để nhận đúng hàm trong từng ngôn ngữ, khai trong `.gitattributes`:

```
*.cs     diff=csharp
*.java   diff=java
```

Dòng này còn làm phần đầu mỗi đoạn diff (`@@ … @@ tên hàm`) hiện đúng tên.

### 4. `blame`

```bash
git blame -w -C -L 40,60 src/Tax.cs
```

`-w` bỏ qua đổi khoảng trắng. `-C` nhận ra dòng được chép hoặc chuyển từ file khác trong cùng commit.

Blame trả lời "commit nào", và commit trả lời "vì sao". Bước tiếp theo luôn là `git show <mã>`, đọc message, rồi mở pull request.

**Commit định dạng làm hỏng blame.** Sau khi chạy `dotnet format` cho cả repo, mọi dòng thuộc về người chạy lệnh. Khai những commit đó vào một file:

```
# .git-blame-ignore-revs
# Chạy dotnet format lần đầu
5ae36da0c5e4…40 ký tự…
```

```bash
git config blame.ignoreRevsFile .git-blame-ignore-revs
```

Trước và sau:

```
5ae36da0 1) public class Tax {            →   00228208 1) public class Tax {
5ae36da0 2)   public static int vat()…    →   00228208 2)   public static int vat()…
```

GitHub tự đọc file tên đúng như vậy ở gốc repo. Vì nó cần mã commit cố định, đừng squash commit định dạng rồi khai mã cũ: khai mã **sau khi** đã vào `main`. Có một điều phiền: nếu đã đặt cấu hình này ở tầng global, repo nào không có file đó thì `git blame` báo lỗi, nên đặt theo từng repo.

### 5. `bisect`: tìm nhị phân trong lịch sử

Bạn biết một bản tốt và một bản xấu. Git chọn commit ở giữa, bạn trả lời, khoảng còn lại giảm một nửa:

| Số commit | Số lần thử, khoảng |
|---|---|
| 40 | 6 |
| 600 | 10 |
| 10.000 | 14 |

Bằng tay:

```bash
git bisect start
git bisect bad                       # bản hiện tại xấu
git bisect good v2.3.0               # bản này tốt
# Git đưa bạn tới commit ở giữa. Thử, rồi trả lời:
git bisect good                      # hoặc: bad, skip
git bisect reset                     # xong thì về chỗ cũ
```

Tự động:

```bash
git bisect start HEAD v2.3.0
git bisect run ./kiem-tra.sh
git bisect reset
```

Git đọc **mã thoát** của script:

| Mã thoát | Git hiểu là |
|---|---|
| 0 | Tốt |
| 1–127, trừ 125 | Xấu |
| **125** | Không thử được, bỏ qua commit này |
| 128 trở lên | Dừng hẳn |

Mã 125 là chỗ hay sai nhất. Một commit **không biên dịch được** không phải là commit gây lỗi. Nhưng `dotnet test` trả về `1` trong **cả hai** trường hợp, test đỏ và build hỏng. Phải tách ra.

---

## 💻 Script cho bisect

**C#**

```bash
#!/bin/sh
# kiem-tra.sh, đặt NGOÀI repo
dotnet build tests/Pricing.Tests -v q --nologo || exit 125
dotnet test  tests/Pricing.Tests --no-build --nologo --filter "FullyQualifiedName~ThueLamTron"
```

**Java**

```bash
#!/bin/sh
mvn -q test-compile || exit 125
mvn -q surefire:test -Dtest=ThueLamTronTest
```

Test mới viết hôm nay **không tồn tại** ở các commit cũ. Hai cách: để script ngoài repo và chép file test vào trước mỗi lần chạy, rồi dọn lại sau:

```bash
#!/bin/sh
cp ../ThueLamTronTest.cs tests/Pricing.Tests/
dotnet build tests/Pricing.Tests -v q --nologo; b=$?
if [ $b -eq 0 ]; then dotnet test tests/Pricing.Tests --no-build --nologo --filter ThueLamTron; kq=$?; else kq=125; fi
rm tests/Pricing.Tests/ThueLamTronTest.cs
exit $kq
```

Hoặc đặt test trong một project riêng ngoài repo, tham chiếu vào.

### Thử tay

40 commit, lỗi được đưa vào ở commit 27, và commit 20 cố ý không biên dịch được. Cần JDK 17 trở lên, chạy trong Git Bash:

```bash
git init -b main bis; cd bis
git config user.name Lan; git config user.email lan@bookstore.vn
mkdir src
for i in $(seq 1 40); do
  n=8; [ $i -ge 27 ] && n=10
  echo "public class Tax { public static int vat(){ return $n; } }" > src/Tax.java
  [ $i = 20 ] && echo "lỗi cú pháp" >> src/Tax.java
  echo $i > so; git add .; git commit -qm "Commit $i"
  [ $i = 1 ] && git tag v1
done

cat > ../test.sh <<'EOF'
#!/bin/sh
mkdir -p ../out
javac -d ../out src/Tax.java 2>/dev/null || exit 125
echo 'public class T { public static void main(String[] a){ System.exit(Tax.vat()==8 ? 0 : 1); } }' > ../out/T.java
java -cp ../out ../out/T.java
EOF
chmod +x ../test.sh

git bisect start HEAD v1
git bisect run ../test.sh
git bisect reset
git log -S'return 10' --oneline -- src
```

```
Bisecting: 19 revisions left to test after this (roughly 4 steps)
[e85c190…] Commit 20                       ← không biên dịch được: 125, Git thử commit bên cạnh
[13c55c2…] Commit 21
[370cf1a…] Commit 31
[b1b9ff6…] Commit 26
[4996147…] Commit 29
[0022820…] Commit 27
0022820… is the first bad commit
```

Sáu, bảy lần thử cho 40 commit. Khi gặp commit phải bỏ qua, Git chọn một commit khác gần giữa, nên các bước trên máy bạn có thể khác, nhưng kết luận vẫn là commit 27. Đổi `exit 125` thành `exit 1` rồi chạy lại: bisect sẽ **tự tin chỉ sai** vào commit 20.

### Bisect bằng tính chất khác

Không chỉ tìm lỗi. Bất cứ thứ gì chuyển từ "có" sang "không" một lần đều tìm được: từ khi nào chậm hơn 200 ms, từ khi nào file phát hành lớn hơn 100 MB. Đổi tên cho dễ hiểu:

```bash
git bisect start --term-old=nhanh --term-new=cham
```

Thêm `--first-parent` để chỉ xét các commit trên `main`, bỏ qua commit `wip` bên trong nhánh: nhanh hơn, và mỗi kết quả là một pull request.

---

## 📚 So sánh hai nhánh, hai bản

```bash
git log --oneline v2.3.0..v2.4.0              # có gì mới trong 2.4.0
git log --oneline --first-parent v2.3.0..v2.4.0   # chỉ các pull request
git diff main...feature                       # ba chấm: nhánh này THÊM gì, bỏ qua chuyện main đi tiếp
git diff main feature                         # hai đầu khác nhau thế nào
git log --oneline --left-right --cherry-pick main...release/2.3   # commit chỉ có ở một bên, bỏ các bản cherry-pick
git shortlog -sn v2.3.0..v2.4.0               # ai đóng góp bao nhiêu commit
```

Ba chấm trong `diff` là cái GitHub hiện ở tab "Files changed". Hai chấm và ba chấm trong `log` và `diff` có nghĩa **khác nhau**; nhầm chúng là nguồn gốc của câu "sao diff có cả code không phải của tôi".

---

## 🛒 Áp dụng vào bookstore

Quy trình khi có lỗi mới xuất hiện:

1. Xác định bản tốt gần nhất: production đang chạy tag nào, tag nào chưa bị.
2. `git log --oneline --first-parent tốt..xấu -- src/Pricing`. Dưới mười dòng thì đọc luôn, khỏi bisect.
3. Viết test tái hiện. Test này rồi sẽ được giữ lại.
4. `git bisect run`.
5. `git show` commit tìm được, đọc message và pull request. Lý do ban đầu thường vẫn đúng, nên **sửa**, đừng chỉ đảo lại.

Bisect chỉ tốt khi commit tốt. Commit nhỏ, luôn build được, thì kết quả là "dòng này". Commit 31 file thì kết quả là "đâu đó trong 31 file".

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Không dùng mã 125 cho lỗi build | Chỉ sai thủ phạm | Tách build và test |
| Test chập chờn trong bisect | Một câu trả lời sai là sai hết | Chạy lặp vài lần, hoặc sửa test trước |
| Không kiểm tra lại bản "tốt" | Bisect trên giả định sai | Chạy script ở cả hai đầu trước |
| Quên `git bisect reset` | Làm việc tiếp ở detached HEAD | Reset ngay; `git status` có nhắc |
| Dùng blame để tìm người có lỗi | Không ai muốn viết message thật nữa | Tìm **lý do**, không tìm người |
| Clone nông (`--depth 1`) | Không có lịch sử để tìm | `git fetch --unshallow` |

---

## 💼 Câu hỏi phỏng vấn

**1. `git bisect` hoạt động thế nào?**
<details><summary>Đáp án</summary>

Tìm nhị phân giữa một commit tốt và một commit xấu. Mỗi bước Git checkout commit ở giữa, người hoặc script trả lời tốt hay xấu, và khoảng cần xét giảm một nửa. 600 commit cần khoảng 10 lần. `bisect run` tự động hóa bằng mã thoát của script.
</details>

**2. Mã thoát 125 trong `bisect run` để làm gì?**
<details><summary>Đáp án</summary>

Báo commit này không thử được, ví dụ không biên dịch, để Git bỏ qua. Nếu trả về 1, Git coi đó là commit xấu và có thể kết luận sai. Vì `dotnet test` trả về 1 cho cả lỗi build và test đỏ nên phải build riêng trước.
</details>

**3. `git log -S` khác `-G` thế nào?**
<details><summary>Đáp án</summary>

`-S` tìm commit làm thay đổi số lần xuất hiện của chuỗi, tức là lúc nó được thêm hoặc bị xóa. `-G` tìm commit có dòng thêm hoặc xóa khớp biểu thức chính quy, kể cả khi tổng số lần không đổi.
</details>

**4. Sau khi định dạng lại toàn bộ code, `blame` vô dụng. Khắc phục?**
<details><summary>Đáp án</summary>

Để việc định dạng trong commit riêng, ghi mã đầy đủ vào `.git-blame-ignore-revs`, và đặt `blame.ignoreRevsFile`. GitHub cũng tự đọc file này.
</details>

**5. `git diff main..feature` khác `git diff main...feature`?**
<details><summary>Đáp án</summary>

Hai chấm so trực tiếp hai đầu nhánh, nên gồm cả thay đổi mới của main dưới dạng đảo ngược. Ba chấm so feature với tổ tiên chung, chỉ hiện những gì feature thêm vào, giống trang pull request.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Chọn một hàm trong dự án của bạn, xem lịch sử của nó bằng `git log -L`.
2. Tìm commit đã xóa một file nào đó, và khôi phục file ấy.

**Trung bình**
3. Chạy phần "Thử tay". Đổi `125` thành `1` và giải thích kết quả sai.
4. Tạo `.git-blame-ignore-revs` cho dự án thật. So `blame` trước và sau.

**Nâng cao**
5. Lấy một lỗi đã sửa trong dự án của bạn, viết test, và dùng `bisect run` để tìm commit đã gây ra nó. Lỗi đã sống bao lâu trước khi có người phát hiện?
6. Bisect theo hiệu năng: script trả về xấu khi thời gian trung vị của 5 lần chạy vượt ngưỡng.

---

## 🔗 Tài liệu tham khảo

- [`git bisect`](https://git-scm.com/docs/git-bisect) · [`git log`](https://git-scm.com/docs/git-log) · [`git blame`](https://git-scm.com/docs/git-blame)
- Pro Git: [Searching](https://git-scm.com/book/en/v2/Git-Tools-Searching) · [Debugging with Git](https://git-scm.com/book/en/v2/Git-Tools-Debugging-with-Git)
- GitHub Docs: [Ignore commits in the blame view](https://docs.github.com/en/repositories/working-with-files/using-files/viewing-and-understanding-files#ignore-commits-in-the-blame-view)
