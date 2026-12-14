---
name: session-speed-review
description: Review a repo's whole change loop for wasted time - CI workflows, tests and checks, git hooks, local commands, the path to merge, and past agent sessions - using parallel sub-agents to measure where the waiting happens, then present a numbered list of fixes ranked by minutes saved per week and apply only the ones the user picks. Finds workflows that run on docs-only changes, missing caches, serial jobs, duplicate and superseded runs, checks that never fail, slow and flaky tests, slow hooks, questions the agent keeps asking, repeated mistakes, and permission prompts for safe commands. Use when the user says "speed review", "devops review", "why is this so slow", "make sessions faster", "speed up CI", "I'm always waiting on CI", "what's the bottleneck", "are these tests still needed", or "scope down the workflows". To clean up instruction files only, use audit-agent-files instead.
---

# Session speed review

Every change passes through the same loop: edit, check locally, commit, wait for CI, merge. Find where that loop waits, measure it, and suggest fixes ranked by time saved. Apply only what the user picks.

Four rules hold for the whole run:

- **Measure, don't guess.** Every suggestion cites a number that was collected: a duration, a run count, a prompt count. No number, no suggestion.
- **Rank by time × frequency.** A 20-second hook on every commit outranks a 5-minute job that runs weekly.
- **Review in parallel.** Step 2 runs five sub-agents at once, one per area. Run them one after another only if the tool has no sub-agents.
- **Change nothing until the user has picked.** A check that looks useless may be the only thing guarding a rare failure, so the user decides each change.

Report progress as "Step N of 5" at the start of each step.

## Step 1 of 5: Scope

Take a quick inventory yourself, in under two minutes, so each reviewer starts with what it needs. Run the lookups in one parallel batch. Do not measure anything yet.

- **CI:** the workflow files, and whether run history is reachable (on GitHub, `gh run list` works).
- **Commands:** the task runner and its recipes, the package manager, the test runner, and the git hook config.
- **Branch rules:** which checks the default branch requires.
- **Instruction files:** the agent instruction files that load for the project.
- **Session history:** whether the tool keeps past sessions for this repo, and where.

Show one line of scope, for example "Reviewing 3 workflows, 14 recipes, 6 hooks, and 20 past sessions with 5 parallel reviewers." Name any source that is missing; its reviewer is skipped.

## Step 2 of 5: Parallel review

Start all five reviewers in a single message so they run at the same time. Do not wait for one before starting the next, and do not do a reviewer's work yourself while it runs.

Give each reviewer a brief that stands on its own, because it sees nothing else:

- the repo path and the Step 1 inventory,
- its area, what to measure, and its checks, copied in full from below,
- the rules: report findings, edit nothing, cite a measured number for every finding,
- the return format: a measurement table (stage, duration, how often it runs, minutes per week), then findings, each with evidence, the proposed change, minutes saved per week, and risk.

Only the local-loop reviewer runs the project's commands. The other four read files, history, and logs. Timings taken while another process runs the test suite are wrong, so no other reviewer may run tests, builds, or installs.

If the tool has no sub-agents, do the five areas yourself in the order below.

### Reviewer 1: CI workflows

**Measure.** For each workflow, from the last 100 runs or 90 days, whichever is smaller: trigger events, run count, median and worst duration, queue time, and per-job and per-step durations. On GitHub: `gh run list --json` and `gh run view --json jobs`. Where the data allows, note which changed files triggered each run. Read every workflow file: triggers, path filters, concurrency settings, caches, job dependencies, matrix size, and runner type.

**Check.**

1. **Over-triggering.** The full workflow runs on changes that can't break it: docs, markdown, comments, unrelated directories. → path filters, or a cheap docs-only job. If the skipped workflow is a required check, add a matching always-passing job so merges don't block.
2. **Superseded runs.** A new push leaves the old run going. → `concurrency` with cancel-in-progress on branches, never on the default branch's deploy.
3. **Duplicate runs.** One push triggers the same jobs twice (`push` and `pull_request`, or branch and tag). → one trigger.
4. **Cold caches.** Dependencies, build output, or tool installs downloaded on every run; a cache that exists but never hits. → add or fix the cache key.
5. **Serial jobs.** Independent jobs chained with `needs`, or one long job that could split. → run in parallel; fail fast on the cheap checks.
6. **Oversized matrix.** Every OS and version on every push. → full matrix on the default branch or nightly, one cell on branches.
7. **Slow setup.** Minutes spent before the first real step: large checkouts, tools installed from source, images pulled uncached. → shallow clone, prebuilt tools, cached images.
8. **Queue time.** Runs wait for a runner longer than they take to run. → report it; the fix (more runners, a different runner type, a spending limit) is the user's call.

### Reviewer 2: Tests and checks

**Measure.** From the same CI history: for each check and job, the failure count, the rerun count, and which failures passed on rerun with no code change. Read the hook config, the task runner, and the instruction files to map where each check runs (hook, agent step, CI).

**Check.**

9. **Never fails.** A check with zero failures in the measured window. → candidate to drop, move to nightly, or run only on the default branch. Say what it guards.
10. **Flaky tests.** Tests that fail then pass on rerun with no code change. → fix or quarantine; each rerun costs a full run.
11. **Triple coverage.** The same check runs in a git hook, in the agent's own steps, and in CI. → keep it in the earliest cheap place and in CI; drop the rest.
12. **Dead steps.** Steps that build artifacts nobody uses, upload reports nobody reads, or test code that no longer exists. → delete.

### Reviewer 3: Local loop

**Measure.** Time each command the project documents or the agent runs, one at a time: install from clean, lint, typecheck, one targeted test, the full suite, build, dev-server start, and the git hooks (time the hooks against a one-line change without creating a commit). Get the slowest 10 tests from the test runner's own duration report. Leave the working tree as it was found.

**Check.**

13. **Slow tests.** Sleeps and fixed waits, real network calls, setup repeated per test instead of shared, tests that could run in parallel but don't. → fix the top offenders by total time.
14. **No targeted command.** The only way to run tests is the full suite. → add a documented single-file or single-test command.
15. **Slow hooks.** Pre-commit hooks that run the whole suite or lint the whole repo instead of staged files. → scope to staged files; move the slow part to pre-push or CI.
16. **Slow start.** Install, build, or dev-server start that could use a cache, a lockfile-pinned install, or an incremental build.
17. **Unscripted repeats.** A multi-command sequence with no recipe in the project's task runner. → one recipe.

### Reviewer 4: Agent sessions

**Measure.** Read the most recent sessions for this repo (up to 20). If there are more than 10 and the reviewer can start its own sub-agents, it splits the sessions across them. Count:

- questions asked of the user, grouped by what was asked,
- permission prompts, grouped by command,
- commands that failed and were retried, and corrections from the user,
- facts searched for again in more than one session (where a file lives, which command runs tests),
- long waits: foreground commands over a minute, and the full suite run more than once with no covered code changed in between.

Report counts and short paraphrases only. Never copy secrets, personal details, or long passages out of a session.

**Check.**

18. **Repeated questions.** The same question asked in two or more sessions, with the same answer each time. → write the answer into the project's instruction file as a rule.
19. **Needless confirmation.** The agent asks before an action the user always approves and that is easy to undo. → a standing rule that it proceeds. Keep the ask for anything destructive, outward-facing, or hard to reverse.
20. **Permission prompts.** Safe, read-only commands that prompt every time. → an allowlist entry in the agent's settings. In Claude Code, hand this to the `fewer-permission-prompts` skill if it is available.
21. **Repeated mistakes.** The same wrong command, wrong tool, or wrong path corrected in two or more sessions. → a rule in the instruction file, or a hook if it must never happen.
22. **Rediscovery.** Facts the agent searches for every session. → one line in the instruction file.
23. **Avoidable waiting.** Long commands run in the foreground, the full suite run repeatedly while iterating, CI polled by hand. → rules for background runs, targeted tests while working, and one full run at the end.

### Reviewer 5: Path to merge

**Measure.** For the last 20 merged changes: time from last push to merge, and what the wait was (checks, review, a manual step). Read the release and deploy scripts, and the dependency-update config.

**Check.**

24. **Manual steps.** Version bumps, changelogs, releases, or deploys done by hand. → script them.
25. **Merge waits.** Changes sit after checks pass. → auto-merge, or a smaller set of required checks. Report review waits; changing who must review is the user's call.
26. **Update noise.** Each dependency update opens its own change and its own full run. → group them.

### When the reviewers return

1. Re-check each finding against its evidence. Drop any finding without a measured number.
2. Merge findings that two reviewers both reported, and keep the larger measured saving, not the sum.
3. If a reviewer failed or returned nothing, run it once more; if it fails again, say which area was not reviewed.
4. Combine the five measurement tables into one: stage, how long it takes, how often it runs, total minutes per week. Show it, then one line naming the biggest bottleneck.

## Step 3 of 5: Suggestions

Write one numbered list, numbered across all groups. Each suggestion gives:

- the number and a short title,
- the evidence: the measured number and the file or run it came from,
- the change, specific enough to apply (the exact trigger, key, command, or line),
- time saved, in minutes per week, as duration × frequency,
- risk, in one clause: what could now slip through, or "none".

Group by area, highest time saved first within each group: **CI workflows**, **Tests and checks**, **Local loop**, **Agent sessions**, **Path to merge**. Show at most 5 suggestions per group in chat; if a group has more, put the rest in the next question batch rather than dropping them.

Lead with one line of totals, for example "14 suggestions; applying all would save about 95 minutes a week, 60 of them from suggestion 1."

After the grouped list, show one table of every suggestion, sorted by time saved, largest first. This table is the full list, so the 5-per-group limit does not apply to it. Keep each suggestion's number from the grouped list. Columns:

| # | Suggestion | What changes | Time saved | Risk |
| --- | --- | --- | --- | --- |
| 3 | Skip CI on docs-only changes | Add a path filter to the test workflow | 60 min/week | None |

Keep "What changes" to one short phrase. Give time saved in minutes per week, and end the table with a total row.

If there are no suggestions, say so in one line, show the measurement table, and stop.

## Step 4 of 5: Ask which to apply

Ask using the question tool: `AskUserQuestion` in Claude Code, or the tool's equivalent, plain text only if there is none. Ask one multi-select question per group, with each suggestion's number and title as an option and its time saved and risk in the option description. Put the suggestion that saves the most time first in its group and mark it "(Recommended)". If a group has more options than the tool allows per question, split it across questions ("CI workflows, 1 of 2").

The user must also be able to answer in free text: a list of numbers, "all", "all in <group>", or "none". Without a question tool, ask for the numbers in one plain-text message.

If the user picks none, stop with the measurement table and no edits.

## Step 5 of 5: Apply and verify

1. **Apply each picked suggestion**, exactly as listed. Picks that touch different files can go to parallel sub-agents, one per file set; two picks that touch the same file go to the same one.
   - **Removing a test or check:** remove only what was picked, and say in the report what it used to guard.
   - **Required checks:** if a change means a required check will no longer report, say so and give the user the branch-rule change to make. Do not weaken branch rules yourself.
   - **Instruction-file rules:** add the fewest words that state the rule. If the `audit-agent-files` skill is available and several rules are going in, suggest running it afterward.
   - **Agent settings** may live outside the repo. Edit them only if picked, and say so in the report.
2. **Verify**, after every edit is in.
   - Re-time every local command that changed, one at a time, the same way the local-loop reviewer did.
   - Lint the workflow files if the project has a workflow linter, and run the project's validate, lint, and test commands once.
   - CI changes only prove themselves on a real run. Say which run will show the gain and what duration to expect.
3. **Report.** Lead with the estimated time saved by the changes that were applied, in minutes per week, next to the total that was on offer, for example "Applied 9 of 14: about 70 minutes a week saved, of 95 possible." Add up the applied suggestions' estimates, and where a re-timed command gave a real before and after, use that number in place of the estimate. Say how much of the total is measured and how much is still an estimate waiting on a real CI run. Then:
   - **Applied:** each by number with before and after times, at most 5 per group, the rest summarized as a count.
   - **Not yet measured:** changes that need a real CI run to confirm.
   - **Skipped:** the numbers not picked, in one line.
   - **Outside the repo:** any settings or branch rules changed or left for the user.

   End with one next action: push a small change and compare the CI run time with the number in the measurement table.

Never commit, stage, or push. Leave every edit for the user to review in the diff.

If the `i-have-adhd` skill is active, its rules take precedence.
