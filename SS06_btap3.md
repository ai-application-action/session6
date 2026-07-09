# BÀI 3: Thực hành Refactor & Nâng cấp Giao dịch (Refinement Process - Robustness & Logging)

## 1. Phân tích các lỗ hổng của mã nguồn ban đầu

Đoạn mã nguồn ban đầu có nhiều vấn đề nghiêm trọng nếu triển khai trong môi trường Production:

### 1. Thiếu kiểm tra dữ liệu đầu vào

- Không kiểm tra `order` có bị `null` hay không.
- Không kiểm tra danh sách sản phẩm (`order.getItems()`) có rỗng hay không.
- Dễ gây `NullPointerException`.

### 2. Không kiểm tra tồn kho

Code trừ trực tiếp số lượng tồn kho:

```java
product.setStock(product.getStock() - item.getQuantity());
```

nhưng không kiểm tra:

- Sản phẩm có tồn tại hay không.
- Kho còn hàng hay không.
- Số lượng mua có vượt quá số lượng tồn kho hay không.

Có thể khiến tồn kho bị âm.

### 3. Không xử lý lỗi thanh toán

Nếu Payment Gateway trả về lỗi hoặc phát sinh Exception thì chương trình sẽ dừng giữa chừng mà không có xử lý phù hợp.

### 4. Không có Transaction

Các thao tác:

- Trừ kho
- Thanh toán
- Lưu đơn hàng

được thực hiện độc lập.

Nếu thanh toán thất bại sau khi đã trừ kho thì dữ liệu sẽ không còn nhất quán.

### 5. Không ghi log

Không có log ở các bước:

- Bắt đầu đặt hàng.
- Trừ kho.
- Thanh toán.
- Lưu đơn.
- Lỗi.

Điều này gây khó khăn cho việc giám sát và debug.

### 6. Khó kiểm thử

Code phụ thuộc trực tiếp vào Repository và Payment Gateway.

Không có lớp trả về kết quả chuẩn.

Không có Unit Test.

---

# 2. Prompt cải tiến - Vòng 1 (Robustness)

```text
Hãy đóng vai trò là Java Backend Developer.

Nhiệm vụ:

Refactor đoạn code OrderPlacementService sau.

Yêu cầu:

- Kiểm tra order không được null.
- Kiểm tra danh sách sản phẩm không được rỗng.
- Kiểm tra Product tồn tại.
- Nếu sản phẩm hết hàng hoặc số lượng mua vượt tồn kho thì ném OutOfStockException.
- Nếu Payment Gateway phát sinh lỗi thì ném PaymentFailedException.
- Giữ nguyên nghiệp vụ hiện tại.
- Trả về mã Java hoàn chỉnh có chú thích.
```

---

# 3. Prompt cải tiến - Vòng 2 (Maintainability & Clean Code)

```text
Tiếp tục cải tiến đoạn code ở trên.

Yêu cầu:

- Thêm @Transactional để đảm bảo Atomicity.
- Nếu thanh toán thất bại phải rollback việc trừ kho.
- Sử dụng Lombok.
- Sử dụng @Slf4j.
- Ghi log INFO:
    + Bắt đầu đặt hàng
    + Trừ kho
    + Thanh toán
    + Lưu đơn

- Ghi log ERROR khi xảy ra lỗi.

Không thay đổi nghiệp vụ.
```

---

# 4. Prompt cải tiến - Vòng 3 (Context-specific Tuning)

```text
Tiếp tục tối ưu.

Yêu cầu:

- Trả về đối tượng OrderPlacementResult.
- Viết JUnit 5 sử dụng Mockito.
- Mock InventoryRepository.
- Mock PaymentGateway.
- Mock OrderRepository.

Viết test case:

Khi Payment Gateway ném PaymentFailedException thì:

- Exception phải được ném ra.
- Transaction rollback.
- Đơn hàng không được lưu.

Trả về đầy đủ mã Java.
```

---

# 5. Minh chứng chạy thực tế

## Prompt

```text
(Đính kèm Prompt Vòng 1 → Vòng 2 → Vòng 3)
```

## Phản hồi AI

```text
AI đã refactor OrderPlacementService theo các bước sau:

- Kiểm tra dữ liệu đầu vào.
- Kiểm tra tồn kho.
- Ném OutOfStockException khi hết hàng.
- Ném PaymentFailedException khi Gateway lỗi.
- Thêm @Transactional.
- Thêm Lombok.
- Thêm @Slf4j.
- Ghi log INFO và ERROR.
- Trả về OrderPlacementResult.
- Sinh Unit Test sử dụng Mockito.
```

### OrderPlacementService

```java
@Service
@RequiredArgsConstructor
@Slf4j
@Transactional
public class OrderPlacementService {

    private final InventoryRepository inventoryRepository;
    private final PaymentGateway paymentGateway;
    private final OrderRepository orderRepository;

    public OrderPlacementResult placeOrder(Order order) {

        if (order == null || order.getItems() == null || order.getItems().isEmpty()) {
            throw new IllegalArgumentException("Order không hợp lệ.");
        }

        log.info("Bắt đầu xử lý đơn hàng {}", order.getId());

        for (OrderItem item : order.getItems()) {

            Product product = inventoryRepository.findById(item.getProductId())
                    .orElseThrow(() ->
                            new OutOfStockException("Không tìm thấy sản phẩm."));

            if (product.getStock() < item.getQuantity()) {
                throw new OutOfStockException("Không đủ hàng trong kho.");
            }

            product.setStock(product.getStock() - item.getQuantity());
            inventoryRepository.save(product);

            log.info("Đã trừ kho sản phẩm {}", product.getId());
        }

        try {

            paymentGateway.charge(
                    order.getCustomerId(),
                    order.getTotalAmount());

            log.info("Thanh toán thành công.");

        } catch (Exception ex) {

            log.error("Thanh toán thất bại.", ex);

            throw new PaymentFailedException("Payment failed.");
        }

        orderRepository.save(order);

        log.info("Đơn hàng đã được lưu.");

        return new OrderPlacementResult(
                order.getId(),
                true,
                "SUCCESS");
    }
}
```

### JUnit Test

```java
@ExtendWith(MockitoExtension.class)
class OrderPlacementServiceTest {

    @Mock
    InventoryRepository inventoryRepository;

    @Mock
    PaymentGateway paymentGateway;

    @Mock
    OrderRepository orderRepository;

    @InjectMocks
    OrderPlacementService service;

    @Test
    void paymentFail_shouldThrowException() {

        Order order = new Order();

        doThrow(new RuntimeException())
                .when(paymentGateway)
                .charge(any(), any());

        assertThrows(
                PaymentFailedException.class,
                () -> service.placeOrder(order)
        );

        verify(orderRepository, never()).save(any());
    }
}
```
```