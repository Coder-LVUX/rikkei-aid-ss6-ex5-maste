# Quy ước dự án `device-api`

## Lệnh

- `npm start`: chạy API (kiểm tra có script trong `package.json`), xem thiết bị tại `/devices`.
- `npm test`: chạy toàn bộ test hiện có (tự sao chép dữ liệu ra thư mục tạm).
- `npm run check`: lệnh kiểm đầy đủ gồm test và kiểm tên; bắt buộc chạy và đạt trước khi báo xong.
- `git status --short`: kiểm tra tệp thay đổi và tệp mới trước khi báo xong.

## Cấu trúc thư mục

- `src/server.js`: khởi tạo server và khai báo bảng `routes`.
- `src/routes/devices.js`: chứa các hàm xử lý route cho thiết bị.
- `src/store/device_store.js`: đọc và ghi dữ liệu thiết bị (`readDevices`, `writeDevices`).
- `src/lib/text.js`: hàm xử lý mã và tên dùng chung (`normalizeCode`, `compareCode`, `sameName`).
- `src/lib/reply.js`: hàm trả JSON chuẩn (`reply`, `replyError`, `readBody`).
- `scripts/check_names.js`: script kiểm tra quy ước đặt tên của nhóm.
- `test/`: chứa tệp kiểm thử (`test/devices.test.js`, `test/text.test.js`).

## Quy ước code

- Tên tệp mã nguồn và tệp test dùng chữ thường nối bằng dấu gạch dưới, ví dụ `device_store.js` hoặc `devices.test.js`.
- Đường dẫn route dùng chữ thường nối bằng dấu gạch ngang, không viết hoa giữa chừng, ví dụ `/devices/:code/borrow`.
- Hàm xử lý route đặt tên bắt đầu bằng `on`, ví dụ `onListDevices`, viết trong `src/routes/` và đăng ký vào bảng `routes`.
- Chuẩn hóa mã, xếp thứ tự mã và so tên dùng hàm có sẵn `normalizeCode`, `compareCode`, `sameName` trong `src/lib/text.js`, không viết lại hàm mới.
- Trả kết quả và lỗi qua `reply` (`{ "ok": true, "data": ... }`) và `replyError` (`{ "ok": false, "code", "message" }`).

## Không được làm

- Không sửa tay hoặc để code/test ghi vào `data/devices.json` vì đây là sổ mượn thiết bị thật của nhóm.
- Không sửa `scripts/check_names.js` cho qua lỗi vì đây là luật đặt tên chung; sai tên phải sửa tên trong mã.
- Không cài thêm gói npm (`npm install`) vì dự án chỉ dùng các mô-đun có sẵn của Node.
- Không tự chạy `git commit` thay Nam vì Nam cần đọc `git diff` trước khi commit.
