# Sprint 5 · CoinGecko integration

> This is the December 13 review snapshot. See [[Feed]] and [[Decision Log|Decision-Log]] D74–D76 for the subsequent Latest cards, Ticks, chart and Act behavior.

**13 December 2026** · [Draft PR #1263](https://github.com/b-bhu/myboon/pull/1263) · [Sprint 5 issues](https://github.com/b-bhu/myboon/milestone/8) · [Reviewed code](https://github.com/b-bhu/myboon/tree/acb4bb74bd5829bb3510f6d2a20ad063c323ae56) · [CI](https://github.com/b-bhu/myboon/actions/runs/49142548223)

This records what was tested at `acb4bb74`. The branch passed CI. The hosted API still lacked several new routes during verification. No production migrations, deployment, Story activation or intelligence restart took place.

## Start with a returning reader

1. Open [[Feed]] and save an update. Open its detail and come back to the same place. On an older server, a first-page 404 uses up to 30 legacy posts. That fallback has no pagination or inferred charts. Older bookmarks can fall outside this list. Other failures offer retry.
2. Use a published post with two verified assets. Compare appears only when the timestamps match. Drag Replay, check both prices and cumulative activity, then switch from At the time to Since update. A gap can leave an individual chart usable while comparison is unavailable.
3. Open the entity in Stories for current context. Check Calendar for earlier releases of the same series. A Meta earnings release belongs to Meta. A different macro series must never fill its history.
4. Tap SOL in Activity and check the mint in token detail, [[Apps]] and [[Wallet]]. Open a supported action without submitting. Go back and check reading position.

## How the data reaches the phone

| Area | Contract | Coverage limit |
|---|---|---|
| Asset shortlist | The API filters stablecoins, ranks by market cap and caches the first 100 eligible coins for 24 hours per process. Concurrent reads share a refresh. | Refresh happens on demand. Restarts and extra replicas can cause extra calls. The list grants no trading permissions. |
| Entity Manager and editor | Preserve manual pins and rank up to three relevant assets. The editor verifies relevance and measured moves against cited evidence. Publication freezes the chosen instrument and window. | The four explicit identities are BTC, ETH, HYPE and SOL. Other eligible IDs can use coin-level history. The app never derives a contract from a ticker. |
| Latest | `/latest-updates/timeline` supplies editorial intent. `/market/history` resolves closed observations. Replay activity is accumulated through the selected point. | A frozen window is reproducible only while provider history is available. Provider corrections can change values. Incomplete observations suppress Replay. Missing activity stays unknown. |
| Stories and Calendar | Visibility is independent of intelligence ingestion. Public Story markers follow the linked instrument. Calendar matches release series and retains reported facts when price history fails. | Story prices can use linked Hyperliquid perpetuals. SOL Replay uses the reviewed Orca SOL/USDC pool. These prices represent different instruments. |
| Activity | Heatmap and trade data cover a Solana sample. Trending searches measure attention. Category totals describe the global market. Transfers and trades are distinct. | Fear & Greed and US crypto ETF flows need approved source adapters with attribution and freshness rules. Both start disabled. |
| Act and Apps | `/feed/destinations` resolves supported actions. The client rechecks before routing. Preserve Phoenix and Polymarket execution. Keep Pacifica exit paths. | Exact pool and prediction links need reviewed mappings and valid current metadata. Orca, Raydium and Kamino are read-only. |
| Wallet | Use verified instrument IDs, deduplicate history and separate outside flows from performance. Show uncovered amounts and missing evidence. | History is bounded. Complete venue acquisition costs, collateral and historical whole-portfolio returns require additional evidence. |
| Android | Local Calendar reminders and a home widget support return visits. Widget modes are Latest, Calendar and Activity. | Remote alerts require verified device ownership, registration and a delivery provider. Delivery is disabled at bootstrap. |

## Rollout order

1. Review [the five new migrations](https://github.com/b-bhu/myboon/tree/acb4bb74bd5829bb3510f6d2a20ad063c323ae56/supabase/migrations) after the existing Latest body migration. Apply the 13 December files in order from `20261213130000` through `20261213170000` to a test database. Verify grants and undo behavior before production. [Rollback scripts](https://github.com/b-bhu/myboon/tree/acb4bb74bd5829bb3510f6d2a20ad063c323ae56/supabase/rollbacks) run in reverse dependency order. Check the release-series data-loss guard first.
2. Deploy the compatible API to a test environment. Verify actual provider entitlements for historical closes, pool trades and wallet data. Check a normal post, a multi-asset post and a missing quote. Verify `/orca/pools`, `/raydium/pools` and `/kamino/reserves` before distributing the app.
3. Point workers at the authenticated `/internal/atlas/editorial-assets` endpoint using `EDITORIAL_ASSETS_URL` and `EDITORIAL_ASSETS_TOKEN`. Review `ENTITY_MANAGER_ASSETS_ENABLED` separately from the paused intelligence pipeline. Keep secrets server-side. Only populate `FEED_REVIEWED_DESTINATIONS_JSON` for individually verified targets.
4. Review Story visibility with a service-role connection in `STORIES_REVIEW_DATABASE_URL`. Use `pnpm --filter @myboon/entity-manager stories-review report` and then `preview`. Model review needs the configured provider. Inspect the proposed outcomes before `apply --preview-digest <digest>`. Rerun the report. Activation via `atlas.activate_story_reviews` requires a separate decision and the current report digest. Never use a fallback that republishes hidden items.
5. Validate the release build on a device against that API. Exercise widget refresh, notification permissions, time-zone changes and account switching. Review wallet exits and transaction signing in a controlled environment before release. Keep unverified providers disabled.

## Verification record

- **Automated** — All 13 CI jobs passed, including PostgreSQL checks. Local checks included 293 mobile tests, 97 API Feed checks, mobile security and transfer tests, and API and Expo typechecks. Migration and rollback pairs were exercised in an isolated database.
- **Public data** — A shortlist read returned 100 unique entries using three upstream requests. The next read reused the cache. Anonymous venue discovery returned listings from all three Earn providers. Paid history and wallet access remain unverified.
- **Android guest** — A disposable x86_64 release build with a separate application ID opened a Bitcoin post, saved it and reopened it. Bitcoin Story context, Calendar, Activity to SOL, Apps and the Wallet connection prompt loaded. The older hosted API returned 404 for the new timeline and all three Earn routes. The legacy Latest fallback worked and Orca showed retry.
- **Android simulated data** — A separate temporary test bundle supplied SOL and BTC observations. Scrubbing Compare moved both prices and dropped the cumulative trade counts from 72 to 21. Since update showed the later window and 36 trades per asset. The simulated data is absent from the PR.
- **Still unverified** — Live Replay against the deployed backend, production Story cutover, authenticated portfolio results, actual signing and exits, launcher use, scheduled reminder delivery and remote push. No funds moved.

See [[Decision Log|Decision-Log]] D70–D73 for the product decisions. The issue checklists remain the acceptance criteria for merging and release.
