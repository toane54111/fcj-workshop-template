---
title: "Worklog Tuần 3"
date: 2026-10-23
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3

* Làm chủ các thao tác quản trị máy chủ ảo trên Amazon EC2 (Windows & Linux), tạo Custom AMI và kết nối không cần mở cổng SSH/RDP qua AWS Systems Manager (SSM).
* Thực hành kiểm soát chi phí và quản trị quyền sử dụng tài nguyên bằng IAM Policy JSON.

### Nhật ký công việc

| Thứ | Công việc | Ngày thực hiện | Nguồn tài liệu |
| --- | --- | --- | --- |
| Thứ Sáu | - Thực hành Workshop `000004` (*Làm quen với Amazon EC2*): <br> &emsp; + Tạo **Windows Server 2025 Custom AMI** kết hợp **EC2Launch v2 Sysprep** (`agent-config.yml` / `agent.log`) và khôi phục quyền truy cập máy chủ. <br> &emsp; + Gỡ lỗi chi tiết trạng thái `Not connected` trên **AWS Systems Manager (SSM) Session Manager**: rà soát IAM Role (`AmazonSSMManagedInstanceCore`), Public IPv4, Route Table trỏ Internet Gateway, quy tắc Outbound HTTPS trên Security Group và Network ACL. <br> &emsp; + Triển khai **LAMP Server trên EC2 Linux** (`phpinfo.php` kiểm thử máy chủ web và cấu hình cơ sở dữ liệu MariaDB). <br> &emsp; + Thực hành **Cost & Usage Governance** (mục 8): viết JSON IAM Policies gắn vào IAM Group để giới hạn Region (`ap-southeast-1`), dòng EC2 Instance Family, loại ổ đĩa EBS và điều kiện xóa tài nguyên theo IP/thời gian; kiểm tra dọn dẹp sạch EC2/VPC/RDS/CloudWatch sau bài lab. | 23/10/2026 | [Làm quen với Amazon EC2 (000004)](https://000004.awsfcaj.com/vi/) · [Keypair & SSM Windows](https://000004.awsfcaj.com/vi/5-amazonec2basic/5.5-keypair-ssm-windows/) · [LAMP Server trên EC2 Linux](https://000004.awsfcaj.com/vi/6-awsfcjmanagement-linux/6.1-lampserveronec2linux/6.1.2-testlampserver/) · [Cost & Usage Governance](https://000004.awsfcaj.com/vi/8-costusagegovernance/) |

### Kết quả đạt được tuần 3

* Thành thạo quy trình đóng gói Custom AMI (Sysprep), vận hành LAMP stack trên Linux và chẩn đoán kết nối AWS Systems Manager Session Manager end-to-end từ tầng IAM đến tầng mạng (Route Table, IGW, SG, NACL).
* Biết cách thiết kế IAM Policy giới hạn phạm vi Region, loại máy chủ và điều kiện thao tác nhằm ngăn ngừa phát sinh chi phí ngoài ý muốn.
