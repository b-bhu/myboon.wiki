# Wallet Connection

**Android · 18 December 2026**

To use another account, tap the avatar, choose **Log out**, then reopen the avatar and sign in with email or an external Solana wallet. A connected wallet asks for confirmation. A failed setup lets the user log out immediately.

> **Status** — This page includes Android changes implemented in the development workspace and awaiting merge. The account sheet, recovery changes and removal of the extra sign-in shortcut are not a release announcement. Web and iOS are outside this update.

## Decisions

- Keep one active session. Changing accounts means logging out first. Do not add an account switcher, an “Add wallet” flow or email linking in this scope. This supersedes the earlier recommendation to link a new wallet to an existing email session.
- Keep one exit on Android. **Log out** ends the session and closes the sheet. The separate **Use another sign-in method** shortcut is removed. Closing with **×** leaves the session intact.
- Separate sign-in from signing access. A restored account or an available EVM wallet alone cannot authorize a Solana swap.
- Keep trade and transfer confirmations in the app that owns the action. The connection sheet handles sign-in, wallet readiness and account management.

## Approved Android design direction

The Dark D + F design keeps sign-in, signing and recovery rules intact. The design catalog’s **Connect** entry is the interactive flow. **Connect states** lets reviewers inspect the individual outcomes. These are simulated examples. Approval of the design does not mean every example is live in Android.

- Lead with the active identity and how the user signed in. Show Solana and EVM separately so the user can tell which wallet is usable. The EVM label covers more than Ethereum mainnet.
- Give available wallets distinct dark, chain-colored cards. Tapping a card copies the full address and confirms the copy. For a wallet that needs attention, show its status in words and the relevant next step. Keep the other wallet usable.
- An external Solana session can stand alone. Show an EVM card when available. Reconnecting asks for the original Solana wallet. It does not add an account.
- Keep **Restore wallet** for regaining access on this device. **Export & recovery** opens instructions for supported embedded accounts. Keep **Log out** reachable when wallet setup fails.

## Sign-in and wallet setup

| Entry | What the user does | What MyBoon does |
| --- | --- | --- |
| Email | Enter an email and verify a one-time code. | Privy signs the user in. MyBoon restores or creates the requested embedded wallet first. It attempts the other wallet in the background. |
| Connect external wallet | Select a compatible Android wallet through Solana Mobile Wallet Adapter and sign the sign-in message. | Sign-In With Solana identifies the account by its address. The external wallet remains the Solana signer. A wallet-only login gets an embedded EVM wallet on demand for Polymarket. |

The Android sheet offers email and external wallet sign-in. Existing Google sessions can still be restored. Google is not offered as a new sign-in choice.

## My account and recovery

The avatar opens **My account** for a signed-in user. It shows the identity, separate Solana and EVM statuses, and available addresses with **Copy**. A wallet can require setup while another is usable.

| Situation | Android behavior |
| --- | --- |
| Returning email user | On app open, MyBoon checks both embedded wallets independently. It attempts to restore recorded wallets and only requests creation when one is missing. |
| External wallet unavailable | Reconnect the Solana address used for sign-in. If the address differs, the sheet asks for the original wallet. To use a different account, log out first. |
| Sign-in succeeded but setup failed | Retry wallet setup without repeating the email code, or log out on the first failure. The old three-failure threshold no longer applies. |
| Wallet needs recovery | **Restore wallet** uses Privy recovery for the existing embedded wallet. A failed attempt leaves retry and logout available. |
| Logout succeeds | MyBoon clears the external wallet session when present, clears chain activation, signs out of Privy and resets the email and code fields. Reopening starts a fresh sign-in. |

## Signing and export

The sign-in signature proves control of the Solana address. It does not approve a trade. Android sign-in accepts both a detached signature and a signed message containing the original challenge and signature. The latter is checked against the challenge before extracting the signature.

Swap shows the rate, slippage and minimum received, with fees in the details. The user swipes to confirm before the wallet signs. Keep these checks in Swap.

For supported embedded accounts, the export instructions lead to Privy Home. The external Solana key stays with the user's wallet. Email backup linking and a MyBoon-hosted EVM export flow for wallet-only users are outside the current implementation.

## Known exceptions

- Phoenix's external-wallet entry can still link a new wallet to an active email session. That path predates the logout-first decision and remains separate work.
- A signed-in user starting EVM setup from a Polymarket market screen can still receive a retry alert. The account sheet remains accessible through the avatar.

## Evidence and history

- [Shared sign-out](https://github.com/b-bhu/myboon/pull/949), [Solana sign-in](https://github.com/b-bhu/myboon/pull/950), [embedded wallet setup](https://github.com/b-bhu/myboon/pull/1074) and [signed-out Polymarket entry](https://github.com/b-bhu/myboon/pull/1080) established the original flows.
- [Solana access changes](https://github.com/b-bhu/myboon/pull/1341) separated account restoration from Solana access. [Android signature handling](https://github.com/b-bhu/myboon/pull/1346) was verified with a disposable Solana Mobile Fake Wallet account through sign-in and cold restart. No transfer was sent.
- The latest Android sheet tests simulate a first setup timeout, logout, reopening with a blank email, and a fresh external wallet login. They also cover restored sessions and connected-account logout confirmation. These tests use simulated providers. Live recovery on a replacement device remains unverified.
