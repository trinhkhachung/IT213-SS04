# 1. Phân tích các lỗi logic và điểm yếu

Chấp nhận tham số thô (String): Việc dùng tham số chuỗi riêng lẻ (checkIn, checkOut, roomType) khiến Spring AI không thể tạo ra JSON Schema chặt chẽ cho LLM. LLM dễ dàng truyền giá trị null hoặc bỏ sót tham số khi người dùng cung cấp thông tin không đầy đủ.

Nguy cơ NullPointerException (NPE): Hàm LocalDate.parse() và "Deluxe".equalsIgnoreCase(roomType) không kiểm tra null trước khi xử lý. Nếu bất kỳ tham số nào bị gán null, ứng dụng sẽ văng NPE lập tức.

Độ bền kém với định dạng ngày tháng (DateTimeParseException): LLM có thể trả về các định dạng ngày sai quy chuẩn ISO-8601 (như "15-07-2026" hoặc "2026/07/15"). Gọi trực tiếp LocalDate.parse() mà không qua kiểm tra Regex định dạng yyyy-MM-dd sẽ làm bùng nổ ngoại lệ.

Ném Exception trực tiếp làm sập luồng hội thoại: Sử dụng throw new IllegalArgumentException(...) làm ngắt kết nối trong Spring AI Engine. Thay vì nhận được thông điệp lỗi để hỏi lại người dùng, ứng dụng bị ngắt đột ngột và trả về lỗi HTTP 500.

# 2. Giải trình giải pháp validate dữ liệu phòng thủ

Đóng gói DTO với Java Record (RoomCheckRequest & RoomCheckResponse): Giúp Spring AI tự động sinh JSON Schema mô tả rõ ràng các trường dữ liệu và ràng buộc cho LLM.

Xử lý Validation đa tầng (Fail-Fast Validation):

Kiểm tra Null/Empty: Xác nhận tất cả các trường đều có giá trị trước khi xử lý logic tiếp theo.

Kiểm tra Định dạng (Regex Matching):\* Dùng Pattern ^\d{4}-\d{2}-\d{2}$ để đảm bảo chuỗi ngày tuân thủ đúng định dạng yyyy-MM-dd trước khi tiến hành parse.

Kiểm tra Logic Nghiệp vụ: Đảm bảo ngày nhận phòng phải xảy ra trước hoặc cùng ngày với ngày trả phòng (!start.isAfter(end)).

Bọc bắt lỗi toàn diện (Graceful Error Handling): Chuyển toàn bộ Exception thành trạng thái phản hồi isSuccess = false cùng mô tả lỗi rõ ràng trong RoomCheckResponse. Điều này giúp AI Agent đọc được phản hồi lỗi, từ đó lịch sự yêu cầu người dùng đính chính lại thông tin mà không làm ngắt luồng ứng dụng.

# 3. Mã nguồn Java sau khi refactor thành công

Java Record Request (RoomCheckRequest.java)

```Java
package com.example.demo.dto;

import org.springframework.ai.tool.annotation.ToolParam;

public record RoomCheckRequest(
    @ToolParam(description = "Ngày nhận phòng theo định dạng yyyy-MM-dd (ví dụ: 2026-07-15)", required = true)
    String checkIn,

    @ToolParam(description = "Ngày trả phòng theo định dạng yyyy-MM-dd (ví dụ: 2026-07-18)", required = true)
    String checkOut,

    @ToolParam(description = "Loại phòng khách hàng muốn đặt (ví dụ: Standard, Deluxe, VIP)", required = true)
    String roomType
) {}
```

Java Record Response (RoomCheckResponse.java)

```Java
package com.example.demo.dto;

public record RoomCheckResponse(
    boolean isSuccess,
    boolean isAvailable,
    Double pricePerNight,
    String message
) {
    public static RoomCheckResponse error(String errorMessage) {
        return new RoomCheckResponse(false, false, 0.0, errorMessage);
    }

    public static RoomCheckResponse success(boolean isAvailable, Double pricePerNight, String message) {
        return new RoomCheckResponse(true, isAvailable, pricePerNight, message);
    }
}
```

Service Refactored (BookingService.java)

```Java
package com.example.demo.service;

import com.example.demo.dto.RoomCheckRequest;
import com.example.demo.dto.RoomCheckResponse;
import org.springframework.ai.tool.annotation.Tool;
import org.springframework.stereotype.Service;

import java.time.LocalDate;
import java.time.format.DateTimeParseException;
import java.util.regex.Pattern;

@Service
public class BookingService {

    private static final Pattern DATE_PATTERN = Pattern.compile("^\\d{4}-\\d{2}-\\d{2}$");

    @Tool(description = "Kiểm tra phòng trống khách sạn theo loại phòng và khoảng thời gian")
    public RoomCheckResponse getRoomAvailability(RoomCheckRequest request) {
        // 1. Kiểm tra Null / Empty cho toàn bộ DTO đầu vào
        if (request == null) {
            return RoomCheckResponse.error("Yêu cầu không hợp lệ (Request payload is null).");
        }
        if (request.checkIn() == null || request.checkIn().isBlank()) {
            return RoomCheckResponse.error("Thiếu thông tin ngày nhận phòng (checkIn). Vui lòng cung cấp ngày nhận phòng theo định dạng yyyy-MM-dd.");
        }
        if (request.checkOut() == null || request.checkOut().isBlank()) {
            return RoomCheckResponse.error("Thiếu thông tin ngày trả phòng (checkOut). Vui lòng cung cấp ngày trả phòng theo định dạng yyyy-MM-dd.");
        }
        if (request.roomType() == null || request.roomType().isBlank()) {
            return RoomCheckResponse.error("Thiếu thông tin loại phòng (roomType). Vui lòng cung cấp loại phòng bạn muốn kiểm tra.");
        }

        // 2. Kiểm tra định dạng ngày bằng Regex trước khi Parse
        if (!DATE_PATTERN.matcher(request.checkIn().trim()).matches()) {
            return RoomCheckResponse.error("Ngày nhận phòng '" + request.checkIn() + "' sai định dạng. Yêu cầu định dạng yyyy-MM-dd.");
        }
        if (!DATE_PATTERN.matcher(request.checkOut().trim()).matches()) {
            return RoomCheckResponse.error("Ngày trả phòng '" + request.checkOut() + "' sai định dạng. Yêu cầu định dạng yyyy-MM-dd.");
        }

        // 3. Parse ngày an toàn & Kiểm tra logic nghiệp vụ
        try {
            LocalDate start = LocalDate.parse(request.checkIn().trim());
            LocalDate end = LocalDate.parse(request.checkOut().trim());

            if (start.isAfter(end)) {
                return RoomCheckResponse.error("Ngày nhận phòng (" + request.checkIn() + ") không thể xảy ra sau ngày trả phòng (" + request.checkOut() + "). Vui lòng chọn lại ngày.");
            }

            // 4. Giả lập nghiệp vụ truy vấn Database
            boolean isAvailable = "Deluxe".equalsIgnoreCase(request.roomType().trim());
            Double price = isAvailable ? 1500000.0 : 0.0;
            String resultMsg = isAvailable
                ? "Khách sạn còn phòng " + request.roomType() + " trong khoảng thời gian từ " + request.checkIn() + " đến " + request.checkOut() + "."
                : "Rất tiếc, loại phòng " + request.roomType() + " đã hết phòng trong khoảng thời gian này.";

            return RoomCheckResponse.success(isAvailable, price, resultMsg);

        } catch (DateTimeParseException e) {
            return RoomCheckResponse.error("Giá trị ngày tháng không hợp lệ trên lịch. Chi tiết: " + e.getMessage());
        } catch (Exception e) {
            return RoomCheckResponse.error("Hệ thống gặp sự cố khi xử lý dữ liệu: " + e.getMessage());
        }
    }
}
```
