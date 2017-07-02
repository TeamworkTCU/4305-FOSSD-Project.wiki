# PHÂN TÍCH VÀ THIẾT KẾ HỆ THỐNG

## Đặc tả hệ thống

Quản lý hoặc nhân viên có thể đăng nhập vào hệ thống, riêng quản lý sẽ truy cập được chức năng quản trị.
Chức năng cơ bản của phần mềm là thêm bàn, thêm món, thêm danh mục, chuyển bàn, giảm giá, thanh toán,…
Chức năng chuyên sâu về mặt quản lý là thống kê, tìm kiếm, thêm, sửa, xóa tài khoản, đổi mật khẩu, mã hóa mật khẩu,…
Do đó ta cần có các kho dữ liệu sau:

•	Account ( UserName, DisplayName, PassWord, Type) , để quản lý tài khoản đăng nhập sử dụng.


•	TableFood ( id, name, status ) , để quản lí tình trạng bàn, hỗ trợ chuyển bàn.


•	Food ( id, name, idCategory, price ) , để quản lý món ăn, đồ uống.


•	FoodCategory ( id, name ) ,  để quản lý danh mục các món.


•	Bill ( id, DateCheckIn, DateCheckOut , idTable, status ) , để quản lý thời gian vào ra của khách, bàn khách ngồi, tình trạng hóa đơn.


•	BillInfo ( id, idBill, idFood, count ) , để quản lý thông tin chi tiết của hóa đơn khi thanh toán.


## Sơ đồ phân cấp chức năng
![](https://lh5.googleusercontent.com/u2TZKOLbvM6HC1e7z-C-8W3i5vj48NlRaF69DgTYf_4OBK-ZbL7dtrx7aXDts0Q__HZY9Fmc7SgYp4w=w1920-h948-rw)

## Sơ đồ luồng dữ liệu
 ![](https://lh4.googleusercontent.com/6m3-qIA4yHhplJ_Z8cKs3XjKkvY2R9SVwu6z3vCQJJbsQh7EE2gMYu1-2v91aiSCODs8mtEoxWR5tek=w1920-h948-rw)
![](https://lh4.googleusercontent.com/sxpqOdyDBdJkcNEYQOctYnWqm_URHpoLhnSZtkRzJr0z8hPmzc05YeTZhdL1sprcsQt11u-1LnCtpDA=w1920-h948-rw)

## Sơ đồ thực thể - quan hệ
 ![](https://lh6.googleusercontent.com/-SBC-toaRk1BiAq3o9dxoTzPAILomRSSNl1AZ2v8RjvooJRjJbgbNHiYVybftoqEerKBBNtPuB-VUBc=w1920-h948-rw)

## Thiết kế hệ thống
 ![](https://lh5.googleusercontent.com/CyS6itEJ4o7ravaJrglPfhtQmA4n1C8PRuyd7c76oa33l21fKfBC90DQh6YFnhT9_cUWuKgcFutB2qU=w1920-h948-rw)

Tài liệu này được tạo bởi [Nguyễn Đức Tiến], phiên bản 1.0.
