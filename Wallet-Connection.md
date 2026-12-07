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

```mermaid
flowchart TD
  A[Email or Google sign-in] --> B[Both embedded wallets]
  C[Existing email user, wallet missing] --> D[Added on next app open]
  E[Phantom or Seeker, phone or web] --> F[Wallet becomes the Privy account]
  F --> G[Signed-in user opens Polymarket]
  G --> H[EVM added silently]
  I[Signed-out Polymarket Connect wallet] --> J[Email-only sheet]
  J -. issue 1079 .-> K[Solana wallet, email, or Google]
```

Shared disconnect and the post-sign-in crash fix shipped Nov 27, 2026 in issue [#947](https://github.com/b-bhu/myboon/issues/947) ([PR #949](https://github.com/b-bhu/myboon/pull/949)). Phone-side Sign-In With Solana shipped the same day in issue [#948](https://github.com/b-bhu/myboon/issues/948) ([PR #950](https://github.com/b-bhu/myboon/pull/950)).

[#1073](https://github.com/b-bhu/myboon/issues/1073) shipped in [PR #1074](https://github.com/b-bhu/myboon/pull/1074), merged 12:31 PM IST on Dec 7, 2026 (`c517bb5`): a signed-in user opening Polymarket gets an EVM wallet silently on the same account; email or Google sign-in creates both wallets, and existing users get a missing wallet on the next app open; on web, a Solana browser wallet can Sign-In With Solana from the Solana sheet and that becomes the account.

Still open: [#1079](https://github.com/b-bhu/myboon/issues/1079) — a signed-out user who taps Polymarket's Connect wallet (or any other Polymarket gate) still gets the email-only sheet. That ticket adds a Solana wallet option and Google. Email backup and the hosted export page stay as later work.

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
2. Sign-In With Solana plus EVM when they open Polymarket. Phone-side SIWS shipped Nov 27, 2026 in issue [#948](https://github.com/b-bhu/myboon/issues/948) ([PR #950](https://github.com/b-bhu/myboon/pull/950)). The [#1073](https://github.com/b-bhu/myboon/issues/1073) gaps — silent EVM for a signed-in user, both wallets at email or Google sign-in, and web SIWS — closed in [PR #1074](https://github.com/b-bhu/myboon/pull/1074) on Dec 7, 2026. The remaining signed-out Polymarket gate work is in issue [#1079](https://github.com/b-bhu/myboon/issues/1079). Sign-In With Solana on a device is still untested, and iOS is not covered.
3. Optional email backup and the hosted export page. Later work. Not started.

Round 1 decisions stay (both wallets at email sign-in, silent EVM for existing email users, EVM for external users only on Polymarket, one shared disconnect), except this supersedes "external users get EVM via email or Google" and "export through Privy Home for wallet-login users."
