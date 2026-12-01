# Phân tích lỗi phân trang

## 1. Công thức số trang

| Số đơn | n_orders // size | Số trang đúng |
|---|---|---|
| 6 | (6 + 3 - 1) // 3 | 2 |
| 7 | (7 + 3 - 1) // 3 | 3 |
| 0 | (0 + 3 - 1) // 3 | 0 |

Công thức làm tròn lên: (n_orders + size - 1) // size

## 2. start của trang 1 và công thức đúng

Với trang 1 mã hiện tại tính start = page * size = 1 * 3 = 3 mà đơn mới nhất ở vị trí newest_first index là 0 => start ở vị trí 3 làm trang 1 skip 3 đơn mới nhất

Sửa công thức thành: newest_first = len(orders) - 1 - (page - 1) * size

## 3. Vì sao trang 0 hiện đơn; điều kiện cần kiểm tra

Trong mã cũ, `page = 0` cho `start = 0`, nên lát cắt trả về ba đơn đầu của `newest_first`. Trước khi lấy đơn, phải kiểm tra `1 <= page <= total_pages(len(orders), size)`; nếu không hợp lệ thì trả về danh sách rỗng.

Trang mã cũ nếu page = 0 thì start cũng là 0, nên nếu dùng code cũ thì sẽ cắt trả về ba đơn đầu của newest_first. Thêm điều kiện số trang không được <= 1 và >= hàm tổng số trang, nếu không hợp lệ thì trả về list rỗng ("[]")

## 4. Bộ nhớ phụ của orders[::-1]

Lát cắt orders[::-1] tạo thêm 50k phần tử với khách có 50.000 đơn
Bộ nhớ phụ của `get_page` hiện tại là O(n)

## 5. Vị trí đơn mới nhất của trang page; chạy tay trang 2

Với 7 đơn, `size = 3`, trang 2:
Ví dụ vs 7 đơn, mỗi trang hiển thị 3 đơn, ở trang 2:
newest_index = 7 - 1 - (2 - 1) * 3 = 3

| Lượt | i | Đơn thêm vào kết quả |
|---|---|---|
| 1 | 3 | DH8004 |
| 2 | 2 | DH8003 |
| 3 | 1 | DH8002 |

## 6. Bảng độ phức tạp

| | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Trước khi sửa | O(n) | O(n) |
| Sau khi sửa | O(size) | O(size) |

n là tổng số đơn
size là số đơn tối đa trên một trang 
Bộ nhớ phụ tính cả list kết quả trả về