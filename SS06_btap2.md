# BÀI 2: Thực hành Xây dựng Thuật toán Khuyến mãi Phức tạp (Chain-of-thought - CoT)

## 1. Giải thích

Trong các hệ thống thương mại điện tử, kế toán và tài chính, **thứ tự ưu tiên khi tính toán** có vai trò rất quan trọng. Nếu áp dụng sai thứ tự giữa giảm giá sản phẩm, coupon, chiết khấu thành viên, thuế VAT và phí vận chuyển thì số tiền cuối cùng sẽ bị sai, có thể gây thất thoát doanh thu, tính sai thuế hoặc vi phạm quy định tài chính.

Vì vậy, AI cần được hướng dẫn phân tích từng bước theo đúng trình tự nghiệp vụ trước khi sinh mã nguồn. Đây là mục đích của kỹ thuật **Chain-of-thought (CoT)**, giúp AI suy luận tuần tự, giảm nguy cơ bỏ sót hoặc áp dụng sai quy tắc.

---

# 2. Prompt CoT

```text
Hãy đóng vai trò là một System Architect kiêm Java Senior Developer có kinh nghiệm xây dựng hệ thống thương mại điện tử.

Bối cảnh:
Tôi đang xây dựng chức năng tính tiền đơn hàng cho hệ thống SpeedyCart.

Nhiệm vụ của bạn:

1. Đừng viết code ngay.

2. Hãy phân tích và xác định đúng thứ tự thực hiện các bước sau:

- Tính tổng tiền gốc của giỏ hàng.
- Áp dụng giảm giá trực tiếp của từng sản phẩm.
- Áp dụng Coupon (giảm 10% tối đa 100.000 VND, chỉ áp dụng nếu đơn hàng sau giảm giá sản phẩm đạt từ 500.000 VND).
- Áp dụng Loyalty Discount:
  - Gold giảm 5%.
  - Platinum giảm 10%.
- Cộng VAT 10%.
- Tính phí vận chuyển:
  - 30.000 VND nếu khoảng cách dưới 10 km.
  - Mỗi km vượt quá cộng thêm 5.000 VND.
  - Miễn phí vận chuyển nếu tổng tiền sau chiết khấu và trước VAT lớn hơn 1.000.000 VND.

3. Giải thích lý do của từng bước.

4. Liệt kê đầy đủ công thức tính toán.

5. Dry-run bằng tay với dữ liệu:

- Sản phẩm A:
    - Giá 400.000
    - Số lượng 2
    - Giảm trực tiếp 10%

- Sản phẩm B:
    - Giá 300.000
    - Số lượng 1
    - Không giảm giá

- Coupon:
    - Giảm 50.000
    - Điều kiện tối thiểu 500.000

- Thành viên Gold

- Khoảng cách giao hàng 12 km

6. Sau khi hoàn thành toàn bộ phân tích trên, hãy sinh class Java OrderCalculator với phương thức:

calculateTotal(Order order)

Ràng buộc:

- Java 17
- Sử dụng BigDecimal
- Không dùng double
- Code sạch, dễ đọc
- Có chú thích tiếng Việt.
```

---

# 3. Minh chứng chạy thực tế

## Prompt

```text
(Hãy dán Prompt ở phần trên)
```

## Phản hồi của AI

```text
Bước 1: Tính tổng tiền gốc

A:
400.000 × 2 = 800.000

B:
300.000

Tổng tiền gốc:

1.100.000 VND

--------------------------------

Bước 2: Giảm giá sản phẩm

A giảm 10%

800.000 × 10%

= 80.000

Giá sau giảm:

720.000

B không giảm:

300.000

Tổng sau giảm giá sản phẩm:

720.000 + 300.000

= 1.020.000 VND

--------------------------------

Bước 3: Áp dụng Coupon

Điều kiện:

1.020.000 ≥ 500.000

=> Được áp dụng.

Coupon:

50.000

Sau Coupon:

970.000

--------------------------------

Bước 4: Loyalty Discount

Khách hàng Gold

Giảm:

970.000 × 5%

= 48.500

Sau Loyalty:

921.500

--------------------------------

Bước 5: VAT

VAT:

921.500 × 10%

= 92.150

Sau VAT:

1.013.650

--------------------------------

Bước 6: Shipping

Khoảng cách:

12 km

Phí:

30.000

+

2 × 5.000

=

40.000

Không miễn phí vì:

921.500 < 1.000.000

--------------------------------

Tổng thanh toán

1.013.650

+

40.000

=

1.053.650 VND

--------------------------------

Kết luận:

Tổng tiền cuối cùng:

1.053.650 VND

--------------------------------

Java

```java
public class OrderCalculator {

    public BigDecimal calculateTotal(Order order) {

        // 1. Tổng tiền gốc

        // 2. Giảm giá sản phẩm

        // 3. Coupon

        // 4. Loyalty

        // 5. VAT

        // 6. Shipping

        // 7. Trả về BigDecimal kết quả

        return BigDecimal.ZERO;
    }

}
```
```