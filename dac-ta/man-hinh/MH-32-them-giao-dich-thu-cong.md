# MH-32 Thêm giao dịch thủ công

**Truy vết yêu cầu** — FR-05, FR-06, FR-07, FR-15, FR-16, FR-20, FR-23  
**Màn hình cha** — [MH-02 Quản lý tài khoản](MH-02-tai-khoan.md)

## Chức năng

Mở từ nút **Thêm giao dịch** trên tài khoản. Dùng cho khoản tiền thực tế đã phát sinh và cần ghi nhận vào FinManager.

| Trường | Quy tắc đề xuất |
|---|---|
| Tài khoản và nguyên tệ | Chọn sẵn theo nơi mở biểu mẫu. Nguyên tệ lấy từ tài khoản. |
| Hướng và số tiền | Tiền vào hoặc tiền ra, số tiền dương đúng độ chính xác của nguyên tệ. |
| Ngày hạch toán | Bắt buộc. Phân biệt với thời điểm người dùng nhập. Kiểm tra trạng thái kỳ tương ứng. |
| Nội dung và tham chiếu | Nội dung bắt buộc. Mã tham chiếu ngân hàng, mã giao dịch nguồn, định danh, khách hàng và chứng từ nếu có. |

1. Kiểm tra quyền tạo trên tài khoản, kỳ và các bản ghi có dấu hiệu trùng. Nếu đủ căn cứ đã tồn tại, dẫn tới giao dịch hiện có. Nếu nghi trùng, yêu cầu xử lý trước khi ghi.
2. Khi trình duyệt, hiển thị giao dịch nguồn **Tạo trên hệ thống** với trạng thái **Chờ duyệt**. Sau khi duyệt theo [MH-35](MH-35-duyet-giao-dich.md), giao dịch được ghi nhận và có thể tiếp tục **Chờ đối soát** nếu chưa khớp nguồn. Số dư tính toán chỉ phản ánh giao dịch đã ghi nhận từ mốc phù hợp.
3. Khi sao kê hoặc API đến sau, ghép vào giao dịch đã có theo quy trình đối soát. Ghi nhật ký người tạo, ngày nhập và tham chiếu thay đổi. Kỳ đã chốt cần xử lý theo luồng mở lại hoặc ghi nhận ngoại lệ chờ xem xét.

## Nghiệm thu

- Thêm khoản tiền vào 500.000 VND cho tài khoản A. Khi chờ duyệt, số dư giữ nguyên. Sau duyệt, lịch sử A có một giao dịch đã ghi nhận và số dư tính toán tăng đúng 500.000 VND nếu có mốc phù hợp.
- Sao kê sau đó xác nhận cùng khoản. Hai bản ghi nguồn liên kết với một giao dịch chuẩn và báo cáo chỉ tính một lần.
- Người thiếu quyền tạo hoặc không có quyền trên tài khoản không thể lưu. Người thiếu quyền duyệt không thể hoàn tất ghi nhận.
