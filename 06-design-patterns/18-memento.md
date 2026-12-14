# Bài 18: Memento 🔵

> Chuyên đề: Design Pattern · [← Bài trước](17-mediator.md) · [Roadmap](ROADMAP.md) · [Bài sau →](19-observer.md)

> **Bối cảnh:** Khách bỏ sách vào giỏ trên điện thoại, đóng app, tối mở laptop thì giỏ **trống trơn**: giỏ chỉ nằm trong bộ nhớ của một instance server. Ở trang admin, nhân viên sửa một đơn hàng qua nhiều bước (đổi địa chỉ, thêm sách, đổi phí ship), rồi bấm "Hủy thay đổi", và đơn hàng **không quay về** trạng thái ban đầu vì code chỉ đảo ngược được bước cuối. Hai bài toán có chung câu hỏi: **chụp lại trạng thái** của một object thế nào để khôi phục sau, mà không phá vỡ đóng gói của nó? Đó là Memento.

## 🎯 Mục tiêu

- Phát biểu được ý định của Memento và ba vai trò: **Originator**, **Memento**, **Caretaker**.
- Cài snapshot/restore mà không lộ trạng thái nội bộ ra ngoài.
- Lưu snapshot bền vững (Redis, DB) dưới dạng JSON có **version**, và xử lý thay đổi cấu trúc dữ liệu theo thời gian.
- Nhận ra Memento trong framework: change tracker của ORM, snapshot trong event sourcing.

## 🧰 Chuẩn bị

- record, bất biến: [C# bài 4](../07-csharp-core/04-struct-record-enum.md); nested class Java: [Java OOP](../01-java-core/02-oop.md).
- Caching phân tán: [ASP.NET Core bài 9](../08-aspnet-core/09-caching-rate-limit.md), [Spring bài 8](../02-spring-boot/08-caching.md).
- Đã học [Command](14-command.md) và [Prototype](05-prototype.md).

---

## 📚 Lý thuyết

### Vấn đề & ý tưởng

GoF: *"Không vi phạm tính đóng gói, nắm bắt và đưa ra ngoài trạng thái nội bộ của một object để object có thể được khôi phục về trạng thái đó sau này."*

Cách ngây thơ là cho bên ngoài đọc/ghi mọi field (`cart.Items = savedItems; cart.Voucher = savedVoucher`). Làm vậy thì mọi bất biến của object (tổng tiền khớp với dòng hàng, voucher hợp lệ) có thể bị phá từ bên ngoài. Memento giải quyết bằng cách để **chính object** tạo bản chụp và **chính nó** khôi phục; bên giữ bản chụp chỉ cất đi, không đọc được bên trong.

```
 Originator (Cart)           Memento (CartSnapshot)          Caretaker (lịch sử / Redis)
 ┌─────────────────┐  Save() ┌──────────────────────┐ cất giữ ┌──────────────────────┐
 │ items, voucher, │ ──────► │ bản chụp bất biến,   │ ──────► │ chỉ lưu và trả lại,  │
 │ quy tắc nghiệp vụ│        │ "hộp đen" với bên    │         │ không đọc bên trong  │
 │                 │ ◄────── │ ngoài                │ ◄────── │                      │
 └─────────────────┘ Restore └──────────────────────┘ lấy ra  └──────────────────────┘
```

### Cấu trúc

```mermaid
classDiagram
    class OrderEditor {
        <<originator>>
        -address
        -lines
        -shippingFee
        +Save() Memento
        +Restore(Memento)
    }
    class Memento {
        <<bất biến, mờ đục>>
    }
    class EditSession {
        <<caretaker>>
        -original: Memento
        -checkpoints: Stack
        +Checkpoint()
        +UndoToLastCheckpoint()
        +DiscardAll()
    }
    OrderEditor ..> Memento : tạo / đọc
    EditSession o--> Memento : chỉ cất giữ
    EditSession --> OrderEditor
```

| Thành phần | Vai trò |
|---|---|
| Originator | Object có trạng thái cần lưu; tự tạo memento và tự khôi phục từ memento |
| Memento | Bản chụp **bất biến**; với bên ngoài là "hộp đen" |
| Caretaker | Giữ memento (stack, map, Redis, DB) và quyết định khi nào khôi phục; không sửa/đọc nội dung |

### Ví dụ tối giản

**C#**: memento là **nested class** có thành viên `private`, chỉ class bao (originator) đọc được.

```csharp
public sealed record OrderLine(string Isbn, int Quantity, decimal UnitPrice);

public sealed class OrderEditor
{
    private string _address;
    private List<OrderLine> _lines;
    private decimal _shippingFee;

    public OrderEditor(string address, IEnumerable<OrderLine> lines, decimal shippingFee)
    {
        _address = address; _lines = [.. lines]; _shippingFee = shippingFee;
    }

    public void ChangeAddress(string address, decimal newFee) { _address = address; _shippingFee = newFee; }
    public void AddLine(OrderLine line) => _lines.Add(line);
    public decimal Total => _lines.Sum(l => l.Quantity * l.UnitPrice) + _shippingFee;
    public override string ToString() => $"{_address} | {_lines.Count} dòng | {Total:N0}đ";

    // Memento: bên ngoài chỉ thấy kiểu Memento, không truy cập được field
    public sealed class Memento
    {
        internal Memento(string address, IReadOnlyList<OrderLine> lines, decimal fee) =>
            (Address, Lines, Fee) = (address, lines, fee);
        private string Address { get; }
        private IReadOnlyList<OrderLine> Lines { get; }
        private decimal Fee { get; }
        internal (string, IReadOnlyList<OrderLine>, decimal) Unpack() => (Address, Lines, Fee);
    }

    public Memento Save() => new(_address, _lines.ToArray(), _shippingFee);   // sao chép list: bản chụp độc lập

    public void Restore(Memento m)
    {
        var (address, lines, fee) = m.Unpack();
        _address = address; _lines = [.. lines]; _shippingFee = fee;
    }
}

// Caretaker
public sealed class EditSession(OrderEditor editor)
{
    private readonly OrderEditor.Memento _original = editor.Save();
    private readonly Stack<OrderEditor.Memento> _checkpoints = new();

    public void Checkpoint() => _checkpoints.Push(editor.Save());
    public void UndoToLastCheckpoint() { if (_checkpoints.TryPop(out var m)) editor.Restore(m); }
    public void DiscardAll() => editor.Restore(_original);
}

// Dùng
var editor = new OrderEditor("Q1, TP.HCM", [new("A", 1, 250_000)], 20_000);
var session = new EditSession(editor);

session.Checkpoint();
editor.ChangeAddress("Ba Đình, Hà Nội", 30_000);
session.Checkpoint();
editor.AddLine(new("B", 2, 120_000));
Console.WriteLine(editor);          // Ba Đình, Hà Nội | 2 dòng | 520.000đ
session.UndoToLastCheckpoint();
Console.WriteLine(editor);          // Ba Đình, Hà Nội | 1 dòng | 280.000đ
session.DiscardAll();
Console.WriteLine(editor);          // Q1, TP.HCM | 1 dòng | 270.000đ
```

> 📝 C# không có cách "chỉ class bao mới đọc được thành viên private của class lồng" (ngược với Java). Ví dụ dùng `internal` cho `Unpack()`: kín với assembly khác, đủ dùng trong thực tế. Cách khác là để memento là `private` nested class và trả ra ngoài dưới một interface rỗng `IMemento`.

**Java**: nested `static` class với field `private`. Java cho phép class bao đọc thành viên private của class lồng, nên đóng gói chặt hơn.

```java
public final class OrderEditor {
    private String address;
    private List<OrderLine> lines;
    private BigDecimal shippingFee;

    public OrderEditor(String address, List<OrderLine> lines, BigDecimal shippingFee) {
        this.address = address; this.lines = new ArrayList<>(lines); this.shippingFee = shippingFee;
    }

    public void changeAddress(String address, BigDecimal fee) { this.address = address; this.shippingFee = fee; }
    public void addLine(OrderLine line) { lines.add(line); }

    public static final class Memento {
        private final String address;              // private: chỉ OrderEditor đọc được
        private final List<OrderLine> lines;
        private final BigDecimal fee;
        private Memento(String address, List<OrderLine> lines, BigDecimal fee) {
            this.address = address; this.lines = List.copyOf(lines); this.fee = fee;
        }
    }

    public Memento save() { return new Memento(address, lines, shippingFee); }

    public void restore(Memento m) {
        this.address = m.address;
        this.lines = new ArrayList<>(m.lines);
        this.shippingFee = m.fee;
    }
}

public final class EditSession {
    private final OrderEditor editor;
    private final OrderEditor.Memento original;
    private final Deque<OrderEditor.Memento> checkpoints = new ArrayDeque<>();

    public EditSession(OrderEditor editor) { this.editor = editor; this.original = editor.save(); }
    public void checkpoint() { checkpoints.push(editor.save()); }
    public void undoToLastCheckpoint() { var m = checkpoints.poll(); if (m != null) editor.restore(m); }
    public void discardAll() { editor.restore(original); }
}
```

### Các biến thể

**1. Memento so với undo bằng Command.** Có hai cách hoàn tác:

| | Command + Undo ([bài 14](14-command.md)) | Memento |
|---|---|---|
| Lưu gì | Thao tác + dữ liệu đủ để **đảo ngược** nó (giá cũ) | **Toàn bộ** trạng thái tại một thời điểm |
| Bộ nhớ | Nhỏ | Lớn nếu object lớn hoặc chụp thường xuyên |
| Viết code | Mỗi thao tác phải viết `Undo` đúng | Không cần biết thao tác là gì |
| Phù hợp | Thao tác ít, dễ đảo ngược | Nhiều thao tác phức tạp, đảo ngược từng cái khó |

Thường kết hợp: command dùng memento để lưu trạng thái trước khi chạy.

**2. Memento bền vững (serialize).** Khi memento phải sống qua nhiều request, nhiều instance hoặc restart, nó được serialize thành JSON và lưu ở Redis/DB. Lúc này "hộp đen" là một chuỗi JSON, và cần thêm **số version** để đọc được snapshot cũ sau khi cấu trúc class thay đổi.

---

## 🛒 Áp dụng vào dự án

### Code "trước": mùi code

```csharp
// Giỏ hàng nằm trong bộ nhớ của instance → mất khi restart, không dùng chung giữa các máy
builder.Services.AddSingleton<ConcurrentDictionary<string, Cart>>();

// Hoặc: lưu thẳng entity Cart (có navigation, lazy proxy, trạng thái nội bộ) vào session
HttpContext.Session.SetString("cart", JsonSerializer.Serialize(cart));   // lộ mọi field, vỡ khi đổi class
```

```java
// Lưu cả object Cart vào HttpSession bằng Java serialization: vỡ khi đổi class (serialVersionUID),
// session sticky vào một server, và mở rủi ro bảo mật của deserialization
session.setAttribute("cart", cart);
```

Mùi code:
- Trạng thái chỉ nằm ở bộ nhớ một instance.
- Serialize **nguyên object nghiệp vụ**: lộ trạng thái nội bộ, gắn chặt định dạng lưu trữ với cấu trúc class, đổi class là đọc dữ liệu cũ bị lỗi.

### Refactor bằng pattern

`Cart` (originator) tự tạo **snapshot** là một record đơn giản, có version; caretaker là một repository lưu snapshot vào Redis.

**C#**

```csharp
public sealed class Cart
{
    private readonly Dictionary<string, int> _items = new();
    private string? _voucherCode;

    public IReadOnlyDictionary<string, int> Items => _items;

    public void Add(string isbn, int qty) => _items[isbn] = _items.GetValueOrDefault(isbn) + qty;
    public void ApplyVoucher(string code) => _voucherCode = code;

    // ---- Memento ----
    public CartSnapshot ToSnapshot() =>
        new(Version: 2, Items: _items.Select(kv => new CartSnapshot.Item(kv.Key, kv.Value)).ToArray(), VoucherCode: _voucherCode);

    public static Cart FromSnapshot(CartSnapshot s)
    {
        var cart = new Cart();
        foreach (var item in s.Items.Where(i => i.Quantity > 0)) cart._items[item.Isbn] = item.Quantity;   // vẫn kiểm tra bất biến
        cart._voucherCode = s.VoucherCode;
        return cart;
    }
}

// Định dạng lưu trữ: record đơn giản, có version, tách khỏi class nghiệp vụ
public sealed record CartSnapshot(int Version, CartSnapshot.Item[] Items, string? VoucherCode)
{
    public sealed record Item(string Isbn, int Quantity);
}

// Caretaker
public sealed class CartStore(IDistributedCache cache)
{
    private static readonly DistributedCacheEntryOptions Ttl = new() { SlidingExpiration = TimeSpan.FromDays(30) };

    public async Task SaveAsync(string userId, Cart cart, CancellationToken ct) =>
        await cache.SetStringAsync($"cart:{userId}", JsonSerializer.Serialize(cart.ToSnapshot()), Ttl, ct);

    public async Task<Cart> LoadAsync(string userId, CancellationToken ct)
    {
        var json = await cache.GetStringAsync($"cart:{userId}", ct);
        if (json is null) return new Cart();
        return Cart.FromSnapshot(Upgrade(JsonNode.Parse(json)!));
    }

    // Đọc snapshot định dạng cũ: v1 lưu "lines" thay vì "Items"
    private static CartSnapshot Upgrade(JsonNode node) => (int?)node["Version"] switch
    {
        2 => node.Deserialize<CartSnapshot>()!,
        _ => new CartSnapshot(2,
                node["lines"]!.AsArray().Select(l => new CartSnapshot.Item((string)l!["isbn"]!, (int)l["qty"]!)).ToArray(),
                null),
    };
}

builder.Services.AddStackExchangeRedisCache(o => o.Configuration = builder.Configuration.GetConnectionString("Redis"));
builder.Services.AddScoped<CartStore>();
```

**Java**

```java
public final class Cart {
    private final Map<String, Integer> items = new LinkedHashMap<>();
    private String voucherCode;

    public void add(String isbn, int qty) { items.merge(isbn, qty, Integer::sum); }
    public void applyVoucher(String code) { this.voucherCode = code; }

    public CartSnapshot toSnapshot() {
        var list = items.entrySet().stream().map(e -> new CartSnapshot.Item(e.getKey(), e.getValue())).toList();
        return new CartSnapshot(2, list, voucherCode);
    }

    public static Cart fromSnapshot(CartSnapshot s) {
        var cart = new Cart();
        s.items().stream().filter(i -> i.quantity() > 0).forEach(i -> cart.items.put(i.isbn(), i.quantity()));
        cart.voucherCode = s.voucherCode();
        return cart;
    }
}

public record CartSnapshot(int version, List<Item> items, String voucherCode) {
    public record Item(String isbn, int quantity) {}
}

@Component
public class CartStore {
    private static final Duration TTL = Duration.ofDays(30);
    private final StringRedisTemplate redis;
    private final ObjectMapper json;
    // constructor...

    public void save(String userId, Cart cart) throws JsonProcessingException {
        redis.opsForValue().set("cart:" + userId, json.writeValueAsString(cart.toSnapshot()), TTL);
    }

    public Cart load(String userId) throws JsonProcessingException {
        var raw = redis.opsForValue().get("cart:" + userId);
        return raw == null ? new Cart() : Cart.fromSnapshot(json.readValue(raw, CartSnapshot.class));
        // nâng cấp định dạng cũ: đọc JsonNode, kiểm tra "version" giống bản C#
    }
}
```

Điểm quan trọng:
- **Snapshot là hợp đồng dữ liệu riêng**, không phải bản thân class `Cart`. Đổi tên field private trong `Cart` không làm hỏng dữ liệu đã lưu.
- `FromSnapshot` **vẫn kiểm tra bất biến** (bỏ dòng số lượng ≤ 0): dữ liệu từ bên ngoài không được tin tuyệt đối.
- Có `Version` để nâng cấp snapshot cũ khi cấu trúc thay đổi.

### Phiên bản Spring Boot & ASP.NET Core

**Sửa đơn hàng nhiều bước trên web.** Không giữ `EditSession` trong bộ nhớ server. Hai cách phổ biến:

1. **Snapshot lưu DB/Redis theo phiên sửa:** khi bắt đầu sửa, lưu snapshot gốc với `editSessionId`; mỗi bước lưu checkpoint; "Hủy thay đổi" khôi phục từ snapshot gốc. Phù hợp khi các bước sửa được ghi ngay xuống DB.
2. **Bản nháp riêng:** mọi thay đổi ghi vào bản nháp (draft), đơn hàng thật chỉ đổi khi bấm "Lưu". "Hủy" = xóa bản nháp. Thường đơn giản hơn và là cách nên chọn trước.

**Optimistic concurrency** cũng dựa trên ý tưởng snapshot: lưu version (`rowversion` / `xmin` / `@Version`) lúc đọc, so sánh lúc ghi. EF Core giữ **giá trị gốc** của mọi property được theo dõi (`entry.OriginalValues`), và `entry.CurrentValues.SetValues(entry.OriginalValues)` khôi phục entity về lúc vừa nạp: một memento do ORM quản lý.

```csharp
var entry = db.Entry(order);
entry.CurrentValues.SetValues(entry.OriginalValues);   // bỏ mọi thay đổi chưa lưu trên entity này
entry.State = EntityState.Unchanged;
```

Bên Hibernate, tương đương là `entityManager.refresh(entity)` (nạp lại từ DB) hoặc `detach` rồi bỏ đi.

> ☕ **So với Java:** Java cho phép class bao truy cập thành viên `private` của class lồng và ngược lại, nên Memento "hộp đen" đúng nghĩa GoF dễ viết hơn. C# chỉ cho class lồng đọc private của class bao, không có chiều ngược lại; phải dùng `internal` hoặc interface rỗng. Về lưu trữ, cả hai nên tránh serialization nhị phân của nền tảng (`Serializable` của Java, `BinaryFormatter` đã bị loại bỏ khỏi .NET 9) và dùng JSON với kiểu dữ liệu tường minh.

---

## 🔍 Gặp ở đâu trong JDK/Spring & .NET

| Nền tảng | Ví dụ | Ghi chú |
|---|---|---|
| JDK | `java.io.Serializable` | Cơ chế chụp trạng thái object (không khuyến khích cho lưu trữ lâu dài) |
| JDK | `javax.swing.undo.UndoManager` + `UndoableEdit` | Undo kiểu Command, nhiều edit lưu trạng thái trước |
| Spring | Spring Session (lưu session vào Redis/JDBC) | Caretaker cho trạng thái phiên |
| Hibernate | Snapshot trong persistence context để dirty checking | So bản chụp lúc nạp với trạng thái hiện tại |
| .NET | EF Core `EntityEntry.OriginalValues` | Bản chụp giá trị lúc nạp |
| .NET | `IDistributedCache`, ASP.NET Core Session | Caretaker |
| Kiến trúc | Snapshot trong event sourcing (Marten, Axon, EventStoreDB) | Chụp trạng thái aggregate để không phải replay mọi event |

Dirty checking của Hibernate và change tracking của EF Core là ứng dụng Memento hằng ngày: lúc nạp entity, ORM giữ một bản chụp; lúc `SaveChanges` / flush, nó so bản chụp với trạng thái hiện tại để sinh câu `UPDATE` chỉ cho các cột đã đổi.

---

## ⚖️ Khi nào dùng / Khi nào KHÔNG dùng

**Dùng khi:**
- Cần **khôi phục** trạng thái trước đó: hủy thay đổi, checkpoint, undo nhiều bước khi đảo ngược từng thao tác khó.
- Cần **lưu và nạp lại** trạng thái của object qua request/restart (giỏ hàng, bản nháp, wizard nhiều bước) mà không lộ cấu trúc bên trong.
- Cần chụp trạng thái để so sánh (phát hiện thay đổi, audit "trước/sau").

**KHÔNG dùng khi:**
- Object nhỏ, mọi field đã public và bất biến: chính object (record) là snapshot, không cần lớp memento riêng.
- Trạng thái **rất lớn** và chụp thường xuyên: tốn bộ nhớ; cân nhắc lưu thay đổi (Command, event) thay vì toàn bộ trạng thái.
- Chỉ cần "hủy thay đổi" cho dữ liệu chưa lưu: không gọi `SaveChanges` / rollback transaction là đủ.

---

## 🔄 So sánh với pattern dễ nhầm

- **Command** ([bài 14](14-command.md)): lưu **thao tác** để đảo ngược; Memento lưu **trạng thái**. Hay dùng chung.
- **Prototype** ([bài 5](05-prototype.md)): sao chép object để tạo **object mới** dùng tiếp; Memento chụp trạng thái để **khôi phục** object cũ, và bản chụp không phải là một object nghiệp vụ dùng được.
- **Event sourcing**: lưu **mọi** event; snapshot (memento) chỉ là tối ưu để không phải replay từ đầu.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Vì sao sai | Cách đúng |
|---|---|---|
| Memento giữ **tham chiếu** tới list/object có thể thay đổi của originator | Sửa originator làm hỏng luôn bản chụp | Sao chép sâu phần thay đổi được (`ToArray`, `List.copyOf`) |
| Serialize thẳng entity/class nghiệp vụ để lưu | Đổi class là không đọc được dữ liệu cũ; lộ trạng thái nội bộ | Snapshot là record riêng, có version |
| Khôi phục không kiểm tra bất biến | Dữ liệu hỏng/độc hại từ Redis/DB lọt vào object | `FromSnapshot` vẫn validate |
| Giữ lịch sử undo vô hạn trong bộ nhớ | Rò rỉ bộ nhớ | Giới hạn số checkpoint, TTL khi lưu ngoài |
| Dùng `BinaryFormatter` / Java serialization cho dữ liệu lưu trữ | Lỗ hổng deserialization, vỡ khi đổi class | JSON với kiểu tường minh |
| Snapshot chứa dữ liệu nhạy cảm lưu ở Redis không mã hóa | Lộ dữ liệu | Không lưu thứ không cần; mã hóa / bảo vệ Redis |

---

## 💼 Câu hỏi phỏng vấn

**1. Memento pattern gồm những vai trò nào?**
<details><summary>Đáp án</summary>

Originator: object có trạng thái, tự tạo memento và tự khôi phục từ memento. Memento: bản chụp bất biến, mờ đục với bên ngoài. Caretaker: giữ memento (stack, Redis, DB), quyết định khi nào khôi phục nhưng không đọc/sửa nội dung.
</details>

**2. Vì sao không cho bên ngoài đọc/ghi trực tiếp mọi field để lưu và khôi phục?**
<details><summary>Đáp án</summary>

Vì phá vỡ đóng gói: bên ngoài có thể đặt object vào trạng thái không hợp lệ, và mọi nơi lưu/khôi phục bị gắn chặt với cấu trúc nội bộ. Để originator tự tạo và tự khôi phục giữ được bất biến và cho phép đổi cấu trúc bên trong mà không ảnh hưởng nơi lưu.
</details>

**3. Undo bằng Memento khác undo bằng Command thế nào?**
<details><summary>Đáp án</summary>

Command lưu thao tác và dữ liệu đủ để đảo ngược nó (nhỏ, nhưng mỗi thao tác phải viết `Undo` đúng). Memento lưu toàn bộ trạng thái (không cần biết thao tác là gì, nhưng tốn bộ nhớ hơn). Thường kết hợp: command chụp memento trước khi chạy.
</details>

**4. Lưu snapshot ra Redis/DB cần chú ý gì?**
<details><summary>Đáp án</summary>

Snapshot là hợp đồng dữ liệu riêng (record đơn giản), không serialize thẳng class nghiệp vụ; có số version và code nâng cấp định dạng cũ; validate khi khôi phục; dùng JSON thay cho serialization nhị phân; đặt TTL; không lưu dữ liệu nhạy cảm không cần thiết.
</details>

**5. ORM dùng Memento ở đâu?**
<details><summary>Đáp án</summary>

Change tracking: EF Core giữ `OriginalValues`, Hibernate giữ snapshot trong persistence context. Khi lưu, ORM so trạng thái hiện tại với bản chụp để biết cột nào đổi và sinh `UPDATE` tương ứng (dirty checking). Bản chụp gốc cũng dùng để khôi phục entity về lúc vừa nạp.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Chạy ví dụ `OrderEditor` + `EditSession`, rồi cố ý bỏ `ToArray()` trong `Save()` (C#) / `List.copyOf` (Java). Quan sát lỗi khi khôi phục và giải thích.
2. Giới hạn `EditSession` giữ tối đa 10 checkpoint, bỏ cái cũ nhất khi đầy.

**Trung bình**
3. Cài `CartStore` lưu giỏ hàng vào Redis ở cả hai framework (chạy Redis bằng Docker). Viết test: thêm sách → lưu → tạo instance mới → nạp lại đúng giỏ.
4. Đổi cấu trúc snapshot lên version 3 (thêm `AddedAt` cho từng dòng). Viết code nâng cấp v1 và v2 lên v3, và test cho cả ba định dạng.

**Nâng cao**
5. Cài chức năng "sửa đơn hàng bằng bản nháp" cho admin: bắt đầu sửa tạo draft, các bước sửa ghi vào draft, "Lưu" áp draft vào đơn thật với kiểm tra optimistic concurrency, "Hủy" xóa draft. So sánh với cách lưu snapshot gốc rồi khôi phục.

---

## 🔗 Tài liệu tham khảo

- Gamma, Helm, Johnson, Vlissides: *Design Patterns* (1994), chương Memento
- [Refactoring.Guru: Memento](https://refactoring.guru/design-patterns/memento)
- [Microsoft Learn: Distributed caching (`IDistributedCache`)](https://learn.microsoft.com/aspnet/core/performance/caching/distributed)
- [Microsoft Learn: EF Core change tracking](https://learn.microsoft.com/ef/core/change-tracking/)
- [Microsoft Learn: BinaryFormatter migration guide](https://learn.microsoft.com/dotnet/standard/serialization/binaryformatter-migration-guide/)
- [Spring Session](https://docs.spring.io/spring-session/reference/)
- Liên quan trong repo: [Command](14-command.md) · [Prototype](05-prototype.md) · [ASP.NET Core bài 9](../08-aspnet-core/09-caching-rate-limit.md) · [EF Core](../08-aspnet-core/06-ef-core.md)
