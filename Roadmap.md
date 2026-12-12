# Roadmap

Sprints and how they work: [[Sprint-Process]]. Decisions: [[Decision-Log]].

When Bucket asks **"where are we at?"**, answer from this page first (Sprint 5 current step), then open issues / VPS state as proof.

## Sprint 1 (Oct 15–28): V4 foundation
Goal: the full V4 foundation ready and every process running properly.
- Done: signal status and claims on `atlas.signals` — [PR #488](https://github.com/b-bhu/myboon/pull/488) (merged, migration applied to prod). See D30.
- In review (historical): Linker + Story — [#479](https://github.com/b-bhu/myboon/issues/479), [PR #490](https://github.com/b-bhu/myboon/pull/490). See D32.
- In review (historical): migration-history drift — [#491](https://github.com/b-bhu/myboon/issues/491), [PR #492](https://github.com/b-bhu/myboon/pull/492). See D33.
- Scout / analyst / entity-manager go-live moved into Sprint 2 (pipeline was held while entity matching was fixed).

## Sprint 2 (through ~Nov 11): pipeline live → narrative → client stitch
**Motto (Bucket, Nov 6 2026):** finish entity manager → restart scout + analyst + entity manager → editor-draft + publish narrative (wording will change; Bucket drives that talk) → client side stitches what we built. This whole arc completes in Sprint 2 — broad outcomes, not one issue per line.

### Ordered outcomes
1. **Entity manager done** ✅ — shipped Nov 6. ([#571](https://github.com/b-bhu/myboon/issues/571); grants already on prod via #585; VPS dry-run was held until Bucket says go.)
2. **Restart pipeline** ✅ — scout, analyst, and entity manager running on the VPS since Nov 6 (web reader stays off).
3. **Editor-draft + publish narrative** — moved to Sprint 3 as **Latest updates** (see D34, D43; [#623](https://github.com/b-bhu/myboon/issues/623)).
4. **Client stitch** — still ahead: put the built backend story into the app experience (feed / entity / act loop). Wallet & connection umbrella is [#590](https://github.com/b-bhu/myboon/issues/590) when that track starts; not a substitute for the stitch.

Milestone was [Sprint 2](https://github.com/b-bhu/myboon/milestone/4) (due 2026-11-11).

## Sprint 3 (Nov 13–27): latest updates (closed Nov 27)
Goal: ship latest updates, the per-entity catch-up that replaces the legacy editor-draft and publisher (see D34, D43–D45). Done: 105 items closed. The build was [#623](https://github.com/b-bhu/myboon/issues/623) with sub-issues [#629](https://github.com/b-bhu/myboon/issues/629)–[#638](https://github.com/b-bhu/myboon/issues/638), live since Nov 17. From Nov 23 the sprint also took the wallet one-screen work.

Milestone: [Sprint 3](https://github.com/b-bhu/myboon/milestone/6) (closed Nov 27).

## Sprint 4 (Nov 27–Dec 11): wallet (closed Dec 12)
Goal: wallet sign-in with the external wallet as the main account (D57), then the wallet app views and Portfolio.

```mermaid
flowchart LR
  A[#947 crash fix, merged] --> B[#948 SIWS sign-in, building]
  B --> C[Backup email and export page, not filed]
  D[#912 Home total, merged] --> E[Wallet one screen #714]
```

### Current pointer (update when the step changes)
- **Done:** crash fix [#947](https://github.com/b-bhu/myboon/issues/947) ([PR #949](https://github.com/b-bhu/myboon/pull/949)); Home total from the wallet summary [#912](https://github.com/b-bhu/myboon/issues/912) ([PR #945](https://github.com/b-bhu/myboon/pull/945)).
- **Now:** SIWS sign-in and EVM on opening Polymarket, [#948](https://github.com/b-bhu/myboon/issues/948) (`agent-ready`).
- **Then:** wallet one screen ([#714](https://github.com/b-bhu/myboon/issues/714)); Polymarket app view and trading issues already in the sprint; backup email and export page once Bibhu says it ships with #948.
- **Waiting on Bibhu:** Relay key ([#811](https://github.com/b-bhu/myboon/issues/811)); `workflow` token scope for [#897](https://github.com/b-bhu/myboon/issues/897).

_Pointer updated Nov 27, 2026._

Milestone: [Sprint 4](https://github.com/b-bhu/myboon/milestone/7) (closed Dec 12; 112 issues closed, 7 carried to Sprint 5).

## Sprint 5 (Dec 12–26): Go Beta (active)
Goal: Go Beta — complete all core functionalities bug-free and ship a build to the Seeker mobile store (Solana dApp Store).

Started Dec 12, 2026 after Sprint 4 closed (112 issues closed). All 7 open issues were carried forward to Sprint 5: #1141, #1097, #1087, #1042, #714, #446, #430.

Milestone: [Sprint 5](https://github.com/b-bhu/myboon/milestone/8) (due 2026-12-26).
