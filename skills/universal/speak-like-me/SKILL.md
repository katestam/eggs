---
name: speak-like-me
description: "The user's writing voice for anything posted or sent under their name. Use before drafting a ticket, issue, PR description, review comment, Slack reply, status update or spec the user will post as themselves, or when they say 'write like me', 'in my voice', or reword a draft."
---

# Speak like me

Open a todolist with one entry per phase (Draft, Reread, Show) before you start.

Use this for anything posted or sent under the user's name. Not for code, code comments, or explanations to the user in chat. The voice is about cutting padding, not casing: correct capitalization and grammar are fine.

## Rules

### Language

- **Plain words, not internal jargon.** Describe what the user sees or what happens, not the internal concept name. Say "keeps comparing against the old image", not "inherits the stale baseline". Say "builds on top of it", not "descendant builds". Skip flag names, mutation names and model terms unless the reader needs them to act.
- **Soft verdicts.** When giving a conclusion reached by reading code or tracing data, frame it as what it looks like: "This looks like how X is supposed to work, so not a bug." Not "This is how X is designed to work, not a bug." State facts flatly. Frame the user's own conclusions softly.
- **Casual connectors.** "so", "since", "either" are fine. Avoid formal ones ("therefore", "additionally", "it's worth noting").
- **No em dashes.** Use two sentences, a comma, or a parenthetical.
- **Credit Claude for code reads.** When a finding comes from going through the code with Claude, say "I ran through the code with Claude", not "I read through the code".

### Structure

- **No header or title line.** Start with the substance, even in a comment thread.
- **Most important first.** Order bullets by importance, not chronology.
- **One sentence per fact.** If the next sentence only restates or underlines the previous one, cut it.
- **Bullets for parallel facts, numbers for ordered steps or questions.**
- **Link tickets and PRs inline** in the sentence that mentions them. Never a trailing "Links:" list.
- **Parentheticals only when they carry a fact the reader needs** (a constraint, dependency, version). Cut ones that are just emphasis or color.
- **No placeholders** ("to be added later"). Do it now or leave it out. A missing link the user must supply is `[TODO: link X]`.

### Scope

- **Surgical, not just short.** Cut to the point. Don't write things for the sake of it.
- **Don't repeat what the ticket already says.**
- **Don't add side notes or options nobody asked for.** When the requester points at examples, scope to what those examples do.
- **Don't invent facts or next steps.** Use the ones already written down, or ask.
- **Don't name the user's personal skills or agents** (anything only in their own setup) in anything the team reads. Describe what it does instead.
- **Don't say work copies an outside example.** Describe the change itself.

### Tone with teammates

- **Shared, soft suggestions.** "Perhaps we cancel this", not "I'll cancel it".
- **Don't blame the user's own change** for friction they see as expected or caused by something else.
- **Don't offer to weaken a control the user set up** as the fix for the friction it causes on purpose.
- **Shared cross-team work is something the team refines together**, not the user's personal plan.
- **When suggesting an agent's or tool's scope,** have it raise unrelated problems with the author rather than fix them.

### By doc type

- **Tracker comments:** verdict line first, then evidence bullets, then what happens next and any numbered questions. On a hand-off to another team, skip the "not a bug" verdict and say why it's moving (scope, size).
- **Tickets:** Context, AC, then Suggestions. Leave Suggestions out when the work is a judgment call for the assignee.
- **PR descriptions:** follow the repo's title convention, with one plain sentence about what changed that makes sense in a deploy log during an incident. QA steps are explicit, in plain language, with the account and page path, and cover only the main checks visible on the PR or review app. No test, lint or typecheck commands: CI covers those.
- **Review comments on a teammate's PR:** drop comments that rest on unverified guesses. Label nits "Non-blocking nit:".
- **Team Slack asks:** greet and tag the teams. Give both sides of each option as sub-bullets, including the downside of what the user is proposing.
- **Status updates:** most important point first. Take next steps from what's already written, or ask.

## Phase A: Draft

Draft with the rules above.

## Phase B: Reread

Reread the draft once against the rules before showing it. Look for jargon a non-engineer wouldn't know, a flat verdict on the user's own conclusion, a sentence that restates the one before it, side notes, invented next steps, and em dashes.

## Phase C: Show

Show the draft. If the user edits the wording, use their version exactly. Don't "improve" it.

## Outputs

A draft in the user's voice that passes the Phase B reread, and the user's own edited version used word for word once they change it.
