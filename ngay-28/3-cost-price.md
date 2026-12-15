# Trạm 3 · Chi phí và giá (ô 2, phần số)

Cách làm: [docs/05](../docs/05-tram-3-chi-phi-va-gia.md). Mọi số chép từ [`3-cost-price.xlsx`](3-cost-price.xlsx), tab `cost` và `price`.

## Sáu con số

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi job (chia cho job hoàn thành) | 1.821 đ | cost, B40 |
| Giá sàn (3 ×) | 5.462 đ | price, B23 (mỗi job) hoặc B24 (mỗi đơn vị tính tiền) |
| Giá trần (cách bạn chọn) | 6.000 đ / đơn vị (12.600.000 đ / tháng) | price, B29 (một tháng) hoặc B30 (mỗi đơn vị tính tiền) |
| Giá bán đề xuất | 5.800 đ | price, B6 |
| Biên lãi gộp | 68,6% | price, B21 |
| Ngưỡng sống còn | 54,9% | price, B34 |
| Eval hiện tại | 70,0% | price, B33 |

## Số đi kèm

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí AI một job, không cache (USD) | 0,0500 USD | cost, B19 |
| Chi phí AI một job, có cache (USD) | 0,0258 USD | cost, B20 |
| Cache tiết kiệm | 48,4% | cost, B21 |
| Tổng chi phí một tháng | 3.823.392 đ | cost, B38 |
| Chi phí mỗi job thử | 1.274 đ | cost, B39 |

## Biến thể HITL

- Chọn: A
- Lý do (một câu): Trung tâm giữ đội tư vấn viên sẵn có để xử lý 900 ca chuyển người, chúng tôi chỉ tính phần đọc kiểm tra chất lượng nội bộ (450.000đ/tháng) vào chi phí; vì nếu tự nhận phần chuyển người sẽ tốn thêm 5.400.000đ/tháng, đẩy chi phí mỗi job lên 4.392đ và giá sàn vượt xa mức lương tư vấn viên của trung tâm.

## Giá trần: chọn cách nào

- Lý do chọn: Trần theo nhân công là 9,0–12,6 triệu/tháng (50–70% của 18 triệu lương 2 tư vấn viên ca tối), còn trần theo giá trị là 32,4–81,0 triệu/tháng (10–25% của 324 triệu học phí tiềm năng); chúng tôi chọn trần theo nhân công (12.600.000đ/tháng, tức 6.000đ/hội thoại) vì chủ trung tâm tự đối chiếu được ngay với bảng lương hiện tại mà không tranh cãi về việc học viên đóng tiền là nhờ chatbot hay nhờ quảng cáo.

## Ngưỡng sống còn

- Một câu: Ngưỡng sống còn của containment là 54,9% để giữ biên lãi gộp 60% ở mức giá 5.800đ/hội thoại, còn kết quả eval hiện tại đạt 70,0% (đang dư an toàn 15,1 điểm phần trăm).
