# PRD — combo-fallback-routing: Combo & Fallback Routing

> **Cập nhật:** 2026-12-14 · **Trạng thái:** Nháp
> **BRD liên kết:** [docs/brd/combo-fallback-routing.md](../brd/combo-fallback-routing.md)

## 1. Tổng quan sản phẩm
Module này giúp một request LLM tiếp tục thành công khi model/account/provider gặp lỗi tạm thời bằng cách thử nhiều model (combo) và nhiều account theo chiến lược cấu hình. Giá trị cốt lõi: giảm gián đoạn cho agent session và giảm thao tác can thiệp thủ công (nguồn: `docs/specs/Technical-Spec-Combo-Pipeline-Fallback.md`).

## 2. Persona & vai trò người dùng
| Persona | Mục tiêu | Ngữ cảnh |
|---|---|---|
| API client / agent operator | Request không fail khi 1 provider lỗi | Gọi `/v1/*` với combo name |
| Operator self-host | Cấu hình chuỗi fallback/round-robin/fusion | Dashboard/API combos |
| Team tối ưu chi phí | Ưu tiên model rẻ/phù hợp | Combo + tier-routing |

## 3. Phạm vi sản phẩm (khớp BRD mục 1)
- Trong phạm vi: nhận diện combo, chọn strategy, reorder (token-limit/cooldown/tier/capability), account fallback, model cooldown per-combo, fusion panel+judge.
- Ngoài phạm vi: translation/executor (api-gateway-translation), credential storage/OAuth (provider-connection-registry).

## 4. Luồng chính
(Trỏ tới UC-COMBO-01, UC-COMBO-02 của BRD)

[CHÈN SƠ ĐỒ: luồng fallback combo — loại: flowchart]

## 5. User story & yêu cầu chức năng

### 5.1 Quản lý và nhận diện combo
| Mã | User story (Là <vai trò>, tôi muốn <việc>, để <giá trị>) | Thoả BR | Tiêu chí nghiệm thu (mã AC của BRD) |
|---|---|---|---|
| FR-COMBO-001 | Là API client, tôi muốn dùng tên combo làm `model`, để hệ thống tự chọn model khả dụng. | BR-COMBO-001 | AC-COMBO-001 |
| FR-COMBO-002 | Là operator, tôi muốn chọn chiến lược combo (fallback/round-robin/fusion), để phù hợp cách vận hành. | BR-COMBO-002, BR-COMBO-003, BR-COMBO-004, BR-COMBO-005 | AC-COMBO-001, AC-COMBO-002, AC-COMBO-010 |

**Màn hình/biểu mẫu:** [CHÈN ẢNH: màn hình quản lý combo]
**Trường dữ liệu & quy tắc kiểm tra:** `name` khớp `/^[a-zA-Z0-9_.\-]+$/`; `models[]` là danh sách `provider/model`; strategy override hợp lệ `[cần xác nhận]`.
**Ngoại lệ & thông báo lỗi:** Tên combo không hợp lệ → từ chối tạo/cập nhật.

### 5.2 Reorder & lọc candidate
| Mã | User story (Là <vai trò>, tôi muốn <việc>, để <giá trị>) | Thoả BR | Tiêu chí nghiệm thu (mã AC của BRD) |
|---|---|---|---|
| FR-COMBO-003 | Là hệ thống, tôi muốn bỏ qua model không đủ token-limit cho prompt, để tránh gọi chắc chắn fail. | BR-COMBO-007 | `[cần xác nhận: AC riêng cho token-limit]` |
| FR-COMBO-004 | Là hệ thống, tôi muốn bỏ qua model vừa lỗi trong cùng combo trong 5 phút, để giảm latency khi outage. | BR-COMBO-008, BR-COMBO-009, BR-COMBO-010 | AC-COMBO-003, AC-COMBO-004, AC-COMBO-005 |
| FR-COMBO-005 | Là hệ thống, tôi muốn sắp xếp theo tier/cost khi bật, để ưu tiên model phù hợp chi phí. | BR-COMBO-011 | `[cần xác nhận: AC riêng cho tier-routing]` |
| FR-COMBO-006 | Là API client gửi request có ảnh/PDF/audio, tôi muốn hệ thống ưu tiên model có capability phù hợp, để không mất dữ liệu đầu vào. | BR-COMBO-012 | AC-COMBO-006 |

**Màn hình/biểu mẫu:** Không bắt buộc.
**Trường dữ liệu & quy tắc kiểm tra:** token limit cấu hình theo model; cooldown TTL mặc định 5 phút; capability phát hiện từ request.
**Ngoại lệ & thông báo lỗi:** Nếu lọc làm rỗng danh sách (token-limit/cooldown) → fail-open dùng danh sách gốc.

### 5.3 Fallback account/model
| Mã | User story (Là <vai trò>, tôi muốn <việc>, để <giá trị>) | Thoả BR | Tiêu chí nghiệm thu (mã AC của BRD) |
|---|---|---|---|
| FR-COMBO-007 | Là API client, tôi muốn hệ thống thử account khác khi account hiện tại lỗi/limited, để request vẫn thành công. | BR-COMBO-013, BR-COMBO-014, BR-COMBO-015 | AC-COMBO-001, AC-COMBO-007, AC-COMBO-008 |
| FR-COMBO-008 | Là API client, tôi muốn hệ thống thử model tiếp theo khi model hiện tại fail, để giảm downtime. | BR-COMBO-003, BR-COMBO-010, BR-COMBO-016, BR-COMBO-017 | AC-COMBO-001, AC-COMBO-009 |

**Màn hình/biểu mẫu:** Không áp dụng.
**Trường dữ liệu & quy tắc kiểm tra:** trạng thái lỗi, eligibility fallback, cooldown ngắn <=5s cho 502/503/504.
**Ngoại lệ & thông báo lỗi:** Lỗi không fallback-eligible → trả ngay; tất cả fail → 503 (+Retry-After khi có).

### 5.4 Fusion
| Mã | User story (Là <vai trò>, tôi muốn <việc>, để <giá trị>) | Thoả BR | Tiêu chí nghiệm thu (mã AC của BRD) |
|---|---|---|---|
| FR-COMBO-009 | Là API client, tôi muốn chế độ fusion để nhận câu trả lời tổng hợp từ nhiều model, để tăng chất lượng câu trả lời. | BR-COMBO-005, BR-COMBO-018, BR-COMBO-019, BR-COMBO-020 | AC-COMBO-010, AC-COMBO-011, AC-COMBO-012 |

**Màn hình/biểu mẫu:** [CHÈN ẢNH: cấu hình combo fusion]
**Trường dữ liệu & quy tắc kiểm tra:** panel models, judge model (mặc định panel[0]), minPanel>=2, grace 8s, hard timeout 90s (theo nguồn).
**Ngoại lệ & thông báo lỗi:** 0 panel thành công → 503; 1 panel thành công → trả trực tiếp.

## 6. Yêu cầu phi chức năng
(Trỏ tới BRD mục 11)
- Resilience: fallback tự động cho lỗi đủ điều kiện.
- Độ trễ: không có SLO tổng; transient wait chỉ <=5s/hop.
- Quan sát: log console COMBO/FUSION; chưa có dashboard KPI `[cần xác nhận]`.

## 7. Phân quyền
| Vai trò | Quyền |
|---|---|
| API client | Gọi combo qua `/v1/*` |
| Operator | Tạo/sửa/xoá combo, cấu hình strategy |
| Hệ thống | Đánh dấu cooldown/rate-limit/account unavailable |

## 8. Tích hợp & phụ thuộc (khớp BRD mục 9)
- Dùng api-gateway-translation để thực thi model call.
- Dùng provider-connection-registry để lấy credentials/account.
- Ghi usage/error log qua usage-observability-sync.

## 9. Báo cáo / dữ liệu cần theo dõi
- Model cuối cùng trả lời trong combo.
- Số lần fallback/cooldown hit: `[cần xác nhận: chưa có metric lưu trữ]`.

## 10. Ngoài phạm vi & hạn chế đã biết
- Không có trạng thái phân tán cho cooldown/rotation.
- Không có cap tổng số account thử.
- Fusion không áp dụng model cooldown.

## 11. Ma trận truy vết
| BR | FR | AC | UC |
|---|---|---|---|
| BR-COMBO-001 | FR-COMBO-001 | AC-COMBO-001 | UC-COMBO-01 |
| BR-COMBO-002 | FR-COMBO-002 | AC-COMBO-001 | UC-COMBO-01 |
| BR-COMBO-003 | FR-COMBO-002, FR-COMBO-008 | AC-COMBO-001 | UC-COMBO-01 |
| BR-COMBO-004 | FR-COMBO-002 | AC-COMBO-002 | UC-COMBO-01 |
| BR-COMBO-005 | FR-COMBO-002, FR-COMBO-009 | AC-COMBO-010 | UC-COMBO-02 |
| BR-COMBO-006 | FR-COMBO-003, FR-COMBO-004, FR-COMBO-005, FR-COMBO-006 | AC-COMBO-003, AC-COMBO-006 | UC-COMBO-01 |
| BR-COMBO-007 | FR-COMBO-003 | `[cần xác nhận]` | UC-COMBO-01 |
| BR-COMBO-008 | FR-COMBO-004 | AC-COMBO-003, AC-COMBO-005 | UC-COMBO-01 |
| BR-COMBO-009 | FR-COMBO-004 | AC-COMBO-003, AC-COMBO-004 | UC-COMBO-01 |
| BR-COMBO-010 | FR-COMBO-004, FR-COMBO-008 | AC-COMBO-001, AC-COMBO-003 | UC-COMBO-01 |
| BR-COMBO-011 | FR-COMBO-005 | `[cần xác nhận]` | UC-COMBO-01 |
| BR-COMBO-012 | FR-COMBO-006 | AC-COMBO-006 | UC-COMBO-01 |
| BR-COMBO-013 | FR-COMBO-007 | AC-COMBO-001 | UC-COMBO-01 |
| BR-COMBO-014 | FR-COMBO-007 | AC-COMBO-007 | UC-COMBO-01 |
| BR-COMBO-015 | FR-COMBO-007 | AC-COMBO-008 | UC-COMBO-01 |
| BR-COMBO-016 | FR-COMBO-008 | `[cần xác nhận]` | UC-COMBO-01 |
| BR-COMBO-017 | FR-COMBO-008 | AC-COMBO-009 | UC-COMBO-01 |
| BR-COMBO-018 | FR-COMBO-009 | AC-COMBO-010 | UC-COMBO-02 |
| BR-COMBO-019 | FR-COMBO-009 | AC-COMBO-011, AC-COMBO-012 | UC-COMBO-02 |
| BR-COMBO-020 | FR-COMBO-009 | `[cần xác nhận]` | UC-COMBO-02 |

## 12. Câu hỏi mở
| # | Câu hỏi | Hỏi ai | Chặn FR nào |
|---|---|---|---|
| 1 | Có cần UI hiển thị cooldown đang active không? | Product | FR-COMBO-004 |
| 2 | Có cần KPI fallback-rate lưu DB không? | Product/Ops | FR-COMBO-007, FR-COMBO-008 |
| 3 | Fusion có nên áp dụng cooldown không? | Tech lead/Product | FR-COMBO-009 |

## 13. Lịch sử thay đổi
- 2026-12-14 — Bản đầu, bám BRD `docs/brd/combo-fallback-routing.md`.
