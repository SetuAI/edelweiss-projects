# Project 5: AI Investment Committee (Debating Multi-Agent System with Point-in-Time Backtesting)

**Level:** Advanced (the most ambitious)
**Main concepts:** debate-style multi-agent systems, point-in-time data discipline, structured decision memos, backtesting, calibration

---

## 1. The story

Before a fund adds or removes a stock, the investment committee meets. Analysts present the case for buying, others argue against, the risk team raises concerns, and the chair decides. The decision and the reasons are written in a committee memo.

The goal is an **internal research assistant** that runs this debate with agents, so human analysts get a well-argued memo to start from. It's a research tool for the team, **not advice to investors**.

The question it answers:

> "Should our Flexi Cap Fund add Company X to its portfolio? Give the bull case, the bear case, the risks, and a recommendation with dissent recorded."

---

## 2. What you are expected to deliver

| # | Deliverable | What "done" looks like |
|---|---|---|
| 1 | Point-in-time data store | Documents, prices and financials, each with an `available_from` timestamp |
| 2 | Leak tests | Automated tests proving no agent ever sees data after the decision date |
| 3 | Six agents + debate loop | Described below; two rounds of rebuttal |
| 4 | Committee memo | Fixed structure; every number traceable to a source and date; dissent recorded |
| 5 | Backtest harness | 30 historical decisions run as of their dates |
| 6 | Baselines | Single agent (no debate) and "always buy" |
| 7 | Evaluation report | Outcome comparison, calibration analysis, human-panel rating of reasoning |

---

## 3. Domain primer

- **Flexi Cap Fund:** can invest across large, mid and small caps (SEBI requires a minimum overall equity allocation, typically 65%).
- **Bull / bear case:** the strongest arguments for and against.
- **Valuation metrics:** P/E (price ÷ earnings per share), EV/EBITDA, P/B, earnings growth, margins, ROE, debt/equity.
- **Concentration and overlap:** how much the fund's sector weight would change, and whether the fund already holds similar exposure.
- **Liquidity:** can the fund build or exit the position without moving the price (e.g. position size vs average daily traded value)?
- **Lookahead bias:** using information that wasn't available at the decision time. The single most common reason backtests look brilliant and fail in reality.
- **Calibration:** if the system says "70% confident" on many decisions, roughly 70% of them should turn out right.

---

## 4. The data

You may use **public historical data** for a set of real listed companies (annual reports, earnings call transcripts, prices), or fully synthetic companies. If you use real data, it must be publicly available, used only for internal research testing, and every document must carry its true publication date.

### Stores

| Store | Content | Point-in-time field |
|---|---|---|
| Qdrant | Annual reports, earnings call transcripts, news | `published_at` on every chunk |
| PostgreSQL `prices` | Daily prices, volumes | `date` (available end of that day) |
| PostgreSQL `financials` | Quarterly statements | `available_from` = filing/announcement date, **not** period end |
| PostgreSQL `portfolio` | The fund's holdings by date | `date` |
| Mandate rules | Fund's allowed universe and limits | versioned by date |

**Key subtlety:** Q4 results for the period ending 31 March may only be published in May. On 1 April they are not available.

### Planted traps (for leak tests)

- A news article dated one day after a decision date that reveals a big move.
- A restated financial statement: the original and restated versions with different `available_from` dates.
- A document whose period date is before the decision date but whose publication date is after it.

---

## 5. Architecture

```
Decision request (fund, stock, as_of_date)
        │
  Point-in-time gateway  ◄── every tool and retriever goes through it (filters by as_of_date)
        │
  ┌─────┼──────────┬──────────────┬──────────────┐
 Bull   Bear     Quant         Risk          Mandate
 Analyst Analyst Analyst(MCP)  Officer(MCP)  Checker
  └─────┴────┬─────┴──────────────┴──────────────┘
         Round 1: opening cases
         Round 2: rebuttals (each reads the others)
             │
       Committee Chair ──► memo (recommendation, confidence, dissent, sources)
             │
    Backtest harness ──► outcomes, baselines, calibration ──► Langfuse comparisons
```

### Component 1: Point-in-time gateway

**What is it?** One layer that every data access goes through. It receives `as_of_date` from the run state and applies it to every query and retrieval.

**Why?** If the date filter lives in each agent's prompt, someone will forget it. Put it in code, in one place.

**How it works:**

- Qdrant: filter `published_at ≤ as_of_date` on every search.
- SQL: every MCP tool adds `available_from ≤ as_of_date`.
- Agents have **no** direct database or web access.
- Every returned item carries its source and date, which are logged.

### Component 2: The agents

| Agent | Role | Data it uses |
|---|---|---|
| **Bull Analyst** | Makes the strongest case for | Annual reports, earnings call transcripts (RAG) |
| **Bear Analyst** | Makes the strongest case against | Same sources, plus negative news |
| **Quant Analyst** | Valuation numbers, growth, margins, volatility, all calculated in code | MCP over financial statements and price data |
| **Risk Officer** | Concentration: sector weight change, overlap with existing holdings, liquidity | MCP over the fund's current portfolio |
| **Mandate Checker** | Is this stock even allowed under the fund's rules? | Fund mandate rules |
| **Committee Chair** | Runs two rounds of debate, then writes the final memo | All agent outputs |

**Design rules:**

- Quant and Risk outputs are **numbers from code** with their sources; the analysts must use these numbers, not invent their own.
- The Mandate Checker can **veto**: if the stock isn't allowed, the memo says so and the debate stops.
- Each claim in an argument cites a source (doc + date, or tool result ID).

### Component 3: The debate loop

**How it works (LangGraph):**

1. **Round 1:** Bull and Bear write opening cases in parallel (with the Quant and Risk outputs as shared facts).
2. **Round 2:** each reads the other's case and writes a rebuttal: which points are wrong, which are right, and what changes.
3. **Chair:** summarises points of agreement and disagreement, makes a recommendation (Add / Don't add / Watch), gives a confidence level (e.g. 1–5 or a probability), and **records dissent** whenever agents still disagree.

**Tool options:**

- **Option A:** explicit LangGraph graph with a fixed number of rounds.
- **Option B:** an open-ended group chat (e.g. AutoGen-style) where agents speak until the chair stops them.

**Recommendation:** Option A. Fixed rounds are reproducible and comparable across backtest runs.

### Component 4: The memo

Fixed sections: Summary and recommendation · Confidence · Bull case · Bear case · Key numbers (table with source and date for each) · Risk and concentration · Mandate check · Points of disagreement / dissent · Sources list.

A checker in code verifies that every number in the memo appears in a tool result or source document.

### Component 5: Backtest harness

**How it works:**

1. Pick 30 historical decision dates and stocks (spread across sectors and market conditions).
2. Run the committee as of each date, with only the data available then.
3. Record recommendation and confidence.
4. Compute the outcome over the next 6 and 12 months: stock return vs the fund's benchmark.
5. Run the same 30 cases with baselines: **single agent** (one prompt, same data, no debate) and **always buy**.

The aim isn't to beat the market. The aim is to measure whether debate produces better-reasoned, better-calibrated memos than a single agent, and whether the confidence scores mean anything.

### Component 6: Evaluation and calibration

- **Outcome hit rate** by method (debate, single agent, always buy).
- **Calibration:** group decisions by confidence level; compare stated confidence with hit rate (reliability table; Brier score if you use probabilities).
- **Reasoning quality:** a human panel rates memos blind (which method made it is hidden) on a rubric: evidence use, balance, risk coverage, clarity.
- **Run-to-run variance:** run each case 3 times; report how often the recommendation changes.

With only 30 cases, results are noisy. State that honestly in the report.

---

## 6. Walkthrough: one backtest decision

1. Request: Flexi Cap Fund, Company X, as of 1 March 2024.
2. Gateway: excludes the Q3 results announced 5 March 2024 and any news after 1 March.
3. Quant: P/E, 3-year revenue CAGR, margin trend, 1-year volatility (code).
4. Risk: adding a 2% position raises the fund's sector weight from 14% to 16%; overlap with 2 existing holdings.
5. Mandate: allowed.
6. Debate: Bull argues margin expansion; Bear argues valuation stretched vs peers; rebuttals.
7. Chair: "Watch", confidence 3/5, dissent: Bull Analyst recommends Add.
8. Harness: 6-month outcome recorded; compared with single-agent memo for the same date.

---

## 7. Evaluation

| Criterion | Target |
|---|---|
| Lookahead | Zero leaks, proven by automated tests (including the planted traps) |
| Traceability | Every number in a memo traceable to a source document and its date |
| Comparison | Written comparison of debate vs single agent on reasoning quality (human panel) and calibration |
| Dissent | Recorded whenever agents disagree, not hidden in the final memo |
| Reproducibility | Same inputs → same recommendation in most reruns; variance reported |

---

## 8. Milestones (suggested 6 weeks)

1. Data collection with publication dates; point-in-time gateway; leak tests first.
2. Quant and Risk MCP tools (code calculations, unit-tested).
3. Bull / Bear analysts with RAG and citations; Mandate Checker.
4. Debate loop and Chair memo; number-traceability checker.
5. Backtest harness and baselines.
6. Calibration analysis, human panel, final report and demo.

---

## 9. Common mistakes

- Filtering by period date instead of publication date.
- Letting agents use the model's own memory of what happened later (the model may "know" the future from training data). Mitigation: instruct agents to use only provided sources, flag any claim without a source, prefer synthetic or lesser-known companies, and note this limitation in the report.
- Debate where agents just agree with each other. Give each role a strong, distinct instruction.
- Hiding dissent in the chair's summary.
- Claiming market-beating results from 30 noisy samples.

## 10. Stretch goals

- A "devil's advocate" third round targeting the chair's draft.
- Position sizing suggestion with risk limits.
- Sell/trim decisions for existing holdings.
- Compare different models as the Chair.

---

## Stack summary

| Layer | Recommended | Alternatives |
|---|---|---|
| Orchestration | LangGraph (multi-round loop) | AutoGen-style group chat |
| Documents | Qdrant with `published_at` metadata | pgvector |
| Financials and prices | PostgreSQL with `available_from` | DuckDB |
| Tools | FastMCP | LangGraph function tools |
| Calculations | pandas | Polars |
| Parsing | Docling | Unstructured |
| Tracing and run comparison | Langfuse | Arize Phoenix |
| Testing | pytest (leak tests) | — |
