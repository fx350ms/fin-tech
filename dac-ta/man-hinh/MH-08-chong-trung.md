# MH-08 Ghép bản ghi nguồn và xử lý nghi trùng

**Truy vết yêu cầu** — FR-06, FR-07  
**Phạm vi** — MVP

## Mục đích

Liên kết nhiều bản ghi với một giao dịch chuẩn.

## Nội dung hiển thị

So sánh giá trị hai nguồn theo tài khoản, hướng, nguyên tệ, số tiền, thời điểm và tham chiếu.

## Chức năng

Xem gợi ý, ghép hoặc tách với lý do. Trường hợp mơ hồ cần người có quyền xác nhận.

## Trạng thái và phản hồi

- Khi chưa có bản ghi trong phạm vi chọn, hiển thị trạng thái trống tương ứng.
- Khi tải hoặc lưu thất bại, hiển thị lỗi và giữ bộ lọc hoặc dữ liệu nhập khi có thể.
- Chỉ hiển thị thao tác phù hợp với quyền. Truy cập trực tiếp vẫn phải kiểm tra quyền tại API.

## Điều kiện truy cập

Kiểm tra quyền chức năng cho mỗi thao tác. Dữ liệu tài khoản và khách hàng áp dụng theo phạm vi được cấp. Với thay đổi dữ liệu, lưu dấu vết theo yêu cầu nhật ký.

## Nghiệm thu

Hai giao dịch có mã khác nhau được giữ riêng nếu thiếu chứng cứ ghép. Kết quả ghi nhật ký và cập nhật đối soát.
