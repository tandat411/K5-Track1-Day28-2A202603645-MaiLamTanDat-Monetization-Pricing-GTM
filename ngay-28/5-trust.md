# Trạm 5 · Vì sao họ tin (ô 4)

Cách làm: [docs/07](../docs/07-tram-5-vi-sao-ho-tin.md). Giữ nguyên các tiêu đề và cột đầu của bảng.

## Ba câu người duyệt mua luôn hỏi

### 1. AI có bịa không, nói sai với khách thì sao?

Trợ lý chỉ được phép trả lời học phí, lịch khai giảng và chính sách ưu đãi từ bảng dữ liệu đã được trung tâm duyệt sẵn và đưa vào phần prompt cố định (4.000 token cache). Khi phụ huynh hỏi ngoài phạm vi tài liệu, hỏi lộ trình học cá nhân hóa phức tạp hoặc tỏ ý muốn gặp người, hệ thống tự động chuyển ngay cuộc hội thoại sang tư vấn viên của trung tâm (chiếm 30% tổng số cuộc). Ngoài ra, đội ngũ kỹ thuật đọc kiểm tra ngẫu nhiên 5% tổng số hội thoại mỗi tháng để phát hiện câu trả lời lệch chuẩn và cập nhật lại hướng dẫn; trung tâm luôn có nút tắt trợ lý ngay lập tức trên Zalo OA / fanpage khi có sự cố.

### 2. Dữ liệu có bị dùng để huấn luyện mô hình không?

Không. Toàn bộ lịch sử tin nhắn trên Zalo OA, fanpage, số điện thoại và thông tin học thử của phụ huynh chỉ dùng để phục vụ hội thoại của chính trung tâm đó và lưu nhật ký đối soát số cuộc hoàn thành. Chúng tôi gọi API mô hình ở chế độ thương mại (không bật chia sẻ dữ liệu để huấn luyện lại mô hình chung), đồng thời xóa hoặc ẩn thông tin cá nhân khỏi các mẫu đọc kiểm tra chất lượng nội bộ.

### 3. Công ty bạn ngừng hoạt động thì dữ liệu ở đâu, lấy lại thế nào?

Toàn bộ lịch sử hội thoại gốc vẫn nằm trực tiếp trên Zalo OA và fanpage thuộc quyền sở hữu của trung tâm, không bị khóa trong hệ thống của chúng tôi. Bảng dữ liệu học phí, lịch học và danh sách lịch học thử đã đặt được đồng bộ định kỳ theo ngày về tệp sao lưu (CSV/Excel) trên Google Drive hoặc máy chủ của trung tâm; nếu ngừng hợp tác, trung tâm nhận toàn bộ bản xuất dữ liệu trong vòng 7 ngày và ngắt kết nối chatbot chỉ bằng một thao tác thu hồi quyền truy cập trên Zalo OA / fanpage.

## Bộ bằng chứng

| Tài sản | Trả lời câu gì | Nguồn trong khóa | Trạng thái | Nội dung cụ thể, hoặc người làm + deadline |
|---|---|---|---|---|
| Báo cáo eval | Đúng bao nhiêu %, ca nào chuyển người | Day 21 | Đã có | Kết quả eval và chạy thử ghi nhận tỷ lệ AI tự xử lý xong đạt 70% (2.100/3.000 cuộc/tháng); 30% ca khó hoặc yêu cầu gặp người được chuyển cho tư vấn viên. |
| Rủi ro và trách nhiệm | Ai chịu khi sai, quyền dừng ở đâu | Day 22 | Chưa có | Mai Lâm Tấn Đạt · 22/12/2026 (lập văn bản quy định giới hạn trách nhiệm khi sai học phí/lịch học và quyền ngắt khẩn cấp của chủ trung tâm). |
| Chuỗi cổng, luật dừng | Sai thì rút lại thế nào | Day 23 | Chưa có | Mai Lâm Tấn Đạt · 24/12/2026 (thiết lập ngưỡng lỗi tự động ngắt bot và quy trình bàn giao 100% về tư vấn viên). |
| Kinh tế đơn vị | Bạn có sống đủ lâu để phục vụ tôi không | Day 24, Trạm 3 hôm nay | Đã có | Bảng tính ở `3-cost-price.xlsx` và `3-cost-price.md`: chi phí 1.821đ/job hoàn thành, biên lãi gộp 68,6%, ngưỡng sống còn containment 54,9%. |
| Operating dashboard | Bạn có biết mình đang tốt hay xấu không | Day 27 | Chưa có | Mai Lâm Tấn Đạt · 27/12/2026 (dựng dashboard theo dõi containment theo tuần, chi phí API thực tế và cảnh báo tụt ngưỡng). |
| Báo cáo cho người giữ tiền | Họ thấy giá trị bằng ngôn ngữ của họ | Hôm nay | Đã có | Mẫu báo cáo tháng gồm 4 con số quy về lịch học thử, giờ công và tiền tiết kiệm so với ca tối ở bảng bên dưới. |

## Báo cáo tháng gửi người giữ tiền

| Con số | Giá trị mẫu một tháng | Vì sao người giữ tiền quan tâm |
|---|---|---|
| Số cuộc hội thoại AI tự trả lời xong | 2.100 cuộc (70% tổng 3.000 cuộc) | Cho thấy phần việc trực tin nhắn đã được xử lý gọn mà không cần trả thêm lương làm thêm giờ |
| Số lịch học thử đặt được qua trợ lý | 180 lịch (45% rơi vào 18h–23h và cuối tuần) | Gắn trực tiếp với đầu vào doanh thu tuyển sinh mới của trung tâm |
| Chi phí trung tâm tiết kiệm được so với 2 tư vấn viên ca tối | 5.820.000đ/tháng (trả 12.180.000đ thay vì 18.000.000đ) | Chứng minh ngay bằng tiền mặt giữ lại mỗi tháng trên bảng chi phí nhân sự |
| Số giờ công trực tin nhắn ban đêm được giải phóng | Khoảng 175 giờ/tháng (2.100 cuộc × 5 phút) | Tư vấn viên tập trung gọi chốt học phí sau học thử thay vì ngồi trả lời các câu lặp lại |
