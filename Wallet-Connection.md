# Wallet Connection

MyBoon sticks market context to the next action: understand why it moved, then act in the same app. The wallet is how a user acts.

Two ways in, two chains.

```mermaid
flowchart TD
  U[User opens MyBoon] --> E[Email or Google: Privy embedded]
  U --> X[External Solana wallet: Phantom or Seeker via MWA]
  E --> B[Solana and EVM wallets]
  X --> M[External wallet is the main Solana account]
  M --> P[EVM via Privy, only when they open Polymarket]
  B --> A[Act in the same app]
  P --> A
```

Email or Google creates a Privy user and both embedded wallets (Solana and EVM). An external wallet is Solana only. EVM is the Polygon wallet used by Polymarket, and it is always a Privy embedded wallet.

## Email user

```mermaid
flowchart TD
  A[Enters email and code] --> B[Both embedded wallets made at sign-in]
  B --> C[Solana for Spot, Meteora, Phoenix, Pacifica]
  B --> D[EVM for Polymarket]
  C --> E[Acts in the same app]
  D --> E
```

Both wallets are created right after the email code, not later when a chain is first used. Existing email users who have no EVM wallet yet get one silently on their next app open.

## External wallet user

```mermaid
flowchart TD
  A[Connects Phantom or Seeker] --> B[External wallet is the main Solana account]
  B --> C[Uses Solana apps as usual]
  B --> D[Opens Polymarket]
  D --> E[Signs in with email or Google]
  E --> F[Embedded EVM wallet created]
  F --> G[App shows it as EVM via Privy]
```

The external wallet stays the main Solana account. The EVM wallet is made only when they first open Polymarket. They must sign into Privy with email or Google first; connecting Phantom does not create a Privy user on its own.

## Product requirements

Decided by Bibhu, Nov 26, 2026:

1. Email users get both Solana and EVM embedded wallets at sign-in, right after the email code.
2. External wallet users get an embedded EVM wallet only when they first open Polymarket. The app shows it as EVM via Privy, with the external wallet as the main account.
3. The old dormant-chain rule (no address until the chain is used) is dropped.
4. Existing email users without an EVM wallet get one silently on their next app open.
5. If both external and email are connected, the external wallet is the main Solana account, with a clear switch. Disconnect is one shared state across the app.

## Exporting

The app never reads a private key. Export opens [Privy Home](https://home.privy.io). The user signs in there and exports from Privy's page.

**Email users (tested by Bibhu).** Works today. From the connected wallet sheet, **Export / recovery** opens Privy Home. Sign in with the same MyBoon email, open My Apps → MyBoon, choose the wallet, and follow Privy's steps.

**External wallet users (checked Nov 26, 2026; not yet tested end to end).**

- The external Solana wallet is not exported. That key already lives in Phantom or Seeker.
- The EVM wallet is a Privy embedded wallet, created only after they sign in with email or Google. Export of that key is the same Privy Home flow, using that same email or Google.
- The **Export / recovery** button is hidden when the wallet sheet is showing the external Solana account. It appears when the sheet is opened for the EVM chain. So the current UI does not offer export from the main external-wallet sheet.
- We do not use Sign-In with Solana as a Privy login. Privy Home lists email, SMS, Google, Twitter or Farcaster as its login methods, not a wallet-only login.

Open: show **Export / recovery** on the EVM via Privy card even when the main Solana account is external, then test that path on a device.

## Known bug

After disconnecting an external wallet and signing in with email, Home can crash ("Something went wrong").

- Each screen keeps its own disconnected flag (`useWallet.native.ts` line 11).
- Home still holds the old external wallet and snaps back to it once the email wallet is ready.
- Reading that address at line 61 (`toBase58`) can throw.
- The error screen (`ErrorBoundary`) does not log the error.

The fix is planned: one shared disconnected flag, a safe read of the address, and logging on the error screen.
