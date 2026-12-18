# Resources: Semantic Layer + Graph RAG over Databases

Blogs, articles, research papers, docs and videos behind each part of this project, grouped by building block. Suggested reading order: section 1 → 2 → 3, then the Azure sections as you build.

## 1. Why a semantic layer for LLMs (the core idea)

| Type | Resource | Why read it |
|---|---|---|
| Blog | [dbt Labs: Semantic Layer vs. Text-to-SQL, 2026 benchmark](https://docs.getdbt.com/blog/semantic-layer-vs-text-to-sql-2026) | Side-by-side accuracy of LLM-written SQL vs. the same questions through a semantic layer. Explains the main argument for Path 1: text-to-SQL fails with plausible wrong numbers, while a semantic layer fails with a clear error |
| Blog | [dbt Labs: Why your AI will fail without a semantic layer](https://www.getdbt.com/blog/why-your-ai-will-fail-without-a-semantic-layer) | The case for "define each metric once" |
| Paper | [Semantic Layers for Reliable LLM-Powered Data Analytics: A Paired Benchmark of Accuracy and Hallucination (arXiv 2604.25149)](https://arxiv.org/abs/2604.25149) | Independent benchmark of semantic layer vs. direct SQL across three frontier models |
| Paper | [A Benchmark to Understand the Role of Knowledge Graphs on LLM Accuracy for Question Answering on Enterprise SQL Databases (data.world, arXiv 2311.07509)](https://arxiv.org/abs/2311.07509) | The widely cited result: GPT-4 accuracy on an enterprise insurance schema rose from 16% to 54% when it was given business context |
| Blog | [Google Cloud: How Looker's semantic layer enhances gen AI trustworthiness](https://cloud.google.com/blog/products/business-intelligence/how-lookers-semantic-layer-enhances-gen-ai-trustworthiness) | Same idea from the Looker / LookML side |
| Article | [Atlan: Semantic layer for text-to-SQL](https://atlan.com/know/ai-agent/semantic-layer/semantic-layer-for-text-to-sql/) | Plain-language overview of how a semantic layer feeds text-to-SQL |
| Article | [KDnuggets: Semantic Layer, the backbone of AI-powered data experiences](https://www.kdnuggets.com/2023/10/cube-semantic-layer-backbone-aipowered-data-experiences) | Intro to metrics, dimensions and entities as an API for LLMs |

## 2. Semantic layer tools and specs (how `metrics.yaml` style definitions work)

| Type | Resource | Why read it |
|---|---|---|
| Docs | [dbt Semantic Layer docs](https://docs.getdbt.com/docs/use-dbt-semantic-layer/dbt-sl) | Closest real-world equivalent of our YAML semantic layer |
| Code | [MetricFlow (GitHub)](https://github.com/dbt-labs/metricflow) | Open-source engine that turns metric definitions into SQL, the same job as our `sql_builder.py` |
| Code | [Cube (GitHub)](https://github.com/cube-js/cube) | Open-source headless semantic layer with SQL/REST/GraphQL APIs |
| Blog | [Cube: How semantic SQL works](https://cube.dev/blog/how-semantic-sql-works) | How queries against metrics are rewritten into real SQL |

## 3. Text-to-SQL research (Path 2)

| Type | Resource | Why read it |
|---|---|---|
| Paper | [Next-Generation Database Interfaces: A Survey of LLM-based Text-to-SQL (arXiv 2406.08426)](https://arxiv.org/abs/2406.08426) | The best single overview of methods, schema linking and benchmarks |
| Paper | [A Survey on Employing Large Language Models for Text-to-SQL Tasks (arXiv 2407.15186)](https://arxiv.org/abs/2407.15186) | Prompting vs. fine-tuning approaches |
| Paper | [DIN-SQL: Decomposed In-Context Learning of Text-to-SQL with Self-Correction (arXiv 2304.11015)](https://arxiv.org/abs/2304.11015) | Schema linking + self-correction, the idea behind our validator retry loop |
| Paper | [Text-to-SQL for Enterprise Data Analytics, LinkedIn (arXiv 2507.14372)](https://arxiv.org/abs/2507.14372) | A production system that builds a knowledge graph over schemas, docs and query logs, very close to our Path 2 |
| Benchmark | [BIRD-SQL](https://bird-bench.github.io/) | Large, realistic text-to-SQL benchmark with dirty values and external knowledge |
| Benchmark | [Spider 2.0](https://spider2-sql.github.io/) | Enterprise-scale workflows, showing how far plain text-to-SQL still is from production |

## 4. Graph RAG (schema graph for Path 2)

| Type | Resource | Why read it |
|---|---|---|
| Paper | [From Local to Global: A Graph RAG Approach to Query-Focused Summarization (Microsoft, arXiv 2404.16130)](https://arxiv.org/abs/2404.16130) | The original GraphRAG paper. It covers document graphs, while we apply the same "retrieve a sub-graph" idea to the database schema |
| Blog | [Microsoft Research: GraphRAG now on GitHub](https://www.microsoft.com/en-us/research/blog/graphrag-new-tool-for-complex-data-discovery-now-on-github/) | Short explainer of GraphRAG |
| Code | [microsoft/graphrag (GitHub)](https://github.com/microsoft/graphrag) | Reference implementation |
| Docs | [NetworkX shortest paths](https://networkx.org/documentation/stable/reference/algorithms/shortest_paths.html) | What `graph.py` uses to find the join path between tables |

## 5. SQL safety and guardrails

| Type | Resource | Why read it |
|---|---|---|
| Code | [sqlglot (GitHub)](https://github.com/tobymao/sqlglot) | SQL parser used by `validator.py` to check the SQL tree (SELECT only, TOP, date filter, tables) instead of using text search |
| Guide | [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/) | Prompt injection, insecure output handling: the threats behind the input/output guardrails |
| Docs | [Azure OpenAI structured outputs](https://learn.microsoft.com/en-us/azure/ai-foundry/openai/how-to/structured-outputs) | JSON-schema output used by the form filler and router Check 3 |

## 6. Azure building blocks

| Area | Resource |
|---|---|
| Synapse | [Partitioning tables in dedicated SQL pool](https://learn.microsoft.com/en-us/azure/synapse-analytics/sql-data-warehouse/sql-data-warehouse-tables-partition) |
| Synapse | [Distributed tables design guidance (hash distribution)](https://learn.microsoft.com/en-us/azure/synapse-analytics/sql-data-warehouse/sql-data-warehouse-tables-distribute) |
| Synapse | [Memory and concurrency limits (why Synapse is kept for Path 2)](https://learn.microsoft.com/en-us/azure/synapse-analytics/sql-data-warehouse/memory-concurrency-limits) |
| Synapse | [Best practices for dedicated SQL pools](https://learn.microsoft.com/en-us/azure/synapse-analytics/sql/best-practices-dedicated-sql-pool) |
| Synapse | [Load data with COPY INTO](https://learn.microsoft.com/en-us/sql/t-sql/statements/copy-into-transact-sql) |
| SQL DB / Synapse | [Row-level security](https://learn.microsoft.com/en-us/sql/relational-databases/security/row-level-security) |
| Columnstore | [Columnstore indexes overview](https://learn.microsoft.com/en-us/sql/relational-databases/indexes/columnstore-indexes-overview) |
| AI Search | [Hybrid search (keyword + vector)](https://learn.microsoft.com/en-us/azure/search/hybrid-search-overview) |
| Foundry | [Azure OpenAI embeddings](https://learn.microsoft.com/en-us/azure/ai-foundry/openai/how-to/embeddings) |
| Redis | [Azure Managed Redis overview](https://learn.microsoft.com/en-us/azure/redis/overview) |
| Security | [Managed identities for Azure resources](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview) |
| Security | [Add app roles to an Entra application](https://learn.microsoft.com/en-us/entra/identity-platform/howto-add-app-roles-in-apps) |
| Jobs | [Azure Container Apps jobs](https://learn.microsoft.com/en-us/azure/container-apps/jobs) |
| Observability | [Azure Monitor OpenTelemetry for Python](https://learn.microsoft.com/en-us/azure/azure-monitor/app/opentelemetry-enable?tabs=python) |
| IaC | [Bicep documentation](https://learn.microsoft.com/en-us/azure/azure-resource-manager/bicep/overview) |

## 7. Videos

| Video | Why watch it |
|---|---|
| [dbt Semantic Layer and MetricFlow Architecture](https://www.youtube.com/watch?v=P4wZQcygTbw) | How metrics are defined once and compiled to consistent SQL for apps and AI |
| [The new-look dbt Semantic Layer, powered by MetricFlow (Coalesce 2023)](https://www.youtube.com/watch?v=2Qo5_CIsSH4) | Deep dive on the metric engine |
| [Hands-on: the dbt Semantic Layer](https://www.youtube.com/watch?v=_nM0kp0EMdE) | Practical build of metrics, dimensions and entities |
| [Bilt's conversational data layer: connecting data to LLMs with dbt (Coalesce 2025)](https://www.youtube.com/watch?v=NsVrp8o0Pzw) | A real company putting an LLM in front of a semantic layer, very close to this project |
| [How to make sure your dbt Semantic Layer metrics are actually right](https://www.youtube.com/watch?v=KiIIUjEO7q8) | Validating metric numbers, the same concern as our golden set and MIS reconciliation |
| [The semantic layer is dead. Long live the semantic layer!](https://www.youtube.com/watch?v=DcaIBzQlrJk) | Where semantic layers are heading in the AI era |
| [AI Engineer World's Fair 2025: Data readiness is a myth, reliable AI with an agentic semantic layer](https://ai.engineer/talks/1nOTQsfe1RU-data-readiness-is-myth-reliable-ai-agentic) | Ambiguous schemas, user corrections, versioned business context |

## How each resource maps to the architecture

| Architecture step | Read |
|---|---|
| Stage 1: partitioning, summaries | Section 6 (Synapse, columnstore) |
| Semantic layer YAML | Sections 1, 2 |
| Router (synonyms, AI Search, small LLM) | Section 6 (hybrid search, embeddings), section 5 (structured outputs) |
| Path 1: form → SQL builder | Section 2 (MetricFlow, Cube) |
| Path 2: graph → LLM SQL → validator | Sections 3, 4, 5 |
| Guardrails and security | Section 5, section 6 (RLS, managed identity, app roles) |
| Evaluation | Section 3 benchmarks (BIRD, Spider 2.0), section 7 (metric validation video) |
