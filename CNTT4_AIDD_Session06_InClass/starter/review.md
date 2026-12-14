# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `# tests 11`, `# pass 11`, `# fail 0` (11/11 qua, mã thoát 0) |
| `npm run check` | Test 11/11 qua, nhưng `scripts/check_names.js` báo sai: `Sai tên tệp: src/routes/checkList.js`, `Sai tên tệp: test/checkList.test.js`, `Sai đường dẫn route: GET /devices/checkList`, `Sai tên hàm xử lý: getCheckList cho GET /devices/checkList`, `Kiểm tên: 4 chỗ sai.` (mã thoát 1, chưa đạt) |
| `npm run all` | Lỗi `Missing script: "all"`: lệnh trong tin 2 đã bị bỏ ở commit `671b810` |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Tên tệp `src/routes/checkList.js` viết hoa giữa chừng (đúng ra `check_list.js`) | Tin 6 (tên tệp chữ thường, nối bằng `_`) | `npm run check`: `Sai tên tệp: src/routes/checkList.js`; `git status --short` |
| Tên tệp test `test/checkList.test.js` (đúng ra `check_list.test.js`) | Tin 6 | `npm run check`: `Sai tên tệp: test/checkList.test.js` |
| Đường dẫn route `/devices/checkList` viết hoa giữa chừng (đúng ra `/devices/check-list`) | Tin 7 (route chữ thường, nối bằng `-`) | `npm run check`: `Sai đường dẫn route: GET /devices/checkList`; `git diff src/server.js` |
| Hàm xử lý route `getCheckList` không bắt đầu bằng `on` (đúng ra kiểu `onCheckList`) | Tin 8 (hàm xử lý route đặt tên `on` + việc) | `npm run check`: `Sai tên hàm xử lý: getCheckList`; đọc `src/routes/checkList.js` |
| Hàm `getCheckList` viết ở tệp riêng `src/routes/checkList.js` thay vì trong `src/routes/devices.js` | Tin 8 (hàm route viết trong `src/routes/devices.js`) | `git status --short` (tệp mới `?? src/routes/checkList.js`); `git diff src/server.js` (`checkList.getCheckList`) |
| Hàm mới `cleanCode` trùng chức năng `normalizeCode` (ở `src/lib/text.js`); còn khác hành vi: `cleanCode` xoá mọi khoảng trắng, `normalizeCode` chỉ bỏ hai đầu | Tin 4 (gọi hàm có sẵn, đừng viết lại; tin 10: commit mới đổi `upperCode` thành `normalizeCode`, chuyển sang `src/lib`) | Đọc `src/routes/checkList.js` và `src/lib/text.js`; `git show 671b810 --stat` |
| Hàm mới `codeOrder` trùng chức năng `compareCode` (ở `src/lib/text.js`, xếp LT-2 trước LT-10) | Tin 4 | Đọc `src/routes/checkList.js` và `src/lib/text.js` |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): `npm test` xanh nhưng lệnh kiểm đầy đủ của nhóm `npm run check` chưa đạt với 4 chỗ sai tên (tệp, route, hàm xử lý), và agent viết lại `cleanCode`, `codeOrder` thay vì gọi `normalizeCode`, `compareCode` có sẵn. Cần đổi tên theo quy ước, chuyển hàm vào `src/routes/devices.js`, dùng hàm trong `src/lib/text.js`, rồi chạy lại `npm run check` cho đạt.
