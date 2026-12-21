Mục tiêu: Thêm lệnh `undone <số>` vào app Todo để mở lại một việc đã đánh dấu xong.

Bối cảnh: App Todo chạy bằng Node 22 trong terminal. Tệp chính là `todo.js` ở thư mục gốc, đang có ba lệnh `add`, `list`, `done`. Dữ liệu lưu trong `todos.json` cùng thư mục. Mỗi việc khi in có dạng `#<số> [ ] <tên>` hoặc `#<số> [x] <tên>`.

Ràng buộc: Chỉ sửa `todo.js`. Không cài gói npm. Không đổi cách lưu của `todos.json`, `HOP_DONG.md`, `kiem_tra.js`. Ba lệnh cũ (`add`, `list`, `done`) giữ nguyên hành vi và định dạng in.

Tiêu chí hoàn thành:
- Có việc #1 đã xong (`[x]`) và #2 chưa xong (`[ ]`): `node todo.js undone 1` in đúng `Đã mở lại #1: <tên việc>` và thoát mã 0.
- Sau khi chạy `undone 1`, `node todo.js list` hiện `#1 [ ] <tên việc>`, việc #2 giữ nguyên.
- Số không có trong danh sách (`node todo.js undone 99`), không phải số (`abc`), thiếu số, hoặc việc chưa xong (`node todo.js undone 2`): in một dòng lý do ra stderr, thoát mã 1 và giữ nguyên dữ liệu.
- `node kiem_tra.js` đạt 8/8 tình huống.
- Ba lệnh cũ `add`, `list`, `done` vẫn chạy đúng như trước.
