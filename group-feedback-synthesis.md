# Group Feedback Synthesis — Nhóm SuongMai

> Tổng hợp dữ kiện từ 3 phiên kiểm thử độc lập ([Phiên 1 — 2A202603862](./prototype-feedback-2A202603862.md), [Phiên 2 — 2A202603949](./prototype-feedback-2A202603949.md), [Phiên 3 — 2A202603933](./prototype-feedback-2A202603933.md)) để tìm quy luật hành vi lặp lại, chốt **1 Next Change** sắc bén và làm rõ **Still Unproven**.

---

## 1. Tổng hợp dữ kiện từ 3 phiên kiểm thử

| Hạng mục | Phiên 1 (`2A202603862` — Đỗ Thanh Mai) | Phiên 2 (`2A202603949` — Lê Tuấn Đạt) | Phiên 3 (`2A202603933` — Nguyễn Thành Tâm) |
| :--- | :--- | :--- | :--- |
| **Người thử (từ Ngày 17)** | Nguyễn Huy Tấn | Minh | Trịnh Gia Huy |
| **Thứ tự test A/B/C** | `C → A → B` | `B → C → A` | `A → B → C` |
| **Option hoàn thành trơn tru nhất** | **Option B** (nhanh, gọn, yên tâm nhất) | **Option B** (tự hoàn thành hết, rõ ràng) | **Option B** (điền ô trống và duyệt hết nhanh) |
| **Điểm khựng / bối rối lặp lại** | - **Option C:** Giật mình khi note đọc thêm tự đặt lịch `10:00 CN`; sửa giờ phải bấm `Hoàn tác`.<br>- **Option A:** Khựng giữa 2 bước tách biệt; mỏi tay nếu ngày có 5–10 mẩu. | - **Option B:** Khựng 3–4s khi phải gõ tay vào ô giờ trống.<br>- **Option C:** Giật mình khi thấy 2 lịch tự bật sẵn (nhất là note đọc thêm).<br>- **Option A:** Khựng 3–4s vì nhiều bước nối tiếp. | - **Option A:** Thử đi thử lại *AI đọc hộ / Xoá gợi ý* nhiều lần để kiểm chứng.<br>- **Option C:** Khựng trước nhiều nút chọn giờ; không hiểu lịch tab *Đã đặt* từ đâu ra nên chuyển qua lại 2 màn để đối chiếu. |
| **Phản ứng với quyền kiểm soát / Recovery** | Dùng tốt `Hoàn tác`, `Khôi phục`, `Tạm dừng`; tự kéo xuống kiểm tra `AI đã bỏ qua` ở C. | Tự mở tab `Nhiễu đã lọc (1)` kiểm tra ảnh slide; tin tưởng nhãn `Độ tự tin: Thấp` và `Trích từ gốc`. | Đọc kỹ hướng dẫn minh chứng ở A; bấm `Hoàn tác` phần AI tự đặt ở cuối phiên test Option C vì thiếu tin tưởng. |

---

## 2. Quy luật hành vi lặp lại (Patterns Observed)

1. **Quy luật 1 — Người dùng muốn giữ quyền bấm nút bật chuông cuối cùng, phản ứng dè chừng khi AI tự đặt lịch cho mục không gấp:**  
   Cả **3/3 người** đều có phản ứng kiểm tra lại hoặc khó chịu ở Option C: Tấn và Minh giật mình khi ghi chú đọc thêm (*Human-in-the-loop*) tự động lên lịch `10:00 Chủ Nhật`; Huy thậm chí không hiểu lịch ở tab *Đã đặt* từ đâu ra, phải lật qua lại 2 màn đối chiếu rồi bấm `Hoàn tác`. Ngược lại, ở Option B, cả 3 người đều yên tâm nhờ banner *"Lịch nhắc chỉ bật sau khi bạn bấm Duyệt"*.
2. **Quy luật 2 — Giao diện Option B rõ ràng nhưng khâu gõ tay giờ thiếu hạn gây khựng, trong khi chip chọn giờ nhanh của Option C được đánh giá cao:**  
   Minh khựng 3–4 giây khi gõ tay vào ô `Chưa rõ hạn` ở Option B nhưng khen chip chọn nhanh (`20:00 Tối nay`, `09:00 Ngày mai`) ở Option C *"bấm cái ăn ngay"*; Tấn cũng góp ý Option B thiếu nút chọn giờ nhanh như C; Huy ngay khi vào Option B đã tìm ngay các ô trống để điền thời gian trước khi duyệt.
3. **Quy luật 3 — Option A an toàn tuyệt đối nhưng tạo ma sát thao tác khi số lượng ghi chú tăng:**  
   Cả Tấn và Minh đều nhận xét Option A *"chắc ăn"* vì AI đứng yên, nhưng thao tác từng mục (`Đánh dấu` → `AI đọc hộ` → gõ giờ → `Lưu nhắc`) gây mỏi tay/lặp lại nếu một ngày có 5–10 mẩu; Huy cũng phải thử lặp lại nhiều lần nút `AI đọc hộ` và `Xoá gợi ý` mới yên tâm về cơ chế.
4. **Quy luật 4 — Lo ngại điểm mù với việc gấp phát sinh trước khung giờ Inbox `20:00`:**  
   Cả Tấn (Phiên 1) và Minh (Phiên 2) đều đặt câu hỏi thực tế: nếu chụp ảnh một việc buổi sáng nhưng hạn xử lý vào buổi chiều thì đợi `Inbox 20:00` sẽ bị muộn.

---

## 3. So sánh 3 Option theo 4 trụ cột Human–AI
- **Expectation:** **Option B** truyền đạt kỳ vọng tốt nhất (3/3 người hiểu ngay nhờ banner *"Lịch nhắc chỉ bật sau khi bạn bấm Duyệt"*). **Option C** gây hiểu nhầm khi tách 2 màn *Cần chốt / Đã đặt* và tự đặt lịch trước khiến người dùng lướt qua banner bị bất ngờ (Huy không hiểu lịch ở đâu ra). **Option A** rõ ràng nhưng 2 bước *Đánh dấu* và *AI đọc hộ* dễ gây khựng nhẹ lúc đầu.
- **Agency:** **Option B** đạt cân bằng tốt nhất (AI làm nháp 80%, người giữ quyền duyệt). **Option A** cho quyền làm chủ cao nhất nhưng tốn công sức thao tác. **Option C** làm người dùng thấy mất kiểm soát khi AI tự đặt cho ghi chú đọc thêm và không cho sửa giờ trực tiếp trên thẻ đã đặt.
- **Evidence:** Nhãn vàng `Độ tự tin: Thấp — cần kiểm tra` (Option B), dòng `Trích từ gốc` và việc tách riêng `Nhiễu đã lọc (1)` / `AI đã bỏ qua` giữ nguyên bản gốc tạo được niềm tin cao ở cả 3 phiên (Minh và Tấn đều chủ động mở kiểm tra lại ảnh slide để chắc chắn AI không lọc nhầm).
- **Recovery (Thoát hiểm):** Người dùng tìm thấy và sử dụng trực tiếp được `Hoàn tác`, `Xoá gợi ý`, `Khôi phục` và `Tạm dừng tự động`. Tuy nhiên ở Option C, việc phải bấm `Hoàn tác` mới sửa được giờ của lịch AI đã đặt gây bất tiện (Tấn).

---

## 4. Quyết định Next Change (1 thay đổi sắc bén duy nhất)
- **Hướng chọn làm nền:** Giữ khung cơ chế và bố cục tập trung của **Option B (Inbox Cuối Ngày Co-Creation)**.
- **Next Change cụ thể:** **Gắn bộ chip chọn giờ nhanh (lấy từ Option C) trực tiếp vào các thẻ `Độ tự tin: Thấp / Thiếu hạn` ngay trên màn hình duyệt của Option B, kèm cơ chế đẩy cảnh báo sớm ngay trong ngày nếu AI phát hiện đầu việc có hạn trước `20:00`** *(vẫn giữ nguyên tắc chỉ bật chuông khi người dùng bấm Duyệt, tuyệt đối không tự đặt lịch cho ghi chú đọc thêm)*.
- **Lý do dựa trên dữ kiện (Evidence-based):**
  - Giải quyết trực tiếp điểm khựng 3–4s khi phải gõ tay giờ ở Option B (Phiên 1 — Tấn, Phiên 2 — Minh).
  - Đáp ứng nhu cầu *"UI hiện hết đầu việc của B + tốc độ chọn lịch nhanh của C"* (Phiên 3 — Huy) mà không mắc lỗi mất kiểm soát khi tách 2 màn hay AI tự ý đặt lịch (3/3 phiên).
  - Bịt lỗ hổng việc gấp trong ngày trước `20:00` (Phiên 1 & Phiên 2).

---

## 5. Ẩn số chưa được chứng minh (Still Unproven)
- **Ẩn số 1 — Tỷ lệ duy trì thói quen mở Inbox `20:00` ngoài đời thật:** Trong 3 phiên test có điều phối, người dùng mở sẵn Inbox để thao tác; chưa kiểm chứng trong 7–14 ngày thật khi buổi tối bận rộn, liệu người dùng có mở thông báo `20:00` đều đặn hay bỏ qua như cách họ bỏ qua việc rà ghi chú.
- **Ẩn số 2 — Độ chính xác của AI với dữ liệu thực tế phức tạp & đa kênh:** Bộ test mới dùng 5 mẩu dữ liệu tương đối rõ chữ; chưa kiểm chứng khi người dùng ghi tắt, tối nghĩa, ảnh chụp mờ hoặc ghi phân mảnh trên nhiều app (Zalo + Obsidian + ảnh thư viện) với số lượng 10–20 mẩu/ngày.
- **Ẩn số 3 — Hành vi ở nhóm người dùng ngoài sinh viên:** Cả 3 người thử (Tấn, Minh, Huy) đều là sinh viên; chưa kiểm chứng với người đi làm có tần suất họp/việc gấp dày đặc hơn.
