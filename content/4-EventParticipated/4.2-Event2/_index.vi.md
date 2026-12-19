---
title: "Sự kiện 2 · Cloud Mastery x FCAJ: CloudOps Thực chiến"
date: 2026-12-12
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

### 1. Thông tin tham dự

| Hạng mục | Chi tiết |
| :--- | :--- |
| **Sự kiện** | Cloud Mastery x FCAJ — Chủ đề CloudOps Thực chiến |
| **Đơn vị tổ chức** | Đại học FPT & First Cloud AI Journey (FCAJ) |
| **Thời gian** | 09:00 – 12:00, Thứ Bảy, ngày 12/12/2026 |
| **Địa điểm** | Tầng 26, Bitexco Financial Tower, TP. Hồ Chí Minh |
| **Vai trò** | Người tham dự |

---

### 2. Trải nghiệm và kiến thức tiếp thu

Khi làm dự án cá nhân, mình thường tập trung vào việc làm sao để ứng dụng chạy được. Qua bốn phiên chia sẻ của các diễn giả đến từ NAB, LPC, Styl Solutions và cộng đồng FCAJ, mình hiểu thêm công việc của đội **CloudOps** khi phải giữ cho hệ thống chạy ổn định, an toàn và chịu được sự cố.

* **Bảo mật ngay từ lúc viết mã và phát hành an toàn (Shift-Left & Safe Release):** Trước đây khi làm các dự án nhỏ, kiểm tra bảo mật thường bị xem nhẹ hoặc để sau cùng. Phiên chia sẻ đầu tiên giúp thấy rõ cách doanh nghiệp tích hợp quét lỗ hổng sớm (như Snyk) ngay trong quy trình lập trình, đồng thời áp dụng các chiến lược **Rolling, Blue/Green, Canary** kết hợp **Feature Flag** để tung tính năng mới từng phần mà không làm gián đoạn người dùng.
* **Tư duy tự động hóa vận hành theo chu trình Build – Break – Heal:** Một điểm rất đáng chú ý là cách giảm tải công việc lặp lại cho đội ngũ CloudOps thông qua nền tảng tự phục vụ (như **Backstage** cấp môi trường tạm theo từng Pull Request), chủ động kiểm thử khả năng chịu lỗi bằng **Chaos Engineering trên AWS FIS**, và từng bước tự động phát hiện – xử lý sự cố hướng tới **Agentic Ops**.
* Khi tự học về mạng AWS, mình thường chỉ làm việc với một VPC. Qua ví dụ về mô hình đa tài khoản trong ngân hàng, mình hiểu vì sao **VPC Peering** là lựa chọn đơn giản, tiết kiệm khi chỉ cần vài kết nối. Với nhiều VPC, **AWS Transit Gateway** giúp quản lý định tuyến tập trung và có thể kết hợp với **Inspection VPC** để kiểm tra lưu lượng. Nếu cần kết nối với hệ thống tại chỗ, doanh nghiệp có thể dùng **AWS Site-to-Site VPN** hoặc **AWS Direct Connect**.
* Khi đọc lại bài tổng kết của chị phụ trách chương trình, mình nhớ nhất phần **Multi-AZ và “lỗi xám” (Gray Failure)**. Một dịch vụ vẫn có thể phản hồi nhưng rất chậm hoặc chỉ lỗi ở một số yêu cầu. Trong trường hợp đó, dù đã triển khai trên nhiều AZ, hệ thống vẫn có thể gặp sự cố. Phần này giúp mình hiểu thêm về **RTO/RPO/SLO**, nguyên tắc **Static Stability** và cách dùng **ARC Zonal Shift** để chuyển lưu lượng ra khỏi AZ bị ảnh hưởng.
* **Ôn tập trực tiếp qua trò chơi tương tác cuối buổi:** Phần trả lời câu hỏi cùng cả hội trường trong trò chơi diệt Boss (`CHAOS-GREMLIN`) do đội ngũ FCAJ xây dựng tạo không khí rất sôi nổi, đồng thời giúp rà soát và ghi nhớ ngay những khái niệm dễ nhầm lẫn về CloudOps và mạng AWS.

---

### 3. Bài học rút ra & Định hướng áp dụng

Có ba việc mình muốn áp dụng ngay trong các dự án nhỏ trên AWS.

1. **Kiểm tra bảo mật từ sớm.** Mình muốn đưa việc quét các thư viện phụ thuộc và chạy kiểm thử vào quy trình phát triển, đồng thời chuẩn bị sẵn cách rollback nếu bản mới gặp lỗi.
2. **Thiết kế hệ thống gắn với kịch bản lỗi thực tế.** Khi xây dựng ứng dụng trên Cloud, cần đặt câu hỏi điều gì xảy ra nếu một thành phần bị chậm bất thường hoặc mất kết nối (thay vì chỉ giả định hệ thống "sống hoặc chết hoàn toàn"), từ đó thiết lập cơ chế tách tải, cô lập lỗi và cảnh báo sớm rõ ràng hơn.
3. **Chọn dịch vụ đúng quy mô để cân bằng bảo mật và chi phí.** Hiểu rõ lý do kỹ thuật đằng sau mỗi lựa chọn kiến trúc (như VPC Peering so với Transit Gateway, hay tự động hóa theo mức độ cần thiết) giúp tránh thiết kế quá phức tạp (over-engineering) ở dự án nhỏ, đồng thời biết cách mở rộng chuẩn mực khi bước vào môi trường doanh nghiệp.

---

### 4. Hình ảnh check-in

![Ảnh check-in tại sự kiện Cloud Mastery x FCAJ CloudOps ở Bitexco ngày 12/12/2026](/images/4-EventParticipated/event2_checkin.jpg)
