# Bài 13: Repo lớn và code dùng chung 🔴

> Chuyên đề: Git · [← Bài trước](12-security.md) · [Roadmap](ROADMAP.md) · [Bài sau →](14-case-study-bookstore.md)

> **Bối cảnh:** Clone repo bookstore mất 11 phút. Code chỉ có 40 MB, nhưng `.git` nặng 3,8 GB. Thủ phạm: `docs/demo.mp4`, 90 MB, được sửa và commit lại 38 lần, rồi có người xóa đi vào năm ngoái vì "repo nặng quá". Xóa xong, repo **không nhẹ đi một byte nào**. Cùng lúc, thư viện `Bookstore.Common` được chép tay giữa bốn repo, và mỗi repo có một bản hơi khác. Hai vấn đề khác nhau, cùng một câu hỏi: cái gì nên nằm trong Git, và nằm ở đâu?

## 🎯 Mục tiêu

- Tìm ra thứ làm repo phình to.
- Clone nhanh bằng partial clone, sparse checkout, và biết clone nông có gì bất tiện.
- Quyết định khi nào dùng Git LFS, khi nào **không** để trong Git.
- Chọn giữa submodule, subtree, gói thư viện và monorepo.

---

## 📚 Repo phình to

### 1. Vì sao xóa không làm nhẹ đi?

Commit cũ vẫn chứa file ([bài 4](04-git-internals.md)). Với text, Git nén rất tốt: hàng nghìn phiên bản của một file code chỉ tốn chút ít. Với file đã nén sẵn (`mp4`, `zip`, `dll`, `jar`, ảnh), hai phiên bản gần như không có gì chung để nén, nên **mỗi lần sửa là thêm nguyên một bản**.

Thử: một file ngẫu nhiên 4 MB sửa 5 lần thì `.git` là 19,6 MB. Xóa file, commit, `git gc`: vẫn 19,6 MB.

### 2. Tìm thủ phạm

```bash
git count-objects -vH                         # size-pack là dung lượng thật

git rev-list --objects --all \
  | git cat-file --batch-check='%(objecttype) %(objectname) %(objectsize) %(rest)' \
  | grep '^blob' | sort -k3 -n -r | head -20
```

Danh sách này gồm cả file đã xóa từ lâu. Phân tích kỹ hơn: `git filter-repo --analyze`, hoặc [git-sizer](https://github.com/github/git-sizer).

Dọn hẳn nghĩa là viết lại lịch sử, với mọi cái giá ở [bài 12](12-security.md). Chỉ đáng khi repo thật sự gây khổ cho cả team, và làm **một lần**, có hẹn trước. Trước khi nghĩ tới nó, thử mục 3.

---

## 📚 Clone ít hơn

### 3. Ba kỹ thuật

| | Lấy về | Thiếu | Hợp với |
|---|---|---|---|
| `--depth 1` (nông) | 1 commit | Lịch sử: `log`, `blame`, `bisect`, `describe` hỏng hoặc sai | CI, build một lần rồi bỏ |
| `--filter=blob:none` (một phần) | Mọi commit và cây, **nội dung file khi cần** | Cần mạng khi xem nội dung cũ | **Lập trình viên hằng ngày** |
| `--sparse` | Chỉ checkout vài thư mục | File ngoài vùng chọn | Monorepo |

Đo trên repo thử ở trên, có 5 commit và một file 4 MB bị sửa mỗi lần:

| Lệnh | `.git` | Số commit |
|---|---|---|
| `git clone` | 19,6 MB | 5 |
| `git clone --depth 1` | 4,0 MB | 1 |
| `git clone --filter=blob:none` | 4,0 MB | **5** |
| `git clone --filter=blob:none --sparse`, chỉ lấy `src` | **0,09 MB** | 5 |

Partial clone nhẹ ngang clone nông mà vẫn có đủ lịch sử. Đó là lựa chọn mặc định nên dùng cho repo lớn:

```bash
git clone --filter=blob:none --sparse git@github.com:bookstore/mono.git
cd mono
git sparse-checkout set services/order libs/pricing      # chỉ thấy hai thư mục này
git sparse-checkout add services/payment
git sparse-checkout disable                              # lấy lại tất cả
```

Bất tiện của partial clone: `git blame` hay `git log -p` trên file có lịch sử dài sẽ tải nội dung theo từng đợt, có thể chậm. `git backfill` (Git 2.49 trở lên) tải trước cả loạt.

Clone nông rồi mà cần lịch sử: `git fetch --unshallow`.

### 4. Để Git tự bảo trì

```bash
git maintenance start          # đăng ký repo này, chạy ngầm theo lịch của hệ điều hành
git config core.fsmonitor true # theo dõi thay đổi file, git status nhanh hơn. Windows và macOS
git config core.untrackedCache true
```

`maintenance` tải trước từ remote, gói đối tượng, và ghi commit-graph để `git log --graph` nhanh. Với repo rất lớn, `scalar clone <url>` (đi kèm Git) bật sẵn mọi thứ ở trên.

---

## 📚 File lớn

### 5. Git LFS

Git giữ một **file con trỏ** vài dòng; nội dung thật nằm ở kho riêng và chỉ tải bản đang cần.

```bash
git lfs install
git lfs track "*.psd" "*.mp4"          # ghi vào .gitattributes
git add .gitattributes
git add design/bia-sach.psd
git lfs ls-files
```

```
version https://git-lfs.github.com/spec/v1
oid sha256:4d7a2146…
size 94371840
```

| Cần biết | Chi tiết |
|---|---|
| Chỉ áp dụng cho commit **từ nay về sau** | File cũ trong lịch sử cần `git lfs migrate import`, và nó viết lại lịch sử |
| Người chưa cài LFS | Mở file ra thấy ba dòng chữ ở trên |
| Có hạn mức dung lượng và băng thông | CI clone nhiều lần tiêu rất nhanh |
| Không diff, không merge được | Dùng `git lfs lock` cho file thiết kế |

### 6. Có nên nằm trong Git không?

| Thứ | Để ở đâu |
|---|---|
| Code, cấu hình, migration, tài liệu text | Git |
| Icon, ảnh nhỏ của giao diện | Git |
| File thiết kế, âm thanh, model gắn chặt với code | Git LFS |
| Kết quả build: `.dll`, `.jar`, `.nupkg` | Registry ([CI/CD bài 7](../11-ci-cd/07-artifacts-versioning-release.md)) |
| Ảnh bìa sách do người dùng tải lên | Object storage |
| Bản sao database, dữ liệu test lớn | Object storage, tải bằng script có kiểm tra mã băm |
| Video demo | Kênh video. Đưa đường dẫn vào README |

GitHub cảnh báo file trên 50 MB và **từ chối** file trên 100 MB. Gặp lỗi đó sau khi đã commit thì xóa file ở commit mới không đủ, vì commit cũ vẫn chứa nó: phải `--amend` hoặc `rebase -i`.

---

## 📚 Dùng chung code giữa các repo

### 7. Bốn cách

| | Gói thư viện (NuGet, Maven) | Submodule | Subtree | Monorepo |
|---|---|---|---|---|
| Là gì | Bản build có phiên bản | Con trỏ tới **một commit** của repo khác | Chép code và lịch sử vào thư mục con | Một repo cho tất cả |
| Người dùng cần biết gì | Không gì mới | Phải nhớ thêm lệnh | Gần như không | Công cụ build |
| Nâng cấp | Đổi số phiên bản | Đổi commit | `subtree pull` | Có ngay |
| Sửa thư viện và ứng dụng cùng lúc | Khó | Được, hai commit ở hai repo | Được | **Dễ nhất** |
| Hợp với | **Phần lớn trường hợp** | Mã nguồn bên thứ ba cần đúng một commit | Chép vào một lần, ít cập nhật | Nhiều dịch vụ thay đổi cùng nhau |

Khuyến nghị: bắt đầu bằng **gói thư viện**. Nó có phiên bản, có changelog, và mỗi ứng dụng nâng cấp khi sẵn sàng. Nếu team liên tục phải sửa thư viện và ứng dụng cùng lúc, đó là dấu hiệu chúng nên ở chung một repo. Tổ chức CI cho monorepo: [CI/CD bài 14](../11-ci-cd/14-monorepo-performance.md).

### 8. Nếu buộc phải dùng submodule

Repo cha không chứa code của submodule. Nó chỉ ghi "thư mục này là commit `ea29732` của repo kia":

```
160000 commit ea297323e699d3d0fa6d5d3cc430b5472e0ab674	libs/x
```

```bash
git submodule add git@github.com:bookstore/protos.git libs/protos
git clone --recurse-submodules <url>             # thiếu cờ này: thư mục RỖNG
git submodule update --init --recursive          # đã lỡ clone thiếu
git submodule update --remote libs/protos        # lên commit mới nhất, rồi commit ở repo cha
```

Nên bật:

```bash
git config --global submodule.recurse true              # switch, pull kéo theo submodule
git config --global push.recurseSubmodules check        # chặn push khi submodule chưa push
git config --global status.submoduleSummary true
```

| Tai nạn hay gặp | Vì sao |
|---|---|
| Thư mục rỗng, build lỗi | Clone thiếu `--recurse-submodules`. Dấu `-` ở đầu `git submodule status` là chưa khởi tạo |
| Commit trong submodule bị "mất" | Submodule ở detached HEAD. Tạo nhánh trước khi sửa ([bài 4](04-git-internals.md)) |
| Đồng nghiệp không lấy được commit | Push repo cha mà quên push submodule |
| Submodule lùi về bản cũ | `git add .` sau khi quên `submodule update` |

---

## 💻 Thử tay

```bash
git init --bare -b main big.git; git -C big.git config uploadpack.allowFilter true
git clone big.git w; cd w
git config user.name An; git config user.email an@bookstore.vn
mkdir src docs
for i in 1 2 3 4 5; do
  head -c 4000000 /dev/urandom > docs/video.bin; echo $i > src/a
  git add .; git commit -qm "Bản $i"
done
git push; cd ..

U="file://$(pwd -W 2>/dev/null || pwd)/big.git"         # file:// để đi qua giao thức thật
git clone "$U" full
git clone --depth 1 "$U" nong
git clone --filter=blob:none "$U" motphan
git clone --filter=blob:none --sparse "$U" thua; git -C thua sparse-checkout set src
for r in full nong motphan thua; do
  echo "$r: $(du -sk $r/.git | cut -f1) KB, $(git -C $r rev-list --count HEAD) commit"
done

cd full; git config user.name An; git config user.email an@bookstore.vn
git rm -q docs/video.bin; git commit -qm "Xóa video cho nhẹ"; git gc -q
du -sk .git                                             # không nhẹ đi chút nào
```

---

## 🛒 Áp dụng vào bookstore

| Vấn đề | Quyết định |
|---|---|
| `.git` 3,8 GB | Trước mắt: tài liệu nhập môn ghi `git clone --filter=blob:none`. Clone còn dưới một phút |
| Video demo | Chuyển lên kênh nội bộ, để đường dẫn trong README |
| Không cho tái diễn | CI làm đỏ pull request có file trên 5 MB |
| Có viết lại lịch sử không? | **Không.** Partial clone đã giải quyết 95% nỗi khổ, không ai phải clone lại |
| `Bookstore.Common` bốn bản | Thành gói NuGet, và gói Maven cho dịch vụ Java |
| Định nghĩa protobuf | Một repo riêng, CI sinh gói cho cả hai ngôn ngữ |

Bước kiểm tra kích thước trong CI:

```bash
#!/bin/sh
# scripts/kiem-tra-kich-thuoc.sh
git -c core.quotePath=false diff --name-only --diff-filter=AM origin/main...HEAD | {
  loi=0
  while read -r f; do
    s=$(git cat-file -s "HEAD:$f")
    if [ "$s" -gt 5000000 ]; then echo "$f: $s byte, quá lớn"; loi=1; fi
  done
  exit $loi
}
```

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Commit file build, video, bản sao database | Repo nặng mãi mãi | Registry, object storage |
| Xóa file và tưởng repo nhẹ đi | Không đổi gì | Partial clone, hoặc viết lại lịch sử |
| Clone nông trên máy dev | `blame`, `bisect`, `describe` sai | `--filter=blob:none` |
| Bật LFS khi file đã trong lịch sử | Chỉ có tác dụng từ nay | `lfs migrate`, có hẹn với team |
| Submodule cho code nội bộ thay đổi hằng ngày | Mỗi thay đổi hai pull request | Gói, hoặc monorepo |
| Chép tay code dùng chung | Bốn bản khác nhau | Gói thư viện |

---

## 💼 Câu hỏi phỏng vấn

**1. Đã xóa file lớn mà repo vẫn nặng. Vì sao?**
<details><summary>Đáp án</summary>

Lịch sử vẫn chứa mọi phiên bản của file. Muốn giảm thật phải viết lại lịch sử bằng `git filter-repo` và mọi người clone lại. Thường dùng partial clone là đủ, vì nó không tải nội dung cũ.
</details>

**2. Clone nông khác partial clone thế nào?**
<details><summary>Đáp án</summary>

Clone nông cắt bớt **lịch sử commit**, nên `log`, `blame`, `bisect` thiếu dữ liệu. Partial clone với `blob:none` có đủ commit và cây, chỉ hoãn tải nội dung file tới khi cần. Nông hợp CI, một phần hợp lập trình viên.
</details>

**3. Khi nào dùng Git LFS?**
<details><summary>Đáp án</summary>

Khi file nhị phân lớn gắn chặt với phiên bản của code, như file thiết kế hay model. Không dùng cho kết quả build hay dữ liệu người dùng. Nó cần cài đặt trên mỗi máy, có hạn mức băng thông, và không tự chuyển file đã nằm trong lịch sử.
</details>

**4. Submodule là gì? Vì sao nhiều team tránh?**
<details><summary>Đáp án</summary>

Là con trỏ tới một commit cụ thể của repo khác. Dễ clone thiếu, hay ở detached HEAD, phải push hai repo đúng thứ tự, mỗi thay đổi cần hai pull request. Với code nội bộ, gói thư viện hoặc monorepo thường đơn giản hơn.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Tìm 10 file lớn nhất trong toàn bộ lịch sử một repo của bạn. Bao nhiêu cái vẫn còn dùng?
2. Chạy phần "Thử tay" và giải thích từng con số.

**Trung bình**
3. Clone một repo mã nguồn mở lớn (ví dụ `dotnet/runtime`) bằng partial clone. So thời gian và dung lượng với clone thường mà trang GitHub báo.
4. Tạo repo cha có submodule, diễn lại hai tai nạn trong bảng ở mục 8, rồi khắc phục.

**Nâng cao**
5. Chuyển một thư mục dùng chung thành gói NuGet hoặc Maven, **giữ lịch sử** của nó: `git filter-repo --subdirectory-filter` hoặc `git subtree split`.

---

## 🔗 Tài liệu tham khảo

- GitHub Blog: [Get up to speed with partial clone and shallow clone](https://github.blog/open-source/git/get-up-to-speed-with-partial-clone-and-shallow-clone/) · [Bring your monorepo down to size with sparse-checkout](https://github.blog/open-source/git/bring-your-monorepo-down-to-size-with-sparse-checkout/)
- [`git maintenance`](https://git-scm.com/docs/git-maintenance) · [`git sparse-checkout`](https://git-scm.com/docs/git-sparse-checkout) · [Scalar](https://git-scm.com/docs/scalar)
- [Git LFS](https://git-lfs.com/) · GitHub Docs: [About large files on GitHub](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github)
- Pro Git: [Submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules)
