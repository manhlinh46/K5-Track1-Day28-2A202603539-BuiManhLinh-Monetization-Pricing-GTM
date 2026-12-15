# Trạm 5 · Vì sao họ tin (ô 4)

Cách làm: [docs/07](../docs/07-tram-5-vi-sao-ho-tin.md). Giữ nguyên các tiêu đề và cột đầu của bảng.

## Ba câu người duyệt mua luôn hỏi

### 1. AI có bịa không, nói sai với khách thì sao?

Trợ lý chỉ trả lời học phí, ưu đãi, lịch khai giảng và lịch học thử từ bảng do trung tâm cung cấp và duyệt trước khi bật; bảng này nằm cố định trong hướng dẫn của mô hình. Câu nào ngoài bảng (giảm giá riêng, cam kết đầu ra, lộ trình cho học viên đặc biệt) hoặc khi phụ huynh xin gặp người, trợ lý không tự trả lời mà nói "để tư vấn viên xác nhận" và chuyển ngay trong cùng khung chat. Mọi câu trả lời đều có log; mỗi tháng chúng tôi đọc lại 5% số cuộc (150 cuộc) cộng toàn bộ các cuộc có từ khoá phàn nàn. Nếu trợ lý nói sai so với bảng đã duyệt: tư vấn viên gửi đính chính cho phụ huynh trong 24 giờ, chúng tôi không tính tiền cuộc đó và ghi lỗi vào báo cáo tháng; nếu sai vì trung tâm chưa cập nhật bảng giá thì trách nhiệm cập nhật là của trung tâm. Khoảng trống nói thật: eval hiện chỉ đo containment (70%), chưa đo riêng tỷ lệ trả lời sai giá hoặc sai lịch; con số này sẽ có sau tháng chạy thử đầu tiên.

### 2. Dữ liệu có bị dùng để huấn luyện mô hình không?

Dữ liệu của sản phẩm là tin nhắn tư vấn trên Zalo OA và fanpage: tên hiển thị và số điện thoại phụ huynh (nếu họ để lại), tên, tuổi và trình độ của con, lịch học thử đã đặt. Chúng tôi không dùng các tin nhắn này để huấn luyện mô hình nào, không bán và không chia sẻ cho trung tâm khác. Mô hình được gọi qua API thương mại; chúng tôi chỉ chọn nhà cung cấp có điều khoản hợp đồng cam kết không dùng dữ liệu API để huấn luyện, và sẽ đính kèm điều khoản đó vào hồ sơ. Log lưu 90 ngày để QA và xử lý khiếu nại rồi xoá; khi QA đọc mẫu, số điện thoại được che. Khoảng trống: chưa có văn bản xử lý dữ liệu cá nhân ký với trung tâm theo quy định bảo vệ dữ liệu cá nhân của Việt Nam (Nghị định 13/2023/NĐ-CP); đây là việc phải xong trước khi chạy thử.

### 3. Công ty bạn ngừng hoạt động thì dữ liệu ở đâu, lấy lại thế nào?

Hội thoại gốc không nằm ở chỗ chúng tôi mà nằm trong Zalo OA và fanpage của trung tâm, tài khoản do trung tâm sở hữu; trợ lý chỉ kết nối qua quyền truy cập trung tâm cấp và trung tâm rút quyền được bất cứ lúc nào. Bảng học phí và kịch bản tư vấn cũng là của trung tâm. Log và báo cáo phía chúng tôi trung tâm tải được bất cứ lúc nào dưới dạng file CSV. Nếu ngừng hoạt động, hợp đồng ghi: báo trước 30 ngày, gửi file xuất toàn bộ log và báo cáo, rồi xoá dữ liệu trong 30 ngày kèm biên bản xác nhận xoá. Khi trợ lý tắt, tin nhắn tự quay về tư vấn viên như trước: trung tâm không mất kênh, không mất khách đang nhắn.

## Bộ bằng chứng

Cột "Trạng thái" ghi `Đã có` hoặc `Chưa có`. Đã có: ghi nội dung cụ thể. Chưa có: ghi người làm và deadline (dd/mm/yyyy). Không ô nào trống.

| Tài sản | Trả lời câu gì | Nguồn trong khóa | Trạng thái | Nội dung cụ thể, hoặc người làm + deadline |
|---|---|---|---|---|
| Báo cáo eval | Đúng bao nhiêu %, ca nào chuyển người | Day 21 | Chưa có | Mới có con số containment 70% từ eval và chạy thử của đề bài A, chưa có báo cáo liệt kê loại ca chuyển người và tỷ lệ trả lời sai giá. Người làm: Founder (Bùi Mạnh Linh) · deadline 31/12/2026 |
| Rủi ro và trách nhiệm | Ai chịu khi sai, quyền dừng ở đâu | Day 22 | Chưa có | Bảng rủi ro (sai giá, hứa ngoài chính sách, lộ dữ liệu phụ huynh), ai chịu, chủ trung tâm có nút tắt trợ lý bất cứ lúc nào. Người làm: Founder (Bùi Mạnh Linh) · deadline 31/12/2026 |
| Chuỗi cổng, luật dừng | Sai thì rút lại thế nào | Day 23 | Chưa có | Cổng bật cho từng trung tâm: trung tâm duyệt bảng học phí → chạy bóng 1 tuần (trợ lý soạn, người gửi) → bật tự trả lời; luật dừng: containment tuần dưới 54,9% hoặc 1 lỗi sai giá bị khiếu nại thì về chế độ người duyệt. Người làm: Founder (Bùi Mạnh Linh) · deadline 15/01/2027 |
| Kinh tế đơn vị | Bạn có sống đủ lâu để phục vụ tôi không | Day 24, Trạm 3 hôm nay | Đã có | `3-cost-price.xlsx`: chi phí mỗi job 1.821 đ, giá 5.800 đ, biên lãi gộp 68,6%, ngưỡng sống còn containment 54,9% so với eval 70%; ngân sách CAC gấp 4,0 lần chi phí bán |
| Operating dashboard | Bạn có biết mình đang tốt hay xấu không | Day 27 | Chưa có | Dashboard theo tuần cho từng trung tâm: containment, số job, số ca chuyển người, lỗi QA, đèn vàng dưới 65% và đỏ dưới 54,9%. Người làm: Founder (Bùi Mạnh Linh) · deadline 15/01/2027, trước khi hết tháng 1 chạy thử |
| Báo cáo cho người giữ tiền | Họ thấy giá trị bằng ngôn ngữ của họ | Hôm nay | Đã có | Bản mẫu 4 con số ở mục dưới (cuộc xử lý xong và tiền phải trả, tin nhắn ngoài giờ được trả lời, lịch học thử, so với lương ca tối); số thật gửi lần đầu cuối tháng 1 chạy thử |

## Báo cáo tháng gửi người giữ tiền

Người giữ tiền là chủ trung tâm. Giá trị mẫu là một trung tâm cỡ vừa theo đề bài A.

| Con số | Giá trị mẫu một tháng | Vì sao người giữ tiền quan tâm |
|---|---|---|
| Cuộc trợ lý xử lý xong (job tính tiền) và tiền phải trả | 2.100 cuộc × 5.800 đ = 12.180.000 đ | Hoá đơn khớp đúng với việc đã làm, đối chiếu được từng cuộc trong Zalo OA; 900 cuộc chuyển người không tính tiền |
| Tin nhắn tối và cuối tuần được trả lời ngay | 1.350 cuộc (45% tổng số cuộc) | Đây là giờ trung tâm đang trả 18 triệu cho ca tối và là lúc phụ huynh dễ nhắn sang trung tâm khác nhất |
| Lịch học thử đặt qua trợ lý | 180 lịch → kỳ vọng 54 đăng ký × 6.000.000 đ = 324.000.000 đ học phí | Nói bằng tiền học phí, thứ chủ trung tâm theo dõi hằng tháng (ghi rõ là kỳ vọng, không nhận hết công cho trợ lý) |
| So với ca tối | 12.180.000 đ so với 18.000.000 đ lương 2 tư vấn viên: tiết kiệm 5.820.000 đ | Đặt cạnh bảng lương, đúng túi tiền chủ trung tâm đang chi |
