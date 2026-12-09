# Các bước cho việc lớn của chị Linh

Mỗi bước: một thay đổi, một lệnh kiểm tra (đặt trong cặp dấu `), một kết quả mong đợi. Bước giữ nguyên kết quả làm trước. Trong bảng, dấu | của lệnh viết là \|, ví dụ `node src/app.js 2026-12-11 \| diff ban_luu.txt -`.

| Bước | Thay đổi | Lệnh kiểm tra | Kết quả mong đợi |
|---|---|---|---|
| 1 | Đổi trường `owner` thành `assignee` ở mọi tệp và cập nhật cách dùng | `npm test && node src/app.js 2026-12-11 Nam` | npm test 4/4; báo cáo riêng của Nam giữ nguyên |
| 2 | Thêm bạn Ánh vào danh sách thành viên của nhóm | `npm test && node src/app.js 2026-12-11` | npm test 4/4; báo cáo chung có dòng `- Ánh: 0` |
| 3 | Thêm phần `Việc chưa giao:` ở cuối báo cáo chung | `npm test && node src/app.js 2026-12-11` | npm test 4/4; cuối báo cáo có việc chưa giao và chưa xong |
