# AGENTS.md: quy ước repo device-api

## Lệnh
- Chạy API (cổng 3000, xem tại http://localhost:3000/devices): `npm start`
- Chạy test: `npm test`
- Kiểm đầy đủ trước khi báo xong (test rồi kiểm tên tệp, route, hàm xử lý): `npm run check`

## Cấu trúc thư mục
- `src/server.js`: bảng `routes` khai báo mọi route (đường dẫn cố định đặt trước đường dẫn có `:code`).
- `src/routes/devices.js`: mọi hàm xử lý route, ví dụ `onListDevices`, `onGetDevice`, `onBorrowDevice`, `onReturnDevice`.
- `src/lib/text.js`: hàm dùng chung cho mã thiết bị và tên: `normalizeCode`, `compareCode`, `sameName`.
- `src/lib/reply.js`: `reply`, `replyError`, `readBody`.
- `src/store/device_store.js`: đọc, ghi dữ liệu qua `readDevices`, `writeDevices`.
- `data/devices.json`: sổ mượn thật của nhóm.
- `test/`: tệp `*.test.js`; `test/start_server.js` (`startServer`) chép dữ liệu ra thư mục tạm rồi mở API.
- `scripts/check_names.js`: luật đặt tên của nhóm, `npm run check` gọi sau test.

## Quy ước code
- Tên tệp chữ thường, nối bằng dấu gạch dưới `_`: `device_store.js`, tệp test `devices.test.js` (không `deviceStore.js`, không `device-store.js`).
- Đường dẫn route chữ thường, nối bằng dấu gạch ngang `-`, không viết hoa giữa chừng: `/devices/:code/borrow`.
- Hàm xử lý route đặt tên `on` + việc (`onListDevices`), viết trong `src/routes/devices.js`, khai báo trong bảng `routes` của `src/server.js`.
- Chuẩn hóa mã thiết bị gọi `normalizeCode`, xếp mã gọi `compareCode` (LT-2 trước LT-10), so tên người gọi `sameName`; không viết hàm mới làm cùng việc.
- Trả kết quả gọi `reply` → `{ "ok": true, "data": ... }`; trả lỗi gọi `replyError` → `{ "ok": false, "code", "message" }`.
- Test mở API bằng `startServer` để chạy trên bản sao dữ liệu.

## Không được làm
- Không sửa tay `data/devices.json`, không để code hay lệnh thử ghi vào đó, không gửi POST mượn, trả tới API đang chạy: đó là sổ mượn thật của nhóm.
- Không sửa `scripts/check_names.js` cho qua: đó là luật chung, sai tên thì sửa tên.
- Không cài thêm gói npm (dự án chỉ dùng Node thuần, không có gói ngoài).
- Không `git add`, không commit (Nam đọc diff rồi mới commit).
