# BRD — combo-fallback-routing: Combo & Fallback Routing

> **Dành cho:** Owner module combo-fallback-routing, người duyệt nghiệp vụ/sản phẩm, dev các module api-gateway-translation và provider-connection-registry.
> **Đọc để:** biết module combo-fallback-routing phải làm gì, đúng thế nào là đúng, và phạm vi từng giai đoạn.
> **Nên đọc trước:** `docs/ARCHITECTURE.md`, `docs/Business-Document.md`, `docs/PRD.md`, `docs/specs/Technical-Spec-Combo-Pipeline-Fallback.md`, `docs/specs/Technical-Spec-Model-Combo-Cooldown.md`.
> **Cập nhật:** 2026-12-14 · **Trạng thái:** Nháp
> **Nguồn:** `docs/specs/Technical-Spec-Combo-Pipeline-Fallback.md` (v1.0, 2026-09-08); `docs/specs/Technical-Spec-Model-Combo-Cooldown.md` (v1.0, 2026-09-08); `docs/Business-Document.md` (v2.0); `docs/PRD.md` (v1.0); `docs/ARCHITECTURE.md`. Giả định (không có người duyệt nghiệp vụ trong phiên): module gộp combo routing + account fallback + per-combo model cooldown theo 2 spec đã nêu; số liệu SLA/chặn ngưỡng ngoài nguồn được đánh `[cần xác nhận]`.

## 1. Phạm vi

| | |
|---|---|
| **Trong phạm vi** | Nhận diện model là combo hay single model; chọn chiến lược combo (fallback/round-robin/fusion); sắp xếp/lọc candidate theo token-limit, cooldown, tier-routing, capability; thử lần lượt model/account cho đến khi thành công; fallback account trong cùng provider; cooldown model theo cặp (comboName, model) TTL 5 phút; xử lý fusion (panel song song + judge tổng hợp). |
| **Ngoài phạm vi** | Dịch format/gọi executor/stream translation (module api-gateway-translation); lưu trữ credential/OAuth/token refresh nội bộ provider (module provider-connection-registry); cấu hình UI dashboard (module dashboard-auth-access/usage-observability-sync); thuật toán nội bộ CMEM. |
| **Giai đoạn** | Đã triển khai (nguồn: Status Implemented ở cả 2 spec). Giai đoạn rollout kinh doanh: `[cần xác nhận]`. |

## 2. Thuật ngữ

| Thuật ngữ | Nghĩa trong hệ mới |
|---|---|
| Combo | Tên định danh một danh sách có thứ tự các `provider/model` được thử theo chiến lược (nguồn: Combo spec §1). |
| Fallback | Chiến lược thử model theo thứ tự cho đến khi một model thành công (nguồn: Combo spec §1, §5). |
| Round-robin | Chiến lược xoay điểm bắt đầu danh sách model theo trạng thái in-memory, có sticky limit (nguồn: Combo spec §5). |
| Fusion | Chiến lược gọi song song nhiều model panel rồi dùng judge model tổng hợp 1 câu trả lời (nguồn: Combo spec §5). |
| Account fallback | Vòng thử nhiều credential/account của cùng provider cho một model (nguồn: Combo spec §5). |
| Model cooldown (per-combo) | Bỏ qua model vừa lỗi trong cùng combo trong TTL 5 phút (nguồn: Model Combo Cooldown spec §1). |

## 3. Tác nhân

| Tác nhân | Là ai | Làm gì với module này |
|---|---|---|
| API client | Công cụ/SDK gọi `/v1/*` | Gửi request với `model` là tên combo hoặc `provider/model`. |
| Dashboard operator | Người cấu hình combo/strategy | Tạo/sửa combo, chọn strategy (qua API/dashboard module khác). |
| Module api-gateway-translation | Pipeline thực thi 1 model | Nhận request đã resolve và trả kết quả thành công/thất bại. |
| Module provider-connection-registry | Nguồn credential/provider | Cung cấp danh sách credential khả dụng theo provider. |

## 4. Yêu cầu nghiệp vụ

| Mã | Yêu cầu | Nguồn | Giai đoạn | Ghi chú |
|---|---|---|---|---|
| BR-COMBO-001 | Hệ thống phải nhận diện request đang nhắm tới combo hay model đơn dựa trên tên `model` client gửi. | Combo spec §1, §5 | Đã triển khai |  |
| BR-COMBO-002 | Khi request nhắm combo, hệ thống phải xác định chiến lược theo ưu tiên: override theo combo → `settings.comboStrategy` → `fallback`. | Combo spec §5 | Đã triển khai |  |
| BR-COMBO-003 | Hệ thống phải hỗ trợ chiến lược `fallback` (thử tuần tự theo thứ tự) cho combo. | Combo spec §1, §5 | Đã triển khai |  |
| BR-COMBO-004 | Hệ thống phải hỗ trợ chiến lược `round-robin` có sticky limit cho combo. | Combo spec §5 (bước 1) | Đã triển khai | Sticky limit mặc định/cấu hình: `[cần xác nhận]`. |
| BR-COMBO-005 | Hệ thống phải hỗ trợ chiến lược `fusion` (panel song song + judge tổng hợp) cho combo. | Combo spec §5 Component 4 | Đã triển khai |  |
| BR-COMBO-006 | Trước khi thử model trong combo fallback/round-robin, hệ thống phải áp dụng pipeline sắp xếp/lọc theo thứ tự: token-limit bypass → model cooldown filter → tier-routing → capability auto-switch. | Combo spec §5 (reorder pipeline) | Đã triển khai |  |
| BR-COMBO-007 | Bước token-limit bypass phải loại model không đủ max-input-token cho prompt ước lượng và không được làm rỗng danh sách (fail-open). | Combo spec §5 | Đã triển khai |  |
| BR-COMBO-008 | Bước cooldown filter phải bỏ qua model đã lỗi gần đây trong cùng combo theo TTL mặc định 5 phút và không được làm rỗng danh sách (fail-open). | Model Cooldown spec §1, §3, §5 | Đã triển khai | TTL mặc định 5 phút. |
| BR-COMBO-009 | Cooldown model phải có phạm vi theo cặp `(comboName, modelStr)`, không ảnh hưởng combo khác hoặc gọi model trực tiếp. | Model Cooldown spec §3 Goal 2, §5 | Đã triển khai |  |
| BR-COMBO-010 | Khi một model trong combo fallback/round-robin thất bại với lỗi đủ điều kiện fallback, hệ thống phải đánh dấu cooldown cho cặp combo/model (nếu cooldown bật) và thử model tiếp theo. | Combo spec §5, Cooldown spec §5 | Đã triển khai |  |
| BR-COMBO-011 | Bước tier-routing chỉ được sắp xếp lại (không loại) model theo chi phí/task-criticality khi được bật. | Combo spec §5 | Đã triển khai | Chính sách bật mặc định: `[cần xác nhận]`. |
| BR-COMBO-012 | Bước capability auto-switch phải ưu tiên model đáp ứng capability bắt buộc (vision/pdf/audioInput/videoInput) và không được loại model khỏi danh sách. | Combo spec §5, §3 Goal 3 | Đã triển khai |  |
| BR-COMBO-013 | Với mỗi model được chọn, hệ thống phải thử lần lượt các credential/account khả dụng của provider đó cho đến khi thành công hoặc hết account. | Combo spec §1, §5 Component 3 | Đã triển khai |  |
| BR-COMBO-014 | Khi tất cả account bị rate-limited, hệ thống phải trả lỗi 503 kèm `Retry-After` khi có thể xác định. | Combo spec §5 Component 3, §3 | Đã triển khai |  |
| BR-COMBO-015 | Khi lỗi không thuộc loại fallback-eligible, hệ thống phải trả lỗi ngay, không thử model/account tiếp theo. | Combo spec §5, §3 | Đã triển khai | Danh sách lỗi fallback-eligible: `[cần xác nhận: tham chiếu rule cấu hình]`. |
| BR-COMBO-016 | Với lỗi tạm thời 502/503/504 có cooldown ngắn (≤ 5 giây), hệ thống có thể chờ ngắn rồi thử tiếp model kế. | Combo spec §5 (try loop) | Đã triển khai | Ngưỡng 5 giây theo nguồn hiện tại. |
| BR-COMBO-017 | Khi tất cả model/account trong combo fallback/round-robin đều thất bại, hệ thống phải trả lỗi 503 (kèm `Retry-After` khi suy ra được). | Combo spec §3, §5 | Đã triển khai |  |
| BR-COMBO-018 | Chiến lược fusion phải gọi panel model song song (non-streaming cho panel), thu thập kết quả theo quorum/grace timeout, và dùng judge model tổng hợp câu trả lời cuối. | Combo spec §5 Component 4 | Đã triển khai | `minPanel>=2`, `stragglerGraceMs=8s`, `panelHardTimeoutMs=90s` theo nguồn. |
| BR-COMBO-019 | Fusion phải degrade an toàn: 0 câu trả lời panel thành công → lỗi 503; 1 câu trả lời → trả trực tiếp không gọi judge. | Combo spec §5 Component 4 | Đã triển khai |  |
| BR-COMBO-020 | Model cooldown không áp dụng cho fusion combo. | Combo spec §5, Cooldown spec §4 | Đã triển khai | Hành vi hiện tại; cần xác nhận chủ đích dài hạn. |

## 5. Luồng sử dụng

### UC-COMBO-01 — Gọi combo theo chiến lược fallback/round-robin

- **Tác nhân:** API client.
- **Điều kiện trước:** Combo tồn tại và có ít nhất 1 model; model có credential khả dụng.
- **Luồng chính:**
  1. Client gửi request với `model` là tên combo.
  2. Hệ thống nhận diện combo và xác định chiến lược.
  3. Hệ thống áp dụng reorder pipeline (token-limit → cooldown → tier-routing → capability).
  4. Hệ thống thử model đầu tiên; với mỗi model thử lần lượt account khả dụng.
  5. Nếu thành công, trả response cho client.
- **Ngoại lệ:**
  - Model lỗi fallback-eligible: đánh dấu cooldown (nếu bật), thử model/account tiếp.
  - Lỗi không fallback-eligible: trả lỗi ngay.
  - Tất cả rate-limited: trả 503 + `Retry-After`.
  - Tất cả model thất bại: trả 503.
- **Kết quả:** Client nhận response từ model/account đầu tiên thành công, hoặc lỗi 503/lỗi không fallback.
- **Thoả BR:** BR-COMBO-001, BR-COMBO-002, BR-COMBO-003, BR-COMBO-004, BR-COMBO-006, BR-COMBO-007, BR-COMBO-008, BR-COMBO-009, BR-COMBO-010, BR-COMBO-011, BR-COMBO-012, BR-COMBO-013, BR-COMBO-014, BR-COMBO-015, BR-COMBO-016, BR-COMBO-017.

### UC-COMBO-02 — Gọi combo theo chiến lược fusion

- **Tác nhân:** API client.
- **Điều kiện trước:** Combo fusion có >=2 model panel hợp lệ.
- **Luồng chính:**
  1. Client gửi request với combo fusion.
  2. Hệ thống gọi song song các panel model (non-streaming, bỏ tools/stream_options cho panel).
  3. Hệ thống thu thập kết quả theo quorum + grace timeout + hard timeout.
  4. Hệ thống gọi judge model tổng hợp câu trả lời từ các nguồn đã ẩn danh.
  5. Trả câu trả lời tổng hợp cho client.
- **Ngoại lệ:**
  - 0 panel thành công: trả 503.
  - 1 panel thành công: trả trực tiếp câu trả lời đó.
  - Panel chậm: bỏ qua sau grace/hard timeout nếu đã đủ quorum.
- **Kết quả:** Client nhận 1 câu trả lời tổng hợp hoặc kết quả degrade an toàn.
- **Thoả BR:** BR-COMBO-001, BR-COMBO-002, BR-COMBO-005, BR-COMBO-018, BR-COMBO-019, BR-COMBO-020.

## 6. Quy tắc nghiệp vụ

- Chiến lược mặc định là `fallback` khi không có override/setting (nguồn: Combo spec §5).
- Thứ tự reorder pipeline cố định: token-limit → cooldown → tier-routing → capability (nguồn: Combo spec §5).
- Token-limit và cooldown phải fail-open (không làm rỗng danh sách candidate) (nguồn: Combo spec §5, Cooldown spec §3).
- Cooldown key là `(comboName, modelStr)`; TTL mặc định 5 phút (nguồn: Cooldown spec §5).
- Chỉ lỗi fallback-eligible mới được thử tiếp model/account; lỗi khác trả ngay (nguồn: Combo spec §5).
- Fusion không áp dụng model cooldown/tier/token-limit routing như fallback loop (nguồn: Combo spec §5, Cooldown spec §4).
- Tên combo phải khớp `/^[a-zA-Z0-9_.\-]+$/` (nguồn: Combo spec §6).

## 7. Tiêu chí nghiệm thu

| Mã | Cho (Given) | Khi (When) | Thì (Then) | Thoả BR |
|---|---|---|---|---|
| AC-COMBO-001 | Combo có 2 model, model đầu trả lỗi fallback-eligible | Client gọi combo với strategy fallback | Hệ thống thử model thứ 2 và trả response nếu model thứ 2 thành công | BR-COMBO-001, BR-COMBO-002, BR-COMBO-003, BR-COMBO-010, BR-COMBO-013 |
| AC-COMBO-002 | Combo round-robin có sticky limit | Nhiều request liên tiếp tới cùng combo | Điểm bắt đầu model xoay theo quy tắc sticky/round-robin | BR-COMBO-004 |
| AC-COMBO-003 | Một model trong combo vừa bị đánh dấu cooldown | Request tiếp theo tới cùng combo trong TTL 5 phút | Model đó bị bỏ qua trong combo đó | BR-COMBO-008, BR-COMBO-009, BR-COMBO-010 |
| AC-COMBO-004 | Model vừa bị cooldown trong combo A | Request tới combo B hoặc gọi trực tiếp model đó | Model vẫn có thể được thử ở combo B/gọi trực tiếp | BR-COMBO-009 |
| AC-COMBO-005 | Tất cả model trong combo đang cooldown | Request tới combo | Hệ thống vẫn thử danh sách gốc (fail-open), không trả rỗng do cooldown | BR-COMBO-008 |
| AC-COMBO-006 | Request có yêu cầu capability vision/pdf/audioInput và có model phù hợp trong combo | Hệ thống sắp xếp candidate | Model đáp ứng capability bắt buộc được ưu tiên lên trước | BR-COMBO-012 |
| AC-COMBO-007 | Tất cả account của model bị rate-limited | Hệ thống thử model đó | Trả 503 kèm `Retry-After` khi có dữ liệu | BR-COMBO-014 |
| AC-COMBO-008 | Lỗi trả về không thuộc loại fallback-eligible | Hệ thống nhận lỗi | Trả lỗi ngay, không thử model/account tiếp | BR-COMBO-015 |
| AC-COMBO-009 | Tất cả model/account đều thất bại | Hệ thống xử lý combo fallback/round-robin | Trả 503 (có `Retry-After` nếu suy ra được) | BR-COMBO-017 |
| AC-COMBO-010 | Combo fusion có >=2 panel thành công | Client gọi combo fusion | Hệ thống trả 1 câu trả lời tổng hợp từ judge model | BR-COMBO-005, BR-COMBO-018 |
| AC-COMBO-011 | Combo fusion chỉ có 1 panel thành công | Client gọi combo fusion | Hệ thống trả trực tiếp câu trả lời panel đó, không gọi judge | BR-COMBO-019 |
| AC-COMBO-012 | Combo fusion không có panel nào thành công | Client gọi combo fusion | Hệ thống trả 503 | BR-COMBO-019 |

## 8. Dữ liệu

| Thực thể | Trường chính | Chứa PII? | Giữ bao lâu | Ghi chú |
|---|---|---|---|---|
| Combo | name, kind, danh sách model, strategy override (nếu có) | Không | `[cần xác nhận]` (đến khi bị xoá) | Lưu trong bảng combos (nguồn Combo spec §5). |
| Trạng thái xoay round-robin | comboName, index, consecutiveUseCount | Không | In-memory, mất khi restart | Không lưu DB (nguồn spec §5, §8). |
| Trạng thái cooldown model | comboName, modelStr, expiresAt | Không | TTL 5 phút, lazy-expire, in-memory | Không lưu DB (nguồn Cooldown spec §5, §8). |
| Kết quả thử model/account | model, provider, status, retry/fallback reason | Có thể (metadata gắn request) | `[cần xác nhận]` (chủ yếu console log) | Nguồn nói chưa có dashboard metric chuyên dụng. |

## 9. Tích hợp với module khác

| Hướng | Module | Hợp đồng / sự kiện | Dùng để | Trạng thái |
|---|---|---|---|---|
| Dùng | api-gateway-translation | Gọi `handleSingleModel` → `handleChatCore` | Thực thi gọi model đã chọn | Đã có |
| Dùng | provider-connection-registry | Lấy credential/provider/account khả dụng | Account fallback và refresh token | Đã có |
| Dùng | usage-observability-sync | `onModelError`/usage logging (nếu bật) | Ghi nhận lỗi/thống kê | Đã có (một phần) |
| Cung cấp | API client | Hành vi combo qua endpoint `/v1/*` | Fallback/fusion trong suốt với client | Đã có |

## 10. Đối chiếu hệ cũ

| Hành vi của hệ cũ | Nguồn | Hệ mới | Căn cứ |
|---|---|---|---|
| Không có hệ cũ được mô tả trong nguồn | Business-Document/PRD/Combo specs | Không áp dụng | Không áp dụng — nguồn không mô tả hệ thống cũ cần đối chiếu. |

## 11. Yêu cầu phi chức năng

| Hạng mục | Yêu cầu | Nguồn |
|---|---|---|
| Độ bền (resilience) | Request combo phải tiếp tục thử candidate hợp lệ khi gặp lỗi fallback-eligible; mục tiêu “zero-touch resilience” `[cần xác nhận: KPI đo lường]`. | Combo spec §3 |
| Độ trễ | Cooldown chờ transient 502/503/504 chỉ áp dụng khi `cooldownMs <= 5000ms`; không có SLO tổng thể `[cần xác nhận]`. | Combo spec §3, §5 |
| Tính đúng dữ liệu đầu vào | Capability auto-switch phải ưu tiên model phù hợp với vision/pdf/audioInput/videoInput. | Combo spec §3, §5 |
| Tính an toàn degrade | Cooldown filter/token-limit không được làm rỗng danh sách candidate. | Combo spec §3, Cooldown spec §3 |
| Bảo mật / PII | Không lưu credential trong module này; chỉ dùng credential do module provider-connection-registry cung cấp. | Combo spec §5 Security |
| Quan sát | Hiện chỉ log console (`COMBO`/`FUSION`); chưa có KPI fallback-rate dashboard `[cần xác nhận]`. | Combo spec §7, §11 |

## 12. Câu hỏi mở

| # | Câu hỏi | Hỏi ai | Chặn BR nào | Trạng thái / Quyết định |
|---|---|---|---|---|
| 1 | Có cần giới hạn số account thử tối đa? | Tech lead/Ops | BR-COMBO-013 | **Đã chốt:** Không giới hạn, giữ như hiện tại. |
| 2 | Có cần lưu lịch sử fallback/cooldown cho dashboard? | Product/Ops | BR-COMBO-010, BR-COMBO-017 | **Đã chốt:** Có, cần lưu. |
| 3 | Có áp dụng model cooldown cho fusion? | Product/Tech lead | BR-COMBO-020 | **Đã chốt:** Áp dụng cho fusion. |
| 4 | Sticky round-robin limit mặc định? | Product | BR-COMBO-004 | **Đã chốt:** Mặc định 1 request/sticky. |
| 5 | Danh sách lỗi “fallback-eligible” chốt ở đâu? | Tech lead | BR-COMBO-015 | **Đã chốt:** Trong docs/guide. |

## 13. Lịch sử thay đổi

- 2026-12-14 — Bản đầu, tạo từ `docs/specs/Technical-Spec-Combo-Pipeline-Fallback.md`, `docs/specs/Technical-Spec-Model-Combo-Cooldown.md`, `docs/Business-Document.md`, `docs/PRD.md`.
- 2026-12-14 — Cập nhật: chốt 5 câu hỏi mở (không giới hạn account, lưu lịch sử fallback/cooldown, cooldown áp dụng cho fusion, sticky 1 request, fallback-eligible docs trong docs/guide).
