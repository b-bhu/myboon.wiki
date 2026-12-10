# Wallet test cases (end to end, user view)

Date: 2026-12-10 (rev 2: reviewed by a second agent against the wiki, the mock and the code)
Docs: [[Wallet]], mock [wallet.html at commit `9281daa`](https://github.com/b-bhu/myboon/blob/9281daa39c98d8370696ddf1c166cd901e912443/docs/design/wallet.html). Move has its own page: [[Wallet Move test cases|Wallet-Move-Test-Cases]]. Wallet connection is a different module: [[Wallet Connection|Wallet-Connection]].
Code: `apps/hybrid-expo/features/wallet/*`, `features/swap/*`, `features/home/HomeScreen.tsx`
Build under test: `main` at `f3800f6e` (Send #1129 #1130 #1131 #1133, Receive #1144, hand-offs #1145, old profile screens retired #1146, one shared summary #1147, Portfolio empty copy #1148), served by the local Metro to the Android emulator (1080x2400).
Scope: the whole Wallet as a person uses it: the four modes, the Portfolio, the app views and the account block. **Out of scope: Move** (parked, known buggy; only its tab is looked at), Meteora position actions, Polymarket redeem and cash out (need funded accounts), the connection and signing model.

## How to read this

- **Run**: `Emulator` (the agent drives the app with adb, **no money moves**), `Device` (a real signature moves real money: Bibhu swipes, the agent verifies the screens and numbers afterwards), `Unit` (covered in CI), `Skip` (not safe or not possible here; the reason is in the row).
- **Status**: `Not run`, `Pass`, `Fail` (a bug), `Blocked`, `Confirm` (the expected answer is a question for the owner).

## 0. The test wallet and the rules of this run

| Item | Value |
|---|---|
| Solana wallet | embedded (Privy), `6uFL…1p3g`, about 0.1978 SOL and 7.28 USDC (about $19) |
| EVM wallet | embedded, `0xDd79…1E40`, empty |
| App balances | none (Polymarket, Phoenix, Pacifica, Meteora all empty or under $1) |
| Swap budget | 1 USDC and a small amount of SOL; keep at least 0.005 SOL for fees |
| Send recipient (Device rows only) | `7iNJ…Vo9C` (owner supplied) |
| Send amount (Device) | 0.10 USDC, plus about 0.002 SOL rent if the recipient has no USDC account |

**Rules for the agent**
1. Never swipe a confirm slider, tap Disconnect or Delete account, or run Move.
2. **Every Emulator row in section C uses the wallet's own address as the recipient** (copy it from Receive first; self-send is valid). The owner's address is typed only in Device rows. Never leave a Send or Swap slider ready (valid address and amount) while doing any adb swipe, drag, scroll or pull-to-refresh: clear the address or amount first.
3. Tap the About rows, Disconnect and copy icons by accessibility label (uiautomator), never by coordinate: "Delete account" sits 44px under "Terms of service".
4. Swap remembers its last pair per wallet. **Start of run:** set Swap to SOL → USDC. **End of run:** set it back.
5. After any money step wait more than 20 seconds (the server caches the summary for 15 s) and pull to refresh before comparing numbers.
6. Android Back on the Wallet root leaves the app. Run the Back rows last.

**Numbers: each surface formats differently, the underlying balance must be the same**

| Surface | USDC 7.2795 shows as | SOL 0.1978 shows as |
|---|---|---|
| Swap card | 7.2795 (4 decimals, cut) | 0.1978 |
| Spot token list | 7.28 (rounded; values under 1 print in full) | 0.1978… (full) |
| Send "Bal" | 7.27 (2 decimals, cut) | n/a |
| Send amount after Max | 7.2795 | n/a |

## A. Wallet shell and the four modes

| ID | Steps | Expected | Run | Status |
|---|---|---|---|---|
| A1 | Open the Wallet tab | Mode switch reads Swap, Move, Send, Receive; Swap selected | Emulator | Not run |
| A2 | Tap each mode and compare the body | Same body height in all four; the Portfolio below does not jump | Emulator | Not run |
| A3 | Type 0.01 in Swap, switch to Send, back to Swap | Swap keeps its pair and amount | Emulator | Not run |
| A4 | Switch mode away from Send (address typed) and back | Send starts empty, no stale receipt (a mode switch unmounts it) | Emulator | Not run |
| A5 | Switch mode away from Receive on EVM and back | Receive opens on Solana | Emulator | Not run |
| A6 | Switch tab Wallet → Feed → Wallet (Feed, Apps and Wallet are hidden, not unmounted) | Mode stays as left; the panel keeps its own state (Send address, amount and receipt; Receive EVM tab; Swap form); sheet at rest; keyboard closed. Also Receive EVM → Feed → Wallet: still on EVM | Emulator | Not run |
| A7 | Look at the header; tap the bell; tap the avatar | Wordmark, bell and avatar; the bell opens a sheet "Notifications are not available yet." and closes; the avatar opens the account sheet and closes | Emulator | Not run |
| A8 | Tap Move (view only, enter nothing) | Opens the Move body at the same height; no "Coming soon" tile | Emulator | Not run |
| A9 | Open the amount keyboard in Swap, then in Send, then the address keyboard in Send | The slider and strip stay visible above the keyboard (the wiki says keyboards up to about 316px; Send and Receive get no lift refs in `HomeWalletOverview.tsx`, so Send is likely to Fail) | Emulator | Confirm |
| A10 | Drag the Portfolio sheet up and down (no slider ready) | Follows the finger, header stays, the panel is covered when raised, returns to rest | Emulator | Not run |
| A11 | Tap a mode while a swap or send is pending | The mode switch is locked until it ends | Device | Not run |
| A12 | Drag the Portfolio sheet while a swap or send is pending | The sheet cannot be dragged (scrolling is off while busy) | Device | Not run |


**Screens**

| Move body (view only) | Bell sheet |
|---|---|
| ![Move body (view only)](images/wallet/move-view.png) | ![Bell sheet](images/wallet/bell-sheet.png) |

## B. Swap (same chain, Jupiter)

| ID | Steps | Expected | Run | Status |
|---|---|---|---|---|
| B1 | Pair is SOL → USDC (flip back if not). Open Swap | Each card shows its own balance (SOL 0.1978, USDC 7.2795 at the start); slider off | Emulator | Not run |
| B2 | Enter 0.01 SOL | A quote loads: receive amount, Rate, Slippage (Auto), Min received; slider on | Emulator | Not run |
| B3 | Compare the quote | Receive is about 0.01 times the SOL price in the Spot list; the Rate, Slippage and Min received row agrees with the two amounts | Emulator | Not run |
| B4 | Empty or 0 amount | Slider off, "Enter an amount" | Emulator | Not run |
| B5 | Tap Max on the Pay card (SOL) | Fills the balance minus the 0.005 SOL fee reserve. Swap has only Max (no 25/50/75 chips: those are Send and Move). Max is hidden when the balance is 0 | Emulator | Not run |
| B6 | Flip, then Max on USDC | Fills 7.2795 (the whole USDC balance) | Emulator | Not run |
| B7 | Enter 0.2 SOL (more than the balance) | Status line "Not enough SOL"; no quote crash | Emulator | Not run |
| B8 | Tap flip with 0.01 typed | The typed number stays as the new Pay amount (0.01 USDC); balances follow their tokens; a new quote loads | Emulator | Not run |
| B9 | Open the Pay token picker; search USDC and SOL; select one | Held tokens first; search finds both; selecting updates icon, balance and quote | Emulator | Not run |
| B9b | Open the Receive-side picker; search for a name with no match | An empty list, no crash (a picker error row with Retry shows only when the network fails: see H8) | Emulator | Not run |
| B10 | Choose USDC as Pay while Receive is USDC | The sides swap (Receive becomes SOL); the typed amount is kept; never a same-token quote | Emulator | Not run |
| B11 | Type `1,5`; `.5`; `1.2.3`; `007` | 1.5; 0.5; 1.2; 7 | Emulator | Not run |
| B12 | Type more decimals than the token has | Extra digits are ignored | Emulator | Not run |
| B13 | Open Slippage, pick another preset | Min received changes; the choice shows on the row | Emulator | Not run |
| B13b | Custom slippage 60 | "Slippage must be between 0% and 50%"; slider off | Emulator | Not run |
| B13c | An extreme but valid slippage | "Confirm slippage in settings"; the sheet asks to type CONFIRM before it is accepted | Emulator | Confirm |
| B14 | Change the amount while a quote loads | The last amount wins; no old quote flashes | Emulator | Not run |
| B14b | Leave a quote on screen for 25 seconds | It refreshes about every 10 s with no flicker; the slider stays on | Emulator | Not run |
| B15 | Amount 0.000001 SOL | Facts line "No route for 0.000001 SOL. Try a smaller amount."; slider small "No route", big "Try a different amount" (the copy asks for a smaller amount in one place and a different amount in the other: log for the owner) | Emulator | Confirm |
| B16 | (Bibhu) Swap 1 USDC → SOL: swipe | Slider walks "Step 1 of 3 Preparing…", "Step 2 of 3 Confirming", "Step 3 of 3 Swapping…"; cards and mode switch locked; then green "+N SOL received", small line "Done · $… fees · took Ns", and the facts row becomes "Receipt: sent 1 USDC · got N SOL" | Device | Not run |
| B17 | After B16 (wait 20 s, pull to refresh) | USDC is 1 lower and SOL up by about the quote on the Swap cards, the Spot list and the Portfolio total (G rows). The receive card may say "Balance is still updating. Pull down to refresh." for a moment (expected, not a bug) | Device | Not run |
| B18 | (Bibhu) Swap a small amount of SOL → USDC | Same states; balances move the other way; at least 0.005 SOL stays | Device | Not run |
| B19 | (Bibhu, only if a signature prompt ever shows) cancel the signature | Back to ready, nothing spent. The embedded Privy wallet signs silently, so this may never be reachable: mark Unit if no prompt appears | Device | Confirm |
| B20 | Quote fails (network off) | The slider says the quote could not load and offers a retry | Emulator | Not run |
| B21 | Enter 0.195 SOL (balance 0.1978) | Slider off, "Keep 0.005 SOL for fees" | Emulator | Not run |
| B21b | Swipe-time failure for fees | "Add a little SOL for network fees." | Unit | Not run |
| B22 | Price moves between quote and swipe | "Price changed. Tap to see the new price." | Unit | Not run |
| B23 | Leave Swap with an unsent amount and return (mode switch) | Form kept (see A3) | Emulator | Not run |


**Screens**

| Swap, idle | Quote for 0.01 SOL | Slippage settings |
|---|---|---|
| ![Swap, idle](images/wallet/swap-idle.png) | ![Quote for 0.01 SOL](images/wallet/swap-quote.png) | ![Slippage settings](images/wallet/swap-slippage.png) |

| Token picker | "Not enough SOL" |
|---|---|
| ![Token picker](images/wallet/swap-picker.png) | !["Not enough SOL"](images/wallet/swap-not-enough-sol.png) |

## C. Send (Solana USDC)

All Emulator rows use the wallet's own address as recipient. First copy it: Receive → Copy Solana address (D3).

| ID | Steps | Expected | Run | Status |
|---|---|---|---|---|
| C1 | Open Send | Same dark panel as Swap; YOU SEND; USDC icon and name in the pill; "Bal 7.27 · Max"; bottom line "Solana" and "≈ $0.00" | Emulator | Not run |
| C2 | Compare Bal with the Swap USDC card | Same balance in different formats (Bal 7.27, Swap 7.2795) | Emulator | Not run |
| C3 | Tap 50% | Amount is half of 7.2795 (3.63975), not half of the dollar value; the chip shows the gold ring. Same for 25% and 75% | Emulator | Not run |
| C4 | Tap Max (chip), then Max (header) | Both fill 7.2795, not 7.278798 (issue #1120 regression) | Emulator | Not run |
| C5 | Type an amount | "≈ $" line follows it to cents | Emulator | Not run |
| C6 | Type letters, a second point, 7 decimals, `1,5`, `.5`, `1.2.3`, `007` | Letters ignored; 6 decimals at most; 1.5; 0.5; 1.2; 7 | Emulator | Not run |
| C7 | Amount 0 or "." | Slider off, "Enter an address and amount" | Emulator | Not run |
| C8 | Own address valid, amount above the balance | Amount turns the error colour; slider off, "Not enough USDC" | Emulator | Not run |
| C9 | Own address valid, amount = Max | Slider on (**do not swipe**) | Emulator | Not run |
| C9b | After C9 clear the address | Slider off | Emulator | Not run |
| C10 | Type the address; check the card | Edge tinted; "Valid Solana address" with a check; slider reads "{amount} USDC to {first 4}…{last 4}" | Emulator | Not run |
| C10b | Amount with 6 decimals, long balance | Each strip line stays on one line (ellipsis) | Emulator | Not run |
| C11 | Add a trailing space to a valid address | Still valid; the field holds the trimmed text | Emulator | Not run |
| C12 | Address of 31 and of 45 characters, and with `0`, `O`, `I`, `l` | "This is not a Solana address."; slider off | Emulator | Not run |
| C13 | 32 valid letters that are not a 32-byte key (`z` x32) | Same error | Emulator | Not run |
| C14 | Tap Paste with the own address copied from Receive | Fills; valid | Emulator | Not run |
| C14b | Paste with an empty clipboard; with non-address text | Nothing changes; the text shows "This is not a Solana address." | Emulator | Not run |
| C15 | Idle strip | "Network fee ~$0.001 · arrives in ~1 sec" and "Solana only · tokens you hold · no address book" | Emulator | Not run |
| C16 | Type an amount first, then the owner's recipient address (do not swipe; clear it afterwards) | If the recipient has no USDC account, the second strip line becomes "Includes ~0.002 SOL to create their USDC account" before the swipe | Emulator | Confirm |
| C17 | Keyboard open on the amount, then on the address | Slider and strip stay visible (see A9) | Emulator | Confirm |
| C18 | (Bibhu) Send 0.10 USDC to the owner's address: swipe | Pending: cards, chips and Paste locked; strip "Sending 0.1 USDC to 7iNJ…Vo9C" and "Confirming on Solana · about 1 sec"; slider "Step 1 of 1" and "Sending..."; mode switch locked | Device | Not run |
| C19 | After C18 confirms | Slider green "Sent · 0.1 USDC" with "Done · ~$0.001 fees · took Ns"; strip "Receipt: sent 0.1 USDC to 7iNJ…Vo9C" (plus the rent line when applied); Bal at once equals the old balance minus 0.10 | Device | Not run |
| C20 | 20 seconds later, pull to refresh | Bal unchanged (balance minus 0.10); Portfolio, Spot list and the Swap USDC card show the same new balance | Device | Not run |
| C21 | After C19 retype the amount (delete, enter 0.1) | The receipt clears; the slider is ready again (it is not swipeable while "done") | Device | Not run |
| C22 | Then send 0.10 again | Bal drops again from the local figure; it never jumps back up | Device | Not run |
| C23 | Signature cancelled | Back to ready, amount and address kept, no failed text (likely unreachable on the embedded wallet: see B19) | Device | Confirm |
| C24 | A send that fails before the network | Strip "Send failed. Solana did not confirm it. Your 0.1 USDC is still in your wallet."; slider "Send failed · money is safe" and "Slide to retry"; a retry sends once | Device | Not run |
| C25 | A send whose result is unknown | Slider "Step 1 of 1 · checking", "Tap to check again"; strip "Checking your send. It may still arrive."; never resent while unresolved | Unit | Not run |
| C26 | Recipient balance | On a block explorer the recipient's USDC rose by 0.10 | Device | Not run |
| C27 | After C19, check the Paste, chips and Max while pending (during C18) | All locked | Device | Not run |
| C28 | Network off, then open Send | "Bal" disappears, chips off; with an address and amount typed the slider reads "Balance unavailable" | Emulator | Not run |


**Screens**

| Send, idle | Valid address, amount 1 | Amount above the balance |
|---|---|---|
| ![Send, idle](images/wallet/send-idle.png) | ![Valid address, amount 1](images/wallet/send-valid.png) | ![Amount above the balance](images/wallet/send-not-enough.png) |

| Invalid address |
|---|
| ![Invalid address](images/wallet/send-invalid-address.png) |

## D. Receive

Use the visible Receive "Copy" button only (the wallet card also has a copy icon with a similar label).

| ID | Steps | Expected | Run | Status |
|---|---|---|---|---|
| D1 | Open Receive | Dark panel like the other modes; Solana tab; QR; full address; "Works on" with the Solana mark; strip "Solana address · SOL and SPL tokens" and "Send only Solana tokens to this address"; **Copy Solana address button visible** (gold outline on dark) | Emulator | Not run |
| D2 | Compare with the Solana card under the Portfolio (`6uFL…1p3g`) | Start and end of the address match | Emulator | Not run |
| D3 | Tap Copy | "Address copied" for about 1.5 s; clipboard holds the address (confirmed by Send's Paste, C14) | Emulator | Not run |
| D3b | Tap Copy twice quickly | The label returns once | Emulator | Not run |
| D4 | Tap EVM | 0x address; six chain marks (Base, Ethereum, Arbitrum, Polygon, Optimism, BNB); strip "One address for all EVM chains" and "Send only EVM tokens to this address"; button "Copy EVM address" (the Portfolio calls the same wallet "Polygon") | Emulator | Not run |
| D4b | Tap Copy on EVM | "Address copied"; the clipboard holds the 0x address | Emulator | Not run |
| D5 | Compare with the Polygon card (`0xDd79…1E40`) | Matches | Emulator | Not run |
| D6 | Decode the QR from a screenshot (needs a QR decoder on the host) | The raw address string, not a payment link | Emulator | Confirm |
| D7 | Long-press the address text | Text can be selected | Emulator | Not run |
| D8 | Compare the body height with Swap; toggle Solana and EVM several times | Same height, no layout jump | Emulator | Not run |
| D9 | A chain not connected, or an EVM wallet not set up | Note and Connect button inside the card | Skip: needs a wallet in that state | Not run |
| D10 | (Bibhu) Receive USDC from elsewhere | Balance rises on every surface after a refresh | Device | Not run |


**Screens**

| Receive, Solana | Address copied | Receive, EVM |
|---|---|---|
| ![Receive, Solana](images/wallet/receive-solana.png) | ![Address copied](images/wallet/receive-copied.png) | ![Receive, EVM](images/wallet/receive-evm.png) |

## E. Portfolio

| ID | Steps | Expected | Run | Status |
|---|---|---|---|---|
| E1 | Read the header | "Total balance · N apps", the total, the allocation bar | Emulator | Not run |
| E2 | Compare the totals | Portfolio total = Spot total + the apps (dust included) + Polymarket; the Solana card = Spot + Phoenix + Pacifica + Meteora (without Polymarket). With every app at 0, all three are equal. Record each figure | Emulator | Not run |
| E3 | Check the counts | "N apps" and "Apps · N" = connected apps (dust or not, rows can be 0); "Spot · N" = chain rows (1 when Spot is $1 or more); the token count lives in the Spot view | Emulator | Not run |
| E4 | Apps tab: some app connected, none at $1 or more | "Nothing above $1 in your apps yet." | Emulator | Not run |
| E4b | Apps tab: no app connected | "No app balances yet." | Skip: needs a wallet with no apps | Not run |
| E4c | Spot tab: dust only / nothing held | "Nothing above $1 in Spot yet." / "No spot holdings yet." | Skip: needs those balances | Not run |
| E5 | Switch Table, Map, Cards and back | Same data in each | Emulator | Not run |
| E5b | Force-stop and relaunch the app | The Table, Map or Cards choice is remembered (Map tile named "Spot · Solana", Cards "Spot") | Emulator | Confirm |
| E5c | Switch Apps ↔ Spot | The chosen view is kept | Emulator | Not run |
| E6 | Spot tab, Table | One "Spot" row with the Solana total; chevron opens the token list | Emulator | Not run |
| E7 | Spot tab, Map and Cards | One tile; tap opens the token list | Emulator | Not run |
| E8 | Pull the sheet fully up, pull down | Refresh control shows; values stay while it runs. (One shared request: Unit, `wallet-summary.store.test`) | Emulator | Not run |
| E9 | Wallet cards under the Portfolio | Addresses shortened; Solana card as in E2; the Polygon card shows "$0.00" or "—" (it uses its own balance read) | Emulator | Confirm |
| E10 | Tap the copy icon on each card (by label) | Address copied (paste into Send to confirm) | Emulator | Not run |
| E11 | Tap "Privacy policy" (by label) | The browser opens the privacy page; Back returns to the Wallet | Emulator | Not run |
| E12 | Delete account, Disconnect | Not tapped (Delete account opens an external page; Disconnect opens the disconnect sheet) | Skip: agent rule | Not run |
| E13 | First open after a cold start | Five skeleton rows, no spinner | Emulator | Confirm |
| E14 | First load fails (network off before the Wallet loads) | "Couldn't load your portfolio" with one Retry | Emulator | Not run |
| E15 | One app fails with a value held | The row shows the last value dimmed with a spinner and an age; never blanked | Unit | Not run |
| E16 | Portfolio with a funded app | Row summary line (Cash/Bets/P&L, Equity/open/P&L, Pools/unclaimed); tap opens the app view | Skip: no app funds | Not run |
| E17 | Dust rule | Rows under $1 are hidden; the header total still counts them; the Spot view says "N tokens · dust hidden" ("1 token" singular) | Emulator | Not run |
| E18 | Summary route returns 404 (not deployed) | A "demo data" tag and sample balances | Skip: needs a 404 | Not run |


**Screens**

| Apps, Table | Apps, Map | Apps, Cards |
|---|---|---|
| ![Apps, Table](images/wallet/portfolio-table.png) | ![Apps, Map](images/wallet/portfolio-map.png) | ![Apps, Cards](images/wallet/portfolio-cards.png) |

| Spot, Table |
|---|
| ![Spot, Table](images/wallet/portfolio-spot.png) |

## F. App views, the Spot token list and navigation

| ID | Steps | Expected | Run | Status |
|---|---|---|---|---|
| F1 | Open Spot from its Portfolio row | Header "Solana · Spot", the chain total, "N tokens · dust hidden", a row per token above $1 with balance, price and value | Emulator | Not run |
| F2 | For each row check balance times price | Equals the value within a cent | Emulator | Not run |
| F3 | Compare SOL and USDC rows with Swap | Same balances (formats per section 0) | Emulator | Not run |
| F4 | Tap the back arrow | Back to the Portfolio list | Emulator | Not run |
| F5 | Tap Swap on the SOL row | The view closes, Swap opens with SOL as Pay tagged "From Spot", pay pill locked, flip off | Emulator | Not run |
| F5b | Tap Swap on the USDC row | Pay USDC "From Spot" and Receive SOL (never the same token on both sides) | Emulator | Confirm |
| F5c | From a feed Buy or Sell token screen (`/spot`), tap Swap | The Wallet opens in Swap with that token as "From Spot" | Emulator | Not run |
| F5d | With the Portfolio sheet raised, tap Swap on a Spot row | **The sheet returns to rest** and the form is fully visible (issue #1139) | Emulator | Not run |
| F7 | Switch mode and back | The "From Spot" tag is gone and the pay pill is unlocked | Emulator | Not run |
| F8 | Android Back with an app view open | The view closes and the Wallet stays | Emulator | Not run |
| F8b | Back with the keyboard open | Closes the keyboard only | Emulator | Not run |
| F8c | Back with the sheet raised and no app view | Behaves as before | Emulator | Not run |
| F8d | Back from the Spot view | Returns to the Portfolio with the sheet still raised | Emulator | Not run |
| F9 | Android Back on the Wallet root (last row of the run) | Leaves the app; relaunch before continuing | Emulator | Not run |
| F10 | Use a market screen's profile or info entry (Polymarket, Phoenix, Pacifica) | Opens the Wallet with that app's view, not an old profile screen (issue #1138) | Emulator | Not run |
| F11 | After F10, read the app view (no positions) | Inbox icon, title and one line, no button; cash and value shown at the top | Emulator | Not run |
| F12 | Polymarket redeem, cash out, cancel | Done in the Wallet | Skip: needs a funded account | Not run |
| F13 | Phoenix and Pacifica TP/SL and cancel | Done in the Wallet | Skip: needs funded accounts | Not run |
| F14 | Meteora Manage, claim fees, remove liquidity | Done in the Wallet | Skip: needs a position | Not run |
| F15 | Deposit and Withdraw in an app view | Opens Move prefilled | Skip: Move is out of scope | Not run |
| F16 | Not connected panel | A Connect button in place of the body | Skip: needs a disconnected wallet | Not run |


**Screens**

| Spot token list | Swap from a Spot row | Polymarket app view |
|---|---|---|
| ![Spot token list](images/wallet/spot-view.png) | ![Swap from a Spot row](images/wallet/swap-from-spot.png) | ![Polymarket app view](images/wallet/polymarket-view.png) |

| Bug R1: Phoenix profile button |
|---|
| ![Bug R1: Phoenix profile button](images/wallet/phoenix-profile-not-found.png) |

## G. Numbers must agree (after every money step; wait 20 s and refresh)

| ID | Check | Expected | Run | Status |
|---|---|---|---|---|
| G1 | SOL on Swap, Spot list | Same balance, per-surface formats | Emulator | Not run |
| G2 | USDC on Swap, Spot list, Send "Bal" | Same balance (7.2795 / 7.28 / 7.27). Any other difference is a Fail | Emulator | Not run |
| G3 | Portfolio total, Spot total, Solana card | As E2; record each figure and the time | Emulator | Not run |
| G4 | After a swap | G1 to G3 updated without reopening the screens | Device | Not run |
| G5 | After a send | G2 and G3 updated; Send "Bal" never goes back up | Device | Not run |
| G6 | Balances against a block explorer | Match within a cent | Device | Not run |
| G7 | Fee check | SOL spent per transaction is small (about 0.000005 SOL) plus rent when a USDC account is created | Device | Not run |
| G8 | Open the Spot view, then Swap, then Send | The same totals; no second summary request (Unit) | Emulator | Not run |
| G9 | Send "Bal" right after a swap | May lag up to 15 s (shared summary), then agrees | Device | Not run |

## H. Resilience and edge cases

| ID | Steps | Expected | Run | Status |
|---|---|---|---|---|
| H1 | Background the app during a pending swap or send, return | The run is still shown (pending, done or checking); never a clean form that can send the same thing twice | Device | Not run |
| H2 | Leave and reopen the Wallet with the sheet raised | Sheet at rest | Emulator | Not run |
| H3 | Switch tabs quickly several times | No crash and no blank block above the Portfolio | Emulator | Not run |
| H4 | System font scale 1.3 (restore to 1.0 afterwards) | Text does not overlap the slider or strip | Emulator | Confirm |
| H5 | Network drops mid-send | An unknown result is checked, never resent | Unit | Not run |
| H6 | Rapid repeated taps on chips, Max, flip | No crash, no wrong amounts | Emulator | Not run |
| H7 | Metro and console during the run | No red screens; known dev-only warnings noted (for example the Solana websocket) | Emulator | Not run |
| H8 | Network off: Swap and the token picker | Quote error with a retry; the picker shows its error row with Retry | Emulator | Not run |
| H9 | Network off then on | The Wallet recovers on retry without a restart | Emulator | Not run |

## Order of the run

1. Emulator rows A to H in the order A, D (to copy the address), C, B, E, F, G (reads), H. Network-off rows (B20, C28, E14, H8, H9) only if Metro runs through `adb reverse`; re-enable the network afterwards.
2. Hand the Device rows to Bibhu as a checklist: B16, B18, C18 to C22, D10 (and A11, A12, H1 while those run).
3. Run the G rows once after the Device rows; run F9 last.

## Results (emulator run, 2026-12-10, `main` at `f3800f6e`)

The Status columns above are the plan; this section is what happened. No money moved: no confirm slider was swiped, nothing in Move was run, Disconnect and Delete account were not tapped.

**Starting state differed from section 0.** USDC was 4.2795 (not 7.2795) and Polymarket held $3.00 cash: the owner had already moved money. The emulator is shared with the owner, who was also using it (a URL appeared in the clipboard), so a few figures moved during the run. Portfolio total ran $19.12 to $19.15 with the SOL price.

### Passed (checked on the emulator)

| Rows | What was seen |
|---|---|
| A1, A2, A3, A4, A5, A6, A7, A8, A10 | Mode order Swap, Move, Send, Receive; all four bodies end at the same height; Swap keeps its form across a mode switch; Send resets and Receive returns to Solana after a mode switch but both keep state across a tab switch; bell opens "Notifications are not available yet."; avatar opens the Wallets sheet (email, both addresses, Export / recovery, Disconnect: not tapped) |
| B1 to B6, B8 to B14b, B21, B23 | Quote 0.01 SOL gives 0.599 USDC, Rate 1 SOL = 59.9012 USDC, Min received 0.596; Max SOL = 0.192847515 (balance minus 0.005 reserve); Max USDC = 4.279527; "Not enough SOL" at 0.2; "Keep 0.005 SOL for fees" at 0.195; typing rules (`1,5` to 1.5, `.5` to 0.5, `1.2.3` to 1.2, `007` to 7, 9 decimals); flip keeps the typed number; picker lists held tokens, searches, and a no-match shows "No tokens found. Try a name or mint address."; same-token pick swaps the sides; slippage Auto, 0.5%, Custom, and 60 shows "Slippage must be between 0% and 50%."; the quote refreshed about every 10 s with the slider staying on |
| C1 to C15 | Send panel matches the mock; "Bal 4.27 · Max" (cut to 2 decimals); 25% = 1.069881, 50% = 2.139763, 75% = 3.209645, Max = 4.279527 (the real token balance); "≈ $" line follows the amount; letters, a second point and a 7th decimal are dropped; 0 and "." leave the slider off; amount 10 turns red with "Not enough USDC"; Max with the own address makes the slider ready (not swiped); trailing space accepted and trimmed; 31, 45, `0`, `O`, `I`, `l` and 32 x `z` all show "This is not a Solana address."; Paste round-trips the copied address; idle strip text exact |
| C16 | The owner's address `7iNJ…Vo9C` shows no rent line, so it already has a USDC account and a send there costs no rent |
| D1 to D5, D7, D8 | Receive in the dark panel, Copy visible; "Address copied" with a check; Solana strip and EVM strip exact; six EVM chain marks; both addresses match the wallet cards (`6uFL…1p3g`, `0xDd79…1E40`); toggling does not move the layout |
| E1 to E3, E5, E7, E9 to E11, E16, E17 | Total $19.15 = Spot $16.15 + Polymarket $3.00; Solana card = Spot; Table, Map and Cards agree (Polymarket $3.00 = 16%); Polymarket row shows "Cash $3.00 · Bets $0.00 · +$0.00"; copy icons work; Privacy policy opens the browser and Back returns to the app |
| F1 to F8, F8b, F10 (Polymarket), F11 | Spot view header, rows and totals agree with Swap and the Portfolio (SOL $11.87 + USDC $4.28 = $16.15; the old $19.28 vs $19.30 mismatch is gone); Swap on SOL opens Swap "From Spot" and the sheet returns to rest; Swap on USDC gives Pay USDC and Receive SOL; pay pill and flip locked; tag gone after a mode switch; Back closes the app view and the Wallet stays; Back with the keyboard open hides only the keyboard; the Polymarket profile icon opens the Wallet's Polymarket view (Cash $3.00, Deposit and Withdraw, "No positions yet" with no button, "No open orders", "No market activity yet") |
| G1 to G3, G8 | SOL 0.1978 / 0.197847515, USDC 4.2795 / 4.28 / 4.27 per surface format; totals agree across Portfolio, Spot view and wallet cards |
| H2, H3, H6 | No crash, no blank block after six rapid tab cycles; eight flips left the pair unchanged |

### Failed or needs a decision

| # | Row | Finding | Severity |
|---|---|---|---|
| R1 (see the Phoenix screenshot in section F) | F10 | **Phoenix and Pacifica market screens: the profile button opens "Phoenix market profile not found" / "Market profile not found".** `features/markets/VenueMarketListScreen.tsx:102` builds the route as `${adapter.routeBase}/profile`, so the cleanup in #1138 (which searched for literal route strings) missed it, and the deleted route now falls into the market route. Dead end for any user who taps it | High (regression) |
| R2 | B15 | A swap of 0.000001 SOL (about $0.00006) shows a live quote and a ready slider, with no "No route". Needs an owner decision on a minimum swap amount | Low (decision) |
| R3 | C12 | After an invalid address is cleared, the plain caption "Solana address" keeps the screen-reader label "Address error" (stale content description) | Low (accessibility) |
| R4 | F-views | A dark stub of the selected mode tab peeks out behind the top edge of an app view | Cosmetic |
| R5 | D4 | The Base chain mark is a plain blue disc | Cosmetic |
| R6 | F8 | After Back closes the Spot view the Portfolio sheet stops partway up, not at rest or fully raised | Cosmetic |
| R7 | E15 | The Polymarket row went stale ("6m ago", then "7m ago", with Retry) for about ten minutes while refreshes failed, then recovered on its own; it also showed "Couldn't load" earlier in the day. The Polymarket summary slot is the flakiest source; check the API and the rate limit | Medium (check) |
| R8 | A-views | While an app view is open, the Swap and Portfolio controls behind it stay in the accessibility tree (they showed up in the UI dump). Confirm with TalkBack | Low (accessibility, confirm) |

### Not run (and why)

| Rows | Reason |
|---|---|
| A9, C17 | The emulator uses Android's small floating keyboard, so keyboard cover cannot be judged. Send and Receive get no keyboard-lift refs in `HomeWalletOverview.tsx`, so Send is the likely failure: check on a device with a docked keyboard |
| B7 to B20 network rows, C28, E13 to E14, H5, H8, H9 | Dropping the network would cut the owner's own Metro and API link while they are testing; E13 needs an app restart. Do these together |
| E4, E4b, E4c | The state changed: Polymarket now holds $3, so "Nothing above $1 in your apps yet." can no longer show |
| E8 | A pull-down gesture moved the sheet instead of showing the refresh spinner; the refresh could not be confirmed through adb |
| F5c, F9, F12 to F16, H4 | F9 leaves the app and would change the owner's screen history; the others need funded apps, Move, or a system font change |
| B16 to B19, C18 to C27, D10, G4 to G7, A11, A12, H1 | Real money: Bibhu swipes (checklist below) |

### Device run: swaps (owner swiped, screen recorded, 2026-12-10)

The owner swiped three swaps while the emulator screen was recorded. The agent did not swipe; it read the recording frame by frame. This covers rows B16 to B18 (the Send rows C18 to C27 are still open).

| Swipe | What happened | Times from the recording |
|---|---|---|
| 1. 0.1 USDC to SOL, Auto slippage | Completed. Receipt "DONE · < $0.01 FEES · TOOK 4S" and "+0.001685 SOL received" | Drag about 0.75 s; "Step 1 of 3 Preparing…" about 1.25 s; "Step 2 of 3 Confirming" about 1.25 s; "Step 3 of 3 Swapping…" about 1.75 s; receipt at +4.5 s. The SOL balance card changed from 0.2146 to 0.2163 only 6.5 s after the receipt |
| 2. 1 USDC to SOL, Auto slippage | **Failed** about 1 s into "Preparing" with a red "PRICE CHANGED. Tap to see the new price." The new quote was slightly better (minimum received 0.0168 vs 0.01676 SOL), yet it blocked. The owner had to tap and swipe again | About 1 s from the swipe to the error |
| 3. 1 USDC to SOL, 0.5% slippage | Completed. Receipt "TOOK 5S", "+0.01684 SOL received" | Preparing about 1.5 s; Confirming about 1 s; Swapping about 2 s. At 4 s after the receipt the cards still showed USDC 3.1795 and SOL 0.2163; they showed 2.1795 and 0.2331 by about 9.5 s |

New findings from this run:

| # | Finding | Severity |
|---|---|---|
| R9 | The Swap cards, Spot list and Portfolio total stay at the old balances for 4 to 9.5 s after the receipt shows. After a confirmed swap the app re-reads balances every 3 s (`SWAP_BALANCE_POLL_MS` in `useSwapController.ts`) until the received token rises | Medium (feels late) |
| R10 | On Auto slippage the swap is often blocked with "Price changed". Auto takes the provider's tolerance (about 0.24% to 0.48% on the quotes seen); the app refuses to sign when the simulated output is below that minimum (`swap-transaction-validation.ts`, `SIMULATED_OUTPUT_BELOW_MINIMUM`). The expiry check and the new-quote check show the same message. At a fixed 0.5% it passed | Medium (decision) |

R9 is covered by issue #1161 (decide swap success from the chain and update balances from the confirmed transaction). R10 has no issue yet: the proposal is to floor Auto at 0.5%, retry once silently, and give the expiry case its own message.
### Device checklist for Bibhu (real money)

Steps 1 and 2 were done by the owner on 2026-12-10 (see the swap run above). Steps 3 to 6 are still open.

Do these in order. After each one, wait 20 seconds, pull to refresh, and send me the screens; I will check every number.

1. **Swap 1 USDC to SOL (B16, B17).** Swap tab: flip so Pay is USDC and Receive is SOL, enter 1, wait for the quote, swipe. Expect the slider to walk Step 1 of 3 Preparing, Step 2 of 3 Confirming, Step 3 of 3 Swapping, the mode switch locked, then a green "+N SOL received" and the receipt line "Receipt: sent 1 USDC · got N SOL". Then USDC is 1 lower (about 3.2795) and SOL is up by about the quoted amount on the Swap cards, the Spot list and the Portfolio total, with the receive card possibly saying "Balance is still updating" for a moment.
2. **Swap a little SOL to USDC (B18).** For example 0.01 SOL; same states; at least 0.005 SOL stays.
3. **Send 0.10 USDC to `7iNJ…Vo9C` (C18 to C22).** While it runs, cards, chips and Paste lock and the mode switch is locked; after it confirms the slider is green "Sent · 0.1 USDC", the strip says "Receipt: sent 0.1 USDC to 7iNJ…Vo9C", and "Bal" is at once the old balance minus 0.10. Twenty seconds later "Bal" must not jump back up. Retype the amount, then send 0.10 again: "Bal" drops again. No rent line is expected for this recipient.
4. **Check the recipient and your own numbers on a block explorer (C26, G6, G7).** The recipient's USDC rose by 0.10 per send; your SOL fell by about 0.000005 per transaction.
5. **Receive (D10), optional.** Send a small amount of USDC from another wallet to the Solana address on the Receive tab.
6. **Keyboard on a real device (A9, C17).** Open the amount keyboard in Swap and in Send, and the address keyboard in Send: the slider and strip must stay visible.
