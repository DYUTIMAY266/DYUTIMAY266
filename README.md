# Dyutimay Satapathy

AI/ML and data engineering. I build deterministic Python CLIs, Pydantic v2 guardrails, and LangGraph workflows. Based in Bhubaneswar, India.

- GitHub: [DYUTIMAY266](https://github.com/DYUTIMAY266)
- LinkedIn: [dyutimay-satapathy-649176246](https://www.linkedin.com/in/dyutimay-satapathy-649176246/)

## Public repositories

### [Deep-Cognitive-Agent-Framework](https://github.com/DYUTIMAY266/Deep-Cognitive-Agent-Framework)

Stateful multi-agent orchestrator built with LangGraph. Handles planning, sub-agent delegation, workspace isolation, and provider-agnostic tool calling (Groq, Google Gemini, Ollama, Hugging Face, or custom OpenAI-compatible endpoints). Pydantic v2 guardrails cover input/output validation, PII detection, and token budgeting.

- 120 pytest test functions; latest `main` CI run passed.
- 30-case Promptfoo golden dataset covering guardrails, planning, tool calling, delegation, prompt injection, secret exfiltration, and scope boundaries.
- GitHub Actions CI runs Ruff, pytest, Bandit, and pip-audit, with a separate Promptfoo config validation and eval job.
- MIT licensed.

### [autonomous-content-engine](https://github.com/DYUTIMAY266/autonomous-content-engine)

LangGraph research-to-draft pipeline for LinkedIn and X content. Ingests keyless sources (Hacker News, ArXiv, Hugging Face Papers, RSS), deduplicates with SQLite over a 7-day window, and enforces deterministic anti-slop and factuality gates before publishing.

- 195 pytest test functions; latest `main` CI run passed.
- 30-case Promptfoo golden dataset with JSON schema assertions plus prompt-injection, secret-exfiltration, and scope-boundary cases.
- Pydantic v2 guardrails with bounded retries and PII/secret redaction.
- GitHub Actions CI runs Ruff, pytest, Bandit, and pip-audit, with a separate Promptfoo config validation and eval job.
- MIT licensed.

### [warehouse-sla-auditor](https://github.com/DYUTIMAY266/warehouse-sla-auditor)

Deterministic Python 3.11+ CLI (Typer) and Pydantic v2 engine for auditing warehouse dwell times, ranking carrier P95 bottlenecks, and quarantining clock-skew rows. Includes DataCo and Olist dataset presets and exports Markdown or JSON incident reports.

- 12 pytest test functions; latest `main` CI run passed.
- GitHub Actions CI runs Ruff lint/format checks and pytest.
- MIT licensed.

## Stack used in these repositories

- Orchestration and evaluation: LangGraph, Promptfoo, OpenAI-compatible endpoints
- Validation and CLI: Pydantic v2, Typer, Python 3.11+
- Storage: SQLite
- Quality and CI: pytest, Ruff, Bandit, pip-audit, GitHub Actions

Repository statistics and CI status above were verified against the public repositories on 16 December 2026.