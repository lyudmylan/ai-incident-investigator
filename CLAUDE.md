# Claude Code instructions

Read `AGENTS.md` first; it is the source of truth for commands, workflow, and rules in this
repo. `docs/product.md` is the product source of truth.

Claude-specific notes:

- Shared AI-SDLC skills come from the user-level `ai-sdlc` set (~/Projects/ai-sdlc):
  `github-planning` (structuring milestones, epics, issues), `github-shipping`
  (PR delivery and pre-merge checks), and `repo-review` (findings-first review lens).
  Apply them when the task matches; AGENTS.md overrides them, including its review tiers.
- Run `uv run ruff format .`, `uv run ruff check .`, `uv run mypy`, and `uv run pytest`
  before declaring any change done.
