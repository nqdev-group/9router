# BRD — api-gateway-translation: Cổng API & Dịch format

> **Dành cho:** Owner module api-gateway-translation, người duyệt nghiệp vụ/sản phẩm, dev các module combo-fallback-routing và provider-connection-registry.
> **Đọc để:** biết module api-gateway-translation phải làm gì, đúng thế nào là đúng, và phạm vi từng giai đoạn.
> **Nên đọc trước:** `docs/ARCHITECTURE.md`, `docs/Business-Document.md`, `docs/PRD.md`, `docs/specs/Technical-Spec-SSE-Translation-Streaming.md`.
> **Cập nhật:** 2026-12-14 · **Trạng thái:** Nháp
> **Nguồn:** `docs/specs/Technical-Spec-SSE-Translation-Streaming.md` (v1.0, 2026-09-08, reverse-engineered); `docs/Business-Document.md` (v2.0, 2026-09-08); `docs/PRD.md` (v1.0, 2026-09-08); `docs/ARCHITECTURE.md`. Giả định (không có người duyệt nghiệp vụ trong phiên): phạm vi module lấy theo ranh giới “SSE Translation & Streaming Pipeline” trong spec; các con số SLA/sản lượng không nêu trong nguồn được đánh `[cần xác nhận]`.

## 1. Phạm vi

| | |
|---|---|
| **Trong phạm vi** | Tiếp nhận request tương thích OpenAI/Claude/Gemini/Codex Responses qua `/v1/*` và `/v1beta/*`; nhận diện format nguồn; dịch request sang format provider đích (OpenAI làm pivot, có direct route cho cặp lossy); điều phối executor gọi upstream; dịch response (SSE/JSON) về đúng format client; retry 1 lần khi 401/403 với provider hỗ trợ refresh token; điểm chèn hook tiết kiệm token trong pipeline (thứ tự, fail-open) — phần nội bộ hook thuộc module token-saver-cmem. |
| **Ngoài phạm vi** | Chọn combo/account và fallback giữa model/account (module combo-fallback-routing); quản lý credential/provider registry/pricing (module provider-connection-registry); logic nội bộ nén/token-saving/CMEM (module token-saver-cmem); dashboard/API quản trị (module dashboard-auth-access, usage-observability-sync). |
| **Giai đoạn** | Đã triển khai (theo nguồn: “Status: Implemented”). Không có nguồn ghi giai đoạn MVP/post-MVP riêng cho module này; chi tiết giai đoạn: `[cần xác nhận]`. |

## 2. Thuật ngữ

| Thuật ngữ | Nghĩa trong hệ mới |
|---|---|
| Pivot format | Format trung gian OpenAI dùng để dịch giữa format nguồn và format đích khi không có direct route (nguồn: SSE-Translation-Streaming spec §1, §5). |
| Direct route | Cặp dịch `source:target` được đăng ký trực tiếp, bỏ qua double-hop qua OpenAI (nguồn: spec §3, §5). |
| Executor | Thành phần thực hiện HTTP call lên upstream provider; có `DefaultExecutor` và executor chuyên biệt theo provider (nguồn: spec §5). |
| Fail-open | Khi hook tối ưu lỗi, trả về body gốc/không ném lỗi, không chặn request (nguồn: spec §3, §5). |
| Provider-agnostic | Pipeline không phụ thuộc combo/account/dashboard; chỉ xử lý model đã resolve + credentials (nguồn: spec §1). |

## 3. Tác nhân

| Tác nhân | Là ai | Làm gì với module này |
|---|---|---|
| API client | Công cụ/SDK tương thích OpenAI, Claude Messages, Gemini, Codex Responses (vd. Claude Code, Codex CLI, Cursor, Cline — nguồn: Business-Document §1.4) | Gửi request chat/compat tới `/v1/*`, `/v1beta/*` và nhận response cùng format đã gửi. |
| Module combo-fallback-routing | Module nội bộ gọi `handleChatCore` sau khi resolve model/credential | Cung cấp body, modelInfo, credentials và nhận kết quả/stream. |
| Upstream AI provider | Dịch vụ AI bên ngoài (40+ provider theo nguồn Business-Document §1.1) | Nhận request đã dịch và trả response/stream theo format provider. |
| Operator hệ thống | Người vận hành 9Router | Bật/tắt các hook qua cấu hình (RTK/Headroom/Caveman/Ponytail/CMEM/Privacy) — cơ chế cấu hình thuộc module khác; pipeline phải tôn trọng cấu hình được truyền vào. |

## 4. Yêu cầu nghiệp vụ

| Mã | Yêu cầu | Nguồn | Giai đoạn | Ghi chú |
|---|---|---|---|---|
| BR-APIGW-001 | Hệ thống phải tiếp nhận request từ client ở các dialect được hỗ trợ (OpenAI Chat Completions, Claude Messages, Gemini, Codex Responses) qua bề mặt API tương thích và xử lý qua cùng một pipeline. | Business-Document §1.1, §1.3#1; PRD §5.1; spec §1 | Đã triển khai | Danh sách endpoint/dialect đầy đủ: `[cần xác nhận: danh sách chốt theo tài liệu vận hành]`. |
| BR-APIGW-002 | Pipeline phải xác định model/provider đích từ thông tin model đã resolve trước khi dịch và gọi upstream. | spec §5 (bước 1) | Đã triển khai | Input modelInfo/credentials do module combo-fallback-routing cung cấp. |
| BR-APIGW-003 | Trước khi dịch request, pipeline phải chạy chuỗi hook tiền xử lý theo thứ tự cố định: Privacy → RTK → Headroom → Caveman → Ponytail → CMEM inject. | spec §5 (bước 2); root AGENTS “Token-saving engines” | Đã triển khai | Nội bộ từng hook thuộc module token-saver-cmem; thứ tự là hợp đồng của pipeline. |
| BR-APIGW-004 | Mọi hook tiền xử lý phải fail-open: khi hook lỗi hoặc không khả dụng, pipeline phải dùng body gốc và tiếp tục request. | spec §3 Goal 2, §5, §8 | Đã triển khai | Không có hành vi fail-closed cho hook tối ưu. |
| BR-APIGW-005 | Pipeline phải dịch request từ format nguồn sang format provider đích bằng OpenAI pivot khi không có direct route cho cặp `source:target`. | spec §3 Goal 1, §5 (bước 4) | Đã triển khai |  |
| BR-APIGW-006 | Pipeline phải ưu tiên direct route đã đăng ký cho đúng cặp `source:target` trước khi dùng pivot OpenAI. | spec §3, §5 (bước 4), §8 | Đã triển khai | Dùng cho cặp lossy/fragile theo quyết định kỹ thuật đã có. |
| BR-APIGW-007 | Pipeline phải chọn executor theo provider và dùng `DefaultExecutor` khi provider không có executor chuyên biệt. | spec §5 (bước 3, Component 4) | Đã triển khai |  |
| BR-APIGW-008 | Pipeline phải gửi request đã dịch tới upstream provider và hỗ trợ cả response dạng stream và JSON theo khả năng của luồng xử lý. | spec §5 (bước 5) | Đã triển khai |  |
| BR-APIGW-009 | Khi upstream trả 401/403 cho provider hỗ trợ refresh token, pipeline phải thử refresh credential và retry đúng 1 lần với token mới trước khi trả lỗi. | spec §3 Goal 3, §5 (bước 6), §5 Workflow “401/403 refresh-and-retry” | Đã triển khai |  |
| BR-APIGW-010 | Pipeline phải dịch response/stream từ format provider về đúng format client gốc. | spec §1, §5 (bước 7) | Đã triển khai |  |
| BR-APIGW-011 | Với request streaming, client phải nhận các chunk theo format client gốc trong suốt quá trình stream. | spec §5 Workflow “Chat completion, format translation + streaming” | Đã triển khai |  |
| BR-APIGW-012 | Pipeline phải ghi nhận usage sau khi request hoàn tất (hoặc khi có dữ liệu usage cuối stream) theo cơ chế logging của hệ thống. | spec §5 (bước 8), §5 Data Model | Đã triển khai | Chi tiết trường usage thuộc module usage-observability-sync. |
| BR-APIGW-013 | Pipeline phải hỗ trợ đăng ký translator mới theo cơ chế registry; translator phải được import vào registry để có hiệu lực. | spec §5 Component 2 | Đã triển khai | Ràng buộc kỹ thuật vận hành, ghi nhận vì ảnh hưởng đến khả năng mở rộng. |
| BR-APIGW-014 | Hệ thống phải giữ nguyên tính đúng của request khi tối ưu token không chạy được (bao gồm trường hợp proxy nén ngoài không khả dụng). | spec §3 Goal 2, §5 Component 3 (Headroom fail-open) | Đã triển khai |  |

## 5. Luồng sử dụng

### UC-APIGW-01 — Chat completion qua pipeline dịch format (streaming)

- **Tác nhân:** API client.
- **Điều kiện trước:** Request có model đã được resolve ở tầng gọi (module combo-fallback-routing); provider/credential hợp lệ được truyền vào pipeline.
- **Luồng chính:**
  1. Client gửi request chat ở format nguồn (ví dụ OpenAI) tới endpoint tương thích.
  2. Pipeline resolve provider/model và chạy chuỗi hook tiền xử lý (fail-open).
  3. Pipeline dịch request sang format provider đích (direct route nếu có, ngược lại qua OpenAI pivot).
  4. Executor gọi upstream provider và nhận stream/response.
  5. Pipeline dịch từng chunk/response về format nguồn của client.
  6. Client nhận response/stream theo format đã gửi; pipeline ghi nhận usage.
- **Ngoại lệ:**
  - Hook tiền xử lý lỗi: pipeline bỏ qua kết quả hook, dùng body gốc, tiếp tục bước tiếp theo.
  - Upstream trả 401/403 và provider hỗ trợ refresh: pipeline refresh credential, retry 1 lần; nếu refresh/retry vẫn lỗi, trả lỗi về tầng gọi.
  - Không có direct route: pipeline dùng pivot OpenAI.
- **Kết quả:** Client nhận response đúng format nguồn; request không bị chặn bởi lỗi hook tối ưu.
- **Thoả BR:** BR-APIGW-001, BR-APIGW-002, BR-APIGW-003, BR-APIGW-004, BR-APIGW-005, BR-APIGW-006, BR-APIGW-007, BR-APIGW-008, BR-APIGW-010, BR-APIGW-011, BR-APIGW-012, BR-APIGW-014.

### UC-APIGW-02 — Retry sau lỗi xác thực upstream

- **Tác nhân:** Pipeline (hệ thống), thay mặt API client.
- **Điều kiện trước:** Request đã được gửi tới upstream; provider có cơ chế refresh credential.
- **Luồng chính:**
  1. Executor nhận lỗi 401/403 từ upstream.
  2. Pipeline kiểm tra provider có hỗ trợ refresh.
  3. Pipeline refresh credential.
  4. Pipeline retry đúng 1 lần với credential mới.
  5. Nếu thành công, pipeline tiếp tục dịch response về client.
- **Ngoại lệ:**
  - Provider không hỗ trợ refresh: trả lỗi về tầng gọi.
  - Refresh thất bại hoặc retry lần 2 vẫn lỗi: trả lỗi về tầng gọi để module combo-fallback-routing quyết định fallback account/model.
- **Kết quả:** Lỗi 401/403 tạm thời được tự phục hồi trong 1 lần retry khi refresh thành công.
- **Thoả BR:** BR-APIGW-009.

## 6. Quy tắc nghiệp vụ

- Thứ tự hook tiền xử lý là cố định: Privacy → RTK → Headroom → Caveman → Ponytail → CMEM inject (nguồn: spec §5).
- Hook tiền xử lý không được chặn request; lỗi hook phải được xử lý theo fail-open (nguồn: spec §3, §8).
- Khi có direct route cho cặp `source:target`, pipeline dùng direct route; chỉ khi không có mới dùng OpenAI pivot (nguồn: spec §5).
- Retry do lỗi 401/403 chỉ thực hiện tối đa 1 lần sau khi refresh credential thành công (nguồn: spec §3, §5).
- Pipeline là provider-agnostic: không chứa logic chọn combo/account/dashboard (nguồn: spec §1).
- Một số trường có thể mất khi đi qua OpenAI pivot (thinking/reasoning, ảnh non-base64, tool ids, `is_error`, audio, `tool_choice:"none"`); đây là hạn chế đã biết, giảm thiểu bằng direct route cho cặp fragile (nguồn: spec §4, §8). Mức chấp nhận business cho từng trường: `[cần xác nhận]`.

## 7. Tiêu chí nghiệm thu

| Mã | Cho (Given) | Khi (When) | Thì (Then) | Thoả BR |
|---|---|---|---|---|
| AC-APIGW-001 | Một request chat hợp lệ ở format OpenAI và model đích thuộc provider dùng format khác | Client gửi request qua endpoint tương thích | Hệ thống trả response/stream về đúng format OpenAI cho client | BR-APIGW-001, BR-APIGW-010, BR-APIGW-011 |
| AC-APIGW-002 | Một request có model/provider đã resolve | Pipeline xử lý request | Pipeline thực hiện dịch request trước khi executor gọi upstream | BR-APIGW-002, BR-APIGW-005, BR-APIGW-008 |
| AC-APIGW-003 | Có direct route đăng ký cho cặp `source:target` | Pipeline dịch request/response cho cặp đó | Pipeline dùng direct route và không bắt buộc đi qua pivot OpenAI cho cặp đó | BR-APIGW-006 |
| AC-APIGW-004 | Không có direct route cho cặp `source:target` | Pipeline dịch request | Pipeline dịch theo chuỗi `source → OpenAI → target` | BR-APIGW-005 |
| AC-APIGW-005 | Một hook tiền xử lý (RTK/Headroom/Caveman/Ponytail/CMEM/Privacy) ném lỗi hoặc không khả dụng | Pipeline xử lý request | Request vẫn tiếp tục với body gốc/không có tối ưu của hook đó; client không nhận lỗi do hook gây ra | BR-APIGW-003, BR-APIGW-004, BR-APIGW-014 |
| AC-APIGW-006 | Upstream trả 401/403 và provider hỗ trợ refresh credential | Pipeline nhận lỗi xác thực | Pipeline refresh credential và retry tối đa 1 lần; nếu retry thành công client nhận response bình thường | BR-APIGW-009 |
| AC-APIGW-007 | Upstream trả 401/403 và refresh credential thất bại | Pipeline xử lý lỗi xác thực | Pipeline không retry vô hạn và trả lỗi về tầng gọi | BR-APIGW-009 |
| AC-APIGW-008 | Request streaming hoàn tất | Stream kết thúc | Hệ thống ghi nhận usage cho request đó | BR-APIGW-012 |
| AC-APIGW-009 | Provider không có executor chuyên biệt | Pipeline chọn executor | Pipeline dùng `DefaultExecutor` để gọi upstream | BR-APIGW-007 |
| AC-APIGW-010 | Request cần dịch response dạng stream | Upstream trả chunk liên tục | Mỗi chunk được dịch về format client trước khi gửi cho client | BR-APIGW-010, BR-APIGW-011 |

## 8. Dữ liệu

| Thực thể | Trường chính | Chứa PII? | Giữ bao lâu | Ghi chú |
|---|---|---|---|---|
| Request tương thích LLM | model, messages/input, tham số stream/tool, định danh phiên (nếu có) | Có thể (nội dung người dùng/khách hàng gửi vào prompt) | `[cần xác nhận: không nêu trong nguồn]` | Dữ liệu xử lý trong bộ nhớ; chỉ log theo cấu hình hệ thống. |
| Response/stream chunk | nội dung trả về, usage, trạng thái kết thúc | Có thể (nội dung model sinh ra, có thể chứa dữ liệu nhạy cảm từ prompt) | `[cần xác nhận: không nêu trong nguồn]` | Có thể được ghi chi tiết khi bật observability/request logs (thuộc module usage-observability-sync). |
| Thông tin định tuyến đã resolve | provider, model đích, format nguồn/đích, thông tin credential cần dùng | Có thể (định danh tài khoản/metadata kết nối) | `[cần xác nhận]` | Credential chi tiết thuộc module provider-connection-registry. |
| Nhật ký usage | provider/model, token prompt/completion, thời gian, trạng thái request | Có thể (metadata gắn với hoạt động người dùng/hệ thống) | `[cần xác nhận]` | Thuộc module usage-observability-sync; module này chỉ phát sinh dữ liệu đầu vào. |

## 9. Tích hợp với module khác

| Hướng | Module | Hợp đồng / sự kiện | Dùng để | Trạng thái |
|---|---|---|---|---|
| Cung cấp | combo-fallback-routing | Gọi `handleChatCore(body, modelInfo, credentials, ...)` (nội bộ) | Thực thi 1 lần gọi model đã chọn | Đã có |
| Dùng | token-saver-cmem | Hook chain: Privacy/RTK/Headroom/Caveman/Ponytail/CMEM inject + CMEM capture | Tối ưu token và chèn ngữ cảnh | Đã có |
| Dùng | provider-connection-registry | Thông tin provider format/executor/refresh capability/credentials | Dịch và gọi đúng upstream | Đã có |
| Dùng | usage-observability-sync | Ghi usage/request log | Theo dõi chi phí và vận hành | Đã có |
| Cung cấp | API client bên ngoài | Endpoint `/v1/*`, `/v1beta/*` (OpenAI-compatible surface) | Gửi request và nhận response | Đã có |

## 10. Đối chiếu hệ cũ

| Hành vi của hệ cũ | Nguồn | Hệ mới | Căn cứ |
|---|---|---|---|
| Không có hệ cũ được mô tả trong nguồn | `docs/PRD.md` §2, `docs/Business-Document.md` | Không áp dụng | Không áp dụng — nguồn không mô tả hệ thống cũ cần đối chiếu; 9Router là hệ thống đang được mô tả. |

## 11. Yêu cầu phi chức năng

| Hạng mục | Yêu cầu | Nguồn |
|---|---|---|
| Sản lượng / độ trễ | p95 < 5 giây; tỷ lệ lỗi < 5% | Quyết định owner (2026-12-14) |
| Độ ổn định hook tối ưu | Hook tối ưu phải fail-open; lỗi hook không được làm hỏng request (mức đo định lượng: `[cần xác nhận]`). | spec §3, §8 |
| Phục hồi xác thực | Lỗi 401/403 có refresh phải chỉ retry 1 lần sau refresh thành công; không retry vô hạn. | spec §3, §5 |
| Khả năng mở rộng format/provider | Thêm provider/format mới không yêu cầu ma trận chuyển đổi NxM; cần translator tới/từ OpenAI hoặc direct route khi cần. | spec §3 Goal 1 |
| Tương thích streaming | Response streaming phải giữ đúng format client gốc theo từng chunk. | spec §5 Workflow |
| Bảo mật / PII | Prompt/response có thể chứa PII; không log full body mặc định; chỉ log khi bật observability. Headroom (nếu bật) làm dữ liệu đi qua hop ngoài trước khi tới provider. | Quyết định owner (2026-12-14) |
| Quan sát | Cần metric hóa tỷ lệ hook fail-open/degrade (RTK/Headroom/...) trên dashboard. | Quyết định owner (2026-12-14) |

## 12. Câu hỏi mở

| # | Câu hỏi | Hỏi ai | Chặn BR nào | Trạng thái / Quyết định |
|---|---|---|---|---|
| 1 | Danh sách endpoint/dialect nào là cam kết public? | Owner sản phẩm/API | BR-APIGW-001 | **Đã chốt:** Chỉ giữ danh sách hiện tại, không mở rộng. |
| 2 | SLO/SLA cho độ trễ và tỷ lệ lỗi? | Owner sản phẩm + vận hành | BR-APIGW-008, BR-APIGW-010, BR-APIGW-011 | **Đã chốt:** p95 < 5 giây; tỷ lệ lỗi < 5%. |
| 3 | Các trường bị lossy qua OpenAI pivot có mức chấp nhận business nào? | Owner sản phẩm + dev module | BR-APIGW-005, BR-APIGW-006 | **Đã chốt:** Giảm lossy tối đa, thêm direct route cho tất cả cặp lossy. |
| 4 | Chính sách lưu/ẩn PII trong prompt/response logs? | Security/Owner vận hành | BR-APIGW-012, BR-APIGW-014 | **Đã chốt:** Không log full body mặc định; chỉ log khi bật observability. |
| 5 | Có cần metric hóa tỷ lệ hook fail-open/degrade trên dashboard? | Owner vận hành/sản phẩm | BR-APIGW-004, BR-APIGW-014 | **Đã chốt:** Có, cần metric. |

## 13. Lịch sử thay đổi

- 2026-12-14 — Bản đầu, tạo từ tài liệu `docs/specs/Technical-Spec-SSE-Translation-Streaming.md`, `docs/Business-Document.md`, `docs/PRD.md`, `docs/ARCHITECTURE.md`.
- 2026-12-14 — Cập nhật: chốt 5 câu hỏi mở (endpoint public, SLO p95<5s/lỗi<5%, giảm lossy tối đa, PII không log full body, metric hook fail-open).
