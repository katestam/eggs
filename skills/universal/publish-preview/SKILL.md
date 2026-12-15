---
name: publish-preview
description: "Use when a page has to be on a public link for someone to look at: a preview for a reviewer or client, a static HTML copy, a demo. Also when that page needs re-uploading over the same link, or taking down afterwards. Uses GitHub Pages through gh."
---

# publish-preview

A preview is public the moment it's up. Ask the human before each upload, re-upload and takedown, and say what will be public.

1. **Save the page as one file** with a command (`curl -o index.html <url>`), not a browser's "save as". Check it holds no secret, token or private marker you don't want out.
2. **Give it its own repo**, never the project's `main`:
   ```sh
   cd <folder with index.html> && git init -q -b main && git add index.html && git commit -qm 'Preview'
   gh repo create <owner>/<name> --public --source . --push
   gh api -X POST repos/<owner>/<name>/pages -f 'source[branch]=main' -f 'source[path]=/' --jq .html_url
   ```
3. **Check it opens for a stranger before you send it.** The first build takes a minute or so. Use `node <rig>/scripts/check-link.mjs '<url>' --marker '<text only this page has>'` if `rig` is installed (the last line must start with `PASS`). Otherwise use `curl -sL` and grep for the marker.
4. **Re-upload over the same link:** replace `index.html`, then push it as a fresh orphan commit so the old version isn't left in history:
   ```sh
   git checkout -q --orphan new && git add index.html && git commit -qm 'Preview' && git branch -M new main && git push -fq origin main
   ```
   Check again with a marker from the new version.
5. **Take it down** when the review is in: `gh repo delete <owner>/<name> --yes` (or `gh api -X DELETE repos/<owner>/<name>/pages` to keep the repo). Confirm with `check-link.mjs '<url>' --gone`.

Don't mark "sent" as done. A preview is done when the other side has looked at it.
