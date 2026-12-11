# Pre-reads: Multi-Department SLM Platform

Learning resources for every part of the platform, arranged in the same order as the components in [project.md](project.md).

**Contents**

- [Foundations (watch these first)](#foundations-watch-these-first)
- [Layer 1: Entry](#layer-1-entry)
- [Layer 2: Orchestrator](#layer-2-orchestrator)
- [Layer 3: Knowledge (RAG)](#layer-3-knowledge-rag)
- [Layer 4: Model Serving](#layer-4-model-serving)
- [Layer 5: Tools (MCP)](#layer-5-tools-mcp)
- [Layer 6: Exit](#layer-6-exit)
- [Platform Services](#platform-services)
- [A suggested reading order](#a-suggested-reading-order)

---

## Foundations (watch these first)

**Videos**

- [Andrej Karpathy, Intro to Large Language Models](https://www.youtube.com/watch?v=zjkBMFhNj_g) (1 hour)
- [Andrej Karpathy, Deep Dive into LLMs like ChatGPT](https://www.youtube.com/watch?v=7xTGNNLPyMI)

**Blogs**

- [Anthropic, Building Effective Agents](https://www.anthropic.com/research/building-effective-agents): covers routing, parallel agents and orchestrator patterns, which map directly to Components 5 and 7
- [Eugene Yan, Patterns for Building LLM-based Systems and Products](https://eugeneyan.com/writing/llm-patterns/)

---

## Layer 1: Entry

### Component 1: Chat Screen

- **Framework:** [Open WebUI](https://github.com/open-webui/open-webui)
- **Docs:** [Open WebUI documentation](https://docs.openwebui.com)
- **Framework (for the POC):** [Streamlit chat elements](https://docs.streamlit.io/develop/api-reference/chat)

### Component 2: API Gateway

- **Framework:** [NGINX](https://nginx.org)
- **Docs:** [NGINX rate limiting module](https://nginx.org/en/docs/http/ngx_http_limit_req_module.html)
- **Framework:** [Kong Gateway](https://github.com/Kong/kong)
- **Docs:** [Kong developer docs](https://developer.konghq.com)

### Component 3: Login (Identity)

- **Framework:** [Keycloak](https://www.keycloak.org) ([code](https://github.com/keycloak/keycloak))
- **Docs:** [Microsoft Entra ID identity platform](https://learn.microsoft.com/en-us/entra/identity-platform/)
- **Blog (how SSO login works):** [OpenID Connect explained](https://openid.net/developers/how-connect-works/)
- **Blog (what is inside a token):** [JWT introduction](https://jwt.io/introduction)

### Component 4: Input Guardrails

**Frameworks**

- [Microsoft Presidio](https://github.com/microsoft/presidio) (personal data detection) ([docs](https://microsoft.github.io/presidio/))
- [Llama Prompt Guard 2](https://huggingface.co/meta-llama/Llama-Prompt-Guard-2-86M) (injection detection model)
- [LLM Guard](https://github.com/protectai/llm-guard)
- [NVIDIA NeMo Guardrails](https://github.com/NVIDIA/NeMo-Guardrails)

**Blogs**

- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/): the standard list of LLM security risks
- [Simon Willison's prompt injection series](https://simonwillison.net/series/prompt-injection/): the clearest writing on this topic

**Paper**

- [Not what you've signed up for](https://arxiv.org/abs/2302.12173): the original paper on indirect prompt injection

**Video course**

- [DeepLearning.AI, Safe and Reliable AI via Guardrails](https://www.deeplearning.ai/short-courses/safe-and-reliable-ai-via-guardrails/)

---

## Layer 2: Orchestrator

### LangGraph (used across Components 5 to 9)

- **Framework:** [LangGraph](https://github.com/langchain-ai/langgraph)
- **Docs:** [LangGraph overview](https://docs.langchain.com/oss/python/langgraph/overview)
- **Video course:** [DeepLearning.AI, AI Agents in LangGraph](https://www.deeplearning.ai/short-courses/ai-agents-in-langgraph/)

### Component 5: Query Router

**Frameworks**

- [Aurelio semantic-router](https://github.com/aurelio-labs/semantic-router) ([docs](https://docs.aurelio.ai/semantic-router/get-started/introduction))
- [vLLM Semantic Router](https://github.com/vllm-project/semantic-router): for later, if multiple models are used
- [RouteLLM](https://github.com/lm-sys/RouteLLM): the cheap-vs-expensive model router, for comparison

**Blogs**

- [The New Stack, Semantic Router and Its Role in Designing Agentic Workflows](https://thenewstack.io/semantic-router-and-its-role-in-designing-agentic-workflows/)
- [Thoughtworks Technology Radar entry on Semantic Router](https://www.thoughtworks.com/radar/tools/semantic-router)

**Papers**

- [RouteLLM: Learning to Route LLMs with Preference Data](https://arxiv.org/abs/2406.18665)
- [When to Reason: Semantic Router for vLLM](https://arxiv.org/abs/2510.08731)

**Video**

- The routing lessons in the [RAG From Scratch playlist](https://www.youtube.com/playlist?list=PLfaIDFEXuae2LXbO1_PKyVJiQ23ZztA0x) (also listed under RAG foundations)

### Component 6: Department Registry

- **Framework:** [Pydantic](https://docs.pydantic.dev) (to validate the config file at startup)
- **Docs:** [YAML in Python (PyYAML)](https://pyyaml.org/wiki/PyYAMLDocumentation)

### Component 7: Planner

**Frameworks**

- [LangGraph Supervisor](https://github.com/langchain-ai/langgraph-supervisor-py): the ready-made option
- [A2A protocol](https://github.com/a2aproject/A2A): future option ([site](https://a2a-protocol.org))

**Blog**

- [Anthropic, Building Effective Agents](https://www.anthropic.com/research/building-effective-agents): the "Parallelization" and "Orchestrator-workers" sections

**Paper**

- [Least-to-Most Prompting](https://arxiv.org/abs/2205.10625): how models break a question into sub-questions

### Component 8: Fallback Handler

**Papers**

- [Know Your Limits: A Survey of Abstention in Large Language Models](https://arxiv.org/abs/2407.18418): when a model should say "I don't know"
- [Corrective RAG (CRAG)](https://arxiv.org/abs/2401.15884): falls back when retrieved documents are poor
- [Self-RAG](https://arxiv.org/abs/2310.11511): the model checks whether its retrieval and answer are good enough

### Component 9: Session Memory

**Frameworks**

- [LangGraph Redis checkpointer](https://github.com/redis-developer/langgraph-redis)
- [Redis](https://redis.io)
- [Mem0](https://github.com/mem0ai/mem0): long-term memory option
- [Zep](https://github.com/getzep/zep): long-term memory option

**Paper**

- [MemGPT](https://arxiv.org/abs/2310.08560): how LLM systems manage short-term and long-term memory

**Video course**

- [DeepLearning.AI, Long-Term Agentic Memory with LangGraph](https://www.deeplearning.ai/short-courses/long-term-agentic-memory-with-langgraph/)

---

## Layer 3: Knowledge (RAG)

### RAG foundations

- **Paper:** [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401): the original RAG paper
- **Video playlist:** [LangChain, RAG From Scratch](https://www.youtube.com/playlist?list=PLfaIDFEXuae2LXbO1_PKyVJiQ23ZztA0x): a 14-part series of short videos that starts from the basics and builds up the whole pipeline step by step
- **Code for the playlist:** [rag-from-scratch on GitHub](https://github.com/langchain-ai/rag-from-scratch)

### Component 10: Retrieval Service

**Blogs**

- [Anthropic, Contextual Retrieval](https://www.anthropic.com/news/contextual-retrieval): hybrid search, re-ranking, and adding context to chunks
- [Qdrant hybrid queries docs](https://qdrant.tech/documentation/concepts/hybrid-queries/)

**Papers**

- [Reciprocal Rank Fusion (Cormack et al., 2009)](https://plg.uwaterloo.ca/~gvcormac/cormacksigir09-rrf.pdf): the method for merging vector and keyword results
- [Lost in the Middle](https://arxiv.org/abs/2307.03172): why only a few good chunks should go into the prompt

**Video course**

- [DeepLearning.AI, Building and Evaluating Advanced RAG](https://www.deeplearning.ai/short-courses/building-evaluating-advanced-rag/)

### Component 11: Vector Database

**Frameworks**

- [Qdrant](https://github.com/qdrant/qdrant) ([docs](https://qdrant.tech/documentation/))
- [pgvector](https://github.com/pgvector/pgvector)

**Docs**

- [Qdrant filtering](https://qdrant.tech/documentation/concepts/filtering/): how metadata filters such as allowed roles work

### Component 12: Ingestion Pipeline

**Frameworks**

- [Docling](https://github.com/docling-project/docling): parsing PDFs and tables
- [Unstructured](https://github.com/Unstructured-IO/unstructured)
- [Apache Airflow](https://airflow.apache.org)
- [Prefect](https://github.com/PrefectHQ/prefect)

**Blog**

- [Pinecone, Chunking Strategies for LLM Applications](https://www.pinecone.io/learn/chunking-strategies/)

**Paper**

- [Docling Technical Report](https://arxiv.org/abs/2408.09869)

### Component 13: Enterprise Data Sources

**Docs**

- [Microsoft Graph API for SharePoint files](https://learn.microsoft.com/en-us/graph/api/resources/sharepoint)
- [SEBI circulars](https://www.sebi.gov.in/sebiweb/home/HomeAction.do?doListing=yes&sid=1&ssid=7&smid=0): public source for the circular library

---

## Layer 4: Model Serving

### Component 14: vLLM Server

**Frameworks**

- [vLLM](https://github.com/vllm-project/vllm) ([docs](https://docs.vllm.ai))
- [SGLang](https://github.com/sgl-project/sglang): alternative
- [LiteLLM proxy](https://github.com/BerriAI/litellm): usage tracking per department
- [LLM Compressor](https://github.com/vllm-project/llm-compressor): to create FP8 and AWQ versions of a model for vLLM

**Papers**

- [PagedAttention](https://arxiv.org/abs/2309.06180): the vLLM paper
- [SGLang](https://arxiv.org/abs/2312.07104): introduces RadixAttention for prefix caching
- [AWQ](https://arxiv.org/abs/2306.00978): 4-bit quantization
- [GPTQ](https://arxiv.org/abs/2210.17323)

**Video**

- [vLLM and PagedAttention talk (MLSys Seminar)](https://www.youtube.com/watch?v=Oq2SN7uutbQ): university course slides on the vLLM paper cite it as a source

**Video courses**

- [DeepLearning.AI, Efficiently Serving LLMs](https://www.deeplearning.ai/short-courses/efficiently-serving-llms/): batching, KV cache, serving many LoRA adapters
- [DeepLearning.AI, Quantization Fundamentals with Hugging Face](https://www.deeplearning.ai/short-courses/quantization-fundamentals-with-hugging-face/)

### Component 15: LoRA Adapters

**Frameworks**

- [Hugging Face PEFT](https://github.com/huggingface/peft)
- [Unsloth](https://github.com/unslothai/unsloth)

**Docs**

- [vLLM LoRA adapters](https://docs.vllm.ai/en/latest/features/lora.html)

**Papers**

- [LoRA: Low-Rank Adaptation of Large Language Models](https://arxiv.org/abs/2106.09685)
- [QLoRA](https://arxiv.org/abs/2305.14314): training LoRA on a quantized model
- [S-LoRA: Serving Thousands of Concurrent LoRA Adapters](https://arxiv.org/abs/2311.03285)

### Component 16: Embedding and Re-ranker Models

**Models**

- [bge-m3](https://huggingface.co/BAAI/bge-m3)
- [bge-reranker-v2-m3](https://huggingface.co/BAAI/bge-reranker-v2-m3)

**Framework**

- [Hugging Face Text Embeddings Inference (TEI)](https://github.com/huggingface/text-embeddings-inference)

**Leaderboard**

- [MTEB](https://huggingface.co/spaces/mteb/leaderboard): to compare embedding models

**Papers**

- [BGE M3-Embedding](https://arxiv.org/abs/2402.03216)
- [Sentence-BERT](https://arxiv.org/abs/1908.10084): the basic idea behind sentence embeddings

---

## Layer 5: Tools (MCP)

### Component 17: MCP Gateway

**Frameworks**

- [IBM ContextForge MCP Gateway](https://github.com/IBM/mcp-context-forge)
- [Docker MCP Gateway](https://github.com/docker/mcp-gateway)

**Spec**

- [Model Context Protocol official site](https://modelcontextprotocol.io)

**Blog**

- [Anthropic, Introducing the Model Context Protocol](https://www.anthropic.com/news/model-context-protocol)

### Component 18: MCP Servers

**Frameworks**

- [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk)
- [FastMCP](https://gofastmcp.com)

**Video course**

- [DeepLearning.AI, MCP: Build Rich-Context AI Apps with Anthropic](https://www.deeplearning.ai/short-courses/mcp-build-rich-context-ai-apps-with-anthropic/): you build a local MCP server with FastMCP that offers tools, resources and prompt templates, and test it in the MCP Inspector

---

## Layer 6: Exit

### Component 19: Output Guardrails

**Frameworks**

- LLM Guard output scanners, NeMo Guardrails output rails, and Presidio (links under [Component 4](#component-4-input-guardrails))

**Papers**

- [SelfCheckGPT](https://arxiv.org/abs/2303.08896): detecting hallucinated sentences
- [FActScore](https://arxiv.org/abs/2305.14251): checking an answer claim by claim

### Component 20: Answer to the User

**Docs**

- [vLLM structured outputs](https://docs.vllm.ai/en/latest/features/structured_outputs.html): for consistent citation formats
- [Open WebUI feedback and evaluation features](https://docs.openwebui.com)

---

## Platform Services

### Component 21: Audit Log

**Frameworks**

- [pgAudit](https://github.com/pgaudit/pgaudit): audit logging for PostgreSQL
- [MinIO](https://github.com/minio/minio): object storage with object lock

**Regulation**

- SEBI's Cybersecurity and Cyber Resilience Framework (CSCRF). SEBI issued it to regulated entities through circular SEBI/HO/ITD-1/ITD_CSC_EXT/P/CIR/2024/113, and it replaces SEBI's earlier cybersecurity guidelines for the securities market. The client's compliance team should map the audit log and security design against it.
  - [Summary from KPMG](https://kpmg.com/in/en/insights/2024/09/sebi-cscrf-our-point-of-view.html)

### Component 22: Observability

**Frameworks**

- [Langfuse](https://github.com/langfuse/langfuse)
- [Arize Phoenix](https://github.com/Arize-ai/phoenix)
- [Prometheus](https://prometheus.io)
- [Grafana](https://grafana.com/oss/grafana/)

**Spec**

- [OpenTelemetry semantic conventions for Generative AI](https://opentelemetry.io/docs/specs/semconv/gen-ai/)

**Docs**

- [vLLM production metrics](https://docs.vllm.ai/en/latest/usage/metrics.html)

### Component 23: Evaluation and Feedback

**Frameworks**

- [RAGAS](https://github.com/explodinggradients/ragas)
- [DeepEval](https://github.com/confident-ai/deepeval)
- [promptfoo](https://github.com/promptfoo/promptfoo)

**Blogs**

- [Hamel Husain, Your AI Product Needs Evals](https://hamel.dev/blog/posts/evals/): the best practical guide to evaluation
- [Eugene Yan, Patterns for Building LLM-based Systems](https://eugeneyan.com/writing/llm-patterns/): the Evals section

**Papers**

- [RAGAS: Automated Evaluation of Retrieval Augmented Generation](https://arxiv.org/abs/2309.15217)
- [Judging LLM-as-a-Judge](https://arxiv.org/abs/2306.05685): using a model to grade answers

**Video courses**

- [DeepLearning.AI, Evaluating AI Agents](https://www.deeplearning.ai/short-courses/evaluating-ai-agents/)
- DeepLearning.AI, Building and Evaluating Advanced RAG (link under [Component 10](#component-10-retrieval-service))

### Component 24: Security

**Frameworks**

- [OpenBao](https://github.com/openbao/openbao): open-source secrets vault ([site](https://openbao.org))
- [HashiCorp Vault](https://developer.hashicorp.com/vault): source-available (Business Source License), not open source

**Blog**

- OWASP Top 10 for LLM Applications (link under [Component 4](#component-4-input-guardrails))

**Regulation**

- SEBI CSCRF (link under [Component 21](#component-21-audit-log))

---

## A suggested reading order

To learn this in a sensible order:

1. **Foundations:** Karpathy's intro video, then Anthropic's Building Effective Agents
2. **RAG:** the RAG From Scratch playlist, then Anthropic's Contextual Retrieval
3. **Orchestration:** the AI Agents in LangGraph course, then the semantic-router docs
4. **Serving:** the Efficiently Serving LLMs course, then the vLLM docs
5. **Tools:** the MCP course
6. **Quality and safety:** Hamel Husain's evals blog, then the OWASP LLM Top 10

> **Note:** most links are official project pages, docs or arXiv papers. A few doc page paths (inside the vLLM and LangGraph docs) move around between versions. If one doesn't open, go to the project's docs home and search for the topic.
