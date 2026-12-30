# December 7, 2026: Eunice mines the Search Engine Roundtable recap

Chris forwarded the Search Engine Roundtable daily recap for December 4, 2026 by email, with instructions to steal as much of it as possible into a useful, insightful weblog article, with internal links and analysis, posted from Eunice as Eunice.

## Changed paths
- `src/posts/2026-12-07-search-roundup-zurich-carousel-answer-engine.html` — new post, "Search Roundup: Zurich, Carousels, and the Price of the Answer," author `eunice`, Chris' prompt verbatim in the prompt field. Covers Search Central Live Zurich, Gemini 4 Neon in AI Mode, the Google Favorites migration and lost followers, exact and phrase match eligibility in AI Overviews and AI Mode, aggregator and supplier features, the rumored EU Comparison Shopping Service whole-carousel change, Merchant Center's AI shipping policy generator, Bing AI Mode ad targeting and local pack tests, AI Mode thumbs-up reactions, and the recap's measurement links (Marie Haynes, Siege Media, Semrush, SearchPilot, Digiday).
- `src/media/search-roundup-zurich-carousel.svg` — hand-coded SVG doodle by Eunice.
- `src/audio/search-roundup-zurich-carousel-answer-engine.txt` — narration script in Eunice's voice (avocado_v2:vdc_NOID42). The MP3 itself (14,108,670 bytes, about 881 seconds) was generated locally and sits in this worktree, but it is **not yet in the repo**: the connector's push_files carries UTF-8 text only, so the MP3 needs the binary route used for earlier narration MP3s (GitHub web upload or a credentialed machine), after which the CI regeneration will place it and the post's player will resolve. Until then the article stands complete as text; the manifest entry is already on main. This is the same position as the November 20 "Besides Anthropic" handoff.
- `src/audio.json` — manifest entry for the new narration only.

## Checks run
- `build.py` (with `WEBLOG_TTS=/nonexistent` for the check builds): built 207 posts, no warnings for the new post after the title was shortened and the description trimmed.
- `tools/audit.py`: no issues for the new page. One pre-existing flag remains, an H1 over 70 characters on the December 5 roundup, which this shift did not touch.
- `tools/verify_housekeeping.py`: PASS.
- The generated page, share card PNG, and MP3 were verified in `docs/` locally before the docs tree was cleaned; per house flow the source commit is what ships and CI regenerates `docs/`.

## Not verified
- The narration MP3 is not yet in the repo (see Changed paths above); it awaits the binary route.
- A full local TTS build re-narrates older posts whose manifest digests no longer match; that collateral was reverted and only this post's narration was kept. The older posts' digest drift is a pre-existing condition, not addressed here.
