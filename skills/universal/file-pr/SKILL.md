---
name: file-pr
description: File a concise pull request. Use when the user asks to file, open, or create a PR.
---

# File PR

If the repo has its own PR rules, such as a PR template or a PR skill, follow
them. They win over this skill, which fills the gaps.

Before filing, check whether a PR for this branch already exists. Review the
diff locally against the base branch (usually `origin/main`) to make sure its
contents match the goal.

PR titles usually become commit messages, so follow the repository's title
conventions. Look at recently merged PRs and Git history for examples. Prefer a
concise, human-readable title that explains why the change matters:

BAD

> ❌ fix(flock): cap concurrent honk requests at 25 with p-limit

GOOD

> ✅ fix(flock): stop big flocks from timing out by honking 25 geese at a time

Open the description with a simple explanation of the problem based on the
user's original prompt, then briefly explain the solution. Do not lead with an
implementation inventory:

BAD

> ❌ Page resolution matched the goose ID only. A link addresses a goose by its full key, `goose-<pondId>-<gooseId>`, built by `buildGooseKey` in `Goose.activeElementId`. `Pond.geeseByPage` discarded the pond suffix, so `findIndex(geese, { gooseId })` landed on the first goose with that ID. A miss returned -1, and `Math.floor(-1 / pageSize) + 1` computed page 0 with a negative offset.

GOOD

> ✅ Clicking **See this goose** in a comment opened the wrong page of the pond, or said "This goose has flown south", when the goose wasn't on the first page. Now it opens the page the goose is on.

Include a brief Verification section stating how you proved the change (repro
command output, temporary test run before cleanup, scenario run, or
before/after captures). When no permanent test cleared the repo's bar, write
`Tests kept: none` and show the proof instead.

End the description with the model name and harness that made the changes, for
example `Created with <model> in <harness>.` Include subagent models that wrote
part of the change. Use the human-readable model name reported by the harness,
runtime info, or model catalog rather than a raw slug. Treat models reported by
the harness as public by default; do not omit or replace a known model name
because it is newer than your training cutoff or unfamiliar. Use the harness
name alone only when the harness does not expose a model identity, and never
substitute another model's name. This line replaces any footer the harness adds,
such as `🤖 Generated with Claude Code`, so there is only one.

Before submission, check the title, description, quotes, and attachments for
secrets and private details.

Open a real PR rather than a draft so review bots run. If `gh pr create` fails
because the GraphQL rate limit is used up, open it through REST with
`gh api repos/<owner>/<repo>/pulls -f title=... -f head=... -f base=... -F body=@<file>`. If the user also asked
to babysit it, continue with the `babysit-pr` skill.

Do not post a follow-up PR comment unless it serves the user's request. When a
comment is needed, use the `leaving-pr-comments` skill.
