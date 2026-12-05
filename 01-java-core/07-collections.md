# Bài 7: Collections ⭐

> Giai đoạn 1: Java Core · [← Bài trước](06-exception.md) · [Roadmap](ROADMAP.md) · [Bài sau →](08-generic.md)

## 🎯 Mục tiêu

Sau bài này bạn sẽ:

- Hiểu kiến trúc **Java Collections Framework** (interface `Collection`, `List`, `Set`, `Queue`, `Deque`, `Map`).
- Biết chọn đúng cấu trúc dữ liệu: `ArrayList` vs `LinkedList`, `HashSet` vs `TreeSet`, `HashMap` vs `TreeMap` vs `ConcurrentHashMap`.
- Nắm cơ chế bên trong `HashMap` (bucket, hash, collision, resize, treeify).
- Viết đúng `equals()` và `hashCode()` — nguồn gốc của rất nhiều bug.
- Phân biệt `Comparable` và `Comparator`, sắp xếp đa tiêu chí.

## 📚 Lý thuyết

### Tổng quan Collections Framework

**Là gì?** Bộ interface + class chuẩn trong `java.util` để lưu trữ và thao tác nhóm đối tượng.
**Tại sao?** Thay vì tự viết mảng động, danh sách liên kết, bảng băm... ta dùng implementation đã được tối ưu, kiểm thử kỹ và có API thống nhất.

```
                 Iterable<E>
                     │
                Collection<E>                      Map<K,V>   (không kế thừa Collection)
       ┌─────────────┼──────────────┐                  │
     List<E>       Set<E>        Queue<E>        ┌─────┼──────────────┐
       │             │              │         HashMap TreeMap  ConcurrentHashMap
  ArrayList     HashSet        Deque<E>          │
  LinkedList    LinkedHashSet     │         LinkedHashMap
                SortedSet     ArrayDeque
                  └ TreeSet   LinkedList
                              PriorityQueue (implements Queue)
```

Từ Java 21 có thêm **Sequenced Collections** (JEP 431): `SequencedCollection`, `SequencedSet`, `SequencedMap` với các method `getFirst()`, `getLast()`, `addFirst()`, `addLast()`, `reversed()`.

```java
import java.util.*;

public class SequencedDemo {
    public static void main(String[] args) {
        List<String> list = new ArrayList<>(List.of("a", "b", "c"));
        System.out.println(list.getFirst());   // a   (Java 21)
        System.out.println(list.getLast());    // c
        System.out.println(list.reversed());   // [c, b, a]
    }
}
```

### List: ArrayList vs LinkedList

**List** là tập hợp **có thứ tự**, **cho phép trùng lặp**, truy cập theo index.

- **`ArrayList`**: bên trong là một mảng động (`Object[]`). Khi đầy, tạo mảng mới lớn hơn ~1.5 lần và copy sang.
- **`LinkedList`**: danh sách liên kết đôi; mỗi node giữ `prev`, `item`, `next`. Đồng thời implement `Deque`.

```
ArrayList:   [ A | B | C | D | _ | _ ]     ← các ô liền kề trong bộ nhớ

LinkedList:  null ← [A] ⇄ [B] ⇄ [C] ⇄ [D] → null
```

| Thao tác | ArrayList | LinkedList |
|---|---|---|
| `get(i)` | **O(1)** | O(n) |
| `add(e)` cuối | O(1) amortized | O(1) |
| `add(0, e)` đầu | O(n) (dịch phần tử) | **O(1)** |
| `remove(i)` giữa | O(n) | O(n) (phải duyệt tới node) |
| Bộ nhớ | Gọn, cache-friendly | Tốn thêm 2 con trỏ/node |

**Khi nào dùng?** Gần như **luôn dùng `ArrayList`**. Thực tế `LinkedList` hiếm khi nhanh hơn vì CPU cache. Nếu cần thêm/xóa ở hai đầu → dùng `ArrayDeque`.

```java
import java.util.*;

public class ListDemo {
    public static void main(String[] args) {
        List<String> names = new ArrayList<>();
        names.add("An");
        names.add("Bình");
        names.add("An");             // cho phép trùng
        names.add(1, "Chi");         // chèn tại index 1
        System.out.println(names);   // [An, Chi, Bình, An]
        System.out.println(names.get(2));        // Bình
        System.out.println(names.indexOf("An")); // 0

        names.removeIf(n -> n.startsWith("A")); // xóa an toàn theo điều kiện
        System.out.println(names);   // [Chi, Bình]

        // List bất biến (Java 9+): không add/remove được, không chứa null
        List<Integer> fixed = List.of(1, 2, 3);
        // fixed.add(4); // UnsupportedOperationException

        // Duyệt
        for (String n : names) System.out.println(n);
        ListIterator<String> it = names.listIterator();
        while (it.hasNext()) {
            String n = it.next();
            if (n.equals("Chi")) it.set("Chi Mai");
        }
        System.out.println(names);   // [Chi Mai, Bình]
    }
}
```

### Set: HashSet vs TreeSet

**Set** là tập hợp **không chứa phần tử trùng** (dựa trên `equals()`/`hashCode()` hoặc `compareTo()`).

| | `HashSet` | `LinkedHashSet` | `TreeSet` |
|---|---|---|---|
| Cấu trúc | Bên trong là `HashMap` | `LinkedHashMap` | Red-Black Tree (`TreeMap`) |
| Thứ tự | Không đảm bảo | Thứ tự chèn | **Sắp xếp** (natural/Comparator) |
| `add/contains/remove` | O(1) trung bình | O(1) | O(log n) |
| Cho phép `null` | Có (1 phần tử) | Có | Không (NPE khi so sánh) |
| Dựa vào | `hashCode` + `equals` | `hashCode` + `equals` | `compareTo` / `compare` |

```java
import java.util.*;

public class SetDemo {
    public static void main(String[] args) {
        Set<String> hash = new HashSet<>(List.of("banana", "apple", "cherry", "apple"));
        System.out.println(hash.size()); // 3 — "apple" trùng bị loại

        Set<String> linked = new LinkedHashSet<>(List.of("banana", "apple", "cherry"));
        System.out.println(linked);      // [banana, apple, cherry]

        TreeSet<Integer> tree = new TreeSet<>(List.of(50, 10, 40, 20, 30));
        System.out.println(tree);              // [10, 20, 30, 40, 50]
        System.out.println(tree.first());      // 10
        System.out.println(tree.ceiling(25));  // 30 — phần tử nhỏ nhất >= 25
        System.out.println(tree.floor(25));    // 20 — phần tử lớn nhất <= 25
        System.out.println(tree.headSet(30));  // [10, 20]
        System.out.println(tree.descendingSet()); // [50, 40, 30, 20, 10]

        // Phép toán tập hợp
        Set<Integer> a = new HashSet<>(Set.of(1, 2, 3, 4));
        Set<Integer> b = Set.of(3, 4, 5);
        a.retainAll(b);           // giao
        System.out.println(a);    // [3, 4]
    }
}
```

**Khi nào dùng?** Cần loại trùng / kiểm tra tồn tại nhanh → `HashSet`. Cần giữ thứ tự chèn → `LinkedHashSet`. Cần sắp xếp, tìm khoảng (range query) → `TreeSet`.

### Map: HashMap, TreeMap, ConcurrentHashMap

**Map** lưu cặp **key → value**, key là duy nhất.

#### HashMap hoạt động thế nào?

```
hash(key) = key.hashCode() ^ (h >>> 16)
index     = hash & (n - 1)            // n = số bucket, luôn là lũy thừa của 2

table (n = 16)
┌───┐
│ 0 │ → null
│ 1 │ → [K1,V1] → [K9,V9]          ← collision: cùng bucket → linked list
│ 2 │ → null
│...│
│ 5 │ → Red-Black Tree             ← khi 1 bucket ≥ 8 node (và table ≥ 64) → treeify
└───┘
```

- **Load factor** mặc định `0.75`: khi `size > capacity * 0.75` → **resize** gấp đôi và phân bổ lại.
- `get/put` trung bình **O(1)**; worst case O(log n) nhờ treeify (từ Java 8).
- Cho phép **1 key `null`** và nhiều value `null`. **Không thread-safe**.

```java
import java.util.*;

public class MapDemo {
    public static void main(String[] args) {
        Map<String, Integer> stock = new HashMap<>();
        stock.put("apple", 10);
        stock.put("banana", 5);
        stock.put("apple", 12);                    // ghi đè value cũ
        System.out.println(stock.get("apple"));    // 12
        System.out.println(stock.get("kiwi"));     // null
        System.out.println(stock.getOrDefault("kiwi", 0)); // 0

        stock.putIfAbsent("kiwi", 3);
        stock.merge("banana", 1, Integer::sum);    // banana = 6
        stock.computeIfAbsent("mango", k -> k.length()); // mango = 5

        for (Map.Entry<String, Integer> e : stock.entrySet()) {
            System.out.println(e.getKey() + " = " + e.getValue());
        }

        // Đếm tần suất từ
        String text = "java is fun and java is fast";
        Map<String, Integer> freq = new TreeMap<>(); // TreeMap: key sắp xếp
        for (String w : text.split(" ")) {
            freq.merge(w, 1, Integer::sum);
        }
        System.out.println(freq); // {and=1, fast=1, fun=1, is=2, java=2}
    }
}
```

#### TreeMap

Red-Black Tree, key **luôn được sắp xếp**, thao tác O(log n). Có các method điều hướng: `firstKey()`, `lastKey()`, `floorKey()`, `ceilingKey()`, `headMap()`, `tailMap()`, `subMap()`.

```java
import java.util.*;

public class TreeMapDemo {
    public static void main(String[] args) {
        // Bảng xếp loại theo điểm tối thiểu
        TreeMap<Integer, String> grade = new TreeMap<>();
        grade.put(0, "F");
        grade.put(50, "D");
        grade.put(65, "C");
        grade.put(80, "B");
        grade.put(90, "A");
        System.out.println(grade.floorEntry(72).getValue()); // C
        System.out.println(grade.floorEntry(95).getValue()); // A
    }
}
```

#### ConcurrentHashMap

Phiên bản **thread-safe** hiệu năng cao. Từ Java 8: dùng **CAS** khi bucket rỗng và `synchronized` trên **node đầu của từng bucket** (khóa mịn) — nhiều thread ghi các bucket khác nhau không chặn nhau. **Không cho phép key/value `null`**.

```java
import java.util.concurrent.*;

public class ChmDemo {
    public static void main(String[] args) throws InterruptedException {
        ConcurrentHashMap<String, Integer> counter = new ConcurrentHashMap<>();
        try (ExecutorService pool = Executors.newFixedThreadPool(4)) {
            for (int i = 0; i < 1000; i++) {
                pool.submit(() -> counter.merge("hits", 1, Integer::sum)); // atomic
            }
        } // close() chờ các task xong (Java 19+)
        System.out.println(counter.get("hits")); // 1000
    }
}
```

| | `HashMap` | `LinkedHashMap` | `TreeMap` | `ConcurrentHashMap` | `Hashtable` (legacy) |
|---|---|---|---|---|---|
| Thứ tự | Không | Chèn / truy cập | Sắp xếp theo key | Không | Không |
| Độ phức tạp | O(1) | O(1) | O(log n) | O(1) | O(1) |
| Null key | 1 | 1 | Không | **Không** | Không |
| Thread-safe | Không | Không | Không | **Có** (khóa mịn) | Có (khóa toàn bộ) |

> 💡 `LinkedHashMap(capacity, 0.75f, true)` + override `removeEldestEntry` là cách viết **LRU cache** kinh điển.

### Queue / Deque

- **`Queue`**: FIFO. Method theo cặp: `add/offer`, `remove/poll`, `element/peek` (cặp đầu ném exception, cặp sau trả `false`/`null`).
- **`Deque`** (double-ended queue): thêm/xóa ở **cả hai đầu** → dùng được như **Queue** lẫn **Stack**.
- **`PriorityQueue`**: binary heap, `poll()` luôn lấy phần tử **nhỏ nhất** (hoặc theo Comparator). Không phải FIFO.

| Method | Ném exception | Trả giá trị đặc biệt |
|---|---|---|
| Thêm | `add(e)` | `offer(e)` → `false` |
| Lấy & xóa | `remove()` | `poll()` → `null` |
| Xem đầu | `element()` | `peek()` → `null` |

```java
import java.util.*;

public class QueueDemo {
    public static void main(String[] args) {
        // Queue FIFO
        Queue<String> queue = new ArrayDeque<>();
        queue.offer("A"); queue.offer("B"); queue.offer("C");
        System.out.println(queue.poll()); // A

        // Stack LIFO — dùng ArrayDeque thay cho class Stack cũ
        Deque<Integer> stack = new ArrayDeque<>();
        stack.push(1); stack.push(2); stack.push(3);
        System.out.println(stack.pop());  // 3
        System.out.println(stack.peek()); // 2

        // PriorityQueue: min-heap
        PriorityQueue<Integer> pq = new PriorityQueue<>(List.of(5, 1, 4, 2));
        System.out.println(pq.poll()); // 1
        // Max-heap
        PriorityQueue<Integer> maxPq = new PriorityQueue<>(Comparator.reverseOrder());
        maxPq.addAll(List.of(5, 1, 4, 2));
        System.out.println(maxPq.poll()); // 5
    }
}
```

**Khi nào dùng?** BFS, hàng đợi xử lý → `ArrayDeque`. Stack, undo → `ArrayDeque`. Top-K, lập lịch theo độ ưu tiên, Dijkstra → `PriorityQueue`. Đa luồng producer-consumer → `BlockingQueue` (`LinkedBlockingQueue`, `ArrayBlockingQueue`).

### equals() & hashCode()

**Hợp đồng (contract)** trong `Object`:

1. `a.equals(b) == true` ⟹ `a.hashCode() == b.hashCode()` (**bắt buộc**).
2. Hai object có cùng `hashCode` **không nhất thiết** bằng nhau (collision).
3. `equals` phải: phản xạ, đối xứng, bắc cầu, nhất quán, `x.equals(null) == false`.

**Tại sao quan trọng?** `HashMap`/`HashSet` tìm bucket bằng `hashCode()` rồi mới so sánh bằng `equals()`. Override `equals` mà quên `hashCode` → hai object "bằng nhau" rơi vào hai bucket khác nhau → `contains()` trả `false`, Set chứa bản trùng.

```java
import java.util.*;

public class EqualsHashCodeDemo {

    static class BadPoint {           // chỉ override equals
        final int x, y;
        BadPoint(int x, int y) { this.x = x; this.y = y; }
        @Override public boolean equals(Object o) {
            return o instanceof BadPoint p && p.x == x && p.y == y;
        }
    }

    static final class Point {        // đúng chuẩn
        private final int x, y;
        Point(int x, int y) { this.x = x; this.y = y; }

        @Override
        public boolean equals(Object o) {
            if (this == o) return true;
            if (!(o instanceof Point p)) return false;
            return x == p.x && y == p.y;
        }

        @Override
        public int hashCode() {
            return Objects.hash(x, y);
        }
    }

    // Cách gọn nhất (Java 16+): record tự sinh equals/hashCode/toString
    record PointRecord(int x, int y) {}

    public static void main(String[] args) {
        Set<BadPoint> bad = new HashSet<>();
        bad.add(new BadPoint(1, 2));
        System.out.println(bad.contains(new BadPoint(1, 2)));   // false (gần như chắc chắn)

        Set<Point> good = new HashSet<>();
        good.add(new Point(1, 2));
        System.out.println(good.contains(new Point(1, 2)));     // true

        Set<PointRecord> rec = new HashSet<>();
        rec.add(new PointRecord(1, 2));
        System.out.println(rec.contains(new PointRecord(1, 2))); // true
    }
}
```

> ⚠️ Không dùng **object mutable** làm key của `HashMap`/phần tử `HashSet` rồi sửa field tham gia `hashCode` — object sẽ "lạc" khỏi bucket của nó.

### Comparable vs Comparator

- **`Comparable<T>`** (`java.lang`): class tự định nghĩa **thứ tự tự nhiên** qua `compareTo(T o)`. Chỉ có **một** thứ tự.
- **`Comparator<T>`** (`java.util`): **đối tượng so sánh bên ngoài** qua `compare(T a, T b)`. Tạo được **nhiều** thứ tự, dùng được với class không sửa được.

Quy ước kết quả: số âm (a < b), 0 (bằng), số dương (a > b).

| | `Comparable` | `Comparator` |
|---|---|---|
| Package | `java.lang` | `java.util` |
| Method | `compareTo(T o)` | `compare(T a, T b)` |
| Vị trí | Trong chính class | Class/lambda riêng |
| Số thứ tự | 1 (natural order) | Nhiều |
| Dùng bởi | `Collections.sort(list)`, `TreeSet` mặc định | `list.sort(cmp)`, `new TreeSet<>(cmp)` |

```java
import java.util.*;

public class SortDemo {

    record Employee(String name, String dept, double salary) implements Comparable<Employee> {
        @Override
        public int compareTo(Employee o) {
            return this.name.compareTo(o.name); // natural order: theo tên
        }
    }

    public static void main(String[] args) {
        List<Employee> list = new ArrayList<>(List.of(
                new Employee("Lan", "IT", 2000),
                new Employee("An", "HR", 1500),
                new Employee("Minh", "IT", 2500),
                new Employee("Bảo", "HR", 1500)));

        Collections.sort(list);                     // dùng Comparable
        System.out.println(list.getFirst().name()); // An

        // Comparator đa tiêu chí: dept tăng dần, salary giảm dần, rồi tên
        list.sort(Comparator.comparing(Employee::dept)
                .thenComparing(Employee::salary, Comparator.reverseOrder())
                .thenComparing(Employee::name));
        list.forEach(e -> System.out.println(e.dept() + " " + e.salary() + " " + e.name()));
        // HR 1500.0 An
        // HR 1500.0 Bảo
        // IT 2500.0 Minh
        // IT 2000.0 Lan

        // Comparator cho kiểu số nguyên thủy — tránh boxing, tránh bug trừ tràn số
        list.sort(Comparator.comparingDouble(Employee::salary));

        // Xử lý null
        List<String> withNull = new ArrayList<>(Arrays.asList("b", null, "a"));
        withNull.sort(Comparator.nullsLast(Comparator.naturalOrder()));
        System.out.println(withNull); // [a, b, null]
    }
}
```

> ⚠️ Đừng viết `return a.age - b.age;` — có thể **tràn số** (overflow) với giá trị lớn/âm. Dùng `Integer.compare(a.age, b.age)` hoặc `Comparator.comparingInt`.

### Tóm tắt chọn Collection

```
Cần key → value?  ── Có ──► Cần sắp xếp key? ─ Có ─► TreeMap
       │                        │ Không
       │                        ├─ Đa luồng? ─ Có ─► ConcurrentHashMap
       │                        └─ Giữ thứ tự chèn? ─ Có ─► LinkedHashMap / Không ─► HashMap
       Không
       ▼
Cho phép trùng? ── Không ──► Sắp xếp? TreeSet : (thứ tự chèn? LinkedHashSet : HashSet)
       │ Có
       ▼
FIFO/LIFO/ưu tiên? ── Có ──► ArrayDeque / PriorityQueue
       │ Không
       ▼
    ArrayList
```

## ⚠️ Lỗi thường gặp

1. **`ConcurrentModificationException`** khi xóa phần tử trong vòng for-each:
   ```java
   for (String s : list) if (s.isEmpty()) list.remove(s); // ❌
   list.removeIf(String::isEmpty);                       // ✅
   ```
2. **Override `equals` nhưng quên `hashCode`** → `HashSet`/`HashMap` hoạt động sai.
3. **Sửa key mutable** sau khi đã `put` vào `HashMap` → không `get` lại được.
4. **`List.of(...)` / `Arrays.asList(...)` là bất biến / cố định kích thước** → `add()` ném `UnsupportedOperationException`. `List.of` còn không cho `null`.
5. **`list.remove(1)` với `List<Integer>`** xóa theo **index**, không phải giá trị. Muốn xóa giá trị: `list.remove(Integer.valueOf(1))`.
6. **`compareTo` không nhất quán với `equals`** trong `TreeSet`/`TreeMap` → hai object khác nhau nhưng `compare == 0` bị coi là trùng và mất dữ liệu.
7. **Dùng `HashMap` trong môi trường đa luồng** → mất dữ liệu, kết quả sai. Dùng `ConcurrentHashMap`.
8. **Kiểm tra rồi mới put** (`if (!map.containsKey(k)) map.put(k, v)`) trên `ConcurrentHashMap` không atomic → dùng `putIfAbsent`, `computeIfAbsent`, `merge`.
9. **Dùng `Stack`, `Vector`, `Hashtable`** (legacy, đồng bộ toàn bộ, chậm) → thay bằng `ArrayDeque`, `ArrayList`, `ConcurrentHashMap`.

## 💼 Câu hỏi phỏng vấn

**1. ArrayList khác LinkedList thế nào? Khi nào dùng cái nào?**
<details><summary>Đáp án</summary>

ArrayList dựa trên mảng động: `get(i)` O(1), chèn/xóa giữa O(n), bộ nhớ gọn và cache-friendly. LinkedList là danh sách liên kết đôi: `get(i)` O(n), chèn/xóa ở đầu/cuối O(1), tốn bộ nhớ hơn. Thực tế mặc định dùng ArrayList; cần thao tác hai đầu thì dùng ArrayDeque.
</details>

**2. HashMap hoạt động bên trong như thế nào?**
<details><summary>Đáp án</summary>

Mảng bucket (kích thước lũy thừa 2). `put` tính `hash = h ^ (h >>> 16)`, index `= hash & (n-1)`. Nếu bucket có sẵn node, duyệt và so sánh bằng `equals`; trùng key thì ghi đè, không thì nối vào. Bucket ≥ 8 node (và table ≥ 64) thì chuyển sang Red-Black Tree. Khi `size > capacity × loadFactor (0.75)` thì resize gấp đôi.
</details>

**3. Vì sao override `equals()` thì phải override `hashCode()`?**
<details><summary>Đáp án</summary>

Contract: hai object `equals` phải có cùng `hashCode`. Các collection dạng hash dùng `hashCode` để chọn bucket trước rồi mới gọi `equals`. Nếu thiếu `hashCode`, hai object bằng nhau có thể nằm ở hai bucket khác nhau → `contains/get` trả sai, Set chứa bản trùng.
</details>

**4. HashMap, Hashtable, ConcurrentHashMap khác nhau ra sao?**
<details><summary>Đáp án</summary>

HashMap: không thread-safe, cho 1 null key. Hashtable: legacy, mọi method `synchronized` (khóa cả map), không cho null. ConcurrentHashMap: thread-safe với khóa mịn theo bucket + CAS, đọc hầu như không khóa, không cho null key/value, có các thao tác atomic như `merge`, `compute`.
</details>

**5. Vì sao ConcurrentHashMap không cho phép null?**
<details><summary>Đáp án</summary>

Để tránh mơ hồ trong môi trường đa luồng: `get(k)` trả `null` có thể là "không có key" hoặc "value là null", và không thể dùng `containsKey` để phân biệt một cách an toàn vì map có thể bị thread khác sửa giữa hai lần gọi.
</details>

**6. Comparable và Comparator khác nhau thế nào?**
<details><summary>Đáp án</summary>

Comparable định nghĩa thứ tự tự nhiên bên trong class (`compareTo`), chỉ một thứ tự. Comparator là đối tượng so sánh bên ngoài (`compare`), tạo được nhiều thứ tự, kết hợp bằng `thenComparing`, `reversed`, dùng được cho class không sửa được.
</details>

**7. HashSet đảm bảo không trùng lặp bằng cách nào?**
<details><summary>Đáp án</summary>

HashSet bọc một HashMap: phần tử là key, value là một object hằng `PRESENT`. Không trùng nhờ key của HashMap duy nhất (dựa trên `hashCode` + `equals`).
</details>

**8. Fail-fast và fail-safe iterator là gì?**
<details><summary>Đáp án</summary>

Fail-fast (ArrayList, HashMap...): kiểm tra `modCount`, nếu collection bị sửa cấu trúc ngoài iterator thì ném `ConcurrentModificationException`. Fail-safe/weakly consistent (ConcurrentHashMap, CopyOnWriteArrayList): duyệt trên snapshot hoặc dữ liệu hiện tại mà không ném exception, có thể không thấy thay đổi mới nhất.
</details>

**9. TreeMap và HashMap: chọn cái nào?**
<details><summary>Đáp án</summary>

HashMap O(1), không thứ tự — mặc định. TreeMap O(log n), key luôn sắp xếp, hỗ trợ truy vấn khoảng (`floorKey`, `subMap`...). Cần sắp xếp hoặc range query thì dùng TreeMap.
</details>

## 🏋️ Bài tập

**Cơ bản**
1. Đọc một đoạn văn bản, đếm số lần xuất hiện của mỗi từ (không phân biệt hoa thường), in ra theo thứ tự alphabet (`TreeMap`).
2. Cho `List<Integer>` có phần tử trùng, loại trùng nhưng **giữ nguyên thứ tự xuất hiện** (`LinkedHashSet`).

**Trung bình**
3. Tạo record `Student(String id, String name, double gpa, int year)`. Sắp xếp danh sách theo `gpa` giảm dần, nếu bằng thì theo `name` tăng dần. Sau đó gom nhóm `Map<Integer, List<Student>>` theo `year`.
4. Kiểm tra chuỗi ngoặc `"{[()]}"` hợp lệ hay không bằng `Deque` làm stack.
5. Viết class `Book` (mutable, có `isbn`, `title`) với `equals/hashCode` chỉ dựa vào `isbn`. Viết test chứng minh `HashSet<Book>` không chứa 2 sách cùng ISBN.

**Nâng cao**
6. Cài đặt **LRU Cache** dung lượng N bằng `LinkedHashMap` (access-order + `removeEldestEntry`). Sau đó tự cài lại bằng `HashMap` + danh sách liên kết đôi tự viết, `get/put` O(1).
7. Tìm **K phần tử xuất hiện nhiều nhất** trong mảng 1 triệu số nguyên bằng `HashMap` + `PriorityQueue` kích thước K. So sánh thời gian với cách sort toàn bộ.
8. Mô phỏng 8 thread cùng đếm từ trong 8 file khác nhau, gộp kết quả vào một `ConcurrentHashMap<String, Long>` bằng `merge`. So sánh với `HashMap` thường để thấy kết quả sai.

## 🔗 Tài liệu tham khảo

- [Oracle Tutorial — Collections](https://docs.oracle.com/javase/tutorial/collections/index.html)
- [Java 21 API — java.util package](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/package-summary.html)
- [Java 21 API — HashMap](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/HashMap.html)
- [dev.java — The Collections Framework](https://dev.java/learn/api/collections-framework/)
- [JEP 431: Sequenced Collections](https://openjdk.org/jeps/431)
- [Baeldung — Java HashMap](https://www.baeldung.com/java-hashmap)
- [Baeldung — equals() and hashCode() Contracts](https://www.baeldung.com/java-equals-hashcode-contracts)
