# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Thêm khách mời cho lịch họp. Chạy build, không commit. | Agent sửa 5 tệp (`server/db.js`, `server/index.js`, `src/BookingForm.jsx`, `src/MyBookings.jsx`, `src/styles.css`) và tạo mới `src/GuestInput.jsx`: thêm cột `guests TEXT NOT NULL DEFAULT '[]'`, thêm dữ liệu mẫu `["Hà","Minh"]`, hỗ trợ nhập khách mời dạng tên hoặc email tách bằng dấu phẩy, lọc trùng không phân biệt hoa/thường, chặn vượt sức chứa `capacity - 1`, thêm API `PATCH /api/bookings/:id/guests` cùng nút `Thêm khách mời` / `Sửa khách mời` trên `Lịch của tôi`, giữ nguyên khách mời khi đổi giờ (`reschedule`), chạy `npm run build` thành công (`32 modules transformed`, `1.29s`) và không commit. | 1) Kiểm tra `git status`, `git diff` và đọc toàn bộ `src/GuestInput.jsx`, `server/index.js`, `src/BookingForm.jsx`, `src/MyBookings.jsx`.<br>2) Chạy web bản nháp trên trình duyệt, bấm thử đặt lịch không nhập khách mời, nhập chuỗi tự do + số + trùng + tên người đặt (`An, bình, 12345, an, Nam`), nhập vượt sức chứa Phòng Sen 6 người (`Cường, Dũng`), gửi form khi ô nhập còn text `linh@cty.vn` chưa bấm `Thêm`, đổi giờ lịch có 5 khách mời, và sửa khách mời trực tiếp trên thẻ lịch.<br>3) Chạy `npm run show:bookings` kiểm tra dữ liệu SQLite và chụp 3 ảnh bằng chứng trong `evidence/`.<br>4) Lập xong danh sách quy tắc agent tự đặt rồi mới mở `ex01/docs/linh-answers.md` để đối chiếu. |

## 2. Quyết định đã chốt

| Tình huống | Bạn chọn | Lý do |
|---|---|---|
| Cách chạy thử câu giao một dòng | Chép `starter-booking-app` sang bản nháp `draft-booking-app`, mở phiên hội thoại mới tách biệt và không mở `ex01/docs/linh-answers.md` trước khi liệt kê xong quyết định của agent. | Đảm bảo đúng tinh thần bài tập: quan sát trung thực những gì agent tự suy đoán khi không có đặc tả, tránh thiên kiến khi kiểm tra và giữ sạch dự án gốc. |
| Tiêu chuẩn đối chiếu quy tắc nghiệp vụ | Lấy `ex01/docs/linh-answers.md` làm nguồn chốt duy nhất cho hành vi mong muốn, ghi rõ từng chỗ khớp, chỗ lệch và chỗ cả hai bên đều chưa đề cập. | Chỉ chị Linh và nhóm có quyền quyết định nghiệp vụ; mục tiêu của bài là nhận diện rủi ro khi giao việc mơ hồ, không sửa code bản nháp để chạy theo đáp án. |
| Xử lý bản nháp sau khi thu thập xong bằng chứng | Xóa hoàn toàn thư mục `draft-booking-app` sau khi đã kiểm thử, chụp ảnh vào `evidence/` và trích xuất `git diff` / `show:bookings`. | Thực hiện đúng yêu cầu *"Bỏ bản nháp"* của đề bài, chỉ giữ lại sản phẩm phân tích, `ai-log.md` và `evidence/` trong thư mục nộp bài. |

## 3. Một chỗ agent làm lệch, làm thiếu hoặc tự đoán

- Lệch gì:
  1. **Hiển thị danh sách khách mời trên thẻ lịch khi có hơn 3 người**: Agent hiển thị đầy đủ toàn bộ tất cả thẻ chip khách mời (`Khách mời (5): An  bình  12345  Nam  linh@cty.vn`), trong khi chị Linh yêu cầu *"Thẻ lịch hiện tên khách, quá ba người thì ghi 'và N người nữa'"*.
  2. **Kiểu dữ liệu và phạm vi tính năng tự đoán thêm**: Agent tự mở rộng đầu vào thành *"tên hoặc email"* (chấp nhận cả chuỗi số `12345`) thay vì chỉ tên người; tự thêm tính năng `"Sửa khách mời"` sau khi đặt với cơ chế `UPDATE` trực tiếp trên DB; tự sửa dữ liệu mẫu; và cho phép mời trùng chính tên người đặt (`Nam`) khiến 1 người bị tính 2 chỗ vào sức chứa phòng.
- Phát hiện bằng cách nào:
  - Đặt lịch `"Họp dự án Q4"` với 5 khách mời (`An`, `bình`, `12345`, `Nam`, `linh@cty.vn`) trên web bản nháp rồi mở tab `"Lịch của tôi"` → thấy cả 5 thẻ chip hiện ra không rút gọn (ảnh `evidence/02-my-bookings-guest-list.png`) và thấy nút `"Sửa khách mời"` / `"Thêm khách mời"` (ảnh `evidence/03-inline-edit-guests.png`).
  - Đọc `src/MyBookings.jsx`, `src/GuestInput.jsx`, `server/index.js`, `server/db.js` và chạy `npm run show:bookings`, sau đó đối chiếu với `ex01/docs/linh-answers.md`.
- Đã xử lý và kiểm lại ra sao:
  - Bài 01 không yêu cầu sửa tiếp trên bản nháp mà yêu cầu ghi nhận rõ các chỗ lệch, bổ sung 2 tình huống chưa được đề cập và bỏ bản nháp. Đã đánh dấu đầy đủ các chỗ lệch trong bảng đối chiếu ở `README.md`, lưu 3 ảnh chụp màn hình kiểm chứng trong `evidence/`, và xóa bỏ hoàn toàn thư mục `draft-booking-app` (đã xác nhận `draft-booking-app` không còn tồn tại và `starter-booking-app` còn nguyên trạng).
