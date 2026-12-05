# Bài 12: File Handling

> Giai đoạn 2: Spring Boot Backend · [← Bài trước](11-mail-notification.md) · [Roadmap](ROADMAP.md) · [Bài sau →](13-testing.md)

> **Project xuyên suốt – BookStore API:** admin upload **ảnh bìa sách** (`PUT /api/books/{id}/cover`), khách tải **hoá đơn PDF**, admin import danh sách sách từ file CSV. File phải được kiểm tra an toàn và lưu ở object storage chứ không nằm trong ổ đĩa của server.

## 🎯 Mục tiêu

- Nhận file upload bằng `MultipartFile`, cấu hình giới hạn kích thước, validate loại file thật sự.
- Lưu file lên **AWS S3** bằng **AWS SDK for Java v2**.
- Dùng **Cloudinary** cho ảnh (resize, crop, CDN).
- Chạy **MinIO** làm S3 tương thích cho môi trường dev / on-premise.
- Dùng **Pre-signed URL** để client upload/download trực tiếp với storage, không đi qua server.

## 🧰 Chuẩn bị

```xml
<!-- AWS SDK v2: dùng BOM để đồng bộ version -->
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>software.amazon.awssdk</groupId>
            <artifactId>bom</artifactId>
            <version>2.29.0</version>  <!-- kiểm tra bản mới nhất trên Maven Central -->
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <dependency>
        <groupId>software.amazon.awssdk</groupId>
        <artifactId>s3</artifactId>
    </dependency>

    <!-- Cloudinary (bản dùng Apache HttpClient 5) -->
    <dependency>
        <groupId>com.cloudinary</groupId>
        <artifactId>cloudinary-http5</artifactId>
        <version>2.0.0</version>
    </dependency>

    <!-- Phát hiện MIME type thật dựa trên nội dung file -->
    <dependency>
        <groupId>org.apache.tika</groupId>
        <artifactId>tika-core</artifactId>
        <version>2.9.2</version>
    </dependency>
</dependencies>
```

> Nếu đã có `<dependencyManagement>` (ví dụ khi dùng `spring-boot-starter-parent`), chỉ cần thêm phần `<dependency>` của BOM vào trong khối đó.

MinIO chạy bằng Docker (console tại `http://localhost:9001`):

```bash
docker run -d --name minio -p 9000:9000 -p 9001:9001 \
  -e MINIO_ROOT_USER=minioadmin -e MINIO_ROOT_PASSWORD=minioadmin \
  minio/minio server /data --console-address ":9001"
```

## 📚 Lý thuyết

### Kiến trúc lưu file

```
❌ Lưu vào ổ đĩa server:
   Client ─▶ App(instance A) ─▶ /var/uploads   (instance B không thấy file; container restart là mất)

✅ Object storage:
   Client ─▶ App ─▶ S3 / MinIO / Cloudinary        DB chỉ lưu "key" hoặc URL
                       │
                       └─▶ CDN ─▶ Client (đọc ảnh nhanh)

✅✅ Pre-signed URL:
   Client ─(1) xin URL──▶ App ─(2) ký URL──▶ Client ─(3) PUT file trực tiếp──▶ S3
```

| Lựa chọn | Phù hợp | Ghi chú |
|----------|---------|---------|
| Ổ đĩa local | Demo, app 1 instance | Không scale, mất khi container bị thay |
| AWS S3 | File bất kỳ, quy mô lớn | Bền vững cao, rẻ, kết hợp CloudFront |
| MinIO | Dev local, on-premise | API tương thích S3 |
| Cloudinary | Ảnh/video cần biến đổi | Resize/crop/format qua URL, có CDN sẵn |

### MultipartFile

**Là gì:** interface đại diện cho file được upload qua request `multipart/form-data`. Spring Boot tự cấu hình `MultipartResolver` (Servlet).

#### Giới hạn kích thước

```yaml
spring:
  servlet:
    multipart:
      enabled: true
      max-file-size: 5MB        # mỗi file
      max-request-size: 20MB    # tổng request (nhiều file + field)
      file-size-threshold: 1MB  # lớn hơn ngưỡng này sẽ ghi tạm ra đĩa thay vì giữ trong RAM
```

Vượt giới hạn → `MaxUploadSizeExceededException`. Xử lý trong `@RestControllerAdvice` ([Bài 5](05-exception-handling.md)):

```java
@ExceptionHandler(MaxUploadSizeExceededException.class)
public ProblemDetail handleMaxSize(MaxUploadSizeExceededException ex) {
    ProblemDetail pd = ProblemDetail.forStatusAndDetail(HttpStatus.PAYLOAD_TOO_LARGE,
            "File vượt quá dung lượng cho phép (5MB)");
    pd.setTitle("File quá lớn");
    return pd;
}
```

> Nếu chạy sau Nginx, Nginx cũng có giới hạn riêng `client_max_body_size` (mặc định 1m) → phải cấu hình cả hai ([Bài 17](17-deploy-to-cloud.md)).

#### Controller upload

```java
@RestController
@RequestMapping("/api/books")
@RequiredArgsConstructor
public class BookCoverController {

    private final BookCoverService coverService;

    @PutMapping(path = "/{id}/cover", consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
    @PreAuthorize("hasRole('ADMIN')")
    public CoverResponse uploadCover(@PathVariable Long id,
                                     @RequestPart("file") MultipartFile file) {
        return coverService.upload(id, file);
    }

    // Nhiều file + dữ liệu JSON đi kèm
    @PostMapping(path = "/{id}/gallery", consumes = MediaType.MULTIPART_FORM_DATA_VALUE)
    public List<String> uploadGallery(@PathVariable Long id,
                                      @RequestPart("files") List<MultipartFile> files,
                                      @RequestPart("meta") @Valid GalleryMeta meta) { ... }
}
```

Thử bằng curl:

```bash
curl -X PUT http://localhost:8080/api/books/1/cover \
  -H "Authorization: Bearer $TOKEN" \
  -F "file=@clean-code.jpg"
```

Các method hay dùng: `getOriginalFilename()`, `getContentType()`, `getSize()`, `isEmpty()`, `getInputStream()`, `getBytes()`, `transferTo(Path)`.

#### Validate an toàn

**Không tin** `getOriginalFilename()` và `getContentType()` — cả hai do client gửi lên, có thể giả mạo. Kẻ tấn công đổi `shell.jsp` thành `cover.jpg` là qua được kiểm tra đuôi file.

```java
@Component
public class ImageFileValidator {

    private static final Set<String> ALLOWED_TYPES = Set.of("image/jpeg", "image/png", "image/webp");
    private static final long MAX_SIZE = 5 * 1024 * 1024;
    private final Tika tika = new Tika();

    public String validate(MultipartFile file) {
        if (file == null || file.isEmpty()) {
            throw new InvalidFileException("File rỗng");
        }
        if (file.getSize() > MAX_SIZE) {
            throw new InvalidFileException("File vượt quá 5MB");
        }
        String detected;
        try (InputStream in = file.getInputStream()) {
            detected = tika.detect(in);          // đọc "magic bytes" ở đầu file
        } catch (IOException e) {
            throw new InvalidFileException("Không đọc được file");
        }
        if (!ALLOWED_TYPES.contains(detected)) {
            throw new InvalidFileException("Chỉ chấp nhận JPEG, PNG, WEBP (phát hiện: " + detected + ")");
        }
        return detected;
    }
}
```

Đặt tên file phía server, **không dùng tên gốc** làm đường dẫn (chống path traversal `../../etc/passwd` và trùng tên):

```java
String ext = switch (contentType) {
    case "image/png" -> ".png";
    case "image/webp" -> ".webp";
    default -> ".jpg";
};
String key = "books/%d/cover/%s%s".formatted(bookId, UUID.randomUUID(), ext);
```

Nếu buộc phải lưu local, chuẩn hoá và kiểm tra đường dẫn:

```java
Path root = Paths.get("uploads").toAbsolutePath().normalize();
Path target = root.resolve(key).normalize();
if (!target.startsWith(root)) {
    throw new InvalidFileException("Đường dẫn không hợp lệ");
}
Files.createDirectories(target.getParent());
try (InputStream in = file.getInputStream()) {
    Files.copy(in, target, StandardCopyOption.REPLACE_EXISTING);
}
```

Checklist validate:

| Kiểm tra | Mục đích |
|----------|---------|
| Kích thước | Chống DoS, đầy ổ đĩa |
| MIME type thật (magic bytes) | Chống giả mạo đuôi file |
| Tên file do server sinh | Chống path traversal, ghi đè |
| Kích thước ảnh (pixel) | Chống "decompression bomb" |
| Quét virus (ClamAV) | File do người dùng chia sẻ cho người khác |
| Trả file với `Content-Disposition: attachment` | Tránh trình duyệt thực thi HTML/SVG độc hại |

### AWS S3 (AWS SDK v2)

**Là gì:** Simple Storage Service — lưu object (file) trong **bucket**, mỗi object có **key** (ví dụ `books/1/cover/abc.jpg`).

**Credentials:** SDK v2 dùng *default credentials provider chain*: biến môi trường `AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY`, file `~/.aws/credentials`, IAM role của EC2/ECS... Trên cloud nên dùng **IAM role**, không hard-code key.

```yaml
bookstore:
  storage:
    bucket: bookstore-files-prod
    region: ap-southeast-1
    endpoint:            # để trống với AWS thật; điền http://localhost:9000 khi dùng MinIO
```

```java
@ConfigurationProperties(prefix = "bookstore.storage")
public record StorageProperties(String bucket, String region, URI endpoint) {}
```

```java
@Configuration
@EnableConfigurationProperties(StorageProperties.class)
public class S3Config {

    @Bean
    S3Client s3Client(StorageProperties props) {
        S3ClientBuilder builder = S3Client.builder()
                .region(Region.of(props.region()));
        if (props.endpoint() != null) {           // MinIO / S3-compatible
            builder.endpointOverride(props.endpoint())
                   .forcePathStyle(true);
        }
        return builder.build();
    }

    @Bean
    S3Presigner s3Presigner(StorageProperties props) {
        S3Presigner.Builder builder = S3Presigner.builder()
                .region(Region.of(props.region()));
        if (props.endpoint() != null) {
            builder.endpointOverride(props.endpoint())
                   .serviceConfiguration(S3Configuration.builder().pathStyleAccessEnabled(true).build());
        }
        return builder.build();
    }
}
```

Service lưu trữ:

```java
@Service
@RequiredArgsConstructor
public class S3StorageService {

    private final S3Client s3;
    private final StorageProperties props;

    public String upload(String key, MultipartFile file, String contentType) {
        PutObjectRequest request = PutObjectRequest.builder()
                .bucket(props.bucket())
                .key(key)
                .contentType(contentType)
                .build();
        try (InputStream in = file.getInputStream()) {
            s3.putObject(request, RequestBody.fromInputStream(in, file.getSize()));
        } catch (IOException e) {
            throw new StorageException("Upload thất bại", e);
        }
        return key;
    }

    public ResponseBytes<GetObjectResponse> download(String key) {
        return s3.getObjectAsBytes(GetObjectRequest.builder()
                .bucket(props.bucket()).key(key).build());
    }

    public void delete(String key) {
        s3.deleteObject(DeleteObjectRequest.builder()
                .bucket(props.bucket()).key(key).build());
    }
}
```

Trả file về client:

```java
@GetMapping("/api/orders/{id}/invoice")
public ResponseEntity<byte[]> invoice(@PathVariable Long id) {
    String key = orderService.invoiceKey(id);                 // kiểm tra quyền sở hữu đơn bên trong
    ResponseBytes<GetObjectResponse> obj = storage.download(key);
    return ResponseEntity.ok()
            .contentType(MediaType.APPLICATION_PDF)
            .header(HttpHeaders.CONTENT_DISPOSITION,
                    ContentDisposition.attachment().filename("invoice-" + id + ".pdf").build().toString())
            .body(obj.asByteArray());
}
```

> `getObjectAsBytes` nạp cả file vào RAM — chỉ hợp file nhỏ. File lớn nên dùng `s3.getObject(request)` (trả `ResponseInputStream`) và stream ra, hoặc tốt hơn: **pre-signed URL**.

Bucket nên để **private** (Block Public Access bật). Ảnh công khai thì phục vụ qua CloudFront.

### Cloudinary

**Là gì:** dịch vụ SaaS quản lý ảnh/video: upload, lưu, **biến đổi qua URL** (resize, crop, đổi format WebP/AVIF, nén) và phân phối qua CDN.

**Khi nào dùng:** ảnh bìa sách, avatar — cần nhiều kích thước (thumbnail, chi tiết) mà không muốn tự xử lý ảnh.

```yaml
cloudinary:
  url: ${CLOUDINARY_URL}   # dạng cloudinary://<api_key>:<api_secret>@<cloud_name>
```

```java
@Configuration
public class CloudinaryConfig {
    @Bean
    Cloudinary cloudinary(@Value("${cloudinary.url}") String url) {
        return new Cloudinary(url);
    }
}
```

```java
@Service
@RequiredArgsConstructor
public class CloudinaryImageService {

    private final Cloudinary cloudinary;

    public UploadedImage uploadCover(Long bookId, MultipartFile file) throws IOException {
        Map<?, ?> result = cloudinary.uploader().upload(file.getBytes(), ObjectUtils.asMap(
                "folder", "bookstore/covers",
                "public_id", "book-" + bookId,
                "overwrite", true,
                "resource_type", "image"));
        return new UploadedImage(
                (String) result.get("public_id"),
                (String) result.get("secure_url"));
    }

    public String thumbnailUrl(String publicId) {
        return cloudinary.url()
                .secure(true)
                .transformation(new Transformation().width(200).height(300).crop("fill")
                        .quality("auto").fetchFormat("auto"))
                .generate(publicId);
    }

    public void delete(String publicId) throws IOException {
        cloudinary.uploader().destroy(publicId, ObjectUtils.emptyMap());
    }
}
```

DB chỉ cần lưu `cover_public_id`; URL các kích thước được sinh khi cần.

### MinIO

**Là gì:** object storage mã nguồn mở, **tương thích API S3**. Chạy được trên laptop, server riêng, Kubernetes.

**Khi nào dùng:** môi trường dev/test không muốn tốn tiền AWS; doanh nghiệp yêu cầu dữ liệu on-premise.

Cách 1 — **dùng chính AWS SDK v2** (khuyên dùng: đổi môi trường chỉ cần đổi config):

```yaml
# application-dev.yml
bookstore:
  storage:
    bucket: bookstore-dev
    region: us-east-1                 # MinIO không quan tâm region nhưng SDK bắt buộc có
    endpoint: http://localhost:9000
```

```bash
# Credentials cho SDK (dev)
export AWS_ACCESS_KEY_ID=minioadmin
export AWS_SECRET_ACCESS_KEY=minioadmin
```

`forcePathStyle(true)` cần thiết vì MinIO mặc định dùng URL dạng `http://host:9000/bucket/key` thay vì `http://bucket.host/key`.

Cách 2 — **MinIO Java SDK** (`io.minio:minio`):

```java
MinioClient minio = MinioClient.builder()
        .endpoint("http://localhost:9000")
        .credentials("minioadmin", "minioadmin")
        .build();

if (!minio.bucketExists(BucketExistsArgs.builder().bucket("bookstore-dev").build())) {
    minio.makeBucket(MakeBucketArgs.builder().bucket("bookstore-dev").build());
}

try (InputStream in = file.getInputStream()) {
    minio.putObject(PutObjectArgs.builder()
            .bucket("bookstore-dev")
            .object(key)
            .stream(in, file.getSize(), -1)
            .contentType(contentType)
            .build());
}
```

### Pre-signed URL

**Là gì:** URL có chữ ký, cấp quyền tạm thời (vài phút) để GET hoặc PUT **một object cụ thể** mà client không cần credentials AWS.

**Tại sao:**
- File lớn (video, PDF 50MB) không đi qua app server → tiết kiệm băng thông, RAM, thread.
- Bucket vẫn private; quyền truy cập do app quyết định (đã kiểm tra user có quyền xem hoá đơn).

```
Upload bằng pre-signed PUT:
 Client ──POST /api/books/1/cover/upload-url──▶ App (kiểm tra quyền, sinh key, ký URL 10 phút)
 Client ◀── { uploadUrl, key } ───────────────
 Client ──PUT uploadUrl (body = file)──────────▶ S3/MinIO
 Client ──POST /api/books/1/cover/confirm {key}─▶ App (kiểm tra object tồn tại, lưu key vào DB)
```

```java
@Service
@RequiredArgsConstructor
public class PresignedUrlService {

    private final S3Presigner presigner;
    private final StorageProperties props;

    public URL downloadUrl(String key, Duration ttl) {
        GetObjectRequest get = GetObjectRequest.builder()
                .bucket(props.bucket())
                .key(key)
                .build();
        GetObjectPresignRequest presign = GetObjectPresignRequest.builder()
                .signatureDuration(ttl)
                .getObjectRequest(get)
                .build();
        return presigner.presignGetObject(presign).url();
    }

    public URL uploadUrl(String key, String contentType, Duration ttl) {
        PutObjectRequest put = PutObjectRequest.builder()
                .bucket(props.bucket())
                .key(key)
                .contentType(contentType)        // client PHẢI gửi đúng Content-Type này
                .build();
        PutObjectPresignRequest presign = PutObjectPresignRequest.builder()
                .signatureDuration(ttl)
                .putObjectRequest(put)
                .build();
        return presigner.presignPutObject(presign).url();
    }
}
```

```java
@PostMapping("/{id}/cover/upload-url")
@PreAuthorize("hasRole('ADMIN')")
public UploadUrlResponse coverUploadUrl(@PathVariable Long id, @RequestBody @Valid UploadUrlRequest req) {
    if (!Set.of("image/jpeg", "image/png", "image/webp").contains(req.contentType())) {
        throw new InvalidFileException("Loại file không hợp lệ");
    }
    String key = "books/%d/cover/%s".formatted(id, UUID.randomUUID());
    URL url = presignedUrlService.uploadUrl(key, req.contentType(), Duration.ofMinutes(10));
    return new UploadUrlResponse(url.toString(), key);
}
```

Client upload:

```bash
curl -X PUT "$UPLOAD_URL" -H "Content-Type: image/jpeg" --data-binary @clean-code.jpg
```

Lưu ý:
- Pre-signed PUT **không giới hạn được dung lượng** file. Nếu cần giới hạn, dùng **pre-signed POST** với policy `content-length-range`, hoặc kiểm tra `HeadObject` ở bước confirm và xoá nếu vi phạm.
- Upload từ trình duyệt cần cấu hình **CORS trên bucket** (cho phép `PUT` từ domain frontend).
- TTL ngắn (5–15 phút); URL đã phát ra thì không thu hồi được trước khi hết hạn.
- Không log đầy đủ URL (chứa chữ ký).

## ⚠️ Lỗi thường gặp & Best practices

- **Quên cấu hình `max-file-size`** → nhận lỗi 1MB mặc định khó hiểu; hoặc ngược lại đặt quá lớn → dễ bị DoS.
- **Tin `getContentType()`/đuôi file** → upload được file thực thi. Kiểm tra magic bytes.
- **Dùng tên file gốc làm path** → path traversal, ghi đè file người khác.
- **`file.getBytes()` với file lớn** → tràn heap. Dùng `getInputStream()` và stream.
- **Lưu file vào filesystem của container** → mất khi redeploy, không chia sẻ giữa instance.
- **Hard-code AWS access key** trong code/yml → lộ key là mất tiền. Dùng IAM role, biến môi trường, secret manager.
- **Bucket public** cho file nhạy cảm (hoá đơn, CMND) → dùng bucket private + pre-signed URL.
- **Lưu full URL có chữ ký vào DB** → hết hạn là hỏng. Chỉ lưu `key`, sinh URL khi cần.
- **Xoá DB nhưng quên xoá object** (hoặc ngược lại) → rác/tham chiếu hỏng. Xoá object sau khi transaction commit (`@TransactionalEventListener`) và có job dọn rác định kỳ.
- Best practice: tạo interface `FileStorage` với các implementation `S3FileStorage`, `LocalFileStorage` chọn theo profile → dễ test, dễ đổi nhà cung cấp.

## 💼 Câu hỏi phỏng vấn

1. `max-file-size` và `max-request-size` khác nhau thế nào?
<details><summary>Đáp án</summary>

`max-file-size` giới hạn từng file; `max-request-size` giới hạn tổng kích thước toàn bộ request multipart (tất cả file và field). Vượt một trong hai sẽ ném `MaxUploadSizeExceededException`.
</details>

2. Làm sao kiểm tra một file upload thực sự là ảnh?
<details><summary>Đáp án</summary>

Không dựa vào đuôi file hay `Content-Type` từ client. Đọc magic bytes bằng Apache Tika hoặc thử decode bằng `ImageIO.read` và kiểm tra kích thước pixel; whitelist các MIME cho phép; đặt lại tên file phía server.
</details>

3. Tại sao không nên lưu file upload trên ổ đĩa của app server?
<details><summary>Đáp án</summary>

Không chia sẻ được giữa nhiều instance, mất khi container/VM bị thay, khó backup, khó dùng CDN. Object storage (S3, MinIO, GCS) bền vững, rẻ, scale gần như vô hạn.
</details>

4. Pre-signed URL là gì? Ưu điểm?
<details><summary>Đáp án</summary>

URL được ký bằng credentials của server, cho phép thao tác (GET/PUT) lên đúng một object trong thời gian giới hạn. Client tương tác trực tiếp với storage nên giảm tải cho app, bucket vẫn private, quyền được kiểm soát bởi logic của app.
</details>

5. MinIO khác S3 thế nào? Làm sao code dùng chung cho cả hai?
<details><summary>Đáp án</summary>

MinIO là phần mềm object storage tự host, tương thích API S3. Dùng AWS SDK v2 với `endpointOverride` và `forcePathStyle(true)` khi chạy MinIO; cấu hình theo profile nên code giống hệt nhau.
</details>

6. Khi nào chọn Cloudinary thay vì S3?
<details><summary>Đáp án</summary>

Khi cần xử lý ảnh/video (resize, crop, đổi format, tối ưu chất lượng) và CDN sẵn có mà không muốn tự xây pipeline xử lý ảnh. S3 phù hợp lưu file tổng quát với chi phí thấp; muốn biến đổi ảnh phải tự làm (Lambda, imgproxy...).
</details>

7. Pre-signed PUT URL có hạn chế gì?
<details><summary>Đáp án</summary>

Không giới hạn được kích thước file, URL không thu hồi được trước khi hết hạn, client phải gửi đúng header đã ký (ví dụ Content-Type), cần cấu hình CORS cho bucket khi upload từ trình duyệt. Dùng pre-signed POST với policy hoặc kiểm tra sau upload để bù.
</details>

8. Làm sao trả file lớn từ S3 cho client mà không tốn RAM?
<details><summary>Đáp án</summary>

Tốt nhất trả pre-signed GET URL (hoặc redirect 302 tới URL đó) để client tải trực tiếp. Nếu phải đi qua app, dùng `s3.getObject` trả `ResponseInputStream` và stream ra response (`InputStreamResource` / `StreamingResponseBody`) thay vì đọc toàn bộ thành byte[].
</details>

## 🏋️ Bài tập

**Cơ bản**
- Viết `PUT /api/books/{id}/cover` lưu ảnh vào thư mục local, validate tối đa 2MB, chỉ JPEG/PNG (dùng Tika). Trả `413` với ProblemDetail khi file quá lớn.

**Trung bình**
- Tạo interface `FileStorage` + `S3FileStorage`; chạy MinIO bằng Docker, profile `dev` trỏ tới MinIO. Lưu `cover_key` vào bảng `book`.
- `GET /api/books/{id}/cover` trả redirect `302` tới pre-signed GET URL có hiệu lực 5 phút.

**Nâng cao**
- Luồng upload bằng pre-signed PUT: `upload-url` → client PUT → `confirm` (dùng `HeadObject` kiểm tra kích thước và content type, sai thì xoá object).
- Tích hợp Cloudinary cho ảnh bìa, trả về 2 URL `thumbnail` (200x300) và `large` (600x900) trong `BookResponse`.
- Import sách từ CSV (`POST /api/books/import`): đọc stream từng dòng, validate, trả báo cáo số dòng thành công/lỗi.

## 🔗 Tài liệu tham khảo

- [Spring Boot – Multipart (Common Application Properties)](https://docs.spring.io/spring-boot/appendix/application-properties/index.html)
- [Spring Guides – Uploading Files](https://spring.io/guides/gs/uploading-files)
- [AWS SDK for Java 2.x – Developer Guide](https://docs.aws.amazon.com/sdk-for-java/latest/developer-guide/home.html)
- [Amazon S3 – Sharing objects with presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/ShareObjectPreSignedURL.html)
- [Cloudinary – Java SDK](https://cloudinary.com/documentation/java_integration)
- [MinIO – Java Client](https://min.io/docs/minio/linux/developers/java/minio-java.html)
- [Apache Tika](https://tika.apache.org/)
- [OWASP – File Upload Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/File_Upload_Cheat_Sheet.html)
