# Tài liệu đặc tả tham khảo — Biểu đồ đường giao dịch tài chính theo tài khoản

- **Mục đích:** Tài liệu thiết kế chuẩn (reusable specification) cho thành phần biểu đồ đường trực quan hóa biến động số dư theo từng tài khoản, hỗ trợ phát hiện thiếu giao dịch (đứt đoạn) và đối soát bù giao dịch. Có thể áp dụng trực tiếp cho các dự án ví điện tử, kế toán, quản lý dòng tiền hoặc đối soát ngân hàng.

---

## 1. Bối cảnh & Mục tiêu

Khi quản lý dòng tiền theo tài khoản (tài khoản ngân hàng, ví nội bộ, quỹ chi nhánh), bảng dữ liệu thuần túy khó giúp người vận hành nhận ra nhanh:
- Xu hướng tiền vào / tiền ra theo thời gian.
- Vị trí bị **thiếu (miss) giao dịch** do lỗi webhook, mất mạng hoặc lỗi bóc tách tin nhắn.

Biểu đồ đường giao dịch giải quyết bài toán này bằng cách **nối liên tiếp các điểm số dư theo đúng thứ tự thời gian** và **tự động ngắt (đứt đoạn)** tại đúng vị trí số dư không khớp.

---

## 2. Hợp đồng dữ liệu đầu vào (Data Contract)

Mỗi phần tử trong danh sách giao dịch cần tối thiểu các trường sau:

```ts
export interface BalanceTransactionPoint {
  id: number | string;            // Định danh duy nhất của giao dịch
  accountCode: string;            // Mã tài khoản / ví
  transSeq: string;               // Khóa sắp xếp thời gian (VD: yyMMddHHmmss theo múi giờ nghiệp vụ)
  transTimeUtc: string;           // Thời gian giao dịch chuẩn ISO-8601 UTC
  transType: 1 | -1;              // 1 = Tiền vào (+), -1 = Tiền ra (-)
  amount: number;                 // Số tiền giao dịch (giá trị dương)
  amountBefore: number | null;    // Số dư trước giao dịch (nếu null sẽ tự suy ra từ amountAfter)
  amountAfter: number | null;     // Số dư sau giao dịch (trục Y của biểu đồ)
  transCode?: string | null;      // Mã giao dịch ngân hàng (tùy chọn)
  referenceCode?: string | null;  // Mã tham chiếu đối soát (tùy chọn)
  message?: string;               // Nội dung / diễn giải giao dịch
}
```

### Quy tắc sắp xếp & chuẩn hóa
1. **Thứ tự thời gian:** Luôn sắp xếp **tăng dần** theo `(transSeq ASC, id ASC)` từ trái sang phải trước khi vẽ.
2. **Suy diễn số dư trước GD (`effectiveBefore`):**
   $$\text{effectiveBefore} = \begin{cases} \text{amountBefore} & \text{nếu } \text{amountBefore} \ne \text{null} \\ \text{amountAfter} - (\text{transType} \times \text{amount}) & \text{nếu } \text{amountAfter} \ne \text{null} \\ \text{null} & \text{ngược lại} \end{cases}$$

---

## 3. Quy tắc vẽ & Phát hiện đoạn đứt (Gap Detection)

### 3.1. Điều kiện hiển thị
- Chỉ vẽ biểu đồ khi người dùng đang lọc **duy nhất 1 tài khoản** (không trộn số dư của nhiều tài khoản trên cùng 1 đường).

### 3.2. Quy ước màu sắc
| Trạng thái | Màu chuẩn | Ý nghĩa |
| :--- | :--- | :--- |
| Tiền vào (`transType = 1`) | `#52c41a` (Xanh lá) | Điểm và đoạn nối liền nét hướng tới giao dịch cộng tiền |
| Tiền ra (`transType = -1`) | `#ff4d4f` (Đỏ) | Điểm và đoạn nối liền nét hướng tới giao dịch trừ tiền |
| Đứt đoạn (thiếu giao dịch) | `#faad14` (Cam, nét đứt) | Số dư không liên tục giữa 2 giao dịch liền kề |

### 3.3. Thuật toán phát hiện thiếu giao dịch
Với mỗi cặp điểm liên tiếp $(P_{i-1}, P_i)$:
- **Khớp liên tục:** `P[i-1].amountAfter !== null && P[i].effectiveBefore !== null && Math.round(P[i-1].amountAfter) === Math.round(P[i].effectiveBefore)` → vẽ **đường liền nét** màu xanh/đỏ theo `P[i].transType`.
- **Đứt đoạn (Miss GD):** Nếu không khớp hoặc thiếu số dư:
  - Không vẽ đường liền; thay bằng **nét đứt màu cam** và đặt nhãn hành động **`+ Chèn GD`** tại trung điểm $\left(\frac{x_1+x_2}{2}, \frac{y_1+y_2}{2}\right)$.
  - Tính sẵn chênh lệch gợi ý: $\Delta = P_i.\text{effectiveBefore} - P_{i-1}.\text{amountAfter}$ (nếu $\Delta > 0$ gợi ý cộng tiền, $\Delta < 0$ gợi ý trừ tiền).
  - Hiển thị trạng thái tổng quan trên tiêu đề biểu đồ: **`Số dư liên tục`** hoặc **`Phát hiện N đoạn đứt (thiếu GD)`**.

### 3.4. Hệ tọa độ & Scale
- **Trục Y:** Lấy `min` và `max` của `amountAfter` trong tập điểm đang hiển thị; vẽ 3 đường lưới ngang tại `Max`, `Mid`, `Min` với nhãn rút gọn (`K`, `M`, `B`).
- **Trục X:** Chia đều khoảng cách giữa các điểm (mặc định ~`76px`/điểm), nhân với hệ số `zoomLevel`, hiển thị nhãn thời gian ngắn (`DD/MM HH:mm`).

---

## 4. Tương tác người dùng (UX/UI)

| Thao tác | Hành vi yêu cầu |
| :--- | :--- |
| **Zoom (`-`, `100%`, `+`)** | Phóng to / thu nhỏ chiều ngang theo bước `25%` trong khoảng `60%` – `250%`. Khung chứa cuộn ngang mượt (`overflow-x: auto`). |
| **Hover vào điểm giao dịch** | Phóng to nhẹ điểm tròn và hiện **tooltip-popup** gồm: `Mã giao dịch` (fallback `#id`), `Số tiền (+/-)` ngăn cách hàng nghìn bằng dấu `,`, `Thời gian GD`, `Số dư sau GD`. |
| **Click vào điểm giao dịch** | Mở **Modal Chi tiết & Đối soát**: hiển thị chỉ đọc các trường tài chính (`Số tiền`, `Số dư trước`, `Số dư sau`), cho phép bổ sung `Mã giao dịch`, `Mã tham chiếu`, `Nội dung`. |
| **Click `+ Chèn GD` tại đoạn đứt** | Mở **Modal Chèn giao dịch bù**, tự điền sẵn `accountCode`, thời gian trung điểm $\frac{T_{\text{prev}} + T_{\text{next}}}{2}$, `amountBefore = prev.amountAfter`, `amountAfter = next.effectiveBefore`, `amount = |\Delta|` và `transType`. |

---

## 5. Quy tắc Validate khi chèn giao dịch bù

Khi chèn giao dịch mới $T_{\text{new}}$ giữa giao dịch trước $T_{\text{prev}}$ và giao dịch sau $T_{\text{next}}$:
1. **Ràng buộc thời gian:** Bắt buộc $T_{\text{prev}} \le T_{\text{new}} \le T_{\text{next}}$. Nếu sai, chặn submit và báo rõ mốc thời gian hợp lệ.
2. **Ràng buộc số tiền:** `amount > 0`, `transType ∈ {1, -1}`.
3. **Đồng bộ sau lưu:** Backend sinh `transSeq` từ `transTimeUtc`, cập nhật số dư tài khoản nếu giao dịch mới là mới nhất; Frontend tải lại danh sách để tự động nối liền đoạn đứt nếu số dư đã khớp.

---

## 6. Giao diện Component & Phân quyền gợi ý

### Props / Events chuẩn (áp dụng cho Vue / React / Angular)
- **Inputs (Props):**
  - `accountLabel: string` — Tên hiển thị của tài khoản.
  - `transactions: BalanceTransactionPoint[]` — Danh sách giao dịch của tài khoản đó.
  - `canInsert: boolean` — Bật/tắt quyền chèn giao dịch bù từ đoạn đứt.
- **Outputs (Events):**
  - `select(transaction)` — Khi người dùng click vào 1 điểm giao dịch.
  - `insertBetween({ prev, next, diff })` — Khi người dùng click `+ Chèn GD` trên đoạn đứt.

### Phân quyền & Responsive
- **Xem biểu đồ / Zoom / Tooltip / Xem chi tiết:** quyền đọc giao dịch (VD: `transaction:view`).
- **Chèn giao dịch bù & lưu đối soát:** quyền xử lý/đối soát (VD: `transaction:reconcile` hoặc `message:process`).
- **Mobile / Tablet:** Dùng SVG thuần (không phụ thuộc thư viện nặng), bọc trong vùng cuộn ngang để giữ rõ từng điểm và thao tác chạm chính xác.
