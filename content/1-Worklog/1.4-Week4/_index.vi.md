---
title: "Worklog Tuần 4"
date: 2026-10-30
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4

* Củng cố kiến thức chuyên sâu về bảo mật mạng web (HTTP/HTTPS, TLS, ACM) và quản lý phân quyền nâng cao trên AWS IAM (Permission Boundaries, Cross-Account `AssumeRole`).
* Nắm vững lưu trữ đối tượng **Amazon S3**, triển khai ứng dụng nhanh với **Amazon Lightsail** và xây dựng, kiểm thử tải một kiến trúc Web có tính sẵn sàng cao (**ALB, Auto Scaling Group, RDS, CloudWatch**).

### Nhật ký công việc

| Thứ | Công việc | Ngày thực hiện | Nguồn tài liệu |
| --- | --- | --- | --- |
| Thứ Năm | - Ôn tập chuyên sâu về mạng & bảo mật ứng dụng web trên AWS: so sánh **HTTP (port 80)** và **HTTPS (port 443 + TLS)**, mô hình OSI, quy tắc Security Group (80/443/22), chuyển hướng HTTP → HTTPS trên **Application Load Balancer (ALB) + AWS Certificate Manager (ACM)** và luồng DNS → TCP → TLS → HTTP/3 QUIC. <br> - Nghiên cứu chuyên sâu **AWS IAM**: phân biệt IAM Group và IAM Role; thiết kế kiến trúc **Delegated IAM Administrator** sử dụng **IAM Permission Boundaries** chống leo thang đặc quyền (qua EC2, Lambda, CloudFormation, STS); thực hành cơ chế **Cross-Account `AssumeRole`** (Trust Policy vs Identity Policy) và xác minh bằng `aws sts get-caller-identity`. | 29/10/2026 | [AWS IAM Best Practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) · [IAM Permissions Boundaries](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html) · [AWS Certificate Manager](https://docs.aws.amazon.com/acm/latest/userguide/acm-overview.html) |
| Thứ Sáu | - Tìm hiểu tổng quan kiến trúc **Amazon S3** (Object Storage, Durability vs Availability, tích hợp EC2/Lambda/CloudFront/Athena) theo lộ trình Workshop `000005`. <br> - Thực hành Workshop `000045` (**Amazon Lightsail WordPress**): thiết lập SSH key & Launch Script, kiểm tra bằng WP-CLI (`wp core is-installed`, `wp user list/update`), gán **Static IP**, cập nhật `home`/`siteurl` và kiểm thử website chạy thực tế. <br> - Thực hành Workshop `000006` (**Kiến trúc Web High Availability trên AWS**): triển khai **ALB → Auto Scaling Group (3 EC2) → Node.js (PM2) → Amazon RDS MySQL**; đẩy **CloudWatch Custom Metrics** qua AWS CLI (`aws cloudwatch put-metric-data`); thực hiện kiểm thử chịu tải bằng **Apache JMeter CLI với 2,000 người dùng** (xử lý lỗi `OutOfMemoryError: Java heap space`) và phân tích chỉ số CPU, Network In/Out, CPU Credit Balance trên CloudWatch. <br> - Dọn dẹp triệt để tài nguyên (`000006` mục `8-cleanup`: EC2, ASG, ALB, RDS, NAT Gateway, Elastic IP, EBS, CloudWatch Log Groups), xác nhận hóa đơn AWS Billing ở mức `USD 0.00` và tìm hiểu tổng quan chứng chỉ **AWS SAA-C03**. | 30/10/2026 | [Amazon S3 (000005)](https://000005.awsfcaj.com/) · [Amazon Lightsail WordPress (000045)](https://000045.awsfcaj.com/vi/) · [High Availability & CloudWatch Lab (000006)](https://000006.awsfcaj.com/vi/8-cleanup/) · [AWS Certified Solutions Architect - Associate](https://aws.amazon.com/certification/certified-solutions-architect-associate/) |

### Kết quả đạt được tuần 4

* Hiểu sâu cơ chế bảo mật TLS/ACM trên ALB, kiểm soát phân quyền chống leo thang đặc quyền bằng IAM Permission Boundaries và truy cập liên tài khoản qua `AssumeRole`.
* Triển khai và kiểm thử chịu tải thành công kiến trúc web đa tầng High Availability (ALB + ASG + RDS MySQL) kết hợp giám sát CloudWatch Custom Metrics, đảm bảo quy trình dọn dẹp tài nguyên sạch với chi phí phát sinh `USD 0.00`.
