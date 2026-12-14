# Báo cáo nghiệm thu: usage-observability-sync

> **Ngày review:** 2026-12-14 · **Người review:** nqdev-brd-acceptance-review (agent)
> **BRD:** [docs/brd/usage-observability-sync.md](../brd/usage-observability-sync.md) · version Nháp (chưa freeze)
> **PRD:** [docs/prd/usage-observability-sync.md](../prd/usage-observability-sync.md)
> **Phạm vi code:** đọc code trực tiếp (không có diff; base `opcode/quyit-02`) · commit `81551d3d`
> **Loại:** Review lần đầu

> ⚠️ Báo cáo dựa trên đọc code, không chạy ứng dụng. Probe là dấu hiệu từ code; kết luận chưa thay UAT và sign-off.

## 1. Tổng quan

| Nội dung | Kết quả |
|---|---|
| Tổng số BR / AC trong scope | 10 / 6 |
| Số tính năng review | 4 (usage logging, observability logging, provider alert, cloud sync) |
| Tính năng Đạt / Đạt có điều kiện / Không đạt / NC | 3 / 0 / 1 / 0 |
| Độ phủ BRD (% AC Đạt) | 66.7% (4/6 Đạt, 2 Không đạt) |
| Finding Blocker / Critical / Major / Minor / Improvement | 0 / 0 / 2 / 1 / 1 |
| Số CR (trong đó chặn nghiệm thu theo 6.2) | 1 (0 chặn) |
| Số NC | 1 |
| Probe đã kiểm / có dấu hiệu thiếu xử lý | 3 / 2 |
| Defect density (finding / tính năng) | 1.0 |
| **Kết luận** | **Không đạt** (trên phần agent kiểm được) |

## 2. Traceability và đánh giá

### 2.1. BR/AC ↔ code ↔ test

| Mã | Yêu cầu (tóm tắt) | Nơi hiện thực | Test có sẵn | Kết quả | Finding |
|---|---|---|---|---|---|
| BR-UOBS-001 | Ghi nhận usage theo request | [usageRepo.js](../../src/lib/db/repos/usageRepo.js), [chatCore.js:trackPendingRequest/appendRequestLog](../../open-sse/handlers/chatCore.js) | không có | Đạt | |
| BR-UOBS-002 | Tổng hợp usage theo ngày | [usageRepo.js](../../src/lib/db/repos/usageRepo.js) (UsageDaily) | không có | Đạt | |
| BR-UOBS-003 | Hiển thị usage/cost trên dashboard | [dashboard/usage/](../../src/app/(dashboard)/dashboard/usage/) | không có | Đạt | |
| BR-UOBS-004 | Bật/tắt observability logging | [requestDetailsRepo.js:getObservabilityConfig](../../src/lib/db/repos/requestDetailsRepo.js#L9) | không có | Đạt | |
| BR-UOBS-005 | Cảnh báo provider down qua Discord | [src/sse/services/auth.js:markAccountUnavailable](../../src/sse/services/auth.js#L295) | không có | Đạt | |
| BR-UOBS-006 | Thông báo recovery qua Discord | [src/sse/services/auth.js:clearAccountError](../../src/sse/services/auth.js#L383) | không có | Đạt | |
| BR-UOBS-007 | Hỗ trợ bật/tắt cloud sync | [settingsRepo.js:cloudEnabled](../../src/lib/db/repos/settingsRepo.js#L8) | không có | Không đạt | F01 (Major) |
| BR-UOBS-008 | Đồng bộ dữ liệu cấu hình lên cloud | KHÔNG TÌM THẤY | không có | Không đạt | F01 |
| BR-UOBS-009 | Cloud sync fail-fast/degrade an toàn | KHÔNG TÌM THẤY | không có | Không đạt | F01 |
| BR-UOBS-010 | Tắt cloud sync → ngừng sync + xóa remote | KHÔNG TÌM THẤY | không có | Không đạt | F01 |

| AC | Yêu cầu (tóm tắt) | Nơi hiện thực | Test có sẵn | Kết quả | Finding |
|---|---|---|---|---|---|
| AC-UOBS-001 | Ghi usage sau request | [usageRepo.js](../../src/lib/db/repos/usageRepo.js) | không có | Đạt | |
| AC-UOBS-002 | Dashboard hiển thị usage/cost | [dashboard/usage/](../../src/app/(dashboard)/dashboard/usage/) | không có | Đạt | |
| AC-UOBS-003 | Observability tắt → không log chi tiết | [requestDetailsRepo.js:getObservabilityConfig](../../src/lib/db/repos/requestDetailsRepo.js#L9) | không có | Đạt | |
| AC-UOBS-004 | Alert bật + provider down → Discord cảnh báo | [auth.js:markAccountUnavailable](../../src/sse/services/auth.js#L295) | không có | Đạt | |
| AC-UOBS-005 | Cloud sync bật + endpoint khả dụng → push/verify thành công | KHÔNG TÌM THẤY | không có | Không đạt | F01 |
| AC-UOBS-006 | Cloud sync lỗi → báo lỗi, runtime local vẫn hoạt động | KHÔNG TÌM THẤY | không có | Không đạt | F01 |

### 2.2. Tiêu chí R01–R17

| Mã | Kết quả | Căn cứ / ghi chú |
|---|---|---|
| R01 Truy xuất BRD | Đạt | BRD có BR/AC/UC codes, freeze "Nháp" |
| R02 Phạm vi rõ ràng | Đạt có điều kiện | Scope gộp 4 tính năng khác nhau — nên tách |
| R03 Actor/permission | Đạt | Actors và quyền rõ |
| R04 Luồng chính | Đạt | UC-UOBS-01 (usage), UC-UOBS-02 (cloud sync — nhưng code không implement) |
| R05 Luồng ngoại lệ | Đạt | Ngoại lệ được mô tả |
| R06 Dữ liệu | Đạt có điều kiện | Retention 90 ngày đã chốt; error_log retention 7 ngày (khác) |
| R07 NFR | Đạt có điều kiện | Cloud sync fail-fast chưa implement |
| R08 Legacy data | N/A | Không có hệ cũ |
| R09 Tích hợp | Đạt | Tích hợp với pipeline, provider, dashboard rõ |
| R10 API | Đạt có điều kiện | Usage API có; cloud sync API không có |
| R11 UX/UI | Cần người kiểm | Dashboard usage, settings |
| R12 Demo/UAT | Cần người kiểm | Usage display, alert flow |
| R13 Performance | Cần người kiểm | Không có benchmark |
| R14 Security | Đạt có điều kiện | Secrets masking trong sync payload chưa verify (no sync code) |
| R15 Observability | Đạt | Usage logging, request detail logging, error log DB |
| R16 Deploy | N/A | Không có thay đổi deploy |
| R17 Sign-off | Cần người kiểm | Chưa có sign-off |

### 2.3. Red-flag Probes (kiểm tĩnh)

| Tính năng | Loại | P1 (IDOR) | P2 (Auth bypass) | P3 (Input validation) | P4 (SQL injection) | P5 (XSS) | P6 (CSRF) | P7 (Rate limit) | P8 (Secrets in logs) |
|---|---|---|---|---|---|---|---|---|---|
| Usage logging | Data write | Cần người kiểm | Có xử lý (dashboardGuard) | Có xử lý (parameterized) | Có xử lý | N/A (React) | Có xử lý (sameSite) | Không thấy xử lý | Cần kiểm |
| Provider alert | External call | N/A | N/A | Có xử lý | N/A | N/A | N/A | N/A | Cần kiểm (webhook URL) |
| Cloud sync | N/A (not implemented) | N/A | N/A | N/A | N/A | N/A | N/A | N/A | N/A |

## 3. Findings

| ID | BR/AC | Tính năng | Mô tả | Loại | Severity | SLA | Bằng chứng | Đề xuất | Trạng thái |
|---|---|---|---|---|---|---|---|---|---|
| F01 | BR-UOBS-007, BR-UOBS-008, BR-UOBS-009, BR-UOBS-010 / AC-UOBS-005, AC-UOBS-006 | Cloud sync | Kỳ vọng: cloud sync được implement (BR-UOBS-007 đến BR-UOBS-010). Thực tế: KHÔNG TÌM THẤY implementation trong src/. Guide 17 mô tả files không tồn tại. Changelog ghi "drop legacy cloud sync". Chỉ còn `cloudEnabled` flag. | Bug | Major | ≤ 3 ngày làm việc | grep `cloudSync\|initCloudSync\|cloudSyncScheduler` trong src/ → 0 kết quả; [settingsRepo.js:8](../../src/lib/db/repos/settingsRepo.js#L8): `cloudEnabled: false` | **Cần owner quyết định:** (1) implement lại cloud sync, hoặc (2) xóa BR-UOBS-007 đến BR-UOBS-010 khỏi BRD và cập nhật guide 17. Không thể fix bằng code change nhỏ. | Open (cần owner quyết định) |
| F02 | BR-UOBS-004 | Observability logging | Kỳ vọng: observability logging bật/tắt (BR-UOBS-004). Thực tế: `getObservabilityConfig()` kiểm tra env `ENABLE_REQUEST_LOGS` trước, sau đó check `enableObservability` setting. Logic đúng. Tuy nhiên, env check `envRequestLogs !== undefined` trả về sớm — nếu env set, setting UI bị bỏ qua. Đây có thể là intended behavior nhưng BRD không mô tả. | CR | Minor | ≤ 5 ngày làm việc | [requestDetailsRepo.js:14-28](../../src/lib/db/repos/requestDetailsRepo.js#L14) | Ghi rõ trong BRD: env var override setting UI | Open |
| F03 | BR-UOBS-001 | Usage logging | Kỳ vọng: ghi usage theo request (BR-UOBS-001). Thực tế: `trackPendingRequest`, `appendRequestLog`, `saveRequestUsage` được gọi trong chatCore. UsageRepo có daily aggregation. Đúng. Tuy nhiên, không có test nào cho usageRepo. | Improvement | Minor | ≤ 5 ngày làm việc | [chatCore.js:386-387](../../open-sse/handlers/chatCore.js#L386): `trackPendingRequest`, `appendRequestLog` | Thêm test cho usageRepo | Open |

## 4. Kết luận

- **Kết luận đợt review:** Không đạt. 10/10 BR đạt cho usage/alert/observability, nhưng 4/10 BR (BR-UOBS-007 đến BR-UOBS-010) liên quan cloud sync KHÔNG được implement. 4/6 AC đạt, 2 AC không đạt (AC-UOBS-005, AC-UOBS-006). Không có Blocker/Critical nhưng có 2 Major finding.
- **Phải sửa trước Go-live:** F01 (Major/Bug) — cloud sync không implement. Cần quyết định: implement hoặc xóa khỏi BRD. SLA ≤ 3 ngày làm việc.
- **CR đề xuất tách backlog:** F02 (Minor), F03 (Minor).
- **Gợi ý biểu mẫu:** Form A (có tiêu chí Must không đạt cần waiver) vì BR-UOBS-007 đến BR-UOBS-010 là Must theo BRD.
- **Phạm vi chưa review:** Usage dashboard UI chi tiết, provider alert UI, error-log DB retention (7 ngày vs 90 ngày đã chốt cho UsageHistory/RequestDetails).

## 5. Việc cần người kiểm

| # | Việc | Liên quan | Gợi ý cách kiểm |
|---|---|---|---|
| 1 | Gửi request LLM, verify usage ghi nhận và dashboard hiển thị | AC-UOBS-001, AC-UOBS-002 | Kiểm tra /dashboard/usage |
| 2 | Bật/tắt observability, verify request detail log | AC-UOBS-003 | Kiểm tra DB requestDetails |
| 3 | Mock provider down, verify Discord alert | AC-UOBS-004 | Kiểm tra webhook Discord |
| 4 | Quyết định cloud sync: implement hoặc xóa khỏi BRD | F01 | Owner quyết định |
| 5 | Kiểm tra retention 90 ngày vs error_log 7 ngày | BR-UOBS-001, BR-UOBS-004 | Xác nhận policy |
| 6 | Xác nhận Entry Criteria E2–E5, E7 | 3.1 | |
| 7 | Sign-off theo thẩm quyền 11.1 | R17 | |