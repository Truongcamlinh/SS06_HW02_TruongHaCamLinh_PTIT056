# BÀI 2: Thực hành Xây dựng Thuật toán Khuyến mãi Phức tạp

## Chain-of-thought - CoT

## 1. Tầm quan trọng của thứ tự ưu tiên tính toán

Trong các nghiệp vụ thương mại điện tử, kế toán và tài chính, thứ tự áp dụng khuyến mãi ảnh hưởng trực tiếp đến số tiền cuối cùng khách hàng phải trả. Nếu áp dụng sai thứ tự, hệ thống có thể tính sai coupon, sai chiết khấu thành viên, sai VAT hoặc sai điều kiện miễn phí vận chuyển.

Ví dụ, nếu tính VAT trước khi trừ khuyến mãi thì khách hàng có thể bị tính thuế trên phần tiền đã được giảm. Ngược lại, nếu miễn phí vận chuyển dựa trên tổng tiền sai thời điểm, doanh nghiệp có thể bị thất thoát chi phí vận hành. Vì vậy, bài toán này cần prompt yêu cầu AI suy luận theo từng bước, dry-run bằng dữ liệu cụ thể và sau đó mới sinh mã nguồn.

## 2. Prompt CoT do em thiết kế

```text id="ffwhki"
Bạn là Senior Java Backend Developer kiêm chuyên gia nghiệp vụ thương mại điện tử.

Tôi đang xây dựng chức năng tính tổng tiền thanh toán cho hệ thống SpeedyCart. Đây là bài toán tài chính nên thứ tự áp dụng quy tắc rất quan trọng.

Yêu cầu:
Đừng viết code ngay. Hãy phân tích theo từng bước trước, sau đó mới sinh mã nguồn Java.

Bối cảnh nghiệp vụ:
1. Tính tổng tiền gốc của các sản phẩm trong giỏ hàng.
2. Áp dụng giảm giá trực tiếp trên từng sản phẩm nếu sản phẩm đó đang giảm giá.
3. Áp dụng coupon nếu đủ điều kiện. Coupon giảm 50,000 VND, chỉ áp dụng nếu tổng tiền sau giảm giá sản phẩm đạt tối thiểu 500,000 VND.
4. Áp dụng chiết khấu thành viên trên tổng tiền đã trừ coupon:
   - Gold giảm 5%
   - Platinum giảm 10%
5. Tính VAT 10% trên tổng tiền sau khi đã trừ tất cả chiết khấu.
6. Tính phí vận chuyển:
   - Mặc định 30,000 VND cho khoảng cách dưới hoặc bằng 10km.
   - Mỗi km vượt quá 10km cộng thêm 5,000 VND.
   - Miễn phí vận chuyển nếu tổng tiền sau chiết khấu và trước thuế lớn hơn 1,000,000 VND.
7. Tổng thanh toán cuối cùng = tiền sau chiết khấu + VAT + phí vận chuyển.

Yêu cầu CoT:
1. Xác định đúng thứ tự tính toán và giải thích vì sao.
2. Liệt kê công thức cho từng bước.
3. Dry-run bằng tay với ca kiểm thử:
   - Sản phẩm A: số lượng 2, giá gốc 400,000 VND/sản phẩm, giảm trực tiếp 10%.
   - Sản phẩm B: số lượng 1, giá gốc 300,000 VND, không giảm.
   - Coupon giảm 50,000 VND, đơn hàng tối thiểu 500,000 VND.
   - Khách hàng hạng Gold, giảm 5%.
   - Địa chỉ cách kho 12km.
4. Sau khi phân tích xong, sinh class Java OrderCalculator có phương thức calculateTotal(Order order).
5. Dùng BigDecimal cho toàn bộ phép tính tiền tệ.
6. Code cần rõ ràng, có các class tối thiểu: Order, OrderItem, Coupon, CustomerLevel, OrderCalculator.
7. Trình bày mã nguồn Java hoàn chỉnh trong khối code markdown.
```

## 3. Minh chứng chạy thực tế - Text log phản hồi AI

````markdown id="7f0n0p"
## Phản hồi AI

### 1. Thứ tự tính toán đúng

Với bài toán SpeedyCart, thứ tự nên thực hiện như sau:

1. **Tính tổng tiền gốc của giỏ hàng**  
   Đây là cơ sở ban đầu để biết tổng giá trị sản phẩm trước khi áp dụng bất kỳ ưu đãi nào.

2. **Áp dụng giảm giá trực tiếp trên từng sản phẩm**  
   Giảm giá sản phẩm là ưu đãi gắn trực tiếp với từng mặt hàng, nên cần tính trước coupon và chiết khấu thành viên.

3. **Áp dụng coupon**  
   Coupon được kiểm tra dựa trên tổng tiền sau giảm giá sản phẩm. Nếu tổng sau giảm sản phẩm đạt mức tối thiểu, coupon mới được áp dụng.

4. **Áp dụng chiết khấu thành viên**  
   Chiết khấu thành viên tính trên số tiền còn lại sau khi đã trừ coupon.

5. **Tính VAT**  
   VAT được tính trên tổng tiền sau khi đã trừ tất cả chiết khấu.

6. **Tính phí vận chuyển**  
   Phí vận chuyển được tính sau khi xác định tổng tiền sau chiết khấu và trước thuế. Nếu tổng này lớn hơn 1,000,000 VND thì miễn phí vận chuyển.

7. **Tính tổng cuối cùng**  
   Tổng thanh toán = tiền sau chiết khấu + VAT + phí vận chuyển.

---

### 2. Công thức từng bước

```text
grossTotal = tổng(price * quantity)

productDiscountedTotal = tổng(price * quantity * (1 - productDiscountRate))

couponDiscount =
    nếu productDiscountedTotal >= couponMinimumAmount
    thì min(couponAmount, productDiscountedTotal)
    ngược lại 0

afterCoupon = productDiscountedTotal - couponDiscount

loyaltyDiscount =
    nếu Gold: afterCoupon * 5%
    nếu Platinum: afterCoupon * 10%
    nếu Normal: 0

beforeTax = afterCoupon - loyaltyDiscount

vat = beforeTax * 10%

shippingFee =
    nếu beforeTax > 1,000,000 thì 0
    nếu distance <= 10 thì 30,000
    nếu distance > 10 thì 30,000 + (distance - 10) * 5,000

finalTotal = beforeTax + vat + shippingFee
```

---

### 3. Dry-run ca kiểm thử

#### Dữ liệu đầu vào

```text
Sản phẩm A:
- Số lượng: 2
- Giá gốc: 400,000 VND
- Giảm trực tiếp: 10%

Sản phẩm B:
- Số lượng: 1
- Giá gốc: 300,000 VND
- Không giảm

Coupon:
- Giảm: 50,000 VND
- Điều kiện tối thiểu: 500,000 VND

Khách hàng:
- Hạng Gold: giảm 5%

Khoảng cách giao hàng:
- 12km
```

#### Bước 1: Tổng tiền gốc

```text
A = 400,000 * 2 = 800,000
B = 300,000 * 1 = 300,000

grossTotal = 800,000 + 300,000 = 1,100,000 VND
```

#### Bước 2: Giảm giá trực tiếp sản phẩm

```text
A sau giảm 10% = 800,000 - 80,000 = 720,000
B không giảm = 300,000

productDiscountedTotal = 720,000 + 300,000 = 1,020,000 VND
```

#### Bước 3: Áp dụng coupon

```text
productDiscountedTotal = 1,020,000 >= 500,000
=> đủ điều kiện áp dụng coupon

couponDiscount = 50,000

afterCoupon = 1,020,000 - 50,000 = 970,000 VND
```

#### Bước 4: Chiết khấu thành viên Gold

```text
Gold discount = 970,000 * 5% = 48,500

beforeTax = 970,000 - 48,500 = 921,500 VND
```

#### Bước 5: VAT 10%

```text
vat = 921,500 * 10% = 92,150 VND
```

#### Bước 6: Phí vận chuyển

```text
beforeTax = 921,500 <= 1,000,000
=> không được miễn phí vận chuyển

Khoảng cách = 12km
10km đầu = 30,000
2km vượt thêm = 2 * 5,000 = 10,000

shippingFee = 40,000 VND
```

#### Bước 7: Tổng thanh toán cuối cùng

```text
finalTotal = 921,500 + 92,150 + 40,000
finalTotal = 1,053,650 VND
```

---

### 4. Mã nguồn Java hoàn chỉnh

```java
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.List;

enum CustomerLevel {
    NORMAL,
    GOLD,
    PLATINUM
}

class OrderItem {

    private final String productName;
    private final BigDecimal unitPrice;
    private final int quantity;
    private final BigDecimal productDiscountRate;

    public OrderItem(
            String productName,
            BigDecimal unitPrice,
            int quantity,
            BigDecimal productDiscountRate
    ) {
        this.productName = productName;
        this.unitPrice = unitPrice;
        this.quantity = quantity;
        this.productDiscountRate = productDiscountRate;
    }

    public BigDecimal getSubtotalBeforeDiscount() {
        return unitPrice.multiply(BigDecimal.valueOf(quantity));
    }

    public BigDecimal getSubtotalAfterProductDiscount() {
        BigDecimal discountAmount = getSubtotalBeforeDiscount()
                .multiply(productDiscountRate);

        return getSubtotalBeforeDiscount().subtract(discountAmount);
    }

    public String getProductName() {
        return productName;
    }
}

class Coupon {

    private final BigDecimal discountAmount;
    private final BigDecimal minimumOrderAmount;

    public Coupon(
            BigDecimal discountAmount,
            BigDecimal minimumOrderAmount
    ) {
        this.discountAmount = discountAmount;
        this.minimumOrderAmount = minimumOrderAmount;
    }

    public BigDecimal getDiscountAmount() {
        return discountAmount;
    }

    public BigDecimal getMinimumOrderAmount() {
        return minimumOrderAmount;
    }
}

class Order {

    private final List<OrderItem> items;
    private final Coupon coupon;
    private final CustomerLevel customerLevel;
    private final int distanceKm;

    public Order(
            List<OrderItem> items,
            Coupon coupon,
            CustomerLevel customerLevel,
            int distanceKm
    ) {
        this.items = items;
        this.coupon = coupon;
        this.customerLevel = customerLevel;
        this.distanceKm = distanceKm;
    }

    public List<OrderItem> getItems() {
        return items;
    }

    public Coupon getCoupon() {
        return coupon;
    }

    public CustomerLevel getCustomerLevel() {
        return customerLevel;
    }

    public int getDistanceKm() {
        return distanceKm;
    }
}

public class OrderCalculator {

    private static final BigDecimal VAT_RATE = new BigDecimal("0.10");
    private static final BigDecimal GOLD_RATE = new BigDecimal("0.05");
    private static final BigDecimal PLATINUM_RATE = new BigDecimal("0.10");
    private static final BigDecimal FREE_SHIPPING_THRESHOLD =
            new BigDecimal("1000000");
    private static final BigDecimal BASE_SHIPPING_FEE =
            new BigDecimal("30000");
    private static final BigDecimal EXTRA_FEE_PER_KM =
            new BigDecimal("5000");

    public BigDecimal calculateTotal(Order order) {
        validateOrder(order);

        BigDecimal productDiscountedTotal =
                calculateProductDiscountedTotal(order);

        BigDecimal couponDiscount =
                calculateCouponDiscount(productDiscountedTotal, order.getCoupon());

        BigDecimal afterCoupon =
                productDiscountedTotal.subtract(couponDiscount);

        BigDecimal loyaltyDiscount =
                calculateLoyaltyDiscount(afterCoupon, order.getCustomerLevel());

        BigDecimal beforeTax =
                afterCoupon.subtract(loyaltyDiscount);

        BigDecimal vat =
                beforeTax.multiply(VAT_RATE);

        BigDecimal shippingFee =
                calculateShippingFee(beforeTax, order.getDistanceKm());

        return beforeTax
                .add(vat)
                .add(shippingFee)
                .setScale(0, RoundingMode.HALF_UP);
    }

    private BigDecimal calculateProductDiscountedTotal(Order order) {
        BigDecimal total = BigDecimal.ZERO;

        for (OrderItem item : order.getItems()) {
            total = total.add(item.getSubtotalAfterProductDiscount());
        }

        return total;
    }

    private BigDecimal calculateCouponDiscount(
            BigDecimal productDiscountedTotal,
            Coupon coupon
    ) {
        if (coupon == null) {
            return BigDecimal.ZERO;
        }

        if (productDiscountedTotal.compareTo(
                coupon.getMinimumOrderAmount()
        ) < 0) {
            return BigDecimal.ZERO;
        }

        return coupon.getDiscountAmount().min(productDiscountedTotal);
    }

    private BigDecimal calculateLoyaltyDiscount(
            BigDecimal afterCoupon,
            CustomerLevel customerLevel
    ) {
        if (customerLevel == CustomerLevel.GOLD) {
            return afterCoupon.multiply(GOLD_RATE);
        }

        if (customerLevel == CustomerLevel.PLATINUM) {
            return afterCoupon.multiply(PLATINUM_RATE);
        }

        return BigDecimal.ZERO;
    }

    private BigDecimal calculateShippingFee(
            BigDecimal beforeTax,
            int distanceKm
    ) {
        if (beforeTax.compareTo(FREE_SHIPPING_THRESHOLD) > 0) {
            return BigDecimal.ZERO;
        }

        if (distanceKm <= 10) {
            return BASE_SHIPPING_FEE;
        }

        int extraKm = distanceKm - 10;

        return BASE_SHIPPING_FEE.add(
                EXTRA_FEE_PER_KM.multiply(BigDecimal.valueOf(extraKm))
        );
    }

    private void validateOrder(Order order) {
        if (order == null) {
            throw new IllegalArgumentException("Order must not be null");
        }

        if (order.getItems() == null || order.getItems().isEmpty()) {
            throw new IllegalArgumentException("Order items must not be empty");
        }

        if (order.getDistanceKm() < 0) {
            throw new IllegalArgumentException("Distance must not be negative");
        }
    }
}
```

---

### 5. Kết luận

Class `OrderCalculator` sử dụng `BigDecimal` để tránh sai số tiền tệ và tách từng bước tính toán thành các phương thức riêng. Cách này giúp code dễ đọc, dễ kiểm thử và giảm rủi ro sai thứ tự áp dụng khuyến mãi.
````

## 4. Kết luận

Prompt trên áp dụng kỹ thuật Chain-of-thought vì yêu cầu AI phân tích thứ tự nghiệp vụ, viết công thức, dry-run bằng tay, rồi cuối cùng mới sinh code. Cách làm này giúp giảm rủi ro AI viết code đúng cú pháp nhưng sai logic tài chính.
