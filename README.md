# Dyutimay Satapathy

AI/ML Engineer and Data Analyst focused on stateful multi-agent systems, LLM reliability engineering, and production data pipelines.

- **Location:** Bhubaneswar, Odisha, India
- **GitHub:** https://github.com/DYUTIMAY266
- **LinkedIn:** https://www.linkedin.com/in/dyutimay-satapathy-649176246/

---

## Featured Repositories

All core AI/ML repositories follow a standardized production baseline: environment-driven LLM routing (`LLM_BASE_URL`, `LLM_API_KEY`, `FAST_MODEL`, `REASON_MODEL`), Pydantic v2 input/output guardrails with secret redaction, 30-case deterministic Promptfoo golden evaluations, and GitHub Actions CI (`ruff`, `pytest`, `bandit`, `pip-audit`).

### [Deep-Cognitive-Agent-Framework (DCAF)](https://github.com/DYUTIMAY266/Deep-Cognitive-Agent-Framework)
Stateful multi-agent orchestration framework built with Python and LangGraph.
- **Architecture:** Env-driven multi-provider LLM routing with strict Pydantic v2 schema validation, bounded retries, and PII/secret redaction.
- **Verification:** 120 passing `pytest` tests, 30-case Promptfoo golden eval suite with JSON output contracts, and automated `ruff`, `bandit`, and `pip-audit` CI gates.

### [autonomous-content-engine](https://github.com/DYUTIMAY266/autonomous-content-engine)
End-to-end LangGraph research-to-draft automation pipeline with deterministic quality gates.
- **Architecture:** Keyless content ingestion, SQLite state persistence, citation verification, and anti-slop critique loops backed by env-driven fast/reasoning model routing.
- **Verification:** 195 passing `pytest` tests, 30-case Promptfoo eval suite covering schema adherence, prompt injection, and secret exfiltration, plus full GitHub Actions CI.

### [repo-forge](https://github.com/DYUTIMAY266/repo-forge)
Automated multi-agent repository scaffolding and engineering workflow engine.
- **Architecture:** Scout and Planner LangGraph agents using `GuardrailsConfig` (Pydantic v2), ASCII/length enforcement, bounded exponential backoff, and secret redaction.
- **Verification:** 54 passing `pytest` tests, 30-case Promptfoo golden dataset (`is-json` schema assertions), and dual-job CI (`lint-test-security` + `promptfoo-evals`).

### [warehouse-sla-auditor](https://github.com/DYUTIMAY266/warehouse-sla-auditor)
Deterministic Python 3.11+ CLI and Pydantic v2 auditing engine for warehouse dwell times, P95 carrier bottleneck ranking, and clock-skew data quarantine with DataCo/Olist presets (Typer, Pydantic v2, Ruff, Pytest, GitHub Actions).

---

## Technical Stack

### AI & Machine Learning
- **Agents & LLMs:** LangGraph, RAG, FAISS, Chroma, Pydantic v2, Promptfoo, LiteLLM / OpenAI-compatible routing
- **ML & Data Science:** Python, scikit-learn, Pandas, NumPy, TensorFlow, PyTorch
- **Backend & APIs:** FastAPI, Flask, Streamlit, Playwright

### Data Engineering, Testing & DevOps
- **Databases:** SQL (MySQL, SQL Server, SQLite)
- **Quality & Security:** Pytest, Ruff, Bandit, pip-audit, GitHub Actions CI/CD, Dependabot
- **Infrastructure:** Git, Docker, AWS, Azure DevOps

### BI & Visualization
- **Dashboards & Reporting:** Power BI (DAX, Power Query), Tableau, Microsoft Excel

---

## Engineering Standards

- **Zero-Secret Governance:** Environment-driven configuration with synthetic placeholders in `.env.example`, automated secret redaction, and GitHub secret scanning.
- **Deterministic Evaluations:** `temperature=0` Promptfoo golden suites validating JSON contracts, prompt injection resistance, and scope boundaries.
- **Automated Security Hygiene:** Every repository ships with MIT licensing, Dependabot automated security updates, static analysis (`bandit`), and dependency auditing (`pip-audit`).