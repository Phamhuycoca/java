# Bài 1: Container & Docker

> Giai đoạn 3: Docker · Cấp độ: 🟢 Cơ bản · [← Bài trước](../02-spring-boot/17-deploy-to-cloud.md) · [Roadmap](ROADMAP.md) · [Bài sau →](02-image-container-cli.md)

> **Bối cảnh:** ở Giai đoạn 2 bạn đã viết xong **bookstore-api** (Spring Boot + PostgreSQL + Redis) và có lướt qua Dockerfile ở bài Packaging. Giai đoạn 3 đi sâu vào Docker một cách bài bản: hiểu container thật sự là gì, Docker gồm những thành phần nào và vì sao nó "chạy ở đâu cũng giống nhau". Trong suốt giai đoạn này ta dùng hai ứng dụng mẫu: **bookstore-api** (Java) và một app nhỏ **hello-node** (Node.js) / trang tĩnh **Nginx** để thấy Docker không phụ thuộc ngôn ngữ.

## 🎯 Mục tiêu

- Phân biệt **container** và **virtual machine (VM)**: cách cô lập, chi phí, tốc độ khởi động, khi nào dùng cái nào.
- Nắm **kiến trúc Docker**: Docker CLI (client) → Docker daemon (`dockerd`) → `containerd` → `runc`, và vai trò của **Registry**.
- Hiểu ba khái niệm cốt lõi: **Image**, **Container**, **Layer**.
- Biết container được xây trên nền tảng Linux nào: **namespaces**, **cgroups**, **union filesystem (overlay2)**; và chuẩn **OCI**.
- Cài đặt Docker (Docker Desktop + WSL2 trên Windows, Docker Engine trên Linux) và kiểm tra hoạt động.

## 🧰 Chuẩn bị

- Máy Windows 10/11 (64-bit, bật ảo hoá trong BIOS), macOS, hoặc Linux (Ubuntu/Debian/Fedora...).
- Quyền admin để cài đặt.
- Terminal: PowerShell / Windows Terminal, hoặc bash/zsh.
- Kiến thức cơ bản về dòng lệnh Linux (`ls`, `cat`, `ps`) là đủ.

## 📚 Lý thuyết

### Container vs Virtual Machine

**Vấn đề cần giải quyết:** "Trên máy em chạy được mà!" — ứng dụng phụ thuộc vào phiên bản JDK, thư viện hệ thống, biến môi trường, cấu hình OS. Đem sang máy khác (server test, production) thì lệch môi trường và lỗi.

Hai cách đóng gói "cả môi trường" cùng ứng dụng:

- **Virtual Machine:** giả lập **cả một máy tính** (CPU, RAM, disk ảo) nhờ **hypervisor** (VMware, Hyper-V, KVM, VirtualBox). Mỗi VM chạy **một hệ điều hành khách (guest OS) đầy đủ** với kernel riêng.
- **Container:** là **một (nhóm) process bình thường** chạy trên kernel của máy chủ (host), nhưng được **cô lập** (nhìn thấy filesystem, mạng, process riêng) và **giới hạn tài nguyên**. Container **không có kernel riêng**.

```
        Virtual Machines                          Containers
┌─────────┬─────────┬─────────┐       ┌─────────┬─────────┬─────────┐
│  App A  │  App B  │  App C  │       │  App A  │  App B  │  App C  │
│ Bins/   │ Bins/   │ Bins/   │       │ Bins/   │ Bins/   │ Bins/   │
│ Libs    │ Libs    │ Libs    │       │ Libs    │ Libs    │ Libs    │
│Guest OS │Guest OS │Guest OS │       └─────────┴─────────┴─────────┘
│(kernel) │(kernel) │(kernel) │       │   Container runtime (Docker)  │
├─────────┴─────────┴─────────┤       ├───────────────────────────────┤
│        Hypervisor           │       │     Host OS (một kernel)      │
├─────────────────────────────┤       ├───────────────────────────────┤
│        Hardware             │       │          Hardware             │
└─────────────────────────────┘       └───────────────────────────────┘
```

| Tiêu chí | Virtual Machine | Container |
|---------|-----------------|-----------|
| Mức cô lập | Phần cứng ảo, kernel riêng → rất mạnh | Cấp process, **chung kernel** → yếu hơn VM |
| Kích thước | Vài GB (cả OS) | Vài MB → vài trăm MB |
| Khởi động | Hàng chục giây → phút (boot OS) | Mili giây → vài giây (chỉ start process) |
| Mật độ trên một host | Hàng chục | Hàng trăm → hàng nghìn |
| Chạy OS khác kernel | Được (Windows VM trên Linux host) | Không: container Linux cần kernel Linux |
| Use case điển hình | Cô lập mạnh giữa khách hàng (multi-tenant), chạy OS khác, legacy | Microservices, CI/CD, môi trường dev đồng nhất |

**Khi nào dùng gì?**
- Dùng **container** để đóng gói và triển khai ứng dụng (đa số trường hợp backend hiện đại).
- Dùng **VM** khi cần kernel khác, cô lập bảo mật mạnh, hoặc làm "máy chủ" để chạy container (thực tế cloud: container chạy **bên trong** VM — EC2, GCE...).
- Hai thứ **bổ sung** cho nhau, không loại trừ. Docker Desktop trên Windows/macOS thực chất chạy một **VM Linux nhẹ** để có kernel Linux.

> 💡 Câu nói ngắn gọn khi phỏng vấn: *"VM ảo hoá phần cứng, container ảo hoá hệ điều hành."*

### Kiến trúc Docker: Client, Daemon (dockerd), containerd, runc, Registry

Docker là kiến trúc **client–server**:

```
 ┌──────────────┐  REST API (unix socket       ┌──────────────────────────── Docker host ─────────────┐
 │ docker CLI   │  /var/run/docker.sock hoặc   │  dockerd (Docker daemon)                              │
 │ (client)     │ ───────────────────────────▶ │   - quản lý image, network, volume, build (BuildKit)  │
 │ docker build │  named pipe trên Windows)    │        │ gRPC                                         │
 │ docker run   │                              │        ▼                                              │
 └──────────────┘                              │  containerd  (quản lý vòng đời container, pull image) │
                                               │        │                                              │
                                               │        ▼                                              │
                                               │  containerd-shim-runc-v2 ──▶ runc ──▶ [container]     │
                                               └───────────────────────┬──────────────────────────────┘
                                                                       │ pull / push
                                                                       ▼
                                                          ┌────────────────────────┐
                                                          │ Registry (Docker Hub,  │
                                                          │ GHCR, ECR, private...) │
                                                          └────────────────────────┘
```

| Thành phần | Vai trò |
|-----------|---------|
| **Docker CLI** (`docker`) | Chương trình bạn gõ lệnh. Chỉ gửi request tới daemon qua **Docker Engine API**. Có thể trỏ tới daemon ở máy khác (`DOCKER_HOST`, `docker context`). |
| **dockerd** | Daemon chính: nhận API, quản lý image, container, network, volume, gọi BuildKit để build. |
| **containerd** | Container runtime cấp cao (dự án CNCF): pull/lưu image, quản lý vòng đời container, snapshot filesystem. Kubernetes cũng dùng containerd trực tiếp. |
| **containerd-shim** | Tiến trình trung gian giữ container chạy kể cả khi containerd/dockerd khởi động lại; thu exit code. |
| **runc** | Runtime cấp thấp theo chuẩn OCI: gọi syscall của kernel để tạo namespaces, cgroups, rồi `exec` process của container. runc thoát ngay sau khi tạo container. |
| **Registry** | Kho lưu image. Mặc định là **Docker Hub** (`docker.io`). Khác: GHCR (`ghcr.io`), AWS ECR, Harbor, registry tự host. |

Luồng khi chạy `docker run nginx`:
1. CLI gửi request "tạo + chạy container từ image `nginx`" tới `dockerd`.
2. Nếu image chưa có ở local → pull từ registry (`docker.io/library/nginx:latest`).
3. `dockerd` nhờ `containerd` tạo container; `containerd` gọi `runc` (qua shim).
4. `runc` tạo namespaces + cgroups, mount filesystem, chạy process `nginx`.

Kiểm tra phiên bản client và server:

```bash
docker version
```

Output mẫu (rút gọn, số phiên bản trên máy bạn có thể khác):

```
Client:
 Version:           27.x.x
 API version:       1.47
 OS/Arch:           windows/amd64
 Context:           desktop-linux

Server: Docker Desktop
 Engine:
  Version:          27.x.x
  API version:      1.47 (minimum version 1.24)
  OS/Arch:          linux/amd64
 containerd:
  Version:          1.7.x
 runc:
  Version:          1.1.x
```

> Lưu ý `OS/Arch` của Client là `windows` nhưng của Server là `linux`: CLI chạy trên Windows, còn daemon chạy trong VM Linux của Docker Desktop.

`docker info` cho thông tin chi tiết hơn: storage driver (`overlay2`), cgroup driver/version, số container/image, registry mirror...

```bash
docker info --format '{{.ServerVersion}} {{.Driver}} cgroup v{{.CgroupVersion}}'
# 27.x.x overlay2 cgroup v2
```

### Image, Container, Layer: khái niệm cốt lõi

- **Image**: một **template chỉ đọc (read-only)** chứa filesystem (binaries, thư viện, code ứng dụng) + **metadata** (lệnh chạy mặc định, biến môi trường, port, user...). Image được định danh bằng `repository:tag` (ví dụ `eclipse-temurin:21-jre`) và **digest** `sha256:...` (bất biến).
- **Container**: một **instance đang chạy (hoặc đã dừng)** của image. Tương tự quan hệ **class → object** trong Java: một image có thể tạo nhiều container.
- **Layer**: image gồm **nhiều layer xếp chồng**, mỗi layer là tập thay đổi filesystem (thêm/sửa/xoá file) do một lệnh build tạo ra. Layer được **chia sẻ** giữa các image và được cache.

```
 Container A          Container B
┌──────────────┐     ┌──────────────┐
│ R/W layer    │     │ R/W layer    │   ← mỗi container có 1 layer ghi riêng (mất khi xoá container)
└──────┬───────┘     └──────┬───────┘
       └────────┬───────────┘
┌───────────────▼───────────────┐
│ Layer 4: COPY app.jar          │  ┐
│ Layer 3: RUN adduser ...       │  │ image bookstore-api:1.0 (read-only)
│ Layer 2: JRE 21                │  │ chia sẻ giữa mọi container
│ Layer 1: Ubuntu base           │  ┘
└───────────────────────────────┘
```

Cơ chế **copy-on-write (CoW)**: khi container sửa một file nằm ở layer image, file đó được copy lên R/W layer rồi mới sửa. Layer image không bao giờ bị thay đổi → nhiều container dùng chung an toàn, tiết kiệm disk.

Hệ quả quan trọng:
- Dữ liệu ghi trong container **mất khi xoá container** → cần **volume** (Bài 4).
- Image nhỏ, ít layer thay đổi → pull/push nhanh, tận dụng cache (Bài 3, Bài 6).

Xem các layer của một image:

```bash
docker pull nginx:1.27-alpine
docker image history nginx:1.27-alpine
```

Output mẫu (rút gọn):

```
IMAGE          CREATED       CREATED BY                                      SIZE
a1b2c3d4e5f6   2 weeks ago   CMD ["nginx" "-g" "daemon off;"]                0B
<missing>      2 weeks ago   STOPSIGNAL SIGQUIT                              0B
<missing>      2 weeks ago   EXPOSE map[80/tcp:{}]                           0B
<missing>      2 weeks ago   ENTRYPOINT ["/docker-entrypoint.sh"]            0B
<missing>      2 weeks ago   RUN /bin/sh -c set -x && addgroup ...           ~40MB
<missing>      3 weeks ago   ADD alpine-minirootfs-... / # buildkit          ~8MB
```

Các dòng `0B` là **metadata** (không thêm file), các dòng có size là layer thật.

### Chuẩn OCI, Namespaces & cgroups (nền tảng Linux)

**Container không phải "phát minh" của Docker** — nó ghép các tính năng có sẵn của Linux kernel. Docker làm cho chúng dễ dùng.

#### Namespaces — "nhìn thấy gì"

Namespace cô lập **tầm nhìn** của process: mỗi container tưởng mình là duy nhất.

| Namespace | Cô lập | Ví dụ trong container |
|----------|--------|-----------------------|
| `pid` | Cây process | Process của app là **PID 1**, không thấy process của host |
| `net` | Network stack (interface, IP, port, routing) | Có `eth0` và IP riêng, port 8080 không đụng host |
| `mnt` | Điểm mount / filesystem | Thấy root filesystem của image |
| `uts` | Hostname | `hostname` trả về ID container |
| `ipc` | Shared memory, message queue | Không dùng chung IPC với host |
| `user` | UID/GID | Có thể map root trong container → user thường ở host (userns-remap, rootless) |
| `cgroup` | Cây cgroup nhìn thấy | Container chỉ thấy cgroup của mình |

#### cgroups (control groups) — "dùng được bao nhiêu"

cgroups **giới hạn và đo lường tài nguyên**: CPU, memory, I/O, số process. Ví dụ `docker run --memory=512m --cpus=1.5 ...` được thực thi bởi cgroups. Vượt memory limit → kernel **OOM killer** giết process (exit code 137). Các distro hiện đại và Docker Desktop dùng **cgroup v2**.

#### Union filesystem (overlay2)

Storage driver `overlay2` ghép các layer read-only + 1 layer R/W thành một filesystem duy nhất mà container nhìn thấy (cơ chế CoW ở phần trên).

#### OCI — Open Container Initiative

Tổ chức (thuộc Linux Foundation) chuẩn hoá container để không bị khoá vào một hãng:
- **Image Spec**: định dạng image (manifest, config, layers).
- **Runtime Spec**: cách chạy một container từ "bundle" filesystem + config (runc là bản cài đặt tham chiếu).
- **Distribution Spec**: API push/pull với registry.

Nhờ OCI: image build bằng Docker chạy được trên Podman, containerd, Kubernetes (CRI-O, containerd); và registry nào tuân OCI cũng lưu được.

> ⚠️ Container trên **Windows/macOS** vẫn cần **kernel Linux** → Docker Desktop chạy một VM Linux (trên Windows là WSL2 hoặc Hyper-V). Có "Windows containers" chạy trên kernel Windows, nhưng ít dùng cho backend Java/Node, không nằm trong phạm vi khoá này.

### Cài đặt: Docker Desktop / Docker Engine, WSL2

| Lựa chọn | Nền tảng | Ghi chú |
|----------|----------|---------|
| **Docker Desktop** | Windows, macOS, Linux | Có GUI, kèm Engine, CLI, Compose, Buildx, Kubernetes tuỳ chọn. **Miễn phí cho cá nhân, giáo dục, doanh nghiệp nhỏ**; doanh nghiệp lớn cần license trả phí (xem điều khoản hiện hành trên docs.docker.com). |
| **Docker Engine** (Docker CE) | Linux | Cài trực tiếp, không GUI, miễn phí (Apache 2.0). Chuẩn cho server/CI. |
| Lựa chọn khác | — | Podman, Rancher Desktop, Colima (macOS), OrbStack (macOS)... cùng chuẩn OCI. |

#### Windows: Docker Desktop + WSL2

1. Cài WSL2 (PowerShell **Run as Administrator**):

```powershell
wsl --install
wsl --status          # kiểm tra "Default Version: 2"
```

2. Tải **Docker Desktop for Windows** từ docs.docker.com, cài với tuỳ chọn **Use WSL 2 instead of Hyper-V** (mặc định).
3. Mở Docker Desktop, chờ trạng thái "Engine running".
4. (Khuyến nghị) **Settings → Resources → WSL Integration**: bật cho distro Ubuntu nếu bạn làm việc trong WSL.
5. Tip hiệu năng: đặt source code **trong filesystem của WSL** (`\\wsl$\Ubuntu\home\...`) thay vì `C:\...` khi dùng bind mount — I/O nhanh hơn rõ rệt.

Giới hạn RAM/CPU cho VM WSL2 bằng file `%UserProfile%\.wslconfig`:

```ini
[wsl2]
memory=6GB
processors=4
```

Sau khi sửa: `wsl --shutdown` rồi mở lại Docker Desktop.

#### Linux (Ubuntu): Docker Engine

Cách nhanh cho máy dev (script chính thức, **không khuyến nghị cho production**):

```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
```

Cách chuẩn là thêm apt repository của Docker và cài các gói: `docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin` (làm theo trang "Install Docker Engine on Ubuntu").

Chạy `docker` không cần `sudo`:

```bash
sudo usermod -aG docker $USER
newgrp docker        # hoặc logout/login lại
```

> ⚠️ Thành viên nhóm `docker` **tương đương quyền root** trên host (có thể mount `/` vào container). Chỉ thêm user tin cậy. Muốn an toàn hơn: Rootless Docker (Bài 11).

#### Kiểm tra cài đặt

```bash
docker version
docker compose version     # Compose v2 là plugin: "docker compose" (có dấu cách)
docker run --rm hello-world
```

Output mong đợi của `hello-world` (rút gọn):

```
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
...
Hello from Docker!
This message shows that your installation appears to be working correctly.
```

## 🧪 Thực hành (Lab)

**Mục tiêu lab:** chứng minh bằng thực nghiệm rằng container là process được cô lập bằng namespaces, giới hạn bằng cgroups, và image được chia sẻ giữa nhiều container.

**Bước 1 — Kiểm tra môi trường**

```bash
docker version --format 'Client {{.Client.Version}} / Server {{.Server.Version}}'
docker info --format 'Storage: {{.Driver}} | Cgroup v{{.CgroupVersion}} | OS: {{.OperatingSystem}}'
```

Kết quả mong đợi: in ra phiên bản client/server, `Storage: overlay2`, `Cgroup v2`.

**Bước 2 — Container khởi động nhanh thế nào?**

```bash
docker pull alpine:3.20
# bash / Git Bash:
time docker run --rm alpine:3.20 echo "xin chao tu container"
# PowerShell:
Measure-Command { docker run --rm alpine:3.20 echo "xin chao" }
```

Kết quả mong đợi: in `xin chao tu container`, thời gian thường **dưới 1–2 giây** (so với boot một VM).

**Bước 3 — PID namespace: process là PID 1**

```bash
docker run --rm alpine:3.20 ps
```

Kết quả mong đợi:

```
PID   USER     TIME  COMMAND
    1 root      0:00 ps
```

Container chỉ thấy **chính nó**, không thấy hàng trăm process của host.

**Bước 4 — UTS & NET namespace: hostname và IP riêng**

```bash
docker run --rm alpine:3.20 sh -c "hostname; ip addr show eth0"
```

Kết quả mong đợi: hostname là một chuỗi hex 12 ký tự (ID container), `eth0` có IP dạng `172.17.0.x`.

**Bước 5 — Chung kernel với host**

```bash
docker run --rm alpine:3.20 uname -r
docker run --rm ubuntu:24.04 uname -r
```

Kết quả mong đợi: **hai lệnh in cùng một phiên bản kernel** (trên Docker Desktop là kernel của VM, ví dụ `...-microsoft-standard-WSL2` hoặc `...-linuxkit`) dù một là Alpine, một là Ubuntu → container **không có kernel riêng**.

**Bước 6 — cgroups: giới hạn memory**

```bash
docker run -d --name memtest --memory=64m alpine:3.20 sleep 300
docker stats --no-stream memtest
```

Kết quả mong đợi: cột `MEM USAGE / LIMIT` hiển thị `... / 64MiB`.

```bash
docker exec memtest cat /sys/fs/cgroup/memory.max
# 67108864   (= 64 * 1024 * 1024, với cgroup v2)
docker rm -f memtest
```

**Bước 7 — Một image, nhiều container (R/W layer riêng)**

```bash
docker run -d --name web1 nginx:1.27-alpine
docker run -d --name web2 nginx:1.27-alpine
docker exec web1 sh -c 'echo "toi la web1" > /usr/share/nginx/html/index.html'
docker exec web1 cat /usr/share/nginx/html/index.html
docker exec web2 cat /usr/share/nginx/html/index.html | head -n 4
docker ps -s --filter name=web
```

Kết quả mong đợi: `web1` in `toi la web1`; `web2` vẫn in trang mặc định của Nginx (`<!DOCTYPE html>...`). Cột `SIZE` của `docker ps -s` cho thấy kích thước R/W layer (vài byte–KB) và `virtual` (kích thước image dùng chung).

```bash
docker rm -f web1 web2
```

**Bước 8 — (Tuỳ chọn, Linux host) Container chỉ là process trên host**

```bash
docker run -d --name sleeper alpine:3.20 sleep 1000
ps -ef | grep "sleep 1000"     # chạy trên host Linux, thấy process với PID của host
docker rm -f sleeper
```

Trên Docker Desktop, process nằm trong VM nên không thấy từ Windows/macOS.

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi / triệu chứng | Nguyên nhân | Cách xử lý |
|-------------------|-------------|-----------|
| `error during connect: ... The system cannot find the file specified` (Windows) | Docker Desktop chưa chạy | Mở Docker Desktop, chờ "Engine running" |
| `Cannot connect to the Docker daemon at unix:///var/run/docker.sock` | Daemon chưa chạy (Linux) | `sudo systemctl start docker`, `sudo systemctl enable docker` |
| `permission denied while trying to connect to the Docker daemon socket` | User chưa thuộc nhóm `docker` | `sudo usermod -aG docker $USER` rồi login lại |
| `WSL 2 installation is incomplete` / Docker Desktop không start | Chưa bật WSL2 / virtualization | `wsl --install`, bật VT-x/AMD-V trong BIOS, `wsl --update` |
| `exec format error` | Image khác kiến trúc CPU (arm64 vs amd64) | Dùng image multi-arch hoặc `--platform` (Bài 13) |
| Docker Desktop ngốn RAM | VM WSL2 mặc định dùng nhiều RAM | Giới hạn bằng `.wslconfig` |
| Disk đầy dần | Image/container/build cache cũ | `docker system df`, `docker system prune` (Bài 2) |

**Best practices:**
- Hiểu container **không phải VM nhẹ**: mỗi container nên chạy **một mối quan tâm chính** (một process/service), không SSH vào container.
- Coi container là **bất biến và có thể vứt bỏ** (immutable, disposable): cần thay đổi → build image mới, chạy container mới.
- Không lưu dữ liệu quan trọng trong R/W layer — dùng volume.
- Luôn ghi rõ tag cụ thể (`nginx:1.27-alpine`), tránh phụ thuộc `latest`.
- Cẩn trọng với `docker.sock` và nhóm `docker`: đó là quyền root.

## 💼 Câu hỏi phỏng vấn

1. Container khác Virtual Machine thế nào?
<details><summary>Đáp án</summary>

VM ảo hoá phần cứng qua hypervisor, mỗi VM có guest OS và kernel riêng → nặng (GB), boot chậm, cô lập mạnh. Container là process chạy chung kernel host, cô lập bằng namespaces và giới hạn bằng cgroups → nhẹ (MB), start trong mili giây, mật độ cao, nhưng cô lập yếu hơn và không chạy được kernel khác. Thực tế thường kết hợp: container chạy trong VM.
</details>

2. Mô tả các thành phần trong kiến trúc Docker.
<details><summary>Đáp án</summary>

Docker CLI (client) gửi REST request tới `dockerd` qua unix socket `/var/run/docker.sock` (hoặc named pipe trên Windows, hoặc TCP). `dockerd` quản lý image, network, volume, build (BuildKit) và uỷ thác vòng đời container cho `containerd`. `containerd` qua `containerd-shim` gọi `runc` — runtime OCI tạo namespaces/cgroups và chạy process. Registry (Docker Hub, GHCR, ECR...) lưu và phân phối image.
</details>

3. Image và container khác nhau thế nào?
<details><summary>Đáp án</summary>

Image là template read-only gồm các layer filesystem + metadata (CMD, ENV, USER...). Container là instance của image: thêm một R/W layer mỏng phía trên và có trạng thái chạy (process, network, cgroups). Một image tạo được nhiều container, giống class và object.
</details>

4. Layer là gì? Copy-on-write hoạt động thế nào?
<details><summary>Đáp án</summary>

Mỗi lệnh thay đổi filesystem trong Dockerfile (RUN, COPY, ADD) tạo một layer chứa phần khác biệt. Các layer xếp chồng bằng union filesystem (overlay2). Layer được chia sẻ giữa image/container và được cache khi build. Khi container sửa file thuộc layer image, file được copy lên R/W layer của container rồi mới sửa; layer image không đổi.
</details>

5. Namespaces và cgroups khác nhau thế nào?
<details><summary>Đáp án</summary>

Namespaces cô lập **những gì process nhìn thấy** (pid, net, mnt, uts, ipc, user, cgroup). cgroups giới hạn và đo **lượng tài nguyên** process dùng được (CPU, memory, I/O, số PID). Container = namespaces + cgroups + filesystem riêng (overlay) + các cơ chế bảo mật (capabilities, seccomp...).
</details>

6. OCI là gì và tại sao quan trọng?
<details><summary>Đáp án</summary>

Open Container Initiative chuẩn hoá định dạng image (Image Spec), cách chạy container (Runtime Spec, runc là bản tham chiếu) và giao thức registry (Distribution Spec). Nhờ đó image build bằng Docker chạy được trên Podman, containerd, Kubernetes; không bị khoá vào một vendor.
</details>

7. Tại sao Docker trên Windows/macOS cần một VM?
<details><summary>Đáp án</summary>

Container Linux dùng chung kernel Linux của host. Windows/macOS không có kernel Linux nên Docker Desktop chạy một VM Linux nhẹ (WSL2 hoặc Hyper-V trên Windows; framework ảo hoá của macOS). CLI chạy native, daemon chạy trong VM.
</details>

8. Có thể chạy container Ubuntu trên host CentOS/Alpine không? Container đó dùng kernel nào?
<details><summary>Đáp án</summary>

Được. Image Ubuntu chỉ cung cấp userspace (thư viện, công cụ, package manager). Container vẫn dùng kernel của host — `uname -r` trong container trả về kernel host. Vì vậy ứng dụng cần tính năng kernel đặc thù có thể chạy khác nhau giữa các host.
</details>

9. Tại sao nói thêm user vào nhóm `docker` là nguy hiểm?
<details><summary>Đáp án</summary>

Ai gọi được Docker API có thể chạy container privileged hoặc mount `/` của host (`-v /:/host`) và chỉnh sửa mọi thứ như root. Nên quyền truy cập `docker.sock` tương đương root. Giải pháp: hạn chế thành viên, Rootless Docker, không mount socket vào container không tin cậy.
</details>

## 🏋️ Bài tập

**Cơ bản**
- Cài Docker theo hệ điều hành của bạn. Chạy `docker version`, `docker info`, `docker run --rm hello-world` và giải thích từng bước trong output của `hello-world`.
- Vẽ lại (bằng tay hoặc ASCII) sơ đồ CLI → dockerd → containerd → runc và giải thích vai trò từng khối bằng lời của bạn.

**Trung bình**
- Chạy `docker run --rm alpine:3.20 cat /etc/os-release` và `docker run --rm ubuntu:24.04 cat /etc/os-release`, sau đó so sánh với `uname -r` của mỗi container. Rút ra kết luận về "userspace" và "kernel".
- Dùng `docker image history` so sánh `node:22-alpine` và `node:22`: layer nào lớn nhất? Tổng kích thước chênh lệch bao nhiêu (`docker images`)?

**Nâng cao**
- Trên một máy Linux (hoặc trong distro WSL2 có Docker Engine), chạy một container `sleep`, tìm PID trên host bằng `docker inspect --format '{{.State.Pid}}' <name>`, rồi xem các namespace của nó trong `/proc/<pid>/ns/` và so sánh với namespace của shell host (`ls -l /proc/self/ns/`).
- Tìm hiểu và viết một đoạn ngắn (5–10 câu) so sánh Docker với Podman (daemonless, rootless mặc định).

## 🔗 Tài liệu tham khảo

- [Docker overview](https://docs.docker.com/get-started/docker-overview/)
- [Install Docker Engine](https://docs.docker.com/engine/install/)
- [Docker Desktop](https://docs.docker.com/desktop/)
- [Linux post-installation steps for Docker Engine](https://docs.docker.com/engine/install/linux-postinstall/)
- [Install WSL (Microsoft Learn)](https://learn.microsoft.com/en-us/windows/wsl/install)
- [Open Container Initiative](https://opencontainers.org/)
- [containerd](https://containerd.io/)
- [runc (GitHub)](https://github.com/opencontainers/runc)
- [namespaces(7) — Linux manual page](https://man7.org/linux/man-pages/man7/namespaces.7.html)
- [cgroups(7) — Linux manual page](https://man7.org/linux/man-pages/man7/cgroups.7.html)
