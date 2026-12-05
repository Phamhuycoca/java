# Bài 4: Volumes & Storage

> Giai đoạn 3: Docker · Cấp độ: 🟢 Cơ bản · [← Bài trước](03-dockerfile.md) · [Roadmap](ROADMAP.md) · [Bài sau →](05-networking.md)

> **Bối cảnh:** bookstore-api lưu sách trong PostgreSQL. Nếu PostgreSQL chạy trong container mà dữ liệu nằm trong R/W layer, chỉ một lệnh `docker rm` là mất sạch dữ liệu. Bài này học cách **lưu dữ liệu bền vững** (volume), **chia sẻ code với container khi dev** (bind mount), lưu **dữ liệu tạm trong RAM** (tmpfs), sao lưu/khôi phục, và xử lý lỗi quyền file kinh điển.

## 🎯 Mục tiêu

- Hiểu vì sao filesystem của container là **tạm thời (ephemeral)**.
- Phân biệt và dùng đúng **named volume**, **bind mount**, **tmpfs**; biết cú pháp `-v` và `--mount`.
- **Backup / restore** dữ liệu volume (mức file và mức logic với `pg_dump`).
- Hiểu và xử lý vấn đề **UID/GID** khi mount.

## 🧰 Chuẩn bị

- Docker đã cài (Bài 1), quen với `docker run`, `exec`, `logs` (Bài 2).
- Image: `postgres:16-alpine`, `nginx:1.27-alpine`, `node:22-alpine`, `alpine:3.20`.
- Thư mục `~/docker-lab/hello-node` từ Bài 3 (cho phần bind mount).
- Trên Windows: nên chạy lab trong terminal WSL2 (Ubuntu) hoặc Git Bash; các lệnh dùng `$PWD` theo cú pháp bash.

## 📚 Lý thuyết

### Container filesystem là tạm thời (ephemeral)

Nhắc lại Bài 1: container = các layer read-only của image + **một R/W layer** riêng. Mọi thứ app ghi ra (file upload, dữ liệu DB, log file) nằm trong R/W layer đó.

- `docker stop` / `docker start`: R/W layer **vẫn còn**.
- `docker rm`: R/W layer **bị xoá vĩnh viễn**.
- Nâng cấp image (`postgres:16.3` → `16.4`) = tạo container mới → dữ liệu cũ không đi theo.

Ngoài ra ghi nhiều vào R/W layer còn **chậm** (qua storage driver overlay2, copy-on-write) và làm container "phình" khó quản lý.

**Giải pháp:** tách dữ liệu ra khỏi vòng đời container bằng **mount**:

```
                 ┌───────────────────────── Host ─────────────────────────────────┐
                 │                                                                 │
                 │  /var/lib/docker/volumes/pgdata/_data   /home/dev/site    RAM   │
                 │          ▲ (Docker quản lý)               ▲ (bạn quản lý)   ▲     │
                 │          │                                │                 │     │
                 │   ┌──────┼────────── Container ───────────┼─────────────────┼──┐  │
                 │   │  named volume                  bind mount           tmpfs │  │
                 │   │  /var/lib/postgresql/data      /usr/share/nginx/html  /tmp │  │
                 │   │                                                            │  │
                 │   │  R/W layer (mất khi docker rm)                             │  │
                 │   └────────────────────────────────────────────────────────────┘  │
                 └─────────────────────────────────────────────────────────────────┘
```

### Named Volume vs Bind Mount vs tmpfs

#### Named volume — Docker quản lý

```bash
docker volume create bookstore-pgdata
docker volume ls
docker volume inspect bookstore-pgdata
```

```json
[
    {
        "CreatedAt": "2026-12-05T08:00:00Z",
        "Driver": "local",
        "Labels": null,
        "Mountpoint": "/var/lib/docker/volumes/bookstore-pgdata/_data",
        "Name": "bookstore-pgdata",
        "Options": null,
        "Scope": "local"
    }
]
```

```bash
docker run -d --name bookstore-db \
  -e POSTGRES_DB=bookstore -e POSTGRES_USER=bookstore -e POSTGRES_PASSWORD=secret \
  -v bookstore-pgdata:/var/lib/postgresql/data \
  postgres:16-alpine
```

- Nằm trong vùng của Docker (`/var/lib/docker/volumes/` trên Linux; trên Docker Desktop là bên trong VM, không duyệt trực tiếp từ Windows/macOS).
- Độc lập với container: xoá container, volume vẫn còn; gắn vào container mới là có lại dữ liệu.
- **Tự khởi tạo nội dung:** nếu volume **rỗng** được mount vào thư mục đã có file trong image, Docker **copy nội dung đó (kèm owner/permission) vào volume**. Bind mount không làm vậy.
- Hỗ trợ **volume driver** (NFS, cloud storage plugin...).
- Hiệu năng tốt, đặc biệt trên Docker Desktop (không đi qua lớp chia sẻ file host ↔ VM).
- Nếu `-v` dùng tên volume chưa tồn tại, Docker tự tạo.

**Anonymous volume:** `-v /var/lib/postgresql/data` (không có tên) hoặc do `VOLUME` trong Dockerfile → Docker đặt tên là chuỗi hash, khó quản lý. `docker run --rm` sẽ xoá anonymous volume của container đó.

> ⚠️ Đường dẫn dữ liệu phụ thuộc image. Với `postgres` **≤ 17** là `/var/lib/postgresql/data`. Image `postgres:18` trở đi đổi sang mount `/var/lib/postgresql` (dữ liệu nằm trong thư mục con theo phiên bản) — luôn đọc phần "PGDATA"/"Where to Store Data" trên trang Docker Hub của image trước khi mount.

#### Bind mount — bạn chỉ định đường dẫn host

```bash
docker run -d --name web -p 8080:80 \
  -v "$PWD/site":/usr/share/nginx/html:ro \
  nginx:1.27-alpine
```

- Mount **một file/thư mục bất kỳ trên host** vào container. Thay đổi hai chiều tức thì.
- Phụ thuộc cấu trúc thư mục của host → kém portable.
- Container có thể **ghi đè/xoá file host** (nên dùng `:ro` khi chỉ đọc).
- Nội dung có sẵn trong image tại điểm mount bị **che khuất** (không bị xoá, chỉ bị che).
- Use case: **dev** (mount source để hot reload), mount file cấu hình (`nginx.conf`), chia sẻ artifact build.

#### tmpfs — chỉ trong RAM

```bash
docker run -d --name hello --read-only \
  --tmpfs /tmp:rw,size=64m \
  hello-node:1.0.0
```

- Dữ liệu ở **bộ nhớ**, mất khi container dừng; không bao giờ ghi xuống disk của host.
- Use case: file tạm, cache nhỏ, dữ liệu nhạy cảm không muốn chạm disk; kết hợp `--read-only` (Bài 11).
- Chỉ có trên Linux container; không chia sẻ được giữa các container.

#### Bảng so sánh

| Tiêu chí | Named volume | Bind mount | tmpfs |
|---------|--------------|-----------|-------|
| Vị trí | Vùng Docker quản lý | Đường dẫn host bạn chọn | RAM |
| Quản lý bằng CLI | `docker volume ...` | Không (là file host) | Không |
| Tồn tại sau `docker rm` | ✅ | ✅ (là file host) | ❌ |
| Tự copy nội dung từ image khi rỗng | ✅ | ❌ (che nội dung image) | ❌ |
| Portable giữa các máy | ✅ | ❌ | ✅ |
| Hiệu năng trên Docker Desktop | Tốt | Chậm hơn (qua file sharing) | Rất tốt |
| Use case chính | Dữ liệu DB, upload, dữ liệu production | Source code khi dev, file config | File tạm, secret tạm |

#### `-v` vs `--mount`

```bash
# Hai cách viết tương đương:
-v bookstore-pgdata:/var/lib/postgresql/data
--mount type=volume,source=bookstore-pgdata,target=/var/lib/postgresql/data

-v "$PWD/site":/usr/share/nginx/html:ro
--mount type=bind,source="$PWD/site",target=/usr/share/nginx/html,readonly

--tmpfs /tmp:rw,size=64m
--mount type=tmpfs,target=/tmp,tmpfs-size=67108864
```

| | `-v` / `--volume` | `--mount` |
|---|-------------------|-----------|
| Cú pháp | Ngắn, `src:dst:opts` | Dài, `key=value`, rõ ràng |
| Bind mount với đường dẫn host chưa tồn tại | **Tự tạo thư mục rỗng** (dễ gây bug khó hiểu) | **Báo lỗi** |
| Phân biệt volume/bind | Dựa vào nguồn: có `/` hoặc `.` đầu (đường dẫn) → bind; tên → volume | `type=` tường minh |

Khuyến nghị: dùng `--mount` trong script/tài liệu (rõ ràng, an toàn); `-v` khi gõ tay cho nhanh.

Một số lệnh hữu ích:

```bash
docker volume ls --filter dangling=true          # volume không gắn container nào
docker volume rm bookstore-pgdata                # lỗi nếu đang có container dùng
docker run --rm -v bookstore-pgdata:/data alpine:3.20 ls -la /data   # "nhìn vào" volume
docker inspect -f '{{json .Mounts}}' bookstore-db                     # container mount những gì
```

### Backup / restore volume

Có hai cấp độ backup:

| Cách | Ưu điểm | Nhược điểm |
|------|---------|-----------|
| **Mức file** (tar toàn bộ volume) | Áp dụng cho mọi loại dữ liệu | Với DB phải **dừng DB** để file nhất quán; phụ thuộc phiên bản DB |
| **Mức logic** (`pg_dump`, `mysqldump`, `mongodump`) | Nhất quán khi DB đang chạy, restore sang phiên bản khác được | Chỉ dành cho DB đó |

#### Backup mức file bằng container tạm

Ý tưởng: chạy một container `alpine` mount **volume cần backup** + **thư mục host** chứa file backup, rồi `tar`.

```bash
docker stop bookstore-db      # đảm bảo dữ liệu nhất quán

docker run --rm \
  -v bookstore-pgdata:/data:ro \
  -v "$PWD":/backup \
  alpine:3.20 \
  tar czf /backup/pgdata-backup.tar.gz -C /data .

docker start bookstore-db
ls -lh pgdata-backup.tar.gz
```

#### Restore vào volume mới

```bash
docker volume create bookstore-pgdata-restored

docker run --rm \
  -v bookstore-pgdata-restored:/data \
  -v "$PWD":/backup:ro \
  alpine:3.20 \
  sh -c "tar xzf /backup/pgdata-backup.tar.gz -C /data"

docker run -d --name bookstore-db-restored \
  -e POSTGRES_PASSWORD=secret \
  -v bookstore-pgdata-restored:/var/lib/postgresql/data \
  postgres:16-alpine
```

`tar` giữ nguyên UID/GID số và permission → PostgreSQL trong container mới đọc được.

> Có thể dùng `--volumes-from bookstore-db` thay cho `-v` để mount **mọi volume** của container khác vào container backup.

#### Backup mức logic cho PostgreSQL (khuyến nghị cho DB)

```bash
# Backup (DB vẫn chạy)
docker exec bookstore-db pg_dump -U bookstore -d bookstore -Fc -f /tmp/bookstore.dump
docker cp bookstore-db:/tmp/bookstore.dump ./bookstore.dump

# Restore vào một DB mới tinh (container + volume mới)
docker run -d --name bookstore-db-new \
  -e POSTGRES_DB=bookstore -e POSTGRES_USER=bookstore -e POSTGRES_PASSWORD=secret \
  -v bookstore-pgdata-new:/var/lib/postgresql/data postgres:16-alpine
docker cp ./bookstore.dump bookstore-db-new:/tmp/bookstore.dump
docker exec bookstore-db-new pg_restore -U bookstore -d bookstore --no-owner /tmp/bookstore.dump
```

> Dùng `-f` + `docker cp` thay vì `docker exec ... pg_dump > file` để tránh lỗi encoding khi redirect trên **Windows PowerShell 5.1** (mặc định ghi UTF-16) và tránh `-t` làm hỏng dữ liệu nhị phân.

### Quyền file (UID/GID) khi mount

Linux kiểm tra quyền file bằng **UID/GID số**, không phải tên user. Container và host dùng chung kernel → **UID 1000 trong container = UID 1000 trên host** (trừ khi bật user namespace remapping/rootless).

Tình huống kinh điển: image chạy `USER node` (UID 1000) hoặc `USER app` (UID hệ thống, ví dụ 100), mount thư mục host thuộc root hoặc UID khác:

```bash
mkdir -p uploads && sudo chown root:root uploads
docker run --rm -u 1000:1000 -v "$PWD/uploads":/data alpine:3.20 touch /data/a.txt
# touch: /data/a.txt: Permission denied
```

Chiều ngược lại: container chạy root ghi file vào bind mount → trên host xuất hiện file **thuộc root**, user thường không xoá được.

**Cách xử lý:**

| Cách | Khi nào |
|------|---------|
| Chạy container với UID/GID của bạn: `--user "$(id -u):$(id -g)"` | Dev, công cụ build (npm, maven) ghi vào bind mount |
| `chown` thư mục host cho đúng UID của container: `sudo chown -R 1000:1000 uploads` | Server, thư mục dữ liệu cố định |
| Tạo sẵn thư mục với owner đúng **trong image**, rồi dùng **named volume** (volume rỗng sẽ copy owner từ image) | Production — cách sạch nhất |
| Entrypoint chạy root để `chown` rồi hạ quyền (`su-exec`/`gosu`) | Image chính thức như `postgres`, `redis` làm vậy |
| User namespace remap / Rootless Docker | Cô lập mạnh hơn (Bài 11) |

Ví dụ cách thứ ba trong Dockerfile của hello-node:

```dockerfile
RUN mkdir -p /app/uploads && chown node:node /app/uploads
USER node
VOLUME /app/uploads
```

```bash
docker run -d -v hello-uploads:/app/uploads hello-node:1.0.0
# volume "hello-uploads" rỗng → Docker copy thư mục /app/uploads (owner node:node) vào volume
```

Lưu ý theo nền tảng:
- **Docker Desktop (Windows/macOS):** bind mount từ `C:\...` hoặc `/Users/...` đi qua lớp chia sẻ file, quyền thường được "ánh xạ" để không gặp lỗi UID như Linux, nhưng chậm hơn. Trong WSL2, đặt code trong filesystem Linux (`/home/...`) thì nhanh và hành vi UID giống Linux.
- **SELinux (Fedora/RHEL):** bind mount có thể bị chặn dù permission đúng → thêm hậu tố `:z` (chia sẻ) hoặc `:Z` (riêng một container) để Docker gán nhãn SELinux.

## 🧪 Thực hành (Lab)

**Mục tiêu lab:** chứng minh dữ liệu mất khi không có volume, lưu dữ liệu bookstore bền vững, dev hello-node với bind mount + hot reload, backup/restore, và gặp — rồi sửa — lỗi UID.

**Bước 1 — Dữ liệu mất khi không có volume**

```bash
docker run -d --name tmpdb -e POSTGRES_PASSWORD=secret postgres:16-alpine
sleep 5
docker exec tmpdb psql -U postgres -c "CREATE TABLE t(x int); INSERT INTO t VALUES (1);"
docker rm -f -v tmpdb          # -v: xoá cả anonymous volume của image postgres
docker run -d --name tmpdb -e POSTGRES_PASSWORD=secret postgres:16-alpine
sleep 5
docker exec tmpdb psql -U postgres -c "SELECT * FROM t;"
```

Kết quả mong đợi: `ERROR:  relation "t" does not exist`. Dọn: `docker rm -f -v tmpdb`.

**Bước 2 — Named volume cho bookstore**

```bash
docker volume create bookstore-pgdata
docker run -d --name bookstore-db \
  -e POSTGRES_DB=bookstore -e POSTGRES_USER=bookstore -e POSTGRES_PASSWORD=secret \
  --mount type=volume,source=bookstore-pgdata,target=/var/lib/postgresql/data \
  postgres:16-alpine
sleep 5
docker exec bookstore-db psql -U bookstore -d bookstore \
  -c "CREATE TABLE book(id serial primary key, title text); INSERT INTO book(title) VALUES ('Effective Java'),('Clean Architecture');"
docker rm -f bookstore-db
docker run -d --name bookstore-db -e POSTGRES_PASSWORD=ignored \
  --mount type=volume,source=bookstore-pgdata,target=/var/lib/postgresql/data \
  postgres:16-alpine
sleep 3
docker exec bookstore-db psql -U bookstore -d bookstore -c "SELECT * FROM book;"
```

Kết quả mong đợi: hai dòng `Effective Java`, `Clean Architecture` vẫn còn. (Lần chạy thứ hai, các biến `POSTGRES_*` bị bỏ qua vì DB đã được khởi tạo trong volume.)

**Bước 3 — Bind mount: trang tĩnh Nginx sửa trực tiếp**

```bash
mkdir -p ~/docker-lab/site && cd ~/docker-lab/site
echo '<h1>Bookstore v1</h1>' > index.html
docker run -d --name web -p 8080:80 -v "$PWD":/usr/share/nginx/html:ro nginx:1.27-alpine
curl -s http://localhost:8080
echo '<h1>Bookstore v2</h1>' > index.html
curl -s http://localhost:8080
docker exec web sh -c 'echo hack > /usr/share/nginx/html/index.html'
```

Kết quả mong đợi: lần curl đầu `v1`, lần hai `v2` (không cần restart); lệnh cuối báo `Read-only file system`.

**Bước 4 — Bind mount cho dev: hot reload hello-node**

```bash
cd ~/docker-lab/hello-node
docker run -d --name hello-dev -p 3000:3000 \
  -v "$PWD":/app -v /app/node_modules -w /app \
  node:22-alpine sh -c "npm install && node --watch server.js"
docker logs -f hello-dev          # đợi "hello-node listening on 3000", Ctrl+C để thoát xem log
curl -s http://localhost:3000
```

Sửa chuỗi `message` trong `server.js`, lưu, rồi `curl` lại. Kết quả mong đợi: log có dòng restart của `--watch`, response mới xuất hiện mà không rebuild image.

> `-v /app/node_modules` tạo **anonymous volume** che thư mục `node_modules` của host (nếu có) → container dùng `node_modules` cài cho Linux, không lẫn với bản Windows/macOS. Trên Docker Desktop với code ở `C:\`, `--watch` có thể không nhận sự kiện thay đổi file; đặt code trong WSL2 để ổn định.

**Bước 5 — Backup & restore volume**

```bash
cd ~/docker-lab
docker stop bookstore-db
docker run --rm -v bookstore-pgdata:/data:ro -v "$PWD":/backup alpine:3.20 \
  tar czf /backup/pgdata-backup.tar.gz -C /data .
docker start bookstore-db
ls -lh pgdata-backup.tar.gz

docker volume create bookstore-pgdata-restored
docker run --rm -v bookstore-pgdata-restored:/data -v "$PWD":/backup:ro alpine:3.20 \
  tar xzf /backup/pgdata-backup.tar.gz -C /data
docker run -d --name db-restored -e POSTGRES_PASSWORD=x \
  -v bookstore-pgdata-restored:/var/lib/postgresql/data postgres:16-alpine
sleep 3
docker exec db-restored psql -U bookstore -d bookstore -c "SELECT count(*) FROM book;"
```

Kết quả mong đợi: file backup vài MB; `count` = `2` trên DB khôi phục.

**Bước 6 — Backup logic với pg_dump**

```bash
docker exec bookstore-db pg_dump -U bookstore -d bookstore -Fc -f /tmp/bookstore.dump
docker cp bookstore-db:/tmp/bookstore.dump ./bookstore.dump
ls -lh bookstore.dump
```

**Bước 7 — Gặp và sửa lỗi UID (Linux/WSL2)**

```bash
mkdir -p ~/docker-lab/uploads
sudo chown root:root ~/docker-lab/uploads
docker run --rm --user 1000:1000 -v ~/docker-lab/uploads:/data alpine:3.20 touch /data/a.txt
# Permission denied
sudo chown "$(id -u):$(id -g)" ~/docker-lab/uploads
docker run --rm --user "$(id -u):$(id -g)" -v ~/docker-lab/uploads:/data alpine:3.20 touch /data/a.txt
ls -ln ~/docker-lab/uploads
```

Kết quả mong đợi: lần đầu `Permission denied`; sau khi chown, `a.txt` được tạo và thuộc UID/GID của bạn.

**Dọn dẹp**

```bash
docker rm -f bookstore-db db-restored web hello-dev
docker volume rm bookstore-pgdata bookstore-pgdata-restored
docker volume prune -f
```

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Nguyên nhân | Cách xử lý |
|-----|-------------|-----------|
| Mất dữ liệu DB sau `docker rm` / nâng cấp | Không mount volume | Luôn mount named volume vào thư mục data của DB |
| Bind mount thư mục rỗng, app báo thiếu file | Gõ sai đường dẫn host, `-v` tự tạo thư mục rỗng | Dùng `--mount` (báo lỗi nếu không tồn tại), kiểm tra `$PWD` |
| Mount làm "biến mất" file có sẵn trong image | Bind mount che nội dung image | Mount vào thư mục khác hoặc chỉ mount từng file |
| `Permission denied` trên volume | UID của process ≠ owner thư mục | `--user`, `chown`, tạo thư mục trong image + named volume |
| Trên host xuất hiện file thuộc `root` | Container chạy root ghi vào bind mount | Chạy với `--user $(id -u):$(id -g)` |
| Biến `POSTGRES_PASSWORD` mới không có tác dụng | DB đã khởi tạo trong volume từ trước | Đổi mật khẩu bằng SQL, hoặc xoá volume (mất dữ liệu!) |
| Bind mount rất chậm trên Windows/macOS | Đi qua file sharing host ↔ VM | Code trong WSL2, dùng named volume cho `node_modules`/`.m2`, hoặc Compose `watch` (Bài 7) |
| `docker volume rm`: `volume is in use` | Còn container (kể cả đã dừng) dùng | Xoá container trước |
| Ổ đĩa đầy vì anonymous volume | `VOLUME` trong image, không dùng `--rm`/`-v` khi xoá | `docker volume ls -f dangling=true`, `docker volume prune` |

**Best practices:**
- Dữ liệu cần giữ → **named volume** (production), không ghi vào R/W layer.
- Bind mount chủ yếu cho **dev** và file cấu hình; mount `:ro` khi chỉ đọc.
- Đặt tên volume có ý nghĩa (`bookstore-pgdata`), gắn label (`--label project=bookstore`).
- Backup định kỳ **và thử restore**; với DB ưu tiên backup logic (`pg_dump`) hoặc công cụ backup của DB.
- Không `docker system prune --volumes` trên server có dữ liệu thật.
- Production nghiêm túc: dùng dịch vụ DB managed (RDS, Cloud SQL) hoặc storage có replication; volume local chỉ nằm trên **một** host.

## 💼 Câu hỏi phỏng vấn

1. Tại sao nói filesystem của container là ephemeral?
<details><summary>Đáp án</summary>

Mọi thay đổi nằm trong R/W layer của container; layer này bị xoá cùng container (`docker rm`) và không đi theo khi tạo container mới từ image mới. Muốn dữ liệu tồn tại độc lập vòng đời container phải dùng volume hoặc bind mount (hoặc lưu ra dịch vụ bên ngoài).
</details>

2. So sánh named volume, bind mount và tmpfs.
<details><summary>Đáp án</summary>

Named volume: Docker quản lý vị trí, portable, tự copy nội dung image khi rỗng, hiệu năng tốt, dùng cho dữ liệu production. Bind mount: map đường dẫn host cụ thể, thay đổi hai chiều tức thì, phụ thuộc host, dùng cho dev/config. tmpfs: nằm trong RAM, mất khi dừng, không ghi disk, dùng cho file tạm/nhạy cảm.
</details>

3. `-v` và `--mount` khác nhau thế nào?
<details><summary>Đáp án</summary>

Chức năng tương đương, `--mount` dùng cú pháp `key=value` tường minh (`type`, `source`, `target`, `readonly`). Khác biệt quan trọng: với bind mount, `-v` tự tạo thư mục host nếu chưa có, còn `--mount` báo lỗi. `--mount` được khuyến nghị vì rõ ràng hơn.
</details>

4. Khi mount một named volume rỗng vào thư mục đã có dữ liệu trong image thì sao? Bind mount thì sao?
<details><summary>Đáp án</summary>

Named volume rỗng: Docker copy dữ liệu (kèm owner, permission) từ image vào volume rồi mount. Volume đã có dữ liệu thì không copy. Bind mount: thư mục host che hoàn toàn nội dung image tại điểm mount, không copy gì.
</details>

5. Làm sao backup dữ liệu của một volume?
<details><summary>Đáp án</summary>

Mức file: dừng ứng dụng (đặc biệt với DB), chạy container tạm mount volume và thư mục host rồi `tar czf`; restore bằng `tar xzf` vào volume mới. Mức logic với DB: `pg_dump`/`mysqldump` khi DB đang chạy, nhất quán hơn và độc lập phiên bản. Quan trọng là phải thử restore định kỳ.
</details>

6. Container chạy user `app` không ghi được vào bind mount, vì sao và xử lý thế nào?
<details><summary>Đáp án</summary>

Linux kiểm tra quyền theo UID/GID số; UID của user trong container không có quyền ghi vào thư mục host (thuộc UID khác). Xử lý: chown thư mục host theo UID container, chạy container với `--user $(id -u):$(id -g)`, hoặc dùng named volume với thư mục được tạo sẵn đúng owner trong image; dùng user namespace remap nếu cần cô lập.
</details>

7. Image có lệnh `VOLUME` thì điều gì xảy ra khi chạy container mà không mount gì?
<details><summary>Đáp án</summary>

Docker tự tạo anonymous volume (tên hash) cho đường dẫn đó. Dữ liệu tồn tại sau khi container bị xoá (trừ khi dùng `docker rm -v` hoặc `--rm`), nhưng khó tìm lại và dễ tích tụ chiếm disk.
</details>

8. Có nên chạy database production trong container với volume local không?
<details><summary>Đáp án</summary>

Có thể cho hệ thống nhỏ nếu có quy trình backup/restore, monitoring, nâng cấp cẩn thận. Nhưng volume local gắn với một host (không HA); hệ thống quan trọng thường dùng DB managed (RDS, Cloud SQL) hoặc operator trên Kubernetes với storage có replication.
</details>

## 🏋️ Bài tập

**Cơ bản**
- Chạy `redis:7-alpine` với named volume `redis-data` mount vào `/data` và lệnh `redis-server --appendonly yes`. Ghi vài key, xoá container, tạo lại và kiểm tra key còn.
- Mount file cấu hình riêng `default.conf` (bind mount một **file**) vào `/etc/nginx/conf.d/default.conf` của Nginx, cấu hình trả về header tuỳ chỉnh.

**Trung bình**
- Viết script `backup-volume.sh <volume> <thư-mục-đích>` tạo file `<volume>-<yyyymmdd-HHMM>.tar.gz`, và `restore-volume.sh <file> <volume-mới>`.
- Dùng `pg_dump`/`pg_restore` di chuyển dữ liệu bookstore từ `postgres:15-alpine` sang `postgres:16-alpine` (mỗi bản một volume riêng).

**Nâng cao**
- Chạy hello-node với `--read-only` và `--tmpfs /tmp`; tìm ra thư mục nào app/npm cần ghi và xử lý để app chạy ổn.
- Trên Linux, bật `userns-remap` trong `/etc/docker/daemon.json` (máy lab, không phải máy thật), chạy container root ghi file vào bind mount, quan sát UID của file trên host. Ghi lại quan sát và tắt lại cấu hình.
- Tạo volume dùng driver `local` với NFS (`--opt type=nfs ...`) nếu bạn có NFS server lab; mount vào hai container khác nhau và kiểm tra chia sẻ dữ liệu.

## 🔗 Tài liệu tham khảo

- [Storage overview](https://docs.docker.com/engine/storage/)
- [Volumes](https://docs.docker.com/engine/storage/volumes/)
- [Bind mounts](https://docs.docker.com/engine/storage/bind-mounts/)
- [tmpfs mounts](https://docs.docker.com/engine/storage/tmpfs/)
- [docker volume CLI](https://docs.docker.com/reference/cli/docker/volume/)
- [PostgreSQL Docker Official Image](https://hub.docker.com/_/postgres)
- [Isolate containers with a user namespace](https://docs.docker.com/engine/security/userns-remap/)
