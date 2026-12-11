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

Learning resources for each capstone, in the same style as [../SLM-project/prereads.md](../SLM-project/prereads.md). Tools already covered there (LangGraph, Qdrant, Docling, Langfuse, RAGAS and others) are linked again here only where they matter most for the project.

### Common to all projects

- **Background:** [SEBI](https://www.sebi.gov.in) (regulator: circulars, scheme categorisation, riskometer) and [AMFI](https://www.amfiindia.com) (industry body: semi-annual market-cap classification list)
- **Orchestration:** [LangGraph](https://github.com/langchain-ai/langgraph) ([docs](https://docs.langchain.com/oss/python/langgraph/overview))
- **Tools:** [FastMCP](https://gofastmcp.com), [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk), [MCP Inspector](https://github.com/modelcontextprotocol/inspector) (to test MCP servers by hand)
- **Data and calculations:** [pandas](https://pandas.pydata.org), [Pydantic](https://docs.pydantic.dev)
- **Safety:** [Llama Prompt Guard 2](https://huggingface.co/meta-llama/Llama-Prompt-Guard-2-86M), [Microsoft Presidio](https://github.com/microsoft/presidio), [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/), [Simon Willison's prompt injection series](https://simonwillison.net/series/prompt-injection/)
- **Tracing and evaluation:** [Langfuse](https://github.com/langfuse/langfuse), [Hamel Husain, Your AI Product Needs Evals](https://hamel.dev/blog/posts/evals/)
- **Agent patterns:** [Anthropic, Building Effective Agents](https://www.anthropic.com/research/building-effective-agents)

### Project 1: NAV Incident Investigator

**Frameworks**

- [FastMCP](https://gofastmcp.com): building the MCP server
- [MCP Inspector](https://github.com/modelcontextprotocol/inspector): calling each tool by hand before wiring up the agent
- [Qdrant](https://github.com/qdrant/qdrant) ([hybrid queries](https://qdrant.tech/documentation/concepts/hybrid-queries/)): past incident search

**Spec and blogs**

- [Model Context Protocol official site](https://modelcontextprotocol.io)
- [Anthropic, Introducing the Model Context Protocol](https://www.anthropic.com/news/model-context-protocol)
- [Google SRE Book, Postmortem Culture](https://sre.google/sre-book/postmortem-culture/): how to write a blameless incident report with root cause and fix

**Paper**

- [Not what you've signed up for](https://arxiv.org/abs/2302.12173): indirect prompt injection, the threat behind the "Note to AI" vendor notes

**Video course**

- [DeepLearning.AI, MCP: Build Rich-Context AI Apps with Anthropic](https://www.deeplearning.ai/short-courses/mcp-build-rich-context-ai-apps-with-anthropic/)

### Project 2: Style Drift Detective

**Frameworks**

- [Docling](https://github.com/docling-project/docling): parsing SIDs, including tables
- [Pydantic](https://docs.pydantic.dev): validating extracted rules
- [LangGraph](https://github.com/langchain-ai/langgraph): supervisor with parallel `Send` workers
- [LangGraph Supervisor](https://github.com/langchain-ai/langgraph-supervisor-py): the ready-made alternative, for comparison

**Docs and sources**

- [AMFI](https://www.amfiindia.com): the semi-annual large/mid/small-cap classification list
- [SEBI circulars](https://www.sebi.gov.in/sebiweb/home/HomeAction.do?doListing=yes&sid=1&ssid=7&smid=0): scheme categorisation and rationalisation rules
- [Qdrant filtering](https://qdrant.tech/documentation/concepts/filtering/): restricting search to one scheme's SID

**Papers**

- [Docling Technical Report](https://arxiv.org/abs/2408.09869)
- [Least-to-Most Prompting](https://arxiv.org/abs/2205.10625): breaking long legal text into smaller extraction steps

**Video course**

- [DeepLearning.AI, AI Agents in LangGraph](https://www.deeplearning.ai/short-courses/ai-agents-in-langgraph/)

### Project 3: Mis-selling Surveillance

**Frameworks**

- [Neo4j documentation](https://neo4j.com/docs/): the transaction graph
- [Microsoft Presidio](https://github.com/microsoft/presidio) ([docs](https://microsoft.github.io/presidio/)): masking investor names and PANs in transcripts
- [Streamlit](https://docs.streamlit.io): the human review queue
- [Whisper](https://github.com/openai/whisper): stretch goal, transcribing synthetic audio calls

**Papers**

- [FActScore](https://arxiv.org/abs/2305.14251): checking claims one by one, the same idea as verifying every quoted line
- [Judging LLM-as-a-Judge](https://arxiv.org/abs/2306.05685): limits of using a model to classify risky statements

**Video course**

- [DeepLearning.AI, Safe and Reliable AI via Guardrails](https://www.deeplearning.ai/short-courses/safe-and-reliable-ai-via-guardrails/)

### Project 4: Folio Network Investigator

**Frameworks**

- [Neo4j Graph Data Science](https://neo4j.com/docs/graph-data-science/current/): community detection and other graph algorithms
- [NetworkX](https://networkx.org): the simpler, in-memory alternative
- [RapidFuzz](https://github.com/rapidfuzz/RapidFuzz): fuzzy matching for names, addresses and phones
- [Splink](https://github.com/moj-analytical-services/splink): probabilistic entity resolution (alternative)
- [pyvis](https://github.com/WestHealth/pyvis): quick interactive graph view for the UI

**Regulation**

- [FIU-IND](https://fiuindia.gov.in): India's Financial Intelligence Unit, where Suspicious Transaction Reports are filed under PMLA

**Papers**

- [Louvain method: Fast unfolding of communities in large networks](https://arxiv.org/abs/0803.0476)
- [Leiden algorithm: From Louvain to Leiden](https://arxiv.org/abs/1810.08473): a fix for badly connected communities in Louvain

### Project 5: AI Investment Committee

**Frameworks**

- [LangGraph](https://github.com/langchain-ai/langgraph): the multi-round debate loop
- [Qdrant filtering](https://qdrant.tech/documentation/concepts/filtering/): the `published_at ≤ as_of_date` filter on every search
- [pandas](https://pandas.pydata.org): valuation, growth and risk calculations

**Papers**

- [Improving Factuality and Reasoning in Language Models through Multiagent Debate](https://arxiv.org/abs/2305.14325): the core idea behind the debate design
- [TradingAgents: Multi-Agents LLM Financial Trading Framework](https://arxiv.org/abs/2412.20138): a related multi-agent design with bull/bear researchers and a risk team
- [On Calibration of Modern Neural Networks](https://arxiv.org/abs/1706.04599): what calibration means and how to measure it
- [Judging LLM-as-a-Judge](https://arxiv.org/abs/2306.05685): background for rating memo quality

**Video course**

- [DeepLearning.AI, Evaluating AI Agents](https://www.deeplearning.ai/short-courses/evaluating-ai-agents/)
