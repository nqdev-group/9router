# PRD — provider-connection-registry: Provider Registry, Connection & Pricing

> **Cập nhật:** 2026-12-14 · **Trạng thái:** Nháp
> **BRD liên kết:** [docs/brd/provider-connection-registry.md](../brd/provider-connection-registry.md)

## 1. Tổng quan sản phẩm
Module này cho phép operator kết nối nhiều provider AI, quản lý credential an toàn ở mức vận hành, và cung cấp catalog/pricing nhất quán cho routing và dashboard. Giá trị cốt lõi: onboard provider nhanh, dùng nhiều account để tăng độ sẵn sàng, và có dữ liệu giá cho tối ưu chi phí.

## 2. Persona & vai trò người dùng
| Persona | Mục tiêu | Ngữ cảnh |
|---|---|---|
| Operator | Kết nối/quản lý provider | Dashboard settings/providers |
| API client | Dùng model từ catalog | `/v1/models`, `/v1/chat/completions` |
| Dev maintainer | Thêm provider fork-safe | Sửa `packages/providers/registry/` |

## 3. Phạm vi sản phẩm (khớp BRD mục 1)
- Trong phạm vi: registry/catalog, connection OAuth/API key, token refresh, pricing resolve/override.
- Ngoài phạm vi: executor/translator internals, combo selection.

## 4. Luồng chính
(Trỏ tới UC-PROV-01, UC-PROV-02 của BRD)

[CHÈN SƠ ĐỒ: onboard provider + refresh token — loại: flowchart]

## 5. User story & yêu cầu chức năng

### 5.1 Catalog & registry
| Mã | User story (Là <vai trò>, tôi muốn <việc>, để <giá trị>) | Thoả BR | Tiêu chí nghiệm thu (mã AC của BRD) |
|---|---|---|---|
| FR-PROV-001 | Là hệ thống, tôi muốn có catalog provider/model hợp nhất, để routing và `/v1/models` dùng chung một nguồn. | BR-PROV-001, BR-PROV-002, BR-PROV-012 | AC-PROV-001 |
| FR-PROV-002 | Là maintainer, tôi muốn thêm provider fork-safe mà không sửa auto-gen upstream, để giảm conflict khi sync upstream. | BR-PROV-003 | AC-PROV-002 |

### 5.2 Quản lý kết nối provider
| Mã | User story (Là <vai trò>, tôi muốn <việc>, để <giá trị>) | Thoả BR | Tiêu chí nghiệm thu (mã AC của BRD) |
|---|---|---|---|
| FR-PROV-003 | Là operator, tôi muốn kết nối provider bằng OAuth hoặc API key, để bắt đầu dùng provider nhanh. | BR-PROV-004 | AC-PROV-003 |
| FR-PROV-004 | Là operator, tôi muốn xem/trạng thái kết nối (active, lỗi, rate-limit), để biết account nào đang dùng được. | BR-PROV-005, BR-PROV-013 | AC-PROV-003, AC-PROV-004 |
| FR-PROV-005 | Là operator, tôi muốn thêm nhiều connection cho cùng provider, để tăng quota/độ sẵn sàng. | BR-PROV-006 | AC-PROV-004 |

**Màn hình/biểu mẫu:** [CHÈN ẢNH: màn hình Providers / Connect provider]
**Trường dữ liệu & quy tắc kiểm tra:** provider, authType (oauth/apikey), name/email, apiKey/token, priority, isActive. Secret không hiển thị lại toàn bộ: `[cần xác nhận]`.
**Ngoại lệ & thông báo lỗi:** OAuth fail/cancel; key invalid; provider unreachable.

### 5.3 Token refresh
| Mã | User story (Là <vai trò>, tôi muốn <việc>, để <giá trị>) | Thoả BR | Tiêu chí nghiệm thu (mã AC của BRD) |
|---|---|---|---|
| FR-PROV-006 | Là hệ thống, tôi muốn refresh token proactive/reactive, để giảm lỗi 401/403 gián đoạn. | BR-PROV-007, BR-PROV-008 | AC-PROV-005 |

### 5.4 Pricing
| Mã | User story (Là <vai trò>, tôi muốn <việc>, để <giá trị>) | Thoả BR | Tiêu chí nghiệm thu (mã AC của BRD) |
|---|---|---|---|
| FR-PROV-007 | Là operator, tôi muốn xem/ghi đè pricing model, để dashboard cost phản ánh đúng ngữ cảnh của tôi. | BR-PROV-009, BR-PROV-010 | AC-PROV-006, AC-PROV-007 |
| FR-PROV-008 | Là hệ thống, tôi muốn tính cost từ token usage theo pricing resolve, để báo cáo chi phí nhất quán. | BR-PROV-011 | AC-PROV-008 |

**Màn hình/biểu mẫu:** [CHÈN ẢNH: màn hình pricing override]
**Trường dữ liệu & quy tắc kiểm tra:** input/output/cached/reasoning/cache_creation (đơn vị $/1M tokens). Giá trị âm/không hợp lệ: `[cần xác nhận]`.

## 6. Yêu cầu phi chức năng
(Trỏ tới BRD mục 11) — bảo mật token/API key, tính đúng pricing, khả năng mở rộng fork-safe.

## 7. Phân quyền
| Vai trò | Quyền |
|---|---|
| Operator đã đăng nhập | CRUD provider connection, pricing override |
| API client | Đọc catalog `/v1/models` (theo cơ chế auth hiện hành) |

## 8. Tích hợp & phụ thuộc (khớp BRD mục 9)
- Phụ thuộc upstream provider OAuth/API.
- Cung cấp dữ liệu cho api-gateway-translation, combo-fallback-routing, usage-observability-sync.

## 9. Báo cáo / dữ liệu cần theo dõi
- Số connection active/error/rate-limited theo provider.
- Model có pricing thiếu/null: `[cần xác nhận]`.

## 10. Ngoài phạm vi & hạn chế đã biết
- Không có pricing sync realtime.
- Pricing có thể drift nếu không cập nhật thủ công.

## 11. Ma trận truy vết
| BR | FR | AC | UC |
|---|---|---|---|
| BR-PROV-001 | FR-PROV-001 | AC-PROV-001 | UC-PROV-01 |
| BR-PROV-002 | FR-PROV-001 | AC-PROV-001 | UC-PROV-01 |
| BR-PROV-003 | FR-PROV-002 | AC-PROV-002 | UC-PROV-01 |
| BR-PROV-004 | FR-PROV-003 | AC-PROV-003 | UC-PROV-01 |
| BR-PROV-005 | FR-PROV-004 | AC-PROV-003 | UC-PROV-01 |
| BR-PROV-006 | FR-PROV-005 | AC-PROV-004 | UC-PROV-01 |
| BR-PROV-007 | FR-PROV-006 | AC-PROV-005 | UC-PROV-02 |
| BR-PROV-008 | FR-PROV-006 | AC-PROV-005 | UC-PROV-02 |
| BR-PROV-009 | FR-PROV-007 | AC-PROV-006, AC-PROV-007 | UC-PROV-01 |
| BR-PROV-010 | FR-PROV-007 | AC-PROV-006 | UC-PROV-01 |
| BR-PROV-011 | FR-PROV-008 | AC-PROV-008 | UC-PROV-02 |
| BR-PROV-012 | FR-PROV-001 | AC-PROV-001 | UC-PROV-01 |
| BR-PROV-013 | FR-PROV-004 | AC-PROV-004 | UC-PROV-02 |

## 12. Câu hỏi mở
| # | Câu hỏi | Hỏi ai | Chặn FR nào |
|---|---|---|---|
| 1 | Có cần test connection bắt buộc trước khi lưu không? | Product | FR-PROV-003 |
| 2 | Chính sách mask/hiển thị secret là gì? | Security | FR-PROV-004 |

## 13. Lịch sử thay đổi
- 2026-12-14 — Bản đầu, bám BRD `docs/brd/provider-connection-registry.md`.
