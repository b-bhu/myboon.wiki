# Product Improvement Plan

Design reviews and proposed changes, one section per screen. Proposed changes are drafts until the owner approves them and they are filed as issues.

## Feed

### Design review: story tiles and the story details screen

Source: the locked Feed mock, `docs/design/feed.html`, frames "Feed home" and "Topic detail". The tile grid (shapes, sizes, arrows, sparklines, lead outline) is locked. This review is only about the words in it and the words on the details screen. Labels: **Drawn** is in the mock, **Inferred** is my reading, **Idea** is mine.

#### 1. First impression

On the tiles I read a topic name and a market number, and I can't tell how fresh the story is. On the details screen I read the same news over and over, and the bottom half is full of codes like "5Y5Y · INFLATION".

#### 2. What's working

- **Drawn:** up and down are spelled out with arrows and words, not colour alone.
- **Drawn:** the "not a forecast" caution and a confidence line on every chain card.
- **Drawn:** the details order: title, Latest, Market impact, timeline, what could be affected.
- **Drawn:** the trade button is optional and sits last.

#### 3. Friction

1. **Tile names are tickers.** BRENT, US2Y, DXY, VIX. A newcomer can't read them.
2. **Tiles don't say how fresh a story is.** "12 updates" has no time next to it.
3. **The percent has no time window.** Inferred: 24 hours.
4. **The same news appears five times on the details screen.** The one-line summary, the Latest card, the first two timeline items and the first Topic news headline all say the talks stalled over sanctions relief.
5. **The chain is jargon.** Ticker codes as labels, "breakeven up 7 bp", "4/5 signals" without saying what is counted, and the label "Causal chain".
6. **No Follow on the details screen.** Following only exists on All stories.
7. **Bitcoin looks as strong as Brent** on the market card, though the chain says low confidence.
8. **"Trade Brent perps" and "Continues in MyBoon"** say little to a newcomer, and you are already in MyBoon.

#### 4. Missing states

Not the focus here. A tile with no market number and a very long tile title are the two worth checking.

#### 5. Proposed changes

Ordered by user impact. All are drafts, none filed.

1. **Details: stop saying the same news five times** (Idea). The summary becomes why it matters, the timeline starts before the latest update, and Topic news folds into the timeline with "Read →". Draft: `drafts-v3/01-details-stop-repeating.md`
2. **Details: say the chain in plain words** (Idea). Codes become names, evidence becomes sentences, "4 of 5 signs agree", drop "Causal chain". Cards unchanged. Draft: `drafts-v3/02-details-chain-plain-words.md`
3. **Tiles: same shapes, better words** (Idea). Plain market names, "12 updates · 40m", and one "24h moves" label in the title row. Draft: `drafts-v3/03-tiles-better-words.md`
4. **Details: Follow, chart dots and a clearer button** (Idea). A "+ Follow" pill in the top bar, yellow story-update dots on the Brent chart, Bitcoin labelled "Also watching · low confidence", button "Trade Brent". Draft: `drafts-v3/04-details-follow-dots-button.md`

Drafts live in the scratchpad folder next to this clone. Cut on purpose: no new sections, no layout changes.

#### 6. Vision

A tile tells you what moved and how fresh the story is, in words you know. The details screen reads like a story: why it matters, what happened, what could follow. Every line says something new.

#### 7. Must preserve

- The whole tile grid as drawn.
- Details section order.
- Up and down in words.
- The "not a forecast" caution and the confidence line.
- The optional trade button at the bottom.

#### 8. Open questions for the owner

- Who is the reader: traders who know DXY, VIX and "perps", or newcomers? This sets how plain the words go.
- Do the tile percents cover 24 hours?
- Should the details screen get a Follow button?
- Drop the Topic news list and link the timeline instead?
- Is the story-dot overlay on the chart worth it?
