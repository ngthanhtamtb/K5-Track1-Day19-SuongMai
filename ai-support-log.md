# AI Support Log — Nhóm SuongMai

> Nhật ký ghi nhận minh bạch việc sử dụng công cụ AI trong Lab Ngày 19 theo đúng cấu trúc bắt buộc: **Công cụ đã dùng**, **Mục đích sử dụng**, **Kết quả AI tạo ra**, và **Phần nhóm đã tự tay chỉnh sửa / bác bỏ**.

---

## 1. Bảng nhật ký sử dụng AI theo thành viên

| Thành viên (Họ tên & Mã HV) | Công cụ đã dùng | Mục đích sử dụng | Kết quả AI tạo ra | Phần thành viên / nhóm đã tự tay chỉnh sửa / bác bỏ |
| :--- | :--- | :--- | :--- | :--- |
| **Nguyễn Thành Tâm (`2A202603933`)** | Antigravity (Gemini), Google Stitch | (1) Tạo khung repo nộp bài; (2) Gen giao diện 3 micro-prototype trên Google Stitch; (3) Tổng hợp dữ kiện Ngày 17 để soạn nháp Chặng 1–3 và chuẩn hoá ghi chép Phiên 3 (Trịnh Gia Huy). | Khởi tạo cấu trúc tệp chuẩn, sinh UI tương tác 3 Option theo bộ 5 mẩu dữ liệu dùng chung, và nháp bảng `Hypothesis Problem`, `Comparison Contract`, `Human–AI Decision Table`. | Xoá các link/nội dung giả định AI tự điền sẵn trong `prototype-link.md` trước khi điền phân công thật; phản biện rút gọn Option A từ nhiều bước về 1 chạm tại chỗ và tách đúng mã tránh nhầm sang C; tự rà soát lập luận và trực tiếp phỏng vấn kiểm thử trên người dùng thật (không dùng AI bịa dữ liệu). |
| **Lê Tuấn Đạt (`2A202603949`)** | Antigravity (Gemini) | (1) Soạn mẫu kịch bản & bộ câu hỏi điều phối kiểm thử bám sát Chặng 5–6; (2) Chuẩn hoá ghi chép quan sát thật từ Phiên 2 (Minh) vào `prototype-feedback-2A202603949.md` và tổng hợp 3 phiên vào `group-feedback-synthesis.md`, `README.md`. | Sinh khung phiếu câu hỏi điều phối (thứ tự `B → C → A`), sắp xếp ghi chú quan sát thô từ buổi test Minh thành 4 tầng tư duy và tổng hợp bảng đối chiếu 3 phiên kèm đề xuất Next Change. | Tự trực tiếp điều phối buổi test với Minh trên prototype Stitch và tự ghi nhận toàn bộ hành vi/câu nói nguyên văn (AI không tham gia bịa dữ liệu); tự kiểm tra lại trích dẫn giao diện khớp với tên nút thật trên Stitch (`Độ tự tin: Thấp — cần kiểm tra`, `Nhiễu đã lọc (1)`), và tự chốt **1 Next Change duy nhất** thay vì giữ nhiều đề xuất dàn trải. |
| **Đỗ Thanh Mai (`2A202603862`)** | Antigravity (Gemini) | Hỗ trợ chuẩn hoá mẫu phiếu ghi chép Phiên 1 (Nguyễn Huy Tấn) theo cấu trúc `prototype-feedback-2A202603862.md` dựa trên kết quả khảo sát thật. | Chuyển đổi bảng ghi chép thô Phiên 1 (`C → A → B`) sang định dạng chuẩn gồm mục Quan sát theo từng Option, Phỏng vấn so sánh và 4 tầng tư duy. | Tự trực tiếp thực hiện phỏng vấn với Tấn theo 6 luật điều phối; tự rà soát đối chiếu từng câu trích dẫn nguyên văn và phản ứng thực tế của Tấn tại các điểm `Cần xác nhận` / `AI đã tự đặt nhắc` để đảm bảo trung thực 100%. |

---

## 2. Cam kết kiểm chứng
- Nhóm xác nhận toàn bộ dữ kiện quan sát, trích dẫn nguyên văn và kết luận trong 3 phiên kiểm thử (`Tấn`, `Minh`, `Huy`) đều thu thập từ người dùng thật trên bộ prototype Google Stitch `SuongMai · TaskCapture`, không dùng AI tạo giả dữ liệu kiểm thử.
