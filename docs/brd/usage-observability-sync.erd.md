# ERD — usage-observability-sync: Kiến trúc dữ liệu

> **Cập nhật:** 2026-12-14 · **Trạng thái:** Nháp
> **BRD liên kết:** [docs/brd/usage-observability-sync.md](../brd/usage-observability-sync.md) · **DBMS:** `[cần xác nhận]` (mặc định trung lập)

## 1. Phạm vi & nguồn
Module sở hữu usage history/daily, request details (observability), alert state, và cloud sync state ở mức nghiệp vụ.
Nguồn: `docs/brd/usage-observability-sync.md` mục 4, 6, 7, 8.

## 2. Sơ đồ ERD
```mermaid
erDiagram
    USAGE_HISTORY }o--|| USAGE_DAILY : "được tổng hợp vào"
    SYNC_STATE ||--o{ SYNC_PAYLOAD_SNAPSHOT : "tạo"
    ALERT_STATE ||--o{ ALERT_EVENT : "ghi nhận"
```

## 3. Thực thể
| Thực thể | Mô tả nghiệp vụ | Thoả BR | Ghi chú |
|---|---|---|---|
| USAGE_HISTORY | Bản ghi usage theo request. | BR-UOBS-001 |  |
| USAGE_DAILY | Tổng hợp usage theo ngày. | BR-UOBS-002, BR-UOBS-003 |  |
| REQUEST_DETAILS | Chi tiết request/response khi observability bật. | BR-UOBS-004 | Có thể chứa PII. |
| ALERT_STATE / ALERT_EVENT | Trạng thái và sự kiện cảnh báo provider down/recovery. | BR-UOBS-005, BR-UOBS-006 |  |
| SYNC_STATE / SYNC_PAYLOAD_SNAPSHOT | Trạng thái cloud sync và payload đã đồng bộ. | BR-UOBS-007, BR-UOBS-008, BR-UOBS-009, BR-UOBS-010 | Mask secrets. |

## 4. Thuộc tính

### 4.1 USAGE_HISTORY
| Cột | Kiểu logic | Null | Khoá / ràng buộc | PII? | Thoả BR | Ghi chú |
|---|---|---|---|---|---|---|
| usage_id | `[cần xác nhận]` | Không | PK | Không | BR-UOBS-001 |  |
| provider | string | Không | — | Không | BR-UOBS-001 |  |
| model | string | Không | — | Không | BR-UOBS-001 |  |
| prompt_tokens | number | Có | — | Không | BR-UOBS-001 |  |
| completion_tokens | number | Có | — | Không | BR-UOBS-001 |  |
| connection_id | string | Có | — | Có thể | BR-UOBS-001 |  |
| created_at | datetime | Không | — | Không | BR-UOBS-001 |  |

### 4.2 USAGE_DAILY
| Cột | Kiểu logic | Null | Khoá / ràng buộc | PII? | Thoả BR | Ghi chú |
|---|---|---|---|---|---|---|
| day | date | Không | PK phần | Không | BR-UOBS-002 |  |
| provider | string | Không | — | Không | BR-UOBS-002 |  |
| model | string | Không | — | Không | BR-UOBS-002 |  |
| total_tokens | number | Có | — | Không | BR-UOBS-002 |  |
| total_cost | number | Có | — | Không | BR-UOBS-003 |  |

### 4.3 REQUEST_DETAILS
| Cột | Kiểu logic | Null | Khoá / ràng buộc | PII? | Thoả BR | Ghi chú |
|---|---|---|---|---|---|---|
| request_id | `[cần xác nhận]` | Không | PK | Có thể | BR-UOBS-004 |  |
| request_payload | text/json | Có | — | Có thể | BR-UOBS-004 |  |
| response_payload | text/json | Có | — | Có thể | BR-UOBS-004 |  |
| created_at | datetime | Không | — | Không | BR-UOBS-004 |  |

### 4.4 ALERT_STATE
| Cột | Kiểu logic | Null | Khoá / ràng buộc | PII? | Thoả BR | Ghi chú |
|---|---|---|---|---|---|---|
| provider_id | string | Không | PK | Không | BR-UOBS-005 |  |
| is_down | boolean | Không | — | Không | BR-UOBS-005 |  |
| last_alert_at | datetime | Có | — | Không | BR-UOBS-005 |  |

### 4.5 SYNC_STATE
| Cột | Kiểu logic | Null | Khoá / ràng buộc | PII? | Thoả BR | Ghi chú |
|---|---|---|---|---|---|---|
| machine_id | string | Không | PK | Có thể | BR-UOBS-008 |  |
| cloud_enabled | boolean | Không | — | Không | BR-UOBS-007 |  |
| last_sync_at | datetime | Có | — | Không | BR-UOBS-008 |  |
| last_error | text | Có | — | Có thể | BR-UOBS-009 |  |

## 5. Quan hệ
| Từ | Đến | Số lượng (1-1, 1-n, n-n) | Bắt buộc? | Xoá/sửa lan truyền | Thoả BR |
|---|---|---|---|---|---|
| USAGE_HISTORY | USAGE_DAILY | n-1 (logic tổng hợp) | Không | `[cần xác nhận]` | BR-UOBS-002 |
| SYNC_STATE | SYNC_PAYLOAD_SNAPSHOT | 1-n | Không | `[cần xác nhận]` | BR-UOBS-008 |

## 6. Ràng buộc toàn vẹn & quy tắc dữ liệu
| Quy tắc | Áp dụng cho | Thoả BR / AC |
|---|---|---|
| Request details chỉ lưu khi observability bật. | REQUEST_DETAILS | BR-UOBS-004, AC-UOBS-003 |
| Sync lỗi không chặn runtime local. | SYNC_STATE | BR-UOBS-009, AC-UOBS-006 |
| Payload sync phải mask secrets. | SYNC_PAYLOAD_SNAPSHOT | BR-UOBS-008 |

## 7. Index & truy vấn chính
| Truy vấn / màn hình | Cột lọc, sắp xếp | Index đề xuất | Căn cứ |
|---|---|---|---|
| Dashboard usage theo ngày/provider/model | created_at/day, provider, model | `[cần xác nhận]` | BR-UOBS-003 |

## 8. Vòng đời dữ liệu & dữ liệu cá nhân
| Thực thể | Giữ bao lâu | Xoá mềm / cứng | Chứa PII | Nguồn |
|---|---|---|---|---|
| USAGE_HISTORY | `[cần xác nhận]` | `[cần xác nhận]` | Có thể | BRD §8 |
| USAGE_DAILY | `[cần xác nhận]` | `[cần xác nhận]` | Không | BRD §8 |
| REQUEST_DETAILS | `[cần xác nhận]` | `[cần xác nhận]` | Có thể | BRD §8, §11 |
| ALERT_STATE | `[cần xác nhận]` | `[cần xác nhận]` | Không | BRD §8 |
| SYNC_STATE | `[cần xác nhận]` | `[cần xác nhận]` | Có thể | BRD §8 |

## 9. Ma trận truy vết
| BR | Thực thể | Quan hệ | AC |
|---|---|---|---|
| BR-UOBS-001 | USAGE_HISTORY | — | AC-UOBS-001 |
| BR-UOBS-002 | USAGE_DAILY, USAGE_HISTORY | USAGE_HISTORY-USAGE_DAILY | AC-UOBS-002 |
| BR-UOBS-003 | USAGE_DAILY | — | AC-UOBS-002 |
| BR-UOBS-004 | REQUEST_DETAILS | — | AC-UOBS-003 |
| BR-UOBS-005 | ALERT_STATE | — | AC-UOBS-004 |
| BR-UOBS-006 | ALERT_STATE | — | `[cần xác nhận]` |
| BR-UOBS-007 | SYNC_STATE | — | AC-UOBS-005 |
| BR-UOBS-008 | SYNC_STATE, SYNC_PAYLOAD_SNAPSHOT | SYNC_STATE-SYNC_PAYLOAD_SNAPSHOT | AC-UOBS-005 |
| BR-UOBS-009 | SYNC_STATE | — | AC-UOBS-006 |
| BR-UOBS-010 | SYNC_STATE | — | `[cần xác nhận]` |

## 10. Câu hỏi mở
| # | Câu hỏi | Hỏi ai | Chặn thực thể / BR nào |
|---|---|---|---|
| 1 | Retention usage/request details bao lâu? | Security/Ops | USAGE_HISTORY, REQUEST_DETAILS |
| 2 | Sync payload có bao gồm secrets nào và mask ra sao? | Security | SYNC_PAYLOAD_SNAPSHOT |

## 11. Lịch sử thay đổi
| Ngày | Thay đổi | Người |
|---|---|---|
| 2026-12-14 | Bản đầu, tạo từ BRD usage-observability-sync | nqdev-brd-prd-writer |