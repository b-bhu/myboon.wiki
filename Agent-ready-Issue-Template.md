# Agent-ready issue template

The issue is the factory's whole input. The builder builds exactly what it says. The peer reviewer runs two passes on the same commit (Pass A: contract, Pass B: trace) and signs off only when both are 10/10. Anything the issue doesn't say won't get built or checked.

Use this for every issue that will be labelled `agent-ready`. How the line works is on [[Software Factory|Software-Factory]].

## The five rules

| Rule | Why (what went wrong without it) |
|---|---|
| **Say each number once.** Every size, name and copy string appears in one place only. | #881 gave 14px top padding in one section and "safe-area only" in another. The PR could match only one of them. |
| **Mock = look, issue = behavior contract.** UI issues link the mock file pinned to a commit, plus the exact frame. | #876 shipped a loading bar at the wrong width. The reviewer never opened the mock. |
| **List what's left.** Every other difference in the same frame goes under *Not in this unit*, with a follow-up issue. | #802 shipped clean, but four visible gaps in its frame had no issue, so they would never ship. |
| **Line hints aren't the spec.** File and line numbers help, but the builder and reviewer still open the frame. | Builders skipped the mock whenever the issue pinned exact lines (#802, #862, #863). |
| **One coherent change, no line cap.** If the change scatters across unrelated areas, split it. | Oversized #797 burned the turn cap twice with no PR. |

## Lifecycle of an issue

```mermaid
flowchart LR
  G[grooming<br/>CTO fills template] -->|pre-flight all yes<br/>open decisions: none| A[agent-ready]
  A --> B[building]
  B --> R[pr-ready-to-review]
  R --> M[pr-ready-to-merge]
  M -->|gated auto-merge| D((merged to main))
  A -.-> X[blocked]
  B -.-> X
  R -.-> X
  X -->|CTO fixes the issue in place| A
  X -->|or| C((closed / decided))
```

Once an issue is `agent-ready`, it never goes back to `grooming`. If it turns out wrong, it goes to `blocked` and the CTO fixes it in place. Gated auto-merge lands the PR on `main`. It does not put a build on a phone.

## Template

Copy everything inside the block into a new issue. Every section is required, but one line is enough.

```markdown
<!-- This issue is the factory's whole input. The builder builds exactly what is written here.
     The peer reviewer runs two passes on the same commit (Pass A: contract, Pass B: trace)
     and signs off only when both are 10/10.
     Anything not written here will not be built or checked. Nothing may rely on chat history.
     Every section is required; one line is fine. State every number, size, name and copy string ONCE. -->

## Goal
<!-- One sentence: what is different when this merges. Add "Part of #n" if it belongs to an epic. -->

**Kind:** <!-- UI | Backend | Both -->

## Current behavior
<!-- What happens today, with real paths and symbols. Bug: steps, input, expected, actual. -->

## Desired behavior

### Behavior contract
<!-- The issue owns behavior: the rule to implement, every state (loading, empty, error, stale, retry), exact copy text, what taps/calls do. -->

### Look (UI only, else "n/a")
<!-- Mock = look. Issue = behavior contract.
     Mock: commit-pinned link to the file (add ?proto if it is a prototype), plus the exact frame: "group > frame".
     Elements in this unit: list them by what they are on screen.
     Do not restate a size unless it equals the frame. If you must give a number, check it against the frame first.
     File and line hints are hints. The builder and reviewer still open the frame. -->

### Spec (Backend only, else "n/a")
<!-- Function or endpoint signature. Inputs and outputs with types or shape. Schema or migration. Errors (code + message).
     Env, export and route names that must not be renamed: list them in one line. -->

## Scope
<!-- Files and areas touched (real paths; mark new files as "new"). Name any refactor the change forces.
     One coherent change. There is no line cap. If it scatters across unrelated areas, split it into two issues. -->

## Not in this unit
<!-- Everything nearby that this issue does NOT do, including every other difference visible in the same mock frame.
     One line each, with its follow-up written as "issue #n" (never "(#n)") or "no follow-up: reason". "none" only if nothing is left. -->

## Must preserve
<!-- Contracts that must not change: behavior, names (env, exports, routes, storage keys), other screens. -->

## Dependencies
- Before you start: <!-- #n must be merged, or "none" -->
- Shares files with: <!-- #n (rebase if it merged first), or "none" -->
- Unblocks: <!-- #n, or "none" -->

## Acceptance checklist
<!-- The reviewer scores against this list. Pass A checks each item against the diff, the tests or the mock frame.
     Pass B traces each user-action item through the code, so name the user action (tap, type, error).
     Given/when/then is fine, as long as the answer is yes or no. Cover the states named in the behavior contract. -->
- [ ] 

## Tests
<!-- Tests to add or extend (names and paths) and the command that runs them. Or "none: <reason>" (for example, style only).
     CI is the gate. No device test. -->

## Open decisions
<!-- Must be "none" before agent-ready. Anything else keeps the issue in grooming. -->
none

## Pre-flight (groomer, before adding agent-ready)
- [ ] Every number, size, name and copy string appears once, and no two sections (or the issue and the mock) disagree.
- [ ] UI: the mock link opens from a fresh checkout and names the exact frame.
- [ ] UI: every visible difference in that frame is either in Desired behavior or in Not in this unit.
- [ ] UI: every value written in this issue matches the frame.
- [ ] Backend: inputs, outputs, errors and preserved names are written.
- [ ] One coherent change, and Scope lists real paths.
- [ ] Every acceptance item is a yes/no that names the user action (tap, type, error) where there is one.
- [ ] Open decisions: none.
```

## Writing issue numbers (`#N`)

The dispatcher reads `#N` in issue and PR text to decide what is linked, what has shipped and what can start. Some forms make it think an issue has already landed, so it skips that issue (#1048 sat unpicked on Dec 5, 2026 because PR #1052 listed `(#1048)` under *Not in this unit*).

| You mean | Write | Where |
|---|---|---|
| This PR finishes the issue | `Closes #N` | PR body, once, for its own issue only |
| Must merge before this one starts | `Depends on #N` | Issue, under `## Dependencies` |
| Belongs to an epic | `Part of #N` | Issue Goal |
| Any other mention (leftovers, related work, history) | `issue #N` | Anywhere |

Never write `(#N)` in parentheses, and never put another issue's `#N` in a PR title. Both can read as "this PR shipped #N". Branches stay `agent/<slug>-N`, with N being the issue the PR closes.

## Section notes

| Section | What a good one looks like |
|---|---|
| Goal | One sentence about the result, not the work. "Part of #714" if it sits in an epic. |
| Kind | Picks which of *Look* and *Spec* has to be filled in. The other one says "n/a". |
| Current behavior | Real paths and symbols, so the builder starts reading in the right place. |
| Behavior contract | Every state, plus exact copy. This is what the reviewer scores behavior against. |
| Look | A commit-pinned mock link plus "group > frame". Only write a number if it equals the frame. |
| Spec | Signature, input and output shapes, errors, plus names that must not be renamed (#833 nearly swapped two Jupiter env names). |
| Scope | Real paths, with new files marked "new". If you can't name the files, the issue isn't ready. |
| Not in this unit | Leftovers in the same frame, each with an issue number. It stops silent scope creep and silent drops. |
| Must preserve | Contracts other code depends on. |
| Dependencies | What has to merge first, and sibling issues that touch the same file. |
| Acceptance checklist | Yes/no items that can be checked from the diff, the tests or the frame. Name the user action (tap, type, error), because Pass B traces each item through the code. The reviewer's 1–10 scores come from this list. |
| Tests | Exact tests and the command. CI is the gate. No device test. |
| Open decisions | Has to say "none" before `agent-ready`. |
| Pre-flight | The groomer ticks every box before adding `agent-ready`. If one box is unticked, the issue stays in grooming. |

## Where this lives

- Wiki (this page): the SDLC source of truth, with the reasons behind each rule. If this page and the repo form disagree, this page wins.
- Repo: `.github/ISSUE_TEMPLATE/agent-ready.md` is a convenience copy GitHub offers when you open a new issue. Updating that form is a later small PR.
