# Capstone Projects

Five advanced capstone projects set in fund operations, compliance and investment research. Each one builds on the ideas in [../SLM-project](../SLM-project): RAG, MCP tools, multi-agent orchestration, guardrails, audit and evaluation.

| # | Project | Interesting because | Core skills |
|---|---|---|---|
| 1 | [NAV Incident Investigator](01-nav-incident-investigator.md) | The incident-logs idea applied to fund operations: why is this NAV wrong? | MCP server, attribution maths, root cause analysis |
| 2 | [Style Drift Detective](02-style-drift-detective.md) | Turns fund mandate documents into rules and checks them over time | Multi-agent, RAG to rules, point-in-time classification |
| 3 | [Mis-selling Surveillance](03-mis-selling-surveillance.md) | Combines numbers, graphs and conversation transcripts into one compliance case | Multi-agent over mixed data, evidence quoting, human review |
| 4 | [Folio Network Investigator](04-folio-network-investigator.md) | Finds money laundering networks that are invisible one transaction at a time | Graph algorithms + LLM explanation, Graph RAG, report drafting |
| 5 | [AI Investment Committee](05-ai-investment-committee.md) | Agents debate each other; testing must not leak future data | Debate agents, point-in-time data, backtesting, calibration |

## How each project document is organised

Every project document follows the same structure, so teams can compare them easily:

1. **The story:** the business problem, in plain language.
2. **What you are expected to deliver:** the concrete outputs a reviewer will check.
3. **Domain primer:** the finance terms you need, explained from zero.
4. **The synthetic data:** what tables and documents you must generate, and what gets planted.
5. **Architecture:** the components, one by one: what it is, why we need it, how it works, tool options and a recommendation.
6. **Walkthrough:** one planted case, followed step by step.
7. **Evaluation:** success criteria and how to measure them.
8. **Milestones:** a suggested week-by-week plan.
9. **Common mistakes:** traps previous teams fall into.
10. **Stretch goals.**

## Rules that apply to every project

These come straight from the SLM platform design and are non-negotiable in all five projects:

- **Maths in code, not in the model.** Any number (returns, weights, scores, sums) is computed by Python/SQL. The model explains numbers; it never calculates them.
- **Data is data, not instructions.** Feed notes, transcripts, documents and news can contain planted text aimed at the AI. It must be treated as content. Every project includes at least one such injection.
- **Every claim cites evidence.** A row ID, transaction ID, transcript line, document and page, or graph edge.
- **The system must be able to say "no problem here".** Every project plants at least one innocent case. Flagging it is a failure.
- **Synthetic data only.** No real investor, distributor or company data. Use fictional names (e.g. "Sahyadri Midcap Fund").
- **Answer key first.** Write the planted cases and the expected answers before building, exactly like the golden test set in Component 23 of the SLM platform.
- **Everything traced.** Every agent step and tool call is visible in Langfuse (or Arize Phoenix).

## Shared stack (reused across projects)

| Need | Default choice | Alternative |
|---|---|---|
| Orchestration | LangGraph | Plain Python for single-agent parts |
| Tools | FastMCP (MCP Python SDK) | Plain function tools inside LangGraph |
| Relational data | PostgreSQL | DuckDB for fast local prototyping |
| Vector search | Qdrant | pgvector |
| Graph | Neo4j (+ Graph Data Science) | NetworkX |
| Document parsing | Docling | Unstructured |
| Calculations | pandas / SQL | Polars |
| PII masking | Microsoft Presidio | Regex + custom recognisers |
| Injection defence | Llama Prompt Guard 2 | LLM Guard |
| Tracing | Langfuse | Arize Phoenix |
| Evaluation | pytest + answer-key scripts, DeepEval/RAGAS where text quality matters | promptfoo |
| UI | Streamlit | React |
| Model | Any capable instruct model via an OpenAI-compatible API (vLLM locally, or a hosted model) | — |

See [../SLM-project/prereads.md](../SLM-project/prereads.md) for learning resources on each tool.

---

## Reference links per project

All learning resources for the five projects (frameworks, docs, papers and video courses) are in **[links.md](links.md)**.
