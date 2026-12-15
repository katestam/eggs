# eggs

One basket for all my agent setup: skills, harness config, MCP servers, and notes on how each of my machines should be set up.

The idea comes from Theo's "Fleet" repo in [MEGA.dev](https://mega.dev) S01E04. This repo is the source of truth. Harnesses (Claude Code, Codex, whatever comes next) are just places it gets copied *to*, so switching harnesses or machines is quick.

## How it works

There are no install scripts. Open an agent in this folder and tell it what you want:

- "I made a new skill called X. Push it out."
- "Configure this machine from eggs."
- "Make skill Y available in Codex too."
- "What's on this machine that isn't in eggs yet?"

The agent reads [`AGENTS.md`](AGENTS.md), which explains the layout and where each harness keeps its files, then does the copying, committing and pushing.

## Layout

```
skills/
  universal/   skills for every harness (the default)
  claude/      skills that only work well with Claude models
  codex/       skills that only work well with Codex / OpenAI models
config/        settings for each harness (never secrets)
mcp/           MCP servers I use and how to connect them
machines/      what each machine is, what's installed, how it's set up
```

Each skill is a folder with a `SKILL.md`. Its frontmatter says where it should go:

```yaml
---
name: my-skill
description: When to use it.
harnesses: [claude, codex]   # where it gets installed
platforms: [darwin, linux]   # which OSes
---
```

## Writing skills

Short and plain beats long and clever. An agent can write the first draft, but I edit the prose myself. The less text, the better.
