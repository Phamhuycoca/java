# 🌱 Spring Boot Backend Roadmap

**Learn → Build → Optimize → Deploy**

> ⭐ = Must-know topic

```
[1] Spring Core⭐ → [2] Spring Boot → [3] REST API → [4] Validation → [5] Exception Handling⭐ → [6] Spring Data JPA⭐
                                                                                                              ↓
[12] File Handling ← [11] Mail & Notification ← [10] Async & Messaging ← [9] Rate Limiter ← [8] Caching ← [7] Spring Security⭐
        ↓
[13] Testing → [14] Logging & Monitoring → [15] Packaging & Container⭐ → [16] CI/CD → [17] Deploy to Cloud
```

> Lưu ý: hàng thứ 2 trong hình được vẽ từ phải sang trái nhưng thứ tự học vẫn là 7 → 12.

---

## 1. Spring Core ⭐ → [bài học](01-spring-core.md)
- IoC Container
- Dependency Injection
- Bean Scope & Lifecycle
- AOP
- Profiles

## 2. Spring Boot → [bài học](02-spring-boot.md)
- Auto-configuration
- Starters
- application.yml
- @ConfigurationProperties
- Actuator

## 3. REST API → [bài học](03-rest-api.md)
- @RestController
- DTO & MapStruct
- Standard API Response
- Pagination & Sorting
- Swagger/OpenAPI

## 4. Validation → [bài học](04-validation.md)
- Bean Validation
- @Valid / @Validated
- Custom Validator

## 5. Exception Handling ⭐ → [bài học](05-exception-handling.md)
- @ControllerAdvice
- @ExceptionHandler
- ProblemDetail
- Custom Error Response

## 6. Spring Data JPA ⭐ → [bài học](06-spring-data-jpa.md)
- Entity & Mapping
- Relationships
- N+1 Problem
- @Transactional
- Flyway/Liquibase

## 7. Spring Security ⭐ → [bài học](07-spring-security.md)
- AuthN vs AuthZ
- JWT & Refresh Token ⭐
- OAuth2 / OIDC
- Keycloak
- CORS & CSRF

## 8. Caching → [bài học](08-caching.md)
- Spring Cache
- Redis
- TTL & Eviction
- Cache-Aside

## 9. Rate Limiter → [bài học](09-rate-limiter.md)
- Bucket4j
- Resilience4j
- Redis-based limiter

## 10. Async & Messaging → [bài học](10-async-messaging.md)
- @Async
- @Scheduled
- Kafka / RabbitMQ
- Event-driven

## 11. Mail & Notification → [bài học](11-mail-notification.md)
- JavaMailSender
- Thymeleaf Template
- WebSocket / SSE

## 12. File Handling → [bài học](12-file-handling.md)
- MultipartFile
- AWS S3
- Cloudinary
- MinIO
- Pre-signed URL

## 13. Testing → [bài học](13-testing.md)
- JUnit 5
- Mockito
- MockMvc
- Testcontainers

## 14. Logging & Monitoring → [bài học](14-logging-monitoring.md)
- SLF4J/Logback
- Actuator
- Prometheus
- Grafana

## 15. Packaging & Container ⭐ → [bài học](15-packaging-container.md)
- Maven/Gradle
- Executable JAR
- Dockerfile (multi-stage)
- Docker Compose

## 16. CI/CD → [bài học](16-ci-cd.md)
- GitHub Actions / GitLab CI
- Build → Test → Push Image → Deploy

## 17. Deploy to Cloud → [bài học](17-deploy-to-cloud.md)
- AWS / Azure / GCP
- Nginx (Reverse Proxy)
- Cloudflare (DNS, CDN)
- Certbot (SSL)

---

← Quay lại [Java Core Roadmap](../01-java-core/ROADMAP.md) | [README](../README.md) | Tiếp theo: [Docker Roadmap →](../03-docker/ROADMAP.md)
