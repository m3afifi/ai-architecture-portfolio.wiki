![Marketing AI Architecture](https://github.com/user-attachments/assets/b3d6d000-608a-43e7-93d8-89f26132ad7e)

# Architecture Governance Pack: Marketing Automation with AI & Agents

**System Scope:** End-to-End AI Marketing Automation & Personalization Platform (Homepage Personalization, Next Best Action [Abandoned Cart & Churn Prediction], Cold-Start Handling, and Agentic Campaign Generation).  
**Primary Business KPI:** Increase Customer Satisfaction (**CSAT**) from **60% to 80%** after Q1 (measured via star ratings + sentiment analysis on user feedback) and boost conversion take-rate.  
**Explicit Non-Goal:** Reducing product refund rates (out of scope for the marketing automation system).

---

## 1. Architecture Principles & Business Goal Alignment

| ID | Architecture Principle | Architectural Rule & Implementation | Linked Business Goal |
| :--- | :--- | :--- | :--- |
| **AP-01** | **Strict In-Country Data Residency (PDPL First)** | All customer PII, behavioral clickstreams, embeddings, and LLM inference payloads must remain within **Saudi Arabia (KSA)** both **at rest (on disk)** and **in transit (network/API)**. Disaster Recovery (DR) nodes must reside in secondary in-country zones (e.g., Riyadh to Dammam/Khobar). | **Regulatory Compliance & Risk Avoidance:** Avoid multi-hundred-thousand-dollar PDPL non-compliance fines and preserve enterprise customer trust. |
| **AP-02** | **Strict OLTP vs. OLAP/AI Workload Isolation** | Never run analytical queries, segmentation jobs, or ML training directly against the operational **E-Commerce DB**. Replicate operational changes asynchronously via **CDC (Change Data Capture) + Kafka** into the **Customer Data Platform (CDP)** and **Feature Store**. | **Revenue Protection & SLA Stability:** Guarantee **99.99% availability** and low checkout latency (`P95 < 500ms`) during peak seasonal traffic (e.g., Ramadan/holiday spikes from 50 to 100+ concurrent users/sec). |
| **AP-03** | **Pragmatic Right-Sizing ("CPU & Classical ML Before GPUs/LLMs")** | Use deterministic rules (Cold Start fixed offers) and CPU-based classical ML (**RFM, CLV, Random Forest** for domain-specific churn windows) before provisioning GPUs or calling LLMs. Reserve GPUs/LLMs strictly for **Two-Tower Embeddings** and **Agentic Campaign Generation**. | **Cost Efficiency & ROI:** Prevent runaway cloud OPEX (saving ~$24,000+/year per unnecessary GPU node) and ensure product token budgets scale linearly with conversion lift. |
| **AP-04** | **Behavioral Signals Over Static Demographics** | Personalization and Next Best Action (NBA) models must prioritize **implicit behavioral interactions** (clickstreams, dwell time, purchase history, open carts) over **explicit static registration fields** (which often suffer from shared family/spouse ID mismatches). | **Conversion Lift & CSAT Growth (60% -> 80%):** Eliminate irrelevant recommendations (e.g., sending women's perfume offers to male users registered under a spouse's national ID). |
| **AP-05** | **Defense-in-Depth & Observable AI Guardrails** | All external traffic must pass through an **API Gateway** (`HTTPS/TLS 1.3`, port `443`, `JWT` auth), while internal microservices reside behind a **VPN**. Every AI output must be traced in self-hosted **Langfuse** and validated by an independent **Guardrail / LLM-as-a-Judge** layer. | **Brand Safety & Auditability:** Prevent hallucinated discounts, prompt injections, or toxic campaign copy from reaching customers via WhatsApp or Mobile Push. |

---

## 2. Architecture Decision Records (ADRs)

### ADR-001: LLM Hosting & Inference Strategy for Agentic Marketing & Guardrails
* **Status:** Accepted
* **Context:** We need LLM capabilities to generate personalized marketing campaigns, rewrite search/recommendation queries, and run automated safety/quality evaluations (`LLM-as-a-Judge`). However, **AP-01 (Saudi PDPL)** strictly prohibits sending customer data outside KSA even in transit, and our engineering budget cannot justify idle on-premises GPU clusters during early rollout.
* **Options Considered:**
  1. **Global Frontier LLM APIs (OpenAI / Anthropic US/EU):** Highest zero-shot Arabic and agentic quality, zero infra maintenance.
  2. **Full On-Premises Self-Hosted LLMs (Local vLLM/TGI on Dedicated GPUs):** Complete physical isolation inside company data centers.
  3. **In-Country Hyperscaler Inference API (Groq KSA / GCP Dammam) + Multi-Vendor Fallback:** Managed LPU/GPU inference hosted physically inside Saudi Arabia (`gpt-oss-120b` / `llama-3.3-70b`), paired with local CPU/small-model fallbacks.
* **Trade-offs:**
  * *Option 1* violates Saudi PDPL because data transits outside KSA.
  * *Option 2* requires high upfront CAPEX/OPEX (~$24k+/year per GPU plus DevOps overhead) before proving campaign ROI.
  * *Option 3* satisfies PDPL data residency with low pay-per-token OPEX, though model selection is constrained to models hosted in-region (e.g., `Llama-70B` has strong Arabic fluency but weaker resistance to agentic tool-misuse, whereas `120B` excels at agentic planning/security).
* **Decision:** Adopt **Option 3 (In-Country Hyperscaler via Groq KSA / GCP Dammam)**. Use the **120B model** for Agentic Campaign orchestration and tool calling (where security and instruction-following are critical), and use a **separate model family (e.g., Llama-70B / Qwen)** for `LLM-as-a-Judge` so the model never grades its own outputs. Configure a secondary in-country endpoint as an automated failover to meet our 99.99% SLA.

### ADR-002: Vector Database Selection for Two-Tower Personalization Engine
* **Status:** Accepted
* **Context:** Our Recommendation Engine encodes users (profile + implicit clickstreams) and products into dense vectors via a **Two-Tower Retrieval model**, requiring fast Cosine/Semantic similarity search to fetch `Top-K` candidates before re-ranking.
* **Options Considered:**
  1. **PostgreSQL with `pgvector` Extension:** Store vectors inside existing relational database infrastructure.
  2. **Managed Cloud Vector Service:** Fully managed external SaaS vector database.
  3. **Self-Hosted Qdrant (or Milvus) on In-Country Kubernetes Cluster:** Dedicated open-source vector database deployed as stateful containers behind the corporate VPN.
* **Trade-offs:**
  * *Option 1 (`pgvector`)* reduces operational footprint initially, but mixing high-throughput vector similarity scans with transactional SQL queries degrades latency at scale and violates single-responsibility database boundaries.
  * *Option 2 (Managed SaaS)* introduces network latency, inflexible embedding coupling, and PDPL cross-border compliance risks.
  * *Option 3 (Self-Hosted Qdrant)* requires Kubernetes storage management by the Infra/DevOps team, but delivers superior production `P95` latency, native payload filtering, and 100% PDPL compliance.
* **Decision:** Adopt **Option 3 (Self-Hosted Qdrant on internal Kubernetes)**. Keep relational operational data in PostgreSQL, analytical histories in the CDP, and high-dimensional user/product embeddings strictly in Qdrant.

### ADR-003: Data & Recommendation Processing Paradigm (Real-Time vs. Batch)
* **Status:** Accepted
* **Context:** The Marketing Automation platform serves diverse workloads: Homepage/Checkout "Bought Together" recommendations, Abandoned Cart recovery via WhatsApp, Customer Churn prediction, and RFM/CLV segmentation.
* **Options Considered:**
  1. **Pure Real-Time Streaming Inference:** Compute embeddings, segmentation, and recommendations on-the-fly for every user request.
  2. **Pure Nightly Batch Processing (24h Cron at 12:00 AM):** Pre-compute all segments, churn scores, and Top-K product offers once per night.
  3. **Hybrid Lambda/Event-Driven Architecture (CDC + Kafka + Apache Flink + Apache Airflow):** Combine real-time event streaming for time-sensitive actions with scheduled DAGs for heavy analytical models.
* **Trade-offs:**
  * *Option 1* provides instant personalization but causes severe latency spikes and excessive compute costs during peak hours.
  * *Option 2* is cheap and simple (ideal for initial MVP static/daily offers), but fails on real-time checkout cross-selling ("Bought Together") and rapid cart-abandonment nudges.
  * *Option 3* introduces orchestration complexity (managing Kafka topics, Flink jobs, and Airflow DAGs) but matches compute cost to business urgency.
* **Decision:** Adopt **Option 3 (Hybrid Architecture)**:
  * **Real-Time / Near-Real-Time Path:** Use **CDC + Kafka + Apache Flink** to capture live checkout/cart events, detect abandoned carts after a configurable inactivity timer, and query **Qdrant + Feature Store** in real time for Checkout "Bought Together" recommendations. For **Cold-Start new users**, bypass heavy ML and serve a pre-ranked fixed offer table or rapid demographic segment lookup.
  * **Batch Path:** Use **Apache Airflow DAGs** (running hourly/nightly at 12:00 AM) to read from the **CDP**, execute CPU-based **RFM/CLV segmentation** and **Random Forest churn prediction** (over a 3-month rolling domain window), refresh Two-Tower embeddings, and sync results to the **Feature Store**.

---

## 3. Architecture Review Board (ARB) Readiness Checklist

All releases must pass this gate on the **Pre-Production (Staging Mirror) Environment** before production rollout:

* **1. Security Gate:**
  * [ ] External channels (Mobile, Web, Admin Dashboard) route exclusively through the **API Gateway** over `HTTPS (TLS 1.3, Port 443)` with validated `JWT` tokens and rate limiting.
  * [ ] All internal microservices (E-Commerce, Recommendation, Segmentation, Qdrant, CDP) are isolated behind the corporate **VPN / private K8s network**.
  * [ ] Input/Output sanitization active against **Prompt Injection**, **Tool Misuse**, and **SQL Injection**; formal InfoSec sign-off completed on Pre-Prod.
* **2. Privacy & Regulatory Compliance (Saudi PDPL):**
  * [ ] Zero customer PII or interaction logs leave KSA in transit or at rest (verified via network egress firewall rules).
  * [ ] Direct PII (Name, National ID, Phone) is masked/tokenized before constructing LLM prompts; only `user_id` and behavioral segment tags are passed to the model layer.
  * [ ] **Data Retention Policy** configured to archive/retain customer interaction data for **5 years** in compliance with enterprise and national regulations, with Active-Passive DR restricted to in-country data centers.
* **3. Evaluations (Evals) & Observability:**
  * [ ] **Domain-Specific Golden Dataset** benchmarked across 3 mandatory dimensions: **Language** (Arabic/English/Urdu edge cases), **Business Domain** (E-Commerce), and **Task** (Classification vs. Retrieval vs. Campaign Generation).
  * [ ] **Self-Hosted Langfuse** (backed by ClickHouse) + **RAGAS** integrated to trace chunk retrieval, faithfulness, context recall, and `LLM-as-a-Judge` scores (using an independent judge model).
  * [ ] **Grafana + Prometheus + Loki** dashboards configured with automated Slack/Teams alerts (`P0/P1/P2`) for CPU/GPU utilization (`>80%`), latency (`P95 < 500ms`, `P99`), and **Data/Concept Drift** detection.
* **4. Cost & Capacity Planning (FinOps):**
  * [ ] Product runtime budget (3-month token projection + infra sizing) is explicitly separated from Engineering tooling licenses.
  * [ ] Baseline Kubernetes sizing validated via Pre-Prod load testing: starts at **1 Node (2 Active-Active Pods per service, 1–2 vCPU, 2–4 GB RAM limit)** with auto-scaling rules for seasonal peaks (Ramadan/Holidays).
  * [ ] Langfuse token-cost dashboard active with daily hard-spend caps per campaign agent.
* **5. Human Oversight & Fallback Resiliency:**
  * [ ] **Human-in-the-Loop (HITL) Approval Gate:** Agent-generated WhatsApp/Push marketing campaigns require marketer approval in Plan Mode before bulk dispatch.
  * [ ] **Graceful Degradation:** If the LLM provider or Vector DB breaches SLA, the Recommendation Engine automatically falls back to cached CDP segment offers or fixed Cold-Start offers without breaking user checkout.
  * [ ] New AI features deploy behind **Feature Flags** (canary rollout to 5–10% of users) until CSAT and take-rate KPIs are verified.

---

## 4. Automated Guardrail: CI/CD Governance Gate + Runtime Policy Check

To enforce our Architecture Principles automatically, we implement a **GitHub Actions CI Architecture Gate** (`arch_guardrail.py`) that scans Kubernetes/service manifests and LLM configurations on every Pull Request, blocking any merge that violates **AP-01 (PDPL Residency)**, **AP-03 (Resource Limits)**, or **AP-05 (Judge Independence & Gateway Auth)**.

```yaml
# .github/workflows/architecture-governance-gate.yml
name: ARB Architecture Governance Gate
on: [pull_request]
jobs:
  enforce-principles:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run Architecture Principle Validator (PDPL, Cost Limits & LLM Judge Check)
        run: python3 scripts/arch_guardrail.py config/production.yaml