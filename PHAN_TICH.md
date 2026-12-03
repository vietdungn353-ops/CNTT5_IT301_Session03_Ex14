# Phân tích và thiết kế: mã xác thực theo bộ đếm

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `otp_value_v1(seed, counter, mod)` | `seed, counter, mod` (`int`) | `int`: `(seed^counter) % mod` | `counter == 0`: `1 % mod` (ra `1`, hoặc `0` nếu `mod == 1`); `mod == 1`: `0`; `seed > mod`: giữ `% mod` từ đầu nên vẫn đúng |
| `otp_value_v2(seed, counter, mod)` | `seed, counter, mod` (`int`) | `int`: `(seed^counter) % mod` | Giống hệt `otp_value_v1`; hỗ trợ `counter` lên tới `10^9` không bị `RecursionError` |
| `otp_message(seed, counter, mod)` | `seed, counter, mod` (`int`) | `"Mã xác thực lần <counter>: <6 chữ số>"` | `counter < 0`: `"Bộ đếm không hợp lệ."`; `mod < 1` hoặc `mod > 1000000`: `"Cấu hình thiết bị không hợp lệ."` |

## 2. Giải pháp 1

Ý tưởng: Dùng vòng lặp `for` chạy `counter` lần, bắt đầu từ `result = 1 % mod`, mỗi bước nhân thêm `seed % mod` rồi lấy phần dư `% mod`. Nhờ lấy dư liên tục nên số trung gian không bao giờ vượt quá `mod * mod`.

Minh họa trên ví dụ ở mục 1 (`seed = 7, counter = 3, mod = 1000000`):
`result = 1` -> vòng 1: `(1 * 7) % 1000000 = 7` -> vòng 2: `(7 * 7) % 1000000 = 49` -> vòng 3: `(49 * 7) % 1000000 = 343` -> in `000343`.

Mã giả:
```text
Hàm otp_value_v1(seed, counter, mod):
    result = 1 % mod
    base = seed % mod
    Lặp counter lần:
        result = (result * base) % mod
    Trả về result
```

Ba câu hỏi kiểm tra (nếu là đệ quy); độ sâu call stack lớn nhất: Giải pháp 1 dùng vòng lặp (không đệ quy), chỉ gọi 1 lần hàm chính nên không tốn call stack (`O(1)`).

## 3. Giải pháp 2

Ý tưởng: Dùng đệ quy chia đôi (*lũy thừa nhanh*): tính `half = otp_value_v2(seed, counter // 2, mod)` rồi bình phương `(half * half) % mod`. Nếu `counter` lẻ thì nhân thêm `seed % mod` và lấy dư `% mod`. Mỗi bước `counter` giảm đi một nửa nên dù `counter = 1 tỷ` cũng chỉ tốn khoảng 31 bước.

Minh họa trên ví dụ ở mục 1 (`seed = 7, counter = 3, mod = 1000000`):
`f(3)` gọi `f(1)` gọi `f(0) = 1`; quay lên `f(1) = (1 * 1 * 7) % 1000000 = 7`; quay lên `f(3) = (7 * 7 * 7) % 1000000 = 343`.

Mã giả:
```text
Hàm otp_value_v2(seed, counter, mod):
    Nếu counter == 0: trả về 1 % mod
    half = otp_value_v2(seed, counter // 2, mod)
    result = (half * half) % mod
    Nếu counter lẻ: result = (result * (seed % mod)) % mod
    Trả về result
```

Ba câu hỏi kiểm tra (nếu là đệ quy); độ sâu call stack lớn nhất:
1. **Trường hợp cơ sở:** `counter == 0` -> trả về `1 % mod`.
2. **Cách ghép kết quả:** lấy `half = f(counter // 2)`, bình phương `(half * half) % mod` (và nhân thêm `seed % mod` nếu `counter` lẻ).
3. **Tiến về cơ sở:** ở mỗi lời gọi đệ quy, `counter // 2` giảm ít nhất một nửa và luôn tiến về `0` với mọi `counter >= 0`.
- **Độ sâu call stack lớn nhất:** `⌊log2(counter)⌋ + 1` (với `counter = 10^9`, độ sâu tối đa là `31`).

## 4. Đo thời gian và số lời gọi

| Kích thước | Giải pháp 1 (giây) | Giải pháp 2 (giây) | Số lời gọi GP1 | Số lời gọi GP2 |
|---|---|---|---|---|
| 100 | 0.000004 | 0.000001 | 1 (vòng lặp) | 8 |
| 200 | 0.000007 | 0.000001 | 1 (vòng lặp) | 9 |
| 400 | 0.000015 | 0.000001 | 1 (vòng lặp) | 10 |
| 800 | 0.000032 | 0.000001 | 1 (vòng lặp) | 11 |
| 10⁶ | không chạy (rất chậm) | 0.000003 | — | 21 |
| 10⁹ | không chạy (quá giờ) | 0.000004 | — | 31 |

Phiên bản Python và máy đo: Python 3.14.5, Windows (đo bằng `timeit`, trung bình 1 lần gọi).

## 5. So sánh

| Tiêu chí | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| Thời gian (Big-O) | `O(counter)` | `O(log(counter))` |
| Bộ nhớ phụ, kể cả call stack (Big-O) | `O(1)` | `O(log(counter))` (tối đa 31 khung với 1 tỷ) |
| Kết quả đo | Tăng tuyến tính (`0.000004s` -> `0.000032s` khi gấp 8); không chạy nổi `10^9` | Gần như tức thì (`0.000004s` kể cả với `10^9`) |
| Dễ đọc, dễ bảo trì | Rất dễ đọc (1 vòng `for`) | Ngắn gọn, dễ hiểu sau khi nắm đệ quy chia đôi |
| Phù hợp với bối cảnh | Không phù hợp (`counter` tới 1 tỷ sẽ treo thiết bị) | Rất phù hợp (tính trong vài micro giây, không bao giờ tràn stack) |

Giải pháp được chọn và lý do: Chọn **Giải pháp 2 (`otp_value_v2`)** cho `otp_message` vì chỉ mất `O(log(counter))` thời gian (`~0.000004s` và chỉ sâu `31` tầng stack ngay cả khi `counter = 10^9`), đáp ứng yêu cầu tính ngay trên thiết bị yếu dưới 2 giây.

## 6. Chạy tay

Chạy tay `seed = 3, counter = 13, mod = 1000`:

| Lời gọi / vòng | Giải pháp 1 | Giải pháp 2 |
|---|---|---|
| 1 | `i=1`: `res = 1*3 = 3` | Gọi `f(13)` -> chờ `f(6)` |
| 2 | `i=2`: `res = 3*3 = 9` | Gọi `f(6)` -> chờ `f(3)` |
| 3 | `i=3`: `res = 9*3 = 27` | Gọi `f(3)` -> chờ `f(1)` |
| 4 | `i=4`: `res = 27*3 = 81` | Gọi `f(1)` -> chờ `f(0)` |
| 5 | `i=5`: `res = 81*3 = 243` | Cơ sở `f(0)` trả về `1` |
| 6 | `i=6`: `res = 243*3 = 729` | Quay lên `f(1)`: `1*1*3 = 3` (2 nhân) |
| 7 | `i=7`: `res = 729*3 % 1000 = 187` | Quay lên `f(3)`: `3*3*3 = 27` (2 nhân) |
| 8 | `i=8`: `res = 187*3 = 561` | Quay lên `f(6)`: `27*27 = 729` (1 nhân) |
| 9–13 | `i=9..13`: `683 -> 49 -> 147 -> 441 -> 323` | Quay lên `f(13)`: `729*729 % 1000 = 441`, `441*3 % 1000 = 323` (2 nhân) |

Tổng số phép nhân: giải pháp 1 `13` phép nhân, giải pháp 2 `7` phép nhân.
