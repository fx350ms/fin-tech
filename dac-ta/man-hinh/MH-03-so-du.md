# MH-03 Tra cứu số dư và mốc xác nhận

**Truy vết yêu cầu** — FR-02, FR-03  
**Phạm vi** — MVP

## Mục đích

Xác định số dư hiện tại và tại ngày chọn.

## Nội dung hiển thị

Hiển thị số dư tại mốc ngân hàng xác nhận, số dư tính toán, nguồn chứng từ và khoảng trống dữ liệu.

## Chức năng

Chọn tài khoản hoặc nguyên tệ và ngày xem. Mở chi tiết mốc và giao dịch sau mốc.

- Khi sao kê và notify cho số dư khác nhau tại cùng mốc của cùng số tài khoản và nguyên tệ, dùng **số dư sao kê** làm chuẩn. Lưu giá trị notify và ghi chênh lệch để đối soát. Mốc notify mới hơn có thể được hiển thị riêng theo nguồn và thời điểm.
- Tính số dư từ mốc chuẩn hợp lệ và các giao dịch đã ghi nhận sau mốc. Khoản đã nằm trong số dư sau giao dịch hoặc số dư cuối kỳ không được cộng lần nữa. Nếu chưa có mốc sao kê, hiển thị số dư theo nguồn hiện có và trạng thái chưa đối soát.
- Tổng hợp theo từng số tài khoản độc lập và nguyên tệ. Phạm vi hiện tại theo dõi số dư, dùng chung cách trình bày cho tài khoản gốc và tài khoản phụ.

## Trạng thái và phản hồi

- Khi chưa có bản ghi trong phạm vi chọn, hiển thị trạng thái trống tương ứng.
- Khi tải hoặc lưu thất bại, hiển thị lỗi và giữ bộ lọc hoặc dữ liệu nhập khi có thể.
- Chỉ hiển thị thao tác phù hợp với quyền. Truy cập trực tiếp vẫn phải kiểm tra quyền tại API.

## Điều kiện truy cập

Kiểm tra quyền chức năng cho mỗi thao tác. Dữ liệu tài khoản và khách hàng áp dụng theo phạm vi được cấp. Với thay đổi dữ liệu, lưu dấu vết theo yêu cầu nhật ký.

## Nghiệm thu

Thiếu mốc hoặc thiếu dữ liệu được thể hiện rõ. Tài khoản không có số dư khả dụng được nêu cạnh tổng.

Sao kê xác nhận 100.000 VND tại cuối ngày, notify báo 105.000 VND tại cùng mốc. Dùng 100.000 VND làm chuẩn và hiển thị chênh lệch 5.000 VND. Nếu sau mốc có khoản thu đã ghi nhận 20.000 VND thì số dư tính toán là 120.000 VND.
