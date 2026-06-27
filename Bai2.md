# BÀI 2: TỐI ƯU PROMPT GIẢI NGHĨA STACK TRACE VÀ GỠ LỖI

## 1. Nội dung Prompt sau khi tối ưu

```text
Hãy đóng vai trò là một chuyên gia gỡ lỗi Java (Java Debugger) trong dự án Spring Boot.

[Bối cảnh]
Tôi đang chạy thử nghiệm lớp PaymentProcessor và chương trình bị sập do lỗi NullPointerException.

[Mã nguồn hiện tại]
import java.util.Map;

public class PaymentProcessor {

    private Map<String, Double> exchangeRates; // Chưa được khởi tạo (null)

    public double processPayment(String currency, double amount) {
        double rate = exchangeRates.get(currency); // Dòng gây lỗi NullPointerException
        return amount * rate;
    }
}

[Stack Trace thực tế]
Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.Map.get(Object)" because "this.exchangeRates" is null
    at PaymentProcessor.processPayment(PaymentProcessor.java:7)
    at Main.main(Main.java:8)

[Yêu cầu xử lý]
1. Giải thích nguyên nhân gốc rễ (Root Cause) của lỗi dựa trên Stack Trace.
2. Chỉ rõ dòng code gây lỗi và vì sao lỗi xảy ra.
3. Đề xuất cách sửa an toàn nhất.
4. Khởi tạo exchangeRates bằng ConcurrentHashMap để tránh null và hỗ trợ môi trường đa luồng.
5. Không phá vỡ tính bao đóng (Encapsulation) của OOP: không để exchangeRates public, không trả trực tiếp Map nội bộ ra bên ngoài.
6. Kiểm tra thêm các dữ liệu biên như currency null/rỗng, amount <= 0, hoặc currency chưa có tỷ giá.

[Đầu ra mong muốn]
- Giải thích lỗi ngắn gọn, rõ ràng.
- Cung cấp mã nguồn Java đã sửa hoàn chỉnh.
- Giải thích vì sao cách sửa này an toàn hơn.
```

---

## 2. Mã nguồn Java đã sửa hoàn chỉnh và giải thích lỗi

```java
import java.util.Map;
import java.util.Objects;
import java.util.concurrent.ConcurrentHashMap;

public class PaymentProcessor {

    private final Map<String, Double> exchangeRates;

    public PaymentProcessor() {
        this.exchangeRates = new ConcurrentHashMap<>();

        // Dữ liệu mẫu ban đầu
        this.exchangeRates.put("USD", 1.0);
        this.exchangeRates.put("VND", 25000.0);
        this.exchangeRates.put("EUR", 0.92);
    }

    public void updateExchangeRate(String currency, double rate) {
        if (currency == null || currency.isBlank()) {
            throw new IllegalArgumentException("Currency must not be null or blank.");
        }

        if (rate <= 0) {
            throw new IllegalArgumentException("Exchange rate must be greater than 0.");
        }

        exchangeRates.put(currency.toUpperCase(), rate);
    }

    public double processPayment(String currency, double amount) {
        if (currency == null || currency.isBlank()) {
            throw new IllegalArgumentException("Currency must not be null or blank.");
        }

        if (amount <= 0) {
            throw new IllegalArgumentException("Amount must be greater than 0.");
        }

        String normalizedCurrency = currency.toUpperCase();

        Double rate = exchangeRates.get(normalizedCurrency);

        if (rate == null) {
            throw new IllegalArgumentException(
                    "Exchange rate not found for currency: " + normalizedCurrency
            );
        }

        return amount * rate;
    }
}
```

```java
public class Main {
    public static void main(String[] args) {
        PaymentProcessor processor = new PaymentProcessor();

        double result = processor.processPayment("USD", 100);

        System.out.println("Processed amount: " + result);
    }
}
```

---

## 3. Giải thích lỗi

Lỗi xảy ra tại dòng:

```java
double rate = exchangeRates.get(currency);
```

Nguyên nhân gốc rễ là biến `exchangeRates` được khai báo nhưng chưa được khởi tạo:

```java
private Map<String, Double> exchangeRates;
```

Vì vậy, giá trị của `exchangeRates` là `null`. Khi chương trình gọi:

```java
exchangeRates.get(currency);
```

Java cố gọi phương thức `get()` trên một đối tượng đang là `null`, nên sinh ra lỗi:

```text
NullPointerException
```

Stack Trace cũng đã chỉ rõ nguyên nhân:

```text
Cannot invoke "java.util.Map.get(Object)" because "this.exchangeRates" is null
```

Nghĩa là chương trình không thể gọi `Map.get()` vì `exchangeRates` chưa được khởi tạo.

---

## 4. Vì sao cách sửa này an toàn?

Cách sửa sử dụng:

```java
private final Map<String, Double> exchangeRates;
```

và khởi tạo trong constructor:

```java
this.exchangeRates = new ConcurrentHashMap<>();
```

Ưu điểm:

* Tránh lỗi `NullPointerException` vì `exchangeRates` luôn được khởi tạo.
* Dùng `ConcurrentHashMap` an toàn hơn trong môi trường đa luồng.
* Dùng `private final` để đảm bảo biến không bị gán lại tùy tiện.
* Không public trực tiếp `exchangeRates`, giúp giữ tính bao đóng của OOP.
* Cung cấp phương thức `updateExchangeRate()` để cập nhật tỷ giá có kiểm soát.
* Kiểm tra thêm các trường hợp biên như:

    * `currency` null hoặc rỗng.
    * `amount <= 0`.
    * `currency` chưa có tỷ giá.
    * `rate <= 0`.

Do đó, chương trình không chỉ hết lỗi `NullPointerException`, mà còn an toàn và đúng nguyên tắc thiết kế hướng đối tượng hơn.

```
```
