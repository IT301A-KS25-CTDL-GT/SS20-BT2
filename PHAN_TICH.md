# Phân tích lỗi: đối soát hai khoản đặt cọc

## 1. Chạy tay mã hiện tại (khoản chuyển 700)

| j | amounts[j] | seen lúc tra | need | Có trong seen? |
|---|---|---|---|---|
| 0 | 900 | `[900]` | -200 | Không |
| 1 | 350 | `[900, 350]` | 350 | Có (trả `(1, 1)`, steps = 2) |

## 2. Lỗi ghép một đơn với chính nó

- **Dòng gây lỗi:** `seen.append(amounts[j])` đứng **trước** `if need in seen:`.
- **Trái với giải thuật:** Trái nguyên tắc **tra trước, ghi sau** (và **B4/B5** của giải thuật: phải kiểm tra `need` trong `seen` trước rồi mới ghi khoản hiện tại).
- **Vì sao khoản 1500 và 1600 không lộ ra lỗi này:**
  - Với `1500`: ở `j = 0, 1, 2`, `need` lần lượt là `600`, `1150`, `250` không có trong `seen`; tới `j = 3` (`600`), `need = 900` đã có sẵn ở chỉ số `0` từ trước nên khớp đúng `(0, 3)`.
  - Với `1600`: ở `j = 0, 1`, `need` là `700`, `1250` chưa có; tới `j = 2` (`1250`), `need = 350` đã có sẵn ở chỉ số `1` nên khớp đúng `(1, 2)`.

## 3. Vì sao một vòng lặp mà vẫn O(n²)

- Với sổ `60.000` đơn không có cặp nào khớp, `seen` tăng dần độ dài từ `1` đến `60.000`. Mỗi lần `need in seen` trên `list` phải quét tuyến tính tối đa `j + 1` phần tử, tổng số phép so sánh vào khoảng:
  $$\frac{60000 \times 60001}{2} \approx 1{,}8 \times 10^9 \text{ phép so sánh}$$
- Dù chỉ có một vòng `for`, chi phí bên trong vòng lặp không phải $O(1)$ mà là $O(n)$ (do `in` và `.index()` trên `list`), nên tổng độ phức tạp thời gian là $O(n^2)$.

## 4. Ghi gì vào từ điển

- Phải lưu ánh xạ `seen[amounts[j]] = j` (số tiền → vị trí đầu tiên/đã gặp), không chỉ lưu số tiền, vì khi tìm thấy `need in seen` hàm cần trả về cặp chỉ số `(seen[need], j)` để `report()` in đúng số đơn và số tiền.
- Giữ chỉ số đầu tiên (`if amounts[j] not in seen: seen[amounts[j]] = j`) đảm bảo nếu có nhiều đơn cùng số tiền, cặp trả về vẫn là cặp sớm nhất theo thứ tự sổ (khớp kịch bản `1` và `4` cho `700`).

## 5. Chạy tay sau khi sửa (khoản chuyển 700)

- `j = 0` (`900`): `steps = 1`, `need = -200` (không có) -> `seen = {900: 0}`.
- `j = 1` (`350`): `steps = 2`, `need = 350` (không có) -> `seen = {900: 0, 350: 1}`.
- `j = 2` (`1250`): `steps = 3`, `need = -550` (không có) -> `seen = {900: 0, 350: 1, 1250: 2}`.
- `j = 3` (`600`): `steps = 4`, `need = 100` (không có) -> `seen = {900: 0, 350: 1, 1250: 2, 600: 3}`.
- `j = 4` (`350`): `steps = 5`, `need = 350` (**có** trong `seen` với giá trị `1`) -> dừng ở **`j = 4`**, trả về **`((1, 4), 5)`**.

## 6. Sổ có nhiều đơn cùng số tiền

- Với `[900, 350, 1250, 600, 350, 800]`, khi `j = 4`, `seen[350]` đang là **`1`**.
- Nếu sổ có **ba đơn cùng `350`** (ví dụ ở vị trí `1, 4, 6`) và `transfer = 700`, hàm dừng ở `j = 4` và trả về cặp **`(1, 4)`** (hai đơn `350` đầu tiên).

## 7. Độ phức tạp, so với hai con trỏ

- **Thời gian:** $O(n)$ trung bình (mỗi lần tra/ghi `dict` trung bình $O(1)$).
- **Bộ nhớ phụ:** $O(n)$ trong trường hợp xấu nhất (từ điển `seen` lưu tối đa $n$ khóa).
- **Vì sao không xếp sổ rồi dùng hai con trỏ:** Sắp xếp `amounts` sẽ làm đổi chỉ số gốc của từng đơn trong sổ đặt cọc, làm sai lệch vị trí `(i, j)` mà kế toán cần để đánh dấu đã thu.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `([], 1500)` | `(None, 0)` | `(None, 0)` |
| `([900], 1800)` | `(None, 1)` | `(None, 1)` |
| `([350, 350], 700)` | `((0, 1), 2)` | `((0, 1), 2)` |
| `([900], 1800)` (khoản chuyển bằng 2 lần đơn duy nhất) | `(None, 1)` | `(None, 1)` |
| `([900, 350, 1250, 600, 350, 800], 9999)` | `(None, 6)` | `(None, 6)` |