# MH-27 Quản lý bảng giá đổi tệ

**Truy vết yêu cầu** — FR-19, FR-18, FR-13, FR-14  
**Bố cục** — [Layout dùng chung](../LAYOUT-DUNG-CHUNG.md)  
**Trạng thái** — Bản phân tích cho prototype

## Mục đích

Quản lý các bảng giá đổi tệ theo nhóm khách. Mỗi nhóm khách là một bảng giá. Một bảng giá có nhiều dòng chi tiết, mỗi dòng áp dụng cho một khoảng giá trị và chứa mức giá theo từng kênh. Khách hàng có tối đa một bảng giá hiện hành.

## Bố cục và chức năng

Prototype bố trí ba vùng trong cùng một màn hình. Khi màn hình hẹp, các vùng chuyển xuống dưới theo thứ tự danh sách, chi tiết và khách hàng.

| Vùng | Nội dung và thao tác |
|---|---|
| Trái | Danh sách bảng giá, tìm theo mã hoặc tên và nút **Thêm mới**. Mỗi mục hiển thị tên, mã, số dòng và số khách đã gán. Mục đang chọn được tô nổi. |
| Giữa | [MH-28 Tạo và sửa bảng giá](MH-28-tao-sua-bang-gia-doi-te.md), gồm thông tin chung ở trên và các khoảng giá ở dưới. Chọn bảng bên trái để xem và sửa ngay tại đây. |
| Phải | [MH-29 Gán khách hàng vào bảng giá](MH-29-gan-khach-hang-bang-gia.md), hiển thị bảng đích, khách đang áp dụng, bộ lọc và thao tác gán. Bảng đích theo bảng đang chọn bên trái. |

Số khách hiển thị theo phạm vi được cấp. Tìm bảng giá bên trái hoặc lọc khách bên phải không làm mất dòng giá đang nhập ở giữa.

## Dữ liệu và phân quyền

| Đối tượng | Nội dung |
|---|---|
| Bảng giá | Định danh nội bộ, mã duy nhất, tên, người và thời điểm tạo/cập nhật. |
| Dòng chi tiết | Định danh riêng, bảng giá cha, mốc Từ, mốc Đến và sáu giá trị theo kênh. |
| Gán khách | Hồ sơ lưu bảng giá hiện hành. Nhật ký lưu bảng giá trước/sau, người thực hiện và thời điểm có hiệu lực. |

Tách các permission **Xem bảng giá**, **Tạo bảng giá**, **Sửa bảng giá và dòng chi tiết**, **Gán hoặc đổi bảng giá cho khách**. Kiểm tra quyền và phạm vi ở màn hình lẫn API. Hai điểm gán tại hồ sơ khách và bảng giá cùng cập nhật một liên kết hiện hành.

## Nghiệm thu

- Tìm một bảng giá theo mã, mở sửa và thấy các dòng đã lưu của đúng bảng.
- Nhân viên có quyền xem nhưng thiếu quyền gán vẫn tra cứu được bảng giá. Thao tác gán bị từ chối khi truy cập trực tiếp.
- Sau khi gán thành công, số khách và bảng giá trên hồ sơ phản ánh kết quả trong phạm vi được cấp.
