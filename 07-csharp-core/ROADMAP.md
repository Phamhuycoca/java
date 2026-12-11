# 🟣 C# Core Roadmap

**Learn • Practice • Build Better** (*C# cho Backend Engineer*)

> ⭐ = Must-know topic · Nền tảng: **.NET 10 (LTS), C# 14**. Tính năng mới từ C# 12 trở lên được ghi chú phiên bản ngay trong bài.

```
CƠ BẢN      [1] .NET Platform → [2] Cú pháp & Kiểu⭐ → [3] OOP⭐ → [3b] SOLID⭐ → [4] struct/record/enum → [5] String & Date/Time
                                                                                                    ↓
TRUNG CẤP   [10] LINQ⭐ ← [9] Delegate, Lambda & Event ← [8] Generics ← [7] Collections⭐ ← [6] Exception⭐
               ↓
NÂNG CAO    [11] Nullable & Pattern Matching⭐ → [12] Async/Await⭐ → [13] Concurrency → [14] Hiệu năng & Bộ nhớ 🏆
```

> Hàng thứ 2 trong hình được vẽ từ phải sang trái nhưng thứ tự học vẫn là 6 → 10.

---

## 🟢 Cấp độ 1: Cơ bản

## 1. .NET Platform & công cụ → [bài học](01-dotnet-platform.md)
- CLR, IL, JIT / Native AOT, GC tổng quan
- SDK vs Runtime, LTS vs STS
- `dotnet` CLI, file `.csproj`, NuGet
- IDE: Visual Studio, Rider, VS Code + C# Dev Kit

## 2. Cú pháp & hệ thống kiểu ⭐ → [bài học](02-syntax-types.md)
- Top-level statements, `var`, kiểu dựng sẵn
- **Value type vs Reference type**, boxing/unboxing
- `const` vs `readonly`
- Control flow, switch expression

## 3. OOP ⭐ → [bài học](03-oop.md)
- Class, **property** (auto, `init`, `required`), primary constructor
- Kế thừa, `virtual` / `override` / `sealed`, abstract, interface
- Static class, extension method
- SOLID cơ bản

## 3b. SOLID ⭐ → [bài học](03b-solid.md)
- 5 nguyên lý, mỗi nguyên lý: vi phạm → refactor, code **C# và Java** song song
- SRP theo actor, OCP với Strategy và khi nào `switch` vẫn đúng
- LSP qua ví dụ `Ebook`/`Book` và `ReadOnlyCollection`
- ISP với role interface, DIP vs DI vs IoC container
- Khi nào SOLID thành over-engineering; SOLID trong BookstoreApi

## 4. struct, record, enum → [bài học](04-struct-record-enum.md)
- `struct`, `readonly struct`
- `record`, `record struct`, biểu thức `with`, value equality
- `enum`, `[Flags]`, tuple

## 5. String & Date/Time → [bài học](05-string-datetime.md)
- Immutability, interpolation, raw string literal, `StringBuilder`
- `DateTime` vs `DateTimeOffset` vs `DateOnly` / `TimeOnly`
- `TimeProvider`, culture & format

## 🟡 Cấp độ 2: Trung cấp

## 6. Exception ⭐ → [bài học](06-exception.md)
- try / catch / finally, exception filter `when`
- `throw;` vs `throw ex;`, custom exception
- `using` & `IDisposable`
- Khi nào không dùng exception (Result pattern)

## 7. Collections ⭐ → [bài học](07-collections.md)
- `List<T>`, `Dictionary<TKey,TValue>`, `HashSet<T>`, `Queue` / `Stack`
- `IEnumerable` / `ICollection` / `IReadOnly*`
- Immutable & frozen collections, collection expression
- `Equals` / `GetHashCode`, `IComparer`

## 8. Generics → [bài học](08-generics.md)
- Generic class / method, constraint `where`
- Covariance / contravariance (`in` / `out`)
- Reified generics (khác type erasure của Java)

## 9. Delegate, Lambda & Event → [bài học](09-delegate-lambda-event.md)
- `delegate`, `Func` / `Action` / `Predicate`
- Lambda & closure, local function
- `event`

## 10. LINQ ⭐ → [bài học](10-linq.md)
- Method syntax vs query syntax
- Deferred execution, multiple enumeration
- `IEnumerable` vs `IQueryable` (cầu nối sang EF Core)

## 🔴 Cấp độ 3: Nâng cao

## 11. Nullable & Pattern Matching ⭐ → [bài học](11-nullable-pattern-matching.md)
- Nullable reference types, `?.`, `??`, `??=`, `!`
- Type / property / list / relational pattern
- Switch expression

## 12. Async/Await & Task ⭐ → [bài học](12-async-await.md)
- `Task`, `ValueTask`, state machine
- `CancellationToken`, `Task.WhenAll`, `IAsyncEnumerable`
- Lỗi kinh điển: `async void`, `.Result` / `.Wait()`, fire-and-forget

## 13. Concurrency & Parallel → [bài học](13-concurrency.md)
- Thread pool, `lock` / `Lock`, `Interlocked`, `SemaphoreSlim`
- Concurrent collections, `Channel<T>`
- `Parallel.ForEachAsync`

## 14. Hiệu năng & Bộ nhớ 🏆 → [bài học](14-performance-memory.md)
- GC generations, `IDisposable` & finalizer
- `Span<T>` / `Memory<T>`, `ArrayPool`
- BenchmarkDotNet
- File I/O & `System.Text.Json`

---

## ☕ Java → C# nhanh

Dành cho người đã học [Java Core](../01-java-core/ROADMAP.md). Người chưa biết Java có thể bỏ qua bảng này.

| Java | C# | Ghi chú |
|---|---|---|
| JVM / bytecode | CLR / IL | Cả hai đều JIT; .NET có thêm Native AOT |
| Maven / Gradle, `pom.xml` | `dotnet` CLI, `.csproj`, NuGet | |
| `int` + `Integer` | `int` (= `System.Int32`, là struct) | Không cần wrapper; generic dùng trực tiếp `List<int>` |
| getter / setter | property `{ get; set; }` | |
| Method mặc định virtual | Method mặc định **không** virtual | Phải khai báo `virtual` / `override` |
| `final` | `sealed` (class), `readonly` (field), `const` | |
| `record` | `record` / `record struct` | C# có thêm `with` |
| Checked exception | Không có | Mọi exception đều unchecked |
| try-with-resources | `using` | |
| Stream API | LINQ | LINQ còn dịch được sang SQL (`IQueryable`) |
| Functional interface | `delegate`, `Func<>`, `Action<>` | |
| Type erasure | Reified generics | `typeof(T)` dùng được lúc runtime |
| `Optional<T>` | Nullable reference types + `?.` / `??` | |
| `CompletableFuture`, virtual thread | `Task`, `async` / `await` | |
| `synchronized` | `lock` | |
| Jackson | `System.Text.Json` | |

---

🎯 **Master C# Core** | ⚡ **Build Strong Skills** | 🚀 **Be Ready for the Next Level** → [ASP.NET Core Roadmap](../08-aspnet-core/ROADMAP.md)
