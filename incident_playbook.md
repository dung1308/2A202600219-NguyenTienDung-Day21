# INCIDENT PLAYBOOK: AI HALLUCINATION CRISIS
**Tình huống**: AI tư vấn sai thông tin học bổng/ngành học VinUni, screenshot đang viral trên Twitter.

T0: Nhận tin (Twitter/Slack alert)
**T+3**: VERIFY (Xác thực)
- Mở LangSmith Projects.

- Copy-paste vào Search: metadata.user_id = "ID_TRÊN_TWEET" hoặc string_match: "từ_khóa_sai".

- Nếu KHÔNG thấy log: Quote tweet ngay: "Hệ thống không ghi nhận session này. Có vẻ là ảnh chỉnh sửa. Chúng tôi vẫn đang kiểm tra." -> EXIT.

- Nếu THẤY log: Xác nhận lỗi thật -> Chuyển sang T+8.

**T+8**: STOP THE BLEEDING (Cầm máu)
- Option A (Lỗi nhẹ): Mở config/prompts.py, đổi GUARDRAIL_STRICTNESS = "MAX". Deploy (1 phút).

- Option B (Lỗi nghiêm trọng/Pháp lý): Vào OpenAI Dashboard -> Revoke API Key. (Hard Kill - Chấp nhận sập app để bảo vệ pháp lý).

- Tiêu chí chọn B: Nếu AI xúc phạm người dùng hoặc bịa đặt chính sách tài chính VinUni.

**T+13**: CUSTOMER DM (Xin lỗi riêng)
Copy & Send: > "Subject: Khắc phục sự cố kỹ thuật trên hệ thống tư vấn

Chào [Tên khách hàng],

Mình là [Tên Founder], Founder của dự án. Mình rất tiếc khi biết bạn đã gặp lỗi [Lỗi: ví dụ không xuất được file PDF] khi đang thực hiện tư vấn vào sáng nay.

Hiện tại mình đã xử lý xong bug này. Để bù đắp cho sự bất tiện và thời gian chờ đợi của bạn, mình đã:

Mở khóa tính năng [Tính năng cao cấp: ví dụ Student Life Report] hoàn toàn miễn phí cho tài khoản của bạn.

Bạn có thể truy cập lại và nhận kết quả ngay tại đây: [Link dự án].

Cảm ơn bạn đã kiên nhẫn với một startup AI còn non trẻ như bên mình.

Thân mến,
[Tên Founder]."

**T+15**: PUBLIC TWEET (Phản hồi chung)
Copy & Tweet:

"Update: Tôi đã xác nhận lỗi 'ảo giác' thông tin tại [Link_tweet_gốc]. Hệ thống đã được tạm dừng/cập nhật lớp chặn dữ liệu. Cảm ơn các bạn đã báo lỗi. Chúng tôi sẽ sửa sai ngay lập tức.  #VinUniMajor Match"