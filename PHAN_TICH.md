# Phân tích và thiết kế: đơn giao trong ngày GHTK

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 | không cần nhập| in ra toàn bộ danh sách| nếu không có đơn thì hiển thị không có đơn, tiền thu là 0đ|
| 2 | mã(str), người nhận(str), quận(str), tiền(int)| thêm đơn vào cuối danh sách| mã trống, trùng, tiền âm, người nhân trống, quận trống|
| 3 | mã đơn(str)| hiển thị ra đơn có mã nhập trương ứng và số lần so sánh| mã trống, hoặc không có thì báo không có đơn với mã...|
| 4 | tên quận(str)| in hết các đơn có phân quận vừa nhập| nếu không có đơn thì in số lượn bằng 0|
| Menu | nhập các chức năng từ 1-4| thực hiện các chương trình 1-4| nếu nhập sai, bỏ trống thì báo sai và cho chọn lại|

## 2. Luồng chương trình
1.khởi tạo danh sách
2.hiển thị danh sách gồm 4 chức năng
3.nhận lựa chọn của người dùng
4.chọn 1: duyệt các phần tử và hiển thị danh sách
5.chọn 2: nhập thông tin đơn mới, chuẩn hóa thành chữ in hoa và bỏ khoảng trắng. Kiểm tra dữ liệu, nếu hợp lệ thì thêm đơn vào cuối danh sách còn sai thì giữ nguyên danh sách, báo lỗi
6.chọn 3: nhập mã đơn, chuẩn hóa mã và tìm kiếm từ đầu danh sách. Dừng khi tìm thấy hoặc khi đã duyệt hết danh sách sau đó in kết quả và số lần so sánh mã để tìm ra vị trí
7.chọn 4: nhập tên quận, duyệt danh sách và đếm số đơn thuộc quận đó, không phân biệt chữ hoa và chữ thường
8.chọn 5: thoát chương trình
## 3. Số lần so sánh của tra cứu

| Trường hợp | 5 đơn mẫu | n đơn |
|---|---|---|
| Mã ở đầu | 1| n|
| Mã ở cuối | 5|n |
| Mã không có | 5|n |

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| 1.xem danh sách| O(n)| phải duyệt hết tất cả để hiển thị đơn|
| 2.thêm vào dánh sách| O(n)| phải duyệt hgeets dánh sách để kiểm tra trùng mã và thêm|
| 3.tìm kiếm| O(n)| cũng là n lần nếu đơn nằm cuối danh sách|
| 4.đếm đơn theo quận| O(n)| phải duyệt hết đơn để phân đơn theo quận|

