---
title: "Worklog Tuần 8"
date: 2026-11-26
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8

* Chốt kiến trúc hướng sự kiện cho đề tài **Serverless Wildfire Mapping and Alerts on AWS** để khoanh vùng vết cháy trên ảnh Sentinel-2 và gửi cảnh báo theo ngưỡng diện tích.
* Hoàn thành Giai đoạn 1 (đóng gói cục bộ): chuyển đổi mô hình PyTorch sang ONNX không phụ thuộc PyTorch, xây dựng backend Lambda handlers và kiểm thử nội bộ toàn luồng.

### Nhật ký công việc

| Thứ | Công việc | Ngày thực hiện | Nguồn tài liệu |
| --- | --- | --- | --- |
| Thứ Năm | - Đối chiếu chi tiết tiêu chí chấm điểm FCAJ (`hcm-rules.awsfcaj.com`) và lập kế hoạch triển khai 5 giai đoạn cho kiến trúc **Serverless Event-Driven** trên `ap-southeast-1` (CloudFront OAC, S3, API Gateway HTTP API, SQS/DLQ, Lambda Container, DynamoDB, SNS, CloudWatch, IAM). <br> - Hoàn thành **Giai đoạn 1 — Đóng gói & Kiểm thử cục bộ**: <br> &emsp; + Chuyển đổi 2 mô hình PyTorch **U-Net (31.04M)** và **UPerNet ResNet50 (37.31M)** sang **ONNX đơn tệp** (`export_onnx.py`), đạt độ đồng thuận mask pixel **100%** trên ảnh EMSR239 khi giữ nguyên cách chia ảnh và tăng tốc CPU ngay trên máy cục bộ. <br> &emsp; + Xây dựng lõi suy luận không PyTorch (`inference_core.py` hỗ trợ đủ U-Net ONNX, UPerNet ONNX, Baseline V3 NBR/NDWI và sinh lớp phủ PNG theo diện tích hiệu chỉnh vĩ độ), `worker_handler.py` và `api_handler.py`. <br> &emsp; + Chuẩn bị bộ dữ liệu mẫu Copernicus EMS (4 cảnh Sentinel-2 L2A + 1 tệp ảnh 3 kênh sai chuẩn để kiểm thử validation/DLQ) và chạy đạt toàn bộ kiểm thử tự động (`local_smoke_test.py`). | 26/11/2026 | [AWS Lambda Container Images](https://docs.aws.amazon.com/lambda/latest/dg/images-create.html) · [ONNX Runtime Documentation](https://onnxruntime.ai/docs/) · [S3 Presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html) |

### Kết quả đạt được tuần 8

* Tôi chuyển worker sang ONNX Runtime. Trên ảnh EMSR239, các mặt nạ trùng với đầu ra PyTorch khi giữ nguyên cách chia ảnh.
* Hoàn thiện toàn bộ mã nguồn Backend API, Worker xử lý GeoTIFF 12 kênh, quy tắc kiểm tra 3 lớp và bộ smoke test sẵn sàng đóng gói Docker lên AWS.
