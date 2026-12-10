# 🗄️ MÔ HÌNH DỮ LIỆU & VÒNG ĐỜI TRẠNG THÁI (DATA MODEL & STATE LIFECYCLE)
## DỰ ÁN: TECHX EQUIPMENT FULFILLMENT SYSTEM (`v2.0`)

| Tài liệu Excel liên quan | Đường dẫn |
| :--- | :--- |
| **Excel Data Object Detail** | [TechX_Data_Object_Detail.xlsx](excel/TechX_Data_Object_Detail.xlsx) |
| **Excel BA Specification (7 Sheets)** | [TechX_BA_Specification_v2.xlsx](excel/TechX_BA_Specification_v2.xlsx) |
| **Master Data: Catalog & OrgChart** | [TechX_Equipment_Catalog.xlsx](excel/TechX_Equipment_Catalog.xlsx) · [TechX_OrgChart_and_Delegation.xlsx](excel/TechX_OrgChart_and_Delegation.xlsx) |

---

## 1. Sơ Đồ Quan Hệ Thực Thể (Entity Relationship Diagram - ERD)

Hệ thống bao gồm **7 Data Objects cốt lõi** liên kết chặt chẽ từ khâu khởi tạo phiếu (`CreatorInfo`), đối soát kho (`EquipmentCatalog` & `EquipmentInventory`), ủy quyền (`ApprovalDelegationConfig` & `OrgChart`) đến lưu vết (`ApprovalLog`):

```mermaid
erDiagram
    EmployeeProfile ||--o{ OrgChart : "has manager"
    EmployeeProfile ||--o{ EquipmentRequest : "submits (RequesterID)"
    EmployeeProfile ||--o{ ApprovalDelegationConfig : "delegates / receives"
    EquipmentCatalog ||--o{ EquipmentRequest : "selected model"
    EquipmentCatalog ||--o{ EquipmentInventory : "tracks physical units"
    EquipmentRequest ||--o{ ApprovalLog : "audits actions"
    EquipmentRequest ||--o| EquipmentInventory : "binds AssetTag & Serial"

    EmployeeProfile {
        string EmployeeID PK
        string FullName
        string CompanyEmail
        string Department
        string JobTitle
        string Role
        string AccountStatus
    }

    OrgChart {
        string MappingID PK
        string EmployeeID FK
        string LineManagerID FK
        string DeputyID
        string SuperiorManagerID
        date EffectiveDate
    }

    EquipmentCatalog {
        string CatalogID PK
        string EquipmentName
        string Category
        string StandardSLA
        int TotalStock
        int ReservedStock
        int AllocatedStock
        int AvailableStock
        string Status
    }

    EquipmentRequest {
        string RequestID PK
        string RequesterID FK
        string LineManagerID FK
        string CatalogID FK
        string CustomConfig
        date ExpectedDate
        string Reason
        string OverallStatus
        boolean IsDelegated
        string ActualApproverID
        string IT_SupportOwnerID
        string AssetTag
        string SerialNumber
        datetime HandoverDate
    }

    EquipmentInventory {
        string AssetTag PK
        string SerialNumber UK
        string CatalogID FK
        string WarehouseLocation
        string InventoryStatus
        string CurrentAssignedEmployee FK
        date ImportDate
    }

    ApprovalDelegationConfig {
        string DelegationID PK
        string DelegatorID FK
        string DelegateID FK
        int DelegationLevel
        string SuperiorManagerID
        date FromDate
        date ToDate
        string DelegationReason
        string ReasonDetail
        string Status
    }

    ApprovalLog {
        string LogID PK
        string RequestID FK
        string StepNumber
        string ActorID FK
        string ApproverRoleType
        string Action
        string Comment
        datetime Timestamp
    }
```

---

## 2. Từ Điển Dữ Liệu Chi Tiết (Data Object Details)

### 2.1 `001 Equipment Request` (Phiếu Yêu cầu Cấp phát Thiết bị)
| Field Name | Component Type | Format / Values | Example | Business Rule / Note |
| :--- | :--- | :--- | :--- | :--- |
| `RequestID` | Label (PK) | `REQYYYYMMDDxxxx` | `REQ202609140001` | Hệ thống tự động sinh, tăng dần theo ngày |
| `RequesterID` | Label (Read-only) | `EMPxxxx` | `EMP1024` | Tự động nạp từ `CreatorInfo` |
| `RequesterName` | Label (Read-only) | String UTF-8 | `Nguyễn Văn A` | Tự động nạp từ `CreatorInfo` |
| `Department` | Label (Read-only) | String | `Software Engineering` | Tự động nạp từ `CreatorInfo` |
| `LineManagerID` | Label (Read-only) | `LMxxx` | `LM005` | Tự động tra cứu từ `OrgChart` |
| `EquipmentType` | Dropdownlist | `Laptop`, `Màn hình rời`, `Chuột & Bàn phím`, `Tai nghe & Audio`, `Docking & Phụ kiện` | `Laptop` | Bắt buộc chọn |
| `EquipmentModel` | Dropdownlist | Dynamic từ `EquipmentCatalog` + `'Khác'` | `Dell Latitude 5440 i7 16GB` | Hiển thị `AvailableStock` chữ đỏ nghiêng |
| `CustomConfig` | Textarea | String ($10\text{–}500$ chars) | `RAM 32GB, Core i9, SSD 1TB` | Bắt buộc nếu chọn `'Khác'` |
| `ExpectedDate` | Date picker | `DD/MM/YYYY` | `16/09/2026` | Ràng buộc $\ge \text{Today} + 2\text{ days}$ |
| `Reason` | Textarea | String ($10\text{–}500$ chars) | `Cấp mới cho nhân viên dự án TechX` | Bắt buộc nhập |
| `OverallStatus` | Label | 8 trạng thái chuẩn (xem Mục 3) | `1. Chờ duyệt Cấp 1` | Kiểm soát chuyển đổi theo State Machine |

### 2.2 `002 Approval & Handover` (Tiến trình Duyệt & Bàn giao trên Phiếu)
| Field Name | Component Type | Format / Values | Example | Business Rule / Note |
| :--- | :--- | :--- | :--- | :--- |
| `LM_ApprovalStatus` | Label | `Pending`, `Approved`, `Rejected` | `Approved` | Kết quả duyệt Cấp 1 |
| `LM_RejectReason` | Textarea | $10\text{–}500$ chars | `Vượt ngân sách phòng ban Q3` | Bắt buộc khi Reject C1 |
| `IsDelegated` | Label (Boolean) | `True` / `False` | `True` | Đánh dấu phiếu được duyệt qua ủy quyền |
| `ActualApproverID` | Label | `EmployeeID` | `DEP001` | Mã người bấm nút duyệt C1 thực tế |
| `IT_ApprovalStatus` | Label | `Pending`, `Approved`, `Rejected` | `Approved` | Kết quả duyệt Cấp 2 IT |
| `IT_RejectReason` | Textarea | $10\text{–}500$ chars | `Kho hết hàng loại thiết bị này` | Bắt buộc khi Reject C2 (không có option Mua mới) |
| `IT_SupportOwnerID` | Dropdownlist | Active IT Support Staff | `ITS002 - Lê Văn C` | Bắt buộc chọn khi Duyệt C2 |
| `AssetTag` | Text (Required Step 4) | `AST-TECHX-YYYY-xxxx` | `AST-TECHX-2026-088` | **Tách biệt trường 1:** Mã tem tài sản duy nhất |
| `SerialNumber` | Text (Required Step 4) | `SN-XXXX-YYYY-ZZ` | `SN-DL5440-2026-99` | **Tách biệt trường 2:** Serial phần cứng NSX |
| `HandoverProofImage` | File Upload | `.jpg`, `.png`, `.webp` ($\le 5\text{MB}$) | `img_handover_088.jpg` | Ảnh chụp bàn giao thực tế |
| `HandoverMinutes` | File Upload | `.pdf`, `.docx`, image ($\le 5\text{MB}$) | `doc_handover_088.pdf` | Biên bản bàn giao có chữ ký |

### 2.3 `003 Delegation Profile` (`ApprovalDelegationConfig`)
| Field Name | Component Type | Format / Values | Example | Business Rule / Note |
| :--- | :--- | :--- | :--- | :--- |
| `DelegationID` | Label (PK) | `DELYYYYMMxxx` | `DEL202609001` | Mã hồ sơ tự động sinh |
| `DelegatorID` | Label (FK) | `LMxxx` | `LM005` | Line Manager gốc |
| `DelegateID` | Dropdownlist | Phó phòng / Peer LM / Director Active | `DEP001 - Lê Văn Hùng` | Kiểm tra **Anti-Self Approval** & **Anti-Loop** |
| `DelegationLevel` | Number | `1..3` | `1` | Giới hạn tối đa **3 cấp** (`Level <= 3`) |
| `SuperiorManagerID` | Label | `EmployeeID` | `EMP1003` | Cấp trên dùng để escalate khi Anti-Self Approval |
| `FromDate` / `ToDate` | Date picker | `DD/MM/YYYY` | `15/09/2026` – `20/09/2026` | `FromDate >= Today`, `ToDate >= FromDate` |
| `DelegationReason` | Radio / Dropdown | `Đi công tác`, `Nghỉ phép`, `Khác` | `Đi công tác` | Nếu `Khác` ➔ bắt buộc nhập giải trình ($10\text{–}500$ chars) |
| `Status` | Label | `Scheduled`, `Active`, `Expired`, `Cancelled` | `Active` | System tự chuyển `Active` / `Expired` theo ngày |

### 2.4 `004 Equipment Catalog & Inventory` (Danh mục & Tồn kho Thiết bị)
| Field Name | Component Type | Format / Values | Example | Business Rule / Note |
| :--- | :--- | :--- | :--- | :--- |
| `CatalogID` | Label (PK) | `LAP-*`, `MON-*`, `ACC-*`, `AUD-*`, `DOC-*` | `LAP-MBP14-M3P` | Mã mẫu thiết bị chuẩn |
| `EquipmentName` | Label | String | `MacBook Pro 14" M3 Pro` | Hiển thị trên Dropdownlist Step 1 |
| `TotalStock` | Number | Integer $\ge 0$ | `50` | Tổng số lượng thiết bị sở hữu |
| `ReservedStock` | Number | Integer $\ge 0$ | `5` | Tăng `+1` khi duyệt C2; giảm `-1` khi hoàn tất Step 5 |
| `AllocatedStock` | Number | Integer $\ge 0$ | `35` | Tăng `+1` khi hoàn tất Step 5 |
| `AvailableStock` | Computed Number | `Total - Allocated - Reserved` | `10` | Hiển thị trên Step 1 & đối soát tại Step 3 |

---

## 3. Vòng Đời Trạng Thái Ticket (Ticket State Lifecycle v2.0)

### 3.1 Định nghĩa 8 Trạng thái Chuẩn
| STT | Mã State | Nhãn hiển thị UI | Ý nghĩa & Quyền thao tác |
| :---: | :--- | :--- | :--- |
| **1** | `ST_PENDING_LM` | **1. Chờ duyệt Cấp 1** | Phiếu mới gửi; chờ Line Manager hoặc Active Delegate duyệt (Member có thể Hủy). |
| **2** | `ST_PENDING_IT` | **2. Chờ duyệt Cấp 2** | Đã qua C1; chờ IT Manager đối soát `AvailableStock` và quyết định C2. |
| **3** | `ST_PENDING_HANDOVER` | **3. Đã duyệt - Chờ bàn giao** | IT Manager đã duyệt C2, đã giữ chỗ kho (`ReservedStock +1`) và gán IT Support Owner. |
| **4** | `ST_HANDOVER_IN_PROGRESS` | **4. Đang bàn giao** | IT Support đã nhập `AssetTag` + `SerialNumber` và đang giao máy thực tế. |
| **5** | `ST_COMPLETED` | **5. Đã bàn giao (Hoàn thành)** | Đã upload ảnh & biên bản ký nhận, `Reserved -1`, `Allocated +1`. **Khóa Read-only vĩnh viễn.** |
| **6** | `ST_REJECTED_LM` | **6. Đã từ chối Cấp 1** | Line Manager / Delegate từ chối kèm lý do. **Kết thúc luồng.** |
| **7** | `ST_REJECTED_IT` | **7. Đã từ chối Cấp 2** | IT Manager từ chối (do hết kho `AvailableStock = 0` hoặc lỗi kỹ thuật). **Kết thúc luồng.** |
| **8** | `ST_CANCELLED` | **8. Đã hủy** | Nhân viên chủ động hủy phiếu khi đang ở Bước 1 (`ST_PENDING_LM`). **Kết thúc luồng.** |

### 3.2 Sơ đồ Chuyển Trạng Thái (State Machine Diagram)

```mermaid
stateDiagram-v2
    [*] --> ST_PENDING_LM : F1. Member gửi yêu cầu (REQYYYYMMDDxxxx)

    ST_PENDING_LM --> ST_CANCELLED : Member hủy yêu cầu
    ST_PENDING_LM --> ST_REJECTED_LM : F4. LM/Delegate từ chối C1
    ST_PENDING_LM --> ST_PENDING_IT : F3. LM/Delegate duyệt C1 (hoặc Superior khi Anti-Self)

    ST_PENDING_IT --> ST_REJECTED_IT : F6. IT Manager từ chối C2 (AvailableStock = 0 hoặc Kỹ thuật)
    ST_PENDING_IT --> ST_PENDING_HANDOVER : F5. IT Manager duyệt C2 (ReservedStock +1, gán IT Owner)

    ST_PENDING_HANDOVER --> ST_HANDOVER_IN_PROGRESS : F7. IT Support nhập AssetTag & SerialNumber
    ST_HANDOVER_IN_PROGRESS --> ST_COMPLETED : F8. Upload minh chứng & Hoàn thành (Reserved -1, Allocated +1)

    ST_CANCELLED --> [*]
    ST_REJECTED_LM --> [*]
    ST_REJECTED_IT --> [*]
    ST_COMPLETED --> [*]
```
