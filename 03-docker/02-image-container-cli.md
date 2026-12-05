# Bài 2: Image & Container CLI

> Giai đoạn 3: Docker · Cấp độ: 🟢 Cơ bản · [← Bài trước](01-container-docker-overview.md) · [Roadmap](ROADMAP.md) · [Bài sau →](03-dockerfile.md)

> **Bối cảnh:** trước khi tự viết Dockerfile cho **bookstore-api**, ta cần thành thạo bộ lệnh CLI để chạy, quan sát, gỡ lỗi và dọn dẹp container. Bài này dùng các image có sẵn trên Docker Hub: `nginx`, `postgres`, `redis`, `node` — chính là các "mảnh ghép" mà bookstore-api sẽ dùng.

## 🎯 Mục tiêu

- Dùng thành thạo `docker run` với các flag quan trọng: `-d`, `-p`, `-e`, `--name`, `--rm`, `-it`.
- Hiểu **vòng đời container**: created → running → paused → exited → removed.
- Quan sát và gỡ lỗi container: `ps`, `logs`, `exec`, `inspect`, `cp`, `stats`.
- Quản lý image: `pull`, `images`, `tag`, `rmi`; dọn dẹp bằng `system prune`.
- Cấu hình **restart policy** cho container chạy lâu dài.

## 🧰 Chuẩn bị

- Docker đã cài và chạy (Bài 1): `docker version` hiển thị cả Client và Server.
- Terminal. Ví dụ dùng cú pháp bash; trên PowerShell, ký tự nối dòng là backtick `` ` `` thay cho `\`.
- Kết nối Internet để pull image.

## 📚 Lý thuyết

> **Cú pháp lệnh:** từ Docker 1.13, CLI có dạng "management command": `docker container run`, `docker image ls`... Các lệnh ngắn cũ (`docker run`, `docker images`, `docker ps`) vẫn hợp lệ và phổ biến. Bài này dùng dạng ngắn, ghi dạng đầy đủ khi hữu ích.

| Dạng ngắn | Dạng đầy đủ |
|-----------|-------------|
| `docker run` | `docker container run` |
| `docker ps` | `docker container ls` |
| `docker images` | `docker image ls` |
| `docker rmi` | `docker image rm` |
| `docker rm` | `docker container rm` |

### `docker run` (các flag: `-d`, `-p`, `-e`, `--name`, `--rm`, `-it`)

`docker run` = `pull` (nếu chưa có) + `create` + `start` (+ `attach` nếu không có `-d`).

```bash
docker run [OPTIONS] IMAGE[:TAG|@DIGEST] [COMMAND] [ARG...]
```

| Flag | Ý nghĩa | Ví dụ |
|------|--------|-------|
| `-d`, `--detach` | Chạy nền, in ra container ID | `docker run -d nginx:1.27-alpine` |
| `-p host:container` | Publish port: ánh xạ port host → port container | `-p 8080:80` |
| `-e KEY=VALUE` | Đặt biến môi trường | `-e POSTGRES_PASSWORD=secret` |
| `--env-file FILE` | Đọc biến môi trường từ file | `--env-file .env` |
| `--name` | Đặt tên (nếu không, Docker tự sinh tên kiểu `eager_turing`) | `--name web` |
| `--rm` | Tự xoá container khi nó dừng | Dùng cho lệnh chạy một lần |
| `-i` | Giữ STDIN mở (interactive) | |
| `-t` | Cấp pseudo-TTY (terminal) | `-it` để có shell tương tác |
| `-v`, `--mount` | Gắn volume / bind mount | Bài 4 |
| `--network` | Chọn network | Bài 5 |
| `--restart` | Restart policy | Xem phần cuối |
| `-w` | Working directory | `-w /app` |
| `--entrypoint` | Ghi đè ENTRYPOINT của image | `--entrypoint sh` |

Ví dụ:

```bash
# 1) Web server chạy nền, truy cập http://localhost:8080
docker run -d --name web -p 8080:80 nginx:1.27-alpine

# 2) PostgreSQL cho bookstore-api
docker run -d --name bookstore-db \
  -e POSTGRES_DB=bookstore \
  -e POSTGRES_USER=bookstore \
  -e POSTGRES_PASSWORD=secret \
  -p 5432:5432 \
  postgres:16-alpine

# 3) Shell tương tác, tự xoá khi thoát
docker run --rm -it alpine:3.20 sh

# 4) Ghi đè COMMAND: chạy lệnh một lần
docker run --rm node:22-alpine node -e "console.log(process.version)"
# v22.x.x
```

Phần sau tên image là **COMMAND**, ghi đè `CMD` của image (Bài 3 sẽ giải thích CMD vs ENTRYPOINT).

> ⚠️ **Thứ tự quan trọng:** option của Docker phải đứng **trước** tên image. `docker run nginx -p 8080:80` sẽ truyền `-p 8080:80` làm tham số cho nginx → lỗi.

**Detached vs attached:** không có `-d`, terminal gắn vào output của container; `Ctrl+C` gửi SIGINT và thường dừng container. Có `-it` thì có thể thoát mà không dừng bằng tổ hợp **`Ctrl+P` rồi `Ctrl+Q`** (detach); gắn lại bằng `docker attach <name>`.

### Vòng đời container: create → start → stop → rm

```
             docker create            docker start
   (image) ───────────────▶ CREATED ───────────────▶ RUNNING ◀──────┐
                                                     │   ▲  │       │ docker unpause
                                          docker stop│   │  │docker │
                                          docker kill│   │  │pause  │
                               (process tự kết thúc) │   │  ▼       │
                                                     ▼   │ PAUSED ──┘
                                                   EXITED
                                                     │  docker start / restart
                                                     │  (quay lại RUNNING)
                                                     ▼
                                       docker rm ─▶ REMOVED
```

| Lệnh | Tác dụng |
|------|---------|
| `docker create` | Tạo container (chưa chạy) → trạng thái `Created` |
| `docker start` | Chạy container đã tạo/đã dừng |
| `docker stop` | Gửi **SIGTERM**, chờ (mặc định **10 giây**), quá hạn thì **SIGKILL**. Đổi thời gian chờ: `-t 30` |
| `docker kill` | Gửi **SIGKILL** ngay (hoặc signal khác với `-s`) |
| `docker restart` | stop + start |
| `docker pause` / `docker unpause` | Đóng băng/rã đông mọi process (dùng cgroup freezer) |
| `docker rm` | Xoá container đã dừng; `-f` để xoá cả container đang chạy (kill trước) |
| `docker wait` | Chờ container dừng, in exit code |

```bash
docker create --name demo alpine:3.20 sleep 60
docker ps -a --filter name=demo --format '{{.Names}}: {{.Status}}'   # demo: Created
docker start demo
docker ps --filter name=demo --format '{{.Names}}: {{.Status}}'      # demo: Up 2 seconds
docker stop demo        # ~10s vì "sleep" là PID 1, không xử lý SIGTERM
docker ps -a --filter name=demo --format '{{.Names}}: {{.Status}}'   # demo: Exited (137) ...
docker rm demo
```

**Exit code** hay gặp (sẽ đào sâu ở Bài 10):

| Exit code | Ý nghĩa |
|-----------|---------|
| 0 | Process kết thúc bình thường |
| 1 | Lỗi ứng dụng chung |
| 125 | Lỗi từ chính `docker run` (flag sai...) |
| 126 | Command không thực thi được (permission) |
| 127 | Command không tìm thấy |
| 137 | Bị SIGKILL (128+9) — `docker kill`, hết thời gian `stop`, hoặc **OOM** |
| 143 | Bị SIGTERM (128+15) và process thoát theo tín hiệu |

> Ví dụ trên exit `137` vì PID 1 trong container (`sleep`) mặc định **không có handler cho SIGTERM** (kernel bỏ qua tín hiệu mặc định gửi tới PID 1 của namespace) → Docker phải SIGKILL sau 10 giây. Thêm `--init` để có một init nhỏ (tini) làm PID 1 chuyển tiếp tín hiệu.

### `ps`, `logs`, `exec`, `inspect`, `cp`, `stats`

#### `docker ps` — liệt kê container

```bash
docker ps                 # container đang chạy
docker ps -a              # cả container đã dừng
docker ps -q              # chỉ ID (hữu ích để pipe)
docker ps --filter status=exited --filter name=bookstore
docker ps --format 'table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}'
```

Output mẫu:

```
NAMES          IMAGE                STATUS          PORTS
bookstore-db   postgres:16-alpine   Up 3 minutes    0.0.0.0:5432->5432/tcp
web            nginx:1.27-alpine    Up 5 minutes    0.0.0.0:8080->80/tcp
```

#### `docker logs` — xem log (stdout/stderr của PID 1)

```bash
docker logs bookstore-db
docker logs -f web                    # follow (như tail -f)
docker logs --tail 50 web             # 50 dòng cuối
docker logs --since 10m -t web        # 10 phút gần nhất, kèm timestamp
```

> Docker chỉ thu được log mà ứng dụng ghi ra **stdout/stderr**. App ghi log vào file trong container thì `docker logs` trống. Image nginx chính thức symlink `access.log`/`error.log` sang `/dev/stdout`/`/dev/stderr` chính vì lý do này.

#### `docker exec` — chạy lệnh trong container đang chạy

```bash
docker exec -it web sh                                   # mở shell (alpine không có bash)
docker exec web cat /etc/nginx/conf.d/default.conf
docker exec -it bookstore-db psql -U bookstore -d bookstore -c '\dt'
docker exec -u root -it some-container sh                # chạy với user khác
docker exec -e DEBUG=1 web env                           # thêm biến môi trường
```

`exec` chỉ dùng được khi container **đang chạy**. Thoát shell `exec` **không** dừng container (khác với `attach`).

#### `docker inspect` — thông tin chi tiết dạng JSON

```bash
docker inspect web                                        # JSON đầy đủ
docker inspect -f '{{.State.Status}} {{.State.ExitCode}}' web
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' web
docker inspect -f '{{json .Config.Env}}' bookstore-db
docker inspect -f '{{.HostConfig.RestartPolicy.Name}}' web
```

`inspect` dùng được cho container, image, volume, network. Cờ `-f/--format` dùng **Go template**.

#### `docker cp` — copy file giữa host và container

```bash
docker cp web:/etc/nginx/nginx.conf ./nginx.conf        # container → host
docker cp ./index.html web:/usr/share/nginx/html/       # host → container
```

Hoạt động cả với container đã dừng. Dùng để **gỡ lỗi**, không dùng để "deploy" (thay đổi mất khi xoá container).

#### `docker stats` — tài nguyên realtime

```bash
docker stats                  # realtime, Ctrl+C để thoát
docker stats --no-stream      # chụp một lần
```

```
CONTAINER ID   NAME           CPU %     MEM USAGE / LIMIT     MEM %     NET I/O         BLOCK I/O     PIDS
3f2a1b...      bookstore-db   0.02%     25.1MiB / 7.6GiB      0.32%     1.2kB / 0B      0B / 41MB     6
9c8d7e...      web            0.00%     3.9MiB / 7.6GiB       0.05%     2.1kB / 1.5kB   0B / 4kB      9
```

Các lệnh liên quan: `docker top <name>` (process trong container), `docker port <name>` (port mapping), `docker diff <name>` (file đã thay đổi so với image: `A` thêm, `C` đổi, `D` xoá).

### `pull`, `images`, `tag`, `rmi`, `system prune`

#### Tên image đầy đủ

```
[registry/][namespace/]repository[:tag][@digest]

nginx                       → docker.io/library/nginx:latest
postgres:16-alpine          → docker.io/library/postgres:16-alpine
ghcr.io/acme/bookstore-api:1.0.0
nginx@sha256:<digest>       → khoá chính xác một bản build, bất biến
```

- Không ghi registry → mặc định `docker.io`. Không ghi namespace với Docker Hub → `library/` (official images).
- Không ghi tag → `latest`. `latest` **chỉ là một tag bình thường**, không đảm bảo là bản mới nhất.

```bash
docker pull eclipse-temurin:21-jre-alpine
docker pull --platform linux/arm64 nginx:1.27-alpine     # chọn kiến trúc cụ thể
docker images                                             # = docker image ls
docker images --digests nginx
docker image ls --filter dangling=true                    # image "<none>:<none>"
```

Output mẫu `docker images`:

```
REPOSITORY        TAG              IMAGE ID       CREATED       SIZE
eclipse-temurin   21-jre-alpine    1a2b3c4d5e6f   10 days ago   ~200MB
postgres          16-alpine        2b3c4d5e6f7a   2 weeks ago   ~270MB
nginx             1.27-alpine      3c4d5e6f7a8b   2 weeks ago   ~50MB
```

> Kích thước thực tế thay đổi theo phiên bản; số trên chỉ để minh hoạ thứ bậc.

#### `docker tag` — thêm tên mới cho một image (không copy dữ liệu)

```bash
docker tag nginx:1.27-alpine myregistry.example.com/web/nginx:1.27
docker images | grep nginx        # hai dòng, cùng IMAGE ID
```

#### `docker rmi` — xoá image

```bash
docker rmi myregistry.example.com/web/nginx:1.27     # chỉ gỡ tag, image còn tag khác thì vẫn giữ
docker rmi nginx:1.27-alpine                          # lỗi nếu còn container (kể cả đã dừng) dùng image
docker rmi -f <image-id>
```

#### Dọn dẹp

```bash
docker system df                 # dung lượng dùng bởi images / containers / volumes / build cache
docker container prune           # xoá mọi container đã dừng
docker image prune               # xoá dangling images
docker image prune -a            # xoá mọi image không được container nào dùng
docker volume prune              # xoá volume không dùng (xem lưu ý bên dưới)
docker builder prune             # xoá build cache
docker system prune              # container dừng + network không dùng + dangling image + build cache
docker system prune -a --volumes # mạnh tay nhất: thêm mọi image không dùng và volume không dùng
```

> ⚠️ `--volumes` / `volume prune` có thể **xoá dữ liệu database**. Từ Docker Engine 23, `docker volume prune` mặc định chỉ xoá **anonymous volume**; muốn xoá cả named volume không dùng phải thêm `-a`. Luôn đọc kỹ dòng cảnh báo trước khi gõ `y`.

### Restart policy

Restart policy cho Docker daemon biết có tự khởi động lại container khi nó thoát (hoặc khi daemon/host khởi động lại) hay không.

| Policy | Hành vi |
|--------|---------|
| `no` (mặc định) | Không bao giờ tự restart |
| `on-failure[:max-retries]` | Restart khi exit code **khác 0**; tuỳ chọn giới hạn số lần thử |
| `always` | Luôn restart khi dừng; khi daemon khởi động lại cũng start lại container. Nếu bạn `docker stop` thủ công, container chỉ chạy lại khi daemon restart |
| `unless-stopped` | Như `always`, **trừ khi** bạn đã `docker stop` thủ công — khi đó daemon restart cũng không bật lại |

```bash
docker run -d --name web --restart unless-stopped -p 8080:80 nginx:1.27-alpine
docker update --restart on-failure:5 web          # đổi policy cho container đang có
docker inspect -f '{{.HostConfig.RestartPolicy.Name}} {{.RestartCount}}' web
```

Ghi chú:
- Docker dùng **back-off tăng dần** giữa các lần restart (bắt đầu 100ms, nhân đôi) để tránh vòng lặp crash dồn dập.
- Restart policy chỉ có hiệu lực sau khi container **khởi động thành công** — tức đã chạy được ít nhất 10 giây và Docker bắt đầu theo dõi nó. Điều này nhằm tránh container không thể start nổi rơi vào vòng lặp restart dồn dập. Trên thực tế bạn vẫn thường thấy trạng thái `Restarting (1) ... seconds ago` với container crash sớm — khoảng chờ giữa các lần tăng dần nhờ back-off (hãy tự kiểm chứng trong Bài tập Trung bình).
- `--restart` **không dùng chung** với `--rm`.
- Trên một server đơn lẻ, `unless-stopped` là lựa chọn phổ biến; trong Compose dùng khoá `restart:`; ở môi trường orchestration (Kubernetes) thì orchestrator đảm nhận việc này.

## 🧪 Thực hành (Lab)

**Mục tiêu lab:** dựng "hạ tầng" cho bookstore-api bằng CLI thuần (PostgreSQL + Redis), chạy một web tĩnh Nginx, quan sát, gỡ lỗi, rồi dọn dẹp sạch sẽ.

**Bước 1 — Chạy PostgreSQL và Redis**

```bash
docker run -d --name bookstore-db \
  -e POSTGRES_DB=bookstore -e POSTGRES_USER=bookstore -e POSTGRES_PASSWORD=secret \
  -p 5432:5432 --restart unless-stopped \
  postgres:16-alpine

docker run -d --name bookstore-cache -p 6379:6379 --restart unless-stopped redis:7-alpine
docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
```

Kết quả mong đợi: hai container ở trạng thái `Up`, port `0.0.0.0:5432->5432/tcp` và `0.0.0.0:6379->6379/tcp`.

**Bước 2 — Đọc log để biết DB đã sẵn sàng**

```bash
docker logs bookstore-db 2>&1 | grep "ready to accept connections"
```

Kết quả mong đợi: ít nhất một dòng `database system is ready to accept connections`.

**Bước 3 — `exec` vào DB và Redis**

```bash
docker exec -it bookstore-db psql -U bookstore -d bookstore -c "CREATE TABLE book(id serial primary key, title text);"
docker exec -it bookstore-db psql -U bookstore -d bookstore -c "INSERT INTO book(title) VALUES ('Clean Code');"
docker exec -it bookstore-db psql -U bookstore -d bookstore -c "SELECT * FROM book;"
docker exec -it bookstore-cache redis-cli SET greeting "xin chao"
docker exec -it bookstore-cache redis-cli GET greeting
```

Kết quả mong đợi: bảng có 1 dòng `Clean Code`; Redis trả `"xin chao"`.

> Nếu bạn có bookstore-api từ Giai đoạn 2, giờ có thể chạy nó trong IDE với `spring.datasource.url=jdbc:postgresql://localhost:5432/bookstore` và Redis `localhost:6379` — app trên host kết nối tới container qua port đã publish.

**Bước 4 — Web tĩnh Nginx, thay nội dung bằng `docker cp`**

```bash
docker run -d --name web -p 8080:80 nginx:1.27-alpine
echo '<h1>Bookstore - trang tinh</h1>' > index.html
docker cp index.html web:/usr/share/nginx/html/index.html
curl -s http://localhost:8080
docker diff web
```

Kết quả mong đợi: `curl` in `<h1>Bookstore - trang tinh</h1>`; `docker diff` có dòng `C /usr/share/nginx/html/index.html`.

**Bước 5 — Theo dõi log và tài nguyên**

```bash
curl -s -o /dev/null http://localhost:8080
docker logs --tail 3 web
docker stats --no-stream
```

Kết quả mong đợi: log nginx có dòng `"GET / HTTP/1.1" 200`; `stats` liệt kê 3 container với mức RAM (DB vài chục MiB, Redis và Nginx vài MiB).

**Bước 6 — `inspect` và restart policy**

```bash
docker inspect -f '{{.HostConfig.RestartPolicy.Name}}' bookstore-db     # unless-stopped
docker inspect -f '{{.HostConfig.RestartPolicy.Name}}' web              # no
docker exec bookstore-cache redis-cli SHUTDOWN NOSAVE || true
docker ps --filter name=bookstore-cache --format '{{.Names}}: {{.Status}}'
```

Kết quả mong đợi: sau vài giây, `bookstore-cache` lại `Up` (Docker tự restart vì policy `unless-stopped`), `docker inspect -f '{{.RestartCount}}' bookstore-cache` ≥ 1.

**Bước 7 — Vòng đời và dữ liệu "phù du"**

```bash
docker stop bookstore-db && docker start bookstore-db
docker exec bookstore-db psql -U bookstore -d bookstore -c "SELECT count(*) FROM book;"
```

Kết quả mong đợi: vẫn còn `1` — stop/start **không** mất dữ liệu (R/W layer còn nguyên; thực ra image postgres khai báo `VOLUME` nên dữ liệu nằm ở anonymous volume — Bài 4).

**Bước 8 — Tag image và dọn dẹp**

```bash
docker tag nginx:1.27-alpine bookstore-web:dev
docker images bookstore-web
docker rm -f web bookstore-db bookstore-cache
docker rmi bookstore-web:dev
docker system df
docker volume ls          # sẽ thấy anonymous volume (tên dạng hash) do postgres để lại
docker volume prune       # xoá anonymous volume không dùng
```

Kết quả mong đợi: `docker ps -a` không còn container của lab; `docker volume ls` sau prune không còn volume ẩn danh của postgres.

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Nguyên nhân | Cách xử lý |
|-----|-------------|-----------|
| `Bind for 0.0.0.0:8080 failed: port is already allocated` | Port host đã bị container/app khác dùng | Đổi port host `-p 8081:80` hoặc dừng container đang chiếm (`docker ps`) |
| `Conflict. The container name "/web" is already in use` | Container cũ cùng tên (kể cả đã dừng) | `docker rm -f web` hoặc dùng `--rm` |
| Container thoát ngay sau khi `run -d` | Process chính kết thúc (ví dụ thiếu biến bắt buộc) | `docker logs <name>`, `docker ps -a` xem exit code |
| `postgres` thoát: `Database is uninitialized and superuser password is not specified` | Thiếu `POSTGRES_PASSWORD` | Thêm `-e POSTGRES_PASSWORD=...` |
| `docker exec ... bash`: `executable file not found` | Image alpine/distroless không có bash | Dùng `sh`; distroless không có shell — dùng `docker debug` (Bài 10) |
| `the input device is not a TTY` | Dùng `-t` trong script/CI không có TTY | Bỏ `-t`, chỉ giữ `-i` nếu cần stdin |
| Option bị bỏ qua | Đặt option **sau** tên image | Đưa mọi option lên trước image |
| Ổ đĩa đầy | Image, container, build cache tích tụ | `docker system df`, `docker system prune` định kỳ |

**Best practices:**
- Luôn `--name` cho container chạy lâu dài; dùng `--rm` cho container chạy một lần.
- Ghi **tag cụ thể** (`postgres:16-alpine`), production nên ghim cả digest.
- Không đưa secret trực tiếp vào dòng lệnh trên máy dùng chung (lộ qua `history`, `docker inspect`) — dùng `--env-file` hoặc secrets (Bài 9).
- Publish port DB chỉ trên loopback khi dev: `-p 127.0.0.1:5432:5432`.
- Ứng dụng ghi log ra stdout/stderr để `docker logs` hoạt động.
- Ưu tiên `docker stop` (graceful) hơn `docker kill`; ứng dụng phải xử lý SIGTERM.

## 💼 Câu hỏi phỏng vấn

1. `docker run` thực hiện những bước nào?
<details><summary>Đáp án</summary>

Kiểm tra image local, nếu chưa có thì pull; tạo container (R/W layer, network, cấu hình) như `docker create`; start process chính; nếu không có `-d` thì attach stdout/stderr vào terminal.
</details>

2. `docker stop` khác `docker kill` thế nào?
<details><summary>Đáp án</summary>

`stop` gửi SIGTERM (hoặc STOPSIGNAL của image), chờ grace period (mặc định 10s, đổi bằng `-t`), hết hạn mới SIGKILL → cho app tắt gọn (đóng connection, hoàn tất request). `kill` gửi SIGKILL ngay (hoặc signal chỉ định bằng `-s`), process không có cơ hội dọn dẹp.
</details>

3. `docker exec` và `docker attach` khác nhau thế nào?
<details><summary>Đáp án</summary>

`exec` tạo **process mới** trong container đang chạy (ví dụ shell); thoát process đó không ảnh hưởng container. `attach` gắn terminal vào **stdin/stdout của process chính (PID 1)**; `Ctrl+C` có thể dừng container, muốn tách ra phải dùng `Ctrl+P Ctrl+Q` (khi chạy với `-it`).
</details>

4. Exit code 137 nghĩa là gì? Làm sao phân biệt bị OOM hay bị kill thủ công?
<details><summary>Đáp án</summary>

137 = 128 + 9 (SIGKILL). Có thể do `docker kill`, `docker stop` quá grace period, hoặc kernel OOM killer khi vượt memory limit. Kiểm tra `docker inspect -f '{{.State.OOMKilled}}' <name>`: `true` là OOM.
</details>

5. So sánh các restart policy. Khi nào dùng `unless-stopped`?
<details><summary>Đáp án</summary>

`no`: không restart. `on-failure[:N]`: chỉ restart khi exit code ≠ 0, có thể giới hạn N lần. `always`: luôn restart, kể cả sau khi daemon khởi động lại (kể cả khi đã stop thủ công thì sẽ chạy lại khi daemon restart). `unless-stopped`: như always nhưng tôn trọng việc stop thủ công. Dùng `unless-stopped` cho service chạy lâu trên một host đơn lẻ.
</details>

6. Tag `latest` có nghĩa là bản mới nhất không?
<details><summary>Đáp án</summary>

Không. `latest` chỉ là tag mặc định khi không ghi tag; nó trỏ tới bất cứ image nào được push với tag đó gần nhất, có thể không phải bản mới nhất, và thay đổi theo thời gian → build không tái lập được. Nên dùng tag cụ thể hoặc digest.
</details>

7. `docker system prune` xoá những gì? Có nguy hiểm không?
<details><summary>Đáp án</summary>

Mặc định xoá container đã dừng, network không dùng, dangling image và build cache. `-a` xoá thêm mọi image không có container dùng; `--volumes` xoá thêm volume không dùng (có thể mất dữ liệu DB). Cần cẩn thận trên server; luôn xem `docker system df` trước.
</details>

8. Tại sao `docker logs` của container không có gì dù app vẫn chạy?
<details><summary>Đáp án</summary>

Docker chỉ thu stdout/stderr của process chính. Nếu app ghi log vào file (ví dụ logback FileAppender) hoặc process con không kế thừa stdout, log không xuất hiện. Giải pháp: cấu hình app log ra console, hoặc symlink file log tới `/dev/stdout`.
</details>

9. Làm sao lấy IP hoặc biến môi trường của một container bằng một lệnh?
<details><summary>Đáp án</summary>

Dùng `docker inspect` với Go template: `docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' web` và `docker inspect -f '{{json .Config.Env}}' web`.
</details>

## 🏋️ Bài tập

**Cơ bản**
- Chạy `redis:7-alpine` với tên `cache`, publish port 6379 chỉ trên `127.0.0.1`. Dùng `docker exec` để `SET`/`GET` một key, xem log, rồi dừng và xoá container.
- Chạy `docker run --rm -it node:22-alpine` (không COMMAND) — bạn vào đâu? Gõ `.exit` thoát và giải thích vì sao container biến mất.

**Trung bình**
- Viết một lệnh liệt kê **tên** tất cả container đã dừng có exit code khác 0 (gợi ý: `docker ps -a --filter`, `--format`).
- Chạy `docker run -d --name crash --restart on-failure:3 alpine:3.20 sh -c "sleep 2; exit 1"`. Sau ~1 phút, kiểm tra `RestartCount` và trạng thái. Giải thích kết quả.
- So sánh thời gian `docker stop` cho `alpine sleep 300` khi có và không có `--init`.

**Nâng cao**
- Chạy `nginx:1.27-alpine` với `--memory=16m`, dùng `docker stats` để quan sát; sau đó thử `docker update --memory=8m --memory-swap=8m` lên container đang chạy và ghi lại kết quả.
- Viết script (bash hoặc PowerShell) "dọn dẹp an toàn": in `docker system df`, xoá container đã dừng hơn 24 giờ (`docker container prune --filter "until=24h"`), xoá image dangling, **không** xoá volume.

## 🔗 Tài liệu tham khảo

- [Docker CLI reference](https://docs.docker.com/reference/cli/docker/)
- [docker container run](https://docs.docker.com/reference/cli/docker/container/run/)
- [docker container ls](https://docs.docker.com/reference/cli/docker/container/ls/)
- [docker container logs](https://docs.docker.com/reference/cli/docker/container/logs/)
- [docker container exec](https://docs.docker.com/reference/cli/docker/container/exec/)
- [docker inspect](https://docs.docker.com/reference/cli/docker/inspect/)
- [docker system prune](https://docs.docker.com/reference/cli/docker/system/prune/)
- [Format command and log output](https://docs.docker.com/engine/cli/formatting/)
- [Docker Official Images trên Docker Hub](https://hub.docker.com/search?q=&type=image&image_filter=official)
