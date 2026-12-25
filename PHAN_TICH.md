# Phân tích và thiết kế: bảng kê bưu phẩm Viettel Post

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem các bưu cục | Không có | `<i>. <Tên bưu cục>: <số lượng> bưu phẩm` | Bưu cục rỗng in `0 bưu phẩm` |
| 2. Nhận bưu phẩm | `office_text: str`, `code: str`, `time_text: str` | `Đã nhận <MÃ> tại bưu cục <Tên>` | Kiểm tra đúng thứ tự: `Lỗi: Bưu cục phải từ 1 đến <k>` → `Lỗi: Mã bưu phẩm phải có dạng VP và 4 chữ số` → `Lỗi: Mã bưu phẩm đã có: <MÃ>` → `Lỗi: Giờ phải có dạng HH:MM từ 06:00 đến 21:00` → `Lỗi: Giờ nhận không được sớm hơn bưu phẩm cuối của bưu cục (<giờ>)` |
| 3. Xem bảng kê chung | Không có | Danh sách đã trộn + `Tổng <n> bưu phẩm, <c> phép so sánh` | Không bưu cục / toàn rỗng: `Tổng 0 bưu phẩm, 0 phép so sánh`; không sửa dữ liệu gốc |
| 4. Xem trong khung giờ | `start_text: str`, `end_text: str` | Danh sách bưu phẩm có giờ trong `[start, end]` | `Lỗi: Giờ phải có dạng HH:MM từ 06:00 đến 21:00`; `Lỗi: Giờ bắt đầu không được muộn hơn giờ kết thúc`; rỗng: `Không có bưu phẩm trong khung giờ này` |
| 5. Thoát | Không có | `Tạm biệt!` | Thoát vòng lặp menu bình thường |

## 2. Luồng chương trình

1. Khởi tạo `offices = make_offices()`.
2. Lặp vô hạn:
   - In menu 1–5 (`show_menu()`).
   - Đọc `choice = input("Chọn chức năng (1-5): ").strip()`.
   - Bọc xử lý trong `try ... except ValueError`:
     - `1`: duyệt `offices`, in số bưu phẩm của từng bưu cục.
     - `2`: nhập số bưu cục, mã, giờ; gọi `add_parcel` và in xác nhận.
     - `3`: gọi `merge_all(offices)`, in bằng `show_rows` và dòng tổng kết.
     - `4`: nhập `start`, `end`; gọi `in_window`; nếu rỗng in `Không có bưu phẩm trong khung giờ này`, ngược lại in `show_rows`.
     - `5`: in `Tạm biệt!` và `return`.
     - Khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`.
   - Khi bắt `ValueError`, in `Lỗi: <thông báo>` và quay lại menu.

## 3. Trộn lần lượt: giải thuật, lưu đồ, chạy tay

- **Các bước `merge_all(offices)`**:
  - **B1**: Khởi tạo `result = []`, `total_comparisons = 0`.
  - **B2**: Với mỗi `(_, parcels)` trong `offices`:
    - Gọi `result, count = merge_two(result, parcels)`.
    - Cộng `total_comparisons += count`.
  - **B3**: Trả về `(result, total_comparisons)`.

```mermaid
flowchart TD
    S(["Bắt đầu merge_all(offices)"]) --> INIT["result = [], total = 0"]
    INIT --> LOOP{"Còn bưu cục chưa trộn?"}
    LOOP -- Không --> RET(["Trả (result, total)"])
    LOOP -- Có --> M["result, c = merge_two(result, parcels)"]
    M --> ADD["total += c"] --> LOOP
```

- **Chạy tay trên dữ liệu mẫu**:
  - Bưu cục 1 (`Cầu Giấy`): `[("07:10", "VP1001"), ("08:40", "VP1004"), ("10:05", "VP1007")]`
  - Bưu cục 2 (`Hà Đông`): `[("07:10", "VP1002"), ("09:00", "VP1005")]`
  - Bưu cục 3 (`Long Biên`): `[("06:55", "VP1003"), ("08:40", "VP1006"), ("11:30", "VP1008")]`

| Lần trộn | Bưu cục | Kết quả sau trộn (mã) | Phép so sánh lần này | Tổng phép so sánh |
|---|---|---|---:|---:|
| 1 | Cầu Giấy | `VP1001, VP1004, VP1007` | 0 | 0 |
| 2 | Hà Đông | `VP1001, VP1002, VP1004, VP1005, VP1007` | 4 | 4 |
| 3 | Long Biên | `VP1003, VP1001, VP1002, VP1004, VP1006, VP1005, VP1007, VP1008` | 7 | 11 |

## 4. Quy định cùng giờ

Trong `merge_two(left, right)`, điều kiện `left[i][0] <= right[j][0]` luôn ưu tiên phần tử của `left` khi bằng nhau. Vì `merge_all` trộn lần lượt từng bưu cục từ đầu đến cuối danh sách (`result` luôn chứa các bưu cục đứng trước, còn `right` là bưu cục đang xét), nên mọi bưu phẩm cùng giờ của bưu cục đứng trước luôn nằm bên `left` và được đặt trước bưu phẩm của bưu cục đứng sau.

## 5. Chi phí khi có k bưu cục

- Khi có `k` bưu cục, mỗi bưu cục có `m` bưu phẩm, kích thước `result` sau `t` lần trộn là $t \cdot m$. Số phần tử được chép qua các lần trộn lần lượt là:
  $$m + 2m + 3m + \dots + km = \frac{k(k + 1)}{2}m \approx \frac{k^2 \cdot m}{2}$$
- **Cách trộn khác tốn ít hơn**: Dùng **trộn theo cặp chia để trị (k-way merge kiểu cây nhị phân)** — trộn cặp bưu cục kề nhau từng tầng (tầng 1 trộn `k/2` cặp kích thước `m`, tầng 2 trộn `k/4` cặp kích thước `2m`, ...) để giữ nguyên thứ tự bưu cục cùng giờ mà tổng số lần chép giảm từ $O(k^2 m)$ xuống còn $O(k m \log k)$ (hoặc dùng `heapq` k-way merge với khóa `(giờ, chỉ_số_bưu_cục, chỉ_số_phần_tử)`).
