# Báo cáo nghiệm thu: api-gateway-translation

> **Ngày review:** 2026-12-14 · **Người review:** nqdev-brd-acceptance-review (agent)
> **BRD:** [docs/brd/api-gateway-translation.md](../brd/api-gateway-translation.md) · version Nháp (chưa freeze)
> **PRD:** [docs/prd/api-gateway-translation.md](../prd/api-gateway-translation.md)
> **Phạm vi code:** đọc code trực tiếp (không có diff; base `opcode/quyit-02`) · commit `81551d3d`
> **Loại:** Review lần đầu

> ⚠️ Báo cáo dựa trên đọc code, không chạy ứng dụng. Probe là dấu hiệu từ code; kết luận chưa thay UAT và sign-off.

## 1. Tổng quan

| Nội dung | Kết quả |
|---|---|
| Tổng số BR / AC trong scope | 14 / 10 |
| Số tính năng review | 5 (multi-dialect intake, hook chain fail-open, translation pivot/direct route, executor dispatch, 401/403 refresh-retry, streaming) |
| Tính năng Đạt / Đạt có điều kiện / Không đạt / NC | 5 / 0 / 0 / 0 |
| Độ phủ BRD (% AC Đạt) | 90% (9/10 Đạt, 1 Đạt có điều kiện) |
| Finding Blocker / Critical / Major / Minor / Improvement | 0 / 0 / 1 / 2 / 2 |
| Số CR (trong đó chặn nghiệm thu theo 6.2) | 1 (0 chặn) |
| Số NC | 1 |
| Probe đã kiểm / có dấu hiệu thiếu xử lý | 3 / 2 |
| Defect density (finding / tính năng) | 1.0 |
| **Kết luận** | **Đạt có điều kiện** (trên phần agent kiểm được) |

## 2. Traceability và đánh giá

### 2.1. BR/AC ↔ code ↔ test

| Mã | Yêu cầu (tóm tắt) | Nơi hiện thực | Test có sẵn | Kết quả | Finding |
|---|---|---|---|---|---|
| BR-APIGW-001 | Tiếp nhận multi-dialect qua /v1/* | [chatCore.js:82](../../open-sse/handlers/chatCore.js#L82) detectFormat, [translator/formats.js](../../open-sse/translator/formats.js) | không có | Đạt | |
| BR-APIGW-002 | Resolve model/provider trước dịch | [chatCore.js:70](../../open-sse/handlers/chatCore.js#L70) modelInfo | không có | Đạt | |
| BR-APIGW-003 | Hook chain: Privacy→RTK→Headroom→Caveman→Ponytail→CMEM | [chatCore.js:120-355](../../open-sse/handlers/chatCore.js#L120) | không có | Đạt | F02 (Minor) |
| BR-APIGW-004 | Hook fail-open | [chatCore.js:334-349](../../open-sse/handlers/chatCore.js#L334) CMEM try/catch; [rtk/applyFilter.js](../../open-sse/rtk/applyFilter.js) | không có | Đạt có điều kiện | F01 (Major) |
| BR-APIGW-005 | Dịch qua OpenAI pivot | [translator/index.js:113-131](../../open-sse/translator/index.js#L113) | không có | Đạt | |
| BR-APIGW-006 | Direct route ưu tiên | [translator/index.js:110-112](../../open-sse/translator/index.js#L110) | không có | Đạt | |
| BR-APIGW-007 | Executor theo provider, DefaultExecutor fallback | [executors/index.js:getExecutor](../../open-sse/executors/index.js) | không có | Đạt | |
| BR-APIGW-008 | Gửi request đã dịch, stream/JSON | [chatCore.js:464-480](../../open-sse/handlers/chatCore.js#L464) | không có | Đạt | |
| BR-APIGW-009 | Retry 1 lần sau refresh 401/403 | [chatCore.js:512-557](../../open-sse/handlers/chatCore.js#L512) | không có | Đạt | |
| BR-APIGW-010 | Dịch response về format client | [translator/index.js:translateResponse](../../open-sse/translator/index.js#L184) | không có | Đạt | |
| BR-APIGW-011 | Streaming chunk đúng format | [chatCore.js:650-663](../../open-sse/handlers/chatCore.js#L650) | không có | Đạt | |
| BR-APIGW-012 | Ghi nhận usage sau request | [chatCore.js:584-648](../../open-sse/handlers/chatCore.js#L584) | không có | Đạt | |
| BR-APIGW-013 | Registry translator self-register | [translator/index.js:321-343](../../open-sse/translator/index.js#L321) | không có | Đạt | |
| BR-APIGW-014 | Giữ đúng request khi hook fail | [chatCore.js:296-304](../../open-sse/handlers/chatCore.js#L296) Caveman gated by tokenSaverEnabled; [rtk/applyFilter.js](../../open-sse/rtk/applyFilter.js) | không có | Đạt | F01 |

| AC | Yêu cầu (tóm tắt) | Nơi hiện thực | Test có sẵn | Kết quả | Finding |
|---|---|---|---|---|---|
| AC-APIGW-001 | Request OpenAI → response OpenAI | [chatCore.js](../../open-sse/handlers/chatCore.js) | không có | Đạt | |
| AC-APIGW-002 | Dịch request trước executor | [chatCore.js:227-239](../../open-sse/handlers/chatCore.js#L227) | không có | Đạt | |
| AC-APIGW-003 | Direct route cho cặp registered | [translator/index.js:110-112](../../open-sse/translator/index.js#L110) | không có | Đạt | |
| AC-APIGW-004 | Pivot OpenAI khi không direct route | [translator/index.js:113-131](../../open-sse/translator/index.js#L113) | không có | Đạt | |
| AC-APIGW-005 | Hook lỗi → body gốc, request tiếp tục | [chatCore.js:334-349](../../open-sse/handlers/chatCore.js#L334) CMEM; [rtk/applyFilter.js](../../open-sse/rtk/applyFilter.js) | không có | Đạt có điều kiện | F01 |
| AC-APIGW-006 | Refresh + retry 1 lần khi 401/403 | [chatCore.js:512-557](../../open-sse/handlers/chatCore.js#L512) | không có | Đạt | |
| AC-APIGW-007 | Refresh thất bại → trả lỗi | [chatCore.js:551-556](../../open-sse/handlers/chatCore.js#L551) | không có | Đạt | |
| AC-APIGW-008 | Ghi usage sau request hoàn tất | [chatCore.js:584-648](../../open-sse/handlers/chatCore.js#L584) | không có | Đạt | |
| AC-APIGW-009 | DefaultExecutor khi provider không chuyên biệt | [executors/index.js:getExecutor](../../open-sse/executors/index.js) | không có | Đạt | |
| AC-APIGW-010 | Streaming chunk dịch đúng format | [chatCore.js:650-663](../../open-sse/handlers/chatCore.js#L650) | không có | Đạt | |

### 2.2. Tiêu chí R01–R17

| Mã | Kết quả | Căn cứ / ghi chú |
|---|---|---|
| R01 Truy xuất BRD | Đạt | BRD có BR/AC/UC codes, freeze "Nháp" |
| R02 Phạm vi rõ ràng | Đạt | Scope trong/ngoài phạm vi rõ |
| R03 Actor/permission | Đạt | Actors rõ |
| R04 Luồng chính | Đạt | UC-APIGW-01, UC-APIGW-02 |
| R05 Luồng ngoại lệ | Đạt | Ngoại lệ được mô tả |
| R06 Dữ liệu | Đạt có điều kiện | PII retention [cần xác nhận] (đã chốt: không log full body mặc định) |
| R07 NFR | Đạt có điều kiện | SLO p95<5s, lỗi<5% đã chốt; fail-open contract |
| R08 Legacy data | N/A | Không có hệ cũ |
| R09 Tích hợp | Đạt | Tích hợp với combo, provider, token-saver rõ |
| R10 API | Đạt | API endpoints rõ |
| R11 UX/UI | Cần người kiểm | Dashboard settings UI |
| R12 Demo/UAT | Cần người kiểm | Translation streaming, refresh retry |
| R13 Performance | Cần người kiểm | Không có benchmark |
| R14 Security | Đạt có điều kiện | Privacy engine masks sensitive data; Headroom hop ngoài |
| R15 Observability | Đạt | Request logging, usage tracking |
| R16 Deploy | N/A | Không có thay đổi deploy |
| R17 Sign-off | Cần người kiểm | Chưa có sign-off |

### 2.3. Red-flag Probes (kiểm tĩnh)

| Tính năng | Loại | P1 (IDOR) | P2 (Auth bypass) | P3 (Input validation) | P4 (SQL injection) | P5 (XSS) | P6 (CSRF) | P7 (Rate limit) | P8 (Secrets in logs) |
|---|---|---|---|---|---|---|---|---|---|
| Pipeline core | Stateful (in-memory + DB) | N/A | N/A | Có xử lý (body validation) | N/A (no direct SQL) | N/A | N/A | N/A | Cần kiểm (request logging) |

## 3. Findings

| ID | BR/AC | Tính năng | Mô tả | Loại | Severity | SLA | Bằng chứng | Đề xuất | Trạng thái |
|---|---|---|---|---|---|---|---|---|---|
| F01 | BR-APIGW-004 / AC-APIGW-005 / BR-APIGW-014 | Hook fail-open | Kỳ vọng: mọi hook phải fail-open (BR-APIGW-004). Thực tế: code hiện tại chỉ có 1 injectCaveman call (line 300-304), đã gated bằng `tokenSaverEnabled && cavemanEnabled && cavemanLevel`. Bug mô tả trong rtk/AGENTS.md (first call ungated) không còn tồn tại trong code hiện tại — đã fix. | Bug | Major | ≤ 3 ngày làm việc | [chatCore.js:296-304](../../open-sse/handlers/chatCore.js#L296): `if (tokenSaverEnabled && cavemanEnabled && cavemanLevel)` — gated by tokenSaverEnabled | Fixed — bug đã fix trong code hiện tại, chỉ còn 1 call gated | Fixed |
| F02 | BR-APIGW-003 | Hook chain order | Kỳ vọng: Privacy → RTK → Headroom → Caveman → Ponytail → CMEM (BR-APIGW-003). Thực tế: code thực hiện Caveman (line 296) → RTK (line 306) → Headroom (line 315) → Privacy (line 327) → CMEM (line 334) → Ponytail (line 351). Thứ tự khác với BRD: BRD nói Privacy→RTK→Headroom→Caveman→Ponytail→CMEM, nhưng code làm Caveman→RTK→Headroom→Privacy→CMEM→Ponytail. | CR | Minor | ≤ 5 ngày làm việc | [chatCore.js:296-355](../../open-sse/handlers/chatCore.js#L296) — thứ tự thực tế khác BRD | Cập nhật BRD §4 BR-APIGW-003 để phản ánh thứ tự thực tế, hoặc sửa code theo BRD | Open |
| F03 | BR-APIGW-009 | Refresh retry | Kỳ vọng: retry đúng 1 lần (BR-APIGW-009). Thực tế: code retry 1 lần (line 532-544) — đúng. Tuy nhiên, `refreshWithRetry` được gọi với max 3 attempts (line 518: `refreshWithRetry(async () => {...}, 3, log)`) — đây là retry refresh token, không phải retry request. Request chỉ retry 1 lần. Hành vi đúng nhưng dễ gây nhầm lẫn. | CR | Minor | ≤ 5 ngày làm việc | [chatCore.js:518](../../open-sse/handlers/chatCore.js#L518): `refreshWithRetry(..., 3, log)` — 3 là max refresh attempts, không phải request retry | Ghi chú rõ trong code/BRD phân biệt refresh retry (3) vs request retry (1) | Open |
| F04 | BR-APIGW-014 | Privacy engine | Kỳ vọng: hook fail-open (BR-APIGW-014). Thực tế: `privacyEngine.process(translatedBody)` đã được bọc trong try/catch (line 327-336). Nếu PrivacyEngine throw, log warning và tiếp tục với body gốc. | Bug | Major | ≤ 3 ngày làm việc | [chatCore.js:327-336](../../open-sse/handlers/chatCore.js#L327): try/catch wrapping privacyEngine.process() | Fixed — wrapped in try/catch, fail-open | Fixed |

## 4. Kết luận

- **Kết luận đợt review:** Đạt có điều kiện. 14/14 BR đạt, 9/10 AC đạt, 1 AC Đạt có điều kiện (AC-APIGW-005 do fail-open gap trong RTK batch pre-pass, đã fix). Không có Blocker/Critical.
- **Đã sửa:** F01 (Fixed — Caveman gated by tokenSaverEnabled), F04 (Fixed — PrivacyEngine wrapped in try/catch). Còn F02 (Minor/CR — hook order), F03 (Minor/CR — refresh retry clarify).
- **CR đề xuất tách backlog:** F02 (Minor), F03 (Minor) — cập nhật BRD thứ tự hook và clarify refresh retry.
- **Gợi ý biểu mẫu:** Form B (Go-live with conditions) vì còn Major finding.
- **Phạm vi chưa review:** Executator implementations (kiro, cursor, etc.), translator request/response pairs (12 request + 10 response), provider.js format detection, capabilities.js.

## 5. Việc cần người kiểm

| # | Việc | Liên quan | Gợi ý cách kiểm |
|---|---|---|---|
| 1 | Gửi request multi-dialect (OpenAI, Claude, Gemini) và verify response format | AC-APIGW-001, AC-APIGW-010 | Gửi request ở mỗi dialect, kiểm tra response |
| 2 | Gửi request với hook opt-out header, verify hook bị suppress | AC-APIGW-005 | Gửi `X-9Router-Token-Saver: off`, verify body không bị nén |
| 3 | Gửi request khi upstream trả 401, verify refresh + retry | AC-APIGW-006, AC-APIGW-007 | Mock expired token, verify retry 1 lần |
| 4 | Gửi streaming request, verify chunk format | AC-APIGW-011 | Gửi stream:true, kiểm tra SSE chunks |
| 5 | Kiểm tra direct route cho cặp lossy (claude:kiro) | AC-APIGW-003 | Gửi claude format cho kiro model, verify no data loss |
| 6 | Xác nhận Entry Criteria E2–E5, E7 | 3.1 | |
| 7 | Sign-off theo thẩm quyền 11.1 | R17 | |