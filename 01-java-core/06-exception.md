# Bài 6: Exception — Xử lý ngoại lệ ⭐

> Giai đoạn 1: Java Core · [← Bài trước](05-java-time.md) · [Roadmap](ROADMAP.md) · [Bài sau →](07-collections.md)

## 🎯 Mục tiêu

- Hiểu **cây phân cấp Throwable** và phân biệt **Checked vs Unchecked exception**, `Exception` vs `Error`.
- Dùng đúng **try-catch-finally**, **multi-catch**, và **try-with-resources** để giải phóng tài nguyên.
- Phân biệt **`throw` vs `throws`**.
- Thiết kế **Custom Exception** đúng cách, biết **exception chaining** và các best practice khi xử lý lỗi.

---

## 📚 Lý thuyết

### Exception là gì? Tại sao cần?

**Exception** là một sự kiện bất thường xảy ra trong lúc chạy làm gián đoạn luồng bình thường của chương trình (file không tồn tại, chia cho 0, mất kết nối mạng...). Trong Java, exception là **object** thuộc lớp con của `Throwable`.

**Tại sao dùng exception thay vì mã lỗi (return -1)?**
- Tách **luồng xử lý chính** khỏi **luồng xử lý lỗi** → code dễ đọc.
- Lỗi **không thể bị lặng lẽ bỏ qua** như mã trả về.
- Lỗi được **lan truyền** (propagate) lên call stack đến nơi có đủ ngữ cảnh để xử lý.
- Mang theo thông tin: thông điệp, **stack trace**, nguyên nhân gốc (*cause*).

**Cơ chế lan truyền:**

```
main()            ← nếu không ai catch: JVM in stack trace, thread kết thúc
  └─ placeOrder()      ← có try-catch? → xử lý tại đây
       └─ charge()          ← không catch → ném tiếp lên
            └─ connect()         ← throw new IOException(...)  💥
```

---

### Checked vs Unchecked

**Cây phân cấp:**

```
                       Throwable
                 ┌─────────┴──────────┐
               Error               Exception
       (lỗi nghiêm trọng của JVM)     │
      OutOfMemoryError        ┌───────┴─────────────────────┐
      StackOverflowError   RuntimeException          IOException, SQLException,
                              (UNCHECKED)            InterruptedException, ...
                     NullPointerException                (CHECKED)
                     IllegalArgumentException            FileNotFoundException
                     IllegalStateException
                     ArithmeticException
                     IndexOutOfBoundsException
                     ClassCastException
                     UnsupportedOperationException
```

- **Checked exception:** lớp con của `Exception` nhưng **không** thuộc `RuntimeException`. Compiler **bắt buộc** bạn phải xử lý: hoặc `catch`, hoặc khai báo `throws`. Đại diện cho lỗi **có thể lường trước và có thể phục hồi**, thường do môi trường bên ngoài (file, mạng, DB).
- **Unchecked exception:** `RuntimeException` và lớp con (cùng với `Error`). Compiler **không** bắt buộc xử lý. Thường do **lỗi lập trình** (bug): truy cập null, sai index, đối số không hợp lệ.
- **Error:** sự cố nghiêm trọng ở mức JVM — ứng dụng thường **không nên** catch.

| Tiêu chí | **Checked** | **Unchecked** |
|---|---|---|
| Lớp cha | `Exception` (trừ `RuntimeException`) | `RuntimeException`, `Error` |
| Compiler kiểm tra | ✅ Bắt buộc catch hoặc `throws` | ❌ Không bắt buộc |
| Nguyên nhân thường gặp | Điều kiện bên ngoài: I/O, mạng, DB | Bug trong code, vi phạm hợp đồng API |
| Có thể phục hồi? | Thường có (thử lại, dùng file khác) | Thường nên sửa code thay vì catch |
| Ví dụ | `IOException`, `SQLException`, `InterruptedException` | `NullPointerException`, `IllegalArgumentException` |

```java
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

public class CheckedVsUnchecked {
    // Checked: phải khai báo throws hoặc catch, nếu không -> lỗi biên dịch
    static String readConfig(Path path) throws IOException {
        return Files.readString(path);
    }

    // Unchecked: không cần khai báo
    static int divide(int a, int b) {
        return a / b;                 // b == 0 -> ArithmeticException
    }

    public static void main(String[] args) {
        try {
            readConfig(Path.of("not-exist.properties"));
        } catch (IOException e) {
            System.out.println("Không đọc được config: " + e);
        }

        try {
            divide(10, 0);
        } catch (ArithmeticException e) {
            System.out.println("Lỗi tính toán: " + e.getMessage()); // / by zero
        }

        String s = null;
        // s.length();  // NullPointerException — nên sửa code, không nên catch
        // Java 14+ có "Helpful NPE": Cannot invoke "String.length()" because "s" is null
        System.out.println(s == null ? "s is null" : s.length());
    }
}
```

**Khi nào dùng loại nào cho exception của riêng bạn?**
- Người gọi **có thể làm gì đó hợp lý** để phục hồi → cân nhắc checked.
- Lỗi do **dùng sai API**/vi phạm điều kiện tiên quyết, hoặc người gọi không thể làm gì → unchecked.
- Xu hướng hiện đại (Spring, JPA, lambda/Stream) **ưu tiên unchecked** vì checked exception làm API cồng kềnh và không hợp với lambda.

---

### try-catch-finally

**Cú pháp và luồng chạy:**

```
try {
    // code có thể ném exception
} catch (LoạiCụThể e) {
    // xử lý
} catch (LoạiTổngQuát e) {
    // catch từ CỤ THỂ đến TỔNG QUÁT (ngược lại -> lỗi biên dịch "already been caught")
} finally {
    // LUÔN chạy: dù có exception hay không, dù try có return
}
```

```
         try ──── không lỗi ──────────────────────┐
          │                                       ▼
          └── lỗi ──► catch khớp? ── có ──► catch ──► finally ──► tiếp tục
                           │
                           └── không ──► finally ──► ném exception lên caller
```

```java
public class TryCatchFinallyDemo {
    static int parseAge(String input) {
        try {
            int age = Integer.parseInt(input);
            if (age < 0) {
                throw new IllegalArgumentException("Tuổi không được âm: " + age);
            }
            return age;
        } catch (NumberFormatException e) {
            System.out.println("Không phải số: " + input);
            return -1;
        } finally {
            System.out.println("finally chạy với input=" + input); // luôn in, kể cả khi đã return
        }
    }

    public static void main(String[] args) {
        System.out.println(parseAge("25"));    // finally... rồi 25
        System.out.println(parseAge("abc"));   // Không phải số..., finally..., -1
        try {
            parseAge("-5");                    // finally... rồi exception lan ra ngoài
        } catch (IllegalArgumentException e) {
            System.out.println("Caller xử lý: " + e.getMessage());
        }

        // Multi-catch (Java 7+): các kiểu không được là cha-con của nhau
        try {
            Object o = "text";
            Integer i = (Integer) o;           // ClassCastException
            System.out.println(i);
        } catch (ClassCastException | ArithmeticException e) {
            System.out.println("Multi-catch: " + e.getClass().getSimpleName());
        }
    }
}
```

**Các quy tắc về `finally`:**
- `finally` **không chạy** chỉ khi JVM dừng (`System.exit()`), thread bị kill, hoặc mất điện.
- **Đừng `return` trong `finally`**: nó ghi đè giá trị return của `try` và **nuốt mất exception**.

```java
public class FinallyTrap {
    @SuppressWarnings("finally")
    static int bad() {
        try {
            throw new RuntimeException("Lỗi quan trọng");
        } finally {
            return 0;   // ❌ exception bị nuốt mất, caller không bao giờ biết
        }
    }

    public static void main(String[] args) {
        System.out.println(bad()); // 0
    }
}
```

---

### try-with-resources

**Là gì:** Cú pháp (Java 7+) tự động gọi `close()` cho mọi tài nguyên khai báo trong ngoặc `try (...)` khi khối kết thúc — dù bình thường hay có exception. Tài nguyên phải implement **`AutoCloseable`** (hoặc `Closeable`).

**Tại sao:** Tài nguyên như file, socket, connection DB, `Scanner`... phải được đóng; quên đóng gây **resource leak**. Viết bằng `finally` thủ công dài dòng và dễ sai (đặc biệt khi `close()` cũng ném exception).

```java
import java.io.BufferedReader;
import java.io.IOException;
import java.io.StringReader;

public class TryWithResourcesDemo {
    // Cách cũ: dài dòng, dễ quên null-check, exception từ close() có thể che exception gốc
    static String firstLineOld(String text) throws IOException {
        BufferedReader reader = null;
        try {
            reader = new BufferedReader(new StringReader(text));
            return reader.readLine();
        } finally {
            if (reader != null) {
                reader.close();
            }
        }
    }

    // Cách mới: gọn và an toàn
    static String firstLine(String text) throws IOException {
        try (BufferedReader reader = new BufferedReader(new StringReader(text))) {
            return reader.readLine();
        } // reader.close() tự động được gọi ở đây
    }

    public static void main(String[] args) throws IOException {
        System.out.println(firstLineOld("dòng 1\ndòng 2"));
        System.out.println(firstLine("dòng 1\ndòng 2"));
    }
}
```

**Nhiều tài nguyên, thứ tự đóng & suppressed exception:**

```java
public class ResourceOrderDemo {
    static class Resource implements AutoCloseable {
        private final String name;

        Resource(String name) {
            this.name = name;
            System.out.println("Mở " + name);
        }

        void use() {
            throw new IllegalStateException("Lỗi khi dùng " + name);
        }

        @Override
        public void close() {
            System.out.println("Đóng " + name);
            throw new RuntimeException("Lỗi khi đóng " + name);
        }
    }

    public static void main(String[] args) {
        try (Resource a = new Resource("A");
             Resource b = new Resource("B")) {
            b.use();
        } catch (Exception e) {
            System.out.println("Exception chính: " + e.getMessage());
            for (Throwable s : e.getSuppressed()) {
                System.out.println("  suppressed: " + s.getMessage());
            }
        } finally {
            System.out.println("finally");
        }
    }
}
```

Kết quả:

```
Mở A
Mở B
Đóng B                       ← đóng theo thứ tự NGƯỢC với khi mở
Đóng A
Exception chính: Lỗi khi dùng B
  suppressed: Lỗi khi đóng B  ← exception từ close() không che mất exception gốc
  suppressed: Lỗi khi đóng A
finally                      ← catch/finally chạy SAU khi tài nguyên đã đóng
```

Java 9+: có thể dùng biến **effectively final** đã khai báo bên ngoài:

```java
import java.util.Scanner;

public class Java9Twr {
    public static void main(String[] args) {
        Scanner scanner = new Scanner("42");
        try (scanner) {                   // Java 9+
            System.out.println(scanner.nextInt());
        }
    }
}
```

---

### throw vs throws

| | **`throw`** | **`throws`** |
|---|---|---|
| Là gì | **Câu lệnh** ném một exception object | **Khai báo** trong chữ ký method |
| Vị trí | Trong thân method | Sau danh sách tham số |
| Theo sau bởi | Một **instance**: `throw new X(...)` | Một hoặc nhiều **tên lớp**: `throws A, B` |
| Mục đích | Thực sự phát sinh lỗi | Báo cho caller biết method *có thể* ném exception (bắt buộc với checked) |

```java
import java.io.FileNotFoundException;
import java.io.IOException;
import java.nio.file.Files;
import java.nio.file.Path;

public class ThrowVsThrows {
    // throws: khai báo method có thể ném IOException (checked)
    static String load(String fileName) throws IOException {
        if (fileName == null || fileName.isBlank()) {
            // throw: ném unchecked exception khi đối số không hợp lệ
            throw new IllegalArgumentException("fileName must not be blank");
        }
        Path path = Path.of(fileName);
        if (!Files.exists(path)) {
            throw new FileNotFoundException("Không tìm thấy: " + path.toAbsolutePath());
        }
        return Files.readString(path);
    }

    public static void main(String[] args) {
        try {
            load("data.txt");
        } catch (FileNotFoundException e) {     // cụ thể trước
            System.out.println("File chưa có: " + e.getMessage());
        } catch (IOException e) {               // tổng quát sau
            System.out.println("Lỗi I/O: " + e.getMessage());
        }
    }
}
```

**Rethrow & exception chaining:** khi chuyển exception tầng thấp sang exception tầng cao hơn, **luôn truyền `cause`** để không mất stack trace gốc.

```java
try {
    repository.save(order);
} catch (SQLException e) {
    throw new OrderPersistenceException("Không lưu được order " + order.id(), e); // giữ cause
}
```

---

### Custom Exception

**Là gì:** Lớp exception của riêng bạn, kế thừa `Exception` (checked) hoặc `RuntimeException` (unchecked).

**Tại sao:** Thể hiện lỗi **theo ngôn ngữ nghiệp vụ** (`InsufficientBalanceException` rõ nghĩa hơn `IllegalStateException`), mang thêm dữ liệu (mã lỗi, số tiền thiếu), cho phép caller catch đúng loại lỗi. Trong Spring, thường được map thành HTTP status (404, 409...).

**Khi nào tạo:** Khi exception chuẩn (`IllegalArgumentException`, `IllegalStateException`, `UnsupportedOperationException`...) **không đủ diễn đạt** hoặc caller cần xử lý riêng loại lỗi đó. Đừng tạo custom exception cho mọi thứ.

**Quy ước:**
- Tên kết thúc bằng `Exception`.
- Cung cấp các constructor `(String message)` và `(String message, Throwable cause)`.
- Có thể thêm field bổ sung (immutable).
- Xây dựng một **base exception** cho ứng dụng để dễ xử lý tập trung.

```java
import java.util.HashMap;
import java.util.Map;

public class CustomExceptionDemo {

    // Base exception của ứng dụng (unchecked)
    static class BusinessException extends RuntimeException {
        private final String errorCode;

        BusinessException(String errorCode, String message) {
            super(message);
            this.errorCode = errorCode;
        }

        BusinessException(String errorCode, String message, Throwable cause) {
            super(message, cause);
            this.errorCode = errorCode;
        }

        String getErrorCode() { return errorCode; }
    }

    static class AccountNotFoundException extends BusinessException {
        AccountNotFoundException(String accountId) {
            super("ACC_404", "Không tìm thấy tài khoản: " + accountId);
        }
    }

    static class InsufficientBalanceException extends BusinessException {
        private final long shortfall;

        InsufficientBalanceException(long balance, long requested) {
            super("ACC_402", "Số dư %d không đủ để rút %d".formatted(balance, requested));
            this.shortfall = requested - balance;
        }

        long getShortfall() { return shortfall; }
    }

    // Checked exception: caller có thể phục hồi (ví dụ thử lại)
    static class PaymentGatewayException extends Exception {
        PaymentGatewayException(String message, Throwable cause) {
            super(message, cause);
        }
    }

    static class BankService {
        private final Map<String, Long> balances = new HashMap<>(Map.of("A1", 500L));

        void withdraw(String accountId, long amount) {
            if (amount <= 0) {
                throw new IllegalArgumentException("amount must be > 0");   // exception chuẩn là đủ
            }
            Long balance = balances.get(accountId);
            if (balance == null) {
                throw new AccountNotFoundException(accountId);
            }
            if (balance < amount) {
                throw new InsufficientBalanceException(balance, amount);
            }
            balances.put(accountId, balance - amount);
        }

        void callGateway() throws PaymentGatewayException {
            try {
                throw new java.net.SocketTimeoutException("Read timed out");
            } catch (java.io.IOException e) {
                throw new PaymentGatewayException("Cổng thanh toán không phản hồi", e); // chaining
            }
        }
    }

    public static void main(String[] args) {
        BankService bank = new BankService();

        try {
            bank.withdraw("A1", 800);
        } catch (InsufficientBalanceException e) {
            System.out.println(e.getErrorCode() + ": " + e.getMessage()
                    + " (thiếu " + e.getShortfall() + ")");
        }

        try {
            bank.withdraw("ZZ", 100);
        } catch (BusinessException e) {              // bắt theo base class
            System.out.println(e.getErrorCode() + ": " + e.getMessage());
        }

        try {
            bank.callGateway();
        } catch (PaymentGatewayException e) {
            System.out.println(e.getMessage() + " <- cause: " + e.getCause());
        }
    }
}
```

Kết quả:

```
ACC_402: Số dư 500 không đủ để rút 800 (thiếu 300)
ACC_404: Không tìm thấy tài khoản: ZZ
Cổng thanh toán không phản hồi <- cause: java.net.SocketTimeoutException: Read timed out
```

**Best practices tổng hợp:**

| ✅ Nên | ❌ Không nên |
|---|---|
| Catch exception **cụ thể** | `catch (Exception e)` / `catch (Throwable t)` tràn lan |
| Giữ `cause` khi wrap exception | `throw new MyException(e.getMessage())` (mất stack trace) |
| Log **hoặc** ném lại (một trong hai) | Vừa log vừa ném lại → log trùng lặp nhiều tầng |
| Thông điệp có ngữ cảnh (`id`, giá trị sai) | Thông điệp chung chung `"Error"` |
| Fail fast: kiểm tra đối số ở đầu method | Để lỗi lan sâu rồi mới phát hiện |
| Dùng try-with-resources | Đóng tài nguyên thủ công trong `finally` |
| Dùng exception cho tình huống **bất thường** | Dùng exception để điều khiển luồng bình thường (chậm, khó đọc) |
| Khi catch `InterruptedException`: gọi `Thread.currentThread().interrupt()` | Nuốt `InterruptedException` |

---

## ⚠️ Lỗi thường gặp

1. **Nuốt exception**: `catch (Exception e) {}` — lỗi biến mất, debug cực khó. Ít nhất phải log, hoặc ném lại.
2. **Chỉ `e.printStackTrace()`** trong code production → dùng logger (SLF4J/Logback) để có level, format, nơi lưu.
3. **Catch tổng quát trước, cụ thể sau** → lỗi biên dịch "exception has already been caught".
4. **Mất cause khi wrap**: `throw new ServiceException("failed")` bên trong catch mà không truyền `e`.
5. **`return` hoặc `throw` trong `finally`** → nuốt exception gốc.
6. **Catch `NullPointerException`** thay vì kiểm tra null / dùng `Objects.requireNonNull` / `Optional`.
7. **Quên đóng tài nguyên** (`Connection`, `InputStream`) → leak; luôn dùng try-with-resources.
8. **Khai báo `throws Exception`** cho mọi method → caller không biết thực sự cần xử lý lỗi gì.
9. **Nghĩ unchecked exception không cần ghi tài liệu** → vẫn nên mô tả bằng Javadoc `@throws IllegalArgumentException if ...`.
10. **Catch `Error` (như `OutOfMemoryError`) để "cứu"** ứng dụng → trạng thái JVM đã không đáng tin cậy.

---

## 💼 Câu hỏi phỏng vấn

**1. Checked và Unchecked exception khác nhau thế nào? Cho ví dụ.**
<details><summary>Đáp án</summary>

Checked (lớp con `Exception` trừ `RuntimeException`) bị compiler bắt buộc phải catch hoặc khai báo `throws`, đại diện cho lỗi bên ngoài có thể phục hồi: `IOException`, `SQLException`. Unchecked (`RuntimeException` và lớp con) không bắt buộc, thường do bug: `NullPointerException`, `IllegalArgumentException`.
</details>

**2. `Exception` và `Error` khác nhau?**
<details><summary>Đáp án</summary>

Cả hai kế thừa `Throwable`. `Exception` là tình huống ứng dụng có thể xử lý. `Error` là sự cố nghiêm trọng của JVM/môi trường (`OutOfMemoryError`, `StackOverflowError`) mà ứng dụng thường không nên catch.
</details>

**3. `finally` có luôn chạy không?**
<details><summary>Đáp án</summary>

Gần như luôn chạy, kể cả khi `try`/`catch` có `return` hoặc ném exception. Không chạy khi gọi `System.exit()`, JVM crash, thread bị kill, hoặc máy tắt đột ngột.
</details>

**4. Nếu cả `try` và `finally` đều `return` thì giá trị nào được trả về?**
<details><summary>Đáp án</summary>

Giá trị của `finally` — nó ghi đè `try` và nuốt luôn exception nếu có. Đây là anti-pattern; compiler/IDE sẽ cảnh báo.
</details>

**5. `throw` vs `throws`?**
<details><summary>Đáp án</summary>

`throw` là câu lệnh ném một exception instance trong thân method. `throws` là phần khai báo trong chữ ký method, liệt kê các loại exception mà method có thể ném ra cho caller xử lý.
</details>

**6. Try-with-resources hoạt động thế nào? Suppressed exception là gì?**
<details><summary>Đáp án</summary>

Tài nguyên khai báo trong `try(...)` phải implement `AutoCloseable` và được tự động `close()` theo thứ tự ngược khi khối kết thúc. Nếu cả thân `try` và `close()` đều ném exception, exception từ thân là exception chính, exception từ `close()` được gắn vào qua `addSuppressed` và lấy ra bằng `getSuppressed()`.
</details>

**7. Khi override method, quy tắc về exception là gì?**
<details><summary>Đáp án</summary>

Method override không được khai báo checked exception mới hoặc rộng hơn method cha. Có thể khai báo ít hơn, hẹp hơn (lớp con), hoặc không khai báo. Unchecked exception thì không bị giới hạn.
</details>

**8. Khi nào nên tạo custom exception checked, khi nào unchecked?**
<details><summary>Đáp án</summary>

Checked khi caller có thể và nên phục hồi một cách hợp lý (thử lại, chọn phương án khác). Unchecked khi lỗi do vi phạm điều kiện/bug, hoặc lỗi nghiệp vụ được xử lý tập trung ở tầng cao (ví dụ `@ControllerAdvice` trong Spring). Thực tế hiện nay đa số ưu tiên unchecked.
</details>

**9. Exception chaining là gì? Tại sao quan trọng?**
<details><summary>Đáp án</summary>

Là việc bọc exception gốc làm `cause` của exception mới (`new XException(msg, e)`), giúp trừu tượng hóa lỗi theo tầng mà vẫn giữ stack trace gốc ("Caused by: ...") để debug.
</details>

**10. `ClassNotFoundException` và `NoClassDefFoundError` khác nhau?**
<details><summary>Đáp án</summary>

`ClassNotFoundException` là checked exception khi nạp class động bằng tên (`Class.forName`) nhưng không tìm thấy. `NoClassDefFoundError` là Error khi class có lúc biên dịch nhưng không tìm thấy (hoặc khởi tạo thất bại) lúc chạy.
</details>

---

## 🏋️ Bài tập

### Cơ bản
1. Viết chương trình đọc hai số từ `Scanner`, chia số thứ nhất cho số thứ hai. Xử lý `InputMismatchException` (nhập không phải số) và `ArithmeticException` (chia cho 0), dùng try-with-resources cho `Scanner`.
2. Viết `int safeParse(String s, int defaultValue)` trả về giá trị mặc định khi chuỗi không phải số.
3. Viết đoạn code chứng minh `finally` vẫn chạy khi `try` có `return`.

### Trung bình
1. Tạo custom exception `InvalidAgeException` (checked) và `UserNotFoundException` (unchecked). Viết `UserService` với `register(String name, int age)` và `findById(long id)` sử dụng chúng. Viết `main` xử lý từng trường hợp.
2. Tạo class `Timer implements AutoCloseable` in ra thời gian chạy của khối code khi đóng. Dùng nó trong try-with-resources.
3. Đọc một file CSV từng dòng (try-with-resources + `Files.newBufferedReader`); dòng nào sai định dạng thì ghi vào danh sách lỗi (số dòng + lý do) và tiếp tục xử lý các dòng khác.

### Nâng cao
1. Thiết kế hệ thống exception cho một ứng dụng đặt vé: base `BookingException` với `errorCode`, các lớp con (`SeatUnavailableException`, `PaymentFailedException`...). Viết `GlobalExceptionHandler` giả lập ánh xạ exception → mã HTTP và JSON response (dùng Text Block).
2. Viết hàm `retry(Callable<T> task, int maxAttempts, Duration delay)` thử lại khi gặp `IOException`, ném exception cuối cùng kèm các lần thất bại trước đó dưới dạng **suppressed**.
3. Viết `ResourceOrderDemo` của riêng bạn với 3 tài nguyên, trong đó constructor của tài nguyên thứ 3 ném exception. Quan sát và giải thích tài nguyên nào được đóng.

---

## 🔗 Tài liệu tham khảo

- [The Java Tutorials — Exceptions](https://docs.oracle.com/javase/tutorial/essential/exceptions/index.html)
- [The Java Tutorials — The try-with-resources Statement](https://docs.oracle.com/javase/tutorial/essential/exceptions/tryResourceClose.html)
- [Java Language Specification (SE 21) — Chapter 11: Exceptions](https://docs.oracle.com/javase/specs/jls/se21/html/jls-11.html)
- [Java SE 21 API — java.lang.Throwable](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Throwable.html)
- [dev.java — Exceptions](https://dev.java/learn/exceptions/)
- [Baeldung — Checked and Unchecked Exceptions in Java](https://www.baeldung.com/java-checked-unchecked-exceptions)
