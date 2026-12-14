# Báo cáo kiểm thử — Trang "Chi phí gia đình 50 triệu"

| Mục | Nội dung |
|---|---|
| Đối tượng | `ngan-sach-gia-dinh/index.html` |
| Ngày kiểm thử | 14/12/2026 |
| Môi trường | Google Chrome (headless), Windows 11; viewport 1262 px và 504 px |
| Cách kiểm thử | Chạy 28 ca kiểm thử tự động ngay trên trang thật (tác động qua DOM: nhập số, bấm nút, đổi loại), cộng 1 ca dữ liệu lưu bị hỏng và chụp ảnh màn hình |

## Tóm tắt

| Tổng số ca | Đạt | Không đạt |
|---|---|---|
| 29 | 25 | 4 |

Các chức năng chính đều chạy đúng: tính tổng, số còn dư hoặc bội chi, tỷ lệ 50/30/20, thêm, sửa, xóa, hoàn tác, khôi phục mẫu, lưu vào trình duyệt và sao chép CSV. Không tìm thấy lỗi tính toán. Có 4 lỗi, đều ở mức nhẹ hoặc trung bình, chủ yếu về hiển thị.

## Kết quả chi tiết

### 1. Hiển thị ban đầu (số liệu mẫu)

| Mã | Ca kiểm thử | Kết quả |
|---|---|---|
| TC01 | Thu nhập mặc định hiển thị `50.000.000` | ✅ Đạt |
| TC02 | Nút "Hoàn tác" bị vô hiệu khi chưa có thao tác | ✅ Đạt |
| TC03 | Tổng chi tiêu = `49,5 tr` | ✅ Đạt |
| TC04 | Để dành & đầu tư = `8,5 tr · 17%` | ✅ Đạt |
| TC05 | Ô "Còn dư cuối tháng" = `0,5 tr`, nền xanh | ✅ Đạt |
| TC06 | Có 9 nhóm và 23 khoản | ✅ Đạt |
| TC07 | Thanh phân bổ có 9 đoạn nhóm và 1 đoạn "Còn dư" | ✅ Đạt |
| TC08 | Tổng nhóm Nhà ở = `9,7 tr`, `19%` | ✅ Đạt |
| TC09 | 50/30/20: thiết yếu 64%, mong muốn 18%, tiết kiệm 17% | ✅ Đạt |
| TC10 | Câu nhận xét nêu đúng 2 khoản lớn nhất và cảnh báo vượt 50% | ✅ Đạt |

### 2. Sửa số liệu

| Mã | Ca kiểm thử | Kết quả |
|---|---|---|
| TC11 | Sửa tiền thuê thành 10.000.000 → tổng 50,5 tr, "Bội chi 0,5 tr", nền hồng | ✅ Đạt |
| TC12 | Hoàn tác trả tiền thuê về 9.000.000 | ✅ Đạt |
| TC13 | Ô số tiền bỏ ký tự lạ: `12abc345` → `12.345` | ✅ Đạt |
| TC14 | Thu nhập 60 tr → còn dư 10,5 tr, tiết kiệm 14% | ✅ Đạt |
| TC15 | Thu nhập 0 → không có NaN/Infinity, bội chi 49,5 tr, tỷ lệ 0% | ✅ Đạt |
| TC19 | Đổi loại "Ăn ngoài, cà phê" sang Tiết kiệm → tiết kiệm `11 tr · 22%` | ✅ Đạt |

### 3. Thêm, xóa, hoàn tác, khôi phục

| Mã | Ca kiểm thử | Kết quả |
|---|---|---|
| TC16 | Thêm khoản ở "Hưởng thụ" → loại Mong muốn, con trỏ nằm ở ô tên | ✅ Đạt |
| TC17 | Thêm khoản ở "Tiết kiệm & đầu tư" → loại Tiết kiệm | ✅ Đạt |
| TC18 | Xóa khoản tiền thuê → còn 22 khoản, tổng 40,5 tr | ✅ Đạt |
| TC22 | "Khôi phục mẫu" đưa thu nhập về 50 tr; "Hoàn tác" lấy lại 70 tr | ✅ Đạt |

### 4. Lưu dữ liệu, bảo mật, CSV

| Mã | Ca kiểm thử | Kết quả |
|---|---|---|
| TC20 | Tên khoản chứa HTML (`<img onerror=…>`) không chạy mã | ✅ Đạt |
| TC21 | Thay đổi được lưu vào localStorage (`ngansach-gd-50tr-v1`) | ✅ Đạt |
| TC23 | CSV có 25 dòng, đúng tiêu đề, có dòng "Thu nhập", thoát đúng dấu `"` và dấu phẩy | ✅ Đạt |
| TC24 | Sao chép thất bại → nút báo "Không sao chép được", sau 1,8 giây trở lại như cũ | ✅ Đạt |
| TC29 | Dữ liệu lưu thiếu trường `inc` (bị hỏng hoặc từ phiên bản cũ) | ❌ Không đạt |

### 5. Hiển thị và bố cục

| Mã | Ca kiểm thử | Kết quả |
|---|---|---|
| TC25 | Khoản nhỏ (3.000 ₫) có tổng nhóm khác "0 tr" | ❌ Không đạt |
| TC26 | Bội chi được thể hiện trên thanh phân bổ | ❌ Không đạt |
| TC27 | Tên khoản không bị cắt chữ trong ô nhập (màn rộng 1262 px) | ❌ Không đạt |
| TC28 | Thanh điều hướng có liên kết dùng được | ✅ Đạt (ở 1262 px và 504 px) |

## Lỗi phát hiện

### BUG-01: Tên khoản dài bị cắt trên màn hình máy tính (TC27). Mức độ: trung bình

- **Hiện tượng:** Ở bề rộng 1262 px, 9/23 tên khoản không hiện hết, ví dụ "Tiền thuê căn hộ 2 phòn…", "Bảo hiểm sức khỏe / nhâ…", "Đầu tư (chứng chỉ quỹ, và…".
- **Nguyên nhân:** Mỗi hàng `.row` chia cột `1fr 9.5em 7.5em 44px` trong thẻ nhóm rộng khoảng 460 px, nên ô tên chỉ còn khoảng 190 px.
- **Gợi ý:** Thu hẹp cột số tiền và cột loại, hoặc cho ô tên chiếm cả một dòng (như bố cục màn hẹp), hoặc thêm `title` để xem tên đầy đủ khi rê chuột.

### BUG-02: Bội chi không hiện trên thanh phân bổ (TC26). Mức độ: trung bình

- **Hiện tượng:** Khi thu nhập 30 tr mà chi 49,5 tr, thanh phân bổ chỉ co các nhóm theo tổng chi. Không có phần nào cho thấy đã chi vượt thu nhập.
- **Nguyên nhân:** CSS đã khai báo `.seg.over` (nền hồng) nhưng mã JavaScript không tạo đoạn này.
- **Gợi ý:** Khi `left < 0`, vẽ vạch mốc thu nhập hoặc tô phần vượt bằng `.seg.over`, và cập nhật `aria-label` của thanh.

### BUG-03: Khoản nhỏ hiển thị "0 tr" (TC25). Mức độ: nhẹ

- **Hiện tượng:** Nhóm có tổng 3.000 ₫ hiện là "0 tr". Hàm `tr()` làm tròn đến 0,01 triệu, nên mọi số dưới 5.000 ₫ đều thành 0.
- **Gợi ý:** Với số dưới 1 triệu thì hiển thị theo nghìn (ví dụ "3 nghìn"), hoặc hiện số đầy đủ.

### BUG-04: Dữ liệu lưu thiếu `inc` làm trang hiện "NaN" (TC29). Mức độ: nhẹ

- **Hiện tượng:** Khi localStorage chỉ có `items` mà không có `inc`, ô thu nhập hiện `NaN` và ô còn dư hiện `NaN tr`.
- **Nguyên nhân:** Hàm kiểm tra khi tải trang chỉ xem `S.items` có phải mảng không.
- **Gợi ý:** Thêm `if(typeof S.inc!=='number')S.inc=SAMPLE.inc;` và kiểm tra từng khoản có đủ `g`, `amt`, `ty` hợp lệ.

## Ghi chú thêm (không tính là lỗi)

- **Nhập số thập phân:** Gõ `1,5` vào ô số tiền sẽ thành `15`, vì mọi ký tự không phải chữ số đều bị bỏ. Người dùng cần gõ đủ số đồng.
- **CSV và công thức:** Tên khoản bắt đầu bằng `=`, `+` hoặc `-` sẽ được Excel hiểu là công thức khi dán vào. Rủi ro thấp vì đó là dữ liệu của chính người dùng.
- **Lịch sử hoàn tác:** Lịch sử không được lưu, nên mất khi tải lại trang. Điều này phù hợp với cách dùng hiện tại.

## Giới hạn của đợt kiểm thử

- **Bề rộng điện thoại:** Chrome headless không thu nhỏ khung trang dưới khoảng 500 px, nên bố cục ở 375 px **chưa được kiểm chứng**. Cần mở trên điện thoại thật hoặc dùng chế độ giả lập thiết bị của DevTools. Theo CSS, ở dưới 760 px các liên kết điều hướng bị ẩn và không có menu thay thế.
- **Clipboard thật:** Clipboard được giả lập. Việc dán vào Excel hoặc Google Sheets chưa được thử bằng tay.
- **Trình duyệt khác:** Chưa thử trên Safari, Firefox và Edge.
