# MH-10 Đối soát theo tài khoản và kỳ

**Truy vết yêu cầu** — FR-07, FR-16  
**Phạm vi** — MVP

## Mục đích

Kiểm tra độ phủ và xử lý chênh lệch trước khi trình duyệt.

## Nội dung hiển thị

Kỳ, khoảng dữ liệu, chỉ tiêu đầu kỳ/phát sinh/cuối kỳ, chênh lệch, nguồn lỗi và ngoại lệ.

## Chức năng

Mở ngoại lệ, phân công hoặc xử lý theo quyền, ghi lý do và kiểm tra lại. Trình duyệt khi đủ điều kiện.

## Trạng thái và phản hồi

- Khi chưa có bản ghi trong phạm vi chọn, hiển thị trạng thái trống tương ứng.
- Khi tải hoặc lưu thất bại, hiển thị lỗi và giữ bộ lọc hoặc dữ liệu nhập khi có thể.
- Chỉ hiển thị thao tác phù hợp với quyền. Truy cập trực tiếp vẫn phải kiểm tra quyền tại API.



[MH-21 Chi tiết kỳ đối soát](MH-21-chi-tiet-ky-doi-soat.md)

## Điều kiện truy cập

Kiểm tra quyền chức năng cho mỗi thao tác. Dữ liệu tài khoản và khách hàng áp dụng theo phạm vi được cấp. Với thay đổi dữ liệu, lưu dấu vết theo yêu cầu nhật ký.

## Nghiệm thu

Kỳ có khoảng trống hoặc ngoại lệ ảnh hưởng chưa xử lý không đủ điều kiện xác nhận đối soát.
