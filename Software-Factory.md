# Software Factory

A groomed GitHub issue goes in. A peer-reviewed PR with green CI comes out, and the dispatcher squash-merges it once every gate is green. Agents do the labor, and humans set direction, groom issues and hold veto power via `needs-bucket` / `do-not-merge`.

**Motto:** run the code factory efficiently, cheaply and effectively. The process is built for agents, not humans.

## The line

```mermaid
flowchart LR
  G[grooming] -->|CTO: pre-flight all yes| A[agent-ready]
  A -->|dispatcher claims| B[building]
  B -->|builder opens PR| R[pr-ready-to-review]
  R -->|reviewer: 10/10 + CI green| M[pr-ready-to-merge]
  R -->|send back: builder fixes same PR, max 2 rounds| R
  M -->|dispatcher: all gates green| S((shipped))
  M -.->|conflict| R
  A -.-> X[blocked]
  B -.-> X
  R -.-> X
  X -->|CTO fixes issue in place, removes blocked| A
  X --> C((closed / decided))
```

| Label | Means | Who sets it |
|---|---|---|
| `grooming` | Being shaped into the [[template|Agent-ready-Issue-Template]]. | CTO (Bibhu for product calls) |
| `agent-ready` | Complete input, so any builder can take it. Open decisions: none. | CTO |
| `building` | The builder has claimed it and is working. | Dispatcher |
| `pr-ready-to-review` | The PR is open and waiting for the peer reviewer. | Dispatcher |
| `pr-ready-to-merge` | The reviewer scored 10 and CI is green on that head; queued for gated auto-merge. | Dispatcher |
| `blocked` | An agent stopped: the issue is wrong or incomplete, or the retry cap was hit. It carries a 3-sentence comment: the problem, a proposed fix, the next step. The issue keeps `agent-ready`; the dispatcher skips it until `blocked` comes off. | Builder / dispatcher |
| `needs-bucket` | Touches money, the wallet, the DB or a migration, or the review rounds ran out. It stays on through review, and Bibhu looks at these. | Groomer / dispatcher |

**Rules of the line**
- Once an issue is `agent-ready`, it never goes back to `grooming`. It ends as shipped, closed or decided. When it's `blocked`, the CTO fixes the issue text in place and removes `blocked` (it's still `agent-ready`), splits it, or closes it.
- There's no device test and no QA label. Review means the peer reviewer.
- Only the dispatcher script auto-merges `pr-ready-to-merge` PRs (under strict gates); builder/reviewer agents never merge, push to `main` or deploy.

## Who does what

| Role | Job | Never |
|---|---|---|
| **CTO** | Grooms issues to the template, writes `Depends on #N` lines, and handles `blocked` / `needs-bucket` issues. | Hands over an issue with open decisions. |
| **Builder** (Hermes `myboon-builder`, GLM) | Takes one `agent-ready` issue and opens one PR. Takes the issue apart first. If anything is missing, it stops with `blocked`. | Guesses, merges, or touches labels the dispatcher owns. |
| **Peer reviewer** (Hermes `myboon-qa`, GLM) | Scores the PR against the issue: the two apples, 1–10. Posts one comment, either sign-off or send back. | Changes labels or code. |
| **Dispatcher** (cron, every 5 min) | Claims work (oldest-first, respecting `Depends on #N`), runs one builder and one reviewer side by side, keeps going while work waits, moves labels, and squash-merges gated `pr-ready-to-merge` PRs. | Runs two builds at once or merges without every gate green. |

## Two apples: how a PR is scored

```mermaid
flowchart LR
  subgraph A1[Apple 1: what was asked]
    I[Issue] --- K[Acceptance checklist]
    I --- F[UI: mock frame, opened as a file]
    I --- P[Backend: issue spec]
  end
  subgraph A2[Apple 2: what was delivered]
    D[PR diff at this head]
  end
  A1 <-->|compare| A2 --> S{Score 1-10}
  S -->|10| OK[sign-off → pr-ready-to-merge]
  S -->|below 10| SB[send back: the miss only]
```

- **10 = no blocker, merge right away.** Sign-off happens only at 10. No screenshots are needed. It's a straight comparison of the two apples.
- Apple 1 is the issue, plus the discussion and the mock frame for UI, or the issue spec for backend. Apple 2 is the code.
- **Mock = look, issue = behavior contract.** If the mock and the issue disagree, the reviewer follows the frame for the look and the issue for behavior and names, and says which it followed.
- Anything visible in the frame that isn't in the issue gets named as a leftover with a follow-up. It isn't shipped silently and it isn't dropped silently.
- **At most 2 review rounds.** A send-back fixes only the miss, on the same PR. After that the issue gets `blocked` + `needs-bucket`.

## The token-cost rule

Tokens are the currency. Every line read or written costs money, and every future agent pays again to read it.

- Read only what you need, write the smallest change that does the job, and reuse what already exists before adding.
- Keep files organised so the next change lines up: one clear place for each thing, consistent names, no duplicated logic.
- There's no line cap. A change that scatters across unrelated files isn't one unit, so split it.

## Auto-merge, conflicts, and `Depends on #N`

- **Gated auto-merge (every 5 min):** For each open `pr-ready-to-merge` PR, the dispatcher squash-merges (`--squash --delete-branch`) only if all hold: branch starts with `agent/`, neither the PR nor linked issue carries `needs-bucket` or `do-not-merge` (or `blocked`), the latest `myboon-qa: SIGN-OFF` is `10/10` for the exact head SHA, all CI checks are finished and green, and GitHub reports `MERGEABLE` + `CLEAN`. If a new commit pushed after sign-off leaves the head without `SIGN-OFF`, the dispatcher resets the PR to `pr-ready-to-review` for re-review.
- **Merge conflicts:** If a `pr-ready-to-merge` PR is `CONFLICTING` (or the merge fails due to a conflict), the dispatcher drops `pr-ready-to-merge`, adds `pr-ready-to-review`, and posts a `myboon-qa: SEND BACK` comment telling the builder to rebase on `origin/main`, resolve, and re-run checks. This counts toward the max-2 review rounds (`blocked` + `needs-bucket` if exhausted).
- **Dependencies (`Depends on #N`):** In the issue body (e.g. under `## Dependencies`), write `Depends on #906, #803`. The dispatcher skips any `agent-ready` candidate while any referenced `#N` is still `OPEN`, and picks it up automatically on the first tick after `#N` closes.

## How the line runs (since 1 Dec 2026)

```mermaid
flowchart LR
  T[Cron fires, every 5 min] --> B[Builder leg]
  T --> Q[Reviewer leg]
  B -->|run done, more work waiting| B
  Q -->|run done, more work waiting| Q
  B --> F[One fixed folder: ~/work/myboon-builder]
  B --> C1[Memory cap 2.5 GB]
  Q --> C2[Memory cap 1.4 GB]
```

- **One builder folder.** Every build, CI fix, send-back fix and resume runs in `~/work/myboon-builder`. It's reset to a clean `origin/main` (leftovers are stashed, not deleted) and switched to `agent/<slug>-<n>`. No git worktrees, so disk stays flat.
- **No waiting for the next tick.** When a run finishes and more work is eligible, the next one starts right away. The limit is 6 runs per leg and a start budget under the 1-hour cron limit.
- **Reviewer alongside the builder.** They hold separate locks, so a review doesn't wait for a build. Still at most 1 builder and 1 reviewer.
- **Memory fence.** Each run gets its own memory cap. If a test eats too much, the kill stays inside that run and production isn't touched. A build cut off this way is resumed once. If it's cut off again, it gets `blocked`.
- **pnpm 10.28** (the repo pin) inside every build.
- **First run on the new line (1 Dec):** #955 hit its memory cap 3 times and still shipped [PR #963](https://github.com/b-bhu/myboon/pull/963) in 9 minutes (2.6M tokens). The reviewer signed it off in 2.5 minutes, and it auto-merged at 3:00 PM IST.

## Numbers (last 10 runs, 24 Nov 2026)

| | Builder | Reviewer |
|---|---|---|
| Median tokens | 0.71M (the old baseline was 1.78M) | 0.16M |
| Median wall time | 3m 28s | 53s |
| Outcome | 9 of 9 first builds opened a PR | 10% send-back rate |

Average apples-to-apples score: 9.7/10. The misses came from the issues, not the model. That's why the [[template|Agent-ready-Issue-Template]] is strict.

## Links
- [[Agent-ready issue template|Agent-ready-Issue-Template]]
- Repo copy: `.github/ISSUE_TEMPLATE/agent-ready.md`
- [[Sprint-Process]]
