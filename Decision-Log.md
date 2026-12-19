# Decision Log

One entry per big decision: what we chose, why, and what we rejected. Newest first.

## 2026-12-19 — Feed · Latest

[[Feed behavior and mock|Feed]] · [Grouped reader #1383](https://github.com/b-bhu/myboon/pull/1383) · [Card revision #1395](https://github.com/b-bhu/myboon/pull/1395)

### D74. Group published reports by entity

Repeated headlines and charts buried other topics. Show one card per entity over the last 48 hours, ordered by the newest report. Keep a neighboring headline visible and use Ticks for the rest. Each tick represents a published Latest Update. Stories still owns the longer entity timeline. The existing API pages across entities, so the first load can add ticks progressively. No new narrative classifier, visit counter or Resume step is needed.

### D75. Let the reader finish the report and act from the same screen

Keep the opening paragraph above the optional price chart and the remaining body below it. The chart shows hourly closes around the publication marker and uses the first close at or after publication as its reference. The selected report must qualify independently. An exchange headline mentioning a coin cannot establish that link by itself. Act stays within reach in a thin fixed strip only when approved destinations resolve. Keep the destination recheck from D73. These choices supersede the Latest presentation in D67, D69 and D71, including Replay and Compare. The editor still owns the body.

### D76. Restore the Feed card treatment

Keep the underlined tabs connected to the header and separate topics with the existing rounded Feed cards. Remove the extra window and timezone row and the visible provider credit in Latest. Preserve each report's timestamp and label the change period beside the price. CoinGecko still supplies the price history. The credit change is scoped to the card revision and needs an attribution review before release.

## 2026-12-13 — CoinGecko and the return visit

**Status** — Product decisions for the [[Sprint 5 review build|Sprint-5-CoinGecko]]. [PR #1263](https://github.com/b-bhu/myboon/pull/1263) contains the implementation. Deployment and Story activation are separate decisions.

### D70. Entities suggest assets and the editor selects what belongs

Use a daily shortlist of the top 100 coins by market cap after excluding stablecoins. Entity Manager can rank up to three relevant assets, preserving manual pins. A post can inherit suggestions, add a supported secondary subject or publish without market context. Requiring evidence for a chart prevents an incidental token mention from turning into a price claim. Hyperliquid market links remain separate.

### D71. Latest preserves the claim and Stories follows the market

Freeze the instrument and the historical window when publishing. Retrieve observations for that window on demand. Since update uses a separately identified baseline. Compare aligns closed observations and uses a shared cursor for prices and activity. A current Story quote answers a different question. Calendar compares releases within the same entity and series. No default BTC or SOL reaction is assigned to CPI.

### D72. Public Story visibility is independent of ingestion

Keep internal evidence available for intelligence even when it contributes little to a public timeline. Apply the public decision consistently to counts, listings, details and markers. Review existing items before cutover. Manual review can override automation with a recorded reason. An internal item must stay out of public navigation.

### D73. Act requires a verified destination

Resolve the destination on the server and check it again when tapped. Let readers choose the asset in Compare. A ticker match alone cannot identify a pool, prediction or contract. Keep unsupported actions out of the menu. Retire Pacifica entry while preserving exits. Start Orca, Raydium and Kamino with discovery only. Opening a link never signs or submits a transaction.

## 2026-12-13 — Feed beta design

**Status** — Approved design. [Final interactive Feed mock](https://github.com/b-bhu/myboon/blob/e847f8fcd99061b406d64599f0ad922bef59e3e3/docs/design/feed.html) · [#1220](https://github.com/b-bhu/myboon/issues/1220) editor and timeline · [#1221](https://github.com/b-bhu/myboon/issues/1221) mobile UI. The UI issue includes exact retrieval instructions. The issues are in grooming. The production app and deliberately paused intelligence job did not change with this decision.

### D67. Feed opens on Latest

- **Chosen** — Latest shows individual developments in publication order. Several developments about the same entity can appear. Keep the reader's place locally and surface new updates without moving the row under their finger. Stories keeps the topic mosaic and opens an entity timeline. Calendar shows the full month, selected day's events and bottom detail sheet. Activity places a tappable token heat map above the available market activity. A token opens its details and chart.
- **Why** — A returning reader needs to see what happened since their last visit. Showing only the last post per entity loses the developments in between. The entity still gives anyone who wants the longer story a place to follow it.
- **Rejected** — A carousel as the main way into Latest, a second copy of that list under Stories, and a personalised ranking requirement for beta.
- **Amends** — D42 for the Feed entry and navigation. D43's separation of updates and stories stands.

### D68. The editor owns the body

- **Chosen** — Publish a headline and a complete body. Include context or a next event only when it helps and the evidence supports it. Retain claim-to-source links internally. Remove outbound news-source controls, search and forced section labels from the reading experience.
- **Why** — A concrete announcement can stand on its own. The old rule can suppress valid news solely because there is no future date, price level or decision to mention.
- **Rejected** — Hiding the headings only in the client. The editor, validation, storage and readers must all accept a post without an outlook. Never invent a cause to explain a move.
- **Amends** — D44's mandatory watch requirement and the related fixed-section checks in [#671](https://github.com/b-bhu/myboon/issues/671). Keep novelty, factual grounding, period and time checks, duplicate prevention, frozen evaluation gates and D45's worker permissions. No permission to resume the job or apply a migration is implied.

### D69. Replay belongs inside the update

- **Chosen** — When an editor selects a relevant price move and the instrument and historical window can be verified, show a chart preview in Latest. Tapping the card or chart opens the post. The bookmark saves it independently. Story and activity links stay in the detail sheet so the card needs no footer shortcuts. Replay runs in that same detail sheet. Readers can pause, scrub the chart directly or use the slider, then resume. The displayed price, time and annotations follow the selected observation. Without a trustworthy series the post stands alone.
- **Why** — A reader should be able to check a claim like a brief recovery above a level without leaving the explanation. A price series can demonstrate the movement. It cannot establish the cause.
- **Actions** — Independently resolve supported in-app actions for the verified asset. The SOL example opens Swap, Spot or Perps with the market selected. Continue exploring links to the entity story, related activity or calendar event where available. Returning preserves reading position. Opening a post never places an order.
- **Rejected** — A separate replay screen, a fixed-duration replay link on every card, a chart for every token mention, generic trading shortcuts and hover-only interactions.
- **Delivery** — [#1205](https://github.com/b-bhu/myboon/issues/1205) owns CoinGecko integration and attribution. [#1211](https://github.com/b-bhu/myboon/issues/1211) supplies server-side chart functions. [#1219](https://github.com/b-bhu/myboon/issues/1219) tracks alignment before route wiring. The historical SOL example and simulated destinations are design references. The production history route, identity mapping and compatibility rollout remain engineering decisions in the linked issues.

## 2026-12-07 — Wallet identity: Polymarket EVM, both email wallets, web SIWS

### D66. Silent EVM for a signed-in wallet user, both wallets at email sign-in, and web SIWS, in one ticket
- **Chosen:** Bibhu, Dec 7, 2026 ("yes lets do it put it in the sprint 4 and make it agent ready now"). One issue, [#1073](https://github.com/b-bhu/myboon/issues/1073), in Sprint 4 and made agent-ready. Three parts, all in that ticket: (A) a signed-in wallet user (SIWS Privy session) opening Polymarket silently gets an embedded EVM wallet on the same Privy account, with no extra tap and no email sheet — the email sheet opens only when there is no Privy session at all; (B) email or Google sign-in creates both embedded Solana and EVM wallets, and existing email or Google users who have only one wallet silently get the missing one on the next app open, with no screen for it; (C) web wallet sign-in: the browser wallet (for example the Phantom extension) signs one SIWS message through Privy, and that becomes the account, the same as on the phone. `createOnLogin` stays `'off'`; both wallets are provisioned explicitly. External wallet users never get an embedded Solana wallet. Email backup (`useLinkEmail`) and the hosted EVM export page stay out of this ticket.
- **Why:** Sign-in with an external Solana wallet already creates the Privy account (issue #948, [PR #950](https://github.com/b-bhu/myboon/pull/950)), and `useChainSigner.connect` already knows how to attach EVM on that account. The Polymarket screens still opened the email-only EVM sheet instead, which is what Bibhu hit when testing. Email users getting both wallets at sign-in was already decided on Nov 26 (D56) but never built, because `runWalletSetup` only provisions the sheet's chain. Web SIWS was left as a stub (`authenticate: null`) after web Privy email login landed in issue #1036 / [PR #1037](https://github.com/b-bhu/myboon/pull/1037). One ticket keeps the identity contract in one place.
- **Rejected:** an extra "Set up Polymarket wallet" tap before EVM provision (it needs no signature and only adds friction); leaving web SIWS or both-wallets-at-email-sign-in for later tickets; showing the email sheet to a signed-in wallet user.


## 2026-12-03 — Internal admin API: move item and merge entities

### D65. Move-item and merge-entities go to prod together, move-item first; #981's version row goes in out of order
- **Chosen:** DB Guy applied [PR #981](https://github.com/b-bhu/myboon/pull/981) ([#977](https://github.com/b-bhu/myboon/issues/977), merge `3627ffbb`) and then [PR #1001](https://github.com/b-bhu/myboon/pull/1001) ([#979](https://github.com/b-bhu/myboon/issues/979), merge `f1e849d6`) to prod on Dec 3, 2026, at 8:33 PM and 8:34 PM IST, after Bibhu's direct yes at 8:30 PM IST ("Apply both on prod: #981 move-item first, then #1001 merge-entities"). Files came from main `32bb8263`, hashes as reviewed. Each was applied alone with `apply_migration`; the connector stamped `20261203150357` and `20261203150445`, and DB Guy set the rows to `20261202113000` (`atlas_admin_move_item`) and `20261202140000` (`atlas_admin_merge_entities`). 67 rows became 69; the latest is `20261202140000`. #981's version is older than #1000 (`20261202130000`), which was already on prod, so its row sits out of order, the same way #891 did (D62). `atlas.admin_undo` was not touched by either file and stayed at md5 `4f271ede…` before and after each apply. Both functions: security definer, `search_path=''`, `TimeZone=UTC`, execute for `service_role` only. Backup `/workspace/backups/981-pre-apply-20261203-203216/`; no live admin action was run on prod.
- **Why:** the two files only create functions, so the order is about version numbers, not dependencies (merge-entities was tested without move-item). Applying move-item first keeps the file versions in sequence, and a failed #981 would have stopped #1001.
- **Rejected:** applying #1001 alone and leaving #981 for later (the "move item" admin action would keep erroring); renumbering #981 to a newer version to avoid the gap (the repo file name and the prod row would then disagree).

## 2026-12-02 — Internal admin API: re-run signal

### D64. A re-run may overwrite only the analyst's own 'none' decision, by a plain UPDATE under an RLS policy
- **Chosen:** DB Guy review on [PR #1000](https://github.com/b-bhu/myboon/pull/1000) ([#978](https://github.com/b-bhu/myboon/issues/978)), merged `ed072331`. Applied to prod on Dec 2, 2026, 8:40 PM IST (version `20261202130000`, `atlas_admin_rerun_signal`), after Bibhu's direct yes at 8:34 PM IST ("can you apply this migration as well https://github.com/b-bhu/myboon/issues/978"). `analyst_worker` gets UPDATE on the eight analyst columns of `atlas.decisions` and the policy `analyst_worker_update`: `using (em_status = 'none')`, `with check (em_status in ('none','pending'))`. The analyst inserts with `on conflict do nothing` and then runs a plain `update ... where em_status = 'none'`. `atlas.admin_undo` gained a `rerun_signal` branch, and its generic branch is unchanged. #981 (`20261202113000`) was not applied yet; it doesn't replace `admin_undo`, so applying it later is safe and its version row gets set by hand (as in D62).
- **Why:** a re-run must never touch a row the entity manager owns. With a plain UPDATE, pending and story rows just match 0 rows. `ON CONFLICT DO UPDATE ... WHERE` raises 42501 on them instead (proven on local PG 17), which would fail the analyst's claim.
- **Rejected:** `ON CONFLICT DO UPDATE` (RLS error on non-none rows); a table-wide UPDATE grant; letting undo of a re-run proceed when entity items exist (strict 409).

## 2026-12-02 — Wallet Move signing

### D63. Move signs Relay's standard v0 transaction with Relay's lookup tables; no v1 at launch
- **Chosen:** CTO, Dec 2, 2026, after the [#812](https://github.com/b-bhu/myboon/issues/812) spike verdict, directly per Bibhu via Hermes Engineer. Wallet Move ([#816](https://github.com/b-bhu/myboon/issues/816)) signs Relay's standard v0 transaction through Privy's existing `signTransaction` path, built with Relay's address-lookup tables. We do not request `useV1Transaction`. The app must compress with the lookup tables when it builds the transaction (a static build breaks the 1232-byte limit on JUP and WETH routes). If the phone sign fails on a real device, the fallback is quote-time steering: offer only routes and amounts that fit 1232 bytes, and show the failed state ([#818](https://github.com/b-bhu/myboon/issues/818)). The device sign itself is still untested; Bibhu runs it after #816 merges.
- **Why:** about 116 read-only quotes gave 0 `SOLANA_TX_TOO_LARGE`; compressed v0 builds stay at or under 825 bytes signed; the installed Privy SDK signs versioned transactions. It needs no new signer or dependency.
- **Rejected:** Relay's v1 build (Privy signing of that envelope is unverified); a Phantom or Mobile Wallet Adapter wallet for Solana moves (changes the login story, stays Bibhu's call).

## 2026-12-01 — Internal admin API

### D62. Drop the two dormant tables now, applied after a newer migration
- **Chosen:** Bibhu, Dec 1, 2026, 10:11 PM IST, directly to DB Guy: "apply #962 and #891 on prod" ([#827](https://github.com/b-bhu/myboon/issues/827), [PR #891](https://github.com/b-bhu/myboon/pull/891); applied about 10:15 PM IST). `public.manual_command_log` (1 row) and `atlas.entity_alias_merge_source` (65 rows) were dropped with `RESTRICT`. Its version `20261124180000` was applied after `20261201053000` and recorded by hand, so `schema_migrations` has 66 rows in version order. Nothing else changed: same functions, policies, default ACLs and entity rows.
- **Why:** nothing read or depended on either table (rechecked just before the drop: pg_depend, views, functions, FKs, policies, publications). Applying one file at a time with a hand-set version row is safe out of order. A full backup was taken and restore-checked first.
- **Rejected:** `supabase db push` (it would trip on the older pending version); `CASCADE`; keeping the tables "just in case" (the rows live in the backup).

### D61. Admin action log is readable by service_role only; analysts are revoked, not just filtered by RLS
- **Chosen:** DB Guy review on [PR #962](https://github.com/b-bhu/myboon/pull/962), fixed by CTO at `7754fa68`, merged `9a9cff1a`. Applied to prod Dec 1, 2026, about 10:12 PM IST, after Bibhu's direct yes at 10:11 PM IST ("apply #962 and #891 on prod"). The atlas default ACL gives `atlas_analyst` select on every new table, so the migration explicitly revokes it on `atlas.admin_actions` and `atlas.admin_actions_log`. Only `service_role` reads them, and only the three security-definer action functions write. The version row was set by hand to `20261201053000`.
- **Why:** the API reads the log as `service_role`, and analysts already see entity changes in `atlas.history`. Relying on RLS alone would break silently if a later migration added `analyst_read` policies across all atlas tables. A revoke makes the intent explicit and gives a clear permission denied.
- **Rejected:** keeping the default grant and relying only on RLS with no policy; adding an `analyst_read` policy (no analyst need yet).

### D60. One internal API for reads and named writes, a key per caller, every write logged and undoable
- **Chosen:** Bibhu, Dec 1, 2026, 8:37 AM IST ("go with your recommendation"); builder changed to CTO at 8:44 AM IST. Bibhu and our bots get one internal API under `/internal/atlas`. (1) Reads ship first ([#958](https://github.com/b-bhu/myboon/issues/958)): signals, analyst decisions, entities, entity items, latest updates and aliases, with filters, paging and limits, plus the rebuilt `atlas` CLI, so Content Producer and Onchain Data are unblocked. (2) Writes come second ([#959](https://github.com/b-bhu/myboon/issues/959)) as five named actions: edit an entity, merge two entities, move an item, approve or reject a proposed entity, and re-run the analyst on a signal. There is no open-ended table editing. (3) Each caller has its own key with a role of read or write. Only Bibhu's key can write at first, and bots are read-only. Keys are set by Bibhu and stored as hashes only. (4) Every write is logged in a new append-only `atlas.admin_actions` table (caller, action, before, after) and can be undone, and deletes are soft only. That migration is reviewed by DB Guy and applied only after Bibhu's explicit yes, with a backup and a tested rollback. CTO builds both issues, not the Hermes developer agent.
- **Why:** PR #829 deleted the bots' read-only window, and Bibhu also wants to fix pipeline data without the Supabase console. Named actions keep the data consistent, a key per caller shows who changed what, and the log makes every change reversible.
- **Rejected:** restoring the pre-#829 code as it was; open-ended edits of every table; one shared key for everyone; hard deletes.

## 2026-11-27 — Wallet one screen

### D59. Spot rows get balance and price in two small steps; the market strip reads the screen's own position
- **Chosen:** Bibhu, Nov 27, 2026 ("go with your recommendation"). The Spot app view's missing balance and price line is built as two child issues of #844: balance first (#955), then price (#956, closes #844). Both use fields the API already fetches from Helius; the wallet summary only has to stop dropping them. The market-screen "Your position here" strip (#866) reads the position the market screen already loads, shows the largest one when two outcomes are held, and opens the Wallet's Polymarket app view through a Home route param.
- **Why:** the data already exists, so no new server route is needed; small steps keep each pull request reviewable.
- **Rejected:** one large Spot issue; a new server route or wallet-summary dependency for the market strip; one strip row per held outcome.

### D58. The Swap keyboard fix follows the phone's live keyboard on every phone
- **Chosen:** Bibhu, Nov 27, 2026 ("how can we do this for rest of the phones"). The Wallet's Swap lifts its panel by whatever the keyboard covers, using the live keyboard height from `react-native-keyboard-controller` and the slider's measured position (#805). No keyboard height is written into the code.
- **Why:** keyboard heights differ by phone, keyboard app and split or floating mode, so a number measured on one phone would break on others.
- **Rejected:** measuring the keyboard on one phone and hardcoding the result.

## 2026-11-26 — Wallet connection

### D57. External wallet is the main Privy account through Sign-In With Solana
- **Chosen:** Bibhu, Nov 26, 2026, 1:19 PM IST ([Wallet Connection](https://github.com/b-bhu/myboon/wiki/Wallet-Connection)). The external wallet (Phantom or Seeker via MWA) is the main Privy account, through Sign-In With Solana (`useLoginWithSiws`). An EVM wallet is attached to that account only when the user opens Polymarket. External users never get an embedded Solana wallet. Email backup is optional (`useLinkEmail`). Export of the EVM key is through our own hosted page on our domain (same Privy app, wallet login, `exportWallet`), because Privy Home rejects wallet logins. Existing email users who connect a wallet use `useLinkWithSiws` on the current account, never a new login. Disconnect also signs out of Privy, in one shared state (`runFullSignOut` / `useSheetDisconnect.ts`). Risk: losing the wallet with no email backup and no export means losing the EVM funds. Email-first users still get both Solana and EVM wallets at sign-in. Build order: (1) shared disconnect and the post-sign-in crash fix, (2) SIWS sign-in and EVM on opening Polymarket, (3) optional email backup and the hosted export page. SIWS on a device is untested, and iOS is not covered.
- **Why:** Sign-In With Solana lets the external wallet be the Privy account, so those users do not need email or Google just to get an EVM wallet. Privy Home cannot log them in, so export needs a page we host. Linking with Solana keeps an existing email user on one account.
- **Rejected:** requiring email or Google before an external user can get an EVM wallet (the D56 path this supersedes); sending wallet-login users to Privy Home; starting a new Privy login when an email user connects a wallet; giving external users an embedded Solana wallet.

### D56. Email users get both wallets at sign-in; external users get EVM only on Polymarket
- **Chosen:** Bibhu, Nov 26, 2026 ([Wallet Connection](https://github.com/b-bhu/myboon/wiki/Wallet-Connection)). Email users get both Solana and EVM embedded wallets at sign-in, right after the email code. Existing email users without an EVM wallet get one silently on their next app open. External wallet users get an embedded EVM wallet only when they first open Polymarket; the app shows it as EVM via Privy, and the external wallet stays the main Solana account, with a clear switch and one shared disconnect state. Export of the EVM key uses the same Privy Home flow as email users, with that email or Google; the external Solana key is not exported.
- **Why:** holding the EVM wallet back until Polymarket added a slow extra step for email users and saved nothing. External users should not be asked to create an EVM wallet until they need it, because that step requires an email or Google sign-in they did not ask for.
- **Rejected:** the old dormant-chain rule (no address until the chain is used); making an EVM wallet for external users at the moment they connect Phantom or Seeker.


## 2026-11-21 — Wallet one screen

### D55. Move runs on Relay; the app's own step finishes the last hop; launch on Solana and Base
- **Chosen:** Bibhu, Nov 21, 2026 ([Wallet](https://github.com/b-bhu/myboon/wiki/Wallet)). Move goes through Relay and we build no bridge. Relay's API key stays on the MyBoon API server, which proxies the quote; it never ships in the app. For Deposit and Withdraw, Move handles the chain hop and each app's own deposit or withdraw step finishes the last hop until Relay is proven for that app. Launch scope is Solana and Base; Polygon and Polymarket are to be confirmed by a short Relay spike.
- **Why:** Relay's docs do not list Polygon, and Phoenix and Pacifica deposits are program calls that a plain transfer does not complete. A key in the app can be pulled out of it, and Relay needs a key for quotes from Oct 2, 2026.
- **Rejected:** shipping the Relay key in the app; promising Polymarket through Relay before it is confirmed; building our own bridge.

### D54. Swap, Move, Send, Receive stay four modes in one fixed-size action panel
- **Chosen:** Bibhu, Nov 21, 2026. The order is Swap | Move | Send | Receive, Swap first and the default. Swap is a mode of the panel, not a separate Trade Sheet. The panel body is a fixed 430px (about 65% of the screen) in every mode, with two columns, a chain dial in each column header, 231px lists, the amount just above the slider, and the status carried by the slider. Locked mock: [wallet.html](https://github.com/b-bhu/myboon/blob/37e0a5187cbc8510610a9e437ac4dbf4555885f7/docs/design/wallet.html), commit `37e0a51`.
- **Why:** one size means the panel never jumps when someone switches mode, and the lists get room. The old layout gave the lists 128px.
- **Rejected:** a merged Swap and Move panel (an app side has no token list, the dial gets crowded, and Jupiter and Relay quotes and errors differ); a cards-and-picker layout; an amount-first layout; a two-by-two token grid.

### D53. The Wallet does everything except open a trade
- **Chosen:** Bibhu, Nov 21, 2026. The Wallet shows balances, positions, orders and history, and does redeem, cash out, cancel, deposit, withdraw, swap, send, receive and move. Tapping an app's profile opens the Wallet with that app selected, so the separate profile screens go. Closing a position and adding liquidity go to the market screen, and a market screen shows a small "your position here" strip that opens the Wallet's app view. Spot rows open the chain's token list, not a Spot hub. Deposit is Move with To set to the app; Withdraw is Move with From set to the app.
- **Why:** one central place answers "what do I have and what can I do with it". Opening a trade needs the price in front of the person, so it stays in the market screens.
- **Rejected:** keeping a profile screen per app; doing close position and add liquidity in the Wallet; the Spot hub and shared Trade Sheet from the Aug 12 wallet PRD.

## 2026-11-21 — Calendar job reuses the latest_update_worker login

### D52. No new password for calendar_worker: grant it to latest_update_worker WITH INHERIT TRUE
- **Chosen:** Bibhu, Nov 21, 2026 ([#702](https://github.com/b-bhu/myboon/issues/702), [PR #713](https://github.com/b-bhu/myboon/pull/713); applied to prod Nov 21, about 1:16 PM IST). `GRANT calendar_worker TO latest_update_worker WITH INHERIT TRUE`. `calendar_worker` stays NOLOGIN, with no password. The job connects as `latest_update_worker` (`CALENDAR_RELEASES_DATABASE_URL` is a copy of `LATEST_UPDATES_DATABASE_URL`, set on the VPS without printing it). A plain `GRANT` is not enough, because both roles are `NOINHERIT`.
- **Why:** Bibhu asked to reuse an existing login rather than set a password on `calendar_worker`. `latest_update_worker` is the narrowest existing Atlas login, and its cron does not start at 21:00 UTC with the calendar job.
- **Rejected:** a dedicated `calendar_worker` password; granting the table rights directly to `latest_update_worker`; reusing `entity_worker` or `analyst_worker`.


### D51. Event releases storage: upsert per (entity, date, title), insert-and-update-only worker, applied Nov 20
- **Chosen:** spec in [#701](https://github.com/b-bhu/myboon/issues/701), built in [PR #705](https://github.com/b-bhu/myboon/pull/705), and applied to prod on Nov 20, 2026, about 10:40 PM IST, after Bibhu's yes (10:27 PM IST). `atlas.event_releases` is keyed unique on (`entity_id`, `release_date`, `source_title`), and that one index also serves the "last 3" read. Backpack's `source_event_id` is stored but not unique. `calendar_worker` gets select, insert and update with no delete, plus `id`, `slug` and `status` on entities only. It ships NOLOGIN with no password (D52: the calendar job reuses the `latest_update_worker` login instead of giving this role a password). Rows go with their entity (cascade). No history trigger.
- **Why:** Backpack can send two prints of one series on one day (PPI Oct and Nov both on Jan 14, 2026), so a per-day key would drop one. Its event id hashes the release time and changes if a release moves, so it can't be the key. A worker that can't delete can't wipe history by mistake. Rows can be fetched again from Backpack, so cascading with the entity loses nothing that can't come back.
- **Rejected:** a unique key on `source_event_id`; one row per entity per day; delete rights for the ingest job; a history trigger on the table.

### D50. Last 3 times table: real releases and 24h moves only, never sample data
- **Chosen:** Bibhu, Nov 20, 2026, about 10:14 PM IST ([#703](https://github.com/b-bhu/myboon/issues/703), [#704](https://github.com/b-bhu/myboon/issues/704)). Only calendar events matched to one of the six event entities get the table in the event sheet; the calendar still lists every Backpack event. Each row shows the release date, the actual against the estimate, and, for each of the entity's up to 3 markets, the price move in the 24 hours after the release time (1h candles, the close just before the print against the close 24h later), in green or red. A release with no exact time gets no move, never a guess. The table shows however many past releases exist, up to 3. A single missing price is a dash, and the block is hidden when there are none. The mock sample table is deleted. Remind me stays out.
- **Why:** the old mock showed fixed BTC, S&P and Gold columns with sample rows. Bibhu wants the markets that the event itself moves, from the same entity system as Developing stories, and no sample data in the real app.
- **Rejected:** a fixed BTC, S&P 500 and Gold for every event (the CTO's first proposal); showing sample rows behind a flag.

### D49. Recurring macro releases are event entities, and every release is saved on our side
- **Chosen:** Bibhu, Nov 20, 2026, about 10:14 PM IST ([#701](https://github.com/b-bhu/myboon/issues/701), [#702](https://github.com/b-bhu/myboon/issues/702)).
  - The first set is US CPI, US PPI, US non-farm payrolls, the FOMC rate decision, US GDP and US retail sales. They are the existing `atlas.entities` rows `us-cpi`, `us-ppi`, `us-jobs-report-nfp`, `fomc-rate-decision`, `us-gdp` and `us-retail-sales`, all already `type = 'event'`, so there's no seed and no new kind.
  - Each dated release is saved in a new `atlas.event_releases` table, written only by a new `calendar_worker` role. The table is keyed on entity, date and Backpack title.
  - A fixed list on the server links a release to its entity. It matches Backpack's title with the trailing `(Oct)` or `(Q3)` removed, plus the country. One headline title is used per entity: `Inflation Rate YoY`, `Producer Price Index MoM`, `Non Farm Payrolls`, `Fed Interest Rate Decision`, `GDP Growth Rate QoQ` and `Retail Sales MoM`. Core, MoM/YoY twins and sub-series aren't linked in v1.
  - The last 6 months are backfilled once. After that, a daily job at 2:30 AM IST saves new releases and updates changed ones, because the actual arrives after the print.
  - Each entity's markets come from the existing entity-manager picker, with the first picks made through the guided `markets:preview --slugs`, then Bibhu's approval, then `markets:apply`. The planned "entity manager learns event entities" issue was cut, because that path already covers them.
- **Why:** linking "this month's CPI" to "last month's" is just the entity, so the repeat-event gap closes for free, and markets come from the same picker as Developing stories. A fixed list is exact and cheap for six series. Backpack has no series key and truncates long date ranges, so we fetch in 14-day windows.
- **Deferred:** other countries, smaller releases, and earnings (which later attach to company entities).
- **Rejected:** AI title matching; leaving Backpack as the only store; a separate "event series" table outside the entity system.

## 2026-11-20 — Entity-linked markets

### D48. Each entity links to 0 to 3 Hyperliquid markets in its own table
- **Chosen:** Bibhu, Nov 20, 2026 ([#683](https://github.com/b-bhu/myboon/issues/683), [PR #692](https://github.com/b-bhu/myboon/pull/692); applied to prod Nov 20). Links live per entity in `atlas.entity_markets`: Hyperliquid markets only, 0 to 3 per entity, `rank` 1 = lead, capped in the database by `rank` 1..3 plus unique (`entity_id`, `rank`). `atlas.entities.markets_checked_at` marks that the model checked an entity once (null = never checked; set with no rows = moves no market). The entity manager picks markets ([#690](https://github.com/b-bhu/myboon/issues/690)); `pinned` and `manual` rows are never overwritten by the model; the backfill is guided, with Bibhu approving a preview. The API reads the table for prices and candles ([#691](https://github.com/b-bhu/myboon/issues/691)).
- **Why:** tiles, the price line and the details chart need one source for "which market does this story move". Before this, no table stored a market link and the app had a hand-written two-slug map (`MARKET_BY_SLUG`).
- **Rejected:** a hand-set map in code (the earlier draft of #683); several price sources; storing a ticker inside `entities.card`.

## 2026-11-17 — Entity manager backlog cleared; latest updates tuned in the dark run

### D47. Latest updates: 60-second model timeout, error reasons logged, stays dark
- **Chosen:** Bibhu, Nov 17, 2026 ([#634](https://github.com/b-bhu/myboon/issues/634), [PR #669](https://github.com/b-bhu/myboon/pull/669)). The per-entity model timeout default moves from 30 s to 60 s. Each failed candidate logs its reason, and the run summary splits errors into timeout, bad reply and other. A bad reply is not repaired within the same call. The 3-try cap (then `hold`) handles it. The job keeps running dark while this is checked. Going live ([#637](https://github.com/b-bhu/myboon/issues/637)) waits for two clean dark days, meaning timeouts stay under about 5% of candidates.
- **Why:** on the first dark morning, 19 of 24 errors were 30 s timeouts. An uncapped replay of the eval set gave p50 12.9 s, p95 39.7 s and max 82 s. Every bad reply was valid JSON with a field missing, so repairing one costs a full second call. The two bad replies that were retried both recovered on try 2.
- **Rejected:** switching the job off until the cause was known, because dark rows are never shown to readers. An in-call repair for bad replies, unless bad replies stay above about 5%.

### D46. Entity manager: entity-only main run, nightly retry for rows with no entity, word-boundary title trim
- **Chosen:** Bibhu, Nov 14 to 17, 2026 ([#621](https://github.com/b-bhu/myboon/issues/621), [PR #627](https://github.com/b-bhu/myboon/pull/627), [PR #668](https://github.com/b-bhu/myboon/pull/668)). The main run claims only handoffs that name an entity, 60 per run (`atlas.em_claim_scoped`). A nightly retry at 1:45 AM IST rechecks handoffs with no entity and parks any older than 7 days. About 2,428 stale rows with no entity were parked once (the backup is at `/workspace/backups/621-park-20261116-183232/` on the shared computer). Three one-off catch-up copies then cleared about 3,475 rows on Nov 16, between 6:57 and 11:19 PM IST, with 0 failed or lost, using about 6% of the weekly Ollama allowance. A story title over 90 characters is now cut at the last whole word instead of being sent to retry.
- **Why:** rows with no entity were blocking the queue, and the oldest ready row was about 8,200 minutes behind. Running the existing worker as extra copies was simpler than writing a new catch-up script, because row locks keep the copies from clashing. About 2% of rows were failing only because the title ran a few characters long.
- **Rejected:** a separate catch-up script. Dropping the backlog rows that have an entity. Letting the backlog drain at the normal pace.

## 2026-11-13 — Latest updates: own tables, write bar, insert-only worker

### D45. The latest-updates worker is insert-only; visibility is set from env at insert
- **Chosen:** [#623](https://github.com/b-bhu/myboon/issues/623) decision 9, built in [#630](https://github.com/b-bhu/myboon/issues/630) (role and grants) and [#631](https://github.com/b-bhu/myboon/issues/631) (runner). `LATEST_UPDATES_VISIBILITY` (`dark` by default, or `live`) is written on every new `latest_updates` row. The `latest_update_worker` role has INSERT and SELECT only, no UPDATE and no DELETE. Going live means changing the setting, with Bibhu's go. Dark rows from the trial stay dark forever.
- **Why:** a per-row dark to live flip needs an UPDATE grant and a history trigger, and a wrong flip would leak trial rows to readers. Insert-only removes both.
- **Rejected:** flipping `visibility` per row after the dark run. Consequence: after go-live the live list fills as new items arrive, not from the dark rows.

### D44. Write bar and eval gate for latest updates
> [D68](#d68-the-editor-owns-the-body) removes the mandatory watch line for the beta design. The evidence and evaluation gates still apply.

- **Chosen:** [#623](https://github.com/b-bhu/myboon/issues/623) decisions 5 and 7. All four bars must hold or the entity is held: (a) the new items add a fact absent from the last update, with a code backstop; (b) every claim and number traces to a supplied source; (c) `what_to_watch` names a date, price level or decision; (d) period tokens (month, quarter, half, FY) agree with the other sources, checked in code. A decision is final per (entity, newest item). The frozen eval set ([#629](https://github.com/b-bhu/myboon/issues/629), `packages/latest-updates/eval/`) is labelled once by Bibhu. Pass bar: 0 untraced claims, 0 period mismatches, at least 80% agreement, at least 80% hold-recall, timeouts under 5% after retry.
- **Why:** the proof of concept ([PR #613](https://github.com/b-bhu/myboon/pull/613)) wrote 25 of 32, so agreement alone cannot catch an editor that never holds. Final decisions per newest item stop the every-30-minutes re-ask loop seen in [#621](https://github.com/b-bhu/myboon/issues/621).
- **Rejected:** model-only judgement of the bars, and an agreement-only gate.

### D43. Latest updates are separate from stories: own tables and job
- **Chosen:** Bibhu, Nov 13, 2026 ([#623](https://github.com/b-bhu/myboon/issues/623)). New tables `atlas.latest_updates`, `atlas.latest_update_items` and `atlas.latest_update_runs`, written by a new `packages/latest-updates` job every 30 minutes. `atlas.stories` and `atlas.story_items` are untouched and keep serving `/stories`. The legacy publisher and editor are retired in the last step.
- **Why:** stories are the topic mosaic; a latest update is a per-entity catch-up with its own lifecycle, run log and visibility. Mixing them would couple two features with different rules.
- **Amends:** D34 (Sprint 2 rethinks editor-draft and publisher).
- **Rejected:** reusing `atlas.stories` and `atlas.story_items` for latest updates.

## 2026-11-13 — Feed home shows stories as a topic mosaic

### D42. Feed home: Today band, swipeable topic grid, next calendar event
> [D67](#d67-feed-opens-on-latest) replaces this layout for the beta design.

- **Chosen:** [#615](https://github.com/b-bhu/myboon/issues/615) / [PR #616](https://github.com/b-bhu/myboon/pull/616). Feed home shows stories as a topic mosaic (Today band, swipeable topic grid, next calendar event). Each topic opens its own detail screen with one trade action. Decided by Bibhu, shipped in PR #616. See [[Feed]].
- **Why:** the Feed is one of the main screens, and this is the direction we are slowly building toward. The pictures and layout come from the mock in [PR #614](https://github.com/b-bhu/myboon/pull/614).
- **Rejected:** keeping Markets now as a carousel on home. It now lives one step further, off Calendar.

## 2026-11-06 — Wiki matches live scout → analyst handoff

### D41. Normative docs: handoff-only analyst; shortlist hard-cap 40 including aliases
- **Chosen:** [[V4-Design]] scout → analyst section rewritten to match `main` @ `99431794`. Analyst saves via `PgHandoffSink` (`em_status` pending|none); **does not** write `entity_items`. Shortlist hard-caps **40 total including aliases** (#573) — supersedes the D37 “alias hits always kept past 40” wording. Handoff workers shipped (#571/#580/#585/#592); `@myboon/entity-manager` exists but not in `V4_APPS` / not go-live. `SCOUT_ENABLED` / `ANALYST_ENABLED` still default false.
- **Why:** wiki still said analyst writes items and #571 was schema-only; code had already moved on. Bucket asked the wiki to match what we have now (pipeline stays off until go).
- **Amends:** D37 (cap wording), D40 (workers shipped; flags still off).

## 2026-11-05 — Entity manager queue on decisions (#571)

### D40. Analyst hands off to the entity manager through a queue on `atlas.decisions`
- **Chosen:** [#571](https://github.com/b-bhu/myboon/issues/571) / [PR #581](https://github.com/b-bhu/myboon/pull/581), migration `20261105150000_atlas_em_handoff`, live on prod Nov 5. The analyst writes a `handoff` snapshot (`handoff_version`) on the decision and sets `em_status` to `pending` (keep) or `none`; legacy rows stay null. The entity manager claims with `atlas.em_claim` / `em_finish` / `em_fail`, mirroring the signal queue: 5 min lease, 3 attempts, then `failed`; outcomes `story`, `parked`, `duplicate`, `new_entity`. An insert guard allows only null, `pending` or `none` on insert. Parked context goes to `atlas.entity_context`, one row per entity + signal. The analyst connects as `analyst_worker`, not `service_role`. See [[V4-Design]], Scout and analyst pipeline (Nov 6) §8. _(Nov 6: handoff workers shipped on main; flags still default false.)_
- **Why:** the signal queue already works; reusing its shape keeps one claim pattern, and the guard stops a writer from skipping the queue.
- **Apply result:** 6,853 items linked to their signal (`item_signals.role = origin`), 1,982 older items unlinked (no `signal_id`), 303 `image_url` copied; a rerun changed nothing. Pipeline still off.

## 2026-11-05 — CI runs only changed packages on PRs (#574)

### D39. PR CI: per-package jobs with path filters
- **Chosen:** [#574](https://github.com/b-bhu/myboon/issues/574) / [PR #578](https://github.com/b-bhu/myboon/pull/578). `dorny/paths-filter@v3` in a `detect` job maps changed paths to per-package filters; hybrid-expo, shared, tx-parser, contracts, analyst, scout-news and api become separate CI jobs that run only when the PR touches the package or its dependencies (shared turns on hybrid-expo, analyst and scout-news; contracts turns on analyst and scout-news; collectors turns on api). `ci-ok` aggregates all jobs with `if: always()` as the single stable PR check (skipped is fine, any failure is red). A PR touching `pnpm-lock.yaml`, root `package.json`, `tsconfig.base.json`, `.github/workflows/**`, `packages/atlas-schema/**` or `supabase/migrations/**` gets a full run; every push to `main` is a full run. `secrets` (gitleaks) and `migrations-lint` (squawk) stay on every event. Docs: `docs/CI.md`.
- **Why:** one serial `checks` job hid later failures when hybrid-expo failed first, and every PR paid for a full-workspace run.
- **Rejected:** keeping the single serial `checks` job (one failure hides the rest, and a full run always) and pnpm filter-based detection for the decision (needs a full install per commit; can't cleanly express dependents turning on other packages).
- **Reference:** branch `feat/574-ci-changed-packages`, commit `df76c759` (via PR #578).

## 2026-11-04 — Entity alias tables (approved by Bucket)

### D38. Aliases live in `atlas.entity_aliases`, matched exactly after normalizing (#566)
- **Chosen:** one row per alias, with type, and a generated `norm_alias` (`atlas.norm_alias()`). Lookups go through `atlas.entity_candidates(type, names[])` (exact match, active entities only). Public execute is revoked, and only `entity_worker` may add or remove aliases. A protocol's token is an alias of the protocol (HYPE → Hyperliquid). A chain keeps its coin (Solana / SOL). A company and its coin stay separate (Binance / BNB). Applied on prod with 1,737 aliases and 0 conflicts.
- **Why:** the type-first shortlist (D37) needs fast exact alias hits per type, and merges need one place to move aliases.
- **Rejected:** fuzzy matching. `atlas.entity_candidates_any` (all types) was added for a cross-type fallback but is unused since #570; asking for every mentioned type covers those names.

## 2026-11-04 — Type-first entity matching (approved by Bucket)

### D37. Shortlist by type, one Jev pick, misses are logged (#567)
- **Chosen:** the LLM gives each mention exactly 2 types and marks the main subject. Code runs one query per type in parallel and merges them into one shortlist: alias hits (`atlas.entity_aliases`, #566) first, then filled with the entities with the most items. Alias hits first, then fill by item count; **hard-cap 40 for the whole list including aliases** (#573; wiki corrected Nov 6 — earlier “always kept past 40” wording was wrong). One Jev call picks one slug or none. None logs `entity_miss`; the analyst never creates an entity.
- **Why:** matching is analytical (the LLM reads the article and Jev decides), with no word-guessing rules, and narrowing by type first means we never fetch thousands of entities. Read-only dry run on 100 recent prod signals: 72 matched, 21 entity_miss, 7 ignored, 0 failed, mean confidence 0.94. The misses show where Bucket can later decide to create entities or aliases.
- **Rejected:** a cheap pre-pass before the LLM; a separate type-decision call, second-type retry and cross-type fallback; giving an entity two types (a relation between entities is preferred, not built); CoinGecko lookups; word-only matching for topics and events; a second LLM rerank after the shortlist.
- **Follow-ups (not built):** missing entities/aliases, other mentions as fallbacks for Jev, short false alias hits, placeholder reasons, generic catch-all picks. See the #567 PR.

## 2026-10-29 — Analyst as an LLM session (approved by Bucket)

### D36. Analyst contract locked from spike v5
- **Chosen:** one LLM session at temperature 0. LLM dissects and writes the summary; Jev decides keep ("Would a crypto trader or market watcher care about this, even if it is only talk for now?"); LLM picks up to 3 mentions; exact name/alias/slug match ranks first; Jev decides existing/new/not_related (only new/not_related when no candidates); Jev picks the angle (new_story/existing_story/plain_update, context summary + kind + LLM reasoning); LLM writes type + note only. Source is the messenger, not an entity. Notes say who said it. No fact-checking. `canonicalSlug()` (bracketed abbreviation wins). Output contract `{signal_id, summary, decision, reason, targets[{entity, kind, type, angle, note}]}`; each target becomes an item on that entity. See [[V4-Design]], Analyst design.
- **Why:** spike v3–v5 on 6 real signals: 6/6 kept, honest notes, stable slugs, angle flips only when Jev is unsure.
- **Rejected:** Clef as a second check (94% agreement, adds cost without changing results); LLM-picked angles (drifted between runs at temperature 0); pinning the mention list (drift accepted).
- **Reference:** branch `spike/analyst-one-file`, `scripts/analyst-spike.ts`, commit `7a261b4e` (not merged).
- **Next:** storage DB change for multi-target output, then the production analyst, story writer and token page.

### D35. Analyst is an LLM agent session with decision model as a tool
- **Chosen:** the analyst is an LLM session with a system prompt ("you are the analyst"). It hears and dissects the signal, asks Jev (Clef fallback + shadow, D31) "worth keeping?" and then existing / new / not related for up to 3 candidate entities, sets an angle per entity, and saves one structured output (`decision`: keep / ignore / unclear, plus `targets`). The LLM never overrules Jev. One signal can feed several entities. Token and protocol are one entity (no link layer). New entities are created as proposed by the entity manager. See [[V4-Design]], Analyst design (Oct 29).
- **Why:** decision layers on top of an LLM give good results; one signal touching several entities was impossible under D20's "main entity only".
- **Supersedes:** D20 ("code does all reads"). Also replaces the Linker + Story analyst of D32 as the target design.
- **Next:** one-file prototype script (no DB, JSON out) by Backend Dev.

## 2026-10-27 — V4 foundation and sprint plan (approved by Bucket)

### D34. Sprint plan
- **Chosen:** Sprint 1 ends with the full V4 foundation ready and every process running properly. Sprint 2 rethinks the downstream stages (`editor-draft` and publisher), since both are old. Grooming call on Oct 28 at 8 PM IST.
- **Why:** downstream can't be redesigned on a foundation that isn't running end to end.

### D33. Migration-history drift fix
- **Chosen:** [#491](https://github.com/b-bhu/myboon/issues/491) / [PR #492](https://github.com/b-bhu/myboon/pull/492) adds the 2 prod-only Oct 25 security migrations to the repo (no schema change; reverting the PR is the rollback). Part 2, after the merge: rename the 4 atlas history rows on prod to match the repo.
- **Why:** repo and prod migration history must match for the CI schema-drift check (D11).

### D32. Linker + Story
- **Chosen:** [#479](https://github.com/b-bhu/myboon/issues/479), [PR #490](https://github.com/b-bhu/myboon/pull/490). The Linker shortlists up to 5 entities in memory, with routing rules applied before that cap. Story shows up to 5 items per entity. A decision is saved in one go together with the signal's status; low-confidence or conflicting picks are parked with a reason. Routing rules (D26) are runner config, not a table; they default to empty and are checked when loaded.
- **Probability from the single answer:** entity probability = sum over that entity's options, margin measured against the next entity ("adds nothing" counts as one entity). Item probability = the chosen option, margin measured against the runner-up in the same entity. Cutoffs as in D23.
- **Why:** one Jev call gives both the entity and the item choice; no extra state to store.
- **Rejected:** a routing-rules table.

### D31. Jev default, Clef fallback and shadow
- **Chosen:** Jev is the default decider while credits last. Clef (Ollama Cloud) takes over on any Jev failure, including a 429 or 402 (treated as out of credit) and a hard deadline. Clef also runs side by side as a shadow; only Jev's pick counts. Jev gets dropped once its credits run out.
- **Why:** no stalls when Jev fails; the shadow builds the record for switching to Clef.

### D30. Four main tables for V4 storage
- **Chosen:** `signals`, `decisions`, `entities`, `entity_items`. In-flight state stays in memory. Signal status and claims live on `atlas.signals` (claimed with SKIP LOCKED, a claim expiry, and an attempts cap after which the signal is marked dead). `signal_queue` and `enqueued_at` were dropped ([PR #488](https://github.com/b-bhu/myboon/pull/488), merged; migration applied to prod). Each stage moves on only once the previous one has finished; the entity manager fully trusts the analyst's decision and just files it. Backfilled signals don't need fresh processing.
- **Why:** keep tables minimal.
- **Rejected:** the V1–V3 habit of adding a new table for each concern. Supersedes the separate queue tables in D15 and `signal_queue` in D19.

## 2026-10-26 — V4 analyst design (locked by Bucket)

### D29. Proposal queue hygiene
- **Chosen:** dedupe proposals against pending proposals and the catalog; repeats merge into one proposal with a signal count; remember rejected names; one approval at a time; "missing alias of an existing entity" is a review outcome.
- **Why:** bursts and spam would otherwise flood daily review with duplicates; alias gaps get fixed at the source.

### D28. Deleted "none" signals kept ~90 days
- **Chosen:** raw text and the Jev log line are kept ~90 days, then deleted. Replaces the 30-day log-only rule in D21.
- **Why:** lets us replay after an alias fix or a later-approved entity; storage is negligible.

### D27. Yes-path signals parked until the proposal is decided
- **Chosen:** signals behind a proposed entity wait; on approval they are reprocessed onto the new entity, otherwise handled as "no".
- **Why:** new entities shouldn't start with empty timelines or lose their launch news.

### D26. Per-pair token/project routing rules
- **Chosen:** Bucket sets, per token/project pair, which entity shared news goes to; code applies the rule to the shortlist before Jev.
- **Why:** near-identical timelines would split Jev's probability, flood review or misattribute the most common case.
- **Rejected:** a per-signal human click to choose token vs project.

### D25. Time-sampled raw items
- **Chosen:** each candidate's 5 raw items = newest item + newest item per recent week (still raw, still 5 entities × 5 items).
- **Why:** quiet long-running stories (e.g. a court case) stayed invisible behind recent price news and got split.
- **Rejected:** a bigger window; age tags alone.
- **Hard limit noted:** main entity only (D20) means a two-token signal can't appear on both timelines, even by hand.

### D19. No Gate/dedup stage for now
- **Chosen:** scout → signal_queue → analyst → entity manager. "Adds nothing" signals are parked as future dedup data.
- **Why:** one source today; dedup returns with X sources.
- **Rejected:** a Gate stage before the analyst.

### D20. Code fetches, Jev decides, GLM writes — **SUPERSEDED by D35 (Oct 29, 2026)**
- **Chosen:** code does all reads; Jev (TypeSafe decision model) answers fixed questions with probabilities; GLM only writes text. Linker = code alias shortlist of ~5 entities; Story = one Jev call over 5 entities × latest 5 raw items, picking entity + item / "new story" / "adds nothing". One main entity only.
- **Why:** Jev was 4/4 in ~2 s vs GLM 3/4 in 85 s; real probabilities make cutoffs possible.
- **Rejected:** GLM tool loops for decisions; related entities; story-thread summaries; Story seeing only the Linker's pick.

### D21. No match → proposed entity or delete
- **Chosen:** Jev yes/no "deserves own entity?". Yes → GLM fills name, slug, type, aliases, summary; code checks completeness and name/slug/alias clashes → `proposed_entities`, reviewed daily by Bucket + CTO. No (or invalid) → delete the signal, keep a Jev log line (signal id, shortlist, answer, probability) for 30 days.
- **Why:** no junk kept, and no unreviewed entities.
- **Rejected:** auto-creating entities (later: the analyst marks confident proposals, and the entity manager decides).

### D22. Reliability rules
- **Chosen:** per-signal saved states with time-limited claims + sweeper; unique key so one signal makes at most one item; one writer per entity, ordered by signal time; log every Jev call; dead letters → engineering, low-probability parks → content review; item first, GLM text after; Postgres as queue; independent stages; shadow mode before real writes.
- **Why:** reviewed by GLM 5.3 and DeepSeek V4 Pro. Downstream (content, app, public APIs) can't absorb lost or duplicate items.
- **Rejected:** a separate queue system.

### D23. Provisional cutoffs
- **Chosen:** entity ≥ 0.85 and ≥ 0.30 margin; item ≥ 0.70 and ≥ 0.20 margin; 10-signal hand-run smoke test; recalibrate after a few hundred labels.
- **Rejected:** escalating unsure cases to a stronger model.

### D24. PM2 process names
- **Chosen:** `myboon-scout`, `myboon-analyst`, `myboon-entity-manager`, `myboon-api`. `editor-draft` and `publish-narrative` are kept stopped.
- **Why:** one PM2 process per V4 stage, so the names map directly to the stages.

## 2026-10-24 — V4 team review (approved by Bucket)

### D10. Versioned wire contracts in `packages/contracts`
- **Chosen:** zod schemas only, no runtime deps. Signal: `signal_id = hash(source + source_id)`, `schema_version`, `priority`, typed numbers per signal type, excerpt capped at ~500 chars, sha256 of the raw bytes. Signals keep only link, excerpt and hash. Decision form: `schema_version`, `signal_id`, `analyst_version`, a role per shelf, and `target_item_id` (existing item or new) picked by the analyst using search, with an `item_key` backstop.
- **Why:** every stage agrees on one versioned shape; replays and analyst upgrades stay comparable.
- **Rejected:** untyped JSON between stages; the writer guessing the target item.

### D11. SQL migrations are the source of truth for tables
- **Chosen:** each migration ships with a rollback; TS types from `supabase gen types`; CI fails on stale types; squawk lints migrations; CI schema-drift check against prod (read-only).
- **Why:** one source for tables; catches locks, rewrites and drift early. 45 migrations but 1 rollback today.
- **Rejected:** generating migrations from zod. Supersedes "schemas generate migrations" in D9.

### D12. Database keys
- **Chosen:** signals `UNIQUE(source, source_id)`; decisions `UNIQUE(signal_id, analyst_version)`; item_signals `(item_id, signal_id)`; item_shelves `(item_id, shelf_id, role)` with exactly one main shelf per item; story_items `(story_id, item_id)`.
- **Why:** idempotent writes are enforced by the database, not by code.

### D13. Single writer, fixed lock order
- **Chosen:** one writer via `pg_try_advisory_lock`. Lock order: shelves, then items by ascending id, then stories. `lock_timeout` 2s, `statement_timeout` 10s. Merges are their own decision type and leave a tombstone with `merged_into_id`. Public ids are stable.
- **Why:** no deadlocks, no lost links when items merge.
- **Rejected:** deleting merged items; reusing ids.

### D14. One append-only `atlas.history`
- **Chosen:** written by the writer in the same transaction; stores only the changed fields.
- **Why:** full change history at low cost; rollback and audit.

### D15. Queue tables
- **Chosen:** small queue tables, separate from durable ones; partial index on ready rows; tuned autovacuum; claim 10 at a time; 5 min lease, 60s heartbeat, lease token; error-aware retries; dead-letter list.
- **Why:** keeps queue churn off Atlas tables; stale workers can't finish someone else's claim.

### D16. Tool log and search
- **Chosen:** tool log in daily partitions, cleaned by dropping partitions. Search: FTS + `pg_trgm` aliases with rank fusion. pgvector stays off until a test shows it's needed.
- **Why:** cheap cleanup with no bloat; start with the simplest search that passes the 20-query test.

### D17. `packages/analyst-tools` over MCP
- **Chosen:** served over MCP, read-only DB role, typed errors with provenance.
- **Why:** the analyst can't write; every answer says where it came from.

### D18. Keep the old API shapes
- **Chosen:** today's response shapes stay alive, so the app and published narratives are untouched. V4 starts fresh from the finalized entity copy.
- **Why:** no app release needed for the switch-over; clean tables for V4.
- **Rejected:** shipping an app update tied to the switch.

### Still open
- Where the workers run. CTO recommends PM2 on the VPS.
- Alerts are parked; they will go to a bot.

## 2026-10-24 — MyBoon V4 design (approved by Bucket)

### D1. One signal shape for every scout
- **Chosen:** shared shape (source, source id, occurred/fetched time, type, short text, numbers, link, raw ids, unusual score); dedupe at scout on source + source id; keep excerpt + hash only.
- **Why:** makes scouts plug-and-play; analyst never sees duplicates; no full-text storage.
- **Rejected:** per-source shapes; dedupe in the analyst; storing full raw text.

### D2. Analyst proposes, never writes
- **Chosen:** decision form with main shelf (cause), second shelves, keep/skip + reason, confidence, write-up, numbers, source, quote. Low confidence → review queue. New shelves suggest-only, Bucket approves weekly.
- **Why:** one controlled writer; mistakes are reviewable; shelves stay curated.
- **Rejected:** analyst writing directly to Atlas; analyst creating shelves.

### D3. Defer the reader/API design
- **Chosen:** build Atlas first; design the API in a later phase. Keep source and time on every item.
- **Why:** focus; the reader side needs Atlas to be solid first.
- **Rejected:** designing `/v1/` entity and feed endpoints now.

### D4. Atlas data model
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
