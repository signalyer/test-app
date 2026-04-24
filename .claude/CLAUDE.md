# Project Claude Configuration

This repo uses the global Claude config installed at `~/.claude/`.

## Rules

- Use global agents by default.
- Do not duplicate global agents here.
- Use `project-context.md` for repo-specific context.
- Use `overrides/` only for rare project-specific behavior.
- Ask approval before writing files, modifying CI/CD, infra, secrets, or production config.
