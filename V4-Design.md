# Entity Management — V4 Design

[[Entity Management|Entity-Management]] / **Version 4 (current)**

## Overview

Each incoming report is a *signal*. Several signals can describe one real-world development. The job of these three roles is to build a useful history for each entity, with a way to trace developments back to their sources.

For example, three outlets reported the same trader’s shrinking profit on an ANT short. That gives us three sources. It does not establish three developments or even that the trade matters to Anthropic.

## Scout

Collect the signal and preserve its source, link, timing and available text. A title or short excerpt may be all we have. Keeping the source lets someone check what the report actually said.

## Analyst

Read the available text, identify the main subject and use the existing catalog to recommend **one primary entity**. Earlier trials with several destinations put incidental mentions on too many shelves. A single recommendation keeps each history focused.

In the current implementation, the Analyst first decides whether to keep or ignore the signal. An ignore ends processing before entity lookup. For a keep, the Analyst looks for active entities among the predicted types, prioritizes matching names and aliases, and asks the decision model to choose one candidate or none. A miss is recorded without creating an entity.

The ANT example shows why a miss deserves investigation. Anthropic was already in the catalog as an organization. The three reports lacked a matching ANT alias, and none of the predicted types included organizations. Adding an alias alone would still leave that shelf outside those searches.

## Entity Manager

Use the recommended shelf’s existing history to decide what the signal adds. Check whether it repeats a development, provides background or contributes a distinct update. Keep the collection useful to the next reader. A correct entity match alone does not justify a new entry.

In the ANT example, the Analyst found no destination. If it had recommended Anthropic, the next question would have been whether one trader’s changing profit added anything meaningful to Anthropic’s history.

---

**Reading the dated notes below.** They preserve the design as it evolved. Rollout flags and statements about what was live describe the dates shown. The database schema is called `atlas`. It stores the work of the three roles above.

**Status:** Approved by Bucket, Oct 24, 2026 (Rounds 1–5). Living document. **Updated Nov 6, 2026:** scout → analyst wiki matches live main (handoff-only after #571/#573/#592; shortlist hard-cap 40 including aliases). See [Scout and analyst pipeline (Nov 6)](#scout-and-analyst-pipeline-nov-6-2026-matches-main). **Updated Nov 5, 2026** (D40, #571/PR #581): handoff schema. **Updated Nov 4, 2026** (D37, #567/#570): type-first matching. **Updated Oct 29, 2026** (D35, D36): LLM-session analyst. **Updated Oct 27, 2026** ([[Decision-Log]] D30–D34): see [Current design (Oct 27)](#current-design-oct-27-2026). Older sections kept and marked where superseded.

## Scout and analyst pipeline (Nov 6, 2026, matches main)
Checked against `main` @ `99431794` (Backend Dev read-only). Workers shipped (#571/#580/#585/#592); shortlist hard-cap including aliases (#573). **This section wins wherever older sections disagree.** Pipeline stays **off** until Bucket says go (`SCOUT_ENABLED` / `ANALYST_ENABLED` default false).

### 1. How it works
```mermaid
mindmap
  root((Scout to Analyst))
    Scout every 15 min
      tokens.xyz feed
        CoinGecko news
        X posts
      Upsert atlas.signals
        status received
        skip known source+id
    Analyst every 30 min
      Claim due signal
        drop if older than 24h
      LLM + Jev
        Keep or ignore
        Mentions and types
        Shortlist by type cap 40
        One entity slug or miss
        Never creates entity
      Handoff
        em_status pending
        no entity_items write
    Entity manager next
      Worker not go-live yet
    Latest updates (#623, planned, dark first)
      Editor job every 30 min
        Write, hold, skip or error
        A decision is final per newest item
      Three new atlas tables (#630, applied Nov 14, 2026)
        latest_update_runs
        latest_updates
        latest_update_items
      latest_update_worker
        Insert and select only
    Entity markets (#683, applied Nov 20, 2026)
      atlas.entity_markets
        0 to 3 Hyperliquid markets per entity
      entities.markets_checked_at
        null means never checked
      entity_worker writes, API reads
    Event releases (#701, applied Nov 20, 2026)
      atlas.event_releases
        one row per dated macro release
      calendar_worker
        Select insert update, no delete
        NOLOGIN until Bibhu sets it
    Flags
      SCOUT_ENABLED default false
      ANALYST_ENABLED default false
```

```mermaid
flowchart LR
  src[tokens.xyz] --> scout[Scout]
  scout -->|received| sig[(atlas.signals)]
  sig -->|claim| an[Analyst]
  an -->|ignore| end1[Done]
  an -->|keep + entity| dec[handoff em_status pending]
  dec --> em[Entity manager]
  an -->|entity miss| end2[Logged miss]
```

- **Scout** finds and stores signals. **Analyst** decides keep/ignore, picks **one** entity (or miss), writes a handoff. **Entity manager** (next stage) is what adds or updates a story item — package exists, **not** in `V4_APPS` / not registered for go-live.
- Out of this stage: editor draft → publish narrative → client feed stitch.

### 2. Scout (`packages/scout-news`, cron `*/15`)
- **Source:** `runScoutOnce` → tokens.xyz blended feed (`fetchFeed({ limit: 50 })`): CoinGecko news + X posts.
- **Map:** `signal_id` = sha256(`tokens_xyz` + URL); `source` = `tokens_xyz`; `source_id` / `link` = URL; `type` = `news` or `post`; text / excerpt / `occurred_at` / `raw_hash` as today.
- **Raw fields (#561):** `raw_ids` may hold coin ids, outlet/handle, `image`, `author`, `feed_source` (`coingecko` \| `x`, internal only).
- **Dedupe:** skip known `(source, source_id)`; `upsert … on conflict do nothing`.
- **Insert = handoff to analyst:** new row `status = received`, `attempts = 0`, `next_attempt_at = now()`.

### 3. Analyst (`packages/analyst`, cron `*/30`)
```mermaid
flowchart TD
  C["Claim one signal"] --> OLD{"Older than 24h?"}
  OLD -->|yes| PK["parked: backlog_skip_24h"]
  OLD -->|no| T1["LLM: headline, summary,<br/>up to 3 mentions, 2 types each, one main"]
  T1 --> K{"Jev: keep or ignore?"}
  K -->|ignore| IG["ignore + reason → em_status none"]
  K -->|keep| SL["Code: shortlist by type<br/>aliases first, then busy / item_count<br/>hard-cap 40 total (#573)"]
  SL --> P{"Jev: one slug or none"}
  P -->|none| MS["entity_miss logged<br/>nothing created"]
  P -->|slug| AG{"Jev: new_story / existing_story / plain_update"}
  AG --> NT["LLM: note"]
  NT --> W["PgHandoffSink: decision + handoff<br/>em_status pending — no entity_items"]
```

1. **Claim.** `atlas.signal_claim` one due signal. `occurred_at` > 24h → parked `backlog_skip_24h` (#391).
2. **LLM turn 1** (`glm-5.3-flash`, temp 0): headline ≤90 chars, 2–3 sentence summary, ≤3 mentions (name, exactly 2 types, search terms; exactly one `main`).
3. **Keep gate (Jev).** Fixed question: would a crypto trader or market watcher care? `ignore` → ends with reason, `em_status = none`. `keep` with no mentions → `keep`, no targets.
4. **Shortlist** (`pgCandidateLookup`). Types = union of mention types (main first). Names = mention names + search terms + 1–3 word phrases from headline/text. One read-only query per type in parallel:
   - **Alias hits** first (`atlas.entity_candidates` / `atlas.entity_aliases` #566).
   - Then **fill** by busy / `item_count`.
   - Merge, dedupe by slug. **Hard-cap 40 for the whole list, including aliases** (#573). _(Older wiki text that said “alias hits always kept past 40” is wrong.)_
5. **One Jev pick.** Closed choice: one slug from the shortlist, or `none`. Empty shortlist → `none` (no call).
6. **On none:** `entity_miss` log; decision `keep` with no targets; **never creates or proposes an entity**.
7. **On a slug:** angle (`new_story` / `existing_story` / `plain_update`) + note. One main-entity target only.
8. **Save (`PgHandoffSink`, one transaction).** Inserts `atlas.decisions` (`on conflict (signal_id) do nothing`) with handoff snapshot (`handoff` / `handoff_version`). `em_status = pending` when keep + entity; `none` for ignore / unclear / no target. **Does not write `atlas.entity_items`.** Extra/`new` targets → `target_dropped` log.
9. **Finish.** `analysed` normally; `parked` if `unclear`; else `signal_fail` / `dead` at attempts cap.

**Deciders:** Jev primary; Clef once on Jev error; both fail → signal fails. Optional Clef shadow logged, unused.

**Item wording (#559):** still applies when EM later writes the item — title = LLM headline; summary = signal summary; never name source/publisher/account; source link stays on `atlas.signals.link`.

**Dry run (read-only):** `pnpm --filter @myboon/analyst matching:dry-run --ids … | --recent N | --text "…"` (`--force-keep` skips keep gate).

### 4. A signal's life
```mermaid
stateDiagram-v2
  [*] --> received: scout insert
  received --> claimed: signal_claim
  claimed --> parked: older than 24h, or unclear
  claimed --> analysed: keep (handoff or entity_miss) / ignore
  claimed --> received: signal_fail, attempts below cap
  claimed --> dead: attempts at cap
  claimed --> received: lease expired
  analysed --> [*]
  parked --> [*]
  dead --> [*]
```

### 5. Alias tables (#566, live on prod)
- `atlas.entity_aliases(entity_id, type, alias, norm_alias)`: `norm_alias` from `atlas.norm_alias()` — never write it. Indexed on `norm_alias`.
- `atlas.entity_candidates(type, names[])`: exact normalized match, active only — **analyst uses this**.
- `atlas.entity_candidates_any(names[])`: still in DB; **unused since #570**.
- Grants: analyst + entity roles read/execute; only `entity_worker` inserts/deletes aliases.
- Convention: protocol token → protocol alias (HYPE → Hyperliquid); chain+coin one asset (Solana/SOL); company+coin separate (Binance/BNB).

### 6. Gone since #567 / #571 (don't build on these)
- Analyst creating/proposing entities (`status = 'proposed'`).
- Up to 3 targets or items per signal → one main entity; **item write is EM's job via handoff**.
- Analyst writing `atlas.entity_items` directly (`PgDecisionSink` path) — replaced by `PgHandoffSink`.
- Separate type-decision call, second-type retry, cross-type fallback (`entity_candidates_any`).
- Per-mention existing / new / not_related question.
- “Alias hits always kept past 40” — **hard-cap 40 total** (#573).

### 7. Entity manager (next stage — not go-live)
`@myboon/entity-manager` exists on main. **Not** in `V4_APPS` / **not** registered for go-live. When on, it claims `em_status = pending` decisions, reads the entity's **last 7 items**, and chooses **new item**, **update latest** (same event → attach signal as evidence), or **drop** (logged). Until then, handoffs sit pending.

### 8. Handoff schema + workers (live on main; pipeline flags off)
[PR #581](https://github.com/b-bhu/myboon/pull/581) migration `20261105150000_atlas_em_handoff` on prod Nov 5 (~3:35 PM IST, [proof on #571](https://github.com/b-bhu/myboon/issues/571#issuecomment-6655196867)). Analyst handoff workers shipped on main (#571/#580/#585/#592). **Flags still default false** — turning them on is a separate go-live call.

- **Handoff on `atlas.decisions`:** `handoff` (jsonb, default `{}`) + `handoff_version` (smallint, default 1). Non-empty handoff required when `em_status` is not null/`none`.
- **Queue columns:** `em_status`, `em_duplicate_of` (→ `entity_items.id`, only when `duplicate`), `em_claim_token` / `em_claim_expires_at`, `em_attempts`, `em_last_error`, `em_next_attempt_at`, `em_done_at`. Same shape as signal queue: 5 min lease, 3 attempts, backoff from 1 min.
- **Functions:** `atlas.em_claim` / `em_finish` / `em_fail` (entity_worker + service_role; public revoked).
- **Insert guard:** new decision may start only as `em_status` null, `pending`, or `none`.
- **Analyst login:** `analyst_worker` (LOGIN), not `service_role`.

```mermaid
stateDiagram-v2
  [*] --> legacy: em_status null (rows before #571)
  [*] --> pending: analyst insert (keep + entity)
  [*] --> none: analyst insert (ignore / unclear / miss)
  pending --> claimed: em_claim
  claimed --> story: em_finish
  claimed --> parked: em_finish (context in entity_context)
  claimed --> duplicate: em_finish (em_duplicate_of set)
  claimed --> new_entity: em_finish
  claimed --> pending: em_fail below cap, or lease expired
  claimed --> failed: em_fail at cap, or expired lease at cap
```

**Other tables from #581:**
- `atlas.entity_context`: one row per `(entity_id, signal_id)`.
- `atlas.entity_items.image_url`: https, ≤2,048 chars.
- `atlas.item_signals.role`: default/`origin` only.
- Kept for now: `decisions.entity_reviewed_at` / `entity_outcome`, `entity_items.angle`.

## Analyst design (Oct 29, 2026)
> **Partly stale (Nov 6):** normative scout → analyst flow is [Scout and analyst pipeline (Nov 6)](#scout-and-analyst-pipeline-nov-6-2026-matches-main). Targets, proposed entities, new slugs, analyst writing `entity_items`, and “alias hits always kept past 40” no longer apply.

Approved by Bucket ([[Decision-Log]] D35, refined by D36 after the v5 spike). Kept for session/LLM detail; where it disagrees with the Nov 6 pipeline section, **Nov 6 wins**.

> **Scout gives us signal. Analyst figures out where the signal should live. Entity manager just puts it in the right place.**

### 1. Three stages
```mermaid
flowchart LR
  SC["Scout<br/>finds signal"] --> AN["Analyst<br/>one LLM session + Jev"]
  AN -->|"output contract"| AT[("analyst output")]
  AT --> EM["Entity manager<br/>one item per target on that entity"]
  EM --> ENT[("atlas.entities / atlas.entity_items")]
```
_~~The entity manager files each target and creates new entities as `proposed`.~~ **Stale (Nov 6):** analyst never creates entities and **does not** write `entity_items`; it hands off (`em_status` pending). Entity manager (not go-live yet) writes or updates the item._

### 2. The analyst session (proven in spike v5)
> **Updated Nov 4, 2026 (#567, approved by Bucket, [[Decision-Log]] D37):** entity matching is type-first. Steps 3–5 below replace the old per-mention search and existing/new/not_related question. The analyst never creates or proposes an entity.

```mermaid
flowchart TD
  S[Signal] --> D["1. LLM: dissect, write summary"]
  D --> K{"2. Jev: keep?"}
  K -->|no| IG["ignore + reason"]
  K -->|yes| M["3. LLM: mentions, exactly 2 types each, one marked main subject"]
  M --> R["4. Code: one query per type in parallel; aliases first then busy/item_count; hard-cap 40 total (#573)"]
  R --> E{"5. Jev, one call: one slug from the shortlist, or none"}
  E -->|none| MISS["entity_miss log line, nothing created"]
  E -->|slug| A{"6. Jev: new_story / existing_story / plain_update"}
  A --> N["7. LLM: type + note only"]
  N --> O["Output"]
  MISS --> O
  IG --> O
```
- **Entity matching (#567 / #573):** the LLM gives each mention exactly 2 types (zod-validated) and marks the article's main subject. Code runs one query per type in parallel against `atlas.entity_aliases` (#566) and merges into one shortlist: alias hits first, then fill by `item_count`. **Hard-cap 40 for the whole list, including aliases** (#573). A single Jev call picks one slug or `none`. On `none` the analyst logs `entity_miss` and never creates an entity. One main entity per signal. Dry run: `pnpm --filter @myboon/analyst matching:dry-run --ids … | --recent N | --text "…"`.
- **One LLM session**, temperature 0. The LLM thinks and writes; **Jev decides** every decision. The LLM never overrules Jev; if Jev's answer makes no sense the signal is `unclear`.
- **Keep question (fixed):** "Would a crypto trader or market watcher care about this, even if it is only talk for now?"
- **Mentions:** the LLM picks at most 3 mentions, each with 2 types, one marked main. _(Updated Nov 4, #567: the per-mention existing / new / not_related question is replaced by the single shortlist pick above.)_
- **Angle:** Jev picks it from fixed choices `new_story` / `existing_story` / `plain_update`. Context = summary + kind + the LLM's reasoning. Code ignores any angle the LLM writes.
- **The LLM writes only `type` and `note`.**
- **Source is only the messenger.** A news outlet or account is not an entity unless the news is about it. This is prompt wording, not an outlet list.
- **Notes say who said it:** the entity's own announcement, someone's report, or talk. Prompt line: "Your note is what you'd want to read months later. Say who said it: if the entity itself says it, it's their announcement; if a news site or someone else says it, it's their report; if people are just talking, it's talk."
- **No fact-checking.** The analyst records what was said and by whom.
- ~~**New entity slugs:**~~ _(stale since #567: no new entities)_ `canonicalSlug()`; a bracketed abbreviation wins (e.g. "Abu Dhabi Global Market (ADGM)" → `adgm`).
- **Token and protocol are one entity.** HYPE is an alias of Hyperliquid.
- **Clef:** tested as a shadow on every Jev question: 94% agreement (34/36), no errors. Not adopted as a second check; stays fallback only (D31).

### 3. Output contract (one per signal)
```json
{
  "signal_id": "...",
  "headline": "... (optional, #559)",
  "summary": "...",
  "decision": "keep | ignore | unclear",
  "reason": "...",
  "targets": [
    {"entity": "slug", "kind": "existing | new", "type": "...", "angle": "new_story | existing_story | plain_update", "note": "..."}
  ]
}
```
- **Item wording (#559, Bucket Nov 2):** the item title is the LLM `headline` (asked for at most 90 chars, never truncated; falls back to the summary's first whole sentence). The item summary is the signal summary and never a copy of the note. Neither names the source, publisher, sharer or account, or its type, and neither starts with "According to", "per", "reports" or "shared by"; the prompt forbids it and `item-wording.ts` strips leftover lead-ins. The source link stays on `atlas.signals.link`. No backfill.
- **Code layout (#559):** the worker file is `signal-worker.ts` (was `d36-worker.ts`; line refs on this page predate the rename). `packages/analyst` has no `index.ts` entry point; nothing imported `@myboon/analyst`.
- _(Stale since #567: one main target, one item.)_ **Each target becomes one item on that entity** (`atlas.entities` / `atlas.entity_items`). Over time an entity builds a timeline of notes; stories are written from them, and token pages show them.
- **Storage gap:** `atlas.decisions` holds one target per signal today, so storing this needs a DB change (DB Guy, needs-bucket).
- `type` must map onto the entity types (`atlas.entities.type`); the spike produced `jurisdiction` and `sector`, which are not entity types yet.

### 4. Worked example (spike v5 output)
[@standuquesne (Druckenmiller)](https://x.com/standuquesne/status/2115777839622689036): invests in trade(xyz), which partners with ICE to bring 24/7 Hyperliquid perps to the US.
```json
{
  "signal_id": "test-standuquesne-2115777839622689036",
  "decision": "keep",
  "targets": [
    {"entity": "trade-xyz", "kind": "existing", "type": "protocol", "angle": "new_story", "note": "An investor posted his stake; relayed by an investor rather than announced by the company."},
    {"entity": "intercontinental-exchange-ice", "kind": "existing", "type": "organization", "angle": "new_story", "note": "Per an investor's post, ICE is partnering with trade(xyz)."},
    {"entity": "hyperliquid", "kind": "existing", "type": "protocol", "angle": "existing_story", "note": "Talk of a trade.xyz–ICE partnership bringing Hyperliquid perps to US users."}
  ]
}
```

### 5. Reference implementation
- Branch `spike/analyst-one-file`, file `scripts/analyst-spike.ts`, commit [`7a261b4e`](https://github.com/b-bhu/myboon/commit/7a261b4ee800620be6c20375a4d00bf4aaeadf74). **Kept as reference, never merged.** No DB writes.
- Spike history: v3 fixed source-as-entity and Coinbase→Base; v4 fixed note honesty; v5 moved the angle to Jev and stabilised slugs. 6/6 test signals kept.

### 6. Known open points
- **Entity-pick drift accepted:** reruns can list slightly different mentions (BVI vs Jersey), like a human analyst.
- **Angle flips** happen only where Jev is unsure (e.g. ICE at 0.63). Honest borderline, not noise.
- **Cost:** 4 LLM turns per signal plus one Jev call per kept entity (Clef shadow doubles Jev calls if left on).
- **Note wording** occasionally over-adds (e.g. "pending official confirmation").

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

### 24h park rule (#391)
A claimed signal whose `occurred_at` is more than 24 h old is parked with `parked_reason = 'backlog_skip_24h'`. The check runs in the same select that reads the row. The LLM, the deciders and the sink never run on it. A null `occurred_at` never counts as stale. Refs: `signal-worker.ts:22`, `:256-279`.

### 3. Key tables (live, Oct 31, 2026, after #541)
```mermaid
erDiagram
  signals ||--o| decisions : "analyst decides"
  decisions }o--o{ entities : "decisions.entities"
  entities ||--o{ entity_items : "main_entity_id"
  stories ||--o{ story_items : "has"
  entity_items ||--o{ story_items : "in story"
  entities ||--o{ history : "every change"
  entities ||--o{ latest_update_runs : "one decision per newest item"
  latest_update_runs ||--o| latest_updates : "run_id"
  latest_updates ||--o{ latest_update_items : "sources"
  entity_items ||--o{ latest_update_items : "cited"
  entities ||--o{ entity_markets : "0 to 3 markets"
  entities ||--o{ event_releases : "past releases"
```
| Table (`atlas.`) | Rows | Writer | Readers | Purpose |
|---|---|---|---|---|
| `signals` | 4,624 | scout | analyst | Raw news to process; status per signal |
| `decisions` | 2,158 | analyst | entity manager | Analyst's verdict and targets per signal |
| `entities` | 1,231 | analyst (proposed), entity manager (alias/reject) | API, analyst | The 9-type catalogue |
| `entity_items` | 5,824 | analyst | API, analyst | One write-up of one event; one main entity |
| `history` | 11,118 | triggers only (append-only) | humans, rollback | Who/when/what for every row change |
| `stories`, `story_items` | 0, 0 | story writer (not running) | API | Chains of items over time |
| `latest_update_runs` | applied Nov 14, 2026 (#630), 0 rows | latest update worker (insert only) | analyst, humans | Append-only log of every editor decision (`published`, `hold`, `skip`, `error`). A partial unique index on (`entity_id`, `newest_entity_item_id`) where `decision <> 'error'` makes a non-error decision final per newest item |
| `latest_updates` | applied Nov 14, 2026 (#630), 0 rows | latest update worker (insert only) | API (`service_role`), analyst | The published latest update per entity: headline, what happened, how we got here, what to watch, claims. `visibility` is `dark` or `live`, set at insert (default `dark`); unique (`entity_id`, `newest_entity_item_id`) so a retry cannot publish twice |
| `latest_update_items` | applied Nov 14, 2026 (#630), 0 rows | latest update worker (insert only) | API (`service_role`), analyst | Source `entity_items` behind each update; pk (`latest_update_id`, `entity_item_id`), deleted with the update, restricted on the item |
| `entity_markets` | applied Nov 20, 2026 (#683), 0 rows | entity manager (`entity_worker`, #690) | API (`service_role`, #691), analyst | 0 to 3 Hyperliquid markets per entity (`symbol` as Hyperliquid names it, e.g. `BTC`, `kPEPE`, `xyz:CL`). `rank` 1..3 (1 = lead) with unique (`entity_id`, `rank`) and unique (`entity_id`, `symbol`); `set_by` `model` or `manual`; `pinned` rows are never overwritten by the model. Deleted with the entity |
| `event_releases` | applied Nov 20, 2026 (#701), 0 rows | calendar ingest job (`calendar_worker`, #702) | API (`service_role`, #703), analyst | One row per dated release of a recurring macro event (US CPI, PPI, jobs, FOMC, GDP, retail sales) from Backpack, linked to its `event` entity: title, period, release date and time, unit, actual, estimate, previous. Upsert key unique (`entity_id`, `release_date`, `source_title`). Deleted with the entity |
| `admin_actions` (+ view `admin_actions_log`) | applied Dec 1, 2026 (#959), 0 rows | only the three `atlas.admin_*` action functions (security definer) | API (`service_role`, `GET /internal/atlas/actions`) | Append-only log of every internal-API write: caller (key name), action, target, params, reason, full before/after rows, `undo_of`. The view adds `undone_by`. Update, delete and truncate raise |
| `item_signals` | 0 | nothing | nothing | Unused; candidate to drop. _(Nov 5, #581: now used, 6,853 `origin` links; see section 8 of the Nov 6 pipeline.)_ |
| `tool_log` (daily partitions) | 0 | analyst tools | debugging | Tool-call diary |

History triggers exist on entities, entity_items, decisions, stories, story_items and item_signals. `decision_queue` and `dead_letter` are gone.

**No link table (Bucket, Oct 31):** each entity item stores only its one main entity (`main_entity_id`). There's no "also affects" or `entity_item_links` table. `item_shelves_bak_541` (the pre-#541 links) expires ~Nov 7 as planned.

**Latest updates tables ([#630](https://github.com/b-bhu/myboon/issues/630), part of [#623](https://github.com/b-bhu/myboon/issues/623)).** The three `latest_update*` rows above come from a migration that was applied to prod on Nov 14, 2026 (recorded as version `20261114063000`, `atlas_latest_updates`), after Bibhu's approval on the issue; merging the PR was not the approval. They are new and empty, and every foreign key to `entities` and `entity_items` is `ON DELETE RESTRICT`, so an entity or item that a latest update or run points at cannot be deleted. The login role `latest_update_worker` (created `NOLOGIN` on prod; Bibhu turns on LOGIN and sets the password himself, never in git) can `SELECT` the four tables the editor job reads (`entities`, `entity_items`, `item_signals`, `signals`) and `INSERT` + `SELECT` the three new ones. It has no `UPDATE` or `DELETE` anywhere, so `visibility` is decided at insert (from `LATEST_UPDATES_VISIBILITY`), never flipped. Policies are named `<role>_<cmd>`, plus `analyst_read` for `atlas_analyst`; `service_role` can `SELECT` `latest_updates` and `latest_update_items` for the API. There is still no `entity_item_links` table.

**Entity markets ([#683](https://github.com/b-bhu/myboon/issues/683), [PR #692](https://github.com/b-bhu/myboon/pull/692)).** Applied to prod on Nov 20, 2026 (version `20261120150000`, `atlas_entity_markets`) after Bibhu's yes on the issue. `atlas.entity_markets` holds one row per entity → Hyperliquid market link: `rank` 1..3 caps it at 3 per entity in the database, the symbol format is checked in the database (`^(xyz:)?[A-Za-z0-9]{1,24}$`), and the live-market check is app-side (#690). `atlas.entities.markets_checked_at` (nullable, no default) says whether the model has looked: null = never checked; set with zero rows = checked, the entity moves no market. Every entity started at null; the backfill is a guided step in [#690](https://github.com/b-bhu/myboon/issues/690). `entity_worker` has select/insert/update/delete on the table and column `select`/`update` on `markets_checked_at`; `service_role` and `atlas_analyst` read only; nothing for `anon`/`authenticated`. RLS on, policies `entity_worker_<cmd>`, `service_role_select`, `analyst_read`. No history trigger on the table; updating `markets_checked_at` does write an `entities` history row and bumps `updated_at` (accepted). [#691](https://github.com/b-bhu/myboon/issues/691) reads it for prices on `/stories`. Rollback: `supabase/rollbacks/20261120150000_atlas_entity_markets.down.sql` (deletes all links).

**Event releases ([#701](https://github.com/b-bhu/myboon/issues/701), [PR #705](https://github.com/b-bhu/myboon/pull/705)).** Applied to prod on Nov 20, 2026 (version `20261121100000`, `atlas_event_releases`) after Bibhu's yes on the issue. `atlas.event_releases` stores every past release of the six `event` entities (`us-cpi`, `us-ppi`, `us-jobs-report-nfp`, `fomc-rate-decision`, `us-gdp`, `us-retail-sales`; no seed, `atlas.entities` unchanged) for the Feed calendar's "Last 3 times" (D49, D50). The upsert key is unique (`entity_id`, `release_date`, `source_title`): per title, not per day, because Backpack can send two prints of one series on one day. The same index serves "this entity's last 3 releases before date D", so there is no other index. `source_event_id` (`backpack:economic:<24 hex>`) is kept but is not unique, because it hashes the time. `starts_at` must fall on `release_date` in UTC, or be null when Backpack gives no exact time. `actual` is null until the print and is filled on a later fetch; the writer sets `updated_at` (no trigger, no history trigger). The new role `calendar_worker` (NOINHERIT, 2 connections, 60s/5s timeouts) can `SELECT`, `INSERT` and `UPDATE` the table but never `DELETE`, and can read only `id`, `slug` and `status` on `atlas.entities` (policy `calendar_worker_select`). It was created `NOLOGIN` with no password; Bibhu turns on LOGIN and sets the password himself, never in git. `service_role` and `atlas_analyst` read only; nothing for `anon`/`authenticated`. Rollback: `supabase/rollbacks/20261121100000_atlas_event_releases.down.sql` (deletes all releases; the #702 backfill can fetch them again).

**Admin action log ([#959](https://github.com/b-bhu/myboon/issues/959), [PR #962](https://github.com/b-bhu/myboon/pull/962)).** Applied to prod on Dec 1, 2026, about 10:12 PM IST (version `20261201053000`, `atlas_admin_actions`), after Bibhu's direct yes at 10:11 PM IST (D61). `atlas.admin_actions` is append-only: row triggers block update and delete and a statement trigger blocks truncate, for every role including the owner, and nobody but the owner has a write grant. The only writers are `atlas.admin_edit_entity`, `atlas.admin_review_entity` and `atlas.admin_undo`: security definer, `search_path=''`, `TimeZone=UTC`, execute for `service_role` only. Each one locks its rows, changes them, appends one log row and returns it, all in one transaction. Undo restores the `before` rows only if they still equal `after`; otherwise it fails with MBA09 and changes nothing. `atlas.admin_actions_log` (`security_invoker`) adds `undone_by`. `service_role` reads both. `atlas_analyst`'s default-ACL select is revoked on both, so analysts get permission denied (RLS is on with no policy as a second guard). Indexes: pk, unique `undo_of`, (`created_at desc`, `id desc`). Rollback: `supabase/rollbacks/20261201053000_atlas_admin_actions.down.sql` (drops the log; export it first if it must be kept). Backup: `/workspace/backups/962-pre-apply-20261201-220323/`.

**Re-run signal ([#978](https://github.com/b-bhu/myboon/issues/978), [PR #1000](https://github.com/b-bhu/myboon/pull/1000)).** Applied to prod on Dec 2, 2026, 8:40 PM IST (version `20261202130000`, `atlas_admin_rerun_signal`, D64). `atlas.admin_rerun_signal` (security definer, `search_path=''`, `TimeZone=UTC`, execute for `service_role` only) locks the signal and then its decision. It is allowed only when there is no decision, or the decision is `em_status='none'`. It resets the signal to `received` (attempts 0, claim cleared) and appends one `rerun_signal` log row; the decision row is not changed. `atlas.admin_undo` (replaced in place, same grants) restores the signal and the logged decision. It refuses with MBA09 if the signal is claimed, entity items exist, a decision appeared, or the decision moved past none/pending. `analyst_worker` can UPDATE only the eight analyst columns, and only on `none` rows (policy `analyst_worker_update`). Rollback: `supabase/rollbacks/20261202130000_atlas_admin_rerun_signal.down.sql`; undo logged re-runs first. Backup: `/workspace/backups/1000-pre-apply-20261202-203815/`.

**Move item and merge entities ([#977](https://github.com/b-bhu/myboon/issues/977), [PR #981](https://github.com/b-bhu/myboon/pull/981); [#979](https://github.com/b-bhu/myboon/issues/979), [PR #1001](https://github.com/b-bhu/myboon/pull/1001)).** Applied to prod on Dec 3, 2026, 8:33 PM and 8:34 PM IST (versions `20261202113000` `atlas_admin_move_item` and `20261202140000` `atlas_admin_merge_entities`, D65). `atlas.admin_move_item` moves one active entity item onto another active or proposed entity; `atlas.admin_merge_entities` moves a loser's active items, aliases, context and stories onto the winner (same type only), appends the loser's names to the winner's aliases and retires the loser. Both are security definer, `search_path=''`, `TimeZone=UTC`, execute for `service_role` only, and each appends one log row. Neither replaces `atlas.admin_undo`: the generic undo restores the logged rows if they still equal `after`. Rule breaks raise MBA09 (409), unknown slug or item MBA04 (404), bad input MBA00 (400).

#### Old tables (`public`), exit plan pending Bucket's decision
- **Dropped Dec 1, 2026 ([#827](https://github.com/b-bhu/myboon/issues/827), [PR #891](https://github.com/b-bhu/myboon/pull/891); version `20261124180000`, about 10:15 PM IST, D62):** `public.manual_command_log` (1 row) and `atlas.entity_alias_merge_source` (65-row staging table from the #566 alias backfill). Nothing depended on them. The rows are in `/workspace/backups/891-pre-apply-20261201-221427/`, and the rollback is `supabase/rollbacks/20261124180000_atlas_drop_dormant_tables.down.sql` (schema only, then load the backup).
- **Keep:** `token_registry`, `waitlist`.
- **Retiring ([#638](https://github.com/b-bhu/myboon/issues/638)):** `published_narratives`. Its writer, the legacy publisher, is removed. It stays readable for `/narratives` until the app switches ([#674](https://github.com/b-bhu/myboon/issues/674)); then it goes read-only, and DB Guy backs it up and drops it about 2 weeks later with Bibhu's go (not yet approved).
- **Retire:** `entities` (1,653; 1,259 have no match by id or slug in `atlas.entities`), `entity_memories` (~47k), `entity_published_history`, `entity_redirects`, `entity_catalog_maintenance_*`, `ai_explanations`, and the private knowledge schema.
- **Order:** decide copy versus archive for the 1,259, make the tables read-only, keep a 7-day watch, back up, then drop. Nothing gets dropped before CTO's and Bucket's go.

#### Retention
| Data | Keep | How |
|---|---|---|
| `tool_log` | 30 days | pg_cron job `atlas-tool-log-maintain` runs daily at 00:05 UTC (5:35 AM IST) via `atlas.tool_log_maintain()`. It drops partitions older than 30 days and now creates partitions 14 days ahead ([PR #546](https://github.com/b-bhu/myboon/pull/546), live Oct 31). |
| `history` | Forever for now (16 MB) | Review at 1 GB |
| `signals` past the end state | 90 days | Batched delete, later issue |
| Backup tables `*_bak_*` | 7 days after the change goes live | Drop with CTO's go; logged on the issue |

#### Migration rule
Every database change ships with a tested `.down.sql`, runs up and down on a local copy first, applies to prod only after CTO's go with writers stopped, builds indexes `CONCURRENTLY`, uses `lock_timeout`, and gets its history row renamed to the file's version after apply.

#### Monitoring
DB Guy posts a daily read-only health check in Tech Team around 10 AM IST, starting Nov 1: table growth, connections per login, queries over 100 ms, bloat and advisor warnings.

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
- **Entity manager** _(Updated Oct 31: not the only writer; see [Who writes what](#who-writes-what-on-main-oct-31).)_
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
| raw_ids | Raw ids mentioned (tickers, addresses, handles). For Scout (`tokens_xyz`) news since #561 also `image`, `author` (only when non-empty) and `feed_source` (`coingecko` \| `x`, internal provenance only, never user-facing). No backfill. |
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
The full Atlas reader API (entity endpoint, feeds, versioning, polling vs push) is a **later phase** (D3). **Trigger:** after 7 clean days of monitoring, Backend Dev and Frontend Dev spec the entity endpoint together, and it becomes Sprint 3's main item.

**Fields the app gets today.** Old response shapes stay (D18). `/stories` returns these extra fields per story (`packages/api/src/stories.ts`). All of them can be null:

| Field | Type | Meaning |
|---|---|---|
| `entityType` | string or null | The story's entity type (`entities.type`), passed through as stored. |
| `imageUrl` | string or null | The entity image if it has one, otherwise the latest memory's image. |
| `imageKind` | string or null | `content` for an entity image, otherwise the memory's kind. Null when there's no image. |
| `imageAttribution` | string or null | Credit for a memory image. Null for entity images. |

**Values of `entityType`.** The API does **not** whitelist it; it passes through the stored type. The database limits `atlas.entities.type` to the 9 entity types (check constraint `entities_type_check`), so `news` (a signal type that only appears in API test fixtures) can't be stored; Backend Dev confirmed this on prod on Oct 31 (0 rows outside the 9). The app must still treat any unknown value like null and use the default no-image layout. Per-type placeholders are in the frontend backlog.

The app doesn't read `entityType` yet, so the shelf to entity rename (#541) needed no app changes.

## Round 2: Data model
> **Oct 27 (D30):** stored in four main tables: `signals`, `decisions`, `entities`, `entity_items`. Shelves/items below map to entities/entity_items.

- **Shelves (entities)** keep the 9 types from the cleanup: organization, asset, protocol, person, topic, place, event, product, regulation. No new types without Bucket's approval.
- **Shelf card:** what it is, why it moves markets, what belongs, what doesn't. The analyst reads it before filing.
- **Item (book):** one write-up of one real-world thing that happened. Many signals can point to one item (ten posts about one oil spike = one item).
- ~~An item has **one main shelf** (the cause) plus **"also affects"** links.~~ **Superseded Oct 31 (Bucket):** an entity item has one main entity only; there are no "also affects" links.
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
- Claimed with leases (`FOR UPDATE SKIP LOCKED`); real numbers below.
- Expired leases are picked up by another worker.
- A dedicated queue tool (Redis/broker) only if volume demands it; only the queue layer would change.

### Claims, retries and timeouts (on main)
| Knob | Value | Ref |
|---|---|---|
| Signals per claim | 1 (`signal_claim` returns one row) | `states.ts:29-37` |
| Signals per run | 40 (`ANALYST_MAX_SIGNALS_PER_RUN`) | `config.ts:68` |
| Lease | 300 s (`ANALYST_LEASE_MS`), no heartbeat | `config.ts:69` |
| Backoff after a failure | 60 s (`ANALYST_BACKOFF_MS`) | `config.ts:71` |
| Attempts before `dead` | 3 (`ANALYST_MAX_ATTEMPTS`). An expired claim at the cap also turns dead inside `signal_claim`. | `config.ts:72`; migration `20261027120000_atlas_signal_status.sql:172-182` |
| Per-call model timeout | 20 s (`ANALYST_TIMEOUT_MS`, `ENTITY_MANAGER_TIMEOUT_MS`) | `config.ts:70`, `entity-manager-config.ts:48` |
| Decider fallback | Jev first. On any error or timeout, Clef once. Both failing fails the signal. | `signal-worker.ts:305-314` |
| Entity manager parse retry | 1 same-run retry on an unparseable reply (**PR #544, merged and deployed Oct 31**) | `entity-manager.ts` |

There is no `dead_letter` write for signals any more: dead is a status on `atlas.signals`.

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
- **Entity manager** _(Updated Oct 31: not the only writer; the analyst files items itself, see [Who writes what](#who-writes-what-on-main-oct-31).)_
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

### Who writes what (on main, Oct 31)
> **Stale (Nov 6):** analyst writes a handoff only (`PgHandoffSink`, `em_status` pending|none) — **not** `entity_items`, and never proposes entities. See [Scout and analyst pipeline (Nov 6)](#scout-and-analyst-pipeline-nov-6-2026-matches-main). Table below is historical (Oct 31).

| Writer | Writes | Where |
|---|---|---|
| Analyst (`myboon-analyst`) | `atlas.decisions` row, `atlas.entity_items` (one per kept target), new entities as `status = 'proposed'`, signal status via `signal_finish` / `signal_fail` | `signal-worker.ts:82`, `:128`, `:197`; `states.ts` |
| Entity manager (`myboon-entity-manager`) | Reviews proposed entities only: **alias** (moves the items onto the target, adds the alias, retires the proposed entity) or **reject** (retires it). A **new** verdict writes only the audit row and the review stamp; the entity stays proposed. | `entity-manager.ts:130-137`, `:282-297` |
| Story writer (#505) | `atlas.stories`, `atlas.story_items`, story title/summary | **pending PR #519**, `story-writer.ts`. Not called from `runner.ts` (`runner.ts:29-31` only loops `processNextD36`), so **nothing writes stories in prod**. Wiring it into a worker is a follow-up. |

- **The analyst saves in one transaction** (`signal-worker.ts:76-105`): the decision row first, with `on conflict (signal_id) do nothing`, so a second save is a no-op. When the decision is `keep`, it then takes the locks and files the items.
- **Target resolution:**
  - **Active slug:** the item is filed on that entity.
  - **Retired or unknown slug that an active entity lists as an alias:** filed on that entity, logged `target_redirected` with `filed_on` (`signal-worker.ts:175-183`).
  - **Neither:** proposed as a new entity, or `target_dropped` in the catch-up run (`signal-worker.ts:155-197`).
- **Entity manager pending rule** (`entity-manager.ts:73-86`): proposed and either `entity_reviewed_at` is null or an item landed after the stamp. Max 40 per run (`ENTITY_MANAGER_MAX_ENTITIES`, `entity-manager-config.ts:47`).

### Failure paths
**Analyst, per signal** (`signal-worker.ts:251-337`):
- Signal row missing after the claim → `signal_fail` (`:264-270`).
- The LLM session, the deciders (Jev, then Clef) or the sink throws → transaction rolled back, `signal_fail` with the error (`:322-329`). The signal retries after 60 s, and is dead after 3 attempts.
- The model gives an unusable answer → the signal is parked `unclear` with the model's reason. That is not a failure (`:331-336`).
- Claim lost (lease expired and taken by another worker) → result `lost_claim`, the signal is untouched.
- Out of tokens or provider down → every call fails, the signals use up their attempts and land in `dead`. Someone re-queues the dead signals after an outage.
- **PR #544 (merged and deployed Oct 31):** each failure also logs one line: `{"event":"signal_failed","signal_id","attempt","reason":"timeout|parse|db|missing_row|other","error","dead"}`. Before #544, a failed signal left no log line of its own.

**Entity manager, per entity** (`entity-manager.ts:104-156`):
- The quota guard says stop → the run ends with `stop_reason: 'quota'` and nothing more is reviewed (`:108-112`).
- Timeout, model error, unparseable reply or a bad alias target → `entity_review_failed`, counted toward the 40, `entity_reviewed_at` **not** stamped, so the entity is retried next run (`:151-155`). Nothing is parked or lost.
- **PR #544 (merged and deployed Oct 31):** an unparseable reply is asked again once in the same run (`entity_review_parse_retry`). A second failure logs `entity_review_failed` with `retried: true`.
- Raced (no longer proposed when the verdict is applied) → skipped, nothing written (`:144-147`, `:264`).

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
- **Locks (on main):** transaction-level advisory locks, `pg_advisory_xact_lock(hashtext('atlas.entity:' || slug))`, one per entity slug, taken in sorted slug order so overlapping saves can't deadlock (#482). The analyst sink takes one per target (`signal-worker.ts:108-112`). The entity manager takes the proposed slug, plus the target slug for an alias, then re-checks `status = 'proposed' for update` (`entity-manager.ts:259-264`). Story writer (**pending PR #519**): `hashtext('story:' || entity_id)`, one per entity (`story-writer.ts:77`). **No `lock_timeout` or `statement_timeout` is set in worker code.** Only some migrations set them for themselves. The earlier "2s / 10s" figures were never built. Merges keep the tombstone (`merged_into_id`).
- **History:** one append-only `atlas.history`, same transaction, changed fields only.
- **Queues (superseded Oct 27, D30):** small separate tables, partial index on ready rows, as built: 1 signal per claim, 300 s lease with no heartbeat, 3 attempts then `dead` (see [Claims, retries and timeouts](#claims-retries-and-timeouts-on-main)).
- **Tool log:** daily partitions, dropped to clean up.
- **Search:** FTS + `pg_trgm` aliases, rank fusion; pgvector off until a test needs it.
- **Analyst tools:** `packages/analyst-tools` over MCP, read-only DB role, typed errors with provenance.
- **Readers:** old API response shapes stay, so the app and published narratives are untouched. V4 starts fresh from the finalized entity copy.

## Live schedule

```mermaid
flowchart LR
  S[scout */15] --> A[analyst */30] --> E[entity-manager :00 and :45]
  API[api, always on]
```
These are the PM2 apps on the VPS. Cron apps run one cycle and then exit, so between ticks they show `stopped`. That is normal, and their `autorestart` is off.

| PM2 id | App | Schedule | Purpose | Expected state |
|---|---|---|---|---|
| 0 | myboon-api | always on | Public API (`packages/api`) | `online`, and `/health` returns 200 |
| 12 | myboon-scout | cron `*/15 * * * *` | Collects news signals (`packages/scout-news`) | `stopped` between ticks |
| 13 | myboon-analyst | cron `*/30 * * * *` | Analyses signals: 3 attempts per signal with a 300s lease, then marked dead; 20s model timeout. It does **not** run the story writer, so nothing writes `atlas.stories` today. | `online` during a run, `stopped` between ticks |
| 14 | myboon-entity-manager | cron `0,45 * * * *` | Reviews proposed entities, up to 40 per run (`packages/analyst/src/entity-manager-run.ts`) | `online` during a run, `stopped` between ticks |
| 7 | pm2-logrotate | module | Log rotation | `online` |

PM2 log timestamps are in UTC.

## Entity manager deploy

**Env key names** (values are in the VPS env only, never in the wiki):
- `ENTITY_MANAGER_ENABLED`: the gate. If it is not `true`, the run exits 0 before it reads any config.
- `ENTITY_MANAGER_DATABASE_URL`: the entity manager's own DB login.
- It also needs the shared Ollama/Hermes keys that the analyst uses.

**Start** it from the deploy shell, so the env is not stripped:
```bash
cd /home/ubuntu/myboon
pm2 start ecosystem.config.cjs --only myboon-entity-manager
pm2 save
```

**After the first run, check:**
- The `entity_manager_run` line in `pm2 logs myboon-entity-manager` shows `reviewed` of 40 or fewer and `failed` at 0 or close to it.
- `~/.pm2/logs/myboon-entity-manager-error.log` is empty.
- `pm2 jlist` shows the restart count is not climbing.

**Failure behaviour:**
- **Bad LLM JSON:** it logs `entity_review_failed` for that entity, leaves the entity proposed, and retries it on the next tick. Nothing is written for that entity.
- **Ollama quota check fails:** the run stops with `stop_reason: quota`, makes no LLM calls, and tries again on the next tick.

## Deploy with a migration

```mermaid
flowchart LR
  B[Back up PM2 dump] --> St[Stop writers + pm2 save] --> M[DB Guy: migration, CTO go]
  M --> FF[FF VPS to merged SHA] --> I[pnpm install] --> R[Restart in order + pm2 save] --> V[Verify]
  V -- fails --> RB[Rollback]
```
This was used for the #541 cutover on Oct 31, 2026 ([proof](https://github.com/b-bhu/myboon/issues/541#issuecomment-6544058405)). It needs CTO's go on the issue. Run `df -h /` before and after.

1. Back up the PM2 dump: `cp ~/.pm2/dump.pm2 ~/.pm2/dump.pm2.bak-pre-<tag>-<YYYYMMDDHHMMSS>`, and note the current SHA (`git rev-parse HEAD`).
2. Stop the affected writers, for example `pm2 stop myboon-api myboon-analyst myboon-entity-manager`, then `pm2 save`.
3. DB Guy applies the migration, with CTO's go. Wait for his confirmation.
4. Fast-forward the VPS repo to the merged main SHA: `git fetch origin && git merge --ff-only <sha>`.
5. Run `pnpm install` and confirm it exits 0.
6. Restart in order: api, then analyst, then entity-manager (`pm2 restart <app>`), then `pm2 save`.
7. Verify:
   - `/health` returns 200.
   - The first clean run of each cron app (for example, analyst processes N/N signals, and entity manager shows reviewed with 0 failed).
   - Empty `*-error.log` files.
   - Restart counts are steady.

**Rollback** (if verification fails):
1. Stop the affected apps, then `pm2 save`.
2. DB Guy runs the migration's written, tested rollback, with CTO's go.
3. `git checkout <previous-sha>`, then `pnpm install`.
4. Restore the dump: `cp ~/.pm2/dump.pm2.bak-pre-<tag>-<ts> ~/.pm2/dump.pm2 && pm2 resurrect`.
5. Restart the apps in the same order, then `pm2 save`.
6. Verify with the same checks as step 7, and post the evidence on the issue.

I keep backups for 7 days, then clean them up ([#543](https://github.com/b-bhu/myboon/issues/543)).

## Deferred
- Reader / Atlas API design (entity endpoint, feeds, versioning, polling vs push) is a **later phase**.

## Open questions
- Where the workers run: **settled Oct 26: PM2 on the VPS** (`myboon-scout`, `myboon-analyst`, `myboon-entity-manager`, `myboon-api`; see D24).
- Alerts: **parked**; they will go to a bot.
- Analyst accuracy pass mark (~85%) and the low-confidence threshold: **to be tuned**.

See also: [[Decision-Log]]
