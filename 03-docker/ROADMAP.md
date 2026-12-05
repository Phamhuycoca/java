# 🐳 Docker Roadmap: Cơ bản → Nâng cao

**Understand → Build → Compose → Secure → Ship**

> ⭐ = Must-know topic

```
CƠ BẢN        [1] Container & Docker → [2] Image & Container CLI → [3] Dockerfile⭐ → [4] Volumes & Storage
                                                                                               ↓
TRUNG CẤP     [8] Registry ← [7] Docker Compose⭐ ← [6] Image Optimization⭐ ← [5] Networking⭐
                   ↓
NÂNG CAO      [9] Config & Secrets → [10] Logging, Monitoring & Debug → [11] Security⭐
                                                                                ↓
              [14] Orchestration (Swarm → K8s) 🏆 ← [13] Buildx, Multi-platform & CI ← [12] Docker cho Java/Spring Boot
```

---

## 🟢 Cấp độ 1: Cơ bản

### 1. Container & Docker → [bài học](01-container-docker-overview.md)
- Container vs Virtual Machine
- Kiến trúc Docker: Client, Daemon (dockerd), containerd, runc, Registry
- Image, Container, Layer: khái niệm cốt lõi
- Chuẩn OCI, Namespaces & cgroups (nền tảng Linux)
- Cài đặt: Docker Desktop / Docker Engine, WSL2

### 2. Image & Container CLI → [bài học](02-image-container-cli.md)
- `docker run` (các flag: `-d`, `-p`, `-e`, `--name`, `--rm`, `-it`)
- Vòng đời container: create → start → stop → rm
- `ps`, `logs`, `exec`, `inspect`, `cp`, `stats`
- `pull`, `images`, `tag`, `rmi`, `system prune`
- Restart policy

### 3. Dockerfile ⭐ → [bài học](03-dockerfile.md)
- FROM, RUN, COPY vs ADD, WORKDIR, ENV, ARG, EXPOSE, USER
- CMD vs ENTRYPOINT (exec form vs shell form)
- Build context & `.dockerignore`
- Layer & build cache
- HEALTHCHECK

### 4. Volumes & Storage → [bài học](04-volumes-storage.md)
- Container filesystem là tạm thời (ephemeral)
- Named Volume vs Bind Mount vs tmpfs
- Backup / restore volume
- Quyền file (UID/GID) khi mount

## 🟡 Cấp độ 2: Trung cấp

### 5. Networking ⭐ → [bài học](05-networking.md)
- Network drivers: bridge, host, none, overlay, macvlan
- Default bridge vs user-defined bridge
- DNS nội bộ & service discovery
- Port mapping (`-p`), `EXPOSE`
- Debug mạng giữa các container

### 6. Image Optimization & Multi-stage ⭐ → [bài học](06-image-optimization.md)
- Multi-stage build
- Chọn base image: full / slim / alpine / distroless / scratch
- Sắp xếp layer để tận dụng cache
- BuildKit: cache mount, secret mount
- Phân tích image (`docker history`, dive)

### 7. Docker Compose ⭐ → [bài học](07-docker-compose.md)
- `compose.yaml`: services, networks, volumes
- `depends_on` + healthcheck condition
- Biến môi trường, `.env`, `env_file`
- Profiles, override file, `watch` (dev)
- Lệnh: `up`, `down`, `logs`, `exec`, `build`

### 8. Registry & Phân phối Image → [bài học](08-registry.md)
- Docker Hub, GHCR, AWS ECR, private registry
- Chiến lược tag: semver, git SHA, tránh `latest`
- `login`, `push`, `pull`, digest
- Tự host registry (`registry:2`)

## 🔴 Cấp độ 3: Nâng cao

### 9. Config & Secrets → [bài học](09-config-secrets.md)
- 12-Factor config: env vars
- ARG vs ENV, không lộ secret trong image
- Compose secrets, BuildKit `--secret`
- Tích hợp secret manager (Vault, AWS Secrets Manager)

### 10. Logging, Monitoring & Debug → [bài học](10-logging-monitoring-debug.md)
- Logging drivers, log rotation
- Resource limits: CPU, memory, OOM killer
- `docker stats`, cAdvisor, Prometheus + Grafana
- Debug: `inspect`, `events`, `docker debug`, exit codes

### 11. Security ⭐ → [bài học](11-security.md)
- Chạy non-root, `--read-only`, drop capabilities
- `no-new-privileges`, seccomp, AppArmor
- Scan lỗ hổng: Docker Scout, Trivy
- SBOM, ký image (cosign)
- Rootless Docker, bảo vệ `docker.sock`

### 12. Docker cho Java/Spring Boot → [bài học](12-docker-java-spring.md)
- JVM trong container: `MaxRAMPercentage`, container awareness
- Layered JAR, Spring Boot Buildpacks (`bootBuildImage`)
- Jib (build không cần Dockerfile)
- Compose cho Spring Boot + Postgres + Redis
- Graceful shutdown & health probes

### 13. Buildx, Multi-platform & CI → [bài học](13-buildx-multiplatform-ci.md)
- `docker buildx`, builder instances
- Build multi-arch (amd64 / arm64)
- Cache trong CI (registry cache, GitHub Actions cache)
- Pipeline build → scan → push

### 14. Orchestration: Swarm → Kubernetes 🏆 → [bài học](14-orchestration.md)
- Tại sao cần orchestration
- Docker Swarm: service, stack, scaling, rolling update
- Nhập môn Kubernetes: Pod, Deployment, Service, Ingress
- Chuyển từ Compose sang K8s
- Lộ trình học tiếp

---

← [Spring Boot Roadmap](../02-spring-boot/ROADMAP.md) | [README](../README.md) | Tiếp theo: [Kubernetes Roadmap →](../04-kubernetes/ROADMAP.md)
