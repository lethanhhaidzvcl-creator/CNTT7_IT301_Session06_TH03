# Phân tích và thiết kế: dọn đơn Pharmacity

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem danh sách đơn | Danh sách đơn `orders` (`list[list]`) | Từng dòng `<i>. <mã> \| <trạng thái> \| <tiền>` và `Tổng: <n> đơn` | Danh sách rỗng (Bẫy 3): `Chưa có đơn nào.` |
| 2. Nhận đơn | `code` (`str`), `amount_text` (`str`) | `Đã thêm đơn <MÃ>.` (thêm `[<MÃ>, "MOI", <tiền>]` vào cuối) | Mã sai dạng (Bẫy 5): `Lỗi: Mã đơn phải có dạng PC và 4 chữ số`<br>Tiền không nguyên dương (Bẫy 5): `Lỗi: Số tiền phải là số nguyên dương` |
| 3. Hủy đơn | `code` (`str`) | `Đã hủy <k> đơn.` (chuyển các đơn mã đó đang `"MOI"` thành `"HUY"`) | Không có đơn `"MOI"` khớp mã hoặc đã hủy hết (Bẫy 5): `Lỗi: Không có đơn <MÃ> đang chờ` |
| 4.1. Bỏ đơn hủy | Lựa chọn `"1"` (`str`) ở menu phụ | `Đã bỏ <k> đơn hủy. Còn <n> đơn.` (giữ nguyên thứ tự đơn `"MOI"` - Bẫy 1; 200.000 đơn < 2s - Bẫy 4) | Menu phụ sai (Bẫy 5): `Lựa chọn không hợp lệ.` |
| 4.2. Gộp đơn trùng liền nhau | Lựa chọn `"2"` (`str`) ở menu phụ | `Đã gộp <k> đơn trùng. Còn <n> đơn.` (chỉ gộp nhóm liền nhau cùng mã, giữ đơn đầu nhóm - Bẫy 2) | Menu phụ sai (Bẫy 5): `Lựa chọn không hợp lệ.` |
| 4.3. Đảo thứ tự | Lựa chọn `"3"` (`str`) ở menu phụ | `Đã đảo thứ tự danh sách.` (đảo tại chỗ bằng 2 con trỏ; rỗng/1 đơn giữ nguyên - Bẫy 3) | Menu phụ sai (Bẫy 5): `Lựa chọn không hợp lệ.` |
| 5. Thoát / Menu chính | Lựa chọn `"5"` hoặc khác (`str`) | Thoát: `Đã chốt danh sách đơn. Tạm biệt!` | Menu chính sai (Bẫy 5): `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

1. Khởi tạo danh sách `orders = make_orders()` (9 đơn mẫu)[cite: 4].
2. Vào vòng lặp chính (`while True`):
   - In menu chính bằng `show_menu()` và đọc `choice`[cite: 1].
   - Nếu `choice == "1"`: gọi `show_orders(orders)`[cite: 1].
   - Nếu `choice == "2"`:
     - Đọc `code`, chuẩn hóa `code.strip().upper()`, kiểm tra dạng `PC` + 4 chữ số; nếu sai in `Lỗi: Mã đơn phải có dạng PC và 4 chữ số`.
     - Đọc `amount_text`, gọi `add_order(orders, code, amount_text)`; nếu `ValueError` thì in `Lỗi: <message>`.
   - Nếu `choice == "3"`:
     - Đọc `code`, gọi `cancel_order(orders, code)`; nếu `ValueError` thì in `Lỗi: <message>`, ngược lại in `Đã hủy <k> đơn.`.
   - Nếu `choice == "4"`:
     - Gọi `clean_menu(orders)`[cite: 1], đọc thao tác `1`/`2`/`3`:
       - `1`: `k = drop_cancelled(orders)` -> in `Đã bỏ <k> đơn hủy. Còn <len(orders)> đơn.`.
       - `2`: `k = merge_duplicates(orders)` -> in `Đã gộp <k> đơn trùng. Còn <len(orders)> đơn.`.
       - `3`: `reverse_in_place(orders)` -> in `Đã đảo thứ tự danh sách.`.
       - Khác: in `Lựa chọn không hợp lệ.`.
   - Nếu `choice == "5"`: in `Đã chốt danh sách đơn. Tạm biệt!` và thoát vòng lặp.
   - Khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.

## 3. Chạy tay compact

Danh sách ban đầu (9 phần tử, chỉ số `0..8`):
`[PC1001(MOI), PC1002(HUY), PC1003(MOI), PC1003(MOI), PC1004(HUY), PC1005(MOI), PC1005(MOI), PC1005(MOI), PC1006(MOI)]`[cite: 4].
Khởi tạo: `write_idx = 0`, `assign_count = 0`.

| Chỉ số đọc | Chỉ số ghi | Danh sách mã sau bước | Số lần gán |
|---|---|---|---|
| `read = 0` (`PC1001`, `MOI`) | `write = 0` (`read == write`, không đổi) | `[PC1001, PC1002, PC1003, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006]` (`write -> 1`) | `0` (tổng: `0`) |
| `read = 1` (`PC1002`, `HUY`) | `write = 1` (bỏ qua vì `HUY`) | `[PC1001, PC1002, PC1003, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006]` (`write = 1`) | `0` (tổng: `0`) |
| `read = 2` (`PC1003`, `MOI`) | `write = 1` (đổi chỗ `1` và `2`) | `[PC1001, PC1003, PC1002, PC1003, PC1004, PC1005, PC1005, PC1005, PC1006]` (`write -> 2`) | `2` (tổng: `2`) |
| `read = 3` (`PC1003`, `MOI`) | `write = 2` (đổi chỗ `2` và `3`) | `[PC1001, PC1003, PC1003, PC1002, PC1004, PC1005, PC1005, PC1005, PC1006]` (`write -> 3`) | `2` (tổng: `4`) |
| `read = 4` (`PC1004`, `HUY`) | `write = 3` (bỏ qua vì `HUY`) | `[PC1001, PC1003, PC1003, PC1002, PC1004, PC1005, PC1005, PC1005, PC1006]` (`write = 3`) | `0` (tổng: `4`) |
| `read = 5` (`PC1005`, `MOI`) | `write = 3` (đổi chỗ `3` và `5`) | `[PC1001, PC1003, PC1003, PC1005, PC1004, PC1002, PC1005, PC1005, PC1006]` (`write -> 4`) | `2` (tổng: `6`) |
| `read = 6` (`PC1005`, `MOI`) | `write = 4` (đổi chỗ `4` và `6`) | `[PC1001, PC1003, PC1003, PC1005, PC1005, PC1002, PC1004, PC1005, PC1006]` (`write -> 5`) | `2` (tổng: `8`) |
| `read = 7` (`PC1005`, `MOI`) | `write = 5` (đổi chỗ `5` và `7`) | `[PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1004, PC1002, PC1006]` (`write -> 6`) | `2` (tổng: `10`) |
| `read = 8` (`PC1006`, `MOI`) | `write = 6` (đổi chỗ `6` và `8`) | `[PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1006, PC1002, PC1004]` (`write -> 7`) | `2` (tổng: `12`) |

Kết quả trả về của `compact`: `(7, 12)` — có `7` đơn `"MOI"` giữ đúng thứ tự ban đầu, `2` đơn `"HUY"` nằm ở cuối, và tổng cộng `12` lần gán phần tử vào list.

## 4. remove trong vòng lặp và dồn tại chỗ

| Cách | Số phần tử bị dịch | Big-O |
|---|---|---|
| `remove` trong vòng lặp | Trường hợp xấu nhất (nửa số đơn bị hủy ở đầu/giữa): $\approx \frac{N}{2} \times \frac{N}{2} = \frac{N^2}{4}$ lần dịch phần tử (với $N = 200.000$ và $100.000$ đơn hủy, lên tới hàng chục tỷ thao tác dịch). | Thời gian: $O(N^2)$<br>Không gian phụ: $O(1)$ |
| Dồn tại chỗ | Mỗi phần tử chỉ duyệt 1 lần qua `read_idx` và ghi/đổi chỗ tối đa $O(N)$ lần; `del orders[kept:]` cắt phần đuôi 1 lần. | Thời gian: $O(N)$<br>Không gian phụ: $O(1)$ |

**Vì sao `del orders[k:]` ở cuối chỉ chạy một lần là chấp nhận được?**
Sau khi `compact` đã dồn toàn bộ `k` đơn `"MOI"` lên đoạn `orders[:k]`, phần dư thừa cần loại bỏ nằm gọn ở đoạn cuối liên tục `orders[k:]`. Thao tác `del orders[k:]` chỉ thực hiện **duy nhất một lần** sau vòng lặp (thay vì dịch lại mảng sau mỗi lần xóa), sao chép/dịch khối tham chiếu con trỏ ở mức C trong thời gian tuyến tính $O(N - k) = O(N)$ và không cấp phát thêm danh sách mới, nên với 200.000 đơn chỉ mất vài mili-giây.