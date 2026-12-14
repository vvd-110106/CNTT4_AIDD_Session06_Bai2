# Quy ước dự án device-api

## Lệnh

- Chạy API (cổng mặc định 3000): `npm start`
- Chạy test: `npm test`
- Kiểm đầy đủ (chạy test và kiểm tên): `npm run check`
- Kiểm riêng quy ước đặt tên: `node scripts/check_names.js`

## Cấu trúc thư mục

- `src/server.js`: tạo server Node `node:http` (`createServer`) và bảng khai báo `routes`.
- `src/routes/devices.js`: các hàm xử lý route thiết bị (`onListDevices`, `onGetDevice`, `onBorrowDevice`, `onReturnDevice`).
- `src/store/device_store.js`: đọc/ghi dữ liệu thiết bị (`readDevices`, `writeDevices`, hỗ trợ biến môi trường `DEVICE_DATA`).
- `src/lib/text.js`: hàm dùng chung xử lý mã và tên (`normalizeCode`, `compareCode`, `sameName`).
- `src/lib/reply.js`: hàm trả JSON chuẩn và đọc thân yêu cầu (`reply`, `replyError`, `readBody`).
- `data/devices.json`: sổ mượn thiết bị thật của nhóm.
- `scripts/check_names.js`: script kiểm tên tệp, đường dẫn route và tên hàm xử lý.
- `test/start_server.js`: mở server test trên bản sao tạm của `data/devices.json` (`startServer`), dùng cho `test/devices.test.js` và `test/text.test.js`.

## Quy ước code

- Tên tệp mã nguồn và tệp test dùng chữ thường, nối bằng dấu gạch dưới `_`, ví dụ `device_store.js`, `devices.test.js` (không viết `deviceStore.js` hay `device-store.js`).
- Đường dẫn route API dùng chữ thường, nối bằng dấu gạch ngang `-`, không viết hoa giữa chừng, ví dụ `/devices/:code/borrow`; route cố định đặt trước route có `:code` trong bảng `routes`.
- Hàm xử lý route đặt tên bắt đầu bằng `on` + tên việc (ví dụ `onListDevices`), viết trong `src/routes/devices.js` và khai báo trong bảng `routes` của `src/server.js`.
- Chuẩn hóa mã, xếp thứ tự mã và so tên người phải gọi hàm có sẵn trong `src/lib/text.js` (`normalizeCode`, `compareCode`, `sameName`), không viết hàm mới trùng chức năng.
- Trả phản hồi bằng `reply` (`{ "ok": true, "data": ... }`) và trả lỗi bằng `replyError` (`{ "ok": false, "code", "message" }`) từ `src/lib/reply.js`.
- Tệp test dùng `startServer` từ `test/start_server.js` để không ghi đè dữ liệu thật.

## Không được làm

- Không sửa tay hoặc để code/test ghi trực tiếp vào `data/devices.json` (đây là sổ mượn thiết bị thật của nhóm; test đã tự chép dữ liệu ra thư mục tạm).
- Không sửa `scripts/check_names.js` để vượt qua kiểm tra (đây là luật kiểm tên chung của nhóm; sai tên phải sửa tên trong mã).
- Không cài thêm gói npm ngoài bằng `npm install` (dự án dùng Node thuần `node:http`, không dùng thư viện ngoài).
- Không tự `git commit` thay Nam (Nam đọc diff rồi mới commit).
