# Wallet Connection

MyBoon sticks market context to the next action: understand why it moved, then act in the same app. The wallet is how a user acts.

Two ways in. Approved by Bibhu, Nov 26, 2026, 1:19 PM IST.

```mermaid
flowchart TD
  U[User opens MyBoon] --> E[Email or Google]
  U --> X[Phantom or Seeker via MWA]
  E --> B[Both embedded wallets at sign-in]
  X --> S[Sign in with Solana]
  S --> M[External wallet is the main Privy account]
  M --> P[EVM attached only when they open Polymarket]
  B --> A[Act in the same app]
  P --> A
```

Email-first users still get both Solana and EVM wallets at sign-in. An external wallet becomes the main Privy account through Sign-In With Solana. External users never get an embedded Solana wallet.

## What's live (Dec 7, 2026)

Build steps 1 and 2 shipped on Nov 27, 2026: shared disconnect and the post-sign-in crash fix in issue [#947](https://github.com/b-bhu/myboon/issues/947) ([PR #949](https://github.com/b-bhu/myboon/pull/949)), and phone-side Sign-In With Solana in issue [#948](https://github.com/b-bhu/myboon/issues/948) ([PR #950](https://github.com/b-bhu/myboon/pull/950)). On the phone, an external Solana wallet (Phantom or Seeker) is the main Privy account. The helper that attaches an EVM wallet to that same account (`useChainSigner.connect` / `evm.provision()`) is in the code, but the Polymarket screens still open the email-only EVM sheet when there is no signer, so a signed-in wallet user is asked for email again.

Email and Google users still get only the connection sheet's chain. `createOnLogin` is `'off'` for both chains, and `runWalletSetup` provisions that one chain, so the Nov 26 rule that those users get both wallets at sign-in is not live yet. There is no silent backfill on the next app open.

On web, Privy email login shipped in issue [#1036](https://github.com/b-bhu/myboon/issues/1036) ([PR #1037](https://github.com/b-bhu/myboon/pull/1037)). Wallet sign-in is not wired to Privy: `usePrivySiws.web.ts` still returns `authenticate: null`.

[#1073](https://github.com/b-bhu/myboon/issues/1073) covers those three gaps: silent EVM when a signed-in user opens Polymarket, both wallets at email or Google sign-in (and a silent backfill for existing users), and web SIWS. Email backup and the hosted export page stay as later work.

[#1079](https://github.com/b-bhu/myboon/issues/1079) is the follow-up: a signed-out user who taps Polymarket's Connect wallet (or any other Polymarket gate) gets a Solana wallet option on the sheet alongside email, so the wallet can become their account.

## Email-first

```mermaid
flowchart TD
  A[Enters email or Google and code] --> B[Both embedded wallets made at sign-in]
  B --> C[Solana for Spot, Meteora, Phoenix, Pacifica]
  B --> D[EVM for Polymarket]
  B --> L[Later connects Phantom or Seeker]
  L --> W[Link with Solana on the same account]
  C --> E[Acts in the same app]
  D --> E
  W --> E
```

Both wallets are created right after the email code. Existing email users with no EVM wallet yet get one silently on their next app open. If they later connect Phantom or Seeker, the app links that wallet to the same account (`useLinkWithSiws`). It never starts a new login, so they do not end up with two accounts.

## External-wallet-first

```mermaid
flowchart TD
  A[Connects Phantom or Seeker] --> B[Sign in with Solana]
  B --> C[External wallet is the main Privy account]
  C --> D[Uses Solana apps as usual]
  C --> E[Opens Polymarket]
  E --> F[Embedded EVM attached to this account]
  C --> G[Optional: link email as a backup]
```

The external wallet is the main account (`useLoginWithSiws`). They never get an embedded Solana wallet. The EVM wallet is made only when they first open Polymarket, and it is attached to this same account. Email is optional (`useLinkEmail`). Sign-In With Solana on a device is untested, and iOS is not covered.

## Export

```mermaid
flowchart TD
  E[Email-first user] --> H[Privy Home]
  H --> K[Exports the embedded key]
  X[Wallet-login user] --> P[Our export page on our domain]
  P --> W[Wallet login, same Privy app]
  W --> K2[Exports the EVM key]
  X --> S[Solana key stays in Phantom or Seeker]
```

The app never reads a private key. Privy Home rejects wallet logins, so wallet-login users export from a page we host on our domain (same Privy app, wallet login, then `exportWallet`). Email-first users can still use Privy Home, which Bibhu has tested. The external Solana key is not exported; it already lives in Phantom or Seeker.

## Disconnect

```mermaid
flowchart TD
  A[User disconnects] --> B[One shared sign-out]
  B --> C[Signs out of Privy]
  B --> D[Clears the external wallet session]
  C --> E[App is signed out everywhere]
  D --> E
```

Disconnect also signs out of Privy. This is one shared state (`signOut.ts` `runFullSignOut` / `useSheetDisconnect.ts`), not a flag kept on each screen.

## Risk

Losing the wallet with no email backup and no export means losing the EVM funds.

## Existing-user rule

An existing email user who connects a wallet uses `useLinkWithSiws` on the current account. Never a new login.

## Build order

1. Shared disconnect and the post-sign-in crash fix. Shipped Nov 27, 2026 in issue [#947](https://github.com/b-bhu/myboon/issues/947) ([PR #949](https://github.com/b-bhu/myboon/pull/949)).
2. Sign-In With Solana plus EVM when they open Polymarket. Phone-side SIWS shipped Nov 27, 2026 in issue [#948](https://github.com/b-bhu/myboon/issues/948) ([PR #950](https://github.com/b-bhu/myboon/pull/950)). The remaining gaps — Polymarket still opening the email sheet for a signed-in user, both wallets at email or Google sign-in, and web SIWS — are in issue [#1073](https://github.com/b-bhu/myboon/issues/1073). Sign-In With Solana on a device is still untested, and iOS is not covered.
3. Optional email backup and the hosted export page. Not started.

Round 1 decisions stay (both wallets at email sign-in, silent EVM for existing email users, EVM for external users only on Polymarket, one shared disconnect), except this supersedes "external users get EVM via email or Google" and "export through Privy Home for wallet-login users."
