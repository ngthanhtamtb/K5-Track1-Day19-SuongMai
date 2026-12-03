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
| **Option A — User-Led + In-line Assist** *(Tự trị thấp)* | Người dùng tự đánh dấu việc cần làm và chủ động bấm gọi AI khi cần trích xuất nội dung/hạn từ ảnh hoặc ghi chú. | `[Link Prototype A]` |
| **Option B — Inbox Cuối Ngày Co-Creation** *(Tự trị trung bình)* | Hệ thống gom ghi chú/ảnh trong ngày vào hàng đợi 20:00; AI soạn sẵn bản nháp việc & hạn để người dùng duyệt/sửa trước khi đặt nhắc. | [Trải nghiệm Option B](https://letuandat131.github.io/K5-Track1-Day19-OptionB/) |
| **Option C — Autonomous Realtime Agent** *(Tự trị cao)* | AI tự động quét realtime khi có ghi chú/ảnh mới, tự tạo việc & đặt lịch nhắc; đẩy các mục mơ hồ sang *Human Escalation* để người dùng giám sát/hoàn tác. | `[Link Prototype C]` |

---

## 4. Đóng góp của từng thành viên
*(Mỗi thành viên viết 1 đoạn rõ ràng: Họ tên, Mã học viên, Option phụ trách, đóng góp vào Human–AI Decision Table và việc hỗ trợ đồng đội)*

- **Đỗ Thanh Mai — `2A202603862`:**  
  `[Phụ trách Option ..., đóng góp vào Human–AI Decision Table ở phần ..., hỗ trợ đồng đội ...]`

- **Lê Tuấn Đạt — `2A202603949`:**  
  Phụ trách thiết kế & dựng Micro-Prototype **Option B (Inbox Cuối Ngày Co-Creation)** bám sát 4 trụ cột Human–AI (`Expectation`, `Agency`, `Evidence`, `Control & Recovery`) và bộ 5 dữ liệu mẫu dùng chung; triển khai link trải nghiệm công khai trên GitHub Pages và chuẩn bị Prototype Annotation cho phiên kiểm thử số 2.

- **Nguyễn Thành Tâm — `2A202603933`:**  
  `[Phụ trách Option ..., đóng góp vào Human–AI Decision Table ở phần ..., hỗ trợ đồng đội ...]`

---

## 5. Dữ liệu kiểm thử & Bài học
*(Chi tiết từng phiên xem tại `prototype-feedback-[MãHV].md` và bản tổng hợp tại [group-feedback-synthesis.md](./group-feedback-synthesis.md))*

### Tóm tắt 3 phiên kiểm thử độc lập
- **Phiên 1 (Điều phối: `[Họ tên / Mã HV 1]`):** `[Tóm tắt dữ kiện quan sát chính từ người dùng 1]`
- **Phiên 2 (Điều phối: `[Họ tên / Mã HV 2]`):** `[Tóm tắt dữ kiện quan sát chính từ người dùng 2]`
- **Phiên 3 (Điều phối: `[Họ tên / Mã HV 3]`):** `[Tóm tắt dữ kiện quan sát chính từ người dùng 3]`

### Bảng tổng hợp 3 phiên
| Tiêu chí quan sát | Option A | Option B | Option C |
| :--- | :--- | :--- | :--- |
| Khả năng tự hoàn thành nhiệm vụ | `[...]` | `[...]` | `[...]` |
| Điểm vướng / Hiểu nhầm của người dùng | `[...]` | `[...]` | `[...]` |
| Cảm nhận kiểm soát (Agency & Recovery) | `[...]` | `[...]` | `[...]` |

### Quyết định Next Change & Ẩn số Still Unproven
- **Quyết định Next Change (1 thay đổi sắc bén tiếp theo):** `[...]`
- **Những ẩn số Still Unproven (chưa được chứng minh):** `[...]`

---

## 6. AI Support Log
*(Xem nhật ký chi tiết tại [ai-support-log.md](./ai-support-log.md))*

- **Các công cụ AI đã sử dụng & Người dùng:** `[VD: ChatGPT, Claude, Cursor, Figma AI... — ghi rõ thành viên nào dùng]`
- **Khâu AI hỗ trợ hiệu quả:** `[...]`
- **Những điểm sai sót của AI mà nhóm đã tự tay chỉnh sửa:** `[...]`
