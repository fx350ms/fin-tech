# MH-01 Dashboard

**Truy vết yêu cầu** — FR-17  
**Phạm vi** — MVP  
**Tham chiếu** — [Layout dùng chung](../LAYOUT-DUNG-CHUNG.md) · [Prototype Dashboard](../../prototype-dashboard.html)

## Mục đích

Xem nhanh số dư tài khoản, biến động dòng tiền, giao dịch và tình trạng đối soát theo quyền được cấp.

## Bố cục

Dashboard dùng thanh trên và menu bên trái của layout chung. Vùng nội dung có tiêu đề **Bảng điều khiển**, nút **Cấu hình**, nút **Chèn giao dịch** và dòng ghi mốc số dư, kỳ thống kê chung. Bên dưới là lưới bảy module. Trên màn hình hẹp, các module xếp thành một cột và bảng giao dịch hiển thị dạng thẻ.

Tiêu đề mỗi module có nút biểu tượng **⠿** ngay trước tên module và menu **⋯** ở phía phải. Nút **⠿** có tên hỗ trợ cho trình đọc màn hình. Mỗi module có vùng hiển thị tải và kết quả riêng.

## Chức năng

Chọn một thẻ số tài khoản để xem số dư, số giao dịch, tổng số tiền giao dịch, tổng thu, tổng chi và các giao dịch gần đây của số đó. Thẻ chi tiết có liên kết mở danh sách đã chọn sẵn tài khoản và biểu đồ dòng thời gian. Biểu đồ tròn dùng số dư dương của từng số tài khoản theo nguyên tệ, hiển thị số dư và tỷ trọng trong chú giải.

### Module và bộ lọc

| Module | Nội dung và thao tác | Bộ lọc riêng |
|---|---|---|
| Thống kê chung | Số dư tài khoản, số khách hàng, tổng số giao dịch, tổng số tiền giao dịch, tổng thu, tổng chi, số giao dịch nội bộ và số giao dịch nghi vấn. Tích hợp công nợ và chỉ tiêu tài sản ước tính được phân tích ở giai đoạn sau. | Không có. Dùng kỳ thống kê ghi trên Dashboard. |
| Số dư tài khoản | Thẻ hiển thị tên ngân hàng, số tài khoản đã che và số dư từng tài khoản được phép xem. | Không có. Dùng mốc số dư ghi trên Dashboard. |
| Phân bố tài sản | Biểu đồ tròn và chú giải tỷ trọng số dư dương theo tài khoản. Hiển thị trạng thái trống khi thiếu số dư dương. | Không có. Dùng mốc số dư ghi trên Dashboard. |
| Biến động số dư | Biểu đồ đường với trục X là thời gian và trục Y là số dư cuối mốc của các tài khoản được chọn. Đoạn tăng màu xanh và đoạn giảm màu đỏ. | Từ ngày, đến ngày, chọn nhiều tài khoản, chế độ **Theo tháng** hoặc **Theo năm**. |
| Giao dịch gần đây | Bảng ngày hạch toán, nội dung, tài khoản, số tiền và trạng thái đối soát. Phân trang bằng nút **Trước**, **Sau**. Nút **Xem** mở chi tiết giao dịch. | Từ ngày, đến ngày, chọn nhiều tài khoản. |
| Lượng giao dịch nội bộ | Biểu đồ cột đếm số lượt chuyển theo mốc thời gian. Mỗi cặp gửi và nhận đã ghép được đếm một lượt. | Từ ngày, đến ngày, chọn nhiều tài khoản. Một lượt chuyển thuộc kết quả khi có ít nhất một đầu thuộc tài khoản đã chọn và người dùng có quyền xem. |
| Giao dịch nội bộ gần đây | Bảng ngày, tài khoản gửi, tài khoản nhận, số tiền và nút **Xem**. Có phân trang riêng và hiển thị trạng thái ghép trong chi tiết. | Từ ngày, đến ngày, chọn nhiều tài khoản. Áp dụng cùng quy tắc phạm vi như biểu đồ lượng giao dịch nội bộ. |

Bốn bộ lọc nằm trong từng module. Ngày nhập theo `dd/MM/yyyy`. Người dùng bấm **Áp dụng** để tải lại nội dung của module đó. Sai định dạng hoặc khoảng ngày không hợp lệ được báo ngay trong module. Với bảng, áp dụng bộ lọc đưa bảng về trang đầu. Bộ lọc, dữ liệu và trang hiện tại của các module khác giữ nguyên. Prototype sử dụng số tiền VND.

### Cá nhân hóa và kéo thả

- Kéo nút **⠿** tới module đích rồi thả. Vùng đích được đánh dấu khi kéo. Module nguồn được đặt trước đích khi kéo lên và sau đích khi kéo xuống.
- Trên thiết bị cảm ứng hoặc khi dùng bàn phím, chọn nút **⠿** ở module nguồn rồi chọn nút ở module đích. Có thể nhấn **Escape** để hủy chọn.
- Menu **⋯** cho phép đưa module lên hoặc xuống, đổi độ rộng hàng hoặc ẩn module. Nút **Cấu hình** cho phép hiện lại module và khôi phục bố cục mặc định.
- Prototype lưu thứ tự, độ rộng và trạng thái ẩn/hiện trên trình duyệt. Kéo thả giữ nguyên bộ lọc đã áp dụng, giá trị đang nhập và trang hiện tại.

### Thao tác giao dịch

- **Xem** mở hộp thoại chi tiết, gồm mã giao dịch, ngày, tài khoản, số tiền, trạng thái đối soát và mã chuyển nội bộ nếu có.
- **Chèn giao dịch** mở biểu mẫu gồm tài khoản, ngày hạch toán, hướng tiền, số tiền nguyên dương và nội dung. Khi lưu thành công, prototype cập nhật các module bị ảnh hưởng và gắn trạng thái **Chờ đối soát**.

## Quyền và trạng thái

Khi triển khai, áp dụng quyền chức năng và phạm vi tài khoản cho từng module, bộ lọc và thao tác. Che chi tiết đầu chuyển nội bộ ngoài phạm vi quyền theo layout chung. Prototype dùng phiên Chủ hệ thống mô phỏng. Mỗi module hiển thị trạng thái đang tải riêng và thông báo trống khi bộ lọc không có kết quả.

## Nghiệm thu

- Kéo module sang vị trí khác, tải lại trang và kiểm tra thứ tự đã lưu.
- Chỉnh kỳ trên **Biến động số dư** và kiểm tra ba module có bộ lọc còn lại giữ nguyên kết quả.
- Phân trang **Giao dịch gần đây**, sau đó áp dụng bộ lọc **Giao dịch nội bộ gần đây**. Trang đang xem của **Giao dịch gần đây** vẫn giữ nguyên.
- Nhập ngày sai trong một module. Thông báo chỉ xuất hiện trong module đó.
- Lưu một giao dịch mẫu bằng VND và kiểm tra số dư cập nhật, giao dịch có trạng thái **Chờ đối soát**.
