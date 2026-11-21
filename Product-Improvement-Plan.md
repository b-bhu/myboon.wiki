# Product Improvement Plan

Design reviews and proposed changes, one section per screen. Proposed changes are drafts until the owner approves them and they are filed as issues.

## Feed

### Design review

Reviewed on Nov 21, 2026 from the locked Feed home mock (`docs/design/feed.html`, commit `35d3a5c2`), the [[Feed]] wiki page, the Decision Log and the open issues. Nothing was run in the app. Anything I could not tell is marked "unconfirmed".

Three labels are used below: **real** (shipped in the app), **mock** (drawn in the locked design only), and **idea** (my suggestion).

#### 1. First impression

In three seconds I understand: this is a market news feed. A big card with a headline and one line of summary, then a grid of topic tiles with green and red numbers, then one event with a countdown. The tiles are the surprise. They look like a market board, and they tell me the news is tied to prices. That is the promise of the app.

I do not know what the tiles mean yet. I would tap the first big card, because it is the biggest thing and has a headline I can read. I would glance at the tiles, spot the biggest number, and tap that. I would ignore the calendar card at the bottom on day one. I would come back tomorrow only if the top card is new and the tiles have changed since yesterday. The screen is calm and tidy. It is also a little cold: no greeting, no sign of "what changed since you last looked".

#### 2. What's working

Keep these.

- **Big top card with a peeking next card.** One clear thing to read first, and the peek says "swipe" without any words. (mock)
- **Text-only card that matches image cards.** A missing picture does not leave a hole. The headline and summary fill the space. (mock)
- **A price move on every tile.** News and market sit side by side. This is the core of the product. (mock)
- **Arrow and sign, not only colour.** Up and down are readable without seeing green or red. (mock)
- **Tile size from activity.** A busy story takes more room. It is a fresh idea that shows what is hot without a ranking number. (mock)
- **One calm background and one gold link colour.** Gold is used only on small links, so the eye is never fighting. (mock)
- **Calendar countdown in large mono.** One glance and I know when the next big event is. Clean and unforced. (mock)
- **Screen reader labels on the carousel, tiles and calendar card.** Already described in the mock. (mock)
- **Missing price shows nothing, never a guess.** Honest. (wiki rule)

#### 3. Friction

Only the ones a real person would feel.

1. **Tile size has no explanation, and the numbers argue with it.** *Where:* Developing stories. The biggest tile, US vs Iran, shows +2.8%. A small tile, VIX, shows +8.4%. *What I feel:* the small tile has the bigger move, so why is the other one big? I decide the grid is random. *Why it matters:* the best idea on the screen reads as noise. The size rule is only in the screen reader label.
2. **The small tiles are tiny and uneven.** *Where:* the narrow tiles (DXY, VIX, Yen, UK gilts), about 51 by 63 points with 11 point text, next to wide tiles that also show "N updates". *What I feel:* some tiles are tidy, some are cramped, and names like "Trump tariffs" wrap to two lines. They do not feel like the same kind of thing. *Why it matters:* a narrow tile is hard to hit with a thumb and hard to read.
3. **Two sets of page bars.** *Where:* under the carousel, and to the right of the Developing stories heading. *What I feel:* two little bar groups that look the same. I do not know which one controls what. *Why it matters:* the peek already says "swipe". The second set adds noise.
4. **"All updates →" is a small target.** *Where:* just under the carousel, 94 by 24 points, next to the page bars. *What I feel:* I miss it with my thumb, or I hit a bar or a card. *Why it matters:* it is the only way into the full list.
5. **No way into the full list of stories.** *Where:* Developing stories. Pages of tiles, then nothing. The mock's own note asks how many pages come before "All topics". The All stories screen is drawn, but I cannot see how to reach it from Feed home. *What I feel:* if my story is on page 3 I cannot be sure I saw everything. *Why it matters:* it is a dead end on a screen whose job is discovery. (the way in is unconfirmed)
6. **The bell has no destination.** *Where:* top right. The mock gives it a gold unread dot. I cannot find a notification screen in the design; the design language lists Notifications as not done. *What I feel:* a dot that promises something, then possibly nothing. *Why it matters:* a dot that leads nowhere trains people to ignore the bell. (unconfirmed)
7. **Smart wallets and the market heatmap lost their home.** *Where:* the "Markets now" screen is drawn, but Feed home no longer has the slides that led to it. The mock itself asks where they should live. *What I feel:* anyone who used them on the old Feed will find them gone. *Why it matters:* real content could become unreachable. (open decision)

Cut as too fussy: the size of the top picture, the countdown showing hours, the extra icons in the top bar, and the colour of VIX (see open questions).

#### 4. Missing states

The mock has one-line side notes for some states. None are drawn, and some conflict with the wiki.

- **Loading:** notes say skeleton card and skeleton tiles. Calendar loading is not mentioned. Not drawn.
- **Empty section:** the mock says hide the section. The [[Feed]] wiki says "No published updates yet." and "No upcoming events this week." These conflict.
- **Whole screen empty:** if all three sections hide, the screen is blank. Not designed.
- **Error with retry:** the wiki has the wording, the mock does not draw it.
- **Failed refresh with cards already shown:** wiki rule only. Not drawn.
- **Offline:** only Topic detail says "freeze price with last-updated label". Nothing for Feed home.
- **A picture that fails to load:** not drawn. The text-only card is the natural fallback.
- **Long headline or long story name:** tile names wrap to two lines; nothing says what happens at three.
- **Missing or stale price on a tile:** the rule says show nothing. A tile with no number is not drawn.
- **Fewer than five updates, or a single update:** page bars with one bar are not drawn.
- **First visit:** nothing special is drawn. That is fine for now. No welcome and no permission request is a good thing here.
- **Pull to refresh:** haptics are specified. The look of the refresh is not drawn.

#### 5. Proposed changes

Ordered by user impact. None are filed yet.

1. **Design the missing Feed home states.** Draw loading, empty, error, offline and failed refresh, and settle hide versus message for empty sections. *Benefit:* a bad connection or quiet day feels calm instead of broken, and the mock and the wiki stop disagreeing. *Reference:* Instagram and X keep cached content on screen with a thin notice when offline. *Issue:* draft, not yet filed ("Feed home: design the loading, empty, error and offline states").
2. **Make the tiles say what size and numbers mean.** Add one quiet caption, use one tile shape with one rule for the update count, and drop the narrowest tiles. *Benefit:* the best idea on the screen is understood without being explained out loud, and no loud number sits on a tiny tile. *Reference:* Finviz's map names what size and colour stand for; Apple Stocks keeps every row the same shape so numbers compare fairly. *Issue:* draft, not yet filed ("Feed home: make Developing stories tiles say what size and numbers mean").
3. **Bigger tap areas and one set of page bars.** Give text links at least a 44 point tap area and drop the page bars beside the Developing stories heading. *Benefit:* fewer missed taps and a calmer middle of the screen. *Reference:* Apple's 44 point minimum control size; App Store horizontal shelves rely on the peeking card, not dots. *Issue:* draft, not yet filed ("Feed home: bigger tap areas on text links and one set of page bars").

Ideas I considered and cut: a greeting, a "since you last looked" strip, auto-advance on the carousel, a reminder button on the calendar card, and a tutorial for the tiles. Each adds something to read without a clear user who needs it today. "Since you last looked" is the likely add-back if the owner wants a reason to open the app every day (see open questions).

#### 6. Vision

Feed should feel like opening a morning briefing that already knows what moved. One headline I can read in a breath, a board of stories where the busy ones are plainly bigger, and one date I should not forget. Nothing blinks and nothing asks me for anything. When something is wrong, the screen says so in one short line and keeps what it has.

#### 7. Must preserve

From the Nov 21 locks and the design language. Do not touch.

- Bigger Latest updates carousel with no "Today" header.
- Text-only update cards match image cards without the picture: label, time, headline and summary, no footer.
- Developing stories tiles that each show a price move, sized by 24-hour activity.
- Slim Next big event card at the bottom; sections take their content height.
- Section order: Latest updates, Developing stories, Next big event.
- Feed colours, the one gold link colour, hairline borders, no shadows, spacing from 4, 8, 12, 16, 24, 32.
- Arrow plus colour for up and down, never colour alone.
- A missing or stale price shows nothing; sample figures are never shown.
- Haptics only on pull to refresh within Feed.

#### 8. Open questions

For the owner.

1. **Hide or say something when a section is empty?** The mock hides it; the Feed wiki shows a message. I would hide the middle and bottom sections and show one friendly block only when everything is empty. This decides draft 1.
2. **Where do Smart wallets and the Markets heatmap live now?** They left Feed home. Nothing on Feed home leads to them. This blocks anything touching Markets now.
3. **What does the bell open?** If there is no notification screen yet, should the bell wait?
4. **How does someone reach All stories, and how many pages of tiles before that?** The mock shows 25 tiles across 3 pages.
5. **Is dropping the second set of page bars acceptable?** The latest lock included them.
6. **Colour for things where up is not good**, such as VIX and bond yields. Green for up is the rule, but a rising VIX is not good news. Keep the rule or use a neutral colour for those?
7. **Remind me.** The calendar event sheet in the mock has "Remind me 1h before". The Feed wiki lists it as "Later". Which one is right?
8. **Is a "since you last looked" cue wanted?** It is the strongest reason to reopen the app tomorrow. It is also an addition, so I left it out.
9. **Wiki is behind the mock.** The Feed page still says Developing stories is "to be decided". Should the Feed page be updated to match the lock?

#### Could not judge from the mock

How the shipped app behaves today; the pull-to-refresh look; real tile counts; the real top-card picture (pictures did not render in my view); the screens behind the bell and the avatar; scroll and tap feel.
