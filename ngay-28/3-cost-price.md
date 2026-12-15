# Trạm 3 · Chi phí và giá (ô 2, phần số)

Cách làm: [docs/05](../docs/05-tram-3-chi-phi-va-gia.md). Mọi số chép từ [`3-cost-price.xlsx`](3-cost-price.xlsx), tab `cost` và `price`. Chạy `python3 scripts/tom_tat.py` (Windows: `py scripts/tom_tat.py`) để in số. Giữ nguyên chữ ở cột "Con số" để script đối chiếu được.

## Sáu con số

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí mỗi job (chia cho job hoàn thành) | 1.821 đ / job | cost, B40 |
| Giá sàn (3 ×) | 5.462 đ / job | price, B23 (mỗi job) hoặc B24 (mỗi đơn vị tính tiền) |
| Giá trần (cách bạn chọn) | 6.000 đ / job (theo nhân công: 12.600.000 đ / tháng) | price, B29 (một tháng) hoặc B30 (mỗi đơn vị tính tiền) |
| Giá bán đề xuất | 5.800 đ / job hoàn thành | price, B6 |
| Biên lãi gộp | 68,6% | price, B21 |
| Ngưỡng sống còn | 54,9% containment | price, B34 |
| Eval hiện tại | 70% containment | price, B33 |

## Số đi kèm

| Con số | Giá trị | Ở đâu trong file |
|---|---|---|
| Chi phí AI một job, không cache (USD) | 0,0500 USD | cost, B19 |
| Chi phí AI một job, có cache (USD) | 0,0258 USD | cost, B20 |
| Cache tiết kiệm | 48,4% | cost, B21 |
| Tổng chi phí một tháng | 3.823.392 đ | cost, B38 |
| Chi phí mỗi job thử | 1.274 đ | cost, B39 |

Tổng một tháng gồm đủ 4 lớp: API 2.012.400 đ (tính trên 3.000 job thử, vì cuộc chuyển người vẫn tốn tiền mô hình) · retry 160.992 đ (8%) · hạ tầng 1.200.000 đ · HITL QA nội bộ 450.000 đ. Nếu chia nhầm cho job thử thì chi phí mỗi job thấp hơn thực tế 30%.

## Biến thể HITL

- Chọn: A
- Lý do (một câu): Ca khó do tư vấn viên của trung tâm xử lý như đề bài A, còn tôi chỉ thu tiền job hoàn thành nên không thu đồng nào trên 900 cuộc chuyển người, vì vậy phần chuyển người (5.400.000 đ/tháng nếu tôi nhận) không nằm trong chi phí của tôi; chỉ QA nội bộ 5% hội thoại là của tôi. Nếu chọn B, tổng chi phí lên 9.223.392 đ, chi phí mỗi job 4.392 đ và giá sàn khoảng 13.177 đ, cao hơn giá trần 6.000 đ: không bán được.

## Giá trần: chọn cách nào

- Lý do chọn: Theo nhân công ra 9,0–12,6 triệu/tháng (50–70% của 2 tư vấn viên × 9 triệu); theo giá trị ra 32,4–81 triệu/tháng (10–25% của 180 lịch học thử × 30% × 6 triệu = 324 triệu), chênh khoảng 6 lần. Tôi chọn theo nhân công vì chủ trung tâm tự kiểm được ngay bằng bảng lương ca tối, còn 324 triệu giá trị đăng ký thì không chứng minh được là nhờ trợ lý (attribution thấp, xem Trạm 2). Trần 12,6 triệu ÷ 2.100 job = 6.000 đ/job.
- Giá bán 5.800 đ/job nằm giữa sàn 5.462 đ và trần 6.000 đ: 2.100 job = 12.180.000 đ/tháng, bằng 68% quỹ lương ca tối, trung tâm vẫn tiết kiệm 5,8 triệu/tháng. Hành lang chỉ rộng 538 đ, nên đây là con số tôi sẽ kiểm đầu tiên khi phỏng vấn chủ trung tâm.

## Ngưỡng sống còn

- Một câu: Ở giá 5.800 đ/job, containment phải đạt tối thiểu 54,9% thì biên lãi gộp mới còn 60% (giải: 3.823.392 đ ÷ (5.800 × 3.000 × 40%)), eval hiện tại 70% nên đang dư 15,1 điểm; nếu containment tụt dưới ngưỡng, tôi tăng containment trước (bổ sung câu hỏi thường gặp, cập nhật bảng học phí và lịch học vào prompt) chứ không đổi sang biến thể B, vì B làm giá sàn vượt trần.
