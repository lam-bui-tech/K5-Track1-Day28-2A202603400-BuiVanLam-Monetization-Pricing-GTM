# Trạm 1 · Ai trả tiền (ô 1)

Cách làm: [docs/03](../docs/03-tram-1-ai-tra-tien.md). Giữ nguyên các tiêu đề `##`, cột đầu của mỗi bảng và chữ trước dấu `:` để script kiểm được. Xoá các dòng `<!-- … -->` khi đã viết xong cũng được.

## Hai câu định vị

| Kiểu | Câu định vị | Túi tiền (phần mềm / nhân sự / vận hành) | Ai duyệt chi | Khách đem bạn ra so với |
|---|---|---|---|---|
| Câu A · công cụ, nền tảng | Nền tảng chatbot AI tự động trả lời tin nhắn Zalo OA và fanpage cho trung tâm tiếng Anh | Phần mềm / Marketing | Trưởng phòng Marketing hoặc IT | Phần mềm chat/CRM giá rẻ (500.000đ - 1.500.000đ/tháng) |
| Câu B · nhận một phần việc đang có người làm | Trợ lý tư vấn buổi tối & cuối tuần tự động xử lý 70% tin nhắn tuyển sinh, đặt lịch học thử trên Zalo OA và fanpage | Nhân sự / Vận hành tuyển sinh | Giám đốc trung tâm / Trưởng phòng Tuyển sinh | Lương 2 tư vấn viên ca tối & cuối tuần (18.000.000đ/tháng) |

## Câu được chọn

- Chọn: B
- Lý do theo túi tiền: Túi nhân sự/vận hành tuyển sinh đang chi 18.000.000đ/tháng cho 2 tư vấn viên ca tối & cuối tuần. Khi định vị theo Câu B, Giám đốc trung tâm so giá sản phẩm với 18.000.000đ/tháng tiền lương chứ không so với phần mềm 500.000đ/tháng, nên dễ duyệt chi hơn nhiều.

## Lần ngược 4 bước

Cho câu đã chọn.

| Bước | Câu trả lời |
|---|---|
| 1. Việc nào | Trả lời tin nhắn tư vấn (học phí, lịch khai giảng, kiểm tra trình độ, đặt lịch học thử) trên Zalo OA và fanpage, đặc biệt khung giờ 18h–23h và cuối tuần (45% tổng lượng tin nhắn). |
| 2. Hôm nay ai làm | 2 tư vấn viên trực ca tối và cuối tuần của trung tâm tiếng Anh. |
| 3. Đang tốn bao nhiêu (tiền, giờ công, khách mất) | 18.000.000đ/tháng (2 người × 9.000.000đ/người/tháng), chưa kể rủi ro trễ phản hồi giờ cao điểm làm mất phụ huynh đặt lịch học thử. |
| 4. Ai duyệt khoản đó | Giám đốc trung tâm hoặc Trưởng phòng Tuyển sinh (người giữ ngân sách vận hành ca tối). |

## Phạm vi: nói thật

Liệt kê việc người đang làm. Cột 2 ghi đúng một trong hai: `Sản phẩm nhận` hoặc `Vẫn để người`. Thêm dòng nếu cần.

| Việc người đang làm | Sản phẩm nhận / Vẫn để người | Ghi chú |
|---|---|---|
| Trả lời câu hỏi thường gặp (học phí, lịch khai giảng, địa chỉ) | Sản phẩm nhận | Chiếm phần lớn trong 70% ca AI tự xử lý (2.100 cuộc/tháng) |
| Hỏi nhu cầu cơ bản, kiểm tra trình độ đầu vào & đặt lịch học thử | Sản phẩm nhận | Đặt được 180 lịch học thử/tháng |
| Xử lý ca khó, phụ huynh khiếu nại hoặc yêu cầu gặp người thật | Vẫn để người | Chuyển 900 cuộc/tháng (30%) cho tư vấn viên trung tâm (Phương án A) |
| Gọi điện chốt đơn & tư vấn sâu sau buổi học thử | Vẫn để người | Tư vấn viên trung tâm trực tiếp chăm sóc |

## Định nghĩa một job

- Một job là: Một cuộc hội thoại tư vấn trên Zalo OA hoặc fanpage mà trợ lý AI trả lời trọn vẹn từ đầu đến cuối, không cần chuyển cho tư vấn viên người thật (và phụ huynh không nhắn hỏi lại cùng vấn đề trong 24h).

| Phép kiểm | Trả lời |
|---|---|
| Khách có coi đó là giá trị không (không phải "một lần gọi API")? | Có. Mỗi cuộc hội thoại giải quyết xong giúp tư vấn viên không phải trực trả lời tin nhắn đó. |
| Đếm tự động được không? Đếm bằng gì? | Có. Đếm tự động qua log hệ thống webhook Zalo OA / fanpage (trạng thái hội thoại kết thúc mà không có cờ `escalate_to_human`). |
| Viết thành câu chặt được không? | Có. "1 cuộc hội thoại tư vấn được AI xử lý hoàn tất không chuyển người." |
