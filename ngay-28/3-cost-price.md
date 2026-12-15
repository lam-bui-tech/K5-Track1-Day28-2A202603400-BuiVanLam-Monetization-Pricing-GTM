# Trạm 3 · Chi phí và giá (ô 2, phần số)

Cách làm: [docs/05](../docs/05-tram-3-chi-phi-va-gia.md). Mọi số chép từ [`3-cost-price.xlsx`](3-cost-price.xlsx), tab `cost` và `price`. Chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để in số. Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

## Sáu con số

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi job (chia cho job hoàn thành) | 1.837đ | cost, B40 |
| Giá sàn (3 ×) | 11.571.264đ/tháng (5.510đ/job) | price, B23 (mỗi job) hoặc B24 (mỗi đơn vị tính tiền) |
| Giá trần (cách bạn chọn) | 18.000.000đ/tháng | price, B29 (một tháng) hoặc B30 (mỗi đơn vị tính tiền) |
| Giá bán đề xuất | 13.500.000đ/tháng | price, B6 |
| Biên lãi gộp | 71,4% | price, B21 |
| Ngưỡng sống còn | 23,8% | price, B34 |
| Eval hiện tại | 70,0% | price, B33 |

## Số đi kèm

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí AI một job, không cache (USD) | 0,0500 USD (1.300đ) | cost, B19 |
| Chi phí AI một job, có cache (USD) | 0,0262 USD (681đ) | cost, B20 |
| Cache tiết kiệm | 619đ (47,6%) | cost, B21 |
| Tổng chi phí một tháng | 3.857.088đ | cost, B38 |
| Chi phí mỗi job thử | 1.286đ | cost, B39 |

## Biến thể HITL

- Chọn: A
- Lý do (một câu): Tư vấn viên của trung tâm tự xử lý 900 cuộc chuyển người nên chi phí ca chuyển không nằm trong chi phí vận hành của startup.

## Giá trần: chọn cách nào

- Lý do chọn: Theo nhân công thay thế là 18.000.000đ/tháng (2 tư vấn viên ca tối), theo giá trị lịch học thử là 324.000.000đ/tháng (chênh 18 lần); chọn 18.000.000đ/tháng vì Giám đốc trung tâm dễ tự kiểm và so sánh trực tiếp với bảng lương hiện tại.

## Ngưỡng sống còn

- Một câu: Ngưỡng sống còn để giữ biên lãi gộp 60% là 23,8% containment, eval hiện tại đạt 70,0% (dư 46,2 điểm phần trăm — rất an toàn).
