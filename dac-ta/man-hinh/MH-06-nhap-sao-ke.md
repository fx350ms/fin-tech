# MH-06 Nhập sao kê và Excel

**Truy vết yêu cầu** — FR-06, FR-07  
**Phạm vi** — MVP

## Mục đích

Nhập dữ liệu theo tài khoản và kỳ với khả năng kiểm tra trước khi ghi.

## Nội dung hiển thị

Chọn file, tài khoản, kỳ, mẫu ánh xạ, bảng xem trước và lỗi từng dòng. Mẫu cụ thể chờ file sao kê.

## Chức năng

Kiểm tra file và ánh xạ cột. Xác nhận ghi các dòng đủ điều kiện. Theo dõi kết quả lô và xử lý lại lỗi.

## Trạng thái và phản hồi

- Khi chưa có bản ghi trong phạm vi chọn, hiển thị trạng thái trống tương ứng.
- Khi tải hoặc lưu thất bại, hiển thị lỗi và giữ bộ lọc hoặc dữ liệu nhập khi có thể.
- Chỉ hiển thị thao tác phù hợp với quyền. Truy cập trực tiếp vẫn phải kiểm tra quyền tại API.



[MH-20 Chi tiết lô nhập](MH-20-chi-tiet-lo-nhap.md)

## Điều kiện truy cập

Kiểm tra quyền chức năng cho mỗi thao tác. Dữ liệu tài khoản và khách hàng áp dụng theo phạm vi được cấp. Với thay đổi dữ liệu, lưu dấu vết theo yêu cầu nhật ký.

## Nghiệm thu

Nhập lại file giữ nguyên số giao dịch đã ghi, dòng lỗi truy được về file và vị trí dòng.
