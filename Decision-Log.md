# Decision Log

One entry per big decision: what we chose, why, and what we rejected. Newest first.

## 2026-10-24 — MyBoon V4 design (approved by Bucket)

### D1. One signal shape for every scout
- **Chosen:** shared shape (source, source id, occurred/fetched time, type, short text, numbers, link, raw ids, unusual score); dedupe at scout on source + source id; keep excerpt + hash only.
- **Why:** makes scouts plug-and-play; analyst never sees duplicates; no full-text storage.
- **Rejected:** per-source shapes; dedupe in the analyst; storing full raw text.

### D2. Analyst proposes, never writes
- **Chosen:** decision form with main shelf (cause), second shelves, keep/skip + reason, confidence, write-up, numbers, source, quote. Low confidence → review queue. New shelves suggest-only, Bucket approves weekly.
- **Why:** one controlled writer; mistakes are reviewable; shelves stay curated.
- **Rejected:** analyst writing directly to the library; analyst creating shelves.

### D3. Defer the reader/API design
- **Chosen:** build the library first; design the API in a later phase. Keep source and time on every item.
- **Why:** focus; the reader side needs a solid library first.
- **Rejected:** designing `/v1/` entity and feed endpoints now.

### D4. Library data model
- **Chosen:** 9 shelf types from the cleanup; shelf cards; item = one real-world event many signals point to; one main shelf + "also affects"; stories separate from shelves; recurring events as one shelf with dated releases; typed, approved shelf links; full change history.
- **Why:** fixes V3's one-item-per-post duplication; supports replay and rollback.
- **Rejected:** new types without approval; one item per signal; overwriting changes.

### D5. Queues in Supabase Postgres
- **Chosen:** to-do-list tables with leases (`FOR UPDATE SKIP LOCKED`), 3 tries, dead-letter list.
- **Why:** simple to run, one database, handles many thousands of signals/hour.
- **Rejected (for now):** Redis or a message broker; revisit only if volume demands.

### D6. Stage runtime rules
- **Chosen:** one worker per source; stateless analysts with pre-filter, two priorities, limits (~10 tool calls, 20 s/call, 3 min/signal), logged tool snapshots + hash, dry-run replay; Hermes (GLM glm-5.3-flash on Ollama Cloud) with read-only MCP tool registry; entity manager as single idempotent transactional writer that also merges and updates stories.
- **Why:** independent failure, horizontal scale, cost control, safe analyst upgrades.
- **Rejected:** shared monolithic workers; analysts with write tools; untested analyst switches.

### D7. Prove first, then thin end-to-end path
- **Chosen:** fix #418 first; prove analyst filing (~50 signals, ~85%) and search relevance (20 queries, FTS + pg_trgm, pgvector later, rank fusion); then news-only end-to-end path; then Polymarket, onchain, X one at a time after a stable week each; seed shelves from `cleanup.sqlite` after sign-off.
- **Why:** test the two ideas that could sink the design before building.
- **Rejected:** building all sources at once.

### D8. No parallel run; one-time switch-over
- **Chosen:** build V4 completely, then switch MyBoon over in one go.
- **Why:** old pipeline is broken; pre-beta, nobody waiting; parallel run only adds work. Quality over speed (~2 weeks on scout is fine).
- **Rejected:** running V4 alongside the old pipeline.

### D9. Production engineering standards
- **Chosen:** one package per stage + shared contracts; README + runbook per stage; schemas generate migrations and TS types; common health metrics with alerts; scheduled cleanups with runbooks; CI tests on real samples; done = README + alerts + tests.
- **Why:** V4 is the foundation; docs build trust; stops the next rebuild.
- **Rejected:** code-only "done"; hand-written types drifting from migrations.
