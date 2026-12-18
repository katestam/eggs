---
name: daily-egg
description: The daily egg, a weekday Slack digest of open loops (what you owe, what you're waiting on, what's new) that remembers them between days as notes in your Obsidian vault. Sets it up, runs it now, does a dry run, or changes how it works. Use for "/daily-egg", "set up the daily egg", "run the egg" or "change the egg".
harnesses: [claude]
platforms: [darwin]
---

# /daily-egg

Arguments: `$ARGUMENTS`

The egg runs on this computer, from a scheduled task in the Claude desktop app. It follows `how the daily egg works.md` in this folder, and keeps its memory as notes in the owner's vault. Everything about the owner is in their `settings.md`, in the vault; its path is the one line in `~/.config/daily-egg/settings`. If that file is missing, or the file it names is, do **Set up**.

- **No arguments**: read `how the daily egg works.md` in full and follow it, as a run by hand. Step 0 still applies; say so if it stops.
- **`--dry-run`** (optionally `--since YYYY-MM-DD`): the same, as a dry run. Print the egg in chat.
- **`setup`**: do **Set up**. Safe to repeat.
- **`meetings …`**: follow `add-ons/how meeting notes work.md`, if `meeting notes` is on.
- **A change to the egg**: do **Change it**.

## Set up

Ask with the harness's question tool, a few questions at a time. Show what you'll create before you create it. Never ask for a token in chat.

### 1. Find the vault

Ask where their notes live: an Obsidian vault, or any folder. Look at its folders and a few notes to see how it's laid out: a folder of projects (e.g. `work/`), periodic notes (days, weeks, months), people notes, and how properties and links are written. Suggest an `areas folder`, `days folder` and `state` path that fit, and confirm.

If it already has egg notes (tagged `base-loop` or `base-area`) or a `settings.md` for the egg, reuse them: show the settings in a few lines and ask "Keep these, or change something?" Never replace or delete existing egg notes.

Otherwise copy `template/settings.md` and `template/egg state.md` to the paths they chose. Write the settings file's full path to `~/.config/daily-egg/settings`.

### 2. Ask how they want it

First see which claude.ai connectors are connected. Slack is required: if it's missing, send them to https://claude.ai/customize/connectors and wait.

Get the name, timezone and Slack user ID from Slack and the system, and confirm them. Find the self-DM's ID by reading one message from a channel with the user's own ID; if that doesn't give one, ask them to open their self-DM in Slack, click its name and copy the ID at the bottom.

Ask: "Use the suggested setup, or customize it?" Show the suggested column. Customize asks about each row.

| Question | Suggested | Other choices |
|---|---|---|
| Sources besides Slack | Whichever of Linear, Granola and Notion are connected | Pick, and GitHub |
| How it arrives | Slack self-DM (no extra setup, but Slack doesn't mark it unread) | Their own bot, which arrives unread |
| When | Weekdays at 8:00, backup an hour later | Any days and time |
| Meetings (if Granola is on) | Pull action items into the egg | Also save each meeting as a note in the vault; or skip meetings (`granola: off`) |

If they save meeting notes, also ask where, and look at how any notes there are named, linked and laid out. Suggest the settings that match, and confirm.

Items come from Slack, Linear and Granola. Notion and GitHub are only for checking whether something is done. With Slack alone, say the egg will be thinner and won't list meetings.

Then ask everyone: "Which company-wide channels should the egg always read for news?" Suggest the announcement channels they're in. Put the answer under `## fyi` in the state note, as `- #name (ID)`.

### 3. Ask about the voice

Everyone gets this question: "The egg opens and signs off with one line each. What voice?" Enlightened egg (calm, serene, a little funny), plain (no extra lines), or describe their own.

Fill in `settings.md` and show it.

### 4. Dry run

Do a dry run and show the egg. The first one looks back 7 days and starts from nothing, so ask what's missing or wrong. Put general corrections in `## Notes` in `settings.md`.

### 5. Bot (only if `send as: bot`)

They do this part; the token never goes in chat, a file or a note.

1. At https://api.slack.com/apps, **Create New App** from a manifest. Paste `add-ons/slack-app.yaml`.
2. **Install App**, then **Allow**. Some workspaces need an admin to approve it.
3. Copy the Bot User OAuth Token from **OAuth & Permissions**.
4. In Terminal, run `security add-generic-password -U -s daily-egg-slack-bot -a "$USER" -T /usr/bin/security -w` and paste the token when it asks.

### 6. Scheduled task

1. **Look for an existing one** in the Claude desktop app's scheduled tasks that runs the egg. Found: reuse it. Never make a second one.
2. Have them create one in the Claude desktop app: weekdays at the chosen hour and the next one, with access to the vault, and the connectors for the sources that are on. Its prompt: "Read `<this folder>/how the daily egg works.md` in full and follow it exactly, as a scheduled run." Have them run it once by hand and approve what it asks for, so it doesn't stall later.
3. **Wake the computer.** The task only runs while the computer is awake and the app is open. Have them run `sudo pmset repeat wakeorpoweron MTWRF <5 minutes before the hour>:00` (e.g. `07:55:00`), and keep the app open. Tell them a closed laptop on battery may still miss a morning; the backup run and the next run catch up.
4. **Meeting notes** (if on): a second task, hourly on weekdays, with access to the vault and Granola connected. Its prompt: "Read `<this folder>/add-ons/how meeting notes work.md` and follow it exactly, as a scheduled run."

Finish by saying what was set up, when the next egg comes, and how to change it.

## Change it

- **About this person** (sources, time, voice, delivery, a preference): change `settings.md`. A new time also needs the scheduled task changed in the app.
- **About how every egg works**: change `how the daily egg works.md` in this folder. It's the one copy, so the next run uses it.

Show the change before making it.
