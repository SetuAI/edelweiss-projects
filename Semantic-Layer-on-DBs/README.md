# Semantic Layer + Graph RAG over 364M Financial Records (Azure)

People in Finance, Sales and Operations ask questions in plain English, such as *"What was the net inflow for equity schemes in FY24?"*. The system answers with **the correct number from the database**, **a short explanation**, and **a note on how the number was calculated**. The source data is about 364 million mutual fund records (around 100 GB, 3 financial years).

> **The one rule:** the LLM never reads the 364M records. It reads only small definitions (a few KB) and a small result (a few rows). The database does all the heavy work. This keeps numbers exact, token cost flat and answers fast, however large the data grows.

## Architecture

![Semantic Layer + Graph RAG architecture](semantic_layer_architecture.png)

[Open the full-size diagram (SVG)](semantic_layer_architecture.svg). Numbers 1–9 in the diagram match the steps below.

### The three stages

| Stage | When it runs | What it does |
|---|---|---|
| **1 · Data foundation** | Once, then every night | Load the data into Synapse, partition it by financial year and month, build small summary tables in Azure SQL DB, write the semantic layer YAML, build the join graph and the AI Search index |
| **2 · Every question** | Every time a user asks | Check the user and the question, look in the cache, route, build or write SQL, run it, explain the small result |
| **3 · Evaluation** | Before every release | Replay a golden set of signed-off questions through the real API and block the release if the agreed targets fail |

### How one question flows (Stage 2)

```
User: "Net inflow for equity schemes in FY24?"
  │
  ▼ [3] Entra ID sign-in → FastAPI (App Service) checks token + department role
  ▼ [4] Input guardrail (write/delete, prompt injection, off-topic, length)   → blocked: polite refusal
  ▼ [4] Redis cache (key = department + normalised question)                  → hit: answer in ms
  ▼ [5] Router, cheapest first:
  │       Check 1  synonym match (plain Python, free)
  │       Check 2  meaning match (Azure AI Search vector score)
  │       Check 3  small LLM, only when the score is in between
  │         ├── metric found → PATH 1
  │         ├── no metric    → PATH 2
  │         └── unclear      → one clarifying question ("FY26 or calendar 2025?")
  ▼ [6] PATH 1 · Semantic layer: LLM fills a small JSON form → Python builds SQL from approved YAML
  │       formulas → runs on summary tables in Azure SQL Database (~12 rows, not ~120M)
  ▼ [7] PATH 2 · Graph RAG + text-to-SQL: join graph finds the 2–4 tables → LLM writes SQL →
  │       sqlglot validator (SELECT only, date filter, TOP 1000, allowed tables, max 2 retries)
  │       → runs on Synapse, reading only the partitions asked for
  ▼ [8] LLM explains the small result (no maths) → output guardrail checks every number
  ▼ [8] Reply · save in Redis · one trace to Application Insights
```

### Why two paths and a router

| Option | Numbers match official definitions | Answers unusual questions | Tokens per question |
|---|---|---|---|
| A · Plain text-to-SQL | No | Yes | High |
| B · Graph RAG over the schema | Not always | Yes | Medium |
| C · Semantic layer only | Yes | No | Low |
| **D · Both + routing (chosen)** | **Yes (Path 1)** | **Yes (Path 2)** | **Low on most questions** |

- **Path 1** handles reporting questions: totals, trends, breakdowns, comparisons, top-N. The shape is: *defined metric × allowed dimensions × known filters × clear period*. The LLM never writes SQL here.
- **Path 2** handles investigation questions, such as conditions across time ("redeemed within 30 days of buying"), set comparisons, and day-over-day NAV changes. Its answers are tagged *"AI-generated query, please verify"* and show their SQL.
- **Two databases:** Synapse Dedicated SQL Pool handles large scans but allows few queries at once. Common questions therefore go to small summary tables in Azure SQL DB, and Synapse is kept for the rare Path 2 questions.
- **Learning loop:** frequent Path 2 questions get a finance-approved formula in `metrics.yaml` and move to Path 1. The share of Path 1 answers rises over time.

### Azure services

| Service | Job in this system |
|---|---|
| Microsoft Entra ID | SSO sign-in, department app roles, Managed Identity |
| Azure App Service | Chat UI + FastAPI backend, 2+ instances, autoscale |
| Azure Container Apps (Jobs) | Nightly summary rebuild, index refresh, cache flush |
| Microsoft Foundry (Azure OpenAI) | Mini model (router check 3, form filling), main model (Path 2 SQL, answer text), `text-embedding-3-small` |
| Azure AI Search | `semantic-metrics` index: a few hundred metric entries, hybrid keyword + vector |
| Azure Managed Redis | Answer cache, rate-limit counters, clarification sessions |
| Azure SQL Database | Summary tables (Path 1), query log, feedback |
| Azure Synapse Dedicated SQL Pool | 364M raw rows, columnstore, hash-distributed, partitioned by FY → month (Path 2 + nightly job only) |
| Azure Blob Storage | YAML copies, `graph.json`, golden set, eval results, log exports |
| Azure Key Vault | Every secret, read through Managed Identity |
| Application Insights | One trace per question, dashboards, alerts |

### Security in layers

Entra ID sign-in → department role + row-level security in **both** databases → input guardrail → SQL validator → read-only DB logins → Key Vault + Managed Identity → the LLM never sees raw rows.

### The semantic layer (the heart of Path 1)

Six YAML files, owned by the finance team and kept in Git: `entities.yaml`, `metrics.yaml`, `dimensions.yaml`, `joins.yaml`, `synonyms.yaml`, `rules.yaml` (plus `roles.yaml` for access).

```yaml
gross_inflow:
  description: Money that came into the fund from purchases, SIPs and switch-ins
  table: txn_hdr
  column: amt
  calculation: SUM
  filters: ["txn_type IN ('PUR','SIP','SWI')"]
  date_column: txn_date
  summary_table: summary_flows_monthly
  allowed_dimensions: [category, scheme, month, fy, region]
  owner: Finance
```

## Documents in this folder

| File | What it covers |
|---|---|
| [docs/Project_Understanding.pdf](docs/Project_Understanding.pdf) | Start here. The problem, the four options considered, why Semantic layer + Graph RAG with routing was chosen, how the router decides |
| [docs/Architecture_Explanation.pdf](docs/Architecture_Explanation.pdf) | Block-by-block walkthrough of every component and Azure service, security, cost, pitfalls, open questions |
| [docs/Project_Walkthrough.pdf](docs/Project_Walkthrough.pdf) | Follows six real questions (Path 1, Path 2, unclear, cache hit, blocked, validator retry) showing what goes in and out at each step |
| [docs/Project_Structure.pdf](docs/Project_Structure.pdf) | Every folder and file of the repository, what it stores, and which architecture step it serves |
| [docs/Build_Guide.pdf](docs/Build_Guide.pdf) | 11 build phases (0–10) with steps, checks, "done when" criteria and common mistakes |
| [semantic_layer_architecture.svg](semantic_layer_architecture.svg) / [.png](semantic_layer_architecture.png) | End-to-end architecture diagram |
| [links.md](links.md) | Blogs, articles, research papers, docs and videos behind each part of the project |

## Build order at a glance

| Phase | What we build |
|---|---|
| 0 | Setup, dev Azure resources (Bicep), synthetic sample data with real table names |
| 1 | Semantic layer v1: 5 finance-approved metrics, loader + checks, FY helper |
| 2 | Router: synonym match → AI Search → small LLM; clarifying questions |
| 3 | Path 1: summary tables, form filler, form validator, SQL templates, SQL builder |
| 4 | End-to-end `POST /ask` with guardrails and tracing |
| 5 | Path 2: join graph, SQL writer, sqlglot validator, Synapse |
| 6 | Entra roles, row-level security, Key Vault, rate limit, cache |
| 7 | Real 364M rows: partitioned load, nightly job, reconcile with MIS reports |
| 8 | Golden set evaluation, LLM judge, load test, release gate |
| 9 | Prod deploy, chat UI, dashboards and alerts, runbook |
| 10 | Pilot with one department and the weekly learning loop |

## Three ideas to remember

1. **The database counts, the LLM talks.** No raw rows to the LLM, no arithmetic by the LLM.
2. **Approved formulas first.** Most questions go through Path 1, built from finance-signed YAML. LLM-written SQL is the validated fallback.
3. **Never guess.** Ambiguous questions get one clarifying question, and every number in an answer is checked against the result.
