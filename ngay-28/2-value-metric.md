# Trạm 2 · Đếm cái gì (ô 2)

Cách làm: [docs/04](../docs/04-tram-2-dem-cai-gi.md). Giữ nguyên các tiêu đề `##`, cột đầu của mỗi bảng và chữ trước dấu `:`.

## Chấm hai trục

Theo thực tế hôm nay, không theo kế hoạch.

| Trục | Mức (Thấp / Trung bình / Cao) | Bằng chứng (eval Day 21, log, …) |
|---|---|---|
| Attribution: đo được việc xong là nhờ AI không? | Cao | Log webhook Zalo OA / fanpage ghi nhận chính xác 2.100 cuộc hội thoại AI tự trả lời xong không chuyển người và 180 lịch học thử đặt trực tiếp qua AI. |
| Autonomy: AI tự làm từ đầu tới cuối, hay cần người? | Trung bình | AI tự xử lý hoàn toàn 70% cuộc hội thoại (containment rate đo qua eval và chạy thử), nhưng 30% ca khó vẫn phải chuyển tư vấn viên người thật. |

## Hai sản phẩm thật để so

Mở link, tự xem trang giá, rồi mới ghi. AI hay bịa giá của sản phẩm khác. Ngày tra ghi dạng dd/mm/yyyy.

| Sản phẩm | Làm việc gì giống bạn | Đơn vị đếm | Giá | Link trang giá | Ngày tra |
|---|---|---|---|---|---|
| Intercom Fin | AI agent tự trả lời tin nhắn khách hàng và chuyển ca khó cho nhân viên | Outcome (mỗi cuộc hội thoại giải quyết xong) | $0.99 / resolution (kèm gói nền theo seat từ $29/seat/tháng) | https://www.intercom.com/pricing | 15/12/2026 |
| Chatfuel | Chatbot tự động trả lời tin nhắn & đặt lịch trên fanpage/Zalo/WhatsApp | Tiered theo số cuộc hội thoại (conversations/tháng) | Từ $14.39/tháng (500 conversations) đến $79/tháng (5.000 conversations) | https://chatfuel.com/pricing | 15/12/2026 |

## Decision Note (3 câu)

1. Đơn vị chọn: Hybrid (Thuê bao nền theo bậc khối lượng + tính thêm theo cuộc hội thoại AI hoàn thành vượt hạn mức).
2. Attribution và autonomy, bằng chứng: Attribution ở mức Cao (đo tự động 2.100 cuộc hoàn thành và 180 lịch học thử qua log hệ thống) và Autonomy ở mức Trung bình (70% tự xử lý, 30% chuyển người).
3. Lệch khỏi gợi ý của ma trận, lý do thị trường: Không lệch — ma trận gợi ý Hybrid/Outcome khi Attribution Cao và Autonomy Trung bình, phù hợp với thói quen mua phần mềm theo tháng của trung tâm tiếng Anh tại Việt Nam.

## Nếu chọn hybrid

- Phần nền cố định mua được: Gói tháng cố định bao gồm hạ tầng kết nối Zalo OA/fanpage và hạn mức tối đa 2.500 cuộc hội thoại AI hoàn thành/tháng; vượt 2.500 cuộc tính thêm theo từng cuộc hoàn thành.
