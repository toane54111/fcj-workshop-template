---
title: "Worklog Tuần 12"
date: 2026-12-19
weight: 12
chapter: false
pre: " <b> 1.12. </b> "
---

### Mục tiêu tuần 12

Tôi kiểm tra lại các số liệu dùng trong bài viết về ONNX trên Lambda và rà soát bản báo cáo song ngữ. Tôi muốn người đọc hiểu thời gian nào được đo trong mã xử lý ảnh và thời gian nào do Lambda ghi nhận.

### Nhật ký công việc

| Thứ | Công việc | Ngày thực hiện | Nguồn tài liệu |
| --- | --- | --- | --- |
| Thứ Sáu | **Đối chiếu kết quả tối ưu.** Tôi xem lại cách chia ảnh EMSR214 thành các mảnh 256 × 256 pixel. Khi đổi bước trượt từ 128 lên 240 pixel và căn mảnh cuối theo mép ảnh, số mảnh mỗi mô hình xử lý giảm từ 81 xuống 25. Tôi ghi rõ trong bản nháp rằng nhóm cũng đã điều chỉnh batch size và cấu hình ONNX Runtime. | 18/12/2026 | [ONNX Runtime](https://onnxruntime.ai/docs/api/python/api_summary.html) · [Lambda REPORT](https://docs.aws.amazon.com/lambda/latest/dg/python-logging.html) |
| Thứ Sáu | **Kiểm tra bản demo.** Tôi đối chiếu địa chỉ API trong cấu hình giao diện CloudFront với tài liệu triển khai. API `/health` trả về `healthy` và `/samples` trả về 5 mẫu, trong đó có một ảnh 3 kênh để thử lỗi. Tôi tách bước kiểm tra kết nối này khỏi bài thử chạy suy luận với một ảnh mới. | 18/12/2026 | [API Lambda](https://github.com/toane54111/Wirefire_Detect/blob/main/aws-serverless-deploy/backend/api/api_handler.py) · [Workshop 5.5](../../5-workshop/5.5-api-cloudfront-frontend/) |
| Thứ Sáu | **Rà soát tài liệu nộp.** Tôi dựng thử website bằng Hugo, kiểm tra liên kết nội bộ, ảnh minh họa và tệp PDF dự toán ở cả hai ngôn ngữ. Khi đối chiếu hướng dẫn FCAJ với sơ đồ kiến trúc, tôi tách vai trò của từng dịch vụ AWS thành một mục riêng trong `summary.md`. | 18/12/2026 | [FCAJ Submission](https://hcm-rules.awsfcaj.com/instructions/fcaj-submission) · [FCAJ Worklog](https://hcm-rules.awsfcaj.com/scoring/attentions) |
| Thứ Bảy | **The Software Factory và báo cáo cuối kỳ.** Tôi tham dự buổi chia sẻ về trách nhiệm của kỹ sư khi dùng AI. Khi rà báo cáo, tôi đối chiếu các bài thu hoạch với ảnh check-in và tách kết quả đánh giá mô hình trên tập kiểm thử khỏi số đo tốc độ xử lý trên Lambda. | 19/12/2026 | [The Software Factory](../../4-eventparticipated/4.3-event3/) · [Kết quả đánh giá](https://github.com/toane54111/Wirefire_Detect/blob/main/ket_qua_danh_gia_tong_hop/ket_qua_so.txt) |

### Kết quả đạt được tuần 12

* Ở lần chạy tham chiếu với EMSR214, mã xử lý ảnh ghi nhận **31,61 giây**, còn Lambda ghi nhận **32,39 giây** cho cả lần gọi. Tôi đã làm rõ sự khác biệt này trong bản nháp bài chia sẻ.
* Cả hai bản workshop dùng cùng 47 ảnh. Tôi kiểm tra đường dẫn trong bản dựng Hugo, bao gồm ba trang sự kiện và ảnh check-in tương ứng.
