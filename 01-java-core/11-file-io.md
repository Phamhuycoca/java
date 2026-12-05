# Bài 11: File / I/O

> Giai đoạn 1: Java Core · [← Bài trước](10-stream-api.md) · [Roadmap](ROADMAP.md) · [Bài sau →](12-virtual-thread.md)

## 🎯 Mục tiêu

- Phân biệt API cũ `java.io.File` và API hiện đại **NIO.2** (`Path`, `Files`).
- Đọc/ghi file văn bản và nhị phân bằng `Files`, `InputStream/OutputStream`, `Reader/Writer`.
- Hiểu **byte stream** vs **character stream**, **buffering**, **charset (UTF-8)**.
- Luôn đóng tài nguyên đúng cách bằng **try-with-resources**.
- Hiểu **Serialization** (`Serializable`, `transient`, `serialVersionUID`) và rủi ro của nó.

## 📚 Lý thuyết

### Tổng quan I/O trong Java

```
java.io (Java 1.0+)                         java.nio.file (NIO.2, Java 7+)
──────────────────────────────              ──────────────────────────────
File          ← đường dẫn + thao tác FS     Path   ← đường dẫn
                                            Files  ← thao tác FS (static methods)

Byte stream (dữ liệu nhị phân, 8-bit)
  InputStream  ── FileInputStream, BufferedInputStream, ObjectInputStream...
  OutputStream ── FileOutputStream, BufferedOutputStream, ObjectOutputStream...

Character stream (văn bản, có charset)
  Reader ── InputStreamReader, FileReader, BufferedReader, StringReader...
  Writer ── OutputStreamWriter, FileWriter, BufferedWriter, PrintWriter...
```

**Decorator pattern:** các stream bọc lồng nhau để thêm tính năng:

```
 BufferedReader  ──bọc──►  InputStreamReader(UTF-8)  ──bọc──►  FileInputStream
   (đọc theo dòng,            (byte → char)                     (đọc byte từ file)
    có buffer)
```

### File (java.io) — API cũ

**Là gì?** `java.io.File` biểu diễn đường dẫn file/thư mục, có các method kiểm tra và thao tác cơ bản.
**Hạn chế:** nhiều method trả `boolean` thay vì ném exception mô tả lỗi (không biết **vì sao** thất bại), không hỗ trợ symbolic link tốt, metadata hạn chế. Vẫn gặp trong code cũ.

```java
import java.io.File;
import java.io.IOException;

public class FileDemo {
    public static void main(String[] args) throws IOException {
        File dir = new File("data-old");
        if (!dir.exists() && !dir.mkdirs()) {
            System.out.println("Không tạo được thư mục"); // nhưng không biết lý do
        }
        File f = new File(dir, "note.txt");
        System.out.println(f.createNewFile());     // true nếu tạo mới
        System.out.println(f.getAbsolutePath());
        System.out.println(f.isFile() + " " + f.length() + " bytes");

        // Chuyển đổi qua lại với NIO
        java.nio.file.Path p = f.toPath();
        File back = p.toFile();
        System.out.println(back.getName());
    }
}
```

### Path & Files (NIO.2) — nên dùng

**`Path`**: đường dẫn (không nhất thiết tồn tại). Tạo bằng `Path.of(...)` (Java 11+) hoặc `Paths.get(...)`.
**`Files`**: class tiện ích với các method static để đọc, ghi, copy, move, xóa, duyệt thư mục — **ném `IOException` cụ thể** khi lỗi.

```java
import java.nio.file.*;

public class PathDemo {
    public static void main(String[] args) {
        Path p = Path.of("data", "reports", "2024", "sales.csv");
        System.out.println(p);                    // data/reports/2024/sales.csv (Windows dùng \)
        System.out.println(p.getFileName());      // sales.csv
        System.out.println(p.getParent());        // data/reports/2024
        System.out.println(p.getNameCount());     // 4
        System.out.println(p.toAbsolutePath());

        Path base = Path.of("data");
        Path resolved = base.resolve("logs/app.log");       // data/logs/app.log
        Path rel = base.relativize(p);                       // reports/2024/sales.csv
        Path norm = Path.of("data/./reports/../logs").normalize(); // data/logs
        System.out.println(resolved + " | " + rel + " | " + norm);
    }
}
```

**Đọc/ghi file văn bản nhỏ (một dòng code):**

```java
import java.io.IOException;
import java.nio.charset.StandardCharsets;
import java.nio.file.*;
import java.util.List;
import java.util.stream.Stream;

public class FilesDemo {
    public static void main(String[] args) throws IOException {
        Path dir = Path.of("data");
        Files.createDirectories(dir);                 // không lỗi nếu đã tồn tại

        Path file = dir.resolve("hello.txt");
        Files.writeString(file, "Xin chào\nJava NIO\n");       // UTF-8 mặc định (Java 11+)
        Files.writeString(file, "Dòng thêm\n", StandardOpenOption.APPEND);
        Files.write(file, List.of("A", "B"), StandardOpenOption.APPEND);

        String content = Files.readString(file);              // cả file → String
        List<String> lines = Files.readAllLines(file);        // cả file → List
        System.out.println(content);
        System.out.println(lines.size() + " dòng");

        // File lớn: đọc lazy bằng Stream — PHẢI đóng stream
        try (Stream<String> stream = Files.lines(file, StandardCharsets.UTF_8)) {
            long count = stream.filter(l -> l.contains("Java")).count();
            System.out.println("Dòng chứa Java: " + count);
        }

        // Thông tin & thao tác
        System.out.println(Files.exists(file) + " " + Files.size(file) + " bytes");
        Path copy = dir.resolve("hello-copy.txt");
        Files.copy(file, copy, StandardCopyOption.REPLACE_EXISTING);
        Files.move(copy, dir.resolve("hello-moved.txt"), StandardCopyOption.REPLACE_EXISTING);
        Files.deleteIfExists(dir.resolve("hello-moved.txt"));

        // Duyệt thư mục
        try (Stream<Path> entries = Files.list(dir)) {            // 1 cấp
            entries.forEach(System.out::println);
        }
        try (Stream<Path> all = Files.walk(dir)) {                // đệ quy
            all.filter(Files::isRegularFile)
               .filter(x -> x.toString().endsWith(".txt"))
               .forEach(System.out::println);
        }

        // File tạm
        Path tmp = Files.createTempFile("demo-", ".tmp");
        System.out.println("Temp: " + tmp);
        Files.delete(tmp);
    }
}
```

| Tác vụ | `java.io.File` | `java.nio.file.Files` |
|---|---|---|
| Tạo thư mục | `mkdirs()` → boolean | `createDirectories(p)` → ném exception rõ ràng |
| Xóa | `delete()` → boolean | `delete(p)` / `deleteIfExists(p)` |
| Đọc toàn bộ | Phải tự dùng stream | `readString`, `readAllLines`, `readAllBytes` |
| Copy/Move | Không có | `copy`, `move` + option |
| Duyệt cây | `listFiles()` tự đệ quy | `walk`, `find`, `walkFileTree` |
| Metadata | Hạn chế | `getLastModifiedTime`, `readAttributes`, permission... |

**Khi nào dùng gì?** Code mới: **luôn dùng `Path` + `Files`**. File nhỏ: `readString/writeString`. File lớn: `Files.lines`, `Files.newBufferedReader`, hoặc stream có buffer.

### InputStream / OutputStream (byte stream)

**Là gì?** Đọc/ghi **byte thô** — dùng cho dữ liệu nhị phân: ảnh, PDF, zip, dữ liệu mạng.

```java
import java.io.*;
import java.nio.file.*;

public class ByteStreamDemo {
    public static void main(String[] args) throws IOException {
        Path src = Path.of("data", "binary.bin");
        Files.createDirectories(src.getParent());

        // Ghi byte
        try (OutputStream out = new BufferedOutputStream(Files.newOutputStream(src))) {
            for (int i = 0; i < 256; i++) out.write(i);   // write(int) ghi 1 byte thấp
        }

        // Copy thủ công với buffer
        Path dst = Path.of("data", "binary-copy.bin");
        try (InputStream in = Files.newInputStream(src);
             OutputStream out = Files.newOutputStream(dst)) {
            byte[] buffer = new byte[8192];
            int n;
            while ((n = in.read(buffer)) != -1) {         // -1 = hết dữ liệu
                out.write(buffer, 0, n);
            }
        }

        // Cách gọn (Java 9+)
        try (InputStream in = Files.newInputStream(src);
             OutputStream out = Files.newOutputStream(Path.of("data", "binary-copy2.bin"))) {
            long copied = in.transferTo(out);
            System.out.println("Copied " + copied + " bytes"); // 256
        }

        // Ghi/đọc kiểu nguyên thủy
        Path dataFile = Path.of("data", "values.dat");
        try (DataOutputStream dos = new DataOutputStream(
                new BufferedOutputStream(Files.newOutputStream(dataFile)))) {
            dos.writeInt(42);
            dos.writeDouble(3.14);
            dos.writeUTF("hello");
        }
        try (DataInputStream dis = new DataInputStream(
                new BufferedInputStream(Files.newInputStream(dataFile)))) {
            System.out.println(dis.readInt() + " " + dis.readDouble() + " " + dis.readUTF());
        }
    }
}
```

**Vì sao cần buffer?** Mỗi lần `read()`/`write()` 1 byte trên stream thô có thể là một **system call** → rất chậm. `BufferedInputStream/BufferedOutputStream` gom thành khối (mặc định 8 KB).

### Reader / Writer (character stream)

**Là gì?** Đọc/ghi **ký tự** (`char`), tự động mã hóa/giải mã byte ↔ ký tự theo **charset**.
**Tại sao quan trọng?** Tiếng Việt có dấu cần UTF-8. Từ **Java 18 (JEP 400), charset mặc định là UTF-8** trên mọi nền tảng, nhưng vẫn nên **chỉ định tường minh** khi làm việc với dữ liệu từ hệ thống khác.

```java
import java.io.*;
import java.nio.charset.StandardCharsets;
import java.nio.file.*;

public class CharStreamDemo {
    public static void main(String[] args) throws IOException {
        Path file = Path.of("data", "students.csv");
        Files.createDirectories(file.getParent());

        // Ghi văn bản
        try (BufferedWriter w = Files.newBufferedWriter(file, StandardCharsets.UTF_8)) {
            w.write("id,name,score");
            w.newLine();
            w.write("1,Nguyễn Văn An,8.5");
            w.newLine();
            w.write("2,Trần Thị Bình,9.0");
            w.newLine();
        }

        // PrintWriter: tiện cho định dạng
        try (PrintWriter pw = new PrintWriter(
                Files.newBufferedWriter(file, StandardCharsets.UTF_8, StandardOpenOption.APPEND))) {
            pw.printf("%d,%s,%.1f%n", 3, "Lê Minh", 7.25);
        }

        // Đọc theo dòng
        try (BufferedReader r = Files.newBufferedReader(file, StandardCharsets.UTF_8)) {
            String header = r.readLine();
            String line;
            while ((line = r.readLine()) != null) {       // null = hết file
                String[] parts = line.split(",");
                System.out.println(parts[1] + " → " + Double.parseDouble(parts[2]));
            }
        }

        // Cầu nối byte → char: InputStreamReader (vd đọc từ System.in hoặc socket)
        InputStream bytes = new ByteArrayInputStream("Xin chào".getBytes(StandardCharsets.UTF_8));
        try (Reader reader = new InputStreamReader(bytes, StandardCharsets.UTF_8)) {
            char[] buf = new char[32];
            int n = reader.read(buf);
            System.out.println(new String(buf, 0, n));
        }
    }
}
```

| | Byte stream | Character stream |
|---|---|---|
| Lớp gốc | `InputStream` / `OutputStream` | `Reader` / `Writer` |
| Đơn vị | `byte` (8-bit) | `char` (16-bit UTF-16) |
| Charset | Không quan tâm | Có (UTF-8, ISO-8859-1...) |
| Dùng cho | Ảnh, zip, PDF, dữ liệu nhị phân | Text, CSV, JSON, log |
| Cầu nối | `InputStreamReader` / `OutputStreamWriter` | |

### try-with-resources

Mọi stream đều giữ **tài nguyên hệ điều hành** (file handle). Quên đóng → rò rỉ, file bị khóa (đặc biệt trên Windows), dữ liệu chưa flush bị mất.

```java
// ✅ Mọi class implement AutoCloseable đều dùng được
try (var in = Files.newInputStream(src);
     var out = Files.newOutputStream(dst)) {
    in.transferTo(out);
} // tự close() theo thứ tự NGƯỢC: out rồi in, kể cả khi có exception
```

Nếu cả thân `try` và `close()` đều ném exception, exception của `close()` được gắn vào exception chính dưới dạng **suppressed** (`e.getSuppressed()`).

### Serialization

**Là gì?** Chuyển object thành chuỗi byte (**serialize**) để lưu file / gửi qua mạng, và dựng lại object (**deserialize**).

```
 Object ──ObjectOutputStream──► byte[] / file ──ObjectInputStream──► Object
```

**Quy tắc:**
- Class phải implement **`java.io.Serializable`** (marker interface, không có method).
- Field `transient` và `static` **không** được serialize (`transient` nhận giá trị mặc định khi đọc lại).
- Khai báo **`serialVersionUID`** để kiểm soát tương thích phiên bản; nếu không, JVM tự tính và đổi khi class thay đổi → `InvalidClassException`.
- Mọi field object bên trong cũng phải `Serializable` (nếu không → `NotSerializableException`).
- Constructor của class Serializable **không** được gọi khi deserialize.

```java
import java.io.*;
import java.nio.file.*;
import java.util.*;

public class SerializationDemo {

    static class Account implements Serializable {
        @Serial
        private static final long serialVersionUID = 1L;

        private final String username;
        private final List<String> roles;
        private transient String password;   // không lưu thông tin nhạy cảm

        Account(String username, List<String> roles, String password) {
            this.username = username;
            this.roles = new ArrayList<>(roles);
            this.password = password;
        }

        @Override
        public String toString() {
            return "Account{" + username + ", " + roles + ", password=" + password + "}";
        }
    }

    // Record cũng serialize được (Java 16+) và an toàn hơn: deserialize đi qua canonical constructor
    record Point(int x, int y) implements Serializable {}

    public static void main(String[] args) throws IOException, ClassNotFoundException {
        Path file = Path.of("data", "account.ser");
        Files.createDirectories(file.getParent());
        Account acc = new Account("an", List.of("USER", "ADMIN"), "secret");

        try (ObjectOutputStream oos = new ObjectOutputStream(Files.newOutputStream(file))) {
            oos.writeObject(acc);
            oos.writeObject(new Point(1, 2));
        }

        try (ObjectInputStream ois = new ObjectInputStream(Files.newInputStream(file))) {
            Account loaded = (Account) ois.readObject();
            Point p = (Point) ois.readObject();
            System.out.println(loaded); // Account{an, [USER, ADMIN], password=null}
            System.out.println(p);      // Point[x=1, y=2]
        }
    }
}
```

> ⚠️ **Bảo mật:** Deserialize dữ liệu **không tin cậy** là lỗ hổng nghiêm trọng (gadget chain → remote code execution). Java 9+ có **`ObjectInputFilter`** (JEP 290) để giới hạn class được phép. Trong ứng dụng hiện đại, ưu tiên định dạng **JSON** (Jackson), Protobuf... thay cho Java Serialization.

**Khi nào dùng?** Hiếm khi trong code mới. Bạn vẫn gặp nó trong: session của servlet container, cache phân tán cũ, RMI. Hiểu nó để trả lời phỏng vấn và đọc code cũ.

## ⚠️ Lỗi thường gặp

1. **Không đóng stream** → rò rỉ file handle, file bị khóa, dữ liệu chưa flush. Luôn dùng try-with-resources — kể cả với `Files.lines()`, `Files.list()`, `Files.walk()`.
2. **Không chỉ định charset** khi làm việc với hệ thống cũ (trước Java 18 mặc định phụ thuộc OS) → tiếng Việt bị lỗi font "Nguyá»…n".
3. **`Files.readAllLines`/`readString` với file rất lớn** → `OutOfMemoryError`. Dùng `Files.lines` hoặc `BufferedReader`.
4. **Đọc/ghi từng byte không có buffer** → chậm hàng chục lần.
5. **Hardcode dấu phân cách `\` hoặc `/`** → dùng `Path.of(a, b, c)` hoặc `resolve`.
6. **Dùng `Reader/Writer` cho file nhị phân** (ảnh, zip) → dữ liệu bị hỏng do mã hóa ký tự.
7. **Quên `serialVersionUID`** → sửa class một chút là không đọc lại được dữ liệu cũ.
8. **Deserialize dữ liệu không tin cậy** → lỗ hổng bảo mật.
9. **Dùng đường dẫn tương đối mà không biết working directory** → `NoSuchFileException`. In `Path.of("").toAbsolutePath()` để kiểm tra.

## 💼 Câu hỏi phỏng vấn

**1. Byte stream và character stream khác nhau thế nào?**
<details><summary>Đáp án</summary>

Byte stream (`InputStream/OutputStream`) làm việc với byte thô, dùng cho dữ liệu nhị phân. Character stream (`Reader/Writer`) làm việc với ký tự và tự mã hóa/giải mã theo charset, dùng cho văn bản. `InputStreamReader/OutputStreamWriter` là cầu nối giữa hai loại.
</details>

**2. `java.io.File` khác `java.nio.file.Path/Files` thế nào?**
<details><summary>Đáp án</summary>

`File` là API cũ, nhiều method trả boolean không rõ lý do lỗi, hỗ trợ hạn chế symlink và metadata. NIO.2 tách đường dẫn (`Path`) và thao tác (`Files`), ném exception cụ thể (`NoSuchFileException`, `AccessDeniedException`...), có copy/move/walk, đọc thuộc tính, WatchService. Code mới nên dùng NIO.2.
</details>

**3. Vì sao nên dùng Buffered stream?**
<details><summary>Đáp án</summary>

Giảm số lần system call bằng cách đọc/ghi theo khối (mặc định 8 KB) vào bộ nhớ đệm; `BufferedReader` còn cung cấp `readLine()`. Hiệu năng tăng đáng kể so với đọc từng byte/ký tự.
</details>

**4. try-with-resources hoạt động thế nào?**
<details><summary>Đáp án</summary>

Tài nguyên khai báo trong `try (...)` phải implement `AutoCloseable`; chúng được tự động `close()` theo thứ tự ngược khi khối kết thúc, kể cả có exception. Exception từ `close()` được gắn vào exception chính dưới dạng suppressed.
</details>

**5. Serialization là gì? `transient` dùng để làm gì?**
<details><summary>Đáp án</summary>

Chuyển object thành byte để lưu trữ/truyền đi và dựng lại sau đó; class cần implement `Serializable`. `transient` đánh dấu field không được serialize (mật khẩu, cache, tài nguyên như connection); khi deserialize nó nhận giá trị mặc định.
</details>

**6. `serialVersionUID` có ý nghĩa gì?**
<details><summary>Đáp án</summary>

Mã phiên bản của class dùng khi deserialize để kiểm tra tương thích. Nếu không khai báo, JVM tự tính từ cấu trúc class — thay đổi nhỏ cũng làm mã khác đi và gây `InvalidClassException`. Khai báo tường minh để tự kiểm soát.
</details>

**7. Vì sao Java Serialization bị coi là rủi ro bảo mật?**
<details><summary>Đáp án</summary>

Deserialize có thể khởi tạo object của bất kỳ class Serializable nào trên classpath và chạy các method như `readObject`; kẻ tấn công ghép "gadget chain" để thực thi mã từ xa. Giảm thiểu bằng `ObjectInputFilter`, không deserialize dữ liệu không tin cậy, dùng JSON/Protobuf thay thế.
</details>

**8. Đọc file 10 GB thế nào?**
<details><summary>Đáp án</summary>

Không đọc toàn bộ vào bộ nhớ. Dùng `BufferedReader.readLine()` hoặc `Files.lines()` (trong try-with-resources) để xử lý từng dòng; với nhị phân dùng buffer cố định hoặc `FileChannel`/memory-mapped file.
</details>

## 🏋️ Bài tập

**Cơ bản**
1. Viết chương trình đếm số dòng, số từ, số ký tự của một file văn bản UTF-8 (giống lệnh `wc`).
2. Viết chương trình copy file bất kỳ (kể cả ảnh) bằng `InputStream/OutputStream` với buffer 8 KB, in ra số byte và thời gian.

**Trung bình**
3. Đọc file `students.csv` (id,name,score), tính điểm trung bình, ghi danh sách sinh viên có điểm ≥ 8 ra file `excellent.csv`. Xử lý dòng sai định dạng bằng cách ghi log lỗi và bỏ qua.
4. Liệt kê đệ quy mọi file trong một thư mục, gom nhóm theo phần mở rộng và tính tổng dung lượng mỗi nhóm (`Files.walk` + Collectors), sắp xếp giảm dần.

**Nâng cao**
5. Viết `FileBackedStore<T extends Serializable>` lưu/đọc `List<T>` xuống file. Thêm `ObjectInputFilter` chỉ cho phép class của bạn và `java.util.ArrayList`. Thử thay đổi class (thêm field) để quan sát vai trò của `serialVersionUID`.
6. Viết công cụ tìm kiếm "mini grep": nhận thư mục + từ khóa, tìm trong mọi file `.txt`/`.java`, in `đường_dẫn:số_dòng: nội dung`. Xử lý file không đọc được (charset sai, không có quyền) mà không dừng chương trình.

## 🔗 Tài liệu tham khảo

- [Oracle Tutorial — Basic I/O](https://docs.oracle.com/javase/tutorial/essential/io/index.html)
- [Oracle Tutorial — File I/O (NIO.2)](https://docs.oracle.com/javase/tutorial/essential/io/fileio.html)
- [Java 21 API — java.nio.file.Files](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/nio/file/Files.html)
- [Java 21 API — java.io package](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/io/package-summary.html)
- [dev.java — Java I/O API](https://dev.java/learn/java-io/)
- [JEP 400: UTF-8 by Default](https://openjdk.org/jeps/400)
- [Baeldung — Introduction to Java Serialization](https://www.baeldung.com/java-serialization)
