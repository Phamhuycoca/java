# Bài 5: Prototype 🔵

> Chuyên đề: Design Pattern · [← Bài trước](04-builder.md) · [Roadmap](ROADMAP.md) · [Bài sau →](06-adapter.md)

> **Bối cảnh:** Đội marketing của bookstore tạo khuyến mãi theo **mẫu**: "Flash Sale cuối tuần" có sẵn danh sách thể loại áp dụng, mức giảm, giới hạn mỗi khách, khung giờ. Mỗi tuần họ **nhân bản** mẫu rồi sửa vài chỗ. Một lần, admin thêm thể loại "Manga" cho đợt sale tuần này, và đợt tuần trước, cùng **mẫu gốc**, cũng tự dưng có "Manga". Nguyên nhân: bản sao dùng chung `List` với bản gốc (**shallow copy**). Prototype là pattern "tạo object mới bằng cách sao chép object có sẵn", và cái bẫy lớn nhất của nó chính là **sao chép nông hay sâu**.

## 🎯 Mục tiêu

- Phát biểu được ý định của Prototype và biết khi nào "sao chép" tiện hơn "tạo mới".
- Phân biệt **shallow copy** và **deep copy**, nhận ra lỗi chia sẻ trạng thái do sao chép nông.
- Biết các cách sao chép trong C# (`with`, copy constructor, `MemberwiseClone`) và Java (copy constructor, `clone()`), và vì sao **không nên** dùng `ICloneable` / `Cloneable`.
- Không nhầm Prototype pattern với **prototype scope** của Spring.

## 🧰 Chuẩn bị

- record và `with`: [C# bài 4](../07-csharp-core/04-struct-record-enum.md); record Java: [Java OOP](../01-java-core/02-oop.md).
- Kiểu tham chiếu và kiểu giá trị: [C# bài 2](../07-csharp-core/02-syntax-types.md).
- Đã học [bài 4: Builder](04-builder.md).

---

## 📚 Lý thuyết

### Vấn đề & ý tưởng

GoF: *"Chỉ định loại object cần tạo bằng một instance mẫu, và tạo object mới bằng cách sao chép mẫu đó."*

Sao chép hợp lý hơn tạo mới khi:
- Object có **nhiều cấu hình**, và cấu hình mới chỉ khác mẫu vài chỗ (mẫu khuyến mãi, mẫu đơn hàng định kỳ, mẫu email).
- Tạo object từ đầu **tốn kém** (nạp từ DB, tính toán nặng), còn sao chép thì rẻ.
- Code chỉ có object qua **interface**, không biết class cụ thể để `new`, nhưng vẫn cần một bản sao (object tự biết sao chép chính nó).

### Shallow copy vs deep copy

```
 Shallow copy                              Deep copy
 ┌──────────┐      ┌───────────────┐       ┌──────────┐    ┌───────────────┐
 │ original │─────►│ List<string>  │       │ original │───►│ List<string>  │
 └──────────┘      │ [Tiểu thuyết] │       └──────────┘    │ [Tiểu thuyết] │
 ┌──────────┐      │               │       ┌──────────┐    └───────────────┘
 │  copy    │─────►│ (dùng chung!) │       │  copy    │───►┌───────────────┐
 └──────────┘      └───────────────┘       └──────────┘    │ [Tiểu thuyết] │  (bản riêng)
                                                           └───────────────┘
```

- **Shallow copy:** sao chép giá trị từng field. Field kiểu tham chiếu (list, object con) được chép **địa chỉ**, nên bản sao và bản gốc **dùng chung** object con.
- **Deep copy:** sao chép cả object con, đệ quy. Hai bản độc lập hoàn toàn.

Shallow copy **an toàn** nếu mọi object con đều **bất biến** (`string`, `decimal`, record chỉ chứa giá trị bất biến, `ImmutableList`, `List.of`). Đây là lý do lớn nhất để thiết kế object bất biến: sao chép nông là đủ.

### Cấu trúc

```mermaid
classDiagram
    class IPrototype~T~ {
        <<interface>>
        +Clone() T
    }
    class Promotion {
        +Name
        +Categories
        +Clone() Promotion
    }
    class PromotionTemplates {
        -templates: Map
        +NewFrom(key) Promotion
    }
    IPrototype <|.. Promotion
    PromotionTemplates o-- Promotion : giữ các mẫu
    Client --> PromotionTemplates
```

| Thành phần | Vai trò |
|---|---|
| Prototype | Khai báo method sao chép (`Clone()` / copy constructor) |
| Concrete Prototype | Tự sao chép chính nó, quyết định phần nào sao nông, phần nào sao sâu |
| Prototype Registry (tùy chọn) | Lưu các mẫu theo tên, trả **bản sao** khi được yêu cầu |
| Client | Lấy bản sao rồi chỉnh sửa, không `new` từ đầu |

### Ví dụ tối giản

**Lỗi shallow copy với record**

**C#**

```csharp
public sealed record Promotion(string Name, decimal PercentOff, List<string> Categories);

var template = new Promotion("Flash Sale", 20, ["Tiểu thuyết"]);
var thisWeek = template with { Name = "Flash Sale 14/12" };   // with = shallow copy

thisWeek.Categories.Add("Manga");
Console.WriteLine(string.Join(", ", template.Categories));    // Tiểu thuyết, Manga  🐛
```

**Java**

```java
public record Promotion(String name, BigDecimal percentOff, List<String> categories) {}

var template = new Promotion("Flash Sale", new BigDecimal("20"), new ArrayList<>(List.of("Tiểu thuyết")));
var thisWeek = new Promotion("Flash Sale 14/12", template.percentOff(), template.categories()); // chép tham chiếu

thisWeek.categories().add("Manga");
System.out.println(template.categories());    // [Tiểu thuyết, Manga]  🐛
```

**Cách sửa 1 (khuyến nghị): làm object con bất biến**, khi đó shallow copy là an toàn.

**C#**

```csharp
public sealed record Promotion(string Name, decimal PercentOff, IReadOnlyList<string> Categories);

var template = new Promotion("Flash Sale", 20, ["Tiểu thuyết"]);
var thisWeek = template with
{
    Name = "Flash Sale 14/12",
    Categories = [.. template.Categories, "Manga"],    // tạo list mới, không sửa list cũ
};
// template.Categories vẫn là [Tiểu thuyết]
```

**Java**

```java
public record Promotion(String name, BigDecimal percentOff, List<String> categories) {
    public Promotion {
        categories = List.copyOf(categories);   // luôn giữ bản bất biến của riêng mình
    }

    public Promotion withName(String newName) { return new Promotion(newName, percentOff, categories); }

    public Promotion withCategory(String extra) {
        var list = new ArrayList<>(categories);
        list.add(extra);
        return new Promotion(name, percentOff, list);
    }
}

var thisWeek = template.withName("Flash Sale 14/12").withCategory("Manga");
```

> ⚠️ Chỉ đổi kiểu sang `IReadOnlyList<T>` bên C# là chưa đủ: nếu truyền vào một `List<T>` rồi giữ tham chiếu bên ngoài, người ngoài vẫn sửa được. Khi cần chắc chắn, sao chép trong constructor (`Categories = categories.ToArray()`) hoặc dùng `ImmutableArray<T>` / `FrozenSet<T>`.

**Cách sửa 2: object có trạng thái thay đổi được thì viết copy constructor sao chép sâu.**

**C#**

```csharp
public sealed class PromotionDraft
{
    public string Name { get; set; }
    public decimal PercentOff { get; set; }
    public List<string> Categories { get; }
    public Dictionary<Guid, int> LimitPerBook { get; }

    public PromotionDraft(string name, decimal percentOff)
    {
        Name = name; PercentOff = percentOff;
        Categories = []; LimitPerBook = [];
    }

    // Copy constructor: tự quyết định sao chép sâu từng phần
    private PromotionDraft(PromotionDraft other)
    {
        Name = other.Name;
        PercentOff = other.PercentOff;
        Categories = [.. other.Categories];                    // list mới
        LimitPerBook = new Dictionary<Guid, int>(other.LimitPerBook);
    }

    public PromotionDraft Clone() => new(this);
}
```

**Java**

```java
public final class PromotionDraft {
    private String name;
    private BigDecimal percentOff;
    private final List<String> categories;
    private final Map<UUID, Integer> limitPerBook;

    public PromotionDraft(String name, BigDecimal percentOff) {
        this.name = name; this.percentOff = percentOff;
        this.categories = new ArrayList<>(); this.limitPerBook = new HashMap<>();
    }

    // Copy constructor (Effective Java Item 13 khuyên dùng thay cho clone())
    public PromotionDraft(PromotionDraft other) {
        this.name = other.name;
        this.percentOff = other.percentOff;               // BigDecimal bất biến: chép tham chiếu là đủ
        this.categories = new ArrayList<>(other.categories);
        this.limitPerBook = new HashMap<>(other.limitPerBook);
    }

    public PromotionDraft copy() { return new PromotionDraft(this); }
    // getter/setter...
}
```

### Các biến thể

| Cách | C# | Java | Nhận xét |
|---|---|---|---|
| Ngôn ngữ hỗ trợ | `record` + `with` | (record không có `with`; Lombok `@With`, `toBuilder()`) | Shallow; an toàn khi các field bất biến |
| Copy constructor / method `Copy()` | ✅ | ✅ | Rõ ràng, tự kiểm soát nông/sâu. **Khuyến nghị** |
| Clone có sẵn của runtime | `MemberwiseClone()` (protected, shallow) | `Object.clone()` + `Cloneable` | Chỉ là shallow; `Cloneable` có nhiều vấn đề thiết kế |
| Interface chuẩn | `ICloneable` | `Cloneable` | **Tránh**: không nói rõ nông hay sâu, trả `object` / cần ép kiểu |
| Serialize rồi deserialize | `JsonSerializer` | Jackson | Deep copy "lười", chậm, mất kiểu đa hình/field private; chỉ dùng cho object nhỏ, ít khi chạy |

> ☕ **So với Java:** `Cloneable` của Java là interface **không có method**; nó chỉ bật hành vi của `Object.clone()` (protected), một cơ chế tạo object không qua constructor, ném checked exception, và không hợp với field `final`. *Effective Java* Item 13 khuyên dùng copy constructor hoặc copy factory. Bên C#, `ICloneable.Clone()` trả `object` và tài liệu .NET khuyên không dùng nó trong API công khai vì không nói rõ là nông hay sâu. Hai nền tảng đi tới cùng kết luận: **viết method sao chép riêng, đặt tên rõ ràng**.

---

## 🛒 Áp dụng vào dự án

### Code "trước": mùi code

**C#**

```csharp
app.MapPost("/promotions/from-template/{key}", async (string key, BookstoreDb db) =>
{
    var t = await db.PromotionTemplates.Include(x => x.Categories).SingleAsync(x => x.Key == key);

    // Chép tay từng trường. Template thêm trường mới (MaxUsesPerCustomer) → quên chép ở đây
    var promo = new Promotion
    {
        Name = t.Name,
        PercentOff = t.PercentOff,
        Categories = t.Categories,     // 🐛 dùng chung collection entity của template
        StartsAt = DateTime.UtcNow,
    };
    db.Promotions.Add(promo);
    await db.SaveChangesAsync();
    return Results.Created($"/promotions/{promo.Id}", promo.Id);
});
```

**Java**

```java
@PostMapping("/promotions/from-template/{key}")
public UUID fromTemplate(@PathVariable String key) {
    var t = templateRepo.findByKey(key).orElseThrow();
    var promo = new Promotion();
    promo.setName(t.getName());
    promo.setPercentOff(t.getPercentOff());
    promo.setCategories(t.getCategories());   // 🐛 dùng chung collection do Hibernate quản lý
    promo.setStartsAt(Instant.now());
    return promoRepo.save(promo).getId();
}
```

Mùi code:
- Logic "sao chép mẫu" nằm ở controller và bị lặp ở mọi nơi cần nhân bản.
- Chép tay từng trường: thêm trường mới vào mẫu thì dễ quên chép.
- Chia sẻ collection giữa hai entity: với ORM có thể làm hỏng quan hệ hoặc ném lỗi "collection was shared" (Hibernate: `HibernateException: Found shared references to a collection`).

### Refactor bằng pattern

Đối tượng **tự biết cách tạo bản sao** dùng được của chính nó. Logic sao chép nằm cạnh định nghĩa field, nên thêm field là thấy ngay phải chép.

**C#**

```csharp
public class PromotionTemplate
{
    public Guid Id { get; private set; }
    public string Key { get; private set; } = default!;
    public string Name { get; private set; } = default!;
    public decimal PercentOff { get; private set; }
    public int MaxUsesPerCustomer { get; private set; }
    public List<Category> Categories { get; private set; } = [];

    /// Tạo một Promotion mới (entity riêng, collection riêng) từ mẫu.
    public Promotion Instantiate(DateTimeOffset startsAt, DateTimeOffset endsAt) =>
        new(name: $"{Name} {startsAt:dd/MM}",
            percentOff: PercentOff,
            maxUsesPerCustomer: MaxUsesPerCustomer,
            categories: [.. Categories],         // list mới; Category là entity tham chiếu, dùng chung là đúng
            startsAt, endsAt);
}

app.MapPost("/promotions/from-template/{key}", async (string key, PromotionRequest req, BookstoreDb db) =>
{
    var template = await db.PromotionTemplates.Include(x => x.Categories).SingleAsync(x => x.Key == key);
    var promo = template.Instantiate(req.StartsAt, req.EndsAt);
    db.Promotions.Add(promo);
    await db.SaveChangesAsync();
    return Results.Created($"/promotions/{promo.Id}", promo.Id);
});
```

**Java**

```java
@Entity
public class PromotionTemplate {
    @Id private UUID id;
    private String key;
    private String name;
    private BigDecimal percentOff;
    private int maxUsesPerCustomer;
    @ManyToMany private Set<Category> categories = new HashSet<>();

    public Promotion instantiate(Instant startsAt, Instant endsAt) {
        return new Promotion(name + " " + DateTimeFormatter.ofPattern("dd/MM").withZone(ZoneId.of("Asia/Ho_Chi_Minh")).format(startsAt),
                percentOff, maxUsesPerCustomer,
                new HashSet<>(categories),       // collection mới, phần tử Category dùng chung
                startsAt, endsAt);
    }
}

@PostMapping("/promotions/from-template/{key}")
@Transactional
public UUID fromTemplate(@PathVariable String key, @RequestBody PromotionRequest req) {
    var template = templateRepo.findByKey(key).orElseThrow();
    return promoRepo.save(template.instantiate(req.startsAt(), req.endsAt())).getId();
}
```

Chú ý quyết định "sâu tới đâu": **collection** được tạo mới, nhưng các phần tử `Category` vẫn là **cùng** entity, vì khuyến mãi mới áp dụng cho đúng những thể loại đó, không phải bản sao của thể loại. Deep copy "mọi thứ" ở đây là sai. Sao chép sâu tới đâu là **quyết định nghiệp vụ**, không phải chi tiết kỹ thuật.

### Phiên bản Spring Boot & ASP.NET Core

**Prototype registry giữ mẫu trong bộ nhớ** (mẫu ít khi đổi, nạp lúc khởi động). Mẫu phải **bất biến**, và registry chỉ trả **bản sao**:

**C#**

```csharp
public sealed record EmailTemplate(string Subject, string HtmlBody, IReadOnlyList<string> Bcc);

public sealed class EmailTemplateRegistry
{
    private readonly FrozenDictionary<string, EmailTemplate> _templates;

    public EmailTemplateRegistry(IEnumerable<KeyValuePair<string, EmailTemplate>> templates) =>
        _templates = templates.ToFrozenDictionary();

    // Record bất biến: trả thẳng instance là an toàn; client dùng `with` để tùy biến
    public EmailTemplate Get(string key) => _templates[key];
}

builder.Services.AddSingleton(sp => new EmailTemplateRegistry(LoadTemplatesFromDisk()));

var mail = registry.Get("order-placed") with { Subject = $"Đơn #{order.Code} đã được đặt" };
```

**Java**

```java
public record EmailTemplate(String subject, String htmlBody, List<String> bcc) {
    public EmailTemplate { bcc = List.copyOf(bcc); }
    public EmailTemplate withSubject(String s) { return new EmailTemplate(s, htmlBody, bcc); }
}

@Component
public class EmailTemplateRegistry {
    private final Map<String, EmailTemplate> templates;
    public EmailTemplateRegistry(TemplateLoader loader) { this.templates = Map.copyOf(loader.loadAll()); }
    public EmailTemplate get(String key) { return templates.get(key); }
}

var mail = registry.get("order-placed").withSubject("Đơn #" + order.code() + " đã được đặt");
```

Đây là Prototype trong dạng hiện đại: **mẫu bất biến + "sao chép có sửa đổi"** (`with`). Không cần `Clone()`.

**Đừng nhầm với prototype scope:**

| | Prototype **pattern** | Spring `@Scope("prototype")` / .NET `AddTransient` |
|---|---|---|
| Tạo object mới bằng | **Sao chép** một instance mẫu | Gọi **constructor** mới mỗi lần resolve |
| Mục đích | Tái sử dụng cấu hình của mẫu | Quản lý vòng đời: mỗi chỗ inject nhận instance riêng |

Spring đặt tên scope theo pattern nhưng cơ chế là "tạo mới mỗi lần", không phải sao chép. Bên .NET, tương đương là lifetime `AddTransient`.

---

## 🔍 Gặp ở đâu trong JDK/Spring & .NET

| Nền tảng | Ví dụ | Ghi chú |
|---|---|---|
| JDK | `Object.clone()`, `ArrayList.clone()`, `array.clone()` | Shallow copy |
| JDK | Copy constructor của collection: `new ArrayList<>(other)`, `List.copyOf` | Cách sao chép phổ biến nhất |
| Spring | `BeanUtils.copyProperties(src, dst)` | Sao chép property theo tên, shallow, dựa trên reflection |
| Spring | Bean scope `prototype` | Tên giống, cơ chế khác (xem bảng trên) |
| .NET | `record` + `with` | Shallow copy có sửa đổi, do compiler sinh |
| .NET | `object.MemberwiseClone()`, `Array.Clone()`, `ICloneable` | Shallow |
| .NET | `new List<T>(other)`, `ToList()`, `ToArray()` | Sao chép collection |
| .NET | `JsonSerializerOptions(JsonSerializerOptions other)` | Copy constructor tạo cấu hình mới từ cấu hình có sẵn |

---

## ⚖️ Khi nào dùng / Khi nào KHÔNG dùng

**Dùng khi:**
- Người dùng làm việc theo **mẫu** (khuyến mãi, đơn hàng định kỳ, báo giá, email template): "nhân bản rồi sửa".
- Tạo từ đầu tốn kém và object mẫu có thể nạp một lần rồi sao chép.
- Cần "sao chép có sửa đổi" object bất biến: `with` / `withX()` / `toBuilder()`.

**KHÔNG dùng khi:**
- Object đơn giản, tạo mới rẻ: dùng constructor hoặc Builder.
- Object có **danh tính** hoặc gắn với tài nguyên (entity đã lưu với Id, connection, stream): "sao chép" thường không có nghĩa rõ ràng. Hãy viết method nghiệp vụ như `Instantiate()` / `Reorder()` tạo entity mới có Id mới.
- Đồ thị object lớn, có vòng tham chiếu: deep copy phức tạp và dễ sai. Xem lại thiết kế (tách phần bất biến dùng chung được).
- Định dùng `ICloneable` / `Cloneable`: viết method sao chép rõ ràng thay thế.

---

## 🔄 So sánh với pattern dễ nhầm

- **Builder** ([bài 4](04-builder.md)): dựng object từng bước từ đầu. Prototype bắt đầu từ object có sẵn. `toBuilder()` kết hợp cả hai: sao chép mẫu vào builder rồi sửa.
- **Factory Method** ([bài 2](02-factory-method.md)): tạo object qua **lớp con/constructor**; Prototype tạo qua **sao chép instance**. Prototype registry có thể thay cho cả một cây lớp con factory: mỗi "loại" là một mẫu đã cấu hình sẵn.
- **Memento** ([bài 18](18-memento.md)): cũng chụp lại trạng thái, nhưng để **khôi phục** object cũ, không phải để tạo object mới.
- **Flyweight** ([bài 11](11-flyweight.md)): ngược hướng: **chia sẻ** object bất biến thay vì sao chép.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Vì sao sai | Cách đúng |
|---|---|---|
| Tưởng `with` / `clone()` là deep copy | Collection và object con bị dùng chung | Field bất biến, hoặc tự sao chép collection trong method copy |
| Deep copy cả entity tham chiếu (Category, Author) | Tạo ra bản ghi trùng trong DB, sai nghiệp vụ | Quyết định rõ phần nào sở hữu (sao chép), phần nào tham chiếu (dùng chung) |
| Sao chép cả `Id` của entity | Hai entity cùng khóa chính; ORM ghi đè hoặc lỗi | Bản sao luôn có Id mới (hoặc để DB sinh) |
| Deep copy bằng JSON trong vòng lặp nóng | Chậm, nhiều cấp phát; mất field private/kiểu đa hình | Copy constructor viết tay |
| Registry trả về **chính** object mẫu có thể thay đổi | Client sửa nhầm mẫu dùng chung | Mẫu bất biến, hoặc registry trả `Clone()` |
| `BeanUtils.copyProperties` cho object có collection | Shallow copy ngầm, lỗi chia sẻ như ví dụ đầu bài | Chỉ dùng cho DTO phẳng; hoặc dùng mapper (MapStruct) |

**Best practices:**
- Ưu tiên **object bất biến**: sao chép nông là đủ và an toàn, `with` trở thành Prototype miễn phí.
- Khi object thay đổi được: viết **copy constructor / `Copy()`** ngay cạnh định nghĩa field.
- Viết test khẳng định bản sao **độc lập**: sửa bản sao không làm đổi bản gốc.

---

## 💼 Câu hỏi phỏng vấn

**1. Shallow copy và deep copy khác nhau thế nào? Khi nào shallow copy là đủ?**
<details><summary>Đáp án</summary>

Shallow copy chép giá trị từng field; field tham chiếu chỉ được chép địa chỉ, nên bản sao và bản gốc dùng chung object con. Deep copy chép đệ quy cả object con. Shallow copy đủ (và an toàn) khi mọi object con đều bất biến: `string`, `decimal`/`BigDecimal`, record bất biến, collection bất biến.
</details>

**2. Record `with` trong C# là shallow hay deep copy?**
<details><summary>Đáp án</summary>

Shallow. Compiler sinh copy constructor chép từng field, rồi áp các thay đổi trong `with`. Nếu record chứa `List<T>`, bản sao dùng chung list đó. Muốn an toàn thì dùng collection bất biến, hoặc tạo list mới ngay trong `with { Items = [.. old.Items, x] }`.
</details>

**3. Vì sao nên tránh `Cloneable` (Java) và `ICloneable` (.NET)?**
<details><summary>Đáp án</summary>

`Cloneable` không có method; `Object.clone()` là protected, tạo object không qua constructor, ném checked exception, không hợp với field `final`, và mặc định là shallow (Effective Java Item 13). `ICloneable.Clone()` trả `object` và không nói rõ nông hay sâu, nên .NET khuyên không dùng trong API công khai. Thay bằng copy constructor hoặc method `Copy()`/`With...()` có tên rõ ràng.
</details>

**4. Prototype pattern có liên quan gì tới Spring prototype scope?**
<details><summary>Đáp án</summary>

Chỉ trùng tên. Prototype pattern tạo object mới bằng cách sao chép một instance mẫu. Bean scope `prototype` nghĩa là container tạo instance mới (gọi constructor) mỗi lần bean được inject/lấy ra, không sao chép gì cả. Tương đương bên .NET là lifetime transient.
</details>

**5. Khi nhân bản một entity (ví dụ đơn hàng để "đặt lại"), cần chú ý gì?**
<details><summary>Đáp án</summary>

Id mới (không chép khóa chính); trạng thái reset (đơn mới là `New`, không phải `Delivered`); collection sở hữu (dòng đơn hàng) được sao chép thành entity mới; quan hệ tham chiếu (sách, khách hàng) giữ nguyên tham chiếu; giá có thể phải tính lại theo giá hiện tại. Nên viết thành method nghiệp vụ (`order.Reorder()`) thay vì `Clone()` chung chung.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Chạy lại ví dụ lỗi shallow copy ở đầu bài (C# và Java), rồi sửa bằng hai cách: collection bất biến, và copy constructor. Viết test chứng minh bản sao độc lập.
2. Thêm `Dictionary<Guid, int> LimitPerBook` vào record `Promotion` C#. Dùng `with` rồi sửa dictionary của bản sao, quan sát bản gốc.

**Trung bình**
3. Viết method `Order.Reorder()` (C#) / `order.reorder()` (Java): tạo đơn mới từ đơn cũ với Id mới, trạng thái `New`, dòng đơn mới nhưng **giá lấy theo giá hiện tại** của sách (truyền vào một `Func<Guid, decimal>` / `Function<UUID, BigDecimal>` tra giá).
4. Viết `PromotionTemplateRegistry` nạp mẫu từ DB lúc khởi động (`IHostedService` / `ApplicationRunner`), lưu dạng bất biến, và endpoint tạo khuyến mãi từ mẫu.

**Nâng cao**
5. So sánh tốc độ ba cách deep copy một `Order` có 50 dòng: copy constructor viết tay, `JsonSerializer` (C#) / Jackson (Java), và `MemberwiseClone` + sao chép list thủ công. Dùng BenchmarkDotNet hoặc JMH, ghi lại kết quả.

---

## 🔗 Tài liệu tham khảo

- Gamma, Helm, Johnson, Vlissides: *Design Patterns* (1994), chương Prototype
- Joshua Bloch: *Effective Java* (3rd ed.), Item 13 "Override clone judiciously", Item 17 "Minimize mutability"
- [Refactoring.Guru: Prototype](https://refactoring.guru/design-patterns/prototype)
- [Microsoft Learn: Records, nondestructive mutation](https://learn.microsoft.com/dotnet/csharp/language-reference/builtin-types/record#nondestructive-mutation)
- [Microsoft Learn: `ICloneable` (ghi chú cho người triển khai)](https://learn.microsoft.com/dotnet/api/system.icloneable#remarks)
- [Spring Framework: Bean Scopes](https://docs.spring.io/spring-framework/reference/core/beans/factory-scopes.html)
- Liên quan trong repo: [Builder](04-builder.md) · [C# bài 4: record](../07-csharp-core/04-struct-record-enum.md) · [Singleton (lifetime)](01-singleton.md)
