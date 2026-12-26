# MH-04 Tra cứu giao dịch và nguồn gốc

**Truy vết yêu cầu** — FR-05, FR-06  
**Phạm vi** — MVP

## Mục đích

Tra cứu giao dịch chuẩn và dữ liệu nguồn liên quan.

## Nội dung hiển thị

Lọc tài khoản, ngày hạch toán, số tiền, hướng, nguồn và trạng thái. Chi tiết gồm mã tham chiếu, bản ghi nguồn, phân loại và liên kết đối soát.

## Chức năng

Mở chi tiết, chuyển đến lô nhập hoặc tác vụ liên quan theo quyền.

## Trạng thái và phản hồi

- Khi chưa có bản ghi trong phạm vi chọn, hiển thị trạng thái trống tương ứng.
- Khi tải hoặc lưu thất bại, hiển thị lỗi và giữ bộ lọc hoặc dữ liệu nhập khi có thể.
- Chỉ hiển thị thao tác phù hợp với quyền. Truy cập trực tiếp vẫn phải kiểm tra quyền tại API.



[MH-18 Chi tiết giao dịch](MH-18-chi-tiet-giao-dich.md)

## Điều kiện truy cập

Kiểm tra quyền chức năng cho mỗi thao tác. Dữ liệu tài khoản và khách hàng áp dụng theo phạm vi được cấp. Với thay đổi dữ liệu, lưu dấu vết theo yêu cầu nhật ký.

## Nghiệm thu

Một giao dịch chuẩn xuất hiện một lần trong kết quả dù có nhiều bản ghi nguồn.
