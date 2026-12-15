# Trạm 2 · Đếm cái gì (ô 2)

Cách làm: [docs/04](../docs/04-tram-2-dem-cai-gi.md). Giữ nguyên các tiêu đề `##`, cột đầu của bảng và chữ trước dấu `:`.

## Chấm hai trục

Theo thực tế hôm nay, không theo kế hoạch.

| Trục | Mức (Thấp / Trung bình / Cao) | Bằng chứng (eval Day 21, log, …) |
|---|---|---|
| Attribution: đo được việc xong là nhờ AI không? | Trung bình | Ở mức một cuộc hội thoại thì đo được: log Zalo OA / fanpage ghi rõ cuộc nào có sự kiện "chuyển người", cuộc nào trợ lý trả lời xong (đề bài A: 70% containment, đo bằng eval và chạy thử). Ở mức doanh thu thì không đo được: 180 lịch học thử đặt qua trợ lý, nhưng phụ huynh đăng ký khóa còn vì giáo viên, buổi học thử, lời giới thiệu, nên không tách được phần công của trợ lý |
| Autonomy: AI tự làm từ đầu tới cuối, hay cần người? | Trung bình | 70% cuộc (2.100/3.000) trợ lý tự làm từ đầu đến cuối; 30% (900 cuộc) vẫn phải chuyển tư vấn viên. Chốt đăng ký và thu tiền vẫn là người |

## Hai sản phẩm thật để so

Mở link, tự xem trang giá, rồi mới ghi. Ngày tra ghi dạng dd/mm/yyyy.

| Sản phẩm | Làm việc gì giống bạn | Đơn vị đếm | Giá | Link trang giá | Ngày tra |
|---|---|---|---|---|---|
| Intercom Fin AI Agent | Trợ lý AI trả lời tin nhắn khách hàng, ca khó chuyển cho nhân viên | Outcome: khách xác nhận đã xong, hoặc không hỏi thêm sau câu trả lời của Fin, hoặc Fin hoàn thành một quy trình. Khách đòi gặp người thì không tính; tối đa 1 outcome mỗi hội thoại | 0,99 USD / outcome (≈ 25.740đ ở tỷ giá 26.000); dùng với helpdesk khác: tối thiểu 49 USD/tháng, gồm 50 outcome | https://fin.ai/pricing | 15/12/2026 |
| Tidio Lyro AI Agent | Chatbot AI trả lời khách trên website và mạng xã hội, nhân viên nhận phần còn lại | Hạn mức hội thoại mỗi tháng (AI và người dùng chung một hạn mức); một hội thoại được tính khi Lyro hoặc nhân viên trả lời ít nhất một tin, bất kể bao nhiêu tin | Starter 33 USD/tháng (trả theo năm) cho 50 hội thoại; Growth từ 63 USD/tháng cho 100 hội thoại; hạn mức chọn từ 50 đến 1.000 | https://www.tidio.com/pricing/ | 15/12/2026 |

## Decision Note (3 câu)

1. Đơn vị chọn: Usage, đếm theo job hoàn thành: một cuộc hội thoại tư vấn trợ lý trả lời xong, không chuyển tư vấn viên và khách không nhắn xin gặp người trong 24 giờ (khoảng 2.100 job/tháng ở một trung tâm cỡ vừa).
2. Attribution và autonomy, bằng chứng: Cả hai ở mức trung bình. Log hội thoại chứng minh được cuộc nào trợ lý tự xử lý xong (containment 70% theo eval và chạy thử của đề bài A), nhưng không chứng minh được phụ huynh đăng ký khóa là nhờ trợ lý, và 30% cuộc vẫn cần người.
3. Lệch khỏi gợi ý của ma trận, lý do thị trường: Không lệch. Ma trận gợi ý usage hoặc hybrid cho ô trung bình × trung bình; tôi cố ý không lên outcome theo lịch học thử hay theo đăng ký (thứ chủ trung tâm muốn nhất) vì sẽ cãi nhau ngay câu "phụ huynh đăng ký vì giáo viên chứ đâu phải vì chatbot". Thị trường cũng đã quen trả theo hội thoại: Intercom chỉ thu tiền cuộc AI xử lý xong, Tidio bán theo hạn mức hội thoại. Tôi lấy cách "chỉ trả cuộc xong" của Intercom để khách không phải trả cho 900 cuộc chuyển người, nhưng đặt giá theo lương tư vấn viên Việt Nam chứ không theo mức 0,99 USD.

## Nếu chọn hybrid

- Phần nền cố định mua được: Không chọn hybrid. Chi phí của tôi tăng gần theo số cuộc (API, QA), nên khách dùng gấp 10 lần thì trả gấp 10 lần và tôi không gánh phần đó; nếu sau 3 tháng chủ trung tâm cần một khoản cố định để dễ lập ngân sách, tôi sẽ xét thêm gói nền.
