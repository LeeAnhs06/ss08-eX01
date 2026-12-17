# Bài tập 1: Đọc hiện trạng của GET /tasks và lời người yêu cầu

Họ tên: LeeAnhs06
Lớp: AIDD_S08

Mức AI: AI-0 (không dùng agent hay công cụ AI). Điền vào chỗ `...`, giữ nguyên các bảng và nhãn.

## Phần A. GET /tasks hôm nay làm gì

Mở terminal trong thư mục `todo-api` của bài này (Git Bash hoặc terminal trong Antigravity), chạy từng lệnh. Cột 2 ghi mã HTTP. Cột 3 ghi các việc trả về theo dạng `#1, #2, #3` (đủ số, theo thứ tự in ra), hoặc mã lỗi (ví dụ `INVALID_JSON`) nếu HTTP là 4xx.

| Lệnh | Mã HTTP | Các việc trả về hoặc mã lỗi |
|---|---|---|
| `node scripts/try-request.js GET /tasks` | 200 | #1, #2, #3, #4, #5, #6 |
| `node scripts/try-request.js GET "/tasks?done=false"` | 200 | #2, #3, #4, #5, #6 |
| `node scripts/try-request.js GET "/tasks?done=maybe"` | 400 | INVALID_QUERY |
| `node scripts/try-request.js GET "/tasks?q=dang nhap"` | 200 | #1, #2, #3, #4, #5, #6 |
| `node scripts/try-request.js GET "/tasks?assignee=3"` | 200 | #1, #2, #3, #4, #5, #6 |

- A6. Hai lệnh cuối cho thấy server hôm nay làm gì với tham số nó không biết (một câu): Server bỏ qua các tham số không biết và vẫn trả về HTTP 200 kèm toàn bộ danh sách việc.

## Phần B. Dữ liệu thật

Mở `todo-api/data/tasks.json`. Ghi số việc theo dạng `#1, #2`.

- B1. Việc có tên chứa "đăng nhập": #1, #5
- B2. Việc chưa có hạn (`due_date` là `null`): #4
- B3. Việc của người phụ trách số 3 (`assignee_id` là 3): #1, #5

## Phần C. Lời người yêu cầu thuộc phần nào

Đọc `requester-notes.md`. Mỗi dòng dưới là một lời đã rút gọn. Cột "Thuộc phần" ghi đúng **một** trong bảy chữ: Ô tìm, Bộ lọc, Lỗi, Dạng phản hồi, Ngoài phạm vi, Cách làm, Không liên quan. Cột cuối viết một câu: lời này sẽ thành gì trong spec (một tiêu chí kiểm điều gì, một dòng Ngoài phạm vi, hay bỏ qua vì sao).

| Số | Lời (rút gọn) | Ai nói | Thuộc phần | Thành gì trong spec |
|---|---|---|---|---|
| 1 | Gõ một phần tên việc là phải ra | Hà | Ô tìm | Spec quy định ô tìm khớp chuỗi con (substring) trong tên việc. |
| 2 | Hay gõ không dấu, có lúc để Caps Lock, có lúc thừa dấu cách | Hà | Ô tìm | Spec quy định chuẩn hóa chuỗi tìm kiếm: bỏ dấu tiếng Việt, không phân biệt hoa thường, cắt khoảng trắng thừa ở đầu/cuối và giữa các từ. |
| 3 | Ô tìm chỉ tìm trong tên việc; tìm theo tên người phụ trách để lần sau | Chị Linh | Ngoài phạm vi | Spec ghi rõ ô tìm chỉ tìm trong `title`, tìm theo tên người phụ trách nằm ở mục Ngoài phạm vi. |
| 4 | Lọc theo người phụ trách, xong hay chưa, hạn từ ngày đến ngày; bật nhiều nút thì phải thỏa hết | Hà | Bộ lọc | Spec quy định các bộ lọc theo `assignee_id`, `done`, khoảng `due_date` và kết hợp theo điều kiện AND. |
| 5 | Việc chưa đặt hạn thì không tính là việc có hạn trong tuần | Chị Linh | Bộ lọc | Spec quy định khi lọc theo khoảng ngày hạn, các việc có `due_date` là `null` bị loại khỏi kết quả. |
| 6 | Xóa hết chữ trong ô tìm, app vẫn gửi tham số rỗng: hiện cả danh sách | Hà | Ô tìm | Spec quy định khi tham số tìm kiếm rỗng hoặc chỉ có khoảng trắng thì bỏ qua điều kiện tìm và trả về toàn bộ danh sách (theo các bộ lọc khác nếu có). |
| 7 | Không tìm thấy gì thì trả mảng rỗng | Hà | Dạng phản hồi | Spec quy định khi không có việc nào khớp, API vẫn trả về HTTP 200 với mảng rỗng `[]`. |
| 8 | Gửi tham số mà server không hiểu thì báo lỗi | Hà | Lỗi | Spec quy định khi client gửi tham số query không hợp lệ hoặc không được hỗ trợ, API trả về HTTP 400 với mã lỗi `INVALID_QUERY`. |
| 9 | Phản hồi giữ nguyên dạng như `GET /tasks` hiện nay | Hà | Dạng phản hồi | Spec quy định cấu trúc JSON trả về giữ nguyên là mảng các đối tượng việc với đầy đủ các trường như hiện tại. |
| 10 | Lần này chưa cần sắp xếp hay chia trang | Chị Linh | Ngoài phạm vi | Spec ghi nhận sắp xếp và phân trang nằm ở mục Ngoài phạm vi, giữ nguyên thứ tự mặc định hiện nay. |
| 11 | Chiều nay ai đi lấy bánh sinh nhật cho Bình | An | Không liên quan | Bỏ qua vì đây là tin nhắn cá nhân, không liên quan đến tính năng hệ thống. |

## Phần D. Điều chưa ai nói

Ghi ít nhất 3 điều mà `requester-notes.md` **không** nói nhưng spec phải chốt (agent sẽ hỏi bạn, hoặc bạn tự quyết). Mỗi điều một gạch đầu dòng, viết thành câu hỏi.

- Tên chính xác của các tham số query mới (ví dụ `q`, `assignee`, `due_from`, `due_to`) sẽ đặt là gì?
- Định dạng ngày cho tham số lọc hạn là gì (ví dụ `YYYY-MM-DD`) và khi ngày bắt đầu lớn hơn ngày kết thúc hoặc sai định dạng thì trả lỗi gì?
- Tham số lọc người phụ trách có cho phép truyền nhiều giá trị cùng lúc không, và nếu truyền giá trị không phải số nguyên dương (ví dụ chữ hoặc số âm) thì xử lý thế nào?

## Phần E. Preset quyền (không bắt buộc, chỉ khi đã cài Antigravity)

Mở Settings > General > Global Permissions > Permission preset, ghi preset đang chọn (Request Review, Auto hoặc Turbo): Turbo

## Tự kiểm trước khi nộp

- [ ] Chạy `node check-sheet.js` (đứng ở thư mục bài, nơi có tệp này): mọi dòng phải là `Đạt`.
- [ ] Phần A khớp đúng điều bạn thấy khi tự chạy lệnh (công cụ cũng chạy lại các lệnh đó để so).
- [ ] Phần C mỗi dòng chỉ một chữ trong bảy chữ đã cho.
- [ ] Phần D là câu hỏi mà `requester-notes.md` thật sự không trả lời.
