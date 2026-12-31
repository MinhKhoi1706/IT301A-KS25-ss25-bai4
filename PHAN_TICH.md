# Phân tích lỗi: công cụ đọc tỉ lệ khi n gấp đôi

## 1. Tính tay `ratios` của bảng quét tuần tự

`scan = [(1000, 0.020), (2000, 0.041), (4000, 0.080), (8000, 0.163)]`.

| Dòng | Mã hiện tại (phép chia, kết quả) | Theo đặc tả (phép chia, kết quả) |
|---|---|---|
| `2.000` | `0.041 / 0.020 = 2.05` (làm tròn `2.0`) | `0.041 / 0.020 = 2.05` (làm tròn `2.0`) |
| `4.000` | `0.080 / 0.020 = 4.00` (sai mẫu số) | `0.080 / 0.041 = 1.95` (làm tròn `2.0`) |
| `8.000` | `0.163 / 0.020 = 8.15` (làm tròn `8.2`, sai mẫu số) | `0.163 / 0.080 = 2.04` (làm tròn `2.0`) |

Dòng **`4.000`** và **`8.000`** chia sai vì đều lấy mẫu số là `rows[0][1]` (`0.020`) thay vì dòng ngay trước `rows[k - 1][1]`.

## 2. Vì sao tỉ lệ tăng dần `2, 4, 8`

- Với hàm $O(n)$, thời gian chạy xấp xỉ $T(n) \approx c \cdot n$. Khi kích thước dữ liệu lần lượt là `1.000, 2.000, 4.000, 8.000`, thời gian chạy cũng tăng gấp `2, 4, 8` lần **so với dòng đầu tiên (`1.000`)**.
- Do mã hiện tại chia `rows[k][1] / rows[0][1]`, nó thực chất đang so:
  - `2.000` với `1.000` (gấp `2` lần $n$ $\rightarrow$ tỉ lệ `~2`),
  - `4.000` với `1.000` (gấp `4` lần $n$ $\rightarrow$ tỉ lệ `~4`),
  - `8.000` với `1.000` (gấp `8` lần $n$ $\rightarrow$ tỉ lệ `~8`).
- Trong khi đặc tả yêu cầu so mỗi dòng với dòng **ngay trước** (khi $n$ gấp đôi) để ra `[2.0, 2.0, 2.0]`.

## 3. Lỗi thứ tự hai ngưỡng trong `guess`

Chạy tay `guess(1.0)` trên mã hiện tại:
- Câu lệnh `if` được xét trước là **`if ratio < 3:`**. Vì `1.0 < 3` là **`True`**, hàm lập tức trả về **`"O(n) hoặc O(n log n)"`**.
- **Vì sao nhánh `if ratio < 1.5:` không bao giờ được chạy tới:** Mọi số nhỏ hơn `1.5` đều đương nhiên nhỏ hơn `3`, nên đã bị nhánh `if ratio < 3:` bắt trước và thoát hàm. Nhánh `ratio < 1.5` trở thành mã chết (*dead code*).
- **Cách sửa:** Đặt `if ratio < 1.5:` **lên trước** `if ratio < 3:`.

## 4. Bảng một dòng

- Với bảng chỉ có 1 dòng (`[(1000, 0.5)]`), `ratios(rows)` trả về list rỗng `[]` (vì `range(1, 1)` rỗng).
- Trong `verdict`, biểu thức **`values[-1]`** truy cập phần tử cuối của list rỗng `[]`, gây lỗi **`IndexError: list index out of range`**.
- **Sau khi sửa:** Kiểm tra `if not values: return "chưa đủ số đo (cần ít nhất 2 kích thước)"`.

## 5. Bảng so từng cặp

- **Sau khi sửa `ratios`, kết luận có đổi không?** **Không**, vẫn kết luận là **`O(n²)`** (tỉ lệ đổi từ `[4.0, 16.4, 66.1]` về đúng `[4.0, 4.1, 4.0]`).
- **Vì sao lỗi `ratios` không lộ ra ở dòng kết luận:** Với hàm $O(n^2)$, chia cho dòng đầu làm các tỉ lệ phình lên thành `4, 16, 64`. Tỉ lệ cuối cùng (`66.1`) vẫn $\ge 3$, nên `guess(66.1)` vẫn trả về `"O(n²)"` — vô tình che khuất lỗi chia sai mẫu số.

## 6. Vì sao nhận định theo tỉ lệ cuối

- Ở kích thước $n$ nhỏ, thời gian chạy rất ngắn nên dễ bị nhiễu bởi chi phí khởi tạo, bộ nhớ đệm CPU hoặc dao động của hệ điều hành. Ở kích thước lớn nhất (tỉ lệ cuối), nhiễu nhỏ đi nên tỉ lệ phản ánh chính xác bậc tăng trưởng thực sự của thuật toán.
- **Ví dụ bảng cho hai kết luận khác nhau giữa tỉ lệ đầu và cuối:** `[(1, 1.0), (2, 4.4), (4, 8.6)]`:
  - Tỉ lệ đầu: `4.4 / 1.0 = 4.4` $\rightarrow$ đoán nhầm là **`O(n²)`**.
  - Tỉ lệ cuối: `8.6 / 4.4 = 1.95` (làm tròn `2.0`) $\rightarrow$ nhận định đúng là **`O(n) hoặc O(n log n)`**.

## 7. Bộ dữ liệu thử

| Trường hợp | Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|---|
| Bảng rỗng | `verdict([])` | `"chưa đủ số đo (cần ít nhất 2 kích thước)"` | Đạt như mong đợi |
| Bảng một dòng | `verdict([(1000, 0.5)])` | `"chưa đủ số đo (cần ít nhất 2 kích thước)"` | Đạt như mong đợi |
| Tỉ lệ đúng bằng `1.5` | `guess(1.5)` | `"O(n) hoặc O(n log n)"` | `"O(n) hoặc O(n log n)"` |
| Tỉ lệ đúng bằng `3.0` | `guess(3.0)` | `"O(n²)"` | `"O(n²)"` |
| Tỉ lệ nhỏ hơn `1` | `guess(0.7)` | `"O(1) hoặc O(log n)"` | `"O(1) hoặc O(log n)"` |
