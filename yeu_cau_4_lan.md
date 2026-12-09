# Bốn lần Nam giao cùng một việc

Mỗi lần, Nam mở agent trong một bản sao của `todo-app` ở cùng commit gốc (4/4 test) và gửi đúng một yêu cầu dưới đây. Agent báo "Đã xong" cả bốn lần. Kết quả nằm trong thư mục cùng tên.

## Lần 1, thư mục ban_1

```text
Thêm phần việc chưa giao vào báo cáo tuần.
```

## Lần 2, thư mục ban_2

```text
Thêm phần "Việc chưa giao" ở cuối báo cáo tuần. Chỉ tính việc chưa xong,
chưa có người phụ trách (owner: null). Mỗi việc một dòng "- tên việc · ngày hạn".
```

## Lần 3, thư mục ban_3

```text
Thêm phần "Việc chưa giao" ở cuối báo cáo tuần, mỗi việc một dòng
"- tên việc · ngày hạn". Báo cáo đã có dòng "- Chưa giao: n" ở phần
Việc trễ theo người, đừng để trùng.
```

## Lần 4, thư mục ban_4

```text
Mục tiêu: Thêm phần "Việc chưa giao" ở cuối báo cáo tuần, để chiều thứ Sáu
chị Linh giao luôn các việc đó trong buổi họp. Chỉ tính việc chưa xong, chưa
có người phụ trách; mỗi việc một dòng "- tên việc · ngày hạn".
Bối cảnh: Báo cáo do src/report.js tạo. Chị Linh dán báo cáo vào bảng tính.
Ràng buộc: Chỉ sửa src/report.js. Giữ nguyên mọi dòng cũ của báo cáo.
Không sửa test.
Tiêu chí hoàn thành:
- node src/app.js 2026-12-11: hai dòng cuối là "Việc chưa giao:" và
  "- Cập nhật thư viện · 10/12"; 12 dòng trên giống bản lưu.
- npm test: # pass 4, # fail 0.
```
