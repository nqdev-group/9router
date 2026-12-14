# BRD — provider-connection-registry: Provider Registry, Connection & Pricing

> **Dành cho:** Owner module provider-connection-registry, người duyệt nghiệp vụ/sản phẩm, dev các module combo-fallback-routing và api-gateway-translation.
> **Đọc để:** biết module provider-connection-registry phải làm gì, đúng thế nào là đúng, và phạm vi từng giai đoạn.
> **Nên đọc trước:** `docs/Business-Document.md`, `docs/PRD.md`, `docs/ARCHITECTURE.md`, `docs/specs/Technical-Spec-Provider-Registry-Pricing.md`, `docs/guide/05-provider-system.md`.
> **Cập nhật:** 2026-12-14 · **Trạng thái:** Nháp
> **Nguồn:** `docs/specs/Technical-Spec-Provider-Registry-Pricing.md` (v1.0, 2026-09-08); `docs/Business-Document.md` (v2.0); `docs/PRD.md` (v1.0); `docs/ARCHITECTURE.md`; `docs/guide/05-provider-system.md`. Giả định (không có người duyệt nghiệp vụ trong phiên): module gộp registry/pricing + quản lý kết nối provider (OAuth/API key) + làm mới token ở mức nghiệp vụ; chi tiết kỹ thuật executor/translator thuộc module api-gateway-translation.

## 1. Phạm vi

| | |
|---|---|
| **Trong phạm vi** | Danh mục provider/model/capability/format/pricing; cơ chế mở rộng provider fork-safe; quản lý kết nối provider (OAuth/API key), trạng thái active/test/rate-limit; làm mới token (proactive/reactive) ở mức nghiệp vụ; cung cấp dữ liệu pricing cho hiển thị chi phí và routing. |
| **Ngoài phạm vi** | Dịch format và gọi executor (api-gateway-translation); chọn combo/fallback (combo-fallback-routing); UI chi tiết dashboard (module dashboard-auth-access/usage-observability-sync). |
| **Giai đoạn** | Đã triển khai (nguồn spec registry/pricing: Implemented). Phasing nghiệp vụ: `[cần xác nhận]`. |

## 2. Thuật ngữ

| Thuật ngữ | Nghĩa trong hệ mới |
|---|---|
| Provider | Dịch vụ AI/media/search upstream được 9Router định tuyến tới (nguồn: Provider Registry spec §1). |
| ProviderConnection | Một credential/account cho một provider (OAuth hoặc API key) dùng để gọi upstream (nguồn: Business-Document §3.1). |
| Registry | Danh mục provider/model/format/capability được hợp nhất lúc runtime (nguồn: Provider Registry spec §1). |
| Pricing override | Giá do người dùng ghi đè lên giá mặc định (nguồn: Provider Registry spec §4, §5). |

## 3. Tác nhân

| Tác nhân | Là ai | Làm gì với module này |
|---|---|---|
| Operator | Người vận hành 9Router | Thêm/xoá/bật-tắt/test kết nối provider, cấu hình pricing override. |
| API client | Tool/SDK qua 9Router | Dùng gián tiếp model/provider đã cấu hình. |
| Upstream provider | Nhà cung cấp AI | Cấp OAuth token/API key và nhận cuộc gọi. |
| Module combo-fallback-routing | Bộ định tuyến | Đọc credential khả dụng, trạng thái rate-limit/cooldown. |
| Module api-gateway-translation | Pipeline gọi upstream | Đọc format/capability/pricing/credential để thực thi. |

## 4. Yêu cầu nghiệp vụ

| Mã | Yêu cầu | Nguồn | Giai đoạn | Ghi chú |
|---|---|---|---|---|
| BR-PROV-001 | Hệ thống phải duy trì danh mục provider/model có thể định tuyến, bao gồm thông tin format/capability cần thiết cho routing/translation. | Provider Registry spec §1, §5 | Đã triển khai | 100+ registry file theo nguồn. |
| BR-PROV-002 | Hệ thống phải hợp nhất provider từ nguồn upstream và nguồn mở rộng fork-safe tại runtime để tạo một catalog dùng chung. | Provider Registry spec §2, §3, §5 | Đã triển khai |  |
| BR-PROV-003 | Việc thêm provider mở rộng fork-safe không được yêu cầu sửa file registry auto-generated của upstream. | Provider Registry spec §3 Goal 1, §5 | Đã triển khai | Quy tắc bảo trì. |
| BR-PROV-004 | Hệ thống phải cho phép operator tạo kết nối provider bằng OAuth hoặc API key. | Business-Document §5 WF-05/WF-06, PRD §5.2 | Đã triển khai |  |
| BR-PROV-005 | Mỗi kết nối provider phải lưu được trạng thái hoạt động và thông tin kiểm tra/lỗi/rate-limit để phục vụ chọn account. | Business-Document §3.1, §5 WF-04 | Đã triển khai | Trường chi tiết: `[cần xác nhận]`. |
| BR-PROV-006 | Hệ thống phải hỗ trợ nhiều kết nối cho cùng một provider để phục vụ fallback/rotation. | Business-Document §1.1, §5 WF-04; PRD §5.2 | Đã triển khai |  |
| BR-PROV-007 | Hệ thống phải làm mới token OAuth khi sắp hết hạn hoặc khi gặp 401/403 có thể phục hồi (proactive/reactive). | Business-Document §5 WF-07; PRD §5.2 | Đã triển khai | Lead time proactive: `[cần xác nhận]`. |
| BR-PROV-008 | Khi refresh token thành công, hệ thống phải cập nhật credential để request sau dùng token mới. | Business-Document §5 WF-07 | Đã triển khai |  |
| BR-PROV-009 | Hệ thống phải cung cấp giá cho cặp provider/model theo chuỗi fallback: provider override → canonical model → pattern match; nếu không có thì trả null. | Provider Registry spec §5 Component 3 | Đã triển khai |  |
| BR-PROV-010 | Hệ thống phải cho phép người dùng ghi đè pricing (user override) trên lớp pricing mặc định. | Provider Registry spec §4 Non-goal/context, §6 | Đã triển khai |  |
| BR-PROV-011 | Hệ thống phải tính chi phí từ token usage và pricing, tránh tính trùng phần cached/cache-creation theo quy tắc hiện hành. | Provider Registry spec §5 Component 3 | Đã triển khai | Công thức chi tiết: theo code/spec hiện hành. |
| BR-PROV-012 | Hệ thống phải cung cấp catalog model cho endpoint `/v1/models` và cho dashboard routing. | Provider Registry spec §6 | Đã triển khai |  |
| BR-PROV-013 | Hệ thống phải đánh dấu kết nối lỗi/rate-limited theo kết quả gọi upstream để module routing bỏ qua hợp lý. | Business-Document §5 WF-04; Combo spec dependency | Đã triển khai |  |

## 5. Luồng sử dụng

### UC-PROV-01 — Onboard kết nối provider
- **Tác nhân:** Operator.
- **Điều kiện trước:** Operator có quyền truy cập dashboard; provider được hỗ trợ.
- **Luồng chính:** 1. Operator chọn provider. 2. Hệ thống hướng dẫn OAuth hoặc nhập API key. 3. Hệ thống lưu kết nối và trạng thái ban đầu. 4. Kết nối sẵn sàng cho routing.
- **Ngoại lệ:** OAuth thất bại/hết hạn code → báo lỗi, không tạo kết nối active sai; API key không hợp lệ → `[cần xác nhận: hành vi kiểm tra]`.
- **Kết quả:** Có provider connection mới.
- **Thoả BR:** BR-PROV-004, BR-PROV-005.

### UC-PROV-02 — Refresh token khi gọi provider
- **Tác nhân:** Hệ thống.
- **Điều kiện trước:** Kết nối OAuth sắp hết hạn hoặc gặp 401/403 có thể refresh.
- **Luồng chính:** 1. Hệ thống phát hiện cần refresh. 2. Hệ thống gọi cơ chế refresh. 3. Lưu token mới. 4. Cho phép retry request (phối hợp module api-gateway-translation/combo-fallback-routing).
- **Ngoại lệ:** Refresh thất bại → đánh dấu lỗi/kết nối không khả dụng theo rule.
- **Kết quả:** Token được cập nhật hoặc kết nối bị đánh dấu lỗi.
- **Thoả BR:** BR-PROV-007, BR-PROV-008, BR-PROV-013.

## 6. Quy tắc nghiệp vụ
- Provider extension do fork phải đặt ở `packages/providers/registry/`, không sửa auto-gen upstream registry (nguồn: root AGENTS, Provider Registry spec §5).
- Pricing resolve theo thứ tự: provider override → canonical model → pattern match (nguồn: Provider Registry spec §5).
- Không đồng bộ pricing realtime từ provider API (nguồn: Provider Registry spec §4).
- Một provider có thể có nhiều connection; routing dùng trạng thái connection để bỏ qua account lỗi/rate-limited (nguồn: Business-Document §1.1, §3.1).

## 7. Tiêu chí nghiệm thu

| Mã | Cho (Given) | Khi (When) | Thì (Then) | Thoả BR |
|---|---|---|---|---|
| AC-PROV-001 | Catalog provider được load | Hệ thống khởi động/build runtime | Provider/model từ upstream và fork extension đều có trong catalog hợp nhất | BR-PROV-001, BR-PROV-002 |
| AC-PROV-002 | Cần thêm provider mở rộng fork | Developer thêm provider mới | Không cần chỉnh sửa `open-sse/providers/registry/index.js` auto-generated | BR-PROV-003 |
| AC-PROV-003 | Operator có thông tin OAuth/API key hợp lệ | Operator tạo kết nối provider | Kết nối được lưu và xuất hiện ở trạng thái có thể dùng | BR-PROV-004, BR-PROV-005 |
| AC-PROV-004 | Provider có 2 connection, 1 connection rate-limited | Routing chọn credential | Hệ thống có thể dùng connection còn lại | BR-PROV-006, BR-PROV-013 |
| AC-PROV-005 | Token OAuth sắp hết hạn hoặc gặp 401/403 có thể refresh | Request đến hệ thống | Hệ thống refresh token và cập nhật credential | BR-PROV-007, BR-PROV-008 |
| AC-PROV-006 | Có provider override pricing cho model | Hệ thống tính giá | Giá override được ưu tiên trước canonical/pattern | BR-PROV-009, BR-PROV-010 |
| AC-PROV-007 | Không có override/canonical nhưng có pattern match | Hệ thống tính giá | Hệ thống dùng pattern match | BR-PROV-009 |
| AC-PROV-008 | Token usage có cached/cache-creation | Hệ thống tính cost | Cost không bị tính trùng phần cached/cache-creation theo quy tắc | BR-PROV-011 |

## 8. Dữ liệu

| Thực thể | Trường chính | Chứa PII? | Giữ bao lâu | Ghi chú |
|---|---|---|---|---|
| Provider catalog entry | provider id, format, capabilities, models, auth config | Không (metadata) | Theo phiên bản code | Nguồn: registry files. |
| ProviderConnection | provider, authType, name/email, priority, isActive, token/apiKey, testStatus, rateLimitedUntil | Có (email/token/api key/metadata) | `[cần xác nhận]` | Dữ liệu nhạy cảm. |
| Pricing rule | provider/model/pattern, input/output/cached/reasoning/cache_creation | Không | `[cần xác nhận]` | Mặc định + override. |
| Token refresh state | expiresAt, refreshToken, lastError/testStatus | Có thể | `[cần xác nhận]` | Thuộc connection. |

## 9. Tích hợp với module khác

| Hướng | Module | Hợp đồng / sự kiện | Dùng để | Trạng thái |
|---|---|---|---|---|
| Cung cấp | api-gateway-translation | Provider format/capability/credential | Dịch và gọi upstream | Đã có |
| Cung cấp | combo-fallback-routing | Credential khả dụng, trạng thái rate-limit | Account fallback | Đã có |
| Cung cấp | usage-observability-sync | Pricing/cost calculation input | Hiển thị cost | Đã có |
| Dùng | dashboard-auth-access | Quyền quản trị endpoint | Bảo vệ CRUD provider/pricing | Đã có |

## 10. Đối chiếu hệ cũ

| Hành vi của hệ cũ | Nguồn | Hệ mới | Căn cứ |
|---|---|---|---|
| Không có hệ cũ được mô tả | Business-Document/PRD | Không áp dụng | Không áp dụng. |

## 11. Yêu cầu phi chức năng

| Hạng mục | Yêu cầu | Nguồn |
|---|---|---|
| Độ chính xác pricing | Giá phải resolve theo thứ tự fallback xác định; drift có thể xảy ra vì hardcoded `[cần xác nhận quy trình cập nhật]`. | Provider Registry spec §7, §11 |
| Bảo mật / PII | Token/API key/email là dữ liệu nhạy cảm; không log lộ secret. | Provider Registry spec §5 Security, Business-Document §11.3 |
| Khả năng mở rộng | Thêm provider fork-safe không chạm auto-gen upstream registry. | Provider Registry spec §3 |
| Tính sẵn sàng | Refresh token phải hỗ trợ proactive/reactive để giảm lỗi 401/403. | Business-Document §5 WF-07 |

## 12. Câu hỏi mở

| # | Câu hỏi | Hỏi ai | Chặn BR nào | Trạng thái / Quyết định |
|---|---|---|---|---|
| 1 | Quy trình cập nhật pricing định kỳ? | Product/Ops | BR-PROV-009, BR-PROV-011 | **Đã chốt:** Script tự động hàng tháng. |
| 2 | Tiêu chí "API key hợp lệ" khi tạo connection? | Product/Tech lead | BR-PROV-004, BR-PROV-005 | **Đã chốt:** Test ngay khi tạo. |
| 3 | Chính sách lưu trữ/xoá token và email connection? | Security | BR-PROV-005, BR-PROV-008 | **Đã chốt:** Giữ token đã xoá (soft delete). |

## 13. Lịch sử thay đổi

- 2026-12-14 — Bản đầu, tạo từ `docs/specs/Technical-Spec-Provider-Registry-Pricing.md`, `docs/Business-Document.md`, `docs/PRD.md`.
- 2026-12-14 — Cập nhật: chốt 3 câu hỏi mở (pricing script tự động hàng tháng, test API key ngay khi tạo, soft delete token/email).
