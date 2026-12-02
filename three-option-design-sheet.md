# Three-Option Design Sheet — Nhóm SuongMai

> **Tài liệu thiết kế chung (hoặc link Figma/Doc):** `[Dán link Figma / Google Doc nếu có — đảm bảo mở quyền Anyone with the link can view]`

---

## 1. Bối cảnh dùng chung (70% Shared Context)
Cả 3 phương án A, B, C bắt buộc dùng chung các yếu tố sau để đảm bảo so sánh khoa học:

- **Đối tượng người dùng:** `[Mô tả người dùng mục tiêu]`
- **Tình huống sử dụng:** `[Tình huống cụ thể khi người dùng mở sản phẩm]`
- **Nhiệm vụ mẫu (Test Task):** `[1 nhiệm vụ duy nhất người dùng cần hoàn thành ở cả A, B, C mà không cần mớm lời]`
- **Dữ liệu mẫu (Sample Data):** `[Mô tả bộ dữ liệu đầu vào giống nhau cho cả 3 prototype]`

---

## 2. Phân kỳ 3 phương án (Meaningful Options — Cổng 2)
Mô tả sự khác biệt cốt lõi về **cơ chế** và **mức độ tự trị giữa Người và AI** (không chỉ khác màu sắc/nút bấm):

| Phương án | Cơ chế tương tác chính | Mức độ tự trị của AI | Vai trò của Con người |
| :--- | :--- | :--- | :--- |
| **Option A** | `[VD: AI gợi ý thụ động theo yêu cầu]` | `[Thấp]` | `[Chủ động quyết định toàn bộ]` |
| **Option B** | `[VD: AI đề xuất từng bước & chờ duyệt]` | `[Trung bình (Co-pilot)]` | `[Kiểm duyệt, chỉnh sửa trước khi chạy]` |
| **Option C** | `[VD: AI tự động thực thi & báo cáo lại]` | `[Cao (Autonomous)]` | `[Giám sát, can thiệp / hoàn tác khi cần]` |

---

## 3. Human–AI Decision Table (4 Trụ cột kiểm soát — Cổng 3)
Cả 3 phương án phải làm rõ 4 trụ cột: **Expectation**, **Agency**, **Evidence**, và **Đường thoát hiểm / Phục hồi khi AI sai**.

| Trụ cột | Option A | Option B | Option C |
| :--- | :--- | :--- | :--- |
| **Expectation** *(Người dùng biết trước AI sẽ làm gì & giới hạn của AI)* | `[...]` | `[...]` | `[...]` |
| **Agency** *(Người dùng có quyền chọn, sửa, dừng hoặc từ chối)* | `[...]` | `[...]` | `[...]` |
| **Evidence** *(AI hiển thị căn cứ/nguồn/lý do cho kết quả)* | `[...]` | `[...]` | `[...]` |
| **Recovery / Thoát hiểm** *(Cách quay lại, hoàn tác hoặc làm thủ công khi AI sai)* | `[...]` | `[...]` | `[...]` |

---

## 4. Ghi chú độ trung thực đồng đều (Cổng 4 — Test-ready)
- Cả 3 prototype được giữ ở cùng mức độ hoàn thiện tương đương (tránh 1 option làm quá lung linh lấn át 2 option còn lại).
- Người dùng bên ngoài có thể tự mở link và hoàn thành nhiệm vụ mẫu mà không cần giải thích miệng.
