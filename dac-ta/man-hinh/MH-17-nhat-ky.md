# MH-17 Tra cứu nhật ký nghiệp vụ

**Truy vết yêu cầu** — FR-15, FR-16  
**Phạm vi** — MVP

## Mục đích

Truy vết các tác vụ ảnh hưởng giao dịch, phân quyền và đối soát.

## Nội dung hiển thị

Bộ lọc thời gian, người thực hiện, tài khoản, hành động và đối tượng. Chi tiết gồm trước/sau và lý do khi có.

## Chức năng

Tra cứu lô nhập, thay đổi phân loại, ghép/tách, xử lý ngoại lệ, duyệt và mở lại kỳ theo quyền.

## Trạng thái và phản hồi

- Khi chưa có bản ghi trong phạm vi chọn, hiển thị trạng thái trống tương ứng.
- Khi tải hoặc lưu thất bại, hiển thị lỗi và giữ bộ lọc hoặc dữ liệu nhập khi có thể.
- Chỉ hiển thị thao tác phù hợp với quyền. Truy cập trực tiếp vẫn phải kiểm tra quyền tại API.

## Điều kiện truy cập

Kiểm tra quyền chức năng cho mỗi thao tác. Dữ liệu tài khoản và khách hàng áp dụng theo phạm vi được cấp. Với thay đổi dữ liệu, lưu dấu vết theo yêu cầu nhật ký.

## Nghiệm thu

Bản ghi truy về được đối tượng liên quan và không lộ dữ liệu ngoài phạm vi.
