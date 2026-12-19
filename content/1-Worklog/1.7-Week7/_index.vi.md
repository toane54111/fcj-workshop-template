---
title: "Worklog Tuần 7"
date: 2026-11-20
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7

* Nắm vững phân phối nội dung toàn cầu qua **Amazon S3 + Amazon CloudFront (CDN & Edge)**, quản trị danh tính **AWS Managed Microsoft AD** và đánh giá hệ thống tự động bằng **AWS Service Screener v2**.
* Thành thạo các dịch vụ tách rời luồng xử lý (**Amazon SQS, Amazon SNS, Kinesis/EventBridge**) và rèn luyện kỹ năng thiết kế kiến trúc tổng thể theo tình huống thực tế.

### Nhật ký công việc

| Thứ | Công việc | Ngày thực hiện | Nguồn tài liệu |
| --- | --- | --- | --- |
| Thứ Sáu | - Học và phân tích kiến trúc Workshop `000094` (**Amazon S3 + CloudFront**): cơ chế Cache Invalidation khi tệp thay đổi, vai trò Edge Location so với Origin tại Region, và kết hợp Edge với backend Redis. <br> - Học Workshop `000095` (**AWS Managed Microsoft AD / Directory Service**) và Workshop `000101` (**AWS Service Screener v2** — rà soát tự động kiến trúc theo khung Well-Architected Framework). <br> - Nghiên cứu các thành phần bất đồng bộ & lưu trữ mở rộng (**Amazon SQS, Amazon SNS, Kinesis/EventBridge**) cùng phân tầng lưu trữ AWS. <br> - Thực hành thiết kế **kiến trúc 6 lớp** cho tình huống thực tế (*Hệ thống bán vé concert V-Ticket* tại `ap-southeast-1`: Route 53, CloudFront + WAF, S3, SQS, Redis, DynamoDB, RDS Multi-AZ) và hoàn thành **bài luyện tập 20 câu trắc nghiệm tiếng Anh** về kiến trúc giải pháp AWS kèm phân tích chi tiết đáp án. | 20/11/2026 | [S3 & CloudFront (000094)](https://000094.awsfcaj.com/vi/) · [Managed Microsoft AD (000095)](https://000095.awsfcaj.com/vi/) · [Service Screener v2 (000101)](https://000101.awsfcaj.com/vi/) · [Amazon SQS Developer Guide](https://docs.aws.amazon.com/sqs/) |

### Kết quả đạt được tuần 7

* Hiểu rõ ranh giới giữa lớp phân phối tại Edge (CloudFront) và lớp tính toán/dữ liệu tại Region (Redis, DynamoDB, RDS), cũng như cách dùng SQS/SNS để chống nghẽn cổ chai.
* Vận dụng thành công kiến thức tổng hợp để tự thiết kế kiến trúc hệ thống chịu tải cao (V-Ticket) và củng cố tư duy xử lý tình huống kiến trúc AWS.
