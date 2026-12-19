---
title: "Worklog Tuần 6"
date: 2026-11-10
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu tuần 6

* Hiểu sâu kiến trúc cơ sở dữ liệu NoSQL hiệu năng cao (**Amazon DynamoDB**), bộ nhớ đệm phân tán (**Amazon ElastiCache for Redis**) và kho dữ liệu phân tích (**Data Warehouse / Amazon Redshift**).
* Khảo sát, đối chiếu quy định FCAJ để đánh giá tính khả thi và định hướng kiến trúc AWS cho đề tài Workshop tốt nghiệp.

### Nhật ký công việc

| Thứ | Công việc | Ngày thực hiện | Nguồn tài liệu |
| --- | --- | --- | --- |
| Thứ Ba | - Hoàn thành lý thuyết, kiến trúc và bài lab Workshop `000060` (**Làm việc với Amazon DynamoDB**): tìm hiểu cơ chế Partition Key, Sort Key, băm phân tán (Distributed Hashing), tách phân vùng (Partition Splitting), và thiết kế chỉ mục **GSI** so sánh chi phí/hiệu năng với RDBMS thông thường. <br> - Hoàn thành Workshop `000061` (**Amazon ElastiCache for Redis**) và tìm hiểu **Data Warehouse (Amazon Redshift)**: phân biệt mô hình truy cập độ trễ mili-giây của Redis vs DynamoDB và lưu trữ dạng cột (Columnar Storage) phục vụ OLAP. <br> - Đánh giá ý tưởng đề tài Workshop cuối khóa: đưa bài toán **Phát hiện & Khoanh vùng Cháy rừng từ ảnh vệ tinh Sentinel-2 12 kênh** (gồm mô hình U-Net, UPerNet và phương pháp truyền thống) lên kiến trúc AWS theo đúng yêu cầu từ `hcm-rules.awsfcaj.com`, khảo sát nơi lưu trữ model (`< 150 MB`), ảnh vệ tinh (`7–60+ MB`) và ước lượng chi phí vận hành. | 10/11/2026 | [Amazon DynamoDB (000060)](https://000060.awsfcaj.com/vi/) · [Amazon ElastiCache for Redis (000061)](https://000061.awsfcaj.com/vi/) · [Quy định Workshop FCAJ](https://hcm-rules.awsfcaj.com/) |

### Kết quả đạt được tuần 6

* Nắm vững bản chất hoạt động nội tại của DynamoDB (Hashing + GSI), Redis in-memory cache và Data Warehouse để lựa chọn đúng tầng dữ liệu khi thiết kế hệ thống Cloud.
* Xác định tính khả thi và hướng chuyển đổi đề tài học máy Xử lý ảnh số sang kiến trúc Serverless tiết kiệm chi phí trên AWS.
