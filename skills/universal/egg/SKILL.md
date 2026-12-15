---
name: egg
description: Save a skill, setting or MCP server to Kate's eggs repo (~/code/eggs) and distribute it. Use when Kate says "add this to eggs", "put this in eggs" or "save this skill everywhere", or when she makes or changes a skill or harness setting outside eggs.
harnesses: [claude, codex]
platforms: [darwin, linux]
---

# egg

`~/code/eggs` is the source of truth for skills, harness config and MCP servers.

1. Read `~/code/eggs/AGENTS.md`.
2. Put the thing in the right place in eggs. Never include secrets, since the repo is public.
3. Commit and push.
4. Copy it to where each target harness reads it on this machine.
5. Say what changed and where it went.
