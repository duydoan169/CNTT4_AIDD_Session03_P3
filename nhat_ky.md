# Nhật ký phản biện

## `src/report.js:26,36` — Sửa
Lệnh mới: `node --test` — 7/7 đạt sau sửa; kiểm tra danh sách chưa giao không chứa việc đã xong.
Lệnh cũ: `node --test` trước sửa — 5/7 đạt, lỗi ở hai trường hợp kiểm thử giảng viên.

## `src/report.js:21` — Loại bỏ thay đổi của agent
Lệnh: `git diff HEAD~1 -- src/report.js` — phát hiện ngày bị đổi từ `dd/mm` sang `dd/mm/yyyy`, ngoài yêu cầu.
Lệnh: `node src/app.js 2026-12-11` — ngày hiển thị trở lại `14/12`; test định dạng ngày đạt.

## `src/report.js:45-50` — Giữ một phần, sửa một phần
Lệnh: `node src/app.js 2026-12-11 Nam` — mục đến hạn trống hiện ghi `- Không có việc nào`; giữ hành vi này.
Lệnh: `node src/app.js 2026-12-11 Bình` — phát hiện mục quá hạn trống ghi nhãn; giữ sửa để báo cáo riêng nhất quán.

## `package.json:3` — Loại bỏ thay đổi của agent
Lệnh: `git diff HEAD~1 -- package.json` — script cũ chỉ chạy `test/report.test.js`, bỏ qua test khác.
Lệnh mới: `npm test` — khôi phục `node --test`, chạy đủ 7/7 test đạt.

Lượt gửi cho agent: 0 (không dùng agent; tự sửa và kiểm chứng).
