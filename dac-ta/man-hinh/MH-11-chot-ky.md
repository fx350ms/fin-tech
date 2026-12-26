# MH-11 Duyệt hai cấp, chốt và mở lại kỳ

**Truy vết yêu cầu** — FR-16  
**Phạm vi** — MVP

## Mục đích

Kiểm soát kết quả kỳ đối soát và mọi thay đổi sau chốt.

## Nội dung hiển thị

Danh sách kỳ chờ duyệt, người xử lý, kết quả kiểm tra, lịch sử duyệt và yêu cầu mở lại.

## Chức năng

Duyệt cấp 1 rồi cấp 2, chốt kỳ, yêu cầu mở lại và duyệt mở lại theo quyền riêng. Sau khi mở lại, đối soát và trình duyệt lại.

## Trạng thái và phản hồi

- Khi chưa có bản ghi trong phạm vi chọn, hiển thị trạng thái trống tương ứng.
- Khi tải hoặc lưu thất bại, hiển thị lỗi và giữ bộ lọc hoặc dữ liệu nhập khi có thể.
- Chỉ hiển thị thao tác phù hợp với quyền. Truy cập trực tiếp vẫn phải kiểm tra quyền tại API.

## Điều kiện truy cập

Kiểm tra quyền chức năng cho mỗi thao tác. Dữ liệu tài khoản và khách hàng áp dụng theo phạm vi được cấp. Với thay đổi dữ liệu, lưu dấu vết theo yêu cầu nhật ký.

## Nghiệm thu

Chặn thao tác sai thứ tự hoặc thiếu quyền. Dữ liệu đến muộn chỉ thay đổi kết quả kỳ sau khi mở lại được duyệt.
