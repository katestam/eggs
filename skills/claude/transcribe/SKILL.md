---
name: transcribe
description: Transcribe YouTube actual-play podcast episodes with Kate's WhisperX + diarization pipeline (~/transcription-pipeline) into the matching Obsidian vault, then resolve speaker labels. Use for `/transcribe <show>` (e.g. `sotb` = Glass Cannon's Shadows of the Broken, `tfc` = Time For Chaos), `/transcribe <show> <url>`, or whenever Kate asks to "transcribe" a YouTube link or catch up on new episodes of one of these shows. Never scrape YouTube captions instead.
argument-hint: "[show] [youtube-url]"
platforms: [darwin]
---

# /transcribe

Arguments: `$ARGUMENTS`

Pipeline repo: `~/transcription-pipeline` (`run_pipeline.sh`). Each show is one config file, `~/transcription-pipeline/shows/<show>.conf`. It sets `PLAYLIST_URL`, `WORK_DIR` (that show's `audio/`, `json/` and `downloaded.txt`), `VAULT_DIR`, `SPEAKER_HINT`, `TITLE_FILTER` and `EPISODE_REGEX`. Read the conf for the show you're working on; don't hardcode its paths.

| show | what | vault |
|---|---|---|
| `sotb` | The Glass Cannon Podcast: *Shadows of the Broken* (Shadowdark). The playlist also holds The Gloaming, which is filtered out. | `~/Documents/obsidian/sotb` |
| `tfc` | *Time For Chaos* (Call of Cthulhu, Masks of Nyarlathotep) | `~/Documents/obsidian/time4chaos` |

## 1. Work out what to run
- **No arguments:** list the shows (`ls ~/transcription-pipeline/shows/*.conf`) and ask which one.
- **`<show>`:** sync the whole show. That's every playlist entry that passes the filter and isn't in the show's `downloaded.txt`.
- **`<show> <url>`:** just that video. Add `--single`.
- **A bare `<url>`:**
  - Compare its full `list=` id with each conf's `PLAYLIST_URL`. Use an exact match: both playlists start with `PLz3Be--ot61`, so a prefix proves nothing. On a match, treat it as `<show> <url>`.
  - With no match, or no `list=` param, ask Kate which show it belongs to. If it's a new show, offer to add a conf and vault, following the "Adding a show" section in the repo README.

## 2. Preview
Run `~/transcription-pipeline/run_pipeline.sh --show <show> [--single] --list [url]` and tell Kate what's pending: the episodes, total audio and the ETA. If nothing is pending, say so and stop.

## 3. Launch detached
A run can take many hours (rtf is about 0.64 on CPU, so roughly 40 min of processing per hour of audio). Launch it so it survives this session:

```bash
cd ~/transcription-pipeline && mkdir -p logs
# don't start a second run of the same show
[ -f logs/<show>.pid ] && kill -0 "$(cat logs/<show>.pid)" 2>/dev/null && echo "ALREADY RUNNING"
nohup ./run_pipeline.sh --show <show> [--single "<url>"] > logs/<show>_$(date +%F_%H%M).log 2>&1 &
echo $! > logs/<show>.pid
```

- If a run is already going, report on its log instead of starting another.
- Remind Kate to keep the Mac on AC power. `caffeinate` holds off idle sleep, but system sleep is only blocked on AC.

## 4. Wait for it to finish
Use a background Bash (`run_in_background: true`), not Monitor (Monitor is capped at 30 min), and don't poll by hand:

```bash
P=$(cat ~/transcription-pipeline/logs/<show>.pid); until ! kill -0 "$P" 2>/dev/null; do sleep 60; done; tail -20 <log>
```

This returns whether the run succeeded or crashed. Then grep the log instead of reading it whole, since logs run 1–3 MB of whisperx segment output:

```bash
grep -E 'Wrote|\[verify\]|MISMATCH|FAILED|NOTE:|Error|Traceback' <log>
```

- **Done.** `Wrote <path>` lines are the new transcripts.
- **`MISMATCH`.** The audio was truncated even after a re-download. Tell Kate; the next run retries it.
- **`FAILED`.** whisperx crashed on that file. Re-running resumes; each finished file's json is already on disk.
- **`NOTE:`.** The title had no episode number, so the file is named after the raw title. Ask Kate what to rename it to.

If the session ended mid-run, the job keeps going. Next time, check the pidfile and the newest log before doing anything else.

## 5. Resolve speakers, right away
Do this without waiting to be asked. Follow the show vault's `README.md`, which wins over this file if they differ.
1. The run's log already contains fingerprints. To re-derive one, run `~/transcription-pipeline/venv/bin/python ~/transcription-pipeline/fingerprint_speakers.py <WORK_DIR>/json/<base>.json`.
2. Treat the show's `SPEAKER_HINT` file as a hint only. Label order changes from episode to episode.
3. Use context clues, in roughly this order of reliability:
   1. Someone is addressed by name and replies.
   2. A player narrates their own character in the third person.
   3. The vault's `index/cast.md` mapping.
4. One person can split into several clusters. Merge them.
5. Don't flag the "Glass Cannon Network" bumper line.
6. When the evidence is thin, ask Kate. Never guess silently.
7. Replace every `SPEAKER_##` in the vault transcript, in place.
8. Update the show's `SPEAKER_HINT` json, `index/cast.md`, the ASR misspelling fixes listed in `index/glossary.md`, and `PROGRESS.md`. For PROGRESS, log the video id, air date, runtime, the `[verify]` result, the speaker clusters and the ASR fixes.

## 6. Afterwards
Stop once speakers are resolved: report which episodes are now `resolved` and anything left for Kate. **Don't offer to process transcripts into campaign notes.** Kate runs that in a separate agent with the vault's `process-transcript` skill, so a `/transcribe` session is for transcribing only.

Manual fallback if something goes wrong: `./run_pipeline.sh --help`. Legacy `./run_pipeline.sh [--single] <url>` without `--show` still means Time For Chaos.
