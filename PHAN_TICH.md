# Phân tích và thiết kế: dọn đơn Pharmacity

## 1. Input / Output

**Chức năng 1 - Xem danh sách đơn**

- Nhập: không nhập gì
- Ra: mỗi đơn một dòng `<i>. <mã> | <trạng thái> | <tiền>`, rồi `Tổng: <n> đơn`
- Bẫy: danh sách rỗng thì in `Chưa có đơn nào.`

**Chức năng 2 - Nhận đơn**

- Nhập: mã đơn, số tiền.
- Ra: `Đã nhận đơn <mã>: <tiền>.` (đơn mới có trạng thái `MOI`, thêm vào cuối, mã đổi sang chữ in hoa)
- Bẫy (danh sách giữ nguyên, in `Lỗi: ...`): mã sai dạng (không phải PC và 4 chữ số) thì `Mã đơn phải có dạng PC và 4 chữ số`; số tiền không phải số nguyên dương (`0`, `-5`, `abc`, bỏ trống) thì `Số tiền phải là số nguyên dương`

**Chức năng 3 - Hủy đơn**

- Nhập: mã đơn.
- Ra: `Đã hủy <k> đơn.` (mọi đơn có mã đó đang `MOI` chuyển sang `HUY`)
- Bẫy: mã không có hoặc đã hủy hết thì in `Lỗi: Không có đơn <MÃ> đang chờ`

**Chức năng 4 - Dọn danh sách** (menu phụ, nhập 1, 2 hoặc 3)

- Chọn 1: bỏ đơn hủy, in `Đã bỏ <k> đơn hủy. Còn <n> đơn.`
- Chọn 2: gộp đơn trùng liền nhau (giữ đơn đầu mỗi nhóm), in `Đã gộp <k> đơn trùng. Còn <n> đơn.`
- Chọn 3: đảo thứ tự, in `Đã đảo thứ tự danh sách.`
- Bẫy: menu phụ sai thì in `Lựa chọn không hợp lệ.`; danh sách rỗng hoặc một đơn thì không báo lỗi (đảo một đơn giữ nguyên); chỉ gộp đơn liền nhau nên `A, B, A` không gộp gì; sau khi bỏ đơn hủy các đơn còn lại giữ nguyên thứ tự nhận

**Menu**

- Nhập: lựa chọn 1 đến 5. Chọn 5 thì in `Đã chốt danh sách đơn. Tạm biệt!` rồi dừng.
- Bẫy: `abc`, `7`, Enter rỗng thì in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` rồi hỏi lại

## 2. Luồng chương trình

1. Tạo danh sách bằng `make_orders()` (9 đơn mẫu)
2. Lặp mãi: in menu, đọc lựa chọn
3. Chọn 1: in từng đơn và dòng `Tổng`
4. Chọn 2: hỏi mã và số tiền, gọi `add_order`. Lỗi thì in `Lỗi: ...`
5. Chọn 3: hỏi mã, gọi `cancel_order`. Lỗi thì in `Lỗi: ...`
6. Chọn 4: in menu phụ, rồi gọi `drop_cancelled`, `merge_duplicates` hoặc `reverse_in_place` và in số đơn đã xử lý cùng số đơn còn lại
7. Chọn 5 thì dừng, chọn sai thì báo lỗi rồi lặp lại

Cách làm tại chỗ, một lượt:

- `compact`: chạy chỉ số đọc `read` từ đầu đến cuối; gặp đơn `MOI` thì hoán đổi với ô ở chỉ số ghi `write` (nếu khác ô) rồi tăng `write`. Đơn `MOI` giữ nguyên thứ tự, đơn `HUY` bị đẩy về cuối
- `drop_cancelled`: gọi `compact` rồi cắt phần đuôi một lần bằng `del orders[kept:]`
- `merge_duplicates`: chỉ số `write` giữ đơn cuối cùng đã giữ; đơn ở `read` có mã khác đơn ở `write` thì tăng `write` và gán vào đó; cuối cùng cắt đuôi một lần
- `reverse_in_place`: hai chỉ số `left` và `right` đi từ hai đầu vào giữa, hoán đổi từng cặp

## 3. Chạy tay compact

Mã các đơn mẫu (ghi 4 chữ số cuối): 1001 (MOI), 1002 (HUY), 1003, 1003, 1004 (HUY), 1005, 1005, 1005, 1006. Mỗi lần hoán đổi tính 2 lần gán

- Đọc 0, ghi 0: đơn 1001 là MOI, `write` bằng `read` nên không hoán đổi. Ghi sang 1. List mã: 1001, 1002, 1003, 1003, 1004, 1005, 1005, 1005, 1006. Số lần gán: 0
- Đọc 1, ghi 1: đơn 1002 là HUY, bỏ qua. List không đổi. Số lần gán: 0
- Đọc 2, ghi 1: đơn 1003 là MOI, hoán đổi ô 1 và ô 2. Ghi sang 2. List: 1001, 1003, 1002, 1003, 1004, 1005, 1005, 1005, 1006. Số lần gán: 2
- Đọc 3, ghi 2: đơn 1003 là MOI, hoán đổi ô 2 và ô 3. Ghi sang 3. List: 1001, 1003, 1003, 1002, 1004, 1005, 1005, 1005, 1006. Số lần gán: 4
- Đọc 4, ghi 3: đơn 1004 là HUY, bỏ qua. List không đổi. Số lần gán: 4
- Đọc 5, ghi 3: đơn 1005 là MOI, hoán đổi ô 3 và ô 5. Ghi sang 4. List: 1001, 1003, 1003, 1005, 1004, 1002, 1005, 1005, 1006. Số lần gán: 6
- Đọc 6, ghi 4: đơn 1005 là MOI, hoán đổi ô 4 và ô 6. Ghi sang 5. List: 1001, 1003, 1003, 1005, 1005, 1002, 1004, 1005, 1006. Số lần gán: 8
- Đọc 7, ghi 5: đơn 1005 là MOI, hoán đổi ô 5 và ô 7. Ghi sang 6. List: 1001, 1003, 1003, 1005, 1005, 1005, 1004, 1002, 1006. Số lần gán: 10
- Đọc 8, ghi 6: đơn 1006 là MOI, hoán đổi ô 6 và ô 8. Ghi sang 7. List: 1001, 1003, 1003, 1005, 1005, 1005, 1006, 1002, 1004. Số lần gán: 12

Kết quả: 7 đơn MOI đứng đầu đúng thứ tự cũ (1001, 1003, 1003, 1005, 1005, 1005, 1006), 2 đơn HUY ở cuối, tổng 12 lần gán, hàm trả về `(7, 12)`.

## 4. remove trong vòng lặp và dồn tại chỗ

Bỏ 2 đơn hủy trong 9 đơn mẫu:

- `remove` trong vòng lặp: mỗi lần `remove` một đơn thì mọi đơn phía sau phải dịch sang trái một ô, xóa đơn 1002 (ở ô 1) dịch 7 đơn; xóa tiếp đơn 1004 (lúc này ở ô 3, list còn 8 đơn) dịch 4 đơn, tổng 11 phần tử bị dịch. Với n đơn và k đơn hủy thì mỗi lần dịch tới khoảng n phần tử, tổng khoảng n x k, nên là O(n x k), trường hợp nhiều đơn hủy (k cỡ n) thì O(n²). Vì vậy 100.000 đơn hủy trong 200.000 đơn thì rất chậm
- Dồn tại chỗ: duyệt đúng một lượt, mỗi đơn chỉ bị hoán đổi nhiều nhất một lần, không có phần tử nào bị dịch cả dãy phía sau. Mẫu chỉ tốn 12 lần gán. Big-O là O(n)

Vì sao `del orders[k:]` ở cuối chỉ chạy một lần là chấp nhận được: lúc này các đơn bị cắt nằm ở đuôi list, phía sau chúng không còn phần tử nào để dịch, nên chỉ phải bỏ k phần tử cuối, chi phí O(k), và chỉ làm đúng một lần chứ không phải một lần cho mỗi đơn hủy, tổng cả `drop_cancelled` vẫn là O(n)
