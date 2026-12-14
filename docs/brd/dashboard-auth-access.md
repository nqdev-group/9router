# BRD — dashboard-auth-access: Dashboard Auth & Access Control

> **Dành cho:** Owner module dashboard-auth-access, người duyệt nghiệp vụ/sản phẩm, dev các module provider-connection-registry và usage-observability-sync.
> **Đọc để:** biết module dashboard-auth-access phải làm gì, đúng thế nào là đúng, và phạm vi từng giai đoạn.
> **Nên đọc trước:** `docs/specs/Technical-Spec-Auth-Session-Security.md`, `docs/guide/08-auth-security.md`, `docs/Business-Document.md` §4.
> **Cập nhật:** 2026-12-14 · **Trạng thái:** Nháp
> **Nguồn:** `docs/specs/Technical-Spec-Auth-Session-Security.md` (v1.0, 2026-09-08); `docs/guide/08-auth-security.md`; `docs/Business-Document.md` §4. Giả định (không có người duyệt nghiệp vụ trong phiên): module gộp xác thực dashboard + kiểm soát truy cập API key cho `/v1/*` + phân loại bảo vệ route; OIDC/SAML là tùy chọn đã triển khai.

## 1. Phạm vi

| | |
|---|---|
| **Trong phạm vi** | Đăng nhập/đăng xuất dashboard bằng password + JWT cookie; OIDC/SAML tùy chọn; tạo/validate API key cho `/v1/*`; middleware bảo vệ route theo danh sách public/protected/always-protected/local-only; yêu cầu `REQUIRE_API_KEY` cho LLM API; deny-by-default cho `/api/*` không liệt kê. |
| **Ngoài phạm vi** | OAuth token của provider upstream (module provider-connection-registry); logic nghiệp vụ combo/routing; mã hóa dữ liệu at-rest ngoài cơ chế hiện có `[cần xác nhận]`. |
| **Giai đoạn** | Đã triển khai (nguồn spec: Implemented). Hardening chưa triển khai: `[cần xác nhận]`. |

## 2. Thuật ngữ

| Thuật ngữ | Nghĩa trong hệ mới |
|---|---|
| Dashboard session | Phiên đăng nhập dashboard dựa trên JWT cookie (nguồn: auth spec §1). |
| API key 9Router | Khóa `sk_9router_...` dùng để client gọi `/v1/*` (khác credential provider upstream) (nguồn: auth spec §1, §5). |
| Always-protected | Đường dẫn luôn yêu cầu auth ngay cả khi `requireLogin=false` (nguồn: auth spec §3). |
| Local-only | Đường dẫn chỉ cho phép loopback + auth hoặc CLI token (nguồn: auth spec §3). |

## 3. Tác nhân

| Tác nhân | Là ai | Làm gì với module này |
|---|---|---|
| Operator | Người vận hành dashboard | Đăng nhập, quản lý key/settings. |
| API client | Tool/SDK gọi `/v1/*` | Gửi Bearer/x-api-key khi được yêu cầu. |
| CLI process | 9Router CLI local | Dùng CLI token/local bypass theo rule. |
| Hệ thống middleware | `dashboardGuard.js` | Quyết định cho phép/chặn request. |

## 4. Yêu cầu nghiệp vụ

| Mã | Yêu cầu | Nguồn | Giai đoạn | Ghi chú |
|---|---|---|---|---|
| BR-AUTH-001 | Mọi request phải đi qua một điểm kiểm soát truy cập tập trung trước khi vào route handler. | Auth spec §1, §5 Component 1 | Đã triển khai |  |
| BR-AUTH-002 | Hệ thống phải cho phép đăng nhập dashboard bằng password và cấp JWT session cookie khi hợp lệ. | Auth spec §5 Component 2,3; guide 08 | Đã triển khai |  |
| BR-AUTH-003 | Mật khẩu dashboard phải được xác minh bằng cơ chế hash an toàn (bcrypt) hoặc fallback mật khẩu khởi tạo theo cấu hình hiện hành. | Auth spec §5 Component 2,3 | Đã triển khai | `INITIAL_PASSWORD` mặc định phải đổi ở production (nguồn spec). |
| BR-AUTH-004 | Hệ thống phải hỗ trợ đăng xuất và kiểm tra trạng thái đăng nhập. | Guide 08, Auth spec §6 | Đã triển khai |  |
| BR-AUTH-005 | Hệ thống phải từ chối request tới `/api/*` không nằm trong danh sách public được phép nếu không có JWT/CLI token hợp lệ (deny-by-default). | Auth spec §3 Goal 1, §5 | Đã triển khai |  |
| BR-AUTH-006 | Các route `ALWAYS_PROTECTED` phải yêu cầu auth ngay cả khi `requireLogin=false`. | Auth spec §3 Goal 3, §5 | Đã triển khai |  |
| BR-AUTH-007 | Các route `LOCAL_ONLY_PATHS` phải chỉ cho phép truy cập local-loopback có auth hoặc CLI token. | Auth spec §5, guide 08 | Đã triển khai |  |
| BR-AUTH-008 | `/v1/*` và `/v1beta/*` phải được tách khỏi auth JWT dashboard và dùng cơ chế kiểm tra key riêng khi được cấu hình. | Auth spec §3 Goal 2, §5 | Đã triển khai |  |
| BR-AUTH-009 | Khi `REQUIRE_API_KEY=true`, mọi request `/v1/*` phải có API key hợp lệ (Bearer hoặc `x-api-key`). | Auth spec §5 Component 4; guide 08 | Đã triển khai |  |
| BR-AUTH-010 | Hệ thống phải cho phép operator tạo API key và lưu metadata key để xác thực về sau. | Auth spec §5 Component 4, §6 | Đã triển khai |  |
| BR-AUTH-011 | Hệ thống phải hỗ trợ OIDC/SAML như phương thức đăng nhập dashboard tùy chọn. | Auth spec §5 Component 5 | Đã triển khai | Chi tiết cấu hình: `[cần xác nhận]`. |
| BR-AUTH-012 | Đăng nhập dashboard qua tunnel phải bị chặn khi `tunnelDashboardAccess` bị tắt. | Auth spec §5 Component 2, §8 | Đã triển khai |  |

## 5. Luồng sử dụng

### UC-AUTH-01 — Đăng nhập dashboard
- **Tác nhân:** Operator.
- **Điều kiện trước:** Dashboard đang chạy; password đã cấu hình hoặc dùng mật khẩu khởi tạo.
- **Luồng chính:** 1. Operator gửi password. 2. Hệ thống xác minh. 3. Hệ thống cấp JWT cookie/session. 4. Operator truy cập route protected.
- **Ngoại lệ:** Sai password → từ chối. Tunnel access bị tắt → từ chối login qua tunnel.
- **Kết quả:** Operator đăng nhập thành công hoặc bị từ chối.
- **Thoả BR:** BR-AUTH-001, BR-AUTH-002, BR-AUTH-003, BR-AUTH-012.

### UC-AUTH-02 — Gọi `/v1/*` với API key
- **Tác nhân:** API client.
- **Điều kiện trước:** `REQUIRE_API_KEY=true`; key đã được tạo.
- **Luồng chính:** 1. Client gửi request với Bearer/x-api-key. 2. Hệ thống xác thực key. 3. Request được xử lý.
- **Ngoại lệ:** Thiếu/sai key → 401/không cho truy cập `[cần xác nhận mã lỗi chuẩn]`.
- **Kết quả:** Request hợp lệ được xử lý.
- **Thoả BR:** BR-AUTH-008, BR-AUTH-009, BR-AUTH-010.

## 6. Quy tắc nghiệp vụ
- Deny-by-default cho `/api/*` không public (nguồn: auth spec §3).
- `ALWAYS_PROTECTED` không bị tắt bởi `requireLogin=false` (nguồn: auth spec §3).
- `/v1/*` dùng cơ chế key riêng, không dùng JWT dashboard (nguồn: auth spec §3).
- Secret mặc định (`INITIAL_PASSWORD`, `API_KEY_SECRET`, `MACHINE_ID_SALT`, `JWT_SECRET` file auto-gen) phải được quản trị an toàn khi triển khai production (nguồn: auth spec §5, §8).

## 7. Tiêu chí nghiệm thu

| Mã | Cho (Given) | Khi (When) | Thì (Then) | Thoả BR |
|---|---|---|---|---|
| AC-AUTH-001 | Password đúng | Operator đăng nhập | Hệ thống trả session hợp lệ và cho truy cập dashboard protected | BR-AUTH-002, BR-AUTH-003 |
| AC-AUTH-002 | Password sai | Operator đăng nhập | Hệ thống từ chối đăng nhập | BR-AUTH-002 |
| AC-AUTH-003 | Request tới `/api/*` không nằm trong public list và không có auth hợp lệ | Client gọi endpoint | Hệ thống từ chối theo deny-by-default | BR-AUTH-001, BR-AUTH-005 |
| AC-AUTH-004 | `requireLogin=false` và endpoint thuộc ALWAYS_PROTECTED | Client gọi endpoint | Hệ thống vẫn yêu cầu auth | BR-AUTH-006 |
| AC-AUTH-005 | Endpoint thuộc LOCAL_ONLY_PATHS và request từ non-loopback | Client gọi endpoint | Hệ thống từ chối | BR-AUTH-007 |
| AC-AUTH-006 | `REQUIRE_API_KEY=true` và request `/v1/*` thiếu key | API client gọi endpoint | Hệ thống từ chối request | BR-AUTH-008, BR-AUTH-009 |
| AC-AUTH-007 | API key hợp lệ | API client gọi `/v1/*` | Hệ thống chấp nhận auth key | BR-AUTH-009, BR-AUTH-010 |
| AC-AUTH-008 | `tunnelDashboardAccess` tắt | Người dùng đăng nhập qua tunnel | Hệ thống từ chối login | BR-AUTH-012 |

## 8. Dữ liệu

| Thực thể | Trường chính | Chứa PII? | Giữ bao lâu | Ghi chú |
|---|---|---|---|---|
| Dashboard auth setting | password_hash, requireLogin, tunnelDashboardAccess, OIDC/SAML config | Có thể | `[cần xác nhận]` | Dữ liệu nhạy cảm. |
| JWT session | token/cookie, expiry | Có thể | Theo thời hạn session `[cần xác nhận]` |  |
| API key | name, key hash/value, machineId, isActive | Có thể | `[cần xác nhận]` | Secret. |

## 9. Tích hợp với module khác

| Hướng | Module | Hợp đồng / sự kiện | Dùng để | Trạng thái |
|---|---|---|---|---|
| Cung cấp | Tất cả module dashboard/API | Middleware guard | Bảo vệ truy cập | Đã có |
| Cung cấp | combo-fallback-routing/api-gateway-translation | Kiểm tra key `/v1/*` | Cho phép gọi API LLM | Đã có |

## 10. Đối chiếu hệ cũ

| Hành vi của hệ cũ | Nguồn | Hệ mới | Căn cứ |
|---|---|---|---|
| Không có hệ cũ được mô tả | Auth spec/guide | Không áp dụng | Không áp dụng. |

## 11. Yêu cầu phi chức năng

| Hạng mục | Yêu cầu | Nguồn |
|---|---|---|
| Bảo mật | Không dùng secret mặc định ở production; auth deny-by-default. | Auth spec §5, §8 |
| Bảo mật | Chưa có rate-limit brute-force login (khoảng trống đã biết). | Auth spec §4, §11 |
| Phân tách quyền | Dashboard JWT và API key `/v1/*` là hai cơ chế tách biệt. | Auth spec §1, §3 |
| Khả dụng | Local-only endpoints phải không bị lộ qua non-loopback. | Auth spec §5 |

## 12. Câu hỏi mở

| # | Câu hỏi | Hỏi ai | Chặn BR nào | Trạng thái / Quyết định |
|---|---|---|---|---|
| 1 | Có bắt buộc đổi secret mặc định khi bind non-localhost? | Security/Ops | BR-AUTH-003, BR-AUTH-010 | **Đã chốt:** Bắt buộc. |
| 2 | Có thêm rate-limit/lockout cho login? | Security | BR-AUTH-002 | **Đã chốt:** Có, thêm rate-limit. |
| 3 | API key có cần scope/role? | Product/Security | BR-AUTH-009, BR-AUTH-010 | **Đã chốt:** Không cần (một key = full access). |

## 13. Lịch sử thay đổi

- 2026-12-14 — Bản đầu, tạo từ `docs/specs/Technical-Spec-Auth-Session-Security.md`, `docs/guide/08-auth-security.md`, `docs/Business-Document.md`.
- 2026-12-14 — Cập nhật: chốt 3 câu hỏi mở (bắt buộc đổi secret khi bind non-localhost, thêm rate-limit/lockout login, API key không cần scope).
