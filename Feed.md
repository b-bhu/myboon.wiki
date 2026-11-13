# Feed

**Status:** Live in the app as of [PR #616](https://github.com/b-bhu/myboon/pull/616) (merged Nov 13, 2026).

MyBoon sticks market context to the next action — understand why it moved, then act in the same app.

The Feed is one of the main screens. This page is the app side of [[V4-Design]]. Pictures are from the feed mock that shipped in [PR #614](https://github.com/b-bhu/myboon/pull/614). Where the live app differs, the notes say so.

## What's on Feed

```mermaid
mindmap
  root((Feed))
    What you see
      Today band
      Topic mosaic
      Next calendar event
    Where you go
      Topic detail
      Markets now
      Smart wallets
    Where the data comes from
      Stories endpoint
      Entity system
      Calendar
    Not real yet
      Hidden, not faked
      Hardcoded topic-to-market links
```

## How you move around

```mermaid
flowchart LR
  Home[Feed home] --> Tile[Topic tile]
  Tile --> Detail[Topic detail]
  Detail --> Trade[Trade button, opens existing market]
  Home --> Cal[Calendar]
  Cal --> Now[Markets now]
  Now --> Wallets[Smart wallets]
  Now --> Market[Market]
```

## Feed home

![Feed home: Today, a swipeable topic mosaic, and the next calendar event](images/feed/home.png)

Three bands, top to bottom:

1. **Today** — the latest published updates, with All updates to the side.
2. **Developing story** — a swipeable grid of topics. Tile size follows how active the topic is. A spark and percent show when the topic has a mapped market.
3. **Next calendar event** — the next big event this week. The card opens Calendar.

In the mock, the grid is full. In the live app it looks thinner: the stories endpoint currently returns only two topics.

## Topic detail

![Topic detail for US vs Iran, with a chart and one trade action](images/feed/topic-detail.png)

A topic tile opens its own screen: header, latest development, a timeline, and — when the topic has a mapped market — a chart and one trade button. That button opens the market screen the app already has.

The mock shows Iran with Brent crude. The live app has no Brent market, so Iran maps to WTI crude, labelled by the asset name. Anything in the mock that has no data behind it yet is hidden in the app, not faked: a "what could be affected" chain, a second news list, and a second market series.

## Calendar

![Calendar, with Markets in the corner](images/feed/calendar.png)

The month grid and the day's events. **Markets →** in the corner opens Markets now.

## Markets now

![Markets now: next event, smart-wallet activity, and a market heatmap](images/feed/markets-now.png)

Three cards: the next calendar event, smart-wallet activity, and a market heatmap. Each card opens the matching screen. This carousel used to sit on Feed home; it now lives one step further, off Calendar.

## Smart wallets

![Smart wallets leaderboard](images/feed/smart-wallets.png)

A leaderboard of wallets. This screen already existed; Markets now is the new way to reach it from Feed.

## Front end to back end

[[V4-Design]] stops at the entity manager. The step where the app pulls it all together was out of scope there. This table is that missing bridge.

| What's on screen | Data it reads | Which pipeline stage produces it |
| --- | --- | --- |
| Today slides and All updates | `GET /narratives` | Legacy publisher, writing `published_narratives`. The catch-up editor, which should decide what goes in front of users, is not built yet. |
| Topic tiles (name, update count, age) | `GET /stories` (`packages/api/src/stories.ts`), capped at 5 | Entity manager writes the entity items this endpoint reads. Scout finds signals; analyst decides keep or ignore and hands off. |
| Tile size | Total event count on that story. The API does not return 24-hour activity. | Same stories endpoint. |
| Lead spark and percent | Phoenix 1-hour candles for the mapped symbol; falls back to 24-hour change with no line if candles fail | Market data already served to the app, not the news pipeline. |
| Home calendar card | `GET /calendar`, next upcoming event | Calendar feed, not the scout pipeline. |
| Topic header, latest development, timeline | `GET /stories/:slug` | Entity manager items for that entity. |
| Chart (1D / 1W / 1M / 1Y) | Phoenix candles. A range with fewer than two closes is hidden. | Market data. |
| Trade button | Hardcoded slug-to-market table in the app (`apps/hybrid-expo/features/feed/feed-mosaic.ts`). Opens the existing Phoenix market screen. | Not produced by the entity system today. Should be later. |
| Markets now cards | Existing calendar, wallet-activity, and token-heatmap clients | Same as those existing screens. |

## Not real yet

- **The mosaic looks thin.** The stories endpoint is capped at 5 and production currently returns only 2 topics (Bitcoin and US–Iran). The mock shows three swipeable pages. Pages 2 and 3 will not appear until more topics are returned.
- **Topic-to-market links are hardcoded** in the app, by exact story slug (Bitcoin → Bitcoin, US–Iran → WTI crude). The entity system should own this later. Topics with no listed market get no chart and no trade button.
- **The catch-up editor is not built.** The Today band still reads published narratives from the old publisher, which is stopped. The editor that should decide what goes in front of users is the next stage after the entity manager.
- **Anything without data is hidden, not faked:** "what could be affected", a second news list, a second market series, and a category kicker such as "Geopolitics" (live stories have no entity type yet).

## See also

- [[V4-Design]] — scout → analyst → entity manager
- [[Decision-Log]] D42
- Issue [#615](https://github.com/b-bhu/myboon/issues/615), [PR #616](https://github.com/b-bhu/myboon/pull/616) (the app), [PR #614](https://github.com/b-bhu/myboon/pull/614) (the mock)
