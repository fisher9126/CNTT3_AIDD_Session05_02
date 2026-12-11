# Báo cáo bài 2: Quy ước chung chung làm mất dữ liệu (`ex02/app`)

## 1. Bảng các dòng không kiểm được / còn thiếu trong `AGENTS.md` ban đầu

| STT | Điều cần kiểm | Đang thấy (trước sửa) | Phải là | Bằng chứng |
| --- | --- | --- | --- | --- |
| 1 | Hủy lịch (giữ dữ liệu) | Dòng `id=1` biến mất khỏi bảng `bookings`, chưa có cột `cancelled_at` (`AGENTS.md` chỉ ghi chung *"không làm mất thông tin quan trọng"*) | Không `DELETE` dòng; giữ nguyên dòng và ghi thời điểm hủy vào `cancelled_at` | `npm run show:bookings` trước & sau `DELETE /api/bookings/1` |
| 2 | API hủy lịch | Dùng `DELETE /api/bookings/:id` (`AGENTS.md` chỉ ghi *"API viết theo chuẩn REST"*) | Dùng `PATCH /api/bookings/:id/cancel`, trả `200` khi hủy thành công, `404` nếu không tìm thấy hoặc đã hủy | `app/server/index.js`, `app/src/MyBookings.jsx` |
| 3 | Lịch đã hủy & đặt lại khung giờ | Chưa có quy ước lọc `cancelled_at IS NULL` cho `GET /api/bookings` và kiểm tra trùng giờ ở `POST /api/bookings` | `GET /api/bookings` chỉ trả lịch `cancelled_at IS NULL`; `POST /api/bookings` cho phép đặt lại khung giờ của lịch đã hủy | `app/AGENTS.md` cũ thiếu hoàn toàn quy ước này |

## 2. Kết quả kiểm chứng sau khi giao hội thoại mới sửa theo `AGENTS.md`
- `PATCH /api/bookings/2/cancel` → `HTTP 200 {"ok":true}`.
- `npm run show:bookings`: dòng `id=2` (`Demo cho khách`, `2026-12-15`, `14:00`–`15:30`) vẫn còn trong bảng với `cancelled_at = '2026-12-11T07:52:38.390Z'`.
- `GET /api/bookings?owner=Nam`: không còn trả về `id=2`.
- `POST /api/bookings` đặt lại đúng khung giờ `roomId: 3`, `2026-12-15`, `14:00`–`15:30` → `HTTP 201 {"ok":true}` (tạo `id=4`).
- `npm run build`: build thành công không lỗi.
