# MH-26 Chi tiết khách hàng

**Truy vết yêu cầu** — FR-18, FR-13, FR-14, FR-15  
**Màn hình cha** — [MH-24 Quản lý khách hàng](MH-24-quan-ly-khach-hang.md)  
**Phạm vi** — Đặc tả cho prototype

## Bố cục

Tiêu đề dùng tên và mã khách. Có đường dẫn về danh sách và các nút **Sửa hồ sơ** và **Đổi bảng giá** theo permission. Nội dung chia thành ba vùng.

| Vùng | Nội dung |
|---|---|
| Thông tin khách hàng | Mã khách, tên khách, bảng giá hiện hành và số dư VND, RMB. Hiển thị mốc cập nhật số dư và thời điểm gán bảng giá khi có dữ liệu. |
| Thống kê tổng hợp | Theo từng nguyên tệ, hiển thị số dư hiện tại, số tiền khách đang có, số nợ còn phải trả, tổng phát sinh tăng, tổng phát sinh giảm và số lượng giao dịch đã ghi nhận trong kỳ chọn. |
| Lịch sử giao dịch | Danh sách phát sinh đã ghi nhận gắn với khách. Mở được chứng từ hoặc giao dịch nguồn theo quyền. |

## Chức năng

### Xem thông tin và thống kê

- Tách hai khối VND và RMB. Số tiền khách đang có bằng số dư nếu số dư dương và bằng 0 trong các trường hợp còn lại. Số nợ còn phải trả bằng trị tuyệt đối của số dư âm và bằng 0 trong các trường hợp còn lại.
- Hiển thị số dư hiện tại theo mốc cập nhật. Bộ lọc kỳ dùng cho tổng phát sinh và số lượng giao dịch. Ví dụ, số dư −250,50 RMB hiển thị số tiền đang có 0 RMB và số nợ 250,50 RMB.
- Phát sinh tăng/giảm lấy từ các biến động số dư đã ghi nhận.
- **Sửa hồ sơ** cập nhật thông tin khách. **Đổi bảng giá** có hiệu lực ngay khi lưu theo quy tắc tại MH-24.

### Lịch sử giao dịch

| Thành phần | Mô tả |
|---|---|
| Bộ lọc | Từ ngày, đến ngày, nguyên tệ, loại phát sinh và mã giao dịch hoặc tham chiếu. |
| Các cột | Ngày ghi nhận, mã giao dịch hoặc chứng từ, nội dung, loại phát sinh, nguyên tệ, số tiền tăng/giảm, số dư sau giao dịch và nguồn. |
| Thao tác | Mới nhất trước, phân trang, xem chi tiết và mở giao dịch nguồn nếu có quyền. Số dư sau giao dịch tính theo thứ tự ghi nhận của toàn bộ lịch sử cùng nguyên tệ. |
| Trạng thái | Đang tải, chưa có giao dịch, không khớp bộ lọc hoặc lỗi tải. |

Việc ghi nhận lại cùng một giao dịch nguồn không làm tăng số dư lần thứ hai. Cách xác định giao dịch đủ điều kiện làm thay đổi số dư và khóa tham chiếu cụ thể được xác định khi thiết kế luồng giao dịch.

## Phân quyền

Kiểm tra quyền truy cập hồ sơ và phạm vi khách. Áp dụng quyền xem số dư cho các thẻ tổng hợp và các trường tài chính trong lịch sử. Kiểm tra quyền xem giao dịch nguồn khi mở chi tiết. Quyền đổi bảng giá được cấp riêng theo thao tác.

## Nghiệm thu

- Khách có +1.500.000 VND và −250,50 RMB. Chi tiết hiển thị đúng tiền đang có và nợ phải trả theo từng nguyên tệ.
- Lọc lịch sử theo RMB và một khoảng ngày. Kết quả chỉ gồm giao dịch phù hợp, số dư hiện tại vẫn theo mốc cập nhật của hồ sơ.
