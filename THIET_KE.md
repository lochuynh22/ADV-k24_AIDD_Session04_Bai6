# Thiết kế tính năng hạn của việc

Huỳnh La Tiến Lộc · ADV-k24 · 21/12/2026

Bản thiết kế do Codex hỗ trợ trước khi sửa mã. Các lựa chọn Antigravity dưới đây là phương án đề xuất.

## 1. Khung tổng

```text
Mục tiêu: Cho nhóm đặt hạn, xem hạn và tìm các việc cần xử lý đến một ngày cụ thể.
Bối cảnh: todo.js chạy bằng Node, lưu todos.json cạnh mã nguồn. Chép mau_du_lieu/todos_cu.json thành todos.json rồi chạy các tiêu chí theo thứ tự.
Ràng buộc: Chỉ sửa todo.js. Giữ hợp đồng cũ cho add, list, done và dữ liệu không hạn. Không cài npm. Theo HOP_DONG_V2.md, mỗi lỗi in một dòng lý do, trả mã 1 và không ghi dữ liệu. due chỉ đọc.
Tiêu chí hoàn thành:
- `node todo.js list` in ba dòng mẫu theo số 1, 2, 3, chỉ #2 có [x], không hiện hạn.
- `node todo.js add Gửi báo giá --han 2026-12-20` in “Đã thêm #4: Gửi báo giá (hạn 2026-12-20)” và lưu due tương ứng.
- `node todo.js add Gọi lại --han 2026-12-21` tạo #5, hạn 2026-12-21.
- `node todo.js add Sai --han 20-12-2026` báo sai định dạng.
- `node todo.js add Sai --han 2026-02-30` báo ngày không tồn tại.
- `node todo.js add Sai --han` báo thiếu ngày.
- `node todo.js due 2026-12-21` in #4 rồi #5, chỉ #4 có “, quá hạn”.
- `node todo.js done 4` in “Đã xong #4: Gửi báo giá”.
- `node todo.js list` giữ ba dòng cũ, thêm “#4 [x] Gửi báo giá (hạn 2026-12-20)” và “#5 [ ] Gọi lại (hạn 2026-12-21)”.
- `node todo.js due 2026-12-20` in “Không có việc đến hạn.” và trả mã 0.
```

## 2. Ba bước có thể kiểm độc lập

| Bước | Phạm vi | Kiểm ngay | Lý do |
|---|---|---|---|
| 1 | Tách tên và kiểm ngày trước khi ghi | `node kiem_tra.js 1` đạt cả nhóm cũ và add | Kiểm trực tiếp JSON trước khi dựa vào list. |
| 2 | Hiện hạn trên list | `node kiem_tra.js 2` đạt thêm bốn ca list | Có dữ liệu thật để kiểm cả [ ] lẫn [x]. |
| 3 | Truy vấn due | `node kiem_tra.js 3` đạt 20/20 | Dùng lại bộ kiểm ngày và cách in dòng việc. |

## 3. Phương án giao cho Antigravity

| Bước | Chế độ | Mức hỏi trước | Lý do |
|---|---|---|---|
| 1 | Planning | Duyệt từng lệnh và từng thay đổi tệp | Kiểm thứ tự xác thực và ghi để lỗi không tiêu mất số việc. |
| 2 | Fast | Duyệt từng lệnh và từng thay đổi tệp | Chỉ thay cách in, dễ so từng ký tự. |
| 3 | Planning | Duyệt từng lệnh và từng thay đổi tệp | Cần tách điều kiện chọn, đánh dấu và sắp xếp. |

## 4. Rủi ro dự đoán

| Rủi ro | Nguyên nhân | Cách phát hiện |
|---|---|---|
| Nhận 30/02 | JavaScript có thể tự chuyển sang tháng 3 | `node todo.js add A --han 2026-02-30` phải trả 1, tệp giữ nguyên. |
| Hiện undefined | Ghép hạn vô điều kiện | `node todo.js list` trên mẫu phải khớp bản lưu. |
| Mất hạn sau done | Ghi đè đối tượng khi đổi trạng thái | Sau `node todo.js done 4`, list phải còn hạn #4. |
| Đánh dấu sai ngày biên | Dùng cùng phép so sánh cho chọn và đánh dấu | `node todo.js due 2026-12-21` phải có việc đúng ngày nhưng không đánh dấu nó quá hạn. |
| Sai thứ tự khi trùng hạn | Chỉ so sánh ngày | Đảo vị trí hai việc cùng hạn trong bản thử rồi chạy `node todo.js due 2026-12-21`, số nhỏ phải đứng trước. |
