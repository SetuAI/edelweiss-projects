# Capstone Reference Links

Learning resources for each capstone project: frameworks, docs, papers and video courses. Same style as [../SLM-project/prereads.md](../SLM-project/prereads.md).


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

**Human review**

- [LangGraph human-in-the-loop](https://docs.langchain.com/oss/python/langgraph/interrupts): pausing an agent for a reviewer, used for incident sign-off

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

**Human review**

- [LangGraph human-in-the-loop](https://docs.langchain.com/oss/python/langgraph/interrupts): the officer confirm/dismiss step before a case closes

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

**Graph RAG**

- [From Local to Global: A Graph RAG Approach (Microsoft, arXiv 2404.16130)](https://arxiv.org/abs/2404.16130): the original GraphRAG paper
- [neo4j-graphrag-python](https://github.com/neo4j/neo4j-graphrag-python): retrieving a sub-graph from Neo4j to ground the LLM's explanation
- [DeepLearning.AI, Knowledge Graphs for RAG](https://www.deeplearning.ai/short-courses/knowledge-graphs-rag/): video course on Neo4j + LLMs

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

**Point-in-time data**

- [Look-ahead bias (Investopedia)](https://www.investopedia.com/terms/l/lookaheadbias.asp): the leak the `available_from` tests must prevent

