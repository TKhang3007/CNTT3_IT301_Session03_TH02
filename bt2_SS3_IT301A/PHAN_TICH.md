# Phân tích và thiết kế: kho sách Fahasa

## 1. Input / Output
| Chức năng | Dữ liệu nhập (kiểu) |                         Kết quả in ra khi hợp lệ                              |             Thông báo trong các bẫy             |
 1                 String           Hiển thị danh sách sách, tổng đầu sách, tổng số cuốn và tổng giá trị tồn kho                            Không có
 2                 String                           Hiển thị thêm sách mới thành công                               Hiển thị lỗi (Mã trống, mã đã có, tên trống, giá bán không phải số nguyên 
                                                                                                                        dương,số lượng không phải số nguyên dương) đúng thông báo trong 
                                                                                                                                            docstring của add_book
 3                 String                        Thông báo bán thành công và số lượng còn lại                                 Mã không tồn tại, số lượng không hợp lệ hoặc bán vượt quá số lượng
                                                                                                                                         tồn
 4                 String                       Hiển thị tối đa 3 sách có số lượng tồn lớn nhất                     Kho rỗng thì thông báo kho trống. Không được làm thay đổi thứ tự danh sách 
                                                                                                                                                kho                          
 Menu              String                                   Hiển thị menu                                                           Báo lỗi menu

## 2. Luồng chương trình
Bắt đầu chương trình, gọi make_books() để tạo bản sao danh sách sách mẫu
Hiển thị menu nhập lựa chọn từ 1-5
Chọn chức năng
    Chức năng 1:
        Kiểm tra danh sách kho có sách hay không
        Nếu kho trống thì hiển thị thông báo kho đang trống
        Nếu có sách thì duyệt qua từng đầu sách và hiển thị thông tin
        Tính tổng số đầu sách, tổng số cuốn tồn và tổng giá trị tồn kho
        In kết quả tổng kho ở cuối danh sách

    Chức năng 2:
        Nhập mã sách cần nhập
        Tìm mã sách trong danh sách kho
        Nếu mã sách đã tồn tại thì hiển thị tên sách và số lượng tồn hiện tại
        Nhập số lượng cần nhập thêm
        Nếu mã sách chưa tồn tại thì nhập tên sách, giá bán và số lượng nhập
        Kiểm tra dữ liệu hợp lệ và thêm sách mới vào cuối kho
        Nếu dữ liệu sai thì giữ nguyên danh sách kho và hiển thị thông báo lỗi phù hợp

    Chức năng 3:
        Nhập mã sách cần bán
        Nhập số lượng cần bán
        Kiểm tra mã sách và số lượng
        Nếu mã sách tồn tại và số lượng bán không vượt quá số lượng tồn thì trừ số lượng sách trong kho
        Hiển thị thông báo bán thành công và số lượng còn lại
        Nếu mã không tồn tại, số lượng không hợp lệ hoặc bán quá số tồn thì hiển thị thông báo lỗi và giữ nguyên số lượng sách

    Chức năng 4:
        Lấy 3 đầu sách có số lượng tồn nhiều nhất
        Sắp xếp theo số lượng tồn từ cao xuống thấp
        Nếu hai đầu sách có số lượng tồn bằng nhau thì giữ thứ tự xuất hiện ban đầu
        Hiển thị danh sách Top 3
        Không làm thay đổi thứ tự của danh sách kho ban đầu

    Chức năng 5: Thoát
        In thông báo
        Kết thúc chương trình
Chương trình tiếp tục lặp lại menu cho đến khi người dùng chọn chức năng 5
Nếu nhập lựa chọn không hợp lệ, chương trình thông báo lỗi và yêu cầu nhập lại

## 3. Top 3 và thứ tự của kho; bộ nhớ phụ
Không nên sử dụng sort() trực tiếp trên danh sách kho vì hàm này sẽ thay đổi thứ tự các sách ban đầu. Điều này không đúng với yêu cầu đề bài
Thay vào đó, sử dụng sorted() để tạo một danh sách mới, sắp xếp theo số lượng tồn từ cao xuống thấp. Cách này giúp giữ nguyên danh sách kho ban đầu

Bộ nhớ phụ:
O(n) vì sorted() tạo thêm một danh sách mới có thể chứa tối đa n đầu sách
## 4. Big-O

| Chức năng                 | Big-O thời gian           |               Lý do                                                                                                   |
Xem kho sách và tính tổng        O(n)                       Chương trình phải duyệt qua toàn bộ n đầu sách để hiển thị thông tin và tính tổng số lượng, tổng giá trị tồn kho
Nhập sách                        O(n)                       Cần duyệt danh sách để kiểm tra mã sách đã tồn tại hay chưa. Nếu mã chưa có thì thêm sách mới vào cuối danh sách
Bán sách                         O(n)                       Cần tìm mã sách trong danh sách trước khi thực hiện trừ số lượng tồn
Top 3 sách tồn nhiều nhất     O(n log n)                    Sử dụng hàm sorted() để sắp xếp toàn bộ n đầu sách theo số lượng tồn, sau đó lấy 3 đầu sách đầu tiên