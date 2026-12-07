# Phân tích lỗi: chia lô đơn hàng cho kho

## 1. Kiểu dữ liệu của batch / 2; biểu thức chia đôi làm tròn lên

phép batch / 2 cho kiểu dữ liệu số thực
biểu thức chia đôi làm tròn lên chỉ dùng số nguyên là: (batch + 1) // 2
kiểm tra với 625 đơn: (625 + 1) // 2 = 626 // 2 = 313. Nửa lớn có 313 đơn, nửa còn lại có 312 đơn (313 + 312 = 625), là số nguyên và không bị mất đơn nào

## 2. Chạy tay 1.000 đơn, sức chứa 500

| Lượt | batch trước | Điều kiện batch >= capacity | batch sau |
| ---- | ----------- | --------------------------- | --------- |
| 1    | 1000        | True                        | 500.0     |
| 2    | 500.0       | True                        | 250.0     |

Cách sửa điều kiện:
while batch > capacity

## 3. Vì sao capacity = 0 làm vòng lặp không dừng

dùng / với batch >= 0: chia đôi mãi số vẫn luôn >= 0 nên điều kiện không bao giờ sai.
dùng batch // 2 với batch >= 0: khi giảm về 0 thì 0 >= 0 vẫn đúng nên lặp mãi.
dùng (batch + 1) // 2 với batch > 0: khi giảm về 1 thì (1 + 1) // 2 vẫn bằng 1, mà 1 > 0 luôn đúng nên kẹt mãi ở 1.
vidu chạy với n_orders = 100, capacity = 0:
| Lượt | batch |
| ---- | ----- |
| 1 | 50.0 |
| 2 | 25.0 |
Kiểm tra cần thêm trước vòng lặp: nếu capacity <= 0 thì trả về None

## 4. Số lần chia đôi theo n

| n         | Số lần chia |
| --------- | ----------- |
| 1.000     | 1           |
| 10.000    | 5           |
| 100.000   | 8           |
| 1.000.000 | 11          |

khi n tăng gấp 10 lần, số lần chia tăng thêm khoảng 3 đến 4 lần (từ 1.000 lên 10.000 tăng 4 lần, các mức sau tăng 3 lần).

## 5. Vì sao là O(log n)

vì sau mỗi vòng lặp, số đơn batch giảm đi một nửa chứ không giảm từng đơn vị một
tài liệu không cần ghi cơ số của log vì các logarit khác cơ số chỉ khác nhau một hằng số nhân, mà trong Big-O thì hằng số nhân được bỏ qua nên viết chung là O(log n)

## 6. Ước lượng với 8.000.000 đơn

vì 1.000.000 đơn cần 11 lần chia, ước lượng 8.000.000 đơn cần 11 + 3 = 14 lần chia
