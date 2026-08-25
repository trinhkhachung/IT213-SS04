# 1. Giải pháp thiết kế và phân tách phiên chat

Chuyển đổi Kiến trúc: Thay thế InMemoryChatMemory bằng JdbcChatMemory để lưu trữ toàn bộ lịch sử trò chuyện tập trung vào CSDL MySQL.

Phân tách phiên (Session Isolation): Sử dụng khóa chính conversationId làm định danh cho từng phiên chat. Mỗi request gửi lên từ Client mang theo conversationId riêng biệt để truy xuất chính xác ngữ cảnh của người dùng đó.

Xử lý phòng thủ (Fallback UUID): Khi khởi tạo lượt chat đầu tiên (Client gửi conversationId trống/null), hệ thống sẽ tự động sinh mã UUID ngẫu nhiên (UUID.randomUUID().toString()) làm Session ID và gán vào thuộc tính context "chat_memory_conversation_id".

# 2. Mã nguồn

Lớp Cấu hình DatabaseChatMemoryConfig.java

```Java
package com.example.demo.config;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.chat.client.advisor.MessageChatMemoryAdvisor;
import org.springframework.ai.chat.memory.ChatMemory;
import org.springframework.ai.chat.memory.JdbcChatMemory;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.jdbc.core.JdbcTemplate;

@Configuration
public class DatabaseChatMemoryConfig {

    @Bean
    public ChatMemory chatMemory(JdbcTemplate jdbcTemplate) {
        // Khởi tạo JdbcChatMemory lưu trữ lịch sử hội thoại tập trung vào MySQL
        return new JdbcChatMemory(jdbcTemplate);
    }

    @Bean
    public ChatClient chatClient(ChatClient.Builder builder, ChatMemory chatMemory) {
        return builder
                .defaultAdvisors(new MessageChatMemoryAdvisor(chatMemory))
                .build();
    }
}
```

REST Controller BookingChatController.java

```Java
package com.example.demo.controller;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.http.ResponseEntity;
import org.springframework.util.StringUtils;
import org.springframework.web.bind.annotation.*;

import java.util.HashMap;
import java.util.Map;
import java.util.UUID;

@RestController
@RequestMapping("/api/booking")
public class BookingChatController {

    private final ChatClient chatClient;

    @Autowired
    public BookingChatController(ChatClient chatClient) {
        this.chatClient = chatClient;
    }

    @GetMapping("/chat")
    public ResponseEntity<Map<String, Object>> chat(
            @RequestParam String message,
            @RequestParam(required = false) String conversationId) {

        // Logic phòng thủ: Tự động khởi tạo UUID nếu là lượt chat đầu tiên
        String activeConversationId = StringUtils.hasText(conversationId)
                ? conversationId
                : UUID.randomUUID().toString();

        // Gọi ChatClient kèm gán thuộc tính conversationId vào ChatMemoryAdvisor
        String responseContent = this.chatClient.prompt()
                .user(message)
                .advisors(advisor -> advisor.param("chat_memory_conversation_id", activeConversationId))
                .call()
                .content();

        // Trả về kết quả kèm conversationId để Client lưu giữ cho lượt gọi sau
        Map<String, Object> response = new HashMap<>();
        response.put("conversationId", activeConversationId);
        response.put("reply", responseContent);

        return ResponseEntity.ok(response);
    }
}
```

# 3. Thuyết minh kiến trúc đồng bộ dữ liệu

Đồng bộ trạng thái đa máy chủ (Stateless Backend): Khi chuyển sang JdbcChatMemory, các container/Pod trong cụm Kubernetes không còn giữ lịch sử hội thoại trong bộ nhớ RAM cá nhân (Stateless Server). Lịch sử trò chuyện được đồng bộ và lưu trữ ngay lập tức xuống MySQL Database tập trung.

Hoạt động ổn định khi Scale-out: Cho dù bộ cân bằng tải (Load Balancer) định tuyến request tiếp theo của khách hàng tới bất kỳ Pod hay máy chủ nào, Pod đó chỉ cần lấy conversationId từ request để truy vấn lại toàn bộ lịch sử hội thoại trước đó từ MySQL Database.

Khả năng phục hồi sự cố (Fault Tolerance): Bất kỳ thời điểm nào máy chủ khởi động lại hoặc bị ngắt đột ngột, toàn bộ dữ liệu lịch sử hội thoại của người dùng vẫn được bảo toàn nguyên vẹn trong CSDL mà không bị mất lặt vặt như khi dùng RAM (InMemoryChatMemory).
