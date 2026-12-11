# Bài 1: .NET Platform & công cụ

> Giai đoạn C#-1: C# Core · [Roadmap](ROADMAP.md) · [Bài sau →](02-syntax-types.md)

## 🎯 Mục tiêu

Sau bài này bạn sẽ:

- Hiểu một file `.cs` đi qua những bước nào để thành chương trình đang chạy: **C# → IL → JIT → mã máy**.
- Nắm các thành phần cốt lõi của runtime: **CLR**, **JIT** (tiered compilation, PGO), **Native AOT**, **GC** ở mức tổng quan.
- Phân biệt **.NET SDK** và **.NET Runtime**, biết chọn phiên bản theo chính sách **LTS/STS**.
- Dùng thành thạo `dotnet` CLI: tạo project, build, run, test, publish, thêm package NuGet.
- Đọc hiểu file `.csproj` kiểu SDK-style và các file cấu hình dùng chung (`global.json`, `Directory.Build.props`).
- Chọn và cài IDE phù hợp: Visual Studio, Rider, VS Code + C# Dev Kit.

---

## 🧰 Chuẩn bị

- Cài **.NET 10 SDK** (bản LTS) từ [dot.net](https://dotnet.microsoft.com/download). Kiểm tra:

```bash
dotnet --version         # 10.0.xxx
dotnet --list-sdks       # các SDK đã cài (cài song song được nhiều bản)
dotnet --list-runtimes   # các runtime đã cài
dotnet --info            # thông tin chi tiết: OS, RID, đường dẫn cài đặt
```

- Không cần biết trước Java. Nếu đã học [Java Platform](../01-java-core/01-java-platform.md), bạn sẽ thấy nhiều khái niệm tương đương.

---

## 📚 Lý thuyết

### Bức tranh tổng thể

**.NET** là nền tảng phát triển mã nguồn mở, đa nền tảng (Windows, Linux, macOS) của Microsoft. **C#** là ngôn ngữ chính chạy trên .NET (ngoài ra còn F#, VB.NET).

```
┌──────────────────────────────────────────────────────────────┐
│ .NET SDK                                                     │
│   dotnet CLI · Roslyn (C# compiler) · MSBuild · NuGet ·      │
│   templates · test runner · analyzers                        │
│  ┌────────────────────────────────────────────────────────┐  │
│  │ .NET Runtime                                           │  │
│  │   Base Class Library (System.*, System.Collections...) │  │
│  │  ┌──────────────────────────────────────────────────┐  │  │
│  │  │ CLR (Common Language Runtime)                    │  │  │
│  │  │   Type loader · JIT (RyuJIT) · GC ·              │  │  │
│  │  │   Exception handling · Thread pool · Security    │  │  │
│  │  └──────────────────────────────────────────────────┘  │  │
│  └────────────────────────────────────────────────────────┘  │
│  (ASP.NET Core Runtime = .NET Runtime + Microsoft.AspNetCore) │
└──────────────────────────────────────────────────────────────┘
```

Luồng từ source code đến lúc chạy:

```
Program.cs ──Roslyn (dotnet build)──► MyApp.dll  (IL + metadata)
                                          │
                       dotnet MyApp.dll   │  hoặc MyApp.exe (apphost)
                                          ▼
                                   CLR nạp assembly
                                          │ method được gọi lần đầu
                                          ▼
                       JIT: IL ──► mã máy (x64/ARM64) ──► CPU chạy
```

**Tại sao lại có bước trung gian IL?** Giống bytecode của Java: compiler không sinh mã cho một CPU cụ thể mà sinh **IL (Intermediate Language)**, còn gọi CIL/MSIL. Mỗi OS/CPU có CLR riêng biết dịch IL sang mã máy. Một file `.dll` build trên Windows chạy được trên Linux (miễn không gọi API riêng của OS).

> ☕ **So với Java:** CLR ≈ JVM, IL ≈ bytecode, assembly `.dll` ≈ file `.jar`/`.class`, BCL ≈ Java Class Library, NuGet ≈ Maven Central, `.csproj` + MSBuild ≈ `pom.xml` + Maven. Khác biệt lớn: CLR **không có interpreter**, method luôn được JIT trước khi chạy lần đầu (xem tiered compilation bên dưới).

---

### Assembly, IL và metadata

**Assembly** là đơn vị triển khai của .NET: một file `.dll` (thư viện hoặc ứng dụng) chứa:

| Thành phần | Nội dung |
|---|---|
| **IL code** | Lệnh trung gian cho từng method |
| **Metadata** | Mô tả đầy đủ mọi type, method, field, attribute → dùng cho reflection, IntelliSense |
| **Manifest** | Tên, version, danh sách assembly phụ thuộc |
| **Resources** | File nhúng (ảnh, chuỗi bản địa hóa…) |

Ví dụ một method C# và IL tương ứng (xem bằng ILSpy, dnSpy hoặc [sharplab.io](https://sharplab.io)):

```csharp
static int Add(int a, int b) => a + b;
```

```
.method private hidebysig static int32 Add(int32 a, int32 b) cil managed
{
    ldarg.0      // đẩy a lên evaluation stack
    ldarg.1      // đẩy b
    add          // cộng hai giá trị trên đỉnh stack
    ret
}
```

IL là ngôn ngữ dạng **stack machine**, gần với bytecode Java. Bạn hiếm khi đọc IL, nhưng biết nó tồn tại giúp hiểu các khái niệm như *boxing* (lệnh `box`), *async state machine*, hay "syntactic sugar" mà compiler sinh ra.

---

### CLR — Common Language Runtime

**Là gì:** môi trường thực thi của .NET. Nhiệm vụ chính:

- **Nạp type** từ assembly khi cần (lazy).
- **JIT** IL sang mã máy.
- **Quản lý bộ nhớ** (cấp phát + GC).
- **Type safety**: kiểm tra ép kiểu, chỉ số mảng (`IndexOutOfRangeException`), null (`NullReferenceException`).
- **Exception handling**, **thread pool**, interop với native code (P/Invoke).

Code chạy dưới CLR gọi là **managed code**. Code C/C++ gọi qua P/Invoke là **unmanaged code**.

---

### JIT: Tiered Compilation & Dynamic PGO

CLR biên dịch theo từng **method**, ở lần gọi đầu tiên. Để vừa khởi động nhanh vừa chạy nhanh, .NET dùng **tiered compilation** (bật mặc định):

```
Lần gọi đầu        Gọi nhiều (≥30 lần)           Kết quả
────────────       ─────────────────────         ───────────────────────────
Tier 0  ─────────► Tier 1 (instrumented) ───────► Tier 1 tối ưu hoàn toàn
JIT nhanh,         thu thập profile:             inline, devirtualize,
ít tối ưu          kiểu thật, nhánh hay đi       loop optimization dựa trên
                   (Dynamic PGO)                 dữ liệu chạy thật
```

- **Tier 0**: dịch cực nhanh, gần như không tối ưu → app khởi động nhanh.
- **Tier 1**: method "nóng" được dịch lại với tối ưu đầy đủ, chạy song song ở background thread.
- **Dynamic PGO** (Profile-Guided Optimization, mặc định từ .NET 8): dùng dữ liệu chạy thật để tối ưu (ví dụ: interface `IRepository` thực tế luôn là `SqlRepository` → gọi thẳng, inline).
- **OSR (On-Stack Replacement)**: method có vòng lặp dài đang chạy ở Tier 0 được "đổi ngựa giữa dòng" sang bản tối ưu.

> Hệ quả thực tế: **benchmark phải có warm-up**. Đo lần chạy đầu tiên là đo tốc độ JIT, không phải tốc độ code. Dùng [BenchmarkDotNet](https://benchmarkdotnet.org/) (sẽ học ở bài 14).

---

### ReadyToRun và Native AOT

Ngoài JIT, .NET có hai cách biên dịch trước (Ahead-of-Time):

| | **JIT (mặc định)** | **ReadyToRun (R2R)** | **Native AOT** |
|---|---|---|---|
| Biên dịch lúc | Runtime | Build + JIT bổ sung lúc chạy | Build hoàn toàn |
| Output | IL | IL + mã máy dựng sẵn | Một file native duy nhất |
| Cần runtime cài sẵn? | Có (hoặc self-contained) | Có (hoặc self-contained) | **Không** |
| Khởi động | Chậm nhất | Nhanh hơn | **Rất nhanh**, ít RAM |
| Throughput lâu dài | Tốt nhất (PGO) | Tốt (vẫn re-JIT lên Tier 1) | Tốt, nhưng không có Dynamic PGO |
| Giới hạn | Không | Không | Không reflection động, không `Assembly.Load`, cần trimming-safe |

```xml
<!-- Bật Native AOT trong .csproj -->
<PropertyGroup>
  <PublishAot>true</PublishAot>
</PropertyGroup>
```

```bash
dotnet publish -c Release -r linux-x64   # ra file thực thi native ./bin/Release/net10.0/linux-x64/publish/MyApp
```

**Khi nào dùng Native AOT:** CLI tool, serverless/function cần cold start nhanh, container nhỏ, microservice đơn giản dùng Minimal API. **Khi nào không:** app dùng nhiều reflection (EF Core vẫn còn giới hạn với AOT, một số thư viện cũ), hoặc chạy lâu dài nơi throughput quan trọng hơn startup. Chi tiết ở bài Container & CI/CD của giai đoạn ASP.NET Core.

> ☕ **So với Java:** Native AOT ≈ GraalVM Native Image; ReadyToRun gần với AppCDS/CRaC ở mục tiêu (giảm thời gian khởi động).

---

### GC — Garbage Collector (tổng quan)

.NET dùng **GC theo thế hệ (generational), có compact**. Ý tưởng: *đa số object chết trẻ*, nên dọn vùng object mới thường xuyên và rẻ, vùng object già hiếm khi.

```
Managed Heap
┌────────────┬────────────┬──────────────────────┐  ┌──────────────────────┐
│   Gen 0    │   Gen 1    │        Gen 2         │  │ LOH (≥ 85.000 bytes) │
│ object mới │ đệm giữa   │ object sống lâu      │  │ mảng/chuỗi lớn,      │
│ GC rất     │            │ (cache, singleton)   │  │ thu gom cùng Gen 2   │
│ thường     │            │ GC hiếm, tốn kém     │  └──────────────────────┘
└────────────┴────────────┴──────────────────────┘
  sống sót ──► thăng hạng ──►
```

| Chế độ | Đặc điểm | Mặc định cho |
|---|---|---|
| **Workstation GC** | Một heap, ưu tiên độ trễ thấp | App console, desktop |
| **Server GC** | Mỗi core một heap, throughput cao | ASP.NET Core |
| **DATAS** | Server GC tự co giãn số heap theo tải (tiết kiệm RAM trong container) | Bật mặc định với Server GC từ .NET 9 |

Những gì cần nhớ ở giai đoạn này:

- Bạn **không** tự giải phóng bộ nhớ managed. Nhưng **tài nguyên unmanaged** (file, socket, kết nối DB) phải giải phóng chủ động qua `IDisposable`/`using` (bài 6).
- Mỗi lần cấp phát đều có giá: code "nóng" cấp phát nhiều → GC chạy nhiều → độ trễ tăng. Kỹ thuật giảm allocation (`Span<T>`, `ArrayPool`) ở bài 14.
- Gọi `GC.Collect()` thủ công gần như luôn là sai.

> ☕ **So với Java:** Java có nhiều GC để chọn (G1, ZGC, Shenandoah, Parallel). .NET có một GC với vài chế độ (Workstation/Server, Concurrent/Background, DATAS); ít "núm vặn" hơn, thường không cần tuning.

---

### SDK vs Runtime

| | **.NET SDK** | **.NET Runtime** |
|---|---|---|
| Dùng để | **Phát triển**: build, test, publish | **Chạy** app đã build |
| Gồm | Runtime + compiler + CLI + MSBuild + templates | CLR + BCL |
| Cài ở | Máy dev, CI agent, image build (`sdk`) | Server/container chạy app (`runtime`, `aspnet`) |
| Version | `10.0.1xx`, `10.0.2xx`… (feature band) | `10.0.0`, `10.0.1`… |

Có ba loại runtime: **.NET Runtime** (console, worker), **ASP.NET Core Runtime** (web, có thêm `Microsoft.AspNetCore.App`), **Windows Desktop Runtime** (WinForms/WPF, ngoài phạm vi tài liệu).

Docker image tương ứng: `mcr.microsoft.com/dotnet/sdk:10.0` (stage build), `aspnet:10.0` (chạy Web API), `runtime-deps:10.0` (app self-contained/Native AOT). Chi tiết ở bài Container & CI/CD.

**Framework-dependent vs self-contained:**

- *Framework-dependent* (mặc định): output nhỏ, cần runtime cài sẵn trên máy đích.
- *Self-contained* (`--self-contained`): đóng gói luôn runtime → không cần cài gì, output lớn hơn.

**`global.json`** — ghim phiên bản SDK cho một repo, để mọi người và CI build giống nhau:

```json
{
  "sdk": {
    "version": "10.0.100",
    "rollForward": "latestFeature"
  }
}
```

---

### Chính sách phát hành: LTS và STS

.NET ra một bản major **mỗi tháng 11**:

| Loại | Phiên bản | Thời gian hỗ trợ |
|---|---|---|
| **LTS** (Long Term Support) | số chẵn: .NET 6, 8, **10** | 3 năm |
| **STS** (Standard Term Support) | số lẻ: .NET 7, 9, 11 | 24 tháng (kể từ .NET 9; trước đó 18 tháng) |

- .NET 10 (LTS) phát hành 11/2025, hỗ trợ đến 11/2028 → **lựa chọn mặc định cho dự án mới** trong tài liệu này.
- .NET 8 và .NET 9 đều hết hỗ trợ ngày 10/11/2026 → dự án đang dùng nên lên kế hoạch nâng cấp.
- Mỗi tháng có bản **patch** (thứ Ba tuần thứ hai, "Patch Tuesday") vá bảo mật → luôn dùng patch mới nhất.

Phiên bản C# đi kèm theo .NET (compiler chọn mặc định theo `TargetFramework`):

| .NET | C# | Một vài tính năng tiêu biểu |
|---|---|---|
| .NET 6 | C# 10 | `record struct`, global using, file-scoped namespace |
| .NET 7 | C# 11 | raw string literal, `required`, list pattern |
| .NET 8 | C# 12 | primary constructor, collection expression |
| .NET 9 | C# 13 | `params` collection, kiểu `Lock` mới |
| .NET 10 | C# 14 | extension members, từ khóa `field`, null-conditional assignment |

> Tài liệu này dùng C# 14 và ghi chú "C# 12+", "C# 13+", "C# 14+" ở tính năng mới, để bạn biết dự án .NET 8 có dùng được hay không. Không nên tự nâng `<LangVersion>` vượt quá version mặc định của target framework: một số tính năng cần runtime hỗ trợ.

---

### `dotnet` CLI

Mọi việc từ tạo project đến deploy đều làm được bằng CLI; IDE chỉ gọi lại các lệnh này.

```bash
# Tạo
dotnet new list                          # liệt kê template
dotnet new console -n Bookstore.Cli      # app console
dotnet new webapi  -n BookstoreApi       # Web API (giai đoạn 2)
dotnet new classlib -n Bookstore.Domain  # thư viện
dotnet new xunit   -n Bookstore.Tests    # project test

# Solution (.NET 10 mặc định sinh file .slnx dạng XML gọn hơn .sln)
dotnet new sln -n Bookstore
dotnet sln add Bookstore.Cli Bookstore.Domain Bookstore.Tests

# Tham chiếu & package
dotnet add Bookstore.Cli reference Bookstore.Domain
dotnet add Bookstore.Cli package Spectre.Console
dotnet list package --outdated           # package có bản mới
dotnet list package --vulnerable         # package có lỗ hổng đã biết

# Vòng đời
dotnet restore                           # tải package (build/run tự gọi)
dotnet build -c Release
dotnet run --project Bookstore.Cli -- --verbose   # sau "--" là tham số cho app
dotnet watch run                         # hot reload khi sửa code
dotnet test
dotnet publish -c Release -o ./out
dotnet format                            # format code theo .editorconfig

# Công cụ (.NET tool) — tương tự npm global package
dotnet tool install -g dotnet-ef         # CLI của EF Core
dotnet tool install -g dotnet-counters   # theo dõi GC, CPU, thread pool khi app đang chạy
```

**File-based app (.NET 10+):** chạy thẳng một file `.cs` không cần `.csproj`, tiện để thử nhanh hoặc viết script:

```csharp
// hello.cs
#:package Humanizer@2.14.1

using Humanizer;

Console.WriteLine($"Chào .NET {Environment.Version}");
Console.WriteLine(TimeSpan.FromMinutes(90).Humanize(precision: 2));   // "1 hour, 30 minutes"
```

```bash
dotnet run hello.cs
dotnet project convert hello.cs   # khi script lớn dần: chuyển thành project đầy đủ
```

> ☕ **So với Java:** `dotnet run hello.cs` tương tự `java Hello.java` (Java 11+), nhưng hỗ trợ cả khai báo package NuGet ngay trong file.

---

### Cấu trúc project và file `.csproj`

```bash
dotnet new console -n Bookstore.Cli
```

```
Bookstore.Cli/
├── Bookstore.Cli.csproj     ← cấu hình build (MSBuild)
├── Program.cs               ← entry point (top-level statements)
├── bin/                     ← output build (không commit)
└── obj/                     ← file trung gian, project.assets.json (không commit)
```

```xml
<Project Sdk="Microsoft.NET.Sdk">

  <PropertyGroup>
    <OutputType>Exe</OutputType>
    <TargetFramework>net10.0</TargetFramework>
    <ImplicitUsings>enable</ImplicitUsings>
    <Nullable>enable</Nullable>
    <!-- Khuyến nghị thêm cho dự án thật -->
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
  </PropertyGroup>

  <ItemGroup>
    <PackageReference Include="Spectre.Console" Version="0.50.0" />
    <ProjectReference Include="..\Bookstore.Domain\Bookstore.Domain.csproj" />
  </ItemGroup>

</Project>
```

| Thuộc tính | Ý nghĩa |
|---|---|
| `Sdk="Microsoft.NET.Sdk"` | SDK-style project: tự include mọi file `.cs` trong thư mục, không cần liệt kê. Web dùng `Microsoft.NET.Sdk.Web` |
| `TargetFramework` | Framework đích (TFM): `net10.0`, `net8.0`… Thư viện có thể multi-target: `<TargetFrameworks>net8.0;net10.0</TargetFrameworks>` |
| `ImplicitUsings` | Tự sinh `global using System; System.Linq; System.Collections.Generic;…` |
| `Nullable` | Bật **nullable reference types**: compiler cảnh báo khi có thể null (bài 11). Luôn bật |
| `OutputType` | `Exe` (ứng dụng) hoặc `Library` (mặc định) |

**Dùng chung cấu hình cho nhiều project** — đặt ở thư mục gốc repo, MSBuild tự nhặt:

```xml
<!-- Directory.Build.props: áp cho mọi project bên dưới -->
<Project>
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
  </PropertyGroup>
</Project>
```

```xml
<!-- Directory.Packages.props: Central Package Management, version package ở một chỗ -->
<Project>
  <PropertyGroup>
    <ManagePackageVersionsCentrally>true</ManagePackageVersionsCentrally>
  </PropertyGroup>
  <ItemGroup>
    <PackageVersion Include="Npgsql.EntityFrameworkCore.PostgreSQL" Version="10.0.0" />
    <PackageVersion Include="xunit.v3" Version="3.1.0" />
  </ItemGroup>
</Project>
```

Khi đó trong `.csproj` chỉ ghi `<PackageReference Include="xunit.v3" />` không kèm version.

---

### NuGet

**NuGet** là trình quản lý package của .NET; kho chính là [nuget.org](https://www.nuget.org).

- Package là file `.nupkg` (zip) chứa assembly cho một hoặc nhiều TFM.
- `dotnet restore` tải package về cache toàn cục (`~/.nuget/packages`), không copy vào project.
- Phụ thuộc bắc cầu (transitive) được resolve tự động; xem cây bằng `dotnet list package --include-transitive`.
- Có thể thêm feed riêng (Azure Artifacts, GitHub Packages) qua `nuget.config`.
- Bật **lock file** để restore tái lập được trên CI: `<RestorePackagesWithLockFile>true</RestorePackagesWithLockFile>`.

> ⚠️ Trước khi thêm package, kiểm tra **license**: vài thư viện phổ biến đã chuyển sang thương mại (ví dụ FluentAssertions v8, MassTransit v9). Tài liệu sẽ nhắc ở bài liên quan.

---

### Program.cs đầu tiên

```csharp
// Program.cs — top-level statements: không cần class Program / static void Main
using System.Runtime.InteropServices;

Console.WriteLine("Hello, .NET!");
Console.WriteLine($".NET version : {Environment.Version}");
Console.WriteLine($"OS           : {RuntimeInformation.OSDescription}");
Console.WriteLine($"Architecture : {RuntimeInformation.ProcessArchitecture}");
Console.WriteLine($"Server GC    : {System.Runtime.GCSettings.IsServerGC}");
Console.WriteLine($"Args         : {string.Join(", ", args)}");   // biến args có sẵn

return 0;   // exit code (tùy chọn)
```

Compiler sinh ra một class ẩn có method `Main` cho bạn. Chỉ **một file** trong project được dùng top-level statements. Chi tiết ở [bài 2](02-syntax-types.md).

---

### IDE

| IDE | Ưu điểm | Lưu ý |
|---|---|---|
| **Visual Studio 2026** (Windows) | Đầy đủ nhất: debugger, profiler, designer | Chỉ Windows; bản Community miễn phí cho cá nhân |
| **JetBrains Rider** | Đa nền tảng, refactor mạnh, quen thuộc với người dùng IntelliJ | Miễn phí cho mục đích phi thương mại |
| **VS Code + C# Dev Kit** | Nhẹ, đa nền tảng | C# Dev Kit dùng license của Visual Studio (miễn phí cho cá nhân); chỉ extension C# thì MIT |

Công cụ hữu ích khác: **ILSpy** (decompile xem IL/C#), **sharplab.io** (xem code C# được "hạ cấp" thành gì), **dotnet-counters / dotnet-trace / dotnet-dump** (chẩn đoán app đang chạy).

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Khắc phục |
|---|---|
| Nhầm SDK với Runtime: server chỉ có runtime mà chạy `dotnet build` | Máy build cần SDK; máy chạy chỉ cần runtime (hoặc publish self-contained) |
| Mỗi máy dev một version SDK → build ra kết quả khác | Ghim bằng `global.json` |
| Commit `bin/`, `obj/` lên git | Dùng `dotnet new gitignore` |
| Benchmark bằng `Stopwatch` một lần chạy | Có warm-up; dùng BenchmarkDotNet |
| Tắt `<Nullable>` cho đỡ cảnh báo | Bật và sửa cảnh báo: đó là bug null tiềm ẩn |
| Bật Native AOT cho app dùng nhiều reflection | Đọc cảnh báo trimming/AOT khi publish; chỉ bật khi thư viện hỗ trợ |
| Version package rải rác trong nhiều `.csproj` | Central Package Management (`Directory.Packages.props`) |
| Dùng tutorial .NET Framework (`packages.config`, `web.config`, `Startup.cs`) | Lọc tài liệu theo .NET 8+; .NET Framework 4.x là nền tảng cũ, chỉ Windows |

Best practices:

- ✅ Dự án mới chọn bản **LTS** mới nhất (.NET 10), cập nhật patch hàng tháng.
- ✅ Bật `Nullable`, `TreatWarningsAsErrors` ngay từ đầu (với project mới gần như không tốn công).
- ✅ Dùng `Directory.Build.props` + `.editorconfig` để thống nhất cấu hình và style cho cả solution.
- ✅ CI chạy `dotnet build`, `dotnet test`, `dotnet format --verify-no-changes`, `dotnet list package --vulnerable`.

---

## 💼 Câu hỏi phỏng vấn

**1. Mô tả quá trình từ file `.cs` đến khi chương trình chạy.**
<details><summary>Đáp án</summary>

Roslyn biên dịch C# thành **IL + metadata** đóng gói trong assembly (`.dll`). Khi chạy, host (`dotnet` hoặc apphost `.exe`) khởi động CLR, CLR nạp assembly, và khi một method được gọi lần đầu, **JIT** dịch IL của method đó sang mã máy của CPU hiện tại (Tier 0), sau đó method nóng được dịch lại tối ưu (Tier 1, có Dynamic PGO). Với Native AOT, toàn bộ bước dịch diễn ra lúc publish.
</details>

**2. .NET SDK và .NET Runtime khác nhau thế nào?**
<details><summary>Đáp án</summary>

Runtime (CLR + BCL) đủ để **chạy** app framework-dependent. SDK chứa runtime cộng thêm compiler, MSBuild, CLI, templates để **phát triển** (build, test, publish). Máy dev/CI cần SDK; server/container chạy app chỉ cần runtime (image `aspnet` cho Web API).
</details>

**3. Tiered compilation là gì, tại sao cần?**
<details><summary>Đáp án</summary>

JIT dịch method hai cấp: Tier 0 dịch nhanh ít tối ưu để app khởi động nhanh; method được gọi nhiều được dịch lại ở Tier 1 với tối ưu đầy đủ, dựa trên profile thu thập lúc chạy (Dynamic PGO). Nhờ đó cân bằng được startup và throughput. OSR cho phép thay bản tối ưu cho cả vòng lặp đang chạy dở.
</details>

**4. Native AOT khác JIT thế nào? Khi nào nên dùng?**
<details><summary>Đáp án</summary>

Native AOT biên dịch toàn bộ app sang mã máy lúc publish, ra một file native không cần runtime: khởi động rất nhanh, ít RAM, image nhỏ. Đổi lại không hỗ trợ code sinh động lúc runtime (reflection emit, nạp assembly động), cần thư viện trimming-safe và không có Dynamic PGO. Hợp cho CLI, serverless, microservice nhỏ; không hợp app phụ thuộc nhiều reflection.
</details>

**5. LTS và STS khác nhau ra sao? Dự án mới nên chọn bản nào?**
<details><summary>Đáp án</summary>

.NET ra bản major mỗi tháng 11. Bản chẵn là LTS, hỗ trợ 3 năm; bản lẻ là STS, hỗ trợ 24 tháng (từ .NET 9). Dự án production thường chọn LTS mới nhất (hiện là .NET 10) để ít phải nâng cấp; STS phù hợp khi cần tính năng mới và sẵn sàng nâng cấp thường xuyên.
</details>

**6. Server GC và Workstation GC khác nhau thế nào?**
<details><summary>Đáp án</summary>

Workstation GC dùng một heap, ưu tiên độ trễ thấp, hợp app desktop/console. Server GC tạo một heap và một GC thread cho mỗi core, throughput cao hơn nhưng tốn RAM hơn, mặc định cho ASP.NET Core. Từ .NET 9, DATAS bật mặc định với Server GC để tự điều chỉnh số heap theo tải, giảm RAM trong container.
</details>

**7. Framework-dependent và self-contained deployment khác nhau?**
<details><summary>Đáp án</summary>

Framework-dependent chỉ chứa assembly của app, cần runtime đúng version cài trên máy đích; output nhỏ, runtime được vá bảo mật tập trung. Self-contained đóng gói luôn runtime cho một RID cụ thể (`linux-x64`…), không cần cài gì trên máy đích nhưng output lớn và phải publish lại để nhận bản vá runtime.
</details>

---

## 🏋️ Bài tập

### Cơ bản
1. Cài .NET 10 SDK, chạy `dotnet --info`. Tạo app console `Bookstore.Cli` in ra version .NET, OS, kiến trúc CPU và chế độ GC (dùng đoạn `Program.cs` ở trên).
2. Viết file `hello.cs` và chạy bằng `dotnet run hello.cs` (.NET 10+). Thêm package `Humanizer` bằng chỉ thị `#:package`.

### Trung bình
1. Tạo solution `Bookstore` gồm 3 project: `Bookstore.Domain` (classlib), `Bookstore.Cli` (console, tham chiếu Domain), `Bookstore.Tests` (xunit, tham chiếu Domain). Đặt `Directory.Build.props` ở gốc bật `Nullable`, `TreatWarningsAsErrors` và xóa các thuộc tính trùng trong từng `.csproj`.
2. Chuyển sang Central Package Management. Thêm `global.json` ghim SDK. Chạy `dotnet build` và `dotnet test` từ thư mục gốc.
3. Mở `Bookstore.Domain.dll` bằng ILSpy (hoặc dán code vào sharplab.io), tìm IL của một method gán `int` vào biến `object` (`object o = 42;`) để thấy lệnh `box`.

### Nâng cao
1. Publish `Bookstore.Cli` theo 3 cách: framework-dependent, self-contained, Native AOT (`PublishAot`). So sánh kích thước output và thời gian khởi động (đo bằng `Measure-Command` trên PowerShell hoặc `time` trên Linux).
2. Viết một vòng lặp tính toán nặng, chạy với `DOTNET_TieredPGO=0` và mặc định; đo và giải thích sự khác biệt. Dùng `dotnet-counters monitor` quan sát số lần GC Gen 0/1/2 khi app cấp phát nhiều chuỗi.

---

## 🔗 Tài liệu tham khảo

- [Introduction to .NET](https://learn.microsoft.com/dotnet/core/introduction)
- [Common Language Runtime (CLR) overview](https://learn.microsoft.com/dotnet/standard/clr)
- [Managed execution process](https://learn.microsoft.com/dotnet/standard/managed-execution-process)
- [Tiered compilation](https://learn.microsoft.com/dotnet/core/runtime-config/compilation)
- [Native AOT deployment](https://learn.microsoft.com/dotnet/core/deploying/native-aot/)
- [Fundamentals of garbage collection](https://learn.microsoft.com/dotnet/standard/garbage-collection/fundamentals)
- [.NET CLI overview](https://learn.microsoft.com/dotnet/core/tools/)
- [File-based apps (.NET 10)](https://learn.microsoft.com/dotnet/core/sdk/file-based-apps)
- [.NET release policies (LTS/STS)](https://dotnet.microsoft.com/platform/support/policy/dotnet-core)
- [Central Package Management](https://learn.microsoft.com/nuget/consume-packages/central-package-management)
