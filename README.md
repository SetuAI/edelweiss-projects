# Edelweiss Projects

AI engineering projects set in mutual fund operations, finance and compliance. Each folder has its own README with the architecture, documents and learning resources.

| Project | What it is | Start with |
|---|---|---|
| [SLM-project](SLM-project) | One shared small language model serving Finance, Compliance, HR and Sales, each with its own documents, rules and access control | [README](SLM-project/README.md) · [prereads](SLM-project/prereads.md) |
| [Semantic-Layer-on-DBs](Semantic-Layer-on-DBs) | Plain-English questions over 364M mutual fund records on Azure: a semantic layer for exact numbers, Graph RAG + validated text-to-SQL for unusual questions, with a router choosing the path | [README](Semantic-Layer-on-DBs/README.md) · [links](Semantic-Layer-on-DBs/links.md) |
| [capstone](capstone) | Five advanced capstone projects: NAV incident investigator, style drift detective, mis-selling surveillance, folio network investigator, AI investment committee | [README](capstone/README.md) |

## Suggested order

1. **SLM-project**: RAG, access control, guardrails and evaluation over documents.
2. **Semantic-Layer-on-DBs**: the same ideas applied to large structured data and SQL.
3. **capstone**: multi-agent projects that combine both.
