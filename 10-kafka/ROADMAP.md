# 🪵 Kafka Roadmap: event streaming cho backend (C# + Java)

**Hiểu log → Chia partition đúng → Gửi không mất → Đọc không sót, không trùng → Xử lý luồng → Vận hành được**

> ⭐ = must-know cho backend developer · 🔵 = biết là đủ · 🔴 = nâng cao / vận hành
>
> Mỗi bài có code **song song C# (.NET 10, Confluent.Kafka 2.x) và Java (Java 21, Spring Boot 3 / Spring for Apache Kafka)**.
> Broker: **Apache Kafka 4.x ở chế độ KRaft** (không còn ZooKeeper), chạy bằng Docker. Ví dụ lấy từ miền **bookstore**: đơn hàng, thanh toán, kho, catalog, phân tích doanh thu.
>
> Nên học sau: [RabbitMQ bài 1](../09-rabbitmq/01-broker-amqp-fundamentals.md) (khái niệm broker, so sánh nhanh RabbitMQ vs Kafka) hoặc ít nhất [Spring bài 10](../02-spring-boot/10-async-messaging.md) / [ASP.NET Core bài 11](../08-aspnet-core/11-background-messaging.md), và [Docker Compose](../03-docker/07-docker-compose.md). Không bắt buộc học RabbitMQ trước, nhưng nhiều bài có mục "☕ So với RabbitMQ" để người đã biết RabbitMQ học nhanh hơn.

## Vì sao cần cả một chuyên đề?

`KafkaTemplate.send(...)` và `@KafkaListener` chạy được sau 15 phút. Những câu hỏi khó nằm phía sau:

- Topic nên có bao nhiêu partition? Chọn **key** thế nào để giữ thứ tự mà không bị một partition "nóng"?
- `acks=all` có đủ để không mất dữ liệu không? `min.insync.replicas` để làm gì?
- Consumer commit offset lúc nào để không **mất** message, và vì sao vẫn có thể xử lý **trùng**?
- Một message lỗi làm cả partition đứng lại: retry và dead letter topic thiết kế ra sao?
- "Exactly-once" của Kafka thật sự đảm bảo điều gì, và không đảm bảo điều gì?
- Đổi schema của event mà không làm vỡ 6 service đang đọc topic?
- Consumer lag tăng lên 3 triệu lúc 2 giờ sáng: đọc metric nào, xử lý thế nào?

Chuyên đề này trả lời từng câu, ở cả hai nhánh C# và Java.

## Mỗi bài học theo 3 tầng

1. **Khái niệm & thử tay**: mô hình, sơ đồ, thử bằng CLI và Kafka UI.
2. **Code C# và Java song song**: client thuần trước (Confluent.Kafka, Kafka Java client) để thấy cơ chế, rồi framework (Spring Kafka, hosted service).
3. **Áp dụng vào bookstore**: bài toán thật, lỗi thường gặp, câu hỏi phỏng vấn, bài tập.

```
Nền tảng     [1] Kafka & event log⭐ → [2] Cài đặt & công cụ → [3] Topic, partition & replication⭐ → [4] Lưu trữ, retention & compaction
                                                                                                          ↓
Gửi & nhận   [8] Exactly-once & transaction🔴 ← [7] Lỗi, retry & DLT⭐ ← [6] Consumer & consumer group⭐ ← [5] Producer tin cậy⭐
                ↓
Ứng dụng     [9] Schema & thiết kế event⭐ → [10] Spring Kafka⭐ → [11] .NET với Confluent.Kafka⭐ → [12] Outbox, CDC & Kafka Connect⭐
                                                                                                          ↓
Nâng cao     [17] Case study🏆 ← [16] Vận hành & bảo mật🔴 ← [15] Cluster, hiệu năng & tuning🔴 ← [14] Kafka Streams🔵 ← [13] Kiểm thử
```

> 🚀 **Đường tắt cho người cần dùng ngay trong dự án:** 1 → 3 → 5 → 6 → 7 → 9 → 10 hoặc 11 → 12.

---

## Phần 1: Nền tảng

| # | Bài | Mức | Nội dung chính |
|---|-----|:---:|---|
| 1 | [Kafka & mô hình event log](01-kafka-fundamentals.md) | ⭐ | Log bất biến chỉ ghi nối; topic / partition / offset; broker, controller (KRaft); producer, consumer, consumer group; Kafka vs RabbitMQ chi tiết; khi nào **không** nên dùng Kafka |
| 2 | [Cài đặt & công cụ](02-setup-tools.md) | | Docker Compose KRaft (1 node và 3 node), `kafka-topics.sh` / `kafka-console-*` / `kafka-consumer-groups.sh`, kcat, Kafka UI, cấu hình client chung cho C# và Java |
| 3 | [Topic, partition & replication](03-topics-partitions-replication.md) | ⭐ | Key → partition, thứ tự theo partition, chọn số partition, hot partition; leader / follower, ISR, `replication.factor`, `min.insync.replicas`, unclean leader election |
| 4 | [Lưu trữ, retention & log compaction](04-storage-retention-compaction.md) | | Segment, index, page cache; retention theo thời gian/dung lượng; compacted topic và tombstone; dùng topic như bảng trạng thái; tiered storage sơ lược |

## Phần 2: Gửi và nhận tin cậy

| # | Bài | Mức | Nội dung chính |
|---|-----|:---:|---|
| 5 | [Producer tin cậy](05-reliable-producer.md) | ⭐ | `acks`, retries, `delivery.timeout.ms`, idempotent producer, batching (`linger.ms`, `batch.size`), compression, partitioner, callback / delivery report, xử lý lỗi gửi |
| 6 | [Consumer & consumer group](06-consumer-groups.md) | ⭐ | Poll loop, partition assignment, rebalance (eager, cooperative, giao thức mới của Kafka 4), static membership; commit offset (auto, sync, async, sau khi xử lý); at-least-once, idempotency; `max.poll.interval.ms`; share group (queue trên Kafka) sơ lược |
| 7 | [Xử lý lỗi, retry & dead letter topic](07-error-handling-retry-dlt.md) | ⭐ | Lỗi tạm thời vs vĩnh viễn, poison pill, lỗi deserialize; blocking retry vs non-blocking retry topic; DLT; giữ thứ tự khi retry; xử lý lại message từ DLT |
| 8 | [Exactly-once & transaction](08-exactly-once-transactions.md) | 🔴 | Idempotent producer vs transactional producer, `transactional.id`, `isolation.level=read_committed`, consume-transform-produce; giới hạn của EOS khi có DB/API bên ngoài |

## Phần 3: Ứng dụng

| # | Bài | Mức | Nội dung chính |
|---|-----|:---:|---|
| 9 | [Schema & thiết kế event](09-schema-event-design.md) | ⭐ | Event vs command trên Kafka, đặt tên topic, chọn key; JSON vs Avro vs Protobuf; Schema Registry, compatibility (backward / forward / full); tiến hóa schema; CloudEvents, header |
| 10 | [Spring Boot với Spring Kafka](10-spring-kafka.md) | ⭐ | `KafkaTemplate`, `@KafkaListener`, container factory, concurrency, `AckMode`, `DefaultErrorHandler`, `@RetryableTopic`, batch listener, observability, `@EmbeddedKafka` |
| 11 | [ASP.NET Core với Confluent.Kafka](11-dotnet-confluent-kafka.md) | ⭐ | `IProducer` / `IConsumer`, delivery report, consumer trong `BackgroundService`, `StoreOffset` + commit, serializer với Schema Registry, health check, OpenTelemetry; MassTransit Rider / KafkaFlow: khi nào dùng |
| 12 | [Outbox, CDC & Kafka Connect](12-outbox-cdc-connect.md) | ⭐ | Dual write, outbox + relay, **Debezium** đọc WAL của PostgreSQL, outbox event router; Kafka Connect: source / sink connector, SMT, chạy và giám sát connector; inbox phía consumer |

## Phần 4: Nâng cao & vận hành

| # | Bài | Mức | Nội dung chính |
|---|-----|:---:|---|
| 13 | [Kiểm thử](13-testing.md) | | Testcontainers (Java & .NET), `@EmbeddedKafka`, test producer / consumer / retry / DLT, contract test với Schema Registry, test thứ tự và trùng lặp |
| 14 | [Kafka Streams & xử lý luồng](14-kafka-streams.md) | 🔵 | KStream vs KTable, stateless / stateful, windowing, join, state store; ví dụ doanh thu theo phút; so sánh nhanh với Flink, ksqlDB; lựa chọn cho nhánh .NET |
| 15 | [Cluster, hiệu năng & tuning](15-cluster-performance.md) | 🔴 | KRaft controller quorum, rack awareness, sizing broker và partition, reassign partition, tuning producer / consumer / broker, tiered storage, nâng cấp cluster, MirrorMaker 2 |
| 16 | [Vận hành, giám sát & bảo mật](16-operations-security.md) | 🔴 | **Consumer lag**, metric JMX / Prometheus, cảnh báo, runbook; SASL (SCRAM, OAUTHBEARER), TLS / mTLS, ACL, quota; chạy trên Kubernetes với Strimzi; managed Kafka (Confluent Cloud, MSK, Event Hubs) |
| 17 | [Case study: nền tảng sự kiện bookstore](17-case-study-bookstore.md) | 🏆 | Ghép tất cả: đơn hàng → giữ kho → thanh toán → vận chuyển qua Kafka; outbox + Debezium; retry / DLT; Kafka Streams cho doanh thu thời gian thực; replay để dựng lại read model; sự cố và cách xử lý |

---

## Kafka trong C# và Java: bảng tra nhanh

| Việc | C# (Confluent.Kafka) | Java (Spring Kafka) |
|---|---|---|
| Cấu hình | `ProducerConfig`, `ConsumerConfig` (`BootstrapServers`, `GroupId`...) | `spring.kafka.*` trong `application.yml` |
| Tạo topic | `IAdminClient.CreateTopicsAsync` | Bean `NewTopic` / `TopicBuilder` + `KafkaAdmin` |
| Gửi | `producer.ProduceAsync(topic, new Message<K, V> { Key, Value })` | `kafkaTemplate.send(topic, key, value)` (trả `CompletableFuture`) |
| Nhận | Vòng lặp `consumer.Consume(ct)` trong `BackgroundService` | `@KafkaListener(topics = ..., groupId = ...)` |
| Commit offset | `EnableAutoOffsetStore = false` + `StoreOffset` (+ auto commit) hoặc `Commit` | `AckMode` (`RECORD`, `BATCH`, `MANUAL_IMMEDIATE`...) + `Acknowledgment` |
| Producer an toàn | `Acks = Acks.All`, `EnableIdempotence = true` | `acks: all`, `enable.idempotence: true` (mặc định từ Kafka 3.0) |
| Retry & DLT | Tự viết (retry topic + DLT), hoặc KafkaFlow / MassTransit Rider | `DefaultErrorHandler` + `DeadLetterPublishingRecoverer`, `@RetryableTopic` |
| Transaction | `InitTransactions`, `BeginTransaction`, `SendOffsetsToTransaction`, `CommitTransaction` | `transaction-id-prefix` + `@Transactional` / `KafkaTemplate.executeInTransaction` |
| Schema Registry | `Confluent.SchemaRegistry.Serdes.*` | `KafkaAvroSerializer` / `KafkaProtobufSerializer` (Confluent) |
| Xử lý luồng | Không có Kafka Streams chính thức (Streamiz là thư viện cộng đồng) | Kafka Streams (`StreamsBuilder`, `@EnableKafkaStreams`) |

## Bài toán bookstore xuyên suốt

```
 OrderService ──(outbox + Debezium)──▶ sales.order-events        key = orderId ──▶ payment-service, inventory-service,
                                                                                   notification-service, analytics (Streams)
 PaymentService ─────────────────────▶ payment.payment-events    key = orderId ──▶ order-service, notification-service
 InventoryService ───────────────────▶ inventory.stock-events    key = bookId  ──▶ catalog-service, analytics
 CatalogService ─────────────────────▶ catalog.books (compacted) key = bookId  ──▶ search-service, recommendation (bảng trạng thái)
 Analytics (Kafka Streams) ──────────▶ analytics.revenue-per-minute             ──▶ dashboard

 Lỗi: <topic>.<group>.retry-10s / retry-1m ──▶ <topic>.<group>.dlt ──▶ cảnh báo + xử lý lại
```

Mỗi bài thêm một mảnh vào bức tranh này; bài 17 ghép lại thành một nền tảng sự kiện hoàn chỉnh.

## RabbitMQ hay Kafka? (tóm tắt, chi tiết ở bài 1)

| | RabbitMQ | Kafka |
|---|---|---|
| Mô hình | Hàng đợi: message bị xóa khi consumer ack | Log: message được **giữ lại** theo retention, nhiều consumer group đọc độc lập |
| Định tuyến | Exchange, binding, routing key rất linh hoạt | Theo topic + key → partition; lọc phía consumer |
| Thứ tự | Theo queue (một consumer) | Theo partition |
| Đọc lại lịch sử | Hạn chế (stream của RabbitMQ) | Tự nhiên: reset offset, replay |
| Retry / DLQ | Có sẵn trong broker (DLX, TTL, delivery-limit) | Ứng dụng tự xây (retry topic, DLT) |
| Thông lượng | Cao | Rất cao, mở rộng theo partition |
| Hợp với | Command, work queue, routing phức tạp, RPC | Event streaming, nhiều consumer độc lập, CDC, analytics, replay |

Nhiều hệ thống dùng **cả hai**: RabbitMQ cho command và tác vụ nền, Kafka cho luồng sự kiện nghiệp vụ và dữ liệu.

## Tài liệu tham khảo chung

- [Apache Kafka Documentation](https://kafka.apache.org/documentation/) · [Kafka Quickstart](https://kafka.apache.org/quickstart)
- [Confluent Developer: Kafka courses](https://developer.confluent.io/courses/)
- [Spring for Apache Kafka Reference](https://docs.spring.io/spring-kafka/reference/)
- [Confluent.Kafka (.NET client)](https://github.com/confluentinc/confluent-kafka-dotnet) · [docs](https://docs.confluent.io/kafka-clients/dotnet/current/overview.html)
- Gwen Shapira, Todd Palino, Rajini Sivaram, Krit Petty: *Kafka: The Definitive Guide*, 2nd ed. (O'Reilly, 2021)
- Martin Kleppmann: *Designing Data-Intensive Applications* (O'Reilly, 2017), chương 11 (Stream Processing)
- Jay Kreps: [The Log: What every software engineer should know about real-time data's unifying abstraction](https://engineering.linkedin.com/distributed-systems/log-what-every-software-engineer-should-know-about-real-time-datas-unifying)
