# 🚚 CI/CD Roadmap: từ commit tới production (C# + Java)

**Tích hợp thường xuyên → Kiểm tra tự động → Build một lần → Deploy nhiều nơi → Quay lui nhanh**

> ⭐ = must-know cho backend developer · 🔵 = biết là đủ · 🔴 = nâng cao / vận hành
>
> Mỗi bài có ví dụ **song song cho .NET 10 và Java 21 / Spring Boot 3**. Công cụ chính là **GitHub Actions**; GitLab CI và Jenkins có bài so sánh riêng.
> Ví dụ lấy từ miền **bookstore**: OrderService (Spring Boot), InventoryService (ASP.NET Core), PostgreSQL, chạy trên Kubernetes.
>
> Nên học sau: Git cơ bản, [Docker bài 1–8](../03-docker/ROADMAP.md), và một trong hai nhánh [Spring Boot](../02-spring-boot/ROADMAP.md) hoặc [ASP.NET Core](../08-aspnet-core/ROADMAP.md). Phần 3 dùng thêm [Kubernetes bài 1–11](../04-kubernetes/ROADMAP.md).

## Repo đã có bài về CI/CD, vì sao cần cả một chuyên đề?

Bốn bài có sẵn giúp bạn có **một pipeline chạy được** cho từng công nghệ:

| Bài có sẵn | Đã dạy | Chuyên đề này đi tiếp |
|---|---|---|
| [Spring bài 16: CI/CD](../02-spring-boot/16-ci-cd.md) | Khái niệm, pipeline GitHub Actions và GitLab CI cho Spring Boot | Tổ chức lại để dùng chung cho nhiều service; bảo mật; phát hành |
| [ASP.NET Core bài 15](../08-aspnet-core/15-container-cicd.md) | Image .NET, build/test/push lên GHCR | Như trên, thêm quality gate và migration an toàn |
| [Docker bài 13](../03-docker/13-buildx-multiplatform-ci.md) | Buildx, cache, build → scan → push | Chỉ nhắc lại và dẫn link |
| [Kubernetes bài 14](../04-kubernetes/14-gitops-cicd.md) | GitOps, Argo CD, giới thiệu Argo Rollouts | Quảng bá bản phát hành qua các môi trường, canary có phân tích số liệu |

Cái khó xuất hiện sau khi pipeline đầu tiên đã chạy:

- Pipeline mất 25 phút, mọi người bắt đầu merge mà không chờ. Rút ngắn từ đâu?
- Bản chạy trên production có **đúng là** bản đã test trên staging không? Chứng minh thế nào?
- Đổi tên một cột trong database mà không dừng dịch vụ, và vẫn quay lui được?
- Một action bên thứ ba bị chiếm quyền thì kẻ tấn công lấy được gì từ pipeline của bạn?
- Mười service, mười file workflow sao chép của nhau: sửa một chỗ thế nào?
- Deploy lúc 17h thứ Sáu có đáng sợ không? Nếu có thì đang thiếu gì?

## Mỗi bài học theo 3 tầng

1. **Khái niệm & sơ đồ**: vấn đề cần giải quyết, các lựa chọn, đánh đổi.
2. **Workflow và script cho cả C# và Java**, giải thích từng phần.
3. **Áp dụng vào bookstore**: sự cố, cách sửa, câu hỏi phỏng vấn, bài tập.

```
Nền tảng     [1] CI/CD là gì⭐ → [2] Git & pull request⭐ → [3] GitHub Actions cốt lõi⭐ → [4] GitHub Actions nâng cao
                                                                                              ↓
Pipeline     [8] Bảo mật pipeline⭐ ← [7] Artifact & phát hành⭐ ← [6] Quality gate ← [5] Build & test⭐
                ↓
Deploy       [9] Môi trường & deploy⭐ → [10] Migration database⭐ → [11] Chiến lược triển khai⭐ → [12] GitOps⭐
                                                                                              ↓
Nâng cao     [16] Case study🏆 ← [15] Đo lường & vận hành🔴 ← [14] Monorepo & tốc độ🔴 ← [13] GitLab CI & Jenkins🔵
```

> 🚀 **Đường tắt cho người cần dùng ngay trong dự án:** 1 → 3 → 5 → 7 → 8 → 9 → 10.

---

## Phần 1: Nền tảng

| # | Bài | Mức | Nội dung chính |
|---|-----|:---:|---|
| 1 | [CI/CD là gì, và để làm gì](01-ci-cd-fundamentals.md) | ⭐ | Integration, delivery, deployment khác nhau ra sao; các chặng của một pipeline; build một lần, deploy nhiều nơi; phản hồi nhanh; bốn chỉ số DORA; CI/CD không giải quyết được gì |
| 2 | [Git & quy trình pull request](02-git-pull-request.md) | ⭐ | Trunk-based vs GitFlow, nhánh ngắn ngày, PR nhỏ; branch protection / ruleset, check bắt buộc, CODEOWNERS, merge queue; Conventional Commits |
| 3 | [GitHub Actions cốt lõi](03-github-actions-core.md) | ⭐ | Workflow, event, job, step, runner; context và expression; `needs`, artifact, output; secrets và variables; `permissions`; gỡ lỗi workflow |
| 4 | [GitHub Actions nâng cao](04-github-actions-advanced.md) | | Matrix, cache, service container, `concurrency`; composite action và reusable workflow; runner tự vận hành và rủi ro |

## Phần 2: Xây pipeline

| # | Bài | Mức | Nội dung chính |
|---|-----|:---:|---|
| 5 | [Build & test tự động](05-build-test.md) | ⭐ | Build lặp lại được (lock file, wrapper, `global.json`); Maven/Gradle và `dotnet`; tách unit và integration test; Testcontainers trong CI; báo cáo test; test chập chờn |
| 6 | [Quality gate](06-quality-gates.md) | | Format, linter, phân tích tĩnh, coverage trên code mới, SonarQube; kiểm tra kiến trúc và hợp đồng API; gate nào nên chặn, gate nào chỉ nên cảnh báo |
| 7 | [Artifact, phiên bản & phát hành](07-artifacts-versioning-release.md) | ⭐ | Image bất biến và digest, SemVer, đánh số tự động, changelog; Maven/NuGet package; quảng bá cùng một artifact qua các môi trường |
| 8 | [Bảo mật pipeline](08-pipeline-security.md) | ⭐ | Quyền tối thiểu cho token, OIDC thay khóa dài hạn, khóa phiên bản action (lockfile, SHA), `pull_request_target` và script injection; quét secret, dependency, image; SBOM, ký và chứng thực nguồn gốc (SLSA) |

## Phần 3: Đưa lên môi trường

| # | Bài | Mức | Nội dung chính |
|---|-----|:---:|---|
| 9 | [Môi trường & deploy tự động](09-environments-deployment.md) | ⭐ | Dev / staging / production, cấu hình theo môi trường, phê duyệt, smoke test, quay lui; môi trường tạm cho từng PR |
| 10 | [Migration database trong CI/CD](10-database-migrations.md) | ⭐ | Expand–contract, Flyway và EF Core migration bundle, khóa bảng trên PostgreSQL, chạy migration ở đâu, vì sao không "rollback" schema |
| 11 | [Chiến lược triển khai](11-deployment-strategies.md) | ⭐ | Rolling, blue–green, canary, feature flag; tách deploy khỏi release; phân tích số liệu và tự động quay lui |
| 12 | [GitOps & quảng bá bản phát hành](12-gitops-promotion.md) | ⭐ | Repo cấu hình, Argo CD, Kustomize/Helm theo môi trường, quảng bá bằng PR, phát hiện lệch, secret trong GitOps |

## Phần 4: Nâng cao

| # | Bài | Mức | Nội dung chính |
|---|-----|:---:|---|
| 13 | [GitLab CI & Jenkins](13-gitlab-jenkins.md) | 🔵 | Cùng một pipeline trên ba công cụ; bảng ánh xạ khái niệm; khi nào chọn, cách chuyển đổi |
| 14 | [Monorepo & tốc độ pipeline](14-monorepo-performance.md) | 🔴 | Chỉ build phần thay đổi, đồ thị phụ thuộc, cache nhiều tầng, chia nhỏ test; tìm nút thắt trước khi tối ưu; chi phí runner |
| 15 | [Đo lường & vận hành pipeline](15-metrics-operations.md) | 🔴 | Đo DORA từ dữ liệu có sẵn, tỉ lệ pipeline đỏ, đánh dấu deploy trên dashboard; hotfix, đóng băng phát hành, xử lý khi chính CI/CD ngừng hoạt động |
| 16 | [Case study: pipeline của bookstore](16-case-study-bookstore.md) | 🏆 | Từ deploy bằng tay qua SSH tới nhiều lần deploy mỗi ngày: lộ trình từng bước, workflow hoàn chỉnh, sự cố và bài học |

---

## Bảng tra nhanh theo nền tảng

| Việc | .NET | Java |
|---|---|---|
| Ghim phiên bản công cụ | `global.json` | Maven/Gradle wrapper, toolchain |
| Khóa phiên bản thư viện | `packages.lock.json` + `dotnet restore --locked-mode` | Gradle dependency locking; Maven: phiên bản tường minh, BOM |
| Build | `dotnet build -c Release` | `./mvnw package` / `./gradlew build` |
| Test | `dotnet test` | Surefire (unit), Failsafe (integration) |
| Format | `dotnet format --verify-no-changes` | Spotless `check` |
| Phân tích tĩnh | Roslyn analyzers | Error Prone, SpotBugs, Checkstyle |
| Coverage | Coverlet | JaCoCo |
| Migration | EF Core migration bundle | Flyway / Liquibase |
| Image | Dockerfile hoặc `dotnet publish /t:PublishContainer` | Dockerfile, Jib hoặc Buildpacks |

## Pipeline của bookstore, bức tranh cuối cùng

```
 pull request                         merge vào main                        quảng bá
┌────────────────────────┐   ┌──────────────────────────────┐   ┌───────────────────────────────┐
│ format, lint           │   │ build + test đầy đủ          │   │ repo cấu hình (GitOps)        │
│ build + unit test      │   │ image @sha256:…  (MỘT lần)   │   │  staging: tự động             │
│ integration test       │──▶│ quét, SBOM, ký               │──▶│   → smoke test                │
│ kiểm tra migration     │   │ đẩy lên registry             │   │  production: phê duyệt        │
│ quét secret, dependency│   └──────────────────────────────┘   │   → canary → 100% / quay lui  │
└────────────────────────┘                                      └───────────────────────────────┘
      mục tiêu < 10 phút                                   CÙNG một digest đi qua mọi môi trường
```

Mỗi bài thêm một mảnh vào bức tranh này; bài 16 ghép lại thành một pipeline hoàn chỉnh.

> 📌 **Về phiên bản action:** ví dụ viết `actions/checkout@<số major>` cho dễ đọc. Các số major trong bài được đối chiếu vào tháng 12/2026; action ra bản mới khá thường xuyên, hãy kiểm tra trang phát hành trước khi dùng. Với dự án thật, khóa phiên bản bằng **lockfile** hoặc **commit SHA** như ở [bài 8](08-pipeline-security.md).

## Tài liệu tham khảo chung

- [GitHub Actions documentation](https://docs.github.com/en/actions) · [GitLab CI/CD](https://docs.gitlab.com/ci/) · [Jenkins User Handbook](https://www.jenkins.io/doc/book/)
- [DORA: Software delivery performance metrics](https://dora.dev/guides/dora-metrics-four-keys/) · [Trunk-based development](https://trunkbaseddevelopment.com/)
- [Argo CD documentation](https://argo-cd.readthedocs.io/) · [SLSA](https://slsa.dev/)
- Jez Humble, David Farley: *Continuous Delivery* (Addison-Wesley, 2010)
- Nicole Forsgren, Jez Humble, Gene Kim: *Accelerate* (IT Revolution, 2018)
- Martin Fowler: [Continuous Integration](https://martinfowler.com/articles/continuousIntegration.html)
