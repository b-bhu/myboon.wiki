# Feed

The home tab people open first. This page is the map for anyone working on it.

**Last verified:** 19 Nov 2026, 5:02 PM IST at main [`49e21718`](https://github.com/b-bhu/myboon/commit/49e217182515022db34020e5e5789c02edad8f42). Live API: `https://api.myboon.tech`.

Colours and type: [DESIGN.md](https://github.com/b-bhu/myboon/blob/main/docs/design/DESIGN.md) and `apps/hybrid-expo/features/feed/feed-design.ts` (`FEED_TOKENS`).

## Design mocks

| Source | What it is |
| --- | --- |
| **Current on main** | [`docs/design/feed.html`](https://github.com/b-bhu/myboon/blob/main/docs/design/feed.html) still shows a "Today" header on `#s-home`. That is what ships in the repo today. |
| **Locked, not merged** | Branch `design/feed-home-lock` at [`b79e623`](https://github.com/b-bhu/myboon/blob/b79e62378f64e30258ddd6db9de9c03dd561cdc5/docs/design/feed.html). Three bands: latest-updates carousel, Developing stories, slim calendar. This is the target for [#681](https://github.com/b-bhu/myboon/issues/681), [#682](https://github.com/b-bhu/myboon/issues/682) and [#684](https://github.com/b-bhu/myboon/issues/684). Read it with `git show b79e623:docs/design/feed.html`. Don't check the branch out. The mock data is fake. |

The live app is not the lock yet. See [Live today vs the target](#live-today-vs-the-target).

## What's on Feed

```mermaid
mindmap
  root((Feed))
    Top
      Latest updates carousel
        up to 5
        All updates list
        Tap opens sheet
      Issue 681
        agent-ready
    Middle
      Developing story tiles
      Story details
      In brainstorm
        not final
      Issues 683 and 684
        on hold
    Bottom
      Calendar card
        Issue 682
      Calendar screen
      Event sheet
        time, estimate, previous, source
      Deferred
        Last 3 times
        Remind me
    Data
      Latest-updates job
      Entity system
      Backpack calendar
```

## Target flow

```mermaid
flowchart TD
  Home[Feed home] --> Carousel[Latest updates carousel]
  Carousel -->|All updates| List["All updates /feed"]
  List -->|tap a row| Sheet[Update bottom sheet]
  Carousel -->|tap a card| Sheet
  Home --> Tiles[Developing story tiles]
  Tiles -->|tap a tile| Details[Story details]
  Home --> Card[Calendar card]
  Card -->|tap the card| Cal[Calendar screen]
  Cal -->|tap an event| Event[Event sheet]
  Cal -->|Markets| Out[Markets now, wallets, heatmap]
  style Tiles stroke-dasharray: 5 5
  style Details stroke-dasharray: 5 5
  style Out stroke-dasharray: 5 5
```

Solid boxes are built, or have an agent-ready issue. Dashed boxes are in brainstorm, or out of this round.

## Live today vs the target

Bibhu's Feed is three bands: latest updates on top, Developing stories in the middle, calendar at the bottom. The live home is still four bands, and the same updates show twice.

```mermaid
flowchart TB
  subgraph live [Live on main today]
    T[Today carousel — up to 5]
    M[Developing story mosaic]
    L[Latest update full cards — default 12]
    C[Calendar card — three rows, stretches]
  end
  subgraph target [Target after 681 and 682]
    H[Latest updates carousel — up to 5]
    S[Developing stories]
    K[Slim two-row calendar card]
  end
  T --> H
  L --> H
  M --> S
  C --> K
```

| Band | Live today | Target |
| --- | --- | --- |
| Top | A "Today" header, date/count line, and compact carousel. "All updates →" is in the header. | One swipeable carousel of up to 5 latest updates. No "Today" header. Page bars and "All updates →" sit under the track. [#681](https://github.com/b-bhu/myboon/issues/681) |
| Duplicate block | `LatestUpdateSegment` sits under the mosaic and shows full cards (what happened, how we got here, what to watch, sources). A tap does not open the sheet, because the card is already expanded. Same API as Today, so each update appears twice. | That block is removed. |
| Middle | Mosaic, heading "Developing story". | Same place. Tiles and the details screen are [in brainstorm](#2-developing-stories--in-brainstorm--not-final). |
| Bottom | Three-row card that fills leftover height. Label: "Calendar · next big event". | Compact two-row card. [#682](https://github.com/b-bhu/myboon/issues/682) |

Home screen: `apps/hybrid-expo/app/index.tsx` → `features/home/HomeScreen.tsx` → `features/home/components/HomeFeedOverview.tsx`.

## Data flow

```mermaid
flowchart LR
  Scout[Scout and analyst] --> EM[Entity manager]
  EM --> Items[Entity items]
  Items --> Stories["GET /stories"]
  Job[Latest-updates job] --> Cards[Live latest_updates rows]
  Cards --> Updates["GET /latest-updates"]
  Pack[Backpack] --> Cal["GET /calendar"]
  Stories --> App[Feed app]
  Updates --> App
  Cal --> App
```

- The entity manager writes items. `GET /stories` picks entities with at least 3 items in the last 7 days, newest first, capped at 12 (`packages/api/src/stories.ts`).
- The latest-updates job (`packages/latest-updates`, PM2 `myboon-latest-updates`) writes one live card per active entity. The API only returns `visibility = 'live'`.
- The app reads those two endpoints plus `/calendar`. It does not call `/narratives`.

See also [[V4-Design]].

## 1. Latest updates

### What you see

**After [#681](https://github.com/b-bhu/myboon/issues/681):** a 280px-tall snap carousel of up to 5 cards. Image cards show a 132px image, entity name, relative time, headline and `whatHappened`. Text-only cards (no image, or a failed image) drop the image box and add "Read →".

**All updates** is already live: one list, newest first, grouped by day. No Following / All tabs. A tap opens the bottom sheet.

### Flow

```mermaid
flowchart LR
  Home[Feed home carousel] -->|All updates| List["/feed FeedScreen"]
  Home -->|tap a card| Sheet[NarrativeSheet]
  List -->|tap a row| Sheet
```

The sheet already has What happened, How we got here, What to watch, and Sources. No second request: the list row already has the text (`feedItemDetail` in `feed.api.ts`).

### API

`GET https://api.myboon.tech/latest-updates?limit=`

| Rule | Value |
| --- | --- |
| Default / max | 12 / 30 (`LATEST_UPDATES_DEFAULT_LIMIT`, `LATEST_UPDATES_MAX_LIMIT`) |
| Offset | None. A `offset` query is ignored. The app fakes later pages by asking for a wider limit and slicing, then stops at 30. |
| Image | `imageUrl` from the newest linked item that has a usable `https://` URL of at most 2048 characters. Source hostname `lookonchain.com` is skipped (the logo, not the image host). [#678](https://github.com/b-bhu/myboon/issues/678) / [PR #679](https://github.com/b-bhu/myboon/pull/679) |
| Empty list | HTTP 200 with `updates: []` |

Response shape (`packages/shared/src/latest-updates/`):

```
{ updates: [{
    id, entitySlug, entityName, entityType,
    headline, whatHappened, howWeGotHere, whatToWatch,
    sources: [{ itemId, title, link, occurredAt }],
    imageUrl, publishedAt
}] }
```

Checked live at 5:02 PM IST: default returned 12 updates (10 with images); `limit=30` returned 30; `offset=12` did not change the first card.

### Files

| Role | Path |
| --- | --- |
| Home | `features/home/components/HomeFeedOverview.tsx`, `features/feed/components/StoryCarousel.tsx` (`TodayCarousel`) |
| All updates | `app/feed.tsx` → `features/feed/FeedScreen.tsx`, `FeedList.tsx`, `UpdateRow.tsx` |
| Sheet | `features/feed/components/NarrativeSheet.tsx` |
| Client | `features/feed/feed.api.ts`, `latest-updates.api.ts`, `use-report-pages.ts` |
| API / types / job | `packages/api/src/latest-updates.ts`, `packages/shared/src/latest-updates/`, `packages/latest-updates/` |

`LatestUpdateSegment.tsx` and `use-latest-updates.ts` exist only until #681 deletes them.

### Status and issues

| Item | Status |
| --- | --- |
| All updates list + sheet | Live |
| Home carousel as the only top band | Not built. [#681](https://github.com/b-bhu/myboon/issues/681) is agent-ready. |
| Paging past 30 | Not built. Fine for now. |

## 2. Developing stories — In brainstorm — not final

Bibhu is redesigning the tiles. The details screen (summary, price action, what the story is related to) will be brainstormed after the tiles. [#683](https://github.com/b-bhu/myboon/issues/683) and [#684](https://github.com/b-bhu/myboon/issues/684) (lead asset and 24h move) are on hold, including the price recommendations, until that is done.

**Do not treat anything below as the final design.** It is only what the live app already does, and the questions still open.

### What is already live

```mermaid
flowchart LR
  Mosaic[Topic mosaic on home] -->|tap a tile| Story["/story/slug StoryScreen"]
```

- Heading on the grid: "Developing story".
- A tile opens `StoryScreen`: name, latest development, a "How we got here" timeline, and Share.
- A market chart and a trade button appear only when the slug is in `MARKET_BY_SLUG` (`feed-mosaic.ts`): `bitcoin` → BTC-PERP, `us-iran-conflict` → WTIOIL-PERP. Neither slug is among the 12 live stories checked today, so no tile and no details screen shows a price or a trade button.
- The API does not send a catch-up summary, a market impact chart, topic news, or a cause chain, so the screen leaves them out.
- An "All stories" screen exists at `/stories` (`AllStoriesScreen.tsx`, Active / Past tabs). Home has no link to it.

### Open questions

1. How tiles are shown: layout, size, heading, and what sits on each tile.
2. What the details screen shows: summary, price action, and what the story is related to.
3. Whether and how a story links to an asset and shows a 24h move ([#683](https://github.com/b-bhu/myboon/issues/683), [#684](https://github.com/b-bhu/myboon/issues/684)).
4. Topic-to-market links and trade buttons stay parked on [#619](https://github.com/b-bhu/myboon/issues/619).

### API (live, no `leadAsset` yet)

`GET https://api.myboon.tech/stories`

```
{ stories: [{
    storySlug, name, latestDevelopment, eventCount,
    updatedAt, imageUrl, imageKind, imageAttribution, entityType
}] }
```

`GET /stories/:storySlug` adds `events` (`text`, `eventAt`, image fields) and `pagination` (`limit`, `offset`, `total`, `hasMore`, `nextOffset`).

Checked live at 5:02 PM IST: 12 stories. No `leadAsset` field. Only `binance-alpha` had an `imageUrl`.

### Files

| Role | Path |
| --- | --- |
| Mosaic | `features/feed/components/TopicMosaic.tsx`, `feed-mosaic.ts` |
| Details | `app/story/[slug].tsx` → `features/feed/StoryScreen.tsx`, `use-story-detail.ts`, `TopicMarketSection.tsx` |
| All stories | `app/stories.tsx` → `AllStoriesScreen.tsx` |
| Client / API | `features/feed/stories.api.ts`, `packages/api/src/stories.ts` |

## 3. Calendar

### What you see

**Home card** (`HomeCalendarCard.tsx`): the next big event this local week, a countdown, the date, the time, and a figure summary (for example "Est 4.25%"). The whole card opens `/calendar`.

**Calendar screen** (`CalendarScreen.tsx`): the month grid and that day's events. "Markets →" in the corner opens Markets now.

**Event sheet** (`CalendarEventSheet.tsx`): category, title, when (date · time · countdown), figures (estimate, previous, actual, or EPS / revenue), and a source link.

### Flow

```mermaid
flowchart LR
  Card[Home calendar card] --> Screen["/calendar"]
  Screen -->|tap an event| EventSheet[Event sheet]
  Screen -->|Markets| Markets["/markets-now"]
```

### API

`GET https://api.myboon.tech/calendar?from=YYYY-MM-DD&to=YYYY-MM-DD`

`from` and `to` are required, UTC dates, at most 31 inclusive days. The home card asks for yesterday through seven days ahead, then keeps this local week.

Response: `range`, `events`, `sources`, `status`, `partial`, `stale`, `generatedAt`, `nextRefreshAt`.

An event always has `id`, `type` (`economic` or `earnings`), `title`, `date`, `startsAt`, `timePrecision`, `source` (`backpack`), `sourceUrl`. Economic events also have `country`, `currency`, `impact`, `unit`, `previous`, `estimate`, `actual`. Earnings events have `symbol`, `epsEstimated`, `epsActual`, `revenueEstimated`, `revenueActual`.

Checked live at 5:02 PM IST for 18–26 Nov 2026 (UTC): status `ready`, 183 earnings + 31 economic events, both Backpack sources ready.

### Files

| Role | Path |
| --- | --- |
| Home card | `features/feed/components/HomeCalendarCard.tsx` |
| Screen / sheet | `app/calendar.tsx` → `CalendarScreen.tsx`, `components/CalendarEventSheet.tsx` |
| Client / API | `features/feed/calendar.api.ts`, `feed-calendar.ts`, `packages/api/src/calendar/` |

### Status and issues

| Item | Status |
| --- | --- |
| Home card, calendar screen, event sheet (time, estimate, previous, source) | Live |
| Slim two-row card | Not built. [#682](https://github.com/b-bhu/myboon/issues/682) is agent-ready. Starts after #681, because both edit `HomeFeedOverview.tsx`. |
| "Last 3 times" (BTC, S&P 500, gold, 24h) | Mock only, and only when `EXPO_PUBLIC_FEED_MOCKS` is on (`eventReactionSample`). No API. No issue. Deferred. |
| Remind me | Not built. No notification setup. No issue. Deferred. |

## Also reachable, not in this round

From Calendar, **Markets →** opens `/markets-now` (`MarketsNowScreen.tsx`): the next event, smart wallets, and the market heatmap. Those continue to `/wallets` and `/market`. They are live screens, not part of this Feed round.

`/stories` (All stories) is also already built, but nothing on Feed home opens it.

## Issues on this page

| Issue | What it is | Status |
| --- | --- | --- |
| [#681](https://github.com/b-bhu/myboon/issues/681) | Home: latest-updates carousel, drop the duplicate Today / Latest update block | agent-ready |
| [#682](https://github.com/b-bhu/myboon/issues/682) | Slimmer home calendar card | agent-ready, after #681 |
| [#683](https://github.com/b-bhu/myboon/issues/683) | Stories API: lead asset and 24h move | grooming, on hold |
| [#684](https://github.com/b-bhu/myboon/issues/684) | Tiles show the 24h move | grooming, on hold, needs #683 and #681 |
| [#619](https://github.com/b-bhu/myboon/issues/619) | Topic-to-market link / trade button | parked |

## See also

- [[V4-Design]] — scout, analyst, entity manager
- [[Decision-Log]]
- [[Roadmap]]
- Older Nov 13 mock shots (they predate latest updates and the lock branch): `images/feed/`
