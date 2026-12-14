# Bài 14: Command

> Chuyên đề: Design Pattern · [← Bài trước](13-chain-of-responsibility.md) · [Roadmap](ROADMAP.md) · [Bài sau →](15-interpreter.md)

> **Bối cảnh:** Trang admin của bookstore có các thao tác: đổi giá sách, ẩn sách, nhập kho hàng loạt. Ba yêu cầu mới tới cùng lúc: (1) admin lỡ tay đổi giá 300 cuốn thì phải **hoàn tác** được; (2) thao tác nhập kho 50.000 dòng làm request timeout, cần **đẩy vào hàng đợi** chạy nền; (3) kế toán muốn **nhật ký** "ai làm gì, lúc nào, giá trị cũ là gì". Ba yêu cầu này có chung một gốc: thao tác đang là **lời gọi method** chạy xong là mất. Command biến mỗi thao tác thành **một object** có thể lưu, xếp hàng, ghi log và đảo ngược.

## 🎯 Mục tiêu

- Phát biểu được ý định của Command: đóng gói một yêu cầu thành object.
- Cài Command có `Execute`/`Undo` và lịch sử thao tác.
- Dùng dạng **command (dữ liệu) + handler (hành vi)** phổ biến trong backend: CQRS, hàng đợi job.
- Đưa command vào hàng đợi nền với `Channel<T>` + `BackgroundService` (.NET) và `TaskExecutor` / hàng đợi (Spring).
- Biết khi nào một lambda / `Runnable` / `Func` là đủ.

## 🧰 Chuẩn bị

- Delegate, lambda: [C# bài 9](../07-csharp-core/09-delegate-lambda-event.md), [Java bài 9](../01-java-core/09-lambda.md).
- Background job: [ASP.NET Core bài 11](../08-aspnet-core/11-background-messaging.md), [Spring bài 10](../02-spring-boot/10-async-messaging.md).
- Đã học [Chain of Responsibility](13-chain-of-responsibility.md).

---

## 📚 Lý thuyết

### Vấn đề & ý tưởng

GoF: *"Đóng gói một yêu cầu thành một object, nhờ đó có thể tham số hóa client với các yêu cầu khác nhau, xếp hàng hoặc ghi log yêu cầu, và hỗ trợ thao tác có thể hoàn tác."*

Một lời gọi `catalog.ChangePrice(42, 199_000)` chỉ tồn tại trong lúc chạy. Một object `new ChangePriceCommand(42, 199_000)` thì có thể:

| Làm gì với nó | Nhờ đâu |
|---|---|
| **Thực thi sau** (hàng đợi, lập lịch) | Object lưu đủ thông tin để chạy bất cứ lúc nào |
| **Thực thi ở nơi khác** (worker, service khác) | Serialize thành JSON/message |
| **Ghi log / audit** | Object là dữ liệu, ghi xuống DB được |
| **Hoàn tác** | Object nhớ trạng thái trước khi chạy |
| **Thử lại** khi lỗi | Chạy lại cùng object |
| **Gom nhóm** (macro, batch) | Danh sách command |

### Cấu trúc

```mermaid
classDiagram
    class ICommand {
        <<interface>>
        +Execute()
        +Undo()
    }
    class ChangePriceCommand {
        -catalog: Catalog
        -bookId
        -newPrice
        -oldPrice
        +Execute()
        +Undo()
    }
    class Catalog {
        <<receiver>>
        +SetPrice(id, price)
        +GetPrice(id)
    }
    class AdminConsole {
        <<invoker>>
        -history: Stack~ICommand~
        +Run(ICommand)
        +UndoLast()
    }
    ICommand <|.. ChangePriceCommand
    ChangePriceCommand --> Catalog
    AdminConsole o--> ICommand
```

| Thành phần | Vai trò | Trong ví dụ |
|---|---|---|
| Command | Interface với `Execute` (và `Undo` nếu cần) | `ICommand` |
| Concrete Command | Lưu tham số + tham chiếu receiver; gọi receiver khi chạy | `ChangePriceCommand` |
| Receiver | Object làm việc thật | `Catalog` |
| Invoker | Chạy command; không biết command làm gì | `AdminConsole` (giữ lịch sử để undo) |
| Client | Tạo command và giao cho invoker | Controller trang admin |

### Ví dụ tối giản

**C#**

```csharp
public sealed class Catalog                              // receiver
{
    private readonly Dictionary<int, decimal> _prices = new() { [1] = 250_000, [2] = 320_000 };
    public decimal GetPrice(int id) => _prices[id];
    public void SetPrice(int id, decimal price) => _prices[id] = price;
}

public interface ICommand
{
    string Description { get; }
    void Execute();
    void Undo();
}

public sealed class ChangePriceCommand(Catalog catalog, int bookId, decimal newPrice) : ICommand
{
    private decimal? _oldPrice;                          // trạng thái để hoàn tác

    public string Description => $"Đổi giá sách {bookId} → {newPrice:N0}đ";

    public void Execute()
    {
        _oldPrice = catalog.GetPrice(bookId);
        catalog.SetPrice(bookId, newPrice);
    }

    public void Undo()
    {
        if (_oldPrice is null) throw new InvalidOperationException("Chưa thực thi");
        catalog.SetPrice(bookId, _oldPrice.Value);
    }
}

// Macro command: nhiều command chạy như một
public sealed class BatchCommand(string description, IReadOnlyList<ICommand> commands) : ICommand
{
    public string Description => description;
    public void Execute() { foreach (var c in commands) c.Execute(); }
    public void Undo() { foreach (var c in commands.Reverse()) c.Undo(); }   // hoàn tác theo thứ tự ngược
}

public sealed class AdminConsole                          // invoker
{
    private readonly Stack<ICommand> _history = new();

    public void Run(ICommand command)
    {
        command.Execute();
        _history.Push(command);
        Console.WriteLine($"✔ {command.Description}");
    }

    public void UndoLast()
    {
        if (_history.TryPop(out var command))
        {
            command.Undo();
            Console.WriteLine($"↶ Hoàn tác: {command.Description}");
        }
    }
}

// Dùng
var catalog = new Catalog();
var console = new AdminConsole();

console.Run(new BatchCommand("Giảm giá Black Friday",
[
    new ChangePriceCommand(catalog, 1, 199_000),
    new ChangePriceCommand(catalog, 2, 249_000),
]));
Console.WriteLine(catalog.GetPrice(1));   // 199000
console.UndoLast();
Console.WriteLine(catalog.GetPrice(1));   // 250000
```

**Java**

```java
public final class Catalog {
    private final Map<Integer, BigDecimal> prices = new HashMap<>(Map.of(
            1, new BigDecimal("250000"), 2, new BigDecimal("320000")));
    public BigDecimal getPrice(int id) { return prices.get(id); }
    public void setPrice(int id, BigDecimal price) { prices.put(id, price); }
}

public interface Command {
    String description();
    void execute();
    void undo();
}

public final class ChangePriceCommand implements Command {
    private final Catalog catalog;
    private final int bookId;
    private final BigDecimal newPrice;
    private BigDecimal oldPrice;

    public ChangePriceCommand(Catalog catalog, int bookId, BigDecimal newPrice) {
        this.catalog = catalog; this.bookId = bookId; this.newPrice = newPrice;
    }

    public String description() { return "Đổi giá sách " + bookId + " → " + newPrice; }

    public void execute() {
        oldPrice = catalog.getPrice(bookId);
        catalog.setPrice(bookId, newPrice);
    }

    public void undo() {
        if (oldPrice == null) throw new IllegalStateException("Chưa thực thi");
        catalog.setPrice(bookId, oldPrice);
    }
}

public record BatchCommand(String description, List<Command> commands) implements Command {
    public void execute() { commands.forEach(Command::execute); }
    public void undo() { commands.reversed().forEach(Command::undo); }
}

public final class AdminConsole {
    private final Deque<Command> history = new ArrayDeque<>();

    public void run(Command command) {
        command.execute();
        history.push(command);
    }

    public void undoLast() {
        var command = history.poll();
        if (command != null) command.undo();
    }
}
```

### Các biến thể

**1. Command là một hàm.** Khi không cần undo/log/serialize, command chỉ là "việc cần làm sau": `Action`, `Func<Task>`, `Runnable`, `Callable<T>`. Ngôn ngữ hiện đại biến Command cơ bản thành một lambda:

```csharp
var jobs = new Queue<Func<CancellationToken, Task>>();
jobs.Enqueue(ct => emailSender.SendAsync("an@example.com", "Chào mừng", ct));
```

```java
ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor();
executor.submit(() -> emailSender.send("an@example.com", "Chào mừng"));   // Runnable/Callable là command
```

Nhược điểm của lambda: **không serialize được**, không ghi log có nghĩa ("lambda$12"), không chạy ở process khác. Muốn những điều đó thì command phải là **dữ liệu**.

**2. Command (dữ liệu) + Handler (hành vi).** Dạng phổ biến nhất trong backend hiện đại, nền tảng của CQRS: command là record bất biến chỉ chứa tham số; handler chứa logic và dependency.

**C#**

```csharp
public sealed record ChangePrice(int BookId, decimal NewPrice, string ByUser);

public interface ICommandHandler<in TCommand>
{
    Task HandleAsync(TCommand command, CancellationToken ct);
}

public sealed class ChangePriceHandler(BookstoreDb db, TimeProvider clock) : ICommandHandler<ChangePrice>
{
    public async Task HandleAsync(ChangePrice cmd, CancellationToken ct)
    {
        var book = await db.Books.SingleAsync(b => b.Id == cmd.BookId, ct);
        db.PriceChanges.Add(new PriceChange(book.Id, book.Price, cmd.NewPrice, cmd.ByUser, clock.GetUtcNow()));
        book.ChangePrice(cmd.NewPrice);
        await db.SaveChangesAsync(ct);                   // đổi giá + ghi nhật ký trong một transaction
    }
}
```

**Java**

```java
public record ChangePrice(int bookId, BigDecimal newPrice, String byUser) {}

public interface CommandHandler<C> {
    void handle(C command);
}

@Component
public class ChangePriceHandler implements CommandHandler<ChangePrice> {
    private final BookRepository books;
    private final PriceChangeRepository changes;
    private final Clock clock;
    // constructor...

    @Transactional
    public void handle(ChangePrice cmd) {
        var book = books.findById(cmd.bookId()).orElseThrow();
        changes.save(new PriceChange(book.getId(), book.getPrice(), cmd.newPrice(), cmd.byUser(), clock.instant()));
        book.changePrice(cmd.newPrice());
    }
}
```

Command dạng record dễ serialize, dễ ghi log, dễ test (handler test với command cụ thể), và tách "**yêu cầu gì**" khỏi "**làm thế nào**".

---

## 🛒 Áp dụng vào dự án

### Code "trước": mùi code

**C#**

```csharp
app.MapPost("/admin/stock/import", async (IFormFile file, BookstoreDb db) =>
{
    using var reader = new StreamReader(file.OpenReadStream());
    while (await reader.ReadLineAsync() is { } line)       // 50.000 dòng ngay trong request
    {
        var parts = line.Split(',');
        var book = await db.Books.SingleAsync(b => b.Isbn == parts[0]);
        book.Stock += int.Parse(parts[1]);
    }
    await db.SaveChangesAsync();                           // request timeout sau 100 giây...
    return Results.Ok();
});

app.MapPut("/admin/books/{id}/price", async (int id, decimal price, BookstoreDb db) =>
{
    var book = await db.Books.FindAsync(id);
    book!.Price = price;                                    // giá cũ mất, không hoàn tác được, không biết ai đổi
    await db.SaveChangesAsync();
});
```

**Java**

```java
@PostMapping("/admin/stock/import")
public void importStock(@RequestParam MultipartFile file) throws IOException {
    try (var reader = new BufferedReader(new InputStreamReader(file.getInputStream()))) {
        reader.lines().forEach(line -> { /* 50.000 dòng trong request */ });
    }
}

@PutMapping("/admin/books/{id}/price")
public void changePrice(@PathVariable int id, @RequestParam BigDecimal price) {
    var book = books.findById(id).orElseThrow();
    book.setPrice(price);                                   // giá cũ mất
}
```

Mùi code:
- Việc nặng chạy **đồng bộ** trong request, phụ thuộc vào timeout của client và proxy.
- Thao tác **không để lại dấu vết**: không có giá cũ, không biết ai làm.
- Không hoàn tác, không thử lại được.

### Refactor bằng pattern

**1. Hoàn tác trong backend: lưu command xuống DB.** Ứng dụng web không giữ `Stack` trong bộ nhớ (mỗi request có thể vào instance khác, server có thể restart). Thay vào đó, mỗi lần thực thi ghi một bản ghi **command log** chứa đủ thông tin để đảo ngược:

```sql
CREATE TABLE price_changes (
    id          bigserial PRIMARY KEY,
    book_id     int NOT NULL,
    old_price   numeric(12,0) NOT NULL,
    new_price   numeric(12,0) NOT NULL,
    by_user     text NOT NULL,
    at          timestamptz NOT NULL,
    batch_id    uuid,               -- gom các thay đổi của một lần "đổi giá hàng loạt"
    undone_at   timestamptz
);
```

Hoàn tác là chạy một **command mới** (`UndoPriceBatch(batchId)`) đặt lại `old_price` cho từng dòng, chứ không xóa lịch sử. Lịch sử vẫn đầy đủ cho kế toán.

**C#**

```csharp
public sealed record UndoPriceBatch(Guid BatchId, string ByUser);

public sealed class UndoPriceBatchHandler(BookstoreDb db, TimeProvider clock) : ICommandHandler<UndoPriceBatch>
{
    public async Task HandleAsync(UndoPriceBatch cmd, CancellationToken ct)
    {
        var changes = await db.PriceChanges
            .Where(c => c.BatchId == cmd.BatchId && c.UndoneAt == null)
            .OrderByDescending(c => c.At)                 // đảo ngược theo thứ tự ngược
            .ToListAsync(ct);

        var books = await db.Books.Where(b => changes.Select(c => c.BookId).Contains(b.Id))
                                  .ToDictionaryAsync(b => b.Id, ct);
        foreach (var change in changes)
        {
            var book = books[change.BookId];
            if (book.Price != change.NewPrice)
                throw new InvalidOperationException($"Sách {book.Id} đã bị đổi giá sau đó, không thể hoàn tác tự động");
            book.ChangePrice(change.OldPrice);
            change.MarkUndone(clock.GetUtcNow(), cmd.ByUser);
        }
        await db.SaveChangesAsync(ct);
    }
}
```

Chú ý kiểm tra `book.Price != change.NewPrice`: nếu ai đó đã đổi giá **sau** lần thay đổi cần hoàn tác, đặt lại giá cũ sẽ ghi đè thay đổi của họ. Undo trong hệ thống nhiều người dùng phải xử lý xung đột này.

**2. Hàng đợi job nền.** Request chỉ **tạo command** và trả về ngay; worker chạy command sau.

**C# (`Channel<T>` + `BackgroundService`)**

```csharp
public sealed record ImportStock(string FilePath, string ByUser, Guid JobId);

public sealed class CommandQueue<T>
{
    private readonly Channel<T> _channel = Channel.CreateBounded<T>(new BoundedChannelOptions(100)
    {
        FullMode = BoundedChannelFullMode.Wait              // đầy thì người gửi chờ (backpressure)
    });

    public ValueTask EnqueueAsync(T command, CancellationToken ct) => _channel.Writer.WriteAsync(command, ct);
    public IAsyncEnumerable<T> ReadAllAsync(CancellationToken ct) => _channel.Reader.ReadAllAsync(ct);
}

public sealed class ImportStockWorker(CommandQueue<ImportStock> queue, IServiceScopeFactory scopes,
                                      ILogger<ImportStockWorker> log) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        await foreach (var cmd in queue.ReadAllAsync(stoppingToken))
        {
            using var scope = scopes.CreateScope();          // handler cần DbContext (scoped)
            var handler = scope.ServiceProvider.GetRequiredService<ICommandHandler<ImportStock>>();
            try { await handler.HandleAsync(cmd, stoppingToken); }
            catch (Exception ex) { log.LogError(ex, "Import job {JobId} thất bại", cmd.JobId); }
        }
    }
}

builder.Services.AddSingleton<CommandQueue<ImportStock>>();
builder.Services.AddScoped<ICommandHandler<ImportStock>, ImportStockHandler>();
builder.Services.AddHostedService<ImportStockWorker>();

app.MapPost("/admin/stock/import", async (IFormFile file, ClaimsPrincipal user,
                                          CommandQueue<ImportStock> queue, CancellationToken ct) =>
{
    var path = Path.Combine(Path.GetTempPath(), $"{Guid.NewGuid()}.csv");
    await using (var fs = File.Create(path)) await file.CopyToAsync(fs, ct);

    var jobId = Guid.NewGuid();
    await queue.EnqueueAsync(new ImportStock(path, user.Identity!.Name!, jobId), ct);
    return Results.Accepted($"/admin/jobs/{jobId}", new { jobId });   // 202: đã nhận, đang xử lý
});
```

**Java (Spring `TaskExecutor`)**

```java
public record ImportStock(Path file, String byUser, UUID jobId) {}

@Component
public class ImportStockHandler implements CommandHandler<ImportStock> {
    @Transactional
    public void handle(ImportStock cmd) { /* đọc file, cập nhật tồn kho theo lô */ }
}

@Service
public class CommandBus {
    private final TaskExecutor executor;
    private final Map<Class<?>, CommandHandler<?>> handlers;

    public CommandBus(TaskExecutor executor, List<CommandHandler<?>> handlers) {
        this.executor = executor;
        this.handlers = handlers.stream().collect(Collectors.toMap(CommandBus::commandTypeOf, h -> h));
    }

    @SuppressWarnings("unchecked")
    public <C> void enqueue(C command) {
        var handler = (CommandHandler<C>) handlers.get(command.getClass());
        if (handler == null) throw new IllegalArgumentException("Không có handler cho " + command.getClass());
        executor.execute(() -> handler.handle(command));   // handler là proxy Spring → @Transactional có hiệu lực
    }

    private static Class<?> commandTypeOf(CommandHandler<?> h) {
        // Lấy C từ CommandHandler<C> bằng ResolvableType của Spring
        return ResolvableType.forClass(h.getClass()).as(CommandHandler.class).getGeneric(0).resolve();
    }
}

@PostMapping("/admin/stock/import")
public ResponseEntity<Map<String, UUID>> importStock(@RequestParam MultipartFile file, Principal user) throws IOException {
    var path = Files.createTempFile("import-", ".csv");
    file.transferTo(path);
    var jobId = UUID.randomUUID();
    bus.enqueue(new ImportStock(path, user.getName(), jobId));
    return ResponseEntity.accepted().body(Map.of("jobId", jobId));
}
```

> ⚠️ Hàng đợi trong bộ nhớ (`Channel`, `TaskExecutor`) **mất command khi app restart** hoặc crash. Với việc quan trọng, lưu command xuống DB trước (bảng `jobs` / outbox) hoặc dùng message broker (RabbitMQ, Kafka) và thư viện job bền vững như Hangfire / Quartz.NET (.NET) hoặc Spring Batch / JobRunr / Quartz (Java). Xem [ASP.NET Core bài 11](../08-aspnet-core/11-background-messaging.md) và [Spring bài 10](../02-spring-boot/10-async-messaging.md).

### Phiên bản Spring Boot & ASP.NET Core

Gửi command tới handler qua một **dispatcher** đăng ký bằng DI generic:

```csharp
public sealed class CommandDispatcher(IServiceProvider sp)
{
    public Task SendAsync<T>(T command, CancellationToken ct) =>
        sp.GetRequiredService<ICommandHandler<T>>().HandleAsync(command, ct);
}

// Đăng ký mọi handler trong assembly (hoặc dùng Scrutor .Scan)
builder.Services.AddScoped<ICommandHandler<ChangePrice>, ChangePriceHandler>();
builder.Services.AddScoped<ICommandHandler<UndoPriceBatch>, UndoPriceBatchHandler>();
builder.Services.AddScoped<CommandDispatcher>();

app.MapPut("/admin/books/{id:int}/price", (int id, PriceRequest req, ClaimsPrincipal user,
                                          CommandDispatcher bus, CancellationToken ct) =>
    bus.SendAsync(new ChangePrice(id, req.Price, user.Identity!.Name!), ct));
```

Dispatcher là chỗ lý tưởng để gắn **pipeline chung** cho mọi command: log, validate, đo thời gian, transaction ([Chain of Responsibility](13-chain-of-responsibility.md)). Thư viện như MediatR, Wolverine (.NET) hoặc Axon (Java) làm sẵn việc này; tự viết vài chục dòng như trên cũng đủ cho đa số dự án.

> ☕ **So với Spring:** Spring dùng `ResolvableType` để đọc tham số generic lúc chạy và inject `List<CommandHandler<?>>`; Java có type erasure nên phải tự tra kiểu command. .NET giữ generic lúc chạy (reified generics), nên chỉ cần `GetRequiredService<ICommandHandler<T>>()`: container tìm đúng handler theo kiểu đóng.

---

## 🔍 Gặp ở đâu trong JDK/Spring & .NET

| Nền tảng | Ví dụ | Ghi chú |
|---|---|---|
| JDK | `Runnable`, `Callable<T>` + `ExecutorService` | Command dạng hàm + invoker |
| JDK | `javax.swing.Action`, `UndoableEdit` / `UndoManager` | Command + undo kinh điển |
| Spring | `TaskExecutor`, `@Async`, `@Scheduled` | Invoker cho command chạy nền |
| Spring | `JdbcTemplate.execute(ConnectionCallback)` | Callback là command |
| .NET | `Action`, `Func<Task>`, `ThreadPool.QueueUserWorkItem` | Command dạng hàm |
| .NET | `System.Windows.Input.ICommand` (WPF/MAUI) | Command có `CanExecute` |
| .NET | `Channel<T>` + `BackgroundService` | Hàng đợi command trong process |
| Cả hai | Message trong RabbitMQ/Kafka, migration EF Core / Flyway (có `Up`/`Down`) | Command serialize + undo |

Migration database là ví dụ Command + Undo rất thực tế: mỗi migration là một object có `Up()` (thực thi) và `Down()` (hoàn tác), được lưu lịch sử trong bảng `__EFMigrationsHistory` / `flyway_schema_history`.

---

## ⚖️ Khi nào dùng / Khi nào KHÔNG dùng

**Dùng khi:**
- Cần **hoàn tác**, **lịch sử/audit**, **thử lại** cho thao tác.
- Cần **chạy sau / chạy nền / chạy ở process khác**: command phải là dữ liệu serialize được.
- Muốn tách "yêu cầu gì" khỏi "làm thế nào" và gắn pipeline chung (CQRS, command bus).
- Gom nhiều thao tác thành một đơn vị (macro, batch).

**KHÔNG dùng khi:**
- Chỉ là gọi một method đồng bộ, không cần undo/log/queue: gọi method trực tiếp.
- Chỉ cần "việc làm sau" trong cùng process và không cần bền vững: một lambda (`Func`, `Runnable`) là đủ.
- Bọc mọi thao tác CRUD nhỏ thành command + handler + dispatcher "cho đúng kiến trúc": nhiều file, ít giá trị. Dùng cho thao tác có nghiệp vụ thật.

---

## 🔄 So sánh với pattern dễ nhầm

| | Command | Strategy ([bài 21](21-strategy.md)) |
|---|---|---|
| Đóng gói | **Một yêu cầu** cụ thể kèm tham số ("đổi giá sách 42 thành 199k") | **Một thuật toán** có thể thay thế ("cách tính phí ship") |
| Có tham số riêng | Có, đã gắn sẵn | Nhận tham số khi gọi |
| Mục đích | Hoãn, xếp hàng, ghi log, undo | Chọn cách làm |

- **Memento** ([bài 18](18-memento.md)): Command có thể dùng Memento để lưu trạng thái phục vụ `Undo` (chụp toàn bộ thay vì chỉ lưu giá cũ).
- **Chain of Responsibility** ([bài 13](13-chain-of-responsibility.md)): command thường đi qua một pipeline trước khi tới handler.
- **Observer** ([bài 19](19-observer.md)): **command** là yêu cầu "hãy làm X" gửi tới **một** handler; **event** là thông báo "X đã xảy ra" gửi tới **nhiều** subscriber.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Vì sao sai | Cách đúng |
|---|---|---|
| Giữ lịch sử undo trong bộ nhớ ở web app | Mất khi restart, không dùng chung giữa các instance | Lưu command log xuống DB |
| Undo ghi đè thay đổi của người khác | Mất dữ liệu | Kiểm tra trạng thái hiện tại khớp với `NewPrice` trước khi hoàn tác |
| Command chứa entity/`DbContext` rồi đẩy vào hàng đợi | Không serialize được; DbContext đã bị dispose khi worker chạy | Command chỉ chứa **id và giá trị**; handler tự nạp dữ liệu |
| Worker dùng handler scoped từ root provider | Captive dependency, `DbContext` dùng chung giữa các job | `IServiceScopeFactory.CreateScope()` cho mỗi command |
| Hàng đợi `Channel` không giới hạn | Hết bộ nhớ khi producer nhanh hơn consumer | `CreateBounded` + chính sách khi đầy |
| Một exception làm chết `BackgroundService` | Worker dừng hẳn, hàng đợi ứ đọng | try/catch quanh từng command, log, chuyển vào hàng "lỗi" |
| Command không idempotent mà lại được retry | Chạy hai lần: nhập kho cộng đôi | Gắn `JobId`/khóa idempotency, kiểm tra đã xử lý chưa |

---

## 💼 Câu hỏi phỏng vấn

**1. Command pattern giải quyết vấn đề gì?**
<details><summary>Đáp án</summary>

Biến một yêu cầu thành object, nên yêu cầu có thể được lưu, truyền đi, xếp hàng, chạy sau, chạy ở nơi khác, ghi log, thử lại và hoàn tác. Đồng thời tách người gọi (invoker) khỏi người làm việc thật (receiver).
</details>

**2. Làm "undo" trong ứng dụng web nhiều người dùng thế nào?**
<details><summary>Đáp án</summary>

Không giữ stack trong bộ nhớ. Ghi mỗi thao tác thành bản ghi (command log) có đủ dữ liệu đảo ngược (giá cũ, giá mới, ai, lúc nào, batch). Hoàn tác là một command mới đặt lại giá trị cũ, có kiểm tra xung đột (giá trị hiện tại phải khớp giá trị mới đã ghi), và đánh dấu bản ghi đã hoàn tác thay vì xóa lịch sử.
</details>

**3. Command khác Strategy thế nào?**
<details><summary>Đáp án</summary>

Command đóng gói một **yêu cầu cụ thể** kèm tham số, để hoãn/xếp hàng/log/undo. Strategy đóng gói một **thuật toán** thay thế được, nhận tham số khi được gọi. Command trả lời "làm gì"; Strategy trả lời "làm bằng cách nào".
</details>

**4. Vì sao command đưa vào hàng đợi nên là record dữ liệu thay vì lambda?**
<details><summary>Đáp án</summary>

Lambda không serialize được, không ghi log có ý nghĩa, không sống sót qua restart và không chạy được ở process khác. Record chỉ chứa id và giá trị thì serialize thành JSON/message được, lưu DB được, và handler ở worker tự nạp dữ liệu mới nhất.
</details>

**5. Command và Event khác nhau thế nào?**
<details><summary>Đáp án</summary>

Command là yêu cầu "hãy làm X" (mệnh lệnh, đặt tên dạng động từ: `ChangePrice`), gửi tới đúng một handler, có thể bị từ chối. Event là thông báo "X đã xảy ra" (thì quá khứ: `PriceChanged`), gửi tới không hoặc nhiều subscriber, không thể từ chối vì đã xảy ra.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Chạy ví dụ tối giản, thêm `HideBookCommand` (ẩn/hiện sách) có undo, và một macro command kết hợp ẩn sách + giảm giá.
2. Thêm `Redo` cho `AdminConsole`: dùng stack thứ hai; giải thích vì sao chạy command mới phải xóa stack redo.

**Trung bình**
3. Cài endpoint đổi giá hàng loạt ghi `price_changes` với `batch_id`, và endpoint hoàn tác theo `batch_id` có kiểm tra xung đột. Viết test cho trường hợp xung đột.
4. Cài hàng đợi import tồn kho bằng `Channel<T>` + `BackgroundService` (C#) / `TaskExecutor` (Java), có endpoint `/admin/jobs/{id}` trả trạng thái (`Queued`, `Running`, `Done`, `Failed`).

**Nâng cao**
5. Làm job import **bền vững**: lưu command vào bảng `jobs` trước, worker lấy job bằng `SELECT ... FOR UPDATE SKIP LOCKED` (PostgreSQL), chạy được nhiều instance song song mà không xử lý trùng. Đảm bảo idempotent theo `JobId`.
6. Viết `CommandDispatcher` có pipeline chung (log, validate, đo thời gian) cho mọi command, không dùng thư viện ngoài, ở cả hai ngôn ngữ.

---

## 🔗 Tài liệu tham khảo

- Gamma, Helm, Johnson, Vlissides: *Design Patterns* (1994), chương Command
- [Refactoring.Guru: Command](https://refactoring.guru/design-patterns/command)
- [Microsoft Learn: System.Threading.Channels](https://learn.microsoft.com/dotnet/core/extensions/channels)
- [Microsoft Learn: Background tasks with hosted services (queued background tasks)](https://learn.microsoft.com/aspnet/core/fundamentals/host/hosted-services#queued-background-tasks)
- [Spring Framework: Task Execution and Scheduling](https://docs.spring.io/spring-framework/reference/integration/scheduling.html)
- Martin Fowler: *CQRS* (bliki)
- Liên quan trong repo: [Chain of Responsibility](13-chain-of-responsibility.md) · [Memento](18-memento.md) · [ASP.NET Core bài 11: Background & Messaging](../08-aspnet-core/11-background-messaging.md) · [Spring bài 10: Async & Messaging](../02-spring-boot/10-async-messaging.md)
