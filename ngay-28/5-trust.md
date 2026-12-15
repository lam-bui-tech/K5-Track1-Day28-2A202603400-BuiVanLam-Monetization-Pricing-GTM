# Trạm 5 · Vì sao họ tin (ô 4)

Cách làm: [docs/07](../docs/07-tram-5-vi-sao-ho-tin.md). Giữ nguyên các tiêu đề và cột đầu của bảng.

## Ba câu người duyệt mua luôn hỏi

Trả lời bằng văn bản, cụ thể cho sản phẩm của bạn. Không viết "AI của chúng tôi rất chính xác". Thành thật về khoảng trống được điểm cao hơn bịa nội dung.

### 1. AI có bịa không, nói sai với khách thì sao?

Có khả năng AI trả lời sai nếu câu hỏi nằm ngoài bảng giá hoặc lịch khai giảng đã cung cấp. Để kiểm soát, hệ thống khóa cứng dữ liệu học phí/lịch học trong prompt cache, tự động chuyển ngay cho tư vấn viên khi gặp câu hỏi ngoài phạm vi hoặc khi phụ huynh yêu cầu gặp người thật, đồng thời đội ngũ QA đọc lại 5% hội thoại mỗi tháng để sửa prompt kịp thời.

### 2. Dữ liệu có bị dùng để huấn luyện mô hình không?

Không. Toàn bộ tin nhắn tư vấn, thông tin phụ huynh và học sinh trên Zalo OA / fanpage của trung tâm chỉ được lưu phục vụ hiển thị lịch sử hội thoại và đối soát nội bộ, cam kết bằng hợp đồng không dùng để huấn luyện mô hình AI chung của bên thứ ba.

### 3. Công ty bạn ngừng hoạt động thì dữ liệu ở đâu, lấy lại thế nào?

Dữ liệu hội thoại và danh sách lịch học thử được lưu trên cloud tách biệt theo từng trung tâm và đồng bộ trực tiếp về hệ thống EduManager. Nếu công ty ngừng hoạt động, trung tâm được xuất toàn bộ dữ liệu định dạng CSV/JSON trong vòng 7 ngày và ngắt kết nối webhook Zalo OA/fanpage ngay lập tức.

## Bộ bằng chứng

Cột "Trạng thái" ghi `Đã có` hoặc `Chưa có`. Đã có: ghi nội dung cụ thể. Chưa có: ghi người làm và deadline (dd/mm/yyyy). Không ô nào trống.

| Tài sản | Trả lời câu gì | Nguồn trong khóa | Trạng thái | Nội dung cụ thể, hoặc người làm + deadline |
|---|---|---|---|---|
| Báo cáo eval | Đúng bao nhiêu %, ca nào chuyển người | Day 21 | Đã có | Log eval đạt 70% containment (2.100/3.000 cuộc tự xử lý), 30% ca khó chuyển tư vấn viên. |
| Rủi ro và trách nhiệm | Ai chịu khi sai, quyền dừng ở đâu | Day 22 | Chưa có | Founder hoàn thiện phụ lục trách nhiệm & quyền tắt bot khẩn cấp trước 28/12/2026. |
| Chuỗi cổng, luật dừng | Sai thì rút lại thế nào | Day 23 | Đã có | Cơ chế tự động chuyển người thật trong <5 giây khi độ tin cậy thấp hoặc phụ huynh yêu cầu. |
| Kinh tế đơn vị | Bạn có sống đủ lâu để phục vụ tôi không | Day 24, Trạm 3 hôm nay | Đã có | Biên lãi gộp 71,4% (sau chia đối tác còn 59,2%), ngưỡng sống còn 23,8% so với eval 70%. |
| Operating dashboard | Bạn có biết mình đang tốt hay xấu không | Day 27 | Chưa có | Kỹ sư Product dựng dashboard theo dõi containment & lịch học thử realtime trước 30/12/2026. |
| Báo cáo cho người giữ tiền | Họ thấy giá trị bằng ngôn ngữ của họ | Hôm nay | Chưa có | BD hoàn thiện mẫu báo cáo tháng gửi Giám đốc trung tâm trước 30/12/2026. |

## Báo cáo tháng gửi người giữ tiền

Phác thảo 3–4 con số, nói bằng ngôn ngữ của người giữ tiền (như BIVA: vé, tiền, xếp hạng so với nhân viên), không phải độ chính xác mô hình.

| Con số | Giá trị mẫu một tháng | Vì sao người giữ tiền quan tâm |
|---|---|---|
| Số cuộc hội thoại AI tự xử lý xong | 2.100 cuộc (70%) | Cho thấy khối lượng công việc thực tế AI đã gánh thay cho 2 tư vấn viên ca tối |
| Số lịch học thử đặt được qua AI | 180 lịch (tạo ~54 học viên mới) | Gắn trực tiếp với doanh thu tuyển sinh của trung tâm (ước tính 324.000.000đ/tháng) |
| Chi phí tiết kiệm so với lương ca tối | 4.500.000đ/tháng (13,5tr vs 18tr) | Chứng minh khoản chi 13.500.000đ/tháng đang rẻ hơn 25% so với thuê nhân sự trực tối |
