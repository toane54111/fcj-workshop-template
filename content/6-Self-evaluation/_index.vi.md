---
title: "Tự đánh giá"
date: 2026-12-01
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

Trong suốt thời gian tham gia chương trình thực tập **Workforce Bootcamp - First Cloud AI Journey (FCAJ)** tại **Công ty TNHH Amazon Web Services Viet Nam** (từ **01/10/2026** đến **01/01/2027**), tôi (**Trần Quang Toản**) đã có cơ hội tiếp cận hệ thống thực hành chuyên sâu về điện toán đám mây AWS: từ quản trị danh tính & mạng (IAM, VPC, EC2, SSM), lưu trữ & kiến trúc chịu tải cao (S3, ALB, Auto Scaling, RDS, DynamoDB, ElastiCache Redis, CloudFront), cho tới tách rời luồng bất đồng bộ (SQS, SNS) và giám sát CloudWatch.

Trong workshop phát hiện vết cháy rừng trên ảnh Sentinel-2, tôi phụ trách phần xử lý ảnh, API và đóng gói worker để chạy trên AWS Lambda. Tôi phối hợp với Trần Văn Tưởng để nối luồng tải ảnh từ giao diện đến S3 và kiểm tra kết quả trên bản đồ. Khi thử nghiệm, chúng tôi dùng cùng một mã tác vụ để đối chiếu dữ liệu trên giao diện với bản ghi trong DynamoDB và log trên CloudWatch.

Tôi tự đánh giá quá trình thực tập theo các tiêu chí dưới đây.

| STT | Tiêu chí | Mô tả | Tốt | Khá | Trung bình |
| :---: | :--- | :--- | :---: | :---: | :---: |
| 1 | **Kiến thức và kỹ năng chuyên môn** | Nắm vững dịch vụ AWS cốt lõi; áp dụng thành công vào kiến trúc Serverless AI thực tế | ✅ | ☐ | ☐ |
| 2 | **Khả năng tự học & nghiên cứu** | Tự tìm hiểu tài liệu AWS, gỡ lỗi Docker AL2023/ONNX và cập nhật kỹ thuật mới | ✅ | ☐ | ☐ |
| 3 | **Tính chủ động trong công việc** | Chủ động đề xuất tối ưu tốc độ suy luận `stride=240` và thử nghiệm ảnh Sentinel-2 Việt Nam | ✅ | ☐ | ☐ |
| 4 | **Kỷ luật & tuân thủ quy định** | Chấp hành quy trình nộp Worklog, tuân thủ Least-Privilege IAM và không lộ credentials | ☐ | ✅ | ☐ |
| 5 | **Giao tiếp** | Trình bày vấn đề kỹ thuật, viết tài liệu song ngữ và phối hợp trao đổi công việc rõ ràng | ☐ | ✅ | ☐ |
| 6 | **Làm việc nhóm** | Phối hợp với Tưởng kiểm tra việc tải ảnh, hiển thị kết quả và đối chiếu cảnh báo trên AWS | ✅ | ☐ | ☐ |
| 7 | **Năng lực giải quyết vấn đề** | Chẩn đoán và xử lý triệt để lỗi Lambda INIT/OOM, S3 SigV4 `307`, giới hạn tài khoản AWS | ✅ | ☐ | ☐ |
| 8 | **Tính cầu tiến** | Tiếp thu góp ý về sơ đồ kiến trúc AWS4, giao diện Web GIS và tối ưu trải nghiệm người dùng | ✅ | ☐ | ☐ |
| 9 | **Đóng góp cho Workshop** | Xây dựng API và worker ONNX, đóng gói Lambda, vẽ sơ đồ kiến trúc và rà lại hướng dẫn kiểm thử | ✅ | ☐ | ☐ |
| 10 | **Tổng thể** | Đánh giá chung toàn bộ quá trình học tập và hoàn thành đồ án tốt nghiệp FCAJ | ✅ | ☐ | ☐ |

### Điểm cần tiếp tục cải thiện

* **Ghi chép nhật ký & quản lý tiến độ đều đặn hơn:** Duy trì thói quen cập nhật Worklog theo đúng từng ngày học/làm lab ngay trong tuần thay vì dồn tổng hợp cuối chặng.
* **Kỹ năng giao tiếp & trình bày tiếng Anh kỹ thuật:** Rèn luyện thêm khả năng thuyết trình kiến trúc bằng tiếng Anh và chuẩn bị sớm hơn cho các mốc kiểm tra chứng chỉ **AWS Solutions Architect – Associate (SAA-C03)**.
* **Tự động hóa Infrastructure as Code (IaC):** Nghiên cứu chuyển dần bộ script triển khai AWS CLI hiện tại sang **AWS SAM / AWS CDK** để mở rộng quy mô chuyên nghiệp hơn trong các dự án tiếp theo.
