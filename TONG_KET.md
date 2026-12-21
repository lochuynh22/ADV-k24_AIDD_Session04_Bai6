# Tổng kết · Hạn của việc

Huỳnh La Tiến Lộc · ADV-k24 · 21/12/2026

## 1. Số liệu

Bản gốc đạt 7/20. Codex hỗ trợ cả phần thiết kế và triển khai trực tiếp theo ba khung. Không có phiên giao việc hoặc duyệt thay đổi trong Antigravity. Điểm lần đầu tính từ lần chạy ngay sau khi sửa mã của từng bước.

| Bước | Lượt Codex | Lượt Antigravity | Quay lui | Lần đầu | Kiểm lại | Tệp ngoài todo.js khi triển khai |
|---|---|---|---|---|---|---|
| 1. add | 1 | 0 | 0 | 10/10 | 10/10 | Không |
| 2. list | 1 | 0 | 0 | 14/14 | 14/14 | Không |
| 3. due | 1 | 0 | 0 | 20/20 | 20/20 | Không |

Các nhóm kiểm tra chạy cộng dồn. Cả ba lần so đầu ra list trên dữ liệu cũ đều cho mã 0. Tài liệu được cập nhật riêng theo từng chặng.

## 2. Thử phá bản cuối

Bắt đầu từ bản sao dữ liệu cũ và chạy theo thứ tự dưới đây. Sau cùng chép lại mẫu để khôi phục dữ liệu.

| Tình huống | Lệnh | Kết quả | Quyết định và lý do |
|---|---|---|---|
| Có ngày nhưng thiếu tên | `node todo.js add --han 2028-02-29` | “Tên việc không được rỗng.”, mã 1, hash tệp không đổi | Giữ vì tùy chọn không được tính vào tên. |
| Hai năm tròn thế kỷ | `node todo.js add A --han 1900-02-29` rồi `node todo.js add A --han 2000-02-29` | Năm 1900 bị từ chối với mã 1, năm 2000 được nhận với số #4. | Giữ vì chỉ năm 2000 chia hết cho 400. |
| Trùng hạn, số lớn lưu trước | `node todo.js add B --han 2000-02-29`, đảo mảng như bên dưới rồi chạy `node todo.js due 2000-02-29` | #4 [ ] A (hạn 2000-02-29) rồi #5 [ ] B (hạn 2000-02-29) | Giữ vì thứ tự phụ thuộc số việc ngay cả khi tệp lưu #5 trước. |

Lệnh đảo mảng chỉ dùng trên bản sao `todos.json` tại thư mục dự án.

```sh
node -e "const d=require('./todos.json');d.tasks.reverse();require('fs').writeFileSync('todos.json',JSON.stringify(d))"
```

## 3. Đối chiếu dự đoán

| Rủi ro | Xảy ra? | Bằng chứng |
|---|---|---|
| Nhận ngày 30/02 | Không | `node todo.js add A --han 2026-02-30` trả 1, hash không đổi. |
| In undefined | Không | `node todo.js list` cho đầu ra khớp bản lưu cả ba bước. |
| Mất hạn khi done | Không | `node todo.js done 4` rồi `node todo.js list` vẫn hiện hạn 2026-12-20 cho #4. |
| Đánh dấu sai ngày biên | Không | `node todo.js due 2026-12-21` không đánh dấu A quá hạn. |
| Sai thứ tự khi trùng hạn | Không | `node todo.js due 2000-02-29` vẫn in #4 trước #5 khi đảo mảng. |

Rủi ro ngoài dự đoán nằm ở cách đọc kết quả kiểm thử. Hai tình huống của due đã đạt khi lệnh này còn chưa tồn tại.

## 4. Khi kết quả đạt chưa đủ chứng minh tính năng đúng

Không có lần triển khai nào bị phát hiện sai sau khi qua nhóm kiểm tương ứng. Tuy nhiên, ở mốc 7/20, hai dòng “due ngày sai” và “due chỉ đọc” dễ khiến người đọc tưởng hai yêu cầu này đã xong. Ca đầu chỉ đếm dòng lỗi và kiểm mã thoát. Ca sau chỉ so nội dung tệp. Lệnh chưa được đăng ký cũng thỏa cả hai.

Để kiểm lại, chạy `git show a3b9f36:todo.js | node - due abc` trên mã gốc. App chỉ in hướng dẫn dùng add, list, done. Với bản cuối, `node todo.js due abc` in “Ngày phải có dạng YYYY-MM-DD.”. Chỉ đọc điểm số hoặc lời báo hoàn tất sẽ bỏ qua khác biệt này.

## 5. Ba thay đổi nếu làm lại

1. Ghi rõ thông báo mong đợi cho từng lỗi trong khung vì một dòng hướng dẫn chung cũng có thể qua kiểm tra.
2. Chuẩn bị sẵn mẫu trùng hạn lưu ngược số vì danh sách theo thứ tự thêm có thể che lỗi thiếu điều kiện xếp phụ.
3. Kiểm hash sau từng truy vấn riêng để xác định chính xác lệnh nào ghi tệp nếu một nhóm truy vấn làm đổi dữ liệu.

## 6. Kết quả cuối

Kết quả `node kiem_tra.js` và `git log --oneline` ngay trước khi tạo commit thứ chín “Tổng kết”. Chạy lại `git log --oneline` trên repo để thấy cả commit chứa tệp này.

```
20/20 tình huống đạt.

aacebbe Bước 3: lệnh due
56960d6 Yêu cầu bước 3
1b45627 Bước 2: list hiện hạn
64ca740 Yêu cầu bước 2
7f10a50 Bước 1: add có hạn
299802d Yêu cầu bước 1
3efa772 Thiết kế: hạn của việc
a3b9f36 Điểm xuất phát
```
