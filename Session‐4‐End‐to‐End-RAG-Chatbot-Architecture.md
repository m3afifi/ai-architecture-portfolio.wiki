# Session 4 Mini Project: End-to-End RAG Chatbot Architecture

## 1. Enterprise RAG Use Case: Internal Operations Assistant (with Tools)
An internal enterprise AI assistant built for customer support and operations agents. It answers policy, HR, and refund inquiries from frequently updated internal manuals while integrating with **read-only internal customer/order lookup tools**, operating under strict **Saudi PDPL** data protection and unauthorized-action constraints.

---

## 2. Architecture Diagram (Two Separated Paths)
<img width="1162" height="662" alt="04_ai-architect_session04 drawio" src="https://github.com/user-attachments/assets/d6e239b8-39c6-4664-b3df-7694f63f2b51" />



* **Path A — Offline Ingestion Flow:**
  `Policy Sources (Digital PDFs)` $\rightarrow$ `Object Storage (Raw Backup)` $\rightarrow$ `Semantic Chunking & Metadata Tagging (doc_id)` $\rightarrow$ `Embedding Service (Shared Encoder)` $\rightarrow$ `Vector DB (Qdrant)`
* **Path B — Online Inference Flow:**
  `Web App` $\rightarrow$ `Backend Service` $\rightarrow$ `RAG Service (Query Parsing & Intent Gate)` $\rightarrow$ `Input Safeguard (Injection & PDPL Check)` $\rightarrow$ `Query Embedding (Identical Model)` $\rightarrow$ `Vector DB (Top-K Retrieval)` $\rightarrow$ `Cross-Encoder Reranker` $\rightarrow$ `LLM Generation (Admin Guardrails + Read-Only Tools)` $\rightarrow$ `Output Safeguard (PII Redaction & Grounding)` $\rightarrow$ `Response`
  * *Short-Circuit Branch:* Small talk / off-topic queries bypass Vector DB and LLM calls via `Static Cached Responses`.

---

## 3. Architectural Trade-Off Decisions

| Decision Area | Options Compared | Chosen Strategy & Justification |
| :--- | :--- | :--- |
| **1. Parsing, Chunking & Sync Strategy** | Fixed 500-char windows (no source retention) **vs.** Semantic/paragraph chunking + Object Storage + `document_id` metadata tags | **Semantic Chunking + Metadata Sync + Object Storage:** Preserves complete policy clauses for higher **accuracy**. Storing raw PDFs enables future re-indexing, while `document_id` tags allow instant synchronized deletions/updates when policies change—preventing stale answers. |
| **2. Embedding Compute & Retrieval Design** | Single-CPU embedding + raw Top-3 retrieval **vs.** Multi-worker parallel CPU batching + identical encoder + Top-15 retrieval with Cross-Encoder reranking | **Parallel CPU Workers + Top-K Reranking:** Scales ingestion throughput across spare multi-core CPUs at low **cost** (no idle GPU needed). Enforcing the exact same embedding model prevents vector mismatch, while Top-15 + Cross-Encoder reranking maximizes retrieval **precision**. |
| **3. Cost Control & AI Harness (Guardrails)** | Unfiltered traffic to Vector DB/LLM + prompt-only safety rules **vs.** Upfront Intent Gate + Bidirectional Input/Output Safeguards + Read-Only Tools | **Intent Gate + Bidirectional Safeguards:** Short-circuiting greetings (~30% of traffic) cuts token **cost** and **latency**. Bidirectional Safeguards block prompt injections, mask customer PII for **Saudi PDPL compliance**, and enforce read-only tool boundaries. |

---

## 4. Feasibility & Over-Engineering Check

* **MVP Scope Check (Modular Monolith First):**
  * Launch the online query path (`Backend + RAG Service`) as a **modular monolith** to minimize network hops and operational overhead for an internal MVP.
  * **First Extraction:** Separate **Offline Batch Ingestion** into an isolated background worker first, as bulk parsing and embedding create CPU/RAM spikes that would otherwise degrade live query SLAs.
* **Pushback Check (Unrealistic Requirement):**
  * **Stakeholder Request:** *"Deliver sub-second (<1s) end-to-end responses while running full PDPL/PII safeguards and multi-document retrieval."*
  * **Architectural Pushback & Alternative:** Inline input/output safety checks, query embedding, reranking, and LLM generation cannot reliably finish under 1s without disabling compliance guardrails. We commit to a realistic **2.5–3.5s P95 SLA** paired with **token streaming** (first token visible in <1.2s) and cached intent routing for frequent queries.

---

## 5. Bonus: Admin Guardrail Configuration

```yaml
admin_guardrails:
  tone_and_persona:
    style: "Professional, concise, and objective internal operations assistant."
  grounding_policy:
    strict_document_only: true
    fallback_response: "I do not have verified information on this policy in the current knowledge base. Please escalate to Policy Compliance."
  forbidden_topics_and_privacy:
    block_categories:
      - "Legal advice outside company policy"
      - "Financial or investment advice"
      - "Unverified speculation"
    pdpl_enforcement: "Mask national IDs, phone numbers, and personal customer records in all inputs and generated outputs."
  tool_access_boundaries:
    allowed_tools:
      - "get_order_status (READ_ONLY)"
      - "get_customer_tier (READ_ONLY)"
    restricted_actions: "Strictly prohibit database writes, refund execution, or record deletions; escalate all write actions to human supervisors."
