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
- Chi tiết khách hàng có thông tin hồ sơ, bảng giá đang áp dụng và hai số dư theo quyền. Người có quyền tương ứng có thể chỉnh hồ sơ, đổi bảng giá hoặc điều chỉnh số dư.

## Chức năng

### Tra cứu và cập nhật hồ sơ

Tìm theo mã hoặc tên, lọc theo bảng giá, phân trang và xem chi tiết. Khi trở về danh sách, giữ bộ lọc và trang đang xem. Người có quyền thêm hoặc sửa có thể lưu hồ sơ trong FinManager. Kiểm tra mã trùng và trường bắt buộc trước khi lưu.

### Nhập khách hàng từ file

Người có quyền nhập tải file lên, xem trước dữ liệu hợp lệ và lỗi từng dòng, rồi xác nhận nhập. Đề xuất mẫu ban đầu gồm mã khách, tên khách và tham chiếu bảng giá. Kiểm tra mã trùng trong file và trong FinManager, trường bắt buộc và bảng giá tham chiếu nếu có. Đề xuất luồng nhập ban đầu tạo hồ sơ mới. Dòng trùng mã được báo để người dùng xử lý. Phạm vi nhập số dư đầu kỳ và cập nhật khách từ file cần chốt riêng.

### Tạo bảng giá và gán khách hàng

- Tạo nhóm khách là tạo một bảng giá. Khi chọn nhóm trong hồ sơ, người dùng đang chọn bảng giá áp dụng cho khách. Đề xuất cho phép mở thao tác **Tạo bảng giá** từ nơi chọn nếu người dùng có quyền tạo bảng giá.
- Có hai điểm gán khách. Tại màn hình bảng giá, chọn khách hàng để gán. Tại hồ sơ khách hàng, chọn bảng giá khi tạo hoặc cập nhật. Hai điểm thao tác cùng cập nhật bảng giá hiện hành trên hồ sơ.
- Bảng giá có hiệu lực ngay khi lưu gán thành công. Khi đổi bảng giá, cả màn hình khách hàng và màn hình bảng giá phản ánh trạng thái mới. Ghi nhật ký khách hàng, bảng giá trước và sau, người thực hiện và thời điểm.
- Cấu trúc dòng giá và cách xử lý giao dịch đã áp giá trước thời điểm đổi sẽ được mô tả trong đặc tả bảng giá.

### Xem và điều chỉnh số dư

Số dư được quản lý trong FinManager. Người có quyền xem số dư xem giá trị theo từng nguyên tệ. Người có quyền điều chỉnh thực hiện thao tác riêng theo loại tiền muốn điều chỉnh. Đề xuất ghi biến động dưới dạng khoản tăng hoặc giảm, có lý do, người thực hiện, thời điểm và số dư trước/sau. Ví dụ, điều chỉnh tăng 150.000 VND khi số dư là −200.000 VND cho kết quả −50.000 VND. Số dư RMB giữ nguyên.

Số dư âm thể hiện công nợ theo số dư nội bộ. Quy tắc liên kết với khoản phải thu từ dịch vụ công nợ riêng vẫn thuộc phần phân tích tích hợp công nợ.

## Phân quyền

| Permission | Phạm vi thao tác |
|---|---|
| Xem khách hàng | Tra cứu hồ sơ trong phạm vi được cấp. |
| Xem số dư khách hàng | Xem cột và chi tiết số dư VND, RMB trong phạm vi được cấp. |
| Thêm, nhập hoặc sửa hồ sơ | Thực hiện theo quyền tương ứng với từng thao tác. |
| Điều chỉnh số dư | Ghi nhận điều chỉnh số dư cho khách trong phạm vi được cấp. |
| Đổi nhóm/bảng giá | Gán hoặc đổi bảng giá từ màn hình khách hoặc màn hình bảng giá. |
| Tạo bảng giá | Cho phép tạo nhóm/bảng giá, kể cả khi mở thao tác từ hồ sơ khách hàng. |

Kiểm tra quyền ở giao diện và API, kể cả truy cập trực tiếp hoặc thay đổi từ màn hình bảng giá. Quyền xem số dư, điều chỉnh và đổi nhóm được cấp độc lập. Cách tổ chức nhóm phụ trách để giới hạn phạm vi dữ liệu cần xác định trong thiết kế phân quyền.

## Nghiệm thu

| Tình huống | Kết quả mong đợi |
|---|---|
| Tạo khách KH001 có số dư +1.500.000 VND và −250,50 RMB | Hiển thị riêng tiền khách đang có bằng VND và nợ khách phải trả bằng RMB. |
| Nhập file có mã hợp lệ và mã trùng | Màn hình xem trước chỉ đúng dòng lỗi. Xác nhận nhập tạo các hồ sơ hợp lệ theo luồng đã chốt. |
| Chọn bảng giá từ hồ sơ khách, rồi đổi từ màn hình bảng giá | Cả hai màn hình hiển thị cùng bảng giá hiện hành ngay sau khi lưu. Lịch sử có thông tin trước và sau. |
| Người dùng có quyền xem số dư nhưng thiếu quyền điều chỉnh hoặc đổi nhóm | Xem được số dư trong phạm vi được cấp. Hai thao tác thay đổi bị từ chối khi gọi trực tiếp. |
| Điều chỉnh +150.000 VND vào số dư −200.000 VND | Số dư VND thành −50.000 VND, số dư RMB giữ nguyên và có lịch sử điều chỉnh. |

## Chi tiết triển khai cần chốt

- Mẫu file, quy tắc nhập số dư đầu kỳ và việc cập nhật khách đã tồn tại từ file.
- Nguồn phát sinh số dư ngoài điều chỉnh thủ công, chứng từ cần lưu và quy trình duyệt nếu có.
- Cách cấp phạm vi khách hàng theo nhóm phụ trách và quy tắc áp giá cho giao dịch cũ.
