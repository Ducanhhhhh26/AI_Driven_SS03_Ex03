## P1. Bốn lần giao, ba nguồn sai

- Mức AI: AI-0 (tự đọc, tự chạy, tự phân loại; không nhờ AI)
- Mức: Phân tích (nâng cao, tùy chọn)
- Kiến thức: ba nguồn của kết quả sai, phần lớn lỗi từ yêu cầu thiếu thông tin, hỏi người cần kết quả trước khi giao (Lesson 01, 02)

**Bối cảnh.** Chị Linh cần phần "Việc chưa giao" ở cuối báo cáo chung: mỗi việc chưa xong, chưa có người phụ trách một dòng `- tên việc · ngày hạn`; mọi dòng cũ giữ nguyên. Nam giao bốn lần với bốn yêu cầu khác nhau, nhận bốn bản. Bản nào agent cũng báo "Đã xong".

**Yêu cầu.**

1. Chỉ đọc `yeu_cau_4_lan.md` (chưa chạy gì): với mỗi lần, dự đoán bản đó có thể sai ở đâu và vì sao.
2. Trong từng thư mục `ban_1` đến `ban_4`, chạy `npm test` và `node src/app.js 2026-12-11`, chép kết quả thật, so với điều chị Linh cần.
3. Với mỗi chỗ sai: nguồn chính (1, 2 hay 3), thông tin còn thiếu trong yêu cầu, câu lẽ ra phải hỏi chị Linh hoặc dòng lẽ ra phải viết vào yêu cầu.
4. Viết 3-4 câu: vì sao có bản sai mà vẫn qua 4/4 test.

**Đầu vào.** `yeu_cau_4_lan.md`, các thư mục `ban_1` đến `ban_4`.

**Đầu ra.** `tra_loi.md` theo mẫu:

| Lần | Dự đoán | `npm test` thật | Phần mới, dòng cũ khi chạy thật | Chỗ sai, nguồn chính | Câu lẽ ra phải hỏi |
|---|---|---|---|---|---|
| 1 | ... | ... | ... | ... | ... |
