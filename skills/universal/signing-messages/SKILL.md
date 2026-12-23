---
name: signing-messages
description: Sign every message you post or edit from a person's account, so readers can see right away that an agent wrote it. Use before you post anything other people read, wherever it goes and whatever tool sends it, including PR descriptions, comments, reviews, replies to people or review agents, issues, Linear comments and Slack messages.
---

Start every message you post or edit from a person's account with a callout, then a blank line, then the message. That covers anything other people read, on any site, sent by any tool, including `gh`, `curl` and MCP tools. The one exception is a PR description, which ends with the callout instead, after a blank line.

On GitHub, use a note callout:

```md
> [!NOTE]
> 🤖 **<model> responding on behalf of <user>**
```

Everywhere else, like Linear and Slack, use one quote line, with that site's bold syntax:

```md
> 🤖 **<model> responding on behalf of <user>**
```

- `<model>` is the model name your harness reports, e.g. `Claude Opus 5.5`. Use the harness name, e.g. `Codex`, only when no model name is available.
- `<user>` is the person's name or GitHub login.
- In a review, the review body and each inline comment get the callout. Each one shows up on its own in a thread.
- If the message starts with a hidden marker line, like `<!-- chromatic-plan -->`, keep the marker as the first line and put the callout right after it. `start-work` and `write-pr` find the plan comment by checking that it starts with that marker.
- When you edit a description, keep the callout where it is.
