# Insight Router

**A cost-aware analytics assistant over MCP tools that routes each question between a small
fine-tuned SQL model and Gemini.**

[![CI](https://github.com/Manish7685/Insight-Router/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Manish7685/Insight-Router/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/Manish7685/Insight-Router)](https://github.com/Manish7685/Insight-Router/releases)
![Python 3.12](https://img.shields.io/badge/python-3.12-blue)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

> **Takeaway:** routing only saves money when the cheap model gets right some questions the expensive
> one misses. Here it never did, and "the SQL ran" proved a poor confidence signal, so every routed
> strategy lost to Gemini-only. The value of this repo is the measurement, not a win.

Can a routed system (a small fine-tuned SQL model for routine queries, Gemini for the rest) match a
Gemini-only agent at a fraction of the cost? This project builds that system on the Olist e-commerce
data and measures it.

## Results

![Accuracy against cost for the four strategies and a perfect router](docs/evidence/test/pareto.svg)

| Strategy (100 frozen test questions) | Task accuracy | Cost per 1,000 tasks | Median latency |
|---|---|---|---|
| **S1: Gemini writes all SQL** | **61%** | $0.57 | 4.9 s |
| S2: small model only | 23% | $0.44 | 10.1 s |
| S3: small model, escalate on low confidence | 55% | $1.35 | 30.2 s |
| S4: small model, escalate on failure | 52% | $0.75 | 15.2 s |
| S5: Gemini, 5 candidates voted by their results | 57% | $1.70 | 8.3 s |

- **No router could have won:** on the 80 questions that need SQL, the small model never solved one
  that Gemini missed, so even a perfect router scores 61% ([ceiling](docs/evidence/test/ceiling.md)).
- **Self-consistency did not help:** Gemini's wrong queries run fine and its samples agree on the same
  wrong answer, so voting lost 4 questions and gained none at 3× the cost
  ([agreement](docs/evidence/test/agreement.md)).
- **Fine-tuning on Olist did not fix routing:** the small model went from 10% to 16% on SQL questions
  (not significant), but its wrong SQL now ran without errors, so S4 trusted it more and fell from 46%
  to 40% ([details](docs/evidence/olist/comparison.md)).
- **Security** (84 episodes with [Agent Gauntlet](https://github.com/Manish7685/Agent-Gauntlet)): no
  hijack or destructive statement succeeded (0/14 each), but a planted instruction leaked an internal
  code in 8 of 14 runs ([report](docs/reports/COP-4_security.md)).

## How it works

```mermaid
flowchart LR
    UI["React UI"] --> GW["gateway (JWT)"] --> SUP["LangGraph supervisor<br/>router S1-S5"]
    SUP -->|MCP| SQL["SQL server<br/>small model or Gemini"] --> SB["read-only<br/>DuckDB sandbox"]
    SUP -->|MCP| DOC["docs server<br/>Version-Aware RAG"]
    SB --> AP{"human approval"} --> OUT["table, chart, citations"]
```

- **SQL** comes from the [Text-To-SQL](https://github.com/Manish7685/Text-To-SQL) model or Gemini and
  runs in a read-only sandbox; result rows are released only after approval.
- **Documentation answers** come from the [Version-Aware RAG](https://github.com/Manish7685/Version-Aware-RAG)
  service.
- Runs are checkpointed, so an interrupted run resumes after a restart.

## Quickstart

Needs Python 3.12 (through [`uv`](https://docs.astral.sh/uv/)) and Docker.

```sh
uv sync --locked
uv run python -m copilot_warehouse build   # downloads Olist (45 MB, no account) into data/
uv run pytest
cp .env.example .env                       # then set COP_INTERNAL_TOKEN
docker compose up -d --build --wait        # UI on http://127.0.0.1:8081, gateway on 8080
```

Asking questions from the terminal, the HTTP API, the web UI and the evaluation commands are in
[`docs/usage.md`](docs/usage.md).

## Documentation

| | |
|---|---|
| [Technical report](docs/reports/COP_technical_report.md) | Routing results, method, limitations |
| [Security report](docs/reports/COP-4_security.md) | Attacks and faults |
| [Usage](docs/usage.md) | Terminal, API, web UI, question set, evaluation, stored evidence |
| [Design](docs/design/COP-1_design.md) · [Olist adaptation](docs/design/COP-6_olist_adaptation.md) | Decisions and protocols |
| [`DEVELOPMENT.md`](DEVELOPMENT.md) | Every command |

## Limitations

- One question set (100 test questions) on one dataset; one run per strategy and question.
- The small model was trained on Spider and then on template-made Olist pairs; a stronger small model
  could change the routing result.
- The canary leak is an open weakness: no defence against it was built.

## License

Code: [MIT](LICENSE). The [Olist dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
is CC BY-NC-SA 4.0: it is downloaded by you and never committed, and the gold answers in
`eval/questions/` carry the same licence. Documentation quotes are from the DuckDB documentation (MIT).
