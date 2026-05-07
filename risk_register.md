# Quy đổi $ → Tháng Runway (Dựa trên File tài chính Day 18)
Dựa trên kịch bản Base Scenario trong file Excel:

1. Burn rate (Fixed Cost + Marketing): 200,000,000 VND/tháng (~$8,000/tháng).

2. Initial Cash (Tiền mặt ban đầu): 1,200,000,000 VND.

**Quy đổi mức tổn thất**:

1. $5,000 mất (~125M VND): = 0.6 tháng runway.

2. $50,000 mất (~1.25B VND): = 6.25 tháng runway.

3. $500,000 mất (~12.5B VND): = Sập tiệm lập tức (Vượt quá tổng vốn).

# Phân tích 3 Rủi ro Đặc thù

**RISK 1:** Vendor Risk (OpenAI ToS Update/Pricing Squeeze)
If: OpenAI cập nhật điều khoản (ToS) thắt chặt việc khai thác dữ liệu giáo dục hoặc tăng giá API 4o gấp 2 lần cho khu vực SEA.

Then: Chi phí COGS mỗi khách hàng tăng từ 150k lên 300k VND, làm mất sạch Gross Margin ở kịch bản Base.

Leading to: -3 tháng runway (Do phải đốt tiền mặt để bù lỗ vận hành trong khi tìm phương án migration).

Likelihood: 3 (OpenAI thường xuyên thay đổi cấu trúc giá).

Impact: 3 (Mất 3 tháng runway).

Score: 9.

**RISK 2**: Customer-facing AI Risk (Hallucination - "Air Canada" Style)
If: AI "bịa" ra một chính sách học bổng 100% không có thực hoặc cam kết đỗ vào Viện Kinh doanh Quản trị dựa trên profile giả lập.

Then: Một nhóm phụ huynh kiện startup vì tội lừa đảo thông tin, VinUni chấm dứt hợp đồng Pilot ngay lập tức.

Leading to: -7 tháng runway (Chi phí pháp lý + Mất sạch nguồn thu tiềm năng từ đối tác chiến lược duy nhất).

Likelihood: 4 (Học sinh rất giỏi trong việc "jailbreak" hoặc dụ AI hứa hẹn).

Impact: 5 (Mất >6 tháng runway).

Score: 20 (KILL ZONE).

**RISK 3**: Founder-bandwidth Risk (Single Point of Failure)
If: Founder (Dũng) - người nắm giữ toàn bộ Prompt Logic và kiến trúc LangGraph - bị ốm nặng hoặc gặp sự cố cá nhân trong 7 ngày cao điểm tháng 4 (mùa tuyển sinh).

Then: Một bug nghiêm trọng xảy ra ở luồng RAG làm hệ thống trả về kết quả rác, 4 kỹ sư còn lại không có quyền truy cập hoặc không hiểu logic lõi để fix.

Leading to: -4 tháng runway (Lãng phí ngân sách Marketing đỉnh điểm + Mất uy tín với 500 khách hàng mục tiêu trong KR2).

Likelihood: 4 (Làm việc cường độ cao 5 người dễ dẫn đến kiệt sức).

Impact: 4 (Mất 3-6 tháng runway).

Score: 16 (KILL ZONE).

2x2 Risk Matrix
| Impact \ Likelihood | Low (1-2) | High (3-5) | 
| High (4-5) | RISK 2 (Score 20), RISK 3 (Score 16) |
| Low (1-3) | RISK 1 (Score 9) |

**Kết luận**: KILL ZONE Identification
Hai rủi ro nằm trong KILL ZONE (Score ≥ 15) và là ưu tiên số 1 cho Workshop 3 (Incident Playbook) của Dũng là:

1. AI Hallucination (Risk 2): Rủi ro này có thể giết chết startup chỉ sau một đêm nếu đối tác VinUni rút lui.

2. Founder-bandwidth (Risk 3): Đây là điểm yếu chí mạng của team 5 người. Nếu Dũng "gục", dự án dừng.