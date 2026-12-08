# Meta — con trỏ nguồn & ràng buộc điều phối

File này chỉ chứa con trỏ tới nguồn sự thật và một ràng buộc meta. Không chứa nghiệp vụ dự án.

## Nguồn sự thật (đọc từ đây, không copy sang `.opencode/`)

- `../CLAUDE.md` — guidance tổng thể của repo (đã nạp qua `instructions` trong `opencode.jsonc`).
- `../.claude/commands/gh-code-scan-fix.md`
- `../.claude/commands/jira-nqdev-insight-create-issue.md`
- `../.claude/agents/README.md` — ghi rõ `.claude/agents/` hiện chưa có agent definition nào.

## Ràng buộc điều phối (meta)

- Agent chính PHẢI dispatch subagent bằng tool `subagent` để thực thi task, KHÔNG tự thực thi task trực tiếp.

## Cần quyết định

- Chưa tìm thấy nguồn quy trình orchestration trong `.claude/` (`.claude/agents/` không có agent thật; không có `.claude/rules/`, `.claude/workflows/`; `CLAUDE.md` không có section điều phối phiên). Ràng buộc dispatch ở trên là quy tắc meta của file này theo yêu cầu port, hiện chưa có file/section `.claude/` tương ứng để trỏ tới — cần quyết định giữ độc lập như vậy hay bổ sung nguồn trong `.claude/` sau.
