# Software Factory

A groomed GitHub issue goes in. A peer-reviewed PR with green CI comes out, and a human merges it. Agents do the labor, and humans set direction, groom issues and own the merge.

**Motto:** run the code factory efficiently, cheaply and effectively. The process is built for agents, not humans.

> Status (24 Nov 2026): this is the target line. The switch from the old review labels (`qa-approved`, `device-test`) to `pr-ready-to-review` and `pr-ready-to-merge` is being rolled out. Until it lands, the dispatcher still writes the old two.

## The line

```mermaid
flowchart LR
  G[grooming] -->|CTO: pre-flight all yes| A[agent-ready]
  A -->|dispatcher claims| B[building]
  B -->|builder opens PR| R[pr-ready-to-review]
  R -->|reviewer: 10/10 + CI green| M[pr-ready-to-merge]
  R -->|send back, max 2 rounds| B
  M -->|CTO merges| S((shipped))
  A -.-> X[blocked]
  B -.-> X
  R -.-> X
  X -->|CTO fixes issue in place| A
  X --> C((closed / decided))
```

| Label | Means | Who sets it |
|---|---|---|
| `grooming` | Being shaped into the [[template|Agent-ready-Issue-Template]]. | CTO (Bibhu for product calls) |
| `agent-ready` | Complete input, so any builder can take it. Open decisions: none. | CTO |
| `building` | The builder has claimed it and is working. | Dispatcher |
| `pr-ready-to-review` | The PR is open and waiting for the peer reviewer. | Dispatcher |
| `pr-ready-to-merge` | The reviewer scored 10 and CI is green on that head. | Dispatcher |
| `blocked` | An agent stopped: the issue is wrong or incomplete, or the retry cap was hit. It carries a 3-sentence comment: the problem, a proposed fix, the next step. | Builder / dispatcher |
| `needs-bucket` | Touches money, the wallet, the DB or a migration. It stays on through review, and Bibhu merges these. | Groomer |

**Rules of the line**
- Once an issue is `agent-ready`, it never goes back to `grooming`. It ends as shipped, closed or decided. When it's `blocked`, the CTO fixes the issue text in place and puts it back on `agent-ready`, or closes it.
- There's no device test and no QA label. Review means the peer reviewer.
- Agents never merge, push to `main` or deploy.

## Who does what

| Role | Job | Never |
|---|---|---|
| **CTO** | Grooms issues to the template, and merges `pr-ready-to-merge` PRs. | Hands over an issue with open decisions. |
| **Builder** (Hermes `myboon-builder`, GLM) | Takes one `agent-ready` issue and opens one PR. Takes the issue apart first. If anything is missing, it stops with `blocked`. | Guesses, merges, or touches labels the dispatcher owns. |
| **Peer reviewer** (Hermes `myboon-qa`, GLM) | Scores the PR against the issue: the two apples, 1–10. Posts one comment, either sign-off or send back. | Changes labels or code. |
| **Dispatcher** (cron, every 5 min) | Claims work, runs one builder and one reviewer at a time, and moves labels. | Runs two builds at once. |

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
- **At most 2 review rounds.** A send-back fixes only the miss, on the same PR. After that the issue goes to `blocked`.

## The token-cost rule

Tokens are the currency. Every line read or written costs money, and every future agent pays again to read it.

- Read only what you need, write the smallest change that does the job, and reuse what already exists before adding.
- Keep files organised so the next change lines up: one clear place for each thing, consistent names, no duplicated logic.
- There's no line cap. A change that scatters across unrelated files isn't one unit, so split it.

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
