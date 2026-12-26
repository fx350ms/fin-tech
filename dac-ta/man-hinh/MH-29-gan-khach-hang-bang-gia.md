# MH-29 Gán khách hàng vào bảng giá

**Truy vết yêu cầu** — FR-19, FR-18, FR-13, FR-14  
**Màn hình cha** — [MH-27 Quản lý bảng giá đổi tệ](MH-27-quan-ly-bang-gia-doi-te.md)

## Bố cục

Hiển thị ở vùng phải màn hình MH-27. Tiêu đề **Khách hàng áp dụng** kèm mã, tên bảng giá đích và số khách đang áp dụng. Mỗi mục có ô chọn, mã, tên khách, trạng thái gán và bảng giá hiện tại. Danh sách xem lại mở trong hộp thoại trước khi xác nhận.

| Bộ lọc | Hành vi |
|---|---|
| Mã hoặc tên khách | Tìm theo mã và một phần tên. Đề xuất tìm không phân biệt chữ hoa/thường và dấu tiếng Việt để tra cứu nhanh. |
| Trạng thái gán | **Tất cả**, **Chưa gán**, **Đã gán bảng này**, **Đã gán bảng khác**. Trạng thái được tính so với bảng giá đích. |
| Bảng giá hiện tại | Bộ lọc bổ sung đề xuất để tìm nhanh khách đang dùng một bảng giá cụ thể. |

## Chức năng

1. **Tra cứu và chọn.** Mặc định hiển thị tất cả khách thuộc phạm vi quyền. Khách đã gán bảng đích được nhận diện và không đưa vào danh sách thay đổi. Chọn từng dòng hoặc tất cả dòng có thể gán trên **trang hiện tại**. Giữ lựa chọn khi lọc hoặc chuyển trang. Hiển thị tổng số đã chọn và nút **Bỏ chọn tất cả**.
2. **Xem lại trước khi lưu.** Hiển thị tên bảng đích, tổng khách được chọn và số khách sẽ chuyển từ bảng khác. Có danh sách xem lại gồm mã, tên, bảng giá hiện tại và bảng giá đích. Cho phép bỏ từng khách khỏi danh sách chọn.
3. **Xác nhận gán.** Máy chủ kiểm tra quyền gán, phạm vi từng khách, tình trạng bảng đích và bảng hiện tại của các khách đã chọn. Đề xuất ghi cả nhóm khách trong một lần. Nếu dữ liệu đã thay đổi hoặc có khách ngoài quyền, báo các dòng cần xem lại trước khi ghi. Gán lại đúng bảng hiện tại không tạo thay đổi lịch sử.
4. **Hiển thị kết quả.** Bảng giá có hiệu lực ngay khi lưu thành công. Danh sách gán và hồ sơ khách cùng phản ánh bảng giá mới. Nhật ký lưu khách, bảng trước và sau, người gán, thời điểm. Áp dụng cùng quy tắc khi đổi bảng giá từ [MH-26 Chi tiết khách hàng](MH-26-chi-tiet-khach-hang.md).

## Nghiệm thu

| Tình huống | Kết quả mong đợi |
|---|---|
| Bảng đích là Đại lý, khách A chưa gán, B đang dùng Đại lý, C đang dùng Tiêu chuẩn | Ba trạng thái hiển thị đúng. Khách C có mã hoặc tên bảng Tiêu chuẩn ở cột bảng hiện tại. |
| Lọc theo tên và trạng thái Đã gán bảng khác | Kết quả thỏa cả hai điều kiện. |
| Chọn khách ở hai trang rồi đổi bộ lọc | Bộ đếm và phần xem lại giữ đủ khách đã chọn. Chọn tất cả trên trang không tự chọn thêm khách ở trang khác. |
| Xác nhận gán khách C sang Đại lý | Hồ sơ khách hiển thị Đại lý ngay. Nhật ký lưu Tiêu chuẩn → Đại lý. |
| Bảng giá của một khách đã thay đổi trong khi đang xem lại | Hệ thống yêu cầu xem lại trạng thái mới trước khi ghi. |
