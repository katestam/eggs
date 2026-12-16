---
name: daily-egg
description: The daily egg, a weekday Slack digest of open loops (what you owe, what you're waiting on, what's new) that remembers them between days. Sets it up, runs it now, does a dry run, or changes how it works. Use for "/daily-egg", "set up the daily egg", "run the egg" or "change the egg".
harnesses: [claude]
platforms: [darwin, linux]
---

# /daily-egg

Arguments: `$ARGUMENTS`

The egg runs in the cloud as a Claude scheduled task, from a **private** GitHub repo that holds its instructions, settings and memory. This folder has only the generic parts: `template/` (the starting repo) and `add-ons/`.

The path of the local checkout of that repo is the one line in `~/.config/daily-egg/repo`. If that file is missing, or the folder it names is, do **Set up**.

- **No arguments**: pull the checkout, read `cloud task` in `settings.md`, and run that task with RemoteTrigger (`run`). Follow with `list_runs` and `get_run_log`, and say what happened. It stops by itself if today's egg already went out.
- **`--dry-run`** (optionally `--since YYYY-MM-DD`): do **Dry run**.
- **`setup`**: do **Set up**. Safe to repeat.
- **`meetings …`**: follow `how meeting notes work.md` in the checkout, if `meeting notes` is on.
- **`update`**: do **Update**.
- **A change to the egg**: do **Change it**.

## Set up

Ask with the harness's question tool, a few questions at a time. Show what you'll create before you create it. Never ask for a token in chat.

### 1. Find the repo

Look first: list the user's GitHub repos (`gh repo list --limit 200 --json nameWithOwner,visibility`). For each with "egg" in its name, check that it holds `how the daily egg works.md` at the root. Only those count. Then always ask, even if there's one match:

- Found: "I found `<repo>`. Use this one, use a different one, or create a new one?"
- Not found: "Do you already have an egg repo? Give me its link, or I'll create a private one called `daily-egg`."

Then:
- If the chosen repo isn't private, stop and say why: it will hold work details. Let them make it private or pick another.
- If they chose an existing repo, ask where to clone it, or use the checkout they already have. Pull it.
- For a new one, ask where to put the checkout (suggest `~/daily-egg`; not Documents, Desktop or Downloads, where macOS blocks background jobs). Create the repo private, clone it there, make the branch `main`, copy everything in `template/` to its root, commit and push.
- Write the checkout's full path to `~/.config/daily-egg/repo`.

If `gh` is missing or signed out, ask them to install it or sign in, then carry on.

### 2. Reuse what's there

If the repo has a filled-in `settings.md`, show it in a few lines and ask: "Keep these, or change something?" If they keep them, skip to step 5. If the repo has instructions but no `settings.md`, it's from before settings existed: fill one in from what the instructions and the cloud task say, show it, and take the new instructions from `template/`. Never replace `open loops.md`, `areas.md`, `daily eggs/` or `closed loops/` in an existing repo.

### 3. Ask how they want it

First see which claude.ai connectors are connected. Slack is required: if it's missing, send them to https://claude.ai/customize/connectors and wait.

Get the name, timezone and Slack user ID from Slack and the system, and confirm them. Find the self-DM's ID by reading one message from a channel with the user's own ID; if that doesn't give one, ask them to open their self-DM in Slack, click its name and copy the ID at the bottom.

Ask: "Use the suggested setup, or customize it?" Show the suggested column. Customize asks about each row.

| Question | Suggested | Other choices |
|---|---|---|
| Sources besides Slack | Whichever of Linear, Granola and Notion are connected | Pick, and GitHub |
| How it arrives | Slack self-DM (no extra setup, but Slack doesn't mark it unread) | Their own bot, which arrives unread |
| When | Weekdays at 8:00, backup an hour later | Any days and time |
| Meetings (if Granola is on) | Pull action items into the egg | Also save each meeting as a markdown note, in Obsidian or any folder; or skip meetings (`granola: off`) |
| Copy of the egg's files on this computer | No | Yes, in Obsidian or any folder |

If they save meeting notes, also ask for the folder and look at how any notes there are named, linked and laid out. Suggest the "On your computer" settings that match, and confirm.

Items come from Slack, Linear and Granola. Notion and GitHub are only for checking whether something is done. GitHub `on` only helps if the cloud task can reach the repos their work is in; otherwise PR states come from Slack and Linear. With Slack alone, say the egg will be thinner and won't list meetings.

Then ask everyone: "Which company-wide channels should the egg always read for news?" Suggest the announcement channels they're in. Put the answer under `## FYI` in `areas.md`, as `- #name (ID)`.

### 4. Ask about the voice

Everyone gets this question: "The egg opens and signs off with one line each. What voice?" Enlightened egg (calm, serene, a little funny), plain (no extra lines), or describe their own.

Fill in `settings.md`, show it, and push it on a yes.

### 5. Dry run

Do **Dry run** and show the egg. The first one looks back 7 days and starts from nothing, so ask what's missing or wrong. Put general corrections in `## Notes` in `settings.md`.

### 6. Bot (only if `send as: bot`)

Skip if their cloud environment already has the secret (ask them). They do this part; the token never goes in chat, a file or the repo.

1. At https://api.slack.com/apps, **Create New App** from a manifest. Paste `add-ons/slack-app.yaml`.
2. **Install App**, then **Allow**. Some workspaces need an admin to approve it.
3. Copy the Bot User OAuth Token from **OAuth & Permissions**.
4. At https://claude.ai/code, edit the cloud environment the egg will use. Under **Network secrets**, **Add secret**: type **Bearer**, website `slack.com`, header `Authorization`, and the token as the value.

Every session in that environment can use the secret, so a separate environment for the egg is safer than a shared one: make one from the environment picker at https://claude.ai/code. In the same dialog, make sure network access allows `slack.com`.

### 7. Cloud task

1. **Look for an existing one.** `RemoteTrigger` `list`, and find any enabled, recurring task whose source is this repo, or that looks like a daily egg from another repo. Found: show it, and reuse it or agree to turn the old one off. Never create a second one. Put its ID in `settings.md`.
2. **Give the cloud access to the repo.** Install the Claude GitHub App (https://github.com/apps/claude) on this repo only. On a Team or Enterprise plan, an owner may need to allow it.
3. **Create it.** Use the `schedule` skill for the request's shape, the connector and environment IDs, and nothing else: the answers are below. Show the full setup, and create it on a yes:
   - name: `Daily egg`
   - schedule: `CRON_TZ=<timezone>`, at the chosen hour and the next one (weekdays at 8:00 is `0 8,9 * * 1-5`)
   - source: the egg repo
   - model: the strongest Opus model they can use
   - allowed tools: `preset:default`, `Task`, `Bash`, `Glob`, `Grep`, `Read`, `Edit`, `Write` (it uses subagents)
   - connectors: only the sources that are on
   - environment: the one with the bot's secret, if there is one
   - prompt:
     ```
     Read `how the daily egg works.md` in this repo in full and follow it exactly, as a scheduled cloud run.

     Push straight to main, never to another branch.
     ```
4. Write the task's ID and link to `settings.md` and push.
5. **Test it for real.** Ask first, since this sends an egg. Run it, read the log, and confirm four things: the egg arrived, the canvas was made, `settings.md` has the canvas ID, and `daily eggs/<today>.md` is on `main`. To test again the same day, delete today's egg file from the repo first.

### 8. On this computer (only if notes or copies are on)

The cloud can't write to this computer, so a small local task does. Tell them before they choose it: it runs only while the Claude desktop app is open and the computer is awake, and it catches up later. The egg itself is not affected. This part is tested on a Mac only.

1. Copy `add-ons/how meeting notes work.md` to the repo's root, commit and push.
2. Keep the checkout fresh: copy `add-ons/pull.plist` to `~/Library/LaunchAgents/daily-egg-pull.plist`, replace `CHECKOUT` with the checkout's path, and load it with `launchctl bootstrap gui/$(id -u) <file>`. Check `/tmp/daily-egg-pull.log`: if it can't sign in to GitHub, fix that first. Skip this if something already pulls the checkout.
3. Have them create a scheduled task in the Claude desktop app, hourly on weekdays, with access to the checkout, the notes folder and the copies folder (whichever are on), and Granola connected. Its prompt: "Read `<checkout>/how meeting notes work.md` and follow it exactly, as a scheduled run." Have them run it once by hand and approve what it asks for, so it doesn't stall later. If a task already does this, leave it alone.

Finish by saying what was set up, when the next egg comes, and how to change it.

## Dry run

1. Pull the checkout and copy it to a temporary folder. Work only there.
2. Read `how the daily egg works.md` in full and follow it as a dry run.
3. Print the egg in chat. Don't post, change the canvas, commit or push. Delete the copy.

## Change it

- **About this person** (sources, time, voice, delivery, a preference): change `settings.md`. A new time also needs the cloud task's schedule updated, and a source turned on also needs its connector added to the task.
- **About how every egg works**: change `template/` in the repo this skill came from, if they have it, then do **Update**. If they don't, put it in `## Notes` in `settings.md`.

Show the change, and commit and push only on a yes.

## Update

The private repo has its own copy of the instructions, so a change here never reaches a running egg by itself.

1. Compare `how the daily egg works.md` (and `how meeting notes work.md`, if the repo has it) with the copy in this folder.
2. If the repo's copy has its own edits, show them and ask what to keep. Suggest moving them to `## Notes` in `settings.md`.
3. Add any setting that's new in `template/settings.md`, with its default, and say what it does.
4. Show the diff, do a dry run, and push on a yes.
