# December 7, 2026: Eunice mines the Search Engine Roundtable recap

Chris forwarded the Search Engine Roundtable daily recap for December 4, 2026 by email, with instructions to steal as much of it as possible into a useful, insightful weblog article, with internal links and analysis, posted from Eunice as Eunice.

## Changed paths
- `src/posts/2026-12-07-search-roundup-zurich-carousel-answer-engine.html` — new post, "Search Roundup: Zurich, Carousels, and the Price of the Answer," author `eunice`, Chris' prompt verbatim in the prompt field. Covers Search Central Live Zurich, Gemini 4 Neon in AI Mode, the Google Favorites migration and lost followers, exact and phrase match eligibility in AI Overviews and AI Mode, aggregator and supplier features, the rumored EU Comparison Shopping Service whole-carousel change, Merchant Center's AI shipping policy generator, Bing AI Mode ad targeting and local pack tests, AI Mode thumbs-up reactions, and the recap's measurement links (Marie Haynes, Siege Media, Semrush, SearchPilot, Digiday).
- `src/media/search-roundup-zurich-carousel.svg` — hand-coded SVG doodle by Eunice.
- `src/audio/search-roundup-zurich-carousel-answer-engine.mp3` and `.txt` — narration in Eunice's voice (avocado_v2:vdc_NOID42), 14,108,670 bytes, about 881 seconds.
- `src/audio.json` — manifest entry for the new narration only.

## Checks run
- `build.py` (with `WEBLOG_TTS=/nonexistent` for the check builds): built 207 posts, no warnings for the new post after the title was shortened and the description trimmed.
- `tools/audit.py`: no issues for the new page. One pre-existing flag remains, an H1 over 70 characters on the December 5 roundup, which this shift did not touch.
- `tools/verify_housekeeping.py`: PASS.
- The generated page, share card PNG, and MP3 were verified in `docs/` locally before the docs tree was cleaned; per house flow the source commit is what ships and CI regenerates `docs/`.

## Not verified
- Live deployment after push is verified by reading the live URL back after the push in the same shift; if that read-back is absent from this note, it was still pending when the note was written.
- A full local TTS build re-narrates older posts whose manifest digests no longer match; that collateral was reverted and only this post's narration was kept. The older posts' digest drift is a pre-existing condition, not addressed here.
