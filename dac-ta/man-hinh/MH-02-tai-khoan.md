# MH-02 Quản lý tài khoản

**Truy vết yêu cầu** — FR-01, FR-13  
**Phạm vi** — MVP

## Mục đích

Khai báo và quản lý tài khoản đưa vào báo cáo.

## Nội dung hiển thị

Danh sách ngân hàng, số tài khoản đã che, tên, nguyên tệ, ngày bắt đầu và trạng thái.

## Chức năng

Thêm, sửa và ngừng theo dõi theo quyền quản lý tài khoản. Xác nhận ngày hiệu lực khi ngừng theo dõi.

## Trạng thái và phản hồi

- Khi chưa có bản ghi trong phạm vi chọn, hiển thị trạng thái trống tương ứng.
- Khi tải hoặc lưu thất bại, hiển thị lỗi và giữ bộ lọc hoặc dữ liệu nhập khi có thể.
- Chỉ hiển thị thao tác phù hợp với quyền. Truy cập trực tiếp vẫn phải kiểm tra quyền tại API.

## Điều kiện truy cập

Kiểm tra quyền chức năng cho mỗi thao tác. Dữ liệu tài khoản và khách hàng áp dụng theo phạm vi được cấp. Với thay đổi dữ liệu, lưu dấu vết theo yêu cầu nhật ký.

## Nghiệm thu

Lịch sử giao dịch và báo cáo trước ngày ngừng vẫn tra cứu được trong phạm vi quyền.
