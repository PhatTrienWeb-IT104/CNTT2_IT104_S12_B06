# Nhật ký giữ - sửa - loại bỏ: trang Mũ Xinh Đi Học

Họ tên: Nguyễn Quang Thành
Lớp: CNTT2

Mỗi dòng là một đoạn mã bạn đã soát (ghi tệp và dòng). Ít nhất 6 dòng, trong đó ít nhất 2 dòng "Giữ".
Cột bằng chứng ghi điều công cụ báo hoặc điều bạn đo được: tên mục của script, thông báo của trình kiểm W3C, quy tắc đang thắng trong ngăn Styles (kể cả khối `@media` nào), chiều cao hay bề rộng đo bằng DevTools ở một bề rộng cụ thể (320, 390, 768, 1024, 1280 px), số thẻ mỗi dòng.

| Đoạn mã (tệp, dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `.product-grid { display: flex; flex-wrap: wrap; gap: 16px; }` (`css/style.css`) | Giữ | Lưới là hộp linh hoạt có xuống dòng, khoảng cách đặt ở hộp cha như yêu cầu | Chế độ thiết bị: 390 px một thẻ mỗi dòng; 1280 px ba thẻ mỗi dòng; khoảng cách giữa hai thẻ đo được 16 px |
| `<button class="menu-button">` (`index.html` dòng 15) và `.menu-button` (`css/style.css` dòng 50-58, 189-191) | Loại | Nút cần JavaScript mới mở được menu, bấm vào không có gì xảy ra | 390 px: nút cao 33 px, không có lệnh nào gắn với nút |
| `.main-nav { display: none; }` và `display: block` từ 768 px (`css/style.css` dòng 60-62, 185-187) | Sửa: xóa cả hai | Khách dưới 768 px không thấy menu, trong khi yêu cầu là menu luôn hiện | 320 và 390 px: cả 4 liên kết đo được 0×0; sau sửa cao 45,6 px |
| `.filter-panel { display: block; }` trong khối 768 px (`css/style.css` dòng 193-195) | Sửa: chuyển vào khối 1024 px | Máy tính bảng phải ẩn khung lọc; khung đang đẩy sản phẩm xuống dưới | 768 px: khung cao 398,5 px; sau sửa 0 px; 1024 px vẫn rộng 220 px |
| `.add-link { padding: 4px 10px; }` (`css/style.css` dòng 140) | Sửa: `padding: 12px 10px` | Vùng chạm thấp hơn 44 px, khách dễ bấm trượt ở mọi bề rộng | Chiều cao 30,4 px ở cả 320, 390, 768, 1024, 1280 px; sau sửa 46,4 px |
| `.footer-col h2 { color: #ffffff; }` (`css/style.css` dòng 170) | Sửa: `#f1e9df` | Bản thiết kế ghi chữ chân trang là `#f1e9df`; đây là cách hiểu chặt, không phải lỗi tương phản | Quy tắc đang thắng là `.footer-col h2` với màu `#ffffff` |
| `.product-card` cơ sở 100%, 40%, 30% (`css/style.css`) | Giữ | Đúng số thẻ mỗi dòng theo yêu cầu | 390 px: 1 thẻ; 768 px: 2 thẻ; 1024 và 1280 px: 3 thẻ |

## Công cụ nào thấy vấn đề nào

| Vấn đề (tệp, dòng) | Script | Trình kiểm W3C | DevTools (Styles, Computed, đo kích thước, chế độ thiết bị) | So với yêu cầu ở từng bề rộng |
|---|---|---|---|---|
| Nút Menu cần JavaScript (`index.html` 15) | chưa chạy | không | thấy | thấy |
| Menu ẩn dưới 768 px (`style.css` 60-62) | chưa chạy | không | thấy | thấy |
| Khung lọc hiện từ 768 px (`style.css` 193-195) | chưa chạy | không | thấy | thấy |
| Nút Thêm vào giỏ cao 30,4 px (`style.css` 140) | chưa chạy | không | thấy | thấy |
| Màu tiêu đề chân trang (`style.css` 170) | chưa chạy | không | thấy | thấy |

## Việc dùng AI (bỏ trống nếu không dùng)

- Tôi đã hỏi: gửi đề bài và các tệp cho Claude, yêu cầu "giải".
- Đề xuất tôi giữ, và cách tôi kiểm chứng: ... (Claude đã đo bằng Chromium tự động và kiểm bằng vnu; tự kiểm lại bằng DevTools rồi ghi vào đây)
- Đề xuất tôi loại, và vì sao: ...