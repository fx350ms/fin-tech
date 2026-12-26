# MH-13 Đồng bộ công nợ từ API

**Truy vết yêu cầu** — FR-10  
**Phạm vi** — Chờ phân tích chuyên sâu

## Mục đích

Theo dõi việc nhận dữ liệu công nợ từ dịch vụ nguồn.

## Nội dung hiển thị

Trạng thái tích hợp, thời điểm thành công gần nhất, số bản ghi và lỗi đồng bộ.

## Chức năng

Theo dõi và chạy lại theo quyền được cấp. Hợp đồng API, lịch đồng bộ và chiều dữ liệu chờ phân tích.

## Trạng thái và phản hồi

- Khi chưa có bản ghi trong phạm vi chọn, hiển thị trạng thái trống tương ứng.
- Khi tải hoặc lưu thất bại, hiển thị lỗi và giữ bộ lọc hoặc dữ liệu nhập khi có thể.
- Chỉ hiển thị thao tác phù hợp với quyền. Truy cập trực tiếp vẫn phải kiểm tra quyền tại API.

## Điều kiện truy cập

Kiểm tra quyền chức năng cho mỗi thao tác. Dữ liệu tài khoản và khách hàng áp dụng theo phạm vi được cấp. Với thay đổi dữ liệu, lưu dấu vết theo yêu cầu nhật ký.

## Nghiệm thu

Khi lỗi, giữ dữ liệu thành công gần nhất và thể hiện mốc cùng trạng thái lỗi.
