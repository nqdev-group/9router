# ERD — token-saver-cmem: Kiến trúc dữ liệu

> **Cập nhật:** 2026-12-14 · **Trạng thái:** Nháp
> **BRD liên kết:** [docs/brd/token-saver-cmem.md](../brd/token-saver-cmem.md) · **DBMS:** `[cần xác nhận]` (mặc định trung lập)

## 1. Phạm vi & nguồn
Module sở hữu cấu hình token-saver/CMEM ở mức nghiệp vụ và các thực thể CMEM (observation/session/context cache). Response cache là in-memory runtime.
Nguồn: `docs/brd/token-saver-cmem.md` mục 4, 6, 7, 8.

## 2. Sơ đồ ERD
```mermaid
erDiagram
    CMEM_SESSION ||--o{ CMEM_OBSERVATION : "có"
    CMEM_SESSION ||--o{ CMEM_CONTEXT_CACHE : "có cache"
    TOKEN_SAVER_CONFIG ||--o{ RESPONSE_CACHE_ENTRY : "điều khiển runtime"
```

## 3. Thực thể
| Thực thể | Mô tả nghiệp vụ | Thoả BR | Ghi chú |
|---|---|---|---|
| TOKEN_SAVER_CONFIG | Cấu hình RTK/Headroom/Caveman/Ponytail/Cache/CMEM. | BR-TSAVER-001, BR-TSAVER-005, BR-TSAVER-006, BR-TSAVER-007, BR-TSAVER-008, BR-TSAVER-009, BR-TSAVER-010 | Lưu trong settings. |
| CMEM_SESSION | Phiên ngữ cảnh CMEM. | BR-TSAVER-011 |  |
| CMEM_OBSERVATION | Quan sát/tóm tắt được capture từ request/response. | BR-TSAVER-011, BR-TSAVER-012 | Có thể chứa PII. |
| CMEM_CONTEXT_CACHE | Cache ngữ cảnh đã build để inject. | BR-TSAVER-011 |  |
| RESPONSE_CACHE_ENTRY | Cache response theo key hash. | BR-TSAVER-009 | In-memory, TTL 5 phút. |

## 4. Thuộc tính

### 4.1 TOKEN_SAVER_CONFIG
| Cột | Kiểu logic | Null | Khoá / ràng buộc | PII? | Thoả BR | Ghi chú |
|---|---|---|---|---|---|---|
| rtk_enabled | boolean | Không | default true | Không | BR-TSAVER-001 | Nguồn guide 09. |
| rtk_intensity | enum-like | Không | minimal/moderate/aggressive/maximal | Không | BR-TSAVER-005 |  |
| caveman_enabled | boolean | Có | — | Không | BR-TSAVER-006 |  |
| caveman_level | enum-like | Có | 6 levels theo guide | Không | BR-TSAVER-006 |  |
| ponytail_enabled | boolean | Có | — | Không | BR-TSAVER-007 |  |
| headroom_enabled | boolean | Có | — | Không | BR-TSAVER-008 |  |
| response_cache_enabled | boolean | Có | — | Không | BR-TSAVER-009 |  |
| cmem_enabled | boolean | Không | default false | Không | BR-TSAVER-010 |  |

### 4.2 CMEM_SESSION
| Cột | Kiểu logic | Null | Khoá / ràng buộc | PII? | Thoả BR | Ghi chú |
|---|---|---|---|---|---|---|
| session_id | string | Không | PK | Có thể | BR-TSAVER-011 |  |
| created_at | datetime | Có | — | Không | BR-TSAVER-011 | `[cần xác nhận]` |

### 4.3 CMEM_OBSERVATION
| Cột | Kiểu logic | Null | Khoá / ràng buộc | PII? | Thoả BR | Ghi chú |
|---|---|---|---|---|---|---|
| observation_id | string | Không | PK | Không | BR-TSAVER-011 |  |
| session_id | string | Có | FK logic | Có thể | BR-TSAVER-011 |  |
| summary | text | Có | — | Có thể | BR-TSAVER-011 |  |
| content_hash | string | Có | — | Không | BR-TSAVER-011 |  |
| created_at | datetime | Có | — | Không | BR-TSAVER-011 |  |

### 4.4 CMEM_CONTEXT_CACHE
| Cột | Kiểu logic | Null | Khoá / ràng buộc | PII? | Thoả BR | Ghi chú |
|---|---|---|---|---|---|---|
| cache_id | string | Không | PK | Không | BR-TSAVER-011 |  |
| session_id | string | Có | FK logic | Có thể | BR-TSAVER-011 |  |
| context_text | text | Có | — | Có thể | BR-TSAVER-011 |  |

### 4.5 RESPONSE_CACHE_ENTRY
| Cột | Kiểu logic | Null | Khoá / ràng buộc | PII? | Thoả BR | Ghi chú |
|---|---|---|---|---|---|---|
| cache_key | string | Không | Key (hash) | Không | BR-TSAVER-009 | MD5 hash theo guide. |
| response_payload | `[cần xác nhận]` | Không | — | Có thể | BR-TSAVER-009 |  |
| expires_at | datetime | Không | TTL 5 phút | Không | BR-TSAVER-009 |  |

## 5. Quan hệ
| Từ | Đến | Số lượng (1-1, 1-n, n-n) | Bắt buộc? | Xoá/sửa lan truyền | Thoả BR |
|---|---|---|---|---|---|
| CMEM_SESSION | CMEM_OBSERVATION | 1-n | Không | `[cần xác nhận]` | BR-TSAVER-011 |
| CMEM_SESSION | CMEM_CONTEXT_CACHE | 1-n | Không | `[cần xác nhận]` | BR-TSAVER-011 |

## 6. Ràng buộc toàn vẹn & quy tắc dữ liệu
| Quy tắc | Áp dụng cho | Thoả BR / AC |
|---|---|---|
| CMEM mặc định tắt. | TOKEN_SAVER_CONFIG | BR-TSAVER-010, AC-TSAVER-007 |
| Response cache TTL mặc định 5 phút, max 100 entries. | RESPONSE_CACHE_ENTRY | BR-TSAVER-009 |
| Nội dung private bị loại trừ khi cấu hình bật. | CMEM_OBSERVATION | BR-TSAVER-012 |
| Lỗi hook tối ưu không chặn request. | TOKEN_SAVER_CONFIG/runtime | BR-TSAVER-003, AC-TSAVER-002 |

## 7. Index & truy vấn chính
| Truy vấn / màn hình | Cột lọc, sắp xếp | Index đề xuất | Căn cứ |
|---|---|---|---|
| Tìm observation theo session/thời gian | session_id, created_at | `[cần xác nhận]` | BR-TSAVER-011 |
| Lấy cache theo key | cache_key | unique(cache_key) | BR-TSAVER-009 |

## 8. Vòng đời dữ liệu & dữ liệu cá nhân
| Thực thể | Giữ bao lâu | Xoá mềm / cứng | Chứa PII | Nguồn |
|---|---|---|---|---|
| TOKEN_SAVER_CONFIG | `[cần xác nhận]` | `[cần xác nhận]` | Không | BRD §8 |
| CMEM_SESSION/OBSERVATION/CACHE | `[cần xác nhận theo retention]` | `[cần xác nhận]` | Có thể | BRD §8, §11 |
| RESPONSE_CACHE_ENTRY | 5 phút TTL | Tự hết hạn/xoá cứng runtime | Có thể | guide 09 |

## 9. Ma trận truy vết
| BR | Thực thể | Quan hệ | AC |
|---|---|---|---|
| BR-TSAVER-001 | TOKEN_SAVER_CONFIG | — | AC-TSAVER-001 |
| BR-TSAVER-002 | TOKEN_SAVER_CONFIG | — | AC-TSAVER-001 |
| BR-TSAVER-003 | TOKEN_SAVER_CONFIG | — | AC-TSAVER-002 |
| BR-TSAVER-004 | TOKEN_SAVER_CONFIG | — | AC-TSAVER-003 |
| BR-TSAVER-005 | TOKEN_SAVER_CONFIG | — | `[cần xác nhận]` |
| BR-TSAVER-006 | TOKEN_SAVER_CONFIG | — | AC-TSAVER-004 |
| BR-TSAVER-007 | TOKEN_SAVER_CONFIG | — | `[cần xác nhận]` |
| BR-TSAVER-008 | TOKEN_SAVER_CONFIG | — | AC-TSAVER-005 |
| BR-TSAVER-009 | RESPONSE_CACHE_ENTRY | — | AC-TSAVER-006 |
| BR-TSAVER-010 | TOKEN_SAVER_CONFIG | — | AC-TSAVER-007 |
| BR-TSAVER-011 | CMEM_SESSION, CMEM_OBSERVATION, CMEM_CONTEXT_CACHE | CMEM_SESSION-CMEM_OBSERVATION | AC-TSAVER-008 |
| BR-TSAVER-012 | CMEM_OBSERVATION | — | `[cần xác nhận]` |

## 10. Câu hỏi mở
| # | Câu hỏi | Hỏi ai | Chặn thực thể / BR nào |
|---|---|---|---|
| 1 | Retention mặc định của CMEM observation là bao lâu? | Security/Product | CMEM_OBSERVATION |

## 11. Lịch sử thay đổi
| Ngày | Thay đổi | Người |
|---|---|---|
| 2026-12-14 | Bản đầu, tạo từ BRD token-saver-cmem | nqdev-brd-prd-writer |