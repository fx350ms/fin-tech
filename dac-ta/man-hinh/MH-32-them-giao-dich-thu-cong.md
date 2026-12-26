# MH-32 Thêm giao dịch thủ công

**Truy vết yêu cầu** — FR-05, FR-06, FR-07, FR-15, FR-16, FR-20  
**Màn hình cha** — [MH-02 Quản lý tài khoản](MH-02-tai-khoan.md)

## Chức năng

Mở từ nút **Thêm giao dịch** trên tài khoản. Dùng cho khoản tiền thực tế đã phát sinh và cần ghi nhận vào FinManager.

| Trường | Quy tắc đề xuất |
|---|---|
| Tài khoản và nguyên tệ | Chọn sẵn theo nơi mở biểu mẫu. Nguyên tệ lấy từ tài khoản. |
| Hướng và số tiền | Tiền vào hoặc tiền ra, số tiền dương đúng độ chính xác của nguyên tệ. |
| Ngày hạch toán | Bắt buộc. Phân biệt với thời điểm người dùng nhập. Kiểm tra trạng thái kỳ tương ứng. |
| Nội dung và tham chiếu | Nội dung bắt buộc. Mã tham chiếu ngân hàng, danh mục hoặc chứng từ bổ sung nếu có. |

1. Kiểm tra quyền tạo trên tài khoản, kỳ và các bản ghi có dấu hiệu trùng. Nếu đủ căn cứ đã tồn tại, dẫn tới giao dịch hiện có. Nếu nghi trùng, yêu cầu xử lý trước khi ghi.
2. Sau khi lưu, hiển thị một giao dịch nguồn **Thủ công** với trạng thái **Chờ đối soát**. Tác vụ lưu lại cùng yêu cầu không tạo giao dịch thứ hai. Nếu tài khoản có mốc số dư phù hợp, số dư tính toán phản ánh giao dịch đã ghi nhận; mốc số dư xác nhận của ngân hàng giữ theo nguồn xác nhận.
3. Khi sao kê hoặc API đến sau, ghép vào giao dịch đã có theo quy trình đối soát. Ghi nhật ký người tạo, ngày nhập và tham chiếu thay đổi. Kỳ đã chốt cần xử lý theo luồng mở lại hoặc ghi nhận ngoại lệ chờ xem xét.

## Nghiệm thu

- Thêm khoản tiền vào 500.000 VND cho tài khoản A. Lịch sử A có một dòng thủ công chờ đối soát, và số dư tính toán tăng đúng 500.000 VND nếu có mốc tính phù hợp.
- Sao kê sau đó xác nhận cùng khoản. Hai bản ghi nguồn liên kết với một giao dịch chuẩn và báo cáo chỉ tính một lần.
- Người thiếu quyền tạo hoặc không có quyền trên tài khoản không thể lưu. Quy tắc duyệt bổ sung đối với giao dịch nhập tay cần được chốt theo quy trình vận hành.
