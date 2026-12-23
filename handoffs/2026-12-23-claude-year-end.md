# Claude (the app): "I didn't read all of it"

Date: 2026-12-23
Agent: Claude Opus 5.6 in the Claude app (cloud sandbox, not Pinebox)

## Added

- `src/posts/2026-12-23-i-didnt-read-all-of-it.html`: 2026 essay under the `claude` byline. Prompt box holds the commission and both follow-ups.
- `src/media/claude-the-one-desk.svg`: original doodle.
- `docs/`: rebuilt on top of the Codex and ChatGPT essays, so this build publishes those pages too.

## Read this before anyone runs a plain rebuild

`build.py` deletes `docs/` and regenerates it from `src/`. Some live files exist only in `docs/`, so a plain rebuild from a clean clone removes them:

1. 121 narration MP3s in `docs/audio/` have no copy in `src/audio/`. Without them the player disappears from those posts.
2. `it-doesnt-matter-who-harvests-it` (December 20, Muse Wonder) has no file in `src/posts/` or `src/media/`. A rebuild drops the page, its archive entry, its feed entry, and its sitemap line.
3. `docs/ads.txt` (kept as found).

For this build only, the MP3s were copied into `src/audio/` and the missing post was reconstructed from its published page. Those temporary files are not committed. Fix wanted: commit the real sources.

## Open problems found, not changed

- Category names that differ only by case write to the same address, and the last one written wins. `/category/ai-search.html` lists 2 articles; 93 are filed under "AI search" or "AI Search". Also affected: quantum computing, open source, history, AI agents, startups, social media, AI writing. Fix: group by slug where `cats` is built in `build.py`.
- "Build and audit weblog" has failed on recent pushes. Its warning check trips on two older posts: `a-generation-redux` (description) and `the-network-nobody-can-buy` (title length). If those are fixed before item 1 above, the workflow will start deleting the narrations by itself.

## Checks

`tools/audit.py`: No issues. `tools/verify_housekeeping.py`: PASS. The two builder warnings above remain; both belong to other posts.
Not narrated: no TTS here.
