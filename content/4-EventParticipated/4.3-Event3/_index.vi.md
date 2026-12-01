---
title: "Sự kiện 3"
date: 2026-09-19
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Bài Thu hoạch: "Prove It - Agentic Cloud Investigation Series - Day 03: OPERATE (Prove It Arena)"

### Mục tiêu của sự kiện

- Vận dụng toàn bộ kỹ năng quản trị AI Agent (**Day 01: Govern**) và điều tra nguyên nhân gốc rễ (**Day 02: Investigate**) vào môi trường thi đấu thực chiến dưới áp lực thời gian cao.
- Thực hiện đánh giá kiến trúc đám mây toàn diện dựa trên **5 trụ cột AWS Well-Architected Framework** (Vòng 1) và truy vết nguyên nhân gốc rễ của một sự cố trực tiếp trên môi trường hoàn toàn lạ (Vòng 2).
- Rèn luyện kỹ năng tối ưu hóa báo cáo kỹ thuật (**Investigation Dossier**) theo chuẩn bằng chứng nghiêm ngặt (*Verified, Inferred, Assumed, Blocked*), tận dụng phản hồi từ **AI Judge** để cải thiện chất lượng lập luận qua từng phiên bản.
- Hoàn thiện bộ 3 sản phẩm thực hành (*Portfolio Artifacts*) để nhận chứng nhận kỹ năng (**Agentic Cloud Operator**) và tranh tài cho danh hiệu **Prove It Champion / Runner-up** cùng cơ hội tham gia **CloudThinker Ambassador Program**.

### Nội dung nổi bật

#### Tổng quan đấu trường & Luật chơi (Prove It Arena)

- **Thông tin tổ chức:** Diễn ra ngày **19/09/2026** đồng thời tại 3 miền (TP.HCM tại Văn phòng AWS – Tầng 26 Bitexco Financial Tower, Hà Nội và Đà Nẵng), khép lại chuỗi workshop **CloudThinker × FCAJ**.
- **Bối cảnh & Quy tắc thi đấu:**
  - Mỗi đội (1–4 thành viên) truy cập nền tảng `arena.cloudthinker.io` bằng mã đội (*team join code*) để tiếp nhận **hai môi trường Cloud hoàn toàn lạ** mà không cần tự cấu hình credentials.
  - **Read-only tuyệt đối & Không thực thi thay đổi:** AI Agent chỉ được phép kiểm tra tài nguyên, cấu hình, telemetry và log (không được sửa đổi hạ tầng hay đọc Secrets). Mọi giải pháp đề xuất trong báo cáo đều phải gắn với người chịu trách nhiệm phê duyệt (*owner*).
  - **Bảo mật dữ liệu (*Redaction*):** Bắt buộc ẩn Account ID, ARN, endpoint, hostname và dữ liệu khách hàng trong file báo cáo trước khi nộp.
- **Lịch trình 150 phút của ngày thi đấu:**
  1. **Leadership Intro & Briefing (20 phút):** Khai mạc, phổ biến luật chơi, đồng hồ đếm ngược và bảng xếp hạng.
  2. **Community Share (30 phút):** Ba đội đại diện từ 3 thành phố trình bày báo cáo xuất sắc của Day 01 & Day 02; các đội tiến hành đăng nhập vào Arena.
  3. **Round 1 – Find the Gaps (25 phút · 30 điểm):** Đánh giá hệ thống read-only theo 5 trụ cột Well-Architected; bảng điểm hiển thị công khai (*public board*).
  4. **Break (10 phút):** Đóng cổng nộp bài Vòng 1.
  5. **Round 2 – Find the Cause (45 phút · 70 điểm):** Điều tra sự cố thực tế và truy vết nguyên nhân gốc rễ; bảng điểm Vòng 2 bị khóa (*hidden board*) cho đến phút công bố kết quả.
  6. **Reveal and Close (20 phút):** Mở khóa điểm số, ban tổ chức giải đáp đáp án chuẩn và vinh danh **Prove It Champion** cùng **Runner-up** tại mỗi khu vực.

#### Cơ chế chấm điểm của AI Judge & Chiến thuật nộp bài

- **Quy trình chấm điểm tự động:**
  - Mỗi vòng thi nộp duy nhất **01 file báo cáo Markdown (`report.md`)**. Thao tác lưu nháp (**Save version**) là miễn phí và không giới hạn.
  - Mỗi đội có tối đa **03 lượt chấm điểm chính thức (`Mark final & grade`)** cho mỗi vòng, với thời gian chờ (**cooldown**) **3 phút** giữa các lần nộp.
  - **AI Judge** chấm mỗi bản nộp chính thức **3 lần độc lập và lấy điểm trung vị (median)**, trả về tổng điểm kèm một ghi chú nhận xét ngắn gọn (không tiết lộ đáp án và không tự kiểm tra môi trường thay đội thi).
  - Hệ thống lấy **điểm cao nhất** trong các lượt nộp chính thức; nếu bằng điểm, đội có lượt chốt điểm sớm hơn sẽ xếp trên (*tie-break*).
- **Chiến thuật "Chốt bản nháp đầu tiên thật sớm":**
  - Nộp bản `Mark final & grade` đầu tiên ngay ở mốc **T+10** (Vòng 1) và **T+25** (Vòng 2) thay vì đợi đến phút cuối. Nhận xét từ AI Judge ở lượt đầu tiên là nguồn phản hồi duy nhất giúp đội nhận ra lỗ hổng bằng chứng để nâng điểm ở lượt thứ 2 và thứ 3.

#### Chi tiết 2 Vòng thi đấu & Cấu trúc Báo cáo chuẩn

- **Vòng 1: Find the Gaps (25 phút – 30% tổng điểm):**
  - **Mục tiêu:** Khảo sát môi trường lạ qua 5 trụ cột của **AWS Well-Architected Framework** (*Cost Optimization, Security, Performance Efficiency, Reliability, Operational Excellence*), tách bạch rủi ro thực sự có *raw output* chứng minh với các cảnh báo giả.
  - **Cấu trúc báo cáo 3 phần:**
    - `01. What we looked at`: Phạm vi môi trường đã quét và các phần bị từ chối quyền đọc (**Blocked**).
    - `02. What we would fix`: Các phát hiện xếp theo mức độ tác động giảm dần, nêu rõ trụ cột, bằng chứng (*Source, Scope, Time*) và nhãn (*Verified / Inferred / Assumed*).
    - `03. What needs a person`: Thay đổi cần con người phê duyệt (kèm danh tính *owner*) và các phát hiện chủ động loại bỏ (*dropped*) kèm lý do.
- **Vòng 2: Find the Cause (45 phút – 70% tổng điểm):**
  - **Mục tiêu:** Xuất phát từ triệu chứng phía người dùng (bỏ qua bẫy dashboard báo *healthy*), đặt câu hỏi sự cố (*cái gì hỏng, cho ai, từ khi nào*), lập ít nhất **02 giả thuyết cạnh tranh (H1, H2)** và tìm ra phép đo/truy vấn duy nhất bác bỏ giả thuyết sai.
  - **Cấu trúc báo cáo 5 phần:**
    - `01. Question and scope`: Định nghĩa sự cố và giới hạn quyền truy cập.
    - `02. Hypotheses, one ruled out`: Trình bày H1, H2 cùng truy vấn và mốc thời gian đã loại trừ giả thuyết sai.
    - `03. Evidence`: Dữ liệu gốc (*Source, Scope, Time*) gắn nhãn chuẩn xác.
    - `04. Mechanism`: Chuỗi nhân quả từ triệu chứng đến tài nguyên thay đổi, chỉ rõ mắt xích chưa thể chứng minh (*unproven edge*).
    - `05. Root cause and response`: Chỉ định đúng tài nguyên có **mốc thời gian thay đổi cấu hình (dated change)** làm *Root cause*, tách bạch với các điều kiện không xác định được ngày thay đổi (*Contributing factors*), kèm phương án khắc phục, người duyệt và bước kiểm chứng sau sửa lỗi.

### Những kiến thức rút ra

- **Giá trị của vòng lặp phản hồi sớm (Fast Feedback Loop):** Trong cả thi đấu lẫn vận hành thực tế, việc đưa ra một bản đánh giá có cấu trúc sớm để nhận phản biện (từ AI Judge hoặc đồng nghiệp) giá trị hơn nhiều so với việc ôm dữ liệu viết đến phút chót mà không có kiểm chứng.
- **Chất lượng vượt trội số lượng:** Một phát hiện được chứng minh chặt chẽ bằng *raw output*, có *Source – Scope – Time* rõ ràng luôn đạt điểm cao hơn nhiều nhận định suy đoán dàn trải.
- **Sự trung thực kỹ thuật được đánh giá cao:** Chủ động ghi nhận các vùng bị **Blocked**, các mắt xích chưa chứng minh được trong chuỗi nhân quả, hoặc kết luận *"chưa đủ bằng chứng"* kèm đầy đủ log kiểm tra là dấu hiệu của một kỹ sư vận hành chuyên nghiệp.
- **Phân định rạch ròi Root Cause và Response:** Một đề xuất xử lý sự cố hoàn chỉnh không bao giờ chỉ gọi tên triệu chứng, mà phải chỉ ra **thay đổi cụ thể, người có thẩm quyền phê duyệt (*owner*) và phép kiểm tra xác nhận hệ thống đã phục hồi**.

### Trải nghiệm tại sự kiện

**Prove It Arena (Day 03)** là một trải nghiệm bùng nổ và kịch tính, gói gọn toàn bộ tinh hoa của chuỗi 3 buổi workshop vào 70 phút thi đấu trực tiếp trên đấu trường thời gian thực.

- **Điểm ấn tượng nhất:** Cảm giác chạy đua với đồng hồ trong Vòng 2 khi bảng điểm bị khóa, cả nhóm phải phân vai nhịp nhàng giữa việc điều khiển AI Agent truy vấn log, phản biện giả thuyết chéo và biên tập báo cáo Markdown để tối ưu từng điểm số từ AI Judge.
- **Thành quả đạt được:** Hoàn thành trọn vẹn chuỗi 3 ngày thực hành với đầy đủ 3 sản phẩm *Portfolio Artifacts* (*Agentic Cloud Review*, *Incident Report*, *Investigation Dossier*), nắm vững bộ phương pháp luận làm việc với AI Agent an toàn, có kiểm soát và có bằng chứng trên hạ tầng Cloud & Kubernetes.

### Hình ảnh sự kiện

![Prove It Day 03 Arena - Photo 1](/images/event6.jpg)
![Prove It Day 03 Arena - Photo 2](/images/event61.jpg)
![Prove It Day 03 Arena - Photo 3](/images/event62.jpg)
![Prove It Day 03 Arena - Photo 4](/images/event63.jpg)
