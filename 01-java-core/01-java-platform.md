# Bài 1: Java Platform (JVM → JRE → JDK)

> Giai đoạn 1: Java Core · [← Trang chủ](../README.md) · [Roadmap](ROADMAP.md) · [Bài sau →](02-oop.md)

## 🎯 Mục tiêu

Sau bài này bạn sẽ:

- Phân biệt rõ **JVM**, **JRE**, **JDK** và mối quan hệ lồng nhau giữa chúng.
- Hiểu một file `.java` đi qua những bước nào để trở thành chương trình đang chạy.
- Nắm các thành phần cốt lõi của JVM: **Class Loader**, **Memory Model (Heap/Stack)**, **Garbage Collection**, **JIT Compiler**.
- Biết dùng các công cụ cơ bản của JDK: `javac`, `java`, `jar`, `jshell`.

---

## 📚 Lý thuyết

### Bức tranh tổng thể

```
┌───────────────────────────────────────────────────────────┐
│ JDK (Java Development Kit)                                │
│   javac, jar, jshell, javadoc, jdeps, jlink, jcmd ...     │
│  ┌─────────────────────────────────────────────────────┐  │
│  │ JRE (Java Runtime Environment)                      │  │
│  │   Java Class Library (java.lang, java.util, ...)    │  │
│  │  ┌───────────────────────────────────────────────┐  │  │
│  │  │ JVM (Java Virtual Machine)                    │  │  │
│  │  │   Class Loader · Runtime Data Areas ·         │  │  │
│  │  │   Execution Engine (Interpreter + JIT + GC)   │  │  │
│  │  └───────────────────────────────────────────────┘  │  │
│  └─────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────┘
```

Luồng từ source code đến lúc chạy:

```
Hello.java ──javac──► Hello.class (bytecode) ──java──► JVM
                                                      │
                     Class Loader ◄───────────────────┘
                          │  load → link (verify, prepare, resolve) → initialize
                          ▼
                 Execution Engine: Interpreter ──(hot code)──► JIT → native code
```

**Tại sao Java "Write Once, Run Anywhere"?** Vì `javac` không sinh mã máy cho một CPU cụ thể mà sinh **bytecode** — một tập lệnh trung gian. Mỗi hệ điều hành có một bản JVM riêng biết cách chạy bytecode đó. Bạn chỉ cần build một lần, file `.class`/`.jar` chạy được trên Windows, Linux, macOS.

```java
// Hello.java
public class Hello {
    public static void main(String[] args) {
        System.out.println("Hello, JVM! Java version: " + Runtime.version());
    }
}
```

```bash
javac Hello.java      # sinh ra Hello.class
java Hello            # JVM nạp Hello.class và chạy main()
java Hello.java       # (Java 11+) chạy trực tiếp file nguồn đơn, không cần javac
javap -c Hello        # xem bytecode đã sinh
```

---

### JVM — Java Virtual Machine

**Là gì:** Máy ảo thực thi bytecode. JVM là một *đặc tả* (JVM Specification); **HotSpot** (trong OpenJDK) là hiện thực phổ biến nhất. Các hiện thực khác: OpenJ9, GraalVM.

**Nhiệm vụ chính:** nạp class, kiểm tra bytecode an toàn, quản lý bộ nhớ, thu gom rác, biên dịch tối ưu lúc chạy.

#### 1. Class Loader

**Là gì:** Thành phần nạp file `.class` vào bộ nhớ khi class được dùng lần đầu (*lazy loading*).

Ba giai đoạn:

| Giai đoạn | Việc làm |
|-----------|----------|
| **Loading** | Tìm và đọc bytecode, tạo đối tượng `Class<?>` |
| **Linking** | *Verify* (bytecode hợp lệ?), *Prepare* (cấp phát static field với giá trị mặc định), *Resolve* (đổi tham chiếu ký hiệu thành tham chiếu thật) |
| **Initialization** | Chạy static initializer và gán giá trị cho static field |

Hệ thống phân cấp (Java 9+):

```
Bootstrap ClassLoader   (native, nạp java.base: java.lang.*, java.util.* ...)
        ▲ parent
Platform ClassLoader    (nạp các module platform như java.sql)
        ▲ parent
Application ClassLoader (nạp class trên classpath / module path của bạn)
```

**Parent Delegation Model:** khi cần nạp một class, ClassLoader *hỏi cha trước*; chỉ khi cha không tìm thấy mới tự nạp. **Tại sao?** Để đảm bảo `java.lang.String` luôn là bản của JDK — không ai "giả mạo" được class lõi bằng cách đặt một `String.class` lên classpath.

```java
public class ClassLoaderDemo {
    static {
        System.out.println("ClassLoaderDemo được initialize");
    }

    public static void main(String[] args) {
        // Class lõi được nạp bởi Bootstrap -> getClassLoader() trả về null
        System.out.println("String:  " + String.class.getClassLoader());
        // java.sql nằm trong module platform
        System.out.println("Driver:  " + java.sql.Driver.class.getClassLoader());
        // Class của bạn -> Application ClassLoader
        System.out.println("Demo:    " + ClassLoaderDemo.class.getClassLoader());
        System.out.println("Parent:  " + ClassLoaderDemo.class.getClassLoader().getParent());
    }
}
```

Kết quả (đại ý):

```
ClassLoaderDemo được initialize
String:  null
Driver:  jdk.internal.loader.ClassLoaders$PlatformClassLoader@...
Demo:    jdk.internal.loader.ClassLoaders$AppClassLoader@...
Parent:  jdk.internal.loader.ClassLoaders$PlatformClassLoader@...
```

#### 2. Memory Model (Runtime Data Areas)

```
┌────────────────── Chia sẻ giữa mọi thread ──────────────────┐
│  HEAP: mọi object & array                                    │
│   ┌───────────── Young Gen ─────────────┐ ┌── Old Gen ──┐   │
│   │ Eden │ Survivor S0 │ Survivor S1    │ │ (Tenured)   │   │
│   └─────────────────────────────────────┘ └─────────────┘   │
│  METASPACE (native memory): metadata của class, method       │
└──────────────────────────────────────────────────────────────┘
┌──────── Riêng cho từng thread ────────┐
│  JVM STACK: các frame (biến local,     │
│             tham số, tham chiếu)       │
│  PC Register: lệnh bytecode hiện tại   │
│  Native Method Stack                   │
└────────────────────────────────────────┘
```

| | **Stack** | **Heap** |
|---|---|---|
| Chứa gì | Frame của method: biến local kiểu primitive, *tham chiếu* tới object | Bản thân object, array, (String Pool từ Java 7) |
| Phạm vi | Mỗi thread một stack riêng → thread-safe tự nhiên | Dùng chung cho mọi thread |
| Vòng đời | Frame bị pop khi method return | Đến khi GC thu hồi |
| Tốc độ cấp phát | Rất nhanh (dời con trỏ) | Nhanh (TLAB) nhưng tốn chi phí GC |
| Lỗi khi đầy | `StackOverflowError` | `OutOfMemoryError: Java heap space` |
| Tùy chỉnh | `-Xss512k` | `-Xms256m -Xmx2g` |

```java
public class MemoryDemo {
    record Point(int x, int y) {}

    public static void main(String[] args) {
        int count = 10;                    // primitive -> nằm trong frame trên Stack
        Point p = new Point(1, 2);         // biến p (tham chiếu) trên Stack, object Point trên Heap
        move(p, count);
    }

    static void move(Point p, int delta) { // frame mới được push lên Stack
        Point moved = new Point(p.x() + delta, p.y());
        System.out.println(moved);
    }                                      // frame bị pop; object 'moved' thành rác nếu không ai giữ
}
```

```
Stack (main thread)                     Heap
┌───────────────────────┐
│ move: p ──────────────┼──────┐
│       delta = 10      │      │      ┌─────────────┐
│       moved ──────────┼──┐   └────► │ Point(1, 2) │
├───────────────────────┤  │          └─────────────┘
│ main: count = 10      │  │          ┌─────────────┐
│       p ──────────────┼──┼────────► │   (cùng)    │
└───────────────────────┘  └────────► │ Point(11,2) │
                                      └─────────────┘
```

> Java luôn **pass-by-value**. Với object, giá trị được copy là *tham chiếu* — nên method có thể thay đổi trạng thái object, nhưng gán lại biến tham số không ảnh hưởng biến bên ngoài.

#### 3. Garbage Collection (GC)

**Là gì:** Cơ chế tự động thu hồi bộ nhớ của các object **không còn reachable** (không thể truy cập từ *GC Roots*: biến local trên stack, static field, thread đang chạy, JNI reference...).

**Tại sao cần:** Không phải `free()` thủ công như C → tránh dangling pointer, double free. Đổi lại có chi phí CPU và có thể có khoảng dừng (*stop-the-world pause*).

**Generational hypothesis:** Phần lớn object "chết trẻ". Vì vậy Heap chia thế hệ:

```
new Object() ─► Eden ──Minor GC──► Survivor (S0 ⇄ S1, tăng tuổi) ──đủ tuổi──► Old Gen
                                                                       │
                                                         Major/Full GC ┘
```

Các GC trong JDK 21:

| GC | Flag | Đặc điểm | Khi nào dùng |
|----|------|----------|--------------|
| **G1** (mặc định) | `-XX:+UseG1GC` | Chia heap thành region, cân bằng throughput/latency | Đa số ứng dụng server |
| **ZGC** | `-XX:+UseZGC` (+ `-XX:+ZGenerational` ở JDK 21) | Pause rất ngắn (< 1ms), heap cực lớn | Ứng dụng nhạy độ trễ |
| **Parallel** | `-XX:+UseParallelGC` | Tối đa throughput, pause dài hơn | Batch job |
| **Serial** | `-XX:+UseSerialGC` | Một thread, đơn giản | Heap nhỏ, container ít CPU |

```java
import java.lang.ref.WeakReference;

public class GcDemo {
    public static void main(String[] args) {
        Object strong = new Object();
        WeakReference<Object> weak = new WeakReference<>(new Object()); // chỉ có weak ref giữ

        System.gc(); // chỉ là "gợi ý", JVM có thể bỏ qua

        System.out.println("strong còn sống: " + (strong != null));
        System.out.println("weak.get() = " + weak.get()); // thường là null sau GC

        Runtime rt = Runtime.getRuntime();
        System.out.printf("Heap used: %d MB / max %d MB%n",
                (rt.totalMemory() - rt.freeMemory()) / 1_048_576,
                rt.maxMemory() / 1_048_576);
    }
}
```

Chạy với log GC: `java -Xlog:gc GcDemo.java`

#### 4. JIT Compiler (Just-In-Time)

**Là gì:** Thành phần của Execution Engine biên dịch bytecode **"nóng"** (chạy nhiều lần) thành mã máy native trong lúc chạy.

**Tại sao:** Interpreter khởi động nhanh nhưng chạy chậm; biên dịch toàn bộ trước thì mất thời gian khởi động. HotSpot kết hợp cả hai — **Tiered Compilation**:

```
Level 0: Interpreter (thu thập profiling)
   │ method được gọi nhiều
   ▼
Level 1-3: C1 compiler (biên dịch nhanh, tối ưu nhẹ)
   │ vẫn rất nóng
   ▼
Level 4: C2 compiler (tối ưu mạnh: inlining, escape analysis, loop unrolling...)
```

Một số tối ưu nổi bật:
- **Method inlining:** chèn thân method nhỏ vào nơi gọi.
- **Escape analysis:** object không "thoát" khỏi method có thể không cần cấp phát trên heap.
- **Dead code elimination**, **loop unrolling**.

Hệ quả thực tế: code Java thường chạy chậm lúc mới khởi động rồi nhanh dần (*warm-up*). Khi benchmark, hãy dùng **JMH** thay vì tự đo bằng `System.nanoTime()` một vòng lặp.

```bash
java -XX:+PrintCompilation Hello   # in ra các method được JIT biên dịch
```

---

### JRE — Java Runtime Environment

**Là gì:** `JRE = JVM + Java Class Library` (các package `java.lang`, `java.util`, `java.io`, `java.net`, `java.time`...) + file cấu hình cần để **chạy** chương trình Java.

**Khi nào dùng:** Máy chỉ cần chạy ứng dụng, không phát triển.

> 📌 Từ **Java 11**, Oracle/OpenJDK **không còn phát hành JRE riêng**. Thay vào đó dùng `jlink` để tạo runtime tùy biến chỉ chứa các module cần thiết (nhỏ gọn, hợp với Docker). Một số nhà phân phối (Eclipse Temurin...) vẫn cung cấp gói "JRE" tiện lợi.

```bash
# Tạo runtime tối giản chỉ chứa java.base (+ module bạn cần)
jlink --add-modules java.base --output my-runtime
./my-runtime/bin/java -version
java --list-modules     # liệt kê module có trong runtime hiện tại
```

---

### JDK — Java Development Kit

**Là gì:** `JDK = JRE + công cụ phát triển`. Đây là thứ lập trình viên cài đặt.

| Công cụ | Chức năng | Ví dụ |
|---------|-----------|-------|
| `javac` | Biên dịch `.java` → `.class` | `javac -d out src/com/app/Main.java` |
| `java` | Khởi chạy JVM | `java -cp out com.app.Main` |
| `jar` | Đóng gói `.class` thành file `.jar` | `jar --create --file app.jar --main-class com.app.Main -C out .` |
| `jshell` | REPL thử code nhanh (Java 9+) | `jshell` |
| `javadoc` | Sinh tài liệu HTML từ comment | `javadoc -d docs src/...` |
| `javap` | Disassemble bytecode | `javap -c -p Main` |
| `jcmd`, `jstack`, `jmap` | Chẩn đoán JVM đang chạy | `jcmd <pid> GC.heap_info` |
| `jlink` | Tạo runtime tùy biến | xem trên |

Quy trình build-run thủ công:

```bash
mkdir -p out
javac -d out src/com/app/Main.java
jar --create --file app.jar --main-class com.app.Main -C out .
java -jar app.jar
```

Ví dụ `jshell`:

```
$ jshell
jshell> var list = java.util.List.of(3, 1, 2)
list ==> [3, 1, 2]
jshell> list.stream().sorted().toList()
$2 ==> [1, 2, 3]
jshell> /exit
```

**Phiên bản LTS:** 8, 11, 17, **21**, 25. Tài liệu này dùng **Java 21**. Các bản phân phối OpenJDK phổ biến: Oracle OpenJDK, Eclipse Temurin, Amazon Corretto, Azul Zulu.

---

## ⚠️ Lỗi thường gặp

1. **Nhầm JDK với JRE:** cài JRE rồi gõ `javac` → "command not found". Cần cài JDK.
2. **`JAVA_HOME`/`PATH` trỏ sai phiên bản:** `java -version` và `javac -version` khác nhau → `UnsupportedClassVersionError` (class biên dịch bằng bản mới hơn JVM đang chạy). Ví dụ: "class file version 65.0" = Java 21.
3. **`ClassNotFoundException` / `NoClassDefFoundError`:** sai classpath hoặc sai tên package. Lưu ý `NoClassDefFoundError` còn xảy ra khi static initializer của class bị lỗi.
4. **Gọi `System.gc()` để "dọn bộ nhớ":** đó chỉ là gợi ý, và có thể gây Full GC không cần thiết.
5. **Memory leak dù có GC:** object vẫn reachable (ví dụ bị giữ trong `static List`, cache không giới hạn, listener không gỡ) thì GC không thu hồi được.
6. **Đệ quy không có điểm dừng** → `StackOverflowError`. Tăng `-Xss` không phải cách sửa.
7. **Benchmark sai** do bỏ qua warm-up của JIT.

---

## 💼 Câu hỏi phỏng vấn

**1. Phân biệt JDK, JRE, JVM?**
<details><summary>Đáp án</summary>

JVM thực thi bytecode. JRE = JVM + thư viện chuẩn để chạy chương trình. JDK = JRE + công cụ phát triển (`javac`, `jar`, `jshell`, `javadoc`...). Quan hệ lồng nhau: JDK ⊃ JRE ⊃ JVM.
</details>

**2. Java là ngôn ngữ biên dịch hay thông dịch?**
<details><summary>Đáp án</summary>

Cả hai. `javac` biên dịch source thành bytecode; JVM vừa thông dịch bytecode vừa dùng JIT biên dịch đoạn code nóng sang mã máy native lúc chạy.
</details>

**3. Parent Delegation Model là gì, tại sao cần?**
<details><summary>Đáp án</summary>

ClassLoader ủy quyền cho ClassLoader cha nạp class trước, chỉ tự nạp khi cha không tìm thấy. Mục đích: bảo mật (không thể thay thế class lõi như `java.lang.String`) và tránh nạp trùng một class nhiều lần.
</details>

**4. Stack và Heap khác nhau thế nào?**
<details><summary>Đáp án</summary>

Stack riêng mỗi thread, chứa frame của method (biến local, tham chiếu), tự giải phóng khi method kết thúc; đầy gây `StackOverflowError`. Heap dùng chung, chứa object/array, được GC quản lý; đầy gây `OutOfMemoryError`.
</details>

**5. Khi nào một object đủ điều kiện bị GC thu hồi?**
<details><summary>Đáp án</summary>

Khi nó không còn reachable từ bất kỳ GC Root nào (biến local của thread đang chạy, static field, JNI ref...). Hai object tham chiếu vòng lẫn nhau nhưng không reachable từ root vẫn bị thu hồi — GC Java không dùng reference counting.
</details>

**6. Minor GC và Major/Full GC khác nhau?**
<details><summary>Đáp án</summary>

Minor GC dọn Young Generation (Eden + Survivor), diễn ra thường xuyên và nhanh. Major GC dọn Old Generation; Full GC dọn toàn heap (và có thể cả Metaspace), thường tốn thời gian hơn và gây pause dài hơn.
</details>

**7. JIT là gì? Tiered compilation hoạt động ra sao?**
<details><summary>Đáp án</summary>

JIT biên dịch bytecode hay chạy thành mã máy lúc runtime. HotSpot bắt đầu bằng interpreter, khi method nóng lên thì biên dịch bằng C1 (nhanh, tối ưu nhẹ, kèm profiling), nếu rất nóng thì biên dịch lại bằng C2 (tối ưu mạnh dựa trên profile).
</details>

**8. PermGen và Metaspace khác nhau?**
<details><summary>Đáp án</summary>

PermGen (≤ Java 7) là vùng cố định trong heap chứa metadata class, dễ `OutOfMemoryError: PermGen space`. Từ Java 8 thay bằng Metaspace nằm ở native memory, tự mở rộng (giới hạn bằng `-XX:MaxMetaspaceSize`).
</details>

**9. GC mặc định của Java 21 là gì?**
<details><summary>Đáp án</summary>

G1 GC (mặc định từ Java 9 trên máy "server-class"). JVM có thể chọn Serial GC khi phát hiện môi trường rất ít tài nguyên (ví dụ 1 CPU, ít RAM).
</details>

---

## 🏋️ Bài tập

### Cơ bản
1. Cài JDK 21, kiểm tra `java -version`, `javac -version`. Viết `Hello.java`, biên dịch bằng `javac`, chạy bằng `java`, sau đó chạy trực tiếp bằng `java Hello.java`.
2. Dùng `jshell` để tính `Math.pow(2, 10)` và tạo một `List.of("a", "b")`.

### Trung bình
1. Tạo project có package `com.demo` với 2 class (`Main`, `Greeter`). Biên dịch vào thư mục `out/`, đóng gói thành `app.jar` có `Main-Class`, chạy bằng `java -jar app.jar`.
2. Dùng `javap -c` xem bytecode của một method có vòng lặp `for`. Tìm lệnh `if_icmpge` / `goto` và giải thích.
3. In ra ClassLoader của: `String`, `java.sql.Connection`, class của bạn.

### Nâng cao
1. Viết chương trình cố tình gây `StackOverflowError` (đệ quy) và `OutOfMemoryError` (thêm `byte[1_000_000]` vào `List` liên tục, chạy với `-Xmx64m`). Bắt lỗi, in ra độ sâu đệ quy đạt được với `-Xss256k` và `-Xss2m`.
2. Chạy một chương trình tạo nhiều object tạm với `-Xlog:gc` lần lượt dùng `-XX:+UseG1GC`, `-XX:+UseParallelGC`, `-XX:+UseZGC`. So sánh số lần GC và thời gian pause.
3. Dùng `jlink` tạo runtime chỉ chứa `java.base`, so sánh dung lượng với JDK đầy đủ.

---

## 🔗 Tài liệu tham khảo

- [The Java Virtual Machine Specification (Java SE 21)](https://docs.oracle.com/javase/specs/jvms/se21/html/index.html)
- [JDK 21 Tool Specifications (javac, java, jar, jshell...)](https://docs.oracle.com/en/java/javase/21/docs/specs/man/index.html)
- [HotSpot Virtual Machine Garbage Collection Tuning Guide (Java 21)](https://docs.oracle.com/en/java/javase/21/gctuning/index.html)
- [dev.java — Learn Java](https://dev.java/learn/)
- [OpenJDK](https://openjdk.org/)
- [Baeldung — Differences Between JDK, JRE, and JVM](https://www.baeldung.com/jvm-vs-jre-vs-jdk)
