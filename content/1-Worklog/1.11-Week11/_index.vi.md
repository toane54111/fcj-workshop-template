---
title: "Worklog Tuần 11"
date: 2026-12-14
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu tuần 11

Tôi rà lại hướng dẫn triển khai theo thứ tự một người mới sẽ thực hiện, từ lúc tải mã nguồn đến khi kiểm tra kết quả trên AWS. Mục tiêu là giúp người đọc biết cần xem ở đâu nếu đã tải ảnh lên nhưng chưa nhận được kết quả.

### Nhật ký công việc

| Thứ | Công việc | Ngày thực hiện | Nguồn tài liệu |
| --- | --- | --- | --- |
| Thứ Bảy | **Tìm hiểu CloudOps.** Tại Cloud Mastery x FCAJ, tôi tìm hiểu cách nhận diện lỗi từng phần. Một dịch vụ có thể vẫn phản hồi trong khi một số yêu cầu bị chậm. Với workshop, tôi cần xem thêm thời gian xử lý và trạng thái từng tác vụ khi kiểm tra kết quả. | 12/12/2026 | [Cloud Mastery x FCAJ](../../4-eventparticipated/4.2-event2/) · [Theo dõi và kiểm thử](../../5-workshop/5.6-monitoring-testing/) |
| Thứ Hai | **Kiểm tra trước khi triển khai.** Tôi bổ sung bước chạy `git lfs pull` và kiểm tra dung lượng hai tệp ONNX trước khi build Docker image. Khi đối chiếu mã worker với lệnh tạo Lambda, tôi sửa tên biến nhận ARN của topic cảnh báo thành `SNS_ALERT_TOPIC_ARN`. | 14/12/2026 | [Git LFS](https://git-lfs.com/) · [Lambda và SQS](https://docs.aws.amazon.com/lambda/latest/dg/services-sqs-configure.html) |
| Thứ Hai | **Theo dõi một tác vụ.** Từ ảnh AWS Console do bạn cùng nhóm gửi, tôi dùng `job_id` để ghép bản ghi trong bảng `WildfireJobs` với thư mục kết quả trên S3 và email SNS. Tôi đối chiếu hai trường hợp dùng U-Net làm mô hình chính. EMSR239 đạt 1.187,90 ha và có email cảnh báo. EMSR214 chỉ đạt 7,34 ha, dưới ngưỡng 10 ha. | 14/12/2026 | [Hướng dẫn kiểm thử 5.6](../../5-workshop/5.6-monitoring-testing/) · [Worker](https://github.com/toane54111/Wirefire_Detect/blob/main/aws-serverless-deploy/backend/worker/worker_handler.py) |
| Thứ Hai | **Kiểm tra đường đi của ảnh lỗi.** Tôi lần theo ảnh GeoTIFF chỉ có 3 kênh từ lỗi `ValidationError` trong log đến trạng thái `FAILED` trong DynamoDB. Tôi đối chiếu khóa S3 trong thông điệp ở hàng đợi lỗi (DLQ) và bổ sung cách xem lịch sử cảnh báo trên CloudWatch. | 14/12/2026 | [SQS dead-letter queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html) · [CloudWatch Logs](https://docs.aws.amazon.com/lambda/latest/dg/python-logging.html) |

### Kết quả đạt được tuần 11

* Tôi đã cập nhật các bước 5.3–5.6 trong cả hai bản tiếng Việt và tiếng Anh, kèm ảnh và chú thích cho từng điểm cần kiểm tra.
* Tôi học được cách phân biệt ba việc khi kiểm tra cảnh báo. Mô hình có vượt ngưỡng hay không được ghi ở `alert_triggered`. Trường `alert_sent` cho biết worker đã gửi thành công tới SNS. Để xác nhận thư đã đến, tôi đối chiếu mã tác vụ trong hộp thư thử nghiệm.
