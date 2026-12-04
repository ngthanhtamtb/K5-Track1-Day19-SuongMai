# AI Support Log — Nhóm SuongMai

> Nhật ký ghi nhận minh bạch việc sử dụng AI trong Lab Ngày 19, tập trung vào **3 khâu**: **(1) Tạo khung repo**, **(2) Gen prototype** và **(3) Viết tài liệu**.

---

## 1. Bảng nhật ký sử dụng AI

| Khâu sử dụng AI | Thành viên & Công cụ | AI đã hỗ trợ gì | Những điểm sai sót của AI & Cách tự chỉnh sửa |
| :--- | :--- | :--- | :--- |
| **1. Tạo khung repo** | Nguyễn Thành Tâm (`2A202603933`) — **Antigravity (Gemini)** | Khởi tạo đúng cấu trúc tệp nộp bài (`TEAM.md`, `README.md`, `three-option-design-sheet.md`, `prototype-link.md`, `prototype-feedback-*.md`, `group-feedback-synthesis.md`, `ai-support-log.md`). | AI tự điền sẵn nội dung/link giả định vào `prototype-link.md` → tự yêu cầu xoá về pattern sạch rồi mới điền link và phân công thật. |
| **2. Gen prototype** | Nguyễn Thành Tâm (`2A202603933`) — **Google Stitch** & **Antigravity (Gemini)** | Gen giao diện tương tác cho micro-prototype theo bộ 5 mẩu dữ liệu dùng chung. | Thiết kế Option A ban đầu của AI hơi nhiều bước cho người đang bận → tự phản biện rút gọn về 1 chạm tại chỗ; kiểm tra và tách đúng mã Option A (tránh trùng nhầm sang Option C). |
| **3. Viết tài liệu** | Nguyễn Thành Tâm (`2A202603933`) — **Antigravity (Gemini)** | Tổng hợp dữ kiện từ Ngày 17 để viết nháp tài liệu Chặng 1 (Hypothesis Problem 5 thành tố, JTBD), Chặng 2 (Comparison Contract), Chặng 3 (Human–AI Decision Table) và chuẩn hoá ghi chép phiên test. | Trực tiếp rà soát lại toàn bộ lập luận, giữ đúng bằng chứng thật từ Ngày 17 và tự chạy kiểm thử trên người dùng thật (không để AI bịa dữ liệu quan sát). |
| **3. Viết tài liệu** | Đỗ Thanh Mai (`2A202603862`) — **ChatGPT** | Soạn khung câu hỏi phỏng vấn theo chuẩn Chặng 5–6 với thứ tự trải nghiệm `C → A → B`; chuyển ghi chú quan sát thô Phiên 1 (Nguyễn Huy Tấn) sang mẫu `prototype-feedback-2A202603862.md` gồm 2 phần + 4 tầng tư duy (*Observed, Interpreted, Decided, Still Unproven*). | AI chỉ chuẩn hoá câu chữ, có xu hướng diễn đạt lại cho "mượt" → Mai tự điều phối buổi test online với Tấn theo 6 luật sắt (không bấm hộ, không mớm lời), rồi tự đối chiếu lại từng trích dẫn nguyên văn và tên nút thật trên Google Stitch (`AI đã tự đặt nhắc`, `Độ tự tin: Thấp`, `Hoàn tác`...); giữ nguyên lời Tấn, không để AI thêm dữ liệu quan sát không có thật. |
| **3. Viết tài liệu** | Đỗ Thanh Mai (`2A202603862`) — **Claude Code** | Chuyển nội dung log của Mai từ bảng 5 cột nháp sang đúng cấu trúc 4 cột của bảng chung, chuẩn bị nhánh `mai/feedback-phien-1` và PR. | Mai tự xác nhận công cụ AI đã dùng thật (ChatGPT) thay vì để AI điền giả định, và duyệt lại nội dung dòng log trước khi commit. |
