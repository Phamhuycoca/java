# Bài 12: Virtual Thread ⭐

> Giai đoạn 1: Java Core · [← Bài trước](11-file-io.md) · [Roadmap](ROADMAP.md) · [Bài sau →](../02-spring-boot/ROADMAP.md)

> 🏆 **Bài cuối giai đoạn 1.** Sau bài này bạn đã sẵn sàng chuyển sang **Giai đoạn 2: Spring Boot** — nơi virtual thread có thể bật chỉ bằng một dòng cấu hình.

## 🎯 Mục tiêu

- Ôn nhanh nền tảng đa luồng: `Thread`, `Runnable`, `Callable`, `ExecutorService`, `Future`, race condition.
- Hiểu **Platform Thread** vs **Virtual Thread** (Project Loom, chính thức từ **Java 21 — JEP 444**).
- Tạo virtual thread bằng `Thread.ofVirtual()`, `Thread.startVirtualThread()`, `Executors.newVirtualThreadPerTaskExecutor()`.
- Biết khi nào virtual thread mang lại lợi ích (I/O-bound) và khi nào không (CPU-bound).
- Hiểu **pinning** và việc **JDK 24 (JEP 491)** đã khắc phục pinning với `synchronized`.
- Làm quen **Structured Concurrency** (`StructuredTaskScope`) — **preview API**.

## 📚 Lý thuyết

### Ôn nhanh: Thread & ExecutorService cơ bản

**Thread** là đơn vị thực thi độc lập trong một process; các thread chia sẻ heap nhưng mỗi thread có stack riêng.

```java
public class ThreadBasics {
    public static void main(String[] args) throws InterruptedException {
        Runnable task = () -> System.out.println("Hello from " + Thread.currentThread().getName());

        Thread t1 = new Thread(task, "worker-1");
        t1.start();          // ✅ tạo thread mới rồi chạy run() trên thread đó
        // t1.run();         // ❌ chỉ gọi method bình thường trên thread hiện tại
        t1.join();           // chờ t1 kết thúc

        System.out.println("Main done");
    }
}
```

**Race condition** — nhiều thread cùng sửa dữ liệu chung:

```java
import java.util.concurrent.atomic.AtomicInteger;

public class RaceDemo {
    static int unsafeCount = 0;
    static final AtomicInteger safeCount = new AtomicInteger();
    static int syncCount = 0;
    static final Object LOCK = new Object();

    public static void main(String[] args) throws InterruptedException {
        Runnable work = () -> {
            for (int i = 0; i < 100_000; i++) {
                unsafeCount++;                 // đọc-sửa-ghi: KHÔNG atomic
                safeCount.incrementAndGet();   // atomic (CAS)
                synchronized (LOCK) { syncCount++; } // loại trừ lẫn nhau
            }
        };
        Thread a = new Thread(work), b = new Thread(work);
        a.start(); b.start();
        a.join();  b.join();
        System.out.println(unsafeCount + " / " + safeCount.get() + " / " + syncCount);
        // ví dụ: 137512 / 200000 / 200000
    }
}
```

**ExecutorService** — không tự `new Thread` cho mỗi việc, mà giao việc cho **thread pool** quản lý:

```java
import java.util.*;
import java.util.concurrent.*;

public class ExecutorBasics {
    public static void main(String[] args) throws Exception {
        // ExecutorService là AutoCloseable từ Java 19: close() = shutdown + chờ task xong
        try (ExecutorService pool = Executors.newFixedThreadPool(4)) {

            // Callable trả về kết quả; submit trả về Future
            Future<Integer> f = pool.submit(() -> {
                Thread.sleep(200);
                return 42;
            });
            System.out.println("Result = " + f.get());       // get() chặn đến khi có kết quả

            // invokeAll: chạy nhiều task, chờ tất cả
            List<Callable<String>> tasks = List.of(
                    () -> "A from " + Thread.currentThread().getName(),
                    () -> "B from " + Thread.currentThread().getName());
            for (Future<String> r : pool.invokeAll(tasks)) {
                System.out.println(r.get());
            }

            // Timeout
            Future<String> slow = pool.submit(() -> { Thread.sleep(5_000); return "late"; });
            try {
                slow.get(500, TimeUnit.MILLISECONDS);
            } catch (TimeoutException e) {
                slow.cancel(true);                            // gửi interrupt
                System.out.println("Timed out, cancelled");
            }
        }

        // CompletableFuture: kết hợp bất đồng bộ kiểu pipeline
        CompletableFuture<String> cf = CompletableFuture
                .supplyAsync(() -> "user-1")
                .thenApply(id -> id + ":profile")
                .exceptionally(ex -> "fallback");
        System.out.println(cf.join());                        // user-1:profile
    }
}
```

| Loại pool | Đặc điểm | Dùng khi |
|---|---|---|
| `newFixedThreadPool(n)` | n thread cố định, hàng đợi không giới hạn | CPU-bound, giới hạn tài nguyên |
| `newCachedThreadPool()` | Tạo thread mới khi cần, tái sử dụng thread rảnh | Nhiều task ngắn |
| `newSingleThreadExecutor()` | 1 thread, task chạy tuần tự | Cần thứ tự |
| `newScheduledThreadPool(n)` | Chạy định kỳ / trì hoãn | Cron, retry |
| `newVirtualThreadPerTaskExecutor()` | **Mỗi task một virtual thread** (Java 21) | I/O-bound, concurrency cao |

### Platform Thread vs Virtual Thread

**Platform thread** (thread "truyền thống"): mỗi `java.lang.Thread` là **lớp bọc mỏng quanh 1 OS thread** (tỉ lệ 1:1).
- Tạo tốn kém (stack thường ~1 MB được dự trữ, system call), chuyển ngữ cảnh do OS thực hiện.
- Thực tế chỉ tạo được **vài nghìn** thread.

**Vấn đề:** Mô hình **thread-per-request** (mỗi request HTTP một thread) rất dễ viết, nhưng khi request chờ I/O (DB, HTTP call) thì thread đắt đỏ **ngồi chờ không làm gì**. Server hết thread trước khi hết CPU. Giải pháp cũ: lập trình reactive/async (`CompletableFuture`, WebFlux) — hiệu quả nhưng khó viết, khó debug.

**Virtual thread** (Java 21, JEP 444): thread **nhẹ do JVM quản lý**, không gắn cố định với OS thread.
- Rất rẻ: stack lưu trên heap, co giãn theo nhu cầu (vài trăm byte – vài KB) → tạo được **hàng triệu**.
- JVM **mount** virtual thread lên một **carrier thread** (platform thread trong một `ForkJoinPool` riêng, mặc định số carrier ≈ số CPU core).
- Khi virtual thread **chặn ở I/O** (socket, `sleep`, `BlockingQueue`, `ReentrantLock`...), JVM **unmount** nó (lưu stack vào heap) và giải phóng carrier cho virtual thread khác.

```
           Virtual threads (hàng triệu, trên heap)
   VT1   VT2   VT3   VT4   VT5   VT6   ...   VT1_000_000
    │     │     ╎     │     ╎     ╎
    ▼     ▼           ▼                  mount / unmount do JVM scheduler
 ┌──────┬──────┬──────┬──────┐
 │ CT1  │ CT2  │ CT3  │ CT4  │   Carrier threads (ForkJoinPool, ≈ số core)
 └──┬───┴──┬───┴──┬───┴──┬───┘
    ▼      ▼      ▼      ▼
 ┌──────┬──────┬──────┬──────┐
 │ OS 1 │ OS 2 │ OS 3 │ OS 4 │   OS threads → CPU cores
 └──────┴──────┴──────┴──────┘

 VT3 gọi socket.read() → bị unmount, stack lưu vào heap → CT rảnh chạy VT khác
 Dữ liệu về → VT3 được mount lại (có thể trên carrier khác) và chạy tiếp
```

| Tiêu chí | Platform Thread | Virtual Thread |
|---|---|---|
| Ánh xạ | 1:1 với OS thread | M:N (nhiều VT trên ít carrier) |
| Quản lý bởi | Hệ điều hành | JVM |
| Chi phí tạo | Cao (~1 MB stack dự trữ) | Rất thấp (stack trên heap, co giãn) |
| Số lượng thực tế | Vài nghìn | Hàng triệu |
| Khi chặn I/O | Giữ OS thread | Unmount, giải phóng carrier |
| Pool hóa | Nên dùng pool | **Không** pool — tạo mới cho mỗi task |
| Daemon | Tùy chọn | Luôn là daemon |
| Priority | Đặt được | Cố định `NORM_PRIORITY` |
| Phù hợp | CPU-bound, task dài | **I/O-bound**, nhiều task đồng thời |

> 💡 Virtual thread **không làm code chạy nhanh hơn**. Nó tăng **throughput** (số tác vụ đồng thời) cho ứng dụng chờ I/O nhiều. Với tác vụ thuần CPU, không có lợi ích.

### Thread.ofVirtual() — tạo virtual thread

Java 21 thêm **Thread.Builder** API: `Thread.ofPlatform()` và `Thread.ofVirtual()`.

```java
import java.util.concurrent.ThreadFactory;

public class CreateVirtualThread {
    public static void main(String[] args) throws InterruptedException {
        // 1. Cách ngắn nhất
        Thread vt1 = Thread.startVirtualThread(() ->
                System.out.println("VT1: " + Thread.currentThread()));

        // 2. Builder: đặt tên, start ngay
        Thread vt2 = Thread.ofVirtual()
                .name("order-worker")
                .start(() -> System.out.println("VT2 isVirtual = " + Thread.currentThread().isVirtual()));

        // 3. Tạo nhưng chưa chạy
        Thread vt3 = Thread.ofVirtual().unstarted(() -> System.out.println("VT3 running"));
        vt3.start();

        // 4. ThreadFactory với tên đánh số tự động: task-0, task-1, ...
        ThreadFactory factory = Thread.ofVirtual().name("task-", 0).factory();
        Thread vt4 = factory.newThread(() -> System.out.println(Thread.currentThread().getName()));
        vt4.start();

        // So sánh: platform thread qua builder
        Thread pt = Thread.ofPlatform().name("platform-1").start(() ->
                System.out.println("Platform isVirtual = " + Thread.currentThread().isVirtual()));

        for (Thread t : new Thread[]{vt1, vt2, vt3, vt4, pt}) t.join(); // VT là daemon → phải join
    }
}
```

Output mẫu của `VT1`: `VirtualThread[#21]/runnable@ForkJoinPool-1-worker-1` — thấy rõ virtual thread đang chạy trên carrier `ForkJoinPool-1-worker-1`.

### Executors.newVirtualThreadPerTaskExecutor()

**Là gì?** `ExecutorService` tạo **một virtual thread mới cho mỗi task** được submit. Đây là cách được khuyến nghị để chuyển code dùng `ExecutorService` sang virtual thread — chỉ đổi một dòng.

```java
import java.time.*;
import java.util.concurrent.*;
import java.util.stream.IntStream;

public class VirtualExecutorDemo {
    public static void main(String[] args) {
        int tasks = 10_000;

        Instant start = Instant.now();
        try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {
            IntStream.range(0, tasks).forEach(i ->
                    executor.submit(() -> {
                        Thread.sleep(Duration.ofSeconds(1));   // giả lập I/O 1 giây
                        return i;
                    }));
        } // close() chờ tất cả task hoàn thành
        System.out.println("Virtual: " + Duration.between(start, Instant.now()).toMillis() + " ms");
        // ≈ 1000–1500 ms: 10.000 task chờ đồng thời

        start = Instant.now();
        try (ExecutorService executor = Executors.newFixedThreadPool(200)) {
            IntStream.range(0, tasks).forEach(i ->
                    executor.submit(() -> {
                        Thread.sleep(Duration.ofSeconds(1));
                        return i;
                    }));
        }
        System.out.println("Fixed(200): " + Duration.between(start, Instant.now()).toMillis() + " ms");
        // ≈ 50.000 ms: chỉ 200 task chạy cùng lúc (10.000 / 200 × 1 s)
    }
}
```

**Ví dụ thực tế:** gọi song song nhiều "dịch vụ" rồi gom kết quả — code **tuần tự, dễ đọc**, không callback:

```java
import java.time.Duration;
import java.util.*;
import java.util.concurrent.*;

public class FanOutDemo {
    static String callService(String name, long ms) throws InterruptedException {
        Thread.sleep(Duration.ofMillis(ms));                // giả lập HTTP/DB call
        return name + "-ok";
    }

    public static void main(String[] args) throws Exception {
        long t0 = System.currentTimeMillis();
        try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
            Future<String> user    = executor.submit(() -> callService("user", 300));
            Future<String> orders  = executor.submit(() -> callService("orders", 500));
            Future<String> payment = executor.submit(() -> callService("payment", 400));
            System.out.println(List.of(user.get(), orders.get(), payment.get()));
        }
        System.out.println("Took ~" + (System.currentTimeMillis() - t0) + " ms"); // ~500 ms, không phải 1200
    }
}
```

**Giới hạn concurrency** với tài nguyên bên ngoài (vd DB chỉ cho 20 kết nối): **không** dùng pool để giới hạn mà dùng **`Semaphore`**:

```java
import java.util.concurrent.*;

public class LimitConcurrency {
    static final Semaphore DB_PERMITS = new Semaphore(20);

    static String queryDb(int id) throws InterruptedException {
        DB_PERMITS.acquire();
        try {
            Thread.sleep(100);                  // giả lập query
            return "row-" + id;
        } finally {
            DB_PERMITS.release();
        }
    }

    public static void main(String[] args) {
        try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
            for (int i = 0; i < 1_000; i++) {
                int id = i;
                executor.submit(() -> queryDb(id));
            }
        }
        System.out.println("Done");
    }
}
```

**Trong Spring Boot 3.2+** (giai đoạn 2): chỉ cần `spring.threads.virtual.enabled=true` để Tomcat và các executor dùng virtual thread.

### Pinning — khi virtual thread không unmount được

**Là gì?** Virtual thread bị **"ghim" (pinned)** vào carrier: khi nó chặn, JVM **không thể unmount**, nên carrier (và OS thread) bị chặn theo. Nếu nhiều VT bị pin cùng lúc, toàn bộ carrier bị chiếm → mất lợi ích của virtual thread, thậm chí deadlock.

**Nguyên nhân (Java 21 – 23):**
1. Chặn (I/O, `sleep`, `wait()`) **bên trong khối/method `synchronized`**.
2. Đang chạy **native method** hoặc foreign function (vẫn còn pin ở mọi phiên bản).

```java
public class PinningDemo {
    private final Object lock = new Object();

    void pinnedOnJdk21() throws InterruptedException {
        synchronized (lock) {
            Thread.sleep(100);   // JDK 21–23: VT bị pin, carrier bị chặn 100 ms
        }
    }
}
```

**Cách khắc phục trên JDK 21:** thay `synchronized` bao quanh thao tác chặn lâu bằng **`ReentrantLock`**:

```java
import java.util.concurrent.locks.ReentrantLock;

public class NoPinningDemo {
    private final ReentrantLock lock = new ReentrantLock();

    void notPinned() throws InterruptedException {
        lock.lock();
        try {
            Thread.sleep(100);   // VT unmount bình thường
        } finally {
            lock.unlock();
        }
    }
}
```

**Phát hiện pinning (JDK 21):**
- Cờ `-Djdk.tracePinnedThreads=full` (hoặc `short`) in stack trace khi VT chặn lúc bị pin. *(Cờ này đã bị gỡ bỏ từ JDK 24.)*
- JDK Flight Recorder: event **`jdk.VirtualThreadPinned`** (mặc định bật khi chặn lâu hơn 20 ms).

**JDK 24 — JEP 491 "Synchronize Virtual Threads without Pinning":** JVM được sửa để virtual thread có thể **unmount ngay cả khi đang giữ monitor** của `synchronized` hoặc chờ trong `Object.wait()`. Từ JDK 24 trở đi, **không cần** thay `synchronized` bằng `ReentrantLock` chỉ vì lý do pinning. Pinning **vẫn còn** với native method / FFM call và một số trường hợp hiếm (vd class initializer).

| | JDK 21–23 | JDK 24+ |
|---|---|---|
| Chặn trong `synchronized` | **Pin** carrier | Không pin (JEP 491) |
| `Object.wait()` | Pin | Không pin |
| `ReentrantLock` | Không pin | Không pin |
| Native method / FFM | Pin | Pin |

### Những lưu ý khác khi dùng virtual thread

- **Đừng pool virtual thread.** Chúng rẻ, hãy tạo mới cho mỗi task. Pool chỉ dành cho tài nguyên đắt đỏ.
- **Cẩn thận `ThreadLocal`**: mỗi VT có bản sao riêng; với hàng triệu VT, cache đối tượng nặng trong `ThreadLocal` sẽ tốn bộ nhớ khủng khiếp. Java đang phát triển **`ScopedValue`** để thay thế (preview ở Java 21).
- **CPU-bound** (mã hóa, nén, xử lý ảnh) → dùng platform thread pool cỡ số core hoặc parallel stream; virtual thread không giúp gì.
- Thư viện cũ dùng `synchronized` quanh I/O (một số JDBC driver cũ) có thể gây pinning trên JDK 21 → nâng cấp driver hoặc JDK.

### Structured Concurrency (preview)

> ⚠️ **Preview API.** `StructuredTaskScope` (package `java.util.concurrent`) là **preview** ở Java 21 (JEP 453) và tiếp tục preview qua các bản JDK 22, 23, 24, 25... **API thay đổi giữa các phiên bản** — đặc biệt **JDK 25 (JEP 505) đã thiết kế lại**: dùng factory `StructuredTaskScope.open(...)` và `Joiner` thay cho các subclass `ShutdownOnFailure`/`ShutdownOnSuccess`. Code dưới đây viết cho **JDK 21** và **không** biên dịch được trên JDK 25. Phải bật cờ preview:
>
> ```bash
> javac --release 21 --enable-preview StructuredDemo.java
> java --enable-preview StructuredDemo
> # hoặc chạy trực tiếp source file:
> java --enable-preview --source 21 StructuredDemo.java
> ```

**Là gì?** Mô hình coi **một nhóm subtask chạy đồng thời như một đơn vị công việc**: các subtask được fork trong một scope và **phải kết thúc trước khi scope đóng** — giống như khối lệnh có cấu trúc trong lập trình tuần tự.

**Tại sao?** Với `ExecutorService` + `Future` thông thường:
- Nếu `user` lỗi, `orders` vẫn tiếp tục chạy vô ích (rò rỉ thread / lãng phí).
- Nếu thread cha bị interrupt, các subtask không tự bị hủy.
- Quan hệ cha–con không hiện rõ trong thread dump.

Structured concurrency giải quyết: **một subtask lỗi → hủy các subtask còn lại**, **cha bị hủy → con bị hủy**, vòng đời rõ ràng.

```
 handle() ─┬─ fork ─► findUser()    ──✔──┐
           ├─ fork ─► fetchOrder()  ──✘──┤ lỗi → shutdown → hủy các subtask còn chạy
           │                             ▼
           └──────── join() ── throwIfFailed() → ném ExecutionException
                 (scope đóng: đảm bảo không còn subtask nào chạy)
```

```java
// Java 21 + --enable-preview
import java.util.concurrent.ExecutionException;
import java.util.concurrent.StructuredTaskScope;
import java.util.concurrent.StructuredTaskScope.Subtask;

public class StructuredDemo {

    record Response(String user, String order) {}

    static String findUser() throws InterruptedException {
        Thread.sleep(300);
        return "user-1";
    }

    static String fetchOrder() throws InterruptedException {
        Thread.sleep(500);
        return "order-99";
    }

    static Response handle() throws InterruptedException, ExecutionException {
        // ShutdownOnFailure: một subtask lỗi → hủy các subtask còn lại
        try (var scope = new StructuredTaskScope.ShutdownOnFailure()) {
            Subtask<String> user  = scope.fork(StructuredDemo::findUser);   // mỗi fork = 1 virtual thread
            Subtask<String> order = scope.fork(StructuredDemo::fetchOrder);

            scope.join()            // chờ tất cả (hoặc đến khi có lỗi)
                 .throwIfFailed();  // ném ExecutionException nếu có subtask lỗi

            return new Response(user.get(), order.get());
        }
    }

    // ShutdownOnSuccess: lấy kết quả đầu tiên thành công, hủy phần còn lại
    static String fastestMirror() throws InterruptedException, ExecutionException {
        try (var scope = new StructuredTaskScope.ShutdownOnSuccess<String>()) {
            scope.fork(() -> { Thread.sleep(400); return "mirror-A"; });
            scope.fork(() -> { Thread.sleep(150); return "mirror-B"; });
            scope.join();
            return scope.result();  // "mirror-B"
        }
    }

    public static void main(String[] args) throws Exception {
        System.out.println(handle());          // Response[user=user-1, order=order-99]
        System.out.println(fastestMirror());   // mirror-B
    }
}
```

Trên **JDK 25+**, ý tưởng tương tự được viết dạng `try (var scope = StructuredTaskScope.open()) { ... scope.join(); }` với chính sách xử lý kết quả do `StructuredTaskScope.Joiner` quyết định. Luôn đối chiếu **Javadoc của đúng phiên bản JDK** bạn đang dùng.

**Khi nào dùng?** Khi một request cần gọi song song nhiều nguồn và kết quả phụ thuộc lẫn nhau (fan-out / fan-in). Trong production trên JDK 21 LTS, cân nhắc kỹ vì preview API có thể đổi; phương án ổn định là `newVirtualThreadPerTaskExecutor()` + `Future` hoặc `CompletableFuture`.

## ⚠️ Lỗi thường gặp

1. **Gọi `run()` thay vì `start()`** → code chạy trên thread hiện tại, không có thread mới.
2. **Pool hóa virtual thread** (vd `newFixedThreadPool(100, Thread.ofVirtual().factory())`) để giới hạn concurrency → mất ý nghĩa. Dùng `Semaphore`.
3. **Kỳ vọng virtual thread làm tác vụ CPU-bound nhanh hơn** → không; số carrier vẫn bằng số core.
4. **Chặn I/O trong `synchronized` trên JDK 21–23** → pinning, nghẽn carrier. Dùng `ReentrantLock` hoặc nâng lên JDK 24+.
5. **Lạm dụng `ThreadLocal`** để cache đối tượng nặng → bùng nổ bộ nhớ khi có hàng triệu VT.
6. **Quên `join()`/đóng executor** → virtual thread là daemon, chương trình `main` kết thúc thì chúng bị dừng giữa chừng.
7. **Dùng `StructuredTaskScope` mà không `--enable-preview`**, hoặc copy code JDK 21 sang JDK 25 → compile error do API đã đổi.
8. **Race condition vẫn tồn tại** với virtual thread — vẫn cần `Atomic*`, lock, collection thread-safe.
9. **Bỏ qua `InterruptedException`** (catch rồi nuốt) → task không hủy được. Hoặc ném lại, hoặc gọi `Thread.currentThread().interrupt()`.

## 💼 Câu hỏi phỏng vấn

**1. Virtual thread là gì, khác platform thread thế nào?**
<details><summary>Đáp án</summary>

Virtual thread là thread nhẹ do JVM quản lý (Java 21, JEP 444), nhiều VT được lập lịch trên ít carrier thread (M:N). Platform thread ánh xạ 1:1 với OS thread, tốn kém, chỉ tạo được vài nghìn. VT rẻ, tạo được hàng triệu, và tự unmount khi chặn I/O để giải phóng carrier.
</details>

**2. Virtual thread có làm chương trình chạy nhanh hơn không?**
<details><summary>Đáp án</summary>

Không làm từng tác vụ nhanh hơn. Nó tăng throughput cho ứng dụng I/O-bound (nhiều tác vụ chờ đồng thời). Với CPU-bound không có lợi vì số carrier vẫn ≈ số core.
</details>

**3. Có nên dùng thread pool cho virtual thread không?**
<details><summary>Đáp án</summary>

Không. Virtual thread rẻ, nên tạo mới cho mỗi task (`newVirtualThreadPerTaskExecutor`). Muốn giới hạn truy cập tài nguyên (DB, API) thì dùng `Semaphore`.
</details>

**4. Pinning là gì? JDK 24 thay đổi gì?**
<details><summary>Đáp án</summary>

Pinning là khi VT không thể unmount khỏi carrier lúc chặn, khiến carrier bị chặn theo. Trên JDK 21–23 xảy ra khi chặn trong `synchronized`/`Object.wait()` hoặc khi chạy native code. JDK 24 (JEP 491) cho phép VT unmount khi giữ monitor, loại bỏ pinning do `synchronized`; native/FFM vẫn pin. Trên JDK 21 khắc phục bằng `ReentrantLock`, phát hiện bằng `-Djdk.tracePinnedThreads` hoặc JFR event `jdk.VirtualThreadPinned`.
</details>

**5. Carrier thread là gì?**
<details><summary>Đáp án</summary>

Platform thread trong một `ForkJoinPool` riêng của JVM dùng để chạy (mount) virtual thread. Khi VT chặn, stack của nó được lưu vào heap và carrier được dùng cho VT khác.
</details>

**6. Structured Concurrency giải quyết vấn đề gì? Đã dùng được trong production chưa?**
<details><summary>Đáp án</summary>

Coi một nhóm subtask đồng thời là một đơn vị: subtask phải kết thúc trong scope, lỗi một subtask có thể hủy các subtask khác, hủy cha thì hủy con, quan hệ cha–con hiện trong thread dump. `StructuredTaskScope` vẫn là preview API (cần `--enable-preview`) và đã thay đổi giữa các bản JDK (JDK 25 thiết kế lại với `open()` + `Joiner`), nên cần thận trọng khi dùng cho production.
</details>

**7. `ExecutorService.submit()` khác `execute()`?**
<details><summary>Đáp án</summary>

`execute(Runnable)` không trả về gì, exception ném ra thread và do uncaught handler xử lý. `submit()` nhận `Runnable` hoặc `Callable`, trả về `Future`; exception được bọc lại và ném ra dưới dạng `ExecutionException` khi gọi `get()`.
</details>

**8. Khi nào vẫn nên dùng platform thread?**
<details><summary>Đáp án</summary>

Tác vụ CPU-bound dài, cần đặt priority hoặc thread không phải daemon, code gọi native nhiều (bị pin), hoặc khi cần pool kích thước cố định để kiểm soát dùng CPU.
</details>

**9. Làm sao bật virtual thread trong Spring Boot?**
<details><summary>Đáp án</summary>

Spring Boot 3.2+ chạy trên Java 21: đặt `spring.threads.virtual.enabled=true`; embedded Tomcat/Jetty và các task executor sẽ dùng virtual thread.
</details>

## 🏋️ Bài tập

**Cơ bản**
1. Tạo 100.000 virtual thread, mỗi thread `sleep` 1 giây rồi tăng một `AtomicInteger`. Đo thời gian. Thử tương tự với 100.000 platform thread và quan sát (thời gian, bộ nhớ, có thể `OutOfMemoryError: unable to create native thread`).
2. Viết chương trình in `Thread.currentThread()` từ bên trong virtual thread trước và sau một lần `Thread.sleep(10)` nhiều lần — quan sát carrier thread thay đổi.

**Trung bình**
3. Viết "web crawler giả lập": danh sách 1.000 URL, mỗi lần "tải" là `sleep` ngẫu nhiên 100–500 ms. Dùng `newVirtualThreadPerTaskExecutor()` tải tất cả, giới hạn tối đa 50 request đồng thời bằng `Semaphore`. In tổng thời gian.
4. Tái hiện pinning trên JDK 21: 2 phiên bản service — dùng `synchronized` và dùng `ReentrantLock` — mỗi lần gọi chặn 100 ms, chạy 1.000 lần trên virtual thread. Chạy với `-Djdk.tracePinnedThreads=short` và so sánh thời gian. (Nếu có JDK 24+, chạy lại và giải thích kết quả.)

**Nâng cao**
5. Dùng `StructuredTaskScope` (JDK 21, `--enable-preview`) viết `getDashboard(userId)` gọi song song 3 nguồn: profile, orders, recommendations. Nếu profile hoặc orders lỗi → toàn bộ thất bại; recommendations lỗi → trả danh sách rỗng. Thêm timeout tổng 1 giây bằng `joinUntil(Instant)`.
6. Viết echo server TCP đơn giản (`ServerSocket`) theo mô hình thread-per-connection dùng virtual thread. Viết client mở 10.000 kết nối đồng thời để kiểm thử. So sánh với phiên bản dùng `newFixedThreadPool(200)`.

## 🔗 Tài liệu tham khảo

- [JEP 444: Virtual Threads](https://openjdk.org/jeps/444)
- [JEP 453: Structured Concurrency (Preview)](https://openjdk.org/jeps/453)
- [JEP 491: Synchronize Virtual Threads without Pinning](https://openjdk.org/jeps/491)
- [JEP 505: Structured Concurrency (Fifth Preview)](https://openjdk.org/jeps/505)
- [Oracle Java 21 Docs — Virtual Threads](https://docs.oracle.com/en/java/javase/21/core/virtual-threads.html)
- [Java 21 API — Thread.Builder](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Thread.Builder.html)
- [Oracle Tutorial — Concurrency](https://docs.oracle.com/javase/tutorial/essential/concurrency/index.html)
- [dev.java — Virtual Threads](https://dev.java/learn/new-features/virtual-threads/)
- [Baeldung — Virtual Threads vs Platform Threads](https://www.baeldung.com/java-virtual-thread-vs-thread)
