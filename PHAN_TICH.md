# Phân tích và thiết kế: giảm giá hàng loạt

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về / báo lỗi trong các bẫy |
|---|---|---|---|
| `discounted_price(price, percent)` | price: int, percent: int| int| ValueError("Phần trăm giảm phải từ 1 đến 90.")|
| `apply_discount_in_place(prices, percent)` | prices: list[int], percent: int| None| prices: [] or None, percent ngoài 1 -> 90 báo ValueError|
| `discounted_copy(prices, percent)` | prices: list[int], percent: int| list[int]| prices = [] -> [], percent ngoài 1 -> 90 -> ValueError|
| `total_after_discount(prices, percent)` | prices: list[int]| int| prices = [] -> [], percent ngoài 1 -> 90 -> ValueError|

## 2. Công thức làm tròn xuống đến nghìn đồng

Công thức: 
raw = price * (100 - percent) // 100
rounded = (raw // 1000) * 1000
result = max(rounded, 1000) 

| Giá gốc | Giảm 15% | Sau làm tròn |
|---|---|---|
| 259.000 | 220.150| 220.000|
| 99.000 | 84.150| 84.000|
| 1.500 | 1.275| 1.000|

## 3. Hình các list trong bộ nhớ sau mỗi hàm
- apply_discount_in_place(prices, 15) — 1 list (sửa tại chỗ, trả về None):
   prices  -> [220000, 84000, 1266000, 1000]

- preview = discounted_copy(prices, 15) — 2 list (độc lập):
   prices  -> [259000, 99000, 1490000, 1500]
   preview -> [220000, 84000, 1266000, 1000]

- total = total_after_discount(prices, 15) — 1 list (không tạo list mới):
   prices  -> [259000, 99000, 1490000, 1500]
   total   -> 1571000 (int)

## 4. Độ phức tạp

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `discounted_price` | O(1)| O(1)|
| `apply_discount_in_place` | O(n)| O(n)|
| `discounted_copy` | O(n)| O(n)|
| `total_after_discount` | O(n)| O(1)|

Vì sao màn hình "Áp dụng" không dùng discounted_copy rồi gán đè:
- Dùng discounted_copy tọa thêm list mới 200.000 phần tử tốn O(n) bộ nhớ phụ làm tốn gấp đôi Ram so với sửa tại chỗ (O(1))

