# Yêu cầu phần mềm FinManager

**Trạng thái** — Bản thảo 0.3 để rà soát nghiệp vụ. Các quy tắc thiết kế dưới đây là đề xuất, trừ các ràng buộc người dùng đã nêu.

[Danh mục màn hình và chức năng](dac-ta/README.md)

## 1. Mục tiêu và phạm vi

FinManager giúp chủ hệ thống quản lý tiền trên nhiều tài khoản ngân hàng, giải thích tiền đến từ đâu và đi đâu, theo dõi công nợ của khách hàng từ dịch vụ riêng, và giao việc cho nhân viên theo quyền chức năng và phạm vi tài khoản.

Mọi số dư, dòng tiền và công nợ được trình bày riêng theo nguyên tệ. Hệ thống không quy đổi hoặc cộng các loại tiền tệ thành một con số. Trong bản này, **tổng tiền** là tổng số dư của các tài khoản đã khai báo trên FinManager và thuộc phạm vi báo cáo. Công nợ khách hàng được hiển thị riêng vì khoản phải thu và tiền đã vào tài khoản là hai chỉ tiêu khác nhau.

## 2. Quản lý tài khoản, số dư và dòng tiền

| Mã | Yêu cầu |
|---|---|
| FR-01 | Khai báo ngân hàng, mã hoặc số tài khoản, tên hiển thị, loại tiền, trạng thái và thời điểm bắt đầu theo dõi. Lưu lịch sử khi ngừng theo dõi tài khoản. |
| FR-02 | Xem số dư từng tài khoản và tổng theo từng loại tiền, kèm thời điểm dữ liệu, nguồn và tình trạng đối soát. Phân biệt số dư ngân hàng đã xác nhận với số dư tính từ dữ liệu đã thu nhận. |
| FR-03 | Xem số dư tại ngày chọn. Dùng sao kê làm mốc chuẩn khi sao kê và notify chênh lệch tại cùng mốc của cùng tài khoản và nguyên tệ. Cộng các biến động đã ghi nhận sau mốc. Hiển thị nguồn, mốc tính và cảnh báo nếu thiếu dữ liệu. |
| FR-04 | Báo cáo số dư đầu kỳ, tổng phát sinh vào, tổng phát sinh ra và số dư cuối kỳ theo tài khoản và nguyên tệ. Với báo cáo toàn hệ thống, tách dòng tiền với bên ngoài, chuyển nội bộ, phí và giao dịch chưa phân loại. Cho phép mở danh sách giao dịch cấu thành từng chỉ tiêu. |
| FR-05 | Gắn danh mục thu/chi, nguồn tiền, đối tác hoặc khách hàng, tham chiếu nghiệp vụ và ghi chú cho giao dịch. Giữ trạng thái chưa phân loại để xử lý sau. Cho phép thiết lập quy tắc gợi ý theo nội dung, đối tác hoặc tài khoản và lưu lịch sử xác nhận hoặc sửa. |

Số dư có thể tra cứu bất cứ lúc nào. Độ mới phụ thuộc vào dữ liệu ngân hàng hiện có. Nếu nguồn gần nhất là sao kê hôm qua, màn hình phải cho biết mốc hôm qua và trạng thái của phát sinh mới hơn. Tài khoản chưa có số dư dùng để tính tổng phải được nêu rõ ngay trên báo cáo.

## 3. Thu nhận và đối soát giao dịch

### 3.1 Nguồn dữ liệu

| Nguồn | Yêu cầu và vai trò đề xuất |
|---|---|
| Sao kê ngân hàng | Nhập theo tài khoản và kỳ. Nếu sao kê cung cấp số dư đầu/cuối kỳ hoặc tổng phát sinh, dùng các chỉ tiêu này để kiểm tra độ phủ và biến động. |
| Excel | Định nghĩa ánh xạ cột theo mẫu. Xem trước dòng hợp lệ, dòng lỗi và dòng nghi trùng. Ghi nhận tài khoản, kỳ, người nhập và kết quả từng dòng. |
| Thông báo ứng dụng ngân hàng | Tự động duyệt và ghi nhận giao dịch duy nhất đã xác định đúng tài khoản. Dùng sao kê để đối soát và xác nhận mốc số dư. |
| API QR | Lưu mã yêu cầu thanh toán và các sự kiện từ nhà cung cấp. Chỉ tạo căn cứ xác nhận tiền về khi API có sự kiện xác nhận thanh toán đáng tin cậy theo hợp đồng tích hợp. |

### 3.2 Quy trình xử lý

1. **Tiếp nhận.** Ghi mã nguồn, tài khoản được ánh xạ, thời điểm nhận, nội dung gốc và mã giao dịch tại nguồn nếu có. Lưu lỗi xử lý để theo dõi và chạy lại.
2. **Chuẩn hóa.** Chuẩn hóa hướng tiền, số tiền, nguyên tệ, thời điểm hạch toán nếu có, mã tham chiếu và mô tả. Dòng thiếu dữ liệu bắt buộc vào danh sách xử lý.
3. **Ghép các bản ghi cùng giao dịch.** Ưu tiên định danh ổn định trong phạm vi nguồn và tài khoản. Khi thiếu định danh chung, so khớp tài khoản, hướng, số tiền, nguyên tệ, thời điểm và tham chiếu. Trường hợp nhiều ứng viên hoặc chứng cứ yếu cần người có quyền xác nhận. Một giao dịch chuẩn có thể liên kết với nhiều bản ghi nguồn nhưng chỉ được tính một lần.
4. **Kiểm tra độ phủ.** Theo dõi theo tài khoản và kỳ, gồm khoảng thời gian đã nhận, khoảng trống, nguồn bị lỗi, bản ghi chưa khớp và chênh lệch số dư. Kiểm tra phương trình số dư đầu kỳ cộng tiền vào trừ tiền ra bằng số dư cuối kỳ khi sao kê cung cấp đủ dữ liệu.
5. **Xử lý ngoại lệ.** Cho phép xác nhận, tách hoặc ghép lại bản ghi, ghi lý do và lưu người thực hiện. Kỳ đã đối soát phải được kiểm tra lại khi dữ liệu bổ sung làm thay đổi kết quả.

**FR-06** — Nhập lại file hoặc nhận lại sự kiện không làm tăng số giao dịch hay số dư. Hai khoản cùng số tiền trong cùng ngày vẫn phải giữ riêng nếu có định danh khác nhau hoặc chưa đủ chứng cứ trùng.

**FR-07** — Màn hình đối soát hiển thị theo tài khoản và kỳ, với tình trạng chưa đủ dữ liệu, có ngoại lệ hoặc đã đối soát. Việc đánh dấu đã đối soát cần có phạm vi dữ liệu xác định, xử lý hết ngoại lệ ảnh hưởng đến kết quả và kiểm tra các chỉ tiêu kiểm soát sẵn có. Mục tiêu phát hiện giao dịch bị thiếu phụ thuộc vào khả năng cung cấp sao kê hoặc nguồn đủ độ phủ cho kỳ đó.

## 4. Chuyển tiền giữa các tài khoản

**FR-08** — Liên kết giao dịch ghi nợ tại tài khoản gửi với giao dịch ghi có tại tài khoản nhận. Mỗi giao dịch vẫn xuất hiện trong sổ tài khoản tương ứng. Hệ thống gợi ý ghép theo tài khoản đối ứng, số tiền, nguyên tệ, mã tham chiếu và khoảng thời gian. Hiển thị các khoản nghi chuyển nội bộ chỉ có một đầu để tiếp tục theo dõi.

**FR-09** — Khi báo cáo bao gồm cả hai tài khoản, loại phần gốc đã ghép của chuyển khoản cùng nguyên tệ khỏi chỉ tiêu thu/chi với bên ngoài. Phí ngân hàng được ghi riêng khi có căn cứ xác định. Nếu chỉ một đầu thuộc phạm vi báo cáo, hiển thị giao dịch dưới nhóm chuyển qua ranh giới phạm vi. Nếu chuyển giữa hai loại tiền, giữ nguyên số tiền từng đầu và liên kết hai giao dịch để tra cứu, không quy đổi hoặc bù trừ hai nguyên tệ.

## 5. Công nợ khách hàng

| Mã | Yêu cầu |
|---|---|
| FR-10 | Đồng bộ công nợ của khách hàng từ API dịch vụ công nợ. Thiết kế đề xuất xem dịch vụ ngoài là nguồn xác nhận số nợ và trạng thái khoản phải thu. Lưu mã khách hàng, mã khoản nợ, nguyên tệ, số phải thu, số còn lại, thời điểm cập nhật và hạn thanh toán nếu API cung cấp. |
| FR-11 | Xem tổng còn phải thu theo nguyên tệ, chi tiết từng khách hàng và từng khoản nợ. Hiển thị dữ liệu quá hạn khi có hạn thanh toán. Cho biết lần đồng bộ cuối và tình trạng lỗi để người xem đánh giá độ mới. |
| FR-12 | Liên kết khoản thu ngân hàng với khách hàng hoặc khoản nợ theo mã tham chiếu và nguyên tệ. Đề xuất cho phép một giao dịch phân bổ vào nhiều khoản nợ và một khoản nợ được thanh toán nhiều lần. Cần theo dõi phần chưa phân bổ và tránh sử dụng cùng một khoản tiền hai lần. |

Giai đoạn hiện tại chỉ quản lý số dư khách hàng theo FR-18. Tích hợp công nợ, khoản phải thu chi tiết và việc gửi xác nhận thanh toán về dịch vụ ngoài thuộc giai đoạn phân tích chuyên sâu. Các yêu cầu FR-10 đến FR-12 là định hướng cho giai đoạn sau.

## 6. Người dùng và phân quyền

**FR-13** — Kiểm tra đồng thời quyền chức năng và quyền trên tài khoản. Các quyền chức năng đề xuất gồm xem số dư, xem giao dịch, nhập dữ liệu, phân loại, xác nhận đối soát, xem công nợ, xuất báo cáo và quản trị quyền. Chủ hệ thống có quyền toàn phạm vi. Cấp quản lý trung gian có thể được phân quyền trong phạm vi được chủ hệ thống giao.

**FR-14** — Áp dụng phạm vi tại API, báo cáo tổng hợp, tìm kiếm, chi tiết giao dịch và xuất dữ liệu. Khi nhân viên chỉ có quyền ở một đầu giao dịch nội bộ, hiển thị thông tin thuộc tài khoản được cấp và che thông tin chi tiết của tài khoản kia. Quyền xem công nợ được cấp theo chức năng và nhóm khách hàng được giao. Quyền duyệt ngoại lệ được cấp theo chức năng và áp dụng trong phạm vi dữ liệu của người duyệt.

**FR-15** — Ghi nhật ký thay đổi quyền, nhập dữ liệu, sửa phân loại, xác nhận hoặc hủy ghép và xử lý ngoại lệ. Nhật ký lưu người thực hiện, thời điểm, đối tượng, thay đổi và lý do khi nghiệp vụ yêu cầu.

**FR-16** — Kỳ đối soát được chốt sau khi hoàn thành kiểm tra và qua hai cấp duyệt theo thứ tự. Phân quyền riêng cho từng cấp duyệt, thao tác chốt kỳ, yêu cầu mở lại và phê duyệt mở lại. Các thao tác áp dụng trong phạm vi tài khoản được cấp. Kỳ đã chốt giữ nguyên kết quả đã duyệt. Dữ liệu bổ sung được ghi nhận để xem xét và chỉ cập nhật kết quả kỳ sau khi yêu cầu mở lại được phê duyệt. Kỳ mở lại phải đối soát, duyệt hai cấp và chốt lại. Lưu người thực hiện, thời điểm, lý do và lịch sử chuyển trạng thái.


## 7. Thiết kế dữ liệu và vận hành

| Đối tượng | Nội dung cần lưu |
|---|---|
| Tài khoản và mốc số dư | Định danh, nguyên tệ, thời điểm, số dư, nguồn xác nhận |
| Lô nhập và bản ghi nguồn | Nguồn, kỳ, mã nguồn, trạng thái xử lý, nội dung tham chiếu |
| Giao dịch chuẩn | Tài khoản, hướng, số tiền, nguyên tệ, thời gian, phân loại, quan hệ với bản ghi nguồn |
| Liên kết nghiệp vụ | Hai đầu chuyển tiền, khoản phí liên quan, liên kết khách hàng và phân bổ khoản thu |
| Kỳ đối soát và ngoại lệ | Phạm vi, chỉ tiêu kiểm tra, trạng thái, chênh lệch, lịch sử xử lý |
| Công nợ đồng bộ | Định danh bên ngoài, trạng thái, nguyên tệ, mốc cập nhật |
| Vai trò, phạm vi và nhật ký | Quyền chức năng, quyền tài khoản, lịch sử hành động |

- Lưu số tiền bằng kiểu số chính xác theo nguyên tệ. Giữ thời điểm hạch toán, thời điểm nhận và ngày trên sao kê để tái lập kết quả theo kỳ.
- Tác vụ nhập và đồng bộ có thể chạy lại sau lỗi, kể cả khi lần trước đã ghi một phần dữ liệu. Theo dõi lần chạy cuối, khối lượng lỗi và dữ liệu tồn.
- Quản lý thông tin xác thực của nguồn tích hợp, che dữ liệu nhạy cảm trong nhật ký và kiểm soát quyền tải file sao kê.
- Cần chốt thời hạn lưu dữ liệu, yêu cầu sao lưu và phục hồi, khối lượng giao dịch, thời gian làm mới kỳ vọng và thời gian phản hồi báo cáo.

## 8. Kịch bản nghiệm thu

| Kịch bản | Kết quả mong đợi |
|---|---|
| Tài khoản A có 100 triệu VND, B có 25 triệu VND | Tổng hiển thị 125 triệu VND, với phạm vi và mốc dữ liệu rõ ràng. |
| Một khoản thu xuất hiện trên thông báo, Excel và sao kê | Sau khi đối soát, chỉ có một giao dịch chuẩn và truy vết được cả ba bản ghi nguồn. |
| Sao kê chứa một khoản mà nguồn thông báo bỏ sót | Khoản đó xuất hiện sau khi nhập sao kê. Hệ thống thể hiện nguồn đã nhận và tình trạng khớp của khoản thu. |
| Hai khoản bằng tiền, nhận cùng ngày, có mã khác nhau | Hai khoản được ghi nhận độc lập. |
| Chuyển 10 triệu VND từ A sang B, phí 11.000 VND | A giảm 10.011.000 VND, B tăng 10.000.000 VND. Tổng VND giảm 11.000 VND và báo cáo ghi nhận phần giảm là phí. |
| Còn thiếu sao kê cho một phần kỳ | Màn hình thể hiện khoảng trống và kỳ chưa đủ dữ liệu để xác nhận độ phủ. |
| API công nợ tạm lỗi sau lần đồng bộ thành công | Số công nợ gần nhất còn xem được và có mốc cập nhật cùng trạng thái lỗi. |
| Nhân viên chỉ được xem A | Chi tiết, tổng hợp và dữ liệu xuất của nhân viên chỉ phản ánh phạm vi được cấp. |
| Nhân viên có quyền xem công nợ của nhóm A | Danh sách, tổng hợp và dữ liệu xuất công nợ chỉ gồm khách hàng nhóm A. |
| Kỳ mới qua một cấp duyệt hoặc người thao tác thiếu quyền | Hệ thống chưa cho chốt kỳ. |
| Có giao dịch bổ sung vào kỳ đã chốt | Kết quả đã duyệt được giữ nguyên. Sau khi mở lại có phê duyệt, giao dịch được đưa vào đối soát và kỳ đi qua hai cấp duyệt trước khi chốt lại. |

## 9. Dashboard

**FR-17** — Dashboard hiển thị tổng số dư theo nguyên tệ, độ mới dữ liệu, tiền vào/ra theo kỳ và các kỳ đối soát cần xử lý hoặc chờ duyệt. Các chỉ tiêu tuân theo quyền chức năng và phạm vi tài khoản, có liên kết đến dữ liệu chi tiết. Hiển thị riêng thời điểm tính số dư và kỳ dòng tiền. Chỉ tiêu công nợ chờ phân tích chuyên sâu.

Nghiệm thu với người dùng chỉ có quyền tài khoản A. Dashboard và các trang mở từ chỉ tiêu chỉ phản ánh dữ liệu A. Nếu A thiếu mốc số dư hoặc kỳ có khoảng trống, dashboard phải hiển thị trạng thái tương ứng.

## 10. Phạm vi triển khai và nội dung chờ phân tích

**MVP đề xuất** gồm dashboard, quản lý tài khoản và số dư theo nguyên tệ, quản lý số dư khách hàng, nhập sao kê và Excel, phân loại giao dịch, liên kết chuyển nội bộ, đối soát theo kỳ, duyệt hai cấp, chốt và mở lại kỳ, phân quyền chức năng và phạm vi tài khoản. Thông báo ngân hàng và API QR được tích hợp theo từng nguồn sau khi xác định nhà cung cấp và dữ liệu thực tế.

**Quyết định đã chốt**

- Báo cáo và tổng hợp chỉ bao gồm các tài khoản đã khai báo trên hệ thống, trong phạm vi quyền của người xem.
- Quyền xem công nợ được cấp theo nhóm khách hàng và chức năng. Quyền duyệt ngoại lệ được cấp theo chức năng trong phạm vi được giao.
- Áp dụng chốt kỳ, duyệt hai cấp và mở lại kỳ bằng phê duyệt. Quyền thực hiện từng thao tác được cấp theo chức năng.

**Nội dung chờ phân tích**

- Người dùng sẽ cung cấp file sao kê mẫu. Khi có mẫu, xác định ngân hàng và định dạng ưu tiên, cột dữ liệu, định danh giao dịch, kỳ lịch sử và khả năng kiểm tra số dư đầu/cuối kỳ.
- Công nợ được phân tích chuyên sâu riêng. Phạm vi MVP của tích hợp công nợ sẽ được xác định sau khi làm rõ nghiệp vụ, API và chiều trao đổi dữ liệu.

## 11. Quản lý khách hàng

**FR-18** — Tạo, nhập và quản lý hồ sơ khách hàng trực tiếp trong FinManager. Tra cứu theo mã, tên và nhóm khách trong phạm vi được cấp. Hiển thị riêng số dư VND và RMB. Số dư dương là tiền khách đang có, số dư âm là công nợ khách phải trả theo nguyên tệ tương ứng. Mỗi nhóm khách là một bảng giá. Người có quyền có thể gán khách từ màn hình bảng giá hoặc chọn bảng giá khi tạo, cập nhật khách. Bảng giá có hiệu lực ngay khi lưu gán thành công. Số dư phát sinh từ giao dịch đã ghi nhận. Điều chỉnh thủ công chỉ làm thay đổi số dư sau khi được duyệt. Quyền xem số dư, lập và duyệt điều chỉnh, đổi nhóm được cấp theo từng thao tác. Chi tiết khách hàng gồm hồ sơ, thống kê và lịch sử giao dịch. Xem [đặc tả MH-24](dac-ta/man-hinh/MH-24-quan-ly-khach-hang.md).

## 12. Quản lý bảng giá đổi tệ

**FR-19** — Tạo và sửa bảng giá đổi RMB sang VND theo mã, tên và các dòng chi tiết. Mỗi dòng có khoảng số tiền Từ–Đến bằng RMB và tỷ giá VND/RMB cho Thẻ nhanh, Ali Việt, Wechat, Ali Trung, TTH, 1688 DN. Lưu từng dòng riêng và chặn khoảng chồng lấn trong cùng bảng giá. Cho phép gán bảng giá cho khách theo quyền, hỗ trợ lọc mã hoặc tên, trạng thái gán và xem bảng giá hiện hành của từng khách. Xem [đặc tả MH-28](dac-ta/man-hinh/MH-28-tao-sua-bang-gia-doi-te.md).

## 13. Cấu hình và nghiệp vụ theo tài khoản

**FR-20** — Mỗi tài khoản có mã, tên, mã ngân hàng, tên ngân hàng, số dư theo nguyên tệ và lần cập nhật. Cho phép cấu hình kênh gửi thông báo giao dịch và nguồn API đối tác nhận dữ liệu theo tài khoản. Từ hồ sơ tài khoản, người có quyền có thể xem lịch sử, nhập sao kê để đối soát chênh lệch và thêm giao dịch thủ công. Xem [MH-02 Quản lý tài khoản](dac-ta/man-hinh/MH-02-tai-khoan.md).

**FR-21** — Một hồ sơ tài khoản gốc quản lý được nhiều tài khoản phụ cùng ngân hàng, mỗi số có lịch sử và số dư riêng. Nhận diện số tài khoản từ notify, kể cả số che đã được ánh xạ. Notify thiếu số được tự gán khi cấu hình của điện thoại và ứng dụng ngân hàng chỉ có một số tài khoản. Các trường hợp chưa xác định được đưa vào hàng chờ. Quản trị viên cấp quyền theo từng tài khoản phụ. Tổng hợp tính một lần trên mỗi số ngân hàng độc lập và theo nguyên tệ. Xem [MH-33](dac-ta/man-hinh/MH-33-tai-khoan-con-va-phan-bo-giao-dich.md).

**FR-22** — Quản lý danh mục định danh nghiệp vụ. Cấu hình định danh mặc định theo tài khoản và theo chiều tiền vào/ra. Giao dịch thiếu mặc định hiển thị **Chưa xác định**. Hỗ trợ đổi định danh và thêm nhanh theo permission, có nhật ký. Xem [MH-34](dac-ta/man-hinh/MH-34-quan-ly-dinh-danh-giao-dich.md).

## 14. Giao dịch, duyệt và thống kê

**FR-23** — Thu nhận giao dịch từ thao tác tạo trên hệ thống, API ngân hàng, notify điện thoại và Excel sao kê. Giao dịch API/notify xác định đúng tài khoản và được xác định là duy nhất sẽ tự động duyệt, ghi nhận và cập nhật số dư. Kiểm tra trùng dựa trên thời gian, số tiền theo chiều, số dư sau giao dịch và mã giao dịch nếu có. Giao dịch nhập tay hoặc bổ sung từ sao kê cần duyệt. Đối soát phát hiện giao dịch thừa, thiếu hoặc sai, hỗ trợ bổ sung mã, xóa giao dịch sai hoặc thêm giao dịch mới. Duyệt thủ công và xóa giao dịch yêu cầu permission riêng và phạm vi tài khoản. Xem [MH-04](dac-ta/man-hinh/MH-04-giao-dich.md), [MH-31](dac-ta/man-hinh/MH-31-doi-soat-sao-ke-tai-khoan.md) và [MH-35](dac-ta/man-hinh/MH-35-duyet-giao-dich.md).

**FR-24** — Phân loại giao dịch và xác định khách hàng theo quyền. Thống kê theo khách hàng, phân loại, loại giao dịch và nguồn. Báo cáo tách nguyên tệ, truy được giao dịch cấu thành và tính mỗi giao dịch chuẩn một lần trong tổng chung. Xem [MH-36](dac-ta/man-hinh/MH-36-thong-ke-giao-dich.md).
