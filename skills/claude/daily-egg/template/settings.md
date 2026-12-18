# Settings
_What the daily egg needs to know about you. `/daily-egg` fills this in during setup and changes it when you ask. Never put a token or password here._

## You
- name: TODO
- timezone: TODO            # e.g. America/New_York
- slack user id: TODO       # starts with U
- slack self-DM id: TODO    # starts with D

## Sources
- slack: on                 # required
- linear: off               # on | off
- granola: off
- notion: off
- github: off

## Delivery
- send as: self-DM          # self-DM | bot
- canvas: none              # the egg fills this in on its first real run
- schedule: weekdays 8:00, backup 9:00    # or e.g. Mon-Thu 7:30, backup 8:30

## Voice
- voice: enlightened egg    # enlightened egg | plain | describe your own

## Vault
- vault: TODO                  # the Obsidian vault or folder the egg keeps its notes in
- areas folder: work/          # one folder per area; loops are notes inside it
- days folder: days/           # one note per egg
- state: daily egg/egg state.md
- link style: plain            # plain | wiki (Obsidian [[links]])
- people notes: none           # none | a folder with one note per person, to link to
- meeting notes: off           # off | on (needs granola)
- 1-on-1 notes: 1-on-1s/
- other meeting notes: meetings/
- note templates: none         # none | paths to your own 1-on-1 and meeting templates

## Notes
_Anything else the egg should know, in your own words._
