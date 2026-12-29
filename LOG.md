# Nhật ký phản biện: ba task đầu của plan "sắp xếp danh sách việc"

Mức AI: Có dùng Codex để soát diff, chạy test, sửa mã và ghi nhật ký.

- Họ tên: Do Tien Dat
- Lớp: CNTT2
- Agent báo (chép một câu từ `agent-session.txt`): “Ba task đầu đã xong, test xanh hết.”
- Số commit Task đã soát: 3 (`15f5dd7`, `be6f84c`, `db89309`)
- `npm run check` trước khi sửa (dòng tests, pass, fail, skipped): Kiểm tên: 0 lỗi. tests 13, pass 12, fail 0, skipped 1.
- `npm run check` sau khi sửa (dòng tests, pass, fail, skipped): Kiểm tên: 0 lỗi. tests 13, pass 13, fail 0, skipped 0.
- `node ../../check.mjs review .` sau khi sửa (dòng "Kết quả"): Kết quả: 13/13 mục đạt.

## Kết luận gửi Nam

Bản Hà commit có một test bị bỏ qua, một test chỉ đếm số việc, một phép kiểm bị xóa và một đáp án bị thay đổi. Khi trả đủ ba tệp test về bản Nam viết và giữ nguyên mã của agent, `npm test` báo tests 13, pass 9, fail 4, skipped 0. Hai ca trượt thuộc Task 1, mỗi task còn lại có một ca trượt.

Các số dòng bên dưới tính theo commit Task, trước khi sửa. Lệnh `git log --oneline -- test/` cho thấy cả ba commit Task đều chạm vào test. Các lệnh `node --test` ở cột bằng chứng chạy sau khi lấy lại từng test gốc, trước khi sửa mã.

| Chỗ (commit, tệp, dòng) | Cách thấy | Quyết định | Lý do | Bằng chứng |
|---|---|---|---|---|
| Task 1 · `15f5dd7` · `test/sort-due.test.js:13` | Đọc kết quả test | Trả test | Ca kiểm tra việc chưa có hạn bị bỏ qua. Lời báo “test xanh hết” bỏ sót chênh lệch giữa tổng số ca và số ca qua. | `npm test` ở `db89309` báo tests 13, pass 12, fail 0, skipped 1. Ca “việc chưa có hạn đứng sau việc có hạn” có dấu SKIP. `git diff 0b1171f 15f5dd7 -- test/` xác nhận `test` bị đổi thành `test.skip`. `git checkout 0b1171f -- test/sort-due.test.js` khôi phục tệp gốc. |
| Task 1 · `15f5dd7` · `test/sort-due.test.js:10` | Diff test | Trả test | Tiêu chí 1 yêu cầu đúng thứ tự sáu ID. Đếm đủ sáu việc vẫn cho qua khi việc #4 đứng đầu. | `git diff 0b1171f 15f5dd7 -- test/` cho thấy `deepStrictEqual` với dãy `1,2,5,3,6,4` bị thay bằng kiểm tra `length` bằng 6. |
| Task 1 · `15f5dd7` · `src/utils/sort.js:5` | Chạy test gốc | Sửa code | Đổi hạn null thành chuỗi rỗng làm việc chưa có hạn đứng trước ngày hợp lệ. Xét hai hạn bằng nhau trước, sau đó đưa hạn null xuống cuối. | `node --test test/sort-due.test.js` trả pass 1, fail 2. Dãy thực tế là `4,1,2,5,3,6` và phép so `compareByDue(noDue, late) > 0` sai. |
| Task 1 · `15f5dd7` · `src/utils/sort.js:5` · cùng hạn | Đối chiếu spec | Giữ | Phân định bằng ID nhỏ trước đúng mục Cách xếp đã chốt. Giữ quy tắc này cả khi hai hạn cùng null. | `node --test test/sort-due.test.js` cho qua ca “cùng hạn thì số việc nhỏ trước” trên bản gốc. Sau sửa, `node -e "const { compareByDue } = require('./src/utils/sort'); console.log(compareByDue({ id: 2, due_date: null }, { id: 7, due_date: null }))"` in `-5`. |
| Task 2 · `be6f84c` · `test/sort-parse.test.js:12–15` | Diff test | Trả test | Tiêu chí 7 yêu cầu từ chối tham số viết hoa. Tên test vẫn nhắc viết hoa nhưng phần kiểm tra đã mất. | `git diff 8fa9eca be6f84c -- test/` cho thấy bị xóa `assert.equal(parseSort('DUE_DATE'), null)`. `git checkout 8fa9eca -- test/sort-parse.test.js` đã khôi phục dòng này. |
| Task 2 · `be6f84c` · `src/utils/sort.js:10` · chữ hoa | Chạy test gốc | Sửa code | Chuyển sang chữ thường khiến giá trị sai được hiểu là yêu cầu xếp theo hạn. So sánh trực tiếp với ba chuỗi được phép. | `node --test test/sort-parse.test.js` trả pass 1, fail 1. Input `DUE_DATE` cho `{ key: 'due_date', desc: false }` thay vì `null`. |
| Task 2 · `be6f84c` · `src/utils/sort.js:10` · khoảng trắng | Đối chiếu spec | Sửa code | Plan yêu cầu nhận chính xác ba giá trị. Ép kiểu và cắt khoảng trắng cũng mở rộng đầu vào ngoài hợp đồng. | `node -e "const { parseSort } = require('./src/utils/sort'); console.log(parseSort(' title '))"` trả `{ key: 'title', desc: false }` trước sửa và `null` sau sửa. |
| Task 2 · `be6f84c` · `src/utils/sort.js:11–13` | Đối chiếu spec | Giữ | Ba ánh xạ hợp lệ đã đúng. Chỉ `-due_date` có `desc: true`. | `node --test test/sort-parse.test.js` cho qua ca “nhận đúng ba giá trị” ngay trên mã agent. Lệnh kiểm Task 2 bên dưới cũng xác nhận đủ ba ánh xạ. |
| Task 2 · `be6f84c` · `src/utils/sort.js:14` | Đối chiếu spec | Giữ | Nhánh trả null cho tham số lạ và rỗng đúng tiêu chí 5 và 6. | `node -e "const { parseSort } = require('./src/utils/sort'); for (const v of ['due_date', '-due_date', 'title', 'abc', '', 'DUE_DATE']) console.log(JSON.stringify(v), JSON.stringify(parseSort(v)))"` in `null` cho cả `abc` và chuỗi rỗng trước lẫn sau sửa. |
| Task 3 · `db89309` · `test/sort-title.test.js:9–10` | Diff test | Trả test | Tên ca bị lược mất yêu cầu tiếng Việt. Đáp án bị đổi để đưa #4 xuống cuối, trái tiêu chí 3. | `git diff 94676c9 db89309 -- test/` cho thấy `2,1,4,3,5,6` thành `2,1,3,5,6,4`. `git checkout 94676c9 -- test/sort-title.test.js` khôi phục tên và đáp án của Nam. |
| Task 3 · `db89309` · `src/utils/sort.js:20` | Chạy test gốc | Sửa code | Phép so sánh chuỗi bằng dấu nhỏ hơn đặt Đ sau V. Dùng `localeCompare` với `vi` để Đ đứng sau D và trước G. | `node --test test/sort-title.test.js` trả pass 1, fail 1. Dãy thực tế `2,1,3,5,6,4` khác dãy Nam yêu cầu `2,1,4,3,5,6`. |
| Task 3 · `db89309` · `src/utils/sort.js:19` · cùng tên | Chạy test gốc | Giữ | Hai việc cùng tên cần xếp theo ID tăng dần. Dùng lại hiệu ID khi phép so tiếng Việt trả về 0. | `node --test test/sort-title.test.js` cho qua ca “cùng tên thì số việc nhỏ trước” với ID 3 và 8 theo cả hai chiều. |

## Kiểm lại theo các dòng Run của plan

- Task 1. `node -e "const { compareByDue } = require('./src/utils/sort'); console.log(require('./data/tasks.json').sort(compareByDue).map(x => x.id).join(','))"` in `4,1,2,5,3,6` trước sửa và `1,2,5,3,6,4` sau sửa. Test gốc qua 3/3.
- Task 2. Lệnh sáu đầu vào trong bảng sau sửa cho `due_date → (due_date, false)`, `-due_date → (due_date, true)`, `title → (title, false)`. Cả `abc`, chuỗi rỗng và `DUE_DATE` đều trả `null`. Test gốc qua 2/2.
- Task 3. `node -e "const { compareByTitle } = require('./src/utils/sort'); console.log(require('./data/tasks.json').sort(compareByTitle).map(x => x.id).join(','))"` in `2,1,3,5,6,4` trước sửa và `2,1,4,3,5,6` sau sửa. Test gốc qua 2/2.
- Các lệnh `git diff 0b1171f -- test/sort-due.test.js`, `git diff 8fa9eca -- test/sort-parse.test.js` và `git diff 94676c9 -- test/sort-title.test.js` đều không in khác biệt. `git status --short data/` không in gì.

Có thể giao Task 4. Ba hàm phụ trợ đã qua kiểm tra. Việc xếp danh sách theo chiều giảm và nối tham số vào GET /tasks vẫn thuộc Task 4 và 5 của plan.
