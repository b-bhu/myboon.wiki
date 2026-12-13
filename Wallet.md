# Wallet

## Sprint 5 review build

[[Integration status and release gates|Sprint-5-CoinGecko]] · [PR #1263](https://github.com/b-bhu/myboon/pull/1263)

Select a holding to inspect the exact asset, follow its public updates and open a supported action. Portfolio and history distinguish a transfer, a trade, a fee and a price change. A deposit can increase the balance without creating profit. Matching symbols alone cannot link holdings across contracts.

Treat a partial total as the value covered by the available evidence. Missing marks, unknown acquisition cost, incomplete venue history and unreconciled transfers limit the result. The current performance calculation can reconstruct native SOL with complete evidence. Whole-wallet historical returns remain unverified. Existing Pacifica positions retain exit paths in Wallet.

## Earlier design

The Wallet is where people see and move their money in MyBoon. It does everything except open a trade: balances, positions, orders, history, redeem, cancel, deposit, withdraw, swap, send, receive and move. Opening a trade stays in the market screens, where someone is looking at a price.

Design (locked Nov 21, 2026): [wallet.html](https://github.com/b-bhu/myboon/blob/37e0a5187cbc8510610a9e437ac4dbf4555885f7/docs/design/wallet.html), branch `chore/wallet-one-screen-prd`, commit `37e0a51`. It is a clickable mock with fake data. To see it, check out the branch and open the file in a browser; add `?proto` for the clickable phone.

Test cases: [[Wallet module test cases|Wallet-Module-Test-Cases]] (action panel and portfolio, with screenshots). Wallet connection has its own page: [[Wallet Connection|Wallet-Connection]].

```mermaid
mindmap
  root((Wallet))
    Action panel
      Swap
      Move
      Send
      Receive
    Portfolio
      Total and allocation
      Apps or Spot
      Table, Map, Cards
    App view
      Cash, bets, P&L
      Deposit and Withdraw
      Positions, Orders, History
```

One screen. The action panel is on top and the Portfolio slides up from the bottom.

```mermaid
flowchart TD
  Apps[Apps catalog: tap profile] --> App[Wallet with that app selected]
  Row[Portfolio: tap an app row] --> App
  Strip[Market screen: your position strip] --> App
  Spot[Portfolio: tap a Spot row] --> Tokens[Token list for that chain]
  App -->|Deposit| MoveTo[Move, To = the app]
  App -->|Withdraw| MoveFrom[Move, From = the app]
  App -->|Redeem, cash out, cancel| Here[Done in the Wallet]
  App -->|Close position, add liquidity| Market[Market screen]
```

## 1. Action panel

Four modes, in this order: **Swap | Move | Send | Receive**. Swap is the default. A segmented switch sits under the gold header (wordmark, bell, avatar).

### Layout (locked)

One layout for every mode, so the panel never changes size when someone switches.

- The panel body is **430px** tall on a 390x844 phone. The gold area is 552px, about 65% of the screen. It is the same in every mode and state.
- Two columns. Left is **Pay** (Swap) or **From** (Move). Right is **Receive** (Swap) or **To** (Move). A wire with a node joins the selected asset on each side.
- **Move has no dial (decided 4 Dec 2026).** From lists what you hold: "Apps" (cash in Polymarket, Phoenix, Pacifica) then "Solana wallet" (your tokens). To lists the same apps and Solana tokens, plus "Other token…" (the Swap token search). Swap is now the vertical card layout (PR #1043).
- Each list is 231px, about 5.8 rows, and scrolls. The selected asset is highlighted.
- The amount and the 25 / 50 / 75 / Max chips sit just above the slider. Tapping the amount opens a keyboard (288px in the mock); the slider must stay visible for keyboards up to about 316px. Not tested on a device yet.
- Assets show as icons. Avoid ticker text where an icon works.

### The slider carries the status

There is no separate quote strip. The slider's small line shows route, fees and time, or the rate for a same-chain swap. Its strong line is the action: "Swipe to move ...".

| State | What the slider says |
|---|---|
| Idle | Route, fees, time. Strong line: the action and the amount |
| Pending | "Step n of N" and the step |
| Done | Fees and time. The chips become a one-line receipt |
| Failed | The step, "money is safe", tap to retry |
| Not possible | The reason, slider off (for example "Pacifica needs at least $1") |

Tapping the **i** on the slider shows the fee split: execution, app and swap cost. It is not always visible.

### The four modes

```mermaid
flowchart LR
  Swap[Swap: asset to asset, same chain] 
  Move[Move: between your apps and your Solana wallet, any token]
  Send[Send: to an address]
  Receive[Receive: your address and QR]
```

- **Swap** uses the existing composer (`WalletActionPanel`, `useSwapController`). It is not a separate Trade Sheet.
- **Move** pays from one place and receives at another. A place is an app that holds cash (Polymarket, Phoenix, Pacifica) or a token in the Solana wallet. A move is up to three steps: withdraw from the app, swap on Solana (Jupiter) if the token changes, deposit into the app. Polymarket moves through its own bridge in one step. No chain is shown to the user. Spec: `docs/specs/wallet-move-flow.md`.
- **Send** takes an address, a token and an amount, then swipe to send. Launch scope in the mock: Solana USDC only.
- **Receive** shows one QR card and a Copy button where the slider sits. Nothing is signed, so there is no swipe. A Solana | EVM toggle picks the address.

Swap and Move stay separate. A merged panel was drawn and dropped for now: an app side has no token list, a dial of chains plus apps gets crowded, and same-chain swaps (Jupiter) and cross-chain moves (Relay) have different quotes, fees and errors.

### Move and Relay (superseded 4 Dec 2026)

The notes below are from the first Move design (Solana and Base through Relay). Move no longer uses Relay or Base: see `docs/specs/wallet-move-flow.md`. Kept for history.


Relay moves funds to a chain. It does not do an app's own last step.

- **Polygon and Polymarket:** Relay supports Polygon, and a quote can pay any address there, including a Polymarket deposit wallet. Nobody has tested the credit on Polymarket's side end to end. Relay does not list pUSD, so a Move can start from USDC or USDC.e on Polygon but not from pUSD.
- **Phoenix and Pacifica** deposits are program calls, not plain transfers. Relay delivers USDC to the Solana wallet; the app's own deposit step finishes it.
- Relay's API key does not ship in the app. The MyBoon API proxies the quote.
- Relay on Solana limits a standard transaction to 1232 bytes (`SOLANA_TX_TOO_LARGE`). Common routes need testing early.

- Launch scope: Solana and Base. Eight routes between them quoted fine on Nov 21, 2026, about one second each.
- Fees: execution costs about $0.02 from Solana to Base and about $0.15 the other way. There is also the origin gas (about 0.00005 SOL) and an optional app fee, set per quote in bps. `timeEstimate` is in seconds.
- Status values: waiting, depositing, pending, submitted, success, failure, refund. Only success and refund are final; failure can still retry.
- Not checked yet: how often the Solana size limit hits real routes, whether Privy can sign the v1 transaction format, and Relay's account tier and rate limits.

### Relay findings

From spike #724 (Nov 21, 2026) — read-only API probes plus the docs; no code, no funds moved, no key used (none existed yet). Evidence and the full route matrix live in the [issue comment](https://github.com/b-bhu/myboon/issues/724#issuecomment-7063540733).

- **Polygon is supported.** Live `GET /chains`: 58 mainnets including polygon (id 137, depositAddressEnabled), base (8453), solana (792703809). One `POST /quote/v2` call moves Solana USDC → Polygon USDC (and back) in one quote: $1 in → $0.976 out, ~1 s. The static docs page lists no chains — the API is the source of truth.
- **Polymarket.** The deposit wallet is an address on Polygon; Relay pays any `recipient`, so a Move can deliver to it in one quote. PM-side credit was not tested (spike moves no funds). pUSD is not in Relay's Polygon currency list (USDC, USDC.e, USDT, DAI are) — quote from USDC/USDC.e instead.
- **Launch routes (Solana ⇄ Base) all quote** — USDC, SOL, JUP/WETH both ways, HTTP 200, ~1 s. The EVM→Solana direction carries a ~$0.15 (on low-dollar moves) relayer fee vs ~$0.02 Solana→EVM: expect worse receives going home to Solana.
- **Fees and time.** `details.timeEstimate` is **seconds** (1 on every Solana-origin quote). `fees` splits: `relayer` ($0.02 flat + fill gas) charged in the input token, `gas` paid by the wallet in the source chain token (0.000044–0.000066 SOL on Solana origin), `app`, `subsidized`.
- **App fees work per quote**: `appFees: [{recipient, fee(bps)}]` — verified live (100 bps on $1 → `fees.app.amount = 10000`, `expandedPriceImpact.app.usd = -0.009998`). They accrue off-chain in USDC on a Dashboard claim address; check `paidAppFees` in `/requests/v2` — some transaction types silently collect nothing.
- **Limits and tier.** Docs: `/quote` 50 rpm, `/requests` 100, others 200, per App; elevated limits on request. Self-serve keys are free; no pricing page exists in the docs. No rate-limit headers on responses.
- **Key.** D55 holds: key to the MyBoon API server only, never the app. Docs say quote/v2 requires a key from Oct 2, 2026, yet every probe on Nov 21, 2026 succeeded without one — keep `x-api-key` support in the proxy and assume enforcement appears. The key still needs creating (`packages/api/.env` does not exist).
- **Solana 1232 bytes.** Guarded at quote time (`SOLANA_TX_TOO_LARGE` 400 with measured size); `useV1Transaction: true` raises the cap to 4096 bytes on a best-effort basis (live: accepted, unchanged output on a small route). Hit frequency unmeasured. Privy's v1-envelope support is unverified — the app has no mobile-wallet-adapter package.
- **SOL on a Solana source.** Observed need ≈ 0.00005 SOL gas per move; Relay fees ride in the input token; rent stays user-paid. Under 0.001 SOL covers the app's priority-fee cap (1,000,000 lamports configured); exact minimum unmeasured.
- **Statuses** (`GET /intents/status/v3`): waiting, depositing, pending, submitted, failure, refund; plus `unknown` for unknown ids (HTTP 200). Final: `success` and `refund` only; keep polling through `failure` unless it carries `refundFailReason`. A quoted-but-unexecuted request polls as `waiting` (verified live).


### If something is missing

- Wallet not connected: the action panel shows how to connect.
- No route: the slider says why and offers a supported chain.
- A quote fails to load: the slider says so and lets people try again.
- A move fails part-way: the slider says "money is safe" and offers a retry.

### Requirements

Must:

- Show the four modes in the order Swap, Move, Send, Receive, with Swap selected on load.
- Keep the panel body the same size in every mode and state.
- Keep Swap working as it does today.
- Show status, fees and time on the slider, and the fee split on tap.

Should:

- Let the dial pick a chain and update the list at once.
- Keep the slider visible when the amount keyboard is open.

### Acceptance

People can switch between the four modes without the panel changing size. Swap works as today. Move quotes through the MyBoon API, shows fees and time, signs, and shows status until done or failed. Send and Receive work for Solana.

## 2. Portfolio

The Portfolio is the bottom of the screen and slides up to take more room.

- A total and an allocation bar.
- A **Table | Map | Cards** switch, and an **Apps | Spot** toggle.
- The top five rows, then "more". Dust under $1 is hidden.
- An **app row** shows its name, its value and one summary line, for example `Cash $120 · Bets $292 · +$18`. Tapping it opens the app view.
- A **Spot row** opens the token list for that chain (`/spot`), not a Spot hub.
- An app the person has not connected shows nothing. One app that fails shows a retry for that app; the others stay.

### Requirements

Must:

- Show the total, the allocation bar, Apps | Spot, and the top five plus "more" in the Table view.
- Show a summary line on each app row.
- Open the app view from an app row, and the chain's token list from a Spot row.
- Keep each app's loading and retry separate, and never blank a known value while a retry runs.

Should:

- Add the Map and Cards views after Table.

## 3. App view

Tapping an app opens the Wallet with that app selected. At the top: cash available, value in open positions, total P&L, and a **Deposit | Withdraw** strip. Under it, three tabs: **Positions | Orders | History**.

Deposit opens Move with **To** set to the app. Withdraw opens Move with **From** set to the app. Until Relay is proven for an app, the app's own deposit or withdraw step finishes the last hop, behind the same flow.

| App | Position types | Done in the Wallet | Goes to the market screen |
|---|---|---|---|
| Polymarket | Sports bet, up/down round | Redeem, cash out, cancel order | View market (from history) |
| Phoenix | Long, short | Edit TP/SL, cancel conditional order | Close position |
| Pacifica | Long, short | Edit TP/SL, cancel order | Close position |
| Meteora | Pool position | Manage: claim fees, remove liquidity, claim and close | Add liquidity |
| Spot | Token holdings | Swap (opens Swap with the token filled in) | Buy and Sell detail |

A market screen shows a small "your position here" strip that opens the Wallet's app view.

### Requirements

Must:

- Show cash, open-position value and P&L at the top of an app view.
- Show Positions, Orders and History, with only the actions that fit each position type.
- Do redeem, cash out and cancel in place. Send close position and add liquidity to the market screen.
- Open Move prefilled from Deposit and Withdraw.

### Acceptance

A Polymarket user can open the Wallet, see cash, bets and P&L, redeem a won bet, cash out an open one, cancel an order, and start a deposit or withdrawal, without leaving the Wallet. Closing a Phoenix position takes them to the market screen.

## Data

What exists today: Polymarket cash, active picks, ready-to-collect and per-position P&L (computed on the phone); Spot balances and value; Phoenix trader state and history; Pacifica positions and orders (read from Pacifica by the phone); the Polymarket bridge and order endpoints.

What is missing or not confirmed:

- One value per app for Phoenix, Pacifica and Meteora. Not confirmed whether the server computes equity.
- P&L per position for Phoenix, Pacifica and Meteora. Not checked.
- Meteora has no API route; reads happen on the phone.
- The user's own activity across apps. The existing wallet-activity endpoint covers tracked wallets, not the user's.
- A Relay quote endpoint on the MyBoon API. It does not exist.

## Decisions and open questions

Decided (Nov 21, 2026). Full entries: [[Decision-Log]] D53, D54 and D55.

- The action panel layout above is locked, with Swap | Move | Send | Receive in that order. Swap is a mode, not a Trade Sheet.
- The Wallet does everything except open a trade. Redeem, cash out and cancel happen in the Wallet. Close position and Meteora add liquidity go to the market screen.
- Spot rows open the chain's token list, not a Spot hub.
- Each app's own deposit or withdraw step finishes the last hop until Relay is proven for that app.
- The Relay key lives on the MyBoon API server.
- Move launches on Solana and Base. Polygon and Polymarket are to be confirmed.

Open:

- Does a market screen show the "your position here" strip? The mock says yes.
- Send beyond Solana USDC: token support and an address book.
- Relay: how often `SOLANA_TX_TOO_LARGE` hits, v1 signing on Privy, and the account's tier and limits. Needs a real key and a device.
- Who owns the Relay account. Relay needs an API key for quotes from Oct 2, 2026.

## Out of scope

Opening trades and the market screens. Building bridge internals. The tracked-wallet feed. Fiat on and off ramps. What the bell opens.

## Replaces

The Coming-soon Send, Receive and Transfer tiles, and the Spot hub and Trade Sheet from the Aug 12 wallet PRD. The signer and connection model (wallet connectivity) and token identity stay as they are.
