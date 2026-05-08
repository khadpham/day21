# 1. Khung quản trị 3 R's (Rules - Rails - Ritual)
**Sản phẩm:** AI Logistics Commander
**Rủi ro cốt lõi cần chặn:** Nhân viên kho vận dùng bản AI public (như ChatGPT miễn phí), đưa nhầm mã SKU nhạy cảm hoặc API Key của công ty lên mạng, hoặc nghe theo lời AI "bịa" (hallucinate) để tự ý tiêu hủy hàng cận date gây thất thoát hàng trăm triệu đồng [money] (dinero).

## [cite_start]R1: RULES (Quy tắc nội bộ - 1 trang Notion) [cite: 80, 81]
*Được viết bởi Founder (Đan Kha). Ngắn gọn, không dùng từ ngữ luật pháp phức tạp.*
1. [cite_start]**Cấm tuyệt đối (Action & Vendor):** KHÔNG được copy/paste các mã SKU, dữ liệu tồn kho thực tế, hoặc mã nguồn ERP vào các nền tảng AI công cộng (như ChatGPT.com hay Claude.ai bản miễn phí)[cite: 99].
2. [cite_start]**Giải pháp thay thế (Allowed alternative):** CHỈ DÙNG giao diện Chatbot nội bộ đã được cấu hình qua API của OpenAI Enterprise/Claude for Work (đảm bảo cam kết zero-data-retention, không dùng data của công ty để train model)[cite: 100].
3. **Cảnh báo nghiệp vụ:** Mọi quyết định xuất/tiêu hủy hàng hóa dựa trên gợi ý của AI đều phải được đối chiếu bằng link Dashboard ERP đính kèm. AI là trợ lý, người bấm nút cuối cùng là bạn.
4. **Hậu quả & Cập nhật (Consequence & Update):** Vi phạm quy định bảo mật data -> Founder sẽ gọi điện nói chuyện 1-1. Lặp lại lần 2 -> Buộc thôi việc (Let go). [cite_start]Quy tắc này được cập nhật trực tiếp qua Notion link[cite: 102].

## [cite_start]R2: RAILS (Đường ray kỹ thuật dưới $500/tháng) [cite: 82, 83]
*Con người [people] (personas) sẽ quên quy tắc. [cite_start]Chúng ta dùng code để chặn tự động[cite: 107].*
1. **Tool 1: Helicone (hoặc LangFuse OSS) - $0 đến $50/tháng.** - *Mục tiêu:* Log (ghi nhận) lại 100% mọi prompt (câu hỏi) và response (câu trả lời) của AI[cite: 108]. Khi có sự cố kho, chúng ta chỉ mất 2 phút [time] (tiempo) để biết chính xác nhân viên nào đã hỏi gì và AI đã trả lời ra sao.
2. **Tool 2: API Provider (Claude for Work / OpenAI Enterprise) - ~$30/user/tháng.**
   - *Mục tiêu:* Cấp môi trường Enterprise để đảm bảo data tồn kho của các chuỗi bán lẻ không bao giờ bị rò rỉ ra ngoài[cite: 108].
*(Tổng chi phí Rails: ~ $80/tháng, thỏa mãn điều kiện ngân sách).*

## R3: RITUAL (Nghi thức văn hóa hàng tuần) [cite: 84]
*Hành động lặp đi lặp lại để tạo thói quen[cite: 111].*
1. **Friday 30' Risk Review:** Chiều thứ Sáu mỗi tuần, Founder dành đúng 30 phút mở dashboard Helicone để kiểm tra ngẫu nhiên các truy vấn[cite: 113]. Tìm kiếm các "red flags" (cờ đỏ) như việc AI trả lời sai số lượng tồn kho.
2. **Customer Friday:** Founder gọi điện trực tiếp cho 1 Quản lý ca (Shift Manager) của chuỗi đang Pilot. Hỏi: *"Tuần vừa rồi [time] (tiempo), AI của bên Đan có báo cáo sai hay đưa ra hướng dẫn nào làm anh/chị bực mình không?"*[cite: 113].