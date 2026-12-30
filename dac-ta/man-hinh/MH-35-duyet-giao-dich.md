# MH-35 Duyệt giao dịch

**Truy vết yêu cầu** — FR-13, FR-14, FR-15, FR-16, FR-23  
**Phạm vi** — Duyệt thủ công giao dịch tạo trên hệ thống và bổ sung từ Excel sao kê. Duyệt tự động giao dịch nhận từ API ngân hàng và notify điện thoại khi đủ điều kiện.

## Bố cục

Danh sách chờ duyệt có bộ lọc tài khoản, kỳ, nguồn, lô nhập và trạng thái. Hiển thị ngày, số tài khoản ngân hàng, chiều tiền, số tiền và nguyên tệ, khách hàng nếu đã xác định, người trình và nguồn. Chi tiết có chứng từ nguồn, kết quả kiểm tra trùng, lịch sử và nút **Duyệt**, **Từ chối** theo quyền.

## Chức năng

| Bước | Kết quả |
|---|---|
| Lưu và trình | Người lập kiểm tra thông tin và trình duyệt. Giao dịch chuyển **Chờ duyệt**. Có thể trình từ biểu mẫu hoặc kết quả đối soát. |
| Duyệt | Người có quyền xem chứng từ, xác nhận tài khoản, nguyên tệ, số tiền, ngày hạch toán và kiểm tra trùng. Giao dịch chuyển **Đã ghi nhận** khi xử lý thành công. |
| Từ chối | Ghi lý do và trạng thái **Từ chối**. Hồ sơ được lưu để người lập tra cứu hoặc chỉnh và trình lại theo quyền. |
| Phát hiện giao dịch đã tồn tại | Tạm dừng duyệt mới. Nếu xác nhận cùng một khoản, liên kết nguồn hoặc xử lý hồ sơ trùng, giữ một giao dịch chuẩn và một lần ghi biến động. |

- Tách quyền lập, trình và duyệt theo tài khoản. Đề xuất một cấp duyệt để minh họa và tách người lập khỏi người duyệt. Số cấp, quyền tự duyệt và duyệt theo lô cần chốt. Duyệt mỗi giao dịch và duyệt hai cấp để chốt kỳ là hai quy trình riêng.
- Giao dịch chờ duyệt hoặc bị từ chối nằm ở danh sách tác nghiệp. Giao dịch tạo trên hệ thống hoặc bổ sung từ sao kê chỉ ảnh hưởng số dư và báo cáo sau duyệt.
- **API ngân hàng và notify điện thoại:** Khi đã xác định đúng tài khoản và giao dịch được xác định là duy nhất, hệ thống **tự động duyệt, ghi nhận và cập nhật số dư** trong cùng thao tác. Kiểm tra trùng trong phạm vi đúng số tài khoản và nguyên tệ, dựa trên thời gian, số tiền theo chiều, số dư sau giao dịch và mã giao dịch nếu có. Nếu cùng khoản đã ghi nhận, chỉ liên kết thêm nguồn. Nếu thiếu dữ liệu để kết luận hoặc có xung đột, đưa vào danh sách cần xử lý, giữ số dư đến khi có kết quả.
- Mọi thao tác **duyệt thủ công** và **xóa giao dịch** được kiểm tra theo permission riêng và phạm vi tài khoản. Nhật ký phân biệt quyết định của người dùng với duyệt tự động của hệ thống.
- Kiểm tra lại phạm vi và kỳ đã chốt khi duyệt. Ghi quyết định và biến động trong cùng thao tác. Một lần gửi lại yêu cầu duyệt giữ nguyên kết quả đã xử lý.
- Trạng thái đối soát theo nguồn được lưu riêng. Nếu giao dịch mới đã có bản ghi sao kê làm căn cứ, có thể xác nhận khớp sao kê đồng thời khi xử lý xong. Giao dịch nhập tay đã duyệt vẫn có thể chờ đối soát.

## Nghiệm thu

- Nhập tay 500.000 VND hoặc bổ sung giao dịch 500.000 VND từ sao kê. Khi chờ duyệt, báo cáo đã ghi nhận giữ nguyên. Sau khi duyệt, chỉ phát sinh một biến động.
- Người duyệt nhận một dòng Excel mà cùng khoản đã được API ghi nhận trong lúc chờ. Hệ thống yêu cầu đối chiếu trước khi duyệt và có thể liên kết nguồn vào giao dịch hiện có.
- Từ chối cần lý do. Giao dịch bị từ chối được tra cứu trong hàng duyệt và số dư giữ nguyên.
- Notify hợp lệ cho một khoản mới được tự động duyệt và cập nhật đúng một số tài khoản. Khi API xác nhận cùng khoản, hệ thống chỉ bổ sung nguồn và giữ nguyên số dư.
