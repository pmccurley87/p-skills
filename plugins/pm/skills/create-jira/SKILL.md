---
name: create-jira
description: "Create a Jira ticket that covers the work described in this session or done in this worktree, place it on the team board in Next up (never the backlog), assign it to the user and name the thread after it, so t3-close can later mark it Done. Use when the user says create-jira, 'make a ticket for this', 'put this on Jira', often at the end of a worktree before t3-close."
---

# Create a Jira ticket for this work

The ticket is done only when all four are true, each confirmed by a read made after the write:

1. It exists, describes the work, and is assigned to the user.
2. It is on the team board, not in the backlog.
3. Its status is the one mapped to the board's **Next up** column.
4. The thread is named `<KEY> <short title>`, so `t3-close` and any settle hook can find it.

A create call or a transition that succeeds proves none of these on its own. New work is never placed In Progress by this skill.

## 0. Load workspace config

Workspace values live in `~/.claude/pm-jira-complete.json` (shared with `pm-jira-complete` and `t3-close`), never in this skill:

```json
{
  "jiraSite": "example.atlassian.net",
  "jiraProject": "PROJ",
  "jiraBoardId": 123,
  "jiraIssueType": "Task",
  "jiraCreateColumn": "Next up"
}
```

If a value is missing, work it out once (step 2) and confirm it with the user, then write it to the file. Never guess a board. If the user names another column (for example "Scoped") in the request, use it for this run only.

## 1. Work out what the ticket is for

Use the conversation first, then the branch name, the diff, commits and any pull request. The ticket covers the whole piece of work in this thread, whether it is still to do or already finished. If the session holds no clear piece of work, ask what the ticket is for.

## 2. Find the site, project and board (only if not configured)

- Site: `getAccessibleAtlassianResources`; pick the one the repo's ticket links use.
- Project: the ticket key prefix most used in recent commits, branches and PR titles of this repo.
- Board: `listJiraBoards` for the project; the one its recent tickets sit on. `getJiraBoardConfig` gives its columns and the statuses mapped to each.
- Conventions: read three or four recent tickets on similar work and copy their issue type, summary style and labels. Do not invent labels.

## 3. Look for an existing ticket

Check the thread title, branch name and conversation for a key, then search the project (JQL) by the main nouns of the work. If one already covers this work, reuse it: skip to step 5 and say you reused it. Do not create a second ticket for the same work.

## 4. Create it

- **Summary:** the outcome in one line, in the project's style.
- **Description**, plain English a non-developer can follow:
  - `Problem`: what is wrong or missing, and who it affects.
  - `What we want`: the outcome, as short bullets.
  - `Status`: branch, pull request, what is built, merged or deployed, and what is not.
  - `Open decisions`: only if there are any.
- Leave out secrets, connection strings and customer data.
- Assign it to the user (`atlassianUserInfo` gives the account id).

## 5. Put it on the board, in Next up

Board operations not in your tool list run through the Atlassian MCP's `discover`, then `executeRead`.

1. **Move it onto the board.** New tickets land in the backlog. Move it with the Jira Agile REST call `POST /rest/agile/1.0/board/<boardId>/issue`, body `{"issues":["<KEY>"]}` (204 means accepted). The Atlassian MCP has no operation for this; send it with an already configured Jira API token, or from a signed-in browser session on the Jira site (the `pm-browser-ego` skill, `page.fetch`). Send no rank fields and do not reorder other work.
2. **Set the status.** From `getJiraBoardConfig`, take the status mapped to the column named `jiraCreateColumn` (default "Next up"). `listJiraIssueTransitions`, pick the transition whose *target status* is that status (its name can differ), then `transitionJiraIssue`. Skip if it is already there.
3. **Verify with reads:** `getJiraIssue` shows that status and the user as assignee, and the board's backlog no longer lists the ticket. Prefer the Software API backlog read (`/rest/software/1.0/board/<boardId>/backlog`, or `getJiraBoardIssueData` with `dataset: "backlog"` and `jql: "key = <KEY>"`); the older Agile GET backlog endpoint can list tickets already on the board. Reads can lag a few seconds; read again once before calling it a failure.

If the board move cannot be made (no token, no browser session), say exactly that: the ticket exists in Next up but is still in the backlog, with its link, so the user can drag it across. Do not call it done.

## 6. Name the thread after the ticket

Rename the current thread to `<KEY> <short title>` with the host's rename tool (in T3 Code, `t3_thread_update` with `action: "rename"`; load it with tool search if deferred). The key must come first: `t3-close` and project settle hooks read it from the start of the title. Leave the branch and worktree folder alone. If the host has no rename tool, say so.

## Report

Three lines at most: the ticket link (created or reused), its status and that it is on the board (or what is still wrong), and the new thread name. If the user also asked to close the thread, continue with `t3-close`.

## Common mistakes

| Mistake | What to do instead |
|---|---|
| Stopping after create | A new ticket sits in the backlog in the workflow's first status. Run step 5. |
| Treating the status as "on the board" | Status and board membership are separate; run the backlog read. |
| Choosing a transition by its name | Match on the status it leads to. |
| Putting it In Progress | Use the configured create column (Next up). |
| Key not at the start of the thread title | Rename to `<KEY> <short title>`. |
