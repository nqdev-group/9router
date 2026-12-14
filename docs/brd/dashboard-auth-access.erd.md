# ERD — dashboard-auth-access: Kiến trúc dữ liệu

> **Cập nhật:** 2026-12-14 · **Trạng thái:** Nháp
> **BRD liên kết:** [docs/brd/dashboard-auth-access.md](../brd/dashboard-auth-access.md) · **DBMS:** `[cần xác nhận]` (mặc định trung lập)

## 1. Phạm vi & nguồn
Module sở hữu dữ liệu xác thực dashboard (settings auth), session JWT ở mức nghiệp vụ, và API key cho `/v1/*`. Không sở hữu credential provider upstream.
Nguồn: `docs/brd/dashboard-auth-access.md` mục 4, 6, 7, 8.

## 2. Sơ đồ ERD
```mermaid
erDiagram
    AUTH_SETTINGS ||--o{ API_KEY : "quản lý"
    AUTH_SETTINGS ||--o{ DASHBOARD_SESSION : "cấp phiên"
```

## 3. Thực thể
| Thực thể | Mô tả nghiệp vụ | Thoả BR | Ghi chú |
|---|---|---|---|
| AUTH_SETTINGS | Cấu hình auth dashboard (password hash, requireLogin, tunnel access, OIDC/SAML). | BR-AUTH-002, BR-AUTH-003, BR-AUTH-006, BR-AUTH-011, BR-AUTH-012 | Singleton logic. |
| DASHBOARD_SESSION | Phiên đăng nhập dashboard. | BR-AUTH-002, BR-AUTH-004 | JWT/cookie. |
| API_KEY | Khóa truy cập `/v1/*`. | BR-AUTH-009, BR-AUTH-010 | Secret. |

## 4. Thuộc tính

### 4.1 AUTH_SETTINGS
| Cột | Kiểu logic | Null | Khoá / ràng buộc | PII? | Thoả BR | Ghi chú |
|---|---|---|---|---|---|---|
| settings_id | `[cần xác nhận]` | Không | PK/singleton | Không | BR-AUTH-001 |  |
| password_hash | string | Có | — | Có (nhạy cảm) | BR-AUTH-003 |  |
| require_login | boolean | Không | — | Không | BR-AUTH-006 |  |
| tunnel_dashboard_access | boolean | Có | — | Không | BR-AUTH-012 |  |
| oidc_saml_config | `[cần xác nhận]` | Có | — | Có thể | BR-AUTH-011 |  |

### 4.2 DASHBOARD_SESSION
| Cột | Kiểu logic | Null | Khoá / ràng buộc | PII? | Thoả BR | Ghi chú |
|---|---|---|---|---|---|---|
| session_id | `[cần xác nhận]` | Không | PK | Có thể | BR-AUTH-002 |  |
| issued_at | datetime | Có | — | Không | BR-AUTH-002 |  |
| expires_at | datetime | Có | — | Không | BR-AUTH-002 | `[cần xác nhận]` |

### 4.3 API_KEY
| Cột | Kiểu logic | Null | Khoá / ràng buộc | PII? | Thoả BR | Ghi chú |
|---|---|---|---|---|---|---|
| key_id | `[cần xác nhận]` | Không | PK | Không | BR-AUTH-010 |  |
| name | string | Không | — | Không | BR-AUTH-010 |  |
| key_hash_or_value | string | Không | unique | Có (nhạy cảm) | BR-AUTH-009, BR-AUTH-010 |  |
| machine_id | string | Có | — | Có thể | BR-AUTH-010 |  |
| is_active | boolean | Không | — | Không | BR-AUTH-009 |  |

## 5. Quan hệ
| Từ | Đến | Số lượng (1-1, 1-n, n-n) | Bắt buộc? | Xoá/sửa lan truyền | Thoả BR |
|---|---|---|---|---|---|
| AUTH_SETTINGS | API_KEY | 1-n | Không | `[cần xác nhận]` | BR-AUTH-010 |
| AUTH_SETTINGS | DASHBOARD_SESSION | 1-n | Không | `[cần xác nhận]` | BR-AUTH-002 |

## 6. Ràng buộc toàn vẹn & quy tắc dữ liệu
| Quy tắc | Áp dụng cho | Thoả BR / AC |
|---|---|---|
| Deny-by-default cho `/api/*` không public. | Guard/runtime | BR-AUTH-005, AC-AUTH-003 |
| ALWAYS_PROTECTED luôn yêu cầu auth. | Guard/runtime | BR-AUTH-006, AC-AUTH-004 |
| `/v1/*` dùng API key khi `REQUIRE_API_KEY=true`. | API_KEY | BR-AUTH-009, AC-AUTH-006, AC-AUTH-007 |

## 7. Index & truy vấn chính
| Truy vấn / màn hình | Cột lọc, sắp xếp | Index đề xuất | Căn cứ |
|---|---|---|---|
| Validate API key | key_hash_or_value, is_active | unique(key_hash_or_value) | BR-AUTH-009 |

## 8. Vòng đời dữ liệu & dữ liệu cá nhân
| Thực thể | Giữ bao lâu | Xoá mềm / cứng | Chứa PII | Nguồn |
|---|---|---|---|---|
| AUTH_SETTINGS | `[cần xác nhận]` | `[cần xác nhận]` | Có thể | BRD §8 |
| DASHBOARD_SESSION | Theo TTL session `[cần xác nhận]` | `[cần xác nhận]` | Có thể | BRD §8 |
| API_KEY | `[cần xác nhận]` | `[cần xác nhận]` | Có (secret) | BRD §8 |

## 9. Ma trận truy vết
| BR | Thực thể | Quan hệ | AC |
|---|---|---|---|
| BR-AUTH-001 | AUTH_SETTINGS | — | AC-AUTH-003 |
| BR-AUTH-002 | DASHBOARD_SESSION | AUTH_SETTINGS-DASHBOARD_SESSION | AC-AUTH-001 |
| BR-AUTH-003 | AUTH_SETTINGS | — | AC-AUTH-001 |
| BR-AUTH-004 | DASHBOARD_SESSION | — | `[cần xác nhận]` |
| BR-AUTH-005 | AUTH_SETTINGS | — | AC-AUTH-003 |
| BR-AUTH-006 | AUTH_SETTINGS | — | AC-AUTH-004 |
| BR-AUTH-007 | AUTH_SETTINGS | — | AC-AUTH-005 |
| BR-AUTH-008 | API_KEY | — | AC-AUTH-006 |
| BR-AUTH-009 | API_KEY | — | AC-AUTH-006, AC-AUTH-007 |
| BR-AUTH-010 | API_KEY | AUTH_SETTINGS-API_KEY | AC-AUTH-007 |
| BR-AUTH-011 | AUTH_SETTINGS | — | `[cần xác nhận]` |
| BR-AUTH-012 | AUTH_SETTINGS | — | AC-AUTH-008 |

## 10. Câu hỏi mở
| # | Câu hỏi | Hỏi ai | Chặn thực thể / BR nào |
|---|---|---|---|
| 1 | TTL session JWT là bao lâu? | Security/Product | DASHBOARD_SESSION |

## 11. Lịch sử thay đổi
| Ngày | Thay đổi | Người |
|---|---|---|
| 2026-12-14 | Bản đầu, tạo từ BRD dashboard-auth-access | nqdev-brd-prd-writer |