# Bài 7: Spring Security ⭐

> Giai đoạn 2: Spring Boot Backend · [← Bài trước](06-spring-data-jpa.md) · [Roadmap](ROADMAP.md) · [Bài sau →](08-caching.md)

## 🎯 Mục tiêu

- Phân biệt **Authentication (AuthN)** và **Authorization (AuthZ)**, hiểu kiến trúc filter chain của Spring Security 6.
- Cấu hình bảo mật theo **Spring Security 6 style**: bean `SecurityFilterChain`, lambda DSL, `@EnableMethodSecurity`.
- ⭐ Xây dựng **JWT + Refresh Token** hoàn chỉnh: luồng, **rotation**, **reuse detection**, lưu trữ an toàn, **revoke**.
- Hiểu **OAuth2/OIDC** (vai trò, flow, ID token vs access token).
- Biến `bookstore-api` thành **resource server** xác thực token do **Keycloak** cấp.
- Cấu hình **CORS** và hiểu khi nào cần/không cần **CSRF**.

## 🧰 Chuẩn bị

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
<!-- Resource server: xác thực JWT; kéo theo spring-security-oauth2-jose (Nimbus) để encode/decode JWT -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-oauth2-resource-server</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.security</groupId>
    <artifactId>spring-security-test</artifactId>
    <scope>test</scope>
</dependency>
```

> Bài này dùng `JwtEncoder`/`JwtDecoder` có sẵn của Spring Security (Nimbus) thay vì thư viện bên thứ ba — vừa đủ cho tự phát hành token, vừa dùng lại nguyên cấu hình khi chuyển sang Keycloak.

## 📚 Lý thuyết

### 1. AuthN vs AuthZ

| | Authentication (AuthN) | Authorization (AuthZ) |
|--|------------------------|-----------------------|
| Câu hỏi | **Bạn là ai?** | **Bạn được làm gì?** |
| Ví dụ | Đăng nhập username/password, xác thực JWT | `ADMIN` mới được xóa sách; user chỉ xem đơn của mình |
| Lỗi | **401 Unauthorized** (thực ra là "unauthenticated") | **403 Forbidden** |
| Spring | `AuthenticationManager`, `AuthenticationProvider`, `UserDetailsService` | `AuthorizationManager`, `authorizeHttpRequests`, `@PreAuthorize` |
| Thứ tự | Trước | Sau |

**Kiến trúc Spring Security (servlet):**

```
HTTP request
   │
   ▼
DelegatingFilterProxy ─► FilterChainProxy ─► SecurityFilterChain (chọn chain khớp request)
                                               ├─ CorsFilter
                                               ├─ CsrfFilter
                                               ├─ LogoutFilter
                                               ├─ BearerTokenAuthenticationFilter   (JWT)
                                               ├─ UsernamePasswordAuthenticationFilter (form login)
                                               ├─ ExceptionTranslationFilter  ── 401 → AuthenticationEntryPoint
                                               │                               └ 403 → AccessDeniedHandler
                                               └─ AuthorizationFilter          (authorizeHttpRequests)
   │
   ▼
DispatcherServlet ─► Controller (@PreAuthorize kiểm tra ở tầng method)
```

- **`SecurityContextHolder`** giữ `Authentication` của request hiện tại (mặc định theo `ThreadLocal`).
- **`Authentication`** chứa `principal`, `credentials`, `authorities` (`GrantedAuthority`).
- **Role vs Authority**: `hasRole("ADMIN")` ≡ `hasAuthority("ROLE_ADMIN")`. Authority chi tiết hơn, ví dụ `book:write`, `SCOPE_orders.read`.

**User + PasswordEncoder:**

```java
@Entity
@Table(name = "users")
public class User {
    @Id @GeneratedValue(strategy = GenerationType.SEQUENCE) private Long id;
    @Column(nullable = false, unique = true) private String email;
    @Column(nullable = false) private String passwordHash;
    @Enumerated(EnumType.STRING) private Role role;            // CUSTOMER, ADMIN
    private boolean enabled = true;
    private int tokenVersion;                                  // tăng lên để vô hiệu hóa mọi token cũ
    // getters...
}

@Service
public class DbUserDetailsService implements UserDetailsService {
    private final UserRepository users;
    public DbUserDetailsService(UserRepository users) { this.users = users; }

    @Override
    public UserDetails loadUserByUsername(String email) {
        User u = users.findByEmailIgnoreCase(email)
                .orElseThrow(() -> new UsernameNotFoundException("Bad credentials"));
        return org.springframework.security.core.userdetails.User.withUsername(u.getEmail())
                .password(u.getPasswordHash())
                .roles(u.getRole().name())          // → ROLE_CUSTOMER / ROLE_ADMIN
                .disabled(!u.isEnabled())
                .build();
    }
}
```

```java
@Bean
PasswordEncoder passwordEncoder() {
    // Lưu dạng "{bcrypt}$2a$10$..." → có thể nâng cấp thuật toán sau này
    return PasswordEncoderFactories.createDelegatingPasswordEncoder();
}

@Bean
AuthenticationManager authenticationManager(AuthenticationConfiguration config) throws Exception {
    return config.getAuthenticationManager();   // dùng UserDetailsService + PasswordEncoder bean ở trên
}
```

> **Không bao giờ** lưu mật khẩu thuần hay băm bằng MD5/SHA-256 đơn thuần. Dùng hàm băm chậm có salt: bcrypt, scrypt, Argon2, PBKDF2.

**SecurityFilterChain — Spring Security 6 style:**

```java
@Configuration
@EnableWebSecurity
@EnableMethodSecurity            // bật @PreAuthorize/@PostAuthorize
public class SecurityConfig {

    @Bean
    SecurityFilterChain apiSecurity(HttpSecurity http,
                                    ProblemDetailAuthEntryPoint entryPoint,
                                    ProblemDetailAccessDeniedHandler deniedHandler) throws Exception {
        http
            .csrf(csrf -> csrf.disable())                         // API stateless dùng Bearer token (xem mục 5)
            .cors(Customizer.withDefaults())                      // dùng bean CorsConfigurationSource
            .sessionManagement(sm -> sm.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
            .authorizeHttpRequests(auth -> auth
                .requestMatchers("/api/v1/auth/**").permitAll()
                .requestMatchers("/v3/api-docs/**", "/swagger-ui/**", "/swagger-ui.html").permitAll()
                .requestMatchers("/actuator/health/**").permitAll()
                .requestMatchers(HttpMethod.GET, "/api/v1/books/**").permitAll()
                .requestMatchers(HttpMethod.POST, "/api/v1/books/**").hasRole("ADMIN")
                .requestMatchers("/api/v1/admin/**").hasRole("ADMIN")
                .anyRequest().authenticated())
            .oauth2ResourceServer(rs -> rs
                .jwt(jwt -> jwt.jwtAuthenticationConverter(jwtAuthConverter()))
                .authenticationEntryPoint(entryPoint))
            .exceptionHandling(ex -> ex
                .authenticationEntryPoint(entryPoint)             // 401 dạng ProblemDetail (Bài 5)
                .accessDeniedHandler(deniedHandler));             // 403
        return http.build();
    }

    // Claim "roles": ["ADMIN"] → authority ROLE_ADMIN
    @Bean
    JwtAuthenticationConverter jwtAuthConverter() {
        var authorities = new JwtGrantedAuthoritiesConverter();
        authorities.setAuthoritiesClaimName("roles");
        authorities.setAuthorityPrefix("ROLE_");
        var converter = new JwtAuthenticationConverter();
        converter.setJwtGrantedAuthoritiesConverter(authorities);
        return converter;
    }
}
```

> ⚠️ Spring Security 6: `WebSecurityConfigurerAdapter` đã bị **xóa**; `authorizeRequests`/`antMatchers` được thay bằng `authorizeHttpRequests`/`requestMatchers`; cú pháp chain `.and()` bị deprecated — dùng lambda DSL như trên. Thứ tự `requestMatchers` quan trọng: **luật cụ thể trước, `anyRequest()` cuối cùng**.

**Entry point trả ProblemDetail:**

```java
@Component
public class ProblemDetailAuthEntryPoint implements AuthenticationEntryPoint {
    private final ObjectMapper mapper;
    public ProblemDetailAuthEntryPoint(ObjectMapper mapper) { this.mapper = mapper; }

    @Override
    public void commence(HttpServletRequest req, HttpServletResponse res, AuthenticationException ex)
            throws IOException {
        ProblemDetail pd = ProblemDetail.forStatusAndDetail(HttpStatus.UNAUTHORIZED, "Authentication required");
        pd.setInstance(URI.create(req.getRequestURI()));
        pd.setProperty("errorCode", "UNAUTHORIZED");
        res.setStatus(HttpStatus.UNAUTHORIZED.value());
        res.setContentType(MediaType.APPLICATION_PROBLEM_JSON_VALUE);
        res.setHeader(HttpHeaders.WWW_AUTHENTICATE, "Bearer");
        mapper.writeValue(res.getOutputStream(), pd);
    }
}
// ProblemDetailAccessDeniedHandler implements AccessDeniedHandler tương tự với 403
```

**Method security:**

```java
@Service
public class OrderQueryService {

    @PreAuthorize("hasRole('ADMIN')")
    public Page<OrderResponse> findAll(Pageable pageable) { ... }

    // User chỉ xem đơn của chính mình; ADMIN xem mọi đơn
    @PreAuthorize("hasRole('ADMIN') or @orderSecurity.isOwner(#orderId, authentication)")
    public OrderResponse findById(Long orderId) { ... }
}

@Component("orderSecurity")
public class OrderSecurity {
    private final OrderRepository orders;
    public OrderSecurity(OrderRepository orders) { this.orders = orders; }

    public boolean isOwner(Long orderId, Authentication auth) {
        return orders.existsByIdAndCustomerEmail(orderId, auth.getName());
    }
}
```

Lấy user hiện tại trong controller: `@AuthenticationPrincipal Jwt jwt` (resource server) hoặc tham số `Authentication authentication`.

### 2. JWT & Refresh Token ⭐

#### 2.1 JWT là gì?

**JSON Web Token** (RFC 7519) = `base64url(header).base64url(payload).signature`.

```
eyJhbGciOiJIUzI1NiJ9 . eyJzdWIiOiIxMjMiLCJyb2xlcyI6WyJBRE1JTiJdLCJleHAiOjE3...} . 5mhBHqs5_DTLdINd9p5m7ZJ6XD0Xc55kIaCRY5r6HRA
       header                         payload (claims)                                   chữ ký
{"alg":"HS256"}            {"iss":"bookstore","sub":"42","roles":["ADMIN"],
                            "iat":...,"exp":...,"jti":"..."}
```

- JWT **được ký, không được mã hóa** — ai cũng đọc được payload. **Không** đặt password, PII nhạy cảm vào claim.
- Server xác minh chữ ký + `exp`/`iss`/`aud` → **stateless**, không cần tra DB mỗi request.
- Nhược điểm cốt lõi: **khó thu hồi** trước khi hết hạn → access token phải **ngắn hạn** (5–15 phút), kết hợp **refresh token** dài hạn.

| Thuật toán | Khóa | Khi nào |
|------------|------|---------|
| HS256 (HMAC) | Một secret chung (≥ 256 bit) | Một service tự phát và tự kiểm tra |
| RS256 / ES256 | Private key ký, public key xác minh (công bố qua JWKS) | Nhiều service xác minh; IdP (Keycloak) |

#### 2.2 Access token vs Refresh token

| | Access token | Refresh token |
|--|--------------|---------------|
| Mục đích | Gọi API | Lấy access token mới |
| Định dạng | JWT (tự chứa thông tin) | **Chuỗi ngẫu nhiên opaque** (khuyến nghị) |
| Thời hạn | Ngắn: 5–15 phút | Dài: 7–30 ngày |
| Gửi tới | Mọi API (`Authorization: Bearer`) | **Chỉ** endpoint `/auth/refresh` |
| Lưu phía server | Không (stateless) | **Có** (bản băm trong DB/Redis) → thu hồi được |
| Lưu phía client (SPA) | Bộ nhớ JS | Cookie `HttpOnly; Secure; SameSite` |

#### 2.3 Luồng tổng thể

```
 Client (SPA)                          bookstore-api                            DB
     │  POST /auth/login {email,pw}         │                                    │
     │─────────────────────────────────────►│ AuthenticationManager.authenticate │
     │                                      │ tạo access JWT (15')               │
     │                                      │ tạo refresh RT1 (random) ─────────►│ lưu hash(RT1), family=F, exp=7d
     │◄─────────────────────────────────────│ body: {accessToken}                │
     │   Set-Cookie: refresh_token=RT1; HttpOnly; Secure; SameSite=Strict; Path=/api/v1/auth
     │                                      │                                    │
     │  GET /api/v1/orders  Bearer <JWT>    │ verify chữ ký + exp (không tra DB) │
     │─────────────────────────────────────►│                                    │
     │◄──────────────── 200 ────────────────│                                    │
     │        ... 15 phút sau ...           │                                    │
     │  GET /api/v1/orders  Bearer <JWT cũ> │                                    │
     │◄──────────────── 401 ────────────────│                                    │
     │  POST /auth/refresh (cookie RT1)     │                                    │
     │─────────────────────────────────────►│ tìm hash(RT1) ────────────────────►│ hợp lệ, chưa dùng
     │                                      │ đánh dấu RT1 đã dùng, tạo RT2 ────►│ (cùng family F)
     │◄──── {accessToken mới} + cookie RT2 ─│                                    │
     │  POST /auth/logout (cookie RT2)      │ revoke family F ──────────────────►│
     │◄──── 204, xóa cookie ────────────────│                                    │
```

#### 2.4 Phát hành JWT bằng `JwtEncoder`

```yaml
bookstore:
  security:
    jwt:
      secret: ${JWT_SECRET}          # base64, ≥ 32 byte; KHÔNG commit vào git
      issuer: bookstore-api
      access-ttl: 15m
      refresh-ttl: 7d
```

```java
@ConfigurationProperties(prefix = "bookstore.security.jwt")
public record JwtProperties(String secret, String issuer, Duration accessTtl, Duration refreshTtl) {}

@Configuration
public class JwtConfig {

    @Bean
    SecretKey jwtSecretKey(JwtProperties props) {
        byte[] bytes = Base64.getDecoder().decode(props.secret());
        return new SecretKeySpec(bytes, "HmacSHA256");
    }

    @Bean
    JwtEncoder jwtEncoder(SecretKey key) {
        return new NimbusJwtEncoder(new ImmutableSecret<>(key));
    }

    @Bean
    JwtDecoder jwtDecoder(SecretKey key, JwtProperties props) {
        NimbusJwtDecoder decoder = NimbusJwtDecoder.withSecretKey(key)
                .macAlgorithm(MacAlgorithm.HS256).build();
        // Mặc định kiểm tra exp/nbf; thêm kiểm tra issuer
        decoder.setJwtValidator(JwtValidators.createDefaultWithIssuer(props.issuer()));
        return decoder;
    }
}

@Service
public class AccessTokenService {
    private final JwtEncoder encoder;
    private final JwtProperties props;
    private final Clock clock;

    // constructor...

    public String issue(User user) {
        Instant now = clock.instant();
        JwtClaimsSet claims = JwtClaimsSet.builder()
                .issuer(props.issuer())
                .subject(user.getEmail())
                .issuedAt(now)
                .expiresAt(now.plus(props.accessTtl()))
                .id(UUID.randomUUID().toString())                 // jti — dùng cho denylist
                .claim("uid", user.getId())
                .claim("roles", List.of(user.getRole().name()))
                .claim("ver", user.getTokenVersion())
                .build();
        JwsHeader header = JwsHeader.with(MacAlgorithm.HS256).build();
        return encoder.encode(JwtEncoderParameters.from(header, claims)).getTokenValue();
    }
}
```

Nhờ `oauth2ResourceServer(...jwt...)` và bean `JwtDecoder`, `BearerTokenAuthenticationFilter` tự xác thực mọi request có header `Authorization: Bearer ...` — **không cần tự viết JWT filter**.

#### 2.5 Refresh token: lưu trữ phía server

```sql
-- V5__create_refresh_tokens.sql
create table refresh_tokens (
    id           bigserial primary key,
    user_id      bigint       not null references users (id),
    token_hash   char(64)     not null unique,     -- SHA-256 hex, KHÔNG lưu token gốc
    family_id    uuid         not null,            -- chuỗi token sinh ra từ cùng một lần login
    expires_at   timestamptz  not null,
    used_at      timestamptz,                      -- đã được dùng để rotate
    revoked_at   timestamptz,
    created_at   timestamptz  not null default now(),
    user_agent   varchar(255)
);
create index idx_rt_family on refresh_tokens (family_id);
```

> Vì sao băm? Nếu DB bị lộ, kẻ tấn công không dùng được token. Refresh token đã là chuỗi ngẫu nhiên entropy cao nên SHA-256 là đủ (không cần bcrypt).

#### 2.6 Rotation + Reuse detection

**Rotation**: mỗi lần refresh, token cũ bị vô hiệu và cấp token **mới**. **Reuse detection**: nếu một token **đã dùng** lại được gửi lên → có khả năng bị đánh cắp (kẻ trộm hoặc nạn nhân đang dùng bản cũ) → **thu hồi cả family**, buộc đăng nhập lại.

```
login ─► RT1 ─refresh─► RT2 ─refresh─► RT3      (family F)
                         ▲
 kẻ tấn công dùng lại RT1 ┘  → RT1 có used_at ≠ null → REVOKE toàn bộ F (RT3 cũng chết)
```

```java
@Service
public class RefreshTokenService {
    private static final SecureRandom RANDOM = new SecureRandom();

    private final RefreshTokenRepository repo;
    private final JwtProperties props;
    private final Clock clock;

    // constructor...

    public record IssuedRefreshToken(String rawToken, Instant expiresAt) {}

    @Transactional
    public IssuedRefreshToken issueNewFamily(User user, String userAgent) {
        return issue(user, UUID.randomUUID(), userAgent);
    }

    @Transactional(noRollbackFor = TokenReuseException.class)   // việc revoke phải được commit
    public RotationResult rotate(String rawToken, String userAgent) {
        RefreshToken current = repo.findByTokenHashForUpdate(sha256(rawToken))   // khóa dòng chống race
                .orElseThrow(InvalidRefreshTokenException::new);
        Instant now = clock.instant();

        if (current.getRevokedAt() != null || current.getExpiresAt().isBefore(now)) {
            throw new InvalidRefreshTokenException();
        }
        if (current.getUsedAt() != null) {                         // ⚠️ REUSE!
            repo.revokeFamily(current.getFamilyId(), now);
            throw new TokenReuseException();
        }
        current.markUsed(now);
        IssuedRefreshToken next = issue(current.getUser(), current.getFamilyId(), userAgent);
        return new RotationResult(current.getUser(), next);
    }

    @Transactional
    public void revokeFamilyOf(String rawToken) {
        repo.findByTokenHash(sha256(rawToken))
            .ifPresent(t -> repo.revokeFamily(t.getFamilyId(), clock.instant()));
    }

    private IssuedRefreshToken issue(User user, UUID familyId, String userAgent) {
        byte[] bytes = new byte[32];
        RANDOM.nextBytes(bytes);
        String raw = Base64.getUrlEncoder().withoutPadding().encodeToString(bytes);
        Instant exp = clock.instant().plus(props.refreshTtl());
        repo.save(new RefreshToken(user, sha256(raw), familyId, exp, userAgent));
        return new IssuedRefreshToken(raw, exp);
    }

    static String sha256(String value) {
        try {
            byte[] d = MessageDigest.getInstance("SHA-256").digest(value.getBytes(StandardCharsets.UTF_8));
            return HexFormat.of().formatHex(d);
        } catch (NoSuchAlgorithmException e) {
            throw new IllegalStateException(e);
        }
    }
}
```

```java
public interface RefreshTokenRepository extends JpaRepository<RefreshToken, Long> {
    Optional<RefreshToken> findByTokenHash(String hash);

    @Lock(LockModeType.PESSIMISTIC_WRITE)
    @Query("select t from RefreshToken t join fetch t.user where t.tokenHash = :hash")
    Optional<RefreshToken> findByTokenHashForUpdate(@Param("hash") String hash);

    @Modifying
    @Query("update RefreshToken t set t.revokedAt = :now where t.familyId = :family and t.revokedAt is null")
    int revokeFamily(@Param("family") UUID family, @Param("now") Instant now);
}
```

> **Grace period**: SPA có thể gửi hai request refresh song song (hai tab). Một số hệ thống cho phép token vừa dùng được dùng lại trong vài giây và trả về cùng token kế tiếp, để tránh "đăng xuất oan". Cân nhắc đánh đổi giữa trải nghiệm và bảo mật.

#### 2.7 AuthController & lưu trữ phía client

```java
@RestController
@RequestMapping("/api/v1/auth")
public class AuthController {
    private static final String COOKIE = "refresh_token";

    private final AuthenticationManager authManager;
    private final UserRepository users;
    private final AccessTokenService accessTokens;
    private final RefreshTokenService refreshTokens;

    // constructor...

    public record LoginRequest(@NotBlank @Email String email, @NotBlank String password) {}
    public record TokenResponse(String accessToken, String tokenType, long expiresIn) {}

    @PostMapping("/login")
    public ResponseEntity<TokenResponse> login(@Valid @RequestBody LoginRequest req,
                                               @RequestHeader(value = HttpHeaders.USER_AGENT, required = false) String ua) {
        authManager.authenticate(
                UsernamePasswordAuthenticationToken.unauthenticated(req.email(), req.password()));
        User user = users.findByEmailIgnoreCase(req.email()).orElseThrow();
        var rt = refreshTokens.issueNewFamily(user, ua);
        return withTokens(user, rt);
    }

    @PostMapping("/refresh")
    public ResponseEntity<TokenResponse> refresh(@CookieValue(name = COOKIE) String raw,
                                                 @RequestHeader(value = HttpHeaders.USER_AGENT, required = false) String ua) {
        RotationResult r = refreshTokens.rotate(raw, ua);
        return withTokens(r.user(), r.next());
    }

    @PostMapping("/logout")
    public ResponseEntity<Void> logout(@CookieValue(name = COOKIE, required = false) String raw) {
        if (raw != null) refreshTokens.revokeFamilyOf(raw);
        ResponseCookie clear = ResponseCookie.from(COOKIE, "").path("/api/v1/auth")
                .httpOnly(true).secure(true).sameSite("Strict").maxAge(0).build();
        return ResponseEntity.noContent().header(HttpHeaders.SET_COOKIE, clear.toString()).build();
    }

    private ResponseEntity<TokenResponse> withTokens(User user, RefreshTokenService.IssuedRefreshToken rt) {
        ResponseCookie cookie = ResponseCookie.from(COOKIE, rt.rawToken())
                .httpOnly(true)                  // JS không đọc được → chống XSS đánh cắp
                .secure(true)                    // chỉ gửi qua HTTPS
                .sameSite("Strict")              // không gửi kèm request cross-site → giảm CSRF
                .path("/api/v1/auth")            // chỉ gửi tới endpoint auth
                .maxAge(Duration.between(Instant.now(), rt.expiresAt()))
                .build();
        return ResponseEntity.ok()
                .header(HttpHeaders.SET_COOKIE, cookie.toString())
                .header(HttpHeaders.CACHE_CONTROL, "no-store")
                .body(new TokenResponse(accessTokens.issue(user), "Bearer", 900));
    }
}
```

**So sánh nơi lưu token ở client:**

| Nơi lưu | XSS | CSRF | Ghi chú |
|---------|-----|------|---------|
| `localStorage` / `sessionStorage` | ❌ JS độc đọc được | ✅ không tự gửi | Phổ biến nhưng rủi ro nhất với XSS |
| Biến trong bộ nhớ JS | ⚠️ khó đánh cắp hơn, mất khi reload | ✅ | Tốt cho **access token** |
| Cookie `HttpOnly; Secure; SameSite` | ✅ JS không đọc được | ⚠️ cần SameSite/CSRF token | Tốt cho **refresh token** |
| Mobile app | Keychain (iOS) / Keystore (Android) | — | Không dùng SharedPreferences thường |

> Pattern **BFF (Backend-for-Frontend)**: SPA không giữ token nào; BFF giữ token phía server và dùng session cookie với SPA. Đây là khuyến nghị hiện đại của OAuth cho ứng dụng trình duyệt.

#### 2.8 Revoke — thu hồi token

| Kỹ thuật | Thu hồi gì | Chi phí |
|----------|-----------|---------|
| Xóa/đánh dấu refresh token (logout) | Phiên hiện tại | Rẻ; access token vẫn sống đến khi hết hạn (≤ 15') |
| Revoke cả **family** | Một thiết bị/lần login | Rẻ |
| Revoke **mọi** refresh token của user | Tất cả thiết bị ("đăng xuất khỏi mọi nơi", đổi mật khẩu) | Rẻ |
| **Denylist `jti`** trong Redis với TTL = thời gian sống còn lại | Access token cụ thể ngay lập tức | Mỗi request tra Redis |
| **`tokenVersion`** của user (claim `ver`) | Mọi access token cũ của user | Cần tra version (cache được) |

Ví dụ thêm validator kiểm tra denylist vào `JwtDecoder`:

```java
OAuth2TokenValidator<Jwt> notRevoked = jwt ->
        denylist.contains(jwt.getId())
                ? OAuth2TokenValidatorResult.failure(new OAuth2Error("invalid_token", "Token revoked", null))
                : OAuth2TokenValidatorResult.success();

decoder.setJwtValidator(new DelegatingOAuth2TokenValidator<>(
        JwtValidators.createDefaultWithIssuer(props.issuer()), notRevoked));
```

> Khi đổi mật khẩu, khóa tài khoản, đổi role: revoke mọi refresh token **và** tăng `tokenVersion`.

### 3. OAuth2/OIDC

**OAuth 2.0** là framework **ủy quyền** (authorization): cho phép một ứng dụng truy cập tài nguyên thay mặt người dùng mà không cần biết mật khẩu. **OpenID Connect (OIDC)** là lớp **xác thực** (identity) xây trên OAuth2, bổ sung **ID Token** (JWT mô tả người dùng), endpoint `userinfo`, discovery (`/.well-known/openid-configuration`).

**Các vai trò:**

| Vai trò | Trong project |
|---------|---------------|
| Resource Owner | Người dùng mua sách |
| Client | SPA `bookstore-web`, mobile app |
| Authorization Server | Keycloak |
| Resource Server | `bookstore-api` |

**Grant types:**

| Flow | Dùng cho | Trạng thái |
|------|----------|-----------|
| Authorization Code **+ PKCE** | SPA, mobile, web app | ✅ Khuyến nghị |
| Client Credentials | Service-to-service (không có user) | ✅ |
| Refresh Token | Làm mới access token | ✅ |
| Device Code | TV, CLI | ✅ |
| Implicit | SPA cũ | ❌ Không dùng (OAuth 2.1 loại bỏ) |
| Password (ROPC) | — | ❌ Không dùng |

```
Authorization Code + PKCE
 SPA                     Keycloak                              bookstore-api
  │ 1. redirect /auth?response_type=code&client_id&code_challenge=S256(verifier)&scope=openid
  │──────────────────────►│
  │      2. user đăng nhập, đồng ý
  │◄── 3. redirect_uri?code=abc
  │ 4. POST /token code=abc + code_verifier
  │──────────────────────►│
  │◄── 5. access_token (JWT) + id_token + refresh_token
  │ 6. GET /api/v1/orders  Authorization: Bearer access_token ───────────────►│ verify qua JWKS
```

**ID Token vs Access Token:**

| | ID Token (OIDC) | Access Token (OAuth2) |
|--|-----------------|----------------------|
| Dành cho | **Client** (biết ai đã đăng nhập) | **Resource server** (cho phép gọi API) |
| `aud` | client_id | API |
| Gửi tới API? | ❌ Không | ✅ Có |

Spring Security hỗ trợ cả hai phía: `spring-boot-starter-oauth2-client` (ứng dụng đăng nhập bằng Google/Keycloak — `oauth2Login()`) và `spring-boot-starter-oauth2-resource-server` (API xác thực token — `oauth2ResourceServer()`).

### 4. Keycloak (resource server)

**Keycloak** là Identity & Access Management mã nguồn mở: quản lý user, realm, client, role, SSO, MFA, social login, phát token OIDC. Khi dùng Keycloak, `bookstore-api` **không** còn tự login/phát token — chỉ **xác minh** token.

Chạy Keycloak dev:

```bash
docker run -d --name keycloak -p 8180:8080 \
  -e KC_BOOTSTRAP_ADMIN_USERNAME=admin -e KC_BOOTSTRAP_ADMIN_PASSWORD=admin \
  quay.io/keycloak/keycloak:26.0 start-dev
# Keycloak < 26 dùng KEYCLOAK_ADMIN / KEYCLOAK_ADMIN_PASSWORD
```

Trong Admin Console: tạo realm `bookstore` → client `bookstore-web` (public, Standard flow, PKCE S256) → realm roles `CUSTOMER`, `ADMIN` → user và gán role.

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: http://localhost:8180/realms/bookstore
          # Spring tự lấy jwk-set-uri từ /.well-known/openid-configuration, kiểm tra chữ ký + iss + exp
          audiences: bookstore-api      # kiểm tra claim aud; cần cấu hình audience mapper trong Keycloak
```

Khi dùng Keycloak, **xóa** bean `JwtDecoder` tự tạo (HS256) ở mục 2 — Boot sẽ tự cấu hình decoder từ `issuer-uri`.

Keycloak đặt realm role trong claim lồng nhau:

```json
{ "iss": "http://localhost:8180/realms/bookstore", "preferred_username": "alice",
  "realm_access": { "roles": ["CUSTOMER", "offline_access"] },
  "resource_access": { "bookstore-api": { "roles": ["book:write"] } },
  "scope": "openid profile email" }
```

`JwtGrantedAuthoritiesConverter` mặc định chỉ đọc `scope`/`scp` → cần converter riêng:

```java
@Bean
JwtAuthenticationConverter keycloakJwtConverter() {
    JwtGrantedAuthoritiesConverter scopes = new JwtGrantedAuthoritiesConverter(); // SCOPE_xxx

    Converter<Jwt, Collection<GrantedAuthority>> realmRoles = jwt -> {
        Map<String, Object> realmAccess = jwt.getClaimAsMap("realm_access");
        if (realmAccess == null || !(realmAccess.get("roles") instanceof Collection<?> roles)) {
            return List.of();
        }
        return roles.stream()
                .map(r -> (GrantedAuthority) new SimpleGrantedAuthority("ROLE_" + r))
                .toList();
    };

    JwtAuthenticationConverter converter = new JwtAuthenticationConverter();
    converter.setJwtGrantedAuthoritiesConverter(jwt -> {
        List<GrantedAuthority> all = new ArrayList<>(scopes.convert(jwt));
        all.addAll(realmRoles.convert(jwt));
        return all;
    });
    converter.setPrincipalClaimName("preferred_username");   // authentication.getName()
    return converter;
}
```

Gọi thử (chỉ cho môi trường dev — bật "Direct access grants" cho client test):

```bash
TOKEN=$(curl -s -X POST http://localhost:8180/realms/bookstore/protocol/openid-connect/token \
  -d grant_type=password -d client_id=bookstore-cli -d username=alice -d password=alice \
  | jq -r .access_token)
curl -H "Authorization: Bearer $TOKEN" http://localhost:8080/api/v1/orders
```

**Tự phát JWT vs Keycloak:**

| | Tự phát JWT (mục 2) | Keycloak / IdP |
|--|---------------------|----------------|
| Phù hợp | 1 ứng dụng, yêu cầu đơn giản | Nhiều ứng dụng, SSO, MFA, social login |
| Tự viết | Login, refresh, rotation, quên mật khẩu... | Hầu như không |
| Vận hành | Nhẹ | Thêm một hệ thống cần HA, backup |
| Chuẩn | Tự định nghĩa | OIDC chuẩn |

### 5. CORS & CSRF

**CORS (Cross-Origin Resource Sharing)**: trình duyệt chặn JS từ origin A (`http://localhost:5173`) gọi API origin B (`http://localhost:8080`) trừ khi B cho phép qua header `Access-Control-Allow-*`. Với request "không đơn giản" (có `Authorization`, `Content-Type: application/json`, method PUT/DELETE), trình duyệt gửi **preflight `OPTIONS`** trước.

> CORS là cơ chế **của trình duyệt** để nới lỏng Same-Origin Policy — **không** phải cơ chế bảo vệ API khỏi curl/Postman/server khác.

```java
@Bean
CorsConfigurationSource corsConfigurationSource(
        @Value("${bookstore.cors.allowed-origins}") List<String> origins) {
    CorsConfiguration config = new CorsConfiguration();
    config.setAllowedOrigins(origins);                     // KHÔNG dùng "*" khi allowCredentials=true
    config.setAllowedMethods(List.of("GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"));
    config.setAllowedHeaders(List.of("Authorization", "Content-Type", "X-Requested-With"));
    config.setExposedHeaders(List.of("Location", "X-Trace-Id"));
    config.setAllowCredentials(true);                      // cần cho cookie refresh_token
    config.setMaxAge(3600L);                               // cache preflight 1 giờ

    UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
    source.registerCorsConfiguration("/api/**", config);
    return source;
}
```

```yaml
bookstore:
  cors:
    allowed-origins: http://localhost:5173,https://shop.bookstore.example
```

`http.cors(Customizer.withDefaults())` sẽ dùng bean này, và `CorsFilter` chạy **trước** xác thực nên preflight không bị 401.

**CSRF (Cross-Site Request Forgery)**: trang độc hại khiến trình duyệt của nạn nhân gửi request tới site bạn, **kèm cookie tự động**.

| Kiểu xác thực | Cần CSRF protection? |
|---------------|----------------------|
| Session cookie (form login, BFF) | ✅ **Bắt buộc** |
| `Authorization: Bearer` header (trình duyệt không tự gửi) | ❌ Có thể tắt |
| Refresh token trong cookie | ⚠️ Endpoint `/auth/refresh`, `/auth/logout` cần bảo vệ: `SameSite=Strict`/`Lax`, kiểm tra `Origin`, hoặc CSRF token |

Spring Security bật CSRF mặc định cho POST/PUT/PATCH/DELETE. Với API dùng Bearer nhưng có endpoint cookie, có thể **giữ CSRF chỉ cho `/api/v1/auth/**`**:

```java
http.csrf(csrf -> csrf
        .csrfTokenRepository(CookieCsrfTokenRepository.withHttpOnlyFalse())   // cookie XSRF-TOKEN cho SPA đọc
        .csrfTokenRequestHandler(new CsrfTokenRequestAttributeHandler())
        .ignoringRequestMatchers(request -> !request.getRequestURI().startsWith("/api/v1/auth/")));
```

SPA đọc cookie `XSRF-TOKEN` và gửi lại qua header `X-XSRF-TOKEN`. Tài liệu Spring Security có mục riêng về tích hợp CSRF với Single-Page Application — hãy tham khảo khi triển khai thật.

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả / Khắc phục |
|-----|---------------------|
| Access token sống nhiều ngày | Bị lộ là mất kiểm soát lâu → 5–15 phút + refresh token |
| Refresh token là JWT không lưu server | Không revoke được → dùng token opaque lưu hash trong DB |
| Không rotation refresh token | Token bị đánh cắp dùng mãi → rotation + reuse detection |
| Secret HS256 ngắn/hard-code | Brute-force, lộ qua git → ≥ 256 bit, lấy từ biến môi trường/secret manager |
| Tin `alg` trong header | Tấn công `alg=none`/nhầm thuật toán → cố định thuật toán ở decoder (Spring làm sẵn) |
| Đặt dữ liệu nhạy cảm vào JWT payload | Payload chỉ base64 → chỉ đặt id, role |
| Lưu token trong `localStorage` | XSS đánh cắp → bộ nhớ + HttpOnly cookie, hoặc BFF |
| `allowedOrigins("*")` + `allowCredentials(true)` | Spring ném lỗi; về bảo mật là sai → liệt kê origin cụ thể |
| Tắt CSRF khi dùng session cookie | Dễ bị CSRF → chỉ tắt cho API stateless Bearer |
| `permitAll()` đặt sau `anyRequest()` | Lỗi cấu hình → luật cụ thể trước |
| Thông báo lỗi login "email không tồn tại" | User enumeration → luôn "Bad credentials" |
| Không giới hạn số lần login | Brute-force → rate limit (Bài 9), khóa tạm thời |

Best practices:

- ✅ HTTPS bắt buộc; header `Cache-Control: no-store` cho response chứa token.
- ✅ Kiểm tra `iss`, `aud`, `exp`; đồng hồ lệch cho phép nhỏ (clock skew mặc định 60s).
- ✅ Phân quyền **cả** ở URL và method (`@PreAuthorize`) cho kiểm tra theo dữ liệu (ownership).
- ✅ Ưu tiên IdP chuẩn (Keycloak, Auth0, Cognito...) khi có nhiều ứng dụng/SSO.
- ✅ Viết test bảo mật: `@WithMockUser`, `SecurityMockMvcRequestPostProcessors.jwt()`.

## 💼 Câu hỏi phỏng vấn

**1. Authentication và Authorization khác nhau? 401 và 403 khác nhau?**
<details><summary>Đáp án</summary>

AuthN xác định danh tính; AuthZ quyết định quyền. 401 Unauthorized: chưa xác thực hoặc token không hợp lệ (kèm header `WWW-Authenticate`). 403 Forbidden: đã xác thực nhưng không đủ quyền.
</details>

**2. Mô tả luồng request đi qua Spring Security.**
<details><summary>Đáp án</summary>

Request vào `DelegatingFilterProxy` → `FilterChainProxy` chọn `SecurityFilterChain` khớp → chuỗi filter: CORS, CSRF, các filter xác thực (Bearer token, form login) đặt `Authentication` vào `SecurityContextHolder`, `ExceptionTranslationFilter` chuyển exception thành 401/403, `AuthorizationFilter` kiểm tra luật `authorizeHttpRequests`. Sau đó tới DispatcherServlet; `@PreAuthorize` kiểm tra thêm ở tầng method qua AOP.
</details>

**3. Vì sao cần refresh token? Sao không cho access token sống lâu?**
<details><summary>Đáp án</summary>

JWT stateless nên khó thu hồi; nếu sống lâu, token bị lộ cho kẻ tấn công thời gian dài. Access token ngắn hạn giới hạn thiệt hại; refresh token dài hạn được lưu và kiểm tra phía server nên có thể thu hồi, chỉ gửi tới một endpoint duy nhất (giảm bề mặt lộ).
</details>

**4. Refresh token rotation và reuse detection hoạt động thế nào?**
<details><summary>Đáp án</summary>

Mỗi lần refresh, server đánh dấu token cũ đã dùng và cấp token mới cùng "family". Nếu token đã dùng được gửi lại, nghĩa là có hai bên giữ cùng token (một bên có thể là kẻ trộm) → server thu hồi toàn bộ family, buộc đăng nhập lại. Cần khóa dòng/transaction để tránh race khi hai request refresh đồng thời.
</details>

**5. Làm sao thu hồi một JWT access token trước khi hết hạn?**
<details><summary>Đáp án</summary>

Không thể "xóa" JWT; có thể: giữ TTL ngắn; denylist theo `jti` trong Redis (TTL = thời gian còn lại); claim `tokenVersion` so với version hiện tại của user; hoặc dùng token introspection (opaque token) — đánh đổi tính stateless lấy khả năng thu hồi tức thời.
</details>

**6. Nên lưu token ở đâu trên trình duyệt?**
<details><summary>Đáp án</summary>

Access token trong bộ nhớ JS; refresh token trong cookie `HttpOnly; Secure; SameSite=Strict` giới hạn `Path` tới endpoint auth. Tránh `localStorage` vì XSS đọc được. Tốt nhất với ứng dụng nhạy cảm: pattern BFF, trình duyệt chỉ giữ session cookie.
</details>

**7. OAuth2 và OIDC khác nhau thế nào? ID token khác access token ra sao?**
<details><summary>Đáp án</summary>

OAuth2 là framework ủy quyền truy cập tài nguyên; OIDC thêm lớp xác thực danh tính trên OAuth2 (ID token, userinfo, discovery). ID token dành cho client để biết người dùng là ai (aud = client_id), không gửi cho API. Access token dành cho resource server để gọi API.
</details>

**8. Vì sao Authorization Code + PKCE thay thế Implicit flow?**
<details><summary>Đáp án</summary>

Implicit trả token trên URL fragment → dễ lộ qua lịch sử, referrer, không có refresh token an toàn. Authorization Code trả về code ngắn hạn, đổi lấy token qua back-channel; PKCE (code_verifier/code_challenge) đảm bảo chỉ client khởi tạo mới đổi được code, kể cả public client không có secret.
</details>

**9. Khi nào có thể tắt CSRF?**
<details><summary>Đáp án</summary>

Khi API hoàn toàn stateless và xác thực bằng header `Authorization` (trình duyệt không tự đính kèm). Nếu dùng cookie để xác thực (session hoặc refresh token cookie) thì vẫn cần CSRF protection hoặc SameSite + kiểm tra Origin cho các endpoint đó.
</details>

**10. CORS có bảo vệ API khỏi bị gọi trái phép không?**
<details><summary>Đáp án</summary>

Không. CORS là chính sách do trình duyệt thực thi để cho phép JS cross-origin đọc response. Client ngoài trình duyệt (curl, server) không bị ảnh hưởng. Bảo vệ API vẫn phải dựa vào xác thực/phân quyền.
</details>

## 🏋️ Bài tập

**Cơ bản**
1. Thêm entity `User` (migration), `DbUserDetailsService`, `DelegatingPasswordEncoder`, endpoint `POST /api/v1/auth/register`. Cấu hình `SecurityFilterChain`: GET sách public, POST/PUT/DELETE sách chỉ `ADMIN`.
2. Viết `ProblemDetailAuthEntryPoint` và `ProblemDetailAccessDeniedHandler` trả lỗi cùng format với Bài 5.

**Trung bình**
3. Triển khai `/auth/login` phát access JWT (HS256, 15 phút) bằng `JwtEncoder`; cấu hình `oauth2ResourceServer().jwt()` với claim `roles`. Thêm `@PreAuthorize` để user chỉ xem đơn hàng của mình.
4. Thêm refresh token opaque lưu hash trong DB, cookie `HttpOnly`, endpoint `/auth/refresh` và `/auth/logout`.

**Nâng cao**
5. Hoàn thiện **rotation + reuse detection** theo family; viết integration test: dùng lại RT1 sau khi đã rotate → 401 và RT2 cũng bị vô hiệu. Thêm `POST /auth/logout-all` và revoke khi đổi mật khẩu (tăng `tokenVersion`).
6. Chạy Keycloak, tạo realm `bookstore`, chuyển `bookstore-api` sang resource server với `issuer-uri`, viết converter đọc `realm_access.roles`. Viết test bằng `SecurityMockMvcRequestPostProcessors.jwt()`.
7. Cấu hình CORS cho SPA `http://localhost:5173` và bật CSRF (cookie `XSRF-TOKEN`) chỉ cho `/api/v1/auth/**`.

## 🔗 Tài liệu tham khảo

- [Spring Security Reference — Servlet Architecture](https://docs.spring.io/spring-security/reference/servlet/architecture.html)
- [Spring Security Reference — Authorize HttpServletRequests](https://docs.spring.io/spring-security/reference/servlet/authorization/authorize-http-requests.html)
- [Spring Security Reference — OAuth 2.0 Resource Server JWT](https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/jwt.html)
- [Spring Security Reference — CSRF](https://docs.spring.io/spring-security/reference/servlet/exploits/csrf.html)
- [Spring Security Reference — CORS](https://docs.spring.io/spring-security/reference/servlet/integrations/cors.html)
- [Keycloak Documentation](https://www.keycloak.org/documentation)
- [RFC 7519 — JSON Web Token](https://www.rfc-editor.org/rfc/rfc7519)
- [RFC 7636 — PKCE](https://www.rfc-editor.org/rfc/rfc7636)
- [OAuth 2.0 Security Best Current Practice (RFC 9700)](https://www.rfc-editor.org/rfc/rfc9700)
- [OWASP — JSON Web Token Cheat Sheet for Java](https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html)
