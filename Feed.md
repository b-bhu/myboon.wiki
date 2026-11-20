# Feed

MyBoon sticks market context to the next action — understand why it moved, then act in the same app.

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
      Later
        Last 3 times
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

- While updates are loading, people see a placeholder the size of one card.
- If there are none: "No published updates yet."
- If they fail to load: "Latest updates unavailable," with a way to try again.
- If a refresh fails after cards were already shown, the cards stay, and people see: "Refresh failed. Showing the last loaded updates."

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
  Sheet --> S[Source]
```

**Calendar** is the full calendar: a month, and the events for the day someone selects. An event row shows the time, the title, the estimate and the previous figure.

Tapping an event opens the **event sheet**: the time, the estimate, the previous figure, and a source.

### Later

These are not part of Feed yet:

- **Last 3 times** — how markets reacted the last few times this event printed
- **Remind me**

### If something is missing

- If there is no upcoming event this week: "No upcoming events this week."
- If the card fails to load, people can try again.
- If a refresh fails after an event was already shown, the event stays, and people see that the refresh failed.

### Requirements

Must:

- Show the next big event on a compact card: title, date, time, countdown, and the estimate when there is one.
- Open the full calendar from the card, and the event sheet from an event.
- Show time, estimate, previous figure and source on the event sheet.

Should:

- Keep the countdown fully visible, even when the title is long.
- Keep the last loaded event when a refresh fails.

### Acceptance

People see the next big event and its countdown at the bottom of Feed, open the calendar from the card, and open an event sheet that shows the time, estimate, previous figure and source. With no event this week, the card says so.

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
