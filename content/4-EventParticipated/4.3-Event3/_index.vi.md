---
title: "Sự kiện 3"
date: 2026-10-31
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Bài thu hoạch: "First Cloud AI Journey Community Day"

### Mục tiêu sự kiện

- Học hỏi từ các diễn giả đến từ doanh nghiệp và từ các bạn thực tập sinh khác trong chương trình FCAJ.
- Tiếp cận các chủ đề thực tế về phát triển phần mềm với AI, kiến trúc serverless, hệ thống bất đồng bộ và mã nguồn mở.
- Biết cách bắt đầu học AWS hiệu quả thông qua kinh nghiệm của người đi trước.

### Nội dung nổi bật

#### Xây dựng software factory với AI

Diễn giả **anh Henry Đức Bùi, Head of Engineering tại Cloudthinker**, chia sẻ về việc tích hợp AI vào toàn bộ vòng đời phát triển phần mềm. Con số ông đưa ra khá ấn tượng: một nhóm khoảng 5–6 người hoàn tất gần **3.000 merge request trong một tháng**, tức khoảng 100 mỗi ngày, tăng gấp 3 lần tháng trước, phần lớn do AI thực hiện.

Ông phân loại doanh nghiệp thành ba nhóm: startup còn e ngại đầu tư cho AI, big tech thận trọng vì lo AI làm hỏng hệ thống, và các công ty đang chi khoảng **200–400 USD mỗi nhân viên** cho gói AI. Điểm thú vị là khi token không còn là rào cản, bài toán chuyển từ tối ưu chi phí sang khai thác tối đa năng suất.

#### AWS Lambda Web Functions

Phiên này giới thiệu khả năng xử lý đồng thời **128 request** và hỗ trợ HTTP gốc của Lambda, giúp giảm bớt lớp bộ chuyển đổi khi xây dựng ứng dụng web serverless. Có phần so sánh hiệu năng trực tiếp giữa Lambda và Docker trên EC2/ECS, khá hữu ích để hiểu khi nào nên dùng cái nào.

#### Amazon SQS và hệ thống bất đồng bộ

Phần này giải thích tại sao các hệ thống hiện đại cần xử lý bất đồng bộ và cách SQS giúp tách rời các thành phần. Liên quan trực tiếp đến nội dung tuần 7 trong worklog nên tôi theo dõi khá dễ.

#### Hành trình thực tập AWS của bạn Trần Minh Tuấn

Đây là phần tôi thấy thiết thực nhất. **Bạn Trần Minh Tuấn**, sinh viên FPT University, chia sẻ lộ trình học AWS sau 1,5 tháng thực tập.

Ba nguồn học bạn giới thiệu:
- **AWS Study Group**: lab từng bước bằng tiếng Việt, phù hợp để bắt đầu.
- **AWS Skill Builder**: Cloud Practitioner gồm 13 module, có Cloud Quest và Builder Labs.
- **AWS Builder Center**: cộng đồng, bài viết, hackathon và nhóm Student Builder.

Lộ trình gợi ý: học nền tảng trên Skill Builder → thực hành lab → ghi lại lỗi → làm dự án nhỏ → viết bài đăng Builder Center.

Mẹo quan trọng nhất bạn nhắc: **luôn cleanup tài nguyên sau mỗi lab**. Một bạn trong nhóm quên cleanup và hết 200 USD credit, thậm chí bill lên đến khoảng 760 USD trong một tuần. Nghe xong tôi mới hiểu tại sao mục "dọn dẹp tài nguyên" xuất hiện ở cuối mọi workshop.

#### Mã nguồn mở

Phần cuối hướng dẫn cách thực hiện đóng góp mã nguồn mở đầu tiên và duy trì thói quen đó theo thời gian. Tôi chưa bao giờ nghĩ đến việc này trước đây nên phần này mở ra hướng khá mới.

### Những điều rút ra

- Lộ trình học AWS không cần phức tạp: Skill Builder → lab → dự án → viết bài.
- Cleanup tài nguyên sau mỗi lab là thói quen bắt buộc, không phải tùy chọn.
- AI tăng năng suất mạnh nhất khi được tích hợp vào cả quy trình, không chỉ dùng để viết code.
- SQS và Lambda là hai dịch vụ đáng thực hành sâu hơn sau sự kiện này.

### Áp dụng vào công việc

- Theo lộ trình bạn Tuấn gợi ý: thực hành lab, ghi lại lỗi, rồi viết bài.
- Dọn dẹp tài nguyên AWS sau mỗi lần thực hành để kiểm soát chi phí.
- Tìm hiểu thêm về Lambda Web Functions trong dự án nhóm.
- Thử dùng AI ở nhiều bước trong quy trình làm việc, không chỉ lúc viết code.

### Trải nghiệm tại sự kiện

Community Day khác với Event 1 và 2 ở chỗ người nói không chỉ là chuyên gia doanh nghiệp mà còn có các bạn thực tập sinh như mình. Điều đó làm cho nội dung gần hơn với những vấn đề tôi đang gặp thực tế.

Phần tôi thấy có giá trị nhất là nghe bạn Tuấn chia sẻ. Khi người chia sẻ chỉ đi trước mình vài tuần, những gì họ nói cụ thể và áp dụng được ngay, không mang tính lý thuyết. Câu chuyện về 760 USD bill tôi chắc sẽ nhớ lâu hơn bất kỳ bài lab nào về AWS Cost Management.

### Một số hình ảnh sự kiện

![First Cloud AI Journey Community Day - Photo 1](/fcj-workshop-nhat/images/fcaj_community.jpg)
![First Cloud AI Journey Community Day - Photo 2](/fcj-workshop-nhat/images/aws_builder.jpg)
