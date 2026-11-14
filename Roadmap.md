# Roadmap

Sprints and how they work: [[Sprint-Process]]. Decisions: [[Decision-Log]].

When Bucket asks **"where are we at?"**, answer from this page first (Sprint 3 current step), then open issues / VPS state as proof.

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

## Sprint 3 (Nov 13–27): latest updates
Goal: ship latest updates, the per-entity catch-up that replaces the legacy editor-draft and publisher (see D34, D43–D45).

- **Latest updates** — an editor job writes a short update per entity. Build tracked in [#623](https://github.com/b-bhu/myboon/issues/623) and sub-issues [#629](https://github.com/b-bhu/myboon/issues/629)–[#638](https://github.com/b-bhu/myboon/issues/638).

### Current pointer (update when the step changes)
- **Done:** entity manager (Nov 6) and pipeline restart (Nov 6); developing stories no longer expire after 7 days (#610, Nov 9); Feed home as a topic mosaic ([PR #616](https://github.com/b-bhu/myboon/pull/616), Nov 13).
- **Now:** latest updates ([#623](https://github.com/b-bhu/myboon/issues/623)) — eval set ([#629](https://github.com/b-bhu/myboon/issues/629)) waiting on Bibhu's labels; tables ([#630](https://github.com/b-bhu/myboon/issues/630)) ready to merge, not on prod.
- **Then:** dark run and go-live after the job is built; then client stitch.

_Pointer updated Nov 14, 2026._

Milestone: [Sprint 3](https://github.com/b-bhu/myboon/milestone/6) (due 2026-11-27).
