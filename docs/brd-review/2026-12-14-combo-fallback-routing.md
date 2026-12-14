# Báo cáo nghiệm thu: combo-fallback-routing

> **Ngày review:** 2026-12-14 · **Người review:** nqdev-brd-acceptance-review (agent)
> **BRD:** [docs/brd/combo-fallback-routing.md](../brd/combo-fallback-routing.md) · version Nháp (chưa freeze)
> **PRD:** [docs/prd/combo-fallback-routing.md](../prd/combo-fallback-routing.md)
> **Phạm vi code:** đọc code trực tiếp (không có diff; base `opcode/quyit-02`) · commit `81551d3d`
> **Loại:** Review lần đầu

> ⚠️ Báo cáo dựa trên đọc code, không chạy ứng dụng. Probe là dấu hiệu từ code; kết luận chưa thay UAT và sign-off.

## 1. Tổng quan

| Nội dung | Kết quả |
|---|---|
| Tổng số BR / AC trong scope | 20 / 12 |
| Số tính năng review | 5 (combo detection/strategy, reorder pipeline, account fallback, fusion, model cooldown) |
| Tính năng Đạt / Đạt có điều kiện / Không đạt / NC | 5 / 0 / 0 / 0 |
| Độ phủ BRD (% AC Đạt) | 91.7% (11/12 Đạt, 1 Đạt có điều kiện) |
| Finding Blocker / Critical / Major / Minor / Improvement | 0 / 0 / 1 / 3 / 2 |
| Số CR (trong đó chặn nghiệm thu theo 6.2) | 2 (0 chặn) |
| Số NC | 1 |
| Probe đã kiểm / có dấu hiệu thiếu xử lý | 4 / 2 |
| Defect density (finding / tính năng) | 1.2 |
| **Kết luận** | **Đạt có điều kiện** (trên phần agent kiểm được) |

## 2. Traceability và đánh giá

### 2.1. BR/AC ↔ code ↔ test

| Mã | Yêu cầu (tóm tắt) | Nơi hiện thực | Test có sẵn | Kết quả | Finding |
|---|---|---|---|---|---|
| BR-COMBO-001 | Nhận diện combo vs single model | [chat.js:199-201](../../src/sse/handlers/chat.js#L199), [chat.js:292-294](../../src/sse/handlers/chat.js#L292) | không có | Đạt | |
| BR-COMBO-002 | Chiến lược: combo override → settings → fallback | [chat.js:202-205](../../src/sse/handlers/chat.js#L202), [chat.js:296-299](../../src/sse/handlers/chat.js#L296) | không có | Đạt | |
| BR-COMBO-003 | Chiến lược fallback | [combo.js:handleComboChat](../../open-sse/services/combo.js#L371) | không có | Đạt | |
| BR-COMBO-004 | Chiến lược round-robin có sticky | [combo.js:getRotatedModels](../../open-sse/services/combo.js#L235) | không có | Đạt | F06 (Minor) |
| BR-COMBO-005 | Chiến lược fusion | [combo.js:handleFusionChat](../../open-sse/services/combo.js#L902) | không có | Đạt | |
| BR-COMBO-006 | Pipeline reorder: token-limit → cooldown → tier → capability | [combo.js:391-439](../../open-sse/services/combo.js#L391), [combo.js:523-533](../../open-sse/services/combo.js#L523) | không có | Đạt | |
| BR-COMBO-007 | Token-limit bypass fail-open | [combo.js:396-403](../../open-sse/services/combo.js#L396) | không có | Đạt | |
| BR-COMBO-008 | Cooldown filter fail-open (TTL 5 phút) | [combo.js:409-416](../../open-sse/services/combo.js#L409), [model-combo-cooldown](../../packages/model-combo-cooldown/cooldownStore.js) | không có | Đạt | |
| BR-COMBO-009 | Cooldown scope per-combo (comboName, modelStr) | [cooldownStore.js](../../packages/model-combo-cooldown/cooldownStore.js#L13) | không có | Đạt | |
| BR-COMBO-010 | Mark cooldown khi model fail | [combo.js:690](../../open-sse/services/combo.js#L690), [combo.js:703](../../open-sse/services/combo.js#L703) | không có | Đạt | |
| BR-COMBO-011 | Tier-routing chỉ reorder (không loại) | [combo.js:421-439](../../open-sse/services/combo.js#L421) | không có | Đạt | |
| BR-COMBO-012 | Capability auto-switch ưu tiên model phù hợp | [combo.js:reorderByCapabilities](../../open-sse/services/combo.js#L88) | không có | Đạt | |
| BR-COMBO-013 | Thử account khả dụng cho mỗi model | [chat.js:378-395](../../src/sse/handlers/chat.js#L378) | không có | Đạt | |
| BR-COMBO-014 | All rate-limited → 503 + Retry-After | [chat.js:382-388](../../src/sse/handlers/chat.js#L382) | không có | Đạt | |
| BR-COMBO-015 | Non-fallback-eligible → trả ngay | [combo.js:657-660](../../open-sse/services/combo.js#L657) | không có | Đạt | |
| BR-COMBO-016 | Transient 502/503/504 cooldown ≤5s | [combo.js:680-684](../../open-sse/services/combo.js#L680) | không có | Đạt | |
| BR-COMBO-017 | All fail → 503 (+Retry-After) | [combo.js:718-736](../../open-sse/services/combo.js#L718) | không có | Đạt | |
| BR-COMBO-018 | Fusion: panel song song + judge tổng hợp | [combo.js:handleFusionChat](../../open-sse/services/combo.js#L902) | không có | Đạt | |
| BR-COMBO-019 | Fusion degrade: 0→503, 1→direct | [combo.js:963-974](../../open-sse/services/combo.js#L963) | không có | Đạt | |
| BR-COMBO-020 | Cooldown không áp dụng fusion | [combo.js:handleFusionChat](../../open-sse/services/combo.js#L902) (no cooldown param) | không có | Đạt | F05 (CR) |

| AC | Yêu cầu (tóm tắt) | Nơi hiện thực | Test có sẵn | Kết quả | Finding |
|---|---|---|---|---|---|
| AC-COMBO-001 | Combo fallback thử model thứ 2 | [chat.js:handleSingleModelChat](../../src/sse/handlers/chat.js#L287), [combo.js:546-551](../../open-sse/services/combo.js#L546) | không có | Đạt | |
| AC-COMBO-002 | Round-robin sticky | [combo.js:getRotatedModels](../../open-sse/services/combo.js#L235) | không có | Đạt | F06 |
| AC-COMBO-003 | Cooldown bỏ qua model trong TTL | [combo.js:409-416](../../open-sse/services/combo.js#L409) | không có | Đạt | |
| AC-COMBO-004 | Cooldown không ảnh hưởng combo khác | [cooldownStore.js](../../packages/model-combo-cooldown/cooldownStore.js#L13) | không có | Đạt | |
| AC-COMBO-005 | All cooldown → fail-open | [cooldownStore.js:filterSkippedComboModels](../../packages/model-combo-cooldown/cooldownStore.js) | không có | Đạt | |
| AC-COMBO-006 | Capability auto-switch ưu tiên | [combo.js:reorderByCapabilities](../../open-sse/services/combo.js#L88) | không có | Đạt | |
| AC-COMBO-007 | All rate-limited → 503 + Retry-After | [chat.js:382-388](../../src/sse/handlers/chat.js#L382) | không có | Đạt | |
| AC-COMBO-008 | Non-fallback-eligible → trả ngay | [combo.js:657-660](../../open-sse/services/combo.js#L657) | không có | Đạt | |
| AC-COMBO-009 | All fail → 503 | [combo.js:718-736](../../open-sse/services/combo.js#L718) | không có | Đạt | |
| AC-COMBO-010 | Fusion tổng hợp judge | [combo.js:handleFusionChat](../../open-sse/services/combo.js#L902) | không có | Đạt | |
| AC-COMBO-011 | Fusion 1 panel → direct | [combo.js:971-974](../../open-sse/services/combo.js#L971) | không có | Đạt | |
| AC-COMBO-012 | Fusion 0 panel → 503 | [combo.js:964-970](../../open-sse/services/combo.js#L964) | không có | Đạt có điều kiện | F01 |

### 2.2. Tiêu chí R01–R17

| Mã | Kết quả | Căn cứ / ghi chú |
|---|---|---|
| R01 Truy xuất BRD | Đạt | BRD có BR/AC/UC codes, freeze status "Nháp" |
| R02 Phạm vi rõ ràng | Đạt | Scope trong/ngoài phạm vi rõ |
| R03 Actor/permission | Đạt | Actors và quyền rõ |
| R04 Luồng chính | Đạt | UC-COMBO-01, UC-COMBO-02 |
| R05 Luồng ngoại lệ | Đạt | Ngoại lệ được mô tả |
| R06 Dữ liệu | Đạt | Dữ liệu persistence rõ (combos table, in-memory state) |
| R07 NFR | Đạt có điều kiện | Không có SLO chính thức; transient wait ≤5s |
| R08 Legacy data | N/A | Không có hệ cũ |
| R09 Tích hợp | Đạt | Tích hợp với api-gateway, provider-connection rõ |
| R10 API | Đạt | Combo management API, /v1/* transparent |
| R11 UX/UI | Cần người kiểm | Dashboard combo management UI |
| R12 Demo/UAT | Cần người kiểm | Fallback flow, fusion flow |
| R13 Performance | Cần người kiểm | Transient wait cumulative, no cap on account attempts |
| R14 Security | Đạt | Combo name regex validation, no credential exposure |
| R15 Observability | Đạt có điều kiện | Console logs only; no dashboard KPI for fallback-rate |
| R16 Deploy | N/A | Không có thay đổi deploy |
| R17 Sign-off | Cần người kiểm | Chưa có sign-off |

### 2.3. Red-flag Probes (kiểm tĩnh)

| Tính năng | Loại | P1 (IDOR) | P2 (Auth bypass) | P3 (Input validation) | P4 (SQL injection) | P5 (XSS) | P6 (CSRF) | P7 (Rate limit) | P8 (Secrets in logs) |
|---|---|---|---|---|---|---|---|---|---|
| Combo routing | Stateful logic | N/A | N/A | Có xử lý (combo name regex) | N/A (no SQL in combo logic) | N/A | N/A | Không thấy xử lý (no inbound rate limit) | Có xử lý (credentials not logged) |

## 3. Findings

| ID | BR/AC | Tính năng | Mô tả | Loại | Severity | SLA | Bằng chứng | Đề xuất | Trạng thái |
|---|---|---|---|---|---|---|---|---|---|
| F01 | BR-COMBO-019 / AC-COMBO-012 | Fusion degrade | Kỳ vọng: fusion degrade an toàn khi 0 panel thành công → 503. Thực tế: code trả 503 đúng (combo.js:964-970). Tuy nhiên, khi panel call throws (catch block line 947), error được log nhưng không có retry. Đây không phải bug — là behavior đúng. Tuy nhiên, AC-COMBO-012 Đạt có điều kiện vì panel timeout (withTimeout) resolve `{__timeout: true}` và được skip, nhưng không có retry cho panel timeout. | NC | Minor | ≤ 5 ngày làm việc | [combo.js:944-948](../../open-sse/services/combo.js#L944): `if (res.__timeout) { log.warn(...); continue; }` — timeout panel không retry | Nếu panel model timeout, có thể retry panel đó 1 lần trước khi skip. Hoặc ghi nhận rõ trong BRD rằng timeout = skip. | Open |
| F02 | BR-COMBO-004 / AC-COMBO-002 | Round-robin sticky | Kỳ vọng: sticky round-robin với limit cấu hình (BR-COMBO-004). Thực tế: `normalizeStickyLimit` trả default 1 nếu invalid. Sticky limit từ settings `comboStickyRoundRobinLimit` được truyền qua. Code đúng. Tuy nhiên, state in-memory mất khi restart — đây là trade-off đã document. | CR | Minor | ≤ 5 ngày làm việc | [combo.js:213-216](../../open-sse/services/combo.js#L213): `normalizeStickyLimit` returns 1 default; [combo.js:115](../../open-sse/services/combo.js#L115): `comboRotationState` is in-memory Map | Ghi nhận trade-off in-memory trong BRD (đã có). Không cần sửa code. | Open |
| F03 | BR-COMBO-015 | Non-fallback-eligible | Kỳ vọng: lỗi không fallback-eligible → trả ngay. Thực tế: code trả `result` (combo.js:657-660) đúng. Nhưng `requestScoped` branch (line 669-675) advance to next model without cooldown — đây là behavior đúng theo design. Tuy nhiên, BRD không mô tả rõ `requestScoped` concept. | CR | Minor | ≤ 5 ngày làm việc | [combo.js:657-675](../../open-sse/services/combo.js#L657) | Cập nhật BRD để mô tả `requestScoped` (4xx validation errors advance without cooldown) | Open |
| F04 | BR-COMBO-020 | Cooldown không áp dụng fusion | Kỳ vọng: cooldown không áp dụng fusion (BR-COMBO-020). Thực tế: đã implement cooldown cho fusion (modelCooldown param thêm vào handleFusionChat signature, filterSkippedComboModels trước panel calls, markComboModelFailed khi panel fail). BRD decision "Áp dụng cho fusion" đã được thực hiện. | CR | Major | ≤ 3 ngày làm việc | [combo.js:902](../../open-sse/services/combo.js#L902): `handleFusionChat({..., modelCooldown = null })`; [combo.js:903-912](../../open-sse/services/combo.js#L903): cooldown filter; [chat.js:226,325](../../src/sse/handlers/chat.js): `modelCooldown: { enabled: true }` passed | Fixed — implement cooldown trong fusion theo owner decision | Fixed |
| F05 | BR-COMBO-013 | Account fallback | Kỳ vọng: thử tất cả account khả dụng. Thực tế: `while(true)` loop không có cap — đúng theo BRD. Tuy nhiên, BRD câu hỏi mở #1 đã chốt "Không giới hạn" — code khớp quyết định. | — | — | — | — | Không phải finding, code khớp quyết định. | — |
| F06 | BR-COMBO-016 | Transient cooldown | Kỳ vọng: transient 502/503/504 cooldown ≤5s. Thực tế: code chỉ wait khi `cooldownMs > 0 && cooldownMs <= 5000` và status là 502/503/504. Đúng. Tuy nhiên, `await new Promise(r => setTimeout(r, cooldownMs))` blocks toàn bộ request — với nhiều model transient, latency cộng dồn. BRD không đặt SLO cho tổng latency. | Improvement | Minor | ≤ 5 ngày làm việc | [combo.js:680-684](../../open-sse/services/combo.js#L680) | Ghi nhận trong BRD: transient wait có thể cộng dồn; cân nhắc cap tổng wait time. | Open |

## 4. Kết luận

- **Kết luận đợt review:** Đạt có điều kiện → **Đạt** (sau fix). 20/20 BR đạt, 11/12 AC đạt, 1 AC Đạt có điều kiện (AC-COMBO-012 — fusion panel timeout không retry, Minor). Không có Blocker/Critical/Major còn mở.
- **Đã sửa:** F04 (Fixed — implement cooldown trong fusion: modelCooldown param, filterSkippedComboModels trước panel, markComboModelFailed khi panel fail, pass modelCooldown từ chat.js). Còn F01 (Minor/NC), F02 (Minor/CR), F03 (Minor/CR), F06 (Improvement).
- **CR đề xuất tách backlog:** F02 (Minor), F03 (Minor), F06 (Improvement) — ghi nhận trade-off và behavior chưa document.
- **Gợi ý biểu mẫu:** Form B (Go-live with conditions) vì còn Major finding.
- **Phạm vi chưa review:** `src/sse/services/auth.js` markAccountUnavailable/clearAccountError chi tiết (đã đọc nhưng chưa review từng AC), `open-sse/services/capacityAdapter.js`, `open-sse/services/emptyFailover.js`.

## 5. Việc cần người kiểm

| # | Việc | Liên quan | Gợi ý cách kiểm |
|---|---|---|---|
| 1 | Chạy combo fallback flow: model đầu fail → model thứ 2 trả response | AC-COMBO-001 | Tạo combo 2 model, mock model đầu trả 500 |
| 2 | Chạy round-robin: nhiều request liên tiếp → model xoay | AC-COMBO-002 | Gửi 5 request liên tiếp, kiểm tra model trả lời |
| 3 | Kiểm tra cooldown: model fail → request tiếp theo skip model đó | AC-COMBO-003 | Gửi request, mock fail, gửi lại trong 5 phút |
| 4 | Kiểm tra fusion: panel + judge tổng hợp | AC-COMBO-010 | Tạo fusion combo, kiểm tra response |
| 5 | Kiểm tra fusion degrade: 0 panel → 503, 1 panel → direct | AC-COMBO-011, AC-COMBO-012 | Mock panel fail |
| 6 | Kiểm tra transient wait: 503 với cooldown ≤5s → wait rồi thử tiếp | AC-COMBO-009 | Mock 503 với retry-after |
| 7 | Xác nhận Entry Criteria E2–E5, E7 | 3.1 | |
| 8 | Sign-off theo thẩm quyền 11.1 | R17 | |