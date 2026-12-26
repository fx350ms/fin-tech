# MH-31 Đối soát sao kê tài khoản

**Truy vết yêu cầu** — FR-06, FR-07, FR-16, FR-20  
**Màn hình cha** — [MH-02 Quản lý tài khoản](MH-02-tai-khoan.md)

## Chức năng

1. **Chọn kỳ và nhập sao kê.** Từ chi tiết tài khoản, hiển thị sẵn ngân hàng, tài khoản, nguyên tệ. Chọn kỳ, tải file, xem trước ánh xạ và lỗi từng dòng theo [MH-06](MH-06-nhap-sao-ke.md). Kiểm tra thông tin tài khoản trên file nếu có và ghi nhận khoảng sao kê thực tế.
2. **So sánh dữ liệu.** Đối chiếu các dòng sao kê với giao dịch chuẩn đã có trong cùng tài khoản và phạm vi thời gian. Ưu tiên mã tham chiếu hoặc định danh đã được xác nhận. Khi thiếu mã chung, dùng hướng, số tiền, nguyên tệ và thời gian để gợi ý. Nhiều ứng viên hoặc chứng cứ yếu cần xác nhận.
3. **Xem kết quả.** Hiển thị số dòng khớp, số ngoại lệ, độ phủ, số dư đầu/cuối kỳ và chênh lệch nếu sao kê có đủ mốc. Mỗi ngoại lệ mở được hai phía đối chiếu, nếu có, để xem mã, thời điểm, số tiền và nguồn.
4. **Xử lý ngoại lệ.** Người có quyền xác nhận liên kết, ghi nhận giao dịch thiếu từ sao kê hoặc chuyển ngoại lệ đi kiểm tra. Lưu lý do và lịch sử. Dùng [MH-10](MH-10-doi-soat.md) cho trạng thái kỳ và [MH-11](MH-11-chot-ky.md) cho duyệt, chốt, mở lại.

## Nhóm chênh lệch

| Kết quả | Ý nghĩa |
|---|---|
| Có trên sao kê | Chưa tìm thấy giao dịch tương ứng trong FinManager. Có thể xác nhận tạo giao dịch từ sao kê theo quyền. |
| Có trên FinManager | Chưa thấy trên sao kê trong phần kỳ có dữ liệu. Kiểm tra thời điểm hạch toán, nguồn và tình trạng giao dịch. |
| Khác dữ liệu | Có ứng viên tham chiếu nhưng lệch số tiền, hướng, nguyên tệ hoặc mốc thời gian cần kiểm tra. |
| Nghi trùng hoặc nhiều ứng viên | Chưa đủ căn cứ để kết luận ghép. Giữ bản ghi hai bên và các ứng viên để kiểm tra. |
| Thiếu độ phủ hoặc lệch số dư | Cảnh báo ở cấp kỳ. Chênh lệch số dư được trình bày riêng với danh sách ngoại lệ từng giao dịch. |

## Nghiệm thu

- Sao kê có khoản 500.000 VND chưa được ghi nhận từ API. Kết quả có dòng **Có trên sao kê**. Sau khi ghi nhận, chạy lại cùng file không tạo thêm giao dịch.
- Kỳ chọn có 30 ngày nhưng sao kê chỉ phủ 20 ngày. Hiển thị khoảng trống 10 ngày và kỳ chưa đủ dữ liệu. Các giao dịch trong phần kỳ chưa được phủ không bị kết luận là có riêng trên FinManager.
- Dữ liệu bổ sung vào kỳ đã chốt được đưa vào xem xét. Quy trình mở lại kỳ áp dụng trước khi thay đổi kết quả đã duyệt.
