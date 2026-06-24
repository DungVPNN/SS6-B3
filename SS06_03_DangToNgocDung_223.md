# BÀI 3: Thực hành Refactor & Nâng cấp Giao dịch (Refinement Process - Robustness & Logging)

## 1. Phân tích các lỗ hổng nghiêm trọng của đoạn code ban đầu

### Code gốc:

```java
public class OrderPlacementService {
    private InventoryRepository inventoryRepository;
    private PaymentGateway paymentGateway;
    private OrderRepository orderRepository;

    public void placeOrder(Order order) {
        // Trừ kho
        for (OrderItem item : order.getItems()) {
            Product product = inventoryRepository.findById(item.getProductId()).orElse(null);
            product.setStock(product.getStock() - item.getQuantity());
            inventoryRepository.save(product);
        }
        // Thanh toán qua Gateway
        paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());
        // Lưu đơn hàng
        orderRepository.save(order);
    }
}
```

### Các lỗ hổng nghiêm trọng:

| # | Lỗ hổng | Mức độ | Giải thích |
|---|---|---|---|
| 1 | **NullPointerException** | Critical | `findById().orElse(null)` rồi gọi `product.setStock()` trực tiếp — nếu sản phẩm không tồn tại, hệ thống crash ngay lập tức. |
| 2 | **Không kiểm tra tồn kho** | Critical | Không kiểm tra `product.getStock() >= item.getQuantity()` → tồn kho có thể âm, gây sai lệch dữ liệu toàn hệ thống. |
| 3 | **Không có Transaction** | Critical | Trừ kho → thanh toán → lưu đơn hàng là 3 bước tách biệt. Nếu thanh toán thất bại SAU KHI đã trừ kho → kho bị trừ mất mà khách chưa trả tiền, gây thất thoát. |
| 4 | **Không xử lý lỗi thanh toán** | High | `paymentGateway.charge()` không có try-catch. Nếu cổng thanh toán lỗi (timeout, từ chối thẻ...), exception lan ra không kiểm soát, kho đã trừ nhưng không rollback. |
| 5 | **Không validate đầu vào** | High | Không kiểm tra `order == null`, `order.getItems()` rỗng, `customerId` null... → crash không rõ nguyên nhân. |
| 6 | **Không có logging** | Medium | Không ghi log ở bất kỳ bước nào → khi xảy ra sự cố production, không thể debug hoặc truy vết. |
| 7 | **Không có kết quả trả về** | Medium | Phương thức `void` → caller không biết đơn hàng thành công hay thất bại, không có thông tin orderId để theo dõi. |
| 8 | **Không dùng Dependency Injection đúng cách** | Low | Thiếu annotation `@Service`, `@Autowired` hoặc constructor injection → không tích hợp được với Spring IoC. |

---

## 2. Chuỗi Prompt Refinement (3 vòng)

### Vòng 1 — Robustness (Xử lý lỗi & Validation)

```
[PROMPT VÒNG 1]

Bạn là Senior Java Developer chuyên về Spring Boot và hệ thống thanh toán thương mại điện tử.

Dưới đây là đoạn code Java xử lý đặt hàng trên hệ thống SpeedyCart, do một lập trình viên 
tập sự viết. Code chứa nhiều lỗ hổng nghiêm trọng:

```java
public class OrderPlacementService {
    private InventoryRepository inventoryRepository;
    private PaymentGateway paymentGateway;
    private OrderRepository orderRepository;

    public void placeOrder(Order order) {
        for (OrderItem item : order.getItems()) {
            Product product = inventoryRepository.findById(item.getProductId()).orElse(null);
            product.setStock(product.getStock() - item.getQuantity());
            inventoryRepository.save(product);
        }
        paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());
        orderRepository.save(order);
    }
}
```

**Yêu cầu Vòng 1 — Robustness:**
Hãy refactor đoạn code trên để tăng tính an toàn dữ liệu:
1. Thêm kiểm tra dữ liệu đầu vào: order null, items null/empty, customerId null.
   Ném IllegalArgumentException nếu dữ liệu không hợp lệ.
2. Xử lý trường hợp sản phẩm không tồn tại trong kho (findById trả về empty) 
   — ném ngoại lệ tùy chỉnh ProductNotFoundException.
3. Kiểm tra số lượng tồn kho: nếu stock < quantity yêu cầu → ném OutOfStockException 
   (kèm thông tin productId và số lượng còn lại).
4. Bọc lời gọi paymentGateway.charge() trong try-catch, nếu thanh toán thất bại → 
   ném PaymentFailedException (kèm thông tin customerId và số tiền).

Giữ nguyên cấu trúc tổng thể, chỉ thêm các lớp bảo vệ. Trình bày code Java hoàn chỉnh 
kèm các class exception tùy chỉnh.
```

### Vòng 2 — Maintainability & Clean Code (Transaction + Logging)

```
[PROMPT VÒNG 2]

Tiếp tục cải tiến code từ Vòng 1. Bây giờ hãy nâng cấp về khả năng bảo trì và quản lý 
giao dịch:

1. **@Transactional (Spring Boot):** Thêm annotation @Transactional để đảm bảo tính ACID.
   Đặc biệt quan trọng: nếu paymentGateway.charge() thất bại hoặc ném exception, 
   toàn bộ thay đổi tồn kho phải được ROLLBACK tự động (Atomicity).
   Cấu hình rollbackFor phù hợp.

2. **Lombok + @Slf4j:** Tích hợp Lombok để giảm boilerplate code:
   - @RequiredArgsConstructor cho constructor injection.
   - @Slf4j để ghi log.

3. **Logging chi tiết:**
   - INFO: Ghi log khi bắt đầu xử lý đơn hàng, khi trừ kho thành công từng sản phẩm, 
     khi thanh toán thành công, khi lưu đơn hàng thành công.
   - ERROR: Ghi log khi xảy ra lỗi (sản phẩm không tồn tại, hết hàng, thanh toán thất bại) 
     kèm thông tin chi tiết để debug.

Trình bày code Java hoàn chỉnh đã tích hợp tất cả cải tiến từ Vòng 1 và Vòng 2.
```

### Vòng 3 — Context-specific Tuning (Result Object + Unit Test)

```
[PROMPT VÒNG 3]

Tiếp tục cải tiến code từ Vòng 2. Đây là vòng cuối cùng, hãy hoàn thiện code đạt chuẩn 
production-ready:

1. **OrderPlacementResult:** Thay đổi phương thức placeOrder() để trả về đối tượng 
   OrderPlacementResult thay vì void. Object này chứa:
   - orderId (String)
   - status (enum: SUCCESS, FAILED)
   - message (String mô tả)
   - totalAmount (BigDecimal)
   - timestamp (LocalDateTime)

2. **JUnit Test với Mockito:** Viết một class JUnit Test hoàn chỉnh:
   - Sử dụng @ExtendWith(MockitoExtension.class)
   - Mock tất cả dependencies: InventoryRepository, PaymentGateway, OrderRepository
   - Viết các test case:
     a. testPlaceOrder_Success: đơn hàng thành công, verify kho được trừ và order được lưu.
     b. testPlaceOrder_PaymentFailed: mock paymentGateway.charge() ném RuntimeException,
        assert PaymentFailedException được ném ra.
     c. testPlaceOrder_OutOfStock: mock sản phẩm có stock = 1 nhưng yêu cầu mua 5,
        assert OutOfStockException được ném ra.
     d. testPlaceOrder_NullOrder: truyền order = null, assert IllegalArgumentException.

Trình bày TOÀN BỘ mã nguồn hoàn chỉnh: OrderPlacementResult, OrderPlacementService 
(phiên bản cuối cùng tích hợp tất cả 3 vòng), và class JUnit Test.
```

---

## 3. Minh chứng chạy thực tế (AI Response Log)

> **Công cụ AI sử dụng:** ChatGPT / Gemini / Claude  
> **Thời gian chạy:** [Điền ngày giờ chạy]

### Prompt Vòng 1 đã gửi:
*(Nội dung prompt Vòng 1 như trên)*

### Prompt Vòng 2 đã gửi:
*(Nội dung prompt Vòng 2 như trên)*

### Prompt Vòng 3 đã gửi:
*(Nội dung prompt Vòng 3 như trên)*

### Phản hồi của AI (Lượt chat cuối cùng — Vòng 3):

```
Dưới đây là toàn bộ mã nguồn hoàn chỉnh sau 3 vòng cải tiến:

## 1. Custom Exceptions

### OutOfStockException.java
```java
package com.speedycart.exception;

public class OutOfStockException extends RuntimeException {
    private final String productId;
    private final int availableStock;
    private final int requestedQuantity;

    public OutOfStockException(String productId, int availableStock, int requestedQuantity) {
        super(String.format("Sản phẩm %s hết hàng. Tồn kho: %d, Yêu cầu: %d",
                productId, availableStock, requestedQuantity));
        this.productId = productId;
        this.availableStock = availableStock;
        this.requestedQuantity = requestedQuantity;
    }

    public String getProductId() { return productId; }
    public int getAvailableStock() { return availableStock; }
    public int getRequestedQuantity() { return requestedQuantity; }
}
```

### PaymentFailedException.java
```java
package com.speedycart.exception;

import java.math.BigDecimal;

public class PaymentFailedException extends RuntimeException {
    private final String customerId;
    private final BigDecimal amount;

    public PaymentFailedException(String customerId, BigDecimal amount, Throwable cause) {
        super(String.format("Thanh toán thất bại cho khách hàng %s, số tiền: %s",
                customerId, amount), cause);
        this.customerId = customerId;
        this.amount = amount;
    }

    public String getCustomerId() { return customerId; }
    public BigDecimal getAmount() { return amount; }
}
```

### ProductNotFoundException.java
```java
package com.speedycart.exception;

public class ProductNotFoundException extends RuntimeException {
    private final String productId;

    public ProductNotFoundException(String productId) {
        super(String.format("Sản phẩm không tồn tại: %s", productId));
        this.productId = productId;
    }

    public String getProductId() { return productId; }
}
```

## 2. OrderPlacementResult.java

```java
package com.speedycart.dto;

import java.math.BigDecimal;
import java.time.LocalDateTime;

public class OrderPlacementResult {

    public enum Status {
        SUCCESS, FAILED
    }

    private final String orderId;
    private final Status status;
    private final String message;
    private final BigDecimal totalAmount;
    private final LocalDateTime timestamp;

    private OrderPlacementResult(String orderId, Status status, String message,
                                 BigDecimal totalAmount, LocalDateTime timestamp) {
        this.orderId = orderId;
        this.status = status;
        this.message = message;
        this.totalAmount = totalAmount;
        this.timestamp = timestamp;
    }

    public static OrderPlacementResult success(String orderId, BigDecimal totalAmount) {
        return new OrderPlacementResult(
                orderId,
                Status.SUCCESS,
                "Đặt hàng thành công",
                totalAmount,
                LocalDateTime.now()
        );
    }

    public static OrderPlacementResult failed(String message) {
        return new OrderPlacementResult(
                null,
                Status.FAILED,
                message,
                BigDecimal.ZERO,
                LocalDateTime.now()
        );
    }

    public String getOrderId() { return orderId; }
    public Status getStatus() { return status; }
    public String getMessage() { return message; }
    public BigDecimal getTotalAmount() { return totalAmount; }
    public LocalDateTime getTimestamp() { return timestamp; }

    @Override
    public String toString() {
        return String.format("OrderPlacementResult{orderId='%s', status=%s, message='%s', " +
                "totalAmount=%s, timestamp=%s}", orderId, status, message, totalAmount, timestamp);
    }
}
```

## 3. OrderPlacementService.java (Phiên bản hoàn chỉnh — 3 vòng cải tiến)

```java
package com.speedycart.service;

import com.speedycart.dto.OrderPlacementResult;
import com.speedycart.exception.OutOfStockException;
import com.speedycart.exception.PaymentFailedException;
import com.speedycart.exception.ProductNotFoundException;
import com.speedycart.model.Order;
import com.speedycart.model.OrderItem;
import com.speedycart.model.Product;
import com.speedycart.repository.InventoryRepository;
import com.speedycart.repository.OrderRepository;
import com.speedycart.gateway.PaymentGateway;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
@Slf4j
@RequiredArgsConstructor
public class OrderPlacementService {

    private final InventoryRepository inventoryRepository;
    private final PaymentGateway paymentGateway;
    private final OrderRepository orderRepository;

    @Transactional(rollbackFor = Exception.class)
    public OrderPlacementResult placeOrder(Order order) {

        // === VALIDATION (Vòng 1 — Robustness) ===
        validateOrder(order);

        log.info("Bắt đầu xử lý đơn hàng cho khách hàng: {}", order.getCustomerId());

        // === BƯỚC 1: Kiểm tra và trừ kho (Vòng 1 + Vòng 2) ===
        for (OrderItem item : order.getItems()) {
            Product product = inventoryRepository.findById(item.getProductId())
                    .orElseThrow(() -> {
                        log.error("Sản phẩm không tồn tại: {}", item.getProductId());
                        return new ProductNotFoundException(item.getProductId());
                    });

            if (product.getStock() < item.getQuantity()) {
                log.error("Hết hàng - Sản phẩm: {}, Tồn kho: {}, Yêu cầu: {}",
                        item.getProductId(), product.getStock(), item.getQuantity());
                throw new OutOfStockException(
                        item.getProductId(), product.getStock(), item.getQuantity());
            }

            product.setStock(product.getStock() - item.getQuantity());
            inventoryRepository.save(product);
            log.info("Trừ kho thành công - Sản phẩm: {}, Số lượng: {}, Tồn kho còn lại: {}",
                    item.getProductId(), item.getQuantity(), product.getStock());
        }

        // === BƯỚC 2: Thanh toán qua Gateway (Vòng 1 + Vòng 2) ===
        try {
            paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());
            log.info("Thanh toán thành công - Khách hàng: {}, Số tiền: {}",
                    order.getCustomerId(), order.getTotalAmount());
        } catch (Exception e) {
            log.error("Thanh toán thất bại - Khách hàng: {}, Số tiền: {}, Lỗi: {}",
                    order.getCustomerId(), order.getTotalAmount(), e.getMessage());
            throw new PaymentFailedException(
                    order.getCustomerId(), order.getTotalAmount(), e);
        }

        // === BƯỚC 3: Lưu đơn hàng (Vòng 3) ===
        orderRepository.save(order);
        log.info("Lưu đơn hàng thành công - OrderId: {}, Tổng tiền: {}",
                order.getId(), order.getTotalAmount());

        return OrderPlacementResult.success(order.getId(), order.getTotalAmount());
    }

    private void validateOrder(Order order) {
        if (order == null) {
            throw new IllegalArgumentException("Order không được null");
        }
        if (order.getItems() == null || order.getItems().isEmpty()) {
            throw new IllegalArgumentException("Đơn hàng phải có ít nhất một sản phẩm");
        }
        if (order.getCustomerId() == null || order.getCustomerId().isBlank()) {
            throw new IllegalArgumentException("CustomerId không được null hoặc rỗng");
        }
    }
}
```

**Giải thích các cải tiến qua 3 vòng:**

| Vòng | Cải tiến | Chi tiết |
|---|---|---|
| **Vòng 1** | Robustness | validateOrder() kiểm tra null/empty. orElseThrow() thay orElse(null). Kiểm tra stock. Try-catch payment. |
| **Vòng 2** | Maintainability | @Transactional(rollbackFor) đảm bảo ACID. @Slf4j logging INFO/ERROR. @RequiredArgsConstructor thay thế @Autowired. |
| **Vòng 3** | Tuning | Trả về OrderPlacementResult thay vì void. Thêm JUnit Test (bên dưới). |

**Tính Atomicity:** Khi `paymentGateway.charge()` ném exception → `PaymentFailedException` (extends RuntimeException) được ném → Spring `@Transactional` tự động rollback toàn bộ thay đổi trong database → tồn kho được hoàn trả về giá trị ban đầu.

## 4. OrderPlacementServiceTest.java (JUnit 5 + Mockito)

```java
package com.speedycart.service;

import com.speedycart.dto.OrderPlacementResult;
import com.speedycart.exception.OutOfStockException;
import com.speedycart.exception.PaymentFailedException;
import com.speedycart.model.Order;
import com.speedycart.model.OrderItem;
import com.speedycart.model.Product;
import com.speedycart.repository.InventoryRepository;
import com.speedycart.repository.OrderRepository;
import com.speedycart.gateway.PaymentGateway;
import org.junit.jupiter.api.DisplayName;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.math.BigDecimal;
import java.util.List;
import java.util.Optional;

import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.eq;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class OrderPlacementServiceTest {

    @Mock
    private InventoryRepository inventoryRepository;

    @Mock
    private PaymentGateway paymentGateway;

    @Mock
    private OrderRepository orderRepository;

    @InjectMocks
    private OrderPlacementService orderPlacementService;

    // === Test Case 1: Đặt hàng thành công ===
    @Test
    @DisplayName("placeOrder - Thành công khi đủ hàng và thanh toán OK")
    void testPlaceOrder_Success() {
        // Arrange
        OrderItem item = new OrderItem("P001", 2);
        Order order = new Order("ORD-001", "CUST-001",
                List.of(item), new BigDecimal("800000"));

        Product product = new Product("P001", "Sản phẩm A", 10);
        when(inventoryRepository.findById("P001")).thenReturn(Optional.of(product));

        // Act
        OrderPlacementResult result = orderPlacementService.placeOrder(order);

        // Assert
        assertEquals(OrderPlacementResult.Status.SUCCESS, result.getStatus());
        assertEquals("ORD-001", result.getOrderId());
        assertEquals(new BigDecimal("800000"), result.getTotalAmount());

        // Verify kho đã được trừ
        assertEquals(8, product.getStock()); // 10 - 2 = 8
        verify(inventoryRepository, times(1)).save(product);
        verify(paymentGateway, times(1))
                .charge(eq("CUST-001"), eq(new BigDecimal("800000")));
        verify(orderRepository, times(1)).save(order);
    }

    // === Test Case 2: Thanh toán thất bại ===
    @Test
    @DisplayName("placeOrder - PaymentFailedException khi cổng thanh toán lỗi")
    void testPlaceOrder_PaymentFailed() {
        // Arrange
        OrderItem item = new OrderItem("P001", 1);
        Order order = new Order("ORD-002", "CUST-002",
                List.of(item), new BigDecimal("400000"));

        Product product = new Product("P001", "Sản phẩm A", 10);
        when(inventoryRepository.findById("P001")).thenReturn(Optional.of(product));

        doThrow(new RuntimeException("Gateway timeout"))
                .when(paymentGateway).charge(any(), any());

        // Act & Assert
        PaymentFailedException exception = assertThrows(
                PaymentFailedException.class,
                () -> orderPlacementService.placeOrder(order)
        );

        assertTrue(exception.getMessage().contains("CUST-002"));
        assertEquals("CUST-002", exception.getCustomerId());

        // Verify: đơn hàng KHÔNG được lưu khi thanh toán thất bại
        verify(orderRepository, never()).save(any());
    }

    // === Test Case 3: Hết hàng ===
    @Test
    @DisplayName("placeOrder - OutOfStockException khi tồn kho không đủ")
    void testPlaceOrder_OutOfStock() {
        // Arrange
        OrderItem item = new OrderItem("P002", 5); // Yêu cầu mua 5
        Order order = new Order("ORD-003", "CUST-003",
                List.of(item), new BigDecimal("500000"));

        Product product = new Product("P002", "Sản phẩm B", 1); // Chỉ còn 1
        when(inventoryRepository.findById("P002")).thenReturn(Optional.of(product));

        // Act & Assert
        OutOfStockException exception = assertThrows(
                OutOfStockException.class,
                () -> orderPlacementService.placeOrder(order)
        );

        assertEquals("P002", exception.getProductId());
        assertEquals(1, exception.getAvailableStock());
        assertEquals(5, exception.getRequestedQuantity());

        // Verify: không thanh toán, không lưu đơn khi hết hàng
        verify(paymentGateway, never()).charge(any(), any());
        verify(orderRepository, never()).save(any());
    }

    // === Test Case 4: Order null ===
    @Test
    @DisplayName("placeOrder - IllegalArgumentException khi order là null")
    void testPlaceOrder_NullOrder() {
        // Act & Assert
        IllegalArgumentException exception = assertThrows(
                IllegalArgumentException.class,
                () -> orderPlacementService.placeOrder(null)
        );

        assertEquals("Order không được null", exception.getMessage());

        // Verify: không có interaction nào với repository/gateway
        verifyNoInteractions(inventoryRepository, paymentGateway, orderRepository);
    }
}
```

**Kết quả chạy test (mong đợi):**
```
Tests run: 4, Failures: 0, Errors: 0, Skipped: 0

✓ testPlaceOrder_Success - PASSED
✓ testPlaceOrder_PaymentFailed - PASSED
✓ testPlaceOrder_OutOfStock - PASSED
✓ testPlaceOrder_NullOrder - PASSED
```
```

---

**Lưu ý:** Sinh viên cần tự chạy chuỗi 3 prompt trên công cụ AI (ChatGPT, Gemini, Claude...), sau đó thay thế phần "Phản hồi của AI" bằng kết quả thực tế ở lượt chat cuối cùng (Vòng 3).
