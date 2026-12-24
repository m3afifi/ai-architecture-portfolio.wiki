# Session 5 Mini Project: Service Deployment Architecture & Multi-Turn Context Engineering

> **Baseline:** Evolved directly from the **Session 4 Mini Project** (*Use Case #4: Internal Operations Assistant with Read-Only Tools*), keeping identical component names across logical and deployment views.

---
![alt](u
<img width="1635" height="973" alt="05_ai-architect_session05 drawio" src="https://github.com/user-attachments/assets/c8fe1cee-70ed-459f-9f5c-79f6c659a650" />
rl)

## 1. Service Deployment View (Summary)

> **Diagram Note:** Export your `draw.io` deployment diagram to PNG/SVG, upload it to the GitHub Wiki repo, and link it here:
> `![Session 5 Service Deployment Architecture](./session5-deployment-architecture.png)`

All services, data stores, and LLM endpoints run inside a **KSA In-Country Private VPC** (isolated private subnets; only the Edge/Backend layer accepts authenticated corporate/HTTPS ingress):

* **Core Deployable Services (Separated):**
  * **Ingestion Service (Offline Batch Worker):** Runs `Data Engineering ETL (Hash-on-Write PII)` → `Object Storage (Raw File Backup)` → `Chunking & Metadata (Semantic + doc_id)` on multi-worker CPU batch pools.
  * **Query (RAG) Service (Online API):** Runs `RAG Service (Query Parsing & Intent Gate)`, `Input Safeguard (Injection & PDPL Check)`, `Context & Query Rewriter`, `Cross-Encoder Reranker`, `LLM Generation (Guardrails + Read-Only Tools)`, `Output Safeguard (PII Redaction & Grounding)`, `Static Cached Response`, `Rule-Based Outage Fallback`, and `Read-Only Tool Adapters`.
  * **Embedding Service (Shared Encoder Model):** Extracted as an independent shared service so **both** the Ingestion Worker and Query (RAG) Service invoke the exact same encoder model version.
* **Data Stores:**
  * **Object Storage (Raw File Backup):** S3-compatible KSA bucket retaining original source PDFs for future re-chunking/re-indexing.
  * **Vector DB (Qdrant):** Stores chunk embeddings tagged with `doc_id` for synchronized updates/deletions and Top-K retrieval.
  * **Relational SQL Chatbot DB (PostgreSQL):** *(New in Session 5)* Persists multi-turn conversation history keyed by `conversation_id` (plus `session_id` isolation so concurrent tabs never overwrite state), turn index, role, and summary checkpoints.
* **LLM & Availability Layer:**
  * **Internal LLM Gateway (Provider Adapters & Health Checks):** Abstracts vendor/model SDKs behind unified adapters with active health probing and automated failover between in-country **Primary LLM Endpoint (KSA-A / vLLM, 8-bit)** and **Secondary Failover Endpoint (KSA-B / Qwen warm standby)**. *(Note: In PDPL-restricted deployments both endpoints remain in-country; the same adapter pattern handles external provider failover such as Groq → Qwen wherever residency rules permit.)*
  * **Rule-Based Outage Fallback:** Token-free deterministic error path activated when `Vector DB (Qdrant)` fails health checks, keeping non-RAG queries and read-only tool calls operational.

---

## 2. Four-Perspective Architectural Review

* **1. Security (Cross-Functional & PDPL):**
  * **Upstream Hash-on-Write vs. Runtime Regex:** Partner with Data Engineering so sensitive customer PII (national IDs, phone numbers, emails) is **hashed/tokenized on-write** in the ETL pipeline *before* entering `Object Storage` or `Vector DB (Qdrant)`—closing gaps that fragile runtime regex masking can miss.
  * **Defense-in-Depth & Sovereignty:** Keep bidirectional `Input/Output Safeguards` for prompt-injection defense and secondary PII redaction, enforce strictly **Read-Only Tool Adapters** (`get_order_status`, `get_customer_tier`) with human escalation for write actions, and isolate all services, DBs, and LLM clusters inside **KSA in-country private subnets** (zero public DB exposure).

* **2. Performance (Service Split & GPU VRAM Budgeting):**
  * **Why Split Ingestion / Query / Embedding:** Bulk document ingestion creates bursty CPU/RAM spikes; isolating it protects the live Query SLA (**2.5–3.5s P95**, first streamed token under 1.2s for 50–80 concurrent agents). Extracting the **Shared Embedding Service** eliminates duplicate encoder memory across containers and lets batch CPU workers scale independently from low-latency online embedding calls.
  * **GPU VRAM Sizing (Static + Dynamic KV-Cache):** Never size GPUs solely on model weights. For example, serving a pre-quantized **8-bit 14B LLM** requires:
    * **Static Weights:** ~15 GB VRAM
    * **Dynamic Per-Query KV-Cache:** Budgeted across peak concurrent multi-turn sessions × max context length (e.g., 4K–8K tokens including Top-K retrieved chunks and system guardrails) — allocating ~12–16 GB+ dynamically
    * **CUDA / Activation Headroom:** ~15% safety buffer
    * **Result:** Target **40–48 GB VRAM** (e.g., L40S/A100 or sharded L4 GPUs) rather than squeezing into a single 24 GB card that OOM-crashes under concurrent RAG traffic.

* **3. Availability (Vector DB & LLM Failover):**
  * **Vector DB (`Qdrant`) Outage:** A circuit breaker trips on retrieval timeouts/errors and triggers the **token-free Rule-Based Outage Fallback** (*"Policy search is temporarily unavailable; please retry or contact Policy Compliance"*). Non-RAG traffic—small talk cache and deterministic `Read-Only Tool` lookups—continues serving unaffected.
  * **LLM Provider Outage:** Active health checks (`/health` probes + rolling error-rate/timeout alerts, e.g., 3 consecutive failures or >50% 5xx/timeouts in 15s) inside the **Internal LLM Gateway** trigger automatic failover to the warm-standby secondary cluster hosting the compatible model version, with PostgreSQL and Object Storage retaining full durability.

* **4. Evolution (Reuse & Future Swapability):**
  * **Shared Embedding Service:** Versioned HTTP/gRPC contract allows future AI apps (e.g., ticket routing, semantic FAQ search) to reuse the same encoder without model duplication or vector-space mismatch. Supports **zero-downtime upgrades** via offline Blue-Green Qdrant collections and atomic alias switching.
  * **LLM Gateway Adapter Pattern:** Decouples business logic inside the Query Service from vendor SDKs—swapping providers, upgrading model weights, or adding hybrid sparse/GraphRAG retrieval requires configuration/adapter updates rather than rewriting core code.

---

## 3. Multi-Turn Context Engineering Flow

* **Chat History Strategy — Hybrid (Sliding Window + Threshold-Based Compaction):**
  * **Storage:** Persisted turn-by-turn in **PostgreSQL** keyed by `conversation_id` (with `session_id` separation for concurrent channels).
  * **Concrete Threshold:** Keep the **last 6 turns verbatim** in the prompt window; once a thread exceeds **10 total turns** (or ~2,000 history tokens), run an asynchronous compaction job to summarize turns `1 .. (N - 6)` into a rolling structured checkpoint (active order ID, customer tier, policy context, constraints).
  * **Justification:** Short conversations (1–6 turns) incur **zero** extra summarization tokens, latency, or nuance distortion. Long troubleshooting threads (20–40 turns) stay strictly inside context and KV-Cache budgets without losing critical earlier constraints.

* **Query Rewriting & Conflict Handling:**
  * **Standalone Synthesis & Decomposition:** Raw multi-turn transcripts are **never** passed directly to the `Embedding Service`. Instead, the `Context & Query Rewriter`:
    1. *Synthesizes a standalone query* by merging attributes across turns (e.g., Turn 1: *"damaged laptop"* + Turn 2: *"bought 18 days ago"* → *"return and warranty policy for damaged laptop purchased 18 days ago"*).
    2. *Decomposes compound queries* (e.g., *"What is the refund policy and where is order #4582?"*) into parallel paths: policy sub-query → `Qdrant`, and order check → deterministic `get_order_status` API tool.
  * **Conflicting Turns & Topic Shifts:** When a user shifts topics mid-thread or contradicts an earlier entity (e.g., switching from domestic return to international shipping), the pipeline applies **Cross-Encoder Reranking** strictly against the latest rewritten query to strip stale chunks, and triggers an **explicit clarification prompt** (*"Are you referring to domestic order #1024 or international shipment #2091?"*) whenever conflict detection flags ambiguity or reranker confidence drops below threshold.

---

## 4. Bonus: Day-1 vs. Scale-Up Check (Avoiding Over-Engineering)

| Intentionally Deferred Component | Day-1 Lean Alternative | Exact Scale-Up / Business Trigger |
| :--- | :--- | :--- |
| **1. Standalone Multi-Adapter LLM Gateway (with cross-region active failover)** | Keep a **thin provider client wrapper** inside the Query Service pointing to a single KSA private-cloud endpoint. | Promote to a dedicated LLM Gateway when uptime SLA tightens from **99.5% to 99.9%+**, a second AI application consumes LLMs, or multi-vendor routing/cost-splitting is mandated. |
| **2. Multi-Node Qdrant Cluster & Durable Workflow Engine (Temporal)** | Run a **single Qdrant node** (plus backups) and scheduled CPU batch workers for routine digital PDF updates. | Scale to **sharded Qdrant replicas** past ~1M+ vectors or >150 ms P95 search latency; adopt **Temporal** when adding multi-hour scanned Arabic contract pipelines prone to mid-run stalls. |