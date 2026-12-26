# MH-14 Tra cứu công nợ khách hàng

**Truy vết yêu cầu** — FR-11, FR-14  
**Phạm vi** — Chờ phân tích chuyên sâu

## Mục đích

Xem khoản phải thu và công nợ quá hạn trong phạm vi được giao.

## Nội dung hiển thị

Danh sách nhóm, khách hàng, khoản nợ, số còn lại, nguyên tệ, hạn thanh toán nếu có và mốc đồng bộ.

## Chức năng

Lọc và mở chi tiết khách hàng hoặc khoản nợ theo quyền chức năng và nhóm.

## Trạng thái và phản hồi

- Khi chưa có bản ghi trong phạm vi chọn, hiển thị trạng thái trống tương ứng.
- Khi tải hoặc lưu thất bại, hiển thị lỗi và giữ bộ lọc hoặc dữ liệu nhập khi có thể.
- Chỉ hiển thị thao tác phù hợp với quyền. Truy cập trực tiếp vẫn phải kiểm tra quyền tại API.



[MH-22 Chi tiết công nợ khách hàng](MH-22-chi-tiet-cong-no.md)

## Điều kiện truy cập

Kiểm tra quyền chức năng cho mỗi thao tác. Dữ liệu tài khoản và khách hàng áp dụng theo phạm vi được cấp. Với thay đổi dữ liệu, lưu dấu vết theo yêu cầu nhật ký.

## Nghiệm thu

Tổng chỉ gồm khách hàng trong phạm vi được cấp, trình bày riêng từng nguyên tệ.
