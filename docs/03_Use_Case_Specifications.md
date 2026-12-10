# 📋 ĐẶC TẢ CHI TIẾT CÁC USE CASE (USE CASE SPECIFICATIONS)
## DỰ ÁN: TECHX EQUIPMENT FULFILLMENT SYSTEM (`v2.0` — 5 STEPS END-TO-END)

| Tài liệu liên quan | Đường dẫn |
| :--- | :--- |
| **BRD / SRS** | [01_BRD_Business_Requirements.md](01_BRD_Business_Requirements.md) · [02_SRS_System_Requirements_Spec.md](02_SRS_System_Requirements_Spec.md) |
| **Sơ đồ Draw.io UC01–UC05** | [diagrams/drawio/uc-flows/](../diagrams/drawio/uc-flows/) |
| **Sơ đồ PlantUML** | [diagrams/plantuml/](../diagrams/plantuml/) |

---

## 🧭 Tổng Quan 5 Use Cases

| Mã UC | Tên Use Case | Functions | Actor chính |
| :---: | :--- | :---: | :--- |
| **UC01** | Submit & View Equipment Request *(Khởi tạo & Xem Yêu cầu)* | `F1`, `F2` | Nhân viên (`Member`) |
| **UC02** | Level 1 Request Approval *(Phê duyệt Cấp 1)* | `F3`, `F4`, `F2` | `Line Manager`, `Delegate` |
| **UC03** | Level 2 IT Approval & Allocation *(Phê duyệt & Điều phối Cấp 2 IT)* | `F5`, `F6`, `F2` | `IT Manager` |
| **UC04** | Equipment Handover & Completion *(Bàn giao & Hoàn tất)* | `F7`, `F8`, `F2` | `IT Support Owner`, `System` |
| **UC05** | Setup Approval Delegation Profile *(Cấu hình Ủy quyền)* | `F9` | `Line Manager`, `System Admin` |

---

## 🟢 UC01: Submit & View Equipment Request (`F1`, `F2`)

### 1. Thông tin tổng quan
| Hạng mục | Nội dung chi tiết |
| :--- | :--- |
| **Use Case ID & Name** | `UC01 — Submit & View Equipment Request` |
| **Actor(s)** | Nhân viên (`Member / Requester`) |
| **Trigger / Screen** | Chọn **"Tạo Yêu Cầu Mới"** hoặc mở chi tiết phiếu từ **"Danh sách phiếu của tôi"** ([step1_01](../prototype/wireframes/step1_01_member_create_request.html), [step1_03](../prototype/wireframes/step1_03_member_ticket_list.html)) |
| **Pre-condition** | 1. Người dùng đã đăng nhập thành công.<br>2. Tài khoản ở trạng thái `Active` với vai trò `ROLE_EMPLOYEE`. |
| **Post-condition** | 1. Phiếu `#REQYYYYMMDDxxxx` được tạo với trạng thái `1. Chờ duyệt Cấp 1` (`ST_PENDING_LM`).<br>2. Ghi `Approval Log`, gửi thông báo cho Line Manager và chuyển sang màn hình xác nhận ([step1_02](../prototype/wireframes/step1_02_member_submitted_success.html)). |

### 2. Luồng xử lý (Flows)
- **Main Flow (Khởi tạo & Gửi):**
  1. Hệ thống tự động nạp khối `CreatorInfo` dạng Read-only (`RequesterID`, `RequesterName`, `Department`, `LineManagerID`).
  2. Nhân viên chọn **Loại thiết bị** (`Laptop`, `Màn hình rời`, `Chuột & Bàn phím`, `Tai nghe & Audio`, `Docking & Phụ kiện`).
  3. Nhân viên chọn **Mẫu thiết bị** từ `EquipmentCatalog`; hệ thống hiển thị tồn kho khả dụng bằng chữ đỏ nghiêng (`* Tồn kho khả dụng: X máy`).
  4. Nhân viên chọn **Ngày mong muốn nhận (`ExpectedDate`)** ($\ge \text{Today} + 2\text{ days}$) và nhập **Lý do xin cấp** ($10\text{–}500$ ký tự).
  5. Bấm **"Gửi Yêu Cầu Cấp Phát"** ➔ Hệ thống kiểm tra hợp lệ, sinh mã `REQYYYYMMDDxxxx`, lưu trạng thái `1. Chờ duyệt Cấp 1`, ghi Audit Log và bắn Email/In-App Notification cho Line Manager.
- **Alternative Flow A1 — Chọn cấu hình đặc thù (`Khác`):** Nếu chọn option `Khác`, hiển thị ô Textarea `CustomConfig` bắt buộc nhập mô tả chi tiết cấu hình.
- **Alternative Flow A2 — Hủy phiếu (`Cancel Request`):** Khi phiếu đang ở trạng thái `1. Chờ duyệt Cấp 1`, Member có thể bấm **Hủy yêu cầu** ➔ trạng thái chuyển thành `8. Đã hủy` (`ST_CANCELLED`).
- **Exception Flow E1 — Vượt tồn kho / Sai validation:** Nếu số lượng $> \text{AvailableStock}$, `ExpectedDate < Today + 2`, hoặc lý do $< 10$ ký tự ➔ Hiển thị lỗi viền đỏ tại ô vi phạm và khóa nút Gửi.

### 3. Business Rules (`BR01.1 – BR01.6`)
| Step | BR Code | Mô tả chi tiết |
| :--- | :---: | :--- |
| **Step 1: Phân quyền & Scope** | `BR01.1` | Mọi `Active` Member được tạo phiếu; tự động nạp Read-only `CreatorInfo`; ở màn hình danh sách chỉ xem phiếu do **chính mình tạo** (`O*`). |
| **Step 2: Tồn kho & Thời gian** | `BR01.2` | Hiển thị `AvailableStock` chữ đỏ nghiêng; khóa gửi nếu số lượng xin $> \text{AvailableStock}$; `ExpectedDate >= Today + 2 days`. |
| **Step 3: Trạng thái & Hủy** | `BR01.3` | Mã phiếu duy nhất `REQYYYYMMDDxxxx`; chỉ được phép Hủy phiếu khi ở trạng thái `1. Chờ duyệt Cấp 1`. |
| **Step 4: Validation nhập liệu** | `BR01.4` | Lý do xin cấp bắt buộc từ **10 đến 500 ký tự** (UTF-8); bắt buộc `CustomConfig` nếu chọn `Khác`. |
| **Step 5: Lưu DB & Audit Log** | `BR01.5` | Sinh mã phiếu, gán `ST_PENDING_LM`, ghi log `CREATE_REQUEST` (`RequesterID`, `Timestamp`). |
| **Step 6: Thông báo** | `BR01.6` | Gửi Email & In-App Notification cho Line Manager (yêu cầu duyệt C1) và xác nhận cho Requester. |

---

## 🟠 UC02: Level 1 Request Approval (`F3`, `F4`, `F2`)

### 1. Thông tin tổng quan
| Hạng mục | Nội dung chi tiết |
| :--- | :--- |
| **Use Case ID & Name** | `UC02 — Level 1 Request Approval (LM / Delegate)` |
| **Actor(s)** | Quản lý trực tiếp (`Line Manager`), Người được ủy quyền (`Delegate`) |
| **Trigger / Screen** | Mở phiếu chờ duyệt C1 từ danh sách ([step2_01](../prototype/wireframes/step2_01_lm_request_list.html)) và chọn **"✓ Phê duyệt C1"** hoặc **"✕ Từ chối C1"** ([step2_02](../prototype/wireframes/step2_02_lm_approve_detail.html)) |
| **Pre-condition** | 1. Người dùng là Direct LM theo Org Chart hoặc Active Delegate theo `UC05`.<br>2. Phiếu ở đúng trạng thái `1. Chờ duyệt Cấp 1` (`ST_PENDING_LM`). |
| **Post-condition** | • **Duyệt:** Chuyển `2. Chờ duyệt Cấp 2` (`ST_PENDING_IT`), ghi vết `IsDelegated` & `ActualApproverID`, thông báo IT Manager & Requester.<br>• **Từ chối:** Chuyển `6. Đã từ chối Cấp 1` (`ST_REJECTED_LM`), thông báo Requester. |

### 2. Luồng xử lý (Flows)
- **Main Flow (Phê duyệt C1):**
  1. LM / Active Delegate mở chi tiết phiếu. Hệ thống xác thực quyền duyệt và kiểm tra trạng thái `ST_PENDING_LM`.
  2. **Kiểm tra Anti-Self Approval:** Nếu `RequesterID == ActiveDelegateID` ➔ Hệ thống tự động đẩy ticket lên `SuperiorManagerID` của LM gốc.
  3. Người duyệt nhập ý kiến (Optional, $\le 500$ ký tự) và bấm **"✓ Phê duyệt C1"**.
  4. Hệ thống cập nhật trạng thái $\rightarrow$ `2. Chờ duyệt Cấp 2`, ghi Audit Log (`ActualApproverID`, `IsDelegated`), gửi notification cho IT Manager & Requester.
- **Alternative Flow A1 — Từ chối C1 (`F4`):** Bấm **"✕ Từ chối"**, nhập bắt buộc lý do ($10\text{–}500$ ký tự) ➔ Trạng thái chuyển `6. Đã từ chối Cấp 1`, gửi thông báo cho Requester.
- **Alternative Flow A2 — Chuyển tiếp sang Ủy quyền (`F9`):** Trên màn hình chi tiết, LM có thể bấm **"Chuyển Phê Duyệt"** để thiết lập nhanh hồ sơ ủy quyền (`UC05`).
- **Exception Flow E1 — Hết hạn ủy quyền / Sai quyền:** Nếu Profile `F9` hết hạn hoặc user không có quyền ➔ Hiển thị Read-only / vô hiệu hóa nút duyệt và báo lỗi.

### 3. Business Rules (`BR02.1 – BR02.6`)
| Step | BR Code | Mô tả chi tiết |
| :--- | :---: | :--- |
| **Step 1: Phân quyền & Scope** | `BR02.1` | Chỉ Direct LM hoặc Active Delegate thấy nút Duyệt/Từ chối; vai trò khác xem Read-only. LM chỉ xem phiếu thuộc phòng/ban quản lý (`O*`). |
| **Step 2: Hạn ủy quyền & Anti-Self** | `BR02.2` | Delegate phải có Profile `Active` và thời gian nằm trong `[FromDate, ToDate]`. Áp dụng **Anti-Self Approval**: tự động leo cấp `SuperiorManagerID` nếu Delegate tự tạo phiếu. |
| **Step 3: State Validation** | `BR02.3` | Phiếu phải đang ở `1. Chờ duyệt Cấp 1`; nếu đã bị hủy/xử lý trước đó thì khóa thao tác. |
| **Step 4: Validation ý kiến/từ chối** | `BR02.4` | Phê duyệt: ý kiến Optional ($\le 500$ ký tự). Từ chối: lý do **bắt buộc** từ **10 đến 500 ký tự**. |
| **Step 5: Chuyển trạng thái & Log** | `BR02.5` | Duyệt $\rightarrow$ `ST_PENDING_IT`; Từ chối $\rightarrow$ `ST_REJECTED_LM`. Ghi rõ `ActualApproverID`, `ApproverRoleType`, `IsDelegated`, `Timestamp`. |
| **Step 6: Thông báo** | `BR02.6` | Duyệt: gửi IT Manager & Requester. Từ chối: gửi Requester kèm lý do từ chối. |

---

## 🟣 UC03: Level 2 IT Approval & Allocation (`F5`, `F6`, `F2`)

### 1. Thông tin tổng quan
| Hạng mục | Nội dung chi tiết |
| :--- | :--- |
| **Use Case ID & Name** | `UC03 — Level 2 IT Approval & Allocation (IT Manager)` |
| **Actor(s)** | Quản lý IT (`IT Manager / Line IT`) |
| **Trigger / Screen** | Mở phiếu chờ duyệt C2 ([step3_01](../prototype/wireframes/step3_01_it_request_list.html)) và thao tác trên chi tiết ([step3_02](../prototype/wireframes/step3_02_it_approve_detail.html)) |
| **Pre-condition** | 1. Người dùng có Role `ROLE_IT_MANAGER`.<br>2. Phiếu ở đúng trạng thái `2. Chờ duyệt Cấp 2` (`ST_PENDING_IT`). |
| **Post-condition** | • **Còn kho & Duyệt:** Chuyển `3. Đã duyệt - Chờ bàn giao` (`ST_PENDING_HANDOVER`), `ReservedStock +1`, gán `IT_SupportOwnerID`.<br>• **Hết kho / Từ chối:** Chuyển `7. Đã từ chối Cấp 2` (`ST_REJECTED_IT`). |

### 2. Luồng xử lý (Flows)
- **Main Flow (Còn hàng & Duyệt C2):**
  1. IT Manager mở chi tiết phiếu, đối soát `AvailableStock` theo thời gian thực.
  2. Với `AvailableStock > 0`, IT Manager chọn **Cán bộ IT Support Owner** từ danh sách kỹ thuật viên `Active`, nhập ghi chú (Optional) và bấm **"✓ Phê duyệt Cấp 2 IT"**.
  3. Hệ thống thực hiện transaction: `ReservedStock = ReservedStock + 1`, cập nhật trạng thái `3. Đã duyệt - Chờ bàn giao`, gán `IT_SupportOwnerID`, ghi Audit Log và thông báo cho IT Support Owner + Requester.
- **Exception / Mandatory Flow E1 — Hết kho (`AvailableStock == 0`):**
  1. Hệ thống **khóa nút Phê duyệt C2** (vì đã loại bỏ hoàn toàn phương án Mua mới).
  2. Bắt buộc IT Manager chọn nhóm lý do *"Kho hết hàng sẵn có"*, nhập diễn giải ($10\text{–}500$ ký tự) và bấm **"✕ Từ chối C2"** ➔ Trạng thái `7. Đã từ chối Cấp 2`.
- **Alternative Flow A1 — Từ chối do kỹ thuật/nghiệp vụ:** Dù còn hàng, IT Manager vẫn có thể từ chối với lý do *"Không đạt chuẩn kỹ thuật/nghiệp vụ"* ($\ge 10$ ký tự).

### 3. Business Rules (`BR03.1 – BR03.6`)
| Step | BR Code | Mô tả chi tiết |
| :--- | :---: | :--- |
| **Step 1: Phân quyền & Scope** | `BR03.1` | Chỉ `IT Manager` được thấy Form gán IT Support Owner và nút Duyệt/Từ chối C2; xem toàn bộ phiếu công ty (`O`). |
| **Step 2: Đối soát kho & Bỏ Mua mới** | `BR03.2` | **Loại bỏ hoàn toàn tùy chọn Mua mới.** Nếu `AvailableStock == 0` ➔ khóa Phê duyệt, bắt buộc Từ chối C2. Nếu còn hàng ➔ bắt buộc chọn 01 `IT_SupportOwnerID` `Active`. |
| **Step 3: State Validation** | `BR03.3` | Phiếu phải đang ở `2. Chờ duyệt Cấp 2`. |
| **Step 4: Validation nhập liệu** | `BR03.4` | Duyệt: ghi chú Optional ($\le 500$ ký tự). Từ chối: bắt buộc chọn nhóm lý do và nhập diễn giải ($10\text{–}500$ ký tự). |
| **Step 5: Giữ chỗ kho & Chuyển trạng thái** | `BR03.5` | Duyệt: `ST_PENDING_HANDOVER`, gán `IT_SupportOwnerID`, `ReservedStock +1`. Từ chối: `ST_REJECTED_IT`. Ghi Audit Log. |
| **Step 6: Thông báo** | `BR03.6` | Duyệt: thông báo IT Support Owner & Requester. Từ chối: thông báo Requester & Line Manager. |

---

## 🔵 UC04: Equipment Handover & Completion (`F7`, `F8`, `F2`)

### 1. Thông tin tổng quan
| Hạng mục | Nội dung chi tiết |
| :--- | :--- |
| **Use Case ID & Name** | `UC04 — Equipment Handover & Completion (IT Support & System)` |
| **Actor(s)** | `IT Support Owner`, Hệ thống tự động (`System`) |
| **Trigger / Screen** | Mở task từ danh sách bàn giao ([step4_01](../prototype/wireframes/step4_01_support_task_list.html)) và xử lý trên chi tiết bàn giao ([step4_02](../prototype/wireframes/step4_02_support_handover_detail.html)) |
| **Pre-condition** | 1. Người dùng là `Assigned_IT_Owner_ID` (hoặc `System Admin` khi chốt Bước 5).<br>2. Phiếu ở trạng thái `3. Đã duyệt - Chờ bàn giao` (Bước 4) hoặc `4. Đang bàn giao` (Bước 5). |
| **Post-condition** | 1. `AssetTag` và `SerialNumber` tách biệt được lưu hợp lệ & duy nhất.<br>2. Phiếu chuyển `5. Đã bàn giao (Hoàn thành)` (`ST_COMPLETED`) và **khóa Read-only vĩnh viễn**.<br>3. `ReservedStock -1`, `AllocatedStock +1`, gán sở hữu tài sản cho `RequesterID`. |

### 2. Luồng xử lý (Flows)
1. **Bước 4 — Chuẩn bị & Gán định danh (`F7`):**
   - IT Support mở phiếu ở trạng thái `3. Đã duyệt - Chờ bàn giao`, chuẩn bị máy & cài đặt phần mềm tiêu chuẩn.
   - Nhập **bắt buộc 2 trường tách biệt**: `AssetTag` (`AST-TECHX-YYYY-xxxx`) và `SerialNumber` (`SN-XXXX-YYYY-ZZ`).
   - Hệ thống kiểm tra `AssetTag` duy nhất toàn kho ➔ Lưu thông tin và chuyển phiếu sang `4. Đang bàn giao`.
2. **Bước 5 — Bàn giao thực tế & Chốt hoàn thành (`F8`):**
   - IT Support giao máy cho nhân viên, upload **Ảnh chụp bàn giao thực tế** (JPG/PNG/WEBP) và **Biên bản bàn giao có chữ ký** (PDF/DOCX/Image, $\le 5\text{MB}$/file).
   - Bấm **"✓ Xác nhận Bàn giao & Hoàn thành"**.
   - Hệ thống tự động: chuyển trạng thái `5. Đã bàn giao (Hoàn thành)`, cập nhật `ReservedStock -1`, `AllocatedStock +1`, cập nhật `EquipmentInventory` (`Status = Allocated`, `User_Owner_ID = RequesterID`), khóa Read-only vĩnh viễn và gửi thông báo hoàn tất cho Requester, LM & IT Manager.

### 3. Business Rules (`BR04.1 – BR04.6`)
| Step | BR Code | Mô tả chi tiết |
| :--- | :---: | :--- |
| **Step 1: Phân quyền** | `BR04.1` | Chỉ `IT Support Owner` được gán (hoặc `System Admin` chốt Bước 5) mới thấy form nhập tài sản và nút Hoàn thành. |
| **Step 2: Duy nhất Asset Tag** | `BR04.2` | `AssetTag` phải duy nhất trong `EquipmentInventory`; nhập trùng báo lỗi và chặn lưu. |
| **Step 3: Ràng buộc trạng thái** | `BR04.3` | Gán mã (`F7`) tại `ST_PENDING_HANDOVER`; Chốt hoàn thành (`F8`) tại `ST_HANDOVER_IN_PROGRESS`. |
| **Step 4: Validation định danh & file** | `BR04.4` | Bắt buộc nhập cả `AssetTag` (`AST-TECHX-YYYY-xxxx`, 8–50 ký tự) và `SerialNumber` (`SN-XXXX-YYYY-ZZ`). Đính kèm ảnh + biên bản (PNG/JPG/PDF/DOCX, $\le 5\text{MB}$). |
| **Step 5: Cập nhật kho & Khóa phiếu** | `BR04.5` | Chuyển `ST_COMPLETED`, `ReservedStock -1`, `AllocatedStock +1`, `Inventory.Status = Allocated`, khóa Read-only vĩnh viễn, ghi Audit Log. |
| **Step 6: Thông báo** | `BR04.6` | Gửi Email & In-App Notification hoàn tất 5 bước cho Requester, LM và IT Manager. |

---

## ⚙️ UC05: Setup Approval Delegation Profile (`F9`)

### 1. Thông tin tổng quan
| Hạng mục | Nội dung chi tiết |
| :--- | :--- |
| **Use Case ID & Name** | `UC05 — Setup Approval Delegation Profile` |
| **Actor(s)** | `Line Manager` (TH1 Chủ động), `System Admin` (TH2 Khẩn cấp) |
| **Trigger / Screen** | Chọn **"Thiết lập ủy quyền"** trên menu hoặc từ màn hình chi tiết phiếu ([step2_03](../prototype/wireframes/step2_03_lm_delegate_config.html)) |
| **Pre-condition** | Tài khoản `Active` có vai trò `Line Manager` (hoặc `System Admin` xử lý TH2). |
| **Post-condition** | Lưu `Delegation_Profile` trạng thái `Active` (nếu `FromDate == Today`) hoặc `Scheduled` (nếu `FromDate > Today`); gửi thông báo cho Delegatee & Delegator. |

### 2. Luồng xử lý (Flows)
- **TH1 — Ủy quyền chủ động (Line Manager):**
  1. LM chọn khoảng thời gian `FromDate` – `ToDate`.
  2. Chọn `DelegateID` từ danh sách gợi ý hợp lệ (`Phó phòng`, `LM đồng cấp`, `Director` đang `Active` cùng khối/phòng ban).
  3. Chọn lý do ủy quyền (`Đi công tác`, `Nghỉ phép`, `Khác`); nếu `Khác` bắt buộc nhập giải trình ($10\text{–}500$ ký tự).
  4. Bấm **"Xác nhận ủy quyền"** ➔ Hệ thống kiểm tra `FromDate >= Today`, `ToDate >= FromDate`, **không tự ủy quyền chính mình**, và **Anti-Loop** (`DelegationLevel <= 3`, không tạo vòng lặp $A \rightarrow B \rightarrow C \rightarrow A$).
  5. Lưu `Delegation_Profile` (`Active`/`Scheduled`), ghi log và gửi thông báo cho Delegatee & Delegator.
- **TH2 — Ủy quyền khẩn cấp (`Emergency Reassign`):** Khi LM vắng mặt đột xuất mà chưa cấu hình TH1, System Admin chọn phiếu đang kẹt ở `1. Chờ duyệt Cấp 1` và gán Delegate hợp lệ theo Org Chart để đảm bảo SLA.

### 3. Business Rules (`BR05.1 – BR05.6`)
| Step | BR Code | Mô tả chi tiết |
| :--- | :---: | :--- |
| **Step 1: Phân quyền & Gợi ý** | `BR05.1` | Chỉ LM / Admin được cấu hình; danh sách Delegate chỉ lọc nhân sự `Active` thuộc nhóm Phó phòng, Peer LM, hoặc Director. |
| **Step 2: Thời hạn, Anti-Self & Anti-Loop** | `BR05.2` | `FromDate >= Today`, `ToDate >= FromDate`. Cấm tự ủy quyền; kiểm tra chuỗi ủy quyền tối đa **3 cấp** (`DelegationLevel <= 3`), chặn vòng lặp $A \rightarrow B \rightarrow C \rightarrow A$. |
| **Step 3: Lý do ủy quyền** | `BR05.3` | Chọn 1 trong 3: *Đi công tác / Nghỉ phép / Khác*. Nếu *Khác* ➔ bắt buộc nhập giải trình ($10\text{–}500$ ký tự). |
| **Step 4: Validation Form** | `BR05.4` | Thiếu trường bắt buộc hoặc vi phạm điều kiện ➔ viền đỏ ô lỗi, khóa nút xác nhận. |
| **Step 5: Lưu Profile & Tự động hết hạn** | `BR05.5` | Lưu `Active` hoặc `Scheduled`; Job hệ thống tự động chuyển `Expired` khi qua `ToDate`. |
| **Step 6: Thông báo** | `BR05.6` | Gửi Email & In-App Notification cho Delegatee và Delegator LM. |
