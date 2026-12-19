---
title: "Worklog Tuần 9"
date: 2026-12-01
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9

* Hoàn thiện giao diện Web GIS chuyên nghiệp, thiết kế sơ đồ kiến trúc chuẩn AWS Architecture Icons trên `draw.io` và đóng gói Docker Lambda Container Image.
* Triển khai trọn vẹn hạ tầng Serverless + CloudFront OAC lên AWS (`ap-southeast-1`), tối ưu tốc độ suy luận ONNX CPU, kiểm thử E2E và thử nghiệm trên ảnh vệ tinh cháy rừng thực tế tại Việt Nam.

### Nhật ký công việc

| Thứ | Công việc | Ngày thực hiện | Nguồn tài liệu |
| --- | --- | --- | --- |
| Thứ Hai | **Đóng gói worker và kết nối các thành phần.** Tôi vẽ sơ đồ trên draw.io, đóng gói worker Python 3.12 và đẩy image lên ECR. Để Lambda chạy với 3.008 MB bộ nhớ, tôi chuyển việc nạp mô hình vào handler và tắt CPU memory arena. <br> Tôi cùng Tưởng kiểm tra luồng tải ảnh từ Web GIS đến S3 và cách hiển thị kết quả từ DynamoDB. Khi gặp lỗi `307`, tôi sửa phần ký URL để dùng endpoint S3 tại Singapore. Trong lúc chờ xác minh CloudFront, nhóm dùng Amplify để thử giao diện. | 30/11/2026 | [Amazon CloudFront OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) · [AWS Architecture Icons](https://aws.amazon.com/architecture/icons/) · [Lambda Scaling for SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html) |
| Thứ Ba | **Tối ưu và kiểm thử trên AWS.** Tôi lưu phiên bản trước khi tối ưu trên Git, điều chỉnh bước trượt thành 240 pixel, đặt batch size bằng 4 và bật `ORT_ENABLE_ALL`. Khi đã nạp mô hình, worker xử lý EMSR239 trong 11,3 giây và EMSR214 trong 31,6 giây. <br> Tôi cùng Tưởng kiểm tra truy cập qua CloudFront và S3, sau đó đối chiếu ba trường hợp gồm ảnh vượt ngưỡng cảnh báo, ảnh dưới ngưỡng và tệp chỉ có ba kênh. Tôi cũng viết script tải ảnh Sentinel-2 ở Hoàng Liên, Sa Pa để kiểm tra thêm và đẩy mã lên GitHub. | 01/12/2026 | [Repo mã nguồn Wirefire_Detect](https://github.com/toane54111/Wirefire_Detect) · [Earth Search Sentinel-2 Open Data](https://earth-search.aws.element84.com/v1) · [CloudWatch Custom Metrics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/publishingMetrics.html) |

### Kết quả đạt được tuần 9

* Giao diện chạy qua **CloudFront + OAC**. Khi mô hình đã được nạp, worker xử lý EMSR239 và EMSR214 nhanh hơn lần lượt khoảng 3,1 và 3,6 lần sau khi tối ưu.
* Xác thực toàn bộ luồng dữ liệu, bảo mật OAC, cảnh báo SNS, kiểm thử lỗi DLQ, đồng bộ GitHub sạch sẽ và sẵn sàng hoàn thiện bộ tài liệu báo cáo tốt nghiệp FCAJ (Proposal, Workshop, Blogs, Pricing Calculator).
