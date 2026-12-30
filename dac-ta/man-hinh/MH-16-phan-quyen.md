# MH-16 Quản lý nhân viên, vai trò và phạm vi

**Truy vết yêu cầu** — FR-13, FR-14  
**Phạm vi** — MVP

## Mục đích

Giao quyền chức năng và phạm vi dữ liệu cho nhân viên theo cấp.

## Nội dung hiển thị

Danh sách nhân viên, vai trò, quyền thao tác, tài khoản, nhóm khách hàng và phạm vi quản trị được giao.

## Chức năng

Gán vai trò và phạm vi. Xem quyền hiệu lực trước khi lưu. Ghi nhật ký thay đổi quyền.

Hỗ trợ gán người dùng ở cấp tài khoản con theo [MH-33](MH-33-tai-khoan-con-va-phan-bo-giao-dich.md). Quyền hiệu lực kết hợp permission xem tài khoản, số dư và giao dịch với phạm vi con đã cấp.

## Trạng thái và phản hồi

- Khi chưa có bản ghi trong phạm vi chọn, hiển thị trạng thái trống tương ứng.
- Khi tải hoặc lưu thất bại, hiển thị lỗi và giữ bộ lọc hoặc dữ liệu nhập khi có thể.
- Chỉ hiển thị thao tác phù hợp với quyền. Truy cập trực tiếp vẫn phải kiểm tra quyền tại API.



[MH-23 Thiết lập quyền nhân viên](MH-23-quyen-nhan-vien.md)

## Điều kiện truy cập

Kiểm tra quyền chức năng cho mỗi thao tác. Dữ liệu tài khoản và khách hàng áp dụng theo phạm vi được cấp. Với thay đổi dữ liệu, lưu dấu vết theo yêu cầu nhật ký.

## Nghiệm thu

Nhân viên thiếu một trong hai quyền chức năng và phạm vi không truy cập được dữ liệu. Người quản lý chỉ cấp quyền trong phạm vi được giao.
