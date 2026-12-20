# phân tích lỗi gom chuyến theo quận
## 1 chạy tay kịch bản mã hiện tại
| chuyến | groups sau chuyến |
| CX101 Ba Đình | Ba Đình Cầu Giấy Hai Bà Trưng đều có CX101 |
| CX102 Cầu Giấy | Ba Đình Cầu Giấy Hai Bà Trưng đều có CX101 CX102 |
| CX103 Ba Đình | Ba Đình Cầu Giấy Hai Bà Trưng đều có CX101 CX102 CX103 |
| CX104 Long Biên | ba quận theo dõi giữ CX101 CX102 CX103 còn Khác có CX104 |
| CX105 Cầu Giấy | ba quận theo dõi có CX101 CX102 CX103 CX105 còn Khác có CX104 |
| CX106 Ba Đình | ba quận theo dõi có CX101 CX102 CX103 CX105 CX106 còn Khác có CX104 |
| CX107 Gia Lâm | ba quận theo dõi có CX101 CX102 CX103 CX105 CX106 còn Khác bị gán đè thành CX107 |
sau khi chạy xong trong groups có 2 đối tượng list khác nhau gồm 1 list dùng chung cho cả ba quận theo dõi và 1 list của khóa Khác
kiểm chứng bằng `id(...)` thì thấy cả ba giá trị của `dict.fromkeys(districts, [])` trả về cùng một mã id giống hệt nhau
## 2 vì sao các quận dùng chung list
hàm `dict.fromkeys(districts, [])` chỉ tạo ra đúng một list rỗng rồi gán chung địa chỉ list đó cho tất cả các khóa nên khi thêm chuyến vào một quận thì mọi quận khác đều bị thay đổi theo
cách viết lại để mỗi quận có list riêng là dùng vòng lặp for gán từng khóa với một list rỗng mới
```python
groups = {}
for district in districts:
    groups[district] = []
```
## 3 lỗi của khóa khác
dòng gây lỗi là `groups["Khác"] = [code]` vì mỗi lần gặp quận ngoài danh sách thì dòng này tạo list mới chỉ có một phần tử rồi gán đè lên dữ liệu cũ làm mất hết các chuyến trước đó

ta có thể sửa bằng `setdefault` hoặc dùng `if` kiểm tra nếu chưa có khóa Khác thì tạo list rỗng trước rồi mới thêm mã chuyến vào

cả hai cách đều có cùng độ phức tạp là O(1) trung bình cho mỗi chuyến vì đều chỉ tra cứu khóa trong dict và thêm phần tử vào cuối list
## 4 max(groups, key=len) so sánh gì
lệnh `max(groups, key=len)` duyệt qua các khóa của dict rồi gọi `len` lên tên quận để so sánh độ dài chuỗi chứ không đếm số chuyến trong list
trong kịch bản tên Hai Bà Trưng dài 12 ký tự nên dài nhất và bị chọn nhầm dù quận này không có chuyến nào
viết lại hàm `busiest` bằng một vòng lặp để đếm `len(groups[district])` và dùng dấu `>` để khi bằng nhau thì giữ lại quận đứng trước
```python
def busiest(groups):
    if not groups:
        return None
    best_district = None
    best_count = -1
    for district in groups:
        count = len(groups[district])
        if count > best_count:
            best_count = count
            best_district = district
    return best_district
```
## 5 quy tắc khi bằng nhau
nếu đổi điều kiện từ `>` sang `>=` thì khi hai quận có số chuyến bằng nhau hệ thống sẽ chọn quận đứng sau vì biến kết quả tiếp tục bị ghi đè
đặc tả cần quy định rõ quy tắc khi bằng nhau để kết quả luôn cố định và thống nhất giúp trưởng ca biết chính xác cần điều xe về quận nào
## 6 độ phức tạp
với n chuyến và k quận theo dõi thì hàm `group_by_district` sau khi sửa tốn O(k + n) thời gian vì khởi tạo k khóa tốn O(k) và duyệt n chuyến với mỗi thao tác tra cứu hay thêm phần tử đều tốn O(1) trung bình
kiểm tra `district in groups` chỉ tốn O(1) trung bình nhờ bảng băm của dict còn nếu kiểm tra `district in districts` thì phải duyệt list tốn O(k) mỗi chuyến làm tổng thời gian tăng lên O(n * k) rất chậm khi dữ liệu lớn
## 7 thứ tự khóa
thứ tự khóa của dict trả về giữ đúng thứ tự các quận trong danh sách theo dõi và khóa Khác nếu có luôn nằm ở cuối cùng
khóa Khác luôn đứng cuối mà không cần sắp xếp vì dict của python giữ nguyên thứ tự chèn khóa nên các quận theo dõi được thêm vào trước còn Khác chỉ được tạo sau trong vòng lặp
## 8 bộ dữ liệu thử
| dữ liệu | kết quả mong đợi | sau khi sửa |
| không có chuyến trips rỗng quận Ba Đình Cầu Giấy | Ba Đình rỗng Cầu Giấy rỗng đông nhất Ba Đình | đúng như mong đợi |
| mọi chuyến ngoài danh sách CX1 Long Biên CX2 Gia Lâm quận Ba Đình Cầu Giấy | Ba Đình rỗng Cầu Giấy rỗng Khác có CX1 CX2 đông nhất Khác | đúng như mong đợi |
| danh sách quận rỗng trips có CX1 Ba Đình | chỉ có Khác gồm CX1 đông nhất Khác | đúng như mong đợi |
| hai quận bằng số chuyến CX1 Ba Đình CX2 Cầu Giấy | Ba Đình có CX1 Cầu Giấy có CX2 đông nhất Ba Đình | đúng như mong đợi |
| tên dài nhất nhưng ít chuyến nhất 2 chuyến Ba Đình 1 chuyến Hai Bà Trưng | Ba Đình có 2 chuyến Hai Bà Trưng có 1 chuyến đông nhất Ba Đình | đúng như mong đợi |
