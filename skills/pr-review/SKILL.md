---
name: pr-review
description: Review a PR that is ready for review and end with VERDICT PASS or FAIL, plus the list of must-fix items when it fails. Runs unattended, so it fits a cloud routine.
disable-model-invocation: true
argument-hint: "[pr-number] [--no-post]"
---

# PR review

Decide whether one PR is ready to merge. Every finding is either **must-fix**, meaning it fails the PR, or **advisory**, meaning it never changes the verdict. A must-fix finding is **proven**: a failing check, a quoted spec line the diff misses, a run that shows wrong behavior, or a cited repo rule the diff breaks.

Run unattended. Nobody is there to answer questions, so resolve every gap yourself and name the assumption in the report.

Talk to GitHub only through `gh api` REST calls. Claude cloud sessions block GitHub GraphQL, which `gh pr` and `gh issue` use.

## 1. Pin the PR

- The PR is the number in `$ARGUMENTS`. Otherwise it is the open PR that contains `HEAD`, found with `gh api "repos/{owner}/{repo}/commits/$(git rev-parse HEAD)/pulls" --jq '.[] | select(.state == "open") | .number'`. This covers a run a PR event starts, which begins at the PR's head commit and may have no branch checked out. Otherwise it is the open PR for the current branch (`gh api 'repos/{owner}/{repo}/pulls?head={owner}:<branch>&state=open'`). With no PR at all, review the current branch against the default branch's merge base, and skip posting.
- Read it: `gh api 'repos/{owner}/{repo}/pulls/<n>'`. Its `base.ref` is `<base>` and its `head.sha` is `headRefOid` below.
- Review the PR's head commit without touching the user's checkout. Run `git fetch origin <base> pull/<n>/head`. If `HEAD` is already `headRefOid` and the tree is clean, review in place. Otherwise run `git worktree add --detach <scratchpad>/pr-<n> <headRefOid>` and work there, installing dependencies the way the repo's docs or lockfile say.
- A new worktree has no env file. Build one from the `.env.example` at `headRefOid`: take each variable it lists from the main checkout's `.env`, and for one the main `.env` lacks, take the non-secret value `.env.example` gives. The main checkout's `.env` follows today's code, so a copy of it can fail the PR's checks on variables the PR's code still needs.
- The diff is `git diff origin/<base>...<headRefOid>`, and the commit list is `git log --oneline origin/<base>..<headRefOid>`.

Done when the diff is non-empty and you hold the PR body, the diff command, and the review directory.

## 1b. Review state (read before reviewing, write after reporting)

Keep `<scratchpad>/pr-<n>-review-state.json` across runs of this skill for the same PR. It is the memory that stops a re-review from redoing a full review. Shape: `{repo, pr, baseRef, lastHeadSha, verdict, rounds, findings: [{title, file, line, status: open|resolved, firstSha, lastSha, roundsOpen}], checks: [{cmd, sha, result}], commentUrl}`.

- Load it here when it exists. With `--force` in the arguments, ignore it and do a full review.
- If `lastHeadSha` equals the current `headRefOid` and a verdict is stored, do not rerun checks or subagents and post nothing: reply with the stored verdict, the stored comment URL when there is one, and `unchanged since <sha>; rerun with --force to review again`.
- Reuse the step 1 worktree and its installed dependencies when the lockfile at `headRefOid` matches the one at `lastHeadSha` (compare `git diff <lastHeadSha>..<headRefOid> --name-only`); skip the reinstall in that case. Otherwise install as step 1 says.
- In step 4, pass the open findings from state to both subagents and require a verdict per item at `headRefOid`: resolved or still open, with evidence.
- In step 5, mark a finding resolved only when you verified the fix at `headRefOid`; increment `roundsOpen` for each item still open. A Required item still open after 2 rounds, or a new must-fix of a class already fixed once, fails the premise test: the report names the repeated class and its fix proposes the structural change, not another patch.
- In step 6, after posting, write the state file with the new `lastHeadSha`, verdict, findings, check results keyed by sha, and the comment URL. Done when the state file exists and matches what you posted.

## 2. Gather the contract

Read the rule and validation files as they are at `headRefOid`, in the review directory. A rule added to the base branch after the PR's commit doesn't apply to it.

- **Spec**: every `#N` that the PR body or commit messages close (`Closes #N`, `Fixes #N`) or name as the work item. Read each one with `gh api 'repos/{owner}/{repo}/issues/<N>'` and its comments with `gh api 'repos/{owner}/{repo}/issues/<N>/comments' --paginate`. Its acceptance criteria are the spec. With no issue, the PR body's stated goal is the spec, and the report says so.
- **Jira spec**: every Jira key (`CDB-900`, `FEAT-186`, `LEADERMES-18079`) in the branch name, the PR title, the PR body, or the commit messages. Call `getAccessibleAtlassianResources` first and pass the `id` it returns as `cloudId` to `getJiraIssue`, fetching the description and comments. Never pass a site URL or an ID from memory. A Jira ticket is spec the same way an issue is. When the ticket can't be read, use the criteria a previous `pr-review` report quoted from it, and the report says which source it used.
- **Sort the spec items**: split them into **criteria**, which the diff can meet or miss (a behavior, a value, a screen), and **process tasks**, which only a person can do (reproduce on a real store, get sign-off, check production data). Only criteria decide the verdict. An item the PR body explicitly defers to later work is not a miss. It goes under "Optional", and the report names the deferral.
- **Rules**: `AGENTS.md`, `CLAUDE.md`, `CODING_STANDARDS.md`, `CONTRIBUTING.md`, and every doc they point to that covers the changed files.
- **Required validation**: the repo's table or list of checks each kind of change needs (in `teach` it is `docs/agents/change-protocol.md` §5). With none written, use the `package.json` scripts that typecheck, lint, and test.
- **Product intent**: plan and context docs for this work, such as `docs/plans/<ticket>*`, `CONTEXT.md`, and ADRs. Look in the main checkout too, because plan docs are often git-ignored (check `.git/info/exclude`) and so missing from the worktree. Note the release flags that gate the changed code and whether each is on in production. These decide whether a path is reachable and whether a behavior is intended.
- **Real data shapes**: the fixtures, seed data, mocks, and types that show what config or saved data production can hold. A shape that appears there is reachable, even when you can't see a tenant's real config.

Done when you can name the spec, the rule files, the required checks for this diff's change types, and the plan docs and flags you found (or "none").

## 3. Run the checks

Run every required check that can run here, once, in the review directory. Record the command, the exit code, and the failing lines.

When a test fails in a file the PR doesn't change, run that test alone twice. If it passes both times, it is **flaky**: the check counts as passed, and the Checks table names the flaky test. A test that fails again, or a failing test in a file the PR changes, fails the check.

A check that needs something this session lacks, such as Docker, a running app, a live model, or the `verify-*` skill's setup, counts as **evidenced** when the PR body shows its result: the command and its output, or a written proof that names the screen or path it drove, what it saw before and after the change, and the value it read back. Screenshots stay in the session that took them, so a proof without them still counts when it gives those three. Record which checks were evidenced and which were neither run nor evidenced.

Done when every required check is **passed**, **failed**, **evidenced**, or **missing**.

## 4. Review in parallel

Spawn two `general` subagents in one message, foreground (OpenCode: `agent: general`; Claude Code: `general-purpose`). Before spawning, confirm each model id against the models listing; never guess a vendor slug and never pass a bare `sonnet`/`opus` in OpenCode. Give each one the review directory, the diff command, the commit list, the check results from step 3, and its brief below. Each brief ends with: "Report under 400 words. For each finding give a title, `file:line`, the evidence, the fix, and whether you claim it is must-fix. No findings is a valid result."

- **Spec and rules** (mid-tier model: OpenCode full `providerID/modelID` for a mid-tier code model, or omit `model` to inherit). Pass the spec text and the rule files. "First, list each acceptance criterion the diff misses, covers only partly, or implements wrongly, quoting the criterion and the hunk. Then list each place the diff breaks a written rule, citing the file and the rule, and skip what the step 3 checks already enforce. List behavior the spec didn't ask for, and code smells, naming, and structure you would change, as advisory."
- **Bugs** (strongest available model: OpenCode full `providerID/modelID` for your strongest model, or omit `model` to inherit the parent). Pass the PR's stated intent, the plan docs, and the release flags. "Break this change: wrong output, a crash, a regression in code that calls the changed code, a race. Check these in particular: data that the old code or its forms let users save but the new code can't read; a missing or empty scope (store, tenant, user ID) that makes a query match or change other stores' rows; a double click or retry on a create or duplicate action; a failed read that sends 0, null, or stale values downstream; a tool or endpoint that reports success when it failed; an endpoint that changes data without auth; other paths that have the same problem the PR says it fixes; and a deploy-order, migration, or backfill step the PR needs but doesn't state. When a finding comes from a pattern (a map that keeps only the last row, a caller that reads an empty result as zero) or from a contract the PR changed (a new return shape, a new default), search the whole repo for every other place with that pattern and every caller of the changed code, and report them all in one finding. A later review must not be the first to find one of them. Compare the changed code with its behavior on the base branch: when the base behavior was right and the PR's is wrong for a data shape in the fixtures, seed data, or types, that is a regression a user can reach. For each finding, give an impact line: who reaches it (user action, API-key client, cron, webhook, MCP tool), how, and the worst outcome. For a UI finding, the impact line gives the clicks in the app that show the bug, in order, so the author can see it themselves. Prove each finding with a run against the real code: a failing test, a repro script, or command output. Put temporary test files in the review directory and delete them before you report. A finding you could only trace by reading counts when you give the concrete input, the path through the code, and why no run was possible here."

When the tool rejects a `model` anyway, drop it, spawn again, and note this in the report. Never retry a rejected value.

Done when both reports are in.

## 5. Verify

Check every finding you will report yourself, advisory ones included:

- Re-read the cited lines at `headRefOid`, and correct the `file:line` when it is off. For an advisory finding, this check is enough.
- Rerun the repro command and compare its output with the report.
- Find the quoted criterion or rule in its source.

Before you keep a bug as must-fix, check its path against the plan docs and release flags from step 2. A path behind a flag that is off in production, or a behavior a plan doc says is intended, is advisory, and its line names the flag or doc.

For each must-fix finding from a pattern or a changed contract, rerun the repo-wide search yourself and add any place the subagent missed. When this PR has had two or more earlier `pr-review` reports that failed it on the same kind of bug, the finding's fix proposes a structural change that makes every caller handle the case (a typed result, a required parameter), not another patch.

Keep a finding as must-fix when the evidence holds and it meets the verdict rule below. Move it to advisory when it holds but misses the rule. Drop it when the evidence doesn't hold, and count it under "Dropped" with the reason. Merge findings that share a root cause.

Done when every finding you report cites lines you re-read, and every must-fix finding carries evidence you confirmed yourself.

## Verdict rule

**FAIL** when any one of these holds; otherwise **PASS**:

1. A required check **failed** or is **missing**.
2. A criterion (step 2) from a linked issue or Jira ticket is missed, partly done, or done wrongly. A process task never fails the PR: it goes under "Needs author confirmation".
3. A proven bug or regression that breaks the spec or the PR's stated behavior on a path a real user can hit in normal use. Name that path in the finding. A change from correct behavior on the base branch to wrong behavior, for a data shape in the fixtures, seed data, or types, is such a regression.
4. A proven bug that any production caller can trigger (a user action including a double click, an API-key client, a cron, a webhook, a live MCP tool) whose worst outcome is one of the following. How rare the timing or input is doesn't matter.
   - Data loss, corruption, or a change to another store's or tenant's data.
   - Wrong values sent to an outside system or partner, or a tool that reports success when it failed.
   - An endpoint that reads private data or changes data without auth.
   - A crash or 500 on data the old code or its forms let users save, unless a read-only query or the PR body shows production has no such rows.
5. An incomplete fix: the PR says it fixes a problem, and another reachable path in the same code still has it.
6. A deploy-order, migration, backfill, or config step the PR needs that the PR body doesn't state. Stating it in the body resolves the finding.
7. A broken written repo rule, including a weakened lint rule, test, or quality setting without the documented reason the rules ask for.

A bug that rules 3–6 don't cover, such as one that needs unusual timing or input and whose worst outcome is the behavior before the PR, is advisory, and its line says so.

Everything else is advisory: smells, naming, extra scope that breaks nothing, a PR body with no linked issue that claims more than the diff does (rule 3 still fails behavior the body promises and the diff breaks), a risk that needs a future change to matter, and a check you'd add beyond what the rules require.

The report has exactly two lists, so the author knows what they must do:
- **Required**: every must-fix finding, and nothing else. The PR fails while one of these is open. "Required" never holds an advisory finding, however cheap its fix.
- **Optional**: every advisory finding, at most six, real defects first (impact and fix), then naming, structure, scope, and tests you'd add. The author can merge without touching any of them.

## 6. Report

Write the report in this shape. The first line is the verdict, so a reader or a script can find it.

```markdown
<!-- pr-review -->
**VERDICT: FAIL**

**Fix <N> items before merge.** <One sentence: what the PR sets out to do and whether it does.>

## Required
1. **<title: the wrong behavior, in words a user would notice>** (`path/to/file.ts:42`, rule <n>)
   <What is wrong, in one or two sentences.> **Impact:** <who reaches it, how, worst outcome; for UI, the clicks that show it.> **Evidence:** <the failed command and its output, the quoted criterion, the repro output, or the cited rule.> **Fix:** <the change that resolves it; for a pattern, every place to change, as a list of `file:line`.>

## Needs author confirmation
- <a process task from the ticket, and what the author should confirm in a PR comment. Leave this section out when there is none.>

## Optional
None of these blocks the merge.
- **<title>** (`file:line`). <Impact.> **Fix:** <change>.

## Checks
| Check | Result |
| --- | --- |
| `pnpm check` | passed |
| verify-teach proof | missing: needed for a user-visible change, not in the PR body |

Reviewed `<short headRefOid>`. Spec: <#N, Jira key, or "PR body">. Context: <plan docs and flags read, or "none">. Dropped: <count and reason, or "none">.
```

Keep each Required item to the one paragraph above, with no sub-bullets other than the list of places to change. Keep the whole report under 5,000 characters: cut Optional before you cut Required.

For **PASS**, the second line is `**Nothing is required.** <the one sentence>`, and "Required" says `None.`. With no advisory findings, "Optional" says `None.`.

Post the report unless `$ARGUMENTS` has `--no-post` or step 1 found no PR. Always post a new comment with `gh api 'repos/{owner}/{repo}/issues/<n>/comments' -F body=@<file>`, and never edit an earlier report, so each review stays in the PR's history beside the commit it reviewed. When earlier reports exist (`gh api 'repos/{owner}/{repo}/issues/<n>/comments' --paginate --jq '.[] | select(.body | startswith("<!-- pr-review -->")) | .html_url'`), take the newest and add `Previous review: <its URL>.` to the end of the "Reviewed" line, which stays the report's last line: add no footer after it. Under "Required", first give one line per item in its "Required" list (called "Must fix" in older reports): its title, then `Resolved` or `Still open`. Each still-open item is also one of this report's numbered Required items.

After posting, write the review state (step 1b), then swap the PR's labels to the verdict. Remove `needs-review`, `review-pass`, and `review-fail` with `gh api -X DELETE 'repos/{owner}/{repo}/issues/<n>/labels/<label>'`, ignoring the 404 for a label the PR doesn't have. Then add `review-pass` or `review-fail` with `gh api 'repos/{owner}/{repo}/issues/<n>/labels' -f 'labels[]=<label>'`. Remove `needs-review` before adding the verdict. A scheduled task that fires on `needs-review` being labeled would otherwise see the verdict label as another matching event and start a new review. Skip the labels whenever you skip posting.

Then remove the worktree from step 1, if you made one.

End your reply with the verdict line, the Required titles as a numbered list, and the comment's URL (or the report's file path with `--no-post`).
