# Apps

> **DRAFT v0, 8 Dec 2026.** Written with Bibhu. Only Meteora has a page so far.

Apps is where a user finds and uses the places their money can work: the apps MyBoon connects to. The user reaches an app from the Apps tab, and sees what they hold in an app in the [[Wallet]] (the app view).

An app's page describes what the app **will be** in MyBoon: its screens, what goes on each, and the rules. It is the reference that issues, mocks and reviews point at. It does not describe today's build; gaps between the two become issues.

## The apps

| App | What it is | Page |
|---|---|---|
| Meteora | Liquidity pools (DLMM): find a pool that earns, open a position, watch it, take it out | [[Apps: Meteora|Apps-Meteora]] |
| Polymarket | Prediction markets | no page yet |
| Phoenix | Perps | no page yet |
| Pacifica | Perps | no page yet |

## Rules that hold for every app

- **Every kind of user can do everything.** Email, Google and external Solana wallets all work on every app screen. If one cannot, that is a bug, not a limit.
- **The user signs every money move.** MyBoon never holds the money.
- **Positions live in the Wallet.** The Apps tab is for finding and opening; the Wallet app view is for watching and closing. (Decision D53 in [[Decision-Log]].)
- **A blocked action says why**, in plain words and with what to do next. Raw technical text never reaches the user.
- **One theme, a small hint per app.** Every app screen uses MyBoon's own theme: gold-outline buttons and swipes, the app's blue only for selection, green and red only for up/down and in/out of range, one border colour. Each app gets **one small hint colour taken from its own look**, shown only as a hint (a mark, a dot, a highlight), in two or three small places per screen, never on buttons or borders. Meteora's is orange. [Bibhu: 2026-12-08] The hint is one per-app token, so Phoenix, Pacifica and Polymarket get their own later.

## Add an app page

Use [[Apps: Meteora|Apps-Meteora]] as the shape: goal and user, one section per screen (what goes on it, and the files it lives in), money and trust, what is not in round one, build order, yes/no checks, decisions. Mark every decision as Bibhu's or proposed.

