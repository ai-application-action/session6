# BÀI 4: Thực hành Tích hợp API Vận chuyển Bất đồng bộ (Technical Learning Prompts)

## 1. Prompt học tập kiến thức kỹ thuật nâng cao

```text
Hãy đóng vai trò là một System Architect và Java Spring Boot Expert có nhiều năm kinh nghiệm giảng dạy.

Bối cảnh:
Tôi đang phát triển hệ thống thương mại điện tử SpeedyCart. Sau khi khách hàng đặt hàng thành công, hệ thống cần đồng bộ thông tin đơn hàng sang đối tác vận chuyển (ví dụ: Giao Hàng Nhanh hoặc Viettel Post) thông qua REST API. Để không làm chậm quá trình đặt hàng, tôi muốn sử dụng WebClient (Spring WebFlux) theo mô hình bất đồng bộ (Asynchronous/Non-blocking).

Hãy thực hiện theo các yêu cầu sau:

1. Level-based Explanation
- Giải thích cơ chế hoạt động của WebClient ở 2 cấp độ:
  - Cấp độ 1: dành cho người mới bắt đầu, sử dụng phép ẩn dụ trong cuộc sống (ví dụ: đặt món ăn tại nhà hàng).
  - Cấp độ 2: dành cho Senior Developer, giải thích các khái niệm Event Loop, Reactive Streams, Mono, Flux và Non-blocking I/O.

2. Comparative Analysis
Lập bảng so sánh RestTemplate và WebClient theo các tiêu chí:
- Mô hình hoạt động (Blocking / Non-blocking)
- Thread sử dụng
- Mức tiêu thụ RAM
- Khả năng mở rộng
- Hiệu năng khi xử lý khoảng 10.000 request đồng thời
- Trường hợp nên sử dụng

3. Practical Examples
Viết class Java Spring Boot tên DeliveryIntegrationService sử dụng WebClient để gửi POST request đồng bộ đơn hàng tới API vận chuyển.

Ràng buộc:
- Java 17
- Spring Boot 3.x
- Sử dụng WebClient
- Connection Timeout = 5 giây
- Retry tối đa 3 lần nếu gặp Timeout hoặc lỗi mạng
- Sau 3 lần vẫn thất bại thì ném ngoại lệ phù hợp
- Ghi log bằng Lombok @Slf4j
- Có chú thích tiếng Việt cho từng bước xử lý

Định dạng đầu ra:
- Phần giải thích theo 2 cấp độ.
- Bảng so sánh bằng Markdown.
- Mã nguồn Java hoàn chỉnh.
```

---

# 2. Minh chứng chạy thực tế

## Prompt

```text
(Dán Prompt ở phần trên)
```

## Phản hồi AI

````text
# 1. Level-based Explanation

## Cấp độ 1 (Người mới)

Hãy tưởng tượng bạn vào một nhà hàng.

### RestTemplate

Bạn gọi món rồi đứng chờ ngay tại quầy.

Trong thời gian đó bạn không làm được việc gì khác.

Khi đầu bếp nấu xong bạn mới nhận món.

=> Đây là Blocking.

### WebClient

Bạn gọi món.

Nhân viên đưa cho bạn số bàn.

Bạn đi làm việc khác.

Khi món ăn hoàn thành nhân viên sẽ mang tới.

=> Đây là Non-blocking.

CPU không phải chờ.

---------------------------------------

## Cấp độ 2 (Senior Developer)

WebClient hoạt động dựa trên Reactive Streams.

Mỗi request được xử lý bởi Event Loop.

Thay vì tạo một Thread cho mỗi request như RestTemplate, WebClient sử dụng rất ít Thread để phục vụ nhiều request đồng thời.

Mono biểu diễn 0 hoặc 1 kết quả.

Flux biểu diễn nhiều kết quả.

Điều này giúp giảm đáng kể chi phí Thread Switching và Memory.

---

# 2. So sánh RestTemplate và WebClient

| Tiêu chí | RestTemplate | WebClient |
|----------|--------------|-----------|
| Mô hình | Blocking | Non-blocking |
| Thread | 1 Thread / Request | Event Loop |
| RAM | Cao | Thấp |
| Hiệu năng | Trung bình | Rất cao |
| 10.000 Request | Khó mở rộng | Phù hợp |
| Trường hợp sử dụng | Hệ thống nhỏ | Hệ thống lớn, Microservice |

---

# 3. DeliveryIntegrationService

```java
@Service
@Slf4j
@RequiredArgsConstructor
public class DeliveryIntegrationService {

    private final WebClient webClient;

    public Mono<String> sendOrder(Order order) {

        return webClient.post()
                .uri("/delivery/orders")
                .bodyValue(order)
                .retrieve()
                .bodyToMono(String.class)
                .timeout(Duration.ofSeconds(5))
                .retry(3)
                .doOnSuccess(response ->
                        log.info("Đồng bộ đơn hàng thành công."))
                .doOnError(error ->
                        log.error("Đồng bộ thất bại.", error));
    }
}
```

Giải thích:

- WebClient gửi POST request bất đồng bộ.
- timeout(5 giây) giới hạn thời gian kết nối.
- retry(3) tự động thử lại tối đa 3 lần nếu gặp lỗi mạng hoặc Timeout.
- Sau khi vượt quá số lần retry, ngoại lệ sẽ được phát sinh để tầng trên xử lý.
- @Slf4j ghi log ở cả trường hợp thành công và thất bại.