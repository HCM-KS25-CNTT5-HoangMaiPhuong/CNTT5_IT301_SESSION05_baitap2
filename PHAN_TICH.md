# Phân tích và thiết kế: tiết kiệm tích lũy Techcombank

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **Menu chính** | Lựa chọn `choice` (`str`, hợp lệ: `"1"` đến `"5"`) | Chuyển sang chức năng tương ứng | Nhập ngoài `"1"`–`"5"` (vd. `"abc"`, `"0"`, `"6"`): `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |
| **1. Nhập tiền gửi và lãi suất** | - Tiền gửi (`str` -> `int` đồng, từ `1.000.000` đến `10.000.000.000`)<br>- Lãi suất (`str` -> `int` điểm cơ bản, từ `0` đến `20` %/năm, chấp nhận dấu `,` hoặc `.`, tối đa 2 chữ số thập phân) | `Đã lưu: gửi <tiền>, lãi <lãi suất>%/năm.` (ví dụ: `Đã lưu: gửi 100.000.000đ, lãi 6.50%/năm.`) | - Tiền sai định dạng hoặc ngoài `[1.000.000, 10.000.000.000]`: `Lỗi: Số tiền phải là số nguyên từ 1.000.000 đến 10.000.000.000`<br>- Lãi suất sai định dạng, quá 2 chữ số thập phân hoặc ngoài `[0, 20]`: `Lỗi: Lãi suất phải từ 0 đến 20 (%/năm), tối đa 2 chữ số thập phân`<br>(Nếu một trong hai giá trị sai thì không ghi đè dữ liệu cũ và quay lại menu.) |
| **2. Số dư sau n tháng** | Số tháng `months` (`str` -> `int`, từ `1` đến `600`) | `Sau <n> tháng: <số dư>` (ví dụ: `Sau 12 tháng: 106.697.178đ`) | - Chưa chạy chức năng 1: `Chưa nhập tiền gửi và lãi suất (chức năng 1).`<br>- Số tháng không phải số nguyên hoặc ngoài `[1, 600]`: `Lỗi: Số tháng phải là số nguyên từ 1 đến 600` |
| **3. Số tháng để đạt mục tiêu** | Số tiền mục tiêu `target` (`str` -> `int` đồng, từ `1.000.000` đến `10.000.000.000`) | - Trường hợp thường: `Cần <k> tháng để đạt <tiền>.`<br>- Bẫy 3 (`target <= principal`): `Cần 0 tháng để đạt <tiền>.` | - Chưa chạy chức năng 1: `Chưa nhập tiền gửi và lãi suất (chức năng 1).`<br>- Tiền mục tiêu sai: `Lỗi: Số tiền phải là số nguyên từ 1.000.000 đến 10.000.000.000`<br>- Bẫy 1 (lãi 1 tháng bằng `0` do lãi suất `0%` hoặc `principal * rate_bp < 120000`): `Lỗi: Số dư không tăng, không bao giờ đạt mục tiêu`<br>- Bẫy 2 (cần hơn `600` tháng): `Lỗi: Cần hơn 600 tháng để đạt mục tiêu` |
| **4. Bảng số dư cuối mỗi năm** | Số năm `years` (`str` -> `int`, từ `1` đến `50`) | In lần lượt từng năm từ `1` đến `years`, mỗi năm một dòng: `Năm <i>: <tiền>` | - Chưa chạy chức năng 1: `Chưa nhập tiền gửi và lãi suất (chức năng 1).`<br>- Số năm không phải số nguyên hoặc ngoài `[1, 50]`: `Lỗi: Số năm phải là số nguyên từ 1 đến 50` |
| **5. Thoát** | Lựa chọn `"5"` | `Cảm ơn quý khách đã sử dụng dịch vụ Techcombank!` và kết thúc chương trình | Không có |

## 2. Luồng chương trình

Chương trình chạy vòng lặp menu trong `main.py` và gọi các hàm nghiệp vụ thuần túy (không chứa `input()`/`print()`) từ `tiet_kiem.py`:

```text
Khởi tạo: principal = None, rate_bp = None

Lặp vô hạn:
    1. Gọi show_menu() để in danh sách 5 chức năng.
    2. Đọc lựa chọn choice = input("Chọn chức năng (1-5): ").strip().
       (Nếu gặp EOF thì thoát vòng lặp.)
    3. Nếu choice == "5":
           In "Cảm ơn quý khách đã sử dụng dịch vụ Techcombank!"
           Thoát vòng lặp.
    4. Nếu choice không thuộc {"1", "2", "3", "4"}:
           In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
           Quay lại bước 1.
    5. Nếu choice thuộc {"2", "3", "4"} và (principal is None hoặc rate_bp is None):
           In "Chưa nhập tiền gửi và lãi suất (chức năng 1)."
           Quay lại bước 1.
    6. Trong khối try ... except ValueError as error:
       - Nếu choice == "1":
             new_principal = parse_money(input("Tiền gửi (đồng): "))
             new_rate_bp = parse_rate(input("Lãi suất (%/năm): "))
             Lưu principal = new_principal, rate_bp = new_rate_bp
             In "Đã lưu: gửi {money(principal)}, lãi {rate_bp / 100:.2f}%/năm."
       - Nếu choice == "2":
             months = read_count("Số tháng: ", 1, 600, "Số tháng phải là số nguyên từ 1 đến 600")
             final_balance = balance_after(principal, rate_bp, months)
             In "Sau {months} tháng: {money(final_balance)}"
       - Nếu choice == "3":
             target = parse_money(input("Số tiền mục tiêu (đồng): "))
             needed_months = months_to_reach(principal, rate_bp, target)
             In "Cần {needed_months} tháng để đạt {money(target)}."
       - Nếu choice == "4":
             years = read_count("Số năm: ", 1, 50, "Số năm phải là số nguyên từ 1 đến 50")
             balances = yearly_table(principal, rate_bp, years)
             Duyệt từng phần tử kèm chỉ số năm (bắt đầu từ 1):
                 In "Năm {year_index}: {money(year_balance)}"
       Nếu có ValueError xảy ra ở bất kỳ bước đọc/tính toán nào:
             In "Lỗi: {error}" và quay lại menu chính (không làm dừng chương trình).
```

## 3. Ba hàm đệ quy

Quy tắc tính lãi một tháng (số nguyên, làm tròn xuống):
`monthly_interest = principal * rate_bp // 120000`

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| `balance_after(principal, rate_bp, months)` | `months <= 0`: trả về `principal` | Tính `monthly_interest = principal * rate_bp // 120000`, `next_balance = principal + monthly_interest`, sau đó gọi `balance_after(next_balance, rate_bp, months - 1)` | Tham số `months` là số nguyên không âm giảm đúng `1` sau mỗi lần gọi, nên chắc chắn chạm `0` sau đúng `months` bước (kể cả khi `rate_bp == 0` hay lãi bằng `0`). |
| `months_to_reach(principal, rate_bp, target, months=0)` | 1. `principal >= target`: trả về `months` (bao gồm cả trường hợp đã đạt ngay từ đầu -> trả `0`).<br>2. `monthly_interest <= 0`: ném `ValueError("Số dư không tăng, không bao giờ đạt mục tiêu")`.<br>3. `months >= MAX_MONTHS` (`600`): ném `ValueError("Cần hơn 600 tháng để đạt mục tiêu")`. | Tính `next_balance = principal + monthly_interest` (luôn lớn hơn hẳn `principal` ít nhất `1` đồng vì đã kiểm tra `monthly_interest > 0`), sau đó gọi `months_to_reach(next_balance, rate_bp, target, months + 1)` | - Nếu lãi một tháng bằng `0` (lãi suất `0%` hoặc số dư quá nhỏ khiến `principal * rate_bp < 120000`), hàm kiểm tra và dừng **ngay ở lần gọi hiện tại** thay vì gọi lại chính nó vô hạn.<br>- Nếu lãi dương, sau mỗi lần gọi `months` tăng đúng `1` và `principal` tăng chặt; do đó hàm chắc chắn đạt `principal >= target` hoặc chạm ngưỡng `months == 600` trong hữu hạn bước. |
| `yearly_table(principal, rate_bp, years)` | `years <= 0`: trả về danh sách rỗng `[]` | Tính số dư cuối năm hiện tại `end_of_year_balance = balance_after(principal, rate_bp, 12)`, sau đó trả về `[end_of_year_balance] + yearly_table(end_of_year_balance, rate_bp, years - 1)` | Tham số `years` giảm đúng `1` sau mỗi lần gọi nên chắc chắn chạm `0` sau đúng `years` bước; mỗi lời gọi con `balance_after(..., 12)` cũng luôn dừng sau đúng `12` bước (kể cả khi lãi bằng `0`). |

## 4. Độ sâu đệ quy và giới hạn 600 tháng

- **Số tầng gọi tối đa của `months_to_reach`:**
  - Lần gọi ban đầu có `months = 0` (tầng thứ `1`).
  - Mỗi lần chưa đạt mục tiêu và `months < 600`, hàm gọi đệ quy với `months + 1` cho đến tối đa `months = 600` (tầng thứ `601`).
  - Tại `months = 600`, nếu `principal >= target` thì trả về `600`, ngược lại ném `ValueError("Cần hơn 600 tháng để đạt mục tiêu")` mà không gọi đệ quy thêm.
  - Vậy `months_to_reach` cần **tối đa 601 tầng gọi** (1 lần gọi gốc + 600 lần gọi đệ quy).

- **Vì sao giới hạn `MAX_MONTHS = 600` giúp tránh `RecursionError`:**
  - Python quy định giới hạn độ sâu ngăn xếp lời gọi (call stack) mặc định là `1000` tầng (`sys.getrecursionlimit() == 1000`) để tránh tràn bộ nhớ ngăn xếp.
  - Nếu không có giới hạn số tháng, với lãi suất rất nhỏ (ví dụ `0,01%/năm`) và mục tiêu lớn (ví dụ gửi `1.000.000đ` muốn đạt `10.000.000.000đ`), số tháng cần thiết có thể lên đến hàng chục nghìn hoặc hàng trăm nghìn tháng, khiến độ sâu đệ quy vượt ngưỡng `1000` và chương trình bị văng lỗi `RecursionError`.
  - Việc chặn cứng ở `600` tháng (tương đương 50 năm gửi tiết kiệm — hợp lý về mặt nghiệp vụ) đảm bảo độ sâu ngăn xếp của `months_to_reach` tối đa chỉ là `601` tầng (cộng thêm vài tầng gọi từ `main()` vẫn nhỏ hơn rất nhiều so với `1000`), nên không bao giờ phát sinh `RecursionError`.
