---
name: signing-messages
description: Sign every message you post or edit from a person's account, so readers can see right away that an agent wrote it. Use before you post anything other people read, wherever it goes and whatever tool sends it, including PR descriptions, comments, reviews, replies to people or review agents, issues, Linear comments and Slack messages.
---

End every message you post or edit from a person's account with a blank line, then this signature. That covers anything other people read, on any site, sent by any tool, including `gh`, `curl` and MCP tools. Use the site's bold syntax, like single asterisks in Slack.

```md
> 🤖 **<model> responding on behalf of <user>**
```

A PR description ends with a note callout instead:

```md
> [!NOTE]
> 🤖 **<model> responding on behalf of <user>**
```

- `<model>` is the model name your harness reports, e.g. `Claude Opus 5.5`. Use the harness name, e.g. `Codex`, only when no model name is available.
- `<user>` is the person's name or GitHub login.
- In a review, the review body and each inline comment get the signature. Each one shows up on its own in a thread.
- When you edit a message, keep the signature at the bottom.
