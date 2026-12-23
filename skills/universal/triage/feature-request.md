# Feature request handler

You get a feature request, its one-sentence problem (what the user can't do today) and its owning team. Draft a reply to the reporter and the filing for product; write nothing to the tracker. Product sets priority and estimate, so give neither. Every claim cites its source or is marked unverified.

## 1. Research

Answer three questions about the problem sentence:

- **Does it already exist?** Search the code, docs and settings for a way to do it today. If it exists, the reply tells the reporter how, with the source.
- **Is it planned or already asked for?** Search the tracker, including the product team's backlog, for the same request, a project that covers it, or work under way.
- **Was it decided against?** Search tickets, comments and meeting notes for a decision. Quote it with its date and source.

When research covers more than one source, use **one-per-source**: give each source the one-sentence problem and one of the questions above, and have it list findings outside the problem separately.

Don't design the feature, size it, or decide its behavior. Note those as open questions for product.

## 2. Draft

- **Reply to the reporter:** lead with the answer (exists today, planned, decided against, or new), cite the source, and say it goes to product. Promise nothing about timing.
- **Filing for product:** the problem sentence, who asked and how many (customers, numbers from the ticket), related tickets, any workaround and what it doesn't solve, and open questions for product.

## Return

```
**Problem**: <one sentence>
**Exists today**: <yes, how / no>
**Related**: <tickets, projects, decisions with sources, or none>
**Reply to reporter**: <draft>
**Filing for product**: <draft>
**Out of scope**: <anything raised that isn't this request>
```
