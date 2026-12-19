---
title: "Worklog Tuần 10"
date: 2026-12-09
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10

Sau khi chạy được ứng dụng trên AWS ở tuần 9, tôi xem lại những chỗ dễ gây khó khăn cho người làm theo workshop. Tôi tập trung vào cách đóng gói mô hình, đường đi của tệp GeoTIFF và chi phí khi chỉ xử lý ảnh theo từng đợt.

### Nhật ký công việc

| Thứ | Công việc | Ngày thực hiện | Nguồn tài liệu |
| --- | --- | --- | --- |
| Thứ Bảy | **Thực hành với Kiro.** Tôi tham gia Mini-Hackathon 90 phút và nộp bài ứng dụng full-stack. Khi làm bài, tôi nhận ra cần thống nhất dữ liệu trao đổi giữa giao diện và API trước khi nhờ Kiro viết mã cho từng phần. | 05/12/2026 | [Chương trình](https://luma.com/2ji5zv18) · [Bài thu hoạch và ảnh](../../4-eventparticipated/4.1-event1/) |
| Thứ Ba | **Đóng gói mô hình.** Tôi kiểm tra lại dung lượng U-Net và UPerNet sau khi xuất sang ONNX. Riêng hai tệp đã chiếm khoảng 261 MiB. Tôi dùng ví dụ này để giải thích vì sao nhóm đóng gói worker cùng Rasterio và ONNX Runtime trong Docker image, đẩy lên Amazon ECR rồi triển khai lên Lambda. | 08/12/2026 | [Lambda container images](https://docs.aws.amazon.com/lambda/latest/dg/python-image.html) · [Dockerfile](https://github.com/toane54111/Wirefire_Detect/blob/main/aws-serverless-deploy/backend/worker/Dockerfile) |
| Thứ Ba | **Tải ảnh từ trình duyệt.** Tôi vẽ lại hai luồng thường bị nhầm khi đọc sơ đồ. CloudFront dùng OAC để đọc giao diện từ bucket riêng tư. Khi người dùng chọn ảnh trên máy, Lambda API cấp URL có chữ ký để trình duyệt gửi ảnh thẳng lên bucket dữ liệu. Tôi ghi lại cách dùng endpoint S3 theo vùng để xử lý lỗi `307 Temporary Redirect` đã gặp. | 08/12/2026 | [S3 presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) · [CloudFront OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) |
| Thứ Tư | **Dự toán chi phí.** Tôi đối chiếu bảng dự toán của nhóm với kịch bản xử lý 100 ảnh mỗi tháng. Hai khoản lớn nhất là CloudWatch (1,47 USD) và CloudFront (1,26 USD). Tôi ghi lại thời hạn lưu ảnh, kết quả và log để giải thích cách nhóm kiểm soát chi phí. | 09/12/2026 | [AWS Pricing Calculator](https://calculator.aws/#/estimate?id=798350f6bc642f24bd325775f038c4c5cab0f0be) · [AWS Budgets](https://docs.aws.amazon.com/cost-management/latest/userguide/budgets-managing-costs.html) |

### Kết quả đạt được tuần 10

* Tôi hoàn thành các sơ đồ minh họa cho phần đóng gói worker và tải ảnh. Khi giải thích kiến trúc, tôi có thể chỉ rõ bước nào cần Lambda và bước nào trình duyệt làm việc trực tiếp với S3.
* Tổng dự toán là **3,20 USD/tháng**. Tôi tách con số này khỏi ngân sách cảnh báo 5 USD và số tiền thực tế trên hóa đơn. [Xem bảng dự toán của nhóm](/attachments/budget_estimation.pdf).
