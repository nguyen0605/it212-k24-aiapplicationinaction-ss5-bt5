# BÀI 5: Sáng tạo (Thiết kế Quy trình & Prompt cho Bộ Giới hạn Tần suất - Rate Limiter)

## 1. Mô tả ngắn gọn ý đồ thiết kế quy trình 3 bước
Quy trình được thiết kế nhằm mục đích dẫn dắt AI đi qua các giai đoạn từ tư duy giải pháp, xử lý rủi ro thực tế cho đến triển khai kỹ thuật:
* **Bước 1 (Lựa chọn thuật toán):** Tư vấn và so sánh điểm mạnh/yếu của các thuật toán Rate Limiter phổ biến trong Java để định hướng giải pháp tối ưu.
* **Bước 2 (Giải quyết bài toán phân tán):** Đưa ra kịch bản giả định phân tán để nâng cấp mô hình từ cục bộ (Local memory) sang bộ nhớ tập trung (Redis), đảm bảo tính chính xác cho hệ thống phân tán đa máy chủ.
* **Bước 3 (Triển khai mã nguồn & Fallback):** Áp dụng kỹ thuật sinh mã CoT (suy nghĩ từng bước) để yêu cầu AI sinh mã nguồn Java Spring Boot kết nối Redis ổn định, đồng thời cấu hình cơ chế Fallback (nếu Redis sập thì hệ thống vẫn cho qua hoặc fallback về local memory để bảo vệ ứng dụng).

---

## 2. Nội dung 3 Prompt thiết kế

### Bước 1: Tư vấn và lựa chọn thuật toán (Options & Trade-offs)
```text
Hãy đóng vai trò là một System Architect. Tôi cần thiết kế tính năng giới hạn tần suất truy cập (Rate Limiting) cho cổng API Gateway của ứng dụng tài chính SafePay. Quy tắc: Mỗi API Key chỉ được phép gửi tối đa 100 yêu cầu trong vòng 1 phút.
Nhiệm vụ của bạn là so sánh chi tiết 2 thuật toán phổ biến: Token Bucket và Fixed Window trong Java. Hãy chỉ ra ưu và nhược điểm của từng loại và khuyên dùng thuật toán nào cho hệ thống này.
```

### Bước 2: Phân tích kịch bản giả định (What-if Distributed Scenario)
```text
Dựa trên thuật toán đã phân tích ở Bước 1. Hãy đóng vai trò kỹ sư hạ tầng phân tán để trả lời kịch bản:
"Nếu SafePay hiện tại chạy trên cụm 3 máy chủ (Distributed System), việc lưu trữ biến đếm (Rate Limit Counter) trong bộ nhớ cục bộ (Local memory) của từng máy sẽ gây ra sai lệch (người dùng có thể gửi tới 300 requests/phút nếu request được chia đều qua Load Balancer).
Hãy đề xuất giải pháp sử dụng Redis làm kho lưu trữ tập trung để đối phó với kịch bản này."
```

### Bước 3: Thiết kế Prompt sinh mã nguồn CoT (Code Generation with CoT)
```text
Hãy đóng vai trò là một Java Senior Developer. 
Hãy viết một class Java Spring Boot triển khai Rate Limiter phân tán dựa trên Redis bằng cách sử dụng Spring Data Redis.

[Yêu cầu kỹ thuật và CoT]
1. Hãy suy nghĩ từng bước (Chain-of-thought) để thiết kế thuật toán Redis Rate Limiter sử dụng Redis Script (Lua Script) hoặc Redis Key increment có đặt thời gian hết hạn (TTL).
2. Viết class RedisRateLimiter với phương thức public boolean isAllowed(String apiKey).
3. Đề xuất cơ chế Fallback: Nếu kết nối Redis đột ngột bị sập (lỗi kết nối, Redis crash), hãy thiết kế để ứng dụng vẫn hoạt động bình thường (ví dụ: cho phép tất cả các request đi qua hoặc fallback tạm thời về Local Memory Rate Limiter bằng Caffeine Cache) để tránh làm nghẽn toàn bộ cổng thanh toán. Ghi log lỗi bằng @Slf4j.
```

---

## 3. Minh chứng chạy thực tế (Prompt & Phản hồi của AI)

```markdown
### LƯỢT CHAT 1: SO SÁNH THUẬT TOÁN (BƯỚC 1)

**User Prompt:**
[Nội dung Prompt Bước 1 ở trên]

**AI Response:**
Chào bạn! Tôi xin đưa ra so sánh chi tiết giữa 2 thuật toán giới hạn tần suất truy cập phổ biến cho SafePay như sau:

#### Bảng so sánh Token Bucket vs Fixed Window

| Thuật toán | Nguyên lý hoạt động | Ưu điểm | Nhược điểm |
| :--- | :--- | :--- | :--- |
| **Fixed Window** | Chia thời gian thành các cửa sổ cố định (ví dụ: phút 1, phút 2). Đếm số lượng request trong cửa sổ đó. Nếu vượt quá 100, từ chối. | Cực kỳ đơn giản để cài đặt, tốn ít bộ nhớ. | Gặp hiện tượng **"Nhồi nhét tải ở biên" (Burst at boundary)**. Người dùng có thể gửi 100 request ở giây thứ 59 và 100 request ở giây thứ 61, dẫn đến 200 request trong vòng 2 giây mà không bị chặn. |
| **Token Bucket** | Một chiếc xô chứa tối đa $N$ token. Mỗi giây tự động nạp thêm $R$ token vào xô. Mỗi request tiêu tốn 1 token. Nếu xô hết token, request bị từ chối. | Xử lý mượt mà lượng tải tăng đột biến một cách ổn định, không bị nhồi nhét tải ở biên. | Phức tạp hơn trong việc triển khai và tính toán thời gian nạp token thực tế. |

**Khuyên dùng:** Đối với cổng thanh toán tài chính như SafePay, **Token Bucket** là giải pháp tối ưu và an toàn hơn vì nó chống được hiện tượng nhồi nhét tải đột biến ở biên cửa sổ, bảo vệ các dịch vụ phía sau tốt hơn. Tuy nhiên, nếu cần triển khai nhanh và tốn ít tài nguyên, **Fixed Window** hoặc biến thể **Sliding Window Log** cũng thường được lựa chọn cùng với Redis.

---

### LƯỢT CHAT 2: GIẢI PHÁP PHÂN TÁN VỚI REDIS (BƯỚC 2)

**User Prompt:**
[Nội dung Prompt Bước 2 ở trên]

**AI Response:**
Để giải quyết bài toán Rate Limiting trên cụm 3 máy chủ phân tán của SafePay, việc lưu trữ biến đếm trong bộ nhớ cục bộ (RAM của JVM) chắc chắn sẽ bị sai lệch do Load Balancer phân phối ngẫu nhiên các request.

#### Giải pháp đề xuất: Tập trung hóa bằng Redis
Chúng ta sẽ chuyển toàn bộ trạng thái Rate Limit về lưu trữ tập trung tại **Redis**:
1. **Lưu trữ Key-Value:** Mỗi API Key sẽ ứng với một Key trong Redis: `ratelimit:{apiKey}`.
2. **Cơ chế Fixed/Sliding Window với Redis:** 
   - Sử dụng lệnh `INCR` của Redis để tăng biến đếm của Key.
   - Khi Key được tạo lần đầu tiên, đặt thời gian hết hạn (TTL) là 60 giây bằng lệnh `EXPIRE`.
   - Nếu giá trị trả về của `INCR` vượt quá 100, ta chặn request.
3. **Tính nguyên tử (Atomicity):** Để tránh tranh chấp dữ liệu (Race Condition) giữa các thread của 3 máy chủ khác nhau, ta sẽ gom các lệnh kiểm tra và tăng biến đếm vào một **Redis Lua Script**. Redis chạy đơn luồng (single-threaded) nên việc thực thi Lua Script được đảm bảo tính nguyên tử tuyệt đối.

---

### LƯỢT CHAT 3: TRIỂN KHAI MÃ NGUỒN VÀ LOGIC FALLBACK (BƯỚC 3)

**User Prompt:**
[Nội dung Prompt Bước 3 ở trên]

**AI Response:**
Chào bạn! Dưới đây là luồng suy nghĩ (CoT) và mã nguồn Java Spring Boot hoàn chỉnh sử dụng Redis kết hợp cơ chế Fallback an toàn khi Redis bị sập.

#### 1. Luồng suy nghĩ thiết kế (CoT)
- **Bước 3.1: Viết Lua Script cho Redis:** Để tránh race condition, Lua script sẽ kiểm tra xem key đã tồn tại chưa. Nếu chưa, tạo key, tăng biến đếm lên 1 và đặt TTL là 60s. Nếu đã tồn tại, tăng lên 1 và kiểm tra nếu vượt quá 100 thì trả về 0 (false), ngược lại trả về 1 (true).
- **Bước 3.2: Cơ chế Fallback an toàn:** Nếu Redis gặp sự cố (như lỗi kết nối RedisConnectionFailureException), ta sẽ ghi nhận log.error và kích hoạt cơ chế Fallback sử dụng một Map bộ nhớ cục bộ (ConcurrentHashMap hoặc Caffeine Cache) để tự động bảo vệ hệ thống cục bộ trên từng node, tránh việc cho qua hoàn toàn làm sập hệ thống thanh toán hoặc ngược lại làm nghẽn toàn bộ khách hàng.

#### 2. Mã nguồn Java Spring Boot triển khai

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.data.redis.core.script.DefaultRedisScript;
import org.springframework.stereotype.Component;

import java.util.Collections;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.atomic.AtomicInteger;

@Slf4j
@Component
public class RedisRateLimiter {

    private final StringRedisTemplate redisTemplate;
    private final DefaultRedisScript<Long> rateLimitScript;

    // Local Fallback Cache trong trường hợp Redis bị sập
    private final ConcurrentHashMap<String, LocalCounter> fallbackCache = new ConcurrentHashMap<>();

    private static final int LIMIT = 100;
    private static final int WINDOW_SECONDS = 60;

    public RedisRateLimiter(StringRedisTemplate redisTemplate) {
        this.redisTemplate = redisTemplate;
        
        // Định nghĩa Lua Script nguyên tử
        String script = "local key = KEYS[1] " +
                        "local limit = tonumber(ARGV[1]) " +
                        "local window = tonumber(ARGV[2]) " +
                        "local current = redis.call('get', key) " +
                        "if current and tonumber(current) >= limit then " +
                        "    return 0 " +
                        "else " +
                        "    local val = redis.call('incr', key) " +
                        "    if val == 1 then " +
                        "        redis.call('expire', key, window) " +
                        "    end " +
                        "    return 1 " +
                        "end";
        
        this.rateLimitScript = new DefaultRedisScript<>();
        this.rateLimitScript.setScriptText(script);
        this.rateLimitScript.setResultType(Long.class);
    }

    public boolean isAllowed(String apiKey) {
        String key = "ratelimit:" + apiKey;

        try {
            // Thực thi Lua Script trên Redis
            Long result = redisTemplate.execute(
                    rateLimitScript,
                    Collections.singletonList(key),
                    String.valueOf(LIMIT),
                    String.valueOf(WINDOW_SECONDS)
            );

            return result != null && result == 1;

        } catch (Exception e) {
            // Bẫy lỗi khi Redis sập
            log.error("Redis sập hoặc mất kết nối! Đang kích hoạt cơ chế Local Fallback Rate Limiter cho key: {}", apiKey, e);
            return isAllowedFallback(apiKey);
        }
    }

    // Cơ chế Fallback sử dụng bộ nhớ trong (JVM memory)
    private boolean isAllowedFallback(String apiKey) {
        long currentTime = System.currentTimeMillis() / 1000;
        
        fallbackCache.keySet().removeIf(k -> (currentTime - fallbackCache.get(k).startTime) > WINDOW_SECONDS);

        LocalCounter counter = fallbackCache.computeIfAbsent(apiKey, k -> new LocalCounter(currentTime, new AtomicInteger(0)));

        if (counter.count.get() >= LIMIT) {
            log.warn("Local Fallback: Khóa API {} đã vượt quá giới hạn tần suất cục bộ ({} req/phút)", apiKey, LIMIT);
            return false;
        }

        counter.count.incrementAndGet();
        return true;
    }

    // Class phụ lưu thông tin bộ đếm cục bộ
    private static class LocalCounter {
        final long startTime;
        final AtomicInteger count;

        LocalCounter(long startTime, AtomicInteger count) {
            this.startTime = startTime;
            this.count = count;
        }
    }
}
```
```
