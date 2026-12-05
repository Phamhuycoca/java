# Bài 10: Stream API ⭐

> Giai đoạn 1: Java Core · [← Bài trước](09-lambda.md) · [Roadmap](ROADMAP.md) · [Bài sau →](11-file-io.md)

## 🎯 Mục tiêu

- Hiểu **Stream** là gì, khác Collection thế nào, cơ chế **lazy evaluation**.
- Thành thạo các thao tác: `filter`, `map`, `flatMap`, `sorted`, `distinct`, `limit`, `reduce`, `collect`...
- Dùng **Collectors**: `toList`, `toMap`, `groupingBy`, `partitioningBy`, `joining`, `counting`, `summingInt`, `mapping`...
- Dùng **Optional** đúng cách, tránh `NullPointerException` mà không lạm dụng.
- Biết khi nào **parallel stream** có lợi và khi nào gây hại.

## 📚 Lý thuyết

### Stream là gì?

**Là gì?** `java.util.stream.Stream<T>` là một **chuỗi phần tử hỗ trợ thao tác tổng hợp (aggregate operations)** theo phong cách khai báo (declarative): bạn mô tả **"cần gì"**, không viết **"làm thế nào"** bằng vòng lặp.

**Tại sao?** Code ngắn hơn, dễ đọc, dễ kết hợp, và có thể song song hóa chỉ với một lời gọi.

```java
import java.util.*;

public class StreamIntro {
    record Employee(String name, String dept, double salary) {}

    public static void main(String[] args) {
        List<Employee> emps = List.of(
                new Employee("An", "IT", 2000), new Employee("Bình", "HR", 1200),
                new Employee("Chi", "IT", 3000), new Employee("Dũng", "IT", 1500));

        // Imperative: tên nhân viên IT lương > 1800, sắp xếp
        List<String> r1 = new ArrayList<>();
        for (Employee e : emps) {
            if (e.dept().equals("IT") && e.salary() > 1800) r1.add(e.name());
        }
        Collections.sort(r1);

        // Declarative với Stream
        List<String> r2 = emps.stream()
                .filter(e -> e.dept().equals("IT"))
                .filter(e -> e.salary() > 1800)
                .map(Employee::name)
                .sorted()
                .toList();                       // Java 16+

        System.out.println(r1 + " " + r2);       // [An, Chi] [An, Chi]
    }
}
```

**Stream vs Collection:**

| | Collection | Stream |
|---|---|---|
| Mục đích | **Lưu trữ** dữ liệu | **Tính toán** trên dữ liệu |
| Lưu phần tử | Có | Không (chỉ là pipeline) |
| Tính toán | Eager | **Lazy** — chỉ chạy khi có terminal op |
| Duyệt | Nhiều lần | **Một lần duy nhất** |
| Sửa nguồn | Có thể | Không được (non-interfering) |
| Kích thước | Hữu hạn | Có thể vô hạn (`iterate`, `generate`) |

### Cấu trúc pipeline

```
  Source            Intermediate operations (lazy)           Terminal operation
┌────────┐   ┌────────┐   ┌──────┐   ┌────────┐   ┌───────┐   ┌───────────────┐
│ list   │──►│ filter │──►│ map  │──►│ sorted │──►│ limit │──►│ collect/toList│ ──► kết quả
│.stream │   └────────┘   └──────┘   └────────┘   └───────┘   └───────────────┘
└────────┘    trả về Stream mới, chưa chạy gì          kích hoạt toàn bộ pipeline
```

**Tạo Stream:**

```java
import java.util.*;
import java.util.stream.*;

public class CreateStream {
    public static void main(String[] args) {
        Stream<String> s1 = List.of("a", "b").stream();
        Stream<String> s2 = Stream.of("x", "y", "z");
        IntStream s3 = Arrays.stream(new int[]{1, 2, 3});
        IntStream s4 = IntStream.rangeClosed(1, 5);                 // 1..5
        Stream<Integer> s5 = Stream.iterate(1, n -> n * 2).limit(5); // 1 2 4 8 16
        Stream<Integer> s6 = Stream.iterate(1, n -> n < 100, n -> n * 3); // Java 9+: 1 3 9 27 81
        Stream<Double> s7 = Stream.generate(Math::random).limit(3);
        Stream<String> s8 = "a,b,c".lines();                        // String.lines() Java 11+

        System.out.println(s5.toList() + " " + s6.toList());
    }
}
```

**Lazy evaluation & short-circuit:** mỗi phần tử đi **dọc** qua toàn bộ pipeline, không phải từng bước xử lý hết cả danh sách.

```java
import java.util.stream.*;

public class LazyDemo {
    public static void main(String[] args) {
        Stream.of("one", "two", "three", "four")
              .filter(s -> { System.out.println("filter " + s); return s.length() > 3; })
              .map(s -> { System.out.println("map " + s); return s.toUpperCase(); })
              .findFirst()
              .ifPresent(System.out::println);
        // filter one
        // filter two
        // filter three
        // map three
        // THREE        ← "four" không bao giờ được xử lý
    }
}
```

### filter, map, flatMap

- **`filter(Predicate)`**: giữ phần tử thỏa điều kiện.
- **`map(Function)`**: biến đổi 1 → 1.
- **`flatMap(Function<T, Stream<R>>)`**: biến đổi 1 → **nhiều** rồi **làm phẳng**.

```
map:      [A, B]      ──► [ f(A), f(B) ]
flatMap:  [[1,2],[3]] ──► [1, 2, 3]
```

```java
import java.util.*;
import java.util.stream.*;

public class MapFlatMapDemo {
    record Order(String id, List<String> items) {}

    public static void main(String[] args) {
        List<String> words = List.of("java", "stream", "api");

        List<Integer> lengths = words.stream().map(String::length).toList();
        System.out.println(lengths);                       // [4, 6, 3]

        // map sang primitive stream để tránh boxing
        int totalChars = words.stream().mapToInt(String::length).sum();
        System.out.println(totalChars);                    // 13

        // flatMap: các ký tự duy nhất của mọi từ
        List<String> chars = words.stream()
                .flatMap(w -> Arrays.stream(w.split("")))
                .distinct()
                .sorted()
                .toList();
        System.out.println(chars); // [a, e, i, j, m, p, r, s, t, v]

        // flatMap trên dữ liệu lồng nhau
        List<Order> orders = List.of(
                new Order("O1", List.of("pen", "book")),
                new Order("O2", List.of("book", "bag")));
        Set<String> allItems = orders.stream()
                .flatMap(o -> o.items().stream())
                .collect(Collectors.toSet());
        System.out.println(allItems.size());               // 3

        // Các intermediate op khác
        List<Integer> page = IntStream.rangeClosed(1, 100).boxed()
                .skip(10).limit(5).toList();               // phân trang
        System.out.println(page);                          // [11, 12, 13, 14, 15]

        List<Integer> peeked = Stream.of(3, 1, 2)
                .sorted(Comparator.reverseOrder())
                .peek(n -> System.out.print("debug:" + n + " "))
                .toList();
        System.out.println(peeked);

        // takeWhile / dropWhile (Java 9+) — hữu ích trên dữ liệu đã sắp xếp
        System.out.println(Stream.of(1, 2, 5, 1).takeWhile(n -> n < 3).toList()); // [1, 2]
    }
}
```

> Java 16 có thêm `mapMulti` — thay thế `flatMap` khi mỗi phần tử sinh ra ít phần tử, tránh tạo Stream con.

### reduce

**Là gì?** Gộp mọi phần tử thành **một giá trị** bằng hàm kết hợp (associative).

```java
import java.util.*;
import java.util.stream.*;

public class ReduceDemo {
    public static void main(String[] args) {
        List<Integer> nums = List.of(1, 2, 3, 4, 5);

        // 1. identity + accumulator
        int sum = nums.stream().reduce(0, Integer::sum);           // 15
        int product = nums.stream().reduce(1, (a, b) -> a * b);    // 120

        // 2. không identity → Optional (stream có thể rỗng)
        Optional<Integer> max = nums.stream().reduce(Integer::max);

        // 3. identity + accumulator + combiner (khi kiểu kết quả khác kiểu phần tử)
        int totalLength = Stream.of("a", "bb", "ccc")
                .reduce(0, (acc, s) -> acc + s.length(), Integer::sum); // 6

        System.out.println(sum + " " + product + " " + max.orElse(-1) + " " + totalLength);

        // Thực tế: dùng sẵn các terminal op chuyên dụng
        IntSummaryStatistics stats = nums.stream().mapToInt(Integer::intValue).summaryStatistics();
        System.out.println(stats); // count=5, sum=15, min=1, average=3.000000, max=5
    }
}
```

**Terminal operations khác:** `forEach`, `count`, `min/max(Comparator)`, `anyMatch/allMatch/noneMatch`, `findFirst/findAny`, `toArray`, `toList`.

```java
List<Integer> nums = List.of(1, 2, 3, 4, 5);
boolean hasEven = nums.stream().anyMatch(n -> n % 2 == 0);   // true
boolean allPos  = nums.stream().allMatch(n -> n > 0);        // true
long countBig   = nums.stream().filter(n -> n > 3).count();  // 2
```

### collect & Collectors

**`collect(Collector)`** là terminal op linh hoạt nhất: gom kết quả vào collection, map, chuỗi, thống kê...

```java
import java.util.*;
import java.util.stream.*;

public class CollectorsDemo {
    record Employee(String name, String dept, double salary, int age) {}

    public static void main(String[] args) {
        List<Employee> emps = List.of(
                new Employee("An", "IT", 2000, 25),
                new Employee("Bình", "HR", 1200, 30),
                new Employee("Chi", "IT", 3000, 35),
                new Employee("Dũng", "Sales", 1500, 28),
                new Employee("Em", "HR", 1800, 41));

        // toList / toSet / toCollection
        TreeSet<String> sortedNames = emps.stream().map(Employee::name)
                .collect(Collectors.toCollection(TreeSet::new));

        // toMap: key → value (key trùng sẽ ném IllegalStateException nếu không có merge function)
        Map<String, Double> salaryByName = emps.stream()
                .collect(Collectors.toMap(Employee::name, Employee::salary));
        Map<String, Double> maxSalaryByDept = emps.stream()
                .collect(Collectors.toMap(Employee::dept, Employee::salary, Math::max));

        // joining
        String names = emps.stream().map(Employee::name)
                .collect(Collectors.joining(", ", "[", "]"));
        System.out.println(names); // [An, Bình, Chi, Dũng, Em]

        // groupingBy: Map<K, List<T>>
        Map<String, List<Employee>> byDept = emps.stream()
                .collect(Collectors.groupingBy(Employee::dept));

        // groupingBy + downstream collector
        Map<String, Long> countByDept = emps.stream()
                .collect(Collectors.groupingBy(Employee::dept, Collectors.counting()));
        Map<String, Double> avgByDept = emps.stream()
                .collect(Collectors.groupingBy(Employee::dept,
                        TreeMap::new, Collectors.averagingDouble(Employee::salary)));
        Map<String, List<String>> namesByDept = emps.stream()
                .collect(Collectors.groupingBy(Employee::dept,
                        Collectors.mapping(Employee::name, Collectors.toList())));
        Map<String, Optional<Employee>> topByDept = emps.stream()
                .collect(Collectors.groupingBy(Employee::dept,
                        Collectors.maxBy(Comparator.comparingDouble(Employee::salary))));

        System.out.println(countByDept); // ví dụ: {Sales=1, HR=2, IT=2} (HashMap: thứ tự không đảm bảo)
        System.out.println(avgByDept);   // {HR=1500.0, IT=2500.0, Sales=1500.0}
        System.out.println(namesByDept.get("IT")); // [An, Chi]

        // partitioningBy: luôn có 2 key true/false
        Map<Boolean, List<String>> over30 = emps.stream()
                .collect(Collectors.partitioningBy(e -> e.age() >= 30,
                        Collectors.mapping(Employee::name, Collectors.toList())));
        System.out.println(over30); // {false=[An, Dũng], true=[Bình, Chi, Em]}

        // Thống kê
        DoubleSummaryStatistics st = emps.stream()
                .collect(Collectors.summarizingDouble(Employee::salary));
        System.out.printf("min=%.0f max=%.0f avg=%.0f%n", st.getMin(), st.getMax(), st.getAverage());

        // teeing (Java 12+): kết hợp 2 collector
        double range = emps.stream().collect(Collectors.teeing(
                Collectors.maxBy(Comparator.comparingDouble(Employee::salary)),
                Collectors.minBy(Comparator.comparingDouble(Employee::salary)),
                (mx, mn) -> mx.get().salary() - mn.get().salary()));
        System.out.println(range); // 1800.0

        System.out.println(sortedNames + " " + salaryByName.size() + " "
                + maxSalaryByDept + " " + byDept.keySet().size() + " " + topByDept.get("HR"));
    }
}
```

| Collector | Kết quả |
|---|---|
| `toList()`, `toSet()`, `toCollection(X::new)` | Collection |
| `toMap(k, v)` / `toMap(k, v, merge)` | `Map` |
| `joining(sep, prefix, suffix)` | `String` |
| `groupingBy(classifier[, mapFactory][, downstream])` | `Map<K, ...>` |
| `partitioningBy(predicate[, downstream])` | `Map<Boolean, ...>` |
| `counting()`, `summingInt()`, `averagingDouble()` | Số |
| `mapping()`, `filtering()`, `flatMapping()` | Dùng làm downstream |
| `minBy()`, `maxBy()` | `Optional<T>` |
| `collectingAndThen(c, f)` | Hậu xử lý kết quả |
| `teeing(c1, c2, merger)` | Kết hợp 2 collector |

> 💡 `stream.toList()` (Java 16+) trả về list **không sửa được**; `Collectors.toList()` hiện trả về `ArrayList` nhưng spec **không đảm bảo** khả năng sửa. Cần list sửa được → `Collectors.toCollection(ArrayList::new)`.

### Optional

**Là gì?** `Optional<T>` là container **có thể chứa hoặc không chứa** một giá trị khác null.
**Tại sao?** Biểu đạt rõ trong **kiểu trả về** rằng "có thể không có kết quả", buộc người gọi xử lý trường hợp rỗng thay vì quên check `null`.
**Khi nào dùng?** Chủ yếu làm **kiểu trả về** của method (như `findFirst`, `max`, `findById`). Không dùng cho field, tham số method hay phần tử collection.

```java
import java.util.*;

public class OptionalDemo {
    record User(String name, String email) {}

    static final Map<Integer, User> DB = Map.of(1, new User("An", "an@mail.com"),
                                                2, new User("Bình", null));

    static Optional<User> findById(int id) {
        return Optional.ofNullable(DB.get(id));
    }

    public static void main(String[] args) {
        // Tạo
        Optional<String> a = Optional.of("x");          // null → NPE
        Optional<String> b = Optional.ofNullable(null); // null → empty
        Optional<String> c = Optional.empty();

        // Lấy giá trị an toàn
        String email = findById(1)
                .map(User::email)                       // Optional<String>
                .filter(e -> e.contains("@"))
                .orElse("no-email");
        System.out.println(email);                      // an@mail.com

        String email2 = findById(2).map(User::email).orElse("no-email");
        System.out.println(email2);                     // no-email (map trả về null → empty)

        findById(99).ifPresentOrElse(
                u -> System.out.println("Found " + u.name()),
                () -> System.out.println("User not found"));

        User u = findById(1).orElseThrow(() -> new NoSuchElementException("not found"));
        System.out.println(u.name());

        // or() (Java 9+): Optional dự phòng
        Optional<User> fallback = findById(99).or(() -> findById(1));
        System.out.println(fallback.isPresent());       // true

        // stream() (Java 9+): bỏ các Optional rỗng
        List<String> names = List.of(1, 2, 3).stream()
                .map(OptionalDemo::findById)
                .flatMap(Optional::stream)
                .map(User::name)
                .toList();
        System.out.println(names);                      // [An, Bình]
        System.out.println(a.isPresent() + " " + b.isEmpty() + " " + c.isEmpty());
    }
}
```

| Nên | Không nên |
|---|---|
| `opt.orElse(...)`, `orElseGet`, `orElseThrow` | `opt.get()` không kiểm tra (ném `NoSuchElementException`) |
| `opt.map(...).filter(...)` | `if (opt.isPresent()) { opt.get()... }` |
| Trả về `Optional` từ method tìm kiếm | Field `Optional<T>`, tham số `Optional<T>` |
| Trả về collection rỗng | `Optional<List<T>>` |
| `OptionalInt`, `OptionalDouble` cho primitive | `Optional<Integer>` khi có thể tránh |

### Parallel stream

**Là gì?** Stream chia dữ liệu thành nhiều phần, xử lý song song trên **ForkJoinPool.commonPool()** (số thread mặc định ≈ số CPU core − 1, cộng thread gọi).

```
           parallelStream()
                 │
        ┌────────┴────────┐  split (Spliterator)
     [1..500]          [501..1000]
     ┌──┴──┐            ┌──┴──┐
   core1  core2       core3  core4     ← xử lý song song
     └──┬──┘            └──┬──┘
        └────────┬─────────┘  combine
              kết quả
```

```java
import java.util.*;
import java.util.stream.*;

public class ParallelDemo {
    public static void main(String[] args) {
        long n = 50_000_000L;

        long t1 = System.nanoTime();
        long s1 = LongStream.rangeClosed(1, n).sum();
        long t2 = System.nanoTime();
        long s2 = LongStream.rangeClosed(1, n).parallel().sum();
        long t3 = System.nanoTime();
        System.out.printf("seq=%d (%d ms), par=%d (%d ms)%n",
                s1, (t2 - t1) / 1_000_000, s2, (t3 - t2) / 1_000_000);

        // ❌ SAI: side effect lên collection không thread-safe
        List<Integer> unsafe = new ArrayList<>();
        try {
            IntStream.range(0, 10_000).parallel().forEach(unsafe::add);
            System.out.println("unsafe size = " + unsafe.size()); // thường < 10000
        } catch (RuntimeException e) {
            System.out.println("Lỗi race condition: " + e);       // có thể ArrayIndexOutOfBoundsException
        }

        // ✅ ĐÚNG: để collector tự gom kết quả
        List<Integer> safe = IntStream.range(0, 10_000).parallel().boxed().toList();
        System.out.println(safe.size()); // 10000, và giữ đúng thứ tự encounter

        // forEach song song không giữ thứ tự; cần thứ tự → forEachOrdered (mất bớt lợi ích)
        IntStream.range(0, 5).parallel().forEachOrdered(System.out::print); // 01234
        System.out.println();
    }
}
```

**Khi nào parallel có lợi?**

| Có lợi ✅ | Không nên ❌ |
|---|---|
| Dữ liệu lớn (hàng trăm nghìn+ phần tử) | Dữ liệu nhỏ (overhead chia/gộp lớn hơn lợi ích) |
| Tác vụ CPU-bound, tính toán nặng mỗi phần tử | Tác vụ I/O (gọi DB, HTTP) — chiếm common pool |
| Nguồn dễ chia: `ArrayList`, mảng, `IntStream.range` | `LinkedList`, `Stream.iterate`, I/O stream |
| Thao tác stateless, không side effect | Phụ thuộc thứ tự (`limit`, `findFirst` trên ordered stream) |
| Phép gộp associative | Trong web server đang chịu tải (giành CPU với request khác) |

> Luôn **đo (benchmark)** trước khi bật `parallel()`. Với tác vụ I/O, dùng **virtual thread** (Bài 12).

## ⚠️ Lỗi thường gặp

1. **Dùng lại stream đã tiêu thụ** → `IllegalStateException: stream has already been operated upon or closed`. Mỗi lần cần, tạo stream mới.
2. **Quên terminal operation** → pipeline không chạy, `peek`/`map` không có tác dụng.
3. **`Collectors.toMap` gặp key trùng** → `IllegalStateException: Duplicate key`. Truyền merge function. Value `null` cũng gây NPE.
4. **Side effect trong `map`/`filter`/`forEach`** (sửa biến ngoài, add vào list ngoài) → sai khi parallel, khó đọc. Dùng `collect`.
5. **Sửa collection nguồn trong khi stream** → `ConcurrentModificationException`.
6. **`Optional.get()` không kiểm tra**, hoặc dùng `Optional` thay `if (x != null)` một cách máy móc.
7. **`sorted()`/`distinct()` trên stream vô hạn** → treo; luôn `limit` trước.
8. **Lạm dụng `parallelStream()`** cho tập nhỏ hoặc gọi I/O → chậm hơn và làm nghẽn `ForkJoinPool.commonPool()`.
9. **Boxing không cần thiết**: `map(x -> x * 2).reduce(0, Integer::sum)` thay vì `mapToInt(...).sum()`.
10. **Cố sửa list từ `stream.toList()`** → `UnsupportedOperationException`.

## 💼 Câu hỏi phỏng vấn

**1. Intermediate và terminal operation khác nhau thế nào?**
<details><summary>Đáp án</summary>

Intermediate (`filter`, `map`, `sorted`...) trả về Stream mới và lazy — chưa thực thi. Terminal (`collect`, `forEach`, `reduce`, `count`...) kích hoạt pipeline, trả về kết quả hoặc side effect và đóng stream.
</details>

**2. `map` khác `flatMap` thế nào?**
<details><summary>Đáp án</summary>

`map` biến mỗi phần tử thành đúng một phần tử (`Stream<T>` → `Stream<R>`). `flatMap` biến mỗi phần tử thành một Stream rồi làm phẳng tất cả thành một Stream duy nhất — dùng cho dữ liệu lồng nhau như `List<List<T>>`.
</details>

**3. Lazy evaluation trong Stream là gì? Lợi ích?**
<details><summary>Đáp án</summary>

Các intermediate op không chạy đến khi có terminal op; từng phần tử đi qua toàn pipeline. Lợi ích: hỗ trợ short-circuit (`findFirst`, `limit`, `anyMatch`) nên không xử lý thừa, làm việc được với stream vô hạn, gộp nhiều bước trong một lần duyệt.
</details>

**4. Stream có dùng lại được không?**
<details><summary>Đáp án</summary>

Không. Stream chỉ duyệt một lần; gọi terminal op lần hai ném `IllegalStateException`. Cần tái sử dụng thì giữ `Supplier<Stream<T>>` hoặc tạo lại từ nguồn.
</details>

**5. `groupingBy` khác `partitioningBy`?**
<details><summary>Đáp án</summary>

`groupingBy` phân nhóm theo hàm classifier trả về key bất kỳ, chỉ có key nào có dữ liệu. `partitioningBy` chia theo Predicate thành đúng 2 nhóm `true`/`false` (cả hai key luôn có mặt).
</details>

**6. Optional dùng để làm gì? Có nên dùng làm field không?**
<details><summary>Đáp án</summary>

Biểu đạt kiểu trả về có thể không có giá trị, buộc người gọi xử lý. Không nên dùng làm field, tham số, hay phần tử collection: không Serializable, tốn thêm object, làm API rối. Dùng `orElse/orElseGet/orElseThrow/map` thay vì `get()`.
</details>

**7. `orElse` khác `orElseGet`?**
<details><summary>Đáp án</summary>

`orElse(value)` luôn tính giá trị tham số kể cả khi Optional có giá trị. `orElseGet(supplier)` chỉ gọi supplier khi Optional rỗng — dùng khi giá trị mặc định tốn kém.
</details>

**8. Khi nào nên dùng parallel stream?**
<details><summary>Đáp án</summary>

Dữ liệu lớn, tác vụ CPU-bound, nguồn dễ chia (mảng, ArrayList, range), thao tác stateless và associative, không phụ thuộc thứ tự. Tránh với tập nhỏ, I/O, LinkedList, side effect. Parallel stream dùng chung `ForkJoinPool.commonPool()`, nên cần benchmark.
</details>

**9. `reduce` với 3 tham số dùng khi nào?**
<details><summary>Đáp án</summary>

`reduce(identity, accumulator, combiner)` khi kiểu kết quả khác kiểu phần tử; combiner gộp các kết quả từng phần (quan trọng với parallel stream). Thực tế thường thay bằng `map` + `reduce` hoặc `collect`.
</details>

**10. `Stream.toList()` khác `collect(Collectors.toList())`?**
<details><summary>Đáp án</summary>

`toList()` (Java 16+) trả về list không sửa được và cho phép phần tử null. `Collectors.toList()` không đảm bảo kiểu hay khả năng sửa (hiện thực tế là ArrayList). Cần list sửa được thì dùng `Collectors.toCollection(ArrayList::new)`.
</details>

## 🏋️ Bài tập

Dùng dữ liệu mẫu: `record Order(long id, String customer, String city, LocalDate date, List<OrderLine> lines)`, `record OrderLine(String product, String category, int qty, double price)`.

**Cơ bản**
1. Cho `List<Integer>`: lấy các số chẵn, bình phương, sắp xếp giảm dần, lấy 5 phần tử đầu.
2. Cho `List<String>`: đếm số chuỗi bắt đầu bằng "A", nối các chuỗi có độ dài > 3 bằng `" | "`, tìm chuỗi dài nhất (`Optional`).

**Trung bình**
3. Tính tổng doanh thu theo từng `city` (`Map<String, Double>`, sắp xếp theo tên thành phố).
4. Tìm top 3 sản phẩm bán chạy nhất theo tổng `qty` (dùng `flatMap` qua `lines`).
5. Chia khách hàng thành 2 nhóm: tổng chi tiêu ≥ 1000 và < 1000 (`partitioningBy`), mỗi nhóm chỉ lấy tên khách hàng (`Set<String>`).

**Nâng cao**
6. Thống kê doanh thu theo tháng (`YearMonth`) và theo category: `Map<YearMonth, Map<String, Double>>`. In dạng bảng.
7. Viết custom `Collector<OrderLine, ?, Double>` tính doanh thu sau chiết khấu 10% cho dòng có `qty >= 10` bằng `Collector.of(...)`.
8. Tạo 10 triệu `Order` ngẫu nhiên, so sánh thời gian tính tổng doanh thu bằng vòng for, stream tuần tự, stream song song. Giải thích kết quả.

## 🔗 Tài liệu tham khảo

- [Java 21 API — java.util.stream](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/package-summary.html)
- [Java 21 API — Collectors](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/Collectors.html)
- [Java 21 API — Optional](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Optional.html)
- [Oracle Tutorial — Aggregate Operations](https://docs.oracle.com/javase/tutorial/collections/streams/index.html)
- [dev.java — The Stream API](https://dev.java/learn/api/streams/)
- [Baeldung — The Java 8 Stream API Tutorial](https://www.baeldung.com/java-8-streams)
- [Baeldung — Guide to Java 8's Collectors](https://www.baeldung.com/java-8-collectors)
