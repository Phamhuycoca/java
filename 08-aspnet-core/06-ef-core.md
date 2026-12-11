# Bài 6: EF Core ⭐

> Giai đoạn C#-2: ASP.NET Core Backend · [← Bài trước](05-error-handling.md) · [Roadmap](ROADMAP.md) · [Bài sau →](07-data-access-advanced.md)

> 📌 **Nên học trước:** [Chuyên đề Database Index](../05-database-index/ROADMAP.md) (B-Tree, composite index, execution plan) và [LINQ: `IEnumerable` vs `IQueryable`](../07-csharp-core/10-linq.md). Bài này giả định bạn biết vì sao query chậm và index giúp thế nào.

## 🎯 Mục tiêu

- Hiểu **`DbContext`** (Unit of Work + identity map), lifetime của nó trong DI và vì sao nó **không thread-safe**.
- Ánh xạ entity bằng **Fluent API** + `IEntityTypeConfiguration<T>`, cấu hình quan hệ, delete behavior, enum, `decimal`.
- Quản lý schema bằng **migrations** (`dotnet ef`), biết cách áp migration an toàn ở production.
- Hiểu **change tracking**, khi nào dùng **`AsNoTracking`**.
- ⭐ Nhận diện và khắc phục **N+1** bằng `Include`, split query, **projection**.
- Dùng **transaction** (ngầm định và tường minh) và **concurrency token** (`xmin` của PostgreSQL / `rowversion` của SQL Server).

## 🧰 Chuẩn bị

**Trạng thái BookstoreApi trước bài này** (sau bài 1–5):

```
BookstoreApi/
├── Program.cs                         ← Options, FluentValidation filter, GlobalExceptionHandler
├── Common/Errors/                     ← NotFoundException, ConflictException
├── Common/Options/BookstoreOptions.cs ← section "Bookstore"
└── Features/Books/
    ├── Book.cs, BookDtos.cs
    ├── IBookService.cs
    ├── InMemoryBookService.cs         ← dữ liệu nằm trong List<Book>, mất khi restart
    └── BookEndpoints.cs               ← MapGroup("/api/books") CRUD
```

Mục tiêu bài này: thay `InMemoryBookService` bằng PostgreSQL thật qua EF Core, thêm `Order`/`OrderItem`, và đặt hàng an toàn khi nhiều người mua cùng lúc.

**Package & công cụ:**

```bash
dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL
dotnet add package Microsoft.EntityFrameworkCore.Design      # cần cho dotnet ef migrations
dotnet add package EFCore.NamingConventions                  # bảng/cột snake_case cho PostgreSQL

dotnet tool install --global dotnet-ef                        # CLI migration (một lần trên máy)
```

> Phiên bản EF Core đi theo .NET: .NET 10 → EF Core 10, Npgsql provider 10.x. Project .NET 8 dùng EF Core 8 + Npgsql 8 — mọi API trong bài đều có từ EF Core 8 trừ chỗ ghi chú.

**PostgreSQL bằng Docker** (giống phần Spring Boot):

```bash
docker run -d --name bookstore-db -p 5432:5432 \
  -e POSTGRES_DB=bookstore -e POSTGRES_USER=bookstore -e POSTGRES_PASSWORD=secret postgres:17
```

```json
// appsettings.Development.json
{
  "ConnectionStrings": {
    "Bookstore": "Host=localhost;Port=5432;Database=bookstore;Username=bookstore;Password=secret"
  },
  "Logging": {
    "LogLevel": {
      "Microsoft.EntityFrameworkCore.Database.Command": "Information"
    }
  }
}
```

> Ở production, password đặt trong user-secrets/biến môi trường (`ConnectionStrings__Bookstore`), không commit vào appsettings — xem bài 1.

## 📚 Lý thuyết

### Kiến trúc

```
 BookService / OrderService
        │  LINQ (IQueryable<T>)
        ▼
 DbContext  ── DbSet<Book>, DbSet<Order>...      ← Unit of Work + Change Tracker
        │  dịch Expression Tree → SQL
        ▼
 Database provider (Npgsql.EntityFrameworkCore.PostgreSQL)
        │
        ▼
 ADO.NET (NpgsqlConnection, connection pool) ──► PostgreSQL
```

- **`DbContext`**: một phiên làm việc với DB. Nó giữ **Change Tracker** — danh sách entity đã load/thêm và trạng thái của chúng. `SaveChanges()` so sánh và sinh `INSERT/UPDATE/DELETE` trong **một transaction**.
- **`DbSet<T>`**: điểm vào để query một loại entity (`IQueryable<T>`). Query chỉ chạy khi gặp `ToListAsync`, `FirstOrDefaultAsync`, `CountAsync`... (deferred execution).
- **Identity map**: trong một `DbContext`, cùng một `Book.Id` chỉ có **một** instance được track.

> ☕ **So với Spring:** `DbContext` ≈ `EntityManager`/persistence context, `DbSet<T>` ≈ `JpaRepository<T>` nhưng không cần khai báo interface; LINQ thay cho JPQL/query derivation. Khác lớn: EF Core **không có lazy loading mặc định** và **không có `@Transactional` AOP** — transaction là `SaveChanges` hoặc gọi tường minh. Xem [Spring Data JPA](../02-spring-boot/06-spring-data-jpa.md).

### 1. DbContext & lifetime

```csharp
// Infrastructure/Data/BookstoreDbContext.cs
using BookstoreApi.Features.Authors;
using BookstoreApi.Features.Books;
using BookstoreApi.Features.Orders;
using BookstoreApi.Features.Users;
using Microsoft.EntityFrameworkCore;

namespace BookstoreApi.Infrastructure.Data;

public class BookstoreDbContext(DbContextOptions<BookstoreDbContext> options) : DbContext(options)
{
    public DbSet<Book> Books => Set<Book>();
    public DbSet<Author> Authors => Set<Author>();
    public DbSet<Order> Orders => Set<Order>();
    public DbSet<OrderItem> OrderItems => Set<OrderItem>();
    public DbSet<User> Users => Set<User>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // Quét mọi class IEntityTypeConfiguration<T> trong assembly
        modelBuilder.ApplyConfigurationsFromAssembly(typeof(BookstoreDbContext).Assembly);
    }
}
```

```csharp
// Program.cs
var connectionString = builder.Configuration.GetConnectionString("Bookstore")
    ?? throw new InvalidOperationException("Missing connection string 'Bookstore'");

builder.Services.AddDbContext<BookstoreDbContext>(options =>
{
    options.UseNpgsql(connectionString, npgsql => npgsql.EnableRetryOnFailure(maxRetryCount: 3))
           .UseSnakeCaseNamingConvention();          // Book.CreatedAt → cột created_at

    if (builder.Environment.IsDevelopment())
    {
        options.EnableSensitiveDataLogging()          // log cả giá trị tham số — CHỈ dev
               .EnableDetailedErrors();
    }
});
```

| Điểm cần nhớ | Giải thích |
|--------------|-----------|
| `AddDbContext` đăng ký **Scoped** | Một `DbContext` cho mỗi HTTP request → khớp "một request = một unit of work" |
| **Không thread-safe** | Không chạy 2 query song song trên cùng context (`Task.WhenAll` hai query → `InvalidOperationException: A second operation was started...`) |
| Không inject vào Singleton | Captive dependency (bài 2): context sống mãi, change tracker phình to, dữ liệu cũ. Trong singleton/background service dùng `IDbContextFactory<T>` hoặc `IServiceScopeFactory` |
| `AddDbContextPool` | Tái sử dụng instance context (reset state) → giảm allocation khi tải rất cao; context không được giữ state riêng |
| `EnableRetryOnFailure` | Execution strategy tự retry lỗi tạm thời (mất kết nối, failover) — ảnh hưởng cách viết transaction tường minh (mục 7) |

### 2. Entity & Mapping

EF Core suy ra mapping theo **convention**: property `Id` là khóa chính (identity), `AuthorId` + navigation `Author` là khóa ngoại, `string` không nullable → `NOT NULL`. Bạn chỉ cấu hình phần khác convention.

Ba cách cấu hình (ưu tiên từ thấp → cao): convention < Data Annotations (`[MaxLength]`, `[Required]`) < **Fluent API**. Bài này dùng Fluent API tách riêng từng file `IEntityTypeConfiguration<T>` — entity sạch, không phụ thuộc EF.

```csharp
// Features/Books/Book.cs
using BookstoreApi.Features.Authors;

namespace BookstoreApi.Features.Books;

public class Book
{
    public int Id { get; set; }
    public string Title { get; set; } = "";
    public string Isbn { get; set; } = "";
    public decimal Price { get; set; }
    public int Stock { get; set; }
    public int AuthorId { get; set; }
    public Author Author { get; set; } = null!;   // EF gán khi load; null! tắt cảnh báo nullable
    public DateTimeOffset CreatedAt { get; set; }
    public uint Version { get; set; }              // concurrency token → cột hệ thống xmin (mục 8)
}
```

```csharp
// Infrastructure/Data/Configurations/BookConfiguration.cs
using BookstoreApi.Features.Books;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Metadata.Builders;

namespace BookstoreApi.Infrastructure.Data.Configurations;

public class BookConfiguration : IEntityTypeConfiguration<Book>
{
    public void Configure(EntityTypeBuilder<Book> builder)
    {
        builder.ToTable("books");
        builder.HasKey(b => b.Id);

        builder.Property(b => b.Title).HasMaxLength(255).IsRequired();
        builder.Property(b => b.Isbn).HasMaxLength(13).IsRequired();
        builder.HasIndex(b => b.Isbn).IsUnique();
        builder.HasIndex(b => new { b.Title, b.Id });          // phục vụ sort + keyset pagination (bài 7)

        builder.Property(b => b.Price).HasPrecision(12, 2);    // numeric(12,2) — không để mặc định
        builder.Property(b => b.CreatedAt).HasDefaultValueSql("now()");
        builder.ToTable(t => t.HasCheckConstraint("ck_books_stock", "stock >= 0"));

        builder.Property(b => b.Version).IsRowVersion();       // Npgsql: uint + IsRowVersion → xmin

        builder.HasOne(b => b.Author)
               .WithMany(a => a.Books)
               .HasForeignKey(b => b.AuthorId)
               .OnDelete(DeleteBehavior.Restrict);             // không cho xóa tác giả còn sách
    }
}
```

Trích SQL migration sinh ra: `price numeric(12,2) NOT NULL`, `created_at timestamp with time zone NOT NULL DEFAULT (now())`, `CONSTRAINT ck_books_stock CHECK (stock >= 0)`, `FOREIGN KEY (author_id) REFERENCES authors (id) ON DELETE RESTRICT`, cùng các index:

```sql
CREATE INDEX ix_books_author_id ON books (author_id);   -- EF tự tạo index cho FK
CREATE UNIQUE INDEX ix_books_isbn ON books (isbn);
CREATE INDEX ix_books_title_id ON books (title, id);
```

> 💡 Khác Hibernate + PostgreSQL: **EF Core tự tạo index cho mọi foreign key**. Index còn lại (lọc, sắp xếp, composite) vẫn là việc của bạn — áp dụng [composite index](../05-database-index/04-composite-index.md) và [đọc execution plan](../05-database-index/08-execution-plan.md).

**Những mapping hay sai:**

| Kiểu | Cấu hình nên dùng | Vì sao |
|------|-------------------|--------|
| `decimal` | `HasPrecision(12, 2)` | Không cấu hình → `numeric` không giới hạn (PG) hoặc `decimal(18,2)` + cảnh báo (SQL Server) |
| `enum` | `HasConversion<string>()` + `HasMaxLength(20)` | Lưu `"Paid"` thay vì `1` → thêm/đổi thứ tự enum không làm hỏng dữ liệu |
| `DateTimeOffset` | `timestamptz` | ⚠️ Npgsql 6+ chỉ chấp nhận **offset 0** khi ghi `timestamptz` → luôn dùng `TimeProvider.GetUtcNow()` / `ToUniversalTime()` |
| `string` | `HasMaxLength(n)` | Không cấu hình → `text` (PG) / `nvarchar(max)` (SQL Server — không index được) |
| Tên bảng/cột | `UseSnakeCaseNamingConvention()` | PostgreSQL phân biệt hoa/thường với tên có dấu ngoặc kép; snake_case giúp viết SQL tay (Dapper — bài 7) dễ hơn |

### 3. Quan hệ

```
Author 1 ────< N Book
                  │ 1
                  ▼ N
User 1 ──< N Order 1 ──< N OrderItem
```

```csharp
// Features/Orders/OrderStatus.cs
public enum OrderStatus { Pending, Paid, Shipped, Delivered, Cancelled }

// Features/Orders/Order.cs  (namespace BookstoreApi.Features.Orders)

public class Order
{
    public int Id { get; set; }
    public int UserId { get; set; }
    public OrderStatus Status { get; set; } = OrderStatus.Pending;
    public DateTimeOffset CreatedAt { get; set; }
    public List<OrderItem> Items { get; set; } = [];
    public decimal Total { get; set; }

    // Hành vi nghiệp vụ nằm trong aggregate root, giữ Total luôn khớp với Items
    public void AddItem(int bookId, int quantity, decimal unitPrice)
    {
        Items.Add(new OrderItem { BookId = bookId, Quantity = quantity, UnitPrice = unitPrice });
        Total += quantity * unitPrice;
    }
}

// Features/Orders/OrderItem.cs
public class OrderItem
{
    public int Id { get; set; }
    public int OrderId { get; set; }
    public int BookId { get; set; }
    public int Quantity { get; set; }
    public decimal UnitPrice { get; set; }      // chụp giá tại thời điểm mua
    public Book Book { get; set; } = null!;     // navigation chỉ để đọc tên sách khi projection
}
```

```csharp
// Infrastructure/Data/Configurations/OrderConfiguration.cs
public class OrderConfiguration : IEntityTypeConfiguration<Order>
{
    public void Configure(EntityTypeBuilder<Order> builder)
    {
        builder.ToTable("orders");                         // "order" là từ khóa SQL
        builder.Property(o => o.Status).HasConversion<string>().HasMaxLength(20);
        builder.Property(o => o.Total).HasPrecision(12, 2);
        builder.Property(o => o.CreatedAt).HasDefaultValueSql("now()");

        builder.HasOne<User>().WithMany()                  // không cần navigation Order.User
               .HasForeignKey(o => o.UserId)
               .OnDelete(DeleteBehavior.Restrict);
        builder.HasMany(o => o.Items).WithOne()
               .HasForeignKey(i => i.OrderId)
               .OnDelete(DeleteBehavior.Cascade);          // xóa order → xóa item (composition)
        builder.HasIndex(o => new { o.UserId, o.CreatedAt }); // "đơn của tôi, mới nhất trước"
    }
}

public class OrderItemConfiguration : IEntityTypeConfiguration<OrderItem>
{
    public void Configure(EntityTypeBuilder<OrderItem> builder)
    {
        builder.ToTable("order_items");
        builder.Property(i => i.UnitPrice).HasPrecision(12, 2);
        builder.HasOne(i => i.Book).WithMany()
               .HasForeignKey(i => i.BookId)
               .OnDelete(DeleteBehavior.Restrict);
    }
}
```

`AuthorConfiguration` và `UserConfiguration` (unique index trên `Email`, `Role` mặc định `"Customer"`) viết tương tự.

**`DeleteBehavior`:**

| Giá trị | DB | Khi nào dùng |
|---------|----|-------------|
| `Cascade` | `ON DELETE CASCADE` | Con không tồn tại độc lập (Order → OrderItem) |
| `Restrict` / `NoAction` | Chặn xóa cha khi còn con | Dữ liệu dùng chung (Author → Book, Book → OrderItem) |
| `SetNull` | Đặt FK = NULL | FK nullable, quan hệ tùy chọn |
| `ClientCascade` | Không ở DB, EF xóa các con **đang được track** | Hiếm dùng; DB không hỗ trợ cascade |

> Many-to-many (ví dụ `Book` ↔ `Category`): EF Core 5+ hỗ trợ **skip navigation** — chỉ cần `List<Category> Categories` ở `Book` và `List<Book> Books` ở `Category`, EF tự tạo bảng nối. Cần thêm cột ở bảng nối → tạo entity riêng (`BookCategory`).

### 4. Migrations

Migration = file C# mô tả thay đổi schema, sinh ra bằng cách **so sánh model hiện tại với `ModelSnapshot`**.

```bash
dotnet ef migrations add InitialCreate --output-dir Infrastructure/Data/Migrations
dotnet ef database update                      # áp vào DB của connection string hiện tại
dotnet ef migrations script --idempotent -o migrate.sql   # SQL để DBA review / CI chạy
dotnet ef migrations bundle -o efbundle        # file thực thi tự chứa, chạy trong pipeline
dotnet ef migrations remove                    # xóa migration CHƯA áp dụng gần nhất
```

```
Infrastructure/Data/Migrations/
├── 20261211083000_InitialCreate.cs            ← Up() / Down()
├── 20261211083000_InitialCreate.Designer.cs
└── BookstoreDbContextModelSnapshot.cs         ← "ảnh chụp" model hiện tại, KHÔNG sửa tay
```

EF lưu lịch sử trong bảng `__EFMigrationsHistory`.

| Cách áp migration | Ưu | Nhược | Dùng khi |
|-------------------|----|-------|----------|
| `db.Database.MigrateAsync()` lúc startup | Đơn giản | Nhiều instance chạy cùng lúc → tranh nhau; app cần quyền DDL | Dev, demo |
| SQL script `--idempotent` | Review được, DBA chạy | Thêm bước thủ công | Môi trường có DBA |
| **Migration bundle** trong CI/CD | Một bước riêng trước khi deploy, không cần SDK | Phải dựng pipeline | ✅ Production (bài 15) |

```csharp
// Program.cs — chỉ ở Development
if (app.Environment.IsDevelopment())
{
    await using var scope = app.Services.CreateAsyncScope();
    var db = scope.ServiceProvider.GetRequiredService<BookstoreDbContext>();
    await db.Database.MigrateAsync();
}
```

> EF Core 9+ có `UseSeeding`/`UseAsyncSeeding` trong `AddDbContext` để seed dữ liệu mẫu chạy cùng `Migrate`/`EnsureCreated`. Với .NET 8, tự viết seeding trong khối trên.

> ☕ **So với Spring:** migration EF giống Flyway/Liquibase nhưng **sinh từ model C#** thay vì viết SQL tay. Luôn đọc file migration sinh ra trước khi commit — EF có thể hiểu "đổi tên cột" thành "xóa cột + thêm cột" (mất dữ liệu); khi đó sửa `Up()` thành `RenameColumn`.

### 5. Change Tracking & `AsNoTracking`

```
            Add()                       SaveChanges()
 (new) ────────────► Added ───────────────────────────► Unchanged
                                                          │   ▲
  query (tracking) ───────────────────────► Unchanged ────┘   │ SaveChanges()
                                              │ đổi property   │
                                              ▼                │
                                           Modified ───────────┘
                                              │ Remove()
                                              ▼
                                           Deleted ──SaveChanges()──► Detached
```

```csharp
var book = await db.Books.FirstAsync(b => b.Id == 1);   // tracked, Unchanged
book.Price = 99_000m;                                    // Change Tracker phát hiện → Modified
await db.SaveChangesAsync();                             // UPDATE books SET price = @p0 WHERE id = @p1 AND xmin = @p2
```

Không cần gọi `Update()` cho entity đã tracked — chỉ cần sửa property. `db.Update(entity)` dùng cho entity **detached** (ví dụ nhận từ ngoài), và nó đánh dấu **mọi** cột là Modified.

**Tracking tốn gì?** EF giữ snapshot giá trị gốc của từng entity để so sánh khi `SaveChanges`. Với API chỉ đọc, đó là CPU + bộ nhớ lãng phí.

| Cách query | Track? | Dùng khi |
|-----------|--------|----------|
| Mặc định | ✅ | Load để sửa rồi `SaveChanges` |
| `.AsNoTracking()` | ❌ | API chỉ đọc trả entity |
| `.AsNoTrackingWithIdentityResolution()` | ❌ nhưng gộp instance trùng id | Đọc graph có nhiều tham chiếu tới cùng entity |
| `.Select(...)` ra DTO | ❌ (projection không track) | ✅ API đọc — nhanh nhất |
| `optionsBuilder.UseQueryTrackingBehavior(NoTracking)` | ❌ toàn cục | App chủ yếu đọc; method ghi phải `.AsTracking()` |

`FindAsync(id)` kiểm tra Change Tracker trước, chỉ query DB khi chưa có — phù hợp khi load để sửa.

### 6. N+1 Problem ⭐

**Là gì?** 1 query lấy N dòng, sau đó thêm N query cho từng dòng. Trong EF Core, N+1 xuất hiện theo ba kiểu:

**Kiểu 1 — query trong vòng lặp** (phổ biến nhất):

```csharp
// ❌ 1 + N query
var orders = await db.Orders.Where(o => o.UserId == userId).ToListAsync(ct);
foreach (var order in orders)
{
    order.Items = await db.OrderItems.Where(i => i.OrderId == order.Id).ToListAsync(ct);
}
```

**Kiểu 2 — lazy loading proxies** (`UseLazyLoadingProxies()` + navigation `virtual`): truy cập `order.Items` trong vòng lặp → mỗi lần một query, giống Hibernate. EF Core **tắt mặc định**; đừng bật cho Web API.

**Kiểu 3 — "collection rỗng âm thầm"** (lỗi riêng của EF): không lazy loading, không `Include` → `order.Items` đơn giản là **rỗng**, không exception. Code trả về đơn hàng không có sản phẩm, Total vẫn > 0.

```
select ... from orders where user_id = 7          ← 1
select ... from order_items where order_id = 101  ← +1
select ... from order_items where order_id = 102  ← +1
...                                                ← N đơn → N+1 round-trip
```

**Cách phát hiện:** bật log `Microsoft.EntityFrameworkCore.Database.Command` = `Information` (đã cấu hình ở trên) và đếm câu `Executed DbCommand`; trong test, đếm bằng `DbCommandInterceptor`; ở production, OpenTelemetry trace (bài 14) cho thấy hàng chục span SQL trong một request.

**Giải pháp 1 — `Include` / `ThenInclude` (eager loading):**

```csharp
var orders = await db.Orders
    .AsNoTracking()
    .Where(o => o.UserId == userId)
    .Include(o => o.Items)
        .ThenInclude(i => i.Book)
    .ToListAsync(ct);
```

```sql
SELECT o.id, o.created_at, o.status, o.total, o.user_id, t.id, t.book_id, ..., t.title, t.xmin
FROM orders AS o
LEFT JOIN (
    SELECT o0.id, o0.book_id, o0.order_id, o0.quantity, o0.unit_price, b.id AS id0, b.title, ...
    FROM order_items AS o0
    INNER JOIN books AS b ON o0.book_id = b.id
) AS t ON o.id = t.order_id
WHERE o.user_id = @userId
ORDER BY o.id, t.id
```

**Cartesian explosion**: `Include` nhiều collection cùng cấp (ví dụ `Author.Books` và `Author.Awards`) → JOIN nhân số dòng (10 sách × 10 giải = 100 dòng/tác giả). Giải pháp: **`AsSplitQuery()`** — EF chạy một query cho cha, một query cho mỗi collection:

```csharp
var orders = await db.Orders
    .Where(o => o.UserId == userId)
    .Include(o => o.Items)
    .AsSplitQuery()            // 2 query: orders, rồi order_items JOIN theo cùng điều kiện
    .ToListAsync(ct);
```

| | Single query (mặc định) | Split query |
|--|------------------------|-------------|
| Số round-trip | 1 | 1 + số collection |
| Dữ liệu trùng | Có (cột cha lặp ở mỗi dòng con) | Không |
| Nhất quán | Luôn nhất quán | Có thể lệch nếu dữ liệu đổi giữa các query (trừ khi trong transaction serializable/snapshot) |

**Giải pháp 2 — Projection (`Select`) ✅ cho API đọc:**

```csharp
var orders = await db.Orders
    .Where(o => o.UserId == userId)
    .OrderByDescending(o => o.CreatedAt)
    .Select(o => new OrderResponse(o.Id, o.Status, o.CreatedAt, o.Total,
        o.Items.Select(i => new OrderItemResponse(i.BookId, i.Book.Title, i.Quantity, i.UnitPrice)).ToList()))
    .ToListAsync(ct);
```

SQL sinh ra: **một** câu `SELECT o.id, ..., b.title FROM orders o LEFT JOIN (order_items JOIN books) ... ORDER BY o.created_at DESC, o.id`. Chỉ lấy đúng cột cần, không tracking, không cần `Include` (truy cập `i.Book.Title` trong `Select` tự sinh JOIN). `Include` bị **bỏ qua** khi bạn `Select` ra DTO.

**Giải pháp 3 — gom ID rồi query một lần** (khi dữ liệu đến từ nhiều nguồn):

```csharp
var bookIds = request.Items.Select(i => i.BookId).Distinct().ToList();
var books = await db.Books.Where(b => bookIds.Contains(b.Id)).ToDictionaryAsync(b => b.Id, ct);
// PostgreSQL: WHERE b.id = ANY (@bookIds) — 1 query thay vì N
```

| Giải pháp | Số query | Tracking | Dùng khi |
|-----------|----------|----------|----------|
| `Include` | 1 | Có (trừ `AsNoTracking`) | Load aggregate để **sửa** |
| `Include` + `AsSplitQuery` | 1 + k | Có | Nhiều collection, dữ liệu lớn |
| Projection `Select` | 1 | Không | ✅ Endpoint chỉ đọc |
| `Contains` theo danh sách ID | 1 | Tùy | Batch theo input |

> ☕ **So với Spring:** `Include` ≈ `JOIN FETCH`/`@EntityGraph`, `AsSplitQuery` gần giống batch fetching, projection `Select` ≈ DTO projection `select new ...`. EF Core không có `LazyInitializationException` — thay vào đó là collection rỗng âm thầm, khó phát hiện hơn.

### 7. Transaction

**Mặc định:** mỗi lần `SaveChangesAsync()` chạy trong **một transaction**. Thêm order + 3 item + trừ tồn kho 3 sách rồi gọi `SaveChangesAsync()` một lần → tất cả thành công hoặc tất cả rollback. Đa số use case chỉ cần như vậy.

**Transaction tường minh** — khi cần nhiều `SaveChanges` hoặc trộn `SaveChanges` với `ExecuteUpdate`/SQL tay:

```csharp
public async Task CancelAsync(int orderId, int userId, CancellationToken ct)
{
    // EnableRetryOnFailure bật → phải bọc transaction trong execution strategy,
    // để khi retry thì chạy lại CẢ khối, không phải từng câu lệnh
    var strategy = db.Database.CreateExecutionStrategy();
    await strategy.ExecuteAsync(async () =>
    {
        await using var tx = await db.Database.BeginTransactionAsync(ct);

        var order = await db.Orders.Include(o => o.Items)
            .FirstOrDefaultAsync(o => o.Id == orderId && o.UserId == userId, ct)
            ?? throw new NotFoundException($"Order {orderId} not found");
        if (order.Status != OrderStatus.Pending)
            throw new ConflictException($"Order {orderId} is {order.Status}, cannot cancel");

        order.Status = OrderStatus.Cancelled;
        await db.SaveChangesAsync(ct);

        foreach (var item in order.Items)
        {
            await db.Books.Where(b => b.Id == item.BookId)
                .ExecuteUpdateAsync(s => s.SetProperty(b => b.Stock, b => b.Stock + item.Quantity), ct);
        }

        await tx.CommitAsync(ct);   // exception trước dòng này → DisposeAsync tự rollback
    });
}
```

Không có `CreateExecutionStrategy()` mà vẫn bật retry, EF ném `InvalidOperationException: The configured execution strategy 'NpgsqlRetryingExecutionStrategy' does not support user-initiated transactions`.

- Isolation level: `BeginTransactionAsync(IsolationLevel.Serializable, ct)`; mặc định PostgreSQL là **Read Committed**.
- `TransactionScope` (ambient transaction) có hỗ trợ nhưng nhớ `TransactionScopeAsyncFlowOption.Enabled` khi dùng async; ít dùng trong code mới.
- **Không** gọi HTTP API, gửi email trong transaction — giữ connection và lock lâu. Bài 11 dùng outbox để xử lý "lưu đơn + gửi mail".

> ☕ **So với Spring:** không có `@Transactional` → không có bẫy self-invocation, proxy, rollback rules cho checked exception. Đổi lại bạn phải tự nhớ: một use case = một `SaveChanges`, hoặc mở transaction tường minh.

### 8. Concurrency token (optimistic concurrency)

Hai khách cùng mua cuốn sách cuối cùng:

```
T1: SELECT stock → 1             T2: SELECT stock → 1
T1: stock = 0, UPDATE ✓          T2: stock = 0, UPDATE ✓   ← bán 2 cuốn, kho chỉ có 1 (lost update)
```

Với concurrency token, EF thêm điều kiện version vào `UPDATE`:

```sql
UPDATE books SET stock = @p0 WHERE id = @p1 AND xmin = @p2;   -- T2: 0 dòng bị ảnh hưởng
```

Số dòng = 0 → EF ném **`DbUpdateConcurrencyException`**, transaction rollback.

| Database | Cấu hình | Cơ chế |
|----------|----------|--------|
| PostgreSQL | `uint Version` + `.IsRowVersion()` | Map vào cột hệ thống **`xmin`** (id transaction ghi dòng cuối) — không cần thêm cột |
| SQL Server | `byte[] RowVersion` + `.IsRowVersion()` (hoặc `[Timestamp]`) | Kiểu `rowversion`, DB tự tăng |
| Bất kỳ | `.IsConcurrencyToken()` trên property thường (`Guid Version`) | App tự đổi giá trị mỗi lần cập nhật |

Xử lý exception:

```csharp
try
{
    await db.SaveChangesAsync(ct);
}
catch (DbUpdateConcurrencyException)
{
    // Chiến lược 1: báo client 409, để client tải lại (UI chỉnh sửa sách)
    throw new ConflictException("Stock changed while placing the order, please retry");
}
```

Chiến lược khác: **retry** cả use case với `DbContext` mới (vài lần, có giới hạn) — phù hợp đặt hàng tự động; hoặc **merge** giá trị bằng `ex.Entries` (`GetDatabaseValuesAsync`, `OriginalValues.SetValues`).

**Pessimistic lock** khi xung đột rất cao (flash sale):

```csharp
var book = await db.Books
    .FromSql($"SELECT * FROM books WHERE id = {bookId} FOR UPDATE")
    .SingleAsync(ct);   // phải nằm trong transaction tường minh, khóa dòng tới khi commit
```

**Cập nhật nguyên tử** — thường là cách tốt nhất cho tồn kho, không cần đọc trước:

```csharp
var affected = await db.Books
    .Where(b => b.Id == bookId && b.Stock >= quantity)
    .ExecuteUpdateAsync(s => s.SetProperty(b => b.Stock, b => b.Stock - quantity), ct);
if (affected == 0) throw new ConflictException("Out of stock");
```

`ExecuteUpdate` được bàn kỹ ở [bài 7](07-data-access-advanced.md).

## 🛠️ Áp dụng vào BookstoreApi

| File | Thay đổi |
|------|----------|
| `BookstoreApi.csproj` | + `Npgsql.EntityFrameworkCore.PostgreSQL`, `Microsoft.EntityFrameworkCore.Design`, `EFCore.NamingConventions` |
| `appsettings.Development.json` | + `ConnectionStrings:Bookstore`, log level SQL |
| `Infrastructure/Data/BookstoreDbContext.cs` | **Mới** |
| `Infrastructure/Data/Configurations/*.cs` | **Mới**: `Book`, `Author`, `Order`, `OrderItem`, `User` configuration |
| `Infrastructure/Data/Migrations/` | **Mới**: `InitialCreate` |
| `Features/Books/Book.cs` | + `uint Version` (xmin) |
| `Features/Books/BookService.cs` | **Mới**, thay `InMemoryBookService` (xóa file cũ) |
| `Features/Orders/Order.cs`, `OrderItem.cs`, `OrderStatus.cs` | **Mới** |
| `Features/Orders/OrderDtos.cs`, `OrderService.cs`, `OrderEndpoints.cs` | **Mới** |
| `Program.cs` | `AddDbContext`, đổi đăng ký `IBookService`, `MapOrderEndpoints`, migrate khi dev |

**`BookService` dùng EF Core** (interface `IBookService` giữ nguyên chữ ký từ bài 5):

```csharp
// Features/Books/BookService.cs
using BookstoreApi.Common.Errors;
using BookstoreApi.Infrastructure.Data;
using Microsoft.EntityFrameworkCore;
using Npgsql;

namespace BookstoreApi.Features.Books;

public class BookService(BookstoreDbContext db, TimeProvider clock) : IBookService
{
    public async Task<IReadOnlyList<BookResponse>> GetAllAsync(int page, int pageSize, CancellationToken ct = default) =>
        await db.Books
            .OrderBy(b => b.Title).ThenBy(b => b.Id)            // phân trang phải có thứ tự ổn định
            .Skip((page - 1) * pageSize).Take(pageSize)          // → OFFSET/LIMIT (bài 7 đổi sang keyset)
            .Select(b => new BookResponse(b.Id, b.Title, b.Isbn, b.Price, b.Stock, b.Author.Name))
            .ToListAsync(ct);                                    // projection → 1 query JOIN authors, no-tracking

    public async Task<BookResponse> GetByIdAsync(int id, CancellationToken ct = default) =>
        await db.Books
            .Where(b => b.Id == id)
            .Select(b => new BookResponse(b.Id, b.Title, b.Isbn, b.Price, b.Stock, b.Author.Name))
            .FirstOrDefaultAsync(ct)
        ?? throw new NotFoundException($"Book {id} not found");

    public async Task<BookResponse> CreateAsync(CreateBookRequest request, CancellationToken ct = default)
    {
        var author = await db.Authors.FindAsync([request.AuthorId], ct)
            ?? throw new NotFoundException($"Author {request.AuthorId} not found");

        var book = new Book
        {
            Title = request.Title, Isbn = request.Isbn, Price = request.Price,
            Stock = request.Stock, AuthorId = author.Id, CreatedAt = clock.GetUtcNow()
        };
        db.Books.Add(book);

        try
        {
            await db.SaveChangesAsync(ct);
        }
        catch (DbUpdateException ex)
            when (ex.InnerException is PostgresException { SqlState: PostgresErrorCodes.UniqueViolation })
        {
            throw new ConflictException($"ISBN {request.Isbn} already exists");   // → 409 (bài 5)
        }

        return new BookResponse(book.Id, book.Title, book.Isbn, book.Price, book.Stock, author.Name);
    }

    // UpdateAsync: load tracked (Include Author) → gán property từ request → SaveChangesAsync;
    //   bắt DbUpdateConcurrencyException → ConflictException (mục 5 + mục 8)
    // DeleteAsync: FindAsync → Remove → SaveChangesAsync
}
```

**Đặt hàng — một `SaveChanges`, chống bán vượt kho bằng `xmin`:**

```csharp
// Features/Orders/OrderDtos.cs
namespace BookstoreApi.Features.Orders;

public record OrderItemRequest(int BookId, int Quantity);
public record PlaceOrderRequest(IReadOnlyList<OrderItemRequest> Items);

public record OrderItemResponse(int BookId, string BookTitle, int Quantity, decimal UnitPrice);
public record OrderResponse(int Id, OrderStatus Status, DateTimeOffset CreatedAt, decimal Total,
                            IReadOnlyList<OrderItemResponse> Items);
```

```csharp
// Features/Orders/OrderService.cs
using BookstoreApi.Common.Errors;
using BookstoreApi.Infrastructure.Data;
using Microsoft.EntityFrameworkCore;

namespace BookstoreApi.Features.Orders;

public class OrderService(BookstoreDbContext db, TimeProvider clock, ILogger<OrderService> logger)
{
    public async Task<OrderResponse> PlaceOrderAsync(int userId, PlaceOrderRequest request, CancellationToken ct)
    {
        var bookIds = request.Items.Select(i => i.BookId).Distinct().ToList();
        var books = await db.Books                                 // 1 query cho mọi sách
            .Where(b => bookIds.Contains(b.Id))
            .ToDictionaryAsync(b => b.Id, ct);

        var order = new Order { UserId = userId, CreatedAt = clock.GetUtcNow() };
        foreach (var item in request.Items)
        {
            if (!books.TryGetValue(item.BookId, out var book))
                throw new NotFoundException($"Book {item.BookId} not found");
            if (book.Stock < item.Quantity)
                throw new ConflictException($"'{book.Title}' only has {book.Stock} left");

            book.Stock -= item.Quantity;                          // UPDATE ... WHERE xmin = @old
            order.AddItem(book.Id, item.Quantity, book.Price);
        }
        db.Orders.Add(order);

        try
        {
            await db.SaveChangesAsync(ct);   // 1 transaction: INSERT order + items, UPDATE books
        }
        catch (DbUpdateConcurrencyException)
        {
            logger.LogWarning("Concurrency conflict while placing order for user {UserId}", userId);
            throw new ConflictException("Stock changed while placing the order, please retry");
        }

        return await GetByIdAsync(order.Id, ct);
    }

    public async Task<OrderResponse> GetByIdAsync(int id, CancellationToken ct) =>
        await db.Orders
            .Where(o => o.Id == id)
            .Select(o => new OrderResponse(o.Id, o.Status, o.CreatedAt, o.Total,
                o.Items.Select(i => new OrderItemResponse(i.BookId, i.Book.Title, i.Quantity, i.UnitPrice)).ToList()))
            .FirstOrDefaultAsync(ct)
        ?? throw new NotFoundException($"Order {id} not found");
    // GetMyOrdersAsync: projection ở mục 6 · CancelAsync: transaction tường minh ở mục 7
}
```

**Endpoints** — chưa có đăng nhập, tạm nhận user id qua header; bài 8 sẽ thay bằng claim từ JWT:

```csharp
// Features/Orders/OrderEndpoints.cs
using Microsoft.AspNetCore.Mvc;

namespace BookstoreApi.Features.Orders;

public static class OrderEndpoints
{
    public static IEndpointRouteBuilder MapOrderEndpoints(this IEndpointRouteBuilder app)
    {
        var group = app.MapGroup("/api/orders").WithTags("Orders");

        // TODO bài 8: bỏ X-User-Id, lấy từ ClaimsPrincipal
        group.MapPost("/", async (PlaceOrderRequest request, [FromHeader(Name = "X-User-Id")] int userId,
            OrderService orders, CancellationToken ct) =>
        {
            var order = await orders.PlaceOrderAsync(userId, request, ct);
            return TypedResults.Created($"/api/orders/{order.Id}", order);
        });
        // GET /{id:int} → GetByIdAsync; GET /mine → GetMyOrdersAsync (cũng nhận X-User-Id)

        return app;
    }
}
```

```csharp
// Program.cs (phần thay đổi)
builder.Services.AddSingleton(TimeProvider.System);
builder.Services.AddDbContext<BookstoreDbContext>(/* như mục 1 */);
builder.Services.AddScoped<IBookService, BookService>();   // trước: AddSingleton<IBookService, InMemoryBookService>
builder.Services.AddScoped<OrderService>();
// ...
app.MapBookEndpoints();
app.MapOrderEndpoints();
```

> ⚠️ `InMemoryBookService` là Singleton; `BookService` phụ thuộc `DbContext` (Scoped) nên **phải** đăng ký Scoped. Để Singleton → lỗi "Cannot consume scoped service" khi `ValidateScopes` bật (mặc định ở Development).

**Chạy thử:**

```bash
dotnet ef migrations add InitialCreate --output-dir Infrastructure/Data/Migrations
dotnet ef database update
dotnet run

# seed tạm bằng psql: một tác giả + user id 1
docker exec -it bookstore-db psql -U bookstore -c \
  "insert into authors(name) values ('Nguyễn Nhật Ánh'); insert into users(email, password_hash) values ('a@b.c','x');"

curl -X POST localhost:5000/api/books -H "Content-Type: application/json" \
  -d '{"title":"Mắt biếc","isbn":"9786041000001","price":95000,"stock":1,"authorId":1}'
curl -X POST localhost:5000/api/orders -H "X-User-Id: 1" -H "Content-Type: application/json" \
  -d '{"items":[{"bookId":1,"quantity":1}]}'          # 201
curl -X POST localhost:5000/api/orders -H "X-User-Id: 1" -H "Content-Type: application/json" \
  -d '{"items":[{"bookId":1,"quantity":1}]}'          # 409: only has 0 left
```

Thử song song (hai terminal hoặc `xargs -P 10`) với stock = 5 và 10 request: chỉ 5 đơn thành công, phần còn lại 409 — `xmin` làm đúng việc của nó.

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Nguyên nhân | Khắc phục |
|-----|-------------|-----------|
| `A second operation was started on this context instance` | Hai query song song trên một `DbContext` (`Task.WhenAll`, quên `await`) | `await` tuần tự; cần song song thì mỗi task một context (`IDbContextFactory`) |
| `Cannot consume scoped service ... from singleton` | Inject `DbContext` vào Singleton/`BackgroundService` | Dùng `IServiceScopeFactory.CreateAsyncScope()` hoặc `IDbContextFactory<T>` |
| Collection rỗng dù DB có dữ liệu | Quên `Include`, không có lazy loading | `Include` khi cần sửa, projection khi chỉ đọc |
| N+1 | Query trong vòng lặp, lazy loading proxies | Gom ID + `Contains`, `Include`, projection |
| `Cannot write DateTimeOffset with Offset=07:00:00 to PostgreSQL type 'timestamptz'` | Npgsql chỉ nhận UTC | `TimeProvider.GetUtcNow()`, `ToUniversalTime()` |
| Client evaluation lỗi `could not be translated` | Gọi method C# tùy ý trong `Where` | Viết lại bằng biểu thức EF dịch được, hoặc `AsEnumerable()` **sau khi** đã lọc ở DB |
| `ToList()` trước `Where` | Kéo cả bảng về RAM rồi lọc | Giữ `IQueryable` tới phút cuối |
| Migration "đổi tên" thành drop + add | EF không đoán được ý định rename | Đọc migration, sửa thành `RenameColumn` |
| Trả entity trực tiếp ra JSON | Vòng lặp `Author.Books ↔ Book.Author`, lộ `PasswordHash`, `Version` | Luôn map sang DTO (record) |
| Dùng `.Result`/sync API (`SaveChanges()`) | Chặn thread pool | Luôn `...Async(ct)` và truyền `CancellationToken` |

**Best practices:**

- ✅ `DbContext` Scoped, mỗi request một unit of work, **một `SaveChangesAsync`** cho mỗi use case nếu có thể.
- ✅ Endpoint đọc → **projection** sang DTO; endpoint ghi → load tracked, sửa, `SaveChanges`.
- ✅ Cấu hình rõ `HasMaxLength`, `HasPrecision`, enum → string; tách `IEntityTypeConfiguration<T>`.
- ✅ Bật log SQL ở dev và **đọc nó** mỗi khi viết query mới; kiểm tra plan với `EXPLAIN ANALYZE` cho query nóng.
- ✅ Concurrency token cho entity bị sửa đồng thời (tồn kho, số dư); hoặc cập nhật nguyên tử bằng `ExecuteUpdate`.
- ✅ Migration áp bằng bundle/script trong pipeline, không `Migrate()` tự động khi chạy nhiều instance.

## 💼 Câu hỏi phỏng vấn

**1. `DbContext` có lifetime gì, vì sao không dùng chung giữa các thread?**
<details><summary>Đáp án</summary>

`AddDbContext` đăng ký **Scoped** — mỗi HTTP request một instance, khớp với khái niệm unit of work. `DbContext` không thread-safe: change tracker, connection và trạng thái query là của một luồng thực thi; chạy hai thao tác đồng thời sẽ ném `InvalidOperationException`. Ở singleton hay background service, tạo scope mới (`IServiceScopeFactory`) hoặc dùng `IDbContextFactory<T>` để tạo context ngắn hạn.
</details>

**2. N+1 trong EF Core xuất hiện thế nào khi không bật lazy loading? Cách xử lý?**
<details><summary>Đáp án</summary>

Do query trong vòng lặp (lấy danh sách rồi với mỗi phần tử gọi thêm một query), hoặc bật lazy loading proxies. Không bật lazy loading thì navigation chưa load sẽ **rỗng/null** — không có N+1 nhưng có bug dữ liệu thiếu. Xử lý: `Include`/`ThenInclude` (eager loading), `AsSplitQuery` khi nhiều collection, **projection** `Select` sang DTO cho API đọc, hoặc gom ID và query một lần bằng `Contains`.
</details>

**3. `AsNoTracking` là gì, khi nào dùng? Projection có bị track không?**
<details><summary>Đáp án</summary>

`AsNoTracking` bảo EF không đưa entity kết quả vào change tracker — không tạo snapshot, không identity resolution → nhanh hơn, ít bộ nhớ hơn. Dùng cho truy vấn chỉ đọc trả entity. Projection sang kiểu không phải entity (DTO, anonymous type) vốn không bị track. Không dùng `AsNoTracking` khi bạn định sửa rồi `SaveChanges` (phải `Attach`/`Update` lại, dễ ghi đè mọi cột).
</details>

**4. Single query và split query khác nhau thế nào?**
<details><summary>Đáp án</summary>

Single query (mặc định) JOIN mọi `Include` vào một câu SQL — một round-trip nhưng có thể gây **cartesian explosion** khi include nhiều collection cùng cấp (số dòng = tích các collection) và lặp dữ liệu cột cha. Split query (`AsSplitQuery`) chạy một câu cho cha và một câu cho mỗi collection — ít dữ liệu trùng hơn nhưng nhiều round-trip và có thể không nhất quán nếu dữ liệu thay đổi giữa các câu. Có thể đặt mặc định toàn cục bằng `UseQuerySplittingBehavior`.
</details>

**5. EF Core quản lý transaction thế nào? Khi nào cần transaction tường minh?**
<details><summary>Đáp án</summary>

Mỗi `SaveChanges` tự bọc mọi lệnh INSERT/UPDATE/DELETE trong một transaction. Cần `BeginTransactionAsync` khi một use case gọi `SaveChanges` nhiều lần, hoặc trộn với `ExecuteUpdate`/`ExecuteSql`/Dapper trên cùng connection. Nếu bật `EnableRetryOnFailure`, phải bọc khối transaction trong `Database.CreateExecutionStrategy().ExecuteAsync(...)` để retry cả khối. Không có `@Transactional` khai báo như Spring.
</details>

**6. Optimistic concurrency trong EF Core với PostgreSQL hoạt động ra sao?**
<details><summary>Đáp án</summary>

Cấu hình một concurrency token — với Npgsql là property `uint` + `IsRowVersion()` ánh xạ vào cột hệ thống `xmin`. Khi `UPDATE`/`DELETE`, EF thêm `WHERE xmin = @original`; nếu số dòng bị ảnh hưởng là 0, EF ném `DbUpdateConcurrencyException`. Ứng dụng chọn: trả 409 để client tải lại, retry use case, hoặc merge giá trị (`GetDatabaseValuesAsync`). SQL Server dùng `rowversion` (`byte[]`).
</details>

**7. Vì sao không nên gọi `Database.Migrate()` lúc khởi động ở production?**
<details><summary>Đáp án</summary>

Nhiều instance khởi động cùng lúc có thể cùng chạy migration (EF 9+ có lock migration nhưng vẫn làm startup chậm và phụ thuộc DB); app cần quyền DDL (vi phạm least privilege); migration lỗi làm app không khởi động và khó rollback; không có bước review SQL. Nên tạo SQL idempotent hoặc **migration bundle** và chạy như một bước riêng trong CI/CD trước khi deploy.
</details>

## 🏋️ Bài tập

**Cơ bản**
1. Viết `AuthorConfiguration`, `UserConfiguration`; tạo migration `InitialCreate`, chạy `dotnet ef migrations script` và đối chiếu SQL với cấu hình.
2. Thêm endpoint `GET /api/authors/{id}` trả tác giả kèm danh sách tên sách — viết hai phiên bản: `Include` và projection, so sánh SQL trong log.

**Trung bình**
3. Tái hiện N+1 ở `GET /api/orders/mine` (query `OrderItems` trong vòng lặp), đếm số `Executed DbCommand` trong log; sửa bằng projection và ghi lại số query trước/sau.
4. Viết `DbCommandInterceptor` đếm số câu lệnh mỗi request, log cảnh báo khi > 10 câu.
5. Thêm migration thứ hai: cột `Book.Description` (nullable) và index `(author_id, created_at)`. Kiểm tra bằng `EXPLAIN ANALYZE` với query "sách mới nhất của tác giả X" (xem [chuyên đề Index](../05-database-index/11-case-study-postgres.md)).

**Nâng cao**
6. Viết script bắn 50 request đặt mua song song một cuốn sách có stock = 10. Chứng minh không bán vượt kho; sau đó thêm retry (tối đa 3 lần, `DbContext` mới mỗi lần) để giảm số 409.
7. So sánh ba cách trừ tồn kho: optimistic (`xmin`), pessimistic (`FOR UPDATE`), atomic `ExecuteUpdate` — đo throughput với 100 request song song và giải thích kết quả.

## 🔗 Tài liệu tham khảo

- [EF Core documentation](https://learn.microsoft.com/ef/core/)
- [DbContext lifetime, configuration, and initialization](https://learn.microsoft.com/ef/core/dbcontext-configuration/)
- [Creating and configuring a model](https://learn.microsoft.com/ef/core/modeling/)
- [Migrations overview](https://learn.microsoft.com/ef/core/managing-schemas/migrations/) · [Applying migrations](https://learn.microsoft.com/ef/core/managing-schemas/migrations/applying)
- [Loading related data](https://learn.microsoft.com/ef/core/querying/related-data/) · [Single vs split queries](https://learn.microsoft.com/ef/core/querying/single-split-queries)
- [Tracking vs no-tracking queries](https://learn.microsoft.com/ef/core/querying/tracking)
- [Transactions](https://learn.microsoft.com/ef/core/saving/transactions) · [Connection resiliency](https://learn.microsoft.com/ef/core/miscellaneous/connection-resiliency)
- [Handling concurrency conflicts](https://learn.microsoft.com/ef/core/saving/concurrency)
- [Efficient querying (performance)](https://learn.microsoft.com/ef/core/performance/efficient-querying)
- [Npgsql EF Core provider — concurrency tokens (xmin)](https://www.npgsql.org/efcore/modeling/concurrency.html)
