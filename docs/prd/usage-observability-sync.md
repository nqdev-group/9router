# PRD — usage-observability-sync: Usage, Observability & Cloud Sync

> **Cập nhật:** 2026-12-14 · **Trạng thái:** Nháp
> **BRD liên kết:** [docs/brd/usage-observability-sync.md](../brd/usage-observability-sync.md)

## 1. Tổng quan sản phẩm
Module cung cấp khả năng quan sát vận hành cho 9Router: ghi usage/cost, xem dashboard, log chi tiết khi cần debug, cảnh báo provider down/recovery, và đồng bộ cấu hình qua cloud.

## 2. Persona & vai trò người dùng
| Persona | Mục tiêu | Ngữ cảnh |
|---|---|---|
| Operator | Theo dõi cost/lỗi/sức khỏe provider | Dashboard usage |
| Admin | Bật sync/alert/observability có kiểm soát | Settings |

## 3. Phạm vi sản phẩm (khớp BRD mục 1)
- Trong phạm vi: usage history/daily, observability logging, Discord alert, cloud sync.
- Ngoài phạm vi: routing logic.

## 4. Luồng chính
(Trỏ tới UC-UOBS-01, UC-UOBS-02 của BRD)

[CHÈN SƠ ĐỒ: usage logging + cloud sync — loại: flowchart]

## 5. User story & yêu cầu chức năng

### 5.1 Usage & cost
| Mã | User story (Là <vai trò>, tôi muốn <việc>, để <giá trị>) | Thoả BR | Tiêu chí nghiệm thu (mã AC của BRD) |
|---|---|---|---|
| FR-UOBS-001 | Là operator, tôi muốn hệ thống ghi usage theo request, để biết ai/provider/model tiêu tốn token. | BR-UOBS-001 | AC-UOBS-001 |
| FR-UOBS-002 | Là operator, tôi muốn xem usage/cost tổng hợp theo ngày, để theo dõi xu hướng. | BR-UOBS-002, BR-UOBS-003 | AC-UOBS-002 |

### 5.2 Observability & alert
| Mã | User story (Là <vai trò>, tôi muốn <việc>, để <giá trị>) | Thoả BR | Tiêu chí nghiệm thu (mã AC của BRD) |
|---|---|---|---|
| FR-UOBS-003 | Là operator, tôi muốn bật log chi tiết request/response khi debug, để điều tra lỗi. | BR-UOBS-004 | AC-UOBS-003 |
| FR-UOBS-004 | Là operator, tôi muốn nhận cảnh báo khi provider down/recovery, để xử lý kịp thời. | BR-UOBS-005, BR-UOBS-006 | AC-UOBS-004 |

### 5.3 Cloud sync
| Mã | User story (Là <vai trò>, tôi muốn <việc>, để <giá trị>) | Thoả BR | Tiêu chí nghiệm thu (mã AC của BRD) |
|---|---|---|---|
| FR-UOBS-005 | Là operator, tôi muốn bật cloud sync để đồng bộ cấu hình giữa các máy. | BR-UOBS-007, BR-UOBS-008, BR-UOBS-010 | AC-UOBS-005 |
| FR-UOBS-006 | Là operator, tôi muốn sync lỗi không làm hỏng local runtime. | BR-UOBS-009 | AC-UOBS-006 |

**Màn hình/biểu mẫu:** [CHÈN ẢNH: dashboard usage / settings sync]
**Trường dữ liệu & quy tắc kiểm tra:** machineId, cloud URL, webhook URL, observability toggle.
**Ngoại lệ & thông báo lỗi:** Cloud unreachable; webhook fail.

## 6. Yêu cầu phi chức năng
(Trỏ tới BRD mục 11) — fail-safe sync, kiểm soát PII trong logs/sync.

## 7. Phân quyền
| Vai trò | Quyền |
|---|---|
| Operator | Xem usage, bật/tắt sync/alert/observability |

## 8. Tích hợp & phụ thuộc (khớp BRD mục 9)
- Phụ thuộc pipeline ghi usage, cloud endpoint, Discord webhook.

## 9. Báo cáo / dữ liệu cần theo dõi
- Usage theo provider/model/ngày; request errors; sync status.

## 10. Ngoài phạm vi & hạn chế đã biết
- Không có SLO/alerting nâng cao ngoài Discord provider down.

## 11. Ma trận truy vết
| BR | FR | AC | UC |
|---|---|---|---|
| BR-UOBS-001 | FR-UOBS-001 | AC-UOBS-001 | UC-UOBS-01 |
| BR-UOBS-002 | FR-UOBS-002 | AC-UOBS-002 | UC-UOBS-01 |
| BR-UOBS-003 | FR-UOBS-002 | AC-UOBS-002 | UC-UOBS-01 |
| BR-UOBS-004 | FR-UOBS-003 | AC-UOBS-003 | UC-UOBS-01 |
| BR-UOBS-005 | FR-UOBS-004 | AC-UOBS-004 | UC-UOBS-01 |
| BR-UOBS-006 | FR-UOBS-004 | `[cần xác nhận]` | UC-UOBS-01 |
| BR-UOBS-007 | FR-UOBS-005 | AC-UOBS-005 | UC-UOBS-02 |
| BR-UOBS-008 | FR-UOBS-005 | AC-UOBS-005 | UC-UOBS-02 |
| BR-UOBS-009 | FR-UOBS-006 | AC-UOBS-006 | UC-UOBS-02 |
| BR-UOBS-010 | FR-UOBS-005 | `[cần xác nhận]` | UC-UOBS-02 |

## 12. Câu hỏi mở
| # | Câu hỏi | Hỏi ai | Chặn FR nào |
|---|---|---|---|
| 1 | Chính sách retention logs/usage? | Security/Ops | FR-UOBS-001, FR-UOBS-003 |

## 13. Lịch sử thay đổi
- 2026-12-14 — Bản đầu, bám BRD `docs/brd/usage-observability-sync.md`.
