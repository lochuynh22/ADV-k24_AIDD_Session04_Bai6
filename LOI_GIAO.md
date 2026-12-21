# Lời giao từng bước

Huỳnh La Tiến Lộc · ADV-k24 · 21/12/2026

## Bước 1

```text
Mục tiêu: Thêm tùy chọn --han YYYY-MM-DD ở cuối add và lưu hạn hợp lệ.
Bối cảnh: todo.js có add, list và done. Dùng mẫu cũ có ba việc, nextId bằng 4.
Ràng buộc: Chỉ sửa todo.js, giữ lệnh cũ và dữ liệu cũ, không cài gói. Kiểm tên và ngày trước khi ghi. Mỗi lỗi in một dòng lý do, mã 1, không đổi todos.json.
Tiêu chí hoàn thành:
- `node todo.js add Gửi báo giá --han 2026-12-20` in “Đã thêm #4: Gửi báo giá (hạn 2026-12-20)” và lưu due là 2026-12-20.
- `node todo.js add A --han 2026-02-30` báo ngày không có thật.
- `node todo.js add A --han 20-12-2026` báo sai định dạng.
- `node todo.js add A --han` báo thiếu giá trị.
- `node todo.js add --han 2026-12-20` báo tên rỗng.
- `node todo.js add Gọi lại` in “Đã thêm #5: Gọi lại”, không lưu trường due.
```

## Bước 2

```text
Mục tiêu: Hiển thị hạn của việc trong list theo HOP_DONG_V2.md.
Bối cảnh: Bước 1 đã lưu due tùy chọn. Từ mẫu cũ, chạy `node todo.js add Gửi báo giá --han 2026-12-20` sau lần kiểm list đầu tiên.
Ràng buộc: Chỉ sửa todo.js. Giữ nguyên lệnh cũ và dữ liệu cũ, không ghi tệp khi list, không cài gói. Giữ thứ tự tăng theo số việc.
Tiêu chí hoàn thành:
- `node todo.js list` trên dữ liệu cũ in đúng ba dòng mẫu, không thêm khoảng trắng.
- `node todo.js list` sau add có dòng cuối “#4 [ ] Gửi báo giá (hạn 2026-12-20)”.
- `node todo.js done 4` in “Đã xong #4: Gửi báo giá”.
- `node todo.js list` sau done có dòng cuối “#4 [x] Gửi báo giá (hạn 2026-12-20)”.
```
