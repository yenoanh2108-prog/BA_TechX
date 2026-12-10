# 📑 TÀI LIỆU ĐẶC TẢ YÊU CẦU HỆ THỐNG (SYSTEM REQUIREMENT SPECIFICATION - SRS)
## DỰ ÁN: TECHX EQUIPMENT FULFILLMENT SYSTEM (`v2.0`)

| Hạng mục | Nội dung |
| :--- | :--- |
| **Mã tài liệu** | `SRS_TechX_v2.0` |
| **Phiên bản** | `2.0` (Chuẩn hóa 9 Functions ➔ 5 Use Cases) |
| **Đối tượng sử dụng** | Development Team · QA/QC Team · UI/UX Designer · UAT Team |
| **Tài liệu gốc đối chiếu** | [BRD](01_BRD_Business_Requirements.md) · [Use Case Spec](03_Use_Case_Specifications.md) · [Excel Spec 7 Sheets](excel/TechX_BA_Specification_v2.xlsx) |

---

## 1. Quy Ước & Thuật Ngữ (Conventions & Abbreviations)

| Thuật ngữ / Ký hiệu | Ý nghĩa |
| :--- | :--- |
| **SRS / BR / CBR** | System Requirement Specification / Business Rule / Common Business Rule |
| **UC / F** | Use Case (`UC01–UC05`) / Master Function (`F1–F9`) |
| **ET / MSG** | Email Template / System Message |
| **`O` / `O*` / `X`** | `O`: Quyền thao tác chính; `O*`: Quyền có điều kiện phạm vi (Data Scope); `X`: Không có quyền |
| **LM / Delegate** | Line Manager (Quản lý trực tiếp) / Người được ủy quyền duyệt Cấp 1 |
| **`[Field]` / `<<Field>>`** | Tên trường dữ liệu trên giao diện / Giá trị động trong Email Template |

---

## 2. Danh Mục 9 Chức Năng & Ánh Xạ Use Cases (F1–F9 ➔ UC01–UC05)

> Trong phân tích thiết kế phần mềm (Cockburn & UML Standard), **Function (`F1–F9`)** là các thao tác nghiệp vụ đơn lẻ trên UI, được gom nhóm thành **5 Use Cases (`UC01–UC05`)** trọn vẹn mục tiêu nghiệp vụ.

### 2.1 Danh mục 9 Chức năng Hệ thống (Master Function List)

| Mã Func | Module / Object | Trigger / Screen | Tên Chức năng | Mô tả mục tiêu |
| :---: | :--- | :--- | :--- | :--- |
| **F1** | `Equipment Request` | Form Tạo Yêu Cầu | **Submit Equipment Request** | Nhân viên chọn mẫu thiết bị từ `EquipmentCatalog`, nhập `ExpectedDate` ($\ge \text{Today} + 2\text{ days}$) và lý do ($10\text{–}500$ ký tự) để gửi duyệt. |
| **F2** | `Equipment Request` | Màn hình Danh sách & Chi tiết | **View Request List & Detail** | Hiển thị danh sách và chi tiết phiếu theo tiến trình 5 bước, lọc theo Data Scope từng vai trò. |
| **F3** | `Equipment Request` | Form Phê duyệt C1 | **Approve Request C1** | Line Manager (hoặc Active Delegate) duyệt C1, kiểm tra Anti-Self Approval và chuyển phiếu sang `2. Chờ duyệt Cấp 2`. |
| **F4** | `Equipment Request` | Form Phê duyệt C1 | **Reject Request C1** | Line Manager (hoặc Active Delegate) từ chối C1, bắt buộc nhập lý do ($10\text{–}500$ ký tự). |
| **F5** | `Equipment Request` | Form Phê duyệt C2 | **Approve Request C2 & Reserve Stock** | IT Manager duyệt C2 khi `AvailableStock > 0`, khóa giữ chỗ 1 máy (`ReservedStock +1`) và gán IT Support Owner. |
| **F6** | `Equipment Request` | Form Phê duyệt C2 | **Reject Request C2** | IT Manager từ chối C2 khi hết kho (`AvailableStock = 0`) hoặc không đạt chuẩn kỹ thuật/nghiệp vụ (không có tùy chọn Mua mới). |
| **F7** | `Equipment Request` | Form Bàn giao | **Handover Equipment & Bind Asset Tag + Serial** | IT Support Owner nhập tách biệt `Asset Tag` & `Serial Number`, upload ảnh chụp & biên bản ký nhận. |
| **F8** | `Equipment Request` | Chi tiết Bàn giao | **Confirm Handover Complete (Step 5)** | IT Support chốt hoàn thành Bước 5: chuyển trạng thái `5. Đã bàn giao (Hoàn thành)`, `ReservedStock -1`, `AllocatedStock +1`, khóa Read-only vĩnh viễn. |
| **F9** | `Delegation Config` | Form Cấu hình Ủy quyền | **Setup Approval Delegation Profile** | Line Manager (hoặc Admin TH2) cấu hình ủy quyền duyệt C1; kiểm tra `Anti-Loop <= 3 levels` & `Anti-Self Approval`. |

### 2.2 Bảng ánh xạ Use Case (`UC01–UC05`)

```mermaid
flowchart LR
    subgraph UC01 ["UC01: Submit & View Request"]
        F1["F1: Submit Request"]
        F2M["F2: View (Member Scope)"]
    end
    subgraph UC02 ["UC02: Level 1 Approval"]
        F3["F3: Approve C1"]
        F4["F4: Reject C1"]
        F2L["F2: View (LM/Delegate Scope)"]
    end
    subgraph UC03 ["UC03: Level 2 IT Approval"]
        F5["F5: Approve C2 & Reserve"]
        F6["F6: Reject C2"]
        F2I["F2: View (IT Scope)"]
    end
    subgraph UC04 ["UC04: Handover & Completion"]
        F7["F7: Bind Asset Tag + Serial"]
        F8["F8: Complete Step 5"]
        F2S["F2: View (Support Scope)"]
    end
    subgraph UC05 ["UC05: Delegation Setup"]
        F9["F9: Setup Delegation Profile"]
    end
    F1 --> F3 & F4
    F9 -. "Ủy quyền C1" .-> F3 & F4
    F3 --> F5 & F6
    F5 --> F7 --> F8
```

---

## 3. Ma Trận Phân Quyền (Permission Matrix)

| Mã Func | Chức năng | Employee | Line Manager | Delegate | IT Manager | IT Support Owner | System Admin |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **F1** | Submit Equipment Request *(Khởi tạo phiếu xin cấp)* | **O** | X | X | X | X | X |
| **F2** | View Request List & Detail *(Xem danh sách & Chi tiết)* | **O\*** | **O\*** | **O\*** | **O\*** | **O\*** | **O** |
| **F3** | Approve Request C1 *(Phê duyệt Cấp 1)* | X | **O** | **O\*** | X | X | X |
| **F4** | Reject Request C1 *(Từ chối Cấp 1)* | X | **O** | **O\*** | X | X | X |
| **F5** | Approve Request C2 & Reserve Stock *(Duyệt C2 & Giữ chỗ)* | X | X | X | **O** | X | X |
| **F6** | Reject Request C2 Out of Stock *(Từ chối C2)* | X | X | X | **O** | X | X |
| **F7** | Handover & Bind Asset Tag + Serial *(Gán mã & Bàn giao)* | X | X | X | X | **O** | X |
| **F8** | Confirm Handover Complete - Step 5 *(Hoàn thành Bước 5)* | X | X | X | X | **O** | **O** |
| **F9** | Setup Approval Delegation Profile *(Cấu hình Ủy quyền)* | X | **O** | X | X | X | **O** |

**Ghi chú Data Scope (`O*`):**
- `Employee`: Chỉ xem và hủy (khi đang ở Bước 1) các phiếu do **chính mình tạo**.
- `Line Manager`: Xem các phiếu thuộc **Phòng/Ban mình quản lý**; duyệt/từ chối phiếu ở trạng thái `1. Chờ duyệt Cấp 1`.
- `Delegate`: Xem và duyệt/từ chối C1 các phiếu thuộc phạm vi LM đã ủy quyền khi Profile `F9` đang `Active` (trừ phiếu do chính Delegate tạo ➔ `Anti-Self Approval`).
- `IT Manager`: Xem toàn bộ phiếu trong công ty; duyệt/từ chối các phiếu ở trạng thái `2. Chờ duyệt Cấp 2`.
- `IT Support Owner`: Xem toàn bộ/các task được phân công; thực hiện Bước 4 & Bước 5 trên phiếu được gán `Assigned_IT_Owner_ID`.

---

## 4. Quy Tắc Nghiệp Vụ Chung (Common Business Rules - CBR)

| Mã CBR | Tên Quy tắc | Mô tả chi tiết |
| :---: | :--- | :--- |
| **CBR-01** | **Tự động nạp `CreatorInfo`** | Khi mở form tạo phiếu, hệ thống tự động điền `RequesterID`, `RequesterName`, `Department`, `LineManagerID` từ User Session & Org Chart ở chế độ **Read-only**, không cho phép sửa tay. |
| **CBR-02** | **Chuẩn hóa độ dài văn bản** | Các trường lý do bắt buộc (*Lý do xin cấp*, *Lý do từ chối C1*, *Diễn giải từ chối C2*, *Giải trình ủy quyền "Khác"*) phải có độ dài từ **10 đến 500 ký tự**, hỗ trợ tiếng Việt UTF-8 có dấu. Các trường ghi chú tùy chọn (*Ý kiến duyệt C1*, *Ghi chú IT*, *Ghi chú bàn giao*) tối đa **500 ký tự**. |
| **CBR-03** | **Quy tắc Sinh mã định danh** | • Mã phiếu: `REQYYYYMMDDxxxx` (4 số tự tăng theo ngày).<br>• Mã ủy quyền: `DELYYYYMMxxxx`.<br>• Mã log: `LOGYYYYMMDDxxxx`.<br>• Asset Tag: `AST-TECHX-YYYY-xxxx` (duy nhất toàn kho).<br>• Serial Number: `SN-XXXX-YYYY-ZZ`. |
| **CBR-04** | **Kiểm tra Trạng thái & Khóa tương tranh** | Mọi thao tác chuyển trạng thái (`Approve`, `Reject`, `Cancel`, `Handover`, `Complete`) phải re-validate trạng thái hiện tại ở Backend trước khi commit DB; sử dụng transaction khi cập nhật `ReservedStock` / `AllocatedStock`. |
| **CBR-05** | **Khóa chỉnh sửa vĩnh viễn** | Phiếu ở trạng thái `5. Đã bàn giao (Hoàn thành)`, `6. Đã từ chối Cấp 1`, `7. Đã từ chối Cấp 2`, hoặc `8. Đã hủy` chuyển sang **Read-only vĩnh viễn**. |

---

## 5. User Stories & Acceptance Criteria (US & AC)

### US-01: Khởi tạo yêu cầu cấp phát thiết bị (`F1`)
- **As an** Employee (`Member`), **I want to** submit an equipment request from the company's standard catalog with auto-filled profile data and real-time stock visibility, **so that** my Line Manager and IT can process my request transparently.
- **Acceptance Criteria:**
  - **AC1.1 (Auto-fill):** Given logged-in Employee opens the create form, When page loads, Then `RequesterID`, `RequesterName`, `Department`, `LineManagerID` are displayed as Read-only.
  - **AC1.2 (Stock & Quantity):** When Employee selects an `EquipmentModel`, Then available stock (`AvailableStock`) is shown in red italic text (`* Tồn kho khả dụng: X máy`); if requested quantity > `AvailableStock`, show inline error and disable submit.
  - **AC1.3 (Validation):** Given `ExpectedDate < Today + 2 days` OR `Reason.length < 10`, When Employee clicks Submit, Then show red inline error and prevent submission.
  - **AC1.4 (Success):** Given valid inputs, When submitted, Then generate `REQYYYYMMDDxxxx`, set status `1. Chờ duyệt Cấp 1`, log `CREATE_REQUEST`, notify LM, and redirect to confirmation screen.

### US-02: Phê duyệt / Từ chối Cấp 1 (`F3`, `F4`)
- **As a** Line Manager (or Active Delegate), **I want to** approve or reject my subordinate's equipment request, **so that** only valid and budgeted requests proceed to IT evaluation.
- **Acceptance Criteria:**
  - **AC2.1 (Authorization & Read-only):** Non-authorized users only see the ticket in Read-only mode without Approve/Reject buttons.
  - **AC2.2 (Anti-Self Approval):** Given the ticket creator is currently an Active Delegate for their own LM, When ticket enters Step 2, Then the system routes approval to `SuperiorManagerID` and blocks self-approval.
  - **AC2.3 (Approve C1):** Clicking Approve updates status to `2. Chờ duyệt Cấp 2`, logs `IsDelegated` & `ActualApproverID`, and notifies IT Manager & Requester.
  - **AC2.4 (Reject C1):** Clicking Reject requires a reason ($10\text{–}500$ chars), updates status to `6. Đã từ chối Cấp 1`, and notifies Requester.

### US-03: Phê duyệt Cấp 2 & Khóa giữ chỗ kho (`F5`, `F6`)
- **As an** IT Manager, **I want to** verify real-time available stock, reserve a unit upon approval, and assign an IT Support Owner (or reject when out of stock), **so that** inventory is never overbooked.
- **Acceptance Criteria:**
  - **AC3.1 (Out-of-Stock Policy):** Given `AvailableStock == 0`, When IT Manager opens the ticket, Then the Approve C2 button is locked/disabled and only Reject C2 (`Kho hết hàng sẵn có`) is permitted; no Buy-New option exists.
  - **AC3.2 (Approve & Reserve):** Given `AvailableStock > 0` and an `IT_SupportOwnerID` is selected, When IT Manager clicks Approve C2, Then `ReservedStock` increments by `1`, ticket status moves to `3. Đã duyệt - Chờ bàn giao`, and IT Support Owner + Requester are notified.

### US-04: Bàn giao, Gán Asset Tag/Serial & Hoàn tất (`F7`, `F8`)
- **As an** IT Support Specialist, **I want to** record both Asset Tag and Hardware Serial Number separately, upload handover evidence, and confirm completion, **so that** stock and asset ownership are accurately updated.
- **Acceptance Criteria:**
  - **AC4.1 (Unique Asset Binding):** `AssetTag` (`AST-TECHX-YYYY-xxxx`) and `SerialNumber` (`SN-XXXX-YYYY-ZZ`) are both mandatory; duplicate `AssetTag` in inventory is rejected with error.
  - **AC4.2 (Evidence Upload):** Handover proof image (JPG/PNG/WEBP) and signed handover minutes (PDF/DOCX/Image, $\le 5\text{MB}$) must be attached before Step 5 completion.
  - **AC4.3 (Step 5 Auto-Update):** Clicking Complete updates ticket status to `5. Đã bàn giao (Hoàn thành)`, sets `ReservedStock -1`, `AllocatedStock +1`, binds `AssetTag` to `Requester_ID`, locks the ticket Read-only, and sends completion notifications.

### US-05: Cấu hình Ủy quyền Phê duyệt (`F9`)
- **As a** Line Manager, **I want to** delegate my C1 approval authority to an eligible colleague during my absence, **so that** team equipment requests are not delayed.
- **Acceptance Criteria:**
  - **AC5.1 (Constraints):** `FromDate >= Today`, `ToDate >= FromDate`, self-delegation is blocked, and only eligible active roles (Deputy, Peer LM, Director) appear in the dropdown.
  - **AC5.2 (Anti-Loop):** System validates the delegation chain so `DelegationLevel <= 3` and rejects any cyclic graph ($A \rightarrow B \rightarrow C \rightarrow A$).
  - **AC5.3 (Reason Detail):** Selecting reason `Khác` makes the detail textarea mandatory ($10\text{–}500$ chars).

---

## 6. Yêu Cầu Phi Chức Năng (Non-Functional Requirements - NFR)

| Nhóm NFR | Yêu cầu cụ thể |
| :--- | :--- |
| **Performance** | Thời gian tải danh sách phiếu và chi tiết phiếu $\le 2$ giây; truy vấn kiểm tra `AvailableStock` và khóa giữ chỗ phải hoàn tất trong transaction $< 500\text{ ms}$. |
| **Concurrency & Integrity** | Sử dụng cơ chế khóa lạc quan/bi quan (Optimistic/Pessimistic Locking) tại Bước 3 khi nhiều IT Manager duyệt đồng thời cùng 1 mẫu thiết bị còn `AvailableStock = 1`. |
| **Security & RBAC** | Kiểm tra phân quyền ở cả Frontend UI và Backend API (`O`, `O*`, `X`); ngăn chặn truy cập trái phép hoặc duyệt hộ khi hết hạn ủy quyền. |
| **Auditability** | Toàn bộ hành động thay đổi trạng thái, ủy quyền, giữ kho, gán tài sản phải ghi vào `Approval Log` kèm `Timestamp`, `ActorID`, `ApproverRoleType` (`Line Manager` / `Delegate`). |
| **File Upload & Encoding** | Hỗ trợ đầy đủ UTF-8 tiếng Việt có dấu; giới hạn file upload minh chứng $\le 5\text{ MB}$/file (PNG, JPG, PDF, DOCX). |

---

## 7. Danh Mục Thông Báo & Mẫu Email (Messages & Email Templates)

### 7.1 Thông báo hệ thống (System Messages)
| Mã MSG | Loại | Nội dung thông điệp |
| :---: | :--- | :--- |
| `MSG-01` | Inline Error | *Vui lòng nhập đầy đủ thông tin bắt buộc.* |
| `MSG-02` | Inline Error | *Lý do / diễn giải phải có độ dài từ 10 đến 500 ký tự.* |
| `MSG-03` | Inline Error | *Ngày mong muốn nhận thiết bị phải lớn hơn hoặc bằng Ngày hiện tại + 2 ngày.* |
| `MSG-04` | Error Popup | *Kho hiện đã hết hàng sẵn có cho mẫu thiết bị này. Vui lòng từ chối Cấp 2.* |
| `MSG-05` | Error Popup | *Không thể tự ủy quyền cho chính mình hoặc tạo vòng lặp ủy quyền vượt quá 3 cấp.* |
| `MSG-06` | Error Popup | *Mã tài sản (Asset Tag) đã tồn tại trong hệ thống.* |
| `MSG-07` | Toast Success | *Thao tác thành công! Trạng thái phiếu đã được cập nhật.* |

### 7.2 Mẫu Email Tự động (Email Templates)
| Mã ET | Sự kiện kích hoạt | Người nhận | Tiêu đề & Nội dung tóm tắt |
| :---: | :--- | :--- | :--- |
| `ET-01` | Submit thành công (`F1`) | Line Manager (hoặc Active Delegate) | `[TechX] Yêu cầu cấp phát thiết bị mới <<RequestID>> cần bạn phê duyệt Cấp 1` |
| `ET-02` | Phê duyệt C1 (`F3`) | IT Manager & Requester | `[TechX] Phiếu <<RequestID>> đã được duyệt Cấp 1 và chuyển chờ IT duyệt Cấp 2` |
| `ET-03` | Từ chối C1 / C2 (`F4`, `F6`) | Requester (CC: LM nếu C2) | `[TechX] Phiếu <<RequestID>> đã bị từ chối — Lý do: <<RejectReason>>` |
| `ET-04` | Phê duyệt C2 (`F5`) | IT Support Owner & Requester | `[TechX] Phân công bàn giao thiết bị cho phiếu <<RequestID>> (Đã giữ chỗ kho)` |
| `ET-05` | Hoàn thành Bước 5 (`F8`) | Requester, LM & IT Manager | `[TechX] Hoàn tất bàn giao thiết bị phiếu <<RequestID>> (Asset Tag: <<AssetTag>>)` |
| `ET-06` | Cấu hình Ủy quyền (`F9`) | Delegatee & Delegator LM | `[TechX] Thông báo ủy quyền phê duyệt Cấp 1 từ <<FromDate>> đến <<ToDate>>` |
