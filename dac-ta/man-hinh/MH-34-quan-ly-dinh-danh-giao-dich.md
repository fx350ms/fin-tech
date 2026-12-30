# MH-34 Quản lý định danh giao dịch

**Truy vết yêu cầu** — FR-05, FR-13, FR-15, FR-22  
**Liên quan** — [MH-05 Phân loại giao dịch](MH-05-phan-loai.md) · [MH-33 Tài khoản con](MH-33-tai-khoan-con-va-phan-bo-giao-dich.md)  
**Trạng thái** — Bản phân tích cho prototype

## Mục đích và bố cục

Định danh giao dịch mô tả mục đích nghiệp vụ như **Vận chuyển**, **Thanh toán hộ** hoặc **Chuyển nội bộ**. Danh mục có màn hình riêng với bộ lọc mã, tên, trạng thái và nút **Thêm định danh**. Danh sách hiển thị mã, tên, mô tả tùy chọn và trạng thái sử dụng. Đề xuất mỗi giao dịch có một định danh nghiệp vụ hiện hành trong bản đầu.

## Chức năng

### Quản lý danh mục và thêm nhanh

- Người có permission quản lý có thể tạo, đổi tên, sửa mô tả và ngừng sử dụng. Đề xuất mã ổn định, duy nhất và tên bắt buộc. Định danh đã ngừng sử dụng vẫn tra cứu được trên giao dịch cũ. Khi lựa chọn định danh mới hoặc mặc định, chỉ hiển thị mục đang hoạt động.
- Trong ô chọn định danh ở giao dịch và cấu hình mặc định, có nút **Thêm nhanh** cho người có quyền. Hộp thoại nhập tên và mã, kiểm tra trùng rồi tạo định danh. Sau khi lưu, quay về chỗ đang thao tác, giữ dữ liệu đang nhập và chọn mục mới để người dùng xác nhận áp dụng.

### Gán mặc định theo tài khoản và chiều tiền

Trong cấu hình của tài khoản, có hai ô độc lập **Định danh mặc định tiền vào** và **Định danh mặc định tiền ra**. Khi giao dịch mới được ghi nhận vào tài khoản xác định, dùng ô tương ứng nếu có định danh đang hoạt động. Với cấu trúc cha–con, áp dụng mặc định của tài khoản con đã xác định cho giao dịch thuộc con. Đề xuất chỉ dùng mặc định của cha cho giao dịch trực tiếp thuộc cha. Giữ **Chưa xác định** nếu chưa biết con hoặc chưa cấu hình mặc định theo chiều tương ứng.

| Tài khoản | Chiều giao dịch | Kết quả nếu đã cấu hình |
|---|---|---|
| VCB TUNG | Tiền vào | Vận chuyển |
| ACB TUNG | Tiền vào | Thanh toán hộ |
| VCB TUNG | Tiền ra | Chuyển nội bộ |
| Tài khoản chưa cấu hình | Chiều chưa có mặc định | Chưa xác định |

Đề xuất khi giao dịch đang **Chưa xác định** được phân bổ con lần đầu, hệ thống áp dụng mặc định của con nếu giao dịch chưa từng được định danh thủ công. Khi sửa cấu hình mặc định, áp dụng cho các giao dịch ghi nhận sau đó. Khi phân bổ lại con trên một giao dịch đã có định danh, hiển thị định danh hiện hành và gợi ý mới để người dùng quyết định.

### Sửa định danh trên giao dịch

- Danh sách và chi tiết giao dịch hiển thị định danh và nguồn gán **Mặc định**, **Thủ công** hoặc **Chưa xác định**. Có bộ lọc để tìm các giao dịch **Chưa xác định**.
- Người có permission sửa định danh trong phạm vi tài khoản có thể chọn lại hoặc đưa giao dịch về **Chưa xác định**. Ghi giá trị trước/sau, người sửa và thời điểm. Notify hoặc sao kê đến sau giữ quyết định thủ công.
- Định danh **Chuyển nội bộ** thể hiện mục đích hoặc gợi ý phân loại. Chỉ xử lý như chuyển nội bộ đã ghép trong báo cáo khi cặp giao dịch được xác nhận theo [MH-09](MH-09-chuyen-noi-bo.md).

## Quyền và nghiệm thu

- Tách quyền quản lý danh mục, cấu hình mặc định và đổi định danh trên giao dịch. Tạo nhanh cần quyền tạo danh mục. Áp dụng định danh cần quyền trên tài khoản tương ứng.
- Giao dịch đến VCB TUNG và ACB TUNG nhận định danh đúng theo từng tài khoản. Giao dịch đi VCB TUNG dùng mặc định riêng của chiều đi.
- Thiếu mặc định, định danh hiển thị **Chưa xác định**. Sau khi đổi thủ công, sự kiện gửi lại giữ định danh đã chọn.
- Thêm nhanh định danh từ giao dịch đang mở, lưu danh mục và chọn mục mới. Lịch sử ghi thay đổi khi người dùng xác nhận trên giao dịch.
