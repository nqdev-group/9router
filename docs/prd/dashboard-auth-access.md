# PRD — dashboard-auth-access: Dashboard Auth & Access Control

> **Cập nhật:** 2026-12-14 · **Trạng thái:** Nháp
> **BRD liên kết:** [docs/brd/dashboard-auth-access.md](../brd/dashboard-auth-access.md)

## 1. Tổng quan sản phẩm
Module bảo vệ dashboard và API của 9Router bằng xác thực tập trung: đăng nhập dashboard (password/JWT, OIDC/SAML tùy chọn) và API key cho bề mặt `/v1/*`. Mục tiêu: chỉ operator được quản trị, client LLM chỉ truy cập đúng cơ chế được phép.

## 2. Persona & vai trò người dùng
| Persona | Mục tiêu | Ngữ cảnh |
|---|---|---|
| Operator | Đăng nhập và quản trị an toàn | Dashboard web |
| API client | Gọi `/v1/*` bằng API key | CLI/SDK |
| Admin bảo mật | Giảm rủi ro lộ endpoint/secret | Triển khai VPS/tunnel |

## 3. Phạm vi sản phẩm (khớp BRD mục 1)
- Trong phạm vi: login/logout/status, JWT cookie, OIDC/SAML, API key CRUD/validate, route guard matrix.
- Ngoài phạm vi: provider OAuth upstream.

## 4. Luồng chính
(Trỏ tới UC-AUTH-01, UC-AUTH-02 của BRD)

[CHÈN SƠ ĐỒ: login + API key auth — loại: sequence]

## 5. User story & yêu cầu chức năng

### 5.1 Dashboard session
| Mã | User story (Là <vai trò>, tôi muốn <việc>, để <giá trị>) | Thoả BR | Tiêu chí nghiệm thu (mã AC của BRD) |
|---|---|---|---|
| FR-AUTH-001 | Là operator, tôi muốn đăng nhập bằng password để vào dashboard. | BR-AUTH-002, BR-AUTH-003 | AC-AUTH-001, AC-AUTH-002 |
| FR-AUTH-002 | Là operator, tôi muốn đăng xuất/kiểm tra trạng thái phiên. | BR-AUTH-004 | `[cần xác nhận]` |
| FR-AUTH-003 | Là admin, tôi muốn đăng nhập OIDC/SAML tùy chọn. | BR-AUTH-011 | `[cần xác nhận]` |

**Màn hình/biểu mẫu:** [CHÈN ẢNH: màn hình Login]
**Trường dữ liệu & quy tắc kiểm tra:** password bắt buộc; JWT cookie httpOnly; tunnel login bị chặn khi cấu hình tắt.
**Ngoại lệ & thông báo lỗi:** Sai password; tunnel bị chặn.

### 5.2 Route guard
| Mã | User story (Là <vai trò>, tôi muốn <việc>, để <giá trị>) | Thoả BR | Tiêu chí nghiệm thu (mã AC của BRD) |
|---|---|---|---|
| FR-AUTH-004 | Là hệ thống, tôi muốn chặn mặc định các `/api/*` không public khi chưa auth. | BR-AUTH-001, BR-AUTH-005 | AC-AUTH-003 |
| FR-AUTH-005 | Là admin, tôi muốn route nhạy cảm luôn được bảo vệ/local-only. | BR-AUTH-006, BR-AUTH-007, BR-AUTH-012 | AC-AUTH-004, AC-AUTH-005, AC-AUTH-008 |

### 5.3 API key cho `/v1/*`
| Mã | User story (Là <vai trò>, tôi muốn <việc>, để <giá trị>) | Thoả BR | Tiêu chí nghiệm thu (mã AC của BRD) |
|---|---|---|---|
| FR-AUTH-006 | Là operator, tôi muốn tạo API key cho client LLM. | BR-AUTH-010 | AC-AUTH-007 |
| FR-AUTH-007 | Là hệ thống, tôi muốn bắt buộc key hợp lệ cho `/v1/*` khi `REQUIRE_API_KEY=true`. | BR-AUTH-008, BR-AUTH-009 | AC-AUTH-006, AC-AUTH-007 |

**Màn hình/biểu mẫu:** [CHÈN ẢNH: màn hình API Keys]
**Trường dữ liệu & quy tắc kiểm tra:** name, machineId; key format `sk_9router_...`; header Bearer/x-api-key.
**Ngoại lệ & thông báo lỗi:** Thiếu/sai key.

## 6. Yêu cầu phi chức năng
(Trỏ tới BRD mục 11) — deny-by-default, secret không dùng mặc định production, local-only cho route nhạy cảm.

## 7. Phân quyền
| Vai trò | Quyền |
|---|---|
| Operator đã auth | Quản lý keys/settings/providers/combos |
| API client có key hợp lệ | Gọi `/v1/*` |

## 8. Tích hợp & phụ thuộc (khớp BRD mục 9)
- Bảo vệ tất cả module dashboard/API.
- Phối hợp api-gateway-translation/combo-fallback-routing cho auth `/v1/*`.

## 9. Báo cáo / dữ liệu cần theo dõi
- Số lần login thất bại `[cần xác nhận: chưa có metric]`.

## 10. Ngoài phạm vi & hạn chế đã biết
- Chưa có brute-force lockout.
- API key chưa có scope.

## 11. Ma trận truy vết
| BR | FR | AC | UC |
|---|---|---|---|
| BR-AUTH-001 | FR-AUTH-004 | AC-AUTH-003 | UC-AUTH-01 |
| BR-AUTH-002 | FR-AUTH-001 | AC-AUTH-001, AC-AUTH-002 | UC-AUTH-01 |
| BR-AUTH-003 | FR-AUTH-001 | AC-AUTH-001 | UC-AUTH-01 |
| BR-AUTH-004 | FR-AUTH-002 | `[cần xác nhận]` | UC-AUTH-01 |
| BR-AUTH-005 | FR-AUTH-004 | AC-AUTH-003 | UC-AUTH-01 |
| BR-AUTH-006 | FR-AUTH-005 | AC-AUTH-004 | UC-AUTH-01 |
| BR-AUTH-007 | FR-AUTH-005 | AC-AUTH-005 | UC-AUTH-01 |
| BR-AUTH-008 | FR-AUTH-007 | AC-AUTH-006 | UC-AUTH-02 |
| BR-AUTH-009 | FR-AUTH-007 | AC-AUTH-006, AC-AUTH-007 | UC-AUTH-02 |
| BR-AUTH-010 | FR-AUTH-006 | AC-AUTH-007 | UC-AUTH-02 |
| BR-AUTH-011 | FR-AUTH-003 | `[cần xác nhận]` | UC-AUTH-01 |
| BR-AUTH-012 | FR-AUTH-005 | AC-AUTH-008 | UC-AUTH-01 |

## 12. Câu hỏi mở
| # | Câu hỏi | Hỏi ai | Chặn FR nào |
|---|---|---|---|
| 1 | Có cần rate-limit login không? | Security | FR-AUTH-001 |

## 13. Lịch sử thay đổi
- 2026-12-14 — Bản đầu, bám BRD `docs/brd/dashboard-auth-access.md`.
