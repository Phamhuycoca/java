# Bài 11: Chiến lược triển khai ⭐

> Chuyên đề: CI/CD · [← Bài trước](10-database-migrations.md) · [Roadmap](ROADMAP.md) · [Bài sau →](12-gitops-promotion.md)

> **Bối cảnh:** Bản mới của OrderService qua mọi test, qua smoke test, và lên production cho **100% khách** trong 90 giây. Nó có một lỗi làm tròn phí giao hàng, chỉ xảy ra với đơn có mã giảm giá. Không request nào trả `500`, nên không cảnh báo nào kêu. Bốn mươi phút sau, chăm sóc khách hàng báo lên; khi đó 1.100 đơn đã tính sai tiền. Team rút ra bài học "phải canary", và lần sau đưa bản mới cho 5% khách trong 10 phút. Trong 10 phút đó, 5% khách tạo ra 9 đơn. Số lỗi: 0. Họ kết luận là an toàn. Chia nhỏ traffic là phần dễ. Bài này nói thêm về phần khó: **nhìn vào đâu, và nhìn bao lâu thì đủ để kết luận**.

## 🎯 Mục tiêu

- So sánh **rolling, blue–green, canary**; chọn theo rủi ro và lưu lượng.
- Cấu hình rolling update **không rơi request**.
- Tách **deploy** khỏi **release** bằng feature flag; quản lý vòng đời của flag.
- Chọn chỉ số để đánh giá canary, và biết khi nào **mẫu quá nhỏ**.
- Tự động hóa canary bằng Argo Rollouts.
- Biết chiến lược nào **không** áp dụng được cho consumer và job.

## 🧰 Chuẩn bị

- Deploy, smoke test, quay lui ở [bài 9](09-environments-deployment.md); schema tương thích ở [bài 10](10-database-migrations.md).
- [Kubernetes bài 3](../04-kubernetes/03-deployment.md), [bài 8: Ingress & Gateway](../04-kubernetes/08-ingress-gateway.md), và phần giới thiệu Argo Rollouts ở [bài 14](../04-kubernetes/14-gitops-cicd.md).

---

## 📚 Lý thuyết

### 1. Ba chiến lược

```
Rolling      [v1][v1][v1][v1] → [v2][v1][v1][v1] → … → [v2][v2][v2][v2]     thay từng pod
Blue–green   [v1 ×4] ◀─ 100%      [v2 ×4] chờ      → chuyển một lần → v2 ◀─ 100%
Canary       v1 ◀─ 95%  v2 ◀─ 5%  → đo → 25% → đo → 50% → đo → 100%
```

| | Rolling | Blue–green | Canary |
|---|---|---|---|
| Bao nhiêu khách gặp lỗi | Tăng dần, thường **tới hết** trước khi ai nhận ra | Tất cả, trong thời gian ngắn | Một phần nhỏ |
| Quay lui | Vài phút, thay lại từng pod | Vài giây, đổi hướng traffic | Vài giây |
| Tài nguyên thêm | Rất ít | Gấp đôi trong lúc chuyển | Một ít |
| Hai bản chạy cùng lúc | Có | Có, lúc chuyển và lúc quay lui | Có, lâu nhất |
| Cần thêm | Không | Bộ chuyển traffic | Chia traffic theo tỉ lệ + **số liệu tốt** |
| Hợp với | Mặc định | Cần thử bản mới trên hạ tầng thật trước khi mở | Lưu lượng lớn, thay đổi rủi ro |

Cả ba đều có lúc hai phiên bản cùng chạy trên **một** database. Không chiến lược nào miễn cho bạn khỏi [bài 10](10-database-migrations.md).

Hai kiểu nữa hay được nhắc:
- **Recreate**: tắt hết bản cũ rồi bật bản mới. Có gián đoạn. Dùng khi hai bản *không thể* cùng chạy.
- **Shadow**: sao chép traffic thật sang bản mới, bỏ kết quả. Tốt để đo hiệu năng và so kết quả, nhưng bản sao **không được có tác dụng phụ**: không trừ tiền lần hai, không gửi email.

### 2. Rolling update không rơi request

```yaml
spec:
  replicas: 6
  minReadySeconds: 15                     # sẵn sàng 15 giây liên tục mới được tính là ổn
  strategy:
    rollingUpdate: { maxUnavailable: 0, maxSurge: 2 }
  template:
    spec:
      terminationGracePeriodSeconds: 60
      containers:
        - name: order-service
          lifecycle:
            preStop: { sleep: { seconds: 10 } }
          readinessProbe:
            httpGet: { path: /health/ready, port: 8080 }
```

Vì sao cần `preStop`? Khi pod bị xóa, hai việc xảy ra **song song**: kubelet gửi tín hiệu dừng, và Kubernetes gỡ pod khỏi danh sách nhận traffic. Việc sau cần vài giây để lan tới mọi nơi. Ứng dụng tắt ngay thì vài giây đó thành lỗi `502`. Ngủ 10 giây trước khi tắt là đủ cho hầu hết hệ thống.

Phía ứng dụng cũng phải tắt êm: ngừng nhận request mới, làm nốt request đang chạy. Spring Boot: `server.shutdown=graceful` (mặc định từ bản 3.4). ASP.NET Core: `HostOptions.ShutdownTimeout`.

Tổng thời gian phải khớp: `preStop` + thời gian tắt êm < `terminationGracePeriodSeconds`.

### 3. Deploy không phải là release

| | Deploy | Release |
|---|---|---|
| Là | Đưa code lên máy chủ | Cho khách dùng tính năng |
| Ai quyết định | Pipeline | Sản phẩm, kinh doanh |
| Quay lui bằng | Đổi phiên bản | **Tắt flag**, vài giây |

Feature flag tách hai việc này. Code mới lên production mỗi ngày ở trạng thái tắt ([bài 2](02-git-pull-request.md), mục 2), rồi bật cho nhân viên, 1% khách, 10%, tất cả. Lỗi làm tròn ở đầu bài sẽ được tắt trong 10 giây, mà không cần quay lui ba thay đổi khác đi cùng.

| Loại flag | Sống | Ví dụ |
|---|---|---|
| **Release** | Vài ngày tới vài tuần | `new-shipping-fee` |
| **Thử nghiệm** (A/B) | Đến khi có kết luận | `checkout-one-page` |
| **Vận hành** (cầu dao) | Lâu dài | `recommendations-enabled`, tắt khi quá tải |
| **Phân quyền** | Lâu dài | Tính năng cho gói trả phí; nên là mô hình quyền riêng |

**Flag là nợ.** Mỗi flag nhân đôi số tổ hợp có thể xảy ra, và nhánh cũ mục dần vì không ai chạy nữa. Quy tắc:
- Mỗi release flag có **chủ và ngày hết hạn**. CI cảnh báo khi quá hạn.
- Bật 100% xong thì xóa flag và nhánh cũ trong hai tuần.
- **Không tái sử dụng tên flag.** Năm 2012, Knight Capital dùng lại một flag cũ cho mục đích mới; một máy chủ còn chạy code cũ hiểu flag đó theo nghĩa cũ, và công ty lỗ hơn 460 triệu USD trong khoảng 45 phút.
- Hệ thống flag ngừng hoạt động thì ứng dụng vẫn phải chạy, với giá trị mặc định an toàn.

### 4. Canary: nhìn vào đâu?

So bản mới với bản cũ **trong cùng khoảng thời gian**, không so với hôm qua: tải, giờ giấc, chiến dịch quảng cáo đều khác.

| Nhóm | Chỉ số | Bắt được |
|---|---|---|
| Kỹ thuật | Tỉ lệ `5xx`, độ trễ p95/p99, số lần khởi động lại | Sập, chậm |
| Phụ thuộc | Lỗi từ database, đối tác, độ trễ truy vấn | Truy vấn mới kém hiệu quả |
| **Nghiệp vụ** | Tỉ lệ thanh toán thành công, giá trị đơn trung bình, tỉ lệ bỏ giỏ | **Lỗi trả `200`** |

Lỗi của bookstore chỉ hiện ở hàng cuối. Với mỗi service, chọn **một hoặc hai** chỉ số nghiệp vụ trả lời câu "nó có đang làm đúng việc của nó không?".

Hãy so canary với một nhóm nhỏ bản cũ **khởi động cùng lúc**, nếu công cụ hỗ trợ. Pod mới khởi động có cache trống và JIT chưa nóng, nên lúc đầu chậm hơn pod đã chạy ba ngày dù code giống hệt.

### 5. Bao lâu thì đủ?

9 đơn không lỗi thì kết luận được gì? Giả sử bản mới làm hỏng **10%** đơn. Xác suất cả 9 đơn đều ổn vẫn là 0,9⁹ ≈ **39%**. Canary đó gần như không kiểm tra gì.

Số request mỗi bên cần có để phát hiện (với mức tin cậy 95%, khả năng phát hiện 80%):

| Tỉ lệ lỗi cũ → mới | Cần khoảng |
|---|---|
| 1% → 10% | 75 |
| 1% → 5% | 220 |
| 1% → 2% | 1.800 |
| 1% → 1,2% | 34.000 |

Suy ra:
- **Lưu lượng thấp thì canary theo phần trăm không có tác dụng.** Service nhận 100 request mỗi giờ nên dùng smoke test tốt, feature flag và cảnh báo tốt.
- Tăng tỉ lệ nhanh ở bước đầu để đủ mẫu. 5% trong 10 phút thường tệ hơn 20% trong 10 phút.
- Chỉ số nghiệp vụ có ít mẫu hơn hẳn số request. Tính theo **đơn hàng**, đừng tính theo request.
- Một số lỗi chỉ lộ ra theo thời gian: rò bộ nhớ, job chạy đêm. Không canary 30 phút nào thấy được.

### 6. Khách phải ở yên một phía

Chia ngẫu nhiên từng request thì một khách thấy giao diện mới ở trang giỏ hàng và giao diện cũ ở trang thanh toán. Cần **gán cố định theo người dùng**:

```
nhóm = hash(tên-flag + ":" + id-khách) mod 100        →  nhóm < tỉ lệ  thì bật
```

Đưa **tên flag** vào hash để các flag độc lập với nhau. Không có nó, luôn là cùng 5% khách đó chịu mọi thử nghiệm của bạn.

### 7. Không phải mọi thứ đều là HTTP

| Thành phần | Vì sao canary theo traffic không dùng được | Thay bằng |
|---|---|---|
| **Consumer Kafka** | Trong một group, mỗi partition thuộc về **một** instance. Một pod canary nhận *toàn bộ* sự kiện của vài partition, tức là mọi sự kiện của một nhóm khách cố định | Feature flag trong handler; hoặc group riêng chạy shadow, không tác dụng phụ |
| Consumer RabbitMQ | Pod mới lấy message ngẫu nhiên, tỉ lệ theo số consumer | Canary theo số pod chấp nhận được |
| Job định kỳ | Chạy một lần, không có tỉ lệ | Chạy thử với `--dry-run`, so kết quả |
| Migration | Database chỉ có một | Expand–contract |

Với consumer, nhớ thêm: xử lý sai rồi commit offset là đã xong. Quay lui code không xử lý lại những gì đã sai, bạn cần replay ([Kafka bài 17](../10-kafka/17-case-study-bookstore.md)).

---

## 💻 Code

### Gán nhóm ổn định, giống nhau ở Java và C#

```java
public final class Rollout {
    /** 0–99, cố định cho mỗi cặp (flag, khách). */
    public static int bucket(String flag, String userId) {
        try {
            byte[] h = MessageDigest.getInstance("SHA-256")
                    .digest((flag + ":" + userId).getBytes(StandardCharsets.UTF_8));
            return Integer.remainderUnsigned(ByteBuffer.wrap(h).getInt(), 100);
        } catch (NoSuchAlgorithmException e) {
            throw new IllegalStateException(e);
        }
    }
}
```

```csharp
public static class Rollout
{
    public static int Bucket(string flag, string userId)
    {
        var hash = SHA256.HashData(Encoding.UTF8.GetBytes($"{flag}:{userId}"));
        return (int)(BinaryPrimitives.ReadUInt32BigEndian(hash) % 100);
    }
}
```

Không dùng `hashCode()` hay `GetHashCode()`: .NET cố tình cho kết quả **khác nhau ở mỗi lần khởi động**, nên khách sẽ đổi nhóm sau mỗi lần deploy.

Trong ứng dụng thật, dùng **OpenFeature** (API chung, có SDK cho Java và .NET) với một nhà cung cấp như flagd, Unleash hay LaunchDarkly, thay vì tự xây:

```java
boolean on = client.getBooleanValue("new-shipping-fee", false,          // false: mặc định khi hệ thống flag hỏng
        new ImmutableContext(customerId));
Money fee = on ? newCalculator.fee(cart) : oldCalculator.fee(cart);
```

```csharp
var context = EvaluationContext.Builder().SetTargetingKey(customerId).Build();
var on = await client.GetBooleanValueAsync("new-shipping-fee", false, context);
```

Đọc flag **một lần** ở đầu request rồi truyền kết quả đi. Đọc lại nhiều lần thì flag có thể đổi giữa chừng, và một đơn hàng được tính nửa cũ nửa mới.

### So sánh trước khi bật: chạy cả hai

Với phép tính thuần như phí giao hàng, bạn có thể chạy cả hai bản và **trả về bản cũ**:

```java
Money oldFee = oldCalculator.fee(cart);
try {
    Money newFee = newCalculator.fee(cart);
    if (!newFee.equals(oldFee)) {
        meters.counter("shipping.fee.mismatch").increment();
        log.warn("phí lệch cart={} cũ={} mới={}", cart.id(), oldFee, newFee);
    }
} catch (RuntimeException e) {
    log.warn("bản mới lỗi cart={}", cart.id(), e);                      // không được ảnh hưởng tới khách
}
return oldFee;
```

Sau một ngày, bạn có hàng nghìn giỏ hàng **thật** làm test, gồm cả những giỏ có mã giảm giá. Cách này sẽ tìm ra lỗi ở đầu bài trước khi khách nào trả sai một đồng.

### Đánh giá canary có tính đến cỡ mẫu

```python
#!/usr/bin/env python3
# scripts/canary_verdict.py <lỗi cũ> <tổng cũ> <lỗi canary> <tổng canary>
# Mã thoát: 0 đạt, 1 xấu hơn bản cũ, 2 chưa đủ dữ liệu
import math, sys

MIN_SAMPLES = 500           # mỗi bên
MAX_INCREASE = 0.005        # chấp nhận tăng tối đa 0,5 điểm phần trăm, để không chặn vì nhiễu nhỏ

base_err, base_n, can_err, can_n = map(int, sys.argv[1:5])
if min(base_n, can_n) < MIN_SAMPLES:
    # Quá tệ thì không cần chờ đủ mẫu
    if can_n >= 30 and can_err / can_n > 0.2:
        print(f"XẤU: {can_err}/{can_n} lỗi"); sys.exit(1)
    print(f"CHƯA ĐỦ: cũ {base_n}, canary {can_n}, cần {MIN_SAMPLES}"); sys.exit(2)

p1, p2 = base_err / base_n, can_err / can_n
pooled = (base_err + can_err) / (base_n + can_n)
se = math.sqrt(pooled * (1 - pooled) * (1 / base_n + 1 / can_n))
z = (p2 - p1) / se if se else 0.0          # kiểm định hai tỉ lệ, một phía

print(f"cũ {p1:.2%}, canary {p2:.2%}, z = {z:.2f}")
sys.exit(1 if z > 2.33 and p2 - p1 > MAX_INCREASE else 0)      # 2,33 ≈ tin cậy 99%
```

Ba kết quả chứ không phải hai. "Chưa đủ dữ liệu" phải là một câu trả lời riêng, vì gộp nó vào "đạt" chính là sai lầm của 9 đơn hàng.

### Argo Rollouts

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata: { name: order-service }
spec:
  replicas: 6
  selector: { matchLabels: { app: order-service } }
  workloadRef:                              # dùng lại mẫu pod của Deployment có sẵn
    apiVersion: apps/v1
    kind: Deployment
    name: order-service
    scaleDown: onsuccess
  strategy:
    canary:
      canaryService: order-service-canary
      stableService: order-service-stable
      trafficRouting:
        plugins:
          argoproj-labs/gatewayAPI: { httpRoute: order-service, namespace: production }
      steps:
        - setWeight: 10
        - pause: { duration: 5m }           # chờ pod nóng máy, có số liệu
        - analysis: { templates: [{ templateName: order-canary }] }
        - setWeight: 30
        - analysis: { templates: [{ templateName: order-canary }] }
        - setWeight: 60
        - pause: { duration: 10m }
        - analysis: { templates: [{ templateName: order-canary }] }
---
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata: { name: order-canary }
spec:
  metrics:
    - name: enough-traffic                  # chưa đủ mẫu thì không kết luận
      interval: 1m
      count: 5
      successCondition: result[0] >= 500
      consecutiveSuccessLimit: 1            # đủ một lần là xong (Argo Rollouts 1.8+)
      failureLimit: 5                       # hết 5 lần vẫn thiếu → "inconclusive": rollout DỪNG chờ người, không tự quay lui
      provider:
        prometheus:
          address: http://prometheus.monitoring:9090
          query: sum(increase(http_server_requests_seconds_count{service="order-service-canary"}[10m])) or vector(0)
    - name: error-rate-vs-stable
      interval: 1m
      count: 10
      failureLimit: 2
      successCondition: isNaN(result[0]) || result[0] < 0.005
      provider:
        prometheus:
          address: http://prometheus.monitoring:9090
          query: |
            (sum(rate(http_server_requests_seconds_count{service="order-service-canary",status=~"5.."}[5m])) or vector(0))
              / sum(rate(http_server_requests_seconds_count{service="order-service-canary"}[5m]))
            -
            (sum(rate(http_server_requests_seconds_count{service="order-service-stable",status=~"5.."}[5m])) or vector(0))
              / sum(rate(http_server_requests_seconds_count{service="order-service-stable"}[5m]))
    - name: checkout-success                # chỉ số nghiệp vụ
      interval: 2m
      count: 5
      failureLimit: 1
      successCondition: len(result) == 0 || isNaN(result[0]) || result[0] > 0.95
      provider:
        prometheus:
          address: http://prometheus.monitoring:9090
          query: |
            (sum(rate(orders_placed_total{service="order-service-canary",result="success"}[10m]))
               / sum(rate(orders_placed_total{service="order-service-canary"}[10m])))
            /
            (sum(rate(orders_placed_total{service="order-service-stable",result="success"}[10m]))
               / sum(rate(orders_placed_total{service="order-service-stable"}[10m])))
```

- Phân tích thất bại thì Rollout tự đưa traffic về bản cũ. **Trạng thái mong muốn trong Git vẫn là bản mới**, nên phải revert ở đó, nếu không lần đồng bộ sau sẽ thử lại ([bài 12](12-gitops-promotion.md)).
- **`or vector(0)`** không thừa. Khi chưa có lỗi `5xx` nào, Prometheus trả về *rỗng* chứ không phải 0, và `result[0]` thành lỗi. Canary hoàn hảo lại bị đánh trượt.
- `isNaN(...)` xuất hiện khi mẫu số bằng 0. Coi NaN hoặc rỗng là "đạt" chỉ an toàn vì metric `enough-traffic` đã chặn trường hợp không có traffic.
- Metric phải có nhãn phân biệt bản cũ và canary. Thiếu nhãn này là bạn đang so một con số với chính nó.
- Không có service mesh hay Gateway API thì Rollouts chia theo **số pod**: 1/6 pod là khoảng 17%, và không làm được 5%.

Bản .NET dùng metric `http_server_request_duration_seconds_count` với nhãn `http_response_status_code`; phần còn lại giữ nguyên.

---

## 🛒 Áp dụng vào bookstore

| Service | Chiến lược | Lý do |
|---|---|---|
| OrderService, cổng API | Canary có phân tích, 10 → 30 → 60 → 100% | Khoảng 40.000 request mỗi giờ, sai là mất tiền |
| Trang quản trị | Rolling + smoke test | 200 request mỗi giờ: canary không đủ mẫu |
| PaymentService | Feature flag theo khách, bật cho nhân viên trước | Ít giao dịch, mỗi giao dịch rất quan trọng |
| Consumer (kho, thông báo) | Rolling + flag trong handler | Partition không chia được theo tỉ lệ |
| Tính phí, tính giá | Chạy song song hai bản rồi mới bật | Phép tính thuần, so được từng kết quả |

**Thứ tự đầu tư** cho một team đang bắt đầu, xếp theo lợi ích trên công sức:
1. Rolling update đúng cách, smoke test, quay lui một nút.
2. Feature flag cho thay đổi rủi ro.
3. Cảnh báo tốt cho chỉ số nghiệp vụ.
4. Canary tự động, khi **đã có** ba thứ trên và đủ lưu lượng.

Nhiều team làm mục 4 đầu tiên. Canary mà không có chỉ số tốt chỉ là một cách deploy chậm hơn.

---

## ⚠️ Lỗi thường gặp & Best practices

| Lỗi | Hậu quả | Cách đúng |
|---|---|---|
| Canary với vài chục request | Kết luận an toàn vô căn cứ | Tính cỡ mẫu; thiếu dữ liệu là một kết quả riêng |
| Chỉ nhìn `5xx` | Lỗi nghiệp vụ trả `200` lọt qua | Thêm chỉ số nghiệp vụ |
| So canary với hôm qua | Nhầm khác biệt về tải với lỗi | So cùng thời điểm |
| Tắt pod ngay khi có SIGTERM | `502` mỗi lần deploy | `preStop` + tắt êm |
| Chia ngẫu nhiên từng request | Khách thấy lẫn hai bản | Gán theo người dùng |
| Dùng `GetHashCode()` để chia nhóm | Đổi nhóm sau mỗi lần khởi động | SHA-256 |
| Flag không có ngày gỡ | Tổ hợp tăng, code chết | Chủ sở hữu, hạn, CI nhắc |
| Tái sử dụng tên flag | Code cũ hiểu sai nghĩa | Tên mới |
| Canary consumer Kafka bằng một pod | Một nhóm khách nhận toàn bộ rủi ro | Flag trong handler |
| Blue–green nhưng schema không tương thích | Không quay lại blue được | Expand–contract |

---

## 💼 Câu hỏi phỏng vấn

**1. So sánh rolling, blue–green và canary.**
<details><summary>Đáp án</summary>

Rolling thay dần từng pod, ít tốn tài nguyên, đơn giản, nhưng thường lan tới mọi người dùng trước khi phát hiện lỗi. Blue–green dựng đủ một bộ mới, chuyển traffic một lần và quay lại rất nhanh, tốn gấp đôi tài nguyên trong lúc chuyển. Canary đưa một phần traffic sang bản mới, đo rồi tăng dần, giới hạn số người bị ảnh hưởng nhưng cần chia traffic, số liệu tốt và đủ lưu lượng. Cả ba đều đòi hỏi hai phiên bản dùng chung được database.
</details>

**2. Deploy và release khác nhau thế nào?**
<details><summary>Đáp án</summary>

Deploy là đưa code lên môi trường chạy; release là cho người dùng thấy tính năng. Feature flag tách hai việc: code lên production ở trạng thái tắt, sau đó bật dần theo nhóm và tắt ngay khi có vấn đề mà không cần deploy lại. Nhờ vậy có thể merge và deploy thường xuyên mà việc ra mắt vẫn do bên sản phẩm quyết định.
</details>

**3. Canary chạy 10 phút không có lỗi. Đã đủ để tăng lên 100% chưa?**
<details><summary>Đáp án</summary>

Phụ thuộc số mẫu và chỉ số. Phải có đủ request để phát hiện mức xấu đi mà ta quan tâm, ví dụ từ 1% lên 2% cần khoảng 1.800 request mỗi bên. Phải nhìn cả chỉ số nghiệp vụ, so với bản cũ trong cùng thời gian, không chỉ mã lỗi HTTP. Ít dữ liệu thì kết luận là chưa biết, không phải an toàn.
</details>

**4. Làm sao để rolling update không làm rơi request?**
<details><summary>Đáp án</summary>

Readiness probe phản ánh đúng khả năng phục vụ, maxUnavailable bằng 0, minReadySeconds để pod mới ổn định. Khi tắt: preStop chờ vài giây để load balancer ngừng gửi traffic, ứng dụng hoàn tất request đang xử lý, và terminationGracePeriodSeconds đủ dài cho cả hai. Client nên có retry cho thao tác idempotent.
</details>

**5. Rủi ro của feature flag là gì, bạn quản lý thế nào?**
<details><summary>Đáp án</summary>

Số tổ hợp trạng thái tăng, khó test, code cũ tồn đọng, và phụ thuộc vào hệ thống flag. Quản lý bằng chủ sở hữu và ngày hết hạn cho mỗi release flag, xóa sau khi bật hoàn toàn, không tái sử dụng tên, có giá trị mặc định an toàn khi hệ thống flag lỗi, đọc một lần mỗi request, và ghi lại ai bật tắt lúc nào.
</details>

**6. Bạn triển khai an toàn một consumer Kafka mới thế nào?**
<details><summary>Đáp án</summary>

Không dùng canary theo tỉ lệ được, vì mỗi partition thuộc về một instance nên pod mới sẽ xử lý toàn bộ sự kiện của một nhóm khóa. Đặt logic mới sau flag theo khóa nghiệp vụ, hoặc chạy bản mới với consumer group riêng ở chế độ không có tác dụng phụ để so kết quả. Handler phải idempotent và cần sẵn cách replay, vì quay lui code không sửa được những gì đã xử lý sai.
</details>

---

## 🏋️ Bài tập

**Cơ bản**
1. Chạy tải liên tục vào một Deployment (ví dụ bằng `hey` hoặc `k6`) và rollout một bản mới. Đếm lỗi khi có và không có `preStop`.
2. Viết hàm `bucket` ở cả Java và C#, chạy với 1.000 id giống nhau và xác nhận kết quả trùng khớp; kiểm tra phân bố có đều không.

**Trung bình**
3. Mô phỏng canary: sinh ngẫu nhiên kết quả với tỉ lệ lỗi 1% và 2%, cỡ mẫu 100, 500, 2.000, 10.000. Chạy `canary_verdict.py` 1.000 lần cho mỗi cỡ và ghi tỉ lệ phát hiện đúng, tỉ lệ báo nhầm.
4. Viết kiểm tra trong CI đọc file khai báo flag (`tên, chủ, ngày hết hạn`) và cảnh báo flag quá hạn hoặc không còn được dùng trong code.

**Nâng cao**
5. Dựng Argo Rollouts trên kind với Gateway API. Deploy một bản trả lỗi 5% và xác nhận nó tự quay lại; sau đó deploy một bản trả `200` nhưng tính sai, và thêm metric để bắt được nó.
6. Chọn một phép tính quan trọng trong hệ thống của bạn, viết bản mới chạy song song và ghi lại chỗ lệch. Phân loại các trường hợp lệch: bản nào đúng?

---

## 🔗 Tài liệu tham khảo

- Martin Fowler: [BlueGreenDeployment](https://martinfowler.com/bliki/BlueGreenDeployment.html) · [CanaryRelease](https://martinfowler.com/bliki/CanaryRelease.html) · Pete Hodgson: [Feature Toggles](https://martinfowler.com/articles/feature-toggles.html)
- Google SRE Workbook: [Canarying Releases](https://sre.google/workbook/canarying-releases/)
- [Argo Rollouts](https://argo-rollouts.readthedocs.io/) · [Gateway API plugin](https://rollouts-plugin-trafficrouter-gatewayapi.readthedocs.io/) · [OpenFeature](https://openfeature.dev/)
- SEC: [Knight Capital, vi phạm quy tắc tiếp cận thị trường (2013)](https://www.sec.gov/newsroom/press-releases/2013-222)
- Liên quan trong repo: [Kubernetes bài 14: GitOps & CI/CD](../04-kubernetes/14-gitops-cicd.md) · [Kafka bài 6: Consumer group](../10-kafka/06-consumer-groups.md)
