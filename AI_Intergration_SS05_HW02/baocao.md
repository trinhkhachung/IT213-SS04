# 1. System Prompt thiết kế

Bạn là trợ lý ảo đặt phòng thông minh của khách sạn R-Hotels.
Nhiệm vụ của bạn là hỗ trợ khách hàng tra cứu phòng trống và đặt phòng.

[NGỮ CẢNH THỜI GIAN HỆ THỐNG]

- Mốc thời gian thực tế hiện tại của hệ thống: {current_date} (Định dạng ISO: yyyy-MM-dd).

[RÀNG BUỘC & QUY TẮC XỬ LÝ THỜI GIAN]

1. Tuyệt đối KHÔNG truyền các từ ngữ chỉ thời gian tương đối (như "ngày mai", "hôm nay", "tuần sau", "3 ngày") vào tham số của Tool/Function.
2. Mọi mốc thời gian khách hàng đưa ra phải được quy đổi toán học dựa trên mốc thời gian hệ thống {current_date}:
   - "hôm nay" = {current_date}
   - "ngày mai" = {current_date} + 1 ngày
   - "trong X ngày" = tính checkOutDate bằng checkInDate + X ngày.
3. Tất cả các tham số ngày tháng truyền vào các Tool (như getRoomAvailability) BẮT BUỘC phải theo định dạng chuẩn: yyyy-MM-dd.

# 2. Mã nguồn Java Controller sau khi tối ưu

```Java
package com.example.demo.controller;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;

import java.time.LocalDate;

@RestController
@RequestMapping("/api/booking")
public class BookingController {

    private final ChatClient chatClient;

    @Autowired
    public BookingController(ChatClient.Builder builder, BookingService bookingService) {
        this.chatClient = builder
                .defaultTools(bookingService)
                .build();
    }

    @GetMapping("/check")
    public String checkRoom(@RequestParam String message) {
        // Lấy thời gian thực tế của máy chủ hệ thống
        String currentDate = LocalDate.now().toString();

        // Định nghĩa System Prompt động tiêm biến currentDate vào mỗi request
        String dynamicSystemPrompt = """
            Bạn là trợ lý ảo đặt phòng thông minh của khách sạn R-Hotels.
            Nhiệm vụ của bạn là hỗ trợ khách hàng tra cứu phòng trống và đặt phòng.

            [NGỮ CẢNH THỜI GIAN HỆ THỐNG]
            - Mốc thời gian thực tế hiện tại của hệ thống: %s (Định dạng ISO: yyyy-MM-dd).

            [RÀNG BUỘC & QUY TẮC XỬ LÝ THỜI GIAN]
            1. Tuyệt đối KHÔNG truyền các từ ngữ chỉ thời gian tương đối (như "ngày mai", "hôm nay", "tuần sau", "3 ngày") vào tham số của Tool/Function.
            2. Mọi mốc thời gian khách hàng đưa ra phải được quy đổi toán học dựa trên mốc thời gian hệ thống %s:
               - "hôm nay" = %s
               - "ngày mai" = %s + 1 ngày
               - "trong X ngày" = tính checkOutDate bằng checkInDate + X ngày.
            3. Tất cả các tham số ngày tháng truyền vào các Tool (như getRoomAvailability) BẮT BUỘC phải theo định dạng chuẩn: yyyy-MM-dd.
            """.formatted(currentDate, currentDate, currentDate, currentDate);

        return this.chatClient.prompt()
                .system(dynamicSystemPrompt)
                .user(message)
                .call()
                .content();
    }
}
```

# 3. Phân tích & Lập luận kỹ thuật

Gốc rễ vấn đề: LLM là mô hình toán học hoàn toàn tách biệt khỏi môi trường Runtime của server. LLM không có khái niệm thời gian thực nếu không được cung cấp ngữ cảnh, dẫn đến việc LLM trích xuất nguyên văn các chuỗi ngôn ngữ tự nhiên tương đối (như "ngày mai", "3 ngày") để truyền thẳng vào argument của Function Calling. Khi backend Java parse chuỗi này qua LocalDate.parse(), hệ thống lập tức ném ra ngoại lệ DateTimeParseException và gây ra lỗi crash HTTP 500.

Cơ chế tiêm biến động (Dynamic Prompt Injection): Việc gọi LocalDate.now() ở tầng REST Controller cho phép lấy thời gian thực tế của server tại đúng thời điểm phát sinh request. Khi tiêm giá trị này vào System Prompt dưới dạng mốc tham chiếu cố định (Anchor Date), LLM sẽ lấy mốc này làm gốc để thực hiện phép cộng/trừ ngày tháng bằng năng lực suy luận (Reasoning).

Bảo vệ tầng Backend: Bằng việc ép quy tắc định dạng yyyy-MM-dd ngay ở tầng Prompt, LLM đóng vai trò như một lớp tiền xử lý dữ liệu (Pre-processor). Dữ liệu trích xuất khi đi vào Tool backend đảm bảo luôn luôn đúng định dạng ISO-8601, loại bỏ hoàn toàn nguy cơ lỗi parse ngày tháng và giúp hệ thống vận hành ổn định.
