# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | tests 11, pass 11, fail 0 (đạt) |
| `npm run check` | test 11/11 qua nhưng kiểm tên chưa đạt, mã thoát 1: "Kiểm tên: 4 chỗ sai." |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Tên tệp `src/routes/checkList.js` viết hoa giữa chừng, không nối bằng `_` | 6 | `npm run check`: "Sai tên tệp: src/routes/checkList.js" |
| Tên tệp `test/checkList.test.js` cũng vậy | 6 | `npm run check`: "Sai tên tệp: test/checkList.test.js" |
| Đường dẫn route `/devices/checkList` viết hoa giữa chừng, không nối bằng `-` | 7 | `npm run check`: "Sai đường dẫn route: GET /devices/checkList" |
| Hàm xử lý `getCheckList` không bắt đầu bằng `on` | 8 | `npm run check`: "Sai tên hàm xử lý: getCheckList" |
| Hàm xử lý `getCheckList` viết trong tệp riêng, không ở `src/routes/devices.js` | 8 | `git diff` (`src/server.js`), đọc `src/routes/checkList.js` |
| Viết mới `cleanCode`, trùng chức năng `normalizeCode` đã có ở `src/lib/text.js` | 4 (tên mới theo commit `671b810`) | Đọc `src/routes/checkList.js` và `src/lib/text.js` |
| Viết mới `codeOrder`, trùng chức năng `compareCode` đã có ở `src/lib/text.js` | 4 | Đọc `src/routes/checkList.js` và `src/lib/text.js` |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): `npm test` qua 11/11 nhưng `npm run check` chưa đạt (4 chỗ sai tên) và agent viết lại `cleanCode`, `codeOrder` thay vì dùng `normalizeCode`, `compareCode`; cần sửa các chỗ này trước khi Nam commit.
