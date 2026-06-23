# IT212_SS7_HW02 - Tối ưu Prompt giải nghĩa Stack Trace và gỡ lỗi

// Prompt sau khi tối ưu

```text
Bạn là một chuyên gia gỡ lỗi Java (Java Debugger) có kinh nghiệm phân tích Stack Trace và xử lý lỗi runtime trong dự án Spring Boot.

Mục tiêu:
Hãy phân tích lỗi NullPointerException trong lớp PaymentProcessor, chỉ ra nguyên nhân gốc rễ và đề xuất cách sửa an toàn nhất.

Ngữ cảnh:
Tôi đang chạy thử nghiệm lớp PaymentProcessor để xử lý thanh toán theo loại tiền tệ. Chương trình bị sập khi gọi phương thức processPayment().

Mã nguồn gây lỗi:

import java.util.Map;

public class PaymentProcessor {

    private Map<String, Double> exchangeRates; // Chưa được khởi tạo (null)

    public double processPayment(String currency, double amount) {

        double rate = exchangeRates.get(currency); // Dòng gây lỗi NullPointerException

        return amount * rate;
    }
}

Stack Trace thực tế:

Exception in thread "main" java.lang.NullPointerException:
Cannot invoke "java.util.Map.get(Object)" because "this.exchangeRates" is null
    at PaymentProcessor.processPayment(PaymentProcessor.java:7)
    at Main.main(Main.java:8)

Ràng buộc:
1. Phải giải thích Root Cause của lỗi.
2. Không được chỉ sửa tạm bằng cách kiểm tra null qua loa.
3. Hãy sửa an toàn bằng cách khởi tạo exchangeRates bằng ConcurrentHashMap.
4. Không phá vỡ tính bao đóng Encapsulation của OOP.
5. Trường exchangeRates vẫn phải để private.
6. Cần kiểm tra currency không được null hoặc rỗng.
7. Cần kiểm tra amount phải lớn hơn 0.
8. Nếu currency không tồn tại trong exchangeRates, phải ném UnsupportedCurrencyException.
9. Viết mã nguồn Java hoàn chỉnh gồm PaymentProcessor và Custom Exception cần thiết.
10. Giải thích ngắn gọn vì sao cách sửa này an toàn hơn.

Định dạng đầu ra:
- Giải thích nguyên nhân lỗi.
- Mã nguồn Java đã sửa trong khối code.
- Giải thích ngắn gọn các điểm cải tiến.
```

// Phản hồi từ AI

```text
Nguyên nhân gốc rễ của lỗi là biến exchangeRates được khai báo nhưng chưa được khởi tạo. Trong Java, biến instance kiểu object nếu không được gán giá trị ban đầu sẽ có giá trị mặc định là null.

Khi phương thức processPayment() gọi exchangeRates.get(currency), chương trình đang cố gọi phương thức get() trên một object null. Vì vậy Java ném ra NullPointerException.

Cách sửa an toàn là khởi tạo exchangeRates bằng ConcurrentHashMap, giữ field này là private để đảm bảo Encapsulation, đồng thời cung cấp method addExchangeRate() để cập nhật tỷ giá một cách có kiểm soát. Ngoài ra cần kiểm tra currency, amount và trường hợp loại tiền tệ chưa được hỗ trợ.
```

// Mã nguồn Java đã sửa hoàn chỉnh do AI sinh ra

```java
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public class PaymentProcessor {

    private final Map<String, Double> exchangeRates;

    public PaymentProcessor() {
        this.exchangeRates = new ConcurrentHashMap<>();
    }

    public void addExchangeRate(String currency, double rate) {

        validateCurrency(currency);

        if (rate <= 0) {
            throw new IllegalArgumentException(
                    "Exchange rate must be greater than 0"
            );
        }

        exchangeRates.put(currency, rate);
    }

    public double processPayment(String currency, double amount) {

        validateCurrency(currency);

        if (amount <= 0) {
            throw new IllegalArgumentException(
                    "Payment amount must be greater than 0"
            );
        }

        Double rate = exchangeRates.get(currency);

        if (rate == null) {
            throw new UnsupportedCurrencyException(
                    "Unsupported currency: " + currency
            );
        }

        return amount * rate;
    }

    private void validateCurrency(String currency) {

        if (currency == null || currency.trim().isEmpty()) {
            throw new IllegalArgumentException(
                    "Currency must not be null or empty"
            );
        }
    }
}
```

```java
public class UnsupportedCurrencyException extends RuntimeException {

    public UnsupportedCurrencyException(String message) {
        super(message);
    }
}
```

// Giải thích điểm cải tiến

```text
- exchangeRates được khởi tạo trong constructor bằng ConcurrentHashMap nên không còn bị null.
- Trường exchangeRates vẫn là private final, không bị truy cập trực tiếp từ bên ngoài.
- ConcurrentHashMap an toàn hơn trong môi trường nhiều luồng so với HashMap thông thường.
- addExchangeRate() giúp cập nhật tỷ giá có kiểm soát thay vì public trực tiếp Map.
- processPayment() kiểm tra currency rỗng, amount <= 0 và currency không tồn tại.
- UnsupportedCurrencyException giúp lỗi nghiệp vụ rõ ràng hơn thay vì NullPointerException.
```

// Nhận xét cá nhân

Qua bài này, em thấy prompt thô “Tôi bị lỗi NullPointerException, sửa hộ tôi” không đủ tốt vì AI không có đủ code và Stack Trace để phân tích chính xác. Prompt tối ưu cần cung cấp đầy đủ mã nguồn, Stack Trace, vai trò của AI và ràng buộc kỹ thuật.

Khi có đủ ngữ cảnh, AI không chỉ sửa lỗi null mà còn cải thiện thiết kế code theo hướng an toàn hơn, giữ được tính bao đóng OOP và xử lý các trường hợp biên như currency rỗng, amount không hợp lệ hoặc loại tiền tệ chưa được hỗ trợ.