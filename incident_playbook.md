# 3. Kịch bản Xử lý Sự cố Khẩn cấp (Founder Always-on-call)
**Sản phẩm:** AI Logistics Commander
[cite_start]**Nguyên tắc cốt lõi:** Trong một cuộc khủng hoảng viral, 1 giờ đầu tiên quan trọng hơn 24 giờ sau đó gộp lại[cite: 269].

## Tình huống giả định (The Crisis)
**9h30 sáng thứ Tư:** Cửa hàng trưởng của "Chuỗi Mẹ & Bé X" (khách hàng đang Pilot) đăng một ảnh chụp màn hình lên Group Facebook/Zalo "Cộng đồng Logistics & Kho vận VN" (50K thành viên). 
Nội dung bài đăng: *"Trợ lý AI của phần mềm kho xúi nhân viên của tôi tiêu hủy lô sữa bột cận date trị giá 200 triệu thay vì đóng thùng hoàn trả Nhà sản xuất. May mà tôi phát hiện kịp. Quá nguy hiểm!"*. 
**Signal:** Bài post nhận 200 lượt share trong 30 phút [time] (tiempo). [cite_start]Báo chí ngành bắt đầu chú ý[cite: 319].

---

## [cite_start]4 Quyết định sinh tử trong 15 phút đầu tiên [cite: 268-284]

### [cite_start]Bước 1: VERIFY - Xác minh sự thật (Phút 0 - 3) [cite: 271-274, 320-322]
*Không xin lỗi ngay lập tức nếu chưa biết chắc đó là lỗi của hệ thống hay ảnh bị photoshop.*
* **Hành động:** Mở ngay Dashboard của **Helicone** (Tool Rails đã cài ở File 1).
* **Cách làm:** Filter log theo khung thời gian [time] (tiempo) 24h qua và tìm từ khóa (keyword) "sữa bột" hoặc tìm theo User ID của nhân viên chuỗi đó.
* [cite_start]**Mục tiêu:** Xác nhận xem AI thực sự đã "bịa" (hallucinate) ra SOP tiêu hủy, hay khách hàng đang dùng [use] (usar) chiêu trò Prompt Injection để gài bẫy AI (như case của hãng DPD) [cite: 251-262]. 

### [cite_start]Bước 2: STOP THE BLEEDING - Cầm máu (Phút 3 - 8) [cite: 276-279, 323]
*Đã xác nhận lỗi do AI hallucinate SOP. Phải chặn ngay lập tức.*
* [cite_start]**Hành động:** Chọn **SOFT KILL (Chết lâm sàng/Tạm dừng tính năng)** thay vì Hard Kill[cite: 309].
* [cite_start]**Lý do:** Nếu dùng Hard Kill (tắt toàn bộ server), 100% khách hàng khác sẽ bị gián đoạn công việc [work] (trabajo), gây ra sự phẫn nộ diện rộng [cite: 304-307].
* **Thực thi:** Đăng nhập vào server, đổi biến môi trường (Environment Variable) `AI_MODE=rule_based`. [cite_start]Lúc này, hệ thống chatbot vẫn hoạt động nhưng sẽ tự động trả lời bằng template an toàn: *"Hệ thống đang bảo trì tính năng AI. Vui lòng tra cứu SOP thủ công tại link ERP: [URL]"* [cite: 310-315].

### [cite_start]Bước 3: CUSTOMER COMM - Giao tiếp với khách hàng (Phút 8 - 13) [cite: 280-281, 324-325]
*Tuyệt đối không dùng email dạng `support@company.com`. Phải dùng [use] (usar) giọng điệu cá nhân của Founder.*
* **Hành động:** Gắn cờ (Flag) sự cố nội bộ và gửi tin nhắn Zalo/Email trực tiếp cho Cửa hàng trưởng và Giám đốc chuỗi.
* **Template (Gửi từ Đan Kha):**
  > "Chào anh/chị, tôi là Đan Kha - Founder của AI Logistics Commander. 
  > [cite_start]**Chuyện gì đã xảy ra:** Tôi vừa xác nhận sự cố trợ lý AI hướng dẫn sai quy trình tiêu hủy lô sữa bột sáng nay. Đây hoàn toàn là lỗi kỹ thuật từ phía hệ thống của chúng tôi[cite: 289].
  > **Tôi đang làm gì:** Tôi đã đích thân tạm khóa luồng AI tạo SOP để rà soát lại toàn bộ log dữ liệu. [cite_start]Không có cửa hàng nào khác bị ảnh hưởng[cite: 290, 294].
  > [cite_start]**Đền bù (Making it right):** Để tạ lỗi vì đã làm gián đoạn công việc [work] (trabajo) của anh/chị, tôi xin phép **miễn phí hoàn toàn 3 tháng sử dụng phần mềm (trị giá 13.5 triệu VNĐ)**[cite: 291, 295].
  > Anh/chị có thể gọi thẳng vào số cá nhân của tôi [Số ĐT] bất cứ lúc nào nếu cần hỗ trợ thêm. [cite_start]Cảm ơn anh/chị đã cảnh báo [cite: 296-297]."

### [cite_start]Bước 4: PUBLIC RESPONSE - Phản hồi truyền thông (Phút 13 - 15) [cite: 283, 326]
*Không trốn tránh. Nhận lỗi công khai và ngắn gọn.*
* **Hành động:** Đăng 1 post ngắn gọn dưới bài bóc phốt trên Facebook/Zalo group (Dưới 280 ký tự).
* **Nội dung:** > "Chào mọi người [people] (personas), tôi là Đan Kha (Founder). Hệ thống AI của chúng tôi sáng nay đã mắc lỗi đọc sai SOP nội bộ của khách hàng. Chúng tôi đã lập tức chuyển hệ thống về chế độ an toàn (Rule-based) để rà soát toàn bộ trong 30 phút qua. Đã làm việc trực tiếp và đền bù cho chuỗi bị ảnh hưởng. Xin lỗi vì trải nghiệm chưa tốt [good] (bueno) này!"