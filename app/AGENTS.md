# Quy ước dự án

## 1. Hủy lịch (Soft delete, không xóa dữ liệu)
- Bảng `bookings` phải có cột `cancelled_at TEXT` (nếu database đã tồn tại chưa có cột này, tự động `ALTER TABLE bookings ADD COLUMN cancelled_at TEXT` khi khởi động).
- Khi hủy lịch, **không được** `DELETE` dòng dữ liệu khỏi bảng `bookings`; chỉ ghi thời điểm hủy (ISO string, ví dụ `new Date().toISOString()`) vào cột `cancelled_at`.
- Kiểm chứng bằng `npm run show:bookings`: dòng đã hủy vẫn còn trong bảng và có giá trị ở `cancelled_at`.

## 2. API hủy lịch
- Endpoint hủy lịch là `PATCH /api/bookings/:id/cancel` (không dùng `DELETE /api/bookings/:id`).
- Nếu `id` không tồn tại hoặc đã hủy (`cancelled_at IS NOT NULL`), trả về HTTP `404` với JSON `{ error: 'Không tìm thấy' }`.
- Nếu hủy thành công, trả về HTTP `200` với JSON `{ ok: true }`.
- Giao diện (`src/MyBookings.jsx`) khi xác nhận hủy phải gọi `PATCH /api/bookings/${id}/cancel`.

## 3. Lọc danh sách và đặt lại khung giờ đã hủy
- `GET /api/bookings` (cả khi có và không có query `owner`) chỉ trả về các lịch chưa hủy (`cancelled_at IS NULL`).
- `POST /api/bookings` khi kiểm tra trùng giờ (`clash`) chỉ xét các lịch chưa hủy (`cancelled_at IS NULL`), để khung giờ của lịch đã hủy có thể đặt lại được.

## 4. Giao diện & Build
- Giữ nguyên cấu trúc giao diện thẻ, xác nhận hủy trên thẻ bằng nút `"Chắc chắn hủy"`, và trạng thái trống có nút `"Đặt phòng"`.
- Sau khi sửa, `npm run build` phải chạy thành công không lỗi.
