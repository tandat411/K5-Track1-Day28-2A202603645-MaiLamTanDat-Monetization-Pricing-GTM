# Trạm 1 · Ai trả tiền (ô 1)

Cách làm: [docs/03](../docs/03-tram-1-ai-tra-tien.md). Giữ nguyên các tiêu đề `##`, cột đầu của mỗi bảng và chữ trước dấu `:`.

## Hai câu định vị

| Kiểu | Câu định vị | Túi tiền (phần mềm / nhân sự / vận hành) | Ai duyệt chi | Khách đem bạn ra so với |
|---|---|---|---|---|
| Câu A · công cụ, nền tảng | Nền tảng chatbot AI tự động hóa chăm sóc khách hàng trên Zalo OA và fanpage cho trung tâm tiếng Anh. | Phần mềm | Quản lý marketing hoặc IT của trung tâm | Các phần mềm chatbot kịch bản giá vài trăm nghìn đến 1–2 triệu/tháng |
| Câu B · nhận một phần việc đang có người làm | Trợ lý trực tin nhắn tư vấn buổi tối và cuối tuần cho trung tâm tiếng Anh, tự trả lời học phí, lịch học, đặt lịch học thử và chuyển ca khó cho tư vấn viên. | Nhân sự | Chủ trung tâm hoặc Giám đốc điều hành | Tiền lương 2 tư vấn viên trực ca tối và cuối tuần (18.000.000đ/tháng) |

## Câu được chọn

- Chọn: B
- Lý do theo túi tiền: Định vị theo túi nhân sự giúp chủ trung tâm so sánh trực tiếp chi phí sản phẩm với khoản 18.000.000đ/tháng đang trả cho 2 tư vấn viên ca tối và cuối tuần. Ngân sách phần mềm ở trung tâm cỡ vừa thường rất nhỏ, nếu bị xếp vào nhóm phần mềm chatbot giá rẻ thì rất khó bán ở mức giá trên 10 triệu/tháng.

## Lần ngược 4 bước

Cho câu đã chọn.

| Bước | Câu trả lời |
|---|---|
| 1. Việc nào | Trả lời tin nhắn tư vấn (học phí, lịch khai giảng, kiểm tra trình độ, đặt lịch học thử) trên Zalo OA và fanpage, đặc biệt khung 18h–23h và cuối tuần. |
| 2. Hôm nay ai làm | 2 tư vấn viên trực ca tối và cuối tuần của trung tâm. |
| 3. Đang tốn bao nhiêu (tiền, giờ công, khách mất) | Trung tâm đang trả 18.000.000đ/tháng (2 người × 9.000.000đ/người) để xử lý khoảng 3.000 cuộc hội thoại/tháng (45% rơi vào buổi tối và cuối tuần); nếu trả lời chậm buổi tối thì dễ mất phụ huynh hỏi học thử. |
| 4. Ai duyệt khoản đó | Chủ trung tâm (hoặc Giám đốc điều hành kiêm duyệt chi lương nhân sự). |

## Phạm vi: nói thật

| Việc người đang làm | Sản phẩm nhận / Vẫn để người | Ghi chú |
|---|---|---|
| Trả lời câu hỏi lặp lại về học phí, lịch khai giảng, địa điểm học | Sản phẩm nhận | Dữ liệu chuẩn hóa sẵn, AI trả lời ngay trong vài giây |
| Hướng dẫn kiểm tra trình độ đầu vào và đặt lịch học thử trên lịch trống | Sản phẩm nhận | Chốt khung giờ và gửi xác nhận tự động qua Zalo OA / fanpage |
| Tư vấn lộ trình cá nhân hóa cho ca đặc biệt, xử lý khiếu nại hoặc phụ huynh muốn gặp người | Vẫn để người | Chuyển ngay cho tư vấn viên của trung tâm kèm tóm tắt nội dung đã hỏi |
| Gọi điện nhắc lịch và chốt đóng học phí sau buổi học thử | Vẫn để người | Cần sự tin tưởng và thương lượng trực tiếp của tư vấn viên |

## Định nghĩa một job

- Một job là: Một cuộc hội thoại tư vấn trên Zalo OA hoặc fanpage được trợ lý AI trả lời đủ thông tin (học phí, lịch học, kiểm tra trình độ hoặc đặt lịch học thử) và kết thúc mà không cần chuyển cho tư vấn viên (sau câu trả lời cuối của AI, phụ huynh không hỏi tiếp hoặc không yêu cầu gặp người trong vòng 24 giờ).

| Phép kiểm | Trả lời |
|---|---|
| Khách có coi đó là giá trị không (không phải "một lần gọi API")? | Có. Mỗi cuộc hội thoại hoàn thành đồng nghĩa một phụ huynh đã được tư vấn xong mà nhân viên không phải đụng tay vào. |
| Đếm tự động được không? Đếm bằng gì? | Có. Hệ thống đếm tự động qua trạng thái kết thúc hội thoại trong log Zalo OA / fanpage: có nhãn AI phản hồi và không có sự kiện chuyển sang nhân viên (`handoff`). |
| Viết thành câu chặt được không? | Có. Quy tắc đếm rõ ràng: tính 1 job khi cuộc hội thoại kết thúc sau 24 giờ từ tin nhắn cuối mà không phát sinh sự kiện chuyển người. |
