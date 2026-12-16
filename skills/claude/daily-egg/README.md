# daily-egg

A morning message in Slack with everything you owe, everything you're waiting on, and what's new, grouped by what you're working on. It remembers open loops from day to day, checks whether they're done, and links every line to its source.

You can tick things off in a Slack canvas, or reply to yourself with `egg done …`, `egg drop …`, `egg remind me Thu about …`, or `egg off until Jan 5`.

## What you need

- A paid Claude plan with [cloud scheduled tasks](https://code.claude.com/docs/en/routines), and Claude Code
- Slack, connected at [claude.ai](https://claude.ai/customize/connectors)
- A GitHub account and the `gh` CLI, for a private repo that holds the egg's memory

Linear and Granola are optional, and add tickets and meetings. Notion and GitHub are optional too, and help it check what's done. So is a Slack bot, which makes the egg show up as unread.

## Set it up

Copy this folder to `~/.claude/skills/daily-egg/`, start a new Claude Code session, and say `/daily-egg setup`. It looks for a repo you already have, asks how you want it, and shows you a sample before anything is scheduled.

On a second computer, do the same. It finds your repo and keeps your settings.

Saving meeting notes or copies to your own computer is optional, and it's the one part that isn't in the cloud: it runs only while the Claude desktop app is open and the computer is awake.

## What's private

This folder has nothing about you in it. Your settings, loops and past eggs stay in your private repo. A bot token, if you use one, lives only in your Claude cloud environment.

The egg reads a lot of your Slack, so check that your company is fine with that.

## Turning it off

Deleting this folder doesn't stop the egg. Delete its task at [claude.ai/code/routines](https://claude.ai/code/routines) and, if you made a bot, its Slack app. If you saved notes or copies on your computer, delete that desktop task too, run `launchctl bootout gui/$(id -u)/daily-egg-pull`, and delete `~/Library/LaunchAgents/daily-egg-pull.plist`.
