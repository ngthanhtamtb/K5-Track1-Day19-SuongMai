# AI Support Log — Nhóm SuongMai

> Nhật ký ghi nhận minh bạch việc sử dụng AI trong Lab Ngày 19, tập trung vào **3 khâu**: **(1) Tạo khung repo**, **(2) Gen prototype** và **(3) Viết tài liệu**.

---

## 1. Bảng nhật ký sử dụng AI

| Khâu sử dụng AI | Thành viên & Công cụ | AI đã hỗ trợ gì | Những điểm sai sót của AI & Cách tự chỉnh sửa |
| :--- | :--- | :--- | :--- |
| **1. Tạo khung repo** | Nguyễn Thành Tâm (`2A202603933`) — **Antigravity (Gemini)** | Khởi tạo đúng cấu trúc tệp nộp bài (`TEAM.md`, `README.md`, `three-option-design-sheet.md`, `prototype-link.md`, `prototype-feedback-*.md`, `group-feedback-synthesis.md`, `ai-support-log.md`). | AI tự điền sẵn nội dung/link giả định vào `prototype-link.md` → tự yêu cầu xoá về pattern sạch rồi mới điền link và phân công thật. |
| **2. Gen prototype** | Nguyễn Thành Tâm (`2A202603933`) — **Google Stitch** & **Antigravity (Gemini)** | Gen giao diện tương tác cho micro-prototype theo bộ 5 mẩu dữ liệu dùng chung. | Thiết kế Option A ban đầu của AI hơi nhiều bước cho người đang bận → tự phản biện rút gọn về 1 chạm tại chỗ; kiểm tra và tách đúng mã Option A (tránh trùng nhầm sang Option C). |
| **3. Viết tài liệu** | Nguyễn Thành Tâm (`2A202603933`) — **Antigravity (Gemini)** | Tổng hợp dữ kiện từ Ngày 17 để viết nháp tài liệu Chặng 1 (Hypothesis Problem 5 thành tố, JTBD), Chặng 2 (Comparison Contract), Chặng 3 (Human–AI Decision Table) và chuẩn hoá ghi chép phiên test. | Trực tiếp rà soát lại toàn bộ lập luận, giữ đúng bằng chứng thật từ Ngày 17 và tự chạy kiểm thử trên người dùng thật (không để AI bịa dữ liệu quan sát). |

---

## 2. Nhật ký sử dụng AI cho phần Tổng hợp chung 3 phiên (Bước cuối)

| Thành viên & Công cụ đã dùng | Mục đích sử dụng | Kết quả AI tạo ra | Phần nhóm đã tự tay chỉnh sửa / bác bỏ |
| :--- | :--- | :--- | :--- |
| Lê Tuấn Đạt (`2A202603949`) — **Antigravity (Gemini)** | Tổng hợp dữ kiện thật từ 3 phiếu độc lập (`prototype-feedback-2A202603862.md` của Mai, `prototype-feedback-2A202603949.md` của Đạt, `prototype-feedback-2A202603933.md` của Tâm) vào `group-feedback-synthesis.md` và bảng tổng hợp ở `README.md`. | Đề xuất bảng đối chiếu 3 phiên, 4 quy luật hành vi lặp lại, đối chiếu 4 trụ cột Human–AI, gợi ý 1 Next Change và 2 ẩn số Still Unproven. | Đối chiếu trực tiếp từng chi tiết với 3 phiếu gốc của Tâm, Đạt và Mai (không để AI thêm nhận xét ngoài bằng chứng quan sát thật); tách rạch ròi quy trình nộp nhóm (đẩy riêng phần Đạt ở PR #4, Mai ở PR #5 rồi mới mở PR tổng hợp chung); rút gọn thành **1 Next Change duy nhất** bám sát điểm nghẽn thật (chip chọn giờ nhanh + cảnh báo ca gấp trước `20:00` trên nền Option B). |
