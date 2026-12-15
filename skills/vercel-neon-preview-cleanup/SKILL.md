---
name: vercel-neon-preview-cleanup
description: Install a GitHub Action that deletes the Vercel preview deployments of every git branch that no longer exists, in every Vercel project linked to the repo (found by repo URL, no hardcoded project IDs), capped at 100 deletes per run with no waiting, so Vercel-managed Neon (Neon bought through the Vercel Marketplace) drops its `preview/<branch>` database branches and the "extra branches" charge falls. Use when the Neon bill is high, there are dozens or 100+ Neon `preview/*` branches, merged PRs still have previews or Neon branches, someone asks "does deleting the branch delete the Neon branch", wants previews deleted when a PR merges, wants the backlog of old previews cleared, or a cleanup run takes 40+ minutes or sleeps on rate limits. The public skill vercel-preview-cleanup is the generic Vercel-only version with hand-listed project IDs and paced deletes; use this one when the repo uses Vercel-managed Neon, has several Vercel projects, or the backlog is large.
metadata:
  author: stealth-factory
  co-author: wiiiimm
  version: "1.0.0"
---

# vercel-neon-preview-cleanup

A GitHub Actions workflow (caller + local reusable) that deletes preview
deployments of deleted branches, so Vercel-managed Neon deletes the matching
database branches by itself. Built from stealth-factory/ferry-hk, where it took
a Neon project from 101 branches to 23 in two runs of about 3 minutes each.

For a repo on Vercel without Vercel-managed Neon, with one project and a small
backlog, the public sibling skill `vercel-preview-cleanup` may be enough:
`npx skills@1.5.23 add stealth-factory/skills --skill vercel-preview-cleanup`.

## Why previews and Neon branches pile up

- Vercel keeps **one immutable deployment per push**. Deleting or merging the
  git branch removes none of them.
- Vercel-managed Neon makes a Neon branch `preview/<git-branch>` per previewed
  branch and deletes it **only when the last Vercel deployment of that git
  branch is deleted** ([Neon docs](https://neon.com/docs/guides/vercel-branch-cleanup)).
  Merging, closing the PR or deleting the git branch does nothing.
- So Neon branches wait for Vercel's preview retention. Each idle one is billed
  as "extra branch" hours (roughly US$1.45 a month each); 100 short-lived PRs
  means about 100 idle branches.
- This is **not** Neon's own Vercel integration (the one that needs a Neon API
  key and `neondatabase/delete-branch-action`). Here nothing on the Neon side is
  configured: deleting the Vercel deployments is the whole fix.

## What the workflow does

| Trigger | What runs |
| --- | --- |
| `delete` (a branch, e.g. GitHub deleting a merged PR's head) | Full sweep: every deleted branch, not only this one |
| Daily `schedule` | Full sweep |
| Run workflow | Sweep (branch blank) or one branch; **dry run is the default** |

Every run:

1. **Finds the projects**: `GET /v10/projects?teamId=…&repoUrl=https://github.com/<repo>`
   returns every Vercel project linked to this repo, so a new app is covered
   without editing the workflow. No match is an error, not a silent no-op.
2. **Lists** each project's deployments with `GET /v7/deployments`, paging on
   `pagination.next` until it is `null`.
3. **Keeps** production, any branch that still exists, every open PR head (fork
   PRs included), flat branch names and protected patterns.
4. **Deletes** the rest with `DELETE /v13/deployments/{id}`, re-checking each
   branch (cached 30 s) right before deleting.
5. **Stops at 100 deletes or on the first 429**, never sleeping. The next branch
   delete or the daily sweep carries on. Vercel allows 200 deletes per 600 s per
   team, so 100 with no wait never hits it in normal use.

One concurrency group, `cancel-in-progress: false`: runs queue instead of racing
on the rate limit, and a queued run is a full sweep anyway.

Do not add sleeps or retry-after waits. Waiting burns Actions minutes; stopping
and letting the next run continue costs nothing. Do not parallelise deletes
either: it only reaches the 429 sooner.

## Before installing (check, don't assume)

1. Merged branches get deleted:
   `gh api repos/{owner}/{repo} --jq .delete_branch_on_merge` should be `true`.
   If not, ask the user to turn on "Automatically delete head branches";
   otherwise `delete` never fires on merge (the daily sweep still catches the
   rest).
2. The team ID (`team_…`): Vercel MCP `list_teams`, or the dashboard's team
   settings. Confirm the projects the repo-URL query will find
   (`list_projects`, `get_project` → `link.repo`).
3. Branch names: the default include pattern is `*/*`, so only branches with a
   `/` are ever cleaned (`claude/…`, `feature/…`, `dependabot/…`). If the team
   uses flat names like `fix-login`, either change `branch_include_pattern` in
   the caller or accept that those are left to retention, and say which.
4. Long-lived branches with a `/` (`release/*`, `production/*`, custom Vercel
   environment branches such as `staging/*`) must be in `protected_branches`.
   Production is never deleted whatever the branch, but a custom environment's
   deployments are not `production`, so name its branch.
5. Optional, to show the cost: Neon MCP `list_organizations` (the
   Vercel-managed org shows `managed_by: vercel`), `list_projects` with that
   org ID, then `list_branches` and count `preview/*`.

## Install

1. Copy both templates into `.github/workflows/`, keeping the file names (the
   caller uses the reusable with a local `uses: ./…`):
   - [`templates/vercel-preview-cleanup.yml`](templates/vercel-preview-cleanup.yml)
   - [`templates/vercel-preview-cleanup-reusable.yml`](templates/vercel-preview-cleanup-reusable.yml)
2. Edit only the caller: `protected_branches` (both jobs), the cron hour.
3. `actionlint` both files.
4. Open the PR as `ci(...)`, so it does not start a release. `delete` runs the
   default branch's copy, so nothing fires until it merges.
5. The user sets (agents cannot make tokens):
   - secret **`VERCEL_TOKEN`**: a token scoped to the team
     (vercel.com/account/tokens). An **org secret** shared by every repo is
     fine. A 403 on the deployments list means the token is not scoped to the
     team; replace it.
   - variable **`VERCEL_TEAM_ID`** (repo or org). Not a secret.

   Without the token every run skips green with a notice.
6. After merge: Run workflow with branch blank and dry run ticked, read the
   summary (candidates per project), then run it unticked. Each run deletes
   up to 100; re-run or leave the rest to later merges and the daily sweep.
7. Neon drops each `preview/*` branch within minutes of its last deployment
   going. Spot-check with `list_branches`.

Do not hand-delete Neon preview branches or bulk-delete deployments outside the
workflow unless the user asks: both are irreversible, and the workflow's guards
are the point.

## Safety guards (keep every one)

- **Never production.** `target == "production"` is skipped. Preview deployments
  have `target: null`, not `"preview"`, so never filter on `"preview"`.
- **Branch must be gone.** Only a definite 404 counts; any other error fails
  closed. Re-checked per branch right before deleting.
- **Open PRs are live.** Every open PR head, including fork PRs (whose branches
  are not in this repo), is kept.
- **Include pattern + protected list.** `*/*` keeps flat trunks out;
  `release/*`, `hotfix/*` contain a `/` so they are refused by name.
- **Repo-scoped discovery.** Only projects whose Git link is this repo are
  touched; a project linked elsewhere never matches.
- **No `pull_request_target`.** It would hand secrets to fork code. Closed fork
  PRs are swept instead.
- **Exhaustive listing.** Stopping pagination early would skip the oldest
  deployments, which are the backlog.

## Related settings worth suggesting

- Vercel → project → Settings → Deployment Retention: shorten preview retention
  (for example 1 week). A backstop only: Vercel always keeps the newest previews.
- If the Neon bill stays high, it is usually compute: a database with a fixed
  1 CU minimum that traffic keeps awake costs about US$160 a month alone.
  Lowering the autoscaling minimum to 0.25 CU is a production change, so it is
  the user's call.
