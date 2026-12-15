---
name: transcribe
description: "Use when you need what was said in audio or video: the words, who said them or when. That covers a recording, call, podcast, YouTube link, new episodes of a show, or a time offset to cite. Never scrape captions or guess from a summary instead."
---

# transcribe

1. **Look for a pipeline first.** If the project, the harness instructions or a README names a transcription pipeline for this source (a show, a podcast feed), use it and follow its rules. They win over this file.
2. **Check what can run.** Run `command -v transcribe-file ffmpeg yt-dlp`. Promise only what's there. If something's missing, say so and ask before installing. `transcribe-file`'s header says how to set it up.
3. **Transcribe.** Run `transcribe-file [--out DIR] FILE_OR_URL...`. It takes a local file or a URL and writes word-timed JSON. It prints one line per segment, starting with the source's name. Long recordings take a while on CPU, so run them in the background and wait the way your harness does, without polling.
4. **Several sources?** Transcribe each one on its own (see `one-per-source`), and keep every line tied to its source.
5. **Cite what you heard.** Give the source and the time for every quote, number or claim. If the transcript is unclear at a spot that matters, say so and give the time, rather than smoothing it over.
6. **Speakers.** WhisperX speaker labels (`SPEAKER_00`…) are per file and their order isn't stable. Name a speaker only from evidence in the transcript, such as someone addressed by name who answers. Otherwise ask.
