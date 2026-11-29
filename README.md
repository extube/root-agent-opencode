# root-agent-opencode

> **This project is a TEMPLATE for other projects.** It ships the
> root-agent-first agent architecture: copy it, adapt the marked places
> (see AGENTS.md "Instantiating this template"), and go.

## What is the root agent?

**Root** is the default primary OpenCode agent of this template — the
owner's universal agent with full access:

| Property | Value |
| --- | --- |
| Config | `.opencode/agents/root.md` |
| Mode | `primary` (default agent, see `.opencode/opencode.jsonc`) |
| Color | `#e05561` (red) |
| Steps cap | 500 |
| Permissions | `shell`, `edit`, `webfetch`, `subagent` → **allow on `*`** |
| The one gate | `git push * main` → **ask** (the approval prompt IS the owner's publishing consent) |

Root **never asks for permission** — no "may I edit this file", no "should
I run this command". It diagnoses, decides, acts, and reports afterwards.
It may edit any file in the project and other directories, manage
git/branches/merges, spawn subagents, and change environment settings
(`.opencode/**`, AGENTS.md, Makefile, scripts/**). Only when a decision is
genuinely the owner's (product direction, irreversible/external actions
with unclear intent) may it present options via the question tool — and if
the intent is clear, it just does it.

The standing laws it still respects (commit identity, squash-only `dev`
landings, approval-gated `main` pushes) are documented in
[AGENTS.md](AGENTS.md) — they protect the owner, they don't bind the agent.

## Layout

```
.opencode/
  agents/root.md      ← the root agent definition (copy the settings source)
  opencode.jsonc      ← permissions & git-policy guardrails
AGENTS.md             ← rules for agents/contributors (template notes inside)
README.md             ← this file
index.html            ← TUI-style info page about the root agent
                        (includes the pixel-art "root user", drawn natively
                        in CSS/JS with the red #e05561 palette — no image
                        assets, no gradients)
```

## Using this template in a new project

1. Copy `.opencode/`, `AGENTS.md`, `README.md` into the new project root.
2. Adapt `.opencode/opencode.jsonc` (`default_agent`, `model`,
   instructions, project-specific permission rules) and set the repo-local
   git identity (see AGENTS.md).
3. Replace the template notes with the project's real name, remote, and
   workflow.
4. Keep the `git push * main` ask gate unless the owner explicitly says
   otherwise.

## Viewing the info page

`index.html` is a static, dependency-free page — open it directly in a
browser, or serve it:

```bash
python3 -m http.server 8000
# → http://localhost:8000/index.html
```
