# Notifications

[[Home]] › Product › Notifications · [[Feed]] · [[Sprint 5 CoinGecko integration|Sprint-5-CoinGecko]]

**20 December 2026** · [Sprint 5 umbrella #1339](https://github.com/b-bhu/myboon/issues/1339) · [Implementation snapshot](https://github.com/b-bhu/myboon/tree/a23b14a0a720c207f10d4276947109c9894978c2)

A reader can get major news without following a single story. Open the bell in **Feed → Notifications**, sign in, choose **Turn on Market Intelligence** and allow Android notifications. The bell also shows recent alerts and lets the reader stop all Feed alerts on this device.

**What we verified on Android**

The emulator registered, recovered after its installation identity changed and retained preferences after a cold restart. A direct push appeared in the notification tray and opened the exact Latest report. The production worker is running. Automatic editorial and price delivery still need live verification.

## What readers can choose

| Choice | What triggers it | Where a tap goes |
| --- | --- | --- |
| Market Intelligence | The highest ranked eligible general report, even with no follows | The exact Latest report |
| Story alerts | Turn on alerts for a specific entity from its Story. Matching reports compete with general news if both are enabled. | The selected Latest report for an editorial push |
| Automatic market prices | A sampled crossing of a $1,000 BTC or $10 SOL boundary in either direction | The Bitcoin or Solana Story |
| One-time price alert | A crossing above or below a chosen USD level. Rearm the rule to use it again. | The corresponding Story |
| Calendar reminder | The device schedules a reminder for an event the reader selects | The Calendar event |

Remote alerts start off. Android permission and the reader’s saved choices both matter. Following a topic alone doesn’t enable push. Calendar reminders run locally and use no editorial allowance. Unusual Activity is **off in production**. Its current implementation covers only reviewed SOL/USDC Orca pool events.

## How one publication becomes an alert

1. **Publish.** The Latest editor can supply importance, audience, headline and body with a report. The runner groups public updates from a publishing pass into a batch and records its completion. Missing notification metadata or a notification outage should leave publishing available.
2. **Select.** The VPS runs `myboon-notifications` every minute. It reads completed batches and checks that the report is still live, its entity is active and its headline and body still match. Reports must be newer than consent and less than an hour old. The minimum importance is 65 before any boost.
3. **Rank.** A matching Story adds 12 points. Followers-only reports require a match. The engine picks at most one editorial winner per reader per batch across installations. Higher score wins, then newer publication time. This does not reorder Feed.
4. **Limit.** The queue allows up to three editorial claims per reader per local day. Quiet hours run from 10 PM to 7 AM in the saved timezone. Reports published or completed during quiet hours are skipped. They do not replay in the morning. Durable claims prevent repeat sends for the same development.
5. **Deliver.** The worker rechecks eligibility, consent, installation, token and expiry, then hands the message to Expo Push Service. Firebase Cloud Messaging delivers to Android. A tap uses the report UUID to open the reader. Android settings control lock-screen visibility.

**Example.** In one batch a general report scores 90 and a followers-only Solana report scores 82. A general subscriber who also enabled Solana alerts gets the Solana report at 94. A general subscriber without that follow gets the 90-point report. Either reader can still get no push if the daily cap or quiet hours apply.

## How price alerts differ

When needed, the worker shares one CoinGecko global spot request across subscribers. It compares consecutive fresh samples. A move from $89,950 to $90,050 crosses $90,000. Staying above it on the next sample does not trigger another crossing. Automatic alerts have a six-hour cooldown per asset and boundary. A custom rule disarms when the crossing is detected.

Prices bypass editorial quiet hours and the daily editorial cap. A crossing alert expires after five minutes. The alert includes the sample time. Moves that reverse between samples can be missed. BTC and SOL are supported. ETH is outside this release.

## Registration and recovery

The app gets an Expo push token, creates an installation ID and stores a private installation key on the device. The API verifies the Privy account. For a new binding it returns HTTP 202 and sends a silent challenge. The app submits the proof and receives HTTP 200 before showing the preference as enabled. Supabase stores the encrypted push token and the device’s preferences.

On the emulator, the same account and Expo token returned with a new installation ID and key. The old API rejected this with HTTP 401. [PR #1396](https://github.com/b-bhu/myboon/pull/1396) lets the same account replace the old binding after fresh proof. Cross-account transfers stay blocked. If consent changes or the old device opts out during recovery, the pending proof no longer works. Keep the existing row intact when testing recovery.

## How to check the pipeline

| Check | What it establishes |
| --- | --- |
| `GET /notifications/capabilities` | The API advertises delivery and Activity availability. The last verified response was `{"delivery":true,"activity":false}`. Check the worker separately. |
| `PUT /notifications/preferences`, then `GET /notifications/preferences` and `GET /notifications/history` | Registration and device-scoped reads. `DELETE /notifications/preferences` removes the binding. |
| `atlas.notification_batches`, `notification_events`, `notification_completions` and `notification_candidates` | Whether a publishing pass finished, supplied metadata and still has eligible public reports. An empty batch is valid. |
| `atlas.notification_devices`, `notification_challenges` and `notification_spots` | Consent, verification and price sampling. Keep tokens, keys and challenge values out of logs. |
| `atlas.notification_deliveries` | A claim records selection. A ticket records Expo acceptance. A successful receipt confirms provider handoff. Neither proves that a reader saw or opened the message. |

The worker retries confirmed transient failures with backoff inside expiry, retains uncertain claims to prevent duplicate sends and revokes only the affected invalid token. Recent alerts use accepted delivery records for the installation. A direct Expo test bypasses the worker queue and won’t create a history entry.

The API and sender use `NOTIFICATIONS_ENABLED`. PM2 registers the sender with `NOTIFICATIONS_WORKER_ENABLED`. Latest uses `LATEST_UPDATES_NOTIFICATIONS_ENABLED`. The separate `NOTIFICATIONS_ACTIVITY_ENABLED` flag remains off. [PR #1397](https://github.com/b-bhu/myboon/pull/1397) records the deployed candidate view, rollback and optional managed PostgreSQL role setup. Production already recorded migration `20261216010300`.

## Evidence and next sprint

On 20 December the VPS logs showed 202 followed by 200 and one device binding after recovery. The emulator retained its preference after a cold start. A single direct Expo push appeared in the Android tray. Tapping it opened the Bitcoin report matching the public UUID. The direct test did not exercise editorial ranking, scheduling or price sampling.

- Trace the two previously skipped deliveries before attributing a cause. Follow a qualifying publication through selection, queue, receipt and device display.
- Verify automatic and one-time BTC/SOL crossings, including cooldown and rearming.
- Check physical Android lock-screen presentation, sound, cold-launch taps and fallback when a report is withdrawn. Review Activity separately before enabling it.

## Implementation references

- [Firebase client setup](https://github.com/b-bhu/myboon/pull/1343) · [Notification engine](https://github.com/b-bhu/myboon/pull/1344) · [Android controls](https://github.com/b-bhu/myboon/blob/a23b14a0a720c207f10d4276947109c9894978c2/apps/hybrid-expo/features/feed/components/feed-notifications.android.tsx) · [Tap routing](https://github.com/b-bhu/myboon/blob/a23b14a0a720c207f10d4276947109c9894978c2/apps/hybrid-expo/features/feed/alerts.ts)
- [Publication runner](https://github.com/b-bhu/myboon/blob/a23b14a0a720c207f10d4276947109c9894978c2/packages/latest-updates/src/runner.ts) · [Registration](https://github.com/b-bhu/myboon/blob/a23b14a0a720c207f10d4276947109c9894978c2/packages/api/src/notifications/registry.ts) · [Selection rules](https://github.com/b-bhu/myboon/blob/a23b14a0a720c207f10d4276947109c9894978c2/packages/api/src/notifications/policy.ts) · [Queue](https://github.com/b-bhu/myboon/blob/a23b14a0a720c207f10d4276947109c9894978c2/packages/api/src/notifications/queue.ts) · [Worker](https://github.com/b-bhu/myboon/blob/a23b14a0a720c207f10d4276947109c9894978c2/packages/api/src/notifications/worker.ts) · [Expo provider](https://github.com/b-bhu/myboon/blob/a23b14a0a720c207f10d4276947109c9894978c2/packages/api/src/notifications/expo.ts)
