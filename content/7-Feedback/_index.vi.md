---
title: "Chia sẻ, đóng góp ý kiến"
date: 2026-12-01
weight: 7
chapter: false
pre: " <b> 7. </b> "
---

### Cảm nhận về kỳ thực tập

Tôi **hài lòng** với kỳ thực tập tại First Cloud AI Journey. Qua workshop của nhóm, tôi có dịp đưa mô hình xử lý ảnh từ máy cá nhân lên AWS và tìm hiểu điều gì xảy ra từ lúc người dùng tải ảnh lên đến khi có kết quả trên bản đồ.

#### 1. Môi trường học tập và làm việc

Văn phòng rộng rãi, thoáng mát, ghế ngồi thoải mái và bàn đủ rộng để tôi vừa dùng laptop vừa ghi chép. Trong những buổi thực hành kéo dài, tôi thấy tiện nhất là có sẵn ổ cắm điện ngay gần chỗ ngồi.

#### 2. Hỗ trợ từ đội ngũ admin

Các admin luôn sẵn sàng hỗ trợ khi tôi có thắc mắc. Tôi thấy phần hướng dẫn nộp bài trên Portal rất hữu ích, nhất là khi được giải thích rằng ảnh và nội dung tham gia sự kiện đã có trong báo cáo thì không cần gửi thêm ở mục Event Proof.

#### 3. Áp dụng kiến thức chuyên ngành

Khi học xử lý ảnh, tôi thường quan tâm đến việc mô hình khoanh vùng vết cháy chính xác đến đâu. Khi làm ứng dụng, tôi còn phải nghĩ đến những tình huống như người dùng tải lên đúng định dạng `.tif` nhưng ảnh chỉ có 3 kênh trong khi mô hình cần 12 kênh. Lúc đó, điều người dùng cần biết là nên chọn lại ảnh nào.

#### 4. Kỹ năng trình bày kết quả

Khi viết bài về ONNX trên Lambda, tôi phải giải thích vì sao có hai số đo cho cùng một lần chạy. Phần xử lý ảnh mất 31,61 giây, còn Lambda ghi nhận 32,39 giây cho cả lần gọi. Từ đó, khi viết hướng dẫn, tôi chú ý ghi rõ thời điểm bắt đầu và kết thúc của từng phép đo để người đọc có thể tự đối chiếu.

#### 5. Phối hợp trong nhóm

Một trường hợp tôi nhớ là hệ thống xử lý ảnh thành công nhưng không gửi email. Từ ảnh chụp AWS Console Tưởng gửi, tôi dùng mã tác vụ để đối chiếu kết quả trên S3 với bản ghi trong DynamoDB. Diện tích ước tính là 7,34 ha, dưới ngưỡng cảnh báo 10 ha. Khi thử nhiều ảnh liên tiếp, chỉ cần trao đổi thêm mã tác vụ là cả hai biết đang xem cùng một lần chạy.

#### 6. Cơ hội học từ cộng đồng

Tôi đánh giá cao việc thực tập sinh được tham gia các sự kiện tại văn phòng. Trong 90 phút làm bài với Kiro, phần khó nhất với tôi là diễn đạt rõ ứng dụng cần làm gì. Tôi học được từ các bạn cách chia nhỏ yêu cầu để dễ kiểm tra từng phần.

---

### Mức độ hài lòng và góp ý

**Điều bạn hài lòng nhất trong thời gian thực tập?**

Tôi tự tin hơn khi tìm hiểu một dịch vụ AWS mới. Tôi dần hình thành thói quen đọc tài liệu, thử một ví dụ nhỏ rồi mới áp dụng vào dự án của nhóm.

**Điều chương trình có thể cải thiện thêm cho các khóa thực tập sinh sau?**

Tôi mong mỗi nhóm có dịp chia sẻ ngắn về một lần gặp lỗi khi làm workshop. Điều tôi muốn nghe nhất là nhóm đã kiểm tra gì trước và dấu hiệu nào giúp họ tìm ra nguyên nhân.

**Bạn có giới thiệu FCAJ cho bạn bè không? Vì sao?**

Có. Tôi sẽ giới thiệu cho những bạn đã làm đồ án trên máy cá nhân và muốn thử đưa ứng dụng lên AWS. Các bài thực hành giúp các bạn thử từng dịch vụ trước khi kết hợp chúng trong một dự án.

---

### Đề xuất và dự định sau kỳ thực tập

**Góp ý cho phần workshop**

Tôi đề xuất các nhóm đổi bản hướng dẫn cho nhau và thử làm một bước ngắn, chẳng hạn tải ảnh mẫu rồi tìm kết quả trên bản đồ. Chỉ cần người thử ghi lại chỗ phải dừng để hỏi, nhóm viết sẽ biết đoạn nào cần giải thích kỹ hơn.

**Dự định của tôi**

Tôi muốn tiếp tục tự học AWS và thử dùng AWS SAM để tự động hóa một phần quy trình triển khai. Tôi dự định bắt đầu với hàm Lambda phục vụ API, sau đó thử tạo lại và dọn dẹp các tài nguyên liên quan từ cùng một mẫu cấu hình.

Cảm ơn các anh chị admin và các bạn đã chia sẻ kinh nghiệm trong suốt kỳ thực tập. Tôi cũng cảm ơn Tưởng đã cùng tôi kiểm tra từng trường hợp và hoàn thiện tài liệu của nhóm.
