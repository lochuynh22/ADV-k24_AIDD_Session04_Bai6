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

## Bước 3

```text
Mục tiêu: Thêm due [YYYY-MM-DD] để tìm các việc chưa xong đến hạn.
Bối cảnh: Bước 1 có checkDate và trường due, bước 2 có formatTask. Trên mẫu cũ, thêm lần lượt A hạn 2026-12-21, B và C cùng hạn 2026-12-20 bằng add --han.
Ràng buộc: Chỉ sửa todo.js, giữ lệnh cũ và dữ liệu cũ. Không cài gói. due chỉ đọc. So ngày dạng chuẩn, xếp hạn tăng rồi số tăng. Mặc định dùng lịch địa phương của máy.
Tiêu chí hoàn thành:
- `node todo.js due 2026-12-21` in #5, #6, #4, chỉ hai dòng đầu kết thúc bằng (hạn 2026-12-20, quá hạn).
- `node todo.js due 2026-12-19` in “Không có việc đến hạn.”, mã 0.
- `node todo.js due 2026-02-29` in một dòng báo ngày không có thật, mã 1.
- `node todo.js due` cho kết quả giống khi truyền ngày địa phương hôm nay.
- Sau `node todo.js done 5`, `node todo.js due 2026-12-20` chỉ in “#6 [ ] C (hạn 2026-12-20)”.
```
