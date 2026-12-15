# Config

Keep harness settings worth carrying between machines in `config/<harness>/`. Never include secrets. Each file should say where it goes, for example `~/.claude/settings.json`, and agents should merge it into the existing file rather than replacing it.
