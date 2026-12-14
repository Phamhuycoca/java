# Bài 15: Interpreter 🔵

> Chuyên đề: Design Pattern · [← Bài trước](14-command.md) · [Roadmap](ROADMAP.md) · [Bài sau →](16-iterator.md)

> **Bối cảnh:** Marketing của bookstore liên tục xin thêm điều kiện khuyến mãi: "đơn trên 500k **và** có sách thiếu nhi", "khách hạng Vàng **hoặc** đơn đầu tiên", "không áp dụng cho sách giáo khoa". Mỗi lần là một ticket, một lần sửa code `if`, một lần deploy. Họ muốn **tự gõ điều kiện** trong trang admin: `total > 500000 AND category = 'thieu-nhi'`. Muốn vậy, hệ thống phải hiểu và chạy được một **ngôn ngữ nhỏ**. Interpreter mô tả cách biểu diễn ngữ pháp của ngôn ngữ đó thành cây object và **đánh giá** cây ấy.

## 🎯 Mục tiêu

- Hiểu Interpreter: biểu diễn câu của một ngôn ngữ nhỏ thành **cây cú pháp (AST)**, mỗi nút tự đánh giá.
- Viết một ngôn ngữ điều kiện khuyến mãi tối giản: AST, parser đệ quy xuống, và hàm đánh giá.
- Biết các lựa chọn thực tế thay vì tự viết: expression tree C#, SpEL, thư viện biểu thức, rule engine, hoặc **lưu luật dạng dữ liệu (JSON)**.
- Nhận ra rủi ro bảo mật khi đánh giá biểu thức do người dùng nhập.

## 🧰 Chuẩn bị

- Đệ quy, record, pattern matching: [C# bài 11](../07-csharp-core/11-nullable-pattern-matching.md).
- Đã học [Composite](08-composite.md): AST của Interpreter chính là một cây Composite.

---

## 📚 Lý thuyết

### Vấn đề & ý tưởng

GoF: *"Với một ngôn ngữ, định nghĩa biểu diễn cho ngữ pháp của nó cùng một bộ thông dịch dùng biểu diễn đó để diễn giải các câu trong ngôn ngữ."*

Ba bước:

```
 Chuỗi:   total > 500000 AND category = 'thieu-nhi'
            │
            ▼  1. Parse (phân tích cú pháp)
 AST:            And
               ╱     ╲
        Compare(>)   Compare(=)
         ╱    ╲        ╱      ╲
     Var     Num    Var       Str
    total  500000  category  'thieu-nhi'
            │
            ▼  2. Interpret (đánh giá) với một Context
 Context: { total = 620000, category = "thieu-nhi" }
            │
            ▼
 Kết quả: true
```

GoF chỉ mô tả **bước 2** (cây tự đánh giá). Bước 1 (parse chuỗi thành cây) là việc riêng, nhưng trong thực tế không tách rời được nên bài này làm cả hai.

Ngữ pháp của ngôn ngữ nhỏ này (dạng BNF):

```
expr       := orExpr
orExpr     := andExpr ( "OR" andExpr )*
andExpr    := unary ( "AND" unary )*
unary      := "NOT" unary | primary
primary    := "(" expr ")" | comparison
comparison := IDENT OP value
OP         := ">" | ">=" | "<" | "<=" | "=" | "!="
value      := NUMBER | STRING
```

### Cấu trúc

```mermaid
classDiagram
    class IRule {
        <<interface>>
        +Evaluate(ctx) bool
    }
    class And { +Left +Right }
    class Or { +Left +Right }
    class Not { +Inner }
    class Compare { +Field +Op +Value }
    IRule <|.. And
    IRule <|.. Or
    IRule <|.. Not
    IRule <|.. Compare
    And o--> IRule
    Or o--> IRule
    Not o--> IRule
```

| Thành phần | Vai trò | Trong ví dụ |
|---|---|---|
| Abstract Expression | Interface có `Evaluate(context)` | `IRule` |
| Terminal Expression | Nút lá, ứng với ký hiệu cuối của ngữ pháp | `Compare` (field op value) |
| Nonterminal Expression | Nút chứa nút con, ứng với một luật ngữ pháp | `And`, `Or`, `Not` |
| Context | Dữ liệu dùng khi đánh giá | Thông tin đơn hàng |

### Ví dụ tối giản

**C#: AST + đánh giá**

```csharp
public sealed record OrderFacts(IReadOnlyDictionary<string, object> Values)
{
    public object? Get(string field) => Values.GetValueOrDefault(field);
}

public interface IRule { bool Evaluate(OrderFacts facts); }

public sealed record And(IRule Left, IRule Right) : IRule
{
    public bool Evaluate(OrderFacts f) => Left.Evaluate(f) && Right.Evaluate(f);
}

public sealed record Or(IRule Left, IRule Right) : IRule
{
    public bool Evaluate(OrderFacts f) => Left.Evaluate(f) || Right.Evaluate(f);
}

public sealed record Not(IRule Inner) : IRule
{
    public bool Evaluate(OrderFacts f) => !Inner.Evaluate(f);
}

public sealed record Compare(string Field, string Op, object Value) : IRule
{
    public bool Evaluate(OrderFacts f)
    {
        var actual = f.Get(Field);
        return (actual, Value) switch
        {
            (decimal a, decimal b) => Op switch
            {
                ">" => a > b, ">=" => a >= b, "<" => a < b, "<=" => a <= b, "=" => a == b, "!=" => a != b,
                _ => throw new InvalidOperationException($"Toán tử {Op} không hợp lệ cho số")
            },
            (string a, string b) => Op switch
            {
                "=" => string.Equals(a, b, StringComparison.OrdinalIgnoreCase),
                "!=" => !string.Equals(a, b, StringComparison.OrdinalIgnoreCase),
                _ => throw new InvalidOperationException($"Toán tử {Op} không hợp lệ cho chuỗi")
            },
            (null, _) => false,                                   // field không có → điều kiện sai
            _ => throw new InvalidOperationException($"Không so sánh được {Field} với {Value}")
        };
    }
}
```

**C#: parser đệ quy xuống (recursive descent)**

```csharp
public static class RuleParser
{
    private static readonly Regex TokenRegex = new(
        @"\s*(?:(?<num>\d+(\.\d+)?)|'(?<str>[^']*)'|(?<op>>=|<=|!=|[><=()])|(?<id>[A-Za-z_][A-Za-z0-9_]*))",
        RegexOptions.Compiled);

    public static IRule Parse(string text)
    {
        var tokens = Tokenize(text);
        var pos = 0;
        var rule = ParseOr();
        if (pos != tokens.Count) throw new FormatException($"Thừa ký tự từ '{tokens[pos].Text}'");
        return rule;

        IRule ParseOr()
        {
            var left = ParseAnd();
            while (Accept("OR")) left = new Or(left, ParseAnd());
            return left;
        }

        IRule ParseAnd()
        {
            var left = ParseUnary();
            while (Accept("AND")) left = new And(left, ParseUnary());
            return left;
        }

        IRule ParseUnary() => Accept("NOT") ? new Not(ParseUnary()) : ParsePrimary();

        IRule ParsePrimary()
        {
            if (Accept("("))
            {
                var inner = ParseOr();
                Expect(")");
                return inner;
            }
            var field = Next("id").Text;
            var op = Next("op").Text;
            var value = Next(null);
            return new Compare(field, op, value.Kind == "num"
                ? decimal.Parse(value.Text, CultureInfo.InvariantCulture)
                : value.Text);
        }

        bool Accept(string text)
        {
            if (pos < tokens.Count && string.Equals(tokens[pos].Text, text, StringComparison.OrdinalIgnoreCase))
            { pos++; return true; }
            return false;
        }

        void Expect(string text) { if (!Accept(text)) throw new FormatException($"Thiếu '{text}'"); }

        Token Next(string? kind)
        {
            if (pos >= tokens.Count) throw new FormatException("Biểu thức kết thúc đột ngột");
            var t = tokens[pos++];
            if (kind is not null && t.Kind != kind) throw new FormatException($"Cần {kind}, gặp '{t.Text}'");
            return t;
        }
    }

    private sealed record Token(string Kind, string Text);

    private static List<Token> Tokenize(string text)
    {
        var result = new List<Token>();
        var index = 0;
        while (index < text.Length)
        {
            if (char.IsWhiteSpace(text[index])) { index++; continue; }
            var m = TokenRegex.Match(text, index);
            if (!m.Success || m.Index != index) throw new FormatException($"Ký tự lạ tại vị trí {index}");
            var kind = new[] { "num", "str", "op", "id" }.First(g => m.Groups[g].Success);
            result.Add(new Token(kind, m.Groups[kind].Value));
            index += m.Length;
        }
        return result;
    }
}

// Dùng
var rule = RuleParser.Parse("total > 500000 AND (category = 'thieu-nhi' OR tier = 'gold')");
var facts = new OrderFacts(new Dictionary<string, object>
{
    ["total"] = 620_000m, ["category"] = "van-hoc", ["tier"] = "gold"
});
Console.WriteLine(rule.Evaluate(facts));   // True
```

**Java: AST bằng `sealed` + `switch`**

```java
public sealed interface Rule permits And, Or, Not, Compare {}
public record And(Rule left, Rule right) implements Rule {}
public record Or(Rule left, Rule right) implements Rule {}
public record Not(Rule inner) implements Rule {}
public record Compare(String field, String op, Object value) implements Rule {}

public final class RuleEvaluator {
    public static boolean evaluate(Rule rule, Map<String, Object> facts) {
        return switch (rule) {
            case And(var l, var r) -> evaluate(l, facts) && evaluate(r, facts);   // record pattern (Java 21)
            case Or(var l, var r)  -> evaluate(l, facts) || evaluate(r, facts);
            case Not(var inner)    -> !evaluate(inner, facts);
            case Compare c         -> compare(facts.get(c.field()), c.op(), c.value());
        };
    }

    private static boolean compare(Object actual, String op, Object expected) {
        if (actual == null) return false;
        if (actual instanceof BigDecimal a && expected instanceof BigDecimal b) {
            int cmp = a.compareTo(b);
            return switch (op) {
                case ">" -> cmp > 0;  case ">=" -> cmp >= 0;
                case "<" -> cmp < 0;  case "<=" -> cmp <= 0;
                case "=" -> cmp == 0; case "!=" -> cmp != 0;
                default -> throw new IllegalArgumentException("Toán tử " + op);
            };
        }
        if (actual instanceof String a && expected instanceof String b) {
            return switch (op) {
                case "="  -> a.equalsIgnoreCase(b);
                case "!=" -> !a.equalsIgnoreCase(b);
                default -> throw new IllegalArgumentException("Toán tử " + op + " không dùng cho chuỗi");
            };
        }
        throw new IllegalArgumentException("Không so sánh được " + actual + " với " + expected);
    }
}
// Parser Java viết theo đúng cấu trúc của RuleParser bên C#: parseOr → parseAnd → parseUnary → parsePrimary
```

> 💡 Bản C# dùng kiểu GoF cổ điển (mỗi nút có `Evaluate`); bản Java đặt logic đánh giá **ngoài** cây bằng `switch` trên `sealed interface`. Cách thứ hai cho phép thêm thao tác mới trên cây (in ra chuỗi, kiểm tra field hợp lệ, dịch sang SQL) mà không sửa các record nút. Đó chính là ý tưởng của [Visitor](23-visitor.md).

### Các biến thể

**1. Biên dịch thay vì thông dịch.** Duyệt AST mỗi lần đánh giá thì chậm hơn chạy code thật. C# có **expression tree**: dịch AST thành `Expression<Func<T, bool>>` rồi `Compile()` thành delegate, chạy nhanh như code viết tay:

```csharp
public sealed record OrderView(decimal Total, string Category, string Tier);

public static Expression<Func<OrderView, bool>> ToExpression(IRule rule)
{
    var p = Expression.Parameter(typeof(OrderView), "o");
    return Expression.Lambda<Func<OrderView, bool>>(Build(rule), p);

    Expression Build(IRule r) => r switch
    {
        And a => Expression.AndAlso(Build(a.Left), Build(a.Right)),
        Or o  => Expression.OrElse(Build(o.Left), Build(o.Right)),
        Not n => Expression.Not(Build(n.Inner)),
        Compare c => BuildCompare(Expression.PropertyOrField(p, ToPascal(c.Field)), c.Op, Expression.Constant(c.Value)),
        _ => throw new NotSupportedException()
    };
}

var predicate = ToExpression(rule).Compile();          // Func<OrderView, bool>
bool ok = predicate(new OrderView(620_000, "van-hoc", "gold"));
```

`Expression<Func<T, bool>>` còn truyền được vào `IQueryable.Where(...)`, và EF Core **dịch nó thành SQL**: luật admin nhập có thể chạy ngay trong database. (`BuildCompare` và `ToPascal` là hàm phụ, để làm bài tập.)

**2. Lưu luật dạng dữ liệu, không phải chuỗi.** Thay vì cho admin gõ text rồi parse, giao diện admin dùng **form dựng luật** (chọn field, chọn toán tử, nhập giá trị, nhóm AND/OR) và lưu thẳng **AST dưới dạng JSON**:

```json
{ "and": [
    { "field": "total", "op": ">", "value": 500000 },
    { "or": [
        { "field": "category", "op": "=", "value": "thieu-nhi" },
        { "field": "tier", "op": "=", "value": "gold" } ] } ] }
```

Không cần parser, không có lỗi cú pháp, dễ validate, dễ hiển thị lại trên UI. Đây thường là lựa chọn tốt nhất cho backend: **Interpreter vẫn còn** (cây + đánh giá), chỉ bỏ phần parse chuỗi.

---

## 🛒 Áp dụng vào dự án

### Code "trước": mùi code

```csharp
public bool IsEligible(Promotion promo, Order order) => promo.Code switch
{
    "SUMMER"   => order.Total > 500_000 && order.Lines.Any(l => l.Category == "thieu-nhi"),
    "GOLD10"   => order.Customer.Tier == "gold" || order.IsFirstOrder,
    "NO_SGK"   => order.Lines.All(l => l.Category != "sach-giao-khoa"),
    // marketing xin thêm điều kiện → ticket → sửa code → deploy
    _ => false
};
```

Mùi code: **luật nghiệp vụ hay thay đổi bị cứng trong code**, người hiểu luật (marketing) không tự sửa được, mỗi thay đổi tốn một vòng phát triển.

### Refactor bằng pattern

Luật lưu trong DB (chuỗi hoặc JSON), được parse một lần rồi cache cây đã parse; đánh giá với "facts" lấy từ đơn hàng.

**C#**

```csharp
public sealed class PromotionRuleService(IMemoryCache cache)
{
    public bool IsEligible(Promotion promo, Order order)
    {
        // Cache cây theo id + version của luật: parse một lần, đánh giá nhiều lần.
        // Dùng IMemoryCache (giữ nguyên object) thay vì HybridCache/Redis: cây IRule là object đa hình, không cần serialize.
        var rule = cache.GetOrCreate($"promo-rule:{promo.Id}:{promo.RuleVersion}",
            _ => RuleParser.Parse(promo.Condition))!;

        return rule.Evaluate(Facts(order));
    }

    private static OrderFacts Facts(Order o) => new(new Dictionary<string, object>
    {
        ["total"] = o.Total,
        ["category"] = o.Lines.Select(l => l.Category).FirstOrDefault() ?? "",
        ["tier"] = o.Customer.Tier,
        ["item_count"] = (decimal)o.Lines.Sum(l => l.Quantity),
    });
}

// Endpoint admin: validate luật NGAY khi lưu, không đợi tới lúc khách đặt hàng
app.MapPost("/admin/promotions/{id:int}/rule", async (int id, RuleRequest req, BookstoreDb db) =>
{
    try { RuleParser.Parse(req.Condition); }
    catch (FormatException ex) { return Results.ValidationProblem(new Dictionary<string, string[]> { ["condition"] = [ex.Message] }); }
    // kiểm tra thêm: mọi field trong luật phải thuộc danh sách cho phép
    // lưu promo.Condition, tăng promo.RuleVersion ...
    return Results.NoContent();
});
```

**Java**

```java
@Service
public class PromotionRuleService {
    private final Cache<String, Rule> parsed = Caffeine.newBuilder().maximumSize(1_000).build();

    public boolean isEligible(Promotion promo, Order order) {
        var rule = parsed.get(promo.getId() + ":" + promo.getRuleVersion(), k -> RuleParser.parse(promo.getCondition()));
        return RuleEvaluator.evaluate(rule, facts(order));
    }

    private static Map<String, Object> facts(Order o) {
        return Map.of(
                "total", o.total(),
                "tier", o.customer().tier(),
                "item_count", BigDecimal.valueOf(o.itemCount()));
    }
}
```

Bây giờ marketing tự nhập luật; dev chỉ cần thêm **field mới** vào facts khi có nhu cầu.

### Phiên bản Spring Boot & ASP.NET Core: dùng thư viện có sẵn

Tự viết parser hợp lý cho ngôn ngữ **rất nhỏ** và để học. Khi cần nhiều hơn (hàm, phép toán số học, ngày tháng), dùng thư viện:

| Nền tảng | Lựa chọn | Ghi chú |
|---|---|---|
| Spring | **SpEL** (Spring Expression Language) | Có sẵn; dùng `SimpleEvaluationContext` cho biểu thức từ người dùng |
| Java | JEXL, MVEL; rule engine Drools | Drools cho bộ luật lớn, phức tạp |
| .NET | **NCalc**, DynamicExpresso, System.Linq.Dynamic.Core | Biểu thức dạng chuỗi → đánh giá / expression tree |
| .NET | Microsoft RulesEngine | Luật dạng JSON, đánh giá bằng expression |
| Cả hai | CEL (Common Expression Language) | Ngôn ngữ biểu thức an toàn, không có vòng lặp, có cài đặt cho nhiều ngôn ngữ |

**SpEL an toàn:**

```java
ExpressionParser parser = new SpelExpressionParser();
Expression exp = parser.parseExpression("total > 500000 and tier == 'gold'");

// SimpleEvaluationContext: chỉ đọc property, KHÔNG gọi được constructor, static method, bean
EvaluationContext ctx = SimpleEvaluationContext.forReadOnlyDataBinding().build();
Boolean ok = exp.getValue(ctx, new OrderFacts(new BigDecimal("620000"), "gold"), Boolean.class);
```

> ⚠️ **Đừng bao giờ** đánh giá biểu thức người dùng nhập bằng `StandardEvaluationContext` của SpEL: biểu thức như `T(java.lang.Runtime).getRuntime().exec('...')` sẽ **chạy lệnh trên server** (lỗ hổng SpEL injection, đã gây nhiều CVE). Tương tự với mọi công cụ "eval" trong .NET (Roslyn scripting, `CSharpScript.EvaluateAsync`) và JavaScript engine: không dùng cho dữ liệu không tin cậy. Ngôn ngữ tự viết có lợi thế: **chỉ làm được những gì bạn cài**.

> ☕ **So với Java:** C# có expression tree trong ngôn ngữ: compiler biến lambda thành cây `Expression` có thể duyệt, sửa, và dịch sang SQL (đây là nền tảng của LINQ to Entities). Java không có tính năng tương đương; các thư viện query của Java (JPA Criteria, jOOQ, QueryDSL) xây cây truy vấn bằng API builder thay vì từ lambda.

---

## 🔍 Gặp ở đâu trong JDK/Spring & .NET

| Nền tảng | Ví dụ |
|---|---|
| JDK | `java.util.regex.Pattern` (biên dịch regex thành cây/automat rồi đối chiếu) |
| JDK | `java.text.MessageFormat`, `SimpleDateFormat` pattern |
| Spring | SpEL (`@Value("#{...}")`, `@PreAuthorize("hasRole('ADMIN')")`, `@Cacheable(key = "#id")`) |
| Spring | Cron expression của `@Scheduled` |
| .NET | `Regex`, `System.Linq.Expressions` |
| .NET | Route template (`/books/{id:int}`), format string (`{0:N0}`) |
| Cả hai | SQL, JSONPath, XPath: ngôn ngữ được parse thành cây rồi thực thi |

`@PreAuthorize("hasRole('ADMIN') and #userId == authentication.name")` là Interpreter mà dev Spring dùng hằng ngày: Spring parse chuỗi SpEL thành cây và đánh giá với context bảo mật.

---

## ⚖️ Khi nào dùng / Khi nào KHÔNG dùng

**Dùng khi:**
- Có **ngôn ngữ nhỏ, ngữ pháp đơn giản** mà người không phải dev cần dùng: điều kiện khuyến mãi, quy tắc phân quyền, bộ lọc tìm kiếm nâng cao, công thức tính phí.
- Luật **thay đổi thường xuyên** hơn chu kỳ deploy.
- Cần kiểm soát chặt những gì biểu thức được làm (bảo mật).

**KHÔNG dùng khi:**
- Ngữ pháp **phức tạp** (nhiều độ ưu tiên toán tử, hàm, biến, vòng lặp): dùng thư viện hoặc parser generator (ANTLR), đừng tự viết.
- Luật **hiếm khi đổi**: viết bằng code, có kiểu, có test, có review.
- Người dùng chỉ cần chọn vài tùy chọn: form với dropdown/checkbox lưu dạng dữ liệu đơn giản hơn nhiều so với một ngôn ngữ.
- Cần hiệu năng cao trên lượng dữ liệu lớn: biên dịch (expression tree) hoặc đẩy điều kiện xuống SQL thay vì thông dịch từng dòng trong bộ nhớ.

---

## 🔄 So sánh với pattern dễ nhầm

- **Composite** ([bài 8](08-composite.md)): AST **là** một cây Composite (`And`/`Or` là nhóm, `Compare` là lá). Interpreter = Composite + ý nghĩa "đánh giá một câu của ngôn ngữ".
- **Visitor** ([bài 23](23-visitor.md)): khi cần nhiều thao tác trên AST (đánh giá, in ra, dịch sang SQL, kiểm tra), tách các thao tác thành visitor thay vì thêm method vào mọi nút.
- **Strategy** ([bài 21](21-strategy.md)): luật đã biên dịch (`Func<Order, bool>`) dùng như một strategy kiểm tra điều kiện.
- **Specification pattern** (DDD): luật nghiệp vụ dạng object kết hợp được bằng `And`/`Or`/`Not`. Về bản chất là Interpreter không có phần parse chuỗi.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Vì sao sai | Cách đúng |
|---|---|---|
| Đánh giá biểu thức người dùng bằng SpEL `StandardEvaluationContext` / script engine | Thực thi code tùy ý trên server | Ngôn ngữ tự viết có giới hạn, `SimpleEvaluationContext`, hoặc CEL |
| Parse lại chuỗi mỗi lần đánh giá | Tốn CPU | Parse một lần, cache cây theo version |
| Chỉ phát hiện lỗi cú pháp khi khách đặt hàng | Khách gặp lỗi, khuyến mãi không áp dụng | Validate lúc admin lưu luật |
| Cho phép mọi field trong facts | Luật tham chiếu field không tồn tại hoặc dữ liệu nhạy cảm | Danh sách field cho phép, kiểm tra khi lưu |
| Dùng `double` cho tiền trong biểu thức | Sai số làm tròn | `decimal` / `BigDecimal` |
| Đệ quy không giới hạn với biểu thức cực sâu | Tràn stack (tấn công từ chối dịch vụ) | Giới hạn độ dài và độ sâu biểu thức |
| Phân tích số theo culture hiện tại | `500.000` ở vi-VN bị hiểu khác | `CultureInfo.InvariantCulture` / `BigDecimal(String)` |

---

## 💼 Câu hỏi phỏng vấn

**1. Interpreter pattern là gì? Các thành phần chính?**
<details><summary>Đáp án</summary>

Biểu diễn ngữ pháp của một ngôn ngữ nhỏ thành cây object (AST), mỗi nút biết tự đánh giá trong một context. Thành phần: Abstract Expression (interface `Evaluate`), Terminal Expression (nút lá), Nonterminal Expression (nút ứng với luật ngữ pháp, chứa nút con), Context (dữ liệu khi đánh giá). Phần parse chuỗi thành cây nằm ngoài pattern nhưng luôn đi kèm.
</details>

**2. Khi nào nên tự viết interpreter, khi nào dùng thư viện?**
<details><summary>Đáp án</summary>

Tự viết khi ngôn ngữ rất nhỏ (vài toán tử so sánh, AND/OR/NOT), cần kiểm soát chặt khả năng của biểu thức, hoặc lưu luật dạng JSON (không cần parser). Dùng thư viện (SpEL với context an toàn, NCalc, CEL, ANTLR, rule engine) khi ngữ pháp phức tạp hơn: hàm, số học, độ ưu tiên toán tử, nhiều kiểu dữ liệu.
</details>

**3. Rủi ro bảo mật khi đánh giá biểu thức người dùng nhập?**
<details><summary>Đáp án</summary>

Biểu thức có thể truy cập class/method tùy ý và thực thi code trên server (SpEL injection với `StandardEvaluationContext`, script engine). Phòng tránh: dùng ngôn ngữ có giới hạn (tự viết, CEL), `SimpleEvaluationContext` cho SpEL, danh sách field cho phép, giới hạn độ dài/độ sâu, không bao giờ dùng `eval` cho dữ liệu không tin cậy.
</details>

**4. Interpreter liên quan gì tới Composite và Visitor?**
<details><summary>Đáp án</summary>

AST là một cây Composite: nút nhóm (`And`, `Or`) chứa nút con, nút lá (`Compare`) làm việc thật. Khi cần nhiều thao tác trên cùng AST (đánh giá, in ra, dịch sang SQL, tối ưu), Visitor (hoặc `switch` pattern matching trên `sealed` hierarchy) giúp thêm thao tác mà không sửa các class nút.
</details>

**5. Expression tree trong C# giúp gì cho bài toán này?**
<details><summary>Đáp án</summary>

Dịch AST thành `Expression<Func<T, bool>>`, sau đó `Compile()` thành delegate chạy nhanh như code viết tay, hoặc truyền vào `IQueryable.Where` để EF Core dịch thành SQL và lọc ngay trong database.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Chạy `RuleParser` với 5 biểu thức đúng và 5 biểu thức sai cú pháp; kiểm tra thông báo lỗi dễ hiểu.
2. Thêm toán tử `IN` (`category IN ('thieu-nhi', 'van-hoc')`) vào ngữ pháp, AST và parser.

**Trung bình**
3. Viết `ToSql(IRule)` sinh mệnh đề `WHERE` có **tham số** (không nối chuỗi giá trị, tránh SQL injection), và chỉ cho phép field nằm trong danh sách trắng.
4. Viết parser Java tương đương `RuleParser` và dùng chung một bộ test case (định nghĩa test case dạng bảng: biểu thức, facts, kết quả mong đợi).

**Nâng cao**
5. Hoàn thiện `ToExpression` (C#) với `BuildCompare`, dùng nó lọc `IQueryable<Order>` trong EF Core, bật log SQL để thấy điều kiện được dịch xuống database.
6. Thay parser chuỗi bằng định dạng JSON ở phần "Các biến thể", viết `System.Text.Json` / Jackson converter cho AST đa hình, và giới hạn độ sâu tối đa 5.

---

## 🔗 Tài liệu tham khảo

- Gamma, Helm, Johnson, Vlissides: *Design Patterns* (1994), chương Interpreter
- [SourceMaking: Interpreter](https://sourcemaking.com/design_patterns/interpreter)
- [Microsoft Learn: Expression Trees](https://learn.microsoft.com/dotnet/csharp/advanced-topics/expression-trees/)
- [Spring Framework: SpEL, SimpleEvaluationContext](https://docs.spring.io/spring-framework/reference/core/expressions/evaluation.html)
- [CEL (Common Expression Language)](https://cel.dev/)
- Robert Nystrom: *Crafting Interpreters* (miễn phí trực tuyến), phần parser đệ quy xuống
- Liên quan trong repo: [Composite](08-composite.md) · [Visitor](23-visitor.md) · [C# bài 10: LINQ](../07-csharp-core/10-linq.md)
