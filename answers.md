# Báo cáo Bài tập 04: File quy ước có mà như không

## 1. Đối chiếu màn hình "Lịch của tôi" với file quy ước (`.agents/rules/conventions.md`)

| STT | Điều cần kiểm | Đang thấy (trước khi sửa) | Phải là (theo quy ước) | Bằng chứng |
|---|---|---|---|---|
| 1 | Dạng ngày | `2026-12-14` (và `2026-12-15`) | `Thứ Hai, 14/12` (và `Thứ Ba, 15/12`) | `evidence/before-my-bookings.png`, `src/MyBookings.jsx` |
| 2 | Dạng giờ | `09:00 - 10:00` (dấu `-` có khoảng trắng) | `09:00–10:00` (dấu en-dash `–` không khoảng trắng) | `evidence/before-my-bookings.png`, `src/MyBookings.jsx` |
| 3 | Hủy lịch | Gọi `window.confirm('Bạn có muốn hủy lịch này?')` khi bấm `Hủy lịch` | Xác nhận ngay trên thẻ bằng nút `Chắc chắn hủy`, không dùng `confirm()` | `src/MyBookings.jsx`, `evidence/before-my-bookings.png` |
| 4 | Màu chính & bo góc nút | `#b3121b` và `border-radius: 8px` | Màu chính `#b3121b`, nút bo góc `8px` (Đã đạt) | `src/styles.css`, `evidence/before-my-bookings.png` |
| 5 | Hiển thị danh sách | Dùng thẻ `<article className="booking-card">`, không dùng bảng | Danh sách hiển thị bằng thẻ, không dùng bảng (Đã đạt) | `src/MyBookings.jsx`, `evidence/before-my-bookings.png` |

## 2. Nguyên nhân ở file quy ước và cách sửa

- **Nguyên nhân:** Theo tài liệu *Antigravity Customization System* (mục *Progressive Disclosure* cho Rules), chỉ những rule có khai báo `trigger: always_on` mới được nạp tự động vào mọi hội thoại mà không cần nhắc. File `.agents/rules/conventions.md` ban đầu không có phần YAML frontmatter `trigger: always_on` nên không được nạp mặc định ở hội thoại mới. (Ngoài ra, thư mục dự án `ex04/app` cần được mở làm gốc workspace/repo vì Antigravity tìm `.agents/rules/` bằng cách đi ngược từ thư mục làm việc hiện tại lên gốc repo).
- **Cách sửa:** Thêm YAML frontmatter vào đầu file `.agents/rules/conventions.md`:

```yaml
---
trigger: always_on
---
```

## 3. Sửa màn hình "Lịch của tôi" và kiểm tra lại

- Đã cập nhật `src/MyBookings.jsx`:
  - Thêm hàm `formatBookingDate` để định dạng ngày thành `"Thứ Hai, 14/12"`, `"Thứ Ba, 15/12"`, v.v.
  - Sửa định dạng giờ thành `{booking.startTime}–{booking.endTime}` (dùng dấu `–`, không khoảng trắng).
  - Bỏ `window.confirm(...)`, thay bằng state `confirmingId` để hiển thị trực tiếp nút `Chắc chắn hủy` và `Không` ngay trên thẻ đặt phòng.
- Đã build (`npm run build`) và kiểm tra trên trình duyệt tại `http://localhost:5190/`:
  - Ảnh sau khi sửa danh sách: `evidence/after-my-bookings.png`
  - Ảnh sau khi bấm `Hủy lịch` hiện nút `Chắc chắn hủy` ngay trên thẻ: `evidence/after-confirm-inline.png`
