# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `# tests 11`, `# pass 11`, `# fail 0` (11/11 qua, mã thoát 0). |
| `npm run check` | Test qua 11/11, sau đó `scripts/check_names.js` chưa đạt (mã thoát 1): `Kiểm tên: 4 chỗ sai.` (sai tên tệp `src/routes/checkList.js`, `test/checkList.test.js`; sai đường dẫn `GET /devices/checkList`; sai tên hàm `getCheckList`). |
| `git status --short` | `M src/server.js`, `?? src/routes/checkList.js`, `?? test/checkList.test.js` (không đổi `data/devices.json` hay `package.json`). |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Sai tên tệp `src/routes/checkList.js` (viết hoa giữa chừng thay vì chữ thường nối dấu `_`) | Tin nhắn 6 | Chạy `npm run check` (`node scripts/check_names.js`) và `git status --short` |
| Sai tên tệp test `test/checkList.test.js` (viết hoa giữa chừng thay vì chữ thường nối dấu `_`) | Tin nhắn 6 | Chạy `npm run check` (`node scripts/check_names.js`) và `git status --short` |
| Sai đường dẫn route `GET /devices/checkList` (có chữ hoa giữa chừng thay vì chữ thường nối dấu `-`) | Tin nhắn 7 | Chạy `npm run check` và đọc `git diff` (`src/server.js`) |
| Sai tên hàm xử lý route `getCheckList` (không bắt đầu bằng `on`) | Tin nhắn 8 | Chạy `npm run check`, đọc `git diff` (`src/server.js`) và `src/routes/checkList.js` |
| Viết hàm xử lý route thiết bị ở tệp mới `src/routes/checkList.js` thay vì đặt trong `src/routes/devices.js` | Tin nhắn 8 | Chạy `git status --short`, đọc `src/server.js` và `src/routes/devices.js` |
| Viết mới hàm `cleanCode` trong `src/routes/checkList.js` trùng chức năng chuẩn hóa mã với hàm `normalizeCode` đã có trong `src/lib/text.js` | Tin nhắn 4, 10 | Đọc `src/routes/checkList.js`, `src/lib/text.js` và `git show --stat 671b810` |
| Viết mới hàm `codeOrder` trong `src/routes/checkList.js` trùng chức năng xếp thứ tự mã với hàm `compareCode` đã có trong `src/lib/text.js` | Tin nhắn 4, 10 | Đọc `src/routes/checkList.js` và `src/lib/text.js` |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): Dù `npm test` qua 11/11, lệnh kiểm đầy đủ của nhóm `npm run check` báo chưa đạt với 4 lỗi đặt tên (`src/routes/checkList.js`, `test/checkList.test.js`, `GET /devices/checkList`, `getCheckList`). Ngoài ra agent còn tách sai tệp route và viết mới `cleanCode`, `codeOrder` trùng với `normalizeCode`, `compareCode` đã có trong `src/lib/text.js`, nên cần trả lại để sửa theo đúng quy ước của nhóm.
