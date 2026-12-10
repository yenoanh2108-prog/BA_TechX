# 🖥️ LUỒNG MÀN HÌNH & WIREFRAMES UI/UX (SCREEN NAVIGATION & WIREFRAMES)
## DỰ ÁN: TECHX EQUIPMENT FULFILLMENT SYSTEM (`v2.0`)

| Tài nguyên UI/UX | Đường dẫn | Mô tả |
| :--- | :--- | :--- |
| **Interactive Prototype (All-in-One)** | [prototype/index.html](../prototype/index.html) | Demo tương tác End-to-End 5 bước (chuyển đổi 4 vai trò, kiểm tra tồn kho giữ chỗ `ReservedStock`, ủy quyền `F9`, upload minh chứng) |
| **Wireframe Portal (16 Screens)** | [prototype/wireframes/index.html](../prototype/wireframes/index.html) | Cổng điều hướng 16 màn hình HTML Wireframes tĩnh chia theo 5 bước & trạng thái từ chối |

---

## 1. Sơ Đồ Luồng Chuyển Màn Hình (Screen Navigation Flowchart)

```mermaid
flowchart TD
    subgraph S1 ["🟢 BƯỚC 1: MEMBER (UC01 — F1, F2)"]
        SCR01["step1_01_member_create_request.html<br/><i>Form Tạo mới Yêu cầu</i>"]
        SCR02["step1_02_member_submitted_success.html<br/><i>Xác nhận Gửi thành công</i>"]
        SCR03["step1_03_member_ticket_list.html<br/><i>Danh sách Phiếu cá nhân</i>"]
    end

    subgraph S2 ["🟧 BƯỚC 2: LINE MANAGER / DELEGATE (UC02, UC05 — F2, F3, F4, F9)"]
        SCR04["step2_01_lm_request_list.html<br/><i>Danh sách chờ duyệt LM</i>"]
        SCR05["step2_02_lm_approve_detail.html<br/><i>Chi tiết Phê duyệt Cấp 1</i>"]
        SCR06["step2_03_lm_delegate_config.html<br/><i>Cấu hình Hồ sơ Ủy quyền (F9)</i>"]
        SCR07["step2_04_lm_rejected_list.html<br/><i>Danh sách Từ chối C1</i>"]
        SCR08["step2_05_lm_rejected_detail.html<br/><i>Chi tiết Từ chối C1</i>"]
    end

    subgraph S3 ["🟪 BƯỚC 3: IT MANAGER (UC03 — F2, F5, F6)"]
        SCR09["step3_01_it_request_list.html<br/><i>Danh sách chờ duyệt IT</i>"]
        SCR10["step3_02_it_approve_detail.html<br/><i>Chi tiết Duyệt Cấp 2 & Giữ kho</i>"]
        SCR11["step3_03_it_rejected_list.html<br/><i>Danh sách Từ chối C2</i>"]
        SCR12["step3_04_it_rejected_detail.html<br/><i>Chi tiết Từ chối C2</i>"]
    end

    subgraph S4 ["🟦 BƯỚC 4: IT SUPPORT OWNER (UC04 — F2, F7)"]
        SCR13["step4_01_support_task_list.html<br/><i>Danh sách Case Bàn giao</i>"]
        SCR14["step4_02_support_handover_detail.html<br/><i>Bàn giao, AssetTag/Serial & Upload Proof</i>"]
    end

    subgraph S5 ["🟩 BƯỚC 5: COMPLETED ARCHIVE (UC04 — F2, F8)"]
        SCR15["step5_01_completed_list.html<br/><i>Danh sách Phiếu Hoàn thành</i>"]
        SCR16["step5_02_completed_detail.html<br/><i>Chi tiết Phiếu Đã bàn giao (Read-only)</i>"]
    end

    SCR01 -->|Bấm Gửi| SCR02
    SCR02 -->|Xem tiến trình| SCR03
    SCR03 -.->|Chờ duyệt C1| SCR04
    SCR04 -->|Chọn phiếu| SCR05
    SCR05 -->|Thiết lập ủy quyền| SCR06
    SCR05 -- "Duyệt C1" --> SCR09
    SCR05 -- "Từ chối C1" --> SCR08
    SCR08 --> SCR07

    SCR09 -->|Chọn phiếu| SCR10
    SCR10 -- "Còn kho & Duyệt C2" --> SCR13
    SCR10 -- "Hết kho / Từ chối C2" --> SCR12
    SCR12 --> SCR11

    SCR13 -->|Mở task| SCR14
    SCR14 -- "Xác nhận Hoàn thành Bước 5" --> SCR16
    SCR16 --> SCR15
```

---

## 2. Bảng Ánh Xạ Chi Tiết 16 Màn Hình UI

| # | Tên file HTML | Bước | Function / UC | Vai trò sử dụng |
| :---: | :--- | :---: | :---: | :--- |
| **1** | [step1_01_member_create_request.html](../prototype/wireframes/step1_01_member_create_request.html) | Bước 1 | `F1` / `UC01` | Employee (`Member`) |
| **2** | [step1_02_member_submitted_success.html](../prototype/wireframes/step1_02_member_submitted_success.html) | Bước 1 | `F1` / `UC01` | Employee (`Member`) |
| **3** | [step1_03_member_ticket_list.html](../prototype/wireframes/step1_03_member_ticket_list.html) | Bước 1 | `F2` / `UC01` | Employee (`Member`) |
| **4** | [step2_01_lm_request_list.html](../prototype/wireframes/step2_01_lm_request_list.html) | Bước 2 | `F2` / `UC02` | Line Manager / Delegate |
| **5** | [step2_02_lm_approve_detail.html](../prototype/wireframes/step2_02_lm_approve_detail.html) | Bước 2 | `F3`, `F4` / `UC02` | Line Manager / Delegate |
| **6** | [step2_03_lm_delegate_config.html](../prototype/wireframes/step2_03_lm_delegate_config.html) | Bước 2 | `F9` / `UC05` | Line Manager |
| **7** | [step2_04_lm_rejected_list.html](../prototype/wireframes/step2_04_lm_rejected_list.html) | Bước 2 | `F2` / `UC02` | Member / Line Manager |
| **8** | [step2_05_lm_rejected_detail.html](../prototype/wireframes/step2_05_lm_rejected_detail.html) | Bước 2 | `F4` / `UC02` | Member / Line Manager |
| **9** | [step3_01_it_request_list.html](../prototype/wireframes/step3_01_it_request_list.html) | Bước 3 | `F2` / `UC03` | IT Manager |
| **10** | [step3_02_it_approve_detail.html](../prototype/wireframes/step3_02_it_approve_detail.html) | Bước 3 | `F5`, `F6` / `UC03` | IT Manager |
| **11** | [step3_03_it_rejected_list.html](../prototype/wireframes/step3_03_it_rejected_list.html) | Bước 3 | `F2` / `UC03` | Member / LM / IT Manager |
| **12** | [step3_04_it_rejected_detail.html](../prototype/wireframes/step3_04_it_rejected_detail.html) | Bước 3 | `F6` / `UC03` | Member / LM / IT Manager |
| **13** | [step4_01_support_task_list.html](../prototype/wireframes/step4_01_support_task_list.html) | Bước 4 | `F2` / `UC04` | IT Support Owner |
| **14** | [step4_02_support_handover_detail.html](../prototype/wireframes/step4_02_support_handover_detail.html) | Bước 4 | `F7`, `F8` / `UC04` | IT Support Owner |
| **15** | [step5_01_completed_list.html](../prototype/wireframes/step5_01_completed_list.html) | Bước 5 | `F2` / `UC04` | All Roles (theo Data Scope) |
| **16** | [step5_02_completed_detail.html](../prototype/wireframes/step5_02_completed_detail.html) | Bước 5 | `F8` / `UC04` | All Roles (Read-only Archive) |
