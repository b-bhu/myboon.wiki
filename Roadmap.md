# Roadmap

Sprints and how they work: [[Sprint-Process]]. Decisions: [[Decision-Log]].

## Sprint 1 (Oct 15–28): V4 foundation
Goal: the full V4 foundation ready and every process running properly.
- Done: signal status and claims on `atlas.signals` — [PR #488](https://github.com/b-bhu/myboon/pull/488) (merged, migration applied to prod). See D30.
- In review: Linker + Story — [#479](https://github.com/b-bhu/myboon/issues/479), [PR #490](https://github.com/b-bhu/myboon/pull/490). See D32.
- In review: migration-history drift — [#491](https://github.com/b-bhu/myboon/issues/491), [PR #492](https://github.com/b-bhu/myboon/pull/492), then part 2 (rename 4 atlas history rows). See D33.
- Scout go-live — [#471](https://github.com/b-bhu/myboon/issues/471), waits on [#476](https://github.com/b-bhu/myboon/issues/476).
- `myboon-analyst` on PM2 after PR #490 merges and the scout is live.

## Sprint 2: downstream rethink
Goal: rethink the downstream stages (`editor-draft` and publisher), since both are old. See D34.
- Scope set at the grooming call on Oct 28 at 8 PM IST.
