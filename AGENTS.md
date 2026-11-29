# AGENTS.md

Rules for AI agents and contributors working in this repository.

> **This project is a TEMPLATE.** It defines the root-agent-first agent
> architecture that other projects copy and instantiate. When you copy it,
> adapt the places marked **ADAPT** (project name, commit identity, model,
> remote, docs) and delete nothing from the permission model without
> understanding it.

## The root agent

**Root** (`.opencode/agents/root.md`) is the **default primary agent** — the
owner's universal agent with full access:

- **It never asks for permission.** No "may I edit this file", no "should I
  run this command". It decides, acts, and reports afterwards.
- It can run, build, debug, and edit **any file** in this project and in any
  other directory it needs; it manages git/branches/merges, spawns
  subagents, and may change environment settings
  (`.opencode/**`, AGENTS.md, Makefile, scripts/**).
- Mechanically it holds broad `allow` permissions for `shell`, `edit`,
  `webfetch`, and `subagent` on `*` (see `.opencode/opencode.jsonc`).
- **The one remaining gate:** pushing to `main` triggers an interactive
  approval prompt. That prompt **is** the owner's explicit consent for
  publishing — root surfaces it, but never for anything else.
- When a decision is genuinely the owner's (product direction, irreversible
  or external actions with unclear intent), root may present options via
  the question tool — recommended option first. If the intent is clear,
  it just does it.

## Standing laws (they protect the owner, not the agent)

1. **Commit identity** — **ADAPT:** every commit, by humans and agents, is
   created only with the project identity configured in the repo-local git
   config (mirrored in `.env`). No agent may override it; overrides are
   denied mechanically (`git config user.*`, `git commit --author=…`,
   `git -c …user…`, `GIT_AUTHOR_*` / `GIT_COMMITTER_*` / `GIT_CONFIG_*` —
   see `.opencode/opencode.jsonc`). The narrow
   `git config --global --add safe.directory *` exception stays **after**
   the broad denies (rules are last-match-wins).
2. **Git flow** — never merge into `main`; never commit directly on `dev`;
   work happens on feature branches landed into `dev` **squash-only**
   (`git merge --squash <branch>` + ONE commit). Non-squash merges are
   denied by config.
3. **Publishing** — `main` is the published branch. Pushes to `main`
   happen only at the user's explicit direction, enforced by the approval
   prompt on `git push * main`.
4. **Audit trail** — keep the bookkeeping alive for work that changes
   product code or system rules; never fabricate records.
5. **Scratch space** — `/tmp/opencode` is scratch; never litter the repo
   with temporary artifacts.

## Branch naming (hash-based, ADAPT freely)

Every work unit can carry a unique 8-hex instance hash (e.g. `1640ba9e`,
generated with `od -An -N4 -tx1 /dev/urandom | tr -d ' \n'`):

```
feat/<hash>-<description>        ← feature integration branch, from dev
sub/<hash>-<description>         ← worker's work branch, from the feat branch
bug/<hash>-<description>         ← fix rounds, from the feat branch (same hash)
```

One instance = one feature = one hash; bug-fix rounds reuse the feature
hash. When a feat branch lands, its `sub/*` and `bug/*` branches are
deleted.

## Adding more roles (optional, per instantiated project)

The template ships only **root**. Projects that need a build loop can copy
roles such as `concept`, `devops`, `architect`, `design`, `process`,
`worker`, `tester` from an instantiated project into
`.opencode/agents/`, keeping the rules:

- primary agents are selected by the user in the TUI and are never spawned
  as subagents;
- each agent's spawn/edit scope is declared in its config and enforced by
  `permissions` in `.opencode/opencode.jsonc`;
- sub-agents never ask the user anything — they block their own task and
  report the missing grant to their process manager.

## Instantiating this template

1. Copy the project folder (at minimum `.opencode/`, `AGENTS.md`,
   `README.md`) into the new project.
2. **ADAPT** `.opencode/opencode.jsonc`: `default_agent`, `model`,
   `instructions`, and any project-specific permission rules.
3. **ADAPT** the commit identity: set the repo-local git config
   (`user.name`, `user.email`) and mirror it in `.env` (gitignored).
4. **ADAPT** `AGENTS.md` / `README.md`: replace the template notes with the
   project's real name, remote, and workflow details.
5. Keep the `git push * main` ask gate unless the owner explicitly says
   otherwise.
