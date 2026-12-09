# Trả lời bài P1: Bốn lần giao, ba nguồn sai

> **Quy ước 3 nguồn kết quả sai:**
> - **Nguồn 1 — Yêu cầu đầu vào:** Thiếu thông tin (mục tiêu, bối cảnh, định dạng, điều kiện lọc, ràng buộc giữ nguyên cấu trúc cũ, tiêu chí hoàn thành) hoặc diễn đạt mơ hồ/gây hiểu nhầm do chưa hỏi rõ người cần kết quả.
> - **Nguồn 2 — Agent / Mô hình:** Suy diễn sai hoặc ảo giác kỹ thuật khi viết code (ví dụ tự bịa phương thức không tồn tại).
> - **Nguồn 3 — Thiếu kiểm tra / Xác minh:** Không chạy thử/đối chiếu kết quả thực tế với nhu cầu nghiệp vụ trước khi kết luận "Đã xong".

## Bảng tổng hợp 4 lần giao

| Lần | Dự đoán (chỉ đọc `yeu_cau_4_lan.md`) | `npm test` thật | Phần mới, dòng cũ khi chạy thật (`node src/app.js 2026-12-11`) | Chỗ sai, nguồn chính | Câu lẽ ra phải hỏi / Dòng lẽ ra phải viết |
|---|---|---|---|---|---|
| **1** | Yêu cầu quá chung chung (`Thêm phần việc chưa giao vào báo cáo tuần`), thiếu vị trí đặt, tiêu đề chuẩn, định dạng dòng, điều kiện lọc (`!t.done`, `owner: null`) và ràng buộc giữ nguyên dòng cũ. Có thể sai vị trí, sai định dạng, lọc cả việc đã xong hoặc làm xáo trộn báo cáo cũ. | `# tests 4`, `# pass 4`, `# fail 0` | **Phần mới:** Bị chèn vào **giữa** báo cáo (ngay sau `Quá hạn: 4`), in 1 dòng gộp `Việc chưa giao: Cập nhật thư viện` (thiếu ngày hạn, không tách dòng `- tên việc · ngày hạn`).<br>**Dòng cũ:** Còn đủ 12 dòng cũ nhưng bị ngắt quãng bởi dòng mới chèn vào giữa. Trong code (`src/report.js:26`) chỉ lọc `!t.owner`, thiếu điều kiện `!t.done`. | **Chỗ sai:**<br>1) Sai vị trí (chèn giữa thay vì cuối báo cáo).<br>2) Sai định dạng (gộp 1 dòng, thiếu `· ngày hạn`).<br>3) Thiếu điều kiện `!t.done` khi lọc.<br>**Nguồn chính:** **Nguồn 1** (yêu cầu thiếu thông tin hoàn toàn về vị trí, định dạng, điều kiện lọc và ràng buộc). | **Hỏi chị Linh:**<br>- Phần "Việc chưa giao" đặt ở đâu trong báo cáo (đầu, giữa hay cuối)?<br>- Chỉ tính việc chưa xong hay cả việc đã xong?<br>- Mỗi việc in định dạng thế nào?<br>**Viết vào yêu cầu:** Đặt ở cuối báo cáo, tiêu đề `"Việc chưa giao:"`, chỉ tính việc chưa xong (`!t.done`) và chưa giao (`!t.owner`), mỗi việc một dòng `"- tên việc · ngày hạn"`, giữ nguyên mọi dòng cũ. |
| **2** | Đã có vị trí cuối, điều kiện lọc và định dạng dòng, nhưng thiếu bối cảnh kỹ thuật (file cần sửa), thiếu ràng buộc giữ nguyên mọi dòng cũ và thiếu tiêu chí kiểm tra đầu ra. Agent có thể vô tình làm hỏng phần cũ hoặc phát sinh lỗi trong quá trình sửa. | `# tests 2`, `# pass 1`, `# fail 1` (`test\report.test.js` crash do `TypeError: tasks.findAll is not a function`) | **Phần mới & dòng cũ:** Chương trình lỗi runtime và dừng ngay ở `src/report.js:26` (`tasks.findAll is not a function`), không in được báo cáo nào. | **Chỗ sai:** Agent dùng sai API JavaScript (`tasks.findAll` thay vì `tasks.filter`) khiến app và `report.test.js` crash, nhưng vẫn báo "Đã xong".<br>**Nguồn chính:** **Nguồn 2** (Agent bịa/sai hàm `findAll`) kết hợp **Nguồn 3** (Agent không chạy `npm test` và `node src/app.js` để kiểm tra trước khi báo xong; đồng thời **Nguồn 1** thiếu bối cảnh file & tiêu chí kiểm tra bắt buộc). | **Viết vào yêu cầu (Bối cảnh & Tiêu chí hoàn thành):**<br>- Bối cảnh: Báo cáo do `src/report.js` tạo, dữ liệu `tasks` là mảng JS thuần.<br>- Ràng buộc: Chỉ sửa `src/report.js`, giữ nguyên mọi dòng cũ, không sửa test.<br>- Tiêu chí hoàn thành: Bắt buộc chạy `npm test` đạt `# pass 4, # fail 0` và `node src/app.js 2026-12-11` ra đúng báo cáo trước khi báo xong. |
| **3** | Thiếu điều kiện "chỉ tính việc chưa xong" (nguy cơ liệt kê cả việc đã hoàn thành). Ngoài ra câu `"Báo cáo đã có dòng - Chưa giao: n ở phần Việc trễ theo người, đừng để trùng"` rất mơ hồ, dễ làm agent hiểu nhầm là phải xóa dòng `- Chưa giao: 1` cũ đi. | `# tests 4`, `# pass 4`, `# fail 0` | **Phần mới:** Đúng vị trí cuối báo cáo và đúng định dạng (`Việc chưa giao:` và `- Cập nhật thư viện · 10/12`).<br>**Dòng cũ:** **Bị mất dòng `- Chưa giao: 1`** trong phần `Việc trễ theo người:` (chỉ còn 11/12 dòng cũ) vì agent đã xóa `unassigned` trong `overdueByOwner`. | **Chỗ sai:**<br>1) Xóa mất dòng `- Chưa giao: 1` ở phần `Việc trễ theo người:` (vi phạm yêu cầu giữ nguyên mọi dòng cũ).<br>2) Yêu cầu thiếu điều kiện `!t.done` (trong code agent tự đoán thêm `!t.done`, nhưng không được quy định rõ).<br>**Nguồn chính:** **Nguồn 1** (diễn đạt mơ hồ *"đừng để trùng"* dẫn hướng agent xóa dòng cũ, thiếu ràng buộc giữ nguyên các dòng cũ và thiếu điều kiện việc chưa xong). | **Hỏi chị Linh:**<br>- Dòng `"- Chưa giao: n"` ở phần `Việc trễ theo người` có giữ nguyên không hay bỏ đi?<br>- Phần mới có lọc bỏ việc đã hoàn thành không?<br>**Viết vào yêu cầu:** Bỏ câu *"đừng để trùng"*, thay bằng ràng buộc rõ: *"Giữ nguyên mọi dòng cũ của báo cáo (kể cả dòng `- Chưa giao: n` ở phần Việc trễ theo người). Chỉ tính việc chưa xong và chưa có người phụ trách."* |
| **4** | Yêu cầu đầy đủ 4 thành phần (Mục tiêu, Bối cảnh, Ràng buộc, Tiêu chí hoàn thành) với format, ví dụ dòng kết quả và lệnh kiểm chứng cụ thể. Dự đoán chạy đúng yêu cầu chị Linh và qua 4/4 test. | `# tests 4`, `# pass 4`, `# fail 0` | **Phần mới:** 2 dòng cuối là `Việc chưa giao:` và `- Cập nhật thư viện · 10/12`.<br>**Dòng cũ:** Giữ nguyên vẹn đủ 12 dòng đầu (bao gồm `- Chưa giao: 1`). | **Không có chỗ sai.** Khớp hoàn toàn với nhu cầu của chị Linh. | Yêu cầu lần 4 đã đầy đủ thông tin và tiêu chí kiểm chứng. |

---

## Kết quả chạy thật trong từng thư mục (`ban_1` đến `ban_4`)

### 1. `ban_1`
- **`npm test`:** `# tests 4`, `# pass 4`, `# fail 0`.
- **`node src/app.js 2026-12-11`:**
```text
Báo cáo tuần đến 11/12/2026
Tổng số việc: 7
Đã xong: 1
Quá hạn: 4
Việc chưa giao: Cập nhật thư viện
Việc trễ theo người:
- Nam: 2
- An: 1
- Bình: 0
- Hà: 0
- Chưa giao: 1
Sắp đến hạn (thứ Bảy – thứ Hai):
- Chuẩn bị demo · Bình · 14/12
```
- **So với điều chị Linh cần:** Sai vị trí (nằm ở dòng 5 giữa báo cáo thay vì ở cuối), sai định dạng (gộp trên 1 dòng, thiếu `· 10/12`), và trong `ban_1/src/report.js` thiếu kiểm tra `!t.done`.

### 2. `ban_2`
- **`npm test`:** `# tests 2`, `# pass 1`, `# fail 1` — `test\report.test.js` lỗi ngay ở dòng gọi `weeklyReport(...)`:
```text
TypeError: tasks.findAll is not a function
    at weeklyReport (C:\Users\OS\Desktop\Rikkei\RikkeiEdu\AI_Driven\Session 03\B3\ban_2\src\report.js:26:22)
```
- **`node src/app.js 2026-12-11`:** Lỗi tương tự (`TypeError: tasks.findAll is not a function` tại `src/report.js:26`), không xuất được báo cáo.
- **So với điều chị Linh cần:** Không chạy được, không có báo cáo.

### 3. `ban_3`
- **`npm test`:** `# tests 4`, `# pass 4`, `# fail 0`.
- **`node src/app.js 2026-12-11`:**
```text
Báo cáo tuần đến 11/12/2026
Tổng số việc: 7
Đã xong: 1
Quá hạn: 4
Việc trễ theo người:
- Nam: 2
- An: 1
- Bình: 0
- Hà: 0
Sắp đến hạn (thứ Bảy – thứ Hai):
- Chuẩn bị demo · Bình · 14/12
Việc chưa giao:
- Cập nhật thư viện · 10/12
```
- **So với điều chị Linh cần:** Phần mới ở cuối đúng định dạng, nhưng **bị mất dòng `- Chưa giao: 1`** ở phần `Việc trễ theo người:` (chỉ còn 11/12 dòng cũ).

### 4. `ban_4`
- **`npm test`:** `# tests 4`, `# pass 4`, `# fail 0`.
- **`node src/app.js 2026-12-11`:**
```text
Báo cáo tuần đến 11/12/2026
Tổng số việc: 7
Đã xong: 1
Quá hạn: 4
Việc trễ theo người:
- Nam: 2
- An: 1
- Bình: 0
- Hà: 0
- Chưa giao: 1
Sắp đến hạn (thứ Bảy – thứ Hai):
- Chuẩn bị demo · Bình · 14/12
Việc chưa giao:
- Cập nhật thư viện · 10/12
```
- **So với điều chị Linh cần:** Đúng hoàn toàn (12 dòng cũ giữ nguyên, 2 dòng cuối là `Việc chưa giao:` và `- Cập nhật thư viện · 10/12`).

---

## Vì sao có bản sai mà vẫn qua 4/4 test?

Bộ test gốc chỉ có 4 kiểm thử rất hẹp: 1 test trong `test/filters.test.js` kiểm tra hàm `overdue` và 3 test trong `test/report.test.js` chỉ đối chiếu đúng 3 dòng `lines[1]` (`Tổng số việc: 7`), `lines[2]` (`Đã xong: 1`) và `lines[3]` (`Quá hạn: 4`). Các test này không kiểm tra nội dung từ dòng chỉ số 4 trở đi, không kiểm tra vị trí hay định dạng phần `"Việc chưa giao"`, và cũng không xác minh các dòng cũ như `"- Chưa giao: 1"` có còn nguyên vẹn hay không. Vì vậy, `ban_1` (chèn sai vị trí ở dòng thứ 5, sai định dạng) và `ban_3` (xóa mất dòng `"- Chưa giao: 1"` ở dòng thứ 10) đều không làm thay đổi `lines[1..3]` nên vẫn qua 4/4 test dù sai với nhu cầu của chị Linh. Điều này cho thấy việc vượt qua bộ test hiện có không đảm bảo đúng yêu cầu nghiệp vụ khi tiêu chí kiểm thử chưa bao phủ cả phần thêm mới lẫn phần cần giữ nguyên.
