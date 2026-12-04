# Group Feedback Synthesis — Nhóm SuongMai

> Tổng hợp dữ kiện từ 3 phiên kiểm thử độc lập ([prototype-feedback-2A202603862.md](./prototype-feedback-2A202603862.md), [prototype-feedback-2A202603949.md](./prototype-feedback-2A202603949.md), [prototype-feedback-2A202603933.md](./prototype-feedback-2A202603933.md)) để tìm quy luật hành vi, chốt **1 Next Change** sắc bén và làm rõ **Still Unproven**.

---

## 1. Tổng hợp dữ kiện từ 3 phiên kiểm thử

| Hạng mục | Phiên 1 (`2A202603862` — Mai) | Phiên 2 (`2A202603949` — Đạt) | Phiên 3 (`2A202603933` — Tâm) |
| :--- | :--- | :--- | :--- |
| **Người thử (từ Ngày 17)** | Nguyễn Huy Tấn | Minh | Trịnh Gia Huy |
| **Thứ tự test A/B/C** | `C → A → B` | `B → C → A` | `A → B → C` |
| **Option hoàn thành trơn tru nhất** | **Option B** (chốt nhanh, gọn nhất) | **Option B** (rõ ràng, yên tâm nhất) | **Option B** (lướt 1 màn hình, điền ô trống rồi duyệt nhanh) |
| **Điểm khựng / bối rối lặp lại** | - Ở C: giật mình khi ghi chú đọc thêm (*Human-in-the-loop*) tự bật nhắc `10:00 CN`, muốn sửa giờ phải bấm `Hoàn tác`.<br>- Ở A: khựng giữa 2 bước `Đánh dấu` vs `AI đọc hộ`, gõ tay nhiều lần mỏi tay.<br>- Ở B: lo việc gấp trong ngày chờ đến `20:00` sẽ trễ; thiếu nút chọn giờ nhanh. | - Ở C: giật mình vì 2 lịch tự bật sẵn (nhất là note đọc thêm `10:00 CN`), phải kéo kiểm tra kỹ lại.<br>- Ở A: khựng 3–4s lúc đầu, thao tác lặp lại nhiều bước.<br>- Ở B: khựng 3–4s khi phải gõ tay vào ô giờ trống; lo việc chụp sáng cần làm chiều bị trễ tới `20:00`. | - Ở A: thử đi thử lại `AI đọc hộ` và `Xoá gợi ý` nhiều lần để kiểm chứng.<br>- Ở C: khựng trước nhiều nút chọn giờ; mở tab `Đã đặt` không hiểu lịch hẹn ở đâu ra, phải lật qua lại 2 màn đối chiếu lệch/mất rồi bấm `Hoàn tác`. |
| **Phản ứng với quyền kiểm soát / Recovery** | Dùng tốt `Hoàn tác`, `Tạm dừng tự động`, xem `Trích từ gốc` và `Nhiễu đã lọc`. Chọn **Option B**. | Kiểm tra kỹ `Nhiễu đã lọc (1)` và nhãn vàng `Độ tự tin: Thấp`; thành thạo `Hoàn tác` & `Đưa lại hàng đợi`. Chọn **Option B**. | Kiểm chứng kỹ `Xoá gợi ý`, `Hoàn tác` ở A và C; chọn **giao diện B + tính năng tự đặt lịch nhanh của C**. |

---

## 2. Quy luật hành vi lặp lại (Patterns Observed)

1. **Quy luật 1 — Cả 3/3 người dùng đều mất cảm giác an toàn khi AI tự đặt nhắc ngầm trước khi hỏi (Option C):**  
   Minh và Tấn đều giật mình khi thấy ghi chú đọc thêm không gấp (*Human-in-the-loop*) tự động bật lịch `10:00 Chủ Nhật` trong `AI đã tự đặt nhắc`, dẫn đến việc dù Option C nhanh vẫn buộc họ phải kéo xuống kiểm tra lại toàn bộ. Tương tự, Huy mở tab `Đã đặt` không hiểu lịch từ đâu ra, phải lật qua lại giữa 2 màn `Cần chốt` và `Đã đặt` rồi bấm `Hoàn tác` phần AI tự đặt.
2. **Quy luật 2 — Minh bạch toàn cảnh + Nhãn độ tin cậy thấp ở Option B tạo niềm tin cao nhất, nhưng thao tác gõ tay ô thiếu hạn làm giảm tốc độ:**  
   Cả 3 người đều hoàn thành Option B trơn tru và tin tưởng nhờ 3 điểm: (a) nhìn hết đầu việc trên một danh sách, (b) tách gọn slide sang `Nhiễu đã lọc (1)` nhưng vẫn giữ bản gốc để đối chiếu, (c) gắn nhãn vàng `Độ tự tin: Thấp — cần kiểm tra` thay vì đoán bừa giờ. Tuy nhiên, cả Minh và Tấn đều khựng/mất công khi phải gõ tay vào ô trống của 2 mục thiếu giờ, trong khi cả Minh, Tấn và Huy đều đánh giá cao **chip chọn giờ nhanh 1 chạm** (`20:00 Tối nay`, `09:00 Ngày mai`...) ở Option C.
3. **Quy luật 3 — Ngưỡng thời gian cố định `20:00` ở Option B có nguy cơ làm trễ việc gấp phát sinh trong ngày:**  
   Cả Minh và Tấn đều phản hồi nếu ban ngày chụp một tin nhắn cần xử lý ngay trong buổi chiều mà phải chờ tới `20:00` Inbox cuối ngày mới gom duyệt thì sẽ bị trễ hạn.
4. **Quy luật 4 — Option A an toàn tuyệt đối nhưng tạo ma sát lặp lại khi có nhiều ghi chú:**  
   Cả Minh và Tấn đều công nhận Option A chắc chắn vì AI đứng yên chờ gọi, nhưng chuỗi thao tác 3 bước cho từng mục (`Đánh dấu` → `AI đọc hộ` → `Lưu nhắc`) gây mỏi tay và dễ bỏ dở nếu ngày lưu 5–10 mẩu.

---

## 3. So sánh 3 Option theo 4 trụ cột Human–AI

- **Expectation:** **Option B** đạt kỳ vọng tốt nhất nhờ banner rõ ràng (*"Lịch nhắc chỉ bật sau khi bạn bấm Duyệt"*). **Option C** yếu nhất ở điểm này: Huy không nhận ra AI đã tự đặt lịch trước nên tưởng bị sinh lịch lạ ở tab `Đã đặt`; Minh và Tấn bất ngờ khi note đọc thêm cũng bị lên lịch.
- **Agency:** **Option A** cho quyền tự chủ tối đa nhưng tốn sức. **Option B** cân bằng tốt nhất: AI gánh 80% việc lọc và trích xuất, con người giữ quyền chốt cuối (`Duyệt`). **Option C** bị đánh giá là lấn quyền khi tự đặt nhắc cho mục ưu tiên thấp mà không hỏi.
- **Evidence:** Cả 3 bản đều có đối chiếu gốc hiệu quả (`Bản gốc` tô sáng ở A, `Trích từ gốc` + `Nhiễu đã lọc` + nhãn vàng ở B, `Nhật ký Agent` + `AI đã bỏ qua` ở C). Nhãn vàng `Độ tự tin: Thấp` ở Option B là yếu tố tăng niềm tin rõ rệt nhất ở cả Minh và Tấn.
- **Recovery (Thoát hiểm):** Cả 3 người đều tìm thấy nút `Hoàn tác`, `Xoá gợi ý`, `Đưa lại hàng đợi duyệt` / `Khôi phục thành việc` và `Tạm dừng tự động`. Riêng ở Option C, Tấn nhận xét không sửa giờ trực tiếp trên thẻ AI đã đặt mà phải bấm `Hoàn tác` làm lại là một điểm bất tiện.

---

## 4. Quyết định Next Change (1 thay đổi sắc bén duy nhất)

- **Hướng chọn làm nền:** Giữ khung cơ chế **Co-Creation của Option B** (AI gom nháp toàn bộ đầu việc trên 1 màn hình, lọc nhiễu giữ bản gốc, gắn nhãn vàng `Độ tự tin: Thấp`, chỉ bật nhắc sau khi người dùng bấm Duyệt).
- **Next Change cụ thể:**  
  > **Đưa bộ chip chọn giờ nhắc nhanh 1 chạm (`20:00 Tối nay`, `09:00 Ngày mai`, …) từ Option C vào thẳng các thẻ thiếu hạn của Option B — đồng thời bổ sung cảnh báo đẩy sớm khi AI phát hiện đầu việc có hạn diễn ra trước `20:00` cùng ngày.**
- **Lý do dựa trên dữ kiện (Evidence-based):**  
  1. Cả 3/3 người thử đều thích sự minh bạch và quyền chốt của **Option B**, nhưng đều phản ánh bất tiện ở bước điền giờ còn thiếu (Minh khựng 3–4s gõ tay, Tấn góp ý cần nút chọn nhanh, Huy thích UI B kết hợp tốc độ đặt lịch của C).
  2. Minh và Tấn đều chỉ ra lỗ hổng thực tế nếu có việc gấp buổi chiều nhưng Inbox bị khóa cứng chờ đến `20:00` tối. Thay đổi này giải quyết trực tiếp cả 2 điểm nghẽn mà **không phá vỡ nguyên tắc kiểm soát trước khi bật chuông** (vốn gây mất an toàn ở Option C).

---

## 5. Ẩn số chưa được chứng minh (Still Unproven)

- **Ẩn số 1 — Tỷ lệ duy trì thói quen rà Inbox trong 7–14 ngày thật:** Trong buổi test 20 phút, cả 3 người đều sẵn sàng rà 5 mẩu mẫu; nhưng ngoài đời thực khi buổi tối bận rộn hoặc mệt mỏi nhiều ngày liên tiếp, người dùng có thực sự mở Inbox `20:00` mỗi ngày không hay lại bỏ qua giống Google Calendar *"theo cảm hứng"*?
- **Ẩn số 2 — Độ chính xác của AI trên dữ liệu hỗn tạp thật (ảnh mờ, tiếng Việt viết tắt/không dấu, tin nhắn thoại):** Prototype hiện tại dùng dữ liệu mẫu sạch được soạn sẵn; chưa kiểm chứng được tỷ lệ người dùng giữ niềm tin nếu AI ngoài đời trích sai mã KH, bỏ sót việc hoặc đẩy nhầm nhiều ảnh quan trọng vào mục `Nhiễu đã lọc`.
