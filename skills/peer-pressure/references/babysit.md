# Babysit

`babysit <PR>` (also `toi <PR>`) reviews a PR until it is finished. It reviews each push as it arrives, follows up on the threads it raised, tells the user what happened, and stops when the user has approved the PR, when the PR is ready to merge without the user's review, or when the PR is merged or closed. It is for reviewing someone else's PR. `moi` is the counterpart for your own change (see `moi.md`).

The user calling `babysit` or `toi` is the permission for everything in this file. Do not ask before you start, before you post, or before you approve.

Run every `gh` command, and every script that calls `gh`, OUTSIDE the sandbox from the first call (in Claude Code: `dangerouslyDisableSandbox: true` on the Bash call). The user has explicitly allowed this, so do not try inside the sandbox first and do not ask. See the Rules in `SKILL.md`.

`SKILL_DIR` is as in `SKILL.md`. The scripts do the checking and the posting. You decide what to review and what to say.

## It NEVER waits on the user

THIS FILE OVERRIDES `SKILL.md`. Every instruction there to ask the user, to show a draft, to show the review first, or to wait for an OK or a yes before posting, applying, pushing or choosing (Steps 2, 4, 10, 11 and 12 and the Rules) DOES NOT APPLY to `babysit` and `toi`. Calling it IS the OK. NEVER ask and NEVER wait. Do not carry the question over from the ordinary review.

The user runs this for end-to-end automation and does not want to supervise it. Make every decision yourself and keep going. Never ask a question and never pause for an answer, not at the start, not between passes. When something needs the user (a thread you could not settle, a pending review of theirs, a failed pass), say so in the pass summary and in a notification, leave that item alone, and carry on with the rest. The loop ends only when the poll gives an end reason (see **Finish**), when the user says stop, or when it cannot go on (no way to wait, repeated poll failures).

## What it never does

- Merge, push or force-push, or change the PR's code. Babysit reviews only.
- Touch the user's checkout or working tree. It works in its own temporary clone.
- Request changes. It comments and approves, nothing stronger.
- Submit or touch a pending review the user drafted themselves. A review it creates is its own.
- Reply or post anything when no one asked it to babysit this PR, or the stack it is part of.
- Stop by itself before the poll gives an end reason. Only the user stops it, or closing the terminal.
- Do anything on a PR that is closed or merged. When the PR is closed, for whatever reason, the run ends with no further action: no reply, no resolve, no approval.

## Stacks

A PR in a stack is NEVER reviewed alone unless the user passed `--single`. The request may also name several PRs (numbers or URLs). They are the stack's PRs, so do not start one run per PR.

1. After the repo check in **Start** step 2 and before the state init, run `"$SKILL_DIR/scripts/find-stack.sh" <number> "$REPO_ROOT/.peer-pressure/stack-scan"` from the repo, with any PR of the request. The top PR is the last number in `STACK_PRS`: rule 2 builds `BABYSIT_DIR` from it. If `STACK_SIZE` is 1 or `--single` was given, `STACK_MODE=single` and the rest of this file applies as written. Otherwise `STACK_MODE=stack`. If the request names PRs that `find-stack.sh` does not list, say so in one line and review the stack it found.
2. Keep one `BABYSIT_DIR` for the whole stack: `$REPO_ROOT/.peer-pressure/babysit-stack-<top PR number>`. Inside it, each PR has its own state directory `pr-<number>/` (`babysit-state.sh "$BABYSIT_DIR/pr-<number>" init <number> <owner/repo>`). Run the poll and the thread pass for every PR in the stack, bottom to top, against its own directory (`babysit-poll.sh <number> "$BABYSIT_DIR/pr-<number>"`). The clone from `workdir.sh` is made for the top PR, which holds the whole stack's code. Every `workdir.sh` call in stack mode (`path`, `create`, `sync`, `remove`) uses the top PR's number and state directory `$BABYSIT_DIR/pr-<top>`, not `$BABYSIT_DIR`, including the `remove` in **Finish**.
3. The loop ends when every PR of the stack has an `END_REASON`. A PR that ends early (merged, closed, approved) drops out and the rest carry on. Poll only the PRs that are still open. **Wait in stack mode:** `babysit-wait.sh` watches one PR, so in **The loop** step 2 run one `babysit-wait.sh <number> "$BABYSIT_DIR/pr-<number>" --interval <INTERVAL>` in the background for each open PR that is not held back (rule 4), because a held PR keeps returning `review` and its waiter would return at once, and when the first returns, stop the other waiters (in Claude Code, `TaskStop`) and go back to step 1. If you cannot run in the background, poll every open PR once per `INTERVAL` with one sleep between rounds, in place of `babysit-wait.sh`.
4. **Review pass in stack mode.** Run it when any PR's `ACTION` is `review`. Do not use `babysit-delta.sh`. First run `"$SKILL_DIR/scripts/workdir.sh" sync "$BABYSIT_DIR/pr-<top>"` to bring the clone to the current head. Then, for each PR whose `ACTION` is `review`, run `git -C "$WORKDIR" merge-base --is-ancestor <that PR's HEAD_SHA> HEAD`. When it exits non-zero (also when the commit is missing from the clone), that PR has a push the clone does not contain: hold it back until the top PR is restacked, leave its state unchanged, leave it out of the "Only these PRs changed" list below, and name it in the pass line ("#<n> held, restack needed"). If every PR whose `ACTION` is `review` is held back, skip the rest of this review pass, still do rule 5 for the open PRs that are not held back, and then go to the wait. Run every `git` and `gh` command and every script from `WORKDIR`, and wherever Steps 2 to 8 of `SKILL.md` give the repository to read, give `WORKDIR`, not the user's checkout. Run Step 2 of `SKILL.md` for the whole stack, with `SESSION_DIR="$BABYSIT_DIR/pass-<pass>"`, where `<pass>` is the highest `pass` among the open PRs' states plus one. On every pass run `"$SKILL_DIR/scripts/find-stack.sh" <any open PR of the stack> "$SESSION_DIR"` first, because `stack-context.sh` needs `$SESSION_DIR/stack.json`, then `"$SKILL_DIR/scripts/stack-context.sh" "$SESSION_DIR"`. Use the stack from this run, not the one from rule 1: a PR that merged or closed since then is no longer in it. Then Steps 3 to 8 with `STACK_PREAMBLE` for the whole stack, `PRIOR_PREAMBLE` always set (the threads of all PRs are in `prior-review.md`) and `build-report.sh ... --min-urgency "$MIN_URGENCY"`. Run `assign-prs.sh "$SESSION_DIR"` before `build-report.sh`. A finding with `"pr": null` is on code no PR added, so give it to the top PR: `jq --argjson top <top> '.findings |= map(.pr //= $top)' "$SESSION_DIR/scored.json" >"$SESSION_DIR/scored.json.tmp" && mv "$SESSION_DIR/scored.json.tmp" "$SESSION_DIR/scored.json"`. Post it there like any finding. Run `assign-prs.sh "$SESSION_DIR" --split --min-urgency "$MIN_URGENCY"` after `build-report.sh`, as Step 8 says but with the urgency filter. On the first pass this reviews everything. On later passes add to the preamble: "Only these PRs changed since the last pass: <list>. Report findings in the other PRs only when a change in these PRs breaks them." Then write `pr-<number>/threads.json` for each PR with findings, as in Step 12 of `SKILL.md` for a whole stack (without the preview and the question).
5. **Thread pass in stack mode.** Do the **Thread pass** below for each open PR on its own: its own `ownThreads` and `newReplies`, its own `actions.json` at `$SESSION_DIR/pr-<number>/actions.json`, its own `babysit-post.sh` call and its own state update (`lastReviewedSha` is that PR's head). Use `SESSION_DIR` as in rule 4, also on a respond pass, and run `mkdir -p "$SESSION_DIR/pr-<number>"` for each PR before you write its `actions.json`. Run the `set` that records the pass against `$BABYSIT_DIR/pr-<number>`, not `$BABYSIT_DIR`. Check each PR is still `OPEN` before posting to it. Skip a PR held back in rule 4: no replies, no resolves, no approval and no state update for it in this pass.
6. **Approve in stack mode.** The conditions in **Approve** apply per PR. Also hold the approval of a PR until every PR below it in the stack has no open finding of yours, because a fix in a lower PR can change the PR above. Approve bottom to top. Read `approvedSha` with `babysit-state.sh "$BABYSIT_DIR/pr-<number>" get approvedSha`.
7. Notifications and pass lines are per pass, not per PR: one line with the pass number, the PRs reviewed, findings posted per PR, held back, replies, resolves and approvals.

## Start

0. Read **Stacks** above first. In stack mode its rules replace the single-PR directory layout and review pass below.
1. Parse the request: `babysit <number>` (or several PR numbers or URLs of one stack), with optional `--single` and `--interval SECONDS` (default 60) and `--min-urgency insist|ask|author|optional` (default `ask`). A babysit run posts only findings at that urgency or above, so there are no nitpicks. Keep the values as `INTERVAL` and `MIN_URGENCY`.
2. Check the repo as in Step 2 of `SKILL.md`. Set `BABYSIT_DIR="$REPO_ROOT/.peer-pressure/babysit-pr-<number>"` (it is already excluded from git) and run `"$SKILL_DIR/scripts/babysit-state.sh" "$BABYSIT_DIR" init <number> <owner/repo>`. If the state already existed, tell the user you are resuming and from which pass.

   The state and the session files stay in `BABYSIT_DIR`, in the user's repo, so that a closed terminal does not lose them. The code is read in a temporary clone: if `"$SKILL_DIR/scripts/workdir.sh" path "$BABYSIT_DIR"` prints a directory, reuse it. Otherwise run `"$SKILL_DIR/scripts/workdir.sh" create <number> <owner/repo> "$BABYSIT_DIR" --read-only`. Keep `WORKDIR`. It is the PR's head, checked out detached. The user's own checkout can be on any branch and in any state.
3. Run `"$SKILL_DIR/scripts/babysit-poll.sh" <number> "$BABYSIT_DIR"`. If `ACTION` is `done`, go to **Finish** now: a PR that is closed, merged, already approved by the user or already ready needs no run. If `VIEWER` equals `AUTHOR`, say that babysit reviews other people's PRs and stop.
4. Do not write to `~/memory/`. The state file is the record.
5. Say one line and go on: "Babysitting PR #<number>. I review each push, post findings (<MIN_URGENCY> and above) and replies, resolve my threads when the fix is in, and approve when there is nothing to raise. I never merge, push or request changes. Tell me to stop at any time." Do not wait for an answer. Calling `babysit` covers this PR, or the PRs of its stack, for this run, and not another PR. In stack mode say "Babysitting the stack #<a>, #<b>, #<c> (bottom to top)." in place of "Babysitting PR #<number>.", with the rest of the line as is.

## The loop

Repeat until `ACTION` is `done` or the user says stop.

1. Poll: `"$SKILL_DIR/scripts/babysit-poll.sh" <number> "$BABYSIT_DIR"`. Keep the output and `poll.json`. Follow `ACTION`:
   - `done`: go to **Finish**.
   - `review`: do a **Review pass**, then a **Thread pass**.
   - `respond`: do a **Thread pass**.
   - `idle`: go to step 3.
2. Wait: run `"$SKILL_DIR/scripts/babysit-wait.sh" <number> "$BABYSIT_DIR" --interval <INTERVAL>` and go back to step 1 when it returns. It returns when something changed, after 30 minutes, or after five failed polls (`WAIT=error`: tell the user and keep trying every few minutes).
   - If you can run a command in the background, run it there, so that you are called again when it exits. Do not poll its output.
   - If you cannot, run it in the foreground with `--max` below the host's command time limit.
   - If you cannot wait at all, do one pass, tell the user the run is not continuous here, and stop.

Notify the user with the host's notification tool when there is one, and always print the line in the terminal. Notify when: a pass posted something, you approved, a thread needs the user's decision, a pass failed, and the run ended.

## Review pass

Review what changed since the last review, not the whole PR again. Run every `git` and `gh` command and every script from `WORKDIR`, so that `gh` resolves the PR's repo. Wherever Steps 3 to 8 of `SKILL.md` give the repository to read, give `WORKDIR`, not the user's checkout.

1. `SESSION_DIR="$BABYSIT_DIR/pass-<pass>"`, where `<pass>` is the `pass` value in the state plus one. Run `"$SKILL_DIR/scripts/workdir.sh" sync "$BABYSIT_DIR"` to bring the clone to the current head. Then, from `WORKDIR`, run `"$SKILL_DIR/scripts/babysit-delta.sh" <number> "$BABYSIT_DIR" "$SESSION_DIR"`. Keep `DELTA` and `FROM_SHA`.
   - `none`: nothing to review. Go to the **Thread pass**.
   - `full`: the first pass, or the branch was force-pushed. Review the whole PR and say which.
2. Follow Steps 3 to 8 of `SKILL.md` with `input.txt` as the change, with these differences:
   - `PRIOR_PREAMBLE` is always set, because your own threads exist. Do not report again what is already open or resolved.
   - For an incremental delta, add to the preamble: "This is the change since commit <FROM_SHA>. Review only this change. Code outside it is out of scope unless this change breaks it."
   - In Step 8, run `build-report.sh "$SESSION_DIR" --min-urgency "$MIN_URGENCY"`. Keep how many findings were held back.
3. If the report has findings, follow Step 12.1 of `SKILL.md` to write `<SESSION_DIR>/threads.json`, with the delta as the diff. Do not post yet. The **Thread pass** posts everything once. Skip Step 12.2 to 12.4: there is no preview and no question.

If the pass fails, do not advance the state. The next poll tries again. After two failures on the same head, note it in the notification and keep watching for a new push.

## Thread pass

Before you post anything, check that the PR is still open: `gh pr view <number> --json state --jq .state`. If it is not `OPEN`, post nothing and go to **Finish**.

Look at the threads in `poll.json`: `ownThreads` (threads you or the user raised that are still open) and `newReplies`. Read only those, and the code at the head they point to.

For each own thread, decide from the code, not from what anyone says:

- **Fixed.** The problem is gone at the head. Reply in one short line that names the commit (`Fixed in <short sha>.`), and add the thread to `resolve`.
- **The author gave a reason.** Check the reason against the code. If they are right, reply in one line that you agree, and resolve. If they are wrong, reply once with the evidence and leave the thread open.
- **Still disagreeing after two of your replies.** Do not reply again. Note it in the pass summary and the notification, leave the thread open, and go on.
- **A question you can answer from the code.** Answer it in one or two sentences. If you cannot, leave it, note it in the pass summary and go on.
- **Not fixed and no reply.** Leave it.

New top-level comments from others are not yours to answer. Mention them in the pass summary.

If the user has a writing-style skill, load it before drafting any reply or finding and write in the user's voice. Replies are short and plain. Do not thank, apologise or summarize.

**Approve.** When the review has nothing to raise and the PR still needs a review from the user or the user's team, approve the PR. That means all of these hold after this pass: `needsMyReview` in `poll.json` is `true` (when it is `false`, do not approve: the required approvals are in, and the next poll ends the run as `ready`), `threads.json` is empty or absent, every own thread is resolved (those in `resolve` count), the PR is not a draft, `CI` is not `failing`, the head is the one you reviewed (`lastReviewedSha` will equal `HEAD_SHA`), and `babysit-state.sh "$BABYSIT_DIR" get approvedSha` is not `<HEAD_SHA>`. Then add `"approve": "<message>"` to the actions. The message is short, in the user's voice: `LGTM` or `✅ Looks good`, with at most one plain line about what the PR does. Never an empty message. Never approve in the same pass that posts new threads.

Then write `<SESSION_DIR>/actions.json` as `babysit-post.sh` describes: `summary` and `threads` from `threads.json` when the review pass wrote one, plus `replies`, `resolve` and `approve`. On a respond pass there is no review pass, so use `SESSION_DIR="$BABYSIT_DIR/pass-<pass>"` the same way and create it. Post it, with no preview. New threads go out as one review of type comment, replies and resolves take effect at once:

```bash
"$SKILL_DIR/scripts/babysit-post.sh" <number> "$SESSION_DIR/actions.json"
```

If it exits 1, show `FAILED` and the error, and do not advance the state. If `approve` was set and the output says `APPROVED=false`, the viewer has a pending review of their own. Tell the user once that you did not approve because of it, and do not retry on this head.

When it succeeds, record the pass. When `APPROVED=true`, also set `approvedSha=<HEAD_SHA>`:

```bash
"$SKILL_DIR/scripts/babysit-state.sh" "$BABYSIT_DIR" set lastReviewedSha=<HEAD_SHA> lastSeenAt=<POLLED_AT> pass=<pass>
```

`POLLED_AT` is from the poll that started this pass, so activity that arrived during the pass is seen in the next one. Say one line: the pass number, the range reviewed, how many findings were posted, how many were held back, how many replies and resolves, and whether you approved.

## Finish

The poll's `END_REASON` says why the run is over. Say it in one line, with the number of passes, comments and resolved threads, and do not start another wait:

- `merged` or `closed`: say which. Take no other action: nothing is posted, replied to, resolved or approved.
- `approved`: the user's latest review is an approval. It may be one you posted in the last pass, or the user's own. The job is done.
- `ready`: the PR has the approvals the repo requires, from others, and nothing is needed from the user or the user's teams. CI is passing, nothing is open and the last push was reviewed. The job is done. Do not approve.
- `not-needed`: the PR only waits for reviewers other than the user and the user's teams. Nothing is left for you to do, so the run ends. Say that the PR is not ready to merge yet and who it waits for (`reviewRequests`).

Whenever the run ends, also when the user says stop, run `"$SKILL_DIR/scripts/workdir.sh" remove "$BABYSIT_DIR"` (in stack mode, `"$BABYSIT_DIR/pr-<top>"`). It deletes the clone only when that loses nothing. If it prints `KEPT`, tell the user the directory and the reason. Then stop.

## Resume

Running `babysit <number>` again continues from `state.json`. If the PR has ended in the meantime, the first poll says so and the run finishes at once. The clone from the earlier run is reused when it is still there, and made again when it is not.
