# PRD — api-gateway-translation: Cổng API & Dịch format

> **Cập nhật:** 2026-12-14 · **Trạng thái:** Nháp
> **BRD liên kết:** [docs/brd/api-gateway-translation.md](../brd/api-gateway-translation.md)

## 1. Tổng quan sản phẩm
9Router cung cấp một cổng API tương thích (OpenAI/Claude/Gemini/Codex Responses) để client gửi request một lần và nhận response đúng format gốc, dù upstream provider dùng format khác. Module này là pipeline lõi xử lý dịch format + streaming + retry refresh 401/403; giá trị cốt lõi là giảm tích hợp NxM và giữ request hoạt động ổn định khi có tối ưu token/hook lỗi (nguồn: `docs/specs/Technical-Spec-SSE-Translation-Streaming.md`, `docs/PRD.md`).

## 2. Persona & vai trò người dùng
| Persona | Mục tiêu | Ngữ cảnh dùng |
|---|---|---|
| API client developer / agent operator | Kết nối tool (Claude Code, Codex CLI, Cursor, Cline...) vào 1 endpoint ổn định | Gửi request chat/streaming qua `/v1/*` |
| Operator self-host | Hệ thống chạy ổn định, không vỡ vì hook tối ưu | Vận hành 9Router local/VPS |
| Developer mở rộng provider/format | Thêm provider/translator mới với chi phí thấp | Bảo trì engine `open-sse/` |

## 3. Phạm vi sản phẩm (khớp BRD mục 1)
- Trong phạm vi: nhận request multi-dialect, resolve model/provider, chạy hook chain fail-open, dịch request (direct route hoặc OpenAI pivot), gọi executor, dịch response/stream về client, retry 1 lần sau refresh 401/403, ghi usage.
- Ngoài phạm vi: chọn combo/account fallback (combo-fallback-routing), quản lý credential/pricing/registry (provider-connection-registry), nội bộ token-saver/CMEM (token-saver-cmem), UI dashboard.

## 4. Luồng chính
(Trỏ tới UC-APIGW-01, UC-APIGW-02 của BRD, không chép lại)

[CHÈN SƠ ĐỒ: luồng chat completion dịch format + streaming — loại: sequence]

## 5. User story & yêu cầu chức năng

### 5.1 Tiếp nhận & định tuyến format
| Mã | User story (Là <vai trò>, tôi muốn <việc>, để <giá trị>) | Thoả BR | Tiêu chí nghiệm thu (mã AC của BRD) |
|---|---|---|---|
| FR-APIGW-001 | Là API client, tôi muốn gửi request ở format tôi đang dùng (OpenAI/Claude/Gemini/Codex Responses) tới một endpoint tương thích, để không phải đổi tích hợp theo từng provider. | BR-APIGW-001 | AC-APIGW-001 |
| FR-APIGW-002 | Là hệ thống, tôi muốn xác định provider/model đích từ model đã resolve trước khi dịch, để request được gửi đúng upstream. | BR-APIGW-002 | AC-APIGW-002 |

**Màn hình/biểu mẫu:** Không áp dụng (API module).
**Trường dữ liệu & quy tắc kiểm tra:** `model` bắt buộc (theo PRD §4.2); body theo dialect client; chi tiết schema từng endpoint: `[cần xác nhận]`.
**Ngoại lệ & thông báo lỗi:** Lỗi xác thực/định tuyến trả về tầng gọi (chi tiết mã lỗi: `[cần xác nhận]`).

### 5.2 Hook tiền xử lý fail-open
| Mã | User story (Là <vai trò>, tôi muốn <việc>, để <giá trị>) | Thoả BR | Tiêu chí nghiệm thu (mã AC của BRD) |
|---|---|---|---|
| FR-APIGW-003 | Là operator, tôi muốn pipeline chạy các hook tối ưu token theo thứ tự cố định, để hành vi tối ưu nhất quán. | BR-APIGW-003 | AC-APIGW-005 |
| FR-APIGW-004 | Là API client, tôi muốn request vẫn thành công khi hook tối ưu lỗi, để tối ưu không làm hỏng chức năng chính. | BR-APIGW-004, BR-APIGW-014 | AC-APIGW-005 |

**Màn hình/biểu mẫu:** Không áp dụng.
**Trường dữ liệu & quy tắc kiểm tra:** Cờ cấu hình hook (rtk/headroom/caveman/ponytail/cmem/privacy) do tầng cấu hình truyền vào; pipeline không được throw lỗi hook ra ngoài.
**Ngoại lệ & thông báo lỗi:** Hook lỗi/proxy ngoài không khả dụng → bỏ qua hook, dùng body gốc.

### 5.3 Dịch request/response
| Mã | User story (Là <vai trò>, tôi muốn <việc>, để <giá trị>) | Thoả BR | Tiêu chí nghiệm thu (mã AC của BRD) |
|---|---|---|---|
| FR-APIGW-005 | Là hệ thống, tôi muốn dịch request qua OpenAI pivot khi không có direct route, để hỗ trợ nhiều cặp format mà không cần ma trận NxM. | BR-APIGW-005 | AC-APIGW-004 |
| FR-APIGW-006 | Là hệ thống, tôi muốn dùng direct route cho cặp `source:target` đã đăng ký, để giảm mất dữ liệu ở cặp lossy. | BR-APIGW-006 | AC-APIGW-003 |
| FR-APIGW-007 | Là API client, tôi muốn response/stream được dịch về đúng format tôi đã gửi, để client không cần hiểu format upstream. | BR-APIGW-010, BR-APIGW-011 | AC-APIGW-001, AC-APIGW-010 |
| FR-APIGW-008 | Là developer mở rộng, tôi muốn translator mới có hiệu lực qua registry, để thêm format/provider theo quy ước thống nhất. | BR-APIGW-013 | `[cần xác nhận: test nghiệm thu cho quy trình đăng ký translator]` |

**Màn hình/biểu mẫu:** Không áp dụng.
**Trường dữ liệu & quy tắc kiểm tra:** Format nguồn/đích, cặp direct route, body đã dịch. Các trường lossy qua pivot (thinking/tool ids/is_error/audio/non-base64 image/tool_choice:"none") cần chính sách chấp nhận: `[cần xác nhận]`.
**Ngoại lệ & thông báo lỗi:** Không có direct route → dùng pivot; cặp binary/protobuf không round-trip qua pivot (thuộc executor chuyên biệt, nguồn spec §4).

### 5.4 Thực thi upstream & retry
| Mã | User story (Là <vai trò>, tôi muốn <việc>, để <giá trị>) | Thoả BR | Tiêu chí nghiệm thu (mã AC của BRD) |
|---|---|---|---|
| FR-APIGW-009 | Là hệ thống, tôi muốn chọn executor theo provider và dùng DefaultExecutor khi không có executor riêng, để provider OpenAI-compatible chạy được ngay. | BR-APIGW-007 | AC-APIGW-009 |
| FR-APIGW-010 | Là hệ thống, tôi muốn gọi upstream và hỗ trợ stream/JSON, để phục vụ cả client streaming và non-streaming. | BR-APIGW-008 | AC-APIGW-001, AC-APIGW-010 |
| FR-APIGW-011 | Là API client, tôi muốn request được retry 1 lần sau khi refresh token khi gặp 401/403, để lỗi hết hạn token tạm thời không làm hỏng phiên. | BR-APIGW-009 | AC-APIGW-006, AC-APIGW-007 |

**Màn hình/biểu mẫu:** Không áp dụng.
**Trường dữ liệu & quy tắc kiểm tra:** HTTP status upstream, khả năng refresh của provider, credential mới sau refresh. Retry tối đa 1 lần.
**Ngoại lệ & thông báo lỗi:** Refresh thất bại / retry vẫn lỗi → trả lỗi về tầng gọi.

### 5.5 Ghi nhận usage
| Mã | User story (Là <vai trò>, tôi muốn <việc>, để <giá trị>) | Thoả BR | Tiêu chí nghiệm thu (mã AC của BRD) |
|---|---|---|---|
| FR-APIGW-012 | Là operator, tôi muốn hệ thống ghi nhận usage sau khi request hoàn tất, để theo dõi chi phí/lưu lượng. | BR-APIGW-012 | AC-APIGW-008 |

**Màn hình/biểu mẫu:** Không thuộc module này (dashboard usage thuộc usage-observability-sync).
**Trường dữ liệu & quy tắc kiểm tra:** provider/model/token/timestamp; schema chi tiết: `[cần xác nhận]`.
**Ngoại lệ & thông báo lỗi:** Lỗi ghi usage không được làm mất response đã trả cho client: `[cần xác nhận: hành vi hiện tại cần xác nhận]`.

## 6. Yêu cầu phi chức năng
(Trỏ tới BRD mục 11; bổ sung mức sản phẩm)
- Độ trễ/SLO: `[cần xác nhận]` (nguồn PRD §15 không có số liệu).
- Độ tin cậy: hook fail-open 100% về hành vi không chặn request (mục tiêu theo spec §3).
- Bảo mật: prompt/response có thể chứa PII; log full body chỉ khi bật cấu hình; Headroom bật là hop ngoài bổ sung (BRD §11).

## 7. Phân quyền
| Vai trò | Quyền |
|---|---|
| API client có key hợp lệ / local request theo cấu hình | Gọi endpoint `/v1/*`, `/v1beta/*` |
| Dashboard user (operator) | Cấu hình hook/token-saver qua dashboard (module khác) |
| Hệ thống nội bộ (combo-fallback-routing) | Gọi `handleChatCore` |

## 8. Tích hợp & phụ thuộc (khớp BRD mục 9)
- Phụ thuộc combo-fallback-routing (caller), provider-connection-registry (credentials/format/executor), token-saver-cmem (hooks), usage-observability-sync (usage log).
- Phụ thuộc upstream provider APIs.

## 9. Báo cáo / dữ liệu cần theo dõi
- Số request thành công/thất bại theo provider/model: `[cần xác nhận: chưa có KPI dashboard]`.
- Tỷ lệ hook fail-open/degrade: `[cần xác nhận]`.
- Usage token/cost: thuộc usage-observability-sync.

## 10. Ngoài phạm vi & hạn chế đã biết
- Không xử lý combo/account fallback.
- OpenAI pivot có lossy fields đã biết (thinking, tool ids, `is_error`, audio, non-base64 image, `tool_choice:"none"`).
- Chưa có metric dashboard cho translation/hook degrade.

## 11. Ma trận truy vết
| BR | FR | AC | UC |
|---|---|---|---|
| BR-APIGW-001 | FR-APIGW-001 | AC-APIGW-001 | UC-APIGW-01 |
| BR-APIGW-002 | FR-APIGW-002 | AC-APIGW-002 | UC-APIGW-01 |
| BR-APIGW-003 | FR-APIGW-003 | AC-APIGW-005 | UC-APIGW-01 |
| BR-APIGW-004 | FR-APIGW-004 | AC-APIGW-005 | UC-APIGW-01 |
| BR-APIGW-005 | FR-APIGW-005 | AC-APIGW-004 | UC-APIGW-01 |
| BR-APIGW-006 | FR-APIGW-006 | AC-APIGW-003 | UC-APIGW-01 |
| BR-APIGW-007 | FR-APIGW-009 | AC-APIGW-009 | UC-APIGW-01 |
| BR-APIGW-008 | FR-APIGW-010 | AC-APIGW-001, AC-APIGW-010 | UC-APIGW-01 |
| BR-APIGW-009 | FR-APIGW-011 | AC-APIGW-006, AC-APIGW-007 | UC-APIGW-02 |
| BR-APIGW-010 | FR-APIGW-007 | AC-APIGW-001, AC-APIGW-010 | UC-APIGW-01 |
| BR-APIGW-011 | FR-APIGW-007 | AC-APIGW-001, AC-APIGW-010 | UC-APIGW-01 |
| BR-APIGW-012 | FR-APIGW-012 | AC-APIGW-008 | UC-APIGW-01 |
| BR-APIGW-013 | FR-APIGW-008 | `[cần xác nhận]` | UC-APIGW-01 |
| BR-APIGW-014 | FR-APIGW-004 | AC-APIGW-005 | UC-APIGW-01 |

## 12. Câu hỏi mở
| # | Câu hỏi | Hỏi ai | Chặn FR nào |
|---|---|---|---|
| 1 | Schema/contract public cho từng endpoint (`/v1/chat/completions`, `/v1/messages`, `/v1/responses`, `/v1beta/*`) chốt ở đâu? | Owner sản phẩm/API | FR-APIGW-001 |
| 2 | Tiêu chí nghiệm thu cho quy trình đăng ký translator mới (FR-APIGW-008) là test nào? | Tech lead | FR-APIGW-008 |
| 3 | Khi ghi usage thất bại, response đã stream cho client có bị ảnh hưởng không? | Tech lead | FR-APIGW-012 |

## 13. Lịch sử thay đổi
- 2026-12-14 — Bản đầu, bám BRD `docs/brd/api-gateway-translation.md`.
