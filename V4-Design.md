# MyBoon V4 Design

**Status:** Approved by Bucket, Oct 24, 2026 (Rounds 1–5). Living document. **Updated Oct 27, 2026** ([[Decision-Log]] D30–D34): see [Current design (Oct 27)](#current-design-oct-27-2026). **Updated Oct 29, 2026** (D35): the analyst is now an LLM session, see [Analyst design (Oct 29)](#analyst-design-oct-29-2026); older sections are kept and marked where superseded.

> Naming (Oct 25): the component formerly called "library" is now **Atlas** (`atlas` schema).

**In one line:** V4 is Atlas, a headless store of news, context and events, built as four decoupled stages (scout → analyst → entity manager → Atlas) joined by Postgres queues. _(Oct 27: no queue tables; status and claims live on `atlas.signals`, see D30.)_ We build it completely and to production standard, then switch MyBoon over in one go.

## Analyst design (Oct 29, 2026)
Approved by Bucket ([[Decision-Log]] D35, supersedes D20). This section wins wherever older sections disagree, including the Linker + Story analyst in the Oct 27 section.

> **Scout gives us signal. Analyst figures out where the signal should live. Entity manager just puts it in the right place.**

### 1. Three stages
```mermaid
flowchart LR
  SC["Scout<br/>finds signal"] --> AN["Analyst<br/>LLM session + decision model"]
  AN -->|"structured output"| AT[("analyst table")]
  AT --> EM["Entity manager<br/>files it, creates new entities as proposed"]
  EM --> ENT[("entities")]
```
_The analyst saves its output and does nothing else. The entity manager adds no thinking: it files each target and creates new entities as `proposed` for daily review._

### 2. The analyst session
```mermaid
flowchart TD
  S[New signal from scout] --> H["1. Hear: read the post or news"]
  H --> D["2. Dissect: who, what, why it matters"]
  D --> F{"3. Jev: worth keeping?"}
  F -->|no| IG["Ignore, saved with a reason"]
  F -->|yes| W["4. Find candidate entities via entity tool (max 3)"]
  W --> J{"5. Jev per candidate: existing / new / not related"}
  J --> A["6. LLM sets angle per entity + note"]
  A --> O["7. Structured output"]
  IG --> O
  O --> DB[(analyst table)]
```
- The analyst is an **LLM session with a system prompt** ("you are the analyst"). It uses a **decision model** as a tool: Jev by default, Clef as fallback and shadow (D31). Wording is model-agnostic: the LLM can change.
- The LLM does the thinking (1, 2, 4, 6) and builds small, clean questions. The decision model makes the decisions (3, 5).
- The LLM **never overrules Jev**. If Jev's answer makes no sense, the signal is `unclear`.
- **One signal can feed several entities** (max 3 to start).
- Angle: `new_story`, `existing_story` or `plain_update`, plus a note on what is forming.
- **Token and protocol are one entity.** HYPE is an alias of Hyperliquid (ticker in metadata). No link layer.

**System prompt (draft):**
> You are the analyst. You receive one signal. Act like a human analyst. Read it, dissect it (who, what, why it matters), then decide where it should live. Build a clear, small question for the decision tool for each decision: first whether the signal is worth keeping, then for each entity it touches whether it belongs to an existing entity, needs a new one, or is not related. Use the entity tool to see what exists. After the decision tool answers, you decide the angle for each entity: what is forming there. Never overrule the decision tool. If its answer makes no sense, mark the signal unclear. Return only the structured output.

### 3. Output shape (one per signal)
```json
{
  "signal_id": "...",
  "summary": "...",
  "decision": "keep | ignore | unclear",
  "reason": "...",
  "targets": [
    {"entity": "slug", "kind": "existing | new", "type": "...", "angle": "new_story | existing_story | plain_update", "note": "..."}
  ]
}
```

### 4. Worked example
[@standuquesne (Druckenmiller)](https://x.com/standuquesne/status/2115777839622689036): invests in trade(xyz), which partners with ICE to bring 24/7 Hyperliquid perps to the US.
```json
{
  "signal_id": "...",
  "summary": "Druckenmiller backs trade(xyz); ICE partnership brings 24/7 Hyperliquid perps to US",
  "decision": "keep",
  "reason": "credible source, real deal, high reach",
  "targets": [
    {"entity": "hyperliquid", "kind": "existing", "angle": "new_story", "note": "TradFi and US access arriving"},
    {"entity": "trade-xyz", "kind": "new", "type": "organization", "angle": "new_story", "note": "..."},
    {"entity": "ice", "kind": "new", "type": "organization", "angle": "plain_update", "note": "..."}
  ]
}
```
_Why it matters later: anyone opening the HYPE chart, even months later, sees this story upfront on Hyperliquid._

### 5. Built vs missing (Oct 29)
```mermaid
flowchart LR
  S["Scout ✅<br/>packages/scout-news, PM2 myboon-scout<br/>tokens.xyz only, Polymarket on hold"] --> Q["atlas.signals / decisions / items / shelves ✅<br/>signal_finish ✅"]
  Q --> L["LLM session ❌"]
  L --> J["SystemOneDecider Jev/Clef ✅<br/>keep question ❌"]
  J --> C["Entity search ⚠️ alias linkShortlist"]
  C --> O["Multi-target output ❌<br/>decisions holds one target"]
  O --> E["Entity manager ❌"]
  W["Analyst worker ❌"]
```
- **Next:** a one-file prototype script by Backend Dev: one real scout signal in, JSON out, no DB, no tests. Bucket evaluates the output.

## Current design (Oct 27, 2026)
Approved by Bucket ([[Decision-Log]] D30–D34); checked against main on Oct 27. This section wins wherever older sections disagree.

### 1. Pipeline
```mermaid
flowchart LR
  SC["Scout"] -->|"insert, status = received"| SIG[("atlas.signals")]
  SIG -->|"signal_claim (SKIP LOCKED)"| LK
  subgraph AN["Analyst (in memory)"]
    LK["Linker<br/>shortlist up to 5 entities<br/>routing rules (config) first"] --> ST["Story<br/>up to 5 items per entity"]
    ST --> JV{"Jev (default)"}
    ST -.->|"shadow"| CL{"Clef (Ollama Cloud)"}
    JV -.->|"any failure, 429/402, deadline"| CL
  end
  JV -->|"signal_finish: decision + status, one go"| DEC[("atlas.decisions")]
  CL -->|"fallback only"| DEC
  DEC -->|"hand-off (not built yet)"| EM["Entity manager<br/>trusts the decision, just files it"]
  EM --> ENT[("entities")]
  EM --> EI[("entity_items")]
```
_Shortlist, items and Jev/Clef answers stay in memory; `signal_finish` saves the decision and the signal status together. Only Jev's pick counts. Each stage moves on only once the previous one has finished. Probability: entity = sum of its options, margin vs next entity; item = chosen option, margin vs runner-up. [#479](https://github.com/b-bhu/myboon/issues/479), [PR #490](https://github.com/b-bhu/myboon/pull/490)._

### 2. Signal status on `atlas.signals`
```mermaid
stateDiagram-v2
  [*] --> received: scout insert
  state received {
    unclaimed --> claimed: signal_claim (claim_token + claim_expires_at)
    claimed --> unclaimed: claim expired or signal_fail, attempts below cap
  }
  received --> analysed: signal_finish
  received --> parked: signal_finish (parked_reason required)
  received --> written: signal_finish
  received --> deleted: signal_finish
  received --> dead: max attempts reached
```
_Statuses (check constraint): received, analysed, written, parked, dead, deleted. There is no "claimed" status: a claim is `claim_token` + `claim_expires_at` while status stays received. `signal_queue` and `enqueued_at` dropped ([PR #488](https://github.com/b-bhu/myboon/pull/488), migration `20261027120000_atlas_signal_status`, applied to prod)._

### 3. Key tables: agreed vs on main today
```mermaid
erDiagram
  signals ||--o| decisions : "signal_finish"
  decisions }o--|| entities : "files to (agreed)"
  entities ||--o{ entity_items : "has (agreed)"
  decision_queue |o--o| decisions : "leftover, unused"
  decision_queue ||--o{ dead_letter : "queue_fail"
```
_Agreed (D30): four main tables `signals`, `decisions`, `entities`, `entity_items`. On main today, `entities`/`entity_items` don't exist yet; Atlas still has `shelves`, `items`, `item_shelves`, `item_signals`, `stories`, `story_items`, `history`, `tool_log`. `decision_queue` and `dead_letter` (from `20261025100100_atlas_queues`) still exist and `queue_*` (lease, heartbeat, fail into `dead_letter`) now accept only `decision_queue`, but no code writes to it: the analyst saves straight to `decisions`. To settle: drop them, or use `decision_queue` as the analyst → entity manager hand-off._

## Goal
- MyBoon V4 is **Atlas**, a headless store of news, context and events.
- The **entity system is the backbone**: it drives stories, latest, calendar, tokens and traders.
- V4 is the **foundation** for everything that comes later, so it is built like a real team would build it: docs, alerts, cleanups, tests.

## Stages overview
> **Superseded Oct 27 (D30):** the signals/decisions queues, review queue and dead-letter list below are replaced by status and claims on `atlas.signals` (dead after the attempts cap) and parked decisions. Kept for history.


```mermaid
flowchart LR
  S[Scout stage<br/>one worker per source] --> Q1[(signals queue)]
  Q1 --> A[Analyst stage<br/>stateless workers]
  A --> Q2[(decisions queue)]
  Q2 --> E[Entity manager stage<br/>single writer]
  E --> L[(Atlas tables<br/>shelves, items, stories)]
  A -. low confidence / over limits .-> R[(review queue)]
  Q1 -. 3 failed tries .-> D[(dead-letter list)]
  Q2 -. 3 failed tries .-> D
```

- **Scouts** fetch from one source each and write signals.
- **Analysts** read signals and propose a decision form. They never write to Atlas.
- **Entity manager** is the only writer to Atlas.
- **Atlas** holds shelves (entities), items and stories.

## Round 1: Contracts

### Signal (scout → analyst)
Every scout sends the same shape:

| Field | Meaning |
|---|---|
| source | Which scout/source |
| source_id | The source's own id for the item |
| occurred_at | When it happened |
| fetched_at | When we fetched it |
| type | `post`, `price_move`, `onchain_event`, `news` |
| text | Short text |
| numbers | Structured numbers |
| link | URL |
| raw_ids | Raw ids mentioned (tickers, addresses, handles) |
| unusual_score | Unusual-vs-normal as a number (e.g. 3× usual move) |
| excerpt + raw_hash | Short excerpt and hash of the raw item; **never full text** |

- Duplicates are removed **at the scout**, keyed on `source + source_id`.

### Decision form (analyst → entity manager)
The analyst **proposes, never writes**:
- Main shelf (the **cause**, not the named subject) and any second shelves.
- Keep or skip, with a reason.
- Confidence score.
- Write-up, numbers, source and a short quote.
- Low confidence → **review queue** (threshold tuned later).
- The analyst may **suggest** new shelves only; Bucket approves shelves weekly.

### Atlas API to readers
**Deferred** to a later phase. Build Atlas first. Every item keeps its **source and time** so the reader side has what it needs later.

## Round 2: Data model
> **Oct 27 (D30):** stored in four main tables: `signals`, `decisions`, `entities`, `entity_items`. Shelves/items below map to entities/entity_items.

- **Shelves (entities)** keep the 9 types from the cleanup: organization, asset, protocol, person, topic, place, event, product, regulation. No new types without Bucket's approval.
- **Shelf card:** what it is, why it moves markets, what belongs, what doesn't. The analyst reads it before filing.
- **Item (book):** one write-up of one real-world thing that happened. Many signals can point to one item (ten posts about one oil spike = one item).
- An item has **one main shelf** (the cause) plus **"also affects"** links.
- **Story:** a chain of items over time (e.g. "Strait of Hormuz closure"), kept separate from shelves.
- **Recurring events** (e.g. CPI): one shelf with dated release items (expected, actual, previous).
- **Shelf-to-shelf links** are typed (e.g. Iran → oil → USD) and Bucket-approved.
- **History:** every change keeps who, when and why instead of overwriting, so we can replay or roll back.

## Round 3: Stages

### Scout
- One small worker per source; adding a source = adding a worker.
- A failed scout retries on its next run, alerts if down > 1 hour, never blocks other scouts.

### Queues
> **Superseded Oct 27 (D30):** no queue tables. Signals are claimed on `atlas.signals` with SKIP LOCKED, a claim expiry and an attempts cap.

- To-do-list tables in the Supabase Postgres database.
- Claimed with leases (`FOR UPDATE SKIP LOCKED`), at most 3 tries, then a dead-letter list.
- Expired leases are picked up by another worker.
- A dedicated queue tool (Redis/broker) only if volume demands it; only the queue layer would change.

### Analyst
> **Updated Oct 27 (D30–D32):** `signal_queue` below is dropped (signals are read from `atlas.signals`); Clef is the fallback and shadow for Jev; routing rules are runner config.

> **Updated Oct 26, 2026 (locked by Bucket, [[Decision-Log]] D19–D24).** Replaces the earlier Hermes/tool-loop analyst described above.

```mermaid
flowchart LR
  S[Scout] --> Q[(signal_queue)]
  Q --> L[Linker: code alias lookup ~5 entities]
  L --> J{Jev, one call: entity + item / new story / adds nothing}
  J -->|item or new story| EM[Entity manager writes item, then GLM adds text]
  J -->|adds nothing| P[(Parked: adds-nothing)]
  J -->|below cutoff| CR[(Content review queue)]
  J -->|none| J2{Jev: deserves own entity?}
  J2 -->|yes + GLM fields pass validation| PE[(proposed_entities: daily human review; signal parked until decided)]
  J2 -->|no / invalid| DEL[Signal deleted, raw text + log line kept ~90 days]
  Q -.infra failures after retries.-> DL[(Dead letters: engineering)]
```

**Who does what**
- **Code** fetches everything (alias shortlist after per-pair token/project routing, 5 time-sampled raw items per entity) and validates every answer before any write.
- **Jev** (TypeSafe decision model) makes every decision from fixed answers, with real probabilities.
- **GLM** only writes text: the one-line item update and the fields for a proposed entity (name, slug, type, aliases, summary).
- **Entity manager** is the only writer. It writes the item first, and GLM text follows.
- **Bucket + CTO** review `proposed_entities` daily. Entities are never auto-created.

**Rules**
- One main entity per signal; no related entities, no Gate/dedup stage, no escalation to a stronger model.
- Provisional cutoffs: entity ≥ 0.85 and ≥ 0.30 ahead of the runner-up; item ≥ 0.70 and ≥ 0.20 ahead. Recalibrate after a few hundred labels. Smoke test: 10 real signals by hand.

**Accepted fixes (Oct 26, 2026, [[Decision-Log]] D25–D29)**
- **Time-sampled items:** each candidate entity's 5 raw items are the newest item plus the newest item from each recent week, so a story that has been quiet for weeks stays visible to Jev.
- **Token/project routing:** Bucket sets a rule per token/project pair (e.g. $UNI vs Uniswap) saying which entity shared news goes to; code applies it to the shortlist before Jev runs.
- **Yes-path signals parked:** a signal whose entity is proposed waits until the proposal is decided, then is reprocessed (onto the new entity if approved).
- **Deleted "none" signals:** raw text and the Jev log line are kept ~90 days (replaces 30), so they can be replayed after an alias fix or a new entity.
- **Proposal queue hygiene:** dedupe against pending proposals as well as the catalog; repeats merge into one proposal with a signal count; rejected names are remembered; one approval at a time; review outcomes include "missing alias of an existing entity".
- **Hard limit:** main entity only, so a signal about two tokens appears on one timeline only, even when fixed by hand.
- Reliability: saved per-signal states with time-limited claims and a sweeper; one item max per signal (unique key); one writer per entity, items ordered by signal time; every Jev call logged (input, answer, probability, model version); Postgres as the queue; stages are independent, so when Jev is down, signals wait; shadow mode for a few days before real writes.

### Entity manager
> **Oct 27 (D30):** fully trusts the analyst's decision and just files it into `entities` / `entity_items`.

- The only writer. Saves everything for a signal in **one transaction**, idempotent (does nothing if run twice).
- Also merges duplicate items and keeps stories up to date.

## Round 4: Prove-first and switch-over plan
1. **Fix #418 first** (it takes ~94% of database time on the DB V4 shares).
2. **Two throwaway proofs:**
   - (a) Analyst files ~50 real signals; pass mark ~85% correct main shelf.
   - (b) Atlas search relevance with DB Guy's 20-query test (Postgres full-text search + `pg_trgm`, pgvector later, rank fusion).
3. **Thin end-to-end path:** one scoped scout (news) → analyst → entity manager → Atlas.
4. **Starting shelves** come from the cleaned entities in `cleanup.sqlite`, after Bucket signs off the cleanup migration.
5. **Add sources one at a time:** Polymarket, then onchain, then X; each only after the previous one is stable for a week.
6. **No running alongside the old pipeline.** The old pipeline is broken and we are pre-beta, so V4 is built completely and MyBoon switches over in one go.
7. **Quality over speed:** ~2 weeks perfecting the scout is fine.

## Round 5: Engineering standards
- **Layout:** one package per stage: `packages/scout-*`, `packages/analyst`, `packages/entity-manager`, `packages/atlas-schema`, with shared contracts in one place.
- **Docs:** every stage has a README (what it does, inputs/outputs, how to run, how it fails, owner) plus a runbook for its alerts.
- **Schemas once:** SQL migrations define tables; TypeScript types are generated from them (see D11).
- **Health:** every stage reports queue length, oldest waiting signal, error rate, cost per signal; alerts go to Bucket.
- **Scheduled cleanups:** expired tool logs, weekly dead-letter review, database backups; each with a runbook.
- **Tests:** against real sample signals, must pass in CI before merge.
- **Definition of done:** a stage is done only when its README, alerts and tests exist.

## Round 6: Team review (Oct 24, 2026)
Approved by Bucket. Details in [[Decision-Log]] D10–D18.
- **Contracts:** `packages/contracts`, zod schemas only, versioned. Signal id is `hash(source + source_id)`; signals keep link, ~500-char excerpt and sha256 only. Decision form carries `analyst_version`, a role per shelf, and `target_item_id` picked by the analyst (with an `item_key` backstop).
- **Tables:** SQL migrations are the source of truth, each with a rollback. Types from `supabase gen types`; CI fails on stale types, lints with squawk, and checks schema drift against prod.
- _Oct 27 (D30): item_shelves, story_items, item_signals and separate queue tables are superseded by the four main tables._
- **Keys:** signals `(source, source_id)`; decisions `(signal_id, analyst_version)`; item_signals `(item_id, signal_id)`; item_shelves `(item_id, shelf_id, role)`, one main shelf per item; story_items `(story_id, item_id)`.
- **Writer:** single writer via advisory lock; lock order shelves → items (ascending id) → stories; `lock_timeout` 2s, `statement_timeout` 10s. Merges leave a tombstone with `merged_into_id`; public ids are stable.
- **History:** one append-only `atlas.history`, same transaction, changed fields only.
- **Queues (superseded Oct 27, D30):** small separate tables, partial index on ready rows, claim 10, 5 min lease + 60s heartbeat + lease token, error-aware retries, dead-letter list.
- **Tool log:** daily partitions, dropped to clean up.
- **Search:** FTS + `pg_trgm` aliases, rank fusion; pgvector off until a test needs it.
- **Analyst tools:** `packages/analyst-tools` over MCP, read-only DB role, typed errors with provenance.
- **Readers:** old API response shapes stay, so the app and published narratives are untouched. V4 starts fresh from the finalized entity copy.

## Deferred
- Reader / Atlas API design (entity endpoint, feeds, versioning, polling vs push) is a **later phase**.

## Open questions
- Where the workers run: **settled Oct 26: PM2 on the VPS** (`myboon-scout`, `myboon-analyst`, `myboon-entity-manager`, `myboon-api`; see D24).
- Alerts: **parked**; they will go to a bot.
- Analyst accuracy pass mark (~85%) and the low-confidence threshold: **to be tuned**.

See also: [[Decision-Log]]
