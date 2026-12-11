# Wallet module test cases

Date: 2026-12-10 (reviewed by a second agent against the wiki, the mock and the code). One page for the whole Wallet module, in the same two parts as the [[Wallet]] page: **Part 1, the action panel** (Swap, Move, Send, Receive) and **Part 2, the portfolio** (with the app views).
Docs: [[Wallet]], mock [wallet.html at commit `9281daa`](https://github.com/b-bhu/myboon/blob/9281daa39c98d8370696ddf1c166cd901e912443/docs/design/wallet.html). Wallet connection is a different module: [[Wallet Connection|Wallet-Connection]].
Code: `apps/hybrid-expo/features/wallet/*`, `features/swap/*`, `features/home/HomeScreen.tsx`
Build under test: `main` at `f3800f6e` (Send #1129 #1130 #1131 #1133, Receive #1144, hand-offs #1145, old profile screens retired #1146, one shared summary #1147, Portfolio empty copy #1148), served by the local Metro to the Android emulator (1080x2400).
Scope: the whole Wallet as a person uses it: the four modes, the Portfolio, the app views and the account block. **Move** has its own cases in section 1.3 (written 2026-12-07); the 2026-12-10 emulator run only looked at its tab. Not covered: Meteora position actions, Polymarket redeem and cash out (need funded accounts), the connection and signing model.

## How to read this

- **Run**: `Emulator` (the agent drives the app with adb, **no money moves**), `Device` (a real signature moves real money: Bibhu swipes, the agent verifies the screens and numbers afterwards), `Unit` (covered in CI), `Skip` (not safe or not possible here; the reason is in the row).
- **Status** is what happened in the 2026-12-10 run: `Pass`, `Fail` (a bug, with its finding R-number), `Partial` (only part of the row was checked), `Blocked` (could not be judged on the emulator), `Not run` (not reached this time; see "Not run" in the Results), `Skip` (needs a state or a power the agent does not have), `Unit (CI)` (covered by a unit test, not run by hand), `Waiting for owner` (needs a real signature, so Bibhu swipes), `Confirm` (the expected answer is a question for the owner). Move cases (section 1.3) keep the status they had on 2026-12-07.

## Test wallet and rules of this run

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
2. **Every Emulator row in section 1.4 (Send) uses the wallet's own address as the recipient** (copy it from Receive first; self-send is valid). The owner's address is typed only in Device rows. Never leave a Send or Swap slider ready (valid address and amount) while doing any adb swipe, drag, scroll or pull-to-refresh: clear the address or amount first.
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

## Part 1. Action panel

The four modes under the gold header: Swap, Move, Send, Receive. One panel, one height. See [[Wallet]], section 1.

### 1.1 Shell and the four modes

| ID | Steps | Expected | Run | Status |
|---|---|---|---|---|
| SH-1 | Open the Wallet tab | Mode switch reads Swap, Move, Send, Receive; Swap selected | Emulator | Pass |
| SH-2 | Tap each mode and compare the body | Same body height in all four; the Portfolio below does not jump | Emulator | Pass |
| SH-3 | Type 0.01 in Swap, switch to Send, back to Swap | Swap keeps its pair and amount | Emulator | Pass |
| SH-4 | Switch mode away from Send (address typed) and back | Send starts empty, no stale receipt (a mode switch unmounts it) | Emulator | Pass |
| SH-5 | Switch mode away from Receive on EVM and back | Receive opens on Solana | Emulator | Pass |
| SH-6 | Switch tab Wallet → Feed → Wallet (Feed, Apps and Wallet are hidden, not unmounted) | Mode stays as left; the panel keeps its own state (Send address, amount and receipt; Receive EVM tab; Swap form); sheet at rest; keyboard closed. Also Receive EVM → Feed → Wallet: still on EVM | Emulator | Pass |
| SH-7 | Look at the header; tap the bell; tap the avatar | Wordmark, bell and avatar; the bell opens a sheet "Notifications are not available yet." and closes; the avatar opens the account sheet and closes | Emulator | Pass |
| SH-8 | Tap Move (view only, enter nothing) | Opens the Move body at the same height; no "Coming soon" tile | Emulator | Pass |
| SH-9 | Open the amount keyboard in Swap, then in Send, then the address keyboard in Send | The slider and strip stay visible above the keyboard (the wiki says keyboards up to about 316px; Send and Receive get no lift refs in `HomeWalletOverview.tsx`, so Send is likely to Fail) | Emulator | Blocked (floating keyboard) |
| SH-10 | Drag the Portfolio sheet up and down (no slider ready) | Follows the finger, header stays, the panel is covered when raised, returns to rest | Emulator | Pass |
| SH-11 | Tap a mode while a swap or send is pending | The mode switch is locked until it ends | Device | Waiting for owner |
| SH-12 | Drag the Portfolio sheet while a swap or send is pending | The sheet cannot be dragged (scrolling is off while busy) | Device | Waiting for owner |


**Screens**

| Move body (view only) | Bell sheet |
|---|---|
| ![Move body (view only)](images/wallet/move-view.png) | ![Bell sheet](images/wallet/bell-sheet.png) |

### 1.2 Swap (same chain, Jupiter)

| ID | Steps | Expected | Run | Status |
|---|---|---|---|---|
| SWAP-1 | Pair is SOL → USDC (flip back if not). Open Swap | Each card shows its own balance (SOL 0.1978, USDC 7.2795 at the start); slider off | Emulator | Pass |
| SWAP-2 | Enter 0.01 SOL | A quote loads: receive amount, Rate, Slippage (Auto), Min received; slider on | Emulator | Pass |
| SWAP-3 | Compare the quote | Receive is about 0.01 times the SOL price in the Spot list; the Rate, Slippage and Min received row agrees with the two amounts | Emulator | Pass |
| SWAP-4 | Empty or 0 amount | Slider off, "Enter an amount" | Emulator | Pass |
| SWAP-5 | Tap Max on the Pay card (SOL) | Fills the balance minus the 0.005 SOL fee reserve. Swap has only Max (no 25/50/75 chips: those are Send and Move). Max is hidden when the balance is 0 | Emulator | Pass |
| SWAP-6 | Flip, then Max on USDC | Fills 7.2795 (the whole USDC balance) | Emulator | Pass |
| SWAP-7 | Enter 0.2 SOL (more than the balance) | Status line "Not enough SOL"; no quote crash | Emulator | Pass |
| SWAP-8 | Tap flip with 0.01 typed | The typed number stays as the new Pay amount (0.01 USDC); balances follow their tokens; a new quote loads | Emulator | Pass |
| SWAP-9 | Open the Pay token picker; search USDC and SOL; select one | Held tokens first; search finds both; selecting updates icon, balance and quote | Emulator | Pass |
| SWAP-9b | Open the Receive-side picker; search for a name with no match | An empty list, no crash (a picker error row with Retry shows only when the network fails: see RES-8) | Emulator | Pass |
| SWAP-10 | Choose USDC as Pay while Receive is USDC | The sides swap (Receive becomes SOL); the typed amount is kept; never a same-token quote | Emulator | Pass |
| SWAP-11 | Type `1,5`; `.5`; `1.2.3`; `007` | 1.5; 0.5; 1.2; 7 | Emulator | Pass |
| SWAP-12 | Type more decimals than the token has | Extra digits are ignored | Emulator | Pass |
| SWAP-13 | Open Slippage, pick another preset | Min received changes; the choice shows on the row | Emulator | Pass |
| SWAP-13b | Custom slippage 60 | "Slippage must be between 0% and 50%"; slider off | Emulator | Pass |
| SWAP-13c | An extreme but valid slippage | "Confirm slippage in settings"; the sheet asks to type CONFIRM before it is accepted | Emulator | Not run |
| SWAP-14 | Change the amount while a quote loads | The last amount wins; no old quote flashes | Emulator | Pass |
| SWAP-14b | Leave a quote on screen for 25 seconds | It refreshes about every 10 s with no flicker; the slider stays on | Emulator | Pass |
| SWAP-15 | Amount 0.000001 SOL | Facts line "No route for 0.000001 SOL. Try a smaller amount."; slider small "No route", big "Try a different amount" (the copy asks for a smaller amount in one place and a different amount in the other: log for the owner) | Emulator | Closed by decision (no minimum swap amount) |
| SWAP-16 | (Bibhu) Swap 1 USDC → SOL: swipe | Slider walks "Step 1 of 3 Preparing…", "Step 2 of 3 Confirming", "Step 3 of 3 Swapping…"; cards and mode switch locked; then green "+N SOL received", small line "Done · $… fees · took Ns", and the facts row becomes "Receipt: sent 1 USDC · got N SOL" | Device | Pass (owner swipe, recorded) |
| SWAP-17 | After SWAP-16 (wait 20 s, pull to refresh) | USDC is 1 lower and SOL up by about the quote on the Swap cards, the Spot list and the Portfolio total (G rows). The receive card may say "Balance is still updating. Pull down to refresh." for a moment (expected, not a bug) | Device | Fail (R9, balances late) |
| SWAP-18 | (Bibhu) Swap a small amount of SOL → USDC | Same states; balances move the other way; at least 0.005 SOL stays | Device | Waiting for owner |
| SWAP-19 | (Bibhu, only if a signature prompt ever shows) cancel the signature | Back to ready, nothing spent. The embedded Privy wallet signs silently, so this may never be reachable: mark Unit if no prompt appears | Device | Not run |
| SWAP-20 | Quote fails (network off) | The slider says the quote could not load and offers a retry | Emulator | Not run |
| SWAP-21 | Enter 0.195 SOL (balance 0.1978) | Slider off, "Keep 0.005 SOL for fees" | Emulator | Pass |
| SWAP-21b | Swipe-time failure for fees | "Add a little SOL for network fees." | Unit | Unit (CI) |
| SWAP-22 | Price moves between quote and swipe | "Price changed. Tap to see the new price." | Unit | Unit (CI), seen live (R10) |
| SWAP-23 | Leave Swap with an unsent amount and return (mode switch) | Form kept (see SH-3) | Emulator | Pass |


**Screens**

| Swap, idle | Quote for 0.01 SOL | Slippage settings |
|---|---|---|
| ![Swap, idle](images/wallet/swap-idle.png) | ![Quote for 0.01 SOL](images/wallet/swap-quote.png) | ![Slippage settings](images/wallet/swap-slippage.png) |

| Token picker | "Not enough SOL" |
|---|---|
| ![Token picker](images/wallet/swap-picker.png) | !["Not enough SOL"](images/wallet/swap-not-enough-sol.png) |

### 1.3 Move

Move pays from one place and receives at another: an app that holds cash or a token in the Solana wallet. These cases were written on 2026-12-07 and were not part of the 2026-12-10 emulator run (Move was parked as buggy). Their IDs (PLAN, DATA, QUOTE, PW, PD, PP, SW, RUN, SIG, UI, K, W) belong to this section. Spec: [wallet-move-flow.md](https://github.com/b-bhu/myboon/blob/main/docs/specs/wallet-move-flow.md).

#### 0. What is true about signing today

This is the constraint the cases are written against.

1. **Polymarket is the only EVM-side app, and Move never shows chains.** The user sees "Polymarket", not Polygon.
2. **Polymarket withdraw needs no Solana signature and no gas.** It needs only the Polymarket client (`polymarketClient`); the relayer pays gas and the embedded Privy signer works in the background, so there is no wallet prompt. The planner skips the SOL-for-fees check when every step is a Polymarket withdraw (`solOnly` in `move-plan.ts`).
3. **Polymarket deposit is a Solana step.** It is a USDC transfer signed by the Solana wallet (`signTransaction`) and it costs SOL for the network fee, so the 0.005 SOL reserve applies. There is still no Polygon signature or gas.
4. **Every other step is a Solana transaction:** swap (Jupiter), Phoenix deposit and withdraw, Pacifica deposit, Pacifica withdraw (needs `signMessage`). All need SOL for fees.
5. **A user with an external Solana wallet (MWA) still needs a Privy login for Polymarket.** The two signers coexist.

##### Routes (steps in order, each only when needed)

| From | To | Steps | Needs SOL for fees? | Needs a Solana prompt? |
|---|---|---|---|---|
| Polymarket | Solana USDC | withdraw (1) | No | No |
| Polymarket | SOL or other token | withdraw, swap (2) | Yes (the swap) | Yes (the swap) |
| Polymarket | Phoenix or Pacifica | withdraw, deposit (2) | Yes (the deposit) | Yes |
| Phoenix or Pacifica | Solana USDC | withdraw (1) | Yes | Yes (Pacifica: message) |
| Phoenix or Pacifica | SOL or other token | withdraw, swap (2) | Yes | Yes |
| Phoenix or Pacifica | the other app | withdraw, deposit (2) | Yes | Yes |
| Phoenix or Pacifica | Polymarket | withdraw, deposit (2) | Yes | Yes |
| Solana USDC | any app | deposit (1) | Yes | Yes |
| SOL or other token | any app | swap, deposit (2) | Yes | Yes |
| Any Solana token | another Solana token | swap (1) | Yes | Yes |
| Anything | itself | not possible | | |

##### Wallet states to run each route against

| State | Solana wallet | Polygon wallet (Privy) |
|---|---|---|
| W1 | none (dormant) | embedded |
| W2 | embedded (Privy) | embedded |
| W3 | external (MWA) | embedded |
| W4 | external (MWA) | none (no Privy login) |
| W5 | embedded (Privy) | none |

---

#### 1. Known issues found on 2026-12-07

| # | What | Status |
|---|---|---|
| K1 | Move read Polymarket cash from the signing wallet, not the deposit wallet, so it showed 0 for a funded account | Fixed 12-07 |
| K2 | The swap-impact rule refused tiny withdrawals that cost cents ($3 refused) | Fixed 12-07 |
| K3 | The Solana row added Polymarket's cash, so $3 showed under both chains | Fixed 12-07 |
| K4 | Android blank block above Portfolio after scrolling the sheet (pull-to-refresh control re-wrapped the list) | Fixed 12-07 |
| K5 | **A wallet with 0 SOL skips the SOL-for-fees check.** The balances feed has no SOL entry for it, `solBalanceUi` becomes `null`, and the planner treats `null` as "unknown, no check". Polymarket → SOL and USDC → SOL then start and fail at the swap. | BUG |
| K6 | The swap API refuses Jupiter's gasless route (`UNSUPPORTED_SIGNER_LAYOUT`) and the app maps it to "This swap couldn't be built. Try a different amount." A different amount cannot help. | BUG (copy) |
| K7 | The failed-run view showed "Step 1 of 1 failed" and the From/To picks of the retried plan, not the original two-step run | Confirm |
| K8 | "Dismiss" overlaps the error line on a failed run | BUG (layout) |
| K9 | Move shows "0 USDC" for Polymarket for several seconds while the balance loads | BUG (honesty) |
| K10 | The quote said "< $0.01 fees" for $3 → ≈ $2.9066 received (about 9 cents, 3%) | Confirm |

---

#### 2. Planner and "Not possible" (`PLAN`)

| ID | Setup | Expected | Run | Status |
|---|---|---|---|---|
| PLAN-001 | Empty, zero, negative or non-numeric amount | Slider off, "Enter an amount" | Unit | Covered |
| PLAN-002 | From and To are the same app, the same token, or "Other token…" | "Not possible · Pick two different places" | Unit | Covered |
| PLAN-003 | Amount above the source balance (app cash or token) | "Not enough USDC in <app>" or "Not enough <symbol>", "Lower the amount" | Unit | Covered |
| PLAN-004 | Pacifica as source with $1 or less; Pacifica as destination with under $1 (check $1.00 exactly on each side) | Withdraw ≤ $1 refused ("charges $1 to withdraw"); deposit < $1 refused ("needs at least $1") | Unit | Covered |
| PLAN-005 | Any plan with a Solana step; SOL balance minus the moved SOL is under 0.005 | "Add a little SOL for network fees", "Keep 0.005 SOL in your wallet" | Unit | Covered |
| PLAN-006 | **Wallet holds 0 SOL** (no SOL entry in balances), route Polymarket → SOL, USDC → SOL, USDC → Phoenix, SOL-less swaps | Refused up front with the PLAN-005 copy. Today the check is skipped and the run fails mid-way (K5). | Unit + Emulator | BUG |
| PLAN-007 | Polymarket → Solana USDC with 0 SOL | Allowed (withdraw only, no Solana fee) | Unit | Covered |
| PLAN-008 | Balances failed to load (held list empty) with a Solana route | Refused or clearly "unknown", never a silent pass | Unit | Confirm |
| PLAN-009 | Two different mints that share one symbol as From and To | "Pick two different places" (the same-mint case is covered; the same-symbol case is not) | Unit | Confirm |
| PLAN-010 | Max on SOL as source | Leaves exactly 0.005 SOL, no float error | Unit | Covered |
| PLAN-011 | Polymarket cash is positive but only dust (under the bridge minimum) | Row selectable, quote says the minimum, no crash | Emulator | Not run |

#### 3. Balances and what the screen says (`DATA`)

| ID | Setup | Expected | Run | Status |
|---|---|---|---|---|
| DATA-001 | Polymarket funded, Privy login | Move shows the deposit wallet's cash | Unit | Fixed 12-07 |
| DATA-002 | Polymarket not enabled yet (no deposit wallet) | Row dimmed at 0, no crash, no request with a null address | Emulator | Not run |
| DATA-003 | Summary request fails or times out | Last good values stay, marked stale; never blank | Emulator | Confirm |
| DATA-004 | Balances request fails | SOL and USDC rows listed and dimmed, plan refuses Solana routes (PLAN-008) | Emulator | Confirm |
| DATA-005 | While balances load | Shows "loading", never "0 USDC" as if real (K9) | Emulator | BUG |
| DATA-006 | Solana row vs Polygon row | Solana shows only Spot/Meteora/Phoenix/Pacifica; Polygon shows Polymarket; portfolio total counts each dollar once | Unit | Fixed 12-07 |
| DATA-007 | After every settled step | Balances and summary refresh (`refreshTick`) and the lists update | Emulator | Not run |
| DATA-008 | Pull to refresh at the top of the sheet | Refreshes; the control never disappears mid-scroll | Unit | Fixed 12-07 |
| DATA-009 | Dust or unpriced token held | Not listed under the Solana wallet; reachable through "Other token…" with the unverified badge | Unit | Covered |

#### 4. Quote (`QUOTE`)

| ID | Setup | Expected | Run | Status |
|---|---|---|---|---|
| QUOTE-001 | Each route in the table above | Shows steps, fees, time and the amount the user gets | Emulator | Not run |
| QUOTE-002 | Polymarket → Solana, $3 | Quote appears: "1 step · fees · ~2 min · ≈ received" | Emulator | Fixed 12-07 |
| QUOTE-003 | Fee line vs received amount | The fee line accounts for everything that is deducted (K10) | Emulator | Confirm |
| QUOTE-004 | Withdraw under the bridge minimum | "Minimum withdrawal is $X USDC" | Unit | Covered |
| QUOTE-005 | Swap impact over 0.10% and ≥ $0.25 | "Not possible · Cost 0.xxx% too high" | Unit | Fixed 12-07 |
| QUOTE-006 | Swap impact 1% or more | Always refused ("pool is too thin") | Unit | Fixed 12-07 |
| QUOTE-007 | Bridge or swap API returns 5xx or times out | Plain "quote unavailable", retry works | Unit | Covered |
| QUOTE-008 | No route for the pair or amount | "No route" | Unit | Covered |
| QUOTE-009 | Jupiter returns a gasless route (wallet has no SOL) | Plain "Add a little SOL for network fees", not "Try a different amount" (K6) | Unit | BUG |
| QUOTE-010 | Type quickly, then change the amount | Only the latest quote applies (300 ms debounce) | Unit | Confirm |
| QUOTE-011 | Quote is 10+ seconds old at the swipe | The step re-quotes at submission; a changed price asks the user first | Unit | Covered |
| QUOTE-012 | Recipient address missing (Polymarket withdraw needs the Solana address; deposit needs the Polymarket address) | Plain "quote unavailable", no crash | Unit | Confirm |

#### 5. Polymarket → Solana (`PW`: withdraw, gasless, no Solana signature)

| ID | Setup | Expected | Run | Status |
|---|---|---|---|---|
| PW-001 | Withdraw above the minimum, Privy Polygon wallet | Relayer confirms (`STATE_CONFIRMED`), Solana USDC arrives, no wallet prompt | Device | Not run |
| PW-002 | Relayer reports `STATE_FAILED` or `STATE_INVALID` | Failed: "Polymarket couldn't send the money. Nothing left Polymarket." Retry allowed | Unit | Covered |
| PW-003 | No final state for 10 minutes | "Checking" with the relayer id; retry only re-checks, never re-sends | Unit | Covered |
| PW-004 | Status read fails after submit | Same as PW-003, never a second withdrawal | Unit | Covered |
| PW-005 | The user dismisses a prompt on step 1 | Run discarded, panel back to ready, no message | Unit | Covered |
| PW-006 | Polymarket client not ready (not logged in, session expired) | Slider off before the swipe: "Polymarket is not connected. Sign in to Polymarket and try again." | Unit | Covered |
| PW-007 | Withdrawal route cannot be verified | Failed, money safe: "Could not verify withdrawal route" | Unit | Confirm |
| PW-008 | Withdraw confirms but nothing shows up on Solana | "Checking" (the step moved nothing) | Unit | Covered |
| PW-009 | Max on the full cash | Moves it all, leaves $0 cash, no dust error | Device | Not run |
| PW-010 | Open orders or positions exist | Only cash is movable; bets are not counted | Emulator | Not run |
| PW-011 | Polymarket → SOL and Polymarket → another token | Step 1 lands USDC, step 2 swaps. With 0 SOL, refused up front (PLAN-006) | Emulator | BUG |
| PW-012 | The user leaves Move or the Wallet during the 2-minute wait | Run continues, the lock stays, the result shows on return | Emulator | Not run |
| PW-013 | Wallet W1 (Polygon only, no Solana address) | Move explains a Solana wallet is needed, no crash, no request with a null recipient | Emulator | Confirm |

#### 6. Solana → Polymarket (`PD`: deposit, a Solana step)

| ID | Setup | Expected | Run | Status |
|---|---|---|---|---|
| PD-001 | USDC in the Solana wallet, deposit above the minimum | USDC sent to the bridge address, the deposit feed shows it, Polymarket cash goes up | Device | Not run |
| PD-002 | 0 SOL in the wallet | Refused up front (needs the fee reserve) | Unit | BUG (K5) |
| PD-003 | The user rejects the Solana wallet prompt | Cancelled; first step discards the run; USDC stays put | Unit | Covered |
| PD-004 | Deposit addresses request fails | "Polymarket deposits are unavailable right now." | Unit | Covered |
| PD-005 | Deposit not seen for 10 minutes | "Checking" with the send's signature; retry only re-checks | Unit | Covered |
| PD-006 | Bridge rejects or refunds the deposit | "Polymarket couldn't take this deposit. Your USDC is still in your Solana wallet." | Unit | Confirm |
| PD-007 | Amount under the live bridge minimum | Refused before any prompt | Unit | Confirm |
| PD-008 | Two deposits close together | Each is matched to its own send; no false "arrived" | Unit | Confirm |
| PD-009 | SOL → Polymarket (swap, deposit) | Swap output (not the quote) is what gets deposited | Unit | Covered |

#### 7. Phoenix and Pacifica (`PP`)

| ID | Setup | Expected | Run | Status |
|---|---|---|---|---|
| PP-001 | Phoenix deposit and withdraw | Confirmed on chain, balances refresh | Device | Not run |
| PP-002 | Pacifica deposit | Confirmed; under $1 refused before the prompt | Unit | Covered |
| PP-003 | Pacifica withdraw | $1 fee shown; polls the Solana USDC balance for up to 5 minutes; timeout gives "Checking" with no signature (nothing to check, Dismiss only) | Unit | Covered |
| PP-004 | Privy wallet (sign only) vs MWA (sign and send) | Both complete; Privy sends through the built sign-and-send | Unit | Covered |
| PP-005 | Wallet has no message signer, route needs Pacifica withdraw | Slider off before the swipe: "This wallet can't sign this move" | Unit | Covered |
| PP-006 | Transaction sent, confirmation fails | "Checking" with the signature, never "Failed" (retry would send twice) | Unit | Covered |
| PP-007 | Baseline balance read fails | Failed, nothing sent: "Couldn't read your balances. Nothing was sent." | Unit | Covered |
| PP-008 | Phoenix or Pacifica cash is 0 | Row dimmed and not selectable | Emulator | Covered |

#### 8. Swap step (`SW`)

| ID | Setup | Expected | Run | Status |
|---|---|---|---|---|
| SW-001 | USDC ↔ SOL, USDC → other token | Done; the next step uses what actually arrived | Device | Not run |
| SW-002 | Not enough SOL for the fee or rent | "Add a little SOL for network fees." | Unit | Covered |
| SW-003 | Slippage error on chain | "Price moved too much. Nothing was spent." | Unit | Covered |
| SW-004 | Price moved or quote expired before signing | "Price changed. Tap to see the new price." | Unit | Covered |
| SW-005 | Provider down, rate limited or trading paused | "Swaps are unavailable right now. Try again in a minute." | Unit | Covered |
| SW-006 | Gasless or `jupiterz` route returned | Plain "Add SOL for fees" (K6) | Unit | BUG |
| SW-007 | Token account required (code 2 on `jupiterz`) | "No route" | Unit | Covered |
| SW-008 | Sent, confirmation times out | "Checking", never re-sent | Unit | Covered |
| SW-009 | The user dismisses the prompt on step 1 | Silent discard | Unit | Covered |
| SW-010 | Output arrives lower than the quote | The next step uses the real amount | Unit | Covered |

#### 9. Runs: failure, retry, restart (`RUN`)

| ID | Setup | Expected | Run | Status |
|---|---|---|---|---|
| RUN-001 | Two-step move succeeds | "Step n of N" while running, receipt "sent x · got y", resets after 3 seconds, balances refresh | Device | Not run |
| RUN-002 | Step 1 done, step 2 fails | "Step 2 of 2 failed · money is safe", "Your <amount> USDC is in your Solana wallet", retry continues from step 2 only | Unit + Emulator | Covered |
| RUN-003 | While a failed run shows, the From/To lists change (balances refresh) | The screen keeps showing the run's own source, destination and step count until Retry or Dismiss (K7) | Emulator | Confirm |
| RUN-004 | Retry after fixing the cause (add SOL) | Resumes at the failed step; finished steps never run again | Emulator | Not run |
| RUN-005 | Dismiss a failed run | Record removed, money stays where it is, a fresh move can start from there | Unit | Covered |
| RUN-006 | App killed while a step is in flight | On restart the run shows "Checking"; nothing is re-sent | Unit | Covered |
| RUN-007 | App killed between steps | On restart the run continues from the next step | Unit | Confirm |
| RUN-008 | Leave the Move tab, leave the Wallet, background the app | The run continues; the mode switch and lists stay locked | Emulator | Not run |
| RUN-009 | Try to start a second move while one runs | Slider is locked; one run at a time | Unit | Confirm |
| RUN-010 | The user cancels the prompt on step 2 | Stopped run with retry; step 1 stays done | Unit | Covered |
| RUN-011 | "Check" tap on an unknown Solana step | Status ok → continues; error → failed; missing or unreadable → keeps checking | Unit | Covered |
| RUN-012 | Unknown step with no key to check | Shows the nothing-to-check line with Dismiss only | Unit | Covered |
| RUN-013 | Sign out of Privy, disconnect the external wallet, or switch accounts mid-run | The run must not continue with a different address; the user is told | Emulator | Confirm |
| RUN-014 | Offline or API 5xx mid-run | Step fails money-safe or goes to "Checking" according to whether it was already sent | Emulator | Not run |
| RUN-015 | Failure copy in each state | Every failure kind has plain words; raw codes (e.g. `UNSUPPORTED_SIGNER_LAYOUT`) never reach the screen | Unit | Covered |

#### 10. Wallet and signer combinations (`SIG`)

| ID | State | Expected | Run | Status |
|---|---|---|---|---|
| SIG-001 | W2 (Privy Solana + Polygon) | Every route works; Polymarket withdraw shows no prompt | Device | Not run |
| SIG-002 | W3 (external Solana + Privy Polygon) | Polymarket withdraw runs silently through Privy; swaps and deposits prompt the external wallet | Device | Not run |
| SIG-003 | W4 (external Solana only) | Polymarket shows as not connected; the other routes still work | Emulator | Not run |
| SIG-004 | W1 (Polygon only) | See PW-013 | Emulator | Confirm |
| SIG-005 | W5 (Privy Solana only) | Polymarket cash unknown, not 0; Polymarket routes refused with a clear reason | Emulator | Confirm |
| SIG-006 | The wallet cannot sign a step | Slider off before the swipe, with the "Connect a different wallet" copy | Unit | Covered |
| SIG-007 | External wallet authorization is stale | First sign re-authorizes; if it fails, the step fails money-safe | Device | Not run |
| SIG-008 | Privy wallet recorded but unavailable on this device | "Wallet unavailable on this device"; Move does not start | Emulator | Not run |

#### 11. Screen and wording (`UI`)

| ID | Setup | Expected | Run | Status |
|---|---|---|---|---|
| UI-001 | A failed run on a narrow phone | "Dismiss" and the error line do not overlap (K8) | Emulator | BUG |
| UI-002 | "Not possible" lines | Fit the one-line tile; the reason is readable (e.g. "Cost 0.150% too high") | Unit | Fixed 12-07 |
| UI-003 | After each step | From and To balances, the portfolio total and the chain rows agree | Emulator | Not run |
| UI-004 | Wording | No "EVM", "Polygon", "bridge" or chain names inside Move (the spec says no chains shown) | Emulator | Not run |
| UI-005 | Font scale at largest, small screen (360 dp) | Nothing clipped or overlapping | Emulator | Not run |
| UI-006 | "Other token…" search | Unverified badge, no results, offline, a pick that the wallet does not hold | Emulator | Not run |
| UI-007 | Swipe to confirm | Needs a deliberate full swipe; a short drag does nothing | Emulator | Not run |

---

#### 12. Order to run and who runs it

1. **Unit** (any time, CI): all `Unit` rows. Add the missing ones first: PLAN-006, PLAN-008, QUOTE-009, SW-006, PD-002.
2. **Emulator** (an agent, no real money): all `Emulator` rows, with a Privy test account if the dashboard has a fixed code, else the saved login. Start from W2.
3. **Device** (Bibhu, real money): PW-001, PW-009, PD-001, PP-001, SW-001, RUN-001, SIG-001, SIG-002, SIG-007. Use small amounts and record the amounts and the commit.

Fix order suggested: K5 first (it lets a move start that cannot finish), then K6 and K8 (what the user sees on that failure), then K9 and K10.

### 1.4 Send (Solana USDC)

All Emulator rows use the wallet's own address as recipient. First copy it: Receive → Copy Solana address (RECV-3).

| ID | Steps | Expected | Run | Status |
|---|---|---|---|---|
| SEND-1 | Open Send | Same dark panel as Swap; YOU SEND; USDC icon and name in the pill; "Bal 7.27 · Max"; bottom line "Solana" and "≈ $0.00" | Emulator | Pass |
| SEND-2 | Compare Bal with the Swap USDC card | Same balance in different formats (Bal 7.27, Swap 7.2795) | Emulator | Pass |
| SEND-3 | Tap 50% | Amount is half of 7.2795 (3.63975), not half of the dollar value; the chip shows the gold ring. Same for 25% and 75% | Emulator | Pass |
| SEND-4 | Tap Max (chip), then Max (header) | Both fill 7.2795, not 7.278798 (issue #1120 regression) | Emulator | Pass |
| SEND-5 | Type an amount | "≈ $" line follows it to cents | Emulator | Pass |
| SEND-6 | Type letters, a second point, 7 decimals, `1,5`, `.5`, `1.2.3`, `007` | Letters ignored; 6 decimals at most; 1.5; 0.5; 1.2; 7 | Emulator | Pass |
| SEND-7 | Amount 0 or "." | Slider off, "Enter an address and amount" | Emulator | Pass |
| SEND-8 | Own address valid, amount above the balance | Amount turns the error colour; slider off, "Not enough USDC" | Emulator | Pass |
| SEND-9 | Own address valid, amount = Max | Slider on (**do not swipe**) | Emulator | Pass |
| SEND-9b | After SEND-9 clear the address | Slider off | Emulator | Pass |
| SEND-10 | Type the address; check the card | Edge tinted; "Valid Solana address" with a check; slider reads "{amount} USDC to {first 4}…{last 4}" | Emulator | Pass |
| SEND-10b | Amount with 6 decimals, long balance | Each strip line stays on one line (ellipsis) | Emulator | Not run |
| SEND-11 | Add a trailing space to a valid address | Still valid; the field holds the trimmed text | Emulator | Pass |
| SEND-12 | Address of 31 and of 45 characters, and with `0`, `O`, `I`, `l` | "This is not a Solana address."; slider off | Emulator | Pass |
| SEND-13 | 32 valid letters that are not a 32-byte key (`z` x32) | Same error | Emulator | Pass |
| SEND-14 | Tap Paste with the own address copied from Receive | Fills; valid | Emulator | Pass |
| SEND-14b | Paste with an empty clipboard; with non-address text | Nothing changes; the text shows "This is not a Solana address." | Emulator | Pass |
| SEND-15 | Idle strip | "Network fee ~$0.001 · arrives in ~1 sec" and "Solana only · tokens you hold · no address book" | Emulator | Pass |
| SEND-16 | Type an amount first, then the owner's recipient address (do not swipe; clear it afterwards) | If the recipient has no USDC account, the second strip line becomes "Includes ~0.002 SOL to create their USDC account" before the swipe | Emulator | Pass |
| SEND-17 | Keyboard open on the amount, then on the address | Slider and strip stay visible (see SH-9) | Emulator | Blocked (floating keyboard) |
| SEND-18 | (Bibhu) Send 0.10 USDC to the owner's address: swipe | Pending: cards, chips and Paste locked; strip "Sending 0.1 USDC to 7iNJ…Vo9C" and "Confirming on Solana · about 1 sec"; slider "Step 1 of 1" and "Sending..."; mode switch locked | Device | Waiting for owner |
| SEND-19 | After SEND-18 confirms | Slider green "Sent · 0.1 USDC" with "Done · ~$0.001 fees · took Ns"; strip "Receipt: sent 0.1 USDC to 7iNJ…Vo9C" (plus the rent line when applied); Bal at once equals the old balance minus 0.10 | Device | Waiting for owner |
| SEND-20 | 20 seconds later, pull to refresh | Bal unchanged (balance minus 0.10); Portfolio, Spot list and the Swap USDC card show the same new balance | Device | Waiting for owner |
| SEND-21 | After SEND-19 retype the amount (delete, enter 0.1) | The receipt clears; the slider is ready again (it is not swipeable while "done") | Device | Waiting for owner |
| SEND-22 | Then send 0.10 again | Bal drops again from the local figure; it never jumps back up | Device | Waiting for owner |
| SEND-23 | Signature cancelled | Back to ready, amount and address kept, no failed text (likely unreachable on the embedded wallet: see SWAP-19) | Device | Waiting for owner |
| SEND-24 | A send that fails before the network | Strip "Send failed. Solana did not confirm it. Your 0.1 USDC is still in your wallet."; slider "Send failed · money is safe" and "Slide to retry"; a retry sends once | Device | Waiting for owner |
| SEND-25 | A send whose result is unknown | Slider "Step 1 of 1 · checking", "Tap to check again"; strip "Checking your send. It may still arrive."; never resent while unresolved | Unit | Unit (CI) |
| SEND-26 | Recipient balance | On a block explorer the recipient's USDC rose by 0.10 | Device | Waiting for owner |
| SEND-27 | After SEND-19, check the Paste, chips and Max while pending (during SEND-18) | All locked | Device | Waiting for owner |
| SEND-28 | Network off, then open Send | "Bal" disappears, chips off; with an address and amount typed the slider reads "Balance unavailable" | Emulator | Not run |


**Screens**

| Send, idle | Valid address, amount 1 | Amount above the balance |
|---|---|---|
| ![Send, idle](images/wallet/send-idle.png) | ![Valid address, amount 1](images/wallet/send-valid.png) | ![Amount above the balance](images/wallet/send-not-enough.png) |

| Invalid address |
|---|
| ![Invalid address](images/wallet/send-invalid-address.png) |

### 1.5 Receive

Use the visible Receive "Copy" button only (the wallet card also has a copy icon with a similar label).

| ID | Steps | Expected | Run | Status |
|---|---|---|---|---|
| RECV-1 | Open Receive | Dark panel like the other modes; Solana tab; QR; full address; "Works on" with the Solana mark; strip "Solana address · SOL and SPL tokens" and "Send only Solana tokens to this address"; **Copy Solana address button visible** (gold outline on dark) | Emulator | Pass |
| RECV-2 | Compare with the Solana card under the Portfolio (`6uFL…1p3g`) | Start and end of the address match | Emulator | Pass |
| RECV-3 | Tap Copy | "Address copied" for about 1.5 s; clipboard holds the address (confirmed by Send's Paste, SEND-14) | Emulator | Pass |
| RECV-3b | Tap Copy twice quickly | The label returns once | Emulator | Not run |
| RECV-4 | Tap EVM | 0x address; six chain marks (Base, Ethereum, Arbitrum, Polygon, Optimism, BNB); strip "One address for all EVM chains" and "Send only EVM tokens to this address"; button "Copy EVM address" (the Portfolio calls the same wallet "Polygon") | Emulator | Pass |
| RECV-4b | Tap Copy on EVM | "Address copied"; the clipboard holds the 0x address | Emulator | Pass |
| RECV-5 | Compare with the Polygon card (`0xDd79…1E40`) | Matches | Emulator | Pass |
| RECV-6 | Decode the QR from a screenshot (needs a QR decoder on the host) | The raw address string, not a payment link | Emulator | Not run |
| RECV-7 | Long-press the address text | Text can be selected | Emulator | Not run |
| RECV-8 | Compare the body height with Swap; toggle Solana and EVM several times | Same height, no layout jump | Emulator | Pass |
| RECV-9 | A chain not connected, or an EVM wallet not set up | Note and Connect button inside the card | Skip: needs a wallet in that state | Skip |
| RECV-10 | (Bibhu) Receive USDC from elsewhere | Balance rises on every surface after a refresh | Device | Waiting for owner |


**Screens**

| Receive, Solana | Address copied | Receive, EVM |
|---|---|---|
| ![Receive, Solana](images/wallet/receive-solana.png) | ![Address copied](images/wallet/receive-copied.png) | ![Receive, EVM](images/wallet/receive-evm.png) |

## Part 2. Portfolio

The sheet that slides up from the bottom, and the app views it opens. See [[Wallet]], sections 2 and 3.

### 2.1 Portfolio (total, bar, Apps and Spot, Table, Map and Cards)

| ID | Steps | Expected | Run | Status |
|---|---|---|---|---|
| PORT-1 | Read the header | "Total balance · N apps", the total, the allocation bar | Emulator | Pass |
| PORT-2 | Compare the totals | Portfolio total = Spot total + the apps (dust included) + Polymarket; the Solana card = Spot + Phoenix + Pacifica + Meteora (without Polymarket). With every app at 0, all three are equal. Record each figure | Emulator | Pass |
| PORT-3 | Check the counts | "N apps" and "Apps · N" = connected apps (dust or not, rows can be 0); "Spot · N" = chain rows (1 when Spot is $1 or more); the token count lives in the Spot view | Emulator | Pass |
| PORT-4 | Apps tab: some app connected, none at $1 or more | "Nothing above $1 in your apps yet." | Emulator | Not run |
| PORT-4b | Apps tab: no app connected | "No app balances yet." | Skip: needs a wallet with no apps | Skip |
| PORT-4c | Spot tab: dust only / nothing held | "Nothing above $1 in Spot yet." / "No spot holdings yet." | Skip: needs those balances | Skip |
| PORT-5 | Switch Table, Map, Cards and back | Same data in each | Emulator | Pass |
| PORT-5b | Force-stop and relaunch the app | The Table, Map or Cards choice is remembered (Map tile named "Spot · Solana", Cards "Spot") | Emulator | Not run |
| PORT-5c | Switch Apps ↔ Spot | The chosen view is kept | Emulator | Pass |
| PORT-6 | Spot tab, Table | One "Spot" row with the Solana total; chevron opens the token list | Emulator | Pass |
| PORT-7 | Spot tab, Map and Cards | One tile; tap opens the token list | Emulator | Pass |
| PORT-8 | Pull the sheet fully up, pull down | Refresh control shows; values stay while it runs. (One shared request: Unit, `wallet-summary.store.test`) | Emulator | Not run |
| PORT-9 | Wallet cards under the Portfolio | Addresses shortened; Solana card as in PORT-2; the Polygon card shows "$0.00" or "—" (it uses its own balance read) | Emulator | Pass |
| PORT-10 | Tap the copy icon on each card (by label) | Address copied (paste into Send to confirm) | Emulator | Partial |
| PORT-11 | Tap "Privacy policy" (by label) | The browser opens the privacy page; Back returns to the Wallet | Emulator | Pass |
| PORT-12 | Delete account, Disconnect | Not tapped (Delete account opens an external page; Disconnect opens the disconnect sheet) | Skip: agent rule | Skip |
| PORT-13 | First open after a cold start | Five skeleton rows, no spinner | Emulator | Not run |
| PORT-14 | First load fails (network off before the Wallet loads) | "Couldn't load your portfolio" with one Retry | Emulator | Not run |
| PORT-15 | One app fails with a value held | The row shows the last value dimmed with a spinner and an age; never blanked | Unit | Unit (CI) |
| PORT-16 | Portfolio with a funded app | Row summary line (Cash/Bets/P&L, Equity/open/P&L, Pools/unclaimed); tap opens the app view | Skip: no app funds | Pass |
| PORT-17 | Dust rule | Rows under $1 are hidden; the header total still counts them; the Spot view says "N tokens · dust hidden" ("1 token" singular) | Emulator | Partial |
| PORT-18 | Summary route returns 404 (not deployed) | A "demo data" tag and sample balances | Skip: needs a 404 | Skip |


**Screens**

| Apps, Table | Apps, Map | Apps, Cards |
|---|---|---|
| ![Apps, Table](images/wallet/portfolio-table.png) | ![Apps, Map](images/wallet/portfolio-map.png) | ![Apps, Cards](images/wallet/portfolio-cards.png) |

| Spot, Table |
|---|
| ![Spot, Table](images/wallet/portfolio-spot.png) |

### 2.2 App views, the Spot token list and navigation

| ID | Steps | Expected | Run | Status |
|---|---|---|---|---|
| APPV-1 | Open Spot from its Portfolio row | Header "Solana · Spot", the chain total, "N tokens · dust hidden", a row per token above $1 with balance, price and value | Emulator | Pass |
| APPV-2 | For each row check balance times price | Equals the value within a cent | Emulator | Pass |
| APPV-3 | Compare SOL and USDC rows with Swap | Same balances (formats per "Test wallet and rules of this run") | Emulator | Pass |
| APPV-4 | Tap the back arrow | Back to the Portfolio list | Emulator | Pass |
| APPV-5 | Tap Swap on the SOL row | The view closes, Swap opens with SOL as Pay tagged "From Spot", pay pill locked, flip off | Emulator | Pass |
| APPV-5b | Tap Swap on the USDC row | Pay USDC "From Spot" and Receive SOL (never the same token on both sides) | Emulator | Pass |
| APPV-5c | From a feed Buy or Sell token screen (`/spot`), tap Swap | The Wallet opens in Swap with that token as "From Spot" | Emulator | Not run |
| APPV-5d | With the Portfolio sheet raised, tap Swap on a Spot row | **The sheet returns to rest** and the form is fully visible (issue #1139) | Emulator | Pass |
| APPV-7 | Switch mode and back | The "From Spot" tag is gone and the pay pill is unlocked | Emulator | Pass |
| APPV-8 | Android Back with an app view open | The view closes and the Wallet stays | Emulator | Pass |
| APPV-8b | Back with the keyboard open | Closes the keyboard only | Emulator | Pass |
| APPV-8c | Back with the sheet raised and no app view | Behaves as before | Emulator | Not run |
| APPV-8d | Back from the Spot view | Returns to the Portfolio with the sheet still raised | Emulator | Partial (R6) |
| APPV-9 | Android Back on the Wallet root (last row of the run) | Leaves the app; relaunch before continuing | Emulator | Not run |
| APPV-10 | Use a market screen's profile or info entry (Polymarket, Phoenix, Pacifica) | Opens the Wallet with that app's view, not an old profile screen (issue #1138) | Emulator | Fail (R1: Phoenix, Pacifica; Polymarket passes) |
| APPV-11 | After APPV-10, read the app view (no positions) | Inbox icon, title and one line, no button; cash and value shown at the top | Emulator | Pass |
| APPV-12 | Polymarket redeem, cash out, cancel | Done in the Wallet | Skip: needs a funded account | Skip |
| APPV-13 | Phoenix and Pacifica TP/SL and cancel | Done in the Wallet | Skip: needs funded accounts | Skip |
| APPV-14 | Meteora Manage, claim fees, remove liquidity | Done in the Wallet | Skip: needs a position | Skip |
| APPV-15 | Deposit and Withdraw in an app view | Opens Move prefilled | Skip: Move is out of scope | Skip |
| APPV-16 | Not connected panel | A Connect button in place of the body | Skip: needs a disconnected wallet | Skip |


**Screens**

| Spot token list | Swap from a Spot row | Polymarket app view |
|---|---|---|
| ![Spot token list](images/wallet/spot-view.png) | ![Swap from a Spot row](images/wallet/swap-from-spot.png) | ![Polymarket app view](images/wallet/polymarket-view.png) |

| Bug R1: Phoenix profile button |
|---|
| ![Bug R1: Phoenix profile button](images/wallet/phoenix-profile-not-found.png) |

## Across both parts

### Numbers must agree (after every money step; wait 20 s and refresh)

| ID | Check | Expected | Run | Status |
|---|---|---|---|---|
| NUM-1 | SOL on Swap, Spot list | Same balance, per-surface formats | Emulator | Pass |
| NUM-2 | USDC on Swap, Spot list, Send "Bal" | Same balance (7.2795 / 7.28 / 7.27). Any other difference is a Fail | Emulator | Pass |
| NUM-3 | Portfolio total, Spot total, Solana card | As PORT-2; record each figure and the time | Emulator | Pass |
| NUM-4 | After a swap | NUM-1 to NUM-3 updated without reopening the screens | Device | Partial (R9, 4 to 9.5 s late) |
| NUM-5 | After a send | NUM-2 and NUM-3 updated; Send "Bal" never goes back up | Device | Waiting for owner |
| NUM-6 | Balances against a block explorer | Match within a cent | Device | Waiting for owner |
| NUM-7 | Fee check | SOL spent per transaction is small (about 0.000005 SOL) plus rent when a USDC account is created | Device | Waiting for owner |
| NUM-8 | Open the Spot view, then Swap, then Send | The same totals; no second summary request (Unit) | Emulator | Pass |
| NUM-9 | Send "Bal" right after a swap | May lag up to 15 s (shared summary), then agrees | Device | Waiting for owner |

### Resilience and edge cases

| ID | Steps | Expected | Run | Status |
|---|---|---|---|---|
| RES-1 | Background the app during a pending swap or send, return | The run is still shown (pending, done or checking); never a clean form that can send the same thing twice | Device | Waiting for owner |
| RES-2 | Leave and reopen the Wallet with the sheet raised | Sheet at rest | Emulator | Pass |
| RES-3 | Switch tabs quickly several times | No crash and no blank block above the Portfolio | Emulator | Pass |
| RES-4 | System font scale 1.3 (restore to 1.0 afterwards) | Text does not overlap the slider or strip | Emulator | Not run |
| RES-5 | Network drops mid-send | An unknown result is checked, never resent | Unit | Unit (CI) |
| RES-6 | Rapid repeated taps on chips, Max, flip | No crash, no wrong amounts | Emulator | Partial |
| RES-7 | Metro and console during the run | No red screens; known dev-only warnings noted (for example the Solana websocket) | Emulator | Pass |
| RES-8 | Network off: Swap and the token picker | Quote error with a retry; the picker shows its error row with Retry | Emulator | Not run |
| RES-9 | Network off then on | The Wallet recovers on retry without a restart | Emulator | Not run |

## Order of the run

1. Emulator rows, in this order: Part 1 shell (SH), Receive (RECV, to copy the address), Send (SEND), Swap (SWAP), then Part 2 Portfolio (PORT) and app views (APPV), then the reads in NUM, then RES. Network-off rows (SWAP-20, SEND-28, PORT-13, PORT-14, RES-5, RES-8, RES-9) only if Metro runs through `adb reverse`; re-enable the network afterwards.
2. Hand the Device rows to Bibhu as a checklist: SWAP-16 to SWAP-18, SEND-18 to SEND-22, RECV-10 (and SH-11, SH-12, RES-1 while those run).
3. Run the NUM rows once after the Device rows; run APPV-9 (Back on the Wallet root) last.
## Results (emulator run, 2026-12-10, `main` at `f3800f6e`)

The Status columns above show each row's outcome; this section gives the details. No money moved: no confirm slider was swiped, nothing in Move was run, Disconnect and Delete account were not tapped.

**Starting state differed from the test wallet table above.** USDC was 4.2795 (not 7.2795) and Polymarket held $3.00 cash: the owner had already moved money. The emulator is shared with the owner, who was also using it (a URL appeared in the clipboard), so a few figures moved during the run. Portfolio total ran $19.12 to $19.15 with the SOL price.

### Passed (checked on the emulator)

| Rows | What was seen |
|---|---|
| SH-1, SH-2, SH-3, SH-4, SH-5, SH-6, SH-7, SH-8, SH-10 | Mode order Swap, Move, Send, Receive; all four bodies end at the same height; Swap keeps its form across a mode switch; Send resets and Receive returns to Solana after a mode switch but both keep state across a tab switch; bell opens "Notifications are not available yet."; avatar opens the Wallets sheet (email, both addresses, Export / recovery, Disconnect: not tapped) |
| SWAP-1 to SWAP-9, SWAP-9b, SWAP-10 to SWAP-13, SWAP-13b, SWAP-14, SWAP-14b, SWAP-21, SWAP-23 | Quote 0.01 SOL gives 0.599 USDC, Rate 1 SOL = 59.9012 USDC, Min received 0.596; Max SOL = 0.192847515 (balance minus 0.005 reserve); Max USDC = 4.279527; "Not enough SOL" at 0.2; "Keep 0.005 SOL for fees" at 0.195; typing rules (`1,5` to 1.5, `.5` to 0.5, `1.2.3` to 1.2, `007` to 7, 9 decimals); flip keeps the typed number; picker lists held tokens, searches, and a no-match shows "No tokens found. Try a name or mint address."; same-token pick swaps the sides; slippage Auto, 0.5%, Custom, and 60 shows "Slippage must be between 0% and 50%."; the quote refreshed about every 10 s with the slider staying on |
| SEND-1 to SEND-15 | Send panel matches the mock; "Bal 4.27 · Max" (cut to 2 decimals); 25% = 1.069881, 50% = 2.139763, 75% = 3.209645, Max = 4.279527 (the real token balance); "≈ $" line follows the amount; letters, a second point and a 7th decimal are dropped; 0 and "." leave the slider off; amount 10 turns red with "Not enough USDC"; Max with the own address makes the slider ready (not swiped); trailing space accepted and trimmed; 31, 45, `0`, `O`, `I`, `l` and 32 x `z` all show "This is not a Solana address."; Paste round-trips the copied address; idle strip text exact |
| SEND-16 | The owner's address `7iNJ…Vo9C` shows no rent line, so it already has a USDC account and a send there costs no rent |
| RECV-1 to RECV-5, RECV-4b, RECV-8 | Receive in the dark panel, Copy visible; "Address copied" with a check; Solana strip and EVM strip exact; six EVM chain marks; both addresses match the wallet cards (`6uFL…1p3g`, `0xDd79…1E40`); toggling does not move the layout |
| PORT-1 to PORT-3, PORT-5, PORT-5c, PORT-6, PORT-7, PORT-9, PORT-11, PORT-16 | Total $19.15 = Spot $16.15 + Polymarket $3.00; Solana card = Spot; Table, Map and Cards agree (Polymarket $3.00 = 16%); Polymarket row shows "Cash $3.00 · Bets $0.00 · +$0.00"; Privacy policy opens the browser and Back returns to the app |
| APPV-1 to APPV-5, APPV-5b, APPV-5d, APPV-7, APPV-8, APPV-8b, APPV-10 (Polymarket only), APPV-11 | Spot view header, rows and totals agree with Swap and the Portfolio (SOL $11.87 + USDC $4.28 = $16.15; the old $19.28 vs $19.30 mismatch is gone); Swap on SOL opens Swap "From Spot" and the sheet returns to rest; Swap on USDC gives Pay USDC and Receive SOL; pay pill and flip locked; tag gone after a mode switch; Back closes the app view and the Wallet stays; Back with the keyboard open hides only the keyboard; the Polymarket profile icon opens the Wallet's Polymarket view (Cash $3.00, Deposit and Withdraw, "No positions yet" with no button, "No open orders", "No market activity yet") |
| NUM-1 to NUM-3, NUM-8 | SOL 0.1978 / 0.197847515, USDC 4.2795 / 4.28 / 4.27 per surface format; totals agree across Portfolio, Spot view and wallet cards |
| RES-2, RES-3, RES-7 | No crash and no blank block after six rapid tab cycles; no app errors in the device log (limited evidence: the log held only noise from the accessibility dumps) |

### Partly run

| Row | What was checked | What was not |
|---|---|---|
| PORT-10 | Tapped the Polygon card's copy icon | Did not check the clipboard, and did not tap the Solana card's copy icon |
| PORT-17 | Saw "2 tokens · dust hidden" and a header total that equals the rows | No dust token in this wallet, so the dust rule itself was not exercised |
| RES-6 | Eight rapid taps on the flip button left the pair unchanged | The rapid taps on the chips and Max did not run |
| APPV-8d | Back from the Spot view returns to the Portfolio | The sheet stopped partway up (R6), so "still raised" was not confirmed |
| NUM-4 | Balances did update after a swap without reopening the screen | They updated 4 to 9.5 s late (R9) |
### Failed or needs a decision

| # | Row | Finding | Severity |
|---|---|---|---|
| R1 (see the Phoenix screenshot in section 2.2) | APPV-10 | **Phoenix and Pacifica market screens: the profile button opens "Phoenix market profile not found" / "Market profile not found".** `features/markets/VenueMarketListScreen.tsx:102` builds the route as `${adapter.routeBase}/profile`, so the cleanup in #1138 (which searched for literal route strings) missed it, and the deleted route now falls into the market route. Dead end for any user who taps it | High (regression). Issue #1178, agent-ready |
| R2 | SWAP-15 | A swap of 0.000001 SOL (about $0.00006) shows a live quote and a ready slider, with no "No route". Needs an owner decision on a minimum swap amount | Low. Decided 11 Dec 2026: no minimum swap amount, left as is |
| R3 | SEND-12 | After an invalid address is cleared, the plain caption "Solana address" keeps the screen-reader label "Address error" (stale content description) | Low (accessibility) |
| R4 | F-views | A dark stub of the selected mode tab peeks out behind the top edge of an app view | Cosmetic |
| R5 | RECV-4 | The Base chain mark is a plain blue disc | Cosmetic |
| R6 | APPV-8 | After Back closes the Spot view the Portfolio sheet stops partway up, not at rest or fully raised | Cosmetic |
| R7 | PORT-15 | The Polymarket row went stale ("6m ago", then "7m ago", with Retry) for about ten minutes while refreshes failed, then recovered on its own; it also showed "Couldn't load" earlier in the day. The Polymarket summary slot is the flakiest source; check the API and the rate limit | Medium (check) |
| R8 | A-views | While an app view is open, the Swap and Portfolio controls behind it stay in the accessibility tree (they showed up in the UI dump). Confirm with TalkBack | Low (accessibility, confirm) |

### Not run, blocked or waiting (and why)

| Status | Rows | Reason |
|---|---|---|
| Blocked | SH-9, SEND-17 | The emulator uses Android's small floating keyboard, so keyboard cover cannot be judged. Send and Receive get no keyboard-lift refs in `HomeWalletOverview.tsx`, so Send is the likely failure: check on a device with a docked keyboard |
| Not run | SWAP-20, SEND-28, PORT-14, RES-8, RES-9, PORT-13 | Dropping the network would cut the owner's own Metro and API link while they are testing; PORT-13 needs an app restart. Do these together |
| Not run | PORT-4 | The state changed: Polymarket now holds $3, so "Nothing above $1 in your apps yet." can no longer show |
| Not run | PORT-8 | A pull-down gesture moved the sheet instead of showing the refresh spinner; the refresh could not be confirmed through adb |
| Not run | APPV-9, RES-4 | APPV-9 leaves the app and would change the owner's screen history; RES-4 needs a system font change |
| Skip | RECV-9, PORT-4b, PORT-4c, PORT-12, PORT-18, APPV-12 to APPV-16 | They need a state or a power the agent does not have: a disconnected wallet, a 404 from the api, a funded Polymarket, Phoenix, Pacifica or Meteora, Move, or tapping Disconnect or Delete account |
| Not run | SWAP-13c, SWAP-19, SEND-10b, RECV-3b, RECV-6, RECV-7, PORT-5b, APPV-5c, APPV-8c | Not reached in this run, no other reason: run them next. RECV-6 needs a QR decoder on the host. SWAP-19 (cancel the signature) may be unreachable because the embedded Privy wallet signs without a prompt |
| Waiting for owner | SWAP-18, SEND-18 to SEND-24, SEND-26, SEND-27, RECV-10, NUM-5 to NUM-7, NUM-9, SH-11, SH-12, RES-1 | Real money: Bibhu swipes (checklist below). SWAP-16 and SWAP-17 were already done by the owner in the recorded swap run |
### Device run: swaps (owner swiped, screen recorded, 2026-12-10)

The owner swiped three swaps while the emulator screen was recorded. The agent did not swipe; it read the recording frame by frame. This covers rows SWAP-16 to SWAP-18 (the Send rows SEND-18 to SEND-27 are still open).

| Swipe | What happened | Times from the recording |
|---|---|---|
| 1. 0.1 USDC to SOL, Auto slippage | Completed. Receipt "DONE · < $0.01 FEES · TOOK 4S" and "+0.001685 SOL received" | Drag about 0.75 s; "Step 1 of 3 Preparing…" about 1.25 s; "Step 2 of 3 Confirming" about 1.25 s; "Step 3 of 3 Swapping…" about 1.75 s; receipt at +4.5 s. The SOL balance card changed from 0.2146 to 0.2163 only 6.5 s after the receipt |
| 2. 1 USDC to SOL, Auto slippage | **Failed** about 1 s into "Preparing" with a red "PRICE CHANGED. Tap to see the new price." The new quote was slightly better (minimum received 0.0168 vs 0.01676 SOL), yet it blocked. The owner had to tap and swipe again | About 1 s from the swipe to the error |
| 3. 1 USDC to SOL, 0.5% slippage | Completed. Receipt "TOOK 5S", "+0.01684 SOL received" | Preparing about 1.5 s; Confirming about 1 s; Swapping about 2 s. At 4 s after the receipt the cards still showed USDC 3.1795 and SOL 0.2163; they showed 2.1795 and 0.2331 by about 9.5 s |

New findings from this run:

| # | Finding | Severity |
|---|---|---|
| R9 | The Swap cards, Spot list and Portfolio total stay at the old balances for 4 to 9.5 s after the receipt shows. After a confirmed swap the app re-reads balances every 3 s (`SWAP_BALANCE_POLL_MS` in `useSwapController.ts`) until the received token rises | Medium (feels late). Issue #1161, agent-ready |
| R10 | On Auto slippage the swap is often blocked with "Price changed". Auto takes the provider's tolerance (about 0.24% to 0.48% on the quotes seen); the app refuses to sign when the simulated output is below that minimum (`swap-transaction-validation.ts`, `SIMULATED_OUTPUT_BELOW_MINIMUM`). The expiry check and the new-quote check show the same message. At a fixed 0.5% it passed | Medium. Issue #1179, agent-ready, goes after #1161 |

R9 is covered by issue #1161 (decide swap success from the chain and update balances from the confirmed transaction). R10 is covered by issue #1179 (floor Auto at 0.5%, retry once silently, give the expiry case its own message); it goes after issue #1161.
### Device checklist for Bibhu (real money)

Steps 1 and 2 were done by the owner on 2026-12-10 (see the swap run above). Steps 3 to 6 are still open.

Do these in order. After each one, wait 20 seconds, pull to refresh, and send me the screens; I will check every number.

1. **Swap 1 USDC to SOL (SWAP-16, SWAP-17).** Swap tab: flip so Pay is USDC and Receive is SOL, enter 1, wait for the quote, swipe. Expect the slider to walk Step 1 of 3 Preparing, Step 2 of 3 Confirming, Step 3 of 3 Swapping, the mode switch locked, then a green "+N SOL received" and the receipt line "Receipt: sent 1 USDC · got N SOL". Then USDC is 1 lower (about 3.2795) and SOL is up by about the quoted amount on the Swap cards, the Spot list and the Portfolio total, with the receive card possibly saying "Balance is still updating" for a moment.
2. **Swap a little SOL to USDC (SWAP-18).** For example 0.01 SOL; same states; at least 0.005 SOL stays.
3. **Send 0.10 USDC to `7iNJ…Vo9C` (SEND-18 to SEND-22).** While it runs, cards, chips and Paste lock and the mode switch is locked; after it confirms the slider is green "Sent · 0.1 USDC", the strip says "Receipt: sent 0.1 USDC to 7iNJ…Vo9C", and "Bal" is at once the old balance minus 0.10. Twenty seconds later "Bal" must not jump back up. Retype the amount, then send 0.10 again: "Bal" drops again. No rent line is expected for this recipient.
4. **Check the recipient and your own numbers on a block explorer (SEND-26, NUM-6, NUM-7).** The recipient's USDC rose by 0.10 per send; your SOL fell by about 0.000005 per transaction.
5. **Receive (RECV-10), optional.** Send a small amount of USDC from another wallet to the Solana address on the Receive tab.
6. **Keyboard on a real device (SH-9, SEND-17).** Open the amount keyboard in Swap and in Send, and the address keyboard in Send: the slider and strip must stay visible.
