# Feed

MyBoon sticks market context to the next action — understand why it moved, then act in the same app.

See [[Notifications]] for the Feed bell, Story alerts, price crossings and how a tap opens a specific Latest report.

## Latest · 19 December 2026

[Issue #1375](https://github.com/b-bhu/myboon/issues/1375) and [merged PR #1383](https://github.com/b-bhu/myboon/pull/1383) introduced grouped reports, Ticks and the full-screen reader. [PR #1395](https://github.com/b-bhu/myboon/pull/1395) contains the rounded cards and simplified header that were previewed on Android. Check the PR for merge status. [[Decision Log|Decision-Log]] entries D74–D76 explain the choices.

### What a card represents

Latest opens with the newest topic first. One card collects **published Latest Updates** for the same entity over a rolling **48 hours**. Each tick is one distinct report. Stories carries the broader entity history. An unclassified report stays on its own.

- One report shows its headline and time. Multiple reports show the selection and a neighbor. Touch or slide the right-hand ticks to move through that card, newest at the top. The card keeps its height. Tap a headline to open that exact report.
- When a card has a chart, publication dots locate reports in time. Slide horizontally to inspect an hourly close and select the nearest report. The percentage beside the quote spans the chart window.
- The card revision keeps the connected tabs and separates topics with inset, rounded cards. It removes the global clock, date, window help and visible CoinGecko credit from Latest. Report times, chart periods and the underlying price source remain. Other tabs are unchanged.

### Why more ticks appear after opening

The phone requests `GET /latest-updates/timeline?limit=15` across all topics, newest first. On first load it displays each page and automatically follows the cursor until it passes the cutoff or runs out of reports. It drops duplicate report IDs and groups by entity slug. A Binance card can start with two reports and gain older ticks as more pages arrive. A visible count during initial loading is provisional. There is no per-entity history request here.

While Latest is active, refresh runs every five minutes and readers can pull to refresh. An existing edition stays visible until the refresh succeeds. Interactions defer visible replacements. An interrupted initial load can keep the pages already shown and offer a retry for older updates. The grouped screen has no Saved, Resume or visit counter.

### Reading and acting

The reader opens with the publication time, headline and opening paragraph. A qualifying chart follows, then the remaining paragraphs. Switch reports with the reader's ticks. A verified Story link opens the wider context. Direct links can open a specific older report outside the list window.

| Question | Rule |
| --- | --- |
| When is a chart shown? | A card can use a qualifying attachment from any report in its group. The reader checks the selected report's own attachment. The coin key must match the entity slug, the instrument must be `coin:<slug>` and the editorial chart intent must validate. A BTC mention in a Binance report alone cannot produce a BTC chart. |
| Which prices appear? | The client requests hourly USD history ending at the last completed hour. A full chart uses 49 consecutive closes for 48 hours. The reader marks publication and measures change from the first close at or after publication. Until then it shows a waiting state. Inspecting an earlier point labels it as preceding the report. |
| What if prices are missing? | Ineligible reports stay readable without a chart. Eligible reports show a placeholder while prices load and offer retry for missing or incomplete history. |
| When does Act appear? | A separate destination check must resolve an unambiguous approved target. Phoenix, Spot and Wallet Swap can appear in a thin strip fixed below the scrolling text. With no usable routes the strip disappears. A failed lookup offers retry. Tapping rechecks the target before opening it. This never submits a transaction. |

### Reproduce the design review

Open [the pinned Feed mock](https://github.com/b-bhu/myboon/blob/7c8cb55b191e80543e229f00eb0bfdf20a4c7669/docs/design/feed.html) from a checkout of the full repository. It uses captured reports, prices and destination previews. Live pagination, wallet execution and network timing are outside the mock.

```sh
git fetch origin 7c8cb55b191e80543e229f00eb0bfdf20a4c7669
git archive --format=zip --output=latest-review.zip 7c8cb55b191e80543e229f00eb0bfdf20a4c7669 docs/design apps/web/public/landing apps/web/public/wallet-mock
```

Extract the archive and open `docs/design/feed.html` in a browser. Check Bitcoin with Ticks, a price chart and the Phoenix preview. Compare Binance without a chart or action strip. Try `?scenario=missing` for price retry, or `?scenario=loading`, `?scenario=empty` and `?scenario=error` for list states.

**Code references** · [Paging](https://github.com/b-bhu/myboon/blob/7c8cb55b191e80543e229f00eb0bfdf20a4c7669/apps/hybrid-expo/features/feed/use-timeline.ts) · [Grouping](https://github.com/b-bhu/myboon/blob/7c8cb55b191e80543e229f00eb0bfdf20a4c7669/apps/hybrid-expo/features/feed/latest-groups.ts) · [Cards](https://github.com/b-bhu/myboon/blob/7c8cb55b191e80543e229f00eb0bfdf20a4c7669/apps/hybrid-expo/features/feed/components/latest-list.tsx) · [Market checks](https://github.com/b-bhu/myboon/blob/7c8cb55b191e80543e229f00eb0bfdf20a4c7669/apps/hybrid-expo/features/feed/latest-market.ts) · [Reader](https://github.com/b-bhu/myboon/blob/7c8cb55b191e80543e229f00eb0bfdf20a4c7669/apps/hybrid-expo/features/feed/components/LatestReader.tsx) · [Destinations](https://github.com/b-bhu/myboon/blob/7c8cb55b191e80543e229f00eb0bfdf20a4c7669/apps/hybrid-expo/features/feed/use-latest-links.ts)

## Historical beta design · 13 December 2026

The previous review below records the earlier Replay, Compare and Act design. Use the December 19 section above for Latest.

The [[Sprint 5 review build|Sprint-5-CoinGecko]] adds asset inheritance, public Story review and four Feed tabs. [[Decisions D70–D73|Decision-Log]] cover the reasoning. Use [PR #1263](https://github.com/b-bhu/myboon/pull/1263) to check the implementation and deployment dependencies.

**Reading a post again** — At the time uses the window fixed when the editor published the post. Since update starts with the most recent closed hour at publication. Compare is available for matching observations. Dragging pauses Replay and changes the cumulative activity for each asset. Each asset has its own expandable Act section when a supported action exists.

**Following a topic** — Stories uses current market context for the exact linked instrument. Calendar looks back at the same release series for that entity. A macro event can stand alone. Activity separates search interest, trade activity and transfers. Selecting a Solana token uses its mint throughout the app.

[Decision Log D67–D69](https://github.com/b-bhu/myboon/wiki/Decision-Log#d67-feed-opens-on-latest) · [Final Feed mock](https://github.com/b-bhu/myboon/blob/e847f8fcd99061b406d64599f0ad922bef59e3e3/docs/design/feed.html) · [#1220](https://github.com/b-bhu/myboon/issues/1220) editor and timeline · [#1221](https://github.com/b-bhu/myboon/issues/1221) mobile implementation and mock retrieval

Start on **Latest** to catch up in publication order. **Stories** follows an entity over time, **Calendar** shows upcoming events and **Activity** opens token and market detail. Open the SOL update to see an editor-written body, inline price replay, contextual actions and related exploration. A post can also stand alone without a chart or an outlook.

## Earlier Feed design

The diagrams, requirements and acceptance notes below describe the earlier carousel design. The current Latest behavior is documented at the top of this page.

Feed is the first screen. It shows the newest updates, the stories that are still moving, and the next event on the calendar, so someone can understand why it moved and act in the same app.

```mermaid
mindmap
  root((Feed))
    Latest updates
      Carousel of up to 5
      All updates
      Update sheet
    Developing stories
      Tiles
      Story details
      To be decided
    Calendar
      Next big event
      Full calendar
      Event sheet
        Last 3 times
      Later
        Remind me
```

Three sections, top to bottom.

```mermaid
flowchart TD
  Feed[Feed] --> Updates[Latest updates]
  Feed --> Stories[Developing stories]
  Feed --> Cal[Calendar]
  Updates -->|All updates| List[All updates]
  Updates -->|Tap a card| Sheet[Update sheet]
  List -->|Tap a row| Sheet
  Stories -->|Tap a tile| Details[Story details]
  Cal -->|Tap the card| CalScreen[Calendar]
  CalScreen -->|Tap an event| Event[Event sheet]
  style Stories stroke-dasharray: 5 5
  style Details stroke-dasharray: 5 5
```

Developing stories is **to be decided — in brainstorm**.

## 1. Latest updates

The top of Feed is a swipeable carousel of the newest updates, up to five. Each update appears once.

A card shows:

- A picture, when there is one
- The entity or topic, and how long ago it happened
- The headline
- A short summary of what happened

When there is no picture, the card is text only: more of the headline and summary, and **Read →**.

Under the cards: page bars, and **All updates →**. The next card peeks in from the right.

```mermaid
flowchart LR
  Card[A latest-update card] -->|Tap| Sheet[Update sheet]
  All[All updates] --> List[One list, newest first, grouped by day]
  List -->|Tap a row| Sheet
  Sheet --> A[What happened]
  Sheet --> B[How we got here]
  Sheet --> C[What to watch]
  Sheet --> D[Sources]
```

**All updates** is one list of every update, newest first, grouped by day. A row shows the headline, a short summary, the time and the category. Tapping a row opens the same update sheet as a carousel card.

Whether a row also carries a tradable or market-open mark is **to be decided**.

### If something is missing

- While updates are loading, people see a skeleton shaped like the real content — a card for the carousel, tiles for the mosaic, a card for the calendar and row cards for the list — instead of a spinner, so nothing jumps when the real content lands.
- If there are none: "No published updates yet."
- If they fail to load: "Latest updates unavailable," with a way to try again.
- If a refresh fails after cards were already shown, the cards stay, and people see: "Refresh failed. Showing the last loaded updates."
- Every five minutes at rest, Feed refreshes updates and stories silently in place: fresh content is already on screen when it arrives. There is no "New updates" bar. A result that lands while a finger is down applies when the press ends, so nothing moves under the finger.

### Requirements

Must:

- Show up to five of the newest updates as a swipeable carousel at the top of Feed, with no update shown twice.
- Show the entity, time, headline and summary on each card, and a picture when there is one.
- Open **All updates** as one list, newest first, grouped by day.
- Open the update sheet from a card or a row, with what happened, how we got here, what to watch, and sources.

Should:

- Let the next card peek from the right, with page bars under the track.
- Fall back to a text-only card, with **Read →**, when there is no picture.
- Keep the last loaded cards when a refresh fails.

### Acceptance

People can swipe the newest updates, open the sheet from a card, open the full day-grouped list, and open the same sheet from a row. An empty Feed says there are no updates yet. A failure offers a retry, or keeps the last cards if they were already on screen.

## 2. Developing stories

The middle of Feed is Developing stories: tiles on Feed, and a details screen when someone taps a tile.

**To be decided — in brainstorm.** Nothing in this section is final.

```mermaid
flowchart LR
  Tiles[Story tiles] -->|Tap a tile| Details[Story details]
  Details --> S[Summary]
  Details --> P[Price action]
  Details --> R[What it is related to]
  style Tiles stroke-dasharray: 5 5
  style Details stroke-dasharray: 5 5
```

### Open questions

1. How are the tiles shown — their look, size and layout?
2. What does a tile show (title, how fresh it is, a price, or something else)?
3. What does the details screen contain, and in what order — summary, price action, and what the story is related to?
4. How is price action shown on the tiles and the details screen?

### Requirements

Must:

- Sit in the middle of Feed, between latest updates and the calendar.
- Each story shows the up to three markets its entity moves; prices come from Hyperliquid, and a missing or stale price shows nothing.
- Show up to 20 developing stories, 10 per mosaic page.

Everything else in this section is **to be decided**.

## 3. Calendar

The bottom of Feed is a compact card for the next big event.

The card shows:

- **Next big event** on the left, and **Calendar →** on the right
- The event title
- Date, time, and the estimate when there is one
- A countdown

Tapping the card opens the calendar.

```mermaid
flowchart LR
  Card[Next-big-event card] -->|Tap| Cal[Calendar]
  Cal -->|Tap an event| Sheet[Event sheet]
  Sheet --> T[Time]
  Sheet --> E[Estimate]
  Sheet --> P[Previous]
  Sheet --> L[Last 3 times]
  Sheet --> S[Source]
```

**Calendar** is the full calendar: a month, and the events for the day someone selects. An event row shows the time, the title, the estimate and the previous figure.

Tapping an event opens the **event sheet**: the time, the estimate, the previous figure, and a source.

**Last 3 times.** For a recurring release we follow (US CPI, PPI, jobs, the Fed rate decision, GDP and retail sales), the event sheet also shows how markets moved the last few times it printed, under **LAST 3 TIMES · 24H MOVE**. Each row is one past release, newest first:

- The release date
- The result: the actual against the estimate
- For each market this event moves, up to three, the price change over the 24 hours after the release, in green when up and red when down

The markets are the ones linked to that event, the same way Developing stories link theirs. Other events show no table.

### Later

This is not part of Feed yet:

- **Remind me**

### If something is missing

- If there is no upcoming event this week: "No upcoming events this week."
- If the card fails to load, people can try again.
- If a refresh fails after an event was already shown, the event stays, and people see that the refresh failed.
- Last 3 times shows however many past releases there are, up to three. A missing price, or a release with no exact time, shows a dash, never a guess. With no past releases, or if they fail to load, the table is left out. It never shows sample figures.

### Requirements

Must:

- Show the next big event on a compact card: title, date, time, countdown, and the estimate when there is one.
- Open the full calendar from the card, and the event sheet from an event.
- Show time, estimate, previous figure and source on the event sheet.
- For a followed recurring release, show its last up to three releases with date, actual against estimate, and each linked market's 24-hour move.
- Never show sample or made-up figures in Last 3 times.

Should:

- Keep the countdown fully visible, even when the title is long.
- Keep the last loaded event when a refresh fails.

### Acceptance

People see the next big event and its countdown at the bottom of Feed, open the calendar from the card, and open an event sheet that shows the time, estimate, previous figure and source. For US CPI, the sheet also shows its last three releases with actual against estimate and how its markets moved in the next 24 hours. With no event this week, the card says so.

## Out of scope

These are not part of Feed. People reach them from elsewhere, including from the calendar:

- Markets
- Smart wallets

## Related issues

| Issue | What it covers |
| --- | --- |
| [#681](https://github.com/b-bhu/myboon/issues/681) | Latest-updates carousel of up to five cards at the top of Feed |
| [#682](https://github.com/b-bhu/myboon/issues/682) | Compact card for the next big event |
| [#683](https://github.com/b-bhu/myboon/issues/683) | Store the up to three markets each entity moves |
| [#690](https://github.com/b-bhu/myboon/issues/690) | The entity manager picks each entity's markets once, with a reviewed first fill |
| [#691](https://github.com/b-bhu/myboon/issues/691) | Prices and charts for those markets, served to the app |
| [#684](https://github.com/b-bhu/myboon/issues/684) | Story tiles and the details chart show each story's markets |
| [#701](https://github.com/b-bhu/myboon/issues/701) | Store each dated release of a followed recurring event |
| [#702](https://github.com/b-bhu/myboon/issues/702) | Save those releases from the calendar provider, past six months and then daily |
| [#703](https://github.com/b-bhu/myboon/issues/703) | Serve the last three releases and their 24-hour market moves |
| [#704](https://github.com/b-bhu/myboon/issues/704) | Last 3 times table in the event sheet |
