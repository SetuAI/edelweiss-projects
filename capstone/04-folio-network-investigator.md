# Project 4: Folio Network Investigator (Graph RAG for Anti-Money Laundering)

**Level:** Advanced
**Main concepts:** graph algorithms + LLM reasoning, Graph RAG, explainable investigations, regulated report drafting with human approval

---

## 1. The story

Mutual funds must watch for **money laundering**: using fund investments to move or hide illegal money. Under India's anti-money-laundering law (PMLA), suspicious cases must be reported as a **Suspicious Transaction Report (STR)** to the Financial Intelligence Unit (FIU-IND).

Money laundering is hard to see one transaction at a time. It shows up as **connections**:

- 15 different investors (different PANs) all redeeming into the same bank account
- several folios sharing the same phone number or address
- money invested and fully redeemed within days, again and again (round-tripping)
- many investments just below reporting thresholds (structuring)

The question:

> "Show me suspicious networks of investors this month, explain why each is suspicious, and draft the report for the ones that need reporting."

---

## 2. What you are expected to deliver

| # | Deliverable | What "done" looks like |
|---|---|---|
| 1 | Synthetic data | ~5,000 investors, folios, bank accounts, contacts, transactions, with planted networks |
| 2 | Answer key | Members of each planted cluster, pattern type, and the family cluster marked innocent |
| 3 | Entity graph | Loaded into Neo4j (or NetworkX), with entity resolution |
| 4 | Detection layer | Community detection, shared-attribute and velocity rules, all in code |
| 5 | Investigation agent | Explains each candidate cluster, checks innocent explanations, rates risk |
| 6 | STR drafting agent | Fixed-structure draft, every claim linked to a transaction or edge, human approval required |
| 7 | Graph UI | Cluster view with suspicious links highlighted |
| 8 | Evaluation | Precision and recall against the answer key; family cluster explained |

---

## 3. Domain primer

- **Folio:** an investor's account number with a fund house. One person can have many folios; one folio can have joint holders.
- **PAN:** India's tax ID. Different PANs normally mean different people.
- **Mule:** a person whose identity/account is used to move someone else's money.
- **Round-tripping:** money goes in and comes back out quickly, to make it look legitimate.
- **Structuring:** splitting amounts to stay below a threshold that would trigger scrutiny. Use a configurable synthetic threshold in your project (e.g. ₹50,000) instead of hard-coding a real one.
- **Liquid fund:** a very low-risk debt fund that can be redeemed quickly, which is why it is attractive for round-tripping.
- **STR:** a report with a fixed structure: who, what transactions, why it's suspicious, supporting facts. A human compliance officer (the Principal Officer) decides whether to file. **Your system only drafts.**

---

## 4. The synthetic data

### Tables (PostgreSQL)

| Table | Key columns |
|---|---|
| `investors` | investor_id, name, pan, dob, occupation, income_band |
| `folios` | folio_id, primary_investor_id, joint_holder_ids, distributor_id, opened_on |
| `bank_accounts` | account_id, ifsc, holder_name |
| `contacts` | investor_id, phone, email, address |
| `folio_bank_links` | folio_id, account_id, registered_on |
| `transactions` | txn_id, folio_id, date, type (purchase/redemption), scheme_id, amount, bank_account_id |

### What gets planted

| # | Pattern | How to plant it |
|---|---|---|
| 1 | **Mule network** | 12 investors, different names and PANs, redemptions going to 2 bank accounts; folios opened within weeks of each other through one distributor |
| 2 | **Round-tripping** | 5 linked folios (shared phone/email) invest in a liquid fund and redeem within 3 days, repeatedly |
| 3 | **Structuring** | Many purchases just under the synthetic threshold, spread across family members, same days |
| 4 | **Innocent family** | A family of 6 sharing one address and phone, same surname, joint holdings, normal long-term SIP behaviour. **Must not be flagged** just for sharing details |

Add realistic noise: typos in names and addresses (so entity resolution matters), people who share an office address, and a few legitimate high-value investors.

---

## 5. Architecture

```
PostgreSQL ──► Entity resolution ──► Neo4j entity graph
                                        │
                     Detection (code): communities, shared attributes, velocity rules
                                        │  candidate clusters
                     Investigation Agent (LangGraph)
                       ├─ pull subgraph + transactions (Graph RAG)
                       ├─ check innocent explanations
                       └─ risk rating
                                        │  high risk
                     STR Drafting Agent ──► interrupt: human approval ──► draft stored
                                        │
                     Graph UI (suspicious edges highlighted), audit log
```

### Component 1: Entity graph and entity resolution

**What is it?** Nodes: `Investor`, `Folio`, `PAN`, `BankAccount`, `Phone`, `Address`, `Distributor`, `Transaction`. Edges: `OWNS`, `JOINT_HOLDER_OF`, `REDEEMS_TO`, `HAS_PHONE`, `LIVES_AT`, `SOLD_BY`.

**Why entity resolution?** "Flat 4B, MG Road" and "4-B M.G. Rd" are the same address. Without normalising them, links are missed.

**How it works:** normalise addresses/phones in code (lowercase, strip punctuation, standard abbreviations), then fuzzy match (e.g. rapidfuzz) above a threshold; record match confidence on the edge.

### Component 2: Detection layer (code, not LLM)

**What is it?** Graph algorithms and rules that produce **candidate clusters**.

- **Community detection** (Louvain or Leiden in Neo4j GDS / NetworkX): groups of tightly connected investors.
- **Shared-attribute detection:** many distinct PANs linked to one bank account, phone or address.
- **Velocity rules:** money in and out within N days, repeated.
- **Structuring rule:** many amounts in a band just below the threshold within a short window.

Each candidate gets the list of triggered rules and their values.

**Why code?** Graph algorithms find candidates reliably and repeatably; the LLM explains them. Engineers learn which job belongs to which tool.

**Tool options:** **Option A:** Neo4j + Graph Data Science. **Option B:** NetworkX (simpler, in-memory, fine at this scale).
**Recommendation:** Neo4j if you want the graph UI and Cypher; NetworkX for a faster start.

### Component 3: Investigation Agent (Graph RAG)

**What is it?** For each candidate cluster, a LangGraph agent that:

1. **Retrieves a subgraph** (Graph RAG: retrieval is a subgraph, not text chunks): the cluster's nodes, edges and transactions, serialised compactly with IDs.
2. **Explains** in plain language why it's suspicious, citing specific edges and transaction IDs.
3. **Checks innocent explanations:** same surname and address, joint holders, family relationships, long holding periods, SIP-like regular amounts. These checks are tools that return facts; the agent weighs them.
4. **Rates risk:** Low / Medium / High, with the reasons. Use a rubric in code (e.g. points per triggered rule, minus points for innocent factors), and let the agent explain, not invent, the rating.

### Component 4: STR Drafting Agent

**What is it?** For High-risk clusters, drafts the report narrative in a fixed structure: subjects, accounts, transaction summary table, grounds for suspicion, supporting evidence list.

**Rules:**

- Every claim links to a `txn_id` or edge ID; a checker rejects drafts with unlinked claims.
- LangGraph **interrupt** before anything is marked "ready": a compliance officer approves, edits or rejects.
- It is **never sent automatically**.

### Component 5: Graph UI

**What is it?** A view of each cluster with suspicious edges highlighted (e.g. many PANs → one account in red).

**Tool options:** Neo4j Bloom-style view; a React graph library (Cytoscape.js, react-force-graph); or Streamlit with pyvis/streamlit-agraph for speed.

**Recommendation:** Streamlit + pyvis for the POC.

### Component 6: PII and audit

Presidio masks names and PANs in anything shown to the LLM and in logs (use stable pseudonyms like `INV_0042` so the agent can still reason about identity). Every decision and draft version is written to an append-only audit table.

---

## 6. Walkthrough: the innocent family

1. Detection: 6 investors share one phone and address → candidate cluster.
2. Subgraph: same surname, two joint folios, monthly SIPs for 3+ years, redemptions to their own registered accounts.
3. Innocent checks: family surname ✔, joint holders ✔, long holding ✔, no velocity rule ✔.
4. Risk: **Low.** Explanation: "Shared contact details are explained by a family household; transaction behaviour is long-term and regular." No STR drafted.

---

## 7. Evaluation

| Criterion | Target |
|---|---|
| Planted laundering patterns | All 3 found |
| Family cluster | Correctly explained as innocent |
| Draft grounding | Every claim links to a transaction or edge |
| Precision and recall | Reported per pattern against the answer key (cluster membership) |
| Human approval | No draft reaches "ready" without approval (tested) |
| Entity resolution | Report matching accuracy on the planted typos |

---

## 8. Milestones (suggested 5 weeks)

1. Data generator with noise, answer key.
2. Entity resolution and graph load; explore in Neo4j Browser.
3. Detection rules and community detection; measure candidate recall.
4. Investigation agent + innocent checks + risk rubric.
5. STR drafting with interrupt, graph UI, evaluation, demo.

---

## 9. Common mistakes

- Asking the LLM to "find suspicious patterns" in raw data instead of running algorithms.
- Flagging every shared address (fails the family case).
- Skipping entity resolution, so the mule network looks like 12 unrelated people.
- Drafts that make claims without transaction references.
- Auto-filing: the system must only draft.

## 10. Stretch goals

- Temporal graph: how the network grew over time.
- Link prediction: which new folio is likely to join a known network.
- Cross-month memory of previously reviewed clusters.
- Officer feedback loop to tune rule thresholds.

---

## Stack summary

| Layer | Recommended | Alternatives |
|---|---|---|
| Graph | Neo4j + Graph Data Science | NetworkX |
| Data | PostgreSQL | DuckDB |
| Entity resolution | rapidfuzz + custom normalisation | Splink |
| Orchestration | LangGraph (with interrupt) | — |
| PII | Presidio | — |
| Graph UI | Streamlit + pyvis | React + Cytoscape.js, Neo4j Bloom |
| Tracing | Langfuse | Arize Phoenix |
