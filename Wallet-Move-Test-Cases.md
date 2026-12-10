# Wallet Move test cases

Part of the [[Wallet]] test cases (see [[Wallet test cases|Wallet-Test-Cases]]). Move was out of scope of the end-to-end run on 2026-12-10.

## Move: test cases and negative scenarios

Date: 2026-12-07
Spec: [`wallet-move-flow.md`](https://github.com/b-bhu/myboon/blob/main/docs/specs/wallet-move-flow.md)
Code: `apps/hybrid-expo/features/wallet/move/*`, `components/MovePanel.tsx`, `features/swap/*`
Scope: every move the panel offers — app to app, app to Solana wallet ("app to chain"), Solana wallet to app ("chain to app"), and token to token inside the Solana wallet. Out of scope: changing the Solana token list (it stays SOL, USDC, held tokens worth $0.01 or more, and "Other token…"), Base/Ethereum/other chains, Send, Meteora, Hyperliquid.

## How to read this

- **Run** says how a case runs: `Unit` (CI, no device), `Emulator` (an agent can drive it, no real money), `Device` (real money or a real wallet prompt: Bibhu runs it, the agent hands over a checklist, per `.maestro/README.md`).
- **Status**: `Not run`, `Covered` (a test exists today), `BUG` (confirmed in code or on the emulator on 2026-12-07), `Fixed 12-07` (fixed today, regression test added), `Confirm` (the code does not make the answer obvious; check before relying on it).
- Cases that say "Confirm" are questions for the owner, not assumptions.

---

## 0. What is true about signing today

This is the constraint the cases are written against.

1. **Polymarket is the only EVM-side app, and Move never shows chains.** The user sees "Polymarket", not Polygon.
2. **Polymarket withdraw needs no Solana signature and no gas.** It needs only the Polymarket client (`polymarketClient`); the relayer pays gas and the embedded Privy signer works in the background, so there is no wallet prompt. The planner skips the SOL-for-fees check when every step is a Polymarket withdraw (`solOnly` in `move-plan.ts`).
3. **Polymarket deposit is a Solana step.** It is a USDC transfer signed by the Solana wallet (`signTransaction`) and it costs SOL for the network fee, so the 0.005 SOL reserve applies. There is still no Polygon signature or gas.
4. **Every other step is a Solana transaction:** swap (Jupiter), Phoenix deposit and withdraw, Pacifica deposit, Pacifica withdraw (needs `signMessage`). All need SOL for fees.
5. **A user with an external Solana wallet (MWA) still needs a Privy login for Polymarket.** The two signers coexist.

### Routes (steps in order, each only when needed)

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

### Wallet states to run each route against

| State | Solana wallet | Polygon wallet (Privy) |
|---|---|---|
| W1 | none (dormant) | embedded |
| W2 | embedded (Privy) | embedded |
| W3 | external (MWA) | embedded |
| W4 | external (MWA) | none (no Privy login) |
| W5 | embedded (Privy) | none |

---

## 1. Known issues found on 2026-12-07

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

## 2. Planner and "Not possible" (`PLAN`)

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

## 3. Balances and what the screen says (`DATA`)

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

## 4. Quote (`QUOTE`)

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

## 5. Polymarket → Solana (`PW`: withdraw, gasless, no Solana signature)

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

## 6. Solana → Polymarket (`PD`: deposit, a Solana step)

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

## 7. Phoenix and Pacifica (`PP`)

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

## 8. Swap step (`SW`)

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

## 9. Runs: failure, retry, restart (`RUN`)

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

## 10. Wallet and signer combinations (`SIG`)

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

## 11. Screen and wording (`UI`)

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

## 12. Order to run and who runs it

1. **Unit** (any time, CI): all `Unit` rows. Add the missing ones first: PLAN-006, PLAN-008, QUOTE-009, SW-006, PD-002.
2. **Emulator** (an agent, no real money): all `Emulator` rows, with a Privy test account if the dashboard has a fixed code, else the saved login. Start from W2.
3. **Device** (Bibhu, real money): PW-001, PW-009, PD-001, PP-001, SW-001, RUN-001, SIG-001, SIG-002, SIG-007. Use small amounts and record the amounts and the commit.

Fix order suggested: K5 first (it lets a move start that cannot finish), then K6 and K8 (what the user sees on that failure), then K9 and K10.
