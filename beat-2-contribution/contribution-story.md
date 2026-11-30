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
**Pull Request:** [GitHub PR link, once opened]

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

**Unit 7: [one line on the tool work]**

[2-4 sentences: the ship-gate and your gate manifest. What it produced
on your real branch, what fought you, what changed because of it.]

**Unit 8: [one line on the tool work]**

[2-4 sentences: the PR-monitor and your playbook. What it read, what it
drafted, what you did with the draft.]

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

[In your own words, what is broken or missing?]

**Expected Behavior**

[What should happen?]

**Current Behavior**

[What actually happens?]

**Affected Components**

[Which parts of the codebase are involved?]

**Toolkit**

- Tool:
- What it produced:
- Difficulties:
- What changed:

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

[Your analysis of the root cause: what is causing the issue, traced
to the files and functions involved.]

**Proposed Solution**

[High-level description of your fix approach, and what you are
deliberately NOT changing.]

**Implementation Plan**

1. [Modify file X to do Y]
2. [Add or change Z]
3. [Update tests]

[Record deviations here as they happen: what changed mid-build and
why. A recorded deviation is honest work; silent drift is not.]

**Toolkit**

- Tool:
- What it produced:
- Difficulties:
- What changed:

---

## Testing Strategy

[What observable checks prove the fix: your reproduction steps re-run
against the built change (before and after), and the repo's own test
suite or checks with the outcome shown. "Tests pass" with nothing
observable named is not a strategy.]

**Toolkit**

- Tool:
- What it produced:
- Difficulties:
- What changed:

---

## Implementation Notes

[A running log, added to as you work. Date each entry. What you
built, decisions you made when you made them, wrong turns included.]

**[Date]**

[Entry]

**[Date]**

[Entry]

**Toolkit**

- Tool:
- What it produced:
- Difficulties:
- What changed:

---

## Pull Request

**PR Link:** [GitHub PR URL when opened]

**PR Description:** [what the PR says; much of the content above
adapts into it]

**Maintainer Feedback:**

- [Date]: [feedback received, or "none yet"; silence is a normal
  state and costs you nothing]
- [Date]: [how you addressed it]

**Status:** [Awaiting review / Iterating / Merged / Closed. The
status is a fact you record, never a grade: the PR is graded as
opened.]

**Toolkit**

- Tool:
- What it produced:
- Difficulties:
- What changed:

---

## Learnings and Reflections

**Technical Skills Gained**

[What you learned technically, named concretely.]

**Challenges Overcome**

[What was hard and how you solved it; point at the real events, the
Toolkit blocks above are full of them.]

**What I'd Do Differently Next Time**

[Reflection on your process.]

---

## Resources Used

[What actually helped, not a reading list. List things this story
already shows you using: the doc you followed to set the environment
up, the thread that explained the bug, the person who answered you.
One real entry beats ten plausible ones.]

- [Link to documentation that helped]
- [Discussion, issue, or post that helped]
