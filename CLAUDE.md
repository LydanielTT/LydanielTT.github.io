# Project instructions

## Git

- Do NOT add a `Co-Authored-By` trailer to git commit messages.
- Do NOT add the "🤖 Generated with Claude Code" line (or any Claude attribution) to PR bodies.

### Commit messages — Conventional Commits

Format: `type(scope): subject` (scope optional).

- **Types:** `feat`, `fix`, `chore`, `docs`, `refactor`, `test`, `style`, `perf`, `build`, `ci`, `revert`.
- Subject in imperative mood, lowercase, no trailing period (e.g. `fix(header): hide decorative emoji`).
- Enforced by commitlint via the `commit-msg` git hook — non-conforming messages are rejected.
