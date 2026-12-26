# MH-12 Báo cáo dòng tiền và xuất dữ liệu

**Truy vết yêu cầu** — FR-02, FR-04, FR-09, FR-14  
**Phạm vi** — MVP

## Mục đích

Giải thích biến động tiền theo tài khoản, thời gian và nguyên tệ.

## Nội dung hiển thị

Bộ lọc kỳ, tài khoản, nguyên tệ và phân loại. Bảng đầu kỳ, tiền vào, tiền ra, cuối kỳ, phí và chuyển nội bộ.

## Chức năng

Mở giao dịch cấu thành và xuất dữ liệu theo quyền. Hiển thị chuyển qua ranh giới nếu phạm vi chỉ có một đầu.

## Trạng thái và phản hồi

- Khi chưa có bản ghi trong phạm vi chọn, hiển thị trạng thái trống tương ứng.
- Khi tải hoặc lưu thất bại, hiển thị lỗi và giữ bộ lọc hoặc dữ liệu nhập khi có thể.
- Chỉ hiển thị thao tác phù hợp với quyền. Truy cập trực tiếp vẫn phải kiểm tra quyền tại API.

## Điều kiện truy cập

Kiểm tra quyền chức năng cho mỗi thao tác. Dữ liệu tài khoản và khách hàng áp dụng theo phạm vi được cấp. Với thay đổi dữ liệu, lưu dấu vết theo yêu cầu nhật ký.

## Nghiệm thu

Màn hình và file xuất có cùng phạm vi và nguyên tệ. Báo cáo thể hiện khoảng trống dữ liệu nếu có.
