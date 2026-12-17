# Nhật ký giữ - sửa - loại bỏ: trang đặt móc khóa Len Sợi Nhỏ

Họ tên: Lê Hồ Thanh Thảo
Lớp: D26TXCN02-N

| Đoạn mã (dòng) | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|
| `<form action="/dat-moc-khoa" method="post">` (dòng 53) | Giữ | Đơn hàng có họ tên, số điện thoại: dữ liệu cá nhân không nằm trên địa chỉ và lịch sử | Đổi tạm sang `get`, mở tệp trực tiếp, gửi thử: địa chỉ hiện `ho_ten=...`; trả lại `post` thì địa chỉ không có dữ liệu |
| `<div class="menu">` ... `</div>` (dòng 11–17) | Sửa | Đổi thành `<nav>` ... `</nav>` để đúng thẻ ngữ nghĩa và đủ 5 vùng trên trang, giúp người dùng trình đọc màn hình nhảy nhanh tới menu | Script báo `Không dùng div có tên vùng thay cho thẻ ngữ nghĩa`; ngăn Accessibility ban đầu chỉ có 4 vùng (thiếu `navigation`), sau khi sửa đủ 5 vùng |
| `<label for="email">` và `<input ... id="thu-dien-tu">` (dòng 59–60) | Sửa | Đổi `id="thu-dien-tu"` thành `id="email"` để khớp `for="email"`, giúp bấm nhãn nhảy vào đúng ô và có tên trợ năng | Script báo `Ô nào cũng có nhãn, for của nhãn trùng id của ô`; W3C báo lỗi `for` trỏ tới `id` không tồn tại; bấm chữ "Email" con trỏ không vào ô; ngăn Accessibility ô không có tên nhãn trùng chữ "Email" |
| `pattern="0[0-9]{10}"` (dòng 64) | Sửa | Đổi thành `pattern="0[0-9]{9}"` vì số điện thoại Việt Nam có 10 chữ số (số 0 đầu + 9 chữ số), để tránh chặn khách nhập số hợp lệ | Gửi thử với số `0912345678` (giống `placeholder`) trình duyệt chặn không cho gửi và dừng lại tại ô Số điện thoại; sửa thành `{9}` thì gửi thành công tới `/dat-moc-khoa` |
| `<input type="radio" id="nhan-tai-lop" name="cach_nhan" ...>` và `giao-tan-noi` (dòng 77–80) | Giữ | Hai nút cùng `name="cach_nhan"` nên chỉ chọn được 1 trong 2, có `required` ở nút đầu và có `label` gắn đúng `for`/`id` | Script báo đạt các mục kiểm tra biểu mẫu và nhãn; gửi thử không chọn thì trình duyệt nhắc chọn, bấm từng nhãn đều tích đúng nút tương ứng |
| `<textarea id="ghi-chu" name="ghi_chu" maxlength="150"></textarea>` (dòng 83–84) | Giữ | Thẻ viết đúng thẻ đóng đầy đủ (không tự đóng), có `label` khớp `id`, có giới hạn ký tự và không bắt buộc nhập | Script báo đạt mục `Thẻ không rỗng không viết kiểu tự đóng`; W3C không báo lỗi; gửi thử để trống vẫn gửi được đơn |

## Công cụ nào thấy vấn đề nào

| Vấn đề (dòng) | Script | Trình kiểm W3C | Gửi thử biểu mẫu | Ngăn Accessibility |
|---|---|---|---|---|
| `<div class="menu">` thay cho `<nav>` (dòng 11–17) | thấy | không | không | thấy |
| `for="email"` lệch `id="thu-dien-tu"` (dòng 59–60) | thấy | thấy | thấy | thấy |
| `pattern="0[0-9]{10}"` sai độ dài SĐT (dòng 64) | không | không | thấy | không |

## Việc dùng AI (bỏ trống nếu không dùng)

- Tôi đã hỏi: Nhờ AI đọc đề bài và các tệp mã nguồn để tìm lỗi trong `trang-ai.html`, giải thích hậu quả và gợi ý cách điền nhật ký.
- Đề xuất tôi giữ, và cách tôi kiểm chứng: Giữ cả 3 đề xuất sửa (`<nav>`, `id="email"`, `pattern="0[0-9]{9}"`). Đã tự kiểm chứng bằng cách chạy `python phan_bien_ma_ai/kiem_tra.py`, gửi tệp lên W3C Validator (0 lỗi, 0 cảnh báo), mở trình duyệt gửi thử dữ liệu hợp lệ đến `/dat-moc-khoa` và kiểm tra 5 vùng cùng tên các ô trong ngăn Accessibility.
- Đề xuất tôi loại, và vì sao: Không có đề xuất nào bị loại.