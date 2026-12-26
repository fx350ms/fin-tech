# MH-24 Quản lý khách hàng

**Truy vết yêu cầu** — FR-18, FR-13, FR-14  
**Bố cục** — [Layout dùng chung](../LAYOUT-DUNG-CHUNG.md)

## Mục đích

Tạo, nhập và quản lý hồ sơ khách hàng trực tiếp trong FinManager. Người dùng tra cứu số dư VND, RMB và bảng giá đang áp dụng cho từng khách theo quyền được cấp.

## Thông tin khách hàng

| Trường | Quy tắc |
|---|---|
| Mã khách | Bắt buộc, duy nhất trong FinManager. Dùng để tìm kiếm và đối chiếu khi nhập file. Đề xuất bỏ khoảng trắng đầu và cuối trước khi kiểm tra trùng. |
| Tên khách | Bắt buộc. Cho phép trùng tên khi mã khách khác nhau. |
| Số dư VND | Giá trị dương là số tiền khách đang có. Giá trị âm là công nợ khách còn phải trả theo VND. Bằng 0 là số dư bằng 0. |
| Số dư RMB | Áp dụng cùng quy tắc dấu theo RMB. Hai số dư được lưu và hiển thị riêng theo nguyên tệ. |
| Nhóm khách (bảng giá) | Mỗi nhóm chính là một bảng giá. Hồ sơ hiển thị bảng giá hiện hành đang gán cho khách. |

Ví dụ, khách có số dư **+1.500.000 VND** và **−250,50 RMB** đang có 1.500.000 VND và còn nợ 250,50 RMB. Giữ nguyên hai giá trị trong danh sách và chi tiết. Dữ liệu chưa xác lập được ghi rõ trong cột tương ứng.

## Bố cục màn hình

- Tiêu đề **Quản lý khách hàng** với các nút **Thêm khách hàng** và **Nhập khách hàng** theo quyền.
- Bộ lọc **Mã hoặc tên khách** và **Bảng giá**. Danh sách gồm mã khách, tên khách, số dư VND, số dư RMB, bảng giá và thao tác.
- Nút **Thêm khách hàng** mở [MH-25 Tạo khách hàng](MH-25-tao-khach-hang.md). Chọn một dòng để mở [MH-26 Chi tiết khách hàng](MH-26-chi-tiet-khach-hang.md), gồm hồ sơ, thống kê tổng hợp và lịch sử giao dịch.

## Chức năng

### Tra cứu và cập nhật hồ sơ

Tìm theo mã hoặc tên, lọc theo bảng giá, phân trang và xem chi tiết. Khi trở về danh sách, giữ bộ lọc và trang đang xem. Người có quyền thêm hoặc sửa có thể lưu hồ sơ trong FinManager. Kiểm tra mã trùng và trường bắt buộc trước khi lưu.

### Nhập khách hàng từ file

Nhập khách hàng từ file thuộc giai đoạn sau. Giai đoạn prototype ưu tiên tạo hồ sơ, xem chi tiết, thống kê và lịch sử giao dịch.

### Tạo bảng giá và gán khách hàng

- Tạo nhóm khách là tạo một bảng giá. Khi chọn nhóm trong hồ sơ, người dùng đang chọn bảng giá áp dụng cho khách. Đề xuất cho phép mở thao tác **Tạo bảng giá** từ nơi chọn nếu người dùng có quyền tạo bảng giá.
- Có hai điểm gán khách. Tại màn hình bảng giá, chọn khách hàng để gán. Tại hồ sơ khách hàng, chọn bảng giá khi tạo hoặc cập nhật. Hai điểm thao tác cùng cập nhật bảng giá hiện hành trên hồ sơ.
- Bảng giá có hiệu lực ngay khi lưu gán thành công. Khi đổi bảng giá, cả màn hình khách hàng và màn hình bảng giá phản ánh trạng thái mới. Ghi nhật ký khách hàng, bảng giá trước và sau, người thực hiện và thời điểm.
- Xem [cấu trúc và quy tắc dòng giá](MH-28-tao-sua-bang-gia-doi-te.md) và [luồng gán khách từ bảng giá](MH-29-gan-khach-hang-bang-gia.md). Cách áp giá cho giao dịch cũ chờ xác nhận.

### Xem số dư

Số dư thay đổi khi giao dịch được ghi nhận. Điều chỉnh thủ công chỉ ảnh hưởng số dư sau khi được duyệt. Xem lịch sử biến động đã ghi nhận tại [MH-26 Chi tiết khách hàng](MH-26-chi-tiet-khach-hang.md).

Số dư âm thể hiện công nợ theo số dư nội bộ. Quy tắc liên kết với khoản phải thu từ dịch vụ công nợ riêng vẫn thuộc phần phân tích tích hợp công nợ.

## Phân quyền

| Permission | Phạm vi thao tác |
|---|---|
| Xem khách hàng | Tra cứu hồ sơ trong phạm vi được cấp. |
| Xem số dư khách hàng | Xem cột và chi tiết số dư VND, RMB trong phạm vi được cấp. |
| Thêm, nhập hoặc sửa hồ sơ | Thực hiện theo quyền tương ứng với từng thao tác. |
| Đổi nhóm/bảng giá | Gán hoặc đổi bảng giá từ màn hình khách hoặc màn hình bảng giá. |
| Tạo bảng giá | Cho phép tạo nhóm/bảng giá, kể cả khi mở thao tác từ hồ sơ khách hàng. |

Kiểm tra quyền ở giao diện và API, kể cả truy cập trực tiếp hoặc thay đổi từ màn hình bảng giá. Quyền xem số dư và đổi nhóm được cấp độc lập. Cách tổ chức nhóm phụ trách để giới hạn phạm vi dữ liệu cần xác định trong thiết kế phân quyền.

## Nghiệm thu

| Tình huống | Kết quả mong đợi |
|---|---|
| Tạo khách KH001 có số dư +1.500.000 VND và −250,50 RMB | Hiển thị riêng tiền khách đang có bằng VND và nợ khách phải trả bằng RMB. |
| Chọn bảng giá từ hồ sơ khách, rồi đổi từ màn hình bảng giá | Cả hai màn hình hiển thị cùng bảng giá hiện hành ngay sau khi lưu. Lịch sử có thông tin trước và sau. |
| Người dùng có quyền xem số dư nhưng thiếu quyền đổi nhóm | Xem được số dư trong phạm vi được cấp. Thao tác đổi nhóm bị từ chối khi gọi trực tiếp. |

## Chi tiết triển khai cần chốt

- Giai đoạn sau sẽ xác định mẫu file, quy tắc nhập số dư đầu kỳ và việc cập nhật khách đã tồn tại từ file.
- Điều kiện ghi nhận giao dịch vào số dư, số cấp duyệt và chứng từ bắt buộc cho điều chỉnh thủ công.
- Cách cấp phạm vi khách hàng theo nhóm phụ trách và quy tắc áp giá cho giao dịch cũ.
