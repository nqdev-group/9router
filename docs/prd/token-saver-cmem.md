# PRD — token-saver-cmem: Token Saver & CMEM

> **Cập nhật:** 2026-12-14 · **Trạng thái:** Nháp
> **BRD liên kết:** [docs/brd/token-saver-cmem.md](../brd/token-saver-cmem.md)

## 1. Tổng quan sản phẩm
Module giảm chi phí token cho request LLM bằng cách nén đầu vào (RTK/Headroom), giảm độ dài đầu ra (Caveman/Ponytail), tái dùng response (cache) và nhớ ngữ cảnh (CMEM). Tất cả tối ưu phải fail-open.

## 2. Persona & vai trò người dùng
| Persona | Mục tiêu | Ngữ cảnh |
|---|---|---|
| Agent operator | Giảm token/cost khi chạy coding agent dài | Claude Code/Codex/Cursor qua 9Router |
| Operator | Bật/tắt tối ưu theo nhu cầu | Dashboard settings |
| Developer | Debug khi tối ưu làm sai ngữ cảnh | Bật/tắt theo level |

## 3. Phạm vi sản phẩm (khớp BRD mục 1)
- Trong phạm vi: RTK, Headroom, Caveman, Ponytail, Response Cache, CMEM.
- Ngoài phạm vi: pipeline orchestration (api-gateway-translation).

## 4. Luồng chính
(Trỏ tới UC-TSAVER-01, UC-TSAVER-02 của BRD)

[CHÈN SƠ ĐỒ: pipeline token-saver — loại: flowchart]

## 5. User story & yêu cầu chức năng

### 5.1 RTK
| Mã | User story (Là <vai trò>, tôi muốn <việc>, để <giá trị>) | Thoả BR | Tiêu chí nghiệm thu (mã AC của BRD) |
|---|---|---|---|
| FR-TSAVER-001 | Là operator, tôi muốn bật RTK để nén tool_result lớn, để giảm input token. | BR-TSAVER-001, BR-TSAVER-002, BR-TSAVER-004 | AC-TSAVER-001, AC-TSAVER-003 |
| FR-TSAVER-002 | Là operator, tôi muốn cấu hình intensity/filter/ngưỡng RTK, để cân bằng tiết kiệm và độ an toàn ngữ cảnh. | BR-TSAVER-005 | `[cần xác nhận]` |
| FR-TSAVER-003 | Là API client, tôi muốn RTK không làm hỏng request khi lỗi, để hệ thống ổn định. | BR-TSAVER-003 | AC-TSAVER-002 |

### 5.2 Caveman / Ponytail
| Mã | User story (Là <vai trò>, tôi muốn <việc>, để <giá trị>) | Thoả BR | Tiêu chí nghiệm thu (mã AC của BRD) |
|---|---|---|---|
| FR-TSAVER-004 | Là operator, tôi muốn bật Caveman với level phù hợp, để giảm output token. | BR-TSAVER-006 | AC-TSAVER-004 |
| FR-TSAVER-005 | Là operator, tôi muốn bật Ponytail để model trả lời/code ngắn gọn hơn, để giảm chi phí. | BR-TSAVER-007 | `[cần xác nhận]` |

### 5.3 Headroom / Cache / CMEM
| Mã | User story (Là <vai trò>, tôi muốn <việc>, để <giá trị>) | Thoả BR | Tiêu chí nghiệm thu (mã AC của BRD) |
|---|---|---|---|
| FR-TSAVER-006 | Là operator, tôi muốn dùng Headroom như tùy chọn nén ngoài, để thử mức nén cao hơn. | BR-TSAVER-008 | AC-TSAVER-005 |
| FR-TSAVER-007 | Là operator, tôi muốn bật response cache, để giảm gọi lặp lại tốn phí. | BR-TSAVER-009 | AC-TSAVER-006 |
| FR-TSAVER-008 | Là operator, tôi muốn bật CMEM để lưu/nhớ ngữ cảnh session, để agent không phải lặp lại bối cảnh. | BR-TSAVER-010, BR-TSAVER-011, BR-TSAVER-012 | AC-TSAVER-007, AC-TSAVER-008 |

**Màn hình/biểu mẫu:** [CHÈN ẢNH: Token Saver settings / CMEM settings]
**Trường dữ liệu & quy tắc kiểm tra:** ngưỡng min/max size, intensity, TTL/size cache, cmemEnabled/retention/excludePrivateContent.
**Ngoại lệ & thông báo lỗi:** Mọi lỗi hook phải fail-open.

## 6. Yêu cầu phi chức năng
(Trỏ tới BRD mục 11) — fail-open, không làm tăng kích thước output nén, bảo mật dữ liệu CMEM.

## 7. Phân quyền
| Vai trò | Quyền |
|---|---|
| Operator | Bật/tắt và cấu hình token-saver/CMEM |
| API client | Gửi request được áp dụng cấu hình hiện hành |

## 8. Tích hợp & phụ thuộc (khớp BRD mục 9)
- Dùng bởi api-gateway-translation.
- CMEM dùng DB (cmem tables).

## 9. Báo cáo / dữ liệu cần theo dõi
- Token tiết kiệm (RTK stats), cache hit/miss `[cần xác nhận]`.

## 10. Ngoài phạm vi & hạn chế đã biết
- Không đảm bảo mức tiết kiệm cố định cho mọi request.
- CMEM mặc định tắt.

## 11. Ma trận truy vết
| BR | FR | AC | UC |
|---|---|---|---|
| BR-TSAVER-001 | FR-TSAVER-001 | AC-TSAVER-001 | UC-TSAVER-01 |
| BR-TSAVER-002 | FR-TSAVER-001 | AC-TSAVER-001 | UC-TSAVER-01 |
| BR-TSAVER-003 | FR-TSAVER-003 | AC-TSAVER-002 | UC-TSAVER-01 |
| BR-TSAVER-004 | FR-TSAVER-001 | AC-TSAVER-003 | UC-TSAVER-01 |
| BR-TSAVER-005 | FR-TSAVER-002 | `[cần xác nhận]` | UC-TSAVER-01 |
| BR-TSAVER-006 | FR-TSAVER-004 | AC-TSAVER-004 | UC-TSAVER-02 |
| BR-TSAVER-007 | FR-TSAVER-005 | `[cần xác nhận]` | UC-TSAVER-02 |
| BR-TSAVER-008 | FR-TSAVER-006 | AC-TSAVER-005 | UC-TSAVER-01 |
| BR-TSAVER-009 | FR-TSAVER-007 | AC-TSAVER-006 | UC-TSAVER-01 |
| BR-TSAVER-010 | FR-TSAVER-008 | AC-TSAVER-007 | UC-TSAVER-02 |
| BR-TSAVER-011 | FR-TSAVER-008 | AC-TSAVER-008 | UC-TSAVER-02 |
| BR-TSAVER-012 | FR-TSAVER-008 | `[cần xác nhận]` | UC-TSAVER-02 |

## 12. Câu hỏi mở
| # | Câu hỏi | Hỏi ai | Chặn FR nào |
|---|---|---|---|
| 1 | Có cho phép client override tắt token-saver theo header không? | Product/Tech lead | FR-TSAVER-001 |

## 13. Lịch sử thay đổi
- 2026-12-14 — Bản đầu, bám BRD `docs/brd/token-saver-cmem.md`.
