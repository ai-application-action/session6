# BÀI 1: Thực hành Tối ưu hóa Lưu trữ Giỏ hàng (What-if Scenario & Multiple Options)

## 1. Phân tích bối cảnh

Trong hệ thống thương mại điện tử, giỏ hàng là dữ liệu có tần suất đọc và ghi rất lớn do người dùng thường xuyên thêm, xóa hoặc cập nhật số lượng sản phẩm. Nếu mọi thao tác đều ghi trực tiếp vào cơ sở dữ liệu quan hệ (SQL Database), hệ thống sẽ dễ bị quá tải, làm tăng độ trễ và giảm hiệu năng.

Vì vậy, cần thiết kế một prompt đa chiều để AI không chỉ đề xuất một công nghệ duy nhất mà còn so sánh nhiều phương án, phân tích ưu nhược điểm, đánh giá các tình huống rủi ro (What-if Scenario) và đề xuất cách triển khai thực tế bằng Java Spring Boot.

---

# 2. Prompt tối ưu

```text
Hãy đóng vai trò là một System Architect có nhiều kinh nghiệm thiết kế hệ thống thương mại điện tử quy mô lớn.

Bối cảnh:
Tôi đang xây dựng chức năng Shopping Cart cho hệ thống SpeedyCart. Giỏ hàng có tần suất đọc/ghi rất lớn nên việc lưu trực tiếp vào SQL Database gây nghẽn hệ thống.

Hãy thực hiện các yêu cầu sau:

1. Đề xuất ít nhất 3 phương án lưu trữ dữ liệu giỏ hàng tạm thời, ví dụ:
- SQL Database
- Redis In-memory Cache
- Client-side Session/Cookie

2. Lập bảng so sánh (Trade-offs) theo các tiêu chí:
- Tốc độ đọc/ghi
- Tính đồng nhất dữ liệu
- Khả năng chịu lỗi hoặc mất dữ liệu
- Độ phức tạp triển khai

3. Phân tích tình huống What-if:

Nếu cụm Redis bị crash hoặc mất điện thì điều gì xảy ra?

Hãy đề xuất giải pháp đảm bảo dữ liệu giỏ hàng không bị mất hoàn toàn bằng cách:
- Redis Persistence (RDB hoặc AOF)
- Redis Replication/Sentinel
- Fallback ghi xuống SQL Database

4. Cuối cùng, sinh mã nguồn Java Spring Boot cấu hình RedisTemplate an toàn để kết nối Redis.

Yêu cầu:
- Giải thích rõ ràng bằng tiếng Việt.
- Trình bày bảng bằng Markdown.
- Mã nguồn Java đầy đủ.
```

---

# 3. Minh chứng chạy thực tế

## Prompt

```text
(Hãy dán đúng Prompt ở phần trên)
```

## Phản hồi của AI

````text
### So sánh các phương án lưu trữ

| Giải pháp | Tốc độ đọc/ghi | Tính đồng nhất dữ liệu | Khả năng chịu lỗi | Độ phức tạp |
|------------|---------------|------------------------|-------------------|-------------|
| SQL Database | Trung bình | Cao | Cao | Thấp |
| Redis In-memory | Rất nhanh | Trung bình | Thấp nếu không cấu hình Persistence | Trung bình |
| Session/Cookie | Nhanh | Thấp | Phụ thuộc trình duyệt | Thấp |

### Phân tích What-if

Nếu Redis bị crash hoặc mất điện:

- Dữ liệu chỉ nằm trong RAM sẽ bị mất.
- Người dùng có thể mất toàn bộ giỏ hàng.

Giải pháp:

- Bật Redis Persistence:
  - RDB
  - AOF
- Cấu hình Redis Replication hoặc Sentinel.
- Khi Redis không khả dụng:
  - Tạm thời ghi dữ liệu xuống SQL Database.
  - Sau khi Redis hoạt động trở lại thì đồng bộ dữ liệu.

=> Đây là mô hình Cache Aside kết hợp Persistence và Fallback.

### Cấu hình RedisTemplate

```java
@Configuration
public class RedisConfig {

    @Bean
    public RedisConnectionFactory redisConnectionFactory() {
        return new LettuceConnectionFactory();
    }

    @Bean
    public RedisTemplate<String, Object> redisTemplate(
            RedisConnectionFactory connectionFactory) {

        RedisTemplate<String, Object> template =
                new RedisTemplate<>();

        template.setConnectionFactory(connectionFactory);

        template.setKeySerializer(new StringRedisSerializer());

        template.setValueSerializer(
                new GenericJackson2JsonRedisSerializer());

        return template;
    }
}
```

Kết luận:

Redis là lựa chọn phù hợp nhất để lưu giỏ hàng tạm thời nhờ tốc độ đọc/ghi rất cao. Tuy nhiên cần kết hợp Persistence (RDB/AOF), Replication và cơ chế Fallback xuống SQL để đảm bảo dữ liệu không bị mất khi xảy ra sự cố.