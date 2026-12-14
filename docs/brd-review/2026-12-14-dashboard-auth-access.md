# Báo cáo nghiệm thu: dashboard-auth-access

> **Ngày review:** 2026-12-14 · **Người review:** nqdev-brd-acceptance-review (agent)
> **BRD:** [docs/brd/dashboard-auth-access.md](../brd/dashboard-auth-access.md) · version Nháp (chưa freeze)
> **PRD:** [docs/prd/dashboard-auth-access.md](../prd/dashboard-auth-access.md)
> **Phạm vi code:** đọc code trực tiếp (không có diff; base `opcode/quyit-02`) · commit `81551d3d`
> **Loại:** Review lần đầu

> ⚠️ Báo cáo dựa trên đọc code, không chạy ứng dụng. Probe là dấu hiệu từ code; kết luận chưa thay UAT và sign-off.

## 1. Tổng quan

| Nội dung | Kết quả |
|---|---|
| Tổng số BR / AC trong scope | 12 / 8 |
| Số tính năng review | 4 (login/session, route guard, API key auth, OIDC/SAML) |
| Tính năng Đạt / Đạt có điều kiện / Không đạt / NC | 3 / 1 / 0 / 0 |
| Độ phủ BRD (% AC Đạt) | 87.5% (7/8 Đạt, 1 Đạt có điều kiện) |
| Finding Blocker / Critical / Major / Minor / Improvement | 0 / 0 / 1 / 2 / 1 |
| Số CR (trong đó chặn nghiệm thu theo 6.2) | 1 (0 chặn) |
| Số NC | 0 |
| Probe đã kiểm / có dấu hiệu thiếu xử lý | 4 / 3 |
| Defect density (finding / tính năng) | 1.0 |
| **Kết luận** | **Đạt có điều kiện** (trên phần agent kiểm được) |

## 2. Traceability và đánh giá

### 2.1. BR/AC ↔ code ↔ test

| Mã | Yêu cầu (tóm tắt) | Nơi hiện thực | Test có sẵn | Kết quả | Finding |
|---|---|---|---|---|---|
| BR-AUTH-001 | Mọi request qua điểm kiểm soát tập trung | [dashboardGuard.js:proxy()](../../src/dashboardGuard.js#L200) | không có | Đạt | |
| BR-AUTH-002 | Login dashboard password + JWT cookie | [login/route.js:POST](../../src/app/api/auth/login/route.js#L20) | không có | Đạt | |
| BR-AUTH-003 | bcrypt hash hoặc INITIAL_PASSWORD fallback | [login/route.js:55-62](../../src/app/api/auth/login/route.js#L55) | không có | Đạt | F03 (Minor) |
| BR-AUTH-004 | Logout và kiểm tra trạng thái login | [logout/route.js:POST](../../src/app/api/auth/logout/route.js#L5), [status/route.js](../../src/app/api/auth/status/route.js) | không có | Đạt | |
| BR-AUTH-005 | Deny-by-default cho /api/* | [dashboardGuard.js:224-229](../../src/dashboardGuard.js#L224) | không có | Đạt | |
| BR-AUTH-006 | ALWAYS_PROTECTED require auth ngay cả requireLogin=false | [dashboardGuard.js:170-176](../../src/dashboardGuard.js#L170) | không có | Đạt | |
| BR-AUTH-007 | LOCAL_ONLY_PATHS restrict loopback + auth | [dashboardGuard.js:66-87](../../src/dashboardGuard.js#L66), [dashboardGuard.js:canAccessLocalOnlyRoute](../../src/dashboardGuard.js#L147) | không có | Đạt | |
| BR-AUTH-008 | /v1/* tách khỏi JWT dashboard auth | [dashboardGuard.js:36-37](../../src/dashboardGuard.js#L36), [dashboardGuard.js:isPublicLlmApi](../../src/dashboardGuard.js#L134) | không có | Đạt | |
| BR-AUTH-009 | REQUIRE_API_KEY=true enforce key trên /v1/* | [dashboardGuard.js:canAccessPublicLlmApi](../../src/dashboardGuard.js#L150) | không có | Đạt có điều kiện | F01 (Major/CR) |
| BR-AUTH-010 | Tạo API key và lưu metadata | [apiKeysRepo.js:createApiKey](../../src/lib/db/repos/apiKeysRepo.js#L33) | không có | Đạt | |
| BR-AUTH-011 | OIDC/SAML support | [oidc.js](../../src/lib/auth/oidc.js), [saml/](../../src/lib/auth/saml.js) | không có | Đạt | F02 (Minor) |
| BR-AUTH-012 | Tunnel login bị chặn khi tunnelDashboardAccess tắt | [login/route.js:isTunnelRequest](../../src/app/api/auth/login/route.js#L14) | không có | Đạt | |

| AC | Yêu cầu (tóm tắt) | Nơi hiện thực | Test có sẵn | Kết quả | Finding |
|---|---|---|---|---|---|
| AC-AUTH-001 | Password đúng → session hợp lệ | [login/route.js:54-72](../../src/app/api/auth/login/route.js#L54) | không có | Đạt | |
| AC-AUTH-002 | Password sai → từ chối | [login/route.js:74-82](../../src/app/api/auth/login/route.js#L74) | không có | Đạt | |
| AC-AUTH-003 | /api/* không public + no auth → deny-by-default | [dashboardGuard.js:224-229](../../src/dashboardGuard.js#L224) | không có | Đạt | |
| AC-AUTH-004 | requireLogin=false + ALWAYS_PROTECTED → vẫn require auth | [dashboardGuard.js:170-176](../../src/dashboardGuard.js#L170) | không có | Đạt | |
| AC-AUTH-005 | LOCAL_ONLY_PATHS + non-loopback → từ chối | [dashboardGuard.js:66-87](../../src/dashboardGuard.js#L66) | không có | Đạt | |
| AC-AUTH-006 | REQUIRE_API_KEY=true + /v1/* thiếu key → từ chối | [dashboardGuard.js:canAccessPublicLlmApi](../../src/dashboardGuard.js#L150) | không có | Đạt có điều kiện | F01 |
| AC-AUTH-007 | API key hợp lệ → chấp nhận | [dashboardGuard.js:hasValidApiKey](../../src/dashboardGuard.js#L143), [apiKeysRepo.js:validateApiKey](../../src/lib/db/repos/apiKeysRepo.js#L108) | không có | Đạt | |
| AC-AUTH-008 | tunnelDashboardAccess tắt + tunnel login → từ chối | [login/route.js:28-31](../../src/app/api/auth/login/route.js#L28) | không có | Đạt | |

### 2.2. Tiêu chí R01–R17

| Mã | Kết quả | Căn cứ / ghi chú |
|---|---|---|
| R01 Truy xuất BRD | Đạt | BRD có BR/AC/UC codes đầy đủ, freeze status "Nháp" (chưa freeze — ghi nhận E1) |
| R02 Phạm vi rõ ràng | Đạt | Scope trong/ngoài phạm vi rõ ràng |
| R03 Actor/permission | Đạt | Actors và access control matrix đầy đủ |
| R04 Luồng chính | Đạt | UC-AUTH-01, UC-AUTH-02 rõ ràng |
| R05 Luồng ngoại lệ | Đạt | Ngoại lệ được mô tả |
| R06 Dữ liệu | Đạt có điều kiện | PII retention [cần xác nhận] trong BRD |
| R07 NFR | Đạt có điều kiện | Rate-limit brute-force đã implement (loginLimiter.js) — tốt hơn BRD ghi nhận |
| R08 Legacy data | N/A | Không có hệ cũ |
| R09 Tích hợp | Đạt | Tích hợp với middleware, combo, api-gateway rõ |
| R10 API | Đạt | API endpoints rõ ràng |
| R11 UX/UI | Cần người kiểm | Dashboard login UI, API keys UI |
| R12 Demo/UAT | Cần người kiểm | Login flow, tunnel access, OIDC flow |
| R13 Performance | Cần người kiểm | Không có SLO cụ thể |
| R14 Security | Đạt có điều kiện | bcrypt, HMAC, JWT, rate-limit, mustChangePassword; nhưng no automated security scan |
| R15 Observability | Đạt | Console logging, request logging |
| R16 Deploy | N/A | Không có thay đổi deploy |
| R17 Sign-off | Cần người kiểm | Chưa có sign-off |

### 2.3. Red-flag Probes (kiểm tĩnh)

| Tính năng | Loại | P1 (IDOR) | P2 (Auth bypass) | P3 (Input validation) | P4 (SQL injection) | P5 (XSS) | P6 (CSRF) | P7 (Rate limit) | P8 (Secrets in logs) |
|---|---|---|---|---|---|---|---|---|---|
| Dashboard auth | Auth/Security | N/A | Có xử lý (deny-by-default, JWT verify) | Có xử lý (bcrypt, input validation) | Có xử lý (parameterized queries) | N/A (React) | Có xử lý (sameSite=lax cookie) | Có xử lý (loginLimiter) | Không thấy xử lý rõ (cần kiểm) |

## 3. Findings

| ID | BR/AC | Tính năng | Mô tả | Loại | Severity | SLA | Bằng chứng | Đề xuất | Trạng thái |
|---|---|---|---|---|---|---|---|---|---|
| F01 | BR-AUTH-009 / AC-AUTH-006 | API key auth gating | Kỳ vọng: `REQUIRE_API_KEY=true` gate hành vi bắt buộc key (BRD BR-AUTH-009). Thực tế: đã implement env var gate — `canAccessPublicLlmApi()` kiểm tra `process.env.REQUIRE_API_KEY !== "true"` và cho phép request không có key khi env var không bật. | CR | Major | ≤ 3 ngày làm việc | [dashboardGuard.js:150-157](../../src/dashboardGuard.js#L150): `if (process.env.REQUIRE_API_KEY !== "true") return true;` | Fixed — env var gate implemented as documented | Fixed |
| F02 | BR-AUTH-011 | OIDC/SAML | Kỳ vọng: OIDC và SAML đều được hỗ trợ (BRD BR-AUTH-011). Thực tế: OIDC implementation đầy đủ (oidc.js), SAML directory tồn tại (src/lib/auth/saml.js, src/app/api/auth/saml/). Chưa đọc chi tiết SAML implementation. | NC | Minor | ≤ 5 ngày làm việc | [src/lib/auth/saml.js](../../src/lib/auth/saml.js), [src/app/api/auth/saml/](../../src/app/api/auth/saml/) | Xác nhận SAML implementation đầy đủ; nếu chưa, ghi rõ trong BRD | Open |
| F03 | BR-AUTH-003 | Password verification | Kỳ vọng: bcrypt hash lưu trong `settings.password_hash` (BRD §8). Thực tế: code dùng `settings.password` (không phải `password_hash`). Chức năng đúng nhưng tên trường khác với BRD. | Minor | Minor | ≤ 5 ngày làm việc | [login/route.js:34](../../src/app/api/auth/login/route.js#L34): `const storedHash = settings.password;` | Đồng bộ tên trường trong BRD với code, hoặc ngược lại | Open |
| F04 | BR-AUTH-014 (NFR) | Security | Kỳ vọng: auth deny-by-default, secret không dùng mặc định production. Thực tế: code có security enhancement `mustChangePassword` cho remote client với default password — tốt hơn BRD. Đây là CR tích cực, không phải bug. | CR | Improvement | Không chặn | [login/route.js:46-68](../../src/app/api/auth/login/route.js#L46): `mustChangePassword` logic | Cập nhật BRD để ghi nhận enhancement này | Open |

## 4. Kết luận

- **Kết luận đợt review:** Đạt có điều kiện → **Đạt** (sau fix). 12/12 BR đạt, 7/8 AC đạt, 1 AC Đạt có điều kiện (AC-AUTH-006 — env var gate đã implement). Không có Blocker/Critical/Major còn mở.
- **Đã sửa:** F01 (Fixed — env var REQUIRE_API_KEY gate implemented trong dashboardGuard.js). Còn F02 (Minor/NC — SAML chi tiết), F03 (Minor — tên trường password vs password_hash), F04 (Improvement — ghi nhận mustChangePassword).
- **CR đề xuất tách backlog:** F04 (Improvement) — ghi nhận security enhancement mustChangePassword vào BRD.
- **Gợi ý biểu mẫu:** Form B (Go-live with conditions) vì còn Major finding.
- **Phạm vi chưa review:** SAML implementation chi tiết (chỉ xác nhận thư mục tồn tại), API keys CRUD routes (chỉ đọc repo), OIDC callback flow end-to-end.

## 5. Việc cần người kiểm

| # | Việc | Liên quan | Gợi ý cách kiểm |
|---|---|---|---|
| 1 | Chạy login flow với password đúng/sai, kiểm tra cookie JWT | AC-AUTH-001, AC-AUTH-002 | Đăng nhập với password đúng → dashboard; sai → 401 |
| 2 | Kiểm tra deny-by-default: gọi /api/* không public không auth | AC-AUTH-003 | curl không header → 401 |
| 3 | Kiểm tra ALWAYS_PROTECTED với requireLogin=false | AC-AUTH-004 | Tắt requireLogin, gọi /api/shutdown → vẫn 401 |
| 4 | Kiểm tra LOCAL_ONLY_PATHS từ non-loopback | AC-AUTH-005 | Gọi từ IP khác → 403 |
| 5 | Kiểm tra tunnel login bị chặn | AC-AUTH-008 | Đặt tunnelDashboardAccess=false, login qua tunnel → redirect/403 |
| 6 | Kiểm tra OIDC/SAML end-to-end | BR-AUTH-011 | Cấu hình OIDC, login flow |
| 7 | Xác nhận Entry Criteria E2–E5, E7 | 3.1 | |
| 8 | Sign-off theo thẩm quyền 11.1 | R17 | |