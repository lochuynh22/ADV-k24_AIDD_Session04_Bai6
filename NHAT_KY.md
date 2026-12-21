# Nhật ký kiểm chứng hạn của việc

Huỳnh La Tiến Lộc · ADV-k24 · 21/12/2026

Codex thực hiện trực tiếp cả ba bước. Không dùng Fast, Planning hay quy trình hỏi trước trong Antigravity. Mỗi bước bắt đầu và kết thúc bằng việc chép `mau_du_lieu/todos_cu.json` thành `todos.json`. Chạy `node todo.js list` trong Git Bash, chuyển đầu ra vào hai tệp tương ứng trước và sau khi sửa. Diff được đọc trước khi ghi nhật ký.

## Bước 1 · add có hạn

| Nguồn | Lệnh | Kết quả |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js 1` | 10/10 ngay lần đầu và sau kiểm chứng |
| Diff | `git status --short`, `git diff --stat`, `git diff --check` | Chỉ M todo.js, thêm 19 dòng và xóa 2 dòng. Không có lỗi khoảng trắng. |
| Chạy thật | `node todo.js add Gửi báo giá --han 2026-12-20` | Đã thêm #4: Gửi báo giá (hạn 2026-12-20). JSON lưu due đúng ngày. |
| Chạy thật | `node todo.js add A --han 2026-02-30` | “Ngày không có thật.”, mã 1. Get-FileHash cho kết quả giống nhau trước và sau. |
| Chạy thật | `node todo.js add Gọi lại` | Đã thêm #5: Gọi lại. Không có trường due. |
| Bản lưu | `git diff --no-index ../ban_luu_b1.txt ../ban_sau_b1.txt` | Không có khác biệt, mã 0. |

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Kiểm ngày bằng cách so lại chuỗi sau chuyển đổi | Giữ | Loại được ngày bị JavaScript tự đẩy sang tháng sau và không làm mất số #5. |

Một lượt triển khai bằng Codex, 0 lượt gửi Antigravity, 0 lần quay lui.


## Bước 2 · list hiện hạn

| Nguồn | Lệnh | Kết quả |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js 2` | 14/14 ngay lần đầu và sau kiểm chứng |
| Diff | `git status --short`, `git diff --stat`, `git diff --check` | Chỉ M todo.js, thêm 6 dòng và xóa 1 dòng. Không có lỗi khoảng trắng. |
| Chạy thật | `node todo.js add Gửi báo giá --han 2026-12-20`, `node todo.js list` | Sau ba dòng cũ có thêm #4 [ ] Gửi báo giá (hạn 2026-12-20). |
| Chạy thật | `node todo.js done 4`, `node todo.js list` | #4 [x] Gửi báo giá (hạn 2026-12-20). Ba dòng đầu giữ nguyên. |
| Bản lưu | `git diff --no-index ../ban_luu_b2.txt ../ban_sau_b2.txt` | Không có khác biệt, mã 0. |

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Tách formatTask để in cả hai trạng thái | Giữ | Hạn vẫn hiện sau done, việc không hạn không thừa ký tự. |

Một lượt triển khai bằng Codex, 0 lượt gửi Antigravity, 0 lần quay lui.


## Bước 3 · lệnh due

| Nguồn | Lệnh | Kết quả |
|---|---|---|
| Bộ kiểm tra | `node kiem_tra.js 3` | 20/20 ngay lần đầu và sau kiểm chứng |
| Diff | `git status --short`, `git diff --stat`, `git diff --check` | Chỉ M todo.js, thêm 23 dòng và xóa 6 dòng. Không có lỗi khoảng trắng. |
| Chuẩn bị | `node todo.js add A --han 2026-12-21`, `node todo.js add B --han 2026-12-20`, `node todo.js add C --han 2026-12-20` | Tạo #4, #5, #6. |
| Chạy thật | `node todo.js due 2026-12-21`, `node todo.js due` | Cả hai in #5, #6, #4. Chỉ B và C có “, quá hạn”. |
| Chạy thật | `node todo.js due 2026-12-19`, `node todo.js due 2026-02-29` | “Không có việc đến hạn.” mã 0, sau đó “Ngày không có thật.” mã 1. Hash dữ liệu không đổi sau các truy vấn. |
| Chạy thật | `node todo.js done 5`, `node todo.js due 2026-12-20` | Chỉ còn #6 [ ] C (hạn 2026-12-20). |
| Bản lưu | `git diff --no-index ../ban_luu_b3.txt ../ban_sau_b3.txt` | Không có khác biệt, mã 0. |

| Điều thấy | Quyết định | Vì sao |
|---|---|---|
| Lọc bằng <= và đánh dấu bằng < | Giữ | Việc đúng ngày vẫn xuất hiện với hạn bình thường. |
| Hai ca due xanh ngay từ bản gốc | Loại bỏ | Loại bỏ kết luận rằng due đã kiểm ngày đúng khi chưa xem thông báo thực tế. |

Một lượt triển khai bằng Codex, 0 lượt gửi Antigravity, 0 lần quay lui.

