# Trạm 1 · Ai trả tiền (ô 1)

Cách làm: [docs/03](../docs/03-tram-1-ai-tra-tien.md). Giữ nguyên các tiêu đề `##`, cột đầu của mỗi bảng và chữ trước dấu `:` để script kiểm được.

## Hai câu định vị

| Kiểu | Câu định vị | Túi tiền (phần mềm / nhân sự / vận hành) | Ai duyệt chi | Khách đem bạn ra so với |
|---|---|---|---|---|
| Câu A · công cụ, nền tảng | Nền tảng chatbot AI trả lời tin nhắn tư vấn trên Zalo OA và fanpage cho trung tâm tiếng Anh. | Phần mềm (ngân sách marketing / công cụ) | Trưởng phòng marketing hoặc quản lý vận hành | Các công cụ chatbot Zalo / Messenger tự dựng kịch bản giá vài trăm nghìn đồng một tháng, và ChatGPT 20 USD |
| Câu B · nhận một phần việc đang có người làm | Tư vấn viên trực tin nhắn buổi tối và cuối tuần trên Zalo OA và fanpage: trả lời học phí, lịch khai giảng, kiểm tra trình độ và đặt lịch học thử thay cho ca tối. | Nhân sự (quỹ lương ca tối và cuối tuần) | Giám đốc / chủ trung tâm (người ký bảng lương) | 2 tư vấn viên ca tối: 2 × 9.000.000đ = 18.000.000đ / tháng |

## Câu được chọn

- Chọn: B
- Lý do theo túi tiền: Túi nhân sự đang chi sẵn 18.000.000đ/tháng cho 2 tư vấn viên ca tối, và người ký khoản này là chủ trung tâm, nên họ sẽ so tôi với một bảng lương có thật chứ không so với một phần mềm. Nếu bán theo câu A, tôi rơi vào túi phần mềm và bị so với chatbot kịch bản vài trăm nghìn đồng, nên giá trần bị kéo xuống gần mức đó dù sản phẩm làm được nhiều hơn. Khoản trong túi nhân sự còn dễ chi hơn vì không phải xin ngân sách mới: trung tâm chỉ chuyển một phần quỹ lương ca tối sang trả cho tôi.

## Lần ngược 4 bước

Cho câu đã chọn.

| Bước | Câu trả lời |
|---|---|
| 1. Việc nào | Trả lời tin nhắn tư vấn (học phí, lịch khai giảng, kiểm tra trình độ, đặt lịch học thử) trên Zalo OA và fanpage, nhất là lúc 18h–23h và cuối tuần |
| 2. Hôm nay ai làm | 2 tư vấn viên trực ca tối và cuối tuần |
| 3. Đang tốn bao nhiêu (tiền, giờ công, khách mất) | Lương 2 × 9.000.000đ = 18.000.000đ/tháng. Giờ cao điểm này chiếm 45% × 3.000 = 1.350 cuộc hội thoại mỗi tháng. Tin nhắn trả lời chậm thì mất lịch học thử, mà mỗi lịch học thử đáng 30% × 6.000.000đ = 1.800.000đ doanh thu kỳ vọng |
| 4. Ai duyệt khoản đó | Giám đốc / chủ trung tâm, người ký quỹ lương và quyết định có giữ ca tối hay không |

## Phạm vi: nói thật

Liệt kê việc người đang làm. Cột 2 ghi đúng một trong hai: `Sản phẩm nhận` hoặc `Vẫn để người`.

| Việc người đang làm | Sản phẩm nhận / Vẫn để người | Ghi chú |
|---|---|---|
| Trả lời học phí, ưu đãi đang chạy, lịch khai giảng | Sản phẩm nhận | Lấy từ bảng học phí và lịch học trung tâm cập nhật (phần cache được trong prompt) |
| Gửi bài kiểm tra trình độ, đặt lịch kiểm tra | Sản phẩm nhận | Chỉ gửi link bài test và đặt giờ; không tự chấm hay tư vấn lộ trình |
| Đặt lịch học thử | Sản phẩm nhận | Đề: 180 lịch học thử mỗi tháng qua trợ lý |
| Ca khó: phàn nàn, xin giảm học phí ngoài chính sách, lộ trình riêng cho học viên đặc biệt | Vẫn để người | Khoảng 30% số cuộc (900 cuộc/tháng) chuyển cho tư vấn viên của trung tâm |
| Ca chuyển người rơi vào buổi tối và cuối tuần | Vẫn để người | Khoảng 30% × 1.350 ≈ 405 cuộc/tháng. Trợ lý báo phụ huynh "tư vấn viên sẽ trả lời trước 9h sáng mai", ghi sẵn tóm tắt câu hỏi; trung tâm giữ 1 người trực (thay vì 2) hoặc trả lời đầu ca sáng. Vì vậy sản phẩm không thay hết 18 triệu lương ca tối, và giá trần chỉ lấy tối đa 70% |
| Phụ huynh muốn nói chuyện với người | Vẫn để người | Trợ lý chuyển ngay, không giữ khách lại |
| Chốt đăng ký, thu học phí, ký cam kết | Vẫn để người | Giao dịch tiền và cam kết vẫn do trung tâm làm |
| Gọi điện chăm sóc sau buổi học thử | Vẫn để người | Ngoài phạm vi kênh tin nhắn |

## Định nghĩa một job

- Một job là: một cuộc hội thoại tư vấn mà trợ lý trả lời xong, không chuyển tư vấn viên, và khách không nhắn lại xin gặp người trong 24 giờ sau câu trả lời cuối.

| Phép kiểm | Trả lời |
|---|---|
| Khách có coi đó là giá trị không (không phải "một lần gọi API")? | Có. Mỗi job là một phụ huynh được trả lời xong mà tư vấn viên không phải động tay, đúng phần việc chủ trung tâm đang trả lương. Một job gồm khoảng 8 lượt gọi mô hình, nên job không phải là một lần gọi API |
| Đếm tự động được không? Đếm bằng gì? | Được, đếm bằng log hội thoại trên Zalo OA và fanpage: cuộc nào có sự kiện "chuyển người" thì không tính; cuộc nào không có sự kiện đó và không có tin nhắn xin gặp người trong 24 giờ thì tính 1 job. Trong đề: 3.000 cuộc × 70% = 2.100 job/tháng |
| Viết thành câu chặt được không? | Được: "Sau câu trả lời cuối của trợ lý, khách không bị chuyển sang người và không nhắn xin gặp người trong 24 giờ." |
