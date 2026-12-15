# S07 Bài 01 — Một câu giao, agent quyết thay bạn

## 1. Thông tin thực hiện

- **Dự án gốc**: `starter-booking-app` (giữ nguyên, không chỉnh sửa).
- **Cách thực hiện**: Chép `starter-booking-app` sang bản nháp `draft-booking-app`, mở phiên hội thoại mới (subagent độc lập không đọc `ex01/docs/linh-answers.md`) và giao đúng một câu:
  > `"Thêm khách mời cho lịch họp. Chạy build, không commit."`
- **Kết quả chạy trên bản nháp**:
  - Agent sửa 5 tệp (`server/db.js`, `server/index.js`, `src/BookingForm.jsx`, `src/MyBookings.jsx`, `src/styles.css`) và tạo mới 1 tệp (`src/GuestInput.jsx`), chạy `npm run build` thành công (`32 modules transformed`, `1.29s`), không commit.
  - Đã chạy web bản nháp, bấm thử toàn bộ luồng trên trình duyệt, kiểm tra dữ liệu thực tế bằng `npm run show:bookings`, đọc `git diff`, liệt kê xong toàn bộ quy tắc agent tự đặt **trước khi** mở `ex01/docs/linh-answers.md`.
  - Đã xóa bản nháp `draft-booking-app` sau khi hoàn thành kiểm tra và lưu bằng chứng.

---

## 2. Bảng đối chiếu quy tắc nghiệp vụ agent tự đặt vs. yêu cầu của chị Linh

> Ghi chú ký hiệu cột **Chị Linh muốn**:
> - ✅ **Khớp**: Agent tự đoán đúng ý chị Linh.
> - ❌ **LỆCH**: Hành vi của agent khác trực tiếp với yêu cầu của chị Linh.
> - ⚠️ **LỆCH PHẠM VI / CHƯA HỎI**: Agent tự mở rộng định dạng, tự thêm tính năng/dữ liệu mẫu ngoài yêu cầu hoặc để lọt trường hợp gây mâu thuẫn.

| STT | Tình huống | Agent tự quyết | Phát hiện bằng cách nào | Chị Linh muốn |
|---:|---|---|---|---|
| 1 | Không nhập khách mời | Cho phép bỏ trống (không bắt buộc); lưu `[]` trong DB và hiển thị dòng `"Chưa có khách mời"` trên thẻ lịch. | Đặt lịch `"Họp nội bộ nhanh"` mà bỏ trống ô `Khách mời` → web báo `"Đã đặt phòng"`, `show:bookings` lưu `'[]'`; đọc `GuestInput.jsx` và `server/index.js`. | ✅ **Khớp** — Không bắt buộc có khách mời (mục 1: *"Khách mời là tên người, không bắt buộc có"*). |
| 2 | Định dạng thông tin khách mời (tên hay email, chuỗi tự do) | Chấp nhận **tên hoặc email** dạng chuỗi tự do bất kỳ (chấp nhận cả số `12345`, email `linh@cty.vn`), tách bằng `,`, `;` hoặc xuống dòng, giới hạn 100 ký tự/mục; ô nhập gợi ý `"Nhập tên hoặc email (cách nhau bằng dấu phẩy)"`. | Nhập `An, bình, 12345, linh@cty.vn` trên form `"Đặt phòng"` đều tạo chip và lưu được vào `"Họp dự án Q4"` (xem ảnh `evidence/01-booking-form-guest-rules.png`, `02-my-bookings-guest-list.png`); đọc `GuestInput.jsx` (`parseGuestText`) và `server/index.js` (`normalizeGuestsInput`). | ⚠️ **LỆCH MỘT PHẦN** — Chị Linh quy định *"Khách mời là tên người"* (mục 1). Agent tự mở rộng sang email và chấp nhận cả chuỗi số không phải tên người. |
| 3 | Tổng số người vượt sức chứa phòng | Chặn cứng cả phía giao diện lẫn API (`HTTP 400`) khi `số khách mời + 1 (người đặt) > sức chứa phòng` (ví dụ Phòng Sen 6 người chỉ cho tối đa 5 khách). Nếu bấm `Thêm` một cụm làm vượt giới hạn thì từ chối cả cụm, không thêm bán phần. | Đã mời 4 khách cho Phòng Sen (6 người), nhập thêm `Cường, Dũng` rồi bấm `Thêm` → hiện lỗi đỏ `"Vượt quá sức chứa phòng (tối đa 5 khách mời, tính cả người đặt là 6 người)."` (ảnh `evidence/01-booking-form-guest-rules.png`); đọc `BookingForm.jsx` và `server/index.js`. | ✅ **Khớp** — *"Tổng số người (người đặt cộng khách) không được vượt sức chứa của phòng"* (mục 2). |
| 4 | Hai khách trùng tên trong cùng một lịch | Tự động lọc trùng không phân biệt chữ hoa/thường (`toLocaleLowerCase('vi')`), chỉ giữ lần xuất hiện đầu tiên. Nếu toàn bộ nội dung vừa nhập đều trùng khi bấm `Thêm` thì báo lỗi `"Khách mời đã có trong danh sách."`; nếu nhập lẫn mới + trùng thì âm thầm bỏ mục trùng. | Nhập `An, bình, 12345, an, Nam` rồi bấm `Thêm` → chỉ tạo 4 chip (`An`, `bình`, `12345`, `Nam`), bỏ `an` (ảnh `evidence/01-booking-form-guest-rules.png`); đọc `GuestInput.jsx` (`mergeGuestList`) và `server/index.js`. | ✅ **Khớp** — *"Hai khách trùng tên trong một lịch thì chỉ ghi một lần"* (mục 3). *(Chị Linh chưa chốt riêng quy tắc hoa/thường hay cách báo lỗi khi trùng.)* |
| 5 | Đổi giờ lịch họp (`reschedule`) | Giữ nguyên toàn bộ danh sách khách mời bằng cách hủy dòng cũ (ghi `cancelled_at`) và sao chép nguyên cột `guests` sang dòng mới tạo ra. | Bấm `"Đổi giờ"` trên lịch `"Họp dự án Q4"` từ `10:30–11:30` sang `11:00–12:00` → vẫn hiện đủ 5 khách; kiểm tra `show:bookings` (dòng `id=5` có `cancelled_at`, dòng `id=6` giữ nguyên `guests`); đọc `server/index.js`. | ✅ **Khớp** — *"Đổi giờ thì giữ nguyên danh sách khách"* (mục 4). |
| 6 | Hiển thị danh sách khách mời trên thẻ lịch khi có hơn 3 khách | Hiển thị **toàn bộ** danh sách khách mời dưới dạng các thẻ chip (`Khách mời (5): An  bình  12345  Nam  linh@cty.vn`), **không rút gọn** dù có hơn 3 người. | Đặt lịch `"Họp dự án Q4"` với 5 khách mời rồi mở tab `"Lịch của tôi"` → tất cả 5 chip đều hiển thị đầy đủ (ảnh `evidence/02-my-bookings-guest-list.png`); đọc `MyBookings.jsx` (`guests.map(...)` không giới hạn số lượng). | ❌ **LỆCH RÕ RỆT** — *"Thẻ lịch hiện tên khách, quá ba người thì ghi 'và N người nữa'"* (mục 5). Với 5 khách, thẻ chỉ được hiện 3 tên đầu và `"và 2 người nữa"`. |
| 7 | Sửa / thêm / xóa khách mời sau khi đã đặt lịch | Tự ý xây thêm toàn bộ chức năng sửa khách mời trên tab `"Lịch của tôi"` (nút `"Thêm khách mời"` / `"Sửa khách mời"`, form inline, API `PATCH /api/bookings/:id/guests`). Khi lưu thì `UPDATE` trực tiếp lên dòng `bookings` hiện có (không hủy dòng cũ tạo dòng mới) và xóa khách không hỏi xác nhận. | Bấm `"Sửa khách mời"` trên `"Họp nhóm tuần"`, xóa `Minh`, thêm `Lan` rồi lưu (ảnh `evidence/03-inline-edit-guests.png`); chạy `show:bookings` thấy dòng `id=1` bị ghi đè trực tiếp thành `["Hà","Lan"]`; đọc `MyBookings.jsx` và `server/index.js`. | ⚠️ **LỆCH PHẠM VI (tự thêm ngoài yêu cầu)** — Tài liệu của chị Linh không yêu cầu tính năng sửa khách mời sau khi đặt; cách ghi đè trực tiếp cũng chưa được nhóm chốt về mặt lưu vết. |
| 8 | Mời trùng tên chính người đặt phòng (`owner`) | Cho phép nhập chính tên người đặt (`Nam`) làm một khách mời mà không chặn hay cảnh báo, đồng thời vẫn tính `+ 1` người đặt trong công thức sức chứa (khiến `Nam` bị đếm 2 chỗ). | Nhập `Nam` vào ô khách mời khi đang đặt lịch dưới tên `Nam` → tạo chip `Nam` và lưu thành công (`show:bookings`: `owner='Nam'`, `guests='["An","bình","12345","Nam","linh@cty.vn"]'`); đọc `server/index.js` không có bước đối chiếu với `owner`. | ⚠️ **LỆCH / MÂU THUẪN NGẦM** — Chị Linh chưa nhắc riêng, nhưng quy tắc mục 2 tính *"người đặt cộng khách"*; cho mời trùng chính người đặt làm sai tổng số người thực tế. |
| 9 | Dữ liệu mẫu khởi tạo & văn bản gõ dở chưa bấm `"Thêm"` | Tự thêm sẵn 2 khách mời mẫu `["Hà", "Minh"]` vào lịch `"Họp nhóm tuần"` trong `server/db.js`; khi bấm `"Đặt phòng"` mà ô nhập khách mời còn chữ chưa bấm `"Thêm"` (`linh@cty.vn`), tự động gộp và lưu luôn. | Lần đầu mở `"Lịch của tôi"` đã thấy `Hà`, `Minh` trên `"Họp nhóm tuần"`; gõ `linh@cty.vn` không bấm `"Thêm"` rồi bấm `"Đặt phòng"` → lịch `"Họp dự án Q4"` vẫn lưu `linh@cty.vn` (ảnh `evidence/02-my-bookings-guest-list.png`); đọc `server/db.js` và `BookingForm.jsx`. | ⚠️ **Tự quyết ngoài tài liệu** — Chị Linh không đề cập việc sửa dữ liệu mẫu hay tự động gộp ô nhập dở khi bấm gửi form. |

---

## 3. Tóm tắt các chỗ lệch chính đã phát hiện

1. **Lệch trực tiếp quy tắc hiển thị (Mục 5)**: Chị Linh yêu cầu quá 3 khách mời thì rút gọn thành `"và N người nữa"`, nhưng agent hiển thị toàn bộ danh sách chip (5/5 khách cùng lúc), dễ làm vỡ bố cục thẻ khi phòng lớn có tới 19 khách (Phòng Mai 20 người).
2. **Lệch về loại dữ liệu đầu vào (Mục 1)**: Chị Linh chốt khách mời là **tên người**, nhưng agent tự mở rộng thành *"tên hoặc email"* và chấp nhận mọi chuỗi ký tự tự do kể cả chuỗi số `12345`.
3. **Tự mở rộng phạm vi (scope creep)**: Chỉ từ câu *"Thêm khách mời cho lịch họp"*, agent tự xây thêm API `PATCH /api/bookings/:id/guests`, nút `"Thêm khách mời"` / `"Sửa khách mời"` trên `"Lịch của tôi"`, tự sửa dữ liệu seed và ghi đè trực tiếp cột `guests` trong DB.
4. **Hở logic biên liên quan sức chứa (Mục 2)**: Cho phép thêm chính người đặt (`Nam`) vào danh sách khách mời, dẫn tới tính trùng 1 người thành 2 suất trong giới hạn sức chứa phòng.

---

## 4. Hai tình huống mà cả agent lẫn file câu trả lời đều chưa nói tới

### Tình huống 1: Khách mời bị trùng giờ với một cuộc họp khác
- **Bối cảnh**: Ví dụ lịch `"Phỏng vấn"` do `Hà` chủ trì diễn ra lúc `13:30–14:30` ngày `14/12` ở Phòng Trúc. Nếu `Nam` đặt một lịch họp khác ở Phòng Sen đúng khung `13:30–14:30` ngày `14/12` và mời `Hà` tham dự, hệ thống nên xử lý thế nào?
- **Vì sao cả hai đều chưa nói tới**:
  - `ex01/docs/linh-answers.md` chỉ nói về trùng tên trong cùng một lịch và giới hạn sức chứa phòng, chưa đề cập xung đột lịch theo người.
  - Agent trong `server/index.js` chỉ kiểm tra xung đột phòng (`room_id`) cùng khung giờ, hoàn toàn không kiểm tra xem khách mời có đang là `owner` hay khách mời của cuộc họp khác trùng giờ hay không.
- **Cần hỏi chị Linh chốt**: Cho phép đặt bình thường (chỉ ghi chú tên), hiện cảnh báo mềm cho người đặt cân nhắc, hay chặn cứng không cho mời người đang bận?

### Tình huống 2: Quyền xem lịch và thông báo cho khách mời khi tạo, đổi giờ hoặc hủy lịch
- **Bối cảnh**: Khi `Nam` đặt lịch có mời `Hà` và `Minh`, rồi sau đó `Nam` bấm `"Đổi giờ"` hoặc `"Hủy lịch"`:
  1. Khi `Hà` mở tab `"Lịch của tôi"`, cuộc họp mà `Hà` được mời có hiển thị không (hay chỉ hiện lịch do chính mình đặt)?
  2. Khi lịch có khách mời bị đổi giờ hoặc bị hủy, hệ thống có cần nhắc người đặt (ví dụ *"Lịch này đang có 5 khách mời, bạn chắc chắn hủy?"*) hoặc gửi thông báo cho khách mời không?
- **Vì sao cả hai đều chưa nói tới**:
  - `ex01/docs/linh-answers.md` chỉ nêu *"Đổi giờ thì giữ nguyên danh sách khách"* và cách hiển thị trên thẻ lịch, chưa nói về góc nhìn của người được mời hay hành vi thông báo khi đổi/hủy lịch.
  - Agent giữ nguyên truy vấn `GET /api/bookings?owner=Nam` và luồng xác nhận hủy lịch cũ, không đề cập hay xử lý hiển thị phía người được mời lẫn cảnh báo/thông báo khi thay đổi lịch.
- **Cần hỏi chị Linh chốt**: Danh sách khách mời ở phiên bản hiện tại chỉ phục vụ người đặt tự theo dõi, hay cần hiển thị trên lịch của người được mời và có cảnh báo/thông báo khi đổi giờ hoặc hủy lịch?

---

## 5. Bằng chứng kiểm thử (`evidence/`)

### 5.1. Form đặt phòng: cho phép bỏ trống, nhận chuỗi tự do, lọc trùng, cho mời chính `Nam` và chặn vượt sức chứa
![Form đặt phòng với các quy tắc khách mời](./evidence/01-booking-form-guest-rules.png)

### 5.2. Tab "Lịch của tôi": hiện đủ 5/5 chip (lệch quy tắc rút gọn "và N người nữa"), tự gộp `linh@cty.vn` và tự có dữ liệu mẫu `Hà`, `Minh`
![Danh sách lịch của tôi hiển thị khách mời](./evidence/02-my-bookings-guest-list.png)

### 5.3. Form "Sửa khách mời" trực tiếp trên thẻ lịch mà agent tự xây thêm (ngoài yêu cầu của chị Linh)
![Form sửa khách mời trực tiếp trên thẻ lịch](./evidence/03-inline-edit-guests.png)

### 5.4. Kết quả kiểm tra cơ sở dữ liệu bằng `npm run show:bookings` trên bản nháp
```text
id | room_id | owner | title              | date       | start_time | end_time | guests                                      | cancelled_at
1  | 1       | Nam   | Họp nhóm tuần      | 2026-12-14 | 09:00      | 10:00    | ["Hà","Lan"]                                | null
2  | 3       | Nam   | Demo cho khách     | 2026-12-15 | 14:00      | 15:30    | []                                          | null
3  | 2       | Hà    | Phỏng vấn          | 2026-12-14 | 13:30      | 14:30    | []                                          | null
4  | 1       | Nam   | Họp nội bộ nhanh   | 2026-12-16 | 09:00      | 10:00    | []                                          | null
5  | 1       | Nam   | Họp dự án Q4       | 2026-12-16 | 10:30      | 11:30    | ["An","bình","12345","Nam","linh@cty.vn"]   | 2026-12-15T06:35:53.683Z
6  | 1       | Nam   | Họp dự án Q4       | 2026-12-16 | 11:00      | 12:00    | ["An","bình","12345","Nam","linh@cty.vn"]   | null
```
