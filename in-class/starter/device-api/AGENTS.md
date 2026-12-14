# device-api: API mượn thiết bị (Node thuần `node:http`, dữ liệu trong tệp JSON)

## Lệnh

- `npm start`: chạy API, xem thiết bị ở http://localhost:3000/devices
- `npm test`: chạy test
- `npm run check`: chạy test và kiểm tên; phải đạt trước khi báo xong

## Cấu trúc thư mục

- `src/server.js`: bảng `routes` khai báo mọi route
- `src/routes/devices.js`: hàm xử lý route
- `src/lib/text.js`: `normalizeCode`, `compareCode`, `sameName`
- `src/lib/reply.js`: `reply`, `replyError`, `readBody`
- `src/store/device_store.js`: `readDevices`, `writeDevices`
- `test/start_server.js`: mở API cho test trên bản sao dữ liệu trong thư mục tạm
- `scripts/check_names.js`: luật đặt tên của nhóm

## Quy ước code

- Tên tệp chữ thường, nối bằng dấu gạch dưới: `device_store.js`, không viết `deviceStore.js` hay `device-store.js`; tệp test cũng vậy: `devices.test.js`
- Đường dẫn route chữ thường, nối bằng dấu gạch ngang, không viết hoa giữa chừng: `/devices/:code/borrow`
- Hàm xử lý route tên `on` + việc, như `onListDevices`; viết trong `src/routes/devices.js`, khai báo trong bảng `routes` của `src/server.js`
- Chuẩn hóa mã thiết bị bằng `normalizeCode`, xếp mã bằng `compareCode` (LT-2 trước LT-10), so tên người bằng `sameName`; gọi từ `src/lib/text.js`, không viết hàm mới làm cùng việc
- Trả kết quả bằng `reply` (`{ "ok": true, "data": ... }`), trả lỗi bằng `replyError` (`{ "ok": false, "code", "message" }`), cả hai ở `src/lib/reply.js`

## Không được làm

- Không sửa tay `data/devices.json`, không để code chạy thử ghi vào tệp này: đây là sổ mượn thật của nhóm
- Không sửa `scripts/check_names.js` để cho qua: đây là luật chung, sai tên thì sửa tên
- Không cài thêm gói npm (nhóm chỉ dùng Node thuần)
- Không tự commit thay Nam: Nam đọc diff rồi mới commit
