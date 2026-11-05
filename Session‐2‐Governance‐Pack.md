![alt](https://github.com/user-attachments/assets/b9ed7f5e-f2fa-4c13-8b50-1e02cf326f8f)
# Use-Case Flow View: Returning User Homepage Recommendations

**Use Case:** Personalized Homepage Recommendations ("Deals For You" — Noon/Amazon Style)  
**Target SLA:** P95 Latency under 500 ms at 1,000 RPS | **Availability:** 99.99%

![Homepage Personalization Sequence Diagram](PASTE_YOUR_GITHUB_IMAGE_URL_HERE)

---

## 1. Separated System-to-System Paths

### Path A: Real-Time Synchronous Request Path (User Thread)
1. **Channels to API Gateway:** Returning user opens the Mobile App or Website, triggering `GET /api/v1/home/recommendations` over HTTPS with a JWT token.
2. **API Gateway to E-Commerce Service:** Gateway verifies the JWT, applies rate limiting, and routes the request inside the corporate VPN to the E-Commerce Service.
3. **E-Commerce Service to Recommendation Engine:** E-Commerce Service requests personalized offers for the authenticated user ID.
4. **Recommendation Engine to Feature Store & Qdrant Vector DB:** Engine fetches live session features and the user embedding vector from the Feature Store, executes a real-time Cosine Similarity search in Qdrant Vector DB to retrieve the top 50 candidate items, and re-ranks the top 20 items on CPU.
5. **Recommendation Engine to E-Commerce Service to Operational DB:** Ranked product IDs return to the E-Commerce Service, which hydrates live prices and stock status from the Operational DB and returns the JSON payload to the client.

### Path B: Background Ingestion & Batch Path (Asynchronous Thread)
1. **Operational DB & Channels to CDC to Kafka to Flink:** Transactional orders and cart updates write to the Operational DB, where Change Data Capture (CDC) streams row-level changes into Kafka. Implicit clickstreams (dwell time, clicks, views) stream directly from Channels to Kafka, where Apache Flink computes rolling session aggregates into the Feature Store.
2. **Kafka to CDP to Airflow to Feature Store & Qdrant:** Kafka sinks raw events into the Customer Data Platform (CDP). Apache Airflow runs scheduled DAGs (hourly for Two-Tower embeddings, nightly at 12:00 AM for RFM/CLV segmentation) that read from the CDP and bulk-upsert updated vectors and scores into Qdrant Vector DB and the Feature Store.

---

## 2. Solution Options Comparison & Justification

| Option | Mechanism | P95 Latency | Compute Cost | Operational DB Load |
| :--- | :--- | :--- | :--- | :--- |
| **Option 1: Nightly Batch** | Read precomputed Top-K from Recommender Cache | 50 ms | Low | Minimal |
| **Option 2: Live Vector Search** | Feature Store lookup + Qdrant Cosine + Re-Ranker | 145 ms | Moderate | Low (Top-20 hydration) |
| **Option 3: Direct DB/CDP Query** | Run similarity queries on Operational DB or CDP | 1200+ ms | High | Severe (Locks CRUD) |

**Selected Architecture:** **Option 2 (Live Vector Search in Qdrant + Feature Store)** as primary, with **Option 1 (Precomputed Top-K Cache)** as an automatic failover.
* **Operational DB Protection:** Running analytical or similarity queries on the Operational DB (**Option 3**) causes table lock contention that degrades checkout CRUD latency. Querying the analytical CDP on the live user thread is similarly slow because the CDP is optimized for OLAP batch scans rather than point lookups.
* **Latency vs. Freshness:** **Option 1** is inexpensive and fast, making it an ideal fallback, but recommendations remain static for 24 hours. **Option 2** stays well within our 500 ms P95 budget while adapting within seconds to live user clicks captured by Flink.
* **Cost Control:** Heavy Two-Tower embedding generation runs asynchronously via Airflow, so the live request only executes a lightweight HNSW search in self-hosted Qdrant without paying per-request LLM token fees.

---

## 3. Over-Engineering & Architecture Gap Check

* **Missing Components Added to High-Level View:**
  * **Synchronous Bidirectional Link (E-Commerce Service to Recommendation Engine):** The high-level diagram only connected the Recommendation Engine outbound to WhatsApp; homepage rendering requires a direct synchronous request/response path with the E-Commerce Service.
  * **Low-Latency Recommender Cache (Redis):** Serving precomputed fallback lists requires an operational key-value cache inside the Feature Store/Recommender layer rather than querying the analytical CDP on the live thread.
* **Unneeded Components Pruned (Avoiding Over-Engineering):**
  * **WhatsApp Channel:** Used strictly for asynchronous outbound nudges (Abandoned Cart/Campaigns), not synchronous in-app browsing.
  * **External Cloud LLMs & Agentic Campaign Service:** Invoking a 120B LLM to rank homepage items adds unnecessary latency and token cost when Two-Tower embeddings + Qdrant handle personalized retrieval natively.
  * **Random Forest Churn Model:** Executes offline for retention workflows and is excluded from the homepage serving path.

---

## 4. Hop-by-Hop Latency Budget (P95 Target < 500 ms)

| Hop | System Transition | Operation | Hop Budget | Cumulative P95 |
| :--- | :--- | :--- | :--- | :--- |
| **1** | Channels to API Gateway | TLS termination, JWT auth, rate limit | 15 ms | 15 ms |
| **2** | API Gateway to E-Commerce Service | Internal VPN routing & session check | 10 ms | 25 ms |
| **3** | E-Commerce to Recommendation Engine | Request personalized Top-K for user | 10 ms | 35 ms |
| **4** | Recommendation Engine to Feature Store | Fetch user vector & Flink session features | 15 ms | 50 ms |
| **5** | Recommendation Engine to Qdrant DB | HNSW Cosine Similarity search (Top-50) | 35 ms | 85 ms |
| **6** | Recommendation Engine Internal | CPU business rules filter & Top-20 re-rank | 25 ms | 110 ms |
| **7** | Recommendation Engine to E-Commerce | Return ordered product ID list | 10 ms | 120 ms |
| **8** | E-Commerce Service to Operational DB | Hydrate live prices, titles, and stock | 15 ms | 135 ms |
| **9** | E-Commerce Service to Channels | JSON serialization via API Gateway | 10 ms | 145 ms |

Total real-time P95 latency reaches **145 ms** (leaving a **355 ms** safety buffer below the 500 ms SLA target, or dropping to **75 ms** if falling back to Option 1 precomputed cache).