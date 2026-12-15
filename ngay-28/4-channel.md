# Trạm 4 · Gặp khách ở đâu (ô 3)

Cách làm: [docs/06](../docs/06-tram-4-gap-khach-o-dau.md). Giữ nguyên các tiêu đề `##`, cột đầu của bảng và chữ trước dấu `:`.

## Pain moment

Đủ 3 phần. Đạt: "23h, lập trình viên vừa đẩy code, không ai review. Họ đang ở GitHub." Chưa đạt: "khi khách cần hỗ trợ".

| Phần | Của bạn |
|---|---|
| Mấy giờ | 20h30 tối thứ Ba hoặc cuối tuần |
| Khách đang làm gì | Phụ huynh nhắn tin hỏi học phí, lịch khai giảng nhưng tư vấn viên ca tối quá tải, trả lời chậm làm mất lịch học thử |
| Đang nhìn vào app, kênh nào | Zalo OA và fanpage Facebook của trung tâm |

## Điểm nhúng

- Sản phẩm nằm ở: Tích hợp trực tiếp vào Zalo OA và fanpage Facebook của trung tâm, đồng bộ dữ liệu học viên với phần mềm quản lý EduManager.

## Tiền nuôi kênh

Chép từ tab `channel`. Giữ nguyên chữ ở cột "Con số".

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Doanh thu một khách mỗi tháng | 13.500.000đ | channel, B13 |
| Doanh thu một khách mỗi tháng (USD) | 519 USD | channel, B14 |
| Ngân sách CAC | 115.714.944đ | channel, B16 |
| Chi phí thật để có một khách bằng người đi bán | 25.000.000đ | channel, B6 |
| Ngân sách CAC ÷ chi phí thật (lần) | 4,6 lần | channel, B17 |
| Biên lãi gộp nếu chia doanh thu cho đối tác | 59,2% | channel, B18 |

- Kết luận vùng chết: Doanh thu 519 USD/tháng rơi vào vùng chết (50–1.000 USD/tháng), nên không thể nuôi đội Sales-led đi bán lẻ từng trung tâm mà phải đi qua kênh đối tác.

## Kênh 90 ngày

Đúng 1 kênh.

- Kênh: Partner-led
- Lý do bằng số: Doanh thu 519 USD/tháng nằm trong vùng chết của Sales-led (CAC 25.000.000đ), trong khi đi qua EduManager (chia 30% doanh thu) vẫn giữ biên lãi gộp 59,2% (>50%) và tiếp cận ngay 1.200 trung tâm đúng lúc họ quản lý tuyển sinh.
- Tên công ty đối tác: EduManager
- Đối tác được gì ngoài hoa hồng: Có thêm tính năng AI tư vấn buổi tối giúp giữ chân trung tâm tiếng Anh trên nền tảng và tăng giá trị gói phần mềm quản lý.
- Nếu họ bỏ mình ngày mai, họ mất gì: Mất nguồn thu chia sẻ 30% định kỳ hàng tháng (~4.050.000đ/trung tâm/tháng) và lợi thế cạnh tranh so với các phần mềm quản lý khác.

## Kế hoạch 90 ngày

Ba chặng. Mỗi chặng có số và có người chịu trách nhiệm. Tháng 1 là học, chưa phải scale.

| Chặng | Mục tiêu bằng số | Người chịu trách nhiệm | Làm gì, thu dữ liệu hay chỉ số gì |
|---|---|---|---|
| Tháng 1 · học sâu với ít khách, làm tận tay | 5 trung tâm pilot từ tệp EduManager | Founder & Kỹ sư Product | Cài đặt tận tay, đo tỷ lệ containment (mục tiêu ≥70%) và số lịch học thử đặt được qua AI |
| Tháng 2–3 · nhân rộng qua kênh đã chọn | 25 trung tâm trả phí | BD & Đội sales EduManager | Đóng gói case study, đào tạo sales EduManager bán kèm, theo dõi tỷ lệ chuyển đổi demo → ký hợp đồng |
| Tháng 4 trở đi · chỉ mở rộng sau khi thắng rõ một ngách | 60+ trung tâm trên toàn quốc | Founder & Đối tác EduManager | Chỉ mở rộng sang ngách khác (VD: trung tâm luyện thi) khi giữ được churn <5%/tháng và containment ≥70% |
