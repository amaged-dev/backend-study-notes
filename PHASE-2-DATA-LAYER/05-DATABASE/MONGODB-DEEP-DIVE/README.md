# 05 · MongoDB Deep Dive

Part of **Phase 2 · Data layer** in the [backend study roadmap](../../../README.md).

![MongoDB Deep Dive study map](svg/00-mongodb-deep-dive-map.svg)

Study map: [00-mongodb-deep-dive-map.excalidraw](00-mongodb-deep-dive-map.excalidraw). Follow the numbers; they follow the arrows.

**Quiz:** [open online](https://amaged-dev.github.io/backend-study-notes/PHASE-2-DATA-LAYER/05-DATABASE/MONGODB-DEEP-DIVE/quiz.html) (quiz mode with explanations, flashcards, saved scores, retry your mistakes). Or open [`quiz.html`](quiz.html) locally.

## Lessons

Every topic has a **detailed** version (glossary notes, trade-offs, a Test yourself card) and a **simple** one-page version.

| # | Lesson | Detailed | Simple |
|---|---|---|---|
| 01 | How MongoDB Runs Your Query | [view](svg/01-how-mongodb-runs-queries.svg) · [.excalidraw](01-how-mongodb-runs-queries.excalidraw) | [view](svg/01-how-mongodb-runs-queries-simple.svg) · [.excalidraw](01-how-mongodb-runs-queries-simple.excalidraw) |
| 02 | Queries & Updates Done Right | [view](svg/02-queries-updates.svg) · [.excalidraw](02-queries-updates.excalidraw) | [view](svg/02-queries-updates-simple.svg) · [.excalidraw](02-queries-updates-simple.excalidraw) |
| 03 | Aggregation Fundamentals | [view](svg/03-aggregation-fundamentals.svg) · [.excalidraw](03-aggregation-fundamentals.excalidraw) | [view](svg/03-aggregation-fundamentals-simple.svg) · [.excalidraw](03-aggregation-fundamentals-simple.excalidraw) |
| 04 | Stage Order & the Optimizer | [view](svg/04-stage-order-optimizer.svg) · [.excalidraw](04-stage-order-optimizer.excalidraw) | [view](svg/04-stage-order-optimizer-simple.svg) · [.excalidraw](04-stage-order-optimizer-simple.excalidraw) |
| 05 | Memory, Blocking Stages & In-Memory Sorts | [view](svg/05-memory-blocking-sorts.svg) · [.excalidraw](05-memory-blocking-sorts.excalidraw) | [view](svg/05-memory-blocking-sorts-simple.svg) · [.excalidraw](05-memory-blocking-sorts-simple.excalidraw) |
| 06 | $lookup & Joins Done Right | [view](svg/06-lookup-joins.svg) · [.excalidraw](06-lookup-joins.excalidraw) | [view](svg/06-lookup-joins-simple.svg) · [.excalidraw](06-lookup-joins-simple.excalidraw) |
| 07 | Schema Patterns & Anti-Patterns | [view](svg/07-schema-patterns.svg) · [.excalidraw](07-schema-patterns.excalidraw) | [view](svg/07-schema-patterns-simple.svg) · [.excalidraw](07-schema-patterns-simple.excalidraw) |
| 08 | Aggregation Recipes for Real Features | [view](svg/08-aggregation-recipes.svg) · [.excalidraw](08-aggregation-recipes.excalidraw) | [view](svg/08-aggregation-recipes-simple.svg) · [.excalidraw](08-aggregation-recipes-simple.excalidraw) |
| 09 | Transactions, Consistency & MongoDB in Production | [view](svg/09-transactions-production.svg) · [.excalidraw](09-transactions-production.excalidraw) | [view](svg/09-transactions-production-simple.svg) · [.excalidraw](09-transactions-production-simple.excalidraw) |
| 10 | Indexes in MongoDB, Every Type | [view](svg/10-indexes-every-type.svg) · [.excalidraw](10-indexes-every-type.excalidraw) | [view](svg/10-indexes-every-type-simple.svg) · [.excalidraw](10-indexes-every-type-simple.excalidraw) |
| 11 | Replica Sets in Practice | [view](svg/11-replica-sets-practice.svg) · [.excalidraw](11-replica-sets-practice.excalidraw) | [view](svg/11-replica-sets-practice-simple.svg) · [.excalidraw](11-replica-sets-practice-simple.excalidraw) |
| 12 | Sharding in MongoDB | [view](svg/12-sharding-mongodb.svg) · [.excalidraw](12-sharding-mongodb.excalidraw) | [view](svg/12-sharding-mongodb-simple.svg) · [.excalidraw](12-sharding-mongodb-simple.excalidraw) |
| 13 | Time Series, TTL & Capped Collections | [view](svg/13-time-series-ttl-capped.svg) · [.excalidraw](13-time-series-ttl-capped.excalidraw) | [view](svg/13-time-series-ttl-capped-simple.svg) · [.excalidraw](13-time-series-ttl-capped-simple.excalidraw) |
| 14 | Change Streams in Production | [view](svg/14-change-streams.svg) · [.excalidraw](14-change-streams.excalidraw) | [view](svg/14-change-streams-simple.svg) · [.excalidraw](14-change-streams-simple.excalidraw) |
| 15 | Atlas Search & Vector Search | [view](svg/15-atlas-search-vector.svg) · [.excalidraw](15-atlas-search-vector.excalidraw) | [view](svg/15-atlas-search-vector-simple.svg) · [.excalidraw](15-atlas-search-vector-simple.excalidraw) |
| 16 | Performance Tuning & Monitoring | [view](svg/16-performance-monitoring.svg) · [.excalidraw](16-performance-monitoring.excalidraw) | [view](svg/16-performance-monitoring-simple.svg) · [.excalidraw](16-performance-monitoring-simple.excalidraw) |
| 17 | Node.js Driver & Mongoose in Production | [view](svg/17-node-driver-mongoose-prod.svg) · [.excalidraw](17-node-driver-mongoose-prod.excalidraw) | [view](svg/17-node-driver-mongoose-prod-simple.svg) · [.excalidraw](17-node-driver-mongoose-prod-simple.excalidraw) |
| 18 | Schema Migrations Without Downtime | [view](svg/18-schema-migrations.svg) · [.excalidraw](18-schema-migrations.excalidraw) | [view](svg/18-schema-migrations-simple.svg) · [.excalidraw](18-schema-migrations-simple.excalidraw) |
| 19 | Concurrency, Contention & Idempotency | [view](svg/19-concurrency-idempotency.svg) · [.excalidraw](19-concurrency-idempotency.excalidraw) | [view](svg/19-concurrency-idempotency-simple.svg) · [.excalidraw](19-concurrency-idempotency-simple.excalidraw) |
| 20 | MongoDB Security | [view](svg/20-mongodb-security.svg) · [.excalidraw](20-mongodb-security.excalidraw) | [view](svg/20-mongodb-security-simple.svg) · [.excalidraw](20-mongodb-security-simple.excalidraw) |
| 21 | Multi-Tenancy in MongoDB | [view](svg/21-multi-tenancy.svg) · [.excalidraw](21-multi-tenancy.excalidraw) | [view](svg/21-multi-tenancy-simple.svg) · [.excalidraw](21-multi-tenancy-simple.excalidraw) |
| 22 | Backups & Disaster Recovery | [view](svg/22-backups-dr.svg) · [.excalidraw](22-backups-dr.excalidraw) | [view](svg/22-backups-dr-simple.svg) · [.excalidraw](22-backups-dr-simple.excalidraw) |
| 23 | Deleting & Archiving at Scale | [view](svg/23-deleting-archiving.svg) · [.excalidraw](23-deleting-archiving.excalidraw) | [view](svg/23-deleting-archiving-simple.svg) · [.excalidraw](23-deleting-archiving-simple.excalidraw) |
| 24 | Testing MongoDB Code | [view](svg/24-testing-mongodb.svg) · [.excalidraw](24-testing-mongodb.excalidraw) | [view](svg/24-testing-mongodb-simple.svg) · [.excalidraw](24-testing-mongodb-simple.excalidraw) |
| 25 | Case Studies: Designing with MongoDB | [view](svg/25-case-studies.svg) · [.excalidraw](25-case-studies.excalidraw) | [view](svg/25-case-studies-simple.svg) · [.excalidraw](25-case-studies-simple.excalidraw) |

## How to open the files

- **Quick look:** the `view` links show an SVG preview right here on GitHub.
- **Full canvas (zoom, edit):** download the `.excalidraw` file and drop it on [excalidraw.com](https://excalidraw.com), or open it in VS Code with the Excalidraw extension.
