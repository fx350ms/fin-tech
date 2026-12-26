# MH-25 Tạo khách hàng

**Truy vết yêu cầu** — FR-18, FR-13, FR-14  
**Màn hình cha** — [MH-24 Quản lý khách hàng](MH-24-quan-ly-khach-hang.md)  
**Phạm vi** — Đặc tả cho prototype

## Bố cục

Mở từ nút **Thêm khách hàng** trên danh sách. Dùng layout chung, với đường dẫn **Quản lý khách hàng → Tạo khách hàng**, biểu mẫu thông tin và hai nút **Hủy**, **Lưu khách hàng**.

| Trường | Nhập liệu và kiểm tra |
|---|---|
| Mã khách | Bắt buộc. Cho nhập mã, bỏ khoảng trắng đầu/cuối và kiểm tra duy nhất khi lưu. Nếu trùng, báo lỗi tại trường và giữ các giá trị đã nhập. |
| Tên khách | Bắt buộc. Nhập tên cá nhân hoặc tên đơn vị dùng để tra cứu. Cho phép trùng tên giữa các mã khách khác nhau. |
| Bảng giá (nhóm khách) | Chọn một bảng giá từ các bảng giá người dùng được phép gán. Hiển thị mã và tên bảng giá để phân biệt khi tra cứu. Bảng giá được chọn có hiệu lực khi lưu hồ sơ thành công. Bản prototype đề xuất yêu cầu chọn một bảng giá để hoàn tất luồng. |
| Người xử lý | Người tiếp nhận xử lý, lên đơn cho khách, cho phép chọn nhiều (lấy từ bảng nhân viên)|
| Trạng thái | Trạng thái của khách hàng: hoạt động, tạm ngưng |
| Dịch vụ | Multi choice, lấy từ bảng dịch vụ. Ví dụ: đổi tệ, vận chuyển, thanh toán hộ,... |

Biểu mẫu tạo hồ sơ không có trường nhập số dư. Số dư của khách mới bắt đầu từ 0 VND và 0 RMB trong prototype. Giao dịch được ghi nhận và điều chỉnh đã duyệt làm thay đổi số dư. Nhập số dư đầu kỳ từ file thuộc giai đoạn sau.

## Chức năng

1. Người có quyền thêm khách mở biểu mẫu, nhập mã, tên và chọn bảng giá nếu có quyền gán.
2. Khi lưu, kiểm tra quyền thêm khách, quyền gán bảng giá, trường bắt buộc và mã trùng. Nếu quyền gán được cấp riêng và người tạo chưa có quyền này, đề xuất lưu hồ sơ ở trạng thái **Chưa gán bảng giá** để người có quyền hoàn tất.
3. Lưu thành công thì mở [MH-26 Chi tiết khách hàng](MH-26-chi-tiet-khach-hang.md), thông báo kết quả và hiển thị bảng giá hiện hành. Nút **Hủy** quay về danh sách.

## Nghiệm thu

- Lưu mã KH001, tên khách và bảng giá Đại lý. Chi tiết hiển thị đúng hồ sơ, bảng giá có hiệu lực ngay và số dư hai loại tiền bằng 0.
- Nhập mã đã tồn tại. Hệ thống báo lỗi tại mã khách và giữ tên cùng bảng giá đã chọn.
- Người thiếu quyền gán không thể gán bảng giá từ biểu mẫu hoặc qua truy cập trực tiếp.
