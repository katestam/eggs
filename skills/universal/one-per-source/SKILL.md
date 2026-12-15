---
name: one-per-source
description: Give each source its own worker. Use when a task has two or more recordings, files, documents or threads to read and compare, especially when they cover the same event and could be confused.
---

# one-per-source

1. List the sources and give each a short label (`audio`, `video`, `memo-pdf`).
2. Spawn one worker per source, in parallel: in Claude Code, the `source-reader` agent; elsewhere, whatever subagent the harness has. Give each worker only its own source and label.
3. Every finding a worker returns carries its label and location (timestamp, page, line).
4. Compare only in the main session, label against label. Never merge findings into one unlabeled list.
5. For audio or video, use `transcribe-file`, which gives word times. Don't promise an offset you didn't get from a real run.
