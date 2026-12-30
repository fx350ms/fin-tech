# MH-36 Thống kê giao dịch

**Truy vết yêu cầu** — FR-04, FR-05, FR-14, FR-24  
**Liên quan** — [MH-04 Tra cứu giao dịch](MH-04-giao-dich.md) · [MH-12 Báo cáo dòng tiền](MH-12-bao-cao.md)

## Bố cục

Bộ lọc gồm kỳ hạch toán, tài khoản ngân hàng hoặc tài khoản phụ, nguyên tệ, khách hàng, định danh, loại giao dịch và nguồn. Chọn một chiều thống kê để xem bảng tổng hợp. Mỗi dòng có số giao dịch, tổng tiền vào và tổng tiền ra theo nguyên tệ, cùng liên kết mở danh sách cấu thành.

Biểu đồ **Dòng thời gian số dư** xuất hiện khi chọn đúng một tài khoản. Mỗi điểm là số dư sau một giao dịch đã ghi nhận, xếp theo thời gian và mã nội bộ. Đoạn hướng tới giao dịch tiền vào màu xanh, tiền ra màu đỏ. Nếu số dư sau của giao dịch trước khác số dư trước của giao dịch sau, hoặc thiếu một trong hai mốc, dùng nét đứt màu cam. Xem [đặc tả biểu đồ tham khảo](../../transaction-timeline-chart-spec.md).

Người dùng có thể phóng ngang, cuộn, xem tooltip và mở chi tiết để bổ sung mã tham chiếu, mã giao dịch hoặc nội dung. Nút **+ Chèn GD** điền trước thông tin từ hai giao dịch liền kề. Giao dịch bù do người dùng nhập phải qua [MH-35 Duyệt giao dịch](MH-35-duyet-giao-dich.md). Sau duyệt, hệ thống tính lại đoạn đứt từ các số dư đã ghi nhận. Nếu hai giao dịch có cùng thời điểm và chưa thể đặt giao dịch bù đúng thứ tự, cần kiểm tra lại thứ tự nguồn.

## Chức năng

| Chiều thống kê | Cách nhóm |
|---|---|
| Theo khách hàng | Theo khách đã xác định. Giao dịch chưa gán vào nhóm **Chưa xác định khách hàng**. |
| Theo phân loại | Theo định danh nghiệp vụ hiện hành, gồm nhóm **Chưa xác định**. |
| Theo loại giao dịch | Theo chiều **Tiền vào** hoặc **Tiền ra**. Có bộ lọc riêng **Chuyển nội bộ đã ghép** để xem giao dịch có cặp đã xác nhận. |
| Theo nguồn | Mặc định nhóm theo **nguồn ghi nhận**, tức nguồn dùng khi giao dịch chuẩn được ghi nhận. Theo dõi riêng **các nguồn liên kết** để đánh giá mức độ đối chiếu, gồm API ngân hàng, notify điện thoại, Excel sao kê và tạo trên hệ thống. |

### Quy tắc tính

- Tổng tài chính dựa trên giao dịch chuẩn đã ghi nhận trong phạm vi quyền. Một giao dịch được tính một lần trong tổng chung. Tách tiền vào và tiền ra, giữ nguyên VND và RMB, không quy đổi. Giao dịch chờ duyệt và các ngoại lệ được thống kê riêng theo trạng thái nếu cần.
- Giao dịch có nhiều nguồn liên kết có thể xuất hiện ở nhiều nhóm khi xem độ phủ nguồn. Hiển thị nhãn **Có nguồn liên kết**, kèm tổng giao dịch duy nhất. Chế độ **Nguồn ghi nhận** chia mỗi giao dịch vào đúng một nhóm.
- Xem theo tài khoản vẫn giữ hai đầu chuyển nội bộ. Khi xem dòng tiền với bên ngoài, phần gốc đã ghép được xử lý theo MH-12. Định danh **Chuyển nội bộ** đứng riêng không xác nhận đã ghép.
- Áp dụng cùng bộ lọc, nguyên tệ và phạm vi quyền khi mở chi tiết hoặc xuất báo cáo. Đề xuất báo cáo phân loại và khách hàng dùng giá trị hiện hành. Cách lưu ảnh chụp báo cáo theo kỳ, nếu cần, chờ xác nhận.

## Nghiệm thu

- Một khoản +500.000 VND đến từ API và bổ sung Excel sau đối soát. Tổng chung và nhóm nguồn ghi nhận API có 1 giao dịch. Chế độ nguồn liên kết thấy khoản này ở cả API và Excel, tổng duy nhất vẫn là 1.
- Một khách có giao dịch +500.000 VND và −250 RMB. Báo cáo hiển thị riêng tiền vào VND và tiền ra RMB.
- Khoản chưa gán khách và chưa định danh xuất hiện trong nhóm tương ứng. Sau khi gán, bộ lọc và danh sách chi tiết phản ánh giá trị mới.
