# MH-09 Đối chiếu chuyển tiền nội bộ

**Truy vết yêu cầu** — FR-08, FR-09  
**Phạm vi** — MVP

## Mục đích

Theo dõi chuyển chéo tài khoản, kể cả khoản mới nhận một đầu.

## Nội dung hiển thị

Danh sách chờ ghép và đã ghép. Chi tiết hai đầu, nguyên tệ, phần gốc, phí và mã tham chiếu.

## Chức năng

Xác nhận hoặc hủy ghép theo quyền. Gắn phí nếu có chứng cứ. Che chi tiết đầu ngoài quyền.

## Trạng thái và phản hồi

- Khi chưa có bản ghi trong phạm vi chọn, hiển thị trạng thái trống tương ứng.
- Khi tải hoặc lưu thất bại, hiển thị lỗi và giữ bộ lọc hoặc dữ liệu nhập khi có thể.
- Chỉ hiển thị thao tác phù hợp với quyền. Truy cập trực tiếp vẫn phải kiểm tra quyền tại API.

## Điều kiện truy cập

Kiểm tra quyền chức năng cho mỗi thao tác. Dữ liệu tài khoản và khách hàng áp dụng theo phạm vi được cấp. Với thay đổi dữ liệu, lưu dấu vết theo yêu cầu nhật ký.

## Nghiệm thu

Chuyển 10 triệu VND giữa hai tài khoản và phí 11.000 VND làm tổng giảm 11.000 VND. Giao dịch khác nguyên tệ giữ số tiền từng đầu.
