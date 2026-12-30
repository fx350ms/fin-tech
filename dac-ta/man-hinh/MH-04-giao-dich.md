# MH-04 Tra cứu giao dịch và nguồn gốc

**Truy vết yêu cầu** — FR-05, FR-06, FR-23, FR-24  
**Phạm vi** — MVP

## Mục đích

Tra cứu giao dịch chuẩn và dữ liệu nguồn liên quan.

## Nội dung hiển thị

Lọc theo tài khoản ngân hàng hoặc tài khoản phụ, kỳ hạch toán, số tiền, khách hàng, định danh, loại giao dịch, nguồn và trạng thái. Danh sách hiển thị mã nội bộ, mã tham chiếu hoặc mã giao dịch nguồn nếu có, ngày, tài khoản, số tiền theo nguyên tệ, khách hàng, định danh, loại, nguồn ghi nhận và các trạng thái. Chi tiết mở được bản ghi nguồn, lịch sử sửa và kết quả đối soát.

Mã giao dịch là liên kết mở popup chi tiết. Danh sách có hai cột **Số dư trước** và **Số dư sau**. Hiển thị dấu gạch khi thiếu mốc. Người có quyền có thể sửa định danh, chọn khách hoặc duyệt ngay trên dòng. Khi chọn một tài khoản, hiển thị [dòng thời gian số dư](../../transaction-timeline-chart-spec.md) phía trên bảng. Biểu đồ dùng toàn bộ giao dịch đã ghi nhận của tài khoản trong kỳ để kiểm tra tính liên tục, kể cả khi bảng lọc thêm theo nguồn hoặc trạng thái.

Thống kê phía trên bảng gồm tổng số giao dịch trong kết quả, tổng số tiền giao dịch, tổng thu và tổng chi theo nguyên tệ. Các chỉ tiêu tiền chỉ lấy giao dịch đã ghi nhận, và tổng số tiền giao dịch bằng tổng thu cộng tổng chi.

## Chức năng

### Thu nhận và truy vết nguồn

| Nguồn | Cách ghi nhận |
|---|---|
| Tạo trên hệ thống | Người dùng nhập khoản thực tế phát sinh, lưu thông tin và trình duyệt theo [MH-32](MH-32-them-giao-dich-thu-cong.md). |
| API ngân hàng | Nhận bản ghi từ kết nối API, giữ đơn vị cung cấp, mã sự kiện hoặc giao dịch và thông tin xác nhận. Tự động duyệt, ghi nhận và cập nhật số dư khi xác định đúng tài khoản và giao dịch duy nhất. |
| Notify điện thoại | Điện thoại chuyển tiếp thông báo đến API hệ thống. Lưu bản ghi gốc, thời điểm tiếp nhận và mã nhận diện số tài khoản nếu có. Tự động duyệt theo quy tắc tại MH-35. Khi tin thiếu thời gian hạch toán, hiển thị rõ thời điểm tiếp nhận. |
| Excel sao kê | Ghi file, lô nhập và số dòng. Người dùng đối chiếu với dữ liệu đã có rồi xác nhận liên kết, bổ sung thông tin hoặc trình duyệt giao dịch mới theo [MH-31](MH-31-doi-soat-sao-ke-tai-khoan.md). |

Mỗi giao dịch chuẩn có mã nội bộ và liên kết với nhiều bản ghi nguồn. Giữ riêng **mã tham chiếu**, **mã giao dịch bên ngoài** và **mã sự kiện nguồn**. Phạm vi duy nhất phụ thuộc nguồn, tài khoản và quy tắc định danh của nhà cung cấp. Khi không đủ căn cứ nhận biết cùng giao dịch, giữ ứng viên để đối soát.

### Phân loại và xác định khách hàng

- Hiển thị **thông tin phân loại** theo danh mục định danh tại [MH-34](MH-34-quan-ly-dinh-danh-giao-dich.md), có mặc định theo tài khoản và chiều tiền. Người có quyền có thể thêm nhanh hoặc đổi, có lịch sử. Để **Chưa xác định** khi thiếu căn cứ. **Loại giao dịch** là chiều tiền vào/ra; chuyển nội bộ đã ghép là thuộc tính riêng để lọc và tính báo cáo.
- Người có quyền **Gán khách hàng** tìm theo mã hoặc tên, xem thông tin nhận diện và chọn khách trong phạm vi được cấp. Mã khách hoặc tham chiếu có thể dùng để gợi ý. Trường hợp nhiều ứng viên hoặc dữ liệu yếu giữ trạng thái **Chưa xác định khách hàng** đến khi được xác nhận. Đề xuất mỗi giao dịch có tối đa một khách hàng chính ở giai đoạn đầu.
- Khi đổi hoặc bỏ khách, ghi giá trị trước/sau, người thực hiện và lý do. Gán khách phục vụ tra cứu và thống kê. Nếu giao dịch cần tác động số dư của khách, kiểm tra điều kiện ghi nhận theo nghiệp vụ khách hàng, chống ghi trùng theo giao dịch chuẩn và xử lý điều chỉnh khi đổi khách sau ghi nhận.

## Trạng thái và phản hồi

- Khi chưa có bản ghi trong phạm vi chọn, hiển thị trạng thái trống tương ứng.
- Khi tải hoặc lưu thất bại, hiển thị lỗi và giữ bộ lọc hoặc dữ liệu nhập khi có thể.
- Chỉ hiển thị thao tác phù hợp với quyền. Truy cập trực tiếp vẫn phải kiểm tra quyền tại API.



[MH-18 Chi tiết giao dịch](MH-18-chi-tiet-giao-dich.md)

## Điều kiện truy cập

Kiểm tra quyền chức năng cho mỗi thao tác. Dữ liệu tài khoản và khách hàng áp dụng theo phạm vi được cấp. Với thay đổi dữ liệu, lưu dấu vết theo yêu cầu nhật ký.

## Nghiệm thu

Một giao dịch chuẩn xuất hiện một lần trong kết quả dù có nhiều bản ghi nguồn.

Một giao dịch có thể **Đã ghi nhận**, **Chờ đối soát**, **Chưa xác định khách hàng** và vẫn có định danh nghiệp vụ. Các trạng thái này phục vụ các luồng khác nhau.
