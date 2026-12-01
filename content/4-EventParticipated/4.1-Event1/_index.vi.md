---
title: "Sự kiện 4"
date: 2026-09-05
weight: 4
chapter: false
pre: " <b> 4.4. </b> "
---

# Bài thu hoạch: "Prove It - Agentic Cloud Investigation Series - Day 01: GOVERN"

### Mục tiêu sự kiện

- Hiểu rõ sự khác biệt giữa việc chạy AI Agent trên mã nguồn và trên hạ tầng Cloud thực tế.
- Nắm vững 5 nguyên lý cốt lõi về kiểm soát AI Agent: thiết lập ranh giới vận hành (*boundary*), phân quyền tầng IAM, cơ chế phê duyệt (*Approvals*) và chuẩn hóa bằng chứng (*Evidence*).
- Thực hành kết nối **read-only AI Agent** vào tài khoản AWS thực tế thông qua CloudThinker, khảo sát tối ưu hóa hệ thống (chi phí, bảo mật, độ tin cậy, hiệu năng) và gắn nhãn mức độ tin cậy cho từng phát hiện.
- Hoàn thiện báo cáo tối ưu hóa **Agentic Cloud Review** theo chuẩn bảo mật (che giấu thông tin nhạy cảm) và bảo vệ kết luận dựa trên dữ liệu gốc (*raw output*).

### Điểm nổi bật của sự kiện

#### Tổng quan chuỗi sự kiện & Quy tắc phòng Lab (CloudThinker × FCAJ)

- **Thông tin tổ chức:** Đồng tổ chức bởi **CloudThinker** và **First Cloud AI Journey (FCAJ)** tại Văn phòng AWS (Tầng 26, Bitexco Financial Tower, TP.HCM), dẫn dắt bởi anh **Huỳnh Hoàng Long** và chị **Nguyễn Anh Thư**.
- **Cấu trúc thời lượng 150 phút:** **35 phút Learn** (lý thuyết nền tảng) → **95 phút Practice** (thực hành nhóm và nghỉ giải lao 10 phút) → **20 phút Share** (trình bày và phản biện).
- **Nguyên tắc vận hành an toàn (Rules of the room):**
  - **Read-only tuyệt đối:** Kết nối tài khoản AWS (ưu tiên môi trường *staging/sandbox*) bằng IAM Role chỉ đọc (`ReadOnlyAccess`) và tắt công tắc **Allow writes** trên CloudThinker.
  - **Bảo mật thông tin xác thực & dữ liệu:** Chủ tài khoản tự kết nối trên màn hình cá nhân, không chia sẻ *credentials*. Bắt buộc ẩn (*redact*) Account ID, ARN, endpoint, hostname và dữ liệu khách hàng trước khi nộp hoặc trình chiếu báo cáo.
  - **Con người ra quyết định:** *The agent recommends. People decide.* Không thực hiện bất kỳ thay đổi trực tiếp nào lên hạ tầng trong suốt buổi lab.

#### 5 nguyên lý cốt lõi trong phần Learn (35 phút)

1. **Agent là sự kết hợp giữa Model và Environment:**
   - Agent vận hành theo vòng lặp: *hành động → quan sát kết quả → hành động tiếp → kiểm tra → dừng*.
   - **Model** quyết định gọi tool nào, truyền input gì và khi nào xong việc; nhưng **Environment** mới là nơi quyết định tool nào tồn tại, quyền hạn tới đâu và hành động đó có thể hoàn tác hay không.
2. **Cloud không có ranh giới workspace đơn lẻ:**
   - Khác với một thư mục code trên máy cá nhân, Cloud trải rộng trên nhiều account, region và role. Khi Agent không báo cáo về một tài nguyên nào đó, không có nghĩa là tài nguyên đó không tồn tại — rất có thể IAM Role hiện tại không có quyền nhìn thấy.
   - Trên CloudThinker, ranh giới nằm ở hai lớp bên ngoài Agent: **AWS IAM Role** (quyết định API call nào được phép chạy) và **Approvals** (quyết định hành động nào phải chờ con người duyệt).
3. **Tự động phê duyệt (Auto-approve) cần mục tiêu rõ ràng:**
   - Khi có người trực tiếp prompt, AI reviewer có ngữ cảnh để chặn các hành động nguy hiểm. Nhưng khi hệ thống chạy tự động (ví dụ cảnh báo lúc 3 giờ sáng), ý định vận hành bắt buộc phải được văn bản hóa thông qua: **Runbook** (làm gì), **Boundary** (giới hạn tới đâu), **Permission** (được phép làm gì), **Human approval** (ai ký duyệt bước không thể hoàn tác) và **Audit log** (chuyện gì đã xảy ra).
4. **Một lời gọi công cụ (Tool Call) đi qua nhiều lớp kiểm soát:**
   - Dòng chảy đi qua 5 lớp: **Agent** (đề xuất hành động) → **Sandbox** (chỉ bảo vệ máy cá nhân, không bảo vệ Cloud) → **Permission mode / Approvals** (quy tắc & chế độ Manual/Auto) → **IAM Role** (lớp thực sự bảo vệ tài khoản AWS) → **Resource** (thực thi lệnh).
5. **Mọi nhận định về Cloud đều cần Source, Scope, Time và Nhãn bằng chứng:**
   - Mỗi phát hiện phải trả lời được 3 câu hỏi: **Source** (gọi lệnh gì, đính kèm *raw output*), **Scope** (account, region, role nào) và **Time** (kiểm tra lúc mấy giờ).
   - Phân loại từng nhận định theo 4 nhãn:
     - **Verified** (*Strong evidence*): Được chứng minh trực tiếp bởi *raw output* → Có thể hành động.
     - **Inferred** (*Probable*): Suy luận logic từ một dữ kiện đã xác minh → Cần kiểm tra lại trước khi dùng.
     - **Assumed** (*Possible*): Chưa có dữ liệu chứng minh → Phải kiểm chứng thêm hoặc loại bỏ.
     - **Blocked**: IAM Role bị từ chối quyền truy cập nên không thể kiểm tra → Ghi nhận vào báo cáo như một kết quả hợp lệ.

#### Quy trình thực hành & Cấu trúc báo cáo (95 phút Practice)

- **Lộ trình thực hành theo nhóm:**
  - **T+0 (10 phút):** Tạo workspace chung, mời thành viên và viết phạm vi nhiệm vụ giới hạn (*Bounded task*), xác định rõ câu hỏi mục tiêu (*Question*) và điểm dừng bắt buộc (*Stop*).
  - **T+10 (10 phút):** Chạy script trên AWS CloudShell để tạo IAM Role `ReadOnlyAccess`, dán Role ARN vào CloudThinker, tắt **Allow writes** và kiểm tra kết nối.
  - **T+20 (25 phút):** Khai thác Agent để thu thập *raw output* trên 4 khía cạnh: *Cost, Security, Reliability, Performance*. Luôn yêu cầu Agent chỉ rõ tài nguyên, region, API call và những phần bị từ chối quyền đọc (*denied*).
  - **T+45 (10 phút):** Nghỉ giải lao (giữ nguyên phiên chat để bảo toàn *audit trail*).
  - **T+55 (40 phút):** Đối chiếu *raw output* từ từng bước gọi lệnh của Agent, gắn nhãn từng nhận định và hoàn thiện file báo cáo nhóm.
- **3 phần bắt buộc của báo cáo tối ưu hóa (Agentic Cloud Review):**
  - **01. What you looked at:** Phạm vi account, các region đã quét, IAM role sử dụng và danh sách các dịch vụ/dữ liệu bị **Blocked** (ví dụ: *Cost Explorer* chưa bật).
  - **02. What you'd optimize:** Danh sách phát hiện xếp theo mức độ tác động từ lớn đến nhỏ, đi kèm đầy đủ *Source, Scope, Time* và nhãn (*Verified / Inferred / Assumed / Blocked*).
  - **03. What happens next:** Các đề xuất thay đổi cần con người phê duyệt trước khi thực thi và các phát hiện đã chủ động loại bỏ (*dropped*) kèm lý do.

#### Phiên chia sẻ & Đánh giá kết quả (20 phút Share)

- Các nhóm tiêu biểu (đặc biệt là các nhóm chạy trực tiếp trên tài khoản AWS của chính mình) trình bày trong **5 phút** trực tiếp từ file báo cáo và *raw output* (không dùng slide): **2 phút** cho *Scope & phát hiện quan trọng nhất*, **2 phút** cho *Bằng chứng & các mục đã loại bỏ*, và **1 phút** cho *Các hạng mục cần phê duyệt*.
- Cả phòng cùng đánh giá mức độ thuyết phục của bằng chứng theo 4 trạng thái quyết định: **Observe** (tiếp tục theo dõi), **Recommend** (đề xuất cho chủ sở hữu hệ thống), **Request approval** (sẵn sàng triển khai, chờ người duyệt) và **Stop** (loại bỏ vì thiếu căn cứ).

### Những điều rút ra

#### Tư duy làm việc với AI Agent

- **Độ tin cậy của phát hiện phụ thuộc vào mắt xích yếu nhất:** Một chuỗi suy luận dài của AI chỉ cần một bước trung gian chưa được kiểm chứng thì toàn bộ kết luận chỉ dừng ở mức *Inferred*. Trả lời *"không đủ bằng chứng"* hoặc chủ động loại bỏ một giả định sai là kết quả tốt, tốt hơn nhiều so với việc giữ lại một nhận định thiếu căn cứ.
- **Sự im lặng của Agent không đồng nghĩa với an toàn:** Nếu Agent không báo lỗi ở một dịch vụ, cần kiểm tra ngay xem IAM Role có bị *Blocked* ở dịch vụ đó hay không trước khi kết luận hệ thống ổn định.

#### Góc nhìn kỹ thuật

- **Tách bạch lớp bảo vệ:** Sandbox trên máy tính cá nhân không thể bảo vệ hạ tầng đám mây; nguyên tắc *Least Privilege* ở tầng **IAM Role** kết hợp với cơ chế **Approvals** mới là chốt chặn an toàn thực sự.
- **Lưu vết kiểm toán (Audit Trail):** Việc lưu trữ nguyên văn lệnh gọi API (*input*) và dữ liệu trả về (*raw output*) kèm mốc thời gian là yếu tố sống còn để kiểm chứng chéo kết quả của AI.

### Áp dụng vào công việc

- Thiết lập ranh giới nhiệm vụ (*Bounded task*: mục tiêu rõ ràng, giới hạn công cụ, điểm dừng cụ thể) mỗi khi sử dụng AI Agent để rà soát hạ tầng AWS hoặc Kubernetes.
- Bắt buộc cấu hình **Read-only IAM Role** và tắt quyền ghi (*Allow writes*) ở giai đoạn khảo sát, chẩn đoán sự cố; chỉ mở quyền thực thi khi có quy trình phê duyệt của con người.
- Áp dụng hệ thống 4 nhãn (**Verified, Inferred, Assumed, Blocked**) và bộ ba thông tin (**Source, Scope, Time**) vào các báo cáo phân tích lỗi, kiểm toán bảo mật và tối ưu chi phí hệ thống.
- Chuẩn bị kiến thức về Kubernetes và phương pháp điều tra nguyên nhân gốc rễ (*Root Cause Analysis*) cho buổi tiếp theo: **Day 02 – INVESTIGATE**.

### Trải nghiệm tại sự kiện

Buổi thực hành **Prove It - Day 01: GOVERN** tại văn phòng AWS (Bitexco Financial Tower) mang lại góc nhìn thực chiến và kỷ luật khi đưa AI Agent vào môi trường Cloud thực tế.

#### Điểm ấn tượng nhất

- Cách thiết kế bài lab gắn liền với tài khoản AWS thật giúp thấy rõ sự khác biệt giữa việc hỏi đáp thông thường với LLM và việc kiểm soát một Agent có khả năng gọi API thực tế.
- Quy trình tự kiểm chứng (*self-audit*) từng dòng trả lời của Agent bằng *raw output* giúp loại bỏ hoàn toàn tâm lý phụ thuộc mù quáng vào sự tự tin của AI.

#### Bài học rút ra

- Trong vận hành hệ thống đám mây với sự hỗ trợ của AI, năng lực quan trọng nhất của kỹ sư là **thiết lập rào cản an toàn trước khi cấp quyền** và **bảo vệ mọi quyết định bằng bằng chứng có thể truy xuất**.

### Một số hình ảnh sự kiện

![Prove It Day 01 - Photo 1](/images/event4.jpg)
![Prove It Day 01 - Photo 2](/images/event41.jpg)
![Prove It Day 01 - Photo 3](/images/event42.jpg)
![Prove It Day 01 - Photo 4](/images/event43.jpgg)