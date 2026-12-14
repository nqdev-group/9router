# ERD — combo-fallback-routing: Kiến trúc dữ liệu

> **Cập nhật:** 2026-12-14 · **Trạng thái:** Nháp
> **BRD liên kết:** [docs/brd/combo-fallback-routing.md](../brd/combo-fallback-routing.md) · **DBMS:** `[cần xác nhận]` (mặc định trung lập)

## 1. Phạm vi & nguồn
Module sở hữu cấu hình Combo và các trạng thái runtime phục vụ định tuyến/fallback (rotation, model cooldown). Không sở hữu credential/provider account (module provider-connection-registry) và không sở hữu usage log (module usage-observability-sync).
Nguồn: `docs/brd/combo-fallback-routing.md` mục 4, 6, 7, 8.

## 2. Sơ đồ ERD
```mermaid
erDiagram
    COMBO ||--|{ COMBO_MODEL_REF : "chứa"
    COMBO ||--o{ ROTATION_STATE : "có trạng thái xoay"
    COMBO ||--o{ MODEL_COOLDOWN : "có cooldown"
    COMBO_MODEL_REF ||--o{ MODEL_COOLDOWN : "bị cooldown theo cặp"
```

## 3. Thực thể
| Thực thể | Mô tả nghiệp vụ | Thoả BR | Ghi chú |
|---|---|---|---|
| COMBO | Định nghĩa combo (tên, loại/chiến lược, danh sách model). | BR-COMBO-001, BR-COMBO-002, BR-COMBO-003, BR-COMBO-004, BR-COMBO-005 | Lưu cấu hình. |
| COMBO_MODEL_REF | Một mục model `provider/model` trong combo, có thứ tự. | BR-COMBO-001, BR-COMBO-006, BR-COMBO-013 | Thực thể logic từ danh sách model. |
| ROTATION_STATE | Trạng thái xoay round-robin theo combo. | BR-COMBO-004 | In-memory theo nguồn. |
| MODEL_COOLDOWN | Trạng thái cooldown theo cặp `(comboName, modelStr)`. | BR-COMBO-008, BR-COMBO-009, BR-COMBO-010, BR-COMBO-020 | In-memory, TTL 5 phút theo nguồn. |
| ACCOUNT_ATTEMPT_RESULT (kết quả thử account/model) | Kết quả runtime của lần thử (thành công/lỗi/fallback). | BR-COMBO-013, BR-COMBO-014, BR-COMBO-015, BR-COMBO-016, BR-COMBO-017 | Chủ yếu log; lưu trữ lâu dài `[cần xác nhận]`. |

## 4. Thuộc tính

### 4.1 COMBO
| Cột | Kiểu logic | Null | Khoá / ràng buộc | PII? | Thoả BR | Ghi chú |
|---|---|---|---|---|---|---|
| combo_id | `[cần xác nhận]` | Không | PK | Không | BR-COMBO-001 |  |
| name | string | Không | Unique, regex `^[a-zA-Z0-9_.\-]+$` | Không | BR-COMBO-001, BR-COMBO-002 | Nguồn Combo spec §6. |
| kind | `[cần xác nhận]` | Có | `[cần xác nhận]` | Không | BR-COMBO-002 |  |
| strategy_override | enum-like | Có | fallback/round-robin/fusion `[cần xác nhận]` | Không | BR-COMBO-002 |  |

### 4.2 COMBO_MODEL_REF
| Cột | Kiểu logic | Null | Khoá / ràng buộc | PII? | Thoả BR | Ghi chú |
|---|---|---|---|---|---|---|
| combo_id | `[cần xác nhận]` | Không | FK logic tới COMBO | Không | BR-COMBO-001 |  |
| model_ref | string | Không | dạng `provider/model` | Không | BR-COMBO-001, BR-COMBO-013 |  |
| order_index | integer | Không | thứ tự thử | Không | BR-COMBO-003 |  |

### 4.3 ROTATION_STATE
| Cột | Kiểu logic | Null | Khoá / ràng buộc | PII? | Thoả BR | Ghi chú |
|---|---|---|---|---|---|---|
| combo_name | string | Không | Key runtime | Không | BR-COMBO-004 | In-memory. |
| index | integer | Không | — | Không | BR-COMBO-004 |  |
| consecutive_use_count | integer | Không | — | Không | BR-COMBO-004 |  |

### 4.4 MODEL_COOLDOWN
| Cột | Kiểu logic | Null | Khoá / ràng buộc | PII? | Thoả BR | Ghi chú |
|---|---|---|---|---|---|---|
| combo_name | string | Không | Phần của key `(comboName, modelStr)` | Không | BR-COMBO-008, BR-COMBO-009 |  |
| model_ref | string | Không | Phần của key `(comboName, modelStr)` | Không | BR-COMBO-008, BR-COMBO-009 |  |
| expires_at | datetime/epoch | Không | TTL mặc định 5 phút | Không | BR-COMBO-008 |  |

### 4.5 ACCOUNT_ATTEMPT_RESULT
| Cột | Kiểu logic | Null | Khoá / ràng buộc | PII? | Thoả BR | Ghi chú |
|---|---|---|---|---|---|---|
| request_ref | `[cần xác nhận]` | Có | — | Có thể | BR-COMBO-013 |  |
| combo_name | string | Có | — | Không | BR-COMBO-001 |  |
| model_ref | string | Có | — | Không | BR-COMBO-013 |  |
| account_ref | `[cần xác nhận]` | Có | — | Có thể | BR-COMBO-013, BR-COMBO-014 |  |
| status | `[cần xác nhận]` | Có | — | Không | BR-COMBO-015, BR-COMBO-017 |  |
| retry_after | `[cần xác nhận]` | Có | — | Không | BR-COMBO-014, BR-COMBO-017 |  |

## 5. Quan hệ
| Từ | Đến | Số lượng (1-1, 1-n, n-n) | Bắt buộc? | Xoá/sửa lan truyền | Thoả BR |
|---|---|---|---|---|---|
| COMBO | COMBO_MODEL_REF | 1-n | Có | `[cần xác nhận]` | BR-COMBO-001 |
| COMBO | ROTATION_STATE | 1-0..1 | Không | Không áp dụng (runtime) | BR-COMBO-004 |
| COMBO | MODEL_COOLDOWN | 1-n | Không | Không áp dụng (runtime TTL) | BR-COMBO-008 |
| COMBO_MODEL_REF | MODEL_COOLDOWN | 1-n | Không | Không áp dụng | BR-COMBO-009, BR-COMBO-010 |
| COMBO_MODEL_REF | Provider credential (module provider-connection-registry) | n-n (qua provider) | Có khi thực thi | Không sở hữu | BR-COMBO-013 |

## 6. Ràng buộc toàn vẹn & quy tắc dữ liệu
| Quy tắc | Áp dụng cho | Thoả BR / AC |
|---|---|---|
| `name` combo phải khớp `/^[a-zA-Z0-9_.\-]+$/`. | COMBO | BR-COMBO-002 |
| Cooldown key phải gồm `comboName + modelStr`; cùng model ở combo khác không bị ảnh hưởng. | MODEL_COOLDOWN | BR-COMBO-009, AC-COMBO-004 |
| Cooldown TTL mặc định 5 phút; hết hạn được xử lý lazy-expire. | MODEL_COOLDOWN | BR-COMBO-008 |
| Khi tất cả model cooldown, hệ thống phải fail-open dùng danh sách gốc. | MODEL_COOLDOWN | BR-COMBO-008, AC-COMBO-005 |
| Fusion không áp dụng model cooldown. | MODEL_COOLDOWN | BR-COMBO-020 |

## 7. Index & truy vấn chính
| Truy vấn / màn hình | Cột lọc, sắp xếp | Index đề xuất | Căn cứ |
|---|---|---|---|
| Lấy combo theo tên | name | unique(name) | BR-COMBO-001 |
| Liệt kê combo | name/kind `[cần xác nhận]` | `[cần xác nhận]` | Không có nguồn sản lượng |
| Tra cứu cooldown active (nếu có UI) | combo_name, expires_at | `[cần xác nhận]` | Cooldown spec §7, §11 |

## 8. Vòng đời dữ liệu & dữ liệu cá nhân
| Thực thể | Giữ bao lâu | Xoá mềm / cứng | Chứa PII | Nguồn |
|---|---|---|---|---|
| COMBO | `[cần xác nhận]` | `[cần xác nhận]` | Không | BRD §8 |
| COMBO_MODEL_REF | Theo vòng đời combo | `[cần xác nhận]` | Không | BRD §8 |
| ROTATION_STATE | In-memory đến restart | Không lưu | Không | Combo spec §8 |
| MODEL_COOLDOWN | 5 phút TTL / đến restart | Lazy-expire | Không | Cooldown spec §5 |
| ACCOUNT_ATTEMPT_RESULT | `[cần xác nhận]` | `[cần xác nhận]` | Có thể | BRD §8 |

## 9. Ma trận truy vết
| BR | Thực thể | Quan hệ | AC |
|---|---|---|---|
| BR-COMBO-001 | COMBO, COMBO_MODEL_REF | COMBO-COMBO_MODEL_REF | AC-COMBO-001 |
| BR-COMBO-002 | COMBO | — | AC-COMBO-001 |
| BR-COMBO-003 | COMBO, COMBO_MODEL_REF | COMBO-COMBO_MODEL_REF | AC-COMBO-001 |
| BR-COMBO-004 | COMBO, ROTATION_STATE | COMBO-ROTATION_STATE | AC-COMBO-002 |
| BR-COMBO-005 | COMBO, COMBO_MODEL_REF | COMBO-COMBO_MODEL_REF | AC-COMBO-010 |
| BR-COMBO-006 | COMBO_MODEL_REF | — | AC-COMBO-003, AC-COMBO-006 |
| BR-COMBO-007 | COMBO_MODEL_REF | — | `[cần xác nhận]` |
| BR-COMBO-008 | MODEL_COOLDOWN | COMBO-MODEL_COOLDOWN | AC-COMBO-003, AC-COMBO-005 |
| BR-COMBO-009 | MODEL_COOLDOWN | COMBO_MODEL_REF-MODEL_COOLDOWN | AC-COMBO-003, AC-COMBO-004 |
| BR-COMBO-010 | MODEL_COOLDOWN, ACCOUNT_ATTEMPT_RESULT | COMBO_MODEL_REF-MODEL_COOLDOWN | AC-COMBO-001, AC-COMBO-003 |
| BR-COMBO-011 | COMBO_MODEL_REF | — | `[cần xác nhận]` |
| BR-COMBO-012 | COMBO_MODEL_REF | — | AC-COMBO-006 |
| BR-COMBO-013 | ACCOUNT_ATTEMPT_RESULT | COMBO_MODEL_REF-Credential(ref) | AC-COMBO-001 |
| BR-COMBO-014 | ACCOUNT_ATTEMPT_RESULT | — | AC-COMBO-007 |
| BR-COMBO-015 | ACCOUNT_ATTEMPT_RESULT | — | AC-COMBO-008 |
| BR-COMBO-016 | ACCOUNT_ATTEMPT_RESULT | — | `[cần xác nhận]` |
| BR-COMBO-017 | ACCOUNT_ATTEMPT_RESULT | — | AC-COMBO-009 |
| BR-COMBO-018 | COMBO, COMBO_MODEL_REF | COMBO-COMBO_MODEL_REF | AC-COMBO-010 |
| BR-COMBO-019 | ACCOUNT_ATTEMPT_RESULT | — | AC-COMBO-011, AC-COMBO-012 |
| BR-COMBO-020 | MODEL_COOLDOWN | — | `[cần xác nhận]` |

## 10. Câu hỏi mở
| # | Câu hỏi | Hỏi ai | Chặn thực thể / BR nào |
|---|---|---|---|
| 1 | Có cần persist rotation/cooldown để sống sót qua restart không? | Tech lead | ROTATION_STATE, MODEL_COOLDOWN |
| 2 | Có cần lưu ACCOUNT_ATTEMPT_RESULT để có dashboard fallback-rate không? | Product/Ops | ACCOUNT_ATTEMPT_RESULT |

## 11. Lịch sử thay đổi
| Ngày | Thay đổi | Người |
|---|---|---|
| 2026-12-14 | Bản đầu, tạo từ BRD combo-fallback-routing | nqdev-brd-prd-writer |