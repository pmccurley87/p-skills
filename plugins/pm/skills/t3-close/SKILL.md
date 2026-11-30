---
name: t3-close
description: "Close out a T3 Code thread: check whether anything is left to do on the work in this thread, and if so list it instead of closing. When nothing is left, mark the paired Jira ticket Done (if there is one) and settle the thread; with the word 'announce' in the request, first post one release line to #project-management unless this change was already posted there. Use when the user says close, wrap up, settle or finish this thread or worktree (e.g. 't3-close', 't3-close announce', 'create-jira and t3-close announce')."
---

# Close a T3 thread

Finish the work in the current thread cleanly. The order is fixed: **check → (report and stop) or (announce if asked → Jira Done → settle)**. Never post, close a ticket or settle while anything is left to do.

## 0. Read the request

- **Announce flag:** post to Slack only when the user's request contains the word `announce` (any case, e.g. `t3-close announce`, "close and announce"). Otherwise never post, even if the work was never announced.
- **Paired ticket:** the Jira key from the request, the start of the thread title (where `create-jira` puts it), the branch name or the PR title. Never guess or search for one. When the user asks for `create-jira` in the same request, run that skill first; its ticket is the paired ticket.
- **Config:** read `slackChannelName`, `slackChannelUrl` and `jiraSite` from `~/.claude/pm-jira-complete.json` (shared with `pm-jira-complete` and `create-jira`). If a needed value is missing, ask once and write it. Never guess a channel.

## 1. Check what is left

Collect evidence; do not assume. Check every item that applies to this thread's work:

| Check | How | Left to do when |
| --- | --- | --- |
| Uncommitted work | `git status --porcelain` in the thread's worktree or checkout | any output |
| Unpushed commits | `git log @{u}..HEAD` (or compare with the remote branch) | commits not on the remote |
| Work not merged | the PR's state (`gh pr view --json state,mergedAt,url`); for squash merges, compare the changed files with the target branch tip (`git diff HEAD origin/<target> -- <files>`) | PR open, draft or closed unmerged; or content missing from the target |
| Checks and deployments | CI on the PR head; deployment workflows for the merge commit (`gh run list --commit <sha>`) | any run failed, cancelled or still running |
| Background work | tasks, watchers or delegates this thread started | still running, unless the user chose to leave them running |
| Promised steps | the thread's own conversation: steps you said you would do, manual settings, verifications marked "not verified", user decisions still owed | any not done |
| Open questions | anything you asked the user that they have not answered | any |

If a `check-worktree-status` skill is available, run it for the git and merge part and use its verdict.

Things that are **not** blockers: a follow-up you recorded on the PR and the user accepted as out of scope; the paired Jira ticket still being open (step 4 closes it); a worktree folder that T3 removes on settle.

## 2. Something is left → tell the user and stop

Do not post, do not touch the Jira ticket and do not settle. Reply with a short list, one line each, most important first: what is left, why it matters, and the next action (say which ones you can do now). End with: "Say `t3-close` again when these are done."

## 3. Nothing is left → announce (only if asked)

Skip this step without the announce flag.

1. **Check for an earlier post.** Read the channel's recent messages (about the last 30). If one already announces this ticket key, or this change when there is no key, skip the post and say it was already posted.
2. **Write the line** in the team's release format:
   - With a ticket (two spaces before the URL): `:white_check_mark: <KEY>: <sentence>  https://<jiraSite>/browse/<KEY>`
   - Without one: `:white_check_mark: <sentence>`

   The sentence is plain English for a non-technical reader, present tense, at most 25 words, about the outcome for users or the business. No code names, file paths, commit hashes, PR numbers, test counts, secrets or customer data. Describe what actually shipped, not the ticket's planned scope.
3. **Post it as the signed-in user.** Prefer the Slack connector (`slack_read_channel` / `slack_send_message`; load them with tool search if deferred), using the channel ID from `slackChannelUrl`. If no connector is available, post through the `ego-browser` skill as `pm-jira-complete` describes. Confirm the message appears and keep its link.
4. If posting fails, do not settle. Give the user the exact line and say why it failed.

## 4. Mark the paired Jira ticket Done

Skip when there is no paired ticket.

1. `getJiraIssue`. If its status is already Done, say so and move on.
2. Add a one-line comment saying what shipped, with the PR link if there is one (no secrets or customer data).
3. `listJiraIssueTransitions`, pick the transition whose *target status* is Done (match the status it leads to, not the transition's name), then `transitionJiraIssue`.
4. Read the ticket again and confirm it shows Done.

If the Jira tools are unavailable (for example the connector needs signing in again) or the transition fails, do not settle. Tell the user exactly what failed and that the ticket is still open, with its link.

## 5. Settle the thread

Only when running inside T3 Code (T3 tools such as `t3_thread_organize` exist; load with tool search if deferred):

- Call `t3_thread_organize` with `action: "settle"` and no `threadId` (this thread). It applies when the turn ends.
- Before that, unwatch any PR this thread watches (`unwatch_pull_request`), so nothing wakes the settled thread.
- Settling may also run the project's settle scripts (for example one that moves the linked ticket to Done). The ticket is already Done from step 4, so that is harmless.

Outside T3, skip settling and say the work is complete.

## Report

Four lines at most:

- What you checked and that nothing is left (or the list from step 2 instead).
- Slack: posted with link / already posted / not requested (no `announce`).
- Jira: `<KEY>` → Done / already Done / no paired ticket. Thread: settled (applies at turn end) / not in T3.
