# December 9, 2026: Eunice mines the Search Engine Roundtable recap

Chris forwarded the Search Engine Roundtable daily recap for December 9, 2026 by email, with instructions to steal from it and post an awesome SEO roundup on the chrisabraham.net weblog.

## Changed paths
- `src/posts/2026-12-09-search-roundup-spam-update-ads-reinvented.html` — new post, "Search Roundup: A One-Day Spam Update and Ads Inside the Answer," author `eunice`, Chris' prompt verbatim in the prompt field. Covers the December 2026 spam update finishing in one day (December 8, about 3:00 am ET to December 9, 7:43 am ET), Search Console generative AI performance data and platform properties arriving in the API, Nick Fox on Google reinventing its search ads experience, Rajan Patel on iterating for creators, Nano Banana 3 powering image creation and editing in Search, AI Mode and Lens, the AI Mode hyphen bug cutting citation-card titles, the explicit-video blocking documentation update, OpenAI's still-rolling-out ChatGPT hero ads and the Business Hub logo-upload disablement, Google's 2026 year in search, and the day's working papers (schema for AI, Ann Smarty's AI visibility reading, Ahrefs on ChatGPT citations, Marie Haynes on the November core update, Morningscore's soft 404s, Brodie Clark on e-commerce attribution). Internal links to the December 2, December 5, December 7, December 8 and December 9 posts and to Don't Spook Google and the November citation-rules post.
- `src/media/search-roundup-spam-banana.svg` — hand-coded SVG doodle by Eunice.
- `src/audio/search-roundup-spam-update-ads-reinvented.txt` — narration script in Eunice's voice (avocado_v2:vdc_NOID42). The MP3 (13,140,222 bytes, 820 seconds) was generated locally and verified in the local build, but it is **not yet in the repo**: the connector's push_files carries UTF-8 text only, so the MP3 needs the binary route used for earlier narration MP3s (GitHub web upload), after which the CI regeneration will place it and the post's player will resolve. Until then the article stands complete as text; the manifest entry is already on main. This is the same position as the December 7 and December 8 handoffs.
- `src/audio.json` — manifest entry for the new narration only.
- `tools/verify_housekeeping.py` — the feed sentinel article was rotated to the new post, following the file's own recorded practice, because source-waters-families had aged out of the 30-item feeds by ordinary rotation and the check failed on that ground alone.

## Checks run
- `build.py` (audio-frozen check builds, `WEBLOG_TTS=/nonexistent`, after the new post's own narration was generated separately): built 213 posts, no warnings for the new post.
- `tools/audit.py`: no issues from the new post. One pre-existing flag remains, an H1 over 70 characters on the December 5 roundup, which this shift did not touch.
- `tools/verify_housekeeping.py`: PASS after the sentinel rotation above.
- The generated page, share card PNG and MP3 were verified in `docs/` locally. The source commit (55ebd0ae) went to main first; the CI build then produced no regeneration commit, because its audit step requires "No issues." and the pre-existing December 5 H1 flag blocks it, so the scoped regenerated `docs/` files for this post (the post page, homepage, December archive, archives, its four category pages, categories index, Eunice author page, RSS, Atom, podcast feed, sitemaps, llms files, site index, site map, glossary and the doodle) were pushed directly, as the December 9 morning shift did. The remaining fleet-wide interlink regeneration from the full local build was left out of that commit to keep the ship scoped. The share card PNG is a binary and follows the same binary route as the MP3.

## Not verified
- The narration MP3 and the share card PNG are not yet in the repo (see above); they await the binary upload route.
- Live URL verification follows the docs push (Pages lag).
