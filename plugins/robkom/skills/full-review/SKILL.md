---
name: full-review
description: Reviews the current branch one round at a time with a fresh subagent, verifying each finding and fix by running the code. Runs up to three rounds by default and up to five if serious problems keep surfacing. Use only when the user explicitly invokes or asks to run full-review, because this skill edits code and creates commits. Do not trigger automatically.
---

# Full review

Ask each reviewer to examine the entire branch diff and report its findings as thoroughly as if this were the only review. Later rounds are there to catch problems an earlier review missed or a fix introduced.

Run one round at a time. Don't plan a fixed number of reviews. Verify each finding and decide which fixes are worthwhile and in scope. Make and verify those fixes and finish the project's checks before deciding whether to start another review. Each new review needs to see the updated branch.

- After round one or two, stop if there's nothing new worth fixing or the only fixes were minor documentation or comment edits, formatting, or deletion of redundant tests. Otherwise, review the updated branch again.
- Three rounds is the usual limit. After round three or four, run one more review only if that round fixed a serious problem in the implementation. Minor issues and changes limited to docs or tests don't warrant an extra round.
- Five rounds is the hard limit. Finish the fifth round's fixes and checks, then stop.

Don't ask whether to keep going between rounds unless you hit a stop condition below. Report once, at the end.

## Before starting

- If the user did not explicitly invoke or ask to run this skill, stop and ask them to confirm they want to proceed.
- Stop and ask the user if the current branch is the default branch or the working tree has uncommitted changes. Either one is most likely a mistake.
- Look for docs on what the branch changes, such as an ADR, a feature spec, or review notes. If there are none, tell the user, then continue. Without docs, the review rests on assumptions the user may not share, so it can churn or fix things the user would have left alone. The user may want to look more closely at what it changes.
- Run the project's own checks, such as its tests, linter, and build, when it has them. Stop and ask the user if any fail, and say which ones. A review of a branch with failing checks spends its effort on problems the checks already report.
- Establish the size of the branch diff against its merge base with the target branch (the parent branch for a stacked branch). Use the same base throughout so you can tell how much the review changed the diff.

## Review

Run each review in a new subagent that doesn't inherit this conversation, so it reads the code without the assumptions made while writing it. If the user names a reviewer model, use it. Give the reviewer the goal of the change (what the user wanted achieved, not how the branch chose to implement it), the merge base, any known scope limits, and the results of the project's checks (including any that were missing or already failing).

The reviewer only inspects and reports, without editing files, committing, pushing, or commenting on pull requests.

Keep all findings in one temporary file outside the repo so it stays out of the working tree and can't be committed by accident. For each finding, include your verdict, a one-line reason, and concrete evidence such as a file and line, a test result, or observed output. Share this file with each later reviewer so it can see what was already settled while still checking the fixes alongside the rest of the branch diff.

Have the reviewer read the surrounding code and check callers of changed code for breakages rather than judging from the diff alone. It should look first for the most damaging failures this branch could realistically cause, such as data loss or corruption, unauthorized access, or a broken core workflow in production. Tell the reviewer to skip style preferences unless a style issue hides a bug or breaks a coding standard the project still follows, and to ask for a new test only when it names a realistic regression and explains why existing checks miss it.

Before reporting a failure, have the reviewer explain how a supported workflow, ordinary mistake, existing tool, or realistic attack could trigger it. Tell the reviewer to skip cases that depend on a contrived setup, an unsupported configuration, or self-inflicted misuse with no evidence of real exposure. Reproducing a failure in an artificial environment alone doesn't establish relevance, even if the consequences sound severe.

Have the reviewer judge severity by what would be lost or disrupted and how easily it could be restored. For regenerable artifacts, it should describe any actual disruption or recovery cost, and reserve data loss for user data, uncommitted work, or other hard-to-replace state. Tell the reviewer not to excuse avoidable harm just because the branch treats it as intentional, warns about it, or documents it. A warning, comment, or doc update added alongside the code shows the downside was noticed, not that the user asked for it or that a safer approach isn't possible; unless the goal, known scope limits, or existing project docs explicitly call for that tradeoff, the reviewer should report the downside as a finding.

Have the reviewer ask whether each change needed to be made at all, not only whether the changed code is correct. A branch can meet its goal while adding abstraction, configuration, or consolidation for a future nobody has planned. For example, it might merge separate working code behind a shared helper, make a consumer do work it doesn't need, add an option with one caller, or edit files the goal didn't require. Speculative changes add coupling, extra code to read, and risk now for a need that may never arrive. Waiting until the need is real makes the decision cheaper and better informed. Have the reviewer also flag unneeded defensive guards and low-value or redundant tests, stating whether to delete, trim, or combine them.

Not every change beyond the minimum is speculative. The docs for the change may name the future need as planned, or the generality may be the simplest way to meet the goal today. The reviewer weighs each case.

Have the reviewer check existing project docs, ADRs, and coding standards that govern the changed files, and check whether the branch made any existing docs inaccurate or outdated. Tell the reviewer to read only the docs relevant to the changed area, because loading unrelated docs adds noise and weakens judgment. Before flagging a violation of a doc or standard, the reviewer should confirm from the surrounding codebase that the project still follows that rule. Docs can go stale, and a pattern the codebase uses consistently is not a bug just because it differs from general advice.

## Evidence

Every finding needs evidence from exercising the code. Drop a finding that rests only on an assumption about what the code does. For example, an option that looks redundant may be there for a case the code doesn't show. Reproducing a failure in a contrived fixture proves only that the behavior is possible, not that the trigger is realistic; confirm the trigger is credible before treating the finding as verified.

- Exercise the change in the built-in browser against the running app whenever the app's UI can reach it. Test an API or backend change through the UI too, the way a real user would reach it. Backend tests can pass while UI wiring, auth, or client state breaks.
- Tests and scripts are further evidence. They matter most for an API or backend change, because a caller can skip the UI. When a finding says the code behaves wrongly and the project has tests, make sure a test fails because of the finding before you fix it. Otherwise you can fix a bug that wasn't real, or write a test that passes by accident. When the project has no tests, write a throwaway one. Even when the project has tests, keep a new test in the commit only if it guards a realistic regression and matches the project's testing bar. Otherwise remove it after verifying the fix.

Verify each fix the same way.

When a finding says part of the change wasn't needed, one option is to revert that part, run the project's checks, and exercise the goal again. If the goal is still met and nothing in the repo uses what was removed, you have evidence for the finding rather than an assumption.

When a finding is about outdated documentation or a project standard, exercising the code may not apply. Verify it by reading the full doc and the surrounding codebase directly instead of judging from the diff alone.

Being blocked from gathering evidence is not the same as finding none. When something is in the way, such as an app that isn't running or a login, get past it yourself: start the app, or log in. If you can't, and the project's docs don't say how, stop and tell the user what you need. Never drop a finding because you were blocked.

When a change touches something that local tests or a dev server do not cover on their own, such as a built package, a container image, or a third-party service, get as close as you safely can locally before calling it unverified. For example, build and inspect the artifact locally, or stand up a local mock or fake for an external service to exercise the code path end to end. Record any remaining gap with the findings, so checks against a dev build or a mock are not mistaken for verifying the real artifact or live service.

## Fix

Fix a verified finding when this branch caused it or made it worse, and the fix fits the goal of the change. Leave a finding that is outside the goal or needs a product decision for the report. Don't dismiss verified avoidable harm just because the branch warns about or documents it: fix it when a safer approach fits the goal, or leave it for the report if avoiding it genuinely requires a product decision.

Judge each finding's severity yourself rather than accepting the reviewer's label at face value, weighing the trigger, actual impact, recovery cost, and what the app is. A PoC, prototype, or internal tool needs a working first version more than it needs edge cases handled. An app with no real users doesn't need hardening against attackers or traffic it doesn't have. Dismiss scenarios with no credible trigger instead of adding guards or listing them as known limitations. Don't skip a bug just because it needs unusual timing during normal use, such as a user clicking while a slow request is still running. A real hole in who can get in or change data still gets fixed.

Make the smallest fix that solves the verified problem, and check your own fixes for speculative changes too. Prefer deleting or narrowing code over adding helpers, caches, defensive guards, or options. A fix that adds generality or extra code the finding didn't call for creates the problem the review looks for.

Commit each fix on its own, so the user can review or revert one fix without the others. Don't push unless the user asked for it.

After each round of fixes, re-run the project's checks. Resolve any failures your fixes introduced and re-run the checks before proceeding. If a failure remains, stop and tell the user which check failed and why, if known.

After each round, compare the size of the branch diff with its size before the first review. If the fixes have substantially expanded it, stop and check with the user before doing more.

## Report

Reaching a round limit does not imply approval. Mention if the final round found only minor issues. If round five still required serious fixes, lead with “The review did not settle.” Describe any recurring problem and give a cause only if the evidence supports it. If the final round's fixes changed behavior, say how you verified them and that they received no further independent review.

Revisit all findings, including those you dropped. Preserve durable decisions, such as a deliberate choice not to fix something, in the feature's ADR, spec, or review notes. Keep ephemeral items, such as what could not be verified locally, out of committed docs so they do not go stale after merge.

In your report to the user, state how many rounds ran, which model reviewed if it differed from yours, and how much the branch diff changed during the review. Report what was fixed and what was left, each with its evidence, and call out any remaining verification gaps. Describe each fix by what went wrong before it and who would have noticed, then by what changed, rather than only how the code behaves now.

If a verified finding reveals a recurring mistake or a particularly serious bug, suggest a project-specific review rule only if the existing instructions don't cover it. In the report, say when the rule applies and what to verify. Recommend a location only if the project already keeps similar agent instructions there. Don't add the rule yourself.
