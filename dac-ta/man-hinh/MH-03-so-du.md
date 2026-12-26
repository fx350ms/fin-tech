# MH-03 Tra cứu số dư và mốc xác nhận

**Truy vết yêu cầu** — FR-02, FR-03  
**Phạm vi** — MVP

## Mục đích

Xác định số dư hiện tại và tại ngày chọn.

## Nội dung hiển thị

Hiển thị số dư tại mốc ngân hàng xác nhận, số dư tính toán, nguồn chứng từ và khoảng trống dữ liệu.

## Chức năng

Chọn tài khoản hoặc nguyên tệ và ngày xem. Mở chi tiết mốc và giao dịch sau mốc.

## Trạng thái và phản hồi

- Khi chưa có bản ghi trong phạm vi chọn, hiển thị trạng thái trống tương ứng.
- Khi tải hoặc lưu thất bại, hiển thị lỗi và giữ bộ lọc hoặc dữ liệu nhập khi có thể.
- Chỉ hiển thị thao tác phù hợp với quyền. Truy cập trực tiếp vẫn phải kiểm tra quyền tại API.

## Điều kiện truy cập

Kiểm tra quyền chức năng cho mỗi thao tác. Dữ liệu tài khoản và khách hàng áp dụng theo phạm vi được cấp. Với thay đổi dữ liệu, lưu dấu vết theo yêu cầu nhật ký.

## Nghiệm thu

Thiếu mốc hoặc thiếu dữ liệu được thể hiện rõ. Tài khoản không có số dư khả dụng được nêu cạnh tổng.
