# ERD — provider-connection-registry: Kiến trúc dữ liệu

> **Cập nhật:** 2026-12-14 · **Trạng thái:** Nháp
> **BRD liên kết:** [docs/brd/provider-connection-registry.md](../brd/provider-connection-registry.md) · **DBMS:** `[cần xác nhận]` (mặc định trung lập)

## 1. Phạm vi & nguồn
Module sở hữu dữ liệu nghiệp vụ về provider catalog entry (mức cấu hình), kết nối provider (credential/state), và pricing rule/override. Không sở hữu usage history.
Nguồn: `docs/brd/provider-connection-registry.md` mục 4, 6, 7, 8.

## 2. Sơ đồ ERD
```mermaid
erDiagram
    PROVIDER ||--|{ PROVIDER_MODEL : "có"
    PROVIDER ||--o{ PROVIDER_CONNECTION : "được kết nối bởi"
    PROVIDER_MODEL ||--o{ PRICING_RULE : "có giá"
    PROVIDER ||--o{ PRICING_RULE : "có override theo provider"
```

## 3. Thực thể
| Thực thể | Mô tả nghiệp vụ | Thoả BR | Ghi chú |
|---|---|---|---|
| PROVIDER | Danh mục provider upstream/fork. | BR-PROV-001, BR-PROV-002, BR-PROV-003 | Metadata catalog. |
| PROVIDER_MODEL | Model thuộc provider, có format/capability. | BR-PROV-001, BR-PROV-012 | Dùng cho `/v1/models` và routing. |
| PROVIDER_CONNECTION | Credential/account của provider (OAuth/API key). | BR-PROV-004, BR-PROV-005, BR-PROV-006, BR-PROV-007, BR-PROV-008, BR-PROV-013 | Chứa dữ liệu nhạy cảm. |
| PRICING_RULE | Quy tắc giá mặc định/override/pattern cho model. | BR-PROV-009, BR-PROV-010, BR-PROV-011 |  |

## 4. Thuộc tính

### 4.1 PROVIDER
| Cột | Kiểu logic | Null | Khoá / ràng buộc | PII? | Thoả BR | Ghi chú |
|---|---|---|---|---|---|---|
| provider_id | string | Không | PK | Không | BR-PROV-001 |  |
| display_name | string | Có | — | Không | BR-PROV-001 | `[cần xác nhận]` |
| source_type | enum-like | Không | upstream/fork | Không | BR-PROV-002, BR-PROV-003 |  |
| auth_mode | enum-like | Có | oauth/apikey/noauth `[cần xác nhận]` | Không | BR-PROV-004 |  |

### 4.2 PROVIDER_MODEL
| Cột | Kiểu logic | Null | Khoá / ràng buộc | PII? | Thoả BR | Ghi chú |
|---|---|---|---|---|---|---|
| provider_id | string | Không | FK logic | Không | BR-PROV-001 |  |
| model_id | string | Không | Unique trong provider `[cần xác nhận]` | Không | BR-PROV-001, BR-PROV-012 |  |
| format | string | Có | — | Không | BR-PROV-001 |  |
| capabilities | `[cần xác nhận]` | Có | — | Không | BR-PROV-001 |  |

### 4.3 PROVIDER_CONNECTION
| Cột | Kiểu logic | Null | Khoá / ràng buộc | PII? | Thoả BR | Ghi chú |
|---|---|---|---|---|---|---|
| connection_id | `[cần xác nhận]` | Không | PK | Không | BR-PROV-004 |  |
| provider_id | string | Không | FK logic | Không | BR-PROV-004 |  |
| auth_type | enum-like | Không | oauth/apikey | Không | BR-PROV-004 |  |
| display_name | string | Có | — | Có thể | BR-PROV-005 |  |
| email | string | Có | — | Có | BR-PROV-005 |  |
| secret_ref | `[cần xác nhận]` | Có | token/apiKey được bảo vệ | Có (nhạy cảm) | BR-PROV-004, BR-PROV-008 | Không lưu plaintext ngoài cơ chế hiện hành `[cần xác nhận]`. |
| is_active | boolean | Không | — | Không | BR-PROV-005 |  |
| priority | integer | Có | — | Không | BR-PROV-006 |  |
| test_status | string | Có | — | Không | BR-PROV-005, BR-PROV-013 |  |
| rate_limited_until | datetime | Có | — | Không | BR-PROV-005, BR-PROV-013 |  |
| expires_at | datetime | Có | — | Không | BR-PROV-007 |  |

### 4.4 PRICING_RULE
| Cột | Kiểu logic | Null | Khoá / ràng buộc | PII? | Thoả BR | Ghi chú |
|---|---|---|---|---|---|---|
| pricing_id | `[cần xác nhận]` | Không | PK | Không | BR-PROV-009 |  |
| provider_id | string | Có | null cho canonical/pattern `[cần xác nhận]` | Không | BR-PROV-009 |  |
| model_pattern | string | Không | model id hoặc glob | Không | BR-PROV-009 |  |
| input_per_million | number | Có | >=0 `[cần xác nhận]` | Không | BR-PROV-011 | $/1M tokens. |
| output_per_million | number | Có | >=0 `[cần xác nhận]` | Không | BR-PROV-011 |  |
| cached_per_million | number | Có | — | Không | BR-PROV-011 |  |
| reasoning_per_million | number | Có | — | Không | BR-PROV-011 |  |
| cache_creation_per_million | number | Có | — | Không | BR-PROV-011 |  |
| is_override | boolean | Không | — | Không | BR-PROV-010 |  |

## 5. Quan hệ
| Từ | Đến | Số lượng (1-1, 1-n, n-n) | Bắt buộc? | Xoá/sửa lan truyền | Thoả BR |
|---|---|---|---|---|---|
| PROVIDER | PROVIDER_MODEL | 1-n | Có | `[cần xác nhận]` | BR-PROV-001 |
| PROVIDER | PROVIDER_CONNECTION | 1-n | Không | `[cần xác nhận]` | BR-PROV-004, BR-PROV-006 |
| PROVIDER_MODEL | PRICING_RULE | 1-n | Không | `[cần xác nhận]` | BR-PROV-009 |
| PROVIDER | PRICING_RULE | 1-n | Không | `[cần xác nhận]` | BR-PROV-009, BR-PROV-010 |

## 6. Ràng buộc toàn vẹn & quy tắc dữ liệu
| Quy tắc | Áp dụng cho | Thoả BR / AC |
|---|---|---|
| `auth_type` chỉ nhận oauth/apikey. | PROVIDER_CONNECTION | BR-PROV-004, AC-PROV-003 |
| Provider mở rộng fork không ghi đè bằng cách sửa auto-gen upstream registry. | PROVIDER catalog | BR-PROV-003, AC-PROV-002 |
| Resolve pricing: provider override → canonical model → pattern match. | PRICING_RULE | BR-PROV-009, AC-PROV-006, AC-PROV-007 |
| Cost không tính trùng cached/cache-creation. | PRICING_RULE/usage calc | BR-PROV-011, AC-PROV-008 |

## 7. Index & truy vấn chính
| Truy vấn / màn hình | Cột lọc, sắp xếp | Index đề xuất | Căn cứ |
|---|---|---|---|
| Lấy connection theo provider | provider_id, is_active | index(provider_id, is_active) | BR-PROV-006, BR-PROV-013 |
| Lấy pricing theo provider/model | provider_id, model_pattern | `[cần xác nhận]` | BR-PROV-009 |
| Liệt kê model catalog | provider_id, model_id | `[cần xác nhận]` | BR-PROV-012 |

## 8. Vòng đời dữ liệu & dữ liệu cá nhân
| Thực thể | Giữ bao lâu | Xoá mềm / cứng | Chứa PII | Nguồn |
|---|---|---|---|---|
| PROVIDER | Theo phiên bản code | Không áp dụng | Không | BRD §8 |
| PROVIDER_MODEL | Theo phiên bản code | Không áp dụng | Không | BRD §8 |
| PROVIDER_CONNECTION | `[cần xác nhận]` | `[cần xác nhận]` | Có (token/key/email) | BRD §8, §11 |
| PRICING_RULE | `[cần xác nhận]` | `[cần xác nhận]` | Không | BRD §8 |

## 9. Ma trận truy vết
| BR | Thực thể | Quan hệ | AC |
|---|---|---|---|
| BR-PROV-001 | PROVIDER, PROVIDER_MODEL | PROVIDER-PROVIDER_MODEL | AC-PROV-001 |
| BR-PROV-002 | PROVIDER | — | AC-PROV-001 |
| BR-PROV-003 | PROVIDER | — | AC-PROV-002 |
| BR-PROV-004 | PROVIDER_CONNECTION | PROVIDER-PROVIDER_CONNECTION | AC-PROV-003 |
| BR-PROV-005 | PROVIDER_CONNECTION | PROVIDER-PROVIDER_CONNECTION | AC-PROV-003 |
| BR-PROV-006 | PROVIDER_CONNECTION | PROVIDER-PROVIDER_CONNECTION | AC-PROV-004 |
| BR-PROV-007 | PROVIDER_CONNECTION | — | AC-PROV-005 |
| BR-PROV-008 | PROVIDER_CONNECTION | — | AC-PROV-005 |
| BR-PROV-009 | PRICING_RULE | PROVIDER_MODEL-PRICING_RULE | AC-PROV-006, AC-PROV-007 |
| BR-PROV-010 | PRICING_RULE | — | AC-PROV-006 |
| BR-PROV-011 | PRICING_RULE | PROVIDER_MODEL-PRICING_RULE | AC-PROV-008 |
| BR-PROV-012 | PROVIDER_MODEL | PROVIDER-PROVIDER_MODEL | AC-PROV-001 |
| BR-PROV-013 | PROVIDER_CONNECTION | PROVIDER-PROVIDER_CONNECTION | AC-PROV-004 |

## 10. Câu hỏi mở
| # | Câu hỏi | Hỏi ai | Chặn thực thể / BR nào |
|---|---|---|---|
| 1 | Secret (token/api key) được mã hóa/che ở mức nào khi lưu? | Security | PROVIDER_CONNECTION |
| 2 | Có cần audit log khi sửa pricing override không? | Product/Ops | PRICING_RULE |

## 11. Lịch sử thay đổi
| Ngày | Thay đổi | Người |
|---|---|---|
| 2026-12-14 | Bản đầu, tạo từ BRD provider-connection-registry | nqdev-brd-prd-writer |