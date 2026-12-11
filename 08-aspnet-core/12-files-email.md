# Bài 12: File & Email

> Giai đoạn C#-2: ASP.NET Core Backend · [← Bài trước](11-background-messaging.md) · [Roadmap](ROADMAP.md) · [Bài sau →](13-testing.md)

> **Project xuyên suốt – BookstoreApi:** admin cần tải **ảnh bìa** cho sách, khách cần xem ảnh đó; worker ở [Bài 11](11-background-messaging.md) cần thật sự **gửi email** xác nhận đơn hàng. Bài này thêm upload/download ảnh bìa qua abstraction `IFileStorage` (local disk khi dev, S3 khi production) và `IEmailSender` dùng **MailKit**, thử nghiệm với **Mailpit** chạy trong Docker.

## 🎯 Mục tiêu

- Nhận file bằng `IFormFile` trong Minimal API; giới hạn kích thước; kiểm tra loại file **bằng nội dung**, không tin `Content-Type`/tên file.
- Hiểu buffering vs streaming; khi nào cần đọc multipart thủ công.
- Trả file về client bằng `TypedResults.Stream`/`File`, hỗ trợ range request; biết pre-signed URL.
- Thiết kế `IFileStorage` với hai implementation: `LocalFileStorage` và `S3FileStorage`.
- Gửi email HTML bằng MailKit, cấu hình bằng Options, test local với Mailpit.

## 🧰 Chuẩn bị

**Trạng thái BookstoreApi trước bài này:** CRUD sách với EF Core + PostgreSQL, JWT + policy `AdminOnly`, `GlobalExceptionHandler` + ProblemDetails, `BookstoreOptions`; [Bài 11](11-background-messaging.md) đã thêm sự kiện `OrderPlaced`, `OrderPlacedHandler` gọi `IEmailSender` (chưa có implementation), RabbitMQ consumer và outbox.

```bash
dotnet add package MailKit           # MIT
dotnet add package AWSSDK.S3         # Apache-2.0 (chỉ cần khi dùng S3)

# Mailpit: SMTP giả ở cổng 1025, giao diện web ở http://localhost:8025
docker run -d --name mailpit -p 1025:1025 -p 8025:8025 axllent/mailpit
```

## 📚 Lý thuyết

### 1. Upload file: `IFormFile` và multipart

Client gửi file bằng `multipart/form-data`:

```
POST /api/books/42/cover
Content-Type: multipart/form-data; boundary=----X

------X
Content-Disposition: form-data; name="file"; filename="cover.png"
Content-Type: image/png

<bytes...>
------X--
```

Minimal API bind phần `name="file"` vào tham số `IFormFile file` (từ .NET 7). Một số điều cần biết:

| Thuộc tính / method | Ghi chú |
|---|---|
| `file.FileName` | Do client gửi — **không tin**, có thể là `../../web.config` |
| `file.ContentType` | Do client gửi — **không tin**, kiểm tra bằng magic bytes |
| `file.Length` | Kích thước byte |
| `file.OpenReadStream()` | Đọc nội dung dạng stream |
| `IFormFileCollection` | Nhiều file cùng lúc |

**Buffering:** với `IFormFile`, ASP.NET Core đọc **toàn bộ** body trước khi gọi handler — file ≤ 64 KB giữ trong RAM, lớn hơn thì ghi ra file tạm trên đĩa. Ổn cho ảnh bìa vài MB. Với file rất lớn (video, backup hàng GB) nên **streaming**: đọc `HttpRequest.Body` bằng `MultipartReader` và ghi thẳng tới storage, không qua file tạm.

```
 Buffered (IFormFile)                          Streaming (MultipartReader)
 client ──► Kestrel ──► [RAM / temp file] ──►  client ──► Kestrel ──► handler ──► S3/disk
                         handler đọc lại          (từng section, không giữ toàn bộ)
```

### 2. Giới hạn kích thước — nhiều tầng

| Tầng | Mặc định | Cách chỉnh |
|---|---|---|
| Kestrel `MaxRequestBodySize` | ~28.6 MB (30,000,000 byte) | `[RequestSizeLimit]`/`.WithMetadata(new RequestSizeLimitAttribute(...))` theo endpoint, hoặc `KestrelServerOptions.Limits` |
| `FormOptions.MultipartBodyLengthLimit` | 128 MB | `builder.Services.Configure<FormOptions>(...)` hoặc `[RequestFormLimits]` |
| Reverse proxy (Nginx `client_max_body_size`, Ingress) | 1 MB (Nginx) | Cấu hình proxy — hay bị quên! |
| Logic của bạn | — | Kiểm tra `file.Length` |

Đặt giới hạn **chặt ở endpoint** thay vì nới rộng toàn cục: kẻ tấn công không thể gửi 1 GB vào endpoint upload ảnh 2 MB.

### 3. Kiểm tra file an toàn

OWASP khuyến nghị cho file upload:

1. **Whitelist** loại file (jpeg, png), không blacklist.
2. Kiểm tra **file signature (magic bytes)**: PNG bắt đầu `89 50 4E 47 0D 0A 1A 0A`, JPEG bắt đầu `FF D8 FF`.
3. **Tự sinh tên lưu trữ** (GUID), không dùng `FileName` → tránh path traversal và ghi đè.
4. Lưu **ngoài `wwwroot`** (hoặc ở object storage), trả file qua endpoint có kiểm soát.
5. Giới hạn kích thước; với hệ thống nhạy cảm thì quét virus (ClamAV) trước khi cho phép tải.

### 4. Antiforgery và Minimal API

Từ .NET 8, endpoint Minimal API nhận `IFormFile`/form **tự yêu cầu antiforgery token** nếu app đăng ký antiforgery. BookstoreApi xác thực bằng **JWT trong header `Authorization`** (không dùng cookie) nên không có nguy cơ CSRF → gọi `.DisableAntiforgery()` trên endpoint upload. Nếu app dùng cookie auth thì **không** tắt, mà phải gửi token.

### 5. Download: stream, range, pre-signed URL

| Cách | Khi nào |
|---|---|
| `TypedResults.File(path/bytes/stream, contentType)` | File nhỏ, hoặc file trên đĩa (`PhysicalFile`) |
| `TypedResults.Stream(stream, contentType, enableRangeProcessing: true)` | Stream từ storage, không đọc hết vào RAM; hỗ trợ `Range` (tua video, tải tiếp) |
| Pre-signed URL (S3/Azure Blob SAS) + redirect | File lớn/nhiều traffic: client tải **trực tiếp** từ storage, API không tốn băng thông |

```csharp
// S3: tạo URL có hạn 10 phút, client GET trực tiếp từ S3
var url = await s3.GetPreSignedURLAsync(new GetPreSignedUrlRequest
{
    BucketName = bucket, Key = key, Verb = HttpVerb.GET,
    Expires = DateTime.UtcNow.AddMinutes(10)
});
return TypedResults.Redirect(url);
```

> ☕ **So với Spring:** `MultipartFile` ≈ `IFormFile`; `spring.servlet.multipart.max-file-size` ≈ `FormOptions`/`RequestSizeLimit`; `ResponseEntity<Resource>` ≈ `TypedResults.Stream`. Xem [Spring Bài 12](../02-spring-boot/12-file-handling.md).

### 6. Abstraction lưu trữ

```
                     ┌──────────────────┐
  BookCoverEndpoints │   IFileStorage   │ SaveAsync / OpenReadAsync / DeleteAsync
          ──────────►└────────┬─────────┘
                    ┌─────────┴─────────┐
          LocalFileStorage          S3FileStorage
          (dev, 1 instance)         (prod: S3, MinIO, Cloudflare R2…)
```

**Không lưu file trên đĩa của container ở production:** container là tạm thời (mất khi redeploy), và nhiều instance không chia sẻ đĩa. Dùng object storage (S3, Azure Blob, GCS). `LocalFileStorage` chỉ dùng cho dev/test. MinIO tương thích API S3 → chạy local được bằng Docker.

Không lưu file **trong DB** (cột `bytea`) trừ khi rất nhỏ: DB phình, backup chậm, tốn connection khi stream. DB chỉ lưu **key** (`Book.CoverKey`).

### 7. Gửi email: MailKit thay vì `System.Net.Mail.SmtpClient`

Microsoft đã đánh dấu `System.Net.Mail.SmtpClient` là **không khuyến nghị cho phát triển mới** (thiếu nhiều giao thức hiện đại) và chính tài liệu của nó gợi ý dùng **MailKit**. MailKit hỗ trợ đầy đủ async, STARTTLS/SSL, OAuth2, và đi kèm **MimeKit** để dựng message (HTML + text, attachment, inline image).

```
 IEmailSender ──► MailKitEmailSender ──SMTP──► Mailpit (dev, bắt mọi mail, xem ở :8025)
                                          └──► SendGrid / Amazon SES / Mailgun SMTP (prod)
```

Lưu ý production:

- Dùng nhà cung cấp email giao dịch (SES, SendGrid, Postmark…) — tự chạy SMTP server sẽ bị đánh spam.
- Cấu hình **SPF, DKIM, DMARC** cho domain gửi.
- Không gửi email trong request — đưa qua queue/outbox (Bài 11).
- Mật khẩu SMTP để ở user-secrets/Key Vault, không ở `appsettings.json`.

> ☕ **So với Spring:** `JavaMailSender` + Thymeleaf template ≈ MailKit + Razor/Fluid/Scriban template. Xem [Spring Bài 11](../02-spring-boot/11-mail-notification.md).

## 🛠️ Áp dụng vào BookstoreApi

| File | Thay đổi |
|---|---|
| `Features/Books/Book.cs` | **Sửa** – thêm `string? CoverKey` + migration `AddBookCover` |
| `Features/Books/BookCoverEndpoints.cs` | **Mới** – `PUT/GET /api/books/{id}/cover` |
| `Infrastructure/Storage/IFileStorage.cs`, `LocalFileStorage.cs`, `S3FileStorage.cs`, `StorageOptions.cs` | **Mới** |
| `Infrastructure/Email/IEmailSender.cs`, `MailKitEmailSender.cs`, `SmtpOptions.cs` | **Mới** – dùng bởi `OrderPlacedHandler` (Bài 11) |
| `Program.cs`, `appsettings*.json` | **Sửa** – đăng ký storage + email, map endpoint |

### Bước 1 – Storage

```csharp
// Infrastructure/Storage/IFileStorage.cs
namespace BookstoreApi.Infrastructure.Storage;

public sealed record StoredFile(Stream Content, string ContentType, long? Length);

public interface IFileStorage
{
    Task SaveAsync(string key, Stream content, string contentType, CancellationToken ct = default);
    Task<StoredFile?> OpenReadAsync(string key, CancellationToken ct = default);
    Task DeleteAsync(string key, CancellationToken ct = default);
}

public sealed class StorageOptions
{
    public const string Section = "Storage";
    public string Provider { get; set; } = "Local";            // Local | S3
    public string LocalRoot { get; set; } = "uploads";
    public string BucketName { get; set; } = "bookstore-covers";
    public long MaxCoverBytes { get; set; } = 2 * 1024 * 1024;  // 2 MB
}
```

```csharp
// Infrastructure/Storage/LocalFileStorage.cs
public sealed class LocalFileStorage(IOptions<StorageOptions> options, IWebHostEnvironment env) : IFileStorage
{
    private readonly string _root =
        Path.GetFullPath(Path.Combine(env.ContentRootPath, options.Value.LocalRoot));

    public async Task SaveAsync(string key, Stream content, string contentType, CancellationToken ct = default)
    {
        var path = ResolvePath(key);
        Directory.CreateDirectory(Path.GetDirectoryName(path)!);
        await using var file = new FileStream(path, FileMode.Create, FileAccess.Write, FileShare.None,
            bufferSize: 81920, useAsync: true);
        await content.CopyToAsync(file, ct);
    }

    public Task<StoredFile?> OpenReadAsync(string key, CancellationToken ct = default)
    {
        var path = ResolvePath(key);
        if (!File.Exists(path)) return Task.FromResult<StoredFile?>(null);

        Stream stream = new FileStream(path, FileMode.Open, FileAccess.Read, FileShare.Read,
            bufferSize: 81920, useAsync: true);
        var contentType = Path.GetExtension(path) == ".png" ? "image/png" : "image/jpeg";
        return Task.FromResult<StoredFile?>(new StoredFile(stream, contentType, stream.Length));
    }

    public Task DeleteAsync(string key, CancellationToken ct = default)
    {
        File.Delete(ResolvePath(key));
        return Task.CompletedTask;
    }

    // Chặn path traversal: key "../../etc/passwd" không được thoát khỏi _root
    private string ResolvePath(string key)
    {
        var full = Path.GetFullPath(Path.Combine(_root, key));
        if (!full.StartsWith(_root + Path.DirectorySeparatorChar, StringComparison.Ordinal))
            throw new InvalidOperationException("Invalid storage key");
        return full;
    }
}
```

```csharp
// Infrastructure/Storage/S3FileStorage.cs
using Amazon.S3;
using Amazon.S3.Model;

public sealed class S3FileStorage(IAmazonS3 s3, IOptions<StorageOptions> options) : IFileStorage
{
    private readonly string _bucket = options.Value.BucketName;

    public async Task SaveAsync(string key, Stream content, string contentType, CancellationToken ct = default)
        => await s3.PutObjectAsync(new PutObjectRequest
        {
            BucketName = _bucket, Key = key, InputStream = content,
            ContentType = contentType, AutoCloseStream = false
        }, ct);

    public async Task<StoredFile?> OpenReadAsync(string key, CancellationToken ct = default)
    {
        try
        {
            var response = await s3.GetObjectAsync(_bucket, key, ct);
            return new StoredFile(response.ResponseStream, response.Headers.ContentType, response.ContentLength);
        }
        catch (AmazonS3Exception ex) when (ex.StatusCode == System.Net.HttpStatusCode.NotFound)
        {
            return null;
        }
    }

    public Task DeleteAsync(string key, CancellationToken ct = default)
        => s3.DeleteObjectAsync(_bucket, key, ct);
}
```

`AmazonS3Client()` không tham số lấy credential theo chuỗi mặc định của AWS SDK (biến môi trường, profile, IAM role của EC2/ECS/EKS) → không cần để access key trong config.

### Bước 2 – Endpoint upload/download

```csharp
// Features/Books/BookCoverEndpoints.cs
public static class BookCoverEndpoints
{
    private static readonly Dictionary<string, (string Ext, byte[] Magic)> AllowedTypes = new()
    {
        ["image/jpeg"] = (".jpg", [0xFF, 0xD8, 0xFF]),
        ["image/png"]  = (".png", [0x89, 0x50, 0x4E, 0x47, 0x0D, 0x0A, 0x1A, 0x0A]),
    };

    public static RouteGroupBuilder MapBookCoverEndpoints(this RouteGroupBuilder group)
    {
        group.MapPut("/{id:int}/cover", UploadCoverAsync)
            .RequireAuthorization("AdminOnly")
            .DisableAntiforgery()                                          // JWT header, không cookie
            .WithMetadata(new RequestSizeLimitAttribute(3 * 1024 * 1024)); // Kestrel chặn sớm

        group.MapGet("/{id:int}/cover", DownloadCoverAsync);
        return group;
    }

    private static async Task<Results<NoContent, NotFound, ValidationProblem>> UploadCoverAsync(
        int id, IFormFile file, BookstoreDbContext db, IFileStorage storage,
        IOptions<StorageOptions> options, CancellationToken ct)
    {
        var book = await db.Books.FindAsync([id], ct);
        if (book is null) return TypedResults.NotFound();

        var errors = new Dictionary<string, string[]>();
        if (file.Length == 0 || file.Length > options.Value.MaxCoverBytes)
            errors["file"] = [$"Kích thước file phải trong khoảng 1 byte – {options.Value.MaxCoverBytes / 1024} KB."];
        else if (!AllowedTypes.TryGetValue(file.ContentType, out var type))
            errors["file"] = ["Chỉ chấp nhận image/jpeg hoặc image/png."];
        else if (!await HasValidSignatureAsync(file, type.Magic, ct))
            errors["file"] = ["Nội dung file không khớp với định dạng ảnh khai báo."];

        if (errors.Count > 0) return TypedResults.ValidationProblem(errors);

        var key = $"covers/{id}/{Guid.NewGuid():N}{AllowedTypes[file.ContentType].Ext}"; // KHÔNG dùng FileName

        await using (var stream = file.OpenReadStream())
            await storage.SaveAsync(key, stream, file.ContentType, ct);

        var oldKey = book.CoverKey;
        book.CoverKey = key;
        await db.SaveChangesAsync(ct);

        if (oldKey is not null) await storage.DeleteAsync(oldKey, ct);   // lưu mới thành công rồi mới xóa cũ
        return TypedResults.NoContent();
    }

    private static async Task<IResult> DownloadCoverAsync(
        int id, BookstoreDbContext db, IFileStorage storage, CancellationToken ct)
    {
        var key = await db.Books.Where(b => b.Id == id).Select(b => b.CoverKey).FirstOrDefaultAsync(ct);
        if (key is null) return TypedResults.NotFound();

        var file = await storage.OpenReadAsync(key, ct);
        if (file is null) return TypedResults.NotFound();

        // Stream thẳng ra response (framework dispose stream sau khi gửi xong)
        return TypedResults.Stream(file.Content, file.ContentType, enableRangeProcessing: file.Content.CanSeek);
    }

    private static async Task<bool> HasValidSignatureAsync(IFormFile file, byte[] magic, CancellationToken ct)
    {
        await using var stream = file.OpenReadStream();
        var header = new byte[magic.Length];
        var read = await stream.ReadAtLeastAsync(header, header.Length, throwOnEndOfStream: false, ct);
        return read == magic.Length && header.AsSpan().SequenceEqual(magic);
    }
}
```

Thử bằng curl:

```bash
curl -X PUT http://localhost:5000/api/books/1/cover \
     -H "Authorization: Bearer $ADMIN_TOKEN" \
     -F "file=@cover.png;type=image/png" -i          # 204 No Content

curl http://localhost:5000/api/books/1/cover -o downloaded.png
```

Upload file `.txt` đổi đuôi thành `.png` → 400 ProblemDetails với lỗi "Nội dung file không khớp…".

### Bước 3 – Email với MailKit

```csharp
// Infrastructure/Email/IEmailSender.cs
namespace BookstoreApi.Infrastructure.Email;

public sealed record EmailMessage(string To, string Subject, string HtmlBody, string? TextBody = null);

public interface IEmailSender
{
    Task SendAsync(EmailMessage message, CancellationToken ct = default);
}

public sealed class SmtpOptions
{
    public const string Section = "Smtp";
    public string Host { get; set; } = "localhost";
    public int Port { get; set; } = 1025;
    public bool UseStartTls { get; set; }
    public string? UserName { get; set; }
    public string? Password { get; set; }
    public string FromName { get; set; } = "Bookstore";
    public string FromAddress { get; set; } = "no-reply@bookstore.local";
}
```

```csharp
// Infrastructure/Email/MailKitEmailSender.cs
using MailKit.Net.Smtp;
using MailKit.Security;
using MimeKit;

public sealed class MailKitEmailSender(IOptions<SmtpOptions> options, ILogger<MailKitEmailSender> logger)
    : IEmailSender
{
    private readonly SmtpOptions _opt = options.Value;

    public async Task SendAsync(EmailMessage message, CancellationToken ct = default)
    {
        var mime = new MimeMessage();
        mime.From.Add(new MailboxAddress(_opt.FromName, _opt.FromAddress));
        mime.To.Add(MailboxAddress.Parse(message.To));
        mime.Subject = message.Subject;
        mime.Body = new BodyBuilder
        {
            HtmlBody = message.HtmlBody,
            TextBody = message.TextBody ?? "Vui lòng xem email ở chế độ HTML."
        }.ToMessageBody();

        using var client = new SmtpClient();   // MailKit.Net.Smtp.SmtpClient
        var security = _opt.UseStartTls ? SecureSocketOptions.StartTls : SecureSocketOptions.None;
        await client.ConnectAsync(_opt.Host, _opt.Port, security, ct);

        if (!string.IsNullOrEmpty(_opt.UserName))
            await client.AuthenticateAsync(_opt.UserName, _opt.Password, ct);

        await client.SendAsync(mime, ct);
        await client.DisconnectAsync(quit: true, ct);

        logger.LogInformation("Email '{Subject}' sent to {To}", message.Subject, message.To);
    }
}
```

> Mỗi email mở một kết nối SMTP — đủ cho lưu lượng vừa phải. Gửi hàng nghìn email/phút thì giữ kết nối và gửi theo lô, hoặc dùng HTTP API của nhà cung cấp.

### Bước 4 – Đăng ký và cấu hình

```csharp
// Program.cs
builder.Services.Configure<StorageOptions>(builder.Configuration.GetSection(StorageOptions.Section));
builder.Services.Configure<SmtpOptions>(builder.Configuration.GetSection(SmtpOptions.Section));
builder.Services.AddTransient<IEmailSender, MailKitEmailSender>();

if (builder.Configuration["Storage:Provider"] == "S3")
{
    builder.Services.AddSingleton<IAmazonS3>(_ => new AmazonS3Client());
    builder.Services.AddSingleton<IFileStorage, S3FileStorage>();
}
else
{
    builder.Services.AddSingleton<IFileStorage, LocalFileStorage>();
}

// ...
var books = app.MapGroup("/api/books").WithTags("Books");
books.MapBookEndpoints();        // CRUD có sẵn
books.MapBookCoverEndpoints();   // mới
```

```json
// appsettings.Development.json
{
  "Storage": { "Provider": "Local", "LocalRoot": "uploads", "MaxCoverBytes": 2097152 },
  "Smtp": { "Host": "localhost", "Port": 1025, "UseStartTls": false }
}
```

Thêm `uploads/` vào `.gitignore`. Đặt một đơn hàng → mở http://localhost:8025 thấy email "xác nhận đơn hàng #…" do worker Bài 11 gửi.

## ⚠️ Lỗi thường gặp & Best practices

- **Dùng `file.FileName` làm đường dẫn lưu** → path traversal, ghi đè file của người khác, tên chứa ký tự lạ. Luôn tự sinh key.
- **Tin `Content-Type`** → kẻ xấu upload `.html`/`.svg` chứa script với `image/png`. Kiểm tra magic bytes; không cho phép SVG nếu không sanitize.
- **Lưu vào `wwwroot`** → file được phục vụ trực tiếp, có thể bị thực thi/khai thác.
- **`file.CopyToAsync(memoryStream)` rồi `ToArray()`** cho file lớn → RAM tăng vọt, dính Large Object Heap. Stream thẳng tới đích.
- **Quên giới hạn ở reverse proxy** → endpoint chấp nhận 3 MB nhưng Nginx/Ingress trả 413 ở 1 MB.
- **Lưu file trên filesystem của container** ở production → mất khi redeploy, không chia sẻ giữa replica.
- **Dùng `System.Net.Mail.SmtpClient`** cho code mới → API cũ, không khuyến nghị; dùng MailKit.
- **Gửi email đồng bộ trong request** → chậm, lỗi SMTP thành lỗi 500. Đưa qua queue.
- Best practice: ảnh công khai (bìa sách) nên đặt sau **CDN**; thêm `Cache-Control` và ETag.
- Best practice: xóa file cũ **sau** khi DB đã cập nhật thành công; nếu lỗi giữa chừng chỉ để lại file "mồ côi" (dọn bằng job), không bao giờ để DB trỏ tới file không tồn tại.

## 💼 Câu hỏi phỏng vấn

1. `IFormFile` có giữ cả file trong RAM không?
<details><summary>Đáp án</summary>

Không hoàn toàn. Khi bind `IFormFile`, ASP.NET Core đọc toàn bộ request body trước khi chạy handler: phần nhỏ (≤ 64 KB) giữ trong bộ nhớ, lớn hơn được ghi ra file tạm (`ASPNETCORE_TEMP` hoặc thư mục temp). Vì vậy nó "buffered" — với file rất lớn nên streaming bằng `MultipartReader` để tránh tốn đĩa/RAM và thời gian ghi tạm.
</details>

2. Làm sao kiểm tra một file upload thật sự là ảnh PNG?
<details><summary>Đáp án</summary>

Không dựa vào phần mở rộng hay `Content-Type` (client tự đặt). Đọc vài byte đầu và so với file signature (PNG: `89 50 4E 47 0D 0A 1A 0A`). Chặt hơn: decode ảnh bằng thư viện xử lý ảnh (ImageSharp, SkiaSharp), re-encode để loại bỏ metadata/payload ẩn, giới hạn kích thước pixel.
</details>

3. Có những giới hạn kích thước request nào trong ASP.NET Core?
<details><summary>Đáp án</summary>

Kestrel `MaxRequestBodySize` (mặc định ~28.6 MB), chỉnh theo endpoint bằng `RequestSizeLimitAttribute`/`DisableRequestSizeLimit`; `FormOptions.MultipartBodyLengthLimit` (128 MB) và các giới hạn form khác; IIS có `maxAllowedContentLength`; reverse proxy (Nginx 1 MB mặc định). Cộng thêm kiểm tra `file.Length` trong code.
</details>

4. Vì sao không nên lưu file upload trên đĩa của container?
<details><summary>Đáp án</summary>

Filesystem của container là tạm thời: mất khi container bị tạo lại (deploy, crash, reschedule). Khi scale nhiều replica, mỗi replica có đĩa riêng → file upload ở replica A không đọc được từ replica B. Dùng object storage (S3, Azure Blob) hoặc ít nhất volume dùng chung (ReadWriteMany) — object storage rẻ, bền, có CDN, pre-signed URL.
</details>

5. Pre-signed URL là gì, khi nào dùng?
<details><summary>Đáp án</summary>

URL tạm thời có chữ ký, cho phép client GET/PUT trực tiếp một object trên S3 (Azure: SAS token) trong khoảng thời gian giới hạn mà không cần credential. Dùng khi file lớn/nhiều traffic để API không phải làm trung gian băng thông; cũng dùng cho upload trực tiếp (client PUT lên S3, sau đó báo API key để lưu).
</details>

6. Vì sao không dùng `System.Net.Mail.SmtpClient`?
<details><summary>Đáp án</summary>

Microsoft ghi rõ trong tài liệu rằng `SmtpClient` không được khuyến nghị cho phát triển mới vì không hỗ trợ nhiều giao thức hiện đại, và gợi ý MailKit. MailKit có async thực sự, hỗ trợ STARTTLS/SSL, OAuth2, pipelining, và MimeKit xây message chuẩn MIME tốt hơn.
</details>

7. Tại sao endpoint upload cần `.DisableAntiforgery()` trong BookstoreApi?
<details><summary>Đáp án</summary>

Từ .NET 8, Minimal API endpoint bind form/`IFormFile` tự động yêu cầu xác thực antiforgery khi antiforgery được đăng ký. Antiforgery chống CSRF — kiểu tấn công lợi dụng cookie mà trình duyệt tự gửi. BookstoreApi xác thực bằng JWT trong header `Authorization`, trình duyệt không tự đính kèm, nên CSRF không áp dụng và có thể tắt. Nếu dùng cookie authentication thì phải giữ antiforgery.
</details>

## 🏋️ Bài tập

**Cơ bản**
- Cài endpoint upload/download ảnh bìa; thử upload file 5 MB (bị chặn), file `.txt` đổi tên `.png` (400), ảnh hợp lệ (204).
- Chạy Mailpit, đặt hàng và xem email xác nhận trong giao diện web.

**Trung bình**
- Thêm hỗ trợ WebP (magic bytes `RIFF....WEBP`) và trả `Cache-Control: public, max-age=86400` + ETag khi download.
- Chạy MinIO bằng Docker, cấu hình `AmazonS3Client` với `ServiceURL = http://localhost:9000`, `ForcePathStyle = true`, chuyển `Storage:Provider` sang `S3`.
- Viết email HTML bằng template (Razor `HtmlRenderer` hoặc Scriban), có danh sách sách trong đơn.

**Nâng cao**
- Endpoint `POST /api/books/import` nhận CSV hàng trăm MB bằng `MultipartReader` + streaming parse, không dùng `IFormFile`.
- Luồng upload trực tiếp: API cấp pre-signed PUT URL, client upload lên S3/MinIO, rồi gọi API xác nhận; API kiểm tra object tồn tại và magic bytes trước khi gán `CoverKey`.
- Job dọn file mồ côi: liệt kê object trong `covers/`, xóa những key không còn được `Book.CoverKey` nào tham chiếu.

## 🔗 Tài liệu tham khảo

- [Upload files in ASP.NET Core](https://learn.microsoft.com/aspnet/core/mvc/models/file-uploads)
- [Minimal APIs – file uploads with IFormFile](https://learn.microsoft.com/aspnet/core/fundamentals/minimal-apis/parameter-binding#binding-to-forms-with-iformcollection-iformfile-and-iformfilecollection)
- [Antiforgery with Minimal APIs](https://learn.microsoft.com/aspnet/core/security/anti-request-forgery#antiforgery-with-minimal-apis)
- [Kestrel limits](https://learn.microsoft.com/aspnet/core/fundamentals/servers/kestrel/options)
- [OWASP File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
- [AWS SDK for .NET – Amazon S3](https://docs.aws.amazon.com/sdk-for-net/v3/developer-guide/s3-apis-intro.html)
- [SmtpClient remarks (khuyến nghị dùng MailKit)](https://learn.microsoft.com/dotnet/api/system.net.mail.smtpclient#remarks)
- [MailKit](https://github.com/jstedfast/MailKit) · [Mailpit](https://mailpit.axllent.org/)
