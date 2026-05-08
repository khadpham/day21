# 4. Sổ Đăng Ký Rủi Ro (Risk Register V2 - AI Augmented)
**Sản phẩm:** AI Logistics Commander
**Ngữ cảnh hệ thống:** Startup 5 người, Runway 12 tháng (Burn rate ~100M VNĐ/tháng). Phục vụ B2B cho kho vận chuỗi FMCG.
[cite_start]**Phương pháp:** Tích hợp 3 rủi ro cốt lõi do Founder định diện (Manual) và 8 rủi ro do AI CRO Audit phát hiện (Augmented) [cite: 345, 375-385].

---

## DANH SÁCH 11 RỦI RO SINH TỒN (Survival Risks)

**RISK 1: WMS API Lock-out (Từ Founder)**
- **Type:** Vendor
- **If:** ERP nội địa (KiotViet/Sapo) thay đổi chính sách thu phí API lên mức quá cao. / **Then:** Hệ thống mất kết nối tồn kho real-time.
- **Leading to:** Mất 50% khách hàng ngay lập tức. **(Thiệt hại: 3 tháng runway)**.
- **Likelihood:** 3 / **Impact:** 4 -> **Score: 12 (Watch)**

**RISK 2: Hallucinated Destruction SOP (Từ Founder)**
- **Type:** Customer-facing
- **If:** AI bịa ra quy trình tiêu hủy hàng cận date sai. / **Then:** Nhân viên kho làm theo, phá hỏng lô hàng 200 triệu VNĐ.
- **Leading to:** Đền bù tài chính trực tiếp và bị khởi kiện. **(Thiệt hại: 6 tháng runway)**.
- **Likelihood:** 4 / **Impact:** 5 -> **Score: 20 (KILL ZONE)**

**RISK 3: Key Person Dependency (Từ Founder)**
- **Type:** Founder-bandwidth
- **If:** Tech Lead (Founder) ốm nặng 3 ngày. / **Then:** Critical bug trên server không ai vá.
- **Leading to:** Khách hàng gián đoạn vận hành, đền bù SLA hợp đồng. **(Thiệt hại: 1.5 tháng runway)**.
- **Likelihood:** 2 / **Impact:** 3 -> **Score: 6 (Accept)**

**RISK 4: Peak Season LLM Outage (AI phát hiện)**
- **Type:** Vendor
- **If:** Claude/OpenAI sập server hoặc siết rate limit đúng ngày Mega Sale 11.11. / **Then:** Nhân viên kho không thể tra cứu để chốt đơn, hàng nghìn đơn bị hủy.
- **Leading to:** Bồi thường doanh thu cho khách hàng B2B. **(Thiệt hại: 2 tháng runway)**.
- **Likelihood:** 4 / **Impact:** 3 -> **Score: 12 (Watch)**

**RISK 5: Zalo OA Notification Ban (AI phát hiện)**
- **Type:** Vendor
- **If:** Zalo thay đổi chính sách chống Spam và khóa tài khoản OA của chúng ta. / **Then:** Tính năng "Automated End-of-Shift Alert" chết toàn tập.
- **Leading to:** Quản lý kho không nhận được cảnh báo, đứt gãy hàng hóa ngày hôm sau. **(Thiệt hại: 1.5 tháng runway)**.
- **Likelihood:** 3 / **Impact:** 3 -> **Score: 9 (Mitigate)**

**RISK 6: Disgruntled Employee Prompt Injection (AI phát hiện)**
- **Type:** Reputational
- [cite_start]**If:** Một nhân viên kho bất mãn cố tình dùng prompt injection bắt AI chửi bới công ty (như case DPD) [cite: 251-267]. / **Then:** Nhân viên đó chụp màn hình tung lên TikTok.
- **Leading to:** Khủng hoảng truyền thông, các chuỗi khác ngừng gia hạn hợp đồng vì sợ rủi ro AI. **(Thiệt hại: 4 tháng runway)**.
- **Likelihood:** 3 / **Impact:** 5 -> **Score: 15 (KILL ZONE)**

**RISK 7: Omission in Automated Alert (AI phát hiện)**
- **Type:** Customer-facing
- **If:** AI bỏ sót mã SKU bán chạy đang cạn kho trong báo cáo Zalo cuối ca. / **Then:** Quản lý đinh ninh hàng vẫn còn, không lên lệnh nhập, dẫn đến "Stock-out" ngày hôm sau.
- **Leading to:** Khách hàng mất doanh thu trực tiếp và quy trách nhiệm cho AI. **(Thiệt hại: 3 tháng runway)**.
- **Likelihood:** 4 / **Impact:** 4 -> **Score: 16 (KILL ZONE)**

**RISK 8: RAG Vector DB Breach (AI phát hiện)**
- **Type:** Regulatory / Security
- **If:** Vector Database lưu trữ SOP và tồn kho bị cấu hình sai quyền truy cập. / **Then:** Dữ liệu kinh doanh và chiến lược khuyến mãi của chuỗi A bị lộ sang chuỗi B.
- **Leading to:** Vi phạm NDA (Thỏa thuận bảo mật), đối mặt với vụ kiện vi phạm bí mật thương mại. **(Thiệt hại: 8 tháng runway - Nguy cơ phá sản cao nhất)**.
- **Likelihood:** 2 / **Impact:** 6 -> **Score: 12 (Mức độ Impact quá cao, nâng lên KILL ZONE)**

**RISK 9: Non-compliance with Decree 13/PDPD (AI phát hiện)**
- **Type:** Regulatory
- **If:** AI lưu trữ thông tin cá nhân của nhân viên kho (Tên, SĐT) vào log hệ thống mà không có sự đồng ý rõ ràng. / **Then:** Bị thanh tra theo Nghị định 13 về Bảo vệ Dữ liệu Cá nhân của Việt Nam.
- **Leading to:** Phạt hành chính và buộc đình chỉ hệ thống để khắc phục. **(Thiệt hại: 2.5 tháng runway)**.
- **Likelihood:** 3 / **Impact:** 3 -> **Score: 9 (Mitigate)**

**RISK 10: Founder "Support Trap" (AI phát hiện)**
- **Type:** Founder-bandwidth
- **If:** AI thường xuyên không hiểu các từ lóng (alias) kho vận đặc thù. / **Then:** Founder phải dành 100% thời gian để trực chat hỗ trợ khách hàng và sửa prompt tay.
- **Leading to:** Không có thời gian đi sale B2B, MRR (doanh thu hàng tháng) dậm chân tại chỗ. **(Thiệt hại: 3 tháng runway)**.
- **Likelihood:** 5 / **Impact:** 3 -> **Score: 15 (KILL ZONE)**

**RISK 11: Data Cross-contamination in LLM Context (AI phát hiện)**
- **Type:** Customer-facing / Security
- **If:** Cache memory của hệ thống xử lý song song không được cô lập tốt. / **Then:** Câu trả lời cho nhân viên kho A lại chứa số liệu tồn kho của kho B (thuộc công ty đối thủ).
- **Leading to:** Mất niềm tin nghiêm trọng vào tính bảo mật. **(Thiệt hại: 5 tháng runway)**.
- **Likelihood:** 2 / **Impact:** 5 -> **Score: 10 (Watch)**

---

## KẾ HOẠCH GIẢM NHẸ TOP 5 RỦI RO "KILL ZONE" (Mitigation Plan)
[cite_start]*(Quy tắc: Do Founder thực thi trong 1 tuần, tổng chi phí < $500/tháng)* [cite: 370, 380]

**1. RISK 2 (Hallucinated SOP - Score 20)**
- **Action 1:** Xây dựng cơ chế *Graceful Handover*: Nếu Confidence Score của RAG < 85%, AI tự động nhả output: *"Dữ liệu phức tạp. Vui lòng đối chiếu ERP tại [Link URL]"*.
- **Action 2:** Bổ sung System Prompt: *"Tuyệt đối không đưa ra lời khuyên tiêu hủy hoặc xuất hàng. Chỉ cung cấp số liệu hiện tại"*.
- **Action 3:** Setup Helicone cảnh báo qua Email ngay lập tức khi xuất hiện keyword "tiêu hủy" trong AI response.
*(Cost: $50/tháng cho Helicone Pro).*

**2. RISK 7 (Omission in Alert - Score 16)**
- **Action 1:** Code một đoạn script SQL song song (Rule-based). Nếu SQL phát hiện SKU dưới mức an toàn mà AI không tóm tắt, script sẽ tự động chèn thêm vào cuối tin nhắn báo cáo.
- **Action 2:** Chèn Disclaimer (tuyên bố miễn trừ trách nhiệm) vào cuối mỗi tin nhắn Zalo: *"Báo cáo AI có thể bỏ sót. Vui lòng kiểm tra lại Dashboard tổng vào 22h hàng ngày"*.
- [cite_start]**Action 3:** Review ngẫu nhiên 5 báo cáo Zalo mỗi chiều thứ Sáu (R3 - Ritual) [cite: 110-114].
*(Cost: $0, 2 ngày dev của Founder).*

**3. RISK 6 (Prompt Injection Viral - Score 15)**
- **Action 1:** Dùng thư viện *LiteLLM Guardrails* (Mã nguồn mở) làm lớp khiên chắn trước (Input moderation). Nếu phát hiện câu lệnh yêu cầu AI bỏ qua quy tắc (Disregard rules) hoặc chửi thề, chặn lệnh ngay lập tức.
- **Action 2:** Code sẵn nút "Soft-kill switch" (Environment Variable). [cite_start]Chuyển AI về chế độ Rule-based trong vòng 2 phút nếu thấy tín hiệu khủng hoảng [cite: 312-315].
- **Action 3:** Cài đặt Alert cảnh báo Founder nếu một User ID gửi hơn 10 câu hỏi liên tục không liên quan đến tồn kho.
*(Cost: $0, dùng OSS).*

**4. RISK 10 (Founder Support Trap - Score 15)**
- **Action 1:** Xây dựng tính năng "Thêm Từ Điển Tự Động" trên UI. Khách hàng tự nhập từ lóng (alias) của họ vào bảng cấu hình, AI sẽ tự map từ lóng đó với mã SKU chuẩn mà Founder không cần can thiệp.
- **Action 2:** Thiết lập giới hạn SLA hỗ trợ kỹ thuật rõ ràng trong hợp đồng (Chỉ giải quyết bug trong 24-48h, không support real-time).
- **Action 3:** Dành cố định 8h sáng - 12h trưa mỗi ngày chỉ cho Sales & Growth. Tắt mọi notification kỹ thuật.
*(Cost: $0, Kỷ luật của Founder).*

**5. RISK 8 (RAG Vector DB Breach - Nguy cơ phá sản)**
- **Action 1:** Áp dụng Row-Level Security (RLS) trực tiếp trên cơ sở dữ liệu (Supabase/PostgreSQL) để bắt buộc cô lập data theo Tenant ID (Mã khách hàng). Dù AI có bị hack prompt cũng không gọi được data của Tenant khác.
- [cite_start]**Action 2:** Setup pre-commit hook bằng `git-secrets` để chặn việc Founder vô tình đẩy mật khẩu Database lên Github public[cite: 108].
- [cite_start]**Action 3:** Mua gói NextDNS ($20/năm) để chặn mọi truy cập trái phép từ bên ngoài vào môi trường code của máy chủ[cite: 108].
*(Cost: $2/tháng).*