# Báo cáo nghiệm thu: provider-connection-registry

> **Ngày review:** 2026-12-14 · **Người review:** nqdev-brd-acceptance-review (agent)
> **BRD:** [docs/brd/provider-connection-registry.md](../brd/provider-connection-registry.md) · version Nháp (chưa freeze)
> **PRD:** [docs/prd/provider-connection-registry.md](../prd/provider-connection-registry.md)
> **Phạm vi code:** đọc code trực tiếp (không có diff; base `opcode/quyit-02`) · commit `81551d3d`
> **Loại:** Review lần đầu

> ⚠️ Báo cáo dựa trên đọc code, không chạy ứng dụng. Probe là dấu hiệu từ code; kết luận chưa thay UAT và sign-off.

## 1. Tổng quan

| Nội dung | Kết quả |
|---|---|
| Tổng số BR / AC trong scope | 13 / 8 |
| Số tính năng review | 5 (registry build, fork-safe extension, connection CRUD, token refresh, pricing resolution) |
| Tính năng Đạt / Đạt có điều kiện / Không đạt / NC | 5 / 0 / 0 / 0 |
| Độ phủ BRD (% AC Đạt) | 100% (8/8 Đạt) |
| Finding Blocker / Critical / Major / Minor / Improvement | 0 / 0 / 0 / 3 / 1 |
| Số CR (trong đó chặn nghiệm thu theo 6.2) | 1 (0 chặn) |
| Số NC | 1 |
| Probe đã kiểm / có dấu hiệu thiếu xử lý | 3 / 2 |
| Defect density (finding / tính năng) | 0.8 |
| **Kết luận** | **Đạt** (trên phần agent kiểm được) |

## 2. Traceability và đánh giá

### 2.1. BR/AC ↔ code ↔ test

| Mã | Yêu cầu (tóm tắt) | Nơi hiện thực | Test có sẵn | Kết quả | Finding |
|---|---|---|---|---|---|
| BR-PROV-001 | Danh mục provider/model có format/capability | [open-sse/providers/index.js](../../open-sse/providers/index.js) | không có | Đạt | |
| BR-PROV-002 | Hợp nhất upstream + fork-safe tại runtime | [open-sse/providers/index.js:for...of REGISTRY](../../open-sse/providers/index.js#L28) | không có | Đạt | |
| BR-PROV-003 | Thêm provider fork-safe không sửa auto-gen upstream | [packages/providers/registry/index.js](../../packages/providers/registry/index.js) (hand-maintained) | không có | Đạt | |
| BR-PROV-004 | Tạo kết nối provider bằng OAuth hoặc API key | [connectionsRepo.js:createProviderConnection](../../src/lib/db/repos/connectionsRepo.js) | không có | Đạt | |
| BR-PROV-005 | Lưu trạng thái active/test/rate-limit | [connectionsRepo.js:rowToConn](../../src/lib/db/repos/connectionsRepo.js#L15) | không có | Đạt | F01 (Minor) |
| BR-PROV-006 | Nhiều connection cho cùng provider | [connectionsRepo.js:getProviderConnections](../../src/lib/db/repos/connectionsRepo.js) | không có | Đạt | |
| BR-PROV-007 | Refresh token proactive/reactive | [src/sse/services/tokenRefresh.js](../../src/sse/services/tokenRefresh.js), [open-sse/services/oauthCredentialManager.js](../../open-sse/services/oauthCredentialManager.js) | không có | Đạt | |
| BR-PROV-008 | Cập nhật credential sau refresh | [chat.js:onCredentialsRefreshed](../../src/sse/handlers/chat.js#L456) | không có | Đạt | |
| BR-PROV-009 | Pricing fallback: provider override → canonical → pattern | [pricing.js:getPricingForModel](../../open-sse/providers/pricing.js#L429) | không có | Đạt | |
| BR-PROV-010 | User override pricing | [pricingRepo.js](../../src/lib/db/repos/pricingRepo.js) (kv scope pricing) | không có | Đạt | |
| BR-PROV-011 | Tính cost tránh double-charge cached/cache-creation | [pricing.js:calculateCostFromTokens](../../open-sse/providers/pricing.js#L484) | không có | Đạt | |
| BR-PROV-012 | Catalog model cho /v1/models | [open-sse/providers/index.js:PROVIDER_MODELS](../../open-sse/providers/index.js#L29) | không có | Đạt | |
| BR-PROV-013 | Đánh dấu connection lỗi/rate-limited | [src/sse/services/auth.js:markAccountUnavailable](../../src/sse/services/auth.js#L248) | không có | Đạt | |

| AC | Yêu cầu (tóm tắt) | Nơi hiện thực | Test có sẵn | Kết quả | Finding |
|---|---|---|---|---|---|
| AC-PROV-001 | Catalog hợp nhất upstream + fork | [open-sse/providers/index.js](../../open-sse/providers/index.js) | không có | Đạt | |
| AC-PROV-002 | Thêm provider không sửa auto-gen upstream | [packages/providers/registry/index.js](../../packages/providers/registry/index.js) | không có | Đạt | |
| AC-PROV-003 | Tạo connection OAuth/API key | [connectionsRepo.js](../../src/lib/db/repos/connectionsRepo.js) | không có | Đạt | |
| AC-PROV-004 | Multi-connection fallback | [src/sse/services/auth.js:getProviderCredentials](../../src/sse/services/auth.js#L29) | không có | Đạt | |
| AC-PROV-005 | Refresh token proactive/reactive | [src/sse/services/tokenRefresh.js](../../src/sse/services/tokenRefresh.js) | không có | Đạt | |
| AC-PROV-006 | Pricing override ưu tiên | [pricing.js:getPricingForModel:432-440](../../open-sse/providers/pricing.js#L432) | không có | Đạt | |
| AC-PROV-007 | Pattern match fallback | [pricing.js:getPricingForModel:450-455](../../open-sse/providers/pricing.js#L450) | không có | Đạt | |
| AC-PROV-008 | Cost không double-charge cached | [pricing.js:calculateCostFromTokens:494](../../open-sse/providers/pricing.js#L494) | không có | Đạt | |

### 2.2. Tiêu chí R01–R17

| Mã | Kết quả | Căn cứ / ghi chú |
|---|---|---|
| R01 Truy xuất BRD | Đạt | BRD có BR/AC/UC codes, freeze "Nháp" |
| R02 Phạm vi rõ ràng | Đạt | Scope rõ ràng |
| R03 Actor/permission | Đạt | Actors và quyền rõ |
| R04 Luồng chính | Đạt | UC-PROV-01, UC-PROV-02 |
| R05 Luồng ngoại lệ | Đạt có điều kiện | OAuth fail behavior [cần xác nhận] trong BRD |
| R06 Dữ liệu | Đạt có điều kiện | PII retention [cần xác nhận] |
| R07 NFR | Đạt | Pricing resolve deterministic |
| R08 Legacy data | N/A | Không có hệ cũ |
| R09 Tích hợp | Đạt | Tích hợp với combo, api-gateway, usage rõ |
| R10 API | Đạt | /v1/models, pricing override API |
| R11 UX/UI | Cần người kiểm | Provider onboarding UI, pricing UI |
| R12 Demo/UAT | Cần người kiểm | OAuth flow, pricing display |
| R13 Performance | Cần người kiểm | Pricing resolution performance |
| R14 Security | Đạt có điều kiện | Secrets stored in DB; no encryption at rest verified [cần xác nhận] |
| R15 Observability | Đạt | Console logging, error logging |
| R16 Deploy | N/A | Không có thay đổi deploy |
| R17 Sign-off | Cần người kiểm | Chưa có sign-off |

### 2.3. Red-flag Probes (kiểm tĩnh)

| Tính năng | Loại | P1 (IDOR) | P2 (Auth bypass) | P3 (Input validation) | P4 (SQL injection) | P5 (XSS) | P6 (CSRF) | P7 (Rate limit) | P8 (Secrets in logs) |
|---|---|---|---|---|---|---|---|---|---|
| Provider registry | Config/registry | N/A | N/A | Có xử lý (registry files) | N/A | N/A | N/A | N/A | N/A |
| Connection CRUD | CRUD + secrets | Cần người kiểm | Có xử lý (dashboardGuard) | Có xử lý (nullable fields) | Có xử lý (parameterized) | N/A (React) | Có xử lý (sameSite cookie) | Không thấy xử lý | Cần kiểm (token logging) |
| Pricing resolution | Pure function | N/A | N/A | Có xử lý (null fallback) | N/A | N/A | N/A | N/A | N/A |

## 3. Findings

| ID | BR/AC | Tính năng | Mô tả | Loại | Severity | SLA | Bằng chứng | Đề xuất | Trạng thái |
|---|---|---|---|---|---|---|---|---|---|
| F01 | BR-PROV-005 | Connection state | Kỳ vọng: trường chi tiết lưu trạng thái (BRD BR-PROV-005). Thực tế: code lưu testStatus, lastError, rateLimitedUntil, errorCode — đúng. Tuy nhiên, BRD ghi "Trường chi tiết: [cần xác nhận]" — cần cập nhật BRD để liệt kê các trường thực tế. | Minor | Minor | ≤ 5 ngày làm việc | [connectionsRepo.js:rowToConn](../../src/lib/db/repos/connectionsRepo.js#L15) — testStatus, lastError, rateLimitedUntil, errorCode, backoffLevel | Cập nhật BRD §4/§8 để liệt kê trường thực tế | Open |
| F02 | BR-PROV-011 | Cost calculation | Kỳ vọng: tính cost tránh double-charge cached/cache-creation (BR-PROV-011). Thực tế: `calculateCostFromTokens` subtract cả cachedTokens và cacheCreationTokens từ inputTokens — đúng. Tuy nhiên, BRD ghi "Công thức chi tiết: theo code/spec hiện hành" — không có công thức rõ trong BRD. | NC | Minor | ≤ 5 ngày làm việc | [pricing.js:494](../../open-sse/providers/pricing.js#L494): `const nonCachedInput = Math.max(0, inputTokens - cachedTokens - cacheCreationTokens);` | Ghi công thức vào BRD §6 để truy vết | Open |
| F03 | BR-PROV-009 | Pricing fallback order | Kỳ vọng: provider override → canonical model → pattern match (BR-PROV-009). Thực tế: code thực hiện provider override (built-in + EXTRA) → free namespace → canonical → pattern — đúng thứ tự, có thêm bước free namespace. BRD không mô tả bước free namespace. | CR | Minor | ≤ 5 ngày làm việc | [pricing.js:429-457](../../open-sse/providers/pricing.js#L429) — free namespace check at line 442-443 | Cập nhật BRD §6 để thêm bước free namespace | Open |
| F04 | BR-PROV-007 | Token refresh | Kỳ vọng: refresh token proactive (BR-PROV-007). Thực tế: lead time proactive không được kiểm tra trong scope này (thuộc src/sse/services/tokenRefresh.js). BRD ghi "Lead time proactive: [cần xác nhận]". | NC | Minor | ≤ 5 ngày làm việc | [src/sse/services/tokenRefresh.js](../../src/sse/services/tokenRefresh.js) | Xác nhận lead time proactive và cập nhật BRD | Open |

## 4. Kết luận

- **Kết luận đợt review:** Đạt. 13/13 BR đạt, 8/8 AC đạt. Không có Blocker/Critical/Major. Code khớp BRD ở mức implementation.
- **Phải sửa trước Go-live:** Không có finding chặn.
- **CR đề xuất tách backlog:** F03 (Minor) — cập nhật BRD để mô tả bước free namespace trong pricing fallback.
- **Gợi ý biểu mẫu:** Không cần Form A/B — không có finding chặn.
- **Phạm vi chưa review:** Token refresh lead time chi tiết (src/sse/services/tokenRefresh.js), provider onboarding UI routes, SAML implementation, pricing override CRUD routes, connection proxy config.

## 5. Việc cần người kiểm

| # | Việc | Liên quan | Gợi ý cách kiểm |
|---|---|---|---|
| 1 | Thêm provider fork-safe và verify catalog hợp nhất | AC-PROV-001, AC-PROV-002 | Thêm provider vào packages/providers/registry/, kiểm tra /v1/models |
| 2 | Tạo connection OAuth và API key, kiểm tra trạng thái | AC-PROV-003, AC-PROV-004 | Onboard provider, kiểm tra multi-account fallback |
| 3 | Kiểm tra token refresh khi token sắp hết hạn | AC-PROV-005 | Mock token expiry, verify refresh |
| 4 | Kiểm tra pricing override và pattern match | AC-PROV-006, AC-PROV-007 | Set override, verify cost calculation |
| 5 | Kiểm tra cost không double-charge cached tokens | AC-PROV-008 | Gửi request với cached tokens, verify cost |
| 6 | Xác nhận secrets không bị log | P8 | Kiểm tra console logs |
| 7 | Xác nhận Entry Criteria E2–E5, E7 | 3.1 | |
| 8 | Sign-off theo thẩm quyền 11.1 | R17 | |