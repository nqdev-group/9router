# BRD — token-saver-cmem: Token Saver & CMEM

> **Dành cho:** Owner module token-saver-cmem, người duyệt nghiệp vụ/sản phẩm, dev module api-gateway-translation.
> **Đọc để** biết module token-saver-cmem phải làm gì, đúng thế nào là đúng, và phạm vi từng giai đoạn.
> **Nên đọc trước:** `docs/guide/09-rtk-token-saver.md`, `docs/Business-Document.md` §1.3 (9,10), `docs/PRD.md` §5.7/5.8, `AGENTS.md` (mục “Token-saving engines”), `packages/cmem/AGENTS.md`.
> **Cập nhật:** 2026-12-14 · **Trạng thái:** Nháp
> **Nguồn:** `docs/guide/09-rtk-token-saver.md`; `docs/Business-Document.md` (v2.0); `docs/PRD.md` (v1.0); `AGENTS.md` (token-saving engines); `packages/cmem/AGENTS.md`. Giả định (không có người duyệt nghiệp vụ trong phiên): module gộp RTK/Headroom/Caveman/Ponytail/Response Cache/CMEM vì cùng mục tiêu giảm token/chi phí và cùng điểm chèn pipeline.

## 1. Phạm vi

| | |
|---|---|
| **Trong phạm vi** | Nén tool_result/text bằng RTK (filter, autodetect, batch, preprocess/prune); Caveman mode (inject system prompt); Ponytail mode; Headroom proxy nén ngoài (optional); Response Cache (LRU); CMEM (capture/inject context, opt-in); cấu hình bật/tắt mức độ. |
| **Ngoài phạm vi** | Điểm gọi hook trong pipeline (thuộc api-gateway-translation); dashboard UI chi tiết (usage-observability-sync/dashboard-auth-access); tính cost billing. |
| **Giai đoạn** | Đã triển khai (nguồn Business-Document §1.3: RTK/Headroom/Caveman/Ponytail Active; CMEM Active nhưng disabled by default). Phasing kinh doanh: `[cần xác nhận]`. |

## 2. Thuật ngữ

| Thuật ngữ | Nghĩa trong hệ mới |
|---|---|
| RTK | Runtime Token Kit: cơ chế nén `tool_result`/text trước khi gửi LLM (nguồn: guide 09). |
| Fail-open | Lỗi tối ưu không được chặn request; giữ nguyên dữ liệu gốc (nguồn: guide 09, AGENTS). |
| Caveman mode | Chế độ inject prompt để model trả lời ngắn gọn, giảm output tokens (nguồn: guide 09). |
| CMEM | Context Memory Engine: lưu/nhớ ngữ cảnh qua session và inject lại (nguồn: AGENTS, packages/cmem/AGENTS.md). |
| Headroom | Proxy nén ngoài qua endpoint `/v1/compress` (nguồn: AGENTS). |

## 3. Tác nhân

| Tác nhân | Là ai | Làm gì với module này |
|---|---|---|
| Operator | Người vận hành 9Router | Bật/tắt RTK/Caveman/Ponytail/CMEM/Response Cache, chọn intensity. |
| API client / agent | Gửi request qua 9Router | Được hưởng lợi giảm token; có thể tắt token saver theo header/request `[cần xác nhận]`. |
| Module api-gateway-translation | Pipeline | Gọi các hook token-saver theo thứ tự. |

## 4. Yêu cầu nghiệp vụ

| Mã | Yêu cầu | Nguồn | Giai đoạn | Ghi chú |
|---|---|---|---|---|
| BR-TSAVER-001 | Hệ thống phải nén nội dung `tool_result`/text phù hợp trước khi gửi upstream để giảm input token khi RTK bật. | guide 09; Business-Document §1.3#9 | Đã triển khai | Mục tiêu tiết kiệm 20-40% theo guide (con số marketing/ước lượng, không phải SLA). |
| BR-TSAVER-002 | RTK phải tự nhận diện loại nội dung và chọn filter phù hợp trước khi nén. | guide 09 “Auto-Detect Priority”, “Compression Flow” | Đã triển khai |  |
| BR-TSAVER-003 | RTK không được làm hỏng request: khi filter lỗi, output rỗng hoặc lớn hơn input thì phải giữ nguyên nội dung gốc. | guide 09 “Safety checks”; AGENTS “RTK fail-open” | Đã triển khai |  |
| BR-TSAVER-004 | RTK phải hỗ trợ các message shape chính của OpenAI/Claude/OpenAI Responses/Kiro. | guide 09 “Support tất cả message shapes” | Đã triển khai |  |
| BR-TSAVER-005 | Hệ thống phải cho phép cấu hình RTK (bật/tắt, intensity, min/max size, filters, dedup, code stripping). | guide 09 “Configuration” | Đã triển khai |  |
| BR-TSAVER-006 | Hệ thống phải hỗ trợ Caveman mode với nhiều mức intensity để giảm output token bằng prompt injection. | guide 09 “Caveman Mode”; AGENTS | Đã triển khai | 6 mức theo guide. |
| BR-TSAVER-007 | Hệ thống phải hỗ trợ Ponytail mode để giảm output/code verbosity theo mức cấu hình. | AGENTS “Ponytail” | Đã triển khai | Chi tiết mức: `[cần xác nhận: theo docs chi tiết]`. |
| BR-TSAVER-008 | Headroom (proxy nén ngoài) phải là tùy chọn và fail-open khi proxy lỗi/không khả dụng. | AGENTS “Headroom”; api-gateway-translation BR-APIGW-004 | Đã triển khai |  |
| BR-TSAVER-009 | Response Cache phải cache response theo key xác định (model/messages/temperature/max_tokens/top_p) với TTL/size giới hạn khi bật. | guide 09 “Response Cache” | Đã triển khai | TTL 5 phút, max 100 entries theo guide. |
| BR-TSAVER-010 | CMEM phải mặc định tắt và chỉ hoạt động khi được bật. | AGENTS; packages/cmem/AGENTS.md | Đã triển khai |  |
| BR-TSAVER-011 | Khi CMEM bật, hệ thống phải inject context phù hợp trước khi gọi upstream và capture observation sau response. | AGENTS “CMEM inject/capture”; packages/cmem/AGENTS.md | Đã triển khai |  |
| BR-TSAVER-012 | CMEM phải không lưu nội dung trong block private khi cấu hình loại trừ private content bật. | packages/cmem/AGENTS.md; cmem config defaults | Đã triển khai |  |

## 5. Luồng sử dụng

### UC-TSAVER-01 — Nén request trước khi gọi upstream
- **Tác nhân:** Module api-gateway-translation.
- **Điều kiện trước:** Request đã qua parse/translate bước phù hợp; RTK bật.
- **Luồng chính:** 1. Preprocess/prune body. 2. RTK autodetect filter cho từng segment/tool_result. 3. Áp filter an toàn. 4. Trả body đã nén (hoặc gốc nếu không nén được).
- **Ngoại lệ:** Filter lỗi/output không hợp lệ → giữ nguyên.
- **Kết quả:** Request gửi upstream nhỏ hơn hoặc giữ nguyên.
- **Thoả BR:** BR-TSAVER-001, BR-TSAVER-002, BR-TSAVER-003, BR-TSAVER-004.

### UC-TSAVER-02 — Inject prompt tiết kiệm output
- **Tác nhân:** Module api-gateway-translation.
- **Điều kiện trước:** Caveman/Ponytail bật.
- **Luồng chính:** 1. Chọn prompt theo mode/level. 2. Inject vào system prompt theo format. 3. Gửi request.
- **Ngoại lệ:** Format không hỗ trợ field cụ thể → xử lý theo logic formatter fail-safe `[cần xác nhận]`.
- **Kết quả:** Model nhận instruction trả lời ngắn gọn.
- **Thoả BR:** BR-TSAVER-006, BR-TSAVER-007.

## 6. Quy tắc nghiệp vụ
- RTK chỉ nén khi đạt ngưỡng min size và không vượt max size (nguồn: guide 09).
- Không trả output rỗng/lớn hơn input sau nén (nguồn: guide 09).
- CMEM mặc định disabled (nguồn: AGENTS).
- Hook tối ưu phải fail-open (nguồn: AGENTS, api-gateway-translation BR-APIGW-004).

## 7. Tiêu chí nghiệm thu

| Mã | Cho (Given) | Khi (When) | Thì (Then) | Thoả BR |
|---|---|---|---|---|
| AC-TSAVER-001 | RTK bật và tool_result có nội dung nén được (vd git diff/log lớn) | Request đi qua pipeline | Nội dung được nén và kích thước output <= input | BR-TSAVER-001, BR-TSAVER-003 |
| AC-TSAVER-002 | RTK bật nhưng filter gặp lỗi | Request đi qua pipeline | Request vẫn tiếp tục với nội dung gốc | BR-TSAVER-003 |
| AC-TSAVER-003 | RTK bật với message shape OpenAI/Claude/Responses/Kiro | Request có tool_result tương ứng | Hệ thống nhận diện và xử lý đúng shape | BR-TSAVER-004 |
| AC-TSAVER-004 | Caveman bật ở một level | Request đi qua pipeline | System prompt caveman được inject theo format | BR-TSAVER-006 |
| AC-TSAVER-005 | Headroom bật nhưng proxy không khả dụng | Request đi qua pipeline | Request vẫn tiếp tục không bị chặn | BR-TSAVER-008 |
| AC-TSAVER-006 | Response Cache bật và request lặp lại cùng key | Client gửi request giống nhau trong TTL | Hệ thống có thể trả response cache `[cần xác nhận: điều kiện cache hit]` | BR-TSAVER-009 |
| AC-TSAVER-007 | CMEM tắt | Request đi qua pipeline | Không inject/capture CMEM | BR-TSAVER-010 |
| AC-TSAVER-008 | CMEM bật | Request hoàn tất | Context được inject trước gọi upstream và observation được capture sau response | BR-TSAVER-011 |

## 8. Dữ liệu

| Thực thể | Trường chính | Chứa PII? | Giữ bao lâu | Ghi chú |
|---|---|---|---|---|
| Cấu hình token-saver | rtkEnabled, rtkConfig, cavemanEnabled, ponytailEnabled, responseCacheEnabled, cmemEnabled | Không | `[cần xác nhận]` | Lưu trong settings. |
| CMEM observation/session/cache | summary, content hash, session, timestamps | Có thể (nội dung hội thoại) | Theo cấu hình retention `[cần xác nhận]` | CMEM tables. |
| Response cache entry | key hash, response, createdAt | Có thể | TTL 5 phút (nguồn guide 09) | In-memory. |

## 9. Tích hợp với module khác

| Hướng | Module | Hợp đồng / sự kiện | Dùng để | Trạng thái |
|---|---|---|---|---|
| Dùng bởi | api-gateway-translation | Hook gọi compress/inject/capture | Giảm token trong pipeline | Đã có |
| Dùng | dashboard-auth-access | Quyền cập nhật settings | Bật/tắt cấu hình | Đã có |

## 10. Đối chiếu hệ cũ

| Hành vi của hệ cũ | Nguồn | Hệ mới | Căn cứ |
|---|---|---|---|
| Không có hệ cũ được mô tả | Business-Document/PRD | Không áp dụng | Không áp dụng. |

## 11. Yêu cầu phi chức năng

| Hạng mục | Yêu cầu | Nguồn |
|---|---|---|
| Hiệu quả token | RTK mục tiêu giảm 20-40% input token (ước lượng), Caveman có thể giảm output token theo level (ước lượng). | guide 09; AGENTS |
| Độ an toàn | Fail-open cho mọi hook tối ưu. | guide 09; AGENTS |
| Bảo mật / PII | CMEM có thể chứa dữ liệu hội thoại; phải tôn trọng excludePrivateContent và policy lưu trữ `[cần xác nhận]`. | packages/cmem/AGENTS.md |
| Hiệu năng | Không có SLO độ trễ hook `[cần xác nhận]`. | Không có nguồn |

## 12. Câu hỏi mở

| # | Câu hỏi | Hỏi ai | Chặn BR nào | Trạng thái / Quyết định |
|---|---|---|---|---|
| 1 | Mức tiết kiệm token mục tiêu vận hành? | Product/Ops | BR-TSAVER-001, BR-TSAVER-006 | **Đã chốt:** RTK 20-40% input, Caveman 30-65% output. |
| 2 | Chính sách cho phép/tắt CMEM theo môi trường nhạy cảm? | Security/Product | BR-TSAVER-010, BR-TSAVER-012 | **Đã chốt:** CMEM tắt mặc định, bật thủ công. |
| 3 | Response cache áp dụng cho mọi provider/loại request? | Tech lead | BR-TSAVER-009 | **Đã chốt:** Áp dụng cho tất cả. |

## 13. Lịch sử thay đổi

- 2026-12-14 — Bản đầu, tạo từ `docs/guide/09-rtk-token-saver.md`, `docs/Business-Document.md`, `docs/PRD.md`, `AGENTS.md`, `packages/cmem/AGENTS.md`.
- 2026-12-14 — Cập nhật: chốt 3 câu hỏi mở (mục tiêu token RTK 20-40%/Caveman 30-65%, CMEM tắt mặc định bật thủ công, response cache áp dụng cho tất cả).
