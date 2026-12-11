# Bài 2: OOP — Lập trình hướng đối tượng ⭐

> Giai đoạn 1: Java Core · [← Bài trước](01-java-platform.md) · [Roadmap](ROADMAP.md) · [Bài sau →](03-array.md)

## 🎯 Mục tiêu

- Hiểu **Class** và **Object**, cách object được tạo và khởi tạo.
- Nắm vững **4 trụ cột OOP**: Encapsulation, Inheritance, Polymorphism, Abstraction — biết *tại sao* chúng tồn tại chứ không chỉ định nghĩa.
- Phân biệt **Interface vs Abstract Class** và biết khi nào chọn cái nào.
- Dùng đúng **constructor**, `static`, `final`, `this`, `super`.
- Phân biệt **Overloading vs Overriding**.
- Hiểu 5 nguyên lý **SOLID** ở mức cơ bản và nhận ra code vi phạm.

---

## 📚 Lý thuyết

### Class & Object

**Là gì:**
- **Class** là bản thiết kế (blueprint): mô tả *trạng thái* (field) và *hành vi* (method).
- **Object** là một thực thể cụ thể được tạo từ class bằng `new`, nằm trên Heap.

```
        class Car (blueprint)
        ┌───────────────────┐
        │ brand: String     │
        │ speed: int        │
        │ accelerate()      │
        └─────────┬─────────┘
          new     │     new
     ┌────────────┴────────────┐
     ▼                         ▼
 ┌──────────────┐       ┌──────────────┐
 │ brand="Audi" │       │ brand="BMW"  │
 │ speed=120    │       │ speed=0      │
 └──────────────┘       └──────────────┘
     object 1               object 2
```

```java
public class Car {
    private final String brand;   // field (trạng thái)
    private int speed;

    public Car(String brand) {    // constructor
        this.brand = brand;
    }

    public void accelerate(int delta) {  // method (hành vi)
        speed += delta;
    }

    @Override
    public String toString() {
        return brand + " @ " + speed + " km/h";
    }

    public static void main(String[] args) {
        Car audi = new Car("Audi");
        Car bmw = new Car("BMW");
        audi.accelerate(120);
        System.out.println(audi); // Audi @ 120 km/h
        System.out.println(bmw);  // BMW @ 0 km/h
    }
}
```

**Record (Java 16+)** — class bất biến chuyên chứa dữ liệu, compiler tự sinh constructor, getter, `equals`, `hashCode`, `toString`:

```java
public record Money(long amount, String currency) {
    public Money {                          // compact constructor để validate
        if (amount < 0) throw new IllegalArgumentException("amount < 0");
    }
}
```

---

### Encapsulation (Đóng gói)

**Là gì:** Gom dữ liệu và hành vi thao tác dữ liệu vào một đơn vị, **ẩn trạng thái nội bộ** (`private`) và chỉ cho phép truy cập qua method công khai có kiểm soát.

**Tại sao:** Bảo vệ *invariant* (ràng buộc luôn đúng, ví dụ số dư không âm), cho phép thay đổi cài đặt bên trong mà không ảnh hưởng code gọi.

**Access modifiers:**

| Modifier | Cùng class | Cùng package | Subclass (khác package) | Mọi nơi |
|----------|:---:|:---:|:---:|:---:|
| `private` | ✅ | ❌ | ❌ | ❌ |
| *(default / package-private)* | ✅ | ✅ | ❌ | ❌ |
| `protected` | ✅ | ✅ | ✅ | ❌ |
| `public` | ✅ | ✅ | ✅ | ✅ |

```java
public class BankAccount {
    private final String id;
    private long balance; // ẩn đi: không ai sửa trực tiếp được

    public BankAccount(String id, long initial) {
        if (initial < 0) throw new IllegalArgumentException("initial < 0");
        this.id = id;
        this.balance = initial;
    }

    public void deposit(long amount) {
        if (amount <= 0) throw new IllegalArgumentException("amount must be > 0");
        balance += amount;
    }

    public void withdraw(long amount) {
        if (amount > balance) throw new IllegalStateException("Insufficient funds");
        balance -= amount;
    }

    public long getBalance() { return balance; } // chỉ có getter, không có setter

    public String getId() { return id; }
}
```

> Encapsulation ≠ "field private + getter/setter cho mọi field". Setter tùy tiện phá vỡ invariant. Hãy cung cấp **hành vi có nghĩa** (`deposit`, `withdraw`) thay vì `setBalance`.

---

### Inheritance (Kế thừa)

**Là gì:** Class con (`extends`) nhận lại field/method của class cha, có thể bổ sung hoặc ghi đè. Java chỉ cho **đơn kế thừa class** nhưng một class có thể `implements` nhiều interface.

**Tại sao:** Tái sử dụng code, thể hiện quan hệ **"is-a"** (Dog *is an* Animal), làm nền cho polymorphism.

**Khi nào dùng:** Chỉ khi quan hệ is-a thật sự đúng và subclass tuân thủ hợp đồng của cha (xem LSP). Nếu chỉ muốn tái sử dụng code → ưu tiên **composition** ("has-a").

```java
class Animal {
    protected final String name;

    Animal(String name) { this.name = name; }

    String sound() { return "..."; }

    void introduce() {
        System.out.println(name + " says " + sound());
    }
}

class Dog extends Animal {
    Dog(String name) { super(name); }       // gọi constructor cha

    @Override
    String sound() { return "Woof"; }

    void fetch() { System.out.println(name + " fetches the ball"); }
}

public class InheritanceDemo {
    public static void main(String[] args) {
        Dog d = new Dog("Rex");
        d.introduce(); // Rex says Woof   (introduce kế thừa từ Animal)
        d.fetch();
    }
}
```

```
        Object
          ▲
        Animal
       ▲      ▲
     Dog      Cat
```

**Sealed class (Java 17+)** — giới hạn những class nào được phép kế thừa:

```java
public sealed interface Shape permits Circle, Square {}
record Circle(double r) implements Shape {}
record Square(double side) implements Shape {}
```

---

### Polymorphism (Đa hình)

**Là gì:** "Nhiều hình thái" — cùng một lời gọi method, hành vi thực tế phụ thuộc kiểu thật của object.

Hai loại:

| | Compile-time (static) | Runtime (dynamic) |
|---|---|---|
| Cơ chế | **Overloading** | **Overriding** |
| Quyết định lúc | Biên dịch, dựa vào kiểu khai báo của tham số | Chạy, dựa vào kiểu thật của object (*dynamic dispatch*) |

**Tại sao:** Viết code theo kiểu trừu tượng (`Animal`, `Shape`, `PaymentMethod`) mà vẫn chạy đúng với mọi kiểu cụ thể → thêm kiểu mới không cần sửa code cũ (OCP).

```java
import java.util.List;

public class PolymorphismDemo {
    interface Shape { double area(); }

    record Circle(double r) implements Shape {
        public double area() { return Math.PI * r * r; }
    }

    record Rectangle(double w, double h) implements Shape {
        public double area() { return w * h; }
    }

    public static void main(String[] args) {
        List<Shape> shapes = List.of(new Circle(1), new Rectangle(2, 3));
        double total = 0;
        for (Shape s : shapes) {
            total += s.area(); // JVM gọi đúng area() của Circle hoặc Rectangle
        }
        System.out.printf("Total area = %.2f%n", total); // 9.14
    }
}
```

**Upcasting / Downcasting & pattern matching (Java 21):**

```java
public class CastingDemo {
    sealed interface Shape permits Circle, Square {}
    record Circle(double r) implements Shape {}
    record Square(double side) implements Shape {}

    static String describe(Object o) {
        // Pattern matching for switch (Java 21) + record pattern
        return switch (o) {
            case Circle(double r) when r > 10 -> "Big circle";
            case Circle c -> "Circle r=" + c.r();
            case Square s -> "Square side=" + s.side();
            case null -> "null!";
            default -> "Unknown: " + o;
        };
    }

    public static void main(String[] args) {
        Object o = new Circle(2);        // upcasting: ngầm định, luôn an toàn
        if (o instanceof Circle c) {     // pattern matching instanceof (Java 16+)
            System.out.println(c.r());   // không cần ép kiểu thủ công
        }
        System.out.println(describe(new Square(3)));
        System.out.println(describe(new Circle(20)));
    }
}
```

---

### Abstraction (Trừu tượng)

**Là gì:** Chỉ phơi bày **cái gì** (what) một đối tượng làm, ẩn **làm thế nào** (how). Trong Java thể hiện qua `interface` và `abstract class`.

**Tại sao:** Giảm độ phức tạp, giảm phụ thuộc (code gọi chỉ biết hợp đồng), dễ thay thế cài đặt (ví dụ đổi từ MySQL sang PostgreSQL).

> Encapsulation trả lời "giấu dữ liệu thế nào", Abstraction trả lời "phơi bày hợp đồng nào".

```java
public class AbstractionDemo {
    interface Notifier {                       // hợp đồng: "gửi thông báo"
        void send(String to, String message);
    }

    static class EmailNotifier implements Notifier {
        public void send(String to, String message) {
            System.out.println("[SMTP] to " + to + ": " + message);
        }
    }

    static class SmsNotifier implements Notifier {
        public void send(String to, String message) {
            System.out.println("[SMS] to " + to + ": " + message);
        }
    }

    static class OrderService {
        private final Notifier notifier;       // phụ thuộc vào abstraction
        OrderService(Notifier notifier) { this.notifier = notifier; }

        void placeOrder(String customer) {
            // ... xử lý đơn hàng
            notifier.send(customer, "Order placed!");
        }
    }

    public static void main(String[] args) {
        new OrderService(new EmailNotifier()).placeOrder("an@example.com");
        new OrderService(new SmsNotifier()).placeOrder("0900000000");
    }
}
```

---

### Interface vs Abstract Class

```java
abstract class Employee {                     // abstract class: có state + constructor
    private final String name;
    protected Employee(String name) { this.name = name; }

    public abstract double salary();          // bắt subclass cài đặt

    public String payslip() {                 // template method dùng chung
        return name + ": " + salary();
    }
}

interface Payable {
    double amount();                          // abstract (ngầm public abstract)

    default String currency() { return "VND"; }   // default method (Java 8+)

    static Payable of(double v) { return () -> v; } // static method (Java 8+)

    private void log() { }                        // private method (Java 9+)
}

class FullTime extends Employee implements Payable {
    FullTime(String name) { super(name); }
    @Override public double salary() { return 20_000_000; }
    @Override public double amount() { return salary(); }
}
```

| Tiêu chí | **Interface** | **Abstract Class** |
|---|---|---|
| Kế thừa | Class `implements` **nhiều** interface | Class `extends` **một** abstract class |
| Field | Chỉ hằng `public static final` | Mọi loại field (có state) |
| Constructor | Không | Có |
| Method | abstract, `default`, `static`, `private` | Mọi loại (abstract hoặc có thân) |
| Access modifier của method | Mặc định `public` | Tùy ý |
| Quan hệ thể hiện | "can-do" (Comparable, Runnable) | "is-a" với code dùng chung |
| Khi nào dùng | Định nghĩa **hợp đồng/khả năng**, nhiều class không liên quan cùng cài đặt | Các class **cùng họ** chia sẻ state và logic chung |

**Quy tắc thực tế:** Mặc định chọn **interface**. Chỉ dùng abstract class khi cần chia sẻ state/constructor/logic giữa các subclass có quan hệ chặt.

---

### Constructor

**Là gì:** Khối code đặc biệt chạy khi tạo object bằng `new`, trùng tên class, không có kiểu trả về.

- Nếu không khai báo constructor nào → compiler tự thêm **default constructor** không tham số.
- Nếu đã khai báo bất kỳ constructor nào → **không** còn default constructor.
- Dòng đầu tiên của constructor luôn là `this(...)` hoặc `super(...)` (nếu không viết, compiler chèn `super()`).

```java
public class Product {
    private final String name;
    private final double price;
    private final int stock;

    public Product(String name, double price, int stock) {
        this.name = name;
        this.price = price;
        this.stock = stock;
    }

    public Product(String name, double price) {
        this(name, price, 0);       // constructor chaining
    }

    public Product(String name) {
        this(name, 0.0);
    }

    @Override
    public String toString() { return name + " " + price + " x" + stock; }
}
```

**Thứ tự khởi tạo** khi `new Child()`:

```
1. Static init của Parent (một lần, khi class nạp lần đầu)
2. Static init của Child  (một lần)
3. Instance field initializer + instance block của Parent
4. Constructor Parent
5. Instance field initializer + instance block của Child
6. Constructor Child
```

```java
public class InitOrder {
    static class Parent {
        static { System.out.println("1. Parent static"); }
        { System.out.println("3. Parent instance block"); }
        Parent() { System.out.println("4. Parent constructor"); }
    }

    static class Child extends Parent {
        static { System.out.println("2. Child static"); }
        { System.out.println("5. Child instance block"); }
        Child() { System.out.println("6. Child constructor"); }
    }

    public static void main(String[] args) {
        new Child();
    }
}
```

---

### `static`

**Là gì:** Thành viên thuộc về **class**, không thuộc về từng object. Chỉ có một bản dùng chung.

| Dùng với | Ý nghĩa |
|---|---|
| Field | Biến dùng chung cho mọi instance (counter, hằng số) |
| Method | Gọi qua tên class, **không** truy cập được `this` / field instance |
| Block `static {}` | Chạy một lần khi class được initialize |
| Nested class | Không giữ tham chiếu tới instance của outer class |

```java
public class Counter {
    private static int created = 0;          // dùng chung
    public static final int MAX = 100;       // hằng số
    private final int id;

    public Counter() {
        created++;
        id = created;
    }

    public static int getCreated() {         // static method
        // System.out.println(id);  // ❌ lỗi biên dịch: không có 'this'
        return created;
    }

    public static void main(String[] args) {
        new Counter(); new Counter();
        System.out.println(Counter.getCreated()); // 2
    }
}
```

**Khi nào dùng:** utility method thuần (`Math.max`), factory method (`List.of`), hằng số. **Tránh** lạm dụng static mutable state — khó test và không thread-safe.

---

### `final`

| Dùng với | Ý nghĩa |
|---|---|
| Biến / field | Chỉ gán **một lần** |
| Method | Không được **override** |
| Class | Không được **kế thừa** (ví dụ `String`, `Integer`) |

```java
import java.util.ArrayList;
import java.util.List;

public class FinalDemo {
    public static void main(String[] args) {
        final int x = 10;
        // x = 20;                     // ❌ lỗi biên dịch

        final List<String> list = new ArrayList<>();
        list.add("ok");                // ✅ được: final chỉ khóa THAM CHIẾU, không khóa object
        // list = new ArrayList<>();   // ❌ lỗi biên dịch
        System.out.println(list);
    }
}
```

> `final` ≠ immutable. Muốn object bất biến: class `final` (hoặc record), mọi field `private final`, không có setter, copy phòng thủ với field mutable.

---

### `this` và `super`

| | `this` | `super` |
|---|---|---|
| Tham chiếu tới | Object hiện tại | Phần "cha" của object hiện tại |
| Gọi field/method | `this.name` (phân biệt với tham số trùng tên) | `super.describe()` (gọi bản của cha bị override) |
| Gọi constructor | `this(...)` — constructor khác cùng class | `super(...)` — constructor của cha |
| Vị trí gọi constructor | Phải là câu lệnh đầu tiên | Phải là câu lệnh đầu tiên |

```java
public class ThisSuperDemo {
    static class Vehicle {
        protected String name;
        Vehicle(String name) { this.name = name; }
        String describe() { return "Vehicle " + name; }
    }

    static class Truck extends Vehicle {
        private final int load;
        Truck(String name, int load) {
            super(name);          // phải đứng đầu
            this.load = load;     // this.load là field, load là tham số
        }
        @Override
        String describe() {
            return super.describe() + " carrying " + load + "kg";
        }
    }

    public static void main(String[] args) {
        System.out.println(new Truck("Hino", 5000).describe());
        // Vehicle Hino carrying 5000kg
    }
}
```

---

### Overloading vs Overriding

```java
public class OverloadOverride {
    static class Calculator {
        int add(int a, int b) { return a + b; }                 // overloading
        double add(double a, double b) { return a + b; }        // khác kiểu tham số
        int add(int a, int b, int c) { return a + b + c; }      // khác số tham số
    }

    static class Animal {
        Animal create() { return new Animal(); }
        protected String sound() { return "..."; }
    }

    static class Cat extends Animal {
        @Override
        Cat create() { return new Cat(); }        // covariant return type: được phép
        @Override
        public String sound() { return "Meow"; }  // nới rộng access: protected -> public OK
    }

    public static void main(String[] args) {
        Calculator c = new Calculator();
        System.out.println(c.add(1, 2));      // 3
        System.out.println(c.add(1.5, 2.5));  // 4.0
        Animal a = new Cat();
        System.out.println(a.sound());        // Meow  (dynamic dispatch)
    }
}
```

| Tiêu chí | **Overloading** | **Overriding** |
|---|---|---|
| Ở đâu | Cùng class (hoặc kế thừa) | Subclass ghi đè method của cha |
| Chữ ký | **Khác** danh sách tham số | **Giống** tên + tham số |
| Kiểu trả về | Tùy ý (không đủ để phân biệt) | Giống hoặc là subtype (covariant) |
| Access modifier | Tùy ý | Không được hẹp hơn |
| Checked exception | Tùy ý | Không được ném rộng hơn / mới hơn |
| `static`/`private`/`final` method | Overload được | **Không** override được (static chỉ bị *hide*) |
| Binding | Compile-time | Runtime |

Luôn dùng `@Override` để compiler bắt lỗi khi bạn tưởng mình override nhưng thực ra overload (sai kiểu tham số).

---

### SOLID (cơ bản)

> 📖 Muốn đi sâu hơn: [Bài SOLID (C# + Java)](../07-csharp-core/03b-solid.md) phân tích từng nguyên lý với ví dụ trước/sau bằng cả Java lẫn C#.

| | Nguyên lý | Ý tưởng một câu |
|---|---|---|
| **S** | Single Responsibility | Mỗi class chỉ có **một lý do để thay đổi** |
| **O** | Open/Closed | **Mở** để mở rộng, **đóng** với sửa đổi |
| **L** | Liskov Substitution | Subclass phải **thay thế được** cho cha mà không làm sai chương trình |
| **I** | Interface Segregation | Nhiều interface nhỏ, chuyên biệt tốt hơn một interface "béo" |
| **D** | Dependency Inversion | Phụ thuộc vào **abstraction**, không phụ thuộc cài đặt cụ thể |

**S — vi phạm và sửa:**

```java
// ❌ Một class làm 3 việc: tính toán, lưu DB, gửi email
class InvoiceServiceBad {
    double calculateTotal() { return 0; }
    void saveToDatabase() { }
    void sendEmail() { }
}

// ✅ Tách trách nhiệm
class InvoiceCalculator { double total() { return 0; } }
class InvoiceRepository { void save() { } }
class InvoiceMailer { void send() { } }
```

**O — mở rộng bằng polymorphism thay vì `if/else` theo kiểu:**

```java
interface DiscountPolicy { double apply(double price); }

class NoDiscount implements DiscountPolicy {
    public double apply(double price) { return price; }
}

class VipDiscount implements DiscountPolicy {
    public double apply(double price) { return price * 0.8; }
}
// Thêm BlackFridayDiscount: tạo class mới, KHÔNG sửa code tính giá hiện có.
```

**L — ví dụ kinh điển Rectangle/Square:** nếu `Square extends Rectangle` và `setWidth` tự đổi luôn height, code mong đợi "đặt width=2, height=5 thì area=10" sẽ sai → vi phạm LSP. Giải pháp: không cho Square kế thừa Rectangle, cả hai implement `Shape`.

**I — tách interface béo:**

```java
// ❌ Robot buộc phải cài eat() vô nghĩa
interface WorkerBad { void work(); void eat(); }

// ✅
interface Workable { void work(); }
interface Eatable { void eat(); }
class Human implements Workable, Eatable {
    public void work() { } public void eat() { }
}
class Robot implements Workable {
    public void work() { }
}
```

**D — xem `OrderService` ở phần Abstraction:** nó phụ thuộc `Notifier` (interface) và nhận cài đặt qua constructor (*dependency injection*). Đây chính là nền tảng của Spring Framework.

---

## ⚠️ Lỗi thường gặp

1. **Field `public` hoặc setter cho mọi thứ** → mất encapsulation, object rơi vào trạng thái không hợp lệ.
2. **Kế thừa chỉ để tái sử dụng code** (ví dụ `Stack extends Vector` trong JDK cũ) → ưu tiên composition.
3. **Quên `@Override`** và viết sai chữ ký (ví dụ `equals(Car other)` thay vì `equals(Object o)`) → thành overload, không phải override.
4. **Gọi method có thể override trong constructor** → subclass's method chạy khi field của subclass chưa được khởi tạo.
5. **Nghĩ `final List` là bất biến** → vẫn `add` được; dùng `List.of(...)` hoặc `List.copyOf(...)`.
6. **Truy cập field instance từ `static` method** → lỗi biên dịch "non-static variable cannot be referenced from a static context".
7. **Nghĩ static method có thể override** → thực ra là *method hiding*, gọi theo kiểu khai báo chứ không theo kiểu thật.
8. **Thêm constructor có tham số rồi quên constructor không tham số** → framework (JPA, Jackson) cần no-arg constructor sẽ lỗi.

---

## 💼 Câu hỏi phỏng vấn

**1. 4 trụ cột của OOP là gì? Giải thích ngắn gọn.**
<details><summary>Đáp án</summary>

Encapsulation: ẩn trạng thái, truy cập qua method có kiểm soát. Inheritance: class con tái sử dụng/mở rộng class cha (is-a). Polymorphism: cùng lời gọi, hành vi phụ thuộc kiểu thật (overloading/overriding). Abstraction: chỉ phơi bày hợp đồng (interface/abstract class), ẩn cài đặt.
</details>

**2. Interface và abstract class khác nhau thế nào? Khi nào dùng cái nào?**
<details><summary>Đáp án</summary>

Interface: đa kế thừa, không có state instance, không constructor, method mặc định public (có default/static/private từ Java 8/9). Abstract class: đơn kế thừa, có state, constructor, mọi access modifier. Dùng interface để định nghĩa khả năng/hợp đồng; abstract class khi các subclass cùng họ chia sẻ state và logic.
</details>

**3. Overloading vs Overriding?**
<details><summary>Đáp án</summary>

Overloading: cùng tên, khác tham số, quyết định lúc compile. Overriding: subclass định nghĩa lại method cùng chữ ký của cha, quyết định lúc runtime theo kiểu thật của object. Override không được thu hẹp access hoặc ném checked exception rộng hơn.
</details>

**4. Có override được static method / private method không?**
<details><summary>Đáp án</summary>

Không. Static method chỉ bị *hide* — lời gọi được quyết định theo kiểu khai báo của biến. Private method không được kế thừa nên không thể override; subclass khai báo method trùng tên là method hoàn toàn mới.
</details>

**5. Tại sao Java không hỗ trợ đa kế thừa class?**
<details><summary>Đáp án</summary>

Để tránh "diamond problem": nếu B và C cùng override method của A, D extends B, C sẽ không biết dùng bản nào, kèm theo nhập nhằng về state. Với interface default method, Java bắt class phải override và chỉ rõ `B.super.m()` khi có xung đột.
</details>

**6. `final`, `finally`, `finalize` khác nhau?**
<details><summary>Đáp án</summary>

`final`: từ khóa khóa biến/method/class. `finally`: khối luôn chạy sau try/catch. `finalize()`: method của `Object` được GC gọi trước khi thu hồi — đã deprecated (for removal) từ Java 18, không nên dùng; thay bằng try-with-resources hoặc `Cleaner`.
</details>

**7. Composition over inheritance nghĩa là gì?**
<details><summary>Đáp án</summary>

Ưu tiên chứa một object khác làm field (has-a) và ủy quyền cho nó, thay vì kế thừa. Composition giảm coupling, linh hoạt thay đổi lúc runtime, tránh phá vỡ encapsulation của lớp cha (fragile base class problem).
</details>

**8. Constructor có thể là `private` không? Dùng làm gì?**
<details><summary>Đáp án</summary>

Có. Dùng cho Singleton, utility class (ngăn tạo instance, ví dụ `java.lang.Math`), hoặc buộc tạo object qua static factory method/Builder.
</details>

**9. Giải thích Liskov Substitution Principle bằng ví dụ.**
<details><summary>Đáp án</summary>

Mọi chỗ dùng được kiểu cha thì phải dùng được kiểu con mà không đổi tính đúng đắn. Ví dụ `Square extends Rectangle` vi phạm LSP vì `setWidth` của Square thay đổi luôn height, khiến code dựa trên hợp đồng của Rectangle bị sai.
</details>

**10. `this` và `super` có dùng được trong static method không?**
<details><summary>Đáp án</summary>

Không. Static method không gắn với instance nào nên không có `this`/`super`.
</details>

---

## 🏋️ Bài tập

### Cơ bản
1. Viết class `Student` (id, name, gpa) với encapsulation đúng: GPA chỉ trong [0, 4], ném `IllegalArgumentException` nếu sai. Override `toString`.
2. Viết class `Rectangle` với 3 constructor overload (không tham số → 1x1; một tham số → hình vuông; hai tham số), dùng `this(...)` chaining.

### Trung bình
1. Thiết kế hệ thống nhân viên: abstract class `Employee` (name, `abstract double salary()`), các subclass `FullTimeEmployee`, `PartTimeEmployee` (lương theo giờ), `Intern`. Tạo `List<Employee>` và tính tổng lương bằng polymorphism.
2. Tạo interface `Discountable` có `default` method `applyDiscount(double percent)`. Cho `Product` và `Service` cùng implement.
3. Viết lại `describe(Object)` dùng `switch` pattern matching với một `sealed interface Vehicle permits Car, Bike, Truck` (record). Kiểm tra compiler báo lỗi khi bỏ thiếu một case (và không có `default`).

### Nâng cao
1. Cho đoạn code `PaymentProcessor` có `if (type.equals("CARD")) ... else if (type.equals("MOMO")) ...`. Refactor theo **OCP + DIP**: interface `PaymentMethod`, các cài đặt, và `PaymentProcessor` nhận `PaymentMethod` qua constructor. Thêm `ZaloPay` mà không sửa `PaymentProcessor`.
2. Thiết kế mô hình thư viện (Book, Member, Loan, LibraryService) áp dụng đủ 5 nguyên lý SOLID; viết giải thích ngắn mỗi nguyên lý được áp dụng ở đâu.
3. Viết ví dụ chứng minh vấn đề khi gọi overridable method trong constructor (in ra giá trị `null`/0 của field subclass) và đề xuất cách sửa.

---

## 🔗 Tài liệu tham khảo

- [The Java Tutorials — Object-Oriented Programming Concepts](https://docs.oracle.com/javase/tutorial/java/concepts/index.html)
- [The Java Tutorials — Classes and Objects](https://docs.oracle.com/javase/tutorial/java/javaOO/index.html)
- [The Java Tutorials — Interfaces and Inheritance](https://docs.oracle.com/javase/tutorial/java/IandI/index.html)
- [dev.java — Object-Oriented Programming Concepts](https://dev.java/learn/oop/)
- [JEP 441: Pattern Matching for switch](https://openjdk.org/jeps/441)
- [JEP 409: Sealed Classes](https://openjdk.org/jeps/409)
- [Baeldung — SOLID Principles](https://www.baeldung.com/solid-principles)
