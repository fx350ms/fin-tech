# MH-07 Thu nhận thông báo ngân hàng và API QR

**Truy vết yêu cầu** — FR-06, FR-07  
**Phạm vi** — Sau khi xác định nguồn

## Mục đích

Thu nhận sự kiện từ các nguồn tích hợp đã xác định.

## Nội dung hiển thị

Danh sách nguồn, tài khoản ánh xạ, lần nhận gần nhất, mã sự kiện, lỗi và lịch sử xử lý.

## Chức năng

Theo dõi hoặc chạy lại lỗi theo quyền. Chỉ xác nhận tiền về khi sự kiện QR đủ căn cứ theo hợp đồng tích hợp.

## Trạng thái và phản hồi

- Khi chưa có bản ghi trong phạm vi chọn, hiển thị trạng thái trống tương ứng.
- Khi tải hoặc lưu thất bại, hiển thị lỗi và giữ bộ lọc hoặc dữ liệu nhập khi có thể.
- Chỉ hiển thị thao tác phù hợp với quyền. Truy cập trực tiếp vẫn phải kiểm tra quyền tại API.

## Điều kiện truy cập

Kiểm tra quyền chức năng cho mỗi thao tác. Dữ liệu tài khoản và khách hàng áp dụng theo phạm vi được cấp. Với thay đổi dữ liệu, lưu dấu vết theo yêu cầu nhật ký.

## Nghiệm thu

Sự kiện gửi lại không tạo phát sinh trùng. Giao dịch API ngân hàng hoặc notify điện thoại được tự động duyệt khi xác định đúng tài khoản và giao dịch duy nhất theo [MH-35](MH-35-duyet-giao-dich.md). Trường hợp chưa đủ căn cứ được đưa vào danh sách cần xử lý.
