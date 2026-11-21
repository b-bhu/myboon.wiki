# Product Improvement Plan

Design reviews and proposed changes, one section per screen. Proposed changes are drafts until the owner approves them and they are filed as issues.

## Feed

### Design review

Source: the locked Feed mock, `docs/design/feed.html`, frame "Feed home". Labels below: **Drawn** is in the mock, **Inferred** is my reading, **Idea** is mine.

#### 1. First impression

In three seconds I get "a news feed with market numbers". The big headline card says news; the tiles with green and red numbers say markets. I tap the lead headline first. I ignore the tiny tickers. It feels calm and serious, a little dense in the middle. What would bring me back tomorrow is the headline and the countdown to the Fed. Nothing yet tells me the app knows me.

#### 2. What's working

- **Drawn:** the lead card is the clear first thing. Big headline, two lines of summary, and the next card peeking in says "swipe".
- **Drawn:** the pager bars plus "All updates →" on one row. Quiet and clear.
- **Drawn:** the lead tile is bigger than the rest. Size tells you rank.
- **Drawn:** the "Next big event" countdown. One number, one event. Easy to feel.
- **Drawn:** green and red come with arrows and signs, so colour is not the only signal.
- **Drawn:** three tabs only. Easy to reach with a thumb.

#### 3. Friction

1. **Markets is hidden.** Smart wallets, the heatmap and trending tokens are only reachable by going Calendar, then "Markets →". Nothing on the home hints they exist. A user who would love them never finds them.
2. **The stories grid is too much.** About 25 tiles over three sideways pages, with the next column cut off. It feels like a pile, not a pick. It also sits just under the lead carousel, so two sideways swipes are stacked on top of each other.
3. **The first story tile looks selected.** It has a bright outline. On a home screen nothing is selected, so it reads as a glitch or a pressed state.
4. **Tiles speak finance.** DXY, VIX, UST, TTF, FX. A newcomer can't read them. The percent also doesn't say over what time ("+2.8%" today? this week?).
5. **No way to reach "All stories" from the home.** The screen is drawn, but the home has no link to it. **Inferred:** you scroll the grid to the end.
6. **Following has no payoff on the home.** You can follow stories on All stories, but home tiles don't show it or put them first.
7. **Event card has a big empty bottom half** in the mock. **Inferred:** it is stretched to fill the phone. If real, it wastes the best space on the screen.

#### 4. Missing states

Not drawn for the home: first visit, loading, nothing new, offline or stale, error, a lead image that fails, a very long headline, a story with no market number, pull to refresh. The mock itself shows broken images where the lead images and wordmark are missing, which is a hint these need a fallback. Draft 03 covers these.

#### 5. Proposed changes

Ordered by user impact.

1. **Give Markets a visible door on the home** (Idea). One calm row with a one-line peek. Benefit: people find the smart-wallet and market screens. Reference: Robinhood home "Top movers" row; Coinbase "Trending". Draft, not yet filed: `/private/tmp/claude-503/-Users-bibhu--claude-spares-spare-7PjOcv/7db71393-281d-48c6-a800-f785a89bea25/scratchpad/drafts-v2/01-feed-home-markets-entry.md`
2. **Calmer stories grid** (Idea). One page, plain names, a time on every percent, a visible "All stories →", no selected-looking outline. Benefit: you read the home in seconds and know where the rest is. Reference: Apple News Top Stories; Google Finance. Draft, not yet filed: `/private/tmp/claude-503/-Users-bibhu--claude-spares-spare-7PjOcv/7db71393-281d-48c6-a800-f785a89bea25/scratchpad/drafts-v2/02-feed-home-calmer-stories-grid.md`
3. **Design the home states** (Idea). Placeholders, nothing-new line, offline with "Updated 2h ago", plain error with Try again, image fallback. Benefit: the home never looks broken. Reference: Instagram placeholders; Apple News offline. Draft, not yet filed: `/private/tmp/claude-503/-Users-bibhu--claude-spares-spare-7PjOcv/7db71393-281d-48c6-a800-f785a89bea25/scratchpad/drafts-v2/03-feed-home-states.md`
4. **Followed stories come first and look followed** (Idea). Benefit: following visibly changes my home, so I keep following. Reference: Apple News My Topics; Google News Following. Draft, not yet filed: `/private/tmp/claude-503/-Users-bibhu--claude-spares-spare-7PjOcv/7db71393-281d-48c6-a800-f785a89bea25/scratchpad/drafts-v2/04-feed-home-followed-stories-first.md`

Cut on purpose: no new widgets, no extra cards, no personalisation features beyond following. A better home here is a calmer home.

#### 6. Vision

Open the app, read the one headline that matters, glance at three stories that are moving, see the next big event, and know exactly where to go for more. Everything else is one tap away, nothing is hidden, nothing shouts.

#### 7. Must preserve

- Lead carousel with peeking next card, pager bars and "All updates →".
- Bigger lead tile in Developing stories; tap opens Topic detail.
- Green and red with arrows and signs.
- "Next big event" countdown card and its link to Calendar.
- Three tabs: Feed, Apps, Wallet.
- Calendar to Markets link.

#### 8. Open questions for the owner

- Is the empty bottom half of the event card real, or just the mock stretching to fill the phone?
- What do the bell and the "b" avatar open? Not drawn.
- Does the home refresh by pulling down? Does it update on its own?
- How are lead updates and stories chosen and ordered? Does anything on the home change per person?
- Is "Apps" understandable to a new user? What is inside it? (Not in this mock.)
- Should Markets get its own door on the home, or is it meant to live under Calendar?
- What is the time window on the tile percents? I assumed 24 hours.
