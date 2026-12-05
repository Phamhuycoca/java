# Bài 8: Generic

> Giai đoạn 1: Java Core · [← Bài trước](07-collections.md) · [Roadmap](ROADMAP.md) · [Bài sau →](09-lambda.md)

## 🎯 Mục tiêu

- Hiểu **Generic** là gì và vì sao nó giúp code **type-safe** và tái sử dụng được.
- Viết được **Generic Class**, **Generic Interface**, **Generic Method**.
- Dùng **Bounded Types** (`<T extends Number>`, `<T extends Comparable<T>>`).
- Nắm **Wildcards** `?`, `? extends`, `? super` và nguyên tắc **PECS**.
- Hiểu **Type Erasure** và các giới hạn mà nó gây ra.

## 📚 Lý thuyết

### Vì sao cần Generic?

Trước Java 5, collection lưu `Object` → phải ép kiểu thủ công, lỗi chỉ lộ ra **lúc runtime**:

```java
import java.util.*;

public class WhyGeneric {
    public static void main(String[] args) {
        // Raw type — KHÔNG nên dùng
        List rawList = new ArrayList();
        rawList.add("hello");
        rawList.add(42);                       // compiler không chặn
        // String s = (String) rawList.get(1); // ClassCastException lúc runtime!

        // Generic — lỗi bị bắt lúc compile
        List<String> list = new ArrayList<>(); // diamond operator <>
        list.add("hello");
        // list.add(42);                       // ❌ compile error
        String s = list.get(0);                // không cần ép kiểu
        System.out.println(s);
    }
}
```

**Lợi ích:** (1) kiểm tra kiểu lúc compile, (2) bỏ ép kiểu, (3) viết thuật toán dùng chung cho nhiều kiểu.

Quy ước đặt tên tham số kiểu: `T` (Type), `E` (Element), `K`/`V` (Key/Value), `R` (Return), `N` (Number), `S, U` (kiểu thứ 2, 3).

### Generic Class

**Là gì?** Class có **tham số kiểu** khai báo sau tên class, được thay bằng kiểu cụ thể khi sử dụng.

```java
public class Box<T> {
    private T value;

    public Box(T value) { this.value = value; }
    public T get() { return value; }
    public void set(T value) { this.value = value; }

    public static void main(String[] args) {
        Box<String> b1 = new Box<>("Java");
        Box<Integer> b2 = new Box<>(21);
        String s = b1.get();
        int n = b2.get();            // auto-unboxing
        System.out.println(s + " " + n);
    }
}
```

Nhiều tham số kiểu và generic interface:

```java
public class PairDemo {
    // Generic record (Java 16+)
    record Pair<K, V>(K key, V value) {}

    // Generic interface
    interface Repository<T, ID> {
        void save(T entity);
        T findById(ID id);
    }

    record User(Long id, String name) {}

    static class InMemoryUserRepo implements Repository<User, Long> {
        private final java.util.Map<Long, User> store = new java.util.HashMap<>();
        public void save(User u) { store.put(u.id(), u); }
        public User findById(Long id) { return store.get(id); }
    }

    public static void main(String[] args) {
        Pair<String, Integer> p = new Pair<>("age", 30);
        System.out.println(p.key() + " = " + p.value());

        Repository<User, Long> repo = new InMemoryUserRepo();
        repo.save(new User(1L, "An"));
        System.out.println(repo.findById(1L));
    }
}
```

> 💡 `Repository<T, ID>` chính là ý tưởng của `JpaRepository<T, ID>` trong Spring Data mà bạn sẽ gặp ở giai đoạn 2.

### Generic Method

**Là gì?** Method tự khai báo tham số kiểu **trước kiểu trả về**: `<T> T method(...)`. Dùng được cả trong class không generic, kể cả method `static`.

```java
import java.util.*;

public class GenericMethodDemo {

    public static <T> void printAll(T[] items) {
        for (T item : items) System.out.print(item + " ");
        System.out.println();
    }

    public static <T> List<T> repeat(T value, int times) {
        List<T> result = new ArrayList<>();
        for (int i = 0; i < times; i++) result.add(value);
        return result;
    }

    public static <K, V> Map<V, K> invert(Map<K, V> map) {
        Map<V, K> result = new HashMap<>();
        map.forEach((k, v) -> result.put(v, k));
        return result;
    }

    public static void main(String[] args) {
        printAll(new Integer[]{1, 2, 3});
        printAll(new String[]{"a", "b"});

        List<String> xs = repeat("hi", 3);             // T được suy luận là String
        List<Double> ds = GenericMethodDemo.<Double>repeat(1.5, 2); // chỉ định tường minh
        System.out.println(xs + " " + ds);

        System.out.println(invert(Map.of("one", 1, "two", 2)));
    }
}
```

**Type inference:** compiler tự suy ra `T` từ tham số và kiểu nhận kết quả, nên hầu như không cần ghi `<Double>`.

### Bounded Types

**Là gì?** Giới hạn tham số kiểu phải là **lớp con** của một kiểu nào đó: `<T extends Bound>`.
**Tại sao?** Để gọi được method của `Bound` trên `T` (vd `doubleValue()`, `compareTo()`).

```java
import java.util.*;

public class BoundedDemo {

    // Upper bound: T phải là Number hoặc lớp con
    public static <T extends Number> double sum(List<T> list) {
        double total = 0;
        for (T n : list) total += n.doubleValue(); // gọi được vì T là Number
        return total;
    }

    // Recursive bound: T so sánh được với chính nó
    public static <T extends Comparable<T>> T max(List<T> list) {
        if (list.isEmpty()) throw new IllegalArgumentException("empty list");
        T best = list.getFirst();
        for (T item : list) {
            if (item.compareTo(best) > 0) best = item;
        }
        return best;
    }

    // Multiple bounds: class đứng trước, interface sau, nối bằng &
    public static <T extends Number & Comparable<T>> T clamp(T value, T min, T max) {
        if (value.compareTo(min) < 0) return min;
        if (value.compareTo(max) > 0) return max;
        return value;
    }

    public static void main(String[] args) {
        System.out.println(sum(List.of(1, 2, 3)));         // 6.0
        System.out.println(sum(List.of(1.5, 2.5)));        // 4.0
        System.out.println(max(List.of("pear", "apple", "zoo"))); // zoo
        System.out.println(clamp(15, 0, 10));              // 10
        // sum(List.of("a"));  // ❌ compile error: String không phải Number
    }
}
```

> Trong khai báo bound, `extends` dùng cho **cả class lẫn interface**. Không có `<T super X>` cho tham số kiểu (chỉ wildcard mới có `super`).

### Wildcards: `?`, `? extends`, `? super` và PECS

**Vấn đề:** Generic là **invariant** — `List<Integer>` **không phải** là `List<Number>`, dù `Integer` là `Number`.

```java
List<Integer> ints = new ArrayList<>();
// List<Number> nums = ints;   // ❌ compile error
// Nếu được phép: nums.add(3.14) → ints chứa Double → phá vỡ type safety
```

Wildcard giải quyết việc này:

| Wildcard | Ý nghĩa | Đọc ra | Ghi vào |
|---|---|---|---|
| `List<?>` | Danh sách kiểu bất kỳ | `Object` | Chỉ `null` |
| `List<? extends Number>` | `Number` hoặc lớp con | `Number` ✅ | ❌ (trừ `null`) |
| `List<? super Integer>` | `Integer` hoặc lớp cha | `Object` | `Integer` ✅ |

```
            Object
              │
            Number          ◄── ? super Integer chấp nhận: Integer, Number, Object
          ┌───┴────┐
       Integer   Double     ◄── ? extends Number chấp nhận: Number, Integer, Double...
```

**PECS — Producer Extends, Consumer Super** (Joshua Bloch, *Effective Java*):

- Collection **cung cấp (produce)** dữ liệu cho bạn **đọc** → `? extends T`.
- Collection **nhận (consume)** dữ liệu bạn **ghi** vào → `? super T`.
- Vừa đọc vừa ghi → dùng `T` chính xác, không wildcard.

```java
import java.util.*;

public class WildcardDemo {

    // Producer: chỉ đọc → extends
    static double sumAll(Collection<? extends Number> nums) {
        double s = 0;
        for (Number n : nums) s += n.doubleValue();
        // nums.add(1);   // ❌ không biết chính xác kiểu phần tử
        return s;
    }

    // Consumer: chỉ ghi → super
    static void fillIntegers(List<? super Integer> target, int n) {
        for (int i = 1; i <= n; i++) target.add(i);
        Object first = target.get(0); // đọc ra chỉ biết là Object
    }

    // Unbounded: không quan tâm kiểu phần tử
    static void printSize(Collection<?> c) {
        System.out.println("size = " + c.size());
    }

    // Cả hai: giống chữ ký Collections.copy(List<? super T> dest, List<? extends T> src)
    static <T> void copy(List<? extends T> src, List<? super T> dest) {
        for (T item : src) dest.add(item);
    }

    public static void main(String[] args) {
        System.out.println(sumAll(List.of(1, 2, 3)));      // List<Integer> OK
        System.out.println(sumAll(Set.of(1.5, 2.5)));      // Set<Double> OK

        List<Number> numbers = new ArrayList<>();
        fillIntegers(numbers, 3);                          // List<Number> OK
        List<Object> objects = new ArrayList<>();
        fillIntegers(objects, 2);                          // List<Object> OK
        System.out.println(numbers + " " + objects);

        printSize(List.of("a", "b"));

        List<Object> dest = new ArrayList<>();
        copy(List.of(1, 2), dest);
        System.out.println(dest);
    }
}
```

Ví dụ PECS trong JDK: `Collections.max(Collection<? extends T> coll, Comparator<? super T> comp)`, `List.sort(Comparator<? super E> c)`, `Stream.map(Function<? super T, ? extends R> mapper)`.

### Type Erasure

**Là gì?** Generic chỉ tồn tại ở **compile time**. Sau khi kiểm tra kiểu, compiler **xóa** thông tin generic:

- `T` không bound → thay bằng `Object`; `T extends Number` → thay bằng `Number`.
- Chèn ép kiểu (cast) ở nơi cần.
- Sinh **bridge method** khi cần để giữ polymorphism.

```
Source code                         Bytecode (sau erasure)
───────────────────────────         ─────────────────────────────
class Box<T> {                      class Box {
    T value;                            Object value;
    T get() { return value; }           Object get() { return value; }
}                                   }
String s = box.get();               String s = (String) box.get();
```

**Tại sao?** Để tương thích ngược với bytecode và thư viện trước Java 5.

**Hệ quả / giới hạn:**

```java
import java.util.*;

public class ErasureDemo {

    static <T> void limits() {
        // T obj = new T();                 // ❌ không tạo được instance của T
        // T[] arr = new T[10];             // ❌ không tạo được mảng generic
        // if (obj instanceof T) {}         // ❌ không instanceof với T
        // List<int> nums;                  // ❌ không dùng kiểu nguyên thủy
    }

    // ❌ Không overload được chỉ khác tham số generic — cùng erasure List
    // static void process(List<String> a) {}
    // static void process(List<Integer> b) {}

    // Cách "lách": truyền Class<T> (type token)
    static <T> T create(Class<T> type) throws Exception {
        return type.getDeclaredConstructor().newInstance();
    }

    public static void main(String[] args) throws Exception {
        List<String> a = new ArrayList<>();
        List<Integer> b = new ArrayList<>();
        System.out.println(a.getClass() == b.getClass()); // true — cùng ArrayList

        StringBuilder sb = create(StringBuilder.class);
        sb.append("created by reflection");
        System.out.println(sb);

        // instanceof với wildcard không bound thì hợp lệ
        Object o = a;
        System.out.println(o instanceof List<?>); // true
    }
}
```

Các giới hạn khác: không khai báo `static T field` trong generic class (static dùng chung cho mọi `T`); generic class không thể kế thừa `Throwable`; không `catch (T e)`.

**Heap pollution & `@SafeVarargs`:** varargs generic (`T... args`) thực chất tạo mảng `Object[]`, compiler cảnh báo "unchecked generic array creation". Nếu method chỉ đọc mảng, đánh dấu `@SafeVarargs` (chỉ dùng cho method `static`, `final` hoặc `private`).

```java
import java.util.*;

public class SafeVarargsDemo {
    @SafeVarargs
    static <T> List<T> listOf(T... items) {
        return new ArrayList<>(Arrays.asList(items));
    }
    public static void main(String[] args) {
        System.out.println(listOf("a", "b", "c"));
    }
}
```

## ⚠️ Lỗi thường gặp

1. **Dùng raw type** (`List list = new ArrayList();`) → mất type safety, compiler chỉ cảnh báo, lỗi bùng ra lúc runtime.
2. **Nghĩ `List<Integer>` là `List<Number>`** → compile error. Dùng `List<? extends Number>`.
3. **Cố `add` vào `List<? extends T>`** → compile error. Nếu cần ghi, dùng `? super T` hoặc `T`.
4. **Lạm dụng wildcard ở kiểu trả về** (`List<? extends Number> getData()`) → gây khó cho người gọi. Wildcard nên dùng cho **tham số**, không cho kiểu trả về.
5. **Tưởng có thể `new T()` hay `new T[]`** → không được do type erasure. Truyền `Class<T>` hoặc `Supplier<T>`.
6. **Overload chỉ khác tham số generic** (`foo(List<String>)` và `foo(List<Integer>)`) → lỗi "name clash: same erasure".
7. **Bỏ qua cảnh báo `unchecked`** bằng `@SuppressWarnings("unchecked")` bừa bãi → che giấu bug thật. Chỉ dùng ở phạm vi nhỏ nhất và khi chắc chắn an toàn.

## 💼 Câu hỏi phỏng vấn

**1. Generic là gì và lợi ích chính?**
<details><summary>Đáp án</summary>

Cơ chế tham số hóa kiểu dữ liệu cho class/interface/method. Lợi ích: kiểm tra kiểu lúc compile (tránh `ClassCastException`), loại bỏ ép kiểu thủ công, tái sử dụng code cho nhiều kiểu.
</details>

**2. Type Erasure là gì? Hệ quả?**
<details><summary>Đáp án</summary>

Compiler xóa thông tin generic sau khi kiểm tra: `T` thành bound của nó (mặc định `Object`), chèn cast, sinh bridge method. Hệ quả: không `new T()`, không `new T[]`, không `instanceof T`, không dùng primitive làm type argument, `List<String>` và `List<Integer>` cùng class lúc runtime, không overload chỉ khác type argument.
</details>

**3. `List<?>`, `List<Object>` và raw `List` khác nhau thế nào?**
<details><summary>Đáp án</summary>

`List<Object>` chỉ nhận đúng `List<Object>`, có thể add mọi object. `List<?>` nhận list kiểu bất kỳ nhưng không add được (trừ `null`), type-safe. Raw `List` tắt kiểm tra generic, add gì cũng được, không an toàn.
</details>

**4. Giải thích nguyên tắc PECS.**
<details><summary>Đáp án</summary>

Producer Extends, Consumer Super. Tham số chỉ để đọc dữ liệu ra (producer) dùng `? extends T`; tham số chỉ để ghi dữ liệu vào (consumer) dùng `? super T`. Ví dụ `Collections.copy(List<? super T> dest, List<? extends T> src)`.
</details>

**5. Vì sao generic là invariant trong khi mảng là covariant?**
<details><summary>Đáp án</summary>

Mảng covariant (`Integer[]` là `Object[]`) và kiểm tra kiểu lúc runtime → có thể ném `ArrayStoreException`. Generic bị erasure nên không kiểm tra được lúc runtime; để an toàn, Java bắt invariant và kiểm tra hết lúc compile.
</details>

**6. Bounded type `<T extends Comparable<T>>` dùng để làm gì?**
<details><summary>Đáp án</summary>

Giới hạn `T` phải so sánh được với chính nó, nhờ đó trong method gọi được `compareTo`. Thường dùng cho các method `max`, `sort`, cấu trúc dữ liệu có thứ tự. Bản linh hoạt hơn: `<T extends Comparable<? super T>>`.
</details>

**7. Có thể tạo generic array không?**
<details><summary>Đáp án</summary>

Không trực tiếp (`new T[n]` lỗi). Có thể dùng `(T[]) new Object[n]` (unchecked cast, như `ArrayList` làm nội bộ), hoặc `Array.newInstance(clazz, n)` với `Class<T>`, hoặc đơn giản dùng `List<T>`.
</details>

**8. Bridge method là gì?**
<details><summary>Đáp án</summary>

Method tổng hợp do compiler sinh ra để giữ polymorphism sau erasure. Ví dụ class implement `Comparable<String>` có `compareTo(String)`; compiler sinh thêm `compareTo(Object)` gọi sang `compareTo((String) o)`.
</details>

## 🏋️ Bài tập

**Cơ bản**
1. Viết generic class `Stack<T>` (dùng `ArrayList<T>` bên trong) với `push`, `pop`, `peek`, `isEmpty`. `pop` trên stack rỗng ném exception phù hợp.
2. Viết generic method `static <T> void swap(T[] arr, int i, int j)` và `static <T> int countIf(List<T> list, T target)`.

**Trung bình**
3. Viết `static <T extends Comparable<? super T>> T findMax(Collection<? extends T> items)`. Giải thích vì sao dùng `? super T` ở đây (gợi ý: class con kế thừa `compareTo` từ class cha).
4. Viết `Result<T>` (sealed interface với 2 record `Success<T>(T value)` và `Failure<T>(String error)`), cùng method `<R> Result<R> map(Function<? super T, ? extends R> f)`.
5. Cho hierarchy `Animal ← Dog ← Puppy`. Viết method nhận danh sách để **đọc** tên con vật và method **thêm** `Dog` vào danh sách. Chọn chữ ký đúng theo PECS, liệt kê kiểu list nào truyền được.

**Nâng cao**
6. Viết `TypeSafeRegistry` lưu `Map<Class<?>, Object>` với `<T> void put(Class<T> type, T instance)` và `<T> T get(Class<T> type)` không cần `@SuppressWarnings` (gợi ý: `type.cast(...)`).
7. Viết generic `Cache<K, V>` có TTL, method `V getOrLoad(K key, Function<? super K, ? extends V> loader)`. Viết test minh họa type erasure: dùng reflection in ra kiểu field bên trong.

## 🔗 Tài liệu tham khảo

- [Oracle Tutorial — Generics](https://docs.oracle.com/javase/tutorial/java/generics/index.html)
- [Oracle Tutorial — Wildcards Guidelines](https://docs.oracle.com/javase/tutorial/java/generics/wildcardGuidelines.html)
- [Oracle Tutorial — Type Erasure](https://docs.oracle.com/javase/tutorial/java/generics/erasure.html)
- [dev.java — Generics](https://dev.java/learn/generics/)
- [Baeldung — The Basics of Java Generics](https://www.baeldung.com/java-generics)
- [Baeldung — Type Erasure in Java Explained](https://www.baeldung.com/java-type-erasure)
