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
| Thứ Hai | - Thiết kế lại Web GIS Workbench dùng thư viện mã nguồn mở (Tabler UI + Leaflet + Plotly tương tác), bổ sung chế độ Ground Truth, bảng chi tiết cụm cháy và tái sử dụng tức thời kết quả đã lưu trên DynamoDB. <br> - Thiết kế hoàn chỉnh **sơ đồ kiến trúc chuẩn AWS4 trên `draw.io`** (xuất đủ tệp `.xml`, `.drawio` và `.png` chất lượng cao). <br> - Đóng gói **Lambda Container Image Python 3.12 (AL2023)** lên **Amazon ECR**, tạo đầy đủ hạ tầng AWS trên `ap-southeast-1`: 2 S3 Private Buckets (CORS + Lifecycle tự động xóa), DynamoDB (`WildfireJobs` + TTL), SQS/DLQ, 2 SNS Topics (cảnh báo cháy & ops), IAM Roles quyền tối thiểu, HTTP API Gateway (Throttling + CORS), CloudWatch Logs/Metrics/Alarms và AWS Budgets (`USD 5/tháng`). <br> - Gỡ lỗi thực chiến trên môi trường Live: xử lý lỗi tràn RAM/INIT timeout trên Lambda `3008 MB` (`enable_cpu_mem_arena=False` + lazy-load ONNX), khắc phục lỗi `307 Temporary Redirect` khi upload S3 Presigned PUT bằng endpoint SigV4 theo vùng (`s3.ap-southeast-1.amazonaws.com`), cấu hình AWS Amplify chạy song song khi làm việc với AWS Support về xác minh CloudFront. | 30/11/2026 | [Amazon CloudFront OAC](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html) · [AWS Architecture Icons](https://aws.amazon.com/architecture/icons/) · [Lambda Scaling for SQS](https://docs.aws.amazon.com/lambda/latest/dg/with-sqs.html) |
| Thứ Ba | - Lưu checkpoint Git và tối ưu tốc độ suy luận ONNX CPU trên Lambda (`SLIDING_STRIDE=240` border-aligned smart grid, `ORT_ENABLE_ALL`, `batch_size=4`): **giảm thời gian chạy thực tế gấp `3.1× – 3.6×`** (`EMSR239` chỉ còn `11.3s–11.9s`, cảnh lớn `58.4 MB` giảm từ `138.7s` xuống `44.6s`, RAM đỉnh `~1.5–1.6 GB` / `3008 MB`, giữ nguyên trọng số FP32). <br> - Triển khai **kiến trúc CloudFront + Private S3 OAC hoàn chỉnh** trên tài khoản AWS của nhóm (chứng minh truy cập trực tiếp S3 trả `HTTP 403`, truy cập qua CloudFront HTTPS trả `HTTP 200`, CORS khóa chặt nguồn CloudFront). <br> - Kiểm thử E2E thành công cả 3 kịch bản: (1) cháy lớn `EMSR239` gửi email cảnh báo SNS thật, (2) upload trực tiếp `24.08 MiB` `EMSR214` không cháy (`alert_sent=False`), (3) ảnh sai chuẩn 3-band bị chặn với `ValidationError` và ghi nhận đủ 4 CloudWatch Custom Metrics trong namespace `WildfirePlatform`. <br> - Viết script tải trực tiếp ảnh vệ tinh **Sentinel-2 L2A 12 band tại Việt Nam** từ AWS Earth Search Open Data (không cần API key) và kiểm chứng trên vụ cháy **Vườn Quốc Gia Hoàng Liên Sơn (Sa Pa, Lào Cai — 03/2024)**; push toàn bộ mã nguồn tối ưu lên GitHub (`Wirefire_Detect`). | 01/12/2026 | [Repo mã nguồn Wirefire_Detect](https://github.com/toane54111/Wirefire_Detect) · [Earth Search Sentinel-2 Open Data](https://earth-search.aws.element84.com/v1) · [CloudWatch Custom Metrics](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/publishingMetrics.html) |

### Kết quả đạt được tuần 9

* Giao diện chạy qua **CloudFront + OAC**. Khi mô hình đã được nạp, worker xử lý EMSR239 và EMSR214 nhanh hơn lần lượt khoảng 3,1 và 3,6 lần sau khi tối ưu.
* Xác thực toàn bộ luồng dữ liệu, bảo mật OAC, cảnh báo SNS, kiểm thử lỗi DLQ, đồng bộ GitHub sạch sẽ và sẵn sàng hoàn thiện bộ tài liệu báo cáo tốt nghiệp FCAJ (Proposal, Workshop, Blogs, Pricing Calculator).
