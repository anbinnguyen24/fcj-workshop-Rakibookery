---
title: "Sự kiện 5"
date: 2026-09-12
weight: 5
chapter: false
pre: " <b> 4.5. </b> "
---

# Bài Thu hoạch: "Prove It - Agentic Cloud Investigation Series - Day 02: INVESTIGATE"

### Mục tiêu của sự kiện

- Nắm vững quy trình lọc nhiễu cảnh báo (*alert noise reduction*) để xác định chính xác tín hiệu nào thực sự đáng để điều tra trước khi kích hoạt AI Agent.
- Phân biệt rõ ràng giữa **Trigger** (tác nhân kích hoạt), **Root Cause** (nguyên nhân gốc rễ có mốc thời gian thay đổi) và **Contributing Factor** (yếu tố góp phần nhưng không có bằng chứng thay đổi).
- Thực hành kết nối **read-only AI Agent** vào cụm **Kubernetes** thông qua `kubeconfig` chỉ đọc (`get`, `list`, `watch`), xây dựng ít nhất hai giả thuyết cạnh tranh (*rival hypotheses*) cho một sự cố thực tế và tìm ra câu truy vấn duy nhất giúp loại trừ một giả thuyết.
- Hoàn thiện báo cáo điều tra sự cố (**Incident Report**) gồm 5 phần chuẩn mực, bảo mật dữ liệu nhạy cảm (*redaction*) và bảo vệ lập luận bằng *raw output*.

### Nội dung nổi bật

#### Tổng quan buổi học & Quy tắc phòng Lab (CloudThinker × FCAJ)

- **Thông tin tổ chức:** Diễn ra ngày **12/09/2026** tại Văn phòng AWS (Tầng 26, Bitexco Financial Tower, TP.HCM), đồng tổ chức bởi **CloudThinker** và **First Cloud AI Journey (FCAJ)** với sự dẫn dắt của anh **Huỳnh Hoàng Long** và chị **Nguyễn Anh Thư**.
- **Cấu trúc thời lượng 4 phần (110 phút):** **Learn 35 phút** (lý thuyết về lọc nhiễu & tư duy điều tra) → **Keynote 25 phút** (*The Integration Problem Was a Context Problem* – lý do Agent chỉ điều tra hiệu quả khi tiếp cận được đúng ngữ cảnh dữ liệu) → **Practice 30 phút** (thực hành liên tục không nghỉ giải lao) → **Share 20 phút** (trình bày và phản biện).
- **Quy tắc vận hành an toàn (Rules of the room):**
  - **Read-only tuyệt đối trên Kubernetes:** Kết nối cụm Kubernetes (ưu tiên môi trường *staging*) bằng Service Account `cloudthinker-reader` chỉ có quyền `get`, `list`, `watch` và **không được phép đọc Secrets**. Agent không thể restart, scale, deploy hay chỉnh sửa tài nguyên.
  - **Con người ra quyết định & Bảo mật dữ liệu:** Chủ cụm tự kết nối trên màn hình cá nhân, không áp dụng bất kỳ bản sửa lỗi nào lên hệ thống trong buổi lab, và bắt buộc ẩn (*redact*) Account ID, ARN, endpoint, hostname, dữ liệu khách hàng trước khi nộp báo cáo.

#### 8 nguyên lý cốt lõi trong phần Learn (35 phút)

1. **Không thể điều tra những gì không thể xếp hạng:**
   - Khi sự cố xảy ra, kỹ sư trực (*on-call*) thường bị ngợp bởi hàng loạt cảnh báo cùng lúc. Các cách xử lý truyền thống như tăng ngưỡng cảnh báo, tắt tiếng kênh chat (*mute*) hay mở thêm dashboard đều tạo ra điểm mù (*blind spot*). Quản trị tín hiệu đầu vào chính là bài toán governance của Day 01 áp dụng lên luồng cảnh báo.
2. **Giảm nhiễu theo từng lớp có thứ tự (Ordered Layers):**
   - Quy trình xử lý tín hiệu đi theo chuỗi: **Ingest → Suppress → Group → Classify & Route**.
   - Các lớp lọc nhiễu phổ biến chạy theo thứ tự ưu tiên gồm: **Deduplication** (loại bỏ sự kiện trùng lặp y hệt) → **Rate limit** (giới hạn tần suất từ một nguồn) → **Snooze** (tạm ẩn có chủ đích) → **Prior verdict** (mẫu cảnh báo đã từng được xác nhận là nhiễu) → **Flapping** (chỉ số dao động liên tục qua ngưỡng) → **Cascade** (hệ quả dây chuyền từ một sự cố gốc đã biết). Trên CloudThinker, cơ chế **Signals** tự học từ các kết luận trước đó để tự động triệt tiêu các mẫu nhiễu lặp lại.
3. **Mọi quy tắc ẩn cảnh báo đều cần "lối thoát hiểm" (Escape Hatch):**
   - Việc tắt tiếng vĩnh viễn sẽ che giấu sự cố thật. Do đó, thời gian ẩn của một mẫu nhiễu cần tăng dần theo chu kỳ để hệ thống kiểm tra lại (**6 giờ → 24 giờ → 7 ngày**), đồng thời các sự kiện mức độ **Critical/High** luôn được ưu tiên đi xuyên qua (*bypass*) bộ lọc rate limit và prior verdict.
4. **Giảm nhiễu giúp việc dùng AI Agent trở nên khả thi về chi phí:**
   - Gọi Agent đi điều tra nguyên nhân gốc rễ (RCA) rất tốn kém. Trước khi kích hoạt Agent, nhóm tín hiệu phải vượt qua 3 cổng kiểm soát: có ít nhất một tín hiệu cần hành động (*actionable*), có yếu tố mới chứ không phải lặp lại đơn thuần, và không trùng với một cuộc điều tra vừa diễn ra trong thời gian *cooldown*.
5. **Chia nhỏ câu hỏi, không chia nhỏ công việc (Split the question, not the work):**
   - Một cuộc điều tra chuẩn xác phải tách thành các **giả thuyết (hypotheses)** đủ rõ ràng để một câu truy vấn có thể bác bỏ chúng. Kỹ năng cốt lõi là tìm ra **câu truy vấn duy nhất cho kết quả khác nhau tùy thuộc vào giả thuyết nào đúng** — đây chính là truy vấn giúp loại trừ giả thuyết sai (*Ruled out*), thay vì chỉ đi tìm dữ liệu củng cố thiên kiến ban đầu.
6. **Thứ tự thời gian không phải là bằng chứng nhân quả:**
   - Cần tránh 3 ngộ nhận phổ biến: *After isn't because* (sự kiện A xảy ra trước B nhưng không có đường dẫn liên kết), *Both are symptoms* (hai chỉ số cùng tăng do một tác nhân thượng nguồn khác), và *The trigger is gone* (tác nhân ban đầu như *database failover* đã kết thúc từ lâu, nhưng hệ thống vẫn chậm do cơ chế *retry* không giới hạn từ phía client tự tạo ra tải mới).
7. **Nguyên nhân gốc rễ (Root Cause) là tài nguyên có sự thay đổi cấu hình:**
   - Một đồ thị nhân quả (*Causal Graph*) gồm 5 loại nút: **Trigger** (sự kiện châm ngòi), **Root cause** (tài nguyên duy nhất có cấu hình lệch khỏi baseline hoặc phiên bản trước — bắt buộc xác định được mốc thời gian thay đổi như `creationTimestamp` hay `revision history`), **Contributing factor** (điều kiện góp phần nhưng không chứng minh được thời điểm thay đổi, ví dụ thiếu *circuit breaker*), **Impact** (thiệt hại thực tế phía người dùng) và **Recovery** (yếu tố giúp khôi phục). Tài nguyên biểu hiện lỗi nặng nhất thường chỉ là nạn nhân (*victim*), không phải nguyên nhân gốc.
8. **Hệ thống tự chấm điểm cho chính mình không chứng minh được điều gì:**
   - Mọi kết luận phải được bảo chứng bằng bằng chứng truy xuất được (ứng với các mức của CloudThinker: **Strong evidence / Verified**, **Probable / Inferred**, **Possible / Assumed**, và **Blocked** khi không đủ quyền đọc). Khi tắt tính năng *AI auto-investigate*, hệ thống chỉ gom nhóm sự cố ở trạng thái *Open* và chờ con người chủ động bấm *Investigate*.

#### Thực hành điều tra sự cố Kubernetes (30 phút Practice)

- **Bối cảnh bài toán:** Sự cố *"Hotel Search Degradation After Traffic Recovery"* — người dùng phản ánh tìm kiếm khách sạn bị chậm hoặc không trả về kết quả sau khi lưu lượng truy cập phục hồi, mặc dù các dashboard giám sát hệ thống vẫn báo trạng thái khỏe mạnh (*healthy*).
- **Quy trình thực hành 5 chặng (không nghỉ giải lao):**
  - **T+00:** Tải file `cloudthinker-kubeconfig.yaml` lên CloudThinker, tắt quyền ghi và mở phiên chat kiểm tra tổng quan cụm Kubernetes.
  - **T+05:** Viết câu hỏi sự cố (*Incident question*) xác định rõ: *cái gì hỏng, ảnh hưởng tới ai, từ khi nào* cùng danh sách tài nguyên bị **Blocked** (ví dụ: *Secrets*).
  - **T+10:** Xây dựng ít nhất **02 giả thuyết cạnh tranh** đều phù hợp với dữ liệu hiện tại (ví dụ: *Giả thuyết 1:* Pod `search-api` thiếu CPU khi traffic tăng trở lại; *Giả thuyết 2:* Bản cập nhật mới của `search-api` làm giảm kích thước bộ nhớ đệm `CACHE_SIZE`).
  - **T+18:** Chạy câu truy vấn phân tách hai giả thuyết và lưu lại *raw output* (ví dụ: kiểm tra mức sử dụng CPU của pod `search-api` từ 14:00 cho thấy luôn dưới 40% giới hạn → loại bỏ Giả thuyết 1; đối chiếu lịch sử Deployment phát hiện `search-api` revision 7 tạo lúc 14:02 đã giảm `CACHE_SIZE` → giữ lại Giả thuyết 2).
  - **T+25:** Hoàn thiện và nộp báo cáo **Incident Report** theo cấu trúc 5 phần: *(01) Incident question & scope*, *(02) Hypotheses (kèm truy vấn loại trừ)*, *(03) Key evidence (Source, Scope, Time & Nhãn)*, *(04) Mechanism (cơ chế gây lỗi & mắt xích chưa chứng minh được)*, và *(05) Root cause vs Contributing factors*.

#### Phiên chia sẻ & Phản biện (20 phút Share)

- Các nhóm xung phong trình bày trong **5 phút** (**3 phút** trình bày cơ chế gây lỗi, các giả thuyết và câu truy vấn loại trừ; **2 phút** hỏi đáp cùng cả phòng).
- Cả lớp cùng so sánh cách tiếp cận trên cùng một cụm Kubernetes: tại sao cùng một quyền truy cập nhưng các nhóm lại đưa ra những giả thuyết và góc nhìn bằng chứng khác nhau.

### Những kiến thức rút ra

- **Tư duy phản biện khoa học (Falsification over Confirmation):** Khi điều tra sự cố với AI, không chấp nhận câu trả lời tự tin đầu tiên của Agent. Phải ép Agent đưa ra ít nhất hai giả thuyết đối lập và tự thiết kế câu truy vấn để **bác bỏ** một giả thuyết thay vì chỉ tìm bằng chứng thuận chiều.
- **Định danh nguyên nhân gốc rễ bằng mốc thời gian:** Muốn khẳng định một tài nguyên là *Root cause*, bắt buộc phải chứng minh được sự thay đổi của nó theo thời gian (revision, timestamp). Mọi yếu tố nghi ngờ khác không gắn được mốc thời gian thay đổi đều phải xếp trung thực vào nhóm *Contributing factor*.
- **Đứng từ trải nghiệm người dùng thay vì chỉ nhìn Dashboard:** Dashboard báo xanh không có nghĩa là hệ thống không lỗi; mọi cuộc điều tra phải bắt đầu từ tác động thực tế lên người dùng cuối (*Impact*).
- **Kiểm soát chi phí vận hành Agent từ tầng tín hiệu:** Giảm nhiễu cảnh báo (dedup, rate limit, snooze, cascade suppression) là điều kiện tiên quyết trước khi đưa AI Agent vào quy trình trực sự cố tự động.

### Trải nghiệm tại sự kiện

Buổi thực hành **Prove It - Day 02: INVESTIGATE** mang lại trải nghiệm mô phỏng trực sự cố (*on-call incident response*) cực kỳ chân thực với áp lực thời gian 30 phút liên tục không nghỉ.

- **Điểm ấn tượng nhất:** Tình huống *"Dashboard báo khỏe mạnh nhưng người dùng vẫn gặp lỗi"* cùng bài toán phân biệt giữa *Trigger* (traffic recovery) và *Root cause* (bản deploy cấu hình cache mới) giúp rèn luyện tư duy điều tra sắc bén, tránh rơi vào bẫy suy diễn theo thứ tự thời gian.
- **Kỹ năng thực chiến tích lũy:** Biết cách cấu hình quyền chỉ đọc an toàn cho Kubernetes (`get`, `list`, `watch`, loại trừ `Secrets`), cách chất vấn AI Agent để bóc tách *raw output* làm bằng chứng, và sẵn sàng hành trang thuật ngữ cũng như phương pháp luận để bước vào vòng thi đấu **Day 03: Prove It Arena**.

### Hình ảnh sự kiện

![Prove It Day 02 - Photo 1](/fcj-workshop-nhat/images/prove_it_day02_1.jpg)
![Prove It Day 02 - Photo 2](/fcj-workshop-nhat/images/prove_it_day02_2.jpg)