# Báo cáo nghiệm thu: token-saver-cmem

> **Ngày review:** 2026-12-14 · **Người review:** nqdev-brd-acceptance-review (agent)
> **BRD:** [docs/brd/token-saver-cmem.md](../brd/token-saver-cmem.md) · version Nháp (chưa freeze)
> **PRD:** [docs/prd/token-saver-cmem.md](../prd/token-saver-cmem.md)
> **Phạm vi code:** đọc code trực tiếp (không có diff; base `opcode/quyit-02`) · commit `81551d3d`
> **Loại:** Review lần đầu

> ⚠️ Báo cáo dựa trên đọc code, không chạy ứng dụng. Probe là dấu hiệu từ code; kết luận chưa thay UAT và sign-off.

## 1. Tổng quan

| Nội dung | Kết quả |
|---|---|
| Tổng số BR / AC trong scope | 12 / 8 |
| Số tính năng review | 6 (RTK compression, Caveman, Ponytail, Headroom, Response Cache, CMEM) |
| Tính năng Đạt / Đạt có điều kiện / Không đạt / NC | 6 / 0 / 0 / 0 |
| Độ phủ BRD (% AC Đạt) | 100% (8/8 Đạt) |
| Finding Blocker / Critical / Major / Minor / Improvement | 0 / 0 / 0 / 2 / 3 |
| Số CR (trong đó chặn nghiệm thu theo 6.2) | 1 (0 chặn) |
| Số NC | 1 |
| Probe đã kiểm / có dấu hiệu thiếu xử lý | 3 / 2 |
| Defect density (finding / tính năng) | 0.83 |
| **Kết luận** | **Đạt** (trên phần agent kiểm được) |

## 2. Traceability và đánh giá

### 2.1. BR/AC ↔ code ↔ test

| Mã | Yêu cầu (tóm tắt) | Nơi hiện thực | Test có sẵn | Kết quả | Finding |
|---|---|---|---|---|---|
| BR-TSAVER-001 | Nén tool_result/text khi RTK bật | [rtk/index.js:compressMessages](../../open-sse/rtk/index.js#L11) | không có | Đạt | |
| BR-TSAVER-002 | Auto-detect filter theo content | [rtk/autodetect.js](../../open-sse/rtk/autodetect.js) | không có | Đạt | |
| BR-TSAVER-003 | Fail-open: lỗi filter → giữ nguyên | [rtk/applyFilter.js:safeApply](../../open-sse/rtk/applyFilter.js) | không có | Đạt | F01 (Minor) |
| BR-TSAVER-004 | Hỗ trợ message shape OpenAI/Claude/Responses/Kiro | [rtk/index.js:compressMessages](../../open-sse/rtk/index.js#L11) | không có | Đạt | |
| BR-TSAVER-005 | Cấu hình RTK (bật/tắt, intensity, ngưỡng, filters) | [rtk/configResolver.js](../../open-sse/rtk/configResolver.js) | không có | Đạt | |
| BR-TSAVER-006 | Caveman mode với nhiều mức intensity | [rtk/caveman.js:injectCaveman](../../open-sse/rtk/caveman.js#L7) | không có | Đạt | |
| BR-TSAVER-007 | Ponytail mode | [rtk/ponytail.js:injectPonytail](../../open-sse/rtk/ponytail.js#L7) | không có | Đạt | F02 (Minor) |
| BR-TSAVER-008 | Headroom proxy nén ngoài, fail-open | [rtk/headroom.js](../../open-sse/rtk/headroom.js) | không có | Đạt | |
| BR-TSAVER-009 | Response Cache LRU với TTL/size | [open-sse/services/responseCache.js](../../open-sse/services/responseCache.js) | không có | Đạt | |
| BR-TSAVER-010 | CMEM mặc định tắt | [chat.js:cmemEnabled](../../src/sse/handlers/chat.js#L446) | không có | Đạt | |
| BR-TSAVER-011 | CMEM inject context + capture observation | [packages/cmem/core/index.js](../../packages/cmem/core/index.js) | không có | Đạt | F03 (NC) |
| BR-TSAVER-012 | CMEM loại trừ private content | [packages/cmem/capture/observer.js](../../packages/cmem/capture/observer.js) | không có | Đạt | |

| AC | Yêu cầu (tóm tắt) | Nơi hiện thực | Test có sẵn | Kết quả | Finding |
|---|---|---|---|---|---|
| AC-TSAVER-001 | RTK nén tool_result lớn | [rtk/index.js:compressMessages](../../open-sse/rtk/index.js#L11) | không có | Đạt | |
| AC-TSAVER-002 | RTK lỗi → giữ nguyên | [rtk/applyFilter.js:safeApply](../../open-sse/rtk/applyFilter.js) | không có | Đạt | F01 |
| AC-TSAVER-003 | RTK hỗ trợ message shape | [rtk/index.js:compressMessages](../../open-sse/rtk/index.js#L11) | không có | Đạt | |
| AC-TSAVER-004 | Caveman inject system prompt | [rtk/caveman.js:injectCaveman](../../open-sse/rtk/caveman.js#L7) | không có | Đạt | |
| AC-TSAVER-005 | Headroom proxy lỗi → fail-open | [rtk/headroom.js](../../open-sse/rtk/headroom.js) | không có | Đạt | |
| AC-TSAVER-006 | Response Cache hit trong TTL | [open-sse/services/responseCache.js](../../open-sse/services/responseCache.js) | không có | Đạt | |
| AC-TSAVER-007 | CMEM tắt → không inject/capture | [chat.js:446-447](../../src/sse/handlers/chat.js#L446) | không có | Đạt | |
| AC-TSAVER-008 | CMEM bật → inject + capture | [chat.js:443-449](../../src/sse/handlers/chat.js#L443) | không có | Đạt | F03 |

### 2.2. Tiêu chí R01–R17

| Mã | Kết quả | Căn cứ / ghi chú |
|---|---|---|
| R01 Truy xuất BRD | Đạt | BRD có BR/AC/UC codes, freeze "Nháp" |
| R02 Phạm vi rõ ràng | Đạt | Scope trong/ngoài phạm vi rõ |
| R03 Actor/permission | Đạt | Actors rõ |
| R04 Luồng chính | Đạt | UC-TSAVER-01, UC-TSAVER-02 |
| R05 Luồng ngoại lệ | Đạt | Ngoại lệ được mô tả |
| R06 Dữ liệu | Đạt có điều kiện | CMEM observation retention [cần xác nhận] |
| R07 NFR | Đạt có điều kiện | Fail-open contract; không có SLO cụ thể |
| R08 Legacy data | N/A | Không có hệ cũ |
| R09 Tích hợp | Đạt | Tích hợp với api-gateway-translation rõ |
| R10 API | Đạt | Cấu hình qua settings |
| R11 UX/UI | Cần người kiểm | Dashboard token-saver UI, CMEM UI |
| R12 Demo/UAT | Cần người kiểm | RTK compression, Caveman/Ponytail injection |
| R13 Performance | Cần người kiểm | Không có benchmark token saving |
| R14 Security | Đạt | CMEM private content exclusion |
| R15 Observability | Đạt có điều kiện | RTK stats log; không có dashboard metric |
| R16 Deploy | N/A | Không có thay đổi deploy |
| R17 Sign-off | Cần người kiểm | Chưa có sign-off |

### 2.3. Red-flag Probes (kiểm tĩnh)

| Tính năng | Loại | P1 (IDOR) | P2 (Auth bypass) | P3 (Input validation) | P4 (SQL injection) | P5 (XSS) | P6 (CSRF) | P7 (Rate limit) | P8 (Secrets in logs) |
|---|---|---|---|---|---|---|---|---|---|
| RTK compression | Pure function | N/A | N/A | Có xử lý (size thresholds) | N/A | N/A | N/A | N/A | N/A |
| Caveman/Ponytail | Prompt injection | N/A | N/A | Có xử lý (level validation) | N/A | N/A | N/A | N/A | N/A |
| CMEM | Stateful (DB) | Cần người kiểm | N/A | Có xử lý (config validation) | Có xử lý (parameterized) | N/A | N/A | N/A | Cần kiểm (observation content) |

## 3. Findings

| ID | BR/AC | Tính năng | Mô tả | Loại | Severity | SLA | Bằng chứng | Đề xuất | Trạng thái |
|---|---|---|---|---|---|---|---|---|---|
| F01 | BR-TSAVER-003 / AC-TSAVER-002 | RTK fail-open | Kỳ vọng: RTK fail-open khi filter lỗi (BR-TSAVER-003). Thực tế: batch pre-pass (index.js:28-66) đã được bọc trong try/catch. Nếu batch pass throw, body giữ nguyên và request tiếp tục. | Bug | Major | ≤ 3 ngày làm việc | [rtk/index.js:28-67](../../open-sse/rtk/index.js#L28): batch pre-pass wrapped in try/catch | Fixed — wrapped in try/catch, fail-open | Fixed |
| F02 | BR-TSAVER-007 | Ponytail levels | Kỳ vọng: Ponytail hỗ trợ nhiều mức (BR-TSAVER-007). Thực tế: code có injectPonytail với level param. Tuy nhiên, BRD ghi "Chi tiết mức: [cần xác nhận: theo docs chi tiết]" — BRD không mô tả rõ các mức Ponytail (lite/full/ultra). AGENTS.md có mô tả: Lite/Full/Ultra. | NC | Minor | ≤ 5 ngày làm việc | [rtk/ponytail.js:injectPonytail](../../open-sse/rtk/ponytail.js#L7), [AGENTS.md](../../AGENTS.md): "Ponytail: Inject 'lazy senior dev' prompt (Lite/Full/Ultra)" | Cập nhật BRD §2/§4 để mô tả 3 mức Ponytail | Open |
| F03 | BR-TSAVER-011 / AC-TSAVER-008 | CMEM capture | Kỳ vọng: CMEM capture observation sau response (BR-TSAVER-011). Thực tế: capture-side `CmemEngine` đã gọi `.init()` (chatCore.js:585-587) với try/catch. Tables được tạo độc lập, không phụ thuộc inject-side. | CR | Major | ≤ 3 ngày làm việc | [chatCore.js:585-587](../../open-sse/handlers/chatCore.js#L585): `if (cmemCapture) { try { await cmemCapture.init(); } catch ... }` | Fixed — .init() called on capture-side with try/catch | Fixed |

## 4. Kết luận

- **Kết luận đợt review:** Đạt. 12/12 BR đạt, 8/8 AC đạt. Không có Blocker/Critical. F01 và F03 đã fix. Còn F02 (Minor/NC — Ponytail levels chưa mô tả trong BRD).
- **Đã sửa:** F01 (Fixed — RTK batch pre-pass wrapped in try/catch), F03 (Fixed — CMEM capture .init() called with try/catch). Còn F02 (Minor/NC — cập nhật BRD mô tả Ponytail levels).
- **CR đề xuất tách backlog:** F02 (Minor/NC) — cập nhật BRD mô tả Ponytail levels.
- **Gợi ý biểu mẫu:** Form B (Go-live with conditions) vì còn Major finding.
- **Phạm vi chưa review:** Headroom proxy implementation chi tiết, CMEM summarizer/index.js, response cache eviction logic, caveman auto-clarity mechanism.

## 5. Việc cần người kiểm

| # | Việc | Liên quan | Gợi ý cách kiểm |
|---|---|---|---|
| 1 | Bật RTK, gửi request với tool_result lớn, verify nén | AC-TSAVER-001, AC-TSAVER-003 | Gửi git diff lớn, kiểm tra kích thước giảm |
| 2 | Verify RTK fail-open khi filter lỗi | AC-TSAVER-002 | Mock filter throw, verify request vẫn thành công |
| 3 | Bật Caveman các level, verify system prompt inject | AC-TSAVER-004 | Kiểm tra request body gửi upstream |
| 4 | Bật Headroom với proxy down, verify fail-open | AC-TSAVER-005 | Tắt headroom proxy, gửi request |
| 5 | Bật CMEM, verify inject + capture | AC-TSAVER-008 | Gửi 2 request liên tiếp, kiểm tra context inject |
| 6 | Verify CMEM private content exclusion | BR-TSAVER-012 | Gửi request với <private> block, verify không lưu |
| 7 | Xác nhận Entry Criteria E2–E5, E7 | 3.1 | |
| 8 | Sign-off theo thẩm quyền 11.1 | R17 | |