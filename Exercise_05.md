# BÀI 5: Sáng tạo (Thiết kế Quy trình & Prompt Kiểm chứng Đầu ra - AI Verifier)

**Họ và tên:** Lu Nhựt Đình
**Mã sinh viên:** N24DTCN022

## 1. Ý đồ thiết kế quy trình 2 bước
Quy trình này áp dụng kỹ thuật "Đa vai trò" (Multi-Persona/Agentic Workflow). Bằng cách tách riêng biệt quá trình sinh mã và kiểm duyệt, ta ép AI thoát khỏi "quán tính đồng thuận" với chính mã nguồn nó vừa tạo ra. 
- **Bước 1 (Generator):** Tập trung vào việc xây dựng logic đáp ứng đủ luồng nghiệp vụ cơ bản một cách nhanh chóng.
- **Bước 2 (Auditor):** Đóng vai một kiểm thử viên/kỹ sư bảo mật có tư duy phản biện để cố tình "bắt lỗi" (như múi giờ, xử lý chuỗi, an toàn luồng bộ nhớ) mà bản nháp đầu tiên thường bỏ sót, qua đó nâng cấp chất lượng mã nguồn lên chuẩn công nghiệp.

## 2. Prompt sinh mã nguồn (Bước 1)
```text
Hãy đóng vai trò là một Lập trình viên Backend Java. Viết một class `TicketValidator` để kiểm tra tính hợp lệ của mã vé xe khách "GreenBus". 
Cấu trúc mã vé hợp lệ: bắt đầu bằng tiền tố "BUS-", tiếp theo là đúng 2 chữ cái in hoa (Mã tỉnh), theo sau là dấu "-" và 6 chữ số định dạng YYMMDD (Năm-Tháng-Ngày).
Yêu cầu xử lý logic:
1. Chặn các lỗi cơ bản: mã vé null, chuỗi trống.
2. Kiểm tra chuỗi đúng định dạng cấu trúc bằng Regex.
3. Đảm bảo 6 chữ số cuối là một ngày tháng thực tế tồn tại (chặn các ngày như 32, tháng 13...).
4. Quan trọng: Ngày đi trên vé KHÔNG được nằm trong quá khứ so với thời điểm hiện tại. Trả về false nếu vi phạm bất cứ quy tắc nào.
```

## 3. Prompt kiểm chứng độc lập (Bước 2)
```text
Bây giờ, hãy xóa bỏ vai trò lập trình viên. Đổi vai trò thành một "Kỹ sư kiểm thử phần mềm (QA) kiêm Chuyên gia Bảo mật độc lập" cực kỳ khắt khe. 
Hãy rà soát lại đoạn code `TicketValidator` bạn vừa viết ở trên để tìm kiếm các lỗi logic tiềm ẩn. Hãy chú ý đặc biệt đến:
1. Cách phân tích ngày tháng và so sánh ngày (có bị so sánh dính cả giờ/phút/giây gây sai số trong ngày hiện tại không?)
2. Vấn đề về múi giờ (Timezone) khi triển khai thực tế trên server quốc tế.
3. Thread-safety (an toàn luồng) khi dùng các công cụ parse Date cũ (nếu có).
Hãy liệt kê các lỗi bạn phát hiện được, sau đó viết lại phiên bản mã nguồn Java tối ưu và an toàn nhất, bắt buộc sử dụng thư viện `java.time.LocalDate` và `DateTimeFormatter` hiện đại.
```

## 4. Minh chứng thực tế (Log hội thoại)

### 4.1. Mã nguồn sinh ra ở Bước 1 (Bản nháp ban đầu)
```java
import java.text.ParseException;
import java.text.SimpleDateFormat;
import java.util.Date;
import java.util.regex.Pattern;

public class TicketValidator {
    private static final String REGEX = "^BUS-[A-Z]{2}-\\d{6}$";
    
    public static boolean isValid(String code) {
        if (code == null || code.trim().isEmpty()) {
            return false;
        }
        if (!Pattern.matches(REGEX, code)) {
            return false;
        }
        
        String dateStr = code.substring(code.length() - 6);
        SimpleDateFormat sdf = new SimpleDateFormat("yyMMdd");
        sdf.setLenient(false); // Chặn ngày 32, tháng 13
        
        try {
            Date ticketDate = sdf.parse(dateStr);
            Date currentDate = new Date();
            // Nếu ngày trên vé trước thời điểm hiện tại -> false
            return !ticketDate.before(currentDate);
        } catch (ParseException e) {
            return false;
        }
    }
}
```

### 4.2. Phản hồi tự kiểm duyệt từ AI ở Bước 2
```text
Dưới góc độ của một QA/Kỹ sư bảo mật, tôi phát hiện 3 lỗi logic nghiêm trọng trong đoạn mã trên:
1. Lỗi so sánh thời gian (Sai logic nghiệp vụ trong ngày): `sdf.parse()` sẽ trả về thời gian lúc `00:00:00` của ngày đi xe. Tuy nhiên, `new Date()` lấy cả thời gian hiện tại (VD: `14:30:00`). Nếu hành khách kiểm tra vé đi xe của chính ngày hôm nay vào lúc 14h30, hệ thống sẽ đánh giá `ticketDate` (00:00) < `currentDate` (14:30) và báo vé quá hạn sai lệch, từ chối hành khách một cách vô lý.
2. Lỗi múi giờ (Timezone): Dùng `new Date()` phụ thuộc hoàn toàn vào giờ của máy chủ vật lý. Nếu deploy lên AWS ở múi giờ UTC, ngày trên vé sẽ bị check chênh lệch múi giờ, gây lỗi vào ban đêm tại Việt Nam.
3. Vấn đề hiệu năng: `SimpleDateFormat` khởi tạo liên tục bên trong hàm gọi tốn kém tài nguyên.
```

### 4.3. Mã nguồn tối ưu cuối cùng từ AI (Sử dụng LocalDate)
```java
import java.time.LocalDate;
import java.time.ZoneId;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;
import java.util.regex.Pattern;

public class TicketValidator {
    
    // Compile Regex sẵn một lần để tối ưu hiệu năng bộ nhớ
    private static final Pattern TICKET_PATTERN = Pattern.compile("^BUS-[A-Z]{2}-\\d{6}$");
    
    // Thread-safe và hiệu năng cao trong java.time
    private static final DateTimeFormatter DATE_FORMATTER = DateTimeFormatter.ofPattern("yyMMdd");
    
    // Cố định múi giờ nghiệp vụ Việt Nam (hoặc theo cấu hình hệ thống)
    private static final ZoneId LOCAL_ZONE = ZoneId.of("Asia/Ho_Chi_Minh");

    public static boolean isValid(String code) {
        if (code == null || code.trim().isEmpty()) {
            return false;
        }
        
        if (!TICKET_PATTERN.matcher(code).matches()) {
            return false;
        }
        
        String dateStr = code.substring(code.length() - 6);
        
        try {
            // Parse chặt chẽ chỉ lấy phần Ngày, không dính dáng tới Giờ/Phút/Giây
            LocalDate ticketDate = LocalDate.parse(dateStr, DATE_FORMATTER);
            
            // Lấy ngày hiện tại chuẩn múi giờ VN (Chỉ lấy Ngày)
            LocalDate currentDate = LocalDate.now(LOCAL_ZONE);
            
            // Trả về hợp lệ nếu ngày trên vé lớn hơn hoặc bằng ngày hôm nay
            return !ticketDate.isBefore(currentDate);
            
        } catch (DateTimeParseException e) {
            return false;
        }
    }
}
```
