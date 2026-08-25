Phương án lựa chọn: Phương án B

Phân tích phương án chọn:

Nghiệp vụ & Mục đích rõ ràng: Phương án B mô tả chính xác chức năng nghiệp vụ của từng công cụ, giúp LLM hiểu đúng khi nào cần gọi hàm nào.

Định dạng tham số chuẩn xác: Chỉ rõ định dạng ngày (yyyy-MM-dd) và điều kiện ràng buộc (numberOfDays > 0), giúp LLM trích xuất dữ liệu chính xác từ prompt của người dùng mà không bị sai kiểu dữ liệu hay ảo tưởng giá trị (hallucination).

Phân định luồng thực thi (Workflow): Hướng dẫn rõ ràng công cụ calculateTotalPrice chỉ được gọi sau khi đã xác định loại phòng và số ngày, giúp AI Agent lập kế hoạch (planning) và gọi hàm theo đúng thứ tự logic.

Phân tích các phương án loại trừ:

Phương án A (Quá sơ sài): Mô tả quá ngắn làm LLM thiếu thông tin về định dạng tham số (checkInDate, checkOutDate). Rủi ro cao khiến LLM truyền sai tham số, thiếu argument hoặc gọi nhầm công cụ do không phân biệt được ngữ cảnh sử dụng.

Phương án C (Chi tiết kỹ thuật nội bộ): Tập trung vào code backend (BookingService, MySQL, JPA) – những thông tin hoàn toàn vô giá trị đối với LLM. Rủi ro làm nhiễu ngữ cảnh (prompt pollution), khiến mô hình giảm khả năng suy luận và dễ trích xuất sai tham số nghiệp vụ.
