---
title: "Tự đánh giá"
date: 2026-12-01
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Trong suốt thời gian tham gia chương trình thực tập **Workforce Bootcamp - First Cloud AI Journey (FCAJ)** tại **Công ty TNHH Amazon Web Services Viet Nam** (từ **01/10/2026** đến **01/01/2027**), tôi (**Trần Quang Toản**) đã có cơ hội tiếp cận hệ thống thực hành chuyên sâu về điện toán đám mây AWS: từ quản trị danh tính & mạng (IAM, VPC, EC2, SSM), lưu trữ & kiến trúc chịu tải cao (S3, ALB, Auto Scaling, RDS, DynamoDB, ElastiCache Redis, CloudFront), cho tới tách rời luồng bất đồng bộ (SQS, SNS) và giám sát CloudWatch.

Đặc biệt, cùng với thành viên cùng nhóm (**Trần Văn Tưởng**), tôi đã chuyển đổi thành công bài toán Học sâu phân vùng cháy rừng từ ảnh vệ tinh Sentinel-2 lên kiến trúc **100% Serverless Event-Driven (CloudFront OAC + Lambda Container ONNX Runtime)** tại Region `ap-southeast-1`, trực tiếp xử lý các bài toán kỹ thuật thực tế như tối ưu RAM `3,008 MB`, tăng tốc suy luận ONNX CPU `3.1×–3.6×`, khắc phục S3 Presigned PUT `307 Redirect` và kiểm soát chi phí Scale-to-Zero.

Để phản ánh khách quan quá trình rèn luyện, tôi xin tự đánh giá bản thân theo các tiêu chí sau:

| STT | Tiêu chí | Mô tả | Tốt | Khá | Trung bình |
| :---: | :--- | :--- | :---: | :---: | :---: |
| 1 | **Kiến thức và kỹ năng chuyên môn** | Nắm vững dịch vụ AWS cốt lõi; áp dụng thành công vào kiến trúc Serverless AI thực tế | ✅ | ☐ | ☐ |
| 2 | **Khả năng tự học & nghiên cứu** | Tự tìm hiểu tài liệu AWS, gỡ lỗi Docker AL2023/ONNX và cập nhật kỹ thuật mới | ✅ | ☐ | ☐ |
| 3 | **Tính chủ động trong công việc** | Chủ động đề xuất tối ưu tốc độ suy luận `stride=240` và thử nghiệm ảnh Sentinel-2 Việt Nam | ✅ | ☐ | ☐ |
| 4 | **Kỷ luật & tuân thủ quy định** | Chấp hành quy trình nộp Worklog, tuân thủ Least-Privilege IAM và không lộ credentials | ☐ | ✅ | ☐ |
| 5 | **Giao tiếp** | Trình bày vấn đề kỹ thuật, viết tài liệu song ngữ và phối hợp trao đổi công việc rõ ràng | ☐ | ✅ | ☐ |
| 6 | **Làm việc nhóm (Teamwork)** | Phân chia rõ ràng, hỗ trợ đồng đội Trần Văn Tưởng kiểm thử chéo và triển khai CloudFront OAC | ✅ | ☐ | ☐ |
| 7 | **Năng lực giải quyết vấn đề** | Chẩn đoán và xử lý triệt để lỗi Lambda INIT/OOM, S3 SigV4 `307`, giới hạn tài khoản AWS | ✅ | ☐ | ☐ |
| 8 | **Tính cầu tiến** | Tiếp thu góp ý về sơ đồ kiến trúc AWS4, giao diện Web GIS và tối ưu trải nghiệm người dùng | ✅ | ☐ | ☐ |
| 9 | **Đóng góp cho Workshop** | Trực tiếp phát triển lõi ONNX Lambda Worker, API Handler, script Sentinel-2 VN & kiểm thử E2E | ✅ | ☐ | ☐ |
| 10 | **Tổng thể** | Đánh giá chung toàn bộ quá trình học tập và hoàn thành đồ án tốt nghiệp FCAJ | ✅ | ☐ | ☐ |

### Điểm cần tiếp tục cải thiện

* **Ghi chép nhật ký & quản lý tiến độ đều đặn hơn:** Duy trì thói quen cập nhật Worklog theo đúng từng ngày học/làm lab ngay trong tuần thay vì dồn tổng hợp cuối chặng.
* **Kỹ năng giao tiếp & trình bày tiếng Anh kỹ thuật:** Rèn luyện thêm khả năng thuyết trình kiến trúc bằng tiếng Anh và chuẩn bị sớm hơn cho các mốc kiểm tra chứng chỉ **AWS Solutions Architect – Associate (SAA-C03)**.
* **Tự động hóa Infrastructure as Code (IaC):** Nghiên cứu chuyển dần bộ script triển khai AWS CLI hiện tại sang **AWS SAM / AWS CDK** để mở rộng quy mô chuyên nghiệp hơn trong các dự án tiếp theo.
