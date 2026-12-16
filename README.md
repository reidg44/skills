# reidg44-skills

Personal [Agent Skills](https://agentskills.io) packaged as **one plugin** that installs into
Claude Code, OpenAI Codex CLI, and GitHub Copilot CLI. Edit a skill here, push, and each
tool picks up the change (after the one-time auto-update setup below).

## Skills

Each skill fires on its own when you ask for what it does, or you can call it by name (for
example `/reidg44-skills:new-ticket` in Claude Code).

### Ticket workflow

These skills share the issue tracker as their only state. They work with GitHub issues or
local markdown tickets, and work best alongside the
[`mattpocock-skills`](https://github.com/mattpocock/skills) plugin, whose `grilling`,
`triage`, `to-tickets`, `tdd`, and `wayfinder` skills they call where those are installed.

A ticket's usual path is `new-ticket` → `next-ticket`. Tickets that come from somewhere else,
including ideas captured with `new-idea` or picked from `generate-ideas`, go through `triage` first, which moves them to
`ready-for-agent`. Run `backlog-grooming`
when the code has moved on and the open tickets may have gone stale.

| Skill | What it does |
| --- | --- |
| `new-ticket` | Turns a request into a ticket. Sizes it first (quick, needs grilling, or too big for one session), checks the size with you, grills only when needed, and creates nothing until you approve the draft. Approved tickets are labelled `ready-for-agent`, so `next-ticket` can pick them up right away. Also shapes an existing `needs-triage` ticket in place when you name one. |
| `new-idea` | Captures a passing idea as a `needs-triage` ticket in seconds, mid-session, without interrupting the work in progress. Asks nothing, shows no draft, and doesn't start on the idea. |
| `generate-ideas` | Studies the project and suggests ways to make it better, from quick wins to big bets and "wouldn't it be cool if" moonshots, across speed, looks, user experience, and new capabilities. You pick the ones you like, and each pick becomes a `needs-triage` ticket. Changes no code. |
| `next-ticket` | Picks the lowest-numbered unblocked `ready-for-agent` ticket and takes it end to end: build test-first, verify like a user, wrap up, commit, close. Also works the next decision on a wayfinder map. |
| `backlog-grooming` | Checks every open ticket against today's code (still needed? stale? split right? blocked by the right things?), proposes one grouped plan, and applies it after you approve. It also offers to triage the untriaged tickets and shapes the ones you pick into ready tickets. |

### Sessions

| Skill | What it does |
| --- | --- |
| `reorient` | Starts a session on a project you've been away from. Rebuilds where things stand from STATUS.md, the tracker, and git, and proposes one next step. Read-only. |
| `wrap-session` | Ends a session. Cleans up scratch files, records what was learned in the right place, writes STATUS.md, flags uncommitted work, and offers to commit its own edits. |
| `kid-mode` | Turns a session kid-friendly for a 9 to 11 year old building their own app: plain-word replies and recaps, one simple question at a time, new ideas typed mid-task get queued instead of derailing the work. Code, docs, commits, and anything sent to another agent stay at full strength. Writes a marker into the project's AGENTS.md or CLAUDE.md so it stays on. |

### Project setup and upkeep

| Skill | What it does |
| --- | --- |
| `bootstrap-project` | Sets up a new repo the standard way: git, uv for Python or cargo for Rust, prek + betterleaks hooks, justfile, a `.gitignore` that excludes secrets, README, and AGENTS.md. |
| `prek-setup` | Adds or migrates git hooks to prek with betterleaks for secret scanning. |
| `update-deps` | Updates every dependency in every ecosystem the repo uses, plus GitHub Actions and Dependabot alerts. Each major update is kept only if tests, lint, and typecheck pass. |
| `validate-docs` | Checks every doc in the repo against the real code and config, and fixes what's wrong or stale. |
| `audit-agent-files` | Audits every agent instruction file that loads (AGENTS.md, CLAUDE.md, rules, nested, user-level, memory) against current best practices, lists numbered suggestions (delete, move to a skill or hook, fix stale lines, de-duplicate, tighten, add what's missing), and applies only the ones you pick. |
| `session-speed-review` | Finds where the change loop waits: CI workflows, tests and checks, git hooks, local commands, the path to merge, and past agent sessions. Five parallel reviewers measure each area, then it lists numbered fixes ranked by minutes saved per week and applies only the ones you pick. |
| `simplify` | Reviews code for reuse, quality, and efficiency with three parallel reviewers, then applies the worthwhile fixes. Works on the current diff or a whole codebase. |

### Writing and media

| Skill | What it does |
| --- | --- |
| `plain-language` | Writes, rewrites, or reviews text using the US federal plain language guidelines. |
| `product-launch-video` | Makes a ~30 second launch video of the repo's web app. Proposes the concept and script for approval, then films the live app and scores it. |

## Layout

```
skills/<name>/SKILL.md             # the skills (shared by all three tools)
plugin.json                        # Agent Plugins manifest: Codex + Copilot (has "version")
.claude-plugin/plugin.json         # Claude Code manifest (no "version", so it tracks git SHA)
.claude-plugin/marketplace.json    # marketplace for Claude Code + Copilot
.agents/plugins/marketplace.json   # marketplace for Codex
justfile                           # new / validate / bump / try
scripts/check-pii.sh               # privacy guard hook (see below)
```

## Install (one time per machine)

**Claude Code**
```sh
claude plugin marketplace add reidg44/skills
claude plugin install reidg44-skills@reidg44
```
Skills show up namespaced, e.g. `/reidg44-skills:plain-language`.

**GitHub Copilot CLI**
```sh
copilot plugin marketplace add reidg44/skills
copilot plugin install reidg44-skills@reidg44
```

**OpenAI Codex CLI**
```sh
codex plugin marketplace add reidg44/skills
```
Then in a Codex session run `/plugins`, toggle **reidg44-skills** on, and start a new session.

## Install with `npx skills` (any agent)

The [`skills` CLI](https://github.com/vercel-labs/skills) installs individual skills into
Claude Code, Codex, Copilot, Cursor, OpenCode, and many other agents. It copies skills into
the agent's skills folder instead of installing the plugin, so skills get plain names
(`plain-language`, not `/reidg44-skills:plain-language`) and don't update on their own.

```sh
npx skills add reidg44/skills --list                                # see what's available
npx skills add reidg44/skills --skill plain-language -a claude-code # one skill, this project
npx skills add reidg44/skills --skill '*' -a claude-code -g         # all skills, user-wide
npx skills update                                                   # pull the latest versions
```

Project installs go in the agent's folder in the current project (for example
`.claude/skills/`) and are recorded in `skills-lock.json`. Add `-g` to install for your user
instead. Use `-a '*'` to install into every agent the tool supports.

## Keep it auto-updating (one time per machine)

Claude Code and Copilot CLI don't auto-update plugins from third-party marketplaces unless
you turn it on. Codex does it by default. Do this once on each machine after installing.

**Claude Code**: auto-update is off by default for third-party marketplaces. Turn it on
either way:
- In a session, run `/plugin`, open the **Marketplaces** tab, select **reidg44**, and choose
  **Enable auto-update**.
- Or add this to `~/.claude/settings.json`:
  ```json
  {
    "extraKnownMarketplaces": {
      "reidg44": {
        "source": { "source": "github", "repo": "reidg44/skills" },
        "autoUpdate": true
      }
    }
  }
  ```

About 10 minutes after your first message in a session, Claude Code checks for new commits
(it tracks the git SHA, since `.claude-plugin/plugin.json` has no `version`). Run
`/reload-plugins` to use the new version, or start a new session. If you set
`DISABLE_AUTOUPDATER=1`, `DISABLE_UPDATES=1`, or `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1`,
plugin auto-update is off too unless you also set `FORCE_AUTOUPDATE_PLUGINS=1`.
To update by hand: `claude plugin update reidg44-skills@reidg44`.

**GitHub Copilot CLI**: auto-update is off by default for third-party marketplaces. Add this
to `~/.copilot/settings.json` (not `config.json`, which Copilot ignores for settings):
```json
{
  "extraKnownMarketplaces": {
    "reidg44": {
      "source": { "source": "github", "repo": "reidg44/skills" },
      "autoUpdate": true
    }
  }
}
```
Plugins then update at the start of each interactive or `-p` session. Copilot ignores
`autoUpdate` set in a repository's settings, and it skips auto-update in CI by default.
It isn't documented whether Copilot detects updates by `version` or by commit, so
run `just bump` before pushing. To update by hand: `copilot plugin update --all`.

**OpenAI Codex CLI**: on by default. Each time Codex starts, it runs `git ls-remote` on every
Git marketplace and reinstalls the plugin when the commit SHA changes. There's no setting to
switch this off short of disabling plugins (`[features] plugins = false`). New skills show up
in your next session. To update by hand: `codex plugin marketplace upgrade reidg44`.

**`npx skills`**: never auto-updates. Run `npx skills update` (add `-g` for user-wide installs).

## Authoring workflow

```sh
just new my-skill "Does X. Use when Y."   # scaffold
$EDITOR skills/my-skill/SKILL.md
just try "prompt that should trigger it"  # run Claude Code against this checkout, no install needed
just validate                             # also runs as a prek hook on commit
just bump                                 # patch-bump plugin.json version (for Copilot)
git commit && git push
```

Every `SKILL.md` needs `name` (matching its directory) and `description` frontmatter. Codex
requires both.

## Privacy guard

This repo may be public, so a prek hook (`scripts/check-pii.sh`) blocks identifying info in
file contents and commit messages, and requires a noreply commit email. (The commit author
*name* is not checked.)

- **Generic, committed:** absolute home paths (`/Users/…`, `/home/…`, `C:\Users\…`), email
  addresses (except GitHub/Anthropic noreply and `example.com`/`example.org`), and private LAN IPs.
- **Personal, never committed:** create a gitignored `.pii-denylist` with one fixed string per
  line (real name, macOS username, computer name, personal email). Each machine needs its own.

Write paths as `~/…` or `<project>/…`. Commits must use a `users.noreply.github.com` email.

Denylist entries match anywhere in a line, ignoring case, so a short entry can catch public
strings that contain it (a first name inside a GitHub handle, for example). To allow a string
everywhere, add it to `.pii-denylist` with a leading `!`, like a `.gitignore` negation. The
script blanks out allowed strings before checking, so anything else identifying on the same
line is still caught. For a one-off false positive, put `pii-allow` on that line instead.

```
# .pii-denylist
Firstname
!firstname-handle
```
