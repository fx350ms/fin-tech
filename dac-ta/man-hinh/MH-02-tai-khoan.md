# MH-02 Quản lý tài khoản

**Truy vết yêu cầu** — FR-01, FR-02, FR-13, FR-14, FR-20  
**Phạm vi** — MVP

## Mục đích

Khai báo và quản lý tài khoản đưa vào báo cáo.

## Nội dung hiển thị

Danh sách theo [layout dùng chung](../LAYOUT-DUNG-CHUNG.md), có nút **Thêm tài khoản**. Tìm theo mã hoặc tên tài khoản, lọc theo ngân hàng, nguyên tệ và trạng thái.

| Cột | Nội dung |
|---|---|
| Tài khoản | Mã tài khoản, tên hiển thị và số tài khoản đã che nếu được khai báo. |
| Ngân hàng | Mã ngân hàng, tên ngân hàng. |
| Số dư | Giá trị theo nguyên tệ. Ghi rõ nguồn xác nhận hoặc trạng thái tính toán. Nếu chưa có căn cứ, hiển thị **Chưa có dữ liệu**. |
| Lần cuối cập nhật | Mốc cập nhật số dư gần nhất. Có thể xem mốc dữ liệu ngân hàng tại chi tiết. |
| Trạng thái | Đang theo dõi hoặc ngừng theo dõi. |
| Thao tác | Chi tiết, lịch sử giao dịch, đối soát hoặc thêm giao dịch theo quyền. |

## Chức năng

- **Thêm và sửa** mở [MH-30 Hồ sơ và cấu hình tài khoản](MH-30-ho-so-cau-hinh-tai-khoan.md), gồm thông tin ngân hàng, kênh thông báo và nguồn API đối tác.
- **Xem chi tiết** hiển thị số dư, mốc dữ liệu, nguồn cập nhật và các điểm vào nghiệp vụ của tài khoản. Lịch sử dùng [MH-04 Tra cứu giao dịch](MH-04-giao-dich.md) với tài khoản được chọn sẵn. Có bộ lọc kỳ, hướng tiền, nguồn và trạng thái đối soát, cùng liên kết tới chi tiết giao dịch.
- **Đối soát sao kê** mở [MH-31 Đối soát sao kê tài khoản](MH-31-doi-soat-sao-ke-tai-khoan.md) với tài khoản được chọn sẵn. **Thêm giao dịch** mở [MH-32 Thêm giao dịch thủ công](MH-32-them-giao-dich-thu-cong.md).
- **Ngừng theo dõi** theo quyền và ngày hiệu lực. Lưu lịch sử và kiểm tra những nguồn nhận hoặc kênh gửi đang bật để xử lý theo ngày hiệu lực.

## Trạng thái và phản hồi

- Khi chưa có bản ghi trong phạm vi chọn, hiển thị trạng thái trống tương ứng.
- Khi tải hoặc lưu thất bại, hiển thị lỗi và giữ bộ lọc hoặc dữ liệu nhập khi có thể.
- Chỉ hiển thị thao tác phù hợp với quyền. Truy cập trực tiếp vẫn phải kiểm tra quyền tại API.

## Điều kiện truy cập

Kiểm tra quyền chức năng cho mỗi thao tác. Dữ liệu tài khoản và khách hàng áp dụng theo phạm vi được cấp. Với thay đổi dữ liệu, lưu dấu vết theo yêu cầu nhật ký.

## Nghiệm thu

- Hàng tài khoản hiển thị mã, tên, ngân hàng, số dư theo nguyên tệ và lần cập nhật. Thiếu dữ liệu số dư được thể hiện riêng với số dư bằng 0.
- Chọn **Lịch sử** hoặc **Đối soát sao kê** mở đúng tài khoản. Người thiếu quyền bị từ chối cả khi mở liên kết trực tiếp.
- Lịch sử giao dịch và báo cáo trước ngày ngừng vẫn tra cứu được trong phạm vi quyền.
