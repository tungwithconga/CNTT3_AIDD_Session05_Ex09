# Bàn giao tính năng Đổi phòng (Change Room)

## 1. Quy tắc nghiệp vụ
- **Không sửa dòng cũ:** Khi đổi phòng, đánh dấu hủy lịch cũ (`cancelled_at = new Date().toISOString()`) và tạo một lịch mới với `room_id` mới, giữ nguyên `owner`, `title`, `date`, `start_time`, `end_time`.
- **Kiểm tra trùng giờ phòng đích:** Nếu phòng đích đã có lịch chưa hủy (`cancelled_at IS NULL`) trùng khung giờ đó thì trả về lỗi `409` (`Phòng đích đã có người đặt trong giờ này`), lịch cũ giữ nguyên.

## 2. Đã xong (Hội thoại 1)
- Thiết kế và dựng giao diện "Đổi phòng" trong `src/MyBookings.jsx`:
  - Thêm nút **Đổi phòng** cạnh nút **Đổi giờ** và **Hủy lịch** trên mỗi thẻ lịch.
  - Khi bấm **Đổi phòng**, mở form inline `.booking-edit-form` ngay trên thẻ với `<select>` chọn phòng đích (tải từ `GET /api/rooms`, loại trừ phòng hiện tại) và nút **Lưu phòng** / **Đóng**.
  - Đã kiểm tra giao diện hiển thị form chọn phòng và đóng/mở form.

## 3. Chưa xong (Hội thoại 2)
- Thêm endpoint `PATCH /api/bookings/:id/change-room` trong `server/index.js` (nhận `{roomId}`, kiểm tra trùng giờ phòng đích, dùng transaction `BEGIN` / `COMMIT` để cập nhật `cancelled_at` dòng cũ và `INSERT` dòng mới).
- Nối hàm `saveRoomChange` trong `src/MyBookings.jsx` gọi `PATCH /api/bookings/:id/change-room`, cập nhật danh sách hoặc hiển thị lỗi khi trùng giờ.
- Kiểm tra cả 2 trường hợp: đổi phòng thành công và đổi phòng bị trùng giờ.
