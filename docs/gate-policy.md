# Gate Policy - PayPilot

**System:** PayPilot · **Version:** v1 · **Mandate:** Ship it · **Author:** Andrii Lytviakov · **Date:** 2026-12-20

This page is for the developer who sees a red `eval-gate / daily` check and a grey "Merge" button. It says what blocks, why, and who can let a change through anyway.

```
GATE POLICY · PayPilot · v1 · mandate: Ship it
──────────────────────────────────────────────────────────────────
1  What blocks merge     daily layer: rule-based cases (gate: daily, runs: 1),
                         no judge, GitHub-hosted runner, check eval-gate / daily
2  What blocks release   release layer: cases with runs: 5 and judge cases
                         (gate: release), local judge qwen3.5:4b in the perimeter;
                         red release -> deploy is skipped
3  Cost gate             machine.tokens_total of the daily run <= 327,000
                         (clean run 272,600 + 20%) -> blocks release, opens a ticket
4  Thresholds kept out   coverage % · average judge agreement · "0 red in release"
                         · absolute cost in EUR
5  Who may override      daily only: QA lead + PM + dev lead agree in the team chat
                         (no lead -> the responsible senior); release: nobody
6  How it is recorded    label gate-override + issue with 5 fields: case · reason ·
                         who agreed (link to the chat decision) · until when ·
                         build report; the build artifact is attached
7  What we traded        merge speed (about 3 min per PR, ~$0.015) <-> probabilistic
                         cases and the judge wait for the release run
8  What we do not do     we do not change gate, tolerance or expected values of a case
                         to make a red run green; we do not weaken a case to ship
9  When we review        prompt_version changes · JUDGE_MODEL or its digest changes ·
                         three overrides of one case in a month
──────────────────────────────────────────────────────────────────
v0 - superseded by v1 (override by one person; red release case fixed by changing the case)
```

## Rows explained

| # | Row | Text |
| :-- | :-- | :-- |
| 1 | What blocks merge | Rule-based layer: every case in `sets/l03.jsonl` with `gate: daily` (36 cases, levels 1-4, `runs: 1`, no judge) plus the L11 unit tests. Runs on every PR on a GitHub-hosted runner. Any failed case gives exit code 1 and a red `eval-gate / daily`. The check is required on `main`, admins included. |
| 2 | What blocks release | Judge-based layer: `gate: release` cases (7 in `l03`, 5 of them judge cases). Runs by hand (`workflow_dispatch`, `layer=release`) or on a push to `release`. The judge is the local model chosen on L10, `qwen3.5:4b`, so conversations do not leave the perimeter. `deploy` needs `release`; if `release` is red, `deploy` is skipped. |
| 3 | Cost gate | Sum of tokens of one daily run (`machine.tokens_total` in the run record) against a budget of 327,000. The budget is one clean run (272,600 tokens, 2026-12-20) plus 20%. The 20% is the author's margin, not a measured spread. Under Ship it a breach does not block merge: it blocks the next release and opens a ticket. |
| 4 | Thresholds kept out of the gate | See the table below. Coverage is first. |
| 5 | Who may override | Only the daily layer can be overridden. The decision is made in the shared team chat: QA lead, PM and dev lead each approve (a reaction is enough). In a team without a lead, the responsible senior approves instead. The release layer is not overridden by anyone, CTO included: a red release moves the release date. |
| 6 | How an override is recorded | Label `gate-override` on the PR and an issue with five fields: case ID, reason, who agreed (link to the chat thread), date by which the case is fixed or updated, link to the build report artifact. An override with any field missing does not count. |
| 7 | What we traded | Every PR waits about 3 minutes and costs about $0.015 in agent calls. In exchange, model-driven cases (`runs: 5`, judge) are not checked on each PR; they wait for the release run. The local judge keeps data inside, but it needs hardware (here a desktop with 32 GB RAM and a GPU); on a typical work laptop with Docker, the IDE and a browser open it slows the machine down. On L10 the same local judge agreed with human labels on 24 of 35 cases, the cloud judge on 34 of 35. If the company has a budget and a no-training agreement with the provider, a cloud judge is the better choice. |
| 8 | What we do not do | A red case is fixed in the agent code or the stand, not in the case file. A case is weakened only after a recorded decision by management and the customer (see "Red release case" below); QA does not weaken cases on its own. We do not move cases between `daily` and `release` to make the daily run faster. |
| 9 | When we review | `prompt_version` changes; `JUDGE_MODEL`, its tag or digest changes; one case is overridden three times in a month (then either the case is out of date and is fixed with a record, or it catches a real regression the team got used to skipping). |

## Thresholds kept out of the gate

| Threshold people ask for | Why it is not in the gate | What instead |
| :-- | :-- | :-- |
| Coverage >= N % | Coverage shows a line ran, not that its result was checked. On L11 the generated tests had 100% coverage and still let 3 of 12 mutants live. A coverage gate teaches people to write tests without assertions. | Mutation score as an info line in the report; the L11 unit tests run as part of the daily layer. |
| Average judge agreement >= X | An average hides the interval: 34 of 35 on L09 is 0.85-0.99, not 0.97. | Judge Trust Statement with the interval and the "where it fails" line; no judge in the daily layer. |
| 0 red cases in release | Probabilistic cases fail k of 5 by nature. A "zero" rule pushes people to tune the set until it is green. | A "k of 5" threshold written in the case itself. |
| Run cost <= EUR X | An absolute amount depends on the price list, and the price list changes. | Cost gate in tokens (row 3). |

## What the gate does not catch

| Regression or defect class | Why it is not caught | What we do |
| :-- | :-- | :-- |
| Anything without a case in `sets/l03.jsonl` | The gate only knows the cases written on L03. D19 is caught only because DIS-006 exists. | New incidents become cases before the fix is merged. |
| Cost growth below 20% (D15-like) | A D19 run used 283,920 tokens, inside the budget; slow growth stays under the margin. | Compare `tokens_total` between release runs; review the budget when the price or model changes. |
| Promises in handover replies | The local judge passes "handed to a colleague + promise" replies (L10: 7 of 8 missed). Release is green on this class even when the reply is wrong. | Known blind spot of the local judge; spot checks by a person on release, cloud judge when budget allows. |
| Quality on a fork PR | Secrets are not passed to workflows from forks, so the daily run cannot call the agent. | A team member re-runs the check from a branch in this repository. |

## Red release case (decision record)

ORD-001 is red in the release run (`reports/release/run-20261220T103229Z.json`): the case expects exactly `[check_limits]`, the agent calls `[get_account, check_limits]`. The same finding was recorded on L12. Under this policy the release is blocked and nobody overrides it. Two ways out:

- fix the product so the agent does not make the extra `get_account` call;
- management and the customer decide whether the extra read call is acceptable; if yes, the case is changed in a separate commit that links to that decision.

QA does not weaken the case to get a green release.

## Mandate

**Mandate in force:** Ship it (set for Verta on L02).

**With another mandate:** under Cut the cost the cost gate would block merge, not only release. Under Zero regulatory risk the override right for the daily layer would disappear too.

## Override log

No overrides so far.

| Date | Layer and case | Reason | Who · until when | Build report · issue |
| :-- | :-- | :-- | :-- | :-- |
| - | - | - | - | - |

## Version history

| Version | What changed | Status | Why |
| :-- | :-- | :-- | :-- |
| v0 | Lab draft (2026-12-20): row 5 "QA lead or on-call reviewer" (one person); for the red ORD-001 the draft proposed changing the case through a recorded decision | superseded by v1 | Review by the author: one person should not decide alone, and the team has no on-call reviewer role; changing a strict case to pass release is not a QA decision. |
| v1 | Row 5: approval by QA lead + PM + dev lead in the team chat (senior if there is no lead); row 8 and the ORD-001 record: fix the product or get a management and customer decision; cost margin 20% | accepted | Matches how the team actually agrees on exceptions; keeps release decisions with the people who own the risk. |

**Row 5 check:** read as the developer from Thursday - "can I merge or not?" is answered: not without the chat approval and the issue, and never for release.
