# MH-28 Tạo và sửa bảng giá đổi tệ

**Truy vết yêu cầu** — FR-19  
**Màn hình cha** — [MH-27 Quản lý bảng giá đổi tệ](MH-27-quan-ly-bang-gia-doi-te.md)

## Bố cục

Hiển thị ở vùng giữa màn hình MH-27, chia thành hai phần **Thông tin bảng giá** và **Chi tiết bảng giá**.

| Vùng | Trường và thao tác |
|---|---|
| Thông tin chung | **Mã bảng giá**, **Tên bảng giá** và nút **Lưu thông tin**. Hai trường bắt buộc, mã duy nhất. Đề xuất bỏ khoảng trắng đầu/cuối khi kiểm tra trùng. |
| Chi tiết bảng giá | Tám cột **Từ (RMB)**, **Đến (RMB)**, **Thẻ nhanh**, **Ali Việt**, **Wechat**, **Ali Trung**, **TTH**, **1688 DN**. Sáu cột kênh dùng đơn vị **VND/RMB**. Mọi ô có thể chỉnh sửa trực tiếp. Dòng đã lưu sắp theo mốc Từ. Nút **Thêm dòng** chèn dòng trống. |

## Chức năng

### Tạo và sửa bảng giá

Khi tạo, lưu mã và tên để có bảng giá cha, sau đó thêm dòng chi tiết. Khi sửa, thông tin chung và từng dòng có thao tác lưu riêng. Đề xuất chỉ cho gán mới khi bảng giá có ít nhất một dòng hợp lệ đã lưu. Nếu người dùng rời màn hình khi dòng đang sửa, nhắc lưu hoặc bỏ thay đổi.

### Lưu từng dòng chi tiết

- Mỗi dòng là một bản ghi có định danh riêng. Di chuyển giữa các ô cùng dòng giữ dữ liệu đang nhập. Khi rời dòng hoặc nhấn Enter, chỉ dòng có thay đổi được kiểm tra và lưu. Các dòng đã lưu vẫn giữ kết quả khi một dòng khác bị lỗi hoặc bị hủy.
- Khi thêm hoặc sửa, xác thực mốc khoảng, giá kênh và xung đột trước khi ghi. Nếu lỗi, giữ dữ liệu đã nhập và hiển thị thông báo bên dưới dòng. Nhấn Escape khôi phục dữ liệu đã lưu hoặc bỏ dòng mới chưa lưu.
- Lưu số bằng kiểu thập phân chính xác. Mức tỷ giá là VND cho 1 RMB. Đề xuất prototype kiểm tra đủ sáu mức giá dương. Quy tắc cho phép bỏ trống kênh chờ xác nhận.
- Khi lưu đồng thời, máy chủ kiểm tra xung đột và ghi trong cùng giao dịch dữ liệu, tuần tự hóa các lần lưu của cùng bảng giá. Nếu dòng đã thay đổi từ lần tải gần nhất, báo để người dùng làm mới và kiểm tra lại.

### Áp dụng tỷ giá RMB → VND

Chọn bảng giá đang gán cho khách, tìm dòng chứa số tiền RMB và lấy tỷ giá tại cột kênh giao dịch. **Số tiền VND = Số tiền RMB × Tỷ giá VND/RMB**. Ví dụ cùng một kênh có hai bậc:

| Từ (RMB) | Đến (RMB) | Tỷ giá (VND/RMB) | Ví dụ quy đổi |
|---:|---:|---:|---|
| 0 | 99 | 4.000 | 99 RMB × 4.000 = 396.000 VND |
| 100 | 499 | 3.960 | 100 RMB × 3.960 = 396.000 VND |

### Kiểm tra xung đột khoảng

Đặc tả diễn giải các bậc trên là khoảng **bao gồm cả Từ và Đến**. Hai mốc bắt buộc, không âm và `Từ ≤ Đến`. Nếu giao dịch có phần lẻ như 99,50 RMB, ví dụ trên chưa có mức giá phù hợp. Chờ chốt cách thiết lập bậc hoặc xét mốc với số tiền lẻ trước khi tính giá thật.

- Chỉ so với các dòng đã lưu trong cùng bảng giá. Khi sửa, bỏ qua dòng đang sửa bằng định danh bản ghi.
- Hai khoảng xung đột khi `Từ mới ≤ Đến hiện tại` và `Từ hiện tại ≤ Đến mới`. Hai dòng cùng chứa một mốc cũng bị coi là chồng lấn.
- Kiểm tra trên toàn bộ bảng giá, kể cả dòng nằm ngoài trang đang xem. Khi xung đột, chỉ ra khoảng đã lưu bị chồng lấn.
- Cho phép khoảng trống trong prototype. Nếu không có khoảng khớp, trả trạng thái **Chưa có giá áp dụng**. Quy tắc chọn giá mặc định hoặc bắt buộc phủ toàn miền chờ chốt.

## Nghiệm thu

| Dòng đã lưu | Thao tác | Kết quả |
|---|---|---|
| 0–99 RMB | Thêm 100–499 RMB | Lưu được. 99 RMB dùng dòng đầu, 100 RMB dùng dòng mới. |
| 0–99 RMB | Thêm 99–499 RMB hoặc 25–50 RMB | Báo chồng lấn và giữ dữ liệu nhập. |
| 0–99 RMB | Sửa giá Wechat trên chính dòng này | Lưu được nếu giá hợp lệ. Khoảng của chính dòng được bỏ qua khi kiểm tra. |
| 0–99 RMB | Hai người cùng lưu hai khoảng chồng lấn | Chỉ lần ghi hợp lệ đầu tiên được lưu. Lần còn lại nhận thông báo xung đột. |
| Hai dòng hợp lệ | Lưu dòng A rồi nhập sai dòng B | Dòng A đã lưu. Dòng B vẫn ở trạng thái chỉnh sửa và có lỗi. |

## Chi tiết cần chốt trước khi tính giá thực tế

- Xử lý số tiền RMB có phần lẻ tại ranh giới bậc, độ chính xác của tỷ giá, cách làm tròn VND và việc thiết lập khoảng cuối không giới hạn.
- Kênh nào được phép để trống và cách xử lý khi không có mức giá cho kênh được chọn.
- Quy tắc áp dụng giá cho giao dịch đã phát sinh khi sửa chi tiết hoặc đổi bảng giá. Đề xuất giao dịch đã định giá lưu tham chiếu dòng và giá đã dùng để tra cứu lịch sử.
