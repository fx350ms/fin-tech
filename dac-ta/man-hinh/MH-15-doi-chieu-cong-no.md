# MH-15 Đối chiếu khoản thu với công nợ

**Truy vết yêu cầu** — FR-12  
**Phạm vi** — Chờ phân tích chuyên sâu

## Mục đích

Xem khả năng liên kết khoản thu với khách hàng hoặc khoản phải thu.

## Nội dung hiển thị

Dự kiến hiển thị khoản thu, mã tham chiếu, khách hàng, khoản nợ và phần chưa phân bổ.

## Chức năng

Đề xuất quy trình gợi ý và xác nhận liên kết. Quy tắc phân bổ và việc ghi về API nguồn chờ chốt.

## Trạng thái và phản hồi

- Khi chưa có bản ghi trong phạm vi chọn, hiển thị trạng thái trống tương ứng.
- Khi tải hoặc lưu thất bại, hiển thị lỗi và giữ bộ lọc hoặc dữ liệu nhập khi có thể.
- Chỉ hiển thị thao tác phù hợp với quyền. Truy cập trực tiếp vẫn phải kiểm tra quyền tại API.

## Điều kiện truy cập

Kiểm tra quyền chức năng cho mỗi thao tác. Dữ liệu tài khoản và khách hàng áp dụng theo phạm vi được cấp. Với thay đổi dữ liệu, lưu dấu vết theo yêu cầu nhật ký.

## Nghiệm thu

Nếu triển khai phân bổ, tổng phân bổ không vượt tiền đã nhận và không dùng lại cùng một phần tiền.
