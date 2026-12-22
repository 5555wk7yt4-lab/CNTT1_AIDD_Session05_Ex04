# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Hoàn thành bài tập 04 ("File quy ước có mà như không") cho `ex04/app` và push lên `https://github.com/Thanh21062006/CNTT1_AIDD_Session05_Ex04.git` | Agent kiểm tra `ex04/app`, đối chiếu `MyBookings.jsx` và `styles.css` với `.agents/rules/conventions.md`, phát hiện `conventions.md` thiếu `trigger: always_on`, sửa `conventions.md`, cập nhật `MyBookings.jsx`, chụp ảnh trước/sau vào `evidence/`, viết `answers.md` và push lên GitHub. | Chạy `npm run build`, mở `http://localhost:5190/` kiểm tra giao diện "Lịch của tôi" trước và sau khi sửa qua ảnh chụp `evidence/before-my-bookings.png`, `evidence/after-my-bookings.png`, `evidence/after-confirm-inline.png`. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không có lỗi lệch quy ước sau khi sửa `MyBookings.jsx`; tuy nhiên lưu ý thao tác "Mở hội thoại mới, hỏi agent đang thấy quy tắc nào, chụp câu trả lời" cần mở trực tiếp thư mục `ex04/app` làm workspace root trong Antigravity để agent đọc `.agents/rules/conventions.md` tự động.
- Phát hiện bằng cách nào: Đọc tài liệu `agy-customizations/SKILL.md` (cơ chế tìm `.agents/rules/` đi ngược từ thư mục làm việc hiện tại lên gốc repo chứa `.git`).
- Đã xử lý và kiểm lại ra sao: Đã thêm `trigger: always_on` vào `.agents/rules/conventions.md`, khởi tạo git ngay trong `ex04/app`, và kiểm tra lại toàn bộ giao diện trên trình duyệt.
