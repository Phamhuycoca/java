# 🐇 RabbitMQ Roadmap: messaging tin cậy cho backend (C# + Java)

**Hiểu mô hình → Gửi không mất → Nhận không trùng → Lỗi có chỗ về → Vận hành được**

> ⭐ = must-know cho backend developer · 🔵 = biết là đủ · 🔴 = nâng cao / vận hành
>
> Mỗi bài có code **song song C# (.NET 10, RabbitMQ.Client 7.x) và Java (Java 21, Spring Boot 3 / Spring AMQP)**.
> Broker: **RabbitMQ 4.x** chạy bằng Docker. Ví dụ lấy từ miền **bookstore**: đặt hàng, giữ kho, thanh toán, gửi email, giao hàng.
>
> Nên học sau: [Spring bài 10: Async & Messaging](../02-spring-boot/10-async-messaging.md) hoặc [ASP.NET Core bài 11: Background & Messaging](../08-aspnet-core/11-background-messaging.md) (đã giới thiệu RabbitMQ mức "chạy được"), và [Docker Compose](../03-docker/07-docker-compose.md).

## Vì sao cần cả một chuyên đề?

Gửi và nhận một message trên RabbitMQ chỉ cần 20 dòng code. Cái khó nằm ở những câu hỏi mà 20 dòng đó bỏ qua:

- Broker restart thì message có mất không? Publisher biết message đã tới nơi chưa?
- Consumer chết giữa chừng thì sao? Message bị xử lý **hai lần** thì sao?
- Message lỗi mãi không xử lý được thì đi đâu? Retry thế nào để không làm nghẽn hàng đợi?
- Ghi DB xong rồi publish thất bại (dual write) thì dữ liệu lệch thế nào?
- Hàng đợi dồn 2 triệu message lúc 2 giờ sáng: theo dõi và xử lý ra sao?

Chuyên đề này trả lời từng câu, với code chạy được ở cả hai nhánh.

## Mỗi bài học theo 3 tầng

1. **Khái niệm & thử tay**: mô hình, sơ đồ, thử trên Management UI / CLI.
2. **Code C# và Java song song**: client thuần trước (để thấy cơ chế), rồi framework (Spring AMQP, hosted service).
3. **Áp dụng vào bookstore**: bài toán thật, lỗi thường gặp, câu hỏi phỏng vấn, bài tập.

```
Nền tảng     [1] Broker & AMQP⭐ → [2] Cài đặt & công cụ → [3] Exchange & routing⭐ → [4] Queue⭐
                                                                                         ↓
Tin cậy      [8] Mẫu messaging ← [7] Retry & DLX⭐ ← [6] Consumer tin cậy⭐ ← [5] Producer tin cậy⭐
                ↓
Ứng dụng     [9] Thiết kế message → [10] Spring AMQP⭐ → [11] .NET client & MassTransit⭐ → [12] Outbox & Inbox⭐
                                                                                         ↓
Nâng cao     [17] Case study🏆 ← [16] Vận hành & bảo mật🔴 ← [15] Cluster & HA🔴 ← [14] Streams🔵 ← [13] Kiểm thử
```

> 🚀 **Đường tắt cho người cần dùng ngay trong dự án:** 1 → 3 → 4 → 5 → 6 → 7 → 10 hoặc 11 → 12.

---

## Phần 1: Nền tảng

| # | Bài | Mức | Nội dung chính |
|---|-----|:---:|---|
| 1 | [Message broker & AMQP 0-9-1](01-broker-amqp-fundamentals.md) | ⭐ | Vì sao cần broker; producer / exchange / queue / consumer; connection vs channel; vhost; RabbitMQ vs Kafka nhìn nhanh; AMQP 0-9-1 vs AMQP 1.0 trong RabbitMQ 4 |
| 2 | [Cài đặt & công cụ](02-setup-tools.md) | | Docker Compose, Management UI, `rabbitmqctl`, `rabbitmqadmin`, definitions export/import, PerfTest |
| 3 | [Exchange & routing](03-exchanges-routing.md) | ⭐ | default, direct, fanout, topic, headers; binding & routing key; exchange-to-exchange; alternate exchange |
| 4 | [Queue](04-queues.md) | ⭐ | classic vs quorum vs stream; durable / exclusive / auto-delete; TTL, max-length, overflow; declare ở đâu (code hay hạ tầng) |

## Phần 2: Gửi và nhận tin cậy

| # | Bài | Mức | Nội dung chính |
|---|-----|:---:|---|
| 5 | [Producer tin cậy](05-reliable-publishing.md) | ⭐ | persistent message, publisher confirms, `mandatory` & returns, batch confirm, kết nối lại tự động |
| 6 | [Consumer tin cậy](06-reliable-consuming.md) | ⭐ | ack / nack / reject, prefetch (QoS), concurrency, at-least-once, consumer idempotent, thứ tự message |
| 7 | [Retry, Dead Letter & poison message](07-retry-dead-letter.md) | ⭐ | DLX, retry có delay (TTL + DLX), delivery-limit của quorum queue, parking lot, xử lý lại message chết |
| 8 | [Các mẫu messaging](08-messaging-patterns.md) | | work queue, publish/subscribe, routing, RPC (direct reply-to), competing consumers, priority queue |

## Phần 3: Đưa vào ứng dụng

| # | Bài | Mức | Nội dung chính |
|---|-----|:---:|---|
| 9 | [Thiết kế message & event](09-message-design.md) | | command vs event, schema & versioning, headers (message-id, correlation-id), JSON vs Avro/Protobuf, CloudEvents |
| 10 | [Spring Boot với Spring AMQP](10-spring-amqp.md) | ⭐ | `RabbitTemplate`, `@RabbitListener`, `Declarables`, message converter, retry interceptor, error handler, observability |
| 11 | [ASP.NET Core với RabbitMQ.Client & MassTransit](11-dotnet-client-masstransit.md) | ⭐ | RabbitMQ.Client 7 (async API), consumer trong `BackgroundService`, quản lý connection/channel; MassTransit: khi nào dùng, giấy phép |
| 12 | [Transactional Outbox & Inbox](12-outbox-inbox.md) | ⭐ | dual write, outbox table + relay, inbox / dedup để "exactly-once về hiệu quả", Debezium (CDC) sơ lược |
| 13 | [Kiểm thử](13-testing.md) | | Testcontainers (Java & .NET), test producer / consumer / DLX, contract test cho message |

## Phần 4: Nâng cao & vận hành

| # | Bài | Mức | Nội dung chính |
|---|-----|:---:|---|
| 14 | [RabbitMQ Streams](14-streams.md) | 🔵 | stream queue, offset, replay, super stream; so sánh với Kafka; khi nào dùng |
| 15 | [Cluster & High Availability](15-cluster-ha.md) | 🔴 | cluster, quorum queue (Raft), partition handling, Federation & Shovel, chạy trên Kubernetes (Cluster Operator) |
| 16 | [Vận hành, giám sát & bảo mật](16-operations-security.md) | 🔴 | Prometheus + Grafana, các metric cần cảnh báo, memory/disk alarm & flow control, user/permission/vhost, TLS, tuning |
| 17 | [Case study: luồng đặt hàng bookstore](17-case-study-bookstore.md) | 🏆 | ghép tất cả: đặt hàng → giữ kho → thanh toán → email → giao hàng; outbox, retry, DLQ, giám sát, sự cố và cách xử lý |

---

## RabbitMQ trong C# và Java: bảng tra nhanh

| Việc | C# (RabbitMQ.Client 7) | Java (Spring AMQP) |
|---|---|---|
| Kết nối | `ConnectionFactory.CreateConnectionAsync()` | `CachingConnectionFactory` (Spring Boot tự cấu hình) |
| Khai báo topology | `channel.ExchangeDeclareAsync`, `QueueDeclareAsync`, `QueueBindAsync` | Bean `Exchange`, `Queue`, `Binding` / `Declarables` + `RabbitAdmin` |
| Gửi | `channel.BasicPublishAsync` | `rabbitTemplate.convertAndSend` |
| Nhận | `AsyncEventingBasicConsumer` + `BasicConsumeAsync` | `@RabbitListener` |
| Ack thủ công | `channel.BasicAckAsync` / `BasicNackAsync` | `AcknowledgeMode.MANUAL` + `Channel.basicAck`, hoặc để container tự ack |
| Publisher confirms | `CreateChannelOptions(publisherConfirmationsEnabled: true, ...)` | `spring.rabbitmq.publisher-confirm-type=correlated` |
| Prefetch | `channel.BasicQosAsync(0, prefetch, false)` | `spring.rabbitmq.listener.simple.prefetch` |
| Framework cao hơn | MassTransit, Wolverine, NServiceBus | Spring Cloud Stream |

## Bài toán bookstore xuyên suốt

```
                         ┌──────────────── bookstore.events (topic) ────────────────┐
 OrderService ──publish──▶  order.placed     → inventory.order-placed  → InventoryService
   (outbox)               order.placed     → notification.order      → NotificationService (email)
                          order.paid       → shipping.order-paid     → ShippingService
                          order.*          → analytics.all           → AnalyticsService
                         └──────────────────────────────────────────────────────────┘
                                   lỗi quá số lần retry → *.dlq (dead letter) → cảnh báo + xử lý tay
```

Mỗi bài thêm một mảnh vào bức tranh này; bài 17 ghép lại thành một luồng hoàn chỉnh.

## Tài liệu tham khảo chung

- [RabbitMQ Documentation](https://www.rabbitmq.com/docs) · [RabbitMQ Tutorials](https://www.rabbitmq.com/tutorials)
- [AMQP 0-9-1 Model Explained](https://www.rabbitmq.com/tutorials/amqp-concepts)
- [Reliability Guide](https://www.rabbitmq.com/docs/reliability) · [Production Checklist](https://www.rabbitmq.com/docs/production-checklist)
- [Spring AMQP Reference](https://docs.spring.io/spring-amqp/reference/)
- [RabbitMQ .NET Client](https://www.rabbitmq.com/client-libraries/dotnet-api-guide)
- Gregor Hohpe, Bobby Woolf: *Enterprise Integration Patterns* (2003)
