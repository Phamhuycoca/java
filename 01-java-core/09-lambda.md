# Bài 9: Lambda

> Giai đoạn 1: Java Core · [← Bài trước](08-generic.md) · [Roadmap](ROADMAP.md) · [Bài sau →](10-stream-api.md)

## 🎯 Mục tiêu

- Hiểu **lambda expression** là gì và vì sao Java 8 đưa vào (lập trình hàm).
- Nắm khái niệm **Functional Interface** và annotation `@FunctionalInterface`.
- Viết thành thạo 4 dạng **Method Reference**.
- Dùng 4 functional interface cốt lõi trong `java.util.function`: **Predicate, Function, Consumer, Supplier** và các biến thể.
- Hiểu quy tắc **effectively final** và phạm vi biến trong lambda.

## 📚 Lý thuyết

### Lambda expression là gì?

**Là gì?** Một **hàm ẩn danh** (anonymous function) ngắn gọn, có thể truyền đi như một giá trị.
**Tại sao?** Trước Java 8, muốn truyền "hành vi" phải viết anonymous class dài dòng. Lambda giúp code ngắn, dễ đọc, và là nền tảng cho Stream API.

```java
import java.util.*;

public class LambdaIntro {
    public static void main(String[] args) {
        List<String> names = new ArrayList<>(List.of("Minh", "An", "Bảo"));

        // Trước Java 8: anonymous class
        names.sort(new Comparator<String>() {
            @Override
            public int compare(String a, String b) {
                return a.length() - b.length();
            }
        });

        // Java 8+: lambda
        names.sort((a, b) -> a.length() - b.length());

        // Gọn hơn nữa: Comparator factory + method reference
        names.sort(Comparator.comparingInt(String::length));
        System.out.println(names); // [An, Bảo, Minh]
    }
}
```

**Cú pháp:**

```
(tham số) -> biểu thức
(tham số) -> { câu lệnh; return giá trị; }

() -> 42                              // không tham số
x -> x * 2                            // 1 tham số, bỏ ngoặc
(x, y) -> x + y                       // nhiều tham số
(int x, int y) -> x + y               // khai báo kiểu tường minh
(var x, var y) -> x + y               // var (Java 11+), cho phép thêm annotation
s -> { System.out.println(s); }       // khối lệnh
```

### Functional Interface

**Là gì?** Interface có **đúng một abstract method** (SAM — Single Abstract Method). Lambda chính là cài đặt của method đó. Interface vẫn được có thêm `default` method, `static` method và các method public của `Object` (như `equals`).

**`@FunctionalInterface`**: không bắt buộc, nhưng nhờ nó compiler báo lỗi nếu interface có 0 hoặc ≥ 2 abstract method.

```java
public class FunctionalInterfaceDemo {

    @FunctionalInterface
    interface Calculator {
        int calculate(int a, int b);            // abstract method duy nhất

        default Calculator andThenDouble() {    // default method: được phép
            return (a, b) -> calculate(a, b) * 2;
        }

        static Calculator plus() {              // static method: được phép
            return (a, b) -> a + b;
        }
    }

    static int apply(Calculator c, int a, int b) {
        return c.calculate(a, b);
    }

    public static void main(String[] args) {
        Calculator add = (a, b) -> a + b;
        Calculator mul = (a, b) -> a * b;

        System.out.println(apply(add, 3, 4));                 // 7
        System.out.println(apply(mul, 3, 4));                 // 12
        System.out.println(apply((a, b) -> a - b, 3, 4));     // -1
        System.out.println(Calculator.plus().andThenDouble().calculate(3, 4)); // 14
    }
}
```

Các functional interface có sẵn trước Java 8 cũng dùng được với lambda: `Runnable`, `Callable<V>`, `Comparator<T>`.

```java
Runnable task = () -> System.out.println("Running in " + Thread.currentThread().getName());
new Thread(task).start();
```

#### Biến bên ngoài: effectively final

Lambda chỉ được **đọc** biến local bên ngoài nếu biến đó là `final` hoặc **effectively final** (không bị gán lại sau khi khởi tạo).

```java
import java.util.function.*;

public class CaptureDemo {
    private int counter = 0;              // field: được phép sửa trong lambda

    void demo() {
        int base = 10;                    // effectively final
        Function<Integer, Integer> addBase = x -> x + base; // ✅
        // base = 20;                     // ❌ nếu gán lại, dòng trên sẽ compile error

        Runnable inc = () -> counter++;   // ✅ sửa field qua this
        inc.run();
        System.out.println(addBase.apply(5) + " " + counter); // 15 1
    }

    public static void main(String[] args) {
        new CaptureDemo().demo();
    }
}
```

**Tại sao?** Biến local nằm trên stack của thread gọi; lambda có thể chạy sau đó hoặc trên thread khác, nên Java chỉ "chụp" (capture) **giá trị** — cho phép sửa sẽ gây nhầm lẫn và race condition.

**`this` trong lambda** trỏ tới instance của class bao ngoài (khác anonymous class, nơi `this` là chính anonymous object).

### Method Reference

**Là gì?** Cú pháp rút gọn `::` khi lambda **chỉ gọi một method có sẵn**.

| Dạng | Cú pháp | Lambda tương đương |
|---|---|---|
| Static method | `Integer::parseInt` | `s -> Integer.parseInt(s)` |
| Instance method của object cụ thể | `System.out::println` | `x -> System.out.println(x)` |
| Instance method của object bất kỳ (tham số đầu là receiver) | `String::toUpperCase` | `s -> s.toUpperCase()` |
| Constructor | `ArrayList::new` | `() -> new ArrayList<>()` |

```java
import java.util.*;
import java.util.function.*;

public class MethodRefDemo {

    record Person(String name) {
        static int compareByName(Person a, Person b) { return a.name().compareTo(b.name()); }
    }

    public static void main(String[] args) {
        // 1. Static
        Function<String, Integer> parse = Integer::parseInt;
        System.out.println(parse.apply("123") + 1);          // 124

        // 2. Instance method của object cụ thể
        String prefix = "Hello, ";
        Function<String, String> greet = prefix::concat;
        System.out.println(greet.apply("Java"));             // Hello, Java

        // 3. Instance method của object bất kỳ
        Function<String, String> upper = String::toUpperCase;
        BiFunction<String, String, Boolean> eq = String::equalsIgnoreCase;
        System.out.println(upper.apply("abc") + " " + eq.apply("A", "a")); // ABC true

        // 4. Constructor
        Supplier<List<String>> listFactory = ArrayList::new;
        Function<String, Person> personFactory = Person::new;
        IntFunction<int[]> arrayFactory = int[]::new;
        List<String> list = listFactory.get();
        list.add("x");
        System.out.println(personFactory.apply("An") + " " + arrayFactory.apply(5).length);

        List<Person> people = new ArrayList<>(List.of(new Person("Minh"), new Person("An")));
        people.sort(Person::compareByName);
        people.forEach(System.out::println);
    }
}
```

**Khi nào dùng?** Khi lambda chỉ chuyển tiếp tham số sang một method — method reference dễ đọc hơn. Nếu cần thêm logic, giữ lambda.

### Predicate / Function / Consumer / Supplier

Gói `java.util.function` cung cấp sẵn ~43 functional interface. Bốn "trụ cột":

| Interface | Abstract method | Vào → Ra | Dùng cho | Ví dụ trong Stream |
|---|---|---|---|---|
| `Predicate<T>` | `boolean test(T t)` | T → boolean | Điều kiện, lọc | `filter` |
| `Function<T,R>` | `R apply(T t)` | T → R | Biến đổi | `map` |
| `Consumer<T>` | `void accept(T t)` | T → (không) | Hành động/side effect | `forEach` |
| `Supplier<T>` | `T get()` | (không) → T | Tạo giá trị, lazy | `generate`, `orElseGet` |

```
 Supplier:   ()  ──► T
 Consumer:   T   ──► ∅
 Function:   T   ──► R
 Predicate:  T   ──► boolean
```

#### Predicate

```java
import java.util.*;
import java.util.function.*;

public class PredicateDemo {
    public static void main(String[] args) {
        Predicate<String> notEmpty = s -> !s.isEmpty();
        Predicate<String> startsWithJ = s -> s.startsWith("J");

        Predicate<String> both = notEmpty.and(startsWithJ);
        Predicate<String> either = notEmpty.or(startsWithJ);
        Predicate<String> notJ = startsWithJ.negate();
        Predicate<String> isBlank = Predicate.not(String::isBlank); // Java 11+

        System.out.println(both.test("Java"));   // true
        System.out.println(notJ.test("Java"));   // false
        System.out.println(isBlank.test("  "));  // false

        List<String> langs = new ArrayList<>(List.of("Java", "", "Go", "JavaScript"));
        langs.removeIf(notEmpty.negate());
        System.out.println(langs);               // [Java, Go, JavaScript]
    }
}
```

#### Function

```java
import java.util.function.*;

public class FunctionDemo {
    public static void main(String[] args) {
        Function<Integer, Integer> times2 = x -> x * 2;
        Function<Integer, Integer> plus3 = x -> x + 3;

        System.out.println(times2.andThen(plus3).apply(5)); // (5*2)+3 = 13
        System.out.println(times2.compose(plus3).apply(5)); // (5+3)*2 = 16
        System.out.println(Function.<Integer>identity().apply(7)); // 7

        BiFunction<String, Integer, String> repeat = String::repeat;
        System.out.println(repeat.apply("ab", 3)); // ababab

        UnaryOperator<String> trim = String::trim;          // Function<T,T>
        BinaryOperator<Integer> max = BinaryOperator.maxBy(Integer::compare); // BiFunction<T,T,T>
        System.out.println(trim.apply("  hi  ") + max.apply(3, 9)); // hi9
    }
}
```

#### Consumer & Supplier

```java
import java.util.*;
import java.util.function.*;

public class ConsumerSupplierDemo {

    static String expensiveDefault() {
        System.out.println("  (computing default...)");
        return "default";
    }

    public static void main(String[] args) {
        Consumer<String> print = s -> System.out.println("Value: " + s);
        Consumer<String> log = s -> System.out.println("Log: " + s.length());
        print.andThen(log).accept("Java");     // Value: Java / Log: 4

        BiConsumer<String, Integer> show = (k, v) -> System.out.println(k + "=" + v);
        Map.of("a", 1).forEach(show);

        Supplier<Double> random = Math::random;
        System.out.println(random.get() < 1.0); // true

        // Supplier cho phép tính toán lười (lazy)
        Optional<String> present = Optional.of("cached");
        System.out.println(present.orElse(expensiveDefault()));          // vẫn gọi expensiveDefault()
        System.out.println(present.orElseGet(ConsumerSupplierDemo::expensiveDefault)); // không gọi
    }
}
```

#### Biến thể cho kiểu nguyên thủy

Để tránh **boxing/unboxing** tốn kém, dùng các bản chuyên biệt:

| Generic | Primitive |
|---|---|
| `Predicate<Integer>` | `IntPredicate`, `LongPredicate`, `DoublePredicate` |
| `Function<Integer, R>` | `IntFunction<R>`, `ToIntFunction<T>`, `IntUnaryOperator`, `IntToLongFunction`... |
| `Consumer<Integer>` | `IntConsumer`, `ObjIntConsumer<T>` |
| `Supplier<Integer>` | `IntSupplier`, `BooleanSupplier`... |

```java
import java.util.function.*;

public class PrimitiveFunctional {
    public static void main(String[] args) {
        IntPredicate isEven = n -> n % 2 == 0;
        IntUnaryOperator square = n -> n * n;
        ToIntFunction<String> len = String::length;
        IntBinaryOperator sum = Integer::sum;
        System.out.println(isEven.test(4) + " " + square.applyAsInt(5) + " "
                + len.applyAsInt("hello") + " " + sum.applyAsInt(2, 3)); // true 25 5 5
    }
}
```

### Ví dụ tổng hợp: truyền hành vi vào method

```java
import java.util.*;
import java.util.function.*;

public class BehaviorParam {
    record Product(String name, double price, String category) {}

    static <T, R> List<R> process(List<T> items, Predicate<? super T> filter,
                                  Function<? super T, ? extends R> mapper) {
        List<R> result = new ArrayList<>();
        for (T item : items) {
            if (filter.test(item)) result.add(mapper.apply(item));
        }
        return result;
    }

    public static void main(String[] args) {
        List<Product> products = List.of(
                new Product("Laptop", 1500, "IT"),
                new Product("Mouse", 20, "IT"),
                new Product("Chair", 120, "Furniture"));

        List<String> expensiveIt = process(products,
                p -> p.category().equals("IT") && p.price() > 100,
                Product::name);
        System.out.println(expensiveIt); // [Laptop]
    }
}
```

## ⚠️ Lỗi thường gặp

1. **Sửa biến local bên trong lambda** → compile error "variable used in lambda expression should be final or effectively final". Dùng field, `AtomicInteger`, hoặc tốt hơn là thiết kế lại bằng Stream (`count()`, `reduce`).
2. **Checked exception trong lambda**: `Function.apply` không khai báo `throws` → không ném `IOException` trực tiếp được. Phải `try/catch` bên trong và bọc thành `UncheckedIOException`, hoặc tự định nghĩa functional interface có `throws`.
3. **Lambda quá dài** (> 3–5 dòng) → khó đọc, khó test. Tách thành method riêng và dùng method reference.
4. **Nhầm `orElse` với `orElseGet`**: `orElse(expensive())` luôn gọi `expensive()`; `orElseGet(this::expensive)` chỉ gọi khi cần.
5. **Nhầm `andThen` và `compose`** trong `Function`: `f.andThen(g)` = g(f(x)); `f.compose(g)` = f(g(x)).
6. **Boxing không cần thiết**: dùng `Function<Integer,Integer>` trong vòng lặp nặng thay vì `IntUnaryOperator`.
7. **Thêm abstract method thứ hai** vào interface đang được dùng làm lambda → toàn bộ lambda gãy. Gắn `@FunctionalInterface` để compiler bảo vệ.

## 💼 Câu hỏi phỏng vấn

**1. Functional Interface là gì? `@FunctionalInterface` có bắt buộc không?**
<details><summary>Đáp án</summary>

Interface có đúng một abstract method (có thể có default/static method). Annotation không bắt buộc, nhưng giúp compiler kiểm tra và thể hiện ý đồ thiết kế.
</details>

**2. Lambda khác anonymous class thế nào?**
<details><summary>Đáp án</summary>

Lambda chỉ cài đặt được functional interface; anonymous class cài đặt được interface bất kỳ hoặc kế thừa class, có state riêng. `this` trong lambda là object bao ngoài, trong anonymous class là chính nó. Lambda không sinh file `.class` riêng mà dùng `invokedynamic` lúc runtime, thường nhẹ hơn.
</details>

**3. Vì sao biến local dùng trong lambda phải effectively final?**
<details><summary>Đáp án</summary>

Lambda capture giá trị của biến local (nằm trên stack), có thể chạy sau khi method kết thúc hoặc trên thread khác. Cho phép sửa sẽ gây không nhất quán và race condition, nên Java cấm.
</details>

**4. Kể 4 loại method reference.**
<details><summary>Đáp án</summary>

Static (`Math::abs`), instance của object cụ thể (`System.out::println`), instance của object bất kỳ thuộc một kiểu (`String::length`), constructor (`ArrayList::new`, `int[]::new`).
</details>

**5. Phân biệt Predicate, Function, Consumer, Supplier.**
<details><summary>Đáp án</summary>

Predicate: T → boolean (`test`). Function: T → R (`apply`). Consumer: T → void (`accept`). Supplier: () → T (`get`).
</details>

**6. `UnaryOperator` và `BinaryOperator` là gì?**
<details><summary>Đáp án</summary>

`UnaryOperator<T>` extends `Function<T,T>` (vào ra cùng kiểu). `BinaryOperator<T>` extends `BiFunction<T,T,T>`, thường dùng trong `reduce`.
</details>

**7. Xử lý checked exception trong lambda thế nào?**
<details><summary>Đáp án</summary>

Bắt trong lambda và bọc thành unchecked (ví dụ `UncheckedIOException`), hoặc định nghĩa functional interface riêng có `throws Exception` kèm hàm wrapper chuyển đổi.
</details>

**8. `Runnable` và `Callable` khác gì?**
<details><summary>Đáp án</summary>

`Runnable.run()` không trả về, không ném checked exception. `Callable<V>.call()` trả về V và có `throws Exception`. Cả hai là functional interface, dùng với `ExecutorService`.
</details>

## 🏋️ Bài tập

**Cơ bản**
1. Viết lambda cho: kiểm tra số nguyên tố (`IntPredicate`), bình phương (`UnaryOperator<Integer>`), in chuỗi in hoa (`Consumer<String>`), sinh số ngẫu nhiên 1–100 (`Supplier<Integer>`).
2. Chuyển 5 lambda sau sang method reference: `s -> s.length()`, `() -> new HashMap<>()`, `x -> System.out.println(x)`, `(a, b) -> a.compareTo(b)`, `s -> Integer.valueOf(s)`.

**Trung bình**
3. Tự định nghĩa `@FunctionalInterface TriFunction<A, B, C, R>` và dùng nó tính `(a + b) * c`. Thêm default method `andThen(Function<? super R, ? extends V>)`.
4. Xây dựng bộ validator: `Predicate<String>` cho email chứa `@`, độ dài 5–50, không có khoảng trắng; kết hợp bằng `and`. Viết method trả về danh sách lỗi cho từng rule không đạt (gợi ý: `Map<String, Predicate<String>>`).

**Nâng cao**
5. Viết `ThrowingFunction<T, R>` có `R apply(T t) throws Exception` và hàm `static <T, R> Function<T, R> unchecked(ThrowingFunction<T, R> f)`. Dùng nó để đọc nội dung nhiều file trong `List<Path>` bằng `Files::readString`.
6. Viết `Memoizer`: `static <T, R> Function<T, R> memoize(Function<T, R> f)` dùng `ConcurrentHashMap.computeIfAbsent` để cache kết quả. Đo thời gian tính hàm chậm (giả lập `Thread.sleep`) trước và sau khi memoize.

## 🔗 Tài liệu tham khảo

- [Oracle Tutorial — Lambda Expressions](https://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html)
- [Oracle Tutorial — Method References](https://docs.oracle.com/javase/tutorial/java/javaOO/methodreferences.html)
- [Java 21 API — java.util.function](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/function/package-summary.html)
- [dev.java — Lambda Expressions](https://dev.java/learn/lambdas/)
- [Baeldung — Functional Interfaces in Java](https://www.baeldung.com/java-8-functional-interfaces)
- [Baeldung — Method References in Java](https://www.baeldung.com/java-method-references)
