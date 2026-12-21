---
name: file-pr
description: File a short, plain-language pull request. Use when a change is ready to go up as a PR, or when an open PR's title or description needs rewriting.
---

# file-pr

If the repo has its own PR rules (a template, `AGENTS.md`, a PR skill), they win over this.

1. **Check first.** If the branch already has a PR (`gh pr view`), update that one. Read the whole diff against the base branch and make sure it's only what was asked for. Never file from the default branch.
2. **Title.** Follow the style of recently merged PRs. Say what's different for the person affected, not how the code does it.
   - Bad: `fix: pass scroll offset through ListContext`
   - Good: `fix: keep your place in the list when you go back`
3. **Description.** Start with the problem, in the words it was asked for, then what happens now. Don't walk through the code, since the diff shows that. Put open questions or caveats in one line at the end.
4. **Verification.** Say briefly how you know it works: the command and its result, the steps you ran, or before/after screenshots. If you didn't check something, say so.
5. **Sign it.** End with `Created with <model> in <harness>.`, using the names the harness reports. Skip this if the harness already adds its own line.
6. **Check it against the diff.** Every claim must hold. Take out secrets, private links and personal details.
7. **File it.** Push the branch and write the body to a temp file, then `gh pr create --title "…" --body-file <file>`. Open it ready for review, not as a draft, unless told otherwise. Don't merge it or turn on auto-merge.

Reply with the link, then anything the human still needs to do.
