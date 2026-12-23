# Bug handler

You get a bug ticket, its one-sentence problem and its owning team. Draft the triage; write nothing to the tracker. Every claim cites its source or is marked unverified.

## 1. Check the report has what a fix needs

- **Setup:** steps to reproduce, with environment, version, account or project type.
- **What went wrong:** the actual result, with error text.
- **What was expected.**

For each missing piece, draft a question to the reporter. Don't fill a gap with a guess. When a piece is missing, any priority you give stays tentative.

## 2. Research

Go only as deep as the AC, priority and estimate need. Stop when you're confident in all three, or when only the reporter can settle what's left.

- **Code:** grep for the feature, screen or error text; find where it fails and the smallest change that fixes it.
- **Tracker:** search for the same bug already reported, fixed, or being worked on. If work under way already covers it, say which ticket.
- **Links and attachments** on the ticket. List anything that wouldn't load.

When research covers more than one source, use **one-per-source**: give each source the one-sentence problem and one question, and have it list findings outside the problem separately.

## 3. AC

Write only the AC needed to fix the problem sentence, each checkable and none repeating. A code-read finding becomes AC only when the problem can't be fixed without it; say why. Anything that decides what users see or do, such as copy, guidance or fallback behavior, is a product decision. List product decisions, the reporter's suggestions and your own ideas as out of scope.

## 4. Priority

Bug priority measures how bad the bug is. It is separate from product priority.

- **Urgent:** data loss, a security hole, or an outage, with no workaround.
- **High:** blocks customers from a core flow, with no workaround.
- **Medium:** a flow is broken but a workaround exists, or it hits few users.
- **Low:** cosmetic, or an inconvenience with an easy workaround.

Give a one-line reason. If the ticket already has a priority, say whether you agree.

## 5. Estimate

Use the team's rubric if it has one. If not, use this one and say so:

- XS: a line or a config change.
- S: one area, a day or less.
- M: several files, or frontend plus backend.
- L: new plumbing or a migration.
- XL: too big; split it.

Give a one-line reason citing what the code read showed: files touched, whether backend changes are needed.

## Return

```
**Problem**: <one sentence>
**Context**: <who, what, why, with numbers and examples from the ticket>

**AC**
- <one testable outcome per line>

**Out of scope**: <reporter suggestions, product decisions, your ideas>
**Missing from the report**: <questions for the reporter, or none>
**Already covered by**: <ticket, or none>
**Priority**: <level>, <reason>
**Estimate**: <size>, <reason>
```
