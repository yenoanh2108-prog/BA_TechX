# 📘 TÀI LIỆU YÊU CẦU NGHIỆP VỤ (BUSINESS REQUIREMENTS DOCUMENT - BRD)
## DỰ ÁN: HỆ THỐNG QUẢN LÝ & CẤP PHÁT THIẾT BỊ LÀM VIỆC TECHX (`TECHX EQUIPMENT FULFILLMENT SYSTEM`)

| Thuộc tính tài liệu | Chi tiết |
| :--- | :--- |
| **Mã dự án** | `TechX_14092026` |
| **Phiên bản** | `2.0` (Chuẩn hóa Senior BA) |
| **Tác giả (BA)** | OanhBA |
| **Phạm vi quy mô** | Doanh nghiệp 100 – 200+ nhân sự thuộc nhiều khối/phòng ban |
| **Tài liệu liên quan** | [SRS](02_SRS_System_Requirements_Spec.md) · [Use Cases](03_Use_Case_Specifications.md) · [Data Model & State](04_Data_Model_and_State_Lifecycle.md) · [Excel Spec](excel/TechX_BA_Specification_v2.xlsx) |

---

## 1. Bối Cảnh & Mục Tiêu Kinh Doanh (Business Context & Objectives)

### 1.1 Hiện trạng & Vấn đề (As-Is Pain Points)
Trước khi triển khai hệ thống, việc đề xuất cấp phát thiết bị làm việc (Laptop, màn hình rời, chuột & bàn phím, tai nghe, docking...) tại **TechX** được thực hiện thủ công qua Email hoặc ứng dụng chat nội bộ, gây ra các vấn đề:
1. **Thiếu minh bạch và mất dấu thông tin:** Nhân viên không biết phiếu đang nằm ở cấp duyệt nào, dễ bị trôi tin nhắn khi quản lý đi công tác hoặc nghỉ phép.
2. **Không kiểm soát được tồn kho khả dụng (Overbooking):** IT Manager không có công cụ đối soát tồn kho theo thời gian thực khi phê duyệt, dẫn đến tình trạng duyệt trùng hoặc hứa cấp máy khi kho đã hết.
3. **Thao tác nhập liệu lặp lại & sai sót:** Nhân viên phải tự điền thông tin cá nhân, phòng ban, tên quản lý trực tiếp mỗi lần gửi yêu cầu.
4. **Thiếu quản trị tài sản sau bàn giao:** Không tách biệt rõ ràng giữa Mã tài sản nội bộ (`Asset Tag`) và Số Serial phần cứng (`Serial Number`), thiếu lưu trữ biên bản bàn giao có chữ ký.

### 1.2 Mục tiêu nghiệp vụ (To-Be Business Objectives)
- **BO-01 — Số hóa quy trình 5 bước End-to-End:** Chuẩn hóa luồng từ lúc Nhân viên khởi tạo ➔ Duyệt Cấp 1 (LM) ➔ Duyệt Cấp 2 (IT) ➔ Bàn giao & Gán mã ➔ Hoàn tất & Trừ kho.
- **BO-02 — Kiểm soát tồn kho bằng cơ chế Khóa giữ chỗ (`ReservedStock`):** Đảm bảo số lượng thiết bị khả dụng luôn phản ánh chính xác ngay tại thời điểm phê duyệt Cấp 2.
- **BO-03 — Duy trì SLA phê duyệt khi Quản lý vắng mặt:** Hỗ trợ cơ chế Ủy quyền phê duyệt Cấp 1 (`Delegation Profile`) với ràng buộc chống tự duyệt và chống vòng lặp.
- **BO-04 — Truy vết & Kiểm toán toàn diện (Auditability):** Ghi nhận đầy đủ lịch sử thao tác, vai trò thực hiện thực tế (chính chủ hay ủy quyền), minh chứng bàn giao và khóa chỉnh sửa vĩnh viễn khi hoàn thành.

---

## 2. Phạm Vi Dự Án (Project Scope)

### 2.1 Trong phạm vi (In-Scope)
- Quản lý quy trình 5 bước cấp phát thiết bị từ danh mục chuẩn công ty (`EquipmentCatalog`).
- Tự động nạp thông tin người tạo (`CreatorInfo`) từ User Session & Org Chart ở chế độ Read-only.
- Phê duyệt Cấp 1 bởi Line Manager hoặc Active Delegate (hỗ trợ cả Ủy quyền chủ động TH1 và Ủy quyền khẩn cấp TH2).
- Phê duyệt Cấp 2 bởi IT Manager kèm đối soát tồn kho khả dụng và phân công IT Support Owner.
- Bàn giao thiết bị, gán tách biệt `Asset Tag` và `Serial Number`, upload ảnh chụp thực tế và biên bản có chữ ký.
- Tự động trừ/cập nhật trạng thái kho (`Reserved` ➔ `Allocated`) và gửi thông báo Email / In-App Notification.

### 2.2 Ngoài phạm vi (Out-of-Scope — v2.0)
- **Quy trình Mua mới (Procurement / Purchasing):** Đã được **loại bỏ hoàn toàn** khỏi module cấp phát theo chuẩn hóa v2.0. Nếu kho hết hàng (`AvailableStock = 0`), phiếu sẽ bị Từ chối Cấp 2 để xử lý theo quy trình mua sắm riêng biệt.
- Quy trình thu hồi, thanh lý, sửa chữa bảo hành tài sản sau khi đã bàn giao.
- Tích hợp hoạch toán kế toán / ERP tài chính.

---

## 3. Các Bên Liên Quan & Tác Nhân (Stakeholders & Actors)

| STT | Tác nhân (Actor) | Mã vai trò | Trách nhiệm chính trong nghiệp vụ |
| :---: | :--- | :--- | :--- |
| **1** | **Nhân viên** (`Employee / Member`) | `ROLE_EMPLOYEE` | Tạo phiếu xin cấp thiết bị từ `EquipmentCatalog`, theo dõi tiến độ 5 bước, hủy phiếu khi còn ở Bước 1, nhận máy và ký biên bản bàn giao. |
| **2** | **Quản lý trực tiếp** (`Line Manager - LM`) | `ROLE_LINE_MANAGER` | Phê duyệt hoặc Từ chối Cấp 1 dựa trên nhu cầu công việc và ngân sách phòng ban; thiết lập hồ sơ ủy quyền (`F9`) khi vắng mặt. |
| **3** | **Người được ủy quyền** (`Delegate`) | `ROLE_DELEGATE` | Thực hiện Phê duyệt/Từ chối Cấp 1 thay cho Line Manager trong khoảng thời gian ủy quyền hợp lệ; tuân thủ quy tắc Anti-Self Approval & Anti-Loop. |
| **4** | **Quản lý IT** (`IT Manager / Line IT`) | `ROLE_IT_MANAGER` | Thẩm định kỹ thuật, đối soát tồn kho khả dụng (`AvailableStock`), phê duyệt Cấp 2 + giữ chỗ kho + phân công IT Support Owner, hoặc bắt buộc Từ chối C2 nếu hết kho. |
| **5** | **Cán bộ IT Support** (`IT Support Owner`) | `ROLE_IT_SUPPORT` | Chuẩn bị & cài đặt thiết bị, dán tem & nhập tách biệt `Asset Tag` + `Serial Number`, bàn giao thực tế, upload minh chứng và bấm Hoàn thành Bước 5. |
| **6** | **Hệ thống tự động** (`System Job`) | `ROLE_SYSTEM` | Nạp tự động `CreatorInfo`, kiểm tra Anti-Loop & hết hạn ủy quyền, khóa/giải phóng `ReservedStock`, khóa phiếu Read-only khi hoàn tất và gửi Notification/Email. |
| **7** | **Quản trị hệ thống** (`System Admin`) | `ROLE_ADMIN` | Quản trị tài khoản, Org Chart, danh mục thiết bị, và xử lý ủy quyền khẩn cấp (TH2 Emergency Reassign) khi LM vắng mặt đột xuất. |

---

## 4. Quy Trình Nghiệp Vụ Cốt Lõi 5 Bước End-to-End

```mermaid
flowchart TD
    Start(("🟢 Bắt đầu")) --> Step1["<b>BƯỚC 1: KHỞI TẠO (Member)</b><br/>Tự động điền CreatorInfo; chọn thiết bị từ Catalog;<br/>ExpectedDate >= Today + 2; Lý do >= 10 ký tự"]
    Step1 --> State1["Trạng thái: <b>1. Chờ duyệt Cấp 1</b>"]
    State1 -. "Member tự hủy" .-> State8(["<b>8. Đã hủy</b>"])
    State1 --> CheckSelf{"Delegate chính là<br/>Người tạo ticket?"}
    CheckSelf -- "Có (Anti-Self Approval)" --> Escalate["Chuyển cấp duyệt lên<br/><b>SuperiorManagerID</b>"]
    CheckSelf -- "Không" --> Step2["<b>BƯỚC 2: PHÊ DUYỆT C1 (LM / Delegate)</b>"]
    Escalate --> Step2
    Step2 -- "Từ chối C1 (Lý do >= 10 ký tự)" --> State6(["<b>6. Đã từ chối Cấp 1</b>"])
    Step2 -- "Đồng ý Phê duyệt C1" --> State2["Trạng thái: <b>2. Chờ duyệt Cấp 2</b>"]
    State2 --> Step3{"<b>BƯỚC 3: ĐỐI SOÁT KHO (IT Manager)</b><br/>AvailableStock > 0?"}
    Step3 -- "AvailableStock = 0 (Hết kho)" --> ForceRej["Bắt buộc Từ chối C2<br/><i>(Không có option Mua mới)</i>"] --> State7(["<b>7. Đã từ chối Cấp 2</b>"])
    Step3 -- "Từ chối kỹ thuật/nghiệp vụ" --> State7
    Step3 -- "Còn hàng & Đồng ý C2" --> Reserve["Khóa giữ chỗ: <b>ReservedStock +1</b><br/>Gán <b>IT Support Owner</b>"]
    Reserve --> State3["Trạng thái: <b>3. Đã duyệt - Chờ bàn giao</b>"]
    State3 --> Step4["<b>BƯỚC 4: BÀN GIAO (IT Support)</b><br/>Cài đặt máy; nhập tách biệt:<br/>• Asset Tag (AST-TECHX-YYYY-xxxx)<br/>• Serial Number (SN-XXXX-YYYY-ZZ)"]
    Step4 --> State4["Trạng thái: <b>4. Đang bàn giao</b>"]
    State4 --> Step5["<b>BƯỚC 5: HOÀN TẤT (IT Support & System)</b><br/>Upload ảnh thực tế + biên bản có chữ ký<br/>ReservedStock -1 | AllocatedStock +1<br/>Khóa phiếu Read-only vĩnh viễn"]
    Step5 --> State5(["✅ <b>5. Đã bàn giao (Hoàn thành)</b>"])
```

---

## 5. Quy Tắc Nghiệp Vụ Trọng Tâm (Core Business Rules)

### 5.1 Policy Hết Kho 100% (No Buy-New Option)
- Tại Bước 3, việc cấp phát chỉ được thực hiện từ kho TechX hiện có.
- Nếu `AvailableStock = 0`, hệ thống **khóa nút Phê duyệt Cấp 2** và bắt buộc IT Manager thực hiện **Từ chối Cấp 2 (`ST_REJECTED_IT`)** với nhóm lý do *"Kho hết hàng sẵn có"* và diễn giải chi tiết ($\ge 10$ ký tự).

### 5.2 Logic Tồn Kho & Khóa Giữ Chỗ (Inventory & Reserved Stock)
Công thức tính tồn kho khả dụng theo thời gian thực:

$$\text{AvailableStock} = \text{TotalStock} - \text{AllocatedStock} - \text{ReservedStock}$$

- **Khi IT Manager duyệt Cấp 2 (Bước 3):** `ReservedStock = ReservedStock + 1` (khóa giữ chỗ ngay lập tức để tránh 2 phiếu cùng duyệt 1 máy cuối cùng trong kho).
- **Khi IT Support hoàn thành Bước 5:** `ReservedStock = ReservedStock - 1` và `AllocatedStock = AllocatedStock + 1`, đồng thời cập nhật `Current Assigned Employee = Requester_ID`.

### 5.3 Định Danh Tài Sản Tách Biệt (Asset Tag vs. Serial Number)
Tại Bước 4, hệ thống bắt buộc tách biệt 2 trường dữ liệu:
1. **Asset Tag (`AST-TECHX-YYYY-xxxx`):** Mã tem tài sản nội bộ do TechX dán lên thiết bị (kiểm tra tính duy nhất toàn hệ thống).
2. **Serial Number (`SN-XXXX-YYYY-ZZ`):** Mã Serial phần cứng của nhà sản xuất.

### 5.4 Quy Tắc Ủy Quyền Phê Duyệt C1 Nâng Cao (`F9`)
- **TH1 (Ủy quyền chủ động):** Line Manager tự cấu hình `FromDate`, `ToDate`, `DelegateID` (chỉ gợi ý nhân sự hợp lệ cùng khối/phòng ban: Phó phòng, LM đồng cấp, Director đang `Active`) và Lý do (*Đi công tác / Nghỉ phép / Khác*).
- **TH2 (Ủy quyền khẩn cấp - Emergency Reassign):** Khi LM1 vắng mặt đột xuất chưa kịp cài TH1, System Admin hoặc HR Admin gán người duyệt thay thế trực tiếp trên ticket đang ở trạng thái `1. Chờ duyệt Cấp 1` để đảm bảo SLA.
- **Anti-Self Approval:** Nếu người tạo ticket chính là Delegate đang `Active`, hệ thống không cho phép Delegate tự duyệt phiếu của mình mà tự động leo cấp (escalate) lên `SuperiorManagerID` của LM gốc.
- **Anti-Loop (Chống vòng lặp):** Giới hạn chuỗi ủy quyền tối đa **3 cấp** (`DelegationLevel <= 3`), tự động chặn các cấu hình tạo vòng lặp khép kín ($A \rightarrow B \rightarrow C \rightarrow A$) hoặc tự ủy quyền cho chính mình.
- **Tự động kích hoạt & hết hạn:** Profile chuyển `Scheduled` $\rightarrow$ `Active` khi đến `FromDate` và tự động chuyển `Expired` khi qua `ToDate`, khôi phục quyền cho LM gốc.

---

## 6. Tiêu Chuẩn SLA Cấp Phát Theo Danh Mục Thiết Bị

Dựa trên dữ liệu chuẩn từ [TechX_Equipment_Catalog.xlsx](excel/TechX_Equipment_Catalog.xlsx) (25 mẫu thiết bị tiêu chuẩn):

| Nhóm thiết bị | Số mẫu tiêu chuẩn | Standard SLA | Ví dụ cấu hình tiêu biểu |
| :--- | :---: | :---: | :--- |
| **Laptop & Máy trạm** | 9 mẫu | `3 - 5 ngày làm việc` | MacBook Pro 16" M3 Max, MacBook Pro 14" M3 Pro, MacBook Air M2, Dell XPS 15 9530, ThinkPad T14s Gen 4, HP EliteBook 840 G10 |
| **Màn hình rời** | 5 mẫu | `2 - 3 ngày làm việc` | Dell UltraSharp U2723QE 4K, LG 27UP850-W 4K, Dell P2422H FHD, ASUS ProArt PA278QV, Samsung ViewFinity S8 32" |
| **Chuột & Bàn phím** | 4 mẫu | `1 - 2 ngày làm việc` | Combo Logitech MX Keys S + MX Master 3S, Keychron K2 Pro, Combo Logitech MK270 |
| **Tai nghe & Audio** | 4 mẫu | `2 - 3 ngày làm việc` | Sony WH-1000XM5, Jabra Evolve2 65 Flex, Jabra Speak2 75, Apple AirPods Pro Gen 2 |
| **Docking & Phụ kiện** | 3 mẫu | `2 - 5 ngày làm việc` | Dell Thunderbolt 4 Dock WD22TB4, Anker 577 13-in-1, Wacom Intuos Pro Medium |

> **Ràng buộc ngày mong muốn nhận (`ExpectedDate`):** Nhân viên chỉ được chọn ngày nhận $\ge \text{Today} + 2\text{ days}$ để đảm bảo thời gian xử lý tối thiểu qua 2 cấp duyệt và chuẩn bị bàn giao.
