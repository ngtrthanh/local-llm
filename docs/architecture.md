# Hybrid architecture

Applications -> authenticated Rust gateway -> deterministic routing -> local inference API or approved frontier job. Local APIs support synchronous/streaming inference; frontier subscription workflows are separate jobs or human handoffs, not an unofficial REST proxy. Use official supported authentication and respect quotas and terms.

| Level | Work | Route |
|---|---|---|
| L0 | Validation, arithmetic, SQL, regex | Native code |
| L1 | Extraction, classification, schema conversion | Local small model |
| L2 | Summaries, translation, document processing | Local medium model |
| L3 | Complex private reasoning | Local larger model |
| L4 | Research, architecture, coding | Approved frontier workflow |
| L5 | Critical decision | Independent review plus authorized human |

Gateway candidate: Rust, Axum, Tokio, Reqwest, Serde, SQLite WAL, Tracing. Single binary on existing infrastructure. Queue, deadlines, cancellation, bounded concurrency, circuit breaker, model discovery, health and audit. No direct AI write access to industrial controls or financial systems.

## Milestones
1. Validate both local endpoints independently.
2. Gateway MVP with local routing and health, authenticated LAN access.
3. Job queue and approved frontier handoffs; no subscription token proxy.
4. Collect consented evidence and verified feedback, build fixed evaluation dataset.
5. RAG and experience retrieval; then trial small-model LoRA.
6. Compare quality-adjusted costs and decide hardware upgrades.

Initial concurrency one per inference node. No new repo proliferation: use this repo as coordination baseline until a separate service is justified.
