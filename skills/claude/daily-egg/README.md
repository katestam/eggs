# daily-egg

A morning message in Slack with everything you owe, everything you're waiting on, and what's new, grouped by what you're working on. It remembers open loops from day to day as notes in your Obsidian vault, checks whether they're done, and links every line to its source.

You can tick things off in a Slack canvas, reply to yourself with `egg done …`, `egg drop …`, `egg remind me Thu about …` or `egg off until Jan 5`, or edit the loop notes in Obsidian.

## What you need

- A Mac with the Claude desktop app and Claude Code
- Slack, connected at [claude.ai](https://claude.ai/customize/connectors)
- An Obsidian vault, or any folder of markdown notes

Linear and Granola are optional, and add tickets and meetings. Notion and GitHub are optional too, and help it check what's done. So is a Slack bot, which makes the egg show up as unread.

## Set it up

Link or copy this folder to `~/.claude/skills/daily-egg/`, start a new Claude Code session, and say `/daily-egg setup`. It looks at how your vault is laid out, asks how you want the egg, and shows you a sample before anything is scheduled.

The egg runs while your computer is awake and the Claude app is open. Setup schedules a wake a few minutes before it.

## What's private

This folder has nothing about you in it. Your settings, loops and past eggs are notes in your own vault. A bot token, if you use one, lives in your Mac's keychain.

The egg reads a lot of your Slack, so check that your company is fine with that.

## The notes it keeps

- One folder per area (a project or team), with an area note tagged `base-area`.
- One note per loop in its area's folder, tagged `base-loop`. Closed loops keep their notes.
- One note per egg in your days folder.

Nothing is ever deleted.

## Turning it off

Delete its scheduled tasks in the Claude desktop app, run `sudo pmset repeat cancel`, and, if you made a bot, delete its Slack app and run `security delete-generic-password -s daily-egg-slack-bot`. Your notes stay.
