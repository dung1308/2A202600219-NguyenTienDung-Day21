# RISK : OpenAI API "Blackout" or Regional Ban
Type: Vendor

If: OpenAI faces a regulatory block in Vietnam or a major service outage / Then: Your 7-minute Wizard becomes a 404 page during peak April traffic.

Leading to: -3 months of runway (Zero leads in peak season = failed KR2 = no Series A).

Likelihood (3): Moderate. VPN/Reg issues in SEA are unpredictable.
# Rules:
Failover First: Mọi tính năng gọi LLM bắt buộc phải sử dụng thư viện LiteLLM với cấu hình tự động chuyển sang Gemini 1.5 Pro nếu OpenAI trả về mã lỗi 500 hoặc 429.

No Data, No Prompt: Tuyệt đối không lưu trữ CV hoặc dữ liệu định danh của học sinh quá 24 giờ; mọi input phải đi qua lớp kiểm duyệt (Guardrails) để chặn Prompt Injection trước khi xử lý.

Facts over Flattery: AI phải được thiết kế để phản biện dựa trên dữ liệu Vector DB thực tế (Admissions data); nghiêm cấm việc AI "nịnh" người dùng hoặc hứa hẹn tỷ lệ đỗ/học bổng sai sự thật.

Runway-Driven Dev: Chỉ tập trung nguồn lực vào các tính năng có điểm RICE > 1,500; bất kỳ thay đổi nào làm tăng chi phí API vượt quá 15% ngân sách tháng phải được Founder phê duyệt trực tiếp.

# Rails
1. LiteLLM (Self-hosted / Open Source)
Đây là công cụ quan trọng nhất để giải quyết rủi ro Vendor Blackout.

Chức năng tự động: * Automated Failover: Nếu OpenAI (GPT-4o) bị lỗi 500 hoặc bị chặn tại Việt Nam, LiteLLM sẽ tự động chuyển hướng request sang Gemini 1.5 Pro hoặc Claude 3.5 Sonnet ngay lập tức mà không cần sửa code.

Load Balancing: Tự động chia tải giữa các API Key khác nhau để tránh bị dính giới hạn băng thông (Rate Limit).

Chi phí: $0/tháng (Bản Open Source tự cài đặt trên server hiện có của bạn).

Thiết lập: Cài đặt trong 1 giờ. Đội ngũ kỹ thuật chỉ cần đổi URL API endpoint của OpenAI sang endpoint của LiteLLM.

2. LangSmith (Hỗ trợ bởi LangChain)
Công cụ này tập trung ngăn ngừa rủi ro Reputational (Ảo giác) và Financial (Đốt tiền API).

Chức năng tự động:

Automated Testing & Evaluators: Tự động chấm điểm các câu trả lời của AI dựa trên bộ dữ liệu "Admissions Fact" của VinUni để phát hiện ảo giác trước khi gửi tới học sinh.

Cost Tracking: Cảnh báo tự động và báo cáo chi tiết token tiêu tốn trên từng User/Session, giúp bạn phát hiện sớm các case "đốt tiền" bất thường (như rủi ro Risk 6).

Chi phí: $0/tháng (Gói miễn phí cho phép lưu trữ tới 5,000 traces/tháng — quá đủ cho giai đoạn Seed/Pilot của bạn).

Thiết lập: Tích hợp qua 2 dòng code (Environment Variables).

| Công cụ| Rủi ro ngăn chặn | Chi phí| Ưu tiên |
| LiteLLM | Vendor Blackout / Regional Ban | $0 | SỐ 1 (Làm ngay tuần này) |
| LangSmith | Hallucination / Cost Squeeze | $0 | SỐ 2 (Làm trước khi Pilot) |

# Ritual
Ritual: The Friday "Kill-Switch" Drill
Duration: 15 min

Frequency: Weekly (Friday at 4:00 PM)

Action Steps:

Manually disable your primary OpenAI API key in the dev/staging environment.

Trigger the "Major Match" flow yourself.

Verify that the system automatically fails over to Gemini 1.5 Pro via your LiteLLM proxy.

Team Question: "How many seconds of additional latency did the fallback add, and did it break the UI's parsing logic?"

Output: Confirmed operational readiness for a blackout.

# Self-check
1. Tổng chi phí Safety Rails (Dưới $500/tháng?)
CÓ. Hệ thống của bạn hiện đang cực kỳ tối ưu về chi phí cho một team 5 người:

LiteLLM (Failover): $0 (Tự host hoặc dùng bản Open Source).

LangSmith (Monitoring): $0 (Gói miễn phí cho 5,000 traces đầu tiên, quá đủ cho giai đoạn Pilot).

API Usage (Cân bằng): Dự toán khoảng $150 - $250/tháng tùy lượng traffic, nhờ việc chuyển các task đơn giản sang các model rẻ như GPT-4o-mini hoặc Claude 3 Haiku.

Dự phòng (Gemini 1.5 Pro): $0 (Tận dụng tầng miễn phí cực lớn từ Google AI Studio cho mục đích backup).

Tổng cộng: Ước tính ~$200/tháng, giúp bạn tiết kiệm được gần $300 so với hạn mức cho phép để dồn vào runway.

2. Ritual có triển khai được trong 1 tuần?
CÓ. Các nghi thức (Rituals) này được thiết kế để không cần thêm nhân sự và tích hợp thẳng vào lịch làm việc hiện tại:

Tính khả thi: Tổng thời gian cam kết của bạn (Founder) chỉ khoảng 2.5 giờ/tuần.

Công cụ: Không cần cài đặt phần mềm mới, chỉ sử dụng Slack để báo cáo nhanh hoặc Notion để lưu lại các "Admissions Facts" vừa audit.

Lịch trình mẫu cho tuần tới:

Thứ 2 (30p): Xem lại "Token-Burn" tuần trước.

Thứ 4 (15p): Scan tin tức quy định AI tại VN.

Thứ 5 (30p): Audit 5 báo cáo cũ để tránh ảo giác.

Thứ 6 (15p): Diễn tập ngắt kết nối OpenAI (Kill-switch drill) để check failover sang Gemini.

Cuối tháng (1h): Phân tích sâu hành vi "Aha-moment" của user.

Kết luận: Bạn đang đi đúng hướng với một cấu hình cực kỳ "Lean" (tinh gọn) và thực tế.