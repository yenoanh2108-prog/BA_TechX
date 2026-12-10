# 💻 TechX Equipment Fulfillment System — Business Analysis Portfolio

> **Hệ thống Quản lý & Cấp phát Thiết bị Làm việc Nội bộ (5-Step End-to-End Workflow)**  
> **Vai trò:** Business Analyst Intern (`OanhBA`)  
> **Phiên bản chuẩn hóa:** `v2.0` (Finalized September 2026)  
> **Deliverables:** BRD · SRS · Use Case Specifications · Permission Matrix · Data Model · UML / Swimlane / State Diagrams (Draw.io, PlantUML, Mermaid) · Interactive HTML Prototype & 16 UI Wireframes

---

## 📌 1. Tổng Quan Dự Án (Project Overview)

### Bài toán nghiệp vụ (Problem Statement)
Khi quy mô nhân sự tại **TechX** mở rộng, quy trình xin cấp thiết bị làm việc (Laptop, màn hình rời, chuột & bàn phím, tai nghe, docking...) trước đây được thực hiện thủ công qua Email/Chat, dẫn đến:
- Dễ trôi thông tin, thiếu minh bạch tiến độ phê duyệt.
- Không kiểm soát được tồn kho khả dụng theo thời gian thực (dẫn đến overbooking / cấp trùng).
- Chưa có cơ chế ủy quyền phê duyệt khi Quản lý trực tiếp (Line Manager) vắng mặt.
- Thiếu lưu vết Audit Trail và định danh tài sản (Asset Tag & Serial Number) sau bàn giao.

### Giải pháp đề xuất (Proposed Solution)
Xây dựng **Module Cấp phát Thiết bị TechX** với **quy trình 5 bước End-to-End** trên cổng nội bộ, kết hợp:
1. **Tự động hóa thông tin người tạo (`CreatorInfo`)** từ User Session & Org Chart.
2. **Phê duyệt 2 cấp + Ủy quyền linh hoạt** (Line Manager / Active Delegate ➔ IT Manager).
3. **Quản lý kho giữ chỗ tự động (`ReservedStock`)** và **Policy Hết kho 100% (Reject C2, loại bỏ Buy-New)**.
4. **Định danh tài sản tách biệt** (`Asset Tag` & `Serial Number`) cùng minh chứng bàn giao thực tế.
5. **Audit Log & Thông báo tự động** (Email / In-App Notification) xuyên suốt vòng đời ticket.

---

## 🔄 2. Luồng Nghiệp Vụ 5 Bước End-to-End (High-Level Workflow)

```mermaid
flowchart LR
    S1["🟢 Bước 1: Khởi tạo Yêu cầu<br/>(Member - F1)"] --> S2["🟧 Bước 2: Phê duyệt Cấp 1<br/>(LM / Delegate - F3, F4, F9)"]
    S2 -- "Duyệt C1" --> S3["🟪 Bước 3: Phê duyệt Cấp 2 & Giữ kho<br/>(IT Manager - F5, F6)"]
    S2 -- "Từ chối C1" --> R1(["🔴 Đã từ chối Cấp 1"])
    S3 -- "Còn kho: Duyệt C2 + ReservedStock +1" --> S4["🟦 Bước 4: Bàn giao & Gán Mã<br/>(IT Support - F7)"]
    S3 -- "Hết kho (Available = 0): Bắt buộc Từ chối C2" --> R2(["🔴 Đã từ chối Cấp 2"])
    S4 --> S5["🟩 Bước 5: Hoàn thành & Trừ kho<br/>(IT Support / System - F8)"]
    S5 --> Done(["✅ Đã bàn giao - AllocatedStock +1"])
```

---

## ⭐ 3. 4 Nguyên Tắc Chuẩn Hóa Cốt Lõi (v2.0 Standards)

| # | Nguyên tắc | Mô tả nghiệp vụ chuẩn |
| :---: | :--- | :--- |
| **1** | **Policy Hết Kho 100%** | Loại bỏ hoàn toàn tùy chọn *Mua mới* trên ticket cấp phát. Nếu `AvailableStock = 0` tại Bước 3, IT Manager **bắt buộc Từ chối C2 (`ST_REJECTED_IT`)** kèm lý do hết kho. |
| **2** | **Logic Kho Giữ Chỗ (`ReservedStock`)** | $\text{AvailableStock} = \text{TotalStock} - \text{AllocatedStock} - \text{ReservedStock}$. Duyệt C2 tăng `ReservedStock +1`; Hoàn thành Bước 5 giảm `ReservedStock -1` và tăng `AllocatedStock +1`. |
| **3** | **Tách Biệt 2 Mã Định Danh Tài Sản** | Tại Bước 4, IT Support bắt buộc nhập tách biệt **Asset Tag** (`AST-TECHX-YYYY-xxxx`) và **Serial Number** (`SN-XXXX-YYYY-ZZ`), kèm ảnh & biên bản bàn giao có chữ ký. |
| **4** | **Ủy Quyền Nâng Cao (`F9`)** | Hỗ trợ ủy quyền chủ động (TH1) & khẩn cấp (TH2), áp dụng **Anti-Self Approval** (tự động đẩy lên `SuperiorManagerID` nếu Delegate là người tạo ticket) và **Anti-Loop** (tối đa 3 cấp, chặn vòng lặp $A \rightarrow B \rightarrow C \rightarrow A$). |

---

## 🧩 4. Cấu Trúc Chức Năng & Use Cases (9 Functions ➔ 5 Use Cases)

| Mã UC | Tên Use Case | Actor chính | Functions ánh xạ |
| :--- | :--- | :--- | :--- |
| **UC01** | Submit & View Equipment Request | Nhân viên (`Member`) | `F1`, `F2` (Member Scope) |
| **UC02** | Level 1 Request Approval | Quản lý trực tiếp (`LM`), `Delegate` | `F3`, `F4`, `F2` (LM Scope) |
| **UC03** | Level 2 IT Approval & Allocation | Quản lý IT (`IT Manager`) | `F5`, `F6`, `F2` (IT Scope) |
| **UC04** | Equipment Handover & Completion | `IT Support Owner`, `System` | `F7`, `F8`, `F2` (Support Scope) |
| **UC05** | Setup Approval Delegation Profile | Quản lý trực tiếp (`LM`), `Admin` | `F9` |

---

## 📂 5. Cấu Trúc Thư Mục Repository (Repository Structure)

```text
BA_TechX/
├── README.md                                  # Tổng quan dự án & hướng dẫn đọc tài liệu
├── docs/
│   ├── 01_BRD_Business_Requirements.md        # Tài liệu Yêu cầu Nghiệp vụ (BRD)
│   ├── 02_SRS_System_Requirements_Spec.md     # Tài liệu Đặc tả Yêu cầu Hệ thống (SRS - F1..F9, US & AC, NFR)
│   ├── 03_Use_Case_Specifications.md          # Đặc tả chi tiết 5 Use Cases (Main/Alt/Exception Flows & BRs)
│   ├── 04_Data_Model_and_State_Lifecycle.md   # Data Object Detail, ERD & Ma trận vòng đời trạng thái Ticket
│   ├── 05_Wireframes_and_Screen_Flow.md       # Luồng chuyển màn hình & ánh xạ 16 Wireframes UI
│   └── excel/                                 # Bộ tài liệu đặc tả Excel chuẩn BA (7 sheets) & Master Data
│       ├── TechX_BA_Specification_v2.xlsx
│       ├── TechX_Data_Object_Detail.xlsx
│       ├── TechX_Equipment_Catalog.xlsx
│       ├── TechX_OrgChart_and_Delegation.xlsx
│       └── TechX_Creator_Info.xlsx
├── diagrams/
│   ├── drawio/                                # Sơ đồ Draw.io (.drawio) - Use Case, Swimlane, State, UC01-UC05
│   │   ├── TechX_Master_Specification_Diagrams.drawio
│   │   ├── 01_UseCase_Diagram_TechX.drawio
│   │   ├── 02_Swimlane_QuyTrinh_Core_5Buoc_TechX.drawio
│   │   ├── 03_Swimlane_UyQuyen_PheDuyet_LM_TechX.drawio
│   │   ├── 05_Swimlane_BanGiao_AssetTag_Serial_TechX.drawio
│   │   ├── 06_State_Transition_Diagram_TechX.drawio
│   │   ├── 07_QuyTrinh_UyQuyen_PheDuyet_TechX.drawio
│   │   └── uc-flows/                          # Sơ đồ Activity / Flow chi tiết cho UC01-UC05 & F1-F9
│   └── plantuml/                              # Mã nguồn PlantUML (.puml) cho Activity & Sequence Diagrams
└── prototype/
    ├── index.html                             # Interactive Demo 5 bước End-to-End (đầy đủ logic giữ kho & phân quyền)
    └── wireframes/                            # Cổng 16 màn hình HTML Wireframes (index.html + step1..step5)
```

---

## 🖥️ 6. Hướng Dẫn Xem Nhanh (Quick Start)

1. **Đọc tài liệu phân tích nghiệp vụ (Markdown):** Bắt đầu từ [01_BRD_Business_Requirements.md](docs/01_BRD_Business_Requirements.md) ➔ [02_SRS_System_Requirements_Spec.md](docs/02_SRS_System_Requirements_Spec.md) ➔ [03_Use_Case_Specifications.md](docs/03_Use_Case_Specifications.md).
2. **Xem Demo tương tác trực tiếp (Interactive Prototype):** Mở file [prototype/index.html](prototype/index.html) bằng trình duyệt web để trải nghiệm giả lập chuyển đổi giữa 4 vai trò (*Member ➔ Line Manager ➔ IT Manager ➔ IT Support*), kiểm tra trừ tồn kho giữ chỗ (`ReservedStock`), ủy quyền (`F9`), và upload minh chứng bàn giao.
3. **Xem 16 màn hình Wireframes tĩnh:** Mở [prototype/wireframes/index.html](prototype/wireframes/index.html).
4. **Mở sơ đồ Draw.io:** Dùng [app.diagrams.net](https://app.diagrams.net/) hoặc Draw.io Desktop mở các file trong [diagrams/drawio/](diagrams/drawio/).
5. **Xem bộ Excel Spec:** Mở [TechX_BA_Specification_v2.xlsx](docs/excel/TechX_BA_Specification_v2.xlsx) (7 sheets theo chuẩn FPT/Senior BA).

---

## 🕒 7. Lịch Sử Phát Triển Dự Án (Project History & Changelog)

| Giai đoạn | Mốc thời gian | Nội dung chính đã thực hiện |
| :--- | :--- | :--- |
| **Phase 1: Khởi tạo & Khảo sát** | `20/08 – 27/08/2026` | Xây dựng bản đặc tả v1 (`techX_Oanh_200826`), định nghĩa quy trình 5 bước ban đầu, phác thảo Swimlane, State Lifecycle, Use Case Diagrams và chuẩn hóa cấu trúc SRS theo template chuẩn. |
| **Phase 2: Master Data & Wireframes** | `07/09 – 08/09/2026` | Thiết kế bộ dữ liệu mẫu `CreatorInfo`, `EquipmentCatalog` (25 mẫu thiết bị), `OrgChart & Delegation`; xây dựng 16 màn hình HTML Wireframes (`step1`–`step5`), 7 Data Objects và bộ sơ đồ Draw.io Master. |
| **Phase 3: Gom nhóm UC & UML chi tiết** | `09/09 – 11/09/2026` | Quy hoạch 9 Master Functions (`F1–F9`) thành 5 Use Cases chuẩn (`UC01–UC05`), viết Activity & Sequence Diagrams bằng PlantUML và Draw.io cho từng UC/Function. |
| **Phase 4: Chuẩn hóa Senior BA (v2.0)** | `14/09 – 22/09/2026` | Chốt 4 nguyên tắc nghiệp vụ (Reject C2 khi hết kho - bỏ Mua mới, `ReservedStock` formula, tách `AssetTag` & `SerialNumber`, `Anti-Self Approval` & `Anti-Loop <= 3`), hoàn thiện Interactive Prototype và rà soát sơ đồ `UC01.2`. |
