# 📋 RISK REGISTER V2: VINUNI MAJOR MATCH
**Burn rate:** ~200M VND/tháng | **Runway gốc:** 12 tháng.

## I. KILL ZONE (Score ≥ 15) - Ưu tiên xử lý ngay

### RISK 1: AI Hallucination & Liability (Customer-facing)
* **If:** AI cam kết sai thông tin học bổng hoặc tiêu chuẩn đầu vào (ví dụ: hứa hẹn học bổng 100% cho hồ sơ không đủ điều kiện).
* **Then:** Phụ huynh khiếu nại/kiện vì lừa dối; VinUni hủy bỏ thỏa thuận hợp tác Pilot.
* **Leading to:** **-7 tháng runway** (Mất đối tác chiến lược + Chi phí xử lý khủng hoảng).
* **L: 4 | I: 5 | Score: 20**
* **Mitigation:** 1. Triển khai lớp kiểm chứng "Fact-check Agent" trong LangGraph đối soát kết quả với Vector DB gốc. 
    2. Đặt disclaimer "Chỉ mang tính tham khảo" nổi bật trên PDF. ($0/tháng).

### RISK 2: Founder Single Point of Failure (Founder-bandwidth)
* **If:** Founder gặp sự cố sức khỏe hoặc gia đình trong 2 tuần cao điểm mùa tuyển sinh (Tháng 4-5).
* **Then:** Các bug nghiêm trọng về logic RAG không được xử lý, team intern không có quyền truy cập master keys để deploy bản vá.
* **Leading to:** **-5 tháng runway** (Lỡ nhịp mùa tuyển sinh cả năm + Mất niềm tin khách hàng).
* **L: 4 | I: 4 | Score: 16**
* **Mitigation:** 1. Thiết lập Shared Vault (Bitwarden/1Password) chứa master keys cho ít nhất 1 thành viên core khác. 
    2. Tài liệu hóa logic Prompting vào Notion Team. ($10/tháng).

### RISK 3: Data Privacy Breach - Decree 13 (Regulatory)
* **If:** Hệ thống lưu trữ CV học sinh chứa PII (thông tin cá nhân) mà không có mã hóa hoặc quy trình xóa dữ liệu tự động theo Nghị định 13/2023/NĐ-CP.
* **Then:** Thanh tra Bộ Thông tin & Truyền thông yêu cầu tạm dừng hoạt động và phạt hành chính.
* **Leading to:** **-4 tháng runway** (Chi phí nộp phạt + Stop vận hành để audit lại hệ thống).
* **L: 3 | I: 5 | Score: 15**
* **Mitigation:** 1. Sử dụng thư viện Presidio (Open source) để mask dữ liệu nhạy cảm trước khi gửi tới API LLM. 
    2. Thiết lập script tự động xóa CV sau 24h. ($0/tháng).

## II. STRATEGIC RISKS (Score 8-12)

### RISK 4: OpenAI Vietnam IP Block (Vendor)
* **If:** OpenAI thắt chặt chính sách truy cập từ Việt Nam hoặc gặp lỗi kết nối API quy mô khu vực.
* **Then:** Hệ thống 7-minute Wizard bị 404 hoàn toàn trong kỳ nộp hồ sơ.
* **Leading to:** **-3 tháng runway** (Mất leads mùa tuyển sinh).
* **L: 3 | I: 4 | Score: 12**
* **Mitigation:** Cấu hình LiteLLM để tự động failover sang Gemini 1.5 Pro (vận hành qua Google Cloud Vietnam). ($0/tháng).

### RISK 5: Marketing CAC Spike (Customer-facing)
* **If:** Đối thủ cạnh tranh trực tiếp đổ tiền quảng cáo vào keyword "Chọn ngành VinUni" làm CAC tăng từ 80k lên 300k VND.
* **Then:** Chi phí marketing vượt quá ngân sách, Unit Economics bị âm (LTV/CAC < 1).
* **Leading to:** **-3 tháng runway** (Cạn vốn nhanh hơn dự kiến do hiệu quả ads thấp).
* **L: 4 | I: 3 | Score: 12**
* **Mitigation:** Chuyển dịch sang chiến lược SEO/Content từ sinh viên thực tế (Organic) để giảm phụ thuộc vào Paid Ads. ($50/tháng cho Content).

### RISK 6: RAG Staleness (Vendor/Technical)
* **If:** VinUni thay đổi quy chế tuyển sinh đột xuất nhưng Vector DB không được cập nhật kịp thời.
* **Then:** AI tư vấn dựa trên dữ liệu cũ, gây nhầm lẫn nghiêm trọng về thời hạn nộp hồ sơ.
* **Leading to:** **-2 tháng runway** (Hỗ trợ khách hàng thủ công để khắc phục sai sót).
* **L: 3 | I: 3 | Score: 9**
* **Mitigation:** Thiết lập lịch định kỳ "Data Sync" vào sáng Thứ Hai hàng tuần, Founder trực tiếp audit 10 mẫu trả lời ngẫu nhiên. ($0/tháng).

### RISK 7: LLM Pricing Squeeze (Vendor)
* **If:** OpenAI tăng giá GPT-4o đột ngột hoặc bỏ các gói hỗ trợ Startup.
* **Then:** COGS tăng 50%, làm giảm đáng kể Gross Margin.
* **Leading to:** **-2 tháng runway** (Buộc phải tăng giá bán ARPU làm giảm Adoption rate).
* **L: 2 | I: 4 | Score: 8**
* **Mitigation:** Optimize Prompt (giảm Token) và chuyển các task đơn giản sang GPT-4o-mini. ($0/tháng).

## III. OPERATIONAL & EMERGING RISKS (AI-Generated)

### RISK 8: Prompt Injection Attack (Reputational/Technical)
* **If:** Người dùng thực hiện "jailbreak" yêu cầu AI nói xấu thương hiệu VinUni hoặc viết nội dung không phù hợp.
* **Then:** Screenshot lan truyền làm hỏng mối quan hệ với đối tác đại học.
* **Leading to:** **-2 tháng runway** (Mất thời gian PR và xin lỗi đối tác).
* **L: 3 | I: 3 | Score: 9**
* **Mitigation:** Sử dụng lớp trung gian (Guardrails) để lọc từ khóa nhạy cảm và giới hạn Input Length. ($0/tháng).

### RISK 9: Recursive Drift (AI Special Risk)
* **If:** AI Advisor tự học từ các phản hồi sai của chính nó hoặc từ dữ liệu "tự tạo" trong quá trình hội thoại lâu dài.
* **Then:** Chất lượng tư vấn suy giảm dần theo thời gian (Model degradation).
* **Leading to:** **-1 tháng runway** (Mất khách hàng cũ).
* **L: 2 | I: 2 | Score: 4**
* **Mitigation:** Không cho phép AI tự động cập nhật Vector DB mà không có sự kiểm duyệt của con người (Human-in-the-loop). ($0/tháng).

### RISK 10: API Latency & "Wizard Abandonment" (Customer-facing)
* **If:** Thời gian phản hồi của LLM quá chậm (> 30s) do server overload.
* **Then:** Học sinh bỏ dở quy trình 7 phút (Tỷ lệ drop-off tăng cao).
* **Leading to:** **-2 tháng runway** (Lãng phí tiền Ads nhưng không có leads).
* **L: 4 | I: 2 | Score: 8**
* **Mitigation:** Sử dụng Streaming output (hiện chữ dần dần) để tạo cảm giác phản hồi tức thì. ($0/tháng).

---
**Tổng chi phí Mitigation dự kiến:** < **$50/tháng** (Nằm trong giới hạn <$500).
