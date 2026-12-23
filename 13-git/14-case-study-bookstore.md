# Bài 14: Case study – Một ngày tệ hại của bookstore 🏆

> Chuyên đề: Git · [← Bài trước](13-large-repos.md) · [Roadmap](ROADMAP.md)

> **Bối cảnh:** Thứ Năm, team bookstore có sáu người và năm sự cố Git trong một ngày. Không sự cố nào do Git hỏng, và không ai kém. Mỗi cái là một thói quen nhỏ gặp đúng lúc xui. Bài này đi qua từng sự cố bằng lệnh thật, trên một repo bạn dựng lại được trong vài giây, rồi rút ra bộ quy ước mà team đã dùng từ hôm sau.

## 🎯 Mục tiêu

- Ráp các bài trước thành phản xạ: gặp gì, kiểm tra gì, gõ gì.
- Tự tay cứu một repo có năm vấn đề cùng lúc.
- Viết quy ước Git cho team, ngắn đủ để người ta đọc.

---

## 🧰 Dựng hiện trường

Chạy trong một thư mục trống, bằng Git Bash:

```bash
cat > dung.sh <<'EOF'
set -e
git init -q --bare -b main srv.git
for n in an binh; do
  git clone -q srv.git $n 2>/dev/null
  git -C $n config user.name $n; git -C $n config user.email $n@bookstore.vn
  git -C $n config core.autocrlf false; git -C $n config merge.conflictStyle zdiff3
done
cd an; mkdir src
printf 'vat=8\nship=30000\n' > src/gia.conf; echo 1 > src/don.txt
git add .; git commit -qm "Khởi tạo"; git tag -a v2.3.0 -m 2.3.0; git push -q --follow-tags

git switch -qc feature/ma-giam-gia                       # nhánh sẽ sống quá lâu
printf 'vat=8\nship=30000\ngiam=10\n' > src/gia.conf; git commit -qam "Thêm mã giảm giá"
printf 'vat=8\nship=25000\ngiam=10\n' > src/gia.conf; git commit -qam "Giảm phí ship khi có mã"
git push -q -u origin feature/ma-giam-gia

git switch -q main                                       # main đi tiếp 30 commit
for i in $(seq 2 31); do
  echo $i > src/don.txt
  [ $i = 12 ] && sed -i 's/ship=30000/ship=35000/' src/gia.conf
  [ $i = 23 ] && sed -i 's/vat=8/vat=10/' src/gia.conf   # lỗi thuế lẻn vào ở đây
  git commit -qam "Việc $i"
done
git tag -a v2.4.0 -m 2.4.0; git push -q --follow-tags

cd ../binh; git fetch -q; git switch -q feature/ma-giam-gia   # Bình góp hai commit
echo test > src/test.txt; git add .; git commit -qm "Test mã giảm giá"
echo ui > src/ui.txt; git add .; git commit -qm "Giao diện nhập mã"; git push -q
EOF
bash dung.sh
```

---

## 🕗 8:30 – Nhánh sống sáu tuần

An muốn đưa `main` mới vào nhánh mã giảm giá.

```bash
cd an
git switch feature/ma-giam-gia
git rev-list --left-right --count main...HEAD      # 30  2: main đã đi 30 commit
git merge-tree --write-tree --name-only main HEAD || true     # xem trước: đụng ở đâu?
git branch truoc-khi-rebase                        # dây an toàn
git rebase main || true
cat src/gia.conf
```

```
<<<<<<< HEAD
vat=10
ship=35000
||||||| parent of … (Thêm mã giảm giá)
vat=8
ship=30000
=======
vat=8
ship=30000
giam=10
>>>>>>> … (Thêm mã giảm giá)
```

Nhờ có bản gốc, đọc được ngay: `main` đổi thuế và phí ship, An chỉ **thêm** dòng `giam=10`. Đáp án là cả hai. Nếu An bấm "Accept incoming", thuế và phí ship mới sẽ bị xóa mất.

```bash
printf 'vat=10\nship=35000\ngiam=10\n' > src/gia.conf
git add src/gia.conf
GIT_EDITOR=true git rebase --continue || true
```

Commit thứ hai xung đột tiếp: An hạ phí ship xuống 25.000, tính trên nền cũ 30.000. Giảm 5.000, hay cố định 25.000? Git không biết, và **An cũng không nên đoán**. An hỏi người phụ trách: giảm 5.000.

```bash
printf 'vat=10\nship=30000\ngiam=10\n' > src/gia.conf
git add src/gia.conf
GIT_EDITOR=true git rebase --continue
git range-diff main truoc-khi-rebase HEAD          # đủ hai commit, nội dung đúng ý?
```

File ở đây chỉ có ba dòng nên `range-diff` coi mỗi commit là "một cái cũ mất, một cái mới thêm". Điều cần xem là **mỗi tên vẫn có mặt ở phía sau**.

**Rút ra:** xung đột nhỏ, nhưng mất nửa buổi vì phải nhớ lại quyết định từ sáu tuần trước. ([Bài 5](05-branch-merge.md), [bài 6](06-conflicts.md))

---

## 🕙 10:15 – Force push nhầm

An đã rebase nên phải force push. An không biết Bình đã thêm hai commit.

```bash
git push --force
```

```
 + b1a5b72...2f51f30 feature/ma-giam-gia -> feature/ma-giam-gia (forced update)
```

Hai commit của Bình vừa biến mất khỏi remote. Mười phút sau Bình nhắn: "test của tôi đâu rồi?"

Dòng An vừa thấy đã ghi mã cũ. Và máy Bình vẫn còn nguyên. Bình tự cứu:

```bash
cd ../binh
git fetch                                                   # KHÔNG pull, KHÔNG reset
git log --oneline origin/feature/ma-giam-gia..HEAD          # 4 commit: 2 của An (bản cũ), 2 của mình
git rebase --onto origin/feature/ma-giam-gia HEAD~2         # chỉ dời 2 commit của mình
git push                                                    # không cần force
git log --oneline -5
```

**Rút ra:** `--force-with-lease` đã chặn được, vì An chưa hề fetch. ([Bài 7](07-remotes.md), [bài 9](09-undo-recovery.md))

---

## 🕦 11:40 – Mật khẩu trong commit

Bình thêm cấu hình để chạy thử, và push.

```bash
printf 'db=prod.bookstore.vn\npass=Sach@2026\n' > .env
git add . ; git commit -m "Cấu hình chạy thử"; git push
```

Một phút sau Bình nhận ra. Thứ tự đúng:

1. **11:42** Đổi mật khẩu database. Trước mọi lệnh Git.
2. **11:50** Xem log kết nối từ 11:41. Không có gì lạ.
3. **11:55** Báo kênh bảo mật.
4. Giờ mới tới Git. Đây là nhánh của hai người, commit nằm trên cùng, chưa vào `main`: bỏ đi rất rẻ.

```bash
git reset --soft HEAD~1
git restore --staged .env
echo ".env" >> .gitignore; git add .gitignore
git commit -m "Bỏ qua .env"
git push --force-with-lease --force-if-includes             # đã báo An
git log --oneline --all -S'Sach@2026'                       # không nhánh nào còn
```

Commit cũ vẫn mở được trên GitHub nếu biết mã. Không sao: mật khẩu đó **đã chết** từ 11:42. Nếu nó đã vào `main` từ lâu, team cũng chỉ đổi mật khẩu và để yên lịch sử. ([Bài 12](12-security.md))

---

## 🕑 14:00 – Hotfix khi đang dở việc

Production (v2.4.0) báo lỗi: thuế tính 10% thay vì 8%. An đang sửa dở, và `main` đã có thay đổi chưa sẵn sàng phát hành.

```bash
cd ../an
echo "đang dở" >> src/don.txt                               # việc dở của An
git fetch
git worktree add -b hotfix/thue ../an-hotfix v2.4.0         # từ TAG đang chạy, không phải từ main
```

Không stash, không commit vội. Việc dở nằm yên ở thư mục cũ.

---

## 🕝 14:20 – Tìm nguyên nhân

Trước khi sửa, team muốn biết thuế sai **từ đâu**. v2.3.0 đúng, v2.4.0 sai, giữa là 30 commit.

```bash
cd ../an-hotfix
git log --oneline v2.3.0..v2.4.0 | wc -l
git log --oneline -S'vat=8' v2.3.0..v2.4.0 -- src/gia.conf    # thử cách rẻ trước
```

Lần này `-S` ra ngay một commit. Khi lỗi không nằm ở một chuỗi tìm được, dùng bisect:

```bash
git bisect start v2.4.0 v2.3.0
git bisect run grep -q 'vat=8' src/gia.conf
git show --stat bisect/bad
git bisect reset
```

```
… is the first bad commit
    Việc 23
```

`Việc 23` không nói được vì sao thuế đổi. Phải mất hai mươi phút hỏi mới biết: người sửa tưởng mức mới áp dụng cho mọi mặt hàng. Một dòng trong message là đủ tránh cuộc hỏi thăm này. ([Bài 3](03-commits-staging.md), [bài 10](10-history-bisect.md))

Sửa, phát hành, và đưa bản sửa về `main`:

```bash
sed -i 's/vat=10/vat=8/' src/gia.conf
git commit -am "Trả thuế về 8% cho sách" \
  -m "Mức 10% không áp dụng cho sách. Sai từ 'Việc 23', có trong v2.4.0."
git tag -a v2.4.1 -m "Sửa thuế"
git push origin hotfix/thue v2.4.1

git switch -c dua-ve-main origin/main
git cherry-pick -x hotfix/thue                              # quên bước này: lỗi quay lại ở 2.5.0
git push -u origin dua-ve-main                              # rồi mở pull request
cd ../an; git worktree remove ../an-hotfix
git status --short                                          # việc dở vẫn nguyên
```

Nhánh mã giảm giá cũng đang mang `vat=10` từ lúc rebase sáng nay. Nó sẽ được sửa khi rebase lên `main` lần tới, và đây là lý do nên rebase sớm.

---

## 🕔 17:00 – Nhìn lại

| Sự cố | Mất | Nguyên nhân thật | Thay đổi |
|---|---|---|---|
| Rebase khổ sở | 3 giờ | Nhánh sống sáu tuần | Nhánh tối đa 3 ngày, feature flag |
| Mất commit của Bình | 40 phút | Thói quen gõ `--force` | Cấu hình chung, có lease |
| Lộ mật khẩu | 1 giờ | `.gitignore` thiếu `.env`, không có hook | Hook, push protection, secret ngoài repo |
| Thuế sai lọt production | 9 ngày | Thay đổi không có test, message không nói gì | Test cho quy tắc giá; message có "vì sao" |
| Suýt quên đưa hotfix về `main` | – | Không có danh sách kiểm tra | Mẫu pull request cho hotfix |

Không có dòng nào là "An bất cẩn". Thay **hệ thống**, vì con người thì ngày mai vẫn sẽ mệt.

---

## 📚 Quy ước của team

Một trang, để trong `CONTRIBUTING.md`:

```markdown
## Git ở bookstore

**Cài một lần:** chạy `./scripts/setup-git.sh` sau khi clone.

**Nhánh**
- Tách từ `origin/main` mới fetch. Tên: `feature/`, `fix/`, `hotfix/` + mã ticket.
- Tối đa 3 ngày. Dài hơn: chia nhỏ, giấu sau feature flag.
- Mỗi sáng: `git fetch && git rebase origin/main`.
- Một nhánh một chủ. Làm chung thì báo trước khi force push.

**Commit**
- Một ý một commit. Đổi tên và định dạng tách riêng.
- Message nói VÌ SAO, nhất là khi đổi giá, thuế, quyền.

**Pull request**
- Dưới 300 dòng. CI xanh trên kết quả merge. Squash.

**Không bao giờ**
- Force push `main`. Dời tag đã phát hành. Commit secret.

**Hotfix**
- Nhánh từ TAG đang chạy → sửa + test → tag mới → cherry-pick -x về main.

**Khi có tai nạn**
- Dừng. `git reflog`. Hỏi. Không gc, không clean, không xóa thư mục.
- Lộ secret: ĐỔI TRƯỚC, rồi báo #security.
```

Và file cài đặt, để quy ước là mặc định chứ không phải lời khuyên:

```bash
#!/bin/sh
# scripts/setup-git.sh: chỉ đổi cấu hình của repo này
git config core.hooksPath .githooks
git config pull.ff only
git config push.autoSetupRemote true
git config push.useForceIfIncludes true
git config merge.conflictStyle zdiff3
git config rerere.enabled true
git config rebase.autoStash true
git config blame.ignoreRevsFile .git-blame-ignore-revs
git config alias.pushf "push --force-with-lease"
echo "Xong. Email đang dùng: $(git config user.email)"
```

Phía GitHub: chặn force push và xóa `main`, bắt buộc pull request và CI, bật push protection, tự xóa nhánh sau khi merge.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Hotfix tách từ `main` | Kéo theo code chưa sẵn sàng | Tách từ tag đang chạy |
| Sửa hotfix xong không đưa về `main` | Lỗi quay lại ở bản sau | `cherry-pick -x`, có trong danh sách kiểm tra |
| Bisect trước khi thử `log -S` | Mất thời gian | Cách rẻ trước |
| Quy ước dài mười trang | Không ai đọc | Một trang, phần còn lại do máy ép |
| Họp rút kinh nghiệm để tìm người sai | Lần sau không ai báo | Tìm chỗ hệ thống để lọt |

---

## 💼 Câu hỏi phỏng vấn

**1. Production lỗi, `main` đã có tính năng chưa sẵn sàng. Hotfix thế nào?**
<details><summary>Đáp án</summary>

Tạo nhánh từ tag đang chạy ở production, sửa kèm test, gắn tag bản vá mới và phát hành, rồi đưa bản sửa về `main` bằng cherry-pick hoặc merge để không tái phát. Dùng worktree nếu đang dở việc khác.
</details>

**2. Team hay bị mất commit do force push. Bạn làm gì?**
<details><summary>Đáp án</summary>

Trước mắt cứu từ máy người bị mất hoặc reflog của nhánh theo dõi. Lâu dài: chặn force push nhánh chung bằng luật phía server, cấu hình `--force-with-lease` với `useForceIfIncludes`, mỗi nhánh một chủ.
</details>

**3. Làm sao giảm xung đột trong team?**
<details><summary>Đáp án</summary>

Nhánh ngắn, pull request nhỏ, rebase lên main hằng ngày, feature flag cho việc lớn, tách commit định dạng, quy tắc định dạng thống nhất bằng công cụ, và chia module để ít người sửa cùng một file.
</details>

**4. Khi nào chọn revert, khi nào chọn hotfix sửa tới?**
<details><summary>Đáp án</summary>

Revert khi thay đổi gây lỗi rõ, độc lập, và bản cũ chạy tốt: nhanh và ít rủi ro nhất. Sửa tới khi thay đổi đã kéo theo dữ liệu hoặc migration không quay lui được, khi các commit sau đã phụ thuộc vào nó, hoặc khi bản sửa rất nhỏ và chắc chắn.
</details>

**5. Kể về một sự cố Git bạn từng gặp.**
<details><summary>Đáp án</summary>

Người hỏi muốn nghe: bạn dừng lại và xem hiện trạng trước, biết dùng reflog, báo cho người bị ảnh hưởng, và sau đó thay đổi điều gì để nó không lặp lại. Câu "tôi clone lại cho nhanh" là câu trả lời yếu.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Chạy `dung.sh` rồi làm lại cả ngày mà không nhìn đáp án.
2. Làm lại phần 10:15 với `--force-with-lease`. An thấy gì, và nên làm gì tiếp?

**Trung bình**
3. Đổi kịch bản: mật khẩu đã vào `main` ba tháng trước, repo công khai. Viết kế hoạch từng bước, ghi rõ bước nào bạn quyết định **không** làm và vì sao.
4. Đổi kịch bản: máy Bình hỏng ổ đĩa ngay sau khi An force push. Còn cứu được hai commit không, từ đâu?

**Nâng cao**
5. Viết `CONTRIBUTING.md` và `setup-git.sh` cho team thật của bạn. Đưa cho một người mới, và ghi lại mọi chỗ họ phải hỏi.
6. Thêm một sự cố thứ sáu vào `dung.sh`, đưa cho đồng nghiệp giải.

---

## 🔗 Tài liệu tham khảo

- [Pro Git](https://git-scm.com/book/en/v2), Scott Chacon và Ben Straub, miễn phí
- [Learn Git Branching](https://learngitbranching.js.org/), tập trên hình vẽ
- [Git Flight Rules](https://github.com/k88hudson/git-flight-rules), tra theo tình huống
- [Trunk Based Development](https://trunkbaseddevelopment.com/)
- Liên quan trong repo: [CI/CD bài 2: pull request](../11-ci-cd/02-git-pull-request.md) · [CI/CD bài 16: case study](../11-ci-cd/16-case-study-bookstore.md)

---

🎉 **Hết chuyên đề Git.** Quay lại [ROADMAP](ROADMAP.md) để tra theo câu hỏi "tôi muốn…", và chạy lại `dung.sh` sau một tháng: nếu cả năm sự cố mất dưới 20 phút, bạn không còn phải sợ Git nữa.
