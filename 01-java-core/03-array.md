# Bài 3: Array

> Giai đoạn 1: Java Core · [← Bài trước](02-oop.md) · [Roadmap](ROADMAP.md) · [Bài sau →](04-string.md)

## 🎯 Mục tiêu

- Khai báo, khởi tạo, duyệt **mảng 1 chiều (1D)** và **2 chiều (2D)**, hiểu cách mảng nằm trong bộ nhớ.
- Sử dụng thành thạo lớp tiện ích **`java.util.Arrays`**: `toString`, `sort`, `binarySearch`, `fill`, `copyOf`, `equals`, `asList`, `stream`...
- Phân biệt **Array vs ArrayList** và biết khi nào dùng cái nào.

---

## 📚 Lý thuyết

### 1D Array

**Là gì:** Cấu trúc dữ liệu lưu **cố định số lượng** phần tử **cùng kiểu**, nằm **liên tiếp** trong bộ nhớ, truy cập theo chỉ số (index) từ `0` đến `length - 1`.

**Tại sao dùng:** Truy cập ngẫu nhiên O(1), không tốn chi phí boxing với kiểu primitive, là nền tảng của hầu hết cấu trúc dữ liệu (ArrayList, HashMap bên trong đều dùng mảng).

**Khi nào dùng:** Biết trước kích thước, cần hiệu năng cao với số nguyên/số thực, làm việc với API cấp thấp (`byte[]` trong I/O).

```
int[] a = {10, 20, 30, 40};

Stack           Heap (một object mảng)
┌─────┐        ┌────────┬────┬────┬────┬────┐
│ a ──┼──────► │length=4│ 10 │ 20 │ 30 │ 40 │
└─────┘        └────────┴────┴────┴────┴────┘
                 index:   0    1    2    3
```

```java
public class Array1D {
    public static void main(String[] args) {
        // 3 cách khởi tạo
        int[] a = new int[5];                  // giá trị mặc định: 0
        int[] b = {3, 1, 4, 1, 5};             // array initializer
        String[] names = new String[]{"An", "Bình", "Chi"};

        a[0] = 42;
        System.out.println(a.length);          // 5 (field, không phải method)
        System.out.println(b[b.length - 1]);   // 5 — phần tử cuối

        // Duyệt bằng for có index
        for (int i = 0; i < b.length; i++) {
            System.out.print(b[i] + " ");
        }
        System.out.println();

        // Duyệt bằng enhanced for (không cần index)
        int sum = 0;
        for (int x : b) sum += x;
        System.out.println("sum = " + sum);    // 14

        // Giá trị mặc định khi new
        boolean[] flags = new boolean[2];      // false
        String[] empty = new String[2];        // null
        System.out.println(flags[0] + " " + empty[0]);
    }
}
```

**Giá trị mặc định:**

| Kiểu phần tử | Mặc định |
|---|---|
| `byte`, `short`, `int`, `long` | `0` |
| `float`, `double` | `0.0` |
| `char` | `'\u0000'` |
| `boolean` | `false` |
| Kiểu tham chiếu (String, Object...) | `null` |

**Đặc điểm quan trọng:**
- Mảng là **object** (nằm trên Heap, kế thừa `Object`), có field `length`.
- Kích thước **cố định** sau khi tạo.
- Truy cập ngoài phạm vi → `ArrayIndexOutOfBoundsException`.
- Mảng là **covariant**: `String[]` là subtype của `Object[]` → có thể gây `ArrayStoreException` lúc runtime.

```java
public class ArrayCovariance {
    public static void main(String[] args) {
        Object[] objs = new String[2];   // biên dịch OK
        objs[0] = "hello";               // OK
        try {
            objs[1] = 123;               // runtime: ArrayStoreException
        } catch (ArrayStoreException e) {
            System.out.println("Lỗi: " + e);
        }
    }
}
```

**Varargs** — tham số `T...` thực chất là mảng:

```java
public class VarargsDemo {
    static int max(int first, int... rest) {   // rest là int[]
        int m = first;
        for (int x : rest) m = Math.max(m, x);
        return m;
    }

    public static void main(String[] args) {
        System.out.println(max(3));            // 3
        System.out.println(max(3, 9, 2));      // 9
        System.out.println(max(1, new int[]{7, 8})); // 8
    }
}
```

---

### 2D Array

**Là gì:** Trong Java, mảng 2 chiều thực chất là **mảng của các mảng** (array of arrays). Mỗi hàng là một object mảng riêng → các hàng có thể **khác độ dài** (*jagged array*).

```
int[][] m = new int[3][4];

m ──► ┌───┐
      │ ──┼──► [0, 0, 0, 0]   m[0]
      │ ──┼──► [0, 0, 0, 0]   m[1]
      │ ──┼──► [0, 0, 0, 0]   m[2]
      └───┘
m.length = 3 (số hàng), m[0].length = 4 (số cột của hàng 0)
```

```java
import java.util.Arrays;

public class Array2D {
    public static void main(String[] args) {
        int[][] matrix = {
            {1, 2, 3},
            {4, 5, 6}
        };

        // Duyệt theo hàng rồi cột
        for (int r = 0; r < matrix.length; r++) {
            for (int c = 0; c < matrix[r].length; c++) {
                System.out.print(matrix[r][c] + "\t");
            }
            System.out.println();
        }

        // Jagged array: tam giác Pascal
        int[][] pascal = new int[5][];
        for (int i = 0; i < pascal.length; i++) {
            pascal[i] = new int[i + 1];
            pascal[i][0] = pascal[i][i] = 1;
            for (int j = 1; j < i; j++) {
                pascal[i][j] = pascal[i - 1][j - 1] + pascal[i - 1][j];
            }
        }
        System.out.println(Arrays.deepToString(pascal));
        // [[1], [1, 1], [1, 2, 1], [1, 3, 3, 1], [1, 4, 6, 4, 1]]

        // Chuyển vị ma trận
        int[][] t = transpose(matrix);
        System.out.println(Arrays.deepToString(t)); // [[1, 4], [2, 5], [3, 6]]
    }

    static int[][] transpose(int[][] m) {
        int rows = m.length, cols = m[0].length;
        int[][] result = new int[cols][rows];
        for (int r = 0; r < rows; r++)
            for (int c = 0; c < cols; c++)
                result[c][r] = m[r][c];
        return result;
    }
}
```

> 💡 Duyệt theo **hàng trước** (`r` ở vòng ngoài) thường nhanh hơn duyệt cột trước vì tận dụng CPU cache (các phần tử trong một hàng nằm liên tiếp).

---

### Arrays utility class

**Là gì:** `java.util.Arrays` là lớp chứa các **static method** thao tác trên mảng: in, sắp xếp, tìm kiếm, sao chép, so sánh, điền giá trị, chuyển sang List/Stream.

**Tại sao:** Tránh tự viết lại vòng lặp dễ sai; các thuật toán đã được tối ưu (Dual-Pivot Quicksort cho primitive, TimSort cho object).

```java
import java.util.Arrays;
import java.util.Comparator;
import java.util.List;

public class ArraysUtilDemo {
    public static void main(String[] args) {
        int[] nums = {5, 2, 9, 1, 7};

        // In mảng (println(nums) chỉ in ra kiểu "[I@1b6d3586")
        System.out.println(Arrays.toString(nums));            // [5, 2, 9, 1, 7]

        // Sắp xếp tăng dần
        Arrays.sort(nums);
        System.out.println(Arrays.toString(nums));            // [1, 2, 5, 7, 9]

        // Binary search — CHỈ đúng khi mảng đã sort
        System.out.println(Arrays.binarySearch(nums, 7));     // 3
        System.out.println(Arrays.binarySearch(nums, 4));     // âm: -(insertion point) - 1 = -3

        // Sao chép
        int[] first3 = Arrays.copyOf(nums, 3);                // [1, 2, 5]
        int[] bigger = Arrays.copyOf(nums, 7);                // [1, 2, 5, 7, 9, 0, 0]
        int[] middle = Arrays.copyOfRange(nums, 1, 4);        // [2, 5, 7]  (to: exclusive)
        System.out.println(Arrays.toString(first3) + Arrays.toString(bigger) + Arrays.toString(middle));

        // Điền giá trị
        int[] filled = new int[4];
        Arrays.fill(filled, -1);                              // [-1, -1, -1, -1]
        Arrays.setAll(filled, i -> i * i);                    // [0, 1, 4, 9]
        System.out.println(Arrays.toString(filled));

        // So sánh nội dung
        int[] x = {1, 2}, y = {1, 2};
        System.out.println(x == y);                           // false (khác object)
        System.out.println(Arrays.equals(x, y));              // true
        System.out.println(Arrays.compare(x, new int[]{1, 3})); // âm (so sánh từ điển)
        System.out.println(Arrays.mismatch(x, new int[]{1, 3})); // 1 (index khác đầu tiên)

        // Sắp xếp object với Comparator
        String[] words = {"banana", "kiwi", "apple", "fig"};
        Arrays.sort(words, Comparator.comparingInt(String::length).thenComparing(Comparator.naturalOrder()));
        System.out.println(Arrays.toString(words));           // [fig, kiwi, apple, banana]

        // Mảng 2D
        int[][] grid = {{1, 2}, {3, 4}};
        System.out.println(Arrays.deepToString(grid));        // [[1, 2], [3, 4]]
        System.out.println(Arrays.deepEquals(grid, new int[][]{{1, 2}, {3, 4}})); // true

        // Sang Stream
        int total = Arrays.stream(nums).sum();
        System.out.println("total = " + total);               // 24

        // Sang List (fixed-size, ghi xuyên xuống mảng gốc)
        List<String> list = Arrays.asList(words);
        list.set(0, "FIG");                                   // OK, mảng words cũng đổi
        // list.add("x");                                     // UnsupportedOperationException
        System.out.println(words[0]);                         // FIG
    }
}
```

**Tóm tắt các method hay dùng:**

| Method | Mục đích | Ghi chú |
|---|---|---|
| `toString(arr)` / `deepToString(arr)` | In mảng 1D / nhiều chiều | |
| `sort(arr)` / `sort(arr, cmp)` | Sắp xếp | Primitive: Dual-Pivot Quicksort; Object: TimSort (stable) |
| `parallelSort(arr)` | Sắp xếp song song | Có lợi với mảng rất lớn |
| `binarySearch(arr, key)` | Tìm kiếm nhị phân O(log n) | Mảng phải đã sort |
| `copyOf`, `copyOfRange` | Sao chép (nông) | Tự cắt/đệm giá trị mặc định |
| `fill`, `setAll` | Điền giá trị | |
| `equals`, `deepEquals`, `compare`, `mismatch` | So sánh | |
| `asList(...)` | View List kích thước cố định | Không `add`/`remove` được |
| `stream(arr)` | Tạo Stream | `IntStream` cho `int[]` |
| `hashCode`, `deepHashCode` | Hash theo nội dung | |

Ngoài ra: `System.arraycopy(src, srcPos, dest, destPos, length)` — sao chép nhanh ở mức native; `arr.clone()` — bản sao nông.

---

### Array vs ArrayList

**ArrayList** (`java.util.ArrayList`) là cài đặt của `List` dựa trên mảng **tự động mở rộng** (khi đầy, tạo mảng mới lớn hơn ~1.5 lần và copy sang).

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

public class ArrayVsArrayList {
    public static void main(String[] args) {
        // Array: kích thước cố định
        String[] arr = new String[2];
        arr[0] = "A";
        arr[1] = "B";
        // arr[2] = "C";  // ArrayIndexOutOfBoundsException

        // ArrayList: kích thước động
        List<String> list = new ArrayList<>();
        list.add("A");
        list.add("B");
        list.add("C");
        list.remove("B");
        System.out.println(list + " size=" + list.size()); // [A, C] size=2

        // Chuyển đổi qua lại
        List<String> fromArray = new ArrayList<>(Arrays.asList(arr)); // mutable
        List<String> immutable = List.of(arr);                         // bất biến (Java 9+)
        String[] back = list.toArray(new String[0]);
        String[] back2 = list.toArray(String[]::new);                  // Java 11+
        System.out.println(fromArray + " " + immutable + " " + Arrays.toString(back) + back2.length);

        // Primitive: Array dùng trực tiếp, ArrayList phải boxing
        int[] primitives = {1, 2, 3};
        List<Integer> boxed = new ArrayList<>(List.of(1, 2, 3));  // Integer, không phải int
        System.out.println(primitives.length + " " + boxed.size());
    }
}
```

| Tiêu chí | **Array** | **ArrayList** |
|---|---|---|
| Kích thước | Cố định khi tạo | Tự động mở rộng |
| Kiểu phần tử | Primitive **và** object | Chỉ object (primitive phải boxing → `Integer`) |
| Độ dài | `arr.length` (field) | `list.size()` (method) |
| Generics | Không hỗ trợ tốt (`new T[]` không được) | Có, type-safe lúc compile |
| Kiểm tra kiểu | Runtime (covariant → `ArrayStoreException`) | Compile-time (invariant) |
| Hiệu năng | Nhanh nhất, ít bộ nhớ | Overhead nhỏ: boxing, resize, object wrapper |
| API | Ít, dựa vào `Arrays` | Phong phú: `add`, `remove`, `contains`, `indexOf`, `sort`, `removeIf`... |
| Đa chiều | `int[][]` tự nhiên | `List<List<Integer>>` dài dòng hơn |
| Truy cập theo index | O(1) | O(1) |
| Thêm/xóa giữa | Phải tự dịch chuyển | O(n) nhưng có sẵn |

**Khi nào dùng:**
- **Array:** kích thước cố định, dữ liệu primitive lớn (xử lý ảnh, ma trận, bộ đệm `byte[]`), code yêu cầu hiệu năng cao, varargs.
- **ArrayList:** hầu hết code nghiệp vụ — khi số phần tử thay đổi, cần API collection, làm việc với Stream/Generics.

---

## ⚠️ Lỗi thường gặp

1. **Off-by-one:** `for (int i = 0; i <= arr.length; i++)` → `ArrayIndexOutOfBoundsException`. Dùng `<`.
2. **In mảng bằng `System.out.println(arr)`** → ra `[I@6d06d69c`. Dùng `Arrays.toString` / `deepToString`.
3. **So sánh mảng bằng `==` hoặc `arr.equals(other)`** → so sánh tham chiếu. Dùng `Arrays.equals`.
4. **`binarySearch` trên mảng chưa sort** → kết quả không xác định.
5. **`Arrays.asList(int[])`** → trả về `List<int[]>` có 1 phần tử, không phải `List<Integer>`. Dùng `Arrays.stream(arr).boxed().toList()`.
6. **`Arrays.asList(...).add(...)`** → `UnsupportedOperationException` vì danh sách có kích thước cố định.
7. **Nghĩ `clone()` / `copyOf` copy sâu** → với mảng 2D hoặc mảng object, chỉ copy tham chiếu; sửa `copy[0][0]` sẽ ảnh hưởng mảng gốc.
8. **`list.remove(1)` với `List<Integer>`** → xóa theo **index**, không phải giá trị 1. Dùng `list.remove(Integer.valueOf(1))`.

---

## 💼 Câu hỏi phỏng vấn

**1. Mảng trong Java là primitive hay object?**
<details><summary>Đáp án</summary>

Object. Mảng nằm trên Heap, kế thừa `Object`, có field `length`, có thể gán cho biến kiểu `Object`, và implement `Cloneable`, `Serializable`.
</details>

**2. `length`, `length()`, `size()` khác nhau?**
<details><summary>Đáp án</summary>

`length` là field của mảng; `length()` là method của `String`; `size()` là method của `Collection` (ví dụ `ArrayList`).
</details>

**3. Array vs ArrayList — khác biệt chính?**
<details><summary>Đáp án</summary>

Array kích thước cố định, chứa được primitive, kiểm tra kiểu lúc runtime. ArrayList kích thước động, chỉ chứa object (boxing), type-safe với generics, API phong phú. ArrayList bên trong dùng một mảng `Object[]` và tự resize.
</details>

**4. ArrayList mở rộng dung lượng như thế nào?**
<details><summary>Đáp án</summary>

Khi đầy, ArrayList cấp phát mảng mới với dung lượng khoảng 1.5 lần (`old + old >> 1`) rồi copy dữ liệu sang. Thao tác `add` có chi phí trung bình (amortized) O(1). Nếu biết trước số lượng, dùng `new ArrayList<>(capacity)` để tránh resize nhiều lần.
</details>

**5. Mảng 2D trong Java có phải vùng nhớ liên tục không?**
<details><summary>Đáp án</summary>

Không hẳn. Nó là mảng của các tham chiếu tới các mảng con; mỗi hàng là một object riêng, có thể có độ dài khác nhau (jagged array). Chỉ từng hàng là liên tục.
</details>

**6. `Arrays.asList` khác `List.of` thế nào?**
<details><summary>Đáp án</summary>

`Arrays.asList` trả về view kích thước cố định, cho phép `set` (ghi xuyên xuống mảng gốc), cho phép phần tử `null`. `List.of` trả về list hoàn toàn bất biến (không `set`/`add`/`remove`), không cho phép `null`, và độc lập với mảng nguồn.
</details>

**7. Vì sao không thể tạo mảng generic `new T[10]`?**
<details><summary>Đáp án</summary>

Do type erasure: lúc runtime JVM không biết `T` là gì, trong khi mảng cần biết kiểu phần tử thật để kiểm tra `ArrayStoreException`. Cách thay thế: dùng `List<T>`, hoặc `(T[]) new Object[n]` (unchecked), hoặc `Array.newInstance(clazz, n)`.
</details>

**8. `Arrays.sort` dùng thuật toán gì?**
<details><summary>Đáp án</summary>

Với mảng primitive: Dual-Pivot Quicksort (không stable, không cần stable vì giá trị giống nhau không phân biệt được). Với mảng object: TimSort (stable, O(n log n)).
</details>

---

## 🏋️ Bài tập

### Cơ bản
1. Nhập mảng `int[]`, tìm giá trị lớn nhất, nhỏ nhất, trung bình (không dùng Stream).
2. Đảo ngược một mảng **tại chỗ** (in-place) bằng hai con trỏ.
3. Dùng `Arrays` để: sắp xếp, tìm kiếm nhị phân một giá trị, in kết quả.

### Trung bình
1. Viết `int[] mergeSorted(int[] a, int[] b)` gộp hai mảng đã sắp xếp thành một mảng đã sắp xếp trong O(n + m).
2. Viết hàm xoay ma trận vuông `int[][]` 90 độ theo chiều kim đồng hồ.
3. Loại bỏ phần tử trùng trong mảng đã sort, trả về mảng mới (dùng `Arrays.copyOf` để cắt kích thước).

### Nâng cao
1. Tự cài đặt `MyArrayList<T>` với `add`, `get`, `remove(int)`, `size`, tự resize ×1.5, ném `IndexOutOfBoundsException` đúng chỗ. Viết `main` để kiểm thử.
2. Cho ma trận `m x n` gồm 0/1, đếm số "đảo" (nhóm số 1 liền kề theo 4 hướng) bằng DFS.
3. Đo thời gian tính tổng 10 triệu số dùng `int[]` so với `ArrayList<Integer>`; giải thích sự khác biệt (boxing, cache locality).

---

## 🔗 Tài liệu tham khảo

- [The Java Tutorials — Arrays](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/arrays.html)
- [Java SE 21 API — java.util.Arrays](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Arrays.html)
- [Java SE 21 API — java.util.ArrayList](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ArrayList.html)
- [Java Language Specification (SE 21) — Chapter 10: Arrays](https://docs.oracle.com/javase/specs/jls/se21/html/jls-10.html)
- [Baeldung — Arrays in Java: A Reference Guide](https://www.baeldung.com/java-arrays-guide)
