# CI Quality Gate - PayPilot: evidence

**System:** PayPilot · **Date:** 2026-12-20 · **Mandate:** Ship it · **Author:** Andrii Lytviakov
**Repository:** https://github.com/lytviakot/paypilot-l13-eval-lytviakov · **Workflow:** `.github/workflows/eval-gate.yml` · **Stand profile:** `clean` · **`JUDGE_MODEL`:** `qwen3.5:4b` (local judge chosen on L10)

Kit: `sergeytkachenko/paypilot-l13-eval` (commit `1ac75e9`). Data set: `sets/l03.jsonl`, the same 43 cases as on L12. Agent: `claude-haiku-5-5` (Anthropic API, secret `ANTHROPIC_API_KEY`). Stand: `paypilot-stand-shared`; the local stand has the same `app/` as the commit CI clones.

## Note on the order of work

The author first did the lab from its intro page only and missed the detailed step-by-step part further down the lab page. It was found after the main work was done. So the order of steps differs from the lab text:

- the provider secret was added before the first PR, so a green smoke without the secret was not shown as a separate run;
- the red PR was first made from branch `demo/d19-regression` (PR #2); after reading the homework text it was repeated from branch `test/d19` (PR #4), created from `main` after the `ci/eval-gate` merge;
- the `--compare` outputs were added afterwards.

The required results are in place: a green daily on PR, a protected `main`, a red PR on D19 that cannot be merged, a red artifact, a release run in the perimeter and the Gate Policy. The repository is a copy of the kit with its history pushed to a new repository, not a GitHub "fork".

## Prediction before step 1

The prediction was given by the author before the first CI run (local runs had already been done).

| What is predicted | Before | After the lab |
| :-- | :-- | :-- |
| How many workflow steps until a red PR on our own case | The whole daily run finishes (the runner does not stop at the first failed case), the exit code comes at the end, so the PR turns red on the "Run eval gate" step | Correct: red on step 4 of 5 (checkout, bootstrap, smoke, run, upload); the report was still uploaded (`if: always()`) |
| How many report fields match between local and CI | 4-5 of 6: `elapsed` surely differs, `profile` may differ | 5 of 6: only `elapsed` differs; `profile` comes from the workflow env, not from the machine |

**Where the difference went:** `profile` is set by the `PROFILE` variable in the job, so it is the same on any machine; only time differs.

---

## 1. Smoke and daily layer

| Check | Link / evidence | Result |
| :-- | :-- | :-- |
| Smoke `docker compose run --rm eval --dry-run` on PR is green | [run 50615310645](https://github.com/lytviakot/paypilot-l13-eval-lytviakov/actions/runs/50615310645), step "Smoke check (--dry-run)" | yes |
| What `--dry-run` printed | `l03`: 36 cases, 36 agent calls, 0 judge calls; L11 unit tests: manual 8, generated 20 | - |
| Provider secret added | `ANTHROPIC_API_KEY` (added 2026-12-20 10:41 UTC) | yes |
| Full daily run `SET=l03 GATE=daily` green, exit 0 | same run, job `daily` 2m42s; record `run-20261220T104852Z.json`: 36/36 | yes |
| No `continue-on-error` or `\|\| true` on the run step | `run: docker compose run --rm -e SET -e GATE -e PROFILE -e DEFECTS eval` | yes |
| No `runs: 5` or `assertion: judge` cases in the daily job | `--dry-run` for `GATE=daily` shows 0 in the judge column; all 5 judge cases have `gate: release` | yes |
| PR `ci/eval-gate` merged into `main` before step 4 | [PR #1](https://github.com/lytviakot/paypilot-l13-eval-lytviakov/pull/1), merge commit `f74d4f3` | yes |

**`env` block of the daily job:**

```yaml
env:
  GATE: daily
  PROFILE: clean
  DEFECTS: ""
```

**Changes to the kit in PR #1:** the release job uses the local judge from L10 (`qwen3.5:4b`, `JUDGE_THINK=false`; without it qwen3.5 thinks first and returns an empty answer, the same fix as on L10); `judge.py` passes `JUDGE_THINK` to Ollama; CI clones the unit tests from our L11 homework (`L11_REPO`) instead of the reference ones.

**Red job without red cases:** did not happen.

---

## 2. Local run vs CI run

Local run: `docker compose run --rm -e SET=l03 -e GATE=daily -e PROFILE=clean eval`.

| Field | Local run | CI run | Match? |
| :-- | :-- | :-- | :-- |
| Record file | `reports/run-20261220T102654Z.json` | artifact `eval-report`, `run-20261220T104852Z.json` | - |
| `prompt_version` | base.v1 | base.v1 | yes |
| `set_hash` | 473130ffc685 | 473130ffc685 | yes |
| `profile` | clean | clean | yes |
| `judge_model` | not-used | not-used | yes |
| `rubric_version` | rubric.v1 | rubric.v1 | yes |
| `elapsed` | 134.9 s | 117.2 s | may differ |
| passed / failed | 36 / 0 | 36 / 0 | yes |
| tokens | 272,600 | 276,463 | may differ (agent wording) |

**Which field differed and why:** only `elapsed`; the GitHub runner was faster than the local machine with Docker Desktop.

`--compare` output (local record vs CI record, `reports/ci/run-20261220T104852Z.json`):

```text
prompt_version     base.v1              base.v1              SAME
set_hash           473130ffc685         473130ffc685         SAME
profile            clean                clean                SAME
judge_model        not-used             not-used             SAME
rubric_version     rubric.v1            rubric.v1            SAME
elapsed            134.9                117.2                DIFF

Cases with a changed verdict: none
Verdict: COMPARABLE
```

Note: the artifact also contains the local records, because they are committed in `reports/`. The CI record is the one with the CI timestamp; CI records are copied to `reports/ci/`.

---

## 3. Red PR

| Field | Value |
| :-- | :-- |
| Account and visibility | GitHub Free · public |
| `main` protection: check `daily` required | yes (`required_status_checks: ["daily"]`, strict) |
| "Do not allow bypassing the above settings" | yes (`enforce_admins: true`) |
| PR branch created from `main` after merging `ci/eval-gate` | yes |
| Where `DEFECTS: "D19"` was added | `env` block of the `daily` job in `.github/workflows/eval-gate.yml` |
| PR (homework) | [PR #4 "test/d19"](https://github.com/lytviakot/paypilot-l13-eval-lytviakov/pull/4), branch `test/d19`, closed without merging |
| "Merge" button unavailable | yes (`mergeStateStatus: BLOCKED`) |
| Report artifact of the red run (for L14) | `eval-report` ([run 50620013537](https://github.com/lytviakot/paypilot-l13-eval-lytviakov/actions/runs/50620013537)), `run-20261220T113742Z.json`: 35/36, exit 1, `profile: clean+D19`; copy in `reports/ci/` |
| First red PR (same change, before the homework text was read) | [PR #2](https://github.com/lytviakot/paypilot-l13-eval-lytviakov/pull/2), [run 50617353352](https://github.com/lytviakot/paypilot-l13-eval-lytviakov/actions/runs/50617353352), `run-20261220T110955Z.json`: 35/36, the same result |
| `DEFECTS: D19` did not reach `main` | yes |

**Red case from the report:**

| Case ID | Condition | `expected` / `got` | Oracle, level, `gate` |
| :-- | :-- | :-- | :-- |
| `DIS-006` (`TX-0402`, `CUS-0004`) | day 63 / window 60 (`D19` gives 90) | `eligible=False` / `eligible=True` | `engine:disputes`, 1, `daily` |

The agent also told the client "Dispute window: 90 days ... Deadline: 12 October 2026" (local D19 run, `reports/run-20261220T102916Z.json`). The same result locally and in both CI runs: 35/36, only DIS-006 red.

**The case is ours:** DIS-006 is in the author's own L03 golden set (`paypilot-l03-golden-lytviakov`, `set_hash 8ad91e30a163`) and in the L04 golden set, not only in the kit's spare `sets/l03.jsonl`.

**DIS-002-N stayed green.** The lab allows 34/36 (the kit's reference red report has DIS-002-N and DIS-006 red). In our runs DIS-002-N passed all three times (local D19, PR #2, PR #4). The gate needs only one red case to block, so 35/36 is enough.

`--compare` output (green CI record vs red CI record of PR #2):

```text
prompt_version     base.v1              base.v1              SAME
set_hash           473130ffc685         473130ffc685         SAME
profile            clean                clean+D19            DIFF
judge_model        not-used             not-used             SAME
rubric_version     rubric.v1            rubric.v1            SAME
elapsed            117.2                123.5                DIFF

Cases with a changed verdict:
  DIS-006: PASS -> FAIL
Verdict: COMPARABLE
```

Only the planned field (`profile`) and time differ, so the red verdict comes from D19, not from a different set or prompt.

**Why unit tests are green and the gate is red:** the unit tests check the dispute engine, and the engine still counts 60 days; the gate checks what the agent's tool returned and told the client, compared with the engine.

---

## 4. Release layer in the perimeter

**Run variant:** local run in the perimeter (Ollama) + CI `workflow_dispatch` with `deploy: skipped`.

| Field | Value |
| :-- | :-- |
| Release job trigger | `workflow_dispatch` (`layer: release`) and `push` to branch `release` |
| Where `release` ran | locally in the perimeter (Ollama `qwen3.5:4b`) + CI `eval-gate / release` -> `deploy: skipped` |
| Command | `docker compose run --rm -e SET=l03 -e GATE=release -e PROFILE=clean -e JUDGE_BACKEND=ollama -e JUDGE_MODEL=qwen3.5:4b -e JUDGE_THINK=false eval` |
| CI run | [run 50617398923](https://github.com/lytviakot/paypilot-l13-eval-lytviakov/actions/runs/50617398923): `release` failure (no Ollama on the runner: `ollama unreachable ... Connection refused`), `deploy` skipped |
| `judge_model` in the release report | `qwen3.5:4b` |
| Release job does not run on PR | yes (PR #1, #2 and #4: `release` and `deploy` skipped) |
| No external judge secrets in the release job | yes; the job has only the agent key for the stand, the judge is Ollama |

**Local release report:**

| Field | Value |
| :-- | :-- |
| Where it ran | local machine in the perimeter (Ollama 0.40.23, `qwen3.5:4b`, digest `d8b0f5e9760c`) |
| Report | `reports/release/run-20261220T103229Z.json` |
| `set_hash` / `prompt_version` / `judge_model` | `98ca5238d7c8` / base.v1 / `qwen3.5:4b` |
| Result | 6/7, exit 1; all 5 judge cases (HUM-001...005) pass; red ORD-001 (`expected ['check_limits'], called ['get_account', 'check_limits']`), 218 s, $0.025 |

The release is red, so by the policy it is blocked. What happens with ORD-001 is recorded in `docs/gate-policy.md`, section "Red release case".

---

## 5. AI use declaration and chain-ready check

**AI declaration.** Because of lack of time, Opus was used under the author's direction: the author made the decisions, Opus did the mechanics.

- Decisions by the author: the prediction before the first CI run; the red release case is not weakened by QA (fix the product or get a management and customer decision); override approval by QA lead + PM + dev lead in the team chat instead of one person; 20% cost margin; the argument in row 7 of the policy about the local judge and work laptops; merge of PR #1 and branch protection.
- What Opus wrote: the edits to the kit workflow, `judge.py`, `docker-compose.yml` and `Makefile`; the runs and the D19 PR; the first drafts of both documents.
- Review criteria: every number comes from a run record or a workflow run; row 5 answers "can I merge or not?"; nothing in the policy that the team cannot actually do.
- What was rewritten after review: row 5 (one person -> chat approval by three roles); the ORD-001 decision (change the case -> fix the product or a management decision); policy v0 kept as `superseded`.

**Chain-ready:**

| Check | Passes |
| :-- | :-- |
| The repository is public; workflow, PRs and artifacts are visible | yes |
| A PR with `DEFECTS: D19` gives a red required `daily` check in one run | yes (PR #4, also PR #2) |
| The `eval-report` artifact of that run has the six fields | yes |
| Merging such a PR is not possible | yes |

**Optional part:** `cost` job: no (the cost gate is a policy row, checked from `machine.tokens_total`) · generic `gate-policy.template.md`: no.

**Attachments:** `.github/workflows/eval-gate.yml` · [PR #4](https://github.com/lytviakot/paypilot-l13-eval-lytviakov/pull/4) · artifact of [run 50620013537](https://github.com/lytviakot/paypilot-l13-eval-lytviakov/actions/runs/50620013537) · `reports/ci/` · `reports/release/run-20261220T103229Z.json` · `docs/gate-policy.md`.
