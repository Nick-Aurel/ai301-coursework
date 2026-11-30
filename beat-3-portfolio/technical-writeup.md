# Adding an honest coverage badge to the BlueOS kernel README

## Overview

This is my first open source contribution. I worked on [Issue 126](https://github.com/vivoblueos/kernel/issues/126) in the BlueOS kernel repository. The issue asks for a code coverage badge on the `README.md` and points to a marketplace coverage-badge Action. I opened [PR 619](https://github.com/vivoblueos/kernel/pull/619), "Add local grcov coverage badge to README," on 2026-11-30. The PR adds a static badge labeled coverage / grcov local that links to the project's coverage script.

The part of the tool I wrote is the playbook rule that bots are not reviewers. I posted no reply to the license bot. As of this write-up, the PR is open and mergeable, the `license/cla` check passes, and review is still required. No human has reviewed it. I did not invent a coverage number or add a CI job.

## What happened

1. **The request.** Issue 126 wants a coverage badge. I checked the repository first. The README had no badge, and neither `ci.yml` nor `notify-subrepos.yml` publishes a coverage percentage. The suggested Action would have had nothing to display.
2. **The change I made.** I did not invent a number or set up the marketplace Action the issue linked. I changed the fix to a static shields.io badge under `# BlueOS Kernel`. It links to `build/scripts/gen_coverage_report.py`. The diff is `README.md` only, three lines added, and I left the Chinese README alone.
3. **The pull request.** I opened PR 619 with one commit. The proof is below.
4. **The bot comment.** Before the run, I wrote a rule in my playbook: bots are not reviewers. At 01:39 on 2026-11-30, my monitor labeled the only thread comment `FEEDBACK-IN`. That comment came from CLAassistant, a bot, not a person. The monitor's saved draft said not to post anything, and I posted nothing. I signed the CLA at the bot's link instead.
5. **The result.** The same bot comment, [issuecomment-7269220744](https://github.com/vivoblueos/kernel/pull/619#issuecomment-7269220744), now says all committers have signed the CLA. During the monitor run the check was still pending. It now passes.

### README diff

https://github.com/vivoblueos/kernel/pull/619
commit `529404549139128c48ab6f35fdd81d2971136384`

```diff
 # BlueOS Kernel
+
+[![Coverage](https://img.shields.io/badge/coverage-grcov%20local-lightgrey)](./build/scripts/gen_coverage_report.py)
+
 BlueOS kernel is written in Rust, featuring security, lightweight, and generality.
```

### Playbook rule

`~/.claude/pr-monitor/playbook.md`

```text
CLAassistant, github-actions, and other bots are not reviewers. Sign the CLA at the bot's link. Do not post a reply to the bot.
```

### Monitor draft

`~/.claude/pr-monitor/run-report.md` (2026-11-30 01:39)

```text
state: FEEDBACK-IN: review feedback is in (latest from the thread: comment under a day ago)
```

`~/.claude/pr-monitor/drafted-move.md` (2026-11-30 01:39) and `monitor-log.md`

```text
MOVE: No reply to post. The only thread item is the CLAassistant bot, and the playbook says bots are not reviewers.
No draft reply. Do not post anything on PR #619 right now.
```

The monitor's `FEEDBACK-IN` label was misleading here. It counted the bot comment as review feedback, and the playbook rule caught that. The PR has no human feedback.

## Limitations and what's next

The badge is not a live percentage. It tells readers where to generate coverage locally and does not report what the coverage is. No maintainer has reviewed the PR, so I don't know whether this approach satisfies what Issue 126 intended.

My wait is 9 quiet days, so the earliest nudge is about 2026-12-09. That note would only restate that the badge is a local shield. If a maintainer asks for a coverage pipeline, I plan to close this PR rather than expand it. A pipeline that publishes a real number would be a larger change, and the maintainers should scope it.
