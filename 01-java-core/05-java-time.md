# Bài 5: Java Time (java.time API)

> Giai đoạn 1: Java Core · [← Bài trước](04-string.md) · [Roadmap](ROADMAP.md) · [Bài sau →](06-exception.md)

## 🎯 Mục tiêu

- Hiểu vì sao Java 8 giới thiệu `java.time` thay cho `Date`/`Calendar`.
- Chọn đúng kiểu dữ liệu: **Instant, LocalDate, LocalTime, LocalDateTime, ZonedDateTime**.
- Tính khoảng thời gian bằng **Duration** và **Period**.
- Định dạng và phân tích chuỗi ngày giờ bằng **DateTimeFormatter**.

---

## 📚 Lý thuyết

### Tại sao cần java.time?

`java.util.Date` và `Calendar` (cũ) có nhiều vấn đề: **mutable** (không thread-safe), tháng bắt đầu từ 0, `SimpleDateFormat` không thread-safe, thiết kế rối (`Date` thực chất là một instant nhưng `toString()` lại in theo múi giờ máy).

`java.time` (JSR-310, Java 8+) giải quyết:
- **Immutable & thread-safe**: mọi thao tác trả về object mới.
- **Tách bạch khái niệm**: thời điểm máy (Instant) ≠ ngày giờ con người (LocalDateTime) ≠ ngày giờ có múi giờ (ZonedDateTime).
- API rõ ràng, fluent: `plusDays`, `withMonth`, `isBefore`...

**Bản đồ chọn kiểu:**

```
                  Có ngày?   Có giờ?   Có múi giờ/offset?   Ví dụ
LocalDate            ✅         ❌          ❌               Ngày sinh 2000-05-20
LocalTime            ❌         ✅          ❌               Giờ mở cửa 08:30
LocalDateTime        ✅         ✅          ❌               Lịch hẹn "2025-01-01T09:00" (chưa rõ ở đâu)
ZonedDateTime        ✅         ✅          ✅ (ZoneId)       Chuyến bay cất cánh 09:00 giờ Hà Nội
OffsetDateTime       ✅         ✅          ✅ (+07:00)       Timestamp trong API/DB
Instant          điểm trên trục thời gian UTC (epoch)      Log, created_at, đo thời gian
```

```
ZonedDateTime = LocalDateTime + ZoneId ("Asia/Ho_Chi_Minh")
LocalDateTime = LocalDate + LocalTime
Instant       ⇄ ZonedDateTime  (qua atZone(...) / toInstant())
```

---

### Instant

**Là gì:** Một **điểm tức thời** trên trục thời gian, tính bằng số giây + nano giây kể từ **epoch** `1970-01-01T00:00:00Z` (UTC). Không có khái niệm ngày/tháng theo lịch địa phương.

**Khi nào dùng:** Ghi log, lưu thời điểm sự kiện (`createdAt`) trong hệ thống, so sánh trước/sau, tính thời gian chạy. Đây là "thời gian của máy".

```java
import java.time.Duration;
import java.time.Instant;
import java.time.temporal.ChronoUnit;

public class InstantDemo {
    public static void main(String[] args) throws InterruptedException {
        Instant now = Instant.now();
        System.out.println(now);                              // 2025-01-15T03:20:45.123456Z (UTC, chữ Z)

        Instant epoch = Instant.ofEpochSecond(0);
        System.out.println(epoch);                            // 1970-01-01T00:00:00Z
        System.out.println(Instant.ofEpochMilli(1_700_000_000_000L)); // 2023-11-14T22:13:20Z

        Instant later = now.plus(2, ChronoUnit.HOURS).plusSeconds(30);
        System.out.println(later.isAfter(now));               // true
        System.out.println(now.toEpochMilli() > 0);           // true

        // Đo thời gian thực thi
        Instant start = Instant.now();
        Thread.sleep(50);
        Duration elapsed = Duration.between(start, Instant.now());
        System.out.println("Elapsed ~" + elapsed.toMillis() + " ms");

        System.out.println(Instant.parse("2024-02-29T10:15:30Z"));
    }
}
```

> 💡 Để đo hiệu năng chính xác, `System.nanoTime()` ổn định hơn vì không bị ảnh hưởng khi đồng hồ hệ thống bị chỉnh.

---

### LocalDate, LocalTime, LocalDateTime

**Là gì:** Ngày/giờ **không gắn múi giờ** — như bạn đọc trên lịch treo tường hay đồng hồ. "Local" nghĩa là "theo ngữ cảnh địa phương nào đó", **không** phải "múi giờ máy tính".

**Khi nào dùng:**
- `LocalDate`: ngày sinh, ngày lễ, hạn nộp (theo ngày).
- `LocalTime`: giờ mở cửa, giờ báo thức hằng ngày.
- `LocalDateTime`: lịch hẹn trong ngữ cảnh một nơi đã biết; **không** dùng để lưu thời điểm toàn cầu (vì thiếu múi giờ).

```java
import java.time.DayOfWeek;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.time.LocalTime;
import java.time.Month;
import java.time.temporal.ChronoUnit;
import java.time.temporal.TemporalAdjusters;

public class LocalDemo {
    public static void main(String[] args) {
        // ---- LocalDate ----
        LocalDate today = LocalDate.now();
        LocalDate birthday = LocalDate.of(2000, Month.MAY, 20);   // tháng bắt đầu từ 1
        LocalDate parsed = LocalDate.parse("2024-02-29");          // ISO yyyy-MM-dd

        System.out.println(birthday.getYear() + " " + birthday.getMonth() + " " + birthday.getDayOfMonth());
        // 2000 MAY 20
        System.out.println(birthday.getDayOfWeek());               // SATURDAY
        System.out.println(parsed.isLeapYear());                   // true
        System.out.println(parsed.plusYears(1));                   // 2025-02-28 (tự điều chỉnh ngày hợp lệ)
        System.out.println(LocalDate.of(2024, 1, 31).plusMonths(1)); // 2024-02-29

        LocalDate firstMonday = today.with(TemporalAdjusters.firstInMonth(DayOfWeek.MONDAY));
        LocalDate endOfMonth = today.with(TemporalAdjusters.lastDayOfMonth());
        System.out.println(firstMonday + " .. " + endOfMonth);

        System.out.println(ChronoUnit.DAYS.between(birthday, parsed)); // số ngày giữa 2 ngày

        // ---- LocalTime ----
        LocalTime open = LocalTime.of(8, 30);
        LocalTime close = LocalTime.parse("17:45:00");
        System.out.println(open.plusMinutes(45));                  // 09:15
        System.out.println(LocalTime.of(23, 30).plusHours(2));      // 01:30 (quay vòng, không đổi ngày)
        LocalTime now = LocalTime.now();
        boolean isOpen = !now.isBefore(open) && now.isBefore(close);
        System.out.println("Đang mở cửa? " + isOpen);

        // ---- LocalDateTime ----
        LocalDateTime meeting = LocalDateTime.of(2025, 3, 10, 14, 0);
        LocalDateTime combined = birthday.atTime(open);             // LocalDate + LocalTime
        System.out.println(meeting);                                // 2025-03-10T14:00
        System.out.println(combined);                               // 2000-05-20T08:30
        System.out.println(meeting.plusDays(1).withHour(9));        // 2025-03-11T09:00
        System.out.println(meeting.toLocalDate() + " / " + meeting.toLocalTime());
        System.out.println(meeting.truncatedTo(ChronoUnit.DAYS));   // 2025-03-10T00:00
    }
}
```

**Immutability:** `today.plusDays(1)` **không** đổi `today`, phải gán lại: `today = today.plusDays(1);` (tương tự String).

---

### ZonedDateTime

**Là gì:** `LocalDateTime` + **ZoneId** (ví dụ `Asia/Ho_Chi_Minh`, `Europe/Paris`). ZoneId chứa **quy tắc múi giờ** bao gồm cả **giờ mùa hè (DST)** — khác với `ZoneOffset` chỉ là độ lệch cố định như `+07:00`.

**Khi nào dùng:** Hiển thị thời gian cho người dùng ở các múi giờ khác nhau, lập lịch sự kiện theo giờ địa phương (họp 9h sáng giờ New York), xử lý chuyển đổi múi giờ.

```java
import java.time.Instant;
import java.time.LocalDateTime;
import java.time.OffsetDateTime;
import java.time.ZoneId;
import java.time.ZoneOffset;
import java.time.ZonedDateTime;

public class ZonedDemo {
    public static void main(String[] args) {
        ZoneId hcm = ZoneId.of("Asia/Ho_Chi_Minh");
        ZoneId ny = ZoneId.of("America/New_York");

        ZonedDateTime hanoiMeeting = ZonedDateTime.of(
                LocalDateTime.of(2025, 3, 10, 20, 0), hcm);
        System.out.println(hanoiMeeting);   // 2025-03-10T20:00+07:00[Asia/Ho_Chi_Minh]

        // Cùng thời điểm, xem ở New York
        ZonedDateTime inNy = hanoiMeeting.withZoneSameInstant(ny);
        System.out.println(inNy);           // 2025-03-10T09:00-04:00[America/New_York] (đã vào DST)

        // Giữ nguyên giờ "trên đồng hồ", đổi múi giờ -> thời điểm khác
        System.out.println(hanoiMeeting.withZoneSameLocal(ny)); // 2025-03-10T20:00-04:00[America/New_York]

        // Instant <-> ZonedDateTime
        Instant instant = hanoiMeeting.toInstant();
        System.out.println(instant);        // 2025-03-10T13:00:00Z
        System.out.println(instant.atZone(ZoneId.of("Asia/Tokyo"))); // 2025-03-10T22:00+09:00[Asia/Tokyo]

        // OffsetDateTime: chỉ có offset cố định — hay dùng cho API/DB
        OffsetDateTime odt = OffsetDateTime.of(2025, 3, 10, 20, 0, 0, 0, ZoneOffset.ofHours(7));
        System.out.println(odt);            // 2025-03-10T20:00+07:00

        // DST gap: ở New York, 2025-03-09 02:30 không tồn tại (đồng hồ nhảy 2:00 -> 3:00)
        ZonedDateTime gap = ZonedDateTime.of(LocalDateTime.of(2025, 3, 9, 2, 30), ny);
        System.out.println(gap);            // 2025-03-09T03:30-04:00[America/New_York] (tự dời lên)
    }
}
```

**Best practice:** **Lưu trữ & xử lý bằng UTC (`Instant`)**, chỉ chuyển sang `ZonedDateTime` ở tầng hiển thị cho người dùng. Không dùng `ZoneId.systemDefault()` một cách ngầm định trên server — chỉ định zone rõ ràng.

---

### Duration và Period

| | **Duration** | **Period** |
|---|---|---|
| Đo bằng | Giây + nano giây (giờ, phút, giây) | Năm, tháng, ngày |
| Dùng với | `Instant`, `LocalTime`, `LocalDateTime`, `ZonedDateTime` | `LocalDate` |
| Bản chất | Thời lượng **chính xác** (máy) | Khoảng **theo lịch** (con người) |
| ISO-8601 | `PT2H30M` | `P1Y2M3D` |
| Ví dụ | Timeout 30s, video dài 1h20m | Tuổi, hạn hợp đồng 6 tháng |

**Tại sao phải phân biệt?** "1 ngày" theo `Period` là "cùng giờ ngày hôm sau" — có thể là 23 hoặc 25 giờ khi chuyển DST; còn `Duration.ofDays(1)` luôn là đúng 24 giờ.

```java
import java.time.Duration;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.time.LocalTime;
import java.time.Period;
import java.time.ZoneId;
import java.time.ZonedDateTime;
import java.time.temporal.ChronoUnit;

public class DurationPeriodDemo {
    public static void main(String[] args) {
        // ---- Duration ----
        Duration d = Duration.between(LocalTime.of(8, 15), LocalTime.of(17, 45));
        System.out.println(d);                         // PT9H30M
        System.out.println(d.toMinutes());             // 570
        System.out.println(d.toHours() + "h " + d.toMinutesPart() + "m"); // 9h 30m (toXxxPart: Java 9+)

        Duration timeout = Duration.ofSeconds(90);
        System.out.println(timeout);                   // PT1M30S
        System.out.println(timeout.compareTo(Duration.ofMinutes(1)) > 0); // true
        System.out.println(Duration.parse("PT2H15M").plusMinutes(45));    // PT3H

        // ---- Period ----
        LocalDate birthday = LocalDate.of(2000, 5, 20);
        LocalDate today = LocalDate.of(2025, 3, 10);
        Period age = Period.between(birthday, today);
        System.out.println(age);                       // P24Y9M18D
        System.out.printf("%d tuổi %d tháng %d ngày%n", age.getYears(), age.getMonths(), age.getDays());

        Period contract = Period.ofMonths(6);
        System.out.println(today.plus(contract));      // 2025-09-10
        System.out.println(Period.parse("P1Y2M3D").getMonths()); // 2

        // Tổng số ngày: dùng ChronoUnit (Period.getDays() chỉ là phần "ngày" lẻ!)
        System.out.println(ChronoUnit.DAYS.between(birthday, today)); // 9060

        // ---- Khác biệt khi qua DST ----
        ZoneId ny = ZoneId.of("America/New_York");
        ZonedDateTime beforeDst = ZonedDateTime.of(LocalDateTime.of(2025, 3, 8, 12, 0), ny);
        System.out.println(beforeDst.plus(Period.ofDays(1)));    // 2025-03-09T12:00-04:00 (giữ giờ đồng hồ)
        System.out.println(beforeDst.plus(Duration.ofDays(1)));  // 2025-03-09T13:00-04:00 (đúng 24h)
    }
}
```

---

### DateTimeFormatter

**Là gì:** Lớp (immutable, **thread-safe**) để **format** (object → chuỗi) và **parse** (chuỗi → object) ngày giờ. Thay thế `SimpleDateFormat` (không thread-safe).

**Ba cách tạo formatter:**

```java
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.time.ZoneId;
import java.time.ZonedDateTime;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;
import java.time.format.FormatStyle;
import java.time.format.ResolverStyle;
import java.util.Locale;

public class FormatterDemo {
    // Tạo một lần, dùng lại nhiều lần (an toàn đa luồng)
    private static final DateTimeFormatter VN_DATE = DateTimeFormatter.ofPattern("dd/MM/yyyy");
    private static final DateTimeFormatter VN_DATETIME = DateTimeFormatter.ofPattern("dd/MM/yyyy HH:mm:ss");

    public static void main(String[] args) {
        LocalDateTime dt = LocalDateTime.of(2025, 3, 10, 14, 5, 9);

        // 1. Formatter định sẵn (ISO)
        System.out.println(dt.format(DateTimeFormatter.ISO_LOCAL_DATE_TIME)); // 2025-03-10T14:05:09
        System.out.println(DateTimeFormatter.ISO_LOCAL_DATE.format(dt));      // 2025-03-10

        // 2. Theo pattern
        System.out.println(dt.format(VN_DATETIME));                           // 10/03/2025 14:05:09
        System.out.println(dt.format(DateTimeFormatter.ofPattern("EEEE, dd MMMM yyyy", Locale.ENGLISH)));
        // Monday, 10 March 2025
        System.out.println(dt.format(DateTimeFormatter.ofPattern("hh:mm a", Locale.ENGLISH))); // 02:05 PM

        // 3. Theo style + Locale
        System.out.println(dt.format(DateTimeFormatter.ofLocalizedDate(FormatStyle.MEDIUM)
                .withLocale(Locale.US)));                                     // Mar 10, 2025

        // Parse
        LocalDate d = LocalDate.parse("25/12/2024", VN_DATE);
        System.out.println(d);                                                // 2024-12-25

        // Parse có múi giờ
        ZonedDateTime z = ZonedDateTime.parse("2025-03-10 20:00 Asia/Ho_Chi_Minh",
                DateTimeFormatter.ofPattern("yyyy-MM-dd HH:mm VV"));
        System.out.println(z.withZoneSameInstant(ZoneId.of("UTC")));          // 2025-03-10T13:00Z[UTC]

        // Xử lý chuỗi sai định dạng
        try {
            LocalDate.parse("2025-13-01");
        } catch (DateTimeParseException e) {
            System.out.println("Lỗi parse: " + e.getMessage());
        }

        // Kiểm tra nghiêm ngặt: STRICT yêu cầu 'u' (year) thay cho 'y' (year-of-era)
        DateTimeFormatter strict = DateTimeFormatter.ofPattern("dd/MM/uuuu")
                .withResolverStyle(ResolverStyle.STRICT);
        try {
            LocalDate.parse("31/02/2025", strict);
        } catch (DateTimeParseException e) {
            System.out.println("Ngày không hợp lệ: 31/02/2025");
        }
        System.out.println(LocalDate.parse("31/02/2025", VN_DATE)); // SMART (mặc định): 2025-02-28
    }
}
```

**Ký hiệu pattern hay dùng:**

| Ký hiệu | Ý nghĩa | Ví dụ |
|---|---|---|
| `yyyy` / `uuuu` | Năm (year-of-era / year) | `2025` |
| `MM` / `MMM` / `MMMM` | Tháng số / viết tắt / đầy đủ | `03` / `Mar` / `March` |
| `dd` | Ngày trong tháng | `10` |
| `EEE` / `EEEE` | Thứ viết tắt / đầy đủ | `Mon` / `Monday` |
| `HH` | Giờ 0–23 | `14` |
| `hh` + `a` | Giờ 1–12 + AM/PM | `02 PM` |
| `mm` | **Phút** | `05` |
| `ss` / `SSS` | Giây / mili giây | `09` / `123` |
| `VV` | Zone ID | `Asia/Ho_Chi_Minh` |
| `XXX` | Offset | `+07:00` |
| `'text'` | Văn bản cố định | `'lúc'` |

---

## ⚠️ Lỗi thường gặp

1. **Nhầm `mm` (phút) với `MM` (tháng)**, `HH` (24h) với `hh` (12h): `"dd/mm/yyyy"` cho ra phút ở vị trí tháng.
2. **Dùng `YYYY` (week-based-year)** thay vì `yyyy`: sai vào những ngày cuối tháng 12 (ví dụ 2024-12-30 format thành 2025).
3. **Quên gán kết quả**: `date.plusDays(1);` không làm gì — `java.time` là immutable.
4. **Dùng `LocalDateTime` để lưu thời điểm toàn cầu** (ví dụ `createdAt` trong hệ thống nhiều vùng) → mất thông tin múi giờ. Dùng `Instant` hoặc `OffsetDateTime`.
5. **`Period.getDays()` để lấy tổng số ngày** → chỉ trả phần ngày lẻ. Dùng `ChronoUnit.DAYS.between(a, b)`.
6. **`Duration.between(LocalDate, LocalDate)`** → `UnsupportedTemporalTypeException` (LocalDate không có giây). Dùng `Period` hoặc `ChronoUnit.DAYS`.
7. **Phụ thuộc `ZoneId.systemDefault()`** trên server → kết quả khác nhau giữa máy dev và production.
8. **Format tên tháng/thứ mà không chỉ định `Locale`** → kết quả phụ thuộc ngôn ngữ máy.
9. **Trộn API cũ và mới** không cần thiết — nếu bắt buộc, chuyển đổi bằng `date.toInstant()` và `Date.from(instant)`.

---

## 💼 Câu hỏi phỏng vấn

**1. Tại sao `java.time` tốt hơn `Date`/`Calendar`?**
<details><summary>Đáp án</summary>

Immutable và thread-safe, API rõ ràng (tháng từ 1), tách bạch các khái niệm (Instant, Local*, Zoned*), formatter thread-safe, hỗ trợ tốt múi giờ và DST, theo chuẩn ISO-8601.
</details>

**2. Khác nhau giữa `Instant`, `LocalDateTime`, `ZonedDateTime`?**
<details><summary>Đáp án</summary>

`Instant`: điểm tuyệt đối trên trục thời gian UTC. `LocalDateTime`: ngày giờ không có múi giờ nên không xác định được thời điểm tuyệt đối. `ZonedDateTime`: LocalDateTime + ZoneId, xác định được thời điểm tuyệt đối và tuân theo quy tắc DST.
</details>

**3. `Duration` và `Period` khác nhau thế nào?**
<details><summary>Đáp án</summary>

`Duration` đo lượng thời gian chính xác theo giây/nano (dùng cho time-based). `Period` đo theo năm/tháng/ngày của lịch (dùng cho `LocalDate`). Qua DST, cộng `Period.ofDays(1)` giữ nguyên giờ đồng hồ, còn `Duration.ofDays(1)` cộng đúng 24 giờ.
</details>

**4. `ZoneId` và `ZoneOffset` khác nhau?**
<details><summary>Đáp án</summary>

`ZoneOffset` là độ lệch cố định so với UTC (`+07:00`). `ZoneId` là vùng địa lý (`Europe/Paris`) có bộ quy tắc, offset có thể thay đổi theo mùa (DST) hoặc theo lịch sử. `ZoneOffset` là subclass của `ZoneId`.
</details>

**5. Vì sao `DateTimeFormatter` có thể khai báo `static final` dùng chung còn `SimpleDateFormat` thì không?**
<details><summary>Đáp án</summary>

`DateTimeFormatter` immutable và thread-safe. `SimpleDateFormat` có state nội bộ mutable (một `Calendar`), dùng chung giữa nhiều thread sẽ cho kết quả sai hoặc exception.
</details>

**6. Nên lưu thời gian vào database như thế nào?**
<details><summary>Đáp án</summary>

Thời điểm sự kiện nên lưu dạng UTC (`Instant`/`OffsetDateTime` ↔ `TIMESTAMP WITH TIME ZONE`). Chỉ dùng `LocalDate`/`LocalDateTime` cho giá trị vốn không gắn múi giờ (ngày sinh, lịch theo giờ địa phương). Chuyển sang múi giờ của người dùng khi hiển thị.
</details>

**7. `LocalDate.of(2024, 1, 31).plusMonths(1)` trả về gì?**
<details><summary>Đáp án</summary>

`2024-02-29` — vì tháng 2/2024 không có ngày 31, API điều chỉnh về ngày hợp lệ cuối cùng của tháng.
</details>

**8. Làm sao tính tuổi chính xác từ ngày sinh?**
<details><summary>Đáp án</summary>

`Period.between(birthDate, LocalDate.now(clock)).getYears()` hoặc `ChronoUnit.YEARS.between(birthDate, today)`. Truyền `Clock` vào để code dễ test.
</details>

---

## 🏋️ Bài tập

### Cơ bản
1. Nhập ngày sinh dạng `dd/MM/yyyy`, in ra tuổi (năm, tháng, ngày) và thứ trong tuần của ngày sinh.
2. In ra tất cả các ngày Chủ nhật trong tháng hiện tại.
3. Cho giờ vào ca và giờ tan ca (`LocalTime`), tính số giờ và phút làm việc.

### Trung bình
1. Viết hàm `long workingDaysBetween(LocalDate from, LocalDate to)` đếm số ngày làm việc (bỏ Thứ Bảy, Chủ nhật và một danh sách ngày lễ truyền vào).
2. Một cuộc họp 9:00 sáng giờ Hà Nội ngày 2025-11-03. In ra giờ tương ứng tại London, New York, Tokyo, Sydney với định dạng `EEE dd/MM HH:mm (VV)`.
3. Viết hàm parse chuỗi ngày chấp nhận nhiều định dạng (`dd/MM/yyyy`, `yyyy-MM-dd`, `dd-MM-yyyy`), ném exception rõ ràng nếu không khớp định dạng nào.

### Nâng cao
1. Viết class `SubscriptionService` dùng `java.time.Clock` được inject qua constructor, có method `isExpired(Instant start, Period plan, ZoneId zone)`. Viết test bằng `Clock.fixed(...)`.
2. Viết chương trình liệt kê các thời điểm chuyển DST trong năm 2025 của `America/New_York` và `Europe/Berlin` (gợi ý: `ZoneId.getRules().nextTransition(...)`), in ra offset trước và sau.
3. Mô phỏng hệ thống đặt lịch: người dùng ở nhiều múi giờ đăng ký khung giờ rảnh (local time + zone); tìm khung giờ giao nhau (dùng `Instant` để so sánh).

---

## 🔗 Tài liệu tham khảo

- [The Java Tutorials — Date Time](https://docs.oracle.com/javase/tutorial/datetime/index.html)
- [Java SE 21 API — package java.time](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/time/package-summary.html)
- [Java SE 21 API — DateTimeFormatter](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/time/format/DateTimeFormatter.html)
- [dev.java — The Date Time API](https://dev.java/learn/date-time/)
- [Baeldung — Introduction to the Java 8 Date/Time API](https://www.baeldung.com/java-8-date-time-intro)
