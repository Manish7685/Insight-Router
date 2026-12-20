# Development guide

Design: `docs/design/COP-1_design.md`. A `uv` workspace: `packages/{warehouse,llm,common,supervisor}`,
`eval`, `apps/gateway`, `services/{mcp-sql,mcp-docs}`.
If `uv` is not on your PATH, run it as `python -m uv`.

| Task | Command |
|---|---|
| Setup | `uv sync --locked` |
| Warehouse | `uv run python -m copilot_warehouse build` |
| Tests | `uv run pytest` |
| One test | `uv run pytest tests/test_eval.py::test_result_matching` |
| Lint, format, types | `uv run pre-commit run --all-files` |
| Questions | `uv run python -m copilot_eval {draft,export,apply,verify,status,freeze,run,score,ceiling}` |
| Ask (terminal) | `uv run python -m copilot_supervisor "question"` (see `docs/usage.md`) |
| Stack | `docker compose up -d --build --wait` |

Never commit `data/` (Olist, CC BY-NC-SA) or `.env`.

## Repository history

The public repository was published as a single commit on 2026-12-20. Commit IDs mentioned in the
docs refer to the development history before that, which is archived privately (including the
unmerged `prompt-v2` experiment).
