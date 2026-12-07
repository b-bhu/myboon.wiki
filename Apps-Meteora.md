# Apps: Meteora

> **DRAFT v0, 7 Dec 2026.** Early draft from the product owner run with Bibhu. It describes what Meteora **will be**. Gaps against today's build are issues, not part of this page. `[Bibhu: date]` means Bibhu decided it. `[proposed]` means a pick for Bibhu to confirm or change. This is seed level: we start here and grow it.

Part of [[Apps]].

## Goal

A liquidity provider can do in MyBoon what they do on meteora.ag. They find a pool that is earning, understand it at a glance, put money in, watch it, and take it out. They can do all of this with an email wallet, a Google wallet or an external wallet. `[Bibhu: 2026-12-07]`

Round one covers Meteora's DLMM pools: browse, see details, open, claim, remove, close. `[Bibhu: 2026-12-07]`

## Who it is for

A liquidity provider who wants to see "something moving" that they can earn from. `[Bibhu: 2026-12-07]` They look at four numbers: **24h fees, fee/TVL, 24h volume, liquidity (TVL)**. `[Bibhu: 2026-12-07]` Those four lead on the list and on the pool screen. Other numbers wait until the LP asks for them.

## Screen 1: Pools

Files: `apps/hybrid-expo/features/meteora/MeteoraPoolsScreen.tsx`, route `app/markets/meteora.tsx`, numbers from `meteora.rows.ts`.

- **A row** is one pool: the pair, its fee % and bin step (so four SOL/USDC pools can be told apart), then the four numbers: 24h fees, fee/TVL, 24h volume, TVL. `[proposed]`
- **Default sort** is 24h fees, highest first. `[proposed]` (Bibhu's idea: pools that earned good fees in the last 24 hours.) Tapping a column title sorts by that number. Search by pair or token stays.
- **Time switch:** 24h by default, with 1h and 4h so the LP can see what is moving right now. `[proposed]`
- **Minimum liquidity filter:** on by default at about $100k, with an "all sizes" choice. `[proposed]` Without a floor, sorting by fee/TVL fills the top with empty pools whose ratios are meaningless.
- Only pools Meteora has approved can be opened.
- **"Your positions"** at the top right opens the Wallet's Meteora view (Screen 4). It replaces the old profile icon. `[proposed]`
- **States:** loading, empty search, and "could not load, retry". While it retries, the list keeps showing the last good data.
- Fee/TVL is shown as a percent of the pool's liquidity for the chosen window.

## Screen 2: Pool detail

Files: `features/meteora/MeteoraPoolPhaseTwoScreen.tsx`, route `app/markets/meteora/[poolAddress].tsx`, chart in `meteora.chart-adapter.ts` and `meteora.chart-data.ts`.

From top to bottom:
1. Pair name, current price, and a clear way back.
2. **The four numbers again**, plus the fee % and bin step. If the pool has rewards or a farm, it says so. `[proposed]`
3. The price chart, **open by default**, with 5m, 1h and 4h and candles or line.
4. The LP's own positions in this pool, if any, each with a tap to manage. `[proposed]`
5. Two buttons: **Create position** and Refresh.

The screen never opens empty. The four numbers are visible without scrolling. The "i" button either shows pool facts or is removed; it never opens the old Profile screen.

## Screen 3: Create position

Files: the form in `MeteoraPoolPhaseTwoScreen.tsx`; logic in `meteora.form.ts`, `meteora.position-form.ts`, `meteora.position-range.ts`, `meteora.auto-fill.ts`, `meteora.position-cost.ts`, `meteora.preview-cta.ts`, `meteora.form-execution.native.ts`, `meteora.pending.ts`, `meteora.recovery.ts`.

The form is the seed: two amounts, Auto-Fill, Spot, Curve and Bid Ask, a draggable range with exact min and max price, and one main button. We grow it, we do not redesign it.

- **If the main button is blocked, it says why** in plain words, with what to do. Examples: "You need more SOL to cover the account and network fees. About X SOL short", "This pool is not available", "Price moved, tap to refresh". It never shows a vague "estimate unavailable".
- **Before signing**, the LP sees the full cost: what goes in, the account deposit (it comes back when the position is closed), and the network fee. If MyBoon ever takes a fee, it shows here too. `[proposed: no MyBoon fee in round one]`
- A short plain line per shape, from Meteora's docs: Spot is even across the range, Curve is concentrated in the middle, Bid Ask is heavier at the edges.
- **States:** preparing, signing, sending, confirming, done, failed, and "needs recovery" if the app was closed half way.
- **Email and Google wallets sign it** the same way they sign a swap or a send. If any wallet truly cannot sign, the pool screen says so before the LP fills anything in. `[Bibhu: 2026-12-07]`
- Errors are in plain words. Raw technical text never reaches the LP.

## Screen 4: Your Meteora (the Wallet's Meteora view)

Files: `features/wallet/app-view/AppView.tsx`, `MeteoraAppTop.tsx`, `MeteoraPositionsTab.tsx`, `MeteoraManageSheet.tsx`, `useMeteoraPositions.ts`, `meteora-positions.ts`, `meteora-top.ts`. API: `packages/api/src/wallet-summary/venues/meteora.ts`.

This is the home for positions. `[Bibhu: 2026-11-21, D53]` The old Profile screen (`features/portfolio/meteora.portfolio.tsx`, route `app/markets/meteora/profile.tsx`) goes away. `[proposed]`

- **Top:** pool value, unclaimed fees, P&L.
- **One card per position:** pair, range, **in range or out of range in words**, value, unclaimed fees, P&L.
- **Each card:** Claim fees, Remove liquidity, Claim and close, Add liquidity (opens the pool).
- **No positions:** "No positions yet" and a **Browse pools** button.
- Meteora appears in the Wallet's portfolio whenever the LP has a position.
- The Orders and History tabs are hidden for Meteora until they have something real. `[proposed]`

## Screen 5: Manage a position

Files: `features/meteora/components/MeteoraPositionActionSheet.tsx`, `MeteoraManageSheet.tsx`, `meteora.position-actions.native.ts`.

- **Claim fees:** shows the amount and a confirm swipe.
- **Remove liquidity:** 25, 50, 75 or 100 percent.
- **Claim and close:** removes everything, claims the fees and closes the account so the deposit comes back.
- Each action ends clearly: done, failed (money safe, retry), or partly done (it says exactly what finished). A rejected signature never looks like success.
- Values on screen refresh after the action.

## Money and trust

- The LP signs every move on their own wallet. MyBoon never holds the money.
- Only Meteora-approved pools can be opened.
- "Done" is shown only when the move is confirmed. A signed action is never retried without telling the LP.
- The maximum cost is on screen before the LP signs.
- A remote switch can turn Meteora off if something goes wrong. `[proposed]`

## Not in round one

Limit orders, rebalance, zap in (single-token entry), pool creation, and the Orders and History tabs. `[proposed]` First make the basic job work end to end: find, open, watch, take out. Each of the others is added later as its own piece.

## Build order `[proposed]`

1. **Email wallets can sign**, and the form says why when it cannot. Then the first money test.
2. **Pool detail** with the four numbers and the chart open.
3. **Positions:** one home in the Wallet, the old Profile screen retired, a way in from Pools.
4. **Discovery:** the new columns, the fees sort, fee/TVL, the time switch, the minimum-liquidity filter.

Without signing nothing can be tested with money. Pool detail is what the LP sees first after the list. Positions need a real position to exist. Discovery waits on knowing which numbers matter, and that is decided above.

## How we know it works

- With an email wallet, an LP can create, then claim, then close a position on a funded wallet.
- The list shows the four numbers and defaults to 24h fees. Sorting by any of the four works. A pool with almost no liquidity does not top the list.
- A pool screen never opens empty.
- If the main button is blocked, a sentence explains why.
- The Wallet's Meteora view shows every open position, each with an in-range or out-of-range word.
- No screen shows raw technical error text.
- To measure from the start: positions created per week, and how many attempts reach "confirmed". `[proposed]`

## Decisions

| Decision | By | When |
|---|---|---|
| Goal: everything meteora.ag does, starting with DLMM | Bibhu | 2026-12-07 |
| Email and Google wallets must do everything | Bibhu | 2026-12-07 |
| Lead with 24h fees, fee/TVL, 24h volume, TVL; liquidity-provider mindset | Bibhu | 2026-12-07 |
| This module is seed level; we grow from here | Bibhu | 2026-12-07 |
| One small money test is approved | Bibhu | 2026-12-07 |
| Positions live in the Wallet | Bibhu | 2026-11-21 (D53) |
| Round one leaves out limit orders, rebalance, zap in, pool creation | proposed | |
| The old Profile screen retires | proposed | |
| Build order above | proposed | |
| Default sort 24h fees, about $100k liquidity floor, 24h/1h/4h switch | proposed | |
| No MyBoon fee on Meteora in round one | proposed | |
| Remote off switch | proposed | |

## References

- Meteora DLMM overview: https://docs.meteora.ag/overview/products/dlmm/what-is-dlmm
- Meteora DLMM strategies: https://docs.meteora.ag/overview/products/dlmm/strategies-and-use-cases
- Meteora pools data (numbers and windows for every pool): https://dlmm.datapi.meteora.ag/pools
- Issues: [#232](https://github.com/b-bhu/myboon/issues/232) pool detail and execution, [#234](https://github.com/b-bhu/myboon/issues/234) limit orders (not planned), [#1042](https://github.com/b-bhu/myboon/issues/1042) raw error text, [#1061](https://github.com/b-bhu/myboon/issues/1061) how email wallets sign in Move (the pattern Meteora reuses)
- Mock: none yet. `docs/design/meteora.mock.html` comes after this page is agreed.
