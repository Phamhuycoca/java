# Bài 12: ASP.NET Core với StackExchange.Redis ⭐

> Chuyên đề: Redis · [← Bài trước](11-spring-data-redis.md) · [Roadmap](ROADMAP.md) · [Bài sau →](13-persistence-backup.md)

> **Bối cảnh:** 9h sáng thứ Hai, service Order của bookstore đầy lỗi `RedisTimeoutException: Timeout awaiting response`. Dashboard của Redis lại phẳng lặng: CPU 6%, không lệnh nào chậm. Team tăng `syncTimeout` từ 5 lên 30 giây, và mọi thứ tệ hơn. Hai ngày sau mới tìm ra: một middleware mới gọi `GetAsync(...).Result`, giữ chặt luồng trong lúc chờ. Lúc đông người, thread pool cạn, **không còn luồng nào để đọc câu trả lời** mà Redis đã gửi về từ lâu. Cùng tuần, sau mỗi lần deploy khách lại bị đăng xuất, vì khóa mã hóa cookie được mỗi pod tự sinh. Cả hai lỗi đều báo tên Redis, và không lỗi nào do Redis.

## 🎯 Mục tiêu

- Hiểu mô hình một kết nối ghép nhiều lệnh, và những gì làm nó nghẽn.
- **Đọc được thông báo timeout**, tìm đúng thủ phạm.
- Cấu hình cho production: hàng chờ khi mất kết nối, timeout, tên client.
- Dùng `HybridCache` với Redis, và biết nó **không** làm gì.
- Lưu khóa Data Protection vào Redis; health check không gây hại; tracing.
- Kiểm thử với Testcontainers.

## 🧰 Chuẩn bị

- Đăng ký kết nối ở [bài 2](02-setup-tools.md), mục 6. `IMemoryCache`, `IDistributedCache`, `HybridCache` cơ bản: [ASP.NET Core bài 9](../08-aspnet-core/09-caching-rate-limit.md).

---

## 📚 Lý thuyết

### 1. Một kết nối, nhiều luồng

```
request 1 ─┐                      ┌─ gửi:  [GET a][GET b][HSET c]…  ─▶
request 2 ─┼─▶ ConnectionMultiplexer                                     Redis
request 3 ─┘                      └─ nhận: ◀─ …[trả lời c][trả lời b][trả lời a]
                                             trả lời về ĐÚNG THỨ TỰ gửi
```

Từ đây suy ra:
- Rất ít kết nối, thông lượng rất cao, vì lệnh của nhiều request được dồn vào nhau.
- **Một câu trả lời lớn chặn mọi câu sau nó.** Một `GET` 20 MB làm các `GET` nhỏ xếp hàng phía sau trở thành timeout. Người bị lỗi không phải là người gây ra.
- **Không có lệnh chặn** (`BLPOP`, `XREADGROUP BLOCK`): chúng sẽ khóa kết nối của tất cả ([bài 9](09-pubsub-streams.md)).
- Cần tách việc nặng ra thì tạo **một multiplexer thứ hai** cho nó, không phải mỗi request một cái.

### 2. Dùng `async` xuyên suốt

Khi Redis trả lời, cần một luồng của thread pool để chạy phần code sau `await`. Mỗi chỗ `.Result` hay `.Wait()` giữ một luồng **không làm gì cả** trong lúc chờ. Đủ nhiều chỗ như vậy, mọi luồng đều đang chờ, và không còn ai xử lý câu trả lời để giải phóng chúng.

Thread pool có tự thêm luồng, nhưng chậm, khoảng một hai luồng mỗi giây. Vì vậy sự cố xuất hiện **lúc tải tăng đột ngột** (9h sáng thứ Hai), và biến mất khi bạn thử lại một mình.

Tăng timeout làm mỗi luồng bị giữ **lâu hơn**. Đó là lý do nó tệ đi.

### 3. Đọc thông báo timeout

```
Timeout awaiting response (outbound=0KiB, inbound=0KiB, 5015ms elapsed, timeout is 5000ms), command=GET,
next: GET cart:42, inst: 12, qu: 0, qs: 873, aw: False, bw: Inactive, in: 65536, in-pipe: 0,
mgr: 10 of 10 available, clientName: order, IOCP: (Busy=0,Free=1000,Min=8,Max=1000),
WORKER: (Busy=214,Free=32553,Min=8,Max=32767), POOL: (Threads=214,QueuedItems=1532,…)
```

| Trường | Nghĩa | Bất thường khi |
|---|---|---|
| **`WORKER: Busy` so với `Min`** | Luồng đang bận / số luồng có sẵn ngay | `Busy` vượt xa `Min`: **cạn thread pool** |
| **`QueuedItems`** | Việc đang chờ luồng | Hàng trăm trở lên: như trên |
| `qs` | Lệnh đã gửi, chưa có trả lời | Cao cùng `in` lớn: có câu trả lời to phía trước |
| `qu` | Lệnh chưa gửi được | Mạng nghẽn, hoặc giá trị ghi quá lớn |
| `in` | Byte đã tới máy mà **chưa ai đọc** | Khác 0: Redis đã trả lời rồi, **lỗi nằm ở phía bạn** |

Ví dụ trên: `in` có dữ liệu, `Busy=214` với `Min=8`, 1.532 việc xếp hàng. Kết luận: cạn thread pool. Redis vô can.

Thứ tự kiểm tra khi có timeout:
1. Thread pool, theo dòng trên. Tìm `.Result`, `.Wait()`, `GetAwaiter().GetResult()`, và việc tính toán nặng trong request.
2. Giá trị lớn: `--memkeys` ([bài 2](02-setup-tools.md)), hoặc `KEYS`, `HGETALL` trên tập lớn.
3. Phía Redis: `SLOWLOG`, `LATENCY` ([bài 15](15-performance-operations-security.md)).
4. Mạng, và CPU của pod bị giới hạn (throttling).

Biện pháp tạm lúc đang cháy: tăng số luồng tối thiểu, `ThreadPool.SetMinThreads(200, 200)` hoặc `DOTNET_ThreadPool_MinThreads`. Nó mua thời gian, không sửa lỗi.

### 4. Khi mất kết nối

Mặc định, lệnh gọi lúc mất kết nối được **xếp hàng**, chờ nối lại, cho tới khi hết timeout. Với cache, bạn muốn biết ngay để đi hỏi database:

```csharp
c.BacklogPolicy = BacklogPolicy.FailFast;
```

| Redis | Chính sách |
|---|---|
| Cache | `FailFast` |
| Dữ liệu (giỏ hàng) | `Default`: chớp mạng 300 ms thì khách không hề biết |

---

## 📚 `HybridCache`

`HybridCache` ghép bộ nhớ trong tiến trình (L1) với `IDistributedCache` (L2, ở đây là Redis), và gom các request trùng trong một pod. Nó thay được phần lớn `GetOrCreate` viết tay.

| Có | **Không** có |
|---|---|
| Hai tầng, một API | Báo cho **pod khác** xóa L1 khi dữ liệu đổi |
| Một pod chỉ nạp một lần cho mỗi key | Khóa giữa các pod: 20 pod vẫn có thể nạp 20 lần |
| Xóa theo **thẻ** (`RemoveByTagAsync`) | Trả bản cũ trong khi làm mới ở nền |
| Tự serialize (JSON), đổi được | Độ lệch TTL |

Dòng đầu ở cột phải là cái bẫy lớn nhất: sửa giá ở pod A, gọi `RemoveAsync`, thì pod B **vẫn** dùng bản cũ trong L1 của nó cho tới khi hết `LocalCacheExpiration`. Vì vậy đặt L1 **rất ngắn** (vài giây tới một phút), hoặc phát tin để các pod khác tự xóa ([bài 9](09-pubsub-streams.md)).

Kết quả được trả cho người gọi **trước khi** ghi xong vào Redis. Pod khác hỏi đúng key đó trong khoảnh khắc này vẫn bị miss và nạp thêm một lần: bình thường, chỉ cần đừng viết test giả định ngược lại.

Hai giới hạn mặc định hay bị quên: giá trị trên **1 MB** và key dài trên **1.024** ký tự thì không được cache, chỉ có một dòng log.

Cần bản cũ khi làm mới, khóa giữa các pod, báo xóa L1 giữa các pod: **FusionCache** có sẵn những thứ này và cài đặt được giao diện `HybridCache`. Hoặc dùng `BookstoreCache` ở [bài 5](05-caching-patterns.md) cho vài key thật nóng.

---

## 💻 Code

### Đăng ký

```csharp
public static class RedisSetup
{
    public static IServiceCollection AddRedis(this IServiceCollection services, string cache, string data)
    {
        services.AddKeyedSingleton<IConnectionMultiplexer>("cache", (sp, _) => Connect(sp, cache, "order-cache", BacklogPolicy.FailFast, 300));
        services.AddKeyedSingleton<IConnectionMultiplexer>("data", (sp, _) => Connect(sp, data, "order-data", BacklogPolicy.Default, 1_000));

        services.AddStackExchangeRedisCache(_ => { });
        services.AddOptions<RedisCacheOptions>().Configure<IServiceProvider>((o, sp) =>
        {
            o.InstanceName = "order:v2:";                                  // tiền tố có phiên bản (bài 4)
            o.ConnectionMultiplexerFactory = async () =>                   // dùng lại kết nối đã có, không mở thêm
            {
                await Task.Yield();                                        // BẮT BUỘC khi dùng HybridCache: xem bên dưới
                return sp.GetRequiredKeyedService<IConnectionMultiplexer>("cache");
            };
        });
        services.AddHybridCache(o => o.DefaultEntryOptions = new HybridCacheEntryOptions
        {
            Expiration = TimeSpan.FromMinutes(5),                          // L2
            LocalCacheExpiration = TimeSpan.FromSeconds(10),               // L1: ngắn, vì pod khác không báo cho nhau
        });
        return services;
    }

    private static IConnectionMultiplexer Connect(IServiceProvider sp, string cs, string name, BacklogPolicy backlog, int timeoutMs)
    {
        var log = sp.GetRequiredService<ILoggerFactory>().CreateLogger("Redis." + name);
        var c = ConfigurationOptions.Parse(cs);
        c.ClientName = name;
        c.AbortOnConnectFail = false;
        c.ConnectTimeout = 2_000;
        c.ConnectRetry = 1;                                                // mặc định 3: Redis chết thì lần nối đầu chờ gấp ba
        c.SyncTimeout = c.AsyncTimeout = timeoutMs;
        c.BacklogPolicy = backlog;

        var m = ConnectionMultiplexer.Connect(c);
        m.ConnectionFailed += (_, e) => log.LogWarning("Mất kết nối {EndPoint}: {Type}", e.EndPoint, e.FailureType);
        m.ConnectionRestored += (_, e) => log.LogInformation("Đã nối lại {EndPoint}", e.EndPoint);
        return m;
    }
}
```

**Vì sao cần `Task.Yield()`?** Nhiều ví dụ viết `() => Task.FromResult(mux)`, và nó có một lỗi rất khó thấy: container tạo ra **hai** `HybridCache` dù đăng ký là singleton.

1. Constructor của `HybridCache` đọc mốc thẻ từ Redis, nên `RedisCache` gọi factory.
2. Factory trả về task đã hoàn thành, nên code chạy tiếp **đồng bộ**, vẫn ở trong constructor.
3. `RedisCache` hỏi container "có đang dùng `HybridCache` không". Singleton chưa tạo xong, nên container tạo thêm một cái nữa.

Hậu quả: service A và service B giữ hai L1 khác nhau **trong cùng một pod**. `RemoveByTagAsync` ở A không có tác dụng với B, và không có lỗi nào được báo. Nhường luồng một nhịp thì câu hỏi ở bước 3 chỉ chạy khi constructor đã xong. Dùng chuỗi kết nối (`o.Configuration`) ít gặp hơn vì việc nối vốn bất đồng bộ.

Lần nối đầu tiên là **đồng bộ** và xảy ra khi có người cần tới kết nối. Nên lấy hai multiplexer ra ngay lúc khởi động, để request đầu tiên không phải gánh.

### Đọc sách qua `HybridCache`

```csharp
public sealed record BookView(string Id, string Title, long Price);

public sealed class BookQueries(HybridCache cache, IBookRepository books)
{
    public async Task<BookView?> FindAsync(string id, CancellationToken ct) =>
        await cache.GetOrCreateAsync(
            $"book:{id}",
            (books, id),                                                   // truyền trạng thái: không tạo closure mỗi lần gọi
            static async (s, token) => await s.books.FindAsync(s.id, token),
            tags: [$"book:{id}", "books"],
            cancellationToken: ct);

    public async Task ChangePriceAsync(string id, long price, CancellationToken ct)
    {
        await books.UpdatePriceAsync(id, price, ct);                       // đã commit khi trả về
        await cache.RemoveAsync($"book:{id}", ct);                         // chỉ xóa L1 của pod này, và L2
    }
}
```

Xóa theo thẻ hoạt động bằng cách ghi **mốc thời gian** cho thẻ đó: những mục cũ hơn mốc bị coi là hết hạn khi đọc. Không có lệnh quét nào, nên nó nhanh dù có hàng triệu mục.

### Gom lệnh

```csharp
public async Task<IReadOnlyList<(string Id, long Views, double? Rank)>> StatsAsync(IDatabase db, string[] ids)
{
    // Gọi hết, CHƯA await: các lệnh đi chung trong một hai gói tin
    var views = ids.Select(id => db.StringGetAsync($"views:book:{id}")).ToArray();
    var ranks = ids.Select(id => db.SortedSetScoreAsync("rank:sales", id)).ToArray();
    await Task.WhenAll([.. views, .. ranks]);
    return ids.Select((id, i) => (id, (long?)views[i].Result ?? 0, ranks[i].Result)).ToList();   // .Result an toàn: đã xong
}
```

Đây là chỗ hiếm hoi `.Result` vô hại, vì task chắc chắn đã hoàn thành.

`CommandFlags.FireAndForget` gửi mà không chờ trả lời: hợp cho việc như tăng lượt xem, và **không ai biết** khi nó thất bại.

### Khóa Data Protection

ASP.NET Core mã hóa cookie đăng nhập và token chống giả mạo bằng một bộ khóa. Mỗi pod tự sinh khóa thì cookie từ pod A vô nghĩa với pod B, và mỗi lần deploy là mọi người bị đăng xuất.

```csharp
var mux = ConnectionMultiplexer.Connect(builder.Configuration["Redis:Data"]!);
builder.Services.AddDataProtection()
    .SetApplicationName("bookstore-order")                                 // các pod phải trùng tên này
    .PersistKeysToStackExchangeRedis(mux, "dataprotection:order")
    .ProtectKeysWithCertificate(certificate);                              // khóa nằm trong Redis dưới dạng đã mã hóa
```

Phải là Redis **dữ liệu**: có persistence, `noeviction`. Mất bộ khóa này là mọi khách phải đăng nhập lại, và mọi dữ liệu bạn đã mã hóa bằng Data Protection không giải được nữa. Nếu ứng dụng dùng nó cho dữ liệu lâu dài thì lưu khóa vào database hoặc kho khóa của cloud.

### Health check

```csharp
public sealed class RedisHealthCheck([FromKeyedServices("cache")] IConnectionMultiplexer cache,
                                     [FromKeyedServices("data")] IConnectionMultiplexer data) : IHealthCheck
{
    public async Task<HealthCheckResult> CheckHealthAsync(HealthCheckContext context, CancellationToken ct = default)
    {
        try { await data.GetDatabase().PingAsync(); }
        catch (Exception ex) when (ex is RedisException or TimeoutException) { return HealthCheckResult.Unhealthy("Redis dữ liệu", ex); }

        return cache.IsConnected ? HealthCheckResult.Healthy()
                                 : HealthCheckResult.Degraded("Redis cache mất kết nối: chạy chậm hơn, vẫn phục vụ được");
    }
}
```

- Mất cache chỉ là `Degraded`. Coi nó là `Unhealthy` thì Redis chết một phút là **mọi pod** bị gỡ khỏi bộ cân bằng tải.
- Đừng đặt Redis vào **liveness**: khởi động lại pod không sửa được Redis ([CI/CD bài 9](../11-ci-cd/09-environments-deployment.md)).

### Tracing

`OpenTelemetry.Instrumentation.StackExchangeRedis` tạo span cho mỗi lệnh. Với kết nối đăng ký theo khóa, gắn tường minh bằng `ConfigureRedisInstrumentation`. Cân nhắc tắt việc ghi toàn bộ câu lệnh (`SetVerboseDatabaseStatements`): giá trị có thể chứa dữ liệu khách.

---

## 🧪 Kiểm thử

```csharp
public sealed class RedisFixture : IAsyncLifetime
{
    private readonly RedisContainer _container = new RedisBuilder().WithImage("redis:8.12").Build();
    public IConnectionMultiplexer Redis { get; private set; } = null!;

    public async Task InitializeAsync()
    {
        await _container.StartAsync();
        Redis = await ConnectionMultiplexer.ConnectAsync(_container.GetConnectionString());
    }
    public async Task DisposeAsync()
    {
        await Redis.DisposeAsync();
        await _container.DisposeAsync();
    }

    /// Mỗi test một tiền tố: chạy song song được, không cần FLUSHALL
    public IDatabase NewDatabase() => Redis.GetDatabase().WithKeyPrefix($"test:{Guid.NewGuid():N}:");
}

public sealed class FlashSaleTests(RedisFixture fx) : IClassFixture<RedisFixture>
{
    [Fact]
    public async Task Never_sells_more_than_available()
    {
        var db = fx.NewDatabase();
        await db.StringSetAsync("stock:{7}", 100);
        var sale = new FlashSale(db);                                       // bài 6

        var results = await Task.WhenAll(Enumerable.Range(0, 500).Select(i => sale.ReserveAsync("7", $"h{i}", $"c{i}", 1)));

        Assert.Equal(100, results.Count(r => r.Result == ReserveResult.Ok));
        Assert.Equal(0, (long)await db.StringGetAsync("stock:{7}"));
    }
}
```

`WithKeyPrefix` bọc `IDatabase` và tự thêm tiền tố cho mọi key, gồm cả `KEYS` trong script. Nó cũng là cách gọn để thêm tiền tố môi trường hay khách thuê trong ứng dụng thật.

Đừng giả lập `IDatabase` bằng Moq để test logic có TTL hay script: bạn sẽ test đúng những gì mình *tưởng* Redis làm.

---

## 🛒 Áp dụng vào bookstore

| Sự cố | Sửa |
|---|---|
| Timeout lúc 9h sáng thứ Hai | Bỏ `.Result` trong middleware; thêm analyzer cấm nó (`VSTHRD002`), nâng thành lỗi trên CI |
| Tăng timeout làm tệ hơn | Trả về 300 ms cho cache, 1 giây cho dữ liệu |
| Đăng xuất sau mỗi lần deploy | Khóa Data Protection trong Redis dữ liệu, có mã hóa |
| Giá cũ ở một số pod | `LocalCacheExpiration` 10 giây, và Pub/Sub để xóa L1 |
| Redis cache chết làm pod bị gỡ | `Degraded` thay vì `Unhealthy` |

**Metric cần có:** độ dài hàng đợi của thread pool (`dotnet.thread_pool.queue.length`) đặt **cạnh** số timeout của Redis trên cùng một biểu đồ. Hai đường cùng nhô lên là đã có câu trả lời, không cần hai ngày.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| `.Result`, `.Wait()` | Cạn thread pool, timeout giả | `await` xuyên suốt |
| Tăng timeout khi gặp timeout | Giữ luồng lâu hơn | Đọc thông báo lỗi |
| `ConnectionMultiplexer` cho mỗi request | Cạn socket | Singleton |
| Giá trị nhiều MB trên kết nối chung | Lệnh khác timeout | Chia nhỏ, nén, kết nối riêng |
| Tin rằng `HybridCache` xóa L1 ở mọi pod | Dữ liệu cũ | L1 ngắn, hoặc Pub/Sub |
| Giá trị trên 1 MB trong `HybridCache` | Không được cache, không ai biết | Tăng `MaximumPayloadBytes`, hoặc cắt nhỏ |
| `ConnectionMultiplexerFactory` trả `Task.FromResult` | Hai `HybridCache` trong một pod, xóa cache không có tác dụng | `await Task.Yield()` trước; test xóa theo thẻ |
| Khóa Data Protection trong Redis cache | Bị loại bỏ, mọi người đăng xuất | Redis dữ liệu |
| Redis cache trong liveness/readiness cứng | Redis chết kéo cả service | `Degraded` |

---

## 💼 Câu hỏi phỏng vấn

**1. Vì sao `ConnectionMultiplexer` nên là singleton?**
<details><summary>Đáp án</summary>

Nó ghép lệnh của nhiều luồng lên một kết nối, tự nối lại, giữ trạng thái topology, và an toàn đa luồng. Tạo mới tốn bắt tay TCP, TLS, xác thực và tài nguyên nền; tạo theo request dẫn tới cạn socket và timeout. Chỉ tạo thêm khi có server khác hoặc cần cô lập lưu lượng nặng.
</details>

**2. Gặp `RedisTimeoutException` nhưng Redis rảnh. Bạn điều tra thế nào?**
<details><summary>Đáp án</summary>

Đọc thông tin trong thông báo: số worker bận so với tối thiểu và số việc xếp hàng cho biết thread pool có cạn không; số byte đã nhận mà chưa đọc cho thấy Redis đã trả lời. Nguyên nhân hay gặp là gọi đồng bộ trên code bất đồng bộ, việc tính toán chiếm luồng, CPU của pod bị giới hạn, hoặc một câu trả lời rất lớn chặn hàng phía sau. Tăng timeout thường làm tệ hơn.
</details>

**3. `HybridCache` khác `IDistributedCache` thế nào? Có giới hạn gì?**
<details><summary>Đáp án</summary>

HybridCache có hai tầng, chống dồn trong một tiến trình, tự serialize, hỗ trợ xóa theo thẻ. Giới hạn: không vô hiệu hóa L1 trên các instance khác, không khóa giữa các instance, không trả bản cũ trong lúc làm mới, và bỏ qua giá trị vượt kích thước tối đa. Nên đặt thời hạn L1 ngắn.
</details>

**4. Vì sao người dùng bị đăng xuất sau mỗi lần deploy?**
<details><summary>Đáp án</summary>

Cookie xác thực được mã hóa bằng khóa Data Protection. Nếu khóa chỉ nằm trong từng container thì container mới sinh khóa mới và không giải được cookie cũ. Cần lưu bộ khóa ở nơi dùng chung như Redis có persistence, database hoặc kho khóa, đặt cùng tên ứng dụng cho mọi instance, và mã hóa khóa khi lưu.
</details>

**5. Health check nên xử lý Redis thế nào?**
<details><summary>Đáp án</summary>

Tùy vai trò. Redis làm cache: mất kết nối chỉ nên là Degraded vì ứng dụng vẫn phục vụ được. Redis giữ dữ liệu bắt buộc: có thể đưa vào readiness. Không đưa vào liveness vì khởi động lại pod không khắc phục được và có thể gây sập dây chuyền.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Viết endpoint gọi `StringGetAsync(...).Result`, bắn 500 request đồng thời, và đọc thông báo timeout. Đổi sang `await` và so sánh.
2. Lưu một giá trị 20 MB, đọc nó song song với 1.000 `GET` nhỏ trên cùng kết nối. Tách ra hai multiplexer và đo lại.

**Trung bình**
3. Chạy hai instance dùng `HybridCache` và chung một Redis. Sửa dữ liệu ở instance A, đo xem instance B thấy bản cũ bao lâu. Thêm Pub/Sub để xóa L1.
4. Tắt Redis cache khi có tải; so `BacklogPolicy.Default` và `FailFast`.

**Nâng cao**
5. Thay `HybridCache` bằng FusionCache cho một endpoint nóng; bật bản cũ dự phòng và backplane. So số truy vấn database khi 5 instance cùng bị miss.
6. Viết analyzer hoặc test kiến trúc cấm `.Result` và `.Wait()` trong tầng web, trừ những chỗ được đánh dấu.

---

## 🔗 Tài liệu tham khảo

- [StackExchange.Redis: Timeouts](https://seredis.dev/Timeouts) · [Configuration](https://seredis.dev/Configuration) · [Pipelines and multiplexers](https://seredis.dev/PipelinesMultiplexers)
- [HybridCache](https://learn.microsoft.com/aspnet/core/performance/caching/hybrid) · [Data Protection: key storage](https://learn.microsoft.com/aspnet/core/security/data-protection/implementation/key-storage-providers) · [Debug ThreadPool starvation](https://learn.microsoft.com/dotnet/core/diagnostics/debug-threadpool-starvation)
- [FusionCache](https://github.com/ZiggyCreatures/FusionCache) · [Testcontainers for .NET: Redis](https://dotnet.testcontainers.org/modules/redis/)
- Liên quan trong repo: [ASP.NET Core bài 9: Caching](../08-aspnet-core/09-caching-rate-limit.md) · [C# Core bài 12: Async/Await](../07-csharp-core/12-async-await.md)
