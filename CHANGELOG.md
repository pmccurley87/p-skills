# Changelog

## [2026-11-30]

### pm v2.26.0
- Added `create-jira`: creates (or reuses) a Jira ticket covering the work in the current thread, assigns it to you, moves it onto the team board in Next up (never the backlog, verified by reads) and names the thread after it.
- `t3-close` now marks the paired Jira ticket Done (with a one-line comment) once nothing is left to do, before settling. Run `create-jira` and `t3-close announce` together to ticket, announce and close a finished worktree in one go.

### pm v2.25.0
- Added `t3-close`: closes out a T3 Code thread. It checks for anything left to do (uncommitted or unmerged work, failed or running deployments, promised steps, open questions) and lists it instead of closing. When nothing is left it settles the thread; with `announce` it first posts one release line to #project-management, unless the change was already posted.

## [2026-11-24]

### pm v2.24.0
- Added `jira-create`: raise a Jira ticket for the work in the current session and name the session after it. The ticket only counts as raised once it is assigned to you, in the board's in-progress status, and on the board rather than in the backlog, each confirmed by a read after the write. Reuses an existing ticket when one already covers the work.

## [2026-11-18]

### pm v2.23.0
- `pm-claude-design` now builds mockups as Design artifacts through the Artifact tool instead of driving Claude Design in a browser. Claude Design is being retired; old projects can be exported and moved into an artifact.
- Adds an account check: a "not found" design link is usually a browser signed in to a different account. The skill compares accounts and asks before switching.
- Mockups of an existing app start from a real screenshot, with private data blurred first.

### pm v2.22.0
- Updated `pm-claude-design` to create, revise, and reopen saved designs in T3 Browser. Reuses the signed-in profile, respects tab ownership, and checks that the Browser is visible before claiming the design is on screen. Works with the global Codex and Claude skill installs.

## [2026-11-10]

### pm v2.21.0
- Added `pm-restore-sql-connection` to restore ClaimIt SQL access after a public IP change and verify that the SQL port is reachable. Azure settings stay in a local file.

## [2026-11-04]

### pm v2.20.0
- Added `pm-claude-design`: create and revise Claude Design mockups from Codex or Claude Code, use Ego for authenticated site work, and bring the verified result onto the user's screen with Computer Use while preserving requested design sign-off.

## [2026-10-26]

### pm v2.19.0
- Added `pm-jira-implement`: review a Jira ticket against the existing code and explain the needed changes in plain English. Works in Codex and Claude Code, preserves user scope corrections, and separates review from authorized implementation.

## [2026-10-23]

### pm (unreleased)
- Added `pm-shipit-pr-adversarial-review`: the full ship loop (review, fix, merge target, PR, merge, verify deploy) with a `pm-adversary` cross-model review as the gate instead of CodeRabbit. It adds `@coderabbitai ignore` to the PR, merges as soon as CI is green, and defers to a repository's own ship skill for deploy checks.
- Added `pm-claims-check`: a read-only production view of the live claims for any courier and/or client. It lists every open claim with its status, days in that status and last activity, and shows what was credited, rejected, found or closed in a recent window, with tracking numbers linked to the portal. It skips all-time totals of closed claims. Designed to run on a local schedule.
- Updated `pm-claims-check`: rejections are always broken down by named rejection reason (each rejected claim lists its reason), and status or reason IDs are never shown without their names. New claims under 24 hours old are left out for couriers that submit in batches through the day (EVRi to start), with the number left out stated in the report.
- Updated `pm-claims-check`: for clients that email claim files (EVRi × eBay UK to start), a new step lists the latest files from Temporal with their import counts (`scripts/ingest-runs.sh`), judges each run (went well, needs a look, missing, stale resend), cross-checks the claims created in the database, and reads the client's Slack channel when one can be read.
- Updated `pm-claims-check`: the claim-file list is now always printed for feed scopes, with a notes column to stop known-harmless runs being called failures, and a new spot-check step reads at least five recent claims in full (two submitted in the last two days, the rest spread across five days) for claim type, values, dates, evidence, timeline, emails and outcome, using `scripts/spot-check.sh`.

## [2026-10-21]

### pm v2.18.0
- Added `pm-jira-complete`: announce a finished Jira ticket with one plain-English release line in your team's Slack channel, posted through ego-browser, with a duplicate-announcement check. Channel and Jira site come from a local `~/.claude/pm-jira-complete.json` that never ships with the skill. Closing the ticket in Jira is opt-in.

### pm v2.17.0
- Added `pm-text-explain`: a fixed shape for anything a person reads (Slack posts, thread replies, emails, handovers, status updates): one headline, three to five bullets, an action line and a "more" link, with word caps per channel, reader-level vocabulary, and a rule against unsourced reassurance. Works in Claude Code and Codex.

## [2026-10-20]

### pm v2.16.0
- Added `pm-claimit-invoices` to retrieve Patrick’s expense invoices, inspect billing details, and deliver approved PDFs from `patrick@claimit.ai` to `finance@claimit.ai`, with exact-recipient and sent-copy checks. Includes OpenAI account routing and authorized future billing corrections.

### pm v2.15.0
- Updated `pm-adversary` to verify reviewer accounts and live remaining weekly allowances before dispatch: use Fable on `patrick@xdelivered.com` above 40% Fable remaining, otherwise Opus 5.5; use Astra at 50% or more Codex weekly remaining, otherwise GPT-6.1 Sol. Reports the account, usage evidence and model choice, and stops on missing identity or usage instead of guessing.
- Updated `pm-gauntlet-loop` composition to use the reviewers selected by Adversary.

## [2026-10-18]

### pm v2.14.0
- Added `pm-gauntlet-loop`: turn a goal into a concrete-reference improvement loop, or run an authorized loop with independent criticism and retained evidence.
- Added `pm-adversary`: combine independent Astra and Claude Opus 5.5 reviews, verify findings against source, and distinguish static approval from tested outcomes. Composes with Gauntlet without nested loops or extra routing machinery.

## [2026-10-07]

### pm v2.13.1
- Fixed `pm-browser-ego` sign-in guidance: use saved-login fill controls or authorized existing credentials without redundant confirmation. Keep secrets out of output and preserve required confirmation for credential changes, access grants, and human verification.

## [2026-09-22]

### pm v2.13.0
- Added `pm:orca-dispatch` as a single Orca intake command that uses Muse routing to launch either one supervised worker or a stronger `smart-orchestration` master without manual workspace or agent selection.
- Added stateless composition routing to `pm:orca-triage`, including typed single-worker, smart-master, and blocked results before file ownership is known.
- Updated `pm:smart-orchestration` to use native Orca Runs, Tasks, dependencies, and workers when launched by the dispatcher or when Orca-managed delegation is requested.

### pm v2.12.0
- Added `pm:orca-triage` for direct Muse Spark 1.3 Contributor classification and guarded assignment of one supervised Codex or Claude worker through Orca.
- Bundles a dependency-free helper with strict structured output, workspace-scoped state, path and concurrency gates, durable launch receipts, and evidence-gated cleanup.

## [2026-09-17]

### pm v2.11.2
- `pm:smart-orchestration` keeps orchestration and final sign-off with the master host, favoring the strongest suitable model when host selection is available.

### pm v2.11.1
- `pm:smart-orchestration` now requires Luna high or max, and Terra and Sol at medium or higher whenever it selects those models.

### pm v2.11.0
- Added `pm:smart-orchestration` to choose bounded sub-agent work and the least costly capable model while accounting for dispatch, retries, and review.

## [2026-09-08]

### pm v2.10.0
- Added `pm-handover`: publish unfinished task work on a separate checkpoint branch with context, setup instructions, and a copyable prompt for another agent or machine.
- Preserves the source checkout and staged edits, verifies the pushed commit, and uses existing destination Git credentials first.

## [2026-09-06]

### pm v2.9.0
- Added `pm-subagents`: cost-aware native agent orchestration with disjoint parallel work, scoped reviews, and continued repair within the approved scope.
- `pm-subagents` can use `pm-cursor-agents` when selected and presents captured product evidence and verification at completion unless requested otherwise.

## [2026-08-27]

### pm v2.8.0
- Updated `pm-cursor-agents` to keep Sol as the architectural and acceptance host while delegating straightforward discovery, implementation, tests, and repair more aggressively; worker models are now selected from current Cursor model families at runtime instead of pinned versions, with risk-proportional host review.

## [2026-08-04]

### pm v2.7.0
- Added `pm-browser-ego`: uses ego-browser for website automation and proactively operates LastPass through Computer Use when authentication is required, while preserving credential secrecy and task-space ownership.

## [2026-07-29]

### pm v2.6.0
- Updated `pm-cursor-agents` completion reports to require an **Agents used** table listing every dispatched worker, model, selection rationale, runner-measured duration, and outcome; the runner now emits a stable stderr receipt with monotonic wall-clock timing without corrupting structured stdout.

### pm v2.5.0
- Updated `pm-cursor-agents` with Sol High Fast orchestration and explicit worker routing: Composer 2.5 Fast for mechanical packets, Grok 4.5 High Fast for bounded logic-heavy implementation, and host takeback for architectural or high-risk work.
- Added adversarial boundary-case guidance and closed-loop repair rules so worker completion remains evidence while the Sol host owns final acceptance.

## [2026-07-28]

### pm v2.4.0
- Added `pm-cursor-agents`: lets a frontier reasoning model plan and review while Cursor Composer 2.5 workers implement small, isolated changes from validated work packets, with shared-checkout file ownership, bounded retries, and final host-agent verification.

### pm v2.3.0
- Added `pm-files-architecture`: traces the files that actually run a feature, identifies runtime policy and ownership boundaries, and produces an evidence-backed file-level plan before implementation.

## [2026-05-24]

### pm v2.2.0
- Added `pm-ensure-closed-loop` skill: before working a task iteratively, it establishes and presence-checks the prerequisites an agent needs to run and observe the task itself — execution environment, browser tooling, auth access, and logging (prefers victorialogs) — anchors observable success criteria via `/goal`, then drives a run→observe→investigate→iterate loop until the goal is met. Includes a readiness gate that stops before iterating blind, and adapts the channel set to each task rather than applying a fixed checklist. Use when you're tempted to start editing before confirming you can see what the code does.

## [2026-05-11]

### pm v2.1.0
- Added `pm-walkthrough` skill: walks a reviewer through a list of items (bugs, features, plan steps) one at a time, generating a rich HTML page per item with diagrams, comparison tables, and before/after side-by-sides so the reviewer builds deep understanding before approving or rejecting. Iterative — each item gets its own verdict. Use when there's a backlog of items needing sign-off.

## [2026-04-16]

### pm v2.0.0 (BREAKING)
- Consolidated all 12 individual plugins into a single `pm` plugin with 12 skills
- Skills are now referenced as `pm:pm-<skill-name>` instead of `pm-<skill-name>:pm-<skill-name>` (e.g., `pm:pm-tdd` instead of `pm-tdd:pm-tdd`)
- Updated `pm-update-claude-marketplace` skill documentation to reflect the new single-plugin structure
- Consumers: remove old `pm-*@p-skills` entries from settings and add `"pm@p-skills": true`

## [2026-04-11]

### pm-confirm-issue v1.1.0
- Added facts-only rule: every claim must cite code, output, or test evidence — no assumptions allowed
- Added fact vs. assumption comparison table with concrete examples
- Verdict template now includes an "Unverified" section for things that couldn't be confirmed
- "What NOT to do" expanded: no hedging language without evidence, no inferring behavior from names alone

## [2026-04-10]

### pm-cold-review v1.0.0
- New plugin: context-free code review using an isolated subagent — reviewer sees only the raw diff and codebase, no conversation history, for unbiased feedback with severity-categorized issues and a ship/fix/rethink verdict

## [2026-04-07]

### pm-confirm-issue v1.0.0
- New plugin: investigate and confirm bug reports or unexpected behavior without modifying any code — read-only investigation with structured verdicts

## [2026-04-06]

### pm-claude-md v1.0.0
- New plugin: audit, update, and maintain CLAUDE.md files with quality scoring, session learning capture, staleness detection, conflict resolution, and smart placement across root/local/global/package files

## [2026-04-05]

### pm-update-claude-marketplace v1.0.0
- New plugin: automates marketplace releases with version bumps, changelog entries, and file sync

### pm-planning v1.1.0
- Added "Check Latest Docs First" rule: requires fetching current framework/library documentation before writing code, prevents using deprecated APIs from training data
