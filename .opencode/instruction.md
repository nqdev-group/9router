# Ràng buộc điều phối + gọi skill nqdev (bắt buộc — đọc trước mọi task)

Session này PHẢI điều phối qua subagent giống Claude Code. File này là con trỏ + ràng buộc meta, KHÔNG chứa nội dung nghiệp vụ.

## Nguồn sự thật (đọc từ đây, không copy sang `.opencode/`)

- Quy trình điều phối / guidance tổng thể: `../CLAUDE.md` (đã nạp qua `instructions` trong `opencode.jsonc`).
- Danh sách subagent (Claude-side): `../.claude/agents/` (xem `../.claude/agents/README.md`; hiện chưa có agent definition thật).
- Commands: `../.claude/commands/gh-code-scan-fix.md`, `../.claude/commands/jira-nqdev-insight-create-issue.md`.
- Skills nqdev: `../.claude/skills/*/SKILL.md` (OpenCode load native theo `skills.paths` trong `opencode.jsonc`; nếu thư mục rỗng thì chưa có skill để load).
- Workflows: `../.claude/workflows/*.js` (chưa có trong repo hiện tại; nếu thêm sau, đọc trước khi chạy).
- Rules: `../.claude/rules/*.md` (chưa có trong repo hiện tại).

## Ràng buộc

1. Trước khi làm task: đọc `../CLAUDE.md` và các file liên quan trong `.claude/` (command/workflow/agent) nếu có.
2. KHÔNG tự thực thi task trực tiếp bằng tool của agent chính. Phải dispatch qua tool `subagent` tới agent khớp trong `.opencode/agents/` (hoặc agent phù hợp) khi task cần thực thi.
3. Subagent khi thực thi task PHẢI gọi skill nqdev tương ứng bằng cú pháp OpenCode `/<tên-skill>` (ví dụ `/nqdev-brd-prd-writer`), KHÔNG dùng `/nqdev:nqdev-*` (cú pháp Claude Code).
4. Task nhiều pha: đọc `.claude/workflows/<tên>.js` (nếu có), thực hiện tuần tự từng pha bằng subagent, gọi skill nqdev ở mỗi pha, báo cáo có cấu trúc sau mỗi pha.
5. Chỉ trả lời trực tiếp khi là câu hỏi meta (về repo/tooling) hoặc không cần tool.

## Khi `.claude/` đổi

File này KHÔNG đổi theo. Đây chỉ là con trỏ + ràng buộc meta; chi tiết đọc lại từ `.claude/`.
