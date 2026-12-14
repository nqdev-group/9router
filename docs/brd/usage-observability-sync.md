# BRD — usage-observability-sync: Usage, Observability & Cloud Sync

> **Dành cho:** Owner module usage-observability-sync, người duyệt nghiệp vụ/sản phẩm, dev các module api-gateway-translation và dashboard-auth-access.
> **Đọc để:** biết module usage-observability-sync phải làm gì, đúng thế nào là đúng, và phạm vi từng giai đoạn.
> **Nên đọc trước:** `docs/Business-Document.md` §1.3 (12,13,14), §5 WF-09/WF-10/WF-12; `docs/PRD.md` §5.7/5.8; `docs/guide/17-cloud-sync.md`.
> **Cập nhật:** 2026-12-14 · **Trạng thái:** Nháp
> **Nguồn:** `docs/Business-Document.md` (v2.0); `docs/PRD.md` (v1.0); `docs/guide/17-cloud-sync.md`; `AGENTS.md` (usage/error-log/cost). Giả định (không có người duyệt nghiệp vụ trong phiên): gộp usage/cost logging + request logging/observability + provider-down alert + cloud sync vì đều thuộc vận hành/quan sát; nếu cần tách module, owner cập nhật sau.

## 1. Phạm vi

| | |
|---|---|
| **Trong phạm vi** | Ghi nhận usage token/cost theo request; tổng hợp usage theo ngày; hiển thị usage/cost trên dashboard; request/response detail logging khi bật observability; cảnh báo provider down/recovery qua Discord; cloud sync cấu hình (providers/aliases/combos/keys/settings) khi bật. |
| **Ngoài phạm vi** | Tính toán routing/combo; auth dashboard; logic token-saver nội bộ (chỉ nhận stats). |
| **Giai đoạn** | Usage/cost dashboard, cloud sync, Discord alert: Active (nguồn Business-Document §1.3). Chi tiết phasing: `[cần xác nhận]`. |

## 2. Thuật ngữ

| Thuật ngữ | Nghĩa trong hệ mới |
|---|---|
| Usage history | Bản ghi usage theo request (token, provider/model, thời gian). |
| Usage daily | Tổng hợp usage theo ngày. |
| Observability logging | Ghi chi tiết request/response khi được bật. |
| Cloud sync | Đồng bộ cấu hình 9Router lên cloud endpoint theo machineId. |

## 3. Tác nhân

| Tác nhân | Là ai | Làm gì với module này |
|---|---|---|
| Operator | Người vận hành | Xem dashboard usage/cost, bật/tắt sync/alert/observability. |
| Hệ thống pipeline | api-gateway-translation/combo | Ghi usage/error logs. |
| Cloud sync endpoint | Dịch vụ cloud `CLOUD_URL` | Nhận/gửi dữ liệu sync. |
| Discord webhook | Kênh nhận cảnh báo | Nhận thông báo provider down/recovery. |

## 4. Yêu cầu nghiệp vụ

| Mã | Yêu cầu | Nguồn | Giai đoạn | Ghi chú |
|---|---|---|---|---|
| BR-UOBS-001 | Hệ thống phải ghi nhận usage cho request LLM đã xử lý (provider/model/token/thời gian). | Business-Document §1.1, §2.2, §5 WF-12; PRD §4.1 | Đã triển khai |  |
| BR-UOBS-002 | Hệ thống phải tổng hợp usage theo ngày để phục vụ báo cáo dashboard. | Business-Document §3.1 (UsageDaily) | Đã triển khai |  |
| BR-UOBS-003 | Hệ thống phải hiển thị usage/cost trên dashboard cho operator. | Business-Document §1.3#12, §5 WF-12 | Đã triển khai |  |
| BR-UOBS-004 | Hệ thống phải cho phép bật/tắt ghi chi tiết request/response (observability) và chỉ log chi tiết khi được bật. | AGENTS (OBSERVABILITY_ENABLED/ENABLE_REQUEST_LOGS); api-gateway-translation BRD §11 | Đã triển khai | Mặc định: `[cần xác nhận theo môi trường]`. |
| BR-UOBS-005 | Hệ thống phải gửi cảnh báo khi mọi account của provider không khả dụng (nếu alert được bật và cấu hình webhook). | Business-Document §5 WF-09 | Đã triển khai |  |
| BR-UOBS-006 | Hệ thống phải gửi thông báo recovery khi provider phục hồi (nếu alert được bật). | Business-Document §5 WF-09 | Đã triển khai |  |
| BR-UOBS-007 | Hệ thống phải hỗ trợ bật/tắt cloud sync bởi operator. | Business-Document §5 WF-10; guide 17 | Đã triển khai |  |
| BR-UOBS-008 | Khi cloud sync bật, hệ thống phải đồng bộ dữ liệu cấu hình (providers/aliases/combos/keys/settings) theo machineId tới cloud endpoint. | guide 17 “Sync Data”, “Lifecycle” | Đã triển khai |  |
| BR-UOBS-009 | Khi cloud sync gặp lỗi, hệ thống phải fail-fast/degrade an toàn và không làm hỏng runtime local. | guide 17 “Degradation Handling” | Đã triển khai |  |
| BR-UOBS-010 | Khi tắt cloud sync, hệ thống phải ngừng sync và xóa trạng thái sync remote theo cơ chế hiện hành. | guide 17 “Disable Cloud Sync” | Đã triển khai |  |

## 5. Luồng sử dụng

### UC-UOBS-01 — Ghi nhận và xem usage
- **Tác nhân:** Hệ thống, Operator.
- **Điều kiện trước:** Request đi qua pipeline.
- **Luồng chính:** 1. Pipeline ghi usage sau request. 2. Hệ thống tổng hợp daily. 3. Operator mở dashboard usage để xem.
- **Ngoại lệ:** Thiếu dữ liệu usage từ provider → ghi nhận phần khả dụng `[cần xác nhận]`.
- **Kết quả:** Operator thấy usage/cost.
- **Thoả BR:** BR-UOBS-001, BR-UOBS-002, BR-UOBS-003.

### UC-UOBS-02 — Bật cloud sync
- **Tác nhân:** Operator.
- **Điều kiện trước:** Có `CLOUD_URL`/kết nối cloud hợp lệ.
- **Luồng chính:** 1. Operator bật sync. 2. Hệ thống push dữ liệu sync. 3. Hệ thống verify endpoint. 4. Scheduler sync định kỳ.
- **Ngoại lệ:** Cloud lỗi → báo lỗi sync nhưng runtime local tiếp tục.
- **Kết quả:** Sync được bật hoặc báo lỗi an toàn.
- **Thoả BR:** BR-UOBS-007, BR-UOBS-008, BR-UOBS-009.

## 6. Quy tắc nghiệp vụ
- Log chi tiết request/response chỉ khi observability được bật (nguồn: AGENTS).
- Cloud sync lỗi không được làm treo/hỏng local runtime (nguồn: guide 17).
- Alert provider down/recovery chỉ khi bật và có webhook (nguồn: Business-Document §5 WF-09).

## 7. Tiêu chí nghiệm thu

| Mã | Cho (Given) | Khi (When) | Thì (Then) | Thoả BR |
|---|---|---|---|---|
| AC-UOBS-001 | Request LLM hoàn tất | Pipeline kết thúc request | Có bản ghi usage với provider/model/token/thời gian | BR-UOBS-001 |
| AC-UOBS-002 | Có dữ liệu usage trong ngày | Operator mở dashboard usage | Dashboard hiển thị tổng hợp usage/cost | BR-UOBS-002, BR-UOBS-003 |
| AC-UOBS-003 | Observability tắt | Request chạy | Không lưu chi tiết request/response đầy đủ ngoài cơ chế mặc định | BR-UOBS-004 |
| AC-UOBS-004 | Alert bật và provider không còn account khả dụng | Điều kiện down xảy ra | Hệ thống gửi cảnh báo Discord | BR-UOBS-005 |
| AC-UOBS-005 | Cloud sync bật và cloud endpoint khả dụng | Operator bật sync | Hệ thống push/verify dữ liệu sync thành công | BR-UOBS-007, BR-UOBS-008 |
| AC-UOBS-006 | Cloud sync bật nhưng cloud lỗi | Scheduler/request sync chạy | Hệ thống báo lỗi sync và runtime local vẫn hoạt động | BR-UOBS-009 |

## 8. Dữ liệu

| Thực thể | Trường chính | Chứa PII? | Giữ bao lâu | Ghi chú |
|---|---|---|---|---|
| UsageHistory | provider, model, prompt/completion tokens, connectionId, timestamp | Có thể (metadata) | `[cần xác nhận]` |  |
| UsageDaily | ngày, provider/model, tổng token/cost | Không | `[cần xác nhận]` |  |
| RequestDetails | request/response đã sanitize | Có thể (nội dung prompt/response) | `[cần xác nhận]` | Chỉ khi bật observability. |
| Cloud sync payload | machineId, providers/aliases/combos/keys/settings | Có thể (metadata/secret bị mask theo guide) | `[cần xác nhận]` |  |

## 9. Tích hợp với module khác

| Hướng | Module | Hợp đồng / sự kiện | Dùng để | Trạng thái |
|---|---|---|---|---|
| Dùng | api-gateway-translation | usage/log hooks | Ghi usage | Đã có |
| Dùng | combo-fallback-routing | error events | Ghi nhận lỗi/fallback stats | Đã có (một phần) |
| Dùng | provider-connection-registry | provider/connection metadata | Alert và sync | Đã có |
| Dùng | dashboard-auth-access | bảo vệ endpoint/settings | Quyền bật/tắt | Đã có |

## 10. Đối chiếu hệ cũ

| Hành vi của hệ cũ | Nguồn | Hệ mới | Căn cứ |
|---|---|---|---|
| Không có hệ cũ được mô tả | Business-Document/PRD | Không áp dụng | Không áp dụng. |

## 11. Yêu cầu phi chức năng

| Hạng mục | Yêu cầu | Nguồn |
|---|---|---|
| Độ tin cậy | Cloud sync lỗi không làm hỏng runtime local. | guide 17 |
| Bảo mật / PII | RequestDetails có thể chứa PII; chỉ bật khi cần; sync phải mask secrets theo tài liệu. | AGENTS; guide 17 |
| Quan sát | Usage/cost phải đủ để operator xem theo provider/model/thời gian `[cần xác nhận mức chi tiết]`. | Business-Document §5 WF-12 |

## 12. Câu hỏi mở

| # | Câu hỏi | Hỏi ai | Chặn BR nào | Trạng thái / Quyết định |
|---|---|---|---|---|
| 1 | Thời gian giữ UsageHistory/RequestDetails? | Ops/Security | BR-UOBS-001, BR-UOBS-004 | **Đã chốt:** 90 ngày. |
| 2 | Có cần KPI fallback-rate/cooldown dashboard? | Product/Ops | BR-UOBS-003 | **Đã chốt:** Có, cần KPI. |
| 3 | Dữ liệu nào được phép sync lên cloud (secrets mask mức nào)? | Security/Product | BR-UOBS-008 | **Đã chốt:** Sync tất cả, mask secrets. |

## 13. Lịch sử thay đổi

- 2026-12-14 — Bản đầu, tạo từ `docs/Business-Document.md`, `docs/PRD.md`, `docs/guide/17-cloud-sync.md`.
- 2026-12-14 — Cập nhật: chốt 3 câu hỏi mở (retention 90 ngày, KPI fallback-rate/cooldown dashboard, sync tất cả mask secrets).
