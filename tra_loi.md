# Trả lời bài N1

## 1. Bước nào không bấm Proceed mà phải gõ lời sửa kế hoạch?

Trong 3 bước của Implementation Plan, mình sẽ **không bấm `Proceed`** mà gõ lời yêu cầu sửa kế hoạch ở **Bước 1** (*"Gọi `sort` trên danh sách đang có, so sánh `due` bằng chuỗi"*) và **Bước 3** (*"Chạy `npm test`"*).

Vì thẻ kế hoạch chỉ có nút `Proceed` để đồng ý thực hiện chứ không có nút từ chối, nên khi thấy bước nào chưa đúng yêu cầu hoặc không khớp với dự án, mình phải gõ phản hồi trực tiếp trong khung chat để agent cập nhật lại kế hoạch trước khi bắt đầu sửa mã.

## 2. Vì sao cần sửa (đối chiếu yêu cầu và cấu trúc dự án N1)?

- **Đối với Bước 1:**
  - Trong JavaScript, hàm `Array.prototype.sort()` làm thay đổi trực tiếp mảng ban đầu (mutate tại chỗ). Nếu gọi `sort` thẳng lên danh sách đang có thì danh sách `tasks` gốc sẽ bị xáo trộn thứ tự.
  - Điều này sai với yêu cầu của chị Linh: **danh sách gốc phải được giữ nguyên cho màn hình lịch sử**, hàm `sortByDue(list)` phải trả về một **mảng mới** mà không làm đổi thứ tự hay nội dung của `list` ban đầu. Vì vậy cần sửa thành tạo bản sao mảng mới (ví dụ `[...list]`) rồi mới gọi `.sort(...)`.
- **Đối với Bước 3:**
  - Đối chiếu cấu trúc thư mục bài N1 (`N1/starter/script.js` và `N1/kiem_tra.js`), dự án không có `package.json` hay kịch bản `npm test` nào (quy định của buổi học cũng không tự viết thêm test).
  - Việc kiểm tra bài N1 được thực hiện bằng lệnh `node kiem_tra.js` trong thư mục `N1`, nên cần sửa Bước 3 từ `npm test` sang chạy `node kiem_tra.js`.

## 3. Trường hợp dữ liệu nào kế hoạch chưa nói tới?

Kế hoạch mới chỉ nêu chung chung là so sánh `due` bằng chuỗi và đưa việc đã xong xuống cuối, nên còn bỏ sót các trường hợp dữ liệu sau:

1. **Việc chưa có hạn (`due: null`):** Nếu chỉ so sánh `due` bằng chuỗi mà không kiểm tra riêng `due === null`, khi gặp giá trị `null` phép so sánh sẽ sai quy tắc. Theo đề, việc có `due: null` phải đứng sau tất cả các việc có hạn (trong cả nhóm chưa xong lẫn nhóm đã xong).
2. **Hai việc có cùng hạn (`due` giống nhau) hoặc cùng `due: null`:** Kế hoạch chưa nêu quy tắc giữ nguyên thứ tự xuất hiện ban đầu của các việc có cùng hạn.
3. **Thứ tự bên trong nhóm việc đã xong:** Bước 2 chỉ ghi *"Đưa các việc đã xong xuống cuối"* nhưng chưa nói rõ rằng bên trong nhóm đã xong vẫn phải sắp xếp theo hạn giống nhóm chưa xong (hạn sớm trước, cùng hạn giữ thứ tự cũ, `due: null` đứng cuối).
4. **Danh sách rỗng (`[]`):** Cần đảm bảo hàm trả về một mảng mới rỗng `[]` và không phát sinh lỗi.
