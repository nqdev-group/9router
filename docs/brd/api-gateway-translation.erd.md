# ERD — api-gateway-translation: Kiến trúc dữ liệu

> **Cập nhật:** 2026-12-14 · **Trạng thái:** Nháp
> **BRD liên kết:** [docs/brd/api-gateway-translation.md](../brd/api-gateway-translation.md) · **DBMS:** `[cần xác nhận]` (mặc định trung lập)

## 1. Phạm vi & nguồn
Module này xử lý dữ liệu tạm thời trong pipeline (request, response/stream, ngữ cảnh định tuyến đã resolve). Không sở hữu dữ liệu credential/provider/usage lưu trữ dài hạn; các thực thể đó thuộc module provider-connection-registry và usage-observability-sync (chỉ nhắc ở mục 5).
Nguồn: `docs/brd/api-gateway-translation.md` mục 4, 6, 7, 8.

## 2. Sơ đồ ERD
```mermaid
erDiagram
    ROUTING_CONTEXT ||--o{ LLM_REQUEST : "áp dụng cho"
    LLM_REQUEST ||--o{ LLM_RESPONSE_CHUNK : "sinh ra"
    LLM_REQUEST ||--o| USAGE_RECORD_REF : "tạo dữ liệu cho"
```

## 3. Thực thể
| Thực thể | Mô tả nghiệp vụ | Thoả BR | Ghi chú |
|---|---|---|---|
| ROUTING_CONTEXT (Thông tin định tuyến đã resolve) | Ngữ cảnh đã xác định cho 1 lần xử lý: provider/model đích, format nguồn/đích, credential cần dùng, cờ refresh. | BR-APIGW-002, BR-APIGW-005, BR-APIGW-006, BR-APIGW-007, BR-APIGW-009 | Dữ liệu runtime; không phải bảng lưu trữ lâu dài theo nguồn. |
| LLM_REQUEST (Request tương thích LLM) | Nội dung request client gửi vào pipeline (model, messages/input, tham số stream/tool...). | BR-APIGW-001, BR-APIGW-003, BR-APIGW-004, BR-APIGW-005, BR-APIGW-008 | Có thể chứa PII trong prompt. |
| LLM_RESPONSE_CHUNK (Response/stream chunk) | Đơn vị response/chunk trả về client sau khi dịch về format nguồn. | BR-APIGW-010, BR-APIGW-011, BR-APIGW-012 | Có thể chứa dữ liệu nhạy cảm do model sinh ra. |
| USAGE_RECORD_REF (Tham chiếu bản ghi usage) | Dữ liệu usage đầu ra của pipeline (provider/model/token/timestamp/trạng thái) để module usage-observability-sync ghi nhận. | BR-APIGW-012 | Module usage-observability-sync sở hữu lưu trữ; thực thể này chỉ mô tả dữ liệu giao ra. |

## 4. Thuộc tính

### 4.1 ROUTING_CONTEXT (Thông tin định tuyến đã resolve)
| Cột | Kiểu logic | Null | Khoá / ràng buộc | PII? | Thoả BR | Ghi chú |
|---|---|---|---|---|---|---|
| request_id | `[cần xác nhận]` | Không | Định danh nghiệp vụ lần xử lý | Có thể | BR-APIGW-002 | Nguồn không chốt kiểu/độ dài. |
| source_format | `[cần xác nhận]` | Không | Giá trị thuộc tập dialect hỗ trợ | Không | BR-APIGW-001, BR-APIGW-005 | OpenAI/Claude/Gemini/Codex Responses (nguồn spec §1). |
| target_format | `[cần xác nhận]` | Không | — | Không | BR-APIGW-005, BR-APIGW-006 |  |
| provider_id | `[cần xác nhận]` | Không | — | Không | BR-APIGW-002, BR-APIGW-007 |  |
| model_id | `[cần xác nhận]` | Không | — | Không | BR-APIGW-002 |  |
| credential_ref | `[cần xác nhận]` | Không | Tham chiếu tới credential (module provider-connection-registry) | Có thể | BR-APIGW-009 | Không sở hữu dữ liệu credential. |
| refresh_supported | boolean | Không | — | Không | BR-APIGW-009 |  |

### 4.2 LLM_REQUEST (Request tương thích LLM)
| Cột | Kiểu logic | Null | Khoá / ràng buộc | PII? | Thoả BR | Ghi chú |
|---|---|---|---|---|---|---|
| request_id | `[cần xác nhận]` | Không | Định danh nghiệp vụ | Có thể | BR-APIGW-001 |  |
| model | `[cần xác nhận]` | Không | Bắt buộc | Không | BR-APIGW-001, BR-APIGW-002 | Nguồn PRD §4.2. |
| messages_or_input | `[cần xác nhận]` | Không | Bắt buộc theo dialect | Có | BR-APIGW-001 | Có thể chứa PII. |
| stream | boolean | Có | — | Không | BR-APIGW-008, BR-APIGW-011 |  |
| tool_params | `[cần xác nhận]` | Có | — | Có thể | BR-APIGW-005, BR-APIGW-010 | Schema chi tiết `[cần xác nhận]`. |

### 4.3 LLM_RESPONSE_CHUNK (Response/stream chunk)
| Cột | Kiểu logic | Null | Khoá / ràng buộc | PII? | Thoả BR | Ghi chú |
|---|---|---|---|---|---|---|
| request_id | `[cần xác nhận]` | Không | Tham chiếu request | Có thể | BR-APIGW-010 |  |
| chunk_index | `[cần xác nhận]` | Có | Bắt buộc khi streaming `[cần xác nhận]` | Không | BR-APIGW-011 |  |
| content | `[cần xác nhận]` | Có | — | Có thể | BR-APIGW-010, BR-APIGW-011 |  |
| usage | `[cần xác nhận]` | Có | Có ở cuối stream/response `[cần xác nhận]` | Không | BR-APIGW-012 |  |
| finish_state | `[cần xác nhận]` | Có | — | Không | BR-APIGW-011 |  |

### 4.4 USAGE_RECORD_REF (Tham chiếu bản ghi usage)
| Cột | Kiểu logic | Null | Khoá / ràng buộc | PII? | Thoả BR | Ghi chú |
|---|---|---|---|---|---|---|
| request_id | `[cần xác nhận]` | Không | Định danh liên kết | Có thể | BR-APIGW-012 |  |
| provider_model | `[cần xác nhận]` | Không | — | Không | BR-APIGW-012 |  |
| prompt_tokens | `[cần xác nhận]` | Có | `[cần xác nhận]` | Không | BR-APIGW-012 |  |
| completion_tokens | `[cần xác nhận]` | Có | `[cần xác nhận]` | Không | BR-APIGW-012 |  |
| recorded_at | `[cần xác nhận]` | Có | — | Không | BR-APIGW-012 |  |

## 5. Quan hệ
| Từ | Đến | Số lượng (1-1, 1-n, n-n) | Bắt buộc? | Xoá/sửa lan truyền | Thoả BR |
|---|---|---|---|---|---|
| ROUTING_CONTEXT | LLM_REQUEST | 1-1 | Có | Không áp dụng (dữ liệu runtime) | BR-APIGW-002, BR-APIGW-005 |
| LLM_REQUEST | LLM_RESPONSE_CHUNK | 1-n | Có khi có response | Không áp dụng (dữ liệu runtime) | BR-APIGW-010, BR-APIGW-011 |
| LLM_REQUEST | USAGE_RECORD_REF | 1-0..1 | Không (`[cần xác nhận]` khi usage thiếu) | Không áp dụng | BR-APIGW-012 |
| ROUTING_CONTEXT | Credential (module provider-connection-registry) | n-1 | Có | Không sở hữu; tham chiếu hợp đồng BRD mục 9 | BR-APIGW-009 |

## 6. Ràng buộc toàn vẹn & quy tắc dữ liệu
| Quy tắc | Áp dụng cho | Thoả BR / AC |
|---|---|---|
| `source_format` phải thuộc tập dialect được hỗ trợ; nếu không hỗ trợ thì xử lý lỗi theo hợp đồng API `[cần xác nhận]`. | LLM_REQUEST/ROUTING_CONTEXT | BR-APIGW-001 |
| Khi có direct route cặp `source:target` thì dùng direct route; không có mới dùng pivot OpenAI. | ROUTING_CONTEXT | BR-APIGW-005, BR-APIGW-006, AC-APIGW-003, AC-APIGW-004 |
| Retry xác thực tối đa 1 lần sau refresh thành công. | ROUTING_CONTEXT | BR-APIGW-009, AC-APIGW-006, AC-APIGW-007 |
| Hook lỗi không được làm mất request gốc. | LLM_REQUEST (body xử lý) | BR-APIGW-004, BR-APIGW-014, AC-APIGW-005 |
| Response trả về client phải cùng format nguồn. | LLM_RESPONSE_CHUNK | BR-APIGW-010, AC-APIGW-001, AC-APIGW-010 |

## 7. Index & truy vấn chính
| Truy vấn / màn hình | Cột lọc, sắp xếp | Index đề xuất | Căn cứ |
|---|---|---|---|
| Không áp dụng (module xử lý runtime, không sở hữu bảng lưu trữ chính) | — | — | BRD §8 mô tả dữ liệu runtime; lưu trữ usage thuộc module usage-observability-sync. |

## 8. Vòng đời dữ liệu & dữ liệu cá nhân
| Thực thể | Giữ bao lâu | Xoá mềm / cứng | Chứa PII | Nguồn |
|---|---|---|---|---|
| ROUTING_CONTEXT | `[cần xác nhận]` (runtime) | `[cần xác nhận]` | Có thể | BRD §8 |
| LLM_REQUEST | `[cần xác nhận]` | `[cần xác nhận]` | Có | BRD §8, §11 |
| LLM_RESPONSE_CHUNK | `[cần xác nhận]` | `[cần xác nhận]` | Có thể | BRD §8, §11 |
| USAGE_RECORD_REF | `[cần xác nhận]` | `[cần xác nhận]` | Có thể (metadata) | BRD §8 |

## 9. Ma trận truy vết
| BR | Thực thể | Quan hệ | AC |
|---|---|---|---|
| BR-APIGW-001 | LLM_REQUEST, ROUTING_CONTEXT | ROUTING_CONTEXT-LLM_REQUEST | AC-APIGW-001 |
| BR-APIGW-002 | ROUTING_CONTEXT, LLM_REQUEST | ROUTING_CONTEXT-LLM_REQUEST | AC-APIGW-002 |
| BR-APIGW-003 | LLM_REQUEST | — | AC-APIGW-005 |
| BR-APIGW-004 | LLM_REQUEST | — | AC-APIGW-005 |
| BR-APIGW-005 | ROUTING_CONTEXT, LLM_REQUEST | ROUTING_CONTEXT-LLM_REQUEST | AC-APIGW-004 |
| BR-APIGW-006 | ROUTING_CONTEXT | ROUTING_CONTEXT-LLM_REQUEST | AC-APIGW-003 |
| BR-APIGW-007 | ROUTING_CONTEXT | — | AC-APIGW-009 |
| BR-APIGW-008 | LLM_REQUEST, LLM_RESPONSE_CHUNK | LLM_REQUEST-LLM_RESPONSE_CHUNK | AC-APIGW-001, AC-APIGW-010 |
| BR-APIGW-009 | ROUTING_CONTEXT | ROUTING_CONTEXT-Credential(ref) | AC-APIGW-006, AC-APIGW-007 |
| BR-APIGW-010 | LLM_RESPONSE_CHUNK | LLM_REQUEST-LLM_RESPONSE_CHUNK | AC-APIGW-001, AC-APIGW-010 |
| BR-APIGW-011 | LLM_RESPONSE_CHUNK | LLM_REQUEST-LLM_RESPONSE_CHUNK | AC-APIGW-001, AC-APIGW-010 |
| BR-APIGW-012 | USAGE_RECORD_REF, LLM_RESPONSE_CHUNK | LLM_REQUEST-USAGE_RECORD_REF | AC-APIGW-008 |
| BR-APIGW-013 | ROUTING_CONTEXT | — | `[cần xác nhận]` |
| BR-APIGW-014 | LLM_REQUEST | — | AC-APIGW-005 |

## 10. Câu hỏi mở
| # | Câu hỏi | Hỏi ai | Chặn thực thể / BR nào |
|---|---|---|---|
| 1 | Pipeline có lưu trữ runtime request/response ngoài log không, hay chỉ in-memory? | Tech lead | LLM_REQUEST, LLM_RESPONSE_CHUNK |
| 2 | Chính sách lưu PII trong request/response logs là gì (mặc định, thời gian giữ)? | Security/Ops | Tất cả thực thể |
| 3 | Khi usage không lấy được, có tạo bản ghi lỗi hay bỏ qua? | Tech lead | USAGE_RECORD_REF / BR-APIGW-012 |

## 11. Lịch sử thay đổi
| Ngày | Thay đổi | Người |
|---|---|---|
| 2026-12-14 | Bản đầu, tạo từ BRD api-gateway-translation | nqdev-brd-prd-writer |