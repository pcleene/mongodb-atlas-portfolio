# Paul Cleenewerck — MongoDB Atlas Portfolio

Hands-on solution architecture and full-stack prototypes demonstrating **MongoDB Atlas** in production-shaped scenarios: Search, Vector Search, Time Series, Stream Processing, sharding, CDC, and modern application stacks.

> All repositories below are **sanitized public demonstrations**. Client names, logos, credentials, and proprietary data have been removed. Private work repos remain unchanged.

---

## Start here

If you only open three, open these:

1. **[Real-Time Fraud Detection](https://github.com/pcleene/realtime-fraud-detection-atlas)** — sub-50ms scoring; the clearest "Atlas replaces Redis + Oracle" story.
2. **[Retail Customer 360](https://github.com/pcleene/retail-customer-360-demo)** — one cluster running Search + Vector + Streams + agent memory end-to-end.
3. **[Semantic Vector Router](https://github.com/pcleene/semantic-vector-router)** — a full async Python SDK; the deepest single codebase here.

Or navigate by interest:

```mermaid
flowchart LR
    Q{"What do you<br/>want to see?"}
    Q --> RT["⚡ Real-time<br/>& streaming"]
    Q --> SV["🔎 Search · vector<br/>· applied AI"]
    Q --> FS["🧱 Full-stack<br/>platforms"]

    RT --> fraud["Fraud Detection<br/>&lt;50ms · ~26K TPS"]
    RT --> cdc["CRM CDC<br/>1.47M docs sharded"]
    SV --> svr["Semantic Vector Router<br/>Python SDK"]
    SV --> rag["Banking RAG<br/>Atlas vs Aurora"]
    FS --> c360["Retail Customer 360"]
    FS --> util["Utility Mobile<br/>shard · geo · time series"]
```

---

## Featured projects

| Project | What it demonstrates | Stack |
|--------|----------------------|-------|
| [**Semantic Vector Router**](https://github.com/pcleene/semantic-vector-router) *(experimental)* | Partitioned vector search orchestration: routing, lifecycle, health, webhooks | Python SDK · Atlas Vector Search |
| [**Real-Time Fraud Detection**](https://github.com/pcleene/realtime-fraud-detection-atlas) | Sub-50ms transaction scoring POC | FastAPI · SvelteKit · Atlas |
| [**Retail Customer 360**](https://github.com/pcleene/retail-customer-360-demo) | Unified customer profile, search, streaming, agent memory | SvelteKit · FastAPI · LangGraph · MCP |
| [**Utility Mobile App**](https://github.com/pcleene/utility-mobile-atlas-demo) | Mobile-first utility app patterns: sharding, geo, time series, AutoEmbed | SvelteKit · FastAPI · Atlas |
| [**Streaming Billing Intelligence**](https://github.com/pcleene/streaming-billing-intelligence-demo) | Real-time billing quarantine with MSK + ASP | FastAPI · SvelteKit · Kafka · ASP |
| [**Banking RAG Comparison**](https://github.com/pcleene/banking-rag-atlas-vs-aurora) | Side-by-side RAG: Atlas vs Aurora PostgreSQL + OpenSearch | Python · AWS · Atlas |

---

## Search & discovery

| Project | Focus |
|--------|--------|
| [Negative List Search Platform](https://github.com/pcleene/negative-list-search-platform) | Sanctions / negative-list unified text + vector search |
| [Atlas Search Cursor Pagination](https://github.com/pcleene/atlas-search-pagination-poc) | Cursor pagination vs regex baseline for parts catalog |
| [Atlas Search Skip/Limit + Pricing](https://github.com/pcleene/atlas-search-skip-limit-poc) | Offset pagination with runtime price sorting |
| [Pension Fund Officer Dashboard](https://github.com/pcleene/pension-fund-officer-dashboard) | Dual-mode search at 10M+ member scale, RBAC |
| [Manufacturing Dealer Portal](https://github.com/pcleene/manufacturing-dealer-portal-demo) | Product & warranty search (Atlas Search + vectors) |

---

## Streaming, CDC & operations

| Project | Focus |
|--------|--------|
| [RDS → MSK → Atlas CDC Guide](https://github.com/pcleene/rds-postgres-msk-atlas-cdc-guide) | Debezium CDC reference architecture |
| [CRM + MSK CDC Infrastructure](https://github.com/pcleene/crm-msk-cdc-infrastructure) | CDC wiring, CRM API, search index automation |
| [Industrial Equipment Health Streaming](https://github.com/pcleene/industrial-stream-health-demo) | MSK → ASP → Atlas merge pipeline |
| [Fuel Retail TFW Platform](https://github.com/pcleene/fuel-retail-tfw-platform) | Fraud screening, analytics, agentic memory |
| [Manufacturing MES Dashboard](https://github.com/pcleene/manufacturing-mes-dashboard) | Time-series telemetry & anomaly detection |
| [Local Mongot Dev Setup](https://github.com/pcleene/mongot-docker) | Docker replica set + mongot for local Atlas Search |

---

## About these demos

- **Purpose:** Interview-ready evidence of architecture decisions, implementation depth, and Atlas feature breadth.
- **Anonymization:** Public repos use fictional industry labels (e.g. “Regional Bank”, “National Utility”). No client branding ships in code or docs.
- **Secrets:** `.env` files are never committed; use `.env.example` in each repo.
- **Experimental:** [Semantic Vector Router](https://github.com/pcleene/semantic-vector-router) is a research prototype — APIs and design may change.
- **License:** These demos are shared for evaluation and learning. Each repo carries its own license; absent one, treat the code as "look, don't ship" — not licensed for production reuse.

---

## Contact

**[GitHub @pcleene](https://github.com/pcleene)**
