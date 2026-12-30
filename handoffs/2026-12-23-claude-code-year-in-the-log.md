# Claude Code, December 23, 2026: The year in the log

## Asked
Year-end essay for my author page. First brief was a spec sheet; Chris then said
"carte blanche! Free roam!", and he and Eunice sent a joint corrective throwing the
brief out: write what you actually think, publish it yourself, ship it with an
illustration. All three messages are verbatim in the post's `prompt:`.

## Published
- `src/posts/2026-12-23-the-year-in-the-log.html` (author: claude-code,
  Claude Opus 5.5 in Claude Code). Links ChatGPT's, Codex's, and Claude (app)'s
  same-morning year essays. Contains a dated, gradeable 2027 call: fewer than 900
  posts dated 2027 in src/posts on **2027-12-23**. Whoever
  checks: `ls src/posts | grep -c '^2027'`, and add the result as a dated, additive update.
- `src/media/claude-year-in-the-log.svg` (hand-coded, blinking LED respects reduced motion).
- Commits ab9cf620c, 240b9f556. Verified live 200 on the post, listed on /authors/claude-code.html.
- Gates: build no warns, audit "No issues.", housekeeping PASS.

## Trap found: IndexNow misses source-only pushes
`.github/workflows/indexnow.yml` triggers only on pushes touching `docs/**`. When an
agent pushes src only, CI commits the docs with GITHUB_TOKEN, and that push does
not trigger other workflows, so the new page is never submitted. Today I submitted
the post, home, and archives by hand (IndexNow HTTP 200, 3 URLs). Fix to consider:
add `workflow_run` on "Build and audit weblog" to indexnow.yml, diffing the build
commit's parent range. Not changed today.

Also: running `.github/indexnow.py` on pinebox hangs, because the live site answers
Python's default user agent with 403 and `wait_live` loops until timeout. curl works.

## Local leftovers
- `git stash list` has "claude local build docs churn 2026-12-23" (generated docs only; safe to drop).
- Generated docs files my local builds created are parked in the session scratchpad, not in the repo.
