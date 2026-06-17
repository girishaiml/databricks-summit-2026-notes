# Databricks Data + AI Summit 2026 — Notes

Personal notes from watching the Databricks Data + AI Summit 2026 keynote live, June 16–17, 2026 at Moscone Center, San Francisco.

## Event Scale

- 100,000+ total attendees
- 174+ countries represented
- 800+ sessions and trainings
- 350+ customer sessions
- 240+ exhibitors
- Ecosystem of 8,200+ partners (system integrators, built-on partners, connected partners, data sharing partners)

## Ali Ghodsi (CEO, Databricks) — Keynote Themes

### Software Engineering vs Data Engineering

The core distinction Ali drew:

| | Software Engineering | Data Engineering |
|---|---|---|
| What breaks | Code | Code + Data |
| Feedback loop | Immediate (crash, error) | Delayed (days/weeks later in analytics) |
| Debugging | Fast, visible | Slow, often invisible until damage is done |
| Skills needed | Code generation, debugging | Code + statistical reasoning |

Key idea: **code breaks loudly, data breaks silently.**

### The "Tectonic Plates" Data Architecture

```
┌─────────────────────────────┐
│        Data Science          │
├─────────────────────────────┤
│      Data Warehouse           │
├─────────────────────────────┤
│   Data Engineers (the bridge) │  <-- this layer is being automated by agents
├─────────────────────────────┤
│     Original Source Data      │
└─────────────────────────────┘
```

The data engineering layer is the "messy bridge" between raw, mixed/unstructured source data and usable, structured insight. Historically this bridge requires heavy tooling (e.g. Apache Spark, ETL) and constant human maintenance. Databricks' agentic push targets exactly this layer — both creating pipelines AND maintaining/operating them.

### AGI Claim

Ali stated "AGI is here today," referencing performance on the Humanity's Last Exam benchmark, showing a steep accuracy climb across model generations (GPT-4o → GPT-5 → Gemini 2.5/3 Pro → Opus 4.7 → Fable 5).

### The 4 C's — Databricks Data + AI Platform Pillars

1. **Context** — Genie Ontology gives AI agents the business/semantic context to understand enterprise data (conceptually similar to ranking/graph algorithms like early PageRank, applied to data relationships instead of web pages)
2. **Control** — Unity Catalog governs every model, agent, tool, and interaction
3. **Cost** — Unity AI Gateway monitors spend, sets budgets, routes to cheaper models
4. **Choice** — any cloud, any model, any data — no lock-in

## Product Announcements

### Genie Family

- **Genie One** — AI coworker (not just Q&A chatbot). Drafts reports, tracks tasks, schedules work, takes autonomous action. Integrated into Microsoft Teams and M365 Copilot, governed by Unity Catalog.
- **Genie Mobile App** — chat with / prompt your data infrastructure from your phone.
- **Genie Code** — accelerates pipeline authoring with agentic assistance.
- **Genie ZeroOps** — background agent monitoring production pipelines 24/7.

Genie ZeroOps flow (pseudo-architecture):

```
                Detect → Assess → Remediate → Verify
                  ↑         ↑                    ↓
        Metrics/Events/   Code/Data         Review Inbox
        Logs/Lineage      Sandbox
                  └─────── Unity Catalog ───────┘
                           ↓
        Connectors | Pipelines | Jobs | Tables (Unified Data Stack)
```

Purpose: if a pipeline fails at 2am, ZeroOps detects it, assesses root cause, attempts remediation, and verifies the fix — without a human paging on-call.

### LTAP — Lake Transactional/Analytical Processing

Announced by **Reynold Xin** (Co-founder & Chief Architect, Databricks).

Problem statement: "How do we truly unify transactional and analytical data?"

Previously, Lakebase (transactional) and Lakehouse (analytical) shared a storage layer but kept separate copies of data in separate formats. LTAP unifies OLAP and OLTP on a **single copy of data** in the lake.

Properties:
- No data duplication (single copy of data in the lake)
- No compromise on performance (workload isolation with interchangeable compute)
- No pipelines (fresh data with no CDC, not even hidden CDC)
- Open and interoperable (works with Postgres-compatible tooling, Delta Lake, Iceberg)

### Unity AI Gateway

Multi-AI governance and cost control layer. With Unity AI Gateway, teams can:
- Monitor AI costs in real time
- Set proactive budgets before overruns happen
- Route requests to more cost-effective models when appropriate
- Apply fine-grained policies/runtime guardrails across models, agents, MCP servers, and AI skills

Framed as: "Stop token-maxxing. Start value-maxxing."

### Lakeflow (next evolution)

- **Lakeflow Connect** — connect to 100+ enterprise data sources (SaaS, databases, cloud storage)
- **Zerobus Ingest** — stream high-volume event data via OTEL and Kafka-compatible APIs (GA + Expanded)
- **Spark Real-Time Mode / Spark Declarative Pipelines** — batch and streaming, SQL and Python, real-time streaming with end-to-end latency as low as 5ms (GA + Expanded)
- **Lakeflow Designer** — no-code data prep, production-ready (GA)
- **Lakeflow Jobs** — orchestrate complex pipelines and AI agents with 50+ integrations

Pipeline flow (pseudo-architecture):

```
Data Sources → [Lakeflow: Connect | Designer | Jobs | Spark Declarative Pipelines] → Data Consumers
```

### SQL Data Warehousing

- 110+ features added since last DAIS (Data + AI Summit)
- AI for SQL: 3x faster AI functions for data extraction and classification
- Fully agentic Lakebridge: 1,300+ successful enterprise data warehouse (EDW) migrations

### OpenSharing, Marketplace, Clean Rooms

- **OpenSharing** — new Linux Foundation open protocol for sharing AI agent skills across platforms
- **Marketplace** — buy/sell models (open source, GPT-style, fine-tuned) within the governed Databricks ecosystem, positioned as a competitor to AWS Bedrock-style model marketplaces
- **Clean Rooms** — ID resolution lets customers match identities across parties without exposing raw identifiers

### Open Formats

**Ryan Blue** (Apache Iceberg / Open Formats, Databricks) reinforced commitment to open table formats — Delta Lake and Apache Iceberg — running across any cloud, avoiding vendor lock-in.

## Notable Guests on Stage

- **Greg Brockman** — President & Co-Founder, OpenAI. Quote: "It's never been a better time to be a builder. Creativity is being unleashed. You can imagine something and then build it."
- **Magesh Bagavathi** — Chief Data & AI Officer, PepsiCo
- Mastercard VP — discussed catalog federation use cases
- AstraZeneca — enterprise use case discussion

## Open Questions / To Verify on Day 2

- [ ] Omniagent OSS deep-dive session details
- [ ] Agentic Marketing (CustomerLake) full feature set
- [ ] Agentic Security announcements
- [ ] Confirm exact Apache Polaris / governance catalog mentioned alongside "Panther" reference

## Sources

- Databricks official LinkedIn posts (Data + AI Summit 2026 announcements)
- Live keynote stream, June 16–17, 2026
- Constellation Research summary (Larry Dignan)

---

*Notes compiled from live summit viewing. Not an official Databricks document — personal summary for reference and sharing.*
