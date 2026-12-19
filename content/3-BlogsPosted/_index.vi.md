---
title: "Bài viết kỹ thuật"
date: 2026-12-01
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

### Kinh nghiệm triển khai hệ thống phát hiện cháy rừng trên AWS

Ba bài dưới đây trình bày các vấn đề nhóm gặp khi triển khai workshop, từ thời gian xử lý ảnh vệ tinh trên Lambda đến cách tải tệp lên S3 và ước tính chi phí. Mỗi bài kèm sơ đồ mô tả phần kiến trúc liên quan.

* Nhóm thực hiện gồm **Trần Quang Toản** và **Trần Văn Tưởng**.
* **Kho mã nguồn tham chiếu:** [Wirefire_Detect / aws-serverless-deploy](https://github.com/toane54111/Wirefire_Detect/tree/main/aws-serverless-deploy)

### Bài đăng trên AWS Study Group

* [Bài của Trần Quang Toản](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2375215703243388/)
* Hai bài của Trần Văn Tưởng · [Xem bài 1](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2375318319899793/) · [Xem bài 2](https://www.facebook.com/groups/awsstudygroupfcj/permalink/2375213479910277/)

---

### Danh sách bài viết

1. **[Chạy ONNX trên AWS Lambda, từ 113,5 giây xuống 31,6 giây cho một ảnh vệ tinh](3.1-blog1/)**
   * Khi xử lý EMSR214, số mảnh ảnh mỗi mô hình cần chạy giảm từ 81 xuống 25. Bài viết giải thích cách chia ảnh, điều chỉnh batch size và cấu hình ONNX Runtime.
2. **[Tải GeoTIFF trực tiếp lên S3 và phân phối giao diện qua CloudFront](3.2-blog2/)**
   * Tệp đi từ trình duyệt đến S3 qua Presigned PUT. API Gateway nhận thông tin tác vụ, còn CloudFront dùng OAC để đọc giao diện từ bucket riêng tư.
3. **[Chi phí xử lý 100 ảnh mỗi tháng và 5 bài học khi triển khai trên AWS](3.3-blog3/)**
   * Với 100 ảnh mỗi tháng, nhóm ước tính chi phí 3,20 USD. Bài viết giải thích cách giới hạn số tác vụ đồng thời, quản lý vòng đời dữ liệu và theo dõi ngân sách.
