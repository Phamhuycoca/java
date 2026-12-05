# Bài 11: Mail & Notification

> Giai đoạn 2: Spring Boot Backend · [← Bài trước](10-async-messaging.md) · [Roadmap](ROADMAP.md) · [Bài sau →](12-file-handling.md)

> **Project xuyên suốt – BookStore API:** gửi email chào mừng khi đăng ký, email xác nhận đơn hàng (HTML đẹp, có bảng sản phẩm), và thông báo **realtime** cho trang admin khi có đơn mới, cho khách khi trạng thái đơn thay đổi.

## 🎯 Mục tiêu

- Gửi email text, HTML, có file đính kèm và ảnh inline bằng `JavaMailSender`.
- Dựng nội dung email bằng **Thymeleaf template** thay vì nối chuỗi HTML.
- Đẩy thông báo realtime tới trình duyệt bằng **WebSocket (STOMP)** và **SSE (`SseEmitter`)**; biết khi nào chọn cái nào.
- Kết hợp với `@Async` / event ở [Bài 10](10-async-messaging.md) để không làm chậm request.

## 🧰 Chuẩn bị

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-mail</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-thymeleaf</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-websocket</artifactId>
</dependency>
```

SMTP giả lập để test local (không gửi mail thật) — **Mailpit**: giao diện web xem mail tại `http://localhost:8025`.

```bash
docker run -d --name mailpit -p 1025:1025 -p 8025:8025 axllent/mailpit
```

## 📚 Lý thuyết

### JavaMailSender

**Là gì:** interface của Spring bọc Jakarta Mail. Khi có `spring-boot-starter-mail` và thuộc tính `spring.mail.host`, Spring Boot tự tạo bean `JavaMailSender`.

**Khi nào dùng:** email giao dịch (transactional) — xác nhận đăng ký, quên mật khẩu, hoá đơn. Với email marketing số lượng lớn nên dùng dịch vụ chuyên dụng (SES, SendGrid, Mailgun...) qua SMTP hoặc API của họ.

#### Cấu hình

```yaml
# application-dev.yml → Mailpit
spring:
  mail:
    host: localhost
    port: 1025

---
# application-prod.yml → SMTP thật (ví dụ Gmail App Password / Amazon SES / SendGrid)
spring:
  mail:
    host: ${MAIL_HOST}
    port: 587
    username: ${MAIL_USERNAME}
    password: ${MAIL_PASSWORD}       # KHÔNG commit mật khẩu, dùng biến môi trường
    default-encoding: UTF-8
    properties:
      mail.smtp.auth: true
      mail.smtp.starttls.enable: true
      mail.smtp.connectiontimeout: 5000
      mail.smtp.timeout: 5000
      mail.smtp.writetimeout: 5000

bookstore:
  mail:
    from: "BookStore <no-reply@bookstore.example.com>"
```

> Luôn đặt timeout: mặc định Jakarta Mail có thể chờ vô hạn khi SMTP treo.

| Cổng | Kiểu bảo mật |
|------|--------------|
| 25 | Không mã hoá (thường bị cloud chặn outbound) |
| 465 | SMTPS – TLS ngay từ đầu (`mail.smtp.ssl.enable: true`) |
| 587 | STARTTLS – nâng cấp lên TLS (khuyên dùng) |

#### Email text đơn giản

```java
@Service
@RequiredArgsConstructor
public class SimpleMailService {

    private final JavaMailSender mailSender;

    @Value("${bookstore.mail.from}")
    private String from;

    public void sendWelcome(String to, String fullName) {
        SimpleMailMessage msg = new SimpleMailMessage();
        msg.setFrom(from);
        msg.setTo(to);
        msg.setSubject("Chào mừng đến với BookStore");
        msg.setText("Xin chào " + fullName + ",\nCảm ơn bạn đã đăng ký tài khoản.");
        mailSender.send(msg);
    }
}
```

#### Email HTML + đính kèm + ảnh inline

```java
public void sendInvoice(String to, String html, byte[] pdf, Long orderId) {
    try {
        MimeMessage mime = mailSender.createMimeMessage();
        // multipart = true để có thể đính kèm; encoding UTF-8 cho tiếng Việt
        MimeMessageHelper helper = new MimeMessageHelper(mime, true, "UTF-8");
        helper.setFrom(from);
        helper.setTo(to);
        helper.setSubject("Hoá đơn đơn hàng #" + orderId);
        helper.setText(html, true);                                   // true = HTML
        helper.addAttachment("invoice-" + orderId + ".pdf",
                new ByteArrayResource(pdf), "application/pdf");
        helper.addInline("logo", new ClassPathResource("static/img/logo.png")); // <img src="cid:logo">
        mailSender.send(mime);
    } catch (MessagingException e) {
        throw new MailPreparationException("Không tạo được email", e);
    }
}
```

> Với `addInline`, phải gọi `setText(...)` **trước** khi thêm inline resource.

`JavaMailSender.send` ném `MailException` (unchecked): `MailAuthenticationException`, `MailSendException`...

### Thymeleaf Template cho email

**Tại sao:** nối chuỗi HTML trong Java khó đọc, dễ lỗi XSS, khó cho designer sửa. Thymeleaf cho phép viết file `.html` thuần có biến, vòng lặp, điều kiện, i18n.

Spring Boot tự cấu hình `SpringTemplateEngine` đọc template trong `src/main/resources/templates/`.

`src/main/resources/templates/mail/order-confirmation.html`:

```html
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org" lang="vi">
<head>
    <meta charset="UTF-8">
    <title>Xác nhận đơn hàng</title>
</head>
<body style="font-family: Arial, sans-serif; color: #333;">
<img src="cid:logo" alt="BookStore" width="120">
<h2>Xin chào <span th:text="${customerName}">Khách hàng</span>,</h2>
<p>Đơn hàng <strong th:text="'#' + ${order.id}">#1</strong> đã được đặt thành công
   lúc <span th:text="${#temporals.format(order.createdAt, 'dd/MM/yyyy HH:mm')}">01/01/2025</span>.</p>

<table style="border-collapse: collapse; width: 100%;" border="1" cellpadding="6">
    <thead>
    <tr><th>Sách</th><th>SL</th><th>Đơn giá</th></tr>
    </thead>
    <tbody>
    <tr th:each="item : ${order.items}">
        <td th:text="${item.title}">Clean Code</td>
        <td th:text="${item.quantity}">1</td>
        <td th:text="${#numbers.formatDecimal(item.price, 0, 'POINT', 0, 'COMMA')} + ' ₫'">100.000 ₫</td>
    </tr>
    </tbody>
</table>

<p th:if="${order.note != null}" th:text="'Ghi chú: ' + ${order.note}"></p>
<p><a th:href="${trackingUrl}" style="background:#2d6cdf;color:#fff;padding:10px 16px;text-decoration:none;">
    Theo dõi đơn hàng</a></p>
</body>
</html>
```

Dịch vụ dựng và gửi email:

```java
@Service
@RequiredArgsConstructor
@Slf4j
public class MailService {

    private final JavaMailSender mailSender;
    private final SpringTemplateEngine templateEngine;

    @Value("${bookstore.mail.from}")
    private String from;

    @Value("${bookstore.frontend-url}")
    private String frontendUrl;

    @Async("mailExecutor")
    public void sendOrderConfirmation(OrderMailModel order, String to, String customerName) {
        Context ctx = new Context(Locale.forLanguageTag("vi-VN"));
        ctx.setVariable("order", order);
        ctx.setVariable("customerName", customerName);
        ctx.setVariable("trackingUrl", frontendUrl + "/orders/" + order.id());

        String html = templateEngine.process("mail/order-confirmation", ctx);

        try {
            MimeMessage mime = mailSender.createMimeMessage();
            MimeMessageHelper helper = new MimeMessageHelper(mime, true, "UTF-8");
            helper.setFrom(from);
            helper.setTo(to);
            helper.setSubject("[BookStore] Xác nhận đơn hàng #" + order.id());
            helper.setText(html, true);
            helper.addInline("logo", new ClassPathResource("static/img/logo.png"));
            mailSender.send(mime);
            log.info("Đã gửi email xác nhận đơn {}", order.id());
        } catch (MessagingException | MailException e) {
            log.error("Gửi email đơn {} thất bại", order.id(), e);
            // tuỳ yêu cầu: lưu vào bảng mail_outbox để retry
        }
    }
}
```

`OrderMailModel` là record DTO (không truyền entity JPA sang thread async):

```java
public record OrderMailModel(Long id, LocalDateTime createdAt, String note, List<Item> items) {
    public record Item(String title, int quantity, BigDecimal price) {}
}
```

Mẹo:
- Email client (Gmail, Outlook) hỗ trợ CSS rất hạn chế → dùng **inline style** và layout bằng `<table>`.
- Biến `th:text` tự escape HTML → an toàn trước XSS; tránh `th:utext` với dữ liệu người dùng.
- i18n: tạo `messages.properties`, `messages_vi.properties` và dùng `#{mail.greeting}` trong template.
- Nếu app là REST thuần, có thể đặt `spring.thymeleaf.check-template-location: false` để tắt cảnh báo khi thiếu thư mục.

### WebSocket (STOMP) / SSE (SseEmitter)

#### Tại sao cần realtime?

HTTP thông thường là client hỏi – server trả lời. Để server **chủ động đẩy** dữ liệu (đơn mới, trạng thái giao hàng), có các lựa chọn:

| Kỹ thuật | Hướng | Giao thức | Ưu điểm | Nhược điểm |
|---------|-------|----------|---------|-----------|
| Polling | Client hỏi định kỳ | HTTP | Đơn giản | Tốn tài nguyên, trễ |
| SSE | Server → Client | HTTP (text/event-stream) | Đơn giản, tự reconnect, qua proxy dễ | Một chiều, chỉ text |
| WebSocket | Hai chiều | WS (upgrade từ HTTP) | Hai chiều, độ trễ thấp | Phức tạp hơn, cần cấu hình proxy |

```
SSE:        Browser ──GET /api/notifications/stream──▶ Server
                    ◀── event: order-status, data: {...} ──
                    ◀── event: order-status, data: {...} ──   (kết nối giữ mở)

WebSocket:  Browser ⇄ Server  (STOMP frames: CONNECT, SUBSCRIBE /topic/orders, SEND /app/chat ...)
```

#### WebSocket với STOMP

**STOMP** là giao thức messaging dạng text chạy trên WebSocket, cho phép mô hình publish/subscribe theo "destination" (`/topic/...`, `/queue/...`). Spring cung cấp message broker đơn giản in-memory hoặc relay ra RabbitMQ/ActiveMQ.

```java
@Configuration
@EnableWebSocketMessageBroker
public class WebSocketConfig implements WebSocketMessageBrokerConfigurer {

    @Override
    public void registerStompEndpoints(StompEndpointRegistry registry) {
        registry.addEndpoint("/ws")
                .setAllowedOriginPatterns("https://*.bookstore.example.com", "http://localhost:5173");
    }

    @Override
    public void configureMessageBroker(MessageBrokerRegistry registry) {
        registry.enableSimpleBroker("/topic", "/queue");   // broker in-memory
        registry.setApplicationDestinationPrefixes("/app"); // client gửi lên @MessageMapping
        registry.setUserDestinationPrefix("/user");         // gửi riêng cho từng user
    }
}
```

Đẩy thông báo từ server (ví dụ khi có đơn mới, dùng event ở Bài 10):

```java
@Component
@RequiredArgsConstructor
public class RealtimeNotifier {

    private final SimpMessagingTemplate messaging;

    @TransactionalEventListener
    public void onOrderPlaced(OrderPlaced e) {
        // broadcast cho mọi admin đang subscribe /topic/admin/orders
        messaging.convertAndSend("/topic/admin/orders",
                Map.of("orderId", e.orderId(), "message", "Có đơn hàng mới"));
    }

    public void notifyCustomer(String username, OrderStatusChanged e) {
        // client subscribe "/user/queue/notifications"; cần user đã xác thực (Principal)
        messaging.convertAndSendToUser(username, "/queue/notifications", e);
    }
}
```

Nhận message từ client (ví dụ chat hỗ trợ):

```java
@Controller
public class SupportChatController {

    @MessageMapping("/support.send")            // client SEND tới /app/support.send
    @SendTo("/topic/support")                   // kết quả broadcast tới subscriber
    public ChatMessage send(@Payload ChatMessage msg, Principal principal) {
        return new ChatMessage(principal.getName(), msg.content(), Instant.now());
    }
}
```

Client JavaScript với thư viện `@stomp/stompjs`:

```javascript
import { Client } from '@stomp/stompjs';

const client = new Client({
  brokerURL: 'ws://localhost:8080/ws',
  connectHeaders: { Authorization: `Bearer ${accessToken}` },
  reconnectDelay: 5000,
  onConnect: () => {
    client.subscribe('/topic/admin/orders', (frame) => {
      const data = JSON.parse(frame.body);
      console.log('Đơn mới', data.orderId);
    });
    client.subscribe('/user/queue/notifications', (frame) => console.log(frame.body));
  },
});
client.activate();

// gửi message
client.publish({ destination: '/app/support.send', body: JSON.stringify({ content: 'Xin chào' }) });
```

Lưu ý:
- **Xác thực**: header `Authorization` trong frame CONNECT không tự được Spring Security đọc. Cần một `ChannelInterceptor` (đăng ký qua `configureClientInboundChannel`) để parse JWT ở lệnh `CONNECT` và gọi `accessor.setUser(authentication)`.
- **Scale nhiều instance**: simple broker nằm trong RAM của từng instance → client nối instance A không nhận message phát ở instance B. Dùng `enableStompBrokerRelay(...)` tới RabbitMQ (STOMP plugin) hoặc phát qua Redis pub/sub.
- **Reverse proxy** (Nginx) phải chuyển tiếp header `Upgrade`/`Connection` (xem [Bài 17](17-deploy-to-cloud.md)).

#### SSE với SseEmitter

**Khi nào dùng:** chỉ cần server đẩy xuống (trạng thái đơn, tiến độ xuất báo cáo, thông báo). Đơn giản hơn WebSocket nhiều.

```java
@RestController
@RequestMapping("/api/notifications")
@RequiredArgsConstructor
public class NotificationStreamController {

    private final SseRegistry registry;

    @GetMapping(path = "/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public SseEmitter stream(@AuthenticationPrincipal Jwt jwt) {
        return registry.register(jwt.getSubject());
    }
}
```

```java
@Component
@Slf4j
public class SseRegistry {

    private final Map<String, List<SseEmitter>> emitters = new ConcurrentHashMap<>();

    public SseEmitter register(String userId) {
        SseEmitter emitter = new SseEmitter(Duration.ofMinutes(30).toMillis()); // timeout ms
        emitters.computeIfAbsent(userId, k -> new CopyOnWriteArrayList<>()).add(emitter);

        Runnable remove = () -> emitters.getOrDefault(userId, List.of()).remove(emitter);
        emitter.onCompletion(remove);
        emitter.onTimeout(remove);
        emitter.onError(ex -> remove.run());

        send(emitter, SseEmitter.event().name("connected").data("ok"));
        return emitter;
    }

    public void sendToUser(String userId, String eventName, Object payload) {
        for (SseEmitter emitter : emitters.getOrDefault(userId, List.of())) {
            send(emitter, SseEmitter.event()
                    .id(UUID.randomUUID().toString())
                    .name(eventName)
                    .data(payload, MediaType.APPLICATION_JSON));
        }
    }

    // Gửi comment định kỳ để proxy/load balancer không cắt kết nối "im lặng"
    @Scheduled(fixedRate = 15_000)
    public void heartbeat() {
        emitters.values().forEach(list -> list.forEach(e -> send(e, SseEmitter.event().comment("ping"))));
    }

    private void send(SseEmitter emitter, SseEmitter.SseEventBuilder event) {
        try {
            emitter.send(event);
        } catch (IOException | IllegalStateException ex) {
            emitter.completeWithError(ex);
        }
    }
}
```

Client:

```javascript
const es = new EventSource('/api/notifications/stream', { withCredentials: true });
es.addEventListener('order-status', (e) => {
  const data = JSON.parse(e.data);
  console.log(`Đơn ${data.orderId}: ${data.status}`);
});
es.onerror = () => console.log('Mất kết nối, trình duyệt sẽ tự reconnect');
```

> `EventSource` của trình duyệt **không cho đặt header tuỳ ý** (như `Authorization: Bearer`). Thường dùng cookie (HttpOnly) hoặc một token ngắn hạn trên query string (cẩn thận vì URL có thể bị log).

Lưu ý với SSE:
- Mỗi kết nối SSE giữ một **kết nối TCP** mở. `SseEmitter` dùng Servlet async nên không chiếm thread Tomcat khi chờ, nhưng vẫn tính vào `server.tomcat.max-connections` (mặc định 8192) → theo dõi số kết nối khi có nhiều client.
- HTTP/1.1 trình duyệt giới hạn ~6 kết nối/domain → dùng HTTP/2 qua reverse proxy.
- Nginx cần `proxy_buffering off;` cho endpoint SSE.
- Nhiều instance: dùng Redis pub/sub hoặc Kafka để phát event tới instance đang giữ kết nối của user.

#### Chọn gì cho BookStore?

| Tính năng | Chọn |
|----------|------|
| Khách xem trạng thái đơn đổi realtime | SSE |
| Admin dashboard nhận đơn mới | SSE hoặc WebSocket |
| Chat hỗ trợ khách hàng | WebSocket (STOMP) |
| Gửi xác nhận đơn, quên mật khẩu | Email (JavaMailSender + Thymeleaf) |

## ⚠️ Lỗi thường gặp & Best practices

- **Gửi email đồng bộ trong request** → API chậm vài giây, SMTP lỗi làm hỏng cả request. Dùng `@Async` + `@TransactionalEventListener(AFTER_COMMIT)` hoặc message queue.
- **Không đặt SMTP timeout** → thread bị treo.
- **Lộ mật khẩu SMTP** trong `application.yml` commit lên Git → dùng biến môi trường / secret manager.
- **Lỗi font tiếng Việt** → luôn dùng `"UTF-8"` trong `MimeMessageHelper` và `<meta charset="UTF-8">`.
- **Dùng `th:utext` với dữ liệu người dùng** → XSS trong email.
- **Email vào spam** → cấu hình SPF, DKIM, DMARC cho domain gửi; dùng dịch vụ gửi mail uy tín.
- **WebSocket `setAllowedOrigins("*")`** → lỗ hổng Cross-Site WebSocket Hijacking. Giới hạn origin cụ thể.
- **Quên dọn `SseEmitter`** khi client ngắt → memory leak. Luôn đăng ký `onCompletion/onTimeout/onError`.
- **Simple broker khi scale ngang** → mất message. Dùng broker relay.
- Best practice: lưu lịch sử thông báo vào DB (bảng `notification`) để user xem lại khi offline; realtime chỉ là kênh "đẩy nhanh".
- Best practice: test gửi mail bằng Mailpit/GreenMail, không gửi thật trong test.

## 💼 Câu hỏi phỏng vấn

1. `SimpleMailMessage` và `MimeMessage` khác nhau thế nào?
<details><summary>Đáp án</summary>

`SimpleMailMessage` chỉ hỗ trợ email text thuần (from, to, subject, text). `MimeMessage` (thường dùng qua `MimeMessageHelper`) hỗ trợ HTML, file đính kèm, ảnh inline, encoding, multipart.
</details>

2. Tại sao nên gửi email bất đồng bộ? Có rủi ro gì?
<details><summary>Đáp án</summary>

SMTP chậm và có thể lỗi; gửi đồng bộ làm tăng latency và gắn lỗi mail với nghiệp vụ chính. Rủi ro khi dùng `@Async`: task nằm trong RAM, mất nếu app crash; muốn chắc chắn thì dùng outbox/message queue có retry.
</details>

3. Vì sao dùng `@TransactionalEventListener` để gửi email xác nhận đơn?
<details><summary>Đáp án</summary>

Để email chỉ được gửi khi transaction lưu đơn đã commit thành công. Nếu gửi trong transaction mà sau đó rollback, khách sẽ nhận email cho đơn không tồn tại.
</details>

4. WebSocket và SSE khác nhau thế nào? Khi nào chọn SSE?
<details><summary>Đáp án</summary>

WebSocket là kênh hai chiều, giao thức riêng sau khi upgrade; SSE là một chiều server→client trên HTTP thường, định dạng text/event-stream, trình duyệt tự reconnect và hỗ trợ `Last-Event-ID`. Chọn SSE khi chỉ cần đẩy thông báo/tiến độ xuống client.
</details>

5. STOMP là gì, tại sao dùng STOMP trên WebSocket?
<details><summary>Đáp án</summary>

STOMP là giao thức messaging dạng text (frame CONNECT, SUBSCRIBE, SEND, MESSAGE...). WebSocket chỉ là kênh truyền byte, không định nghĩa cấu trúc message; STOMP bổ sung destination, pub/sub, header, giúp Spring định tuyến tới `@MessageMapping` và broker.
</details>

6. Làm sao gửi thông báo WebSocket cho đúng một user?
<details><summary>Đáp án</summary>

Cấu hình `setUserDestinationPrefix("/user")`, client subscribe `/user/queue/notifications`, server gọi `SimpMessagingTemplate.convertAndSendToUser(username, "/queue/notifications", payload)`. Session phải có `Principal` (xác thực ở handshake hoặc qua `ChannelInterceptor` khi CONNECT).
</details>

7. Khi BookStore chạy 3 instance, WebSocket với simple broker gặp vấn đề gì?
<details><summary>Đáp án</summary>

Mỗi instance có broker riêng trong bộ nhớ; message phát ở instance này không đến client đang kết nối instance khác. Giải pháp: `enableStompBrokerRelay` tới broker ngoài (RabbitMQ/ActiveMQ), hoặc dùng Redis pub/sub để phát chéo.
</details>

8. Làm sao để email HTML hiển thị tốt trên nhiều email client?
<details><summary>Đáp án</summary>

Dùng inline CSS, layout bằng table, tránh JavaScript và CSS hiện đại (flex/grid), ảnh có `alt` và kích thước, cung cấp bản text thay thế, test bằng Mailpit hoặc công cụ preview email.
</details>

## 🏋️ Bài tập

**Cơ bản**
- Chạy Mailpit, gửi email chào mừng (text) khi user đăng ký thành công.

**Trung bình**
- Tạo template `mail/order-confirmation.html` hiển thị bảng sách, tổng tiền định dạng VNĐ, logo inline. Gửi qua `@TransactionalEventListener(AFTER_COMMIT)` + `@Async`.
- Viết endpoint SSE `/api/notifications/stream`; khi admin đổi trạng thái đơn (`PATCH /api/orders/{id}/status`) thì khách nhận event `order-status`.

**Nâng cao**
- Thêm WebSocket STOMP cho admin dashboard: `ChannelInterceptor` xác thực JWT ở frame CONNECT, chỉ user có role `ADMIN` được subscribe `/topic/admin/**`.
- Chạy 2 instance và dùng Redis pub/sub để mọi instance đều nhận và đẩy thông báo SSE tới user đang kết nối.
- Viết test tích hợp gửi mail bằng GreenMail hoặc Mailpit trong Testcontainers.

## 🔗 Tài liệu tham khảo

- [Spring Boot – Sending Email](https://docs.spring.io/spring-boot/reference/io/email.html)
- [Spring Framework – Email](https://docs.spring.io/spring-framework/reference/integration/email.html)
- [Thymeleaf – Documentation](https://www.thymeleaf.org/documentation.html)
- [Spring Framework – STOMP over WebSocket](https://docs.spring.io/spring-framework/reference/web/websocket/stomp.html)
- [Spring Framework – Asynchronous Requests (SseEmitter)](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-ann-async.html)
- [STOMP.js](https://stomp-js.github.io/)
- [MDN – Using server-sent events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events)
- [Mailpit](https://mailpit.axllent.org/)
- [Baeldung – Guide to Spring Email](https://www.baeldung.com/spring-email)
