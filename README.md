# Lộ trình Java Backend: từ Java Core đến Spring Boot

Bộ tài liệu tự học gồm 2 giai đoạn, mỗi chủ đề là một bài riêng (lý thuyết, code mẫu, lỗi hay gặp, câu hỏi phỏng vấn, bài tập).

> ⭐ = chủ đề bắt buộc phải nắm vững (Must-Know)

## Cấu trúc thư mục

```
tailieu/
├── README.md                     ← bạn đang ở đây
├── 01-java-core/
│   ├── ROADMAP.md                ← lộ trình Java Core (12 bài)
│   ├── 01-java-platform.md
│   ├── ...
│   └── 12-virtual-thread.md
└── 02-spring-boot/
    ├── ROADMAP.md                ← lộ trình Spring Boot Backend (17 bài)
    ├── 01-spring-core.md
    ├── ...
    └── 17-deploy-to-cloud.md
```

## Giai đoạn 1: Java Core ([ROADMAP](01-java-core/ROADMAP.md))

*Learn • Practice • Build Better (From Core to Mastery)*

| # | Bài | Must-know |
|---|-----|:---:|
| 1 | [Java Platform](01-java-core/01-java-platform.md) | |
| 2 | [OOP](01-java-core/02-oop.md) | ⭐ |
| 3 | [Array](01-java-core/03-array.md) | |
| 4 | [String](01-java-core/04-string.md) | ⭐ |
| 5 | [Java Time](01-java-core/05-java-time.md) | |
| 6 | [Exception](01-java-core/06-exception.md) | ⭐ |
| 7 | [Collections](01-java-core/07-collections.md) | ⭐ |
| 8 | [Generic](01-java-core/08-generic.md) | |
| 9 | [Lambda](01-java-core/09-lambda.md) | |
| 10 | [Stream API](01-java-core/10-stream-api.md) | ⭐ |
| 11 | [File / I/O](01-java-core/11-file-io.md) | |
| 12 | [Virtual Thread](01-java-core/12-virtual-thread.md) | ⭐ |

## Giai đoạn 2: Spring Boot Backend ([ROADMAP](02-spring-boot/ROADMAP.md))

*Learn → Build → Optimize → Deploy*

| # | Bài | Must-know |
|---|-----|:---:|
| 1 | [Spring Core](02-spring-boot/01-spring-core.md) | ⭐ |
| 2 | [Spring Boot](02-spring-boot/02-spring-boot.md) | |
| 3 | [REST API](02-spring-boot/03-rest-api.md) | |
| 4 | [Validation](02-spring-boot/04-validation.md) | |
| 5 | [Exception Handling](02-spring-boot/05-exception-handling.md) | ⭐ |
| 6 | [Spring Data JPA](02-spring-boot/06-spring-data-jpa.md) | ⭐ |
| 7 | [Spring Security](02-spring-boot/07-spring-security.md) | ⭐ |
| 8 | [Caching](02-spring-boot/08-caching.md) | |
| 9 | [Rate Limiter](02-spring-boot/09-rate-limiter.md) | |
| 10 | [Async & Messaging](02-spring-boot/10-async-messaging.md) | |
| 11 | [Mail & Notification](02-spring-boot/11-mail-notification.md) | |
| 12 | [File Handling](02-spring-boot/12-file-handling.md) | |
| 13 | [Testing](02-spring-boot/13-testing.md) | |
| 14 | [Logging & Monitoring](02-spring-boot/14-logging-monitoring.md) | |
| 15 | [Packaging & Container](02-spring-boot/15-packaging-container.md) | ⭐ |
| 16 | [CI/CD](02-spring-boot/16-ci-cd.md) | |
| 17 | [Deploy to Cloud](02-spring-boot/17-deploy-to-cloud.md) | |

## Cách học gợi ý

1. Học theo đúng thứ tự: mỗi bài dựa trên kiến thức bài trước.
2. Mỗi bài: đọc lý thuyết → gõ lại code mẫu (đừng copy) → làm bài tập → tự trả lời câu hỏi phỏng vấn.
3. Chủ đề ⭐ nên dành gấp đôi thời gian.
4. Môi trường đề xuất: **JDK 21 (LTS) trở lên**, IntelliJ IDEA, Maven/Gradle, Docker.
5. Giai đoạn 2: xây **một project xuyên suốt** (ví dụ: API quản lý thư viện sách / shop bán hàng) và thêm tính năng sau mỗi bài.
