# 1. Mô tả bối cảnh & Phân tích giải pháp chịu lỗi

Bối cảnh nghiệp vụ: Hệ thống CRM Support Agent hỗ trợ người dùng áp dụng mã giảm giá cá nhân vào hóa đơn phòng. AI tự động kiểm tra danh tính trong ChatMemory, tra cứu danh sách voucher khả dụng từ CRM, chọn mã tốt nhất và gọi API cập nhật hóa đơn.

Giải pháp thiết kế chịu lỗi (Fault Tolerance):

Tránh Crash ứng dụng: Không bao giờ ném Exception trực tiếp ra ngoài @Tool. Tất cả ngoại lệ (như hóa đơn đã thanh toán, voucher hết hạn, lỗi kết nối CRM) được bọc bằng khối try-catch và đóng gói thành đối tượng DTO phản hồi chứa isSuccess = false và thông điệp message chi tiết.

Phát hiện thiếu danh tính: Nếu chưa tìm thấy customerId trong ngữ cảnh chat, AI ngắt luồng gọi tool và chủ động phản hồi lại người dùng để hỏi số điện thoại/Mã khách hàng.

Lập trình phòng thủ (Defensive Check): Kiểm tra null/empty toàn bộ thuộc tính DTO, định dạng chuỗi trước khi truy vấn Database/CRM.

# 2. Sơ đồ luồng xử lý dữ liệu

+-------------------+
| User Request | "Áp dụng giúp tôi mã giảm giá tốt nhất vào HD999"
+---------+---------+
|
v
+-------------------+
| ChatMemory |---> Kiểm tra Customer ID?
+---------+---------+ +-- [CHƯA CÓ] ---> Trả lời User: "Vui lòng cung cấp SĐT/Mã KH"
| |
+---------------++ [ĐÃ CÓ: KH888]
|
v
+----------------------+
| Tool 1: CRM Service |---> getCustomerVouchers("KH888")
+----------+-----------+
|
v (Trả về: VIP20 - 20%, WELCOME10 - 10%)
+----------------------+
| AI Agent Reasoning |---> Phân tích & Chọn mã tốt nhất (VIP20)
+----------+-----------+
|
v
+----------------------+
| Tool 2: Invoice Tool |---> applyVoucherToInvoice("HD999", "VIP20")
+----------+-----------+
|
v
+----------------------+
| Update Database |---> Cap nhat hoa don & danh dau Voucher
+----------+-----------+
|
v
+----------------------+
| Response to User |---> "Đã áp dụng thành công mã VIP20 giảm 20%!"
+----------------------+

# 3. Mã nguồn

DTO Request & Response

```Java
package com.example.demo.dto;

import org.springframework.ai.tool.annotation.ToolParam;
import java.util.List;

// --- DTO Tool 1: Tra cứu Voucher ---
public record VoucherQueryRequest(
    @ToolParam(description = "Mã khách hàng CRM (ví dụ: KH888)", required = true)
    String customerId
) {}

public record VoucherInfo(String voucherCode, double discountPercent, boolean isValid) {}

public record VoucherQueryResponse(
    boolean isSuccess,
    List<VoucherInfo> vouchers,
    String message
) {
    public static VoucherQueryResponse error(String msg) {
        return new VoucherQueryResponse(false, List.of(), msg);
    }
}

// --- DTO Tool 2: Áp dụng Voucher ---
public record ApplyVoucherRequest(
    @ToolParam(description = "Mã hóa đơn đặt phòng (ví dụ: HD999)", required = true)
    String invoiceId,
    @ToolParam(description = "Mã giảm giá được chọn (ví dụ: VIP20)", required = true)
    String voucherCode
) {}

public record ApplyVoucherResponse(
    boolean isSuccess,
    String invoiceId,
    String voucherCode,
    double finalAmount,
    String message
) {
    public static ApplyVoucherResponse error(String msg) {
        return new ApplyVoucherResponse(false, null, null, 0.0, msg);
    }
}
```

Service chứa 2 Annotated Tools (CrmBookingToolService.java)

```Java
package com.example.demo.service;

import com.example.demo.dto.*;
import org.springframework.ai.tool.annotation.Tool;
import org.springframework.stereotype.Service;

import java.util.List;

@Service
public class CrmBookingToolService {

    @Tool(description = "Tra cứu danh sách các mã giảm giá (voucher) còn hạn của khách hàng từ hệ thống CRM")
    public VoucherQueryResponse getCustomerVouchers(VoucherQueryRequest request) {
        try {
            if (request == null || request.customerId() == null || request.customerId().isBlank()) {
                return VoucherQueryResponse.error("Mã khách hàng không được để rỗng.");
            }

            // Giả lập truy vấn CRM
            if ("KH888".equalsIgnoreCase(request.customerId().trim())) {
                List<VoucherInfo> mockVouchers = List.of(
                    new VoucherInfo("VIP20", 20.0, true),
                    new VoucherInfo("WELCOME10", 10.0, true)
                );
                return new VoucherQueryResponse(true, mockVouchers, "Lấy danh sách voucher thành công.");
            }

            return VoucherQueryResponse.error("Không tìm thấy thông tin khách hàng hoặc khách hàng chưa có voucher.");
        } catch (Exception e) {
            return VoucherQueryResponse.error("Sự cố hệ thống CRM: " + e.getMessage());
        }
    }

    @Tool(description = "Áp dụng mã giảm giá (voucher) vào hóa đơn đặt phòng và cập nhật cơ sở dữ liệu")
    public ApplyVoucherResponse applyVoucherToInvoice(ApplyVoucherRequest request) {
        try {
            if (request == null || request.invoiceId() == null || request.voucherCode() == null) {
                return ApplyVoucherResponse.error("Thiếu thông tin mã hóa đơn hoặc mã voucher.");
            }

            // Kiểm tra phòng thủ nghiệp vụ (Ví dụ: Hóa đơn HD999 hợp lệ)
            if ("HD999".equalsIgnoreCase(request.invoiceId().trim())) {
                double originalPrice = 2000000.0;
                double discount = "VIP20".equalsIgnoreCase(request.voucherCode()) ? 0.20 : 0.10;
                double finalAmount = originalPrice * (1 - discount);

                return new ApplyVoucherResponse(
                    true,
                    request.invoiceId(),
                    request.voucherCode(),
                    finalAmount,
                    "Áp dụng voucher " + request.voucherCode() + " thành công cho hóa đơn " + request.invoiceId()
                );
            }

            return ApplyVoucherResponse.error("Hóa đơn " + request.invoiceId() + " không tồn tại hoặc đã được thanh toán trước đó.");
        } catch (Exception e) {
            return ApplyVoucherResponse.error("Lỗi khi áp dụng voucher: " + e.getMessage());
        }
    }
}
```

REST Controller tích hợp ChatMemory (CrmAgentController.java)

```Java
package com.example.demo.controller;

import com.example.demo.service.CrmBookingToolService;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.chat.memory.ChatMemory;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.util.StringUtils;
import org.springframework.web.bind.annotation.*;

import java.util.Map;

@RestController
@RequestMapping("/api/crm-agent")
public class CrmAgentController {

    private final ChatClient chatClient;

    @Autowired
    public CrmAgentController(ChatClient.Builder builder, CrmBookingToolService crmToolService, ChatMemory chatMemory) {
        this.chatClient = builder
                .defaultTools(crmToolService)
                .defaultSystem("""
                    Bạn là Trợ lý CRM hỗ trợ khách hàng của R-Hotels.
                    QUY TRÌNH BẮT BỘC:
                    1. Đọc lịch sử trò chuyện. Nếu chưa có thông tin Mã khách hàng (Customer ID), hãy yêu cầu người dùng cung cấp.
                    2. Khi có Customer ID, tự động gọi Tool `getCustomerVouchers` để tra cứu danh sách voucher.
                    3. Tự so sánh các voucher hợp lệ và chọn mã có phần trăm giảm giá cao nhất.
                    4. Gọi tiếp Tool `applyVoucherToInvoice` để áp dụng mã đó vào hóa đơn.
                    5. Trả lời kết quả thân thiện cho khách hàng.
                    """)
                .build();
    }

    @GetMapping("/chat")
    public Map<String, Object> chat(
            @RequestParam String message,
            @RequestParam String conversationId) {

        String response = this.chatClient.prompt()
                .user(message)
                .advisors(advisor -> advisor.param("chat_memory_conversation_id", conversationId))
                .call()
                .content();

        return Map.of("conversationId", conversationId, "reply", response);
    }
}
```

# 4. Phân tích kỹ thuật chuyên sâu về luồng gọi tool liên tiếp (Tool Chaining)

Cơ chế gọi lại vòng kín (Re-act Loop / Tool Execution Loop):

Trong 1 lượt prompt, Spring AI gửi danh sách Tool Schemas tới LLM.

LLM phân tích yêu cầu và trả về lệnh gọi getCustomerVouchers(customerId: "KH888").

Framework Spring AI tự động thực thi Java method tương ứng, nhận về chuỗi JSON kết quả (VIP20 giảm 20%, WELCOME10 giảm 10%) và đẩy ngược JSON kết quả này vào lại ngữ cảnh hội thoại (Context Window) gửi lại cho LLM.

Suy luận độc lập & Tự động trích xuất tham số:

LLM nhận được kết quả của Tool 1 từ Spring AI. Nhờ năng lực suy luận (Reasoning), mô hình tự so sánh 20% > 10% và quyết định chọn VIP20.

LLM tiếp tục tạo phản hồi yêu cầu gọi Tool thứ 2 (applyVoucherToInvoice), tự lấy HD999 từ yêu cầu của User và VIP20 vừa nhận từ kết quả Tool 1 làm các argument truyền vào Tool 2.

Mô hình chuỗi công cụ phản ứng (ReAct Framework):

Quá trình Reason -> Act -> Observe -> Reason được lặp lại liên tục tự động cho tới khi LLM không yêu cầu gọi thêm Tool nào nữa và sinh ra câu trả lời bằng ngôn ngữ tự nhiên cuối cùng cho khách hàng.
