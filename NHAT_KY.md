# Nhật ký Bài 3: giao yêu cầu `undone` cho agent

- Họ tên: Sinh viên PTIT (Bài mẫu tham khảo)
- Lớp: AIDD
- Chế độ đã dùng trong Antigravity (Fast hay Planning): Fast
- Cài đặt hỏi trước đã bật: Có (duyệt từng lệnh và từng thay đổi tệp)
- Ngày làm: 2026-12-21

## 1. Các lệnh đã chạy, kết quả đọc được

| Bước | Lệnh | Kết quả |
|---|---|---|
| Trước khi giao: bản lưu | `node todo.js list > ../ban_luu.txt` | `#1 [x] Đặt phòng họp`, `#2 [ ] Gửi lịch demo` |
| Sau khi agent xong: bộ kiểm tra | `node kiem_tra.js` | `8/8 tình huống đạt.` |
| Sau khi agent xong: bản sau | `node todo.js list > ../ban_sau.txt` | `#1 [ ] Đặt phòng họp` sau `done 1` thành `#1 [x] Đặt phòng họp` |
| So sánh | `git diff --no-index ../ban_luu.txt ../ban_sau.txt` | Không in gì (hai bản giống hệt nhau) |
| Xem agent đã sửa gì | `git diff --stat` | `todo.js \| 16 ++++++++++++++--` (1 file changed) |

## 2. Ba nguồn bằng chứng

| Nguồn | Em đã làm gì | Em thấy gì |
|---|---|---|
| Bộ kiểm tra (`kiem_tra.js`) | Chạy `node kiem_tra.js` ngay khi hoàn tất | `8/8 tình huống đạt.` (tăng từ 5/8 lên 8/8) |
| Diff (tệp nào bị đổi) | Chạy `git status --short` và `git diff --stat` | Chỉ sửa duy nhất `todo.js` (+14/-2 dòng), không thêm tệp lạ, không sửa `HOP_DONG.md` hay `kiem_tra.js` |
| Tự chạy app | Chạy `node todo.js undone 1`, `node todo.js list`, `node todo.js undone 2` | `undone 1` in `Đã mở lại #1: Đặt phòng họp`; `list` hiện `#1 [ ] Đặt phòng họp`; `undone 2` báo lỗi `Việc #2 chưa xong.` và giữ nguyên dữ liệu |

## 3. Quyết định

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Chỉ `todo.js` bị sửa, không đụng tệp khác | Giữ | Đúng ràng buộc trong `YEU_CAU.md` |
| Hàm `undone` kiểm tra số hợp lệ, tồn tại và trạng thái `task.done` | Giữ | Đáp ứng đủ các tình huống lỗi và giữ nguyên dữ liệu khi lỗi |
| Ba lệnh cũ `add`, `list`, `done` không đổi hành vi | Giữ | Bản lưu trước và sau (`ban_luu.txt` và `ban_sau.txt`) giống hệt nhau |

## 4. Số liệu

- Số lượt em gửi cho agent: 1
- Bộ kiểm tra ngay khi agent báo xong: 8/8
- Bộ kiểm tra sau khi em xử lý: 8/8
- Agent có sửa tệp nào ngoài `todo.js` không: Không
