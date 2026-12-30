# MH-33 Tài khoản con và phân bổ giao dịch nhận từ nguồn

**Truy vết yêu cầu** — FR-06, FR-13, FR-14, FR-15, FR-20, FR-21  
**Màn hình cha** — [MH-30 Hồ sơ và cấu hình tài khoản](MH-30-ho-so-cau-hinh-tai-khoan.md)  
**Trạng thái** — Bản phân tích cho prototype

## Mô hình và thông tin

Tài khoản gốc, ví dụ **VCB TUNG**, giữ thông tin ngân hàng và cấu hình nguồn nhận. Bên dưới có thể khai báo nhiều tài khoản phụ tại cùng ngân hàng, ví dụ tài khoản vay hoặc tài khoản số đẹp. Mỗi tài khoản phụ có số nhận diện, lịch sử, số dư và quyền truy cập riêng. Khi tài khoản gốc cũng có số ngân hàng riêng, giao dịch trực tiếp của số đó được theo dõi riêng với các tài khoản phụ. Đề xuất bản đầu chỉ có một cấp phụ.

| Đối tượng | Thông tin |
|---|---|
| Tài khoản cha | Mã và tên tài khoản, mã và tên ngân hàng, số tài khoản ngân hàng đã che, nguyên tệ, nguồn nhận, số dư xác nhận và thời điểm cập nhật. |
| Tài khoản con | Mã và tên tài khoản con, cha, loại tài khoản con nếu ngân hàng cung cấp, định danh ngân hàng hoặc đối tác theo từng nguồn, trạng thái, số dư theo nguyên tệ, lần cập nhật, định danh mặc định tiền vào/ra và người dùng được gán. |
| Ánh xạ nguồn | Nguồn đối tác hoặc cấu hình nhận của điện thoại và ứng dụng ngân hàng, hồ sơ gốc, định danh số tài khoản mà nguồn gửi, tài khoản tương ứng, trạng thái và lịch sử thay đổi. Một điện thoại có thể nhận notify của nhiều số trong cùng ứng dụng. |

### Số dư và tổng hợp

- Mỗi số tài khoản ngân hàng có số dư theo nguyên tệ, nguồn và mốc cập nhật riêng. Số dư do notify báo sau giao dịch thuộc đúng số tài khoản xuất hiện trong tin. Khi đã lấy số dư sau giao dịch làm mốc, chỉ cộng hoặc trừ các phát sinh *sau* mốc. Nếu thời điểm hạch toán chưa rõ hoặc dữ liệu đến lệch thứ tự, lưu mốc quan sát và đưa chênh lệch vào đối soát.
- Tách **số dư của số tài khoản gốc** và **tổng các tài khoản thuộc hồ sơ**. Khi tổng hợp, tính một lần trên mỗi số ngân hàng độc lập theo nguyên tệ. Phạm vi hiện tại quản lý số dư theo từng số tài khoản.
- Khi mốc notify và mốc sao kê cùng tài khoản và thời điểm có chênh lệch, dùng sao kê làm chuẩn theo [MH-03](MH-03-so-du.md).
- Tài khoản phụ kế thừa ngân hàng. Nguyên tệ lấy từ thông tin tài khoản hoặc nguồn đã xác nhận; đề xuất dùng cùng nguyên tệ trong ví dụ prototype.

### Ví dụ VPBank từ tin nhắn thực tế

Tham chiếu [mẫu notify ngân hàng](../../bank-message-example.md). Hai tin VPBank được nhận diện theo trường **Tài khoản**, dù nội dung và số tiền giống nhau.

| Mã số nhận được | Biến động | Số dư sau giao dịch |
|---|---:|---:|
| `25****88` | +2.000 VND | 5.000 VND |
| `09****01` | +2.000 VND | 32.100 VND |

Khai báo nguyên mẫu che của từng số trong phạm vi VPBank và hồ sơ gốc/cấu hình nhận. Chuẩn hóa dấu cách, giữ số 0 đầu và các ký tự che. Khi có đúng một khớp, dùng số đó. Thiếu mẫu hoặc có nhiều khớp thì chờ xử lý. Tin mẫu thiếu thời gian giao dịch và mã giao dịch. Lưu thời điểm nhận API với nhãn **Thời điểm tiếp nhận**. Dùng định danh sự kiện ổn định nếu nguồn cung cấp. Nếu thiếu định danh, đánh dấu nghi trùng khi phù hợp và dùng sao kê để xác nhận, vì hai giao dịch có thể trùng nội dung và số tiền.

## Bố cục

Trong hồ sơ tài khoản cha, thêm hai tab **Tài khoản con** và **Chưa xác định tài khoản con**. Tab **Tài khoản con** có danh sách, nút thêm, tìm theo mã hoặc tên và liên kết xem hồ sơ, số dư, lịch sử giao dịch của từng con. Chi tiết con cho phép sửa ánh xạ nguồn, thiết lập định danh cho tiền vào/ra và quản lý người dùng theo quyền. Tab **Chưa xác định tài khoản con** hiển thị giao dịch cần phân bổ và lý do.

## Chức năng

### Nhận notify và phân bổ

1. Xác định nguồn và tài khoản cha từ cấu hình nhận. Chuẩn hóa mã giao dịch, ngày hạch toán, chiều tiền, số tiền, nguyên tệ và định danh tài khoản con do nguồn cung cấp. Lưu vết bản ghi nguồn.
2. Chống trùng khi nguồn gửi lại và đối chiếu bản ghi nhiều nguồn theo MH-08. Giao dịch chuẩn có tối đa một tài khoản con hiện hành. Khi xác định duy nhất tài khoản con qua định danh tin cậy hoặc ánh xạ đã cấu hình, gắn giao dịch vào tài khoản đó. Khoản đến làm tăng và khoản đi làm giảm số dư tính toán của con nếu có mốc tính phù hợp. Một giao dịch chỉ tạo một biến động tại con.
3. Nếu notify có số tài khoản, dùng số đầy đủ hoặc số che để tìm đúng tài khoản trong phạm vi cấu hình nhận của điện thoại và ứng dụng. Nếu notify không ghi số và cấu hình chỉ có **một số tài khoản đang được định nghĩa**, tự gán cho số đó. Khi cấu hình có nhiều số, chưa khai báo số nào hoặc số ghi trong tin không khớp duy nhất, giữ giao dịch trong hàng chờ kèm lý do. Số dư từng số ngân hàng chỉ thay đổi khi xác định được số chịu biến động.
4. Hàng chờ hiển thị thời điểm, tham chiếu, nguồn, tiền vào/ra, số tiền, thông tin định danh nhận được và lý do. Người có quyền chọn đúng con thuộc cha rồi xác nhận. Có thể xem ứng viên gợi ý từ nội dung và tham chiếu. Đề xuất chỉ dùng gợi ý để hỗ trợ quyết định khi thiếu định danh tin cậy.
5. Sau xác nhận, cập nhật giao dịch gốc thay vì tạo giao dịch mới. Cho phép người có quyền sửa phân bổ sai, ghi lý do và lưu tài khoản trước/sau. Điều chỉnh biến động ở hai số tài khoản trong cùng thao tác. Tổng phát sinh đã tiếp nhận của hồ sơ giữ nguyên. Mốc số dư báo cho số cũ cần được xem xét riêng trước khi sử dụng lại. Với kỳ đã chốt, áp dụng luồng mở lại trước khi thay đổi kết quả kỳ.

Đối soát sao kê theo số tài khoản mà file bao phủ. Nếu file chứa nhiều số, tách dữ liệu theo số đã nhận diện và đưa dòng chưa xác định vào hàng chờ. Trạng thái khớp sao kê, trạng thái xác định tài khoản và định danh nghiệp vụ được theo dõi độc lập.

### Gán người dùng cho tài khoản con

- Người có quyền quản trị chọn một hoặc nhiều người dùng trong chi tiết con. Phạm vi được gán kết hợp với permission **Xem tài khoản**, **Xem số dư**, **Xem giao dịch** của từng người.
- Người chỉ được gán vào con A thấy thông tin nhận diện của A và giao dịch của A theo permission. Nếu cần tiêu đề ngân hàng, hiển thị thông tin cha tối thiểu để nhận diện. Số dư tổng cha, giao dịch chờ phân bổ và dữ liệu con khác chỉ xuất hiện khi người dùng có phạm vi tương ứng.
- Dùng cùng phạm vi cho danh sách, màn hình chi tiết, bộ lọc, báo cáo, xuất dữ liệu và API. Đề xuất quyền trên cha và quyền xem toàn bộ các con là lựa chọn được cấp rõ trong phân quyền. Ghi nhật ký cấp hoặc thu hồi.

## Nghiệm thu

| Tình huống | Kết quả mong đợi |
|---|---|
| Notify khoản đến 500.000 VND có định danh ánh xạ vào VCB TUNG | Giao dịch vào VCB TUNG, số dư tính toán tăng 500.000 VND khi có mốc. Sự kiện gửi lại giữ đúng một biến động. |
| Notify không ghi số tài khoản | Nếu cấu hình có đúng một số, tự gán cho số đó. Nếu có nhiều số hoặc chưa cấu hình số nào, giao dịch vào hàng chờ. |
| Hai tin VPBank cùng báo cộng 2.000 VND và có cùng nội dung | Ánh xạ thành hai giao dịch theo `25****88` và `09****01`. Mốc số dư tương ứng là 5.000 VND và 32.100 VND, không cộng lại 2.000 VND vào mốc sau giao dịch. |
| Nguồn mới gửi bằng chứng trái với tài khoản con đã gán | Đưa vào diện cần kiểm tra, giữ phân bổ hiện hành đến khi người có quyền xác nhận thay đổi. |
| Nhân viên chỉ được xem con A | Xem được A và giao dịch của A theo permission. Truy cập trực tiếp con B và hàng chờ cấp cha bị từ chối. |

## Điểm cần xác nhận

Cách lấy số dư đầu kỳ, trường nhận diện của các đối tác ngoài mẫu VPBank và phạm vi người được sửa phân bổ. Dùng payload và sao kê mẫu để chốt khóa ánh xạ trước khi tích hợp.
