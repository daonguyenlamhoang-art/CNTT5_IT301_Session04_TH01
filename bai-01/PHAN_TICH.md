# Phân tích và thiết kế: thẻ thành viên Highlands

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem lịch sử và điểm | Chọn 1 (str) | In từng hóa đơn đánh số từ 1, cuối cùng in Điểm: <p> - Hạng: <hạng> | Lịch sử rỗng in Chưa có hóa đơn nào. Hóa đơn dưới 10.000đ được 0 điểm, đúng 10.000đ được 1 điểm |
| 2. Thêm hóa đơn | Chọn 2 (str), số tiền hóa đơn (str) | Thêm vào cuối lịch sử, in Đã thêm hóa đơn <tiền>. Điểm mới: <p>. | Số tiền ngoài 1.000 đến 5.000.000 hoặc không phải số nguyên báo Lỗi: Số tiền phải là số nguyên từ 1.000 đến 5.000.000, lịch sử giữ nguyên |
| 3. Đếm hóa đơn lớn | Chọn 3 (str), ngưỡng đồng (str) | In Có <k> hóa đơn từ <ngưỡng> trở lên. (bằng ngưỡng cũng tính) | Lịch sử rỗng đếm ra 0. Ngưỡng không phải số nguyên dương báo Lỗi: Ngưỡng phải là số nguyên dương |
| 4. Hóa đơn lớn nhất | Chọn 4 (str) | In Hóa đơn lớn nhất: <tiền> | Lịch sử rỗng in Chưa có hóa đơn nào. (hàm largest trả None) |
| 5. Thoát / Menu | Chọn 1 đến 5 (str) | Chọn 5 in Cảm ơn quý khách. Hẹn gặp lại! rồi dừng | Nhập sai ngoài 1-5 báo Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5. rồi hỏi lại |

## 2. Luồng chương trình

Khởi tạo lịch sử hóa đơn mẫu bằng make_bills(). Sau đó lặp vô hạn while True:
- Hiện menu chính bằng show_menu() và cho người dùng nhập lựa chọn 1 đến 5.
- Chọn 1: gọi show_history(bills). Nếu rỗng thì báo chưa có hóa đơn, ngược lại in từng hóa đơn kèm số thứ tự, tính tổng điểm bằng total_points và hạng thẻ bằng tier.
- Chọn 2: hỏi số tiền, gọi add_bill(bills, amount_text). Nếu đúng thì in hóa đơn vừa thêm và điểm mới; nếu sai bắt ValueError in Lỗi: kèm thông báo.
- Chọn 3: gọi count_menu(bills), kiểm tra ngưỡng là số nguyên dương, nếu sai báo lỗi, nếu đúng gọi count_big và in kết quả.
- Chọn 4: gọi largest(bills), nếu ra None thì báo chưa có hóa đơn, ngược lại in số tiền hóa đơn lớn nhất.
- Chọn 5: in lời tạm biệt rồi break thoát vòng lặp.
- Chọn khác 1-5: báo lựa chọn không hợp lệ rồi quay lại menu.

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| total_points | bills rỗng ([]) thì trả về 0 | Lấy điểm hóa đơn đầu bills[0] // 10000 cộng với total_points(bills[1:]) | Mỗi lần gọi list bills[1:] ngắn đi 1 phần tử nên cuối cùng chắc chắn về list rỗng |
| count_big | bills rỗng ([]) thì trả về 0 | Kiểm tra hóa đơn đầu: nếu bills[0] >= threshold thì tính là 1, không thì 0, rồi cộng với count_big(bills[1:], threshold) | Mỗi lần gọi bills[1:] giảm 1 phần tử nên chắc chắn về list rỗng |
| largest | bills rỗng trả None; bills có 1 phần tử trả bills[0] | Gọi rest_largest = largest(bills[1:]), sau đó so sánh bills[0] với rest_largest để trả số lớn hơn | Với list có từ 1 phần tử trở lên, mỗi lần gọi bills[1:] bớt 1 phần tử nên chắc chắn giảm về độ dài 1 |

Chuỗi lời gọi của total_points([45000, 120000, 59000]):

```text
total_points([45000, 120000, 59000])
  = 45000 // 10000 + total_points([120000, 59000])
  = 4 + (120000 // 10000 + total_points([59000]))
  = 4 + (12 + (59000 // 10000 + total_points([])))
  = 4 + (12 + (5 + 0))
  = 4 + (12 + 5)
  = 4 + 17
  = 21
```

## 4. Hội viên có 5.000 hóa đơn

Nếu một hội viên có 5.000 hóa đơn, các hàm đệ quy này sẽ bị lỗi RecursionError (vượt quá độ sâu đệ quy tối đa).

Lý do là mỗi lần gọi đệ quy hàm chỉ xử lý 1 phần tử đầu rồi gọi tiếp cho phần còn lại bills[1:], nên với 5.000 hóa đơn hàm phải gọi lồng nhau tới khoảng 5.000 tầng. Trong khi đó Python mặc định chỉ cho phép độ sâu đệ quy tối đa khoảng 1.000 tầng để tránh tràn ngăn xếp (call stack). Ngoài ra việc cắt lát bills[1:] ở mỗi tầng còn tạo ra hàng nghìn list phụ, tốn thêm rất nhiều bộ nhớ và thời gian (O(n^2)).
