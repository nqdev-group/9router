---
description: Phân tích yêu cầu khách hàng bằng skill nqdev-client-requirement-insight rồi tạo issue trên Jira (QUYIT) qua tracker-jira-nqdev, tự điền Epic/Labels/Sprint/Fix version/Estimate mặc định cho quy trình 9router
---

Đọc toàn bộ file nguồn tại `../../.claude/commands/jira-nqdev-insight-create-issue.md` bằng tool `read` và thực hiện đúng nội dung trong đó, với tham số người dùng: $ARGUMENTS.
(Chạy lệnh shell bằng tool `shell`; đọc file tham chiếu bằng tool `read`.)

Lưu ý skill: nếu nguồn yêu cầu gọi skill `nqdev-client-requirement-insight` (hoặc dạng Claude Code `/nqdev:nqdev-client-requirement-insight`), trong OpenCode hãy gọi bằng cú pháp `/<tên-skill>` (ví dụ `/nqdev-client-requirement-insight`) hoặc `skill("nqdev-client-requirement-insight")`, KHÔNG dùng tiền tố `nqdev:`.
