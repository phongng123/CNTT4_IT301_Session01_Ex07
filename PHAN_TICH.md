# Phân tích lỗi: báo cáo khách hàng chi tiêu cao

## 1. Mức trung bình tính bằng / và bằng //; hai lỗi làm KH03 bị chọn
Dùng / được 1500000 25
Dùng // được 1500000
Mã cũ sai vì dùng // và >= nên KH03 bị chọn nhầm
## 2. Số lần cộng của mã hiện tại

f(n) = n*2 ; Big-O: O(n*2)

## 3. Hai vòng lặp nối tiếp

| Vòng | Việc làm | Số lần cộng |
|---|---|---|
| 1 |Tính tổng chi tiêu |n |
| 2 |So sánh với trung bình |0 |

Big-O sau khi sửa: O(n)

## 4. Gian hàng chưa có khách
Kiểm tra danh sách rỗng trước khi chia và trả về [] và 0
## 5. Tỉ lệ tăng khi n tăng 10 lần

| | 100 khách | 1.000 khách | Tăng |
|---|---|---|---|
| Mã cũ |10000 |1000000 |100 lần |
| Mã mới |100 |1000 |10 lần |

## 6. Ước lượng với 200.000 khách
Mã cũ có 40 tỷ lần cộng
Mã mới có 200000 lần cộng
## 7. Tri ân khách chi lớn hơn 1,5 lần mức trung bình
Đổi điều kiện thành c["spent"] > 1.5 * average
Số lần cộng vẫn là n và Big O vẫn là O(n)