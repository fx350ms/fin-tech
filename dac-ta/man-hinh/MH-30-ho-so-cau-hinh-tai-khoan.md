# MH-30 Hồ sơ và cấu hình tài khoản

**Truy vết yêu cầu** — FR-01, FR-02, FR-13, FR-15, FR-20  
**Màn hình cha** — [MH-02 Quản lý tài khoản](MH-02-tai-khoan.md)

## Bố cục và nội dung

| Vùng | Dữ liệu |
|---|---|
| Thông tin tài khoản | Mã tài khoản, tên tài khoản, mã ngân hàng, tên ngân hàng. Đề xuất mã tài khoản là mã nội bộ duy nhất, ổn định. Mã và tên ngân hàng lấy từ cùng một mục danh mục ngân hàng. |
| Thông tin nhận diện | Nguyên tệ, ngày bắt đầu theo dõi, trạng thái. Đề xuất lưu riêng số tài khoản ngân hàng hoặc định danh tài khoản tại đối tác để ánh xạ dữ liệu đến đúng tài khoản. Hiển thị đã che theo quyền. |
| Số dư và độ mới | Số dư hiện tại, số dư xác nhận gần nhất nếu có, nguồn dữ liệu, thời điểm dữ liệu có hiệu lực và lần hệ thống cập nhật gần nhất. Có liên kết đến [MH-03](MH-03-so-du.md). |
| Kênh gửi thông báo | Danh sách kênh Telegram, Zalo, Email, đích nhận, trạng thái bật/tắt và lần gửi gần nhất. |
| API nhận giao dịch | Danh sách cấu hình cho từng nguồn như SePay, VietQR, Tingee. Hiển thị đối tác, định danh tài khoản ánh xạ, trạng thái cấu hình, lần nhận gần nhất và lỗi gần nhất. |
| Tài khoản con | Danh sách tài khoản con, ánh xạ định danh nhận từ đối tác, định danh mặc định tiền vào/ra và người dùng được gán. Có hàng chờ **Chưa xác định tài khoản con**. Xem [MH-33](MH-33-tai-khoan-con-va-phan-bo-giao-dich.md). |

## Chức năng

### Tạo và sửa tài khoản

Nhập mã, tên, ngân hàng và nguyên tệ trước khi lưu tài khoản. Khi lưu, kiểm tra trùng mã và tính hợp lệ của ngân hàng. Các tab cấu hình được thiết lập sau khi có tài khoản. Số dư là thông tin tra cứu, có nguồn và mốc rõ ràng. Việc quản lý mốc số dư thực hiện theo MH-03.

### Gửi thông báo khi có giao dịch

- Bật từng kênh và chọn đích nhận phù hợp với cấu hình tích hợp của kênh. Một tài khoản có thể bật nhiều kênh. Kiểm tra đích nhận và hiển thị kết quả gửi thử nếu tích hợp hỗ trợ.
- Đề xuất gửi khi một giao dịch chuẩn mới được ghi nhận và đủ điều kiện thông báo. Bản ghi từ nhiều nguồn cùng liên kết vào một giao dịch dùng chung khóa gửi theo **giao dịch, kênh và đích nhận**. Retry lỗi gửi theo khóa đó. Gửi lại có chủ đích cần quyền và ghi nhật ký.
- Theo dõi trạng thái gửi theo từng kênh. Lỗi gửi không thay đổi giao dịch hoặc số dư. Nội dung đề xuất gồm tên tài khoản, hướng, số tiền, nguyên tệ và thời điểm. Mức chi tiết dữ liệu gửi ra ngoài và sự kiện kích hoạt cần được chốt.

### Nhận thông báo giao dịch từ API đối tác

1. Chọn đối tác, khai báo ánh xạ tài khoản, bật nguồn và thiết lập xác thực theo tài liệu tích hợp riêng. Nếu đối tác sử dụng callback, hiển thị địa chỉ nhận tương ứng sau khi cấu hình nguồn.
2. Khi nhận sự kiện, xác thực nguồn, xác định tài khoản và nguyên tệ, lưu bản ghi nguồn rồi chuẩn hóa. Sự kiện không ánh xạ được vào hàng chờ xử lý. Chỉ sự kiện đủ căn cứ theo hợp đồng nguồn mới được dùng để xác nhận giao dịch.
3. Chống trùng sự kiện gửi lại bằng định danh của đối tác trong phạm vi nguồn và tài khoản. Sau đó đối chiếu với bản ghi từ nguồn khác theo [MH-08](MH-08-chong-trung.md). Giao dịch API hoặc notify xác định đúng tài khoản và được xác định là duy nhất sẽ tự động duyệt, ghi nhận và cập nhật số dư theo [MH-35](MH-35-duyet-giao-dich.md).
4. Hiển thị lần nhận thành công và lỗi gần nhất. Cho phép kiểm tra cấu hình hoặc xử lý lại sự kiện lỗi theo quyền. Thông tin xác thực được quản lý tập trung, che trên giao diện và tránh đưa vào nhật ký nghiệp vụ.

Khi nguồn đã xác định được tài khoản cha, tiếp tục nhận diện con theo ánh xạ tại MH-33. Tài khoản con được xác định sẽ nhận biến động tương ứng. Nếu chưa xác định được con, giao dịch chờ phân bổ ở cấp cha.

## Quyền và nghiệm thu

- Tách quyền sửa thông tin tài khoản, xem số dư, cấu hình kênh gửi và cấu hình nguồn nhận. Kiểm tra cùng phạm vi tài khoản và ghi nhật ký thay đổi.
- Khi hai đối tác gửi cùng một giao dịch và có đủ chứng cứ để ghép, lịch sử chỉ tính một giao dịch. Kênh đang bật chỉ tạo một yêu cầu gửi cho mỗi đích.
- Một nguồn ngừng nhận dữ liệu hoặc gửi lỗi phải có trạng thái riêng. Lần nhận sự kiện không tự thay thế mốc xác nhận số dư.
- Chi tiết xác thực, payload, hạn chế và cơ chế gửi của từng nhà cung cấp sẽ được xác định khi triển khai tích hợp.
