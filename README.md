# Stealth Company — Private Agent Skills

> [!IMPORTANT]
> **This repo is public by design. It has not been exposed by mistake.**
> "Private" means the skills are written for our own use: they are closely
> tailored to the tools and workflow we use in the studio. It does not mean the
> repo is secret.
>
> **It must never contain secrets or sensitive information.** That means no keys,
> tokens, passwords, customer or personal data, or internal hostnames. Treat
> everything committed here as readable by anyone, permanently.

> _[`stealth-factory/skills`](https://github.com/stealth-factory/skills) is the
> set of skills meant for anyone to use. This is the set tailored to how our
> studio works._

The **studio-specific** half of our [skills.sh](https://www.skills.sh)-compatible **agent
skills** — reusable, on-demand context and instructions for AI coding agents
(Claude Code, Codex, Cursor, and other skills.sh-compatible agents).

Its general-purpose sibling lives at
[`stealth-factory/skills`](https://github.com/stealth-factory/skills), and **those
skills are installed into this repo**, so an agent working here sees both sets at
once.

Each skill is a folder under [`skills/`](./skills) containing a `SKILL.md`: YAML
frontmatter (`name` + a trigger `description`) and a markdown body the agent loads
only when the skill is relevant.

## Install

`npx skills add` git-clones the source. The repo is public, so the default
HTTPS install needs no GitHub sign-in:

```bash
# Interactive — pick which skills (and which agents) to install:
npx skills@1.5.23 add stealth-factory/private-skills

# Or clone over SSH (needs an SSH key on your GitHub account):
npx skills@1.5.23 add git@github.com:stealth-factory/private-skills.git

# A specific skill:
npx skills@1.5.23 add stealth-factory/private-skills --skill claude-software-factory

# Everything, globally (available in every project):
npx skills@1.5.23 add stealth-factory/private-skills --all -g
```

Pin `@1.5.23` — flag behaviour in [`AGENTS.md`](./AGENTS.md) was verified
against that release. Manage installed skills with `npx skills@1.5.23 list`,
`npx skills@1.5.23 update`, and `npx skills@1.5.23 remove`.

> These skills assume our own tools and conventions. If you are not in the studio,
> [`stealth-factory/skills`](https://github.com/stealth-factory/skills) is
> probably the set you want.

## Skills

| Skill | What it's for |
| ----- | ------------- |
| [`claude-software-factory`](./skills/claude-software-factory/SKILL.md) | Run a project as a factory of two AI agents — a **PM** that owns the tracker, the PRs and the merge queue and writes no application code, and a **developer** that owns branches, worktrees and the code — with review bots reviewing and a **human as the only merge authority**. The operating manual for the PM half: *verify, never relay* (findings go stale faster than they get resolved), the handover message as the whole interface, triaging reviewers **before** they review, and the git traps that succeed silently — the lying `mergeable` flag, squash + stack + auto-delete, and the clean rebase that drops a hunk with no error. Ships handover templates, a review-bot playbook, and the git-trap catalogue. |
| [`turborepo-vercel-monorepo`](./skills/turborepo-vercel-monorepo/SKILL.md) | Lay out a **pnpm + Turborepo monorepo** with one Vercel project per app: `apps/api` on Vercel Functions, `apps/web`, an optional Swift app in `apps/apple`, shared `packages/*`, path-filtered CI, a per-app build skip so Swift commits do not rebuild Vercel projects, and Neon Postgres through the Vercel Marketplace. Ships root config, working app skeletons and CI templates. Releases come from `xcode-vercel-release-tracks`. |
| [`xcode-vercel-release-tracks`](./skills/xcode-vercel-release-tracks/SKILL.md) | Semantic-versioned **releases** for an Xcode app via TestFlight, either **on its own** in a plain Xcode app repo or as one track of a monorepo that also ships web apps or APIs on Vercel. One `main`; per-track git-cliff versions, changelogs and `<track>-vX.Y.Z` tags; a standing release PR per track. Merges to main go to TestFlight internal and a Vercel `staging` environment (with a Neon `staging` branch); tags go to TestFlight external with Beta App Review and fast-forward `production/<track>` for Vercel production. Ships the workflows, scripts, config, a one-off setup checklist and the API compatibility rules for shipped app builds (`/v1` prefix, additive by default). |
| [`self-hosted-macos-runner`](./skills/self-hosted-macos-runner/SKILL.md) | Run Xcode CI on a **Mac you own** as a GitHub Actions **self-hosted runner** instead of paying for hosted macOS minutes. An org runner group limited to private repos, several runner instances as LaunchAgents (auto-login for simulators), a repo-variable switch on `runs-on` that moves jobs between self-hosted Macs (never GitHub-hosted macOS runners, even as a fallback; a value without the `self-hosted` label is ignored), Intel cross-compiles, and the per-job hygiene a shared Mac needs: one simulator per job, a temporary keychain for signing, cleanup in `if: always()`. Ships an install script and signing snippets. Where the jobs run only; the release flow stays in `xcode-vercel-release-tracks`. |
| [`vercel-neon-preview-cleanup`](./skills/vercel-neon-preview-cleanup/SKILL.md) | Delete the **Vercel preview deployments of every deleted branch** across every Vercel project linked to the repo (found by repo URL), so **Vercel-managed Neon** drops its `preview/<branch>` database branches and the extra-branches charge falls. Runs on branch delete, a daily sweep and a dry-run-by-default button; every run sweeps all deleted branches, capped at **100 deletes, never waiting** (later runs finish the backlog). Keeps production, live branches, open PR heads (forks too) and protected patterns. Ships the caller + reusable workflow. The public `vercel-preview-cleanup` is the generic Vercel-only version. |
| [`waitlist-referrals`](./skills/waitlist-referrals/SKILL.md) | A pre-launch **waitlist with referral links** for a Next.js App Router site on Neon, Drizzle and Resend. It covers the signup form and server action, a personal `/?ref=<8-char code>` share link, referral counts from a separate referrals table, a copy-the-invite button, a public thanks page, and team-notice and thank-you emails with idempotency keys. It also covers the edge cases that are easy to "fix" wrongly: a duplicate email is a success, self-referral, unknown codes, code collisions and backfilling short codes. Ships working templates with their tests, a migrator that is safe to repeat in a Vercel build, and a list of the gaps to close before a larger launch (email verification, rate limiting, gaming, deletion). |

## Working in this repo

The public skills are installed here, and this repo's own skills are symlinked
into the agent-discovery directories, so both sets are live:

```bash
npx skills@1.5.23 add stealth-factory/skills -s '*' -a claude-code codex -y   # public set
```

See [`AGENTS.md`](./AGENTS.md) for the authoring conventions, the relink loop, what
belongs in this repo rather than the public one, and the branching/PR workflow.

## Repository layout

```text
skills/
  <skill-name>/
    SKILL.md         # entry: frontmatter (name + description) + the skill body
    reference/*.md   # optional — deep docs the skill links to, loaded on demand
    scripts/*        # optional — runnable helpers the skill invokes
    templates/*      # optional — boilerplate the skill copies
README.md
AGENTS.md            # conventions for authoring skills in this repo (CLAUDE.md -> this)
skills-lock.json     # which public skills are installed here (the copies are gitignored)
```

## Adding a skill

```bash
npx skills@1.5.23 init skills/<skill-name>   # scaffolds skills/<skill-name>/SKILL.md
```

Then fill in the frontmatter + body, re-run the relink loop from
[`AGENTS.md`](./AGENTS.md), add a row to the table above, and open a PR.

## License

**Proprietary — © Stealth Company. All rights reserved.** Being publicly readable
does not make this repo open source: it is not licensed for redistribution.
(`stealth-factory/skills` is MIT; this one deliberately is not.)
