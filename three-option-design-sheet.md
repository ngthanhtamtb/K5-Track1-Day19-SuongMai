# Three-Option Design Sheet — Nhóm SuongMai

> **Tài liệu thiết kế chung (hoặc link Figma/Doc):** `[Dán link Figma / Google Doc nếu có — đảm bảo mở quyền Anyone with the link can view]`

---

## 1. Tái sử dụng Solution Parking Lot (Ngày 17)
Nhóm đối chiếu lại 5 ý tưởng từ Solution Parking Lot Ngày 17 và chọn lọc/tổ hợp thành 3 phương án đối lập dọc theo **Phổ tự trị Người – AI (Human–AI Autonomy Spectrum)**:
- **Option A (Tự trị thấp — User-Led / In-line Assist):** Kế thừa ý tưởng #1 (nút đánh dấu 1 chạm) + gợi ý trích xuất tại chỗ chỉ khi người dùng bấm gọi.
- **Option B (Tự trị trung bình — Modal Workspace / Co-Creation):** Kế thừa ý tưởng #3 (Inbox cuối ngày 20:00) + ý tưởng #4 (AI phác thảo sẵn danh sách & hạn chót để người dùng duyệt trong 1–2 phút).
- **Option C (Tự trị cao — Autonomous Agent with Review & Escalation):** Kế thừa ý tưởng #4 & #5 (AI tự động phát hiện realtime khi có ghi chú/ảnh mới, tự đặt nhắc và gắn cờ *Human Escalation* cho các mục mơ hồ để người dùng giám sát/hoàn tác).

---

## 2. Bản Hợp Đồng So Sánh (Comparison Contract)

### 🔒 Thành tố BẮT BUỘC GIỮ NGUYÊN (70% Invariants)
| Thành phần giữ nguyên | Quyết định thống nhất chung cho cả 3 Option (A / B / C) |
| :--- | :--- |
| **Target User** | Sinh viên và người đi làm trẻ hay ghi nhanh việc lặt vặt bằng điện thoại/laptop (nhóm đối tượng từ Ngày 17). |
| **Situation** | Cuối một ngày bận rộn, người dùng vừa chụp màn hình tin nhắn, chụp slide, vừa ghi chú ngắn / tự nhắn sơ sài nhiều mẩu thông tin lẫn lộn và chưa kịp đặt báo thức hay đưa vào lịch. |
| **Task** | Từ bộ dữ liệu hỗn hợp trong ngày, tách đúng các đầu việc thật sự cần làm, xác định/chỉnh sửa hạn chót phù hợp, đặt nhắc việc và loại bỏ các mẩu không phải việc cần làm. |
| **Desired Outcome** | Có danh sách việc cần làm chính xác với điểm nhắc rõ ràng trước hạn, không bỏ sót việc quan trọng, không bị nhắc nhầm ảnh/ghi chú nhiễu, và biết cách sửa/huỷ khi cần. |
| **Content / Data Fixture** | Dùng chung **5 mẩu dữ liệu mẫu** mô phỏng sát dữ kiện Ngày 17:<br>1. **Ảnh chụp tin nhắn Zalo:** *"Lớp nhớ nộp bài tập nhóm track 1 trước 21:00 thứ Sáu nhé"* (có hạn rõ).<br>2. **Ảnh chụp slide bài giảng:** Slide lý thuyết (nhiễu, không phải việc cần làm).<br>3. **Ghi chú chữ ngắn:** *"Đóng tiền điện tháng này, mã KH: PE012345"* (việc cần làm, chưa có giờ cụ thể).<br>4. **Tin nhắn tự gửi sơ sài:** *"Fix API login với team, task tuần này"* (task nhiều ngày, thiếu hạn cụ thể).<br>5. **Ghi chú trên lớp:** *"Tìm hiểu thêm về mô hình Human-in-the-loop"* (việc đọc thêm, không gấp). |

### 🔀 Thành tố BẮT BUỘC PHẢI KHÁC BIỆT (30% Variables across A / B / C)
| Tiêu chí phân kỳ | Option A — User-Led + In-line Assist *(Tự trị thấp)* | Option B — Inbox Cuối Ngày Co-Creation *(Tự trị trung bình)* | Option C — Autonomous Realtime Agent *(Tự trị cao)* |
| :--- | :--- | :--- | :--- |
| **Solution Mechanism** | Người dùng tự đánh dấu *"Việc cần làm"* ngay khi xem ghi chú/ảnh; AI chỉ đọc ảnh/chữ để điền hộ tiêu đề & hạn khi được bấm gọi. | Hệ thống gom ghi chú/ảnh mới vào hàng đợi **Inbox Cuối Ngày (20:00)**; AI soạn sẵn bản nháp danh sách việc & hạn nhưng **chờ người dùng duyệt** mới đặt nhắc. | AI tự động quét realtime ngay khi có ảnh/ghi chú mới, **tự tách việc & tự đặt nhắc**; các mục thiếu hạn được gắn cờ *Cần xác nhận (Human Escalation)* để người dùng giám sát. |
| **User Action** | Tự rà lại ghi chú/ảnh trong ngày, bấm chọn mẩu là việc cần làm, có thể bấm *"AI đọc hộ"* rồi tự chỉnh và bấm Lưu nhắc. | Mở Inbox lúc 20:00, xem bản nháp AI gom, bấm **Duyệt / Sửa hạn / Bỏ qua** từng thẻ rồi bấm Xác nhận. | Không cần thao tác lúc đầu; chỉ xem thông báo tổng hợp/cảnh báo mục mơ hồ, bấm **Hoàn tác / Sửa / Xác nhận hạn** nếu AI đoán chưa đúng. |
| **AI Action** | Ngủ yên cho đến khi được gọi; khi bấm *"AI đọc hộ"*, chỉ trích xuất text, gợi ý tên việc & ngày giờ vào form để người dùng quyết định. | Tự động chạy nền trước 20:00 để lọc nhiễu (như ảnh slide), gom việc và đề xuất hạn chót kèm trích dẫn nguồn gốc, chưa kích hoạt nhắc. | Tự động chạy ngay khi lưu, phân loại việc vs. nhiễu, tự tạo task & đặt lịch nhắc, đồng thời đánh dấu độ tin cậy & đẩy ca mơ hồ sang *Human Escalation*. |
| **Trigger** | **User-initiated:** Người dùng chủ động bấm nút đánh dấu hoặc bấm gọi AI. | **Scheduled Co-review:** Kích hoạt theo khung giờ cố định cuối ngày (20:00). | **Event-driven (AI-initiated):** Kích hoạt tự động ngay khi có ghi chú/ảnh chụp mới. |
| **Primary Trade-off** | Kiểm soát 100%, không bao giờ bị làm phiền hay đặt nhầm lịch; nhưng **dễ sót việc** nếu lúc vội quên đánh dấu hoặc quên mở lại. | Chống sót việc cuối ngày mà vẫn giữ quyền duyệt trước khi đặt nhắc; nhưng **đòi hỏi 1–2 phút rà Inbox mỗi tối** (dễ bị bỏ qua nếu đang bận). | Không tốn công thao tác lúc vội, bắt được cả ảnh chụp lẫn việc sơ sài; nhưng **rủi ro làm phiền / mất kiểm soát** nếu AI đoán nhầm ảnh slide thành việc cần làm. |

---

## 3. Distance Check (Kiểm tra khoảng cách giải pháp — Gate 2)
- **Option A khác Option B ở chỗ:** Ở Option A, người dùng tự chủ động chọn mẩu ghi chú và gọi AI từng mục khi cần (không có hàng đợi tổng hợp định kỳ); còn ở Option B, hệ thống chủ động gom và soạn sẵn bản nháp danh sách việc cuối ngày để người dùng cộng tác duyệt/sửa hàng loạt trước khi đặt nhắc.
- **Option B khác Option C ở chỗ:** Ở Option B, AI chỉ dừng ở mức đề xuất bản nháp và **không có quyền tự đặt nhắc** nếu chưa được người dùng duyệt lúc cuối ngày; còn ở Option C, AI **tự động thực thi đặt nhắc ngay** khi phát hiện ghi chú/ảnh mới và người dùng chỉ can thiệp giám sát, hoàn tác hoặc xử lý ca mơ hồ.
- **Option A khác Option C ở chỗ:** Option A vận hành theo cơ chế người dùng ra lệnh hoàn toàn (AI thụ động, chỉ hỗ trợ tại chỗ khi được bấm gọi), đối lập hoàn toàn với Option C vận hành tự trị (AI chủ động phát hiện, phân loại và đặt nhắc trước khi người dùng chạm vào).

---

## 4. Human–AI Decision Table (4 Trụ cột kiểm soát — Chặng 3)

| Trụ cột thiết kế Human–AI | Option A — User-Led + In-line Assist *(Tự trị thấp)* | Option B — Inbox Cuối Ngày Co-Creation *(Tự trị trung bình)* | Option C — Autonomous Realtime Agent *(Tự trị cao)* |
| :--- | :--- | :--- | :--- |
| **1. Expectation** *(Kỳ vọng)* | Nhãn dưới nút *"AI đọc hộ"* ghi rõ: *"Chỉ trích xuất chữ & gợi ý ngày giờ từ mục bạn chọn — không tự đặt lịch nếu bạn chưa bấm Lưu."* | Banner đầu Inbox 20:00 ghi rõ: *"AI đã gom & soạn nháp 5 mẩu hôm nay. Lịch nhắc chỉ bật sau khi bạn bấm Duyệt."* | Thẻ trạng thái ghi rõ: *"AI tự đặt nhắc cho việc có hạn rõ; mục thiếu hạn sẽ chờ bạn chốt. Bấm Hoàn tác bất kỳ lúc nào."* |
| **2. Role & Agency** *(Phân vai: Act / Ask / Don't Act)* | **Don't Act** mặc định; chỉ **Act** điền nháp form khi người dùng bấm gọi; luôn **Ask** (chờ bấm Lưu) trước khi tạo nhắc. Rủi ro thấp vì lỗi lộ ngay cạnh ảnh gốc. | **Act** gom thẻ nháp & lọc nhiễu trước 20:00; **Ask** bắt buộc người dùng Duyệt/Sửa từng thẻ rồi mới đặt nhắc; **Don't Act** tự đặt giờ cho mục thiếu hạn (như đóng tiền điện). | **Act** tự tạo nhắc khi hạn rõ (ảnh Zalo *"trước 21:00 thứ Sáu"*); **Ask (Human Escalation)** với mục thiếu hạn (*"task tuần này"*, tiền điện); **Don't Act** tự xoá ảnh/note gốc. |
| **3. Evidence** *(Minh chứng & Bất định)* | Đặt ảnh/note gốc ngay trên form, highlight đoạn chữ trích xuất; nếu ảnh mờ/thiếu giờ, để trống ô giờ kèm nhãn vàng *"Chưa rõ hạn — bạn tự chọn"*. | Mỗi thẻ nháp gắn thumbnail & nguồn (*"Ảnh Zalo 14:20"*); mục thiếu giờ hoặc nghi nhiễu gắn badge vàng *"Độ tự tin: Thấp — cần kiểm tra"*. | Mỗi nhắc việc gắn chip nguồn & lý do (*"Phát hiện: trước 21:00 thứ Sáu"*); ca mơ hồ viền vàng *"Chưa rõ deadline"*; ảnh bị lọc giữ trong mục *"AI đã bỏ qua"*. |
| **4. Control & Recovery** *(Kiểm soát & Phục hồi)* | **Preview** trong form, **Edit** từng ô, **Stop** khi AI đang đọc ảnh, **Reject** (*"Xoá gợi ý"*), **Fallback** gõ tay bình thường không mất note gốc. | **Preview** hàng đợi, **Edit** trực tiếp trên thẻ, **Reject** (*"Không phải việc"*), **Undo** khi lỡ xoá/duyệt nhầm, **Fallback** nút *"Tạo thủ công"* / xem toàn bộ kho gốc. | **Undo** 1 chạm trên thông báo/thẻ, **Edit** giờ/tên, **Stop** công tắc *"Tạm dừng tự động"*, khôi phục mục từ *"AI đã bỏ qua"*, ảnh/note gốc luôn nguyên vẹn. |

---

## 5. Rà soát Dữ liệu & Phản hồi (Feedback & Data Check)
- **Tác động của phản hồi:** Khi người dùng bấm *Sửa hạn*, *Không phải việc* hoặc *Hoàn tác* (trong B và C), hệ thống chỉ áp dụng ngay cho mục hiện tại để sửa lỗi tức thì (không tự ý thay đổi quy tắc toàn cục ngầm mà không báo trước).
- **Quyền riêng tư dữ liệu:** Toàn bộ ghi chú và ảnh chụp chỉ xử lý trong phạm vi tài khoản cá nhân của người dùng để trích xuất đầu việc; người dùng có nút tắt quyền tự động quét ảnh/ghi chú bất kỳ lúc nào (ở Option C) hoặc chỉ gửi từng mục khi tự bấm gọi (Option A).

