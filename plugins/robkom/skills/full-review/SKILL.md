---
name: full-review
description: Reviews the current branch in a new subagent, verifies each finding and each fix by running the code, and repeats for at most three reviews. Use only when the user explicitly invokes or asks to run full-review, because this skill edits code and creates commits. Do not trigger automatically.
---

# Full review

Review the current branch's changes in rounds. In each round, review, verify each finding, and fix the ones worth fixing. Repeat until a review finds nothing new worth fixing. Don't stop between rounds to ask whether to keep going. Report once, at the end.

Run at most three reviews. Fix any new problems worth fixing in the third round, then stop.

If you reach the third round, say so in the report. Mention if that round found only minor issues. If it uncovered more serious problems of the same kind as earlier rounds, lead with “The review did not settle.” Describe the recurring problem and give a cause only if the evidence supports it.

## Before starting

- If the user did not explicitly invoke or ask to run this skill, stop and ask them to confirm they want to proceed.
- Stop and ask the user if the current branch is the default branch or the working tree has uncommitted changes. Either one is most likely a mistake.
- Look for docs on what the branch changes, such as an ADR, a feature spec, or review notes. If there are none, tell the user, then continue. Without docs, the review rests on assumptions the user may not share, so it can churn or fix things the user would have left alone. The user may want to look more closely at what it changes.
- Run the project's own checks, such as its tests, linter, and build, when it has them. Stop and ask the user if any fail, and say which ones. A review of a branch with failing checks spends its effort on problems the checks already report.

## Review

Run each review in a new subagent that doesn't inherit this conversation, so it reads the code without the assumptions made while writing it. Give it the goal of the change. It reports problems and leaves the fixing to you. The review covers what the branch changed since its merge base. A stacked branch's base is its parent branch, not main.

Keep one findings file for the whole run, in a temporary location outside the repo, so a fix commit can't include it. After each review, add its findings to the file, each with its verdict and a one-line reason. Give the file to every later review, so the reviewer sees what was already found and settled instead of repeating the same findings. Later reviews still check the fix commits from earlier rounds alongside the rest of the branch diff, because a fix can introduce a new bug.

Have the reviewer look first for the most damaging failures this branch could realistically cause, such as data loss or corruption, unauthorized access, or a broken core workflow in production.

Have the reviewer ask whether each change needed to be made at all, not only whether the changed code is correct. A branch can meet its goal while adding abstraction, configuration, or consolidation for a future nobody has planned. For example, it might merge separate working code behind a shared helper, make a consumer do work it doesn't need, add an option with one caller, or edit files the goal didn't require. Speculative changes add coupling, extra code to read, and risk now for a need that may never arrive. Waiting until the need is real makes the decision cheaper and better informed.

Not every change beyond the minimum is speculative. The docs for the change may name the future need as planned, or the generality may be the simplest way to meet the goal today. The reviewer weighs each case.

Have the reviewer check existing project docs, ADRs, and coding standards that govern the changed files, and check whether the branch made any existing docs inaccurate or outdated. Tell the reviewer to read only the docs relevant to the changed area, because loading unrelated docs adds noise and weakens judgment. Before flagging a violation of a doc or standard, the reviewer should confirm from the surrounding codebase that the project still follows that rule. Docs can go stale, and a pattern the codebase uses consistently is not a bug just because it differs from general advice.

## Evidence

Every finding needs evidence from exercising the code. Drop a finding that rests only on an assumption about what the code does. For example, an option that looks redundant may be there for a case the code doesn't show.

- Exercise the change in the built-in browser against the running app whenever the app's UI can reach it. Test an API or backend change through the UI too, the way a real user would reach it. Backend tests can pass while UI wiring, auth, or client state breaks.
- Tests and scripts are further evidence. They matter most for an API or backend change, because a caller can skip the UI. When a finding says the code behaves wrongly and the project has tests, make sure a test fails because of the finding before you fix it. Otherwise you can fix a bug that wasn't real, or write a test that passes by accident. When the project has no tests, write a throwaway one.

Verify each fix the same way.

When a finding says part of the change wasn't needed, one option is to revert that part, run the project's checks, and exercise the goal again. If the goal is still met and nothing in the repo uses what was removed, you have evidence for the finding rather than an assumption.

When a finding is about outdated documentation or a project standard, exercising the code may not apply. Verify it by reading the full doc and the surrounding codebase directly instead of judging from the diff alone.

Being blocked from gathering evidence is not the same as finding none. When something is in the way, such as an app that isn't running or a login, get past it yourself: start the app, or log in. If you can't, and the project's docs don't say how, stop and tell the user what you need. Never drop a finding because you were blocked.

When a change touches something that local tests or a dev server do not cover on their own, such as a built package, a container image, or a third-party service, get as close as you safely can locally before calling it unverified. For example, build and inspect the artifact locally, or stand up a local mock or fake for an external service to exercise the code path end to end. Record any remaining gap in the findings file, so checks against a dev build or a mock are not mistaken for verifying the real artifact or live service.

## Fix

Fix a verified finding when this branch caused it or made it worse, and the fix fits the goal of the change. Leave a finding that is outside the goal or needs a product decision for the report.

Weigh each finding against what the app is and how likely the case is. A PoC, prototype, or internal tool needs a working first version more than it needs edge cases handled. An app with no real users doesn't need hardening against attackers or traffic it doesn't have. When a failure requires misuse or a damaged environment, record it in the report or in the change's documented known limits instead of adding code to handle it. Don't skip a bug just because it needs unusual timing during normal use, such as a user clicking while a slow request is still running. A real hole in who can get in or change data still gets fixed.

Check your own fixes for speculative changes too. A fix that adds generality the finding didn't call for creates the problem the review looks for.

Commit each fix on its own, so the user can review or revert one fix without the others. Don't push unless the user asked for it.

## Report

When the reviews are done, read the findings file again, including the findings that were dropped. The file is temporary, so write durable decisions from it, such as a deliberate choice not to fix something, into the feature's ADR, spec, or review notes. Keep ephemeral items, such as what could not be verified locally, out of committed docs so they do not go stale after merge. In your report to the user, state what was fixed and what was left, each with its evidence, and call out any remaining verification gaps. Describe each fix by what went wrong before it and who would have noticed, then by what changed, rather than only how the code behaves now.

If a verified finding reveals a recurring mistake or a particularly serious bug, suggest a project-specific review rule only if the existing instructions don't cover it. In the report, say when the rule applies and what to verify. Recommend a location only if the project already keeps similar agent instructions there. Don't add the rule yourself.
