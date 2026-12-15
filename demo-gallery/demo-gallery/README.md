# Demo Gallery – Trang demo của học viên

Mọi học viên đều có thể **thêm / sửa / xoá**: Tên + Link demo.
Sau khi lưu link, server tự mở trang đó bằng trình duyệt ẩn (Playwright/Chromium),
chụp ảnh màn hình 1280×800 và hiển thị ảnh demo. Bấm vào ảnh để xem lớn.

## Cài đặt (cần Node.js 18+)

    npm run setup     # cài thư viện + tải Chromium (chỉ làm 1 lần)
    npm start         # mở http://localhost:3000

Đổi cổng: `PORT=8080 npm start`

## Cấu trúc
- `server.js` – API + chụp ảnh (tối đa 2 trang cùng lúc, có hàng đợi)
- `public/index.html` – giao diện
- `data/students.json` – dữ liệu (tự tạo)
- `public/screenshots/` – ảnh chụp

## Chức năng
- Sửa link → tự chụp lại ảnh mới. Nút **Chụp lại** khi trang demo đã cập nhật.
- Link lỗi / không truy cập được → thẻ hiển thị lý do.
- Trang tự làm mới 15 giây/lần để thấy thay đổi của người khác.

Lưu ý: không có đăng nhập – ai có link trang đều sửa/xoá được. Hãy chạy trong mạng nội bộ lớp học
hoặc thêm mật khẩu nếu đưa lên Internet.
