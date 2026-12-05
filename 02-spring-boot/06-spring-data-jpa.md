# Bài 6: Spring Data JPA ⭐

> Giai đoạn 2: Spring Boot Backend · [← Bài trước](05-exception-handling.md) · [Roadmap](ROADMAP.md) · [Bài sau →](07-spring-security.md)

> 📌 **Nên học trước:** [Chuyên đề Database Index](../05-database-index/ROADMAP.md): B-Tree, composite index, đọc execution plan. Bài này giả định bạn đã biết vì sao một query chậm và index giúp thế nào.

## 🎯 Mục tiêu

- Ánh xạ **Entity** đúng cách (id, column, enum, auditing, optimistic locking).
- Thiết kế **Relationships** (`@ManyToOne`, `@OneToMany`, `@ManyToMany`, `@OneToOne`) với owning side, cascade, orphanRemoval, fetch type.
- Nhận diện và khắc phục **N+1 Problem** bằng fetch join, `@EntityGraph`, batch size, DTO projection.
- Dùng **@Transactional** đúng: propagation, rollback rules, `readOnly`, bẫy **self-invocation**.
- Quản lý schema bằng **Flyway** (và so sánh với Liquibase).

## 🧰 Chuẩn bị

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<dependency>
    <groupId>org.postgresql</groupId>
    <artifactId>postgresql</artifactId>
    <scope>runtime</scope>
</dependency>
<dependency>
    <groupId>org.flywaydb</groupId>
    <artifactId>flyway-core</artifactId>
</dependency>
<!-- Flyway 10+ (Boot 3.3+) tách hỗ trợ từng DB thành module riêng -->
<dependency>
    <groupId>org.flywaydb</groupId>
    <artifactId>flyway-database-postgresql</artifactId>
</dependency>
```

Chạy PostgreSQL bằng Docker:

```bash
docker run -d --name bookstore-db -p 5432:5432 \
  -e POSTGRES_DB=bookstore -e POSTGRES_USER=bookstore -e POSTGRES_PASSWORD=secret postgres:16
```

```yaml
spring:
  datasource:
    url: jdbc:postgresql://localhost:5432/bookstore
    username: bookstore
    password: ${DB_PASSWORD:secret}
    hikari:
      maximum-pool-size: 10
  jpa:
    open-in-view: false            # ⭐ tắt OSIV (giải thích ở phần Lỗi thường gặp)
    hibernate:
      ddl-auto: validate           # schema do Flyway quản lý; Hibernate chỉ kiểm tra
    properties:
      hibernate:
        default_batch_fetch_size: 50
        jdbc.batch_size: 50
        order_inserts: true
    show-sql: false
logging:
  level:
    org.hibernate.SQL: DEBUG                       # in SQL (dev)
    org.hibernate.orm.jdbc.bind: TRACE             # in giá trị tham số (Hibernate 6)
```

## 📚 Lý thuyết

### Kiến trúc

```
Spring Data JPA (Repository interface, query derivation, paging)
        │
        ▼
JPA API (jakarta.persistence: EntityManager, @Entity...)    ← đặc tả
        │
        ▼
Hibernate ORM 6.x                                           ← implementation
        │
        ▼
JDBC + HikariCP ──► PostgreSQL
```

**Persistence Context** (first-level cache): trong một transaction, mỗi entity với cùng id chỉ có **một** instance; Hibernate theo dõi thay đổi (**dirty checking**) và tự `UPDATE` khi flush/commit — không cần gọi `save()` cho entity đã managed.

```
Trạng thái entity:  Transient ──persist──► Managed ──commit/clear/close──► Detached
                                             │
                                          remove
                                             ▼
                                          Removed
```

### 1. Entity & Mapping

```java
package com.example.bookstore.book;

import jakarta.persistence.*;

@Entity
@Table(name = "books",
       indexes = @Index(name = "idx_books_title", columnList = "title"),
       uniqueConstraints = @UniqueConstraint(name = "uk_books_isbn", columnNames = "isbn"))
@EntityListeners(AuditingEntityListener.class)
public class Book {

    @Id
    @GeneratedValue(strategy = GenerationType.SEQUENCE, generator = "book_seq")
    @SequenceGenerator(name = "book_seq", sequenceName = "book_seq", allocationSize = 50)
    private Long id;

    @Column(nullable = false, length = 255)
    private String title;

    @Column(nullable = false, length = 13, updatable = false)
    private String isbn;

    @Column(nullable = false, precision = 12, scale = 2)
    private BigDecimal price;

    @Column(nullable = false)
    private int stock;

    @Enumerated(EnumType.STRING)          // ⭐ luôn dùng STRING, không dùng ORDINAL
    @Column(nullable = false, length = 20)
    private BookStatus status = BookStatus.ACTIVE;

    @Version                               // optimistic locking
    private long version;

    @CreatedDate
    @Column(nullable = false, updatable = false)
    private Instant createdAt;

    @LastModifiedDate
    private Instant updatedAt;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "author_id", nullable = false)
    private Author author;

    protected Book() {}                    // JPA yêu cầu constructor không tham số (protected là đủ)

    public Book(String title, String isbn, BigDecimal price, int stock) { ... }

    // Hành vi nghiệp vụ trong entity (rich domain) thay vì setter tràn lan
    public void decreaseStock(int qty) {
        if (qty > stock) throw new OutOfStockException(title, stock);
        this.stock -= qty;
    }

    // getters ...
}
```

Bật auditing:

```java
@Configuration
@EnableJpaAuditing
public class JpaConfig {}
```

**Chiến lược sinh ID:**

| Strategy | Cơ chế | Batch insert | Ghi chú |
|----------|--------|--------------|---------|
| `IDENTITY` | Auto-increment của DB | ❌ (Hibernate phải insert ngay để lấy id) | Đơn giản, MySQL hay dùng |
| `SEQUENCE` ✅ | Sequence DB + `allocationSize` (pooled) | ✅ | Khuyến nghị cho PostgreSQL/Oracle |
| `UUID` | `@GeneratedValue(strategy = GenerationType.UUID)` | ✅ | Không lộ số lượng, phân tán; index lớn hơn |
| `TABLE` | Bảng giả lập sequence | ✅ nhưng chậm | Tránh dùng |

> **`equals/hashCode` cho entity**: không dùng Lombok `@Data`/`@EqualsAndHashCode` trên entity (gây vòng lặp với quan hệ, kích hoạt lazy load, hash thay đổi sau khi có id). Cách an toàn: so sánh theo id khi id khác null và `hashCode()` trả về hằng số theo class, hoặc dùng business key bất biến (ISBN).

**Không dùng record làm entity**: entity cần constructor không tham số, có thể mutable và được proxy — record là `final` và immutable. Record rất phù hợp làm **DTO/projection**.

**Repository:**

```java
public interface BookRepository extends JpaRepository<Book, Long> {

    // Query derivation từ tên method
    Optional<Book> findByIsbn(String isbn);
    Page<Book> findByTitleContainingIgnoreCase(String keyword, Pageable pageable);
    boolean existsByIsbn(String isbn);

    // JPQL
    @Query("select b from Book b where b.price between :min and :max and b.status = :status")
    List<Book> findInPriceRange(@Param("min") BigDecimal min, @Param("max") BigDecimal max,
                                @Param("status") BookStatus status);

    // Bulk update — bỏ qua persistence context, cần clear để tránh dữ liệu cũ
    @Modifying(clearAutomatically = true)
    @Query("update Book b set b.status = :status where b.stock = 0")
    int markOutOfStock(@Param("status") BookStatus status);
}
```

### 2. Relationships

Mô hình project:

```
Author 1 ────< N Book N >──── M Category
                  │
                  │ 1
                  ▼ N
User 1 ──< N Order 1 ──< N OrderItem
```

**Owning side**: phía có foreign key (`@JoinColumn`) là **owning side** — chỉ thay đổi ở phía này mới được ghi xuống DB. Phía kia dùng `mappedBy` (inverse side).

```java
@Entity
@Table(name = "authors")
public class Author {
    @Id @GeneratedValue(strategy = GenerationType.SEQUENCE)
    private Long id;

    private String name;

    @OneToMany(mappedBy = "author")             // inverse side; mặc định LAZY
    private List<Book> books = new ArrayList<>();

    // Helper giữ đồng bộ hai phía trong bộ nhớ
    public void addBook(Book book) {
        books.add(book);
        book.setAuthor(this);
    }
}
```

**Order — OrderItem: aggregate với cascade & orphanRemoval:**

```java
@Entity
@Table(name = "orders")                         // "order" là từ khóa SQL
public class Order {
    @Id @GeneratedValue(strategy = GenerationType.SEQUENCE)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "user_id")
    private User customer;

    @Enumerated(EnumType.STRING)
    private OrderStatus status = OrderStatus.PENDING;

    @OneToMany(mappedBy = "order", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<OrderItem> items = new ArrayList<>();

    private BigDecimal total = BigDecimal.ZERO;

    public void addItem(Book book, int qty) {
        OrderItem item = new OrderItem(this, book, qty, book.getPrice());
        items.add(item);
        total = total.add(book.getPrice().multiply(BigDecimal.valueOf(qty)));
    }

    public void removeItem(OrderItem item) {
        items.remove(item);                     // orphanRemoval → DELETE order_items row
        item.setOrder(null);
    }
}

@Entity
@Table(name = "order_items")
public class OrderItem {
    @Id @GeneratedValue(strategy = GenerationType.SEQUENCE)
    private Long id;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "order_id")
    private Order order;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "book_id")
    private Book book;

    private int quantity;
    private BigDecimal unitPrice;               // chụp giá tại thời điểm mua
}
```

**ManyToMany Book — Category:**

```java
@ManyToMany
@JoinTable(name = "book_categories",
        joinColumns = @JoinColumn(name = "book_id"),
        inverseJoinColumns = @JoinColumn(name = "category_id"))
private Set<Category> categories = new HashSet<>();   // dùng Set, tránh List với ManyToMany
```

> Nếu bảng nối cần thêm cột (ngày gán, thứ tự), hãy tách thành entity riêng với hai `@ManyToOne`.

**Fetch type mặc định & khuyến nghị:**

| Quan hệ | Mặc định JPA | Khuyến nghị |
|---------|--------------|-------------|
| `@ManyToOne` | **EAGER** ⚠️ | Đổi sang `LAZY` |
| `@OneToOne` | **EAGER** ⚠️ | `LAZY` (lưu ý phía inverse khó lazy) |
| `@OneToMany` | LAZY | Giữ LAZY |
| `@ManyToMany` | LAZY | Giữ LAZY |

**Cascade:**

| Loại | Ý nghĩa | Dùng khi |
|------|---------|----------|
| `PERSIST`, `MERGE` | Lưu con cùng cha | Cha "sở hữu" con (Order → OrderItem) |
| `REMOVE` | Xóa cha → xóa con | Chỉ cho quan hệ composition; **không** dùng cho `@ManyToOne`/`@ManyToMany` |
| `ALL` | Tất cả | Aggregate root → entity con |
| `orphanRemoval` | Gỡ con khỏi collection → DELETE | Con không tồn tại độc lập |

### 3. N+1 Problem

**Là gì?** Lấy danh sách N entity bằng **1** query, rồi khi truy cập quan hệ lazy của từng entity, Hibernate chạy thêm **N** query.

```java
@Transactional(readOnly = true)
public List<BookResponse> listAll() {
    List<Book> books = bookRepository.findAll();            // 1 query: select * from books
    return books.stream()
            .map(b -> new BookResponse(b.getId(), b.getTitle(), b.getIsbn(), b.getPrice(),
                    b.getAuthor().getName(),                // N query: select * from authors where id=?
                    b.getCreatedAt()))
            .toList();
}
```

```
select ... from books                         ← 1
select ... from authors where id=1            ← +1
select ... from authors where id=2            ← +1
...                                           ← tổng 1 + N query → chậm khi N lớn
```

> EAGER **không** giải quyết N+1: với `findAll()` (JPQL), Hibernate vẫn load quan hệ EAGER bằng các query riêng sau đó.

**Cách phát hiện**: bật log SQL ở dev; đếm query trong test (`hibernate.generate_statistics=true`, thư viện như datasource-proxy); APM.

**Giải pháp 1 — JOIN FETCH (JPQL):**

```java
@Query("select b from Book b join fetch b.author where b.status = :status")
List<Book> findAllWithAuthor(@Param("status") BookStatus status);

// Phân trang + fetch join collection: cần countQuery riêng
@Query(value = "select b from Book b join fetch b.author",
       countQuery = "select count(b) from Book b")
Page<Book> findPageWithAuthor(Pageable pageable);
```

**Giải pháp 2 — `@EntityGraph`** (khai báo, không cần viết JPQL):

```java
@EntityGraph(attributePaths = {"author", "categories"})
Page<Book> findByStatus(BookStatus status, Pageable pageable);

@EntityGraph(attributePaths = {"items", "items.book"})
Optional<Order> findWithItemsById(Long id);
```

**Giải pháp 3 — Batch fetching**: thay N query bằng ⌈N / batchSize⌉ query dạng `where id in (?, ?, ...)`.

```yaml
spring.jpa.properties.hibernate.default_batch_fetch_size: 50   # toàn cục
```

```java
@OneToMany(mappedBy = "author")
@BatchSize(size = 50)              // org.hibernate.annotations.BatchSize — theo từng quan hệ
private List<Book> books;
```

**Giải pháp 4 — DTO projection** (chỉ lấy đúng cột cần, không tạo entity managed):

```java
public record BookSummary(Long id, String title, BigDecimal price, String authorName) {}

@Query("""
       select new com.example.bookstore.book.BookSummary(b.id, b.title, b.price, a.name)
       from Book b join b.author a
       where lower(b.title) like lower(concat('%', :kw, '%'))
       """)
Page<BookSummary> searchSummaries(@Param("kw") String keyword, Pageable pageable);
```

**So sánh:**

| Giải pháp | Số query | Phân trang | Ưu | Nhược |
|-----------|----------|-----------|----|-------|
| JOIN FETCH | 1 | ⚠️ Với collection: Hibernate phân trang **trong bộ nhớ** (cảnh báo HHH90003004) | Kiểm soát rõ | Fetch nhiều collection → `MultipleBagFetchException`/tích Descartes |
| `@EntityGraph` | 1 | Như trên | Khai báo gọn, tái dùng repository method | Cùng giới hạn với collection |
| Batch size | 1 + ⌈N/size⌉ | ✅ an toàn | Bật toàn cục, ít sửa code | Không phải 1 query |
| DTO projection | 1 | ✅ | Nhanh nhất, ít dữ liệu | Không dùng để cập nhật |

**Quy tắc thực tế**: `@ManyToOne` → fetch join/EntityGraph thoải mái. Collection + phân trang → phân trang ID trước rồi fetch, hoặc dùng batch size. Màn hình chỉ đọc → DTO projection.

### 4. @Transactional

**Là gì?** Khai báo ranh giới transaction; Spring tạo **AOP proxy** (Bài 1) mở transaction trước method và commit/rollback sau đó.

```java
@Service
public class OrderService {

    private final OrderRepository orderRepository;
    private final BookRepository bookRepository;
    private final UserRepository userRepository;

    // constructor...

    @Transactional
    public OrderResponse placeOrder(Long userId, CreateOrderRequest req) {
        User user = userRepository.getReferenceById(userId);      // proxy, không query ngay
        Order order = new Order(user);
        for (OrderItemRequest item : req.items()) {
            Book book = bookRepository.findById(item.bookId())
                    .orElseThrow(() -> new ResourceNotFoundException("Book", item.bookId()));
            book.decreaseStock(item.quantity());                  // dirty checking → UPDATE khi commit
            order.addItem(book, item.quantity());
        }
        return OrderMapper.toResponse(orderRepository.save(order));
        // Exception RuntimeException bất kỳ → rollback toàn bộ (cả tồn kho)
    }

    @Transactional(readOnly = true)
    public OrderResponse getOrder(Long id) { ... }
}
```

**Đặt `@Transactional` ở đâu?** Ở **service** (ranh giới use case), không ở controller hay repository. Spring Data repository đã có transaction mặc định cho từng method (`readOnly = true` cho các method đọc của `SimpleJpaRepository`).

**Rollback rules:**

| Exception | Mặc định |
|-----------|----------|
| `RuntimeException`, `Error` | **Rollback** |
| Checked exception (`Exception`, `IOException`) | **Commit** ⚠️ |

```java
@Transactional(rollbackFor = Exception.class)        // rollback cả checked exception
@Transactional(noRollbackFor = EmailFailedException.class)
```

**Propagation:**

| Propagation | Có transaction sẵn | Không có | Dùng khi |
|-------------|-------------------|----------|----------|
| `REQUIRED` (mặc định) | Tham gia | Tạo mới | Hầu hết trường hợp |
| `REQUIRES_NEW` | **Treo** tx hiện tại, tạo tx mới độc lập | Tạo mới | Ghi audit log/outbox phải lưu kể cả khi tx chính rollback |
| `NESTED` | Savepoint trong tx hiện tại (JDBC) | Tạo mới | Rollback một phần |
| `SUPPORTS` | Tham gia | Chạy không tx | Đọc tùy chọn |
| `MANDATORY` | Tham gia | **Ném exception** | Bắt buộc phải gọi trong tx |
| `NOT_SUPPORTED` | Treo tx, chạy không tx | Chạy không tx | Tác vụ dài không cần tx |
| `NEVER` | **Ném exception** | Chạy không tx | Hiếm dùng |

```java
@Service
public class AuditService {
    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void record(String action, String detail) {
        auditRepository.save(new AuditLog(action, detail));   // commit riêng
    }
}
```

> ⚠️ `REQUIRES_NEW` chiếm **thêm một connection** trong khi connection của tx ngoài vẫn bị giữ → dễ cạn pool (deadlock pool) khi tải cao.

**"Transaction silently rolled back because it has been marked as rollback-only"**: method con (`REQUIRED`) ném RuntimeException → tx bị đánh dấu rollback-only; method cha bắt exception và tiếp tục → khi commit Spring ném `UnexpectedRollbackException`. Cách xử lý: không nuốt exception, hoặc để method con dùng `REQUIRES_NEW` nếu thực sự độc lập.

**⭐ Bẫy self-invocation:**

```java
@Service
public class OrderService {

    public void importOrders(List<CreateOrderRequest> requests) {
        for (var r : requests) {
            this.placeOrder(1L, r);          // ✖ gọi qua "this" → KHÔNG qua proxy → KHÔNG có transaction
        }
    }

    @Transactional
    public OrderResponse placeOrder(Long userId, CreateOrderRequest req) { ... }
}
```

```
Controller ─► [Proxy OrderService] ─► importOrders()  (không @Transactional → không mở tx)
                                         └─ this.placeOrder() ─► chạy thẳng, @Transactional bị bỏ qua
```

Cách khắc phục:

1. ✅ Tách method sang **bean khác** (`OrderPlacementService`) và inject vào.
2. Dùng `TransactionTemplate` (programmatic transaction):

```java
@Service
public class OrderImportService {
    private final TransactionTemplate tx;
    private final OrderService orderService;

    public OrderImportService(PlatformTransactionManager tm, OrderService orderService) {
        this.tx = new TransactionTemplate(tm);
        this.tx.setPropagationBehavior(TransactionDefinition.PROPAGATION_REQUIRES_NEW);
        this.orderService = orderService;
    }

    public void importOrders(List<CreateOrderRequest> requests) {
        for (var r : requests) {
            tx.executeWithoutResult(status -> orderService.placeOrder(1L, r)); // mỗi đơn 1 tx riêng
        }
    }
}
```

3. Self-inject (`@Lazy` inject chính nó) hoặc `AopContext.currentProxy()` — chạy được nhưng là code smell.

Các trường hợp khác `@Transactional` **không** có tác dụng: method `private`/`final`/`static`; bean không do Spring quản lý (`new OrderService()`); exception bị bắt trong method; checked exception (commit); gọi trong thread khác (`@Async`, `CompletableFuture`) — transaction gắn với thread.

**`readOnly = true`:**

- Hibernate đặt flush mode `MANUAL` → **bỏ dirty checking** và snapshot → tiết kiệm CPU/bộ nhớ.
- Gợi ý driver/DB (`Connection.setReadOnly(true)`); có thể dùng để định tuyến sang **read replica** (qua `AbstractRoutingDataSource`/`LazyConnectionDataSourceProxy`).
- **Không phải** cơ chế bảo mật: không đảm bảo chặn mọi lệnh ghi ở mọi DB.
- Pattern phổ biến: `@Transactional(readOnly = true)` trên class service, `@Transactional` trên các method ghi.

**Isolation level** (`isolation = Isolation.READ_COMMITTED`...) và **locking**:

```java
@Lock(LockModeType.PESSIMISTIC_WRITE)                  // SELECT ... FOR UPDATE
@Query("select b from Book b where b.id = :id")
Optional<Book> findByIdForUpdate(@Param("id") Long id);
```

| | Optimistic (`@Version`) | Pessimistic (`FOR UPDATE`) |
|--|------------------------|---------------------------|
| Cơ chế | So sánh version khi UPDATE; lệch → `OptimisticLockingFailureException` | Khóa dòng tới khi commit |
| Phù hợp | Ít xung đột, đọc nhiều | Xung đột cao (trừ tồn kho flash sale) |
| Nhược | Phải retry | Giảm throughput, nguy cơ deadlock |

### 5. Flyway/Liquibase

**Vì sao cần migration tool?** `ddl-auto=update` không xóa cột, không đổi kiểu an toàn, không có lịch sử, không review được → **không dùng ở production**. Migration tool quản lý schema như code: versioned, review qua PR, chạy tự động khi khởi động, nhất quán mọi môi trường.

**Flyway**: file SQL đặt tên `V<version>__<mô_tả>.sql` trong `src/main/resources/db/migration`.

```
db/migration/
├── V1__create_authors_and_books.sql
├── V2__create_orders.sql
├── V3__add_book_status.sql
└── R__refresh_views.sql        ← repeatable: chạy lại khi checksum thay đổi
```

```sql
-- V1__create_authors_and_books.sql
create sequence author_seq start with 1 increment by 50;
create sequence book_seq start with 1 increment by 50;

create table authors (
    id   bigint primary key,
    name varchar(255) not null
);

create table books (
    id          bigint primary key,
    title       varchar(255)   not null,
    isbn        varchar(13)    not null,
    price       numeric(12, 2) not null check (price > 0),
    stock       int            not null default 0,
    version     bigint         not null default 0,
    created_at  timestamptz    not null,
    updated_at  timestamptz,
    author_id   bigint         not null references authors (id),
    constraint uk_books_isbn unique (isbn)
);
create index idx_books_title on books (title);
create index idx_books_author on books (author_id);   -- ⭐ PostgreSQL không tự tạo index cho FK
```

```sql
-- V3__add_book_status.sql
alter table books add column status varchar(20) not null default 'ACTIVE';
```

```yaml
spring:
  flyway:
    enabled: true
    locations: classpath:db/migration
    baseline-on-migrate: false     # true khi áp Flyway lên DB đã có sẵn dữ liệu
```

Flyway lưu lịch sử trong bảng `flyway_schema_history` (version, checksum, thời gian). **Không bao giờ sửa** file migration đã chạy — checksum thay đổi → lỗi validate. Muốn đổi, tạo version mới.

**Liquibase**: changelog dạng YAML/XML/SQL, có changeSet với `id` + `author`, hỗ trợ rollback, precondition, diff.

```yaml
# src/main/resources/db/changelog/db.changelog-master.yaml
databaseChangeLog:
  - changeSet:
      id: 1
      author: bookstore
      changes:
        - createTable:
            tableName: authors
            columns:
              - column: { name: id, type: bigint, constraints: { primaryKey: true } }
              - column: { name: name, type: varchar(255), constraints: { nullable: false } }
```

| | Flyway | Liquibase |
|--|--------|-----------|
| Định dạng | SQL thuần (chính), Java | YAML/XML/JSON/SQL |
| Độc lập DB | Không (SQL theo DB) | Có (changeSet trừu tượng) |
| Rollback | Bản trả phí (undo) | Có trong bản miễn phí |
| Học | Rất dễ | Phức tạp hơn |
| Phù hợp | Team quen SQL, một loại DB | Nhiều DB, cần rollback/diff |

> Migration an toàn khi zero-downtime: thêm cột nullable/có default → deploy code dùng cột mới → backfill → mới thêm `NOT NULL`/xóa cột cũ ở release sau (expand–contract).

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Nguyên nhân | Khắc phục |
|-----|-------------|-----------|
| `LazyInitializationException` | Truy cập quan hệ lazy sau khi tx/session đóng | Fetch join/EntityGraph/DTO trong tx; **không** bật EAGER để "chữa" |
| N+1 | Lazy load trong vòng lặp | Fetch join, EntityGraph, batch size, projection |
| `MultipleBagFetchException` | Fetch join ≥ 2 `List` cùng lúc | Dùng `Set`, hoặc fetch từng collection bằng query riêng |
| OSIV bật (mặc định `true`) | Connection giữ suốt request, lazy load ở tầng view → N+1 ẩn | `spring.jpa.open-in-view=false` |
| `ddl-auto=update/create` ở prod | Mất dữ liệu, schema lệch | `validate` + Flyway |
| `@Transactional` không chạy | Self-invocation, method private, checked exception | Tách bean, `rollbackFor`, method public |
| Gọi API ngoài trong transaction | Giữ connection + lock lâu | Gọi ngoài tx, dùng outbox pattern |
| `CascadeType.REMOVE` trên `@ManyToMany` | Xóa nhầm dữ liệu dùng chung | Chỉ cascade cho composition |
| `findAll()` trên bảng lớn | Hết bộ nhớ | Phân trang, stream, projection |
| `toString()`/JSON trên entity có quan hệ hai chiều | Vòng lặp vô hạn | Không serialize entity; loại trừ quan hệ khỏi `toString` |

Best practices:

- ✅ Mọi `@ManyToOne`/`@OneToOne` để `LAZY`; quyết định fetch theo từng use case.
- ✅ `@Transactional(readOnly = true)` mặc định cho service, ghi đè cho method ghi.
- ✅ Giữ transaction **ngắn**; không gọi HTTP/gửi mail trong transaction.
- ✅ Dùng `@Version` cho entity có cập nhật đồng thời (tồn kho, số dư).
- ✅ Đánh index cho FK và cột lọc/sắp xếp thường dùng.
- ✅ Test repository bằng `@DataJpaTest` + Testcontainers (PostgreSQL thật).

## 💼 Câu hỏi phỏng vấn

**1. JPA, Hibernate và Spring Data JPA khác nhau thế nào?**
<details><summary>Đáp án</summary>

JPA (Jakarta Persistence) là đặc tả (interface, annotation). Hibernate là implementation phổ biến nhất của JPA. Spring Data JPA là lớp trừu tượng trên JPA: repository interface tự sinh implementation, query derivation, paging, auditing — bên dưới vẫn dùng `EntityManager` của Hibernate.
</details>

**2. N+1 problem là gì và cách xử lý?**
<details><summary>Đáp án</summary>

1 query lấy danh sách N entity, sau đó N query để load quan hệ lazy của từng phần tử. Xử lý: `JOIN FETCH`, `@EntityGraph`, batch fetching (`default_batch_fetch_size`/`@BatchSize`), DTO projection. Đổi sang EAGER không giải quyết được và còn làm tệ hơn ở các use case khác.
</details>

**3. Vì sao fetch join collection kết hợp phân trang nguy hiểm?**
<details><summary>Đáp án</summary>

Join với collection làm nhân bản dòng của entity cha, nên SQL `LIMIT` không còn đúng theo số entity cha. Hibernate cảnh báo và thực hiện phân trang trong bộ nhớ (load toàn bộ kết quả) → có thể hết RAM. Giải pháp: phân trang ID trước rồi fetch theo ID, hoặc dùng batch fetching.
</details>

**4. Giải thích bẫy self-invocation với `@Transactional`.**
<details><summary>Đáp án</summary>

`@Transactional` được thực thi bằng AOP proxy. Khi method A trong cùng class gọi `this.B()` (B có `@Transactional`), lời gọi không đi qua proxy nên không có transaction nào được mở cho B. Khắc phục: chuyển B sang bean khác, dùng `TransactionTemplate`, hoặc self-inject proxy (không khuyến khích).
</details>

**5. `REQUIRED` và `REQUIRES_NEW` khác nhau? Rủi ro của `REQUIRES_NEW`?**
<details><summary>Đáp án</summary>

`REQUIRED` tham gia tx hiện có (cùng commit/rollback). `REQUIRES_NEW` treo tx hiện có và mở tx mới độc lập — commit/rollback riêng. Rủi ro: cần thêm connection trong khi tx ngoài vẫn giữ connection → cạn connection pool khi tải cao; ngoài ra tx trong không thấy dữ liệu chưa commit của tx ngoài.
</details>

**6. Mặc định `@Transactional` rollback khi nào?**
<details><summary>Đáp án</summary>

Khi có unchecked exception (`RuntimeException`) hoặc `Error`. Checked exception mặc định **commit**. Dùng `rollbackFor`/`noRollbackFor` để thay đổi.
</details>

**7. `readOnly = true` làm gì?**
<details><summary>Đáp án</summary>

Hibernate đặt flush mode MANUAL, bỏ snapshot/dirty checking → giảm bộ nhớ và CPU; JDBC connection được gợi ý read-only, có thể dùng để route sang read replica. Không phải cơ chế bảo mật đảm bảo không ghi.
</details>

**8. Open Session In View là gì, vì sao nên tắt?**
<details><summary>Đáp án</summary>

OSIV giữ EntityManager (và thường cả connection) mở đến khi render xong response, cho phép lazy load ở controller/serialization. Nó che giấu N+1, giữ connection lâu làm giảm khả năng chịu tải. Spring Boot bật mặc định và log cảnh báo; nên đặt `spring.jpa.open-in-view=false` và fetch đủ dữ liệu trong service.
</details>

**9. Optimistic và pessimistic locking khác nhau?**
<details><summary>Đáp án</summary>

Optimistic: không khóa, dùng cột `@Version`; khi UPDATE kiểm tra version, nếu đã bị người khác đổi thì ném `OptimisticLockingFailureException` → retry. Phù hợp xung đột thấp. Pessimistic: `SELECT ... FOR UPDATE` khóa dòng tới khi commit; phù hợp xung đột cao nhưng giảm throughput, có nguy cơ deadlock.
</details>

**10. Vì sao không nên dùng `ddl-auto=update` ở production? Flyway khác Liquibase thế nào?**
<details><summary>Đáp án</summary>

`update` không có lịch sử/review, không xử lý đổi tên/xóa cột/đổi kiểu an toàn, có thể tạo schema khác nhau giữa môi trường. Flyway: migration SQL có version, đơn giản. Liquibase: changelog trừu tượng (YAML/XML), độc lập DB, hỗ trợ rollback/diff trong bản miễn phí. Cả hai lưu lịch sử trong bảng riêng và chạy tự động khi khởi động.
</details>

## 🏋️ Bài tập

**Cơ bản**
1. Chuyển `Book`, `Author` thành entity, tạo `V1__create_authors_and_books.sql`, đặt `ddl-auto=validate`. Viết `BookRepository` với `findByIsbn`, `findByTitleContainingIgnoreCase(..., Pageable)`.
2. Bật auditing (`createdAt`, `updatedAt`) và `@Version` cho `Book`.

**Trung bình**
3. Tạo `Order`, `OrderItem`, `Category` + migration `V2`, `V3`. Viết `OrderService.placeOrder` trừ tồn kho trong một transaction; ném `OutOfStockException` và chứng minh tồn kho được rollback.
4. Tái hiện N+1 ở `GET /api/v1/books` (log SQL), sau đó sửa bằng 3 cách (fetch join, `@EntityGraph`, `default_batch_fetch_size`) và so sánh số query.

**Nâng cao**
5. Viết `@DataJpaTest` + Testcontainers PostgreSQL kiểm tra số query của `findByStatus` (dùng `Statistics` của Hibernate) luôn ≤ 2.
6. Tái hiện bẫy self-invocation (`importOrders` gọi `placeOrder`), viết test chứng minh không có rollback; sửa bằng tách bean và bằng `TransactionTemplate`. Thêm `AuditService` với `REQUIRES_NEW` ghi log kể cả khi đặt hàng thất bại.
7. Mô phỏng 2 thread cùng mua cuốn sách cuối cùng: so sánh kết quả với `@Version` (optimistic + retry) và `PESSIMISTIC_WRITE`.

## 🔗 Tài liệu tham khảo

- [Spring Data JPA Reference](https://docs.spring.io/spring-data/jpa/reference/)
- [Spring Framework Reference — Transaction Management](https://docs.spring.io/spring-framework/reference/data-access/transaction.html)
- [Spring Boot Reference — Database Initialization / Flyway](https://docs.spring.io/spring-boot/how-to/data-initialization.html)
- [Spring Guides — Accessing Data with JPA](https://spring.io/guides/gs/accessing-data-jpa/)
- [Hibernate ORM User Guide](https://docs.jboss.org/hibernate/orm/6.5/userguide/html_single/Hibernate_User_Guide.html)
- [Flyway Documentation](https://documentation.red-gate.com/fd/)
- [Liquibase Documentation](https://docs.liquibase.com/)
- [Baeldung — Transaction Propagation and Isolation in Spring @Transactional](https://www.baeldung.com/spring-transactional-propagation-isolation)
