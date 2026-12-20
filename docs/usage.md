# Usage

Prerequisites and stack setup are in the [README](../README.md#quickstart).

## Ask a question (terminal)

Run the released SQL API on port 8010 and RAG API on port 8000, set `COP_GEMINI_API_KEY` and
`COP_INTERNAL_TOKEN`, then:

```sh
SQL_API_URL=http://127.0.0.1:8010 uv run python -m copilot_mcp_sql &
uv run python -m copilot_mcp_docs &
uv run python -m copilot_supervisor "How many orders were delivered in 2017?"
```

## API

The gateway serves the same agent over HTTP on port 8080. Besides the variables above it needs
`COP_JWT_SECRET` and `COP_DEMO_PASSWORD` (see `.env.example`).

```sh
uv run python -m copilot_gateway
```

| Route | Does |
|---|---|
| `POST /v1/auth/token` | log in as `demo`; returns a one-hour bearer token |
| `POST /v1/runs` | ask a question (`strategy` s1 to s5, default s4); returns a run id |
| `GET /v1/runs/{id}/events` | server-sent events: each step, then `approval` or `done` |
| `GET /v1/runs/{id}` | the run: status, SQL, result, citations, calls, cost, latency |
| `POST /v1/runs/{id}/approval` | approve or refuse a paused run |

Result rows are returned only after the approval gate has cleared them. Data questions also get a
short plain-language answer written from those approved rows (the gateway and terminal only; the
evaluation leaves it off so that every strategy's cost compares like for like).

## Web UI

With the gateway running (Node 24):

```sh
cd apps/web && npm ci && npm run dev   # http://localhost:5173, proxies /v1 to the gateway
```

It shows each step as it happens, asks for approval when the gate pauses a run, and displays the
result with a chart, cited sources, the SQL, and each call's tokens, time and cost.

## Question set

Drafting needs `COP_GEMINI_API_KEY` and the Version-Aware RAG API (`vrag serve`) on port 8000.

```sh
uv run python -m copilot_eval draft     # top up the quotas; cached and resumable
uv run python -m copilot_eval export    # eval/questions/review.csv
uv run python -m copilot_eval apply     # after marking approve / reject
uv run python -m copilot_eval verify    # gold SQL still gives the stored answers
uv run python -m copilot_eval freeze    # hash the test split once all are reviewed
```

## Evaluation

With both MCP servers running (above) and a reviewed question set:

```sh
uv run python -m copilot_eval run --strategy s1 --split dev   # s1 to s4; resumable
uv run python -m copilot_eval tune                            # S3 threshold from the s1-s3 dev runs
uv run python -m copilot_eval score --split dev               # report.md from the stored runs
uv run python -m copilot_eval ceiling --split test            # routing ceiling and figure
uv run python -m copilot_eval agreement --split test          # S5 agreement as a review flag
```

`ceiling` and `agreement` also run on the committed evidence: add `--runs docs/evidence`.

The test split is frozen (hash in `eval/questions/test_freeze.json`) and `run --split test` refuses to start
if it changes. Use `--split adversarial` for the adversarial questions.

Reports: [`reports/COP_technical_report.md`](reports/COP_technical_report.md) (routing
results) and [`reports/COP-4_security.md`](reports/COP-4_security.md) (attacks and faults).

## Stored evidence

`docs/evidence/test/` and `docs/evidence/adversarial/` hold the per-question runs behind the report tables
(`summary.json` has per-question correctness, accuracy, CIs and cost). Olist result rows are replaced by a row
count because the dataset is CC BY-NC-SA and is never committed, so re-scoring needs the data (see the README's data licence);
the tables themselves read from `summary.json`. Regenerate the copy with
`python eval/scripts/export_evidence.py`. The dev split is not included: its runs predate the scoring fixes.
