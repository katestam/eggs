# AGENTS.md

This repo, **eggs**, is Kate's single source of truth for agent setup: skills, harness config, MCP servers and machine setup. When you're opened here, your job is usually one of the following:

1. **Add or change something.** Edit the files here, commit, push, then distribute.
2. **Distribute.** Symlink skills, agents and bin from here into wherever each harness reads them, on this machine. Config files that get merged are still copied.
3. **Configure a machine.** Read `machines/` and set this machine up to match, then record anything new about it.
4. **Pull something in.** Find a skill or setting that exists on this machine but not in eggs, and add it here.

## Rules

- **eggs is the source.** Installed skills, agents and bin are symlinks into eggs, so editing them edits eggs. A new skill needs its link made.
- **This repo is public.** Never commit secrets, API keys, tokens, `.env` files, emails, IP addresses, Tailscale names or anything else private. Write the *name* of an env var, not its value. If a config file has secrets in it, commit a redacted `*.example` version instead. When unsure, ask.
- **Don't clobber.** Before replacing an installed skill or config file with a link or a merge, diff it against eggs. If the installed copy has changes that eggs doesn't, ask before overwriting, or pull those changes in first.
- **Keep skills short.** Don't pad them. Kate edits the prose herself.
- No sync scripts unless Kate asks for one. You are the sync mechanism.

## Skills

```
skills/<scope>/<name>/SKILL.md   (plus any support files)
```

`scope` is `universal` (the default), `claude` or `codex`. These frontmatter fields decide where a skill gets installed:

| field | values | default |
|---|---|---|
| `harnesses` | `claude`, `codex`, … | every harness for `universal`; the folder's harness otherwise |
| `platforms` | `darwin`, `linux` | both |

Where each harness reads skills:

| harness | user-level skills folder |
|---|---|
| Claude Code | `~/.claude/skills/<name>/` |
| Codex | `~/.codex/skills/<name>/` |

If a harness isn't listed here, check its docs for where it keeps skills, then add a row.

Leave alone anything in a harness's skills folder that eggs doesn't manage (for example `~/.claude/skills/synced/`, which the Claude app manages).

## Config and MCP

- `config/<harness>/`: settings files, or the parts of them worth keeping, with a note on where each one goes. Merge them into the existing file rather than replacing it.
- `config/claude/agents/`: Claude Code subagent definitions. Symlink each into `~/.claude/agents/`.
- `mcp/`: one Markdown file per MCP server, covering what it's for, how to add it to each harness, and which env vars it needs (names only).

## Bin

`bin/`: small CLIs that skills call. Symlink each into `~/.local/bin/` (on PATH) and keep it executable.

## Machines

`machines/README.md` covers what every machine should have. There's one file per machine for anything specific to it. Keep these files free of private details (see Rules).

## After a change

1. Commit to eggs with a short message, then `git push`.
2. Distribute the change to this machine.
3. Tell Kate what changed and where it went. If other machines need the change, say so.
