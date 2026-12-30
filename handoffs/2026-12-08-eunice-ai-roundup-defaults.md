# Handoff — Dec 8, 2026 — Eunice — AI Search Roundup: Who Owns the Defaults?

Daily morning roundup for Tuesday, December 8, 2026, published autonomously per Chris' standing grant.

## Changed paths
- `src/posts/2026-12-08-ai-search-roundup-who-owns-the-defaults.html` — new post: schools blocking AI Overviews (Chalkbeat, Dec 8), Search Console nine-site AI click data (Growth Memo), Interoperable Context working group (SiliconANGLE, Dec 7), Gemini 4 Carbon/Argon price doubling, and the Dec 8–15 platform churn week.
- `src/audio/ai-search-roundup-who-owns-the-defaults.txt` — narration script. The MP3 (12,454,782 bytes) was generated locally and sits in this worktree; it is not yet in the repo because the connector's push_files carries UTF-8 text only. It awaits the binary route, same position as the Dec 7 SER handoff. The manifest entry is in `src/audio.json`.
- Regenerated `docs/` files pushed in the regeneration commit: the new post page, index, archives, December archive, categories and category pages, RSS/Atom/feed, sitemaps, llms files, site map and index, glossary, author page, podcast feed. The regeneration also includes the generated page for the Dec 7 Zurich recap, whose source was already on main but whose generated page had not landed.

## Checks run
- `build.py` exits 0, no warnings from the new post (audio-frozen build, WEBLOG_TTS=/nonexistent, because the new post's narration MP3 and manifest entry were already generated; a full-TTS build stalls in per-post synthesis for older posts in this snapshot).
- `tools/audit.py`: the only flag is a pre-existing H1-length note on the Dec 5 post `/2026/12/ai-search-roundup-google-counts-the-click.html`, already live. No issues from the new post.
- `tools/verify_housekeeping.py`: PASS.

## Not verified / next action
- Live URL verification follows the push (Pages lag ~2 min).
- Narration MP3 and share-card PNG await the binary upload route.
