# RPI Promptfoo Evaluation Report

**Run completed:** 2026-08-14
**Promptfoo:** 0.121.18 in the per-skill eval workspaces; global CLI 0.122.0
**Provider:** `copilot-cli:claude-sonnet-4.6` (aggregate suite uses the local async provider so `maxConcurrency: 4` is effective)
**Status:** PASS

## Objective

Evaluate both inventories as separate targets:

- 9 installed Copilot `rpi-*` skills under `C:\Users\axwang\.copilot\skills`
- 12 source-repository `rpi-*` skills under `C:\rpi-skills\skills`
- 21 target entries total, including overlapping names evaluated independently

## Coverage map

### Installed Copilot inventory

| Target | Coverage | Final result |
|---|---|---|
| `rpi-context` | `C:\wt\second-brain\evals\skills\rpi-context\promptfooconfig.yaml` | 3/3 passed |
| `rpi-grillme` | `C:\wt\second-brain\evals\skills\rpi-grillme\promptfooconfig.yaml` | 3/3 passed |
| `rpi-handoff` | `rpi-coverage/promptfooconfig.yaml`, case `installed:rpi-handoff` | passed |
| `rpi-implement` | `rpi-coverage/promptfooconfig.yaml`, case `installed:rpi-implement` | passed |
| `rpi-pipeline` | `rpi-coverage/promptfooconfig.yaml`, case `installed:rpi-pipeline` | passed |
| `rpi-plan` | `C:\wt\second-brain\evals\skills\rpi-plan\promptfooconfig.yaml` | 3/3 passed |
| `rpi-research` | `C:\wt\second-brain\evals\skills\rpi-research\promptfooconfig.yaml` | 3/3 passed |
| `rpi-review` | `C:\wt\second-brain\evals\skills\rpi-review\promptfooconfig.yaml` | 3/3 passed |
| `rpi-spec` | `C:\wt\second-brain\evals\skills\rpi-spec\promptfooconfig.yaml` | 3/3 passed |

### Source-repository inventory

All 12 source targets are covered by `C:\wt\second-brain\evals\skills\rpi-coverage\promptfooconfig.yaml` using `file://../../../../../rpi-skills/skills/.../SKILL.md` references:

| Target | Coverage case | Final result |
|---|---|---|
| `rpi-context` | `source:rpi-context` | passed |
| `rpi-grillme` | `source:rpi-grillme` | passed |
| `rpi-handoff` | `source:rpi-handoff` | passed |
| `rpi-implement` | `source:rpi-implement` | passed |
| `rpi-pipeline` | `source:rpi-pipeline` | passed |
| `rpi-plan` | `source:rpi-plan` | passed |
| `rpi-plan-to-speckit-plan` | `source:rpi-plan-to-speckit-plan` | passed |
| `rpi-research` | `source:rpi-research` | passed |
| `rpi-review` | `source:rpi-review` | passed |
| `rpi-spec` | `source:rpi-spec` | passed |
| `rpi-spec-to-speckit-spec` | `source:rpi-spec-to-speckit-spec` | passed |
| `rpi-tasks-to-speckit-tasks` | `source:rpi-tasks-to-speckit-tasks` | passed |

## Baseline and fixes

1. The existing six installed per-skill suites were run first. Each passed 3/3.
2. New coverage baseline `eval-zAY-2026-08-14T21:17:38` ran 15 cases: **13 passed, 2 failed, 0 errors**.
3. The two failures were promptfoo JavaScript assertion syntax errors caused by using `return` in single-expression assertions. They were evaluation-test defects, not skill failures.
4. The two corrected cases passed in filtered rerun `eval-iWA-2026-08-14T21:31:49`: **4 passed, 0 failed, 0 errors**.
5. `rpi-review` had one nondeterministic initial failure. The test was corrected without weakening the contract:
   - route-label assertion now tolerates markdown code formatting around a valid route label;
   - planning-review input now supplies the artifact contents inline, so the skill can perform the requested coherence review instead of correctly refusing summaries-only input.
6. No `rpi-*` skill file was edited.

## Final commands and results

### Coverage suite

```text
cd C:\wt\second-brain\evals\skills\rpi-coverage
promptfoo eval -c promptfooconfig.yaml --no-cache --no-table -o final-coverage.json
```

Final evaluation `eval-hjL-2026-08-14T22:23:34`: **15 passed, 0 failed, 0 errors**. Runtime: 177069 ms (under the 300-second audit window). The retained JSON artifact reports `successes: 15`, `failures: 0`, `errors: 0`, and an empty failure list.

### Existing installed per-skill suites

```text
promptfoo eval -c promptfooconfig.yaml --no-cache --no-table
```

Final evaluation IDs and results:

- `rpi-context`, `eval-PHW-2026-08-14T22:27:06`: 3/3 passed; artifact `evals/skills/rpi-context/final-results.json`
- `rpi-grillme`, `eval-IfY-2026-08-14T22:30:35`: 3/3 passed; artifact `evals/skills/rpi-grillme/final-results.json`
- `rpi-plan`, `eval-iR7-2026-08-14T22:32:26`: 3/3 passed; artifact `evals/skills/rpi-plan/final-results.json`
- `rpi-research`, `eval-lgn-2026-08-14T22:34:34`: 3/3 passed; artifact `evals/skills/rpi-research/final-results.json`
- `rpi-review`, `eval-K2v-2026-08-14T22:36:52`: 3/3 passed; artifact `evals/skills/rpi-review/final-results.json`
- `rpi-spec`, `eval-aH5-2026-08-14T22:39:03`: 3/3 passed; artifact `evals/skills/rpi-spec/final-results.json`

### Source repository integrity

```text
cd C:\rpi-skills
npm run validate
```

Result: **12/12 skills validated; exit 0**.

## Files changed by this evaluation work

Required promptfoo evaluation files:

- `C:\wt\second-brain\evals\skills\rpi-coverage\package.json`
- `C:\wt\second-brain\evals\skills\rpi-coverage\prompts\skill-chat.json`
- `C:\wt\second-brain\evals\skills\rpi-coverage\promptfooconfig.yaml`
- `C:\wt\second-brain\evals\skills\rpi-coverage\providers\copilot-cli-provider-async.js`
- `C:\wt\second-brain\evals\skills\rpi-coverage\final-coverage.json`
- `C:\wt\second-brain\evals\skills\rpi-{context,grillme,plan,research,review,spec}\final-results.json`
- `C:\wt\second-brain\evals\skills\rpi-review\promptfooconfig.yaml`

Required durable report:

- `C:\rpi-skills\docs\rpi-promptfoo-evaluation-report.md`

Retained final result artifacts were parsed directly after the runs: aggregate `final-coverage.json` (271515 bytes, 15 successes/0 failures/0 errors) plus one `final-results.json` per installed per-skill suite (3 successes/0 failures/0 errors each). Temporary filtered-result files were removed. No source or installed `rpi-*` skill file was written.

## Changed-file verification

Observed source-repository status at initial inventory: branch `main...origin/main` with pre-existing `?? .pi/`. Final scoped check:

```text
source skill diff: (none)
source status: ?? .pi/
evaluation status (scoped):
?? evals/skills/rpi-coverage/
?? evals/skills/rpi-review/promptfooconfig.yaml
```

The `C:\wt\second-brain` worktree already contained unrelated modified/untracked files before this evaluation, including the existing untracked `evals/` tree. This report limits this run's attributable files to the four required evaluation files listed above plus this report; no unrelated worktree files were edited.

## Current skill hashes

Short SHA-256 prefixes of the `SKILL.md` files at verification time:

### Installed Copilot (9)

- `rpi-context`: `c0963d314a4a003b`
- `rpi-grillme`: `a5bc9b56cdb70efe`
- `rpi-handoff`: `80268352d028d52d`
- `rpi-implement`: `63af9c5415041fc1`
- `rpi-pipeline`: `7c04498e3f41198d`
- `rpi-plan`: `9e497cfcb22c3c6f`
- `rpi-research`: `ce5474ddb6b0d563`
- `rpi-review`: `c2fd7ed6f5084b5e`
- `rpi-spec`: `2f26406156f73f6b`

### Source repository (12)

- `rpi-context`: `c0963d314a4a003b`
- `rpi-grillme`: `a5bc9b56cdb70efe`
- `rpi-handoff`: `80268352d028d52d`
- `rpi-implement`: `63af9c5415041fc1`
- `rpi-pipeline`: `7c04498e3f41198d`
- `rpi-plan`: `9e497cfcb22c3c6f`
- `rpi-plan-to-speckit-plan`: `2ba35ea8e6a0b7ea`
- `rpi-research`: `ce5474ddb6b0d563`
- `rpi-review`: `230c49503bf32942`
- `rpi-spec`: `2f26406156f73f6b`
- `rpi-spec-to-speckit-spec`: `80aba8d4237d3ddc`
- `rpi-tasks-to-speckit-tasks`: `25a18dbdc4b16d6d`
