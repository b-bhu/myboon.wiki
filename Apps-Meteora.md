# Apps: Meteora

> **DRAFT v2, 8 Dec 2026.** Describes what Meteora **will be**. Gaps against today's build are issues, not part of this page. `[Bibhu: date]` means Bibhu decided it. `[proposed]` means a pick for Bibhu to confirm or change. This is seed level: we start here and grow it. Mock (look): `docs/design/meteora.mock.html`, frames named "group > frame".

Part of [[Apps]].

## Goal

A liquidity provider (LP) can do in MyBoon what they do on meteora.ag: find a pool that is earning, put money in, watch it, take it out. They can do all of it with an email wallet, a Google wallet or an external wallet. `[Bibhu: 2026-12-07]` Round one covers Meteora's DLMM pools: browse, see details, open, claim, remove, close. `[Bibhu: 2026-12-07]`

## Who it is for

An LP who wants to see "something moving" that they can earn from. `[Bibhu: 2026-12-07]` In the first ten seconds on Pools they ask: **where is money being made right now, and can I get in?** They judge a pool by four numbers: **fees, fee/TVL, volume, liquidity (TVL)**. `[Bibhu: 2026-12-07]`

- Fee/TVL is the fees earned as a percent of the pool's liquidity **in the chosen window**. It is not a yearly rate, so there is no separate APR column.
- Every wallet needs about **0.044 SOL** to open a position (about 0.042 is a deposit that comes back on close, about 0.002 is a token account). A wallet with only USDC cannot open one. The app says so up front (Screen 3).

## Look: one palette, a small Meteora hint

- **The base theme is MyBoon's own.** Buttons, the confirm swipe, text links and the favourite star are the app's gold outline. The app's blue marks **selection and nothing else** (selected segment, chip, shape, preset). Green and red mean only up/down and in range / out of range. There is one border colour. Violet is not used. `[Bibhu: 2026-12-08]`
- **Meteora shows only as a hint:** its orange (`#F54B00`, from meteora.ag), in at most two or three small places on a screen: the Meteora mark in the profile icon and on the profile title, a dot on a pool where the LP has money, and the LP's own range on the chart. Never on a button, never on a border. `[Bibhu: 2026-12-08]` It is defined once as a per-app token (`appHint`), so each app gets its own later.
- Mock: `docs/design/meteora.mock.html`, with a colour audit at the bottom of the page.

## Screen 1: Pools

Files: `features/meteora/MeteoraPoolsScreen.tsx`, `meteora.rows.ts`, route `app/markets/meteora.tsx`; data in `packages/shared/src/meteora/data-api.ts` and `types.ts`. The row is Meteora's own, **not** the shared `features/markets/MarketList.tsx` (it allows only three columns). Mock: Pools > list, list scrolled, top fees segment, window dropdown, filters, loading, empty search, could not load, same pair.

- **Header:** back on the left, nothing in the middle, the **Meteora profile icon** on the right with a count of open positions. No title, no separate list icon. The profile icon opens the Wallet's Meteora view (Screen 4); it is the only entry, and the old Profile screen goes away. `[Bibhu: 2026-12-08]`
- **Row 1:** the three **segments** on the left (about 8 of 12 columns, short labels): **Earning** (default), **Top fees**, **Favorites** `[proposed]`; then the **window dropdown** (24h by default; 1h, 2h and 4h where the API sorts on them) `[Bibhu: 2026-12-08]` and the **filter button** with a count of active filters. `[Bibhu: 2026-12-08]`
  - Earning sorts by fee/TVL in the window. Top fees sorts by fees in the window. Favorites is the LP's starred pools.
- **Row 2:** search by pair or token, full width. `[Bibhu: 2026-12-08]`
- **Carousel**, right after the search row, with the table below it. `[Bibhu: 2026-12-08]` It reuses the app's carousel pattern (the Feed's Today carousel): fixed-width cards, an 8px gap, a peek of the next card, snap, and short page bars. It is compact: a 24px title line and cards 72px high, each with two lines (pair and fee tier; then the main number and one small number). A tap on a card opens that pool, like a row. It scrolls away with the list and is not sticky; the controls and the column header stay.
  - **What it shows: "Top fees · 24h", five pools.** `[proposed]` It does not follow the window dropdown, so it never repeats the list, which leads with fee/TVL on a short window. The list shows what is hot now; the carousel shows where the most money was actually paid today, in deep pools. It follows the liquidity filter and the same open rule.
  - **Behaviour:** shown on the Earning segment only. On Top fees and Favorites, and while a search is active or the list could not load, it is hidden, and its space goes to the table. `[proposed]`
- **Filters live only behind the filter button**, never as loose chips. `[Bibhu: 2026-12-08]` In its sheet: **minimum liquidity** (on by default at $100k, with an **All sizes** choice) so small and young pools are one tap away and carry a "Small" or "New" tag; fee tier and farm-only. `[proposed]`
- **Column header** names the window ("Fees 24h", "Fee/TVL 24h", "Vol 24h"), because the dropdown hides it. TVL says "now", because it is not windowed. Tapping a header sorts by it.
- **A row is one pool, built to fit 12 pools on the screen once the carousel has scrolled away (10 with it showing):** `[proposed]`
  - Line 1: pair. Line 2: fee % and bin step, a "New" tag for young pools.
  - Four number columns for the chosen window: **fees, fee/TVL, volume, TVL**. `[Bibhu: 2026-12-07]`
  - A star to favourite it. A small orange dot marks a pool where the LP already has money.
  - When the pair has other fee tiers, a small mark on line 2 opens a sheet that lists them side by side with the same columns.
  - Rows are 52px and header cells at least 40px, so every tap target is 40px or more.
- **Open rule:** a pool opens only if it is not on Meteora's blacklist **and** both its tokens are marked verified in Meteora's token data. Pools with an unverified token are not listed in round one. `[proposed]` The page says "not blacklisted and both tokens verified", not "Meteora approved".
- **States:** loading, empty search, could not load with retry. On a failed refresh the list keeps the last good rows.
## Screen 2: Pool detail

Files: `features/meteora/MeteoraPoolPhaseTwoScreen.tsx`, route `app/markets/meteora/[poolAddress].tsx`, chart in `meteora.chart-adapter.ts` and `meteora.chart-data.ts`. Mock: Pool detail > top.

From top to bottom: `[proposed]`
1. Header: back on the left, the pair and its fee % and bin step, the favourite star and the Meteora profile icon (with the position count) on the right. Then the current price and the window dropdown (the same one as the list).
2. **The four numbers** for the chosen window ("Fees 24h", "TVL now"), plus base fee and current total fee. A rewards or farm line when the pool has one.
3. **One chart, open by default:** the price over time with the **liquidity distribution** beside it on the same price axis (where other LPs' money sits against the current price), a price marker, and the LP's own range as a band. This is the main picture on the screen. Fee breakdown, token info and in-range share sit behind one "More" control.
4. The LP's own positions in this pool, each with a tap to manage. A link to the other fee tiers of the pair.
5. **Create position**, always visible at the bottom, with the cost line above it: "about 0.044 SOL, 0.042 comes back when you close".

The screen is never empty. The "i" button is removed. The word "RANGE" is never used for a draft position; the draft is called "Your range" and lives only in the form.

## Screen 3: Create position

Files: the form in `MeteoraPoolPhaseTwoScreen.tsx`; logic in `meteora.form.ts`, `meteora.position-form.ts`, `meteora.position-range.ts`, `meteora.auto-fill.ts`, `meteora.position-cost.ts`, `meteora.preview-cta.ts`, `meteora.form-execution.native.ts`, `meteora.pending.ts`, `meteora.recovery.ts`. Mock: Create position > before amount, blocked, review before signing.

The form is the seed: two amounts, Auto-Fill, Spot / Curve / Bid Ask, a draggable range with exact min and max price, one main button. We grow it, we do not redesign it.

- **Cost before any amount:** the form opens with "Needs about 0.044 SOL: 0.042 comes back when you close". `[proposed]`
- **One plain line per shape**, from Meteora's docs: Spot is even across the range, Curve is concentrated in the middle, Bid Ask is heavier at the edges. `[proposed]`
- **Range in plain words:** one sentence under the range chart: "Below your lowest price you hold only SOL; above your highest you hold only USDC; no fees while out of range" (the tokens of the pool). `[proposed]` Range presets are not in round one.
- **A blocked button says why and what to do**, with the exact amount, for example "You need 0.031 more SOL" with a link to Swap. It never shows "estimate unavailable".
- **Review before signing:** what goes in, the deposit that comes back, the network fee. If MyBoon ever takes a fee, it shows here. `[proposed: no MyBoon fee in round one]`
- **States:** preparing, signing, sending, confirming, done, failed, and "needs recovery" if the app closed half way. Done ends with **View position**, which opens the Wallet's Meteora view. `[proposed]`
- **Signing:** email and Google wallets sign in the app, then Meteora sends the signed transaction straight to Solana, the way Move's Phoenix and Pacifica steps do ([#1061](https://github.com/b-bhu/myboon/issues/1061)). Not the way Swap does it (Swap sends through MyBoon's API). If a wallet truly cannot sign, the pool screen says so before the LP fills anything in. `[Bibhu: 2026-12-07]`
- Errors are plain words. Raw technical text never reaches the LP ([#1042](https://github.com/b-bhu/myboon/issues/1042)).

## Screen 4: Your Meteora (the Wallet's Meteora view)

Files: `features/wallet/app-view/AppView.tsx`, `MeteoraAppTop.tsx`, `MeteoraPositionsTab.tsx`, `useMeteoraPositions.ts`, `meteora-positions.ts`, `meteora-top.ts`. API: `packages/api/src/wallet-summary/venues/meteora.ts`. Mock: Your Meteora > with positions, empty. This view is **the Meteora profile**: the profile icon on Pools and Pool detail opens it. Its title is "Meteora" with the orange mark. `[Bibhu: 2026-12-08]`

This is the home for positions. `[Bibhu: 2026-11-21, D53]` The old Profile screen (`features/portfolio/meteora.portfolio.tsx`, route `app/markets/meteora/profile.tsx`) and its three entry points go away. `[proposed]`

- **Top:** pool value, unclaimed fees, P&L, each with a one-line note on what it counts.
- **One card per pool**, not per position. `[proposed]` Meteora sends value and fees per pool, not per position. The card shows pool pair, value, unclaimed fees, number of positions. Under it, **each position** with its range.
- **A range in plain words:** prices, not bin numbers ("59.66 to 61.31 USDC"), the words **in range** or **out of range**, and a **current-price marker** on the range bar. Each position shows its 24h fee yield.
- **Each position:** Manage (claim, remove, close) and **Add liquidity** (opens the pool for this position).
- **No positions:** "No positions yet", a **Browse pools** button, and under it the top pools earning now, so the empty view leads straight into a decision.
- **Where it shows:** a Meteora row appears in the Wallet's portfolio when its value is **$1 or more** (the Wallet's dust rule). Below $1 the view is still open from "Your positions" on Pools.
- **Tabs:** Meteora shows only Positions. Orders and History are hidden until they have something real. `[proposed]` The Wallet page then says an app view may show fewer tabs.

## Screen 5: Manage a position

Files: `features/wallet/app-view/MeteoraManageSheet.tsx`, `meteora-manage.ts`; `features/meteora/components/MeteoraPositionActionSheet.tsx`, `meteora.position-actions.native.ts`. Mock: Manage > claim, remove, close, with done / failed / partly done.

- **Claim fees:** shows the fees **per token** and a confirm swipe.
- **Remove liquidity:** 25, 50, 75 or 100 percent, showing **what you get back per token** and the dollar value **of this position**. `[proposed]`
- **Claim and close:** removes everything, claims the fees and closes the account. The sheet says plainly: "the 0.042 SOL deposit comes back".
- Each action ends clearly: done, failed (money safe, retry), or **partly done** (it says exactly what finished). A rejected signature never looks like success. Values refresh after the action.

## Money and trust

- The LP signs every move on their own wallet. MyBoon never holds the money.
- A pool opens only by the rule in Screen 1.
- "Done" is shown only when the move is confirmed. A signed action is never retried without telling the LP.
- The cost is on screen before the LP signs.
- **No remote off switch in round one.** `[proposed]` Nothing exists to build it on. Instead, Meteora goes first to Bibhu's own builds until the money tests pass.
- **Measures to want:** positions created per week, and the share of attempts that reach "confirmed". The app records no events yet, so this is its own unit. `[proposed]`

## Not in round one

Limit orders, rebalance, zap in (single-token entry), pool creation, range presets, favourites sync across devices, unverified-token pools, the Orders and History tabs. `[proposed]` First make the basic job work end to end: find, open, watch, take out.

## Build order `[proposed]`

1. **One external-wallet money test**, which needs no build, then **email wallets can sign** and the form says why when blocked.
2. **Pool detail** (the numbers, liquidity distribution, chart open).
3. **Positions:** one home in the Wallet, per-pool card, the old Profile screen retired.
4. **Discovery:** the row with four columns, segments, window dropdown, filter sheet, favourites, same-pair sheet.

The mock comes before step 2. Without signing nothing can be tested with money.

## How we know it works

- With an email wallet, an LP can create, then claim, then close a position on a funded wallet.
- Earning opens by default on the 24h window. A pool with almost no liquidity does not top it unless the LP chose "All sizes".
- Every row shows fees, fee/TVL, volume and TVL, with the window named in the column header. Sorting by each works.
- A pool screen never opens empty, and shows where liquidity sits against the price.
- If the main button is blocked, a sentence says why and how much is missing.
- Your Meteora shows each position's range in prices, with in or out of range and a price marker.
- No screen shows raw technical error text.

## Decisions

| Decision | By | When |
|---|---|---|
| Goal: everything meteora.ag does, starting with DLMM | Bibhu | 2026-12-07 |
| Email and Google wallets must do everything | Bibhu | 2026-12-07 |
| LP mindset; lead with fees, fee/TVL, volume, TVL | Bibhu | 2026-12-07 |
| This module is seed level; we grow from here | Bibhu | 2026-12-07 |
| Discovery details: Meteora gets its own list (the shared one is not widened); the API can filter by fee tier and farm; favourites live in local storage on the phone; the carousel is Top fees, 24h, five pools. | Bibhu | 2026-12-08 |
| Rebuild from the mock: treat today's Meteora as not working and build to this page and the mock, discovery first, then pool detail. Create position, the Wallet view and Manage come after. | Bibhu | 2026-12-08 |
| Discovery and pool detail do not rely on JSON-RPC. A CoinGecko API integration is wanted later (hackathon) and is held; first build with the current Meteora data. | Bibhu | 2026-12-08 |
| The mock is `docs/design/meteora.mock.html`, pinned by commit in the issues. Issues: umbrella #1087 and children #1088 to #1098, all `grooming` until Bibhu releases them. | Bibhu | 2026-12-08 |
| One small money test is approved | Bibhu | 2026-12-07 |
| Positions live in the Wallet | Bibhu | 2026-11-21 (D53) |
| Segments Earning / Top fees / Favorites; default window 24h | Bibhu | 2026-12-08 |
| Header: back left, nothing in the middle, Meteora profile icon with a position count on the right; row 1 segments + window dropdown + filter button; row 2 search; filters only behind the filter button | Bibhu | 2026-12-08 |
| The profile icon opens the Wallet's Meteora view; the old Profile screen goes away | Bibhu | 2026-12-08 |
| Buttons are the app's gold outline; blue is selection only; green and red only up/down and in/out of range; one border colour; no violet | Bibhu | 2026-12-08 |
| Meteora's hint colour is its orange, in two or three small places per screen, never on buttons or borders | Bibhu | 2026-12-08 |
| Carousel after the search row, reusing the app's carousel pattern, table below it | Bibhu | 2026-12-08 |
| Carousel content "Top fees · 24h" (five pools), not following the window; Earning segment only, hidden elsewhere | proposed | |
| A purpose-built row with four number columns and the window named in the header (not the shared three-column list); same-pair sheet; favourites | proposed | |
| $100k floor with "All sizes"; small and new pools tagged | proposed | |
| Only not-blacklisted pools with both tokens verified in round one | proposed | |
| Liquidity distribution leads the pool screen; cost shown before an amount | proposed | |
| Card per pool in the Wallet; Orders and History hidden | proposed | |
| Per-token amounts and refundable deposit in Manage | proposed | |
| Round one leaves out limit orders, rebalance, zap in, pool creation, presets | proposed | |
| The old Profile screen retires | proposed | |
| No remote off switch in round one; Bibhu's builds first | proposed | |
| No MyBoon fee on Meteora in round one | proposed | |
| Build order above | proposed | |

## References

- Meteora DLMM overview: https://docs.meteora.ag/overview/products/dlmm/what-is-dlmm
- Meteora DLMM strategies: https://docs.meteora.ag/overview/products/dlmm/strategies-and-use-cases
- Meteora pools data (numbers and windows for every pool): https://dlmm.datapi.meteora.ag/pools
- Issues: [#232](https://github.com/b-bhu/myboon/issues/232) pool detail and execution, [#234](https://github.com/b-bhu/myboon/issues/234) limit orders (not planned), [#1042](https://github.com/b-bhu/myboon/issues/1042) raw error text, [#1061](https://github.com/b-bhu/myboon/issues/1061) how email wallets sign in Move (the pattern Meteora reuses)




