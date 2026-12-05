# Bài 5: Networking ⭐

> Giai đoạn 3: Docker · Cấp độ: 🟡 Trung cấp · [← Bài trước](04-volumes-storage.md) · [Roadmap](ROADMAP.md) · [Bài sau →](06-image-optimization.md)

> **Bối cảnh:** bookstore-api cần nói chuyện với PostgreSQL và Redis; trang web tĩnh (Nginx) cần reverse proxy tới API; hello-node cần được Nginx gọi tới. Khi tất cả đều là container, chúng tìm thấy nhau bằng cách nào? Vì sao `localhost` trong container không phải máy của bạn? Bài này trả lời những câu hỏi đó — nền tảng để hiểu Docker Compose (Bài 7) và Kubernetes Service (Bài 14).

## 🎯 Mục tiêu

- Biết các **network driver**: `bridge`, `host`, `none`, `overlay`, `macvlan` và khi nào dùng.
- Hiểu vì sao nên dùng **user-defined bridge** thay vì **default bridge**.
- Dùng **DNS nội bộ** của Docker để các container gọi nhau bằng tên (service discovery).
- Nắm chắc **port mapping** (`-p`, `-P`) và vai trò thật của `EXPOSE`.
- Có quy trình **debug mạng** giữa các container.

## 🧰 Chuẩn bị

- Hoàn thành Bài 2–4; có image `hello-node:1.0.0` từ Bài 3 (hoặc build lại).
- Image: `nginx:1.27-alpine`, `postgres:16-alpine`, `redis:7-alpine`, `alpine:3.20`, `nicolaka/netshoot` (image công cụ debug mạng phổ biến, cộng đồng duy trì).
- `curl` trên máy host.

## 📚 Lý thuyết

### Network drivers: bridge, host, none, overlay, macvlan

Mỗi container có **network namespace** riêng (Bài 1): interface, IP, bảng routing, port riêng. **Network driver** quyết định namespace đó được nối với thế giới bên ngoài như thế nào.

```bash
docker network ls
```

```
NETWORK ID     NAME      DRIVER    SCOPE
1a2b3c4d5e6f   bridge    bridge    local
2b3c4d5e6f7a   host      host      local
3c4d5e6f7a8b   none      null      local
```

Ba network trên được tạo sẵn khi cài Docker.

| Driver | Cách hoạt động | Use case | Lưu ý |
|--------|----------------|----------|-------|
| `bridge` (mặc định) | Switch ảo trên host (Linux bridge, ví dụ `docker0`); mỗi container có cặp `veth`, IP riêng (`172.17.x.x`); ra ngoài qua NAT | Hầu hết ứng dụng trên **một host** | Truy cập từ ngoài cần `-p` |
| `host` | Container **dùng chung network namespace của host**: không có IP riêng, không cần NAT | Hiệu năng mạng tối đa, app cần nhiều port động | Không cô lập port; `-p` bị bỏ qua. Vốn chỉ trên Linux; Docker Desktop bản mới có tuỳ chọn bật (xem ghi chú) |
| `none` | Chỉ có `lo` (loopback) | Job xử lý dữ liệu không cần mạng, tăng cô lập | |
| `overlay` | Mạng ảo trải **nhiều host** (VXLAN) | Docker Swarm (Bài 14), container ở các máy khác nhau | Cần Swarm mode |
| `macvlan` / `ipvlan` | Container có **MAC/IP thật trên mạng LAN** như một máy vật lý | Ứng dụng legacy cần IP trong LAN, giám sát mạng | Cần quyền trên switch/LAN; host thường không gọi trực tiếp được container macvlan |

```
                         Host (Linux)
 ┌──────────────────────────────────────────────────────────────────────┐
 │  eth0 (192.168.1.10) ◀── NAT / iptables ──┐                           │
 │                                           │                           │
 │  docker0 / br-xxxx (172.18.0.1)  ◀────────┘  ← Linux bridge           │
 │      │ veth            │ veth                                         │
 │  ┌───┴──────────┐  ┌───┴──────────┐   ┌─────────────────────────┐    │
 │  │ web          │  │ db           │   │ app --network host      │    │
 │  │ 172.18.0.2   │  │ 172.18.0.3   │   │ dùng thẳng eth0 của host │    │
 │  └──────────────┘  └──────────────┘   └─────────────────────────┘    │
 └──────────────────────────────────────────────────────────────────────┘
```

```bash
docker run --rm --network none alpine:3.20 ip addr       # chỉ có lo
docker run --rm --network host alpine:3.20 ip addr       # thấy toàn bộ interface của host (trên Linux)
```

> **Host networking trên Docker Desktop:** trước đây `--network host` chỉ có ý nghĩa trên Docker Engine Linux. Docker Desktop từ khoảng bản 4.34 có tuỳ chọn bật host networking trong Settings (Resources → Network); khi bật, "host" là **VM** của Docker Desktop kết hợp với cơ chế chuyển tiếp port, không hoàn toàn giống Linux native. Kiểm tra tài liệu Docker Desktop của phiên bản bạn dùng.

### Default bridge vs user-defined bridge

Container chạy không có `--network` sẽ vào network **`bridge` mặc định**. Docker khuyến nghị **không** dùng nó cho ứng dụng thật — hãy tạo **user-defined bridge**:

```bash
docker network create bookstore-net
docker network inspect bookstore-net -f '{{range .IPAM.Config}}{{.Subnet}} gw {{.Gateway}}{{end}}'
# 172.18.0.0/16 gw 172.18.0.1   (subnet có thể khác trên máy bạn)
```

| Tính năng | Default `bridge` | User-defined bridge |
|-----------|------------------|---------------------|
| Gọi nhau bằng **tên container** (DNS) | ❌ chỉ bằng IP (hoặc `--link` — **legacy**, không dùng nữa) | ✅ DNS tự động |
| Cô lập | Mọi container "không chỉ định network" đều chung một mạng | Chỉ container được gắn vào mới thấy nhau |
| Gắn/gỡ khi container đang chạy | ❌ | ✅ `docker network connect/disconnect` |
| Cấu hình riêng (subnet, MTU, IPAM) | Phải sửa daemon, ảnh hưởng tất cả | Theo từng network |
| Biến môi trường chia sẻ qua `--link` | Có (cơ chế cũ) | Không cần |

Một container có thể ở **nhiều network** cùng lúc — dùng để phân tầng:

```
 frontend-net:  [nginx] ──── [bookstore-api]
 backend-net:               [bookstore-api] ──── [postgres] [redis]
 → nginx KHÔNG truy cập được postgres; chỉ API ở cả hai mạng.
```

```bash
docker network create frontend-net
docker network create backend-net
docker run -d --name bookstore-db --network backend-net -e POSTGRES_PASSWORD=secret postgres:16-alpine
docker run -d --name api --network backend-net hello-node:1.0.0
docker network connect frontend-net api              # api giờ ở cả hai mạng
docker run -d --name proxy --network frontend-net -p 8080:80 nginx:1.27-alpine
```

`--internal` khi tạo network → container trong mạng đó **không ra được Internet** (hữu ích cho tầng DB):

```bash
docker network create --internal backend-net
```

### DNS nội bộ & service discovery

Trên user-defined network, Docker chạy **embedded DNS server** tại địa chỉ `127.0.0.11` bên trong mỗi container:

```bash
docker run --rm --network bookstore-net alpine:3.20 cat /etc/resolv.conf
# nameserver 127.0.0.11
# options ndots:0
```

Những tên được phân giải:
- **Tên container** (`--name bookstore-db`).
- **Network alias** (`--network-alias db`) — nhiều container có thể chung một alias → DNS trả về nhiều IP (round-robin đơn giản).
- Trong Compose: **tên service** (Bài 7) — Compose tự gán alias.
- Tên không thuộc network → chuyển tiếp lên DNS của host (để ra Internet).

```bash
docker run -d --name bookstore-db --network bookstore-net --network-alias db \
  -e POSTGRES_PASSWORD=secret postgres:16-alpine

docker run --rm --network bookstore-net alpine:3.20 nslookup bookstore-db
docker run --rm --network bookstore-net alpine:3.20 nslookup db
```

Output mẫu:

```
Server:         127.0.0.11
Address:        127.0.0.11:53

Non-authoritative answer:
Name:   bookstore-db
Address: 172.18.0.2
```

**Hệ quả cho cấu hình ứng dụng** — dùng **tên**, không dùng IP (IP thay đổi mỗi lần tạo lại container) và **không dùng `localhost`**:

```bash
docker run -d --name bookstore-api --network bookstore-net -p 8080:8080 \
  -e SPRING_DATASOURCE_URL=jdbc:postgresql://bookstore-db:5432/bookstore \
  -e SPRING_DATA_REDIS_HOST=bookstore-cache \
  bookstore-api:1.0.0
```

> ⚠️ **`localhost` trong container là chính container đó**, không phải máy host, không phải container khác. Lỗi `Connection refused: localhost:5432` khi chuyển app vào container là lỗi số một của người mới.

**Container gọi dịch vụ trên máy host** (ví dụ DB cài trực tiếp trên laptop):
- Docker Desktop: dùng tên **`host.docker.internal`**.
- Linux Engine: thêm `--add-host=host.docker.internal:host-gateway` (Docker 20.10+), rồi dùng tên đó.

### Port mapping (`-p`), `EXPOSE`

Container trên bridge có IP riêng trong mạng ảo; từ **ngoài** host không tới được trực tiếp. **Publish port** tạo quy tắc NAT/proxy: `host_port → container_ip:container_port`.

| Cú pháp | Ý nghĩa |
|---------|--------|
| `-p 8080:80` | Host port 8080 (mọi interface) → container port 80/tcp |
| `-p 127.0.0.1:8080:80` | Chỉ lắng nghe trên loopback của host — không lộ ra LAN |
| `-p 8080:80/udp` | UDP |
| `-p 80` | Container port 80 → **host port ngẫu nhiên** |
| `-P` | Publish **mọi port trong `EXPOSE`** ra host port ngẫu nhiên |
| `-p 8000-8010:8000-8010` | Dải port |

```bash
docker run -d --name web -P nginx:1.27-alpine
docker port web
# 80/tcp -> 0.0.0.0:32768
# 80/tcp -> [::]:32768
```

**`EXPOSE` vs `-p`:**

| | `EXPOSE` (Dockerfile) | `-p` (runtime) |
|---|----------------------|----------------|
| Bản chất | Metadata, tài liệu hoá | Tạo quy tắc chuyển tiếp thật |
| Cho phép truy cập từ host/LAN | ❌ | ✅ |
| Cần để container khác cùng network gọi | ❌ (không cần!) | ❌ |
| Liên quan `-P` | `-P` publish các port EXPOSE | |

```
   Trình duyệt ──▶ host:8080 ──(-p 8080:80)──▶ proxy:80 ──(DNS "api")──▶ api:3000 ──▶ db:5432
                    ▲ chỉ port này publish                  ▲ không cần -p          ▲ không cần -p
```

Nguyên tắc: **chỉ publish port của "cửa ngõ"** (reverse proxy / API). DB, Redis, service nội bộ **không cần** `-p` — container khác gọi qua network nội bộ. Khi dev cần dùng DB client trên máy → publish chỉ trên `127.0.0.1`.

> ⚠️ **Firewall:** trên Linux, Docker tự thêm quy tắc iptables cho port publish; các quy tắc này được xử lý **trước** các rule của `ufw`/`firewalld` thông thường → port publish trên `0.0.0.0` có thể **lộ ra Internet dù ufw đang chặn**. Bind `127.0.0.1` cho dịch vụ nội bộ, hoặc cấu hình theo tài liệu "Packet filtering and firewalls" của Docker.

> ⚠️ **App phải lắng nghe trên `0.0.0.0`** trong container. Nếu app bind `127.0.0.1` (ví dụ một số dev server như Vite, Flask dev mặc định), port mapping trỏ vào interface `eth0` của container sẽ không tới được app → `curl: (52) Empty reply` hoặc `connection reset`. Spring Boot và Express mặc định lắng nghe mọi interface.

### Debug mạng giữa các container

Quy trình gợi ý khi "container A không gọi được B":

```
1. B có đang chạy và healthy?          docker ps, docker logs B
2. A và B có chung network?             docker inspect -f '{{json .NetworkSettings.Networks}}' A
                                        docker network inspect <net>  (mục "Containers")
3. Tên có phân giải được?               docker exec A nslookup B   /  getent hosts B
4. Port có mở trong B? B nghe trên 0.0.0.0?   docker exec B netstat -tlnp  (hoặc ss -tlnp)
5. Gọi thử từ A                          docker exec A wget -qO- http://B:3000/health
6. Từ host: port đã publish chưa?        docker port B ; curl localhost:<port>
```

**Kỹ thuật "mượn" network namespace** — chạy container công cụ dùng chung network namespace với container cần debug (rất hữu ích khi image gốc là distroless/không có công cụ):

```bash
docker run --rm -it --network container:bookstore-api nicolaka/netshoot
# bên trong: ss -tlnp ; curl -v http://bookstore-db:5432 ; dig bookstore-db ; tcpdump -i eth0 port 5432
```

Hoặc gắn container công cụ vào **cùng network**:

```bash
docker run --rm -it --network bookstore-net nicolaka/netshoot
# dig bookstore-db ; nc -zv bookstore-db 5432 ; curl http://api:3000/health
```

Lệnh tham khảo nhanh:

| Mục đích | Lệnh |
|----------|------|
| IP của container | `docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}} {{end}}' <c>` |
| Container nào trong network | `docker network inspect <net> -f '{{range .Containers}}{{.Name}} {{.IPv4Address}}{{"\n"}}{{end}}'` |
| Phân giải DNS | `docker exec <c> nslookup <name>` (BusyBox) / `getent hosts <name>` |
| Kiểm tra port TCP | `docker exec <c> nc -zv <host> <port>` (BusyBox `nc` có sẵn trong Alpine) |
| Port đang lắng nghe | `docker exec <c> netstat -tln` (BusyBox) / `ss -tlnp` (netshoot) |
| Port publish | `docker port <c>` |

## 🧪 Thực hành (Lab)

**Mục tiêu lab:** dựng kiến trúc 3 tầng `nginx (proxy) → hello-node (API) → postgres + redis`, quan sát DNS nội bộ, phân tầng mạng, port mapping và debug.

```
 host:8080 ─▶ [proxy: nginx] ──frontend-net──▶ [api: hello-node] ──backend-net──▶ [bookstore-db] [bookstore-cache]
```

**Bước 1 — So sánh default bridge và user-defined bridge**

```bash
docker run -d --name a1 alpine:3.20 sleep 600
docker run --rm alpine:3.20 ping -c 1 a1
# ping: bad address 'a1'      ← default bridge không có DNS theo tên
docker rm -f a1

docker network create lab-net
docker run -d --name a1 --network lab-net alpine:3.20 sleep 600
docker run --rm --network lab-net alpine:3.20 ping -c 1 a1
# 64 bytes from 172.x.x.x ...   ← phân giải được
docker rm -f a1 && docker network rm lab-net
```

**Bước 2 — Tạo hai network phân tầng**

```bash
docker network create frontend-net
docker network create --internal backend-net
docker network ls --filter name=-net
```

**Bước 3 — Tầng dữ liệu (chỉ backend-net, không publish port)**

```bash
docker run -d --name bookstore-db --network backend-net --network-alias db \
  -e POSTGRES_DB=bookstore -e POSTGRES_USER=bookstore -e POSTGRES_PASSWORD=secret \
  postgres:16-alpine
docker run -d --name bookstore-cache --network backend-net redis:7-alpine
```

**Bước 4 — Tầng API: hello-node ở cả hai network**

```bash
docker run -d --name api --network backend-net hello-node:1.0.0
docker network connect frontend-net api
docker inspect -f '{{range $k, $v := .NetworkSettings.Networks}}{{$k}}={{$v.IPAddress}} {{end}}' api
```

Kết quả mong đợi: in hai network với hai IP khác nhau, ví dụ `backend-net=172.19.0.4 frontend-net=172.18.0.2`.

Kiểm tra API thấy DB và Redis theo tên:

```bash
docker exec api nc -zv db 5432
docker exec api nc -zv bookstore-cache 6379
```

Kết quả mong đợi: `db (172.19.0.2:5432) open` và tương tự cho 6379.

**Bước 5 — Tầng proxy: Nginx reverse proxy tới API theo tên**

```bash
mkdir -p ~/docker-lab/proxy && cd ~/docker-lab/proxy
cat > default.conf <<'EOF'
server {
    listen 80;
    location / {
        proxy_pass http://api:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}
EOF
docker run -d --name proxy --network frontend-net -p 127.0.0.1:8080:80 \
  -v "$PWD/default.conf":/etc/nginx/conf.d/default.conf:ro nginx:1.27-alpine
curl -s http://localhost:8080
```

Kết quả mong đợi: `{"message":"Hello from hello-node",...}` — request đi host → proxy → api.

**Bước 6 — Kiểm chứng cô lập**

```bash
docker exec proxy nslookup db                      # proxy KHÔNG ở backend-net
docker exec api wget -qO- -T 3 http://example.com  # backend-net là --internal, nhưng api còn ở frontend-net
docker run --rm --network backend-net alpine:3.20 wget -qO- -T 3 http://example.com
```

Kết quả mong đợi:
- Lệnh 1: lỗi kiểu `can't find db` / `NXDOMAIN` → proxy không thấy DB.
- Lệnh 2: thành công (api ra Internet qua frontend-net).
- Lệnh 3: lỗi `bad address` hoặc timeout → container chỉ ở mạng `--internal` không ra được Internet.

**Bước 7 — Port mapping và EXPOSE**

```bash
docker port proxy                 # 80/tcp -> 127.0.0.1:8080
docker port api                   # (trống) — không publish
curl -s -m 3 http://localhost:3000 || echo "khong truy cap duoc api tu host"
docker run -d --name api-public -P hello-node:1.0.0
docker port api-public            # 3000/tcp -> 0.0.0.0:<port ngẫu nhiên> (nhờ EXPOSE 3000)
docker rm -f api-public
```

**Bước 8 — Debug bằng netshoot dùng chung namespace của api**

```bash
docker run --rm --network container:api nicolaka/netshoot ss -tlnp
docker run --rm --network container:api nicolaka/netshoot dig +short db
```

Kết quả mong đợi: `ss` thấy tiến trình lắng nghe `*:3000`; `dig` trả IP của bookstore-db.

**Bước 9 — Mô phỏng lỗi "localhost" kinh điển**

```bash
docker exec api nc -zv localhost 5432
```

Kết quả mong đợi: `connection refused` — vì `localhost` là chính container `api`, không có Postgres ở đó.

**Dọn dẹp**

```bash
docker rm -f proxy api bookstore-db bookstore-cache
docker network rm frontend-net backend-net
```

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Nguyên nhân | Cách xử lý |
|-----|-------------|-----------|
| `Connection refused` tới `localhost:5432` từ app trong container | `localhost` là chính container | Dùng tên container/service (`bookstore-db:5432`) |
| `UnknownHostException: db` / `bad address` | Hai container không chung user-defined network, hoặc đang ở default bridge | `docker network connect`, tạo network riêng |
| Truy cập `localhost:8080` từ host bị `Empty reply`/reset | App trong container bind `127.0.0.1` | Cấu hình app lắng nghe `0.0.0.0` |
| `port is already allocated` | Host port đã dùng | Đổi host port |
| DB lộ ra Internet | `-p 5432:5432` trên server, iptables của Docker vượt ufw | Không publish DB; nếu cần thì `127.0.0.1:5432:5432` |
| App gọi bằng IP container, sau restart hỏng | IP động | Luôn dùng DNS name |
| `--network host` "không có tác dụng" trên Mac/Windows | Host network là của VM / tính năng chưa bật | Dùng `-p`, hoặc bật tính năng host networking của Docker Desktop |
| Container gọi DB trên laptop thất bại | Dùng `localhost` | `host.docker.internal` (+ `--add-host ...:host-gateway` trên Linux) |

**Best practices:**
- Mỗi ứng dụng/stack một **user-defined network**; không dùng default bridge, không dùng `--link`.
- **Phân tầng** network (frontend/backend), `--internal` cho tầng dữ liệu.
- Chỉ publish port của entrypoint (proxy/API); bind `127.0.0.1` khi chỉ cần truy cập local.
- Cấu hình kết nối bằng **tên** qua biến môi trường, không hard-code IP.
- Kèm công cụ debug ở container riêng (netshoot) thay vì cài `curl`, `tcpdump` vào image production.

## 💼 Câu hỏi phỏng vấn

1. Kể tên các network driver của Docker và use case.
<details><summary>Đáp án</summary>

`bridge`: mạng ảo trên một host, mặc định, dùng cho hầu hết app. `host`: dùng chung network stack của host, hiệu năng cao, mất cô lập port. `none`: chỉ loopback. `overlay`: mạng trải nhiều host cho Swarm. `macvlan`/`ipvlan`: container có địa chỉ trực tiếp trên LAN. Ngoài ra có network plugin của bên thứ ba.
</details>

2. Default bridge và user-defined bridge khác nhau thế nào?
<details><summary>Đáp án</summary>

User-defined bridge có DNS tự động theo tên container/alias, cô lập tốt hơn (chỉ container được gắn mới thấy nhau), gắn/gỡ khi đang chạy, cấu hình riêng subnet/MTU. Default bridge chỉ giao tiếp bằng IP hoặc `--link` (legacy), mọi container không chỉ định network đều chung một mạng.
</details>

3. Service discovery trong Docker hoạt động thế nào?
<details><summary>Đáp án</summary>

Trên user-defined network, mỗi container dùng embedded DNS ở `127.0.0.11`. DNS phân giải tên container, network alias (và tên service trong Compose) thành IP trong network đó; nhiều container chung alias được trả về nhiều IP (round-robin). Tên không thuộc network được chuyển tiếp ra DNS bên ngoài.
</details>

4. `EXPOSE` và `-p` khác nhau thế nào? Container cùng network có cần `-p` để gọi nhau không?
<details><summary>Đáp án</summary>

`EXPOSE` chỉ là metadata (và dùng cho `-P`). `-p` mới tạo quy tắc chuyển tiếp từ port host vào container. Container cùng network gọi nhau trực tiếp qua IP/tên và port của container, không cần `-p` hay `EXPOSE`.
</details>

5. Tại sao app chạy tốt trên máy nhưng vào container thì không kết nối được DB `localhost`?
<details><summary>Đáp án</summary>

Mỗi container có network namespace riêng; `localhost` trỏ tới loopback của chính container. DB nằm ở container khác (dùng tên container) hoặc trên host (dùng `host.docker.internal` / IP gateway).
</details>

6. Khi nào dùng `--network host`? Nhược điểm?
<details><summary>Đáp án</summary>

Khi cần hiệu năng mạng tối đa (không NAT), app dùng nhiều port động hoặc multicast, công cụ giám sát mạng host. Nhược điểm: mất cô lập mạng, xung đột port với host, `-p` bị bỏ qua, hành vi khác nhau giữa Linux và Docker Desktop.
</details>

7. Làm sao giới hạn để database không ra được Internet và web proxy không truy cập được database?
<details><summary>Đáp án</summary>

Tạo hai network: `frontend-net` (proxy + API) và `backend-net` tạo với `--internal` (API + DB). API gắn vào cả hai. Proxy không ở backend-net nên không thấy DB; DB chỉ ở mạng internal nên không có route ra ngoài.
</details>

8. Bạn debug thế nào khi container A không gọi được container B?
<details><summary>Đáp án</summary>

Kiểm tra B đang chạy/healthy và log; xác nhận A và B chung network (`docker network inspect`); thử phân giải tên (`nslookup`/`getent hosts`); kiểm tra B lắng nghe đúng port trên `0.0.0.0` (`ss -tlnp`); gọi thử bằng `nc`/`curl` từ A; nếu image thiếu công cụ thì chạy `nicolaka/netshoot` với `--network container:A`.
</details>

9. Vì sao publish port DB trên server Linux có ufw vẫn có thể bị lộ?
<details><summary>Đáp án</summary>

Docker tự chèn rule iptables (NAT/forward) cho port publish, được xử lý trước rule INPUT mà ufw quản lý, nên traffic tới port publish có thể vượt qua ufw. Giải pháp: không publish, bind `127.0.0.1`, hoặc thêm rule vào chain `DOCKER-USER` theo hướng dẫn chính thức.
</details>

## 🏋️ Bài tập

**Cơ bản**
- Tạo network `shop-net`, chạy 2 container `redis:7-alpine` tên `cache` và một container alpine; từ alpine dùng `nc -zv cache 6379` và `nslookup cache`.
- Chạy Nginx với `-p 127.0.0.1:8081:80` và thử truy cập từ máy khác trong LAN (hoặc giải thích vì sao sẽ thất bại).

**Trung bình**
- Chạy 3 container hello-node cùng `--network-alias api` trong một network. Từ container khác chạy `nslookup api` nhiều lần — có mấy IP? Cấu hình Nginx `proxy_pass http://api:3000` và quan sát request có được chia đều không (gợi ý: Nginx cache kết quả DNS khi khởi động; tìm hiểu directive `resolver`).
- Chạy bookstore-api (Bài 3) cùng PostgreSQL và Redis trên user-defined network, cấu hình `SPRING_DATASOURCE_URL` theo tên container; gọi một endpoint đọc/ghi DB.

**Nâng cao**
- Trên Linux, so sánh throughput giữa bridge và host network bằng `iperf3` (image `networkstatic/iperf3` hoặc cài trong netshoot).
- Dùng `tcpdump` trong netshoot (`--network container:api`) bắt gói tin giữa API và PostgreSQL, quan sát handshake TCP và truy vấn.
- Đọc tài liệu "Packet filtering and firewalls", thêm rule vào chain `DOCKER-USER` chỉ cho phép một dải IP truy cập port đã publish.

## 🔗 Tài liệu tham khảo

- [Networking overview](https://docs.docker.com/engine/network/)
- [Bridge network driver](https://docs.docker.com/engine/network/drivers/bridge/)
- [Host network driver](https://docs.docker.com/engine/network/drivers/host/)
- [Overlay network driver](https://docs.docker.com/engine/network/drivers/overlay/)
- [Macvlan network driver](https://docs.docker.com/engine/network/drivers/macvlan/)
- [Packet filtering and firewalls](https://docs.docker.com/engine/network/packet-filtering-firewalls/)
- [docker network CLI](https://docs.docker.com/reference/cli/docker/network/)
- [nicolaka/netshoot (GitHub)](https://github.com/nicolaka/netshoot)
