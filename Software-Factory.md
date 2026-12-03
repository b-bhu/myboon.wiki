# Software Factory

A groomed GitHub issue goes in. A peer-reviewed PR with green CI comes out, and the dispatcher squash-merges it once every gate is green. Agents do the labor. Humans set direction and groom issues. `do-not-merge` remains a hold for spikes and drafts. There is no human merge gate.

**Motto:** run the code factory efficiently, cheaply and effectively. The process is built for agents, not humans.

This wiki page is the only SDLC source of truth. The label is the only agent handoff; workers do not chat between stages. If a builder SOUL, reviewer SOUL or `AGENTS.md` disagrees with this page, this page wins. Those files will later each get one line that says so. Do not add an SDLC skill to the repo, and do not write new SDLC text in `docs/team/`; leave that folder and migrate it slowly.

## The line

```mermaid
flowchart LR
  G[grooming] -->|CTO: pre-flight all yes| A[agent-ready]
  A -->|dispatcher claims| B[building]
  B -->|builder opens PR| R[pr-ready-to-review]
  R -->|both passes 10/10 + CI green| M[pr-ready-to-merge]
  R -->|send back: builder fixes same PR, max 2 rounds| R
  M -->|dispatcher: all gates green| S((merged to main))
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
| `pr-ready-to-review` | The PR is open and waiting for the peer reviewer (both passes). | Dispatcher |
| `pr-ready-to-merge` | Both reviewer passes scored 10 and CI is green on that head; queued for gated auto-merge. | Dispatcher |
| `blocked` | An agent stopped: the issue is wrong or incomplete, or the retry cap was hit. It carries a 3-sentence comment: the problem, a proposed fix, the next step. The issue keeps `agent-ready`; the dispatcher skips it until `blocked` comes off. | Builder / dispatcher |
| `do-not-merge` | Hold for spikes and drafts. Auto-merge skips it. | Human / CTO |

The `needs-bucket` label still exists on GitHub so nothing breaks. Stop using it. The CTO does not add it at grooming. When review rounds run out, the issue gets `blocked` only. Auto-merge no longer skips it.

**Rules of the line**
- Once an issue is `agent-ready`, it never goes back to `grooming`. It ends as merged to `main`, closed or decided. When it's `blocked`, the CTO fixes the issue text in place and removes `blocked` (it's still `agent-ready`), splits it, or closes it.
- There's no device test and no QA label. Review means the peer reviewer: two passes, one worker profile. The second agent is a peer reviewer, not QA.
- Only the dispatcher script auto-merges `pr-ready-to-merge` PRs (under strict gates); builder/reviewer agents never merge, push to `main` or deploy. Auto-merge lands code on `main` only. It does not put a build on a phone.

## Who does what

| Role | Job | Never |
|---|---|---|
| **CTO** | Grooms issues to the template, writes `Depends on #N` lines, and handles `blocked` issues. | Hands over an issue with open decisions. |
| **Builder** (Hermes `myboon-builder`, GLM) | Takes one `agent-ready` issue and opens one PR. Takes the issue apart first. If anything is missing, it stops with `blocked`. | Guesses, merges, or touches labels the dispatcher owns. |
| **Peer reviewer** (Hermes `myboon-qa`, GLM) | Two fresh sessions on the same commit, same `pr-ready-to-review` stage. Pass A (Contract): issue plus mock versus the diff, 1–10. Pass B (Trace): each user action through the code, and whether that path can actually run. Both must be 10/10 to sign off. | Changes labels or code. No test reruns and no device. |
| **Dispatcher** (cron, every 5 min) | Claims work (oldest-first, respecting `Depends on #N`), runs one builder and one reviewer side by side, keeps going while work waits, moves labels, and squash-merges gated `pr-ready-to-merge` PRs. | Runs two builds at once or merges without every gate green. |

## Two passes: how a PR is scored

```mermaid
flowchart LR
  C[Same commit] --> PA[Pass A: Contract<br/>issue + mock vs diff, 1-10]
  C --> PB[Pass B: Trace<br/>each user action through the code]
  PA --> G{Both 10/10?}
  PB --> G
  G -->|yes, CI green| OK[sign-off → pr-ready-to-merge]
  G -->|no| SB[send back: the miss only]
```

Two fresh GLM sessions, same commit, same `pr-ready-to-review` stage. No new label and no new worker: one profile (`myboon-qa`), two sessions. This costs a bit more than a diff-only review, because Pass B has to follow the call path.

**Pass A: Contract** (the two apples)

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
```

- Apple 1 is the issue, plus the discussion and the mock frame for UI, or the issue spec for backend. Apple 2 is the code.
- **Mock = look, issue = behavior contract.** If the mock and the issue disagree, the reviewer follows the frame for the look and the issue for behavior and names, and says which it followed.
- Anything visible in the frame that isn't in the issue gets named as a leftover with a follow-up. It isn't shipped silently and it isn't dropped silently.

**Pass B: Trace**
- For each user action in the acceptance list (tap this, type this amount, claim fails, and so on), follow the code from the handler through the functions it calls.
- Then write one line: what the user would see, and whether that path can actually run. Look for a dead prop, a missing refresh, success shown on failure, and so on.
- The reviewer may read the call path beyond the diff hunks for this pass. It still must not wander the whole repo.

**Sign-off and rounds**
- **10 = no blocker.** Sign-off happens only when both passes are 10/10 on the exact head SHA. Each pass posts its own comment, marked Pass A (Contract) or Pass B (Trace), either `myboon-qa: SIGN-OFF` or `myboon-qa: SEND BACK`. No screenshots are needed. No test reruns and no device.
- **At most 2 review rounds.** A send-back fixes only the miss, on the same PR. After that the issue gets `blocked` only.

## The token-cost rule

Tokens are the currency. Every line read or written costs money, and every future agent pays again to read it.

- Read only what you need, write the smallest change that does the job, and reuse what already exists before adding.
- Keep files organised so the next change lines up: one clear place for each thing, consistent names, no duplicated logic.
- There's no line cap. A change that scatters across unrelated files isn't one unit, so split it.

## Auto-merge, conflicts, and `Depends on #N`

- **Gated auto-merge (every 5 min):** For each open `pr-ready-to-merge` PR, the dispatcher squash-merges (`--squash --delete-branch`) only if all hold: branch starts with `agent/`, neither the PR nor linked issue carries `do-not-merge` or `blocked`, both Pass A and Pass B have a `myboon-qa: SIGN-OFF` at `10/10` for the exact head SHA, all CI checks are finished and green, and GitHub reports `MERGEABLE` + `CLEAN`. Auto-merge does not skip `needs-bucket`. If a new commit pushed after sign-off leaves the head without both SIGN-OFFs, the dispatcher resets the PR to `pr-ready-to-review` for re-review.
- **Auto-merge lands code on `main` only.** It does not put a build on a phone. Someone still has to ship `main` into a build the way they do today.
- **Merge conflicts:** If a `pr-ready-to-merge` PR is `CONFLICTING` (or the merge fails due to a conflict), the dispatcher drops `pr-ready-to-merge`, adds `pr-ready-to-review`, and posts a `myboon-qa: SEND BACK` comment telling the builder to rebase on `origin/main`, resolve, and re-run checks. This counts toward the max-2 review rounds (`blocked` only if exhausted).
- **Dependencies (`Depends on #N`):** In the issue body (e.g. under `## Dependencies`), write `Depends on #906, #803`. The dispatcher skips any `agent-ready` candidate while any referenced `#N` is still `OPEN`, and picks it up automatically on the first tick after `#N` closes.

## How the line runs (since 1 Dec 2026)

```mermaid
flowchart LR
  T[Cron fires, every 5 min] --> B[Builder leg]
  T --> Q[Reviewer leg]
  B -->|run done, more work waiting| B
  Q -->|run done, more work waiting| Q
  B --> F[One fixed folder: ~/work/myboon-builder]
  B --> C1[Memory cap 4 GB]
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

## Not live yet

These are next factory changes. They are not how the line works today.

- **File list at claim.** When the dispatcher claims an issue, it lists the files the issue names, with line counts. If a file is huge or the list is vague, it adds `blocked` and does not start. Reason: messy or huge files cost 22–35% more tokens per review loop (CodeHealth study, digest 3 Dec 2026). Size the unit before starting. No fixed file-count or line-count cap is set here.
- **Checks for repeated SEND BACKs.** Turn repeated SEND BACKs into a check the builder hits before review. That's cheaper than burning a review round. Our own data: every conflict send-back was the `test:wallet` line in `package.json`. Also add a CI check that PRs must not delete or weaken tests.
- **Shared-file conflicts.** Serial PRs that share files conflict once the earlier ones merge, and today that conflict costs a review round. On 3 Dec 2026, PRs #1019, #1020, #1021 and #1022 merged, then #1024 conflicted and was sent back. The builder merged `main` (the only conflict was the `package.json` `test:wallet` line). The reviewer (`myboon-qa`) signed off 10/10 at 7:46 PM IST. A possible later fix, not done: a conflict-only rebase should not consume a review round.

## Links
- [[Agent-ready issue template|Agent-ready-Issue-Template]]
- Repo copy: `.github/ISSUE_TEMPLATE/agent-ready.md` (a convenience copy; this wiki wins if they disagree. Updating the repo form is a later small PR.)
- [[Sprint-Process]] (the old human sprint process, not the factory line)
