# Lộ trình Backend: Java & C#/.NET → Docker → Kubernetes

Bộ tài liệu tự học cho backend engineer, gồm hai nhánh ngôn ngữ (**Java / Spring Boot** và **C# / ASP.NET Core**) cùng các phần hạ tầng dùng chung (Docker, Kubernetes, Database Index). Mỗi nhánh có nhiều giai đoạn, mỗi chủ đề là một bài riêng (lý thuyết, code mẫu, lỗi hay gặp, câu hỏi phỏng vấn, bài tập).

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
└── 03-docker/
    ├── ROADMAP.md                ← lộ trình Docker cơ bản → nâng cao (14 bài)
    ├── 01-container-docker-overview.md
    ├── ...
    └── 14-orchestration.md
└── 04-kubernetes/
    ├── ROADMAP.md                ← lộ trình Kubernetes cơ bản → nâng cao (16 bài)
    ├── 01-architecture-kubectl.md
    ├── ...
    └── 16-cloud-operator-mesh.md
└── 05-database-index/
    ├── ROADMAP.md                ← chuyên đề Index (11 bài)
    ├── 01-index-fundamentals.md
    ├── ...
    └── 11-case-study-postgres.md
└── 06-design-patterns/
    ├── ROADMAP.md                ← chuyên đề Design Pattern GoF, C# + Java (23 bài)
    ├── 01-singleton.md
    ├── ...
    └── 23-visitor.md
└── 07-csharp-core/
    ├── ROADMAP.md                ← lộ trình C# Core (14 bài + bài 3b SOLID)
    ├── 01-dotnet-platform.md
    ├── ...
    └── 14-performance-memory.md
└── 08-aspnet-core/
    ├── ROADMAP.md                ← lộ trình ASP.NET Core Backend (16 bài)
    ├── 01-aspnet-core-hosting.md
    ├── ...
    └── 16-deploy-cloud.md
└── 09-rabbitmq/
    ├── ROADMAP.md                ← chuyên đề RabbitMQ, C# + Java (17 bài)
    ├── 01-broker-amqp-fundamentals.md
    ├── ...
    └── 17-case-study-bookstore.md
└── 10-kafka/
    ├── ROADMAP.md                ← chuyên đề Kafka, C# + Java (17 bài)
    ├── 01-kafka-fundamentals.md
    ├── ...
    └── 17-case-study-bookstore.md
└── 11-ci-cd/
    ├── ROADMAP.md                ← chuyên đề CI/CD, C# + Java (16 bài)
    ├── 01-ci-cd-fundamentals.md
    ├── ...
    └── 16-case-study-bookstore.md
└── 12-redis/
    ├── ROADMAP.md                ← chuyên đề Redis, C# + Java (16 bài)
    ├── 01-redis-fundamentals.md
    ├── ...
    └── 16-case-study-bookstore.md
└── 13-git/
    ├── ROADMAP.md                ← chuyên đề Git, C# + Java (14 bài)
    ├── 01-git-fundamentals.md
    ├── ...
    └── 14-case-study-bookstore.md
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

## Giai đoạn 3: Docker cơ bản → nâng cao ([ROADMAP](03-docker/ROADMAP.md))

*Understand → Build → Compose → Secure → Ship*

| # | Bài | Cấp độ | Must-know |
|---|-----|--------|:---:|
| 1 | [Container & Docker](03-docker/01-container-docker-overview.md) | 🟢 Cơ bản | |
| 2 | [Image & Container CLI](03-docker/02-image-container-cli.md) | 🟢 Cơ bản | |
| 3 | [Dockerfile](03-docker/03-dockerfile.md) | 🟢 Cơ bản | ⭐ |
| 4 | [Volumes & Storage](03-docker/04-volumes-storage.md) | 🟢 Cơ bản | |
| 5 | [Networking](03-docker/05-networking.md) | 🟡 Trung cấp | ⭐ |
| 6 | [Image Optimization & Multi-stage](03-docker/06-image-optimization.md) | 🟡 Trung cấp | ⭐ |
| 7 | [Docker Compose](03-docker/07-docker-compose.md) | 🟡 Trung cấp | ⭐ |
| 8 | [Registry & Phân phối Image](03-docker/08-registry.md) | 🟡 Trung cấp | |
| 9 | [Config & Secrets](03-docker/09-config-secrets.md) | 🔴 Nâng cao | |
| 10 | [Logging, Monitoring & Debug](03-docker/10-logging-monitoring-debug.md) | 🔴 Nâng cao | |
| 11 | [Security](03-docker/11-security.md) | 🔴 Nâng cao | ⭐ |
| 12 | [Docker cho Java/Spring Boot](03-docker/12-docker-java-spring.md) | 🔴 Nâng cao | |
| 13 | [Buildx, Multi-platform & CI](03-docker/13-buildx-multiplatform-ci.md) | 🔴 Nâng cao | |
| 14 | [Orchestration: Swarm → Kubernetes](03-docker/14-orchestration.md) | 🔴 Nâng cao | |

> Có thể học Docker song song với giai đoạn 2. Bài 15–17 của Spring Boot (Packaging, CI/CD, Deploy) sẽ dễ hơn nhiều nếu đã học bài 1–7 của Docker.

## Giai đoạn 4: Kubernetes cơ bản → nâng cao ([ROADMAP](04-kubernetes/ROADMAP.md))

*Deploy → Scale → Secure → Operate*

| # | Bài | Cấp độ | Must-know |
|---|-----|--------|:---:|
| 1 | [Kiến trúc Kubernetes & kubectl](04-kubernetes/01-architecture-kubectl.md) | 🟢 Cơ bản | |
| 2 | [Pod](04-kubernetes/02-pod.md) | 🟢 Cơ bản | |
| 3 | [Deployment & Rolling Update](04-kubernetes/03-deployment.md) | 🟢 Cơ bản | ⭐ |
| 4 | [Service & DNS](04-kubernetes/04-service-dns.md) | 🟢 Cơ bản | ⭐ |
| 5 | [ConfigMap & Secret](04-kubernetes/05-configmap-secret.md) | 🟢 Cơ bản | |
| 6 | [Namespace, Label & Selector](04-kubernetes/06-namespace-label.md) | 🟢 Cơ bản | |
| 7 | [Storage: PV, PVC & StatefulSet](04-kubernetes/07-storage-statefulset.md) | 🟡 Trung cấp | |
| 8 | [Ingress & Gateway API](04-kubernetes/08-ingress-gateway.md) | 🟡 Trung cấp | ⭐ |
| 9 | [Probes, Resources & Autoscaling](04-kubernetes/09-probes-resources-autoscaling.md) | 🟡 Trung cấp | ⭐ |
| 10 | [Job, CronJob & DaemonSet](04-kubernetes/10-job-cronjob-daemonset.md) | 🟡 Trung cấp | |
| 11 | [Helm](04-kubernetes/11-helm.md) | 🟡 Trung cấp | ⭐ |
| 12 | [RBAC & Security](04-kubernetes/12-rbac-security.md) | 🟡 Trung cấp | ⭐ |
| 13 | [Observability](04-kubernetes/13-observability.md) | 🔴 Nâng cao | |
| 14 | [GitOps & CI/CD](04-kubernetes/14-gitops-cicd.md) | 🔴 Nâng cao | |
| 15 | [Vận hành cluster](04-kubernetes/15-cluster-operations.md) | 🔴 Nâng cao | |
| 16 | [Managed K8s, Operator & Service Mesh](04-kubernetes/16-cloud-operator-mesh.md) | 🔴 Nâng cao | |

> Developer: tối thiểu bài 1–12. DevOps/SRE: học trọn 1–16.

## Chuyên đề: Database Index ([ROADMAP](05-database-index/ROADMAP.md))

*Hiểu → Chọn đúng loại → Đọc plan → Tối ưu* · Minh họa trên PostgreSQL, so sánh với MySQL / SQL Server / Oracle.

> Nên học sau Java Core và **trước** Spring Data JPA (giai đoạn 2, bài 6).

| # | Bài | Must-know |
|---|-----|:---:|
| 1 | [Index là gì & DB đọc dữ liệu thế nào](05-database-index/01-index-fundamentals.md) | |
| 2 | [B-Tree Index](05-database-index/02-btree-index.md) | ⭐ |
| 3 | [Clustered vs Non-clustered](05-database-index/03-clustered-nonclustered.md) | |
| 4 | [Composite Index](05-database-index/04-composite-index.md) | ⭐ |
| 5 | [Covering Index & Index-Only Scan](05-database-index/05-covering-index.md) | |
| 6 | [Unique, Partial & Expression Index](05-database-index/06-unique-partial-expression.md) | |
| 7 | [Các loại index đặc biệt](05-database-index/07-special-index-types.md) | |
| 8 | [Đọc Execution Plan](05-database-index/08-execution-plan.md) | ⭐ |
| 9 | [Khi nào index bị bỏ qua](05-database-index/09-index-pitfalls.md) | ⭐ |
| 10 | [Chi phí & bảo trì index](05-database-index/10-index-maintenance.md) | |
| 11 | [Case study: tối ưu bookstore trên PostgreSQL](05-database-index/11-case-study-postgres.md) | 🏆 |

## Chuyên đề: Design Pattern ([ROADMAP](06-design-patterns/ROADMAP.md))

*Nhận ra vấn đề → Chọn pattern → Viết đúng → Biết khi nào KHÔNG dùng* · 23 pattern GoF, mỗi ví dụ có **C# và Java** song song, áp dụng vào miền bookstore.

> Nên học sau OOP và [SOLID](07-csharp-core/03b-solid.md), trước hoặc song song với Spring Boot / ASP.NET Core.

| # | Bài | Nhóm | Must-know |
|---|-----|------|:---:|
| 1 | [Singleton](06-design-patterns/01-singleton.md) | Creational |  |
| 2 | [Factory Method](06-design-patterns/02-factory-method.md) | Creational | ⭐ |
| 3 | [Abstract Factory](06-design-patterns/03-abstract-factory.md) | Creational |  |
| 4 | [Builder](06-design-patterns/04-builder.md) | Creational | ⭐ |
| 5 | [Prototype](06-design-patterns/05-prototype.md) | Creational |  |
| 6 | [Adapter](06-design-patterns/06-adapter.md) | Structural | ⭐ |
| 7 | [Bridge](06-design-patterns/07-bridge.md) | Structural |  |
| 8 | [Composite](06-design-patterns/08-composite.md) | Structural |  |
| 9 | [Decorator](06-design-patterns/09-decorator.md) | Structural | ⭐ |
| 10 | [Facade](06-design-patterns/10-facade.md) | Structural | ⭐ |
| 11 | [Flyweight](06-design-patterns/11-flyweight.md) | Structural |  |
| 12 | [Proxy](06-design-patterns/12-proxy.md) | Structural | ⭐ |
| 13 | [Chain of Responsibility](06-design-patterns/13-chain-of-responsibility.md) | Behavioral | ⭐ |
| 14 | [Command](06-design-patterns/14-command.md) | Behavioral |  |
| 15 | [Interpreter](06-design-patterns/15-interpreter.md) | Behavioral |  |
| 16 | [Iterator](06-design-patterns/16-iterator.md) | Behavioral |  |
| 17 | [Mediator](06-design-patterns/17-mediator.md) | Behavioral |  |
| 18 | [Memento](06-design-patterns/18-memento.md) | Behavioral |  |
| 19 | [Observer](06-design-patterns/19-observer.md) | Behavioral | ⭐ |
| 20 | [State](06-design-patterns/20-state.md) | Behavioral | ⭐ |
| 21 | [Strategy](06-design-patterns/21-strategy.md) | Behavioral | ⭐ |
| 22 | [Template Method](06-design-patterns/22-template-method.md) | Behavioral | ⭐ |
| 23 | [Visitor](06-design-patterns/23-visitor.md) | Behavioral |  |

## Nhánh C# — Giai đoạn C#-1: C# Core ([ROADMAP](07-csharp-core/ROADMAP.md))

*Learn • Practice • Build Better* · .NET 10 (LTS), C# 14. Không bắt buộc biết Java; người đã học Java xem bảng "Java → C# nhanh" trong ROADMAP.

| # | Bài | Cấp độ | Must-know |
|---|-----|--------|:---:|
| 1 | [.NET Platform & công cụ](07-csharp-core/01-dotnet-platform.md) | 🟢 Cơ bản | |
| 2 | [Cú pháp & hệ thống kiểu](07-csharp-core/02-syntax-types.md) | 🟢 Cơ bản | ⭐ |
| 3 | [OOP](07-csharp-core/03-oop.md) | 🟢 Cơ bản | ⭐ |
| 3b | [SOLID (C# + Java)](07-csharp-core/03b-solid.md) | 🟢 Cơ bản | ⭐ |
| 4 | [struct, record, enum](07-csharp-core/04-struct-record-enum.md) | 🟢 Cơ bản | |
| 5 | [String & Date/Time](07-csharp-core/05-string-datetime.md) | 🟢 Cơ bản | |
| 6 | [Exception](07-csharp-core/06-exception.md) | 🟡 Trung cấp | ⭐ |
| 7 | [Collections](07-csharp-core/07-collections.md) | 🟡 Trung cấp | ⭐ |
| 8 | [Generics](07-csharp-core/08-generics.md) | 🟡 Trung cấp | |
| 9 | [Delegate, Lambda & Event](07-csharp-core/09-delegate-lambda-event.md) | 🟡 Trung cấp | |
| 10 | [LINQ](07-csharp-core/10-linq.md) | 🟡 Trung cấp | ⭐ |
| 11 | [Nullable & Pattern Matching](07-csharp-core/11-nullable-pattern-matching.md) | 🔴 Nâng cao | ⭐ |
| 12 | [Async/Await & Task](07-csharp-core/12-async-await.md) | 🔴 Nâng cao | ⭐ |
| 13 | [Concurrency & Parallel](07-csharp-core/13-concurrency.md) | 🔴 Nâng cao | |
| 14 | [Hiệu năng & Bộ nhớ](07-csharp-core/14-performance-memory.md) | 🔴 Nâng cao | 🏆 |

## Nhánh C# — Giai đoạn C#-2: ASP.NET Core Backend ([ROADMAP](08-aspnet-core/ROADMAP.md))

*Learn → Build → Optimize → Deploy* · Xây một project xuyên suốt **BookstoreApi** (EF Core + PostgreSQL).

| # | Bài | Must-know |
|---|-----|:---:|
| 1 | [ASP.NET Core & Hosting](08-aspnet-core/01-aspnet-core-hosting.md) | ⭐ |
| 2 | [Dependency Injection](08-aspnet-core/02-dependency-injection.md) | ⭐ |
| 3 | [Web API: Minimal API & Controller](08-aspnet-core/03-web-api.md) | |
| 4 | [Validation](08-aspnet-core/04-validation.md) | |
| 5 | [Error Handling](08-aspnet-core/05-error-handling.md) | ⭐ |
| 6 | [EF Core](08-aspnet-core/06-ef-core.md) | ⭐ |
| 7 | [Data Access nâng cao](08-aspnet-core/07-data-access-advanced.md) | |
| 8 | [Authentication & Authorization](08-aspnet-core/08-auth.md) | ⭐ |
| 9 | [Caching & Rate Limiting](08-aspnet-core/09-caching-rate-limit.md) | |
| 10 | [HttpClient & Resilience](08-aspnet-core/10-httpclient-resilience.md) | ⭐ |
| 11 | [Background Jobs & Messaging](08-aspnet-core/11-background-messaging.md) | |
| 12 | [File & Email](08-aspnet-core/12-files-email.md) | |
| 13 | [Testing](08-aspnet-core/13-testing.md) | ⭐ |
| 14 | [Logging & Observability](08-aspnet-core/14-logging-observability.md) | |
| 15 | [Container & CI/CD](08-aspnet-core/15-container-cicd.md) | ⭐ |
| 16 | [Deploy to Cloud](08-aspnet-core/16-deploy-cloud.md) | 🏆 |

> Docker, Kubernetes và Database Index dùng chung cho cả hai nhánh. Bài 6 (EF Core) nên học sau chuyên đề Index; bài 15–16 dễ hơn nhiều nếu đã học Docker bài 1–7.

## Chuyên đề: RabbitMQ ([ROADMAP](09-rabbitmq/ROADMAP.md))

*Gửi tin cậy → Nhận tin cậy → Không mất, không trùng → Vận hành được* · RabbitMQ 4.x, mỗi ví dụ có **C# (RabbitMQ.Client 7, MassTransit) và Java (Spring AMQP)** song song, xây luồng đặt hàng bookstore.

> Nên học sau Spring Boot hoặc ASP.NET Core và Docker bài 1–7; bài 15–16 dùng thêm kiến thức Kubernetes.

| # | Bài | Must-know |
|---|-----|:---:|
| 1 | [Message broker & AMQP 0-9-1](09-rabbitmq/01-broker-amqp-fundamentals.md) | ⭐ |
| 2 | [Cài đặt & công cụ](09-rabbitmq/02-setup-tools.md) |  |
| 3 | [Exchange & routing](09-rabbitmq/03-exchanges-routing.md) | ⭐ |
| 4 | [Queue](09-rabbitmq/04-queues.md) | ⭐ |
| 5 | [Producer tin cậy](09-rabbitmq/05-reliable-publishing.md) | ⭐ |
| 6 | [Consumer tin cậy](09-rabbitmq/06-reliable-consuming.md) | ⭐ |
| 7 | [Retry, Dead Letter & poison message](09-rabbitmq/07-retry-dead-letter.md) | ⭐ |
| 8 | [Các mẫu messaging](09-rabbitmq/08-messaging-patterns.md) |  |
| 9 | [Thiết kế message & event](09-rabbitmq/09-message-design.md) |  |
| 10 | [Spring Boot với Spring AMQP](09-rabbitmq/10-spring-amqp.md) | ⭐ |
| 11 | [ASP.NET Core với RabbitMQ.Client & MassTransit](09-rabbitmq/11-dotnet-client-masstransit.md) | ⭐ |
| 12 | [Transactional Outbox & Inbox](09-rabbitmq/12-outbox-inbox.md) | ⭐ |
| 13 | [Kiểm thử](09-rabbitmq/13-testing.md) |  |
| 14 | [RabbitMQ Streams](09-rabbitmq/14-streams.md) | 🔵 |
| 15 | [Cluster & High Availability](09-rabbitmq/15-cluster-ha.md) | 🔴 |
| 16 | [Vận hành, giám sát & bảo mật](09-rabbitmq/16-operations-security.md) | 🔴 |
| 17 | [Case study: luồng đặt hàng bookstore](09-rabbitmq/17-case-study-bookstore.md) | 🏆 |

## Chuyên đề: Kafka ([ROADMAP](10-kafka/ROADMAP.md))

*Hiểu log → Chia partition đúng → Gửi không mất → Đọc không sót, không trùng → Vận hành được* · Kafka 4.x (KRaft), mỗi ví dụ có **C# (Confluent.Kafka) và Java (Spring Kafka)** song song, xây nền tảng sự kiện bookstore.

> Nên học sau Spring Boot hoặc ASP.NET Core và Docker bài 1–7. Không bắt buộc học RabbitMQ trước; bài 16 dùng thêm kiến thức Kubernetes.

| # | Bài | Must-know |
|---|-----|:---:|
| 1 | [Kafka & mô hình event log](10-kafka/01-kafka-fundamentals.md) | ⭐ |
| 2 | [Cài đặt & công cụ](10-kafka/02-setup-tools.md) |  |
| 3 | [Topic, partition & replication](10-kafka/03-topics-partitions-replication.md) | ⭐ |
| 4 | [Lưu trữ, retention & log compaction](10-kafka/04-storage-retention-compaction.md) |  |
| 5 | [Producer tin cậy](10-kafka/05-reliable-producer.md) | ⭐ |
| 6 | [Consumer & consumer group](10-kafka/06-consumer-groups.md) | ⭐ |
| 7 | [Xử lý lỗi, retry & dead letter topic](10-kafka/07-error-handling-retry-dlt.md) | ⭐ |
| 8 | [Exactly-once & transaction](10-kafka/08-exactly-once-transactions.md) | 🔴 |
| 9 | [Schema & thiết kế event](10-kafka/09-schema-event-design.md) | ⭐ |
| 10 | [Spring Boot với Spring Kafka](10-kafka/10-spring-kafka.md) | ⭐ |
| 11 | [ASP.NET Core với Confluent.Kafka](10-kafka/11-dotnet-confluent-kafka.md) | ⭐ |
| 12 | [Outbox, CDC & Kafka Connect](10-kafka/12-outbox-cdc-connect.md) | ⭐ |
| 13 | [Kiểm thử](10-kafka/13-testing.md) |  |
| 14 | [Kafka Streams & xử lý luồng](10-kafka/14-kafka-streams.md) | 🔵 |
| 15 | [Cluster, hiệu năng & tuning](10-kafka/15-cluster-performance.md) | 🔴 |
| 16 | [Vận hành, giám sát & bảo mật](10-kafka/16-operations-security.md) | 🔴 |
| 17 | [Case study: nền tảng sự kiện bookstore](10-kafka/17-case-study-bookstore.md) | 🏆 |

## Chuyên đề: CI/CD ([ROADMAP](11-ci-cd/ROADMAP.md))

*Tích hợp thường xuyên → Kiểm tra tự động → Build một lần → Deploy nhiều nơi → Quay lui nhanh* · GitHub Actions là công cụ chính, có bài so sánh GitLab CI và Jenkins; ví dụ cho cả **.NET và Java**, đưa bookstore từ deploy bằng tay tới nhiều lần mỗi ngày.

> Nên học sau Docker bài 1–8 và Spring Boot hoặc ASP.NET Core; bài 9–12 dùng thêm kiến thức Kubernetes.

| # | Bài | Must-know |
|---|-----|:---:|
| 1 | [CI/CD là gì, và để làm gì](11-ci-cd/01-ci-cd-fundamentals.md) | ⭐ |
| 2 | [Git & quy trình pull request](11-ci-cd/02-git-pull-request.md) | ⭐ |
| 3 | [GitHub Actions cốt lõi](11-ci-cd/03-github-actions-core.md) | ⭐ |
| 4 | [GitHub Actions nâng cao](11-ci-cd/04-github-actions-advanced.md) |  |
| 5 | [Build & test tự động](11-ci-cd/05-build-test.md) | ⭐ |
| 6 | [Quality gate](11-ci-cd/06-quality-gates.md) |  |
| 7 | [Artifact, phiên bản & phát hành](11-ci-cd/07-artifacts-versioning-release.md) | ⭐ |
| 8 | [Bảo mật pipeline](11-ci-cd/08-pipeline-security.md) | ⭐ |
| 9 | [Môi trường & deploy tự động](11-ci-cd/09-environments-deployment.md) | ⭐ |
| 10 | [Migration database trong CI/CD](11-ci-cd/10-database-migrations.md) | ⭐ |
| 11 | [Chiến lược triển khai](11-ci-cd/11-deployment-strategies.md) | ⭐ |
| 12 | [GitOps & quảng bá bản phát hành](11-ci-cd/12-gitops-promotion.md) | ⭐ |
| 13 | [GitLab CI & Jenkins](11-ci-cd/13-gitlab-jenkins.md) | 🔵 |
| 14 | [Monorepo & tốc độ pipeline](11-ci-cd/14-monorepo-performance.md) | 🔴 |
| 15 | [Đo lường & vận hành pipeline](11-ci-cd/15-metrics-operations.md) | 🔴 |
| 16 | [Case study: pipeline của bookstore](11-ci-cd/16-case-study-bookstore.md) | 🏆 |

## Chuyên đề: Redis ([ROADMAP](12-redis/ROADMAP.md))

*Cấu trúc dữ liệu → Cache → Script nguyên tử → Giới hạn tốc độ → Khóa → Vận hành* · Redis 8 (áp dụng được phần lớn cho Valkey); ví dụ cho cả **.NET (StackExchange.Redis) và Java (Spring Data Redis)**, xây dần tới một đợt flash sale của bookstore.

> Nên học sau Spring Boot hoặc ASP.NET Core và Docker cơ bản.

| # | Bài | Must-know |
|---|-----|:---:|
| 1 | [Redis là gì, và để làm gì](12-redis/01-redis-fundamentals.md) | ⭐ |
| 2 | [Cài đặt & công cụ](12-redis/02-setup-tools.md) |  |
| 3 | [Cấu trúc dữ liệu cốt lõi](12-redis/03-data-structures.md) | ⭐ |
| 4 | [Key, TTL & bộ nhớ](12-redis/04-keys-ttl-memory.md) | ⭐ |
| 5 | [Cache đúng cách](12-redis/05-caching-patterns.md) | ⭐ |
| 6 | [Pipeline, transaction & script](12-redis/06-pipeline-transaction-lua.md) | ⭐ |
| 7 | [Đếm & giới hạn tốc độ](12-redis/07-counters-rate-limiting.md) |  |
| 8 | [Khóa phân tán](12-redis/08-distributed-locks.md) | ⭐ |
| 9 | [Pub/Sub & Streams](12-redis/09-pubsub-streams.md) | ⭐ |
| 10 | [Cấu trúc đặc biệt](12-redis/10-special-structures.md) | 🔵 |
| 11 | [Spring Data Redis](12-redis/11-spring-data-redis.md) | ⭐ |
| 12 | [ASP.NET Core với StackExchange.Redis](12-redis/12-dotnet-stackexchange-redis.md) | ⭐ |
| 13 | [Persistence & sao lưu](12-redis/13-persistence-backup.md) | ⭐ |
| 14 | [Replication, Sentinel & Cluster](12-redis/14-replication-sentinel-cluster.md) | 🔴 |
| 15 | [Hiệu năng, giám sát & bảo mật](12-redis/15-performance-operations-security.md) | 🔴 |
| 16 | [Case study: flash sale bookstore](12-redis/16-case-study-bookstore.md) | 🏆 |

## Chuyên đề: Git ([ROADMAP](13-git/ROADMAP.md))

*Mô hình → Commit có chủ đích → Nhánh & xung đột → Hoàn tác an toàn → Điều tra → Bảo mật & repo lớn* · viết theo Git 2.98, phần lớn lệnh chạy từ 2.40; chỗ nào khác nhau thì có **cả .NET và Java**, kết thúc bằng một ngày năm sự cố của bookstore.

> Không cần học gì trước. Nên học **trước** mọi chuyên đề khác. Quy trình pull request của team nằm ở [CI/CD bài 2](11-ci-cd/02-git-pull-request.md).

| # | Bài | Must-know |
|---|-----|:---:|
| 1 | [Git là gì, và mô hình của nó](13-git/01-git-fundamentals.md) | ⭐ |
| 2 | [Cài đặt & cấu hình](13-git/02-setup-config.md) |  |
| 3 | [Commit có chủ đích](13-git/03-commits-staging.md) | ⭐ |
| 4 | [Bên trong Git](13-git/04-git-internals.md) | ⭐ |
| 5 | [Nhánh & merge](13-git/05-branch-merge.md) | ⭐ |
| 6 | [Xử lý xung đột](13-git/06-conflicts.md) | ⭐ |
| 7 | [Remote: fetch, pull, push](13-git/07-remotes.md) | ⭐ |
| 8 | [Rebase & lịch sử sạch](13-git/08-rebase-history.md) | ⭐ |
| 9 | [Hoàn tác & cứu dữ liệu](13-git/09-undo-recovery.md) | ⭐ |
| 10 | [Điều tra lịch sử](13-git/10-history-bisect.md) | ⭐ |
| 11 | [Công cụ hằng ngày](13-git/11-daily-tools.md) |  |
| 12 | [Bảo mật](13-git/12-security.md) | 🔴 |
| 13 | [Repo lớn, submodule & LFS](13-git/13-large-repos.md) | 🔴 |
| 14 | [Case study: một ngày tệ hại của bookstore](13-git/14-case-study-bookstore.md) | 🏆 |

## Cách học gợi ý

1. Học theo đúng thứ tự: mỗi bài dựa trên kiến thức bài trước.
2. Mỗi bài: đọc lý thuyết → gõ lại code mẫu (đừng copy) → làm bài tập → tự trả lời câu hỏi phỏng vấn.
3. Chủ đề ⭐ nên dành gấp đôi thời gian.
4. Môi trường đề xuất:
   - Nhánh Java: **JDK 21 (LTS) trở lên**, IntelliJ IDEA, Maven/Gradle, Docker.
   - Nhánh C#: **.NET SDK 10 (LTS)**, Rider / Visual Studio / VS Code + C# Dev Kit, Docker.
5. Giai đoạn 2 (Spring Boot) và C#-2 (ASP.NET Core): xây **một project xuyên suốt** (ví dụ: API quản lý thư viện sách / shop bán hàng) và thêm tính năng sau mỗi bài.
