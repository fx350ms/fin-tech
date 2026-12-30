# MH-05 Phân loại giao dịch và quy tắc gợi ý

**Truy vết yêu cầu** — FR-05  
**Phạm vi** — MVP

## Mục đích

Định danh mục đích thu chi, nguồn tiền và đối tác.

## Nội dung hiển thị

Danh sách giao dịch chưa phân loại, danh mục thu chi và quy tắc gợi ý theo nội dung, đối tác hoặc tài khoản.

## Chức năng

Gắn hoặc sửa danh mục, nguồn tiền, khách hàng, tham chiếu và ghi chú. Xem gợi ý trước khi xác nhận.

Định danh nghiệp vụ được quản lý trong [MH-34](MH-34-quan-ly-dinh-danh-giao-dich.md). Áp dụng mặc định theo tài khoản và chiều tiền, hiển thị **Chưa xác định** khi thiếu mặc định. Người có quyền có thể thêm nhanh hoặc đổi định danh trên giao dịch. Quyết định thủ công được giữ khi nguồn khác gửi thêm dữ liệu.

## Trạng thái và phản hồi

- Khi chưa có bản ghi trong phạm vi chọn, hiển thị trạng thái trống tương ứng.
- Khi tải hoặc lưu thất bại, hiển thị lỗi và giữ bộ lọc hoặc dữ liệu nhập khi có thể.
- Chỉ hiển thị thao tác phù hợp với quyền. Truy cập trực tiếp vẫn phải kiểm tra quyền tại API.



[MH-19 Quy tắc phân loại](MH-19-quy-tac-phan-loai.md)

## Điều kiện truy cập

Kiểm tra quyền chức năng cho mỗi thao tác. Dữ liệu tài khoản và khách hàng áp dụng theo phạm vi được cấp. Với thay đổi dữ liệu, lưu dấu vết theo yêu cầu nhật ký.

## Nghiệm thu

Nếu nhiều quy tắc cho kết quả khác nhau, yêu cầu xác nhận. Lưu giá trị trước và sau khi sửa.
