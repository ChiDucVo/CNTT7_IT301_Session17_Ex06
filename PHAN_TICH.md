# Phân tích lỗi: gộp lịch nhiều bến

## 1. Chạy tay mã hiện tại với ba bến

Với `schedules = [mien_dong, mien_tay, an_suong]` (`len = 3`): `result` khởi tạo là `mien_dong = ['05:30', '09:15', '22:00']`, vòng lặp `range(1, 3 - 1) = range(1, 2)` chỉ chạy với `k = 1`:

| `k` | Hai list đem trộn | `result` sau vòng |
|---|---|---|
| `1` | `['05:30', '09:15', '22:00']` và `['06:00', '13:00']` (`mien_tay`) | `['05:30', '06:00', '09:15', '13:00', '22:00']` |

- **Bến không bao giờ được trộn:** bến cuối cùng **`an_suong`** (chỉ số `2`), vì `range(1, len(schedules) - 1)` dừng trước `len(schedules) - 1`.

## 2. Các giá trị k theo số bến

Với `range(1, len(schedules) - 1)`:
- `1` bến (`range(1, 0)`): không có giá trị `k` nào (`[]`).
- `2` bến (`range(1, 1)`): không có giá trị `k` nào (`[]` — bỏ sót luôn bến thứ 2!).
- `3` bến (`range(1, 2)`): `k = 1`.
- `4` bến (`range(1, 3)`): `k = 1, 2`.

## 3. Lỗi làm đổi lịch gốc

- Khi chỉ có **1 bến**, vòng `for` không chạy lần nào nên `merge_all([only])` trả về trực tiếp `result = schedules[0]` (tham chiếu tới chính list `only`, không phải bản sao). Khi bảng điện tử gọi `board.append("21:00")`, chính list `only` bị thêm `"21:00"`.
- Khi có **từ 2 bến trở lên** (trong bản đúng có gọi `merge`), hàm `merge` luôn tạo một `result = []` mới và trả về list mới đó nên không làm đổi list gốc nào trong `schedules`.

## 4. Lỗi ngày nghỉ lễ và giá trị khởi đầu đúng

- Ngày nghỉ lễ (`schedules = []`): dòng **`result = schedules[0]`** gây lỗi **`IndexError: list index out of range`** vì không thể truy cập phần tử `0` của list rỗng.
- **Giá trị khởi đầu đúng:** Khởi tạo **`result = []`** rồi duyệt qua **mọi** phần tử trong `schedules` (`for schedule in schedules: result = merge(result, schedule)`). Khi đó:
  1. `schedules = []`: vòng lặp không chạy, trả về `[]` (không `IndexError`).
  2. `schedules = [only]`: `merge([], only)` trả về một **list mới** (không dùng chung tham chiếu với `only`).
  3. Nhiều bến: trộn đầy đủ từ bến đầu đến bến cuối, không bỏ sót bến nào.

## 5. Các lần gọi merge sau khi sửa

Với ba bến `mien_dong = ['05:30', '09:15', '22:00']`, `mien_tay = ['06:00', '13:00']`, `an_suong = ['07:00', '10:30', '23:00']`:
1. `merge([], mien_dong)` → `0` phép so sánh (`left` rỗng, nối đuôi luôn) → `['05:30', '09:15', '22:00']`.
2. `merge(['05:30', '09:15', '22:00'], ['06:00', '13:00'])` → **`4` phép so sánh** (`05:30<=06:00`, `09:15<=06:00`, `09:15<=13:00`, `22:00<=13:00`) → `['05:30', '06:00', '09:15', '13:00', '22:00']`.
3. `merge(['05:30', '06:00', '09:15', '13:00', '22:00'], ['07:00', '10:30', '23:00'])` → **`7` phép so sánh** (`05:30<=07:00`, `06:00<=07:00`, `09:15<=07:00`, `09:15<=10:30`, `13:00<=10:30`, `13:00<=23:00`, `22:00<=23:00`) → `['05:30', '06:00', '07:00', '09:15', '10:30', '13:00', '22:00', '23:00']`.

## 6. Số phép so sánh của trộn lần lượt

Với `k` bến (`k >= 2`), mỗi bến `m` chuyến:
- Lần 1 (`[]` và `m` chuyến): `0` phép so sánh.
- Lần `t` (`(t - 1)m` chuyến và `m` chuyến, với `t = 2..k`): tối đa `tm - 1` phép so sánh.
- Tổng số phép so sánh nhiều nhất: `(2m - 1) + (3m - 1) + ... + (km - 1) = m(k² + k - 2)/2 - (k - 1)` (độ phức tạp `O(k² · m)`).
- Với **`k = 3, m = 50`**: `(50 × (9 + 3 - 2) / 2) - 2 = 248` phép so sánh.
- Với **`k = 30, m = 50`**: `(50 × (900 + 30 - 2) / 2) - 29 = 23.171` phép so sánh.

## 7. So với nối rồi Merge sort

- Nối mọi list thành một danh sách dài `N = k · m` rồi chạy Merge sort có độ phức tạp **`O(N log N) = O(k·m log(k·m))`**.
- **Trộn lần lượt tốt hơn** khi số bến **`k` rất nhỏ** (ví dụ `k = 2, 3`), vì tận dụng được việc các bến đã xếp sẵn nên chỉ cần trộn `O(m)` thay vì chia ra rồi trộn lại toàn bộ.
- **Nối rồi Merge sort (hoặc trộn theo cặp kiểu chia để trị `O(k·m log k)`) tốt hơn hẳn** khi **`k` lớn** (như `k = 30` hay hàng trăm bến), vì `k²` tăng nhanh hơn `k log(k·m)` rất nhiều.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `merge_all([])` (không bến) | `[]` | `[]` |
| `merge_all([["08:00", "20:00"]])` (1 bến, không đổi list gốc) | `["08:00", "20:00"]` (list mới) | `["08:00", "20:00"]` (list mới) |
| `merge_all([["06:00"], ["05:00"]])` (2 bến) | `["05:00", "06:00"]` | `["05:00", "06:00"]` |
| `merge_all([["05:00"], [], ["04:00"]])` (có bến rỗng ở giữa) | `["04:00", "05:00"]` | `["04:00", "05:00"]` |
