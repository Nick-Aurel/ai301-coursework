# Contribution: Add code coverage badge in README.md

Path: `beat-2-contribution/contribution-story.md`

This file is Assignment 5, and it is graded at the path above; a copy kept anywhere else in
the repository is not read. **Keep every section header below under its exact name** — the
format criteria grade exactly that. Your course repo link is the whole submission: no tool
files and no evidence uploads are part of Assignment 5.

**Contribution Number:** [1]
**Student:** Nick-Aurel Mugirashaka
**GitHub Username:** Nick-Aurel
**Issue:** https://github.com/vivoblueos/kernel/issues/126
**Pull Request:** https://github.com/vivoblueos/kernel/pull/619

One repository, built across units 5 to 8, telling the whole story of your real
contribution. Fill it as you work, not at the end — the sections below ask for evidence that
is far easier to write down as it happens than to reconstruct in the last weekend.

Contribution Number stays `[1]` unless you make more than one contribution this term; it
just numbers them.

---

## Toolkit

Every story section below, from Why I Chose This Issue through Pull
Request, ends with a Toolkit block: which tool did that phase's work
and how you used it, what it produced, what difficulties or
shortcomings it presented, and what you changed or would change
because of them. Together the blocks are the thread the rubric's
Toolkit points read, and they are the raw material for your unit-9
portfolio, so keep them current as you work rather than
reconstructing them later.

A Toolkit block looks like this (copy it into each story section and
fill it there):

```text
**Toolkit**

- Tool: [which tool did this phase's work, and how you used it]
- What it produced: [described in a sentence or a short excerpt]
- Difficulties: [what fought you or fell short, or "none met"]
- What changed: [the patch, revision, or workaround, what you would
  update, or "nothing"]
```

This section also keeps one short dated entry per week of tool work,
starting below: what you built or changed that week, what broke, and
what you changed because of it. The blocks tell the story where it
happened; these entries are the toolkit's own timeline.

All four entries are graded. Keep every heading below, and fill each
one in the week it belongs to.

**Unit 5: Built issue-scout, ran a wild scan, and graded site picks**

I overlaid Unit 5's issue-scout onto my Unit 1 skill, wrote a fit-driven search-strategy.md (Python + good first issue for docs, bugs, and frontend), and saved friction in scan-notes.md. The first scan hit a Claude Code spend limit, so I dry-ran search/rank with gh; after credits returned I ran a live scan (4 accept / 1 reject) and graded my Issue Selection claims. The scan's fewest-comments ranking flooded the top 5 with hours-old issues, and the rubric accepted a docs issue that likely needs a GPU, so I patched the strategy to drop results newer than 24 hours and to treat 0 and 1–5 comments as one band.

**Unit 6: Installed voice-guard, patched scout scope, wrote repo memory**

I installed the voice-guard (canonical guide at `~/.claude/voice-guard/voice-guide.md`, Upstream rules for claims/questions/pings, PreToolUse hook). The wiring test correctly STOPPED `gh issue comment --help` with "no body the guard can read." I replaced `newcomer_scope` with `scope-feasible` and re-graded #126 (accept, straightforward) and ITK#454 (still reject on `unclaimed`). `vivoblueos/kernel` has no `CONTRIBUTING.md`; I documented that and continued rather than waiting on an inactive course Slack. I wrote `CLAUDE.local.md` on my local kernel clone (excluded via `.git/info/exclude`) covering the README badge surface, missing CONTRIBUTING rules, and the coverage-script vs badge-scope boundary.

**Unit 7: Installed ship-gate, filled a README-only manifest, opened PR #619**

I installed the ship-gate from `ai301-unit7-starter` onto the kernel clone and wrote `ship-manifest.md` with three local README checks (rg control, shields badge search, `git diff --check`), excluding container CI and board coverage builds. The first gate run STOPPED because a `|` inside an `rg` pattern broke the markdown table parser; I rewrote the commands without pipes and got **PASS** plus pr-precheck **accept**. Claude `-p` could not approve `gh pr create` in this session, so after the 30-minute PASS I opened the PR with `gh` against `vivoblueos/kernel`.

**Unit 8: Installed the PR monitor, wrote a 9-day nudge playbook, and did not post**

I installed the PR monitor from `ai301-unit8-starter` into `~/.claude/pr-monitor` and wrote `playbook.md`. The repo has no `CONTRIBUTING.md`, so the wait came from five recent merged outside pull requests (#588, #587, #584, #582, #578): first human review in 0.01, 0.01, 1.16, 1.24, and 6.03 days, and I set the nudge at 9 quiet days. On 2026-11-30, `monitor.py` on `fix/126-readme-coverage-badge` read PR #619 (`REVIEW_REQUIRED`, CLA check pending, one CLAassistant comment) and drafted "No reply to post," because the playbook says bots are not reviewers. I left `drafted-move.md` on disk. The run first labeled that bot comment `FEEDBACK-IN`; the playbook rule is what kept a reply off the thread.

---

## Why I Chose This Issue

I filtered the AI301 Issue Selection site for Python + good first issue / documentation, claimed two candidates, and graded them with issue-scout. The scout **accepted** vivoblueos/kernel#126 (Add code coverage badge in README.md): unclaimed, labeled good first issue / help wanted, and scoped as one README/CI badge change. It **rejected** my other site claim (ITK#454) on `unclaimed` because another contributor had already said they would work on it. The live wild scan separately ranked better Python-primary fits (for example rootsiemen/loophole#217), but Assignment 5 wants the real issue from the course site unless an instructor okays a scan find, so I kept #126. In Unit 6 I re-graded both picks after the `scope-feasible` patch: #126 still **accept**, difficulty **straightforward**; ITK#454 still **reject** on `unclaimed`. I unclaimed ITK on the Issue Selection site and confirmed the #126 thread still has no assignee, comments, or linked PR. The repo itself is Rust (BlueKernel); that is outside my Python fit profile, but the change is README-only (a coverage badge), so I do not need to write kernel/Rust code to reproduce or fix it. I hope to learn how to land a small docs/CI change in an unfamiliar repo without letting it expand into a full coverage-pipeline project.

The repo has no `CONTRIBUTING.md` (only `CODE_OF_CONDUCT.md`, the kernel book for setup, and a silent AI policy — no ban). Course instructions say to ask in the issue-selection Slack before claiming when CONTRIBUTING is missing; that channel was inactive and I am finishing on an extension tonight, so I documented the gap and continued. Claim comment on GitHub: https://github.com/vivoblueos/kernel/issues/126#issuecomment-7268427660

The scout held up on claim-detection (ITK) and on scope after the Unit 6 patch (`scope-feasible` still accepts #126). It fell short in Unit 5 by ranking brand-new empty threads to the top and by accepting hardware-heavy docs work the ranking stage cannot see. I changed the search strategy's ranking filters because of that, and in Unit 6 I replaced the strict `newcomer_scope` check with `scope-feasible` plus difficulty notes.

**Toolkit**

- Tool: issue-scout — site filters for candidates, then `issue-scout: grade` (Unit 5 and Unit 6 re-grade after the scope patch); also used a live `issue-scout: run a scan` to pressure-test the strategy
- What it produced: accept on https://github.com/vivoblueos/kernel/issues/126 (Unit 6 difficulty: straightforward); reject on ITK#454 (`unclaimed`); wild scan preferred Python docs/bug issues such as loophole#217
- Difficulties: spend limit blocked the first Unit 5 scan; ranking favored hours-old 0-comment issues; #126 may grow into "add coverage CI" even though the issue reads as a badge; no upstream `CONTRIBUTING.md` and inactive course Slack for that edge case
- What changed: patched search-strategy.md (drop <24h updates; band 0 with 1–5 comments); replaced `newcomer_scope` with `scope-feasible` + difficulty notes; logged the CONTRIBUTING gap and decision to proceed in `scan-notes.md`

---

## Understanding the Issue

**Problem Description**

The root `README.md` for `vivoblueos/kernel` does not show a code coverage badge. Issue #126 asks for one and points at the marketplace coverage-badge action as a reference. Visitors cannot see at a glance that the project has coverage tooling.

**Expected Behavior**

`README.md` should display a coverage badge near the top of the page so coverage support is visible without digging into build scripts or board configs.

**Current Behavior**

`rg` finds no `coverage`, `badge`, `codecov`, `coveralls`, or `shields` wording in `README.md`. Workflows are only `ci.yml` and `notify-subrepos.yml` — no published public coverage percentage. In-tree grcov helpers exist under `build/scripts/`, but that does not put a badge on the README.

**Affected Components**

Root `README.md` (the file named in the issue). Related but not required for the badge surface: `build/scripts/gen_coverage_report.py`, `build/scripts/merge_coverage_reports.py`, board `coverage` defconfigs, and `.github/workflows/ci.yml`.

**Toolkit**

- Tool: Unit 6 reproduction + local README/CI inspection (rg, workflow listing), carried into Unit 7 Understanding from the accepted repro package
- What it produced: confirmed missing badge on `README.md`; confirmed no Codecov/Coveralls URL; named the README as the only required edit surface
- Difficulties: issue links a marketplace CI action, but this repo has no published coverage % yet — easy to over-scope into full CI
- What changed: framed the problem as a missing README badge surface, with CI/Codecov explicitly out of scope unless maintainers ask

---

## Reproduction Process

**Environment Setup**

macOS (darwin). Software under test: `vivoblueos/kernel` via my fork `Nick-Aurel/kernel` at commit `33f8a51217688cc495b27a148e34bf72dda68135` on `main` (2026-11-29). For this issue I only needed a checkout plus ripgrep — no Rust toolchain or board image. Setup: shallow-cloned the upstream tree, then retargeted `origin` to my fork and kept `upstream` as `vivoblueos/kernel`. No environment blockers for a README-only check.

**Steps to Reproduce**

1. From the repo root, confirm `README.md` is present with a positive search: `rg -c 'BlueOS' README.md` (expects a non-zero count).
2. Search for badge wording: `rg -in 'coverage|badge|codecov|coveralls|shields' README.md || echo 'NO_COVERAGE_IN_README'`.
3. Same badge search on `README_zh.md` (same absence).
4. List workflows: `ls .github/workflows/`.
5. List coverage-related paths: `rg --files | rg -i 'coverage' | head -20`.
6. Observed: `rg -c 'BlueOS' README.md` succeeds (file is real); badge search prints `NO_COVERAGE_IN_README` / `NO_COVERAGE_IN_README_ZH`; workflows are only `ci.yml` and `notify-subrepos.yml`; coverage scripts/sources exist under `build/scripts/` and `kernel/` but are not reflected as a README badge.

**Reproduction Evidence**

- **Commit showing reproduction:** none (read-only check of existing `main`; tree state examined at https://github.com/Nick-Aurel/kernel/commit/33f8a51217688cc495b27a148e34bf72dda68135)
- **Screenshots/logs:**
  ```text
  === positive control ===
  rg -c 'BlueOS' README.md  → non-zero (README present)
  === README search ===
  NO_COVERAGE_IN_README
  === README_zh search ===
  NO_COVERAGE_IN_README_ZH
  === workflows ===
  ci.yml
  notify-subrepos.yml
  === coverage paths (excerpt) ===
  build/scripts/gen_coverage_report.py
  build/scripts/merge_coverage_reports.py
  kernel/kernel/src/coverage.rs
  ```
- **My findings:** The issue’s symptom is real today: root `README.md` has no coverage badge. In-tree coverage tooling exists, so a badge PR may still need a public coverage URL (or a maintainer answer) before it is more than placeholder markdown — that is the open edge to keep narrow in the fix.

**Toolkit**

- Tool: repro-check — graded `claim-draft.md` + `repro-draft.md` against wild `scope.md` / `rubric.md` and the voice guide for https://github.com/vivoblueos/kernel/issues/126
- What it produced: **accept** on the full package after revision (all six required checks pass). First run had rejected/`unclear` until course language was removed from the draft and AI policy silence was established
- Difficulties: live `claude` needed `--add-dir` to read `~/.claude/skills/repro-check`; preferred `control_or_delta` wanted a positive control on `README.md` (same-absence on `README_zh` was not enough)
- What changed: cleaned `repro-draft.md`, added `rg -c 'BlueOS' README.md` as the positive control, moved the passing report into this section, kept the report off the GitHub thread (PR will carry proof)

---

## Solution Approach

**Analysis**

The symptom is absence of badge markup in root `README.md`, not a broken coverage generator. Repro controls show `README.md` is present (`rg -c 'BlueOS'` hits) while badge searches return no matches. Coverage scripts and `coverage` build support exist, but nothing in `.github/workflows/` publishes a live percentage to Codecov/Coveralls/shields. Cause of the issue as filed: the README never gained a coverage badge line. The file to change is `README.md`; it has no function, only markdown. The coverage functions the badge points at, and that this plan leaves untouched, are `generate_coverage_report` and `main` in `build/scripts/gen_coverage_report.py`, and `merge_coverage_report` and `main` in `build/scripts/merge_coverage_reports.py`.

**Proposed Solution**

Add a shields.io coverage badge under `# BlueOS Kernel` in `README.md` that does not invent a fake percentage — label it as local/grcov coverage and link it to `build/scripts/gen_coverage_report.py` so readers can find the real tooling. Deliberately not changing: `README_zh.md`, CI workflows, Codecov secrets, marketplace coverage-badge Action setup, or board coverage builds.

**Implementation Plan**

1. Branch `fix/126-readme-coverage-badge` from up-to-date `main`.
2. Edit `README.md` only: insert a shields.io badge (static/custom label, no fake %) linking to `build/scripts/gen_coverage_report.py`. Do not edit `generate_coverage_report`, `merge_coverage_report`, or either script's `main`.
3. Re-run reproduction steps on the branch: positive control still hits; badge search must find `coverage`/`shields` (no `NO_COVERAGE_IN_README`).
4. Run ship-manifest local checks; record before/after in `test_evidence.md`.
5. Open PR against `vivoblueos/kernel` with `Fixes #126`, evidence, and AI disclosure.

**Toolkit**

- Tool: plan-check — graded `plan.md` + `plan-comment.md` against issue #126 and Unit 6 repro evidence (comment stays off GitHub per wild scope); thread evidence supplied via local `plan-check-thread.md` snapshot when live `gh` was blocked inside Claude
- What it produced: **accept** (all six required checks pass, plus `unknowns_honest`)
- Difficulties: first run **reject** solely on `thread_followed` unclear because Claude could not call `gh`/WebFetch; marketplace Action link vs README-only scope needed an explicit narrower-alternative note
- What changed: added `plan-check-thread.md` (claim-only thread, association NONE) and a Thread section in `plan.md`, then re-ran to **accept**

---

## Testing Strategy

Observable proof for #126 is the same README searches as the reproduction, plus ship-manifest hygiene:

1. **Before (main):** `rg -c 'BlueOS' README.md` → 8; badge search → `NO_COVERAGE_IN_README`.
2. **After (`fix/126-readme-coverage-badge` @ `5294045`):** `rg -c 'BlueOS' README.md` → 8; `rg -in 'coverage|badge|shields' README.md` hits the new shields.io line; `git diff --check` clean; `git diff main...HEAD --stat` shows only `README.md` (+3 lines).
3. **Repo CI:** full `.github/workflows/ci.yml` jobs require the project container — excluded in `ship-manifest.md` for this docs-only PR; Actions will still run on the opened PR.

Full before/after paste lives in local `test_evidence.md` on the clone (excluded from commits).

**Toolkit**

- Tool: ship-manifest local checks (rg + `git diff --check`) and the Unit 6 reproduction commands re-run on the fix branch
- What it produced: before/after evidence in `test_evidence.md`; all three must-pass rows green on the branch
- Difficulties: no project unit test exists for markdown badges; full CI cannot run locally without the vivoblueos container
- What changed: recorded CI/board coverage as excluded checks with dated reasons instead of pretending they ran locally

---

## Implementation Notes

**2026-11-29** — Installed ship-gate from `ai301-unit7-starter` onto the kernel clone; filled `ship-manifest.md` with three local README checks and excluded container CI + board coverage builds.

**2026-11-29** — Wrote `plan.md` / `plan-comment.md`. First plan-check reject was only `thread_followed` unclear (Claude could not fetch GitHub). Added `plan-check-thread.md` snapshot; second run **accept**.

**2026-11-29** — Branched `fix/126-readme-coverage-badge`. Added shields.io `coverage-grcov local` badge under `# BlueOS Kernel` linking to `./build/scripts/gen_coverage_report.py`. Commit `5294045`. Deliberately skipped `README_zh.md` and any CI Action.

**2026-11-30** — Ran the PR monitor on #619. It drafted no reply. The README diff is unchanged.

**Toolkit**

- Tool: ship-gate install + plan-check + local git/README edits (no Claude for the README line itself)
- What it produced: accepted plan, one-commit README-only branch, `test_evidence.md`
- Difficulties: plan-check needed a local thread snapshot; deciding against inventing a fake coverage percentage
- What changed: static/local grcov badge instead of marketplace Action CI; documented that choice in plan and PR draft

---

## Pull Request

**PR Link:** https://github.com/vivoblueos/kernel/pull/619

**PR Description:** Adds a shields.io `coverage / grcov local` badge under `# BlueOS Kernel` in `README.md`, linking to `build/scripts/gen_coverage_report.py`. Explains why there is no live percentage (no public coverage URL in CI), includes before/after `rg` output, local check results, `Fixes #126`, and AI disclosure. Diff is README-only (+3 lines).

**Maintainer Feedback:**

- 2026-11-30: CLAassistant asked me to sign the CLA before the PR can be accepted (https://github.com/vivoblueos/kernel/pull/619#issuecomment-7269220744). I signed it, and `license/cla` is SUCCESS. No human review, and I did not comment on the thread.

**Status:** Awaiting review

**Toolkit**

- Tool: ship-gate (`check_gate.py --branch`) then `gh pr create` against `vivoblueos/kernel` after `gh repo set-default`
- What it produced: **ship-gate: PASS** and pr-precheck **accept** on `fix/126-readme-coverage-badge`; PR https://github.com/vivoblueos/kernel/pull/619
- Difficulties: manifest `|` broke the badge `rg` command; Claude print-mode could not approve the Bash `gh pr create` (opened with `gh` after a fresh PASS); voice notes flagged course-speak ("ship-manifest") which I removed from `pr_draft.md` before the final gate run
- What changed: escaped/simplified manifest commands; polished PR body for voice-guard; set default remote to upstream so the PR lands on `vivoblueos/kernel` not the fork

---

## Learnings and Reflections

**Technical Skills Gained**

I learned how to check a docs-only issue in a Rust kernel repo without a Rust toolchain: `rg` on `README.md`, a workflow listing, and the in-tree grcov scripts under `build/scripts/`. I learned to put a shields.io static badge (`coverage / grcov local`) on the README when CI publishes no coverage percentage, and to open the pull request against `vivoblueos/kernel` with `gh repo set-default` so it does not land on my fork. I also learned to set a nudge wait from five recent merged pull requests when the repo has no `CONTRIBUTING.md`.

**Challenges Overcome**

The first issue-scout scan died on a Claude Code spend limit, so I ranked candidates with `gh` until credits came back. The repo has no `CONTRIBUTING.md`, and the course Slack for that case was inactive, so I wrote the gap into `CLAUDE.local.md` and continued. Plan-check rejected the first plan because Claude could not call `gh`; a local `plan-check-thread.md` snapshot made the second run accept. A `|` inside an `rg` pattern broke the ship-manifest table, and dropping the pipe produced a PASS. Claude print-mode would not approve `gh pr create`, so I opened PR #619 with `gh` after a fresh PASS. On 2026-11-30 the monitor called the CLA bot comment feedback; the playbook said not to reply, and I posted nothing.

**What I'd Do Differently Next Time**

I would read five merged pull requests and look for `CONTRIBUTING.md` before claiming, and I would sign the CLA before opening the pull request so the first comment is not a bot. I would also ask in the claim whether a local shield is acceptable, instead of discovering after the PR that the issue's marketplace Action needs a coverage percentage this repo does not publish.

---

## Resources Used

- Issue that named the missing badge: https://github.com/vivoblueos/kernel/issues/126
- In-repo coverage script the badge links to: `build/scripts/gen_coverage_report.py` (https://github.com/vivoblueos/kernel/blob/main/build/scripts/gen_coverage_report.py)
- Shields badge used in the README: https://img.shields.io/badge/coverage-grcov%20local-lightgrey
- Marketplace coverage-badge Action the issue pointed at, which I did not set up because there is no public coverage URL: https://github.com/marketplace/actions/coverage-badge
- CLA request on the PR: https://github.com/vivoblueos/kernel/pull/619#issuecomment-7269220744
