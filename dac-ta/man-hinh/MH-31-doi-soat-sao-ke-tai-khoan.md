# MH-31 Đối soát sao kê tài khoản

**Truy vết yêu cầu** — FR-06, FR-07, FR-16, FR-20, FR-23  
**Màn hình cha** — [MH-02 Quản lý tài khoản](MH-02-tai-khoan.md)

## Chức năng

1. **Chọn kỳ và nhập sao kê.** Từ chi tiết tài khoản, hiển thị sẵn ngân hàng, tài khoản, nguyên tệ. Chọn kỳ, tải file, xem trước ánh xạ và lỗi từng dòng theo [MH-06](MH-06-nhap-sao-ke.md). Kiểm tra thông tin tài khoản trên file nếu có và ghi nhận khoảng sao kê thực tế.
2. **So sánh dữ liệu.** Đối chiếu các dòng sao kê với giao dịch chuẩn đã có trong cùng tài khoản và phạm vi thời gian. Ưu tiên mã tham chiếu hoặc định danh đã được xác nhận. Khi thiếu mã chung, dùng hướng, số tiền, nguyên tệ và thời gian để gợi ý. Nhiều ứng viên hoặc chứng cứ yếu cần xác nhận.
3. **Xem kết quả.** Hiển thị số dòng khớp, số ngoại lệ, độ phủ, số dư đầu/cuối kỳ và chênh lệch nếu sao kê có đủ mốc. Khi sao kê và notify lệch số dư tại cùng mốc, lấy số dư sao kê làm chuẩn. Mỗi ngoại lệ mở được hai phía đối chiếu để xem mã, thời điểm, số tiền và nguồn.
4. **Bổ sung mã từ sao kê.** Với cặp đã xác nhận cùng giao dịch, hiển thị mã tham chiếu và mã giao dịch sao kê cạnh giá trị hiện có. Cho phép điền mã còn thiếu vào giao dịch chuẩn, liên kết bản ghi sao kê và ghi nguồn, người thao tác, thời điểm. Nếu mã hiện tại khác, đưa vào xử lý xung đột để người có quyền xác nhận. Giữ nguyên dữ liệu gốc của từng nguồn.
5. **Bổ sung giao dịch thiếu.** Người có quyền chọn dòng thiếu, kiểm tra tài khoản, ngày, chiều, số tiền và mã nguồn, sau đó tạo giao dịch chờ duyệt theo [MH-35](MH-35-duyet-giao-dich.md). Kiểm tra lại trùng tại lúc tạo và lúc duyệt. Nếu cùng giao dịch được nguồn khác ghi nhận trong lúc chờ, đưa hai bản ghi ra đối chiếu trước khi hoàn tất duyệt.
6. **Xử lý giao dịch nghi sai hoặc thừa.** Hiển thị hai phương án **Xóa giao dịch** và **Thêm giao dịch mới**. Người có quyền xem hai phía, chọn thao tác phù hợp và ghi lý do. Nếu cần thay thế giao dịch sai, lưu liên kết giữa giao dịch cũ và giao dịch mới. Giao dịch mới tạo từ thao tác này vào luồng trình duyệt. Dùng [MH-10](MH-10-doi-soat.md) cho trạng thái kỳ và [MH-11](MH-11-chot-ky.md) nếu phải mở lại kỳ.

## Quyền và lưu vết xử lý

- Cấp quyền **Xóa giao dịch** và **Duyệt giao dịch** riêng theo phạm vi tài khoản. Kiểm tra quyền trên giao dịch được chọn trước khi lưu thao tác. Việc duyệt tự động từ API và notify tuân theo [MH-35](MH-35-duyet-giao-dich.md).
- Đề xuất xóa khỏi số liệu đang tính và giữ bản ghi, nguồn, người xử lý, lý do và thời điểm để truy vết. Khi giao dịch đã ghi nhận bị xóa, tính lại phần ảnh hưởng đến số dư và báo cáo, vẫn giữ mốc sao kê làm chuẩn. Sự kiện gửi lại của khoản đã xử lý cần được nhận biết để tránh tự ghi nhận lại.
- Với kỳ đã chốt, cập nhật kết quả kỳ sau khi mở lại được phê duyệt. Khi giao dịch thay thế còn chờ duyệt, hiển thị trạng thái riêng để người xử lý theo dõi.

## Nhóm chênh lệch

| Kết quả | Ý nghĩa |
|---|---|
| Thiếu trong FinManager | Có trên sao kê nhưng chưa tìm thấy giao dịch tương ứng. Có thể tạo giao dịch từ sao kê để trình duyệt. |
| Thừa so với sao kê | Có trên FinManager nhưng chưa thấy trên sao kê trong phần kỳ có dữ liệu. Kiểm tra thời điểm hạch toán, nguồn và trạng thái giao dịch. |
| Sai hoặc lệch dữ liệu | Có ứng viên tham chiếu nhưng khác số tiền, hướng, nguyên tệ, tài khoản hoặc mốc thời gian cần kiểm tra. |
| Nghi trùng hoặc nhiều ứng viên | Chưa đủ căn cứ để kết luận ghép. Giữ bản ghi hai bên và các ứng viên để kiểm tra. |
| Thiếu độ phủ hoặc lệch số dư | Cảnh báo ở cấp kỳ. Chênh lệch số dư được trình bày riêng với danh sách ngoại lệ từng giao dịch. |

## Nghiệm thu

- Sao kê có khoản 500.000 VND chưa được ghi nhận từ API. Kết quả có dòng **Thiếu trong FinManager**. Tạo giao dịch đưa vào chờ duyệt. Sau khi duyệt, chạy lại cùng file không tạo thêm giao dịch.
- Một giao dịch notify đã khớp về nội dung có mã giao dịch bổ sung từ Excel. Xác nhận liên kết chỉ bổ sung mã và nguồn, số dư và số lượng giao dịch giữ nguyên.
- Người có quyền xóa khoản sai và thêm khoản thay thế. Khoản mới được tính sau khi duyệt. Nhật ký truy được cả hai giao dịch và nguồn sao kê.
- Kỳ chọn có 30 ngày nhưng sao kê chỉ phủ 20 ngày. Hiển thị khoảng trống 10 ngày và kỳ chưa đủ dữ liệu. Các giao dịch trong phần kỳ chưa được phủ không bị kết luận là có riêng trên FinManager.
- Dữ liệu bổ sung vào kỳ đã chốt được đưa vào xem xét. Quy trình mở lại kỳ áp dụng trước khi thay đổi kết quả đã duyệt.
