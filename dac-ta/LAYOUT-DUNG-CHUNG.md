# Layout dùng chung cho các màn hình FinManager

Layout áp dụng cho các màn hình nghiệp vụ sau đăng nhập trong [danh mục chức năng và màn hình](README.md). Các nhóm menu và cách bố trí dưới đây là đề xuất cho giao diện MVP.

## 1. Cấu trúc giao diện

```text
┌─────────────────────────────────────────────────────────────┐
│ Thu gọn menu   FinManager                      Người dùng ▾ │
├────────────────┬────────────────────────────────────────────┤
│ Menu nghiệp vụ │ Đường dẫn điều hướng                       │
│                │ Tiêu đề màn hình            Thao tác chính │
│                │ Bộ lọc / tab / thông báo của màn hình       │
│                │                                            │
│                │ Nội dung màn hình                          │
│                │                                            │
│                │ Phân trang hoặc thanh thao tác khi cần     │
└────────────────┴────────────────────────────────────────────┘
```

| Vùng | Hiển thị và hành vi |
|---|---|
| Thanh trên | Nút mở hoặc thu gọn menu, tên FinManager và menu người dùng ở góc phải. Menu người dùng hiển thị danh tính phiên hiện tại và thao tác đăng xuất. |
| Menu bên trái | Nhóm chức năng theo luồng nghiệp vụ. Tô nổi mục đang mở, kể cả khi người dùng vào màn hình chi tiết qua liên kết trực tiếp. Chỉ hiển thị mục đã triển khai mà người dùng có quyền truy cập. |
| Tiêu đề trang | Đường dẫn điều hướng khi có trang cha, tiêu đề màn hình, thông tin ngắn về ngữ cảnh khi cần và vị trí đặt thao tác chính như Nhập sao kê, Xuất báo cáo hoặc Trình duyệt. Màn hình khai báo hành động và quyền tương ứng. |
| Vùng bộ lọc và tab | Màn hình khai báo trường lọc, giá trị mặc định và tab. Layout cung cấp vị trí hiển thị nhất quán. Ví dụ Dashboard có tài khoản, nguyên tệ và kỳ dòng tiền, còn Công nợ có nhóm khách hàng và nguyên tệ. |
| Vùng nội dung | Chứa biểu đồ, bảng, biểu mẫu hoặc trang chi tiết. Dành chỗ hiển thị trạng thái tải, trống, lỗi và thông báo nghiệp vụ. |
| Vùng thao tác cuối | Hiển thị phân trang với danh sách hoặc các nút lưu, hủy với biểu mẫu dài khi màn hình cần. |

## 2. Danh mục menu đề xuất

| Nhóm | Mục điều hướng |
|---|---|
| Tổng quan | Dashboard |
| Tài khoản và dòng tiền | Quản lý tài khoản, Số dư, Báo cáo dòng tiền |
| Giao dịch | Danh sách giao dịch, Phân loại và quy tắc, Chuyển tiền nội bộ |
| Nhập liệu và tích hợp | Nhập sao kê và Excel, Nguồn tích hợp khi đã triển khai |
| Đối soát | Ghép bản ghi và nghi trùng, Đối soát theo kỳ, Duyệt và chốt kỳ |
| Công nợ | Tra cứu, Đồng bộ và Đối chiếu khoản thu. Hiển thị theo phạm vi đã triển khai sau khi phân tích chuyên sâu. |
| Quản trị | Nhân viên, vai trò và phạm vi, Nhật ký nghiệp vụ |

Các màn hình chi tiết như giao dịch, lô nhập và kỳ đối soát mở từ danh sách hoặc từ liên kết trong Dashboard. Mục menu tương ứng với trang cha vẫn được tô nổi. Nếu trang cha có quyền riêng, đường dẫn chỉ cho phép bấm vào các đích hợp lệ. Nhóm menu rỗng được ẩn. Khi mở ứng dụng, vào Dashboard nếu có quyền, hoặc màn hình đầu tiên được phép truy cập.

## 3. Chức năng dùng chung

| Chức năng | Quy tắc |
|---|---|
| Điều hướng và quay lại | Đồng bộ mục đang chọn với tuyến đường. Khi từ danh sách mở chi tiết rồi quay lại, khôi phục bộ lọc, sắp xếp và trang đã chọn. Khi mở trực tiếp trang chi tiết, cung cấp đường dẫn về danh sách phù hợp nếu người dùng có quyền. |
| Phân quyền | Kiểm tra quyền chức năng để hiển thị menu và nút. Kiểm tra quyền chức năng cùng phạm vi tài khoản hoặc nhóm khách hàng khi truy cập trang, gọi API và xuất dữ liệu. Khi quyền bị thu hồi, hiển thị trạng thái không có quyền và bỏ dữ liệu vừa mất quyền khỏi màn hình. |
| Trạng thái dữ liệu | Phân biệt đang tải, chưa có dữ liệu, lọc không có kết quả, thiếu quyền và lỗi tải. Lỗi tải có thao tác thử lại khi phù hợp. Hiển thị độ mới và cảnh báo thiếu dữ liệu tại màn hình có số liệu tài chính. |
| Phản hồi thao tác | Đặt lỗi nhập liệu cạnh trường liên quan. Hiển thị kết quả của thao tác lưu hoặc xử lý. Với chức năng cần xác nhận như chốt và mở lại kỳ, hộp thoại nêu rõ kỳ, tài khoản và hành động. Thu thập lý do theo yêu cầu nghiệp vụ. |
| Phiên đăng nhập | Cho phép đăng xuất từ menu người dùng. Khi phiên hết hạn, đưa người dùng về đăng nhập. Sau khi xác thực, kiểm tra lại quyền trước khi vào trang yêu cầu. |
| Định dạng tài chính | Dùng định dạng nhất quán cho số tiền, ngày và thời điểm cập nhật. Ghi mã nguyên tệ ở tiêu đề nhóm, cột hoặc giá trị khi có thể nhầm lẫn. Tổng hợp riêng từng nguyên tệ. |

## 4. Quy ước cho các view

- Mỗi view cung cấp tiêu đề, trang cha nếu có, nội dung chính, bộ lọc và hành động được phép. Các view tài chính cung cấp thêm trạng thái dữ liệu và mốc cập nhật khi có.
- Bộ lọc tài khoản, nguyên tệ và kỳ thuộc màn hình đang xem. Khi chuyển từ chỉ tiêu Dashboard sang báo cáo hoặc đối soát, truyền các bộ lọc tương thích và kiểm tra lại phạm vi ở màn hình đích.
- Trên desktop, menu có thể thu gọn để tăng chỗ cho bảng. Trên màn hình hẹp, mở menu dạng ngăn trượt. Bộ lọc được xếp lại theo chiều dọc hoặc mở từ nút Bộ lọc. Bảng nhiều cột cuộn ngang trong vùng bảng.
- Các nút biểu tượng có nhãn hỗ trợ. Menu, hộp thoại và thao tác chính dùng được bằng bàn phím, có trạng thái tập trung rõ ràng. Trạng thái nghiệp vụ có văn bản đi kèm màu hiển thị.

## 5. Kịch bản nghiệm thu

| Tình huống | Kết quả mong đợi |
|---|---|
| Mở chi tiết giao dịch từ danh sách đang ở trang 3 | Menu Giao dịch vẫn được tô nổi. Quay lại khôi phục trang 3, bộ lọc và cách sắp xếp trước đó. |
| Nhân viên chỉ được tra cứu tài khoản A, thiếu quyền xuất | Menu tra cứu xuất hiện, nút Xuất được ẩn. Mở trực tiếp tài khoản B hoặc gọi API xuất bị từ chối. |
| Mở chỉ tiêu kỳ chờ duyệt trên Dashboard | Màn hình Duyệt và chốt kỳ mở với bộ lọc phù hợp, chỉ hiển thị các kỳ thuộc phạm vi quyền. |
| Danh sách tải lỗi rồi thử lại | Thông báo lỗi và nút Thử lại xuất hiện. Sau khi tải thành công, danh sách dùng bộ lọc đang chọn. |
| Mở menu hoặc hộp thoại trên thiết bị hẹp | Có thể đóng bằng nút đóng hoặc phím Escape và tiêu điểm trở về phần tử đã mở. Bảng rộng cuộn trong vùng bảng. |
