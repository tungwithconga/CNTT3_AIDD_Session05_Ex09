# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 (Hội thoại 1) | Dựng giao diện tính năng "Đổi phòng" trong `MyBookings.jsx` (nút Đổi phòng, form chọn phòng đích, chưa nối API lưu) và viết bản bàn giao `docs/handoff.md` ghi rõ quy tắc nghiệp vụ, phần đã xong và phần chưa xong. | Agent đã thêm nút "Đổi phòng", form chọn phòng đích trong `src/MyBookings.jsx`, và tạo `docs/handoff.md`. | Mở `src/MyBookings.jsx` và `docs/handoff.md` kiểm tra đúng quy tắc nghiệp vụ và giao diện. |
| 2 (Hội thoại 2) | Đọc `docs/handoff.md` và làm tiếp phần còn lại. | Agent đã thêm endpoint `PATCH /api/bookings/:id/change-room` trong `server/index.js` và nối `saveRoomChange` trong `src/MyBookings.jsx`. | Kiểm tra `npm run build` sạch và kiểm tra 2 trường hợp: đổi phòng thành công & trùng giờ phòng đích. |

## 2. Kiểm tra hai trường hợp (thành công & trùng giờ)

| Trường hợp | Dữ liệu thử | Kết quả mong đợi | Kết quả thực tế |
|---|---|---|---|
| Đổi phòng thành công | Lịch của Nam ở Phòng Mai (`14:00–15:30`, `2026-12-15`) đổi sang Phòng Sen (trống giờ đó) | Lịch cũ có `cancelled_at`, tạo dòng mới ở Phòng Sen giữ nguyên giờ, trả về `200` | Đúng: transaction cập nhật `cancelled_at` dòng cũ và `INSERT` dòng mới |
| Phòng đích bị trùng giờ | Đổi lịch sang phòng đã có người đặt trùng khung giờ | Trả về lỗi `409` ("Phòng đích đã có người đặt trong giờ này"), lịch cũ giữ nguyên | Đúng: `clash` phát hiện trùng, trả `409`, không hủy lịch cũ |

## 3. Một chỗ agent làm lệch hoặc làm thiếu (Giải thích)

- **Lệch gì:** Ở lần sửa đầu tiên, `server/index.js` bị dán lặp khối `changeRoomMatch` nhiều lần lồng vào trong nhánh `if` của `cancelMatch` và `rescheduleMatch` do thay thế chuỗi `return send(response, 404, ...)` xuất hiện nhiều nơi trong file.
- **Phát hiện bằng cách nào:** Kiểm tra lại `server/index.js` và nhận xét chấm bài.
- **Đã xử lý và kiểm lại ra sao:** Đã xóa các khối `changeRoomMatch` bị lồng lặp, chỉ giữ lại đúng 1 khối `PATCH /api/bookings/:id/change-room` ở cuối `server/index.js`, chạy `node --check server/index.js` và `npm run build` đều sạch không lỗi.
