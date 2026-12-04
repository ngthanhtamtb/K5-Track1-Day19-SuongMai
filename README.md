# K5-Track1-Day19-SuongMai — Three Prototypes, One Next Change

> **Nhóm:** SuongMai  
> **Danh sách thành viên:** Xem chi tiết tại [TEAM.md](./TEAM.md)

---

## 1. Case của nhóm
- **Case bài toán nghiên cứu (giữ từ Ngày 17):** **Case 5 — Ghi chú: Gom việc từ ghi chú**  
  Trong bối cảnh người dùng ghi nhanh nhiều mẩu thông tin (chữ, ảnh chụp màn hình, tin nhắn tự gửi) trong ngày, bài toán đặt ra là làm sao giúp họ nhận diện đúng các đầu việc cần làm, nắm được hạn chót và có điểm nhắc/rà lại phù hợp (có thể sửa, xoá hoặc bỏ nhắc) để không bị sót việc hay trễ hạn.
- **Dữ kiện thực tế từ Ngày 17 (Evidence Continuity):**
  - *Tìm lại ghi chú chữ không phải nút thắt chính:* 2/3 người (Trịnh Gia Huy, Nguyễn Huy Tấn) tìm lại ghi chú chữ/tin nhắn tự gửi khá nhanh vì hiển thị theo ngày hoặc ở trang đầu; chỉ Minh mất **7–8 phút** khi đầu việc nằm trong **ảnh chụp màn hình** lẫn giữa ảnh slide.
  - *Thiếu thói quen rà lại & thiếu điểm nhắc đúng lúc:* Không ai có thói quen rà lại cố định. Minh quên nộp bài đến 20:40 tối thứ Sáu (nộp muộn **6 phút**); Huy thừa nhận lên Google Calendar *"theo cảm hứng"* và *"hay thường bị quên hoặc bị miss các task"* khi task kéo dài nhiều ngày; Tấn chỉ mở lại *"lúc rảnh"* khi còn nhớ trong đầu. Khi Minh kịp đặt báo thức *"đóng tiền điện"* thì xử lý gọn.

---

## 2. Hypothesis Problem
> Phát biểu giả thuyết vấn đề chuẩn **5 thành tố** (Chặng 1 — Khoá từ Insight Summary Ngày 17):

- **Situation (Khi):** Đang bận/vội trong ngày và chỉ kịp lưu nhanh một đầu việc bằng ảnh chụp màn hình hoặc ghi chú/tin nhắn tự gửi sơ sài (chưa kịp đặt báo thức hay đưa vào lịch),
- **User (Người dùng mục tiêu):** sinh viên và người đi làm trẻ hay ghi nhanh việc lặt vặt trên điện thoại/laptop
- **Job (Việc cần làm):** gặp khó khi nhớ ra và quay lại xử lý đúng đầu việc đó trước hạn (hoặc theo dõi các task kéo dài nhiều ngày)
- **Barrier (Bởi vì):** họ không có thói quen rà lại ghi chú/ảnh chụp cố định cuối ngày, đầu việc bị phân mảnh nhiều kênh và thiếu điểm nhắc đúng lúc (đặc biệt khi lưu bằng ảnh chụp khó đọc lướt hoặc note quá sơ sài),
- **Consequence (Dẫn đến):** phải mất nhiều thời gian lục tìm khi sát giờ, bị trễ deadline hoặc bỏ sót (miss) task.

**Câu phát biểu Hypothesis Problem nhóm làm tiếp:**  
> Khi đang bận/vội trong ngày và chỉ kịp lưu nhanh một đầu việc bằng ảnh chụp màn hình hoặc ghi chú/tin nhắn tự gửi sơ sài (chưa kịp đặt báo thức hay đưa vào lịch), sinh viên và người đi làm trẻ hay ghi nhanh việc lặt vặt gặp khó khi nhớ ra và quay lại xử lý đúng đầu việc trước hạn (hoặc theo dõi task kéo dài nhiều ngày) bởi vì họ không có thói quen rà lại cố định cuối ngày và thiếu điểm nhắc đúng lúc (nhất là với ảnh chụp khó đọc lướt hoặc note sơ sài), dẫn đến mất công lục tìm khi sát giờ, trễ deadline hoặc bỏ sót task.

- **Bằng chứng từ Ngày 17 ủng hộ giả thuyết này (trích từ Insight Summary):**
  1. **Minh** *(phỏng vấn bởi Lê Tuấn Đạt `2A202603949`)*: Chụp màn hình tin nhắn Zalo khi vội và quên xem lại đến 20:40 tối thứ Sáu, mất 7–8 phút lướt ảnh slide giống nhau và nộp bài muộn 6 phút; ngược lại khi kịp đặt báo thức 19:00 *"đóng tiền điện"* thì không sót.
  2. **Trịnh Gia Huy** *(phỏng vấn bởi Nguyễn Thành Tâm `2A202603933`)*: Tìm lại tin nhắn tự gửi nhanh theo ngày nhưng thừa nhận lên Google Calendar *"theo cảm hứng"* và *"hay thường bị quên hoặc bị miss các task"* với các task kéo dài nhiều ngày do note sơ sài.
  3. **Nguyễn Huy Tấn** *(phỏng vấn bởi Đỗ Thanh Mai `2A202603862`)*: Ghi phân tán giữa app ghi chú điện thoại và Obsidian trên laptop, không có lịch rà lại cố định mà chỉ mở lại *"lúc rảnh"* khi còn nhớ.
- **Ẩn số then chốt chưa được chứng minh (cần buổi thử prototype trả lời):**
  - Với các đầu việc lưu vội (đặc biệt là ảnh chụp màn hình và note sơ sài), **cơ chế tương tác & mức độ tự trị nào giữa Người và AI** (AI tự động gom & đặt nhắc vs. AI đề xuất cho người dùng duyệt vs. người dùng tự chủ hoàn toàn với gợi ý nhẹ) giúp người dùng **nhớ ra đúng lúc mà vẫn tin tưởng, cảm thấy làm chủ (Agency) và không thấy bị làm phiền**, đồng thời xử lý được khi AI nhận diện sai hoặc thiếu ngữ cảnh?
  - *(Ẩn số bổ sung từ Ngày 17)*: Tần suất sót/trễ việc thực tế trong 7 ngày và hành vi với nhóm người dùng ngoài sinh viên.

---

## 3. Three Solution Options
Ba phương án A, B, C cùng giải quyết một bài toán và dùng chung 70% bối cảnh, nhưng phân kỳ rõ rệt về cơ chế tương tác và mức độ tự trị giữa Người và AI.  
*(Xem thiết kế chi tiết tại [three-option-design-sheet.md](./three-option-design-sheet.md) và danh sách link đầy đủ tại [prototype-link.md](./prototype-link.md))*

| Phương án | Cơ chế hoạt động & Mức độ tự trị Người–AI | Link trải nghiệm Prototype |
| :--- | :--- | :--- |
| **Option A — User-Led + In-line Assist** *(Tự trị thấp)* | Người dùng tự đánh dấu việc cần làm và chủ động bấm gọi AI khi cần trích xuất nội dung/hạn từ ảnh hoặc ghi chú. | [Stitch Project](https://stitch.google.com/projects/11634378402270337286) · [option-a.html](./prototypes/option-a.html) |
| **Option B — Inbox Cuối Ngày Co-Creation** *(Tự trị trung bình)* | Hệ thống gom ghi chú/ảnh trong ngày vào hàng đợi 20:00; AI soạn sẵn bản nháp việc & hạn để người dùng duyệt/sửa trước khi đặt nhắc. | [Stitch Project](https://stitch.google.com/projects/11634378402270337286) · [option-b.html](./prototypes/option-b.html) |
| **Option C — Autonomous Realtime Agent** *(Tự trị cao)* | AI tự động quét realtime khi có ghi chú/ảnh mới, tự tạo việc & đặt lịch nhắc; đẩy các mục mơ hồ sang *Human Escalation* để người dùng giám sát/hoàn tác. | [Stitch Project](https://stitch.google.com/projects/11634378402270337286) · [option-c.html](./prototypes/option-c.html) |

---

## 4. Đóng góp của từng thành viên
*(Mỗi thành viên viết 1 đoạn rõ ràng: Họ tên, Mã học viên, Option phụ trách, đóng góp vào Human–AI Decision Table và việc hỗ trợ đồng đội)*

- **Nguyễn Thành Tâm — `2A202603933`:**  
  Phụ trách **Option A (User-Led + In-line Assist)**; khởi tạo cấu trúc repo nhóm, tổng hợp dữ kiện Ngày 17 sang Hypothesis Problem 5 thành tố, xây dựng Comparison Contract và Human–AI Decision Table (4 trụ cột Expectation, Agency, Evidence, Recovery) cho cả 3 phương án; thiết kế & tách hoàn chỉnh mã nguồn prototype Option A đồng bộ với Google Stitch; trực tiếp điều phối Phiên 3 (Trịnh Gia Huy) và tổng hợp dữ liệu 3 phiên cùng quyết định Next Change cho nhóm.

- **Lê Tuấn Đạt — `2A202603949`:**  
  Phụ trách **Option B (Inbox Cuối Ngày Co-Creation)**; chuẩn bị kịch bản & bộ câu hỏi kiểm thử bám sát 6 luật điều phối cho Phiên 1 & Phiên 2, trực tiếp điều phối Phiên 2 (Minh) trên bộ prototype Stitch (`B → C → A`) và hoàn thiện phiếu ghi chép đối chiếu 4 tầng tư duy.

- **Đỗ Thanh Mai — `2A202603862`:**  
  Phụ trách **Option C (Autonomous Realtime Agent)**; trực tiếp điều phối Phiên 1 kiểm thử thực địa với Nguyễn Huy Tấn (thứ tự `C → A → B`), ghi nhận phản hồi chi tiết về ranh giới *Act/Ask* và chip chọn giờ nhanh làm cơ sở đối chiếu cho nhóm.

---

## 5. Dữ liệu kiểm thử & Bài học
*(Chi tiết từng phiên xem tại `prototype-feedback-[MãHV].md` và bản tổng hợp tại [group-feedback-synthesis.md](./group-feedback-synthesis.md))*

### Tóm tắt 3 phiên kiểm thử độc lập
- **Phiên 1 (Điều phối: Đỗ Thanh Mai — `2A202603862` · Người thử: Nguyễn Huy Tấn):** Thứ tự `C → A → B`. Ở Option C, người dùng hơi giật mình khi ghi chú đọc thêm (*Human-in-the-loop*) tự động bật lịch `10:00 CN`, và thấy bất tiện vì sửa giờ phải bấm `Hoàn tác`. Ở Option A, khựng giữa 2 bước tách biệt và thấy mỏi tay nếu ghi nhiều mẩu. Ở Option B, hoàn thành gọn gàng nhờ banner rõ ràng, tách sẵn `Nhiễu đã lọc (1)` và gắn badge vàng `Độ tự tin: Thấp`. Kết luận phiên: **chọn Option B**, góp ý bổ sung nút chọn giờ nhanh như C và cảnh báo việc gấp trước `20:00`.
- **Phiên 2 (Điều phối: Lê Tuấn Đạt — `2A202603949` · Người thử: Minh):** Thứ tự `B → C → A`. Ở Option B, người dùng đọc ngay banner *"Lịch nhắc chỉ bật sau khi bạn bấm Duyệt"*, khựng nhẹ 3–4s khi phải gõ tay giờ cho 2 mục thiếu hạn, chủ động mở tab `Nhiễu đã lọc (1)` kiểm tra lại ảnh slide rồi bấm xác nhận. Ở Option C, giật mình khi thấy 2 lịch tự bật sẵn (nhất là ghi chú đọc thêm bị đặt `10:00 CN`), phải kéo kiểm tra kỹ phần `AI đã tự đặt nhắc`, nhưng thích bộ chip chọn giờ nhanh. Ở Option A, khựng 3–4s lúc đầu và thấy thao tác lặp lại nhiều bước. Kết luận phiên: **chọn Option B**, đề xuất thêm chip chọn giờ nhanh như C vào ô thiếu hạn và cảnh báo nếu có việc gấp trước `20:00`.
- **Phiên 3 (Điều phối: Nguyễn Thành Tâm — `2A202603933` · Người thử: Trịnh Gia Huy):** Ở Option A, người dùng thử đi thử lại *"AI đọc hộ"* và *"Xoá gợi ý"* để kiểm chứng cơ chế, xem *"Không phải việc"* rồi đọc hướng dẫn minh chứng ở màn thông báo. Ở Option B, người dùng điền ngay vào các ô hạn còn trống, duyệt toàn bộ checklist rồi đặt lịch nhanh. Ở Option C, người dùng bị khựng trước nhiều nút chọn giờ, không hiểu một số lịch ở tab *"Đã đặt"* từ đâu ra nên chuyển qua lại 2 màn để đối chiếu lệch/mất rồi bấm Hoàn tác. Kết luận phiên: **thích UI hiện hết đầu việc của B nhưng muốn tính năng tự đặt lịch của C**.

### Bảng tổng hợp 3 phiên
| Tiêu chí quan sát | Option A | Option B | Option C |
| :--- | :--- | :--- | :--- |
| Khả năng tự hoàn thành nhiệm vụ | Tự hoàn thành hết nhưng chậm hơn B/C; Tấn và Minh thấy lặp/mỏi tay nếu nhiều mục; Huy thử lặp lại nút nhiều lần. | **3/3 người hoàn thành trơn tru nhất**, nắm quy trình nhanh và yên tâm nhờ thấy toàn bộ danh sách. | Tự hoàn thành hết nhưng **3/3 người đều dừng lại kiểm tra kỹ**; Huy bấm Hoàn tác phần AI tự đặt ở cuối phiên. |
| Điểm vướng / Hiểu nhầm của người dùng | Khựng 3–4s giữa 2 bước tách biệt (*Đánh dấu* → *AI đọc hộ* → gõ giờ → *Lưu*). | Khựng 3–4s khi phải gõ tay vào ô `Chưa rõ hạn`; lo ngại việc gấp trước `20:00` phải chờ. | Giật mình vì AI tự đặt lịch `10:00 CN` cho note đọc thêm (Tấn, Minh); Huy không hiểu lịch tab *Đã đặt* từ đâu ra và phải đối chiếu qua lại 2 màn. |
| Cảm nhận kiểm soát (Agency & Recovery) | Kiểm soát cao nhất, đối chiếu bản gốc dễ, nhưng đánh đổi bằng công sức thao tác thủ công. | Cân bằng tốt nhất: tin tưởng nhãn `Độ tự tin: Thấp`, `Trích từ gốc`, tách `Nhiễu đã lọc (1)` và giữ quyền bấm `Duyệt`. | Cảm giác mất kiểm soát khi AI tự đặt trước khi hỏi; sửa giờ phải bấm `Hoàn tác` (Tấn) hoặc bấm `Hoàn tác` toàn bộ (Huy). |

### Quyết định Next Change & Ẩn số Still Unproven
- **Quyết định Next Change (1 thay đổi sắc bén tiếp theo):** Giữ khung **Option B (Inbox Cuối Ngày Co-Creation)** làm nền, **gắn trực tiếp bộ chip chọn giờ nhanh (của Option C) vào các thẻ `Độ tự tin: Thấp / Thiếu hạn` ngay trên danh sách duyệt của Option B, đồng thời bổ sung cảnh báo sớm trong ngày nếu phát hiện việc có hạn trước `20:00`** (vẫn giữ nguyên tắc chỉ bật chuông sau khi người dùng bấm `Duyệt`).
- **Những ẩn số Still Unproven (chưa được chứng minh):** (1) Tỷ lệ người dùng duy trì mở Inbox `20:00` đều đặn trong 7–14 ngày thật khi tối bận; (2) Độ chính xác của AI khi ghi chú thực tế viết tắt/tối nghĩa hoặc phân mảnh đa kênh 10–20 mẩu/ngày; (3) Hành vi ở nhóm người đi làm ngoài sinh viên.

---

## 6. AI Support Log
*(Xem nhật ký chi tiết tại [ai-support-log.md](./ai-support-log.md))*

- **Nguyễn Thành Tâm (`2A202603933`)** sử dụng **Antigravity (Gemini)** và **Google Stitch** vào **3 khâu chính**:
  1. **Tạo khung repo:** Khởi tạo cấu trúc tệp chuẩn theo rubric nộp bài. *(Tự sửa: xoá các link/nội dung AI điền sẵn trong `prototype-link.md` để giữ đúng pattern trước khi tự điền phân công thật).*
  2. **Gen prototype:** Dùng Google Stitch và Antigravity để gen giao diện tương tác cho micro-prototype theo bộ 5 mẩu dữ liệu dùng chung. *(Tự sửa: phản biện rút gọn Option A từ nhiều bước về 1 chạm tại chỗ và tách đúng mã Option A tránh trùng nhầm Option C).*
  3. **Viết tài liệu:** Tổng hợp dữ kiện từ Ngày 17 để soạn thảo Chặng 1–3 (`Hypothesis Problem`, `Comparison Contract`, `Human–AI Decision Table`) và chuẩn hoá báo cáo. *(Tự kiểm chứng: rà soát lại toàn bộ lập luận và tự chạy kiểm thử trên người dùng thật, không dùng AI bịa dữ liệu quan sát).*
- **Lê Tuấn Đạt (`2A202603949`)** sử dụng **Antigravity (Gemini)** để soạn khung câu hỏi điều phối kiểm thử và chuẩn hoá phiếu ghi chép quan sát thật từ Phiên 2 (Minh) vào `prototype-feedback-2A202603949.md`. *(Tự kiểm chứng: trực tiếp điều phối buổi test với Minh trên Stitch, đối chiếu lại toàn bộ trích dẫn nguyên văn và tên nút thực tế, không dùng AI bịa dữ liệu).*
- **Đỗ Thanh Mai (`2A202603862`)** sử dụng **ChatGPT** để soạn khung câu hỏi phỏng vấn và chuẩn hoá ghi chép khảo sát thật từ Phiên 1 (Nguyễn Huy Tấn) vào `prototype-feedback-2A202603862.md`; dùng **Claude Code** để chuyển log sang đúng bảng 4 cột và chuẩn bị PR. *(Tự kiểm chứng: tự điều phối phỏng vấn Tấn trực tiếp và rà soát 100% trích dẫn nguyên văn, tên nút thực tế trên Google Stitch).*
