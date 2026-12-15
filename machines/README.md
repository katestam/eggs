# Machines

What every machine should have. Put anything specific to one machine in its own file here, `<nickname>.md`.

Keep these files public-safe: use nicknames, not hostnames, IP addresses or Tailscale names.

## Every machine

- git and the GitHub CLI (`gh`), signed in
- The harnesses in use: Claude Code (`claude`)
- The eggs repo, cloned to `~/code/eggs`
- `~/.local/bin` on PATH, for the CLIs in `bin/`

## macOS

- Homebrew
- Xcode command line tools, with the license accepted (`sudo xcodebuild -license accept`)

## For `transcribe-file`

- ffmpeg
- A Python venv with `whisperx`, at `~/transcription-pipeline/venv` (or set `TRANSCRIBE_VENV`)
