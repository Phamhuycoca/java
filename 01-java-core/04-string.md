# Bài 4: String ⭐

> Giai đoạn 1: Java Core · [← Bài trước](03-array.md) · [Roadmap](ROADMAP.md) · [Bài sau →](05-java-time.md)

## 🎯 Mục tiêu

- Hiểu **String Pool** và sự khác nhau giữa `"literal"` và `new String(...)`.
- Giải thích được **vì sao String immutable** và hệ quả của nó.
- Chọn đúng giữa **String, StringBuilder, StringBuffer**.
- Dùng thành thạo các method phổ biến: `substring`, `split`, `equals`, `compareTo`, `format`... và tránh các bẫy của chúng.
- Viết chuỗi nhiều dòng gọn gàng bằng **Text Blocks** (Java 15+).

---

## 📚 Lý thuyết

### Tổng quan: String là gì?

`String` là class `final` trong `java.lang`, đại diện cho một **chuỗi ký tự Unicode bất biến**. Từ Java 9, bên trong String lưu bằng `byte[]` kèm cờ `coder` (**Compact Strings**): chuỗi chỉ gồm ký tự Latin-1 dùng 1 byte/ký tự, còn lại dùng UTF-16 (2 byte/ký tự) → tiết kiệm bộ nhớ đáng kể.

```java
String s = "Xin chào";   // ký tự 'à' không thuộc Latin-1 → coder = UTF16
```

String implement `CharSequence`, `Comparable<String>`, `Serializable`.

---

### String Pool

**Là gì:** Một vùng đặc biệt (từ Java 7 nằm trong **Heap**) lưu các **string literal** duy nhất. Khi bạn viết `"hello"` trong code, JVM kiểm tra pool: nếu đã có → dùng lại tham chiếu đó; nếu chưa → tạo mới và đưa vào pool.

**Tại sao:** Chương trình chứa rất nhiều chuỗi lặp lại (tên field, key config, thông báo). Dùng chung một object giúp tiết kiệm bộ nhớ. Việc chia sẻ này **chỉ an toàn vì String immutable**.

```
String a = "java";
String b = "java";
String c = new String("java");
String d = c.intern();

        Heap
 ┌─────────────────────────────────────────┐
 │  String Pool                            │
 │   ┌────────┐                            │
 │   │ "java" │◄──── a, b, d               │
 │   └────────┘                            │
 │                                         │
 │   ┌────────┐                            │
 │   │ "java" │◄──── c  (object mới, ngoài │
 │   └────────┘           pool)            │
 └─────────────────────────────────────────┘
```

```java
public class StringPoolDemo {
    public static void main(String[] args) {
        String a = "java";
        String b = "java";
        String c = new String("java");
        String d = c.intern();          // lấy tham chiếu tương ứng trong pool

        System.out.println(a == b);       // true  — cùng object trong pool
        System.out.println(a == c);       // false — c là object mới
        System.out.println(a == d);       // true
        System.out.println(a.equals(c));  // true  — cùng nội dung

        // Hằng số biên dịch (compile-time constant) được nối sẵn lúc compile
        String e = "ja" + "va";
        System.out.println(a == e);       // true

        // Nối với biến -> tạo lúc runtime -> object mới
        String part = "ja";
        String f = part + "va";
        System.out.println(a == f);       // false

        final String constPart = "ja";    // final + literal = compile-time constant
        String g = constPart + "va";
        System.out.println(a == g);       // true
    }
}
```

**Khi nào dùng `intern()`:** rất hiếm — khi có số lượng lớn chuỗi trùng lặp tạo lúc runtime (ví dụ đọc từ file) và cần giảm bộ nhớ. Thực tế thường dùng `-XX:+UseStringDeduplication` (G1) thay thế.

> 📌 **Quy tắc vàng:** luôn so sánh nội dung chuỗi bằng `equals()`, **không** bằng `==`. Việc `==` "đôi khi đúng" là do pool, không phải điều bạn nên dựa vào.

---

### Immutability (Tính bất biến)

**Là gì:** Một khi String được tạo, nội dung của nó **không bao giờ thay đổi**. Mọi method "sửa đổi" (`toUpperCase`, `replace`, `concat`, `trim`...) đều **trả về String mới**.

```java
public class ImmutableDemo {
    public static void main(String[] args) {
        String s = "hello";
        s.toUpperCase();                 // kết quả bị bỏ đi!
        System.out.println(s);           // hello

        s = s.toUpperCase();             // gán lại biến cho object mới
        System.out.println(s);           // HELLO
    }
}
```

```
s = "hello";           s ──► "hello"
s = s.toUpperCase();   s ──► "HELLO"      "hello" vẫn còn đó (chờ GC nếu không ai dùng)
```

**Tại sao String được thiết kế immutable?**

| Lý do | Giải thích |
|---|---|
| **String Pool** | Nhiều biến chia sẻ một object; nếu sửa được thì sửa một chỗ hỏng mọi chỗ |
| **Bảo mật** | Tên file, URL, username, tên class truyền cho ClassLoader không thể bị đổi sau khi đã kiểm tra |
| **Thread-safe** | Chia sẻ giữa các thread mà không cần đồng bộ |
| **Cache hashCode** | Hash được tính một lần rồi lưu lại → làm key `HashMap` rất hiệu quả |
| **Key an toàn** | Key trong `HashMap`/`HashSet` không bị đổi nội dung sau khi đưa vào |

**Cái giá:** mỗi lần "sửa" tạo object mới → nối chuỗi nhiều lần trong vòng lặp rất tốn kém (xem phần tiếp).

> 💡 Vì String immutable, password thường được lưu trong `char[]` (ví dụ `Console.readPassword()`) để có thể xóa ngay sau khi dùng, thay vì nằm trong bộ nhớ đến khi GC.

---

### String vs StringBuilder vs StringBuffer

**StringBuilder** và **StringBuffer** là chuỗi **có thể thay đổi** (mutable), bên trong là một mảng ký tự tự mở rộng. Các thao tác `append`, `insert`, `delete`, `reverse` sửa trực tiếp object thay vì tạo mới.

```java
public class BuilderDemo {
    public static void main(String[] args) {
        // ❌ Nối String trong vòng lặp: O(n^2), tạo ~n object tạm
        String bad = "";
        for (int i = 0; i < 5; i++) {
            bad += i;
        }

        // ✅ StringBuilder: O(n)
        StringBuilder sb = new StringBuilder();
        for (int i = 0; i < 5; i++) {
            sb.append(i).append(',');
        }
        sb.setLength(sb.length() - 1);           // bỏ dấu ',' cuối
        System.out.println(bad + " | " + sb);    // 01234 | 0,1,2,3,4

        // Các thao tác khác (method chaining)
        StringBuilder s2 = new StringBuilder("Hello World");
        s2.insert(5, ",")                       // Hello, World
          .replace(7, 12, "Java")               // Hello, Java
          .append('!')                          // Hello, Java!
          .reverse();                           // !avaJ ,olleH
        System.out.println(s2);
        System.out.println(s2.reverse().indexOf("Java")); // 7

        s2.deleteCharAt(s2.length() - 1);       // bỏ '!'
        String result = s2.toString();          // chuyển về String bất biến
        System.out.println(result);             // Hello, Java

        // Cách nối gọn hơn khi có delimiter
        System.out.println(String.join(" - ", "a", "b", "c"));  // a - b - c
    }
}
```

| Tiêu chí | **String** | **StringBuilder** | **StringBuffer** |
|---|---|---|---|
| Mutable | ❌ Immutable | ✅ | ✅ |
| Thread-safe | ✅ (do immutable) | ❌ | ✅ (method `synchronized`) |
| Hiệu năng khi sửa nhiều | Chậm (tạo object mới) | **Nhanh nhất** | Chậm hơn Builder (chi phí lock) |
| Có từ | Java 1.0 | Java 5 | Java 1.0 |
| `equals()` so nội dung | ✅ | ❌ (kế thừa `Object`) — dùng `compareTo` (Java 11+) | ❌ |
| Dùng trong String Pool | ✅ | ❌ | ❌ |

**Khi nào dùng:**
- **String:** giá trị không đổi, key của Map, tham số, hầu hết mọi trường hợp.
- **StringBuilder:** xây chuỗi trong vòng lặp hoặc nhiều bước, trong phạm vi một thread (99% trường hợp cần chuỗi mutable).
- **StringBuffer:** gần như không dùng trong code mới; chỉ khi thực sự chia sẻ builder giữa nhiều thread (hiếm, và thường có thiết kế tốt hơn).

> 📌 Với biểu thức nối đơn giản trên một dòng như `"Hi " + name + "!"`, compiler đã tối ưu (từ Java 9 dùng `invokedynamic` + `StringConcatFactory`). Chỉ cần StringBuilder thủ công khi **nối trong vòng lặp**.

---

### Common methods

```java
import java.util.Arrays;
import java.util.Locale;

public class StringMethods {
    public static void main(String[] args) {
        String s = "  Hello, Java World  ";

        // --- Độ dài, truy cập ---
        System.out.println(s.length());              // 21
        System.out.println(s.charAt(2));             // H
        System.out.println(s.isEmpty());             // false
        System.out.println("   ".isBlank());         // true (Java 11+)

        // --- Cắt khoảng trắng ---
        String t = s.strip();                        // "Hello, Java World" (Unicode-aware, Java 11+)
        System.out.println("[" + s.trim() + "]");    // trim chỉ cắt ký tự <= ' '

        // --- substring(begin, end): end KHÔNG bao gồm ---
        System.out.println(t.substring(7));          // Java World
        System.out.println(t.substring(7, 11));      // Java
        //   H e l l o ,   J a v a   W o r l d
        //   0 1 2 3 4 5 6 7 8 9 10 ...

        // --- Tìm kiếm ---
        System.out.println(t.indexOf("o"));          // 4
        System.out.println(t.lastIndexOf("o"));      // 13
        System.out.println(t.indexOf("xyz"));        // -1
        System.out.println(t.contains("Java"));      // true
        System.out.println(t.startsWith("Hello"));   // true
        System.out.println(t.endsWith("World"));     // true

        // --- Biến đổi (luôn trả về String mới) ---
        System.out.println(t.toUpperCase(Locale.ROOT));      // HELLO, JAVA WORLD
        System.out.println(t.replace('o', '0'));             // Hell0, Java W0rld
        System.out.println(t.replace("Java", "Kotlin"));     // literal replace
        System.out.println("a1b22c333".replaceAll("\\d+", "#")); // a#b#c# (regex)
        System.out.println("ab".repeat(3));                  // ababab (Java 11+)

        // --- split(regex) ---
        String csv = "an,binh,,chi,,";
        System.out.println(Arrays.toString(csv.split(",")));     // [an, binh, , chi] — bỏ chuỗi rỗng cuối
        System.out.println(Arrays.toString(csv.split(",", -1))); // [an, binh, , chi, , ] — giữ lại
        System.out.println(Arrays.toString("a.b.c".split("\\.")));// [a, b, c] — '.' là regex, phải escape
        System.out.println(Arrays.toString("a  b   c".split("\\s+"))); // [a, b, c]

        // --- equals / equalsIgnoreCase ---
        String x = "java", y = "JAVA";
        System.out.println(x.equals(y));             // false
        System.out.println(x.equalsIgnoreCase(y));   // true
        String maybeNull = null;
        System.out.println("java".equals(maybeNull)); // false — an toàn, không NPE
        System.out.println(java.util.Objects.equals(maybeNull, null)); // true

        // --- compareTo: so sánh từ điển theo giá trị UTF-16 ---
        System.out.println("apple".compareTo("banana"));  // âm  ('a' - 'b' = -1)
        System.out.println("b".compareTo("a"));           // 1
        System.out.println("abc".compareTo("abc"));       // 0
        System.out.println("ab".compareTo("abcd"));       // -2 (khác độ dài)
        System.out.println("Z".compareTo("a"));           // âm — chữ hoa đứng trước chữ thường
        System.out.println("Z".compareToIgnoreCase("a")); // dương

        // --- format / formatted ---
        String name = "An";
        double score = 8.756;
        System.out.println(String.format("%s đạt %.2f điểm", name, score)); // An đạt 8.76 điểm (dấu thập phân theo Locale mặc định)
        System.out.println("%-6s|%5d|%05d".formatted("id", 42, 42));        // id    |   42|00042
        System.out.println(String.format(Locale.US, "%,d", 1234567));       // 1,234,567

        // --- Khác ---
        System.out.println(String.valueOf(3.14));          // "3.14"
        System.out.println(String.join("/", "usr", "local", "bin"));
        System.out.println("Hello".chars().filter(c -> c == 'l').count()); // 2
        System.out.println(" line1\nline2 ".lines().map(String::strip).toList()); // [line1, line2]
    }
}
```

**Bảng format specifier thường dùng:**

| Specifier | Ý nghĩa | Ví dụ | Kết quả |
|---|---|---|---|
| `%s` | String (gọi `toString`) | `"%s", "hi"` | `hi` |
| `%d` | Số nguyên | `"%d", 42` | `42` |
| `%5d` / `%-5d` / `%05d` | Căn phải / trái / đệm 0, rộng 5 | `"%05d", 42` | `00042` |
| `%f`, `%.2f` | Số thực, 2 chữ số thập phân | `"%.2f", 3.14159` | `3.14` |
| `%,d` | Phân tách hàng nghìn | `"%,d", 1000000` | `1,000,000` (Locale US) |
| `%x` | Hex | `"%x", 255` | `ff` |
| `%b` | Boolean | `"%b", true` | `true` |
| `%c` | Ký tự | `"%c", 'A'` | `A` |
| `%n` | Xuống dòng theo hệ điều hành | | |
| `%%` | Ký tự `%` | | `%` |

**`compareTo` dùng khi nào?** Khi cần **thứ tự** (sắp xếp): `list.sort(String::compareTo)`. Với văn bản tiếng Việt/ngôn ngữ tự nhiên, dùng `java.text.Collator` để sắp xếp đúng theo ngôn ngữ.

---

### Text Blocks

**Là gì:** Chuỗi nhiều dòng bao bởi `"""` (chuẩn từ **Java 15**). Không cần `\n`, không cần escape dấu `"`.

**Tại sao:** Viết JSON, SQL, HTML trong code dễ đọc hơn hẳn so với nối nhiều chuỗi.

**Khi nào dùng:** Mọi chuỗi nhiều dòng: SQL query, JSON mẫu trong test, template HTML/email.

```java
public class TextBlockDemo {
    public static void main(String[] args) {
        // Trước Java 15
        String jsonOld = "{\n" +
                         "  \"name\": \"An\",\n" +
                         "  \"age\": 20\n" +
                         "}\n";

        // Text Block
        String json = """
                {
                  "name": "An",
                  "age": 20
                }
                """;
        System.out.println(json.equals(jsonOld)); // true

        // Indentation: vị trí của dòng thụt ít nhất (kể cả dòng """ đóng) quyết định lề
        String sql = """
            SELECT id, name
            FROM users
            WHERE status = 'ACTIVE'
            ORDER BY name""";             // """ ở cuối dòng => không có '\n' cuối
        System.out.println(sql);

        // Escape đặc biệt trong text block:
        //   \<newline> : nối dòng (không chèn \n)
        //   \s         : một dấu cách (giữ khoảng trắng cuối dòng)
        String oneLine = """
            Đây là một câu rất dài \
            nhưng vẫn là một dòng.""";
        System.out.println(oneLine);

        // Kết hợp với formatted()
        String html = """
            <p>Xin chào, %s!</p>
            <p>Bạn có %d tin nhắn mới.</p>
            """.formatted("Bình", 3);
        System.out.print(html);
    }
}
```

```
String sql = """
····SELECT id        ← Lề chung = số space nhỏ nhất của các dòng nội dung
····FROM users          và dòng chứa """ đóng (nếu nó nằm riêng một dòng).
····""";             ← JVM cắt bỏ phần lề chung "····" ở mọi dòng.
```

> Text block vẫn là một `String` bình thường (cùng kiểu, cùng vào String Pool) — chỉ khác cú pháp viết.

---

## ⚠️ Lỗi thường gặp

1. **So sánh bằng `==`**: `if (input == "yes")` → thường sai với chuỗi nhập vào. Dùng `"yes".equals(input)` (đặt literal trước để tránh NPE).
2. **Quên gán kết quả**: `s.trim();` không làm gì cả vì String immutable → `s = s.trim();`.
3. **Nối chuỗi trong vòng lặp bằng `+=`** → chậm O(n²). Dùng `StringBuilder` hoặc `String.join`/`Collectors.joining`.
4. **`split(".")` hoặc `split("|")`** → đối số là **regex**; `.` khớp mọi ký tự nên kết quả là mảng rỗng. Dùng `split("\\.")`, `split("\\|")` hoặc `Pattern.quote(".")`.
5. **Quên `split` bỏ chuỗi rỗng ở cuối** → dữ liệu CSV bị thiếu cột. Dùng `split(",", -1)`.
6. **`substring(begin, end)` nhầm `end` là độ dài** → `end` là index loại trừ; sai sẽ ra `StringIndexOutOfBoundsException`.
7. **`toUpperCase()` không chỉ định Locale** → với Locale Thổ Nhĩ Kỳ, `"title".toUpperCase()` ra `"TİTLE"`. Dùng `toUpperCase(Locale.ROOT)` cho chuỗi kỹ thuật.
8. **Dùng `StringBuilder.equals()` để so nội dung** → luôn so tham chiếu. Dùng `sb1.toString().equals(sb2.toString())` hoặc `sb1.compareTo(sb2) == 0`.
9. **Gọi method trên `null`**: `name.isEmpty()` khi `name` có thể null → NPE.

---

## 💼 Câu hỏi phỏng vấn

**1. Tại sao String trong Java là immutable?**
<details><summary>Đáp án</summary>

Để String Pool chia sẻ object an toàn, bảo mật (tham số nhạy cảm như đường dẫn, URL không bị đổi sau khi kiểm tra), thread-safe tự nhiên, cho phép cache `hashCode` và làm key `HashMap` an toàn.
</details>

**2. `String s = new String("abc");` tạo bao nhiêu object?**
<details><summary>Đáp án</summary>

Tối đa 2: literal `"abc"` trong String Pool (nếu chưa tồn tại — được tạo khi class được nạp/literal được resolve) và một object String mới trên Heap do `new`. Nếu `"abc"` đã có trong pool thì chỉ tạo 1.
</details>

**3. `==` và `equals()` khác nhau thế nào với String?**
<details><summary>Đáp án</summary>

`==` so sánh tham chiếu (cùng object hay không). `equals()` so sánh nội dung ký tự. Hai literal giống nhau có thể `==` true nhờ pool, nhưng chuỗi tạo lúc runtime thì không.
</details>

**4. String, StringBuilder, StringBuffer — chọn cái nào?**
<details><summary>Đáp án</summary>

String khi giá trị không đổi. StringBuilder khi cần xây/sửa chuỗi nhiều lần trong một thread (nhanh nhất). StringBuffer chỉ khi cần thread-safe vì các method đều `synchronized` — hiếm dùng.
</details>

**5. `intern()` làm gì?**
<details><summary>Đáp án</summary>

Trả về tham chiếu canonical trong String Pool: nếu pool đã có chuỗi bằng `equals` thì trả về chuỗi đó, nếu chưa thì thêm vào pool rồi trả về. Dùng để tiết kiệm bộ nhớ khi có nhiều chuỗi trùng lặp tạo lúc runtime.
</details>

**6. String Pool nằm ở đâu?**
<details><summary>Đáp án</summary>

Từ Java 7 trở đi nằm trong Heap (trước đó ở PermGen). Nhờ vậy các chuỗi trong pool không còn dùng có thể bị GC thu hồi.
</details>

**7. Tại sao nên dùng `char[]` thay vì String cho password?**
<details><summary>Đáp án</summary>

String immutable và có thể nằm trong pool/heap lâu cho đến khi GC, dễ lộ trong heap dump. `char[]` có thể ghi đè bằng `Arrays.fill(pwd, '\0')` ngay sau khi dùng.
</details>

**8. `"a" + "b" + "c"` có tạo nhiều object không?**
<details><summary>Đáp án</summary>

Không. Đây là compile-time constant nên compiler nối sẵn thành `"abc"` và đặt vào pool. Chỉ khi có biến không phải hằng tham gia thì việc nối mới diễn ra lúc runtime.
</details>

**9. `strip()` khác `trim()` thế nào?**
<details><summary>Đáp án</summary>

`trim()` cắt các ký tự có mã ≤ `'\u0020'`. `strip()` (Java 11+) cắt theo `Character.isWhitespace`, nhận biết khoảng trắng Unicode (ví dụ `'\u2003'`). Ngoài ra có `stripLeading()` và `stripTrailing()`.
</details>

**10. `hashCode()` của String được tính thế nào và có được cache không?**
<details><summary>Đáp án</summary>

`s[0]*31^(n-1) + s[1]*31^(n-2) + ... + s[n-1]`. Kết quả được cache trong field `hash` sau lần tính đầu tiên — điều này khả thi nhờ tính immutable.
</details>

---

## 🏋️ Bài tập

### Cơ bản
1. Kiểm tra một chuỗi có phải **palindrome** không (bỏ qua hoa/thường và ký tự không phải chữ/số). Ví dụ: `"A man, a plan, a canal: Panama"` → `true`.
2. Đếm số nguyên âm, phụ âm, chữ số và khoảng trắng trong một câu.
3. Đảo ngược thứ tự các từ: `"Java is fun"` → `"fun is Java"` (dùng `split("\\s+")` và `String.join`).

### Trung bình
1. Viết `String capitalizeWords(String s)`: `"xin   chào thế giới"` → `"Xin Chào Thế Giới"` (giữ một khoảng trắng giữa các từ).
2. Nén chuỗi đơn giản: `"aaabccdddd"` → `"a3b1c2d4"`; nếu kết quả không ngắn hơn thì trả về chuỗi gốc. Dùng `StringBuilder`.
3. Kiểm tra hai chuỗi có phải **anagram** không (`"listen"`, `"silent"`).
4. Tạo một báo cáo dạng bảng bằng Text Block + `formatted()` với các cột căn lề (`%-10s`, `%8.2f`).

### Nâng cao
1. Đo thời gian nối 100.000 số bằng `+=`, `StringBuilder`, `StringBuffer`, `String.join`/`Collectors.joining`. Giải thích kết quả.
2. Viết parser CSV đơn giản xử lý đúng trường có dấu phẩy bên trong ngoặc kép: `a,"b,c",d` → `[a, b,c, d]`, và giữ cột rỗng ở cuối.
3. Tìm **chuỗi con dài nhất không lặp ký tự** (sliding window) trong O(n).

---

## 🔗 Tài liệu tham khảo

- [Java SE 21 API — java.lang.String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html)
- [Java SE 21 API — java.lang.StringBuilder](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/StringBuilder.html)
- [Java SE 21 API — java.util.Formatter (format syntax)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Formatter.html)
- [Programmer's Guide to Text Blocks (Oracle)](https://docs.oracle.com/en/java/javase/21/text-blocks/index.html)
- [JEP 378: Text Blocks](https://openjdk.org/jeps/378)
- [JEP 254: Compact Strings](https://openjdk.org/jeps/254)
- [dev.java — Strings](https://dev.java/learn/numbers-strings/strings/)
- [Baeldung — Guide to Java String Pool](https://www.baeldung.com/java-string-pool)
