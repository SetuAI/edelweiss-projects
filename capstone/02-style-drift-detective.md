# Project 2: Style Drift Detective (Multi-Agent Mandate Surveillance)

**Level:** Advanced
**Main concepts:** multi-agent collaboration, RAG over fund documents, rules as code, point-in-time data, time-series cause analysis

---

## 1. The story

Every mutual fund scheme has a **mandate**: rules about what it may hold. Under SEBI's scheme categorisation rules, for example, a Large Cap Fund must keep at least 80% of its equity money in large-cap stocks. Each scheme's own **Scheme Information Document (SID)** adds more rules: sector limits, maximum per stock, allowed instruments.

**Style drift** is when a fund slowly moves away from its mandate. For example, a "Large Cap" fund quietly holding more mid-caps to chase returns. It's a compliance risk and it misleads investors.

The question the system answers every month:

> "Which of our 40 schemes are drifting away from their mandate, since when, and why?"

---

## 2. What you are expected to deliver

| # | Deliverable | What "done" looks like |
|---|---|---|
| 1 | Synthetic SIDs | 40 SID documents (PDF/Word) with realistic mandate sections, generated from templates with variation |
| 2 | Synthetic portfolio history | 12 months of month-end (and some daily) holdings for 40 schemes |
| 3 | Point-in-time classification history | Large/mid/small-cap lists that change every 6 months |
| 4 | Rules answer key | Hand-written JSON rules for every SID |
| 5 | Mandate Reader | Turns SID text into structured, validated JSON rules |
| 6 | Agent team | Six agents (below), orchestrated in LangGraph |
| 7 | Per-scheme compliance report | Breach / no breach, timeline, cause, evidence, chart |
| 8 | Monthly summary dashboard | All 40 schemes, status and trend (Streamlit) |
| 9 | Evaluation script | Scores rule extraction, case detection, cause and drift start date |

---

## 3. Domain primer

- **Market-cap classification (India):** stocks are ranked by full market capitalisation. Top 100 = large cap, 101–250 = mid cap, 251 onward = small cap. AMFI publishes this list every six months, and funds use it for the next half-year.
- **Scheme categories and core rules (examples):** Large Cap ≥ 80% in large caps; Mid Cap ≥ 65% in mid caps; Small Cap ≥ 65% in small caps; Sectoral/Thematic ≥ 80% in the stated sector/theme.
- **SID-level rules (examples):** max 10% in any single stock; max 25% in any sector; no derivatives except for hedging; debt funds: minimum average credit rating, max exposure to below-AA paper.
- **Rebalancing window:** if a fund passively breaches a limit (because of price moves or reclassification), regulations typically allow a period to rebalance. Model this as a configurable window (e.g. 30 days) rather than claiming a specific number.
- **Active vs passive breach:** active = the manager bought something that caused the breach; passive = prices moved, the list changed, or ratings were downgraded.
- **Credit rating:** AAA, AA+, AA, … Converting ratings to numbers (AAA=1, AA+=2, …) lets you compute an average credit quality.

---

## 4. The synthetic data

### Tables (PostgreSQL)

| Table | Key columns |
|---|---|
| `schemes` | scheme_id, name, category, sid_doc_id |
| `securities` | security_id, name, sector, type (equity/bond) |
| `holdings` | scheme_id, date, security_id, quantity, market_value, weight |
| `trades` | scheme_id, date, security_id, side, quantity |
| `prices` | security_id, date, close |
| `cap_classification` | security_id, valid_from, valid_to, cap_bucket |
| `ratings` | security_id, valid_from, valid_to, rating |

### SIDs

Generate SIDs from templates, but vary the wording so rules can't be extracted with regex alone ("not more than 10% of net assets in a single issuer" vs "single-issuer exposure shall be capped at ten per cent"). Include boilerplate, tables and footnotes. Plant one SID with a rule hidden in a table and one with an exception clause ("except for index constituents").

### What gets planted

| # | Case | How to plant it | Correct cause |
|---|---|---|---|
| 1 | **Slow drift** | Large-cap fund's large-cap share falls 92% → 78% over 6 months through gradual mid-cap buying | Active: manager bought mid-caps; breach date = first month below 80% |
| 2 | **Short single-stock breach** | One stock > 10% for 3 days, then trimmed | Active or price-driven (decide and record in answer key); breach resolved within window |
| 3 | **Sector fund outside sector** | Banking fund holds 3 non-financial stocks totalling 25% | Active: out-of-mandate purchases |
| 4 | **False alarm: reclassification** | A stock moves from large to mid cap in the semi-annual list update; the fund didn't trade | Passive: list changed, **not the fund's fault** |
| 5 | **Rating downgrades** | Debt fund's average credit quality drops because two issuers are downgraded; no new purchases | Passive: downgrades, not buying |

Also add normal "noise": most schemes stay compliant with small month-to-month movements.

---

## 5. Architecture

```
Supervisor (LangGraph Send: batches of schemes in parallel)
   │
   ├── Mandate Reader ──── RAG over SIDs (Docling → Qdrant) ──► rules.json (validated)
   ├── Portfolio Analyst ── MCP: holdings DB ──► monthly portfolio mix
   ├── Classification Agent ── MCP: classification + ratings history ──► point-in-time buckets
   │
   └── Drift Investigator (code-first) ──► breaches, start date, cause decomposition
             │
       Compliance Writer ──► per-scheme report ──► Streamlit dashboard, audit log
```

### Agent 1: Mandate Reader

**What is it?** An agent that reads each SID and turns its rules into structured, checkable JSON.

**Why?** Rules live in legal text. Checks must run as code. This agent is the bridge.

**How it works:**

1. Docling parses the SID (keeping tables and headings).
2. Retrieve the investment-restrictions and asset-allocation sections (RAG over that scheme's SID only).
3. The model outputs rules in a fixed schema, e.g.:
   ```json
   {"rule_id": "LC-MIN-LARGE", "type": "min_bucket_weight", "bucket": "large",
    "threshold": 0.80, "scope": "equity", "source": {"doc": "SID-07", "page": 12, "quote": "..."}}
   ```
4. **Validation by code:** Pydantic schema; thresholds between 0 and 1; known rule types only; every rule must have a source quote that actually appears in the document.
5. Rules for the scheme's SEBI category are added from a fixed, hand-written library (not extracted), then merged.

**Tool options:**

- **Option A:** structured output (JSON schema) from the model + Pydantic validation.
- **Option B:** a rules DSL (e.g. a small YAML language) the model fills in.

**Recommendation:** Option A, with a human-review screen for rules that fail validation.

### Agent 2: Portfolio Analyst

**What is it?** Computes the monthly portfolio mix: market-cap split, sector split, top holdings, credit-rating mix.

**How it works:** MCP tools such as `get_holdings(scheme, date)`, `get_trades(scheme, from, to)`. All aggregation in pandas. The agent mostly orchestrates; the numbers come from code.

### Agent 3: Classification Agent

**What is it?** Knows which stock was large, mid or small cap **on each date**, and each bond's rating on each date.

**Why?** Point-in-time correctness. Using today's list for last year's portfolio gives wrong answers.

**How it works:** MCP tools `get_cap_bucket(security, date)` and `get_rating(security, date)`, both querying `valid_from ≤ date < valid_to`. Write tests that would fail if someone used the latest list.

### Agent 4: Drift Investigator

**What is it?** Compares portfolio vs rules over time, finds when drift started and what caused it.

**How it works (code first):**

1. Evaluate every rule for every scheme at every date → a breach time series.
2. **Drift start:** first date the trend clearly turned (e.g. first month of a sustained decline), and first breach date.
3. **Cause decomposition** for a change in bucket weight between two dates:
   - **Trading effect:** change due to buys/sells (holding prices fixed).
   - **Price effect:** change due to price moves (holding quantities fixed).
   - **Reclassification effect:** change due to bucket changes (same holdings, new list).
   - **Rating effect** (debt): change due to downgrades.
4. The model receives this decomposition and writes the explanation. It doesn't compute it.

### Agent 5: Compliance Writer

**What is it?** Writes one report per scheme from a fixed template: status, rules checked, breaches, timeline, cause, evidence (holding rows, list versions, SID quotes), recommended action.

**Rule:** a passive breach caused by reclassification or downgrades is labelled clearly as **not a manager action**.

### Agent 6: Supervisor

**What is it?** Runs the 40 schemes in parallel batches (LangGraph `Send`), collects results, retries failures, builds the monthly summary.

**Tool options:**

- **Option A:** LangGraph with `Send` for fan-out and a reducer to collect.
- **Option B:** a supervisor-agent pattern (langgraph-supervisor), where a model chooses which agent runs next.

**Recommendation:** Option A. The workflow is fixed; parallelism matters more than flexibility.

---

## 6. Walkthrough: the reclassification false alarm

1. Portfolio Analyst: Bluepeak Large Cap's large-cap share dropped from 83% to 79% between March and April.
2. Classification Agent: Stock M was large cap until 31 March and mid cap from 1 April (new list).
3. Drift Investigator: trading effect 0.0%, price effect −0.3%, **reclassification effect −3.7%**.
4. Writer: "Passive breach caused by the semi-annual classification update, not by trading. Rebalancing window applies; deadline [date]." Status: watch, not violation.

---

## 7. Evaluation

| Criterion | Target | How to measure |
|---|---|---|
| Planted cases | All 5 found with the right cause | Compare with answer key |
| Reclassification case | Labelled "not the fund's fault" | Cause field = reclassification |
| Rule extraction | ≥ 90% match with hand-written rules | Field-by-field comparison (type, threshold, scope) |
| Drift start date | Within one month | Compare with answer key |
| False positives | Report count on the 35 "clean" schemes | Should be near zero |
| Point-in-time | No future list used | Automated test with a deliberately changed future list |
| Scale | 40 schemes × 12 months; report runtime | From Langfuse |

---

## 8. Milestones (suggested 5 weeks)

1. Data generator, classification history, SIDs, answer keys.
2. Docling + Mandate Reader + validation; measure extraction accuracy early.
3. Portfolio and Classification MCP tools; rule engine in code.
4. Drift Investigator decomposition; Compliance Writer.
5. Supervisor parallelism, dashboard, evaluation, demo.

---

## 9. Common mistakes

- Using the current classification list for historical dates.
- Trusting extracted rules without validation.
- Letting the model decide "why" without the effect decomposition.
- Blaming the manager for passive breaches.
- One huge prompt for all 40 schemes instead of parallel per-scheme work.

## 10. Stretch goals

- Daily (not monthly) checks, with the rebalancing-window countdown.
- Peer comparison: is this fund drifting more than others in its category?
- Alerting in Teams/Slack with a link to the report.
- Detect "closet indexing" (fund too close to its benchmark).

---

## Stack summary

| Layer | Recommended | Alternatives |
|---|---|---|
| Orchestration | LangGraph (`Send` + reducers) | langgraph-supervisor, CrewAI |
| SID parsing | Docling | Unstructured |
| SID search | Qdrant | pgvector |
| Data | PostgreSQL | DuckDB |
| Tools | FastMCP | LangGraph function tools |
| Calculations | pandas | Polars |
| Validation | Pydantic | JSON Schema |
| UI | Streamlit | React |
| Tracing | Langfuse | Arize Phoenix |
