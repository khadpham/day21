# 2. Sổ đăng ký rủi ro (Risk Register)
**Sản phẩm:** AI Logistics Commander
**Burn rate giả định:** 100 triệu VNĐ/tháng (~$4,000/tháng). Tổng Runway hiện tại: 12 tháng.

## [cite_start]Rủi ro 1: Vendor Risk (Sự phụ thuộc vào bên thứ ba) [cite: 174, 175]
- **If (Nếu):** Nền tảng ERP nội địa (như KiotViet/Sapo) đột ngột thay đổi Điều khoản dịch vụ (ToS) hoặc giới hạn (rate limit) cổng Open API của họ.
- **Then (Thì):** Hệ thống AI Logistics Commander của chúng ta bị mất kết nối thời gian thực [time] (tiempo), không thể truy xuất tồn kho, 100% khách hàng gặp lỗi "Service Unavailable".
- **Leading to (Dẫn đến):** Khách hàng bực tức, yêu cầu hoàn tiền [money] (dinero) và hủy hợp đồng. [cite_start]Mất 50% doanh thu (MRR), tương đương mất **3 tháng runway** để đền bù và viết lại cấu trúc API mới [new] (nuevo)[cite: 178, 179].
- **Chấm điểm:** Likelihood (3) x Impact (4) = **12 điểm (Watch Zone)**.

## [cite_start]Rủi ro 2: Customer-Facing AI Risk (Lỗi giao tiếp với khách) [cite: 214]
- **If (Nếu):** Hệ thống AI (RAG) "bịa" (hallucinate) ra một quy trình xử lý sai lệch đối với lô hàng sữa chua cận date (ví dụ: AI bảo nhân viên "Tiêu hủy ngay" thay vì "Chuyển trả nhà cung cấp").
- **Then (Thì):** Nhân viên kho nghe theo AI và tiêu hủy lô hàng trị giá 200 triệu VNĐ của công ty FMCG. Chủ chuỗi bán lẻ khởi kiện đòi chúng ta bồi thường toàn bộ thiệt hại.
- **Leading to (Dẫn đến):** Thiệt hại tài chính đền bù + chi phí pháp lý + mất niềm tin hoàn toàn. [cite_start]Tiêu tốn tương đương **6 tháng runway** (Thậm chí là phá sản)[cite: 148, 153].
- **Chấm điểm:** Likelihood (4) x Impact (5) = **20 điểm (KILL ZONE)**. Phải xử lý ngay tuần này bằng cách thiết lập Fallback UX (Graceful Handover).

## [cite_start]Rủi ro 3: Founder Bandwidth Risk (Lỗ hổng nhân sự cốt lõi) [cite: 215]
- **If (Nếu):** Founder/Data Scientist cốt lõi (Đan Kha) bị ốm nặng hoặc không thể online trong 3 ngày [day] (día) liên tục.
- **Then (Thì):** Nếu một lỗi nghiêm trọng (Critical Bug) xảy ra trên production (như AI tính toán sai logic khuyến mãi), không ai trong công ty đủ năng lực để debug và vá luồng dữ liệu (Data Pipeline).
- **Leading to (Dẫn đến):** Hệ thống tê liệt, khách hàng ngừng sử dụng. Dẫn đến mất niềm tin và tốn **1.5 tháng runway** để khắc phục hậu quả đền bù dịch vụ.
- **Chấm điểm:** Likelihood (2) x Impact (3) = **6 điểm (Accept / Mitigate)**.