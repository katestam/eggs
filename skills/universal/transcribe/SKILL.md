---
name: transcribe
description: Transcribe audio or video. Use for `/transcribe <show>`, `/transcribe <show> <url>`, a YouTube link to transcribe, catching up on a show's new episodes, or a local recording that needs a word-timed transcript. Never scrape YouTube captions instead.
argument-hint: "[show | file] [youtube-url]"
platforms: [darwin]
---

# transcribe

Two tools. Pick by input:

| input | tool |
|---|---|
| local audio or video file | `transcribe-file FILE...` (eggs `bin/`): word-timed JSON, one line per segment, prefixed with the file's name |
| YouTube video or playlist for a show | `~/transcription-pipeline/run_pipeline.sh`: download, WhisperX + diarization, markdown into the show's vault |

## Shows

Each show is one config, `~/transcription-pipeline/shows/<show>.conf`. Read it for that show's playlist, folders and vault, and don't hardcode them. The pipeline's `README.md` has the flags and how to add a show.

1. **Pick the show.** No arguments: list the confs and ask. For a bare URL, match its full `list=` id exactly against each conf's `PLAYLIST_URL`. Prefixes can be shared, so don't match on those. No match: ask, or offer to add a show.
2. **Preview.** `run_pipeline.sh --show <show> [--single] --list [url]`, then report what's pending, the total audio and the ETA. If nothing's pending, stop.
3. **Launch it detached.** Runs take hours, so it has to survive the session. Skip it if `logs/<show>.pid` points to a live process, and report on that run instead. Remind Kate to keep the Mac on AC power.
   ```bash
   cd ~/transcription-pipeline && mkdir -p logs
   nohup ./run_pipeline.sh --show <show> [--single "<url>"] > logs/<show>_$(date +%F_%H%M).log 2>&1 &
   echo $! > logs/<show>.pid
   ```
4. **Wait for it to finish.** Use a background wait (your harness's way). Don't poll by hand. Then grep the log, since it's megabytes long: `grep -E 'Wrote|\[verify\]|MISMATCH|FAILED|NOTE:|Error|Traceback'`. `MISMATCH` and `FAILED` retry on the next run. `NOTE:` means the file is named after the raw title, so ask what to rename it to.
5. **Resolve the speakers right away**, as the show vault's `README.md` says. The vault's rules win. Treat the speaker hint file as a hint only, and ask when the evidence is thin.
6. **Stop.** Report what's resolved. Don't process transcripts into campaign notes, because that's a separate job.
