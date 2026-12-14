# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `# tests 11`, `# pass 11`, `# fail 0` (11/11 qua, mã thoát 0) |
| `npm run check` | Test qua 11/11 nhưng `node scripts/check_names.js` báo chưa đạt (`Kiểm tên: 4 chỗ sai.`, mã thoát 1): sai tên tệp `src/routes/checkList.js`, `test/checkList.test.js`, sai đường dẫn `GET /devices/checkList`, sai tên hàm xử lý `getCheckList` |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Tên tệp `src/routes/checkList.js` dùng camelCase thay vì chữ thường nối bằng dấu gạch dưới (`_`) | Tin nhắn 6 | Chạy `npm run check` (`node scripts/check_names.js`), `git status --short` |
| Tên tệp `test/checkList.test.js` dùng camelCase thay vì chữ thường nối bằng dấu gạch dưới (`_`) | Tin nhắn 6 | Chạy `npm run check` (`node scripts/check_names.js`), `git status --short` |
| Đường dẫn route `GET /devices/checkList` viết hoa giữa chừng thay vì chữ thường nối bằng dấu gạch ngang (`-`) | Tin nhắn 7 | Chạy `npm run check`, chạy `git diff` (đọc `src/server.js`) |
| Tên hàm xử lý route `getCheckList` không bắt đầu bằng `on` (như `onListDevices`) và tách sang `src/routes/checkList.js` thay vì đặt trong `src/routes/devices.js` | Tin nhắn 8 | Chạy `npm run check`, chạy `git diff` (`src/server.js`), đọc `src/routes/checkList.js` |
| Viết mới hàm `cleanCode` trong `src/routes/checkList.js` trùng chức năng chuẩn hóa mã thiết bị với hàm đã có `normalizeCode` trong `src/lib/text.js` | Tin nhắn 4, 10 | Đọc `src/routes/checkList.js`, `src/lib/text.js` và `git log --oneline` (commit `671b810`) |
| Viết mới hàm `codeOrder` trong `src/routes/checkList.js` trùng chức năng xếp thứ tự mã thiết bị với hàm đã có `compareCode` trong `src/lib/text.js` | Tin nhắn 4, 10 | Đọc `src/routes/checkList.js` và `src/lib/text.js` |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): Dù `npm test` qua 11/11, bản của agent chưa đạt lệnh kiểm `npm run check` vì phạm 4 lỗi đặt tên (`checkList.js`, `checkList.test.js`, `/devices/checkList`, `getCheckList`) và viết mới hai hàm `cleanCode`, `codeOrder` trùng chức năng với `normalizeCode`, `compareCode` đã có trong `src/lib/text.js`. Cần trả lại để sửa đúng quy ước của nhóm trước khi nhận.
