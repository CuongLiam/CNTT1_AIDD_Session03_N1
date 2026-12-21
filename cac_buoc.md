# Các bước cho việc lớn của chị Linh

Mỗi bước: một thay đổi, một lệnh kiểm tra (đặt trong cặp dấu `), một kết quả mong đợi. Bước giữ nguyên kết quả làm trước. Trong bảng, dấu | của lệnh viết là \|, ví dụ `node src/app.js 2026-12-11 \| diff ban_luu.txt -`.

| Bước | Thay đổi | Lệnh kiểm tra | Kết quả mong đợi |
|---|---|---|---|
| 1 | Đổi tên trường `owner` thành `assignee` trong `src/tasks.js` và `src/report.js` (bước giữ nguyên kết quả). | `npm test && node src/app.js 2026-12-11 \| diff ban_luu.txt - && node src/app.js 2026-12-11 Nam` | `npm test` 4/4 qua; `diff` không in gì (báo cáo chung giống `ban_luu.txt`); báo cáo riêng của Nam giữ nguyên. |
| 2 | Thêm `'Ánh'` vào mảng `team` trong `src/team.js`. | `npm test && node src/app.js 2026-12-11 && node src/app.js 2026-12-11 Nam` | `npm test` 4/4 qua; báo cáo chung có thêm dòng `- Ánh: 0` ngay sau `- An: 1`; báo cáo riêng của Nam giữ nguyên. |
| 3 | Thêm phần `Việc chưa giao:` ở cuối `weeklyReport` trong `src/report.js` cho các việc chưa xong và chưa có `assignee`. | `npm test && node src/app.js 2026-12-11 && node src/app.js 2026-12-11 Nam` | `npm test` 4/4 qua; cuối báo cáo chung có `Việc chưa giao:` và `- Cập nhật thư viện · 10/12`; báo cáo riêng của Nam giữ nguyên. |
